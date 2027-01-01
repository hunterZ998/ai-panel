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

## 相关资讯 · 61 条

- [中国联通宣布“元景算力”接入腾讯 WorkBuddy：词元包 10 元 / 月起，可选 DeepSeek-V4-Flash 等模型](<https://www.ithome.com/1/050/822.htm>)  
  IT之家 1 月 1 日消息，中国联通今日宣布，联通元景算力自 2027 年 1 月 1 日起正式接入腾讯 WorkBuddy。 根据官方活动页面，中国联通用户可在 WorkBuddy 桌面端或手机端直接调用元景 MaaS 平台的模型…  
  IT之家 · 2027-01-01 21:26

- [Adani Eyes AI, Compute Services to Expand Beyond Data Centers](<https://www.bloomberg.com/news/articles/2027-01-01/adani-eyes-ai-compute-services-to-expand-beyond-data-centers>)  
  Bloomberg · 2027-01-01 17:59

- [中国移动拟采购 1.1 万张阿里平头哥加速卡，自筹资金加码 AI 服务器](<https://www.ithome.com/1/050/796.htm>)  
  IT之家 1 月 1 日消息，中国移动 2026 年 12 月 30 日发布 2027 年至 2028 年人工智能服务器（类 CUDA 生态）集中采购项目资格预审公告， 拟采购 1,375 台搭载平头哥 PPU 1.5 加速卡的人工智…  
  IT之家 · 2027-01-01 17:36

- [4 人 60 天训出 2.66T 开源 AI 基座：River-1-Base 登场，性能超 10 倍算力训练的 AI](<https://www.ithome.com/1/050/790.htm>)  
  IT之家 1 月 1 日消息，美国 AI 公司 River AI 昨日（2026 年 12 月 31 日）发布博文，宣布推出 River-1-Base 基座模型，并已开放权重， 由 4 人团队在约 60 天内完成端到端构建，性能可以超…  
  IT之家 · 2027-01-01 17:10

- [HBM，新博弈](<https://36kr.com/p/4136948707239430?f=rss>)  
  存储芯片的周期预警已经敲响。 近日，笔者在《存储芯片，拐点将至》一文中指出，NAND价格开始回落，DRAM涨势趋缓，存储产业的“全面普涨”正在退潮。但在AI算力需求的支撑下，HBM仍保持着较强的供需韧性。 据TrendForce预计，202  
  36氪 · 2027-01-01 12:31

- [AI没有护城河？](<https://36kr.com/p/4135881799395075?f=rss>)  
  今年7月，我在《卖token还是卖结果：AI商业模式的几个悖论》一文中讨论过AI商业模式内在的张力。到了年底，这种张力已集中成一个绕不开的问题：一边是前沿模型厂商把算力长约签到十年、单笔动辄千亿美元，大客户收入增速惊人；另一边是模型在主流基  
  36氪 · 2026-12-31 19:23

- [生活终将追上科技的速度](<https://36kr.com/p/4135913141544456?f=rss>)  
  回顾2026年的中国科技，几乎每个月都有登上头条的理由。 机器人在春晚舞台上打醉拳，大模型公司接连发布新模型，新能源汽车的出口比2025年翻了一倍多。11月，全国高技术制造业增加值增长18.3%。 普通人的生活走得似乎慢得多，2026年11  
  36氪 · 2026-12-31 18:34

- [阿莫迪防住了黑客，用户却在防着阿莫迪](<https://36kr.com/p/4135678566933252?f=rss>)  
  阿莫迪防住了黑客，用户却在琢磨怎么防住阿莫迪。 在谷歌披露旗下两款Gemini 4大模型的代码被黑客窃取后，Anthropic CEO阿莫迪在X上证实，公司成功抵御了本周的黑客攻击。 他还表示，新的一年，Anthropic将把安全列为首要任  
  36氪 · 2026-12-31 17:46

- [天大智谱完成数千万元A轮融资](<https://www.itjuzi.com/investevent/14700756>)  
  智谱仪器成立于2021年，源自天津大学汪曣质谱团队，专注智谱仪器的产业化发展。智谱仪器当前拥有三重四极杆液质联用仪、四极杆飞行时间质谱仪、样品前处理设备、全自动流水线设备、质谱实验室耗材等产品。同时公司可对外提供质谱仪OEM服务、临床…  
  IT桔子 · 2026-12-31 17:45

- [原来，GPU除了训AI，还可以用来种菜、养鱼、烤番茄……](<https://36kr.com/p/4135856380290561?f=rss>)  
  一颗价值数万美元的英伟达GPU，除了训练大模型、生成视频、编写代码，还能用来干什么？ 有人还想到，用它去烤番茄干。 智东西12月31日报道，据日本农业媒体Mynavi Agriculture 12月24日报道，日本福井县一座总投资约216亿  
  36氪 · 2026-12-31 17:41

- [马赫心获得2亿人民币天使+轮融资](<https://www.itjuzi.com/investevent/14711193>)  
  马赫心是理想芯片子公司，主要从事 AI 算力架构、芯片设计和相关软件开发。目前，理想正同时推进车端、云端两类自研芯片项目。理想汽车在港交所公告，一名投资者部分行使认购权，向旗下子公司马赫心科技追加投资2亿元人民币。杭州经韬于12月30…  
  IT桔子 · 2026-12-31 11:03

- [影身智能近期连续完成三轮融资，合计金额数亿元](<https://www.itjuzi.com/investevent/14710679>)  
  影身智能专注具身智能技术研发与应用，基于其自主研发的空间大模型和工业场景机器人，为企业提供低成本、高可靠、模块化的软硬件协同方案，以从轻工业柔性工序逐渐切入，落地服务业及多种C端场景。近日，影身智能近期连续完成三轮融资，合计金额数亿元…  
  IT桔子 · 2026-12-31 10:54

- [60 of our biggest announcements in 2026](<https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/>)  
  A month-by-month timeline of 60 of our top Google AI launches in 2026, including Gemini 4, Gemini Omni, Pixel 11, and…  
  Google AI · 2026-12-29 23:00

- [PH今日热榜 \| 2026-12-27](<https://decohack.com/producthunt-daily-2026-12-27/>)  
  Google Flow Agent：制作一个60秒的视频，包含配音和音乐，可以按照以下步骤进行：；Second Brain for AI 4.2：一个开放源代码的内存系统，适用于Claude、ChatGPT和Cursor。；GPT-6…  
  Product Hunt 中文 · DecoHack · 2026-12-27 15:00

- [inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B 官方 GGUF 量化版](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1-GGUF>)  
  inclusionAI 在 Hugging Face 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 的官方 GGUF 量化版本，提供 Q4\_K\_M（522.0 MiB）至 BF16（1.45 GiB）多档权重及 mmproj 视觉投影器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-27 07:03

- [Ask HN：为什么不该停止阅读代码？](<https://news.ycombinator.com/item?id=51063238>)  
  一位 Hacker News 用户质疑近半年流行的“编程已死”“别读代码、直接提示 LLM”等说法，认为代码是程序最精确的行为规范，自然语言无法替代。他给出三点理由：读代码与读文档耗时相近、团队系统需要靠代码细节建立心智模型、代码评审是培养程序员的关键。他同时表示自己 99% 的代码由 LLM 编写，但仍会细读相关代码。  
  Hacker News：AI 热帖 · 2026-12-27 00:42

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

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

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [An Extraordinary Journey: Celebrating Anthropic’s IPO](<https://menlovc.com/perspective/an-extraordinary-journey-celebrating-anthropics-ipo/>)  
  What a special moment for Dario, Daniela, and the spectacular team at Anthropic. Congratulations\! In just over five y…  
  Menlo Ventures · 2026-11-20 00:50

- [英伟达董事会宣布调查黄仁勋/Anthropic启动上市路演，估值缩水1万亿/谷歌最强模型开放](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651116032&idx=1&sn=fb40be8c5739a6cc4bb81c5b44b3ca3f>)  
  APPSO · 2026-11-11 09:00

- [Anthropic 启动 IPO 路演，创始人将套现 17.5 亿美元；谷歌最强 AI 模型正式开放；任天堂招新：经典游戏保存员 \| 极客早知道](<https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ%3D%3D&mid=2653116284&idx=1&sn=acbbda885437dfae2e39c5190105fbc6>)  
  极客公园 · 2026-11-11 08:43

- [今天起，Gemini 4 Carbon 正式上线，但不是所有人都用得上](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651116031&idx=1&sn=2a8423e6fb77ed9499d412a67f2f4423>)  
  APPSO · 2026-11-11 08:20

- [Gemini 4 Carbon连夜上桌！力压Fable 5.2花费仅一半，还挖出了PHP同级漏洞…](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942861&idx=1&sn=41d0336965ce7b66565918f5d29e0dd8>)  
  量子位 · 2026-11-11 06:10

- [Anthropic正式启动IPO路演，估值腰斩仍破万亿！](<https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652741810&idx=2&sn=24e5cefc404d2417e6cb7eb13be0cff9>)  
  新智元 · 2026-11-10 23:16

- [实测Fable 5.2：15秒画完4万年人类艺术史，我还摸清了「满分提示词」套路](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115907&idx=1&sn=bdb6512fb5b8c5670803c67081c1f850>)  
  APPSO · 2026-11-10 18:04

- [英伟达机器人开源撞上Fable 5.2发布！Jim Fan：不是寒冬是夏天](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942809&idx=2&sn=6e947b51ab34901d590c22156c1db720>)  
  量子位 · 2026-11-10 15:27

- [当美国无法建设数据中心，会对 AI 产生怎样的冲击](<https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ%3D%3D&mid=2653116265&idx=1&sn=a5b1ed31fc644479b961afebac1b76f1>)  
  极客公园 · 2026-11-10 15:13

- [Fable 5.2首批实测来了！网友：Opus突然不香了](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942770&idx=2&sn=4018cb8697f3c981589e71764a1affa1>)  
  量子位 · 2026-11-10 13:24

- [Fable 5.2睁眼拼魔方，中国AI闭眼搓麻将！人类「手感」首次Token化](<https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652741625&idx=1&sn=cec9a700b23f53b333cc82b60cb99445>)  
  新智元 · 2026-11-10 11:38

- [Fable 5.2 还没捂热，Gemini 4 神秘新模型就刷屏了](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115835&idx=1&sn=7114821869a486b7b2f3fbf298406182>)  
  APPSO · 2026-11-10 11:21

- [中国卷大模型，美国缺机器人：在硅谷做具身智能背后的「中国启示录」](<https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA%3D%3D&mid=2247748707&idx=2&sn=9961a7f19de98ddc48368a8305639d3b>)  
  AI科技评论 · 2026-11-10 09:30

- [Codex 游戏掌机突然开卖，网友却在催更 GPT-6.2](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115784&idx=1&sn=bcf79b8e25245607c5db48587044d3d1>)  
  APPSO · 2026-11-10 08:58

- [Fable 5.2狂刷72项世界纪录，23年黑洞难题告破！科学史又改写了](<https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652741593&idx=1&sn=6c1a2418ed8ea73a9ddbbc31995bba23>)  
  新智元 · 2026-11-10 08:55

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
