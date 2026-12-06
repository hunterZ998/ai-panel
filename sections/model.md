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

## 相关资讯 · 120 条

- [公安部网安局通报 2026 年 AI 大模型监督检查情况：超六成企业训练数据环节存在问题](<https://www.ithome.com/1/037/692.htm>)  
  IT之家 12 月 6 日消息，公安部网安局今日发文称，公安机关依照《公安机关网络空间安全监督检查办法》（公安部令第 176 号）的工作要求，以“全链打击、类案打击、生态治理”为导向，坚持打管衔接，对网络运营者、数据处理者、个人信息处…  
  IT之家 · 2026-12-06 15:39

- [【数智周报】DeepSeek开源华为昇腾平台生产级推理代码；OceanBase首轮融资超40亿元，估值超240亿元；Anthropic因AI安全推迟下一代模型训练](<https://www.tmtpost.com/8230067.html>)  
  （11月30日-12月5日）DeepSeek发布AI风险管理政策；鸿蒙生态设备规模已破14.8亿；DeepSeek单款模型达100万亿Token创历史新高；ChatGPT付费用户规模突破1亿；谷歌170亿美元加码数据中心；智元完成最新…  
  钛媒体 · 2026-12-06 15:30

- [天思智慧推出国产 AI 计算终端 E310 星核 Pro AI 智算盒，基于海光 1000 系列 CPU](<https://www.ithome.com/1/037/681.htm>)  
  IT之家 12 月 6 日消息，天思智慧 \(SKYSI\) 昨日宣布推出国产 AI 计算终端设备 —— E310 星核 Pro AI 智算盒。 这一硬件产品 基于海光 1000 系列 CPU ； 可通过扩展槽安装后摩智能国产算力加速卡…  
  IT之家 · 2026-12-06 14:56

- [MiniMax 闫俊杰：M4 重回前沿是因为意识到“我们首先是一家大模型公司”](<https://www.ithome.com/1/037/674.htm>)  
  IT之家 12 月 6 日消息，MiniMax 今日举办 2026 伙伴日活动。 据界面新闻报道，MiniMax 创始人兼 CEO 闫俊杰在现场表示，近期发布的 M4 可能是目前“国内最好的模型”。 他复盘称，此前 M3 模型做得“非…  
  IT之家 · 2026-12-06 14:31

- [字节跳动朱文佳：未来国产卡可能会为大规模 AI 训练提供关键支撑](<https://www.ithome.com/1/037/614.htm>)  
  IT之家 12 月 6 日消息， 2026 字节跳动奖学金颁奖典礼于 12 月 3 日在北京举行 ，字节跳动大模型后训练相关负责人朱文佳在现场做了分享。 朱文佳坦言，在这一次的 AI 浪潮中，“ 我们目前没跑在最前面 ”。“客观来讲，…  
  IT之家 · 2026-12-06 11:03

- [GPU与TPU，做对了什么？](<https://36kr.com/p/4100125818684421?f=rss>)  
  AI芯片的竞争，从来不只是制程、算力和参数的比拼，更是对未来技术方向、真实应用需求与研发投入节奏的判断。本文以“技术演进—产业化进程”两条轴线为框架，首先拆解英伟达GPU与谷歌TPU的成功路径：前者依靠与前沿实验室协同、通用复用和适时投入，  
  36氪 · 2026-12-06 10:35

- [美国大模型为何再度领先？从蒸馏到RSI，中美AI模型竞争可能迈入新阶段](<https://www.tmtpost.com/8230262.html>)  
  从最新榜单变化切入，复盘国产大模型此前依靠工程优化、蒸馏快速追赶的历程，剖析算力受限、蒸馏通道收窄等挑战，重点解读 RSI 递归自改进带来的新竞争逻辑，提出中国需搭建自主闭环研发体系的判断。  
  钛媒体 · 2026-12-06 09:25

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

- [Anthropic罕见公开预训练Loss曲线：警告外界严重高估最强模型训练算力！](<https://36kr.com/p/4098562168521729?f=rss>)  
  AI圈最核心的商业机密，如今正在摊开。 几周前，OpenAI 首席科学家 Jakub Pachocki 公开了OpenAI预训练损失曲线。他提议：只要用「预训练 Loss」这把尺子，就能量出 AI 的危险边界。 但就在刚刚，Anthropi  
  36氪 · 2026-12-05 11:58

- [9点1氪丨小林制药毒保健品已致数百人死亡；英伟达向部分员工发放一次性股票奖励；“一代神车”宝来停产停售](<https://36kr.com/p/4098629352489990?f=rss>)  
  今日热点导览 国内金饰克价涨至1123元 Qwen4-35B开源，平头哥真武芯片提供大规模推理服务 微信读书回应大量账号被封 Anthropic将于12月21日纳入纳斯达克100指数 马斯克：人形机器人预计2027年Q4实现规模化生产 TO  
  36氪 · 2026-12-05 09:09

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

- [端侧多模态，让智能离人更近的学科](<https://36kr.com/p/4097643354080263?f=rss>)  
  大模型的下一场竞争，会发生在手机里。 过去两年，人们对人工智能的所有体验几乎都由云端供给：你在屏幕上敲下一句话，指令穿过网络抵达千里之外的数据中心，图形处理器算完后再把结果传回。每一次对话都在实时消耗算力，用户越多，云端账单拉得越长，这也是  
  36氪 · 2026-12-04 21:40

- [大模型越强，机器人的“大脑”越不值钱](<https://36kr.com/p/4097835301426822?f=rss>)  
  近日，大模型企业密集招聘具身智能方向人才。 DeepSeek官网正式放出具身智能方向的招聘岗位，挂出的岗位包括多模态理解研究员和Agent数据策略工程师，工作方向覆盖数据、算法、具身智能、机器人仿真和真机验证。 根据《财经》报道，MiniM  
  36氪 · 2026-12-04 21:14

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

- [MiniMax 发布 M4：2.74 万亿参数原生多模态模型，支持百万 Token 上下文](<https://mp.weixin.qq.com/s/W7QO62j4ltKKipv5VIgD9w>)  
  MiniMax 发布 M4，2.74 万亿参数、单 Token 激活 660 亿、支持百万 Token 上下文，官方称其为迄今最智能的模型。全部 68 个注意力层采用新稀疏注意力 MSA2 与 MFlashKV，单 Token KV 容量下降 4 倍，Decoding 吞吐提升 8 倍，可运行在华为 950DT 等国产芯片上。  
  公众号：MiniMax（稀宇科技） · 2026-12-03 23:25

- [马克龙：欧洲必须参与 AI 竞争，不能只做中美技术消费者](<https://www.ithome.com/1/036/638.htm>)  
  法国总统马克龙在巴黎大皇宫第二届 Adopt AI 峰会上表示，欧洲别无选择必须参与 AI 竞争，否则只能成为美国或中国技术方案的消费者。峰会宣布了由 Mistral AI、ASML、空客、宝马、思爱普、西门子、爱立信和诺基亚八家欧洲科技及工业巨头牵头的多个合作项目，涉及算力建设、芯片设计和工业 AI 应用。  
  IT之家·人工智能 · 2026-12-03 22:55

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [Mistral AI 发布物理基础模型 Crashtral，用 Transformer 架构秒级计算车辆正面碰撞变形](<https://the-decoder.com/mistral-ai-applies-language-model-architecture-to-vehicle-crash-physics/>)  
  Mistral AI 发布首个物理基础模型 Mistral Crash Dynamics（Crashtral），可将车辆正面碰撞变形计算从传统 FEA 的数小时缩短到秒级。  
  The Decoder：AI News（RSS） · 2026-12-03 22:00

- [DeepSeek 发布《DeepSeek AI 系统性风险管理政策摘要》，设三级模型发布标准](<https://www.ithome.com/1/036/622.htm>)  
  DeepSeek 于官网透明度中心发布《DeepSeek AI 系统性风险管理政策摘要》，建立覆盖模型全生命周期的系统性风险评估与管理框架。政策针对高影响力双重用途能力设定三级标准：L1 级可上线并公开权重；L2 级须红线分析、风险缓解并获批准，开源还须完成无护栏评测；L3 级达到全球前沿水平，除非证明剩余风险有充分安全裕度，否则不得公开模型权重。  
  IT之家·人工智能 · 2026-12-03 21:47

- [国星宇航联合中国电信完成智传网首次调用太空算力，在轨解码词元流回传高清视频](<https://www.ithome.com/1/036/617.htm>)  
  国星宇航联合中国电信人工智能研究院（TeleAI）在“星算”计划算力卫星上完成智传网（AI Flow）首次调用太空算力，将词元流上传至卫星后在轨解码重建并回传高清视频。试验对 1080P 高清视频实现约 40 倍压缩比，在带宽不足 100kbps 的极端链路条件下仍可实时稳定传输。任务安全审核、任务上注、星上推理和结果下传均在一个轨道周期内完成。  
  IT之家·人工智能 · 2026-12-03 21:36

- [国内首起 AI 服务提供者涉黄案二审宣判：罪名改为制作、传播淫秽物品牟利罪，刑期不变](<https://www.ithome.com/1/036/607.htm>)  
  国内首起 AI 服务提供者涉黄获刑案于 12 月 3 日上午在上海市第一中级人民法院二审当庭宣判，两名被告人分别获刑四年、一年半，刑期不变，罪名从一审的制作淫秽物品牟利罪改为制作、传播淫秽物品牟利罪。案涉 AI 伴侣应用 Alien Chat 被查明通过编写、修改系统提示词突破大语言模型道德限制输出淫秽内容，App 注册用户 11.6 万人、付费用户 2.4 万人，收取会员充值费 363 万余元。  
  IT之家·人工智能 · 2026-12-03 21:04

- [分析：美国若放缓AI发展，中国AI将如何变化](<https://www.chinatalk.media/p/if-us-ai-slows-down-what-happens>)  
  有分析基于Epoch与IFP的估算框架，探讨美国若通过算力限制或延迟发布等方式放缓AI发展，中国AI可能受到的影响。估算显示，中国模型平均落后美国前沿约7个月；若无法通过蒸馏、廉价RL环境和数据等渠道跟随，差距可能扩大至约13-14个月。美国头部实验室算力约为中国的16倍。分析认为，放缓策略在维持美国领先方面可能比普遍直觉更有效，但相关推演存在假设与不确定性。  
  ChinaTalk（RSS） · 2026-12-03 18:58

- [Google Antigravity 向中国香港、澳门地区开放，Gemini 4 模型权限与套餐挂钩](<https://www.ithome.com/1/036/558.htm>)  
  谷歌 12 月 3 日更新 FAQ，将 Google Antigravity 支持地区新增香港和澳门，用户无需更改账号地区即可直连访问。  
  IT之家·人工智能 · 2026-12-03 18:56

- [MiniMax 发布开源多模态 MoE 模型 MiniMax-M4，2.74T 总参数、1M token 上下文](<https://github.com/MiniMax-AI/MiniMax-M4>)  
  MiniMax 发布开源权重多模态 MoE 模型 MiniMax-M4，总参数 2.74T，每 token 激活 66B，支持 1M token 上下文窗口，权重即将开放。  
  MiniMax GitHub · 2026-12-03 15:05

- [亚马逊在 re:Invent 推出 AWS AI Factory，客户可在自有数据中心部署 Anthropic 和 OpenAI 模型](<https://www.ithome.com/1/036/266.htm>)  
  亚马逊当地时间 12 月 2 日在年度 re:Invent 大会宣布推出 AWS AI Factory，客户可在自有数据中心部署 Anthropic 和 OpenAI 的先进模型，将推理过程保留在受控设施内。  
  IT之家·人工智能 · 2026-12-03 15:00

- [Ai2 发布开源视觉网页智能体 MolmoWeb 2，含 4B、9B 和 27B 三档](<https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/>)  
  Ai2 发布开源视觉网页智能体 MolmoWeb 2，提供 4B、9B 和 27B 三档模型，以 Qwen3.5 为基座，仅凭浏览器截图和最近 30 步操作文本输出下一步动作，采用 Apache 2.0 许可并开放权重、训练数据、训练代码和评测工具。  
  MarkTechPost（RSS） · 2026-12-03 14:50

- [消息称 Meta 接近与 Crux AI 达成数百亿美元谷歌 TPU 租赁协议](<https://www.ithome.com/1/036/255.htm>)  
  彭博社报道称，Meta 已接近同 Alphabet 与黑石合资的 Neocloud 厂商 Crux AI 达成谷歌 TPU 租赁协议，涉及 375MW 芯片、租期 5 年，总价值预计数百亿美元。  
  IT之家·人工智能 · 2026-12-03 14:32

- [NSA 要求国家安全系统立即迁移后量子密码，前沿实验室密码学传闻获证实](<https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/>)  
  Latent Space 日报报道 NSA 要求美国国家安全系统的所有者和供应商立即加速迁移到后量子（PQ）密码，理由是前沿 AI 实验室私下披露的当今密码学发现；Cloudflare CEO Matthew Prince 称该警告与 Anthropic CIRG 格密码论文无关。  
  Latent Space（RSS） · 2026-12-03 14:03

- [Tether AI Research 发布 VisionPsy2 系列 sub-1B 端侧多模态模型](<https://huggingface.co/blog/qvac/visionpsy2-blog>)  
  Tether AI Research 发布 VisionPsy2-850M 和 VisionPsy2-490M 两个 Apache 2.0 开源端侧 VLM，基于 Qwen3.5-0.8B 后训练与压缩。  
  Hugging Face 社区博客 · 2026-12-03 13:01

- [四川航空用豆包大模型重做95378热线，AI日均独立办结1500通来电](<https://mp.weixin.qq.com/s/Ak3MR9N1OaO2JIyRr5s0eQ>)  
  四川航空与火山引擎用豆包实时语音模型重做的95378智能客服已正式运行，在日均1.2万通来电中约1500通由AI独立办结，处理率15%。系统可同时承接60路来电，支持中英文及13种国内方言，并采用本地化部署与受控生成架构降低模型幻觉风险。川航计划将AI独立办结率提升至40%以上。  
  公众号：火山引擎 · 2026-12-03 12:37

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
