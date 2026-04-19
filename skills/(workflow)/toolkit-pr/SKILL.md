---
name: toolkit-pr
tags: [workflow, github, pull-request, contribution, toolkit]
description: >
  Abre um pull request no repositório SergioLNeves/toolkit-agent-skills
  para adicionar uma skill nova que ainda não existe no toolkit.
  Use quando uma skill foi criada localmente (via add-skill fluxo B) e
  precisa ser contribuída de volta ao repositório remoto.
  Trigger examples: "abrir PR no toolkit", "criar PR da skill", "enviar skill para o github",
  "contribuir skill", "toolkit PR", "pull request toolkit", "MR toolkit".
  Do NOT use para instalar skills (use add-skill) ou para PRs em outros repositórios.
user-invocable: true
allowed-tools: Bash(gh *), Bash(git checkout *), Bash(git add *), Bash(git commit *), Bash(git push *), Bash(git pull *), Bash(git branch *)
---

# toolkit-pr — Pull Request para o toolkit-agent-skills

Pré-requisito: a skill `github-connect` deve ter sido executada com sucesso
(`gh auth status` mostra login ativo).

Use esta skill após ter criado os arquivos da skill localmente via `add-skill` (Passo B).

---

## Etapa 1 — Atualizar o repositório local

```bash
cd ~/Documentos/Projetos/toolkit-agent-skills
git pull origin main
```

Se houver conflito, resolver antes de continuar.

---

## Etapa 2 — Criar branch da feature

Convenção de nome: `feat/add-<nome-da-skill>-skill`

```bash
git checkout -b feat/add-<nome-da-skill>-skill
```

Exemplo: para a skill `biome`:
```bash
git checkout -b feat/add-biome-skill
```

---

## Etapa 3 — Verificar os arquivos alterados

Confirmar que apenas os arquivos da nova skill foram modificados:

```bash
git status
```

Os arquivos esperados são:
```
skills/(<categoria>)/<nome>/SKILL.md        ← skill nova
.claude-plugin/marketplace.json              ← caminho registrado
README.md                                    ← linha na tabela adicionada
```

Se houver arquivos extras não relacionados à skill, removê-los do stage antes de commitar.

---

## Etapa 4 — Commitar

```bash
git add "skills/(<categoria>)/<nome>/SKILL.md" \
        .claude-plugin/marketplace.json \
        README.md

git commit -m "feat(skills): add <nome> skill"
```

Seguir Conventional Commits: `feat(skills): add <nome> skill` (sem ponto final, imperativo, lowercase).

Se a skill tiver arquivos extras (rules/, assets/, evals/), incluí-los no mesmo commit:
```bash
git add "skills/(<categoria>)/<nome>/"
```

---

## Etapa 5 — Push da branch

```bash
git push -u origin feat/add-<nome-da-skill>-skill
```

---

## Etapa 6 — Abrir o pull request

```bash
gh pr create \
  --title "feat(skills): add <nome> skill" \
  --body "$(cat <<'EOF'
## O que essa skill faz

<descrição de 1-2 linhas copiada do frontmatter>

## Categoria

`(<categoria>)`

## Checklist

- [ ] SKILL.md com frontmatter YAML válido
- [ ] `name` no frontmatter idêntico ao nome da pasta
- [ ] Registrado em `.claude-plugin/marketplace.json`
- [ ] Linha adicionada na tabela do `README.md`
EOF
)" \
  --base main
```

---

## Etapa 7 — Confirmar PR criado

```bash
gh pr view --web
```

Abre o PR no browser para revisão final. Após aprovação e merge, instalar via:
```bash
npx skills add SergioLNeves/toolkit-agent-skills
```

---

## Checklist de verificação

- [ ] `gh auth status` ativo antes de começar
- [ ] Branch `feat/add-<nome>-skill` criada a partir de `main` atualizado
- [ ] Apenas os 3 arquivos esperados no commit (SKILL.md + marketplace.json + README.md)
- [ ] Commit segue Conventional Commits
- [ ] PR aberto com título e body no formato acima
- [ ] URL do PR anotada para acompanhamento
