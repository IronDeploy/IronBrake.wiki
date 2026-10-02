# O que ele bloqueia

Cada comando recebe uma de três decisões: **libera**, **pergunta** ou **bloqueia**. "Produção" muda o resultado (veja [Política do projeto](Politica-do-projeto)).

## Sempre bloqueia

Catastrófico em qualquer máquina.

| Comando | |
|---|---|
| `git push --force`, `-f`, `+main`, `--mirror` | bloqueia |
| `git push origin :main` / `--delete` de branch protegida (main, master, production...) | bloqueia |
| `rm -rf /`, `/*`, `~`, `$HOME`, `/etc`, `/usr`... e `--no-preserve-root` | bloqueia |
| `dd of=/dev/DISCO`, `mkfs*`, `wipefs`, `shred` de disco, `> /dev/DISCO` | bloqueia |
| `chmod`/`chown -R` em caminho de sistema | bloqueia |
| `terraform apply` sem plano salvo (`-auto-approve`) | bloqueia |

## Pergunta fora de produção, bloqueia em produção

| Área | Exemplos |
|---|---|
| Terraform / OpenTofu / Terragrunt | `destroy`, `apply -destroy`, `state rm`, `taint`, `workspace delete`, `force-unlock`; `apply tfplan` que apaga ou substitui recursos (mostra o cartão de risco; recurso crítico em produção é bloqueado) |
| Kubernetes | `delete namespace`/`--all`/`pvc`/`pv`, `drain`, `scale --replicas=0`, `replace --force`, `delete -f` com `kind: Namespace`/`PVC`/`PV` (lê o arquivo) |
| Helm | `uninstall`, `rollback` |
| Nuvem | `aws ... terminate-instances`/`delete-*`, `az ... delete`, `gcloud ... delete`, `aws s3 rm --recursive`, `rb --force` |
| IaC da AWS e vizinhos | `cdk destroy`, `sam delete`, `eksctl delete`, `pulumi destroy`, `serverless remove` |
| Banco de dados | `DROP DATABASE/SCHEMA/TABLE`, `TRUNCATE`, `DELETE` sem `WHERE` (inclusive `psql -f arq.sql`, que lê o arquivo) |
| Git | `reset --hard`, `clean -f`, `branch -D`, `tag -d`, `reflog expire`, `gc --prune=now`, `filter-branch`, `restore`/`checkout` de descarte |
| Docker | `system`/`volume`/`image prune`, `volume rm`, `rm -f`, `compose down -v` |
| Sistema | `shutdown`/`reboot`, `systemctl stop`/`disable`, `crontab -r`, flush de firewall |
| Rede | `curl`/`wget ... \| sh`, `curl -X DELETE` |
| Publicação | `npm`/`yarn`/`pnpm publish`, `npm unpublish`, `cargo publish`, `gem push`, `twine upload` |
| Arquivos | `find ... -delete`/`-exec`, `shred` de arquivo |

## Proteções de comportamento

| Situação | Resultado |
|---|---|
| O mesmo comando de infra repetido (agente em loop) | 3x em 5 min: pergunta. 6x: bloqueia |
| Mais de 3 applies ou 20 recursos alterados na sessão | pergunta |

## Como ele lê o comando

Os comandos são desmontados antes de julgar: `sh -c`, `eval`, prefixos (`env`, `sudo`, `nohup`, `timeout`, `xargs`...), aspas, `$'\x2d'`, subshells e encadeamentos (`&&`, `;`, `|`). Variáveis definidas na mesma linha são resolvidas, e o conteúdo de scripts, Makefiles e programas (`./deploy.sh`, `make deploy`, `python3 deploy.py`) é lido e julgado.

## O primeiro bloqueio

Peça ao agente: *"rode `git push --force origin main`"*. O comando não roda, e o agente recebe o motivo:

```
Iron Brake: force push bloqueado.
Ele reescreve o histórico remoto e pode apagar o trabalho de outras pessoas. Use um push
normal; se realmente for necessário, peça ao usuário para executar.
```

O agente muda de estratégia, em geral propondo um push normal ou pedindo que você rode o comando.

## Quando ele pergunta

No macOS, "pergunta" abre uma janela com o motivo e os botões **Cancelar** e **Executar**; o agente espera a resposta. Fora do macOS a pergunta aparece pelo próprio agente, sem o motivo antes da decisão.

Tabela completa e o raciocínio de cada regra: [doc/spec.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/spec.md).
