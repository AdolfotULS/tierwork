# tierwork

A Claude Code skill that takes a coding request to a finished, reviewed and tested result. Your session does the work and uses Haiku, Sonnet or Opus workers only where that is faster, cheaper or safer. It fixes the bugs it finds along the way and stops before steps that cannot be undone.

It is written for Claude Opus 5.6, Sonnet 5.6 and Haiku 5.5, following Anthropic's documentation (see [Design](#design)).

## Usage

| Command | What it does |
|---|---|
| `/tierwork <request>` | Implements, reviews, fixes what it finds and tests one or a few changes. Asks before merging. |
| `/tierwork AUTO: <issues or goal>` | Plans, implements, reviews, opens PRs, **merges and deploys** without asking. When in doubt it takes the best option and tells you at the end. |
| `/tierwork ADJUST PR #n: <changes>` | Applies changes to an existing PR. |
| `/tierwork AUDIT` | Read-only audit of the repo. Offers to fix the defects at the end. |
| `/tierwork RESUME` | Picks up interrupted work from its real state. |

It only runs when you invoke it, and it respects the limits you write: with "open no PRs" it opens and merges none.

**Eco mode.** Add `--eco` to any command to use fewer tokens. Sonnet and Opus workers start at low effort when tests can check the result, only the failures run again at high effort, and optional improvements are skipped. Bugs, tests and high-risk reviews do not change.

**If you will be away,** say so and until when: `/tierwork AUTO: <goal>. I am away until 09:00, do not ask me anything.` It records its questions in `PLAN.md` with a recommendation and continues with the rest.

### What it asks for

| Step | Normal | `AUTO` |
|---|---|---|
| Design decisions and doubts | Decides | Decides |
| Push and PR | If you or the repo ask for it | Does it |
| Merge, normal deployment, needed dependencies, migrations in development or without data loss | Asks | Does it |
| Unrecoverable deletion, secrets and accounts, production outside the normal deployment, money, messages to third parties, installing tools on your computer, bypassing a repo protection | Asks | Asks |

The exact rules are in [SKILL.md](skills/tierwork/SKILL.md).

## Workers

| Worker | For |
|---|---|
| `haiku-worker` | Searches, logs and mechanical edits that are easy to check |
| `sonnet-worker` | A well-defined part of the work, or the review of a normal change |
| `opus-worker` | Large parts, unknown root causes, security, and the review of high-risk changes |

All three run at medium effort. When a result fails its check, it goes back to the worker once, then runs again at high effort before a larger model is used.

Nobody approves their own code: your session reviews what the workers write, and a worker reviews what your session writes. High-risk changes are reviewed by an independent Opus.

Your session uses the model and effort you chose. Opus at medium effort is the recommended start (`/model`, `/effort`).

## Lessons

Reusable lessons from mistakes are kept in `~/.claude/tierwork/lessons.md`, on your machine. You can edit or delete that file.

## Design

| Decision | Source |
|---|---|
| Work alone by default. Delegate parallel parts and bulk work | [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Start at medium effort, and raise the effort before changing the model | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) |
| Plan first, short updates, fewer check-ins, clear rules for what needs a yes | [Prompting Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Prompting Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) |
| Sonnet: finish the task, smallest change, complete reports | [Prompting Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) |
| Haiku: do not stop early, run a real check, stay under 100,000 tokens | [Prompting Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5), [Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview) |
| `SKILL.md` stays under 5,000 tokens, the part Claude Code keeps after compacting a conversation | [Skills in Claude Code](https://code.claude.com/docs/en/skills) |

## Installation

Requires Claude Code 2.1.304 or later.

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

## Companion skills

tierwork calls these skills by name. They are separate projects and are not included here. If one is missing, it says so once and does that part by hand.

`ponytail`, `ponytail-review`, `ponytail-audit`, `impeccable`, `accessibility`, `playwright-cli`, `supabase-db-architect`

It also uses the `graphify` CLI when the repo has a `graphify-out/` folder, and the `gh` CLI for issues and PRs.

## License

[MIT](LICENSE)
