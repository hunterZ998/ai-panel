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

## 相关资讯 · 93 条

- [让每一度电更有价值：协鑫能科的算电协同新路径](<https://36kr.com/p/4134126666786563?f=rss>)  
  多用户绿电直连落地，大规模智算集群陆续开工，抢占AI时代的桥头，绕不开乌兰察布。 这里有风力、光照、凉爽气候和便宜的土地，也有早年数据中心集群攒下的底子，“东数西算”八大枢纽之中，它是最早被算力企业盯上的地方之一。 项目密集落地之后，一个原  
  36氪 · 2026-12-30 14:26

- [算力貔貅用AI串联视频制作、达人带货与投放](<https://36kr.com/p/4122920570884361?f=rss>)  
  一条带货视频的成交成本涨了，品牌该换个达人，重拍一条视频，还是先查查投手昨天改了什么？ 投手知道每笔广告费花在哪条视频上，客服知道顾客下单前还在犹豫什么。到了下一轮拍摄，两边的信息却未必能同时传到创作者手里。 碧橙数字集团旗下的算力貔貅（C  
  36氪 · 2026-12-30 14:13

- [科技巨头竞相招聘公关人才，试图说服社区居民接纳数据中心](<https://www.ithome.com/1/049/682.htm>)  
  IT之家 12 月 30 日消息，据《商业内幕》12 月 26 日报道，面对不愿与数据中心为邻的美国民众，科技巨头纷纷 开出高薪招聘公关人才 ，希望说服当地居民接受数据中心落户。 Anthropic、OpenAI、Meta、谷歌、亚马…  
  IT之家 · 2026-12-30 14:05

- [历时 40 天接力：openPangu 打通昇腾 950 与 A3 训推全流程，6 大代码仓开源](<https://www.ithome.com/1/049/681.htm>)  
  IT之家 12 月 30 日消息，公众号“昇腾 CANN”今天（12 月 30 日）发布博文， 宣布 openPangu × 昇腾训推全链路实践代码正式开源。 IT之家注：openPangu（开源盘古）属于盘古大模型家族，基于昇腾（A…  
  IT之家 · 2026-12-30 14:03

- [16GB 内存就能跑：Unsloth 量化阿里 Qwen4 AI 大模型，单张 RTX 5090 每秒狂飙 450 词元](<https://www.ithome.com/1/049/661.htm>)  
  IT之家 12 月 30 日消息，科技媒体 Wccftech 昨日（12 月 29 日）发布博文，报道称 Unsloth 发布了新的 Dynamic v3.5（UD3.5）量化算法，并首发应用于 Qwen4-35B-A3B 的 GGU…  
  IT之家 · 2026-12-30 12:57

- [原力灵机临界点签约共研，回应大模型冲击](<https://www.tmtpost.com/8257564.html>)  
  12月29日的签约仪式后，两位创始人用30多分钟回答了同一个问题，通用大模型冲到面前之后，模型加灵巧手的组合还剩多少空间。  
  钛媒体 · 2026-12-30 11:56

- [甲骨文拟向博通借款 157 亿美元，采购 OpenAI 定制芯片 Jalapeño](<https://www.ithome.com/1/049/591.htm>)  
  IT之家 12 月 30 日消息，据 The Information 今日报道，知情人士透露，甲骨文已安排向博通借款至多 157 亿美元 （IT之家注：现汇率约合 1,049.11 亿元人民币） ，用于采购 OpenAI 定制数据中心…  
  IT之家 · 2026-12-30 11:37

- [实验室排错能力反超 Claude Opus 5.5：月之暗面发布 Kimi 生命科学套件，用 AI 帮科学家破局研发](<https://www.ithome.com/1/049/575.htm>)  
  IT之家 12 月 30 日消息，月之暗面今天（12 月 30 日）发布“Kimi 生命科学”套件，已在 Kimi Work 和 Kimi.com 同步上线。 该套件集成约 20 个专业科研技能，并连接 10 余个生物医学数据库，涵盖…  
  IT之家 · 2026-12-30 11:28

- [谁给英伟达新模型作证？一条「全胜」爆料每小时狂揽7万热度](<https://36kr.com/p/4134115687785993?f=rss>)  
  没有一张跑分表、也没有一行权重链接，X博主仅凭短短一句话与两张旧图，曝出英伟达开源权重模型Nemotron 4在内部基准测试中全胜Claude Fable 5.2，每小时狂揽约7.18万热度冲上飙升榜第9。当网传口径撞上官方「明年初首发、5  
  36氪 · 2026-12-30 11:08

- [千诀科技完成数亿元B1轮融资](<https://www.itjuzi.com/investevent/14711076>)  
  千诀科技是一家专注于具身大脑研发的高科技公司，对标美国初创公司Physical Intelligence，致力于构建自主决策机器人智能体，帮助机器人迈向通用场景。发布了产品级机器人感知与决策大模型。截至目前，千诀的大模型已经在多个场景…  
  IT桔子 · 2026-12-30 10:56

- [AI重塑心理干预方案，心播喵寻求天使轮融资](<https://36kr.com/p/4104378711066369?f=rss>)  
  据项目方介绍，心播喵是国内聚焦主播群体的垂直AI心理服务平台，以“AI重塑心理干预解决方案”为核心思路，通过大模型将隐性的情绪状态转化为可量化、可追踪、可干预的完整服务闭环。目前项目正式启动300万元天使轮融资，计划出让15%股权，资金使用  
  36氪 · 2026-12-30 10:43

- [25 年苹果资深开发者哀叹：GPT-6 等 AI 正瓦解传统软件护城河，明年恐不再手敲代码](<https://www.ithome.com/1/049/498.htm>)  
  IT之家 12 月 30 日消息，苹果开发者史蒂文 · 特劳顿-史密斯（Steve Troughton-Smith）于 12 月 24 日发布《一个时代的终结》文章， 称 AI 冲击传统软件行业，“软件时代”正走向终结。 IT之家查询…  
  IT之家 · 2026-12-30 10:36

- [宇生月伴获得近亿人民币Pre-A轮融资](<https://www.itjuzi.com/investevent/14711071>)  
  宇生月伴专注研发多模态语音对话大模型与Voice Agent产品，让人机交互更自然、高效、直观。近日，宇生月伴宣布完成近亿元Pre-A 轮融资，由云启资本、香港科技园共同企业加速基金\(HKSTP Co-Acceleration Fun…  
  IT桔子 · 2026-12-30 09:52

- [Will OpenAI’s IPO Be a Tax Windfall for California?](<https://www.theinformation.com/articles/will-openais-ipo-tax-windfall-california>)  
  The Information · 2026-12-30 09:30

- [SEC Asked Extensive Questions Around Anthropic’s Compute Deals Before IPO](<https://www.theinformation.com/briefings/sec-asked-extensive-questions-around-anthropics-compute-deals-ipo>)  
  The Information · 2026-12-30 08:47

- [智谱试水AI陪伴产品，或将推出AI硬件？](<https://36kr.com/p/4133348518684418?f=rss>)  
  Tech星球独家获悉，大模型头部企业智谱（北京智谱华章科技股份有限公司）正在招聘乙女游戏方向的AI产品实习生，Base深圳。 该岗位指向一款从0到1的AI陪伴产品：以桌面智能硬件与手机端协同为载体，围绕角色对话、长期记忆、纪念日互动、双人合  
  36氪 · 2026-12-30 08:25

- [DeepSeek拿下半壁江山：中国大模型开始反攻](<https://36kr.com/p/4133388821111554?f=rss>)  
  2026年即将结束，中国大模型交出了一份值得关注的成绩单。 12月28日，大模型API聚合平台OpenRouter更新最新一周的调用数据。12月21日至27日，平台模型总调用量达到280万亿Token，其中DeepSeek旗下三款模型合计贡  
  36氪 · 2026-12-30 08:14

- [Anthropic的野望，与L5的逻辑不自洽](<https://36kr.com/p/4133938662434313?f=rss>)  
  2026年深秋，Anthropic在纳斯达克敲钟，而后股价一路攀升，目前市值已越过两万亿美元。 招股书里，生命科学被郑重写入"进入新市场"的增长章节：Claude将从响应离散指令的工具，进化为能够独立交付结果的"虚拟协作者"（Virtual  
  36氪 · 2026-12-30 08:10

- [谷歌急了，Gemini 4被黑客端走了](<https://36kr.com/p/4133904928155392?f=rss>)  
  谷歌最擅长抓黑客的AI，让黑客偷了。 美国时间12月29日，谷歌发布声明称， 圣诞节期间，一名黑客利用谷歌员工身份凭证相关的安全漏洞，入侵了谷歌的一处云端测试环境，窃取了旗下两款大模型Gemini 4 Hydrogen和Gemini 4 C  
  36氪 · 2026-12-30 08:02

- [突发：谷歌承认两款Gemini最强模型代码被盗，AI格局恐遭黑客颠覆](<https://36kr.com/p/4133885772883457?f=rss>)  
  谷歌被偷家了！ 就在今天（12月30日），谷歌紧急发公告承认，自家两款大模型 Gemini 4 Carbon 和 Gemini 4 Hydrogen ，竟被人 黑进系统直接拷走了代码副本。 消息一出，谷歌母公司Alphabet的股价应声大跌  
  36氪 · 2026-12-30 07:34

- [谷歌AI芯片产量明年或将追平英伟达，消息称Meta已同意大笔TPU算力订单](<https://www.163.com/dy/article/LFCM2GD70511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-30 07:20

- [Italy Drops Planned EU AI Data Center Bid Due to Demand Concerns](<https://www.bloomberg.com/news/articles/2026-12-29/italy-drops-planned-eu-ai-data-center-bid-due-to-demand-concerns>)  
  Bloomberg · 2026-12-29 23:06

- [60 of our biggest announcements in 2026](<https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/>)  
  A month-by-month timeline of 60 of our top Google AI launches in 2026, including Gemini 4, Gemini Omni, Pixel 11, and…  
  Google AI · 2026-12-29 23:00

- [只专精一门技术的时代结束了，AI比你学得更快，Wolfram劝年轻人：照需求写代码的程序员正被替代](<https://36kr.com/p/4133249729996293?f=rss>)  
  对谈｜Ryan Peterman × Stephen Wolfram 2023 年 ChatGPT 刚火起来那会儿， Stephen Wolfram 在 AI 圈几乎是刷屏级的存在。 当时大家一边惊叹大模型能写会聊，一边嘲笑它连简单算术都算  
  36氪 · 2026-12-29 21:05

- [AI蓝领火了，36家公司干出5家独角兽，老师傅的饭碗也不稳了](<https://36kr.com/p/4133249681794564?f=rss>)  
  过去几年，关于AI冲击就业的讨论，基本围绕着白领展开。 程序员、文案、设计师轮番被拉出来焦虑，而焊工、电工、管道工这些技术型蓝领，则常被视为“安全区。毕竟，大模型再能写代码，也得有人去拧螺丝。 但这种分工的默契正在被打破。 据硅基君不完全统  
  36氪 · 2026-12-29 21:04

- [半导体产业大衰退，会在2028-2029年吗？](<https://36kr.com/p/4133128841553416?f=rss>)  
  全球半导体行业正经历前所未有的繁荣。人工智能数据中心的建设热潮带动了GPU、高带宽内存（HBM）、DRAM和NAND闪存的大规模消耗，导致消费级内存供应紧张，价格上涨。 然而，笔者认为这种繁荣不会持续。全球半导体行业在2028-2029年面  
  36氪 · 2026-12-29 20:26

- [专访美团大模型负责人蔡勋梁：用5万张国产卡搞训练，换来了什么](<https://36kr.com/p/4133201263732232?f=rss>)  
  访谈｜杨轩 李炤锋 文｜李炤锋 编辑｜张雨忻 2023 年选择用国产 AI 芯片训练大模型时，美团 LongCat 大模型负责人蔡勋梁和团队算过一笔账：训练一个100B（千亿）参数级的大模型，需要几千张卡，“几千张卡其实直接用英伟达就行”，  
  36氪 · 2026-12-29 19:24

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [国科睿源完成天使轮融资](<https://www.itjuzi.com/investevent/14709761>)  
  国科睿源专注于直流微电网的核心技术与解决方案，致力于通过芯片级创新，为新一代智能网联汽车、算力卫星、AI数据中心、新型智能工业装备等提供边缘侧的底层电力支撑。近日，国科睿源正式宣布完成超千万天使轮（首轮）融资，由藏泽资本、国科先行、杭…  
  IT桔子 · 2026-12-29 17:34

- [PH今日热榜 \| 2026-12-27](<https://decohack.com/producthunt-daily-2026-12-27/>)  
  Google Flow Agent：制作一个60秒的视频，包含配音和音乐，可以按照以下步骤进行：；Second Brain for AI 4.2：一个开放源代码的内存系统，适用于Claude、ChatGPT和Cursor。；GPT-6…  
  Product Hunt 中文 · DecoHack · 2026-12-27 15:00

- [inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B 官方 GGUF 量化版](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1-GGUF>)  
  inclusionAI 在 Hugging Face 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 的官方 GGUF 量化版本，提供 Q4\_K\_M（522.0 MiB）至 BF16（1.45 GiB）多档权重及 mmproj 视觉投影器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-27 07:03

- [Ask HN：为什么不该停止阅读代码？](<https://news.ycombinator.com/item?id=51063238>)  
  一位 Hacker News 用户质疑近半年流行的“编程已死”“别读代码、直接提示 LLM”等说法，认为代码是程序最精确的行为规范，自然语言无法替代。他给出三点理由：读代码与读文档耗时相近、团队系统需要靠代码细节建立心智模型、代码评审是培养程序员的关键。他同时表示自己 99% 的代码由 LLM 编写，但仍会细读相关代码。  
  Hacker News：AI 热帖 · 2026-12-27 00:42

- [阿里快乐虾米2.0发布：AI音乐从抽卡走向精编](<https://mp.weixin.qq.com/s/Qq1QK74lbaFEDSqNx0ekNg>)  
  阿里巴巴旗下音乐生成大模型HappyShrimp（快乐虾米）正式发布2.0版本，带来人声精准模仿、全能参考、精细化编辑和10分钟长曲生成四大核心能力。用户可用自然语言指定音色、旋律与歌词，对指定片段做局部精修，或上传最多三段参考音频融合旋律、人声、曲风等元素。即日起在国内同步上线PC网页端与安卓端APP，并开放API调用服务。  
  公众号：通义实验室（千问） · 2026-12-25 18:12

- [小红书开源 MoE 免训练加速框架 ExFold，解码最高提速 2.45 倍](<https://mp.weixin.qq.com/s/RJb5g3RbFznVEb1qhrzmkw>)  
  小红书大模型基建部联合北京大学、上海交通大学等机构开源 MoE 免训练专家折叠框架 ExFold，论文已被 AAAI 2027 接收。  
  公众号：小红书技术（dots.llm） · 2026-12-25 18:00

- [国家算力互联互通科研行业节点在成都启动建设](<https://www.ithome.com/1/047/612.htm>)  
  国家算力互联互通科研行业节点今天在四川成都启动建设，将打造高性能、自主可控的算力枢纽，实现科研算力资源跨区域、跨机构、跨架构高效互联。该节点由中国科学院计算机网络信息中心牵头，联合 17 家科研单位共建，围绕生态科学、防灾减灾、医药健康等领域构建 AI 算力底座，并将算力资源、科研数据和特色应用场景接入全国算力“一张网”。  
  IT之家·人工智能 · 2026-12-25 17:23

- [Slashy Labs 与 EcoGPT 推出三款新文本模型，试图骗过 AI 检测器](<https://the-decoder.com/new-text-models-aim-to-fool-ai-detectors-into-thinking-a-human-wrote-the-text/>)  
  Slashy Labs 和 EcoGPT 推出三款语言模型：Prose 与 EcoHuman-1 改写 AI 草稿以骗过检测器，EcoSlop-9B 则用于识别未编辑或经改写的 AI 文本。  
  The Decoder：AI News（RSS） · 2026-12-25 17:20

- [用国产 AI 复现 GPT-6.3 Astra 的 9 种玩法实测](<https://mp.weixin.qq.com/s/JJyOBYs_qBzH41jGYJr5YQ>)  
  作者用纳米 Work 的纳米Max 模型，把 GPT-6.3 Astra 刷屏的玩法拉出来实测：54.8 秒网球原片自动拆解逐拍复盘并剪出 20 秒短片，还能按一句话只替换前 2.8 秒开场。平面图生成 3D 看房视频、15 秒冰美式广告、真实鼠标画伦敦夜雨、90 秒歌曲扒谱和 48 片碎纸还原也一并跑通，文中附 11 条提示语。  
  公众号：卡尔的AI沃茨 · 2026-12-25 17:07

- [阿里发布快乐虾米 HappyShrimp 2.0 音乐模型，支持精细化编辑与 10 分钟长曲生成](<https://www.ithome.com/1/047/576.htm>)  
  阿里巴巴旗下音乐生成大模型 HappyShrimp（快乐虾米）发布 2.0 版本，带来人声精准模仿、全能参考、精细化编辑和 10 分钟长曲生成四大核心能力。用户可用自然语言对音色、旋律、歌词进行局部修改，或上传最多三段参考音频指定保留元素。即日起在国内上线 PC 网页端与安卓端 App，并开放 API 调用服务。  
  IT之家·人工智能 · 2026-12-25 16:52

- [Anthropic 员工用 100+ Claude 智能体造出 3D 曼哈顿骑行游戏](<https://www.ithome.com/1/047/452.htm>)  
  Anthropic 技术人员 Anmol Tukrel 在 X 上展示了用超 100 个 Claude Opus 5.6 智能体构建的 3D 网页游戏 Bike Around NYC，玩家可飞越全岛后落地骑行探索数字曼哈顿。智能体分工处理树木、核查全部 670 个自行车停靠点，并搭建虚拟骑行者测试工具，使进入骑行前的等待时间从 48 秒缩短到 20 秒以内。  
  IT之家·人工智能 · 2026-12-25 14:42

- [Transformer 核心贡献者 Lukasz Kaiser 确认离开 OpenAI](<https://www.ithome.com/1/047/450.htm>)  
  Transformer 论文核心贡献者、曾参与 o1 推理模型研发的 Lukasz Kaiser 已确认离开 OpenAI，其 LinkedIn 任职经历截止到今年 3 月。他本人调侃称已没有内部模型访问权限。离职后，他仍担任 Pathway 顾问，该公司主攻“后 Transformer”架构。  
  IT之家·人工智能 · 2026-12-25 14:34

- [开发者用 GPT-6.3 Astra 从 iPhone 图像重建黑胶音频](<https://www.ithome.com/1/047/443.htm>)  
  开发者 Matt Beton 借助 GPT-6.3 Astra 编写分析程序，仅用 iPhone 17 Pro Max 微距拍摄唱片表面，从图像像素重建出可辨识的黑胶音频，有效采样率约 21kHz。他已在 Hugging Face 公开原始图像和 Codex 编写的回放流程，有用户复现成功但称音质不理想。  
  IT之家·人工智能 · 2026-12-25 14:15

- [Meta 版权诉讼披露员工对 AI 训练方式的担忧](<https://www.ithome.com/1/047/376.htm>)  
  《Entrepreneur》起诉 Meta 侵犯版权一案披露的内部材料显示，多名 Meta 员工承认公司从其他网站内容中获益却未与内容提供方分享收益，并担心 AI 服务会引走出版商流量。该杂志指控 Meta 训练 Llama 4 时使用了其网站 71.5 万个页面，内部测试显示 Meta AI 仅 0.24% 的回答包含外部引用。  
  IT之家·人工智能 · 2026-12-25 11:40

- [马斯克 1640 亿美元 AI 算力扩张遭多地居民反对](<https://www.ithome.com/1/047/268.htm>)  
  SpaceX 计划投资 1640 亿美元在美国建设 4 个超大规模数据中心，承诺创造 10,500 个建筑和承包商岗位。亚利桑那州科奇斯县 500 亿美元项目听证会前收到 519 条反对意见、仅 114 条支持，县官员仍有条件批准。公司已因噪音、粉尘和空气污染面临多起诉讼，约 40 位居民提出最高 1.5 亿美元的担保债券方案。  
  IT之家·人工智能 · 2026-12-25 08:46

- [高盛警告：AI 基建成本压力将传导至消费电子，明年电脑手机还得涨价](<https://www.ithome.com/1/047/263.htm>)  
  高盛首席美国经济学家戴维·梅里克警告，AI 数据中心对内存等关键零部件的需求激增，正推高消费电子价格，这一压力预计延续至 2027 年。高盛预计到 2027 年底电脑价格上涨 10%、智能手机上涨 5%，2028 年电脑价格可能回落最多 3% 但仍高于当前水平。梅里克称今年内存价格上涨约 300%，AI 带来的价格压力目前为核心 PCE 通胀贡献 0.5 个百分点。  
  IT之家·人工智能 · 2026-12-25 08:32

- [蚂蚁 inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 合并模型](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1>)  
  蚂蚁 inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1，通过 ModuleFit 将 16 个基于 Qwen3.5-0.8B 的 Apache-2.0 开源专家模型合并为单个 1.75 GB bfloat16 checkpoint，无需重训练、无推理开销。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-25 06:54

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
