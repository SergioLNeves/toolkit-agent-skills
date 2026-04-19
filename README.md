# toolkit-agent-skills

Skills pessoais de Sergio Luiz Neves Rodrigues para agentes de IA (Claude Code, Copilot, Cursor, etc.).

## Instalação

```bash
npx skills add SergioLNeves/toolkit-agent-skills
```

Para instalar apenas em um agente específico:

```bash
npx skills add SergioLNeves/toolkit-agent-skills -a claude-code
```

## Skills disponíveis

Instaladas via `npx skills add` nos seus projetos:

| Skill | Categoria | Descrição |
|-------|-----------|-----------|
| `architecture` | frontend | Container Pattern — arquitetura React em 5 camadas |
| `shadcn` | frontend | Gerenciamento de componentes shadcn/ui |

## Skills internas (workflow deste repositório)

Ficam em `.claude/skills/` — usadas apenas para gerenciar o próprio toolkit, não são exportadas via `npx skills add`:

| Skill | Descrição |
|-------|-----------|
| `add-skill` | Instala skill existente ou abre PR para criar uma nova |
| `github-connect` | Instala gh CLI, autentica e configura remote do toolkit |
| `toolkit-pr` | Abre PR no GitHub para contribuir uma nova skill |

## Adicionar nova skill exportável

1. Crie `skills/(<categoria>)/<nome-skill>/SKILL.md` com frontmatter YAML válido.
2. Registre o caminho em `.claude-plugin/marketplace.json` na lista `plugins[0].skills`.
3. Commit & push.
