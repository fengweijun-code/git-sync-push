# git-sync-push-lite

English | [简体中文](./README.zh-CN.md)

> **Automate execution, preserve human authority.**

A lightweight, pure-Markdown interactive Git review, commit, and push skill for AI coding agents (**Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other [Agent Skills](https://agentskills.io)-compatible tools).

~85 lines of pure Markdown instructions, zero executable scripts, and an unbreakable safety floor—letting you choose anywhere from careful step-by-step review to one-shot (`fast`) or zero-prompt (`auto`) sync without giving up control.

## Quick Usage

Invoke directly in your project workspace chat (or use `$git-sync-push-lite` in Codex):

| Invocation | Prompts | Best For |
| :--- | :---: | :--- |
| `/git-sync-push-lite` | Step-by-step | Larger changes where you want to review each decision |
| `/git-sync-push-lite fast` *(or `one-shot` / `快速` / `一框确认`)* | **1 card** | Routine updates—inspect scope, message, and branch in one card, then confirm once |
| `/git-sync-push-lite skip diff, push current branch` | **Unset only** | You already know part of your intent—pre-fill those slots and only confirm the rest |
| `/git-sync-push-lite auto` *(or `skip all confirmations` / `全自动` / `免确认`)* | **0** *(fallback on risk)* | Tiny, obvious edits—executes immediately if all safety checks pass |

### Composable Intent Pre-fill

Combine presets and natural-language (or short-token) overrides freely. Precedence is strictly **`Safety floor > explicit slots > preset > defaults`**:

- **Slots**: `scope` (`staged` / `all`) · `diff` (`skip` / `show`) · `message` (`auto` / literal text / `ask`) · `target` (`current` / `local-only` / `<branch>`)
- **Examples**:
  ```text
  /git-sync-push-lite fast, staged only, local only
  /git-sync-push-lite auto, but let me review the commit message
  /git-sync-push-lite skip diff, commit "docs: fix typo", push current branch
  ```
- **No accidental triggers**: Casual phrasing like `"push it"`, `"sync now"`, or `"帮我同步/提交/推送一下"` always stays in default step-by-step mode, and mode keywords inside branch names or commit messages never trigger `fast` or `auto`.

<details>
<summary>Preview: <code>fast</code> one-shot card &amp; <code>auto</code> safety fallback</summary>

**`/git-sync-push-lite fast` (single confirmation card):**
```text
Mode: fast | scope=all, diff=skip, target=origin/main
Changes: M README.md (fix missing closing parenthesis)
Safety: Passed (no secrets, branch synced)
Message: docs: fix missing closing parenthesis in README

1. Confirm & execute (Recommended)
2. Show full diff
3. Modify (message / scope / target)
4. Cancel
```

**`/git-sync-push-lite auto` when a secret or mixed staging is detected:**
- Automatically halts zero-prompt execution, echoes the detected risk, and prompts **only** for the unresolved safety decision before proceeding or aborting.

</details>

## Safety Floor (Always Enforced)

Even in `fast` or `auto` mode, the skill **never bypasses core safety checks** and automatically stops or falls back to confirmation on:

- **Abnormal Git states**: Not a Git repo, unmerged conflicts, active `merge`/`rebase`/`cherry-pick`/`revert`, or detached `HEAD`.
- **Suspected secrets**: Scans staged, unstaged, untracked files, and unpushed local commits for `.env*`, API keys/tokens, and private keys (blocks push on secrets in pending commits; requires confirmation to exclude/unstage uncommitted files; never prints raw secret values).
- **Branch & remote hazards**: `behind` or `diverged` tracking status, missing or multiple remotes, or non-exact/new branch names.
- **Ambiguous scope**: Partial staged and unstaged/untracked changes coexisting without an explicit `staged` or `all` instruction.
- **Zero-write guardrails**: No Git writes before confirmation (or verified `auto`), never `--force`, and canceling leaves your index and branch untouched.

## Installation

### Quick Install (Cross-Agent)

```bash
npx skills add fengweijun-code/git-sync-push-lite
```

### Google Antigravity

```bash
# Project-level (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git .agents/skills/git-sync-push-lite

# Global for all projects (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git ~/.gemini/config/skills/git-sync-push-lite
```

```powershell
# Global for all projects (Windows PowerShell)
git clone https://github.com/fengweijun-code/git-sync-push-lite.git "$env:USERPROFILE\.gemini\config\skills\git-sync-push-lite"
```

### Other Agent Skills–Compatible Tools

Clone or copy this repository into your agent's skills directory—for example, `.claude/skills/git-sync-push-lite` or `~/.claude/skills/git-sync-push-lite` for **Claude Code**, `.agents/skills/git-sync-push-lite` or `~/.codex/skills/git-sync-push-lite` for **Codex**, or `.cursor/skills/git-sync-push-lite` for **Cursor**.

## Features

- **Explicit invocation only**: Loads only when invoked via `/git-sync-push-lite` (or named directly); never auto-triggers during normal conversation.
- **Flexible speed, fixed safety**: Seamless switching between `step`, `fast`, `auto`, and per-slot pre-fill, with one-line intent echo for full transparency.
- **Smart change review**:
  - Cell-level `.ipynb` notebook diffs with `execution_count` and metadata noise stripped.
  - Lockfiles and generated files summarized via `git diff --stat` by default to keep context clean.
  - Handles real-world Git edge cases cleanly: initial commits (no `HEAD` yet), push-only mode (pending local commits or unpublished branches), repositories without remotes, and post-checkout outgoing-range rechecks.
- **Cross-agent & multilingual**: Uses the host agent's native interactive choice tool when available (falling back to numbered chat options), and automatically matches your language.

## Workflow Overview

0. **Explicit Intent Pre-fill (Optional)**: Parses explicit slots/presets (`fast`, `auto`, `scope`, `diff`, `message`, `target`), enforces precedence and non-triggers, and echoes active overrides in one line.
1. **Inspect & Summarize**: Aborts on abnormal Git states, screens uncommitted changes and pending commits for secrets, resolves `behind`/`diverged` tracking, and summarizes status or routes to push-only mode.
2. **Scope & Optional Full Diff**: Resolves mixed staged/unstaged scope (never silently widening) and optionally displays full in-scope diffs grouped by file.
3. **Commit Message**: Drafts an English Conventional Commits message matching the confirmed scope (unless supplied verbatim) and lets you confirm, modify, enter manually, or cancel.
4. **Target Branch**: Lists existing branches/remotes and resolves push to current branch, switch/create branch (with typo-safe matching and outgoing-range recheck), local-only commit, or cancel.
5. **Execute & Verify**: Performs any confirmed branch switch, verifies staged files exclude flagged secrets, commits via a UTF-8 no-BOM temp file, pushes (clearly distinguishing commit success vs. push failure), and reports final status.

> **Tips**
> - **Choosing the response language**: In an ongoing conversation, the skill follows your dominant language (ignoring pasted code and logs). In a brand-new chat, a bare `/git-sync-push-lite` defaults to English—append a short cue to start in another language (e.g., `/git-sync-push-lite 同步`, `/git-sync-push-lite 快速`, or `/git-sync-push-lite en français`).
> - **Going back at any time**: Before Step 5 execution, nothing is written to Git. Ask to revise any earlier choice at any prompt without side effects.
> - **Security note**: Because this skill consists of pure Markdown instructions relying on agent adherence rather than hard-coded Git hooks, continue using `.gitignore` and remote branch protection rules on critical repositories.

## License

[MIT](./LICENSE)
