# Credenciais da AWS

O hook só vê comandos de terminal. Para o que ele não enxerga (um script, um SDK, um agente que não entrega o comando ao hook), há um portão na credencial.

## iron aws-creds

É a ponta do `credential_process` do `~/.aws/config`:

- **humano** passa direto;
- **agente** em produção só recebe credenciais depois que você clica em "Executar";
- cada pedido de agente fica no log.

Também há uma regra do hook contra o agente extrair a credencial real (`aws configure export-credentials`).

## Etiqueta do agente no CloudTrail

O `iron init` define `AWS_SDK_UA_APP_ID` (por exemplo `iron-claude`) onde o agente tem um arquivo de configuração para isso. No Copilot e no Cursor não há onde gravá-la por projeto: o `init` só mostra o `export AWS_SDK_UA_APP_ID=iron-copilot` (ou `iron-cursor`) para fazer no terminal antes de abrir o agente, e o agente repassa o ambiente aos comandos. O CloudTrail passa a mostrar `app/iron-claude` nas chamadas do agente, o que permite separar o que foi o agente do que foi uma pessoa. O `iron doctor` (teste 8) informa se a etiqueta está gravada.

## iron aws-alerts

Imprime um modelo CloudFormation que avisa quando um agente chama uma API destrutiva:

```bash
iron aws-alerts > agent-alerts.yaml
aws cloudformation deploy --template-file agent-alerts.yaml --stack-name iron-brake-agent-alerts \
  --parameter-overrides AlertEmail=voce@empresa.com
```

## Lembrete

A melhor proteção continua sendo a credencial do agente **não conseguir** apagar o que ele não deve. Use um perfil só-leitura para o agente e deixe o Iron Brake como camada a mais.

Configuração, limites e o que foi verificado: [doc/aws.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/aws.md).
