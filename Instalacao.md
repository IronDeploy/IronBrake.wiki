# Instalação

## macOS e Linux

```bash
curl -fsSL https://github.com/IronDeploy/IronBrake/releases/latest/download/install.sh | sh
```

O script descobre o sistema, baixa o binário, **confere o SHA-256** e instala em `~/.local/bin/iron`, sem `sudo`.

| Situação | O que fazer |
|---|---|
| A pasta não está no PATH | O instalador adiciona ao perfil do shell (`~/.zshrc`, `~/.bash_profile`, `~/.bashrc` ou `fish_add_path`). Abra um novo terminal. |
| Não quero que mexa no perfil | `IRON_NO_MODIFY_PATH=1` |
| Quero ler antes de rodar | Baixe o `install.sh` na [página de releases](https://github.com/IronDeploy/IronBrake/releases), leia e rode `sh install.sh`. |

## Windows

Baixe `iron_windows_amd64.exe` (ou `arm64`) na página de releases. O `install.sh` não roda no Windows. O Windows compila e passa nos testes automatizados, mas ainda não foi validado numa máquina real.

## Com Go

```bash
go install github.com/IronDeploy/IronBrake/cmd/iron@latest
```

## Conferir a origem do binário

O SHA-256 vem da mesma release do binário: pega download corrompido, não uma release adulterada. Para conferir que o binário saiu do fluxo de release do repositório (atestado assinado pelo GitHub), com o [gh](https://cli.github.com) instalado e logado:

```bash
curl -fsSL https://github.com/IronDeploy/IronBrake/releases/latest/download/install.sh | IRON_VERIFY_ATTESTATION=1 sh
# ou, num binário já baixado:
gh attestation verify iron_linux_amd64 --repo IronDeploy/IronBrake \
  --signer-workflow IronDeploy/IronBrake/.github/workflows/release.yml
```

Nesse modo o instalador não instala nada se o atestado não bater. Detalhes em [doc/release.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/release.md).

## Instalar o hook no projeto

```bash
cd seu-projeto
iron init                    # Claude Code (e pergunta pelos outros agentes que achar)
iron init --agent=kiro,codex # agentes específicos
iron init --agent=all        # todos os detectados
iron init --harden           # também bloqueia a leitura de credenciais (Claude)
iron doctor                  # confere
```

Depois, veja [Agentes suportados](Agentes-suportados) e [Doctor, Status e Watch](Doctor-Status-e-Watch).

## Compilar do código

```bash
make test     # testes
make build    # bin/iron para esta máquina
make dist     # dist/: 6 binários (Linux, macOS, Windows x amd64, arm64) + SHA256SUMS
```
