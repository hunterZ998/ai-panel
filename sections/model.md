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

## 相关资讯 · 163 条

- [AI智能眼镜395美元起售\! 谷歌\(GOOGL.US\)联手三星挑战Meta，Gemini大模型生](<https://www.163.com/dy/article/LDS19RG305198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-11 09:54

- [刚刚，Claude Duet全量上线，Opus 5.5原生，自带云电脑还能指挥Claude Code](<https://36kr.com/p/4107150671464201?f=rss>)  
  唉，A社正式下场斩杀Personal Agent了。 刚刚，Anthropic宣布旗下主动式工作智能体 Claude Duet 全面结束研究预览（Research Preview），向Pro、Max、Ultra以及Team订阅用户开放， 彻  
  36氪 · 2026-12-11 09:53

- [开源社区骂开了，\*\*\*\*“开源模型下载要实名登记”](<https://36kr.com/p/4107087092123401?f=rss>)  
  🙂一睁眼就给老娘气笑了，以后下个开源大模型，还搞起实名制那一套了？！ 美国国会刚刚联合提出一项名为TRACE Act的法案， 要求Hugging Face、GitHub等平台对上传和下载特定开源AI模型的用户实行实名登记， 一众前沿开源大模  
  36氪 · 2026-12-11 09:42

- [Budding Protests Risk India’s Shot at Being AI Data Center Giant](<https://www.bloomberg.com/news/features/2026-12-11/budding-protests-risk-india-s-shot-at-being-ai-data-center-giant>)  
  Bloomberg · 2026-12-11 09:00

- [阿里字节DeepSeek抢饭碗，具身机器人玩家慌了吗？](<https://36kr.com/p/4106457622611456?f=rss>)  
  焦虑的情绪，正在具身智能圈子里蔓延。 一位初创公司的具身智能研发人员告诉Tech星球，他已经考虑过去投基础模型公司。一位关注具身行业的猎头也感受到同样的风向：最近收到越来越多具身从业者转向基础模型的简历。 时常组织行业交流的资深从业者杰西，  
  36氪 · 2026-12-11 08:55

- [Vercel, Plaid Take IPO Steps; Anthropic’s ‘Culture-Fit’ M&amp;A Process](<https://www.theinformation.com/articles/vercel-plaid-take-ipo-steps-anthropics-culture-fit-m-a-process>)  
  The Information · 2026-12-11 08:40

- [Edge AI Daily 早报（12月11日）](<https://www.tmtpost.com/8236601.html>)  
  英伟达黄仁勋赴国会就AI芯片出口管制与供应链追踪作证，合规从交付前延伸至出货后。博通Q4营收354亿美元，AI营收目标上调至1250亿美元。谷歌将Gemini 4接入Notebook与第三方智能体，企业控制层竞争升温；Anthropi…  
  钛媒体 · 2026-12-11 08:24

- [DeepSeek 被曝冲刺科创板：2500 亿美元，中国 AI 定价](<https://36kr.com/p/4106428245317505?f=rss>)  
  DeepSeek 要上市了。至少，它已经把脚迈到了门口。 2026 年 12 月 10 日，路透社发出独家：DeepSeek 计划在 2027 年 2 月 6 日前，向上交所递交科创板上市申请，目标估值 2500 亿美元,公司没有回应置评请  
  36氪 · 2026-12-11 08:22

- [8点1氪丨DeepSeek计划在2月初前提交IPO文件；大众汽车员工主动离职奖36万元；李飞飞出任AMD副总裁](<https://36kr.com/p/4107078437308163?f=rss>)  
  今日热点导览 贾跃亭现金薪酬降低至美国加州最低工资标准 摩根大通成立AI实验室，开发用于金融市场的“基础模型” Kimi将发首款Flash模型，能用国产芯片推理 英伟达CFO克雷斯担任临时CEO的11天赚取2025万美元 王兴兴称非常看好太  
  36氪 · 2026-12-11 08:19

- [【钛晨报】事关增收、消费！中央经济工作会议重磅部署，释放九大信号；DeepSeek计划明年2月初前提交IPO文件；百度宣布上市以来首次现金分红，拟派发约1.5亿美元](<https://www.tmtpost.com/8236461.html>)  
  玛莎拉蒂官宣与尊界合作；芯片元器件迎来新一轮涨价；小米18起售价5499元起；迅策决定启动深交所上市计划；OPPO将推出独立相机；世界黄金协会：2027年金价上行潜力大于下行风险；美国会将相关涉华消极法案纳入《2027财年国防授权法案…  
  钛媒体 · 2026-12-11 07:20

- [OpenAI 砸重金扩充 IPO 筹备团队，有关岗位最高可获 32.5 万美元基本薪酬](<https://www.ithome.com/1/040/211.htm>)  
  IT之家 12 月 11 日消息，据《商业内幕》今天（11 日）凌晨报道，OpenAI 开始扩充 IPO 筹备团队，为预计明年启动的上市计划铺路。 当地时间 9 日，OpenAI 在招聘页面发布了两个投资者关系岗位，分别负责个人投资者…  
  IT之家 · 2026-12-11 07:14

- [Google 发布 Gemini Transcribe 1 与 Gemini Transcribe Live 1，价格更低、错误更少](<https://the-decoder.com/google-releases-gemini-transcribe-1-and-gemini-transcribe-live-1-with-lower-prices-and-fewer-errors/>)  
  Google 发布 Gemini Transcribe 1 和 Gemini Transcribe Live 1 两款语音识别模型，取代 Gemini 3.5 Transcribe 系列。  
  The Decoder：AI News（RSS） · 2026-12-11 04:55

- [Baseten Model APIs 通过 Armadin 零数据保留独立审计](<https://www.baseten.co/blog/audited-zero-data-retention-for-inference>)  
  Armadin 于 12 月 9 日完成对 Baseten Model APIs 的独立审计，覆盖服务路径梳理、源码与基础设施审查，以及带标记提示词的实测。Baseten 默认不将模型输入输出写入持久存储，KV cache 存于易失内存并设 24 小时 TTL，部署日志默认保留 30 天；Dedicated Inference 的审计仍在进行中。  
  Baseten 工程博客（网页） · 2026-12-11 04:09

- [Black Forest Labs 发布首个语言模型 Flung 8B，用 Flux 扩散思路做文本生成](<https://the-decoder.com/black-forest-labs-releases-flung-8b-its-first-language-model-built-with-its-flux-image-generation-technique/>)  
  Black Forest Labs 发布首个语言模型 Flung 8B，把 Flux 图像生成的扩散思路用到文本上，按 128 token 分块并行生成，最快平均每次 6.5 个 token。  
  The Decoder：AI News（RSS） · 2026-12-11 03:35

- [Amazon 审计 AutomationBench：40% 公开任务存在缺陷](<https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark>)  
  Amazon 用 GPT-5.6 luna/sol 与 Claude Opus 4.8 在 Codex CLI、Claude Code 及 Zapier 官方 harness 下执行超 3.2 万次 rollout，审计 AutomationBench 的 600 个公开任务，发现 40% 存在缺陷，主要集中在验证器和指令上。  
  Amazon Science（RSS） · 2026-12-11 03:34

- [Baseten 推出工作负载身份联合，无需长期 API key 即可调用模型](<https://www.baseten.co/blog/let-go-of-long-lived-api-keys-with-workload-identity-federation>)  
  Baseten 为 Model APIs、Dedicated Inference、Sandboxes 和 Training Jobs 支持工作负载身份联合（WIF），工作负载可用 AWS、Google Cloud 或 GitHub Actions 签发的令牌换取短期访问令牌，无需保存静态 API key。  
  Baseten 工程博客（网页） · 2026-12-11 03:15

- [NVIDIA 详解 Nemotron 3 与 3.5 背后的开放训练数据](<https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models>)  
  NVIDIA 在 Hugging Face 博客中介绍了 Nemotron 3 与 3.5 系列模型背后的训练数据及其构建方式。Nemotron 3 Nano、3 Super、3 Ultra 和 3.5 Super VL 在 Artificial Analysis 开放度指数上均得 83 分，Mozilla 报告称 Nemotron 是唯一公开部分训练数据的模型家族。  
  Hugging Face 社区博客 · 2026-12-11 03:15

- [Baseten 详解 LLMjacking 时代的 API key 安全实践](<https://www.baseten.co/blog/api-key-best-practices-in-the-age-of-llmjacking>)  
  Baseten 发布 API key 安全最佳实践，应对攻击者用自主智能体窃取长期凭证、盗用 LLM token 的 LLMjacking 风险。新 key 自 2026 年 11 月 9 日起带 b10\_ 前缀便于扫描检测，12 月 15 日起泄露的个人 key 将被自动吊销；个人 key 闲置 30 天自动吊销，新个人 key 有效期须在 90 天内。  
  Baseten 工程博客（网页） · 2026-12-11 03:14

- [英国上诉法院裁定 Getty 诉 Stability AI 败诉，模型权重本身不构成侵权副本](<https://the-decoder.com/uk-court-rules-ai-model-weights-arent-an-infringing-copy/>)  
  英国英格兰及威尔士上诉法院一致驳回 Getty Images 的上诉，认定 Stable Diffusion 导入英国的模型权重不属于侵权副本。理由是英国 1988 年版权法的进口与分发条款一般只适用于实体物，且模型本身既不含完整照片也不含其实质性部分。法院同时强调，若模型被证明存储了受版权作品，或预装在设备上进口，结果可能不同。  
  The Decoder：AI News（RSS） · 2026-12-11 03:01

- [时代周刊年度人物Dario Amodei被诉为盗版主谋](<https://www.404media.co/times-person-of-the-year-dario-amodei-is-a-piracy-kingpin/>)  
  音乐行业主要公司本周对Anthropic提起的诉讼指控，CEO Dario Amodei在OpenAI和Anthropic任职期间亲自批准并指导从LibGen等盗版网站批量下载受版权保护的数据用于模型训练。诉讼称其内部团队曾认定此举“公然违反版权”，而Anthropic目前估值接近2万亿美元，上市后股价上涨22%。  
  404 Media（RSS） · 2026-12-11 02:56

- [企业团队何时该定制开源模型：从提示词到后训练的实践指南](<https://huggingface.co/blog/nvidia/how-to-fine-tune-open-models>)  
  Hugging Face 博客发布指南，讨论企业团队为何在重复、专业化的 Agent 任务上选择开源模型，以及何时才值得微调。文章建议先尝试提示词与约束输出、RAG、模型路由，再考虑 SFT、LoRA、DPO、强化学习或继续预训练，并给出以任务专属评测驱动的后训练流程。  
  Hugging Face 社区博客 · 2026-12-11 02:37

- [Epoch AI 分析 OpenAI 与 Anthropic 收入若持续增长，2027 年或达 5000 亿至 1 万亿美元](<https://epochai.substack.com/p/what-happens-if-ai-revenue-growth>)  
  Epoch AI 客座文章提出模型：OpenAI 与 Anthropic 合并年化收入在 2026 年 9 月约 1200 亿美元（OpenAI 约 500 亿、Anthropic 约 700 亿），基准月增速约 10%，其间两次“解锁”式激增分别与编码和智能体相关。  
  Epoch AI：Gradient Updates（RSS） · 2026-12-11 02:26

- [Google 将 Gemini Notebook 升级至 Gemini 4，称幻觉减少 93%](<https://arstechnica.com/ai/2026/12/gemini-notebook-upgrade-promises-93-fewer-hallucinations/>)  
  Google 已将 Gemini Notebook 迁移至最新的 Gemini 4 模型，称其输出更贴合来源。内部 NotebookBench 测试显示总幻觉减少 93%，引用准确率提升 21%，测试者近 90% 更偏好 Gemini 4 的输出。此次更新还支持最多 600 个来源，用户标记的“无用”回答比例下降三分之一，模型编写并运行自定义代码做精确计算的可能性约翻倍。  
  Ars Technica：AI（RSS） · 2026-12-11 01:25

- [Claude Fable 5.2 助研究者在公开数据中发现矮行星候选体](<https://the-decoder.com/claude-helped-a-researcher-find-a-dwarf-planet-candidate-hiding-in-plain-sight-in-public-data/>)  
  Anthropic 称，一名研究者用 Claude Fable 5.2 在不到五小时内从银河带公开数据中找到一个此前被忽略的矮行星候选体。  
  The Decoder：AI News（RSS） · 2026-12-11 00:40

- [宇树科技王兴兴：个人非常看好太空算力，它能让人类文明真正变成星际文明](<https://www.ithome.com/1/040/196.htm>)  
  IT之家 12 月 10 日消息，据每日经济新闻报道，12 月 10 日，在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示， 个人非常看好太空算力 。 王兴兴认为，它（太空算力）解决的问题不只是“算…  
  IT之家 · 2026-12-10 23:48

- [Ai2 与 Google Cloud 用 TPU 预训练下一代 Olmo](<https://huggingface.co/blog/allenai/google-cloud-neurips>)  
  Ai2 在 NeurIPS 上公布与 Google Cloud 合作的下一代 Olmo 早期预训练结果：这是一个 72.6B 总参数、每 token 激活 4.1B 的 MoE 模型，用 3,072 块 Cloud TPU v4 在 17.8 天内训练了 14 万亿 token。  
  Hugging Face 社区博客 · 2026-12-10 23:05

- [Anthropic 独特公司治理结构设计者谈其能否抵御 IPO 压力](<https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei>)  
  哈佛法学院教授 Noah Feldman 在 Decoder 播客中讲述他如何为 Anthropic 设计长期利益信托（LTBT）等特殊治理结构。该信托可任免多数董事，且其成员不得持有 Anthropic 股份；七位创始人通过 Foundr LLC 持有一股并掌握 50.1% 投票权，但不足以决定多数董事席位；员工持有的 E 类股份可在极端情况下以绝对多数票推翻该信托机制。Feldman 还对比了 OpenAI 此前的治理结构，认为 Anthropic 的设计让决策者与财务动机分离，并设有难以触发的兜底条款。  
  The Verge：AI（RSS） · 2026-12-10 23:00

- [Nscale 因融资受阻暂停西弗吉尼亚 Anthropic 数据中心建设](<https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/>)  
  Nscale 因难以落实融资，暂停西弗吉尼亚 8 吉瓦 Monarch 数据中心建设，原定假期停工可能延续到 2027 年。该园区原计划向 Anthropic 提供约三分之一的首期 1.38 吉瓦容量，Anthropic 曾表示将最多投入 450 亿美元使用这里的 Nvidia 芯片。  
  TechCrunch：AI（RSS） · 2026-12-10 22:58

- [钛媒体「最佳具身智能企业」揭榜 \| 2026 EDGE AWARDS](<https://www.tmtpost.com/8235984.html>)  
  评选聚焦人形机器人、具身大模型与灵巧操作等最受关注的方向。  
  钛媒体 · 2026-12-10 17:35

- [GigaEnergy获得4.65亿美元B轮融资](<https://www.itjuzi.com/investevent/14709699>)  
  GigaEnergy是一家AI数据中心开发商、运营商与设备制造商，最初从油田伴生气发电为比特币矿工供电起步，因不堪设备供应链失控转而自研发电机与电力组件，随后逐步把变压器、开关柜、冷却设备卖给 AI 云厂商，最终形成 "通电地块 —…  
  IT桔子 · 2026-12-10 17:19

- [Reconstructing molecular structures with AI](<https://openai.com/index/reconstructing-molecular-structures-with-ai>)  
  OpenAI and Ligo Biosciences built CryoAnalysisBench to test AI on 100 cryo-EM tasks. GPT-6.2 Astra matched expert res…  
  OpenAI · 2026-12-10 16:00

- [Ai2 与 Google Cloud 合作训练下一代 Olmo：72.6B 参数 MoE 模型用 3072 块 TPU v4 预训练 14 万亿 token](<https://allenai.org/blog/google-cloud-neurips>)  
  Ai2 与 Google Cloud 合作训练下一代 Olmo，这是一个总参数 72.6B、每 token 激活 4.1B 的混合专家模型，用单切片 3072 块 Cloud TPU v4 在 17.8 天内完成 14 万亿 token 预训练，初步评测表现与 Olmo 3 32B 相当或更好，训练计算量减少约 70%。  
  Ai2 / Allen Institute for AI（RSS） · 2026-12-10 16:00

- [LogicOrigin获得超亿元天使轮融资](<https://www.itjuzi.com/investevent/14709635>)  
  LogicOrigin专注于具身智能基础模型与通用机器人基础设施研发，分享机器人学习、仿真强化学习、真实场景部署及产品研发进展，致力于让机器人理解世界、采取行动、持续进化。近日，LogicOrigin拿下超亿元天使轮融资，由禾赛科技领…  
  IT桔子 · 2026-12-10 15:12

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [GPT-6冲击波后，机器人不缺脑子了，开始缺手](<https://36kr.com/p/4106017035503112?f=rss>)  
  过去两年，具身智能行业存在一种思维惯性：将机器人的能力不足归结为模型——看不懂场景、拆不清任务、泛化能力差，都可以笼统归为模型“不够聪明”。 而GPT-6 Astra的出现，让具身智能行业第一次如此直观地感受到，机器人的“大脑”可以进步得如  
  36氪 · 2026-12-10 14:20

- [AI越繁荣，国产手机的日子越难过](<https://36kr.com/p/4105807990462080?f=rss>)  
  一边是上游算力生意火爆，另一边手机却越来越难卖。手机厂商花大价钱堆新技术，钱没赚多少，成本压力和竞争难题反倒先来了。 科技产业正在上演颇具讽刺意味的一幕。 一边是人工智能产业如火如荼，科技巨头挥舞着支票，争抢算力、芯片和数据中心，资本市场恨  
  36氪 · 2026-12-10 12:00

- [埃禾森智能科技完成数千万元人民币天使+轮融资](<https://www.itjuzi.com/investevent/14709508>)  
  埃禾森智能科技专注于研发基于复合材料体系的大面积柔性电子皮肤柔性触觉传感器，其产品面向两类场景：一类是具身智能，包括用于采集训练数据的触觉手套和机器人身体表面的电子皮肤；另一类是大健康智能硬件，包括床垫、人体工学椅、枕头等需要感知人体…  
  IT桔子 · 2026-12-10 10:28

- [GPU Cloud Provider Nscale Pauses Work On Data Center for Anthropic](<https://www.theinformation.com/briefings/nscale-begins-pause-work-large-data-center-project-anthropic>)  
  The Information · 2026-12-10 10:19

- [灵熹光子连续完成多轮融资](<https://www.itjuzi.com/investevent/14709593>)  
  灵熹光子聚焦前沿光互连芯片技术，主打基于微环方案的CPO/OIO光引擎。通过自研光电芯片的垂直整合，灵熹光子致力于为AI算力集群提供高效的光互连解决方案。近期，灵熹光子连续完成多轮融资，累计获得数亿元资金支持。通过本轮及此前多轮融资，…  
  IT桔子 · 2026-12-10 09:53

- [vLLM 详解 Kimi K3.1 Pro 在 NVIDIA Vera Rubin 上的推理优化](<https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin>)  
  NVIDIA、Inferact 与 vLLM 团队详解 Kimi K3.1 Pro 在 NVIDIA Vera Rubin NVL72 上的推理优化，在相同交互性下每 GPU 吞吐最高达 GB300 NVL72 的 8.08 倍。  
  vLLM 官方博客（RSS） · 2026-12-10 08:00

- [Apple 发布 ASTRA-bench：评测工具使用智能体的个人上下文推理与行动规划](<https://machinelearning.apple.com/research/astra-bench>)  
  Apple 提出 ASTRA-bench 基准，将随时间演变的个人上下文、交互式工具箱与复杂用户意图结合起来，通过事件驱动流水线围绕四个主角生成 2,413 个场景。对 Claude-4.5-Opus、DeepSeek-V3.2 等前沿模型的评测显示，高复杂度条件下性能明显下降，参数生成是主要瓶颈。该基准连同完整执行环境与评估脚本一并发布。  
  Apple Machine Learning Research（RSS） · 2026-12-10 08:00

- [Apple 提出 Knack：0.8B 小模型在线学习，19 项语言基准平均 .675 超过 27B 教师](<https://machinelearning.apple.com/research/knack-sample-efficient-learning>)  
  Apple 提出 Knack（Qwen3.5-0.8B），在服务输入时无需人工标注即可在线学习。它在 19 项语言基准上平均得分 .675，超过 27B 教师模型和 GLM-5.3-Flash 的 .664，单 GPU 吞吐 196 docs/s、快 69 倍；前 200 条查询即缩小 .63 的教师差距。  
  Apple Machine Learning Research（RSS） · 2026-12-10 08:00

- [AMD 实测 UltraQuant 4-bit KV 缓存搭配三种投机解码](<https://rocm.blogs.amd.com/software-tools-optimization/spec-decode-ultraquant/README.html>)  
  AMD 在 MI355X 上对比 UltraQuant 4-bit KV 缓存与 FP8 缓存，在 Qwen3.8-27B 上分别搭配 MTP、DSpark、DFlash2 三种投机解码方法。  
  AMD ROCm 博客 · 2026-12-10 08:00

- [Phonon TTS 新增十种语言，端侧小模型支持 15 种语言](<https://huggingface.co/blog/phonon-15-languages>)  
  Phonon TTS 在原有五种语言基础上新增阿拉伯语、荷兰语、芬兰语、印地语、意大利语、日语、韩语、挪威语、波兰语和瑞典语，共支持 15 种语言。每个语言模型约 40M 参数，可在手机、笔记本或浏览器 CPU 上离线运行，MacBook Pro M5 Pro 单核生成速度约为实时的 35 倍。  
  Hugging Face 社区博客 · 2026-12-10 08:00

- [Google AI Ultra 订阅者可在 Amp、OpenCode 等第三方编码 Agent 中使用 Gemini 4](<https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/>)  
  Google 推出试点，Google AI Ultra 订阅者可获独立月度额度，在 Amp、fx from Vercel、Hermes Agent、omp、OpenClaw、OpenCode 和 Pi 中直接使用 Gemini 4 模型，试点持续到 2027 年 1 月 9 日。  
  Google Blog：AI（RSS） · 2026-12-10 06:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页
