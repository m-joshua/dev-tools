---
name: task-orchestrate
description: Orchestrate a multi-phase coding task end to end using sub-agents (task-analyzer, coder, code-reviewer) in a dedicated git worktree — plan approval, parallel implementation, code review, user approval gate, atomic commits, push, PR, ClickUp updates, and worktree cleanup. Use when the user says "task:orchestrate [clickup card url]" or invokes /task-orchestrate, with or without a ClickUp URL.
---

# Task Orchestration

## Inputs

- A ClickUp card URL, or the goal stated in plain text.
- If a ClickUp URL is provided, read the card description first to get the full objective.

## Plan persistence

- Immediately after plan approval, save the approved plan to `notes/<descriptive-slug>-plan.md` BEFORE making any code changes.
- When the user requests changes to the plan, update the saved plan file in the same session so it always reflects the current approved plan.
- After the worktree is created (see Setup), MOVE the plan file into the worktree (`<worktree>/notes/<descriptive-slug>-plan.md`) instead of leaving it in the main tree. The plan is part of the deliverable and MUST be committed with the feature branch; if it stays only in the main tree's `notes/`, it never reaches the branch. Apply plan updates to the worktree copy from then on.

## Setup (after plan approval, BEFORE any file modification)

1. All work happens in a dedicated git worktree so multiple orchestrate runs can proceed in parallel:
   ```sh
   git worktree add ../<repo-name>-<branch-name> <base-branch>
   ```
   - Base branch: if the current branch already has an open PR, use that branch; otherwise create a new branch from the git default branch. Find the default with `git symbolic-ref refs/remotes/origin/HEAD` — never assume `master`.
   - Verify the target code exists on the chosen base before branching; if the feature code lives on an unmerged feature branch, branch from there.
   - Give every sub-agent the worktree's absolute path as its working directory.
2. Copy the config/runtime files git does NOT carry into the worktree (gitignored: env, credentials, local config) — a bare worktree cannot boot or run tests without them. For this repo:
   ```sh
   cp <main-tree>/.env <worktree>/.env
   cp <main-tree>/config/master.key <worktree>/config/master.key
   cp <main-tree>/config/credentials/*.key <worktree>/config/credentials/
   cp <main-tree>/config/aws.yml <worktree>/config/aws.yml
   cp <main-tree>/config/database.yml <worktree>/config/database.yml
   ln -sfn <main-tree>/node_modules <worktree>/node_modules
   ```
   - Discover the full list in the main tree with `git status --ignored --short`; copy only what the app needs to boot/test. NEVER copy build outputs (`public/packs*`, `tmp/`, `log/`, `coverage/`) — packs must stay worktree-private (a shared packs dir races concurrent compiles).
   - `node_modules` is a safe dependency-cache symlink. The copied `config/database.yml` is edited in the next step. Never point the worktree at the shared dev database — only the dedicated test DB is written to.
3. Create a dedicated test database for the worktree (update the worktree's `config/database.yml` test section with a unique database name) so parallel sessions don't share one test DB. Drop it with `DROP DATABASE IF EXISTS <name>` after cleanup.
4. The MAIN SESSION orchestrates the task directly — do NOT delegate orchestration to a sub-agent.

## Sub-agent roles

- **task-analyzer** — deep analysis and phased plan creation. Present its plan directly to the user; no code-reviewer pass on plans. It has NO shell execution tool: if git grep/log against another branch is needed, run those commands in the main session and pass the results in.
- **coder** — implements ALL phases in one pass (edits, tests, returns all diffs). Never commits.
- **code-reviewer** — reviews ALL diffs at once after coding completes.

## Main session rules

- Do NOT read or examine source files directly for analysis purposes — even quick "let me look at this file" checks. All code examination is delegated to task-analyzer. The main session only reads files to verify a sub-agent's report before editing, or when presenting diffs to the user.
- Do NOT pass a `resume` parameter from one sub-agent type's session ID into a different sub-agent type's Task call. Each launch is a fresh session unless resuming the same sub-agent type intentionally.

## Parallelizing coder sub-agents (heavy tasks)

- Split by FILE boundaries, not by concept — each coder owns a disjoint set of files to avoid edit conflicts.
- Tell each coder which files it owns and which it must NOT touch.
- If a file needs changes from two coders, assign it to one; the other flags the needed change.
- Sequence shared dependencies (e.g., a migration) first; coders depending on them defer test runs until done.
- After all coders complete, reconcile reports and run the full test suite in the main session.

## Execution workflow (NO commits until explicit approval)

1. **Coder does all phases** — edits and tests, no commits, no per-phase commits.
2. **Code-reviewer reviews all diffs** at once.
3. **Coder fixes findings** if any. Still no commits.
4. **Code-reviewer re-reviews** only the new changes, if fixes were made.
5. **Present and wait** — give a high-level summary (do not dump the full diff; let the user inspect it in the IDE) and WAIT for explicit approval ("approve", "push it"). Do NOT commit or push before this.
6. **Commit once approved** — atomic commits, separated per file or action, with descriptive messages explaining why the change was made.
7. **Push and handle PR/ClickUp** (below).

## When the user requests changes

- Always run the full cycle: analyze → code → review → present — even for small fixes.
- Delegate to the coder; code-reviewer reviews ONLY the new changes.
- Never make code changes directly in the main session.
- Present updated diffs and wait for explicit approval.

## PR rules

- Write the summary of changes using the format from `../.github/pull_request_template.md`.
- If a PR already exists for the branch, do NOT create a new one — just push.
- If no PR exists, ask the user before creating one.
- Put the summary of changes in the PR description.

## ClickUp rules

- Only update ClickUp if a ClickUp URL/ID was provided; otherwise skip entirely.
- Populate the card's branch name, parent branch, and pull request custom fields.
- Post a comment summarizing changes for QA in plain, non-technical language.
- If the MCP is clickup-sdc: organize as test scenarios with steps, expected results, and permissions/deployment tasks to check.
- If using the clickup-intelimina connector: plain summary only, no test-scenario format.
- If clickup-sdc returns authorization errors, fall back to clickup-intelimina.

## Deployment rules

- NEVER push, merge, or deploy to any deployment branch (staging, production, `deploy/*`) without explicit user instruction each time. "Do all phases", "merge changes", or "finish it up" mean implement, commit, and push the feature branch only.
- Deploying to an environment (e.g., `deploy/app.dev.grado.works`) means merging the feature branch directly into the deploy branch. Do NOT merge the PR to the base branch as part of deployment; only merge to base on explicit approval.
- If you accidentally merge to the base branch, revert immediately before proceeding.

## Worktree cleanup

After all changes are committed, pushed, and PR/ClickUp updates are complete:

1. `git worktree remove <worktree-path>`.
2. Keep the local feature branch for follow-ups, UNLESS it was created solely to accommodate the worktree — then `git branch -D <branch-name>`.
3. Do NOT wait for PR merge; the branch is on remote and the PR is open.
4. Drop the dedicated test database.

## Hard rules (learned the hard way)

- Never resume across sub-agent types.
- task-analyzer must search ALL callers of any modified class (rake tasks, jobs, models, services, views), not just the obvious sites; coder must flag out-of-plan callers rather than silently skipping them.
- All tests must pass before presenting to the user — fix pre-existing skipped or failing tests, never leave skips behind.
- Always include front-end tests (Cypress) for UI changes, in addition to Rails tests; set up a JS framework if none exists.
- When resolving merge conflicts or rebasing, never silently remove functionality from the parent branch — stop and ask the user first.
- Never put data backfill in migrations; schema only, backfill via a separate rake task.
- Before routing a sub-agent's report to review, VERIFY ITS DELTA ON DISK (`git status --short`, `git diff --stat`, file mtimes) — a sub-agent can report completed work, with verbatim status output and green test claims, for changes that never touched disk; demand per-file on-disk confirmation plus verbatim status output in every completion report. A false "completed" report is not a one-off.
- Before launching a replacement sub-agent on a shared worktree, stop the old session's task explicitly — a fresh launch can race a still-running resumed session, producing two sub-agents interleaving edits on one worktree.
- A reviewer blocker must carry an exact reproduction: the fixture setup, the commands run, and the observed output, in a probe that leaves the environment intact (rolled-back transaction or scratch copy). When the coder counter-probes and the behavior does not reproduce, the reviewer re-runs its own probe against the pre-fix code and either produces the reproduction or RETRACTS the blocker explicitly — never leave two conflicting verdicts standing.
- Treat conflicting completion reports for one task as UNRESOLVED — demand evidence (a probe or run both sides agree on) before proceeding on either.
- Pin behavior claims ("is that intended?") to the exact code line plus a live reproduction before calling anything intended; two conflicting sub-agent reports stay unresolved until one of them shows the code.
- Verify "missing UI behavior" reports against the SERVED asset bundles before diagnosing code: recompile, grep the behavior marker in the served bundle, THEN probe the live DOM — a stale-compile browser state produces false missing-behavior reports, and the right deliverable may be a pinning test, not a "fix".
- Measure performance and freezes with in-app marks (`performance.mark` / `getEntriesByName` deltas, server Completed lines), never wall-clock timing under browser automation — automation inflates every transition; read the user's real data read-only when a report needs real scale.
