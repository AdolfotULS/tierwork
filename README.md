# tierwork

A Claude Code skill that takes a coding request to a checked result. You say what you want and how you will know it is done; the model decides how to do it, and the result is reviewed against what you agreed.

It is written for Claude Opus 5.6 and Sonnet 5.6, following Anthropic's documentation (see [Design](#design)).

## The three phases

1. **Understand.** It writes an agreement: the goal, a check for each thing you asked for, and the limits. It fills it from your request, the issues and the code. If the goal or a check is still not clear, it asks you once, with a proposed answer for each question. If it is clear, it starts without asking.
2. **Do.** It chooses the approach, works on its own branch and fixes the bugs it finds along the way.
3. **Review.** The minimum is the agreement: every check is run on the final version, and none can be dropped or softened to make it pass. Then it goes further: the repo's tests, and an independent review that also looks for other defects.

A good request says both things: `/tierwork Add a CSV export to the orders page. It is done when the file opens in Excel with the same rows as the table.`

## Usage

| Command | What it does |
|---|---|
| `/tierwork <request>` | One or a few changes. Asks before merging. |
| `/tierwork AUTO: <issues or goal>` | Also opens PRs, **merges and deploys** without asking. It decides the details and tells you at the end. |
| `/tierwork ADJUST PR #n: <changes>` | Applies changes to an existing PR. |
| `/tierwork AUDIT` | Read-only audit of the repo. Offers to fix the defects at the end. |
| `/tierwork RESUME` | Picks up interrupted work from its real state. |

It only runs when you invoke it, and it respects the limits you write: with "open no PRs" it opens and merges none.

**Eco mode.** Add `--eco` to any command to use fewer tokens: no subagents except the reviewer, and no optional improvements. The agreement, bugs and tests do not change.

**If you will be away,** say so and until when: `/tierwork AUTO: <goal>. I am away until 09:00, do not ask me anything.` It takes the answers it would have proposed and records them in `PLAN.md`.

## What it asks for

| Step | Normal | `AUTO` |
|---|---|---|
| Goal or verification not clear | Asks once, at the start | Asks once, at the start |
| How to do it | Decides | Decides |
| Push and PR | If you or the repo ask for it | Does it |
| Merge, normal deployment, needed dependencies, migrations in development or without data loss | Asks | Does it |
| Unrecoverable deletion, secrets and accounts, production outside the normal deployment, money, messages to third parties, installing tools on your computer, bypassing a repo protection | Asks | Asks |

The exact rules are in [SKILL.md](skills/tierwork/SKILL.md).

## The reviewer

There is one agent, `tierwork-checker`. It did not write the change, it has no editing tools, and it receives the agreement and the diff. It uses Sonnet, or Opus at high effort for high-risk changes.

The rest of the work is done by your session, with the model and effort you chose. Opus at medium effort is the recommended start (`/model`, `/effort`). It uses Claude Code's own subagents only for independent parts or bulk work.

## Lessons

Reusable lessons from mistakes are kept in `~/.claude/tierwork/lessons.md`, on your machine. You can edit or delete that file.

## Design

| Decision | Source |
|---|---|
| Define what success is before starting, and give the model a way to verify it | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) |
| State the finish condition from the start and have a separate model check it | [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) |
| Work alone by default. Subagents only for independent parts and bulk work | [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Raise the effort before changing the model | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) |
| Short updates, fewer check-ins, clear rules for what needs a yes | [Prompting Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) |
| `SKILL.md` stays under 5,000 tokens, the part Claude Code keeps after compacting a conversation | [Skills in Claude Code](https://code.claude.com/docs/en/skills) |

## Installation

Requires Claude Code 2.1.292 or later.

The commands replace any files of the same name in `~/.claude/agents` and `~/.claude/skills/tierwork`.

```bash
git clone https://github.com/AdolfotULS/tierwork.git
cd tierwork
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/tierwork ~/.claude/skills/
cp agents/*.md ~/.claude/agents/
```

PowerShell:

```powershell
git clone https://github.com/AdolfotULS/tierwork.git
cd tierwork
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse -Force skills\tierwork "$HOME\.claude\skills\"
Copy-Item -Force agents\*.md "$HOME\.claude\agents\"
```

Then start a new Claude Code session.

If you had an earlier version, delete `haiku-worker.md`, `sonnet-worker.md` and `opus-worker.md` from `~/.claude/agents`: they are no longer used.

## Companion skills

tierwork calls these skills by name. They are separate projects and are not included here. If one is missing, it says so once and does that part by hand.

`ponytail`, `ponytail-review`, `ponytail-audit`, `impeccable`, `accessibility`, `playwright-cli`, `supabase-db-architect`

It also uses the `graphify` CLI when the repo has a `graphify-out/` folder, and the `gh` CLI for issues and PRs.

## License

[MIT](LICENSE)
