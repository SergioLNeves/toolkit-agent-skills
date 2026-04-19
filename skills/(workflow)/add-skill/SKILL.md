---
name: add-skill
description: >
  Gerencia o ciclo de vida completo de uma skill: verifica se já existe
  localmente, instala do toolkit se disponível, ou abre PR no GitHub para
  contribuir uma skill nova que ainda não existe no repositório.
  Use ao querer usar, instalar ou criar qualquer skill de agente.
  Trigger examples: "adicionar skill", "instalar skill", "criar skill",
  "preciso de uma skill para X", "nova skill", "add skill", "quero a skill Y".
  Do NOT use para instalar pacotes npm, gems ou dependências de projeto.
---

# add-skill — Ciclo completo de uma skill

Siga o fluxo de decisão abaixo em ordem. Nunca pule etapas.

---

## Fluxo de decisão

```
Skill X solicitada
       │
       ▼
1. Existe localmente?
   ~/.claude/skills/<X>/   (global)
   .claude/skills/<X>/     (projeto atual)
       │
   SIM ──► Informar que a skill já está disponível. Nada a fazer.
       │
      NÃO
       │
       ▼
2. Existe no toolkit remoto?
   gh api repos/SergioLNeves/toolkit-agent-skills/contents/skills \
     | jq '.[].name'
       │
   SIM ──► Instalar: npx skills add SergioLNeves/toolkit-agent-skills
           (ver Passo A abaixo)
       │
      NÃO
       │
       ▼
3. Criar localmente + abrir PR
   (ver Passo B abaixo, depois acionar toolkit-pr)
```

---

## Passo A — Instalar skill existente do toolkit

```bash
# Instalar todas as skills do toolkit no projeto atual
npx skills add SergioLNeves/toolkit-agent-skills

# Ou instalar apenas o agente específico
npx skills add SergioLNeves/toolkit-agent-skills -a claude-code
```

Após instalação, verificar:
```bash
ls .claude/skills/        # deve conter a pasta da skill instalada
cat skills-lock.json      # deve listar a skill com sourceType: github
```

---

## Passo B — Criar nova skill (não existe no toolkit)

### B.1 — Estrutura de arquivos

Criar dentro do repositório local do toolkit:
`~/Documentos/Projetos/toolkit-agent-skills/skills/(<categoria>)/<nome>/SKILL.md`

Categorias disponíveis: `(frontend)`, `(workflow)`. Criar nova se necessário.

### B.2 — Frontmatter YAML obrigatório

```yaml
---
name: <nome-kebab-case>
description: >
  Uma ou duas frases descrevendo o que a skill faz.
  Liste gatilhos explícitos: "Trigger examples: frase1, frase2".
  Liste exclusões: "Do NOT use for X".
---
```

Campos opcionais:
```yaml
user-invocable: true           # skill invocável via /nome
allowed-tools: Bash(cmd *)     # comandos Bash liberados
```

Regras:
- `name` deve ser idêntico ao nome da pasta (kebab-case)
- Corpo do SKILL.md: imperativo, escrito para o agente, não para humanos
- Máximo ~500 linhas por SKILL.md

### B.3 — Registrar no marketplace.json

Adicionar em `.claude-plugin/marketplace.json` → `plugins[0].skills`:
```json
"./skills/(<categoria>)/<nome>"
```

### B.4 — Atualizar README.md

Adicionar linha na tabela "Skills disponíveis":
```markdown
| `<nome>` | <categoria> | <descrição curta> |
```

### B.5 — Abrir PR

Após criar os arquivos, acionar a skill `toolkit-pr` para criar o pull request.

---

## Checklist final

- [ ] Skill não existe localmente nem no toolkit (fluxo B) OU existe no toolkit e foi instalada (fluxo A)
- [ ] Se fluxo B: `SKILL.md` criado com frontmatter YAML válido
- [ ] Se fluxo B: caminho registrado em `marketplace.json`
- [ ] Se fluxo B: linha adicionada no `README.md`
- [ ] Se fluxo B: PR aberto via skill `toolkit-pr`
