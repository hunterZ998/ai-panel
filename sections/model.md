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

- [AI算力的尽头，全被宁德、比亚迪们拿捏了？](<https://www.163.com/dy/article/LE2HO85U0552YPJK.html>)  
  网易科技频道 · 网易号 · 2026-12-13 22:38

- [一瓶水能聊 23 年，为啥他们都说 AI 费水？](<https://36kr.com/p/4110512196355591?f=rss>)  
  众所周知，AI 数据中心是耗电、耗水的大户。向 ChatGPT 提出一个问题，足足要消耗—— 嗯，0.002 毫升水。 这个多少有些反直觉的数字，出自 OpenAI 发布的 18 页报告《Inference Water and Energy  
  36氪 · 2026-12-13 18:30

- [20min做出网页版“王者荣耀”，GPT-6.3这次是真藏不住了](<https://www.tmtpost.com/8238721.html>)  
  GPT-6.3 Astra实测对账：能力达标，成本优势突出  
  钛媒体 · 2026-12-13 17:56

- [实测GPT-6.3 Astra：VibeResearch，等来了它的Persistent Mode](<https://www.tmtpost.com/8238444.html>)  
  单次任务最长可设置24小时的执行时间。  
  钛媒体 · 2026-12-13 15:47

- [华为昇腾：“国芯训国模”是必经之路，头部大模型全链路适配提速](<https://www.ithome.com/1/041/169.htm>)  
  IT之家 12 月 13 日消息，12 月 12 日，2026 昇腾开源软件大会在北京中关村国际创新中心举办。本届大会以“AI 新时代共建新生态”为主题，汇集头部模型厂商、行业客户及主流开源社区参与者，围绕昇腾开源软件的技术实践与落地…  
  IT之家 · 2026-12-13 15:17

- [20 分钟搓出《王者荣耀》、基本战斗系统全有：猎豹移动傅盛自曝“特别兴奋”，已全面换成 GPT-6.3 在用](<https://www.ithome.com/1/041/165.htm>)  
  IT之家 12 月 13 日消息，昨日， OpenAI 发布全新旗舰 AI 模型 GPT-6.3 Astra ，官方称其更聪明、更快速，也更善于协作，在编程、视觉设计和专业工作领域全面拓展能力边界。 猎豹移动董事长兼 CEO 傅盛昨日…  
  IT之家 · 2026-12-13 15:06

- [AI开始自己造科研工具了！GPT-6.2啃下诺奖技术几周苦活](<https://36kr.com/p/4110163670681093?f=rss>)  
  给AI装上人类的科研软件，它反而慢了一倍。 12月10日，OpenAI公布了一项新研究，主角是GPT-6.2 Astra。 手边没有专用软件，它自己写代码，从显微镜影像里拼出了蛋白质的3D结构。 Astra重建的20S蛋白酶体（左，青色），  
  36氪 · 2026-12-13 12:35

- [升级版黎曼猜想被AI证明！OpenAI连甩12篇论文攻向数学圣杯，MIT数学家火速核验](<https://36kr.com/p/4109996474893827?f=rss>)  
  前脚刚发完GPT-6.3，OpenAI后脚又给数学界投下了一枚重磅炸弹，连夜挂出了12篇数学手稿，挑战多个超级难题！ 智东西12月13日报道，今早，OpenAI在GitHub上一次性公开了 12篇数学手稿及配套Lean形式化证明材料 ，声称  
  36氪 · 2026-12-13 09:51

- [OpenAI 详解 Codex 持续模式：GPT-6.3 Astra 可自主推进多步骤任务](<https://www.ithome.com/1/041/080.htm>)  
  OpenAI 详解 Codex 的“持续模式”（Persistent Mode），该模式随 GPT-6.3 Astra 一同推出，让 Codex 无需每步等待提示词即可长时间自主迭代推进目标。该功能默认关闭，需在 ChatGPT 桌面应用设置中开启，激活后推理强度固定；休眠等待期间不消耗 Token，但部分任务可能消耗更多 Token、更快触及额度上限。  
  IT之家·人工智能 · 2026-12-13 08:22

- [OpenAI、Anthropic 前安全员工加入 Encode，推动前沿 AI 立法](<https://www.ithome.com/1/041/079.htm>)  
  前 Anthropic 员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 加入非营利组织 Encode，为 AI 政策提供技术建议，并推动加州 SB 27 等法案限制前沿 AI 研发算力。两人称前东家将竞争置于安全之上；OpenAI 反驳称管理层曾两次暂停前沿模型训练，并因 GPT-6.1 Astra 未达安全标准推迟发布。  
  IT之家·人工智能 · 2026-12-13 08:10

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [OpenAI 详解 Codex Persistent Mode：让 GPT-6.3 Astra 无需反复提示持续工作](<https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/>)  
  OpenAI 详解随 Astra 6.3 模型推出的 Codex Persistent Mode，该模式让 Codex 围绕目标自行持续迭代，不必每一步都等待新提示。  
  The Decoder：AI News（RSS） · 2026-12-13 02:41

- [LangChain 如何用 LangSmith 把 Robin 智能体单线程成本降 42%](<https://www.langchain.com/blog/second-frontier-of-intelligence>)  
  LangChain 复盘了用 LangSmith 为内部通用智能体 Robin 做模型路由的实践：按每条线程首条消息判断任务是否开放，开放任务交给 Claude Opus 5.5，明确任务交给 GPT-6.1 Sol。  
  LangChain：Blog（RSS） · 2026-12-13 02:30

- [OpenAI reportedly sees major revenue slowdown](<https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/>)  
  OpenAI reportedly missed most of its revenue targets in November.  
  TechCrunch · 2026-12-13 01:27

- [OpenAI公布ChatGPT单次查询能耗与用水数据，被指回避数据中心真实影响](<https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures>)  
  OpenAI本周发布技术报告和博客，称单次ChatGPT查询中位耗电0.33瓦时、用水0.002毫升，平均耗电2.9瓦时、碳排放1.5克CO₂当量。报告承认这些数字只衡量单次查询，不含模型训练、芯片制造和数据中心建设，也未反映对社区的具体影响。OpenAI表示因租用算力而缺乏社区层面数据，未来自建数据中心将披露用水用电信息。  
  The Verge：AI（RSS） · 2026-12-13 01:24

- [刚刚，GPT-6.3 Astra 深夜掀桌！审美在线、额度爆涨，网友：该叫 GPT-7](<https://36kr.com/p/4108553687549700?f=rss>)  
  OpenAI 成立十一周年之际，新一代旗舰模型 GPT-6.3 Astra 刚刚正式发布。 新模型全面升级了编程、视觉设计和专业工作等方面的表现，同时还首次具备原生音视频理解能力，并引入 「持续模式」（Persistent Mode）， 允  
  36氪 · 2026-12-12 09:28

- [GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2](<https://36kr.com/p/4108533341095683?f=rss>)  
  鹭羽 发自 凹非寺量子位 \| 公众号 QbitAI 回应了，OpenAI对6.2翻车的回应来了—— 刚刚，OpenAI正式发布新一代旗舰模型 GPT-6.3 Astra ！ 官方号称迄今为止 最强的端到端任务模型 ，主打编程、视觉设计和专业  
  36氪 · 2026-12-12 09:14

- [9点1氪丨苹果推出托管式分期购iPhone机制，逾期未还款手机将受限；OpenAI或于2027年初IPO；B站因电诈问题被约谈](<https://36kr.com/p/4108550207473416?f=rss>)  
  今日热点导览 Anthropic CEO：黄仁勋、扎克伯格不懂AI Meta宣布推出“大脑感知解码器” 羽绒服抽检充绒量不足，知名户外品牌火柴棍被消协点名 山姆回应闲鱼150元开会员：无法进店不予负责 财政部拟于12月18日续发1100亿元  
  36氪 · 2026-12-12 09:13

- [GPT-6.3 Astra](<https://www.producthunt.com/products/openai>)  
  OpenAI's new flagship that sees, hears and works for hours  
  Product Hunt · English · 2026-12-12 05:25

- [OpenAI Releases New GPT-6.3 Astra AI Model Amid Year-End Revenue Push](<https://www.wsj.com/tech/ai/openai-releases-new-gpt-6-3-astra-ai-model-amid-year-end-revenue-push-02b055e9?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-12 04:20

- [OpenAI 发布 GPT-6.3 Astra，原生处理音频与视频](<https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra>)  
  OpenAI 发布 GPT-6.3 Astra，首次原生感知音频和视频，无需先转成静态图片和文本转录，并可通过合并处理视频帧减少 token 用量。  
  The Verge：AI（RSS） · 2026-12-12 03:00

- [阿里Qwen团队发布Qwen-SVG：用代码生成图像、动画、文字与声音](<https://the-decoder.com/alibabas-qwen-team-unveils-qwen-svg-an-ai-model-that-generates-images-animation-text-and-sound-as-code/>)  
  阿里Qwen团队发布Qwen-SVG，用代码而非潜空间表示文本、图像、视频和声音，把多模态生成当作单一编程任务。模型可绘制矢量图形、用SVG动画或CSS关键帧做运动、按笔画顺序生成书法，并通过自建CodeAudio格式以余弦波表示音频。团队展示了九类任务示例，但尚未公布基准测试、模型权重、基座模型与训练数据细节。  
  The Decoder：AI News（RSS） · 2026-12-12 01:47

- [n8n 教程：用 Nod 与飞利浦 Hue 搭建专注模式邮件提醒工作流](<https://blog.n8n.io/the-ambient-inbox-building-an-intelligent-notification-system-with-nod-and-philips-hue/>)  
  n8n 博客作者 April Gittens 分享了一套专注模式通知方案：用 Nod 规则按语音指令启动 n8n 的 Focus Mode 工作流，再由 Email Triage 工作流轮询 Gmail，用 Claude Sonnet 5 的 Text Classifier 节点把邮件分为紧急与非紧急，紧急邮件会让 Philips Hue 灯泡亮粉色 30 秒。  
  n8n Blog · 2026-12-12 01:42

- [OpenAI首次公布ChatGPT与Codex单次请求能耗与用水数据](<https://the-decoder.com/openais-first-usage-figures-show-that-a-tiny-slice-of-heavy-users-is-driving-ais-real-resource-load/>)  
  OpenAI首次公布ChatGPT与Codex请求的电力与水资源消耗，数据来自2026年7月0.1%请求的随机抽样，覆盖其略超四分之一的推理算力。中位数请求耗电0.33瓦时、现场冷却用水0.002毫升，第90百分位分别升至2.7瓦时和1.0毫升，平均值接近第90百分位，显示少数重度用户拉高整体资源负载。2026年3月至7月单次请求平均耗电下降27%、直接用水下降49%。  
  The Decoder：AI News（RSS） · 2026-12-12 00:19

- [Cloudflare 以 Apache 2.0 开源 Rust 推理引擎 Infire](<https://blog.cloudflare.com/open-sourcing-infire/>)  
  Cloudflare 以 Apache License 2.0 开源其用 Rust 编写的推理引擎 Infire，定位为参考实现而非生产可用。  
  Cloudflare AI 博客 · 2026-12-11 22:00

- [Why taxing AI energy use could gain steam](<https://www.axios.com/2026/12/11/taxing-ai-energy-gain-steam>)  
  Keep an eye on whether a tax on big data centers' energy use gets traction in the next Congress' AI legislative frenz…  
  Axios · 2026-12-11 21:44

- [百度百舸 LoongForge 两篇论文被 AAAI 2027 录用](<https://mp.weixin.qq.com/s/lL0MWWEiT4CzK7z_wY1VRQ>)  
  百度百舸开源训练框架 LoongForge 团队两篇论文被 AAAI 2027 录用。TAOT-MoE 将专家负载均衡与网络拓扑通信成本纳入统一优化，在 Qwen3、DeepSeek-V3、GLM-5.2 上分别实现 1.43×、1.31×、1.26× 端到端训练加速；VLDA 用紧凑 Delta 表征建模任务关键状态变化，真机平均成功率较 π0.5 提升 17 个百分点。  
  公众号：百度智能云（文心） · 2026-12-11 20:44

- [Anthropic 因内部 Model 7 触发预警阈值将自动化 AI 研究风险上调至 uncertain](<https://the-decoder.com/anthropic-raises-automated-ai-research-risk-to-uncertain-after-internal-model-7-crosses-warning-threshold/>)  
  Anthropic 在更新版风险报告中称，内部 Model 7 已基于观测到的进展越过自动化 AI 研究的预警阈值，公司将相应灾难性风险评级从 low 上调至 uncertain。  
  The Decoder：AI News（RSS） · 2026-12-11 20:29

- [Zyphra 开源 ZAYA1.5-8B-Diffusion：自推测 MoE 扩散语言模型](<https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release/>)  
  Zyphra 发布开源权重扩散语言模型 ZAYA1.5-8B-Diffusion，采用 MoE 架构，总参数 8.8B、激活参数 1.3B，支持 131,072 token 上下文。模型在同一前向传播中完成扩散草稿与自回归验证，官方称解码速度最高提升 2.1 倍，SWE-bench Verified 得分 61.1%。权重以 Apache 2.0 发布，并提供 vLLM 首日支持。  
  MarkTechPost（RSS） · 2026-12-11 20:02

- [我们全都依赖微软，又一次被坑了](<https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/>)  
  作者以 Exchange 2010 到 2013 的翻车史为例，指出微软“做好产品—搞砸—勉强救回—再搞砸”的循环正在 GitHub 上重演。当 GitOps、CI/CD、身份与供应链扫描都压在 GitHub 上，LLM 带来的代码洪流又放大了这一风险，业内已在私下讨论迁移到 Forgejo 等替代方案。  
  Hacker News：AI 热帖 · 2026-12-11 20:01

- [分析称 Anthropic 资助与政策游说指向 TRACE Act 发起议员，或冲击开源模型生态](<https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants>)  
  文章分析 12 月 9 日 Gottheimer 与 Moolenaar 公布的 TRACE Act：其“受关注外国实体”定义可涵盖部分模型及其微调、蒸馏、量化等衍生版本，Hugging Face 和 GitHub 需注册用户。文章用公开献金记录和政策往来梳理 TRACE Act 与 Anthropic 的联系，并评估其对开源模型用户的实际影响。  
  Hacker News：AI 热帖 · 2026-12-11 19:20

- [全球芯片涨价潮再起，AI正在改写半导体价格体系](<https://36kr.com/p/4107580832519812?f=rss>)  
  全球半导体产业迎来新一轮涨价潮。 近日，PI、Semtech、Altera等多家国际半导体厂商陆续发出涨价函。进入2026年第四季度以来，涨价范围已从存储芯片、处理器延伸至模拟芯片、电源管理芯片、被动元件及覆铜板等领域。 当AI算力建设进入  
  36氪 · 2026-12-11 18:20

- [Lucidean获得4400万美元A轮融资](<https://www.itjuzi.com/investevent/14709797>)  
  Lucidean是一家AI网络光互联技术研发商，其 CohZero 平台在保留 IMDD 简单性与低功耗包络的同时，提供相干级链路预算，让超大规模数据中心无需改造现有网络即可提升传输距离与速率。近日，Lucidean获得4400万美元…  
  IT桔子 · 2026-12-11 18:14

- [小红书开源 RedRSI-Serve：自进化多 Agent 推理调优系统](<https://mp.weixin.qq.com/s/BUJOO5hqKqL1-5WxG3XBrw>)  
  小红书大模型基建部（RAI Studio）正式开源 RedRSI-Serve，一套面向生产级大模型推理的自进化多 Agent 自动调优系统，核心框架、热插拔引擎改造、优化点代码包与 19 页技术报告均已开放。  
  公众号：小红书技术（dots.llm） · 2026-12-11 18:04

- [驭算智能完成数千万元Pre-A轮融资，押注世界模型AI Infra](<https://www.pedaily.cn/first/200050.shtml>)  
  上海国创驭算人工智能科技有限公司12月11日完成数千万元Pre-A轮融资，获风险投资、产业资本与政府资金支持，所募资金将全部用于世界模型AI Infra 方向的研发及市场投入，覆盖世界模型运行优化核心技术、异构算力调度、模型与芯片适配…  
  投资界 · 2026-12-11 16:14

- [OpenAI 发布 GPT-6.3 Astra 系统卡：评估为生化能力 High 门槛](<https://deploymentsafety.openai.com/gpt-6-3-astra>)  
  OpenAI 发布 GPT-6.3 Astra 系统卡，评估该模型与上一代 GPT-6.2 Astra 一样达到 Preparedness Framework 中生物与化学能力的 High 门槛，但未达到 Critical 门槛。  
  OpenAI：部署安全与系统卡（网页） · 2026-12-11 15:00

- [报道称英伟达拟调整 AI 商业模式，从卖芯片转向出租算力](<https://www.ithome.com/1/040/421.htm>)  
  The Information 报道称，英伟达计划不再向区域云服务商直接出售芯片，改为出租算力，从“卖铲子”转向“收租金”。背景是新云厂商融资承压：英伟达支持的 Nscale 已暂停西弗吉尼亚州 Monarch 园区建设，该园区计划投资超 690 亿美元，是 Nscale 与 Anthropic 450 亿美元算力协议的核心。  
  IT之家·人工智能 · 2026-12-11 13:50

- [千问 App 上线网友共创 IP“千问大小姐”](<https://www.ithome.com/1/040/335.htm>)  
  千问 App 于 12 月 11 日上线由社区创作者和网友共同塑造的 IP 形象“千问大小姐”，这是千问首个由网友共创、获官方认领并入驻的 IP 形象。用户可在侧边栏点击“扇子”标志切换主题，或在聊天框发送“召唤大小姐”与其互动。文中还提到，通义千问团队今年 11 月推出旗舰模型 Qwen4-Max，采用 MoE 架构，主干参数 2.4 万亿，支持 100 万 Token 上下文。  
  IT之家·人工智能 · 2026-12-11 10:57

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

- [AMD 教程：用 Warp 与 MuJoCo Warp 在 GPU 上训练机器人强化学习](<https://rocm.blogs.amd.com/artificial-intelligence/mujoco-warp/README.html>)  
  AMD 发布教程，演示在 AMD Instinct GPU 上用开源库 Warp 和 MuJoCo Warp 做机器人强化学习。教程从构建 Docker 镜像、编写第一个 Warp kernel 开始，并行模拟 4096 个 Unitree Go1 四足机器人副本，在共享策略下训练其行走，物理模拟与 PyTorch 策略均留在 GPU 上。  
  AMD ROCm 博客 · 2026-12-11 08:00

- [Google Research 回顾糖尿病视网膜病变 AI 筛查十年：累计超百万次筛查](<https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/>)  
  Google Research 回顾其2016年JAMA论文以来的糖尿病视网膜病变AI筛查研究，该模型经第三方合作伙伴授权落地，已在印度、泰国和澳大利亚数百家诊所完成超100万次筛查。合作方目标是在10年内为患者免费提供超600万次筛查。Google还提到开放健康AI基础模型MedGemma下载量已超1000万次，并于上周发布MedGemma 2。  
  Google Research：Blog（网页） · 2026-12-11 08:00

- [AMD 博客：用 ReWiND 在单节点 MI355X 上实现 4M token 上下文 2.60× 解码加速](<https://rocm.blogs.amd.com/artificial-intelligence/rewind-spec-dec/README.html>)  
  AMD 博客介绍 ReWiND（Rebased Window Drafting）推理时方法，在单节点 8 块 AMD Instinct MI355X GPU 上、400 万 token 上下文下实现最高 2.60× 解码加速。  
  AMD ROCm 博客 · 2026-12-11 08:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
