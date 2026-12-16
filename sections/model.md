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

## 相关资讯 · 90 条

- [火山引擎透露豆包工作最新进展：豆包大模型日均词元调用量超400万亿](<https://www.163.com/dy/article/LE9GTC0105506BEH.html>)  
  网易科技频道 · 网易号 · 2026-12-16 15:37

- [OpenAI合作方Goodfire融资2亿美元 估值21亿美元 Salesforce跟投](<https://www.163.com/dy/article/LE9GN9620511A0EF.html>)  
  网易科技频道 · 网易号 · 2026-12-16 15:36

- [国产 GPU 训练性能逼近国际主流：天数智芯完成具身智能模型 2 万步零中断训练](<https://www.ithome.com/1/042/751.htm>)  
  IT之家 12 月 16 日消息，据《科创板日报》报道，国内通用 GPU 及 AI 算力系统厂商天数智芯完成具身智能强化学习框架 RLinf 适配，相关代码已正式 合入 RLinf 官方主线 。 开发者可直接使用官方训练示例，在天数智…  
  IT之家 · 2026-12-16 14:44

- [字节：大模型业务 ARR 突破 500 亿元，豆包大模型日均 Token 调用量超 400 万亿同比增长 6 倍](<https://www.ithome.com/1/042/722.htm>)  
  IT之家 12 月 16 日消息，字节跳动今日在 FORCE 原动力大会上宣布，截至今年 12 月， 豆包大模型日均 Token 调用量超过 400 万亿 ，同比去年增长 6 倍。截至 11 月底， 字节跳动的大模型业务 ARR （I…  
  IT之家 · 2026-12-16 14:31

- [复创智源完成种子轮融资，以生物智药大模型重构抗体研发](<https://www.pedaily.cn/first/200867.shtml>)  
  上海复创智源科技有限公司12月16日完成种子轮融资，由复旦科创领投，浦东创投共同领投，德同资本、仟港汇跟投。资金将用于MOBIUS生物智药大模型研发、自动化实验平台搭建及团队建设，加速创新抗体与生物药的研发转化，该公司依托跨学科团队打…  
  投资界 · 2026-12-16 14:04

- [OpenAI 最强 AI 模型再秀惊人能力，GPT-6.3 Astra 实测 20 分钟还原碎纸文件](<https://www.ithome.com/1/042/665.htm>)  
  IT之家 12 月 16 日消息，OpenAI 最强 AI 模型 GPT-6.3 Astra 一经问世，就展现了超乎想象的能力，比如快速搭建 3D 游戏、建模， 甚至可通过分析声音或动作轨迹判断用户写的字 。 根据 OpenAI 前员…  
  IT之家 · 2026-12-16 12:01

- [Irregular获得2亿美元天使轮融资](<https://www.itjuzi.com/investevent/14710032>)  
  Irregular是一家AI安全测试服务提供商，专注为头部 AI 研发机构提供上线前独立风险评估服务。公司搭建物理隔离的仿真沙箱环境，依托自研评测基准，主动测试大模型与自主智能体的网络攻击能力、漏洞挖掘能力、边界逃逸与异常误用风险，提…  
  IT桔子 · 2026-12-16 11:31

- [硬氪独家丨字节芯片业务核心高管施云峰即将离职创业，押注AF分离架构的AI推理芯片](<https://36kr.com/p/4114288714925576?f=rss>)  
  作者 \| 邱晓芬、邓咏仪 编辑 \| 袁斯来、杨轩 硬氪独家获悉，字节跳动芯片业务核心高管施云峰将于2027年1月正式离职，该消息已于今年9月在内部宣布。 多位知情人士告诉硬氪，施云峰正在筹备创业， 方向为基于AF分离架构的AI推理芯片，产品  
  36氪 · 2026-12-16 10:31

- [量化，会成为金融大模型的“Coding”吗？](<https://36kr.com/p/4113381853447681?f=rss>)  
  AI行业正在寻找下一个Coding。 从代码补全到处理复杂的软件开发任务，AI不仅深入程序员的日常工作，编程能力的训练也让大模型智能泛化到了办公、搜索等一系列解决复杂问题的任务上。 自从Agentic RL与Coding去年横空出世，大模型  
  36氪 · 2026-12-16 10:00

- [华尔街Anthropic首批覆盖报告发布，“近乎无限增长、迈向奇点首选”，投行夸得要词穷了](<https://36kr.com/p/4114114728396551?f=rss>)  
  上市一个月之际，Anthropic迎来华尔街投行首批集中覆盖。 截至目前，覆盖Anthropic的全部17家华尔街投行无一例外给予“买入”或“增持”评级，持有和卖出评级均为零，平均目标价为159美元。 其中，高盛、摩根士丹利、摩根大通、花旗  
  36氪 · 2026-12-16 09:47

- [Goodfire, one of OpenAI’s safety auditors, raises $200M at $2.1B valuation](<https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/>)  
  Goodfire, launched in 2024, was one of a handful just hired by OpenAI to help it better understand \(and control\) the pow  
  TechCrunch · 2026-12-16 07:35

- [Dynamic Weird Machine Programming](<https://openai.com/index/dynamic-weird-machine-programming>)  
  OpenAI used GPT-6 Cyber and dynamic weird machine programming to assess an NGINX HTTP/2 vulnerability. Some flaws may…  
  OpenAI · 2026-12-16 02:00

- [How Gemini 4 is helping scientists accelerate their research](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/>)  
  See how Gemini 4 and Google Antigravity are accelerating discovery across quantum physics, protein biology, and scien…  
  Google AI · 2026-12-16 01:30

- [对话开源社区魔搭：不止做中国的Hugging Face](<https://36kr.com/p/4113532254570243?f=rss>)  
  12月12日，2026魔搭开发者大会在上海徐汇西岸艺术中心举办。来自全球30多个国家的6000+开发者报名，Qwen、MiniMax、Google、AMD、Intel、ComfyUI等模型厂商和科技公司同在现场。 大会围绕基础模型、多模态视  
  36氪 · 2026-12-15 21:46

- [物理AI的Scaling，群核从真实世界找答案](<https://36kr.com/p/4113454730069508?f=rss>)  
  12月12日，GPT-6.3 Astra的发布轰动了海内外的具身智能圈。GPT-6.2 Astra版本发布时，在Current Robotics的真机测试中，18项任务的平均成功率只有45.6%，GPT-6.3 Astra将其直接拉到了惊人  
  36氪 · 2026-12-15 20:26

- [支撑AI扩张的钱，没那么好拿了](<https://36kr.com/p/4113417249326848?f=rss>)  
  同样是算力企业，一家“拿”到了钱，另一家却不得不放慢施工脚步。 2026年12月14日，美国算力云企业CoreWeave宣布，完成一笔43亿美元的投资级贷款融资，2032年12月到期。这笔贷款由一份与投资级客户签订的长期合同提供支持，未来将  
  36氪 · 2026-12-15 20:21

- [Anthropic拿下33个买入，Nscale却借不到钱：AI资本的钱开始挑人](<https://36kr.com/p/4113434109527553?f=rss>)  
  12月10日，路透社援引知情人士称，DeepSeek正寻求约2500亿美元估值，计划于2027年2月初递交上海上市申请。四天后的12月14日，Anthropic拿到高盛、摩根士丹利等至少九家券商首次覆盖，全部给出买入，目标价148至175美  
  36氪 · 2026-12-15 20:19

- [GPT-6.3 Astra面世，“会用AI”正在失去价值？](<https://36kr.com/p/4113385738770049?f=rss>)  
  最近GPT-6.3 Astra的相关测试在科技圈快速发酵，“智能相对论”发现，GPT-6.3 Astra甚至能把一张2D的《千里江山图》转化成惟妙惟肖的3D动态视频片段： 从水墨笔触的细腻质感，到山水空间的层次调度，模型对传统美学的理解和动  
  36氪 · 2026-12-15 20:07

- [别再震惊瘫坐了，GPT6.3已经能替我每月省下3000块了](<https://36kr.com/p/4113315275396997?f=rss>)  
  上周末，不少人都在“震惊瘫坐”中度过。 随着Astra6.3的发布，一系列的实测让人大呼“AGI时代到来了”，包括但不限于：看笔杆猜字、听骰盅猜点数、20分钟做出《王者荣耀》、复原圆明园...... 其中最让人“震惊瘫坐”的，还得是看笔杆猜  
  36氪 · 2026-12-15 20:02

- [“大睡”治不好FOBO](<https://36kr.com/p/4113368379966984?f=rss>)  
  最近，一些科技大咖开始尝试给焦虑的AI时代开药方。 最新理论是“大睡”。在看完GPT-6.3 Astra的一系列实测后，《黑神话：悟空》制作人冯骥用“惨绝人寰”四个字形容了自己受到的震撼，并抛出了一套应对指南： 靠AI获得长期竞争优势，基本  
  36氪 · 2026-12-15 19:30

- [ChatGPT正式上线重大改版，Chat与Work合二为一](<https://36kr.com/p/4113327277999622?f=rss>)  
  今天凌晨，ChatGPT 迎来重大改版， Chat 和 Work 正式合二为一！ OpenAI 刚给 GPT-6.3 Astra 写的使用指南，才过了 3 天，第一步就得改了。 12 月 11 日，OpenAI 在更新日志中告诉用户，想用上  
  36氪 · 2026-12-15 19:00

- [从豪威到 Marvell，5 笔大额并购：光互联成为 AI 算力必争之地](<https://36kr.com/p/4113345838716553?f=rss>)  
  到了2026年底时，半导体赛道中又呈现出新信号。 刚进入12月，豪威集团（603501.SH）就披露了拟以84.29亿元收购南京镭芯光电股份有限公司（以下简称“镭芯光电”）99.17%股份的交易公告。而在更早之前，通信设备企业剑桥科技（60  
  36氪 · 2026-12-15 18:59

- [Perplexity AI获得战略投资](<https://www.itjuzi.com/investevent/14709951>)  
  Perplexity AI是一家智能对话式搜索引擎提供商，专注于开发基于AI聊天的对话搜索引擎，使用大型语言模型\(OpenAI API\)和搜索引擎，提供问题答案。致力于改进人们发现和共享信息的方式。近日，Perplexity AI获得…  
  IT桔子 · 2026-12-15 14:16

- [PH今日热榜 \| 2026-12-13](<https://decohack.com/producthunt-daily-2026-12-13/>)  
  Weaver：您主动的人工智能助手，用于处理电子邮件和消息。；GPT-6.3 Astra：OpenAI的新旗舰产品，能够看、听，并且长时间工作。；Tabifai：人工智能可以构建和修复你的网页抓取工具。  
  Product Hunt 中文 · DecoHack · 2026-12-13 15:00

- [OpenAI 详解 Codex 持续模式：GPT-6.3 Astra 可自主推进多步骤任务](<https://www.ithome.com/1/041/080.htm>)  
  OpenAI 详解 Codex 的“持续模式”（Persistent Mode），该模式随 GPT-6.3 Astra 一同推出，让 Codex 无需每步等待提示词即可长时间自主迭代推进目标。该功能默认关闭，需在 ChatGPT 桌面应用设置中开启，激活后推理强度固定；休眠等待期间不消耗 Token，但部分任务可能消耗更多 Token、更快触及额度上限。  
  IT之家·人工智能 · 2026-12-13 08:22

- [OpenAI、Anthropic 前安全员工加入 Encode，推动前沿 AI 立法](<https://www.ithome.com/1/041/079.htm>)  
  前 Anthropic 员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 加入非营利组织 Encode，为 AI 政策提供技术建议，并推动加州 SB 27 等法案限制前沿 AI 研发算力。两人称前东家将竞争置于安全之上；OpenAI 反驳称管理层曾两次暂停前沿模型训练，并因 GPT-6.1 Astra 未达安全标准推迟发布。  
  IT之家·人工智能 · 2026-12-13 08:10

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [OpenAI 详解 Codex Persistent Mode：让 GPT-6.3 Astra 无需反复提示持续工作](<https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/>)  
  OpenAI 详解随 Astra 6.3 模型推出的 Codex Persistent Mode，该模式让 Codex 围绕目标自行持续迭代，不必每一步都等待新提示。  
  The Decoder：AI News（RSS） · 2026-12-13 02:41

- [LangChain 如何用 LangSmith 把 Robin 智能体单线程成本降 42%](<https://www.langchain.com/blog/second-frontier-of-intelligence>)  
  LangChain 复盘了用 LangSmith 为内部通用智能体 Robin 做模型路由的实践：按每条线程首条消息判断任务是否开放，开放任务交给 Claude Opus 5.5，明确任务交给 GPT-6.1 Sol。  
  LangChain：Blog（RSS） · 2026-12-13 02:30

- [OpenAI reportedly sees major revenue slowdown](<https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/>)  
  OpenAI reportedly missed most of its revenue targets in November.  
  TechCrunch · 2026-12-13 01:27

- [OpenAI公布ChatGPT单次查询能耗与用水数据，被指回避数据中心真实影响](<https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures>)  
  OpenAI本周发布技术报告和博客，称单次ChatGPT查询中位耗电0.33瓦时、用水0.002毫升，平均耗电2.9瓦时、碳排放1.5克CO₂当量。报告承认这些数字只衡量单次查询，不含模型训练、芯片制造和数据中心建设，也未反映对社区的具体影响。OpenAI表示因租用算力而缺乏社区层面数据，未来自建数据中心将披露用水用电信息。  
  The Verge：AI（RSS） · 2026-12-13 01:24

- [Why taxing AI energy use could gain steam](<https://www.axios.com/2026/12/11/taxing-ai-energy-gain-steam>)  
  Keep an eye on whether a tax on big data centers' energy use gets traction in the next Congress' AI legislative frenz…  
  Axios · 2026-12-11 21:44

- [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>)  
  Mozilla reported finding 146 Firefox bugs in about three weeks of testing with GPT-6 Cyber. Its browser engineers ass…  
  OpenAI · 2026-12-11 08:00

- [Reconstructing molecular structures with AI](<https://openai.com/index/reconstructing-molecular-structures-with-ai>)  
  OpenAI and Ligo Biosciences built CryoAnalysisBench to test AI on 100 cryo-EM tasks. GPT-6.2 Astra matched expert res…  
  OpenAI · 2026-12-10 16:00

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [Try your Google AI Ultra plan in eligible coding agents](<https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>)  
  Use your Google AI Ultra plan with Gemini 4 in Amp, fx from Vercel, Hermes Agent, omp, OpenClaw, OpenCode, and Pi.  
  Google AI · 2026-12-10 06:30

- [罗福莉公开小米 MiMiMo 技术：7000 亿参数模型仅增 0.74% 参数量，将用于 MiMo-V3](<https://www.ithome.com/1/039/535.htm>)  
  罗福莉公开即将用于 MiMo-V3 的 MiMiMo 技术，基于 HySparse2 架构，把循环机制扩展到约 7000 亿参数的 MoE 语言模型，重复执行自解码器第 2 至 23 层且两次执行仅共享路由专家。  
  IT之家·人工智能 · 2026-12-09 22:45

- [Reflection Robotics 发布机器人基础模型 RM-1，瞄准电子制造一次性学习](<https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/>)  
  Reflection Robotics 推出首个机器人基础模型 RM-1，基于 Transformer，可与数百万现有工厂机械臂兼容，经简短演示即可学会分拣、紧固等任务。公司称其区别于视觉-语言-动作和世界-动作模型，训练数据为数万小时视频，并搭配自研相机系统实现亚毫米精度。Reflection 正与多家大型制造商合作，将模型部署到产线机器人上。  
  TechCrunch：AI（RSS） · 2026-12-09 20:00

- [Google DeepMind 发布 Gemini 4 Live 与 Live Translate，语音首响延迟 0.39 秒](<https://www.marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release/>)  
  Google DeepMind 发布实时语音模型 Gemini 4 Live 和语音翻译模型 Gemini 4 Live Translate。  
  MarkTechPost（RSS） · 2026-12-09 19:34

- [中国信通院 12 月“方升”大模型评测：Claude Fable 5.2 居首，MiniMax M4 成前十唯一国模](<https://www.ithome.com/1/039/458.htm>)  
  中国信通院 12 月“方升”大模型评测显示，Anthropic Claude Fable 5.2 综合能力居首，OpenAI GPT-6.2 Astra 紧随其后，MiniMax M4 以 61.5 分位列第十，是前十中唯一国产模型。  
  IT之家·人工智能 · 2026-12-09 18:58

- [中信建投证券推出“信谛听”AI智数平台，用豆包大模型把机构级投研工具开放给普通投资者](<https://mp.weixin.qq.com/s/7MxMr1Lfzef2-aGCRinM2A>)  
  中信建投证券推出“信谛听”AI智数平台，将策略生成、组合优化、历史回测、业绩归因等机构级投研能力开放给普通投资者。平台以豆包大模型为底座、通过火山引擎 AgentKit 搭建智能体，Alpha 实验工坊支持零代码生成策略并调用20年历史行情、50TB 数据回测，DeepTiming 智能搜索可溯源至研报原文段落。下一步计划升级为面向C端的统一移动端入口，由豆包大模型负责多智能体路由调度。  
  公众号：火山引擎 · 2026-12-09 16:57

- [Artificial Analysis 评测：Nanbeige4.3-3B 成为 20B 总参数以下得分最高的开源权重模型](<https://artificialanalysis.ai/articles/nanbeige4-3-3b-is-the-highest-scoring-open-weights-model-under-20b-total-parameters>)  
  Artificial Analysis 评测显示，Nanbeige4.3-3B 在其 Intelligence Index 得 15 分，是 20B 总参数以下开源权重模型中得分最高的。  
  Artificial Analysis 完整文章（网页） · 2026-12-09 00:00

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
