# tierwork — commands

The rules in [SKILL.md](SKILL.md) (authority, skills, models, escalation, review, STOP, NEVER) apply to all of them.

## AUTO: [issues or goal]

Phases in order, autonomous except on STOP, through merge and deployment.

### Phase 1 — Read and plan

1. Read the issues and the applicable repo documents, including its task plan if there is one.
2. Identify dependencies. Resolve first those included in the request; temporarily skip issues blocked by external dependencies. Completed external coordination does not equal a satisfied technical requirement.
3. Create or update `PLAN.md`, 15 lines at most per issue: cause, scope, files, solution, steps, tests, verifiable criteria, risks, skills, H/S/O model, dependencies.
4. Order by dependencies and useful parallelism. The coordinator approves the plan; do not ask the user for approval except on STOP.

### Phase 2 — Implement

Per issue:

1. Choose the H/S/O model and a responsible subagent when worthwhile.
2. Own branch and worktree, using the repo's format; verify isolation.
3. Reproduce the failure before fixing it when viable; failing test first when applicable.
4. Code with the skills loaded (SKILL.md, section 3). Fix the root cause with the simplest and safest solution.
5. Verify criteria. Run the repo's pipeline (tests, lint, build and whatever it requires). Record real results.

- Do not touch files outside the scope without justification. Do not widen the scope for optional improvements: list them.
- At most 3 independent issues in parallel without a browser. With a browser, sequential if they share a port, session or resources.
- Investigate unexpected modifications before overwriting.

### Phase 3 — Incidental findings

- Confirmed, small, safe and related: fix on the same branch, with a test if applicable, revalidate and list it in the PR.
- Broad, independent, sensitive or risky: look for an equivalent issue; if there is none, create it with the repo's template. Do not inflate the PR.
- Not confirmable: record it as `[Bug] to verify` with the available evidence. Cosmetic suggestions are not bugs: they go to Findings.
- Few open issues at a time: group related items before creating another.

### Phase 4 — Escalate

With evidence (SKILL.md, *Escalation*). The coordinator decides: reassign the model, solve it directly, rethink the scope, consult a skill or mark it BLOCKED. Continue with the independent issues.

### Phase 5 — Review

Mandatory according to SKILL.md, *Review*: `ponytail-review` by an agent other than the one that coded; for high risk, additionally `review` in report-only mode. Priority: functional defects, regressions, security, data integrity, unmet criteria, accessibility, performance, maintainability. Revalidate every change made after the review.

### Phase 6 — Deliver

Per issue:

1. Check branch and worktree; review the final diff; exclude temporary artifacts and secrets.
2. Verify criteria. Commit using the repo's convention. Push your own branch.
3. Published PR, never a draft, following the repo's template and conventions, with: summary, criteria, tests, evidence, incidental findings, `shortcut:` comments (and old `ponytail:` ones) touched by the diff, pending items. No mention of agents, models, skills or AI tools.
4. `Closes #n` with every criterion verified as working. If something missing can be done, do it; `Refs #n` only if what is missing depends on a third party or a STOP, and list it.
5. Update assignment, labels, Project and documentation as the repo requires.

### Phase 7 — Checks

Query `gh pr checks`; if they are pending, wait for them to finish within a reasonable limit (`gh pr checks --watch` in the background). If the repo has no active CI, the local pipeline is the check: record it in the PR. If it fails because of your own changes: diagnose, fix once, publish, revalidate, query again. Record passed, failed, pending and external failures. Querying is not passing. No unlimited cycles.

### Phase 8 — Merge and deployment

Merge each issue as soon as it is ready, without waiting for the others, unless the repo reserves merging for someone else.

1. Conditions: own PR, verified criteria, zero *Must fix*, passed checks (or local pipeline if there is no CI), no conflicts and branch up to date with the base.
2. Merge with the repo's method. Keep the branch if the client may still reject the change.
3. Deploy only with the repo's normal procedure. If it requires unauthorized migrations, dependencies or manual changes in production: STOP before the merge, so `main` is not left half done.
4. Test the deployment end to end and check that the issue was closed. If it fails: report immediately and propose the rollback.
5. Update the branches still open with the base and repeat their tests before merging them.

### Phase 9 — Report

Result with evidence; links to PRs, verifications and blockers. Do not paste full subagent reports.

## ADJUST PR #n: [changes]

Reconstruct the real state: issue, branch, worktree, diff, comments, checks, pending items. Reuse the branch and worktree only if they belong to the flow. Choose the model by current complexity, risk and history, not by the initial classification. Implement, verify, review, publish and report. Merge: ask first.

## AUDIT

**Read-only:** do not modify code, files, dependencies, configuration, data, issues or PRs.

`ponytail-audit`, plus skills from the table if the area calls for them. Haiku for focused exploration, Sonnet for moderate analysis, Opus for architecture, risk and synthesis. Do not hand out identical audits to several models.

Evaluate duplication, complexity, unnecessary abstractions, reuse, accessibility, interface, performance, SEO, quality and security. Separate confirmed defects, potential risks and optional improvements. Order by impact, with file, evidence, benefit, risk and required verification. Hypotheses are not defects.

## RESUME

Reconstruct the state from `PLAN.md`, issues, branches, worktrees, PRs, checks and evidence. Identify completed, pending, blocked and invalidated phases, models used and previous escalations. Do not repeat valid work or duplicate issues, branches or PRs. Reevaluate the model only if complexity, risk or circumstances change. It keeps the original command's permissions: merge without asking only if that was `AUTO`.

## Progress

One line at each phase change and on blockers: issue, phase, current action, agent. If it needs the user, the exact decision. No percentages or redundant messages.

## Final answer

In the chat's language, with these headings:

- **What was done:** changes and reasons, including bugs fixed and improvements made in passing.
- **Findings:** what was found and not applied, with impact and fix. Omit only if there are none.
- **Status:** finished, partial or blocked, with the exact cause. Separate verified from pending. Close with a line "Agents: task → agent (model)", only in the chat; if nothing was delegated, say so.
- **What I need from you:** decisions or actions. Omit if there are none.

In `AUTO` and `RESUME`, inside Status:

| Issue | Agent | Status | PR | Tests | Checks | Merge | Deployment |
|---|---|---|---|---|---|---|---|

Only supported information. Cost or tokens only if there is observed data.
