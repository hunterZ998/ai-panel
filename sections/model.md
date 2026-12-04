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

## 相关资讯 · 212 条

- [OpenAI Tells Staff to Target Revenue as ‘North Star’ Before IPO](<https://www.bloomberg.com/news/articles/2026-12-04/openai-tells-staff-to-target-revenue-as-north-star-before-ipo>)  
  Bloomberg · 2026-12-05 03:08

- [Anthropic和OpenAI最高或面临营收3%的罚款：欧盟拟正式调查AI智能体越界事](<https://www.163.com/dy/article/LDBRCOTQ05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-05 03:03

- [Comfy Agent 正式登陆 ComfyUI Desktop 本地版](<https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop>)  
  Comfy 官方宣布 Comfy Agent 现已在本地 ComfyUI Desktop 上线，与 Comfy Cloud 使用同一智能体，可基于本地 GPU、模型和自定义节点构建并运行工作流。  
  Comfy Blog · 2026-12-05 00:35

- [高通首款独立AI芯片明年登场：将桌面级AI算力装进手机里](<https://www.163.com/dy/article/LDBHTOHU0511CPVM.html>)  
  网易科技频道 · 网易号 · 2026-12-05 00:17

- [Amazon Chases Google’s TPU Momentum With a Fast Inference Chip](<https://www.theinformation.com/articles/amazon-chases-googles-tpu-momentum-fast-inference-chip>)  
  The Information · 2026-12-05 00:00

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [端侧多模态，让智能离人更近的学科](<https://36kr.com/p/4097643354080263?f=rss>)  
  大模型的下一场竞争，会发生在手机里。 过去两年，人们对人工智能的所有体验几乎都由云端供给：你在屏幕上敲下一句话，指令穿过网络抵达千里之外的数据中心，图形处理器算完后再把结果传回。每一次对话都在实时消耗算力，用户越多，云端账单拉得越长，这也是  
  36氪 · 2026-12-04 21:40

- [大模型越强，机器人的“大脑”越不值钱](<https://36kr.com/p/4097835301426822?f=rss>)  
  近日，大模型企业密集招聘具身智能方向人才。 DeepSeek官网正式放出具身智能方向的招聘岗位，挂出的岗位包括多模态理解研究员和Agent数据策略工程师，工作方向覆盖数据、算法、具身智能、机器人仿真和真机验证。 根据《财经》报道��Mini  
  36氪 · 2026-12-04 21:14

- [中国AI产业，正在重新分钱](<https://36kr.com/p/4097703509219201?f=rss>)  
  12月2日，外媒援引四名知情人士报道称，腾讯、阿里和字节跳动正在重新评估2027年的算力采购计划，考虑将原本用于英伟达芯片及海外算力服务的部分预算转向国内。 腾讯原计划明年至少投入300亿元采购英伟达芯片，目前正考虑将英伟达相关采购及租赁预  
  36氪 · 2026-12-04 21:01

- [AI算力开始向光转移](<https://36kr.com/p/4097811235161344?f=rss>)  
  英伟达在光互连领域的动作，变得越来越密集。 早在今年3月，黄仁勋便主导英伟达向半导体巨头Marvell和光学技术核心企业Lumentum分别砸下了20亿美元的重注。而就在近段时间，这两家被黄仁勋同时选中的核心伙伴进一步走向合体，Marvel  
  36氪 · 2026-12-04 20:38

- [谷歌搜索引擎接入 Gemini 4 Neon，AI Mode 可手动切换模型](<https://www.ithome.com/1/037/259.htm>)  
  IT之家 12 月 4 日消息，谷歌今日宣布，Gemini 4 Neon 模型开始向全球 Google AI Pro 和 Ultra 订阅用户开放，并正式接入谷歌搜索引擎中的 AI Mode（AI 模式）。 IT之家注：符合条件的用户…  
  IT之家 · 2026-12-04 19:22

- [整机叙事退潮，具身智能进入确定性比拼时代](<https://36kr.com/p/4097761119437833?f=rss>)  
  AI迭代，出了名的快，具身智能的演变也跟上了AI大模型的迭代速度，仅2026年上下半年的变化，就仿佛穿越了一个周期。 一个最直观的感受是，疯狂的投资人，开始收手了。 2026年上半年，国内具身智能领域发生322起融资事件，融资总额高达935  
  36氪 · 2026-12-04 19:14

- [阿里巴巴开放“百慕大”科研大模型系统，为全球科学家提供服务](<https://www.ithome.com/1/037/190.htm>)  
  IT之家 12 月 4 日消息，阿里巴巴今日宣布，开放“百慕大”科研大模型系统， 为全球科学家提供服务 ，推动跨学科知识融合，加速科学发现与创新进程。 官方表示，基于千问大模型，百慕大科研大模型系统 将科研人员置于研究的主导地位 ，其…  
  IT之家 · 2026-12-04 18:07

- [OpenAI的IPO前夜，“剧本变了”](<https://36kr.com/p/4097722330088710?f=rss>)  
  美国当地时间12月3日消息，在推进新一轮私募融资、冲刺2027年上半年首次公开募股（IPO）的关键阶段，OpenAI遭遇了意外的年末增长失速。 据外媒报道，截至11月底，OpenAI的年化营收停留在500亿美元左右，与两个月前的第三季度末基  
  36氪 · 2026-12-04 17:40

- [奥特曼马斯克握手言和，Grok Build重获全系GPT-6](<https://36kr.com/p/4097398517941506?f=rss>)  
  硅谷老冤家奥特曼和马斯克突然握手言和了？？ 就在刚刚，OpenAI官宣撤回对AI编程神器Grok Build（原名Cursor）的断供决定，与SpaceX签下一纸全新合作协议。 不仅原有的模型直连服务全部恢复，OpenAI甚至把前几天刚发布  
  36氪 · 2026-12-04 15:14

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [从“造脑”到“造身”：大模型公司走向具身智能](<https://36kr.com/p/4097282559645312?f=rss>)  
  12月初，两条招聘信息在AI行业里引起关注。DeepSeek在官网“多模态理解研究员”序列下正式挂出了具身智能方向，团队使命一栏写着一句话：“AGI绝不会止步于文本，迈向AGI的关键一环，在于让模型拥有理解物理世界、改变物理世界的能力”。两  
  36氪 · 2026-12-04 11:53

- [领跑大模型记忆赛道：MemoraX AI 郝建业谈落地瓶颈，斩获 36氪 WISE2026 双料大奖](<https://36kr.com/p/4097382241912070?f=rss>)  
  近日，在 36氪举办的 WISE2026 商业之王大会 上， MemoraX AI 创始人兼 CEO 郝建业 受邀出席主会圆桌《大模型之后的 AI 走向，下一个爆发点在哪里》，分享了关于大模型与智能体（Agent）落地的前沿思考。同期，Me  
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

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
