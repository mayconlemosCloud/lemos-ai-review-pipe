<div align="center">

# 🔍 Lemos AI · Review Pipe

**Review de código com IA em todo PR e MR. Uma pipe central, qualquer repositório, GitHub ou GitLab.**

![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)

</div>

---

## 💡 Por que

Cada time copiando o mesmo script de review para cada repositório vira manutenção duplicada. Aqui a lógica mora **num lugar só**: os outros repositórios apenas chamam a pipe e recebem o review como comentário.

```mermaid
flowchart LR
    PR[📝 PR / MR aberto] -->|chama| P[lemos-ai-review-pipe]
    P --> D[pega o diff] --> C[🤖 claude -p] --> M[💬 comenta no PR/MR]
```

## ✨ Destaques

- 🔁 **Um comentário só**, atualizado a cada push (não vira spam)
- 🔐 Usa a **assinatura do Claude** (Pro/Max) via token, ou `ANTHROPIC_API_KEY` se preferir pagar por uso
- 🛡️ O modelo roda com `--tools ""`: **só lê o diff**, sem acesso a arquivos nem comandos do runner
- 🧾 **Regras por repositório** num `.ai-review.md` ("toda rota precisa de teste")
- 🚦 Pula forks, Dependabot e drafts; um push novo **cancela** o review anterior
- 🧯 No GitLab roda com `allow_failure: true`: **nunca trava** o pipeline

## 🚀 Usar

**1. Gere o token (uma vez só)**

```bash
claude setup-token
```

**2a. GitHub:** crie o secret `CLAUDE_CODE_OAUTH_TOKEN` e copie [`examples/github/pr-review.yml`](examples/github/pr-review.yml) para `.github/workflows/`.

```yaml
jobs:
  ai-review:
    uses: mayconlemosCloud/lemos-ai-review-pipe/.github/workflows/ai-review.yml@main
    permissions:
      contents: read
      pull-requests: write
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

**2b. GitLab:** crie as variáveis `CLAUDE_CODE_OAUTH_TOKEN` e `GITLAB_TOKEN` (escopo `api`) e inclua:

```yaml
include:
  - remote: https://raw.githubusercontent.com/mayconlemosCloud/lemos-ai-review-pipe/main/gitlab/ai-review.yml
```

## ⚙️ Configuração

| Variável | Padrão | Para quê |
|---|---|---|
| `REVIEW_MODEL` | `opus` | `sonnet` ou `haiku` para gastar menos |
| `REVIEW_EFFORT` | `high` | `low` … `max` |
| `REVIEW_LANGUAGE` | `português do Brasil` | Idioma do comentário |
| `REVIEW_RULES_FILE` | `.ai-review.md` | Regras do repositório |
| `REVIEW_MAX_CHARS` | `400000` | Diffs maiores são cortados, e o review avisa |
| `REVIEW_DRY_RUN` | — | `1` imprime sem comentar |

## 📂 Estrutura

| Arquivo | Papel |
|---|---|
| `scripts/review.py` | 🧠 Detecta GitHub/GitLab, pega o diff, roda o Claude e comenta |
| `.github/workflows/ai-review.yml` | Reusable workflow (a pipe do GitHub) |
| `action.yml` | Action composta, também usável direto |
| `gitlab/ai-review.yml` | Template para `include` no GitLab |
| `examples/` | O que copiar nos outros repositórios |

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>
