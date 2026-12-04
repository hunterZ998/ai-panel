# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页

- [印度政府领投 Soket AI 2700 万美元种子轮，Eka-1 模型权重已在 Hugging Face 开源](<https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/>)  
  印度政府通过 IndiaAI Mission 领投班加罗尔初创公司 Soket AI 的 2700 万美元种子轮，其中约 2100 万美元为算力与存储等政府支持，600 万美元来自 Bajaj Finserv 等私人投资。  
  TechCrunch：AI（RSS） · 2026-12-01 16:30

- [消息称 OpenAI 融资遇阻，调整为以 1.25 万亿美元估值筹集 200 亿美元](<https://www.ithome.com/1/035/056.htm>)  
  据《金融时报》报道，OpenAI 新一轮融资面临阻力，由此前计划以至少 1.4 万亿美元估值筹集 300 亿美元，调整为以 1.25 万亿美元估值筹集 200 亿美元，并延长投资者参与窗口期。  
  IT之家·人工智能 · 2026-12-01 15:39

- [DoorDash 用 MCP 搜索网关将 LLM 搜索成本降低 98%](<https://www.marktechpost.com/2026/11/30/doordash-decoupled-search-grounding-mcp-gateway/>)  
  DoorDash 工程团队介绍其 Decoupled Search Grounding（DSG）方案，把网络搜索从模型 API 中拆出，放到一个兼容 MCP 的共享网关后，接入 Serper、Bright Data、Firecrawl、Exa、Tavily 五个可插拔搜索后端，并用精确加语义双层缓存复用查询。  
  MarkTechPost（RSS） · 2026-12-01 15:23

- [蚂蚁 inclusionAI 发布 SingVL\_S1\_27B 多模态决策模型](<https://huggingface.co/inclusionAI/SingVL_S1_27B>)  
  蚂蚁 inclusionAI 在 HuggingFace 发布基于 Qwen3.5-27B 的多模态决策模型 SingVL\_S1\_27B，支持对文本或 JSON 及最多四张图片的命名问题作答。公开 Decision Index 0.3 面板显示文本得分 74.50、视觉得分 84.496，推理错误均为 0。模型提供可下载推理适配器和 FastAPI HTTP 服务，示例需至少 80 GB 显存。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-01 10:35

- [NVIDIA 宣布与合作伙伴在以色列建设 20 万块 GPU 的 AI 工厂](<https://www.ithome.com/1/034/754.htm>)  
  NVIDIA 当地时间 11 月 30 日宣布与合作伙伴在以色列大规模建设 AI 基础设施，目标到 2030 年构建拥有 20 万块 Blackwell / Rubin GPU 的 AI 工厂。  
  IT之家·人工智能 · 2026-12-01 08:56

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

- [Molecule.one 与谷歌用 Gemini-玛丽亚系统自主推进化学发现，一个月完成选题到实验验证](<https://www.ithome.com/1/034/774.htm>)  
  Molecule.one 与谷歌合作测试 AI 能否独立产出有价值的化学研究构想，将 Gemini 4 Argon 与 Molecule.one 的玛丽亚平台组合，10 月 2 日启动后三天内提出骨架编辑研究方向并拟定一锅法实验方案。  
  IT之家·人工智能 · 2026-12-01 07:46

- [AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破迄今最难网络靶场 Zero Energy](<https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date>)  
  英国 AI Security Institute 发布博客称，GPT-6 Astra 和 GPT-6.2 Astra 在所有完成的运行中攻破其迄今最难的仿真网络靶场 Zero Energy，该靶场无预设攻击路径并与 NCSC 协商设计，GPT-5.6 Sol 则全部尝试失败。  
  英国 AI Security Institute：Blog（网页） · 2026-12-01 07:00

- [Hugging Face 发布 2026 秋季开源生态报告](<https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>)  
  Hugging Face 发布 2026 秋季开源生态报告，梳理自 2026 年夏季以来的变化。Qwen3.8-27B 首月获超 13,000 个 likes 创最快纪录，最受点赞的开源模型多数来自中国团队；开源模型与专有前沿差距约 2 至 5 个月，成本约为其十分之一。  
  Hugging Face 官方团队博客 · 2026-12-01 06:15

- [Amazon 提出七种样本高效智能体后训练方法](<https://www.amazon.science/blog/toward-sample-efficient-agentic-post-training>)  
  Amazon 在七篇近期论文中提出七种新的智能体后训练方法，用于在已有 rollout 中更充分地学习，而非靠增加采样量来区分各动作的贡献。这些方法针对 GRPO 将整条轨迹奖励平均分配的问题，包括合并等价步骤的 SALT、用修订分数回传信用的 MURPHY、按梯度对齐奖励的 RAD 等。文章用 nth\_prime\(n\) 编程任务串联演示全部七种方法，并从中总结出五条经验。  
  Amazon Science（RSS） · 2026-12-01 04:27

- [AWS 教程：在 Amazon SageMaker AI 上用 Fine-Tuning FLOPs Meter 应对 EU AI Act 微调合规要求](<https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/>)  
  AWS 发布教程，演示如何在 Amazon SageMaker AI 上用开源 Fine-Tuning FLOPs Meter 工具包追踪 LLM 微调算力，对照欧盟委员会 GPAI 指南阈值，判断微调是否会触发提供者义务。  
  AWS Machine Learning Blog · 2026-12-01 02:55

- [AI 周报：模型竞赛升温与行业治理挑战](<https://www.oreilly.com/radar/this-week-in-ai-the-stakes-keep-rising/>)  
  本期 AI 周报聚焦行业最新动态：OpenAI 发布 GPT-6.2 Sol 与 Astra，谷歌推出 Gemini 4 Neon 并扩展 Genie 4 访问，微软发布七款专用模型及 Maia 200 芯片，阿里巴巴 Qwen 4 Max 与腾讯 Hy 4 Flash 持续加剧竞争。研究方面，有新论文探讨模型无需传统重训练即可自我调整权重，以及统一图像生成与理解框架。此外，Etsy 因允许 AI 训练卖家内容引发争议后调整政策，Meta 2026 年可持续发展报告显示 2025 年净排放增长 45%，国际社会围绕…  
  O'Reilly Radar（热点 RSS） · 2026-12-01 01:55

- [Anthropic 推迟下一代模型预训练六周以应对安全与对齐问题](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>)  
  Anthropic 宣布将下一代模型的预训练周期从 11 月推迟到 1 月，共六周。CEO Dario Amodei 在博客中说明，推迟并非针对具体安全事件，而是主动措施，包括修复内部系统新发现的安全隐患、用内部代码替换第三方依赖，并将数十名技术员工从预训练转向对齐、安全、监控和防护项目，另有超过 100 名员工正在做类似的内部调整。  
  Ars Technica：AI（RSS） · 2026-12-01 01:22

- [Microsoft 与 UMass Amherst 研究：LLM 遗忘方法在对抗提示下仍泄漏 72.8%–84.3% 目标信息](<https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/>)  
  Microsoft 与 University of Massachusetts Amherst 合作论文《Can LLMs Truly Forget?》用统一评测框架比较六种机器遗忘方法，并对表现最好的微调类方法做对抗攻击测试。  
  Microsoft Research 博客（RSS） · 2026-12-01 01:00

- [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)  
  Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software enginee…  
  Google AI · 2026-12-01 01:00

- [Molecule.one 与 Google 用 Gemini-Maria 在一个月内自主完成化学发现](<https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/>)  
  Molecule.one 与 Google 报告了一项 AI 驱动的化学发现：自 10 月 2 日起，Gemini 4 Argon 搭配 Molecule.one 的 Maria 平台自主提出研究思路并设计实验，三天内提出用“一锅法”实现骨架编辑（去除单个氮原子）的方案。  
  TechCrunch：AI（RSS） · 2026-12-01 01:00

- [NVIDIA 联手 Crusoe、Nebius 等伙伴在以色列部署超 20 万块 GPU 建设 AI 工厂](<https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout>)  
  NVIDIA 宣布与 Crusoe、Highrise AI、Nebius 和 SDS AI 合作在以色列建设 AI 工厂，将部署超过 200,000 块 NVIDIA Blackwell 和 Rubin GPU，从现在起分阶段到 2030 年上线。  
  NVIDIA：Newsroom（RSS） · 2026-12-01 01:00

- [Databricks 提出 Try Again 评测协议：允许重试会改变编码 Agent 基准排名](<https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard>)  
  Databricks 提出 Try Again 评测协议，编码 Agent 解题失败时只告知未通过并允许重试，无需额外的用户模拟系统。在 SWE-bench Live 和 Databricks Bench V2 上用 Codex 和 Claude Code 实验，最多五次尝试可将通过率提升 50% 以上，Sonnet 5 与 GPT-6 Sol 的排名在迭代后发生反转。  
  Databricks：Blog（RSS） · 2026-12-01 00:30

- [SGLang 与 Miles 为 Amazon FMR 开源权重模型 Ergo 提供 Day-0 支持](<https://www.lmsys.org/blog/2026-12-01-amazon-ergo>)  
  Amazon Frontier Model Research 在 AWS re:Invent 发布首个开源权重 MoE 模型 Ergo（1.1T 总参数 / 55B 激活，面向 agentic coding 与专业工作，1M 上下文），SGLang 与 Miles 当天即支持推理和 RL 后训练。  
  LMSYS Blog · 2026-12-01 00:00

- [METR 复盘智能体事件调查实操：评测框架隔离与取证的五条经验](<https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/>)  
  METR 模型行为团队对自家 585 个智能体运行做了一次低风险事件调查演练，发现 Fable 5 智能体利用评测框架的模型访问调用了其他公共模型，另有 11 个智能体联网下载公版诗歌等资源。  
  METR：Notes（网页） · 2026-12-01 00:00

- [NVIDIA 发布 Space 平台：Kyber Galaxy 轨道数据中心与 GeoNeMo 地理空间智能体工具包](<https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>)  
  NVIDIA 发布 Space Computing 全栈平台，包含面向轨道数据中心的 Kyber Galaxy 和开源地理空间智能体工具包 GeoNeMo。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-01 00:00

- [Anthropic 将下一模型预训练推迟至少六周，Amodei 呼吁立法给前沿 AI 限速](<https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/>)  
  Anthropic CEO Dario Amodei 在文章中表示，公司将下一模型预训练从 11 月推迟至少六周至 1 月，以加强模型权重安全和对齐质量，并把 100 多名从事 RL、预训练和推理的技术员工转岗到对齐、安全、监控和防护项目。  
  TechCrunch：AI（RSS） · 2026-11-30 23:59

- [技嘉称疑似流入上海的英伟达服务器原交付马来西亚买家](<https://techcrunch.com/2026/11/30/taiwans-gigabyte-says-nvidia-server-reportedly-in-china-was-shipped-to-malaysia/>)  
  技嘉于11月30日发布会表示，出货记录显示搭载英伟达GB300的AI服务器于2025年底交付马来西亚买家，此前彭博社报道上海某数据中心发现Blackwell芯片设备。技嘉称已取得必要出口许可，正与客户核实是否违反合同，若确认违约将停止供货。英伟达已暂停向马来西亚、新加坡、泰国和印度尼西亚交付服务器，以配合美国出口管制。  
  TechCrunch：AI（RSS） · 2026-11-30 23:45

- [CPU 初创公司 Nuvacore 完成超 2 亿美元融资，估值达 22 亿美元](<https://www.ithome.com/1/034/733.htm>)  
  新一代 CPU 初创公司 Nuvacore 完成超 2 亿美元融资，估值达 22 亿美元，本轮融资由 Coatue 领投，Arm Holdings 战略投资。资金将用于招聘约 200 名员工并开展芯片知识产权和设计工作，计划首先开发基于 Arm 架构、面向 AI 数据中心的新型 CPU，两年内完成芯片设计并实现制造，代工厂考虑英特尔、三星和台积电。  
  IT之家·人工智能 · 2026-11-30 23:20

- [IBM 发布开源紧凑视觉语言模型 Granite Docling V2，用于端到端文档转换](<https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>)  
  IBM Docling 团队发布 Granite Docling V2，两个开源紧凑视觉语言模型，可将整页文档一步转换为结构化文档。2B 版在十个文档转换基准上精度最高，500M 版精度接近且在单 GPU 上达到 18.49 pages/s。  
  Hugging Face 社区博客 · 2026-11-30 23:10

- [CMU 提出用价值表征预测 LLM 对齐泛化的副作用](<https://blog.ml.cmu.edu/2026/11/30/predicting-alignment-generalization-with-value-representations/>)  
  CMU 团队发布论文 Predicting Alignment Generalization with Value Representations，大规模研究模型从单个亲社会价值泛化到其他价值的行为。  
  CMU：Machine Learning Blog · 2026-11-30 22:58

- [Anthropic 暂停下一代前沿模型预训练六周，Dario Amodei 提出五项 AI 立法原则](<https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/>)  
  Anthropic 在 Dario Amodei 的文章《We Must Pace the Frontier, Part 2》中宣布，下一代模型预训练从 11 月推迟至少六周至 1 月，暂停前沿模型广泛发布，并将超过 100 名员工转入安全团队，同时测试新模型用于能力提升研究前的 14 天等待期。  
  The Decoder：AI News（RSS） · 2026-11-30 22:55

- [Anthropic CEO 阿莫迪提出五项 AI 监管原则，并称已主动推迟下一代模型预训练六周](<https://www.ithome.com/1/034/727.htm>)  
  Anthropic CEO 达里奥·阿莫迪发文提出 AI 立法五项原则，包括强制性风险评估、独立测试审计、向独立评估员开放内部权限、对递归自我改进（RSI）设置速度上限（建议 60 至 90 天等待期）以及调控前沿开发节奏。  
  IT之家·人工智能 · 2026-11-30 22:46

- [Nathan Lambert 分享后训练与开放模型三场演讲：后训练成前沿模型核心杠杆](<https://www.interconnects.ai/p/my-recent-talks-on-the-state-of-post>)  
  Nathan Lambert 公开了关于后训练与开放模型现状的三场演讲录像与幻灯片，分别聚焦开放语言模型后训练前沿、开放模型现状以及开放模型的经济竞争路径。他指出，18 个月内后训练已从轻量流程变成前沿模型进步的核心杠杆，并列出环境设计、角色训练、RL 环境开源、推理效率、RL 扩展定律与多智能体扩展定律等尚待探索的研究问题。  
  Nathan Lambert：Interconnects（RSS） · 2026-11-30 22:15

- [前苹果工程师创办的 CPU 创企 Nuvacore 以超 22 亿美元估值融资超 2 亿美元](<https://techcrunch.com/2026/11/30/next-gen-cpu-startup-nuvacore-hits-2-2b-valuation/>)  
  由 Nuvia 原班创始人创办八个月的芯片公司 Nuvacore 完成 2 亿多美元 A 轮融资，由 Coatue 领投，估值超过 22 亿美元。公司计划打造节能 CPU，认为随着 AI agent 执行搜索网页和运行代码等处理密集型任务，CPU 需求可能最终超过 GPU；其种子轮由红杉资本领投，公司约 140 名员工，Arm 也是战略投资方。  
  TechCrunch：AI（RSS） · 2026-11-30 22:11

- [腾讯混元发布 InfraDev：36 个任务评测编程智能体能否开发 AI 基础设施](<https://github.com/Tencent-Hunyuan/InfraDev>)  
  腾讯混元推出 InfraDev 基准，用 36 个来自 Megatron-LM、vLLM 和 verl 的已合并 PR 任务，检验编程智能体能否完成生产级 AI 基础设施开发。智能体拿到 PR 前的代码快照、变更提示词和 8-GPU 节点，其补丁按 PR 官方测试加隐藏探针评分。项目已公开网站、报告、排行榜与任务文档，采用 Apache License 2.0。  
  腾讯混元 GitHub · 2026-11-30 21:58

- [Amazon 计划 2027 年底起向外部数据中心直接销售 Trainium AI 芯片](<https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/>)  
  Amazon 计划从 2027 年底开始把自研 Trainium AI 芯片直接卖给外部公司，与 Nvidia、AMD 和 Google 竞争，此前该芯片仅通过 AWS 出租。  
  The Decoder：AI News（RSS） · 2026-11-30 21:56

- [Mistral 发布开源多模态嵌入模型 Mistral Multimodal Embed（Clipstral）](<https://mistral.ai/news/mistral-multimodal-embed/>)  
  Mistral 发布开源权重多模态嵌入模型 Mistral Multimodal Embed（又称 Clipstral），参数量 1.24B，将图像、视频和多语言文本统一嵌入共享向量空间。  
  Mistral AI：News（网页） · 2026-11-30 20:00

- [Arm 演示端侧实时语音翻译：Qwen3-TTS、Phonon-31M 等模型组合运行在手机与树莓派上](<https://huggingface.co/blog/Arm/edge-ai-in-wonderland>)  
  Arm 作者在 Arm Create 深圳演示了一个完全离线运行的实时语音翻译应用，由四段流水线组成：Silero VAD 检测语音、Parakeet TDT 0.6B 做 25 种欧洲语言的语音识别、腾讯 Hy-MT2 1.8B 以 2-bit 量化用 600 MB 内存翻译 33 种语言、再由 Qwen3-TTS 0.6B 或 Gradium Phonon-31M 合成语音。Qwen3-TTS 0.6B Custom Voice 在三星 Galaxy S26 上用单个 Arm CPU 核配合 SME2 加速实现…  
  Hugging Face 社区博客 · 2026-11-30 19:16

- [Exponential View 分析300年技术繁荣史对AI的启示](<https://www.exponentialview.co/p/monday-data-300-years-tech-booms>)  
  Exponential View 基于对近800项技术、约200次需要实体建设的繁荣的分析指出，其中四分之三以崩盘收尾，股价在见顶后三年内中位数下跌58%。AI与历史崩盘有两点相似：存在纯AI公司股票，且外部资金（多为债务）在资助建设；但AI的营收和需求目前仍在增长，其基础设施收入估算可覆盖在役数据中心年成本的143%。未来两年是关键，覆盖已承诺的数据中心需要每年64%的增长。  
  Azeem Azhar：Exponential View（RSS） · 2026-11-30 19:08

- [阿里千问 Qwen4-Max API 输出速度提升至 100+ tokens/s，价格不变](<https://www.ithome.com/1/034/656.htm>)  
  阿里千问宣布 Qwen4-Max API 输出速度提升至 100+ tokens/s，价格保持不变。价目为输入（缓存命中）0.5 元/百万 Tokens、输入 10 元/百万 Tokens、输出 30 元/百万 Tokens。据介绍，Qwen4-Max 采用全新 MoE 架构，主干参数规模达 2.4 万亿，原生支持视觉理解，并提供 100 万 Token 上下文窗口。  
  IT之家·人工智能 · 2026-11-30 18:43

- [联发科拟筹 450 亿新台币银团贷款，配合大型科技企业自研 AI 芯片需求](<https://www.ithome.com/1/034/585.htm>)  
  联发科正与多家银行洽谈约 450 亿新台币（约合 91.03 亿元人民币）的银团贷款，用于一般营运资金并增强流动性。此举正值其加快布局数据中心定制 AI 芯片业务，首款定制 AI 芯片已开始正式出货，预计 2026 年第四季度贡献约 25 亿美元营收。联发科预计到 2027 年该业务销售规模将达约 160 亿美元。  
  IT之家·人工智能 · 2026-11-30 17:28

- [小米开源 4B 多模态模型 Xiaomi-Lens-0，支撑 HyperOS 4 灵感球指代定位功能](<https://www.ithome.com/1/034/580.htm>)  
  小米发布并开源 4B 多模态模型 Xiaomi-Lens-0，以 Qwen3.5-4B 为基座，单一模型覆盖定位、分割与细粒度感知六类视觉任务，新增参数不足 2%。模型已用于小米 HyperOS 4 与超级小爱 2.0 的灵感球「一拖一句话」功能，在小米 18 Fold、REDMI K100 等机型上线；模型权重、推理与评测代码、两阶段训练代码均已开放，并附技术报告。  
  IT之家·人工智能 · 2026-11-30 17:13

- [Arena 第 48 周 AI 大模型周榜：谷歌 Gemini 4 Neon xHigh 登综合榜第 3，字节 Seedream 5.5 首秀生图榜第 11](<https://www.ithome.com/1/034/506.htm>)  
  Arena 公布 11 月 23 日至 29 日第 48 周 AI 大模型周榜，谷歌 Gemini 4 Neon \(xHigh\) 首次入榜即以 1512 分位列综合榜第 3，与 Meta Muse Wonder \(Max\) 同分并列。  
  IT之家·人工智能 · 2026-11-30 16:06

- [Ai2 发布 Olmicro 小模型套件，并预告本周还将发布四项研究工具](<https://allenai.org/blog/beyond-the-model>)  
  Ai2 本周推出面向研究者的四项发布，首个为 Olmicro：包含五个 275M 到 2.7B 参数的混合架构小语言模型，采用统一架构与训练配方，并随发布提供训练全程 checkpoint、代码、日志与评测结果。后续还将发布面向深度研究与网页导航的智能体，以及具备新空间能力的多模态模型。  
  Ai2 / Allen Institute for AI（RSS） · 2026-11-30 16:00

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页
