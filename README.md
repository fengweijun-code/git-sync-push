# git-sync-push-lite

English | [简体中文](./README.zh-CN.md)

> **Automate execution, preserve human authority.**

Let your AI coding agent inspect your changes, draft a clean commit message, and run Git commit and push for you. Review every step carefully, or tell it your choices up front so it only asks about what you haven't decided yet.

~60 lines of pure Markdown, zero executable scripts—works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other [Agent Skills](https://agentskills.io)-compatible tools.

## See It in Action

```text
You: /git-sync-push-lite

Agent:
Current branch: main (synced with origin/main)
2 files changed:
  M src/login.ts   Fix login state check
  M README.md      Update usage guide

Show full diff for all changes?
  1. No
  2. Yes

You: No

Agent:
Proposed commit message:
  fix: correct login state detection and update README

  1. Confirm (Recommended)
  2. Modify
  3. Write manually
  4. Cancel

You: Confirm

Agent:
Where should this go?
  1. Push to origin/main (Recommended)
  2. Switch or create branch and push
  3. Commit locally only
  4. Cancel

You: 1

Agent:
Committed `a1b2c3d` and pushed to origin/main. Working tree clean.
```

## Installation

```bash
npx skills add fengweijun-code/git-sync-push-lite
```

<details>
<summary>Manual installation (Antigravity, Claude Code, Codex, Cursor)</summary>

**Google Antigravity**

```bash
# Project-level (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git .agents/skills/git-sync-push-lite

# Global (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git ~/.gemini/config/skills/git-sync-push-lite
```

```powershell
# Global (Windows PowerShell)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git "$env:USERPROFILE\.gemini\config\skills\git-sync-push-lite"
```

**Other tools**: Clone or copy this repository into `.claude/skills/git-sync-push-lite` or `~/.claude/skills/git-sync-push-lite` (**Claude Code**), `.agents/skills/git-sync-push-lite` or `~/.codex/skills/git-sync-push-lite` (**Codex**), or `.cursor/skills/git-sync-push-lite` (**Cursor**).

</details>

## Quick Start

**First time using it?** Just run `/git-sync-push-lite` inside your Git workspace (or `$git-sync-push-lite` in Codex). No flags to learn—it summarizes your changes first, walks you through each choice, and never modifies your repo until you confirm.

Once you're comfortable, use shortcuts when you want to move faster:

| Command | How it runs |
| :--- | :--- |
| `/git-sync-push-lite` | Walks through each decision step by step |
| `/git-sync-push-lite fast` | Shows scope, summary, commit message, and target in one card—confirm once |
| `/git-sync-push-lite auto` | Commits all changes with an auto-drafted message and pushes current branch if safety checks pass (pauses on risk) |

## Tell It Your Choices Up Front

Already know what you want? Just say it in plain language—it skips what you've already decided and only asks about the rest:

```text
/git-sync-push-lite staged only, commit locally without pushing
/git-sync-push-lite skip diff, push to current branch
/git-sync-push-lite auto, but let me review the commit message
```

<details>
<summary>All options, shortcut aliases, and precedence rules</summary>

- **What you can specify up front**:
  - **Scope**: staged only (`staged`) or all changes (`all`)
  - **Full diff**: skip (`skip`) or show immediately (`show`)
  - **Commit message**: accept draft (`auto`), use exact text, or require review (`ask`)
  - **Destination**: current branch (`current`), commit locally only (`local-only`), or a specific branch name
- **Shortcut aliases**:
  - `fast`: `fast`, `one-shot`, `快速`, `一框确认`
  - `auto`: `auto`, `skip all confirmations`, `全自动`, `免确认`
- **Priority**: Safety checks always come first, followed by your specific instructions, then `fast` / `auto`, then defaults. Whenever anything is pre-filled or skipped, the agent echoes the active choices on one line first.

</details>

## How It Protects Your Repo

- **Nothing changes before you approve**: No `checkout`, `add`, `commit`, or `push` runs before your confirmation (or explicit `auto` authorization). Before execution, you can go back, revise any choice, or cancel without leaving stray staged files or branch changes.
- **Pauses when something looks risky** *(even in `fast` or `auto`)*:
  - Stops on conflicts, active `merge`/`rebase`/`cherry-pick`/`revert`, or detached `HEAD`.
  - Scans staged, unstaged, untracked files, and unpushed commits for `.env*`, API keys/tokens, and private keys (blocks push if found in local commit history; asks to exclude/unstage uncommitted files; never echoes raw secrets).
  - Pauses on `behind`/`diverged` branches, mixed staged and unstaged changes when scope isn't specified (never silently widens what you staged), missing/multiple remotes, or new/unmatched branch names.
- **Built for real-world hiccups**:
  - Never uses `--force`.
  - Casual phrases like `"push it"` or `"sync now"` never trigger `fast` or `auto`.
  - If local commit succeeds but push fails, it gives you the Commit ID, confirms you don't need to re-commit, and explains why only push failed.
- **Security boundary**: Because this skill is pure Markdown instructions rather than hard-coded Git hooks, continue using `.gitignore` and remote branch protection on critical repositories.

<details>
<summary>More details (full workflow, special files, languages, and edge cases)</summary>

- **Explicit invocation only**: Loads only when invoked via `/git-sync-push-lite` (or named directly); never auto-triggers during normal conversation.
- **Complete 5-step flow**: (1) Inspect repo state, secrets, and pending commits → (2) Resolve mixed scope and optional full diff → (3) Draft or accept Conventional Commits message → (4) Confirm target branch/remote or local-only → (5) Execute safely and verify with `git status -sb` and `git log -n 1 --oneline`.
- **Cleaner diffs for noisy files**: Strips `execution_count` and metadata from `.ipynb` notebooks; summarizes lockfiles and generated files (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`, `Cargo.lock`, `*.min.*`) with `git diff --stat` unless full output is requested.
- **Special repo states**: Handles repositories with no commits yet, existing unpushed commits / unpublished branches (push-only flow), local-only repos without remotes, and commits via UTF-8 no-BOM temp files (safe for multiline/quoted messages on Windows).
- **Language matching**: Follows the language of your current message or prior conversation. In a brand-new chat, a bare `/git-sync-push-lite` defaults to English—add a short cue to start in another language (e.g., `/git-sync-push-lite 同步` or `/git-sync-push-lite en français`).

</details>

## License

[MIT](./LICENSE)
