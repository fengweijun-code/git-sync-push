---
name: git-sync-push
description: >-
  Summarizes and optionally displays all Git changes in full, then runs git add,
  commit, and push after the user confirms the commit message and target branch.
  ONLY load when the user explicitly invokes /git-sync-push or names this skill
  directly; never auto-trigger during normal conversation.
license: MIT
---
# Git Sync & Push Workflow

> **Guardrails**:
> - No `git add`, `git commit`, or `git push` until confirmed (leave staging index untouched on cancel); never `--force`; never print raw secrets.
> - If asked to go back or revise an earlier decision before Step 5, jump back with zero Git writes.
> - Use the host's interactive choice tool (e.g., `ask_question`, `AskUserQuestion`) for prompts; otherwise present numbered chat options and wait for reply.
> - Match user language by priority: (1) current message, (2) dominant language of user's prior turns (ignoring pasted code/logs), (3) English.

## Step 1: Inspect & Summarize (Output directly)
1. **Abort on abnormal state**: Stop and ask the user to resolve first if there are unmerged conflicts, an active `merge`/`rebase`/`cherry-pick`/`revert`, or a detached `HEAD`.
2. **Route by status** (`git status -sb` & `git remote -v`):
   - No changes and no unpushed commits (or no remote) → Inform user everything is up to date (or local-only) and exit.
   - No changes, only unpushed commits (remote exists) → List them (short hash + subject) and **jump to Step 4**.
   - New changes and unpushed commits → List pending commits in the summary and note they will be pushed together.
3. **Pre-screen secrets**: Check modified/untracked files for secrets (`.env*`, API keys/tokens, private keys). If found, warn with file path/location only (never raw values) and confirm exclusion or abort before staging.
4. **Output summary**: State **current branch** (and remote status) at the top, group changed files by Added / Modified / Deleted (separating staged vs. unstaged if both exist), and summarize core changes.

## Step 2: Optional Full Diff
Ask whether to display all changes in full:
- **No**: Proceed to Step 3.
- **Yes**: Show all changes grouped by file (never truncate/fold code diffs; redact flagged secrets; wrap output containing backtick fences like `.md` in 4+ backticks or `~~~~`), then proceed to Step 3:
  - **Modified**: Full `git diff HEAD` (if no commits yet, use `git diff --cached` and full text of new files).
  - **Untracked**: Full text of each new text file.
  - **`.ipynb`**: Strip `execution_count`/metadata noise; show code and Markdown changes cell by cell (or note if only outputs/metadata changed).
  - **Lockfiles / Generated** (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): Path + `git diff --stat` only, unless full output is requested.
  - **Deleted / Binary**: Path and status only.

## Step 3: Commit Message
Draft a clear English Conventional Commits message in a code block and ask how to proceed:
- **Confirm (Recommended)** → Proceed to Step 4.
- **Modify** → Revise per feedback and **re-confirm**.
- **Write manually** → Wait for user's text; unless cancelled, use verbatim (do not alter) and proceed to Step 4.
- **Cancel** → Abort with zero Git writes.

## Step 4: Target Branch & Scope
Check `git branch -a` and `git remote -v`, briefly list existing branches, then confirm destination (if no remote, recommend option 3 or ask for a remote URL; if partial staged changes coexist with unstaged/untracked files, also confirm **staged only** vs. **stage all**):
1. **Push to `<remote>/<current-branch>` (Recommended if remote exists)** → Step 5.
2. **Switch / create branch and push** → Match the user's branch name against existing branches: if matched, checkout (warn on conflicts) → Step 5; if explicitly requested as new, run `git checkout -b <name>` → Step 5; if unmatched and not explicitly new, prompt once to **create `<name>`**, **switch to a similar branch**, or **re-enter/cancel**.
3. **Commit locally only** → Step 5 (skip push).
4. **Cancel** → Abort with zero Git writes.

## Step 5: Execute & Verify
*(If pushing existing local commits only, start at item 3.)*
1. **Stage**: Exclude any flagged secrets. Skip `git add` if committing staged only; otherwise run `git add -A` (excluding flagged secrets).
2. **Commit**: Single-line → `git commit -m "<subject>"`; multi-line → write UTF-8 (no BOM) temp file, run `git commit -F <temp-file> --cleanup=verbatim`, then delete it.
3. **Push** *(skip if local-only)*: Push to confirmed branch (`git push -u <remote> <target-branch>` if no upstream). On failure, report that **local commit succeeded (include Commit ID; no re-commit needed) while only push failed and why**, then ask how to proceed.
4. **Report**: Verify via `git status` and `git log -n 1 --oneline`; concisely report Commit ID, message, target branch, and sync status.
