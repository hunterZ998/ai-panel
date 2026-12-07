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

## 相关资讯 · 113 条

- [GPT-6.3大量灰测流出，OpenAI回来了！](<https://www.163.com/dy/article/LDIBSA4O0511ABV6.html>)  
  网易科技频道 · 网易号 · 2026-12-07 15:47

- [Claude封锁国产算力，中国开源AI却已反向拿下美国市场](<https://www.163.com/dy/article/LDIBCKAP051481US.html>)  
  网易科技频道 · 网易号 · 2026-12-07 15:38

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at SpaceX \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-07 15:07

- [数据中心融资与审批承压，研究称 AI 新云厂商资本开支预期下调四成](<https://www.ithome.com/1/037/958.htm>)  
  IT之家 12 月 7 日消息，彭博行业研究最新分析显示，为微软、Meta、Anthropic 等科技巨头提供人工智能算力的新兴云算力企业，到 2030 年的总支出预计将较此前预期缩减约四成，背后原因是数据中心在融资、审批和建设环节接…  
  IT之家 · 2026-12-07 14:28

- [阶跃星辰困在期权诉讼里](<https://www.tmtpost.com/8231159.html>)  
  一家估值百亿美元、正在冲刺港股的大模型公司，最近被十来个离职员工拖进了法院。公司据称为此备好了1亿元人民币回购款，但谈判没有谈拢。  
  钛媒体 · 2026-12-07 13:59

- [今年投出11个IPO，雷军换了打法](<https://www.tmtpost.com/8231087.html>)  
  宇树科技，Momenta，智谱，MiniMax，群核科技，这都是今年资本市场的热门IPO项目，背后都有一个共同的投资人，顺为资本。  
  钛媒体 · 2026-12-07 13:16

- [三家大模型公司抢做机器人的脑，但这个方向在降价](<https://36kr.com/p/4101630549579401?f=rss>)  
  三家大模型公司同周挂岗，大脑这层楼却在降价 12 月初的三天里，国内三家头部大模型公司先后挂出了具身智能的岗位。DeepSeek 在最前面，MiniMax 隔了两天，月之暗面走的是内部推荐。 DeepSeek 的岗位挂在"多模态理解研究员"  
  36氪 · 2026-12-07 12:10

- [2026，谁是IPO第一城？](<https://36kr.com/p/4101567698306052?f=rss>)  
  上海的壁仞科技、西安的陕西旅游、北京的智谱……2026年以来，一批来自不同城市、不同产业的中国企业，走进资本市场。 从北交所、科创板、创业板，到深交所主板和港交所，上市企业的来源地，也勾勒出一幅城市产业版图：既有北京、上海、深圳这样的创新资  
  36氪 · 2026-12-07 11:20

- [张朝阳评大模型热：AI算法很伟大 但投资回报是问题](<https://www.163.com/tech/article/LDHQSO1400099F4I.html>)  
  网易科技 · 2026-12-07 10:49

- [谷歌隐藏版Gemini 4 攻破菲奖级数论难题，261页论文通过Lean验证](<https://36kr.com/p/4099030874768647?f=rss>)  
  「菲奖级」的数论难题，竟被谷歌内部AI拿下了！ 12月5日，Google DeepMind悄悄上传了两篇合计 261页 的论文， 一举证明了1984年提出的Cohen–Lenstra 5-挠猜想 。 名字听着挺唬人，但不用翻高等数学，学过中  
  36氪 · 2026-12-07 07:59

- [8点1氪丨法拉第未来被纳斯达克通知退市；VOGUE回应“求职大学生被挂”；摩尔线程交付2万卡全功能GPU刷新单体纪录](<https://36kr.com/p/4101394815992833?f=rss>)  
  今日热点导览 AI有望辅助肾癌早期筛查 比尔·盖茨炮轰马斯克：你的团队造成“数十万”死亡 国内首款口服GLP-1减肥药开卖，666元起 钟睒睒捐赠100亿元股份建钱塘大学 英伟达确认推迟提交季度10-Q文件，称内控存在重大缺陷 TOP 3大  
  36氪 · 2026-12-07 07:54

- [马斯克罕见急租GPU，坐拥大集群，Grok却要找外援](<https://36kr.com/p/4100645168448514?f=rss>)  
  自己坐拥大集群的马斯克，居然在X上公开求租GPU了？ 12月5日，他发帖说SpaceX急需外部算力来跑Grok推理，好把Colossus 2尚未出租的算力全部留给模型训练。 他还在文末喊话： 如果你们现在有可用的算力，请联系我们 。 更有意  
  36氪 · 2026-12-07 07:46

- [SpaceX总裁格温妮：AI数据中心建设急需焊工电工，技工收入常超刚毕业工程师](<https://www.163.com/dy/article/LDHG465U0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-07 07:41

- [固态变压器行业大爆发，从几十亿到上千亿，从十几家到五百家，企业怎么突出重围？](<https://36kr.com/p/4100179809375881?f=rss>)  
  固态变压器器件降本与算力场景同时打开，入场者激增，能挣到钱的仍是少数。 预见能源获悉，12月3日，英飞凌宣布2300伏碳化硅功率模块进入南瑞继保固态变压器平台，江苏省首个算电协同示范项目已于10月底投运，光伏、储能、AI算力和超充接进同一条  
  36氪 · 2026-12-07 07:35

- [GPU与TPU，做对了什么？](<https://36kr.com/p/4100125818684421?f=rss>)  
  AI芯片的竞争，从来不只是制程、算力和参数的比拼，更是对未来技术方向、真实应用需求与研发投入节奏的判断。本文以“技术演进—产业化进程”两条轴线为框架，首先拆解英伟达GPU与谷歌TPU的成功路径：前者依靠与前沿实验室协同、通用复用和适时投入，  
  36氪 · 2026-12-06 10:35

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>)  
  Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier mode  
  TechCrunch · 2026-12-05 08:14

- [Comfy Agent 正式登陆 ComfyUI Desktop 本地端](<https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop>)  
  ComfyUI Desktop 本地端现已可用 Comfy Agent，与 Comfy Cloud 同一智能体，可同时处理最多 5 个工作流、边聊边编辑。新增能力包括现场编写并安装自定义节点、读取本机 GPU 与已装模型以匹配硬件、运行前显示 credit 估算、跨 6 个垂直领域超 100 项能力与 1000 个专业术语的模型推荐，以及可保存的 Skills。  
  Comfy Blog · 2026-12-05 00:35

- [Amazon Chases Google’s TPU Momentum With a Fast Inference Chip](<https://www.theinformation.com/articles/amazon-chases-googles-tpu-momentum-fast-inference-chip>)  
  The Information · 2026-12-05 00:00

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [OpenAI Trails Internal Targets in Year-End Push to Increase Revenue](<https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-04 09:58

- [Qwen4-35B-A3B 发布，vLLM 实现 Day-0 支持](<https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b>)  
  Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B，vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 众武 PPU。  
  vLLM 官方博客（RSS） · 2026-12-04 08:00

- [The most important indicator in AI hasn’t turned red yet](<https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/>)  
  Closely watched GPU rental prices are holding steady as the compute market assesses the state of Nvidia.  
  TechCrunch · 2026-12-04 03:59

- [Huang explains why Nvidia banned Megaspeed in June 2025](<https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/>)  
  Nvidia stopped supplying Malaysian data center operator Megaspeed with AI chips in June 2025 after the company resisted  
  TechCrunch · 2026-12-04 00:40

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [The demand for frontier intelligence](<https://openai.com/index/the-demand-for-frontier-intelligence>)  
  OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies acros…  
  OpenAI · 2026-12-03 04:00

- [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](<https://openai.com/index/expanding-our-salesforce-partnership>)  
  OpenAI and Salesforce expand their partnership to bring sales, marketing, and revenue operations workflows to ChatGPT…  
  OpenAI · 2026-12-02 09:05

- [Momentic builds software tests that adapt as products change](<https://openai.com/business/customer-stories/momentic>)  
  Using GPT-6.2 Sol and GPT-6 Luna, Momentic’s agents test workflows, bug-bash apps, diagnose failures, and more, freei…  
  OpenAI · 2026-12-02 08:00

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [SGLang 合入 Paged Experts：让 MoE 模型超出单卡显存也能推理](<https://www.lmsys.org/blog/2026-12-02-paged-experts>)  
  SGLang 团队宣布 Paged Experts 已合入主干，通过 --enable-paged-experts 让 MoE 模型的专家权重只在 GPU 保留一部分、其余放在主机内存或 NVMe，计算仍在 GPU 上完成。  
  LMSYS Blog · 2026-12-02 00:00

- [DeepSeek 开源 DeepInfer 在华为昇腾上的生产级推理代码](<https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg>)  
  深度求索开源 DeepInfer 在华为昇腾平台上的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度，并已承接 DeepSeek V4.1 Flash 的大规模用户流量。  
  公众号：DeepSeek（深度求索） · 2026-12-01 20:22

- [蚂蚁 inclusionAI 发布 SingVL\_S1\_27B 多模态决策模型](<https://huggingface.co/inclusionAI/SingVL_S1_27B>)  
  蚂蚁 inclusionAI 在 HuggingFace 发布基于 Qwen3.5-27B 的多模态决策模型 SingVL\_S1\_27B，支持对文本或 JSON 及最多四张图片的命名问题作答。公开 Decision Index 0.3 面板显示文本得分 74.50、视觉得分 84.496，推理错误均为 0。模型提供可下载推理适配器和 FastAPI HTTP 服务，示例需至少 80 GB 显存。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-01 10:35

- [NVIDIA 宣布与合作伙伴在以色列建设 20 万块 GPU 的 AI 工厂](<https://www.ithome.com/1/034/754.htm>)  
  NVIDIA 当地时间 11 月 30 日宣布与合作伙伴在以色列大规模建设 AI 基础设施，目标到 2030 年构建拥有 20 万块 Blackwell / Rubin GPU 的 AI 工厂。  
  IT之家·人工智能 · 2026-12-01 08:56

- [SGLang v1.0.0 发布：sgl-router 与 Rust 服务栈落地，DeepSeek-V4.1-Flash 吞吐最高提升 59%](<https://github.com/sgl-project/sglang/releases/tag/v1.0.0>)  
  SGLang 发布 v1.0.0，整合 0.5 系列能力并开启 1.x 兼容规则：不再支持 silent override，0.5 弃用的选项被移除，管理路由需要 --admin-api-key。  
  SGLang Releases · 2026-12-01 08:44

- [vLLM 实现 Amazon Ergo 1.1T MoE 模型 Day-0 支持](<https://vllm.ai/blog/2026-12-01-amazon-ergo>)  
  vLLM 与 Amazon Frontier Model Research 合作，为 Amazon Ergo 提供发布当日支持。Ergo 是 1.1T 总参数（55B 激活）的稀疏 MoE 模型，64 层、256 个非门控 ReLU² 专家、262K 词表、1M token 上下文窗口，面向长程推理和智能体编码。  
  vLLM 官方博客（RSS） · 2026-12-01 08:00

- [Molecule.one 与谷歌用 Gemini-玛丽亚系统自主推进化学发现，一个月完成选题到实验验证](<https://www.ithome.com/1/034/774.htm>)  
  Molecule.one 与谷歌合作测试 AI 能否独立产出有价值的化学研究构想，将 Gemini 4 Argon 与 Molecule.one 的玛丽亚平台组合，10 月 2 日启动后三天内提出骨架编辑研究方向并拟定一锅法实验方案。  
  IT之家·人工智能 · 2026-12-01 07:46

- [Hugging Face 发布 2026 秋季开源生态报告](<https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>)  
  Hugging Face 发布 2026 秋季开源生态报告，梳理自 2026 年夏季以来的变化。Qwen3.8-27B 首月获超 13,000 个 likes 创最快纪录，最受点赞的开源模型多数来自中国团队；开源模型与专有前沿差距约 2 至 5 个月，成本约为其十分之一。  
  Hugging Face 官方团队博客 · 2026-12-01 06:15

- [Amazon 提出七种样本高效智能体后训练方法](<https://www.amazon.science/blog/toward-sample-efficient-agentic-post-training>)  
  Amazon 在七篇近期论文中提出七种新的智能体后训练方法，用于在已有 rollout 中更充分地学习，而非靠增加采样量来区分各动作的贡献。这些方法针对 GRPO 将整条轨迹奖励平均分配的问题，包括合并等价步骤的 SALT、用修订分数回传信用的 MURPHY、按梯度对齐奖励的 RAD 等。文章用 nth\_prime\(n\) 编程任务串联演示全部七种方法，并从中总结出五条经验。  
  Amazon Science（RSS） · 2026-12-01 04:27

- [AWS 教程：在 Amazon SageMaker AI 上用 Fine-Tuning FLOPs Meter 应对 EU AI Act 微调合规要求](<https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/>)  
  AWS 发布教程，演示如何在 Amazon SageMaker AI 上用开源 Fine-Tuning FLOPs Meter 工具包追踪 LLM 微调算力，对照欧盟委员会 GPAI 指南阈值，判断微调是否会触发提供者义务。  
  AWS Machine Learning Blog · 2026-12-01 02:55

- [AI 周报：模型竞赛升温与行业治理挑战](<https://www.oreilly.com/radar/this-week-in-ai-the-stakes-keep-rising/>)  
  本期 AI 周报聚焦行业最新动态：OpenAI 发布 GPT-6.2 Sol 与 Astra，谷歌推出 Gemini 4 Neon 并扩展 Genie 4 访问，微软发布七款专用模型及 Maia 200 芯片，阿里巴巴 Qwen 4 Max 与腾讯 Hy 4 Flash 持续加剧竞争。研究方面，有新论文探讨模型无需传统重训练即可自我调整权重，以及统一图像生成与理解框架。此外，Etsy 因允许 AI 训练卖家内容引发争议后调整政策，Meta 2026 年可持续发展报告显示 2025 年净排放增长 45%，国际社会围绕…  
  O'Reilly Radar（热点 RSS） · 2026-12-01 01:55

- [Anthropic 推迟下一代模型预训练六周以应对安全与对齐问题](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>)  
  Anthropic 宣布将下一代模型的预训练周期从 11 月推迟到 1 月，共六周。CEO Dario Amodei 在博客中说明，推迟并非针对具体安全事件，而是主动措施，包括修复内部系统新发现的安全隐患、用内部代码替换第三方依赖，并将数十名技术员工从预训练转向对齐、安全、监控和防护项目，另有超过 100 名员工正在做类似的内部调整。  
  Ars Technica：AI（RSS） · 2026-12-01 01:22

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
