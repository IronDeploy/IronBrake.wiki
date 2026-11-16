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

Para outro agente: `iron doctor --agent=kiro` (também `antigravity`, `codex`, `copilot` e `cursor`). Cada agente troca alguns testes pelos que importam nele:

| Agente | Testes específicos |
|---|---|
| Codex | a pasta e o hook estão **confiados** (sem isso o hook não roda, e o `codex exec` não avisa) |
| Copilot | o prazo gravado (o padrão de 30 s libera o comando) e a pasta em `trustedFolders` (sem isso o `copilot -p` pula o hook) |
| Cursor | o prazo gravado e o **`failClosed: true`** (sem ele, falha ou prazo estourado libera o comando) |
| Antigravity | o JSON do `hooks.json` é válido (senão o agente o ignora em silêncio) |

## iron status

Mostra, por agente (Claude Code, Kiro, Antigravity, Codex, Copilot e Cursor), se o hook está instalado nesta pasta, com que versão ele foi verificado, a última decisão registrada e os avisos (hook não confiado no Codex, pasta não confiada no Copilot, Cursor sem `failClosed`, `hooks.json` inválido no Antigravity, programa que não existe...). Um aviso que começa com "NÃO PROTEGE" marca o agente como sem proteção nesta pasta.

## iron watch

O hook decide antes do comando, mas não sabe se **deixou de rodar** (agente que o ignora, configuração errada, ou um modo em que ele não carrega, como o `copilot -p` numa pasta não confiada, um hook do Codex ainda não confiado ou uma versão antiga do Kiro v3 com `--no-interactive`). O `iron watch` lê o transcript do agente e o log e avisa quando um comando rodou **sem nenhuma decisão**.

```bash
iron watch                       # acompanha esta pasta e avisa na hora (--notify para notificação)
iron watch --once                # confere a última hora e sai com código 1 se houver lacuna
iron watch --agent=codex --once  # também: antigravity, kiro, copilot (o padrão é claude)
```

Kiro, Antigravity, Codex e Copilot guardam as sessões de todos os projetos numa pasta só: o `iron watch` confere apenas os comandos da pasta atual. O Cursor ainda não tem `iron watch`: o transcript dele não traz hora por chamada, então não dá para cruzar com o log.

Se você instalou o hook com o agente aberto, reinicie a sessão. Detalhes e limites: [doc/watch.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/watch.md).
