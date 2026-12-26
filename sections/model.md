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

## 相关资讯 · 71 条

- [火箭运力？撑不起商业航天的万亿资本故事](<https://www.tmtpost.com/8253391.html>)  
  OpenAI、英伟达押注太空算力，也不能掩盖蓝色起源的估值虚高  
  钛媒体 · 2026-12-26 21:08

- [马斯克回应 xAI 与 Anthropic 技术差距：我们的成立时间只有对方一半、OpenAI 四分之一，当年创办 OpenAI 只是当副业](<https://www.ithome.com/1/047/976.htm>)  
  IT之家 12 月 26 日消息，马斯克今天在 X 上回应网友关于 xAI 为何在前沿大模型领域落后 Anthropic 的提问时表示，xAI 的成立时间只有 Anthropic 的一半、OpenAI 的四分之一。 随后，他又从另一角…  
  IT之家 · 2026-12-26 20:46

- [长城全新坦克 300 首次 OTA 开启推送：新增苹果 CarPlay、数字钥匙等](<https://www.ithome.com/1/047/968.htm>)  
  IT之家 12 月 26 日消息，长城全新坦克 300 今日面向国内车主开启首次 OTA 推送，本次升级围绕 AI 座舱、苹果生态互联、电池管理与车机交互展开，Master Agent 智慧语音大模型正式上车。 IT之家从官方海报获悉…  
  IT之家 · 2026-12-26 19:39

- [全球存储芯片价格今年暴涨 300%，高盛预估 2028 年将迎来拐点](<https://www.ithome.com/1/047/903.htm>)  
  IT之家 12 月 26 日消息，@央视网 今天（12 月 26 日）发布微博，援引美国投行高盛 12 月 22 日报告， 称在人工智能（AI）数据中心需求爆发的推动下，今年全球存储芯片价格涨幅约为 300%。 IT之家查询公开资料，…  
  IT之家 · 2026-12-26 16:04

- [2027，新机会藏在4个变化里](<https://36kr.com/p/4127710982413061?f=rss>)  
  9月底，笔记侠创始人柯洲去了趟硅谷和西雅图，待了十天，跑了美国几家最大的科技公司，见了多个 AI 创业者。 这次他看到了新趋势和新机会：AI进入下半场，不再是大模型之争，而是应用之争。入口在换，交易方式在换，组织里的协作方式也在换。 最反直  
  36氪 · 2026-12-26 15:00

- [【数智周报】字节跳动大模型“一号位”吴永辉辞职；腾讯撤销优图实验室，业务团队并入CSIG云产品三部……](<https://www.tmtpost.com/8253848.html>)  
  （12月21日-26日）腾讯本地AI助手QClaw停止运营；DeepSeek被曝开出千万年薪，招人用AI设计芯片；OpenAI推出新模型GPT-Ada，芯片设计及科学研究能力提升；Cloudflare称12月以来网络安全事件求助量增长…  
  钛媒体 · 2026-12-26 11:02

- [字节挖来的顶级科学家，辞职了](<https://36kr.com/p/4128448183805702?f=rss>)  
  字节大模型原“一号位”吴永辉，辞职了。 12月24日晚，The Information率先曝出吴永辉即将离职的消息。次日，财新从知情人士处确认，出于个人和家庭方面的考虑，吴永辉将回到美国硅谷工作生活。据《南华早报》12月25日晚报道，吴永辉  
  36氪 · 2026-12-26 10:47

- [Claude被曝偷偷删除蛋白质数据，斯坦福学者怒发警告](<https://36kr.com/p/4128318571308552?f=rss>)  
  就在今天，斯坦福学者对Claude的控诉全网刷屏了。 他愤怒发帖表示：在开发一个蛋白质推理模型时，Claude Opus竟然悄悄删除了完整的蛋白质序列。 而且，Claude没有任何报错，伪装成非常正常的样子，把数据交给研究者。 如果不是团队  
  36氪 · 2026-12-26 09:21

- [当智能越来越容易获得，什么才是你真正的竞争力？](<https://36kr.com/p/4127731889841668?f=rss>)  
  12月12日，《黑神话：悟空》制作人冯骥在测完新一代多模态旗舰模型GPT-6.3 Astra后，发了一条刷屏的长微博。 看着模型耗时53分钟、全程免干预写代码操控Blender生成一部带原创配乐的三维动画短片，他在感慨模型强大的同时，抛出了  
  36氪 · 2026-12-25 22:28

- [大模型真正的壁垒全在“模型之外”，回首2026年的最后拼图：从5%到证出黎曼猜想，AI如何在十个月里跑出人类视野？](<https://36kr.com/p/4127560438094342?f=rss>)  
  从罗福莉闭关半年到证出黎曼猜想，今年验证了这一件事。 2026 年 10 月 6 日，Anthropic 数学家 Levent Alpöge 面对着桌面上一座沉甸甸的纸山——OpenAI 刚刚公开了一批由内部模型生成的数学研究论文，整整 7  
  36氪 · 2026-12-25 21:11

- [从视频到拍戏：阿里与字节争夺 AI 导演权](<https://36kr.com/p/4127526837412354?f=rss>)  
  12 月 24 日，据 The Information 报道，字节跳动大模型团队 Seed 核心负责人、前谷歌 DeepMind 研究副总裁吴永辉或将离职，计划回到硅谷。 这距离视频生成模型 Seedance 2.6 发布仅 8 天，距离字  
  36氪 · 2026-12-25 21:04

- [腾讯，又关闭了一个顶级AI实验室？](<https://36kr.com/p/4127546616503045?f=rss>)  
  有点可惜，腾讯优图实验室居然也没了。。这可是怪哥曾经非常仰慕的AI实验室。 看样子，大厂的AI科学家，也要背业务KPI了？ 在大模型还没有火起来的那些年，国内互联网大厂能拿得出手的AI实验室并不多，腾讯优图绝对算得上一个。 那时候，腾讯优图  
  36氪 · 2026-12-25 20:57

- [当月离职，当月注册新公司，2026年创业的前字节人实录](<https://36kr.com/p/4127567105628929?f=rss>)  
  2026年，字节跳动的组织架构动了好几轮： · 10月剪映BU内部完成了一次业务整合，AI短剧创作平台小云雀并入智能创作平台即梦； · 8月大模型部门Seed基础模型部门完成调整，从按模态（文本、语音等）和研究方向划分的模式转变为按生产流程  
  36氪 · 2026-12-25 20:56

- [明星GPU算力云，“塌房”了](<https://36kr.com/p/4127586828278279?f=rss>)  
  一座投资规模庞大的AI数据中心，还没正式建成，就先“塌房”了？ 智东西12月25日报道，本周一，英国《金融时报》爆料称， 英国AI基础设施公司Nscale 在建的Monarch Compute Campus因大风发生钢结构倒塌事故，所幸无人  
  36氪 · 2026-12-25 20:20

- [硅基守望完成近亿元天使轮融资](<https://www.itjuzi.com/investevent/14709838>)  
  硅基守望是一家专注于AI可解释性研究与应用的创新公司，致力于将模型内部机制的研究转化为可部署的AI可控与优化能力。为大模型与智能体提供覆盖上线前风险测评、运行时监测和事后审计溯源的全生命周期安全解决方案。通过洞察模型内部状态与意图信号…  
  IT桔子 · 2026-12-25 18:28

- [美心通完成3000万元天使轮融资，东吴创业投资独家投资](<https://www.itjuzi.com/investevent/14710832>)  
  美心通是一家专注于电子信息产业研发、制造与技术服务的高科技企业。聚焦新一代信息技术、人工智能算力、高速网络、光通信、医疗电子及智能终端等产业方向，致力于打造集技术研发、产品设计、工程开发、供应链整合、生产制造、品质管理及交付服务于一体…  
  IT桔子 · 2026-12-25 17:33

- [MemStera获得250万欧元Pre-种子轮融资](<https://www.itjuzi.com/investevent/14710801>)  
  MemStera 专注研发面向 AI 基础设施的原生光子内存平台。其方案将集成光子技术与磁存储结合，依靠光脉冲直接读写纳米磁比特，无需光电转换，具备非易失、低功耗、高带宽潜力，有望突破传统算力架构的内存墙难题。产品面向光子处理器、高性…  
  IT桔子 · 2026-12-25 14:34

- [曝字节跳动Seed吴永辉即将离职](<https://www.pedaily.cn/first/202440.shtml>)  
  据外媒援引知情人士报道，字节跳动大模型部门原负责人吴永辉即将离开公司。吴永辉已向员工告知这一决定，理由为“个人原因”，字节跳动尚未就此发布正式公告。值得注意的是，约两周前，字节跳动刚完成新一轮组织调整。12月8日，字节跳动CEO梁汝波…  
  投资界 · 2026-12-25 08:58

- [曜智光科一年完成两轮融资](<https://www.itjuzi.com/investevent/14710681>)  
  曜智光科聚焦于设计与制造面向未来AI光芯片的三维光网络/光波导神经网络计算单元，并以先进制造工艺为基底，融合量子计算、类脑计算与存算一体化等前沿概念，构建颠覆性的人工智能光算力平台。近日，曜智光科宣布，公司在一年内完成两轮融资，累计获…  
  IT桔子 · 2026-12-24 13:01

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [GPT-6.2 Cyber](<https://www.producthunt.com/products/openai>)  
  OpenAI's security model for exploits, patches and binaries  
  Product Hunt · English · 2026-12-22 04:51

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
