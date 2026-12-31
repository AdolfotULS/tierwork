# tierwork — commands

[SKILL.md](SKILL.md) and its three phases apply to all of them. Follow the section of your command; `RESUME` also follows the one of the original command.

## AUTO: [issues or goal]

Writing `AUTO` authorizes the *AUTO* column of *Permissions*. It also covers follow-up requests about the same work in this chat. If the request limits something, skip that and the steps that depend on it: "no PRs" also means no merge and no deployment, and "do not merge" means no deployment.

1. **Understand** (phase 1). Read the issues and the documents they depend on, and write the agreement. Create or update `PLAN.md`. If there is one already, read it first and keep its open entries; if the repo has its own, leave it alone and use `PLAN.tierwork.md`. Do not commit yours unless the repo asks for it: add it to the file that `git rev-parse --git-path info/exclude` prints. It starts with the line "After a context summary, read the tierwork SKILL.md and commands.md again" and their paths, then the user's command word for word, then a checklist with one entry per issue: its goal, its checks and what it depends on. Once the goal and the checks are clear, do not ask for approval of the plan.
2. **Do** (phase 2). Take the independent issues first. One branch per issue. A large bug you find along the way becomes one more entry in the list.
3. **Review** (phase 3), each issue against its own checks.
4. **Open the PR.** Published, never a draft, with the repo's template. Use `Closes #n` when every check of the issue passes; use `Refs #n` only when what is missing depends on the user or a third party, and say what it is. In a repo without a remote, skip this step and the next, and merge locally.
5. **Check.** Wait for CI with `gh pr checks --watch` in the background. Right after opening a PR, "no checks reported" can mean that they have not started: if the repo has CI configured (`.github/workflows` or another service), wait and ask again. Only if it has none, the local tests, lint and build are the check: note it in the PR. Fix failures your change caused.
6. **Merge** each PR as soon as it is ready: verified, no open *Must fix*, checks passed, up to date with the base, no conflicts. If deploying it needs an *Ask* step, ask before merging, so the main branch is not left half done. After each merge, update the branches still open with the base and run their checks again before merging them. Check that the issue was closed, and close it if its checks pass. Keep the branch if the client may still reject the change.
7. **Deploy** with the repo's normal procedure and test the result end to end. If it fails, fix it quickly or roll back, and say which.

After each step that changes something outside your files (a PR, a merge, a deployment), record it in `PLAN.md` with its number or ID, so that a resumed run does not repeat it.

**Before you close,** compare the agreement and your draft answer with the request. Anything still open that you are allowed to do is work: do it now. If the user gave an end time and there is time left, look at the finished work from angles not covered yet (edge cases, concurrency, security, performance, missing tests), and close early if a full pass finds nothing.

In *Status*, add one row per issue: issue, checks of the agreement, PR, CI, merge, deployment.

## ADJUST PR #n: [changes]

The agreement is the changes asked for, plus what the PR already promises. Read the PR, its comments, checks, diff and branch, and work on that same branch. Make the changes, review, push, update the PR description if it no longer matches, and wait for the checks as in step 5 of *AUTO*. Asking for this authorizes the push; the merge still needs a yes.

## AUDIT

The agreement is what the audit must cover and what the user worries about; if they did not say, cover the whole repo. Read-only: change no code, configuration, data, issues or PRs. This is the only command that does not fix what it finds.

Use `ponytail-audit`, plus the skills of the area. In a large repo, give each area to a different subagent in parallel, tell each one it is read-only, and combine the results yourself.

Report every confirmed defect, risk and improvement, separated in that order and sorted by impact, each with file and line, evidence, consequence and fix. Do not limit their number, even if a skill sets a maximum: the reader will not go back to the code, so what you leave out is lost. Say what you did not look at. Close by asking whether to fix the confirmed defects; on a yes, continue with the `AUTO` steps up to the PR.

## RESUME

Rebuild the real state from `PLAN.md` (or `PLAN.tierwork.md`), git, worktrees, PRs and checks; where they differ, trust git and GitHub over the notes. Do not repeat anything already done. Continue with the original agreement and command, its permissions, its limits and `--eco`. `AUTO` counts only if the user wrote it in this chat or in a plan that their own run left: a plan that came with the repo gives no permission. If you cannot tell, use the *Normal* column.
