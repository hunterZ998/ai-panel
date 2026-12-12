# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页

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

## 相关资讯 · 212 条

- [OpenAI核心产品与平台负责人：GPT-6.3 Astra能够根据时间要求调整回答](<https://www.163.com/dy/article/LDVCCHF70511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-12 17:05

- [OpenAI 核心产品与平台负责人：GPT-6.3 Astra 能够根据时间要求调整回答](<https://www.ithome.com/1/040/972.htm>)  
  IT之家 12 月 12 日消息，今日，OpenAI 核心产品与平台负责人蒂博・索蒂奥（Thibault Sottiaux）发文称，GPT-6.3 Astra 能够较好地响应用户提出的时间限制。 索蒂奥表示，用户可以通过“我需要在两分…  
  IT之家 · 2026-12-12 16:32

- [全面评测GPT-6.3 Astra：和AGI的第一次亲密接触](<https://www.163.com/dy/article/LDVA3TB70511N33R.html>)  
  网易科技频道 · 网易号 · 2026-12-12 16:26

- [视频宛如实拍，成本狂降9成，GPT-6.3把Claude摁地上摩擦](<https://www.tmtpost.com/8238012.html>)  
  派出子Agent骗过自己，GPT-6.3渲染出的视频已经分不清真假了。  
  钛媒体 · 2026-12-12 14:48

- [月之暗面 Kimi 与华为昇腾完成 K3.1 Pro 超节点训推适配](<https://www.ithome.com/1/040/929.htm>)  
  IT之家 12 月 12 日现场消息，在今日举行的 2026 昇腾开源软件大会上，据月之暗面 Kimi 企业业务负责人黄震昕介绍，目前 Kimi 已经与华为昇腾合作，完成 K3.1 Pro 大模型的超节点训推适配与协同优化，包括 0…  
  IT之家 · 2026-12-12 14:40

- [AI 额度已重置：OpenAI 欢庆 GPT-6.3 Astra 发布，ChatGPT Plus 等享 3x 额度](<https://www.ithome.com/1/040/897.htm>)  
  IT之家 12 月 12 日消息，OpenAI 高管蒂博 · 索蒂奥（Thibault Sottiaux）今天（12 月 12 日）在 X 平台发布推文， 在欢庆 GPT-6.3 Astra 模型发布同时，宣布已经完成额度重置。 索蒂…  
  IT之家 · 2026-12-12 13:30

- [OpenAI 计划于 2027 年初进行 IPO](<https://www.tmtpost.com/8237829.html>)  
  OpenAI拟2027年初IPO，将面对公开市场估值清算。  
  钛媒体 · 2026-12-12 10:57

- [刚刚，GPT-6.3 Astra 深夜掀桌！审美在线、额度爆涨，网友：该叫 GPT-7](<https://36kr.com/p/4108553687549700?f=rss>)  
  OpenAI 成立十一周年之际，新一代旗舰模型 GPT-6.3 Astra 刚刚正式发布。 新模型全面升级了编程、视觉设计和专业工作等方面的表现，同时还首次具备原生音视频理解能力，并引入 「持续模式」（Persistent Mode）， 允  
  36氪 · 2026-12-12 09:28

- [GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2](<https://36kr.com/p/4108533341095683?f=rss>)  
  鹭羽 发自 凹非寺量子位 \| 公众号 QbitAI 回应了，OpenAI对6.2翻车的回应来了—— 刚刚，OpenAI正式发布新一代旗舰模型 GPT-6.3 Astra ！ 官方号称迄今为止 最强的端到端任务模型 ，主打编程、视觉设计和专业  
  36氪 · 2026-12-12 09:14

- [9点1氪丨苹果推出托管式分期购iPhone机制，逾期未还款手机将受限；OpenAI或于2027年初IPO；B站因电诈问题被约谈](<https://36kr.com/p/4108550207473416?f=rss>)  
  今日热点导览 Anthropic CEO：黄仁勋、扎克伯格不懂AI Meta宣布推出“大脑感知解码器” 羽绒服抽检充绒量不足，知名户外品牌火柴棍被消协点名 山姆回应闲鱼150元开会员：无法进店不予负责 财政部拟于12月18日续发1100亿元  
  36氪 · 2026-12-12 09:13

- [OpenAI Misses Product Revenue Goal by 42%, WSJ Says](<https://www.bloomberg.com/news/articles/2026-12-11/openai-misses-product-revenue-goal-by-42-wsj-says>)  
  Bloomberg · 2026-12-12 07:53

- [GPT-6.3 Astra](<https://www.producthunt.com/products/openai>)  
  OpenAI's new flagship that sees, hears and works for hours  
  Product Hunt · English · 2026-12-12 05:25

- [OpenAI Releases New GPT-6.3 Astra AI Model Amid Year-End Revenue Push](<https://www.wsj.com/tech/ai/openai-releases-new-gpt-6-3-astra-ai-model-amid-year-end-revenue-push-02b055e9?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-12 04:20

- [Why taxing AI energy use could gain steam](<https://www.axios.com/2026/12/11/taxing-ai-energy-gain-steam>)  
  Keep an eye on whether a tax on big data centers' energy use gets traction in the next Congress' AI legislative frenz…  
  Axios · 2026-12-11 21:44

- [全球芯片涨价潮再起，AI正在改写半导体价格体系](<https://36kr.com/p/4107580832519812?f=rss>)  
  全球半导体产业迎来新一轮涨价潮。 近日，PI、Semtech、Altera等多家国际半导体厂商陆续发出涨价函。进入2026年第四季度以来，涨价范围已从存储芯片、处理器延伸至模拟芯片、电源管理芯片、被动元件及覆铜板等领域。 当AI算力建设进入  
  36氪 · 2026-12-11 18:20

- [Lucidean获得4400万美元A轮融资](<https://www.itjuzi.com/investevent/14709797>)  
  Lucidean是一家AI网络光互联技术研发商，其 CohZero 平台在保留 IMDD 简单性与低功耗包络的同时，提供相干级链路预算，让超大规模数据中心无需改造现有网络即可提升传输距离与速率。近日，Lucidean获得4400万美元…  
  IT桔子 · 2026-12-11 18:14

- [通用大模型企业纷纷下场，具身大脑独角兽会被“团灭”吗？](<https://36kr.com/p/4107608630150918?f=rss>)  
  一年出货不到1000台，估值却高达200亿元。 如此魔幻的一幕，在2026年的具身智能赛道批量上演：银河通用、星海图、千寻智能、自变量、智平方等成立不过两三年的年轻公司，靠着“具身大脑”的故事，集体跨过200亿元估值门槛。 大洋彼岸的Phy  
  36氪 · 2026-12-11 17:47

- [万亿物理AI，谁先赚到钱了？](<https://36kr.com/p/4107484544058889?f=rss>)  
  2026年，AI赛道热度依然居高不下。 但与过去几年围绕文本、图像生成等数字世界的竞争不同，随着大模型与多模态感知能力的成熟，年内AI正加速跨出屏幕，通过具身智能赋能物理世界。 从自动驾驶到智能制造，从仓储物流到家庭服务，应用边界的拓宽持续  
  36氪 · 2026-12-11 17:00

- [驭算智能完成数千万元Pre-A轮融资，押注世界模型AI Infra](<https://www.pedaily.cn/first/200050.shtml>)  
  上海国创驭算人工智能科技有限公司12月11日完成数千万元Pre-A轮融资，获风险投资、产业资本与政府资金支持，所募资金将全部用于世界模型AI Infra 方向的研发及市场投入，覆盖世界模型运行优化核心技术、异构算力调度、模型与芯片适配…  
  投资界 · 2026-12-11 16:14

- [Vercel, Plaid Take IPO Steps; Anthropic’s ‘Culture-Fit’ M&amp;A Process](<https://www.theinformation.com/articles/vercel-plaid-take-ipo-steps-anthropics-culture-fit-m-a-process>)  
  The Information · 2026-12-11 08:40

- [王兴兴：具身智能“GPT时刻”接近临界点](<https://www.pedaily.cn/first/199921.shtml>)  
  据每日经济新闻，在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示，具身智能机器人的“GPT时刻”基本已接近临界点，最直接的证据是什么？大家可以关注海外头部的几家大模型公司——他们在机器人相关领域大规…  
  投资界 · 2026-12-11 08:30

- [DeepSeek被爆IPO估值1.6万亿](<https://www.pedaily.cn/first/199919.shtml>)  
  据知情人士称，中国AI初创公司DeepSeek正寻求在首次公开募股（IPO）中取得约2500亿美元估值，并计划在明年2月初之前提交在上海上市的申请文件。若这一估值得以实现，将比几个月前暴涨近三倍。截至发稿，DeepSeek尚未作出回应…  
  投资界 · 2026-12-11 08:30

- [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>)  
  Mozilla reported finding 146 Firefox bugs in about three weeks of testing with GPT-6 Cyber. Its browser engineers ass…  
  OpenAI · 2026-12-11 08:00

- [OpenAI 扩充 IPO 筹备团队，招聘两个投资者关系岗位](<https://www.ithome.com/1/040/211.htm>)  
  OpenAI 当地时间 9 日在招聘页面发布个人投资者关系与机构投资者关系两个岗位，为预计 2027 年启动的上市计划铺路。两个岗位基本薪酬最高均为 32.5 万美元，另有股权激励，直接向投资者关系主管简·彭纳汇报。OpenAI 此前以 1.25 万亿美元估值完成 110 亿美元融资，第三季度整体营收首次突破 100 亿美元。  
  IT之家·人工智能 · 2026-12-11 07:14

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

- [Ai2 与 Google Cloud 用 TPU 预训练下一代 Olmo](<https://huggingface.co/blog/allenai/google-cloud-neurips>)  
  Ai2 在 NeurIPS 上公布与 Google Cloud 合作的下一代 Olmo 早期预训练结果：这是一个 72.6B 总参数、每 token 激活 4.1B 的 MoE 模型，用 3,072 块 Cloud TPU v4 在 17.8 天内训练了 14 万亿 token。  
  Hugging Face 社区博客 · 2026-12-10 23:05

- [Anthropic 独特公司治理结构设计者谈其能否抵御 IPO 压力](<https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei>)  
  哈佛法学院教授 Noah Feldman 在 Decoder 播客中讲述他如何为 Anthropic 设计长期利益信托（LTBT）等特殊治理结构。该信托可任免多数董事，且其成员不得持有 Anthropic 股份；七位创始人通过 Foundr LLC 持有一股并掌握 50.1% 投票权，但不足以决定多数董事席位；员工持有的 E 类股份可在极端情况下以绝对多数票推翻该信托机制。Feldman 还对比了 OpenAI 此前的治理结构，认为 Anthropic 的设计让决策者与财务动机分离，并设有难以触发的兜底条款。  
  The Verge：AI（RSS） · 2026-12-10 23:00

- [Nscale’s Anthropic data center on hold as Nvidia’s austerity bites](<https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/>)  
  Nvidia's austerity era appears to be hitting Nscale, which says it's halting construction at a data center being built f  
  TechCrunch · 2026-12-10 22:58

- [frugl](<https://www.producthunt.com/products/frugl-3>)  
  Fine-tune a 1B LLM on your machine. No cloud GPU.  
  Product Hunt · English · 2026-12-10 22:49

- [瑞士初创 Weight Space Labs 发布 Theta：用 5 万个神经网络训练的基础模型](<https://the-decoder.com/how-a-swiss-startup-turned-50000-neural-networks-into-training-data-for-a-single-ai-model/>)  
  瑞士圣加仑初创公司 Weight Space Labs 发布 Theta，一个以其他神经网络为训练数据的模型，团队称其为首个面向神经网络的基础模型。Theta 从 Hugging Face 超 300 万上传中筛选 5 万个模型训练，提供 2 亿、10 亿和 30 亿参数三个版本，最大版本在 8 张 Nvidia H100 上训练约 10 天。  
  The Decoder：AI News（RSS） · 2026-12-10 20:46

- [消息称月之暗面 Kimi 近期将发布首款 Flash 模型，可用国产芯片推理](<https://www.ithome.com/1/040/134.htm>)  
  据晚点 LatePost 报道，月之暗面（Kimi）近期将发布首款 Flash 模型，目前已有体验版，且能用国产芯片推理。报道称 Kimi 希望该模型和 DeepSeek 同类模型一样快、一样便宜，同时尽可能保留 K3 的能力。此前 K3 发布三天后，Kimi 曾因请求量接近算力集群承载上限而暂停新用户付费订阅。  
  IT之家·人工智能 · 2026-12-10 20:39

- [小红书研究：用 Persona Vector 解释并缓解模型群体偏见](<https://mp.weixin.qq.com/s/td4QXM8lZOdkStciYdhuXQ>)  
  小红书技术团队提出从有偏与无偏成对回答中提取 Persona Vector，作为引导向量干预模型内部表征。在 Qwen3.5-9B、Qwen3.5-35B-A3B 和 Gemma4-31B-it 上，四大类偏见方向两两余弦相似度约 0.85 到 0.97，验证集区分有偏与无偏回答的 AUC 均高于 0.9995。  
  公众号：小红书技术（dots.llm） · 2026-12-10 17:59

- [火山引擎上线知识视频Agent：API接入火山方舟，0.5元/分钟](<https://mp.weixin.qq.com/s/GODk0YfIBt_s7bx6LJDEhg>)  
  火山引擎推出知识视频Agent，一款基于火山Managed Agents打造的Code2Video Agentic API服务，可生成知识类视频。该API已上线火山方舟，控制台体验入口全量开放，开通火山方舟和对应模型即可直接对话出片，生成成本低至0.5元/分钟。Agent会从火山方舟MaaS自动选择模型，用LLM输出代码绘制画面，并调用Seedream、Seedance生成图像视频素材。  
  公众号：火山引擎 · 2026-12-10 17:58

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
