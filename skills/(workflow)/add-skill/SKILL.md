---
name: add-skill
description: >
  Adiciona uma nova skill ao repositório toolkit-agent-skills seguindo o
  formato padrão obrigatório: cria SKILL.md com frontmatter YAML correto,
  registra o caminho em .claude-plugin/marketplace.json e adiciona a linha
  na tabela do README.md.
  Use ao criar uma skill nova neste repositório, registrar uma skill existente,
  ou corrigir frontmatter de um SKILL.md já existente.
  Trigger examples: "adicionar skill", "criar skill", "nova skill",
  "registrar skill", "add skill to toolkit".
  Do NOT use para instalar skills em outros projetos (use npx skills add).
---

# Adicionar nova skill ao toolkit-agent-skills

Sempre que uma skill nova for adicionada a este repositório, os três passos
abaixo devem ser executados juntos. Nunca faça um sem os outros dois.

---

## Passo 1 — Criar o SKILL.md com frontmatter obrigatório

Caminho: `skills/(<categoria>)/<nome-kebab-case>/SKILL.md`

Categorias existentes: `(frontend)`, `(workflow)`. Crie uma nova se necessário.

O frontmatter YAML **deve** conter exatamente estes campos:

```yaml
---
name: <nome-kebab-case>
description: >
  Descrição em uma ou mais linhas explicando o que a skill faz.
  Liste os gatilhos de ativação: "Applies when...", "Trigger examples: ...".
  Inclua também o que NÃO deve ativar: "Do NOT use for...".
---
```

Campos opcionais (use quando aplicável):

```yaml
user-invocable: true          # true se pode ser chamada via /nome-da-skill
allowed-tools: Bash(cmd *)    # whitelist de comandos Bash liberados pela skill
```

Regras do frontmatter:
- `name` deve ser idêntico ao nome da pasta (kebab-case)
- `description` deve ter frases de gatilho explícitas para o harness ativar corretamente
- O corpo do SKILL.md (abaixo do frontmatter) deve ser imperativo, escrito para agentes, não para humanos

---

## Passo 2 — Registrar em `.claude-plugin/marketplace.json`

Adicione o caminho da nova skill na lista `plugins[0].skills`:

```json
{
  "plugins": [
    {
      "skills": [
        "./skills/(frontend)/architecture",
        "./skills/(frontend)/shadcn",
        "./skills/(workflow)/add-skill",
        "./skills/(<categoria>)/<nome-nova-skill>"   ← adicionar aqui
      ]
    }
  ]
}
```

O caminho deve ser relativo à raiz do repositório e usar `/` como separador.

---

## Passo 3 — Atualizar a tabela no `README.md`

Adicione uma linha na tabela "Skills disponíveis" seguindo o formato:

```markdown
| `<nome>` | <categoria sem parênteses> | <descrição curta em português> |
```

Exemplo:
```markdown
| `add-skill` | workflow | Adiciona e registra novas skills no repositório |
```

A coluna `categoria` não deve conter os parênteses — escreva `frontend`, não `(frontend)`.

---

## Checklist de verificação

Antes de commitar, confirme:

- [ ] `skills/(<categoria>)/<nome>/SKILL.md` existe e tem frontmatter YAML válido
- [ ] `name` no frontmatter é idêntico ao nome da pasta
- [ ] `.claude-plugin/marketplace.json` contém o novo caminho em `plugins[0].skills`
- [ ] `README.md` tem a nova linha na tabela "Skills disponíveis"
- [ ] Commit segue Conventional Commits: `feat(skills): add <nome> skill`
