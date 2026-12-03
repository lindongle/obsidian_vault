---
author: 小哇
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=Mzg5MTcwMzA3MQ==&mid=2247492700&idx=1&sn=62ec3fff41522afac4a2d5591c1890c2&chksm=ce83449ebab2b9d70e78d502472901326fbc91528ef48b5ac84b369adc4b73ab5158bdc411b6&mpshare=1&scene=1&srcid=1202wmXEr8Xg9oEA9tESVtfJ&sharer_shareinfo=040f021898dd6843f796fd7b8ee99722&sharer_shareinfo_first=040f021898dd6843f796fd7b8ee99722#rd
Created: 2026-12-02 12:30:18
tags:
  - 笔记同步助手
id: b287b20b-e51b-455b-b5d5-a578b183dfe5
created: 2026-12-03T08:57:34
updated: 2026-12-03T08:57:43
---

公众号名称：golang学习记

作者名称：小哇

发布时间：2026-11-29 22:06

你知道我啊

我没办法了啊

我最好爱你的方式

只能是

让你去爱你爱的人

并且希望你不要

重蹈我的覆辙

不知道有多少人和我一样，被Windows自带资源管理器折磨多年

明明只是点开一个文件夹，里面就堆了几百份日志、杂七杂八的文件

当我去随便搜索一个关键词的时候

整个界面要么给我转圈圈，要么原地冻结

反正最后就是搜不到我想要的东西

  

![[99-Assets/a7a73174c17c4fd66b3f369e7947d37e_MD5.png]]

有时候直接会让你转到怀疑人生  

市面上替代方案其实不少，Everything主打搜索快，Files界面好看

可它们或多或少都有短板：要么搜索很强，但浏览大文件夹依旧卡爆

要么UI精致，批量文件操作性能拉胯

直到最近我逛 github 才挖到这个用Rust+GPUI写的文件管理器Arke

这才算是把我之前遇到的问题一网打尽了

GPUI 就是 Zed 编辑器底层那套UI框架，GPU渲染是它的底气

Arke最核心的承诺就一句话：**它不会卡死**。

arke号称10万文件都不卡

  

![[99-Assets/1a27c1d01e4cf5ef610a25307afda703_MD5.png]]

上下滑动都不会感觉到卡

下面直接带大家来体验

我电脑里面有各种各样的图片

平时比较喜欢好看的动漫图片也会保存下来

好看的壁纸也会保存下来

![[99-Assets/ccdc91e345f013e50950df081e0d1a74_MD5.png]]

用来arke之后，真的舒心多了

![[99-Assets/be85113bc185d6bd6d72a0c699f8d38e_MD5.png]]

当win原生的文件搜索还在卡的时候，我用arke已经搜索了好多次了  

![[99-Assets/899ca5c7d2ec35f182727b795432858a_MD5.png]]

  

速度这块一比下来，我才知道我被 win 坑的有多惨

同样两万份文件丢进回收站，原生资源管理器要等四十多秒，Arke只用0.2秒

除了快，他还增加了许多提效的技巧设计再里面

比如一个标签页可以分屏成双栏

![[99-Assets/e61684ab834d5feb680d6d0cade62b71_MD5.png]]

标签页放在侧边栏

支持同步浏览、文件夹对比

文件拖拽跨面板移动复制

还有类似macOS的Quick Look，按空格直接预览图片、PDF、Office文档

非常爽

这个倒是挺让我意外的

我估计作者也是一个 mac 爱好者吧

![[99-Assets/24fedc0b93ecfdc62e51df42ca292de4_MD5.png]]

最厉害的是搜索的时候，能够边输边馊，还支持类似zed的加过滤条件进行搜索

![[99-Assets/d2a8fff0578b6766a58a1b72261607d8_MD5.png]]

压缩包（zip、7z、RAR等）也可以直接预览、解压，不用额外解压软件

现在的文件管理器，很多要么偏搜索工具，要么只做颜值

我也一直想不通这么多年了，win 自家的文件管理器这么垃圾

为什么就不能优化一下

Arke有意思的地方在于，它没有只盯着单一赛道卷，而是把**流畅UI、极速索引、稳定批量文件操作、现代化交互**揉在了一起

据说这个工具正式用 zed 来开发的，看来今年 zed 受欢迎程度明显高了不少

如果你经常和大量文件、日志、素材打交道，受够了 win 资源管理器动不动卡死

我真的建议你放弃 win 自家的那一套坑人的东西，试试Arke

  

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_fbb94263-e1de-4803-9e4b-27b92cc1ada6?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5MTcwMzA3MQ%3D%3D%26mid%3D2247492700%26idx%3D1%26sn%3D62ec3fff41522afac4a2d5591c1890c2%26chksm%3Dce83449ebab2b9d70e78d502472901326fbc91528ef48b5ac84b369adc4b73ab5158bdc411b6%26mpshare%3D1%26scene%3D1%26srcid%3D1202wmXEr8Xg9oEA9tESVtfJ%26sharer_shareinfo%3D040f021898dd6843f796fd7b8ee99722%26sharer_shareinfo_first%3D040f021898dd6843f796fd7b8ee99722%23rd&s=obsidian)