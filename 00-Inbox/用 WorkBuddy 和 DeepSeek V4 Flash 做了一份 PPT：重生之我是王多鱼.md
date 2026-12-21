---
author: RYANUO
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzUyOTI3MjgyMA==&mid=2247489277&idx=1&sn=839936e2ee55959e029f37cdab26aec6&chksm=fb5e4beb21e63f405eac86e2d2cd1cadeb5c178826590cf1afcade60f0739da994604807f13a&mpshare=1&scene=1&srcid=1221cnsUkjg3AxDHFDnguY7u&sharer_shareinfo=8869513a917c947a650a8fa49d3e3bad&sharer_shareinfo_first=8869513a917c947a650a8fa49d3e3bad#rd
Created: 2026-12-21 12:15:11
tags:
  - 笔记同步助手
id: 0c206021-e1cd-46b5-9118-ac2643b9969e
created: 2026-12-21T13:43:02
updated: 2026-12-21T13:44:15
---

公众号名称：今日在学

作者名称：RYANUO

发布时间：2026-08-06 11:42

## 为什么选了一个这么离谱的主题？

最近一直在测试各种 AI 做 PPT 的工具。说实话，严肃的科技主题、商务汇报做多了特别没意思，生成出来的页面都长一个样。

我干脆换了个思路：让 AI 做一个看起来不正经、但结构必须完整的主题 ——《重生之我是王多鱼，花钱竟然成为了我的烦恼》。

这个主题好在哪里？

-   • 它有明确的人物和故事主线，AI 能顺着叙事往下走；
    
-   • 有具体的场景（花钱任务、时间限制、规则反转），天然适合分章节；
    
-   • 调性偏轻松，排版可以大胆一点，正好能测试 AI 的审美上限。
    

最重要的是，我想看看：**只给一个主题和风格要求，DeepSeek V4 Flash + open-kimi-ppt-skill 到底能不能做出一套能直接用的 PPT。**

## 先交代工具链

这次用的三件套：

-   -   **WorkBuddy**：本地 AI Agent 桌面端，用来跑 skill 和操作文件；
-   -   **open-kimi-ppt-skill**：非官方复刻的 Kimi Slides skill，输出 PPTD 可编辑项目 + PPTX 成品；
-   -   **DeepSeek V4 Flash**：模型 API，负责生成内容结构和页面文案。

整体思路是：我在 WorkBuddy 里安装并调用 open-kimi-ppt-skill，把 PPT 生成任务交给它；内容由 DeepSeek V4 Flash 负责写。生成完成后，skill 会同时给我一份 PPTD 和一份 PPTX，我用浏览器打开 PPTD 编辑器做微调。

![[99-Assets/9ddb0b1eb5e95cd7880ddbc9eb109c4b_MD5.png]]

工具链关系图

## 第一步：配置 DeepSeek V4 Flash API

WorkBuddy 本身不自带模型，需要自己配 provider。这里我用的是 DeepSeek V4 Flash。

打开 WorkBuddy 的设置，找到模型配置那一栏。不同版本界面可能略有差别，但核心字段都一样：

1.  1.  **Provider 选择**：选 `DeepSeek` 或者手动填 OpenAI-compatible 接口。如果你用的是兼容模式，base URL 写 [https://api.deepseek.com/v1](https://api.deepseek.com/v1)。
2.  2.  **API Key**：填你自己的 DeepSeek API Key。注意这个 key 不要写在任何会被上传的仓库里，最好放在 WorkBuddy 的环境变量或本地配置里。
3.  3.  **Model 名称**：写 `deepseek-v4-flash`。有些平台会写成 `deepseek-chat-v4-flash` 或者 `v4-flash`，如果你的调用失败，先去 DeepSeek 文档确认当前模型名。  
        
        ![[99-Assets/de96787d656c29873cc86495a4862bd4_MD5.png]]
        

配置完之后可以先测试一下对话，比如问一句"帮我写一段关于王多鱼花钱烦恼的 200 字开场"。如果模型能正常返回，说明接口已经通了。

## 第二步：安装 open-kimi-ppt-skill

WorkBuddy 支持 SKILL.md 规范的技能，安装方式有两种：

**自动安装（推荐）**

直接在 WorkBuddy 的输入框里说：

```
帮我从 github 安装 open-kimi-ppt skill
```

Agent 会自动把 skill 装到 `～/.agents/skills/open-kimi-ppt` 目录。装完之后可以问它一句"你有哪些 ppt 相关的 skill"，确认已经加载成功。  

![[99-Assets/b66f0c93587c7bbfe234b87f64d6640b_MD5.png]]

**手动安装**

如果自动安装失败，或者 WorkBuddy 没有识别到默认目录，可以手动指定安装路径：

```
npx open-kimi-ppt-skills@latest install --target ～/.workbuddy/skills
```

路径根据你的 WorkBuddy 版本调整。Windows 下把 `～` 换成 `%USERPROFILE%`。

## 第三步：给主题，让它生成 PPT

这是我实际用的提示词：

```
用 open-kimi-ppt 做一个 PPT，主题是：重生之我是王多鱼，花钱竟然成为了我的烦恼。

要求：
- 整体风格：黑色幽默+电影感，配色以深红、金色、黑色为主；
- 8～10 页；
- 每一页有大标题和一句金句；
- 配图从网上找，关键词要和王多鱼、花钱、烦恼、反转相关；
- 最后一页做一页"总结与反思"，不能纯搞笑，要有真实观点。
```

注意：open-kimi-ppt-skill 默认会同时输出两份成果：

-   -   **PPTD 项目**：可以继续编辑，用浏览器打开编辑器；
-   -   **PPTX 成品**：直接能用，已经嵌入了字体和淡入淡出切换动画。

提示词里我特意加了风格要求。前面几次测试我发现，如果只写主题不写风格，生成的页面非常普通，跟任何商业汇报模板没区别。加了"黑色幽默+电影感"之后，AI 在选图、字体、排版上明显更放飞。

![[99-Assets/a509681bc588bd3f9a12d81a5204b974_MD5.png]]

## 第四步：看成品，挑毛病

等了大概三分多钟，生成完成了。第一次打开 PPTX 的时候我其实是有点意外的 —— 居然不是纯文字堆叠。

它把整份 PPT 分成了这几页：

1.  1\. 封面：大字标题 + 电影感人物剪影；
    
2.  2\. 目录：用"三个反转"概括整份 PPT；
    
3.  3\. 重生开局：我成了王多鱼；
    
4.  4\. 任务规则：一个月内花光十个亿；
    
5.  5\. 花钱第一阶段：我以为花钱很简单；
    
6.  6\. 花钱第二阶段：越花越多，越花越焦虑；
    
7.  7\. 终极反转：花钱比赚钱更难；
    
8.  8\. 总结页：从荒诞剧情里看到的真实问题。
    

结构很完整，叙事线也很清楚。优点我列一下：

-   -   **章节节奏合理**：从设定到冲突到反转，没有跳戏；
-   -   **视觉风格统一**：深红、金色、黑色贯穿，符合我的要求；
-   -   **金句抓人**：比如"当你拥有花不完的钱，贫穷反而成了怀念"这种话，很像电影台词；
-   -   **配图有情绪**：虽然图是网上搜的，但关键词抓得准。

![[99-Assets/20d0164238be5744cc5c83a7e5fe2755_MD5.gif]]

## 关于 DeepSeek V4 Flash 的体感

很多人问我，为什么不用 DeepSeek V4 正式版，要用 Flash？

我的考虑是：

-   -   **PPT 生成不需要特别强的推理**：它主要是结构生成、文案生成、格式输出，Flash 够用了；
-   -   **Flash 便宜且快**：生成一次 8～10 页 PPT，成本很低，响应时间也能接受；
-   -   **V4 正式版更贵**：如果要做特别复杂的、需要大量代码推理的任务，再上 V4 正式版。

实际体验下来，Flash 在这个任务上的表现是够用的。结构不出错，文案有亮点，偶尔需要人工润色。如果追求每一页都像设计师手作，那任何 AI 模型都不够，需要人接手。

## 这套工具链的边界

说点实在的。

open-kimi-ppt-skill 已经是目前我用过比较接近"能交付"的 PPT skill 了。它解决了三个关键问题：

1.  1.  **输出格式对**：同时给 PPTD 和 PPTX，既方便编辑又方便直接交付；
2.  2.  **本地编辑器可用**：不用依赖第三方平台的在线编辑器；
3.  3.  **风格可描述**：只要提示词给得清楚，它能做出有区分度的视觉风格。

所以我的结论是：**它能把 PPT 从 0 做到 70 分，剩下的 30 分靠自己。** 对于内部汇报、分享演讲、结构展示类的 PPT，70 分已经够用了。对于要上台提案、对外商务的场合，还是得自己精修。

## 总结

这次用 WorkBuddy + DeepSeek V4 Flash + open-kimi-ppt-skill 做《重生之我是王多鱼》的 PPT，最大的收获不是成品本身，而是对这套工作流的信任度建立起来了。

以前我觉得 AI 做 PPT 就是个玩具，出来的东西要么丑，要么结构乱。现在它的可用度确实到了一个临界点：你只需要在关键环节把好关，剩下的重复劳动可以交给它。

我的建议 workflow：

1.  1\. 写清楚主题 + 风格 + 页数要求；
    
2.  2\. 用 skill 生成初版，同时拿到 PPTD 和 PPTX；
    
3.  3\. 快速浏览结构，删掉明显跑偏的页；
    
4.  4\. 在 PPTD 编辑器里替换图片、压缩文字、重写深度页；
    
5.  5\. 导出最终 PPTX。
    

如果你也被 PPT 折磨过，可以拿一个不那么正经的主题先试试。正经主题 AI 容易保守，反而是这种带叙事和情绪的主题，能逼出它更好的表现力。

**工具清单：**

-   • WorkBuddy（本地 AI Agent）
    
-   • open-kimi-ppt-skill（PPT 生成 skill）
    
-   • DeepSeek V4 Flash（模型 API）
    

  

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_4527da8c-727b-45e0-95b9-6e5d70af8711?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUyOTI3MjgyMA%3D%3D%26mid%3D2247489277%26idx%3D1%26sn%3D839936e2ee55959e029f37cdab26aec6%26chksm%3Dfb5e4beb21e63f405eac86e2d2cd1cadeb5c178826590cf1afcade60f0739da994604807f13a%26mpshare%3D1%26scene%3D1%26srcid%3D1221cnsUkjg3AxDHFDnguY7u%26sharer_shareinfo%3D8869513a917c947a650a8fa49d3e3bad%26sharer_shareinfo_first%3D8869513a917c947a650a8fa49d3e3bad%23rd&s=obsidian)