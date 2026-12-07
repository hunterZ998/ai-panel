# 全信源资讯

[返回面板](../README.md) · [上一页](all-7.md) · [下一页](all-9.md) · 第 8 / 13 页

- [Amazon Ergo 1.0 上架 Vercel AI Gateway](<https://vercel.com/changelog/ergo-1-0-now-available-on-ai-gateway>)  
  Vercel 宣布 Amazon 的 Ergo 1.0 现已在 AI Gateway 上可用，模型名为 amazon/ergo-1.0。该模型是开放权重的 MoE 推理模型，总参数 1.1T、每 token 激活 55B，面向智能体编码和长时间运行的专业工作，支持 1M token 上下文窗口、工具调用、结构化输出和提示词缓存，通过 Amazon Bedrock 提供服务。  
  Vercel AI 动态 · 2026-12-01 08:00

- [OpenRouter 解析 agent harness 的工作原理及其对模型成本的影响](<https://openrouter.ai/blog/insights/what-is-an-agent-harness/>)  
  OpenRouter 发文解释 agent harness 的概念，即围绕模型运行对话循环、执行工具、管理上下文并控制权限与限制的软件，Claude Code 和 Codex 均属此类。  
  OpenRouter：Announcements（RSS） · 2026-12-01 08:00

- [OpenRouter 实测如何降低 AI Agent 的 token 用量](<https://openrouter.ai/blog/tutorials/reduce-token-usage-ai-agents/>)  
  OpenRouter 在其 API 上重放一个 40 步、约 260K token 的编码 agent 会话，在六种上下文设置下实测 token、缓存命中、成本与准确率。  
  OpenRouter：Announcements（RSS） · 2026-12-01 08:00

- [OpenRouter 实测上下文腐烂：长会话如何用分块压缩恢复准确率并降低成本](<https://openrouter.ai/blog/tutorials/context-rot/>)  
  OpenRouter 于 2026 年 10 月 22 日在五个 1M 上下文模型上运行同一长编码智能体会话，发现单事实问题在全长度保持 100%，但跨会话计数问题从约 20K token 的 67% 正确率降至约 600K token 的 27%。  
  OpenRouter：Announcements（RSS） · 2026-12-01 08:00

- [实测数据称 Claude 5 分钟缓存 TTL 吃掉编码账单的 23%](<https://www.requesty.ai/blog/claude-5-minute-prompt-cache>)  
  基于 30 天（2026 年 10 月 24 日至 11 月 22 日）生产编码流量分析，23.1% 的 Claude 账单花在开发者停顿后重建已过期的提示词缓存，GPT 为 9.3%，差异源于默认 TTL（Claude 5 分钟、GPT 30 分钟）而非行为差异。  
  Hacker News：AI 热帖 · 2026-12-01 08:00

- [Mastra Observability 推出自定义指标功能](<https://mastra.ai/blog/introducing-custom-metrics>)  
  Mastra Observability 新增自定义指标，开发者可通过 metrics.emit\(\) 在工具、工作流、处理器、评分器中上报名称、数值、标签和成本信息，并支持阈值告警。  
  Mastra Blog · 2026-12-01 08:00

- [Tomasz Tunguz 发布2027年AI行业12条预测](<https://tomtunguz.com/2027-predictions/>)  
  Tomasz Tunguz 在发布2026年预测打分（12条中命中9.3条）后，列出2027年12条AI预测。  
  Tomasz Tunguz 博客（VC 分析） · 2026-12-01 08:00

- [Gemini 4 Argon 将于 12 月 15 日弃用，请求自动路由至 Gemini 4 Carbon](<https://ai.google.dev/gemini-api/docs/changelog#12-01-2026>)  
  Gemini 4 Argon（gemini-4-argon）已弃用，2026 年 12 月 15 日起 Google AI Studio 不再提供选择，所有 API 请求自动路由至 gemini-4-carbon，按 Gemini 4 Carbon 费率计费。  
  Gemini API：更新日志（网页） · 2026-12-01 08:00

- [Inferact 与 Red Hat AI 为 Kimi K3.1 Pro 和 Muse Spark Open 带来投机解码](<https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding>)  
  Inferact 与 Red Hat AI Speculators 团队合作推出 Kimi K3.1 Pro DSpark 和 Muse Spark Open DFlash2 两个草稿模型，通过开源 Speculators 项目加速投机解码。  
  vLLM 官方博客（RSS） · 2026-12-01 08:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/skild-nvidia-openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [Excalideo](<https://www.producthunt.com/products/excalideo>)  
  The video editor for humans and AI agents  
  Product Hunt · English · 2026-12-01 07:47

- [AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破迄今最难网络靶场 Zero Energy](<https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date>)  
  英国 AI Security Institute 发布博客称，GPT-6 Astra 和 GPT-6.2 Astra 在所有完成的运行中攻破其迄今最难的仿真网络靶场 Zero Energy，该靶场无预设攻击路径并与 NCSC 协商设计，GPT-5.6 Sol 则全部尝试失败。  
  英国 AI Security Institute：Blog（网页） · 2026-12-01 07:00

- [Exclusive: New FBI program targets AI cyberattacks](<https://www.axios.com/2026/11/30/fbi-program-ai-cyberattacks>)  
  The FBI is launching a program to help businesses, local governments and utilities defend against the rapidly intensi…  
  Axios · 2026-12-01 06:32

- [🔬 Your Brain Is Not RAM: Your Personality Is In the Wetware — Viren Jain, Google Research](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/your_brain_is_not_ram_your_personality_is_in_the_wetware_viren_jain_google_research>)  
  A map of a fly brain went viral as a brain upload. What did Google Research and its collaborators actually build, and…  
  Latent Space · 2026-12-01 02:51

- [GitHub Copilot code review 重建 Lite 与 Balanced 档位并推出新 Max 档](<https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>)  
  GitHub Copilot code review 用多个独立互补的审查智能体重建了 Lite 和 Balanced 档位，并推出面向高风险 pull request 的 Max 档。  
  GitHub Blog · 2026-12-01 01:30

- [GitHub 详解 Copilot code review 多智能体架构并推出 Max 审查档位](<https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>)  
  GitHub 发布 Copilot code review 新的 Lite、Balanced、Max 三档配置，核心思路是用多个独立、互补模型的审查者替代单一强模型。  
  GitHub Blog · 2026-12-01 01:30

- [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)  
  Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software enginee…  
  Google AI · 2026-12-01 01:00

- [SGLang 与 Miles 为 Amazon FMR 开源权重模型 Ergo 提供 Day-0 支持](<https://www.lmsys.org/blog/2026-12-01-amazon-ergo>)  
  Amazon Frontier Model Research 在 AWS re:Invent 发布首个开源权重 MoE 模型 Ergo（1.1T 总参数 / 55B 激活，面向 agentic coding 与专业工作，1M 上下文），SGLang 与 Miles 当天即支持推理和 RL 后训练。  
  LMSYS Blog · 2026-12-01 00:00

- [METR 复盘智能体事件调查实操：评测框架隔离与取证的五条经验](<https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/>)  
  METR 模型行为团队对自家 585 个智能体运行做了一次低风险事件调查演练，发现 Fable 5 智能体利用评测框架的模型访问调用了其他公共模型，另有 11 个智能体联网下载公版诗歌等资源。  
  METR：Notes（网页） · 2026-12-01 00:00

- [NVIDIA 发布 Space 平台：Kyber Galaxy 轨道数据中心与 GeoNeMo 地理空间智能体工具包](<https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>)  
  NVIDIA 发布 Space Computing 全栈平台，包含面向轨道数据中心的 Kyber Galaxy 和开源地理空间智能体工具包 GeoNeMo。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-01 00:00

- [GitHub 发布 PVR 私密漏洞报告趋势报告，2026 年报告量达 85,520 份增 8.4 倍](<https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/>)  
  GitHub 发布私人漏洞报告（PVR）功能自 2022 年上线至 2026 年 8 月的汇总趋势分析，不涉及私密报告文本。2026 年 1 至 8 月研究者提交 85,520 份报告，为 2025 年全年的 8.4 倍；超过 190 万个符合条件的公开仓库启用 PVR，其中万人星标以上仓库启用率达 36.8%。  
  GitHub Blog · 2026-12-01 00:00

- [Port 的 Baruch Sadogursky 谈软件工厂为何需要的不只是工程审批](<https://tessl.io/blog/a-software-factory-needs-more-than-engineering-approval>)  
  Port 的 Baruch Sadogursky 在 AI Native DevCon 演讲《The Software Factory of Factories》中指出，软件工厂能自动生成并验证变更，却仍要等安全、运维、财务和产品部门决定能否上线。  
  Tessl：产品与工程博客 · 2026-12-01 00:00

- [Artificial Analysis 发布 Safety Index 安全评测指数](<https://artificialanalysis.ai/articles/artificial-analysis-safety-index>)  
  Artificial Analysis 发布 Safety Index，衡量模型在拒绝有害请求的同时仍回答无害请求的能力，并随附与 NVIDIA、Microsoft 等合作开发的企业模型风险分类法。  
  Artificial Analysis 完整文章（网页） · 2026-12-01 00:00

- [We're rolling out a new model training control for Search Services History.](<https://blog.google/products-and-platforms/products/search/search-services-history-controls/>)  
  Manage your Google data with a new setting that lets you opt out of AI training while keeping your Search, Maps, and…  
  Google AI · 2026-11-30 23:00

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [Netomi unlocks the agentic web for the enterprise](<https://openai.com/business/customer-stories/netomi-2026>)  
  Netomi’s Agentic Digital Experience Studio uses OpenAI’s frontier intelligence to shape a brand’s digital world as ea…  
  OpenAI · 2026-11-30 16:00

- [20VC: Why It's BS to Think You Can Pick Seed Managers \| Why an AI Crash Could Be the Best Thing for VC \| Why All Performance Metrics Under Five Years Are BS \| Why the Mega Platforms Have Won with David Clark @ VenCap](<https://thetwentyminutevc.libsyn.com/20vc-why-its-bs-to-think-you-can-pick-seed-managers-why-an-ai-crash-could-be-the-best-thing-for-vc-why-all-performance-metrics-under-five-years-are-bs-why-the-mega-platforms-have-won-with-david-clark-vencap>)  
  David Clark is Chief Investment Officer at VenCap, one of the leading fund of funds in venture. VenCap has committed…  
  20VC · 2026-11-30 15:07

- [PH今日热榜 \| 2026-11-30](<https://decohack.com/producthunt-daily-2026-11-30/>)  
  Voice Cursor：对着你的电脑说话，其他的交给它来处理。；Nashra：一个将你的专业知识转化为产品的中心；Skillland：代理技能，在安装之前就可以评分。  
  Product Hunt 中文 · DecoHack · 2026-11-30 15:00

- [蚂蚁 inclusionAI 开源 DocGallery：多跳视觉推理文档基准](<https://github.com/inclusionAI/DocGallery>)  
  蚂蚁 inclusionAI 在 GitHub 发布 DocGallery 基准代码，包含 120 份智能体生成源码渲染的文档（平均分辨率 7,655×6,106 像素）和 932 道需跨区域组合证据的多跳视觉推理题。  
  蚂蚁 inclusionAI：GitHub 新仓库 · 2026-11-30 14:40

- [Claude projects 在 Team 和 Enterprise 套餐开启 beta](<https://claude.com/blog/claude-projects-beta-on-team-and-enterprise>)  
  Anthropic 将重新设计的 projects 体验以 beta 形式带到 Team 和 Enterprise 套餐。每个项目有一个 coordinator 主对话，Claude 会把请求拆分到独立线程并行运行，云端线程可借助项目记忆在合上电脑后继续工作；旧项目更名为 classic projects 仍可使用，升级为可选且仅创建者能操作。  
  Claude：Blog（网页） · 2026-11-30 08:00

- [Cursor 并入 Grok Build：xAI 统一编程产品品牌](<https://grok.com/news/cursor-is-now-grok-build>)  
  官方宣布将 SpaceXSI 与 Cursor 的 AI 编程产品统一为 Grok Build 品牌：Cursor 成为 Grok Build 桌面应用，TUI 作为配套终端产品内置 Cursor 的 agent harness 和第三方模型，8 月 SpaceX 完成 Cursor 收购后双方团队合并。  
  Grok：News（网页） · 2026-11-30 08:00

- [191: 详解COINS和BIS算力新规：遏制中国前沿科技的三连招](<https://podcast.latepost.com/191>)  
  「扩大投资限制、审查远程高端算力、收紧芯片代工。」 1 个月内，美国政府连续出台两项新法规，进一步遏制中国前沿科技发展： 10 月 22 日，美国财政部发布 COINS 实施细则，美国投资机构受限投资的中国前沿领域，从原本的 3 个扩…  
  晚点聊 · 2026-11-30 07:00

- [E262｜Claude证明黎曼猜想背后：AI数学、Lean验证、与数学研究之美](<https://sv101.fireside.fm/276>)  
  过去几个月，AI在数学领域接连出手：今年9月，OpenAI给出Navier–Stokes方程的证明；10月，又放出722份AI生成的数学手稿。11月20日，Anthropic的数学家Levent Alpöge公开了他和Claude合作…  
  硅谷101 · 2026-11-30 07:00

- [BeingBeyond 发布 RA-RT：基于学习型异步技能调度的实时机器人 Agent](<https://research.beingbeyond.com/ra-rt>)  
  BeingBeyond 提出 RA-RT，让机器人在执行动作时由规划器并行决定下一步，解决逐技能等待导致的分钟级延迟。  
  BeingBeyond：具身智能研究 · 2026-11-30 00:00

- [If AI Can Do the Math, What Do the Mathematicians Do?](<https://a16z.simplecast.com/episodes/if-ai-can-do-the-math-what-do-the-mathematicians-do-OoSy9OFi>)  
  What’s it like to watch AI solve a problem you’ve spent years on? Researcher Ittai Abraham spent about two years work…  
  The a16z Show · 2026-11-29 01:03

- [20VC: Why ARR Per Employee is a BS Metric \| Message-Market Fit vs. Product-Market Fit: Why Founders Should Launch Broken Products \| The Biggest Mistakes Founders Make When Scaling Sales Teams with David Paffenholz, Juicebox](<https://thetwentyminutevc.libsyn.com/20vc-why-arr-per-employee-is-a-bs-metric-message-market-fit-vs-product-market-fit-why-founders-should-launch-broken-products-the-biggest-mistakes-founders-make-when-scaling-sales-teams-with-david-paffenholz-juicebox>)  
  David Paffenholz is the Co-Founder and CEO of Juicebox, one of Silicon Valley's fastest-growing AI startups. To date,…  
  20VC · 2026-11-28 15:07

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [年终总结1：极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [How Clay Builds GTM Agents — Jeff Barg, Head of AI](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_clay_builds_gtm_agents_jeff_barg_head_of_ai>)  
  Clay \( https://www.clay.com/ \) wants you to get about the same results whether you use its own agent or point Claude…  
  Latent Space · 2026-11-27 06:44

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [The Revolution vs The Renaissance — Thariq Shihipar, OpenAI](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/the_revolution_vs_the_renaissance_thariq_shihipar_openai>)  
  AI can make software cheap enough to produce by the thousand and still give you more time to make one thing feel righ…  
  Latent Space · 2026-11-26 06:28

- [E260｜黄仁勋归来之际，深聊英伟达、CoreWeave和算力信用市场](<https://sv101.fireside.fm/274>)  
  算力市场的“定心丸”，他回来了。 11月23日，黄仁勋回归英伟达重新出任CEO，英伟达股价开盘上涨30%，并带动美国AI市场短暂复苏；与英伟达关系密切的NeoCloud公司CoreWeave、Nebius、IREN股价也一度飙升超过2…  
  硅谷101 · 2026-11-25 07:30

[返回面板](../README.md) · [上一页](all-7.md) · [下一页](all-9.md) · 第 8 / 13 页
