# 大模型

[返回面板](../README.md) · [上一页](model-3.md) · [下一页](model-5.md) · 第 4 / 6 页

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

- [OpenBMB 的 MiniCPM5-15B-A2.5B 成为 4B 以下激活参数最高分开源权重模型](<https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters>)  
  OpenBMB 的 MiniCPM5-15B-A2.5B 在 Artificial Analysis Intelligence Index 上得分 11，是激活参数低于 4B 的开源权重模型中最高分。  
  Artificial Analysis 完整文章（网页） · 2026-12-02 00:00

- [NVIDIA 与 Arc Institute 发布 CodonFM-5B 和 CodonFM-5B-CDWT，用于 RNA 序列设计与变异效应预测](<https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/>)  
  CodonFM 家族新增两个 50 亿参数开源 RNA 基础模型 CodonFM-5B 与 CodonFM-5B-CDWT，支持变异效应预测和密码子优化。在 A549 细胞中，CodonFM 优化序列的蛋白表达量较野生型提升近 4 倍（GFP）和 2 倍（荧光素酶）；在 ClinVar 数据集上，两个 5B 模型区分致病同义变异优于更小的 CodonFM 模型及其他评估方法。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-02 00:00

- [Google 在 Ironwood TPU 上基准测试 MoE 训练：DeepSeek-V3 671B 预训练优化实践](<https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/>)  
  Google Cloud 公布在第七代 TPU Ironwood 上运行 DeepSeek-V3 671B 预训练的基准结果：2,048、4,096、8,192 芯片分别达到 4,997、4,790、3,689 tokens/sec/chip，EMFU 为 57%、55%、45%。  
  Google Developers Blog（RSS） · 2026-12-02 00:00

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

[返回面板](../README.md) · [上一页](model-3.md) · [下一页](model-5.md) · 第 4 / 6 页
