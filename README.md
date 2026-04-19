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
| `add-skill` | workflow | Adiciona e registra novas skills no repositório |

## Adicionar nova skill

1. Crie `skills/(<categoria>)/<nome-skill>/SKILL.md` com frontmatter YAML válido.
2. Registre o caminho em `.claude-plugin/marketplace.json` na lista `plugins[0].skills`.
3. Commit & push.
