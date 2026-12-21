# Cindy Contribute for OpenCode

为 [`makecindy/cindy`](https://github.com/makecindy/cindy) 仓库准备的 OpenCode V2 skill、slash commands 和仓库规范模板，用于把 Cindy 的贡献流程固化到日常开发中。

这些文件位于本分支的 `.opencode/` 目录下；在这个分支里使用 OpenCode 时会被自动发现。也可以按下方说明复制到全局配置目录，在所有 Cindy 工作区中使用。

## 包含内容

| 路径 | 作用 |
| --- | --- |
| `.opencode/skills/cindy-contribute/SKILL.md` | 自动加载的规则库：问题修复、规则索引、DCO、验证门禁、PR 模板、review 闭环和反馈署名 |
| `.opencode/commands/cindy-review.md` | `/cindy-review`：按 Cindy `REVIEW.md` 口径只读审查当前改动或指定 PR |
| `.opencode/commands/cindy-pr.md` | `/cindy-pr`：检查改动、补验证、DCO 提交、推送并按模板创建 PR |
| `.opencode/templates/cindy/AGENTS.md` | 可选的 Cindy 仓库级贡献流程补充规范模板 |

## 安装到全局配置

```bash
cp -r .opencode/skills/cindy-contribute ~/.config/opencode/skills/
cp .opencode/commands/cindy-review.md .opencode/commands/cindy-pr.md ~/.config/opencode/commands/
mkdir -p ~/.config/opencode/templates/cindy
cp .opencode/templates/cindy/AGENTS.md ~/.config/opencode/templates/cindy/AGENTS.md
```

OpenCode V2 会自动发现并热加载 skill 和命令，无需重启。确认方式：

- 在 TUI 中输入 `/` 能看到 `cindy-review` 和 `cindy-pr`
- 在 `makecindy/cindy` 仓库中处理任务时，`cindy-contribute` skill 会按描述自动加载

## 使用

```text
/cindy-review
/cindy-review 22956
/cindy-pr
/cindy-pr 关联 #22942，修复空文件读取问题
```

### `/cindy-review`

只读审查，使用 `plan` agent，不修改文件、不提交、不推送。会：

- 检查工作区 diff 或指定 PR 的真实 diff
- 用 `pnpm rules:changed` / `node scripts/rule-index.mjs changed` 定位命中的规则
- 按 `REVIEW.md` 映射仓库 P0/P1/P2 严重度
- 检查 PR 模板、DCO、范围、设计规范、验证与未执行项
- 输出 Findings / Rule coverage / Verification / Intent alignment / Overall

### `/cindy-pr`

使用 `build` agent 准备并创建 PR。会：

- 确认仓库、remote、分支和工作区状态
- 从最新主分支创建短生命周期分支，或在不必要同步时保持已有 PR 分支不变
- 检查高风险面、敏感信息和范围
- 运行相关测试、类型检查和 `pnpm check:*` 门禁
- 要求每个 commit 使用 `git commit -s`（DCO）
- 按 `.github/PULL_REQUEST_TEMPLATE.md` 填写完整 PR 正文
- 处理 UI 设计规范引用、截图命令和社区反馈署名
- 推送并创建 PR；`git push` / `gh pr create` 需要确认，绝不 force-push

## 可选的仓库级 `AGENTS.md`

上游仓库本身已有 `AGENTS.md`，**不要覆盖**。如需把补充规范放进仓库，可将 `.opencode/templates/cindy/AGENTS.md` 的内容追加到仓库根目录 `AGENTS.md` 末尾，或在项目本地通过 `instructions` 加载。

## 参考来源

- [`makecindy/cindy` CONTRIBUTING](https://github.com/makecindy/cindy/blob/main/CONTRIBUTING.md)
- [`makecindy/cindy` AGENTS.md](https://github.com/makecindy/cindy/blob/main/AGENTS.md)
- [`makecindy/cindy` REVIEW.md](https://github.com/makecindy/cindy/blob/main/REVIEW.md)
- [PR 模板](https://github.com/makecindy/cindy/blob/main/.github/PULL_REQUEST_TEMPLATE.md)
- [规则索引](https://github.com/makecindy/cindy/blob/main/docs/dev-rules/rule-index.md)

> 这些文件是流程辅助，不替代 Cindy 仓库最新的 `CONTRIBUTING.md`、`AGENTS.md`、`REVIEW.md`、PR 模板和 CI 门禁。
