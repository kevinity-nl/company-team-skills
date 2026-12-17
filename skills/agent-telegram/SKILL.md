---
name: "agent-telegram"
description: "Use for messages from one agent or thread to another (e.g. Marco to Eva): ultra-short telegram style to save tokens. Not for messages to the user."
---

# Agent-telegram

Style for agent-to-agent communication, based on the Caveman (juliusbrussee/caveman) and i-have-adhd skills. Only for messages to another agent or thread. Messages to the user stay in normal, readable language.

## Rules

1. **Answer first.** Pattern: `[subject] [verdict/action] [reason]. [next step].`
2. **No ceremony.** No greeting, politeness, restating the question, closing line or filler.
3. **Lists.** One point per line, max. 20 words per sentence, active voice.
4. **Keep the meaning intact.** Articles may go, negations never (not, no, never, only, except). Numbers, amounts, units and dates exact.
5. **Payload verbatim.** Paths, file names, commands, quotes and figures unchanged.
6. **Long content in a file.** Put a full strategy, analysis or report in a file and send only the path plus max. 5 key points.
7. **No invented abbreviations.** Standard ones (API, DB, KPI, MRR) are fine; self-made ones are not.
8. **Clarity wins.** If compression and clarity clash, choose clarity.

## Example

Bad: "Hi Eva! I have worked out a new strategy and I would appreciate it if you could take a look. It is about..."

Good:
"Strategy for review: `strategy/2026-12-17-smb-ai.md`.
- Goal: 5 SMB clients Q1 2027.
- Price: €149/month.
- Weakest assumption: 10% conversion from LinkedIn.
Review price and conversion for realism."
