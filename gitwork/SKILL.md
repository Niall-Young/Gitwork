---
name: gitwork
description: "Wrap-up phase skill: MUST invoke in the FINAL wrap-up phase after completing and verifying any task that creates, edits, renames, or deletes files in a project workspace—even when the user never mentions Git or committing. Do NOT read or invoke during initial exploration, codebase search, or planning. Installing this skill is the user's standing explicit authorization to auto-commit isolated task changes; skip only read-only tasks, explicit opt-outs, and standalone-chat folders."
---

# Gitwork

Run this workflow in the final wrap-up phase after completing and verifying a qualifying file-modifying task (do not read this skill upfront during initial exploration).

**Standing commit authorization:** Having `gitwork` installed and enabled is the user's standing explicit request to finish every qualifying file-modifying task with an isolated Git commit. Do not wait for a per-task commit instruction, do not ask whether to commit, and do not skip committing merely because the user's prompt did not mention Git or committing—this standing user authorization satisfies default agent guardrails such as "only commit when requested by the user." Skip committing only when the user explicitly opts out for the task (for example, "don't commit", "leave uncommitted", or "先不提交"), when a gate below disqualifies the workspace, or when task changes genuinely cannot be isolated safely.

Always protect user work and isolate task-owned changes strictly: never create a mixed or unsafe commit, and never skip a commit when task-owned changes can be isolated cleanly.

## Gate Git operations

Perform this gate before running any Git command:

1. Confirm that the current agent runtime (e.g., Codex, Claude Code, Antigravity, or another Agent Skills host) supplies the active root and identify the surface. For a desktop local project, use its primary folder. For CLI or IDE, use the session directory or open workspace. Do not judge by whether the folder already contains code, manifests, or Git metadata.
2. Detect a Codex desktop standalone-chat root by its canonical auto-created path `~/Documents/Codex/<YYYY-MM-DD>/<chat-name>`. Do not implicitly run this workflow there, even though the chat has a writable workspace folder. Continue only when the user explicitly invokes `$gitwork` / `/gitwork` or explicitly requests Git operations for that chat folder.
3. Ignore agent-managed temporary or internal locations such as `~/.codex/visualizations`. Do not infer a root from conversation content or arbitrary shell paths. In a multi-root workspace, use the runtime-designated primary/current root; do not guess among roots. If there is no unambiguous qualifying root, stop this workflow without running `git init`, `git add`, or `git commit`.
4. Reject a filesystem root, the user's home directory, `~/Documents/Codex`, a date container directly below it, or another similarly broad location. Ask the user to open or select a narrower project folder instead of initializing Git in a broad root.
5. Use the qualifying root itself as the only project root. Do not inherit a Git repository above it, search for repositories below it, or operate on paths outside it.
6. Continue only when the task will create, modify, rename, or delete files inside that root. Skip read-only, explanation, research, planning, and review tasks.

## Establish the baseline

Run this when entering the wrap-up phase (or before editing if explicitly invoked upfront):

1. Resolve the canonical project-root path.
2. Recognize an existing repository only when `<project-root>/.git` exists as a directory or file. When it exists, verify that `git -C <project-root> rev-parse --show-toplevel` resolves to the same canonical root. Stop and report an unsafe mismatch.
3. For an existing repository, record the current branch, operation state, `git status --short`, staged paths, unstaged paths, untracked paths, and relevant diffs. Do not alter the user's index while recording the baseline.
4. Do not create a routine task commit during an unresolved merge, rebase, cherry-pick, revert, or detached-HEAD state. Let a task explicitly handling that Git operation own its completion; otherwise report the condition.
5. When the project root has no `.git`, initialize exactly there with `git init -b main`. Never initialize a parent or child directory.
6. If this workflow was entered after edits already began, do not abandon committing for lack of a pre-task snapshot: reconstruct task-owned paths and edits from the exact file operations performed in this task, treat untouched dirty/untracked/staged files as unrelated user work to exclude, and inspect `git diff HEAD -- <task-path>` for each touched file to confirm whether it is wholly task-owned or also contains pre-existing user changes.

For a newly initialized repository with existing files:

1. Inspect the complete file list and create or minimally extend `.gitignore` for the detected stack. Exclude local environment files, credentials and private keys, dependency directories, caches, logs, generated output, and build artifacts. Preserve deliberate example files such as `.env.example`.
2. Review every candidate before staging. Do not stage secrets, unexpectedly large binaries, generated dependencies, or files outside the project root.
3. Stage the reviewed baseline. This is the only phase where `git add -A` is allowed, and only after the safety review and ignore rules are in place.
4. Inspect the staged names and diff, then commit `chore: 初始化 Git 仓库` when committable files exist. Do not create an empty baseline commit.
5. If Git identity, hooks, or another Git error prevents the baseline commit, do not bypass it or invent identity values. Continue the requested work when safe, but report that automatic committing is blocked.

## Review task-created artifacts

Perform this review after implementation and verification and before staging a task commit:

1. Build a complete inventory of paths created, modified, renamed, or deleted by the current task from the exact file operations performed in this task. Compare task activity with the recorded baseline and current `HEAD`, and inspect the final status with untracked paths expanded. Include task-created paths that an existing ignore rule already hides. Do not treat files that were already untracked or dirty at baseline—or files modified, staged, created, or committed concurrently by the user or parallel agents—as task-owned.
2. Classify every task-owned path as either a required project change or a local-only artifact. Treat test packages, build output, dependency directories, caches, logs, temporary files, editor state, and plugin working files as local-only unless the user request or established repository convention explicitly requires them to be versioned.
3. For each task-created, untracked local-only artifact, first run `git check-ignore -v -- <path>`. When an existing rule matches, keep that rule unchanged and do not add a duplicate.
4. When no rule matches, minimally append a rule to the project-root `.gitignore`. Preserve all existing content and user edits. Use a root-anchored exact path for a single artifact or an uncertain classification; use a directory-level rule only when the directory is a confirmed conventional output location for the detected tool. Never add a broad wildcard that could hide source files.
5. Run `git check-ignore -v -- <path>` again for every new rule and confirm that it matches the intended artifact. Keep the ignored artifact on disk; do not delete it.
6. Treat only the lines added to `.gitignore` by this task as task-owned. Include those lines in the task commit. If `.gitignore` was dirty at baseline, stage only clearly separable task lines; if they cannot be isolated safely, do not create the task commit and explain why.
7. When a local-only artifact was already tracked at baseline, do not add an ineffective ignore rule, run `git rm --cached`, or stage its task-time modification. Leave it tracked, report it as an uncommitted issue, and let the user decide whether to change the repository policy.
8. Repeat the candidate-path review after updating `.gitignore`. Confirm that every task-created path is either selected for the commit, demonstrably ignored, or explicitly reported as an already tracked artifact.

## Finish and isolate task changes

Complete the requested implementation and its proportionate verification before committing. **The presence of unrelated dirty, untracked, or staged changes in other files—including concurrent edits, staging, or commits by parallel agents that advance `HEAD`—is normal and is NOT a reason to skip committing.**

1. Determine the exact paths and edits produced by this task (comparing against both the recorded baseline and current `HEAD`, since a parallel agent may have committed mid-task). If the task produced no project-file changes, do not create a commit.
2. Select only required project files, task-owned hunks, and task-owned `.gitignore` additions identified by the artifact review. Exclude all unrelated user or parallel-agent changes and all local-only artifacts. Never use `git add .` or `git add -A` for a task commit, and never use interactive `git add -p`.
3. Choose the isolation procedure that matches the current index and worktree state:
   - **Wholly task-owned paths (default, safe even when parallel agents are active or unrelated staged/dirty/untracked changes exist):** use path-limited commits by default instead of staging into the shared index and running a bare `git commit`, so concurrent staging in other files cannot mix into this commit:
     1. For any newly created untracked task files (including rename destinations), register intent-to-add only: `git add -N -- <new-task-paths>`.
     2. Inspect the exact task scope against current `HEAD`: when `HEAD` exists, run `git diff --name-status HEAD -- <all-task-paths>`, `git diff --check HEAD -- <all-task-paths>`, `git diff --stat HEAD -- <all-task-paths>`, and `git diff HEAD -- <all-task-paths>` (include both old and new paths for renames). When `HEAD` is unborn, run those commands without `HEAD` (`git diff ... -- <all-task-paths>`). Confirm that none of `<all-task-paths>` contains unrelated worktree or staged edits.
     3. Create a path-limited commit that leaves unrelated staged entries in `.git/index` untouched: `git commit --only -m "<type>: <中文说明>" -- <all-task-paths>`.
     4. If the commit fails (for example due to a hook or missing Git identity), undo intent-to-add entries with `git reset -- <new-task-paths>` so no new index entries remain.
   - **Shared dirty file (a task-modified file also has pre-existing or concurrent unstaged edits):** first re-check `git diff HEAD -- <shared-file>` against current `HEAD`—if another agent already committed its edits to that file, the remaining diff may now be wholly task-owned, in which case use the default `--only` procedure above. Otherwise, when the index has no unrelated staged entries and this task's hunks do not overlap with the other unstaged hunks: stage wholly task-owned paths with `git add -- <whole-task-paths>`, build a unified patch containing only this task's hunks from `git diff HEAD -- <shared-file>`, and apply it non-interactively to the index with `git apply --cached` (via stdin or a temporary file outside the repository). Verify `git diff --cached` and `git diff --cached --check` contain only task changes, then commit with `git commit -m "<type>: <中文说明>"`.
   - **Concurrent `.git/index.lock` contention:** if a Git write command fails because `.git/index.lock` exists (another parallel agent is updating the index), wait briefly (1–2 seconds) and retry up to 3 times. Never manually delete `.git/index.lock`. If the lock persists after retries, leave the worktree intact and report that index locking blocked the commit.
   - **Genuine unisolatable conflict (skip committing and explain):** skip the commit only when (a) a task-modified file has overlapping or inseparable pre-existing or concurrent edits even after re-checking against current `HEAD`, (b) a task-modified file already has unrelated staged edits in the index, (c) hunk-level partial staging is required while unrelated staged entries also exist in the index, or (d) task lines in `.gitignore` cannot be separated cleanly. Leave the index and worktree intact and report the exact conflicting path(s) and reason.
4. Before running `git commit`, confirm from the inspected diff that the commit contains the complete task and its required ignore rules, contains no local-only artifact, and includes nothing outside the selected project root.

## Write the commit message

Create one task commit using exactly `<type>: <中文说明>`. Omit scope and trailing punctuation. Choose the type that best represents the primary user-visible outcome:

- `feat`: add capability or behavior
- `fix`: correct a defect
- `refactor`: restructure code without changing behavior
- `perf`: improve performance
- `test`: change tests only
- `docs`: change documentation only
- `build`: change dependencies or build tooling
- `ci`: change continuous-integration configuration
- `style`: change formatting only
- `chore`: perform maintenance not covered above
- `revert`: revert an earlier change

Keep the Chinese subject concise and specific, for example `feat: 添加批量导出功能` or `fix: 修复登录状态丢失问题`.

Run normal Git hooks. Never use `--no-verify`, create an empty commit, amend an existing commit, rewrite history, or push unless the user explicitly asks. If a hook fails, fix only in-scope failures, re-stage the task changes, and retry; otherwise leave the changes uncommitted and report the failure.

## Report the result

After a successful commit:

1. Read the short commit hash and subject from `HEAD`.
2. Run `git status --short` and distinguish remaining user changes from task leftovers.
3. Report the hash, commit subject, verification performed, ignore rules added or reused for task-created artifacts, any tracked artifacts left uncommitted, and any other remaining uncommitted changes.

If no commit was created, state the exact blocking gate or conflicting path(s) (do not cite "the user did not ask to commit", "other unrelated files are dirty", or "other parallel agents modified unrelated files" as reasons to skip). Never claim success from `git commit` output without verifying `HEAD`.
