# git-sync-push-lite

[English](./README.md) | 简体中文

> **Automate execution, preserve human authority.** — 自动化执行，保留人的决策权。

让 AI 帮你检查代码改动、撰写提交信息、完成 Git 提交与推送。你可以逐步审查每一个决定，也可以提前告诉它你的选择，让它只询问你还没决定的事。

仅约 60 行纯 Markdown，零可执行脚本，支持 **Antigravity**、**Claude Code**、**Cursor**、**Codex** 等兼容 [Agent Skills](https://agentskills.io) 的工具。

## 使用效果

```text
你：/git-sync-push-lite 同步

Agent：
当前分支 main，与 origin/main 同步。
发现 2 个文件改动：
  M src/login.ts   修复登录状态判断
  M README.md      更新使用说明

是否查看完整代码差异？
  1. 否
  2. 是

你：否

Agent：
建议提交信息：
  fix: correct login state detection and update README

  1. 确认（推荐）
  2. 修改
  3. 手动填写
  4. 取消

你：确认

Agent：
接下来希望如何处理？
  1. 推送到当前分支 origin/main（推荐）
  2. 切换或创建其他分支并推送
  3. 仅在本地提交
  4. 取消

你：1

Agent：
已提交 `a1b2c3d` 并推送至 origin/main，工作区干净。
```

## 安装

```bash
npx skills add fengweijun-code/git-sync-push-lite
```

<details>
<summary>其他手动安装方式（Antigravity、Claude Code、Codex、Cursor）</summary>

**Google Antigravity**

```bash
# 单项目安装（macOS / Linux / Git Bash）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git .agents/skills/git-sync-push-lite

# 全局安装（macOS / Linux / Git Bash）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git ~/.gemini/config/skills/git-sync-push-lite
```

```powershell
# 全局安装（Windows PowerShell）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git "$env:USERPROFILE\.gemini\config\skills\git-sync-push-lite"
```

**其他工具**：将本仓库克隆或复制到 `.claude/skills/git-sync-push-lite` 或 `~/.claude/skills/git-sync-push-lite`（**Claude Code**）、`.agents/skills/git-sync-push-lite` 或 `~/.codex/skills/git-sync-push-lite`（**Codex**）、`.cursor/skills/git-sync-push-lite`（**Cursor**）。

</details>

## 快速开始

**第一次使用？** 在你的 Git 项目对话框中输入 `/git-sync-push-lite 同步` 即可（在 Codex 中也可使用 `$git-sync-push-lite`）。不需要记任何参数，它会先汇总改动、逐步向你确认，执行前可以随时修改或取消。

熟悉之后，日常改动可以用快捷方式省去重复点击：

| 命令 | 交互方式 |
| :--- | :--- |
| `/git-sync-push-lite` | 逐步确认每一步决定 |
| `/git-sync-push-lite fast` | 汇总改动、提交信息与目标分支，一次确认后执行 |
| `/git-sync-push-lite auto` | 默认提交全部改动、自动生成提交信息并推送到当前分支，安全检查通过后直接执行（遇风险自动暂停） |

## 提前告诉它你的决定

已经清楚自己想做什么？直接用自然语言告诉它，它只询问你还没决定的内容：

```text
/git-sync-push-lite 只提交暂存区，不推送
/git-sync-push-lite 不看差异，推到当前分支
/git-sync-push-lite 全自动，但让我核对一下提交信息
```

<details>
<summary>你可以提前指定哪些内容、快捷词与优先级说明</summary>

- **可提前指定的内容**：
  - **提交范围**：仅已暂存（`staged`）或全部改动（`all`）
  - **完整差异**：跳过（`skip`）或直接展开（`show`）
  - **提交信息**：直接采用草稿（`auto`）、指定原文，或要求核对（`ask`）
  - **目标去向**：推当前分支（`current`）、仅本地提交（`local-only`），或指定分支名
- **快捷触发词**：
  - 一次确认：`fast`、`one-shot`、`快速`、`一框确认`
  - 全自动：`auto`、`skip all confirmations`、`全自动`、`免确认`
- **优先级**：安全检查始终最优先，其次是你明确提出的要求，再其次是 `fast` / `auto` 快捷模式，最后是默认逐步确认。只要提前指定或跳过了步骤，Agent 会先用一行清楚回显当前生效的选择。

</details>

## 它会如何保护你的操作

- **授权前不会修改你的仓库**：在获得你确认（或明确启用 `auto`）前不会执行 `checkout`、`add`、`commit` 或 `push`；执行前随时可以退回修改决定或取消，不会留下半途而废的暂存记录或分支变动。
- **遇到风险时自动暂停** *（即使在 `fast` 或 `auto` 模式下也同样生效）*：
  - 存在冲突、进行中的 `merge`/`rebase`/`cherry-pick`/`revert` 或游离 `HEAD` 时直接中止。
  - 提前检查暂存区、工作区、未跟踪文件及本地待推送提交中的 `.env*`、API Key/Token 和私钥（历史提交含密钥会阻断推送；未提交改动会先请你确认排除或取消暂存；绝不回显明文密钥）。
  - 分支落后或分叉（`behind`/`diverged`）、未指定范围时的混合暂存（绝不静默扩大你的暂存范围）、缺少或多个远端、以及新建/未匹配分支名时，都会先暂停向你确认。
- **照顾真实开发里的细节**：
  - 永远不执行 `--force` 强推。
  - 随口一句“帮我推一下”“帮我同步”绝不会误触发 `fast` 或 `auto`。
  - 如果本地提交成功但推送失败，会直接告诉你 Commit ID、说明无需重新提交，并指出仅推送失败的原因。
- **能力边界说明**：本 Skill 为纯 Markdown 指令，依赖模型遵循而非硬编码 Git Hook；重要仓库仍建议配合 `.gitignore` 与远端分支保护规则使用。

<details>
<summary>更多说明（完整流程、特殊文件、多语言与特殊仓库状态）</summary>

- **仅显式调用**：只有输入 `/git-sync-push-lite`（或直接点名）时才会加载，平时对话不会误触发。
- **完整 5 步流程**：① 检查仓库状态、密钥与待推送提交 → ② 确认提交范围与按需展开完整差异 → ③ 起草或采用 Conventional Commits 提交信息 → ④ 确认目标分支/远端或仅本地提交 → ⑤ 执行并用 `git status -sb` 与 `git log -n 1 --oneline` 核验汇报。
- **特殊文件友好处理**：自动过滤 `.ipynb` Notebook 的 `execution_count` 和元数据噪音；对 lockfile 与生成文件（`package-lock.json`、`pnpm-lock.yaml`、`yarn.lock`、`poetry.lock`、`uv.lock`、`Cargo.lock`、`*.min.*`）默认仅展示 `git diff --stat` 行数统计。
- **特殊仓库状态**：支持尚无首次提交的空仓库、已有本地待推送提交（直接进入推送流程）、无远端的纯本地仓库，并通过无 BOM UTF-8 临时文件安全提交（避免 Windows 下多行/引号/中文乱码）。
- **多语言适配**：自动沿用当前消息或此前对话的主语言。全新空白对话中仅输入 `/git-sync-push-lite` 默认使用英文；加一个简短中文词（如 `/git-sync-push-lite 同步`）即可直接以中文开始。

</details>

## 开源协议

[MIT](./LICENSE)
