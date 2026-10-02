# Política do projeto

## O que é "produção"

O Iron Brake considera produção quando as palavras `prod`, `production` ou `prd` aparecem:

- no comando;
- na pasta de trabalho;
- no workspace do Terraform (inclusive `-chdir` e `cd pasta && ...`);
- no contexto do `kubectl`;
- em `AWS_PROFILE`.

Se o seu ambiente tem outro nome, declare-o.

## `.iron/policy.yaml`

Crie o arquivo na raiz do projeto:

```yaml
production_patterns: [live]
critical_resource_types: [google_sql_database_instance]
assume_production: true   # opcional
audit_log:                # opcional
  max_size_mb: 20         # tamanho de cada arquivo antes de girar (padrão 5)
  keep: 10                # arquivos antigos guardados (padrão 5)
```

| Campo | Para quê |
|---|---|
| `production_patterns` | palavras extras que marcam produção (`live`, `core`...) |
| `critical_resource_types` | tipos de recurso do Terraform que, em produção, o apply nunca pode apagar ou substituir |
| `assume_production` | tudo que **não** tem nome de teste (`dev`, `staging`, `qa`...) vale como produção. Mais seguro, mais perguntas |
| `audit_log` | guarda mais do log de auditoria (de 5 a 100). Só aumenta, nunca reduz |

## Qual `terraform` ele executa

Para ler o plano, o Iron Brake executa `terraform show -json` (ou `tofu`, `terragrunt`). Ele recusa o programa do `PATH` que estiver dentro do projeto ou que qualquer usuário possa alterar. Para fixar o programa, crie `~/.iron/config.yaml` (do usuário, nunca do projeto):

```yaml
tools:
  terraform: /opt/homebrew/bin/terraform
  # tofu: /usr/local/bin/tofu
  # terragrunt: /opt/homebrew/bin/terragrunt
```

O `iron doctor` (teste 5) falha se o programa achado não for confiável.

## Armadilhas comuns

- Um ambiente sem o nome de produção no comando, na pasta, no workspace ou no `AWS_PROFILE` **não é reconhecido**. Declare os nomes reais ou ligue `assume_production`.
- Variáveis de ambiente e kubeconfig são lidos do processo do hook. Algo definido antes, fora da linha do comando, não é visto.
- `terraform plan -out=x && terraform apply x` na mesma linha é bloqueado (o plano ainda não existe quando o hook analisa). Separe em dois comandos.
- `cd pasta && terraform apply tfplan` é bloqueado. Use `terraform -chdir=pasta apply tfplan`.
