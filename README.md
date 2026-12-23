# git-sync-push

An interactive Git review, commit, and push skill for Google Antigravity.

## Features

- **Explicit invocation only**: Runs only when invoked via `/git-sync-push`; never auto-triggers during normal conversation.
- **Change summary & on-demand diff**: Summarizes repository changes (with cell-level `.ipynb` diffs and pre-output secret screening) and lets you choose whether to display full modifications.
- **Confirmation guardrails**: Supports agent-generated or manual commit messages, requiring explicit confirmation of both the commit message and target branch before staging, committing, or pushing.

## Installation

```bash
# Install in a single project
git clone https://github.com/fengweijun-code/git-sync-push.git .agents/skills/git-sync-push

# Or install globally for all projects
git clone https://github.com/fengweijun-code/git-sync-push.git ~/.gemini/config/skills/git-sync-push
```

## Usage

Invoke directly in the chat input:

```text
/git-sync-push
```
