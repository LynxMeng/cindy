---
name: Cindy Contributor Workflow
description: 在 makecindy/cindy 仓库中写代码、修 issue、做 review、准备或提交 PR，以及撰写 issue 时使用。包含 Cindy 的规则索引、PR 模板、DCO、验证门禁、review 闭环和反馈署名要求。
---

# Cindy Contributor Workflow

适用仓库：`makecindy/cindy`（客户端仓，含 desktop/mobile/harmony/host 和共享 packages；服务端在独立仓库，不在本仓改动范围）。

## 核心原则

- **小 PR、单目标、可回滚**：一个 PR 只解决一个清晰问题；大改动先拆 issue 或维护者确认。
- **从最新主分支切短生命周期分支**：不直接推 `main`，不在已进入 review 的分支上强推重写历史。主远端可能是 `origin/main`（直接 clone 上游）或 `upstream/main`（个人 fork 工作流），以实际 remote 为准。
- **同步与基线**：新任务先 `git fetch` 最新主分支，再从最新主分支切出；看 PR 时只 fetch 并用 `gh pr diff` 或 `merge-base(<base>, PR head)` 查看真实改动，不为了看 PR 把 `main` 合并进 PR；改已有 PR 时仅在冲突、基线过旧或维护者要求时同步主分支，已有 review 的分支优先 `merge`，避免 `rebase` 和强推。`git fetch` 是安全的，`pull`/`merge`/`rebase` 前先检查工作区状态。
- **先查规则再动手**：改路径前运行 `pnpm rules:for <路径…>`，提交前运行 `pnpm rules:changed`；更完整的规则见 `docs/dev-rules/rule-index.md`。
- **把结论变成测试和门禁**：回归边界、排错结论或不变量优先固化成自动化测试、类型约束或 `scripts/check-*.mjs` 静态检查。
- **如实报告验证**：PR 中写实际命令和结果；未执行的验证明确写原因，不把静态推断说成实机验证。
- **每个 commit 都要 DCO**：使用 `git commit -s`；本地自查 `pnpm check:dco`。漏签时优先追加补签 commit，不改写已有 review 的历史。
- **不提交敏感内容**：凭证、token、`.env`、个人数据、生成数据库、构建缓存、无关生成文件、意外 submodule 指针变化都不应进入提交。
- **高风险面先确认**：system prompt、updater/downloader、跨端 wire 协议、SQLite schema/migration、存量插件兼容、Pi/ACP 引擎、日志脱敏、权限/安全/用户数据。
- **Issue 先给事实链**：版本、平台、复现步骤、日志（脱敏）、源码位置、期望行为；区分确定事实和假设。
- **安全边界**：未公开的高风险漏洞和真实凭证按 `SECURITY.md` 私下报告；普通缺陷、本机竞态和常规加固可公开提交。
- **Review 闭环**：回复评论、修改代码、resolve thread；超出范围的问题拆成新 issue，不偷偷扩大 scope。
- **反馈署名**：实现社区 Issue/X/Discord 反馈时，添加 `.github/feedback-credits/<PR 编号>.json` 并用 `node scripts/feedback-credits.mjs commit "<message>"` 提交。

## 工作流程

1. **定位与规则**
   - 确认当前目录是 Cindy 仓库，先读根 `AGENTS.md`、`CONTRIBUTING.md`、`REVIEW.md` 和 `.github/PULL_REQUEST_TEMPLATE.md`。
   - 运行 `pnpm rules:changed`；需要按路径查规则时运行 `pnpm rules:for <路径…>` 或 `node scripts/rule-index.mjs changed`。
   - 高风险改动先说明风险并确认；产品能力/核心路径/大改动可能需要维护者确认 issue（product gate）。

2. **修复与回归测试**
   - 阅读现有实现、测试和相关文档，确认根因后再修改。
   - 做最小且符合仓库风格的修复，不顺手重写无关代码。
   - 添加或更新能复现问题的回归测试，并确认修复前失败、修复后通过。

3. **验证**
   - 运行相关定向测试、类型检查、lint 和适用的 `pnpm check:*` 门禁。
   - 常用命令：`pnpm test:unit:related`、`pnpm --filter <pkg> typecheck`、`pnpm check:engineering-guards`、`pnpm check:test-hygiene`、`pnpm --filter desktop db:validate`、`pnpm check:i18n`、`pnpm check:host-channels`、`pnpm check:dev-docs`、`pnpm check:dco`。
   - UI 改动按模板引用 `docs/design-rules/DESIGN.md` 章节；使用 `pnpm ui:check --changed --theme all`（必要时 `--compare` / `--focus`）和 `pnpm ui:check:publish` 生成 PR 截图段落。
   - 明确区分真实设备/平台验证与静态推断、单元测试模拟。

4. **提交与 PR**
   - PR 标题：`<type>(<scope>): <简短描述>`，type 可用 `feat` / `fix` / `refactor` / `perf` / `chore` / `docs` / `test` / `revert` / `build` / `ci`。
   - 按 `.github/PULL_REQUEST_TEMPLATE.md` 完整填写：摘要与原因、变更类型、范围（关联 issue、包含、明确不包含、用户可见变化、breaking change）、UI 变化与设计规范、自动验证（命令+结果）、手工验证、未执行的验证及原因、风险分类、影响与回滚、提交前检查。
   - 每个 commit 使用 `git commit -s`；本地运行 `pnpm check:dco`。
   - 实现社区反馈时，记录公开署名并添加 `.github/feedback-credits/<PR 编号>.json`；提交推荐用 `node scripts/feedback-credits.mjs commit "<message>"`。

5. **Review 与合并**
   - 按 `REVIEW.md` 口径回应 review：仓库 P0 → 评论 P1（阻断）；仓库 P1 → 评论 P2（本次必须修）；仓库 P2 一般不报（服务器共享容量真实缺陷除外）。
   - 处理完全部 review thread 并 resolve；注意自动 review 在存在未 resolve thread 时会跳过。
   - 不重复机械门禁发现的问题；重点检查跨端兼容、故障半径、插件升级兼容、DB schema/migration、异常吞咽与可排查性、权限/安全、设计规范、测试覆盖和 PR 范围。
   - 中文 PR 用中文，英文 PR 用英文。
