---
title: "Start your first task"
description: "Choose an available desktop model, try a request that needs no files, and stop or follow up."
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

If you haven’t installed the desktop app yet, start with the [installation guide](/docs/en/start/install/). This exercise needs no project folder, attachments or remote device.

## Open the desktop app

At the initial sign-in screen, sign in to your Cindy account if you want to use Cindy AI or continue a task from your phone. To try Cindy on this computer only, select **Skip Sign-In** if offered and confirm any prompts to enter local mode. This option isn’t part of the add-account flow. If you see a startup error, address it first. Skipping sign-in doesn’t supply a model or guarantee offline operation: you can use a connected local model or a third-party service that requires a network connection.

If you previously used Cindy without signing in and see **Bring over content from before sign-in?** after signing in, check the account and selected items before selecting **Bring over**. Claude / Codex subscriptions marked “Moves to this account” are transferred, not copied. If you prefer not to bring content over, choose **Not now**; Cindy won’t ask again for that account.

If the get-started guide opens, connect a model if you need one. You don’t have to migrate or import old tasks. To revisit the guide, go to **Settings → General → Get-started guide → Open guide**. For local buddy setup, see [Set up a buddy offline](/docs/en/work/offline-buddy/).

## Start a chat without files

1. Select **New** in the left sidebar. A new task may remember the last remote device. If the device picker is visible, choose **Local** first. This selects the device that runs the task. The model itself might still run online.
2. Next, check the project picker. If it shows a project name, open it and choose **Chat**; if it already says **Chat**, leave it there. Choosing Chat doesn’t switch devices. When you want to work on a file, choose its project folder here. In your request, name the file and describe the result you want. See [Work in a project](/docs/en/work/tasks/).
3. Use the model selector by the message box to choose an available model. If the current model works, there’s nothing to configure. If Cindy says the model has no connected source, select **Connect**, follow [Connect a model](/docs/en/models/overview/), then return and select the model. Sending a request may use your balance or subscription allowance, or incur charges, depending on the model provider’s billing rules.
4. Before sending, check the current permissions. This text-only exercise doesn’t need **Full access**. Don’t grant broader access, and decline any permission requests unrelated to the exercise.
5. Enter: **Turn these three steps into a checklist in this order: wash the cups, brew the tea, put the tea set away. Reply with just the list; don’t use tools.** Select **Send message**.

## Read the answer and follow up

Look for the reply in the conversation and the running status near the message box. **Expected result:** a three-item checklist: wash the cups, brew the tea, then put the tea set away. There’s no file to open. To interrupt the current reply, select **Stop generating**. When the reply finishes, ask “Break the second item into two steps” in the same task. You don’t need to paste the original request again.

If the task fails, read the message in the conversation. If the model source disconnected, reconnect it or select another available model. Select **Retry** if offered. For more help, see [Find help by error message](/docs/en/troubleshooting/overview/) or [the desktop interface](/docs/en/start/interface/).
