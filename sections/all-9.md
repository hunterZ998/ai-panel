# 全信源资讯

[返回面板](../README.md) · [上一页](all-8.md) · [下一页](all-10.md) · 第 9 / 20 页

- [Tessl：Botsitting 无法规模化，应把工程判断前移](<https://tessl.io/blog/botsitting-doesnt-scale-move-engineering-judgment-earlier>)  
  Tessl 将 Nicholas Arcolano 的 aiDevCon 演讲整理成文章，讨论编码 Agent 产出 PR 快于团队审查能力的问题。Jellyfish 数据显示，截至 11 月，中位公司 41% 的 PR 由 Agent 编写，但仅靠 AI 审查合并的比例不足 1%；作者主张把工程判断前移，并逐类工作积累信任。  
  Tessl：产品与工程博客 · 2026-12-16 00:00

- [MiniMax M4 后训练解析：3T 规模下的 RL 与 MOPD 算法](<https://www.minimax.io/blog/m4-rl-mopd>)  
  MiniMax 分享 M4 后训练流程：先并行训练领域专家，再用多教师在线蒸馏（MOPD）合并为单一学生模型。文中介绍 CISPO 与推理长度、交互轮次联合惩罚，联合惩罚在 DeepSWE v1.1 上以更短输出取得更高通过率，总响应 token 减少约 20%。  
  MiniMax：Blog（网页） · 2026-12-16 00:00

- [GitHub 与微软分析：Copilot Fusion 编码任务能耗估算低 41%](<https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/>)  
  GitHub 与微软 AI for Good Lab 的新分析估算，Copilot Fusion Max 在 Terminal-Bench 4.1 上每次尝试能耗比当时的第二名 Claude Code 搭配 Opus 5.5 Max 低约 41%，成本低 58%。  
  GitHub Blog · 2026-12-16 00:00

- [Ash-Droid 在 8 GB Jetson 上驱动真实机械臂，技能全部来自仿真](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>)  
  Multiverse Computing 演示 Ash-Droid 在 Jetson Orin Nano Super（8 GB）上端到端驱动 SO-101 机械臂，完成取笔入杯和递零食两项仿真学到的任务，全程无遥操作、无云端。  
  Hugging Face 社区博客 · 2026-12-15 23:47

- [谷歌发布《AI 与经济图谱 2.0》：分析 6000 万次 AI 交互](<https://www.ithome.com/1/042/513.htm>)  
  谷歌发布《AI 与经济图谱 2.0》，分析 Gemini 应用、搜索 AI Mode 和 Gemini API 的 6000 万次去标识化交互，覆盖 151 个国家/地区。报告显示 18 至 34 岁人群 AI 使用率是 45 至 64 岁人群的两倍，AI 已渗透到占全球就业 90% 以上的职业，非工作场景对话占比约九成。  
  IT之家·人工智能 · 2026-12-15 23:46

- [Ask HN：如何避免在 AI 时代变笨](<https://news.ycombinator.com/item?id=50906074>)  
  Hacker News 上一位开发者发帖询问如何避免在 AI 时代变笨，引发大量讨论。多位评论者认为，用 AI 生成交互式讲解器、让 Claude Code 出练习题等做法能加速学习，但前提是主动思考而非把编码和架构决策全部外包。也有人提醒，长期依赖 AI 写代码会削弱理解与设计能力，建议保留自己提交代码、审查和架构决策的环节。  
  Hacker News：AI 热帖 · 2026-12-15 23:26

- [RAD-TFM：用自适应合成数据强化表格基础模型](<https://huggingface.co/blog/ibm-research/rad-tfm>)  
  IBM Research 在 NeurIPS 2026 论文中提出 RAD-TFM 框架，把合成训练数据的分布当作优化问题，用对抗搜索找出模型最需改进的学习任务，同时约束其贴近真实数据分布。  
  Hugging Face 社区博客 · 2026-12-15 23:13

- [Nvidia 据报道暂停向中国出口部分 AI 芯片](<https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/>)  
  据 Reuters 援引匿名消息来源，Nvidia 暂停向中国出口部分 AI 芯片，将停售 L20、RTX Pro 5000、RTX Pro 6000D 等四款芯片，并取消了 12 月少量 RTX Pro 5500 的出货计划。  
  TechCrunch：AI（RSS） · 2026-12-15 23:11

- [Figma 插件登陆 ChatGPT：在对话中协作编辑设计画布](<https://www.figma.com/blog/figma-plugin-in-chatgpt/>)  
  Figma 在 ChatGPT 中上线 Figma 插件，把实时画布带入对话，用户无需离开聊天即可探索设计方向、直接编辑并让团队成员实时协作。插件还支持将 FigJam 白板、Specs 和 Slides 引入 ChatGPT，Figma agent 可整理评论、汇总反馈并提炼决策，帮助团队从头脑风暴一路推进到实现与演示。  
  Figma AI / Agent / Make · 2026-12-15 23:05

- [谷歌向全球免费用户开放 Gemini Live 高级 AI 智能体功能](<https://www.ithome.com/1/042/492.htm>)  
  谷歌宣布向全球 Android 和 iOS 用户免费开放 Gemini Live 的高级 AI 智能体功能，支持 70 多种语言和方言的自然语音交互，可在后台并行执行多项任务。用户结束对话或锁定手机后任务仍会继续，完成后发送通知，并可通过活动管理器查看进度。该功能暂不向欧洲经济区、英国、瑞士和尼日利亚用户开放。  
  IT之家·人工智能 · 2026-12-15 23:03

- [甲骨文提前交付 OpenAI 超级数据中心，预计 2028 财年下半年现金流转正](<https://www.ithome.com/1/042/490.htm>)  
  甲骨文联席 CEO Clay Magouyrk 在 2027 财年第二季度财报电话会议上透露，位于得克萨斯州阿比林、归属 OpenAI“星际之门”计划的数据中心已全面交付，部署 45.5 万颗 GB200 芯片，IT 负载达 832MW。  
  IT之家·人工智能 · 2026-12-15 23:01

- [科学家用22个模拟宇宙测试LLM能否发现物理规律](<https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/>)  
  Simons Foundation Flatiron Institute 与 NYU 团队在 arXiv 预印本中让16个LLM在22个模拟宇宙里通过实验推断物理规律。  
  Hacker News：AI 热帖 · 2026-12-15 23:00

- [How scientists really use AI, according to new data](<https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/>)  
  New Google, Google DeepMind, and MIT FutureTech research shows how scientists use AI to save time and answer new ques…  
  Google AI · 2026-12-15 23:00

- [Apple 因隐私争议推迟 Apple Watch 的 AI 监听功能](<https://www.404media.co/impact-apple-delays-ai-always-listening-features/>)  
  Apple 宣布推迟 Apple Watch 的 Live Rewind 和 Siri Recap 功能公开发布，未给出新日期，两项功能仍保留在开发者与公开测试版中。此前 404 Media 测试发现，Siri Recap 可在无视觉或听觉提示的情况下记录并总结他人对话，至少一位州总检察长已就此展开审查。  
  404 Media（RSS） · 2026-12-15 22:47

- [3 things we learned from 60 million AI interactions](<https://blog.google/innovation-and-ai/technology/ai/ai-economy-atlas-december-2026/>)  
  AI now touches nearly 4 in 5 occupations, but 9 in 10 conversations happen outside of work. Here’s what else our late…  
  Google AI · 2026-12-15 22:00

- [Freebuff 融资 1500 万美元，押注广告支撑免费 AI 工具](<https://techcrunch.com/2026/12/15/freebuff-raises-15m-as-it-bets-ads-can-pay-for-free-ai-tools/>)  
  Y Combinator 支持的 Freebuff 完成 1500 万美元 A 轮融资，以文字广告替代订阅和 API 付费，提供免费 AI 助手与编码 Agent。其用户已超 100 万，月活约 30 万，年化收入 750 万美元；目前在 16 个国家提供无限量 AI 使用，其他市场每天免费 5 小时。  
  TechCrunch：AI（RSS） · 2026-12-15 22:00

- [法拉第未来高管以每股0.5美元无折扣增持FFR普通股](<https://www.ithome.com/1/042/469.htm>)  
  法拉第未来宣布计划整体出售整车业务、退出AI整车制造后，包括CEO贾跃亭、执行董事长Jerry Wang在内的高管签署协议，以每股0.5美元无折扣认购合计750,000股FFR普通股，金额约37.5万美元。贾跃亭所购股份设两年锁定期，其他高管为六个月。  
  IT之家·人工智能 · 2026-12-15 21:53

- [DeepSeek-V4.1-Flash-1214上线百度智能云，开放千帆API与词元所调用](<https://mp.weixin.qq.com/s/VfB1mCBKcP_gMHVNibUgyw>)  
  DeepSeek-V4.1-Flash-1214正式上线百度智能云，面向企业和开发者开放调用。相较1017版本，新模型优化了前代遗留问题，整体性能媲美参数规模数倍的开源模型，并新增自主电脑操作、项目构建与自我改进能力。千帆API按量付费，支持深度思考模式、Function Calling、上下文缓存等能力，词元所同步提供调用。  
  公众号：百度智能云（文心） · 2026-12-15 21:40

- [Claude Enterprise 上线 Auto 自动模型路由，按任务在 Haiku、Sonnet、Opus 间选择](<https://the-decoder.com/claude-enterprise-gets-an-automatic-model-router-that-picks-between-haiku-sonnet-and-opus/>)  
  Anthropic 为 Claude Enterprise 推出 beta 版 Auto 选项，读取首条消息后自动选择模型与推理强度：语法修正等简单任务用 Haiku 5.5，日常工作用 Sonnet 5.5，多步骤或高风险任务用 Opus 5.5。  
  The Decoder：AI News（RSS） · 2026-12-15 21:13

- [英国 CMA 要求 Meta 允许第三方 AI 智能体接入 WhatsApp](<https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/>)  
  英国竞争与市场管理局（CMA）要求 Meta 允许其他公司的 AI 智能体在 WhatsApp 上运行，同时继续对其展开反垄断调查。此前 Meta 禁止企业通过 WhatsApp Business API 向用户提供通用聊天机器人，个人 AI 助手 Instinct 因此被限制与用户沟通。Meta 回应称用户仍可从应用商店使用多种 AI 助手，并称其自有 Muse 助手不使用该 API。  
  TechCrunch：AI（RSS） · 2026-12-15 20:41

- [Genmo 发布 Mochi 2：45B 参数机器人世界模型](<https://www.marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control/>)  
  Genmo 发布 45B 参数的稀疏 MoE 视频扩散世界模型 Mochi 2，可同时模拟并控制机器人。该模型在 MolmoSpaces 9 个套件上平均得分 59.59%，但使用原始指令时仅 45.84%，经 Gemini 3.7 Flash 改写提示词后达到 59.59%。实时流水线控制至少需要 1 张 NVIDIA B200，4 张 B200 可降低延迟。  
  MarkTechPost（RSS） · 2026-12-15 20:30

- [Anthropic 为 Claude 推出 iOS 与 Android 自定义小组件功能](<https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/>)  
  Anthropic 为 Claude 推出自定义小组件功能，用户只需描述需求，Claude 即可生成无需提交应用商店的迷你应用，并可从聊天界面直接添加到主屏幕。该功能面向 Pro、Max 和 Ultra 订阅用户，支持 Android 12 及以上，以及 iOS 26.4 或 iPadOS 26.4 的 iPhone 和 iPad。  
  TechCrunch：AI（RSS） · 2026-12-15 20:24

- [中国新纪元阴谋论与 AI 的合流](<https://www.chinatalk.media/p/chinas-new-age-conspiracy-theories>)  
  ChinaTalk 获奖文章分析，Starseed 信仰正与中国伪史论、皇汉民族主义融合，借生成式 AI 短视频形成“华夏先祖来自星空”的新起源神话。AI 工具与短视频平台构成阴谋论基础设施，用户再创作使内容脱离 AI 标签，形成“叙事洗白”与递归数据污染，给中国 AI 数据治理带来挑战。  
  ChinaTalk（RSS） · 2026-12-15 20:14

- [Claude 应用推出自定义主屏幕小组件](<https://the-decoder.com/claudes-new-widgets-hint-at-a-future-where-you-prompt-your-own-phone-os/>)  
  Anthropic 的 Claude 应用现在可以把文字提示变成 iPhone、iPad 或 Android 的自定义主屏幕小组件，每个小组件可接入一个已连接应用或一组获批网站，也能调用 Claude 本身。  
  The Decoder：AI News（RSS） · 2026-12-15 20:11

- [Nvidia 暂停向中国出货四款合规 AI 芯片，涉及订单超 350 亿美元](<https://the-decoder.com/nvidia-halts-shipments-of-four-us-compliant-ai-chips-to-china/>)  
  Nvidia 暂停了四款符合美国出口规则的 AI 芯片对中国的出货，涉及 L20、RTX Pro 5000 和 RTX Pro 6000D 等产品，并取消了 RTX Pro 5500 的 12 月出货和 256 卡机架系统计划。  
  The Decoder：AI News（RSS） · 2026-12-15 20:10

- [Hugging Face 下载量还能作为成功指标吗？](<https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads>)  
  Nathan Lambert 分析 Hugging Face 下载量近期为何失真：Transformers、vLLM 等库引入 resolve\_revision 缓存检查后，缓存命中不再计为下载，核心模型下载量下降 40-50%。与此同时，GGUF、MLX 等本地模型格式的下载量全年加速增长，预计 12 月将创纪录。  
  Nathan Lambert：Interconnects（RSS） · 2026-12-15 20:02

- [ElevenLabs 发布 Eleven Dubbing v2.5，支持歌曲配音并覆盖 90 多种语言](<https://elevenlabs.io/blog/eleven-dubbing-v2-5>)  
  ElevenLabs 发布 Eleven Dubbing v2.5，官方称其为自己最准确的配音模型，并表示这是目前已知首个能唱歌的配音模型。相比 Eleven Dubbing v2，内部评估显示词错率下降 60%，未配音片段减少 64%，重复配音减少 96%，源语言口音泄漏减少 51%。  
  ElevenLabs：Blog（网页） · 2026-12-15 20:00

- [2026 年 AI 影视仍显粗糙，难称成熟](<https://www.theverge.com/ai-artificial-intelligence/1049455/2026-ai-films-movies-david-fincher-interpositive-ash-koosha-darren-aronofsky>)  
  2026 年多家工作室和科技公司推出 AI 影视项目，但多数仍显粗糙。与 Google DeepMind 合作的短片《Dear Upstairs Neighbors》用 Veo 和 Imagen 辅助手绘概念艺术，被视为较成功的案例；而 David Fincher 的《Cliff Booth》等作品因使用 AI 引发观众质疑。中国 90% 的微短剧已由 AI 制作，也冲击了从业者就业。  
  The Verge：AI（RSS） · 2026-12-15 20:00

- [Neuralwatt 称其软件可在不新增电厂的情况下将推理算力翻倍](<https://techcrunch.com/2026/12/15/neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-heres-how/>)  
  Neuralwatt 称，其 Optimize 软件通过每 100 毫秒调节 GPU 功耗，可在不增加用电的情况下将推理算力翻倍。该公司与 Mercury Computing 及一家美国大型公用事业公司的实测显示，服务器整体功耗降低 23.3% 且未拖慢服务。Neuralwatt 还宣布完成 700 万美元种子轮融资，并推出 Deploy 和 Cloud 两款产品。  
  TechCrunch：AI（RSS） · 2026-12-15 20:00

- [工厂手册过时，AI 用头戴摄像头记录工人经验](<https://the-decoder.com/thick-factory-manuals-were-always-out-of-date-so-now-ai-just-watches-workers-through-head-mounted-cameras/>)  
  Squint、Canvas Envision 等 AI 初创公司让工人佩戴头戴摄像头和麦克风，把操作过程录成视频，再由 AI 分析数百小时素材和旧手册，生成平板上的交互式指南，并自动翻译成其他语言、用增强现实提示新员工手部位置。  
  The Decoder：AI News（RSS） · 2026-12-15 19:55

- [Perplexity 测试：强模型带弱模型在 Agent 任务上胜过自动路由](<https://the-decoder.com/perplexity-says-pairing-a-strong-ai-with-a-cheap-one-beats-automatic-model-routers-on-agent-tasks/>)  
  Perplexity 公布测试结果：由 Gemini 4 Neon 主导、将子任务委派给 Deepseek V4.1-Flash 的配对方案，在 158 项任务上得分 53.1%，每任务成本 $3.32，优于 OpenRouter Auto Router 的 41.4% 和 TypeSafe Jev Router 的 40.9%。  
  The Decoder：AI News（RSS） · 2026-12-15 19:45

- [开发者 Riley Walz 让 AI 智能体替他完成 22 门课和视频口试并拿到大学文凭](<https://the-decoder.com/this-developer-got-a-real-college-diploma-while-an-ai-agent-handled-his-coursework-and-exams/>)  
  软件开发者 Riley Walz 于 2025 年 5 月替自己在美国犹他州认证在线大学 Newlane University 注册，让 AI 智能体完成 22 门课程和 22 次视频口试，2026 年 9 月拿到副学士学位，无人察觉作弊。  
  The Decoder：AI News（RSS） · 2026-12-15 19:37

- [小红书 AuditAgent 长程推理与跨场景泛化的后训练技术突破](<https://mp.weixin.qq.com/s/4k1DDJDg9P1TSTorSNe7SQ>)  
  小红书审核团队基于 ArkAI Leto 打造多轮自主审核智能体 AuditAgent，提出「3K 多模态语义去重精筛 → 审核状态信用分配（ASCA）→ 多队列多教师在线策略蒸馏（MMOPD）」全链路后训练体系。  
  公众号：小红书技术（dots.llm） · 2026-12-15 19:32

- [Fujifilm 警告：AI 辅助修改的相机固件可能损坏设备并致保修失效](<https://www.theverge.com/gadgets/1056214/fujifilm-warning-vibe-code-camera-software>)  
  Fujifilm 周一发布声明，警告用户不要修改相机规格或安装非官方“Genuine Software”，否则可能损坏设备或导致保修失效。该公司称不会验证第三方固件和工具的安全性，并指出非官方固件可能造成照片视频数据损坏丢失、无法安装官方更新，甚至相机无法开机或出现永久性损坏。此前理光本月也发出过类似警告，而 AI 编程工具的普及正推动相机固件修改走红。  
  The Verge：AI（RSS） · 2026-12-15 19:30

- [Exclusive: OpenAI pitches new federal, global AI agencies](<https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies>)  
  OpenAI CEO Sam Altman and President Greg Brockman will be in Washington on Tuesday to pitch Congress and the Trump ad…  
  Axios · 2026-12-15 19:22

- [OpenAI 发布 Skydive：ChatGPT 在 Mac 上实时语音操作电脑](<https://www.marktechpost.com/2026/12/15/openai-skydive-brings-real-time-voice-computer-use-to-chatgpt-on-mac/>)  
  OpenAI 发布 macOS 版 ChatGPT 桌面应用中的 Skydive 界面，让 ChatGPT 在用户说话或打字时观看屏幕并操作 Mac，以实时视频流取代截图循环。  
  MarkTechPost（RSS） · 2026-12-15 19:01

- [AI Needs a New Capital Playbook \| Alan Waxman](<https://a16z.simplecast.com/episodes/ai-needs-a-new-capital-playbook-alan-waxman-XeHhP76J>)  
  Sixth Street co-founder and CEO Alan Waxman joins a16z General Partner David Haber to discuss why the capital intensi…  
  The a16z Show · 2026-12-15 19:00

- [GPT-6.3 Astra 被网友直呼“恐怖如斯”，可通过分析声音或动作轨迹判断用户写的字](<https://www.ithome.com/1/042/380.htm>)  
  OpenAI 本月 12 日发布 GPT-6.3 Astra，官方称其更聪明、更快速、更善于协作，并在编程、视觉设计和专业工作领域拓展能力边界。随着使用者增多，网友发现该模型可通过分析声音或动作轨迹判断用户所写的字，即使没有拍到纸上内容，博主 @螺蛳粉哥 测试后提醒取款时注意遮挡。  
  IT之家·人工智能 · 2026-12-15 18:16

- [PixVerse V7 开放 60 秒直出 Beta，实测速度与价格](<https://mp.weixin.qq.com/s/zw-GF51Ht9WzfvjtN1ktDg>)  
  PixVerse V7 开放 60 秒长镜头直出 Beta，作者实测 480P 图生 15 秒和 30 秒耗时中位数约 70 秒和 100 秒，价格约每分钟 8.45 美元，比部分同级旗舰模型低约 75%。该模型在 AA 榜单文生视频含音频榜排名第一，图生视频含音频榜以 1186 分位居第一梯队，单次最多可参考 30 张图、5 段视频和 5 段音频。  
  公众号：卡尔的AI沃茨 · 2026-12-15 18:14

- [商汤发布 SenseNova 6.9 Flash：主打三维空间构建与代码生成视频](<https://www.ithome.com/1/042/374.htm>)  
  商汤科技发布日日新 SenseNova 6.9 Flash，定位为理解与生成统一架构的 Flash 级模型，主打三维场景构建与 Code2Video 代码生成视频。  
  IT之家·人工智能 · 2026-12-15 18:10

- [Google DeepMind 发布 Gemini Decision 2 决策模型](<https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/>)  
  Google DeepMind 发布决策模型 Gemini Decision 2，在 Artificial Analysis Decision Index 以 79 分并列第一，较上代提升 13 分，端到端 API 延迟降至 120-170 ms。  
  Google DeepMind：Blog（RSS） · 2026-12-15 17:55

- [OpenAI 宣布不追求完全 RSI，DeepSeek 同日宣布迈向国产 RSI](<https://www.ithome.com/1/042/286.htm>)  
  OpenAI 与 DeepSeek 均在 12 月 14 日发文表态 RSI。OpenAI 表示打算在人类指导下维持模型的 RSI，不追求无需人类评估的完全闭环，并称宁愿永远不构建超级智能，也不愿让人类失去对自身未来的掌控。  
  IT之家·人工智能 · 2026-12-15 17:33

- [阿里发布实时视频生成世界模型 HappyOyster 1.5](<https://www.ithome.com/1/042/270.htm>)  
  阿里巴巴 ATH 推出新一代实时视频生成世界模型 HappyOyster 1.5，官方称其为“全球首个主动式实时交互的开放式世界模型”。1.5 版本新增实时文本指令控制与 3D 增强型时空记忆，支持 720p 分辨率、持续生成 3 分钟以上，指令输入到画面响应快至 1 秒。该模型已在官网开放体验。  
  IT之家·人工智能 · 2026-12-15 17:24

- [腾讯混元上线 Hy3D 3.6 flash：20 秒生成几何模型](<https://www.ithome.com/1/042/208.htm>)  
  腾讯混元上线面向快速创作的 3D 生成模型 Hy3D 3.6 flash，20 秒即可生成几何模型，纹理生成仅需 60 秒，生成耗时不到 Hy3D 3.6 的三分之一。以单图或多图生成几何模型为例，调用成本可节省 60%，整体造型和纹理细节表现与 Hy3D 3.6 相当。该模型已上线腾讯云 TokenHub 及腾讯游戏 LAP 平台。  
  IT之家·人工智能 · 2026-12-15 16:40

- [腾讯混元上线 Hy3D 3.6 flash：20 秒生成几何模型，成本省 60%](<https://mp.weixin.qq.com/s/Bxr2mzynpsHg9uM_XoeDxA>)  
  腾讯混元上线面向快速创作的 3D 生成模型 Hy3D 3.6 flash，20 秒即可生成几何模型，纹理生成仅需 60 秒，耗时不到 Hy3D 3.6 的三分之一，单图或多图生成几何模型的调用成本可节省 60%。该模型通过步数蒸馏、参数压缩、稀疏注意力和量化加速提速降本，整体造型与纹理细节仍与 Hy3D 3.6 相当。目前已在腾讯云 TokenHub 和腾讯游戏 LAP 平台上线。  
  公众号：腾讯混元 · 2026-12-15 16:12

[返回面板](../README.md) · [上一页](all-8.md) · [下一页](all-10.md) · 第 9 / 20 页
