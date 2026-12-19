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

## 相关资讯 · 77 条

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [绷，GPT-6.3 Astra学会汽修了，听声就能修。。。](<https://www.163.com/dy/article/LEI4LBKR0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-12-19 23:56

- [OpenAI GPT-6.3 Astra 学会汽修了，听声就能修](<https://www.ithome.com/1/044/632.htm>)  
  12 月 19 日消息，万万没想到， 程序员还没来得及转行学汽修，AI 已经先学会了。 爽玩 GPT-6.3 Astra 的过程中，有海外网友把一段汽车异响录音扔给了它。仅凭汽车发出的异响，GPT-6.3 Astra 就判断出故障源于…  
  IT之家 · 2026-12-19 23:40

- [旧基准因漏洞退役：OpenAI GPT-6.3 Astra 仍能够以逾 5 倍估值优势领跑 Vending-Bench 3，赚钱能力远超 Claude Fable 5.2](<https://www.ithome.com/1/044/589.htm>)  
  IT之家 12 月 19 日消息，人工智能研究机构 Andon Labs 今日宣布推出新一代 AI 商业经营评测基准 Vending-Bench 3，用于评估 AI 智能体经营企业的能力。 OpenAI 的 GPT-6.3 Astra…  
  IT之家 · 2026-12-19 19:01

- [摩根士丹利：Anthropic 约 76% 算力用于训练、研发等，为其提供算力的谷歌仅 40%](<https://www.ithome.com/1/044/588.htm>)  
  IT之家 12 月 19 日消息，摩根士丹利分析师布莱恩 · 诺瓦克（Brian Nowak）及其团队在研报中表示，按 2026 年底预测口径， Anthropic 将其 76% 的算力投入到模型训练、研发及内部使用中 ；相比之下，M…  
  IT之家 · 2026-12-19 18:59

- [韩国公布 AI for All 上线三天数据：日均用户 203.3 万，三家企业瓜分 1700 亿韩元 GPU 补贴](<https://www.ithome.com/1/044/536.htm>)  
  IT之家 12 月 19 日消息，据首尔经济日报报道，韩国科学技术信息通信部 12 月 19 日表示，政府联合 SK 电讯、KT、Kakao 牵头三大财团共建的公共 AI 服务“AI for All”（“全民 AI”），自 12 月…  
  IT之家 · 2026-12-19 17:21

- [具身公司的城墙会被大模型“冲垮”吗？](<https://www.tmtpost.com/8246190.html>)  
  具身智能提前开始“大逃杀”？  
  钛媒体 · 2026-12-19 17:20

- [【数智周报】 中科曙光发布新一代旗舰超节点；DeepSeek发布V4.1-Flash-1214；豆包发布世界模型 Seed-World1.0 Preview；](<https://www.tmtpost.com/8246516.html>)  
  （12月14日\~12月20日）千问办公“应用”上线，首批上架20款SaaS软件；Anthropic为数据中心出租方分担利息；Meta计划于2027年上半年推出其Muse助手的企业版  
  钛媒体 · 2026-12-19 15:25

- [腾讯WorkBuddy内置模型已接入Qwen4-Max](<https://36kr.com/newsflashes/4118772085903360?f=rss>)  
  36氪获悉，腾讯WorkBuddy内置模型宣布已接入Qwen4-Max。Qwen4-Max是最新一代千问大模型，基于Qwen4全新结构，拥有2.4万亿参数，具备原生视觉能力，支持百万token上下文窗口。腾讯WorkBuddy方面表示，因资  
  36氪 · 2026-12-19 14:31

- [Oracle-OpenAI Data Center Gas Pipeline Delayed for Three Months](<https://www.bloomberg.com/news/articles/2026-12-18/oracle-openai-data-center-gas-pipeline-delayed-for-three-months>)  
  Bloomberg · 2026-12-19 07:05

- [Anthropic wants to pace AI development. Wall Street is betting on acceleration.](<https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/>)  
  Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers p  
  TechCrunch · 2026-12-19 04:48

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Google 发布轻量模型 Gemini Helium，将取代 Gemini 4 Hydrogen](<https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/>)  
  Google 发布轻量模型 Gemini Helium，将逐步取代一个月前推出的 Gemini 4 Hydrogen，价格保持不变。  
  Ars Technica：AI（RSS） · 2026-12-19 00:33

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [Together AI 讲解多集群微调数据面的工程实践](<https://www.together.ai/blog/multi-cluster-fine-tuning>)  
  Together AI 分享了其微调数据面的多集群架构：通过注册表加 ArgoCD 让约 30 个组件按集群自动安装，新增集群只需一条配置。集群按队列中未放置的任务而非 GPU 利用率扩缩容，约 10 分钟的冷启动对 4 小时到数天的微调任务影响有限，但实时推理服务无法接受。  
  Together AI 研究与产品博客（RSS） · 2026-12-18 08:00

- [Google Research 提出 Model Specializer：让领域专家自主定制基础模型](<https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/>)  
  Google Research 在新论文中提出 Model Specializer，一个帮助领域专家定制基础模型的自主智能体系统，可自动完成数据校验、SFT 与 APO 路由等流程。  
  Google Research：Blog（网页） · 2026-12-18 08:00

- [Google 分享 Gemma 4 的 RL 微调方案：减少思考 token、提升 SQL 代理效率](<https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/>)  
  Google 分享基于 Tunix 与 Cloud TPU v6e 的 Gemma 4 31B 端到端 RL 微调方案，用于优化 BigQuery Conversational Analytics 多轮 SQL 代理的推理效率。  
  Google Developers Blog（RSS） · 2026-12-18 00:00

- [从 TensorFlow Lite 升级到 LiteRT：更快、更小、能力更强的应用](<https://developers.googleblog.com/upgrading-from-tensorflow-lite-to-litert-for-faster-smaller-more-capable-apps/>)  
  Google 介绍如何从 TensorFlow Lite 迁移到 LiteRT：多数 .tflite 模型无需改动即可运行，CompiledModel API 的 GPU 推理在测试中比旧版 GPU delegate 快约 1.4 倍，并支持多厂商 NPU。  
  Google Developers Blog（RSS） · 2026-12-18 00:00

- [Google 发布 Gemini Helium，Intelligence Index 得分追平 Claude Opus 5.5，单任务成本约其三分之一](<https://artificialanalysis.ai/articles/gemini-helium>)  
  Google DeepMind 发布 Gemini Helium，作为 Gemini 4 Hydrogen 的继任者。  
  Artificial Analysis 完整文章（网页） · 2026-12-18 00:00

- [Goodfire 与 Mayo Clinic 提出 CIFT：让放射学模型忽略临床混杂因素](<https://www.goodfire.com/research/concept-invariance-radiology>)  
  Goodfire Research 与 Mayo Clinic 提出概念不变微调方法 CIFT，在模型内部定位临床混杂因素的表征方向，并惩罚预测对该方向的依赖，而非直接抹除表征。在 MIMIC-CXR 的 181 个混杂任务上，CIFT 使违背医院常规模式的病例准确率中位数提升 10.5 个百分点，180 个任务得到改善，并已在 MAIRA-2 和 CheXOne 两个多模态报告生成模型上验证。  
  Goodfire Research（网页） · 2026-12-18 00:00

- [NVIDIA Dynamo 1.8.0 新增 sidecar 部署选项，推理引擎可独立容器运行](<https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/>)  
  NVIDIA Dynamo 1.8.0 新增 sidecar 部署选项，让 vLLM、SGLang 或 TensorRT-LLM 推理引擎无需修改即可在独立容器中运行，并通过版本化 gRPC 接口与 Dynamo 通信。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-18 00:00

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [Anthropic’s Rally and OpenAI’s IPO Timing](<https://www.theinformation.com/articles/anthropics-rally-openais-ipo-timing>)  
  The Information · 2026-12-17 09:01

- [Anthropic to Help TeraWulf Pay for Interest on Data Center-Related Bonds](<https://www.theinformation.com/briefings/anthropic-help-terawulf-pay-interest-data-center-related-bonds>)  
  The Information · 2026-12-17 07:15

- [Dynamic Weird Machine Programming](<https://openai.com/index/dynamic-weird-machine-programming>)  
  OpenAI used GPT-6 Cyber and dynamic weird machine programming to assess an NGINX HTTP/2 vulnerability. Some flaws may…  
  OpenAI · 2026-12-16 02:00

- [How Gemini 4 is helping scientists accelerate their research](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/>)  
  See how Gemini 4 and Google Antigravity are accelerating discovery across quantum physics, protein biology, and scien…  
  Google AI · 2026-12-16 01:30

- [DeepSeek-V4.1-Flash-1214](<https://www.producthunt.com/products/deepseek>)  
  Open-weight 1M-context model with parallel tool execution  
  Product Hunt · English · 2026-12-14 20:34

- [PH今日热榜 \| 2026-12-13](<https://decohack.com/producthunt-daily-2026-12-13/>)  
  Weaver：您主动的人工智能助手，用于处理电子邮件和消息。；GPT-6.3 Astra：OpenAI的新旗舰产品，能够看、听，并且长时间工作。；Tabifai：人工智能可以构建和修复你的网页抓取工具。  
  Product Hunt 中文 · DecoHack · 2026-12-13 15:00

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
