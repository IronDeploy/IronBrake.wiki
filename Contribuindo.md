# Contribuindo

## Preparar o ambiente

```bash
git clone https://github.com/IronDeploy/IronBrake.git
cd IronBrake
make test     # testes
make build    # bin/iron
```

## Fluxo

1. Escolha uma [issue](https://github.com/IronDeploy/IronBrake/issues). As de `good first issue` são boas para começar.
2. Comente na issue que vai trabalhar nela.
3. Abra um pull request pequeno, com `Closes #N` na descrição.
4. Espere o CI ficar verde e a revisão.

## Convenções

- Commits no formato `tipo(escopo): descrição`, em português (`feat(watch): ...`, `fix(rules): ...`, `docs: ...`).
- **Teste primeiro** ao mexer em regras: o caso que deve passar e o que deve ser barrado.
- Nenhuma regra é afrouxada sem um teste que explique o motivo.
- Regra nova: descreva em [doc/spec.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/spec.md) e, se houver limite, em [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md).
- Agente novo só entra na tabela de suportados depois de verificado com o agente real: capture o payload de verdade, teste o bloqueio, o prazo e a confiança, e registre o que foi provado e o que não foi em [doc/known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md). Depois, acrescente o agente em `scripts/agents.json` e rode `scripts/verify-agent.sh` ([doc/release.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/release.md)).

## Labels das issues

| Grupo | Exemplos |
|---|---|
| Prioridade | `prio:alta`, `prio:media`, `prio:baixa` |
| Área | `area:regras`, `area:hook`, `area:instalador`, `area:doctor`, `area:watch`, `area:aws`, `area:shield`, `area:auditoria`, `area:release`, `area:docs` |
| Agente | `agente:claude`, `agente:kiro`, `agente:codex`, `agente:antigravity`, `agente:novo` |
| Sistema | `os:linux`, `os:windows`, `os:macos` |
| Tipo | `bug`, `enhancement`, `documentation`, `falso-negativo`, `falso-positivo`, `verificacao`, `seguranca`, `infra-repo`, `dependencies` |
| Estado | `bloqueada`, `precisa-triagem`, `good first issue`, `help wanted` |

## Reportar uma vulnerabilidade

Não abra issue pública. Use o canal privado descrito no `SECURITY.md`.

## Documentação técnica

| Documento | Para quê |
|---|---|
| [spec.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/spec.md) | regras invioláveis e decisões de cada caso |
| [testing.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/testing.md) | como testar |
| [release.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/release.md) | como publicar uma versão e retestar os agentes |
| [watch.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/watch.md) | formato dos transcripts e limites do `iron watch` |
| [aws.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/aws.md) | portão de credenciais, etiqueta e alertas da AWS |
| [known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md) | o que ainda falha |
