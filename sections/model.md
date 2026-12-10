# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页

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

## 相关资讯 · 141 条

- [摩尔线程携手炫佳科技联合完成Kino视频大模型后训练适配](<https://www.163.com/dy/article/LDQ3PH8N053469RG.html>)  
  网易科技频道 · 网易号 · 2026-12-10 15:59

- [谷歌 Gemini Notebook 升级 Gemini 4 模型，幻觉减少 93%](<https://www.ithome.com/1/039/890.htm>)  
  IT之家 12 月 10 日消息，谷歌今日宣布，Gemini Notebook 的 Gemini 4 升级已面向 Google AI 订阅用户开放。 NotebookBench 测评结果显示，在不同任务中，用户近九成时间更倾向于选择…  
  IT之家 · 2026-12-10 15:25

- [谷歌 AI Ultra 开放 OpenClaw 等第三方智能体接入试点：不占用 Antigravity 额度，支持 Gemini 4 四款模型](<https://www.ithome.com/1/039/883.htm>)  
  IT之家 12 月 10 日消息，当地时间 12 月 9 日，谷歌宣布为 Google AI Ultra 订阅用户开放一条官方渠道，允许他们在指定的第三方智能体框架中直接调用 Gemini 4 系列模型。 此次开放属于试点，计划持续至…  
  IT之家 · 2026-12-10 15:17

- [不止 SpaceX 的百万颗卫星，美国 FCC 称将批准更多太空数据中心项目](<https://www.ithome.com/1/039/880.htm>)  
  IT之家 12 月 10 日消息，美国的通信监管机构正大力支持将 AI 的“大脑”大规模送入太空的竞赛。 美国联邦通信委员会（FCC）主席布伦丹 · 卡尔（Brendan Carr）当地时间周三表示，除了两周前授予 SpaceX 的许…  
  IT之家 · 2026-12-10 15:13

- [LogicOrigin获得超亿元天使轮融资](<https://www.itjuzi.com/investevent/14709635>)  
  LogicOrigin专注于具身智能基础模型与通用机器人基础设施研发，分享机器人学习、仿真强化学习、真实场景部署及产品研发进展，致力于让机器人理解世界、采取行动、持续进化。近日，LogicOrigin拿下超亿元天使轮融资，由禾赛科技领…  
  IT桔子 · 2026-12-10 15:12

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [GPT-6冲击波后，机器人不缺脑子了，开始缺手](<https://36kr.com/p/4106017035503112?f=rss>)  
  过去两年，具身智能行业存在一种思维惯性：将机器人的能力不足归结为模型——看不懂场景、拆不清任务、泛化能力差，都可以笼统归为模型“不够聪明”。 而GPT-6 Astra的出现，让具身智能行业第一次如此直观地感受到，机器人的“大脑”可以进步得如  
  36氪 · 2026-12-10 14:20

- [LongCore AI完成天使轮融资，加速AI芯片设计平台研发与商业化](<https://www.pedaily.cn/first/199713.shtml>)  
  12月10日，上海龙恪恪信息科技（LongCore AI）宣布完成天使轮融资，由梅花创投领投。本轮融资资金将主要用于芯片设计类Agent 研发与 NPU/GPU IP 研发，支持公司完善 AI 芯片设计平台、加强技术研发并推进商业化落…  
  投资界 · 2026-12-10 13:41

- [大模型之后，大厂开始重做自己](<https://www.tmtpost.com/8235245.html>)  
  当AI成为一家公司的核心生产力，原来的公司组织方式还够用吗？  
  钛媒体 · 2026-12-10 12:25

- [AI越繁荣，国产手机的日子越难过](<https://36kr.com/p/4105807990462080?f=rss>)  
  一边是上游算力生意火爆，另一边手机却越来越难卖。手机厂商花大价钱堆新技术，钱没赚多少，成本压力和竞争难题反倒先来了。 科技产业正在上演颇具讽刺意味的一幕。 一边是人工智能产业如火如荼，科技巨头挥舞着支票，争抢算力、芯片和数据中心，资本市场恨  
  36氪 · 2026-12-10 12:00

- [埃禾森智能科技完成数千万元人民币天使+轮融资](<https://www.itjuzi.com/investevent/14709508>)  
  埃禾森智能科技专注于研发基于复合材料体系的大面积柔性电子皮肤柔性触觉传感器，其产品面向两类场景：一类是具身智能，包括用于采集训练数据的触觉手套和机器人身体表面的电子皮肤；另一类是大健康智能硬件，包括床垫、人体工学椅、枕头等需要感知人体…  
  IT桔子 · 2026-12-10 10:28

- [GPU Cloud Provider Nscale Pauses Work On Data Center for Anthropic](<https://www.theinformation.com/briefings/nscale-begins-pause-work-large-data-center-project-anthropic>)  
  The Information · 2026-12-10 10:19

- [灵熹光子连续完成多轮融资](<https://www.itjuzi.com/investevent/14709593>)  
  灵熹光子聚焦前沿光互连芯片技术，主打基于微环方案的CPO/OIO光引擎。通过自研光电芯片的垂直整合，灵熹光子致力于为AI算力集群提供高效的光互连解决方案。近期，灵熹光子连续完成多轮融资，累计获得数亿元资金支持。通过本轮及此前多轮融资，…  
  IT桔子 · 2026-12-10 09:53

- [Google AI Ultra 订阅者可在 Amp、OpenCode 等第三方编码 Agent 中使用 Gemini 4](<https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>)  
  Google 推出试点，Google AI Ultra 订阅者可获独立月度额度，在 Amp、fx from Vercel、Hermes Agent、omp、OpenClaw、OpenCode 和 Pi 中直接使用 Gemini 4 模型，试点持续到 2027 年 1 月 9 日。  
  Google Blog：AI（RSS） · 2026-12-10 06:30

- [Billionaire investor Chamath Palihapitiya is betting Arizona will be the next AI data center hotspot](<https://techcrunch.com/2026/12/09/billionaire-investor-chamath-palihapitiya-is-betting-arizona-will-be-the-next-ai-data-center-hotspot/>)  
  Chamath Palihapitiya and Anita Verma-Lallian are betting hundreds of millions on Arizona becoming the next AI infrastruc  
  TechCrunch · 2026-12-10 00:30

- [李飞飞的3D世界模型，要开源了](<https://36kr.com/p/4104915619120649?f=rss>)  
  智东西12月9日消息，今天凌晨，“AI教母”李飞飞创办的空间智能公司World Labs宣布将于2027年初开放世界模型Atlas的 代码和模型权重 ，并公布其 完整技术报告 。 Atlas是World Labs于今年9月发布的新一代世界模  
  36氪 · 2026-12-09 20:45

- [字节拒绝AI蒸馏：张一鸣为什么不愿意走这条捷径？](<https://36kr.com/p/4104901830743945?f=rss>)  
  在AI行业，所有人都在想办法让模型变得更聪明。 有人堆算力，有人找数据，有人改架构，也有人选择一条更快的路 ：蒸馏。 所谓蒸馏，就是让一个能力更强的模型充当老师，把它生成的答案、推理过程和行为模式作为训练材料，帮助另一个模型快速提升能力。对  
  36氪 · 2026-12-09 20:17

- [AI制药进入下半场：模型不再稀缺，真正的竞争是做出新药](<https://36kr.com/p/4104898982561280?f=rss>)  
  2026年，AI制药行业正在经历一次微妙的变化。 过去几年，AI制药公司的故事大多围绕模型展开：用人工智能预测蛋白质结构、识别疾病靶点、设计候选分子，再以更快的研发速度和更低的成本，向传统制药行业发起挑战。 但随着大模型能力的快速提升，这个  
  36氪 · 2026-12-09 20:15

- [从3130万亿Token真实消耗，看懂AI行业8个残酷真相](<https://36kr.com/p/4104897756301057?f=rss>)  
  判断一个行业的发展趋势，再没有什么比真金白银的消费数据更有说服力了。 近日，全球知名大模型聚合平台OpenRouter发布了2026年度AI行业报告，基于过去一年真实发生的 3130 万亿 Token 消耗和 2090 亿次模型调用。 作为  
  36氪 · 2026-12-09 20:11

- [只差5个百分点，中国大模型杀进美国最赚钱的腹地，这次不是价格战](<https://36kr.com/p/4104857795512064?f=rss>)  
  12月8日晚，字节跳动CEO梁汝波发全员信亲自兼任Seed Model负责人，强化底层模型与信息平台核心职能的跨业务复用。 次日，阿里巴巴在核心AI业务群ATH下成立企业AI事业部，将千问办公、钉钉、Qoder和瓴羊四个团队纳入统一架构。  
  36氪 · 2026-12-09 20:10

- [张一鸣2800亿重仓](<https://36kr.com/p/4104845424609025?f=rss>)  
  12月8日，字节跳动新一轮���织架构调整浮出水面。在保持业务线相对独立的同时，强调产品与技术驱动，推行产品与技术职能化，以适应技术变革的高速发展。 其中AI业务方面，由公司CEO梁汝波兼任大模型部门负责人，“创造力服务平台”负责人谭待向梁  
  36氪 · 2026-12-09 18:42

- [中国大模型内幕：200人掌控核心权力，清北天才徘徊在门外](<https://36kr.com/p/4104829715105544?f=rss>)  
  大模型从业者的薪资刻度，一度飙升到上亿。 去年，为了和全球顶级AI大厂抢人，某一线互联网大厂不惜开出上亿总包挖顶级一号位。后来，人们又发现，这种造富效应居然不分层级与年龄，字节Seed给实习生开出的日薪是8000元，换算成月薪可高达17万。  
  36氪 · 2026-12-09 18:39

- [Epana获得1.18亿美元A轮融资](<https://www.itjuzi.com/investevent/14709590>)  
  Epana是一家前沿免疫智能生物科技服务商，致力于为自身免疫与慢性炎症疾病开发具有治愈意图的 first-in-class 精准药物。公司核心引擎是多模态人类免疫基础模型 GAIA（Generative Atlas of Immune…  
  IT桔子 · 2026-12-09 18:30

- [Inco获得4500万美元种子轮融资](<https://www.itjuzi.com/investevent/14709568>)  
  Inco是一家AI 推理服务商，面向 agentic AI 工作负载，构建一套在真实生产流量上持续自我改进的推理栈：从 GPU 内核、模型量化、投机解码到集群级服务编排，由自主 agent 自动重建并调优，让每个新模型、新芯片在数天内…  
  IT桔子 · 2026-12-09 17:11

- [From Anduril to OpenAI: Our Funding Tip Sheet](<https://www.theinformation.com/articles/anduril-openai-funding-tip-sheet>)  
  The Information · 2026-12-09 09:36

- [Perplexity builds and secures AI search with Codex and Daybreak](<https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex>)  
  See how Perplexity users complete complex tasks with GPT-6 Astra and GPT-6 Sol, while its engineers build software wi…  
  OpenAI · 2026-12-08 16:00

- [PH今日热榜 \| 2026-12-08](<https://decohack.com/producthunt-daily-2026-12-08/>)  
  Featurebase：将所有面向客户的工具集中在一个地方；Human Context MCP：来自Socialprofiler的每个联系人的洞察与破冰技巧。；Gemini 4 Live &amp; Live Translate：更快的实时语…  
  Product Hunt 中文 · DecoHack · 2026-12-08 15:00

- [Base Labs 在 NeurIPS 2026 展示三篇论文：KV cache 压缩、视觉适配器与持续学习](<https://labs.baseten.co/articles/base-labs-at-neurips-2026>)  
  Base Labs 在 NeurIPS 2026 展示三篇论文。第一篇将两模块 Perceiver 精简为单层单头注意力写入器 Fast Diamond，在 Qwen3-4B 上以每文档 0.05 秒达到 92.5% MCQ 准确率（全上下文 98.3%，Cartridges 80.6%）。  
  Baseten Base Labs：模型研究 · 2026-12-08 13:07

- [Latent Space AINews：NeurIPS 2026 现场报告与 2026 年度百篇论文盘点](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)  
  Latent Space 发布 NeurIPS 2026 现场报告与年度论文盘点。本届会议在悉尼举行，主赛道投稿 30,709 篇，同比增长 42%。作者结合与 alphaXiv 的对谈，给出四位嘉宾各自的年度推荐论文，包括《Finetuning with Sampling》《LeJEPA》《Recursive Language Models》以及小米 MiMo-V2.6 的强化学习训练曲线观察。报告归纳本届 NeurIPS 研究风向重新回到模型构建与训练，扩散架构、预训练与中期训练、可解释性、持续学习、循环 Tr…  
  Latent Space（RSS） · 2026-12-08 12:26

- [微软发布 Sico-GUI 本地安卓操作模型，基于阿里 Qwen3.5 开发](<https://www.ithome.com/1/038/385.htm>)  
  微软 12 月 5 日发布 Sico-GUI 本地 AI 模型，可截屏识别界面并根据指令点击、滑动、输入，替用户操作安卓应用，共 8 亿、20 亿、40 亿、90 亿四种参数规格，基于阿里 Qwen3.5 而非自家 Phi Silica 或 MAI 系列。  
  IT之家·人工智能 · 2026-12-08 10:05

- [Workflow SDK 新增实验性限流 API experimental\_rateLimit\(\)](<https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits>)  
  Workflow SDK 在 5.8.0 及以上版本中新增实验性 API experimental\_rateLimit\(\)，让同一项目和环境下的所有运行共享同一个 key 的调用配额，避免上千次运行同时触发。调用可限制模型或 API 调用频率，例如 key 设为 "openai"、limit 60、period "1m" 即每分钟最多 60 次；需要等待的调用会挂起运行且不消耗算力。  
  Vercel AI 动态 · 2026-12-08 09:00

- [OpenRouter 实测语义缓存：相似度阈值为何送错答案，如何加一步校验修复](<https://openrouter.ai/blog/tutorials/semantic-caching/>)  
  OpenRouter 发布语义缓存教程与实测：在 4 个嵌入模型（Voyage 4、Gemini Embedding 2、Cohere Embed 5 Fast、Qwen3 Embedding 8B）上，改写问题与近似问题的相似度分数区间重叠，0.75 阈值全部出错，严格阈值 100 题只命中 5 到 27。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [OpenRouter 教程：如何检测 LLM 拒答并回退到另一个模型](<https://openrouter.ai/blog/tutorials/llm-refusal-fallback/>)  
  OpenRouter 发布教程，讲解 LLM 拒答不一定触发 API 错误，其 300 次请求测试中 32 次拒答全部以 HTTP 200 和 finish\_reason: "stop" 返回，不会触发错误回退。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [OpenRouter 发布 LLM API Key 泄露处置指南](<https://openrouter.ai/blog/tutorials/llm-api-key-leaked/>)  
  OpenRouter 发布 LLM API Key 泄露处置指南，按五步走：先禁用泄露的密钥、在 Activity 页导出其消费记录、换用带额度上限和有效期的替代密钥，再排查泄露源头。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [Simon Willison 演示 LLM CLI 的推理支持与 openai endpoint 命令用法](<https://simonwillison.net/2026/Dec/7/llm/>)  
  Simon Willison 在 Datasette Advent Day 7 视频中演示 LLM CLI 今年两大新功能，来自 8 月发布的 LLM 0.32。  
  Simon Willison 博客 · 2026-12-08 07:57

- [卡兹克分享100倍优化Prompt及Gemini探索加Claude验证的工作流](<https://mp.weixin.qq.com/s/1Ba9eTDe6_FeLZMoarSNqQ>)  
  作者分享近期社区流行的100倍优化Prompt，核心是给出妄想式目标让Agent跳出原有架构思考，并附上可复制的万能模板。作者用Gemini 4 Neon探索、Claude Fable 5.2独立验证、Codex实现的固定工作流优化AIHOT，合并9个PR上线；并提醒Gemini幻觉多，验证时须让模型直接查看原始代码和数据。  
  公众号：数字生命卡兹克 · 2026-12-08 07:56

- [NVIDIA 在 NeurIPS 开放 Nemotron-Labs-Sigma、GR00T 2 等多款模型与工具](<https://blogs.nvidia.com/blog/neurips-open-models-research/>)  
  NVIDIA 在 NeurIPS 期间集中开放多款模型与工具：14B 参数的 Nemotron-Cascade 采用逐域级联训练，编码基准超越教师模型 DeepSeek-R1-0528 并在 2025 国际信息学奥林匹克获银牌水平；8B 级扩散式文本模型 Nemotron-Labs-Sigma 每步可写超过 16 个 token，为智能体提速，发布两周下载超 4 万次。  
  NVIDIA Blog（RSS） · 2026-12-08 06:09

- [Nathan Lambert 谈 RSI 背后的人为因素：组织比明星研究员更关键](<https://www.interconnects.ai/p/rsis-human-factors>)  
  Nathan Lambert 在 Interconnects 撰文讨论 RSI（递归自我改进）中的人为因素，认为组织架构可能比顶尖个体更重要。他以 Meta 重组 Llama 团队、转向 Muse 为例，称 xAI 因人才流失缺乏规划而受挫，并认为 Anthropic 若持续领先，稳定组织结构的权重高于 Claude Opus 6 的早期访问。  
  Nathan Lambert：Interconnects（RSS） · 2026-12-08 06:01

- [Simon Willison 开源基于 Cohere Transcribe 2 的实时转写 Web 应用](<https://simonwillison.net/2026/Dec/7/transcribe-2/>)  
  Simon Willison 借助 Claude Opus 5.5 构建了一个 Web 应用，为 Cohere 当天发布的 Transcribe 2 语音转文本模型增加实时转写能力，代码开源在 simonw/cohere-transcribe-ui。  
  Simon Willison 博客 · 2026-12-08 05:46

- [Claude Code v2.1.339 发布：新增 Haiku 5.5 模型选项与 Remote Control 功能](<https://github.com/anthropics/claude-code/releases/tag/v2.1.339>)  
  Claude Code v2.1.339 在 Bedrock、Vertex 和 Foundry 的 /model 中加入 Haiku 5.5，并为 Code Mode 新增 Remote Control、/background 和 /fork。该版本还修复了 worktree 被误删、CRLF/LF 混用文件行尾被重写、断线后回复消失及消息重复发送等问题。  
  Claude Code：GitHub Releases（RSS） · 2026-12-08 05:23

- [n8n 作者谈 AI 智能体的隐性成本：何时该用工作流替代](<https://blog.n8n.io/ai-agents-easy-today-costly-tomorrow/>)  
  n8n 作者 Ophir Prusak 分析为什么用纯提示词驱动 AI 智能体处理重复性任务会带来高成本、难维护和不可预测的结果：智能体每次运行都要从头推理，出错时难以调试。他建议用三个问题判断任务类型，重复且步骤明确的任务应改用可视化工作流，只在需要判断的步骤（如会议总结）嵌入 LLM，并可用 n8n Assistant 和 n8n 的 MCP 让 AI 生成可审查的工作流。  
  n8n Blog · 2026-12-08 02:30

- [Meta 发布 ASEA 智能体优化广告推理集群效率](<https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/>)  
  Meta 推出广告服务效率智能体 ASEA，一个协调专用子智能体的顶层编排系统，用于持续优化广告推理集群容量。上线前四个月内贡献了广告推理服务约三分之二的容量效率目标，并帮助一个团队在与前代大致相同的资源占用上上线了每请求计算量约两倍的模型。  
  Meta Engineering Blog（RSS） · 2026-12-08 01:00

- [千问创作首发上线阿里视频生成大模型 HappyWan](<https://mp.weixin.qq.com/s/d-JfICK7SPuEhXt7XyaciQ>)  
  千问创作12月8日首发上线阿里新一代视频生成大模型 HappyWan，即将在千问创作 PC 端和千问 APP 开启首次生成免会员。单次生成时长从最长30秒升级到45秒，支持2-45秒自定义和智能时长；单次最多支持70个参考输入，包括50张图片、10个视频、10个音频；还支持报时间戳对指定片段精准修改，如换人物、改动作、换台词。  
  公众号：千问APP（阿里） · 2026-12-08 00:55

- [在 Amazon SageMaker AI 上用 SGLang 前缀缓存加速 LLM 推理的实测教程](<https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai/>)  
  AWS 团队演示如何在 SageMaker AI 上通过 SGLang DLC 使用前缀缓存部署 LLM，并实测 DeepSeek-R1-Distill-Qwen-1.5B 与 7B 在 ml.g5.xlarge 上的表现。  
  AWS Machine Learning Blog · 2026-12-08 00:19

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页
