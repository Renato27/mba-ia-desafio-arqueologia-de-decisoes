# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira (contexto/atas/2022-05-20-reuniao-tenancy.md)
- **Relações:**
  - supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) — Isolamento de dados por schema PostgreSQL por clínica
  - depends on [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md) — Criptografia em nível de campo para CPF e notas clínicas

## Contexto e problema

Reunião para cumprir a ação "Avaliar o modelo de multi-tenancy" do postmortem do deploy de 2022-04-12, em que o `tenants:migrate` levou 5h30 para passar pelos 380 schemas e clínicas ficaram com erro 500 enquanto seus schemas não eram migrados. Dois problemas a resolver: o tempo de migration cresce com o número de clínicas (380 hoje, previsão de mais de 600 até o fim de 2023) e o deploy tem estado misto, com parte das clínicas no schema novo e parte no antigo.

## Fatores de decisão

- Tempo de migration que cresce com o número de clínicas.
- Estado misto durante o deploy.
- Condição: a criptografia de campos (ADR-013) deve estar em produção antes da unificação.

## Opções consideradas

1. **Manter um schema por clínica, com migrations em paralelo** — descartada.
2. **Um banco por clínica** — descartada.
3. **Schema único com Row Level Security (RLS) do Postgres** — descartada.
4. **Schema único com `tenant_id` e escopo global na aplicação (`BelongsToTenant`)** (escolhida).

### Prós e contras das opções

**Schemas por clínica com migrations em paralelo**
- Bom, porque em teste com 8 processos o tempo cairia de 5h30 para cerca de 50 minutos.
- Ruim, porque só reduz o tempo e o mantém crescendo com o número de clínicas.
- Ruim, porque o deploy continua com estado misto.
- Ruim, porque o paralelismo é limitado pela carga que o banco aguenta.

**Um banco por clínica**
- Ruim, porque piora a migração (380 bancos, cada um com conexão separada).
- Ruim, porque complica custo e gestão de conexões, e o limite de conexões do RDS já é uma preocupação.

**Schema único com RLS**
- Ruim, porque conflita com o pool de conexões: a variável de sessão pode vazar entre requisições e jobs.
- Ruim, porque ninguém do time domina RLS.

**Schema único com `tenant_id` e escopo global**
- Bom, porque a migration roda uma vez só, independentemente do número de clínicas.
- Bom, porque o deploy deixa de ter estado misto.
- Ruim, porque uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica.
- Ruim, porque a separação física deixa de existir.

## Decisão

Opção escolhida: "Schema único com `tenant_id` e escopo global na aplicação (`BelongsToTenant`)", porque a migration roda uma vez só e o deploy deixa de ter estado misto. Na ata: "o motivo é o deploy".

## Consequências

### Positivas
- Bom, porque o `tenants:migrate` deixa de existir.
- Bom, porque caem o número de conexões e o volume de metadados, com provável RDS menor. Efeito colateral citado por Thiago; a ata registra: "Não foi motivo da escolha".

### Negativas
- Ruim, porque uma consulta fora do escopo global pode vazar dados de outra clínica; mitigação: testes de isolamento e revisão obrigatória de `withoutGlobalScopes` e `DB::table`.
- Ruim, porque o fim da separação física aumenta o peso dos dados sensíveis em texto claro; condição: ADR-013 antes.
- Ruim, porque a reescrita introduziu um bug de fuso nos lembretes (contexto/slack/geral.md, 2022-11-08, commit 81c9949).

## Divergência entre fontes

- **contexto/atas/2022-05-20-reuniao-tenancy.md (ata de 2022-05-20):** a economia no RDS foi efeito colateral, "Não foi motivo da escolha"; Rafael pediu para não vender a mudança como economia, "porque o motivo é o deploy".
- **contexto/slack/geral.md (2023-10-17):** Helena: "a unificação do banco foi pra economizar no RDS"; Thiago: "sim, a conta caiu bastante depois disso".
- **Adotada:** a ata de 2022. É registro contemporâneo, escrito na própria reunião de decisão, com todos os decisores, e descarta explicitamente o motivo de custo. As mensagens de 2023 são lembrança de mais de um ano depois, de quem não estava na reunião (Helena), e confirmam o efeito (a conta caiu), não o motivo. O postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`) também aponta o deploy.

## Evidências
- **Commits:** `396964c` — feat: escopo global de tenant nos models (2022-06-07)
- **Commits:** `e75b0d0` — feat: middleware IdentificarTenant (2022-06-08)
- **Commits:** `08fab1a` — feat: tabelas da clínica no schema public com tenant_id (2022-06-09)
- **Commits:** `f60eb60` — chore: comando para copiar os dados dos schemas (2022-06-14)
- **Commits:** `f61f605` — test: isolamento entre clínicas (2022-06-21)
- **Commits:** `827b1b7` — refactor: remove schema por clínica (2022-06-28)
- **Commits:** `9356b12` — fix(api): tenant identificado pelo dono do token (2022-07-12)
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`
- **Arquivos:** `app/Tenancy/TenantScope.php`
- **Arquivos:** `app/Tenancy/TenantContext.php`
- **Arquivos:** `app/Http/Middleware/IdentificarTenant.php`
- **Arquivos:** `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- **Arquivos:** `app/Console/Commands/UnificarSchemas.php` (removido em d7a7363)
- **Arquivos:** `docs/postmortems/2022-04-12-deploy-travado.md`
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md` — 2022-05-20, Marcos Teixeira (redação): "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto"
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md` — 2022-05-20: "Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."
- **Rastros:** `contexto/slack/geral.md` — 2023-10-17, Helena Duarte: "a unificação do banco foi pra economizar no RDS"
