---
author: PLM LIVE TV
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzkwOTY4NDQ3NA==&mid=2247485459&idx=1&sn=58b8bd842152a25dd1a58dd84b916944&chksm=c059c42d3d84833e3c33b2b4a6ae507366f8cf9f9ace276e44bea75771004616feb1c02b3c81&mpshare=1&scene=1&srcid=1205GGDC6ifqLIVVTkEsoMOH&sharer_shareinfo=09d74d0a8efca950f71adf1f4560052e&sharer_shareinfo_first=09d74d0a8efca950f71adf1f4560052e#rd
Created: 2026-12-05 02:16:23
tags:
  - 笔记同步助手
id: ff33b1a7-a509-4f90-8e1d-98163bcbb333
created: 2026-12-05T14:36:41
updated: 2026-12-05T14:36:54
---

公众号名称：PLM開発従業員

作者名称：PLM LIVE TV

发布时间：2026-11-02 12:16

数据要受控外发，但 AWC 附件页的右键菜单里"下载"人人能点，导出一堆散落本地的文件。你想把这按钮收掉，又不想为它改代码、打安装包。

不用改代码。AWC 留了一个官方入口：**一个站点级首选项，专管"哪些命令不显示"**。

## 第 1 步：F12 找到命令 ID

先要知道那个按钮叫什么。AWC 是网页应用，浏览器里按 F12 打开开发者工具，用元素选择器点到目标按钮上：

![[99-Assets/b0ca43260a9e76523e1565a9ca72e91d_MD5.png]]

F12 定位命令 ID（实施截图）

\*图源：Teamcenter 实施记录（DevTools 定位命令 ID）\*

在 DOM 里找 button 节点上的两个属性：

```
<button id="Awp0ShareURL" command-id="Awp0ShareURL" ...> <button id="Awp0ViewFile" command-id="Awp0ViewFile" ...>
```

**你现在应该看到**：command-id 就是命令的内部名，比如复制链接是 Awp0ShareURL，查看文件是 Awp0ViewFile。把它抄下来——后面填的就是这个字符串。

**预期结果**：一张待隐藏命令的 ID 清单，两三个足够第一轮验证。

## 第 2 步：填进 AWC\_HiddenCommands 首选项

打开 Teamcenter 首选项管理，搜这个名字：

![[99-Assets/52b68a797c26d288de4cf01dd99c6a52_MD5.png]]

AWC\_HiddenCommands 首选项定义（实施截图）

\*图源：Teamcenter 实施记录（站点首选项配置）\*

首选项面板上的关键信息，照着核对：

| 字段 | 值 |
| --- | --- |
| 名称 | AWC\_HiddenCommands |
| 描述 | Defines the list of commands that should be hidden from Active Workspace client |
| 位置 | Site（站点级） |
| 类型 | 字符串 |
| 多个值 | 是 |

值的填法：**一行一个命令 ID**。官方描述原文已说明用途——定义要从 AWC 客户端隐藏的命令清单。实施例子里填的就是第 1 步抄下来的 Awp0ShowObjectCellDataset 和 Awp0ViewFile。

**预期结果**：首选项保存成功，Site 位置、多值字符串两个属性没填错。

## 第 3 步：重开 AWC 验证

首选项是站点级生效，重开一个 AWC 会话，回到同一个对象的附件页，右键：

![[99-Assets/ac7e4444771bc81c7176efa6d219dff6_MD5.png]]

隐藏后的右键菜单（实施截图）

\*图源：Teamcenter 实施记录（命令隐藏后的显示效果）\*

**你现在应该看到**：菜单里目标命令没了——截图里的共享子菜单只剩复制链接、PLM XML 导出、关注、打印、生成 PDF，原来的查看/下载入口不再出现。

**同时确认没误伤**：翻两个别的对象类型，正常该有的命令还在。首选项是全局清单，不分对象类型，多看两眼是必要动作。

## 三步流程回顾

![[99-Assets/6deb3bf7d24369a76f2cb71a04a32454_MD5.gif]]

隐藏命令三步（示意）

\*示意动画，非真实界面操作\*

## 四个翻车点

| 现象 | 原因 | 怎么办 |
| --- | --- | --- |
| 填了没反应 | ID 抄错或大小写不对 | 回 F12 重新核对 command-id |
| 部分用户还能看到 | 旧会话缓存 | 让用户重开 AWC 会话再验 |
| 想只对某类对象隐藏 | 首选项是全局清单 | 这条路走不通，需另走命令条件可见性定制 |
| 命令"消失"但功能被绕过 | 只藏了界面入口 | 受控外发要靠权限和流程兜底，不是藏按钮 |

**最后一条最重要**：隐藏命令管的是"看不见"，管不住"绕过去"。数据外发控制是权限和发布流程的事，界面清理只是体验优化——方案里别把这两件事写混。

## 结尾

这个首选项的另一价值是给二次开发擦屁股：自己注册的命令下线时，同样塞进 AWC\_HiddenCommands，不用重发客户端包。

**口诀：F12 找 ID，进站点首选项，重开会话验菜单。**

参考：Siemens Teamcenter 2506/2512 官方文档（AWC\_HiddenCommands 首选项说明以实施环境首选项面板原文为准）

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_dc786593-ba4b-48b8-b5fa-d2c1cc9dc0d0?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwOTY4NDQ3NA%3D%3D%26mid%3D2247485459%26idx%3D1%26sn%3D58b8bd842152a25dd1a58dd84b916944%26chksm%3Dc059c42d3d84833e3c33b2b4a6ae507366f8cf9f9ace276e44bea75771004616feb1c02b3c81%26mpshare%3D1%26scene%3D1%26srcid%3D1205GGDC6ifqLIVVTkEsoMOH%26sharer_shareinfo%3D09d74d0a8efca950f71adf1f4560052e%26sharer_shareinfo_first%3D09d74d0a8efca950f71adf1f4560052e%23rd&s=obsidian)