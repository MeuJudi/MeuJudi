# Elementos de UI do MeuJudi (o que existe hoje, tela por tela)

Complementa `glossario-ui-geral.md` (lista geral de tudo que pode existir numa UI). Aqui só o que **existe** no MeuJudi, com os textos reais das telas.

---

# PARTE 1 — App do escritório

# Inventário de elementos de UI — Área do Escritório (tenant)

Fonte: código em `src/components/tenant`, `src/components/ui`, `src/components/submit-button.tsx` e `src/app/(platform)/**`. Rótulos entre aspas foram copiados do código (alguns aparecem sem acento no app, ex.: "Audiencia", "Relatorios"; mantive como está). Cores usam os nomes da paleta do app: **dourado** (brass), **verde** (moss), **vinho** (wine, o "vermelho escuro" do sistema), **azul-marinho** (sidebar), **cinza/neutro** (surface-muted). Na paleta Padrão: dourado `#9a6a22`, verde `#4b6b4e`, vinho `#7a2e2e`.

---

## 1. Vocabulário geral

| Termo | O que é | Exemplo no MeuJudi |
|---|---|---|
| Barra lateral (Sidebar) | Menu fixo na esquerda com as áreas do sistema | Monitoramento, Agenda, Tarefas... |
| Barra superior (Topbar/Header bar) | Faixa no topo do conteúdo com busca, filtro e perfil | Campo "Buscar processo, cliente ou tarefa...", sino, foto |
| Cabeçalho da página (Page header) | Título grande + frase explicativa + selos à direita | "Tarefas" + "Organize o trabalho interno..." + selo "3 tarefas" |
| Cartão (Card) | Caixa branca com borda que agrupa conteúdo | Cada processo na lista; cada bloco da tela Segurança |
| Cartão de métrica (Stat card) | Cartão com um número grande e um rótulo | "Processos ativos 12" no Monitoramento |
| Selo (Badge) | Etiqueta pequena e arredondada com texto curto | "TJPR", "Ativo", "Alta", "custom" |
| Selo de status | Badge cuja cor indica situação | "Ativo" (dourado), "Concluído" (verde) |
| Janela modal (Modal/Dialog) | Janela que abre por cima da tela e escurece o fundo | "Novo evento", detalhes do processo, "Adicionar cliente" |
| Diálogo de confirmação (Alert dialog) | Modal pequeno que pergunta "tem certeza?" | "Excluir coluna", "Confirmar alteracao de audiencia" |
| Confirmação do navegador (confirm nativo) | Caixinha simples do próprio navegador (não estilizada) | "Tem certeza que deseja remover este membro do escritório?" |
| Abas (Tabs) | Botões lado a lado que trocam o conteúdo abaixo | Dados / Processos / Histórico em Cliente; Resumo / Movimentações... no processo |
| Alternador de visualização (View toggle / Segmented control) | Grupo de botões onde só um fica ativo | Lista / Quadro / Mural |
| Quadro Kanban | Colunas lado a lado com cartões que se arrastam | Quadro de processos, tarefas e clientes |
| Coluna (Column/Lane) | Uma "raia" do Kanban com nome, contador e cartões | "Em andamento", "Concluídas" |
| Alça de arrastar (Drag handle) | Ícone de seis pontinhos (⋮⋮) para pegar e mover | No topo de cada cartão/coluna do Kanban |
| Campo de busca (Search input) | Caixa com lupa e sugestões que aparecem ao digitar | "Buscar processo, cliente ou tarefa..." |
| Menu suspenso (Popover/Dropdown) | Caixinha que abre colada a um botão | Seletor "Todos / Meus casos"; menu do perfil |
| Lista suspensa (Select/Combobox) | Campo que abre uma lista de opções | "UF", "Papel", "Prioridade", "Coluna" |
| Interruptor / Botão de alternar (Toggle) | Botão que liga/desliga algo | Olho em Honorários (Ativar/Desativar); "Público / So eu" |
| Caixa de seleção (Checkbox) | Quadradinho marcável | Itens do Checklist da tarefa; seções do "Baixar relatório" |
| Faixa de aviso (Banner/Alert) | Barra larga colorida no topo do conteúdo | "Manutenção programada", "MeuJudi Sync está offline" |
| Mensagem de erro/sucesso (Inline alert/Toast-like) | Caixinha colorida dentro da tela após uma ação | "Perfil salvo com sucesso!" (verde) |
| Estado vazio (Empty state) | Aviso quando não há dados | "Nenhum processo monitorado ainda" |
| Linha do tempo (Timeline) | Lista vertical com bolinhas e datas | "Atividade recente" no modal do processo |
| Paginação (Pagination) | Controles Anterior / Próxima com "Página X de Y" | Monitoramento |
| Tabela (Table) | Linhas e colunas de dados | OABs; Convites (Team) |
| Etapas (Stepper/Wizard) | Indicador 1-2-3 de passos | Onboarding: Escritório > Seus dados > Equipe |
| Botão fantasma (Ghost button) | Botão sem borda nem fundo, só texto/ícone | "Desativar", "Remover" em Equipe |
| Variante de botão | Estilo do botão: Padrão (preenchido), Contorno (outline), Destrutivo, Secundário, Fantasma (ghost), Link | "Salvar alterações" (padrão dourado); "Cancelar" (contorno) |
| Skeleton / Carregando (Loading state) | Retângulos cinza pulsando enquanto a tela carrega | `loading.tsx` de Agenda, Clientes, Monitoramento |
| Tooltip (dica ao passar o mouse) | Texto que aparece ao pairar (atributo `title`) | "Limpar busca", "Arraste para remarcar" |
| Avatar | Foto redonda ou iniciais do usuário | Canto direito da topbar; responsáveis nas tarefas |
| Zona de perigo (Danger zone) | Bloco destacado para ações irreversíveis | "Zona de perigo" em Segurança |

### Componentes-base (`src/components/ui`)

| Arquivo | Nome de UI | Detalhe |
|---|---|---|
| `button.tsx` | Botão (Button) | Variantes: padrão, destrutivo, contorno, secundário, fantasma, link. Tamanhos: padrão, pequeno (sm), grande (lg), ícone. |
| `badge.tsx` | Selo (Badge) | Variantes: padrão (cor principal), secundário, contorno, destrutivo. |
| `card.tsx` | Cartão (Card) | Partes: Cabeçalho, Título, Descrição, Conteúdo. Sombra aumenta ao passar o mouse. |
| `dialog.tsx` | Janela modal | Fundo escuro 80%, botão "X" no canto superior direito, Cabeçalho/Título/Descrição/Rodapé. |
| `alert-dialog.tsx` | Diálogo de confirmação | Igual ao modal, mas sem "X": só botões Cancelar + Ação. |
| `popover.tsx` | Menu suspenso (Popover) | Caixa flutuante ancorada a um gatilho. |
| `tabs.tsx` | Abas | Barra cinza com aba ativa branca e texto dourado. |
| `select.tsx` | Lista suspensa estilizada | Usada só no modal de Tarefa (Prioridade, Responsável, Coluna). Outras telas usam `<select>` nativo. |
| `input.tsx` | Campo de texto (Input) | Altura 40px, anel de foco. |
| `password-input.tsx` | Campo de senha | Ícone de olho para mostrar/ocultar ("Mostrar senha"/"Ocultar senha"). |
| `search-input.tsx` | Campo de busca com sugestões | Ver "Elementos compartilhados". |
| `label.tsx` | Rótulo de campo (Label) | Texto acima do campo. |
| `error-boundary.tsx` | Tela de erro de renderização | Caixa "Erro de renderização" com mensagem técnica, detalhe "Stack" expansível e botão "Tentar novamente". Envolve todo o conteúdo do escritório. |
| `components/submit-button.tsx` | Botão de envio | Botão de largura total; enquanto envia troca o texto por "Enviando..." (ou outro `loadingText`) e some a seta. Usado em formulários de login/cadastro (fora do escopo do escritório; não aparece nas telas internas lidas). |

---

## 2. Elementos compartilhados (aparecem em quase todas as telas do escritório)

Arquivo principal: `src/components/tenant/tenant-shell.tsx`, montado por `src/app/(platform)/(tenant)/layout.tsx`.

### 2.1 Barra lateral (Sidebar) — esquerda
- Cor de fundo azul-marinho (muda com o tema). No celular vira uma faixa horizontal no topo; ícones sem texto em telas pequenas.
- **Logo MeuJudi** no topo — link para `/monitoramento`.
- **Itens do menu** (ícone + texto; item ativo fica com fundo claro e texto dourado): "Monitoramento", "Agenda", "Tarefas", "Clientes", "Relatorios", "Financeiro".
- **Item "Configuracoes"** (ícone de engrenagem) fixo no rodapé da barra, separado por uma linha.
- Não existe botão "Ajuda" na sidebar: Ajuda é uma **aba dentro de Configurações** (ver seção 9.9).

### 2.2 Barra superior (Topbar) — topo do conteúdo
Da esquerda para a direita:
1. **Campo de busca global** — placeholder "Buscar processo, cliente ou tarefa...". Busca no servidor a partir de 2 letras (espera 0,3 s). Abre lista de resultados agrupada por tipo (títulos "Processos", "Clientes", "Tarefas", "Agendas", "Honorários"), com ícone colorido, destaque amarelado no trecho encontrado, ícone de seta no item ativo; navega com ↑ ↓ Enter Esc. Sem resultado: `Nenhum resultado para "..."`. Botão "X" (tooltip "Limpar busca") limpa. Ícone de lupa vira spinner girando enquanto busca.
2. **Seletor Todos / Meus casos** (Popover) — botão com ícone de olho ("Todos") ou de pessoa ("Meus casos"); ao clicar abre menu com "Todos os casos" e "Meus casos". Muda o parâmetro `?scope=` da URL. **Escondido para o perfil "staff"** (equipe administrativa). Só filtra de verdade em Monitoramento e Agenda (Tarefas/Clientes recebem o parâmetro mas a lista não usa).
3. **Sino de notificações** — botão quadrado com selo dourado "3". Ao passar o mouse abre um painel "Notificações" com 3 itens e o link "Ver todas as notificações". **É MOCK/placeholder:** os itens são fixos de exemplo ("Prazo de Recurso INSS amanhã", "Novo cliente Maria Santos cadastrado", "Processo 0009876-54.2024.8.16.0002 movimentado") e o "3" e o link não fazem nada. A aba Configurações > Notificações também diz "Em breve".
4. **Menu do perfil** (Popover simples) — botão com avatar redondo (foto ou iniciais) + nome (some em telas pequenas). Abre caixa com nome e cargo (ex.: "Sócio(a)"), links "Meu Perfil" e "Configurações", e botão "Sair" (texto na cor vinho; vira "Saindo..." ao clicar).

### 2.3 Faixas de aviso (Banners) — acima do conteúdo da tela
| Faixa | Texto | Quando aparece | Cor |
|---|---|---|---|
| Banner de modo suporte | "Modo suporte: [admin] está atuando como [usuário]. Ações feitas agora ficam registradas em nome dessa pessoa." + link "Sair e voltar ao Super Admin" | Quando um super admin está "logado como" o usuário (impersonation). Fica **acima da topbar**. | Âmbar (amarelo) |
| Banner de manutenção | Título "Manutenção programada", a mensagem, e "Início: data/hora" | Existe manutenção futura cadastrada para o escritório (não aparece para super admin). Abaixo da topbar. | Âmbar |
| Banner Sync offline (`cs-status-banner.tsx`) | "MeuJudi Sync está offline. As consultas do Mural aguardando este escritório ficarão pendentes." + link "Ver conexão" (vai para Configurações > MeuJudi Sync) | Há ao menos um dispositivo pareado e todos estão offline. Verifica a cada 30 s. | Âmbar |

### 2.4 Área de conteúdo
- Tudo fica dentro de uma **rede de segurança de erro** (Error boundary): se uma tela quebrar, aparece a caixa "Erro de renderização" com botão "Tentar novamente".
- **Cabeçalho de página** padrão: título grande (fonte "display"), frase cinza embaixo, selos/botões à direita.
- **Tela de carregamento (Skeleton)**: `loading.tsx` existe em Agenda, Clientes e Monitoramento (barras cinza pulsando).

### 2.5 Modal "Detalhes do processo" (`process-details-modal.tsx`) — usado em Monitoramento e Agenda
Abre ao clicar num processo (ou em evento da agenda ligado a processo). Janela grande, com rolagem interna.
- **Cabeçalho**: selo de situação ("Ativo", "Suspenso", "Arquivado", "Concluído" ou "Carregando"), número CNJ em fonte monoespaçada, "Sigilo nível N" (com cadeado, se houver), classe do processo (título grande), linha "tribunal · grau · sistema". Botão "X" no canto.
- **Faixa de 3 sinais (Signals)**: "Próximo prazo", "Próxima audiência", "Última movimentação" — cada um com ícone, valor e legenda (ex.: "Nenhum prazo informado").
- **Abas** (barra com sublinhado): "Resumo", "Movimentações", "Agenda", "Mural", "Documentos".
  - **Resumo**: painel "Partes e processo" (Autor, Réu, Órgão julgador, Magistrado, Classe processual, Formato, Data de ajuizamento, Valor da causa, Origem; embaixo, selos de tags ou "Sem tags cadastradas."); painel "Advogados identificados" (avatar/iniciais, nome, selo "Principal informado pela fonte", "OAB xxx / UF"; "Fontes de dados atualizadas" com selos Mural / DataJud / PDPJ/CS; nota "Últimas sincronizações: Mural..."); linha do tempo "Atividade recente" (5 itens mais novos misturando movimentações, agenda e mural).
  - **Movimentações** / **Agenda** / **Mural**: linha do tempo ("Movimentações do processo", "Agenda vinculada", "Comunicações do Mural"). Cada item: bolinha, título, data à direita, texto, selo de fonte (DataJud, Mural, PDPJ/CS, Manual, Escritório, Público). Item com prazo fatal/prazo de agenda fica com fundo dourado claro e ícone de alerta. Evento de audiência com link mostra botão-selo "Entrar na audiência". Vazios: "Nenhuma movimentação vinculada.", "Nenhum evento vinculado.", "Nenhuma comunicação vinculada."
  - **Documentos**: painel "Documentos" com cartões por arquivo (nome, tipo · data, selos de resumo extraído como "Prazo: 15 dias", "Menciona audiência"), e dois mini-botões **"Visualizar"** (abre PDF em nova aba) e **"Baixar"**; mostra mensagens de progresso ("Avisando o MeuJudi Sync...", "Buscando o documento no PDPJ...") e erros em texto pequeno. Vazio: "Nenhum documento encontrado".
- **Rodapé**: mensagem de status à esquerda (resultado da sincronização) + botões contorno **"Mural"** e **"DataJud"** (ícone girando; forçam sincronização daquela fonte), **"Copiar CNJ"** (vira "Copiado"), e botão principal **"Fechar"**.

### 2.6 Componente de tema: "Aparência" (`appearance-settings.tsx`)
Seletor de paletas em grade: bolinhas coloridas com o nome — "Padrão", "Escuro", "Rosa", "Lavanda", "Esmeralda", "Oceano", "Âmbar" — com check na ativa, mais cartão "Pré-visualização" (miniatura com "Botão" e 4 bolinhas). **Observação:** este componente existe no código mas não foi encontrado sendo usado nas telas lidas; a tela real de tema está em Meu perfil (seção 9.1, `AparenciaSection`).

---

## 3. Monitoramento (`/monitoramento`) — 1º item do menu

Arquivos: `monitoramento/page.tsx`, `monitoramento-view.tsx`; subpáginas `revisao/` e `sugestoes-cliente/`. Todo o conteúdo é um grid com a **coluna principal** e, à direita (telas largas), o painel "Hoje".

### Cabeçalho
| Elemento | Rótulo | Onde | O que faz |
|---|---|---|---|
| Título + descrição | "Monitoramento de processos" / "Atualizacoes dos tribunais, movimentacoes novas, prazos e comunicacoes publicas vinculadas ao escritorio." | Topo | Identifica a tela |
| Selo verde (por OAB) | "OAB 12345/PR validada" (tooltip "Validado em data/hora") | Topo direito | Mostra que a OAB foi confirmada pelo ConfirmADV |
| Selo verde | "N processos ativos" | Topo direito | Total de processos ativos |
| Faixa de erro | Mensagem de erro do servidor | Abaixo do cabeçalho | Só aparece se algo falhar ao carregar |
| Aviso grande tracejado (Banner de onboarding) | "Nenhum processo ainda — instale o MeuJudi Sync pra começar" + botão redondo "Baixar o MeuJudi Sync" | Só quando o escritório tem 0 processos | Leva a Configurações > MeuJudi Sync |

### Cartões de métrica clicáveis (também são filtros)
Cinco cartões; clicar liga/desliga o filtro (fica dourado quando ativo; dá para combinar vários).
| Rótulo | Filtra |
|---|---|
| "Processos ativos" | status Ativo |
| "Não lidos (7d)" | processos com movimentações novas (7 dias) |
| "Prazos próximos" | prazo nos próximos 30 dias |
| "Urgentes hoje" | prazo é hoje |
| "Encerrados / arquivados" | Concluído ou Arquivado |

### Indicador do Mural (linha discreta, só se já houve sincronização)
- Sincronizando: "Mural sincronizando... OAB 12345/PR" (ícone girando, dourado)
- Ocioso: "Mural: X recebidas, Y novas — há Nmin" (check verde)
- Erro: "Mural: falha na sincronização" (cor vinho)

### Cartão de ferramentas (Card com alternador + busca + botão)
| Elemento | Rótulo | O que faz |
|---|---|---|
| Alternador de visualização | "Lista" · "Quadro" · "Mural" (padrão: Lista) | Troca entre lista de cartões, Kanban e comunicações do Mural |
| Campo de busca/filtro | placeholder "Filtrar por CNJ, parte, tribunal ou tag" | Filtra na hora a lista atual (e também mostra sugestões do servidor) |
| Botão contorno | "Sincronizar agora" (ícone gira enquanto roda) | Dispara DataJud + Mural + PDPJ ao mesmo tempo |
| Caixa de mensagem de sincronização | Ex.: "DataJud iniciado · Mural enfileirado (2 OABs) · PDPJ enfileirado (10 processos)" ou "DataJud em segundo plano: X de Y processos consultados..." | Mostra o andamento/resultado da sincronização |

### Visualização "Lista"
- **Cartão de processo (Process card)**: linha com CNJ (monoespaçado); selo vinho contornado **"N nova(s)"** (movimentações não lidas); título; última movimentação (ou partes "Autor x Réu"); ícones "Prazo: dd/mm/aaaa" e "Audiencia: dd/mm/aaaa"; à direita o selo de contorno com o **tribunal** e o **selo de situação**. Clicar abre o modal de detalhes (2.5).
- **Cores do selo de situação**: "Ativo" dourado; "Suspenso" cinza; "Arquivado" azul-marinho suave; "Concluído" verde.
- Estado vazio (Empty state): "Nenhum processo monitorado ainda" — "Quando processos forem cadastrados, capturados pelo CS/PDPJ ou vinculados pelo DataJud/Mural, eles aparecerao aqui com status, prazos e movimentacoes."

### Visualização "Quadro" (Kanban)
- **Coluna**: alça "Arrastar coluna"; bolinha de cor; nome (clique para renomear, tooltip "Clique para renomear"); contador de processos; texto "Arraste processos para esta coluna" (vira mini-botões ✓ e ✕ durante a edição do nome); botão lixeira (cor vinho) para excluir coluna; dentro, cartões compactos com alça "Arrastar processo"; coluna vazia mostra "Solte processos aqui."
- **Coluna fantasma tracejada** no fim: "Adicionar coluna" / "Organize o fluxo do escritório" → ao clicar vira campo "Nome da coluna..." com botões "Criar coluna" e "Cancelar".
- Dá para **arrastar** colunas (reordenar) e processos (mudar de coluna); arrastar o fundo do quadro rola na horizontal. Cartão flutua levemente inclinado enquanto arrasta (DragOverlay).
- **Diálogo "Excluir coluna"** (Alert dialog): título com ícone de alerta; se a coluna tem processos: "Os processos desta coluna precisam ser movidos para outra coluna antes da exclusão." + lista "Coluna destino" + botões "Cancelar" / "Mover e excluir"; se vazia: "Tem certeza que deseja excluir esta coluna vazia?" + "Cancelar" / "Excluir". (Coluna vazia é excluída direto, sem diálogo.)

### Visualização "Mural"
- Lista de cartões: título da comunicação, nome do processo (ou "Sem processo vinculado"), selo de contorno com o tribunal, selo dourado com a data. Vazio: "Nenhuma comunicacao do Mural vinculada ao escritorio ainda."

### Paginação (rodapé da Lista e do Quadro)
"Mostrando 1-40 de N processos" + botões "Anterior" / "Próxima" + "Página X de Y" (40 por página).

### Painel lateral "Hoje" (`TodayAgendaPanel`, direita, fixo ao rolar)
- Título "Hoje" + data por extenso + ícone de calendário.
- Linha do tempo do dia: hora, bolinha colorida por tipo (Audiência dourado, Prazo vinho, Reunião verde), tipo em negrito ("Audiencia"/"Prazo"/"Reuniao"/"Evento"), link para o processo (abre modal) e título. Vazio: "Nenhum evento neste dia."
- **Mini-calendário**: setas "Mes anterior"/"Proximo mes", nome do mês, letras S T Q Q S S D, dia selecionado em dourado, hoje com anel, pontinho vinho nos dias com eventos.
- Link "Ver agenda completa" → `/agenda`.

### 3.1 Central de Revisão (`/monitoramento/revisao`) — sem link no menu (acesso só por URL)
- Título "Central de Revisão" + explicação ("Itens que o sistema não teve certeza suficiente pra decidir sozinho...").
- Estado vazio: "Nenhum item pendente. Tudo revisado!"
- **Cartão de item**: "Processo [CNJ] — campo: [campo]"; **selo âmbar** "Confiança [nível]" com ícone de alerta; **citação em bloco (Blockquote)** com o trecho destacado do texto; linha "O sistema entendeu: ..."; botões **"Confirmar"** e **"Corrigir"** (Corrigir abre campo de texto + botão "Salvar correção").

### 3.2 Sugestões de cliente (`/monitoramento/sugestoes-cliente`) — sem link no menu
- Título "Sugestões de cliente" + explicação. Vazio: "Nenhuma sugestão pendente."
- **Cartão de sugestão**: "Processo [CNJ] — autor/réu: [nome]"; selo de contorno "cliente parecido" (ícone de link) ou "cliente não encontrado" (ícone de pessoa+).
  - Parecido: "Parece ser o cliente **X** (NN% parecido)" + botões "Vincular" / "Não é esse cliente".
  - Não encontrado: "Nenhum cliente cadastrado com nome parecido." + botões "Criar cliente "Nome" e vincular" / "Ignorar".

---

## 4. Agenda (`/agenda`) — `agenda-calendar.tsx`

| Elemento | Rótulo | O que faz |
|---|---|---|
| Cabeçalho | "Agenda" / "Prazos, audiencias e compromissos do escritorio com remarcacao por arraste, feriados e responsaveis por cor." | Título |
| Botão principal | "Novo evento" (+) | Abre o modal "Novo evento" |
| Selo verde | "N evento(s) no periodo" | Contagem do que está filtrado |
| Navegação de período | Setas "Periodo anterior" / "Proximo periodo", título do mês (ou "dd/mm - dd/mm de aaaa"), botão "Hoje" | Anda no tempo |
| Alternador Mês/Semana | "Mes" · "Semana" (padrão Mês) | Troca a grade |
| Alternador de agrupamento | "Processos" · "Clientes" (padrão Processos) | **Processos** mostra só Audiências e Prazos; **Clientes** mostra só Reuniões |
| Indicador "Salvando..." | texto pequeno | Aparece ao gravar |
| Legenda (Legend) | bolinhas: "Prazo" (vinho), "Audiencia" (dourado), "Reuniao" (verde), ícone "Feriados e datas especiais" | Explica as cores |

### Grade "Mês" (Calendar grid)
- Cabeçalho Dom Seg Ter Qua Qui Sex Sab; 42 células de dia. Cada dia: número (hoje = círculo com borda dourada), contador cinza de eventos, etiquetas de feriado (ex.: "Tiradentes", "Natal", em vinho; lista fixa de 8 feriados nacionais), até 3 **pílulas de evento** e "+N eventos" quando passam de 3. Dia selecionado tem contorno; dias fora do mês ficam acinzentados.
- **Pílula de evento (Event pill)**: alça de arrastar, bolinha do responsável (foto ou iniciais, cor própria), título e hora. Cor pelo tipo: Prazo vinho, Audiência dourado, Reunião verde, Outro cinza. Clicar abre o modal do processo (se tiver). Tooltip: "Arraste para remarcar" (ou "Arraste para criar lembrete interno" se for data oficial).

### Grade "Semana"
- Colunas Seg–Dom com número do dia, coluna "Hora" (08:00 a 18:00), pílulas posicionadas pela hora; dia sem evento mostra etiqueta tracejada "Solte aqui".

### Arrastar e soltar (Drag & drop) e o diálogo de proteção
- Arrastar pílula para outro dia remarca. Regra:
  - Evento **manual** que não é audiência/prazo → move direto.
  - Audiência/prazo manual ou evento de integração → abre confirmação.
  - Audiência/prazo vindo de fonte oficial → **bloqueado** (data protegida).
- **Diálogo de confirmação (MoveGuardModal)**: título "Data oficial protegida" / "Confirmar alteracao de audiencia" / "Confirmar alteracao de prazo" / "Confirmar alteracao sensivel"; texto explicativo; caixa cinza com título do evento e "Origem: … · Tipo: … · Nova data: …"; botões "Cancelar", **"Criar lembrete interno"** (cria um novo evento interno na data nova) e, se permitido, **"Mover mesmo assim"**.

### Painel "Eventos do dia" / "Eventos por cliente"
- Card abaixo do calendário com ícone de lista, título (muda conforme o agrupamento) e a data selecionada. Vazio: "Nenhum evento neste dia. Arraste um card para esta data quando precisar remarcar."
- **Linha de evento (Event row)**: título, link do processo (abre modal) ou nome do cliente ou descrição ("Sem vinculo"), avatar + nome do responsável ("Sem responsavel definido"), e selos: tipo (colorido), horário (ícone de relógio), origem (ex.: "manual", ícone de calendário), e botão-selo "Entrar na audiência" quando há link de videoconferência. No modo Clientes, as linhas ficam agrupadas em caixinhas com o nome do cliente ("Sem cliente").

### Modal "Novo evento"
Título "Novo evento" / "Crie um novo evento na agenda do escritório."; campos: **Tipo** (lista: Reunião, Audiência, Prazo, Outro), **Título \*** (placeholder "Ex: Reunião com cliente"), **Descrição** (área de texto), **Data e hora de início \*** e **Data e hora de fim** (seletores datetime); botões "Cancelar" e "Criar evento" (desabilitado sem título/início).

---

## 5. Tarefas (`/tarefas`) — `tarefas-view.tsx` e `tarefa-modal.tsx`

### Página
| Elemento | Rótulo | O que faz |
|---|---|---|
| Cabeçalho | "Tarefas" / "Organize o trabalho interno do escritório em um quadro próprio, ligado ou não a processos." | Título |
| Selos | "Salvando..." (dourado, durante gravação) e "N tarefa(s)" (verde) | Status/contagem |
| Faixa de erro | "Não foi possível salvar no Supabase." + detalhe | Quando uma gravação falha (a ação é desfeita). *Obs.: no código o texto está com acentos corrompidos ("NÃ£o foi possÃ­vel"), provável bug de codificação.* |
| 3 cartões de métrica (não clicáveis) | "Total", "Em andamento", "Concluídas" | Contam tarefas (as duas últimas procuram colunas cujo nome contenha "andamento"/"conclu") |
| Alternador de visualização | "Quadro" · "Lista" (padrão Quadro) | Kanban ou lista |
| Campo de busca | placeholder "Filtrar por titulo ou prioridade" | Filtra por título/descrição/prioridade |

### Quadro Kanban de tarefas
- **Coluna**: igual às outras (alça "Arrastar coluna", bolinha, nome clicável, contador, botão lixeira), com dois extras: botão **"+"** (tooltip "Adicionar tarefa") que abre mini-formulário no fim da coluna (campo "Nome da tarefa...", botões "Criar" / "Cancelar"); texto "Arraste tarefas para esta coluna".
- **Cartão de tarefa (Task card)**: alça "Arrastar tarefa"; título (fica riscado e verde em coluna "Concluída", com check redondo verde, tooltip "Concluída"); descrição (2 linhas); selos: **prioridade** ("ALTA" vinho, "MÉDIA" dourado, "BAIXA" verde), data de vencimento, e **progresso do checklist** ("2/5"); no rodapé, pilha de avatares dos responsáveis + nome ou "N responsáveis". Clicar abre o modal da tarefa.
- Só aparecem tarefas de nível principal (subtarefas ficam dentro do modal).
- **Coluna fantasma**: "Nova coluna" (+) → campo "Nome da coluna..." + "Criar"/"Cancelar".
- **Diálogo "Excluir coluna"**: igual ao do Monitoramento, com "As tarefas desta coluna precisam ser movidas para outra coluna antes da exclusão." / "Coluna destino" / "Mover e excluir".
- Modo **Lista**: os mesmos cartões empilhados; vazio "Nenhuma tarefa encontrada."

### Modal da tarefa (`TarefaModal`) — janela larga com cabeçalho e rodapé fixos
- **Cabeçalho fixo**: botão **"Marcar como concluida"** (vira "Concluida" em verde; mostra "Sem coluna concluida" se não existir tal coluna); **lista de Prioridade** (Alta/Media/Baixa); botão **"Voltar para tarefa principal"** (só em subtarefa); botão vermelho-claro **"Excluir"** (exclui na hora, sem confirmação).
- **Título editável** grande (grava ao digitar). **Faixa de erro** "Nao foi possivel salvar esta alteracao." se falhar.
- **Grade de linhas de detalhe (DetailRow)**: "Criado por" (pílula com avatar), "Atribuicao" (pílulas com nome e lixeira "Remover atribuicao" + lista "Adicionar responsavel"; "Nenhuma pessoa atribuida."), "Visibilidade" (dois botões-toggle **"Publico"** / **"So eu"** — tarefa privada), "Coluna" (lista; some em subtarefa), "Processo vinculado" (só mostra o id, se houver).
- **Seções** (título + selo de contagem): **"Subtarefas"** (campo "Nova subtarefa" + botão +; lista clicável com check; "Nenhuma subtarefa criada."), **"Checklist"** (itens com caixa de seleção, texto editável e lixeira "Excluir"; campo "Novo item"), **"Descricao"** (área de texto "Do que se trata esta tarefa?"), **"Anexos"** (campo "Cole um link" + botão +; cada anexo com clipe, link externo e lixeira).
- **Rodapé fixo de comentários**: avatar, campo "Adicionar um comentario", botão de balão; abaixo, lista de comentários com nome do autor.
- **Indicador "Salvando..."** flutuante no canto inferior direito (spinner).
- Tudo grava automaticamente a cada alteração (não há botão Salvar).

---

## 6. Clientes (`/clientes` e `/clientes/[id]`)

### 6.1 Lista de clientes (`clientes-view.tsx`)
| Elemento | Rótulo | O que faz |
|---|---|---|
| Cabeçalho | "Clientes" / "Cadastro e relacionamento com cada cliente, organizados em um funil próprio do escritório." + selo verde "N cliente(s)" | Título/contagem |
| Cartões de métrica | "Clientes cadastrados", "Em atendimento" (coluna com "atendimento" no nome), "Novos contatos" (coluna com "novo" no nome) | Contagens. O 3º tem **botão flutuante redondo "+"** (tooltip "Adicionar cliente") que abre o modal |
| Alternador | "Lista" · "Quadro" (padrão Lista) | Troca a visualização |
| Campo de busca | "Filtrar por nome, email ou telefone" | Filtra clientes |

- **Cartão de cliente**: alça (só no Quadro, "Arrastar cliente"), nome (link para a ficha), **selo de status**, notas (2 linhas), e-mail (ícone envelope), telefone (ícone telefone), selo de contorno com CPF/CNPJ.
- **Selo de status (funil)**: "Lead" dourado · "Contato" azul-marinho · "Reunião" (reunião agendada) dourado forte · "Proposta" azul-marinho forte · "Fechado" verde · "Perdido" vinho.
- **Quadro Kanban de clientes**: colunas arrastáveis (nome clicável para renomear, contador, lixeira, "Arraste clientes para esta coluna"), coluna fantasma "Adicionar coluna" / "Organize o relacionamento" → "Nome da coluna..." / "Criar coluna" / "Cancelar". Diálogo "Excluir coluna" igual aos outros ("Os clientes desta coluna precisam ser movidos...").
- **Estado vazio (Lista)**: "Nenhum cliente encontrado."
- **Modal "Adicionar cliente"**: descrição "O novo cadastro entra automaticamente em "[1ª coluna]".", campos **Nome \***, **E-mail**, **Telefone** (placeholder "(00) 00000-0000"), **CPF/CNPJ** ("Opcional"); botões "Cancelar" e "Criar cliente" (vira "Criando...").

### 6.2 Ficha do cliente (`/clientes/[id]`, `cliente-detail.tsx`)
- **Cabeçalho**: seta de voltar para `/clientes`, nome (título), selo de status ("Lead", "Em contato", "Reunião agendada", "Proposta", "Fechado", "Perdido"), selo com CPF/CNPJ, selo com valor estimado em R$. À direita: botão contorno **"Editar"** (vira "Cancelar"), **"Salvar"** (só em edição; "Salvando..."), e botão lixeira em vermelho-claro (abre o diálogo de exclusão).
- **Abas (Tabs)**: "Dados", "Processos (N)", "Histórico (N)".
  - **Dados**: modo leitura (linhas com ícone: Nome, CPF/CNPJ, E-mail, Telefone, Criado em, Origem, Valor estimado, Notas) ou modo edição (campos Nome, CPF/CNPJ, E-mail, Telefone, **Status** (lista Lead/Em contato/Reunião agendada/Proposta/Fechado/Perdido), **Origem** (placeholder "Ex: indicação, Instagram, PJe"), **Valor estimado (R$)**, **Notas**). Campo vazio aparece como "—".
  - **Processos**: título "Processos vinculados" + botão **"Vincular processo"** que abre um painel tracejado com campo **"CNJ do processo"**, lista **"Vínculo"** (Autor, Réu, Representante, Terceiro) e botão "Vincular". Cada processo: CNJ formatado, "classe — autor x réu", selo de contorno com o vínculo, **selo azul "auto"** (vinculado automaticamente pelo sistema) e lixeira vermelha (desvincula, sem confirmação). Vazio: "Nenhum processo vinculado a este cliente."
  - **Histórico**: "Histórico de contatos" + botão **"Adicionar"**, que abre painel tracejado com lista **"Tipo"** (Nota, Ligação, E-mail, Reunião, WhatsApp, Outro), **"Título"** (placeholder "Ex: Ligação de follow-up"), **"Descrição (opcional)"** e botão "Salvar registro". Cada registro: emoji do tipo (📞 📧 🤝 📝 💬 📌), título, data/hora, descrição e "por [nome]". Vazio: "Nenhum registro de contato ainda."
- **Diálogo "Excluir cliente"**: "Tem certeza que deseja excluir este cliente? Esta ação não pode ser desfeita." com "Cancelar" / "Excluir".

---

## 7. Relatórios (`/relatorios`) — `relatorios-view.tsx`

| Elemento | Rótulo | O que faz |
|---|---|---|
| Cabeçalho | "Relatórios" / "Uma visão simples do que está em andamento no escritório e do que precisa de atenção." | Título |
| Selo verde | "Dados atualizados do escritório" | Informativo (fixo) |
| Botão contorno | "Baixar relatório" | Abre o modal de exportação |
| 4 cartões de métrica | "Processos em acompanhamento", "Prazos no período", "Tarefas abertas", "Movimentações novas" | Números-resumo (não clicáveis) |
| Cartão "Visão do período" | "Escolha até quando deseja acompanhar os próximos prazos." + alternador **"Próximos 7 dias" / "Próximos 30 dias" / "Próximos 90 dias"** | Define o período de "Prazos" |
| Gráfico de rosca (Donut chart) | "Processos por situação" — Em acompanhamento / Aguardando / Arquivado / Concluído, total no centro, legenda ao lado | Distribuição por status |
| Gráfico de barras horizontais (Bar chart) com % | "Processos por tribunal" — top 5, colunas "Tribunal / Volume de processos / %" e régua 0–máx. | Concentração por tribunal. Vazio: "Cadastre processos para visualizar esta distribuição." |
| Barras horizontais simples | "Tarefas por prioridade" — Alta / Média / Baixa | Vazio: "Ainda não há tarefas cadastradas." |
| Cartões comparativos (Comparison chart) | "Base de clientes" — "Clientes" x "Prazos no período" + rodapé "Período: selecionado acima" | Compara dois números |

- **Modal "Baixar relatório"**: "Escolha quais informações deseja incluir no arquivo."; 5 **caixas de seleção** (Resumo geral, Processos por situação, Processos por tribunal, Tarefas por prioridade, Base de clientes); contador "N linhas serão incluídas."; botões "Cancelar", **"Baixar CSV"** e **"Baixar PDF"**.
- As cores dos gráficos seguem a sequência dourado, verde, vinho, azul-marinho, escuro.

---

## 8. Financeiro (`/financeiro`) — `financeiro/page.tsx`

Tela **placeholder/"Em breve"** (sem dados reais).
- Cabeçalho "Financeiro" / "Uma visão organizada dos honorários, recebimentos e despesas do escritório." + selo dourado com relógio **"Em preparação"**.
- 3 cartões de métrica com valor "Em breve": "Recebimentos do mês", "Contas a vencer", "Despesas registradas".
- Cartão grande de apresentação: ícone de cifrão, título "Organização financeira, sem complicação", texto e caixa "Os dados aparecerão aqui assim que o módulo for liberado." (com check verde).
- 4 mini-cartões de recursos futuros: "Honorários e contratos", "Contas a receber", "Custas e despesas", "Visão do escritório".

---

## 9. Configurações (`/configuracoes`) — último item da sidebar

Layout (`configuracoes/layout.tsx`): título "Configurações" / "Gerencie seu perfil, dados do escritório, equipe e preferências." e uma **barra de abas (Tab bar / navegação secundária)** com sublinhado dourado na ativa. No celular vira uma **lista suspensa** (select) com as mesmas opções. Abrir `/configuracoes` redireciona para "Meu perfil".

Abas, em ordem: **"Meu perfil"**, **"Escritório"**, **"MeuJudi Sync"**, **"OABs"**, **"Honorários"**, **"Equipe"**, **"Segurança"**, **"Notificações"**, **"Ajuda"**.

> Escritório, MeuJudi Sync, Equipe e OABs (gestão) exigem perfil de **sócio/owner**. As abas aparecem para todos, mas as telas bloqueiam ou dão erro para quem não é owner.

### 9.1 Meu perfil (`perfil-form.tsx`)
- Título "Meu perfil" / "Gerencie suas informações pessoais."
- **Cartão de formulário**: faixas de mensagem ("Perfil salvo com sucesso!" verde; erro vermelho/vinho); **avatar** grande redondo (ícone de upload se vazio; spinner durante envio) + "Foto do perfil" / "PNG, JPG. Máximo 2MB." + botão contorno **"Alterar foto"** (vira "Enviando...").
- Campos: **Nome**, **Apelido** (dica "Será usado nas telas internas no lugar do nome completo."), **Email** (caixa cinza somente leitura, "O email não pode ser alterado."), **Telefone** (com máscara), **Papel** (selo dourado, ex.: "Sócio(a)"), **Sexo** (lista: Feminino / Masculino / Prefiro não informar — muda a forma do cargo), **OAB**, **UF da OAB**, **Membro desde** (somente leitura).
- Botão **"Salvar alterações"** (vira "Salvando...").
- **Cartão "Aparência"** (`AparenciaSection`): "Escolha o tema visual do sistema." — **seletor de paleta** com 7 bolinhas gradiente: "Padrão", "Escuro", "Rosa", "Lavanda", "Esmeralda", "Oceano", "Âmbar" (check na ativa; troca o tema na hora e guarda em cookie).

### 9.2 Escritório (`escritorio-form.tsx`, `escritorio-oab-status.tsx`)
- Título "Dados do escritório" / "Informações gerais do seu escritório." Se não achar: "Escritório não encontrado."
- **Formulário**: logo (upload) "Logo do escritório" / "PNG, JPG ou SVG. Máximo 2MB." + botão "Alterar logo"; campos **Nome do escritório**, **CNPJ** (00.000.000/0000-00), **Telefone**, **Cidade** ("Ex.: Curitiba"), **UF**, **Email do escritório** (contato@escritorio.com.br), **Criado em** (somente leitura); botão de salvar.
- **Cartão "Situação das OABs"** (`EscritorioOabStatus`): ícone de escudo, título, selo de contorno "N cadastrada(s)", botão fantasma de atualizar (ícone circular, tooltip "Atualizar"). Cada linha: **escudo verde/amarelo/vermelho/cinza** conforme a situação (regular/ativa = verde; suspensa/baixada/cancelada = vermelho; outra = amarelo; sem dado = cinza), nome oficial, "OAB nnn/UF · tipo de inscrição", situação em texto colorido ("Não validada" se vazio) e "validado há ...". Vazio: "Nenhuma OAB validada ainda. Vá em OABs para validar." (link). Carregando: "Carregando..." com spinner.

### 9.3 MeuJudi Sync (`meujudi-cs/`)
- **Seção "Download do MeuJudi Sync"** (cartão): explicação do app de desktop. Com versão publicada: ícone verde, "Versão disponível: vX.Y.Z", tamanho, changelog, botão **"Baixar MeuJudi Sync"**, "Publicado em ...", e caixinha informativa (ícone "i") "Após instalar, volte aqui e gere um código de pareamento...". Sem versão: "Nenhuma versão disponível" / "O administrador ainda não publicou uma versão para download. Volte em breve."
- **Seção "Parear o MeuJudi Sync"**: texto "Gere um codigo para conectar o aplicativo instalado no computador do escritorio. O codigo expira em 10 minutos." + botão dourado **"Gerar codigo"** (vira "Gerando..."). Ao gerar: caixa com "Digite no CS ou escaneie", **código grande** em fonte monoespaçada, "Valido ate HH:MM" e **QR Code**.
- **Seção "Dispositivos pareados"**: "O status e atualizado automaticamente enquanto o MeuJudi Sync estiver aberto." (atualiza a cada 10 s). Vazio: "Nenhum dispositivo pareado ainda." Cada dispositivo: nome, **selo "Online" (verde) / "Offline" (cinza)**, versão "vX", "Ultimo heartbeat: ...", "Ultima atividade: ... · Tarefas: N" e botão **"Revogar"** (cor vinho; abre confirmação nativa "Revogar este dispositivo? Ele precisara ser pareado novamente.").

### 9.4 OABs (`oabs/`)
- Título "OABs do escritório" / "Lista de inscrições (OAB) vinculadas a este escritório."
- **Tabela (Table)** com colunas "OAB", "Vinculado a" (nome + e-mail, ou nome do escritório e "CNPJ do escritório"), "Tipo" (**selo azul "Pessoal"** ou **selo âmbar "Institucional"**), "Ações". Só OABs institucionais têm link **"Excluir"** (vermelho; abre confirmação nativa "Tem certeza que deseja excluir esta OAB do escritório?"; mostra "Excluindo..."). Vazio: "Nenhuma OAB vinculada ao escritório. Cadastre abaixo."
- **Cartão "Adicionar OAB do escritório"**: campo "Número da OAB", lista "UF", botão **"Adicionar"** (com +). Mensagem de sucesso: "OAB adicionada. Clique em **Validar OAB** para confirmar a situação na base oficial." — *observação: não existe botão "Validar OAB" nesta tela; a validação é feita em Equipe (botão "OAB") ou na tela Validação de OAB.*
- Não-owner vê faixa âmbar "Apenas o owner pode gerenciar as OABs do escritório."; erros aparecem em caixa com fonte técnica ("Erro ao listar OABs", "Erro inesperado").

### 9.5 Honorários (`honorarios-view.tsx`)
- Título "Tabela de honorários sugeridos" / "Baseada na tabela da OAB. Edite o valor do escritório por serviço."
- **Estado vazio inicial**: "Sua tabela ainda não foi populada." + botão **"Popular tabela com sugestões da OAB"**.
- **Botões do topo**: **"Serviço custom"** (abre formulário) e **"Resetar tabela"** (confirmação nativa: "Isso vai apagar todos os valores customizados e restaurar a tabela original. Continuar?").
- **Formulário "Serviço custom"** (cartão): **Categoria** (lista: Consultoria, Petição, Audiência, Recurso, Contrato, Direito do Trabalho, Civil, Família, Penal, Tributário, Empresarial, Consumidor, Imobiliário, Extrajudicial), **Serviço** (placeholder "ex: parecer_juridico_especializado"), **Unidade** (Por serviço, Por hora, Por mês, Por consulta, Percentual, Valor fixo), **Descrição** ("Detalhe opcional"), **Valor (R$)**; botões "Salvar serviço" e "Cancelar".
- **Faixas de mensagem** verde (ex.: "Valor atualizado.", "Honorário ativado.") e de erro.
- **Barra de filtros**: campo "Buscar por serviço ou categoria" + alternador **"Todos" / "Customizados" / "Ativos"**.
- **Cartões por categoria**: título em caixa alta (ex.: "AUDIÊNCIA") e, dentro, **linhas de serviço** em 4 colunas: (1) nome do serviço + código em fonte pequena + **selo "custom"** + "base: ..." (base legal); (2) **"Sugestão OAB"** com valor e "faixa: mín ~ máx"; (3) **"Valor do escritório"** — o valor em dourado é **clicável para editar** (campo + botão "ok"; Enter salva, Esc cancela; "definir" se vazio) e link pequeno **"reset"** (tooltip "Restaurar sugestão OAB"); (4) **botão de olho** (Interruptor Ativar/Desativar — linha inativa fica semitransparente).
- Vazio do filtro: "Nenhum honorário encontrado com esse filtro."

### 9.6 Equipe (`equipe-form.tsx`, `validar-oab-modal.tsx`)
- Título "Equipe" / "Gerencie os membros do seu escritório e convites pendentes." Faixas: "Operação realizada com sucesso!" e erro.
- **Cartão "Membros ativos (N)"**: lista com avatar de inicial, nome (+ "(você)"), e-mail; à direita **lista de papel** ("Responsável", "Advogado(a)", "Estagiário(a)", "Equipe administrativa"; travada para você mesmo) e, para os outros, botões fantasma **"OAB"** (escudo; tooltip "Validar OAB via ConfirmADV"), **"Desativar"** e **"Remover"** — os dois últimos com confirmação nativa ("Tem certeza que deseja desativar este membro?" / "...remover este membro do escritório?").
- **Cartão "Convidar membro"** (ícone de envelope+): campo e-mail ("email@exemplo.com"), lista de papel (Advogado(a), Estagiário(a), Equipe administrativa, Sócio(a) / Responsável), botão **"Enviar convite"**.
- **Cartão "Convites pendentes (N)"** (só aparece se houver): e-mail, "Papel · Enviado por X · Expira em data", **selo com o status** do convite e botão **"X"** para revogar (confirmação nativa "Tem certeza que deseja revogar este convite?").
- **Modal "Validar OAB"** (`ValidarOabModal` — modal **artesanal**, não usa o componente Dialog; fecha ao clicar no fundo escuro ou no "X"): "Preencha os dados da OAB de **[nome]** para iniciar a validação pelo ConfirmADV."; campos **Número da OAB** ("Ex: 123456"), **UF**, **E-mail profissional cadastrado na OAB**, **Nome do solicitante**; botões "Cancelar" e "Iniciar validação".

### 9.7 Segurança (`seguranca-form.tsx`)
- Título "Segurança" / "Altere sua senha e gerencie sua conta." Faixas: "Senha alterada com sucesso!" e erro.
- **Cartão "Alterar senha"**: 3 **campos de senha com olho** (PasswordInput): "Senha atual", "Nova senha" (mín. 8), "Confirmar nova senha"; botão **"Alterar senha"** (vira "Alterando...").
- **"Zona de perigo"** (cartão com borda de aviso): "Excluir sua conta é uma ação irreversível. Todos os seus dados serão removidos permanentemente." + botão destrutivo **"Excluir minha conta"** → troca por confirmação **inline** (não é modal): "Tem certeza? Esta ação não pode ser desfeita." com **"Sim, excluir minha conta"** (vira "Excluindo...") e "Cancelar".

### 9.8 Notificações — **placeholder**
Título "Notificações" / "Configure suas preferências de notificação." Cartão central com sino e "**Em breve**" / "Em breve você poderá configurar suas preferências de notificação por email e push." Nada configurável ainda.

### 9.9 Ajuda (`components/tenant/ajuda/`)
É onde o escritório envia relatos à equipe do MeuJudi (não é um botão flutuante).
- Título "Ajuda" / "Encontrou um erro, tem uma sugestao ou duvida? Conta pra gente."
- **Formulário (AjudaForm)**:
  - "O que voce quer reportar?" → 3 **botões de escolha (tipo)**: **"Achei um erro"** (ícone de inseto), **"Sugestao"** (lâmpada), **"Tenho uma duvida"** (interrogação); o ativo fica colorido.
  - **Titulo** (placeholder muda com o tipo, ex.: "Ex: Botao de salvar nao funciona no processo").
  - **"Em qual pagina voce estava?"** — lista suspensa (Outra / nao sei dizer, Monitoramento, Agenda, Tarefas, Clientes, Relatorios, Financeiro, Configuracoes - Perfil/Escritorio/Equipe); pré-seleciona pela página anterior; "Outra" abre campo de texto livre.
  - **"Descreva o que aconteceu"** (ou "Explique sua duvida") — área de texto.
  - **"Print (opcional)"** — área tracejada de arrastar/colar: "Cole (Ctrl+V) ou arraste o print aqui, ou escolha um arquivo"; com imagem, mostra a **prévia** e botão "X" (aria "Remover imagem").
  - Botão **"Enviar"** (com spinner). Erro em texto âmbar.
  - **Tela de sucesso**: check verde, "Recebido, obrigado!", "Sua mensagem ja esta registrada...", botão-link "Reportar outra coisa".
- **"Meus reports anteriores"** (só aparece se já houver algum) — lista de **cartões expansíveis** (Accordion): ícone do tipo (Erro/Sugestao/Duvida), título, data, **selo de status** ("Novo" azul, "Em andamento" âmbar, "Respondido" verde, "Arquivado" cinza), ícone de balão verde se há resposta, ícone de imagem se há print, seta de expandir. Aberto: "Descricao", "Pagina", "Print" (imagem clicável) e caixa verde **"Resposta"** com data. Vazio (componente): "Voce ainda nao reportou nada."

---

## 10. Validação de OAB (`/validacao-oab`) — dentro do layout do escritório, sem item no menu
Tela de acompanhamento da validação pelo ConfirmADV (via app MeuJudi Sync). Container estreito e centralizado. Super admin é redirecionado.

Estados possíveis:
1. **Já validado / liberado** — cartão verde (animação de entrada): escudo com check, "[Escritório] está autenticado", "Validação concluída em ..." ou "O acesso ao MeuJudi está liberado."; caixa "OAB nnn/UF confirmada pelo ConfirmADV."; bloco **"OABs vinculadas ao escritório"** (cada linha: número/UF, selo "Principal", selo verde "Confirmada via ConfirmADV" ou âmbar "Sem validação individual", e nome do advogado ou "Institucional"; link "Gerenciar OABs"); bloco **"MeuJudi Sync"** com texto de dispositivos e selo **"Conectado" (verde) / "Desconectado" (âmbar)**; para escritórios liberados por herança, um **acordeão (details)** "Este escritório foi liberado antes da validação automática... Quero validar minha OAB formalmente agora →" que contém o formulário; botões **"Ir para o painel"** e "Voltar para configurações".
2. **Sem MeuJudi Sync pareado** — título "Valide sua identidade profissional" + **cartão "Conecte o MeuJudi Sync para continuar"** (`CsPairingGate`): lista numerada **1 "Baixe o MeuJudi Sync"**, **2 "Instale e abra o app"**, **3 "Gere um código de pareamento"**; botões **"Ir para configurações"** e **"Baixar instalador"**; barra de status que atualiza a cada 5 s ("Verificando conexão...", "Conexão detectada, recarregando...", "MeuJudi Sync pareado, mas offline...", "Verificação a cada 5 segundos...").
3. **Solicitação em andamento** — **cartão de status (StatusCard)** com **selo de etapa** (spinner enquanto não termina) e texto explicativo. Etapas: "Solicitação registrada", "Aguardando o MeuJudi Sync", "Verificação em andamento", "Aguardando confirmação por e-mail", "Confirmando resultado", e finais "Identidade validada" (verde), "Validação recusada"/"Solicitação expirada"/"Erro técnico" (avermelhado), "Solicitação cancelada". Botão contorno **"Cancelar solicitação"** enquanto não terminou. Atualiza sozinho a cada 2 s.
4. **Formulário** (`ValidacaoForm`, cartão "Dados profissionais"): aviso opcional verde "Última validação: ...", campos **Número da OAB**, **UF**, **E-mail profissional cadastrado na OAB**, **Nome do solicitante**, botão dourado **"Iniciar validação"**. Se a última tentativa falhou, aparece antes uma faixa com o motivo.

---

## 11. Onboarding (`/onboarding`) — fora do layout do escritório (sem sidebar/topbar)
Telas centradas sobre fundo "papel", usadas no primeiro acesso.
- **Cartões de mensagem (MessageCard)**: ícone de e-mail; "Confirme seu e-mail para continuar" (botões "Já confirmei, entrar" e "Reenviar código"), "Seu escritório já está pronto" (botão "Ir para o painel"), "Convite não encontrado" (botão "Voltar").
- **Escolha do caminho (WorkspaceChoice)**: "Como você quer começar?" com 2 **cartões-botão grandes**: "Criar um escritório" (ícone de prédio, link "Começar") e "Entrar em um escritório" (ícone de pessoas, link "Verificar convite").
- **Entrar na equipe** ("Entrada na equipe", `MemberOnboardingForm`): caixa "Convite encontrado" com nome do escritório e "Você entrará como [cargo]."; campos **Seu nome \***, **Telefone**, **Sexo**, e (só advogado) **Sua OAB** + **UF da OAB**; botão **"Continuar"** (vira "Vinculando...").
- **Criar escritório** ("Vamos preparar seu escritório", `OnboardingForm`): **Indicador de etapas (Stepper)** com 3 passos — "Escritório", "Seus dados", "Equipe":
  1. Nome do escritório \*, CNPJ, Telefone, Cidade, UF.
  2. Seu nome \*, OAB principal, UF da OAB, Sexo, **Foto do perfil** (opcional, botão "Escolher imagem", PNG/JPG até 2MB).
  3. "Sua equipe": Email do convidado, Papel (Advogado(a), Estagiário(a), Equipe administrativa, Sócio(a) / Responsável), botão **"Adicionar"** convite e lista "Convites adicionados (N)" com remover.
  - Botões: **"Voltar"**, **"Próximo"**, e no fim **"Criar escritório e entrar"** (vira "Criando escritório...").
  - **Tela final**: check verde, "Seu escritório está pronto!", "[nome] foi criado com sucesso.", "Redirecionando para o painel...", botão "Ir para o painel agora".
- Faixas: erro ("Não foi possível concluir a configuração: ...") e sucesso ("Email de confirmação reenviado!...").

---

## 12. Páginas menores / fora do menu

| Rota | O que é | Elementos |
|---|---|---|
| `/dashboard` | Sem tela própria | Só redireciona para `/monitoramento`. |
| `/team` (`team/page.tsx`) | **Página antiga/paralela** de "Equipe e convites" — só owner. **Não usa a barra lateral do escritório** (layout próprio, sem sidebar). | Título "Equipe e convites"; faixas de erro e "Convite registrado."; cartão "Novo convite" (Email, Papel, botão "Criar convite"); cartão "Membros" (nome, e-mail, selo de contorno com cargo); **tabela** "Convites pendentes e recentes" (Email, Papel, Status em selo, Expira). Duplica a aba Configurações > Equipe (que é a atual). |
| `/cs` (`cs/page.tsx`) | Página informativa antiga do MeuJudi Sync, também sem sidebar | "Conectar ao PDPJ/Jus.br pelo aplicativo local"; cartão "Como vai funcionar"; botão desabilitado **"Download em breve"**. Placeholder — o download real está em Configurações > MeuJudi Sync. |
| Central de Revisão / Sugestões de cliente | Ver seções 3.1 e 3.2 | Sem link no menu; acessadas só por URL. |
| Validação de OAB | Ver seção 10 | Sem item no menu; é link de outras telas. |

---

## 13. Cores e significados (resumo rápido)

| Cor (nome do app) | Usada para |
|---|---|
| **Dourado (brass)** | Cor de destaque: item ativo do menu, botões principais, abas ativas, "Ativo", prioridade Média, audiência, valores clicáveis |
| **Verde (moss)** | Sucesso/positivo: "Concluído", prioridade Baixa, reunião, selos de contagem ("N processos ativos", "N tarefas"), OAB validada |
| **Vinho (wine)** | Atenção/urgência: prazo, prioridade Alta, "Perdido", selo "N novas", botão de excluir coluna, "Sair" |
| **Azul-marinho (sidebar)** | Fundo da barra lateral; "Arquivado", "Contato" e "Proposta" (clientes) |
| **Cinza (surface-muted)** | Fundos de apoio, "Suspenso", selos neutros, evento "Outro" |
| **Âmbar/amarelo** | Faixas de aviso (manutenção, modo suporte, Sync offline), "aguardando" em validações |
| **Vermelho-claro (red-50/100)** | Botões "Excluir" no modal de Tarefa, lixeiras em Cliente/Processos, erros em Tarefas |
| **Verde-claro (green-50/100)** | Faixas de sucesso ("salvo com sucesso"), tarefa concluída, tela de OAB autenticada |

---

# PARTE 2 — Super Admin e telas de login

# Inventário de UI — Super Admin e Autenticação (MeuJudi)

Baseado na leitura do código. Termos padrão de UI em português, inglês entre parênteses.

## Vocabulário base (vale para todas as telas)

| Termo | O que é | Onde aparece |
|---|---|---|
| Cartão (Card) | Caixa com borda e título que agrupa um bloco de conteúdo | Quase toda tela do admin |
| Selo (Badge) | Etiqueta pequena arredondada com status/categoria. Variantes: **default** (cor primária, "ok/ativo"), **secondary** (cinza, "neutro/aviso/desligado"), **outline** (só borda, "categoria/informativo"), **destructive** (cor de destrutivo, "erro/bloqueado/falha") | Tabelas e listas |
| Cartão de métrica (Stat/Metric card) | Cartão com ícone, rótulo e número grande | Resumo, OAB Métricas, Cobertura, Motor, Diagnósticos |
| Tabela | Linhas e colunas, rolagem horizontal em tela pequena | Auditoria, Clientes, Cobertura, Motor, Diagnósticos |
| Estado vazio (Empty state) | Texto que aparece quando não há dados ("Nenhum ...") | Listas e tabelas |
| Faixa de aviso (Banner/Alert) | Caixa colorida larga com mensagem. Âmbar = atenção, verde = sucesso/ok, cor de erro = falha | Ver cada tela |
| Botão (Button) | Variantes: **default** (preenchido), **outline** (só borda), **ghost** (sem borda), **destructive** (perigo); tamanhos normal/sm | Todas |
| Menu lateral (Sidebar) | Coluna fixa à esquerda com links | Layout do admin (só em telas médias ou maiores) |
| Menu suspenso (Select/Dropdown) | Lista de opções que abre ao clicar | Filtros e formulários |
| Campo de texto (Input) / Área de texto (Textarea) | Onde se digita | Formulários |
| Campo de senha com olho (Password input) | Campo de senha com ícone de olho ("Mostrar senha"/"Ocultar senha") | Login, registro, reset |
| Caixa de seleção (Checkbox) | Quadradinho de marcar | Aceite de termos |
| Diálogo nativo do navegador (prompt/confirm) | Janelinha feia do próprio navegador, não é um modal do sistema | Excluir escritório/usuário e versão CS |
| Contador (Notification badge) | Bolinha com número | Menu "Ajuda" |
| Acordeão / Detalhes expansíveis (Details/Accordion) | Linha que abre ao clicar (triângulo) | Logs enviados (CS Diagnósticos) |
| Ícone de carregando (Spinner) | Círculo girando no botão enquanto processa | Vários botões |

**Observação importante:** não existe nenhum Modal/Dialog (janela sobreposta) de verdade no admin nem nas telas de autenticação. As confirmações são (a) um diálogo nativo do navegador (`prompt`/`confirm`) ou (b) uma faixa de confirmação embutida na própria linha (só em "Suspender tenant").

---

# PARTE 1 — SUPER ADMIN

## 0. Layout e menu do admin (`admin/layout.tsx`)
Vale para todas as telas de /admin.

- **Menu lateral (Sidebar)**, esquerda, fixo, largura 64, some em celular (`hidden md:block`, não há menu alternativo no celular). Topo: logo escudo + "Super Admin" (link para o Resumo).
- Itens do menu, nesta ordem (ícone + texto):
  1. "Resumo" → /admin
  2. "Clientes" → /admin/tenants
  3. "Ajuda" → /admin/ajuda (com **Contador** vermelho: número de reports com status "novo"; mostra "99+" acima de 99; some se for 0)
  4. "OAB Métricas" → /admin/oab-stats
  5. "CS Versões" → /admin/cs-releases
  6. "CS Diagnósticos" → /admin/cs-diagnostics
  7. "Cobertura nacional" → /admin/cobertura
  8. "Auditoria" → /admin/audit
  9. "Manutenção" → /admin/maintenance
- Item do menu: cinza; ao passar o mouse fica com fundo suave e texto na cor "brass" (dourado do tema). Não há destaque do item da página atual (não há estado "ativo" no código).
- **Botão "Sair do Super Admin"**: base do menu lateral, borda simples; encerra a sessão do admin e vai para /admin/login.
- Área de conteúdo: à direita do menu, fundo cinza claro.
- A tela **Motor de Extração** (/admin/motor-extracao) existe mas **NÃO tem link no menu** (só acessível digitando a URL).

---

## 1. Resumo — /admin (`admin/page.tsx`)
- **Cabeçalho (Header)**: "Super Admin" (texto pequeno colorido), título "Gestao da plataforma", subtítulo "Controle global de clientes, ambientes, usuarios e auditoria da plataforma."
- **Botão outline "Entrar no MeuJudi"** (canto direito do cabeçalho): leva ao /login do produto.
- **3 Cartões de métrica** (linha de 3): "Clientes" (nº de escritórios), "Usuarios" (nº total de usuários), "Eventos de auditoria" (nº total de logs). Só números, sem cores de status.
- **Cartão "Regra de acesso"**: texto explicando que a área é separada dos clientes e depende da role manual `super_admin`. Dois botões: **"Ver clientes"** (preenchido, vai a Clientes) e **"Ver auditoria"** (outline, vai a Auditoria).

## 2. Clientes — /admin/tenants (`tenants/page.tsx`, `tenant-status-button.tsx`)
- **Cabeçalho**: "Clientes" / "Clientes conectados as verticais da plataforma."
- **Cartão "Lista de clientes"** com **Tabela**; colunas: "Nome" (link para o detalhe), "Slug" (identificador na URL), "Cidade" (Cidade / UF), "Status", "Modelo", "Ações".
- **Selo de Status**: "Ativo" (default, cor primária) ou "Suspenso" (secondary, cinza).
- **Selo de Modelo** (outline): "MVP gratuito" ou "Pago".
- **Botão "Suspender tenant"** (destructive, sm, com ícone de proibido; só aparece se o cliente está ativo). Ao clicar, a linha troca por uma **Faixa de confirmação embutida** (fundo rosado/avermelhado, texto "Suspender este tenant?") com botão de texto **"Cancelar"** e botão destructive **"Suspender tenant"** (confirma). Enquanto processa: "Suspendendo...".
- **Botão "Reativar tenant"** (verde esmeralda, ícone de check; só aparece se está suspenso). **Sem confirmação**; aplica direto. Enquanto processa: "Reativando...".
- Estado vazio: não há texto específico (tabela fica sem linhas).

## 3. Detalhe do cliente — /admin/tenants/[id] (`tenants/[id]/*`)
- **Botão "Voltar"** (ghost, seta) → lista de clientes.
- **Cabeçalho**: "Cliente" (pequeno), nome do escritório (grande), linha "slug · Cidade / UF" (ou "Sem local").
- **Barra de ações no cabeçalho (direita)**:
  - **"Entrar como o owner"** (outline): abre o sistema como o dono (owner) do escritório, em Modo suporte.
  - **"Suspender tenant"/"Reativar tenant"**: igual à tela Clientes, versão tamanho normal.
  - **"Excluir Escritório"** (destructive, ícone de lixeira; vira "Excluindo..."). Ao clicar abre **diálogo nativo do navegador (prompt)**: `Para excluir o escritório "NOME", digite EXCLUIR:`. Só executa se digitar exatamente EXCLUIR; se der certo volta para a lista; se falhar mostra texto de erro pequeno abaixo do botão (cor de erro).
- **3 Cartões de resumo**: "Status" (Selo "Ativo"/"Suspenso"), "Usuários" (contagem), "Auditoria recente" (contagem, máx. 20).
- **Cartão "Equipe"** (lista, uma linha por usuário): nome em negrito + e-mail; à direita:
  - **Selo outline** com o cargo (ex.: Sócio, Advogado, etc., via `roleLabel`, muda pelo gênero).
  - **Botão "Entrar como"** (outline, sm): entra no sistema como aquele usuário (Modo suporte). **Desabilitado** se o usuário está inativo.
  - **Botão de lixeira** (ghost, sm, ícone vermelho de destrutivo, sem texto): excluir usuário. **Não aparece para o owner.** Abre **prompt nativo**: `Para excluir o usuário "NOME", digite EXCLUIR:`; erro aparece em texto pequeno.
- **Cartão "Auditoria"** (lista): cada item mostra a ação (fonte monoespaçada) e uma linha "entidade · categoria · data/hora". Últimos 20 eventos do cliente.
- **Cartão "Validação Manual de OAB"** (formulário, ícone de escudo com check), abaixo de tudo:
  - **Menu suspenso "Membro da equipe"** (placeholder "Selecione o membro"; lista só usuários ativos, formato "Nome (email)"). Ao escolher, preenche número/UF da OAB se o usuário já tiver.
  - **Campo "Número da OAB"** (placeholder "Ex: 123456"; só aceita dígitos).
  - **Menu suspenso "UF"** (placeholder "UF"; as 27 siglas).
  - **Botão "Validar OAB"** (vira "Validando..."); fica desabilitado até preencher membro, número e UF. Marca a OAB do usuário como validada sem passar pela consulta automática.
  - Mensagem de erro (cor de erro) ou de sucesso (verde) abaixo dos campos.

## 4. Ajuda — /admin/ajuda (`ajuda/page.tsx`, `components/admin/ajuda/admin-report-list.tsx`)
Caixa de entrada dos reports enviados pelos clientes.
- **Cabeçalho**: "Ajuda" / "Reports de bugs, sugestoes e duvidas dos clientes."
- **Filtros de status (Pílulas/Chips, "Contadores")**, linha de botões arredondados: "Todos (n)", "Novo (n)", "Em andamento (n)", "Respondido (n)", "Arquivado (n)". A pílula selecionada fica dourada (cor "brass"); as outras cinza. Clicar filtra a lista pela URL. Observação: as contagens são calculadas sobre a lista já filtrada.
- **Filtros em Menu suspenso**: tipo ("Todos os tipos", "Erros", "Sugestoes", "Duvidas") e cliente ("Todos os tenants" + nomes).
- **Lista de cartões clicáveis** (cada report é uma linha com borda, leva ao detalhe):
  - **Ícone de tipo** colorido: Erro (inseto, vermelho), Sugestão (lâmpada, azul), Dúvida (interrogação, âmbar).
  - Título (truncado) e subtítulo "Cliente · Nome do usuário · data e hora".
  - **Selo de status** (pílula): "Novo" (azul), "Em andamento" (âmbar), "Respondido" (verde), "Arquivado" (cinza).
  - **Ícone de imagem** (à direita) quando o report tem print anexado.
- **Estado vazio**: "Nenhum report encontrado."

## 5. Detalhe do report — /admin/ajuda/[id] (`admin-report-detail.tsx`)
- **Cabeçalho**: seta de voltar (ícone, vai à lista), ícone de tipo (mesmas cores acima) + título do report, subtítulo "Cliente · nome · e-mail". Selo de status na direita (mesmas cores).
- **Botões de ação de status** (outline pequenos; cada um aparece só se não for o status atual): "Marcar em andamento", "Reabrir" (volta a "Novo"), "Arquivar".
- **Cartão de detalhes**: "Descricao" (texto do cliente), "Pagina" (URL onde o problema ocorreu, se houver), "Print" (imagem clicável que abre em nova aba, se houver), datas "Criado:" e "Atualizado:".
- **Cartão "Responder"**: **Área de texto** (placeholder "Escreva a resposta para o tenant..."), **botão dourado "Salvar resposta"** (vira "Salvando..."; desabilitado com menos de 2 caracteres). Após salvar aparece **mensagem de confirmação (feedback)** verde "Salvo!" por 3 segundos.
- Se o id não existe: página de "não encontrado" (404).

## 6. OAB Métricas — /admin/oab-stats (`oab-stats/page.tsx`)
Título na tela: "Validação de OAB" / "Métricas de saúde do fluxo de validação de OAB via ConfirmADV."
- **4 Cartões de métrica** (linha): "Tenants liberados" (sub: "de N totais"), "Aguardando validação" (sub: "+ N em preparação"), "Usuários com OAB validada" (sub: "de N totais"), "Validações (7 dias)" (sub: "inclui pendentes").
- **Cartão "Taxa de sucesso"**: percentual grande em **verde**; legenda "N validações concluídas com sucesso de N terminais".
- **Cartão "Taxa de rejeição"**: percentual grande; **âmbar** se até 30%, **cor de erro (destructive)** se acima de 30%.
- **Cartão "Tempo médio de validação"** (ícone de cronômetro): mostra em s, min ou h; legenda "N medições...".
- **Cartão "Distribuição por status"**: lista de **Selo outline** (nome do status, ex.: validada, recusada) + contagem em fonte monoespaçada à direita.

## 7. CS Versões — /admin/cs-releases (`cs-releases/*`)
Título: "MeuJudi Sync — Versões" (instalador do app desktop que os escritórios baixam).
- **Faixa de aviso âmbar `GithubSyncBanner`** (só aparece se a versão liberada está atrás da do GitHub): ícone de alerta, texto "Versão liberada pra download (vX) está atrás do GitHub (vY).", explicação em texto menor, erro em cor de erro se falhar; **botão "Sincronizar agora"** (ícone de atualizar) para corrigir na hora. Some depois de sincronizar.
- **Cartão verde "Versão ativa: vX.Y.Z"**: nome do arquivo, tamanho, data e "Changelog:". Se não há versão ativa: **Estado vazio tracejado** "Nenhuma versão disponível. Faça upload de uma versão abaixo."
- **Formulário "Publicar nova versao"** (cartão com borda):
  - **Seletor de origem (2 botões-cartão alternáveis, "Radio cards")**: "Arquivo deste computador" (Enviar um novo instalador.) e "Release já publicado no GitHub" (Adotar um Release feito direto no GitHub (ex.: via gh CLI).). O selecionado fica com borda e fundo na cor primária.
  - **Campo "Versao *"** (somente leitura, calculado automaticamente) com nota "A versao e calculada automaticamente e nao pode ser editada."
  - **Menu suspenso "Tipo da versao"**: "Correcao / ajuste pequeno" (patch), "Nova funcionalidade" (minor), "Versao principal" (major). Desabilitado no modo GitHub. Nota: "Ultima versao: vX" ou "Primeira versao do CS".
  - **Campo "Arquivo *"**: no modo local, **botão de upload tracejado** "Selecionar arquivo..." (aceita .exe .msi .dmg .appimage .tar.gz .zip) e outro "Selecionar latest.yml..." (rótulo "latest.yml (obrigatório para auto-update)", dica com o comando `npm run dist:win:update`). No modo GitHub: menu suspenso "Selecionar Release do GitHub..." com itens "tag — arquivo" e "(ja liberada)" desabilitado para as já cadastradas.
  - **Área de texto "Changelog (opcional)"**.
  - Avisos: âmbar "Esta versao ja esta liberada. Escolha outra versao."; erros em cor de erro; sucesso verde "Versao publicada com sucesso!".
  - **Botão "Publicar nova release"** (modo local) ou **"Liberar versao para download"** (modo GitHub), com spinner.
- **Lista "Histórico de versões"**: um **cartão por versão** com "vX.Y.Z" em fonte monoespaçada, arquivo, tamanho, data, changelog. A ativa tem fundo verde claro e **Selo verde "ATIVA"** (pílula).
  - **Botões à direita (`CsReleaseActions`)**: **"Usar esta versao"** (com check; vira **"Desativar"** com X se já é a ativa), **botão "YML"** (só se veio do GitHub; envia o latest.yml para aquele release), **botão de lixeira** (cor de erro). A lixeira abre **`confirm` nativo**: "Isso apaga o instalador de verdade no GitHub, não só remove da lista. Essa ação não pode ser desfeita. Tem certeza?". Após excluir, o cartão some da lista. Mensagens pequenas abaixo: erro (cor de erro) ou "latest.yml enviado!" (verde).

## 8. CS Diagnósticos — /admin/cs-diagnostics (`cs-diagnostics/page.tsx`)
Título "Diagnosticos do CS" / "Relatorios enviados pelo MeuJudi Sync durante testes, falhas de login e diagnosticos manuais."
- **4 Cartões de métrica**: "Total recente", "Com erro", "Cert. A1 detectado", "Ultimo motivo" (texto).
- **Cartão "Fila unificada — falhas e pausas recentes"**: **Tabela** com colunas "Quando", "Escritorio", "Fonte / tipo", "Status", "Tentativa", "Erro", "ID (suporte)". **Selo de Status**: "Falhou" (destructive), "Pausada — login" e "Pausada — limite" (secondary). Estado vazio: "Nenhuma tarefa falhada ou pausada nos ultimos registros."
- **Cartão "Envio de logs sob demanda — liberacao por dispositivo"**: texto explicando que é desligado por padrão. **Tabela**: "Dispositivo", "Escritorio", "Ultimo heartbeat" (último sinal de vida do app), "Envio de logs" com **Selo** "Liberado" (default) ou "Desligado" (secondary), e **link-botão "Liberar"/"Desligar"** (texto sublinhado, funciona como interruptor sem confirmação). Estado vazio: "Nenhum dispositivo pareado."
- **Cartão "Logs enviados sob demanda"**: lista de **Detalhes expansíveis (acordeão)**; o resumo mostra "dispositivo — escritório — período — N linha(s)"; ao abrir mostra o JSON do log em caixa cinza com rolagem. Estado vazio: "Nenhum envio ainda."
- **Cartão "Relatorios recebidos"**: **Tabela** com colunas "Quando", "PC", "Motivo" (Selo outline), "Status" (Selo: "OK" default, "Erro" destructive, "Aviso" secondary), "A1" (certificado digital), "PDPJ", "Login", "XSRF", "Logs" (contagem), "Ultimo erro". As colunas booleanas mostram "Sim" / "Nao" / "-".
- **Seção "Diagnostico mais recente"** (só se houver relatório): Cartão com "Causa provavel", "Proxima acao" e 3 mini-cartões "Sessao", "XSRF", "Eventos". Ao lado, Cartão **"Resumo tecnico"** (lista chave/valor; estado vazio "Esse relatorio ainda nao trouxe resumo tecnico.").
- **Cartão "Timeline do ultimo relatorio"**: lista de caixas com **Selo** de status ("error" = destructive, senão outline), nome do evento, data, duração em ms, mensagem e detalhes JSON. Estado vazio: "Nenhum evento estruturado enviado nesse relatorio."
- **Cartão "Logs recentes do ultimo relatorio"**: caixas com **Selo outline** do nível (info, etc.), data e mensagem em monoespaçada. Estado vazio: "Nenhum log recente enviado nesse relatorio."

## 9. Cobertura nacional — /admin/cobertura (`cobertura/page.tsx`)
- **Cabeçalho**: "Cobertura nacional" / "Acompanhe evidencias por tribunal e fonte sem confundir processo encontrado com PJe validado."
- **5 Cartões de métrica**: "Fontes na matriz", "Com evidencia", "Parciais", "Validados", "Bloqueados".
- **Cartão "Filtrar cobertura"** (formulário de filtros, funil): 4 **Menus suspensos** ("Tribunal" / "Todos os tribunais", "Sistema" / "Todos os sistemas", "Fonte" / "Todas as fontes", "Status" / "Todos os status") + botão preenchido **"Aplicar"** + botão-link com borda **"Limpar"**.
- **Cartão "Saude dos conectores"**: 3 **mini-cartões** fixos: Datajud público, Mural CS e PJe TRT9 CS (código em monoespaçada). **Selo**: "Saudavel" (default, última execução concluída), o status em si em vermelho/destructive se falhou, "Sem execucao" (outline). Mostra "Ultima execucao: data" e o último erro em cor de erro (2 linhas).
- **Cartão "Matriz por tribunal e fonte"** (contador "N registros"): **Tabela** "Tribunal" (sigla + nome), "Segmento", "Sistema" ("Nao identificado" se vazio), "Fonte", "Status", "Evidencias" ("N processos · N comunicacoes"), "Atualizado". **Selo de Status**: "Nao testado" (outline), "Em validacao" (secondary), "Parcial" (secondary), "Validado" (default), "Bloqueado" (destructive). Mostra até 100 linhas. Estado vazio: "Nenhum registro de cobertura encontrado."
- **Cartão "Ultimas execucoes auditadas"**: **Tabela** "Quando", "Conector", "Tribunal" ("Global" se vazio), "Status" (Selo default se "completed", destructive nos demais), "Itens" ("N lidos · N novos · N atualizados"), "Duracao" (ícone de relógio + ms). Estado vazio: "Nenhuma execucao centralizada registrada ainda."

## 10. Auditoria — /admin/audit (`audit/page.tsx`)
- **Cabeçalho**: "Auditoria global" / "Ultimos eventos sensiveis registrados na plataforma."
- **Cartão "Eventos"** com **Tabela** (últimos 200): "Quando", "Ação" (código em monoespaçada), "Entidade", "Categoria" (**Selo outline**), "Tenant" (id em monoespaçada, "-" se vazio). Sem filtros, sem busca, sem estado vazio específico.

## 11. Manutenção — /admin/maintenance (`maintenance/page.tsx`)
- **Cabeçalho**: "Janelas de manutenção" / "Programe uma interrupção para um escritório ou para toda a plataforma. O acesso de suporte continua separado dessa função."
- **Cartão "Nova janela"** (ícone de chave inglesa) com **formulário** em 2 colunas:
  - **Menu suspenso "Aplicar em"**: "Um tenant" / "Toda a plataforma".
  - **Menu suspenso "Tenant"** ("Selecione um tenant" + lista).
  - **Campo "Título"** (padrão "Janela de manutenção").
  - **Menu suspenso "Modo"**: "Programar" / "Começar agora".
  - **Área de texto "Mensagem para os usuários"** (texto padrão "O sistema ficará temporariamente indisponível para uma atualização.").
  - **Campos de data/hora**: "Início" (data), "Horário de início" (padrão 22:00), "Fim" (data), "Horário de fim" (padrão 23:00).
  - **Botão "Salvar janela"**.
- **Cartão "Histórico e agenda"** (ícone de calendário): uma **linha-cartão por janela** (até 30): título (com ícone de globo se for da plataforma toda), **Selo outline** com o status (texto cru do banco, ex.: cancelled), "Toda a plataforma"/nome do tenant · início até fim, mensagem. **Botão "Cancelar"** (outline) aparece se a janela não está cancelada; sem confirmação. Estado vazio: "Nenhuma janela cadastrada."
- Efeito no cliente: a mensagem aparece para os usuários (ver tela "Manutenção" na Parte 2).

## 12. Motor de Extração — /admin/motor-extracao (`motor-extracao/*`) — fora do menu
- **Cabeçalho**: "Motor de Extração" / "Tudo que o sistema Regex + IA faz sozinho, com opção de intervir manualmente quando necessário."
- **4 Cartões de métrica** (linha): "% revisão humana (mês)" (legenda "Deve cair mês a mês se o sistema está aprendendo"), "Custo IA hoje (todos os tenants)" (legenda com o teto do sistema em US$), "Cache hits acumulados" ("Extrações economizadas por reaproveitamento"), e o cartão "Regex por estado" (lista estado/quantidade).
- **Cartão "Feed de atividade"** (ícone de atividade): **Tabela** "Quando", "Evento" (**Selo outline** com nome amigável: "Regex nova criada", "Mudança de estado", "Promovida para global", "Promoção global revertida", "Teto de custo atingido", "Correção humana registrada", "Resolvido por IA sem regex", "Erro do motor", "Ação manual (Super Admin)"), "Tenant", "Tribunal", "Detalhes" (JSON bruto). Estado vazio: "Nenhum evento ainda." Filtros por URL (tenant, tribunal, tipo), sem controles na tela.
- **Cartão "Ações manuais"** (`AcoesManuais`), texto explicando que o sistema roda sozinho e que toda ação passa pelas travas de segurança e fica registrada no feed. Uma **mensagem de feedback** no topo ("✅ ... concluído." / "❌ ... falhou: ..."). Campos e botões:
  - **Campos "ID da regex"** (placeholder "uuid") e **"Flags"** (padrão "i").
  - **"Editar padrão (passa pelo guard de ReDoS)"**: campo + botão **"Salvar"**.
  - **"Forçar estado"**: menu suspenso (novo / quente / confiavel / desativada) + botão **"Aplicar"**.
  - **"Desativar imediatamente (kill switch)"**: campo "motivo da desativação" + botão outline **"Desativar"**.
  - **"Reverter promoção global (volta a ser de 1 tenant)"**: campo "tenant_id de destino" + botão outline **"Reverter"**.
  - **"Ajustar teto de custo (US$/dia) de um tenant"**: campos "tenant_id" e "novo teto USD" + botão **"Salvar"**.
  - **"Reprocessar item da Central de Revisão"**: campo "id do item_revisao" + botão **"Reprocessar"**.
  - Todos os botões ficam desabilitados enquanto faltar campo ou enquanto processa. Nenhuma pede confirmação.

---

# PARTE 2 — TELAS DE AUTENTICAÇÃO

## A. Estrutura comum — `AuthShell` (`components/auth/auth-shell.tsx`)
Tela dividida em duas partes: **Painel lateral de marca (Aside/Hero)** à esquerda e **área do formulário** à direita (onde ficam os cartões abaixo). Duas variantes:
- **MeuJudi (clientes)**: logo em placa + legenda "GESTAO JURIDICA"; chamada pequena "GESTÃO JURÍDICA"; título "Seu escritório, em ordem." (palavra "ordem." com destaque de cor); texto "Organize processos, controle prazos e gerencie sua equipe com eficiência e segurança."; rodapé com ícone de escudo "Segurança e privacidade de dados em primeiro lugar."
- **Admin**: marca "Super Admin" com escudo; chamada "CONTROLE DA PLATAFORMA"; título "Administre com clareza."; texto "Acesso reservado para administrar tenants, segurança e operações globais."; **lista de 3 destaques (Feature list)**: "Gestão de Tenants", "Segurança e Permissões", "Operações Globais" (cada um com ícone e descrição); rodapé "Ambiente administrativo separado".
- **Faixa de erro (Error banner)**: em todas as telas de auth, mensagens de erro aparecem como caixa de borda e fundo na cor de erro suave, texto na cor de erro, acima do formulário.

## B. Login do Super Admin — /admin/login (`(super-admin-auth)/admin/login/page.tsx`)
- **Cartão** "Entrar no Super Admin" / "Acesso reservado para gestao global da plataforma SaaS."
- **Faixa de erro** possíveis: "Confirme o email desta conta antes de acessar o painel.", "Esta conta nao tem permissao de Super Admin.", "O perfil administrativo nao foi encontrado.", "Email ou senha incorretos.", ou "Nao foi possivel entrar. Tente novamente."
- **Campo "Email de administrador"** com ícone de envelope (placeholder "seu@email.com").
- **Campo de senha com olho "Senha"** (ícone alterna Mostrar/Ocultar senha).
- **Botão "Entrar no Super Admin"** (com ícone de escudo, largura total).
- **Link "Entrar no produto"** (com seta) → /login.

## C. Login — /login (`(auth)/login/page.tsx`)
- **Cartão** "Entrar no MeuJudi" / "Acesse o painel do seu escritório."
- **Faixa de erro**: "Email ou senha incorretos.", "Confirme seu email antes de entrar.", "Erro ao autenticar. Tente novamente." ou genérica "Erro ao entrar. Tente novamente."
- **Campo "Email"** (ícone de envelope, placeholder "seu@email.com.br").
- **Campo de senha com olho "Senha"** (ícone de cadeado) e, na mesma linha do rótulo, o **link "Esqueci minha senha"** → /forgot-password.
- **Botão "Entrar"** (ícone de entrada, largura total).
- **Divisor com "ou"** e rodapé "Ainda não tem uma conta? **Criar conta**" (link → /register).

## D. Criar conta — /register (`register/page.tsx`, `register-form.tsx`)
- **Cartão** "Criar conta" / "Configure seu escritorio ou peça acesso a um escritorio existente."
- **Indicador de etapas (Stepper)**: "1 Cadastro" (ativa) — "2 Confirmação" — "3 Configuração".
- **Faixa de erro**: "Voce precisa aceitar os termos de uso.", "Este email ja esta cadastrado.", "As senhas nao coincidem." ou "Erro ao criar conta. Tente novamente."
- **Formulário**: "Nome do escritorio" (placeholder "Ex: Silva Advocacia", opcional), "Seu nome" (obrigatório), "Email" (obrigatório), **Campo de senha com olho "Senha"** (mín. 8), **"Confirmar senha"** (também com olho), "OAB" (placeholder "67553", só números, opcional) e "UF" (placeholder "PR", 2 letras).
- **Validação em tempo real (mensagens sob o campo)**: cor de erro "A senha precisa ter pelo menos 8 caracteres." / "As senhas não coincidem."; verde com check "Senhas compatíveis."
- **Caixa de seleção de aceite** (em caixa com borda): "Aceito os **termos de uso** e a **politica de privacidade** do MeuJudi." (links abrem em nova aba: /termos e /privacidade).
- **Botão "Continuar configuracao"** (seta; vira "Enviando codigo..."); fica **desabilitado** até aceitar os termos e as senhas serem válidas. Texto auxiliar "Aceite os termos para continuar." enquanto não marcado.
- **Nota informativa (Callout)**: "Já existe um escritório?" + "Cadastre seu email e envie para o sócio responsável. Quando ele convidar esse email, seu acesso entra direto no escritório."
- Rodapé "Já tem conta? **Entrar**".

## E. Confirmar e-mail — /register/confirm (`confirm/page.tsx`, `confirm-signup-form.tsx`)
- **Cartão centralizado** com **ícone circular** de e-mail com check, título "Confirme seu email", texto "Enviamos um codigo de confirmacao para **e-mail**."
- **Faixa de erro**: "Seu email ainda não foi confirmado. Informe o código recebido ou solicite um novo." ou "Código inválido ou expirado. Tente novamente."
- **Faixa de sucesso verde**: "Um novo codigo foi enviado."
- **Campo de código (OTP)**: "Codigo de confirmacao", 6 a 8 dígitos, centralizado, fonte grande espaçada (placeholder "00000000").
- **Botão "Confirmar email"** (vira "Confirmando...").
- **Botão outline "Reenviar codigo"**.
- Link "Voltar para entrar".

## F. Esqueci a senha — /forgot-password (`forgot-password/page.tsx`)
- **Estado 1 (formulário)**: Cartão "Recuperar acesso" / "Enviaremos um link para redefinir sua senha."; faixa de erro "Erro ao enviar email. Verifique o email e tente novamente."; campo "Email" com ícone; **botão "Enviar link de redefinição"** (ícone de avião de papel; "Enviando..."); rodapé "Lembrou a senha? **Voltar para o login**".
- **Estado 2 (enviado)**: Cartão "Email enviado" / "Verifique sua caixa de entrada e clique no link para redefinir sua senha."; **caixa informativa cinza** "Se o email X estiver cadastrado, você receberá um link para redefinir sua senha em breve."; **botão outline "Voltar para o login"** (seta).

## G. Redefinir senha — /reset-password (`reset-password/page.tsx`), 4 estados
1. **Carregando**: cartão com "Carregando...".
2. **Link inválido**: Cartão "Link inválido ou expirado" / "O link de redefinição de senha não é válido ou já expirou." + botão outline "Solicitar novo link" (seta).
3. **Formulário**: Cartão "Redefinir senha" / "Crie uma nova senha para voltar ao seu escritório."; **Campo de senha com olho "Nova senha"** (dica "Use pelo menos 8 caracteres."); **"Confirmar nova senha"**; faixa de erro ("A senha deve ter pelo menos 8 caracteres.", "As senhas não coincidem.", "Erro ao redefinir senha. Tente novamente."); **botão "Redefinir senha"** (cadeado; "Redefinindo...").
4. **Sucesso**: Cartão "Senha redefinida!" / "Sua senha foi alterada com sucesso."; caixa com check verde "Redirecionando para o login..." (vai sozinho após 3 s); botão outline "Ir para o login agora".

## H. Manutenção (visão do cliente) — /maintenance (`(auth)/maintenance/page.tsx`)
- **Cartão central** (tela cheia sem painel lateral) com ícone de chave inglesa dourado, título "Manutenção programada", texto "O MeuJudi está temporariamente indisponível para atualização. Tente novamente quando a manutenção terminar."
- Botões: **outline "Voltar ao login"** e **preenchido "Sair"**.

## I. Acesso suspenso — /tenant-suspended (`(auth)/tenant-suspended/page.tsx`)
- **Cartão** com ícone de proibido (cor de erro), título "Acesso temporariamente suspenso", texto "O acesso deste escritório está suspenso no momento. Os dados continuam preservados e o acesso será liberado quando o Super Admin reativar o tenant."
- **Botão outline "Sair"** (largura total).

## J. Callback de autenticação — /auth/callback
Rota técnica (sem tela): recebe o link do e-mail e redireciona. Se falhar, o usuário cai no login com "Erro ao autenticar. Tente novamente."

---

# PARTE 3 — Banner "Modo suporte" (impersonação), no sistema do cliente
Fonte: `components/tenant/tenant-shell.tsx`, ~linhas 172-183. Aparece apenas quando o Super Admin usou **"Entrar como"** / **"Entrar como o owner"** em um cliente.
- **Faixa de aviso (Banner) âmbar** (fundo amarelo claro, borda âmbar), no topo da área principal, acima da barra de busca.
- **Texto**: "**Modo suporte:** [nome do admin] está atuando como [nome do usuário]. Ações feitas agora ficam registradas em nome dessa pessoa."
- **Link-botão sublinhado** à direita: "Sair e voltar ao Super Admin" → encerra a personificação e volta ao painel admin.
- Significado da cor: âmbar = atenção; o admin não está no próprio perfil.

---

# Resumo das cores (significado)
| Cor | Onde | Significado |
|---|---|---|
| Verde | Faixa "Versão ativa", Selo "ATIVA", "Saudavel", "Salvo!", taxa de sucesso, botão "Reativar tenant", status "Respondido" | Ok / ativo / concluído |
| Âmbar/amarelo | Aviso de versão desatualizada, banner Modo suporte, status "Em andamento", ícone Dúvida, taxa de rejeição até 30% | Atenção |
| Azul | Status "Novo", ícone Sugestão | Novo / informativo |
| Cinza | Selo secondary, "Arquivado", "Desligado", "Suspenso" | Neutro / inativo |
| Cor de erro (destructive) | Selo "Erro"/"Falhou"/"Bloqueado", botões "Suspender"/"Excluir", mensagens de erro, contador do menu Ajuda, taxa de rejeição acima de 30% | Perigo / falha |
| Dourado (brass) | Pílula de filtro selecionada, botão "Salvar resposta", hover do menu | Destaque da marca do sistema |

Nota de produto: o código usa vermelho/cor de erro em vários pontos (contador do menu Ajuda, ícone de Erro, botões destrutivos, mensagens de erro). Não é uma regra do MeuJudi evitar vermelho, mas vale conferir se o projeto tem essa restrição própria.
