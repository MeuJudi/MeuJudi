# Implementação do Circuit Breaker PDPJ — HTTP 504

**Data:** 05/08/2026
**Contexto:** PDPJ instável / bloqueando requisições automatizadas
**Arquivos modificados:** 4

---

## 1. O que aconteceu

### Sintomas reportados

1. **Notificação de falha PDPJ aparecia atrasada** — usuário via "Falha na validação PDPJ" só após minutos, quando deveria ser imediato
2. **Tarefas `pdpj_cnj` pararam de rodar** — após 03:34 UTC, nenhuma nova tarefa era processada
3. **HTTP 504 Gateway Timeout recorrente** — logs mostravam dezenas de 504s por dia (Aug 3: 36, Aug 4: 415, Aug 5: 143)

### Causas identificadas

| Sintoma | Causa real |
|---|---|
| Notificação atrasada | Bug: `maybeValidateApi()` retornava sem notificar quando `session` era `null` |
| Parada de `pdpj_cnj` | **Comportamento esperado**: Cron 2 (`poll-pdpj-detalhes`) só roda 9h-16h BRT; todos candidatos já sincronizados; dedup com `idempotency_key:{data}` impede recriação |
| HTTP 504 recorrentes | **CloudFront WAF** do Jus.br bloqueando/rate limiting o app por padrão de bot |

### O que é HTTP 504?

O 504 **não é específico de bloqueio**. Ele significa:

> "O servidor (PDPJ) agiu como proxy/gateway, e o servidor de origem não respondeu a tempo."

Causas possíveis:
- Servidor PDPJ sobrecarregado
- WAF do CloudFront bloqueando
- Rede instável entre CDN e origem
- Manutenção programada no Jus.br

Por isso, o circuit breaker usa **threshold de 2 ocorrências** — um único 504 pode ser um baque isolado; dois consecutivos já é padrão.

---

## 2. Investigação detalhada

### 2.1 Bug de notificação (corrigido)

**Arquivo:** `src/main/pdpj-auth.ts`

O problema estava em `maybeValidateApi()` — dois early returns impediam a notificação:

```typescript
// ANTES (bugado)
async function maybeValidateApi(opts) {
  const session = await carregarSessaoPDPJ();
  if (!session) {
    return;  // ← BUG: retorna sem notificar
  }
  // ...
  if (!isTokenValido(session.accessToken)) {
    return;  // ← Também não notifica
  }
  // ...
}
```

```typescript
// DEPOIS (corrigido)
async function maybeValidateApi(opts) {
  const session = await carregarSessaoPDPJ();
  if (!session) {
    await registrarFalhaValidacaoENotificarSeNecessario('no-session');
    return;
  }
  // ...
  if (!isTokenValido(session.accessToken)) {
    await registrarFalhaValidacaoENotificarSeNecessario('token-invalid');
    return;
  }
  // ...
}
```

### 2.2 Parada de pdpj_cnj (não era bug)

Análise do estado do sistema às 18:23 UTC:

| Verificação | Resultado |
|---|---|
| Cron 2 executando? | ✅ Sim, entre 9h-16h BRT |
| Tarefas pdpj_cnj ativas? | ❌ Nenhuma — `0 rows` |
| Tarefas pdpj_oab ativas? | ❌ Nenhuma |
| pdpj_oab aguardando? | ✅ 1245, mas `poll-pdpj-oab` não estava rodando |

**Conclusão:** Comportamento esperado. O `poll-pdpj-detalhes` rodou das 16:00 às 16:04 UTC e concluiu todas as tarefas. O dedup com `idempotency_key:{data}` impede recriação no mesmo dia.

### 2.3 CloudFront WAF (problema raiz do 504)

O servidor PDPJ usa **CloudFront WAF** que detecta padrões de bot:

| Indicador de bot | Nosso app |
|---|---|
| User-Agent não-padrão | `MeuJudi-CS/0.2.18` (formato App/Version) |
| Headers `Sec-Fetch-*` sem ser browser | Enviados pelo path node-fetch |
| Padrão de request 100% previsível | Intervalo fixo, sem jitter |
| Mesmo IP, mesmo token, sempre | ✅ |
| Sem interação de mouse/teclado | ✅ (headless) |

**Evidência:** Página de erro retornada pelo WAF:
```
ERROR: The request could not be satisfied
Invalid request
```
Com `contentType: "text/html"` e `bodyLength: 534` — página padrão de bloqueio do CloudFront, não JSON.

---

## 3. Implementações realizadas

### 3.1 Bug de notificação corrigido

**Arquivo:** `src/main/pdpj-auth.ts`
**Seção:** `maybeValidateApi()`

Quando `session` é `null` ou `accessToken` é inválido, agora chama `registrarFalhaValidacaoENotificarSeNecessario()` antes de retornar.

### 3.2 Circuit Breaker 504

**Arquivo:** `src/main/pdpj-concurrency.ts`

Mecanismo completo de circuit breaker:

```
Request → HTTP 504?
  ├─ Não → Reseta contador para 0
  └─ Sim → contador++
       └─ contador >= 2?
            ├─ Não → Retorna erro normalmente
            └─ Sim → ATIVA CIRCUIT BREAKER:
                 1. Fecha todas as janelas PDPJ (fechaTodasJanelasPDPJ)
                 2. Limpa sessão (cookies + Bearer)
                 3. Bloqueia reconexão por 15 minutos
                 4. Notifica usuário via desktop notification
                 5. Retorna erro
```

**Variáveis de estado adicionadas:**
```typescript
PdpjConcurrencyStatus = {
  // ...campos existentes...
  bloqueado504: boolean;
  bloqueado504AteMs: number;
  consecutivos504: number;
}
```

**Gates de reconexão:** `isReconnectBlocked()` é chamado em:
- `maybeValidateApi()` — antes de validar
- `ensureApiSession()` — antes de garantir sessão
- `doEnsureApiSession()` — antes de criar sessão

### 3.3 Integração no pdpj-api.ts

**Arquivo:** `src/main/pdpj-api.ts`

- Quando HTTP 504: `await registrar504PDPJ()` (async, não bloqueia)
- Quando HTTP 200: `registrarSucessoPDPJ()` (reseta contador)
- Retry backoff mantido: 500ms, 1000ms, 2000ms

### 3.4 Aumento do polling interval

**Arquivo:** `src/main/sync-worker.ts`

```typescript
// ANTES
const POLL_INTERVAL_MS = 30_000; // 30s

// DEPOIS
const POLL_INTERVAL_MS = 60_000; // 60s
```

### 3.5 Threshold configurável

```typescript
const CONSECUTIVE_504_THRESHOLD = 2; // equilíbrio entre falsos positivos e rapidez
const BLOCKED_504_COOLDOWN_MS = 15 * 60_000; // 15 minutos
```

---

## 4. Auditoria: O que mais causa 504

Análise completa dos padrões de request do app:

| # | Problema | Gravidade | Localização |
|---|---|---|---|
| 1 | User-Agent hardcoded `MeuJudi-CS/0.2.18` | 🔴 ALTA | `pdpj-api.ts:138` |
| 2 | Headers `Sec-Fetch-*` em request não-browser | 🔴 ALTA | `pdpj-api.ts:143-146` |
| 3 | `Retry-After` ignorado em 429/504 | 🔴 ALTA | `pdpj-api.ts:178,181` |
| 4 | Zero jitter entre retries | 🟡 MÉDIA | `pdpj-api.ts:203-205` |
| 5 | Zero delay entre requests | 🟡 MÉDIA | `pdpj-tasks.ts:53-64` |
| 6 | Sem cache de respostas PDPJ | 🟡 MÉDIA | `pdpj-api.ts` (global) |
| 7 | Header `skipErrorInterceptor` não-padrão | 🟢 BAIXA | `pdpj-api.ts:146` |

### User-Agent

O User-Agent `MeuJudi-CS/0.2.18` é identificável como bot:
- Formato `AppName/Version` é clássico de ferramentas automatizadas
- Browsers usam strings completas como `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36...`
- Hardcoded — não同步 com `APP_VERSION` (`0.3.7`)

### Headers Sec-Fetch

Os headers `Sec-Fetch-Dest`, `Sec-Fetch-Mode`, `Sec-Fetch-Site` são enviados pelo path node-fetch (`pdpj-api.ts:143-146`). Esses headers são originados por browsers — um client HTTP não-browser enviando esses headers é um sinal forte de bot.

### Retry-After ignorado

Quando o servidor retorna 429 ou 504, o header `Retry-After` é completamente ignorado. O app faz retry com backoff fixo (500/1000/2000ms) em vez de respeitar o tempo indicado pelo servidor.

---

## 5. Medidas futuras (não implementadas ainda)

### Curto prazo

| Medida | Impacto | Esforço |
|---|---|---|
| User-Agent real de Chrome | 🔴 Alto | Baixo |
| Remover `Sec-Fetch-*` do path node-fetch | 🔴 Alto | Baixo |
| Respeitar `Retry-After` do servidor | 🔴 Alto | Médio |
| Jitter entre retries (500ms ± 200ms) | 🟡 Médio | Baixo |
| Delay de 2-5s entre requests PDPJ | 🟡 Médio | Baixo |

### Longo prazo

| Medida | Impacto | Esforço |
|---|---|---|
| Cache local de respostas PDPJ | 🔴 Alto | Médio |
| Usar APENAS o path Chromium | 🔴 Alto | Médio |
| Rate limit adaptativo | 🟡 Médio | Médio |
| Cache de documentos já baixados | 🟡 Médio | Médio |

---

## 6. Arquivos modificados

| Arquivo | Mudança |
|---|---|
| `src/main/pdpj-auth.ts` | Correção do bug de notificação + registro do callback de desconexão 504 + gates `isReconnectBlocked()` |
| `src/main/pdpj-concurrency.ts` | Circuit breaker 504 completo (desconexão forçada, bloqueio reconexão, cooldown 15min, notificações) |
| `src/main/pdpj-api.ts` | Integração do circuit breaker — `registrar504PDPJ()` e `registrarSucessoPDPJ()` |
| `src/main/sync-worker.ts` | `POLL_INTERVAL_MS` aumentado para 60s |
| `src/shared/types.ts` | `PdpjConcurrencyStatus` com novos campos 504 |

---

## 7. Estado atual

- **Todas as alterações estão uncommitted** — aguardando aprovação do Caio
- **TypeScript:** zero erros nos arquivos modificados
- **Nenhum commit foi feito** sem aprovação explícita

---

## 8. Decisões tomadas

| Decisão | Justificativa |
|---|---|
| Threshold de 2 em vez de 3 | Equilíbrio entre falsos positivos e rapidez de resposta |
| Cooldown de 15 minutos | Tempo suficiente para o WAF "esquecer" o padrão |
| Desconexão forçada no bloqueio | Limpa cookies + Bearer para forçar re-autenticação limpa |
| Notificação ao usuário | Transparência — usuário sabe que o app está bloqueado |
| Polling interval de 60s | Reduz frequência de requests sem impactar UX |
