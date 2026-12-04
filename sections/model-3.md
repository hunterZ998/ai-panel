# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页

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

- [Amazon 计划 2027 年底起向外部数据中心直接销售 Trainium AI 芯片](<https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/>)  
  Amazon 计划从 2027 年底开始把自研 Trainium AI 芯片直接卖给外部公司，与 Nvidia、AMD 和 Google 竞争，此前该芯片仅通过 AWS 出租。  
  The Decoder：AI News（RSS） · 2026-11-30 21:56

- [Mistral 发布开源多模态嵌入模型 Mistral Multimodal Embed（Clipstral）](<https://mistral.ai/news/mistral-multimodal-embed/>)  
  Mistral 发布开源权重多模态嵌入模型 Mistral Multimodal Embed（又称 Clipstral），参数量 1.24B，将图像、视频和多语言文本统一嵌入共享向量空间。  
  Mistral AI：News（网页） · 2026-11-30 20:00

- [Ai2 发布 Olmicro 小模型套件，并预告本周还将发布四项研究工具](<https://allenai.org/blog/beyond-the-model>)  
  Ai2 本周推出面向研究者的四项发布，首个为 Olmicro：包含五个 275M 到 2.7B 参数的混合架构小语言模型，采用统一架构与训练配方，并随发布提供训练全程 checkpoint、代码、日志与评测结果。后续还将发布面向深度研究与网页导航的智能体，以及具备新空间能力的多模态模型。  
  Ai2 / Allen Institute for AI（RSS） · 2026-11-30 16:00

- [Ai2 发布全开源混合架构小模型套件 Olmicro，含 275M 至 2.7B 五个尺寸](<https://allenai.org/blog/olmicro>)  
  Ai2 发布 Olmicro，一套五个全开源基座语言模型，参数量从 275M 到 2.7B，采用 80% Gated DeltaNet 循环层加 20% 全注意力层的混合架构，支持 64K 上下文，65,536 token 时上下文内存约 1.55 GiB，远低于同等全注意力模型。  
  Ai2 / Allen Institute for AI（RSS） · 2026-11-30 16:00

- [Factory 进军日本市场：KDDI 采用 Droid，与 Sakana AI 技术提携](<https://factory.com/news/factory-japan-ja>)  
  自律型软件工程公司 Factory 宣布进入日本市场，KDDI 部分团队已采用其 Droid 智能体分析遗留系统并重设计架构。Factory 与 Sakana AI 技术提携，将日语特化 LLM「Sakana Namazu」集成为 Droid 可选模型，经日本工程团队评估后更广泛提供。Factory Router 可按任务自动选模型，token 成本降低 60% 以上。  
  Factory 研究 / 产品（RSS） · 2026-11-30 08:00

- [vLLM v0.34.0 发布 GPU 原生 suffix decoding，无需草稿模型](<https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2>)  
  vLLM v0.34.0 在 Model Runner V2 中全新实现 suffix decoding，完全运行在 GPU 上、无需草稿模型且不再依赖 Arctic Inference。  
  vLLM 官方博客（RSS） · 2026-11-30 08:00

- [Google Research 发布 GenFocal 概率机器学习框架，将粗分辨率气候模拟降尺度为局部天气轨迹](<https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/>)  
  Google Research 在 Nature Machine Intelligence 发表论文，介绍 GenFocal，一个端到端概率机器学习框架，可将约 150 公里分辨率的全球气候模拟直接映射为 2 小时步长、约 25 公里分辨率的区域天气轨迹，无需日期配对训练数据或昂贵的区域物理模拟。  
  Google Research：Blog（网页） · 2026-11-30 08:00

- [Dario Amodei 提出五项前沿 AI 立法原则并披露 Anthropic 自愿安全行动](<https://www.darioamodei.com/post/we-must-pace-the-frontier-part-2>)  
  Dario Amodei 发布《We Must Pace the Frontier, Part 2》，提出五项 AI 立法原则：风险评估要求、政府测试与审计、员工级权限的嵌入评估员、防止完全 RSI 的速度限制、以及基于能力门槛的前沿发展限速。文章同时披露 Anthropic 已采取的自愿行动，包括对内部训练与部署开展风险评估、因误用分类器未达标而推迟新模型发布、为下一代模型预训练设置至少六周延迟以提升安全与对齐水平、以及设立 14 天 RSI 等待期等。  
  Dario Amodei：Blog（网页） · 2026-11-30 08:00

- [杨立昆：仅靠文本训练 AI 永远无法达到人类水平智能](<https://www.ithome.com/1/034/261.htm>)  
  杨立昆（Yann LeCun）在近日访谈中称，仅靠文本训练永远无法达到人类水平 AI。他算了一笔账：典型 LLM 预训练用约 20 万亿 token、约 100TB 数据，而一个孩子四年约 1.6 万小时清醒时间里以每秒约 2MB 的视神经速率接收的视觉数据量与之相当，说明文本只捕捉了人类知识中狭窄抽象的切片，模型缺少对物理、因果和空间推理的直觉，需要让系统理解真实世界。  
  IT之家·人工智能 · 2026-11-30 07:33

- [AISI 技术入门：AI 如何被用来研发下一代 AI](<https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai>)  
  英国 AI Security Institute 发布技术入门，讲解 AI 研发自动化的机制、进展与风险。文中引用其测试显示 GPT-5.5 用不到 11 分钟、成本 $1.73 完成人类专家需 12 小时的网络任务；Anthropic 报告 AI 主导 26% 的研发工作，OpenAI 中位研究员 10 月在 AI 智能体上花费 $2,400。  
  英国 AI Security Institute：Blog（网页） · 2026-11-30 07:00

- [geohot：AI 已在微观编码和 GPU kernel 上比我更强](<https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html>)  
  geohot 发文称 Astra 6.2 是首个在微观代码上超过他的模型，完成 10-411 作业零隐藏测试失败且代码长度仅为 Kimi、Opus 或 GLM 的三分之一；Gemini Neon 首个在 GPU kernel 编写上胜过他，Fable 5.2 指挥多个 Opus 开发的 tinygrad 服务器性能也超过他。  
  Hacker News：AI 热帖 · 2026-11-30 05:00

- [Transluce 提出 introspective oversight 训练，让语言模型准确报告自身行为](<https://transluce.org/introspective-oversight>)  
  Transluce 提出 introspective oversight 训练，在 Qwen3.6-27B 中引入独立的 observer 角色，以 assistant 实际行为为可验证奖励训练其准确回答关于模型行为的问题。  
  Transluce（网页） · 2026-11-30 00:00

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页
