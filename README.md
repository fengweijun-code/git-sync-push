# git-sync-push-lite

English | [简体中文](./README.zh-CN.md)

> **Automate execution, preserve human authority.**

A lightweight, pure-Markdown interactive Git review, commit, and push skill for AI coding agents (**Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other [Agent Skills](https://agentskills.io)-compatible tools).

Pure Markdown instructions (~60 lines), zero executable scripts, and strict confirmation guardrails designed to keep your agent from staging, committing, or force-pushing behind your back.

## Features

- **Explicit invocation only**: Runs only when invoked via `/git-sync-push-lite` (or named directly); never auto-triggers during normal conversation.
- **Zero-write guardrails**: Defers all Git writes (`checkout`, `reset`, `add`, `commit`, `push`) until final confirmation, prohibits `--force`, and avoids echoing raw secret values.
- **Smart change review**:
  - Pre-screens staged, unstaged, untracked files, and unpushed commits for potential secrets (`.env*`, API keys/tokens, private keys).
  - Shows cell-level `.ipynb` notebook diffs with `execution_count` and metadata noise filtered out.
  - Summarizes lockfiles and generated files with `git diff --stat` by default to avoid flooding context.
  - Handles real-world edge cases cleanly: initial commits (no `HEAD` yet), repositories without remotes, partial staged vs. unstaged changes, and unpushed local commits.
- **Cross-agent & multilingual**: Uses the host agent's native interactive choice tool when available (falling back to numbered chat options), and automatically matches your language.

## Workflow Overview

1. **Inspect & Summarize**: Aborts on abnormal Git states (conflicts, active rebase/merge, detached `HEAD`), screens for secrets, and summarizes branch/remote status, changed files, and pending commits.
2. **Scope & Optional Full Diff**: If partial staged and unstaged changes coexist, confirms the commit scope first, then asks whether to display full in-scope diffs grouped by file.
3. **Commit Message**: Drafts an English Conventional Commits message matching the confirmed scope and lets you confirm, revise, enter your own message verbatim, or cancel in a single prompt.
4. **Target Branch**: Lists existing branches/remotes and lets you push to the current branch, switch/create a branch (with typo-safe branch matching), commit locally only, or cancel.
5. **Execute & Verify**: Performs any confirmed branch switch, verifies staged files exclude flagged secrets, commits safely via a temporary UTF-8 no-BOM file, pushes, and reports the Commit ID and final status.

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

## Usage

Open your Git project as the active workspace (or launch your agent inside the repository directory), then invoke directly in the chat input (or use `$git-sync-push-lite` in Codex):

```text
/git-sync-push-lite
```

> **Tips**
> - **Choosing the response language**: In an ongoing conversation, the skill automatically follows the language you've been using (ignoring pasted code and logs). In a brand-new chat with no prior history, a bare `/git-sync-push-lite` defaults to English—to start immediately in another language, simply append a short cue in that language (e.g., `/git-sync-push-lite 同步`, `/git-sync-push-lite en français`, or `/git-sync-push-lite en español`).
> - **Going back at any time**: Before final execution (Step 5), nothing is written to Git. If you change your mind at any prompt (e.g., want to inspect the full diff or tweak the commit message), simply reply asking to go back to an earlier step.
> - **Security note**: Because this skill consists of pure Markdown instructions that rely on agent adherence rather than hard-coded Git hooks, keep using `.gitignore` and remote branch protection rules on critical repositories.

## License

[MIT](./LICENSE)
