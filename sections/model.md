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

## 相关资讯 · 115 条

- [国产大模型跻身大模型综合能力榜单前列](<https://www.163.com/dy/article/LE61FAPD0514R9M0.html>)  
  网易科技频道 · 网易号 · 2026-12-15 07:09

- [Cloudflare\(NET.US\)与领先AI实验室签署超86亿美元算力协议](<https://www.163.com/dy/article/LE60A8MU05198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-15 06:49

- [Google 在多国推出 Gemini 智能体，Gemini 4 Live 全球上线后台任务](<https://the-decoder.com/googles-new-gemini-agent-and-gemini-4-live-turn-ai-into-an-autonomous-assistant/>)  
  Google 开始在美国、加拿大、澳大利亚和韩国的 Android、iOS、macOS、Windows 和网页端推出新的 Gemini agent，明年年初将扩展到更多国家。  
  The Decoder：AI News（RSS） · 2026-12-15 02:52

- [Anthropic Offers Rare Interest-Cost Subsidy for Data Center Debt](<https://www.bloomberg.com/news/articles/2026-12-14/terawulf-offers-5-25-billion-junk-bond-for-anthropic-ai-project>)  
  Bloomberg · 2026-12-14 21:53

- [曝 OpenAI 计划在美国得州新建数据中心，地已经租到](<https://www.ithome.com/1/041/779.htm>)  
  IT之家 12 月 14 日消息，据外媒 Semafor 今天报道，OpenAI 正计划在美国得克萨斯州新建数据中心项目，所用土地租自一个靠水力压裂业务发家的亿万富豪家族，该家族与保守派政治势力关系密切。 据报道，该计划名为“Proj…  
  IT之家 · 2026-12-14 21:48

- [OpenAI内部数据揭示，上代模型有多失败](<https://36kr.com/p/4112011850139145?f=rss>)  
  就在OpenAI为上一代旗舰模型的糟糕表现公开致歉，并拿出3倍使用额度试图挽回付费用户的同一天，一系列最新曝光的内部财务数据，揭示了这家人工智能巨头为何如此急于翻篇。 当地时间周五（12月11日），距离上一代旗舰模型GPT-6.2 Astr  
  36氪 · 2026-12-14 20:13

- [OpenAI：6.3 带领 GPT 口碑回暖，ARR 能回来了吗？](<https://36kr.com/p/4112016781461000?f=rss>)  
  周末 GPT 6.3 发布，这次只针对 Astra 进行了迭代，Sol 最新还是 6.2。对于 GPT 6.3 的实际效果提升，口碑实现快速回暖。那么 GPT 6.3 Astra 到底提升在什么地方？背后原理是什么？以及对相关产业的影响？  
  36氪 · 2026-12-14 20:11

- [字节发布 3D 生成大模型 Seed3D 3.0，支持最高 4K 几何分辨率、8K 纹理分辨率](<https://www.ithome.com/1/041/766.htm>)  
  IT之家 12 月 14 日消息，字节今晚发布新一代 3D 生成大模型 Seed3D 3.0，相比上一代模型，其在几何与纹理材质上的表现更加精细， 支持最高 4K 的几何分辨率和 8K 的纹理分辨率 ，同时 Seed3D 3.0 针对…  
  IT之家 · 2026-12-14 20:08

- [AI进入企业的难题，酷特智能解决了](<https://36kr.com/p/4111800356472325?f=rss>)  
  2026年，大模型和智能体正在从办公场景走向真实的制造业现场。 面对订单延期、物料短缺、生产排程冲突等问题，AI已经能够帮助企业分析数据、识别异常，并在短时间内提出调整方案。但难点在于，一张订单牵涉采购、仓储、生产、财务等多个环节，补货建议  
  36氪 · 2026-12-14 20:02

- [DeepSeek V4.1 Flash-1214 发布：Agent 能力全面提升，强化长程复杂任务执行能力](<https://www.ithome.com/1/041/764.htm>)  
  IT之家 12 月 14 日消息，DeepSeek 今晚公布了 DeepSeek-V4.1-Flash-1214 更新。 据介绍，DeepSeek V4.1 Flash 通过英伟达和昇腾 950DT 联合训练，现已迭代至最新版本 De…  
  IT之家 · 2026-12-14 19:49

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

- [AI如此强大，但大众并没有真正拥有它](<https://www.tmtpost.com/8239426.html>)  
  陈大年认为，云端大模型实现不了AI普惠，本地模型才是AI真正普惠人类的唯一出路。  
  钛媒体 · 2026-12-14 16:46

- [元材新界累计融资超亿元](<https://www.itjuzi.com/investevent/14709861>)  
  元材新界是一家 AI4M 材料物理智能引擎服务商。致力于打造 AI 原生材料研发产线，依托跨尺度物理模型与多智能体强化学习，实现材料性能预测与高通量材料筛选，复合材料预测精度显著优于通用大模型。近日，元材新界完成近亿元人民币种子+轮（…  
  IT桔子 · 2026-12-14 14:02

- [GPT-6.3 冲击波，又让这几个行业开始震颤了](<https://36kr.com/p/4111505496770309?f=rss>)  
  只花 1.75 美元，等上 10 分 13 秒，你就能得到一只解剖结构完整、表面肌理细腻的 3D 霸王龙。 这是 12 月 11 日，OpenAI 发布旗舰模型 GPT-6.3 Astra 后，开发者社区里最出圈的一组实测。 同样的提示词、  
  36氪 · 2026-12-14 11:53

- [被梁文锋震撼到重建80%基建，昨夜闫俊杰团队魔改DeepSeek塞进自家套餐：成本降72%](<https://36kr.com/p/4111481546819078?f=rss>)  
  两年前，DeepSeek 横空出世，惊艳全球，也让 MiniMax 创始人闫俊杰陷入反思：为什么自己没能做得那么好？ 两年后，闫俊杰的团队却反过来 给 DeepSeek 做起了推理优化 ，甚至将这位劲敌的模型塞进了自家的付费订阅套餐。 这场  
  36氪 · 2026-12-14 11:02

- [AI没有围墙，巨头困于内卷](<https://36kr.com/p/4111461613688453?f=rss>)  
  现如今，旗舰模型的性能虽然愈发强悍，但没有一家AI企业稳坐“铁王座”。 2026年11月，Anthropic以超800亿美元募资额上市，创史上规模最大IPO纪录，并且上市首日收盘大涨17%，一时风光无两。然而，谷歌于11月19日推出的Gem  
  36氪 · 2026-12-14 10:53

- [MiniMax让SSD参与AI推理，个人AI PC终于要迎来春天了？](<https://36kr.com/p/4111457391400577?f=rss>)  
  前段时间，小雷写过一篇关于内存涨价的文章，为了喂饱数据中心里的AI算力怪兽，美光、三星、SK海力士纷纷把更多产能倾斜给利润更高的HBM（高带宽显存）和服务器内存，连带着消费级DRAM的价格也涨得飞起。 而在本地端， 虽然端侧大模型喊了好几年  
  36氪 · 2026-12-14 10:51

- [Karman获得3.2亿美元B轮融资](<https://www.itjuzi.com/investevent/14709820>)  
  Karman是一家热管理技术服务商，公司最初以火箭同源涡轮机械打造自包含电驱动工业热泵 Thermal01，目标替代工厂天然气锅炉；随着 AI 数据中心功率密度飙升，团队把同一套高速压缩机与热搬运能力转向散热，推出模块化 10 MW…  
  IT桔子 · 2026-12-14 10:44

- [海纳智冷获得战略投资](<https://www.itjuzi.com/investevent/14709816>)  
  海纳智冷聚焦高性能芯片热管理，面向AI数据中心、具身机器人、低空飞行器及商业航天等领域提供新一代热管理解决方案。近日，海纳智冷获得战略投资，联想创投投资。  
  IT桔子 · 2026-12-14 10:30

- [20min做出网页版“王者荣耀”，GPT-6.3这次是真藏不住了](<https://36kr.com/p/4110418052798080?f=rss>)  
  这个周末，科技圈被同一个模型刷了屏。 猎豹移动董事长傅盛发了个实测：20 分钟，让 GPT-6.3 Astra 自己调用多个智能体并行干活，做出一个网页版的"王者荣耀"。他上个月用 Claude Fable 5.2 干同样的活，花了一整晚，  
  36氪 · 2026-12-14 10:03

- [跌破发行价后，MiniMax靠一个模型翻身了](<https://36kr.com/p/4111250686133763?f=rss>)  
  12月10日，MiniMax股价收涨约6%。从11月25日开始，这家AI（人工智能）大模型公司的股价反弹，累计涨幅已超110%。 瑞银、摩根士丹利等机构给予MiniMax买入评级。社交平台上，部分开发者对MiniMax创始人闫俊杰的称呼从“  
  36氪 · 2026-12-14 09:56

- [连王兴兴都看好的太空算力，究竟谁是这个赛道的隐形冠军？](<https://36kr.com/p/4110091918923650?f=rss>)  
  宇树科技创始人王兴兴，近期在国际人工智能开放创新会议上表示，个人非常看好太空算力。 他给出的理由超出算力本身：未来可以把纯粹用于计算的火箭或飞船送向更远处，“人类的肉体也许出不去，但文明可以先一步走向星际”。 一家机器人公司的CEO为太空算  
  36氪 · 2026-12-14 08:48

- [OpenAI据悉计划最早于2027年初做好上市准备](<https://www.pedaily.cn/first/200275.shtml>)  
  据报道，OpenAI已私下向IPO行业人士透露，公司对2027年上半年实现上市持乐观态度，并力争最早于2027年初做好上市准备。此前，OpenAI首席财务官萨拉•弗莱尔及总裁格雷格•布罗克曼均曾公开表示，公司可能于2027年上市。 目…  
  投资界 · 2026-12-14 08:10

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

- [Lucidean获得4400万美元A轮融资](<https://www.itjuzi.com/investevent/14709797>)  
  Lucidean是一家AI网络光互联技术研发商，其 CohZero 平台在保留 IMDD 简单性与低功耗包络的同时，提供相干级链路预算，让超大规模数据中心无需改造现有网络即可提升传输距离与速率。近日，Lucidean获得4400万美元…  
  IT桔子 · 2026-12-11 18:14

- [Vercel, Plaid Take IPO Steps; Anthropic’s ‘Culture-Fit’ M&amp;A Process](<https://www.theinformation.com/articles/vercel-plaid-take-ipo-steps-anthropics-culture-fit-m-a-process>)  
  The Information · 2026-12-11 08:40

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
