---
name: github-connect
tags: [workflow, github, cli, authentication, setup]
description: >
  Instala e autentica o GitHub CLI (gh) na máquina local, configura o
  remote SSH/HTTPS do repositório toolkit-agent-skills e verifica se
  o ambiente está pronto para push e criação de PRs.
  Use antes de qualquer operação que precise de acesso ao GitHub:
  push, pull request, fork, clone privado.
  Trigger examples: "conectar github", "autenticar github", "configurar gh",
  "setup github", "github connect", "gh auth", "preciso de acesso ao github".
  Do NOT use para operações git locais que não precisam de rede (commit, branch, log).
user-invocable: true
allowed-tools: Bash(gh *), Bash(sudo apt *), Bash(git remote *), Bash(git push *), Bash(ssh-keygen *), Bash(cat ~/.ssh/*)
---

# github-connect — Conectar GitHub à máquina local

Pré-requisito obrigatório para as skills `toolkit-pr` e `add-skill` (fluxo B).
Execute cada etapa em ordem e confirme o status antes de avançar.

---

## Etapa 1 — Instalar o GitHub CLI

Verificar se já está instalado:
```bash
gh --version
```

Se não estiver instalado, instalar via apt:
```bash
sudo apt update && sudo apt install gh -y
```

Se apt não tiver o pacote, instalar via repositório oficial:
```bash
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh -y
```

---

## Etapa 2 — Autenticar

```bash
gh auth login
```

No prompt interativo, selecionar:
- **GitHub.com** (não Enterprise)
- **HTTPS** (mais simples) ou **SSH** (recomendado para push frequente)
- Autenticar via browser: o CLI abre a URL, você confirma o código exibido

Verificar autenticação:
```bash
gh auth status
```

Saída esperada:
```
✓ Logged in to github.com as SergioLNeves (...)
✓ Git operations for github.com configured to use https/ssh protocol.
```

---

## Etapa 3 — Verificar remote do toolkit-agent-skills

```bash
cd ~/Documentos/Projetos/toolkit-agent-skills
git remote -v
```

Se não houver remote configurado (repo ainda local):
```bash
# HTTPS
git remote add origin https://github.com/SergioLNeves/toolkit-agent-skills.git

# SSH (se usou SSH na autenticação)
git remote add origin git@github.com:SergioLNeves/toolkit-agent-skills.git
```

Se o remote já existir mas com URL errada:
```bash
git remote set-url origin https://github.com/SergioLNeves/toolkit-agent-skills.git
```

---

## Etapa 4 — Confirmar acesso de escrita

```bash
cd ~/Documentos/Projetos/toolkit-agent-skills
git push -u origin main
```

Se o repositório ainda não existir no GitHub, criá-lo primeiro:
```bash
gh repo create SergioLNeves/toolkit-agent-skills \
  --public \
  --source=. \
  --remote=origin \
  --push
```

---

## Checklist de verificação

- [ ] `gh --version` retorna uma versão (ex.: `gh version 2.x.x`)
- [ ] `gh auth status` mostra `✓ Logged in to github.com as SergioLNeves`
- [ ] `git remote -v` dentro do toolkit mostra o remote `origin` correto
- [ ] Push para `main` funcionou sem erro de autenticação
