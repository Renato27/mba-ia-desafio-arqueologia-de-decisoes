# Decisões de arquitetura (ADRs) do Horalis

Este diretório reúne as 15 decisões de arquitetura do Horalis recuperadas do código, do histórico do git e das conversas, atas e e-mails em `contexto/`. Cada ADR segue o formato MADR, escrito em português, e usa os valores de status do curso em inglês (`Accepted`, `Superseded`). Nos metadados, **Status** diz se a decisão continua valendo, **Data** é a da decisão (ou a do registro, quando as fontes só registram depois) e **Relações** liga a ADR às que a substituem, a que ela substitui, de que depende ou que a alteram. **Needs Input** marca o que as fontes não respondem (motivo, alternativas, prós e contras): nada foi inventado para preencher esses pontos.

O passo intermediário que levou a estas ADRs está em [mapeamento-decisoes.md](mapeamento-decisoes.md). A visão geral do sistema está em [../HLD.md](../HLD.md) e os diagramas C4 em [../c4/](../c4/).

## Linha do tempo

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| 001 | [Monólito Laravel com telas em Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 | nenhuma (ADR-008 aponta para ela) |
| 002 | [Isolamento de dados por schema PostgreSQL por clínica](ADR-002-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 | superseded by ADR-014 |
| 003 | [Hospedagem numa VPS única](ADR-003-hospedagem-em-vps-unica.md) | Superseded | 2019-04-02 | superseded by ADR-010 |
| 004 | [Lembretes enviados de forma síncrona por comando agendado no cron](ADR-004-lembretes-sincronos-por-comando-agendado.md) | Superseded | 2019-06-04 | superseded by ADR-005 |
| 005 | [Fila Redis com worker dedicado para os lembretes](ADR-005-fila-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 | supersedes ADR-004 |
| 006 | [Interface `CanalLembrete` para desacoplar o canal de envio](ADR-006-interface-canal-lembrete.md) | Accepted | 2020-03-10 | depends on ADR-005; amended by ADR-015 |
| 007 | [SMS via Twilio como canal de lembrete](ADR-007-sms-via-twilio.md) | Accepted | 2020-03-10 | depends on ADR-006; amended by ADR-015 |
| 008 | [API REST versionada na URL (`/api/v1`) dentro do monólito](ADR-008-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 | relates to ADR-001 |
| 009 | [Autenticação da API com Laravel Sanctum (token opaco por dispositivo)](ADR-009-autenticacao-da-api-com-sanctum.md) | Accepted | 2021-02-17 | depends on ADR-008 |
| 010 | [Migração da infraestrutura da VPS para a AWS](ADR-010-migracao-para-aws.md) | Accepted | 2021-06-07 | supersedes ADR-003 |
| 011 | [Anexos no S3 com download por URL pré-assinada](ADR-011-anexos-no-s3-com-url-temporaria.md) | Accepted | 2021-08-10 | depends on ADR-010 |
| 012 | [Sessões do painel no Redis](ADR-012-sessoes-no-redis.md) | Accepted | 2021-08-10 | depends on ADR-010; relates to ADR-005 |
| 013 | [Criptografia em nível de campo para CPF e notas clínicas, com `cpf_hash` para busca](ADR-013-criptografia-de-campos-sensiveis.md) | Accepted | 2022-05-04 | relates to ADR-002 |
| 014 | [Schema único com `tenant_id` e escopo global na aplicação](ADR-014-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 | supersedes ADR-002; depends on ADR-013 |
| 015 | [WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS](ADR-015-whatsapp-cloud-api-com-fallback-sms.md) | Accepted | 2023-09-12 | amends ADR-006 e ADR-007 |

```mermaid
timeline
    title Decisões de arquitetura do Horalis
    2019
        : ADR-001 Monólito Laravel com Blade
        : ADR-002 Schema por clínica
        : ADR-003 Hospedagem em VPS única
        : ADR-004 Lembretes síncronos no cron
    2020
        : ADR-005 Fila Redis com worker dedicado
        : ADR-006 Interface CanalLembrete
        : ADR-007 SMS via Twilio
    2021
        : ADR-008 API REST versionada na URL
        : ADR-009 Autenticação da API com Sanctum
        : ADR-010 Migração para a AWS
        : ADR-011 Anexos no S3 com URL temporária
        : ADR-012 Sessões no Redis
    2022
        : ADR-013 Criptografia de campos sensíveis
        : ADR-014 Schema único com tenant_id
    2023
        : ADR-015 WhatsApp com fallback para SMS
```

## Relações entre as decisões

```mermaid
flowchart TD
    ADR001["ADR-001 Monólito Laravel com Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 Hospedagem em VPS única"]
    ADR004["ADR-004 Lembretes síncronos no cron"]
    ADR005["ADR-005 Fila Redis com worker dedicado"]
    ADR006["ADR-006 Interface CanalLembrete"]
    ADR007["ADR-007 SMS via Twilio"]
    ADR008["ADR-008 API REST versionada na URL"]
    ADR009["ADR-009 Autenticação da API com Sanctum"]
    ADR010["ADR-010 Migração para a AWS"]
    ADR011["ADR-011 Anexos no S3 com URL temporária"]
    ADR012["ADR-012 Sessões no Redis"]
    ADR013["ADR-013 Criptografia de campos sensíveis"]
    ADR014["ADR-014 Schema único com tenant_id"]
    ADR015["ADR-015 WhatsApp com fallback para SMS"]

    ADR014 -->|supersedes| ADR002
    ADR010 -->|supersedes| ADR003
    ADR005 -->|supersedes| ADR004
    ADR006 -->|depends on| ADR005
    ADR007 -->|depends on| ADR006
    ADR015 -->|amends| ADR006
    ADR015 -->|amends| ADR007
    ADR008 -->|relates to| ADR001
    ADR009 -->|depends on| ADR008
    ADR011 -->|depends on| ADR010
    ADR012 -->|depends on| ADR010
    ADR012 -->|relates to| ADR005
    ADR013 -->|relates to| ADR002
    ADR014 -->|depends on| ADR013

    classDef superseded fill:#eee,stroke:#999,color:#666
    class ADR002,ADR003,ADR004 superseded
```

Legenda: a seta parte da ADR que declara a relação e aponta para a ADR alvo. Nós cinza são ADRs `Superseded` (ADR-002, ADR-003 e ADR-004); os demais estão `Accepted`.

## Candidatos avaliados que não viraram ADR

Uma decisão só virou ADR se passou nos três Es. **Estrutural**: afeta a estrutura ou a arquitetura do sistema, e não só um detalhe de código, configuração ou processo. **Evidente**: houve de fato uma decisão visível nas fontes (discussão, alternativas, commit que a materializa). **Estável**: permaneceu no sistema, e não foi um experimento revertido. Os 10 candidatos abaixo falham em pelo menos um deles.

| Candidato | Evidência (hash ou rastro) | Qual dos 3 Es falha e por quê |
|-----------|----------------------------|-------------------------------|
| POC de busca com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564`, `c99efbb`; SL-GERAL 2023-05-09 a 2023-06-07 | **Estável**: experimento de duas semanas, revertido; nada ficou no sistema. |
| Ajuste de timeout/tries/backoff dos jobs | `83763e2`; SL-ARQ 2024-03-12 | **Estrutural**: parâmetro de configuração dentro da arquitetura de fila já decidida (ADR-005). |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; SL-GERAL 2023-01-10 | **Estrutural**: ferramenta de formatação, não afeta a arquitetura. |
| Upgrades de Laravel/PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; SL-ARQ 2023-07-05 | **Estrutural**: manutenção de versão da stack já decidida (ADR-001), "a api não mudou nada pra fora". |
| Remoção do `EmailCanal` | `5b4aca3` (2023-12-05) | **Evidente** como decisão: o e-mail já não era usado (default `sms` em `ecca671`, 2020; fora da `FabricaDeCanais` em `16d93d2`); o commit só apaga código morto, consequência das ADR-007 e ADR-015. |
| Correção do fuso nos lembretes | `81c9949`; SL-GERAL 2022-11-08 | **Estrutural**: correção de bug. |
| Microsserviço de agenda em 2020 | `docs/ARQUITETURA.md`, "Próximos passos" | **Evidente**: nunca foi implementado; nenhum commit. |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d` | **Estrutural**: refatoração interna de código. |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Evidente** como decisão: padrão nativo do Laravel adotado numa feature, sem discussão nem alternativas. |
| Regras de processo (sem deploy na sexta, congelamento de fim de ano, padrão de nome de branch) | SL-ARQ 2020-02-14, 2021-07-14, 2022-12-15; SL-GERAL 2024-12-13 | **Estrutural**: processo de time, não arquitetura. |

## Casos com Needs Input e divergências

**ADRs com Needs Input** (lacunas que as fontes não preenchem):

- [ADR-003](ADR-003-hospedagem-em-vps-unica.md): motivo da VPS, provedor e alternativas.
- [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md): alternativas avaliadas em 2019.
- [ADR-007](ADR-007-sms-via-twilio.md): outros provedores de SMS e custo.
- [ADR-008](ADR-008-api-rest-versionada-na-url.md): prós e contras do GraphQL e por que o plano de GraphQL de `docs/ARQUITETURA.md` foi abandonado.
- [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md): custos negativos da escolha além do acoplamento ao schema da clínica.
- [ADR-010](ADR-010-migracao-para-aws.md): motivo, alternativas e prós e contras da migração; a data é a do registro no canal.
- [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md): alternativas ao S3 (EFS/NFS, sticky session, proxy).
- [ADR-012](ADR-012-sessoes-no-redis.md): driver database, cookie e sticky session.

**ADRs com "Divergência entre fontes"**:

- [ADR-008](ADR-008-api-rest-versionada-na-url.md): `docs/ARQUITETURA.md` previa GraphQL; o Slack de 2021 decide REST. Prevaleceu o Slack.
- [ADR-014](ADR-014-schema-unico-com-tenant-id.md): a ata de 2022 diz que o motivo foi o deploy; o Slack de 2023 lembra economia no RDS. Prevaleceu a ata.
