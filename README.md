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

| Skill | Categoria | Descrição |
|-------|-----------|-----------|
| `architecture` | frontend | Container Pattern — arquitetura React em 5 camadas |
| `shadcn` | frontend | Gerenciamento de componentes shadcn/ui |
| `add-skill` | workflow | Instala skill existente ou abre PR para criar uma nova |
| `github-connect` | workflow | Instala gh CLI, autentica e configura remote do toolkit |
| `toolkit-pr` | workflow | Abre PR no GitHub para contribuir uma nova skill |

## Adicionar nova skill

1. Crie `skills/(<categoria>)/<nome-skill>/SKILL.md` com frontmatter YAML válido.
2. Registre o caminho em `.claude-plugin/marketplace.json` na lista `plugins[0].skills`.
3. Commit & push.
