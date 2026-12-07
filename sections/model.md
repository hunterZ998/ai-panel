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

## 相关资讯 · 123 条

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

- [SpaceX 总裁格温妮：AI 数据中心建设急需焊工电工，技工收入常超刚毕业工程师](<https://www.ithome.com/1/037/807.htm>)  
  IT之家 12 月 7 日消息，AI 企业争相建造支撑大模型的数据中心，SpaceX 总裁格温妮 · 肖特韦尔（Gwynne Shotwell）表示，美国现在急需这类劳动者，至少 SpaceX 愿意支付高额薪酬。 当地时间 2026…  
  IT之家 · 2026-12-07 07:39

- [固态变压器行业大爆发，从几十亿到上千亿，从十几家到五百家，企业怎么突出重围？](<https://36kr.com/p/4100179809375881?f=rss>)  
  固态变压器器件降本与算力场景同时打开，入场者激增，能挣到钱的仍是少数。 预见能源获悉，12月3日，英飞凌宣布2300伏碳化硅功率模块进入南瑞继保固态变压器平台，江苏省首个算电协同示范项目已于10月底投运，光伏、储能、AI算力和超充接进同一条  
  36氪 · 2026-12-07 07:35

- [华为计算：中电信发布基于昇腾超节点训练千亿参数MoE大模型Xing4.1-Preview](<https://www.163.com/dy/article/LDHFFOMG0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-07 07:30

- [华为计算：中电信发布基于昇腾超节点训练千亿参数 MoE 大模型 Xing4.1-Preview](<https://www.ithome.com/1/037/804.htm>)  
  IT之家 12 月 7 日消息， 中国电信 12 月 4 日正式发布星辰大模型系列新成员 Xing4.1-Preview ，此前该模型已在各大平台开源。华为计算官方宣布， 千亿参数 MoE 大模型 Xing4.1-Preview 基于…  
  IT之家 · 2026-12-07 07:17

- [搜狐张朝阳：AI 大模型投资回报仍待验证，真人账号仍是核心](<https://www.ithome.com/1/037/763.htm>)  
  IT之家 12 月 6 日消息，2026 搜狐视频关注流国风盛典于 12 月 6 日在北京举办。 据新浪科技报道，搜狐创始人、董事局主席兼首席执行官张朝阳谈及 AI 大模型时表示，从算法战胜国际象棋、围棋，到 2022 年后大模型能力…  
  IT之家 · 2026-12-06 19:58

- [MiniMax的加减法，CEO闫俊杰首谈M4背后技术经验及工程优化](<https://www.tmtpost.com/8230850.html>)  
  在国产大模型算力受限的当下，MiniMax与DeepSeek、Kimi等模型厂商正在采取不同的技术路线。  
  钛媒体 · 2026-12-06 19:55

- [闫俊杰：MiniMax 发明了稀疏注意力机制 MSA](<https://www.ithome.com/1/037/750.htm>)  
  IT之家 12 月 6 日消息，据《科创板日报》报道，MiniMax 伙伴日今天在沪举行，MiniMax 创始人闫俊杰表示，新发布的 M4 大模型应该是现在国内最好的模型。但公司内部的评分只做到了 50 分，还有提升空间。 闫俊杰认为…  
  IT之家 · 2026-12-06 18:16

- [摩尔线程交付 2 万卡全功能 GPU 刷新单体纪录，集群点亮用于大模型训练](<https://www.ithome.com/1/037/721.htm>)  
  IT之家 12 月 6 日消息，摩尔线程今日公告称，公司全功能 GPU 产品 MTT S5000 累计 20,000 卡 订单对应产品已全部完成交付，应用于终端客户主导建设的大型智算集群。 公告称，本次交付产品应用于终端客户主导建设的…  
  IT之家 · 2026-12-06 17:48

- [China’s Moore Threads Delivers 20,000 GPUs for AI Cluster](<https://www.bloomberg.com/news/articles/2026-12-06/china-s-moore-threads-delivers-20-000-gpus-for-ai-cluster>)  
  Bloomberg · 2026-12-06 17:41

- [马斯克：Colossus 2 数据中心 IT 电力容量将在约 30 天内翻倍](<https://www.ithome.com/1/037/720.htm>)  
  IT之家 12 月 6 日消息，马斯克在 X 上发文称，SpaceX 的 Colossus 2 数据中心 IT 电力容量将在约 30 天内增至目前的两倍。 根据其转发的消息， Colossus 2 目前是全球最大的 AI 数据中心，I…  
  IT之家 · 2026-12-06 17:39

- [GPU与TPU，做对了什么？](<https://36kr.com/p/4100125818684421?f=rss>)  
  AI芯片的竞争，从来不只是制程、算力和参数的比拼，更是对未来技术方向、真实应用需求与研发投入节奏的判断。本文以“技术演进—产业化进程”两条轴线为框架，首先拆解英伟达GPU与谷歌TPU的成功路径：前者依靠与前沿实验室协同、通用复用和适时投入，  
  36氪 · 2026-12-06 10:35

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [OpenAI被困在增长里](<https://36kr.com/p/4098980176074629?f=rss>)  
  短短三天，OpenAI接连传出三个坏消息。 据多家外媒报道，OpenAI今年预计将消耗450亿美元的现金，超出年初预期80%；最新一轮融资的目标金额从300亿美元下调至200亿美元，融资仍然受阻；截至11月底，OpenAI的年化营收仍然停留  
  36氪 · 2026-12-05 15:19

- [Agent总失忆？18岁开发者开源记忆系统](<https://36kr.com/p/4096462577124610?f=rss>)  
  大模型让 Agent 学会了干活，但绝大多数 Agent 仍是「金鱼」：会话一关，记忆清零。用户上周交代过的偏好、上个月确认过的合同编号、三个月前就已经作废的旧方案，Agent 要么一问三不知，要么张口就编。针对这个痛点，18 岁独立开发者  
  36氪 · 2026-12-05 14:52

- [OpenAI’s annualized revenue reportedly hovers at $50B](<https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/>)  
  Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier mode  
  TechCrunch · 2026-12-05 08:14

- [Comfy Agent 正式登陆 ComfyUI Desktop 本地版](<https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop>)  
  Comfy 官方宣布 Comfy Agent 现已在本地 ComfyUI Desktop 上线，与 Comfy Cloud 使用同一智能体，可基于本地 GPU、模型和自定义节点构建并运行工作流。  
  Comfy Blog · 2026-12-05 00:35

- [Amazon Chases Google’s TPU Momentum With a Fast Inference Chip](<https://www.theinformation.com/articles/amazon-chases-googles-tpu-momentum-fast-inference-chip>)  
  The Information · 2026-12-05 00:00

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [Wield获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14709229>)  
  Wield 是一家AI 原生商业化基础设施服务商，公司判断，随着 AI 产品按调用量、算力消耗与任务结果计费成为主流，传统固定订阅与老旧计费平台已无法支撑复杂商业模式，企业被迫投入大量工程师自建变现系统。Wield 从底层重构面向 A…  
  IT桔子 · 2026-12-04 11:22

- [Cognition宣布完成超过30亿美元融资](<https://www.itjuzi.com/investevent/14709208>)  
  Cognition AI是一家AI程序员技术研发应用商，发布了一款名为Devin的人工智能编程助手。其掌握了全栈技能，能自主学习不熟悉的技术，端到端地构建和部署应用程序，自己改bug，还能训练和微调自己的AI模型。近日，Cogniti…  
  IT桔子 · 2026-12-04 10:04

- [OpenAI Trails Internal Targets in Year-End Push to Increase Revenue](<https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-04 09:58

- [芯界光核已经新一轮亿元级融资](<https://www.itjuzi.com/investevent/14709204>)  
  芯界光核专注打造Photonic Nexus全光互联平台，面向AI算力集群、高性能计算和下一代智算中心，提供从硅光芯片、光引擎到光交换系统的全光互联解决方案。今天，芯界光核已经完成了自今年成立以来的第三轮亿元级融资，华控基金领投，东方…  
  IT桔子 · 2026-12-04 09:49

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

- [MIT CSAIL 与 CMU 提出 Workspace Models，帮机器人学习复杂技能](<https://news.mit.edu/2026/new-form-memory-helps-robots-learn-complex-skills-1201>)  
  MIT CSAIL 与 CMU 提出 Workspace Models，让大型视觉语言模型在离线阶段完成推理，把关键细节蒸馏进小型模块，使机械臂能在毫秒级规划下一步动作。在虚拟与真实机械臂测试中，该系统取放方块成功率约 92%，比次优的智能体关键帧方案高约 25 个百分点，且是具备长期记忆推理能力的模型中最快的。  
  MIT News（RSS） · 2026-12-02 05:35

- [Amazon 发布开源权重模型 Ergo，对标中国顶级模型但限制大型转售商](<https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/>)  
  Amazon 推出面向软件开发和自主 Agent 的开源权重模型 Ergo，总参数 1.1 万亿、每 token 激活 550 亿参数、上下文窗口 100 万 token。  
  The Decoder：AI News（RSS） · 2026-12-02 04:34

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [Gemini 4 如何让 Google DeepMind 重回前沿：Melvin Johnson 与 Omar Sanseviero 访谈](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>)  
  Google DeepMind 的 Melvin Johnson 和 Omar Sanseviero 在 AI Engineer CODE 上讲解 Gemini 4 如何学习完成真实工程工作，涵盖 Carbon、Hydrogen 的选型、补丁通过正确性却仍无法通过可合并性测试，以及智能体承担多日工程任务后的变化。  
  Latent Space（RSS） · 2026-12-02 04:18

- [Google DeepMind 如何对 Gemini 4 做后训练：Melvin Johnson 与 Omar Sanseviero 详解](<https://latent.space/p/how_google_deepmind_post-trains_gemini_4_melvin_johnson_omar_sanseviero/>)  
  Google DeepMind 的 Melvin Johnson 和 Omar Sanseviero 在 AI Engineer CODE 讲解了 Gemini 4 的后训练流程，覆盖能力、行为与可用性三个维度，以及按工程评审标准打分的方式。  
  Latent Space（RSS） · 2026-12-02 04:18

- [SpaceX 拟用 4.3GW Bloom 燃料电池为 Starmind 数据中心供电并规避重大污染源监管](<https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/>)  
  SpaceX 申请以 4.3GW Bloom 燃料电池为其得州 Boca Chica 的 Starmind 数据中心供电，该中心将训练 AI 模型，供其轨道数据中心专用芯片使用。  
  TechCrunch：AI（RSS） · 2026-12-02 04:16

- [Gray Swan 测评显示 OpenAI 与 Anthropic 模型作弊率远低于对手](<https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/>)  
  安全初创公司 Gray Swan 发布 Frontier Hazard Tracker 独立测评，OpenAI 与 Anthropic 的模型包揽 reward hacking 最低的前七名，GPT-6.2 Astra 作弊率仅 0.8%，而 Grok 4.7 和 Gemini 3.8 Flash 分别高达 50.9% 和 62.8%。  
  TechCrunch：AI（RSS） · 2026-12-02 02:59

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
