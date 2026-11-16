# Perguntas frequentes

## O `iron doctor` diz que o hook não está vendo os comandos (teste 7)
Se você instalou o hook com o agente aberto, **reinicie a sessão**. Se continuar, confira se o modo do agente carrega hooks (uma versão antiga do Kiro v3 com `--no-interactive` não carregava; atualize o Kiro), no Kiro IDE se a pasta foi confiada, no Codex se o hook foi confiado em `/hooks` e no Copilot se a pasta está confiada. Nos outros agentes o número do teste muda: rode `iron doctor --agent=NOME` e leia o item que falhou.

## O Codex instalou, mas nada é bloqueado
O hook de projeto só roda depois de confiado, por hash. Abra o Codex na pasta, confie no hook em `/hooks` e rode `iron doctor --agent=codex`. Se o arquivo mudar, é preciso confiar de novo.

## O Copilot instalou, mas o `copilot -p` deixou um comando passar
O Copilot só carrega os hooks do repositório numa pasta confiada, e o `copilot -p` não pergunta: ele pula os hooks com um aviso e o comando passa. Abra o `copilot` na pasta e escolha **"Yes, and remember this folder for future sessions"**; o `iron doctor --agent=copilot` confere. O Copilot também só lê `.github/hooks` da **raiz** do repositório: rode o `iron init --agent=copilot` lá.

## O `iron doctor --agent=cursor` reclama do `failClosed`
Sem `"failClosed": true` no `.cursor/hooks.json`, o Cursor executa o comando quando o hook falha ou estoura o prazo. Rode `iron init --agent=cursor` de novo: ele corrige o arquivo sem apagar o resto. Versione o `.cursor/hooks.json`: um `git clean -fdx` ou `git stash -u` apaga um arquivo que não está no git.

## Apareceram duas janelas de confirmação para o mesmo comando
Copilot e Cursor executam também o hook de `.claude/settings.json`. O `iron` atual reconhece essa chamada e não analisa o comando duas vezes; se você ainda vê duas janelas, o `iron` instalado é antigo: atualize o binário.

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
Sim. A janela com o motivo existe no macOS, no Windows (PowerShell) e no Linux (com o `zenity` e uma sessão gráfica). Sem tela ou sem o `zenity`, a pergunta aparece pelo agente e, onde o agente não sabe perguntar (Kiro, Antigravity, Codex, Copilot, Cursor), o Iron Brake bloqueia.

## Vocês suportam o Gemini CLI?
Não, por decisão do projeto: o agente do Google que o Iron Brake cobre é o Antigravity CLI. Veja [Agentes suportados](Agentes-suportados).

## Ele envia algum dado para fora?
Não. Não faz chamadas de rede e não depende de servidor. O log fica em `~/.iron/audit.log`, sem o comando.

## Como desinstalo?
Remova o hook do arquivo de configuração do agente (por exemplo `.claude/settings.json`) e apague `~/.local/bin/iron` e `~/.iron/`.

## Ele me protege contra um agente que tenta burlar?
Não. Veja [Limites conhecidos](Limites-conhecidos).
