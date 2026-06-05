# AI Operator Starter Kit

Turn Claude Code into a real operating layer for your business, not just a chat tool.

Most people use AI as a place to ask questions. This kit sets it up as an operator: something that works inside your files, remembers your decisions, follows your rules, and takes over the repetitive work while you review and approve. It is the same foundation I set up for the operators I work with, generalized so you can run it yourself.

## Honest constraints first

You will need:

- A Mac (the install steps below are macOS).
- A paid Claude plan (Pro or Max). Claude Code does not run on the free tier.
- Basic comfort opening Terminal and pasting a command. You do not need to be a developer.

If that is you, the whole thing takes about 30 minutes.

## What is inside

- `setup/install.md` — the exact commands to install the operator foundation (Homebrew, iTerm2, tmux, Claude Code, Obsidian, 1Password). Copy and paste, one box at a time.
- `CLAUDE.md` — a project memory template. This is how Claude Code learns your rules and where your notes live. Fill in the blanks.
- `.claude/skills/` — two example skills (reusable procedures Claude can run again): lead qualification and a weekly status report.
- `.claude/agents/` — two example specialist agents: a research operator and a QA reviewer.

Clone it, run the setup, then open Claude Code inside the folder and ask it to read `CLAUDE.md` and get to work.

```
git clone https://github.com/tamara-elaine/ai-operator-starter-kit.git
cd ai-operator-starter-kit
```

## The operating model

Four pieces, each with one job:

- **Claude Code** runs the work inside the project folder.
- **Obsidian** is the second brain: decisions, prompts, runbooks, and handoffs as Markdown files, so Claude starts every session with real context instead of a blank slate.
- **Notion** is the human-facing surface: dashboards, task status, and what the team reviews.
- **1Password** holds credentials, so secrets never get pasted into files or chats.

The rule that makes it safe: important actions stay approval-gated. Claude can research, draft, clean up, and prepare. Sending, deleting, buying, publishing, and anything client-facing waits for your yes.

## What you can build with this

Once the foundation is in place, the same setup builds real systems:

- Lead-gen pipelines that source, qualify, personalize, and prepare outreach for your approval
- Inbox triage and follow-up tracking
- Research agents that gather, summarize, and recommend
- Reporting and weekly status systems
- CRM cleanup and data workflows
- Content operations

The point is not to make you technical. The point is the opposite: the technical layer carries more of the manual work so you spend your time on judgment, relationships, and the calls only you can make.

## Two ways forward

**Do it yourself (free).** Everything you need is in this repo. Follow `setup/install.md`, fill in `CLAUDE.md`, and adapt the example skills and agents to your business.

**Have it built for you.** If you want the outcome but not the setup time, I build full AI operator systems for operators and teams. Book a call at **https://tamaraashworth.com/start** (free 15-minute discovery, or a paid 60-minute strategy session).

Built by Tamara Ashworth. I run a portfolio of businesses on this exact setup, and this is the starting point I give the people I work with.
