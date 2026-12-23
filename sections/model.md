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

## 相关资讯 · 99 条

- [淘肯智能宣布完成8000万元天使轮融资](<https://www.itjuzi.com/investevent/14710574>)  
  淘肯智能成立于2026年，是一家大模型推理服务公司，业务覆盖Token工厂等。公司日前宣布已于近期完成8000万元天使轮融资，投后估值1.28亿元。本轮融资由智谱、并行科技、趋境科技、共绩科技等共同参与。本轮资金将主要用于扩建Toke…  
  IT桔子 · 2026-12-23 15:28

- [IPO 以来表现最差两天，Anthropic 纳入纳指 100 后股价累跌 11%](<https://www.ithome.com/1/046/217.htm>)  
  IT之家 12 月 23 日消息，据彭博社报道，当地时间 22 日，Anthropic 股价大幅下挫。此前，该股在纳入科技股占比较高的纳斯达克 100 指数前持续走高，但指数调整完成后便开始回落。 当天，Anthropic 股价下跌…  
  IT之家 · 2026-12-23 14:55

- [消息称 SK 海力士拟在美国硅谷示范数据中心，用于实际测试 AI 内存](<https://www.ithome.com/1/046/209.htm>)  
  IT之家 12 月 23 日消息，韩联社当地时间昨日报道称，SK 海力士将在美国硅谷建设一座示范性的 1\~5MW 数据中心。 该站点不是用于处理计算负载，而是为了在客户“家门口”检验 SK 海力士自家 AI 内存与客户芯片搭配后在真实…  
  IT之家 · 2026-12-23 14:44

- [几句话指令就够了：OpenAI 最强网安 AI GPT-6.2 Cyber 几乎无人干预攻破路由器系统](<https://www.ithome.com/1/046/191.htm>)  
  IT之家 12 月 23 日消息， OpenAI 于 12 月 21 日发布网络安全专用模型 GPT-6.2 Cyber ， 称其几乎无需人工指导，就能独立分析并攻破路由器固件。 在 OpenAI 内部测试中，研究人员只给了模型一份热…  
  IT之家 · 2026-12-23 13:53

- [Kimi K3.2 Flash AI 智能水平追平 Kimi K3.1 Pro，智能体知识媲美 GPT-6.3 Astra](<https://www.ithome.com/1/046/186.htm>)  
  IT之家 12 月 23 日消息，根据 Artificial Analysis 机构公布的最新评测数据，在智能指数基准中， 月之暗面旗下 Kimi K3.2 Flash 模型（max） 达到 43 分，与旗舰 Kimi K3.1 Pr…  
  IT之家 · 2026-12-23 13:33

- [李飞飞团队发布 Martel 同日硬刚 OpenAI：不靠写代码建 3D，一分钟造出可编辑三维世界](<https://www.ithome.com/1/046/182.htm>)  
  GPT-Ada、Claude Opus 5.6 扎堆亮相的这一天，李飞飞团队也放了个大招！ 全新生成式 3D 世界模型 —— Martel，正式亮相。 难怪有网友直呼： Martel、Ada、Opus 5.6…… 今天也太疯狂了！ 有…  
  IT之家 · 2026-12-23 13:04

- [上线 167 天：OpenAI GPT-5.6 Sol / Terra AI 北京时间明日退役](<https://www.ithome.com/1/046/177.htm>)  
  IT之家 12 月 23 日消息，根据 OpenAI 官方公告， GPT-5.6 Sol 和 GPT-5.6 Terra 两款 AI 模型将于太平洋时间 12 月 23 日上午 10 点（北京时间 12 月 24 日凌晨 2 点）退休…  
  IT之家 · 2026-12-23 12:09

- [从200万字到4分钱，Kimi 的杨植麟变了](<https://36kr.com/p/4124213974079110?f=rss>)  
  月之暗面每获得一个付费用户需要投入多少钱？一个付费会员平均每个月消耗多少算力？企业客户的API业务毛利率是多少？海外用户在订阅到期之后，还有多少人愿意继续付费？ 两年多以前，杨植麟曾经遇到过一个幸福的烦恼。 2024年3月，月之暗面宣布，旗  
  36氪 · 2026-12-23 12:03

- [Micro1收购All Hands](<https://www.itjuzi.com/merger/14729>)  
  All Hands是一家开源 AI 技术服务商，主推 OpenHands 自主软件开发智能体平台，项目前身为 OpenDevin。产品采用 MIT 开源许可，不绑定单一大模型，可在隔离沙箱中独立完成代码编写、测试、依赖管理、问题排查等…  
  IT桔子 · 2026-12-23 11:41

- [揭秘 Anthropic“育儿经”：精筛 Claude AI 训练数据，专防它对东家产生敌意](<https://www.ithome.com/1/046/097.htm>)  
  IT之家 12 月 23 日消息，科技媒体 The Decoder 昨日（12 月 22 日）发布博文，报道称根据 Anthropic 在其系统卡片中披露的细节， 训练数据过滤类别包含“可能导致 Claude 与 Anthropic…  
  IT之家 · 2026-12-23 11:18

- [上海将发放词元补贴，出台一揽子政策支持 OPC（初创微型企业）创新创业](<https://www.ithome.com/1/046/096.htm>)  
  IT之家 12 月 23 日消息，上海市政府办公厅今天（23 日）发布《关于加快人工智能驱动创新创业生态建设的实施意见》，上海市经济信息化委同步印发“沪十条”配套措施。 据了解，随着大模型与各类 AI 工具能力不断成熟，“超级个体”凭…  
  IT之家 · 2026-12-23 11:15

- [佰维预告其首款 AI SSD M350A：以固态硬盘助力更大模型本地运行](<https://www.ithome.com/1/046/088.htm>)  
  IT之家 12 月 23 日消息，佰维 \(Biwin\) 本月 17 日发布 CES 2027 参展预告，宣布将在本次消费电子展上带来 其首款 AI SSD 产品 M350A 。 这一固态硬盘“ 旨在帮助用户在本地 PC 上运行更大型的…  
  IT之家 · 2026-12-23 10:42

- [澜昆微电子获得新一轮数亿元Pre-A轮融资](<https://www.itjuzi.com/investevent/14710506>)  
  澜昆微电子是一家光互连企业。公司聚焦算力互连（scale-up）赛道，重点研发高带宽光接口（OIO）芯片及芯粒集成方案，产品同时覆盖NPO/CPO核心芯片和模块小型化方案。通过与国内头部计算、交换芯片和整机企业的合作，为大规模AI算力…  
  IT桔子 · 2026-12-23 10:04

- [澜昆微完成Pre-A轮融资：近20家VC投一个稀缺团队](<https://www.pedaily.cn/first/201873.shtml>)  
  国内光互连芯片企业上海澜昆微电子，今年光博会上发布国内首款符合OCI MSA标准的光电集成光I/O芯片，对标国际一流。公司已完成数亿元Pre-A轮融资，股东涵盖达晨财智、芯联资本等知名创投及大模型、芯片、算力、基板等产业链资本，构建起…  
  投资界 · 2026-12-23 09:16

- [算力阶级](<https://36kr.com/p/4123415246737410?f=rss>)  
  11月20日，Anthropic的数学家 Levent Alpöge 宣布，自己与Claude合作完成了黎曼猜想证明。 几小时后，斯坦福大学教授Ravi Vakil趁开会间隙，匆匆发布数学家 Alessandro Masullo 长达940  
  36氪 · 2026-12-23 08:15

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [Anthropic Suffers Worst Two-Day Drop Since IPO as AI Sells Off](<https://www.bloomberg.com/news/articles/2026-12-22/anthropic-s-nasdaq-inclusion-rout-worsens-as-ai-trade-gets-hit>)  
  Bloomberg · 2026-12-23 02:27

- [产能，全部售罄，排到2035](<https://36kr.com/p/4123189035634944?f=rss>)  
  AI基础设施建设热潮，正在将半导体产业链的产能争夺推向新的阶段。 从GPU、HBM到先进封装，AI芯片制造的每一个关键环节都在面临产能压力。而在芯片之外，一些过去并不那么引人关注的基础材料、设备零部件和电子元器件，也开始成为制约AI硬件出货  
  36氪 · 2026-12-22 21:45

- [Opus 5.6 实测：失去信任的旗舰模型，拿了第一也留不住用户](<https://36kr.com/p/4123331972747272?f=rss>)  
  到了年底，硅谷的大模型牌局反而打得更激烈、不给竞争对手留喘气时间了。 OpenAI 前脚刚亮出前沿模型 GPT-Ada，Anthropic 后脚就在当地时间 12 月 21 日端出了 Claude Opus 5.6 和 Sonnet 5.6  
  36氪 · 2026-12-22 21:40

- [杨植麟和梁文锋，争当“闪电侠”](<https://36kr.com/p/4123280544028552?f=rss>)  
  Kimi发布了首款Flash模型K3.2 Flash，每百万token输入2元、输出8元、缓存命中4分钱，三项API单价完全对齐DeepSeek V4.1 Flash的高峰价。 同样输出100万token，K3.1 Pro收68元，Flas  
  36氪 · 2026-12-22 21:28

- [大模型圣诞表演赛：新王轮流做，前沿能力分级卖，明年是应用大年？](<https://36kr.com/p/4123290569166851?f=rss>)  
  GPT 6.3 Astra 刚炸翻全网没多久，昨晚 GPT-Ada 就来了。而当大家还在惊艳于 Ada 在硬件设计、量化交易等领域上的能力提升时，担忧英伟达 CUDA 壁垒削弱时，盘后Anthropic 也马不停蹄地发布了 Claude 5  
  36氪 · 2026-12-22 20:59

- [2026 ，他们离开字节、华为去创业](<https://36kr.com/p/4123158879883522?f=rss>)  
  去年被小米辞退时，王腾恐怕没想到，一年后再站上发布会舞台，自己要介绍的是一枚智能戒指和一套近万元的睡眠系统。那场发布会的最后，他放出一页PPT，上面只有八个字：「感谢小米，感谢雷总。」 同一时期，离开华为的王云鹤在研究怎么给不同的大模型分配  
  36氪 · 2026-12-22 20:44

- [给AI“降温”成了大生意，有人靠火箭技术干出一家独角兽](<https://36kr.com/p/4123242719481858?f=rss>)  
  AI机房急缺冷却设备，让散热赛道成了新的造富风口。 当地时间12月11日，洛杉矶数据中心冷却初创公司Karman Industries宣布完成3.2亿美元（约合人民币21.5亿元）B轮融资，投后估值达到16亿美元（约合人民币107亿元）。  
  36氪 · 2026-12-22 20:24

- [德豪润达宣布拟收购临港元企51%股权](<https://www.itjuzi.com/merger/14719>)  
  临港元企是一家AI算力服务商，目前主要从事算力服务，通过采购并持有服务器及配套设施，结合设计与运维能力，向客户提供算力支持。德豪润达12月22日公告，公司拟以现金支付方式，收购上海商汤智能科技有限公司和上海临港数创经济发展有限公司分别…  
  IT桔子 · 2026-12-22 18:10

- [中国电信天翼AI完成二轮增资](<https://www.itjuzi.com/investevent/14710411>)  
  中国电信天翼AI是中国电信集团开展人工智能业务的科技型、能力型、平台型专业公司。公司自主打造“全模态、全尺寸、全国产”的星辰通用大模型底座，实现了语义、语音、视觉、多模态能力全覆盖，是国内首家央企自研开源大模型。公司日前完成二轮增资引…  
  IT桔子 · 2026-12-22 15:02

- [Claude Opus 5.6](<https://www.producthunt.com/products/claude>)  
  Anthropic's new model for coding, design and 3D builds  
  Product Hunt · English · 2026-12-22 04:08

- [LFM3-DFlash2](<https://www.producthunt.com/products/lfm2>)  
  Run on-device LLMs up to 4.5x faster with draft trees  
  Product Hunt · English · 2026-12-22 03:09

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [Google.org 设立研究激活基金，资助科学家验证 AI 生成假设](<https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/>)  
  Google.org 设立新的研究激活基金，为科学家提供算力、技术和资金，帮助其将 AI 辅助提出的假设推进到真实实验。首批九家机构获资助，涵盖癌症风险、抗病香蕉、mRNA 疗法等方向。Google 称，Gemini 模型在 Co-Scientist 等科学智能体框架中可加速假设生成，但实验室验证资源不足成为新瓶颈。  
  Google Blog：Models &amp; Research · 2026-12-18 01:00

- [大模型跨 GPU 节点训练：在哪里切分模型（上篇）](<https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>)  
  AWS 在 p5en.48xlarge 节点上的内部测试显示，把 TP 16 跨节点切分会损失 47% 吞吐量，而 EFA 静默回退到 TCP sockets 会损失 64%。文章给出五步多节点训练工作流：验证 NCCL 走 EFA、读取节点拓扑、把张量并行留在节点内、按拓扑排序 rank、让调度器就近放置节点。测试中布局的影响远大于节点放置，节点间距拉大 27% 仅损失约三分之一百分点吞吐。  
  AWS Machine Learning Blog · 2026-12-18 00:07

- [大模型跨 GPU 节点切分指南（下）：推理部署](<https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-2-inference/>)  
  AWS 给出跨 GPU 节点推理的五条决策规则：模型放得下就复制，放不下就把 pipeline parallelism 放在节点间、tensor parallelism 留在节点内。  
  AWS Machine Learning Blog · 2026-12-18 00:07

- [用 SageMaker AI optimizer 从基线到最佳模型：微调与托管实战](<https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>)  
  文章以 Banking77 银行客服意图分类为例，演示 Amazon SageMaker AI optimizer 的智能体如何提出计划、设定评估指标、测试 Bedrock 与 JumpStart 上的现成模型建立基线，再按需进行提示词优化与微调，并在排行榜上比较后部署最佳模型。  
  AWS Machine Learning Blog · 2026-12-18 00:02

- [研究者用 Claude 与 GPT 在数字档案中发现 1593 年莎士比亚法庭文件](<https://the-decoder.com/ai-models-uncover-earliest-known-shakespeare-court-document-from-1593-in-digitized-legal-records/>)  
  一名研究者借助 Claude Fable 5.2 和 GPT-Astra，在 Glyph Machina 数据库中发现了此前未知的 1593 年莎士比亚法庭文件，将莎士比亚与演员 Richard Burbage 的最早已知关联提前了一年半。  
  The Decoder：AI News（RSS） · 2026-12-17 23:19

- [Physical Intelligence 发布机器人模型 π1，任务时长接近七分钟](<https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/>)  
  Physical Intelligence 发布机器人基础模型 π1，训练时同时使用机器人动作数据与语言、图像、视频。内部测试中，π1 的任务时长增长到接近七分钟，目标是完成拆杂货、做饭、组装线束等更长的多步骤任务。  
  The Decoder：AI News（RSS） · 2026-12-17 23:06

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [IBM Research 提出程序化推理 ProgInf：把请求编译成可自检的 Python 程序](<https://research.ibm.com/blog/programmatic-inference-compiling-requests-into-self-verifying-programs?utm_medium=rss&utm_source=rss>)  
  IBM Research 提出程序化推理 ProgInf，让程序生成器把请求编译成带检查与修复逻辑的 Python 程序，再由 Granite 4.1 基座模型执行其中的模型调用。在 7 项指令遵循基准上，3B 与 8B 平均分分别提升 4.7 和 5.3 分，3B 加 ProgInf 达到直接推理 8B 的水平（42.1 对 41.0）。目前提供托管演示，适配器与工具包计划后续分享。  
  IBM Research：AI · 2026-12-17 23:00

- [国家能源局预计 2030 年中国算力用电将达 8000 亿千瓦时](<https://www.ithome.com/1/043/771.htm>)  
  国家能源局预计，到 2030 年中国算力用电量将达 8000 亿千瓦时，约占全社会用电量的 6%，相当于 8 个三峡电站的年发电量。电力规划设计总院副院长饶建业称，这是现阶段电力规划的基础保障规模而非上限。清鹏 AI 创始人李中阳认为，中国算力扩张主要受制于芯片供应，储能是现阶段实现算电协同的主要技术手段。  
  IT之家·人工智能 · 2026-12-17 22:48

- [博主演示 GPT-6.3 Astra 解析马赛克并识别文字](<https://www.ithome.com/1/043/767.htm>)  
  博主 @笪屹超人 分享，GPT-6.3 Astra 可直接解析马赛克并准确识别其中的文字，操作仅用 1 分 51 秒。该能力受马赛克形式限制，像素越小识别越准，单块尺寸 20×20 像素以上则无法识别。博主建议打码时用纯色不透明色块完整覆盖，或先涂黑再打码。  
  IT之家·人工智能 · 2026-12-17 22:31

- [清华研究者用 GPT-6.3 Astra 构建椭圆曲线密码理论攻击](<https://the-decoder.com/gpt-6-3-astra-helps-a-tsinghua-researcher-build-a-theoretical-attack-on-widely-used-web-and-bitcoin-encryption/>)  
  清华大学研究者 Kaiyi Zhang 称，他用 GPT-6.3 Astra 在 Codex 中构建了求解椭圆曲线离散对数问题的经典算法，对保护比特币和网页流量的椭圆曲线密码学构成理论攻击。该预印本方法目前仍太慢，无法用于现实攻击，在 256 位曲线上也未超越现有方法。Zhang 表示预印本大部分由 AI 生成，尚无人完整核查并理解其中内容。  
  The Decoder：AI News（RSS） · 2026-12-17 20:47

- [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 语音视频对话模型](<https://the-decoder.com/google-releases-gemini-live-1-and-gemini-live-duplex-1-for-voice-and-video-conversations/>)  
  Google 发布 Gemini Live 1 和 Gemini Live Duplex 1 两款语音视频对话模型，均基于 Gemini 4 Live。Live 1 面向生产环境语音智能体，支持 70 多种语言；Duplex 1 主打英语，可边看实时视频边说话并允许用户插话。  
  The Decoder：AI News（RSS） · 2026-12-17 19:56

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
