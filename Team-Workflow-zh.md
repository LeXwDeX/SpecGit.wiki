# 团队协作流程

SpecGit 的一切对一个人或二十个人都一样有效。团队场景下变化的是协调：谁的策略是权威的、一次交付如何映射到分支与 PR、评审到底评审什么。

## 一次交付 = 一个分支 + N 个 issue + 一个 PR + 必需检查

这个聚合既是团队的工作单元，也是验收单元：

- **分支或 worktree。** 交付发生在一个分支上；该分支上的并行检出（worktree）等价。任何交付都不跨分支。
- **Issues。** 交付"为了什么"全部是记录里的 issue 编号 —— 一个或多个。issue 承载意图与范围；SpecGit 只验证它们存在且被 PR 关闭。
- **一个 PR。** 交付恰好通过一个 pull request 合并。其正文中的关闭引用是回到 issues 的契约性链接。
- **必需检查。** 策略是"CI 通过"的共同定义 —— 一份检查名列表，由分支保护和 SpecGit 以同样方式执行。

## 策略即团队契约

`spec_git/policy.yaml` 提交在默认分支上，像代码一样评审：

- 新增一个必需检查（比如新的安全扫描）是一个 PR，同时修改策略**和**分支保护设置。合并后，每次交付都必须通过新检查才能被验收。
- 移除必需检查同样审慎 —— SpecGit 对空列表 fail-closed，因此没有人能悄悄把验收变成空操作。

## 交付生命周期

```text
issue 创建 --> specgit issue（分支 + 草稿 PR + 记录）--> 提交 --> 推送
                                                                            |
        specgit finish <--- 关闭引用 + 检查全绿 <---------------------------+
              |
              |-- 通过 --> 合并 --> specgit unbind（或删除 .specgit.yaml）
              |-- 拒绝 --> 按关卡指出的问题修复，重新运行 finish
              +-- 未知 --> 修复记录/策略/认证，重新运行 finish
```

记录（`.specgit.yaml`）提交在交付分支上，绑定随工作一起流动：任何检出该分支的人 —— 包括在自己机器上的 worktree —— 都能运行 `specgit status` 和 `specgit finish`，得到同样的结论。

## PR 流程

1. `specgit issue "<type>: <title>"` 创建 issues、分支和**草稿** PR，正文为确定性脚手架（每个绑定 issue 一行 `Closes #n`，然后是 Why / What changed / Evidence / Checklist 小节）。
2. 交付过程中填写脚手架各小节。占位符是建议性的 —— 关闭引用是唯一的正文关卡。PR 正文在创建时写入一次；没有任何 SpecGit 命令会编辑已有 PR 正文，仓库自己的 PR 模板也从不被读取。
3. 草稿 PR 永远无法通过验收（`pr_draft`）：运行 `specgit finish` 前先把 PR 标记为可评审 —— GitHub 用 `gh pr ready <number>`，GitLab 用 `glab mr update <number> --ready`。
4. CI 门禁（`.github/workflows/specgit-accept.yml`）在每个 PR 上运行 `specgit finish --json`。保持 `Closes #n` 引用完好；修改 PR 正文、头分支或 CI 之后，重新运行 `specgit finish`。
5. 本地用 `specgit finish` 收尾：退出码 `0` 是唯一的"完成"。退出码 `1` = 按关卡指出的问题修复；退出码 `3` = 先修环境（`specgit doctor`）。绝不为了让结论通过而弱化 `spec_git/policy.yaml`。

## 评审评审什么

验收回答"交付是否完成且已验证？"评审回答"这个交付该不该存在？"因此评审者看的是：

1. 关联的 issues（来自记录的 `issues`）—— 范围对吗？
2. 差异 —— 常规的工程评审。
3. 绑定本身 —— PR 真的关闭了那些 issue 吗？被评审的是不是上下文分支？

SpecGit 把记账工作从评审中移除（没有任务清单要审计，没有产物状态要信任），留下实质内容。

## 好用的惯例

- **分支命名。** 怎么都行；`<type>/<issue>-<slug>`（如 `fix/124-flaky-tests`）让上下文自描述，并与 worktree 标签匹配。
- **早绑定，后补全。** 只有 issues 没有 PR 的记录是合法的草稿；`specgit status` 会如实显示。早绑定让交付可被发现。
- **每次 CI 运行后重跑 `finish`。** 结论是关于*此刻*的事实；对话中也这样对待它（"上次推送时 accept 是绿的"）。
- **合并后删除记录。** 如果合并后的分支还留着，`specgit unbind --yes` 保持干净；绑定在合并时已经完成使命。

---

英文版：[Team-Workflow](Team-Workflow)
