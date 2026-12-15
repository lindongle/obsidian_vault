---
author: 开源精研社
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487766&idx=1&sn=dd4eba272c9d9603f348ff91080e9dc3&chksm=f10c4d460fb4422f64f2927efe58a43380066a472942dd6e06c6de268548778b5ab1bdb294c6&mpshare=1&scene=1&srcid=1215GnX6dsdhbDXIKsh4RLsL&sharer_shareinfo=3f0909087964ea31a264489902a8d8b1&sharer_shareinfo_first=3f0909087964ea31a264489902a8d8b1#rd
Created: 2026-12-15 06:18:46
tags:
  - 笔记同步助手
id: 2b94f5a3-8311-4208-9f58-d19e2f387c3f
---

公众号名称：开源精研社

作者名称：开源精研社

发布时间：2026-12-14 09:08

大家好，我是程序员老李。

经常逛 GitHub 的朋友应该都知道，GitHub 的官方文档早就有中文版了，但是网站界面一直没有完整的官方中文版本。

尤其是现在 AI 编程工具越来越普及，很多原本不会编程的朋友也开始在 GitHub 上找开源软件了，满屏的英文多少还是有些劝退。

Linux Do 上有个网友开发了一个叫 **GitHub Chinese** 的开源浏览器插件，专门解决这个问题。

项目从 10 月 26 日开源至今，不到两个月，已经收获了 1800 多个 Star，采用 MIT 开源协议，免费使用。

而且我发现，这个插件做的事情还真不少，除了汉化，还把 GitHub 下载加速、搜索净化、文件夹下载等功能都集成进去了。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/IvicVLgzPvtWxLgRBiaicEcpiaiaS7uH4xLibtH8gMQKAd4ctW32K58zaYJk5NQ8eqBam04X4em0G5GBhGRte805NLCyrF1VbaBRYAKk8049ial7Zw/640?wx_fmt=other&from=appmsg)Github 中文化项目主页

## 01 给 GitHub 换上中文界面

GitHub Chinese 支持简体中文和繁体中文，两套词典各有 3 万多条词条。

安装插件之后，GitHub 上的导航栏、菜单、按钮、设置页面、搜索页面等都会被自动汉化。

甚至连许可证的说明、访问令牌的权限描述、安全日志、时间格式这些细节都考虑到了。

![](https://mmbiz.qpic.cn/mmbiz_jpg/IvicVLgzPvtWZl9icugEpHRxQ9GNWI65lIFEpsp9jGg7Qudcg4wTPDkaLWIjiaEQuiaFnNz49TqBXfcrGWicUGvQwkAURWdZsuv3eMicGKYluIjcU/640)同一个 GitHub 仓库汉化前后的界面对比

它和浏览器自带的网页翻译还是有些区别的。

这个插件内置了针对 GitHub 不同页面的中文词典，在浏览器本地匹配和替换界面文字，不需要调用在线翻译服务，也不需要接入 AI。

代码、评论、提交记录、仓库名称等用户内容都会保留原文。

如果你已经习惯了 GitHub 的英文术语，还可以打开中英对照模式，或者把鼠标放在中文上查看原文。

遇到自己不习惯的翻译，也能在设置里添加自定义词条。

![](https://mmbiz.qpic.cn/mmbiz_jpg/IvicVLgzPvtXuxwlxjV6xTDRgzJWQtn598ts8qKnRw7I14ga4ffuDfBUIF9yBeWTS2Dnyy4pTzkSjicAiaPqkYs5Rz1ib1aKvtqHLhmoMQG3ryM/640)中英对照模式及自定义词库设置

## 02 自带 GitHub 下载加速

这个功能应该是国内用户比较喜欢的。

平时在 GitHub 上下载开源软件，几十兆的安装包有时候都要下载半天。

插件内置了 9 个下载加速源，也支持自己添加加速地址。

开启后，在 GitHub 的代码下载菜单、发行版附件、源码压缩包等位置，会出现额外的加速下载选项。

![](https://mmbiz.qpic.cn/mmbiz_jpg/IvicVLgzPvtVAEPv4kHzLxyKdNnvibz1W3vWStKhkwpGjbnRI8MTxgiaiaXXxMZMTgU2lWIKb4ToPDTsF81PgjvzEv7QT7L9DaXHe6yj5rgZudc/640)发行版页面的加速下载按钮

它还支持加速源测速和故障转移，可以在同一分类中自动选择可用且较快的加速源。

默认会保留 GitHub 原来的下载地址，你也可以在设置里选择直接替换原链接。

不过加速服务毕竟是第三方提供的，建议只用于公开资源，涉及公司内部代码和私有仓库时，还是走原来的下载渠道比较好。

## 03 给 GitHub 搜索结果去去水分

经常在 GitHub 上搜索开源项目的人，应该遇到过一些专门堆砌关键词、刷屏或者引流的仓库。

GitHub Chinese 内置了一份包含 454 个账号的屏蔽名单，还支持自己添加屏蔽规则。

你可以按照仓库名称、关键词或者仓库所属账号进行过滤。

命中规则的项目会直接从搜索结果中隐藏。

这个功能默认开启，如果担心漏掉有用的项目，也可以随时关掉。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/IvicVLgzPvtXw4jEY9CiaM2a6eTPS1DwVhXhc8hLbHkLVZ43J0PYOxGtV7ThVCuib5v1LtzlBew8kxNQQ39xTAZqtkiaRzhTYkdR7szgjd1reIY/640?wx_fmt=other&from=appmsg)内置净化名单

## 04 还有几个挺实用的小功能

除了上面几个功能，插件还集成了不少原本需要单独安装脚本才能实现的功能。

-   **下载文件夹**：只想下载仓库中的某个目录，直接打包成 ZIP 下载，不用把整个项目拉下来。
-   **图片预览**：点击项目介绍里的图片，可以直接放大、缩小、拖动和下载。
-   **显示下载次数**：在发行版页面直接查看每个安装包被下载了多少次。
-   **自动加载**：浏览列表时自动加载下一页，省得来回翻页。
-   **中文 README**：如果项目本身提供了中文介绍文档，可以优先展示中文版。
-   **更新时间着色**：按照文件、提交记录或者搜索结果的更新时间显示不同颜色。
-   **新标签页打开**：可以让搜索结果等指定页面的链接在新标签页打开。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/IvicVLgzPvtWE7LQAicia1FncggJqVGdJU08vERrKWOgQ0ibfRIdIDFicd98jA0eyL4p1CudwOJadn8ZWRQibZyE7Hu7Gq8Hkrdn1ymD4Zhlu7KME/640?wx_fmt=other&from=appmsg)文件夹下载按钮、发行版下载次数及更新时间着色效果

其中我比较喜欢的是下载文件夹和更新时间着色这两个功能。

尤其是找开源项目的时候，有些仓库虽然有几万个 Star，但已经几年没更新了。通过更新时间的颜色，就能更直观地判断项目最近有没有更新。

## 05 怎么安装？

目前支持 Chrome、Edge、Firefox 和 macOS 上的 Safari，甚至安卓版 Firefox 也能使用。

Chrome、Edge 和 Firefox 用户可以直接在浏览器扩展商店搜索 **GitHub Chinese**，安装后打开 GitHub 就能看到中文界面。

| **浏览器** | **商店** |
| :-- | :-- |
| Chrome | Chrome 应用商店\[1\] |
| Edge | Microsoft Edge 加载项\[2\] |
| Firefox | Firefox 附加组件\[3\] |

如果不方便通过扩展商店安装，也可以去 GitHub 的 Releases 页面下载对应浏览器的安装包，手动加载。

Safari 版本目前还没有上架 App Store，安装起来稍微麻烦一些。

插件的各项功能基本都可以单独开启或关闭。即便你已经习惯了英文界面，也可以关掉汉化，只保留下载加速、文件夹下载等增强功能。

对于使用 GitHub 企业版的朋友，它也支持添加自己的企业版域名。

开源地址： https://github.com/setube/github-chinese

## 参考资料

1.  \[1\]
    
    Chrome 应用商店： https://chromewebstore.google.com/detail/github-chinese/bgjbinlidnenibphgepagdkodcohgibe↩︎
    
2.  \[2\]
    
    Microsoft Edge 加载项： https://microsoftedge.microsoft.com/addons/detail/ahhkmjnecgfpaegcfpolmlfijmldhmbk↩︎
    
3.  \[3\]
    
    Firefox 附加组件： https://addons.mozilla.org/zh-CN/firefox/addon/github-chinese/↩︎
    

推荐阅读：

[不到两个月狂揽 9K Star！iPhone 也能玩 Switch 游戏了，还不是模拟器！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487330&idx=1&sn=da826dfe0732656eaf5b284e819e612c&scene=21#wechat_redirect)

[不到两个月狂揽 7.3K Star！这款开源神器，让安卓手机和电脑无缝互联！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247486991&idx=1&sn=cb7c6ba0e2653dd3770b2244e34dba68&scene=21#wechat_redirect)

[又是 Rust！不到两个月狂揽 4.1K Star，这款开源 Windows 任务管理器有点强！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487329&idx=1&sn=873d0cc10bcdb2d6019d2c1b54f38e60&scene=21#wechat_redirect)

[不到两个月狂揽 3.3K Star！Go 语言打造的开源 SSH 神器，还能让 AI 帮你运维！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487538&idx=2&sn=54de1679ee414e0cb4fc90c756e6822a&scene=21#wechat_redirect)

[不到两个月斩获 2.3K Star！这款开源下载器，连 AI 大模型都能下载！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487229&idx=2&sn=67552cdc87598c4ed99c02ff3d92e040&scene=21#wechat_redirect)

  

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_5515018b-de4f-40ad-9cfa-d5ffd62fc5f4?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzY0MDUwNDcxNg%3D%3D%26mid%3D2247487766%26idx%3D1%26sn%3Ddd4eba272c9d9603f348ff91080e9dc3%26chksm%3Df10c4d460fb4422f64f2927efe58a43380066a472942dd6e06c6de268548778b5ab1bdb294c6%26mpshare%3D1%26scene%3D1%26srcid%3D1215GnX6dsdhbDXIKsh4RLsL%26sharer_shareinfo%3D3f0909087964ea31a264489902a8d8b1%26sharer_shareinfo_first%3D3f0909087964ea31a264489902a8d8b1%23rd&s=obsidian)