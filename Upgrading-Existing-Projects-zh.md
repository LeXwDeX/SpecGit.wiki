# 老项目升级与 Agent Hooks

本页适用于已经使用 SpecGit v1、较早的 SpecGit 2，或需要在 Codex、Claude Code、OpenCode 中启用 SpecGit 2.1 的仓库。全局安装只提供 CLI、Skill、全局说明和已注册的宿主钩子；每个老项目仍须单独检查或迁移。

## 1. 确认 CLI 与项目状态

在仓库根目录运行：

```sh
specgit --human --version
specgit status --json
specgit init --check --json
```

确认 PATH 指向 2.1.x，并阅读 `init --check` 返回的平台能力、诊断和恢复建议。退出码 0 只代表命令执行成功，不代表交付已经完成。

## 2. 刷新已有 SpecGit 2 项目

先预览项目文件变化：

```sh
specgit init --provider github --dry-run --json
```

确认预览后应用：

```sh
specgit init --provider github --json
```

GitLab 项目将 `github` 改为 `gitlab`。初始化会维护 `.specgit.yaml`、项目 Agent 指南及本地排除规则；它不会授权 Issue、PR/MR、推送或合并操作。

## 3. 从 v1 迁移

v1 的 `finish`、`accept`、`bind`、`unbind` 和 `init --force` 已退役。准备完整的 v2 声明文件，然后先执行只读预览：

```sh
specgit migrate --config-file /path/to/v2-config.yaml --json
```

检查待退役文件、保留内容和事务摘要。只有在预览内容准确后，才使用输出中的精确摘要应用同一事务：

```sh
specgit migrate \
  --config-file /path/to/v2-config.yaml \
  --apply \
  --expect '<preview-digest>' \
  --json
```

本地清单在两次命令之间发生变化时，旧摘要会失效，必须重新预览。迁移事务可以按照命令输出的回滚信息恢复。

## 4. 全局 Agent 集成

Codex 与 OpenCode 的全局资产可以一起预览和安装：

```sh
specgit setup \
  --provider github \
  --register-codex \
  --register-opencode \
  --dry-run \
  --json
```

检查预览后移除 `--dry-run`。`--register-opencode` 安装 OpenCode Skill 和全局 Agent 指南。

### Claude Code

Claude Code 使用带 `hooks` 外层对象的 `settings.json`：

```sh
specgit setup \
  --provider github \
  --register-claude \
  --claude-settings "$HOME/.claude/settings.json" \
  --dry-run \
  --json
```

### 使用 Claude 协议的 OpenCode

部分 OpenCode 发行版兼容 Claude hook 事件和输入输出协议，但从专用的 `~/.config/opencode/hooks.json` 加载配置。该文件通常要求 `PreToolUse`、`PostToolUse`、`SessionStart` 和 `Stop` 等事件直接位于 JSON 顶层，而 Claude `settings.json` 使用 `{ "hooks": { ... } }` 外层对象。

SpecGit 2.1.0 的 `--register-claude` 面向 Claude `settings.json`，不能直接指向这种 OpenCode 裸格式文件，否则会生成 OpenCode 不读取的嵌套 `hooks` 键。对此类 OpenCode：

1. 先用 `--register-opencode` 安装 Skill 与全局指南。
2. 将 SpecGit 生成的 `PreToolUse`、`PostToolUse`、`SessionStart`、`Stop` 数组合并到 OpenCode `hooks.json` 顶层。
3. 保留原有 matcher、DCG、memory 等钩子，不要覆盖整个文件。
4. 验证 JSON 后重启 OpenCode；全局 `hooks.json` 通常需要重启才能生效。

`PreToolUse` 在写文件或执行相关工具前检查 Issue 工作上下文；`PostToolUse` 记录变化并启动有界观察；`SessionStart` 注入当前上下文；`Stop` 在会话结束时给出待办或注意事项。宿主钩子提供及时反馈，但不能替代 Git 门禁。

## 5. 安装项目 Git 门禁

需要与 Agent 宿主无关的强制检查时，在每个仓库安装两个 Git hook：

```sh
specgit guard --stage pre-commit --install --json
specgit guard --stage pre-push --install --json
```

`pre-commit` 检查本地 Issue checkpoint，`pre-push` 按每个待推送分支再次验证并把标准输入转交给已有 shell hook。SpecGit 会合并自己拥有的区块，不应覆盖 Husky 或其他现有 hook。使用 `guard --uninstall` 时只移除 SpecGit 记录的区块。

## 6. 开发流程

开始实现前先查重并选择完整 Issue：

```sh
specgit issue 'feat: concise title' --inspect --json
specgit issue 'feat: concise title' --dry-run --json
```

Issue 必须描述 Why、Scope、Approach 和 Acceptance。创建或接管 Issue 后再修改文件。实现、验证、提交并推送真实变更后，使用 `specgit pr --dry-run` 预览原生草稿请求，再创建或接管 PR/MR。最终完成仍以平台读回的目标分支合并和所有关联 Issue 关闭为准。
