# ADR-015: WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Beatriz Nogueira (contexto/slack/geral.md)
- **Relações:**
  - amends [ADR-006](ADR-006-interface-canal-lembrete.md) — Interface `CanalLembrete` para desacoplar o canal de envio
  - amends [ADR-007](ADR-007-sms-via-twilio.md) — SMS via Twilio como canal de lembrete

## Contexto e problema

As clínicas pediam WhatsApp desde 2020 (contexto/slack/arquitetura.md, 2020-03-10), e a ADR-007 adotou SMS como canal único. Um piloto em 40 clínicas (julho e agosto de 2023) baixou as faltas de 18% para 11%. Em 2023-09-12 Rafael anunciou: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback".

## Fatores de decisão

- Faltas de 18% para 11% no piloto.
- SMS é caro por mensagem e lido muito menos que WhatsApp.
- Pedido das clínicas desde 2020.

## Opções consideradas

1. **Ficar só no SMS** — descartada.
2. **WhatsApp via BSP** — descartada.
3. **WhatsApp pela Cloud API da Meta, direto** (escolhida) — template aprovado e uma chamada HTTP por lembrete.

### Prós e contras das opções

**Só SMS**
- Ruim, porque corresponde ao 18% de faltas do piloto.
- Ruim, porque é caro por mensagem e lido muito menos que WhatsApp.

**WhatsApp via BSP**
- Ruim, porque cobra por mensagem em cima do que a Meta já cobra (Juliana: olharam dois BSPs).
- Ruim, porque seria mais um intermediário guardando dado de paciente.

**Cloud API da Meta direta**
- Bom, porque é simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (Rafael).
- Bom, porque não há intermediário.

## Decisão

Opção escolhida: "WhatsApp pela Cloud API da Meta, direto, como canal principal, com fallback para SMS", porque o piloto baixou as faltas de 18% para 11%, o SMS é caro e lido muito menos, e a Cloud API direta evita intermediário e é simples.

Detalhes: o WhatsApp só vai para paciente com `aceita_whatsapp`; sem aceite, ou em falha, sai SMS (`CanalComFallback`); os canais em `config/lembretes.php` são `['whatsapp','sms']`. Isso altera a ADR-006 (de um canal no `.env` para cadeia de canais) e a ADR-007 (o SMS deixa de ser canal único e vira fallback).

## Consequências

### Positivas
- Bom, porque as faltas foram menores no piloto.
- Bom, porque não há intermediário.

### Negativas
- Ruim, porque há dependência da Meta (template aprovado, token).
- Ruim, porque passam a ser dois provedores externos.
- Ruim, porque o aceite no app só entra "na próxima versão" (Beatriz).

## Evidências
- **Commits:** `174d1ba` — feat: canal de whatsapp pela cloud api (2023-09-05)
- **Commits:** `e1dc55f` — feat: opt-in de whatsapp no cadastro do paciente (2023-09-06)
- **Commits:** `16d93d2` — feat: whatsapp como canal principal com fallback para sms (2023-09-12)
- **Commits:** `0e38e8f` — test: fallback dos canais de lembrete (2023-09-19)
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`
- **Arquivos:** `app/Lembretes/CanalComFallback.php`
- **Arquivos:** `app/Lembretes/FabricaDeCanais.php`
- **Arquivos:** `config/lembretes.php`
- **Arquivos:** `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- **Rastros:** `contexto/slack/geral.md` — 2023-09-12, Rafael Lima: "números do piloto (40 clínicas, julho e agosto): faltas caíram de 18% pra 11%"
- **Rastros:** `contexto/slack/geral.md` — 2023-09-12, Juliana Prado: "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente"
- **Rastros:** `contexto/slack/geral.md` — 2023-09-12, Rafael Lima: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete"
