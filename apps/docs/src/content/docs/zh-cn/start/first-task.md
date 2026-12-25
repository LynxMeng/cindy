---
title: "开始第一个任务"
description: "在桌面端选一个可用模型，用一条不需要文件的请求试跑，再停止或追问。"
sidebar:
  order: 3
sources:
  - "apps/desktop/src/renderer/components/login/LoginPage.tsx"
  - "docs/offline-buddy-setup.md"
  - "apps/desktop/src/renderer/features/first-run-guide/FirstRunGuide.tsx"
  - "apps/desktop/src/renderer/components/settings/FirstRunGuideSection.tsx"
  - "apps/desktop/src/renderer/components/sidebar/SidebarTopNav.tsx"
  - "apps/desktop/src/renderer/features/cc-agent/lib/genericNewMakerRouteState.ts"
  - "apps/desktop/src/renderer/features/cc-agent/NewMakerDraftRoute.tsx"
  - "apps/desktop/src/renderer/components/new-chat/DeviceSwitcherPill.tsx"
  - "apps/desktop/src/renderer/components/new-chat/FolderPickerPopover.tsx"
  - "apps/desktop/src/renderer/components/new-chat/ChatInput.tsx"
  - "apps/desktop/src/renderer/components/new-chat/PermissionSelector.tsx"
  - "apps/desktop/src/renderer/components/new-chat/ModelSelector.tsx"
  - "apps/desktop/src/renderer/components/new-chat/SendButton.tsx"
  - "apps/desktop/src/renderer/features/cc-agent/CCAgentSessionView.tsx"
  - "apps/desktop/src/renderer/components/chat/ErrorBanner.tsx"
  - "apps/desktop/help-knowledge/getting-started.md"
  - "apps/desktop/help-knowledge/providers.md"
  - "apps/desktop/src/renderer/i18n/locales/zh-CN/common.json"
  - "apps/desktop/src/renderer/i18n/locales/en/common.json"
  - "apps/desktop/src/renderer/components/auth/LocalDbGate.tsx"
  - "apps/desktop/src/renderer/components/auth/GuestAdoptionPrompt.tsx"
  - "apps/desktop/src/main/guestAdoptionCore.ts"
verified: 2026-12-25
verifiedRevision: 66f716a7e0927551fb83645f2fc25657e6999261
---

还没装桌面版？先看[安装指南](/docs/zh-cn/start/install/)。下面的练习不需要项目文件夹、附件或远程设备。

## 进入桌面端

在首次登录页，需要使用 Cindy AI 或从手机接着做任务时，登录 Cindy 账号。只在这台电脑上试用时，如果页面提供 **跳过登录**，可以点它，按提示确认后进入本机模式。这个选项不在添加账号流程里；如果启动报错，先处理页面上的提示。跳过登录不会提供模型，也不代表请求一定离线：可以使用已连接的本地模型，或使用需要网络的第三方服务。

如果曾跳过登录使用 Cindy，而登录后出现 **带入未登录时的内容？**，先核对当前账号和勾选项，再选择 **带入**。Claude / Codex 订阅若标为「转到此账号」，表示转移归属而非复制。不希望带入时选 **暂不**，该账号不会再次询问。

若出现开始引导，可以按需连接模型，不必迁移或导入旧任务。以后可从 **设置 → 通用 → 开始引导 → 打开引导** 再看。要设置本机伙伴，另见[离线设置伙伴](/docs/zh-cn/work/offline-buddy/)。

## 新建一个不用文件的对话

1. 点左侧栏的 **新建**。新任务可能沿用上次的远程设备。如果显示设备选择器，先选 **本机**。这决定任务在哪台设备执行，不代表模型也在本机运行。
2. 再看项目选择器：如果显示项目名，点开并选 **对话**；已经显示 **对话** 就不用改。选对话不会切换设备。以后要处理文件时，在这里选项目目录，在请求里写清要处理哪个文件、希望得到什么结果。参见[在项目里工作](/docs/zh-cn/work/tasks/)。
3. 在输入框旁的模型选择器里选一个已有的可用模型。如果当前选中的就可用，不用重新配置。若提示当前模型没有可用来源，点 **去连接**，按[模型接入指南](/docs/zh-cn/models/overview/)连接来源，再回来选模型。发送请求可能消耗余额或订阅额度，也可能产生费用，具体取决于所选模型服务的计费规则。
4. 发送前看一眼当前权限。这个纯文字练习不需要 **完全访问**；不要扩大权限，遇到与练习无关的权限请求就拒绝。
5. 在输入框中输入：**把这三件事按顺序列成待办清单：洗杯子、泡茶、收茶具。只回复清单，不用工具。** 点 **发送消息**。

## 看结果，决定下一步

消息发出后，在对话中看回复，在输入框附近看运行状态。**预期结果：** 一份依次列出洗杯子、泡茶、收茶具的清单，不需要打开文件。如果想中途结束本轮回复，点 **停止生成**。回复结束后，在同一任务里追问「把第二项拆成两步」，不必重贴原文。

如果任务报错，先读对话里的提示。若模型来源已断开，先重新连接或选择其他可用模型；出现 **重试** 时点它。更多操作见[按报错排查](/docs/zh-cn/troubleshooting/overview/)和[主界面介绍](/docs/zh-cn/start/interface/)。
