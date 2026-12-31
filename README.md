# tierwork

A Claude Code skill that turns the main session into a coordinator. It delegates each piece of work to Haiku, Sonnet or Opus according to complexity, risk and cost, reviews what they deliver, sends the defects back until the result is clean, fixes the bugs it finds along the way instead of leaving them for later, and stops before risky operations.

## Usage

| Command | What it does |
|---|---|
| `/tierwork <request>` | Implements, reviews, fixes what it finds and tests one or a few changes. Asks before merging. |
| `/tierwork AUTO: <issues or goal>` | Plans, implements, reviews, opens PRs, **merges and deploys** without asking. When in doubt it takes the best option and tells you at the end. |
| `/tierwork ADJUST PR #n: <changes>` | Applies changes to an existing PR. |
| `/tierwork AUDIT` | Read-only audit of the repo. Offers to fix the defects at the end. |
| `/tierwork RESUME` | Picks up interrupted work from its real state. |

### Unattended runs

Say in the request that you will be away, and until when: `/tierwork AUTO: <goal>. I am away until 09:00, do not ask me anything.` It then records its decisions in `PLAN.md`, leaves blocked items with a recommendation, and uses the remaining time to review the finished work again.

`AUTO` respects the limits you write. If you say "open no PRs", it will not open or merge any.

### Eco mode

Add `--eco` to any command to use fewer tokens, for example `/tierwork --eco <request>`.

| | Normal | `--eco` |
|---|---|---|
| Bugs in the code being touched | Fixed | Fixed |
| Large or unrelated bugs | Fixed in the same run | Asks right away whether to fix them (`AUTO` fixes them) |
| Review rounds | Up to 5 | Up to 2, then asks (`AUTO` continues up to 5) |
| Optional improvements | Applied if the benefit is concrete | Skipped |
| High-risk changes | Full review | Full review |

The coordinator uses your session's model, which the skill cannot change. To save more, switch the session to Sonnet before starting; Opus is still used for high-risk work.

### When it stops

It only runs when you invoke it. Deleting data, migrations, dependency changes, secrets and production changes outside the normal deployment stop the affected issue until you decide.

With `AUTO` it stops for less: it decides doubts, approaches, needed dependencies, and migrations in development or without data loss in the normal deployment. It still leaves to you unrecoverable deletions, secrets, production outside the normal deployment, money, messages to third parties, credentials, denied permissions and any approval you ask for in the request. It finishes everything else first and asks about those together at the end.

The full list is in [SKILL.md](skills/tierwork/SKILL.md).

## How it works

1. Your session (Opus recommended) is the coordinator: it plans the work and uses several subagents at once only when that finishes sooner or better than one (usually 2 or 3, at most 5; 2 with `--eco`).
2. The subagents write the code, each in the cheapest model that can do it well. The coordinator checks their real changes while they work and corrects the course early.
3. The coordinator reads the real diff of each delivery and checks the tests.
4. Defects go back to the subagent that wrote the code, or to a stronger one if it fails.
5. The coordinator gives the final approval. High-risk changes also get a second review by an independent Opus.

The coordinator codes only trivial changes, and another agent reviews them if they contain logic.

## Findings and lessons

- **Bugs are fixed in the same run**, even if the current change did not cause them. Large ones get their own branch. If a fix needs your decision, it asks right away; with `AUTO` it chooses the best fix itself.
- **Review is a loop:** review, fix, test and review again until a round is clean, up to 5 rounds (2 with `--eco`).
- **It learns from its mistakes:** reusable lessons are kept in `~/.claude/tierwork/lessons.md`, on your machine, and read on every run. You can edit or delete that file.

## Tiers

| Tier | Agent | For |
|---|---|---|
| H | `haiku-worker` | Searches, mechanical changes, small low-risk fixes |
| S | `sonnet-worker` | Regular implementation, bounded refactors, integrations |
| O | `opus-worker` | Architecture, security, unclear root causes, critical review |

## Installation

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

tierwork calls these skills by name. They are separate projects and are not included here. If one is missing, the coordinator says so once and applies its criteria by hand.

`ponytail`, `ponytail-review`, `ponytail-audit`, `review`, `impeccable`, `accessibility`, `playwright-cli`, `supabase-db-architect`

It also uses the `graphify` CLI when the repo has a `graphify-out/` folder, and the `gh` CLI for issues and PRs.

## License

[MIT](LICENSE)
