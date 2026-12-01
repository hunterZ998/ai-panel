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

## 相关资讯 · 110 条

- [告别读屏「外挂」与按次烧算力，把 AI 塞进操作系统之后发生了什么？](<https://www.163.com/dy/article/LD2H2G1K05118O8G.html>)  
  网易科技频道 · 网易号 · 2026-12-01 12:10

- [前阿里字节大模型核心团队出手：百万美元从零训出一线大模型](<https://www.163.com/dy/article/LD2FH0Q20511AQHO.html>)  
  网易科技频道 · 网易号 · 2026-12-01 12:05

- [单日大涨 15.9%，Anthropic 股价 IPO 以来首次突破 100 美元](<https://www.ithome.com/1/034/866.htm>)  
  IT之家 12 月 1 日消息，近几周科技股大幅回调后，Anthropic 股价迎来反弹，自 IPO 以来首次突破 100 美元，与此同时，公司首席执行官达里奥 · 阿莫迪（Dario Amodei）呼吁对前沿 AI 的推出设置“速度…  
  IT之家 · 2026-12-01 11:30

- [90后，女首富做VC](<https://36kr.com/p/4093105922392834?f=rss>)  
  一段神奇投资浮出水面。 Anthropic上市后，90后华人女生Lucy Guo再次回到人们视野——凭借早年一笔种子轮投资，她意外手握这家AI巨头上亿美元持股。 犹记得去年，Lucy Guo乘着Meta重金收购Scale AI的东风，登顶全  
  36氪 · 2026-12-01 11:29

- [晟联科宣布完成超亿元新一轮融资](<https://www.itjuzi.com/investevent/14708486>)  
  晟联科是一家半导体芯片IP设计服务商，为加速算力提供基于DSP的高速接口IP。IP产品⽀持交换机芯片、光模块ODSP芯片、CPU、GPU、FPGA和AI加速器，市场覆盖数据中心、人工智能（AI）、通信设备、5G和自动驾驶领域等。近日，…  
  IT桔子 · 2026-12-01 11:20

- [Rust 编写：AI 助力开源 Linux 显卡驱动，性能较英伟达原版最高提升 23%](<https://www.ithome.com/1/034/848.htm>)  
  IT之家 12 月 1 日消息，科技媒体 TechPowerUp 昨日（11 月 30 日）发布博文，介绍了名为 Nvdriver 的开源 NVIDIA Linux 内核驱动程序，开发者声称在某些场景下， 其 GPU 性能最高可比 N…  
  IT之家 · 2026-12-01 11:18

- [AI解决休闲游戏试错慢，森林游戏一周做一款](<https://36kr.com/p/4089248837139075?f=rss>)  
  森林游戏（武汉森林时代科技有限公司）是一家位于武汉光谷的休闲游戏研发公司，2018年由陈刚创立，主要在微信、抖音等小游戏平台和移动端做休闲游戏的自主研发与发行。公司已上线游戏100余款，累计用户超过1亿。2023年起，森林游戏开始用大模型和  
  36氪 · 2026-12-01 11:10

- [后摩智能联合创始人信晓旭：存算一体，解锁端边AI规模化发展的算力密码丨36氪2026WISE商业之王大会](<https://36kr.com/p/4093069884474113?f=rss>)  
  后摩智能联合创始人、产品副总裁 信晓旭 2026年的商业世界，正从「判断趋势」转向「回答问题」。11月26日至28日，36氪以「请以我的名字呼唤我」为主题，在北京亦庄举办WISE2026商业之王大会——第十四年，我们首次将会期拉长至三天，试  
  36氪 · 2026-12-01 10:54

- [晟联科完成超亿元战略融资，美的资本领投](<https://www.pedaily.cn/first/197621.shtml>)  
  12月1日，半导体芯片设计企业晟联科宣布完成超亿元新一轮融资，本轮由美的资本领投、半导体领域资深财务机构跟投。募集资金将用于下一代AI算力基础设施研发、高速接口IP迭代及800G DSP Retimer等产品产业化，支撑AI数据中心高…  
  投资界 · 2026-12-01 10:47

- [开源周刚过，百灵模型迎海外医生大考：敢唱反调、拒编证据，但仍不能替代真人医生](<https://36kr.com/p/4092239454798342?f=rss>)  
  智东西11月30日报道，上周，蚂蚁百灵在一周内集中开源了 LingSante医疗健康大模型家族 的多款模型，覆盖专业医学推理、多模态理解、健康风险预测和医疗安全防护等方向。 其中，LingSante-3.1-flash主打复杂医学推理，Li  
  36氪 · 2026-12-01 10:30

- [西湖机器人完成A2轮融资](<https://www.itjuzi.com/investevent/14708940>)  
  西湖机器人是一家民用智能机器人公司，是西湖大学人工智能和机器人领域第一个自主优质成果产业转化落地项目。专注于机器人具身智能算法攻坚突破，主攻强化学习与大模型深度融合的创新机器人通用智能创新路径。在机器人核心零部件、机器人大模型算法、运…  
  IT桔子 · 2026-12-01 09:59

- [Edge AI Daily 早报（12月1日）](<https://www.tmtpost.com/8223682.html>)  
  OpenAI回应Anthropic提出的前沿AI发展节奏与立法方案，主张以能力阈值、可监测性和共享安全标准推进，跨实验室验证、公共授权与违规执行仍待解。Anthropic将下一代模型预训练从11月推迟至少六周至1月，调动超过100名技…  
  钛媒体 · 2026-12-01 08:35

- [SpaceX据悉计划使用布鲁姆能源的燃料电池系统为德克萨斯州AI数据中心供电](<https://www.pedaily.cn/first/197542.shtml>)  
  根据一份提交给美国德克萨斯州空气质量监管部门的文件，SpaceX计划在其位于德克萨斯州的“星际基地”（Starbase）使用布鲁姆能源公司（Bloom Energy）的燃料电池系统，为一座大型人工智能（AI）数据中心供电。根据11月1…  
  投资界 · 2026-12-01 08:00

- [Anthropic CEO delays model training, urges AI guardrails](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>)  
  Anthropic has delayed pre-training its next AI model until at least January to address safety and security concerns a…  
  Axios · 2026-12-01 04:12

- [以色列到 2030 年将拥有包含 20 万块 NVIDIA GPU 的 AI 工厂](<https://www.ithome.com/1/034/754.htm>)  
  IT之家 12 月 1 日消息，NVIDIA（英伟达）当地时间 11 月 30 日宣布，将与合作伙伴一道在以色列大规模建设 AI 基础设施， 目标到 2030 年构建拥有 20 万块 Blackwell / Rubin GPU 的 A…  
  IT之家 · 2026-12-01 01:05

- [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)  
  Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software enginee…  
  Google AI · 2026-12-01 01:00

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

- [“极光物理AI产业生态联盟”成立，首批24家成员共启产业协作](<https://36kr.com/p/4092108619168134?f=rss>)  
  11月25日，由九章云极发起的“ 极光物理AI产业生态联盟 ”成立仪式暨第一次成员会议在深圳举行。来自科研院所及物理AI产业链上下游企业的代表齐聚现场，共同见证联盟成立，并围绕标准体系建设、算力协同、场景开放、物理AI工厂建设等议题展开交流  
  36氪 · 2026-11-30 18:42

- [律动造物融资数千万元](<https://www.itjuzi.com/investevent/14708404>)  
  律动造物是一家材料智能化研发服务提供商，用 AI 帮用户研发新材料。研发懂材料的通用大模型 DARWIN，并兼具 AI 自己设计、完成实验的自驱动实验室。目前，律动造物已完成两轮数千万元融资，投资方包括线性资本、英诺基金、源启翌才、新…  
  IT桔子 · 2026-11-30 17:23

- [Guava获得1250万美元种子轮融资](<https://www.itjuzi.com/investevent/14708928>)  
  Guava是一家语音智能体底层平台厂商，主打垂直一体化自研语音栈，自研 ASR、语言模型与 TTS，不依赖第三方语音 API。平台以 SDK 代码驱动对话流程，替代纯提示词方案，对话行为可预测、全程可审计，内置完整电话通信、WebRT…  
  IT桔子 · 2026-11-30 16:49

- [奇算光启获得5亿人民币天使轮融资](<https://www.itjuzi.com/investevent/14708861>)  
  奇算光启是一家光计算芯片领域的企业。公司核心业务聚焦于光计算芯片领域，致力于通过技术创新突破传统电子芯片的算力限制，为人工智能、高性能计算及大数据处理提供硬件层面的解决方案。近日，奇算光启获得5亿人民币天使轮融资，红杉基金、腾讯投资联…  
  IT桔子 · 2026-11-30 11:12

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

- [极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [AI data centers are becoming harder to build, and neoclouds are feeling it](<https://techcrunch.com/podcast/ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it/>)  
  ⁠Nvidia has made clear⁠ it won’t backstop an AI data center until it’s nearly ready to run, and that’s landing just as n  
  TechCrunch · 2026-11-25 23:41

- [Floodgates：让循环语言模型推理最高提速 7.5 倍且不改变输出](<https://arxiv.org/abs/2611.33896>)  
  研究者提出 Floodgates，一种面向循环语言模型的自推测解码方法，通过低秩适配并行草拟一段 mask token，在 7 个模型、5 个基准和多种批大小下多数场景实现无损解码最快，最高加速 7.5 倍。该方法利用浅层循环作为草稿器，并以验证阶段计算的深层前缀缓存为条件，从而借助全深度计算提升草拟质量。  
  Hacker News：AI 热帖 · 2026-11-25 15:16

- [Sand.ai 发布视频生成模型 MAGI-2，总参数量 480B](<https://www.ithome.com/1/032/124.htm>)  
  Sand.ai 三呆科技今日发布视频生成模型 MAGI-2，总参数量从 114B 扩展至 480B，激活参数量增至 28B，训练数据规模扩大约 3 倍。模型支持单次生成 4–30 秒视频、一镜到底与多镜头切换，单次最多输入 10 张图片、5 段视频和 5 段音频共 20 份素材，支持 2 万字符提示词和对已有视频的二次编辑，并已完成海光、摩尔线程等国产芯片适配。  
  IT之家·人工智能 · 2026-11-25 14:50

- [谷歌 DeepMind 论文《AGI 之后是什么？》预估 AI 任务成本十年降百万分之一](<https://www.ithome.com/1/032/114.htm>)  
  谷歌 DeepMind 研究所 11 月 19 日发布《AGI 之后是什么？》论文，提出"认知工业化"概念，认为 AI 正让脑力劳动规模化生产。论文指出过去十年 AI 有效算力每年至少增长 10 倍，若增速不变，今天需约 10 亿美元算力的认知任务十年后成本可能仅约 1,000 美元，降幅达百万分之一。  
  IT之家·人工智能 · 2026-11-25 14:27

- [字节跳动开源异步强化学习后训练框架 Laminar](<https://www.marktechpost.com/2026/11/24/bytedance-seed-laminar-async-rl-post-training-framework/>)  
  香港大学与字节跳动 Seed 团队开源异步 RL 后训练框架 Laminar，将 rollout、缓冲、训练与权重传输解耦为独立循环。在 Qwen3-Coder-30B-A3B-Instruct 上，SWE-bench Verified 得分从 46.6% 提升至 52.2%，样本量减少 33%、GPU 小时减少 64%，论文中吞吐最高提升 5.48 倍。  
  MarkTechPost（RSS） · 2026-11-25 13:42

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
