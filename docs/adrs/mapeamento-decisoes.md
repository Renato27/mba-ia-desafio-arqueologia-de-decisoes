# Mapeamento de decisões (artefato intermediário)

Planilha usada para gerar as ADRs. Cada linha foi conferida contra o `git log`, o código e os rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Os executores só formataram o que está aqui; nada de motivo novo.

Legenda das fontes: **ATA-2019** = `contexto/atas/2019-04-02-kickoff-tecnico.md`; **ATA-2022** = `contexto/atas/2022-05-20-reuniao-tenancy.md`; **EMAIL-DPO** = `contexto/emails/2022-05-03-dpo-criptografia.md`; **SL-ARQ** = `contexto/slack/arquitetura.md`; **SL-GERAL** = `contexto/slack/geral.md`; **ARQ** = `docs/ARQUITETURA.md`; **PM** = `docs/postmortems/2022-04-12-deploy-travado.md`.

## ADRs

### ADR-001 — Monólito Laravel com telas em Blade
- Data: 2019-04-02 (ATA-2019). Status: Accepted.
- Commits: c5c258b (2019-04-01, projeto inicial laravel 5.8), 92b00f0 (2019-04-01, "remove frontend do skeleton, vamos de blade puro").
- Arquivos: `routes/web.php`, `resources/views/layouts/painel.blade.php`, `composer.json`, `docs/ARQUITETURA.md`.
- Porquê (ATA-2019 §2): time domina PHP/Laravel; prazo de 3 meses não comporta stack nova nem dois projetos (API + front); telas são formulários e listagens.
- Opções: (a) monólito Laravel + Blade — escolhida; (b) back-end Node + SPA React — descartada: ninguém tem experiência e o prazo não comporta a curva. Rafael: "pode fazer sentido rever no futuro se houver app ou front mais rico".
- Consequências: + entrega no prazo (MVP no ar 2019-07-01, SL-ARQ); + um só deploy. − quando veio o app (2021) a API teve de nascer dentro do monólito (ADR-008).
- Relações: nenhuma de saída (ADR-008 relates to esta).

### ADR-002 — Isolamento de dados por schema PostgreSQL por clínica
- Data: 2019-04-02 (ATA-2019 §3). Status: Superseded. superseded by ADR-014.
- Commits: 3b304c1 (wip tenancy), 7a4da6a (schema por clínica + search_path no middleware), 797ec44 (comando tenants:migrate), 47031f4 (tenants:criar).
- Arquivos (removidos depois, existem no histórico): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`, `app/Tenancy/GerenciadorSchemas.php`; doc `docs/ARQUITETURA.md`.
- Porquê: LGPD, dados de saúde são sensíveis; orientação do advogado (Dr. Otávio) de isolar "da forma mais forte que for viável" para um erro de programação não expor pacientes de outra clínica. ARQ repete o mesmo motivo (fontes concordam).
- Opções: (a) schema por clínica — escolhida; (b) banco único com `clinica_id` filtrado nas consultas — descartada por risco de vazamento ("basta uma consulta sem o filtro").
- Consequências: + consulta esquecida não enxerga outra clínica. − precisa de comando para migrar todos os schemas e criar schema por clínica (Rafael já previa na ata); − o tempo de migração cresce com o número de clínicas: em 2022-04-12 o `tenants:migrate` levou 5h30 em 380 schemas (PM), o que motivou a ADR-014.

### ADR-003 — Hospedagem numa VPS única
- Data: 2019-04-02 (ATA-2019 §2 "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups"). Status: Superseded. superseded by ADR-010.
- Commits: 48fa4b5 (2019-06-25, script de deploy na vps), cad4e26 (2021-06-08, remove script de deploy da vps — fim da VPS).
- Arquivos: `scripts/deploy.sh` (removido), `docs/ARQUITETURA.md` (seção Infraestrutura: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, backup diário do provedor).
- Porquê: **Needs Input** — a ata só registra a escolha, sem motivo nem alternativas (nuvem gerenciada, PaaS). Não se sabe qual provedor.
- Consequências (das fontes): − disco em 85% e limpeza manual de dumps (SL-ARQ 2020-05-06); − Postgres "apertado na VPS de tarde" pesou contra fila em banco (SL-ARQ 2020-02-12); − SMTP da VPS lento (SL-ARQ 2020-02-11). + simples e barato para 3 clínicas: Needs Input (não está escrito).

### ADR-004 — Lembretes enviados de forma síncrona por comando agendado no cron
- Data: 2019-06-04 (commit 2187466). Status: Superseded. superseded by ADR-005.
- Commits: 2187466 (lembrete de consulta por email), 4115d91, 136dc02.
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (removido), `app/Mail/LembreteConsulta.php` (removido), `app/Console/Kernel.php`.
- Rastros: ATA-2019 §2 ("Lembretes: comando agendado no cron"; e-mail via SMTP do provedor "por enquanto"); SL-ARQ 2019-06-03 (Juliana: cron a cada 10 min, próximas 24h) e Rafael: "por enquanto síncrono mesmo, são 3 clínicas"; ARQ seção Lembretes.
- Opções: só aparece a escolhida; alternativa assíncrona (fila) é implícita no "por enquanto" mas não foi discutida → **Needs Input** sobre alternativas avaliadas em 2019.
- Consequências: + simples. − com o crescimento, em 2020-02 o comando levou 14 min, sobrepôs a execução seguinte (cron a cada 10 min) e mandou lembrete duplicado/triplicado (SL-ARQ 2020-02-11).

### ADR-005 — Fila Redis com worker dedicado para os lembretes
- Data: 2020-02-12 (SL-ARQ; commit e4cf1d5 no mesmo dia). Status: Accepted. supersedes ADR-004.
- Commits: e4cf1d5 (redis e worker no compose), 2fb26b9 (job), d79772d (enviar vira enfileirar), 6252025 (failed jobs), 8142e75 (evita duplicado na fila).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` (withoutOverlapping), `config/queue.php`, `docker-compose.yml` (serviço worker).
- Porquê (SL-ARQ 2020-02-11/12): lembretes duplicados por sobreposição; envio síncrono via SMTP lento. `withoutOverlapping` sozinho resolve a duplicação mas atrasa os lembretes (Juliana).
- Opções: (a) só `withoutOverlapping` — insuficiente, entra junto como paliativo; (b) fila driver database — descartada: polling e lock na tabela `jobs` pesariam no Postgres já apertado na VPS + dúvida de em qual schema ficaria a tabela; (c) SQS — descartada: não estavam na AWS, Rafael não abriria conta só para fila ("se um dia a gente for pra lá a gente revê"); (d) Redis + worker dedicado — escolhida.
- Detalhes da decisão: comando vira `lembretes:enfileirar`, um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes` (separada da default); trava por agendamento no cache contra despacho duplo (Juliana/Marcos).
- Consequências: + enfileirar caiu para 3 s, sem duplicados (SL-ARQ 2020-02-17/18). + jobs no Redis puderam ser reprocessados no incidente de 2022 (PM). − um container a mais (redis, worker) para operar; − ajuste posterior de timeout/tries (83763e2, 2024) mostra que a configuração do worker precisa acompanhar o job.

### ADR-006 — Interface `CanalLembrete` para desacoplar o canal de envio
- Data: 2020-03-10 (SL-ARQ; commit 850b301). Status: Accepted. depends on ADR-005. amended by ADR-015.
- Commits: 850b301 (interface de canal pros lembretes), 4c4d6a8 (testes dos canais), 8e6ba6a (canal log em dev).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (removido depois), `app/Lembretes/Canais/LogCanal.php`.
- Porquê (SL-ARQ 2020-03-10): Helena: "um dia vai ter WhatsApp, deixa preparado"; Rafael: job não chama o Twilio direto; interface `enviar($paciente, $mensagem)`; e-mail vira só uma implementação; quando vier WhatsApp "é só mais uma". Canal único configurado no `.env` "por enquanto".
- Opções: (a) job chamando o provedor direto — rejeitada; (b) interface com implementações — escolhida; (c) canal escolhido pela clínica nas configurações (pergunta da Juliana) — adiado: "por enquanto simples: um canal pra todo mundo, configurado no .env".
- Consequências: + em 2023 o WhatsApp entrou como mais uma implementação, "quase não mexemos no job" (Marcos), "a interface de 2020 se pagou" (Juliana) — SL-GERAL 2023-09-12. − canal global, não por clínica.

### ADR-007 — SMS via Twilio como canal de lembrete
- Data: 2020-03-10 (SL-ARQ). Status: Accepted. depends on ADR-006. amended by ADR-015.
- Commits: 8aad430 (canal de sms twilio), ecca671 (config no env; default do canal passa de `email` para `sms`), 13eb367 (telefone sem DDD).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Porquê (SL-ARQ 2020-03-10): clínicas dizem que paciente não lê e-mail; faltas 22% em fevereiro na Odonto Vila Mariana. Twilio: "provedor externo, não vou inventar nada… API simples e tem número brasileiro".
- Opções: (a) continuar só no e-mail melhorando texto/horário (Marcos) — descartada: "o paciente não abre o e-mail, não é questão de horário"; (b) WhatsApp — "burocrático" naquele momento; (c) SMS — escolhida. Outros provedores de SMS além do Twilio: **Needs Input** (só o Twilio aparece; não há comparação nem custo registrado — Helena pergunta custo e Marcos manda planilha que não está nas fontes).
- Consequências: + chegada fora do e-mail; − custo por mensagem ("uns centavos"); − dependência de provedor externo: instabilidade do Twilio em 2024-03-11 travou jobs e gerou repetidos (SL-ARQ 2024-03-12).

### ADR-008 — API REST versionada na URL (`/api/v1`) dentro do monólito
- Data: 2021-02-17 (SL-ARQ). Status: Accepted. relates to ADR-001.
- Commits: 4381c6b, e75f608, c1f87bc, 5d1b376, b267361, 4f09b9c.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Porquê (SL-ARQ 2021-02-17, Beatriz): app de loja não dá para forçar atualização; não pode quebrar contrato; mudança grande vira `/api/v2` e v1 segue viva. Versão na URL é mais fácil de ver no log e rotear; no app é só a base URL. API mora no monólito em `routes/api.php` (Rafael).
- Opções: (a) versão na URL — escolhida; (b) versão no header (Marcos: "mais correto") — descartada por simplicidade; (c) GraphQL — planejado em `docs/ARQUITETURA.md` ("App do paciente em React Native, consumindo uma API GraphQL"), mas não aparece na discussão de 2021. **Divergência/Needs Input**: o doc de 2019 previa GraphQL e a discussão de 2021 nem menciona; não há registro de por que o plano foi abandonado. Adotar SL-ARQ (é a decisão efetivamente tomada e implementada; o doc de 2019 era "próximos passos").
- Consequências: + app 3.0 (2023) segue em `/api/v1`, sem v2 (SL-ARQ 2023-08-01); + upgrade Laravel 10 sem mudança externa. − a API compartilha deploy com o painel (incidente de 2022 derrubou os dois — PM).

### ADR-009 — Autenticação da API com Laravel Sanctum (token opaco por dispositivo)
- Data: 2021-02-17 (SL-ARQ). Status: Accepted. depends on ADR-008.
- Commits: 4381c6b (instala sanctum), e75f608 (login do paciente por token), 7e10085 (senha do app na ficha).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Porquê (SL-ARQ 2021-02-17): JWT stateless é difícil de revogar (paciente perde o celular, clínica bloqueia paciente — Juliana); blacklist/refresh seria "reinventar sessão em cima de jwt" (Rafael); Sanctum: token opaco no banco, revogar é apagar a linha; oficial do Laravel, menos uma dependência de terceiro (Beatriz).
- Opções: (a) JWT com tymon/jwt-auth — descartada; (b) JWT + blacklist em cache ou token curto com refresh — descartada; (c) Sanctum — escolhida, um token por dispositivo.
- Consequências: + revogação simples (apagar a linha do token); + dependência oficial do Laravel. Custos negativos além disso: **Needs Input** (não discutidos nas fontes). Nota: em 2021 `personal_access_tokens` ficava no schema da clínica e o app mandava `X-Clinica` (SL-ARQ 2021-02-18); depois da ADR-014 o tenant passou a ser identificado pelo dono do token (9356b12, 2022-07-12).

### ADR-010 — Migração da infraestrutura da VPS para a AWS
- Data: 2021-06-07 (SL-ARQ: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"). Status: Accepted. supersedes ADR-003.
- Commits: 69b2887 (2021-05-11, config para rodar atrás do load balancer), cad4e26 (2021-06-08, remove script de deploy da vps), d93c79b (2021-06-15, scheduler em contêiner próprio), 3f8c39d (2021-06-22, rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `routes/web.php` (rota `/health`).
- Porquê: **Needs Input** — o canal só registra a migração depois de concluída; não há discussão, motivo, alternativas (outro provedor, VPS maior) nem data de decisão. Indícios (não são motivo registrado): em 2020-02-12 Rafael disse "se um dia a gente for pra lá a gente revê" sobre SQS; problemas de disco e carga na VPS (SL-ARQ 2020). Não afirmar como causa.
- Consequências (das fontes): + RDS, ElastiCache, balanceador com duas instâncias (PM contexto de infra; SL-ARQ 2021-08-10); + criptografia em repouso do banco gerenciado (EMAIL-DPO). − rodar em mais de uma instância expôs estado local (anexos e sessão em disco) → ADR-011 e ADR-012; − limite de conexões do RDS é preocupação (ATA-2022).

### ADR-011 — Anexos no S3 com download por URL pré-assinada
- Data: 2021-08-10 (SL-ARQ; commit 72295a3). Status: Accepted. depends on ADR-010.
- Commits: 72295a3 (disco s3 e s3 local no compose), 1eec607 (anexos no s3 com url temporária), 220dd2e (comando para migrar anexos locais), 6ac7756, e1f518b, d7a7363 (remove comando já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido).
- Porquê (SL-ARQ 2021-08-10): com a 2ª instância atrás do balanceador, "o anexo sumiu" — upload numa instância, download na outra (disco local `storage/app/anexos`). Rafael: anexos vão pro S3, download por `temporaryUrl` expirando em poucos minutos, arquivo nunca público. Thiago: bucket com bloqueio de acesso público e criptografia, role só com put/get.
- Opções: (a) disco local (estado anterior, ARQ) — inviável com 2 instâncias; (b) S3 com URL pré-assinada — escolhida. Outras alternativas (EFS/NFS, sticky session, download via proxy da aplicação): **Needs Input** — não discutidas nas fontes.
- Consequências: + aplicação sem estado de arquivo, 2 instâncias de volta (SL-ARQ 2021-08-18); + ~41 mil arquivos migrados. − link expira (10 min no código: `VALIDADE_MINUTOS = 10`); − em dev precisa de um S3 local (hoje `adobe/s3mock` no compose).

### ADR-012 — Sessões do painel no Redis
- Data: 2021-08-10 (SL-ARQ: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"). Status: Accepted. depends on ADR-010. relates to ADR-005.
- Commits: 4e96d46 (2021-08-17, sessões no redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example` (`SESSION_DRIVER=redis`).
- Porquê: usuários deslogados "do nada" ao trocar de instância, sessão em arquivo `storage/framework/sessions` (Thiago/Juliana, SL-ARQ 2021-08-10). Redis já existia (fila, ADR-005) → "é só SESSION_DRIVER=redis, usa a conexão que já existe".
- Opções: (a) arquivo (anterior) — inviável com 2 instâncias; (b) Redis — escolhida. Driver database, cookie ou sticky session: **Needs Input** (não discutidos).
- Consequências: + sessão sobrevive à troca de instância; − Redis passa a ser ponto único também para sessão (além de fila e cache).

### ADR-013 — Criptografia em nível de campo para CPF e notas clínicas, com `cpf_hash` para busca
- Data: 2022-05-04 (EMAIL-DPO: resposta do Rafael aceitando "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca"). Status: Accepted. relates to ADR-002.
- Commits: 1be1d22 (2022-05-10), 98ff77d (2022-05-12), 1896d92 (2022-05-17, comando para dados existentes), 0b019de (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `config/app.php` (`cpf_hash_key`).
- Porquê (EMAIL-DPO 2022-05-03, Paula Mendes, DPO): unificar as clínicas tira a proteção "de graça" da separação; CPF e notas clínicas devem ser gravados criptografados pela aplicação; criptografia em repouso do RDS não basta (não protege de acesso pela aplicação nem de consulta mal escrita); busca por CPF precisa continuar → hash com chave separada do banco; unificar só depois disso pronto.
- Opções: (a) só criptografia em repouso do banco gerenciado — insuficiente (DPO); (b) criptografar depois da unificação — não recomendado (DPO); (c) cast `encrypted` do Laravel em `cpf` e `notas_clinicas` + `cpf_hash` HMAC-SHA256 com chave própria — escolhida (ATA-2022 "Condição para a migração").
- Consequências: + quem lê a tabela vê texto cifrado; + busca por CPF via hash. − chave extra (`CPF_HASH_KEY`) para guardar fora do banco; − conversão dos dados existentes em todos os schemas antes da unificação.

### ADR-014 — Schema único com `tenant_id` e escopo global na aplicação
- Data: 2022-05-20 (ATA-2022). Status: Accepted. supersedes ADR-002. depends on ADR-013.
- Commits: 396964c (escopo global de tenant), e75b0d0 (middleware IdentificarTenant), 08fab1a (tabelas no public com tenant_id), f60eb60 (comando copiar dados), f61f605 (teste isolamento), 827b1b7 (2022-06-28, remove schema por clínica), 9356b12 (tenant pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (removido), `docs/postmortems/2022-04-12-deploy-travado.md`.
- Porquê (ATA-2022, PM): migração por schema cresce com o número de clínicas (5h30 em 380 schemas; previsão >600 até fim de 2023) e deploy com estado misto. Escolhida porque a migration roda uma vez e não há estado misto.
- Opções (ATA-2022): (a) manter schemas + migrations em paralelo (50 min com 8 processos) — descartada: só reduz tempo, mantém estado misto, limita pela carga do banco; (b) um banco por clínica — descartada: piora migração e conexões (limite do RDS); (c) schema único com RLS do Postgres — descartada: conflito com pool de conexões (variável de sessão vazando entre requisições/jobs) e ninguém domina RLS; (d) schema único + `tenant_id` + escopo global (`BelongsToTenant`) — escolhida.
- Riscos/consequências (ATA-2022): − consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode vazar → testes de isolamento e revisão obrigatória; − fim da separação física → condição: ADR-013 antes; + `tenants:migrate` deixa de existir; + menos conexões e metadados, provável RDS menor (efeito colateral, "não foi motivo da escolha"). Janela de migração concluída 2022-06-25/27 (SL-ARQ 2022-06-27). Bug de fuso nos lembretes introduzido na reescrita (SL-GERAL 2022-11-08, 81c9949).
- **Divergência**: SL-GERAL 2023-10-17 — Helena: "a unificação do banco foi pra economizar no RDS"; Thiago: "sim, a conta caiu bastante". ATA-2022: "Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy." **Adotada a ATA-2022**: registro contemporâneo e escrito na própria reunião de decisão, com todos os decisores; descarta explicitamente o motivo de custo; as mensagens de 2023 são lembrança de mais de um ano depois, de quem não estava na reunião (Helena) e confirmam o efeito (custo caiu), não o motivo. PM também aponta o deploy.

### ADR-015 — WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS
- Data: 2023-09-12 (SL-GERAL anúncio; commit 16d93d2). Status: Accepted. amends ADR-006. amends ADR-007.
- Commits: 174d1ba (canal whatsapp pela cloud api), e1dc55f (opt-in), 16d93d2 (principal com fallback), 0e38e8f (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Porquê (SL-GERAL 2023-09-12): piloto em 40 clínicas (jul–ago) baixou faltas de 18% para 11%; SMS é caro por mensagem e lido muito menos; pedido das clínicas desde 2020 (SL-ARQ 2020-03-10).
- Opções: (a) ficar só no SMS — descartada (é o 18% do piloto, caro); (b) WhatsApp via BSP — descartada: cobram por mensagem em cima da Meta e seria mais um intermediário guardando dado de paciente (Juliana); (c) Cloud API da Meta direta — escolhida: template aprovado + uma chamada HTTP por lembrete (Rafael).
- Detalhes: só para paciente com `aceita_whatsapp`; sem aceite ou em falha, SMS (`CanalComFallback`); canais em `config/lembretes.php` = `['whatsapp','sms']`. Muda o ADR-006 (de um canal no `.env` para cadeia de canais) e o ADR-007 (SMS deixa de ser canal único e vira fallback).
- Consequências: + faltas menores no piloto; + sem intermediário; − dependência da Meta (template aprovado, token); − dois provedores externos; − aceite no app só "na próxima versão" (Beatriz).

## Relações (fonte única para o Mermaid)
- ADR-002 superseded by ADR-014 / ADR-014 supersedes ADR-002
- ADR-003 superseded by ADR-010 / ADR-010 supersedes ADR-003
- ADR-004 superseded by ADR-005 / ADR-005 supersedes ADR-004
- ADR-006 depends on ADR-005
- ADR-007 depends on ADR-006
- ADR-006 amended by ADR-015 / ADR-015 amends ADR-006
- ADR-007 amended by ADR-015 / ADR-015 amends ADR-007
- ADR-008 relates to ADR-001
- ADR-009 depends on ADR-008
- ADR-011 depends on ADR-010
- ADR-012 depends on ADR-010
- ADR-012 relates to ADR-005
- ADR-013 relates to ADR-002
- ADR-014 depends on ADR-013

## Candidatos avaliados que não viraram ADR (3 Es: estrutural, evidente, estável)
1. POC de busca com Laravel Scout + Meilisearch — a08461f, 0494bd3, 8629f57, revertidos em a9de541, 307e564, c99efbb; SL-GERAL 2023-05-09 a 2023-06-07. Falha em **estável**: experimento de duas semanas, revertido; nada ficou no sistema.
2. Ajuste de timeout/tries/backoff dos jobs — 83763e2; SL-ARQ 2024-03-12. Falha em **estrutural**: parâmetro de configuração dentro da arquitetura de fila já decidida (ADR-005).
3. Troca do php-cs-fixer pelo Pint — d179407, 97ab0bf; SL-GERAL 2023-01-10. Falha em **estrutural**: ferramenta de formatação, não afeta a arquitetura.
4. Upgrades de Laravel/PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) — 5f57d55, 2069974, 9cae2ef, 40d1dc9; SL-ARQ 2023-07-05. Falha em **estrutural**: manutenção de versão da stack já decidida (ADR-001), "a api não mudou nada pra fora".
5. Remoção do `EmailCanal` — 5b4aca3 (2023-12-05). Falha em **evidente** como decisão: o e-mail já não era usado (default `sms` em ecca671, 2020; fora da `FabricaDeCanais` em 16d93d2); o commit só apaga código morto, consequência das ADR-007/015.
6. Correção do fuso nos lembretes — 81c9949; SL-GERAL 2022-11-08. Falha em **estrutural**: correção de bug.
7. Microsserviço de agenda em 2020 — `docs/ARQUITETURA.md` "Próximos passos". Falha em **evidente**: nunca foi implementado; nenhum commit.
8. Extração do serviço de disponibilidade — e3b2252, 8cd4f7d. Falha em **estrutural**: refatoração interna de código.
9. Evento `AgendamentoStatusAlterado` com listeners — 8aad4ed, 9c5c3ab, 3f24942. Falha em **evidente** como decisão: padrão nativo do Laravel adotado numa feature, sem discussão nem alternativas.
10. Regras de processo (sem deploy na sexta, congelamento de fim de ano, padrão de nome de branch) — SL-ARQ 2020-02-14, 2021-07-14, 2022-12-15; SL-GERAL 2024-12-13. Falha em **estrutural**: processo de time, não arquitetura.
