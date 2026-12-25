---
title: "认识 Cindy 桌面主界面"
description: "从左侧任务列表进入对话，找到模型、文件面板、设置和帮助。"
sidebar:
  order: 4
sources:
  - "apps/desktop/src/shared/layoutTree.ts"
  - "apps/desktop/src/renderer/components/layout/MainLayout.tsx"
  - "apps/desktop/src/renderer/components/sidebar/SidebarTopNav.tsx"
  - "apps/desktop/src/renderer/features/cc-agent/sidebar/sections/ProjectNode.tsx"
  - "apps/desktop/src/renderer/features/cc-agent/lib/remoteSessionWriteGuard.ts"
  - "apps/desktop/src/renderer/features/cc-agent/sidebar/ConversationSearchBox.tsx"
  - "apps/desktop/src/renderer/components/new-chat/ChatInput.tsx"
  - "apps/desktop/src/renderer/components/new-chat/SendButton.tsx"
  - "apps/desktop/src/renderer/features/cc-agent/CCAgentSessionView.tsx"
  - "apps/desktop/src/renderer/components/chat/MessageStream.tsx"
  - "apps/desktop/src/renderer/components/layout/RightSidebarToggle.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/lib/useTabCreationMenu.ts"
  - "apps/desktop/src/renderer/features/right-sidebar/TabBar.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/EmptyState.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/plugins/group-thread-list/index.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/plugins/web-browser/index.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/plugins/file-browser/index.tsx"
  - "apps/desktop/src/renderer/features/right-sidebar/plugins/file-browser/FileBrowserBody.tsx"
  - "apps/desktop/src/renderer/components/sidebar/UserInfoSection.tsx"
  - "apps/desktop/src/renderer/components/settings/HelpSection.tsx"
  - "apps/desktop/src/renderer/components/settings/SettingsView.tsx"
  - "apps/desktop/src/renderer/i18n/locales/zh-CN/common.json"
  - "apps/desktop/src/renderer/i18n/locales/en/common.json"
verified: 2026-12-25
verifiedRevision: 66f716a7e0927551fb83645f2fc25657e6999261
---

## 找到要打开的任务

桌面默认布局中，左侧是任务列表，中间是对话，面板在右侧打开。点列表中的任务就能回到它的对话。不确定该点哪里时，先看你要做什么：

| 我想… | 从这里开始 |
| --- | --- |
| 从头聊一个问题 | 点左上方的**新建**。如果是第一次使用，可以试试[第一个任务](/docs/zh-cn/start/first-task/)。 |
| 在已有项目中工作 | 列表按项目分组时，点项目名展开任务。如果设备允许写入该项目，将指针移到项目行，点**在此目录新建任务**。关联的远程设备若已断开或正在连接，需等它连上。参见[在项目里工作](/docs/zh-cn/work/tasks/)。 |
| 找回以前的对话 | 在左侧**搜索**中输入标题或消息里记得的几个字。点任务结果打开对话，点匹配的消息跳到该处。若导航中没有搜索，在**更多**里找。 |

## 发消息，看进度

在输入框旁打开模型选择器，选择一个已可用的模型。如果没有可用模型，先看[模型指南](/docs/zh-cn/models/overview/)。输入问题，点**发送消息**。

中间的对话区保留你的问题和 Cindy 的回复。如果任务调用了工具，这里也会显示执行记录。运行期间可以在输入框上方看当前状态；要中断回复，点出现的**停止生成**按钮。如果出现授权请求，请先看清它要做什么，再决定是否允许。要追问，在同一任务的输入框继续写，不用点**新建**。

## 需要时再打开面板

要一边对话一边看项目文件，先打开一个有工作目录的普通任务。若右侧面板未显示，且窗口上方有**展开**按钮，点它打开面板。在面板里点 **+（添加标签）**，选**文件浏览器**。面板为空时也可直接在**添加面板**里选。没有工作目录时，文件浏览器不会列出项目文件。

群聊的内置标签是**话题**和**浏览器**，不包括**文件浏览器**。

要调整偏好，点左侧栏底部的头像或用户菜单，选**设置**。到**设置 → 帮助**可以阅读**快速开始**说明。想在手机上继续任务？参见[连接手机与电脑](/docs/zh-cn/devices/mobile/)。
