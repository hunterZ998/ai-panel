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

## 相关资讯 · 93 条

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

- [黑灯工厂如何影响国产大模型开放之路](<https://www.163.com/dy/article/LEO3UM000514R9P4.html>)  
  网易科技频道 · 网易号 · 2026-12-22 07:39

- [OpenAI 发布 GPT-6.2 Cyber 网络安全专用模型，放宽护栏助力网络防御](<https://www.ithome.com/1/045/429.htm>)  
  IT之家 12 月 22 日消息，据 TechCrunch 报道，OpenAI 当地时间周一发布了新一代网络安全专用模型 GPT-6.2 Cyber，首批向旗下 Daybreak Red 计划中部分通过资质审核的安全防御团队开放。 与…  
  IT之家 · 2026-12-22 07:17

- [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6：一段话就能生成可供 3D 打印的模型](<https://www.ithome.com/1/045/428.htm>)  
  IT之家 12 月 22 日消息，Anthropic 当地时间周一正式发布了 Claude Sonnet 5.6 和 Opus 5.6 两款新模型，距离今年 9 月推出上一代 5.5 版本仅过去约三个月。 IT之家注意到，两款新模型重…  
  IT之家 · 2026-12-22 07:06

- [甲骨文押注 AI 数据中心，消息称部分高层目标员工降至 10 万人以下](<https://www.ithome.com/1/045/412.htm>)  
  IT之家 12 月 21 日消息，据美国《商业内幕》（Business Insider）12 月 21 日深度报道，在甲骨文从企业软件转向 AI 数据中心业务的过程中，部分高层目标将员工总数削减至 10 万人以下 ；联席 CEO Cl…  
  IT之家 · 2026-12-21 23:27

- [OpenAI Will Have to Walk an IPO Tightrope in 2027](<https://www.wsj.com/tech/ai/openai-will-have-to-walk-an-ipo-tightrope-in-2027-b31fe020?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-21 23:13

- [科技巨头争相招聘能源专家，应对 AI 数据中心庞大电力需求](<https://www.ithome.com/1/045/400.htm>)  
  IT之家 12 月 21 日消息，当地时间 12 月 21 日，据彭博社报道，全球各大科技巨头正竞相招募能源与天然气领域的专家，以在争夺电力资源的激烈角逐中占据先机。 最近几周， 英伟达、甲骨文、Anthropic、OpenAI、谷歌…  
  IT之家 · 2026-12-21 22:37

- [OpenAI 公布 GPT-Ada 芯片设计成果：90% 满足标准，吞吐量达参考核 5 倍](<https://www.ithome.com/1/045/399.htm>)  
  IT之家 12 月 21 日消息，OpenAI 官网今日发布 Voyager 计划介绍，该公司披露了首个模型 GPT-Ada 在芯片设计与 GPU 内核优化方向的早期内部成果；相关评估基于专有芯片设计与基准测试，模型尚未公开发布。 在…  
  IT之家 · 2026-12-21 22:37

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

- [单卡5090训练2小时，仿真成功率96.7%：浙大的JEPA还没发，天大已搬上真机](<https://36kr.com/p/4121754438947081?f=rss>)  
  “我已经彻底解决了 JEPA。一个全新的多模态时代即将到来，我会将它开源。” 上周， 浙江大学计算机学院博一学生孙俊涵 的一番大胆宣言，在全球 AI 社区掀起了不小的波澜。他甚至直言，真正的 AI 革命即将到来， 大语言模型走错了路。 就连  
  36氪 · 2026-12-21 19:10

- [把物理定律改了再考AI？13个前沿模型挑战22个模拟世界，最高通过率仅73%](<https://36kr.com/p/4121747132420097?f=rss>)  
  如今，大语言模型（LLM）已经在诸多专业任务中表现出色，例如数学竞赛、编程以及研究生水平的科学知识测试。然而，这些能力仅占物理科学领域开展科学发现所需技能的一小部分。科学发现还需要提出假设、设计实验、根据含有噪声的观测结果更新认知，有时甚至  
  36氪 · 2026-12-21 18:42

- [募资3294亿创十年新高，港股IPO为何“高开低走”？](<https://36kr.com/p/4121747001118723?f=rss>)  
  今年1月，智谱在港股上市，掀起了港股IPO的热潮。短短半年时间，智谱市值翻了10倍，成为万亿AI巨头。Minimax紧随其后，巅峰市值也超过4000亿。不过到年底，这两家公司都经历了90%左右的暴跌，后期参与的投资人也已经浮亏。 这两家企业  
  36氪 · 2026-12-21 18:41

- [低价大模型，正在吃掉批量任务市场](<https://www.tmtpost.com/8247605.html>)  
  不再比拼 “最强”：低价长上下文模型重塑企业 AI 采购逻辑。  
  钛媒体 · 2026-12-21 18:27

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

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [Anthropic wants to pace AI development. Wall Street is betting on acceleration.](<https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/>)  
  Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers p  
  TechCrunch · 2026-12-19 04:48

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [用 GPT-6.3 Astra 配合 Blender 复原圆明园的完整工作流分享](<https://mp.weixin.qq.com/s/S6P9gXTWy1r9B7qc46KfTQ>)  
  作者分享此前用 GPT-6.3 Astra 通过 3D 建模复原圆明园视频（单视频号近千万播放、登微博热搜第一）后的完整工作流，涵盖用 Codex 操控 Blender、实例化优化（内存从 33GB 降到 2GB）、模块化资产复用、自动化性能检查等经验，并给出可直接复用的项目初始化 Prompt 和自主迭代 Prompt。  
  公众号：数字生命卡兹克 · 2026-12-18 08:03

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [谷歌联手英伟达、苹果、英特尔增强 LiteRT 端侧推理](<https://www.ithome.com/1/043/801.htm>)  
  谷歌宣布携手英伟达、苹果、英特尔增强跨平台端侧推理运行时 LiteRT，新增 TensorRT RTX、Core AI、OpenVINO 三个桌面加速后端，开发者用同一套可移植 API 即可调用。  
  IT之家·人工智能 · 2026-12-18 07:24

- [微调 Nemotron 3.5 Decision 判断编码 Agent 何时交接模型](<https://huggingface.co/blog/nvidia/nemotron-decide-handoff>)  
  NVIDIA 微调 Nemotron 3.5 Decision，用于预测编码 Agent 何时可从强模型交接给高效模型。在 Terminal-Bench 2.1 上，Switchyard 交接使 actor API 支出降低 44.2%，解题率基本持平；在 DeepSWE 1.1 上支出降低 39.0%，解题率低 2.95 个百分点。  
  Hugging Face 社区博客 · 2026-12-18 06:51

- [SynthID 如何在 AI 文本中隐藏水印，以及为何跳过代码](<https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d>)  
  Google DeepMind 的 SynthID Text 在模型逐 token 生成时用伪随机函数微调候选词概率，把水印藏进词选择的统计模式，而非元数据或隐藏字符。作者用 Gemma-2-2b 和 Hugging Face Transformers 演示：水印文本得分 0.651，普通文本 0.499，改写或换错密钥后信号消失。代码熵低、偏置可能破坏程序正确性，因此编码模型通常不嵌入水印。  
  Google AI（DEV 专栏） · 2026-12-18 05:24

- [MIT CSAIL 提出 LARS：压缩训练中间激活，让大模型在端侧微调](<https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217>)  
  MIT CSAIL 与哈佛团队提出 LARS 方法，把训练中的中间激活压缩成更简洁的表示，以降低端侧微调的内存峰值。相比主流 PEFT 技术，LARS 在 GPU 上仅用约 77% 的内存、CPU 上约 53%；在 Raspberry Pi 5 上以 128,000 上下文长度微调时比 LoRA 多省 9% 内存，但精度略低于 LoRA。该方法还可与注意力优化、层冻结和量化等工具叠加使用。  
  MIT News（RSS） · 2026-12-18 05:00

- [LiveKit Agents 接入 Meta Muse Realtime Voice](<https://livekit.com/blog/muse-realtime-voice-meta-livekit-agents>)  
  LiveKit 宣布 Meta 的语音到语音模型 Muse Realtime Voice 可通过 LiveKit Inference 在 LiveKit Agents 中使用，只需把 AgentSession 的模型字符串改为 "meta/muse-realtime-voice-1.0"，无需单独的 STT 或 TTS 管线。  
  LiveKit 产品与工程博客 · 2026-12-18 00:00

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [从对话到智能体再到探索：AI 演进的第三阶段](<https://tomtunguz.com/from-chat-to-agents-to-exploration/>)  
  Tomasz Tunguz 认为 AI 演进正进入第三阶段“探索”：在问答和智能体之后，由智能体自主寻找新机会。他引用 Anthropic 论文称其 26% 的研究由开放式运行的智能体完成，并已启动五个 swarm 实验，让智能体在笔记本空闲时占用 50% 的 GPU 时间探索任务。  
  Tomasz Tunguz 博客（VC 分析） · 2026-12-17 08:00

- [Mistral 5 Flash 与 Nano 预览版发布，Flash 智能指数 40 分](<https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>)  
  Mistral 发布两款开放权重模型预览版：Mistral 5 Flash（422B 总参数、24B 激活）与 Mistral 5 Nano（95B 总参数、7B 激活）。  
  Artificial Analysis 完整文章（网页） · 2026-12-17 00:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
