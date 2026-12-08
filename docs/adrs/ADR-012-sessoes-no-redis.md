# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado (contexto/slack/arquitetura.md)
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-para-aws.md) — Migração da infraestrutura da VPS para a AWS
  - relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md) — Fila Redis com worker dedicado

## Contexto e problema

Com a segunda instância atrás do balanceador, usuários eram deslogados "do nada": a sessão ficava em arquivo (`storage/framework/sessions`) e, ao trocar de instância, a sessão se perdia (Thiago e Juliana).

## Fatores de decisão

- A sessão em arquivo não sobrevive à troca de instância.
- O Redis já existia no ElastiCache e já era usado pela fila (ADR-005): "é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael).

## Opções consideradas

1. **Sessão em arquivo** — estado anterior, inviável com duas instâncias.
2. **Sessão no Redis** (escolhida).

**Needs Input:** driver database, cookie e sticky session não foram discutidos nas fontes.

### Prós e contras das opções

**Sessão em arquivo**
- Ruim, porque ao trocar de instância o usuário perde a sessão.

**Sessão no Redis**
- Bom, porque o Redis já existia (fila, ADR-005) e basta `SESSION_DRIVER=redis` com a conexão existente.
- Bom, porque a sessão sobrevive à troca de instância.
- Ruim, porque o Redis passa a ser ponto único também para sessão (além de fila e cache).

## Decisão

Opção escolhida: "Sessão no Redis", porque o Redis já estava no ElastiCache e usar `SESSION_DRIVER=redis` aproveita a conexão que já existe.

## Consequências

### Positivas
- Bom, porque a sessão sobrevive à troca de instância.

### Negativas
- Ruim, porque o Redis passa a ser ponto único também para sessão, além de fila e cache.

## Needs Input

- **Needs Input:** driver database, cookie e sticky session não foram discutidos nas fontes. Falta saber se foram avaliados.

## Evidências
- **Commits:** `4e96d46` — feat: sessões no redis (2021-08-17)
- **Arquivos:** `config/session.php`
- **Arquivos:** `config/cache.php`
- **Arquivos:** `.env.example` (`SESSION_DRIVER=redis`)
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Juliana Prado: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Rafael Lima: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Rafael Lima: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe"
