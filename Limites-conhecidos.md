# Limites conhecidos

Leia antes de confiar. A lista completa, com cada caso verificado, está em [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md).

## Escopo

- Só enxerga comandos de terminal (a ferramenta Bash do Claude Code; no Kiro, a de shell). Arquivos editados, chamadas de MCP e APIs não passam por ele.
- **Não substitui permissões mínimas.** Se a credencial do agente pode apagar o banco de produção, o banco está em risco. O Iron Brake é uma camada a mais, não a principal.

## O que escapa da análise

Exigindo esforço deliberado, escapam:

- variável definida fora da linha ou saída de comando (`git push "$(echo --force)"`);
- aliases e funções do shell;
- comando montado em variável dentro de um script;
- comando rodado em outra máquina via `ssh`;
- o force vindo de uma configuração (`git -c remote.origin.push=+refs/heads/main push`).

## Falsos positivos conhecidos

| Comando | Solução |
|---|---|
| `terraform plan -out=x && terraform apply x` na mesma linha | separe em dois comandos |
| `cd pasta && terraform apply tfplan` | use `terraform -chdir=pasta apply tfplan` |

## Detecção de produção

É por palavra (`prod`, `production`, `prd`) e pelos padrões que você declarar. Veja [Política do projeto](Politica-do-projeto).

## Plataforma

| Plataforma | Estado |
|---|---|
| macOS | janela de confirmação com o motivo do bloqueio |
| Linux | a pergunta aparece pelo agente, sem o motivo antes da decisão |
| Windows | compila e passa nos testes automatizados, **não validado numa máquina real** |

## Não é defesa contra quem tenta burlar

A proteção é contra erros e loops de um agente bem-intencionado. Quem tenta contornar deliberadamente com o mesmo usuário do sistema consegue apagar o estado da sessão, reescrever o log recalculando a corrente de hashes ou editar o `.iron/policy.yaml`.

## Latência

Comandos comuns respondem em poucos milissegundos (p95 abaixo de 5 ms). A exceção é `terraform apply` com plano salvo: ler o plano para o cartão de risco leva cerca de 130 ms (p95). Medição em [doc/latency.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/latency.md).

## Ao achar uma falha

- Comando perigoso que passou, ou seguro que foi barrado: abra uma [issue](https://github.com/IronDeploy/IronBrake/issues) com o modelo adequado.
- Vulnerabilidade: **não abra issue pública**. Siga o `SECURITY.md` do repositório.
