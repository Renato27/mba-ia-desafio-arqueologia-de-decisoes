# ADR-003: Hospedagem numa VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (ata do kickoff técnico)
- **Relações:**
  - superseded by [ADR-010](ADR-010-migracao-para-aws.md) — Migração da infraestrutura da VPS para a AWS

## Contexto e problema
A ata do kickoff técnico registra: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups." Produção roda numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor (`docs/ARQUITETURA.md`, seção Infraestrutura).

**Needs Input:** a ata só registra a escolha, sem motivo nem alternativas (nuvem gerenciada, PaaS). Falta saber o motivo da escolha e qual provedor foi contratado.

## Fatores de decisão
**Needs Input:** não há fatores de decisão registrados nas fontes.

## Opções consideradas
1. **VPS única contratada pelo Rafael** (escolhida) — nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.

**Needs Input:** alternativas avaliadas (por exemplo nuvem gerenciada, PaaS) não estão registradas.

### Prós e contras das opções
**VPS única**
- Bom, porque é simples e barato para 3 clínicas — **Needs Input:** isso não está escrito nas fontes.
- Ruim, porque o disco chegou a 85% e foi preciso limpar dumps manualmente (Slack #arquitetura 2020-05-06).
- Ruim, porque o Postgres ficava "apertado na VPS de tarde", o que pesou contra fila em banco (Slack #arquitetura 2020-02-12).
- Ruim, porque o SMTP da VPS ficava lento (Slack #arquitetura 2020-02-11).

## Decisão
Opção escolhida: "VPS única contratada pelo Rafael". Motivo: **Needs Input** — a ata só registra a escolha, sem motivo.

## Consequências
### Positivas
- **Needs Input:** simples e barato para 3 clínicas não está escrito nas fontes.

### Negativas
- Ruim, porque o disco da VPS chegou a 85% e exigiu limpeza manual de dumps.
- Ruim, porque o Postgres ficava apertado na VPS à tarde.
- Ruim, porque o SMTP da VPS ficava lento.

## Needs Input
- **Needs Input:** qual o motivo da escolha de uma VPS única e quais alternativas foram avaliadas.
- **Needs Input:** qual provedor foi contratado.

## Evidências
- **Commits:** `48fa4b5` — script de deploy na vps (2019-06-25)
- **Commits:** `cad4e26` — chore: remove script de deploy da vps (2021-06-08)
- **Arquivos:** `scripts/deploy.sh` (removido em cad4e26)
- **Arquivos:** `docs/ARQUITETURA.md`
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` — 2019-04-02, Juliana Prado: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups."
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-05-06, Marcos Teixeira: "o disco da VPS tá em 85%, quem cuida dos backups?"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-12, Rafael Lima: "Postgres, que já fica apertado na VPS de tarde"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-11, Juliana Prado: "o smtp da VPS fica lento de tarde"
