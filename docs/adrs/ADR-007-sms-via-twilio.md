# ADR-007: SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relações:**
  - depends on [ADR-006](ADR-006-interface-canal-lembrete.md) — Interface `CanalLembrete` para desacoplar o canal de envio
  - amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) — WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS

## Contexto e problema
Seis clínicas disseram a Helena que o paciente não lê e-mail; a Odonto Vila Mariana mediu faltas de 22% em fevereiro (Slack #arquitetura 2020-03-10). As clínicas pediam SMS e, muitas, WhatsApp.

## Fatores de decisão
- Clínicas dizem que paciente não lê e-mail.
- Faltas de 22% em fevereiro na Odonto Vila Mariana.
- Twilio: "provedor externo, não vou inventar nada… API simples e tem número brasileiro" (Rafael).

## Opções consideradas
1. **Continuar só no e-mail, melhorando texto e horário** (proposta do Marcos) — descartada.
2. **WhatsApp** — adiado naquele momento.
3. **SMS** (escolhida) — via Twilio.

**Needs Input:** outros provedores de SMS além do Twilio. Só o Twilio aparece nas fontes; não há comparação nem custo registrado (Helena pergunta o custo e Marcos manda uma planilha que não está nas fontes).

### Prós e contras das opções
**Continuar só no e-mail**
- Ruim, porque "o paciente não abre o e-mail, não é questão de horário" (Helena).

**WhatsApp**
- Ruim, porque o WhatsApp oficial era "bem burocrático" naquele momento (Juliana).

**SMS**
- Bom, porque chega fora do e-mail.
- Bom, porque dá para fazer rápido (Juliana).
- Ruim, porque tem custo por mensagem ("uns centavos").
- Ruim, porque depende de provedor externo.

## Decisão
Opção escolhida: "SMS via Twilio", porque as clínicas dizem que o paciente não lê e-mail (faltas de 22% em fevereiro na Odonto Vila Mariana) e o Twilio tem API simples e número brasileiro.

## Consequências
### Positivas
- Bom, porque o lembrete chega por um canal fora do e-mail.

### Negativas
- Ruim, porque há custo por mensagem ("uns centavos").
- Ruim, porque há dependência de provedor externo: a instabilidade do Twilio em 2024-03-11 travou jobs e gerou lembretes repetidos (Slack #arquitetura 2024-03-12).

## Needs Input
- **Needs Input:** quais outros provedores de SMS foram considerados e qual o custo comparado; só o Twilio aparece nas fontes.

## Evidências
- **Commits:** `8aad430` — canal de sms (twilio) (2020-03-12)
- **Commits:** `ecca671` — config dos lembretes no env (2020-03-16) — o default do canal passa de `email` para `sms`
- **Commits:** `13eb367` — corrige telefone sem ddd no sms (2020-09-09)
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`
- **Arquivos:** `config/lembretes.php`
- **Arquivos:** `app/Lembretes/Telefone.php`
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-03-10, Helena Duarte: "a Odonto Vila Mariana mediu, faltas subiram pra 22% em fevereiro"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-03-10, Rafael Lima: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro"
- **Rastros:** `contexto/slack/arquitetura.md` — 2024-03-12, Thiago Fonseca: "ontem à tarde o provedor de SMS ficou instável (Twilio estourando timeout direto) e vi job de lembrete preso e alguns repetidos"
