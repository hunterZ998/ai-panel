# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页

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

## 相关资讯 · 127 条

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [美国新泽西州居民起诉微软等公司，指控AI数据中心严重扰民](<https://www.163.com/dy/article/LDE1QTSA0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-05 23:34

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民](<https://www.ithome.com/1/037/556.htm>)  
  IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪音导致孩子无法入睡、房屋震颤，并影响居民健康。 根据起诉书，居民们表示， 60 多台燃气发…  
  IT之家 · 2026-12-05 23:15

- [Odyssey CEO Oliver Cameron 谈世界模型驱动机器人与物理智能](<https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation>)  
  The Verge Decoder 在 AWS re:Invent 现场访谈 Odyssey CEO Oliver Cameron。他认为自动驾驶和机器人传统窄模型路线存在局限，用海量视频训练的世界模型可成为通用物理智能，放入任意载体控制真实设备。他介绍了世界模型与语言模型在训练数据和架构上的差异、物理AI数据市场的发展，以及模型安全与落地时间等判断。  
  The Verge：AI（RSS） · 2026-12-05 23:00

- [Anthropic 首次公开预训练损失曲线，提醒勿单独用它衡量模型能力](<https://the-decoder.com/rival-ai-labs-anthropic-and-openai-are-working-together-to-figure-out-when-new-models-become-too-powerful-too-fast/>)  
  Anthropic 继 OpenAI 之后首次公开其内部预训练损失曲线，由联合创始人兼首席科学家 Jared Kaplan 在博客文章中发布，两家实验室正讨论为越来越强大的 AI 模型设定共同限制。该指标衡量模型对预训练中未见过的代码的下一个 token 的预测能力，Anthropic 同时警告不要仅用这一指标衡量进展。  
  The Decoder：AI News（RSS） · 2026-12-05 21:32

- [消息称阶跃星辰与多名前员工对簿公堂，涉期权回购纠纷](<https://www.ithome.com/1/037/537.htm>)  
  IT之家 12 月 5 日消息，据财新报道，大模型公司阶跃星辰和其离职员工的股权回购谈判破裂，双方对簿公堂。 近期，四名阶跃星辰离职员工透露， 已有至少 10 名前员工在北京和上海发起对阶跃星辰授予期权的相关诉讼 。 报道称，其中多位…  
  IT之家 · 2026-12-05 20:35

- [Epic CEO 斯威尼盛赞谷歌 Gemini 4 Neon：自己需要反过来追赶 AI](<https://www.ithome.com/1/037/535.htm>)  
  IT之家 12 月 5 日消息，Epic Games 创始人兼 CEO 蒂姆 · 斯威尼（Tim Sweeney）在 X 上发文称，谷歌 Gemini Neon 模型“极其智能”。 斯威尼表示，在使用该模型研究复杂数学问题时，AI 已…  
  IT之家 · 2026-12-05 20:18

- [OpenAI GPT-6 Astra 与 GPT-6.2 Astra 在 AISI Zero Energy 模拟网络测试中无人介入攻破目标](<https://the-decoder.com/openais-latest-ai-models-can-now-break-into-a-complex-simulated-network-without-any-human-help/>)  
  英国 AISI 与 NCSC 建造的 Zero Energy 模拟网络测试中，OpenAI GPT-6.2 Astra 在全部 12 次运行中攻破网络，平均成本 $168 每次，GPT-6 Astra 完成 11 次全部成功，平均 $429，旧版 GPT-5.6 Sol 全部失败。  
  The Decoder：AI News（RSS） · 2026-12-05 18:29

- [中国电信高管回应大模型生成“鹈鹕骑车”视频翻车：生成 3D 动画的稳定性确实存在一定问题，非常重视用户意见](<https://www.ithome.com/1/037/475.htm>)  
  IT之家 12 月 5 日消息，在 2026 数智科技生态大会上，中电信人工智能科技有限公司（中国电信旗下公司）总经理何忠江回应了自研大模型 Xing4.1-Preview 生成“鹈鹕骑车”视频翻车一事，称非常重视每一个用户提的意见。…  
  IT之家 · 2026-12-05 16:09

- [大模型越强，机器人的“大脑”越不值钱](<https://www.tmtpost.com/8229539.html>)  
  具身智能进入“大脑贬值，身体升值”的时代  
  钛媒体 · 2026-12-05 16:01

- [MiniMax M4 获 Artificial Analysis 智能指数 47 分，M4.1 已在研发中](<https://www.ithome.com/1/037/451.htm>)  
  IT之家转述 MiniMax 开发者关系负责人 Ryan Lee 与 Artificial Analysis 的信息：MiniMax M4 在 Artificial Analysis Intelligence Index 得 47 分。  
  IT之家·人工智能 · 2026-12-05 15:28

- [OpenAI被困在增长里](<https://36kr.com/p/4098980176074629?f=rss>)  
  短短三天，OpenAI接连传出三个坏消息。 据多家外媒报道，OpenAI今年预计将消耗450亿美元的现金，超出年初预期80%；最新一轮融资的目标金额从300亿美元下调至200亿美元，融资仍然受阻；截至11月底，OpenAI的年化营收仍然停留  
  36氪 · 2026-12-05 15:19

- [Anthropic 称今年多数 Claude 模型训练算力低于 10²⁶ FLOPs，能力提升更依赖算法改进](<https://www.ithome.com/1/037/448.htm>)  
  Anthropic 联合创始人 Sam McCandlish 于 12 月 4 日表示，外界高估了训练 Claude 模型所需的算力，公司今年发布的大多数 Claude 模型（包括推动能力前沿的模型）训练算力低于 10²⁶ FLOPs，部分还明显更低。  
  IT之家·人工智能 · 2026-12-05 15:16

- [浙江省司法厅联合千问办公发布“法问”法律服务智能体](<https://www.ithome.com/1/037/444.htm>)  
  浙江省司法厅联合千问办公发布“法问”法律服务智能体，依托省级法治知识中心和千问大模型打造，面向公众、企业、法律服务人员及政府部门提供全场景 AI 法律服务。公众端已上线，支持法律解答、赔偿测算、司法鉴定预约；企业端、法律服务人员端、政府部门端将在 12 月底前陆续上线。  
  IT之家·人工智能 · 2026-12-05 15:10

- [Agent总失忆？18岁开发者开源记忆系统](<https://36kr.com/p/4096462577124610?f=rss>)  
  大模型让 Agent 学会了干活，但绝大多数 Agent 仍是「金鱼」：会话一关，记忆清零。用户上周交代过的偏好、上个月确认过的合同编号、三个月前就已经作废的旧方案，Agent 要么一问三不知，要么张口就编。针对这个痛点，18 岁独立开发者  
  36氪 · 2026-12-05 14:52

- [CMU 发布 Safety Nudges 浏览器扩展，实时提示 ChatGPT 与 Claude 对话中的安全风险](<https://blog.ml.cmu.edu/2026/12/05/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/>)  
  CMU 团队介绍其 Safety Nudges 浏览器扩展（Chrome 商店可下载），由外部 LLM 审查用户与 ChatGPT、Claude 的对话，标记过度自信、潜在幻觉、谄媚、拟人化语言、隐私风险等 14 类问题，并给出证据片段和风险等级。  
  CMU：Machine Learning Blog · 2026-12-05 13:11

- [Anthropic罕见公开预训练Loss曲线：警告外界严重高估最强模型训练算力！](<https://36kr.com/p/4098562168521729?f=rss>)  
  AI圈最核心的商业机密，如今正在摊开。 几周前，OpenAI 首席科学家 Jakub Pachocki 公开了OpenAI预训练损失曲线。他提议：只要用「预训练 Loss」这把尺子，就能量出 AI 的危险边界。 但就在刚刚，Anthropi  
  36氪 · 2026-12-05 11:58

- [Anthropic 公布从 Claude 1 到三款未发布内部模型的预训练损失曲线](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)  
  Anthropic 公布从 Claude 1 到三款未发布内部模型的预训练损失曲线，成为继 OpenAI 和 MAI 之后又一家公开该指标的实验室。由于 Anthropic 使用自家代码库而非 OpenAI 测试集，两条曲线无法直接同尺度比较，但双方称"足够接近"。  
  Latent Space（RSS） · 2026-12-05 10:53

- [9点1氪丨小林制药毒保健品已致数百人死亡；英伟达向部分员工发放一次性股票奖励；“一代神车”宝来停产停售](<https://36kr.com/p/4098629352489990?f=rss>)  
  今日热点导览 国内金饰克价涨至1123元 Qwen4-35B开源，平头哥真武芯片提供大规模推理服务 微信读书回应大量账号被封 Anthropic将于12月21日纳入纳斯达克100指数 马斯克：人形机器人预计2027年Q4实现规模化生产 TO  
  36氪 · 2026-12-05 09:09

- [CMU 发布 Safety Nudges 浏览器扩展，在 ChatGPT 与 Claude 对话中实时提示安全风险](<https://blog.ml.cmu.edu/2026/12/04/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/>)  
  CMU 团队开发 Safety Nudges，一款 Chrome 扩展，用另一家提供商的 LLM 审查用户与 ChatGPT、Claude 的对话，按 14 类问题（如过度自信、潜在幻觉、谄媚、拟人化语言）给出带证据片段和风险等级的提示。  
  CMU：Machine Learning Blog · 2026-12-05 08:57

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>)  
  Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier mode  
  TechCrunch · 2026-12-05 08:14

- [Anthropic 回应 OpenAI 预训练损失限速倡议：单靠损失曲线难以遏制前沿 AI 风险](<https://www.ithome.com/1/037/338.htm>)  
  当地时间 12 月 4 日，Anthropic 联合创始人兼首席科学官 Jared Kaplan 公开 Claude 历代预训练损失曲线，回应 OpenAI 首席科学家 Jakub Pachocki 将预训练损失作为行业速度上限的倡议，并认可其分享内部训练数据的做法。  
  IT之家·人工智能 · 2026-12-05 08:00

- [Apple 提出 CoRe：让理解与生成共同塑造统一上下文表示](<https://machinelearning.apple.com/research/core-contextual-representations>)  
  Apple 研究团队提出 CoRe，用同一套上下文表示同时服务图像与文本的理解和生成，从零训练、仅 383M 参数、基于 CC12M，推理时不依赖预训练语言模型、文本编码器或 VAE。CoRe 在全局理解上追平同数据量的纯对比学习基线，并达到 COCO-30K FID 10.10。在等数据等架构的对照中，双向生成均优于仅由理解塑造后冻结的表示，且两种模态的连续流均可蒸馏到少步生成。  
  Apple Machine Learning Research（RSS） · 2026-12-05 08:00

- [OpenAI 总裁布罗克曼发内部备忘录：IPO 前以营收增长取代用户数为核心指标](<https://www.ithome.com/1/037/328.htm>)  
  彭博社 12 月 5 日报道，OpenAI 总裁格雷格·布罗克曼本周四向员工发送备忘录，称 IPO 前将不再以用户数量为最重要指标，转而以“时间折现收入”作为“北极星”考核指标，周活跃用户数被视为间接指标。  
  IT之家·人工智能 · 2026-12-05 07:11

- [Amazon 发布 Chronos-3：用自然语言引导时间序列预测](<https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language>)  
  Amazon 发布 Chronos-3 时间序列基础模型，首次支持用自然语言上下文引导预测。Chronos-3 \(Large\) 在 fev-bench、GIFT-Eval 和 TIME 三个基准上排名第一，Base 版在 90% 任务上比 Chronos-2 更准，提供 Tiny 到 Large 五个尺寸。  
  Amazon Science（RSS） · 2026-12-05 05:43

- [Ode CTO 与工程师访谈：Anthropic 联手投资的 15 亿美元 AI 服务生意如何运作](<https://latent.space/p/inside-ode-with-anthropic-s-1-5b-ai-services-bet-eddie-siegel-hugh-wimberly/>)  
  Latent Space 采访 Ode 的 CTO Eddie Siegel 和工程师 Hugh Wimberly，介绍这家由 Fractional AI 与 Anthropic、Blackstone、Hellman &amp; Friedman 合资组建的 AI 服务公司，7 月上线时总融资 15 亿美元。  
  Latent Space（RSS） · 2026-12-05 03:48

- [Meta 长记忆搜索建模：如何为广告推荐扩展长历史上下文](<https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/>)  
  Meta 提出 Long Memory Search Modeling，借鉴 LLM 的 RAG 思路把用户互动历史当作文档库检索，在 Facebook Feed 和 Reels 上实现点击率提升 1%、转化率提升 1.2%，计算效率比线性扩展历史高 5-10 倍。  
  Meta Engineering Blog（RSS） · 2026-12-05 02:56

- [IBM 研究发现 activation steering 会让模型更易被越狱](<https://research.ibm.com/blog/a-lightweight-way-to-steer-ai-models-carries-a-hidden-safety-cost?utm_medium=rss&utm_source=rss>)  
  IBM Research 与香港中文大学的研究在 NeurIPS 2026 发表，发现即使完全用良性数据构建的 activation steering，也会削弱 LLM 的安全防护。  
  IBM Research：AI · 2026-12-05 02:15

- [阿里 Qwen3.8-27B 成为 Hugging Face 点赞最多的模型](<https://the-decoder.com/alibabas-qwen3-8-27b-becomes-hugging-faces-most-liked-model/>)  
  Hugging Face 秋季开源报告显示，阿里 Qwen3.8-27B 自 8 月发布以来获近 19,000 个点赞，首个 30 天内点赞数达 13,000 多，创平台纪录，五个点赞最多的模型中有三个来自中国。  
  The Decoder：AI News（RSS） · 2026-12-05 01:12

- [欧盟与八家欧洲企业启动芯片与工业 AI 计划以缩小与美中差距](<https://the-decoder.com/eu-and-eight-major-corporations-launch-chip-and-industrial-ai-push-to-catch-up-with-the-us-and-china/>)  
  欧盟与 ASML、Airbus、BMW、Ericsson、Mistral、Nokia、SAP、Siemens 八家公司在 12 月 2 日巴黎 Tech Creators Summit 上支持八个项目，目标是缩小欧洲在芯片、算力基础设施和工业 AI 上与美中的差距。  
  The Decoder：AI News（RSS） · 2026-12-05 01:01

- [This Week in AI：AI 智能体进军购物与软件开发，AI 算力探索上太空](<https://www.oreilly.com/radar/this-week-in-ai-expanding-ais-reach/>)  
  Anthropic 在创纪录 IPO 后推出 Claude Ship，可自动审查 GitHub pull request、提出修复并按团队规则批准变更，同时扩展 Claude 对 MCP 的支持。  
  O'Reilly Radar（热点 RSS） · 2026-12-05 00:57

- [Mistral AI 发布 Crashtral：1.5B 参数碰撞仿真基础模型](<https://www.marktechpost.com/2026/12/04/mistral-crashtral-crash-simulation-foundation-model/>)  
  Mistral AI 发布首个物理基础模型 Crashtral（Mistral Crash Dynamics），1.5B 参数，可预测整车正面碰撞变形，另有 29M 和 358M 版本。  
  MarkTechPost（RSS） · 2026-12-05 00:37

- [Comfy Agent 正式登陆 ComfyUI Desktop 本地版](<https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop>)  
  Comfy 官方宣布 Comfy Agent 现已在本地 ComfyUI Desktop 上线，与 Comfy Cloud 使用同一智能体，可基于本地 GPU、模型和自定义节点构建并运行工作流。  
  Comfy Blog · 2026-12-05 00:35

- [Amazon Chases Google’s TPU Momentum With a Fast Inference Chip](<https://www.theinformation.com/articles/amazon-chases-googles-tpu-momentum-fast-inference-chip>)  
  The Information · 2026-12-05 00:00

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [MiniMax M4 上线词元所模型市场，2.74 万亿参数原生多模态](<https://mp.weixin.qq.com/s/-qMo-Qzl9U4tqNAq4FxvqA>)  
  MiniMax 新一代旗舰模型 MiniMax M4 正式上线词元所模型市场，这是一款原生多模态模型，拥有 2.74 万亿参数、单 Token 激活 660 亿参数，支持百万 Token 上下文。词元所已与 MiniMax 合作提供原厂供应资源，开发者可通过统一 API 两步接入调用。  
  公众号：百度智能云（文心） · 2026-12-04 22:13

- [安全研究者称 Claude 仍可被旧越狱手段攻破，Anthropic 未回应漏洞披露](<https://spectrum.ieee.org/anthropic-ipo-security>)  
  一位安全与可解释性研究者撰文称，Anthropic 官方标记为已修复的越狱手段 Inception 在 IPO 前几天仍可在 Claude 上原样复现，且披露后未获回复。  
  Hacker News：AI 热帖 · 2026-12-04 22:00

- [端侧多模态，让智能离人更近的学科](<https://36kr.com/p/4097643354080263?f=rss>)  
  大模型的下一场竞争，会发生在手机里。 过去两年，人们对人工智能的所有体验几乎都由云端供给：你在屏幕上敲下一句话，指令穿过网络抵达千里之外的数据中心，图形处理器算完后再把结果传回。每一次对话都在实时消耗算力，用户越多，云端账单拉得越长，这也是  
  36氪 · 2026-12-04 21:40

- [大模型越强，机器人的“大脑”越不值钱](<https://36kr.com/p/4097835301426822?f=rss>)  
  近日，大模型企业密集招聘具身智能方向人才。 DeepSeek官网正式放出具身智能方向的招聘岗位，挂出的岗位包括多模态理解研究员和Agent数据策略工程师，工作方向覆盖数据、算法、具身智能、机器人仿真和真机验证。 根据《财经》报道，MiniM  
  36氪 · 2026-12-04 21:14

- [中国AI产业，正在重新分钱](<https://36kr.com/p/4097703509219201?f=rss>)  
  12月2日，外媒援引四名知情人士报道称，腾讯、阿里和字节跳动正在重新评估2027年的算力采购计划，考虑将原本用于英伟达芯片及海外算力服务的部分预算转向国内。 腾讯原计划明年至少投入300亿元采购英伟达芯片，目前正考虑将英伟达相关采购及租赁预  
  36氪 · 2026-12-04 21:01

- [Propensity Labs 在 τ³-Banking 上以 7% 推理成本匹配 GPT-6.1 Sol](<https://www.oreilly.com/radar/matching-a-frontier-model-at-7-of-the-inference-cost/>)  
  Propensity Labs 在 Sierra 的 τ³-Banking 基准上，通过研究 GPT-6 Luna 和 GPT-6.1 Sol 的失败模式并适配提示词，在低预算设置下以 7% 的推理成本匹配 Sol 的任务成功率，中预算下以 16% 成本匹配 Astra，最高设置下 Sol 加适配提示词完成 52% 任务、超过 Astra 的 41% 且成本约三分之一。  
  O'Reilly Radar（热点 RSS） · 2026-12-04 19:54

- [据 WSJ 报道 OpenAI 年化收入 500 亿美元，较内部预测低近 20%](<https://the-decoder.com/openai-falls-nearly-20-percent-short-of-its-own-revenue-forecast-ahead-of-potential-ipo-report-says/>)  
  据《华尔街日报》援引知情人士报道，OpenAI 截至 11 月底的年化收入为 500 亿美元，与两个月前基本持平，比内部季度预测低近 20%，主因 GPT-6.2 推出反响平淡，而 9 月发布的 GPT-6 反响良好。  
  The Decoder：AI News（RSS） · 2026-12-04 19:23

- [剔除Claude暗埋毒代码实战：Gemini 4 Neon审库出清单，Step 5按单批量修复](<https://mp.weixin.qq.com/s/9HdWPr5nwVrhngcWOGjbQA>)  
  作者分享一套双模型工作流：让 Gemini 4 Neon 只读审查代码仓库、输出毒代码清单，再由 WorkBuddy 中的 Step 5 按单批量修复并做构建复验。  
  公众号：卡尔的AI沃茨 · 2026-12-04 19:09

- [阿里千问发布 Qwen4-35B-A3B：Apache 2.0 开源 MoE 模型，原生 1M 上下文](<https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/>)  
  阿里千问团队发布 Qwen4 系列首个开放权重模型 Qwen4-35B-A3B，权重以 Apache 2.0 协议上架 Hugging Face 和 ModelScope。  
  MarkTechPost（RSS） · 2026-12-04 18:50

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
