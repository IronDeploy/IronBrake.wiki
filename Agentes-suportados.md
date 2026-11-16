# Agentes suportados

Um agente só é listado como **suportado** depois de verificado com o agente real: o hook dispara, o Iron Brake bloqueia um comando destrutivo, o `iron init` instala, o `iron doctor` prova que protege e a decisão vai para o log com o nome do agente.

| Agente | Instalar | Estado |
|---|---|---|
| Claude Code | `iron init` | suportado |
| Kiro CLI (engines v2 e v3, interativo; v2 também não interativo) | `iron init --agent=kiro` | suportado, verificado com o Kiro CLI 2.26.1 em 2026-10-01 |
| Antigravity CLI (`agy`), interativo e `-p` | `iron init --agent=antigravity` | suportado, verificado com a versão 1.2.14 em 2026-10-01 |
| Codex CLI, chat e `codex exec` | `iron init --agent=codex` | suportado, verificado com a versão 0.159.3 em 2026-10-01, **depois de você confiar no hook** |
| Copilot CLI, interativo e `-p` | `iron init --agent=copilot` | suportado, verificado com a versão 1.0.112 em 2026-11-15 (macOS), **depois de você confiar na pasta** |
| Cursor (app e `cursor-agent`) | `iron init --agent=cursor` | suportado, verificado com o Cursor 3.30.14 e o `cursor-agent` 2026.11.13 em 2026-11-16 (macOS) |
| Kiro CLI v3 com `--no-interactive` | | **não suportado**: o Kiro não executa hooks nesse modo |
| Kiro IDE | | **não suportado**: o hook do IDE não recebe o comando |
| Gemini CLI | | **não suportado, por decisão**: o agente do Google que o Iron Brake cobre é o Antigravity CLI |

## Instalar em mais de um agente

- `iron init` sem opções instala no Claude Code e, se achar outros agentes (a pasta `~/.kiro`, `~/.gemini/antigravity-cli`, `~/.codex`, `~/.copilot` ou `~/.cursor`, ou o programa no PATH), **pergunta um por um** quando está num terminal. Sem terminal, só mostra o comando.
- `iron init --agent=kiro,codex` instala nos listados (`claude`, `kiro`, `antigravity` ou `agy`, `codex`, `copilot`, `cursor`).
- `iron init --agent=all` instala em todos os detectados.
- `--harden` vale só para o Claude.

`iron status` mostra, por agente, se o hook está instalado nesta pasta, a versão verificada, a última decisão registrada e os avisos, sem executar o hook nem gravar no log.

## Particularidades

**Kiro.** O `iron init` grava o hook nos dois formatos: dentro do agente (`.kiro/agents/`, o v2 só lê assim) e em `.kiro/hooks/iron-brake.json` (v3). Se a pasta não tem `kiro_default.json`, ele cria um mínimo, que **substitui o agente padrão do Kiro nessa pasta**; agentes que já existem recebem o hook sem perder o resto. O Kiro não entende "perguntar": o Iron Brake mostra a própria janela e, sem janela, bloqueia.

**Antigravity.** O `iron init` grava o conjunto `iron-brake` em `.agents/hooks.json` do projeto. O agente só roda o hook de uma pasta em que você confiou e **ignora em silêncio um `hooks.json` com JSON inválido**: o `iron doctor --agent=antigravity` confere isso. O Iron Brake nunca usa o "ask" do Antigravity: pergunta na própria janela e, sem janela, bloqueia.

**Codex.** O hook de projeto só roda depois de confiado (`/hooks`, por hash). O `iron init`, o `iron doctor`, o `iron status` e o `iron watch --agent=codex` avisam quando não está confiado.

**Copilot.** O `iron init` grava `.github/hooks/iron-brake.json` com o prazo de 600 s: sem ele o padrão do Copilot é 30 s e, **estourado, o comando é liberado**. Rode o `init` na **raiz do repositório** (o Copilot só lê `.github/hooks` de lá; o `init` recusa uma subpasta). O Copilot só carrega os hooks do repositório numa **pasta confiada**, e o `copilot -p` não pergunta: ele pula os hooks com um aviso e o comando passa sem o Iron Brake. Depois do `init`, abra o `copilot` na pasta e escolha **"Yes, and remember this folder for future sessions"**; o `iron doctor --agent=copilot` confere. O Copilot também executa o hook de `.claude/settings.json`: o `iron` reconhece essa chamada e não analisa o mesmo comando duas vezes.

**Cursor.** O `iron init` grava `.cursor/hooks.json` com **`failClosed: true`** e o prazo de 600 s. Sem o `failClosed`, se o hook falhar ou estourar o prazo, o Cursor **executa o comando**; o `iron doctor --agent=cursor` e o `iron status` reprovam um arquivo sem ele. O `cursor-agent` não roda em pasta não confiada. O `ask` do hook é aprovado pelo `--force` do `cursor-agent`, então o Iron Brake nunca o usa: pergunta na própria janela. O Cursor também executa o hook de `.claude/settings.json`, e o `iron` não analisa o mesmo comando duas vezes. Um `git clean -fdx` ou `git stash -u` apaga um `.cursor/hooks.json` que não esteja no git: versione o arquivo. Não há `iron watch` para o Cursor.

## Gemini CLI

Não é suportado, por decisão do projeto: o agente do Google que o Iron Brake cobre é o Antigravity CLI. Se houver demanda, a [issue #23](https://github.com/IronDeploy/IronBrake/issues/23) pode ser reaberta.

## Os agentes se atualizam: retestar a cada versão

"Suportado" vale para a versão em que o agente foi verificado. A cada release, os agentes são retestados com o agente real (`scripts/verify-agent.sh`), e toda semana um workflow abre uma issue quando sai versão nova de algum deles. O que o reteste cobre e o que continua manual: [doc/release.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/release.md).

Detalhes e limites de cada agente: [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md) (seções 19 a 25).
