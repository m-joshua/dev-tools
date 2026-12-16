---
name: task-orchestrate
description: Orchestrate a coding task through plan approval, isolated Git worktree, implementation, review, final approval, commit, push, PR, optional ClickUp updates, and cleanup. Use when the user says "task:orchestrate", runs /task-orchestrate, or loads @task-orchestrate, with a task description or a ClickUp card URL.
---

# Task Orchestration

Orchestrate from the main OpenCode session. Use `task-analyzer` for code analysis and planning, `coder` for implementation, and `code-reviewer` for review. Never substitute an unrelated agent or hand off orchestration.

## Inputs and planning

1. Accept a plain-text task goal or a ClickUp task URL/ID. Both `/task-orchestrate <ClickUp task URL>` and `task:orchestrate <ClickUp task URL>` work, including with additional instructions. If no goal or task reference is given, ask for one. If given a ClickUp task reference, resolve it and read the full description as described below before launching `task-analyzer`.
2. Record the original checkout's absolute path and current branch. Check whether the current branch already has an open PR. Resolve the Git default branch with `git symbolic-ref refs/remotes/origin/HEAD`; never assume `master`. If the chosen base is not checked out, pass relevant Git output from that ref to the analyzer, or use explicit `git show`, `git grep`, or `git log` reads at its request. The analyzer has no shell. Confirm with it that the target code exists on the proposed base; use the unmerged feature branch containing the target code when the default branch lacks it.
3. Launch `task-analyzer` in the planning location. Give it the task, project path, candidate base, and relevant Git evidence. Delegate source examination to the analyzer. The main session may read source to verify reports or present changes.
4. Present the analyzer's phased plan directly to the user, without a plan review from `code-reviewer`. Include test coverage and any domain terms to document. Wait for explicit plan approval before creating the worktree or changing files. If the user requests a revision within the already approved scope, run analysis, present the revised plan, and proceed directly to implementation without another plan approval. If the revision expands scope or changes the objective, get explicit approval for the revised plan; update its saved copy if one already exists.

## Read a ClickUp task

1. For an `app.clickup.com` task URL, extract the task ID from `/t/<task-id>`, `/t/<workspace-id>/<task-id>`, or `/<workspace-id>/t/<task-id>`. Ignore query strings and fragments, and pass the numeric workspace ID when present. Accept native IDs and custom IDs such as `DEV-1234`. Chat and list links are not task links; ask for a task link or ID if the URL doesn't identify a task.
2. Discover `clickup_get_task` in the `clickup-sdc` namespace using Code Mode `search`, then call `tools["clickup-sdc"].clickup_get_task` through `execute` with `task_id`, `workspace_id` if known, and `include: ["description"]`. If `clickup-sdc` is unavailable, fails authorization, or cannot find the card, try the same lookup on `clickup-intelimina` using its advertised tool signature. If neither can read the card, report the blocker and ask for the task description before planning. Do not fetch the private task page directly or treat an unreadable URL as a plain-text goal.
3. Retain the connector, canonical task ID, task name, URL, list ID, and workspace ID if known. Give the full description and the user's additional instructions to `task-analyzer`. Refer to the task as an inline Markdown link using its name.

## Worktree setup after plan approval

1. Use a unique sibling worktree so runs can proceed in parallel. For a new feature branch, use `git worktree add -b <branch> <worktree-path> <base-ref>`, with a branch name like `feature/<slug>`, `bugfix/<slug>`, `enhancement/<slug>`, or `deprecation/<slug>`.
2. If the current branch already has an open PR, reuse it unless the user explicitly requests a new branch. If that branch is checked out elsewhere, use `git worktree add --detach <worktree-path> <starting-commit>` at its verified tip and record the target branch. Do not change the original checkout. Verify the absolute worktree path and starting commit or branch before editing.
3. Save the approved plan immediately to `<worktree-path>/notes/<descriptive-slug>-plan.md` before making implementation changes. Save it only in the worktree, keep it current after any approved revision, and include it in the feature commits.
4. Move the parent OpenCode session to the worktree using `tools.opencode.session.move` through Code Mode. It takes effect at the next safe boundary; verify the new location before spawning agents. The `subagent` tool has no working-directory argument: fresh child sessions inherit the parent's location. Provide the absolute worktree path and expected Git ref in each prompt, and require children to verify both before acting.
5. Identify runtime prerequisites using `git status --ignored --short` in the original checkout and project instructions. Copy only ignored local files the app needs to boot or test. For the Rails app this may include `.env`, `config/master.key`, `config/credentials/*.key`, `config/aws.yml`, and `config/database.yml`. Copy local credentials only when needed, keep them ignored, and do not disclose values. A project-compatible `node_modules` cache may be symlinked; keep build outputs such as `public/packs*`, `tmp/`, `log/`, and `coverage/` worktree-local.
6. For database-backed tests, configure a uniquely named test database in the worktree's private configuration before any task connects. Ensure the effective test configuration and any parallel-worker databases are isolated from shared databases. Run each full-suite attempt against a freshly initialized isolated test database; nontransactional tests can leave records that cause misleading failures on reruns. Run setup against the test environment only and record the exact databases created by this run for later cleanup.

## OpenCode subagent handoffs

- Launch by exact agent ID using `subagent` with `agent`, `description`, and `prompt`. Each new child has fresh context; provide the relevant task, constraints, approved plan path, Git base or review checkpoint, and absolute worktree path. An analyzer launched before setup stays in its original location; launch a fresh one from the worktree for later worktree analysis.
- Use the child reports delivered by OpenCode to sequence work. All children run in the background. Keep track of each `sessionID` and its role. Pass `sessionID` only to intentionally continue the same role in the same location; never pass one role's ID to another role.
- Before replacing a child that might still be editing, interrupt the old child and confirm it has stopped. If needed, use OpenCode's `POST /api/session/{sessionID}/interrupt` via `opencode api`. Never run overlapping editors on a shared file or start a replacement while its predecessor can still write.

## Implementation and review

1. Delegate all approved phases to `coder` in one implementation pass. Coders edit and test, never commit or push. For a heavy task, split across coders only by disjoint file ownership. Tell each coder what it may touch; give shared files to a single owner, and complete shared prerequisites before dependent tests run.
2. Require per-file on-disk confirmation, verbatim `git status --short` and `git diff --stat`, and real test/lint results. Independently verify the delta from the worktree, including untracked files, before routing the work to review. Reconcile all coder reports and run the full suite. Fix failures or skips within approved scope; surface and get approval for unrelated fixes or report blockers before proceeding. If a failure reproduces on the unchanged base and the intended behavior is confirmed, a test-only fix may be included in the same PR with explicit scope approval. Review it separately and keep it in its own commit. Include Cypress coverage for UI changes as well as Rails tests where applicable.
3. Delegate a single review of all changes to `code-reviewer`, including test results and untracked files. If it reports findings, use `coder` to fix them. Verify the fix on disk and have `code-reviewer` review only the delta since the last reviewed version. Repeat until resolved.
4. If the user requests changes, run analysis → coding → review again, even for small fixes. The main session does not implement changes. For revisions within approved scope, present the revised plan and proceed without another plan approval. For scope-expanding or objective-changing revisions, update the plan and request approval before implementation. Review the new delta and renew final approval for the reviewed changes.
5. Present a high-level summary, test results, review outcome, and worktree path so the user can inspect the changes. Wait for explicit final approval of the reviewed changes (for example, "approve" or "push it") before committing or pushing. Plan approval does not approve commits. If the reviewed changes have since changed, review the delta and renew final approval.

## Commit, push, PR, and ClickUp

- Before staging, classify every changed file by logical action, phase, and surface. Never stage or commit all changes as one bulk commit when multiple logical actions exist.
- After explicit final approval, automatically create atomic commits by file or action, including the saved plan. Use descriptive ASCII commit messages explaining why, with no double quotes, backticks, dollar signs, or hash characters. Never commit directly to the default branch. The coder still never commits or pushes.
- Before each commit, verify `git diff --cached --name-only` contains only that action and its directly coupled tests, docs, or plan files. After each commit, verify `git show --stat` and `git status`.
- If an unpushed bulk commit is accidentally made, split it before presenting or pushing. Never rewrite published history.
- Push only to the approved feature branch after explicit final approval. For an existing PR branch worked on from a detached worktree, verify the target still matches the recorded starting point or that the push is a safe fast-forward, then push `HEAD` to the explicit PR head ref and remote. Never force-push. Report that the original local checkout was not advanced.
- Immediately before every push, fetch the target remote ref and re-check the planned update against the fetched tip. If the remote advanced, integrate it safely in a disposable worktree, rerun the required validation, and retry; never force-push to resolve remote drift. Use `--force-with-lease` only when the user explicitly approved replacing a published branch and the lease is based on a freshly fetched ref.
- Format the PR summary using the repository's pull request template (`.github/pull_request_template.md`, or a shared `../.github/pull_request_template.md` if applicable). Check for an existing PR for the target branch. If it exists, automatically push the commits after final approval; do not create a duplicate. If no PR exists, require explicit user approval before creating it and use the summary for its description.
- Only update ClickUp if a task URL or ID was given. After the automatically approved feature-branch push and any permitted PR action, use the connector that read the task and its canonical ID without requesting separate approval. Discover the branch name, parent branch, and pull request custom field IDs with `clickup_get_custom_fields` for the task's list (include parent scopes if needed). Use `clickup_update_task` with `custom_fields` to set the matching fields together; omit the PR field if there is no PR URL. Post plain-language QA notes with `clickup_create_comment` (`entity_type: "task"`, `entity_id` set to the canonical task ID). Discover tools and verify their signatures through Code Mode before calling them.
- With `clickup-sdc`, organize QA notes as test scenarios with steps, expected results, and relevant permission or deployment checks. With `clickup-intelimina`, post a plain summary. If `clickup-sdc` returns an authorization error during updates, confirm the same task on `clickup-intelimina` before retrying only the failed operations. Report any blocked updates.
- Merging a PR, or merging or pushing into any deployment branch (`deploy/*`, staging, or production), always requires explicit user approval naming the target branch for this run. Deployment means merging the feature branch into that deploy branch, without merging the PR into the default branch. Stop and ask if a merge or rebase would discard functionality; do not silently resolve such conflicts.
- Before any deployment-branch merge, inspect the target checkout. If it is dirty, conflicted, or already used for unrelated work, do not alter it: fetch the target ref and perform the merge in a disposable worktree. Re-fetch the target immediately before pushing the merge result, integrate any new commits safely, rerun merge validation, and only then push.

## Cleanup

After final approval, automatically clean up once commits, the approved feature-branch push, any permitted PR action, and ClickUp actions are settled; do not wait for a PR merge or ask for separate cleanup approval. Confirm there are no active children or servers using the worktree and no uncommitted user work. Move the parent session back to the original checkout and wait for the move to take effect before removing the worktree with `git worktree remove <worktree-path>`. If removal is blocked, identify the files; remove only confirmed artifacts from this run or ask before any forced removal. Keep the feature branch for follow-ups. Remove a disposable local branch only when confirmed and its commits are safely published. Drop only the exact test database(s) created for this worktree, after verifying their ownership.

## Workflow improvement follow-up

At the end of every completed orchestration workflow, report improvements separately under:

- **Improvements encountered during the workflow** — concrete friction, drift, or failure modes observed, with a proposed process change.
- **User-suggested improvements** — the user's wording or idea, with a proposed improved version.

Do not modify this skill, repository workflow files, or project instructions from that report automatically. Ask for explicit user approval before applying any workflow improvement. Once approved, apply only the approved changes and report what was updated.

### Recorded workflow improvements

- **Assess existing backfill tooling during planning.** When a task mentions
  historical correction, verify both whether a rake task exists and whether
  its lookup semantics are safe for the requested history (for example,
  current associations versus event-time evidence). Record whether it is
  in-scope, read-only, or explicitly deferred before implementation.
- **Standardize full-suite validation environments.** Have the coder and
  reviewer use the same credentials-free boot command, isolated test
  database, and relevant environment overrides for full-suite attempts. If
  either run differs or fails during boot, report it as an environment
  discrepancy and reconcile it before calling validation independently
  reproduced.
- **Verify worktree dependencies before testing.** Before running tests from
  any worktree, verify that required Ruby gems, Node/Yarn dependencies,
  frontend build artifacts, credentials, and database configuration are
  present in that worktree. Install or copy only the approved ignored
  prerequisites, then record the exact setup command and distinguish
  dependency/setup failures from application test failures.
- **Validate ClickUp field updates before writing.** After discovering custom
  fields, use the returned IDs exactly, update branch/parent/PR fields in one
  request, and re-read the task to verify the saved values. Do not retry a
  partially failed request that may have posted a comment or changed fields
  without first checking the task state.
- **Re-check the original checkout at cleanup.** Record its branch and status
  before worktree creation and compare them again after moving the parent
  session back. Treat branch changes or new dirty files as external user
  work, leave them untouched, and report the drift.
- **Distinguish rebases from integration merges.** A candidate can contain the
  target base as a merge parent and still not be rebased onto it. For a
  requested rebase, verify the intended base is on the first-parent path,
  inspect merge count and ancestry, compare the final tree to the reviewed
  candidate, and record the range-diff before implementation changes are
  accepted.
- **Validate fresh prerequisite environments with real dependency edges.**
  A clean OS image must include Git when the application bundle has Git-sourced
  gems; checking only Ruby, Node, and package-manager versions misses this
  failure. Exercise an empty private Bundler cache and a local Git-backed gem
  fixture.
- **Bind generated tool launchers to executable identity, not only versions.**
  Two installations can report the same Ruby and Bundler versions while using
  different filesystems and gem sets. Key user-owned Bundler launchers by the
  canonical Ruby executable path (or its stable digest), and test switching
  between same-version Rubies without mutating the first shell's launcher.
- **Keep validation environment parity explicit.** Test harness overrides such
  as `BUNDLE_FROZEN` can prevent an intentional sabotage fixture from reaching
  the failure under test. Reproduce both the normal suite environment and the
  exact fixture environment, and distinguish harness failures from application
  failures.
- **Inventory disposable resources from observed state before cleanup.** Compare
  the recorded database list with the actual run-prefixed schemas, add any
  databases created by later reruns to the inventory, verify ownership, then
  drop only that exact prefix. Apply the same ownership check to labeled
  containers and temporary worktrees.

## Evidence and project rules

- Search all callers of a modified class or method, including rake tasks, jobs, models, services, and views. Report out-of-plan callers. Document new domain terms with key classes and usage sites in the project's domain dictionary, or in project `AGENTS.md` if there is no dictionary, as part of the reviewed change.
- Keep data backfills out of schema migrations; use a separate rake task.
- A runtime blocker needs an exact reproduction: fixture, command, and observed output from a transaction that rolls back or an isolated scratch copy. If the coder's probe disagrees, have the reviewer rerun the probe against the pre-fix code and reproduce or explicitly retract the blocker. Treat conflicting reports as unresolved until both agree on the evidence.
- Cite code and a live reproduction for claims about intended runtime behavior. For missing UI behavior, recompile, check the served bundle for the relevant marker, then probe the live DOM. For performance or freezing, use in-app marks (`performance.mark` / `getEntriesByName`) and server completion timings rather than browser automation wall-clock measurements. Use real user data only through read-only access when scale is needed.
