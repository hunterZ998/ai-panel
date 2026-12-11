# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页

- [Together AI 实测 Kimi K3.1 Pro API：定价、缓存与代码示例](<https://www.together.ai/blog/kimi-k3-1-pro-api>)  
  Together AI 发布 Kimi K3.1 Pro 的 API 使用指南，模型已在其 Serverless Inference 上线，模型字符串为 moonshotai/Kimi-K3.1-Pro，定价为输入每 1M token $2.00、缓存输入 $0.20、输出 $10.00。  
  Together AI 研究与产品博客（RSS） · 2026-12-07 08:00

- [vLLM Sleep 升级：休眠后每卡仅剩 3 MiB，把整块 GPU 让给训练器](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>)  
  vLLM 联合 NVIDIA 和阿里云把 colocated RL 场景下的 sleep 模式占用从最忙 GPU 的 16,730 MiB 降到 3 MiB，测试配置为 DeepSeek-V4.1-Flash DP4EP4，运行在 GB300 节点（driver 610）。  
  vLLM 官方博客（RSS） · 2026-12-07 08:00

- [OpenRouter 实测对比 DeepSeek V4.1 Flash 与 Claude 5.5 的编码成本与质量](<https://openrouter.ai/blog/insights/deepseek-vs-claude/>)  
  OpenRouter 基于 Claude Code 真实会话和一项账本编码任务对比 DeepSeek 与 Claude。10 到 49 轮会话的中位成本为 DeepSeek V4.1 Flash 1017 $0.027、Claude Haiku 5.5 $0.043、Sonnet 5.5 $0.53、Opus 5.5 $1.33；五个模型均通过全部 10 个隐藏测试。  
  OpenRouter：Announcements（RSS） · 2026-12-07 08:00

- [中国电信基于昇腾超节点训练千亿参数 MoE 大模型 Xing4.1-Preview 并开源](<https://www.ithome.com/1/037/804.htm>)  
  中国电信于 12 月 4 日发布星辰大模型新成员 Xing4.1-Preview，基于华为昇腾 A3 超节点训练并已开源。模型总参数 285B、推理激活 17B，原生支持 1M 上下文，采用 MoE+MLA+DSA 技术路线，45 层宽浅结构使训练吞吐提升约 10%，智能体与代码场景 Token 数量分别减少 16% 和 23%，端到端吞吐效率提升 15%–30%。  
  IT之家·人工智能 · 2026-12-07 07:17

- [Manus 2.0 登顶 DesignArena 幻灯片排行榜](<https://manus.im/zh-cn/blog/manus-design-arena-slides>)  
  Manus 2.0 在 Intelligence 发布的 12 月 7 日 DesignArena 幻灯片排行榜中位列综合第一，Elo 评分 1315，领先 Claude Code 中的 Claude Opus 5.5（1311）、Playyy（1285）和 Gamma 5（1248）。  
  Manus：Blog（网页） · 2026-12-07 00:00

- [MiniMax CEO IO 演讲全文：从 MiniMax-M3 的挫败到 M4 重回开源前沿](<https://www.minimax.io/blog/dare-to-dream>)  
  MiniMax 联合创始人兼 CEO IO 在 MiniMax Open Day 发表主题演讲，复盘 M3 失败原因（全公司只有一个部门做 LLM）与 M4 重回中国开源前沿的过程。  
  MiniMax：Blog（网页） · 2026-12-07 00:00

- [斯坦福研究：AI 模型或正构建柏拉图式共享事实世界](<https://the-decoder.com/ai-models-may-be-building-platos-vision-of-one-shared-factual-world/>)  
  斯坦福研究者在不重新训练两个模型的情况下，将某些内部信号从一个语言模型迁移到另一个，实验覆盖 8 个模型家族共 12 个模型、参数量 1.5B 至 27B。该研究目前属于基础研究，未来或让 AI 模型更易共享知识、互相帮助回忆事实。  
  The Decoder：AI News（RSS） · 2026-12-06 19:10

- [闫俊杰：MiniMax 发明稀疏注意力机制 MSA，将 KV 计算放入 SSD](<https://www.ithome.com/1/037/750.htm>)  
  MiniMax 创始人闫俊杰在伙伴日透露，公司新发布的 M4 大模型是当前国内最好的模型，但内部评分仅 50 分。为应对国内 HBM 短缺，MiniMax 发明了稀疏注意力机制 MSA，并把 KV 的计算放到 SSD 里。他还表示 MiniMax 很早就跑通了异构算力，不同专家模型可跑在不同算力上。  
  IT之家·人工智能 · 2026-12-06 18:16

- [摩尔线程完成 2 万卡 MTT S5000 交付，智算集群点亮用于大模型训练](<https://www.ithome.com/1/037/721.htm>)  
  摩尔线程公告称，MTT S5000 全功能 GPU 累计 20,000 卡订单已全部完成交付，应用于终端客户主导建设的大型智算集群。该集群已全部上架、点亮，后续主要用于大模型训练并支持推理任务，公司称这是其智算 GPU 产品截至目前单体智算集群层面最大规模批量交付。  
  IT之家·人工智能 · 2026-12-06 17:48

- [MiniMax 创始人闫俊杰：下一代视频模型是智能的视觉表达层](<https://www.ithome.com/1/037/719.htm>)  
  MiniMax 创始人闫俊杰在 MiniMax 伙伴日表示，下一代视频模型是智能的视觉表达层，可将 DiT 架构视为能与语言模型交互的可视化工具。他透露开源视频模型 H3 开放权重仅 4 个月，累计下载量已突破 2 亿次，近 30 天平均下载速度约 26 次/秒。H3 已衍生 1893 个仓库，被全球超过 100 家高校和实验室采纳。  
  IT之家·人工智能 · 2026-12-06 17:37

- [公安部网安局通报 2026 年 AI 大模型监督检查情况，超六成企业训练数据环节存在问题](<https://www.ithome.com/1/037/692.htm>)  
  公安部网安局通报 2026 年针对已备案 AI 大模型和服务的监督检查情况，发现超六成企业在训练数据来源、标注、使用等环节存在问题，200 余款 AI 服务未落实网络安全等级保护制度。通报指出多数主体防护资源集中在模型输出内容层面，缺乏对数据流转和使用的可验证管控，并建议压实应用层备案责任、推动制度落地、坚持关口前移和全链路数据留痕。  
  IT之家·人工智能 · 2026-12-06 15:39

- [天思智慧推出国产 AI 计算终端 E310 星核 Pro AI 智算盒，基于海光 1000 系列 CPU](<https://www.ithome.com/1/037/681.htm>)  
  天思智慧（SKYSI）12 月 5 日宣布推出国产 AI 计算终端 E310 星核 Pro AI 智算盒，基于海光 1000 系列 CPU，可通过扩展槽安装后摩智能国产算力加速卡。  
  IT之家·人工智能 · 2026-12-06 14:56

- [SiPearl 与 Axelera AI 共推欧洲首款主权 AI 专用服务器，结合 Rhea1 CPU 与 Europa AIPU](<https://www.ithome.com/1/037/677.htm>)  
  SiPearl 与 Axelera AI 发布欧洲首款主权人工智能专用服务器，结合 SiPearl 的 Rhea1 CPU 与 Axelera AI 的 Europa AIPU。Rhea1 基于台积电 6nm 工艺、拥有 80 个 Arm Neoverse V1 内核，Europa 单体具备 629 TOPS 的 INT8 AI 算力。该服务器将于数日内首批交付，全面上市在 2027 年。  
  IT之家·人工智能 · 2026-12-06 14:42

- [MiniMax 闫俊杰：M4 重回前沿靠的是明确“首先是一家大模型公司”](<https://www.ithome.com/1/037/674.htm>)  
  MiniMax 12 月 6 日举办 2026 伙伴日活动，创始人兼 CEO 闫俊杰表示近期发布的 M4 可能是目前国内最好的模型，并复盘 M3 表现不佳后公司重构组织、技术与 Infra，全公司投入大语言模型研发。  
  IT之家·人工智能 · 2026-12-06 14:31

- [Qwen 发布 Search-ASR 模型，通过联网搜索纠正常规 ASR 的实体拼写错误](<https://github.com/QwenAudio/Search-ASR>)  
  Qwen 团队基于 Qwen3-Omni-30B-A3B-Instruct 发布 Search-ASR，让语音识别学会何时联网搜索并核验新兴和长尾实体拼写。相比 Qwen3-Omni，英文 WER 降低 53.1%，中文 CER 降低 25.5%，在六项实体指标上超过所有被评测的开源基线。  
  通义 QwenAudio · 2026-12-06 13:41

- [alphaXiv 2026 年度 Top 100 论文预览：NeurIPS 2026 看点](<https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/>)  
  alphaXiv 团队为 NeurIPS 2026 选出年度 Top 100 论文，并逐类解读亮点。入选工作包括用代码检视长输入的 Recursive Language Models、探索监督微调上限的 Finetuning with Sampling，以及 KV cache 大幅缩小的 DeepSeek-V4.1-Flash。推理方向还涉及 DFlash 扩散草稿与 DSpark 负载感知验证。  
  Latent Space（RSS） · 2026-12-06 13:37

- [Latent Space 与 alphaXiv 盘点 2026 年 Top 100 论文：NeurIPS 2026 前瞻](<https://latent.space/p/top_100_papers_of_2026_neurips_2026_preview_with_alphaxiv/>)  
  Latent Space 与 alphaXiv 团队在 NeurIPS 2026 前各选出一篇 2026 年值得读的论文，最终给出四篇：Recursive Language Models（Daniel 与 swyx 同时选中）、Finetuning with Sampling、LeJEPA 和 MiMo-V2.6。  
  Latent Space（RSS） · 2026-12-06 13:37

- [Amazon 开源 Chronos-3 时序基础模型，支持文本引导预测](<https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/>)  
  Amazon 发布第三代开源时序基础模型 Chronos-3，权重以 Apache 2.0 提供 5 个规格（25M 到 1.5B 参数），上下文达 32,768 步。  
  MarkTechPost（RSS） · 2026-12-06 12:15

- [字节跳动朱文佳称国产芯片或为大规模 AI 训练提供关键支撑](<https://www.ithome.com/1/037/614.htm>)  
  在 12 月 3 日北京的 2026 字节跳动奖学金颁奖典礼上，字节跳动大模型后训练负责人朱文佳表示公司目前与 Frontier Labs 有较大差距，同时认为未来国产卡可能为大规模 AI 训练提供关键支撑。  
  IT之家·人工智能 · 2026-12-06 11:03

- [Vectoral 分享运行 LLM 蜜罐网络的实测发现：四周捕获 426,832 次请求](<https://vectoral.com/blog/llm-honeypot-network>)  
  Vectoral 团队部署了仿 LiteLLM、vLLM 和 Ollama 未鉴权配置的诱饵服务器，四周内记录到 426,832 次请求，来自 11,312 个 IP。约 76.5% 的请求是模型列表和健康检查等探测，7.5% 在搜寻 .env、云凭据等机密文件，还有尝试读取 /etc/shadow 创建模型和替换底层模型的攻击，最活跃的恶意请求在上线 5 小时内就到达。  
  Hacker News：AI 热帖 · 2026-12-06 03:00

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

- [20VC: Why New Chip Companies are Uninvestable &amp; World Models Are Overrated \| Why Foundation Model Companies Are a Race to the Bottom \| How I Lost Billions Missing Out on Investing in Cursor with Richard Socher @ Recursive](<https://thetwentyminutevc.libsyn.com/20vc-why-new-chip-companies-are-uninvestable-world-models-are-overrated-why-foundation-model-companies-are-a-race-to-the-bottom-how-i-lost-billions-missing-out-on-investing-in-cursor-with-rich-socher-recursive>)  
  Richard Socher is the Co-Founder and CEO of Recursive Superintelligence, building AI that improves itself, with $650M…  
  20VC · 2026-12-05 23:24

- [StepFun Step 5 上线 Together AI：1M 上下文、定价与代码示例实测](<https://www.together.ai/blog/step-5-api>)  
  Together AI 介绍如何在 Serverless Inference 上以 stepfun-ai/Step-5 调用 StepFun 的 Step 5 模型，含 1M token 上下文、文本与图像输入和函数调用。  
  Together AI 研究与产品博客（RSS） · 2026-12-05 08:00

- [METR 解读 OpenAI 模型困惑度趋势断点与 ECI、MCI 能力指标不一致的原因](<https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/>)  
  METR 提出一种解释：OpenAI 模型困惑度出现明显趋势断点，但 ECI、MCI 等智能体能力指标未同步出现，原因在于模型利用多个输出 token 的能力存在差异。其拟合模型显示，基础模型 log-perplexity 每下降 0.05 或典型输出 token 增加 4.2 倍，可带来约 10 个 ECI 点的提升。该框架也被用于分析 Anthropic 的 loss 指标。  
  METR：Notes（网页） · 2026-12-05 00:00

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

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [E260｜黄仁勋归来之际，深聊英伟达、CoreWeave和算力信用市场](<https://sv101.fireside.fm/274>)  
  算力市场的“定心丸”，他回来了。 11月23日，黄仁勋回归英伟达重新出任CEO，英伟达股价开盘上涨30%，并带动美国AI市场短暂复苏；与英伟达关系密切的NeoCloud公司CoreWeave、Nebius、IREN股价也一度飙升超过2…  
  硅谷101 · 2026-11-25 07:30

- [E259｜机械神教与反人性策略：华尔街量化巨头的AI之路](<https://sv101.fireside.fm/273>)  
  华尔街最低调、最赚钱的那一批量化交易巨头，也是这一轮AI浪潮里囤算力、抢人才、投资AI实验室最凶猛的那一批。 他们不靠市场趋势赚钱，而是靠波动和速度在毫秒间争夺价差。和大家印象中西装革履的金融人士并不一样，这些公司里的人可能是一群数学…  
  硅谷101 · 2026-11-23 07:00

- [20VC: The State of Compute: What Everyone Needs to Know \| Why Neo-Clouds are Great Businesses \| What Everyone Is Missing About GPU Prices? \| How AI Infrastructure Investors Will Win with Kush Bavaria, Co-Founder @ Ornn](<https://thetwentyminutevc.libsyn.com/20vc-the-state-of-compute-what-everyone-needs-to-know-why-neo-clouds-are-great-businesses-what-everyone-is-missing-about-gpu-prices-how-ai-infrastructure-investors-will-win-with-kush-bavaria-co-founder-ornn>)  
  Kush Bavaria is the Co-founder and CEO of Ornn, building the financial market for AI compute. Ornn helps companies pr…  
  20VC · 2026-11-21 22:50

- [An Extraordinary Journey: Celebrating Anthropic’s IPO](<https://menlovc.com/perspective/an-extraordinary-journey-celebrating-anthropics-ipo/>)  
  What a special moment for Dario, Daniela, and the spectacular team at Anthropic. Congratulations\! In just over five y…  
  Menlo Ventures · 2026-11-20 00:50

- [20VC: Will Jensen Return to NVIDIA \| Anthropic Set for Largest IPO of All Time \| Kalshi, Mercor &amp; Fractile: Mega-Rounds Continue](<https://thetwentyminutevc.libsyn.com/20vc-will-jensen-return-to-nvidia-anthropic-set-for-largest-ipo-of-all-time-kalshi-mercor-fractile-mega-rounds-continue>)  
  AGENDA: 00:00 Nvidia's $600B Wipeout: Pressure Mounts for Jensen's Return 14:00 Anthropic's $1.4T IPO: A New Record f…  
  20VC · 2026-11-19 15:07

- [189: Geodesic顾全全：预训练有点“无聊”了，但用scaling改变AI制药才刚开始](<https://podcast.latepost.com/189>)  
  「The best model is yet to come, scaling continues.（最好的模型尚未到来，规模化仍在继续。）」 今年 6 月 ，顾全全发推宣告离开字节，推文的最后一句如此写道。 这句话串起了他在字节 3…  
  晚点聊 · 2026-11-19 08:00

- [⚡️Anthropic: Know Before You IPO — Tanay Jaipuria, Wing VC](<https://www.youtube.com/watch?v=wX8nDtGIfYA>)  
  Watch the full show on YouTube: https://www.youtube.com/watch?v=wX8nDtGIfYA  
  Latent Space · 2026-11-19 04:00

- [188: 黄仁勋闪电离职之后：英伟达、AI 基建、中美竞争和算力江湖](<https://podcast.latepost.com/188>)  
  「世间万物都与性有关，除了性本身。性关乎权力。」 2026 年 11 月 12 日，英伟达宣布，创始人兼 CEO 黄仁勋辞去公司总裁、首席执行官及董事职务，即刻生效。CFO Colette Kress 被任命为临时 CEO，董事会则启…  
  晚点聊 · 2026-11-15 12:15

- [20VC: Jensen Huang Investigation: What Happens Now \| Sequoia Leave London, Close Scout Program and End Evergreen Fund \| NASDAQ Loses $2.5TRN in 24 hours \| Anthropic targets $1.4TRN IPO valuation](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-investigation-what-happens-now-sequoia-leave-london-close-scout-program-and-end-evergreen-fund-nasdaq-loses-25trn-in-24-hours-anthropic-targets-14trn-ipo-valuation>)  
  AGENDA: 03:47 Sequoia exits London and ends its scout program 14:46 Nvidia board opens inquiry into Jensen Huang 21:5…  
  20VC · 2026-11-12 15:07

- [英伟达董事会宣布调查黄仁勋/Anthropic启动上市路演，估值缩水1万亿/谷歌最强模型开放](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651116032&idx=1&sn=fb40be8c5739a6cc4bb81c5b44b3ca3f>)  
  APPSO · 2026-11-11 09:00

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页
