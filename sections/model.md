# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页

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

## 相关资讯 · 113 条

- [希诺智能与腾讯云合作发布病理AI推理大模型](<https://www.163.com/dy/article/LDGGCV2J053469RG.html>)  
  网易科技频道 · 网易号 · 2026-12-06 22:27

- [搜狐张朝阳：AI 大模型投资回报仍待验证，真人账号仍是核心](<https://www.ithome.com/1/037/763.htm>)  
  IT之家 12 月 6 日消息，2026 搜狐视频关注流国风盛典于 12 月 6 日在北京举办。 据新浪科技报道，搜狐创始人、董事局主席兼首席执行官张朝阳谈及 AI 大模型时表示，从算法战胜国际象棋、围棋，到 2022 年后大模型能力…  
  IT之家 · 2026-12-06 19:58

- [MiniMax的加减法，CEO闫俊杰首谈M4背后技术经验及工程优化](<https://www.tmtpost.com/8230850.html>)  
  在国产大模型算力受限的当下，MiniMax与DeepSeek、Kimi等模型厂商正在采取不同的技术路线。  
  钛媒体 · 2026-12-06 19:55

- [闫俊杰：MiniMax 发明了稀疏注意力机制 MSA](<https://www.ithome.com/1/037/750.htm>)  
  IT之家 12 月 6 日消息，据《科创板日报》报道，MiniMax 伙伴日今天在沪举行，MiniMax 创始人闫俊杰表示，新发布的 M4 大模型应该是现在国内最好的模型。但公司内部的评分只做到了 50 分，还有提升空间。 闫俊杰认为…  
  IT之家 · 2026-12-06 18:16

- [摩尔线程交付 2 万卡全功能 GPU 刷新单体纪录，集群点亮用于大模型训练](<https://www.ithome.com/1/037/721.htm>)  
  IT之家 12 月 6 日消息，摩尔线程今日公告称，公司全功能 GPU 产品 MTT S5000 累计 20,000 卡 订单对应产品已全部完成交付，应用于终端客户主导建设的大型智算集群。 公告称，本次交付产品应用于终端客户主导建设的…  
  IT之家 · 2026-12-06 17:48

- [China’s Moore Threads Delivers 20,000 GPUs for AI Cluster](<https://www.bloomberg.com/news/articles/2026-12-06/china-s-moore-threads-delivers-20-000-gpus-for-ai-cluster>)  
  Bloomberg · 2026-12-06 17:41

- [马斯克：Colossus 2 数据中心 IT 电力容量将在约 30 天内翻倍](<https://www.ithome.com/1/037/720.htm>)  
  IT之家 12 月 6 日消息，马斯克在 X 上发文称，SpaceX 的 Colossus 2 数据中心 IT 电力容量将在约 30 天内增至目前的两倍。 根据其转发的消息， Colossus 2 目前是全球最大的 AI 数据中心，I…  
  IT之家 · 2026-12-06 17:39

- [GPU与TPU，做对了什么？](<https://36kr.com/p/4100125818684421?f=rss>)  
  AI芯片的竞争，从来不只是制程、算力和参数的比拼，更是对未来技术方向、真实应用需求与研发投入节奏的判断。本文以“技术演进—产业化进程”两条轴线为框架，首先拆解英伟达GPU与谷歌TPU的成功路径：前者依靠与前沿实验室协同、通用复用和适时投入，  
  36氪 · 2026-12-06 10:35

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [OpenAI被困在增长里](<https://36kr.com/p/4098980176074629?f=rss>)  
  短短三天，OpenAI接连传出三个坏消息。 据多家外媒报道，OpenAI今年预计将消耗450亿美元的现金，超出年初预期80%；最新一轮融资的目标金额从300亿美元下调至200亿美元，融资仍然受阻；截至11月底，OpenAI的年化营收仍然停留  
  36氪 · 2026-12-05 15:19

- [Agent总失忆？18岁开发者开源记忆系统](<https://36kr.com/p/4096462577124610?f=rss>)  
  大模型让 Agent 学会了干活，但绝大多数 Agent 仍是「金鱼」：会话一关，记忆清零。用户上周交代过的偏好、上个月确认过的合同编号、三个月前就已经作废的旧方案，Agent 要么一问三不知，要么张口就编。针对这个痛点，18 岁独立开发者  
  36氪 · 2026-12-05 14:52

- [Anthropic罕见公开预训练Loss曲线：警告外界严重高估最强模型训练算力！](<https://36kr.com/p/4098562168521729?f=rss>)  
  AI圈最核心的商业机密，如今正在摊开。 几周前，OpenAI 首席科学家 Jakub Pachocki 公开了OpenAI预训练损失曲线。他提议：只要用「预训练 Loss」这把尺子，就能量出 AI 的危险边界。 但就在刚刚，Anthropi  
  36氪 · 2026-12-05 11:58

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>)  
  Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier mode  
  TechCrunch · 2026-12-05 08:14

- [Comfy Agent 正式登陆 ComfyUI Desktop 本地版](<https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop>)  
  Comfy 官方宣布 Comfy Agent 现已在本地 ComfyUI Desktop 上线，与 Comfy Cloud 使用同一智能体，可基于本地 GPU、模型和自定义节点构建并运行工作流。  
  Comfy Blog · 2026-12-05 00:35

- [Amazon Chases Google’s TPU Momentum With a Fast Inference Chip](<https://www.theinformation.com/articles/amazon-chases-googles-tpu-momentum-fast-inference-chip>)  
  The Information · 2026-12-05 00:00

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [Wield获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14709229>)  
  Wield 是一家AI 原生商业化基础设施服务商，公司判断，随着 AI 产品按调用量、算力消耗与任务结果计费成为主流，传统固定订阅与老旧计费平台已无法支撑复杂商业模式，企业被迫投入大量工程师自建变现系统。Wield 从底层重构面向 A…  
  IT桔子 · 2026-12-04 11:22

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

- [LangChain 用生产 traces 微调 GLM 5.3 Flash 部署到 Chat LangChain](<https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces>)  
  LangChain 将基于 Chat LangChain 生产 traces 微调的 GLM 5.3 Flash 部署为主模型，在 128 道真实用户题的 held-out 基准上得 0.735，高于基座模型的 0.679，接近 GPT-6.1 Sol 的 0.748，且比 GPT-6.1 Sol 便宜 83%。  
  LangChain：Blog（RSS） · 2026-12-03 02:14

- [谷歌发布 Gemini 4 Live / Gemini 4 Live Translate：初始延迟降至 0.39 秒，新增 2000+ 预设语音](<https://www.ithome.com/1/036/051.htm>)  
  谷歌发布 Gemini 4 Live 与 Gemini 4 Live Translate 两款模型，大幅压低实时交互延迟。  
  IT之家·人工智能 · 2026-12-03 01:36

- [Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate 实时音频模型](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/>)  
  Google 发布 Gemini 4 Live 和 Gemini 4 Live Translate 两款实时音频模型。  
  Google Blog：AI（RSS） · 2026-12-03 01:00

- [Kepler 如何在 Modal 上搭建模型工厂读取企业文档中的每个数字](<https://modal.com/blog/kepler-case-study>)  
  Modal 工程博客介绍了 Kepler 在 Modal 上构建模型工厂的实践：前沿大模型负责理解问题和撰写答案，自研模型负责 OCR、行项抽取、实体解析、分类与搜索，每个数字都带可回溯到原文页面的引用。  
  Modal 官方工程博客（RSS） · 2026-12-03 00:00

- [AI2 发布开源视觉网页智能体 MolmoWeb 2，27B 版用 RL 提升 browsing 任务成功率](<https://huggingface.co/blog/allenai/molmoweb2>)  
  AI2 发布视觉网页智能体 MolmoWeb 2，开源三个尺寸的模型权重、训练数据、训练代码与数据生成 pipeline，基于 Qwen3.5 经两阶段 SFT 和异步 RL 训练。  
  Hugging Face 社区博客 · 2026-12-02 23:59

- [George Hotz 称 AI 现在比他更聪明且领先不会很快消失](<https://the-decoder.com/us-security-hacker-george-hotz-says-ai-is-now-smarter-than-he-is-and-wont-lose-that-lead-anytime-soon/>)  
  著名黑客 George Hotz 发文称 AI 现在比他更聪明，且这一领先不会很快消失。他表示 GPT-6.2 Astra 写短代码块更优，Gemini 4 Neon 写 GPU kernel 更好，Claude Fable 5.2 协调多个 Opus 实例在时间压力下搭出了性能更好的服务器，并承认自己低估了进展。  
  The Decoder：AI News（RSS） · 2026-12-02 23:01

- [OpenAI 向更多 ChatGPT 用户开放 Dots 智能体，移动端将新增专属入口](<https://www.ithome.com/1/036/035.htm>)  
  据 CNET 报道，OpenAI 正在向 ChatGPT Plus 订阅用户、企业版用户及欧洲地区用户开放 Dots 智能体，该产品于今年 9 月 DevDay 首次推出，基于 GPT-6 Astra 模型，可主动独立完成任务。  
  IT之家·人工智能 · 2026-12-02 22:59

- [AWS 首次让 Anthropic Claude 可在本地数据中心部署](<https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/>)  
  AWS 与 Anthropic 在 AWS re:Invent 上宣布，企业客户首次可在自有数据中心运行 Claude，通过 AI Factories 和 Bedrock 提供。  
  TechCrunch：AI（RSS） · 2026-12-02 22:00

- [IBM 发布 Granite Docling V2 开源 2B 与 500M 视觉语言模型，可将页面转为 DocLang 结构化文档](<https://www.marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion/>)  
  IBM Docling 团队发布 Granite Docling V2，包含 2B 和 500M 两个 Apache 2.0 开源视觉语言模型，可将页面图像单次转换为保留元素类型、位置和阅读顺序的 DocLang 标记。  
  MarkTechPost（RSS） · 2026-12-02 21:17

- [AWS 发布 Trainium3SR 双芯片方案，并计划 2028 年底前再部署 200 万块 Nvidia GPU](<https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/>)  
  AWS 在 re:Invent 2026 上发布 Trainium3SR 双芯片组合，用搭配定制 SRAM 芯片加速解码阶段，Ergo 模型的生成速度预期从 400 tokens/s 提升到 2,200 tokens/s，先以 Ergo Turbo 有限预览推出。  
  The Decoder：AI News（RSS） · 2026-12-02 20:41

- [Paul Iusztin 讲解如何从零构建 LLM wiki 项目记忆层](<https://www.oreilly.com/radar/build-an-llm-wiki-from-first-principles/>)  
  作者在 O'Reilly Radar 发表教程，用三个递进练习展示如何用纯 Markdown 文件构建 LLM wiki：原始资料存入不可变的 raw/ 目录，由 LLM 提取实体和概念生成页面，只有至少两个不同来源同时提及的对象才获得独立页面，从而形成低噪声音识图。  
  O'Reilly Radar（热点 RSS） · 2026-12-02 19:33

- [Mistral 发布 Keyrings 无失真水印与 TextOrca 检测器](<https://mistral.ai/news/keyrings-textorca-watermark/>)  
  Mistral 发布 Keyrings 无失真 LLM 文本水印采样器和 TextOrca 检测器：Keyrings 用 Gumbel-max 采样加 L 组隐藏密钥保持输出多样性，TextOrca 用概率分箱权重给出闭式保守 p 值，无需校准。  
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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
