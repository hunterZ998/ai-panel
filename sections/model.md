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

## 相关资讯 · 181 条

- [Meta最小模型斩杀GPT-6 Luna！比DeepSeek更便宜，网友直呼能打](<https://www.163.com/dy/article/LDN4QQAT051180F7.html>)  
  网易科技频道 · 网易号 · 2026-12-09 12:20

- [字节组织调整：梁汝波亲抓大模型，多位高管换位](<https://www.163.com/dy/article/LDN4QQEQ051180F7.html>)  
  网易科技频道 · 网易号 · 2026-12-09 12:19

- [中国具身智能需要直面房间里的大象](<https://36kr.com/p/4104459746182657?f=rss>)  
  今年9月，OpenAI的GPT-6 Astra展示了直接操控机器人的能力。 Anthropic发布Claude Fable 5.2之后也有类似动作。根据该公司公布的内部测试结果，这款模型在RoboDojo双臂机器人仿真评测中取得64.9%的  
  36氪 · 2026-12-09 12:06

- [蚂蚁百灵开源决策与信息抽取模型 LingDT-Decision-Fast-1.0，支持二元判断、单选、评分和原生信息抽取](<https://www.ithome.com/1/039/096.htm>)  
  IT之家 12 月 9 日消息，蚂蚁百灵大模型宣布，近日，蚂蚁数科基于百灵 Ling-3.0-tiny 进行后训练，正式推出决策与信息抽取模型 LingDT-Decision-Fast-1.0，目前模型已经开源，并上线到 Openro…  
  IT之家 · 2026-12-09 11:44

- [Edge AI Daily 早报（12月9日）](<https://www.tmtpost.com/8233620.html>)  
  前沿模型安全治理从内容审核转向能力设限：Anthropic封堵Claude破解加密捷径，微软呼吁管控高风险私有AI。算力合规进入刑事与追踪阶段，英伟达GPU转售案将出口管制延伸至服务器整机与最终部署地。谷歌推Nano Banana 3…  
  钛媒体 · 2026-12-09 11:34

- [消息称余承东已不再直接负责华为 AI 大模型业务，盘古大模型重回 2012 实验室](<https://www.ithome.com/1/039/076.htm>)  
  IT之家 12 月 9 日消息，据“创智记”公众号消息，从多位内部人士处了解，今年 10 月左右，华为常务董事、产品投资评审委员会主任、终端 BG 董事长 余承东已不再直接负责华为 AI 大模型业务，盘古大模型重回 2012 实验室…  
  IT之家 · 2026-12-09 11:19

- [刚刚，小扎放出最小模型，只花1%，编程反超自家旗舰](<https://36kr.com/p/4104368138520327?f=rss>)  
  在OpenRouter等平台匿名潜伏近五天、悄悄吞下3090亿Token后，神秘免费模型「Tinsel Alpha」，今天终于揭开了真身！ 这就是Meta刚刚官宣的Muse Ember 1.1。 作为Meta Muse家族里最小的多模态模型  
  36氪 · 2026-12-09 10:41

- [梁汝波亲自直管大模型，字节跳动为何大改组织架构](<https://www.tmtpost.com/8233786.html>)  
  从这封全员信来看，职能化是手段，提升“计算换智能”的效率是目的，“勇攀高峰”是目标。  
  钛媒体 · 2026-12-09 10:24

- [Mecka AI获得1.26亿美元C轮融资](<https://www.itjuzi.com/investevent/14709494>)  
  Mecka定位为机器人领域的数据与部署层。服务覆盖机器人集成、现场数据采集、模型后训练与持续运维。近日，Mecka AI获得1.26亿美元C轮融资，Lightspeed Venture Partners光速全球领投。  
  IT桔子 · 2026-12-09 09:57

- [存储芯片，到顶了？](<https://36kr.com/p/4104294196627208?f=rss>)  
  存储芯片市场可能正在迎来一个微妙的转折点。 过去一年，AI数据中心建设带动HBM、DRAM和NAND需求持续增长，存储芯片价格不断刷新高点，三星电子、SK海力士和美光也成为这一轮行情最大的受益者。随着AI服务器需求持续扩大，市场甚至开始相信  
  36氪 · 2026-12-09 09:48

- [From Anduril to OpenAI: Our Funding Tip Sheet](<https://www.theinformation.com/articles/anduril-openai-funding-tip-sheet>)  
  The Information · 2026-12-09 09:36

- [小米 18 将搭载徕卡“双 2 亿”大底超清主摄 + 潜望长焦，还有传奇一瞬大模型影像](<https://www.ithome.com/1/038/989.htm>)  
  IT之家 12 月 9 日消息，小米手机今天继续预热小米 18 标准版，这次带来了介绍了新机的影像方面配置：“徕卡双 2 亿”加持， 徕卡 2 亿像素大底超清主摄、 徕卡 2 亿像素大底潜望长焦 ，软件层面则支持传奇一瞬影像大模型，号…  
  IT之家 · 2026-12-09 09:14

- [0.3.20 版 Magnitude 发布：本地提速阿里 Qwen4 模型近 3 倍，RTX 5090 每秒生成 710 个 AI 词元](<https://www.ithome.com/1/038/982.htm>)  
  IT之家 12 月 9 日消息，开发者 Tom Greenwald 昨日（12 月 8 日）在 X 平台发布推文，介绍了 0.3.20 版本开源本地推理引擎 Magnitude， 可以在 RTX 5090 等消费级英伟达显卡上， 把阿…  
  IT之家 · 2026-12-09 08:56

- [字节不再以APP为单位思考](<https://36kr.com/p/4103582203102724?f=rss>)  
  12月8日，字节跳动启动新一轮组织架构调整。在保持业务线相对独立的同时，抖音、TikTok、今日头条、番茄小说、红果短剧等信息平台的产品战略、研发和算法将进一步实行职能化管理，分别由支颖、梁宇明和刘作涛统筹。与此同时，梁汝波亲自兼任大模型部  
  36氪 · 2026-12-09 08:40

- [阿里发布新一代视频大模型HappyWan](<https://www.pedaily.cn/first/199370.shtml>)  
  12月8日，阿里巴巴发布新一代视频生成大模型HappyWan。该模型系阿里在Wan和HappyHorse基础上，集中人才、算力等核心资源，由ATH多模态生成实验室全新打造，模型架构全面升级。据介绍，该模型是全球首个可一次性生成45秒视…  
  投资界 · 2026-12-09 08:22

- [贝索斯、英伟达、OpenAI同时出现在了一张股东名单上](<https://36kr.com/p/4103516814301065?f=rss>)  
  12月7日，蓝色起源宣布完成超100亿美元A轮融资，投后估值超过1400亿美元，由Coatue和贝索斯共同领投，亚马逊、英伟达、OpenAI同时出现在股东名单里。这是蓝色起源自2000年成立以来，第一次把股权让给外部投资者。 一家26岁的公  
  36氪 · 2026-12-08 20:18

- [元任务开源决策模型：让AI拿不准的判断交给人](<https://36kr.com/p/4095021056000772?f=rss>)  
  一份给客户的答复已经写好，接下来能不能发？大模型可以起草答复，但到了放行这一步，企业既要知道答复是否符合要求，也要知道模型对这个判断有几分把握。同样是“符合要求”，模型可能十拿九稳，也可能只比“不符合”多一点把握。只看这四个字，接手的人无从  
  36氪 · 2026-12-08 20:10

- [AI基建狂潮背后，电气企业闷声发财](<https://36kr.com/p/4103473722312200?f=rss>)  
  智东西12月8日报道，近年来，AI数据中心建设不断提速，一批原本站在聚光灯外的 传统电气设备企业，正在闷声发大财。 变压器、UPS、配电系统、柴油发电机，如今成了AI数据中心建设的抢手货。 GPU服务器集群越建越大，对电力供应和配电能力的要  
  36氪 · 2026-12-08 19:38

- [大模型2026，谁在领跑谁在陪跑](<https://36kr.com/p/4103375617082883?f=rss>)  
  大模型，从来不缺关注度。 生成式AI革命以来，大模型进入了军备竞赛，被外界戏称为百模大战，这场大战也延续到2026年。 这一年，陆续有玩家拿到了“大结果”。 智谱和MiniMax双双成功上市，斩获资本市场“中国大模型双雄”的称号；豆包大模型  
  36氪 · 2026-12-08 19:10

- [全线翻红，大科技疯狂回血](<https://36kr.com/p/4103429119002112?f=rss>)  
  今天的A股，开盘还带着隔夜美股下跌的余悸。 按过去的惯性，A股，特别是AI算力链，本该低开低走。 但剧本没有按惯性写。 A股各大指数，仅仅是开盘时蹲了一下，后面很快就高走，临近午盘，科创50从跌2%的位置直线拉升，午盘前五分钟狂拉1.56%  
  36氪 · 2026-12-08 18:38

- [潞晨科技完成新一轮融资，投后估值71亿元](<https://www.itjuzi.com/investevent/14709486>)  
  潞晨科技（HPC-AI Tech）是一家 AI 基础设施公司，也是开源大模型训练框架 Colossal-AI 与高效基座模型 Open-Sora 的开发主体，致力于打造基于国产芯片的 AI 基础设施（模型工厂 + Token 工厂）。…  
  IT桔子 · 2026-12-08 18:26

- [阿里HappyWan45秒的胜利，和视频模型算不过来的账](<https://36kr.com/p/4103348203952009?f=rss>)  
  阿里HappyWan把单次生成推到45秒，但Sora没能跨过的那道坎还在。 12月8日凌晨，阿里巴巴发布了新一代视频生成大模型HappyWan，号称全球首个45秒。 公开的价格是480P每秒0.3元，720P0.6元，1080P1.2元。也  
  36氪 · 2026-12-08 18:14

- [OmAI正式发布面向物理AI的VLX-Decide决策模型，构建完整端侧通用大脑底座](<https://36kr.com/p/4102975629903368?f=rss>)  
  当前，AI的演进正从内容生成与理解，大步迈向结构化的判断与任务决策。 而在真实的物理世界中，环境连续动态且算力资源受限，它不会因为模型正在推理而停止变化。机器人、无人机等智能设备面临的判断窗口往往只有几百毫秒，这让AI不仅要“看懂”环境，更  
  36氪 · 2026-12-08 17:30

- [君同未来完成天使+轮融资](<https://www.itjuzi.com/investevent/14709485>)  
  君同未来是一家人工智能数智安全服务提供商，着眼于人工智能自身存在的治理与合规挑战，关注如何检测智能模型的安全性、可靠性和隐私性等问题并提供全面的模型防御增强方案。君同当前服务全面覆盖生成式大语言模型以及图像、视频、语音、文本、表格等多…  
  IT桔子 · 2026-12-08 17:26

- [Panthalassa获得2.5亿美元B轮融资](<https://www.itjuzi.com/investevent/14709478>)  
  Panthalassa是一家海浪动力浮式数据中心运营商，主要利用海洋波浪能为浮动人工智能数据中心供电，该公司的系统核心是85米高的浮动发电平台，该平台利用波浪的上下运动驱动内部涡轮机发电，电力直接在船上用于运行AI推理模型，计算结果通…  
  IT桔子 · 2026-12-08 17:17

- [Datology AI获得1亿美元B轮融资](<https://www.itjuzi.com/investevent/14709472>)  
  Datology AI是一家AI大模型训练服务商，通过自动化和算法驱动的方法来整理训练数据，从而减少低准确性和耗费时间的人工决策。公司提供了自动管理数据集所需的工具，这些数据集用于训练ChatGPT和Google的Gemini等大型语…  
  IT桔子 · 2026-12-08 16:35

- [Perplexity builds and secures AI search with Codex and Daybreak](<https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex>)  
  See how Perplexity users complete complex tasks with GPT-6 Astra and GPT-6 Sol, while its engineers build software wi…  
  OpenAI · 2026-12-08 16:00

- [PH今日热榜 \| 2026-12-08](<https://decohack.com/producthunt-daily-2026-12-08/>)  
  Featurebase：将所有面向客户的工具集中在一个地方；Human Context MCP：来自Socialprofiler的每个联系人的洞察与破冰技巧。；Gemini 4 Live &amp; Live Translate：更快的实时语…  
  Product Hunt 中文 · DecoHack · 2026-12-08 15:00

- [CoreWeave获得30亿美元战略投资](<https://www.itjuzi.com/investevent/14709396>)  
  CoreWeave是一家专注于GPU工作负载的云基础设施提供商。传统的服务提供商并没有为AI/ML、娱乐和生命科学等领域的算力而设计。由于其专业化，CoreWeave声称其服务的速度比传统云厂商快达35倍，成本低80%。近日，Core…  
  IT桔子 · 2026-12-08 13:30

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
