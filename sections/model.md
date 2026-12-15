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

## 相关资讯 · 108 条

- [刷新性能纪录！全国产超节点发布，瞄准 10万亿级大模型训推需求丨大咖星选](<https://www.163.com/dy/article/LE7T610M0519DDQ2.html>)  
  网易科技频道 · 网易号 · 2026-12-16 00:33

- [AI数据中心电力革命带火功率半导体！伯恩斯坦看好英飞凌\(IFNNY.US\)、瑞萨\(R](<https://www.163.com/dy/article/LE7RFNA205198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-16 00:03

- [甲骨文：提前交付 OpenAI 超级数据中心，预计 2028 财年下半年现金流转正](<https://www.ithome.com/1/042/490.htm>)  
  IT之家 12 月 15 日消息，甲骨文近日召开 2027 财年第二季度财报电话会议，该公司联席 CEO Clay Magouyrk 透露，位于美国得克萨斯州阿比林的数据中心（归属 OpenAI“星际之门”计划）现已全面交付，共部署…  
  IT之家 · 2026-12-15 23:01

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

- [GPT6.3之后，机器人大脑公司还值那么多钱吗？](<https://www.tmtpost.com/8241462.html>)  
  1. GPT-6.3开始操控真实机器人，机器人大脑公司的平台溢价正在松动。未来真正值钱的，将是数据、场景、工程能力和复制效率。  
  钛媒体 · 2026-12-15 17:46

- [Perplexity AI获得战略投资](<https://www.itjuzi.com/investevent/14709951>)  
  Perplexity AI是一家智能对话式搜索引擎提供商，专注于开发基于AI聊天的对话搜索引擎，使用大型语言模型\(OpenAI API\)和搜索引擎，提供问题答案。致力于改进人们发现和共享信息的方式。近日，Perplexity AI获得…  
  IT桔子 · 2026-12-15 14:16

- [GPT-6.3靠写代码“拍片”，冯骥直呼“惨绝人寰”，专业视频模型的护城河还](<https://www.163.com/dy/article/LE6547E60514R9P4.html>)  
  网易科技频道 · 网易号 · 2026-12-15 08:13

- [Google 在多国推出 Gemini 智能体，Gemini 4 Live 全球上线后台任务](<https://the-decoder.com/googles-new-gemini-agent-and-gemini-4-live-turn-ai-into-an-autonomous-assistant/>)  
  Google 开始在美国、加拿大、澳大利亚和韩国的 Android、iOS、macOS、Windows 和网页端推出新的 Gemini agent，明年年初将扩展到更多国家。  
  The Decoder：AI News（RSS） · 2026-12-15 02:52

- [OpenAI内部数据揭示，上代模型有多失败](<https://36kr.com/p/4112011850139145?f=rss>)  
  就在OpenAI为上一代旗舰模型的糟糕表现公开致歉，并拿出3倍使用额度试图挽回付费用户的同一天，一系列最新曝光的内部财务数据，揭示了这家人工智能巨头为何如此急于翻篇。 当地时间周五（12月11日），距离上一代旗舰模型GPT-6.2 Astr  
  36氪 · 2026-12-14 20:13

- [OpenAI：6.3 带领 GPT 口碑回暖，ARR 能回来了吗？](<https://36kr.com/p/4112016781461000?f=rss>)  
  周末 GPT 6.3 发布，这次只针对 Astra 进行了迭代，Sol 最新还是 6.2。对于 GPT 6.3 的实际效果提升，口碑实现快速回暖。那么 GPT 6.3 Astra 到底提升在什么地方？背后原理是什么？以及对相关产业的影响？  
  36氪 · 2026-12-14 20:11

- [AI进入企业的难题，酷特智能解决了](<https://36kr.com/p/4111800356472325?f=rss>)  
  2026年，大模型和智能体正在从办公场景走向真实的制造业现场。 面对订单延期、物料短缺、生产排程冲突等问题，AI已经能够帮助企业分析数据、识别异常，并在短时间内提出调整方案。但难点在于，一张订单牵涉采购、仓储、生产、财务等多个环节，补货建议  
  36氪 · 2026-12-14 20:02

- [资本退烧、路线重估、商业造血，2026年具身智能开启自我校准](<https://36kr.com/p/4111922337924865?f=rss>)  
  编者按： 2026年是商业世界充满变量的一年。具身智能的商业化探路、大模型的技术跃进、现制咖啡的万店洗牌……各个产业赛道都在经历不同程度的结构之变。连线Insight推出年终盘点专题策划“行业年终考”，此篇为第一期，聚焦具身智能赛道。 过去  
  36氪 · 2026-12-14 19:14

- [GPT-6.3 Astra很强，但我觉得很多人高估了它](<https://36kr.com/p/4111937351747331?f=rss>)  
  这两天，关于GPT-6.3 Astra的实测看了不少，很多人的评价非常高，甚至有人开始担心自己所在的行业还能存在多久。《黑神话：悟空》制作人冯骥看完相关实测后，也用“惨绝人寰”四个字来形容自己的感受。 但冷静下来想一想，这一次，GPT-6.  
  36氪 · 2026-12-14 19:07

- [全球科技巨头，想要英伟达之外的算力答案](<https://36kr.com/p/4111937044842240?f=rss>)  
  过去的一个月内，或许是大模型浪潮爆发以来第一次，英伟达需要向外界极力证明——它的客户仍然需要它。从黄仁勋因出轨事件辞职开始，有关客户流失的疑虑就开始笼罩在这家全球算力龙头之上。 “任何有关我们的客户（需求）正在流失的论调，都完全不是真的。客  
  36氪 · 2026-12-14 19:06

- [影视行业的AI新战事：谁在重仓，谁在借力，谁在观望？](<https://36kr.com/p/4111930341852673?f=rss>)  
  上周六，《黑神话：悟空》制作人冯骥在体验了 OpenAI 最新发布的新一代旗舰通用模型 GPT-6.3 Astra 后，给出了这样的评价。 该模型首次支持直接识别动态画面与声音，能将语音、环境音效与画面动作实现对齐理解，不再依赖单纯的文字转  
  36氪 · 2026-12-14 19:00

- [GPT-6.3 Astra刷屏，LLM正在吞噬视频模型](<https://36kr.com/p/4111869452637833?f=rss>)  
  过去两年，AI 圈有一个有趣的景象：嘴上谈着 AGI，手里全在卷 Coding。 OpenAI 重仓 Codex，Anthropic 靠 Claude Code 做出爆款，国内大厂也在编程榜单上贴身肉搏。 Coding 的价值早已是行业共识  
  36氪 · 2026-12-14 18:03

- [觅跃科技品牌升级背后：出海竞争正在转向系统与运营深度](<https://36kr.com/p/4111831475701507?f=rss>)  
  近两年，中国企业出海买技术工具变得前所未有地容易。 比如，刷一张卡就能在Shopify上搭起独立站，按月付费就能用上Klaviyo做邮件营销，调一个API就能把最新的大模型接进内部系统。 但工具买回来之后，麻烦才刚刚开始。 很多出海团队都有  
  36氪 · 2026-12-14 17:58

- [Tacit Labs获得4800万美元A轮融资](<https://www.itjuzi.com/investevent/14709907>)  
  Tacit Labs是一个AI 生命科学前沿数据实验室，主张 "建模科学家，而不只是建模科学"，联合数百名执业科学家，把药物研发中难以言传的专家判断、实验决策与历史项目轨迹，转化为大模型可训练、可评测的任务与学习环境。其首个公开成果…  
  IT桔子 · 2026-12-14 17:02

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

- [Vercel AI Gateway 上线 OpenAI GPT-6.3 Astra](<https://vercel.com/changelog/gpt-6-3-astra-now-available-on-ai-gateway>)  
  OpenAI 的 GPT-6.3 Astra 现已通过 Vercel AI Gateway 提供，模型名为 openai/gpt-6.3-astra，主打编码、工程和专业工作，前端设计、长项目跟进和减少不必要拒绝均有改进。  
  Vercel AI 动态 · 2026-12-11 08:00

- [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>)  
  Mozilla reported finding 146 Firefox bugs in about three weeks of testing with GPT-6 Cyber. Its browser engineers ass…  
  OpenAI · 2026-12-11 08:00

- [Reconstructing molecular structures with AI](<https://openai.com/index/reconstructing-molecular-structures-with-ai>)  
  OpenAI and Ligo Biosciences built CryoAnalysisBench to test AI on 100 cryo-EM tasks. GPT-6.2 Astra matched expert res…  
  OpenAI · 2026-12-10 16:00

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [OpenAI 发布 textGrain 文本水印论文：删改 20% 单词后识别率降至 47.26%](<https://www.ithome.com/1/039/655.htm>)  
  OpenAI 联合宾夕法尼亚大学、耶鲁大学研究人员发布论文，详细介绍文本水印方法 textGrain。该方法把水印建模为熵正则化的最优传输问题，通过词表分块降低计算量并兼容推测采样；在未经编辑的 GPT-5.4 水印文本中检测率约 90%，随机删除 20% 单词后降至 47.26%，高于 SynthID-Text 的 43.45% 和 TextSeal 的 38.78%。  
  IT之家·人工智能 · 2026-12-10 10:27

- [微软 CEO 纳德拉：盲目追求最强 AI，就像修了铁路却没有目的地](<https://www.ithome.com/1/039/627.htm>)  
  微软 CEO 萨提亚·纳德拉在博文《智能的两大前沿》中提出，AI 进步分为构建智能与利用智能两条路径，后者是以尽可能低成本获得可验证业务成果的“成本与结果前沿”。他认为缺乏经济性支撑的能力提升如同修了铁路却没有目的地，企业应先看 AI 费用账单，路由、分类等范围明确的选择可用响应仅需几毫秒的决策模型，不必把每项任务都交给大模型。  
  IT之家·人工智能 · 2026-12-10 10:06

- [摩根大通成立 AI 市场实验室，研发预测价格走势的基础模型](<https://www.ithome.com/1/039/601.htm>)  
  摩根大通成立“AI 市场实验室”，由纽约大学教授陈曦领衔，研发能从海量市场数据中学习、预测价格走势的基础模型。该实验室将探索 Transformer 与状态空间模型等架构，把预测用于做市、库存管理和风险对冲，并依托云计算与自有 GPU 集群保持精干架构。  
  IT之家·人工智能 · 2026-12-10 08:44

- [CMU 推出 Safety Nudges 浏览器扩展，在 ChatGPT 和 Claude 对话中实时提示潜在风险](<https://blog.ml.cmu.edu/2026/12/09/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/>)  
  CMU 团队发布 Safety Nudges，一款 Chrome 扩展，用另一个提供商的外部 LLM 审查 ChatGPT 和 Claude 的对话，按 14 类风险（含过度自信、潜在幻觉、谄媚、拟人化语言、隐私风险）给出上下文警告、风险等级和证据片段。  
  CMU：Machine Learning Blog · 2026-12-10 08:07

- [Datasette 新插件 datasette-llama-server：在数据工具里跑本地 Qwen 模型](<https://simonwillison.net/2026/Dec/9/running-local-llms/>)  
  Simon Willison 发布 Datasette 新插件 datasette-llama-server，通过 llama.cpp 的 llama-server 子进程在本地提供模型，并可由 Datasette Agent 调用。  
  Simon Willison 博客 · 2026-12-10 07:56

- [OpenAI 公布 ChatGPT 单次查询能耗：中位数耗电约 0.33 瓦时](<https://www.ithome.com/1/039/579.htm>)  
  OpenAI 发布报告，公布 2026 年 7 月处理一次 ChatGPT 或 Codex 查询的能耗估算：中位数耗电 0.33 瓦时、数据中心现场耗水 0.002 毫升，平均值则分别达 2.9 瓦时和 0.97 毫升。报告称 3 月至 7 月单次查询平均耗电下降 27%、数据中心平均耗水下降 49%，主要归功于软件优化。研究仅覆盖一个月、略高于四分之一的推理算力，电网用水与碳排放数据仅限美国。  
  IT之家·人工智能 · 2026-12-10 07:01

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
