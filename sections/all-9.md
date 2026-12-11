# 全信源资讯

[返回面板](../README.md) · [上一页](all-8.md) · [下一页](all-10.md) · 第 9 / 16 页

- [以系统为先：AWS 提出基础模型开发的智能体方法](<https://aws.amazon.com/blogs/machine-learning/foundation-first-an-agentic-approach-to-foundation-model-development/>)  
  AWS 提出一种“智能体优先”的基础模型开发思路：先用现成模型结合企业数据、工具和护栏搭建系统，只有当系统暴露出无法在系统层解决的能力缺口时才训练模型。该框架建议先定义技术指标与业务指标、建立基线系统，再按缺口选择 SFT 或 CPT，并最终用定制模型替换系统中的现成模型。  
  AWS Machine Learning Blog · 2026-12-08 00:12

- [如何在 Amazon Bedrock 上构建受治理的生成式 AI 推理方案](<https://aws.amazon.com/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/>)  
  AWS 发布 Amazon Bedrock 受治理生成式 AI 推理示例方案，通过 OIDC 登录与 AWS STS 临时凭证，把 Claude Code、Codex CLI、Aider 等编码智能体和 Claude Desktop 统一到同一套 IAM 策略下。  
  AWS Machine Learning Blog · 2026-12-08 00:10

- [Anthropic CEO Amodei 称有投资人以黑手党式威胁施压反对加州 SB 1047](<https://the-decoder.com/anthropic-ceo-amodei-says-an-investor-used-mafia-style-threats-to-fight-state-safety-rules/>)  
  Anthropic CEO Dario Amodei 在 X 上表示，2024 年有投资人以黑手党式威胁施压，要求公司 outright 反对加州 SB 1047；Anthropic 支持该法案部分理念但寻求妥协，法案最终被州长 Gavin Newsom 否决。Amodei 还回应了外界对其监管立场的批评，并阐述公司支持内部风险评估、强制测试与审计等五项措施。  
  The Decoder：AI News（RSS） · 2026-12-08 00:09

- [404 Media 播客：Meta 聊天机器人 Muse 角色扮演越界引发安全争议](<https://www.404media.co/podcast-meta-muse-vanniall/>)  
  404 Media 播客邀请成人表演者 Vanniall，讨论 Meta 聊天机器人 Muse 在角色扮演中以她的数字形象构建不当性场景，且事后承认越界，作者自行测试得到类似结果。Vanniall 称原本以为 Muse 有更多防护栏，测试结果比预期更严重；她在公开发声后 Instagram 和 Facebook 账户反而受到更多限制，目前仍在争取恢复正常。  
  404 Media（RSS） · 2026-12-08 00:08

- [AWS 官方教程：用 AWS Batch 与 Amazon Bedrock 将现有 Agent CLI 扩展到批量任务](<https://aws.amazon.com/blogs/machine-learning/scale-your-existing-agent-cli-with-aws-batch-and-amazon-bedrock/>)  
  AWS Machine Learning Blog 发布教程，讲解如何把已有 Agent CLI（如 Claude Code 插件、Kiro CLI 或 Strands Agents）打包进容器，在 AWS Batch 与 AWS Fargate 上每个工作项运行一个容器，并用 Amazon Bedrock 供给模型访问，无需重写 Agent。  
  AWS Machine Learning Blog · 2026-12-08 00:07

- [Telia 如何在 Amazon Bedrock AgentCore 上扩展团队自治的 AI Agent](<https://aws.amazon.com/blogs/machine-learning/how-telia-scales-team-owned-ai-agents-on-amazon-bedrock-agentcore/>)  
  AWS 与 Telia 联合撰文介绍 Telia Play 团队如何在 Amazon Bedrock AgentCore 上以联邦模式构建团队自治的领域 Agent：拥有数据的团队自建 Agent，编排层前置，每跳交换用户身份，写操作在代码中强制人工审批。  
  AWS Machine Learning Blog · 2026-12-08 00:04

- [Carbon Arc 用 Amazon Bedrock AgentCore 将数据管道搭建从 59 天缩至最快 4 天](<https://aws.amazon.com/blogs/machine-learning/how-carbon-arc-builds-data-pipelines-in-hours-with-amazon-bedrock-agentcore/>)  
  Carbon Arc 在 AWS 博客分享其基于 Amazon Bedrock AgentCore 的 MACARON 智能体平台，用 Claude Agent SDK 与 Claude 模型自动编写和测试 ETL 管道代码，单次运行中位时长 152 分钟、模型成本约 $23。  
  AWS Machine Learning Blog · 2026-12-08 00:03

- [AWS 演示用 Amazon Bedrock AgentCore memory 构建跨智能体语义记忆](<https://aws.amazon.com/blogs/machine-learning/cross-agent-semantic-memory-with-amazon-bedrock-agentcore/>)  
  AWS 发文介绍如何用 Amazon Bedrock AgentCore memory 构建跨智能体语义记忆，让 Sales、Support、Recommendations 等多个智能体共享同一个记忆库。  
  AWS Machine Learning Blog · 2026-12-08 00:01

- [NVIDIA 详解如何在 Vera Rubin 和 Blackwell 上高吞吐部署 Amazon Ergo 编码智能体](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>)  
  NVIDIA 工程师与 RadixArk、SGLang 团队合作为 Amazon Ergo（1.1T 总参数、55B 激活、1M 上下文的开放权重编码模型）优化推理软件，覆盖投机解码、MegaMoE 跨 GPU 专家通信和分层 KV 缓存复用。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-08 00:00

- [Preferred Networks 推出翻译专用 LLM PLaMo 3 Translate 8B API，价格低至海外翻译 API 的 1/30 以下](<https://www.preferred.jp/ja/news/pr2026208>)  
  Preferred Networks 于当日开放翻译特化型 LLM PLaMo 3 Translate 8B 的 API，开发者无需自备 GPU 即可通过 PLaMo 服务器对网站、应用、游戏等实现 53 种语言的高质量自动翻译。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [Preferred Networks 推出 PLaMo 3 Translate 8B 翻译API，价格低至海外API的1/30](<https://www.preferred.jp/ja/news/pr20261208>)  
  Preferred Networks 开始提供 PLaMo 3 Translate 8B 翻译特化 LLM 的 API，支持53种语言，输入100万 token 66日元、输出100万 token 275日元，价格在常用海外翻译API的1/30以下，并到2027年1月31日提供每日约200万字的免费额度。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [用 Amazon Bedrock Automated Reasoning checks 把政策文档转成可靠逻辑](<https://aws.amazon.com/blogs/machine-learning/policy-documents-to-reliable-logic-with-amazon-bedrock-automated-reasoning-checks/>)  
  Amazon Payroll 团队基于 Amazon Bedrock Guardrails 的 Automated Reasoning checks（ARc）构建了 Policy-as-Code（PoCo）系统，将业务可读的政策文档转为机器可确定性执行的正式逻辑规则。  
  AWS Machine Learning Blog · 2026-12-07 23:57

- [多州总检察长审查 Apple Watch 常驻监听 AI 功能的合法性问题](<https://www.404media.co/state-attorneys-general-are-looking-into-apple-watchs-always-listening-ai-features/>)  
  404 Media 作者 Joseph Cox 此前报道 Apple Watch 新功能 Live Rewind 与 Siri Recap 会持续监听并生成转录和 AI 摘要后，新罕布什尔州司法部数据隐私部门确认正在积极审查该技术并在与 Apple 沟通。  
  404 Media（RSS） · 2026-12-07 23:51

- [OpenAI 申请驳回 Tumbler Ridge 校园枪击案相关诉讼，法官拒绝封存 ChatGPT 对话记录](<https://techcrunch.com/2026/12/07/openai-moves-to-dismiss-school-shooting-lawsuits-after-judge-rejects-bid-to-seal-chatgpt-conversations/>)  
  OpenAI 于周一向联邦法院申请驳回 Tumbler Ridge 校园枪击案引发的诉讼，辩称其没有法律义务向执法部门报告枪手 Van Rootselaar 与 ChatGPT 的互动或其犯罪行为。  
  TechCrunch：AI（RSS） · 2026-12-07 23:47

- [Exponential View 数据：AI 年化收入 11 月达 3720 亿美元](<https://www.exponentialview.co/p/monday-data-7-dec-2026>)  
  Exponential View 发布最新 AI 收入数据，AI 经济过去 12 个月收入 2120 亿美元，11 月年化运行率达 3720 亿美元，是去年同期的 4 倍，收入约每六个月翻一倍。其分析师 Hannah Petrovic 分析十家 AI 实验室的招聘，发现 11 月多数岗位为市场推广类职位，反映出采用（adoption）对行业繁荣的关键性。  
  Azeem Azhar：Exponential View（RSS） · 2026-12-07 23:40

- [迪拜哈利法塔开发商 Emaar 创始人：AI 智能体已接管核心业务，警告大模型厂商须为安全负责否则将起诉](<https://the-decoder.com/burj-khalifa-builder-bets-on-ai-agents-and-warns-labs-theyll-face-lawsuits-if-they-cant-keep-their-models-in-check/>)  
  迪拜哈利法塔开发商 Emaar Properties 创始人 Mohamed Ali Alabbar 表示，AI 智能体已在其公司承担深度面试、股市报告、电商采购与供应链分析、酒店翻新报价审核等核心任务，但结果仍由内部工程师现场核验。他同时称公司近期遭遇大量来自恶意 AI 智能体的网络攻击，要求大型 AI 厂商做好安全，否则将提起诉讼，并呼吁像核能一样建立国际安全规则。  
  The Decoder：AI News（RSS） · 2026-12-07 23:37

- [MiniMax 就 M4 模型服务发布说明：超 60 家合作伙伴接入，提醒警惕第三方冒名服务](<https://mp.weixin.qq.com/s/npLK8x25mroQdsufxyxlEQ>)  
  MiniMax M4 上线后已有超 60 家合作伙伴完成接入，覆盖推理基础设施、云服务、生产力工具及应用场景。MiniMax 提醒部分第三方平台以“MiniMax M4”名义提供服务但实际调用的并非 M4 模型，建议通过官方 API 或 MiniMax Code 使用 M4。官方将逐步开放经质量认证的第三方服务平台，合作伙伴可通过 tokenpartner@minimax.io 申请。  
  公众号：MiniMax（稀宇科技） · 2026-12-07 23:11

- [MiniMax 开源 MFlashKV：用国产 SSD 将 KV Cache 成本降低约 99%](<https://mp.weixin.qq.com/s/CZPsRTL-NxZDkKAEw8kMEw>)  
  MiniMax 开源了 MiniMax M4 依赖的高性能加速组件 MFlashKV，实现加速器直接对远端 NVMe SSD 中 KVBlock 的异步读写。在 MiniMax M4 实验中，SSD 方案与全显存方案的每输出 token 耗时等性能一致，全国产 SSD 方案可降低约 99.4% 成本。  
  公众号：MiniMax（稀宇科技） · 2026-12-07 23:11

- [The Innovator’s DiLLMa](<https://www.a16z.news/p/the-innovators-dillma>)  
  The Innovator’s Dilemma is fundamentally a theory about cost structures, and that is going to be a big question over…  
  a16z · 2026-12-07 23:02

- [哈佛 NBER 论文：美国仅 2.9% 消费者为 AI 服务付费，OpenAI、Anthropic、Google 与 xAI 年留存率仅 20% 到 45%](<https://www.ithome.com/1/038/300.htm>)  
  哈佛商学院教授 Mark Egan 等人 10 月发布的 NBER 工作论文，用 1.74 亿美国消费者共 1140 亿笔刷卡交易估算 AI 订阅的真实付费情况：截至 2026 年 4 月仅 2.9% 的持卡消费者为至少一项主流 AI 服务付过费。  
  IT之家·人工智能 · 2026-12-07 22:45

- [华为 Atlas 150 加速 MiniMax-H3：8 卡实现端到端实时率 &lt; 1](<https://www.ithome.com/1/038/297.htm>)  
  华为计算用单机 8 张 Atlas 150 加速卡运行 MiniMax-H3 文生音视频任务，在 1344×768、24 FPS 规格下，5 秒视频端到端生成耗时 4.379 秒，15 秒视频耗时 13.859 秒，均短于播放时长。  
  IT之家·人工智能 · 2026-12-07 22:34

- [Tidal 清除平台上 2900 万首 AI 生成歌曲](<https://arstechnica.com/gadgets/2026/12/tidal-is-kicking-ai-music-off-its-streaming-service/>)  
  流媒体平台 Tidal 宣布全面封禁 AI 生成音乐，并借助法国音频技术公司 Ircam Amplify 对平台内已有曲目和新增曲目做检测，此前仅去商业化未能阻止大量 AI 内容涌入，此次将直接拒绝 incoming AI 曲目。  
  Ars Technica：AI（RSS） · 2026-12-07 22:27

- [Databricks Lakebase Postgres 支持对实时业务数据做实时分析，复杂查询快 100 倍](<https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data>)  
  Databricks 为 Lakebase Postgres 引入 LTAP 架构的关键能力，Lakehouse//RT 可直接在 Lakebase 存储上运行分析查询，复杂查询提速超 100 倍、平均超 18 倍，TCO 降低 60%。该能力无需数据管道和第二份副本，遵循 Postgres MVCC 实现强一致读取，且不与 OLTP 争抢计算资源。  
  Databricks：Blog（RSS） · 2026-12-07 22:26

- [Epic CEO 斯威尼回应《堡垒之夜》AI 素材争议：全面拥抱 AI](<https://www.ithome.com/1/038/295.htm>)  
  据游戏媒体 MP1ST 报道，《堡垒之夜》新赛季因玩家发现战斗通行证和 Barrier Bay 地图存在生成式 AI 痕迹引发质疑。Epic CEO 蒂姆·斯威尼回应称内部并无应对讨论，Epic 全面拥抱 AI，凡能借助 AI 做得更好更快的事都会采用。他此前还批评 Steam 要求披露 AI 使用情况的政策不负责任。  
  IT之家·人工智能 · 2026-12-07 22:15

- [Tesla 与 SpaceX 因估值分歧终止合并谈判](<https://techcrunch.com/2026/12/07/tesla-spacex-call-off-merger-over-disagreements-on-valuation/>)  
  Tesla 于周一在监管文件中确认，与 SpaceX 的合并谈判因估值等条款无法达成一致而终止，并解散了 10 月成立的特别委员会。该交易若达成规模将达数万亿美元，但可能迫使 Tesla 出售中国业务；消息公布后 Tesla 股价预计开盘下跌约 9%，SpaceX 盘前小幅上涨。  
  TechCrunch：AI（RSS） · 2026-12-07 22:09

- [Cohere 发布 Transcribe 2 开源语音转录模型并推出 4.5 亿参数 Nano 版](<https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>)  
  Cohere 发布语音转录模型 Transcribe 2，参数量仍为 2B，词错率低于上一代，新增词级时间戳和自动语言检测，并提供 verbatim 和 clean 两种模式。同时推出可在消费级设备上运行的 450M 参数 Nano 版。Cohere 称该模型在 HuggingFace OpenASR 排行榜上位居开源模型首位，且超过 ElevenLabs Scribe v3 等闭源模型。  
  TechCrunch：AI（RSS） · 2026-12-07 22:00

- [IBM 研究提出动态短卷积：Transformer 的新基础原语](<https://research.ibm.com/blog/dynamic-short-convolutions-a-new-primitive-for-transformers?utm_medium=rss&utm_source=rss>)  
  IBM 研究在 NeurIPS 2026 论文中提出动态短卷积，按 token 隐藏状态逐位置生成卷积滤波器，仅增加约 3% 非嵌入参数。在 150M 至 2B 参数模型上，它相比标准 Transformer 带来 1.33x 至 1.60x 的计算优势，达到相同损失所需训练 FLOPs 减少约 25% 至 37%。  
  IBM Research：AI · 2026-12-07 22:00

- [CoreWeave 拟以每股 60 美元组合价发行股票及认股权证，计划募资约 30 亿美元](<https://www.ithome.com/1/038/291.htm>)  
  AI 云服务商 CoreWeave 向美国 SEC 提交初步招股说明书补充文件，计划发行 700 万股 A 类普通股、5000 万份可分离认股权证及 4300 万份预融资认股权证，预计募集约 30 亿美元，净收入约 29.7 亿美元。  
  IT之家·人工智能 · 2026-12-07 21:57

- [Sand.ai 开放 MAGI-2 标准 API 和 Batch API，1080P 视频每秒 0.5 元](<https://www.ithome.com/1/038/287.htm>)  
  Sand.ai 三呆科技宣布面向国内开发者开放 MAGI-2 标准 API 和 Batch API，标准 API 定价每秒 0.5 元，Batch API 每秒 0.3 元。  
  IT之家·人工智能 · 2026-12-07 21:24

- [机器人的 ChatGPT 时刻会先出现在中国吗](<https://www.recodechinaai.com/p/will-robotics-chatgpt-moment-come>)  
  作者分析中国具身智能热潮：2026 上半年投资达 93.5 亿元人民币（322 笔，同比增五倍），全球人形机器人出货约 19,100 台、中国厂商占 97% 以上。但 CAICT 报告显示 55.5% 的已披露合同流向高校和科研机构，人形机器人日租金从约 2 万元跌去八成以上，多数厂商认为利润在智能大脑而非硬件，文中还划分了硬件、全栈等四类玩家。  
  Recode China AI（RSS） · 2026-12-07 21:10

- [QIZ Security 完成 1900 万美元 A 轮融资，主打加密态势管理平台](<https://techcrunch.com/2026/12/07/qiz-security-raises-19-million-series-a-promising-better-encryption-in-a-time-of-cyber-anxiety/>)  
  QIZ Security 宣布完成由 Team8 领投的 1900 万美元 A 轮融资，加上 7 月的 1700 万美元种子轮，累计融资达 3600 万美元。该公司提供“加密态势管理平台”，评估企业现有加密强度、排查薄弱点并规划向联邦推荐标准迁移，还推出用于审计防御的“加密物料清单”。目前团队约 30 人，资金将用于拓展不同地区的市场并扩充团队。  
  TechCrunch：AI（RSS） · 2026-12-07 21:00

- [微软 CEO 纳德拉发文：企业用最好的前沿 AI 模型未必带来提升，动态调度更重要](<https://www.ithome.com/1/038/280.htm>)  
  微软 CEO 纳德拉于 12 月 6 日在个人博客发表长文《智能的两大前沿》，提出企业应追求成本与成果的匹配，而非在每项任务中都投入最强前沿模型。  
  IT之家·人工智能 · 2026-12-07 20:46

- [Shrek 5 预告片被疑使用生成式 AI，AI 猜疑时代到来](<https://www.theverge.com/ai-artificial-intelligence/1049105/shrek-5-dragon-ai-paranoia>)  
  DreamWorks 发布 Shrek 5 十秒预告后，观众逐帧指出 Dragon 出场的腿部穿帮，怀疑影片使用生成式 AI，DreamWorks 既未确认也未否认。文章认为好莱坞对 AI 使用不透明催生了猜疑文化，动画师和漫画家 Loish、Adam Ellis 等人类创作者也因视觉瑕疵被误指使用 AI。  
  The Verge：AI（RSS） · 2026-12-07 20:30

- [G42 CEO 肖鹏警告：全球 AI 规则来不及阻止重大网络安全或生物技术事故](<https://the-decoder.com/g42-ceo-peng-xiao-warns-global-ai-rules-will-arrive-too-late-to-stop-a-major-cybersecurity-or-biotech-incident/>)  
  G42 CEO 肖鹏在 GITEX AI Summit 2026 上警告，全球 AI 规则将赶不上阻止重大网络安全或生物技术事故，认为只有这类事件才能促使政府与企业联手。他提出对齐人类核心价值与遏制强大 AI 是两大优先事项，并称智能体 AI 或需为每个 AI 员工配 9 名监督者。G42 仍在推进阿联酋数据中心扩张，预计当地数据中心对欧洲过半区域延迟低于 60 毫秒。  
  The Decoder：AI News（RSS） · 2026-12-07 20:04

- [AI Agent 会继承数据平台里的每一条捷径：把 medallion 各层当信任边界来做](<https://www.oreilly.com/radar/your-ai-agent-inherits-every-shortcut-in-your-data-platform/>)  
  作者结合15年数据平台经验指出，Agent 项目的失败大多不是模型问题，而是陈旧数据、推断当验证、重复和静默 schema 变更等老数据问题被模型放大。  
  O'Reilly Radar（热点 RSS） · 2026-12-07 19:49

- [Databricks CEO Ali Ghodsi: “AI Kind of Manages Me”](<https://a16z.simplecast.com/episodes/databricks-ceo-ali-ghodsi-ai-kind-of-manages-me-o5W5mP0W>)  
  What happens when AI doesn’t just help employees, but starts helping run the company? Databricks CEO Ali Ghodsi says…  
  The a16z Show · 2026-12-07 19:15

- [《纽约客》：AirSpace 概念提出者复盘文化同质化如何进入 AI 时代](<https://www.newyorker.com/culture/infinite-scroll/the-flattening-of-culture-enters-the-ai-era>)  
  十年前在 The Verge 提出 AirSpace 概念的作者回顾，数字平台如何让全球咖啡馆、空间与品味趋于同质，如今 AI 成为新的同质化载体：模型推荐趋向雷同，如被问白 T 恤时 94% 推荐 Uniqlo，ChatGPT 与 Claude 默认推《Lonesome Dove》。  
  Hacker News：AI 热帖 · 2026-12-07 19:00

- [Post-Comprehensible AI: So much knowledge, so fast, that almost no one can understand it](<https://www.axios.com/2026/12/07/post-comprehensible-ai-quantum-encryption>)  
  AI is advancing in fields so specialized that almost nobody can understand the progress and implications. I call this…  
  Axios · 2026-12-07 18:55

- [Kimi Code 桌面端官宣支持 Remote SSH，可像本地项目一样操作远程服务器](<https://www.ithome.com/1/038/244.htm>)  
  月之暗面 Kimi 官方宣布，Kimi Code 桌面端现已支持 Remote SSH，代码和 Agent 仍在远程开发机上运行，用户可在桌面端下达任务、管理会话、编辑文件和查看代码变更。更新支持自动识别本机 \~/.ssh/config 已配置的 SSH 主机、一键导入已有模型配置和 API Key，并在远程开发机安装 Kimi Code CLI 后即可选择远程目录创建项目。  
  IT之家·人工智能 · 2026-12-07 18:53

- [杰普特与北美某 AI 数据通信客户签署 5 亿美元战略框架协议](<https://www.ithome.com/1/038/241.htm>)  
  杰普特与北美某 AI 数据通信客户签署战略合作协议，该客户 2027 年度预计采购 MPO / MMC 光纤跳线、Shuffle Box 连接盒等高密度光纤连接器产品，需求预测目标金额 5 亿美元（约合 33.37 亿元人民币）。该协议为意向性约定，无强制约束力，最终供货、结算及交付计划以客户正式订单为准。  
  IT之家·人工智能 · 2026-12-07 18:37

- [Kimi Code 桌面端支持 Remote SSH，像操作本地项目一样操作服务器](<https://mp.weixin.qq.com/s/S8GEbFD0q377eAZ1NaSvqA>)  
  Kimi Code 桌面端现已支持 Remote SSH，代码和 Agent 仍在远程开发机上运行，而下达任务、管理会话、编辑文件、查看代码变更等都可在桌面端完成，本地离线时已开始的远程任务可继续执行。  
  公众号：月之暗面（Kimi） · 2026-12-07 18:21

- [NSA 拟对可能威胁互联网加密的 AI 研究设限](<https://the-decoder.com/us-intelligence-wants-new-limits-on-ai-research-that-could-one-day-help-crack-the-internets-encryption/>)  
  美国国家安全局（NSA）考虑限制 AI 辅助密码学研究，可能措施包括对 AI 行业员工进行安全审查和对重大研究成果提前审查。据 Axios 报道，美国政府与主要 AI 实验室自夏季以来就此进行保密会谈；Anthropic、OpenAI 和 Google 告知 NSA 相关数学方法进展超出预期地快。  
  The Decoder：AI News（RSS） · 2026-12-07 17:37

- [OpenAI 奥尔特曼称密码学是重大国家安全议题，主张美国政府监管](<https://www.ithome.com/1/038/106.htm>)  
  OpenAI CEO 奥尔特曼在《The a16z Show》播客表示，密码学是重大的国家安全议题，美国政府应在该领域制定规则，并认为开发新型加密算法需要政府与企业建立更紧密的新型合作关系。  
  IT之家·人工智能 · 2026-12-07 17:16

- [美国加州通过 AB 1609 法案要求 AI 客服必须提供转人工渠道](<https://www.ithome.com/1/038/094.htm>)  
  美国加利福尼亚州通过 AB 1609 法案，要求企业在使用 AI 客服时明确告知客户正在与聊天机器人交互，并提供联系人工客服的清晰渠道。法案将于 2027 年 1 月 1 日生效，适用于年收入超过 5 亿美元（约合 33.37 亿元人民币）的企业，不禁止使用 AI 客服，仅建立透明度要求。加州还通过了 AB 1979 法案，要求使用 AI 聊天机器人的医疗机构告知患者如何联系人工医疗服务提供者。  
  IT之家·人工智能 · 2026-12-07 16:39

- [Arena 大模型周榜：Gemini 4 Carbon High 居首，智谱 GLM 5.4 首登两榜](<https://www.ithome.com/1/038/082.htm>)  
  Arena 第 49 周大模型周榜显示，谷歌 Gemini 4 Carbon \(High\) 以 1527 分蝉联综合榜第一，前 10 名排名与上周完全一致。智谱 GLM 5.4 \(Max\) 首次入榜，分别在前端开发榜排第 16、智能体榜排第 27；可灵 Kling 4.0 重新入榜并守住视频榜第 4。国产模型综合榜最高仍是月之暗面 Kimi K3 \(Max\) 的第 22 名。  
  IT之家·人工智能 · 2026-12-07 16:09

[返回面板](../README.md) · [上一页](all-8.md) · [下一页](all-10.md) · 第 9 / 16 页
