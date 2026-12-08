# ADR-004: Lembretes enviados de forma síncrona por comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Juliana Prado, Rafael Lima (Slack #arquitetura 2019-06-03; ata do kickoff técnico)
- **Relações:**
  - superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md) — Fila Redis com worker dedicado para os lembretes

## Contexto e problema
O MVP incluía "lembrete do atendimento para o paciente por e-mail". A ata do kickoff registra "Lembretes: comando agendado no cron" e o envio de e-mail pelo SMTP do provedor da VPS "por enquanto". Juliana implementou o comando `lembretes:enviar` no cron a cada 10 min, pegando quem tem atendimento nas próximas 24h; Rafael: "por enquanto síncrono mesmo, são 3 clínicas".

## Fatores de decisão
- "são 3 clínicas" (Rafael, Slack #arquitetura 2019-06-03).
- **Needs Input:** não há outros fatores registrados.

## Opções consideradas
1. **Envio síncrono por comando agendado no cron** (escolhida) — comando `lembretes:enviar` a cada 10 min.

**Needs Input:** só aparece a opção escolhida; uma alternativa assíncrona (fila) é implícita no "por enquanto", mas não foi discutida. Faltam as alternativas avaliadas em 2019.

### Prós e contras das opções
**Envio síncrono por comando agendado**
- Bom, porque é simples.
- Ruim, porque com o crescimento, em 2020-02, o comando levou 14 min, sobrepôs a execução seguinte (cron a cada 10 min) e mandou lembrete duplicado ou triplicado (Slack #arquitetura 2020-02-11).

## Decisão
Opção escolhida: "Envio síncrono por comando agendado no cron", porque "por enquanto síncrono mesmo, são 3 clínicas" (Rafael).

## Consequências
### Positivas
- Bom, porque é simples.

### Negativas
- Ruim, porque em 2020-02 o comando levou 14 min, a execução seguinte começou antes de a anterior acabar e o paciente recebeu o lembrete duas ou três vezes.

## Needs Input
- **Needs Input:** quais alternativas foram avaliadas em 2019 para o envio dos lembretes.

## Evidências
- **Commits:** `2187466` — lembrete de consulta por email (2019-06-04)
- **Commits:** `4115d91` — nao mandar lembrete pra agendamento cancelado (2019-07-05)
- **Commits:** `136dc02` — testes do comando de lembrete (2019-09-18)
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php` (removido em d79772d)
- **Arquivos:** `app/Mail/LembreteConsulta.php` (removido em 850b301)
- **Arquivos:** `app/Console/Kernel.php`
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` — 2019-04-02, Juliana Prado: "Lembretes: comando agendado no cron (detalhes com a Juliana)."
- **Rastros:** `contexto/slack/arquitetura.md` — 2019-06-03, Rafael Lima: "boa. por enquanto síncrono mesmo, são 3 clínicas"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-02-11, Marcos Teixeira: "o `lembretes:enviar` ontem às 18h levou 14 min pra rodar"
