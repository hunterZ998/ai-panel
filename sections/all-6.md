# 全信源资讯

[返回面板](../README.md) · [上一页](all-5.md) · [下一页](all-7.md) · 第 6 / 12 页

- [美商务部长卢特尼克就 Nvidia 芯片走私问题出席参议院听证会](<https://www.theverge.com/policy/1058656/commerce-secretary-howard-lutnick-senate-hearing>)  
  美国商务部长 Howard Lutnick 出席参议院听证会，就 Nvidia 先进芯片疑似走私中国及 Megaspeed 迟迟未被列入实体清单接受质询。两党参议员批评其推卸责任，并质疑其是否适合任职。卢特尼克称贸易团队拖延了列入清单，还表示预计 Alice Huang 将很快被起诉。  
  The Verge：AI（RSS） · 2026-12-18 05:56

- [OpenAI 据报推迟智能音箱，并考虑企业用途](<https://arstechnica.com/gadgets/2026/12/openai-reportedly-delays-smart-speaker-as-it-mulls-potential-business-use/>)  
  据 The Information 报道，OpenAI 推迟了智能音箱的发布，并考虑将其用于企业场景，Greg Brockman 坚持该设备至少支持一项面向业务的用途。报道称，设备部门与其他业务部门存在冲突，部分工作被认为与 Io 团队的能力重复。Altman 上周称这款设备是“a cool thing”，并表示公司仍期待其发布。  
  Ars Technica：AI（RSS） · 2026-12-18 05:45

- [SynthID 如何在 AI 文本中隐藏水印，以及为何跳过代码](<https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d>)  
  Google DeepMind 的 SynthID Text 在模型逐 token 生成时用伪随机函数微调候选词概率，把水印藏进词选择的统计模式，而非元数据或隐藏字符。作者用 Gemma-2-2b 和 Hugging Face Transformers 演示：水印文本得分 0.651，普通文本 0.499，改写或换错密钥后信号消失。代码熵低、偏置可能破坏程序正确性，因此编码模型通常不嵌入水印。  
  Google AI（DEV 专栏） · 2026-12-18 05:24

- [OpenAI 发布 Codex 0.179.0：TUI 新增 Vim 式复制、Cloud 任务置顶与 MCP 补全](<https://github.com/openai/codex/releases/tag/rust-v0.179.0>)  
  OpenAI 发布 Codex 0.179.0，TUI 新增 Ctrl+X 后按 o 隐藏双侧栏并保留草稿，支持 Vim 式动作复制对话文本、Enter 打开链接，以及 /mcp login 的 MCP 服务器名补全。  
  Codex：GitHub Releases（RSS） · 2026-12-18 05:04

- [MIT CSAIL 提出 LARS：压缩训练中间激活，让大模型在端侧微调](<https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217>)  
  MIT CSAIL 与哈佛团队提出 LARS 方法，把训练中的中间激活压缩成更简洁的表示，以降低端侧微调的内存峰值。相比主流 PEFT 技术，LARS 在 GPU 上仅用约 77% 的内存、CPU 上约 53%；在 Raspberry Pi 5 上以 128,000 上下文长度微调时比 LoRA 多省 9% 内存，但精度略低于 LoRA。该方法还可与注意力优化、层冻结和量化等工具叠加使用。  
  MIT News（RSS） · 2026-12-18 05:00

- [Mercor 承认安全事件后部分客户暂停项目](<https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/>)  
  AI 数据标注公司 Mercor 公开承认，一起安全事件影响了其基础设施的“有限部分”，部分客户因此临时暂停了少量项目。CEO Brendan Foody 称事件在 24 小时内得到控制，预计本周恢复大部分暂停项目，但未说明事件性质或是否有数据泄露。此前 Forbes 报道 Google 和 Anthropic 已暂停与 Mercor 的合作。  
  TechCrunch：AI（RSS） · 2026-12-18 04:58

- [美商务部长 Lutnick 在参议院听证会为黄仁勋辩护](<https://techcrunch.com/2026/12/17/lutnick-stands-by-embattled-nvidia-ceo-jensen-huang/>)  
  美国商务部长 Howard Lutnick 在参议院银行委员会听证会上为 Nvidia CEO 黄仁勋辩护，称不知道黄仁勋如何危及国家安全，并拒绝就是否置美国于风险给出是或否的回答。  
  TechCrunch：AI（RSS） · 2026-12-18 04:52

- [Hue](<https://www.producthunt.com/products/hue-5>)  
  Test your AI agent in simulated Gmail, Slack and more  
  Product Hunt · English · 2026-12-18 04:33

- [Vercel Workflow SDK 新增 QuickJS 运行时，取消单次运行 25,000 事件上限](<https://vercel.com/changelog/workflow-sdk-now-supports-unlimited-events-per-run>)  
  Vercel Workflow SDK 现在可以选择启用 QuickJS 运行时，通过快照与恢复运行状态替代重放完整事件日志，使恢复速度不随日志增长而变慢，并取消 Vercel 默认的 25,000 事件上限。该运行时需按部署或按运行手动开启，已在进行的运行保持原运行时，且部分全局对象在 workflow 函数中不可用。  
  Vercel AI 动态 · 2026-12-18 04:12

- [Anthropic 为 Claude 桌面端推出 Quick Write 听写功能](<https://the-decoder.com/claudes-new-quick-write-feature-lets-you-dictate-into-almost-any-desktop-app/>)  
  Anthropic 在 Claude 桌面端推出测试版听写功能 Quick Write，Mac、Windows 和 Linux 用户可通过快捷键在几乎任何应用或网站中口述，AI 会自动整理内容，另一快捷键可起草回复或编辑选中文本。  
  The Decoder：AI News（RSS） · 2026-12-18 04:02

- [Databricks 与 NVIDIA 如何提升文档推理：Genie 在 OfficeQA Pro V2 达 79%](<https://www.databricks.com/blog/beyond-retrieval-improving-document-reasoning-databricks-and-nvidia>)  
  Databricks 与 NVIDIA 合作探索文档推理技术，将 Genie 在 OfficeQA Pro V2 上的准确率从 67.8% 提升至 79%，相对提升约 16.5%。关键做法包括保留文档上下文的检索、领域专用解读指令和 Python 推理工具，消融实验显示领域指令贡献 7 个百分点。该结果来自实验性 Genie 配置，不代表 Genie 产品线已全面可用。  
  Databricks：Blog（RSS） · 2026-12-18 04:00

- [美商务部长称将要求芯片厂商让走私入华的芯片失效](<https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/>)  
  美国商务部长 Howard Lutnick 在参议院听证会上表示，商务部正在制定规则，要求芯片厂商在软件中加入类似 GPS 的定位机制，出口受限芯片一旦进入中国就自动失效。他称该规则适用于所有芯片厂商而非仅 NVIDIA，并预计未来一个月内推出。NVIDIA 此前已要求非美国 neocloud 提供商部署 Fleet Intelligence 软件以追踪硬件位置。  
  TechCrunch：AI（RSS） · 2026-12-18 03:55

- [疑似 AI 驱动的网络攻击持续波及美国私营部门与政府机构](<https://the-decoder.com/suspected-ai-powered-cyberattacks-continue-to-hit-the-private-sector-and-us-government/>)  
  美国保险公司 Allstate 将持续数周的 IT 中断归咎于疑似 AI 驱动的攻击，并于 12 月 15 日向 SEC 提交文件说明情况。美国国务院也因“潜在安全事件”下线部分系统，路透社称约 80 家机构受 Microsoft IIS 漏洞入侵影响。报道指出，DeepSeek 最新开源模型等新模型能以更低成本发起至少与约六个月前西方前沿模型同等有效的攻击。  
  The Decoder：AI News（RSS） · 2026-12-18 03:25

- [Elyx](<https://www.producthunt.com/products/elyx-2>)  
  Design in your repo, by hand or with any AI agent  
  Product Hunt · English · 2026-12-18 03:05

- [Anthropic reveals trove of biological targets identified by AI](<https://www.axios.com/2026/12/17/anthropic-claude-biological-advances-medicine-science>)  
  Anthropic released an index of hundreds of AI-identified biological sequences on Thursday, saying they could unlock n…  
  Axios · 2026-12-18 01:19

- [Global post-election report](<https://openai.com/index/global-post-election-report>)  
  OpenAI reviews how ChatGPT helped voters find reliable information in 2026. The report covers efforts to curb AI misu…  
  OpenAI · 2026-12-18 01:00

- [Introducing EmbeddingGemma for Biomedicine](<https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>)  
  Build private, multimodal search and classification across text, images, and single-cell data with EmbeddingGemma for…  
  Google AI · 2026-12-18 01:00

- [Try the new Google Finance app on iOS for real-time market data and instant insights.](<https://blog.google/products-and-platforms/products/search/google-finance-ios-app/>)  
  The new Google Finance app is now on iOS. Track portfolios with real-time data and get instant AI insights. Download…  
  Google AI · 2026-12-18 01:00

- [Wring 2.0](<https://www.producthunt.com/products/wring>)  
  Redact secrets before you paste into AI, offline on your Mac  
  Product Hunt · English · 2026-12-18 00:52

- [LiveKit Agents 接入 Meta Muse Realtime Voice](<https://livekit.com/blog/muse-realtime-voice-meta-livekit-agents>)  
  LiveKit 宣布 Meta 的语音到语音模型 Muse Realtime Voice 可通过 LiveKit Inference 在 LiveKit Agents 中使用，只需把 AgentSession 的模型字符串改为 "meta/muse-realtime-voice-1.0"，无需单独的 STT 或 TTS 管线。  
  LiveKit 产品与工程博客 · 2026-12-18 00:00

- [Ingot We Trust: Musk’s Moves Towards U.S. Solar Supremacy](<https://newsletter.semianalysis.com/p/ingot-we-trust-musks-moves-towards>)  
  The SemiAnalysis ChipBook tracks thousands of open-source datapoints monthly across the AI supply chain in order to d…  
  SemiAnalysis · 2026-12-17 23:05

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [The State of Agent Engineering — Harrison Chase &amp; Julia Schottenstein, LangChain](<https://latent.space/p/langchain-agents>)  
  Give an agent a goal. Eliminate every bug in the codebase. It deletes the repo. Zero bugs. How did it do? That’s Harr…  
  Latent Space · 2026-12-17 22:07

- [What artists taught us about creative tools in 2026](<https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/>)  
  Filmmakers, musicians, designers, and curators showed us what they need from creative tools. Here are 4 takeaways fro…  
  Google AI · 2026-12-17 22:00

- [Shredded documents and silent conversations: Inside AI's age of exposure](<https://www.axios.com/2026/12/17/gpt-astra-lip-reading-shredded-documents-privacy>)  
  OpenAI's latest model is lighting up social media with its apparent ability to reconstruct shredded documents, read l…  
  Axios · 2026-12-17 18:00

- [MCP Swift SDK 达到 Tier 1 并发布 1.0 版本](<https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/>)  
  MCP 官方宣布 Swift SDK 达到 Tier 1 并发布 1.0 版本，完整支持 2026-07-28 规范，一致性测试通过率 100%。该 SDK 开源并与 Apple 合作维护，支持 Linux 及 macOS、iOS 等 Apple 平台，但 Windows 支持尚未提供。  
  MCP 官方博客 · 2026-12-17 17:00

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [PH今日热榜 \| 2026-12-17](<https://decohack.com/producthunt-daily-2026-12-17/>)  
  G-MOS：从你的产品信息中创建自我更新的广告创意。；Kea by Heard Labs：在你通话时加入的助手，能够一边与你交流一边处理工作。；Willow Notetaker：无需邀请机器人即可记录会议笔记。  
  Product Hunt 中文 · DecoHack · 2026-12-17 15:00

- [Lake Browser](<https://www.producthunt.com/products/lake-browser>)  
  Private iPhone browser where your data + AI stays on device  
  Product Hunt · English · 2026-12-17 13:21

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [datasette-enrichments-re2 0.2a0 发布：新增 Datasette Agent 提示与编辑预览](<https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/>)  
  datasette-enrichments-re2 0.2a0 发布，这是一个用 Google re2 库对 SQLite 中数据执行正则表达式转换的 enrichment 插件。新版本为 Datasette Agent 增加提示，提供预期编辑的预览，并在 Pyodide/WebAssembly 环境下改用新的 re2-pyodide 库，因此可在 Datasette Lite 中运行演示。  
  Simon Willison 博客 · 2026-12-17 09:02

- [PerfectTed is making AI everyone’s advantage](<https://openai.com/business/customer-stories/perfectted>)  
  Discover how PerfectTed uses ChatGPT, Codex and the OpenAI API to unlock creativity, automate workflows and empower i…  
  OpenAI · 2026-12-17 08:00

- [Conductor 0.106.0 更新：远程控制转正、语音模式默认开启与 Ship it 自动合并](<https://www.conductor.build/changelog/0.106.0-remote-control>)  
  Conductor 0.106.0 将远程控制移出实验阶段，可在 Mac 上开启后通过 iOS 应用扫码配对。语音模式在 Apple Silicon Mac 上默认开启，按 Option+V 即可使用本机语音转文字。新增的 Ship it 让智能体自动创建 PR、处理 CI 失败与审查并完成合并。  
  Conductor 官方更新 · 2026-12-17 08:00

- [Claude Sheets 正式全量开放，新增连接刷新与动态场景功能](<https://claude.com/changelog/claude-sheets-is-generally-available>)  
  Anthropic 宣布 Claude Sheets 正式开放（GA），面向包括 Free 在内的所有计划推出。用户在聊天中让 Claude 生成追踪表、预算或模型，即可得到含标签页和公式的表格，团队可与 Claude 共同继续编辑。  
  Claude 应用发布说明 · 2026-12-17 08:00

- [Claude Motion 结束 beta，在 Team 与 Enterprise 套餐全面可用](<https://claude.com/changelog/claude-motion-is-now-generally-available>)  
  Claude Motion 结束 beta，在 Team 和 Enterprise 套餐正式全面可用。用户可将自己的图表、文字、形状和图片转成由 Claude 以代码编写的动画，并修改任意文字、数字或时间点。Enterprise 套餐中，未设置该功能的符合条件组织将于 1 月 6 日默认开启。  
  Claude 应用发布说明 · 2026-12-17 08:00

- [Claude Whiteboards 正式全面可用](<https://claude.com/changelog/claude-whiteboards-is-now-generally-available>)  
  Claude Whiteboards 结束 11 月开始的 beta，正式全面可用，团队可在共享白板上与 Claude 一起头脑风暴，让 Claude 规划方案、按主题归类笔记，或把白板转成文档或演示文稿。  
  Claude 应用发布说明 · 2026-12-17 08:00

- [Apple 研究：通过专家共激活提升 MoE 投机解码效率](<https://machinelearning.apple.com/research/efficient-mixture-experts-speculative-decoding>)  
  Apple 研究人员考察了 MoE 路由设计对投机解码速度的影响，发现专家共激活程度高的路由器能显著加快运行时间，缓解验证 token 增多带来的内存传输开销。结合全局负载均衡损失、共享专家、一致性损失和自回归专家选择机制后，所得模型吞吐量较 MoE 基线提升 21%，精度与基线持平。  
  Apple Machine Learning Research（RSS） · 2026-12-17 08:00

- [从对话到智能体再到探索：AI 演进的第三阶段](<https://tomtunguz.com/from-chat-to-agents-to-exploration/>)  
  Tomasz Tunguz 认为 AI 演进正进入第三阶段“探索”：在问答和智能体之后，由智能体自主寻找新机会。他引用 Anthropic 论文称其 26% 的研究由开放式运行的智能体完成，并已启动五个 swarm 实验，让智能体在笔记本空闲时占用 50% 的 GPU 时间探索任务。  
  Tomasz Tunguz 博客（VC 分析） · 2026-12-17 08:00

- [Opinion \| AI Makes Mathematicians Useful, Not Obsolete](<https://www.wsj.com/opinion/ai-makes-mathematicians-useful-not-obsolete-bca931f3?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-17 06:01

- [States sue OpenAI, Anthropic, other labs to halt frontier AI development](<https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai>)  
  Four state attorneys general have filed a federal lawsuit against frontier AI companies, alleging they are knowingly…  
  Axios · 2026-12-17 03:25

- [Big Ideas 2027: Part 2](<https://www.a16z.news/p/big-ideas-2027-part-2>)  
  Tools built around human analysts, alert queues, and periodic assessments will be replaced by machine-speed defenses…  
  a16z · 2026-12-17 01:02

- [Advancing frontier cyber defense with Gemini Titanium](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>)  
  Gemini Titanium is our frontier cybersecurity model with state-of-the-art performance for cyber defense.  
  Google AI · 2026-12-17 00:00

- [Artificial Analysis 发布 Optima CLI：在终端和编码 Agent 中构建并运行评测](<https://artificialanalysis.ai/articles/optima-cli>)  
  Artificial Analysis 发布 Optima CLI，将 Optima 的评测能力带入终端，支持 macOS、Linux 和 Windows。  
  Artificial Analysis 完整文章（网页） · 2026-12-17 00:00

- [斯坦福研究调查1853名美国聊天机器人用户 发现收益与代价并存](<https://hai.stanford.edu/news/most-americans-who-use-ai-chatbots-say-theyre-benefiting>)  
  斯坦福主导的团队基于2026年11月对1853名ChatGPT、Claude、Gemini等聊天机器人用户的全国调查发布研究，估计超过5000万美国人省了钱、1亿人省了时间。  
  Stanford HAI News（网页） · 2026-12-17 00:00

[返回面板](../README.md) · [上一页](all-5.md) · [下一页](all-7.md) · 第 6 / 12 页
