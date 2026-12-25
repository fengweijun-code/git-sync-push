# git-sync-push-lite

[English](./README.md) | 简体中文

> **Automate execution, preserve human authority.** — 自动化执行，保留人的决策权。

面向 AI 编程 Agent（**Antigravity**、**Claude Code**、**Cursor**、**Codex** 及其他兼容 [Agent Skills](https://agentskills.io) 标准的工具）的轻量纯 Markdown 交互式 Git 审查、提交与推送 Skill。

仅约 75 行纯 Markdown 指令、零可执行脚本，并在**不可绕过的安全底线**之上提供从「逐步审查」到「一框快推（`fast`）」「全自动（`auto`）」的按需提速体验——既守住安全，又不浪费时间。

## 高频提效用法

在 Git 项目工作区的对话框中直接调用（在 Codex 中也可使用 `$git-sync-push-lite`）：

| 调用方式 | 弹窗次数 | 适用场景 |
| :--- | :---: | :--- |
| `/git-sync-push-lite` | 逐步确认 | 大改动、多文件，希望每一步仔细把关 |
| `/git-sync-push-lite fast` *（或 `快速` / `一框确认` / `one-shot`）* | **1 次合单** | 日常小改动：一张总览卡片核对范围、Commit 与分支，点一次即推 |
| `/git-sync-push-lite 当前分支推送，不看改动，只核对 commit` | **仅问未说项** | 心里清楚大部分决定，按需跳过已知步骤、只确认关心项 |
| `/git-sync-push-lite auto` *（或 `全自动` / `免确认` / `skip all confirmations`）* | **0 次** *(遇险自动降级)* | 极小确定改动：安全检查全部通过即直接提交并推送 |

### 自由组合与意图预填

支持用自然语言或短词自由组合，遵循严格优先级：**`安全底线 > 局部显式槽位 > 模式预设（auto/fast） > 默认值`**：

- **4 个可预填槽位**：`scope`（仅暂存 / 全部改动）· `diff`（跳过 / 展开完整 diff）· `message`（自动生成 / 指定原文 / 必须核对）· `target`（当前分支 / 仅本地提交 / 指定分支）
- **组合示例**：
  ```text
  /git-sync-push-lite fast，只提交暂存区，不推远端
  /git-sync-push-lite 全自动，但我要核对一下 commit
  /git-sync-push-lite 不看改动，commit 写 "docs: fix typo"，推当前分支
  ```
- **防误触发保证**：日常口语（如“帮我同步/提交/推送一下”、“push it”、“sync now”）**不会**触发 `fast` 或 `auto`，一律走默认逐步确认；分支名或提交文案里包含 `auto`/`fast` 字样也不会误触发模式。

<details>
<summary>查看示例：<code>fast</code> 合单确认卡 &amp; <code>auto</code> 安全熔断效果</summary>

**`/git-sync-push-lite fast`（4 步压成 1 个确认框）：**
```text
模式: fast | scope=all, diff=skip, target=origin/main
变更: M README.md（补全目录首行缺失的右括号）
安全检查: 通过（无敏感密钥，分支已同步）
拟定 Commit: docs: fix missing closing parenthesis in README

1. 确认并执行（推荐）
2. 展开查看完整 Diff
3. 修改（Commit / 范围 / 目标分支）
4. 取消
```

**`/git-sync-push-lite auto` 遇到敏感密钥或混合暂存时：**
- 立即熔断 0 弹窗直推，回显风险详情，**仅针对未解决的安全项弹窗确认**（排除/选范围或中止），绝不盲推。

</details>

## 不可绕过的安全底线

即使显式启用 `fast` 或 `auto`，所有核心安全检查依然全程生效；一旦命中以下任一情况，**强制中止或降级回弹窗确认**：

- **异常 Git 状态**：非 Git 仓库、存在未解决冲突、正在 `merge`/`rebase`/`cherry-pick`/`revert`、或游离 `HEAD`。
- **疑似敏感密钥**：提前扫描暂存区、工作区、未跟踪文件及待推送本地提交中的 `.env*`、API Key/Token、私钥（待推历史 commit 含密钥直接阻断推送；未提交文件要求确认排除/取消暂存或中止；绝不输出明文密钥）。
- **分支与远端风险**：分支处于 `behind` / `diverged` 状态、无 remote 或存在多个 remote、或指定的分支名未精确匹配/需新建。
- **混合暂存歧义**：同时存在已暂存与未暂存/未跟踪改动，且用户未明确指定 `staged` 或 `all`。
- **零写入护栏**：未完成所需确认（或未通过完整安全校验的 `auto`）前绝不执行 Git 写入，严禁 `--force` 强推，中途取消不改动暂存区与分支。

## 安装方式

### 一键跨平台安装

```bash
npx skills add fengweijun-code/git-sync-push-lite
```

### Google Antigravity

```bash
# 单项目安装（macOS / Linux / Git Bash）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git .agents/skills/git-sync-push-lite

# 全局安装，所有项目可用（macOS / Linux / Git Bash）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git ~/.gemini/config/skills/git-sync-push-lite
```

```powershell
# 全局安装，所有项目可用（Windows PowerShell）
git clone https://github.com/fengweijun-code/git-sync-push-lite.git "$env:USERPROFILE\.gemini\config\skills\git-sync-push-lite"
```

### 其他兼容 Agent Skills 的工具

将本仓库克隆或复制到对应工具的 skills 目录即可——例如 **Claude Code** 的 `.claude/skills/git-sync-push-lite` 或 `~/.claude/skills/git-sync-push-lite`，**Codex** 的 `.agents/skills/git-sync-push-lite` 或 `~/.codex/skills/git-sync-push-lite`，以及 **Cursor** 的 `.cursor/skills/git-sync-push-lite`。

## 核心特性

- **仅显式调用**：只有输入 `/git-sync-push-lite`（或直接点名）时才会加载，平时正常对话不会自动误触发。
- **快慢自由，透明可控**：支持 `step`、`fast`、`auto` 与局部槽位预填，任何预填或跳过都会在执行前用一行回显生效配置。
- **智能变更审查**：
  - 针对 `.ipynb` Notebook 过滤 `execution_count` 和元数据噪音，按单元格展示代码与 Markdown 差异。
  - 对 lockfile 与自动生成文件默认仅展示 `git diff --stat` 行数统计，避免撑爆上下文。
  - 妥善处理真实仓库边界：尚无首次 commit（无 `HEAD`）、仅推送模式（有待推本地提交或未发布分支）、无远端仓库，以及切换分支后对实际推送范围的二次校验。
- **跨 Agent 与多语言自适应**：优先调用宿主 Agent 原生交互选择组件（不支持时自动回退为编号选项），并自动匹配你的对话语言。

## 工作流概览

0. **显式意图预填（可选）**：仅解析本次调用中的显式槽位与预设（`fast` / `auto` / `scope` / `diff` / `message` / `target`），执行防误判与优先级规则，并单行回显生效配置。
1. **检查与汇总**：拦截异常 Git 状态，筛查未提交改动与待推提交中的敏感信息，先处理 `behind`/`diverged` 跟踪状态，汇总改动或进入仅推送模式。
2. **确认范围与按需 Diff**：处理混合暂存范围（排除后为空则直接停止，绝不静默扩大范围），并按需按文件完整展示范围内的代码差异。
3. **确定提交信息**：若未直接指定原文，则基于确认范围起草英文 Conventional Commits 提交信息，支持确认、修改、手动填写或取消。
4. **确认目标分支**：列出已有分支与远端，支持推送当前分支、切换/新建分支（防拼错匹配 + 切换后二次安全校验）、仅本地提交或取消。
5. **执行并校验**：按确认切换分支，核验暂存区不包含已排除敏感文件，通过无 BOM UTF-8 临时文件安全提交，执行推送（若仅 push 失败会明确提示本地已提交成功及 Commit ID），最后汇报完整结果。

> **使用提示**
> - **指定回复语言**：在已有对话中调用时，会自动沿用你此前的对话语言（忽略粘贴的代码和日志）。在全新空白对话中仅输入 `/git-sync-push-lite` 默认使用英文；如需第一步就以中文或其他语言回复，在命令后附带简短提示词即可（例如 `/git-sync-push-lite 同步`、`/git-sync-push-lite 快速` 或 `/git-sync-push-lite en français`）。
> - **随时回退修改**：在进入最终执行（第 5 步）前不会执行任何 Git 写入。若中途改变主意，直接回复要求修改前面步骤即可，零副作用。
> - **安全说明**：本 Skill 为纯 Markdown 指令，依赖模型遵循而非硬编码 Git Hook；重要仓库仍建议配合 `.gitignore` 与远端分支保护规则共同使用。

## 开源协议

[MIT](./LICENSE)
