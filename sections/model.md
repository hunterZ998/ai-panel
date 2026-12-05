# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 6 页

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

## 相关资讯 · 269 条

- [中国电信高管回应大模型生成“鹈鹕骑车”视频翻车：生成 3D 动画的稳定性确实存在一定问题，非常重视用户意见](<https://www.ithome.com/1/037/475.htm>)  
  IT之家 12 月 5 日消息，在 2026 数智科技生态大会上，中电信人工智能科技有限公司（中国电信旗下公司）总经理何忠江回应了自研大模型 Xing4.1-Preview 生成“鹈鹕骑车”视频翻车一事，称非常重视每一个用户提的意见。…  
  IT之家 · 2026-12-05 16:09

- [大模型越强，机器人的“大脑”越不值钱](<https://www.tmtpost.com/8229539.html>)  
  具身智能进入“大脑贬值，身体升值”的时代  
  钛媒体 · 2026-12-05 16:01

- [MiniMax M4 获 Artificial Analysis 47 分，下一代 M4.1 模型已在开发中并承诺继续缩小与 Opus 5.5 的差距](<https://www.ithome.com/1/037/451.htm>)  
  IT之家 12 月 5 日消息，稀宇科技（MiniMax）开发者关系负责人 Ryan Lee 今日表示，新一代大模型 M4.1 已在研发中，公司已经找到进一步扩大强化学习（RL）规模的技术路径。 他称，MiniMax M4 只是一个开…  
  IT之家 · 2026-12-05 15:28

- [OpenAI被困在增长里](<https://36kr.com/p/4098980176074629?f=rss>)  
  短短三天，OpenAI接连传出三个坏消息。 据多家外媒报道，OpenAI今年预计将消耗450亿美元的现金，超出年初预期80%；最新一轮融资的目标金额从300亿美元下调至200亿美元，融资仍然受阻；截至11月底，OpenAI的年化营收仍然停留  
  36氪 · 2026-12-05 15:19

- [Anthropic 称今年多数 Claude 模型训练算力低于 10²⁶ FLOPs，近期 AI 能力提升相比算力更依赖于算法改进](<https://www.ithome.com/1/037/448.htm>)  
  IT之家 12 月 5 日消息，Anthropic 联合创始人、负责规模化安全事务的 Sam McCandlish 当地时间 12 月 4 日表示，外界普遍高估了 Anthropic 训练 Claude 模型所需的计算资源。 据介绍，…  
  IT之家 · 2026-12-05 15:16

- [Agent总失忆？18岁开发者开源记忆系统](<https://36kr.com/p/4096462577124610?f=rss>)  
  大模型让 Agent 学会了干活，但绝大多数 Agent 仍是「金鱼」：会话一关，记忆清零。用户上周交代过的偏好、上个月确认过的合同编号、三个月前就已经作废的旧方案，Agent 要么一问三不知，要么张口就编。针对这个痛点，18 岁独立开发者  
  36氪 · 2026-12-05 14:52

- [Anthropic罕见公开预训练Loss曲线：警告外界严重高估最强模型训练算力！](<https://36kr.com/p/4098562168521729?f=rss>)  
  AI圈最核心的商业机密，如今正在摊开。 几周前，OpenAI 首席科学家 Jakub Pachocki 公开了OpenAI预训练损失曲线。他提议：只要用「预训练 Loss」这把尺子，就能量出 AI 的危险边界。 但就在刚刚，Anthropi  
  36氪 · 2026-12-05 11:58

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

- [AI算力开始向光转移](<https://36kr.com/p/4097811235161344?f=rss>)  
  英伟达在光互连领域的动作，变得越来越密集。 早在今年3月，黄仁勋便主导英伟达向半导体巨头Marvell和光学技术核心企业Lumentum分别砸下了20亿美元的重注。而就在近段时间，这两家被黄仁勋同时选中的核心伙伴进一步走向合体，Marvel  
  36氪 · 2026-12-04 20:38

- [Propensity Labs 在 τ³-Banking 上以 7% 推理成本匹配 GPT-6.1 Sol](<https://www.oreilly.com/radar/matching-a-frontier-model-at-7-of-the-inference-cost/>)  
  Propensity Labs 在 Sierra 的 τ³-Banking 基准上，通过研究 GPT-6 Luna 和 GPT-6.1 Sol 的失败模式并适配提示词，在低预算设置下以 7% 的推理成本匹配 Sol 的任务成功率，中预算下以 16% 成本匹配 Astra，最高设置下 Sol 加适配提示词完成 52% 任务、超过 Astra 的 41% 且成本约三分之一。  
  O'Reilly Radar（热点 RSS） · 2026-12-04 19:54

- [据 WSJ 报道 OpenAI 年化收入 500 亿美元，较内部预测低近 20%](<https://the-decoder.com/openai-falls-nearly-20-percent-short-of-its-own-revenue-forecast-ahead-of-potential-ipo-report-says/>)  
  据《华尔街日报》援引知情人士报道，OpenAI 截至 11 月底的年化收入为 500 亿美元，与两个月前基本持平，比内部季度预测低近 20%，主因 GPT-6.2 推出反响平淡，而 9 月发布的 GPT-6 反响良好。  
  The Decoder：AI News（RSS） · 2026-12-04 19:23

- [整机叙事退潮，具身智能进入确定性比拼时代](<https://36kr.com/p/4097761119437833?f=rss>)  
  AI迭代，出了名的快，具身智能的演变也跟上了AI大模型的迭代速度，仅2026年上下半年的变化，就仿佛穿越了一个周期。 一个最直观的感受是，疯狂的投资人，开始收手了。 2026年上半年，国内具身智能领域发生322起融资事件，融资总额高达935  
  36氪 · 2026-12-04 19:14

- [剔除Claude暗埋毒代码实战：Gemini 4 Neon审库出清单，Step 5按单批量修复](<https://mp.weixin.qq.com/s/9HdWPr5nwVrhngcWOGjbQA>)  
  作者分享一套双模型工作流：让 Gemini 4 Neon 只读审查代码仓库、输出毒代码清单，再由 WorkBuddy 中的 Step 5 按单批量修复并做构建复验。  
  公众号：卡尔的AI沃茨 · 2026-12-04 19:09

- [阿里千问发布 Qwen4-35B-A3B：Apache 2.0 开源 MoE 模型，原生 1M 上下文](<https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/>)  
  阿里千问团队发布 Qwen4 系列首个开放权重模型 Qwen4-35B-A3B，权重以 Apache 2.0 协议上架 Hugging Face 和 ModelScope。  
  MarkTechPost（RSS） · 2026-12-04 18:50

- [Qwen 发布开源 Qwen4-35B-A3B，单任务成本 $0.55 约为上代 1/6](<https://the-decoder.com/alibabas-new-open-qwen-model-runs-tasks-for-0-55-roughly-6x-cheaper-than-its-predecessor/>)  
  Qwen 发布开源模型 Qwen4-35B-A3B，总参数 35B、每步激活 3B，支持最高 100 万 token 输入，与旗舰 Qwen4-Max 共享架构。  
  The Decoder：AI News（RSS） · 2026-12-04 18:17

- [阿里巴巴开放“百慕大”（BermudaScope）科研大模型系统，基于千问为全球科学家提供服务](<https://www.ithome.com/1/037/190.htm>)  
  阿里巴巴宣布开放基于千问的“百慕大”（BermudaScope）科研大模型系统，为全球科学家提供科研平台，定位是辅助而非代替科学家。  
  IT之家·人工智能 · 2026-12-04 18:07

- [小红书自研 Agent Harness Leto 支撑复杂 C 端业务生产落地](<https://mp.weixin.qq.com/s/F2lzDfu9jsTr-WXGWhTyOQ>)  
  小红书技术公众号介绍自研 Agent Harness Leto，该框架连接大模型、工具与业务系统，已支撑点点、AI 搜索、AI 投放等核心业务及上百 AI 应用生产落地。  
  公众号：小红书技术（dots.llm） · 2026-12-04 17:59

- [中国电信发布星辰大模型 Xing4.1-Preview，基于昇腾 910C 与 MindSpore 训练](<https://www.ithome.com/1/037/086.htm>)  
  中国电信发布星辰大模型新成员 Xing4.1-Preview，采用 285B 总参数、17B 激活参数的 MoE 架构，基于 8,192 张昇腾 910C 芯片和 MindSpore 框架完成全流程国产化训练，原生支持 1M 上下文长度。模型此前已在 GitHub 和 Hugging Face 开源；即日起至 12 月 15 日，用户登录天翼 AI 开放平台可领取 10 亿 Token 用于体验。  
  IT之家·人工智能 · 2026-12-04 17:00

- [腾讯开放 Hy4 数学原始思维链并开源 HyProver 多智能体系统](<https://www.ithome.com/1/037/073.htm>)  
  腾讯混元团队开放 Hy4 大模型在数学研究任务中的原始思维链轨迹，并开源用于数学证明的多智能体系统 HyProver。团队整理 140 道未解决数学开放问题做评测，Hy4 单次通过率 26.4%、平均每题成本 4.81 美元，声称解出的答案中仅 9.5% 有误，未做出来的尝试中 95.7% 主动说明尚未完成。  
  IT之家·人工智能 · 2026-12-04 16:29

- [OpenAI 基金会成美国资产规模最大慈善机构，截至 2025 年底资产约 1670 亿美元](<https://www.ithome.com/1/036/969.htm>)  
  据《纽约时报》获取的税务申报文件，OpenAI 基金会截至 2025 年底所持股权及认股权证等资产总估值约 1670 亿美元，超过盖茨基金会等机构，成为美国资产规模最大的慈善机构。该基金会 2025 年向 200 多个组织提供约 4100 万美元资助，过去 8 个月已批准总额 10 亿美元的资助承诺并拨付数亿美元。  
  IT之家·人工智能 · 2026-12-04 15:31

- [中国电信董事长柯瑞文：坚持国芯训国模，将适度超前算力建设](<https://www.ithome.com/1/036/926.htm>)  
  12 月 4 日 2026 数智科技生态大会上，中国电信董事长柯瑞文发表《智云筑基智惠新程》演讲，表示坚持国芯训国模，基于万卡昇腾 910C 超节点集群和昇思 MindSpore 框架训练 Xing-4.1 模型，在智能体和代码等场景进入国产通用大模型前列。  
  IT之家·人工智能 · 2026-12-04 15:03

- [ClientEarth 与 Leitmotiv 向联合国投诉 OpenAI 数据中心气候污染](<https://www.ithome.com/1/036/905.htm>)  
  ClientEarth 与欧洲智库 Leitmotiv 向联合国人权理事会投诉 OpenAI，指其未防止高能耗 AI 数据中心加剧气候变化带来的人权损害。投诉援引 OpenAI 投资者备忘录中到 2030 年算力容量提升至 30GW 的目标，估算对应排放约 1.1578 亿吨二氧化碳，相当于爱尔兰和挪威两国一年排放之和；投诉不要求出庭，但可能引发人权调查。  
  IT之家·人工智能 · 2026-12-04 14:07

- [Mistral 发布首个物理基础模型 Crashtral：面向整车碰撞，毫米级精度预测结构形变](<https://www.ithome.com/1/036/904.htm>)  
  Mistral AI 发布首个物理基础模型 Mistral Crash Dynamics（Crashtral），面向整车碰撞，计划 2027 年 1 月开源。该模型在涵盖八种车型的 4 万次全车碰撞有限元分析模拟数据集上预训练，仅需数秒即可以毫米级精度预测结构形变。单个 NVIDIA H200 GPU 即可在 3,000 万节点网格上微调，四个 H200 可处理 6,000 万节点大型网络。  
  IT之家·人工智能 · 2026-12-04 14:04

- [MiniMax 发布 2.74T 参数开源权重 MoE 模型 M4，针对有限 HBM 硬件设计](<https://www.marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model/>)  
  MiniMax 发布开源权重 MoE 模型 MiniMax M4，总参数 2.74T、每 token 激活 66B、上下文 1M token，原生多模态。  
  MarkTechPost（RSS） · 2026-12-04 13:28

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 6 页
