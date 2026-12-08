# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado (contexto/slack/arquitetura.md)
- **Relações:**
  - depends on [ADR-010](ADR-010-migracao-para-aws.md) — Migração da infraestrutura da VPS para a AWS

## Contexto e problema

Com a segunda instância da aplicação atrás do balanceador, a Clínica Movimento relatou que "o anexo sumiu": o exame subido de manhã dava 404 ao abrir, de forma intermitente. Os anexos ficavam no disco local do servidor (disco `anexos` de `config/filesystems.php`); o upload caía numa instância e o download na outra.

## Fatores de decisão

- Anexo gravado em disco local de uma instância não é visto pela outra.
- O arquivo nunca pode ficar público (Rafael).
- Bucket com bloqueio de acesso público e criptografia, e role da aplicação só com put/get (Thiago).

## Opções consideradas

1. **Disco local do servidor (disco `anexos`)** — estado anterior, inviável com duas instâncias.
2. **S3 com download por URL pré-assinada (`temporaryUrl`)** (escolhida).

**Needs Input:** outras alternativas (EFS/NFS, sticky session, download via proxy da aplicação) não foram discutidas nas fontes.

### Prós e contras das opções

**Disco local**
- Ruim, porque com duas instâncias o upload e o download caem em servidores diferentes e o anexo "some".

**S3 com URL pré-assinada**
- Bom, porque a aplicação fica sem estado de arquivo e as duas instâncias voltam ao balanceador.
- Bom, porque o arquivo nunca fica público e o link expira em poucos minutos.
- Ruim, porque o link expira (10 minutos no código: `VALIDADE_MINUTOS = 10`).
- Ruim, porque em dev precisa de um S3 local (hoje o serviço `s3` do `docker-compose.yml`, um s3mock da Adobe).

## Decisão

Opção escolhida: "S3 com download por URL pré-assinada", porque, segundo Rafael, os anexos vão para o S3, o download é por `temporaryUrl` expirando em poucos minutos e o arquivo nunca fica público.

## Consequências

### Positivas
- Bom, porque a aplicação ficou sem estado de arquivo e as duas instâncias voltaram ao balanceador (2021-08-18).
- Bom, porque cerca de 41 mil arquivos foram migrados.

### Negativas
- Ruim, porque o link de download expira (10 minutos no código).
- Ruim, porque em dev é preciso um S3 local (hoje o serviço `s3` do `docker-compose.yml`, um s3mock da Adobe).

## Needs Input

- **Needs Input:** alternativas como EFS/NFS, sticky session e download via proxy da aplicação não foram discutidas nas fontes. Falta saber se foram avaliadas.

## Evidências
- **Commits:** `72295a3` — feat: disco s3 e serviço s3 local no compose (2021-08-10)
- **Commits:** `1eec607` — feat: anexos no s3 com url temporária (2021-08-11)
- **Commits:** `220dd2e` — chore: comando para migrar anexos locais para o s3 (2021-08-12)
- **Commits:** `6ac7756` — fix: content-type dos anexos (2021-08-24)
- **Commits:** `e1f518b` — test: anexos com storage fake (2021-09-14)
- **Commits:** `d7a7363` — chore: remove comandos de migração já executados (2022-08-09)
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`
- **Arquivos:** `config/filesystems.php`
- **Arquivos:** `app/Http/Controllers/AnexoController.php`
- **Arquivos:** `app/Console/Commands/MigrarAnexosParaS3.php` (removido em d7a7363)
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Juliana Prado: "[...] disco local do servidor. upload caiu numa instância e o download na outra"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Rafael Lima: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-10, Thiago Fonseca: "eu crio o bucket com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-08-18, Thiago Fonseca: "anexos copiados (uns 41 mil arquivos), sessão no redis, duas instâncias de volta no balanceador"
