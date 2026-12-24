# git-sync-push

An interactive Git review, commit, and push skill for AI coding agents (**Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other [Agent Skills](https://agentskills.io)-compatible tools).

Pure Markdown instructions (~50 lines), zero executable scripts, and strict confirmation guardrails—so your agent never stages, commits, or force-pushes behind your back.

## Features

- **Explicit invocation only**: Runs only when invoked via `/git-sync-push` (or named directly); never auto-triggers during normal conversation.
- **Zero-write guardrails**: Never runs `git add`, `git commit`, or `git push` until you confirm the commit message, scope, and target branch. Never force-pushes (`--force`) and never prints raw secret values.
- **Smart change review**:
  - Pre-screens modified/untracked files for potential secrets (`.env*`, API keys/tokens, private keys).
  - Shows cell-level `.ipynb` notebook diffs with `execution_count` and metadata noise filtered out.
  - Summarizes lockfiles and generated files with `git diff --stat` by default to avoid flooding context.
  - Handles real-world edge cases cleanly: initial commits (no `HEAD` yet), repositories without remotes, partial staged vs. unstaged changes, and unpushed local commits.
- **Cross-agent & multilingual**: Uses the host agent's native interactive choice tool when available (falling back to numbered chat options), and automatically matches your language.

## Workflow Overview

1. **Inspect & Summarize**: Aborts on abnormal Git states (conflicts, active rebase/merge, detached `HEAD`), screens for secrets, and summarizes branch/remote status, changed files, and pending commits.
2. **Optional Full Diff**: Asks whether to display full changes grouped by file before proceeding.
3. **Commit Message**: Drafts an English Conventional Commits message upfront and lets you confirm, revise, enter your own message verbatim, or cancel in a single prompt.
4. **Target Branch & Scope**: Push to the current branch, switch/create a branch, commit locally only, or cancel—plus staged-only vs. stage-all confirmation when partial staging is detected.
5. **Execute & Verify**: Safely stages, commits (using a temporary UTF-8 no-BOM file for multi-line messages), pushes, and reports the Commit ID and final status.

## Installation

### Quick Install (Cross-Agent)

```bash
npx skills add fengweijun-code/git-sync-push
```

### Google Antigravity

```bash
# Project-level (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push.git .agents/skills/git-sync-push

# Global for all projects (macOS / Linux / Git Bash)
git clone https://github.com/fengweijun-code/git-sync-push.git ~/.gemini/config/skills/git-sync-push
```

```powershell
# Global for all projects (Windows PowerShell)
git clone https://github.com/fengweijun-code/git-sync-push.git "$env:USERPROFILE\.gemini\config\skills\git-sync-push"
```

### Other Agent Skills–Compatible Tools

Clone or copy this repository into your agent's skills directory (for example, `.claude/skills/git-sync-push` or `~/.claude/skills/git-sync-push` for Claude Code, or `.cursor/skills/git-sync-push` for Cursor).

## Usage

Open your Git project as the active workspace (or launch your agent inside the repository directory), then invoke directly in the chat input:

```text
/git-sync-push
```

> **Tips**
> - **Choosing the response language**: In an ongoing conversation, the skill automatically follows the language you've been using (ignoring pasted code and logs). In a brand-new chat with no prior history, a bare `/git-sync-push` defaults to English—to start immediately in another language, simply append a short cue in that language (e.g., `/git-sync-push 同步`, `/git-sync-push en français`, or `/git-sync-push en español`).
> - **Going back at any time**: Before final execution (Step 5), nothing is written to Git. If you change your mind at any prompt (e.g., want to inspect the full diff or tweak the commit message), simply reply asking to go back to an earlier step.

## License

[MIT](./LICENSE)
