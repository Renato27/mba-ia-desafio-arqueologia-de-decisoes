# ADR-005: Fila Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) — Lembretes enviados de forma síncrona por comando agendado no cron

## Contexto e problema
Clínicas reclamaram de lembretes duplicados: o envio síncrono via SMTP, lento à tarde, fez o `lembretes:enviar` levar 14 min, e a execução seguinte (cron a cada 10 min) pegou os mesmos agendamentos (Slack #arquitetura 2020-02-11).

## Fatores de decisão
- Lembretes duplicados por sobreposição de execuções.
- Envio síncrono via SMTP lento.
- `withoutOverlapping` sozinho resolve a duplicação, mas atrasa os lembretes (Juliana): "resolve a duplicação, não o tempo".

## Opções consideradas
1. **Só `withoutOverlapping` no schedule** — paliativo; entra junto com a fila.
2. **Fila com driver database** — descartada.
3. **Fila SQS** — descartada.
4. **Redis com worker dedicado** (escolhida) — comando vira `lembretes:enfileirar` e um job por lembrete.

### Prós e contras das opções
**Só `withoutOverlapping`**
- Ruim, porque a execução seguinte só pula e os lembretes atrasam; resolve a duplicação, não o tempo.

**Fila com driver database**
- Bom, porque é o mais fácil: não precisa subir nada novo, só a tabela `jobs` (Marcos).
- Ruim, porque o polling e o lock na tabela `jobs` pesariam no Postgres, que já ficava apertado na VPS de tarde.
- Ruim, porque havia dúvida de em qual schema a tabela ficaria.

**Fila SQS**
- Ruim, porque não estavam na AWS e Rafael não abriria conta só para ter fila ("se um dia a gente for pra lá a gente revê").

**Redis com worker dedicado**
- Bom, porque é leve (Juliana).
- Bom, porque o enfileirar caiu para 3 s, sem duplicados.

## Decisão
Opção escolhida: "Redis com worker dedicado", porque os lembretes saíam duplicados por sobreposição e o envio síncrono via SMTP era lento; `withoutOverlapping` sozinho atrasaria os lembretes. O comando vira `lembretes:enfileirar`, com um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes` (separada da default), e uma trava por agendamento no cache contra despacho duplo (Juliana/Marcos). `withoutOverlapping` entra junto como paliativo.

## Consequências
### Positivas
- Bom, porque o enfileirar caiu para 3 s, sem duplicados (Slack #arquitetura 2020-02-17/18).
- Bom, porque os jobs no Redis puderam ser reprocessados no incidente de 2022 (postmortem de 2022-04-12).

### Negativas
- Ruim, porque há um container a mais (redis, worker) para operar.
- Ruim, porque o ajuste posterior de timeout/tries (83763e2, 2024) mostra que a configuração do worker precisa acompanhar o job.

## Evidências
- **Commits:** `e4cf1d5` — redis e worker no docker-compose (2020-02-12)
- **Commits:** `2fb26b9` — job de envio do lembrete (2020-02-13)
- **Commits:** `d79772d` — lembretes:enviar vira lembretes:enfileirar (2020-02-17)
- **Commits:** `6252025` — tabela de failed jobs (2020-02-19)
- **Commits:** `8142e75` — evita lembrete duplicado na fila (2020-02-27)
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`
- **Arquivos:** `app/Console/Commands/EnfileirarLembretes.php`
- **Arquivos:** `app/Console/Kernel.php`
- **Arquivos:** `config/queue.php`
- **Arquivos:** `docker-compose.yml`
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-12, Rafael Lima: "fechado: redis + worker dedicado. o comando vira `lembretes:enfileirar`, só seleciona o que tem que sair e despacha um job por lembrete"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-12, Rafael Lima: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-17, Juliana Prado: "o enfileirar tá rodando em 3 segundos agora"
