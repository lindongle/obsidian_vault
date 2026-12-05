---
author: 上海熊老师
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456022903&idx=1&sn=d6bda2191aef3f4963378d9fb4b1a1b3&chksm=86c347256125a1454ed1b2687effecba0c093d9e8d56c92465a93562742137925af02fdc7653&mpshare=1&scene=1&srcid=12052vm8GMHRDjmittorVxFB&sharer_shareinfo=c8f889e3c480f7dc787a573c9a65b6fe&sharer_shareinfo_first=c8f889e3c480f7dc787a573c9a65b6fe#rd
Created: 2026-12-05 11:58:52
tags:
  - 笔记同步助手
id: 720b8305-d2df-4ab2-9f7b-418a582de925
created: 2026-12-05T14:36:41
updated: 2026-12-05T14:36:48
---

公众号名称：PLMVision

作者名称：上海熊老师

发布时间：2026-12-05 11:46

## 官网:https://www.plmvision.top 官方微信小程序:PLM Vision工具

  

> **热门文章推荐**

> -   [Teamcenter/NX学习平台\[操作+管理员+开发+视频\]](https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456020837&idx=1&sn=e5599616f4a6b29a848e5f3b8493b420&scene=21#wechat_redirect)[！](https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456020837&idx=1&sn=e5599616f4a6b29a848e5f3b8493b420&scene=21#wechat_redirect)
>     
> -   [C++太难？NX2506 C#开发小白视频教程来了！](https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456020512&idx=1&sn=fddf6d32c6e1e32ea69c7f55b982a8a0&scene=21#wechat_redirect)
>     
> -   [八一八PLM国际三强到底谁更强？](https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456020225&idx=1&sn=dcd3635da680813409e9097c01407dfe&scene=21#wechat_redirect)
>     
> -   [闲扯国产PLM的鄙视链：谁在裸泳，谁在装大尾巴狼？](https://mp.weixin.qq.com/s?__biz=MzA4ODAyNzk0Mg==&mid=2456020196&idx=1&sn=327f7b4d706ce04fec3a0e60b52af9a4&scene=21#wechat_redirect)
>     

如果你每天都在和成百上千个 `.prt`、`.sldasm`、`.step`、`.dwg` 打交道，下面这些“不致命但极其消耗耐心”的痛，你一定不陌生：

-   **图纸堆成山，哪个才是总装头？** 一个项目文件夹几百个文件平铺着，谁装配谁全靠猜，找顶层装配只能一个个点开看。
-   **拷给别人，永远不知道该拷哪些。** “图纸发你了”——结果对方打开提示缺件，漏了一个子件，问题到了客户现场才炸。
-   **看一张图，先装一整套软件。** NX、SolidWorks、CATIA……电脑里养了一整个“软件动物园”，光启动就半天。
-   **客户发来的“最终版”到底是哪版？** 最终版、最终版2、真的最终版……新旧分不清，改了什么更说不清。
-   **交付演示特别尴尬。** 给不懂 CAD 的客户讲方案，得让人家装软件、开共享，重点全耗在“怎么打开”上。

如果这几条你中了三条以上，今天介绍的这个工具，值得认真看一看。

---

## 它是什么？

**CAD 图纸管理大师（CADMaster）**——一个本地 CAD 文档管理桌面工具。

一句话概括它的工作流：

**选一个文件夹 → 自动整理成产品结构树 → 直接看三维和图纸 → 一键出清单、出文件、出网页、追版本。**

![[99-Assets/c2d5e87e2cc4a69c0282a188e698d1cd_MD5.jpg]]

它是一个绿色单文件（`CADMaster.exe`），不用装 CAD、不用装 Java/Python，下载即用。它不是“又一个看图软件”，而是把图纸的**结构、预览、交付、版本**串成一条链的桌面工作台。

---

## 那些痛点，它是怎么逐个解决的？

### 1\. 自动扫描，一键还原产品结构树

打开文件夹（或直接拖进来），它会自动识别 **NX、CATIA、SolidWorks、STEP、DWG、JT** 等主流格式，把散落的文件自动还原成清晰的层级结构：层级号、名称、图号、数量、状态一目了然。

找不到的文件会标红提示“缺件”，悬停还能看到是谁引用了它。一个文件夹一个标签页，多项目并行也不乱。

![[99-Assets/06efd908b207402934dbec2bb9607082_MD5.png]]

  

### 2\. 交付打包，再也不怕缺件

不用再数“这个装配到底依赖几个子件”。在结构树里选中任意节点，一键就能把它和全部下级子件完整拷出；还能一键生成分页 Excel 清单，缺件和失败项单独列出，交付前心里有底。

### 3\. 一个界面，看遍各种 CAD

不用装一堆软件，三维模型、装配体、工程图都能直接预览。装配体不是只显示外壳，而是把各个子件拼成整机，支持旋转、缩放、线框查看。

点模型里的零件，还能反向定位到左侧结构树，评审时特别顺手。

### 4\. 版本不再靠文件名玄学，改动看得见

开启版本管理后，每次扫描都会自动记录快照。右键就能看历史版本，还能一键恢复。

最实用的是“版本对比”：当前版本和历史版本左右并排显示，模型哪里改了，用颜色直接标出来——绿色是新增，红色是删除。客户问“这次到底改了哪儿”，直接指给他看。

### 5\. 导出一个网页，演示交付不求人

选中节点，一键导出成一个自包含的 HTML 文件。发给客户或不懂 CAD 的同事，对方不用装任何软件，双击就能在浏览器里打开，能转、能看、能点着零件讨论，还保留你当前的视角和隐藏状态。

![[99-Assets/f322f3d51b3942e2c7a00ea915d8114a_MD5.jpg]]

### 6\. 顺手的小细节，用一天就回不去

树内搜索、按类型/状态筛选、可记忆的列顺序、丰富的快捷键……都是那种“第一次没注意，用久了离不开”的贴心设计。

---

## 谁最适合用它？

-   **结构/设计工程师**：项目图纸太多，需要一个“个人图纸库”快速定位回看；
-   **项目/采购/交付人员**：需要准确打包某个总成的全部文件，拒绝缺件返工；
-   **经常对接客户的人**：要解释版本差异、要给不懂 CAD 的人演示模型；
-   **任何受够了“装一堆软件只为看一张图”的人**。

---

## 写在最后

CAD 图纸管理的痛点，从来不是“打不开文件”，而是**结构不清、引用不明、版本不追、交付不便**。

CADMaster 做的，就是把这四件事收进一个绿色单文件工具里：

> **扫描即成树，选中即可看，导出即可交，历史即可比。**

如果你也想把“找图纸”的时间还给“做设计”，强烈建议试一试——毕竟，真正好用的工具，往往是用过就回不去了。

---

**支持格式一览：** NX（`.prt`）、CATIA（`.CATPart` / `.CATProduct`）、SolidWorks（`.sldprt` / `.sldasm`）、STEP（`.step` / `.stp`）、DWG（`.dwg`）、JT（`.jt`）等主流 CAD 格式。

复制下方链接到浏览器，开始体验吧!

https://www.plmvision.top/CADMaster.zip

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/54d1db80_1796443130260?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4ODAyNzk0Mg%3D%3D%26mid%3D2456022903%26idx%3D1%26sn%3Dd6bda2191aef3f4963378d9fb4b1a1b3%26chksm%3D86c347256125a1454ed1b2687effecba0c093d9e8d56c92465a93562742137925af02fdc7653%26mpshare%3D1%26scene%3D1%26srcid%3D12052vm8GMHRDjmittorVxFB%26sharer_shareinfo%3Dc8f889e3c480f7dc787a573c9a65b6fe%26sharer_shareinfo_first%3Dc8f889e3c480f7dc787a573c9a65b6fe%23rd&s=obsidian)