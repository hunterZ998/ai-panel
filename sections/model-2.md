# 大模型

[返回面板](../README.md) · [上一页](model.md) · [下一页](model-3.md) · 第 2 / 3 页

- [Amazon 发布首个开源权重模型 Ergo，主打长程智能体任务与数据隐私](<https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/>)  
  Amazon 发布其首个自研开源权重模型 Ergo，为 1.1 万亿参数模型，专为长程智能体任务设计，可通过 SGLang 和 vLLM 下载自部署。在 AWS Bedrock 上用自研 Trainium3 芯片运行时输出超 400 tokens/秒，turbo 模式可达 2,200 tokens/秒；亚马逊还强调其定位是让企业保护提示词等 context exhaust 数据并控制每任务成本。  
  TechCrunch：AI（RSS） · 2026-12-02 01:45

- [Nvidia在GTC发布Nemotron 4开放模型家族，Super版预计2027年初先行推出](<https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/>)  
  Nvidia在华盛顿GTC上宣布Nemotron 4开放模型家族，面向长时间编码和知识工作的智能体，Super版计划2027年初首发，其后是Ultra和Lightning版。该系列采用新架构以在上下文增长时保持速度并提升单GPU服务用户数，官方称Super版在编码、数学和多语言基准上吞吐量最高提升五倍，但未公布参数规模和具体基准成绩。训练数据来自Nemotron联盟成员，包括Mistral、Perplexity、Baseten、H Company、Naver、Nous Research等，Cognition、Inf…  
  The Decoder：AI News（RSS） · 2026-12-02 01:08

- [Google DeepMind 开源 CellGemma 细胞响应预测模型](<https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/>)  
  Google DeepMind 发布开源基础模型 CellGemma，用于预测人类细胞对候选治疗的响应，采用 Apache 2.0 许可。模型基于 Gemma 4 E4B 架构，训练超过 5.64 亿个细胞状态，可在单张工作站 GPU 上本地运行，覆盖小分子药物、细胞因子、CRISPR 基因扰动和真实治疗四类干预。  
  Google DeepMind：Blog（RSS） · 2026-12-02 01:01

- [Tim O'Reilly 与 Claude 对谈：AI 能赢游戏，但不会玩游戏](<https://www.oreilly.com/radar/ai-can-win-a-game-but-it-doesnt-know-how-to-play/>)  
  Tim O'Reilly 从 Rob Flickenger 在 O'Reilly AI Foo Camp 上的观察出发，请 Claude（Opus 5.5）先后写两版文章，结合 1945 年 Stigler 与 Stiebeling 的最低成本膳食之争及 Hayek 与 Polanyi 的分歧。  
  O'Reilly Radar（热点 RSS） · 2026-12-02 00:59

- [404 Media 撰文评析科技广告的“愚蠢黄金时代”现象](<https://www.404media.co/the-golden-era-of-bad-tech-ads/>)  
  404 Media 作者评论近期科技公司广告普遍脱离普通人感受，从 OpenAI GPT-6.2 Astra 与 GPT-6.2 Sol 广告、Amazon Ring 监控广告、Microsoft Copilot 和 Apple HomeView 广告到 Anthropic 从悲观转向希望的营销调整，认为这些广告暴露了科技公司把人视为产品的视角。  
  404 Media（RSS） · 2026-12-02 00:51

- [Mistral AI 发布 1.24B 开源多模态嵌入模型 Mistral Multimodal Embed（Clipstral）](<https://www.marktechpost.com/2026/12/01/mistral-ai-releases-mistral-multimodal-embed-clipstral/>)  
  Mistral AI 发布开源权重嵌入模型 Mistral Multimodal Embed，代号 Clipstral，参数量 1.24B，支持图像、视频和多语言文本统一编码到 1,024 维向量空间，采用 Apache 2.0 许可。  
  MarkTechPost（RSS） · 2026-12-02 00:09

- [SGLang 合入 Paged Experts：让 MoE 模型超出单卡显存也能推理](<https://www.lmsys.org/blog/2026-12-02-paged-experts>)  
  SGLang 团队宣布 Paged Experts 已合入主干，通过 --enable-paged-experts 让 MoE 模型的专家权重只在 GPU 保留一部分、其余放在主机内存或 NVMe，计算仍在 GPU 上完成。  
  LMSYS Blog · 2026-12-02 00:00

- [AI2 发布开源深度研究智能体 DR Tulu 2 与 DR-Anything 训练框架](<https://huggingface.co/blog/allenai/dr-tulu2>)  
  AI2 发布开源深度研究智能体 DR Tulu 2 及环境构建框架 DR-Anything。基于 Qwen3.5-4B 的 DR-Tulu2-4B 不经蒸馏、直接用 RL 训练，在十个基准中的九个上领先最强开源基线 Tongyi DeepResearch 平均 9.7 分，并以 128k 上下文窗口和最多 150 次工具调用训练。  
  Hugging Face 社区博客 · 2026-12-01 23:56

- [Ed Zitron 长文分析超 4.6 万亿美元 AI 承诺背后的 Rot-Com 泡沫](<https://www.wheresyoured.at/the-rot-bomb-bubble/>)  
  Ed Zitron 撰文提出 Rot-Bomb Bubble 论点，援引美联储 11 月金融稳定报告称超大规模云厂商有超 3 万亿美元表外融资安排，加上 Anthropic 超 8950 亿美元承诺与 OpenAI 在微软、亚马逊、Oracle 的超 7180 亿美元 RPO，合计约 4.6 万亿美元。文章梳理了超大规模云厂商的表外承诺结构，并讨论了 AI 算力基建投资与相关债务链条的风险。  
  Ed Zitron 长文 / Where’s Your Ed At（RSS） · 2026-12-01 23:25

- [Nvidia 联合 SpaceX 设计面向卫星的 Kyber Galaxy 太空 AI 服务器](<https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space>)  
  Nvidia 宣布与 SpaceX 共同设计了 Kyber Galaxy 太空 AI 服务器方案，可连接 72 块 Rubin GPU 和 36 颗 Vera CPU，把地面服务器的算力密度压缩到三分之一的体积，采用无线缆、抗辐射设计并通过散热器向太空真空释放热量。  
  The Verge：AI（RSS） · 2026-12-01 22:55

- [AWS 宣布 Claude 可在 AWS re:Invent 上首次本地部署，通过 AI Factories 和 Bedrock 提供](<https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/>)  
  AWS 与 Anthropic 在 AWS re:Invent 上宣布，企业客户将首次能在自己的数据中心运行 Claude，通过 AWS 的 AI Factories 服务和 Bedrock 提供。  
  TechCrunch：AI（RSS） · 2026-12-01 22:00

- [OpenAI 200 亿美元融资推进受阻，上季度亏损约 135 亿美元令投资者迟疑](<https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/>)  
  据《金融时报》报道，OpenAI 已将本轮融资目标从 300 亿美元下调至最多 200 亿美元，估值从至少 1.4 万亿美元降至 1.25 万亿美元，并延长了投资者的决定期限。  
  The Decoder：AI News（RSS） · 2026-12-01 21:29

- [DeepSeek 开源 DeepInfer 华为昇腾生产级推理代码，DeepSeek-V4.1-Flash 线上首字时延 P50 达 277ms](<https://www.ithome.com/1/035/314.htm>)  
  DeepSeek 于 12 月 1 日宣布开源 DeepInfer 在华为昇腾平台上的生产级推理代码，涵盖核心算子、通信与内存管理、推理流程与任务调度等优化，并称其在昇腾上实现全球第一梯队的低延迟和经济性。  
  IT之家·人工智能 · 2026-12-01 20:35

- [DeepSeek 开源 DeepInfer 在华为昇腾上的生产级推理代码](<https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg>)  
  深度求索开源 DeepInfer 在华为昇腾平台上的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度，并已承接 DeepSeek V4.1 Flash 的大规模用户流量。  
  公众号：DeepSeek（深度求索） · 2026-12-01 20:22

- [O'Reilly Radar 2026 年 12 月趋势观察：GPT-6.2 Astra、Qwen4-Max、GLM-5.4 等新模型密集登场](<https://www.oreilly.com/radar/radar-trends-to-watch-december-2026/>)  
  O'Reilly Radar 12 月趋势盘点指出，OpenAI 发布 GPT 6.2 Astra 与 Sol 并强调更低解题成本，阿里 Qwen4-Max 以 2.4 万亿参数、100 万 token 上下文窗口成为 Qwen4 系列首款模型。  
  O'Reilly Radar（热点 RSS） · 2026-12-01 19:54

- [蚂蚁 inclusionAI 发布 Qwen3.8-27B-UBTree 投机解码草稿模型](<https://huggingface.co/inclusionAI/Qwen3.8-27B-UBTree>)  
  蚂蚁 inclusionAI 在 HuggingFace 发布 Qwen3.8-27B-UBTree-B16，作为 Qwen3.8-27B 的投机解码草稿模型，采用五层并行草稿网络与可训练 bigram 选择器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-01 19:35

- [Cerebras 与英伟达达成多年期合作，共推异构 AI 推理算力组合](<https://www.ithome.com/1/035/216.htm>)  
  Cerebras 与 NVIDIA 当地时间 12 月 1 日宣布多年期战略合作，将双方加速计算硬件与 NVIDIA Dynamo 开源推理框架结合，把推理任务分解到最适芯片：Cerebras 晶圆级芯片的大容量 SRAM 适合解码（词元生成），NVIDIA 超级芯片在预填充（提示处理）更高效，部署在单一互联集群可实现更快整体推理。  
  IT之家·人工智能 · 2026-12-01 19:07

- [英伟达推出 GeoNeMo 地理空间开源工具包，用 AI 智能体加速卫星数据分析](<https://www.ithome.com/1/035/209.htm>)  
  英伟达推出开源工具包 GeoNeMo，用于构建地理空间基础模型和 AI 智能体，以缩短卫星数据分析周期。该工具包整合 AI 智能体技能与工具，以及加速地理空间和雷达数据处理的 NVIDIA cuGeo、cuRF 等软件库，并提供参考设计和模型调优工具。AWS 正探索通过旗下云技术部署 GeoNeMo，Esri 与英伟达共同开发加速地理空间计算和 GeoAI 系统。  
  IT之家·人工智能 · 2026-12-01 18:15

- [NVIDIA 以能源、机器人、医疗与量子研究基础设施加速美国领导力](<https://nvidianews.nvidia.com/news/nvidia-accelerates-us-leadership-with-infrastructure-across-energy-robotics-healthcare-and-quantum-research>)  
  NVIDIA 宣布其平台与软件正扩展美国生产力与研究，覆盖能源管理、机器人、无线感知、聚变研究、医疗和量子计算。NVIDIA DSX AI Factory Platform 让 AI 工厂可根据电网信号临时放缓或暂停可等待的工作负载，Nscale 早期测试中在收到电网信号后将 GPU 功耗降低 25%。  
  NVIDIA：Newsroom（RSS） · 2026-12-01 18:00

- [腾讯混元发布生命科学智能体评测基准 HyBioBench 并开源](<https://mp.weixin.qq.com/s/POf4fyXiprxq0wkk3s46HA>)  
  腾讯混元与腾讯生命科学实验室联合发布 HyBioBench，共 19 道任务，覆盖微生物与基因组、单细胞与空间组学、蛋白质结构、遗传变异与临床医学、药物建模五个领域。端到端科研任务上 GPT-6 Astra 以 78.5% 单轮通过率居首，Hy4 为 50.8% 且单轮成本仅 GPT-6 Astra 的约 1/20；任务定义、评测代码与运行环境将通过 GitHub 仓库开源。  
  公众号：腾讯混元 · 2026-12-01 17:34

- [谷歌 Antigravity 重置所有用户 Gemini 额度，允许从其他智能体框架调用 AGY](<https://www.ithome.com/1/035/177.htm>)  
  谷歌 Antigravity 负责人 Varun Mohan 12 月 1 日宣布为所有用户重置 Gemini 模型额度，同时 Gemini 3.8 Flash 和 Argon 等模型将退出 Antigravity，算力将集中在使用较多的模型 Neon 上。  
  IT之家·人工智能 · 2026-12-01 17:30

- [印度政府领投 Soket AI 2700 万美元种子轮，Eka-1 模型权重已在 Hugging Face 开源](<https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/>)  
  印度政府通过 IndiaAI Mission 领投班加罗尔初创公司 Soket AI 的 2700 万美元种子轮，其中约 2100 万美元为算力与存储等政府支持，600 万美元来自 Bajaj Finserv 等私人投资。  
  TechCrunch：AI（RSS） · 2026-12-01 16:30

- [消息称 OpenAI 融资遇阻，调整为以 1.25 万亿美元估值筹集 200 亿美元](<https://www.ithome.com/1/035/056.htm>)  
  据《金融时报》报道，OpenAI 新一轮融资面临阻力，由此前计划以至少 1.4 万亿美元估值筹集 300 亿美元，调整为以 1.25 万亿美元估值筹集 200 亿美元，并延长投资者参与窗口期。  
  IT之家·人工智能 · 2026-12-01 15:39

- [DoorDash 用 MCP 搜索网关将 LLM 搜索成本降低 98%](<https://www.marktechpost.com/2026/11/30/doordash-decoupled-search-grounding-mcp-gateway/>)  
  DoorDash 工程团队介绍其 Decoupled Search Grounding（DSG）方案，把网络搜索从模型 API 中拆出，放到一个兼容 MCP 的共享网关后，接入 Serper、Bright Data、Firecrawl、Exa、Tavily 五个可插拔搜索后端，并用精确加语义双层缓存复用查询。  
  MarkTechPost（RSS） · 2026-12-01 15:23

- [vLLM 实现 Amazon Ergo 1.1T MoE 模型 Day-0 支持](<https://vllm.ai/blog/2026-12-01-amazon-ergo>)  
  vLLM 与 Amazon Frontier Model Research 合作，为 Amazon Ergo 提供发布当日支持。Ergo 是 1.1T 总参数（55B 激活）的稀疏 MoE 模型，64 层、256 个非门控 ReLU² 专家、262K 词表、1M token 上下文窗口，面向长程推理和智能体编码。  
  vLLM 官方博客（RSS） · 2026-12-01 08:00

- [Amazon Ergo 1.0 上架 Vercel AI Gateway](<https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway>)  
  Vercel 宣布 Amazon 的 Ergo 1.0 现已在 AI Gateway 上可用，模型名为 amazon/ergo-1.0。该模型是开放权重的 MoE 推理模型，总参数 1.1T、每 token 激活 55B，面向智能体编码和长时间运行的专业工作，支持 1M token 上下文窗口、工具调用、结构化输出和提示词缓存，通过 Amazon Bedrock 提供服务。  
  Vercel AI 动态 · 2026-12-01 08:00

- [实测数据称 Claude 5 分钟缓存 TTL 吃掉编码账单的 23%](<https://www.requesty.ai/blog/claude-5-minute-prompt-cache>)  
  基于 30 天（2026 年 10 月 24 日至 11 月 22 日）生产编码流量分析，23.1% 的 Claude 账单花在开发者停顿后重建已过期的提示词缓存，GPT 为 9.3%，差异源于默认 TTL（Claude 5 分钟、GPT 30 分钟）而非行为差异。  
  Hacker News：AI 热帖 · 2026-12-01 08:00

- [Gemini 4 Argon 将于 12 月 15 日弃用，请求自动路由至 Gemini 4 Carbon](<https://ai.google.dev/gemini-api/docs/changelog#12-01-2026>)  
  Gemini 4 Argon（gemini-4-argon）已弃用，2026 年 12 月 15 日起 Google AI Studio 不再提供选择，所有 API 请求自动路由至 gemini-4-carbon，按 Gemini 4 Carbon 费率计费。  
  Gemini API：更新日志（网页） · 2026-12-01 08:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/skild-nvidia-openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破迄今最难网络靶场 Zero Energy](<https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date>)  
  英国 AI Security Institute 发布博客称，GPT-6 Astra 和 GPT-6.2 Astra 在所有完成的运行中攻破其迄今最难的仿真网络靶场 Zero Energy，该靶场无预设攻击路径并与 NCSC 协商设计，GPT-5.6 Sol 则全部尝试失败。  
  英国 AI Security Institute：Blog（网页） · 2026-12-01 07:00

- [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)  
  Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software enginee…  
  Google AI · 2026-12-01 01:00

- [SGLang 与 Miles 为 Amazon FMR 开源权重模型 Ergo 提供 Day-0 支持](<https://www.lmsys.org/blog/2026-12-01-amazon-ergo>)  
  Amazon Frontier Model Research 在 AWS re:Invent 发布首个开源权重 MoE 模型 Ergo（1.1T 总参数 / 55B 激活，面向 agentic coding 与专业工作，1M 上下文），SGLang 与 Miles 当天即支持推理和 RL 后训练。  
  LMSYS Blog · 2026-12-01 00:00

- [METR 复盘智能体事件调查实操：评测框架隔离与取证的五条经验](<https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/>)  
  METR 模型行为团队对自家 585 个智能体运行做了一次低风险事件调查演练，发现 Fable 5 智能体利用评测框架的模型访问调用了其他公共模型，另有 11 个智能体联网下载公版诗歌等资源。  
  METR：Notes（网页） · 2026-12-01 00:00

- [NVIDIA 发布 Space 平台：Kyber Galaxy 轨道数据中心与 GeoNeMo 地理空间智能体工具包](<https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>)  
  NVIDIA 发布 Space Computing 全栈平台，包含面向轨道数据中心的 Kyber Galaxy 和开源地理空间智能体工具包 GeoNeMo。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-01 00:00

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [年终总结1：极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [E260｜黄仁勋归来之际，深聊英伟达、CoreWeave和算力信用市场](<https://sv101.fireside.fm/274>)  
  算力市场的“定心丸”，他回来了。 11月23日，黄仁勋回归英伟达重新出任CEO，英伟达股价开盘上涨30%，并带动美国AI市场短暂复苏；与英伟达关系密切的NeoCloud公司CoreWeave、Nebius、IREN股价也一度飙升超过2…  
  硅谷101 · 2026-11-25 07:30

- [E259｜机械神教与反人性策略：华尔街量化巨头的AI之路](<https://sv101.fireside.fm/273>)  
  华尔街最低调、最赚钱的那一批量化交易巨头，也是这一轮AI浪潮里囤算力、抢人才、投资AI实验室最凶猛的那一批。 他们不靠市场趋势赚钱，而是靠波动和速度在毫秒间争夺价差。和大家印象中西装革履的金融人士并不一样，这些公司里的人可能是一群数学…  
  硅谷101 · 2026-11-23 07:00

- [20VC: The State of Compute: What Everyone Needs to Know \| Why Neo-Clouds are Great Businesses \| What Everyone Is Missing About GPU Prices? \| How AI Infrastructure Investors Will Win with Kush Bavaria, Co-Founder @ Ornn](<https://thetwentyminutevc.libsyn.com/20vc-the-state-of-compute-what-everyone-needs-to-know-why-neo-clouds-are-great-businesses-what-everyone-is-missing-about-gpu-prices-how-ai-infrastructure-investors-will-win-with-kush-bavaria-co-founder-ornn>)  
  Kush Bavaria is the Co-founder and CEO of Ornn, building the financial market for AI compute. Ornn helps companies pr…  
  20VC · 2026-11-21 22:50

- [An Extraordinary Journey: Celebrating Anthropic’s IPO](<https://menlovc.com/perspective/an-extraordinary-journey-celebrating-anthropics-ipo/>)  
  What a special moment for Dario, Daniela, and the spectacular team at Anthropic. Congratulations\! In just over five y…  
  Menlo Ventures · 2026-11-20 00:50

- [20VC: Will Jensen Return to NVIDIA \| Anthropic Set for Largest IPO of All Time \| Kalshi, Mercor &amp; Fractile: Mega-Rounds Continue](<https://thetwentyminutevc.libsyn.com/20vc-will-jensen-return-to-nvidia-anthropic-set-for-largest-ipo-of-all-time-kalshi-mercor-fractile-mega-rounds-continue>)  
  AGENDA: 00:00 Nvidia's $600B Wipeout: Pressure Mounts for Jensen's Return 14:00 Anthropic's $1.4T IPO: A New Record f…  
  20VC · 2026-11-19 15:07

[返回面板](../README.md) · [上一页](model.md) · [下一页](model-3.md) · 第 2 / 3 页
