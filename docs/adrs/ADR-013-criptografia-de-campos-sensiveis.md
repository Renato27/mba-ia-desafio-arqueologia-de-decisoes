# ADR-013: Criptografia em nível de campo para CPF e notas clínicas, com `cpf_hash` para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, Paula Mendes (DPO, consultoria externa) (contexto/emails/2022-05-03-dpo-criptografia.md)
- **Relações:**
  - relates to [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) — Isolamento de dados por schema PostgreSQL por clínica

## Contexto e problema

A equipe avaliava unificar os dados das clínicas. Em 2022-05-03 a DPO, Paula Mendes, escreveu que isso "muda o nível de proteção que hoje vem 'de graça' pela separação". Em 2022-05-04 Rafael aceitou a orientação.

## Fatores de decisão

- CPF e notas clínicas (dado de saúde, sensível) devem ser gravados criptografados pela aplicação, campo a campo (DPO).
- A criptografia em repouso do banco gerenciado não protege contra acesso pela aplicação nem contra consulta mal escrita (DPO).
- A busca por CPF precisa continuar funcionando, com hash com chave separada do banco (DPO).
- A unificação só deve acontecer depois que isso estiver pronto (DPO).

## Opções consideradas

1. **Só criptografia em repouso do banco gerenciado** — insuficiente, segundo a DPO.
2. **Criptografar depois da unificação** — não recomendado pela DPO.
3. **Cast `encrypted` do Laravel em `cpf` e `notas_clinicas` + `cpf_hash` HMAC-SHA256 com chave própria** (escolhida) — condição da migração na ata de 2022-05-20.

### Prós e contras das opções

**Só criptografia em repouso**
- Ruim, porque não protege contra acesso pela aplicação nem contra consulta mal escrita (DPO).

**Criptografar depois da unificação**
- Ruim, porque a DPO não recomenda fazer as duas coisas ao mesmo tempo nem "criptografar depois".

**Cast `encrypted` + `cpf_hash`**
- Bom, porque quem lê a tabela vê texto cifrado.
- Bom, porque a busca por CPF continua via hash.
- Ruim, porque exige uma chave extra (`CPF_HASH_KEY`) guardada fora do banco.
- Ruim, porque os dados existentes precisam ser convertidos em todos os schemas antes da unificação.

## Decisão

Opção escolhida: "Cast `encrypted` do Laravel em `cpf` e `notas_clinicas` + `cpf_hash` HMAC-SHA256 com chave própria", porque a DPO orientou criptografia em nível de campo, com hash com chave para a busca, antes da unificação; Rafael respondeu: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

## Consequências

### Positivas
- Bom, porque quem lê a tabela vê texto cifrado.
- Bom, porque a busca por CPF funciona via hash.

### Negativas
- Ruim, porque há uma chave extra (`CPF_HASH_KEY`) para guardar fora do banco.
- Ruim, porque os dados existentes precisaram ser convertidos em todos os schemas antes da unificação.

## Evidências
- **Commits:** `1be1d22` — feat: criptografia de cpf e notas clínicas (2022-05-10)
- **Commits:** `98ff77d` — feat: busca de paciente por cpf com hash (2022-05-12)
- **Commits:** `1896d92` — chore: comando para criptografar dados existentes (2022-05-17)
- **Commits:** `0b019de` — test: criptografia de campos e busca por cpf (2022-05-24)
- **Arquivos:** `app/Models/Paciente.php`
- **Arquivos:** `app/Criptografia/HashCpf.php`
- **Arquivos:** `app/Console/Commands/CriptografarDadosPacientes.php`
- **Arquivos:** `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Arquivos:** `config/app.php` (`cpf_hash_key`)
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` — 2022-05-03, Paula Mendes: "A criptografia em repouso do banco gerenciado não basta."
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` — 2022-05-03, Paula Mendes: "Unificar só depois que isso estiver pronto."
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` — 2022-05-04, Rafael Lima: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação"
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md` — 2022-05-20, Marcos Teixeira (redação): "`cpf` e `notas_clinicas` com o cast `encrypted` do Laravel"
