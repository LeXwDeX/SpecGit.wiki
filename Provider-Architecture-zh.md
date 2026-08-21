# Provider 架构

SpecGit 从两个 TypeScript 接缝推导验收，背后是一条产品契约：**forge 证据只通过已认证的 CLI 流动**（GitHub 用 `gh`，声明的 GitLab 用 `glab`），**git 事实只来自本地 git**。没有直接的 REST 客户端，不存储、不记录任何 token。

## 两个端口

### `GitPort` —— `src/gitfacts/port.ts`

本地 git 事实与交付引导的写操作，生产实现是 `LocalGitAdapter`（`src/gitfacts/local.ts`）。

| 成员 | 职责 |
| --- | --- |
| `facts` | 仓库、根目录、分支、HEAD sha、脏状态、worktree 布局、origin URL、上游漂移。供上下文与漂移关卡使用。 |
| `headContains` | 完整十六进制对象 id 在本地 HEAD 历史中的祖先或等价包含关系；证明已合并交付的血缘。 |
| `checkoutOrCreateBranch` | 引导写操作：检出交付分支，不存在时从 HEAD 创建。 |
| `commitFile` | 引导写操作：以 pathspec 限定提交单个状态文件；文件未变则成功空操作。 |
| `pushBranch` | 引导写操作：带上游推送交付分支（`git push -u`）。 |
| `remoteDefaultBranch` | 用作 PR base 的 `origin/HEAD`；回退为 `main`。 |
| `hooksPath` | git 实际使用的钩子目录（感知链接 worktree 与 `core.hooksPath`）。 |

### `ForgeProvider` —— `src/github/port.ts`

平台无关的 forge 证据与变更，由两个面组合而成：

- **`ForgeReadPort`** —— 证据收集与交付生命周期操作：`preflight`、`getIssue`、`getOpenIssueNumbers`、`getOpenIssues`、`getPr`、`getCheckRuns`、`createIssue`、`createDraftPr`、`listOpenPrsByHead`、`addIssueComment`。
- **`ForgeAdminPort`** —— 分支保护与自动合并管理：`getBranchProtection`、`enableBranchProtection`、`getRepoAutomerge`、`enableRepoAutomerge`。

`ForgeProvider = ForgeReadPort & ForgeAdminPort`。端口没有可选成员：每个方法都支撑一个关卡或引导决策，且都返回 `Evidence` 封套 —— 运行时失败是被分类的证据，fail-closed，绝不静默跳过。#169 之前的旧名 `GitHubProvider` 仍作为废弃兼容别名导出。

## 适配器

| 实现 | 文件 | 平台 |
| --- | --- | --- |
| `GhCliGitHubProvider` | `src/providers/github/gh-cli.ts` | GitHub —— 证据经已认证的 `gh` CLI |
| `GlabProvider` | `src/providers/gitlab/glab-cli.ts` | 自建 GitLab —— 证据经已认证的 `glab` CLI |
| `PlatformRoutingProvider` | `src/providers/routing.ts` | 生产组合 —— 按调用分发 |
| `LocalGitAdapter` | `src/gitfacts/local.ts` | 本地 git（实现 `GitPort`） |

两个 forge 适配器共享位于 `src/providers/cli-spawn.ts` 的 CLI 派生传输层，并按平台镜像同一套失败分类：`gh_missing` / `gh_unauthenticated` / `gh_transport`，以及 `glab_missing` / `glab_unauthenticated` / `glab_transport`（外加自建版本窗口专用的 `gitlab_version_unsupported`）。全部是退出码 3，fail-closed。

## 路由

生产组合只接一个 `PlatformRoutingProvider`。每次 provider 调用都按 ref 的**平台标记**分发：

```text
parseRepoRef(origin, declaration) → { owner, repo, platform: "github" | "gitlab" }
                                            │
                ┌───────────────────────────┴───────────────────────────┐
                ▼                                                       ▼
        GhCliGitHubProvider (gh)                                GlabProvider (glab)
```

- 只有当 origin 与 `spec_git/providers.yaml` 声明（主机和端口）匹配时，ref 才会被标记为 `platform: gitlab`。平台是声明出来的，不是猜出来的。
- 声明为 GitLab 的 origin，其 issues、MR 与流水线 job 经 `glab` 流动；其余一切 GitHub 流量经 `gh`。任何 `gh` 调用都看不到 group/subgroup 形式的 ref。
- `classifyPlatform(originUrl)`（`github | gitlab | unknown` 启发式）只用于诊断和交互提问 —— 它从不解析 ref，也从不授予 provider 能力。
- 未声明的 GitLab 形态 origin 会 fail-closed 为 `gitlab_unsupported`；`specgit doctor` 在 `origin` 探测项中报告它。

## 契约纪律

- 两个端口在接口旁都有编译期检查的成员清单（`GIT_PORT_MEMBERS`、`FORGE_PROVIDER_MEMBERS`、`FORGE_READ_PORT_MEMBERS`、`FORGE_ADMIN_PORT_MEMBERS`）；契约测试把文档中的表格与这些清单逐成员钉死。
- 新增必需成员在设计上就是编译破坏性的：一次交付同时更新端口、每个实现、清单和文档。
- 可选成员只存在于证据事实上（如 `IssueFact.title`），绝不在端口方法上，且每个都写明了回退行为。
- 废弃流程：标记 `@deprecated`，保留一个版本的重叠期，然后一次交付同时移除端口、实现、清单和文档。

---

英文版：[Provider-Architecture](Provider-Architecture)
