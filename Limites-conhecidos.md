# Limites conhecidos

Leia antes de confiar. A lista completa, com cada caso verificado, está em [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md).

## Escopo

- Só enxerga comandos de terminal (a ferramenta Bash do Claude Code; no Kiro, a de shell; no Copilot, `bash` e `powershell`; no Cursor, o shell). Arquivos editados, chamadas de MCP e APIs não passam por ele.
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
| Linux | a mesma janela, com o `zenity` (`/usr/bin/zenity`) e uma sessão gráfica (X11 ou Wayland); verificada com cliques de uma pessoa no GNOME e no KDE e com o Claude Code real. Sem tela (SSH, nuvem) ou sem o `zenity`, a pergunta aparece pelo agente, sem o motivo antes da decisão. NixOS (sem `/usr/bin/zenity`) não foi verificado |
| Windows | a mesma janela (PowerShell); validado numa máquina real (Windows 11 ARM64) com o Claude Code, nas ferramentas `Bash` e `PowerShell` |

Os outros agentes (Kiro, Antigravity, Codex, Copilot e Cursor) foram verificados no macOS; Linux e Windows com eles não foram.

## Limites de cada agente

| Agente | O que importa saber |
|---|---|
| Codex | o hook só roda depois de confiado (por hash), e o `codex exec` não avisa quando não está |
| Copilot | o `copilot -p` pula os hooks em pasta não confiada, sem perguntar; só lê `.github/hooks` da raiz do repositório; o padrão de 30 s libera o comando |
| Cursor | sem `failClosed: true` o comando executa quando o hook falha; um `.cursor/hooks.json` fora do git some com `git clean -fdx`; sem `iron watch` |
| Kiro | o IDE só roda o hook depois de você confiar na pasta (sem confiar, nem executa comandos); versões antigas do v3 com `--no-interactive` não executavam o hook; o `iron watch` não lê as sessões do IDE |

Cada limite, com o que foi provado: [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md) (seções 19 a 25).

## Não é defesa contra quem tenta burlar

A proteção é contra erros e loops de um agente bem-intencionado. Quem tenta contornar deliberadamente com o mesmo usuário do sistema consegue apagar o estado da sessão, reescrever o log recalculando a corrente de hashes ou editar o `.iron/policy.yaml`.

## Latência

Comandos comuns respondem em poucos milissegundos (p95 abaixo de 5 ms). A exceção é `terraform apply` com plano salvo: ler o plano para o cartão de risco leva cerca de 130 ms (p95). Medição em [doc/latency.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/latency.md).

## Ao achar uma falha

- Comando perigoso que passou, ou seguro que foi barrado: abra uma [issue](https://github.com/IronDeploy/IronBrake/issues) com o modelo adequado.
- Vulnerabilidade: **não abra issue pública**. Siga o `SECURITY.md` do repositório.
