---
title: "Install and update Cindy"
description: "Choose an edition and installer for your computer, open Cindy and check for updates."
sidebar:
  order: 1
sources:
  - "README.zh-CN.md"
  - "docs/product-rules/region-and-editions.md"
  - "docs/faq.md"
  - "docs/faq.zh-CN.md"
  - "config/endpoint.global.json"
  - "config/endpoint.json"
  - "packages/maker-shared/src/updateChannel.ts"
  - "apps/desktop/scripts/package-desktop.mjs"
  - "apps/desktop/src/main/bootstrap-electron.ts"
  - "apps/desktop/forge.config.ts"
  - "apps/desktop/resources/installer-directory.nsh"
  - "apps/desktop/resources/installer-directory-messages.nsh"
  - "docs/linux.md"
  - "apps/desktop/src/renderer/components/login/LoginPage.tsx"
  - "apps/desktop/src/renderer/components/settings/AboutSection.tsx"
  - "apps/desktop/src/renderer/components/sidebar/UpdateBanner.tsx"
  - "apps/desktop/src/renderer/i18n/locales/zh-CN/common.json"
  - "apps/desktop/src/renderer/i18n/locales/en/common.json"
verified: 2026-12-25
verifiedRevision: 66f716a7e0927551fb83645f2fc25657e6999261
---

## Choose the edition before downloading

Cindy has a Global edition (cindy.app) and a China edition (cindy.cn). Accounts and data are separate. If you already use Cindy on another device, choose the edition you use there. The installer determines which regional update service your desktop app uses. Stable and Beta are release channels, not regions. Changing the channel or the display language does not switch editions.

:::global
[Download the Global edition](https://cindy.app/download)
:::

:::cn
[Download the China edition](https://cindy.cn/download)
:::

## Install on your computer

| System | What to do |
| --- | --- |
| **macOS 13 or later** | Open **Apple menu → About This Mac**. Choose **Apple silicon** for an M-series chip or **Intel** for an Intel processor. Open the DMG, drag Cindy to **Applications** and launch that copy, not the one in the disk image. |
| **Windows 10 or later** | The download page lists **Windows x64**. Run the downloaded setup program and follow its prompts. Setup checks that it can write to the installation folder. If it reports that it cannot, choose a folder your account can write to and retry. Open Cindy from the Start menu. |
| **Linux** | The download page lists x64 and ARM64 packages under **Ubuntu / Debian**. Choose the `.deb` for your processor and open it in your system installer. On Arch, Omarchy or Fedora, use the command from the download page’s **Arch / Omarchy** tab in your regular desktop account, without `sudo`. Then open Cindy from the applications menu. For prerequisites and installation errors, see the [Linux guide](/docs/en/start/linux/). |

## Open Cindy for the first time

When the sign-in screen or the main window appears, the desktop app has started. You don't need a model just to check the installation. On the sign-in screen, sign in with your Cindy account or, if **Skip Sign-In** is offered, choose it to work on this computer without signing in. To try a model, follow [Start your first task](/docs/en/start/first-task/).

## Check for updates

Open **Settings → About**. Look for **App version** on a standard desktop installation or **Desktop client version** in Host client mode. Select **Check for updates** next to that version if the button is shown. When an update is ready, finish any running tasks before selecting **Relaunch** in the sidebar. If you installed Cindy from a third-party Linux package, update it with the same package manager instead.

If an update fails, note the error message and the installed version. See [Find help by error message](/docs/en/troubleshooting/overview/), or [Linux installation and updates](/docs/en/start/linux/) for Linux-specific fixes.
