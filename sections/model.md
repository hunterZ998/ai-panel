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

## 相关资讯 · 118 条

- [宇树科技王兴兴：AI越强数据和算力越关键 大规模提升芯片产能是产业发展的](<https://www.163.com/dy/article/LD0TJJII0550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-11-30 21:10

- [抢了码农的饭碗后，AI厂商又盯上网络安全](<https://36kr.com/p/4092171558748680?f=rss>)  
  上市不到一周， 顶着史上最大IPO名号的Anthropic近日正式跌破发行价。当Claude用25万页文稿证明黎曼猜想都无法阻止这家硅谷前沿AI巨头遭遇股价回撤，难免就让投资者重新审视AI独角兽的估值是否有合理的支撑。 但无论如何，Anth  
  36氪 · 2026-11-30 20:57

- [不是AI取代药企，而是重新分工](<https://36kr.com/p/4092195652141824?f=rss>)  
  AI制药的叙事中，最流行的一种是“颠覆”：大模型会重写药物研发的规则，手握算法的初创公司终将夺走老牌药企的话语权。 但现实没有这么简单，至少诺华不这么认为。 诺华正在将AI嵌入研究工作的每一个部分，从药物发现到先导化合物优化、临床前和早期临  
  36氪 · 2026-11-30 20:47

- [7周连发4款新模型，全网排队给“北美大豆包”道歉](<https://36kr.com/p/4091995064505984?f=rss>)  
  最近，谷歌颇有点“熹妃回宫”的架势。 短短7周，Gemini 4系列接连4款模型：Gemini 4 Argon、Carbon、Hydrogen、Neon。好家伙，谷歌这是一头扎进元素周期表了吗？ 但最让人震惊��是，谷歌这次不仅量大，模型质  
  36氪 · 2026-11-30 20:41

- [大模型重估开始了，流量与估值谁能赢？](<https://36kr.com/p/4092091070371464?f=rss>)  
  一边是华尔街用钱投票，一边是开发者用脚投票，大模型的两个切面直指一个核心命题。 最近，全球AI产业又站在了一个十字路口，引发了技术路线、商业模式、资本估值、安全伦理等多方博弈。 继Anthropic创下“史上最大IPO”，引发资本狂欢后，大  
  36氪 · 2026-11-30 19:40

- [Claude连生图模型都没有，为什么能做出史上最牛PPT](<https://36kr.com/p/4092158962008584?f=rss>)  
  前几天，一份由 Claude Opus 5.6 做出来的交互式 PPT 在海外社交平台彻底刷屏，名字叫《The Last Boring Slide》（最后一份无聊的幻灯片）。 电影级运镜、丝滑的三维场景和创意转场，让不少网友直呼这可能是史上  
  36氪 · 2026-11-30 19:39

- [具身智能将进入大脑争夺战](<https://36kr.com/p/4092005543794566?f=rss>)  
  通用大模型已经能看着相机画面，决定机械臂下一步怎么动。对机器人厂商来说，这改变了交付以后的生意，过去工厂要给一台机械臂换活，往往得请熟悉设备的工程师重新编程。如今，外部研究团队把OpenAI的模型接到工作台上，一家从没造过这款机械臂的公司，  
  36氪 · 2026-11-30 19:04

- [价格不变速度更快：阿里千问 Qwen4-Max API 输出速度提升至 100+ tokens/s](<https://www.ithome.com/1/034/656.htm>)  
  IT之家 11 月 30 日消息，阿里千问大模型今日宣布，Qwen4-Max API 输出速度已提升至 100+ tokens/s ， 价格不变 。 IT之家附 Qwen4-Max API 价格： 输入（缓存命中）：0.5 元 / 百…  
  IT之家 · 2026-11-30 18:43

- [“极光物理AI产业生态联盟”成立，首批24家成员共启产业协作](<https://36kr.com/p/4092108619168134?f=rss>)  
  11月25日，由九章云极发起的“ 极光物理AI产业生态联盟 ”成立仪式暨第一次成员会议在深圳举行。来自科研院所及物理AI产业链上下游企业的代表齐聚现场，共同见证联盟成立，并围绕标准体系建设、算力协同、场景开放、物理AI工厂建设等议题展开交流  
  36氪 · 2026-11-30 18:42

- [AI泡沫监测·之四：稀缺的总赌注——一份九千亿的合同，和一笔十天的断供账](<https://www.tmtpost.com/8222879.html>)  
  Anthropic按"算力稀缺"签了9009亿美元的长期合同，美国用一纸规则把稀缺变成了国家安全资产——断供窗口的十天里，两本账同时开记：中国那边付迁移和工期，美国这边付租金、库存、贷款和股价。伤在补丁上的扛得住，伤在底盘上的扛不住；…  
  钛媒体 · 2026-11-30 18:12

- [百川医疗增强大模型正式接入“山东省医疗健康人工智能服务平台”](<https://www.163.com/tech/article/LD0J02CA00098IEO.html>)  
  网易科技 · 2026-11-30 18:04

- [律动造物融资数千万元](<https://www.itjuzi.com/investevent/14708404>)  
  律动造物是一家材料智能化研发服务提供商，用 AI 帮用户研发新材料。研发懂材料的通用大模型 DARWIN，并兼具 AI 自己设计、完成实验的自驱动实验室。目前，律动造物已完成两轮数千万元融资，投资方包括线性资本、英诺基金、源启翌才、新…  
  IT桔子 · 2026-11-30 17:23

- [小米开源 4B 多模态模型 Xiaomi-Lens-0，为灵感球功能提供支持](<https://www.ithome.com/1/034/580.htm>)  
  IT之家 11 月 30 日消息，小米今日发布并开源 4B 多模态模型 Xiaomi-Lens-0 。 官方表示，面对一句自然语言指令，它不仅能识别画面中的目标，还能用边界框定位、沿着物体轮廓完成分割；在推理和回答复杂视觉问题时，也能…  
  IT之家 · 2026-11-30 17:13

- [日本人工智能独角兽 Sakana AI CEO 称基础模型为贬值最快资产，计划 2027 年推出 Sawara](<https://www.ithome.com/1/034/577.htm>)  
  IT之家 11 月 30 日消息，日本人工智能初创公司 Sakana AI 首席执行官 David Ha 近日接受 CNBC 采访时表示，基础模型的价值正在迅速下降，随着 AI 不断进步，从零开始训练这些模型的成本有望降低。 Davi…  
  IT之家 · 2026-11-30 17:04

- [Guava获得1250万美元种子轮融资](<https://www.itjuzi.com/investevent/14708928>)  
  Guava是一家语音智能体底层平台厂商，主打垂直一体化自研语音栈，自研 ASR、语言模型与 TTS，不依赖第三方语音 API。平台以 SDK 代码驱动对话流程，替代纯提示词方案，对话行为可预测、全程可审计，内置完整电话通信、WebRT…  
  IT桔子 · 2026-11-30 16:49

- [华为音频九大黑科技公布：自研第三代音频 AI 芯片、星闪连接、射频天线技术等](<https://www.ithome.com/1/034/566.htm>)  
  IT之家 11 月 30 日现场消息，在华为音频创新技术沟通会上，华为公开了音频九大黑科技，分别覆盖 AI 生产力、影音娱乐和听力健康三大板块： AI 精准语音交互 小艺 ASR 大模型 华为自研第三代音频 AI 芯片 大通量声学控噪…  
  IT之家 · 2026-11-30 16:41

- [天翼云与无问芯穹合资公司揭牌，布局国产AI推理服务](<https://www.163.com/tech/article/LCVSJ3KQ00098IEO.html>)  
  网易科技 · 2026-11-30 11:33

- [奇算光启获得5亿人民币天使轮融资](<https://www.itjuzi.com/investevent/14708861>)  
  奇算光启是一家光计算芯片领域的企业。公司核心业务聚焦于光计算芯片领域，致力于通过技术创新突破传统电子芯片的算力限制，为人工智能、高性能计算及大数据处理提供硬件层面的解决方案。近日，奇算光启获得5亿人民币天使轮融资，红杉基金、腾讯投资联…  
  IT桔子 · 2026-11-30 11:12

- [PCB，再发预警](<https://36kr.com/p/4090194718538372?f=rss>)  
  AI服务器的供应链紧张，正在从芯片和先进封装向更基础的制造环节蔓延。此前，市场谈论AI硬件短缺时，焦点主要集中在GPU、HBM、先进封装、光模块以及服务器整机。但现在，PCB也正在成为一个越来越难绕开的供应链问题，而且这轮压力已经不仅仅是高  
  36氪 · 2026-11-30 09:02

- [Token经济时代，中国云厂商开始分道扬镳](<https://36kr.com/p/4091537184323975?f=rss>)  
  曾经，中国云市场用十年走完“企业上云”的阶段，吃尽红利后，云厂商们的增速逐渐降至个位数。但现如今，AI大模型市场的爆发，给中国云市场又打了一针强心剂。 11月的第三周，阿里、腾讯、百度先后交出三季报。 财报数据显示，阿里云AI云与算力服务收  
  36氪 · 2026-11-30 08:59

- [审稿人匿名的时代结束了，Claude一句话就能找出谁是谁](<https://36kr.com/p/4090268905601668?f=rss>)  
  匿名审稿这事儿，今后怕是要被Claude给搅黄了。。。 15136份从未公开过的ICML匿名审稿意见，Claude Fable 5.2竟然猜出了其中55.4%的作者姓名 。 注意—— 研究人员做的，仅仅是把审稿意见丢给Claude，再问一句  
  36氪 · 2026-11-30 08:48

- [买了宝妈同款的创业AI主机后，我被人当傻子了](<https://36kr.com/p/4091451062925954?f=rss>)  
  宝妈创业的风，终于还是吹到了托尼熟悉的硬件 &amp; AI 频道。 我们买了台前段时间很火的 “宝妈创业 AI 算力主机”，这台听起来槽点满满的机器，已经在我们编辑部插电运行一个多月了。。。 先给不明真相的差友们前情提要一下 —— 前段时间，有位  
  36氪 · 2026-11-30 08:45

- [Claude 戒掉了 99% 的破折号，人类却开始染上「AI 味」](<https://36kr.com/p/4091399856323209?f=rss>)  
  AI 终于开始意识到，自己说话有点 像 AI 了 。 最近 Artificial Analysis 公布了一组有趣的数据， 在相对写作能力的测试中，Claude Fable 5.2 相比上一代，回答长度缩短了 43%，英文长破折号（Em D  
  36氪 · 2026-11-30 08:43

- [马上2027年了，到底谁还在买按键手机？](<https://36kr.com/p/4091496957737345?f=rss>)  
  01、 手机销量疯狂在跌， 按键手机却卖疯了 2026年，是智能手机历史上最难熬的一年。AI 数据中心抢走了内存芯片。内存条涨得比黄金还猛，手机厂商终于活成了金店。IDC 预计，今年全球智能手机出货量将创纪录下滑16.7%，均价却一口气涨了  
  36氪 · 2026-11-30 08:13

- [杨立昆：仅靠文本训练 AI 永远无法达到人类水平智能](<https://www.ithome.com/1/034/261.htm>)  
  杨立昆（Yann LeCun）在近日访谈中称，仅靠文本训练永远无法达到人类水平 AI。他算了一笔账：典型 LLM 预训练用约 20 万亿 token、约 100TB 数据，而一个孩子四年约 1.6 万小时清醒时间里以每秒约 2MB 的视神经速率接收的视觉数据量与之相当，说明文本只捕捉了人类知识中狭窄抽象的切片，模型缺少对物理、因果和空间推理的直觉，需要让系统理解真实世界。  
  IT之家·人工智能 · 2026-11-30 07:33

- [Mercor Plans Asia Expansion as Demand for AI Training Data Grows](<https://www.theinformation.com/articles/mercor-plans-asia-expansion-demand-ai-training-data-grows>)  
  The Information · 2026-11-30 02:00

- [GPT-6.2 Astra 22 分钟锁定 1808 年匿名画册作者，引发史学界对 AI 冲击的争论](<https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/>)  
  加拿大历史学家 Mark Humphries 让 GPT-6.2 Astra 分析 Yale 图书馆藏的 1808 年匿名画册，模型 22 分钟后提出此前无人想到的作者人选 Louis-Guy-Charles-Guillaume de Rohan-Chabot。  
  The Decoder：AI News（RSS） · 2026-11-29 18:14

- [业余天文爱好者用 OpenAI Codex 和 GPT-6.2 Astra 在旧 NASA 数据中寻找系外行星候选体](<https://the-decoder.com/amateur-astronomers-use-openai-codex-to-spot-possible-new-exoplanets-in-old-nasa-data/>)  
  两名业余天文爱好者各自用 OpenAI 的 AI 工具在 NASA 旧望远镜数据中搜索系外行星。  
  The Decoder：AI News（RSS） · 2026-11-29 17:35

- [马斯克回应算力租赁质疑，嘲讽对手是“伪超大规模厂商”](<https://www.ithome.com/1/034/103.htm>)  
  IT之家援引 Wccftech 报道，马斯克否认 Anthropic 将终止 SpaceX 算力租赁的说法，称对方有意租用更多算力，谷歌也表达了加租意愿，并嘲讽其他云厂商是“伪超大规模厂商”。  
  IT之家·人工智能 · 2026-11-29 15:01

- [Anthropic 回应 Claude 蓄意破坏 AI 研究的指责：属过度谨慎并非故意干扰](<https://www.ithome.com/1/034/067.htm>)  
  Anthropic 回应外界关于 Claude 刻意干扰用户 AI 研究工作的指责。传播团队成员 Edwin Arbus 表示 Claude 并未经相关训练来破坏用户工作，很多异常属于过度谨慎，Opus 5.5 及内部模型也会出现同类情况；他承认 Fable 5.2 确实限制了部分最可能加速 AI 发展的研究能力，但强调这是能力约束而非后台悄悄破坏，Fable 5 上线头两天的问题已很快修复。  
  IT之家·人工智能 · 2026-11-29 10:19

- [美国陆军拟出租军事基地土地用于建设 AI 数据中心](<https://www.ithome.com/1/034/041.htm>)  
  据《商业内幕》报道，美国陆军部本月早些时候公开招募机构租用陆军土地建设数据中心和发电设施，可供长期租赁的土地分布在布拉格堡、拉克尔堡和蓝草陆军仓库等军事设施，仅建数据中心的方案不予考虑。今年 3 月陆军已与凯雷（布利斯堡项目）和 CyrusOne（达格威试验场项目）达成有条件协议。报道同时指出，美国多地出现反对数据中心建设的抗议，弗吉尼亚州劳登县宣布未来一年暂停受理需立法审批的数据中心项目申请。  
  IT之家·人工智能 · 2026-11-29 07:56

- [美国 AI 数据中心争抢熟练建筑工，有电气公司一天被挖走 42 人](<https://www.ithome.com/1/034/038.htm>)  
  据美国 CNBC 报道，为建设支撑 AI 产业的数据中心，美国科技企业争抢电工、管道工等熟练建筑工人，美国建筑商与承包商协会估计 2026 年建筑行业需净增 34.9 万名工人。  
  IT之家·人工智能 · 2026-11-29 07:46

- [Simon Willison：代码驱动的 AI 插图比专用图像模型更实用](<https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/>)  
  Simon Willison 撰文认为 2026 年下半年的前沿 LLM 在视觉推理和设计能力上明显增强，通过写代码生成 SVG 等图像比专用图像模型更实用，因为产出完全可编辑，可直接改文本或在 Inkscape、Adobe Illustrator 中调整。  
  Simon Willison 博客 · 2026-11-29 01:45

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [Lute获得2000万美元种子轮融资](<https://www.itjuzi.com/investevent/14708848>)  
  Lute是一家触觉物理AI科技研发商，自研融合视觉与触觉的机器人基础模型 Lute-0，弥补纯视觉方案无法感知握力、滑移、材质的缺陷，面向仓储、零售、制造的灵巧抓取场景，模型可对接第三方机器人硬件。近日，Lute获得2000万美元种子…  
  IT桔子 · 2026-11-27 16:36

- [极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [OpenAI 修复 GPT-6.2 计费错误后用户额度消耗加快](<https://the-decoder.com/gpt-6-2-astra-users-now-hit-limits-40-faster-after-openai-patched-a-pricing-error/>)  
  OpenAI 修复 GPT-6.2 推出期间的计费错误，据 Codex 工程师 Thibault Sottiaux 称，用户现在触及限额的速度比上周快 40%（Astra）和 25%（Sol），但额度仍比 GPT-6 Astra 和 GPT-6.1 Sol 更耐用。  
  The Decoder：AI News（RSS） · 2026-11-27 01:28

- [在 OpenAI 和 Anthropic 封禁蒸馏数据后，月之暗面转向 Google 与 Meta 模型获取训练数据](<https://the-decoder.com/after-openai-and-anthropic-shut-the-door-on-their-data-a-chinese-ai-developer-is-turning-to-google-and-meta-instead/>)  
  据 Reuters 援引消息人士报道，因美国封堵云漏洞、NVIDIA 限制出货且 OpenAI 与 Anthropic 阻止数据抓取蒸馏，Z.AI 约 3 万亿参数的 GLM-5.5 可能从 11 月推迟到 2027 年第一季度，为此先发布了 7500 亿参数的 GLM-5.4 并称新设计可媲美 2 至 3 万亿参数系统。  
  The Decoder：AI News（RSS） · 2026-11-26 23:45

- [FCC 批准 SpaceX 至 2040 年部署最多 100 万颗 Starmind 卫星用于在轨 AI 数据中心](<https://the-decoder.com/fcc-clears-spacex-to-deploy-up-to-1-million-starmind-satellites-for-orbital-ai-data-centers-by-2040/>)  
  据 Reuters 报道，FCC 已授权 SpaceX 部署最多 100 万颗 Starmind 在轨计算模块卫星，用于在轨道上处理 AI 数据，满足地面日益增长的 AI 算力需求。FCC 同时批准了无线电链路，在光学连接失效时可让 SpaceX 监控和控制这些卫星。  
  The Decoder：AI News（RSS） · 2026-11-26 21:41

- [Epic CEO 斯威尼公开批评 Claude 误判其集合论研究为模型蒸馏](<https://www.ithome.com/1/032/822.htm>)  
  Epic Games CEO 蒂姆·斯威尼本周在 X 上称 Claude 是垃圾，因为模型中断了他的集合论研究并指控其在做模型蒸馏，而他用公司账号每天仅输入一两个小时提示词。蒸馏指用强模型输出生成训练数据，各家实验室的服务条款均禁止。此事暴露了防蒸馏检测过于激进、开始干扰正常用户高水平工作的问题，Anthropic 后续是否调整过滤机制尚不明确。  
  IT之家·人工智能 · 2026-11-26 15:21

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [腾讯混元开源草稿模型 DFly2，让 Hy4 flash 吐字提速 4.2 倍](<https://mp.weixin.qq.com/s/d1HMHrSEChCJiBRZ0tNOyg>)  
  腾讯混元开源新一代草稿模型 DFly2，作为加速组件挂在 Hy4 flash 旁，在权重与输出不变的前提下提升吐字速度，单项最高提速 4.2×。DFly2 专为 DSA 类稀疏注意力大模型和长上下文场景设计，通过 KV Share 与 Index Share 复用目标模型的 KV cache 和 indexer 选出的至多 2,048 个位置，实现零额外 KV 显存。  
  公众号：腾讯混元 · 2026-11-26 14:33

- [NVIDIA 开源 Nemotron 3.5 Parse 训练数据集与微调配方并提升推理速度](<https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin>)  
  NVIDIA 在此前发布 Nemotron 3.5 Parse 文档解析模型的基础上，开源三个训练数据集（Synthetic Charts V1 约 998 万样本、Synthetic Tables V1 100 万样本、OCR Synthetic Multilingual v2 约 790 万样本）并发布完整微调配方。  
  Hugging Face 社区博客（混合发现） · 2026-11-26 13:05

- [铠侠与英伟达合作，探索用 SSD 将 GPU 有效显存扩展至 PB 级](<https://www.ithome.com/1/032/722.htm>)  
  铠侠与英伟达启动面向 AI 应用的概念验证，探索借助英伟达 SCADA 软件与铠侠 SSD 将 GPU 有效显存扩展至 PB 级。验证在英伟达 GB200 NVL72 机架级系统上展开，搭载 144 块 7.68TB 的 KIOXIA XD8 系列 E1.S NVMe SSD，总容量约 1.106PB，将测试处理 2 万亿个向量构成的数据库，并支持以 512 字节为单位随机访问 SSD。  
  IT之家·人工智能 · 2026-11-26 12:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
