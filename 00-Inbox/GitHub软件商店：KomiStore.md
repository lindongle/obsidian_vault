---
author: 软件很忙
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484595&idx=1&sn=c9bf75822beb8e33c367e151339926cc&chksm=c35f17e909b3f5a21e7cc73ea243eb5f1bde2f3bd636553c43ab29988e32aa05f29f56178668&mpshare=1&scene=1&srcid=1221lP4s2y0Wqw5JfWFxHNLH&sharer_shareinfo=eca115e3a57a64225eb90f067ab6cf88&sharer_shareinfo_first=eca115e3a57a64225eb90f067ab6cf88#rd
Created: 2026-12-21 12:49:59
tags:
  - 笔记同步助手
id: 8aee6a53-3a4b-4a38-9e14-02737d912d69
created: 2026-12-21T13:42:54
updated: 2026-12-21T13:43:26
---

公众号名称：软件很忙

作者名称：软件很忙

发布时间：2026-12-04 07:27

> 软件很忙 · 第61期

2026年12月04日 · 软件很忙 · 实用软件推荐

> 找包、下载、更新，收进一个商店
> 
> Apache-2.0 开源 · 单款 · Win/Mac/Linux/安卓 · v1.9.4

在 GitHub 装软件，麻烦往往不在软件本身。点进一个项目，Releases 页一屏的 win-arm64.zip、linux-amd64.deb、mac-universal.dmg，不知道该挑哪个。装完过几个月，想起来要更新，又得翻回仓库看作者发新版没有。

Komi Store 做的就是这一件事：把开发者已经发布的软件包收进一个商店界面，按你用的系统挑好安装包，点一下下载。它自己也经历了改名，原来叫 GitHub Store，后来为了避开商标问题改成 Komi Store，仓库迁到 komi-store/komi-store，旧链接会跳过去。本来只认 GitHub，现在 Codeberg 和 Forgejo 上的发布也能找到。

> 先把边界说清楚
> 
> 官方免责声明写得很直白：这个商店只帮你找到并下载开发者已经发布的包，不审核、不担保任何安装包安全，装不装、装了出什么问题，责任在各自的作者。把它理解成一个更省事的找包入口就行，别当成安全审核过的应用市场。

![[99-Assets/46ec437d72c5101de2ad359a154b2a05_MD5.png]]

它只收真正带安装包的仓库。GitHub 上很多高星项目其实是代码库、教程或者框架，点进去根本没有可下载的文件，Komi Store 直接把这些滤掉，省得你点进去发现没东西可装。首页按平台分热门、最新发布，也支持关键词搜索和按语言、排序方式筛。

项目是按 Kotlin Multiplatform 写的，一套代码跑通 Android、Windows、macOS 和 Linux，现在还加了 iOS。仓库现在 22,570 星，Apache-2.0 协议，2025 年 11 月建库，上个月还在更新。

![[99-Assets/fd98c206fbfef58492d325fe43df3c4d_MD5.png]]

详情页会识别你当前的系统和架构，把最合适的安装包排在最上面，点「Install latest」就开始下载。也可以不装最新版，往下翻历史版本，或者切到预发布通道。安卓端装之前还能看签名指纹和权限清单，拿不准的项目先看一眼。

下载这块它做了镜像系统，内置的镜像源和官方源一起试，谁快用谁，还会拿 GitHub 公布的资产摘要做 SHA-256 校验。要提醒一句：网上有人把它叫「免魔法」，这是误解。README 里只写了镜像系统，没写无需代理，也没承诺加速倍数。镜像只是把同一个文件从另一个节点取回来，能不能连上、快多少，还是看你自己的网络。

![[99-Assets/e26b46d55a8b18f9025042f790103f11_MD5.png]]

装过的软件它会记下来，作者发新版本会推提醒，点一下就能更新，不用再手动翻 Releases 页。应用管理里还有合集和标签之类的整理功能，界面提供十几种语言，中文可以直接用。

四个平台都有现成安装包，Windows 可以直接下 exe，也能用 Scoop 或 WinGet 装；macOS 走 Homebrew；安卓端在 F-Droid 或 Releases 拿 apk，仓库公开了签名证书指纹可以核对。macOS 那版没做公证，第一次打开系统可能拦一下，要去「隐私与安全性」里手动放行，或者跑一条命令去掉隔离属性。

![[99-Assets/e456942b3f0b8bb6b225f16234acefa2_MD5.png]]

> 功能特色

-   只收能装的包：代码库和教程直接滤掉，点进去就有可下载文件。
-   按系统挑包：识别当前架构，把合适的安装包排在最上面，一键下载。
-   版本任选：最新版、历史版、预发布通道都能翻，安卓端可先看签名和权限。
-   镜像与校验：多源竞速下载，拿官方资产摘要做 SHA-256 校验。
-   更新追踪：装过的软件有新版本会提醒，不用逐个翻仓库。
-   多平台多来源：Win/Mac/Linux/安卓/iOS 都有客户端，GitHub 之外还支持 Codeberg 和 Forgejo。

> 最后总结

经常在 GitHub 翻 Releases、对着架构名挑安装包的人，装它能省不少事；平时只用系统应用商店的人，暂时用不上。三点得先知道：

一是它已经改名 Komi Store，旧名 GitHub Store 的教程和截图现在对不上了，来源也从 GitHub 扩到了 Codeberg 和 Forgejo；

二是「免魔法」的说法不准确，镜像只是换节点下载，不解决网络本身连不连得上的问题；

三是安装包不小，Windows exe 接近 187MB，网络不稳时建议挑镜像源。最关键的一条还是官方免责声明：它不审核安装包，装之前自己看一眼项目有没有人维护。

> 下载地址

• GitHub Releases（四个平台的安装包都在这一页）：

github.com/komi-store/komi-store/releases

• 官方网站：

komistore.app

• 安卓端 F-Droid（包名沿用旧的 zed.rainxch.githubstore）：

f-droid.org/en/packages/zed.rainxch.githubstore/

正文放不了可点击外链，地址复制到浏览器打开。

> 装之前先想一下，你要找的是哪个项目。
> 
> 商店只管找包，安全还得自己看一眼。

> 📌 软件很忙
> 
> 每期分享几款实用软件。
> 
> 往期推荐
> 
> [
> 
> 微软出了个没广告的输入法，装在电脑里不顶掉旧的
> 
> 
> 
> ](https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484485&idx=1&sn=6bca395fe19d362dd3edf3f900f0aab7&scene=21#wechat_redirect)
> 
> [
> 
> 一款号称Windows上最快的复制/备份软件
> 
> 
> 
> ](https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484369&idx=1&sn=f79536c1a15efbe8734ba2d3f066b143&scene=21#wechat_redirect)
> 
> [
> 
> CCleaner的代替者+Win11轻松设置
> 
> 
> 
> ](https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484382&idx=1&sn=64b67335e0b8c56cc5c1b77c029ce783&scene=21#wechat_redirect)
> 
> [
> 
> 删掉有广告的PE，PE装系统本该如此简洁
> 
> 
> 
> ](https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484331&idx=1&sn=d83d4568cb83c27296e27a7244c40f90&scene=21#wechat_redirect)
> 
> [
> 
> 牛的呀，一版长得好看的7Zip压缩神器+Win11菜单样式随心换
> 
> 
> 
> ](https://mp.weixin.qq.com/s?__biz=MzkzMTQwNTA5Nw==&mid=2247484242&idx=1&sn=b2070942b03c456f57e03a12b5415cbc&scene=21#wechat_redirect)

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_99bfd3cd-35a5-4d54-b148-b6b23a5a3cc6?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMTQwNTA5Nw%3D%3D%26mid%3D2247484595%26idx%3D1%26sn%3Dc9bf75822beb8e33c367e151339926cc%26chksm%3Dc35f17e909b3f5a21e7cc73ea243eb5f1bde2f3bd636553c43ab29988e32aa05f29f56178668%26mpshare%3D1%26scene%3D1%26srcid%3D1221lP4s2y0Wqw5JfWFxHNLH%26sharer_shareinfo%3Deca115e3a57a64225eb90f067ab6cf88%26sharer_shareinfo_first%3Deca115e3a57a64225eb90f067ab6cf88%23rd&s=obsidian)