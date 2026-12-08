# HLD: Horalis

> **Estado retratado: HEAD da main.** Este documento descreve o sistema como está no código atual. O `docs/ARQUITETURA.md` (2019) está desatualizado e não deve ser usado como retrato atual. A topologia de produção vem dos rastros (`contexto/slack/arquitetura.md`, `docs/postmortems/2022-04-12-deploy-travado.md`), não do repositório; o repositório só descreve o ambiente de desenvolvimento (`docker-compose.yml`).

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas. Cada clínica (tenant) gerencia profissionais, serviços, disponibilidades, bloqueios de agenda, pacientes e agendamentos. Dois tipos de cliente usam o sistema:

- a recepção e os profissionais, por um painel web em Blade (`routes/web.php`);
- o paciente, por um aplicativo móvel (fora deste repositório) que consome a API REST `/api/v1` (`routes/api.php`).

Também faz parte do escopo o envio automático de lembretes de consulta por WhatsApp, com fallback para SMS, a guarda de anexos de consulta e a proteção de dados pessoais e de saúde (CPF e notas clínicas criptografados).

É um monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)): painel, API, fila e agendador compartilham a mesma base de código e o mesmo banco.

## 2. Arquitetura geral

Em desenvolvimento (`docker-compose.yml`) há sete contêineres: `nginx` (porta 8080), `app` (PHP-FPM), `worker`, `scheduler`, `postgres` 16, `redis` 7.2 e `s3` (S3 local, imagem `adobe/s3mock`, para os anexos). Em produção, segundo os rastros, a infraestrutura está na AWS: RDS (PostgreSQL), ElastiCache (Redis), S3, balanceador com duas instâncias da aplicação, um contêiner de worker e Sentry ([ADR-010](adrs/ADR-010-migracao-para-aws.md)).

```mermaid
flowchart LR
    Painel[Painel web Blade<br/>recepção e profissionais]
    App[App do paciente<br/>fora do repositório]

    subgraph Horalis
        Nginx[nginx]
        Web[app PHP-FPM<br/>Laravel 10]
        Worker[worker<br/>queue:work]
        Sched[scheduler<br/>schedule:work]
    end

    PG[(PostgreSQL)]
    Redis[(Redis<br/>fila, cache, sessão)]
    S3[(S3<br/>anexos)]
    WA[WhatsApp Cloud API<br/>Meta]
    Twilio[Twilio SMS]
    Sentry[Sentry]

    Painel --> Nginx
    App -->|/api/v1| Nginx
    Nginx --> Web
    Web --> PG
    Web --> Redis
    Web --> S3
    Web -.-> Sentry
    Sched -->|lembretes:enfileirar| Redis
    Sched --> PG
    Worker --> Redis
    Worker --> PG
    Worker --> WA
    Worker --> Twilio
    Worker -.-> Sentry
```

Decisões estruturais:

- **Monólito com Blade** para o painel ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)).
- **API REST versionada na URL**, dentro do mesmo monólito ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)).
- **Fila em Redis com worker dedicado** ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)).
- **Multi-tenancy por schema único com `tenant_id`** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Sessões no Redis** ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)).
- **Migração para a AWS** ([ADR-010](adrs/ADR-010-migracao-para-aws.md)).

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|---|---|---|
| Painel web | `app/Http/Controllers/*Controller.php`, `resources/views/` | Agenda, agendamentos, pacientes, profissionais, lista de espera, anexos, login. |
| API v1 | `app/Http/Controllers/Api/V1/` | `AuthController` (token), `HorarioController` (horários livres), `AgendamentoController` (listar, criar/reagendar, cancelar). |
| Agenda | `app/Agenda/Disponibilidade.php` | Serviço usado pelo painel e pela API: horários livres, conflito de horário, dia bloqueado (feriados em `config/feriados.php` e `bloqueios`). |
| Multi-tenancy | `app/Tenancy/` (`BelongsToTenant`, `TenantScope`, `TenantContext`), `app/Http/Middleware/IdentificarTenant.php` | Isola os dados por `tenant_id` (ver seção 5 e 8). Detalhe em [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md). |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Enfileiramento e envio de lembretes (seção 4.3). |
| Canais de lembrete | `CanalLembrete` (interface), `CanalComFallback`, `FabricaDeCanais`, `Canais/WhatsAppCloud.php`, `Canais/SmsTwilio.php`, `Canais/LogCanal.php` | Abstração por interface ([ADR-006](adrs/ADR-006-interface-canal-lembrete.md)); WhatsApp Cloud API com fallback para SMS ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)); SMS via Twilio ([ADR-007](adrs/ADR-007-sms-via-twilio.md)). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `AnexoController` | Upload para o disco `s3` e download por URL temporária ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` nos modelos | Proteção de CPF e notas clínicas ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). |
| Eventos | `AgendamentoStatusAlterado` com `RegistrarMudancaDeStatus` e `AvisarListaEspera` (`app/Providers/EventServiceProvider.php`) | Registrar em log a mudança de status; ao cancelar, marcar a lista de espera como avisada. |
| Comandos Artisan | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar` (migração única dos dados antigos). |
| Entrypoint | `docker/entrypoint.sh` | No contêiner `app`, aguarda o banco e roda `migrate --force` e `db:seed --force`. |
| Worker | `docker-compose.yml` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. |
| Scheduler | `app/Console/Kernel.php`, `docker-compose.yml` | `php artisan schedule:work`; roda `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping`. |

Serviços externos: WhatsApp Cloud API da Meta (`graph.facebook.com`), Twilio (`api.twilio.com`) e Sentry (`config/sentry.php`, `sentry/sentry-laravel`).

## 4. Fluxo de requisição

### 4.1 Painel

Rotas protegidas usam `auth` (guard `web`, sessão) e `tenant` (`IdentificarTenant`, alias em `app/Http/Kernel.php`). O middleware busca o `Tenant` do usuário autenticado (401 sem usuário, 403 sem tenant) e o grava no `TenantContext`; a partir daí o `TenantScope` filtra toda consulta Eloquent por `tenant_id`.

```mermaid
sequenceDiagram
    participant U as Usuário do painel
    participant N as nginx
    participant A as Laravel (web)
    participant R as Redis
    participant P as PostgreSQL
    U->>N: POST /login
    N->>A: PHP-FPM
    A->>P: valida User
    A->>R: grava sessão
    U->>N: GET /agenda
    N->>A: PHP-FPM
    A->>R: lê sessão (auth)
    A->>A: IdentificarTenant define TenantContext
    A->>P: consulta com WHERE tenant_id = :tenant
    A-->>U: HTML Blade
```

Ao criar um agendamento no painel (`AgendamentoController@store`), o código valida os ids contra o `tenant_id`, checa dia bloqueado e conflito de horário em `Disponibilidade` e grava o `Agendamento`. Mudar o status (`PATCH /agendamentos/{id}/status`) passa por `Agendamento::alterarStatus`, que dispara `AgendamentoStatusAlterado`.

### 4.2 API do app do paciente

```mermaid
sequenceDiagram
    participant C as App do paciente
    participant A as Laravel (api)
    participant P as PostgreSQL
    C->>A: POST /api/v1/auth/token (email, senha, clinica)
    A->>P: Tenant por slug, Paciente por email
    A-->>C: token Bearer (Sanctum)
    C->>A: GET /api/v1/horarios (Bearer)
    A->>A: auth:sanctum, IdentificarTenant (tenant do Paciente)
    A->>P: Disponibilidade::horariosLivres
    A-->>C: horários livres (HH:MM)
    C->>A: POST /api/v1/agendamentos
    A->>P: transação, lockForUpdate no profissional, conflita(), grava
    A-->>C: 201 ou 409 ou 422
```

Detalhes verificados em `routes/api.php` e nos controllers:

- Autenticação por token Sanctum ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)); o `Paciente` é o usuário autenticado.
- Rate limit `throttle:api` de 60 requisições por minuto, por usuário ou IP (`app/Http/Kernel.php`, `RouteServiceProvider`).
- O reagendamento não tem rota própria: é o campo opcional `reagendar_de` em `POST /api/v1/agendamentos`, que cria o novo agendamento e cancela o anterior na mesma transação.
- O cancelamento (`DELETE /agendamentos/{id}`) muda o status para `cancelado`; não apaga a linha.

### 4.3 Fluxo do lembrete

```mermaid
sequenceDiagram
    participant S as scheduler (a cada 10 min)
    participant R as Redis
    participant W as worker
    participant P as PostgreSQL
    participant M as WhatsApp (Meta)
    participant T as Twilio SMS
    S->>P: agendamentos ativos nas próximas 24h, por tenant, sem lembrete_enviado_em
    S->>R: Cache::add lembretes:enfileirado:{id} (1h), só quem ganha o lock enfileira
    S->>R: dispatch EnviarLembreteAgendamento (fila notificacoes)
    W->>R: consome o job
    W->>P: carrega agendamento, ignora se inativo ou já enviado
    W->>M: template (só se aceita_whatsapp e telefone)
    alt falhou ou não aceita
        W->>T: SMS (se houver telefone)
    end
    W->>P: grava lembrete_enviado_em
```

- `EnfileirarLembretes` percorre cada `Tenant`, calcula "agora" no fuso do tenant e usa `lembretes.antecedencia_horas` (24).
- O job tem `tries = 3`, `timeout = 30` e `backoff = [30, 120, 300]`; usa a fila `notificacoes`.
- `FabricaDeCanais` monta um `CanalComFallback` com os canais de `config/lembretes.php` (`['whatsapp', 'sms']`). Se todos falharem, lança `FalhaNoEnvioDoLembrete` e o job é repetido. Com `driver = log` (padrão em desenvolvimento), o canal real é envolvido por `LogCanal`, que só escreve no log.
- Escolhas: fila em Redis ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)); interface de canal ([ADR-006](adrs/ADR-006-interface-canal-lembrete.md)); SMS via Twilio ([ADR-007](adrs/ADR-007-sms-via-twilio.md)); WhatsApp com fallback para SMS ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)).

## 5. Modelo de dados

PostgreSQL, schema único. Todas as tabelas de negócio têm `tenant_id` (migration `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` para as tabelas antigas; `lista_espera` já nasce com ele). Os modelos correspondentes usam o trait `BelongsToTenant`, que registra o `TenantScope` e preenche `tenant_id` na criação quando há tenant no contexto ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    TENANTS ||--o{ USERS : tem
    TENANTS ||--o{ PROFISSIONAIS : tem
    TENANTS ||--o{ SERVICOS : tem
    TENANTS ||--o{ PACIENTES : tem
    TENANTS ||--o{ AGENDAMENTOS : tem
    TENANTS ||--o{ ANEXOS : tem
    TENANTS ||--o{ LISTA_ESPERA : tem
    TENANTS ||--o{ DISPONIBILIDADES : tem
    TENANTS ||--o{ BLOQUEIOS : tem
    PROFISSIONAIS ||--o{ DISPONIBILIDADES : atende_em
    PROFISSIONAIS ||--o{ BLOQUEIOS : "pode ter"
    PROFISSIONAIS ||--o{ AGENDAMENTOS : realiza
    SERVICOS ||--o{ AGENDAMENTOS : "e do tipo"
    PACIENTES ||--o{ AGENDAMENTOS : marca
    AGENDAMENTOS ||--o{ ANEXOS : possui
    PACIENTES ||--o{ LISTA_ESPERA : aguarda
    PACIENTES ||--o{ PERSONAL_ACCESS_TOKENS : "tokenable (morph)"

    TENANTS {
        bigint id PK
        string nome
        string slug UK
        string timezone
    }
    USERS {
        bigint id PK
        bigint tenant_id FK
        string email UK
        string papel
    }
    PACIENTES {
        bigint id PK
        bigint tenant_id FK
        string nome
        text cpf "criptografado"
        string cpf_hash "HMAC-SHA256"
        string email "unico por tenant"
        string senha
        bool aceita_whatsapp
    }
    PROFISSIONAIS {
        bigint id PK
        bigint tenant_id FK
        string nome
        bool ativo
    }
    SERVICOS {
        bigint id PK
        bigint tenant_id FK
        string nome
        int duracao_minutos
    }
    DISPONIBILIDADES {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK
        int dia_semana
        time hora_inicio
        time hora_fim
    }
    BLOQUEIOS {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK "nulo = clinica toda"
        date data
        date data_fim
    }
    AGENDAMENTOS {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK
        bigint servico_id FK
        datetime inicio
        datetime fim
        string status
        text notas_clinicas "criptografado"
        string convenio
        string link_teleconsulta
        timestamp lembrete_enviado_em
    }
    ANEXOS {
        bigint id PK
        bigint tenant_id FK
        bigint agendamento_id FK
        string caminho "chave no S3"
        string nome_original
    }
    LISTA_ESPERA {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK "opcional"
        date data_desejada
        timestamp avisado_em
    }
    PERSONAL_ACCESS_TOKENS {
        bigint id PK
        string tokenable_type
        bigint tokenable_id
        timestamp expires_at
    }
```

Notas:

- `failed_jobs` e `password_resets` existem por padrão do Laravel; `failed_jobs` guarda os jobs que esgotaram as tentativas.
- Status do agendamento: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado` (`Agendamento::STATUS`).
- `Tenant` não usa o trait (é a raiz). A coluna `tenants.schema` foi removida pela migration `2022_06_28_113000_remove_schema_from_tenants_table.php`.
- A criptografia dos campos sensíveis está em [ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md): `cpf` e `notas_clinicas` usam o cast `encrypted`; a busca por CPF usa `cpf_hash` (`HashCpf`, chave `CPF_HASH_KEY`).

## 6. Interfaces públicas

**API REST `/api/v1`** ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md), autenticação em [ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)):

| Método e rota | Auth | Descrição |
|---|---|---|
| `POST /api/v1/auth/token` | Nenhuma | Recebe `email`, `senha`, `clinica` (slug) e `dispositivo`; devolve token Bearer. |
| `GET /api/v1/horarios` | Sanctum + tenant | Horários livres por `profissional_id`, `servico_id` e `data`. |
| `GET /api/v1/agendamentos` | Sanctum + tenant | Agendamentos do paciente autenticado, paginados (20). |
| `POST /api/v1/agendamentos` | Sanctum + tenant | Cria agendamento; `reagendar_de` reagenda. |
| `DELETE /api/v1/agendamentos/{id}` | Sanctum + tenant | Cancela o agendamento. |

**Painel web** (`routes/web.php`): `/health` (público, devolve `{"status":"ok"}`), `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `/agendamentos`, `/agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`.

**Comandos Artisan**: `lembretes:enfileirar`, `relatorios:faltas {clinica} {--mes=}`, `pacientes:criptografar`.

**Integrações de saída**: WhatsApp Cloud API (`POST graph.facebook.com/{versao}/{phone_number_id}/messages`, mensagem de template) e Twilio (`POST api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`), ambas com `timeout(10)`.

## 7. Escalabilidade

- **Aplicação sem estado local**: sessão e cache no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)), anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). Isso permite várias instâncias atrás de um balanceador; em produção são duas, segundo os rastros ([ADR-010](adrs/ADR-010-migracao-para-aws.md)).
- **Trabalho assíncrono**: o envio de lembretes sai da requisição e do agendador e vai para a fila `notificacoes`, consumida pelo worker ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)). Mais workers podem ser adicionados; o `Cache::add` em `EnfileirarLembretes` evita enfileirar duas vezes o mesmo agendamento na janela de 1 hora.
- **Crescimento de clínicas**: com schema único, adicionar uma clínica é inserir uma linha em `tenants`; as migrations rodam uma vez, não por clínica ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Conflito de horário**: a criação via API serializa por profissional (`lockForUpdate` dentro de transação em `Api/V1/AgendamentoController@store`).
- **Pontos únicos**: um banco PostgreSQL e um Redis (ver seção 10). O scheduler roda em um único contêiner (`schedule:work`).

## 8. Segurança

- **Isolamento entre clínicas**: `IdentificarTenant` + `TenantScope` + `BelongsToTenant` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). O escopo vale para o Eloquent; não protege SQL cru nem `DB::table` (ver seção 10). Regras de validação do painel (`Rule::exists(...)->where('tenant_id', ...)`) e as buscas de `AvisarListaEspera` e `EnfileirarLembretes` filtram por `tenant_id` de forma explícita.
- **Autenticação**: painel por sessão (guard `web`, `SESSION_DRIVER` padrão `redis`, `config/session.php`), com CSRF no grupo `web`; API por token Sanctum, com senha do paciente em hash (`cast hashed`). `AuthController` define o tenant pelo slug informado antes de procurar o paciente, então o login só encontra pacientes daquela clínica ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)).
- **Dados sensíveis**: `cpf` e `notas_clinicas` criptografados em repouso pelo cast `encrypted` (usa `APP_KEY`); `cpf` e `cpf_hash` ficam em `$hidden` de `Paciente`; o hash do CPF é HMAC-SHA256 com chave própria `CPF_HASH_KEY` ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)).
- **Anexos**: bucket não público; o download redireciona para uma URL temporária de 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`); os caminhos incluem o `tenant_id`; o upload aceita `pdf, jpg, jpeg, png, txt` até 10 MB ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).
- **API**: limite de 60 requisições por minuto; validação de entrada nos controllers.
- **Segredos**: credenciais de Meta, Twilio, AWS e `CPF_HASH_KEY` vêm de variáveis de ambiente (`.env.example` traz valores só de desenvolvimento).

## 9. Observabilidade

- **Erros**: Sentry via `sentry/sentry-laravel`; `App\Exceptions\Handler` reporta exceções não tratadas com `Integration::captureUnhandledException`. O DSN vem de `SENTRY_LARAVEL_DSN` (vazio no `.env.example`) e a amostragem de traces de `SENTRY_TRACES_SAMPLE_RATE` (0 por padrão).
- **Logs**: `LOG_CHANNEL=stderr` no `.env.example`. Há logs de aplicação em `RegistrarMudancaDeStatus` (agendamento, tenant, de/para, usuário), `AvisarListaEspera`, `CanalComFallback` (aviso por canal que falhou) e `LogCanal`.
- **Saúde**: `GET /health` responde `{"status":"ok"}` sem consultar banco nem Redis; o contêiner `app` usa um arquivo (`/tmp/horalis-pronto`) como healthcheck do compose.
- **Jobs**: jobs que esgotam as tentativas vão para `failed_jobs`.
- Não há, no repositório, métricas, tracing ativo por padrão nem alertas configurados.

## 10. Riscos

Cada item foi conferido no código ou nos rastros.

1. **Consulta que foge do escopo global.** O `TenantScope` só atua no Eloquent e só quando há `TenantContext` ativo (`app/Tenancy/TenantScope.php`). Fora de requisição (comandos, jobs) o escopo não filtra: `EnfileirarLembretes`, `RelatorioFaltas` e `AvisarListaEspera` filtram `tenant_id` à mão. `CriptografarDadosPacientes` usa `DB::table` sem filtro de tenant (de propósito, migra todas as clínicas, mas é um padrão que ignora o escopo). `RelatorioFaltas` usa Eloquent com `join` e `DB::raw` apenas nas colunas do `select`. Uma nova consulta com SQL cru, `join` ou `withoutGlobalScope` sem filtro manual vaza dados entre clínicas.
2. **`tenant_id` nulo no banco.** A migration `2022_06_09_162000_...` criou a coluna como `nullable`; nada no schema impede linhas sem tenant. Não verifiquei se há dados assim.
3. **Redis como ponto único de fila, cache e sessão.** Em `.env.example` e `config/queue.php`/`config/session.php`, tudo aponta para o mesmo Redis. Se ele cair, caem login do painel, fila de lembretes e o lock de `EnfileirarLembretes` (`Cache::add`). A produção usa um único ElastiCache, segundo o postmortem.
4. **Dependência de Meta e Twilio.** Sem acesso aos dois, `CanalComFallback` lança `FalhaNoEnvioDoLembrete` e o job repete 3 vezes. Depois disso o lembrete fica em `failed_jobs`; `EnfileirarLembretes` ainda pode enfileirar de novo depois de 1 hora (expira o lock) enquanto o agendamento estiver na janela, pois `lembrete_enviado_em` continua nulo.
5. **Envio de lembrete sem controle de duplicidade total.** O job envia e só depois grava `lembrete_enviado_em` (`EnviarLembreteAgendamento::handle`). Se a gravação falhar após o envio, o paciente pode receber o lembrete de novo.
6. **Horários gravados em horário local, sem fuso.** `agendamentos.inicio` e `fim` são `dateTime` sem fuso, preenchidos a partir de texto digitado (`CarbonImmutable::createFromFormat`), enquanto `config/app.php` usa `America/Sao_Paulo` e `Tenant::agora()` usa o fuso do tenant. A comparação com "agora" depende de o fuso do tenant coincidir com o horário em que o dado foi gravado; clínicas em outro fuso e mudanças de horário de verão são um risco. `Disponibilidade` também compara strings de data e hora sem fuso.
7. **`FILESYSTEM_DISK=local` no `.env.example`, mas os anexos usam `s3` explicitamente** (`ArmazenamentoAnexos::DISCO = 's3'`). Código que use `Storage::` sem informar o disco gravaria em disco local, que não é compartilhado entre as instâncias. Hoje, nenhum outro código do `app/` usa `Storage` além de `ArmazenamentoAnexos`.
8. **Tokens da API não expiram.** `config/sanctum.php` tem `expiration => null`, e a coluna `expires_at` existe mas `createToken` é chamado sem data (`AuthController`). Um token vazado vale até ser revogado, e não há rota de logout ou revogação na API.
9. **Login sem limite próprio.** `POST /api/v1/auth/token` fica fora do grupo `auth:sanctum`, mas dentro do grupo `api`, com o limite de 60/min por IP; o `/login` do painel não tem `throttle` declarado em `routes/web.php`.
10. **Scheduler único.** O `scheduler` roda em um contêiner (`schedule:work`); se parar, nenhum lembrete é enfileirado. `withoutOverlapping` usa lock no cache (Redis) e só evita sobreposição.
11. **Migrations e seed no entrypoint do `app`** (`docker/entrypoint.sh`): cada contêiner `app` que sobe roda `migrate --force` e `db:seed --force`. É adequado ao compose de desenvolvimento; não verifiquei como a produção executa as migrations (o postmortem de 2022 descreve outra pipeline, da época do schema por clínica).
12. **Documentação desatualizada.** `docs/ARQUITETURA.md` (2019) ainda descreve schema por clínica, VPS e e-mail, o que já não existe. Quem a ler obtém um retrato errado; este HLD e as ADRs são a referência atual.
13. **Topologia de produção fora do repositório.** O que se sabe de RDS, ElastiCache, S3, balanceador e Sentry vem de conversas e de um postmortem, e pode ter mudado desde então.

### Histórico (removido, não faz parte do sistema atual)

Já não existem:

- schema PostgreSQL por clínica com `search_path` (`DefinirSchemaTenant`, `tenants:migrate`, `tenants:criar`), substituído por [ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md); a decisão antiga é a ADR-002, superada;
- hospedagem em VPS com `scripts/deploy.sh`, substituída por [ADR-010](adrs/ADR-010-migracao-para-aws.md); a decisão antiga é a ADR-003, superada;
- envio síncrono de lembretes por e-mail dentro do comando do cron, substituído pela fila de [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md) e pelos canais de [ADR-007](adrs/ADR-007-sms-via-twilio.md) e [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md); a decisão antiga é a ADR-004, superada;
- anexos em disco local e sessão em arquivo, trocados por S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)) e Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)).

## Decisões vigentes (ADRs)

- [ADR-001: Monólito Laravel com Blade](adrs/ADR-001-monolito-laravel-com-blade.md)
- [ADR-005: Fila Redis com worker dedicado](adrs/ADR-005-fila-redis-com-worker-dedicado.md)
- [ADR-006: Interface de canal de lembrete](adrs/ADR-006-interface-canal-lembrete.md)
- [ADR-007: SMS via Twilio](adrs/ADR-007-sms-via-twilio.md)
- [ADR-008: API REST versionada na URL](adrs/ADR-008-api-rest-versionada-na-url.md)
- [ADR-009: Autenticação da API com Sanctum](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)
- [ADR-010: Migração para a AWS](adrs/ADR-010-migracao-para-aws.md)
- [ADR-011: Anexos no S3 com URL temporária](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)
- [ADR-012: Sessões no Redis](adrs/ADR-012-sessoes-no-redis.md)
- [ADR-013: Criptografia de campos sensíveis](adrs/ADR-013-criptografia-de-campos-sensiveis.md)
- [ADR-014: Schema único com tenant_id](adrs/ADR-014-schema-unico-com-tenant-id.md)
- [ADR-015: WhatsApp Cloud API com fallback para SMS](adrs/ADR-015-whatsapp-cloud-api-com-fallback-sms.md)
