# Planejamento: Sistema de Ajuda no MeuJudi

> Planejamento da feature `/ajuda` inspirada no EBP, adaptada para o modelo multi-tenant do MeuJudi onde os reports vão para o super admin (Caio).

---

## 1. Conceito

Um tenant (escritório de advocacia) abre a página `/configuracoes/ajuda`, preenche um formulário reportando um bug, sugestão ou dúvida, e o report vai direto para o painel do super admin em `/admin/ajuda`. Lá o Caio analisa, responde e gerencia tudo.

**Diferença do EBP:** no EBP os reports ficam no quadro Kanban da própria organização. No MeuJudi, os reports vão para um painel centralizado do super admin, porque quem resolve são você (desenvolvedor), não os tenants.

---

## 2. Fluxo Geral

```
┌─────────────────────────────────────────────────────────┐
│  TENANT (qualquer usuário logado)                       │
│                                                          │
│  Sidebar → Configurações → Ajuda                        │
│  └── Página /configuracoes/ajuda                         │
│      └── Formulário:                                     │
│          - Tipo (bug / sugestão / dúvida)                │
│          - Título                                        │
│          - Descrição                                     │
│          - Print (Ctrl+V / drag / arquivo)               │
│          - Página atual (auto-detectada)                 │
│                                                          │
│  [Enviar] ──► Server Action ──► Salva no banco           │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  BANCO DE DADOS                                         │
│                                                          │
│  support_reports (nova tabela)                           │
│  - tenant_id, user_id, user_name                        │
│  - report_type, title, description                      │
│  - screenshot_url, page_url                             │
│  - status (novo/respondido/arquivado)                    │
│  - answer, answered_at, answered_by                     │
│  - created_at                                           │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  SUPER ADMIN (Caio)                                     │
│                                                          │
│  Sidebar → Ajuda                                        │
│  └── Página /admin/ajuda                                 │
│      ├── Filtros: tipo, status, tenant                   │
│      ├── Lista de reports com badges                     │
│      └── Ao clicar num report:                           │
│          - Detalhes completos                            │
│          - Print ampliado                                │
│          - Info do tenant + quem reportou                │
│          - Textarea para responder                       │
│          - Botões: Arquivar / Reabrir                    │
│                                                          │
│  [Responder] ──► Server Action ──► Salva resposta        │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Modelo de Dados

### Nova tabela: `support_reports`

```sql
CREATE TABLE support_reports (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id     UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id       UUID NOT NULL REFERENCES users(id) ON DELETE SET NULL,
  user_name     TEXT NOT NULL,              -- snapshot do nome no momento do report
  user_email    TEXT,                       -- snapshot do email
  report_type   TEXT NOT NULL CHECK (report_type IN ('bug', 'sugestao', 'duvida')),
  title         TEXT NOT NULL,
  description   TEXT NOT NULL,
  screenshot_url TEXT,                      -- URL no Supabase Storage
  page_url      TEXT,                       -- página onde o usuário estava
  status        TEXT NOT NULL DEFAULT 'novo' CHECK (status IN ('novo', 'em_andamento', 'respondido', 'arquivado')),
  answer        TEXT,                       -- resposta do super admin
  answered_at   TIMESTAMPTZ,
  answered_by   UUID,                       -- ID do super admin
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Índices para performance
CREATE INDEX idx_support_reports_tenant ON support_reports(tenant_id);
CREATE INDEX idx_support_reports_status ON support_reports(status);
CREATE INDEX idx_support_reports_created ON support_reports(created_at DESC);
```

### RLS

```sql
-- Tenant: pode ver e criar reports do próprio tenant
CREATE POLICY "support_reports_tenant_all" ON public.support_reports
FOR ALL TO authenticated
USING (
  tenant_id = public.current_user_tenant_id()
  OR public.is_super_admin()
)
WITH CHECK (
  tenant_id = public.current_user_tenant_id()
  OR public.is_super_admin()
);

-- Super admin pode ver tudo e responder
-- (já coberto pela política acima via is_super_admin())
```

### Storage bucket

```
Bucket: "support-screenshots"
Path:   {tenant_id}/{report_id}/screenshot.png
Access: tenant vê só os seus, super admin vê todos
```

---

## 4. Lado do Tenant

### 4.1. Localização na UI

- **Sidebar:** não muda nada, "Configurações" já existe
- **Tabs de Configurações:** adicionar nova tab "Ajuda" (com ícone `HelpCircle`)
- **Rota:** `/configuracoes/ajuda`

### 4.2. Página `/configuracoes/ajuda`

```
┌──────────────────────────────────────────────────────┐
│  Ajuda                                               │
│  Encontrou um erro, tem uma sugestão ou dúvida?      │
│  Conta pra gente.                                    │
│                                                      │
│  ┌──────────────────────────────────────────────────┐│
│  │ Tipo de report                                   ││
│  │ [🔴 Achei um erro] [💡 Sugestão] [❓ Dúvida]    ││
│  ├──────────────────────────────────────────────────┤│
│  │ Título                                           ││
│  │ [________________________________________]       ││
│  ├──────────────────────────────────────────────────┤│
│  │ Em qual página você estava?                      ││
│  │ [▼ Monitoramento             ]                   ││
│  ├──────────────────────────────────────────────────┤│
│  │ Descrição                                        ││
│  │ [________________________________________]       ││
│  │ [________________________________________]       ││
│  ├──────────────────────────────────────────────────┤│
│  │ Print (opcional)                                 ││
│  │ ┌──────────────────────────────────────────────┐ ││
│  │ │  Cole com Ctrl+V, arraste ou selecione       │ ││
│  │ │  (máx. 5 MB)                                │ ││
│  │ └──────────────────────────────────────────────┘ ││
│  ├──────────────────────────────────────────────────┤│
│  │                          [Enviar report]         ││
│  └──────────────────────────────────────────────────┘│
│                                                      │
│  ── Meus reports anteriores ──                       │
│                                                      │
│  ┌──────────────────────────────────────────────────┐│
│  │ 🔴 [Bug] Erro ao salvar processo   ● Novo        ││
│  │     27/08/2026 14:30                             ││
│  ├──────────────────────────────────────────────────┤│
│  │ 💡 [Sugestão] Exportar PDF em lote  ✓ Respondido ││
│  │     25/08/2026 09:15                             ││
│  │     Resposta: "Boa ideia, vamos avaliar..."      ││
│  └──────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────┘
```

### 4.3. Componentes

| Componente | Descrição |
|-----------|-----------|
| `components/tenant/ajuda/ajuda-form.tsx` | Formulário completo (tipo, título, desc, print, page detect) |
| `components/tenant/ajuda/ajuda-report-list.tsx` | Lista dos reports do tenant com status e respostas |
| `components/tenant/ajuda/ajuda-report-card.tsx` | Card individual expandível com detalhes |

### 4.4. Server Actions

```typescript
// src/app/(platform)/(tenant)/configuracoes/ajuda/actions.ts

submitSupportReport(formData: FormData)
  → Valida dados
  → Faz upload do screenshot (se houver)
  → Insere em support_reports com tenant_id do usuário

// A lista de reports é carregada via query direta (RLS filtra automaticamente)
```

---

## 5. Lado do Super Admin

### 5.1. Localização na UI

- **Sidebar do admin:** adicionar "Ajuda" com ícone `HelpCircle`
- **Rota:** `/admin/ajuda`

### 5.2. Página `/admin/ajuda`

```
┌──────────────────────────────────────────────────────────────┐
│  Ajuda — Reports dos clientes                               │
│                                                              │
│  [Filtros]                                                   │
│  Tipo: [Todos ▼]  Status: [Novos ▼]  Tenant: [Todos ▼]     │
│                                                              │
│  ── 3 novos · 12 respondidos · 5 arquivados ──              │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ 🔴 [Bug] Erro ao salvar processo                     │    │
│  │    👤 João Silva · 🏢 escritorio-silva · 📄 /processos│    │
│  │    ⏰ 27/08/2026 14:30 · ● Novo                      │    │
│  │    "Ao tentar salvar um processo novo, aparece erro   │    │
│  │     500 e o formulário some..."                       │    │
│  │    🖼️ Print anexado                                  │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  (Ao clicar no card → modal de detalhe)                      │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ 💡 [Sugestão] Exportar PDF em lote                    │    │
│  │    👤 Maria Santos · 🏢 escritorio-santos             │    │
│  │    ⏰ 25/08/2026 09:15 · ✓ Respondido                │    │
│  │    "Seria bom poder exportar vários processos de uma  │    │
│  │     vez só em PDF..."                                 │    │
│  │    💬 Resposta: "Boa ideia, vamos implementar..."     │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### 5.3. Modal de Detalhe do Report

```
┌──────────────────────────────────────────────────────────┐
│  🔴 [Bug] Erro ao salvar processo                    [✕] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Reportado por: João Silva                               │
│  Escritório: escritorio-silva                            │
│  Página: /processos/novo                                 │
│  Data: 27/08/2026 14:30                                  │
│  Status: ● Novo                                          │
│                                                          │
│  ── Descrição ──                                         │
│  Ao tentar salvar um processo novo, aparece erro 500     │
│  e o formulário some. Já tentei duas vezes.              │
│                                                          │
│  ── Print ──                                             │
│  [Clique para ampliar]                                   │
│                                                          │
│  ── Responder ──                                         │
│  ┌──────────────────────────────────────────────────┐    │
│  │ [________________________________________]       │    │
│  │ [________________________________________]       │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  [Marcar como respondido]  [Arquivar]  [Reabrir]        │
└──────────────────────────────────────────────────────────┘
```

### 5.4. Server Actions

```typescript
// src/app/(super-admin)/admin/ajuda/actions.ts

answerSupportReport(reportId: string, answer: string)
  → Valida que é super admin
  → Atualiza: answer, answered_at, answered_by, status='respondido'

archiveSupportReport(reportId: string)
  → Atualiza: status='arquivado'

reopenSupportReport(reportId: string)
  → Atualiza: status='novo'

// A lista é carregada via query com service role (RLS não se aplica a super admin)
```

---

## 6. Detalhes Técnicos

### 6.1. Upload de Screenshot

- **Bucket:** `support-screenshots` (novo, privado)
- **Path:** `{tenant_id}/{report_id}/screenshot.png`
- **Validação:** só images (png, jpg, webp), max 5 MB
- **Upload:** feito na server action antes de inserir o registro
- **Acesso:** RLS do Storage garante que tenant vê só seus arquivos

### 6.2. Auto-detecção de Página

Igual ao EBP: usar `document.referrer` no client para detectar a página atual e enviar como `page_url`. Incluir na lista de opções todas as páginas do tenant (monitoramento, agenda, tarefas, etc.).

### 6.3. Notificação do Super Admin

Quando um novo report é criado:
- Opcional: enviar email via Resend para `caioporto100@gmail.com`
- Ou: mostrar contador de "novos reports" no dashboard do admin
- Prioridade: counter no sidebar do admin é suficiente no início

### 6.4. Notificação do Tenant

Quando o super admin responde:
- O tenant pode ver a resposta na lista de reports (abaixo do formulário)
- Opcional: notificação in-app via tabela `notifications` existente

### 6.5. Listagem de Reports do Tenant

- Query direta com RLS (filtra automaticamente por `tenant_id`)
- Mostra: tipo, título, data, status
- Se status = "respondido", mostra a resposta em expandível
- Paginação simples (20 por página)

### 6.6. Listagem de Reports no Admin

- Query com service role (acessa todos os tenants)
- Filtros: tipo, status, tenant (busca por nome/slug)
- Ordenação: mais recentes primeiro
- Contadores no topo: novos, respondidos, arquivados
- Paginação (50 por página)

---

## 7. Arquivos a Criar/Modificar

### Tenant (lado do escritório)

| Arquivo | O que |
|---------|-------|
| `src/app/(platform)/(tenant)/configuracoes/ajuda/page.tsx` | **Nova página** |
| `src/app/(platform)/(tenant)/configuracoes/ajuda/actions.ts` | **Novas server actions** |
| `src/app/(platform)/(tenant)/configuracoes/layout.tsx` | Adicionar tab "Ajuda" |
| `components/tenant/ajuda/ajuda-form.tsx` | **Novo componente** |
| `components/tenant/ajuda/ajuda-report-list.tsx` | **Novo componente** |
| `components/tenant/ajuda/ajuda-report-card.tsx` | **Novo componente** |
| `components/tenant/ajuda/ajuda-screenshot-dropzone.tsx` | **Novo componente** |

### Super Admin (lado do Caio)

| Arquivo | O que |
|---------|-------|
| `src/app/(super-admin)/admin/ajuda/page.tsx` | **Nova página** |
| `src/app/(super-admin)/admin/ajuda/actions.ts` | **Novas server actions** |
| `src/app/(super-admin)/admin/ajuda/[id]/page.tsx` | **Nova página** (detalhe) |
| `src/app/(super-admin)/admin/layout.tsx` | Adicionar "Ajuda" na sidebar |
| `components/admin/ajuda/admin-report-list.tsx` | **Novo componente** |
| `components/admin/ajuda/admin-report-detail.tsx` | **Novo componente** |

### Database

| Arquivo | O que |
|---------|-------|
| `supabase/migrations/YYYYMMDDHHMMSS_support_reports.sql` | **Nova migration** |

---

## 8. Prioridade de Implementação

### Fase 1 — MVP (implementar primeiro)
1. Migration: tabela `support_reports` + RLS
2. Storage bucket `support-screenshots`
3. Server action `submitSupportReport`
4. Página `/configuracoes/ajuda` com formulário
5. Tab "Ajuda" no layout de configurações

### Fase 2 — Painel do Admin
6. Página `/admin/ajuda` com listagem
7. Server actions: `answerSupportReport`, `archiveSupportReport`
8. Modal de detalhe com resposta

### Fase 3 — Polimento
9. Listagem de reports do tenant (histórico)
10. Contador de novos reports no sidebar do admin
11. Notificação via email (Resend)
12. Notificação in-app para o tenant quando respondido

---

## 9. Adaptações vs EBP

| Aspecto | EBP | MeuJudi |
|---------|-----|---------|
| Quem recebe reports | Devs da mesma org | Super admin (Caio) |
| Onde aparece | Quadro Kanban "Ajustes e Erros" | Página dedicada `/admin/ajuda` |
| Quem reporta | Funcionários internos | Tenants (escritórios) |
| Resposta | Dev responde no modal | Super admin responde no modal |
| Visibilidade | Só devs veem os cards | Só super admin vê todos os reports |
| Histórico do tenant | Não tem | Lista dos próprios reports |
| FAQ | Planejado mas não feito | Pode ser fase futura |

---

*Planejamento criado em 27/08/2026*
