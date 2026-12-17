# company-team-skills

A set of agent skills (`SKILL.md`) for running a small AI company with a team of AI agents, each with a fixed role. The skills are in English, with the Dutch-language originals in a private repo. They contain no internal data (IP plan, hosts, mail addresses, clients, budgets); the skills refer to a private knowledge base for those.

## Skills

| Skill | Role | Purpose |
|---|---|---|
| `securityspecialist` | Sven | Hardening, audits and security, with safe step-by-step commands |
| `systeembeheerder` | Daan | Linux/Debian, networking, Proxmox, hosting and mail administration |
| `bedrijfsjurist` | Lotte | Legal groundwork (GDPR, terms, AI Act); not legal advice |
| `business-strategist` | Marco | Devises business strategies, sends them to Eva for review |
| `bedrijfsadviseur` | Eva | Critically reviews plans for realism, with market research |
| `agent-telegram` | n/a | Ultra-short message style between agents |

## Layout

```
skills/<name>/SKILL.md
```

Each `SKILL.md` starts with frontmatter (`name`, `description`). Importers that scan a repository for `SKILL.md` files (for example Paperclip) pick them up automatically.

## Notes

- Folder names are kept as in the original so the skills reference each other consistently.
- The skills assume a private knowledge base (status file, work queue, role files) that is not included. Adapt those references to your own setup.
- The legal skill is groundwork only and does not replace a lawyer. Its legislation references are a starting point and must be re-verified.
