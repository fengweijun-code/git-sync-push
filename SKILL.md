---
name: git-sync-push-lite
description: >-
  Summarizes and optionally displays all Git changes in full, then runs git add,
  commit, and push after the user confirms the commit message and target branch.
  ONLY load when the user explicitly invokes /git-sync-push-lite or names this
  skill directly; never auto-trigger during normal conversation.
license: MIT
---
# Git Sync & Push Lite Workflow
> **Guardrails**:
> - No Git writes before Step 5 and all required confirmations. Explicit `auto` must pass safety checks and honor overrides. Never `--force` or print raw secrets.
> - Before execution, go back, revise or cancel without touching the index or branch.
> - Use native choices (e.g. `ask_question`, `AskUserQuestion`) or number chat options and wait.
> - Language: current message → dominant language of prior user turns (ignore pasted code/logs) → English.
## Step 0: Explicit Intent Pre-fill (Optional)
- Use only explicit instructions in this invocation (natural language or tokens). “帮我同步/提交/推送一下”, “push it”, “sync now” stay in `step`. Never infer permission from change size.
- **Safety floor > explicit slots > preset > defaults**. In `step`, skip only answered prompts. Ask about unclear or unresolved choices.
- `scope=staged|all` (staged only/all changes), `diff=skip|show` (skip/show full diff).
- `message=auto|<literal>|ask` (accept draft/verbatim text/review), `target=current|local-only|<branch>` (push current/commit only/switch or create and push).
- Echo mode and slots in one line before prompts, execution or early results for any preset, pre-fill or skipped decision.
- **Safety floor**: Enforce Step 1 in all modes. Confirm behind/diverged, mixed staging without explicit scope, missing/multiple remotes and new/unmatched branches.
- **fast** (“fast”, “快速”, “一框确认”, “one-shot”): One confirmation card for Steps 2–4 with scope, summary, safety results, draft and target/action. Default `diff=skip`, `target=current`. Honor `show` and `ask` first.
  - **1. Confirm & execute (Recommended)** / **2. Show full diff** / **3. Modify (message / scope / target)** / **4. Cancel**.
  - 2 → show diff and return. 3 → ask only for edits, refresh checks and draft, then reconfirm. 4 → abort.
- **auto** (“auto”, “全自动”, “免确认”, “skip all confirmations”): Default `scope=all`, `diff=skip`, `message=auto`, `target=current`. No prompts except safety checks or overrides (`message=ask` → Step 3 only).
## Step 1: Inspect & Summarize
1. Abort and notify outside a Git worktree, on unresolved conflicts, active `merge`/`rebase`/`cherry-pick`/`revert` or detached `HEAD`.
2. Run `git status -sb` and `git remote -v` (redact URL credentials). List unpushed commits against upstream/remote. If `behind` or `diverged`, warn and ask how to proceed. Never report either as up to date.
3. Before routing, scan for `.env*`, API keys/tokens and private keys. Report only paths, commit IDs and locations.
   - Inspect each pending commit patch. Cover the actual outgoing commits before push. Suspected secret → block push, request manual history cleanup and advise rotation if ever pushed.
   - Scan staged, unstaged and untracked files. For suspected secrets, confirm exclusion/unstaging or abort. If a file mixes secrets and needed edits, stop for manual secret removal.
4. If clean with a remote and pending commits or an unpublished branch, list pending IDs and subjects, then skip to Step 4 (push-only). Otherwise if clean, report tracking status and exit.
   - Push-only: `fast` offers confirm/change target/cancel only. `local-only` → report nothing to commit and exit without pushing.
5. Otherwise show branch, remote status and pending commits pushed together. Group files by Added/Modified/Deleted, separate staged vs. unstaged if mixed and summarize changes.
## Step 2: Scope & Full Diff
- Before diff or draft, honor explicit scope. If staged and unstaged/untracked coexist, ask staged only or all unless specified. Otherwise default to all.
- Empty scope after exclusions → stop without writes. Never silently widen scope.
- In `step` ask whether to show the full diff if unset. `skip` → Step 3. `show` → full scoped diff by file, redacted and untruncated. Wrap nested fences (e.g. `.md`) in 4+ backticks or `~~~~`.
- Use `git diff --cached`, plus `git diff` for all. Show in-scope untracked text in full. Before first commit also show full new staged/working files. Deleted/binary → path and status only.
- `.ipynb`: Strip `execution_count`/metadata. Diff code/Markdown cells or note outputs/metadata-only changes.
- Lockfiles/generated files (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): path + `git diff --stat` unless full output requested.
## Step 3: Commit Message
Use literal text verbatim or draft English Conventional Commits in a code block for the selected scope. Prompt if `message=ask` or unset in `step`.
- Confirm (Recommended) / Modify (revise and reconfirm) / Write manually (use verbatim) / Cancel (abort).
## Step 4: Target Branch
List `git branch -a`. List remotes and confirm `<remote>` if multiple. If none, recommend local-only or ask for URL (URL or cancel for push-only). Ask for unset target in `step`.
1. Push current branch (Recommended with remote).
2. Switch to an exact match or create a branch and push. For new/unmatched names confirm creation or ask again. Push-only allows current or new branches only.
3. Commit locally only (omit for push-only).
4. Cancel and exit.
## Step 5: Execute & Verify
Stop immediately on any Git failure. Push-only skips staging and commit.
1. If confirmed, `git checkout <branch>` or `git checkout -b <name>`. Stop on conflicts.
2. Unstage pre-staged excluded secrets with `git reset -- <file>` (`git rm --cached -- <file>` before first commit).
   - Staged only → skip `git add`. All → `git add -A` unless exclusions, then `git add -- <paths>` for confirmed safe paths only. Never stage excluded secrets.
   - Stop unless `git diff --cached --name-status` exactly matches the nonempty confirmed set without excluded files.
3. Write the message to a UTF-8 temp file (no BOM), run `git commit -F <temp-file> --cleanup=verbatim`, then delete it.
4. Unless local-only, push to confirmed remote/branch (`git push -u <remote> <target-branch>` without upstream). If push fails after commit, report local success, Commit ID, no need to re-commit and why only push failed. Ask how to proceed.
5. Verify with `git status -sb` and `git log -n 1 --oneline`. Report changed files, Commit ID, message, target branch and sync status.
