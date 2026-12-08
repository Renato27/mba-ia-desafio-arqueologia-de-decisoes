# ADR-006: Interface `CanalLembrete` para desacoplar o canal de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:**
  - depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md) — Fila Redis com worker dedicado para os lembretes
  - amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) — WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS

## Contexto e problema
Na mesma conversa em que se decidiu passar a enviar SMS pelo Twilio (ADR-007), Helena pediu: "e um dia vai ter WhatsApp, deixa preparado". Era preciso decidir como o job de lembrete chama o provedor de envio.

## Fatores de decisão
- Um dia vai ter WhatsApp (Helena).
- O job não deve chamar o Twilio direto (Rafael).

## Opções consideradas
1. **Job chamando o provedor direto** — rejeitada.
2. **Interface `CanalLembrete` com implementações** (escolhida) — `enviar($paciente, $mensagem)`; o e-mail vira só uma implementação e o SMS é outra.
3. **Canal escolhido pela clínica nas configurações** (pergunta da Juliana) — adiado: "por enquanto simples: um canal pra todo mundo, configurado no .env".

### Prós e contras das opções
**Job chamando o provedor direto**
- Ruim, porque Rafael decidiu que "o job não chama o Twilio direto". As fontes não registram outro motivo.

**Interface com implementações**
- Bom, porque quando vier WhatsApp "é só mais uma" implementação.

**Canal escolhido pela clínica**
- Adiado, porque por enquanto é um canal para todo mundo, configurado no `.env`.

## Decisão
Opção escolhida: "Interface `CanalLembrete` com implementações", porque um dia vai ter WhatsApp e o job não deve chamar o Twilio direto. Canal único configurado no `.env` "por enquanto".

## Consequências
### Positivas
- Bom, porque em 2023 o WhatsApp entrou como mais uma implementação: "quase não mexemos no job" (Marcos) e "a interface de 2020 se pagou" (Juliana) — Slack #geral 2023-09-12.

### Negativas
- Ruim, porque o canal é global, não por clínica.

## Evidências
- **Commits:** `850b301` — interface de canal pros lembretes (2020-03-10)
- **Commits:** `4c4d6a8` — testes dos canais de lembrete (2020-05-06)
- **Commits:** `8e6ba6a` — canal log pros lembretes em dev (2020-07-08)
- **Arquivos:** `app/Lembretes/CanalLembrete.php`
- **Arquivos:** `app/Lembretes/Canais/EmailCanal.php` (removido em 5b4aca3)
- **Arquivos:** `app/Lembretes/Canais/LogCanal.php`
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-03-10, Rafael Lima: "ok. então o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela"
- **Rastros:** `contexto/slack/arquitetura.md` — 2020-03-10, Rafael Lima: "por enquanto simples: um canal pra todo mundo, configurado no .env"
- **Rastros:** `contexto/slack/geral.md` — 2023-09-12, Juliana Prado: "a interface de 2020 se pagou"
