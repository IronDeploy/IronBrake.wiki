# Iron Shield

O freio barra a ação. O **Iron Shield** ataca a causa: a credencial ao alcance do agente.

```bash
iron scan            # raio-X das credenciais que o agente alcançaria (só leitura)
iron init --harden   # instala o hook E bloqueia a leitura desses lugares
```

## iron scan

O `iron scan` **nunca lê nem imprime o valor de um segredo**. Só mostra tipo, local e gravidade. Ele avalia:

- variáveis de ambiente
- arquivos `.env`
- perfis do `~/.aws`
- chaves em `~/.ssh`
- `~/.kube/config`
- state e token do Terraform
- `.npmrc`
- credencial do Docker
- token do `gh`
- token embutido na URL de remote do git

Exemplo de saída:

```
🔴 CRÍTICO
   • AWS · ~/.aws/credentials [perfil default] — perfil AWS com chave de longa duração
🟠 ALTO
   • .env · ~/projeto/.env — segredo em texto puro no arquivo (ex.: GITHUB_TOKEN)
```

## iron init --harden

Grava regras `deny` de leitura (`Read(~/.aws/**)`, `Read(**/.env)`, ...) no `.claude/settings.json`, tirando as credenciais do caminho do agente. Vale só para o Claude Code.

Tabela completa: [doc/iron-shield.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/iron-shield.md).
