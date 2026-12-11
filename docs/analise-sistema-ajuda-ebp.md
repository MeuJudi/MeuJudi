# Análise: Sistema de Ajuda do EBP Admin

> Auditoria completa de como o sistema de ajuda funciona no EBP, para servir de base para implementação similar no MeuJudi.

---

## 1. Visão Geral

O EBP possui **três sistemas** de ajuda/suporte, em diferentes estágios:

| Sistema | Status | Escopo |
|---------|--------|--------|
| **Painel de Ajuda (admin)** | ✅ Implementado e ativo | Funcionários internos reportam bugs, sugestões e dúvidas |
| **FAQ de Produtos (loja)** | 🟡 Schema + data fetch prontos, UI não integrada | Clientes veem FAQ nas páginas de produto |
| **Chat IA Interno** | ❌ Apenas planejado (doc de 843 linhas) | Botão "Assistente IA" existe no top-bar mas está desabilitado |

---

## 2. Arquivos Relevantes

### Sistema de Ajuda (Admin) — IMPLEMENTADO

| Caminho | Descrição |
|---------|-----------|
| `app/app/(shell)/ajuda/page.tsx` | Página `/ajuda` — renderiza o formulário |
| `app/app/(shell)/ajuda/actions.ts` | Server Actions: `submitAjudaReport` e `answerTaskBugReport` |
| `components/admin/ajuda/ajuda-form.tsx` | Componente do formulário completo (336 linhas) |
| `components/admin/tarefas/task-modal.tsx` | Modal de tarefa com `BugReportPanel` embutido |
| `components/admin/tarefas/types.ts` | Types `TaskBugReport` e `TaskCardData` |
| `components/admin/tarefas/task-card.tsx` | Card do Kanban que mostra ícone de print anexado |
| `app/app/(shell)/tarefas/[boardId]/page.tsx` | Busca `task_bug_reports` no server-side |
| `components/admin/shell/workspaces.ts` | Nav "Ajuda" com ícone `HelpCircle` em todos os workspaces |
| `supabase/migrations/20260821200000_task_bug_reports.sql` | Migration: tabela `task_bug_reports` |
| `supabase/migrations/20260821210000_task_bug_reports_duvida.sql` | Migration: adiciona tipo `duvida` + campos de resposta |

### FAQ de Produtos (Loja) — SCHEMA PRONTO

| Caminho | Descrição |
|---------|-----------|
| `components/site/produto/faq-accordion.tsx` | Accordion de FAQ visual (pronto mas **não importado**) |
| `lib/site/data/produto.ts` | Busca `item_faqs` do banco |
| `types/supabase.ts` | Types gerados da tabela `item_faqs` |

### Chat IA Interno — APENAS PLANEJADO

| Caminho | Descrição |
|---------|-----------|
| `docs/planejamento/chat-ia-interno.md` | Plano completo (843 linhas) |
| `docs/planejamento/rag-detalhado.md` | Plano do sistema RAG |
| `components/admin/shell/top-bar.tsx` | Botão "Assistente IA" desabilitado |
| `lib/ai/generate-text.ts` | Infraestrutura de IA existente (Groq → Gemini → Ollama) |

---

## 3. Schema do Banco de Dados

### Tabela `task_bug_reports` (sistema de ajuda ativo)

```sql
CREATE TABLE task_bug_reports (
  task_id         UUID PRIMARY KEY REFERENCES tasks(id) ON DELETE CASCADE,
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  report_type     TEXT NOT NULL CHECK (report_type IN ('bug', 'sugestao', 'duvida')),
  description     TEXT NOT NULL,
  screenshot_url  TEXT,
  page_url        TEXT,
  reported_by     UUID REFERENCES admin_users(id) ON DELETE SET NULL,
  answer          TEXT,                -- para dúvidas: resposta do dev
  answered_at     TIMESTAMPTZ,         -- quando foi respondida
  answered_by     UUID REFERENCES admin_users(id) ON DELETE SET NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  FOREIGN KEY (organization_id, task_id) REFERENCES tasks(organization_id, id)
);
```

**RLS:** `isolamento_por_organizacao` — cada organização só vê seus próprios reports.

**Relação importante:** `task_bug_reports` é uma **extensão** da tabela `tasks`. Cada report cria um card no quadro Kanban "Ajustes e Erros" (`task_boards.board_type = 'ajustes'`), e os dados extras ficam em `task_bug_reports`. Decisão de design: o schema genérico de `tasks` não tem campo de descrição, então os dados do Ajuda ficam separados.

### Tabela `item_faqs` (FAQ de produtos na loja)

```sql
CREATE TABLE item_faqs (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID NOT NULL REFERENCES organizations(id),
  item_id         UUID REFERENCES items(id) ON DELETE CASCADE,
  question        TEXT NOT NULL,
  answer          TEXT NOT NULL,
  position        INTEGER NOT NULL DEFAULT 0,
  is_default      BOOLEAN NOT NULL DEFAULT false,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_by      UUID,
  updated_by      UUID
);
```

Suporta FAQs por produto (`item_id` específico) ou FAQs globais/default (`item_id IS NULL + is_default=true`).

### Tabelas planejadas (Chat IA — NÃO implementadas)

- `ai_chat_config` — config de limites mensais por organização
- `ai_chat_usage` — tracking de uso
- `ai_chat_sessions` — sessões de conversa
- `ai_chat_messages` — mensagens do chat
- `ai_chat_chunks` — embeddings para RAG (pgvector)

**Nenhuma dessas tabelas foi criada ainda.**

---

## 4. Fluxo Completo do Usuário

### 4.1. Submissão de Report

```
┌─────────────────────────────────────────────────────────┐
│  1. USUÁRIO CLICA "Ajuda" NA SIDEBAR                    │
│     (presente em TODOS os workspaces, footer)            │
└──────────────────┬──────────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────────┐
│  2. PÁGINA /ajuda                                       │
│     Título: "Ajuda"                                     │
│     Subtítulo: "Achou um erro no sistema ou tem uma     │
│     ideia de melhoria? Conta pra gente aqui."           │
│     └── <AjudaForm />                                   │
└──────────────────┬──────────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────────┐
│  3. FORMULÁRIO (AjudaForm)                              │
│                                                          │
│  a) Tipo do report (3 botões):                          │
│     - "Achei um erro" (bug) ─ vermelho                  │
│     - "Sugestão" ─ navy                                 │
│     - "Tenho uma dúvida" ─ âmbar                        │
│                                                          │
│  b) Título (input)                                      │
│                                                          │
│  c) "Em qual página você estava?" (select com todas      │
│     as páginas da nav, agrupadas por workspace)          │
│     + auto-detecção via document.referrer               │
│     + fallback "Outra / não sei dizer" + input livre    │
│                                                          │
│  d) Descrição (textarea)                                │
│                                                          │
│  e) Print (opcional):                                   │
│     - Ctrl+V (colar de Win+Shift+S)                     │
│     - Drag-and-drop                                     │
│     - Seleção de arquivo                                │
│                                                          │
│  f) Botão "Enviar"                                      │
└──────────────────┬──────────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────────┐
│  4. SERVER ACTION: submitAjudaReport(formData)           │
│     a) Autentica o usuário                              │
│     b) Valida: título >= 2 chars, desc >= 5 chars       │
│     c) Valida imagem: só images, max 5 MB               │
│     d) ensureAjustesBoardIntake():                       │
│        - Busca quadro "Ajustes e Erros" (board_type     │
│          = 'ajustes') por organization_id               │
│        - Se não existe, cria com 3 colunas:             │
│          "A Fazer" (pos 0), "Em Andamento" (pos 1),     │
│          "Concluído" (pos 2)                             │
│        - Retorna boardId + columnId da coluna "A Fazer" │
│     e) Cria card na tabela `tasks` com título formatado:│
│        "[Bug] Título" / "[Sugestão] Título" /           │
│        "[Dúvida] Título"                                │
│     f) Se tem print: upload para Supabase Storage       │
│        (bucket "org-media", path: {orgId}/ajuda/{id})   │
│     g) Insere em `task_bug_reports`:                    │
│        task_id, report_type, description,                │
│        screenshot_url, page_url, reported_by             │
└──────────────────┬──────────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────────┐
│  5. RESULTADO: card aparece no quadro "Ajustes e Erros" │
│     Visível APENAS para role "desenvolvedor"            │
│                                                          │
│     No Kanban:                                           │
│     - Card mostra título + ícone de print (se anexado)  │
│     - Clicando: abre modal com BugReportPanel           │
│                                                          │
│     No Modal (BugReportPanel):                          │
│     - Badge colorido: "Reportado como erro/sugestão/    │
│       dúvida"                                           │
│     - Nome de quem reportou                             │
│     - Descrição completa                                │
│     - Página de origem (se informada)                   │
│     - Print clicável (abre em nova aba)                 │
│     - SE tipo == "duvida":                              │
│       → Textarea "Resposta" + botão "Salvar resposta"   │
│       → Salva via answerTaskBugReport()                 │
│       → Label: "(guardada como base pra um FAQ futuro)" │
└─────────────────────────────────────────────────────────┘
```

### 4.2. Resposta a Dúvidas

```
DESENVOLVEDOR ABRE CARD "DÚVIDA" NO KANBAN
  └── BugReportPanel mostra pergunta + textarea

DESENVOLVEDOR ESCREVE RESPOSTA:
  └── answerTaskBugReport(taskId, answer)
      a) Autentica
      b) Valida: resposta >= 2 chars
      c) UPDATE task_bug_reports SET:
         answer = trimmed,
         answered_at = now(),
         answered_by = adminUser.id

RESULTADO: pergunta + resposta ficam guardadas
juntas em task_bug_reports, prontas pra virar
"pergunta frequente" publicada.
```

---

## 5. Decisões de Design Chave

1. **Extensão, não substituição:** O sistema de ajuda cria cards no Kanban existente (`tasks` + `task_bug_reports`), não um sistema paralelo. Aproveita drag-and-drop, colunas, subtarefas e anexos já existentes.

2. **Schema separado para dados extras:** `task_bug_reports` é tabela separada de `tasks` porque o Kanban genérico foi desenhado sem campo de descrição.

3. **Dúvida como base para FAQ futuro:** Quando alguém reporta uma dúvida e um dev responde, a pergunta+resposta ficam guardadas juntas, prontas pra virar "pergunta frequente" publicada sem reescrever nada.

4. **Auto-detecção de página:** O formulário usa `document.referrer` para sugerir automaticamente em qual página o usuário estava antes de abrir a Ajuda.

5. **Colar é o caminho mais rápido:** Print aceita Ctrl+V (Win+Shift+S → cola direto).

6. **Quadro singleton por organização:** `ensureAjustesBoardIntage()` garante que existe exatamente um quadro "Ajustes e Erros" por org, com tratamento de corrida (race condition).

7. **Visibilidade restrita:** O quadro "Ajustes e Erros" é visível apenas para a role `desenvolvedor`.

---

## 6. Integrações Externas

| Integração | Status | Uso |
|-----------|--------|-----|
| **Supabase Storage** | Ativo | Upload de screenshots (bucket `org-media`, path `{orgId}/ajuda/`) |
| **Groq API** | Ativo | IA para marketing (e futuramente chat) |
| **Gemini API** | Ativo | Fallback de IA |
| **Ollama** | Ativo | IA local como último recurso |
| **Resend** | Planejado | Emails de alerta do chat IA |
| **OpenAI** | Planejado | Chat IA (GPT-4o-mini) |

**Não há integração com email, WhatsApp, ou qualquer canal externo no sistema de ajuda atual.** Tudo é interno ao admin.

---

## 7. O que Implementar no MeuJudi

### Funcionalidades core (mínimo viável)

1. **Formulário de report** — tipo (bug/sugestão/dúvida), título, descrição, print (Ctrl+V), auto-detecção de página
2. **Server action** — criar card no Kanban + salvar dados extras em tabela separada
3. **Visualização no Kanban** — card com ícone de print, modal com detalhes
4. **Resposta a dúvidas** — textarea para dev responder, salvar em `answered_at`/`answered_by`

### Funcionalidades extras (futuro)

5. **FAQ público** — converter dúvidas respondidas em FAQ acessível pelos usuários
6. **Chat IA** — botão flutuante com RAG para responder dúvidas automaticamente
7. **Notificações** — alertar devs quando novo report é criado

### Adaptações para o MeuJudi

- O MeuJudi não tem sistema de Kanban como o EBP. Alternativas:
  - **Opção A:** Criar um mini-kanban específico para reports (simpler)
  - **Opção B:** Usar uma tabela/lista com filtros (mais simples de implementar)
  - **Opção C:** Integrar com o sistema de tarefas se existir
- A tabela `task_bug_reports` pode ser adaptada como `support_reports` sem dependência de Kanban
- O upload de screenshot pode usar Supabase Storage ou pasta local

---

*Análise realizada em 27/08/2026*
