# Arqueologia de decisões da Horalis

Reconstruí o porquê das decisões de arquitetura da Horalis (SaaS de agendamento para clínicas, no ar desde 2019) a partir de código, histórico do git e rastros exportados. A IA fez a maior parte da leitura e da escrita; eu conduzi a investigação, defini o que cada modelo fazia e conferi cada afirmação contra as fontes. A entrega tem:

- 15 ADRs (2019–2023), com índice;
- HLD do estado atual do sistema (conferido no código do HEAD);
- diagramas C4 níveis 1, 2 e 3 em PlantUML.

Enunciado original do desafio: https://github.com/Renato27/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md

## Como navegar a entrega

Ordem sugerida de leitura:

| # | Caminho | O que é |
|---|---------|---------|
| 1 | `docs/adrs/README.md` | Índice, linha do tempo, grafo de relações e candidatos descartados |
| 2 | `docs/adrs/ADR-001...ADR-015` (`ADR-NNN-*.md`) | As 15 ADRs |
| 3 | `docs/HLD.md` | Retrato do sistema como está no HEAD |
| 4 | `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml` | C4: contexto, contêineres, componentes |
| 5 | `docs/adrs/mapeamento-decisoes.md` | Planilha intermediária com as evidências de cada decisão |

Só os arquivos `ADR-NNN-*.md` são ADRs. O índice e o `mapeamento-decisoes.md` ficam na mesma pasta, mas são apoio.

## Ferramentas de IA e papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| Claude Code com Claude Opus 5.5 (sessão principal) | Orquestrador e revisor. Leu fontes, git log e código, montou a planilha de decisões, escreveu os prompts dos executores, revisou cada entrega contra as fontes, rodou a verificação mecânica e fez os commits. |
| Claude Sonnet (subagentes executores) | Escreveram as ADRs 001–008 e 009–015 em paralelo, o HLD, os diagramas C4, o índice e este README, sempre a partir da planilha ou dos fatos passados, com a instrução de não acrescentar motivo que não estivesse nas fontes. |
| Claude Haiku (subagente de pesquisa) | Consultou a documentação oficial do MADR (adr.github.io/madr), do C4-PlantUML (github.com/plantuml-stdlib/C4-PlantUML, plantuml.com/stdlib) e da linha de comando do PlantUML. Devolveu URL e trecho de cada fonte e disse o que não conseguiu verificar (ex.: não achou `-checkonly` documentado na página da CLI). |
| Modelo revisor (advisor) | Consultado antes de fechar o plano de ADRs. |
| codebase-memory MCP | Índice do repositório verificado no início da sessão. A leitura de código foi feita direto nos arquivos. |
| Plugins do professor (adrs-management, diagrams-generator) | Não usados: não rodei os plugins. Decidi isso pelo aviso do enunciado: o gerador de ADR traduz status e Needs Input, usa outro formato de data e não cita commits, e o gerador de C4 parte de um FDD que o repositório não tem. Escrevi os templates à mão nos prompts. |
| Script Python próprio de verificação (fora do repositório) | Confere numeração, ordem de datas, status, seções, existência de cada hash (`git cat-file -e`) e caminho (`git log main -- <caminho>`), reciprocidade de supersedes/amends e se cada seta do Mermaid corresponde a um metadado. |

## Como organizei a investigação

1. PROMPT/enunciado.
2. `contexto/LEIA-ME.md`, depois atas, e-mail da DPO, Slack #arquitetura e #geral, `docs/ARQUITETURA.md` e o postmortem.
3. `git log` completo (163 commits) com `--stat`, cruzando cada commit com os rastros.
4. Leitura do código no HEAD: docker-compose, rotas, Kernel, Lembretes, Tenancy, Criptografia, Anexos, configs.
5. Planilha `docs/adrs/mapeamento-decisoes.md`, com uma linha por decisão: data, status, hashes, arquivos, porquê com a fonte, opções, Needs Input, divergências e relações. Junto, a lista de candidatos descartados pela regra dos 3 Es.
6. Executores formatando as ADRs a partir da planilha; HLD e C4 em paralelo, a partir do código.
7. Revisão de cada entrega, com devolução para correções.
8. Índice e README.
9. Verificação mecânica e commit.

Princípio: "o que não tem prova não conta". Quando a fonte não dá o porquê, a ADR diz Needs Input.

## Decisões de julgamento

- **Por que 15 ADRs:** cada uma é uma decisão estrutural, evidente nas fontes e que durou (ou foi substituída por outra decisão registrada); o que falhou em algum dos 3 Es está na lista de candidatos descartados do índice.
- **Motivo da unificação de schemas:** a ata de 2022 diz deploy; o Slack #geral de 2023-10-17 diz economia de RDS. Adotei a ata, registro contemporâneo da reunião de decisão, que descarta o custo como motivo. A divergência está registrada na ADR.
- **GraphQL vs REST:** `docs/ARQUITETURA.md` previa GraphQL; em 2021 decidiu-se REST. Por que o plano de GraphQL foi abandonado não está nas fontes, então a ADR marca Needs Input.
- **POC do Meilisearch:** não virou ADR, nem Rejected, porque falha no E de estável.
- **Migração para AWS:** só aparece nas fontes depois de feita, então o motivo é Needs Input.

## Prompts que escrevi

ADRs (trecho do prompt dos executores das ADRs 001–008):

```
Você é executor. [...] Tarefa: escrever as ADRs ADR-001 a ADR-008 em `docs/adrs/`, formatando o que está em `docs/adrs/mapeamento-decisoes.md` (leia-o inteiro primeiro). A planilha é a única fonte de motivos, opções, consequências, datas, hashes, caminhos e relações. Você pode abrir os rastros citados [...] para copiar trechos curtos LITERAIS como citação, mas NUNCA acrescente motivo, alternativa ou consequência que não esteja na planilha. Se faltar algo, escreva `**Needs Input:**` dizendo o que falta saber. Não dê opinião sobre a decisão.
[template MADR em português com Status/Data/Decisores/Relações e seções Contexto e problema, Fatores de decisão, Opções consideradas, Prós e contras, Decisão, Consequências (Positivas/Negativas), Needs Input, Divergência entre fontes, Evidências]
Regras duras:
- Status e relações usam SÓ os termos em inglês: Accepted, Superseded; supersedes, superseded by, amends, amended by, depends on, relates to.
- A data deve ser a da planilha e precisa aparecer também em algum commit ou rastro citado na seção Evidências.
- Use só hashes e caminhos da planilha. Antes de terminar, rode para cada hash `git cat-file -e <hash>` e para cada caminho `git log main --oneline -- <caminho>`.
```

HLD:

```
Você é executor. [...] Tarefa: escrever `docs/HLD.md` retratando o sistema como está no HEAD, conferido no código. [...]
Fatos já levantados (confira cada um no código antes de escrever; se o código discordar, siga o código e me relate) [...]
O que NÃO pode aparecer como atual (deixou de existir): schema por clínica/search_path/DefinirSchemaTenant/tenants:migrate, envio de lembrete por e-mail/SMTP/mailhog, envio síncrono no cron, anexos em disco local, sessão em arquivo, VPS/scripts/deploy.sh, GraphQL, microsserviço de agenda, Meilisearch/Scout. [...] docs/ARQUITETURA.md (2019) está DESATUALIZADO — não use como retrato atual.
```

Pesquisa (Haiku):

```
Pesquisa de documentação, sem editar arquivos de nenhum projeto. [...] Preciso de 4 respostas, cada uma com a URL e o trecho original da fonte oficial que a sustenta; diga explicitamente o que não conseguiu verificar. 1. MADR [...] 2. C4-PlantUML [...] 3. plantuml.jar [...] 4. Se a opção `-checkonly` existe [...]
```

Correção do C3 (devolução ao executor):

```
Revisei os 3 .puml; aplique, conferindo no código: [...] C3: a ordem dos middlewares está errada — routes/web.php e routes/api.php usam ['auth', 'tenant'] [...] a autenticação vem antes do IdentificarTenant [...] O evento AgendamentoStatusAlterado é disparado pelo model (app/Models/Agendamento.php:86), não pelos controllers [...]
```

## Onde a IA errou e como percebi

| # | Erro | Evidência | Correção |
|---|------|-----------|----------|
| 1 | O modelo revisor propôs uma ADR "Remoção do canal de e-mail" em 2023-12-05 (commit 5b4aca3), com Needs Input. | `ecca671` (2020-03-16) muda o padrão de `LEMBRETES_CANAL` de email para sms; `16d93d2` (2023-09-12) cria a `FabricaDeCanais` só com whatsapp e sms. O `5b4aca3` apenas apaga `EmailCanal.php`, que já não era usado: limpeza de código morto, não decisão. | Virou item da lista de candidatos, sem ADR. |
| 2 | Sonnet (C4, nível 3) desenhou nginx → IdentificarTenant → autenticação, com o tenant antes da autenticação. | `routes/web.php` e `routes/api.php` aplicam `['auth', 'tenant']` / `['auth:sanctum', 'tenant']`, e `IdentificarTenant` lê `$request->user()->tenant_id` (401 sem usuário). | Ordem corrigida para auth → tenant. |
| 3 | Sonnet (C4) pôs os controllers disparando `AgendamentoStatusAlterado` e um listener "registrando histórico" no banco. | O dispatch está em `app/Models/Agendamento.php:86`; `RegistrarMudancaDeStatus` só faz `Log::info`. | Corrigido no C3. |
| 4 | Sonnet (C4, nível 2) disse que a aplicação web "enfileira jobs" no Redis. | `grep -rn dispatch app` mostra que o único despacho de job é em `EnfileirarLembretes`, executado pelo scheduler. | A relação app→Redis ficou "sessão e cache". |
| 5 | Sonnet (ADR-010) escreveu "migração concluída em 2021-06-04", data deduzida do calendário a partir de "terminou na sexta", que nenhuma fonte cita. | Nenhuma fonte traz a data 2021-06-04. | Trocado pelo texto literal do registro de 2021-06-07. |
| 6 | Sonnet (ADRs 006, 008, 009) citou "a planilha" (o artefato intermediário) como fonte dentro das ADRs. | A planilha não é fonte primária. | As frases passaram a citar a fonte real (Slack 2021-02-18) ou a marcar Needs Input. |
| 7 | Os fatos que eu mesmo passei ao executor do HLD tinham imprecisões, e ele as pegou no código. | `RelatorioFaltas` não usa `DB::table`, e sim Eloquent com `where tenant_id` explícito; o reagendamento não tem rota própria e é o campo `reagendar_de` no `POST /api/v1/agendamentos`. | Por isso cada prompt manda conferir no código e relatar divergências. |
| 8 | Sonnet (ADR-011) citou `storage/app/anexos` e `adobe/s3mock` em crase, como se fossem caminhos do repositório. Meu script não pegou, porque só checava caminhos com extensão de arquivo; o modelo revisor apontou a lacuna. | `git log main -- storage/app/anexos` volta vazio. `adobe/s3mock` é nome de imagem Docker, não caminho. | Passei a citar o disco `anexos` de `config/filesystems.php` (removido em d7a7363) e o serviço `s3` do `docker-compose.yml`, e varri todos os caminhos sem extensão e os hashes fora de crase. |
| 9 | Sonnet (C4 nível 2) deixou `Rel(equipe, navegador, "Usa")` sem tecnologia. | O enunciado exige tecnologia ou protocolo em cada relação do C2. | A relação passou a ter tecnologia, e conferi por grep que nenhum `Rel` dos três níveis ficou com só três argumentos. |

## Verificação final

Checagens rodadas antes do commit da entrega:

- **ADRs:** o script de verificação passou sem erro. Ele confere:
  - 15 arquivos `ADR-NNN-*.md`, numerados de 001 a 015 sem buracos e em ordem de data;
  - status e data em cada ADR, e as seções obrigatórias;
  - que todo hash citado passa em `git cat-file -e` e todo caminho citado tem histórico em `git log main -- <caminho>`;
  - que a data de cada ADR aparece numa evidência citada;
  - que `supersedes`/`superseded by` e `amends`/`amended by` estão nas duas pontas, e que as ADRs substituídas têm status `Superseded`;
  - que as 14 setas do Mermaid do índice correspondem uma a uma aos pares declarados nos metadados.
- **Restrição de escopo:** `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista nenhum arquivo, e o commit do enunciado (`683762f`) é ancestral da `main`.
- **PlantUML:** `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` terminou com código 0. Os três `.puml` usam a stdlib (`!include <C4/C4_Context>`, `<C4/C4_Container>`, `<C4/C4_Component>`).
  - A release mais recente (v1.2026.10) exige Java 11, e a máquina só tinha Java 8 (`UnsupportedClassVersionError`). Primeiro rodei com as releases oficiais v1.2024.8 e v1.2023.13, no Java 8; depois, com a v1.2026.10 num JDK 21 portátil (Eclipse Temurin). Todas terminaram com código 0.
  - Para conferir que o `-checkonly` acusa erro de verdade, rodei-o contra um arquivo quebrado de propósito: saiu com código 200.
