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

> **Global Guardrails**: Never run `git add`, `git commit`, or `git push` before the user completes the required confirmations (leave the staging index untouched on cancellation). Never print raw secret values in any step. Never force-push (`--force`). For every confirmation prompt, use the host agent's interactive question/choice tool when available (e.g., `ask_question`, `AskUserQuestion`); otherwise present numbered options in chat and wait for the user's reply. Match the user's language by priority: (1) language of the current message if specified, (2) dominant language of the user's prior messages in this conversation (ignoring pasted code/logs), (3) English if unclear.

## Step 1: Inspect & Summarize Changes (Output directly without asking)
1. **Abort on abnormal state**: If there are unmerged conflicts, an in-progress `merge`, `rebase`, `cherry-pick`, or `revert`, or a detached `HEAD`, stop immediately and ask the user to resolve the state first.
2. **Route by repository status** (check `git status -sb` and `git remote -v`):
   - No file changes and no unpushed local commits (or no remote configured) → Inform the user everything is up to date (or committed locally with no remote) and exit.
   - No file changes, only unpushed local commits (with a remote configured) → List the unpushed commits (short hash and subject) and **jump directly to Step 4** (confirm and push only).
   - Both new file changes and unpushed local commits → List those pending local commits in the summary and note they will be published together with this push.
3. **Pre-screen secrets**: Screen modified/untracked files and content for potential secrets (`.env*`, API keys/tokens, private keys). If found, warn prominently with file path and location only (never echo plaintext secrets), and confirm exclusion or abort before staging.
4. **Output summary**: State the **current branch** (and whether a remote is configured) prominently at the top, list changed files grouped by Added / Modified / Deleted, and summarize the core changes. If partial staged changes coexist with unstaged/untracked files, list staged vs. unstaged items separately.

## Step 2: Ask Whether to Display Full Changes
Ask the user whether to display all changes in full:
- **No**: Proceed to Step 3.
- **Yes**: Display all changes grouped by file (never truncate or fold code diffs with ellipses; redact any secrets flagged in Step 1; when output contains backtick code fences such as `.md` files, wrap it in a longer outer fence—e.g., 4+ backticks or `~~~~`—so inner fences do not break rendering), then immediately proceed to Step 3:
  - **Modified**: Output full `diff` blocks based on `git diff HEAD` (if the repository has no commits yet, use `git diff --cached` and full text of new files instead).
  - **Untracked**: Output the complete text content of each new text file.
  - **`.ipynb` notebooks**: Filter out `execution_count` and metadata noise; show full code and Markdown changes cell by cell. If only execution outputs or metadata changed with no code/Markdown changes, state that only outputs/metadata were updated.
  - **Lockfiles / Generated files** (e.g., `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): Show file path and line-change summary (`git diff --stat`) by default instead of dumping full content; expand only if the user explicitly asks.
  - **Deleted / Binary files**: List file path and status only; do not print deleted file bodies or binary data.

## Step 3: Determine Commit Message
Draft a clear English Conventional Commits message based on the changes, display it in a code block, and ask the user how to proceed:
- **Confirm (Recommended)** → Use the draft and proceed to Step 4.
- **Modify** → Revise per user feedback and **re-confirm with the user**.
- **Write manually** → Wait for the user's text; unless they cancel, use their exact text verbatim (do not alter) and proceed to Step 4.
- **Cancel** → Abort workflow with zero Git writes.

## Step 4: Confirm Target Branch & Scope
Check `git branch` and `git remote -v`, then ask the user to confirm the destination (if no remote is configured, recommend option 3 or ask for a remote URL; if partial staged changes coexist with unstaged/untracked files, also confirm whether to commit **staged changes only** or **stage all changes**):
1. **Push to current branch `<remote>/<current-branch>` (Recommended when remote exists)** → Proceed to Step 5.
2. **Switch to existing branch / create new branch before pushing** → Switch to the user-specified branch (warn first on checkout conflicts) or run `git checkout -b <new-branch>`, then proceed to Step 5.
3. **Commit locally only, skip push** → Proceed to Step 5 (skip push).
4. **Cancel** → Abort workflow with zero Git writes.

## Step 5: Execute & Verify
*(If routed from Step 1 as "push existing local commits only", skip directly to item 3.)*
1. **Stage**: Confirm any flagged secrets are excluded. If committing **staged changes only**, skip `git add`; otherwise run `git add -A` (excluding any flagged secrets).
2. **Commit**: For single-line messages, run `git commit -m "<subject>"`; for multi-line messages, write UTF-8 (no BOM) to a temporary file, run `git commit -F <temp-file> --cleanup=verbatim`, and delete the temporary file afterward.
3. **Push** (skip if user chose "Commit locally only"): Push to the confirmed target branch (use `git push -u <remote> <target-branch>` if no upstream is set). If push fails, explicitly report that **the local commit succeeded (include Commit ID; no re-commit needed) while only the remote push failed and why**, then ask how to proceed.
4. **Report**: Verify with `git status` and `git log -n 1 --oneline`, then concisely report the Commit ID, commit message, target branch, and sync status.
