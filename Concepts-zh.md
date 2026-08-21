# 核心概念

SpecGit 背后的核心思想及其组织方式。实际用法见[快速上手](Getting-Started-zh)；命令细节见 [CLI 参考](CLI-Reference-zh)。

## 哲学

```text
证据，而非断言   —— 验收从 git、PR 与 CI 事实推导
宁可未知，绝不侥幸 —— 任何无法验证的都是“未知”，绝不是“通过”
git 即契约       —— 分支、PR 与检查就是交付物本身
```

SpecGit 不管理计划、规格或任务列表。当 SpecGit 审视你的工作时，工作已经以分支、issues、pull request 和 CI 检查的形式存在。SpecGit 唯一的职责是 —— 基于真实证据 —— 验证交付是否完成。一份写着"已完成"的清单不是证据；PR 头提交上一个绿色的必需检查才是。

## 交付绑定聚合

每次交付是一个聚合，由单个记录文件（`.specgit.yaml`）声明，外加它指向的事实：

| 部分 | 是什么 | 在哪里 |
| --- | --- | --- |
| 交付 | 工作的 kebab-case 标识（`add-login-flow`） | 记录 |
| 执行上下文 | 工作发生的位置：分支，或链接 worktree 加其分支 | git 实时状态 |
| Issues | 交付关闭的 1..N 个 forge issue 编号 | 记录 → forge |
| Pull request | 恰好一个合并该交付的 PR（或 MR） | 记录 → forge |
| 必需检查 | 必须在 PR 头上通过的 CI 检查名 | 策略 → forge |

记录负责声明；git 与 forge 负责证实。验收意味着每个部分都与真实状态核对通过。

**一个 PR 可以关闭 N 个 issue。** `issues` 是一个列表：单个 PR 可以关闭任意数量的 issue（`Closes #123`、`Fixes #124`……）。每个绑定 issue 都必须被 PR 的关闭引用关闭 —— 哪怕缺一个，验收也会失败并列出缺失的编号。

## Issue 粒度：一个 issue = 一个 WHY

一个 issue = 一个可独立验证的 WHY。如果交付物无法凭自身证据验证，绑定前先拆分。一次交付把 N 个 issue 绑定到一个关闭它们的 PR 上 —— 但每个 issue 都必须作为工作理由独立成立。

## 执行上下文：分支或 worktree

执行上下文在**评估时从 git 实时状态解析** —— 从不作为标志传入，也从不只凭记录认定。

- `kind: branch` —— 记录指定一个分支。任何当前位于该分支上的检出都满足条件。
- `kind: worktree` —— 记录指定一个便携**标签**加一个分支。当前检出必须是一个链接 worktree，其标签（经 `git worktree list`）解析到该分支。

如果 HEAD 处于 detached 状态、实时分支与记录不一致，或 worktree 标签无法解析，上下文关卡会以精确的错误码失败。没有"相信我"模式。

## 三层文件模型

```text
仓库根目录/
├── spec_git/
│   ├── policy.yaml      # required_checks —— 所有交付共享
│   └── providers.yaml   # 可选的平台声明（声明的 GitLab 主机）
└── .specgit.yaml        # 本次交付的绑定 —— 提交在交付分支上
```

| 层级 | 文件 | 再生 / 生命周期 |
| --- | --- | --- |
| **权威文件** | `spec_git/policy.yaml`、`.specgit.yaml`、`spec_git/providers.yaml` | 手工维护；像代码一样版本化 |
| **派生护栏** | `.github/workflows/specgit-accept.yml`、`AGENTS.md`/`CLAUDE.md` 受管区块 | 用 `specgit init --force` 重新生成；绝不手工编辑 |
| **本地集成** | 守卫钩子、`setup` 入口 | Agent 便利设施，非破坏性合并，绝不作为验收输入 |

- **策略**（`spec_git/policy.yaml`）：项目级契约 —— 每次交付必须通过的 CI 检查名列表。由 `specgit init` 创建。
- **记录**（`.specgit.yaml`）：交付级绑定。由 `specgit issue` 写入（脚本别名：`bind`），由 `specgit unbind` 删除。重写时保留未知键。

不存在其他状态。没有产物目录、没有缓存、没有全局存储。根目录发现用 `git rev-parse --show-toplevel` —— SpecGit 只能在 git 仓库内、且在其根目录运行。

## 验收是推导出来的，从不存储

交付状态 —— `unbound`、`draft`、`bound`、`accepted`、`rejected`、`unknown` —— 在**每次调用时计算**。没有任何持久化，因此状态永远不会偏离现实。

评估按顺序执行十一个关卡，从最廉价的本地事实到 forge 实时证据：

1. 记录存在且有效
2. 策略存在且有效
3. 完整性（≥1 个 issue，恰好 1 个 PR）
4. 上下文与 git 实时状态匹配
5. origin 解析到一个 forge 仓库
6. Provider 可达且已认证
7. Issues 存在（且是 issue，不是 PR）
8. 顺序 —— 启用 `ordered_issues` 时，没有编号更小的 open issue 排在本次交付之前
9. PR 存在、处于 open 或已合并状态、头与上下文分支匹配、同一仓库
10. PR 正文关闭每个绑定 issue
11. 每个必需检查都在 PR 头提交上为绿

关卡之间短路；单个关卡内收集并报告所有失败。

## Fail-closed

每一份证据要么成功收集，要么就是失败 —— 没有静默跳过。

- 所有证据已收集、至少一个关卡失败 → **拒绝**（退出码 1），附完整证据。
- 证据无法收集（记录/策略缺失或无效、provider CLI 缺失、未认证、传输错误、不在 git 仓库）→ **未知**（退出码 3）。
- 每个关卡都带证据通过 → **通过**（退出码 0）。仅此而已。

值得了解的推论：

- 离线运行 `specgit finish`（别名 `accept`）可能返回 `unknown`，但绝不会返回 `accepted`。按设计，验收必须有 provider 参与。
- 脏工作区会作为证据被报告，但绝不影响验收 —— 验收针对的是 PR 头，不是你本地的修改。
- 如果你的本地 HEAD 与 PR 头不同，会收到一条信息性的 `local_head_stale` 警告；检查在 **PR 头提交**上评估，因为那才是要被合并的东西。

## SpecGit 刻意不是什么

- 不是规格框架：没有提案、规格、设计或任务产物。
- 不是 git 包装器：它只读取 git 事实；绝不重写历史或触碰你的分支。
- 不是 issue 跟踪器或 CI 系统：它对着 forge 和你现有的 CI 做验证。
- 不是插件平台：`init` 只创建策略和护栏。

---

英文版：[Concepts](Concepts)
