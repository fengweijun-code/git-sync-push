# git-sync-push

交互式 Git 修改总结、审查与提交推送 Skill（适用于 Google Antigravity）。

## 功能特点

- **显式调用**：仅在输入 `/git-sync-push` 时执行，不在普通对话中误触发。
- **修改总结与按需展示**：自动汇总变更（支持 `.ipynb` 单元格级对比与敏感信息前置筛查），按用户选择决定是否展示完整修改。
- **双重确认护栏**：支持 Agent 自动生成或手动编写 Commit Message，提交前强制核对提交说明与目标分支。

## 安装

```bash
# 安装到单个项目
git clone https://github.com/fengweijun-code/git-sync-push.git .agents/skills/git-sync-push

# 或安装到本机全局（所有项目通用）
git clone https://github.com/fengweijun-code/git-sync-push.git ~/.gemini/config/skills/git-sync-push
```

## 使用

在聊天输入框中输入：

```text
/git-sync-push
```
