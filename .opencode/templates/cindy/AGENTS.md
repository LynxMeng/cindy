# Cindy 仓库贡献流程补充规范

> 使用方式：在 `makecindy/cindy` 检出中，将本文件内容追加到仓库根的 `AGENTS.md` 末尾，或放入项目本地指令并通过 `instructions` 加载。不要覆盖上游原有的 `AGENTS.md`。
>
> 本文只补充贡献工作流；仓库现有的工程规则、`REVIEW.md`、`CONTRIBUTING.md`、PR 模板和 `docs/dev-rules/**` 仍是最终依据。

## 提交前必须遵守

- 从最新主分支创建短生命周期分支，保持一个 PR 只解决一个清晰问题；不直接推 `main`。开始前先 `git fetch` 最新主分支（直接 clone 上游用 `origin/main`，个人 fork 工作流用 `upstream/main`，以实际 remote 为准）。
- 看 PR 时用 `gh pr diff` 或 `merge-base(<base>, PR head)` 查看真实改动，不为了 review 把主分支合并进 PR；改已有 PR 时没有冲突、基线过旧或维护者要求就不要主动同步主分支。确有需要时优先 `git merge`，已有 review 的分支避免 rebase 和 force-push。
- 改动路径前运行 `pnpm rules:for <路径…>`，提交前运行 `pnpm rules:changed`，阅读命中的 `docs/dev-rules/**` 规则。
- 高风险面先确认：system prompt、updater/downloader、跨端 wire 协议、SQLite schema/migration、存量插件兼容、Pi/ACP 引擎、日志脱敏、权限/安全/用户数据。
- 大型架构、协议、数据库 migration、权限或用户数据变更先开 issue 讨论；产品能力/核心路径/大改动可能需要维护者确认（product gate / `awaiting-discussion`）。
- 不提交凭证、token、`.env`、个人数据、生成数据库、构建缓存、无关生成文件或意外 submodule 指针变化。
- 每个 commit 使用 `git commit -s`（DCO）；运行 `pnpm check:dco` 自查。漏签优先追加补签 commit，不改写已有 review 的历史。

## 问题修复与验证

- 先确认根因再修改，做最小且符合项目风格的改动，不顺手重写无关代码。
- 修复 bug 时添加或更新回归测试；排错结论、不变量和回归边界优先固化为测试、类型约束或 `scripts/check-*.mjs` 静态门禁。
- 运行相关定向测试、类型检查、lint 和适用的门禁；常用命令：
  - `pnpm test:unit:related`
  - `pnpm --filter <包名> typecheck`
  - `pnpm check:engineering-guards`
  - `pnpm check:test-hygiene`
  - `pnpm --filter desktop db:validate`
  - `pnpm check:i18n`
  - `pnpm check:host-channels`
  - `pnpm check:dev-docs`
  - `pnpm check:dco`
- PR 中写实际执行的命令和结果；未执行的验证必须说明原因，不把静态推断写成实机验证。
- 涉及 UI 时引用 `docs/design-rules/DESIGN.md` 的具体章节；按模板使用 `pnpm ui:check --changed --theme all`（必要时加 `--compare` 或 `--focus`）和 `pnpm ui:check:publish` 生成并贴入截图段落。

## PR 规范

- 标题格式：`<type>(<scope>): <简短描述>`；type 可用 `feat` / `fix` / `refactor` / `perf` / `chore` / `docs` / `test` / `revert` / `build` / `ci`。
- 按 `.github/PULL_REQUEST_TEMPLATE.md` 完整填写：摘要与原因、变更类型、范围（关联 issue、包含、明确不包含、用户可见变化、breaking change）、UI 变化与设计规范、自动验证、手工验证、未执行的验证、风险分类、影响与回滚、提交前检查。
- 主动写清“包含什么 / 不包含什么 / 风险是什么 / 怎么回滚”，超出当前范围的问题拆成新 issue。
- 实现社区 Issue、X 或 Discord 反馈时，确认可公开的署名，添加 `.github/feedback-credits/<PR 编号>.json`，并使用 `node scripts/feedback-credits.mjs commit "<message>"` 提交。
- 推送和创建 PR 前先检查 `git status` / `git diff` / CI 门禁；不要 force-push。

## Review 与合并

- 按 `REVIEW.md` 口径处理 review：仓库 P0 → 评论 `P1`（阻断合并）；仓库 P1 → 评论 `P2`（本次必须修）；仓库 P2 一般不上报（服务器通道共享容量真实缺陷除外）。
- 对每条 review 评论回复、修改并 resolve thread；自动 review 在存在未 resolve thread 时会跳过。
- 中文 PR 用中文，英文 PR 用英文；如实区分已验证、未验证和仅代码推断的结论。
- 等待 CI 和 review，不直接向 `main` 推送；默认 squash 合并，除非维护者使用 `merge:keep-commits`。
