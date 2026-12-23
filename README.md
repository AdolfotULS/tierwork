# tierwork

A Claude Code skill that turns the main session into a coordinator. It delegates each piece of work to Haiku, Sonnet or Opus according to complexity, risk and cost, has a different agent review every logic change, fixes the bugs it finds along the way instead of leaving them for later, and stops before risky operations.

## Usage

| Command | What it does |
|---|---|
| `/tierwork <request>` | Implements, reviews, fixes what it finds and tests one or a few changes. Asks before merging. |
| `/tierwork AUTO: <issues or goal>` | Plans, implements, reviews, opens PRs, **merges and deploys** without asking. |
| `/tierwork ADJUST PR #n: <changes>` | Applies changes to an existing PR. |
| `/tierwork AUDIT` | Read-only audit of the repo. Offers to fix the defects at the end. |
| `/tierwork RESUME` | Picks up interrupted work from its real state. |

It only runs when you invoke it. Deleting data, migrations, dependency changes, secrets and production changes outside the normal deployment stop the affected issue until you decide. The full list is in [SKILL.md](skills/tierwork/SKILL.md).

## Findings and lessons

- **Bugs are fixed in the same run**, even if the current change did not cause them. Large ones get their own branch. If a fix needs your decision, it asks right away.
- **Review is a loop:** review, fix, test and review again until a round is clean, up to 5 rounds.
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
