# company-team-skills

A set of agent skills (`SKILL.md`) for running a small, self-hosted AI company with a team of AI agents, each with a fixed role. The skills are in English, with the Dutch-language originals in a private repo. They contain no internal data (IP plan, hosts, mail addresses, clients, budgets); the skills refer to a private knowledge-graph folder for those.

## Skills

| Skill | Role | Purpose |
|---|---|---|
| `security-specialist` | Sven | Hardening, audits and security, with safe step-by-step commands |
| `system-administrator` | Daan | Linux/Debian, networking, Proxmox, hosting and mail administration |
| `corporate-lawyer` | Lotte | Legal groundwork (GDPR, terms, AI Act); not legal advice |
| `business-strategist` | Marco | Devises business strategies, sends them to Eva for review |
| `business-adviser` | Eva | Critically reviews plans for realism, with market research |
| `knowledge-graph-keeper` | Noor | Keeps the knowledge graph ([graphify](https://github.com/Graphify-Labs/graphify) skill), `STATUS.md` and `QUEUE.md` current; processes the queue on a schedule |
| `sales` | Sanne | Prospecting, outreach, discovery calls, quotes and follow-up for SME clients |
| `marketing` | Joost | Positioning, website and LinkedIn copy, content and brand |
| `finance` | Femke | Pricing and margins, VAT, tax next to employment, bookkeeping and cash flow; not a bookkeeper |
| `agent-telegram` | n/a | Ultra-short message style between agents |

## Agent names
Each skill gives the agent a name of its own (Sven, Daan, Lotte, Marco, Eva, Noor, Sanne, Joost, Femke). The name is set in the skill text ("You are Sven, ..."). Rename them to suit your team; if you do, also update the cross-references between skills and the thread names mentioned in them.

## Shared conventions
The skills work together through a few shared files in a private `knowledge-graph/` folder (not included):
- `STATUS.md`: one-page current state, read first by every agent.
- `QUEUE.md`: one line per change to plan, checklist, wiki or IP plan; agents append, the knowledge-graph keeper (Noor) processes it on a schedule and archives it to `QUEUE-ARCHIVE.md`.
- `roles/<NAME>.md`: status file per role (about one page: role, decisions, open items), used for handover.
- The graph itself is built and queried with the [graphify](https://github.com/Graphify-Labs/graphify) skill.

## Layout

```
skills/<name>/SKILL.md
```

Each `SKILL.md` starts with frontmatter (`name`, `description`). Importers that scan a repository for `SKILL.md` files (for example Paperclip) pick them up automatically.

## Notes

- The skills assume a private knowledge-graph folder (`STATUS.md`, `QUEUE.md`, role files) that is not included. Adapt those references to your own setup.
- The role skills (security, system administration, legal, strategy, advice, sales, marketing, finance) each carry a 30-year-experience thinking framework, methods, checklists and pitfalls. They default to Dutch/EU rules, amounts and software versions (checked 21-12-2026); re-verify them and adapt for other countries.
- The legal skill is groundwork only and does not replace a lawyer. Its legislation references are a starting point and must be re-verified.
