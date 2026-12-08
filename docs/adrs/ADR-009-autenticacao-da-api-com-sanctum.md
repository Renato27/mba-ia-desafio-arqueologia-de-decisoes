# ADR-009: Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado (contexto/slack/arquitetura.md)
- **Relações:**
  - depends on [ADR-008](ADR-008-api-rest-versionada-na-url.md) — API REST versionada na URL (`/api/v1`) dentro do monólito

## Contexto e problema

O app do paciente precisava de uma API (ADR-008) e era preciso definir como autenticar o paciente nela. Beatriz propôs JWT com tymon/jwt-auth; o time discutiu a dificuldade de revogar tokens (paciente que perde o celular, clínica que bloqueia o paciente).

## Fatores de decisão

- Revogar o acesso quando o paciente perde o celular ou a clínica bloqueia o paciente (Juliana).
- Não reinventar sessão em cima de JWT (Rafael).
- Solução oficial do Laravel, com menos uma dependência de terceiro (Beatriz).

## Opções consideradas

1. **JWT com tymon/jwt-auth** — descartada.
2. **JWT com blacklist em cache ou token curto com refresh** — descartada.
3. **Laravel Sanctum, um token por dispositivo** (escolhida) — token opaco guardado no banco.

### Prós e contras das opções

**JWT com tymon/jwt-auth**
- Ruim, porque JWT stateless é difícil de revogar (Juliana).

**JWT com blacklist em cache ou token curto com refresh**
- Ruim, porque seria "reinventar sessão em cima de jwt" (Rafael).

**Laravel Sanctum**
- Bom, porque o token opaco fica no banco e revogar é apagar a linha (Rafael).
- Bom, porque é oficial do Laravel e há menos uma dependência de terceiro (Beatriz).

## Decisão

Opção escolhida: "Laravel Sanctum, um token por dispositivo", porque o token opaco guardado no banco torna a revogação simples (apagar a linha) e a dependência é oficial do Laravel.

## Consequências

### Positivas
- Bom, porque a revogação é simples: apagar a linha do token.
- Bom, porque a dependência é oficial do Laravel.

### Negativas
- Ruim, porque em 2021 a tabela `personal_access_tokens` ficava no schema da clínica e o app precisava mandar o slug da clínica no login e o header `X-Clinica` (contexto/slack/arquitetura.md, 2021-02-18; depois da ADR-014 o tenant passou a ser identificado pelo dono do token, commit `9356b12`).

## Needs Input

- **Needs Input:** os custos negativos da escolha além do acoplamento ao schema da clínica não foram discutidos nas fontes. Falta saber se a equipe avaliou outros custos.

## Evidências
- **Commits:** `4381c6b` — feat(api): instala sanctum (2021-03-02)
- **Commits:** `e75f608` — feat(api): login do paciente por token (2021-03-04)
- **Commits:** `7e10085` — feat: senha do app na ficha do paciente (2021-04-20)
- **Arquivos:** `config/sanctum.php`
- **Arquivos:** `app/Http/Controllers/Api/V1/AuthController.php`
- **Arquivos:** `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-17, Juliana Prado: "jwt stateless é chato de revogar. paciente perde o celular, clínica bloqueia o paciente, como derruba o token?"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-17, Rafael Lima: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-17, Rafael Lima: "fechado: REST, /api/v1, Sanctum com um token por dispositivo"
- **Rastros:** `contexto/slack/arquitetura.md` — 2021-02-18, Rafael Lima: "o app manda o slug da clínica no login e no header X-Clinica"
