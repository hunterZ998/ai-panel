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

- [具身智能，拐点将至](<https://www.tmtpost.com/8250984.html>)  
  随着 OpenAI 发布全新推理模型GPT-Ada以及Voyager预览计划，一套能够理解、感知、操控物理世界的 AI 大脑浮出水面。  
  钛媒体 · 2026-12-24 09:31

- [腾讯辟谣混元大规模裁员](<https://www.pedaily.cn/first/202153.shtml>)  
  近期社交媒体有消息流传，腾讯旗下核心大模型混元团队开启大裁员，裁员比例达40%以上。12月23日，知情人士向澎湃新闻记者表示，网传裁员40%的消息为“谣言”。据了解，混元此前确实进行了一轮组织架构调整，涉及部分员工岗位变化；同时团队持…  
  投资界 · 2026-12-24 08:55

- [Counterpoint：明年翻新内存手机出货将超 5000 万部，循环经济成 CES 2027 核心看点](<https://www.ithome.com/1/046/640.htm>)  
  IT之家 12 月 24 日消息，2026 年对消费电子行业而言充满不确定性，零部件价格持续上涨，AI 算力扩张也给自然资源带来越来越大的压力。这些压力直接传导到消费者购买决策的两个敏感维度：价格与环境影响。 二手与翻新设备正在成为应…  
  IT之家 · 2026-12-24 08:51

- [Edge AI Daily 早报（12月24日）](<https://www.tmtpost.com/8251138.html>)  
  OpenAI将GPT-6.3 Astra接入金融服务版ChatGPT并重构金融文档检索，单任务成本较Claude Fable 5.2低约七成；微软在Copilot全线引入Claude Opus 5.6与Sonnet 5.6；谷歌Dee…  
  钛媒体 · 2026-12-24 08:50

- [谷歌亲自复盘Gemini上桌之路：拿到大结果我们做对了什么？](<https://36kr.com/p/4125494039695877?f=rss>)  
  Gemini这场翻身仗，官方亲自下场复盘了。 「我们没有被外界的噪音牵着走，而是回归基本功，从头重建编程和Agent训练数据、后训练方案及评估管线。」 刚刚，谷歌官方博客发布了一篇题为《我们如何让Gemini重回前沿》的访谈。 受访者是已经  
  36氪 · 2026-12-24 08:47

- [Anthropic 内部智能体监管评估披露更多细节：85% 模拟违规操作未被自动拦截](<https://www.ithome.com/1/046/617.htm>)  
  IT之家 12 月 24 日消息，据 TechCrunch 当地时间 12 月 23 日报道，Anthropic 员工及两份最新独立研究报告披露，这家全球首家上市的前沿 AI 实验室，日常运转已高度依赖数以万计的 AI 智能体，而人类…  
  IT之家 · 2026-12-24 07:14

- [明年算力账单至少 900 亿美元，消息称 OpenAI 或被迫加快上市步伐](<https://www.ithome.com/1/046/613.htm>)  
  IT之家 12 月 24 日消息，OpenAI 正面临日益沉重的财务负担、营收增速放缓以及投资者要求日趋严格等多重压力，可能不得不加快首次公开募股（IPO）的步伐。 据 The Information 当地时间 12 月 23 日报道…  
  IT之家 · 2026-12-24 07:02

- [Anthropic Claude Opus 5.6 被曝大范围拒答科研问题，遭数学家集体吐槽](<https://www.ithome.com/1/046/602.htm>)  
  IT之家 12 月 23 日消息，据科技媒体 The Verge 今天报道，Anthropic 本周发布 Claude Opus 5.6 和 Claude Sonnet 5.6 模型。但数学家们开始集体吐槽新模型安全防护过严，以至于无…  
  IT之家 · 2026-12-23 23:45

- [无所不能的代码大模型会顺手吃掉机器人吗？206亿巨头PI联创泼冷水：只靠仿真和看视频，就像当年RLHF一样是死路](<https://36kr.com/p/4124745513636358?f=rss>)  
  语言和符号只是露在水面上的冰��一角——物理世界唯一的验证器，只有物理现实本身。 对谈：Dwarkesh Patel × Sergey Levine 点击上方蓝字关注「奇点折射」，与全球顶尖 AI 决策者同频。 通用大模型现在能一口气干完  
  36氪 · 2026-12-23 20:08

- [AI硬件窄门：只解决一件事，能养活一家AI硬件公司吗？](<https://36kr.com/p/4124688424114055?f=rss>)  
  过去两年，AI 硬件赛道最热闹的叙事始终围绕着“取代手机”展开。无数团队拿着大模型这把新锤子，急切地想在物理世界里钉出一座“下一代通用计算平台”。但现实很快给出了冷静的反馈：当产品脱离了真实的使用语境，仅仅为了塞进 AI 而创造一个全能却平  
  36氪 · 2026-12-23 20:03

- [AI芯片越强，供电技术越关键！首程控股布局算力背后的电源生意](<https://36kr.com/p/4121598849388551?f=rss>)  
  AI芯片的性能持续提升，但如何让高密度计算设备在有限空间内获得稳定供电，也成为不容忽视的工程问题。2026年10月，首程控股（0697.HK）旗下基金投资上海沛塬电子有限公司，布局人工智能及高性能计算系统的高功率密度集成电源模组领域。 算力  
  36氪 · 2026-12-23 19:19

- [AI算力竞赛中的隐形关键环节，首程控股为何投资一家精密玻璃元件企业？](<https://36kr.com/p/4121610711207938?f=rss>)  
  当市场聚焦高性能AI芯片及大模型时，高速光通信和光互连也在加速升级。2026年7月，首程控股（0697.HK）旗下基金投资深圳烁光精密科技有限公司，切入AI算力光互连产业链上游的精密制造环节。这家成立于2024年的企业，正在探索通过超快激光  
  36氪 · 2026-12-23 19:18

- [姚期智院士孵化，押注Chiplet芯粒技术！首程控股布局大模型推理算力](<https://36kr.com/p/4121613348655104?f=rss>)  
  人工智能产业的算力需求正在从模型训练延伸至大规模推理。越来越多AI产品进入工作和生活场景后，每一次模型调用都意味着计算资源的持续消耗。2026年，首程控股（0697.HK）参与北极雄芯新一轮融资，投资视角进一步延伸至国产大模型推理算力与Ch  
  36氪 · 2026-12-23 19:15

- [38分钟完成DeepSeek模型昇腾平台部署！首程控股投资国产算力的“效率引擎”](<https://36kr.com/p/4121619551358977?f=rss>)  
  国产AI芯片性能持续提升，但模型能否在不同计算平台上顺利运行，并充分发挥硬件能力，仍是产业化过程中绕不开的问题。2026年6月，首程控股（0697.HK）旗下基金投资智子芯元（深圳）科技有限责任公司，切入人工智能算法及高性能算子的自动化开发  
  36氪 · 2026-12-23 19:12

- [在乌兰察布，揭开中国大模型公司的算力版图](<https://36kr.com/p/4124681232257033?f=rss>)  
  文｜李炤锋 编辑 \| 张雨忻 “这几家客户里，最大的是字节。像我们这样的厂商，很多都靠字节养着。” 谈起国内哪家大模型公司对机房的需求最大，一家AI数据中心（AIDC）运营商的相关负责人陈岩（化名）这样说。在乌兰察布，除了字节，大量租用机房  
  36氪 · 2026-12-23 18:43

- [杨植麟和梁文锋，争当“闪电侠”](<https://www.tmtpost.com/8249698.html>)  
  月之暗面发布首款Flash模型，价格对齐DeepSeek V4.1 Flash  
  钛媒体 · 2026-12-23 17:08

- [淘肯智能宣布完成8000万元天使轮融资](<https://www.itjuzi.com/investevent/14710574>)  
  淘肯智能成立于2026年，是一家大模型推理服务公司，业务覆盖Token工厂等。公司日前宣布已于近期完成8000万元天使轮融资，投后估值1.28亿元。本轮融资由智谱、并行科技、趋境科技、共绩科技等共同参与。本轮资金将主要用于扩建Toke…  
  IT桔子 · 2026-12-23 15:28

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [Micro1收购All Hands](<https://www.itjuzi.com/merger/14729>)  
  All Hands是一家开源 AI 技术服务商，主推 OpenHands 自主软件开发智能体平台，项目前身为 OpenDevin。产品采用 MIT 开源许可，不绑定单一大模型，可在隔离沙箱中独立完成代码编写、测试、依赖管理、问题排查等…  
  IT桔子 · 2026-12-23 11:41

- [澜昆微电子获得新一轮数亿元Pre-A轮融资](<https://www.itjuzi.com/investevent/14710506>)  
  澜昆微电子是一家光互连企业。公司聚焦算力互连（scale-up）赛道，重点研发高带宽光接口（OIO）芯片及芯粒集成方案，产品同时覆盖NPO/CPO核心芯片和模块小型化方案。通过与国内头部计算、交换芯片和整机企业的合作，为大规模AI算力…  
  IT桔子 · 2026-12-23 10:04

- [vLLM 实现 GLM-5.4 Day-0 支持，754B MoE 循环解码器架构详解](<https://vllm.ai/blog/2026-12-23-glm54-day0>)  
  vLLM 宣布 Day-0 支持 Z.ai 新发布的多模态 MoE 模型 GLM-5.4，总参数 754B、每 token 激活约 32B，上下文 1M token。  
  vLLM 官方博客（RSS） · 2026-12-23 08:00

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [德豪润达宣布拟收购临港元企51%股权](<https://www.itjuzi.com/merger/14719>)  
  临港元企是一家AI算力服务商，目前主要从事算力服务，通过采购并持有服务器及配套设施，结合设计与运维能力，向客户提供算力支持。德豪润达12月22日公告，公司拟以现金支付方式，收购上海商汤智能科技有限公司和上海临港数创经济发展有限公司分别…  
  IT桔子 · 2026-12-22 18:10

- [vLLM 从第一天起支持 Meta 29.6B 多模态模型 Muse Glimmer 1.5](<https://vllm.ai/blog/2026-12-21-muse-glimmer-1-5>)  
  Meta 发布 29.6B 参数、1M token 上下文的多模态模型 Muse Glimmer 1.5，采用三滑窗层加一全局层重复 13 次的 52 层架构，以 Apache 2.0 提供 BF16、NVFP4 和 INT4 检查点。  
  vLLM 官方博客（RSS） · 2026-12-21 08:00

- [Vercel AI Gateway 上线 Anthropic Claude Opus 5.6 和 Claude Sonnet 5.6](<https://vercel.com/changelog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-on-ai-gateway>)  
  Anthropic 的 Claude Opus 5.6 和 Claude Sonnet 5.6 现已通过 Vercel AI Gateway 提供，按与 Opus 5.5 和 Sonnet 5.5 相同的每 token 定价计费，上线即支持 -batch 批处理。  
  Vercel AI 动态 · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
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

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [inclusionAI 发布 FineRich-27B 富文本图像理解模型](<https://huggingface.co/inclusionAI/finerich_27B>)  
  inclusionAI 在 Hugging Face 发布 FineRich-27B 视觉语言模型，可读取图表、表格、文档和网页中的细小文字，并定位支撑答案的区域。模型基于 HTML 合成数据训练，配套 FRBench 评测集含 2,190 个样本，覆盖 6 种图像类型、5 类任务和 3 个细节层级；同系列还有 FineRich-4B 与 FineRich-8B。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-17 13:59

- [蚂蚁 inclusionAI 发布 FineRich-8B 富文本图像理解模型](<https://huggingface.co/inclusionAI/finerich_8B>)  
  蚂蚁 inclusionAI 在 Hugging Face 发布 FineRich-8B 视觉语言模型，可读取图表、表格、文档和网页等富文本图像，并定位支撑答案的文本区域。该模型基于 HTML 合成数据训练，配套 FRBench 基准含 2,190 个样例，覆盖 6 种图像类型、5 类任务和 3 个细节层级。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-17 13:59

- [inclusionAI 发布 FineRich-4B 富文本图像视觉语言模型](<https://huggingface.co/inclusionAI/finerich_4B>)  
  inclusionAI 在 Hugging Face 发布 FineRich-4B，一款面向文档、图表、表格、幻灯片和网页等富文本图像的视觉语言模型，可读取图表小标签、定位支撑答案的行并重建表格。模型采用 HTML 合成数据与两阶段训练，配套 FRBench 基准含 2,190 个样本，覆盖 6 种图像类型、5 项任务和 3 个细节层级共 90 种组合。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-17 13:59

- [阿里 HappyWan 视频模型上线 4K 与 4K HDR 模式](<https://www.ithome.com/1/043/324.htm>)  
  阿里巴巴新一代视频大模型 HappyWan 上线 4K 与 4K HDR 模式，支持原生 UHD 和 DCI 4K 直出，鲸锐 AI 平台同步联合首发接入。4K 模式采用 4:4:4 色度采样与 10-bit 色深，4K HDR 进一步拓宽明暗与色彩范围，面向影视与品牌广告场景。  
  IT之家·人工智能 · 2026-12-17 11:39

- [GPT-6.3 Astra 的 20 种玩法整理：从 3D 建模到听声辨物](<https://mp.weixin.qq.com/s/VK7h4k-mO3H8vQXetblctQ>)  
  文章整理了 GPT-6.3 Astra 走红后的 20 类玩法，涵盖 3D 场景重建、纯代码游戏、动捕、体育战术解说、听异响修车、静音敲笔猜歌、白墙反光猜电影、碎纸机残片还原与 16KiB 手写机器码等，并附上多段原版提示词。作者也指出模型“初版封神、二改发疯”的改稿问题，以及持久模式综合分仅比普通高档位多 1 分、账单却翻 3 倍。  
  公众号：卡尔的AI沃茨 · 2026-12-17 10:35

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
