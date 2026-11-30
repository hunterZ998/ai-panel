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

## 相关资讯 · 91 条

- [马斯克又赢了？SpaceX正在从火箭公司变身算力房东](<https://www.tmtpost.com/8222257.html>)  
  最赚钱的不是火箭，而是当AI算力房东？  
  钛媒体 · 2026-11-30 10:01

- [奇算光启获得5亿人民币天使轮融资](<https://www.itjuzi.com/investevent/14708861>)  
  奇算光启是一家光计算芯片领域的企业。公司核心业务聚焦于光计算芯片领域，致力于通过技术创新突破传统电子芯片的算力限制，为人工智能、高性能计算及大数据处理提供硬件层面的解决方案。近日，奇算光启获得5亿人民币天使轮融资，红杉基金、腾讯投资联…  
  IT桔子 · 2026-11-30 09:44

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
  IT之家 11 月 30 日消息，知名人工智能研究者杨立昆（Yann LeCun）正在反驳业界对扩大文本型 LLM（大语言模型的简称）规模的严重依赖。他认为，只用书面数据训练系统，永远不可能产生达到人类水平的智能。在近日的一次访谈中，…  
  IT之家 · 2026-11-30 07:33

- [IT早报 1130：苹果 iPhone Duo 内屏开裂不再默认整机换新；爱玛科技加入华为鸿图计划；张朝阳庆幸搜狐没做大模型；酷态科 10 号 Ultra 充电器补偿方案落地...](<https://www.ithome.com/1/034/258.htm>)  
  “IT早报”时间，大家好，现在是 2026 年 11 月 30 日星期一，今天的重要科技资讯有： 1. iPhone Duo 内屏开裂售后政策调整，苹果优先维修而非整机换新 苹果对 iPhone Duo 内屏开裂的售后策略已改变，现在…  
  IT之家 · 2026-11-30 07:21

- [Mercor Plans Asia Expansion as Demand for AI Training Data Grows](<https://www.theinformation.com/articles/mercor-plans-asia-expansion-demand-ai-training-data-grows>)  
  The Information · 2026-11-30 02:00

- [GPT-6.2 Astra 22 分钟锁定 1808 年匿名画册作者，引发史学界对 AI 冲击的争论](<https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/>)  
  加拿大历史学家 Mark Humphries 让 GPT-6.2 Astra 分析 Yale 图书馆藏的 1808 年匿名画册，模型 22 分钟后提出此前无人想到的作者人选 Louis-Guy-Charles-Guillaume de Rohan-Chabot。  
  The Decoder：AI News（RSS） · 2026-11-29 18:14

- [业余天文爱好者用 OpenAI Codex 和 GPT-6.2 Astra 在旧 NASA 数据中寻找系外行星候选体](<https://the-decoder.com/amateur-astronomers-use-openai-codex-to-spot-possible-new-exoplanets-in-old-nasa-data/>)  
  两名业余天文爱好者各自用 OpenAI 的 AI 工具在 NASA 旧望远镜数据中搜索系外行星。  
  The Decoder：AI News（RSS） · 2026-11-29 17:35

- [硬氪独家丨端侧AI芯片公司半年融资超20亿元，出货量已突破千万](<https://36kr.com/p/4090559552748169?f=rss>)  
  作者 \| 邱晓芬 编辑 \| 袁斯来 硬氪获悉，端侧大模型AI芯片公司「影微创新」半年累计融资规模超20亿，近期完成超10亿元C轮融资，本轮由诚通深改领投，苏创投、亦庄国投、建投投资、梁创投等跟投，老股东洪泰资本、泰达科投、深创投、锡创投、锡  
  36氪 · 2026-11-29 16:13

- [马斯克回应算力租赁质疑，嘲讽对手是“伪超大规模厂商”](<https://www.ithome.com/1/034/103.htm>)  
  IT之家援引 Wccftech 报道，马斯克否认 Anthropic 将终止 SpaceX 算力租赁的说法，称对方有意租用更多算力，谷歌也表达了加租意愿，并嘲讽其他云厂商是“伪超大规模厂商”。  
  IT之家·人工智能 · 2026-11-29 15:01

- [墨奇智能首发MORPHI Sense Kit 无本体数采方案，破题具身数据高质量供给](<https://36kr.com/p/4090401102805637?f=rss>)  
  语言模型的 scaling law已经证明，数据规模与质量决定了模型能力的上限；但机器人数据远比语言数据更难获得，真实物理世界的每一次交互，都无法像文本一样从互联网中“长”出来。如何采集和生产高质量数据，仍是今天具身行业共同面对的工程挑战。  
  36氪 · 2026-11-29 13:35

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

- [《黑神话：悟空》制作人冯骥：AI 正让智力首次脱离肉身，从劳动要素变为资本要素](<https://www.ithome.com/1/033/986.htm>)  
  《黑神话：悟空》制作人冯骥在个人公众号发表约 8000 字长文《后 AI 时代最重要的问题》，提出 AI 正在改写一条数百年未变的硬边界——智力在历史上第一次脱离肉身，从劳动要素变成资本要素。他认为大模型砸碎了智力只能绑在个体身上的生理瓶颈，而这道瓶颈此前撑起了普通人“勤学苦练→掌握技能→换取收入→获得尊重”的核心社会契约。  
  IT之家·人工智能 · 2026-11-28 19:32

- [蚂蚁集团开源医疗模型 LingSante-3.1-flash：560B 参数 MoE、25B 激活、1M 上下文](<https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/>)  
  蚂蚁集团开源医疗 AI 模型家族 LingSante，旗舰 LingSante-3.1-flash 为 560B 总参数、每 token 约 25B 激活的 MoE 模型，采用 MIT 许可证，支持 1M token 上下文， weights 已上架 Hugging Face 和 ModelScope。  
  MarkTechPost（RSS） · 2026-11-28 17:45

- [马斯克：谷歌已表示有兴趣从 SpaceX 租用更多算力](<https://www.ithome.com/1/033/898.htm>)  
  马斯克在 X 上表示，尚不确定哪家客户会采购更多算力，但谷歌已表示有兴趣从 SpaceX 租用更多算力。他称面向高带宽训练配置的大规模连续算力集群租金正在走高，约 5,000 张 GPU 以内的小规模算力租金则在下滑，SpaceX 算力的单张 GPU 平均租赁价格呈上升趋势。  
  IT之家·人工智能 · 2026-11-28 15:31

- [奥特曼宣布：OpenAI推出隐私推理，GPT-6.2修正额度错误，开发者却怒了](<https://36kr.com/p/4088907395070594?f=rss>)  
  就在刚刚，奥特曼宣布：OpenAI推出「隐私推理模式」！ 与此同时，Tibo在X上承认了错误，表示GPT-6.2 Astra和Sol的使用量的确被错误计算了。 而与之对应的对策是居然是：问题已修复，同样的工作会消耗更多流量，额度达上限的速度  
  36氪 · 2026-11-28 13:30

- [Latent Space 播客：揭秘年入约 1 亿美元的编程数据市场](<https://latent.space/p/ainews-inside-the-exploding-coding-data-market/>)  
  Latent Space 对话 G2i CEO Gabe Greenberg，拆解前沿实验室的编程训练数据市场：多家成立约一年的创业公司仅靠数据合同就做到约 1 亿美元年收入。他讲解了工程师如何设计任务、挑选起始数据并构建可给结果打分的 verifier，以及实验室为何有时会为竞争对手买不到的数据额外付费。  
  Latent Space（RSS） · 2026-11-28 11:45

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [G2i 创始人 Gabe Greenberg 拆解 AI 训练数据市场：前沿实验室如何买数据、定价与自建团队](<https://latent.space/p/inside_the_ai_training_data_market_gabe_greenberg_g2i/>)  
  G2i 创始人 Gabe Greenberg 在 AI Engineer CODE 上拆解前沿实验室采购训练数据的决策逻辑：为独家数据付溢价，或接受竞品也能买到的折扣数据。好的训练任务应略高于模型当前能力，由资深工程师设计任务、挑选种子数据并搭建可打分的 verifier。G2i 从 6000 名工程师的项目起步，在未拿 VC 的情况下从 1500 万美元做到约 1 亿美元营收预期。  
  Latent Space（RSS） · 2026-11-28 06:19

- [如何为 AI 工作流构建容错能力](<https://blog.n8n.io/fault-tolerance/>)  
  n8n 博客发布指南，讲解如何为 AI 工作流构建容错机制，以捕获那些"报告成功但实际出错"的失败。文章梳理了冗余、复制、健康检查与故障转移四要素，并介绍有界重试与指数退避、熔断器、检查点、共识算法、舱壁隔离等模式，指出 AI 智能体失败可能来自 LLM、工具与 API、状态和安全四个层面，成功响应仍需验证。  
  n8n Blog · 2026-11-28 00:39

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [美团王兴：与微信小微合作按计划推进，预计明年 AI 资本开支将低于今年](<https://www.ithome.com/1/033/748.htm>)  
  美团 CEO 王兴在业绩电话会上表示，与微信小微的合作按计划推进，双方聚焦本地服务场景，优先打磨微信生态内完整服务链路，有望挖掘微信生态内新的本地服务需求。他表示美团坚持 ROI 导向审慎投入，今年已提前锁定部分算力资源，预计明年 AI 相关资本开支将低于今年；文中还提及美团 2026 财年第三财季营收 1155.56 亿元、同比增长 21.6% 等财报数据。  
  IT之家·人工智能 · 2026-11-27 21:06

- [微信视觉团队开源 WeMM-Ecom 多模态模型家族，覆盖 0.8B 到 35B-A3B 五款规格](<https://www.ithome.com/1/033/649.htm>)  
  腾讯微信视觉团队开源多模态基础模型家族 WeMM-Ecom，涵盖 0.8B、2B、4B、9B 四款稠密模型和 35B-A3B 混合专家模型，全系列原生支持快速直答与深度思考双模式，并开放 BF16、FP8、GPTQ、GGUF 全套权重。  
  IT之家·人工智能 · 2026-11-27 18:05

- [小米汽车世界模型 2.0 发布，已在实际业务场景中落地](<https://www.ithome.com/1/033/614.htm>)  
  小米汽车发布 Xiaomi Auto World Model 2.0，支持 1—7 路摄像头视角，训练语料达 1,260 万段视频片段，在多个主流基准测试中取得 SOTA。该模型在 PAI-Bench-G 的驾驶视频生成质量评分为 78.0、机器人视频生成质量评分为 77.1，并已在合成数据生成与仿真测试等核心场景落地，已交付超过 20 万 clips 高质量合成数据。  
  IT之家·人工智能 · 2026-11-27 17:13

- [Lute获得2000万美元种子轮融资](<https://www.itjuzi.com/investevent/14708848>)  
  Lute是一家触觉物理AI科技研发商，自研融合视觉与触觉的机器人基础模型 Lute-0，弥补纯视觉方案无法感知握力、滑移、材质的缺陷，面向仓储、零售、制造的灵巧抓取场景，模型可对接第三方机器人硬件。近日，Lute获得2000万美元种子…  
  IT桔子 · 2026-11-27 16:36

- [极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [腾讯混元发布 3D 生成大模型 Hy3D 3.6，面向专业 3D 创作](<https://www.ithome.com/1/033/282.htm>)  
  腾讯混元 11 月 27 日发布 3D 生成大模型 Hy3D 3.6，面向专业 3D 创作，重点优化高模和 PBR 材质贴图生成能力。模型在训练阶段直接学习 3D 资产中几何、纹理与材质的分布，通过 VAE 压缩为统一稀疏潜在表示，再用 DiT 生成与参考图相符的几何和纹理，后训练阶段结合 SFT 与 DPO 提升效果。  
  IT之家·人工智能 · 2026-11-27 11:44

- [腾讯混元发布 Hy3D 3.6：优化高模与 PBR 材质生成，已上线腾讯云 API](<https://mp.weixin.qq.com/s/idKcOSLWE_wd5cBloQsR_Q>)  
  腾讯混元发布新一代 3D 大模型 Hy3D 3.6，重点优化高模和 PBR 材质贴图生成，面向专业 3D 创作场景。内部数百位专业美术盲测显示其几何、纹理质量和可用性显著优于业界同类模型。  
  公众号：腾讯混元 · 2026-11-27 11:02

- [OpenAI 承认 GPT-6.2 计费出错并修复，Astra 额度消耗加快 40%、Sol 加快 25%](<https://www.ithome.com/1/033/138.htm>)  
  OpenAI 修复 GPT-6.2 上线初期的计费错误，此前 GPT-6.2 Astra 和 Sol 的用量被错误折扣计价。修复后相同工作量触及上限的速度 Astra 加快 40%、Sol 加快 25%，但额度效率仍高于 GPT-6 Astra 和 6.1 Sol。  
  IT之家·人工智能 · 2026-11-27 06:59

- [Sakana AI 发布 Namazu Small：基于 Nemotron 3 Nano 的 30B 推理模型](<https://www.marktechpost.com/2026/11/26/sakana-ai-namazu-small-30b-nemotron-3-nano/>)  
  Sakana AI 发布 30B-A3B 推理模型 Namazu Small，基于 NVIDIA Nemotron 3 Nano 预训练底座做继续预训练与后训练。  
  MarkTechPost（RSS） · 2026-11-27 06:06

- [Hugging Face 上 5 个含隐藏恶意软件的 GGUF 模型累计下载 2428 次](<https://malspark.com/blog/malicious-gguf-models-hugging-face/>)  
  安全研究方 Malspark 对 Hugging Face 全部 3273389 个公开模型仓库扫描后，发现 5 个含恶意 GGUF 模型，截至 11 月 27 日累计 2428 次下载，均仍在线。  
  Hacker News：AI 热帖 · 2026-11-27 00:00

- [SGLang 将 Intel Xeon CPU 与 Intel GPU 列为一等平台：执行路径与低精度推理](<https://www.lmsys.org/blog/2026-11-27-sglang-intel>)  
  RadixArk 与 Intel 在 SGLang 上完成 Intel Xeon CPU 和 Intel GPU 两条后端执行路径的优化，CPU 侧结合 Intel AMX 矩阵计算、NUMA 感知线程绑定与 \`--enable-torch-compile\` 编译执行。  
  LMSYS Blog · 2026-11-27 00:00

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [各家族大模型自选 fursona 实测：Claude 偏爱渡鸦与章鱼，Gemini 独爱机械义体](<https://herecomesthemoon.net/2026/11/whats-claudes-fursona/>)  
  作者通过 OpenRouter 对多个大模型各查询 50 次，让它们回答并绘制自己的 fursona，总成本约 $50。结果显示 Claude 一致选择渡鸦或章鱼并倾向用行为和性格描述，Gemini 几乎每次都提到机械义体和 protogen，GPT-6.2 Astra 稳定自认是飞蛾，而多数模型对性别用词保持中性。作者提醒结果对上下文、措辞和 harness 敏感，并附完整方法论。  
  Hacker News：AI 热帖 · 2026-11-26 08:00

- [AI data centers are becoming harder to build, and neoclouds are feeling it](<https://techcrunch.com/podcast/ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it/>)  
  ⁠Nvidia has made clear⁠ it won’t backstop an AI data center until it’s nearly ready to run, and that’s landing just as n  
  TechCrunch · 2026-11-25 23:41

- [Spark AI](<https://www.producthunt.com/products/spark-ai-7>)  
  AI-native permitting &amp; diligence services for data centers  
  Product Hunt · English · 2026-11-25 15:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
