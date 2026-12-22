# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页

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

## 相关资讯 · 84 条

- [MiniMax\(00100\)与四家国产EDA企业签约，大模型评测走向芯片研发一线](<https://www.163.com/dy/article/LEOSNQ1D05198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-22 14:52

- [12GB 显存 RTX 3060 显卡跑起 5520 亿参数 DeepSeek，借助 SSD 每秒生成 6 个 Token](<https://www.ithome.com/1/045/534.htm>)  
  IT之家 12 月 22 日消息，据外媒 Tom's Hardware 昨日报道，开源推理引擎 Magnitude 团队用一张 12GB 显存的英伟达 GeForce RTX 3060 显卡，搭配 32GB 内存和一块 PCIe 4.…  
  IT之家 · 2026-12-22 11:15

- [电信智科获得数十亿元B轮投资](<https://www.itjuzi.com/investevent/14710411>)  
  电信智科是中国电信集团开展人工智能业务的科技型、能力型、平台型专业公司。公司自主打造“全模态、全尺寸、全国产”的星辰通用大模型底座，实现了语义、语音、视觉、多模态能力全覆盖，是国内首家央企自研开源大模型。公司日前完成二轮增资引战。本轮…  
  IT桔子 · 2026-12-22 11:03

- [OpenAI、Anthropic，同日发布新模型](<https://www.pedaily.cn/first/201768.shtml>)  
  两家头部前沿AI实验室——Anthropi和OpenAI相继发布了新的人工智能模型。而与此同时，关于如何安全地构建和部署这项技术的争论仍在科技界持续发酵。 当天，OpenAI推出了GPT-6.2 Cyber模型。该公司在一篇博客文章中…  
  投资界 · 2026-12-22 08:42

- [8点1氪丨屈臣氏被指让员工自掏腰包冲业绩；DeepSeek将首次向普通用户收费；英伟达回应Anthropic限制AI研究](<https://36kr.com/p/4122647347581192?f=rss>)  
  今日热点导览 Anthropic发布Claude Opus 5.6和Sonnet 5.6 台积电计划发行69亿元新台币公司债，5年期利率走高 SpaceX股票已交到920万美国儿童手中 钉钉创始人5100万成立两家新公司 12月LPR报价出  
  36氪 · 2026-12-22 08:14

- [AI的需求到底在哪里？](<https://36kr.com/p/4121991661555713?f=rss>)  
  今年10月，Anthropic在招股书里描绘了一个经济价值超40万亿美元的商业机会。《华尔街日报》特地指出，这个数字甚至超过了SpaceX此前提出的28.5万亿美元市场规模\[1\]。 马斯克都准备去火星了，达里奥留在地球上做生意，想象空间居然  
  36氪 · 2026-12-22 08:05

- [Edge AI Daily 早报（12月22日）](<https://www.tmtpost.com/8248688.html>)  
  OpenAI以Voyager向筛选后的企业受控开放未发布GPT-Ada，GPT-6.3 Astra与GPT-Live-1.2把竞争推向推理交付与实时交互；Anthropic年化营收突破470亿美元，限制下一代Opus参与预训练研究，并…  
  钛媒体 · 2026-12-22 08:02

- [苹果CEO坐不住了？开出百万年薪抢人](<https://36kr.com/p/4122053681123584?f=rss>)  
  智东西12月21日消息，12月19日，苹果在官网挂出新岗位，开出 最高22.53万美元 （约合人民币157万元）的基本年薪，为 Siri智能体招募机器学习工程师， 负责训练大模型自主推理、执行任务，并优化模型使其能在手机等设备上高效运行。  
  36氪 · 2026-12-22 07:55

- [OpenAI 发布新模型 GPT-Ada：专攻具身智能、芯片设计，但充值了都用不上](<https://36kr.com/p/4122206271115272?f=rss>)  
  距离 GPT-6.3 Astra 发布才过去 10 天，OpenAI 又掏出了一个比它更强的模型。 这一次，你不用着急打开 ChatGPT，看看模型列表里有没有更新，也不用纠结要不要咬咬牙，把 Plus 升级到 Pro。 因为即便你订阅了最  
  36氪 · 2026-12-22 07:54

- [OpenAI Will Have to Walk an IPO Tightrope in 2027](<https://www.wsj.com/tech/ai/openai-will-have-to-walk-an-ipo-tightrope-in-2027-b31fe020?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-21 23:13

- [雷军赶上AI大模型的末班车](<https://36kr.com/p/4121925298114823?f=rss>)  
  一个月前，外界还在猜测，雷军和罗福莉因为小米大模型MiMo要不要独立融资在闹分歧。那时候，市场上甚至传出了罗福莉要离开小米自立门户的消息。 如今，事情有了新进展。 12月21日，据白鲸实验室消息，雷军已亲自出面，主动接触多家基金机构，推动M  
  36氪 · 2026-12-21 21:26

- [马斯克活该被骂，训练AI产生的污染，连卫星都看到了](<https://36kr.com/p/4121925197352960?f=rss>)  
  马斯克旗下AI数据中心配套发电厂产生的空气污染， 已经可以从太空检测到了 。 2026年12月8日，麻省理工学院与Carbon Mapper的研究人员在《美国国家科学院院刊》（PNAS）上发表了一项研究。他们利用卫星观测数据估算发现， 这座  
  36氪 · 2026-12-21 21:24

- [一个半月暴涨115%，卖广告的AppLovin，成了美股最猛AI黑马](<https://36kr.com/p/4121924979724548?f=rss>)  
  在商业世界的演进史里，每一轮技术平权所引发的财富再分配，往往都遵循着某种反直觉的剧本。 过去两年，硅谷和华尔街的共识一直围绕着算力底座和模型能力打转，大家津津乐道于AI如何将软件开发和游戏制作的门槛踩在脚下，让「一人公司」和海量应用成为可能  
  36氪 · 2026-12-21 21:22

- [别嘴犟了，具身智能的「Astra分层套壳」时代要来了](<https://36kr.com/p/4121847663384193?f=rss>)  
  同一个仿真机械臂，两个机器人“大脑”进行PK。 这场PK之外，通用模型刚在另一场真机评测里刷出高分。 第三方模型评测机构Artificial Analysis在AA-Robotics v0.1中，让OpenAI刚发布的GPT-6.3 Ast  
  36氪 · 2026-12-21 20:36

- [AI浏览器退潮之际，美团推出Tabbit 2.0另有打算](<https://36kr.com/p/4121878449557511?f=rss>)  
  没能搭上通往AI时代的大船或许是当下国内互联网厂商最焦虑的事情，即便是核心业务与现实世界联系最为紧密的美团可能也不例外。如今，他们一边在探索用国产算力集群完成万亿参数模型的全流程训练与推理，另一边也在积极尝试推出具体的AI产品。 时隔半年，  
  36氪 · 2026-12-21 20:31

- [MiMo最新传闻：罗福莉融资低于预期，雷军亲自出手加持](<https://36kr.com/p/4121740179036035?f=rss>)  
  小米大模型MiMo貌似有了“钱景”。 12月21日，据报道小米大模型MiMo独立融资传闻出现新进展。一位长期关注科技行业的投资人士称，今年8月MiMo负责人罗福莉曾接触数家基金，但个人出面获得的融资规模和估值并不理想，随后雷军主动接触多家机  
  36氪 · 2026-12-21 20:09

- [博通，XPU的胜利](<https://36kr.com/p/4121803363127554?f=rss>)  
  “在我们的五家前沿模型客户中，XPU正在迅速从商用GPU手中夺取份额。”博通CEO陈福阳在2026财年第四季度业绩电话会上作出这一判断。 刚刚过去的一个季度，博通AI半导体收入达到223亿美元，同比增长245%。其中，定制AI加速器XPU收  
  36氪 · 2026-12-21 19:32

- [TradeWhy获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14710328>)  
  TradeWhy是一家订单流分析软件开发商，主要以CME MBO原生数据为基础，结合期货映射现货黄金的平滑算法，为黄金交易提供深度的盘面观察视角，通过AI辅助解读，把盘口线索与市场背景整理为易读的说明，并提供算力建设服务，用于支撑CM…  
  IT桔子 · 2026-12-21 13:52

- [卓新溢泽完成数千万元 Pre-A 轮融资](<https://www.itjuzi.com/investevent/14710318>)  
  卓新溢泽是一家专注于高性能计算及 AI 算力电源解决方案的科技公司，目前已形成覆盖高压直流供电、中间母线转换及芯片端低压供电模组的全链路产品布局，并持续推进 800V 高压直流电源及下一代高功率密度 VRM 等产品的研发。公司日前宣布…  
  IT桔子 · 2026-12-21 11:57

- [Physical Intelligence获得逾15亿美元战略投资](<https://www.itjuzi.com/investevent/14710320>)  
  Physical Intelligence是一家机器添加高级智能软件研发商，计划创建可以为各类机器人和机器添加高级智能的软件，希望将用于构建语言模型的技术与自己的控制和指导机器的技术相结合，最终目标是创建一个作为一种通用机器人系统的人…  
  IT桔子 · 2026-12-21 11:54

- [中科第五纪连续完成A3及Pre-B轮融资](<https://www.itjuzi.com/investevent/14710304>)  
  中科第五纪集产业化落地能力和模型研发能力于一体。通过超少样本端到端具身大模型（FAM系列）、新一代具身世界模型BridgeV2W模型、人在环路强化学习等核心技术，交付具有通用泛化能力的具身大脑和具身具身机器人。中科第五纪近日连续完成A…  
  IT桔子 · 2026-12-21 10:39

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

- [如何把 Molmo 3 的分割与无文本指向能力移植进 vLLM](<https://huggingface.co/blog/allenai/molmo3-vllm>)  
  作者复盘了将 Molmo 3 的注意力指向头与分割头接入 vLLM 推理管线的过程：通过伪造 token 传递 location ID、在 embed\_multimodal 与 forward 之间搭侧信道等 hack 绕过框架限制。文中还提到该实现不支持前缀缓存、流水线并行、投机解码与 beam search，并反思了基础设施对模型设计的锁定效应。  
  Hugging Face 社区博客 · 2026-12-18 03:24

- [GPT-6.3 Astra 被用来做监控？病毒式传播视频引发隐私担忧](<https://www.theverge.com/ai-artificial-intelligence/1058449/openai-gpt-astra-surveillance-machine>)  
  GPT-6.3 Astra 发布数日后，社交媒体上出现大量用其读唇、猜密码、还原碎纸文件的病毒式视频，但多数来源不明、真实性存疑。The Verge 复现测试结果参差不齐：模型能凭笔迹动作逐字还原手写短句，但读唇和猜密码表现不佳。文章指出，即便部分视频存疑，这类能力普及后带来的隐私与安全风险仍值得关注。  
  The Verge：AI（RSS） · 2026-12-18 02:53

- [Mistral 发布 Mistral Nano 与 Mistral Flash 5 两款开放权重模型](<https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/>)  
  Mistral 发布 Mistral Nano 和 Mistral Flash 5 两款开放权重模型，均与 Nvidia 合作从零预训练。Mistral 科学副总裁 Pierre Stock 称 Flash 5 与 DeepSeek 最新模型 V4.1 Flash 持平，但尚不及 Kimi K3.1；Flash 5 为 422B 参数，Nano 仅需单张 Nvidia H100 即可运行。  
  TechCrunch：AI（RSS） · 2026-12-18 02:29

- [Meta 向 API 开放 Muse Realtime Voice 语音模型](<https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/>)  
  Meta 将此前驱动 Muse 助手的 Muse Realtime Voice 语音到语音模型加入 API，供开发者构建语音智能体。该模型主打快速回复与低层级推理，提供 200 多种预设音色，并可调整个性与风格，Meta 希望以低成本和基准成绩与 Gemini 4 Live、GPT-Live-1 竞争。  
  TechCrunch：AI（RSS） · 2026-12-18 02:00

- [不变量工程：划清 AI 与确定性代码的边界](<https://www.oreilly.com/radar/invariant-engineering-fixing-the-boundary-between-ai-and-deterministic-code/>)  
  O'Reilly Radar 作者提出“不变量工程”，主张让语言模型只负责把自由输入整理成结构化数据，由确定性代码依据保单条款和授权额度校验并决定是否赔付。文章以保险理赔为例，说明模型擅长处理长尾、多格式文档，但不应拥有付款权限，并给出开源参考实现 decision-intelligence-runtime。  
  O'Reilly Radar（热点 RSS） · 2026-12-18 01:12

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [Mistral 发布 Mistral 5 Nano 与 Flash 预览版，与 NVIDIA 合作开源](<https://mistral.ai/news/mistral-5/>)  
  Mistral 宣布 Mistral 5 家族（NemoChonks）预览版：Nano 为 95B 参数（7B 激活），可在单张 NVIDIA Hopper GPU 上运行；Flash 为 422B（24B 激活），AA Intelligence Index 得分 40.4，对标 DeepSeek、GLM 和 Qwen 的最新模型。  
  Mistral AI：News（网页） · 2026-12-17 20:00

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [Dynamic Weird Machine Programming](<https://openai.com/index/dynamic-weird-machine-programming>)  
  OpenAI used GPT-6 Cyber and dynamic weird machine programming to assess an NGINX HTTP/2 vulnerability. Some flaws may…  
  OpenAI · 2026-12-16 02:00

- [How Gemini 4 is helping scientists accelerate their research](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/>)  
  See how Gemini 4 and Google Antigravity are accelerating discovery across quantum physics, protein biology, and scien…  
  Google AI · 2026-12-16 01:30

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [Charts of the Week: Situation Monitoring Is So Back](<https://www.a16z.news/p/charts-of-the-week-situation-monitoring>)  
  Midterms \(And Data Centers\) On My Mind; Agents Go Shopping; Don’t Sleep On Agentic Gaming \(and Ads\); Did A New Game D…  
  a16z · 2026-12-04 23:02

- [The Everything Store Now Sells Annapurna Silicon](<https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna>)  
  It employs no architecture innovations since DeepSeek R1 \(January 2025\), such as massive activations research \(attent…  
  SemiAnalysis · 2026-12-04 12:01

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
