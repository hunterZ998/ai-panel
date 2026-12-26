# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页

- [Magnitude 用 12GB 显存 RTX 3060 本地运行 5520 亿参数 DeepSeek](<https://www.ithome.com/1/045/534.htm>)  
  开源推理引擎 Magnitude 团队用 12GB 显存 RTX 3060、32GB 内存和 PCIe 4.0 固态硬盘，本地运行 5520 亿参数的 DeepSeek V4.1 Flash 1017，实测每秒生成 6 个 Token。该速度不含输入处理时间，约 4000 个词元的提示词需 30 秒左右，更适合短输入、低响应要求的任务。  
  IT之家·人工智能 · 2026-12-22 11:15

- [inclusionAI 发布 RefineICL-2 表格基础模型](<https://huggingface.co/inclusionAI/LingSante-Pulse-RefineICL-2>)  
  inclusionAI 在 Hugging Face 发布 LingSante-Pulse-RefineICL-2，一款面向分类与回归的通用表格基础模型，默认启用 Thinking 模式，也可用同一冻结权重以 thinking=False 运行原生模型。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-22 11:05

- [Apple 提出 CoGR：用强化学习协同演化生成式检索器](<https://machinelearning.apple.com/research/co-evolving-generative-retriever>)  
  Apple 研究人员提出 CoGR 检索框架，训练 LLM 在查询侧和物品侧直接生成关键词，并通过倒排索引完成匹配。该框架先做监督微调对齐关键词空间，再用 GRPO 交替优化两侧生成器；在内部 APP Marketplace 数据集和公开 WANDS 基准上，F1 分别比最强基线提升 10.9% 和 36.1%。  
  Apple Machine Learning Research（RSS） · 2026-12-22 08:00

- [Google Shopping 的无嵌入主题发现方法](<https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>)  
  Google Research 与 Google Shopping 团队提出 Conversational Architecture for LLM-Led Iterative Organization and Partitioning Engine，完全在离散文本域中用 LLM 递归完成抽象、合成与分配，不依赖向量嵌入聚类。  
  Google Research：Blog（网页） · 2026-12-22 08:00

- [AMD 开源 SFT 数据生成流水线与 500 万条指令示例](<https://rocm.blogs.amd.com/artificial-intelligence/silo-sft-pipeline/README.html>)  
  AMD 开源了其 SFT 数据生成流水线代码，并发布 500 万条来自 30 多个来源的指令遵循示例，提供英文版和芬兰语翻译版。该流水线涵盖提示词收集与生成、来源与领域配比选择、教师模型回复生成及输出过滤，这批数据曾用于微调双语模型 Poro 3。  
  AMD ROCm 博客 · 2026-12-22 08:00

- [GPT-6.2 Cyber](<https://www.producthunt.com/products/openai>)  
  OpenAI's security model for exploits, patches and binaries  
  Product Hunt · English · 2026-12-22 04:51

- [Zyphra 发布开源音频模型 ZONOS3-Small，整合 TTS、ASR 与音频理解](<https://www.zyphra.com/our-work/zonos3-small>)  
  Zyphra 发布 MoE 音频语言模型 ZONOS3-Small，总参数 61B、激活 3.9B，单一模型支持 TTS、ASR、语音翻译和音频问答等任务，以 Apache 2.0 开源。  
  Zyphra Research（网页） · 2026-12-22 00:00

- [Kimi 发布 K3.2 Flash：主打速度与成本效率的小模型](<https://www.kimi.ai/blog/kimi-k3-2-flash>)  
  Kimi 发布 K3.2 Flash，这是其首款主打速度与成本效率的小模型，具备 1M 上下文窗口并原生支持图像和视频输入。该模型今日已在 Kimi.ai、Kimi Work、Kimi Code 和 Kimi App 上线，API 与模型权重将在未来几周开放，API 定价为每百万输入 token $0.30、输出 token $1.20。  
  Hacker News：AI 热帖 · 2026-12-22 00:00

- [经典机器学习能从你的评测分数中发现什么](<https://www.langchain.com/blog/machine-learning-eval-scores>)  
  LangChain 在 Chat LangChain 上用带评测分数的 trace 训练经典机器学习代理模型，无需 LLM 调用即可预测各评测器的通过或失败。模型显示答案长度约 400 到 700 字符时兼顾完整性与简洁性，带链接的答案满意度通过率从 87% 升至 99%，并暴露出简洁性评测器会给空答案判通过等问题。文末附代码，可在 LangSmith 项目上复现。  
  LangChain：Blog（RSS） · 2026-12-22 00:00

- [Google 如何用 ADK 和 MCP 构建数据中心供应链 AI 平台](<https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/>)  
  Google 分享了基于 ADK、Gemini 4 Hydrogen、BigQuery、Spanner 和 MCP 构建内部数据中心供应链 AI 平台的架构与经验。平台用语义契约约束 SQL 生成，并通过 Remote MCP 同时服务运营团队和 IDE 编码智能体；上线数周内即发现一处未被标记的冷水机组缺口。  
  Google Developers Blog（RSS） · 2026-12-22 00:00

- [Fireworks 正式推出 Flex 与 Spot 推理模式，最高降价 75%](<https://fireworks.ai/blog/flex-spot-generally-available/>)  
  Fireworks 正式上线 Flex 与 Spot 两种推理模式，在多数支持的模型上价格比 Standard 低 50%，Flex Spot 叠加后最高可省 75%。  
  Fireworks AI（网页） · 2026-12-22 00:00

- [用 safehttpx 安全获取并流式读取用户提供的 URL](<https://simonwillison.net/2026/Dec/21/safehttpx-evaluation/>)  
  Simon Willison 分享了一份研究报告，用 Codex + GPT-6.3 Astra 评估基于 httpx2 重构的 Python 库 safehttpx。该库面向 Web 应用发起用户触发的 HTTP 请求，需应对 SSRF、超大响应、tarpit URL 和 DNS 重绑定等风险。  
  Simon Willison 博客 · 2026-12-21 12:55

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

- [OpenRouter 更新 Batch API：批量任务管理、多模态与健康感知路由](<https://openrouter.ai/blog/announcements/batch-api-update/>)  
  OpenRouter 为 Batch API 补齐签名回调、分页结果、取消与删除等端到端任务管理接口，并新增批量图像生成和语音转文字输出。Batch 目前每月处理超 5 亿请求，覆盖 137 个模型和 13 家提供商，中位周转 7.0 分钟。批量与 prompt caching 叠加后，示例任务成本从 $19.89 降至 $1.21。  
  OpenRouter：Announcements（RSS） · 2026-12-21 08:00

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

- [Artificial Analysis 发布 AA-InboxBench：评测模型能否稳定处理繁忙收件箱](<https://artificialanalysis.ai/articles/aa-inboxbench>)  
  Artificial Analysis 发布 AA-InboxBench，用 15 个十分钟场景测试模型在邮件、Slack、短信、电话等渠道中处理消息、赶截止时间、申请审批和识别诈骗的可靠性。GPT-6.3 Astra \(max\) 以 60.0% 的 pass^3 领先，Claude Opus 5.6 \(max\) 为 53.3%，且没有任何模型达到可靠水平。  
  Artificial Analysis 完整文章（网页） · 2026-12-21 00:00

- [Kimi K3.2 Flash 在 Artificial Analysis 智能指数得 43 分](<https://artificialanalysis.ai/articles/kimi-k3-2-flash>)  
  Artificial Analysis 公布 Kimi K3.2 Flash 在 Intelligence Index 上得 43 分，与 Kimi K3.1 Pro 和 MiniMax-M4（max）持平，比 DeepSeek V4.1 Flash 1214（max）高 5 分。  
  Artificial Analysis 完整文章（网页） · 2026-12-21 00:00

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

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

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [年终总结1：极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [An Extraordinary Journey: Celebrating Anthropic’s IPO](<https://menlovc.com/perspective/an-extraordinary-journey-celebrating-anthropics-ipo/>)  
  What a special moment for Dario, Daniela, and the spectacular team at Anthropic. Congratulations\! In just over five y…  
  Menlo Ventures · 2026-11-20 00:50

- [英伟达董事会宣布调查黄仁勋/Anthropic启动上市路演，估值缩水1万亿/谷歌最强模型开放](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651116032&idx=1&sn=fb40be8c5739a6cc4bb81c5b44b3ca3f>)  
  APPSO · 2026-11-11 09:00

- [Anthropic 启动 IPO 路演，创始人将套现 17.5 亿美元；谷歌最强 AI 模型正式开放；任天堂招新：经典游戏保存员 \| 极客早知道](<https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ%3D%3D&mid=2653116284&idx=1&sn=acbbda885437dfae2e39c5190105fbc6>)  
  极客公园 · 2026-11-11 08:43

- [今天起，Gemini 4 Carbon 正式上线，但不是所有人都用得上](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651116031&idx=1&sn=2a8423e6fb77ed9499d412a67f2f4423>)  
  APPSO · 2026-11-11 08:20

- [Gemini 4 Carbon连夜上桌！力压Fable 5.2花费仅一半，还挖出了PHP同级漏洞…](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942861&idx=1&sn=41d0336965ce7b66565918f5d29e0dd8>)  
  量子位 · 2026-11-11 06:10

- [Anthropic正式启动IPO路演，估值腰斩仍破万亿！](<https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652741810&idx=2&sn=24e5cefc404d2417e6cb7eb13be0cff9>)  
  新智元 · 2026-11-10 23:16

- [实测Fable 5.2：15秒画完4万年人类艺术史，我还摸清了「满分提示词」套路](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115907&idx=1&sn=bdb6512fb5b8c5670803c67081c1f850>)  
  APPSO · 2026-11-10 18:04

- [英伟达机器人开源撞上Fable 5.2发布！Jim Fan：不是寒冬是夏天](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942809&idx=2&sn=6e947b51ab34901d590c22156c1db720>)  
  量子位 · 2026-11-10 15:27

- [当美国无法建设数据中心，会对 AI 产生怎样的冲击](<https://mp.weixin.qq.com/s?__biz=MTMwNDMwODQ0MQ%3D%3D&mid=2653116265&idx=1&sn=a5b1ed31fc644479b961afebac1b76f1>)  
  极客公园 · 2026-11-10 15:13

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页
