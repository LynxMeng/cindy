---
title: "安装和更新 Cindy"
description: "为电脑选择合适的版本和安装包，首次打开 Cindy 并检查更新。"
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

## 下载前先选版本

Cindy 有国际版（cindy.app）和中国版（cindy.cn），两版的账号和数据不互通。如果已经在其他设备上使用 Cindy，选择和那台设备相同的版本。安装包决定桌面应用使用哪个地区的更新服务。稳定版（Stable）和测试版（Beta）是发布通道，不是地区。切换通道或界面语言都不会改变安装的地区版本。

:::global
[下载国际版](https://cindy.app/download)
:::

:::cn
[下载中国版](https://cindy.cn/download)
:::

## 在电脑上安装

| 系统 | 操作 |
| --- | --- |
| **macOS 13 或更高版本** | 打开苹果菜单中的「关于本机」。M 系列芯片选 **Apple 芯片**，Intel 处理器选 **Intel 芯片**。打开 DMG，把 Cindy 拖到「应用程序」，再从「应用程序」打开，不要直接从磁盘映像运行。 |
| **Windows 10 或更高版本** | 下载页提供 **Windows x64**。运行下载的安装程序，按提示完成安装。安装程序会检查所选目录能否写入。如果提示无法写入，选择当前账号可写入的文件夹再试。安装好后，从开始菜单打开 Cindy。 |
| **Linux** | 下载页的 **Ubuntu / Debian** 标签列出 x64 和 ARM64 安装包。选择与处理器匹配的 `.deb`，用系统安装程序打开。Arch、Omarchy 或 Fedora 用户到下载页的 **Arch / Omarchy** 标签复制命令，在日常使用的桌面账号下运行，不要加 `sudo`。装好后从应用菜单打开 Cindy。依赖要求和安装故障见 [Linux 安装与更新指南](/docs/zh-cn/start/linux/)。 |

## 第一次打开 Cindy

看到登录页或主界面，就说明桌面应用已经启动；确认安装成功不需要先配置模型。在登录页可以登录 Cindy 账号；如果页面提供 **跳过登录**，也可以不登录，只在本机使用。想试试模型能否回答，请接着看[开始第一个任务](/docs/zh-cn/start/first-task/)。

## 检查更新

打开 **设置 → 关于**。普通桌面版显示 **应用版本号**；在 Host 客户端模式下，这一项叫 **桌面客户端版本**。如果该版本旁有 **检查更新**，点它检查。更新就绪后，等手头的任务完成，再点侧栏提示里的 **立即重启**。如果使用的是第三方 Linux 软件包，仍用原来的包管理器升级。

更新失败时，记下报错和已安装的版本，对照[按报错查找解决办法](/docs/zh-cn/troubleshooting/overview/)排查。Linux 安装方式不同，更新步骤也不同，见 [Linux 安装与更新指南](/docs/zh-cn/start/linux/)。
