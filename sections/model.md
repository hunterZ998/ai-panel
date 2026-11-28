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

## 相关资讯 · 96 条

- [多平台已下架“纸质短剧” ，OpenAI反诉苹果窃密，我国太空数据中心在轨技](<https://www.163.com/dy/article/LCS38ABR051196HN.html>)  
  网易科技频道 · 网易号 · 2026-11-29 00:12

- [谷歌Tibo亲授Gemini 4 Neon内部打开方式！第一步：删光旧规则](<https://www.163.com/dy/article/LCRSNGTK0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-11-28 22:26

- [刚刚，8192张昇腾训出285B大模型！权重开源，32页训练手册全公开](<https://www.163.com/dy/article/LCRS44SE0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-11-28 22:12

- [Sakana AI CEO 谈自研基础模型 Sawara：不止于日本国家安全](<https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/>)  
  Sakana AI 计划本月启动自研基础模型 Sawara 的训练，目标在 2027 年初训练并发布一个小规模版本，随后推出更大版本。CEO David Ha 表示，Sawara 的长期愿景是支持日本工业与制造业，短期则瞄准网络安全等敏感场景的本地部署需求。Sakana 此前已推出 AI 编排系统 Fugu 和面向日语的语言模型 Namazu。  
  TechCrunch：AI（RSS） · 2026-11-28 22:00

- [资本泡沫破了，AI应用与中国公司的机会就来了](<https://www.tmtpost.com/8221264.html>)  
  算力便宜了，机会轮到应用。  
  钛媒体 · 2026-11-28 20:55

- [【数智周报】 黄仁勋回归英伟达，恢复CEO职务；Anthropic CEO以IPO发行价出售337.8万股，套现约2.8亿美元；英伟达暂停向四个东南亚国家出货服务器](<https://www.tmtpost.com/8221485.html>)  
  （11月23日\~11月28日）黄仁勋将于12月3日出席美国国会参议院听证会；马斯克称SpaceX AI已落后对手，出租算力比自研更划算；月之暗面宣布Kimi科研支持计划开放申请  
  钛媒体 · 2026-11-28 18:37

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

- [“打不过，”马斯克公开认输AI模型之争，向员工承认“落后于对手”，警告浪费GPU者将被开除](<https://36kr.com/p/4087944117123713?f=rss>)  
  “因为打不过，所以卖算力。”这不是外界的嘲讽，而是马斯克（Elon Musk）亲自给AI部门员工群起的名字。 据美国媒体报道，马斯克近期已经在SpaceX内部向员工摊牌：公司自家的AI模型开发落后于竞争对手，与其拿GPU训练Grok，不如直  
  36氪 · 2026-11-27 20:31

- [AI算力基础设施盈利分化加剧，主体与收入性质决定谁能先盈利](<https://36kr.com/p/4087846166821249?f=rss>)  
  同样一座智算中心，由地方国资平台出资建设，与由云厂商联合芯片厂共建运营，从立项第一天起就在两本不同的账上： 前者的钱来自财政资金与固定资产投资，收入靠机架出租、政府购买与补贴政策；后者的钱来自经营性现金流，收入跟着自有业务的调用量走，按用量  
  36氪 · 2026-11-27 19:15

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

- [OpenAI 修复 GPT-6.2 计费错误后用户额度消耗加快](<https://the-decoder.com/gpt-6-2-astra-users-now-hit-limits-40-faster-after-openai-patched-a-pricing-error/>)  
  OpenAI 修复 GPT-6.2 推出期间的计费错误，据 Codex 工程师 Thibault Sottiaux 称，用户现在触及限额的速度比上周快 40%（Astra）和 25%（Sol），但额度仍比 GPT-6 Astra 和 GPT-6.1 Sol 更耐用。  
  The Decoder：AI News（RSS） · 2026-11-27 01:28

- [Hugging Face 上 5 个含隐藏恶意软件的 GGUF 模型累计下载 2428 次](<https://malspark.com/blog/malicious-gguf-models-hugging-face/>)  
  安全研究方 Malspark 对 Hugging Face 全部 3273389 个公开模型仓库扫描后，发现 5 个含恶意 GGUF 模型，截至 11 月 27 日累计 2428 次下载，均仍在线。  
  Hacker News：AI 热帖 · 2026-11-27 00:00

- [SGLang 将 Intel Xeon CPU 与 Intel GPU 列为一等平台：执行路径与低精度推理](<https://www.lmsys.org/blog/2026-11-27-sglang-intel>)  
  RadixArk 与 Intel 在 SGLang 上完成 Intel Xeon CPU 和 Intel GPU 两条后端执行路径的优化，CPU 侧结合 Intel AMX 矩阵计算、NUMA 感知线程绑定与 \`--enable-torch-compile\` 编译执行。  
  LMSYS Blog · 2026-11-27 00:00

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

- [Zipher获得5300万美元A轮融资](<https://www.itjuzi.com/investevent/14708739>)  
  Zipher是一家AI数据基础设施提供商，为 Agent 驱动的数据工作流提供智能执行层，依据客户设定的 SLA 与预算自动调度、改写、优化云数据任务，原生兼容主流云与数据工具链，帮助企业降低算力成本、稳定数据管道。近日，Zipher…  
  IT桔子 · 2026-11-26 14:45

- [腾讯混元开源草稿模型 DFly2，让 Hy4 flash 吐字提速 4.2 倍](<https://mp.weixin.qq.com/s/d1HMHrSEChCJiBRZ0tNOyg>)  
  腾讯混元开源新一代草稿模型 DFly2，作为加速组件挂在 Hy4 flash 旁，在权重与输出不变的前提下提升吐字速度，单项最高提速 4.2×。DFly2 专为 DSA 类稀疏注意力大模型和长上下文场景设计，通过 KV Share 与 Index Share 复用目标模型的 KV cache 和 indexer 选出的至多 2,048 个位置，实现零额外 KV 显存。  
  公众号：腾讯混元 · 2026-11-26 14:33

- [闪科光联获得数千万人民币天使轮融资](<https://www.itjuzi.com/investevent/14708730>)  
  闪科光联是一家MicroLED光互联服务提供商，专注于 MicroLED 高速光互连芯片与光引擎研发，致力于为下一代数据中心、AI 集群和超算中心提供低成本、低功耗、高带宽密度的新一代互连方案。近日，闪科光联获得数千万人民币天使轮融资…  
  IT桔子 · 2026-11-26 13:56

- [NVIDIA 开源 Nemotron 3.5 Parse 训练数据集与微调配方并提升推理速度](<https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin>)  
  NVIDIA 在此前发布 Nemotron 3.5 Parse 文档解析模型的基础上，开源三个训练数据集（Synthetic Charts V1 约 998 万样本、Synthetic Tables V1 100 万样本、OCR Synthetic Multilingual v2 约 790 万样本）并发布完整微调配方。  
  Hugging Face 社区博客（混合发现） · 2026-11-26 13:05

- [铠侠与英伟达合作，探索用 SSD 将 GPU 有效显存扩展至 PB 级](<https://www.ithome.com/1/032/722.htm>)  
  铠侠与英伟达启动面向 AI 应用的概念验证，探索借助英伟达 SCADA 软件与铠侠 SSD 将 GPU 有效显存扩展至 PB 级。验证在英伟达 GB200 NVL72 机架级系统上展开，搭载 144 块 7.68TB 的 KIOXIA XD8 系列 E1.S NVMe SSD，总容量约 1.106PB，将测试处理 2 万亿个向量构成的数据库，并支持以 512 字节为单位随机访问 SSD。  
  IT之家·人工智能 · 2026-11-26 12:00

- [报告称 SpaceX 下调 AI 算力租赁价格，降幅约 20%\~35%](<https://www.ithome.com/1/032/716.htm>)  
  SemiAnalysis 11 月 25 日发布报告称，SpaceX 将小型计算集群的 Blackwell GPU 现货租赁价格从每 GPU 小时约 15.0 至 15.5 美元下调至 10 至 12 美元，降幅约 20% 到 35%。  
  IT之家·人工智能 · 2026-11-26 11:50

- [中国牵头制定的人工智能训练数据质量国际标准 ISO/IEC 5259-4:2024 成 30 余个欧洲国家合规评估技术参考](<https://www.ithome.com/1/032/714.htm>)  
  中国专家牵头制定的 ISO/IEC 5259-4:2024 已被欧洲相关机构采纳，成为 30 余个欧洲国家人工智能合规评估的重要技术参考，应用于训练数据采集、标注与质量判断等环节。该标准明确了人工智能训练数据全生命周期的质量管理流程与技术要求。我国目前已牵头研制 29 项人工智能基础共性国际标准，并联合多国编制生成式人工智能风险应对指南国际标准提案。  
  IT之家·人工智能 · 2026-11-26 11:47

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [各家族大模型自选 fursona 实测：Claude 偏爱渡鸦与章鱼，Gemini 独爱机械义体](<https://herecomesthemoon.net/2026/11/whats-claudes-fursona/>)  
  作者通过 OpenRouter 对多个大模型各查询 50 次，让它们回答并绘制自己的 fursona，总成本约 $50。结果显示 Claude 一致选择渡鸦或章鱼并倾向用行为和性格描述，Gemini 几乎每次都提到机械义体和 protogen，GPT-6.2 Astra 稳定自认是飞蛾，而多数模型对性别用词保持中性。作者提醒结果对上下文、措辞和 harness 敏感，并附完整方法论。  
  Hacker News：AI 热帖 · 2026-11-26 08:00

- [Hugging Face 教程：用 Qwen3-0.6B 训练四智能体集群学会通信](<https://huggingface.co/blog/training-swarms>)  
  Hugging Face 发布多智能体系列博客第一篇，用 TRL 在 Hugging Face Jobs 上复现 s³ 论文的信息聚合任务，训练四个共享 Qwen3-0.6B 策略的智能体学会通信。  
  Hugging Face 官方团队博客 · 2026-11-26 08:00

- [Together AI 将 Kimi-K3.1-Pro 的老挝语翻译能力蒸馏进 Qwen3.8-27B](<https://www.together.ai/blog/distilling-kimi-into-qwen>)  
  Together AI 发现 Qwen3.8-27B 无法写老挝语，会以泰语作答，FLORES-200 上仅得 5.5 chrF++。团队用 Kimi-K3.1-Pro 作教师做 off-policy 蒸馏，在约 3,800 条翻译上训练 LoRA 后，学生模型达到 44.3 分、为教师分数的 93%，全部输出为老挝文，且保住了泰语能力，全部实验成本 $260。  
  Together AI 研究与产品博客（RSS） · 2026-11-26 08:00

- [AI data centers are becoming harder to build, and neoclouds are feeling it](<https://techcrunch.com/podcast/ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it/>)  
  ⁠Nvidia has made clear⁠ it won’t backstop an AI data center until it’s nearly ready to run, and that’s landing just as n  
  TechCrunch · 2026-11-25 23:41

- [Spark AI](<https://www.producthunt.com/products/spark-ai-7>)  
  AI-native permitting &amp; diligence services for data centers  
  Product Hunt · English · 2026-11-25 15:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
