# Iron Brake

O Iron Brake é um freio para agentes no terminal. Ele roda como hook do agente e analisa cada comando **antes** de ele executar: libera o que é seguro, pede confirmação para o que é arriscado e bloqueia o que destrói.

```bash
curl -fsSL https://github.com/IronDeploy/IronBrake/releases/latest/download/install.sh | sh
cd seu-projeto
iron init      # instala o hook
iron doctor    # confere se está protegendo
```

## Por onde começar

| Quero... | Página |
|---|---|
| Instalar e conferir a instalação | [Instalação](Instalacao) |
| Ver o que ele libera, pergunta e bloqueia | [O que ele bloqueia](O-que-ele-bloqueia) |
| Usar com Claude Code, Kiro, Antigravity, Codex, Copilot ou Cursor | [Agentes suportados](Agentes-suportados) |
| Declarar meus ambientes de produção | [Política do projeto](Politica-do-projeto) |
| Conferir se o hook está mesmo protegendo | [Doctor, Status e Watch](Doctor-Status-e-Watch) |
| Tirar credenciais do alcance do agente | [Iron Shield](Iron-Shield) |
| Proteger o que o hook não enxerga (AWS) | [Credenciais da AWS](Credenciais-da-AWS) |
| Entender o log de auditoria | [Auditoria](Auditoria) |
| Saber o que ele **não** faz | [Limites conhecidos](Limites-conhecidos) |
| Resolver um problema | [Perguntas frequentes](Perguntas-frequentes) |
| Contribuir | [Contribuindo](Contribuindo) |

## Princípios

1. **Local-first:** nenhuma chamada de rede e nenhuma dependência de servidor.
2. **Falha para o lado seguro:** na dúvida, pergunta; sem como perguntar, bloqueia.
3. **Honesto sobre os limites:** só chama de "suportado" o que foi verificado com o agente real.
4. **Camada a mais, não a principal:** não substitui permissões mínimas na credencial do agente.

## Links

- [Código e releases](https://github.com/IronDeploy/IronBrake)
- [Issues](https://github.com/IronDeploy/IronBrake/issues)
- [Documentação técnica (pasta doc/)](https://github.com/IronDeploy/IronBrake/tree/main/doc)
- Licença: Apache 2.0
