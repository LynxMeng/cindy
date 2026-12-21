---
description: 按 Cindy 仓库规范只读审查当前改动
agent: plan
---
对当前 Cindy 仓库改动做一次只读 code review。附加关注点：$ARGUMENTS

如果参数中包含 PR 编号或 PR 链接，优先审查对应 PR；否则审查当前工作区改动。

执行步骤：
1. 阅读根目录 `AGENTS.md`、`REVIEW.md`、`.github/PULL_REQUEST_TEMPLATE.md` 和 `docs/dev-rules/rule-index.md` 中与改动相关的规则。
2. 确定审查对象并收集 diff：
   - 工作区改动：运行 `git status --short`、`git diff --stat`、`git diff`、`git diff --check`。
   - 指定 PR：用 `gh pr view` / `gh pr diff` 获取 PR 元信息、正文和真实 diff；不要为了 review 把主分支 merge/rebase 进当前分支。
3. 运行 `pnpm rules:changed`（不可用时用 `node scripts/rule-index.mjs changed`）找出命中的规则文档，按需阅读。
   - 若本地基线可能过期，只用 `git fetch` 更新远端引用，并用 `gh pr diff` 或 `git merge-base <base> <PR head>` 确认真实改动；主远端可能是 `origin/main` 或 `upstream/main`。
4. 按 `REVIEW.md` 口径审查，不重复机械门禁，重点看机器查不到的部分：跨端 wire 兼容、device-link 故障半径、存量插件升级兼容、DB schema/migration、异常吞咽与本机可排查性、权限/安全/用户数据、设计规范、测试覆盖、回归边界和 PR 范围。
5. 严重度映射：
   - 仓库 P0（红线/崩溃/数据丢失/跨平台失效/安全/存量插件破坏）→ 标 `P1`，阻断合并
   - 仓库 P1（明显 bug/规范违反/影响面遗漏）→ 标 `P2`，本次必须修
   - 仓库 P2（可选优化/风格偏好）→ 一般不上报（服务器通道共享容量真实缺陷除外）
6. 检查 PR 规范：标题 `<type>(<scope>): ...`、范围/明确不包含/用户可见变化/breaking change、UI 设计规范引用、验证命令与结果、未执行项、风险分类与回滚、每个 commit 的 DCO 签名、无凭证/无关文件/意外 submodule 变化。
7. 输出：
   - Findings：按严重程度从高到低，附文件路径和行号、触发条件、建议修复
   - Rule coverage：检查了哪些规则，是否有遗漏
   - Verification：实际运行了什么、没运行什么
   - Intent alignment：改动是否符合 PR 描述和关联 issue，是否有未落实要求
   - Overall：是否可合并，是否还有阻塞项

要求：只读，不修改文件，不提交，不推送。中文 PR 用中文，英文 PR 用英文。
