# Auditoria

Toda decisão do Iron Brake é registrada em `~/.iron/audit.log`.

## O que fica no log

- a decisão (libera, pergunta, bloqueia) e a **classe** do comando;
- o agente que enviou o comando;
- o horário.

O log **não guarda o comando**, só a classe, para não vazar segredos que apareçam na linha.

## Integridade

Cada linha carrega o hash da anterior (uma corrente). Para conferir se o log foi alterado:

```bash
iron audit verify
```

O `iron doctor` (teste 6) falha se o log não puder ser gravado, se a última gravação do hook falhou ou se a corrente estiver quebrada.

## Rotação

O log gira sozinho (5 MB por arquivo, 5 antigos guardados) sem quebrar a corrente. Para guardar mais, use `audit_log` no [policy.yaml](Politica-do-projeto). O valor só aumenta a retenção, nunca reduz.

## Limite

A proteção é contra erros, não contra quem tenta burlar com o mesmo usuário do sistema: dá para reescrever o log recalculando a corrente de hashes. Veja [Limites conhecidos](Limites-conhecidos).

Detalhes: [doc/known-issues.md, seção 11](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md).
