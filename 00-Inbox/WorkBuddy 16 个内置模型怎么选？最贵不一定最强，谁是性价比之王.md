---
author: 山竹做科研AI
source: 微信公众号
url: https://mp.weixin.qq.com/s?__biz=MzY4NTQ2NDkxOQ==&mid=2247485127&idx=1&sn=efcbf688c216c8dcbb1f6b040a327218&chksm=f2de4f89e7b0a85a6be31ddc5ab25653edbdd472aff068ae72039344146bcd80630946fe26ec&mpshare=1&scene=1&srcid=1218eUMZ3VtcsSqEHYnefoyN&sharer_shareinfo=5fedf76327dff9e9d84c0dddc7bd219c&sharer_shareinfo_first=5fedf76327dff9e9d84c0dddc7bd219c#rd
Created: 2026-12-18 13:09:58
tags:
  - 笔记同步助手
id: 3230e085-c080-451d-a8a2-02f2527a1f81
created: 2026-12-21T13:43:03
updated: 2026-12-21T13:44:18
---

公众号名称：山竹做科研AI

作者名称：山竹做科研AI

发布时间：2026-12-08 12:00

大家好，我是山竹。

有朋友在后台问，刚打开 WorkBuddy 的模型下拉框，里面一下子列了十几个模型，后面还跟着 0.08x、0.69x、1.62x 这些数字，以及「限时免费」「夜间折扣」「订阅优先」三个标签，不知道哪个强、哪个省积分，也不知道科研干活该先点哪一个。

![[99-Assets/0867f7e2acf3904b6f8555860fe32e91_MD5.png]]

图1｜WorkBuddy 内置模型列表上半截，共展示 9 个模型与对应的倍率、状态标签。

![[99-Assets/dafcf56a40bf03934d66cb6f2e2b9da8_MD5.png]]

图2｜WorkBuddy 内置模型列表下半截，除顶部两行重叠外，补齐了其余 7 个内置模型，两张截图合计涵盖 16 个可选模型。

\*结论是：列表里的 0.00x 到 1.62x 是扣积分的计价倍率，与模型强弱和回答速度没有直接对应关系；同一厂商的老版本和早期公测代号依然留在列表里，只按价格高低选型很容易多花冤枉分。\*

因为模型数量较多，我把这次测评拆成上下两篇。这篇上篇先结合 2026 年 12 月 7 日可核查的官方技术报告和国际第三方榜单，把倍率规则、16 个模型的发布时间、能力梯队与避坑点一次讲清；下篇再精选代表模型，用同一份真实科研数据表在 WorkBuddy 里跑实机清洗、统计检验与出图。

> 倍率和三个标签分别是什么意思

刚接触这类工具时，最常见的误解是把 1.62x 当成速度快 1.62 倍，或者当成能力最强的标志。实际规则刚好相反，它决定的是每次调用扣多少积分。

• **倍率（0.00x–1.62x）决定单位消耗**：WorkBuddy 扣减积分受输入输出 Token 数量、面板倍率和执行模式共同影响。在相同的文本长度与工具调用轮次下，选 1.62x 模型消耗的积分大约是 0.08x 模型的 **20 倍**。而且 WorkBuddy 属于智能体（Agent）工作台，读表、写脚本、修报错往往要连续跑很多轮，历史上下文会不断累积，高倍率模型在长任务里的积分消耗会明显放大。

• **「限时免费（0.00x）」目前只有 Hy4 flash**：这个标签表示当前阶段调用不扣积分，适合刚入门时熟悉界面、测试提示词，以及批量做格式整理等基础工作。

• **「夜间折扣」对应错峰省分机制**：按目前公开规则，GLM-5.2 在每天 23:00 至次日 08:00 享受限时立减；DeepSeek-V4.1-Flash 与 DeepSeek-V4-Pro 的优惠时段更宽，除工作日 09:00–12:00 和 14:00–18:00 为高峰原价外，工作日午休、夜间以及周末全天均享 **5 折**计费。

• **「订阅优先」代表付费订阅权限与通道倾斜**：带这个标签的模型（例如 GLM-5.4、Kimi-K3.1-Pro、GLM-5.3-Flash）主要面向付费订阅用户开放完整手动点选和优先响应通道，免费账号通常无法在列表里直接指定调用。同时基础积分按月发放、当月清零不结转，系统默认先扣临期积分，规划任务时顺手看一眼余量会更从容。

> 官方评测和国外排行榜分别看什么

理解模型能力时，把各家厂商发布会截图直接拼在一起看往往容易犯迷糊。原因很现实：每家发布新模型时，都会把自家表现最好的几套测试题放前面，比如腾讯内部会重点看贴近办公软件的 WorkIndex，各家也都有自己的编程或金融内部集。

想把 WorkBuddy 里这批模型放进同一把尺子里量，先看 **Artificial Analysis（简称 AA）的开源权重模型榜单**。它把推理、编程、科学问答和办公知识工作打包成 Intelligence Index v5 综合指数，在图 3 里可以直接看到 WorkBuddy 内置的几款主力开源模型位置：

![[99-Assets/7b7aba39ff515b230bf7516635308348_MD5.png]]

图3｜Artificial Analysis 开源权重模型智能指数榜（v5.0.2，2026 年 12 月 7 日实景截取），WorkBuddy 列表里的 Kimi K3.1 Pro（47 分）、Tencent Hy4（35 分）与 DeepSeek V4.1 Flash 1017（32 分）直接在同一标尺下对比。来源：artificialanalysis.ai/models/open-source。

在此基础上，再把 AA 官网已经收录的 **WorkBuddy 内置模型 v5 分数** 和它们各自在 **WorkBuddy 里的积分倍率** 合到同一张坐标图里，就能一眼看出“谁强、谁省分”：

![[99-Assets/6bae3481c87f71362c5e1df80b0ea72c_MD5.png]]

图4｜WorkBuddy 内置模型“能力分数 vs. 积分倍率”分布图，仅纳入列表内且 2026 年 12 月 7 日核实到同口径 AA v5 分数的型号；左上角黄色区域是兼顾低倍率与高得分的主选区。

除了 AA 的综合能力分，平时查资料还可以顺手看两个维度作为补充：**LiveBench 2.0** 定期更新题库来防止模型背题，侧重无污染的编程与数据分析；**LMArena** 靠人类盲测投票算 Elo 分，更贴近日常多轮对话的体感。

> 16 个内置模型的发布时间与能力梯队

先把整体坐标说清：在 2026 年 12 月 7 日的 **Artificial Analysis Intelligence Index v5** 口径下，海外闭源头部梯队（如 Claude Fable 5.2、GPT-6.2 Astra、Gemini 4 Neon）大约在 **62–65 分**区间。把 WorkBuddy 列表里的 16 个模型按同口径分数、发布时间与实际定位收拢后，大致可以分成四个档位。

![[99-Assets/6f1db03c1898eca6493825635517f846_MD5.png]]

图5｜WorkBuddy 16 个内置模型梯队、倍率与避坑速查卡（按 2026 年 12 月 7 日公开资料整理，仅标注同口径核实到 AA v5 分数的型号）。

**第一档是头部主力（适合复杂推理、长程工作流与多步科研任务）**，包含 4 个模型，都在 10 月底至 12 月初密集发布或更新：

• **MiniMax-M4（0.35x，2026 年 12 月 3 日发布）**：总参数 2.74T、每次激活 66B，原生支持图文视频与常驻深度推理，AA v5 拿到 **47 分**。作为 12 月初刚上的新旗舰，它在列表里只需要 0.35x 且不带「订阅优先」门槛，是目前综合性价比最突出的主力之一。

![[99-Assets/499d4fff081993107f2d1ff0a08005b0_MD5.png]]

图6｜MiniMax-M4 官方技术报告基准对比图，左侧显示 M4 在 FrontierCode-AA 2.0、Agent Arena 等 6 项测试中与同框开源型号（Kimi K3.1、DS V4.1、GLM 5.3）及闭源模型的得分对比，右侧展示解码吞吐曲线。来源：github.com/MiniMax-AI/MiniMax-M4。

• **Kimi-K3.1-Pro（0.97x 订阅优先，2026 年 10 月底至 11 月初发布）**：约 2.8T 总参 / 104B 激活，联合强化学习后训练的旗舰，AA v5 同样达到 **47 分**，在长周期工具调用、科研文献检索与结构化分析上比较稳，只是单任务推理耗时偏长、倍率接近 1x。

• **Step-5（0.33x，2026 年 12 月 1 日发布）**：阶跃星辰 12 月初正式发布的新旗舰（600B/27B 激活），AA v5 达到 **40 分**。它最值得留意的特点是输出更克制，官方数据显示相比预览版总输出 Token 减少约 38%、单任务加权平均输出 Token 减少 53%，适合怕模型长篇大论烧积分的场景。

![[99-Assets/ea21f93de2226e2101479e4571a8772e_MD5.png]]

图7｜Step-5 官方效率对比图，从 Step 5 Preview 到正式版 Step 5，AA 智能指数跨过 40 分线，同时单任务输出 Token 明显向左大幅缩减。来源：stepfun.com/step-5。

• **GLM-5.4（0.69x 订阅优先，2026 年 11 月 23 日发布）**：智谱首次采用 Loop Transformer 架构的新旗舰，AA v5 约 **42 分**，主打多模态泛编程与长流程中的自我检查验证。官方消融对照也显示，引入 Loop 架构后在数理与科学推理上提分的同时，平均输出长度也有所下降。

![[99-Assets/ef5c055505ab7389831119431aef6ca6_MD5.png]]

图8｜智谱官方发布的 GLM-5.4 Loop 架构对照表，加入 Loop 后 AIME25、GPQA-Diamond（科学推理）、MMLU-Pro 等五项均呈上升，且平均输出 Token 下降 2% 至 14.9%。来源：z.ai/blog/glm-5.4。

**第二档是均衡与错峰主力（适合常规脚本、文献提炼与日常办公）**，同样有 4 个模型：

• **Hy4（0.29x，2026 年 11 月 4 日发布）**：腾讯混元旗舰（770B/49B 激活），首次完整引入视觉理解与电脑操作（Computer Use），AA v5 约 **35 分**，并且针对 WorkBuddy 的文档、表格和 PPT 场景做了专门协同优化。

![[99-Assets/4bb297196c7f1d1d8038202e487b7340_MD5.jpg]]

图9｜腾讯混元 Hy4 官方 12 项公开与内部基准对比图，可看出 Hy4（蓝色柱）在 WorkBuddy 对应的办公与桌面操作任务（如 OSWorld 2.1、E-Bench 2.0）上保持较高完成度。来源：huggingface.co/tencent/Hy4。

• **DeepSeek-V4.1-Flash（0.11x 夜间折扣，2026 年 9 月 9 日发布）**：552B 骨干、解码仅激活 16B，具备原生视觉能力，AA v5 约 **32 分**。它在日常低倍率、尤其是夜间/周末 5 折时段下的成本优势很明显。

![[99-Assets/387c6a1a4bbe0e5b5f8c0150407c58bc_MD5.png]]

图10｜DeepSeek-V4.1-Flash 官方四项智能体测试柱状图，蓝色柱展示其与 Kimi-K3、GLM-5.3 等模型在 Terminal-Bench 3.0、DeepSWE v1.1 等项目上的对照成绩。来源：huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash。

• **Xiaomi MiMo-V2.6-Pro（0.13x，2026 年 9 月发布）**：小米全模态旗舰（1.02T/42B 激活），AA v5 约 **30 分**，官方曾公开展示过它在代码工程及新材料科研文献调研、分子模拟辅助上的应用，日常 0.13x 的定价门槛也很低。

![[99-Assets/9a98b8011108fff8fcd618e85af0f4a3_MD5.png]]

图11｜小米官方发布的 MiMo-V2.6 系列基准横评总表，橙色条展示 MiMo-V2.6-Pro 在编程、通用智能体、视觉编码与安全测试中与 DeepSeek-V4.1-Flash、GLM-5.3 等型号的对比。来源：mimo.xiaomi.com/mimo-v2-6。

• **DeepSeek-V4-Pro（0.51x 夜间折扣，2026 年 4 月预览 / 8 月中旬正式版）**：1.6T/49B 激活的老牌长程终端主力（AA 平台上较早登记的 0813 版为 23 分），在白天性价比不如 9 月推出的 V4.1-Flash，更适合放在夜间或周末 5 折时段跑纯文本复杂推演。

**第三档是极速低价与零消耗档（适合练手、批量初筛与轻量文本整理）**，包括 **Hy4 flash**（0.00x 限时免费，2026 年 11 月 16 日发布，约 220B–224B 总参 / 12B 激活，解码超 150 tps）、**MiniMax-M3.1-Flash**（0.08x，2026 年 10 月中旬正式推出，428B/23B 激活）和 **GLM-5.3-Flash**（0.08x 订阅优先，2026 年 8 月 26 日发布，AA v5 **28 分**）。注意这三款 Flash 模型里，Hy4 flash 与 MiniMax-M3.1-Flash 目前暂未见 AA v5 的同口径公开分数，但腾讯在官方盲测里给出了非常有参考价值的数据：

![[99-Assets/e582716275c0b48c7aa6e861b0bb048b_MD5.png]]

图12｜腾讯官方内部 85 位用户、259 项日常办公任务的盲测对比：Hy4 flash 端到端中位耗时 6.7 分钟、折算单任务成本 ¥0.26，用户满意度（2.79/4）接近 Claude Haiku 5.5（2.81/4）。来源：huggingface.co/tencent/Hy4-flash。

> 列表里容易踩坑的四个地方

把 16 个模型的发布时间和倍率对齐后，有 4 个新手很容易掉进去的误区：

1\. **最贵的 Kimi-K3（1.62x）反而是老版本**：Kimi-K3 是 2026 年 7 月中旬的基座版本，在列表里标价全场最高；而 10 月底推出的加强版 Kimi-K3.1-Pro 倍率只要 0.97x。看下面 Kimi 官方在 xdev-bench-hard 上的数据就能直接看清两代差距：

![[99-Assets/db8176d5097fe44f6e730f85ac3fb0cd_MD5.png]]

图13｜Kimi 官方公布的 xdev-bench-hard 测试表，Kimi K3.1 Pro 成功率 64.5%、解题率 81.0%，显著高于同框的旧版 Kimi K3（15.9% / 33.3%）。来源：kimi.ai/blog/kimi-k3-1-pro。

2\. **白天选 GLM-5.2 或 GLM-5.3 不划算**：GLM-5.2（6 月发布）白天倍率 0.79x，GLM-5.3（8 月发布）倍率 0.69x，而 11 月底用上新架构的 GLM-5.4 倍率也是 0.69x。下面智谱官方图也显示，仅从 5.2 到 5.3 的跨代提升幅度就很大，没有必要在白天多花积分停留在 5.2。

![[99-Assets/5c126d2a32f6d68447e186a4394294b6_MD5.png]]

图14｜智谱官方发布的 6 项基准对比，蓝色柱 GLM-5.3 在 Terminal Bench 3.0（28.3 vs 4.6）与 DeepSWE（66.9 vs 46.2）上大幅拉开绿色柱 GLM-5.2。来源：github.com/zai-org/GLM-5。

3\. **Space-Bunny 和 MiniMax-M3.1-Flash 其实是一个模型**：Space-Bunny（社区常叫“太空兔”）是 9 月下旬海外平台上的匿名公测代号，10 月中旬已经由 MiniMax 正式揭晓对应 MiniMax-M3.1-Flash。列表里同时保留了这两个名字且都是 0.08x，选后者即可，不用重复测试。

4\. **不要忽略 12 月新出的两款低倍率主力**：MiniMax-M4（0.35x）和 Step-5（0.33x）发布都才几天，公开基准成绩已经站在国产第一梯队，但倍率只有高价旗舰的三分之一到一半左右，对不想开高阶订阅或想控制日常积分开销的用户非常友好。

> 科研新手的初版选型建议与下篇实测预告

结合上面的倍率规则与榜单定位，如果现在就要在 WorkBuddy 里开始处理科研工作，可以先按下面这张初版速查卡来配对，避免一上来就用高倍率模型跑琐碎任务：

![[99-Assets/8a9dea867cf4431a8754831d1a799f6f_MD5.png]]

图15｜科研场景初版选型对照卡（上篇整理版，重点区分零成本试跑、日常性价比主力与错峰省分策略）。

需要说明的是，公开榜单测的多是通用编程、金融分析和标准问答，**具体落到临床和实验科研里常见的脏数据表格清洗、正态性前提检查、统计三线表输出以及科研组合图排版，各家模型的实际稳定度往往和榜单名次不完全一致**。

所以下一篇我们会直接上真机，从上述不同梯队里挑出 5 到 6 个代表模型（覆盖 0.00x 的 Hy4 flash、0.11x 的 DeepSeek-V4.1-Flash、0.29x 的 Hy4、0.33x 的 Step-5、0.35x 的 MiniMax-M4 以及 0.69x/0.97x 的订阅旗舰），在 WorkBuddy 里用同一份真实科研数据表、同一套提示词同题实测，记录各自的一次跑通率、数值准确度、真实耗时和实际扣分账单。

你平时用 WorkBuddy 跑得最多的科研任务是文献整理、统计作图，还是论文修改，也可以在留言区告诉我，下篇实测时一并测给你看。

> 参考来源

\[1\] Artificial Analysis Open-Source Models & Intelligence Index v5（2026 年 12 月 7 日实景核对）：https://artificialanalysis.ai/models/open-source

\[2\] MiniMax-M4 官方技术报告与仓库：https://github.com/MiniMax-AI/MiniMax-M4

\[3\] 阶跃星辰 Step-5 官方发布页：https://www.stepfun.com/step-5

\[4\] 智谱 GLM-5.4 官方技术博客与 GLM-5 系列仓库：https://z.ai/blog/glm-5.4 与 https://github.com/zai-org/GLM-5

\[5\] 腾讯混元 Hy4 与 Hy4 flash 官方仓库：https://huggingface.co/tencent/Hy4 与 https://huggingface.co/tencent/Hy4-flash

\[6\] DeepSeek-V4.1-Flash 与 DeepSeek-V4-Pro 官方仓库：https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash 与 https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro

\[7\] 小米 MiMo-V2.6 官方发布页与模型卡：https://mimo.xiaomi.com/mimo-v2-6 与 https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL

\[8\] Kimi-K3.1-Pro 官方技术博客与模型卡：https://www.kimi.ai/blog/kimi-k3-1-pro 与 https://huggingface.co/moonshotai/Kimi-K3.1-Pro

  

---

内容效果不满意？[点此反馈](https://feedback.notebooksyncer.com/feedback/cf_cebe5b7c-ee2c-4975-aabd-307b65412b3a?u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzY4NTQ2NDkxOQ%3D%3D%26mid%3D2247485127%26idx%3D1%26sn%3Defcbf688c216c8dcbb1f6b040a327218%26chksm%3Df2de4f89e7b0a85a6be31ddc5ab25653edbdd472aff068ae72039344146bcd80630946fe26ec%26mpshare%3D1%26scene%3D1%26srcid%3D1218eUMZ3VtcsSqEHYnefoyN%26sharer_shareinfo%3D5fedf76327dff9e9d84c0dddc7bd219c%26sharer_shareinfo_first%3D5fedf76327dff9e9d84c0dddc7bd219c%23rd&s=obsidian)