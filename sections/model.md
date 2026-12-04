# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页

## 赛道研究

**用完成一次任务的总成本比较模型**　模型按能力和价格分档后，高频应用的毛利取决于实际调用次数、重试和成功率。较低的 Token 单价只有在交付质量相当时才有比较意义。

验证　在同一任务集上记录成功率、重试次数和每次成功的成本。

出处　AI策略组-本周三知-20261101.docx，第 16 段

**便宜的模型，完成一项合格任务也更便宜吗？**　周报判断，模型竞争正转向每项成功任务的成本。两个模型即使每百万 Token 的报价相近，完成同一任务所需的输出长度、调用次数和重试也可能让实际账单拉开。

出处　AI策略组-本周三知-20261101.docx · 正文第16段

- 支持 · [MathArena 11 月 13 日新增评测：两个基础单价相同的模型，每题账单相差约 14 倍](<https://matharena.ai/models/gemini_gemini_4_carbon>) · 10 月 BrokenArXiv 同题组中，Carbon 每题 18.06 美元、得分 82.72%，Sol 为 1.30 美元、80.25%。两者列示基础输入/输出价同为每百万 Token 2/10 美元。相近得分下，单价无法区分实际成本；两者推理配置、执行框架不同，且不含人工返工，不能直接当企业工单成本。

- 相关 · [千问公布 Work360 任务成本与用量对照](<https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max>) · 厂商同时报告用量和平均任务成本，印证可测量的成本项。没有同一验收标准下的失败、重试与返工总账，尚不能判定单位成功成本排序发生变化。

### 世界动作模型从伙伴测试走向开放适配

Runway公开Praxis-1权重及推理、微调代码，采用Apache 2.0。

**判断**　若模型可跨本体迁移且适配成本下降，竞争优势可能更多落在真实数据、控制接口和部署反馈。

**验证**　比较跨本体任务成功率、适配数据量和工程时长，并记录推理硬件、控制延迟、人工接管及长时间运行失败。

[Runway Praxis-1公开发布](<https://runway.com/news/company-news/praxis-1-is-now-available>) · [The Embodiment Gap in Robot Foundation Models](<https://arxiv.org/html/2608.18433>)

### 千问 4 Max 的任务成本降幅能否带进业务预算？

阿里在自有 Work360 评测上报告，相比上代，High 推理档消耗的 Token 少了 35%，平均每项任务成本下降约 60%。独立测试方 Spring Prompt 在商品文案测试中测得，千问 4 Max 有 39.3% 可稳定直接发布，定价相近的 GPT-6.1 Terra 为 64.3%。

**判断**　模型选型应按具体交付物分别核算每份合格产出的成本。生成一份文案更便宜，只有在修改和重试没有吃掉节省时，才会降低交付成本。

**验证**　固定商品、合规规则和验收人，对每个模型重复跑相同简报；计入失败调用及编辑工时，再比较每份可上线文案的总成本。

[阿里云发布说明与 Work360 结果](<https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max>) · [Spring Prompt 独立商品文案等任务评测](<https://springprompt.com/blog/qwen4-max-review>)

## 相关资讯 · 192 条

- [中国电信发布星辰大模型Xing4.1-Preview](<https://www.163.com/dy/article/LDASNR2M053469RG.html>)  
  网易科技频道 · 网易号 · 2026-12-04 18:07

- [OpenAI的IPO前夜，“剧本变了”](<https://36kr.com/p/4097722330088710?f=rss>)  
  美国当地时间12月3日消息，在推进新一轮私募融资、冲刺2027年上半年首次公开募股（IPO）的关键阶段，OpenAI遭遇了意外的年末增长失速。 据外媒报道，截至11月底，OpenAI的年化营收停留在500亿美元左右，与两个月前的第三季…  
  36氪 · 2026-12-04 17:40

- [中国电信发布星辰大模型 Xing4.1-Preview，基于国产芯片、框架完成训练](<https://www.ithome.com/1/037/086.htm>)  
  IT之家 12 月 4 日消息，中国电信今日正式发布星辰大模型系列新成员 Xing4.1-Preview，此前该模型已在各大平台开源。 据介绍，作为一款全栈自主可控的新一代基础大模型，其采用 MoE 混合专家架构， 基于国产芯片和国产…  
  IT之家 · 2026-12-04 17:00

- [云、算力、Token 等新兴业务快速演进，工信部规范互联网数据中心业务计费管理工作](<https://www.ithome.com/1/037/075.htm>)  
  IT之家 12 月 4 日消息，今日，工业和信息化部印发《关于规范互联网数据中心业务计费管理工作的通知》，官方就相关内容解读进行解读。 据介绍，互联网数据中心业务（IT之家注：以下简称 IDC 业务）是支撑数字经济发展、赋能人工智能创…  
  IT之家 · 2026-12-04 16:30

- [腾讯开放 Hy4 数学原始思维链：开源 HyProver 系统，评测幻觉率仅 9.5%](<https://www.ithome.com/1/037/073.htm>)  
  IT之家 12 月 4 日消息，腾讯混元团队今日发文，宣布开放 Hy4 大模型在数学研究任务中的原始思维链轨迹，并开源了用于数学证明的多智能体系统 HyProver，旨在让开源模型成为数学家的实用助手。 当前，前沿闭源模型虽能攻克部分…  
  IT之家 · 2026-12-04 16:29

- [奥特曼马斯克握手言和，Grok Build重获全系GPT-6](<https://36kr.com/p/4097398517941506?f=rss>)  
  硅谷老冤家奥特曼和马斯克突然握手言和了？？ 就在刚刚，OpenAI官宣撤回对AI编程神器Grok Build（原名Cursor）的断供决定，与SpaceX签下一纸全新合作协议。 不仅原有的模型直连服务全部恢复，OpenAI甚至把前几天…  
  36氪 · 2026-12-04 15:14

- [OpenAI Revenue Slowdown Report Fuels Global AI Selloff](<https://www.bloomberg.com/news/articles/2026-12-04/openai-is-falling-behind-internal-revenue-target-wsj-says>)  
  Bloomberg · 2026-12-04 12:12

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [从“造脑”到“造身”：大模型公司走向具身智能](<https://36kr.com/p/4097282559645312?f=rss>)  
  12月初，两条招聘信息在AI行业里引起关注。DeepSeek在官网“多模态理解研究员”序列下正式挂出了具身智能方向，团队使命一栏写着一句话：“AGI绝不会止步于文本，迈向AGI的关键一环，在于让模型拥有理解物理世界、改变物理世界的能力…  
  36氪 · 2026-12-04 11:53

- [领跑大模型记忆赛道：MemoraX AI 郝建业谈落地瓶颈，斩获 36氪 WISE2026 双料大奖](<https://36kr.com/p/4097382241912070?f=rss>)  
  近日，在 36氪举办的 WISE2026 商业之王大会 上， MemoraX AI 创始人兼 CEO 郝建业 受邀出席主会圆桌《大模型之后的 AI 走向，下一个爆发点在哪里》，分享了关于大模型与智能体（Agent）落地的前沿思考。同期…  
  36氪 · 2026-12-04 11:53

- [Wield获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14709229>)  
  Wield 是一家AI 原生商业化基础设施服务商，公司判断，随着 AI 产品按调用量、算力消耗与任务结果计费成为主流，传统固定订阅与老旧计费平台已无法支撑复杂商业模式，企业被迫投入大量工程师自建变现系统。Wield 从底层重构面向 A…  
  IT桔子 · 2026-12-04 11:22

- [营收增长失速！OpenAI 11月年化收入500亿美元，比预期少20%](<https://www.163.com/dy/article/LDA3ABBR05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-04 11:05

- [Cognition宣布完成超过30亿美元融资](<https://www.itjuzi.com/investevent/14709208>)  
  Cognition AI是一家AI程序员技术研发应用商，发布了一款名为Devin的人工智能编程助手。其掌握了全栈技能，能自主学习不熟悉的技术，端到端地构建和部署应用程序，自己改bug，还能训练和微调自己的AI模型。近日，Cogniti…  
  IT桔子 · 2026-12-04 10:04

- [OpenAI Trails Internal Targets in Year-End Push to Increase Revenue](<https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-04 09:58

- [芯界光核已经新一轮亿元级融资](<https://www.itjuzi.com/investevent/14709204>)  
  芯界光核专注打造Photonic Nexus全光互联平台，面向AI算力集群、高性能计算和下一代智算中心，提供从硅光芯片、光引擎到光交换系统的全光互联解决方案。今天，芯界光核已经完成了自今年成立以来的第三轮亿元级融资，华控基金领投，东方…  
  IT桔子 · 2026-12-04 09:49

- [Qwen4-35B-A3B 发布，vLLM 实现 Day-0 支持](<https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b>)  
  Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B，vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 众武 PPU。  
  vLLM 官方博客（RSS） · 2026-12-04 08:00

- [The most important indicator in AI hasn’t turned red yet](<https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/>)  
  Closely watched GPU rental prices are holding steady as the compute market assesses the state of Nvidia.  
  TechCrunch · 2026-12-04 03:59

- [Huang explains why Nvidia banned Megaspeed in June 2025](<https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/>)  
  Nvidia stopped supplying Malaysian data center operator Megaspeed with AI chips in June 2025 after the company resisted  
  TechCrunch · 2026-12-04 00:40

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [警惕OpenAI，成为AI产业下一个“大雷”](<https://36kr.com/p/4096443947648002?f=rss>)  
  OpenAI，现在可能正在变成AI行业最大的那个“雷”。 你敢信吗？今年3月，OpenAI还是资本市场的绝对顶流，顶着8520亿美元的天价估值，一口气融了1220亿美元，直接把全球私募融资的天花板给捅穿了。 这才过去八个多月，剧本直接反转。  
  36氪 · 2026-12-03 20:46

- [每天花1300美元调用Claude，竟被Anthropic突然封禁，AI公司“喊冤”：代码和日志都可以给，可解释一周无人回应](<https://36kr.com/p/4096334575878917?f=rss>)  
  如果你每天花近 1300 美元（约合人民币 8656 元）调用一个大模型，突然有一天，它告诉你：“你的组织已被暂停使用该模型。”你会是什么反应？ 更离谱的是，你既没有欠费，也没有拿它训练自己的模型，只是在正常跑自动化测试——这不是假设，而是  
  36氪 · 2026-12-03 19:33

- [独家｜字节Seed首次分享大模型技术思考和路线](<https://36kr.com/p/4096279477109254?f=rss>)  
  文｜邓咏仪 张雨忻 编辑｜张雨忻 今年7月的Seed内部会议上，字节跳动高层明确“不蒸馏”引发关注。但他们怎样做出这个决定，有哪些考虑，并没有太多公开信息。 《智能涌现》了解到，字节跳动Seed管理层朱文佳今天在2026字节跳动奖学金活动的  
  36氪 · 2026-12-03 18:15

- [大模型天才，集体转向机器人](<https://36kr.com/p/4096261676811008?f=rss>)  
  大模型行业还在疯狂抢人， 一批做大模型的人，却开始转身去造机器人了。 近日，据《晚点LatePost》报道，前Kimi、混元研究总监谭旭加入智元机器人，负责下一代具身模型研发。 无独有偶。《Z Finance》也报道称，前OpenAI研究员  
  36氪 · 2026-12-03 18:14

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [AWS Helps OpenAI and Anthropic Models Run in Private Data Centers](<https://www.theinformation.com/briefings/aws-helps-openai-anthropic-models-run-private-data-centers>)  
  The Information · 2026-12-03 06:18

- [The demand for frontier intelligence](<https://openai.com/index/the-demand-for-frontier-intelligence>)  
  OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies acros…  
  OpenAI · 2026-12-03 04:00

- [谷歌发布 Gemini 4 Live / Gemini 4 Live Translate：初始延迟降至 0.39 秒，新增 2000+ 预设语音](<https://www.ithome.com/1/036/051.htm>)  
  谷歌发布 Gemini 4 Live 与 Gemini 4 Live Translate 两款模型，大幅压低实时交互延迟。  
  IT之家·人工智能 · 2026-12-03 01:36

- [Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate 实时音频模型](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/>)  
  Google 发布 Gemini 4 Live 和 Gemini 4 Live Translate 两款实时音频模型。  
  Google Blog：AI（RSS） · 2026-12-03 01:00

- [AI2 发布开源视觉网页智能体 MolmoWeb 2，27B 版用 RL 提升 browsing 任务成功率](<https://huggingface.co/blog/allenai/molmoweb2>)  
  AI2 发布视觉网页智能体 MolmoWeb 2，开源三个尺寸的模型权重、训练数据、训练代码与数据生成 pipeline，基于 Qwen3.5 经两阶段 SFT 和异步 RL 训练。  
  Hugging Face 社区博客 · 2026-12-02 23:59

- [George Hotz 称 AI 现在比他更聪明且领先不会很快消失](<https://the-decoder.com/us-security-hacker-george-hotz-says-ai-is-now-smarter-than-he-is-and-wont-lose-that-lead-anytime-soon/>)  
  著名黑客 George Hotz 发文称 AI 现在比他更聪明，且这一领先不会很快消失。他表示 GPT-6.2 Astra 写短代码块更优，Gemini 4 Neon 写 GPU kernel 更好，Claude Fable 5.2 协调多个 Opus 实例在时间压力下搭出了性能更好的服务器，并承认自己低估了进展。  
  The Decoder：AI News（RSS） · 2026-12-02 23:01

- [OpenAI 向更多 ChatGPT 用户开放 Dots 智能体，移动端将新增专属入口](<https://www.ithome.com/1/036/035.htm>)  
  据 CNET 报道，OpenAI 正在向 ChatGPT Plus 订阅用户、企业版用户及欧洲地区用户开放 Dots 智能体，该产品于今年 9 月 DevDay 首次推出，基于 GPT-6 Astra 模型，可主动独立完成任务。  
  IT之家·人工智能 · 2026-12-02 22:59

- [IBM 发布 Granite Docling V2 开源 2B 与 500M 视觉语言模型，可将页面转为 DocLang 结构化文档](<https://www.marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion/>)  
  IBM Docling 团队发布 Granite Docling V2，包含 2B 和 500M 两个 Apache 2.0 开源视觉语言模型，可将页面图像单次转换为保留元素类型、位置和阅读顺序的 DocLang 标记。  
  MarkTechPost（RSS） · 2026-12-02 21:17

- [Sequoia, Index, and Bessemer back Ora’s $75M bet to make the web ready for AI agents](<https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/>)  
  Ora, valued at $435M just six months after its founding, is working with Google, Anthropic, and OpenAI on AI agent resea  
  TechCrunch · 2026-12-02 21:00

- [AWS 发布 Trainium3SR 双芯片方案，并计划 2028 年底前再部署 200 万块 Nvidia GPU](<https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/>)  
  AWS 在 re:Invent 2026 上发布 Trainium3SR 双芯片组合，用搭配定制 SRAM 芯片加速解码阶段，Ergo 模型的生成速度预期从 400 tokens/s 提升到 2,200 tokens/s，先以 Ergo Turbo 有限预览推出。  
  The Decoder：AI News（RSS） · 2026-12-02 20:41

- [Paul Iusztin 讲解如何从零构建 LLM wiki 项目记忆层](<https://www.oreilly.com/radar/build-an-llm-wiki-from-first-principles/>)  
  作者在 O'Reilly Radar 发表教程，用三个递进练习展示如何用纯 Markdown 文件构建 LLM wiki：原始资料存入不可变的 raw/ 目录，由 LLM 提取实体和概念生成页面，只有至少两个不同来源同时提及的对象才获得独立页面，从而形成低噪声音识图。  
  O'Reilly Radar（热点 RSS） · 2026-12-02 19:33

- [Mistral 发布 Keyrings 无失真水印与 TextOrca 检测器，支持投机解码并给出完整实验结果](<https://mistral.ai/news/keyrings-textorca-watermark/>)  
  Mistral 发布 LLM 文本水印方案 Keyrings 及其检测器 TextOrca：采样用密钥化 Gumbel-max 加多组隐藏 keyring 保持输出多样性，检测器以概率分箱权重和闭式保守 p 值免校准工作。  
  Mistral AI：News（网页） · 2026-12-02 18:46

- [生数科技开源 Motubrain 2.0，20B/8B 权重与 288.02 小时真机数据一并公开](<https://mp.weixin.qq.com/s/xdzlfRp4nUosWQJIcTo_lA>)  
  生数科技正式开源面向物理世界的 Agentic 模型 Motubrain 2.0，含 20B 世界动作模型（预训练、蒸馏、SFT 及评测权重）、8B WAM Nano、推理与机器人执行代码，并首批开放 288.02 小时、36,688 条 Episodes 的真机操作数据。  
  公众号：生数科技（Vidu·视频） · 2026-12-02 18:03

- [沐曦杨建：国产 GPU 最终只能活下来三家公司，竞争早已不止于单卡性能](<https://www.ithome.com/1/035/815.htm>)  
  沐曦股份联合创始人、CTO 杨建在接受《福布斯中国》采访时判断，国产 GPU 最终可能只容纳三家大型厂商，未进前三的企业将很难参与核心市场竞争。他认为随着英伟达将产品迭代周期压缩至 16 至 17 个月，竞争已扩展到推理响应速度、软件适配、集群建设和规模化交付能力。  
  IT之家·人工智能 · 2026-12-02 17:35

- [Prior Labs 发布 TabPFN-4：单次前向传播可处理 1000 万行上下文](<https://www.marktechpost.com/2026/12/02/prior-labs-tabpfn-4-tabular-foundation-model-10-million-rows/>)  
  Prior Labs 发布表格基础模型 TabPFN-4，可在单次前向传播中使用最多 1000 万行作为上下文，是 TabPFN-3.5 上限 1M 行的 10 倍；在 1 块 NVIDIA RTX PRO 6000 上预测 10M 行用时 38 分钟。  
  MarkTechPost（RSS） · 2026-12-02 16:38

- [Ai2 发布 MolmoWeb 2 开源视觉网页智能体系列，用 RL 提升长程浏览能力](<https://allenai.org/blog/molmoweb2>)  
  Ai2 发布 MolmoWeb 2 视觉网页智能体系列，提供 4B 到 27B 三种规模的模型权重、训练数据、训练代码和数据生成管线。  
  Ai2 / Allen Institute for AI（RSS） · 2026-12-02 16:00

- [谷歌 Antigravity 用 Gemini 4 Neon 纯公式在表格中生成 3D 光影](<https://www.ithome.com/1/035/663.htm>)  
  谷歌在 Antigravity 平台通过 /swarm 多智能体协作调用 Gemini 4 Neon，将一张霓虹灯标志照片转换为含 10 万个单元格的谷歌表格图像。演示未使用嵌入图片或 Apps Script，完全依靠原生电子表格公式实现边缘检测、三维深度着色及六种照明模式。Gemini 4 Neon 于 11 月 18 日推出，定位兼顾前沿智能与快速完成任务的中高端模型。  
  IT之家·人工智能 · 2026-12-02 15:19

- [OpenAI 将 Dots 扩展至 ChatGPT Plus，底层由 GPT-6.2 Sol 驱动](<https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus>)  
  OpenAI 宣布将 Dots 扩展到 ChatGPT Plus，该功能由 GPT-6.2 Sol 驱动。OpenAI 将该模型在生物和化学领域的能力定为 High 级别，相关评估与防护措施的完整说明见 GPT-6.2 Sol 系统卡中 Biological and Chemical Capabilities 部分。  
  OpenAI：部署安全与系统卡（网页） · 2026-12-02 15:00

- [Google DeepMind 发布开源模型 CellGemma，预测细胞对药物与 CRISPR 扰动的响应](<https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/>)  
  Google DeepMind 与 Google Research 发布开源生物基础模型 CellGemma，基于 Gemma 4 E4B 构建，以 Apache 2.0 许可开源，可预测细胞对药物、细胞因子和 CRISPR 编辑的响应。  
  MarkTechPost（RSS） · 2026-12-02 14:54

- [GLM-5.4 正式上线火山方舟，满血版 API 开放调用](<https://mp.weixin.qq.com/s/IJNa2c_u0ZzvUGmTQv8MFA>)  
  智谱 GLM-5.4 正式上线火山方舟 API，这是智谱首款采用 Loop Transformer 架构的旗舰模型，新增视觉理解能力并全面提升泛 Coding 性能，可覆盖视频制作、游戏开发、3D 建模和机械设计。火山方舟称其效果与推理性能与原厂高度一致，开发者无需自建部署架构即可零门槛调用满血版。豆包工作与方舟 Agent Plan 同步首发接入，个人版订阅用户享限时 8 折优惠。  
  公众号：火山引擎 · 2026-12-02 14:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
