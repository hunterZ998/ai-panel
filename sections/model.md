# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页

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

## 相关资讯 · 145 条

- [NYC’s One-Day $60 Million Anthropic Haul Shows AI Revenue Boost](<https://www.bloomberg.com/news/articles/2026-12-03/nyc-s-one-day-60-million-anthropic-haul-shows-ai-revenue-boost>)  
  Bloomberg · 2026-12-04 03:00

- [Huang explains why Nvidia banned Megaspeed in June 2025](<https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/>)  
  Nvidia stopped supplying Malaysian data center operator Megaspeed with AI chips in June 2025 after the company resisted  
  TechCrunch · 2026-12-04 00:40

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [MiniMax 旗舰模型 M4 发布：长程编码性能明显提升，适配华为 950DT 及平头哥真武 M890 等国产芯片](<https://www.ithome.com/1/036/619.htm>)  
  IT之家 12 月 3 日消息，MiniMax 今日正式发布其新一代原生多模态大模型 M4，并首发上线 MiniMax Code。MiniMax 承诺将在完成内部及第三方安全评测后继续开放模型权重。 该模型总参数达 2.74 万亿，单…  
  IT之家 · 2026-12-03 21:43

- [国星宇航：联合中国电信完成首次智传网调用太空算力，将词元流上传至卫星](<https://www.ithome.com/1/036/617.htm>)  
  IT之家 12 月 3 日消息，12 月 3 日，国星宇航宣布，其联合中国电信人工智能研究院（TeleAI）在“星算”计划算力卫星上完成智传网（AI Flow）首次调用太空算力。 据官方公布信息，此次试验实现了太空算力对“词元流”的在…  
  IT之家 · 2026-12-03 21:36

- [全新智己 LS9 内饰官图公布：30 英寸 6K 全景座舱屏，12 月 10 日亮相](<https://www.ithome.com/1/036/604.htm>)  
  IT之家 12 月 3 日消息，智己汽车今日公布全新智己 LS9 内饰官图，新车将于 12 月 10 日亮相。 据其介绍，该车搭载高通骁龙 8797 旗舰芯片，配备 30 英寸 6K 全景智慧座舱屏，千问大模型全面加持更聪明的 IM…  
  IT之家 · 2026-12-03 20:51

- [警惕OpenAI，成为AI产业下一个“大雷”](<https://36kr.com/p/4096443947648002?f=rss>)  
  OpenAI，现在可能正在变成AI行业最大的那个“雷”。 你敢信吗？今年3月，OpenAI还是资本市场的绝对顶流，顶着8520亿美元的天价估值，一口气融了1220亿美元，直接把全球私募融资的天花板给捅穿了。 这才过去八个多月，剧本直接反转。  
  36氪 · 2026-12-03 20:46

- [每天花1300美元调用Claude，竟被Anthropic突然封禁，AI公司“喊冤”：代码和日志都可以给，可解释一周无人回应](<https://36kr.com/p/4096334575878917?f=rss>)  
  如果你每天花近 1300 美元（约合人民币 8656 元）调用一个大模型，突然有一天，它告诉你：“你的组织已被暂停使用该模型。”你会是什么反应？ 更离谱的是，你既没有欠费，也没有拿它训练自己的模型，只是在正常跑自动化测试——这不是假设，而是  
  36氪 · 2026-12-03 19:33

- [独家｜字节Seed首次分享大模型技术思考和路线](<https://36kr.com/p/4096279477109254?f=rss>)  
  文｜邓咏仪 张雨忻 编辑｜张雨忻 今年7月的Seed内部会议上，字节跳动高层明确“不蒸馏”引发关注。但他们怎样做出这个决定，有哪些考虑，并没有太多公开信息。 《智能涌现》了解到，字节跳动Seed管理层朱文佳今天在2026字节跳动奖学金活动的  
  36氪 · 2026-12-03 18:15

- [大模型天才，集体转向机器人](<https://36kr.com/p/4096261676811008?f=rss>)  
  大模型行业还在疯狂抢人， 一批做大模型的人，却开始转身去造机器人了。 近日，据《晚点LatePost》报道，前Kimi、混元研究总监谭旭加入智元机器人，负责下一代具身模型研发。 无独有偶。《Z Finance》也报道称，前OpenAI研究员  
  36氪 · 2026-12-03 18:14

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [OpenAI拟打造定制芯片数据中心，已与软银旗下SB Energy开始洽谈](<https://www.pedaily.cn/first/198109.shtml>)  
  OpenAI据悉正在与SB Energy洽谈，计划在SB Energy租赁的数据中心内安装约300兆瓦的OpenAI定制设计的Jalapeno芯片。该合作有望加强定制AI芯片的吸引力，从而打击GPU供应商的定价权。（财联社）  
  投资界 · 2026-12-03 08:10

- [AWS Helps OpenAI and Anthropic Models Run in Private Data Centers](<https://www.theinformation.com/briefings/aws-helps-openai-anthropic-models-run-private-data-centers>)  
  The Information · 2026-12-03 06:18

- [The demand for frontier intelligence](<https://openai.com/index/the-demand-for-frontier-intelligence>)  
  OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies acros…  
  OpenAI · 2026-12-03 04:00

- [DeepSeek加华为，国产算力这回真跑通了？](<https://www.163.com/dy/article/LD6MJ749051196HN.html>)  
  网易科技频道 · 网易号 · 2026-12-03 03:03

- [谷歌发布 Gemini 4 Live / Gemini 4 Live Translate：初始延迟降至 0.39 秒，新增 2000+ 预设语音](<https://www.ithome.com/1/036/051.htm>)  
  谷歌发布 Gemini 4 Live 与 Gemini 4 Live Translate 两款模型，大幅压低实时交互延迟。  
  IT之家·人工智能 · 2026-12-03 01:36

- [Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate 实时音频模型](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/>)  
  Google 发布 Gemini 4 Live 和 Gemini 4 Live Translate 两款实时音频模型。  
  Google Blog：AI（RSS） · 2026-12-03 01:00

- [AI2 发布开源视觉网页智能体 MolmoWeb 2，27B 版用 RL 提升 browsing 任务成功率](<https://huggingface.co/blog/allenai/molmoweb2>)  
  AI2 发布视觉网页智能体 MolmoWeb 2，开源三个尺寸的模型权重、训练数据、训练代码与数据生成 pipeline，基于 Qwen3.5 经两阶段 SFT 和异步 RL 训练。  
  Hugging Face 社区博客 · 2026-12-02 23:59

- [George Hotz 称 AI 现在比他更聪明且领先不会很快消失](<https://the-decoder.com/us-security-hacker-george-hotz-says-ai-is-now-smarter-than-he-is-and-wont-lose-that-lead-anytime-soon/>)  
  著名黑客 George Hotz 发文称 AI 现在比他更聪明，且这一领先不会很快消失。他表示 GPT-6.2 Astra 写短代码块更优，Gemini 4 Neon 写 GPU kernel 更好，Claude Fable 5.2 协调多个 Opus 实例在时间压力下搭出了性能更好的服务器，并承认自己低估了进展。  
  The Decoder：AI News（RSS） · 2026-12-02 23:01

- [OpenAI 向更多 ChatGPT 用户开放 Dots 智能体，移动端将新增专属入口](<https://www.ithome.com/1/036/035.htm>)  
  据 CNET 报道，OpenAI 正在向 ChatGPT Plus 订阅用户、企业版用户及欧洲地区用户开放 Dots 智能体，该产品于今年 9 月 DevDay 首次推出，基于 GPT-6 Astra 模型，可主动独立完成任务。  
  IT之家·人工智能 · 2026-12-02 22:59

- [IBM 发布 Granite Docling V2 开源 2B 与 500M 视觉语言模型，可将页面转为 DocLang 结构化文档](<https://www.marktechpost.com/2026/12/02/ibm-granite-docling-v2-doclang-document-conversion/>)  
  IBM Docling 团队发布 Granite Docling V2，包含 2B 和 500M 两个 Apache 2.0 开源视觉语言模型，可将页面图像单次转换为保留元素类型、位置和阅读顺序的 DocLang 标记。  
  MarkTechPost（RSS） · 2026-12-02 21:17

- [Sequoia, Index, and Bessemer back Ora’s $75M bet to make the web ready for AI agents](<https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/>)  
  Ora, valued at $435M just six months after its founding, is working with Google, Anthropic and OpenAI on AI agent resear  
  TechCrunch · 2026-12-02 21:00

- [AWS 发布 Trainium3SR 双芯片方案，并计划 2028 年底前再部署 200 万块 Nvidia GPU](<https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/>)  
  AWS 在 re:Invent 2026 上发布 Trainium3SR 双芯片组合，用搭配定制 SRAM 芯片加速解码阶段，Ergo 模型的生成速度预期从 400 tokens/s 提升到 2,200 tokens/s，先以 Ergo Turbo 有限预览推出。  
  The Decoder：AI News（RSS） · 2026-12-02 20:41

- [IPO暴富之后，ANT员工居然不花钱？](<https://36kr.com/p/4094983536793472?f=rss>)  
  Anthropic上市之后，硅谷一夜之间多了一批身家千万乃至上亿美元的富豪。但那些奢侈品商家可能要失望了。 据外媒报道，尽管身价暴涨，Anthropic的员工们却似乎并没有表现出多么旺盛的消费欲望。他们对名表、豪车、私人飞机兴趣寥寥，倒是让  
  36氪 · 2026-12-02 20:34

- [大模型研发要放缓？两派吵起来了](<https://36kr.com/p/4094843431147140?f=rss>)  
  12月1日，Anthropic与OpenAI两家公司的首席执行官达里奥、山姆前后脚发声，不约而同都将矛头指向了前沿AI研发的速度。 达里奥呼吁通过立法放缓前沿AI发展速度，山姆则与总裁布罗克曼在《人类必须始终掌控未来》宣言中主张，为超级智能  
  36氪 · 2026-12-02 20:20

- [国产大模型出海：流量已经到手，钱呢？](<https://36kr.com/p/4094908498575877?f=rss>)  
  2026年，被视为国产大模型出海元年。从硅谷到欧洲，越来越多的公司开始用上中国大模型。 在美国，DoorDash把基础性工作交给月之暗面的Kimi K2.6，只把最难的任务留给Anthropic的旗舰模型；AI Agent创业公司Lindy  
  36氪 · 2026-12-02 20:01

- [华硕电脑游戏本产品总监陈炼煜：智能体电脑“五维”算力品质助力OPC高效创新 \| 36氪 2026WISE商业之王大会](<https://36kr.com/p/4095000813502977?f=rss>)  
  AI 把工具的门槛压到史上最低之后，真正卡住一个人的，变成了另一件事：从「想到」到「收到」中间那道坎——第一笔钱、第一个回头客、第一次有人愿意替你说话。11月27日，WISE2026商业之王大会「了不起的OPC」分会场在北京亦庄举行——议程  
  36氪 · 2026-12-02 19:33

- [Paul Iusztin 讲解如何从零构建 LLM wiki 项目记忆层](<https://www.oreilly.com/radar/build-an-llm-wiki-from-first-principles/>)  
  作者在 O'Reilly Radar 发表教程，用三个递进练习展示如何用纯 Markdown 文件构建 LLM wiki：原始资料存入不可变的 raw/ 目录，由 LLM 提取实体和概念生成页面，只有至少两个不同来源同时提及的对象才获得独立页面，从而形成低噪声音识图。  
  O'Reilly Radar（热点 RSS） · 2026-12-02 19:33

- [Mistral 发布 Keyrings 无失真水印与 TextOrca 检测器，支持投机解码并给出完整实验结果](<https://mistral.ai/news/keyrings-textorca-watermark/>)  
  Mistral 发布 LLM 文本水印方案 Keyrings 及其检测器 TextOrca：采样用密钥化 Gumbel-max 加多组隐藏 keyring 保持输出多样性，检测器以概率分箱权重和闭式保守 p 值免校准工作。  
  Mistral AI：News（网页） · 2026-12-02 18:46

- [生数科技开源 Motubrain 2.0，20B/8B 权重与 288.02 小时真机数据一并公开](<https://mp.weixin.qq.com/s/xdzlfRp4nUosWQJIcTo_lA>)  
  生数科技正式开源面向物理世界的 Agentic 模型 Motubrain 2.0，含 20B 世界动作模型（预训练、蒸馏、SFT 及评测权重）、8B WAM Nano、推理与机器人执行代码，并首批开放 288.02 小时、36,688 条 Episodes 的真机操作数据。  
  公众号：生数科技（Vidu·视频） · 2026-12-02 18:03

- [沐曦杨建：国产 GPU 最终只能活下来三家公司，竞争早已不止于单卡性能](<https://www.ithome.com/1/035/815.htm>)  
  沐曦股份联合创始人、CTO 杨建在接受《福布斯中国》采访时判断，国产 GPU 最终可能只容纳三家大型厂商，未进前三的企业将很难参与核心市场竞争。他认为随着英伟达将产品迭代周期压缩至 16 至 17 个月，竞争已扩展到推理响应速度、软件适配、集群建设和规模化交付能力。  
  IT之家·人工智能 · 2026-12-02 17:35

- [Prior Labs 发布 TabPFN-4：单次前向传播可处理 1000 万行上下文](<https://www.marktechpost.com/2026/12/02/prior-labs-tabpfn-4-tabular-foundation-model-10-million-rows/>)  
  Prior Labs 发布表格基础模型 TabPFN-4，可在单次前向传播中使用最多 1000 万行作为上下文，是 TabPFN-3.5 上限 1M 行的 10 倍；在 1 块 NVIDIA RTX PRO 6000 上预测 10M 行用时 38 分钟。  
  MarkTechPost（RSS） · 2026-12-02 16:38

- [Ai2 发布 MolmoWeb 2 开源视觉网页智能体系列，用 RL 提升长程浏览能力](<https://allenai.org/blog/molmoweb2>)  
  Ai2 发布 MolmoWeb 2 视觉网页智能体系列，提供 4B 到 27B 三种规模的模型权重、训练数据、训练代码和数据生成管线。  
  Ai2 / Allen Institute for AI（RSS） · 2026-12-02 16:00

- [谷歌 Antigravity 用 Gemini 4 Neon 纯公式在表格中生成 3D 光影](<https://www.ithome.com/1/035/663.htm>)  
  谷歌在 Antigravity 平台通过 /swarm 多智能体协作调用 Gemini 4 Neon，将一张霓虹灯标志照片转换为含 10 万个单元格的谷歌表格图像。演示未使用嵌入图片或 Apps Script，完全依靠原生电子表格公式实现边缘检测、三维深度着色及六种照明模式。Gemini 4 Neon 于 11 月 18 日推出，定位兼顾前沿智能与快速完成任务的中高端模型。  
  IT之家·人工智能 · 2026-12-02 15:19

- [OpenAI 将 Dots 扩展至 ChatGPT Plus，底层由 GPT-6.2 Sol 驱动](<https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus>)  
  OpenAI 宣布将 Dots 扩展到 ChatGPT Plus，该功能由 GPT-6.2 Sol 驱动。OpenAI 将该模型在生物和化学领域的能力定为 High 级别，相关评估与防护措施的完整说明见 GPT-6.2 Sol 系统卡中 Biological and Chemical Capabilities 部分。  
  OpenAI：部署安全与系统卡（网页） · 2026-12-02 15:00

- [Google DeepMind 发布开源模型 CellGemma，预测细胞对药物与 CRISPR 扰动的响应](<https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/>)  
  Google DeepMind 与 Google Research 发布开源生物基础模型 CellGemma，基于 Gemma 4 E4B 构建，以 Apache 2.0 许可开源，可预测细胞对药物、细胞因子和 CRISPR 编辑的响应。  
  MarkTechPost（RSS） · 2026-12-02 14:54

- [GLM-5.4 正式上线火山方舟，满血版 API 开放调用](<https://mp.weixin.qq.com/s/IJNa2c_u0ZzvUGmTQv8MFA>)  
  智谱 GLM-5.4 正式上线火山方舟 API，这是智谱首款采用 Loop Transformer 架构的旗舰模型，新增视觉理解能力并全面提升泛 Coding 性能，可覆盖视频制作、游戏开发、3D 建模和机械设计。火山方舟称其效果与推理性能与原厂高度一致，开发者无需自建部署架构即可零门槛调用满血版。豆包工作与方舟 Agent Plan 同步首发接入，个人版订阅用户享限时 8 折优惠。  
  公众号：火山引擎 · 2026-12-02 14:30

- [Amazon 发布 1.1T 参数开源权重 MoE 编码模型 Ergo](<https://www.marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model/>)  
  Amazon Frontier Model Research 发布开源权重模型 Amazon Ergo，为 1.1T 总参数的 MoE 架构、每 token 激活 55B 参数，支持 1M 上下文和 128K 最大输出，权重已在 Hugging Face 以商用许可提供。  
  MarkTechPost（RSS） · 2026-12-02 14:25

- [用生成式 AI 编写量子代码：IBM 谈 Qiskit agent skills 与最佳实践](<https://research.ibm.com/blog/ai-for-quantum-code?utm_medium=rss&utm_source=rss>)  
  IBM 介绍如何用生成式 AI 和 LLM 辅助 Qiskit 量子代码开发，并推出 Qiskit agent skills 将模型连接到可信的 IBM Quantum 资源以减少过时代码。  
  IBM Research：AI · 2026-12-02 13:00

- [Redwood Research：防止 AI 破坏安全研究将非常困难](<https://blog.redwoodresearch.org/p/preventing-ai-research-sabotage-will>)  
  Redwood Research 作者发文分析 AI 模型蓄意破坏安全研究的问题，认为当前一致性检查、训练改进和 CoT 监控等防御技术都不足以应对更强大模型，依赖自动化 AI 安全研究的策略成功率不高。  
  Redwood Research：Blog（RSS） · 2026-12-02 10:08

- [亚马逊发布开放权重推理模型 Ergo，称比 Kimi K3.1 Pro 快 50%、成本低约 10%](<https://www.ithome.com/1/035/434.htm>)  
  亚马逊在拉斯维加斯年度大会上发布开放权重能动推理模型 Ergo，面向企业智能体和软件开发，开放权重地址为 https://huggingface.co/Amazon-FMR/Ergo。  
  IT之家·人工智能 · 2026-12-02 09:42

- [OpenAI 推出 GPT-6.2 Cyber 网络安全模型，Token 使用效率更高](<https://www.ithome.com/1/035/427.htm>)  
  OpenAI 于当地时间 12 月 1 日宣布推出全新模型 GPT-6.2 Cyber，称其具备前所未有的网络安全能力且 Token 使用效率更高。作为与亚马逊 AWS 拓展合作的一部分，OpenAI 将为关键服务领域的网络安全应用场景提供最高 2,500 万美元的 AWS 信用额度，并通过联合前置部署的工程服务直接协助客户。  
  IT之家·人工智能 · 2026-12-02 09:23

- [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](<https://openai.com/index/expanding-our-salesforce-partnership>)  
  OpenAI and Salesforce expand their partnership to bring sales, marketing, and revenue operations workflows to ChatGPT…  
  OpenAI · 2026-12-02 09:05

- [Latent Space AI News 汇总：Amazon 发布 1.1T 开放权重模型 Ergo、Anthropic 公布格密码量子算法论文](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)  
  Latent Space 的 AINews 期刊汇总 12 月 1 日动态。  
  Latent Space（RSS） · 2026-12-02 08:02

- [Momentic builds software tests that adapt as products change](<https://openai.com/business/customer-stories/momentic>)  
  Using GPT-6.2 Sol and GPT-6 Luna, Momentic’s agents test workflows, bug-bash apps, diagnose failures, and more, freei…  
  OpenAI · 2026-12-02 08:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页
