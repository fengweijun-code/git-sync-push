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
> - No Git writes (`checkout`, `reset`, `add`, `commit`, `push`) before Step 5 confirmations (leave index/branch untouched on cancel); never `--force`; never print raw secrets.
> - If asked to go back or revise an earlier decision before Step 5, jump back with zero Git writes.
> - Use the host's interactive choice tool (e.g., `ask_question`, `AskUserQuestion`) for prompts; otherwise present numbered chat options and wait for reply.
> - Match user language by priority: (1) current message, (2) dominant language of user's prior turns (ignoring pasted code/logs), (3) English.

## Step 1: Inspect & Summarize (Output directly)
1. **Abort on invalid/abnormal state**: Stop and inform the user if not inside a Git repo (`git rev-parse --is-inside-work-tree` fails), or if there are unmerged conflicts, an active `merge`/`rebase`/`cherry-pick`/`revert`, or a detached `HEAD`.
2. **Route by status** (`git status -sb` & `git remote -v`):
   - Note if local branch is `behind` or `diverged` from upstream so the user knows push may be rejected.
   - No changes and no unpushed commits (or no remote) → Inform user everything is up to date (or local-only) and exit.
   - No changes, only unpushed commits (remote exists) → List them (short hash + subject) and **jump to Step 4** *(push-only mode)*.
   - New changes and unpushed commits → List pending commits in the summary and note they will be pushed together.
3. **Pre-screen secrets**: Check **staged** (`git diff --cached`), **unstaged** (`git diff`), **untracked** (`git ls-files --others --exclude-standard`), and **unpushed commits** for secrets (`.env*`, API keys/tokens, private keys). If found, warn with file path/location only (never raw values) and require the user to confirm exclusion/unstaging or abort before Step 5.
4. **Output summary**: State **current branch** and remote status at the top, group changed files by Added / Modified / Deleted (separating staged vs. unstaged if both exist), and summarize core changes.

## Step 2: Confirm Scope (if mixed) & Optional Full Diff
- **Only if partial staged changes coexist with unstaged/untracked files**: Ask whether to commit **staged changes only** or **all changes** before showing diffs or drafting the commit message. *(Otherwise default to all changes with no extra prompt.)*
- Ask whether to display all in-scope changes in full:
  - **No**: Proceed to Step 3.
  - **Yes**: Show all in-scope changes grouped by file (never truncate/fold code diffs; redact flagged secrets; wrap output containing backtick fences like `.md` in 4+ backticks or `~~~~`), then proceed to Step 3:
    - **Modified**: Read `git diff --cached` (staged-only) or both `git diff --cached` and `git diff` (all changes; if no commits yet, include full text of new staged/working files).
    - **Untracked** *(if in scope)*: Full text of each new text file.
    - **`.ipynb`**: Strip `execution_count`/metadata noise; show code and Markdown changes cell by cell (or note if only outputs/metadata changed).
    - **Lockfiles / Generated** (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): Path + `git diff --stat` only, unless full output is requested.
    - **Deleted / Binary**: Path and status only.

## Step 3: Commit Message
Draft a clear English Conventional Commits message matching the confirmed scope in a code block and ask how to proceed:
- **Confirm (Recommended)** → Proceed to Step 4.
- **Modify** → Revise per feedback and **re-confirm**.
- **Write manually** → Wait for user's text; unless cancelled, use verbatim (do not alter) and proceed to Step 4.
- **Cancel** → Abort with zero Git writes.

## Step 4: Target Branch
Check `git branch -a` and `git remote -v`, briefly list existing branches (and remotes if multiple exist), then confirm destination *(do not run `checkout` yet; if no remote, recommend option 3 or ask for a remote URL; if multiple remotes exist, confirm `<remote>`)*:
1. **Push to `<remote>/<current-branch>` (Recommended if remote exists)** → Step 5.
2. **Switch / create branch and push** → Match the user's branch name against existing branches:
   - *Normal mode (committing changes)*: If matched, plan checkout in Step 5 (if unpushed local commits exist on `<current-branch>`, warn that they stay behind when switching to another existing local branch); if explicitly new, plan `git checkout -b <name>` in Step 5; if unmatched and not explicitly new, prompt once to **create `<name>`**, **switch to a similar branch**, or **re-enter/cancel**.
   - *Push-only mode (no new changes, only unpushed local commits)*: Distinguish pushing current `HEAD` to a new branch (`git checkout -b <name>`) or another remote branch (`git push <remote> HEAD:<target>`) vs. switching to another existing local branch (warn that unpushed commits stay on `<current-branch>` and do not move with `checkout`, so either re-check from Step 1 or abort).
3. **Commit locally only** *(omit in push-only mode)* → Step 5 (skip push).
4. **Cancel** → Abort with zero Git writes.

## Step 5: Execute & Verify
*Stop immediately if any Git command fails (never push if checkout/stage/commit fails). In push-only mode, skip items 2–3.*
1. **Switch branch** *(only if confirmed in Step 4)*: Run `git checkout <branch>` (stop and warn on conflicts) or `git checkout -b <name>`.
2. **Stage & verify index**: If committing staged only, skip `git add`; otherwise run `git add -A`. Then unstage any excluded flagged secret files with `git reset -- <file>` (or `git rm --cached -- <file>` if no commits yet); if a file mixes secrets with needed edits, stop and ask the user to remove the secret first. Verify `git diff --cached --name-only` contains no flagged secrets and is non-empty before committing.
3. **Commit**: Always write the confirmed message as UTF-8 (no BOM) to a temporary file, run `git commit -F <temp-file> --cleanup=verbatim`, and delete the temporary file afterward.
4. **Push** *(skip if local-only)*: Push to the confirmed `<remote>` and target branch (`git push -u <remote> <target-branch>` if no upstream, or `git push <remote> HEAD:<target>` if pushing `HEAD` to another remote branch). If push fails after a new commit, explicitly report that **local commit succeeded (include Commit ID; no re-commit needed) while only push failed and why**, then ask how to proceed.
5. **Report**: Verify via `git status -sb` and `git log -n 1 --oneline`; concisely report Commit ID, message, target branch, and sync status.
