# ADR-010: Migração da infraestrutura da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (autor do registro no canal; os demais decisores não constam nas fontes)
- **Relações:**
  - supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md) — Hospedagem numa VPS única

## Contexto e problema

A hospedagem em VPS única (ADR-003) foi substituída pela AWS. O canal registra a migração apenas depois de concluída: não há discussão prévia, motivo, alternativas nem data de decisão. A data acima é a do registro no canal.

## Fatores de decisão

- **Needs Input:** os fatores que levaram à migração não estão nas fontes. Falta saber qual problema ou objetivo motivou a mudança.
- Indícios do contexto, que **não são motivo registrado** e não devem ser lidos como causa: em 2020-02-12 Rafael disse "se um dia a gente for pra lá a gente revê" sobre SQS; houve problemas de disco e carga na VPS (contexto/slack/arquitetura.md, 2020).

## Opções consideradas

1. **Migrar para a AWS (RDS, ElastiCache, aplicação e worker)** (escolhida) — segundo o registro de 2021-06-07, a migração "terminou na sexta" e a VPS seria desligada no dia 30.
2. **Needs Input:** alternativas avaliadas (outro provedor, VPS maior) não constam nas fontes.

### Prós e contras das opções

- **Needs Input:** as fontes não trazem prós e contras de nenhuma opção avaliada na decisão.

## Decisão

Opção escolhida: "Migrar para a AWS (RDS, ElastiCache, aplicação e worker)".

- **Needs Input:** o porquê da escolha não está registrado nas fontes. Falta saber o motivo.

## Consequências

### Positivas
- Bom, porque a infraestrutura passou a ter RDS, ElastiCache e balanceador com duas instâncias (docs/postmortems/2022-04-12-deploy-travado.md, contexto de infra; contexto/slack/arquitetura.md, 2021-08-10).
- Bom, porque o banco gerenciado tem criptografia em repouso (contexto/emails/2022-05-03-dpo-criptografia.md).

### Negativas
- Ruim, porque rodar em mais de uma instância expôs estado local (anexos e sessão em disco), tratado nas [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) e [ADR-012](ADR-012-sessoes-no-redis.md).
- Ruim, porque o limite de conexões do RDS é uma preocupação (contexto/atas/2022-05-20-reuniao-tenancy.md).

## Needs Input

- **Needs Input:** o motivo da migração da VPS para a AWS.
- **Needs Input:** as alternativas avaliadas (outro provedor, VPS maior).
- **Needs Input:** a data em que a decisão foi tomada (só se conhece a data do registro, 2021-06-07).

## Evidências
- **Commits:** `69b2887` — chore: configuração para rodar atrás do load balancer (2021-05-11)
- **Commits:** `cad4e26` — chore: remove script de deploy da vps (2021-06-08)
- **Commits:** `d93c79b` — feat(infra): scheduler em contêiner próprio (2021-06-15)
- **Commits:** `3f8c39d` — feat: rota de health check (2021-06-22)
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`
- **Arquivos:** `docker-compose.yml`
- **Arquivos:** `routes/web.php` (rota `/health`)
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-06-07, Rafael Lima: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-12, Rafael Lima: "se um dia a gente for pra lá a gente revê" (indício, não motivo registrado)
