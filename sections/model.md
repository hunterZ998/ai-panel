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

## 相关资讯 · 83 条

- [GPT-Ada冲击VLA路线，但大模型“统治”具身智能没那么简单](<https://www.163.com/dy/article/LEPO7JSG0519DDQ2.html>)  
  网易科技频道 · 网易号 · 2026-12-22 22:53

- [产能，全部售罄，排到2035](<https://36kr.com/p/4123189035634944?f=rss>)  
  AI基础设施建设热潮，正在将半导体产业链的产能争夺推向新的阶段。 从GPU、HBM到先进封装，AI芯片制造的每一个关键环节都在面临产能压力。而在芯片之外，一些过去并不那么引人关注的基础材料、设备零部件和电子元器件，也开始成为制约AI硬件出货  
  36氪 · 2026-12-22 21:45

- [Opus 5.6 实测：失去信任的旗舰模型，拿了第一也留不住用户](<https://36kr.com/p/4123331972747272?f=rss>)  
  到了年底，硅谷的大模型牌局反而打得更激烈、不给竞争对手留喘气时间了。 OpenAI 前脚刚亮出前沿模型 GPT-Ada，Anthropic 后脚就在当地时间 12 月 21 日端出了 Claude Opus 5.6 和 Sonnet 5.6  
  36氪 · 2026-12-22 21:40

- [杨植麟和梁文锋，争当“闪电侠”](<https://36kr.com/p/4123280544028552?f=rss>)  
  Kimi发布了首款Flash模型K3.2 Flash，每百万token输入2元、输出8元、缓存命中4分钱，三项API单价完全对齐DeepSeek V4.1 Flash的高峰价。 同样输出100万token，K3.1 Pro收68元，Flas  
  36氪 · 2026-12-22 21:28

- [大模型圣诞表演赛：新王轮流做，前沿能力分级卖，明年是应用大年？](<https://36kr.com/p/4123290569166851?f=rss>)  
  GPT 6.3 Astra 刚炸翻全网没多久，昨晚 GPT-Ada 就来了。而当大家还在惊艳于 Ada 在硬件设计、量化交易等领域上的能力提升时，担忧英伟达 CUDA 壁垒削弱时，盘后Anthropic 也马不停蹄地发布了 Claude 5  
  36氪 · 2026-12-22 20:59

- [2026 ，他们离开字节、华为去创业](<https://36kr.com/p/4123158879883522?f=rss>)  
  去年被小米辞退时，王腾恐怕没想到，一年后再站上发布会舞台，自己要介绍的是一枚智能戒指和一套近万元的睡眠系统。那场发布会的最后，他放出一页PPT，上面只有八个字：「感谢小米，感谢雷总。」 同一时期，离开华为的王云鹤在研究怎么给不同的大模型分配  
  36氪 · 2026-12-22 20:44

- [给AI“降温”成了大生意，有人靠火箭技术干出一家独角兽](<https://36kr.com/p/4123242719481858?f=rss>)  
  AI机房急缺冷却设备，让散热赛道成了新的造富风口。 当地时间12月11日，洛杉矶数据中心冷却初创公司Karman Industries宣布完成3.2亿美元（约合人民币21.5亿元）B轮融资，投后估值达到16亿美元（约合人民币107亿元）。  
  36氪 · 2026-12-22 20:24

- [CEO亲自带队、科学家退场：互联大厂的AI「组织战」](<https://36kr.com/p/4123289670603009?f=rss>)  
  2026年12月的第二周，两家中国互联网大厂先后调整了组织架构。 12月8日，字节跳动CEO梁汝波发布内部信，提出“加强产品技术职能化，提升计算换智能效率”，梁汝波本人则亲自兼任大模型团队Seed Model的负责人。新架构下，字节设立了新  
  36氪 · 2026-12-22 20:01

- [大模型，天天都有“新王登基”](<https://36kr.com/p/4123277299308164?f=rss>)  
  最强模型的保质期，比一瓶开封的香槟长不了多少。 12月21日，Anthropic甩出Claude Opus 5.6和Sonnet 5.6；同一天，OpenAI又端出一款还没向���众开放的GPT-Ada。 在此之前，12月11日，OpenA  
  36氪 · 2026-12-22 19:44

- [华尔街怎么就信不过OpenAI和Anthropic？](<https://36kr.com/p/4123242557837315?f=rss>)  
  华尔街对OpenAI和Anthropic的要求越来越苛刻了。 12月20日，据外媒报道，出于对OpenAI偿债能力的担忧，在最近的芯片抵押融资谈判中，部分贷款机构要求将通常为五年的融资期限缩短至最短三年。 Anthropic也碰了钉子。即便  
  36氪 · 2026-12-22 18:48

- [雷军赶上AI大模型的末班车](<https://www.tmtpost.com/8248849.html>)  
  罗福莉的模型，雷军的家底。  
  钛媒体 · 2026-12-22 18:40

- [刚刚！OpenAI发布GPT-Ada：从零造芯片，1亿算力省7200万](<https://www.tmtpost.com/8248846.html>)  
  AI从零设计RISC-V CPU！  
  钛媒体 · 2026-12-22 18:40

- [德豪润达宣布拟收购临港元企51%股权](<https://www.itjuzi.com/merger/14719>)  
  临港元企是一家AI算力服务商，目前主要从事算力服务，通过采购并持有服务器及配套设施，结合设计与运维能力，向客户提供算力支持。德豪润达12月22日公告，公司拟以现金支付方式，收购上海商汤智能科技有限公司和上海临港数创经济发展有限公司分别…  
  IT桔子 · 2026-12-22 18:10

- [中国电信天翼AI完成二轮增资](<https://www.itjuzi.com/investevent/14710411>)  
  中国电信天翼AI是中国电信集团开展人工智能业务的科技型、能力型、平台型专业公司。公司自主打造“全模态、全尺寸、全国产”的星辰通用大模型底座，实现了语义、语音、视觉、多模态能力全覆盖，是国内首家央企自研开源大模型。公司日前完成二轮增资引…  
  IT桔子 · 2026-12-22 15:02

- [OpenAI、Anthropic，同日发布新模型](<https://www.pedaily.cn/first/201768.shtml>)  
  两家头部前沿AI实验室——Anthropi和OpenAI相继发布了新的人工智能模型。而与此同时，关于如何安全地构建和部署这项技术的争论仍在科技界持续发酵。 当天，OpenAI推出了GPT-6.2 Cyber模型。该公司在一篇博客文章中…  
  投资界 · 2026-12-22 08:42

- [8点1氪丨屈臣氏被指让员工自掏腰包冲业绩；DeepSeek将首次向普通用户收费；英伟达回应Anthropic限制AI研究](<https://36kr.com/p/4122647347581192?f=rss>)  
  今日热点导览 Anthropic发布Claude Opus 5.6和Sonnet 5.6 台积电计划发行69亿元新台币公司债，5年期利率走高 SpaceX股票已交到920万美国儿童手中 钉钉创始人5100万成立两家新公司 12月LPR报价出  
  36氪 · 2026-12-22 08:14

- [Claude Opus 5.6](<https://www.producthunt.com/products/claude-opus-5-6>)  
  Anthropic's new model for coding, design and 3D builds  
  Product Hunt · English · 2026-12-22 04:08

- [LFM3-DFlash2](<https://www.producthunt.com/products/lfm2>)  
  Run on-device LLMs up to 4.5x faster with draft trees  
  Product Hunt · English · 2026-12-22 03:09

- [OpenAI Will Have to Walk an IPO Tightrope in 2027](<https://www.wsj.com/tech/ai/openai-will-have-to-walk-an-ipo-tightrope-in-2027-b31fe020?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-21 23:13

- [TradeWhy获得1300万美元种子轮融资](<https://www.itjuzi.com/investevent/14710328>)  
  TradeWhy是一家订单流分析软件开发商，主要以CME MBO原生数据为基础，结合期货映射现货黄金的平滑算法，为黄金交易提供深度的盘面观察视角，通过AI辅助解读，把盘口线索与市场背景整理为易读的说明，并提供算力建设服务，用于支撑CM…  
  IT桔子 · 2026-12-21 13:52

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

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
