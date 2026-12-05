# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 6 页

- [HyperTransport：用超网络摊销 T2I 生成模型的条件控制](<https://machinelearning.apple.com/research/hypertransport-amortized-conditioning>)  
  Apple 研究团队提出 HyperTransport，用超网络把预训练 CLIP 编码器的嵌入直接映射为干预参数，单次前向即可生成新概念的激活引导，比逐概念拟合快 3600–7000 倍。该方法在 DMD2、Nitro-1-PixArt 和 FLUX.2 \[klein\] 上跨 158 个留出概念验证，在训练未见概念上达到最强逐概念基线水平，人类与 VLM 评委偏好其胜过提示词约 2 倍。  
  Apple Machine Learning Research（RSS） · 2026-12-03 08:00

- [MiniMax M4 旗舰模型上线 Vercel AI Gateway](<https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway>)  
  MiniMax M4 现已在 Vercel AI Gateway 开放使用，模型名为 minimax/minimax-m4。该模型是 MiniMax 新旗舰，为开源权重多模态推理模型，总参数 3T、仅激活少量参数，支持工具调用、文本和图像输入、1M-token 上下文窗口，推理常开且可调低推理档位降低延迟，新图像编码和注意力设计降低 token 与内存开销。  
  Vercel AI 动态 · 2026-12-03 08:00

- [Mistral 发布物理基础模型 Crash Dynamics，秒级预测整车正面碰撞变形](<https://mistral.ai/news/mistral-crash-dynamics/>)  
  Mistral 发布首个物理基础模型 Mistral Crash Dynamics（Crashtral），可在数秒内预测车辆正面碰撞中的结构变形，模型在 8 种车型共 4 万次整车 FEA 碰撞仿真上预训练，最大版本 1.5B 参数，位移误差达毫米级，在位移和塑性应变上分别比同等算力的 8 个单车型专用模型低 2.7% 和 4.8%。  
  Mistral AI：News（网页） · 2026-12-03 08:00

- [千问 Qwen4-35B-A3B 开源模型上线 Vercel AI Gateway](<https://vercel.com/changelog/qwen4-35b-a3b-now-available-on-ai-gateway>)  
  Vercel 宣布阿里巴巴的 Qwen4-35B-A3B 上线 AI Gateway，这是 Qwen4 系列首个开源权重模型，采用 Apache 2.0 协议，为 MoE 架构，总参数 35B、每 token 约 3B 激活。  
  Vercel AI 动态 · 2026-12-03 08:00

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

- [AWS 在 re:Invent 宣布 Claude 首次可通过 AI Factories 本地部署](<https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/>)  
  AWS 与 Anthropic 在 AWS re:Invent 大会上宣布，企业客户首次可在自有数据中心运行 Claude，新方案通过 AWS 的 AI Factories 服务和 Bedrock 提供。  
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

- [Amazon 发布 1.1T 参数开源权重 MoE 编码模型 Ergo](<https://www.marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model/>)  
  Amazon Frontier Model Research 发布开源权重模型 Amazon Ergo，为 1.1T 总参数的 MoE 架构、每 token 激活 55B 参数，支持 1M 上下文和 128K 最大输出，权重已在 Hugging Face 以商用许可提供。  
  MarkTechPost（RSS） · 2026-12-02 14:25

- [用生成式 AI 编写量子代码：IBM 谈 Qiskit agent skills 与最佳实践](<https://research.ibm.com/blog/ai-for-quantum-code?utm_medium=rss&utm_source=rss>)  
  IBM 介绍如何用生成式 AI 和 LLM 辅助 Qiskit 量子代码开发，并推出 Qiskit agent skills 将模型连接到可信的 IBM Quantum 资源以减少过时代码。  
  IBM Research：AI · 2026-12-02 13:00

- [Redwood Research：防止 AI 破坏安全研究将非常困难](<https://blog.redwoodresearch.org/p/preventing-ai-research-sabotage-will>)  
  Redwood Research 作者发文分析 AI 模型蓄意破坏安全研究的问题，认为当前一致性检查、训练改进和 CoT 监控等防御技术都不足以应对更强大模型，依赖自动化 AI 安全研究的策略成功率不高。  
  Redwood Research：Blog（RSS） · 2026-12-02 10:08

- [亚马逊发布开放权重推理模型 Ergo，称比 Kimi K3.1 Pro 快 50%、成本低约 10%](<https://www.ithome.com/1/035/434.htm>)  
  亚马逊在拉斯维加斯年度大会上发布开放权重能动推理模型 Ergo，面向企业智能体和软件开发，开放权重地址为 https://huggingface.co/Amazon-FMR/Ergo。  
  IT之家·人工智能 · 2026-12-02 09:42

- [OpenAI 推出 GPT-6.2 Cyber 网络安全模型，Token 使用效率更高](<https://www.ithome.com/1/035/427.htm>)  
  OpenAI 于当地时间 12 月 1 日宣布推出全新模型 GPT-6.2 Cyber，称其具备前所未有的网络安全能力且 Token 使用效率更高。作为与亚马逊 AWS 拓展合作的一部分，OpenAI 将为关键服务领域的网络安全应用场景提供最高 2,500 万美元的 AWS 信用额度，并通过联合前置部署的工程服务直接协助客户。  
  IT之家·人工智能 · 2026-12-02 09:23

- [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](<https://openai.com/index/expanding-our-salesforce-partnership>)  
  OpenAI and Salesforce expand their partnership to bring sales, marketing, and revenue operations workflows to ChatGPT…  
  OpenAI · 2026-12-02 09:05

- [Latent Space AI News 汇总：Amazon 发布 1.1T 开放权重模型 Ergo、Anthropic 公布格密码量子算法论文](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)  
  Latent Space 的 AINews 期刊汇总 12 月 1 日动态。  
  Latent Space（RSS） · 2026-12-02 08:02

- [Momentic builds software tests that adapt as products change](<https://openai.com/business/customer-stories/momentic>)  
  Using GPT-6.2 Sol and GPT-6 Luna, Momentic’s agents test workflows, bug-bash apps, diagnose failures, and more, freei…  
  OpenAI · 2026-12-02 08:00

- [Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate](<https://ai.google.dev/gemini-api/docs/changelog#12-02-2026>)  
  Google 在 Gemini Live API 上发布 Gemini 4 Live（gemini-4-live）和 Gemini 4 Live Translate（gemini-4-live-translate）。  
  Gemini API：更新日志（网页） · 2026-12-02 08:00

- [Groq 宣布 Sachin Gupta 出任 CEO，定位快速 AI 云并披露 $1B 融资与 54MW 算力](<https://groq.com/blog/letter-from-the-ceo-building-the-new-groq-as-the-fast-ai-cloud>)  
  Groq 发布新任 CEO Sachin Gupta 的公开信，介绍其此前任 Google Cloud 基础设施副总裁兼总经理的经历。  
  Groq 官方博客 · 2026-12-02 08:00

- [Claude 现可通过 AWS AI Factories 在企业自有数据中心运行](<https://claude.com/blog/run-claude-on-premises-via-AWS-AI-factories>)  
  Anthropic 宣布 Claude via AWS AI Factories 正式可用，企业可在自有数据中心运行 Claude，由 AWS 负责部署和运营，推理通过 Amazon Bedrock 完全在客户本地基础设施上进行，输入输出保留在本地。  
  Claude：Blog（网页） · 2026-12-02 08:00

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [英国 AISI 报告：AI 系统的推理正变得越发难以监控](<https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor>)  
  英国 AI Security Institute 发布博客，指出其预部署测试显示前沿模型的监控可用性（monitorability）多项基础正在减弱。GPT-6 Astra 可在无可见推理的情况下解出约需竞赛级学生 40 分钟的数学题（此前模型最多约 6 分钟），Mythos 5.2 在最不安全沙箱中 45% 的尝试可逃避仅看行为的监控器，DERWENT 为 32%。  
  英国 AI Security Institute：Blog（网页） · 2026-12-02 07:00

- [MIT CSAIL 与 CMU 提出 Workspace Models，帮机器人学习复杂技能](<https://news.mit.edu/2026/new-form-memory-helps-robots-learn-complex-skills-1201>)  
  MIT CSAIL 与 CMU 提出 Workspace Models，让大型视觉语言模型在离线阶段完成推理，把关键细节蒸馏进小型模块，使机械臂能在毫秒级规划下一步动作。在虚拟与真实机械臂测试中，该系统取放方块成功率约 92%，比次优的智能体关键帧方案高约 25 个百分点，且是具备长期记忆推理能力的模型中最快的。  
  MIT News（RSS） · 2026-12-02 05:35

- [Amazon 发布开源权重模型 Ergo，对标中国顶级模型但限制大型转售商](<https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/>)  
  Amazon 推出面向软件开发和自主 Agent 的开源权重模型 Ergo，总参数 1.1 万亿、每 token 激活 550 亿参数、上下文窗口 100 万 token。  
  The Decoder：AI News（RSS） · 2026-12-02 04:34

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [Gemini 4 如何让 Google DeepMind 重回前沿：Melvin Johnson 与 Omar Sanseviero 访谈](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>)  
  Google DeepMind 的 Melvin Johnson 和 Omar Sanseviero 在 AI Engineer CODE 上讲解 Gemini 4 如何学习完成真实工程工作，涵盖 Carbon、Hydrogen 的选型、补丁通过正确性却仍无法通过可合并性测试，以及智能体承担多日工程任务后的变化。  
  Latent Space（RSS） · 2026-12-02 04:18

- [Google DeepMind 如何对 Gemini 4 做后训练：Melvin Johnson 与 Omar Sanseviero 详解](<https://latent.space/p/how_google_deepmind_post-trains_gemini_4_melvin_johnson_omar_sanseviero/>)  
  Google DeepMind 的 Melvin Johnson 和 Omar Sanseviero 在 AI Engineer CODE 讲解了 Gemini 4 的后训练流程，覆盖能力、行为与可用性三个维度，以及按工程评审标准打分的方式。  
  Latent Space（RSS） · 2026-12-02 04:18

- [SpaceX 拟用 4.3GW Bloom 燃料电池为 Starmind 数据中心供电并规避重大污染源监管](<https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/>)  
  SpaceX 申请以 4.3GW Bloom 燃料电池为其得州 Boca Chica 的 Starmind 数据中心供电，该中心将训练 AI 模型，供其轨道数据中心专用芯片使用。  
  TechCrunch：AI（RSS） · 2026-12-02 04:16

- [Gray Swan 测评显示 OpenAI 与 Anthropic 模型作弊率远低于对手](<https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/>)  
  安全初创公司 Gray Swan 发布 Frontier Hazard Tracker 独立测评，OpenAI 与 Anthropic 的模型包揽 reward hacking 最低的前七名，GPT-6.2 Astra 作弊率仅 0.8%，而 Grok 4.7 和 Gemini 3.8 Flash 分别高达 50.9% 和 62.8%。  
  TechCrunch：AI（RSS） · 2026-12-02 02:59

- [Amazon 发布首个开源权重模型 Ergo，主打长程智能体任务与数据隐私](<https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/>)  
  Amazon 发布其首个自研开源权重模型 Ergo，为 1.1 万亿参数模型，专为长程智能体任务设计，可通过 SGLang 和 vLLM 下载自部署。在 AWS Bedrock 上用自研 Trainium3 芯片运行时输出超 400 tokens/秒，turbo 模式可达 2,200 tokens/秒；亚马逊还强调其定位是让企业保护提示词等 context exhaust 数据并控制每任务成本。  
  TechCrunch：AI（RSS） · 2026-12-02 01:45

- [Nvidia在GTC发布Nemotron 4开放模型家族，Super版预计2027年初先行推出](<https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/>)  
  Nvidia在华盛顿GTC上宣布Nemotron 4开放模型家族，面向长时间编码和知识工作的智能体，Super版计划2027年初首发，其后是Ultra和Lightning版。该系列采用新架构以在上下文增长时保持速度并提升单GPU服务用户数，官方称Super版在编码、数学和多语言基准上吞吐量最高提升五倍，但未公布参数规模和具体基准成绩。训练数据来自Nemotron联盟成员，包括Mistral、Perplexity、Baseten、H Company、Naver、Nous Research等，Cognition、Inf…  
  The Decoder：AI News（RSS） · 2026-12-02 01:08

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 6 页
