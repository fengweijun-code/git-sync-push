# git-sync-push-lite

[English](./README.md) | 简体中文

> **Automate execution, preserve human authority.** — 自动化执行，保留人的决策权。

面向 AI 编程 Agent（**Antigravity**、**Claude Code**、**Cursor**、**Codex** 及其他兼容 [Agent Skills](https://agentskills.io) 标准的工具）的轻量纯 Markdown 交互式 Git 审查、提交与推送 Skill。

仅约 60 行纯 Markdown 指令、零可执行脚本，并通过严格的确认护栏避免 Agent 在未经确认的情况下擅自暂存、提交或强推代码。

## 核心特性

- **仅显式调用**：只有输入 `/git-sync-push-lite`（或直接点名）时才会加载，平时正常对话不会自动误触发。
- **确认前零写入护栏**：将所有 Git 写入操作（`checkout`、`reset`、`add`、`commit`、`push`）统一延迟到最终确认之后，禁止 `--force` 强推，并避免在输出中回显明文密钥。
- **智能变更审查**：
  - 提前扫描暂存区、工作区、未跟踪文件及待推送本地提交中的潜在敏感信息（`.env*`、API Key/Token、私钥等）。
  - 针对 `.ipynb` Notebook 过滤 `execution_count` 和元数据噪音，按单元格展示代码与 Markdown 差异。
  - 对 lockfile 与自动生成文件默认仅展示 `git diff --stat` 行数统计，避免撑爆上下文。
  - 妥善处理真实仓库边界：尚无首次 commit（无 `HEAD`）、无远端仓库、部分暂存与未暂存共存、已有未推送本地提交等场景。
- **跨 Agent 与多语言自适应**：优先调用宿主 Agent 原生交互选择组件（不支持时自动回退为编号选项），并自动匹配你的对话语言。

## 工作流概览

1. **检查与汇总**：检测非 Git 仓库及异常状态（冲突、进行中的 rebase/merge、游离 `HEAD`），筛查敏感信息，汇总分支/远端状态、变更文件与待推送提交。
2. **确认范围与按需 Diff**：若部分已暂存改动与未暂存改动共存，先确认提交范围；随后询问是否按文件完整展开范围内的代码差异。
3. **确定提交信息**：基于已确认范围直接起草英文 Conventional Commits 提交信息，一次弹窗即可选择确认、修改、手动原样输入或取消。
4. **确认目标分支**：列出当前已有分支/远端，支持推送当前分支、切换/新建分支（带防拼错分支名匹配）、仅本地提交或取消。
5. **执行并校验**：按确认执行分支切换，核验暂存区不包含已标记敏感文件，通过无 BOM UTF-8 临时文件安全提交，执行推送并汇报 Commit ID 与最终状态。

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

## 使用方法

先将你的 Git 项目打开为当前工作区（或在仓库目录内启动 Agent），然后在对话框中输入（在 Codex 中也可使用 `$git-sync-push-lite`）：

```text
/git-sync-push-lite
```

> **使用提示**
> - **指定回复语言**：在已有对话中调用时，会自动沿用你此前的对话语言（忽略粘贴的代码和日志）。在全新空白对话中仅输入 `/git-sync-push-lite` 默认使用英文；如需第一步就以中文或其他语言回复，在命令后附带简短提示词即可（例如 `/git-sync-push-lite 同步`、`/git-sync-push-lite en français` 或 `/git-sync-push-lite en español`）。
> - **随时回退修改**：在进入最终执行（第 5 步）前不会执行任何 Git 写入。若中途改变主意（例如想补看完整 diff 或修改提交信息），直接回复要求退回上一步即可。
> - **安全说明**：本 Skill 为纯 Markdown 指令，依赖模型遵循而非硬编码 Git Hook；重要仓库仍建议配合 `.gitignore` 与远端分支保护规则共同使用。

## 开源协议

[MIT](./LICENSE)
