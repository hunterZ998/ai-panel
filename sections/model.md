# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页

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

## 相关资讯 · 84 条

- [单集群十万卡！阿里云自研 AI 算力发展撬动硬件供应链需求丨大咖星选](<https://www.163.com/dy/article/LDJBNNJE0519DDQ2.html>)  
  网易科技频道 · 网易号 · 2026-12-08 01:03

- [香港新增一座AI智算中心：连接海缆登陆站，算力布局更完善](<https://www.163.com/dy/article/LDJ950O905129QAF.html>)  
  网易科技频道 · 网易号 · 2026-12-08 00:18

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

- [CoreWeave 拟以每股 60 美元组合价发行股票及认股权证，计划募资约 30 亿美元](<https://www.ithome.com/1/038/291.htm>)  
  IT之家 12 月 7 日消息，AI 云服务商 CoreWeave 今日向美国证券交易委员会（SEC）提交初步招股说明书补充文件，计划发行 700 万股 A 类普通股、5000 万份可分离认股权证，以及 4300 万份预融资认股权证，…  
  IT之家 · 2026-12-07 21:57

- [GPT-6.3大量灰测流出，OpenAI回来了](<https://36kr.com/p/4101852503737600?f=rss>)  
  GPT-6.3要来了？ 今天早上，OpenAI即将发布GPT-6.3 Astra与GPT-6.3 Sol的消息，已经传遍全网。 最近几天，很多用户陆续发现：在后台选中GPT-6.2 Astra时，会被路由到一个神秘新模型。 有人叫它「Ast  
  36氪 · 2026-12-07 21:10

- [通用大模型开始操控机器人，专有模型还有必要吗？](<https://36kr.com/p/4101890328123267?f=rss>)  
  机器人行业最近出现了一次颇有意味的角色互换。 过去，机器人公司向客户解释，为什么通用大模型不懂重力、摩擦力和关节控制，为什么必须另做一套具身智能模型。如今，原本用于聊天、编程和处理办公任务的通用模型，开始直接给机械臂下达动作指令。 10月2  
  36氪 · 2026-12-07 20:57

- [豆包死磕“10万亿”](<https://36kr.com/p/4101960032666880?f=rss>)  
  今年下半年以来，字节跳动在大模型上呈现出一种很明显的反差。 一方面，字节一直高调传递要做大模型的决心，但主力语言基模却迟迟没有新一代大版本产出。自今年6月下旬发布豆包2.1之后，虽然9月曾对2.1 Pro做过一次升级，但原计划8月推出的豆包  
  36氪 · 2026-12-07 20:48

- [用AI跑了通宵，一觉醒来欠了35.6万元，开发者被催收后怒斥：1341元预算形同虚设，Google预警邮件迟到近10小时](<https://36kr.com/p/4102040023991297?f=rss>)  
  一觉醒来，AI 还在后台“跑”，信用卡却被刷“爆”了。 近日，一位开发者 @sheep1165 在 Reddit 上发帖控诉，自己在 Google Cloud 旗下 AI 开发平台 Vertex AI 上通宵运行 Gemini 2.5 Fl  
  36氪 · 2026-12-07 20:09

- [蓝色起源首次引入外部资本：英伟达 OpenAI 等参投，估值约 1400 亿美元](<https://www.ithome.com/1/038/249.htm>)  
  IT之家 12 月 7 日消息，据外媒 CNBC 今天报道，杰夫 · 贝索斯旗下蓝色起源近日完成超 100 亿美元 （IT之家注：现汇率约合 667.4 亿元人民币） 融资，这是该公司首次从外部投资者筹集资金，投后估值约 1,400…  
  IT之家 · 2026-12-07 19:07

- [中国电信香港 AI 智算中心揭幕，规划总容量超 100MW](<https://www.ithome.com/1/038/246.htm>)  
  IT之家 12 月 7 日消息，中国电信 · 香港 AI 智算中心今日揭幕。 IT之家获悉， 该中心规划总容量超 100MW ，连接三大海缆登陆站，为 AI 大模型训练、高性能算力托管、企业出海业务提供安全稳定、绿色高效的算力底座。…  
  IT之家 · 2026-12-07 19:05

- [三大门户的AI避险记](<https://36kr.com/p/4101946560140933?f=rss>)  
  “这个钱是烧不完的。” 2026年11月底，在搜狐视频关注流舞蹈盛典的后台，张朝阳又被记者问到一个老问题：搜狐为什么没有做大模型。这一次，他的回答比过去更直接。他说， 自己对当年没有入场感到庆幸。看到国内外大模型企业持续投入算力，甚至有些后  
  36氪 · 2026-12-07 18:48

- [三家大模型公司抢做机器人的脑，但这个方向在降价](<https://36kr.com/p/4101630549579401?f=rss>)  
  三家大模型公司同周挂岗，大脑这层楼却在降价 12 月初的三天里，国内三家头部大模型公司先后挂出了具身智能的岗位。DeepSeek 在最前面，MiniMax 隔了两天，月之暗面走的是内部推荐。 DeepSeek 的岗位挂在"多模态理解研究员"  
  36氪 · 2026-12-07 12:10

- [2026，谁是IPO第一城？](<https://36kr.com/p/4101567698306052?f=rss>)  
  上海的壁仞科技、西安的陕西旅游、北京的智谱……2026年以来，一批来自不同城市、不同产业的中国企业，走进资本市场。 从北交所、科创板、创业板，到深交所主板和港交所，上市企业的来源地，也勾勒出一幅城市产业版图：既有北京、上海、深圳这样的创新资  
  36氪 · 2026-12-07 11:20

- [SpaceX总裁格温妮：AI数据中心建设急需焊工电工，技工收入常超刚毕业工程师](<https://www.163.com/dy/article/LDHG465U0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-07 07:41

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>)  
  Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier mode  
  TechCrunch · 2026-12-05 08:14

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [OpenAI Trails Internal Targets in Year-End Push to Increase Revenue](<https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-04 09:58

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

- [Gemini 4 Live &amp; Live Translate](<https://www.producthunt.com/products/gemini-6>)  
  Faster live voice AI and speech translation in 70+ languages  
  Product Hunt · English · 2026-12-03 01:19

- [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](<https://openai.com/index/expanding-our-salesforce-partnership>)  
  OpenAI and Salesforce expand their partnership to bring sales, marketing, and revenue operations workflows to ChatGPT…  
  OpenAI · 2026-12-02 09:05

- [Momentic builds software tests that adapt as products change](<https://openai.com/business/customer-stories/momentic>)  
  Using GPT-6.2 Sol and GPT-6 Luna, Momentic’s agents test workflows, bug-bash apps, diagnose failures, and more, freei…  
  OpenAI · 2026-12-02 08:00

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [SGLang 合入 Paged Experts：让 MoE 模型超出单卡显存也能推理](<https://www.lmsys.org/blog/2026-12-02-paged-experts>)  
  SGLang 团队宣布 Paged Experts 已合入主干，通过 --enable-paged-experts 让 MoE 模型的专家权重只在 GPU 保留一部分、其余放在主机内存或 NVMe，计算仍在 GPU 上完成。  
  LMSYS Blog · 2026-12-02 00:00

- [DeepSeek 开源 DeepInfer 在华为昇腾上的生产级推理代码](<https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg>)  
  深度求索开源 DeepInfer 在华为昇腾平台上的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度，并已承接 DeepSeek V4.1 Flash 的大规模用户流量。  
  公众号：DeepSeek（深度求索） · 2026-12-01 20:22

- [蚂蚁 inclusionAI 发布 SingVL\_S1\_27B 多模态决策模型](<https://huggingface.co/inclusionAI/SingVL_S1_27B>)  
  蚂蚁 inclusionAI 在 HuggingFace 发布基于 Qwen3.5-27B 的多模态决策模型 SingVL\_S1\_27B，支持对文本或 JSON 及最多四张图片的命名问题作答。公开 Decision Index 0.3 面板显示文本得分 74.50、视觉得分 84.496，推理错误均为 0。模型提供可下载推理适配器和 FastAPI HTTP 服务，示例需至少 80 GB 显存。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-01 10:35

- [NVIDIA 宣布与合作伙伴在以色列建设 20 万块 GPU 的 AI 工厂](<https://www.ithome.com/1/034/754.htm>)  
  NVIDIA 当地时间 11 月 30 日宣布与合作伙伴在以色列大规模建设 AI 基础设施，目标到 2030 年构建拥有 20 万块 Blackwell / Rubin GPU 的 AI 工厂。  
  IT之家·人工智能 · 2026-12-01 08:56

- [SGLang v1.0.0 发布：sgl-router 与 Rust 服务栈落地，DeepSeek-V4.1-Flash 吞吐最高提升 59%](<https://github.com/sgl-project/sglang/releases/tag/v1.0.0>)  
  SGLang 发布 v1.0.0，整合 0.5 系列能力并开启 1.x 兼容规则：不再支持 silent override，0.5 弃用的选项被移除，管理路由需要 --admin-api-key。  
  SGLang Releases · 2026-12-01 08:44

- [vLLM 实现 Amazon Ergo 1.1T MoE 模型 Day-0 支持](<https://vllm.ai/blog/2026-12-01-amazon-ergo>)  
  vLLM 与 Amazon Frontier Model Research 合作，为 Amazon Ergo 提供发布当日支持。Ergo 是 1.1T 总参数（55B 激活）的稀疏 MoE 模型，64 层、256 个非门控 ReLU² 专家、262K 词表、1M token 上下文窗口，面向长程推理和智能体编码。  
  vLLM 官方博客（RSS） · 2026-12-01 08:00

- [Molecule.one 与谷歌用 Gemini-玛丽亚系统自主推进化学发现，一个月完成选题到实验验证](<https://www.ithome.com/1/034/774.htm>)  
  Molecule.one 与谷歌合作测试 AI 能否独立产出有价值的化学研究构想，将 Gemini 4 Argon 与 Molecule.one 的玛丽亚平台组合，10 月 2 日启动后三天内提出骨架编辑研究方向并拟定一锅法实验方案。  
  IT之家·人工智能 · 2026-12-01 07:46

- [Hugging Face 发布 2026 秋季开源生态报告](<https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>)  
  Hugging Face 发布 2026 秋季开源生态报告，梳理自 2026 年夏季以来的变化。Qwen3.8-27B 首月获超 13,000 个 likes 创最快纪录，最受点赞的开源模型多数来自中国团队；开源模型与专有前沿差距约 2 至 5 个月，成本约为其十分之一。  
  Hugging Face 官方团队博客 · 2026-12-01 06:15

- [AWS 教程：在 Amazon SageMaker AI 上用 Fine-Tuning FLOPs Meter 应对 EU AI Act 微调合规要求](<https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/>)  
  AWS 发布教程，演示如何在 Amazon SageMaker AI 上用开源 Fine-Tuning FLOPs Meter 工具包追踪 LLM 微调算力，对照欧盟委员会 GPAI 指南阈值，判断微调是否会触发提供者义务。  
  AWS Machine Learning Blog · 2026-12-01 02:55

- [SGLang 与 Miles 为 Amazon FMR 开源权重模型 Ergo 提供 Day-0 支持](<https://www.lmsys.org/blog/2026-12-01-amazon-ergo>)  
  Amazon Frontier Model Research 在 AWS re:Invent 发布首个开源权重 MoE 模型 Ergo（1.1T 总参数 / 55B 激活，面向 agentic coding 与专业工作，1M 上下文），SGLang 与 Miles 当天即支持推理和 RL 后训练。  
  LMSYS Blog · 2026-12-01 00:00

- [Factory 进军日本市场：KDDI 采用 Droid，与 Sakana AI 技术提携](<https://factory.com/news/factory-japan-ja>)  
  自律型软件工程公司 Factory 宣布进入日本市场，KDDI 部分团队已采用其 Droid 智能体分析遗留系统并重设计架构。Factory 与 Sakana AI 技术提携，将日语特化 LLM「Sakana Namazu」集成为 Droid 可选模型，经日本工程团队评估后更广泛提供。Factory Router 可按任务自动选模型，token 成本降低 60% 以上。  
  Factory 研究 / 产品（RSS） · 2026-11-30 08:00

- [vLLM v0.34.0 发布 GPU 原生 suffix decoding，无需草稿模型](<https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2>)  
  vLLM v0.34.0 在 Model Runner V2 中全新实现 suffix decoding，完全运行在 GPU 上、无需草稿模型且不再依赖 Arctic Inference。  
  vLLM 官方博客（RSS） · 2026-11-30 08:00

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
