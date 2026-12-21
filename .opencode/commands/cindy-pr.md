---
description: 按 Cindy 仓库规范检查、提交、推送并创建 PR
agent: build
---
按 Cindy 仓库规范准备并创建 Pull Request。附加说明/关联 issue：$ARGUMENTS

执行步骤：
1. 确认当前仓库为 `makecindy/cindy`；先检查 `git status`、当前分支、remote 和最近提交，并 `git fetch` 最新主分支（直接 clone 上游看 `origin/main`，个人 fork 工作流看 `upstream/main`，以实际 remote 为准）。若当前在 `main` 或开始新改动，从最新主分支创建短生命周期功能分支；不要覆盖用户已有的无关改动。若是修改已有 PR 且没有冲突、基线过旧或维护者要求，不要主动合并主分支；确需同步时优先 `git merge`，已进入 review 的分支避免 rebase 和 force-push。
2. 阅读根 `AGENTS.md`、`REVIEW.md`、`.github/PULL_REQUEST_TEMPLATE.md`、`CONTRIBUTING.md`；运行 `pnpm rules:changed`（不可用时用 `node scripts/rule-index.mjs changed`），阅读命中的 `docs/dev-rules/**` 规则文档。
3. 确认改动保持单一目标，且没有凭证、token、`.env`、个人数据、生成文件、构建缓存或意外 submodule 指针变化。高风险面（system prompt / updater / 跨端协议 / SQLite migration / 存量插件兼容 / Pi 或 ACP 引擎 / 日志脱敏 / 权限或用户数据）必须在 PR 中明确说明；未确认的大改动先停下来讨论、建议拆 issue 或等待维护者确认。
4. 确认修复有回归测试；运行最相关的定向测试、类型检查、lint 和适用的 `pnpm check:*` 门禁（如 `check:engineering-guards`、`check:test-hygiene`、`db:validate`、`check:i18n`、`check:host-channels`、`check:dev-docs` 等）；记录实际命令和结果。不得伪造结果或把未执行写成通过。
5. 若涉及 UI：按模板填写引用的 `docs/design-rules/DESIGN.md` 具体章节；按需运行 `pnpm ui:check --changed --theme all`（修旧问题加 `--compare`，改动集中在一个元素时加 `--focus`）和 `pnpm ui:check:publish`，将生成的并排截图段落贴入 PR。未在真实平台/设备验证要如实写明。
6. 提交：每个 commit 使用 `git commit -s`（DCO）。运行 `pnpm check:dco` 自查；若已有 review 的分支漏签，优先追加补签 commit，不要强推重写历史。若实现了社区 Issue/X/Discord 反馈，确认公开署名后添加 `.github/feedback-credits/<PR编号>.json`，并用 `node scripts/feedback-credits.mjs commit "<message>"` 提交；需要 PR 编号时可在创建 PR 后补充。
7. PR 标题：`<type>(<scope>): <简短描述>`（type：feat / fix / refactor / perf / chore / docs / test / revert / build / ci）。PR 正文按 `.github/PULL_REQUEST_TEMPLATE.md` 完整填写：摘要与原因、变更类型、范围（关联 issue、包含、明确不包含、用户可见变化、breaking change）、UI 变化与设计规范、自动验证（实际命令和结果）、手工验证、未执行的验证及原因、风险分类、影响与回滚、提交前检查。
8. 如果改动属于产品能力、核心路径或大改动，提醒需要维护者确认（product gate / `awaiting-discussion`）；必要时先创建或引用讨论 issue。fork PR 提醒 `Allow edits from maintainers` 的权限范围。
9. 推送分支并创建 PR（`git push` / `gh pr create` 需要确认，绝不 force-push）。创建后查看 CI 和 review threads，并汇报：PR 链接、分支、提交、验证命令与结果、风险、未验证项。
10. 如果当前改动还不满足验证或 PR 模板要求，先补测试、补验证或说明阻塞，不要急着创建 PR。

注意：不编造 issue 关联、测试结果、截图或设计规范引用。
