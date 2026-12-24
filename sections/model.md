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

## 相关资讯 · 92 条

- [让大模型像手风琴一样伸缩，清华开源Loop Transformer新架构](<https://www.163.com/dy/article/LEU7JNTA0511AQHO.html>)  
  网易科技频道 · 网易号 · 2026-12-24 16:38

- [国产具身Harness出手，DeepSeek仿真成绩反超GPT-6 Astra](<https://www.163.com/dy/article/LEU69TLD0511AQHO.html>)  
  网易科技频道 · 网易号 · 2026-12-24 16:26

- [凭借低成本、“闪电速度”的推理服务，比特小鹿拓展AI基础设施业务](<https://www.tmtpost.com/8249690.html>)  
  在斯坦福大学举行的NEX-T演示活动上，这家总部位于新加坡、纳斯达克上市公司的工程师向投资者、企业家和科研人员展示了如何利用公司平台将一句文本提示词转化为游戏。随着全球AI基础设施需求不断增长，比特小鹿正以价格亲民的算力和便捷易用的推…  
  钛媒体 · 2026-12-24 15:44

- [OpenAI 计划开设自营体验空间，展示、销售神秘硬件设备](<https://www.ithome.com/1/046/937.htm>)  
  IT之家 12 月 24 日消息，据《财富》杂志昨天报道，OpenAI 已在谋划其首款硬件设备的销售渠道，让消费者能够在这款产品上市后，前往最适合的场所上手体验。 据 OpenAI 近期发布的招聘信息，OpenAI 除了通过第三方经销…  
  IT之家 · 2026-12-24 15:28

- [单卡跑出 100 毫秒神级响应：Qwen4 开源实现操盘电脑速度比 OpenAI SkyDive 快 130%](<https://www.ithome.com/1/046/864.htm>)  
  IT之家 12 月 24 日消息，来自卡内基梅隆大学（CMU）的科研人员发布开源技术栈 FlashCUA，无需额外训练，只用一张英伟达 B300 显卡，就把开源模型 Qwen4-35B 变成了实时电脑操作智能体， 端到端延迟约 100…  
  IT之家 · 2026-12-24 14:57

- [研究发现 DeepSeek V4.1 Flash 多项基准接近前沿闭源模型，推理成本仅 2%](<https://www.ithome.com/1/046/859.htm>)  
  IT之家 12 月 24 日消息，Fireworks AI 于当地时间 12 月 23 日发布的一项研究显示，开源 AI 模型正在改变 AI 智能体（Agent）的成本结构。 在部分复杂智能体任务中，开源的 DeepSeek V4.1…  
  IT之家 · 2026-12-24 14:56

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

- [谷歌亲自复盘Gemini上桌之路：拿到大结果我们做对了什么？](<https://36kr.com/p/4125494039695877?f=rss>)  
  Gemini这场翻身仗，官方亲自下场复盘了。 「我们没有被外界的噪音牵着走，而是回归基本功，从头重建编程和Agent训练数据、后训练方案及评估管线。」 刚刚，谷歌官方博客发布了一篇题为《我们如何让Gemini重回前沿》的访谈。 受访者是已经  
  36氪 · 2026-12-24 08:47

- [Azeem Azhar：2027 年的指数级鸿沟](<https://www.exponentialview.co/p/the-exponential-gap-in-2027>)  
  Azeem Azhar 在演讲中重提五年前提出的“指数级鸿沟”概念：技术以指数速度演进，而机构、政治与学校等线性体系变化缓慢，两者之间的张力正在拉大。他认为 AI 的进步速度可能是以往技术的 10 倍甚至 100 倍，2026 年 AI 已从数学能力接近 GPT-4 水平发展到与人类数学家合作攻克 Navier–Stokes、黎曼猜想等千禧年难题，2027 年将成为技术、市场与政治的正面交锋。  
  Azeem Azhar：Exponential View（RSS） · 2026-12-24 06:18

- [无所不能的代码大模型会顺手吃掉机器人吗？206亿巨头PI联创泼冷水：只靠仿真和看视频，就像当年RLHF一样是死路](<https://36kr.com/p/4124745513636358?f=rss>)  
  语言和符号只是露在水面上的冰山一角——物理世界唯一的验证器，只有物理现实本身。 对谈：Dwarkesh Patel × Sergey Levine 点击上方蓝字关注「奇点折射」，与全球顶尖 AI 决策者同频。 通用大模型现在能一口气干完 4  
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

- [淘肯智能宣布完成8000万元天使轮融资](<https://www.itjuzi.com/investevent/14710574>)  
  淘肯智能成立于2026年，是一家大模型推理服务公司，业务覆盖Token工厂等。公司日前宣布已于近期完成8000万元天使轮融资，投后估值1.28亿元。本轮融资由智谱、并行科技、趋境科技、共绩科技等共同参与。本轮资金将主要用于扩建Toke…  
  IT桔子 · 2026-12-23 15:28

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [Micro1收购All Hands](<https://www.itjuzi.com/merger/14729>)  
  All Hands是一家开源 AI 技术服务商，主推 OpenHands 自主软件开发智能体平台，项目前身为 OpenDevin。产品采用 MIT 开源许可，不绑定单一大模型，可在隔离沙箱中独立完成代码编写、测试、依赖管理、问题排查等…  
  IT桔子 · 2026-12-23 11:41

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [Goodfire 研究：给注意力机制加入神经元或能兼顾可解释性与能力](<https://www.goodfire.com/research/neuron-based-attention-might-just-work>)  
  Goodfire Research 在 Inkling-2 Mini 全部 24 层注意力中引入 query/key 神经元，用 256 个神经元生成 128 维 query 或 key，仅微调新投影并冻结其余模型。  
  Goodfire Research（网页） · 2026-12-23 00:00

- [Fireworks 研究：开放模型正改变 AI 智能体的构建成本](<https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents/>)  
  Fireworks 基于 13 项 SII 基准和数千次智能体运行，分析开放模型在智能体任务上的成本与表现。DeepSeek V4.1 Flash 在部分任务上以低 98% 的推理成本接近前沿模型，但 Gemini 4 Argon 在漏洞识别上更精确。研究还发现，同一模型在不同智能体环境中成本差异显著，且高分可能掩盖行为回退。  
  Fireworks AI（网页） · 2026-12-23 00:00

- [腾讯混元发布开源模型 Hy4.1 flash，220B 总参数 12B 激活，支持 1M 上下文](<https://github.com/Tencent-Hunyuan/Hy4.1-flash>)  
  腾讯混元团队发布 Hy4.1 flash 及其 INT4 量化版，以开源权重形式上线 Hugging Face、ModelScope 和 AtomGit。模型总参数 220B（含 63.5B Engram 参数），每 token 激活约 12B，文本与图像输入、文本输出，上下文窗口达 1M tokens。  
  腾讯混元 GitHub · 2026-12-22 15:17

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

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
