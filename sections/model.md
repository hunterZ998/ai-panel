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

## 相关资讯 · 128 条

- [GPT-6.3 Astra发酵60小时，口碑大反转，开发者直呼GPT-7](<https://www.163.com/tech/article/LE44SBF800098IEO.html>)  
  网易科技 · 2026-12-14 13:30

- [GPT-6.3影视级大片刷屏，LLM正在吞噬视频模型？](<https://www.tmtpost.com/8239199.html>)  
  这场较量的终局，远非谁“吞噬”谁，而是一场深度的分工与合流。  
  钛媒体 · 2026-12-14 13:20

- [中美大模型差距又拉开了，国产算力要过预训练这一关](<https://www.163.com/dy/article/LE42GHM405118O92.html>)  
  网易科技频道 · 网易号 · 2026-12-14 12:49

- [中美大模型差距又拉开了，国产算力要过预训练这一关](<https://www.tmtpost.com/8239165.html>)  
  国产芯片整轮预训练  
  钛媒体 · 2026-12-14 12:34

- [GPT-6.3 冲击波，又让这几个行业开始震颤了](<https://36kr.com/p/4111505496770309?f=rss>)  
  只花 1.75 美元，等上 10 分 13 秒，你就能得到一只解剖结构完整、表面肌理细腻的 3D 霸王龙。 这是 12 月 11 日，OpenAI 发布旗舰模型 GPT-6.3 Astra 后，开发者社区里最出圈的一组实测。 同样的提示词、  
  36氪 · 2026-12-14 11:53

- [AI没有围墙，巨头困于内卷](<https://www.tmtpost.com/8239126.html>)  
  千亿算力投入却困于内卷  
  钛媒体 · 2026-12-14 11:16

- [AI Agent时代的数据基础设施变革与机会 \| 钛资本人工智能组](<https://www.tmtpost.com/8238816.html>)  
  在"AI模型平权、算力寡头化"的背景下，数据是少数仍留有结构性机会的战场。国内数据要素的制度化走在前列：数据首次可以被确权、估值，并有望质押融资——对一级市场而言，这无异于多出一个新的资产类别。  
  钛媒体 · 2026-12-14 11:13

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

- [消息称苹果 2027 年升级私有云计算服务器：基于 M5 Ultra 强化云端 AI 算力](<https://www.ithome.com/1/041/354.htm>)  
  IT之家 12 月 14 日消息，近期不断有传闻表明，苹果正在推进其“私有云计算”（Private Cloud Compute）基础设施的升级计划。目前的服务器芯片基于 M2 Ultra 打造，但这一局面预计将在 2027 年发生改变…  
  IT之家 · 2026-12-14 10:20

- [20min做出网页版“王者荣耀”，GPT-6.3这次是真藏不住了](<https://36kr.com/p/4110418052798080?f=rss>)  
  这个周末，科技圈被同一个模型刷了屏。 猎豹移动董事长傅盛发了个实测：20 分钟，让 GPT-6.3 Astra 自己调用多个智能体并行干活，做出一个网页版的"王者荣耀"。他上个月用 Claude Fable 5.2 干同样的活，花了一整晚，  
  36氪 · 2026-12-14 10:03

- [跌破发行价后，MiniMax靠一个模型翻身了](<https://36kr.com/p/4111250686133763?f=rss>)  
  12月10日，MiniMax股价收涨约6%。从11月25日开始，这家AI（人工智能）大模型公司的股价反弹，累计涨幅已超110%。 瑞银、摩根士丹利等机构给予MiniMax买入评级。社交平台上，部分开发者对MiniMax创始人闫俊杰的称呼从“  
  36氪 · 2026-12-14 09:56

- [Anthropic CEO 阿莫迪：研发 AI 模型时，我们并不清楚它们的运行机理](<https://www.ithome.com/1/041/338.htm>)  
  IT之家 12 月 14 日消息，Anthropic 首席执行官达里奥 · 阿莫迪（Dario Amodei）是全球最受关注的人工智能风险议题发声人之一。这家以 Claude 大模型闻名的企业，同时也在持续研发更强的 AI 系统，并在…  
  IT之家 · 2026-12-14 09:23

- [连王兴兴都看好的太空算力，究竟谁是这个赛道的隐形冠军？](<https://36kr.com/p/4110091918923650?f=rss>)  
  宇树科技创始人王兴兴，近期在国际人工智能开放创新会议上表示，个人非常看好太空算力。 他给出的理由超出算力本身：未来可以把纯粹用于计算的火箭或飞船送向更远处，“人类的肉体也许出不去，但文明可以先一步走向星际”。 一家机器人公司的CEO为太空算  
  36氪 · 2026-12-14 08:48

- [OpenAI据悉计划最早于2027年初做好上市准备](<https://www.pedaily.cn/first/200275.shtml>)  
  据报道，OpenAI已私下向IPO行业人士透露，公司对2027年上半年实现上市持乐观态度，并力争最早于2027年初做好上市准备。此前，OpenAI首席财务官萨拉•弗莱尔及总裁格雷格•布罗克曼均曾公开表示，公司可能于2027年上市。 目…  
  投资界 · 2026-12-14 08:10

- [一瓶水能聊 23 年，为啥他们都说 AI 费水？](<https://36kr.com/p/4110512196355591?f=rss>)  
  众所周知，AI 数据中心是耗电、耗水的大户。向 ChatGPT 提出一个问题，足足要消耗—— 嗯，0.002 毫升水。 这个多少有些反直觉的数字，出自 OpenAI 发布的 18 页报告《Inference Water and Energy  
  36氪 · 2026-12-13 18:30

- [AI开始自己造科研工具了！GPT-6.2啃下诺奖技术几周苦活](<https://36kr.com/p/4110163670681093?f=rss>)  
  给AI装上人类的科研软件，它反而慢了一倍。 12月10日，OpenAI公布了一项新研究，主角是GPT-6.2 Astra。 手边没有专用软件，它自己写代码，从显微镜影像里拼出了蛋白质的3D结构。 Astra重建的20S蛋白酶体（左，青色），  
  36氪 · 2026-12-13 12:35

- [升级版黎曼猜想被AI证明！OpenAI连甩12篇论文攻向数学圣杯，MIT数学家火速核验](<https://36kr.com/p/4109996474893827?f=rss>)  
  前脚刚发完GPT-6.3，OpenAI后脚又给数学界投下了一枚重磅炸弹，连夜挂出了12篇数学手稿，挑战多个超级难题！ 智东西12月13日报道，今早，OpenAI在GitHub上一次性公开了 12篇数学手稿及配套Lean形式化证明材料 ，声称  
  36氪 · 2026-12-13 09:51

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

- [刚刚，GPT-6.3 Astra 深夜掀桌！审美在线、额度爆涨，网友：该叫 GPT-7](<https://36kr.com/p/4108553687549700?f=rss>)  
  OpenAI 成立十一周年之际，新一代旗舰模型 GPT-6.3 Astra 刚刚正式发布。 新模型全面升级了编程、视觉设计和专业工作等方面的表现，同时还首次具备原生音视频理解能力，并引入 「持续模式」（Persistent Mode）， 允  
  36氪 · 2026-12-12 09:28

- [GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2](<https://36kr.com/p/4108533341095683?f=rss>)  
  鹭羽 发自 凹非寺量子位 \| 公众号 QbitAI 回应了，OpenAI对6.2翻车的回应来了—— 刚刚，OpenAI正式发布新一代旗舰模型 GPT-6.3 Astra ！ 官方号称迄今为止 最强的端到端任务模型 ，主打编程、视觉设计和专业  
  36氪 · 2026-12-12 09:14

- [9点1氪丨苹果推出托管式分期购iPhone机制，逾期未还款手机将受限；OpenAI或于2027年初IPO；B站因电诈问题被约谈](<https://36kr.com/p/4108550207473416?f=rss>)  
  今日热点导览 Anthropic CEO：黄仁勋、扎克伯格不懂AI Meta宣布推出“大脑感知解码器” 羽绒服抽检充绒量不足，知名户外品牌火柴棍被消协点名 山姆回应闲鱼150元开会员：无法进店不予负责 财政部拟于12月18日续发1100亿元  
  36氪 · 2026-12-12 09:13

- [GPT-6.3 Astra](<https://www.producthunt.com/products/openai>)  
  OpenAI's new flagship that sees, hears and works for hours  
  Product Hunt · English · 2026-12-12 05:25

- [OpenAI Releases New GPT-6.3 Astra AI Model Amid Year-End Revenue Push](<https://www.wsj.com/tech/ai/openai-releases-new-gpt-6-3-astra-ai-model-amid-year-end-revenue-push-02b055e9?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-12 04:20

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

- [Baseten Model APIs 通过 Armadin 零数据保留独立审计](<https://www.baseten.co/blog/audited-zero-data-retention-for-inference>)  
  Armadin 于 12 月 9 日完成对 Baseten Model APIs 的独立审计，覆盖服务路径梳理、源码与基础设施审查，以及带标记提示词的实测。Baseten 默认不将模型输入输出写入持久存储，KV cache 存于易失内存并设 24 小时 TTL，部署日志默认保留 30 天；Dedicated Inference 的审计仍在进行中。  
  Baseten 工程博客（网页） · 2026-12-11 04:09

- [Black Forest Labs 发布首个语言模型 Flung 8B，用 Flux 扩散思路做文本生成](<https://the-decoder.com/black-forest-labs-releases-flung-8b-its-first-language-model-built-with-its-flux-image-generation-technique/>)  
  Black Forest Labs 发布首个语言模型 Flung 8B，把 Flux 图像生成的扩散思路用到文本上，按 128 token 分块并行生成，最快平均每次 6.5 个 token。  
  The Decoder：AI News（RSS） · 2026-12-11 03:35

- [Amazon 审计 AutomationBench：40% 公开任务存在缺陷](<https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark>)  
  Amazon 用 GPT-5.6 luna/sol 与 Claude Opus 4.8 在 Codex CLI、Claude Code 及 Zapier 官方 harness 下执行超 3.2 万次 rollout，审计 AutomationBench 的 600 个公开任务，发现 40% 存在缺陷，主要集中在验证器和指令上。  
  Amazon Science（RSS） · 2026-12-11 03:34

- [Baseten 推出工作负载身份联合，无需长期 API key 即可调用模型](<https://www.baseten.co/blog/let-go-of-long-lived-api-keys-with-workload-identity-federation>)  
  Baseten 为 Model APIs、Dedicated Inference、Sandboxes 和 Training Jobs 支持工作负载身份联合（WIF），工作负载可用 AWS、Google Cloud 或 GitHub Actions 签发的令牌换取短期访问令牌，无需保存静态 API key。  
  Baseten 工程博客（网页） · 2026-12-11 03:15

- [NVIDIA 详解 Nemotron 3 与 3.5 背后的开放训练数据](<https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models>)  
  NVIDIA 在 Hugging Face 博客中介绍了 Nemotron 3 与 3.5 系列模型背后的训练数据及其构建方式。Nemotron 3 Nano、3 Super、3 Ultra 和 3.5 Super VL 在 Artificial Analysis 开放度指数上均得 83 分，Mozilla 报告称 Nemotron 是唯一公开部分训练数据的模型家族。  
  Hugging Face 社区博客 · 2026-12-11 03:15

- [Baseten 详解 LLMjacking 时代的 API key 安全实践](<https://www.baseten.co/blog/api-key-best-practices-in-the-age-of-llmjacking>)  
  Baseten 发布 API key 安全最佳实践，应对攻击者用自主智能体窃取长期凭证、盗用 LLM token 的 LLMjacking 风险。新 key 自 2026 年 11 月 9 日起带 b10\_ 前缀便于扫描检测，12 月 15 日起泄露的个人 key 将被自动吊销；个人 key 闲置 30 天自动吊销，新个人 key 有效期须在 90 天内。  
  Baseten 工程博客（网页） · 2026-12-11 03:14

- [英国上诉法院裁定 Getty 诉 Stability AI 败诉，模型权重本身不构成侵权副本](<https://the-decoder.com/uk-court-rules-ai-model-weights-arent-an-infringing-copy/>)  
  英国英格兰及威尔士上诉法院一致驳回 Getty Images 的上诉，认定 Stable Diffusion 导入英国的模型权重不属于侵权副本。理由是英国 1988 年版权法的进口与分发条款一般只适用于实体物，且模型本身既不含完整照片也不含其实质性部分。法院同时强调，若模型被证明存储了受版权作品，或预装在设备上进口，结果可能不同。  
  The Decoder：AI News（RSS） · 2026-12-11 03:01

- [时代周刊年度人物Dario Amodei被诉为盗版主谋](<https://www.404media.co/times-person-of-the-year-dario-amodei-is-a-piracy-kingpin/>)  
  音乐行业主要公司本周对Anthropic提起的诉讼指控，CEO Dario Amodei在OpenAI和Anthropic任职期间亲自批准并指导从LibGen等盗版网站批量下载受版权保护的数据用于模型训练。诉讼称其内部团队曾认定此举“公然违反版权”，而Anthropic目前估值接近2万亿美元，上市后股价上涨22%。  
  404 Media（RSS） · 2026-12-11 02:56

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
