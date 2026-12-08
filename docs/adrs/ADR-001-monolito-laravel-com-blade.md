# ADR-001: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (ata do kickoff técnico)
- **Relações:** nenhuma

## Contexto e problema
O MVP do Horalis tinha prazo de três meses, com as clínicas parceiras usando em produção no começo de julho. Era preciso escolher a stack e a forma de construir o sistema (ata do kickoff de 2019-04-02 §2).

## Fatores de decisão
- O time (Rafael e Juliana) domina PHP e Laravel.
- O prazo de três meses não comporta stack nova nem dois projetos (API + front).
- As telas do MVP são formulários e listagens.

## Opções consideradas
1. **Monólito Laravel com telas em Blade** (escolhida) — monólito em PHP com Laravel, telas renderizadas no servidor, sem front-end separado.
2. **Back-end em Node com SPA em React** — back-end Node com front-end separado.

### Prós e contras das opções
**Monólito Laravel com Blade**
- Bom, porque o time domina PHP e Laravel.
- Bom, porque cabe no prazo de três meses sem dois projetos (API + front).

**Back-end Node com SPA em React**
- Ruim, porque ninguém do time tem experiência com essa combinação.
- Ruim, porque o prazo do MVP não comporta a curva de aprendizado.

## Decisão
Opção escolhida: "Monólito Laravel com telas em Blade", porque o time domina PHP/Laravel, o prazo de três meses não comporta stack nova nem dois projetos (API + front) e as telas são formulários e listagens. Rafael comentou que "pode fazer sentido rever no futuro se houver app ou front mais rico".

## Consequências
### Positivas
- Bom, porque a entrega ocorreu no prazo (MVP no ar em 2019-07-01).
- Bom, porque há um só deploy.

### Negativas
- Ruim, porque quando veio o app (2021) a API teve de nascer dentro do monólito (ver ADR-008).

## Evidências
- **Commits:** `c5c258b` — projeto inicial (laravel 5.8) (2019-04-01)
- **Commits:** `92b00f0` — remove frontend do skeleton, vamos de blade puro (2019-04-01)
- **Arquivos:** `routes/web.php`
- **Arquivos:** `resources/views/layouts/painel.blade.php`
- **Arquivos:** `composer.json`
- **Arquivos:** `docs/ARQUITETURA.md`
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` — 2019-04-02, Juliana Prado: "**Decidido:** um monólito em **PHP com Laravel**, com as telas renderizadas no servidor em **Blade**. Sem front-end separado."
- **Rastros:** `contexto/slack/arquitetura.md` — 2019-07-01, Rafael Lima: "MVP no ar pras três parceiras. obrigado pessoal, foi puxado"
