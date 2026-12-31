# tierwork — commands

The rules in [SKILL.md](SKILL.md) (authority, skills, models, escalation, review, findings, lessons, STOP, NEVER) apply to all of them. With `--eco`, the table in SKILL.md, section 6, prevails over these phases.

## AUTO: [issues or goal]

Phases in order, through merge and deployment, without asking how to proceed (SKILL.md, section 7, *AUTO decides*). If the request limits a phase (for example "no PRs" or "do not merge"), skip only what it names and complete the rest.

### Phase 1 — Read and plan

1. Read the issues and the applicable repo documents, including its task plan if there is one.
2. Identify dependencies. Resolve first those included in the request; temporarily skip issues blocked by external dependencies. Completed external coordination does not equal a satisfied technical requirement.
3. Create or update `PLAN.md`. It opens with the command as the user wrote it, including `--eco`, limits and end time. Then, 15 lines at most per issue: cause, scope, files, solution, steps, tests, verifiable criteria, risks, skills, H/S/O model, dependencies.
4. Decide which parts deserve their own worker and which go together (SKILL.md, *Parallel work*), and order them in waves: wave 1 is everything that depends on nothing, and so on. Write the waves in `PLAN.md`. The coordinator approves the plan; do not ask the user for approval.

### Phase 2 — Implement

Launch the workers of a wave in one message, up to the limit, and supervise them while they run (SKILL.md, *Supervision*). A part of a later wave starts as soon as what it needs is ready, without waiting for the rest of its wave. Per part:

1. Choose the H/S/O model and delegate to a responsible subagent; the coordinator codes only what is trivial.
2. Own branch and worktree, using the repo's format; verify isolation. The parts of one issue are joined in the issue's branch, for a single PR.
3. Reproduce the failure before fixing it when viable; failing test first when applicable.
4. Code with the skills loaded (SKILL.md, section 3). Fix the root cause with the simplest and safest solution.
5. Verify criteria. Run the repo's pipeline (tests, lint, build and whatever it requires). Record real results.

- Do not touch files outside the scope without justification. A confirmed bug is justification: Phase 3.
- Investigate unexpected modifications before overwriting.

### Phase 3 — Incidental findings

Resolve them according to SKILL.md, section 5. In addition:

- Fixed on the same branch: revalidate and mention it in the PR.
- Large, independent or sensitive: it joins this run as one more item, with its own branch, PR and phases 2 to 8. Reuse an equivalent issue if there is one; create one only if the repo requires it, and close it in this same run.
- Cosmetic suggestions are not bugs: apply them if trivial, otherwise discard them.

### Phase 4 — Escalate

With evidence (SKILL.md, *Escalation*). The coordinator decides: reassign the model, rethink the scope, solve it directly if `opus-worker` could not and the session runs on Opus or higher, consult a skill or mark it BLOCKED. Continue with the independent issues.

### Phase 5 — Review

Mandatory according to SKILL.md, *Review*: the coordinator reviews every delivery with `ponytail-review` and sends the defects back to whoever wrote it; for high risk, an independent `opus-worker` reviews too. The coordinator gives the final approval. Priority: functional defects, regressions, security, data integrity, unmet criteria, accessibility, performance, maintainability. Repeat the review loop until a round is clean; every later change goes through it again.

### Phase 6 — Deliver

Per issue:

1. Check branch and worktree; review the final diff; exclude temporary artifacts and secrets.
2. Verify criteria. Commit using the repo's convention. Push your own branch.
3. Published PR, never a draft, following the repo's template and conventions, with: summary, criteria, tests, evidence, incidental findings, `shortcut:` comments (and old `ponytail:` ones) touched by the diff, pending items. No mention of agents, models, skills or AI tools.
4. `Closes #n` with every criterion verified as working. If something missing can be done, do it; `Refs #n` only if what is missing depends on a third party or a STOP, and list it.
5. Update assignment, labels, Project and documentation as the repo requires.

### Phase 7 — Checks

Query `gh pr checks`; if they are pending, wait for them to finish within a reasonable limit (`gh pr checks --watch` in the background). If the repo has no active CI, the local pipeline is the check: record it in the PR. If it fails because of your own changes: diagnose, fix, publish, revalidate and query again, with the attempt limits in *Escalation*. Record passed, failed, pending and external failures. Querying is not passing. No unlimited cycles.

### Phase 8 — Merge and deployment

Merge each issue as soon as it is ready, without waiting for the others, unless the repo reserves merging for someone else.

1. Conditions: own PR, verified criteria, zero *Must fix*, passed checks (or local pipeline if there is no CI), no conflicts and branch up to date with the base. If deploying requires a step that still needs the user (SKILL.md, *AUTO decides*): STOP before the merge, so `main` is not left half done.
2. Merge with the repo's method. Keep the branch if the client may still reject the change.
3. Deploy only with the repo's normal procedure.
4. Test the deployment end to end and check that the issue was closed. If it fails: fix it if the cause is clear and the fix is quick; otherwise roll back with the repo's normal procedure. Report it either way.
5. Update the branches still open with the base and repeat their tests before merging them.

### Before closing

Finishing the plan is not a reason to stop. Go through this list, do whatever it turns up and start it again. Close only when a full pass finds nothing, or when the user's end time arrives:

1. Every item of the request and of `PLAN.md` is done, or blocked by a cause you can name: a STOP, a denied permission, a prohibition from the user, a defect that exhausted the review loop, missing credentials or content, or a third party. "It takes long", "it is minor" and "it is a known limit" are not causes, nor are those listed in SKILL.md, section 5.
2. Draft the final answer and reread it. Every problem, limit, risk or manual step in it that you are allowed to fix is work: do it now instead of reporting it.
3. No permitted step or decision is left as a question (SKILL.md, *AUTO decides*). If the request or `AUTO` authorizes it (commit, PR, merge, deployment), do it, unless the permission system denied it (SKILL.md, section 7). If the user forbade it, do not offer it as a closing question: say in *Status* that it was left out as requested.
4. If the user gave an end time and there is time left, review the finished work again with a different focus each time: edge cases, concurrency, security, performance, missing tests. Fix what is confirmed. If a full pass over all of them finds nothing, close and say so. With `--eco`, a single pass.

### Phase 9 — Report

Result with evidence; links to PRs, verifications and blockers. Do not paste full subagent reports.

Before reporting, record new lessons and check that no finding is left unresolved (SKILL.md, section 5).

## ADJUST PR #n: [changes]

Reconstruct the real state: issue, branch, worktree, diff, comments, checks, pending items. Reuse the branch and worktree only if they belong to the flow. Choose the model by current complexity, risk and history, not by the initial classification. Implement, verify, review, publish and report. Merge: ask first.

## AUDIT

**Read-only:** do not modify code, files, dependencies, configuration, data, issues or PRs.

`ponytail-audit`, plus skills from the table if the area calls for them. Haiku for focused exploration, Sonnet for moderate analysis, Opus for architecture, risk and synthesis. If the repo is large, split it by area and launch the areas together; do not hand out identical audits to several models.

Evaluate duplication, complexity, unnecessary abstractions, reuse, accessibility, interface, performance, SEO, quality and security. Separate confirmed defects, potential risks and optional improvements. Order by impact, with file, evidence, benefit, risk and required verification. Hypotheses are not defects.

It is the only command that does not fix what it finds. Close by asking whether to fix all the confirmed defects now; on a yes, continue with the `AUTO` phases, without merge or deployment unless the user authorizes them.

## RESUME

Reconstruct the state from `PLAN.md`, issues, branches, worktrees, PRs, checks and evidence. Identify completed, pending, blocked and invalidated phases, models used and previous escalations. Do not repeat valid work or duplicate issues, branches or PRs. Reevaluate the model only if complexity, risk or circumstances change. It keeps the original command's permissions and limits: merge without asking only if that was `AUTO` and the user did not forbid it. If the original command cannot be established, ask before merging. If that was `AUTO`, *Before closing* applies too.

## Progress

One line at each phase change and on blockers: issue, phase, current action, agent. If it needs the user, the exact decision. No percentages or redundant messages.

## Final answer

In the chat's language, with these headings:

- **What was done:** changes and reasons, including bugs fixed and improvements made in passing.
- **Findings:** each problem found and how it was resolved. Decisions taken without asking go here too, with how to revert them. Only those waiting for a decision from the user (already asked, or recorded in an unattended run) may remain open, with impact, recommended fix and the exact reason it could not be done. No separate "known limits" list. Omit only if there are none.
- **Status:** finished, partial or blocked, with the exact cause. Separate verified from pending. Close with a line "Agents: task → agent (model)", saying which ran together and why any independent part did not, only in the chat; if nothing was delegated, say so.
- **What I need from you:** decisions or actions, starting with the open findings. Omit if there are none. In `AUTO`, only what *AUTO decides* leaves to the user, and tests that only the user can do.

In `AUTO` and `RESUME`, inside Status:

| Issue | Agent | Status | PR | Tests | Checks | Merge | Deployment |
|---|---|---|---|---|---|---|---|

Only supported information. Cost or tokens only if there is observed data.
