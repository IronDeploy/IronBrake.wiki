# Agentes suportados

Um agente só é listado como **suportado** depois de verificado com o agente real: o hook dispara, o Iron Brake bloqueia um comando destrutivo, o `iron init` instala, o `iron doctor` prova que protege e a decisão vai para o log com o nome do agente.

| Agente | Instalar | Estado |
|---|---|---|
| Claude Code | `iron init` | suportado |
| Kiro CLI (engines v2 e v3, interativo; v2 também não interativo) | `iron init --agent=kiro` | suportado, verificado com o Kiro CLI 2.26.1 em 2026-10-01 |
| Antigravity CLI (`agy`), interativo e `-p` | `iron init --agent=antigravity` | suportado, verificado com a versão 1.2.14 em 2026-10-01 |
| Codex CLI, chat e `codex exec` | `iron init --agent=codex` | suportado, verificado com a versão 0.159.3 em 2026-10-01, **depois de você confiar no hook** |
| Kiro CLI v3 com `--no-interactive` | | **não suportado**: o Kiro não executa hooks nesse modo |
| Kiro IDE | | **não suportado**: o hook do IDE não recebe o comando |

## Instalar em mais de um agente

- `iron init` sem opções instala no Claude Code e, se achar outros agentes (a pasta `~/.kiro`, `~/.gemini/antigravity-cli`, `~/.codex` ou o programa no PATH), **pergunta um por um** quando está num terminal. Sem terminal, só mostra o comando.
- `iron init --agent=kiro,codex` instala nos listados (`claude`, `kiro`, `antigravity` ou `agy`, `codex`).
- `iron init --agent=all` instala em todos os detectados.
- `--harden` vale só para o Claude.

`iron status` mostra, por agente, se o hook está instalado nesta pasta, a versão verificada, a última decisão registrada e os avisos, sem executar o hook nem gravar no log.

## Particularidades

**Kiro.** O `iron init` grava o hook nos dois formatos: dentro do agente (`.kiro/agents/`, o v2 só lê assim) e em `.kiro/hooks/iron-brake.json` (v3). Se a pasta não tem `kiro_default.json`, ele cria um mínimo, que **substitui o agente padrão do Kiro nessa pasta**; agentes que já existem recebem o hook sem perder o resto. O Kiro não entende "perguntar": o Iron Brake mostra a própria janela (macOS) e, sem janela, bloqueia.

**Antigravity.** O `iron init` grava o conjunto `iron-brake` em `.agents/hooks.json` do projeto. O agente só roda o hook de uma pasta em que você confiou e **ignora em silêncio um `hooks.json` com JSON inválido**: o `iron doctor --agent=antigravity` confere isso. O Iron Brake nunca usa o "ask" do Antigravity: pergunta na própria janela e, sem janela, bloqueia.

**Codex.** O hook de projeto só roda depois de confiado (`/hooks`, por hash). O `iron doctor`, o `iron status` e o `iron watch --agent=codex` avisam quando não está confiado.

## Em desenvolvimento

Copilot CLI e Cursor estão no [quadro de issues](https://github.com/IronDeploy/IronBrake/issues). Nada entra na tabela antes de ser verificado com o agente real.

Detalhes e contratos de cada agente: [doc/agents.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/agents.md).
