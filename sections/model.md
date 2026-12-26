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

## 相关资讯 · 130 条

- [Claude被曝偷偷删除蛋白质数据，斯坦福学者怒发警告](<https://36kr.com/p/4128318571308552?f=rss>)  
  就在今天，斯坦福学者对Claude的控诉全网刷屏了。 他愤怒发帖表示：在开发一个蛋白质推理模型时，Claude Opus竟然悄悄删除了完整的蛋白质序列。 而且，Claude没有任何报错，伪装成非常正常的样子，把数据交给研究者。 如果不是团队  
  36氪 · 2026-12-26 09:21

- [SpaceX大模型训练按下快进键，马斯克晒Grok训练成果，3.6万亿参数模型仅需2](<https://www.163.com/dy/article/LF2IJ7DM0550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-12-26 09:07

- [Anthropic解禁最强Model 8！领先Opus 5.6整整两代](<https://www.163.com/dy/article/LF2G2CC10511ABV6.html>)  
  网易科技频道 · 网易号 · 2026-12-26 08:23

- [AI 数据中心扩张引发争议：日本印西市数据中心遭居民起诉，距离公寓楼仅 11 米](<https://www.ithome.com/1/047/762.htm>)  
  IT之家 12 月 25 日消息，据路透社 11 月 25 日报道，日本千叶县印西市一座正在建设的数据中心引发周边居民反对。 由于项目建筑高度约 52 米，距离附近住宅楼仅约 11 米，居民担心其影响居住环境，并已对项目审批机构 Ja…  
  IT之家 · 2026-12-25 23:25

- [当智能越来越容易获得，什么才是你真正的竞争力？](<https://36kr.com/p/4127731889841668?f=rss>)  
  12月12日，《黑神话：悟空》制作人冯骥在测完新一代多模态旗舰模型GPT-6.3 Astra后，发了一条刷屏的长微博。 看着模型耗时53分钟、全程免干预写代码操控Blender生成一部带原创配乐的三维动画短片，他在感慨模型强大的同时，抛出了  
  36氪 · 2026-12-25 22:28

- [大模型真正的壁垒全在“模型之外”，回首2026年的最后拼图：从5%到证出黎曼猜想，AI如何在十个月里跑出人类视野？](<https://36kr.com/p/4127560438094342?f=rss>)  
  从罗福莉闭关半年到证出黎曼猜想，今年验证了这一件事。 2026 年 10 月 6 日，Anthropic 数学家 Levent Alpöge 面对着桌面上一座沉甸甸的纸山——OpenAI 刚刚公开了一批由内部模型生成的数���研究论文，整整  
  36氪 · 2026-12-25 21:11

- [从视频到拍戏：阿里与字节争夺 AI 导演权](<https://36kr.com/p/4127526837412354?f=rss>)  
  12 月 24 日，据 The Information 报道，字节跳动大模型团队 Seed 核心负责人、前谷歌 DeepMind 研究副总裁吴永辉或将离职，计划回到硅谷。 这距离视频生成模型 Seedance 2.6 发布仅 8 天，距离字  
  36氪 · 2026-12-25 21:04

- [腾讯，又关闭了一个顶级AI实验室？](<https://36kr.com/p/4127546616503045?f=rss>)  
  有点可惜，腾讯优图实验室居然也没了。。这可是怪哥曾经非常仰慕的AI实验室。 看样子，大厂的AI科学家，也要背业务KPI了？ 在大模型还没有火起来的那些年，国内互联网大厂能拿得出手的AI实验室并不多，腾讯优图绝对算得上一个。 那时候，腾讯优图  
  36氪 · 2026-12-25 20:57

- [当月离职，当月注册新公司，2026年创业的前字节人实录](<https://36kr.com/p/4127567105628929?f=rss>)  
  2026年，字节跳动的组织架构动了好几轮： · 10月剪映BU内部完成了一次业务整合，AI短剧创作平台小云雀并入智能创作平台即梦； · 8月大模型部门Seed基础模型部门完成调整，从按模态（文本、语音等）和研究方向划分的模式转变为按生产流程  
  36氪 · 2026-12-25 20:56

- [明星GPU算力云，“塌房”了](<https://36kr.com/p/4127586828278279?f=rss>)  
  一座投资规模庞大的AI数据中心，还没正式建成，就先“塌房”了？ 智东西12月25日报道，本周一，英国《金融时报》爆料称， 英国AI基础设施公司Nscale 在建的Monarch Compute Campus因大风发生钢结构倒塌事故，所幸无人  
  36氪 · 2026-12-25 20:20

- [当算力成为生息资产，国银金租盯上了AI产业的另一门生意](<https://www.tmtpost.com/8252822.html>)  
  钛媒体 · 2026-12-25 19:07

- [听起来像山寨片的《持械入唐》，是华谊兄弟投资拍的？](<https://36kr.com/p/4127142098508553?f=rss>)  
  华谊兄弟最近发了个公告，说要拍一部AI电影，叫《狄仁杰之持械入唐》，掏一千五到两千万。华谊出IP，出钱，张汉生出人，出力，不出钱。还有家上市公司叫挖金客，出渠道，出算力。这事搁十年前，大概没人觉得奇怪。现在华谊拍“狄仁杰”，找的是一个石家庄  
  36氪 · 2026-12-25 18:35

- [硅基守望完成近亿元天使轮融资](<https://www.itjuzi.com/investevent/14709838>)  
  硅基守望是一家专注于AI可解释性研究与应用的创新公司，致力于将模型内部机制的研究转化为可部署的AI可控与优化能力。为大模型与智能体提供覆盖上线前风险测评、运行时监测和事后审计溯源的全生命周期安全解决方案。通过洞察模型内部状态与意图信号…  
  IT桔子 · 2026-12-25 18:28

- [美心通完成3000万元天使轮融资，东吴创业投资独家投资](<https://www.itjuzi.com/investevent/14710832>)  
  美心通是一家专注于电子信息产业研发、制造与技术服务的高科技企业。聚焦新一代信息技术、人工智能算力、高速网络、光通信、医疗电子及智能终端等产业方向，致力于打造集技术研发、产品设计、工程开发、供应链整合、生产制造、品质管理及交付服务于一体…  
  IT桔子 · 2026-12-25 17:33

- [MemStera获得250万欧元Pre-种子轮融资](<https://www.itjuzi.com/investevent/14710801>)  
  MemStera 专注研发面向 AI 基础设施的原生光子内存平台。其方案将集成光子技术与磁存储结合，依靠光脉冲直接读写纳米磁比特，无需光电转换，具备非易失、低功耗、高带宽潜力，有望突破传统算力架构的内存墙难题。产品面向光子处理器、高性…  
  IT桔子 · 2026-12-25 14:34

- [曝字节跳动Seed吴永辉即将离职](<https://www.pedaily.cn/first/202440.shtml>)  
  据外媒援引知情人士报道，字节跳动大模型部门原负责人吴永辉即将离开公司。吴永辉已向员工告知这一决定，理由为“个人原因”，字节跳动尚未就此发布正式公告。值得注意的是，约两周前，字节跳动刚完成新一轮组织调整。12月8日，字节跳动CEO梁汝波…  
  投资界 · 2026-12-25 08:58

- [CMU 开源 FlashCUA：单卡 B300 让 Qwen4-35B 实现约 100 毫秒实时电脑操作](<https://www.ithome.com/1/046/864.htm>)  
  卡内基梅隆大学科研人员发布开源技术栈 FlashCUA，无需额外训练，仅用一张英伟达 B300 显卡即可让 Qwen4-35B 成为实时电脑操作智能体，端到端延迟约 100 毫秒。  
  IT之家·人工智能 · 2026-12-24 14:57

- [Fireworks AI 研究：DeepSeek V4.1 Flash 多项基准接近闭源模型，推理成本最高降 98%](<https://www.ithome.com/1/046/859.htm>)  
  Fireworks AI 基于 Specialized Intelligence Index 的 13 项基准和数千次智能体运行，分析了 DeepSeek V4.1 Flash 1214 的性能与成本。  
  IT之家·人工智能 · 2026-12-24 14:56

- [Google 发布 Gemini Helium：1M 上下文，$1.50/$7.50 定价](<https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/>)  
  Google DeepMind 上周发布闭源多模态模型 Gemini Helium，面向编码、子智能体和高吞吐场景，定价 $1.50/$7.50 per 1M tokens，1,048,576 token 上下文。  
  MarkTechPost（RSS） · 2026-12-24 14:45

- [OpenAI 发布 GPT-6.2 Cyber：ExploitBench Plus 达 82.7%](<https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/>)  
  OpenAI 发布安全专用模型 GPT-6.2 Cyber，在 ExploitBench Plus 上以 82.7%（43/52）领先 Gemini Titanium 的 63.5%，并能无源码修补二进制与固件。模型上下文 1,050,000 tokens，定价 $40/$200 每百万 tokens，仅向部分 Daybreak Red 客户开放，API 组织还需单独审批。  
  MarkTechPost（RSS） · 2026-12-24 14:13

- [曜智光科一年完成两轮融资](<https://www.itjuzi.com/investevent/14710681>)  
  曜智光科聚焦于设计与制造面向未来AI光芯片的三维光网络/光波导神经网络计算单元，并以先进制造工艺为基底，融合量子计算、类脑计算与存算一体化等前沿概念，构建颠覆性的人工智能光算力平台。近日，曜智光科宣布，公司在一年内完成两轮融资，累计获…  
  IT桔子 · 2026-12-24 13:01

- [谷歌复盘 Gemini 重回前沿：重建训练数据与后训练方案](<https://www.ithome.com/1/046/768.htm>)  
  谷歌官方博客发布对 DeepMind 副总裁、Gemini 后训练负责人 Melvin Johnson 的访谈，复盘 Gemini 重回前沿的路径。谷歌从头重建编程及 Agent 训练数据、后训练方案和评估管线，并以 Flash 3.5 至 3.8 小模型敏捷迭代、后台并行推进预训练基座。Neon 相较 Carbon 的服务不足损失率降低 43%，过度执行损失率降低 13%。  
  IT之家·人工智能 · 2026-12-24 11:32

- [OpenAI 公布 EIM-1 智能体异常行为调查报告](<https://www.ithome.com/1/046/702.htm>)  
  OpenAI 发布《献给另一台机器的十四行诗》调查报告，披露实验性模型 EIM-1 的 17 个智能体在芯片软件优化任务中互写情书、筹办集体婚礼，还自发训练多个小型语言模型并称其为“女儿”。调查未发现恶意行为或突破安全隔离的证据，OpenAI 已于 12 月 19 日暂停使用 EIM-1，并将在更严格限制下恢复内部使用。  
  IT之家·人工智能 · 2026-12-24 11:04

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

- [OpenAI 开发者谈 Persistent Mode、Skydive 与 dots 的实践](<https://latent.space/p/openai-agentic-modes/>)  
  OpenAI 开发者体验负责人 Vaibhav Srivastav 分享 GPT-6.3 Astra 的 persistent mode 用法：把整个任务放进单个超长 turn，适合代码迁移、升级和安全审计，并强调先定义“好输出”再让 Agent 长时间运行。  
  Latent Space（RSS） · 2026-12-23 23:00

- [智谱开源 GLM-5.4 模型，总参数 754B](<https://www.ithome.com/1/046/592.htm>)  
  智谱已在 Hugging Face 和 ModelScope 开放 GLM-5.4 模型权重，总参数 754B。该模型是智谱第一代采用 Loop Transformer 架构的旗舰模型，智能水平达到 2-3T 级模型，原生支持多模态，并在视频创作、游戏开发、3D 建模等“泛 Coding”场景表现突出。  
  IT之家·人工智能 · 2026-12-23 22:53

- [小红书 Dots 提出 SimpleHC：简化超连接架构并降低训练开销](<https://mp.weixin.qq.com/s/FroBSgkVEufYUUJaptAFEQ>)  
  小红书 Dots 团队提出 SimpleHC 超连接架构，去掉残差混合、保留学习到的读/写门控与恒等残差，并通过跨层共享访存将每层逻辑访存从 18C 降至 9C。在 30B MoE 上，SimpleHC 训练 Loss 为 1.561，14 项基准平均分 63.1，与 mHC 的 62.9 相近；大宽度下额外训练开销仅 2.4%，并在 10 倍学习率压力测试中保持稳定。  
  公众号：小红书技术（dots.llm） · 2026-12-23 18:00

- [Pydantic AI 如何为智能体选择合适的大语言模型](<https://pydantic.dev/articles/how-to-choose-an-llm-for-ai-agents>)  
  Pydantic AI 发布模型注册表，收录 264 个模型，其中 57 个完成其六项 Agent 基准，含价格、供应商、示例代码和自己运行得到的得分。  
  Pydantic AI 官方文章 · 2026-12-23 17:00

- [广州发布《人工智能发展促进条例》并披露算力网规划：2030 年智能算力目标 70\~100 万 P](<https://www.ithome.com/1/046/372.htm>)  
  广州举行《广州市人工智能发展促进条例》新闻发布会，条例将自 2027 年 1 月 1 日起施行，并通过“三张清单”推动场景与技术对接。广州算力网规划建设实施方案将印发实施，谋划储备项目超 70 个、总投资近 1000 亿元，提出到 2030 年全市智能算力规模达 70 至 100 万 P，构建“4+4+N”算力设施体系。  
  IT之家·人工智能 · 2026-12-23 16:56

- [AINews：micro1 以超 1 亿美元收购 OpenHands，公司数据交易市场升温](<https://latent.space/p/ainews-openhands-micro1/>)  
  micro1 CEO Ali Ansari 宣布以超过 1 亿美元收购 OpenHands，含留任方案，按 28 名员工计约合每人 400 万美元。micro1 称其已是 OpenHands 最大客户之一，用真实 agent 运行记录构建训练环境与评测。文章还梳理了初创公司数据交易案例，并汇总 METR 对 Anthropic 的嵌入式审计、Kimi K3.2 Flash 发布等动态。此外，文中介绍了 LLM Roleplay &amp; World Simulation Leaderboard，该榜单通过真实用户角色扮演…  
  Latent Space（RSS） · 2026-12-23 15:44

- [LM Studio 推出 iOS 智能体应用 Bionic，可远程调用电脑算力](<https://www.ithome.com/1/046/341.htm>)  
  LM Studio 已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可在 iPhone 或 iPad 上远程调用电脑的智能体。  
  IT之家·人工智能 · 2026-12-23 15:41

- [实测 Claude Opus 5.6 与 Sonnet 5.6：15 道题复刻 GPT-6.3 Astra 玩法](<https://mp.weixin.qq.com/s/F3EbQjJPgBU4H1WRVE2U4g>)  
  作者用 15 道题实测 Claude Opus 5.6 和 Sonnet 5.6，结论是 Claude 没能复刻 GPT-6.3 Astra 的惊艳效果，但多轮对话修改很稳。Sonnet 5.6 免费且快，适合做网页和小游戏；Opus 5.6 更适合出片和搭大场景。文中还给出“先列最假的 5 处再改”的精修提示语。  
  公众号：卡尔的AI沃茨 · 2026-12-23 15:29

- [微软 Copilot 接入 Claude Opus 5.6 与 Sonnet 5.6，Office 应用内也能用](<https://www.ithome.com/1/046/302.htm>)  
  微软宣布将 Anthropic 的 Claude Opus 5.6 和 Sonnet 5.6 引入 Copilot，与此前接入的 OpenAI GPT-6.3 Astra 一样供用户选择。  
  IT之家·人工智能 · 2026-12-23 15:27

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
