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

## 相关资讯 · 164 条

- [AI基建遇阻：美国参议员霍利拟提议禁止新建数据中心，为期一年](<https://www.163.com/dy/article/LDOMGEVG05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-10 02:47

- [Billionaire investor Chamath Palihapitiya is betting Arizona will be the next AI data center hotspot](<https://techcrunch.com/2026/12/09/billionaire-investor-chamath-palihapitiya-is-betting-arizona-will-be-the-next-ai-data-center-hotspot/>)  
  Chamath Palihapitiya and Anita Verma-Lallian are betting hundreds of millions on Arizona becoming the next AI infrastruc  
  TechCrunch · 2026-12-10 00:30

- [TrendForce：2025 年全球零售 SSD 出货量同比下降 19%](<https://www.ithome.com/1/039/543.htm>)  
  IT之家 12 月 9 日消息，据 TrendForce 最新发布产业研究报告，2025 年全球零售客户端固态硬盘（SSD）出货量下滑，AI 服务器与数据中心基础设施需求激增，挤占 NAND Flash 厂商原本面向消费级产品的供应，…  
  IT之家 · 2026-12-09 23:12

- [罗福莉公开 MiMiMo 技术：7000 亿参数模型仅增加 0.74% 参数量，小米 MiMo-V3 开源前还有更多基础研究成果发布](<https://www.ithome.com/1/039/535.htm>)  
  IT之家 12 月 9 日消息，小米 MiMo 大模型负责人罗福莉今日发文，介绍了即将应用于 MiMo-V3 的全新 MiMiMo 技术。 该技术基于 HySparse2 架构，通过循环执行部分模型层，并让两次执行共享部分参数，在增加…  
  IT之家 · 2026-12-09 22:45

- [李飞飞的3D世界模型，要开源了](<https://36kr.com/p/4104915619120649?f=rss>)  
  智东西12月9日消息，今天凌晨，“AI教母”李飞飞创办的空间智能公司World Labs宣布将于2027年初开放世界模型Atlas的 代码和模型权重 ，并公布其 完整技术报告 。 Atlas是World Labs于今年9月发布的新一代世界模  
  36氪 · 2026-12-09 20:45

- [小鹏集团副总裁于涛回应 BIS 新规影响：目前图灵芯片的生产与供应链一切正常](<https://www.ithome.com/1/039/502.htm>)  
  IT之家 12 月 9 日消息，小鹏集团副总裁于涛（微博昵称 @托马斯电火车）今日发文回应了 BIS 新规对于小鹏的影响： 图灵 AI 芯片强大的端侧算力是 AI 大模型实现本地化部署 ，在复杂多变的物理世界场景中输出可靠决策的基石。…  
  IT之家 · 2026-12-09 20:30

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

- [单卡时薪118元，DeepSeek打开AI算力新想象](<https://www.tmtpost.com/8234374.html>)  
  华为昇腾通过实战验证，AI算力从性能比拼迈向价值竞争  
  钛媒体 · 2026-12-09 19:02

- [张一鸣2800亿重仓](<https://36kr.com/p/4104845424609025?f=rss>)  
  12月8日，字节跳动新一轮���织架构调整浮出水面。在保持业务线相对独立的同时，强调产品与技术驱动，推行产品与技术职能化，以适应技术变革的高速发展。 其中AI业务方面，由公司CEO梁汝波兼任大模型部门负责人，“创造力服务平台”负责人谭待向梁  
  36氪 · 2026-12-09 18:42

- [中国大模型内幕：200人掌控核心权力，清北天才徘徊在门外](<https://36kr.com/p/4104829715105544?f=rss>)  
  大模型从业者的薪资刻度，一度飙升到上亿。 去年，为了和全球顶级AI大厂抢人，某一线互联网大厂不惜开出上亿总包挖顶级一号位。后来，人们又发现，这种造富效应居然不分层级与年龄，字节Seed给实习生开出的日薪是8000元，换算成月薪可高达17万。  
  36氪 · 2026-12-09 18:39

- [Epana获得1.18亿美元A轮融资](<https://www.itjuzi.com/investevent/14709590>)  
  Epana是一家前沿免疫智能生物科技服务商，致力于为自身免疫与慢性炎症疾病开发具有治愈意图的 first-in-class 精准药物。公司核心引擎是多模态人类免疫基础模型 GAIA（Generative Atlas of Immune…  
  IT桔子 · 2026-12-09 18:30

- [媲美科技完成数千万元天使+轮融资，沐曦股份与孚腾资本领投](<https://www.pedaily.cn/first/199517.shtml>)  
  深圳媲美科技（Lychee AI）近日宣布完成数千万元天使 轮融资，由沐曦股份与孚腾资本领投。该公司为语音基础模型企业，围绕端侧语音交互推进三条技术线，多款语音产品已开展测试或实现本地运行，正探索与多家芯片厂商合作，目标验证语音模型在…  
  投资界 · 2026-12-09 17:16

- [Inco获得4500万美元种子轮融资](<https://www.itjuzi.com/investevent/14709568>)  
  Inco是一家AI 推理服务商，面向 agentic AI 工作负载，构建一套在真实生产流量上持续自我改进的推理栈：从 GPU 内核、模型量化、投机解码到集群级服务编排，由自主 agent 自动重建并调优，让每个新模型、新芯片在数天内…  
  IT桔子 · 2026-12-09 17:11

- [华为回应余承东不再直接负责AI大模型业务传闻](<https://www.163.com/dy/article/LDNHKQ560550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-12-09 16:03

- [中国具身智能需要直面房间里的大象](<https://36kr.com/p/4104459746182657?f=rss>)  
  今年9月，OpenAI的GPT-6 Astra展示了直接操控机器人的能力。 Anthropic发布Claude Fable 5.2之后也有类似动作。根据该公司公布的内部测试结果，这款模型在RoboDojo双臂机器人仿真评测中取得64.9%的  
  36氪 · 2026-12-09 12:06

- [刚刚，小扎放出最小模型，只花1%，编程反超自家旗舰](<https://36kr.com/p/4104368138520327?f=rss>)  
  在OpenRouter等平台匿名潜伏近五天、悄悄吞下3090亿Token后，神秘免费模型「Tinsel Alpha」，今天终于揭开了真身！ 这就是Meta刚刚官宣的Muse Ember 1.1。 作为Meta Muse家族里最小的多模态模型  
  36氪 · 2026-12-09 10:41

- [Mecka AI获得1.26亿美元C轮融资](<https://www.itjuzi.com/investevent/14709494>)  
  Mecka定位为机器人领域的数据与部署层。服务覆盖机器人集成、现场数据采集、模型后训练与持续运维。近日，Mecka AI获得1.26亿美元C轮融资，Lightspeed Venture Partners光速全球领投。  
  IT桔子 · 2026-12-09 09:57

- [存储芯片，到顶了？](<https://36kr.com/p/4104294196627208?f=rss>)  
  存储芯片市场可能正在迎来一个微妙的转折点。 过去一年，AI数据中心建设带动HBM、DRAM和NAND需求持续增长，存储芯片价格不断刷新高点，三星电子、SK海力士和美光也成为这一轮行情最大的受益者。随着AI服务器需求持续扩大，市场甚至开始相信  
  36氪 · 2026-12-09 09:48

- [From Anduril to OpenAI: Our Funding Tip Sheet](<https://www.theinformation.com/articles/anduril-openai-funding-tip-sheet>)  
  The Information · 2026-12-09 09:36

- [字节不再以APP为单位思考](<https://36kr.com/p/4103582203102724?f=rss>)  
  12月8日，字节跳动启动新一轮组织架构调整。在保持业务线相对独立的同时，抖音、TikTok、今日头条、番茄小说、红果短剧等信息平台的产品战略、研发和算法将进一步实行职能化管理，分别由支颖、梁宇明和刘作涛统筹。与此同时，梁汝波亲自兼任大模型部  
  36氪 · 2026-12-09 08:40

- [阿里发布新一代视频大模型HappyWan](<https://www.pedaily.cn/first/199370.shtml>)  
  12月8日，阿里巴巴发布新一代视频生成大模型HappyWan。该模型系阿里在Wan和HappyHorse基础上，集中人才、算力等核心资源，由ATH多模态生成实验室全新打造，模型架构全面升级。据介绍，该模型是全球首个可一次性生成45秒视…  
  投资界 · 2026-12-09 08:22

- [潞晨科技完成新一轮融资，投后估值71亿元](<https://www.itjuzi.com/investevent/14709486>)  
  潞晨科技（HPC-AI Tech）是一家 AI 基础设施公司，也是开源大模型训练框架 Colossal-AI 与高效基座模型 Open-Sora 的开发主体，致力于打造基于国产芯片的 AI 基础设施（模型工厂 + Token 工厂）。…  
  IT桔子 · 2026-12-08 18:26

- [君同未来完成天使+轮融资](<https://www.itjuzi.com/investevent/14709485>)  
  君同未来是一家人工智能数智安全服务提供商，着眼于人工智能自身存在的治理与合规挑战，关注如何检测智能模型的安全性、可靠性和隐私性等问题并提供全面的模型防御增强方案。君同当前服务全面覆盖生成式大语言模型以及图像、视频、语音、文本、表格等多…  
  IT桔子 · 2026-12-08 17:26

- [Panthalassa获得2.5亿美元B轮融资](<https://www.itjuzi.com/investevent/14709478>)  
  Panthalassa是一家海浪动力浮式数据中心运营商，主要利用海洋波浪能为浮动人工智能数据中心供电，该公司的系统核心是85米高的浮动发电平台，该平台利用波浪的上下运动驱动内部涡轮机发电，电力直接在船上用于运行AI推理模型，计算结果通…  
  IT桔子 · 2026-12-08 17:17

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页
