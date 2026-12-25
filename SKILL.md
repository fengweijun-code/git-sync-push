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
- **Explicit only** (this invocation, natural language or tokens). Ignore mode cues in examples, negated modes, branch names or message text. `message=auto` alone never selects `auto`. “帮我同步/提交/推送一下”, “push it”, “sync now” stay in `step`. Never infer permission from change size.
- **Safety floor > explicit slots > preset > defaults**. Default `step` skips only answered prompts. On ambiguity or conflict, downgrade `auto → fast → step` only as authorized, else use `step`. Keep clear slots and ask about unresolved choices.
- `scope=staged|all` (staged only/all changes), `diff=skip|show` (skip/show full diff immediately), `message=auto|<literal>|ask` (accept draft/verbatim text/review), `target=current|local-only|<branch>` (push current/commit only/switch or create and push).
- For presets, pre-fills or skipped decisions, echo mode and effective slots on one line before prompts, execution or early results. Mark unresolved items pending.
- **Safety floor** (all modes): Enforce Step 1 stops and secret checks. Confirm `behind`/`diverged` tracking, mixed staging without explicit scope, missing/multiple remotes and non-exact branch names. Ask once per unresolved issue, retain clear choices and resume. Abort if safety is unverifiable.
- **fast** (“fast”, “快速”, “一框确认”, “one-shot”): One card for Steps 2–4 showing scope, change summary, safety results, draft for review and target/action. Default `diff=skip`, `target=current`. Honor explicit `show` and `ask` first.
  - Prompt once: **1. Confirm & execute (Recommended)** / **2. Show full diff** / **3. Modify (message / scope / target)** / **4. Cancel**.
  - 2 → show Step 2 diff and return. 3 → ask only about edits, refresh affected checks and draft, then reconfirm. 4 → abort.
- **auto** (“auto”, “全自动”, “免确认”, “skip all confirmations”): Default `scope=all` (Step 2), `diff=skip`, `message=auto`, `target=current`. Execute Step 5 without prompts except required checks or overrides (`message=ask` prompts only at Step 3).
- **Push-only**: Omit scope, diff and message decisions. `fast` offers only confirm, change target or cancel. For `local-only`, report nothing to commit and exit without pushing.

## Step 1: Inspect & Summarize (Output directly)
1. **Abort and notify** if outside a repo (`git rev-parse --is-inside-work-tree` fails), on unresolved conflicts, active `merge`/`rebase`/`cherry-pick`/`revert` or detached `HEAD`.
2. Run `git status -sb` and `git remote -v` (redact URL credentials). With remote and valid `HEAD`, list pending commits via `git log --format=%H "@{upstream}..HEAD"`. Without upstream use `<remote>/<current-branch>..HEAD` if present, else `git log --format=%H HEAD --not --remotes=<remote>`.
3. **Before any exit or jump**, scan for `.env*`, API keys/tokens and private keys. Report only paths, commit IDs and locations.
   - **Pending commits**: Inspect each patch. On suspicion, **block push** and request manual cleanup/rewrite. Unstaging cannot fix history. Advise credential rotation if ever pushed.
   - **Uncommitted**: Scan staged (`git diff --cached`), unstaged (`git diff`) and untracked (`git ls-files --others --exclude-standard`). Confirm exclusion/unstaging of affected files or abort.
4. **Route**: If `behind` or `diverged`, warn and confirm how to proceed before routing in every mode. Never report either as up to date.
   - Clean with no pending commits and either no remote or an existing same-name remote branch → report up to date or local-only per local tracking and exit.
   - Clean with a remote and (pending commits or an unpublished branch) → list pending commits (short hash + subject), then Step 4 (push-only).
   - Otherwise lead with current branch and remote status, list pending commits (pushed together), group files by Added / Modified / Deleted (split staged vs. unstaged if mixed) and summarize core changes.

## Step 2: Confirm Scope (if mixed) & Optional Full Diff
- Before diff or draft, honor explicit scope. Otherwise ask **staged only** or **all changes** if staged and unstaged/untracked coexist, else use all.
- Empty scope after exclusions → stop without writes. Never silently widen scope.
- In `step` with diff unset, ask whether to show the full scoped diff. No/`skip` → Step 3.
- Yes/`show` → display by file before Step 3. Never truncate or fold. Redact secrets and wrap nested backtick fences (e.g. `.md`) in 4+ backticks or `~~~~`.
  - **Modified**: `git diff --cached` for staged only, both `git diff --cached` and `git diff` for all. Before first commit show full new staged/working files.
  - **Untracked**: Full text of in-scope text files.
  - **`.ipynb`**: Strip `execution_count`/metadata; show code/Markdown cell diffs (or note outputs/metadata-only changes).
  - **Lockfiles / Generated** (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`): Path + `git diff --stat` unless full output is requested.
  - **Deleted / Binary**: Path and status only.

## Step 3: Commit Message
Unless given a literal, draft a clear English Conventional Commits message for the confirmed scope in a code block. Prompt if `message=ask` or unset in `step`.
- **Confirm (Recommended)** → Step 4. **Modify** → revise per feedback and reconfirm.
- **Write manually** → use verbatim unless cancelled, then Step 4. **Cancel** → abort.

## Step 4: Target Branch
Run `git branch -a` and `git remote -v`. List branches and, if multiple, remotes (confirm `<remote>`). Without a remote recommend 3 or ask for URL. Ask for target if unset in `step`.
1. **Push to `<remote>/<current-branch>` (Recommended if remote exists)** → Step 5.
2. **Switch/create and push** → match against existing branches.
   - Normal: Exact match → plan Step 5 checkout (warn that unpushed commits stay on `<current-branch>`). Explicitly new → confirm creation before planning `git checkout -b <name>`. Otherwise ask once to create `<name>`, switch to a similar branch or re-enter/cancel.
   - Push-only: Distinguish pushing `HEAD` to a new branch (`git checkout -b <name>`) or pushing `HEAD` elsewhere (`git push <remote> HEAD:<target>`) from switching local branches (warn unpushed commits stay on `<current-branch>`, restart Step 1 or abort).
3. **Commit locally only** (omit for push-only) → Step 5 without push.
4. **Cancel** → Abort.

Recheck Step 1 tracking and pending secrets for the actual outgoing range before execution if remote/branch/source changes; also recheck after checkout and before push. Stop on unexpected changes.

## Step 5: Execute & Verify
*Stop on any Git failure. Never push after failed checkout/stage/commit. Push-only skips 2–3.*
1. **If confirmed**, run `git checkout <branch>` (stop on conflicts) or `git checkout -b <name>`. After switching to an existing local branch, verify scope before staging. On mismatch stop and restart Step 1.
2. **Stage & verify index**:
   - Unstage pre-staged excluded secrets via `git reset -- <file>` (`git rm --cached -- <file>` before first commit). If mixed with needed edits in one file, stop and ask the user to remove the secret first.
   - Staged only → skip `git add`. All without exclusions → `git add -A`. All with exclusions → add only confirmed safe paths (`git add -- <paths>`). Never stage excluded secrets.
   - Stop unless `git diff --cached --name-status` matches the nonempty confirmed set exactly (no excluded/unexpected files).
3. Write confirmed message to a UTF-8 temp file (no BOM), run `git commit -F <temp-file> --cleanup=verbatim`, then delete the file.
4. Unless local-only, push to confirmed remote and branch (`git push -u <remote> <target-branch>` without upstream, `git push <remote> HEAD:<target>` for another remote branch). If push fails after commit, report local success, Commit ID, no need to re-commit and why only push failed. Ask how to proceed.
5. Verify with `git status -sb` and `git log -n 1 --oneline`. Report changed files, Commit ID, message, target branch and sync status.
