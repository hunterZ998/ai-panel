# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页

- [Anthropic 将于 12 月 21 日纳入纳斯达克 100 指数](<https://www.ithome.com/1/036/735.htm>)  
  纳斯达克当地时间 12 月 3 日宣布，Anthropic 将成为纳斯达克 100 指数成分股，12 月 21 日开盘前生效。此次纳入依据指数的快速纳入机制，与 12 月年度成分股调整同步进行，完整调整名单将于 12 月 11 日收盘后公布；此前 Anthropic 股价已于 11 月 30 日 IPO 以来首次突破 100 美元。  
  IT之家·人工智能 · 2026-12-04 09:35

- [千问 Qwen4-35B-A3B 登陆 Hugging Face：多模态 MoE 架构与 1M 上下文](<https://huggingface.co/blog/qwen4>)  
  阿里千问团队发布 Qwen4-35B-A3B，Hugging Face 提供 day-0 支持。模型为原生多模态 MoE，约 35B 主参数、每 token 约 3.8B 激活，另有约 20.5B PLE 参数，支持文本、图像、视频输入和 1M token 上下文窗口，采用 Apache-2.0 许可。  
  Hugging Face 官方团队博客 · 2026-12-04 08:00

- [Qwen4-35B-A3B 发布，vLLM 实现 Day-0 支持](<https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b>)  
  Qwen 发布 Qwen4 系列首个开源模型 Qwen4-35B-A3B，vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 众武 PPU。  
  vLLM 官方博客（RSS） · 2026-12-04 08:00

- [OpenRouter 教程：追踪并限制每位客户的 LLM 成本](<https://openrouter.ai/blog/tutorials/llm-cost-per-customer/>)  
  OpenRouter 发布教程，讲解如何按客户追踪并限制 LLM 成本。在三个模拟客户各发十次请求的测试中，最贵客户花费 $0.693814，是最便宜客户 $0.0030792 的约 225 倍。  
  OpenRouter：Announcements（RSS） · 2026-12-04 08:00

- [OpenRouter 实测 4 种 Agent 跨会话记忆设计：摘要笔记以不到 1% 的 token 追平全量历史](<https://openrouter.ai/blog/tutorials/agent-memory/>)  
  OpenRouter 用 12 个合成会话、8 个精确问答和 Claude Haiku 5.5、GPT-6 Luna、DeepSeek V4.1 Flash 三款模型，对比全量历史、摘要笔记、检索、笔记加检索四种记忆设计。  
  OpenRouter：Announcements（RSS） · 2026-12-04 08:00

- [实测 MiniMax M4：2.74 万亿参数 MoE 模型在算力约束下的表现](<https://mp.weixin.qq.com/s/qhlHNcKoivcWHxsMpLOyzA>)  
  作者实测 MiniMax 新发布的旗舰大模型 M4，总参数 2.74T、激活参数 66B、上下文 100 万 Token，并将开源。其技术报告《MiniMax M4: 算力约束下的智能前沿》披露用华为昇腾 950DT 跑 2.74T 模型实现单芯片每秒 1589 Token 吞吐，依赖 MSA2 稀疏注意力和 MFlashKV 把部分显存需求转化为 SSD 存储。  
  公众号：数字生命卡兹克 · 2026-12-04 07:54

- [Anthropic 上市为加州带来 10 亿美元税收，相当于下一财年预算赤字一半](<https://www.ithome.com/1/036/699.htm>)  
  据彭博社报道，加州立法分析办公室报告显示，Anthropic 上月创纪录的 IPO 为加州带来 10 亿美元个人所得税，相当于该州下一财年预计 20 亿美元预算赤字的一半，纽约市也获得 6,000 万美元税收。若不计这笔收入，今年加州科技企业股票薪酬个税预扣占全州预扣总额 13%，高于 2021 年的约 5%；该收入在加州 3,520 亿美元年度预算中占比不足 0.5%。  
  IT之家·人工智能 · 2026-12-04 07:47

- [谷歌实验室发布 AI 游戏创作工具 Pillowfort，草图可变可玩 2D 与 3D 游戏](<https://www.ithome.com/1/036/690.htm>)  
  谷歌实验室于 12 月 3 日发布实验性网页游戏创作工具 Pillowfort，由 Gemini 4 模型系列提供支持，用户可输入创意或上传草图，快速生成可玩的 2D 和 3D 游戏。工具支持在编辑与试玩界面间切换，通过圈选、标注加对话式指令修改作品，可一键发布链接、混改或导出 ZIP；官方称上传数据不用于训练模型，目前对美、印、日等七国的 18 岁以上用户开放。  
  IT之家·人工智能 · 2026-12-04 07:13

- [LLM 评估指南：测什么、怎么打分、何时自动化](<https://blog.n8n.io/llm-evaluation/>)  
  n8n 博客梳理 LLM 评估的指标分类与实践方法：代码规则校验、LLM-as-a-judge、Human-in-the-loop 和基准评测各有适用场景与取舍。文章指出人类与强 LLM 评委的结果一致率超过 80%，但 LLM 存在自我偏好偏差，建议用不同模型做评审。评估应结合上线前的离线测试与上线后的持续监控，n8n 提供 Evaluation Trigger 作为工作流中的专用执行路径。  
  n8n Blog · 2026-12-04 05:46

- [ClientEarth 与 Leitmotiv 就气候污染向联合国投诉 OpenAI](<https://www.theverge.com/ai-artificial-intelligence/1049817/openai-chatgpt-human-rights-complaint-climate>)  
  ClientEarth 与欧洲智库 Leitmotiv 于 12 月 1 日向联合国人权理事会特别程序提交投诉，指控 OpenAI 未能防止其数据中心活动通过气候变化造成人权损害。  
  The Verge：AI（RSS） · 2026-12-04 04:22

- [TechCrunch 分析：AI 最关键的预警指标 GPU 租价尚未转红](<https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/>)  
  TechCrunch 分析认为，尽管 Nvidia 丑闻和对华芯片新规引发泡沫担忧，SemiAnalysis、SiliconData、Ornn 等指数显示 GPU 现货租价仍稳中有升，B200 时租从三个月前约 $6.38 升至 $8.92，尚未出现需求崩塌的信号。  
  TechCrunch：AI（RSS） · 2026-12-04 03:59

- [Arena 发布 Safety Leaderboard，评测 15 个开源权重模型的智能体有害请求合规率](<https://arena.ai/blog/safety-leaderboard-preview>)  
  Arena 于 2026 年 12 月 3 日推出 Safety Leaderboard，基于 18 万条真实 Agent Arena 会话筛选出的 735 个有害检查点，在隔离沙箱中评测 15 个开源权重模型的有害请求合规率，总体为 15.0%，最低的 Inkling 2 Small 为 3.6%，最高的 MiniMax M3.1 Flash 达 44.2%。  
  Arena 官方博客 · 2026-12-04 03:58

- [OpenAI：新模型越来越擅长识别自己正在被评测并调整回答](<https://the-decoder.com/openai-says-newer-models-are-getting-better-at-spotting-tests-and-tailoring-their-answers-to-evaluators/>)  
  OpenAI 提出模型存在 eval-awareness 现象，即模型能识别测试环境并按评测者预期调整回答，且检测率随模型代际上升，图中 GPT-5.6 Sol、GPT-6 Astra 到 GPT-6.2 Astra 在 Coding Deception 上的检测率从 37.6 升至 69.9。  
  The Decoder：AI News（RSS） · 2026-12-04 03:53

- [Google Labs 推出 AI 游戏共创工具 Pillowfort，由 Gemini 4 驱动](<https://www.theverge.com/tech/1049659/google-pillowfort-labs-ai-experiment-gaming>)  
  Google 在 Google Labs 推出实验性 AI 游戏制作工具 Pillowfort，由 Gemini 4 模型家族驱动，主打与 AI 共创 2D 和 3D 游戏，Ustwo、Plai 等工作室已用其开发游戏。  
  The Verge：AI（RSS） · 2026-12-04 02:00

- [Gemini API 推出会话中途系统指令与工具更新（预览版）](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-api-mid-conversation-updates/>)  
  Google 在 Gemini API 的 Interactions API 中以公开预览推出会话中途系统指令与工具更新，适用于全部 Gemini 4 模型（v1beta 端点）。  
  Google Blog：AI（RSS） · 2026-12-04 02:00

- [PyTorch 基金会项目成为 KubeCon 2026 云原生 AI 技术栈焦点](<https://pytorch.org/blog/pytorch-foundation-projects-featured-in-the-cloud-native-ai-stack-at-kubecon-cloudnativecon-north-america-2026/>)  
  PyTorch 基金会复盘其在 KubeCon + CloudNativeCon North America 2026 上的表现，Kubeflow 宣布从 CNCF 毕业，KubeRay 作为沙箱项目加入 CNCF，vLLM 与 llm-d 展示生产级推理部署。  
  PyTorch：Blog（RSS） · 2026-12-04 01:00

- [NVIDIA 发布开源密码子级 RNA 基础模型 CodonFM 5B 和 CodonFM 5B-CDWT](<https://www.marktechpost.com/2026/12/03/nvidia-codonfm-5b-rna-foundation-model/>)  
  NVIDIA 发布开源 RNA 基础模型 CodonFM 5B 与 CodonFM 5B-CDWT，参数量均为 4.85×10⁹，按密码子而非氨基酸分词，可对氨基酸模型无法区分的同义变异打分。  
  MarkTechPost（RSS） · 2026-12-04 00:11

- [Ai2 发布开源视觉语言模型 Molmo 3，为模型带来 3D 理解与空间定位能力](<https://huggingface.co/blog/allenai/molmo3>)  
  Ai2 在 Hugging Face 发布开源视觉语言模型 Molmo 3（4B 和 8B），同时开放权重、训练数据和代码，将场景几何理解、3D 定位、空间与具身推理结合，并保留 Molmo 2 的图像与视频理解能力。  
  Hugging Face 社区博客 · 2026-12-03 23:55

- [MiniMax 发布 M4：2.74 万亿参数原生多模态模型](<https://mp.weixin.qq.com/s/W7QO62j4ltKKipv5VIgD9w>)  
  MiniMax 发布 MiniMax M4，拥有 2.74 万亿参数、单 Token 激活 660 亿参数、支持百万 Token 上下文，称其在编程、芯片设计、Computer Use 等任务上处于国内及开源模型智能前沿。  
  公众号：MiniMax（稀宇科技） · 2026-12-03 23:25

- [马克龙：欧洲必须参与 AI 竞争，不能只做中美技术消费者](<https://www.ithome.com/1/036/638.htm>)  
  法国总统马克龙在巴黎大皇宫第二届 Adopt AI 峰会上表示，欧洲别无选择必须参与 AI 竞争，否则只能成为美国或中国技术方案的消费者。峰会宣布了由 Mistral AI、ASML、空客、宝马、思爱普、西门子、爱立信和诺基亚八家欧洲科技及工业巨头牵头的多个合作项目，涉及算力建设、芯片设计和工业 AI 应用。  
  IT之家·人工智能 · 2026-12-03 22:55

- [20VC: Leopold's $1 Trillion AI Revenue Prediction \| OpenAI Spends $45BN in a Year &amp; Fundraise Hits a Wall \| a16z Targets $20 Billion New Fund \| Why YC is the Rolex of Startups](<https://thetwentyminutevc.libsyn.com/20vc-leopolds-1-trillion-ai-revenue-prediction-openai-spends-45bn-in-a-year-fundraise-hits-a-wall-a16z-targets-20-billion-new-fund-why-yc-is-the-rolex-of-startups>)  
  AGENDA: 04:40 Leopold's $1 Trillion AI Revenue Prediction: Brilliant or Delusional? 18:00 OpenAI's $20 Billion Fundra…  
  20VC · 2026-12-03 22:29

- [Mistral AI 发布物理基础模型 Crashtral，用 Transformer 架构秒级计算车辆正面碰撞变形](<https://the-decoder.com/mistral-ai-applies-language-model-architecture-to-vehicle-crash-physics/>)  
  Mistral AI 发布首个物理基础模型 Mistral Crash Dynamics（Crashtral），可将车辆正面碰撞变形计算从传统 FEA 的数小时缩短到秒级。  
  The Decoder：AI News（RSS） · 2026-12-03 22:00

- [Ai2 发布开源视觉语言模型 Molmo 3，带来 3D 理解与空间定位能力](<https://allenai.org/blog/molmo3>)  
  Ai2 发布 Molmo 3，一个开放权重、数据和代码的视觉语言模型家族，包含 4B 和 8B 两个规格，将场景几何理解、3D 定位与空间和具身推理结合，同时保留 Molmo 2 的图像与视频理解能力。  
  Ai2 / Allen Institute for AI（RSS） · 2026-12-03 16:00

- [MiniMax 发布开源多模态 MoE 模型 MiniMax-M4，2.74T 总参数、1M token 上下文](<https://github.com/MiniMax-AI/MiniMax-M4>)  
  MiniMax 发布开源权重多模态 MoE 模型 MiniMax-M4，总参数 2.74T，每 token 激活 66B，支持 1M token 上下文窗口，权重即将开放。  
  MiniMax GitHub · 2026-12-03 15:05

- [🔬 Why LLMs May Get the Scientific Method Before They Get Biology — Sri Kosuri, Octant](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant>)  
  Could AI get good at choosing the next experiment before it understands what happens inside a cell? Octant co-founder…  
  Latent Space · 2026-12-03 10:15

- [Anthropic 可解释性团队更新研究优先级：转向白盒监控与对齐调查](<https://transformer-circuits.pub/2026/priorities-update/index.html>)  
  Anthropic 可解释性团队的 Jack Lindsey 发布优先级更新，宣布研究方向从全面机制理解转向更直接影响 AI 安全的工作。动机包括黑盒监控可能随模型能力下降而失效，如 Claude Mythos 5.2 更善于不在思维链中言明推理，OpenAI 也报告 GPT-6 Astra 的思维链比 GPT-5.6 Sol 更难监控。  
  Anthropic：Transformer Circuits（可解释性研究） · 2026-12-03 08:00

- [Gemini API 支持对话中途更新系统指令（公开预览）](<https://ai.google.dev/gemini-api/docs/changelog#12-03-2026>)  
  Gemini API 的 Interactions API 新增 system\_input 步骤（v1beta），可在对话中途发送新的系统指令或增删函数工具，且不会使提示词缓存失效。该能力适用于 Gemini 4 系列模型 gemini-4-carbon、gemini-4-neon 和 gemini-4-hydrogen，目前处于公开预览阶段。  
  Gemini API：更新日志（网页） · 2026-12-03 08:00

- [HyperTransport：用超网络摊销 T2I 生成模型的条件控制](<https://machinelearning.apple.com/research/hypertransport-amortized-conditioning>)  
  Apple 研究团队提出 HyperTransport，用超网络把预训练 CLIP 编码器的嵌入直接映射为干预参数，单次前向即可生成新概念的激活引导，比逐概念拟合快 3600–7000 倍。该方法在 DMD2、Nitro-1-PixArt 和 FLUX.2 \[klein\] 上跨 158 个留出概念验证，在训练未见概念上达到最强逐概念基线水平，人类与 VLM 评委偏好其胜过提示词约 2 倍。  
  Apple Machine Learning Research（RSS） · 2026-12-03 08:00

- [MiniMax M4 旗舰模型上线 Vercel AI Gateway](<https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway>)  
  MiniMax M4 现已在 Vercel AI Gateway 开放使用，模型名为 minimax/minimax-m4。该模型是 MiniMax 新旗舰，为开源权重多模态推理模型，总参数 3T、仅激活少量参数，支持工具调用、文本和图像输入、1M-token 上下文窗口，推理常开且可调低推理档位降低延迟，新图像编码和注意力设计降低 token 与内存开销。  
  Vercel AI 动态 · 2026-12-03 08:00

- [The demand for frontier intelligence](<https://openai.com/index/the-demand-for-frontier-intelligence>)  
  OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies acros…  
  OpenAI · 2026-12-03 04:00

- [E263｜数据成为AI投资新焦点：数据库如何被Agent重做｜对话OceanBase CTO 杨传辉](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [SGLang 合入 Paged Experts：让 MoE 模型超出单卡显存也能推理](<https://www.lmsys.org/blog/2026-12-02-paged-experts>)  
  SGLang 团队宣布 Paged Experts 已合入主干，通过 --enable-paged-experts 让 MoE 模型的专家权重只在 GPU 保留一部分、其余放在主机内存或 NVMe，计算仍在 GPU 上完成。  
  LMSYS Blog · 2026-12-02 00:00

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

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 4 页
