---
title: "Find your way around Cindy Desktop"
description: "Open a conversation from the task list and find the model picker, file panel, settings, and help."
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

## Find the task you want to open

In the default desktop layout, the task list is on the left, the conversation is in the center, and panels open on the right. Select a task in the list to return to it. Where you start depends on what you want to do:

| I want to… | Where to go |
| --- | --- |
| Start a fresh conversation | Select **New** at the top left. If you’re new to Cindy, try [starting your first task](/docs/en/start/first-task/). |
| Work in an existing project | When the list is grouped by project, select a project name to expand its tasks. If the device allows changes to this project, hover over the project row and select **New session in this directory**. If a linked device is disconnected or still connecting, wait for it to connect. See [working in a project](/docs/en/work/tasks/). |
| Find an earlier conversation | In **Search** in the left sidebar, enter words you remember from the title or a message. Select a task result to open it, or a matching message to jump to it. If Search is hidden from navigation, look under **More**. |

## Send a message and follow its progress

Open the model picker next to the message box and choose an available model. If none is available, see the [model guide](/docs/en/models/overview/). Type your question and select **Send message**.

The center of the window shows your question and Cindy’s reply. If a task uses tools, their actions appear here too. While Cindy is working, look just above the message box for its current status. To interrupt a reply, select **Stop generating** when it appears. If Cindy asks for permission, read what it wants to do before deciding whether to allow it. To ask a follow-up, use the message box in the same task rather than selecting **New**.

## Open a panel when you need one

To see project files alongside a conversation, open a regular task that has a working folder. If the right panel is hidden and the **Expand** button is shown at the top of the window, select it. In the open panel, select **+ (Add tab) → File browser**. If the panel is empty, you can also choose **File browser** under **Add a panel**. Without a working folder, the file browser has no project files to list.

In a group chat, the built-in tab choices are **Threads** and **Browser**. They don’t include **File browser**.

To change preferences, open the avatar or user menu at the bottom of the left sidebar and select **Settings**. Open **Settings → Help** to read the **Getting started** steps. To continue a task on your phone, see [Connect your phone to your computer](/docs/en/devices/mobile/).
