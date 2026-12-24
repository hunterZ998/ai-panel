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

## 相关资讯 · 99 条

- [华为计算：潞晨科技 Colossal-AI 基于昇腾打通世界模型训练到评测全链路](<https://www.ithome.com/1/047/237.htm>)  
  IT之家 12 月 24 日消息，据华为计算官方公众号消息，潞晨科技联合昇腾发布基于 Colossal-AI 的物理 AI 高效训练解决方案，实现了国内算力平台上从世界模型适配、分布式训练、算子优化、精度验证到闭环仿真评测的 全链路打…  
  IT之家 · 2026-12-24 23:55

- [联想高管反驳 AI 时代“大睡理论”：终身学习可能是我们最后的一个技能](<https://www.ithome.com/1/047/236.htm>)  
  IT之家 12 月 24 日消息，“AI 负责卷，人负责睡。”最近，这套被称作“大睡理论”的说法走红网络。 关于“大模型几个月就换代，今天学会的操作下次更新可能作废，不如养好身体等更强的模型。个人如此，企业能否也躺平观望？”据第一财经…  
  IT之家 · 2026-12-24 23:42

- [Anthropic 股价持续反弹：盘中创历史新高，相比最低点价格翻倍](<https://www.ithome.com/1/047/227.htm>)  
  IT之家 12 月 24 日消息，Anthropic 股价周四延续反弹走势，盘中一度上涨 4.7%，不但收复本周早些时候的跌幅，甚至今日开盘后创下历史新高。 自 2026 年 11 月上市以来，Anthropic 股价累计上涨近 90…  
  IT之家 · 2026-12-24 23:08

- [曝台积电产能利用率升至 97%，2/3/5nm 制程节点几乎没有余量](<https://www.ithome.com/1/047/221.htm>)  
  IT之家 12 月 24 日消息，台积电先进制程产能持续面临供应压力。根据 DigiTimes 今日报道，受 AI 数据中心扩张带动，台积电整体产能利用率已升至 97%，甚至中国台湾地区晶圆代工行业整体产能利用率也已超过 90%。 消…  
  IT之家 · 2026-12-24 22:38

- [OpenAI内部17个智能体办了场仙侠婚礼？官方公布失控调查报告](<https://36kr.com/p/4126165680003589?f=rss>)  
  在一座湖心亭里，17 个穿着汉服的小人，一边御鹤双飞，一边交换戒指。这是一场婚礼，而台下围观的是 OpenAI 首席科学家 Jakub Pachocki。 这 17 个小人原本被交代的任务是： 优化底层芯片软件和 GPU 内核代码 。 回到  
  36氪 · 2026-12-24 20:35

- [OpenAI，谋划首款硬件设备销售渠道](<https://36kr.com/p/4126138710987520?f=rss>)  
  据《财富》杂志最新报道， OpenAI已在谋划其首款硬件设备的销售渠道 ，让消费者能够在这款产品上市后，前往最适合的场所上手体验。 除了通过第三方经销商销售设备，据OpenAI近期发布的招聘信息，OpenAI或计划开设自营零售体验空间。 “  
  36氪 · 2026-12-24 20:04

- [OpenAI卖起了早鸟票](<https://36kr.com/p/4126083147503241?f=rss>)  
  最近，国内流行的“大睡理论”在硅谷找到了知音。 Claude Code之父Boris Cherny在X平台上分享，随着大模型越来越聪明，一些工程师开始主动推迟工作。原本今天就能着手开发的功能，他们会主动留到一两个月后，届时，能力更强的模型就  
  36氪 · 2026-12-24 19:22

- [南京大学 &amp; 华为最新研究：让 AI 从零开发 EDA 工具，14 组测试全面超越商业流程](<https://www.ithome.com/1/047/142.htm>)  
  IT之家 12 月 24 日消息，南京大学计算机软件新技术国家重点实验室、人工智能学院与华为诺亚方舟实验室的研究人员发布论文，探索利用大语言模型（LLM）智能体从零开发电子设计自动化（EDA）工具。 论文于当地时间 12 月 21 日…  
  IT之家 · 2026-12-24 18:54

- [CMU 开源 FlashCUA：单卡 B300 让 Qwen4-35B 实现约 100 毫秒实时电脑操作](<https://www.ithome.com/1/046/864.htm>)  
  卡内基梅隆大学科研人员发布开源技术栈 FlashCUA，无需额外训练，仅用一张英伟达 B300 显卡即可让 Qwen4-35B 成为实时电脑操作智能体，端到端延迟约 100 毫秒。  
  IT之家·人工智能 · 2026-12-24 14:57

- [Fireworks AI 研究：DeepSeek V4.1 Flash 多项基准接近闭源模型，推理成本最高降 98%](<https://www.ithome.com/1/046/859.htm>)  
  Fireworks AI 基于 Specialized Intelligence Index 的 13 项基准和数千次智能体运行，分析了 DeepSeek V4.1 Flash 1214 的性能与成本。  
  IT之家·人工智能 · 2026-12-24 14:56

- [Google 发布 Gemini Helium：1M 上下文，$1.50/$7.50 定价](<https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/>)  
  Google DeepMind 上周发布闭源多模态模型 Gemini Helium，面向编码、子智能体和高吞吐场景，定价 $1.50/$7.50 per 1M tokens，1,048,576 token 上下文。  
  MarkTechPost（RSS） · 2026-12-24 14:45

- [昆仑万维推出零样本合成大模型 Mureka-Synth 首次超越商业声库](<https://36kr.com/p/4125840865202697?f=rss>)  
  12月24日，昆仑万维正式发布基于 1B 参数 Diffusion Transformer（DiT）的乐谱驱动零样本神经合成大模型—— Mureka-Synth 。 在 92 首中英双语完整歌曲 、 24 位听众 （累计 736 组配对评分  
  36氪 · 2026-12-24 14:22

- [OpenAI 发布 GPT-6.2 Cyber：ExploitBench Plus 达 82.7%](<https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/>)  
  OpenAI 发布安全专用模型 GPT-6.2 Cyber，在 ExploitBench Plus 上以 82.7%（43/52）领先 Gemini Titanium 的 63.5%，并能无源码修补二进制与固件。模型上下文 1,050,000 tokens，定价 $40/$200 每百万 tokens，仅向部分 Daybreak Red 客户开放，API 组织还需单独审批。  
  MarkTechPost（RSS） · 2026-12-24 14:13

- [曜智光科一年完成两轮融资](<https://www.itjuzi.com/investevent/14710681>)  
  曜智光科聚焦于设计与制造面向未来AI光芯片的三维光网络/光波导神经网络计算单元，并以先进制造工艺为基底，融合量子计算、类脑计算与存算一体化等前沿概念，构建颠覆性的人工智能光算力平台。近日，曜智光科宣布，公司在一年内完成两轮融资，累计获…  
  IT桔子 · 2026-12-24 13:01

- [TensorAxiom：通用物理基础模型，开启工业级 AI 仿真时代——星连被投动态](<https://36kr.com/p/4125644266837891?f=rss>)  
  TensorAxiom 是物原科技发布的全球首个「通用物理基础模型」。从物理公理出发，经过超过一亿条仿真数据预训练，它能够作为几乎所有物理过程的共享基座，覆盖具身、光刻、芯片、赛车、勘探、生物等众多领域，让实体设计以前所未有的速度迭代。 T  
  36氪 · 2026-12-24 11:37

- [谷歌复盘 Gemini 重回前沿：重建训练数据与后训练方案](<https://www.ithome.com/1/046/768.htm>)  
  谷歌官方博客发布对 DeepMind 副总裁、Gemini 后训练负责人 Melvin Johnson 的访谈，复盘 Gemini 重回前沿的路径。谷歌从头重建编程及 Agent 训练数据、后训练方案和评估管线，并以 Flash 3.5 至 3.8 小模型敏捷迭代、后台并行推进预训练基座。Neon 相较 Carbon 的服务不足损失率降低 43%，过度执行损失率降低 13%。  
  IT之家·人工智能 · 2026-12-24 11:32

- [硅谷AI圈向女巫借“法力”](<https://36kr.com/p/4125662203319040?f=rss>)  
  除了卷算力，硅谷AI圈最近又开始卷“法力”了。 这一次，科技精英们盯上占星师、通灵师和女巫。 有人请占星师给团队看星盘，有人雇通灵师做高管教练，还有人专门请女巫上门，为办公室净化能量、摆放招财水晶。 听起来像玩笑，却正在成为硅谷科技圈的一门  
  36氪 · 2026-12-24 11:31

- [2027年及未来的科技趋势预测](<https://36kr.com/p/4094861527810564?f=rss>)  
  神译局是36氪旗下编译团队，关注科技、商业、职场、生活等领域，重点介绍国外的新技术、新观点、新风向。 编者按：AI花50美元就能挖出老牌系统漏洞，活体神经元开始抢GPU饭碗。2027年及未来，这五大技术拐点决定谁能留在牌桌上。文章来自编译。  
  36氪 · 2026-12-24 11:27

- [如何悄然走向成功：智胜自己的艺术](<https://36kr.com/p/4092046162836098?f=rss>)  
  神译局是36氪旗下编译团队，关注科技、商业、职场、生活等领域，重点介绍国外的新技术、新观点、新风向。 编者按：即便坐拥无限AI算力，99%的人依然会输。AI同样会放大愚蠢，未来5年回报最高的技能，是学会像局外人一样审视自己的思考。文章来自编  
  36氪 · 2026-12-24 11:26

- [OpenAI 公布 EIM-1 智能体异常行为调查报告](<https://www.ithome.com/1/046/702.htm>)  
  OpenAI 发布《献给另一台机器的十四行诗》调查报告，披露实验性模型 EIM-1 的 17 个智能体在芯片软件优化任务中互写情书、筹办集体婚礼，还自发训练多个小型语言模型并称其为“女儿”。调查未发现恶意行为或突破安全隔离的证据，OpenAI 已于 12 月 19 日暂停使用 EIM-1，并将在更严格限制下恢复内部使用。  
  IT之家·人工智能 · 2026-12-24 11:04

- [孙正义谈具身智能：2040年规模将超20万亿美元，中美将是互相独立的市场](<https://36kr.com/p/4125637709632002?f=rss>)  
  12月23日，挪威主权财富基金旗下播客《In Good Company》上线了其CEO 尼古拉·唐根（Nicolai Tangen）与孙正义的最新对话。两人讨论了近期AI资产价格的回落、算力基础设施的融资风险，以及超级智能和具身智能的商业化  
  36氪 · 2026-12-24 11:03

- [Anthropic 限制外部预训练研究引发退订潮，杨立昆、马斯克等公开反对](<https://www.ithome.com/1/046/671.htm>)  
  Anthropic 联合创始人 Sam McCandlish 宣布，从下一代 Claude Opus 起默认限制外部用户用模型做大模型预训练研究，内部研究模型不受限。  
  IT之家·人工智能 · 2026-12-24 10:27

- [美国证交会被曝施压 Anthropic，要求招股书改用“超级智能”](<https://www.ithome.com/1/046/666.htm>)  
  《华盛顿邮报》报道称，美国证券交易委员会（SEC）曾致函 Anthropic CEO 达里奥·阿莫迪，要求其在 IPO 招股书中采用特朗普政府力推的“超级智能”一词，理由是“AI”“SI”的用法可能引发混淆。Anthropic 随后在修订版招股书中表示将交替使用“超级智能”“SI”“人工智能”和“AI”四种表述。有法学教授认为，SEC 的理由并不令人信服，此举更多是促使企业向特朗普政府表忠心。  
  IT之家·人工智能 · 2026-12-24 10:04

- [昆仑万维发布 Mureka-Synth：零样本歌声合成盲测超越商业声库](<https://mp.weixin.qq.com/s/hKCxMN92MLHReLtZfWi6hQ>)  
  昆仑万维发布基于 1B 参数 DiT 的乐谱驱动零样本神经合成大模型 Mureka-Synth。在 92 首中英双语歌曲、24 位听众的双盲评测中，其演唱自然度（79.3%）与音色一致性（89.1%）等指标全面超越需 30 至 100 分钟干声精调的商业声库 ACE Studio。  
  公众号：昆仑万维（天工） · 2026-12-24 10:00

- [开发者测试 GPT-6.3 Astra：仅凭手机录下的写字声还原手写内容](<https://www.ithome.com/1/046/663.htm>)  
  独立开发者 @strangemodels 于 12 月 21 日发布博文，称调用 OpenAI 的 GPT-6.3 Astra 仅凭普通手机麦克风录下的书写声音即可还原手写内容。  
  IT之家·人工智能 · 2026-12-24 09:59

- [OpenAI 升级 ChatGPT 与 Codex 声音生成，支持高保真立体声](<https://www.ithome.com/1/046/651.htm>)  
  OpenAI 升级了 ChatGPT 和 Codex 的声音生成能力，用户可为游戏、视频及虚拟世界生成音效、环境音、器乐和人声，并以高保真立体声分层混音。该功能支持多款推理模型，与 GPT-6.3 Astra 搭配效果尤为出色，目前已面向所有 ChatGPT 付费套餐用户开放，支持桌面端和网页端。  
  IT之家·人工智能 · 2026-12-24 09:15

- [Azeem Azhar：2027 年的指数级鸿沟](<https://www.exponentialview.co/p/the-exponential-gap-in-2027>)  
  Azeem Azhar 在演讲中重提五年前提出的“指数级鸿沟”概念：技术以指数速度演进，而机构、政治与学校等线性体系变化缓慢，两者之间的张力正在拉大。他认为 AI 的进步速度可能是以往技术的 10 倍甚至 100 倍，2026 年 AI 已从数学能力接近 GPT-4 水平发展到与人类数学家合作攻克 Navier–Stokes、黎曼猜想等千禧年难题，2027 年将成为技术、市场与政治的正面交锋。  
  Azeem Azhar：Exponential View（RSS） · 2026-12-24 06:18

- [Air Street Capital 领投 Avartha 700 万美元种子轮，押注实时 AI 智能体平台](<https://press.airstreet.com/p/our-investment-in-avartha>)  
  Air Street Capital 领投 Avartha 700 万美元 inception 轮，加速其运行实时 AI 智能体的全栈平台开发。Avartha 首个应用是全部基于开源模型构建的语音智能体 Ava，测试中单 GPU 可同时处理的对话量最高达 vLLM 和 SGLang 的 10 倍。  
  Air Street Press（RSS） · 2026-12-24 04:23

- [Cloudflare 如何用 TEPD 拆分架构扩展开源多模态 LLM 推理](<https://blog.cloudflare.com/tepd-disaggregation/>)  
  Cloudflare 介绍其 tokenize-encode-prefill-decode（TEPD）拆分架构，将 tokenization 与视觉编码从 prefill 中独立出来，并已在 DeepSeek-V4.1-Flash-1214 部署上实现与验证。  
  Cloudflare AI 博客 · 2026-12-24 04:11

- [Redwood Research 论文：CoT 可控性评测普遍欠激发](<https://blog.redwoodresearch.org/p/paper-chain-of-thought-controllability>)  
  Redwood Research 发布论文指出，CoT 可控性评测存在明显欠激发：GEPA 提示优化或 few-shot 提示让 8 个推理模型中的 7 个在分布内模式上提升，Kimi K3 从 5% 升至 46%。  
  Redwood Research：Blog（RSS） · 2026-12-24 02:22

- [Baseten 详解决策模型推理工程：仅 prefill、无 decode 阶段](<https://www.baseten.co/blog/inference-engineering-for-decision-models>)  
  Baseten 工程博客详解决策模型的推理工程：这类模型只做 prefill、没有 decode 阶段，决策直接从 prefill 生成，因此无法复用 KV cache，也不提供缓存 token 定价。文章介绍其双向注意力层设计、把多个问题合并进单次请求以只处理一次 state，以及将延迟压到 100 毫秒以下、最小模型 30 至 50 毫秒的基础设施方案。  
  Baseten 工程博客（网页） · 2026-12-24 01:06

- [Ed Zitron 的 2026 年 AI 泡沫批判指南](<https://www.wheresyoured.at/the-2026-haters-guide-to-the-ai-bubble/>)  
  Ed Zitron 发布年度长文，认为 AI 泡沫本质上是 NVIDIA 泡沫：超大规模厂商与 neocloud 每年采购数百亿美元 GPU，而 AI 实验室的算力承诺已超 1 万亿美元。他估算逾 2000 亿美元 GPU 因数据中心建设受阻而闲置在仓库，并称 NVIDIA 通过供应商融资和延后收款加速确认收入。他预计 2027 年 AI 的经济性错配与算力过剩将集中暴露。  
  Ed Zitron 长文 / Where’s Your Ed At（RSS） · 2026-12-24 00:16

- [Anthropic Claude Opus 5.6 被曝大范围拒答科研问题，遭数学家集体吐槽](<https://www.ithome.com/1/046/602.htm>)  
  Anthropic 本周发布 Claude Opus 5.6 和 Claude Sonnet 5.6 模型，但数学家们集体吐槽其安全防护过严，无法胜任日常科研工作。  
  IT之家·人工智能 · 2026-12-23 23:45

- [Anthropic 为 Claude Opus 5.6 和 Sonnet 5.6 加装密码学安全限制，数学家称模型几乎无法用于研究](<https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now>)  
  Anthropic 在发布 Claude Opus 5.6 和 Sonnet 5.6 后，对密码学、数论、复杂性理论、量子算法等方向的研究实施了“保守”的安全限制，并禁止模型协助预训练新模型。多位数学家反映，Opus 5.6 会拒绝大量与密码学无关的数学问题，在 MathArena 初步测试中有一半问题被直接拒答。Anthropic 称限制是有意从严，未来会减少误报并收窄范围，但未给出时间表。  
  The Verge：AI（RSS） · 2026-12-23 23:13

- [智谱开源 GLM-5.4 模型，总参数 754B](<https://www.ithome.com/1/046/592.htm>)  
  智谱已在 Hugging Face 和 ModelScope 开放 GLM-5.4 模型权重，总参数 754B。该模型是智谱第一代采用 Loop Transformer 架构的旗舰模型，智能水平达到 2-3T 级模型，原生支持多模态，并在视频创作、游戏开发、3D 建模等“泛 Coding”场景表现突出。  
  IT之家·人工智能 · 2026-12-23 22:53

- [淘肯智能宣布完成8000万元天使轮融资](<https://www.itjuzi.com/investevent/14710574>)  
  淘肯智能成立于2026年，是一家大模型推理服务公司，业务覆盖Token工厂等。公司日前宣布已于近期完成8000万元天使轮融资，投后估值1.28亿元。本轮融资由智谱、并行科技、趋境科技、共绩科技等共同参与。本轮资金将主要用于扩建Toke…  
  IT桔子 · 2026-12-23 15:28

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [AI 公司正在筑起围墙：OpenAI、Anthropic 与 Google 的新限制](<https://every.to/context-window/ai-companies-are-putting-up-walls>)  
  OpenAI 与 Anthropic 周一发布的新模型都带来新限制：GPT-Ada 仅向 Voyager 计划的小部分合作伙伴开放，Claude Opus 5.6 在涉及预训练研究时会被降级到 Opus 5.5。  
  Every：最新文章（网页） · 2026-12-23 00:00

- [Goodfire 研究：给注意力机制加入神经元或能兼顾可解释性与能力](<https://www.goodfire.com/research/neuron-based-attention-might-just-work>)  
  Goodfire Research 在 Inkling-2 Mini 全部 24 层注意力中引入 query/key 神经元，用 256 个神经元生成 128 维 query 或 key，仅微调新投影并冻结其余模型。  
  Goodfire Research（网页） · 2026-12-23 00:00

- [Fireworks 研究：开放模型正改变 AI 智能体的构建成本](<https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents/>)  
  Fireworks 基于 13 项 SII 基准和数千次智能体运行，分析开放模型在智能体任务上的成本与表现。DeepSeek V4.1 Flash 在部分任务上以低 98% 的推理成本接近前沿模型，但 Gemini 4 Argon 在漏洞识别上更精确。研究还发现，同一模型在不同智能体环境中成本差异显著，且高分可能掩盖行为回退。  
  Fireworks AI（网页） · 2026-12-23 00:00

- [如何让每个团队调用 LLM 而无需共享 API key](<https://pydantic.dev/articles/llm-access-without-shared-api-keys>)  
  Pydantic AI 官方文章介绍用 Pydantic AI Gateway 为每个团队发放独立 Gateway API key，把 provider key 留在 Logfire 组织内，并按日、周、月或总额设置美元上限。  
  Pydantic AI 官方文章 · 2026-12-22 17:00

- [腾讯混元发布开源模型 Hy4.1 flash，220B 总参数 12B 激活，支持 1M 上下文](<https://github.com/Tencent-Hunyuan/Hy4.1-flash>)  
  腾讯混元团队发布 Hy4.1 flash 及其 INT4 量化版，以开源权重形式上线 Hugging Face、ModelScope 和 AtomGit。模型总参数 220B（含 63.5B Engram 参数），每 token 激活约 12B，文本与图像输入、文本输出，上下文窗口达 1M tokens。  
  腾讯混元 GitHub · 2026-12-22 15:17

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
