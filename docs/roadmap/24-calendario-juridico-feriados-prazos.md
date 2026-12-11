# Calendario juridico, feriados e calculo de prazos do MeuJudi

## 1. Objetivo

Criar uma camada oficial de calendario juridico para o MeuJudi, usando como
referencia a integracao de feriados ja existente no EBP, mas adaptada para:

- escritorios e tenants diferentes;
- tribunais, graus e unidades judiciais diferentes;
- feriados nacionais, estaduais e municipais;
- feriados bancarios e pontos facultativos;
- suspensoes de expediente e prazos processuais;
- calculo auditavel de dias uteis;
- prazos detectados pelo Mural, DataJud e PDPJ;
- exibicao na Agenda e no modal do processo;
- alertas e reavaliacao quando o calendario mudar.

O objetivo nao e apenas pintar feriados no calendario. O calendario deve se
tornar uma dependencia confiavel do motor de prazos do MeuJudi.

## 2. Problema atual

Hoje o MeuJudi possui um calculo simples em:

- `src/lib/prazo/calcular-prazo-fatal.ts`.

Esse calculo considera fins de semana e uma lista fixa de feriados nacionais.
Ele nao considera corretamente:

- feriados estaduais;
- feriados municipais;
- feriados especificos do tribunal;
- suspensoes publicadas pelo tribunal;
- recesso forense;
- expediente parcial;
- calendarios diferentes entre tribunais;
- a origem e a versao da regra usada no calculo;
- alteracao posterior de uma data oficial.

Essa limitacao pode produzir uma data fatal incorreta mesmo que o Regex tenha
identificado corretamente a quantidade de dias do prazo.

## 3. Referencia reaproveitada do EBP

O EBP possui uma implementacao em:

- `C:\Caio\EBP\lib\marketing\holiday-calendar\generator.ts`;
- `C:\Caio\EBP\supabase\migrations\20260730120000_feriados_api_calendar_generator.sql`;
- `C:\Caio\EBP\app\app\(shell)\configuracoes\marketing\datas-especiais\actions.ts`.

Partes que podem ser reaproveitadas conceitualmente:

- cliente HTTP da API;
- envio de `Authorization: Bearer` e `X-API-Key`;
- consulta paginada;
- endpoints nacional, estadual, municipal e bancario;
- normalizacao de nomes e datas;
- deduplicacao;
- armazenamento do payload externo para auditoria;
- geracao anual de datas.

Partes que nao devem ser copiadas diretamente:

- nomes `social_*` das tabelas do EBP;
- vinculo por `organization_id`;
- regras especificas do calendario editorial;
- templates de datas comerciais do Marketing;
- permissao de configuracao do EBP;
- tratamento de feriado como simples evento editorial.

No MeuJudi, a fonte deve ser adaptada ao dominio processual e ao isolamento
por tenant.

## 4. Principios da implementacao

### 4.1 Fonte externa nao e verdade absoluta para prazos processuais

A API de feriados informa datas gerais. Ela nao substitui:

- calendario oficial de cada tribunal;
- ato de suspensao de expediente;
- feriado local reconhecido judicialmente;
- recesso;
- alteracao extraordinaria de expediente;
- regra especifica do processo.

Por isso, o sistema deve distinguir `feriado`, `ponto facultativo`,
`suspensao`, `recesso`, `expediente_parcial` e `data_comemorativa`.

### 4.2 Calculo sempre deve ser explicavel

Ao calcular uma data fatal, o sistema deve conseguir responder:

- qual foi a data inicial;
- quantos dias foram contados;
- qual calendario foi aplicado;
- quais datas foram puladas;
- qual tribunal e unidade foram considerados;
- qual fonte forneceu cada excecao;
- quando o calculo foi realizado;
- qual versao do calendario foi usada.

### 4.3 Separar data exibida de dia nao util

Um feriado pode ser mostrado na Agenda, mas nem toda data exibida deve
automaticamente alterar um prazo. Por exemplo, uma data comemorativa nao deve
ser tratada como feriado para contagem juridica.

### 4.4 Melhor resultado com revisao humana

Quando a fonte tiver baixa confianca, conflito entre fontes ou uma suspensao
ambigua, o sistema deve marcar o calculo como necessitando revisao. Ele nao
deve silently mover um prazo critico sem registrar o motivo.

## 5. Escopo de datas

### 5.1 Feriados nacionais

Aplicaveis de forma geral, salvo regra mais especifica do calendario oficial.

Exemplos:

- Ano Novo;
- Tiradentes;
- Dia do Trabalho;
- Independencia;
- Nossa Senhora Aparecida;
- Finados;
- Proclamacao da Republica;
- Natal.

### 5.2 Feriados estaduais

Aplicados quando o tribunal, a comarca ou a unidade estiverem no estado
correspondente.

### 5.3 Feriados municipais

Aplicados somente quando a comarca ou unidade judicial estiver associada ao
municipio correto. O sistema nao deve aplicar automaticamente o feriado da
sede do escritorio a todos os processos.

### 5.4 Feriados bancarios

Devem ficar disponiveis para o futuro financeiro e para alertas de pagamentos,
mas nao devem alterar automaticamente um prazo judicial sem uma regra oficial
que justifique essa aplicacao.

### 5.5 Pontos facultativos

Devem aparecer na Agenda com uma categoria diferente. Por padrao, nao devem
ser tratados como dia nao util para prazo judicial, salvo configuracao ou ato
oficial do tribunal.

### 5.6 Suspensoes e recessos

Sao as datas mais importantes para o calculo juridico. Devem ser cadastradas
com:

- tribunal;
- grau;
- unidade ou comarca, quando aplicavel;
- data inicial;
- data final;
- horario, quando houver expediente parcial;
- ato ou documento de origem;
- link oficial;
- status de confirmacao;
- observacao.

### 5.7 Datas comemorativas

Podem aparecer no calendario, mas ficam fora do calculo de dias uteis.

## 6. Modelo de dados recomendado

O calendario juridico deve ser separado de `agenda_eventos`. A Agenda continua
mostrando eventos do escritorio, enquanto o catalogo juridico armazena dias e
regras reutilizaveis.

### 6.1 `legal_calendar_dates`

Tabela global de datas conhecidas:

```text
id
date
end_date
name
kind
scope
country_code
state_code
city_ibge_code
tribunal_id
court_unit_code
is_non_business_day
partial_start_time
partial_end_time
source
source_id
source_url
source_payload
confidence
status
calendar_year
created_at
updated_at
```

Valores sugeridos:

```text
kind:
  feriado
  ponto_facultativo
  suspensao
  recesso
  expediente_parcial
  data_comemorativa
  outro

scope:
  nacional
  estadual
  municipal
  tribunal
  unidade
  manual

source:
  feriados_api
  tribunal_oficial
  ato_oficial
  manual
```

`source_payload` deve guardar somente o retorno necessario para auditoria,
sem tokens ou credenciais.

### 6.2 `tenant_legal_calendar_settings`

Configuracao do escritorio:

```text
id
tenant_id
default_state_code
default_city_ibge_code
apply_national_holidays
apply_state_holidays
apply_city_holidays
apply_bank_holidays
auto_update_calendar
require_review_for_ambiguous_dates
timezone
created_at
updated_at
```

Essa configuracao nao deve substituir o tribunal do processo. Ela serve como
padrao quando o processo ainda nao tiver unidade judicial identificada.

### 6.3 `tenant_legal_calendar_overrides`

Regras especificas de um tenant:

```text
id
tenant_id
legal_calendar_date_id
enabled
is_non_business_day_override
notes
created_by
created_at
updated_at
```

O override deve ser auditado. Um usuario comum nao pode alterar globalmente a
data para todos os tenants.

### 6.4 `deadline_calculation_runs`

Historico de cada calculo:

```text
id
tenant_id
processo_id
agenda_evento_id
source_event_id
start_date
business_days
calculated_date
calendar_context
skipped_dates
rule_version
confidence
requires_review
status
created_at
```

Essa tabela permite explicar por que um prazo chegou em determinada data e
recalcular sem perder o historico anterior.

## 7. RLS e seguranca

### 7.1 Dados globais

`legal_calendar_dates` pode ser uma tabela global de leitura, mas a escrita
deve ficar limitada a rotinas administrativas ou a um papel de super admin.

### 7.2 Dados por tenant

`tenant_legal_calendar_settings`, `tenant_legal_calendar_overrides` e
`deadline_calculation_runs` devem usar RLS por `tenant_id`, consultando o
vinculo real do usuario em `public.users`.

Nao usar metadata editavel do usuario para autorizar acesso.

### 7.3 Tokens da API

O token da API de feriados deve ficar:

- no servidor/Vercel ou em uma configuracao administrativa criptografada;
- nunca em `NEXT_PUBLIC_*`;
- nunca no navegador;
- nunca em logs;
- nunca em payload enviado ao CS.

Se o mesmo token servir para todos os tenants, a integracao deve ser global.
Se a API exigir configuracao por escritorio, o token deve ser criptografado e
isolado por tenant.

## 8. Fluxo de atualizacao do calendario

```text
Scheduler
  -> determina anos necessarios
  -> consulta API de feriados
  -> consulta calendarios oficiais dos tribunais
  -> normaliza datas
  -> deduplica por escopo e data
  -> registra conflitos
  -> publica datas confirmadas
  -> atualiza versao do calendario
  -> reavalia prazos afetados
  -> notifica quando houver mudanca relevante
```

### 8.1 Anos necessarios

O sistema deve manter pelo menos:

- ano atual;
- ano seguinte;
- periodo historico necessario para os processos ativos.

Para prazos antigos, buscar somente o periodo realmente usado, evitando
consultas desnecessarias.

### 8.2 Idempotencia

A importacao deve usar uma chave equivalente a:

```text
scope + state + city + tribunal + unit + date + normalized_name
```

Executar a sincronizacao novamente nao pode criar feriados duplicados.

### 8.3 Falha parcial

Se a API nacional funcionar e a municipal falhar:

- salvar o resultado nacional;
- marcar a municipal como indisponivel;
- mostrar aviso;
- nao apagar dados anteriores validos;
- tentar novamente com backoff;
- impedir que o sistema finja que o calendario esta completo.

## 9. Uso no calculo de prazos

### 9.1 Nova assinatura recomendada

O calculador nao deve receber somente `Date` e quantidade de dias. Deve receber
o contexto do processo:

```ts
calcularPrazoFatal({
  dataInicio,
  diasUteis,
  tenantId,
  processoId,
  tribunalId,
  unidadeJudicial,
  calendarioVersion,
  regraContagem,
});
```

### 9.2 Ordem de resolucao do calendario

1. suspensao ou recesso especifico da unidade;
2. suspensao ou feriado especifico do tribunal;
3. feriado municipal da comarca;
4. feriado estadual;
5. feriado nacional;
6. fim de semana;
7. regras manuais autorizadas do tenant.

Em caso de conflito, a regra mais especifica deve prevalecer, mas o conflito
deve ser registrado.

### 9.3 Expediente parcial

Para prazos contados por dia, uma data com expediente parcial pode continuar
sendo dia util. Para audiencia, atendimento ou tarefa com horario, o sistema
deve considerar o intervalo de funcionamento e alertar o usuario.

### 9.4 Data inicial e data final

O calculo precisa registrar se a regra:

- exclui o dia do fato;
- inclui o primeiro dia util seguinte;
- usa dias corridos;
- usa dias uteis;
- possui horario limite;
- possui prorrogacao para o proximo dia util.

O sistema nao deve assumir que todo prazo juridico segue a mesma regra.

## 10. Integracao com Mural, DataJud e PDPJ

### 10.1 Mural

Quando o Regex identificar prazo:

1. salvar o texto de origem;
2. salvar quantidade e unidade do prazo;
3. identificar data de disponibilizacao/intimacao;
4. identificar tribunal e unidade;
5. solicitar calculo ao motor de prazos;
6. criar ou atualizar `agenda_eventos`;
7. salvar `deadline_calculation_runs`;
8. marcar revisao quando a confianca for baixa.

### 10.2 DataJud

O DataJud pode fornecer movimentacoes e datas processuais, mas nem sempre
fornece a explicacao completa do prazo. Ele deve alimentar o contexto, nao
substituir a evidencia do Mural quando esta existir.

### 10.3 PDPJ

Textos e documentos extraidos pelo CS chegam ao Web. O Web executa Regex/IA e,
se encontrar prazo ou audiencia:

- registra a evidencia;
- identifica o processo;
- usa tribunal/unidade do processo;
- calcula a data;
- cria ou atualiza a Agenda;
- indica que a origem foi PDPJ/documento.

### 10.4 Deduplicacao de eventos

O evento de prazo deve usar uma chave de origem. Se Mural e PDPJ encontrarem o
mesmo prazo, o sistema deve manter um evento consolidado com varias fontes,
sem criar duas tarefas para o advogado.

## 11. Exibicao na Agenda

O calendario deve mostrar datas juridicas com hierarquia visual:

- feriado: cor discreta e etiqueta "Feriado";
- suspensao: destaque forte e alerta;
- recesso: faixa de periodo;
- expediente parcial: icone de horario;
- ponto facultativo: cor neutra e texto explicativo;
- data comemorativa: visual secundario.

O usuario deve conseguir:

- filtrar por tipo;
- filtrar por tribunal;
- ver a fonte;
- abrir a observacao e o link oficial;
- diferenciar data juridica de evento do escritorio;
- visualizar o motivo pelo qual um prazo caiu em determinada data.

No modo semanal, a Agenda deve indicar dias nao uteis sem impedir o arraste de
eventos manuais. Para audiencia oficial ou prazo processual, o comportamento
deve seguir a regra de confirmacao ja definida no MeuJudi.

## 12. Alertas e reavaliacao

Quando uma data oficial for alterada:

1. localizar calculos dependentes;
2. recalcular somente os afetados;
3. comparar a data anterior e a nova;
4. atualizar o evento se a regra permitir;
5. registrar a mudanca;
6. notificar o responsavel;
7. solicitar revisao quando a diferenca for critica.

O sistema nao deve alterar silenciosamente um prazo que ja foi marcado como
conferido manualmente. Nesse caso, deve mostrar a divergencia e pedir acao.

## 13. Super Admin

O Super Admin deve ter uma area para monitorar:

- ultima consulta por fonte;
- quantidade de datas recebidas;
- datas novas, alteradas e removidas;
- erros por endpoint;
- tribunais sem calendario configurado;
- conflitos entre API e ato oficial;
- quantidade de prazos recalculados;
- tenants afetados;
- calculos pendentes de revisao.

Cada execucao deve possuir um identificador e uma pagina de detalhes com:

- endpoint consultado;
- ano;
- escopo;
- duracao;
- status HTTP sem segredo;
- quantidade de registros;
- erro sanitizado;
- versao publicada do calendario.

## 14. Fases de implementacao

As fases devem ser executadas uma por vez. A proxima fase so comeca depois da
anterior estar testada e aceita.

### Fase 0 - Inventario e contrato

**Objetivo:** definir os campos, fontes e regras sem alterar o calculo atual.

**Entregas:**

- inventario do gerador do EBP;
- mapa dos campos de `agenda_eventos`;
- catalogo de tipos de datas;
- definicao de fonte e confianca;
- regras de prioridade entre escopos;
- lista de tribunais e unidades que precisam de calendario proprio.

**Aceite:** nenhuma data comemorativa e tratada como feriado juridico por
engano.

### Fase 1 - Modelo global e RLS

**Objetivo:** criar o catalogo de datas e o historico de calculo.

**Entregas:**

- migration de `legal_calendar_dates`;
- migration de configuracoes por tenant;
- migration de overrides;
- migration de `deadline_calculation_runs`;
- indices e constraints;
- RLS e grants corretos;
- verificacao com advisors do Supabase.

**Aceite:** tenant A nao le configuracoes nem calculos do tenant B; datas
globais permanecem somente leitura para usuarios comuns.

### Fase 2 - Cliente da Feriados API

**Objetivo:** adaptar o cliente do EBP para o Web.

**Entregas:**

- cliente server-side;
- token fora do navegador;
- endpoints nacional, estadual, municipal e bancario;
- paginacao;
- timeout e retry;
- normalizacao de nomes e datas;
- deduplicacao;
- log sanitizado.

**Aceite:** importar um ano sem duplicar registros e registrar falha parcial
sem apagar o calendario anterior.

### Fase 3 - Calendario oficial dos tribunais

**Objetivo:** complementar a API geral com fontes especificas.

**Entregas:**

- relacionamento com `tribunais` e unidades;
- estrutura para suspensoes e recessos;
- links de atos oficiais;
- status `confirmado`, `pendente_revisao` e `rejeitado`;
- tela administrativa para validacao.

**Aceite:** um feriado municipal nao e aplicado a um tribunal de outro
municipio sem justificativa.

### Fase 4 - Motor de dias uteis

**Objetivo:** substituir a lista fixa nacional.

**Entregas:**

- novo calculador contextual;
- exclusao ou marcacao da funcao antiga;
- regras de data inicial;
- suspensoes por periodo;
- expediente parcial;
- registro de datas puladas;
- versao do calendario usada.

**Aceite:** o mesmo prazo inicial produz resultados diferentes quando os
processos pertencem a calendarios judiciais diferentes, com explicacao.

### Fase 5 - Integracao com extracao

**Objetivo:** ligar Mural, DataJud e PDPJ ao motor.

**Entregas:**

- prazo extraido com evidencia;
- data de disponibilizacao/intimacao;
- tribunal e unidade;
- calculo de data fatal;
- evento de Agenda idempotente;
- deduplicacao entre fontes;
- revisao humana por baixa confianca.

**Aceite:** uma comunicacao do Mural cria ou atualiza um prazo sem duplicar o
evento quando o DataJud ou PDPJ encontrar o mesmo fato.

### Fase 6 - Agenda visual

**Objetivo:** transformar datas juridicas em informacao util.

**Entregas:**

- badges por tipo;
- legenda;
- filtros;
- tooltip/detalhe da fonte;
- destaque de suspensao e recesso;
- visualizacao mensal e semanal;
- explicacao do calculo no modal do evento.

**Aceite:** o usuario diferencia feriado, prazo, audiencia e evento manual sem
abrir uma tela tecnica.

### Fase 7 - Recalculo e alertas

**Objetivo:** tratar mudancas de calendario sem perder confiabilidade.

**Entregas:**

- detectar datas alteradas;
- localizar calculos dependentes;
- recalcular;
- comparar resultados;
- notificar responsavel;
- respeitar revisao manual;
- auditar cada alteracao.

**Aceite:** nenhuma data fatal muda silenciosamente depois de uma atualizacao.

### Fase 8 - Super Admin e operacao

**Objetivo:** permitir acompanhar a saude do calendario.

**Entregas:**

- historico de importacoes;
- erros por fonte;
- cobertura por tribunal;
- conflitos;
- datas pendentes de validacao;
- prazos recalculados;
- acao manual de reprocessamento.

**Aceite:** um erro de uma fonte pode ser localizado, explicado e reprocessado
sem consultar diretamente os logs do servidor.

### Fase 9 - Testes e ativacao gradual

**Objetivo:** colocar a funcionalidade em producao com controle.

**Entregas:**

- testes unitarios de dias uteis;
- testes de timezone;
- testes de feriado em fim de semana;
- testes de duplicidade;
- testes de RLS;
- comparacao com casos reais;
- feature flag por tenant;
- ativacao inicialmente para o tenant de teste;
- monitoramento de divergencias.

**Aceite:** o novo motor pode ser comparado com o calculo antigo antes de se
tornar a fonte oficial.

## 15. Casos de teste obrigatorios

1. Feriado nacional em dia de semana.
2. Feriado nacional no sabado.
3. Feriado municipal da comarca.
4. Feriado estadual que nao vale para outro estado.
5. Suspensao de varios dias.
6. Expediente parcial.
7. Recesso atravessando o ano.
8. Duas fontes informando a mesma data.
9. API fora do ar com calendario anterior disponivel.
10. API retornando pagina duplicada.
11. Alteracao de feriado depois do calculo.
12. Prazo marcado como revisado manualmente.
13. Processo sem tribunal identificado.
14. Processo com unidade judicial identificada.
15. Tenant A tentando consultar calendario privado do tenant B.
16. Mudanca de horario e timezone no Brasil.

## 16. O que esta fora desta primeira implementacao

- calcular automaticamente todo tipo de prazo juridico sem evidencia;
- substituir a conferencia do advogado;
- considerar ponto facultativo como feriado por padrao;
- baixar PDFs;
- usar a API de feriados para validar movimentacoes;
- aplicar o feriado do escritorio a todos os processos;
- criar integracao com calendario pessoal externo;
- usar IA para decidir se uma data e oficialmente nao util.

## 17. Resultado esperado

Ao final, o MeuJudi devera:

- mostrar feriados e suspensoes relevantes na Agenda;
- calcular dias uteis usando o contexto do processo;
- explicar cada data fatal calculada;
- integrar prazos encontrados pelo Mural, DataJud e PDPJ;
- evitar eventos duplicados;
- preservar historico e evidencia;
- alertar quando uma regra mudar;
- permitir revisao humana;
- manter isolamento entre tenants;
- monitorar tudo pelo Super Admin.

O sistema de feriados deixa de ser apenas uma decoracao do calendario e passa
a ser uma infraestrutura de confiabilidade para prazos, alertas e operacao
diaria do escritorio.

## 18. Documentos relacionados

- [Politica de sincronizacao unificada](21-politica-sincronizacao-unificada.md)
- [Motor unificado de extracao](20-motor-unificado-extracao.md)
- [Extracao PDPJ e fila do CS](22-extracao-pdpj-e-fila-cs.md)
- [Refatoracao do CS 0.3.0](23-meujudi-cs-v0.3.0-refatoracao.md)
- [Auditoria do motor de extracao](auditoria-motor-extracao/)
