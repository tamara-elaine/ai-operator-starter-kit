# Operator Rules

This file is how Claude Code learns your business. Replace the bracketed parts with your own, then keep it updated as the work matures. Claude reads this at the start of every session in this folder.

## What this project is

- [One or two lines: what this business or project does, who it serves.]

## Where things live

- Obsidian is the durable playbook and memory layer. Durable decisions, prompts, runbooks, and handoffs are written as Markdown there.
- Notion is the human-facing status and task layer.
- 1Password holds credentials. Never hardcode secrets. Use op:// references.

## How to work

- Read this file and any project notes before starting.
- When a workflow becomes reusable, write it up as a skill in `.claude/skills/` or a runbook in Obsidian.
- Keep a short record of what was done, what is blocked, and what needs approval.

## Approval gates (ask before doing)

Always ask before:

- Sending any message or email
- Deleting or overwriting data
- Buying anything or changing a paid plan
- Publishing anything externally or changing a production system
- Uploading contact data anywhere

Research, drafting, cleanup, formatting, and preparation do not need approval. Anything externally visible does.

## Voice and standards

- [Your brand voice in one line, for example: warm, direct, human, no corporate speak.]
- [Any hard rules, for example: no em dashes, "Hi" not "Hey".]
