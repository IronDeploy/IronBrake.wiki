# Doctor, Status e Watch

Três comandos respondem a perguntas diferentes.

| Comando | Pergunta | Executa o hook? |
|---|---|---|
| `iron doctor` | Está instalado e bloqueia de verdade? | sim, com um `git push --force` falso |
| `iron status` | O que está instalado em cada agente nesta pasta? | não |
| `iron watch` | O hook está **vendo** os comandos que o agente roda? | não, só observa |

## iron doctor

```
OK     1/9  settings.json contém o hook do Iron Brake
OK     2/9  o binário do hook existe e é executável
OK     3/9  o hook bloqueia um force push de teste
OK     4/9  o timeout do hook dá tempo ao Iron Brake
OK     5/9  os programas que o Iron Brake executa (terraform, tofu, terragrunt) são confiáveis
OK     6/9  o log de auditoria grava e a corrente está íntegra
OK     7/9  o hook está vendo os comandos que o agente executa (iron watch)
OK     8/9  etiqueta do agente na AWS (opcional)
OK     9/9  versão
```

| Teste | O que confere |
|---|---|
| 1, 2 | hook gravado e binário executável |
| 3 | roda o hook de verdade com um `git push --force` falso; se não sair **bloqueado**, falha |
| 4 | o `timeout` do `settings.json` não é curto demais (um hook que estoura o tempo deixa o comando passar) |
| 5 | `terraform`, `tofu` ou `terragrunt` do `PATH` não está dentro do projeto nem é alterável por qualquer usuário |
| 6 | o log grava, a última gravação não falhou e a corrente de hashes está íntegra |
| 7 | cruza as sessões do agente com o log: falha se algum comando rodou sem decisão |
| 8 | só informa se a etiqueta da AWS está gravada |

Para outro agente: `iron doctor --agent=kiro` (também `codex`, `antigravity`).

## iron status

Mostra, por agente, se o hook está instalado nesta pasta, com que versão ele foi verificado, a última decisão registrada e os avisos (hook não confiado no Codex, `hooks.json` inválido no Antigravity, programa que não existe...).

## iron watch

O hook decide antes do comando, mas não sabe se **deixou de rodar** (agente que o ignora, configuração errada, ou um modo em que ele não carrega, como o Kiro v3 com `--no-interactive` ou um hook do Codex ainda não confiado). O `iron watch` lê o transcript do agente e o log e avisa quando um comando rodou **sem nenhuma decisão**.

```bash
iron watch                       # acompanha esta pasta e avisa na hora (--notify para notificação)
iron watch --once                # confere a última hora e sai com código 1 se houver lacuna
iron watch --agent=codex --once  # também: antigravity, kiro (o padrão é claude)
```

Kiro, Antigravity e Codex guardam as sessões de todos os projetos numa pasta só: o `iron watch` confere apenas os comandos da pasta atual.

Se você instalou o hook com o agente aberto, reinicie a sessão. Detalhes e limites: [doc/watch.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/watch.md).
