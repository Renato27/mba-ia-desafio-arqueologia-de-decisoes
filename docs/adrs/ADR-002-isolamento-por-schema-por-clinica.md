# ADR-002: Isolamento de dados por schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (ata do kickoff técnico)
- **Relações:**
  - superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md) — Schema único com `tenant_id` e escopo global na aplicação

## Contexto e problema
O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica para outra. `docs/ARQUITETURA.md` repete o mesmo motivo (as fontes concordam).

## Fatores de decisão
- LGPD: dados de saúde são sensíveis.
- Orientação do advogado de isolar os dados de cada clínica da forma mais forte que for viável.
- Um erro de programação não pode expor pacientes de outra clínica.

## Opções consideradas
1. **Um schema PostgreSQL por clínica** (escolhida) — cada clínica ganha seu schema (`clinica_<slug>`) com as mesmas tabelas.
2. **Banco único com coluna `clinica_id` filtrada nas consultas** — descartada.

### Prós e contras das opções
**Schema por clínica**
- Bom, porque uma consulta esquecida não enxerga outra clínica.
- Ruim, porque exige um jeito de migrar todos os schemas e de criar o schema de cada clínica nova (Rafael já previa na ata).

**Banco único com `clinica_id`**
- Ruim, porque há risco de vazamento entre clínicas: "basta uma consulta sem o filtro".

## Decisão
Opção escolhida: "Um schema PostgreSQL por clínica", porque a LGPD e a orientação do advogado pedem o isolamento mais forte viável, e com schemas separados uma consulta esquecida não enxerga outra clínica.

## Consequências
### Positivas
- Bom, porque uma consulta esquecida não enxerga outra clínica.

### Negativas
- Ruim, porque é preciso um comando para migrar todos os schemas e outro para criar o schema de cada clínica.
- Ruim, porque o tempo de migração cresce com o número de clínicas: em 2022-04-12 o `tenants:migrate` levou 5h30 em 380 schemas, o que motivou a ADR-014.

## Evidências
- **Commits:** `3b304c1` — wip tenancy (2019-05-06)
- **Commits:** `7a4da6a` — schema por clinica: migrations da clinica separadas e search_path no middleware (2019-05-08)
- **Commits:** `797ec44` — comando tenants:migrate (2019-05-10)
- **Commits:** `47031f4` — comando pra criar clinica nova (tenants:criar) (2019-05-17)
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php` (removido em 827b1b7)
- **Arquivos:** `app/Console/Commands/TenantsMigrate.php` (removido em 827b1b7)
- **Arquivos:** `app/Console/Commands/CriarTenant.php` (removido em 827b1b7)
- **Arquivos:** `app/Tenancy/GerenciadorSchemas.php` (removido em 827b1b7)
- **Arquivos:** `docs/ARQUITETURA.md`
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` — 2019-04-02, Juliana Prado: "**Decidido:** isolamento por **um schema por clínica** no banco."
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` — 2019-04-02, Juliana Prado: "basta uma consulta sem o filtro para mostrar dados de outra clínica"
- **Rastros:** `docs/postmortems/2022-04-12-deploy-travado.md` — 2022-04-12, `tenants:migrate` "precisou passar por 380 schemas e levou cerca de 5h30 para terminar"
