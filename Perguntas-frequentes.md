# Perguntas frequentes

## O `iron doctor` diz que o hook não está vendo os comandos (teste 7)
Se você instalou o hook com o agente aberto, **reinicie a sessão**. Se continuar, confira se o modo do agente carrega hooks (o Kiro v3 com `--no-interactive` não carrega) e, no Codex, se o hook foi confiado em `/hooks`.

## O Codex instalou, mas nada é bloqueado
O hook de projeto só roda depois de confiado, por hash. Abra o Codex na pasta, confie no hook em `/hooks` e rode `iron doctor --agent=codex`. Se o arquivo mudar, é preciso confiar de novo.

## O Antigravity ignora o hook
Ele só roda hooks de uma pasta em que você confiou e ignora em silêncio um `hooks.json` com JSON inválido. O `iron doctor --agent=antigravity` confere o JSON.

## O `iron init` no Kiro mudou o meu agente padrão
Se a pasta não tinha `kiro_default.json`, o Iron Brake cria um mínimo, que substitui o agente padrão do Kiro nessa pasta (sem o prompt longo dele). Agentes que já existiam recebem o hook sem perder o resto.

## Meu comando foi bloqueado por engano
Veja a mensagem: ela diz o motivo. Casos conhecidos estão em [Limites conhecidos](Limites-conhecidos). Se for um falso positivo novo, abra uma issue com o comando (sem segredos) e o ambiente.

## O ambiente de produção não é reconhecido
A detecção é por palavra. Declare os nomes reais em `production_patterns` ou ligue `assume_production`. Veja [Política do projeto](Politica-do-projeto).

## O `terraform apply` foi recusado dizendo que o programa não é confiável
O `terraform` do `PATH` está dentro do projeto ou é alterável por qualquer usuário. Fixe o caminho em `~/.iron/config.yaml`.

## O `terraform apply` pede `terraform init`
Para ler o plano, o Iron Brake roda `terraform show -json`, que precisa de `init` na pasta. Sem isso o plano não é lido e o resultado é bloqueio.

## Posso usar sem o macOS?
Sim. A janela com o motivo só existe no macOS. No Linux e no Windows a pergunta aparece pelo agente e, onde o agente não sabe perguntar (Kiro, Antigravity, Codex), o Iron Brake bloqueia.

## Ele envia algum dado para fora?
Não. Não faz chamadas de rede e não depende de servidor. O log fica em `~/.iron/audit.log`, sem o comando.

## Como desinstalo?
Remova o hook do arquivo de configuração do agente (por exemplo `.claude/settings.json`) e apague `~/.local/bin/iron` e `~/.iron/`.

## Ele me protege contra um agente que tenta burlar?
Não. Veja [Limites conhecidos](Limites-conhecidos).
