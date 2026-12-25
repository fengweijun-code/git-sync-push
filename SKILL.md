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
> - No Git writes before Step 5. Require all applicable confirmations or explicit `auto` with all safety checks passed and overrides honored. Cancel before execution leaves index/branch untouched. Never `--force` or print raw secrets.
> - If asked to go back or revise an earlier decision before Step 5, jump back without Git writes.
> - Use the host's interactive choice tool (e.g., `ask_question`, `AskUserQuestion`) for prompts; otherwise list numbered chat options and wait for reply.
> - Match language by priority: (1) current message, (2) dominant language of user's prior turns (ignoring pasted code/logs), (3) English.

## Step 0: Explicit Intent Pre-fill (Optional)
- Use only explicit instructions in this invocation (natural language or short tokens). Never take mode cues from examples, negated modes, branch names or message text. `message=auto` alone never selects `auto`.
- **Safety floor > explicit slots > preset > defaults**. In default `step`, skip only answered prompts. Keep all other prompts and checks.
- `scope=staged|all` selects staged only or all changes. `diff=skip|show` skips or immediately shows the scoped full diff at Step 2.
- `message=auto|<literal>|ask` accepts the draft, uses exact supplied text, or requires Step 3 review. `target=current|local-only|<branch>` pushes current, commits without pushing, or switches/creates and pushes per Step 4.
- **Non-triggers**: “帮我同步/提交/推送一下”, “push it”, “sync now” stay in `step`. Never infer permission from change size.
- If unclear or conflicting, fall back `auto → fast → step` only where authorized, otherwise use `step`. Ask about unresolved choices, retaining clear slots.
- For any preset, pre-fill or skipped decision, echo mode and effective slots in one line before prompts, execution or early results. Mark unresolved decisions as pending.
- **Safety floor in every mode**: Enforce Step 1 stops and secret checks. Require confirmation for behind/diverged tracking (warn, ask how to proceed), mixed scope without explicit scope, missing/multiple remotes or any non-exact branch name. Ask once per unresolved issue, then resume with clear choices intact. Abort if safety cannot be verified.
- **fast** (explicit “fast”, “快速”, “一框确认”, “one-shot”): Combine Steps 2–4 into one card with scope, change summary, safety results, proposed message and target/action (default current). Default to `diff=skip` and review the draft on the card. Honor explicit `show` and `ask` first.
  - Prompt once: **1. Confirm & execute (Recommended)** / **2. Show full diff** / **3. Modify (message / scope / target)** / **4. Cancel**.
  - 2 → show Step 2 diff and return. 3 → ask only for edits, refresh affected checks and draft, then reconfirm. 4 → abort.
- **auto** (explicit “auto”, “全自动”, “免确认”, “skip all confirmations”): Default to `diff=skip`, `message=auto`, `target=current`, and `scope=all` only if unmixed. Run Step 5 without prompts except required checks or overrides (e.g. `message=ask` prompts only at Step 3).
- **Push-only**: Omit scope, diff and message decisions. In `fast`, offer only confirm, change target or cancel. Apply mode and target to push alone. For `local-only`, report nothing to commit and exit without pushing.

## Step 1: Inspect & Summarize (Output directly)
1. **Abort on invalid/abnormal state**: Stop and notify user if not in a Git repo (`git rev-parse --is-inside-work-tree` fails), or on unmerged conflicts, active `merge`/`rebase`/`cherry-pick`/`revert`, or detached `HEAD`.
2. **Inspect status & pending commits**: Run `git status -sb` and `git remote -v` (redact URL credentials). With a remote and valid `HEAD`, list unpushed commits via `git log --format=%H "@{upstream}..HEAD"`, falling back (when no upstream) to `<remote>/<current-branch>..HEAD` if present or `git log --format=%H HEAD --not --remotes=<remote>`. Note if tracking status is `behind` or `diverged`.
3. **Pre-screen secrets** *(run before any exit or jump)*: Check for `.env*`, API keys/tokens, and private keys; report paths, commit IDs, and locations only:
   - **Pending local commits**: Inspect each patch; if a secret is suspected, **block push** and tell the user to clean/rewrite those commits manually (unstaging cannot fix history; rotate credentials if ever pushed).
   - **Uncommitted changes**: Inspect staged (`git diff --cached`), unstaged (`git diff`), and untracked files (`git ls-files --others --exclude-standard`); require confirmation to exclude/unstage affected files or abort.
4. **Route & summarize**:
   - Resolve behind/diverged tracking before routing. Never report a behind or diverged branch as up to date.
   - No changes, no pending commits, and either no remote or same-name remote branch exists → Report up to date (or local-only, per local tracking state) and exit.
   - No changes, only pending commits or an unpublished branch (remote exists) → List pending commits (short hash + subject) and **jump to Step 4** *(push-only mode: no new commit needed)*.
   - Otherwise: show **current branch** and remote status at top, list pending commits (pushed together), group changed files by Added / Modified / Deleted (separating staged vs. unstaged if mixed), and summarize core changes.

## Step 2: Confirm Scope (if mixed) & Optional Full Diff
- Resolve scope before diffs or drafting. Honor explicit scope. Otherwise, if staged and unstaged/untracked changes coexist, ask **staged only** or **all changes**. Default to all only when unmixed.
- If the chosen scope is empty after exclusions, stop without writes. Never silently widen scope.
- In `step` with diff unset, ask whether to show all in-scope changes in full. Map `skip` to No and `show` to Yes:
  - **No**: Step 3.
  - **Yes**: Show in-scope changes by file (no truncation/folding; redact flagged secrets; wrap output containing backtick fences like `.md` in 4+ backticks or `~~~~`), then Step 3:
    - **Modified**: `git diff --cached` (staged-only) or both `git diff --cached` and `git diff` (all; if no commits yet, full text of new staged/working files).
    - **Untracked** *(in scope)*: Full text of new text files.
    - **`.ipynb`**: Strip `execution_count`/metadata; show code/Markdown cell diffs (or note outputs/metadata-only changes).
    - **Lockfiles / Generated** (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): Path + `git diff --stat` unless full output is requested.
    - **Deleted / Binary**: Path and status only.

## Step 3: Commit Message
Unless given a literal, draft a clear English Conventional Commits message for the confirmed scope in a code block and ask if `message=ask` or unset in `step`:
- **Confirm (Recommended)** → Step 4.
- **Modify** → Revise per feedback and **re-confirm**.
- **Write manually** → Use user's text verbatim (unless cancelled) → Step 4.
- **Cancel** → Abort.

## Step 4: Target Branch
Check `git branch -a` and `git remote -v`, list existing branches (and remotes if multiple), then resolve destination (ask if unset in `step`) *(if no remote, recommend option 3 or ask for URL; if multiple remotes, confirm `<remote>`)*:
1. **Push to `<remote>/<current-branch>` (Recommended if remote exists)** → Step 5.
2. **Switch / create branch and push** → Match input against existing branches:
   - *Normal mode*: Matched → plan checkout in Step 5 (warn if `<current-branch>` has unpushed commits, as they stay behind on existing-branch checkout); explicitly new → confirm creation before planning `git checkout -b <name>`; unmatched and not explicitly new → prompt once to **create `<name>`**, **switch to similar branch**, or **re-enter/cancel**.
   - *Push-only mode (no new commit: pending commits or unpublished branch)*: Distinguish pushing `HEAD` to a new branch (`git checkout -b <name>`) or another remote branch (`git push <remote> HEAD:<target>`) vs. switching to another existing local branch (warn unpushed commits stay on `<current-branch>`, so re-check from Step 1 or abort).
3. **Commit locally only** *(omit in push-only mode)* → Step 5 (skip push).
4. **Cancel** → Abort.

Before execution, repeat Step 1 tracking and pending-secret checks for the actual outgoing range if remote, branch or source changes. Recheck after checkout and before push. Stop on unexpected changes.

## Step 5: Execute & Verify
*Stop immediately if any Git command fails (never push if checkout/stage/commit fails). In push-only mode, skip items 2–3.*
1. **Switch branch** *(if confirmed)*: Run `git checkout <branch>` (stop on conflicts) or `git checkout -b <name>`. On switching to an **existing local branch**, verify changes still match confirmed scope before staging (stop and restart at Step 1 on discrepancy).
2. **Stage & verify index**:
   - Unstage pre-staged excluded secrets via `git reset -- <file>` (or `git rm --cached -- <file>` if no commits yet); if a file mixes secrets with needed edits, stop and ask user to remove the secret first.
   - Staged-only → skip `git add`; all changes with no exclusions → `git add -A`; with excluded secrets → stage only confirmed non-excluded paths (`git add -- <paths>`), never staging excluded secrets first.
   - Verify `git diff --cached --name-status` matches the confirmed file set (non-empty, no excluded/unexpected files); stop on mismatch.
3. **Commit**: Write confirmed message as UTF-8 (no BOM) to a temp file, run `git commit -F <temp-file> --cleanup=verbatim`, and delete it.
4. **Push** *(skip if local-only)*: Push to confirmed `<remote>` and branch (`git push -u <remote> <target-branch>` if no upstream, or `git push <remote> HEAD:<target>` if pushing `HEAD` to another remote branch). On failure after a new commit, report **local commit succeeded (with Commit ID; no re-commit needed) while only push failed and why**, then ask how to proceed.
5. **Report**: Verify via `git status -sb` and `git log -n 1 --oneline`; report changed files, Commit ID, message, target branch, and sync status.
