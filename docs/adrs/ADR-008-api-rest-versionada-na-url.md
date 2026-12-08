# ADR-008: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira, Juliana Prado
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md) — Monólito Laravel com telas em Blade

## Contexto e problema
O app do paciente (ver horários livres, marcar, ver os agendamentos e cancelar) precisava de uma API. Até então tudo era Blade. Beatriz: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada".

## Fatores de decisão
- Não se pode quebrar o contrato com apps já instalados; mudança grande vira `/api/v2` e a v1 segue viva até o pessoal atualizar.
- Versão na URL é mais fácil de enxergar no log e de rotear; no app é só a base URL.
- A API mora no monólito, em `routes/api.php` (Rafael).

## Opções consideradas
1. **Versão na URL (`/api/v1`)** (escolhida) — REST com a versão na URL, dentro do monólito.
2. **Versão no header** — descartada por simplicidade.
3. **GraphQL** — previsto em `docs/ARQUITETURA.md`, mas não aparece na discussão de 2021.

### Prós e contras das opções
**Versão na URL**
- Bom, porque é mais fácil de enxergar no log e de rotear.
- Bom, porque no app é só a base URL.

**Versão no header**
- Bom, porque seria "mais correto" (Marcos).
- Ruim, porque foi descartada por simplicidade (Rafael: "vai de URL. simples").

**GraphQL**
- **Needs Input:** as fontes não registram prós ou contras; a opção não foi discutida em 2021.

## Decisão
Opção escolhida: "Versão na URL (`/api/v1`)", porque o app de loja não permite forçar atualização, o contrato não pode quebrar (mudança grande vira `/api/v2` e a v1 segue viva) e a versão na URL é mais fácil de ver no log e de rotear. A API mora no monólito, em `routes/api.php`.

## Consequências
### Positivas
- Bom, porque o app 3.0 (2023) segue em `/api/v1`, sem v2 (Slack #arquitetura 2023-08-01).
- Bom, porque o upgrade para Laravel 10 ocorreu sem mudança externa.

### Negativas
- Ruim, porque a API compartilha deploy com o painel: o incidente de 2022 derrubou os dois (postmortem de 2022-04-12).

## Needs Input
- **Needs Input:** por que o plano de API GraphQL de `docs/ARQUITETURA.md` foi abandonado; não há registro.

## Divergência entre fontes
- **`docs/ARQUITETURA.md`** (2019, "Próximos passos"): "App do paciente em React Native, consumindo uma API GraphQL."
- **`contexto/slack/arquitetura.md`** (2021-02-17): a discussão decide REST com `/api/v1` e não menciona GraphQL.
- **Adotada:** a do Slack, por ser a decisão efetivamente tomada e implementada; o documento de 2019 era "próximos passos".

## Evidências
- **Commits:** `4381c6b` — feat(api): instala sanctum (2021-03-02)
- **Commits:** `e75f608` — feat(api): login do paciente por token (2021-03-04)
- **Commits:** `c1f87bc` — feat(api): horários livres do profissional (2021-03-09)
- **Commits:** `5d1b376` — feat(api): agendamentos do paciente (2021-03-11)
- **Commits:** `b267361` — feat(api): cancelamento pelo app (2021-03-17)
- **Commits:** `4f09b9c` — test(api): endpoints da v1 (2021-03-23)
- **Arquivos:** `routes/api.php`
- **Arquivos:** `app/Http/Controllers/Api/V1/AgendamentoController.php`
- **Arquivos:** `app/Http/Controllers/Api/V1/HorarioController.php`
- **Arquivos:** `app/Http/Resources/AgendamentoResource.php`
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-17, Beatriz Nogueira: "proposta: REST com a versão na URL, `/api/v1/...`."
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-17, Rafael Lima: "tudo blade. a api mora no mesmo monolito, em routes/api.php"
- **Rastros:** `contexto/slack/arquitetura.md` — 2023-08-01, Beatriz Nogueira: "o app 3.0 continua usando /api/v1, não precisou de v2"
- **Rastros:** `docs/ARQUITETURA.md` — seção "Próximos passos": "App do paciente em React Native, consumindo uma API GraphQL."
