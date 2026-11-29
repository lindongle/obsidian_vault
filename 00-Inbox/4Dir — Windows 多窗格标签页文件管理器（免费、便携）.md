---
author: unknown
source: 4dir.net
url: https://4dir.net/zh-CN/
Created: 2026-11-29 09:17:36
tags:
  - 笔记同步助手
id: 53ad7c40-21f6-4692-bdf8-845b04584f03
created: 2026-11-29T19:19:24
updated: 2026-11-29T19:19:30
---

无需安装，解压即用。

[⬇ 下载 4Dir v0.9.159](https://github.com/gkstmdahr/4Dir/releases/download/v0.9.159/4Dir_v0.9.159.zip)[⊞ 从 Microsoft Store 获取](https://apps.microsoft.com/detail/9P6TPNVB0S37)

Windows 10/11 64 位 · 92 MB · 2026-11-29 · 免费 · [🌐 语言支持 26](../languages.html)

## 支持 4Dir

4Dir 免费且无广告。  
如果它为你节省了时间，一点小小的捐助能让更新持续下去。

[♥ Ko-fi](https://ko-fi.com/4dirofficial)[♥ GitHub Sponsors](https://github.com/sponsors/gkstmdahr)

**感谢支持者 ♥**

-   Woojin Jeong

杀毒软件或公司电脑拦截 zip？请改用微软签名的应用商店版（商店版不支持 Win+E 关联）。

⚠ 部分杀毒软件（Microsoft Defender、HP Wolf Security 等）会把 zip 中的 4Dir.exe 误报为恶意软件。这是误报。  
4Dir.exe 只是用来启动程序的 18 KB 启动器（[源代码](https://github.com/gkstmdahr/4Dir/blob/main/launcher/4Dir_launcher.cs)），已向厂商报告。  
Bitdefender 已确认该文件无毒，后续更新中将解除误报。  
如被拦截，请使用商店版。

## v0.9.159 更新内容

-   我的菜单：**仅显示图标**（名称留空不再显示“?”）、**自定义图标**（.ico、.png、.exe…）和**分隔线**。
-   网站现提供全部 **26 种应用语言**；使用说明新增 7 个主题（主页、窗格作预览、文件夹预览、列、我的菜单、文件颜色、轻量模式）。

[旧版本下载 · 完整更新记录 →](versions.html)

![[99-Assets/721a0a8f85e2f1bdcb56ca5973ddabe7_MD5.png|4 窗格，浅色主题]]

4 窗格，浅色主题

## 功能

### 最多 20 个窗格

一键切换 1、2、3、4、6 窗格布局，或自定义最多 5 × 4 的网格。每个窗格都有独立的标签页。

### 不拖慢电脑

直接读取文件夹，不使用沉重的 Windows Shell 视图。空闲时没有定时器和轮询——可放心与 3ds Max、游戏等大型程序同时运行。

### 即时搜索

输入即可搜索所有驱动器上的文件名。自建索引实时更新，无需管理员权限。

### SVN 状态一目了然

直接读取 .svn 显示修改/添加/冲突标记，内部有变更的文件夹显示为红色。Git、Perforce 通过 Windows 覆盖图标显示。

### 用起来像资源管理器

相同的快捷键、完整的 Windows 右键菜单，可与资源管理器及其他程序互相拖放。右键即可把 .webp 图片另存为 PNG 或 JPG。

### 便携且注重隐私

设置只保存在 4Dir 文件夹内。内置浅色/深色主题、26 种语言、批量重命名、会话恢复和资源管理器诊断。

![[99-Assets/95d9db0562a55d46b05fd5d810a66342_MD5.png|3 窗格，深色主题]]

3 窗格，深色主题

## 安装方法

1.  用上方按钮（或 GitHub 的 **Releases**）下载 zip。GitHub 上绿色的“Code → Download ZIP”只有源代码，无法直接运行。
2.  右键 zip → 属性 → 勾选**解除锁定** → 确定。（否则每次运行都会出现安全警告）
3.  解压到任意位置，双击 **4Dir.exe**。（被拦截时用 4Dir.vbs）

如果出现 Windows SmartScreen：点击**更多信息** → **仍要运行**。

### 校验下载（可选）

在命令提示符中运行 `certutil -hashfile 4Dir_v0.9.159.zip SHA256`，结果应与下面一致：

`f6855a65675fb1187fb6c6e7212f20340ce176cb5bcc5485d586797c72f04af1`

## 常见问题

真的免费吗？

是的。4Dir 是免费开源软件（GPL-3.0）。无广告、无需账号、无试用期。

可以在公司使用吗？

可以。4Dir 是 GPL-3.0 免费软件，公司也可以免费使用，无需授权费或注册。它无需安装即可运行，请确认公司是否允许使用便携软件。

真的比文件资源管理器快吗？

在新窗口中打开含 1,000 个文件的文件夹：4Dir 用时 0.4 秒，文件资源管理器约 2 秒。多开一个窗口增加的内存：4Dir 约 10 MB，文件资源管理器约 130 MB。同一台电脑（Windows 11，SSD）各测 5 次。单个文件夹有数万个文件时差距会变小。

会发送数据吗？

不会发送个人数据。每天只检查一次是否有新版本（可在“工具”中关闭）。

遇到问题？

工具 → 保存问题报告日志，然后点击“通过邮件发送”（或把 zip 发到 support@4dir.net）。GitHub 用户也可以提交 issue。

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/9c193212_1795915055692?u=https%3A%2F%2F4dir.net%2Fzh-CN%2F&s=obsidian)