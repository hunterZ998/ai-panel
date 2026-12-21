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

## 相关资讯 · 89 条

- [“糟糕”、“反人类”，又有一批人与Anthropic决裂](<https://36kr.com/p/4121597104034056?f=rss>)  
  过去两天，“Declaude”（退订Claude）话题在开发者社区火了，起因是12月18日Anthropic官宣的一项新政策——对基于模型的预训练前沿研究行为进行“降智”。 Anthropic联合创始人、负责规模化安全事务的山姆·麦坎德利什  
  36氪 · 2026-12-21 15:20

- [停工前夕出事：消息称 Nscale 为 Anthropic 建设的数据中心发生局部结构倒塌事故](<https://www.ithome.com/1/045/010.htm>)  
  IT之家 12 月 21 日消息，据英国《金融时报》当地时间周一援引知情人士的消息报道，英伟达投资的 AI 基础设施公司 Nscale 正在美国西弗吉尼亚州为 Anthropic 建设一座数据中心，该项目于 12 月初发生了局部结构倒…  
  IT之家 · 2026-12-21 14:19

- [从李飞飞Atlas看AI视频底层路线：2D视频训出3D空间，趣象时空补齐“空间+3DGS数字人”闭环](<https://36kr.com/p/4107411802294020?f=rss>)  
  12月8日，AI视觉领域同日释放两枚重磅信号。 李飞飞创立的World Labs公开140亿参数世界模型 Atlas 技术报告并宣布2027年初开源：先以海量2D图文与视频做生成式预训练，再以少量深度数据微调，即可直出高精度深度图与3D高斯  
  36氪 · 2026-12-21 14:06

- [TradeWhy获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14710328>)  
  TradeWhy是一家订单流分析软件开发商，主要以CME MBO原生数据为基础，结合期货映射现货黄金的平滑算法，为黄金交易提供深度的盘面观察视角，通过AI辅助解读，把盘口线索与市场背景整理为易读的说明，并提供算力建设服务，用于支撑CM…  
  IT桔子 · 2026-12-21 13:52

- [卓新溢泽完成数千万元 Pre-A 轮融资](<https://www.itjuzi.com/investevent/14710318>)  
  卓新溢泽是一家专注于高性能计算及 AI 算力电源解决方案的科技公司，目前已形成覆盖高压直流供电、中间母线转换及芯片端低压供电模组的全链路产品布局，并持续推进 800V 高压直流电源及下一代高功率密度 VRM 等产品的研发。公司日前宣布…  
  IT桔子 · 2026-12-21 11:57

- [Physical Intelligence获得逾15亿美元战略投资](<https://www.itjuzi.com/investevent/14710320>)  
  Physical Intelligence是一家机器添加高级智能软件研发商，计划创建可以为各类机器人和机器添加高级智能的软件，希望将用于构建语言模型的技术与自己的控制和指导机器的技术相结合，最终目标是创建一个作为一种通用机器人系统的人…  
  IT桔子 · 2026-12-21 11:54

- [低价大模型，正在吃掉批量任务市场](<https://36kr.com/p/4121344434919046?f=rss>)  
  DeepSeek刚刚发布DeepSeek V4.1 Flash 1214，就在前几天，OpenAI推出了相当轰动的GPT-6.3 Astra。 DeepSeek在官方更新说明里第一次写明，这个版本的训练既用到了英伟达芯片，也用到了华为昇腾9  
  36氪 · 2026-12-21 11:09

- [灵溪实验室开源多模态心理大模型](<https://www.163.com/tech/article/LELT4MS100098IEO.html>)  
  网易科技 · 2026-12-21 11:01

- [通用大模型吞噬一切，这次轮到世界模型了](<https://36kr.com/p/4121342515697288?f=rss>)  
  世界模型还没有等来它的时代，但通用大模型已经开始向物理世界伸手了。 过去一个多月，OpenAI披露了两项与物理工程有关的合作：在与马自达的合作中，GPT调用工程软件，参与汽车零件的设计和碰撞仿真；在与AMD的合作中，模型提出的部分芯片设计修  
  36氪 · 2026-12-21 10:54

- [中科第五纪连续完成A3及Pre-B轮融资](<https://www.itjuzi.com/investevent/14710304>)  
  中科第五纪集产业化落地能力和模型研发能力于一体。通过超少样本端到端具身大模型（FAM系列）、新一代具身世界模型BridgeV2W模型、人在环路强化学习等核心技术，交付具有通用泛化能力的具身大脑和具身具身机器人。中科第五纪近日连续完成A…  
  IT桔子 · 2026-12-21 10:39

- [00后股神，又杀回来了](<https://36kr.com/p/4121314263585033?f=rss>)  
  四个月前，市场以为00后AI股神Leopold Aschenbrenner完了。 2026年7月30日，他把约160亿美元的公开市场股票组合卖了，解除全部主经纪商融资杠杆，基金当月约亏损1400亿元，这位25岁的OpenAI前研究员成了杠杆  
  36氪 · 2026-12-21 10:31

- [2027年AI开启十倍速，99%的人还活在两年前，聊聊马斯克李飞飞都在转的长文](<https://36kr.com/p/4121333786546181?f=rss>)  
  最近 AI 圈最最大的共识，成了「睡大觉」。 先是冯骥测完 GPT-6.3 Astra，觉得再卷什么使用技巧都是幻觉，不如把身体留给更好的模型。前几天 Anthropic 联合创始人 Jack Clark 受访也说，2027 年的体感会是今  
  36氪 · 2026-12-21 10:12

- [「逼走」Jeff Dean，布林豪赌RSI，谷歌内部算力争夺战曝光](<https://36kr.com/p/4117828924575749?f=rss>)  
  最近刷到一张很有意思的「大模型圈运行规律」的图。 OpenAI 和 Anthropic 打得有来有回，DeepSeek 在封神与跌落神坛之间反复横跳，Grok 在线吃瓜，千问则默默壮大自己的开源宇宙。 而谷歌始终有着自己的节奏：发布新模型、  
  36氪 · 2026-12-21 09:21

- [OpenAI，盯上这颗芯片](<https://36kr.com/p/4119912072810759?f=rss>)  
  AI芯片市场，正在迎来一个值得关注的新玩家。 12月18日，OpenAI发布了一篇技术文章，披露其与美国AI芯片初创公司Etched展开合作。双方此次合作的重点，是利用OpenAI的AI模型，为Etched开发的专用AI推理芯片编写和优化底  
  36氪 · 2026-12-21 08:47

- [8点1氪丨中通回应“海外直邮”实为青岛发货：配合调查；Anthropic限制下一代Opus模型参与LLM预训练研究；纳斯达克100指数年度调整周一生效](<https://36kr.com/p/4121223673303044?f=rss>)  
  今日热点导览 OpenAI论文声称证明BSD猜想核心命题，覆盖所有秩情形 江淮汽车：经初步评估，召回车辆对公司当期经营业绩不产生重大影响 纳斯达克100指数年度调整周一生效：Anthropic、通用汽车等5家公司获纳入 iPhone 6s  
  36氪 · 2026-12-21 08:06

- [Anthropic遭连夜拉黑，英伟达马斯克带头抵制，MIT禁止Claude屠榜GitHub](<https://36kr.com/p/4121205029212169?f=rss>)  
  Anthropic这次，彻底犯了众怒！ 12月18日，Anthropic发了一道双标禁令—— 从下一代Claude Opus起，全面拦截外部用户的大模型预训练研究。 唯独他们自家的内部研究模型，不受任何限制。 短短24小时，整个科技圈就掀起  
  36氪 · 2026-12-21 08:02

- [博主教我学 AI，ChatGPT 却说这是在毁掉我？](<https://36kr.com/p/4120399098646787?f=rss>)  
  怎么在五年内毁掉一个年轻人，还让他始终觉得自己正在变得优秀？ 不久前，一位 X 老哥把这道题抛给了 OpenAI 最新的旗舰模型 GPT-6.3 Astra。 条件是，不能让他沉迷游戏、短视频或赌博，也不能让他懒惰、自暴自弃。每天都要忙碌、  
  36氪 · 2026-12-21 07:40

- [「大睡理论」火到硅谷，CC之父提出技术通缩: 别卷了, 都去睡觉吧](<https://36kr.com/p/4120443324682242?f=rss>)  
  最近，大睡理论真火了！ Claude Code之父Boris Cherny和「义父」Tibo，都不约而同被「大睡理论」这股风刮到了。 让人眩晕瘫坐的GPT-6.3 Astra，再次验证了大睡理论的可靠性。 本来，这是今年10月在小红书玩起的  
  36氪 · 2026-12-21 07:38

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

- [安娜档案馆落幕了，它曾是所有大模型的书库](<https://36kr.com/p/4120219809927173?f=rss>)  
  「我们应该让各地的图书馆都连上国会图书馆。这样一来，哪怕在最小的镇子上，人们也能随手查阅国会图书馆的全部馆藏。」 这是乔布斯在 1990 年的一部纪录片里对未来图书馆的设想。三十多年后，一位名叫 Jane（化名）的作家想看看这部纪录片。 但  
  36氪 · 2026-12-20 15:49

- [破解马赛克、听声辨密码：GPT-6.3 Astra 的“赛博读心术”怎么回事？](<https://36kr.com/p/4119252985581574?f=rss>)  
  最近这几天，狐妹发现，GPT-6.3 Astra 的各种神级视频简直满天飞。 X 上海外网友拿它给政客、商人当“测谎仪”。 通过分析语音语调、眼神模式、微表情等信息，给出一个“说谎概率评分”，准确率号称高达 100%。 甚至还有网友借助 G  
  36氪 · 2026-12-20 13:00

- [DeepSeek为什么缓存保留72小时？梁文锋：打工人也要过周末](<https://36kr.com/p/4120028047153027?f=rss>)  
  微信有个功能，可以一键清理缓存。假如DeepSeek也有一个同样的按钮，点一下，能腾出多大地方？ 12月18日，DeepSeek在GitHub上更新了自家的开源文件系统3FS，顺手公布了自家机房里的一组数据。 光是给大模型回答问题用的缓存，  
  36氪 · 2026-12-20 12:49

- [大疆影石涨价接力，AI账单传给了Vlog神器](<https://36kr.com/p/4120038339497993?f=rss>)  
  记录生活、旅行的云台相机，成了AI算力账单的一部分，短期看是元器件涨价，长远看是供应链博弈。 年轻人用来记录旅行和日常生活的Vlog神器云台相机，正被AI算力热潮推高的存储成本裹挟。 11月18日起，大疆正式上调云台相机产品零售价，部分套装  
  36氪 · 2026-12-20 12:48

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

- [AI 公司终于把心里话说出来了](<https://coryalthoff.com/essays/ai-companies-finally-said-the-quiet-part-out-loud>)  
  作者质疑 AI 公司高管反复宣称“AI 很快超越人类、取代所有工作”的叙事，认为这更像是为万亿估值和巨额数据中心支出辩护。文中提到 Google、Amazon、Microsoft、Meta 今年计划投入 7250 亿美元资本开支，DeepSeek 等中国开源模型又在压低价格，用户也缺乏锁定。作者主张停止渲染末日论，转而讨论如何让劳动力学会使用 AI。  
  Hacker News：AI 热帖 · 2026-12-17 00:00

- [Dynamic Weird Machine Programming](<https://openai.com/index/dynamic-weird-machine-programming>)  
  OpenAI used GPT-6 Cyber and dynamic weird machine programming to assess an NGINX HTTP/2 vulnerability. Some flaws may…  
  OpenAI · 2026-12-16 02:00

- [How Gemini 4 is helping scientists accelerate their research](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/>)  
  See how Gemini 4 and Google Antigravity are accelerating discovery across quantum physics, protein biology, and scien…  
  Google AI · 2026-12-16 01:30

- [DeepSeek-V4.1-Flash-1214](<https://www.producthunt.com/products/deepseek>)  
  Open-weight 1M-context model with parallel tool execution  
  Product Hunt · English · 2026-12-14 20:34

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
