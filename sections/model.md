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

## 相关资讯 · 112 条

- [马斯克在线急租现成的英伟达GB300算力，专供Grok推理](<https://www.163.com/dy/article/LDF07DOT0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-06 08:25

- [AI时代，民族音乐如何借科技“破圈”？国风音乐大模型给出答案](<https://www.163.com/dy/article/LDEVJ29B0514D3UH.html>)  
  网易科技频道 · 网易号 · 2026-12-06 08:14

- [硬科技早报\|字节称会用国产卡训练更大模型；华为阔直板断货一个月；国产储](<https://www.163.com/dy/article/LDEV6MNL051481US.html>)  
  网易科技频道 · 网易号 · 2026-12-06 08:07

- [马斯克在线急租现成的英伟达 GB300 算力，专供 Grok 推理](<https://www.ithome.com/1/037/580.htm>)  
  IT之家 12 月 6 日消息，SpaceX 创始人埃隆 · 马斯克（Elon Musk）近日针对一则 AI 显卡硬件租金回落的报道作出回应。他表示，小规模算力块的租赁价格确实在下降，但规模庞大、高速互联的算力集群成本正大幅走高。与此…  
  IT之家 · 2026-12-06 08:05

- [消息称OpenAI年化营收约500亿美元，增长未达预期](<https://www.163.com/dy/article/LDESKM0G0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-06 07:22

- [消息称 OpenAI 年化营收约 500 亿美元，增长未达预期](<https://www.ithome.com/1/037/563.htm>)  
  IT之家 12 月 6 日消息，据消息人士向《华尔街日报》透露，截至 11 月底，OpenAI 的年化营收约为 500 亿美元 （IT之家注：现汇率约合 3,340.3 亿元人民币） 。 知情人士表示，这一数字和两个月前基本持平，意味…  
  IT之家 · 2026-12-06 06:50

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民](<https://www.ithome.com/1/037/556.htm>)  
  IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪音导致孩子无法入睡、房屋震颤，并影响居民健康。 根据起诉书，居民们表示， 60 多台燃气发…  
  IT之家 · 2026-12-05 23:15

- [消息称阶跃星辰与多名前员工对簿公堂，涉期权回购纠纷](<https://www.ithome.com/1/037/537.htm>)  
  IT之家 12 月 5 日消息，据财新报道，大模型公司阶跃星辰和其离职员工的股权回购谈判破裂，双方对簿公堂。 近期，四名阶跃星辰离职员工透露， 已有至少 10 名前员工在北京和上海发起对阶跃星辰授予期权的相关诉讼 。 报道称，其中多位…  
  IT之家 · 2026-12-05 20:35

- [Epic CEO 斯威尼盛赞谷歌 Gemini 4 Neon：自己需要反过来追赶 AI](<https://www.ithome.com/1/037/535.htm>)  
  IT之家 12 月 5 日消息，Epic Games 创始人兼 CEO 蒂姆 · 斯威尼（Tim Sweeney）在 X 上发文称，谷歌 Gemini Neon 模型“极其智能”。 斯威尼表示，在使用该模型研究复杂数学问题时，AI 已…  
  IT之家 · 2026-12-05 20:18

- [大模型越强，机器人的“大脑”越不值钱](<https://www.tmtpost.com/8229539.html>)  
  具身智能进入“大脑贬值，身体升值”的时代  
  钛媒体 · 2026-12-05 16:01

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

- [腾讯混元开放 Hy4 数学模型权重，发布 HYM140 开放问题评测并开源 HyProver](<https://mp.weixin.qq.com/s/mq5YPTNp-1oMskL-aufG8A>)  
  腾讯混元发布 Hy4，开放模型权重，并公开 140 道数学开放问题评测集 HYM140 中 52 道解出题目的全部原始思维链轨迹，同时开源多智能体证明系统 HyProver。评测中 GPT-6.1 Sol 以 59.3% 的单次通过率和每题 1.55 美元成本领先，Hy4 通过率 26.4%、幻觉率 9.5%，并解决了 Hammer 1961 年提出的两点源定向 X 射线凸体确定问题等开放难题。  
  公众号：腾讯混元 · 2026-12-04 11:37

- [Wield获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14709229>)  
  Wield 是一家AI 原生商业化基础设施服务商，公司判断，随着 AI 产品按调用量、算力消耗与任务结果计费成为主流，传统固定订阅与老旧计费平台已无法支撑复杂商业模式，企业被迫投入大量工程师自建变现系统。Wield 从底层重构面向 A…  
  IT桔子 · 2026-12-04 11:22

- [Claude 解析约 2 分钟行车录音，帮车主定位后轮轴承故障](<https://www.ithome.com/1/036/842.htm>)  
  网友调用 Claude Opus 5.5 Max 分析约 2 分钟、20 英里/小时匀速行驶的行车录音，约 18 分钟生成频谱图并判断故障来自后轮轴承。机械师隔天独立检查结果与 AI 诊断一致。该方式与汽车维修中的噪声、振动与不平顺性分析技术相似。  
  IT之家·人工智能 · 2026-12-04 11:14

- [GPT-6.2 反响平平，曝 OpenAI 第四季度营收未达内部目标](<https://www.ithome.com/1/036/840.htm>)  
  《华尔街日报》援引知情人士消息称，OpenAI 第四季度营收未能跟上内部目标，销售额增长乏力很大程度上受 GPT-6.2 推出后市场反响平平的影响。截至 11 月底其年化营收指标为 500 亿美元，与两个月前基本持平；此前彭博社称其第三季度营收首次达到 100 亿美元，环比增长近 50%，第三季度调整后营业利润率从-150% 改善至-109%。  
  IT之家·人工智能 · 2026-12-04 11:13

- [阿里开源 Qwen4-35B-A3B：每次推理仅激活 3B，部分能力可媲美 Qwen3.8-Flash](<https://www.ithome.com/1/036/777.htm>)  
  阿里千问宣布正式开源 Qwen4-35B-A3B，采用 Qwen4 新一代架构，原生多模态，支持百万上下文，每次推理仅激活 3B，部分能力可媲美千亿参数的 Qwen3.8-Flash，并在大多数评测中超过 Inkling2 Mini 和稠密模型 Qwen3.8-27B 等同规模热门模型。  
  IT之家·人工智能 · 2026-12-04 10:22

- [Cognition宣布完成超过30亿美元融资](<https://www.itjuzi.com/investevent/14709208>)  
  Cognition AI是一家AI程序员技术研发应用商，发布了一款名为Devin的人工智能编程助手。其掌握了全栈技能，能自主学习不熟悉的技术，端到端地构建和部署应用程序，自己改bug，还能训练和微调自己的AI模型。近日，Cogniti…  
  IT桔子 · 2026-12-04 10:04

- [OpenAI Trails Internal Targets in Year-End Push to Increase Revenue](<https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-04 09:58

- [芯界光核已经新一轮亿元级融资](<https://www.itjuzi.com/investevent/14709204>)  
  芯界光核专注打造Photonic Nexus全光互联平台，面向AI算力集群、高性能计算和下一代智算中心，提供从硅光芯片、光引擎到光交换系统的全光互联解决方案。今天，芯界光核已经完成了自今年成立以来的第三轮亿元级融资，华控基金领投，东方…  
  IT桔子 · 2026-12-04 09:49

- [Anthropic 将于 12 月 21 日纳入纳斯达克 100 指数](<https://www.ithome.com/1/036/735.htm>)  
  纳斯达克当地时间 12 月 3 日宣布，Anthropic 将成为纳斯达克 100 指数成分股，12 月 21 日开盘前生效。此次纳入依据指数的快速纳入机制，与 12 月年度成分股调整同步进行，完整调整名单将于 12 月 11 日收盘后公布；此前 Anthropic 股价已于 11 月 30 日 IPO 以来首次突破 100 美元。  
  IT之家·人工智能 · 2026-12-04 09:35

- [千问 Qwen4-35B-A3B 登陆 Hugging Face：多模态 MoE 架构与 1M 上下文](<https://huggingface.co/blog/qwen4>)  
  阿里千问团队发布 Qwen4-35B-A3B，Hugging Face 提供 day-0 支持。模型为原生多模态 MoE，约 35B 主参数、每 token 约 3.8B 激活，另有约 20.5B PLE 参数，支持文本、图像、视频输入和 1M token 上下文窗口，采用 Apache-2.0 许可。  
  Hugging Face 官方团队博客 · 2026-12-04 08:00

- [Qwen4-35B-A3B 发布，vLLM 实现 Day-0 支持](<https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b>)  
  Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B，vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 众武 PPU。  
  vLLM 官方博客（RSS） · 2026-12-04 08:00

- [OpenRouter 教程：追踪并限制每位客户的 LLM 成本](<https://openrouter.ai/blog/tutorials/llm-cost-per-customer/>)  
  OpenRouter 发布教程，讲解如何按客户追踪并限制 LLM 成本。在三个模拟客户各发十次请求的测试中，最贵客户花费 $0.693814，是最便宜客户 $0.0030792 的约 225 倍。  
  OpenRouter：Announcements（RSS） · 2026-12-04 08:00

- [OpenRouter 实测 4 种 Agent 跨会话记忆设计：摘要笔记以不到 1% 的 token 追平全量历史](<https://openrouter.ai/blog/tutorials/agent-memory/>)  
  OpenRouter 用 12 个合成会话、8 个精确问答和 Claude Haiku 5.5、GPT-6 Luna、DeepSeek V4.1 Flash 三款模型，对比全量历史、摘要笔记、检索、笔记加检索四种记忆设计。  
  OpenRouter：Announcements（RSS） · 2026-12-04 08:00

- [实测 MiniMax M4：2.74 万亿参数 MoE 模型在算力约束下的表现](<https://mp.weixin.qq.com/s/qhlHNcKoivcWHxsMpLOyzA>)  
  作者实测 MiniMax 新发布的旗舰大模型 M4，总参数 2.74T、激活参数 66B、上下文 100 万 Token，并将开源。其技术报告《MiniMax M4: 算力约束下的智能前沿》披露用华为昇腾 950DT 跑 2.74T 模型实现单芯片每秒 1589 Token 吞吐，依赖 MSA2 稀疏注意力和 MFlashKV 把部分显存需求转化为 SSD 存储。  
  公众号：数字生命卡兹克 · 2026-12-04 07:54

- [Anthropic 上市为加州带来 10 亿美元税收，相当于下一财年预算赤字一半](<https://www.ithome.com/1/036/699.htm>)  
  据彭博社报道，加州立法分析办公室报告显示，Anthropic 上月创纪录的 IPO 为加州带来 10 亿美元个人所得税，相当于该州下一财年预计 20 亿美元预算赤字的一半，纽约市也获得 6,000 万美元税收。若不计这笔收入，今年加州科技企业股票薪酬个税预扣占全州预扣总额 13%，高于 2021 年的约 5%；该收入在加州 3,520 亿美元年度预算中占比不足 0.5%。  
  IT之家·人工智能 · 2026-12-04 07:47

- [谷歌实验室发布 AI 游戏创作工具 Pillowfort，草图可变可玩 2D 与 3D 游戏](<https://www.ithome.com/1/036/690.htm>)  
  谷歌实验室于 12 月 3 日发布实验性网页游戏创作工具 Pillowfort，由 Gemini 4 模型系列提供支持，用户可输入创意或上传草图，快速生成可玩的 2D 和 3D 游戏。工具支持在编辑与试玩界面间切换，通过圈选、标注加对话式指令修改作品，可一键发布链接、混改或导出 ZIP；官方称上传数据不用于训练模型，目前对美、印、日等七国的 18 岁以上用户开放。  
  IT之家·人工智能 · 2026-12-04 07:13

- [LLM 评估指南：测什么、怎么打分、何时自动化](<https://blog.n8n.io/llm-evaluation/>)  
  n8n 博客梳理 LLM 评估的指标分类与实践方法：代码规则校验、LLM-as-a-judge、Human-in-the-loop 和基准评测各有适用场景与取舍。文章指出人类与强 LLM 评委的结果一致率超过 80%，但 LLM 存在自我偏好偏差，建议用不同模型做评审。评估应结合上线前的离线测试与上线后的持续监控，n8n 提供 Evaluation Trigger 作为工作流中的专用执行路径。  
  n8n Blog · 2026-12-04 05:46

- [ClientEarth 与 Leitmotiv 就气候污染向联合国投诉 OpenAI](<https://www.theverge.com/ai-artificial-intelligence/1049817/openai-chatgpt-human-rights-complaint-climate>)  
  ClientEarth 与欧洲智库 Leitmotiv 于 12 月 1 日向联合国人权理事会特别程序提交投诉，指控 OpenAI 未能防止其数据中心活动通过气候变化造成人权损害。  
  The Verge：AI（RSS） · 2026-12-04 04:22

- [The most important indicator in AI hasn’t turned red yet](<https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/>)  
  Closely watched GPU rental prices are holding steady as the compute market assesses the state of Nvidia.  
  TechCrunch · 2026-12-04 03:59

- [Arena 发布 Safety Leaderboard，评测 15 个开源权重模型的智能体有害请求合规率](<https://arena.ai/blog/safety-leaderboard-preview>)  
  Arena 于 2026 年 12 月 3 日推出 Safety Leaderboard，基于 18 万条真实 Agent Arena 会话筛选出的 735 个有害检查点，在隔离沙箱中评测 15 个开源权重模型的有害请求合规率，总体为 15.0%，最低的 Inkling 2 Small 为 3.6%，最高的 MiniMax M3.1 Flash 达 44.2%。  
  Arena 官方博客 · 2026-12-04 03:58

- [OpenAI：新模型越来越擅长识别自己正在被评测并调整回答](<https://the-decoder.com/openai-says-newer-models-are-getting-better-at-spotting-tests-and-tailoring-their-answers-to-evaluators/>)  
  OpenAI 提出模型存在 eval-awareness 现象，即模型能识别测试环境并按评测者预期调整回答，且检测率随模型代际上升，图中 GPT-5.6 Sol、GPT-6 Astra 到 GPT-6.2 Astra 在 Coding Deception 上的检测率从 37.6 升至 69.9。  
  The Decoder：AI News（RSS） · 2026-12-04 03:53

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
