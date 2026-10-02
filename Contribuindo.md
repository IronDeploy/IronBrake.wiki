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
- Agente novo só entra na tabela de suportados depois de verificado com o agente real (roteiro em [doc/agents.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/agents.md)).

## Labels das issues

| Grupo | Exemplos |
|---|---|
| Prioridade | `prio:alta`, `prio:media`, `prio:baixa` |
| Área | `area:regras`, `area:hook`, `area:instalador`, `area:doctor`, `area:watch`, `area:aws`, `area:docs` |
| Agente | `agente:claude`, `agente:kiro`, `agente:codex`, `agente:antigravity`, `agente:novo` |
| Sistema | `os:linux`, `os:windows`, `os:macos` |
| Tipo | `bug`, `enhancement`, `documentation`, `falso-negativo`, `falso-positivo`, `verificacao`, `seguranca` |

## Reportar uma vulnerabilidade

Não abra issue pública. Use o canal privado descrito no `SECURITY.md`.

## Documentação técnica

| Documento | Para quê |
|---|---|
| [spec.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/spec.md) | regras invioláveis e decisões de cada caso |
| [how-it-works.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/how-it-works.md) | fluxo do hook, pacotes e formatos |
| [testing.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/testing.md) | como testar |
| [release.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/release.md) | como publicar uma versão |
| [known-issues.md](https://github.com/IronDeploy/IronBrake/blob/main/doc/known-issues.md) | o que ainda falha |
