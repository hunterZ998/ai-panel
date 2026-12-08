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

## 相关资讯 · 147 条

- [重估GPU耐用性，OpenAI CFO：算力短缺正让GPU融资演变为一种成熟的资产类别](<https://www.163.com/dy/article/LDM4NLOU05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-09 03:05

- [400 吨变压器卡在桥梁承重：亚马逊 AI 数据中心建设被卡脖子，美国电力变压器平均交货周期约 128 周](<https://www.ithome.com/1/038/944.htm>)  
  北京时间 12 月 8 日消息，美国印第安纳州霍巴特一处亚马逊数据中心需要五台变压器，为配套变电站供电。但每趟运输的车辆和设备总重约 80 万磅，合 400 美制短吨、约 363 吨，是美国一辆合法卡车 8 万磅总重上限的十倍。州交通…  
  IT之家 · 2026-12-08 23:32

- [日本目标到 2035 财年建成 20GW AI 数据中心，将积极确保电力供给](<https://www.ithome.com/1/038/936.htm>)  
  IT之家 12 月 8 日消息，日本内阁当地时间今日举行第 11 次日本成长战略会议。日本经济产业大臣赤泽亮正在会上表示， 该国计划到 2031 财年建成 10GW 规模 AI 数据中心 ， 并到 2035 财年翻倍规模 。 为达成这…  
  IT之家 · 2026-12-08 22:54

- [IT之家对话 AMD 高管蒂库：云端 AI 算力不是唯一答案，本地能分担四成 Token，本地跑大模型拼的不只是带宽](<https://www.ithome.com/1/038/899.htm>)  
  IT之家 12 月 8 日现场消息，AMD 客户端业务高级副总裁兼总经理 Rahul Tikoo（拉胡尔 · 蒂库）12 月 3 日在北京接受IT之家等媒体采访，谈到 AI 算力端云协同相关话题。 拉胡尔 · 蒂库表示，进入到智能体…  
  IT之家 · 2026-12-08 21:10

- [贝索斯、英伟达、OpenAI同时出现在了一张股东名单上](<https://36kr.com/p/4103516814301065?f=rss>)  
  12月7日，蓝色起源宣布完成超100亿美元A轮融资，投后估值超过1400亿美元，由Coatue和贝索斯共同领投，亚马逊、英伟达、OpenAI同时出现在股东名单里。这是蓝色起源自2000年成立以来，第一次把股权让给外部投资者。 一家26岁的公  
  36氪 · 2026-12-08 20:18

- [元任务开源决策模型：让AI拿不准的判断交给人](<https://36kr.com/p/4095021056000772?f=rss>)  
  一份给客户的答复已经写好，接下来能不能发？大模型可以起草答复，但到了放行这一步，企业既要知道答复是否符合要求，也要知道模型对这个判断有几分把握。同样是“符合要求”，模型可能十拿九稳，也可能只比“不符合”多一点把握。只看这四个字，接手的人无从  
  36氪 · 2026-12-08 20:10

- [AI基建狂潮背后，电气企业闷声发财](<https://36kr.com/p/4103473722312200?f=rss>)  
  智东西12月8日报道，近年来，AI数据中心建设不断提速，一批原本站在聚光灯外的 传统电气设备企业，正在闷声发大财。 变压器、UPS、配电系统、柴油发电机，如今成了AI数据中心建设的抢手货。 GPU服务器集群越建越大，对电力供应和配电能力的要  
  36氪 · 2026-12-08 19:38

- [突发！字节组织调整，整合抖音红果短剧等；梁汝波兼任大模型负责人](<https://www.163.com/tech/article/LDLB5RF600099F4I.html>)  
  网易科技 · 2026-12-08 19:31

- [字节跳动宣布组织架构调整：CEO 梁汝波兼任大模型负责人，推动产品与技术职能化以适应 AI 快速发展带来的挑战](<https://www.ithome.com/1/038/841.htm>)  
  IT之家 12 月 8 日消息，字节跳动今日宣布进行新一轮组织架构调整。本轮调整在保持业务线相对独立的同时，进一步加强产品与技术驱动，推动产品与技术职能化，以适应 AI 技术快速发展带来的挑战。 此次调整涉及信息平台和 AI 两大业务…  
  IT之家 · 2026-12-08 19:27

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

- [大模型2026，谁在领跑谁在陪跑](<https://www.tmtpost.com/8233037.html>)  
  轮番领先成常态。  
  钛媒体 · 2026-12-08 17:51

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

- [占全球六成，我国变压器产能全球第一](<https://36kr.com/newsflashes/4103235476473352?f=rss>)  
  中国电力企业联合会最新数据显示，今年以来，依托完整的产业体系、产品解决方案和科技创新能力，中国电力装备出口结构持续优化，高端产品出海步伐加快。今年，随着全球AI算力需求爆发、数据中心建设提速，“变压器”这个传统电力设备成了“香饽饽”。数据显  
  36氪 · 2026-12-08 15:06

- [PH今日热榜 \| 2026-12-08](<https://decohack.com/producthunt-daily-2026-12-08/>)  
  Featurebase：将所有面向客户的工具集中在一个地方；Human Context MCP：来自Socialprofiler的每个联系人的洞察与破冰技巧。；Gemini 4 Live &amp; Live Translate：更快的实时语…  
  Product Hunt 中文 · DecoHack · 2026-12-08 15:00

- [机构：GPU与ASIC加速竞逐，AI芯片液冷渗透率将逾60%](<https://36kr.com/newsflashes/4103176982775561?f=rss>)  
  36氪获悉，根据TrendForce集邦咨询最新分析，尽管2026年末市场出现一些变化，但是考虑到云端服务供应商（CSP）等对于Agentic AI、大语言模型训练及AI推理等需求仍有一定支撑，估计2027年全球AI芯片出货量可望维持双位数  
  36氪 · 2026-12-08 14:07

- [GPT-6.3和Sonnet 5.6双双偷跑！基模狂卷停不下来了](<https://www.163.com/dy/article/LDKO1S6F0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-12-08 13:58

- [CoreWeave获得30亿美元战略投资](<https://www.itjuzi.com/investevent/14709396>)  
  CoreWeave是一家专注于GPU工作负载的云基础设施提供商。传统的服务提供商并没有为AI/ML、娱乐和生命科学等领域的算力而设计。由于其专业化，CoreWeave声称其服务的速度比传统云厂商快达35倍，成本低80%。近日，Core…  
  IT桔子 · 2026-12-08 13:30

- [Base Labs 在 NeurIPS 2026 展示三篇论文：KV cache 压缩、视觉适配器与持续学习](<https://labs.baseten.co/articles/base-labs-at-neurips-2026>)  
  Base Labs 在 NeurIPS 2026 展示三篇论文。第一篇将两模块 Perceiver 精简为单层单头注意力写入器 Fast Diamond，在 Qwen3-4B 上以每文档 0.05 秒达到 92.5% MCQ 准确率（全上下文 98.3%，Cartridges 80.6%）。  
  Baseten Base Labs：模型研究 · 2026-12-08 13:07

- [Latent Space AINews：NeurIPS 2026 现场报告与 2026 年度百篇论文盘点](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)  
  Latent Space 发布 NeurIPS 2026 现场报告与年度论文盘点。本届会议在悉尼举行，主赛道投稿 30,709 篇，同比增长 42%。作者结合与 alphaXiv 的对谈，给出四位嘉宾各自的年度推荐论文，包括《Finetuning with Sampling》《LeJEPA》《Recursive Language Models》以及小米 MiMo-V2.6 的强化学习训练曲线观察。报告归纳本届 NeurIPS 研究风向重新回到模型构建与训练，扩散架构、预训练与中期训练、可解释性、持续学习、循环 Tr…  
  Latent Space（RSS） · 2026-12-08 12:26

- [阿里视频大模型HappyWan发布：45秒，一次成片，720p价格低至0.6元/秒](<https://www.163.com/tech/article/LDKAS2TB00098IEO.html>)  
  网易科技 · 2026-12-08 10:07

- [微软发布 Sico-GUI 本地安卓操作模型，基于阿里 Qwen3.5 开发](<https://www.ithome.com/1/038/385.htm>)  
  微软 12 月 5 日发布 Sico-GUI 本地 AI 模型，可截屏识别界面并根据指令点击、滑动、输入，替用户操作安卓应用，共 8 亿、20 亿、40 亿、90 亿四种参数规格，基于阿里 Qwen3.5 而非自家 Phi Silica 或 MAI 系列。  
  IT之家·人工智能 · 2026-12-08 10:05

- [阿里巴巴正式发布新一代视频生成大模型HappyWan](<https://www.jiemian.com/article/15419038.html>)  
  阿里巴巴新一代视频生成大模型HappyWan正式发布。HappyWan在生成时长、全能参考、画面质感、多语言适配以及精准编辑等维度全面升级，可单次直出45秒视频，支持70组全模态参考，覆盖数十种语言与方言，支持时间戳精准编辑。  
  IT桔子 · 2026-12-08 09:37

- [Workflow SDK 新增实验性限流 API experimental\_rateLimit\(\)](<https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits>)  
  Workflow SDK 在 5.8.0 及以上版本中新增实验性 API experimental\_rateLimit\(\)，让同一项目和环境下的所有运行共享同一个 key 的调用配额，避免上千次运行同时触发。调用可限制模型或 API 调用频率，例如 key 设为 "openai"、limit 60、period "1m" 即每分钟最多 60 次；需要等待的调用会挂起运行且不消耗算力。  
  Vercel AI 动态 · 2026-12-08 09:00

- [8点1氪丨优衣库回应VOGUE穿搭挑战争议；袁记云饺在港交所挂牌上市；全球亿万富豪人数首次突破3000人](<https://36kr.com/p/4102817147684361?f=rss>)  
  今日热点导览 特斯拉与SpaceX宣布终止潜在合并谈判 LG电子将在CES2027前推出AI电视 Claude多个模型出现错误率上升，Anthropic：正在调查 比特币暴涨超8%，近18万人爆仓 英伟达GPU出现安全漏洞，数据中心遭黑客入  
  36氪 · 2026-12-08 08:01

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
