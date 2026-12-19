# 大模型

[返回面板](../README.md) · [上一页](model-3.md) · [下一页](model-5.md) · 第 4 / 5 页

- [DeepSeek V4.1 Flash 1214 上线 Vercel AI Gateway](<https://vercel.com/changelog/deepseek-v4-1-flash-1214-now-available-on-ai-gateway>)  
  DeepSeek V4.1 Flash 1214 现已上线 Vercel AI Gateway，12 月 14 日更新增强了智能体能力，长程任务完成更快，并支持并行工具调用。该模型还改进了 computer use，可在授权下读取屏幕、后台操作电脑并完成多步任务，也能在更少提示下构建完整项目，包括从视频重建 3D 动态场景。Zero Data Retention 将随更多供应商接入而提供。  
  Vercel AI 动态 · 2026-12-14 08:00

- [vLLM Ascend 在 Atlas 950 SuperPoD 上评测 DeepSeek-V4.1-Flash 解码](<https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash>)  
  vLLM Ascend 团队在 64 卡 Atlas 950 SuperPoD 上评测 DeepSeek-V4.1-Flash 解码，128K/1K 负载下 DEP64 达 6,604.65 output tok/s/NPU，较 DEP8 的 3,409.63 提升 93.7%。  
  vLLM 官方博客（RSS） · 2026-12-14 08:00

- [Simon Willison 实测 GPT-6.3 Astra 的视频与 3D 建模能力](<https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>)  
  Simon Willison 实测了 OpenAI 的 GPT-6.3 Astra，发现它在 2D 动画和 3D 建模上表现突出。Astra 用 6 张生成图配合自写的 C++ 动画引擎（1,635 行 C++、660 行 Python、158 行 JavaScript）做出 30 秒视频，还用 Blender 生成了 130MB 的 Kākāpō 鹦鹉 3D 场景。  
  Simon Willison 博客 · 2026-12-14 06:16

- [Zyphra 将 ZOE 扩展至 AWS Trainium2：gpt-oss-120b 推理与 82B MoE 训练优化](<https://www.zyphra.com/our-work/inference-and-training-on-aws-trainium2>)  
  Zyphra 通过软硬件协同设计将 ZOE 优化引擎扩展到 AWS Trainium2，在 gpt-oss-120b 上把 8K 提示的 TTFT 降低 9.4x，128 并发吞吐达 5,895 tokens/s，单位输出 token 成本下降 91%。其自研 82B MoE 模型配合 TSP 并行方案，训练 MFU 达 47.0%，持续功耗节流下仍保持 40.3%。  
  Zyphra Research（网页） · 2026-12-14 00:00

- [哪些 token 会导致涌现性失对齐？](<https://blog.eleuther.ai/em-tokens/>)  
  EleutherAI 的研究用影响函数定位训练数据中引发涌现性失对齐（EM）的单个 token：屏蔽得分最高的 20% 回复 token 可消除大部分 EM，效果远好于删除整篇文档。EM 变化可由被屏蔽 token 的影响总和预测，且部分 token 得分可跨模型迁移；表示确定或绝对化的词得分高，模糊限定词得分低。  
  EleutherAI：Blog · 2026-12-14 00:00

- [Artificial Analysis 发布 ATLAS-Finance 金融建模评测：GPT-6.3 Astra 通过率最高但仅 29.3%](<https://artificialanalysis.ai/articles/atlas-finance-aa>)  
  Artificial Analysis 发布 ATLAS-Finance 金融建模评测，用 100 个 Excel 建模任务测试 17 个模型，每个模型尝试 3 次。  
  Artificial Analysis 完整文章（网页） · 2026-12-14 00:00

- [如何为你的 Agent 定制领域评测指标](<https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/>)  
  Google 介绍如何为 coding agent 定制领域评测指标：先用内置 AutoRater 快速分诊，再针对任务规则、业务约束和边界情况编写 Python 检查与分步 LLM judge，并用人工标注校准。  
  Google Developers Blog（RSS） · 2026-12-14 00:00

- [NVIDIA TensorRT LLM 在 Vera Rubin 上取得 MLPerf v6.1 RL 训练最快成绩](<https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/>)  
  NVIDIA 公布，在 MLPerf Training v6.1 的 Qwen3.5 397B GRPO 基准中，以 TensorRT LLM 作为 rollout 引擎的提交在 Vera Rubin 56、64 和 1,024 GPU 规模上取得最快训练时间。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-14 00:00

- [DeepSeek-V4.1-Flash-1214 发布，强化 Computer Use 与并行工具调用](<https://api-docs.deepseek.com/zh-cn/updates/#deepseek-v41-flash-1214-%E6%9B%B4%E6%96%B0>)  
  DeepSeek 发布 DeepSeek-V4.1-Flash-1214，网页端、APP 与 API 已同步更新，API 调用方式与价格不变，仍用 deepseek-flash 访问。  
  DeepSeek：API 更新日志 · 2026-12-14 00:00

- [LlamaIndex 解析训练数据：如何规模化获取高质量标注](<https://www.llamaindex.ai/blog/training-data-high-quality-labels-at-scale>)  
  LlamaIndex 梳理文档解析训练数据的标注方法演进：从 NIST 人工核对约 30 万个字符，到 PubLayNet 用 PDF 与 XML 匹配获得超 36 万页标注，再到用教师模型起草、VLM 审核、人工只处理最难页面。文章指出瓶颈已从标注更多数据转向准确标注解析器仍会失败的罕见案例，并称 OCRia-1 的训练数据结合了这三种方法。  
  LlamaIndex：产品、工程与评测 · 2026-12-14 00:00

- [GPT-6.3 Astra 用 20 分钟学会操作微缩胶片扫描仪](<https://the-decoder.com/gpt-6-3-astra-learned-to-run-a-robotic-microfilm-scanner-in-20-minutes/>)  
  历史学家 Mark Humphries 测试发现，OpenAI 的 GPT-6.3 Astra 通过 Computer Use 在约 20 分钟内学会操作 ScanPro 3000 微缩胶片扫描仪，能前后卷片并调整焦距、缩放、亮度和对比度，还自行编写脚本并生成可复用的“skill”。  
  The Decoder：AI News（RSS） · 2026-12-13 22:35

- [Todd：难以评估的开放式任务并非 AI 的永久壁垒](<https://the-decoder.com/messy-open-ended-tasks-might-not-be-the-permanent-wall-for-ai-that-critics-expect/>)  
  Benjamin Todd 分析可验证任务后认为，难以评估的任务并非 AI 无法逾越的障碍，主要需要更复杂的反馈、更多数据和算力。他依据 Redwood Research 的 LMCA 基准推算，AI 或于 2028 年初在哲学推理上达到人类专家水平；METR 数据显示，自 2024 年起模型可完成任务时长每 3 至 5 个月翻倍。  
  The Decoder：AI News（RSS） · 2026-12-13 21:22

- [DeepSeek 拟以 2500 亿美元估值 IPO，OpenAI 在上海设立供应链子公司](<https://www.recodechinaai.com/p/deepseek-eyes-250b-ipo-openais-chinese>)  
  DeepSeek 计划在 2 月 6 日前提交上海 IPO 申请，目标估值 2500 亿美元，约为其 10 月融资后 900 亿美元估值的近三倍，公司尚未确认。OpenAI 于 10 月 12 日在上海自贸区注册全资子公司奥链，注册资本 50 万元，用于支持其硬件供应链。阿里则把千问办公、钉钉、Qoder 和灵羊整合进新设的企业 AI 事业部。  
  Recode China AI（RSS） · 2026-12-13 20:15

- [LLM 如何训练：从原始网页文本到推理模型的完整流程指南](<https://www.marktechpost.com/2026/12/13/how-llms-are-trained/>)  
  MarkTechPost 发布分步指南，梳理 LLM 从原始网页文本到推理模型的 7 个训练阶段：数据清洗、分词、架构、预训练、mid-training、SFT 与偏好/RL 训练。  
  MarkTechPost（RSS） · 2026-12-13 19:27

- [FDFO：面向流式图像生成器的有限差分流优化 RL 后训练方法](<https://bair.berkeley.edu/blog/2026/12/13/fdfo/>)  
  David McAllister 等人提出 Finite Difference Flow Optimization（FDFO），一种用于扩散/流式图像生成器的在线 RL 后训练算法，通过采样成对轨迹并沿更优图像方向拉动流速度来降低更新方差。作者称 FDFO 比现有方案收敛更快、奖励更高、伪影更少，并已发布论文与代码。  
  BAIR：Berkeley AI Research Blog · 2026-12-13 17:00

- [MiniMax M Plan 订阅上线 DeepSeek Flash 模型](<https://www.ithome.com/1/041/188.htm>)  
  MiniMax 宣布 M Plan 订阅套餐即日起支持自部署的 DeepSeek-V4.1-Flash 模型，可在 MiniMax Code 及任何 Agent 工具中直接使用，面向全档位开放。  
  IT之家·人工智能 · 2026-12-13 16:34

- [华为昇腾：DeepSeek 全链路适配，MiniMax、智谱、Kimi 跟进](<https://www.ithome.com/1/041/169.htm>)  
  华为昇腾在 2026 昇腾开源软件大会后接受采访称，与 DeepSeek 的合作已覆盖训练加速算子、通信算子到推理部署的全链路，并联合推出含训练与推理两类加速能力的开源算子库。MiniMax、智谱、Kimi 等头部模型厂商也已启动类似全链路适配。昇腾还提出“国芯训国模”倡议，并称 CANN 非华为开发者代码贡献占比已超 50%。  
  IT之家·人工智能 · 2026-12-13 15:17

- [傅盛用GPT-6.3五分钟做出网页版《王者荣耀》，称已全面换用](<https://www.ithome.com/1/041/165.htm>)  
  猎豹移动CEO傅盛发文分享上手GPT-6.3的体验：让它做网页版《王者荣耀》只用了5分钟，五个英雄可选、5V5人机对战、小地图、摇杆、三个技能、防御塔和击杀播报等基本战斗系统齐全，英雄立绘、地图和技能图标也由模型自带图片能力绘制。他称已全面换成GPT-6.3使用，接下来会认真测一轮并继续完善这个游戏。  
  IT之家·人工智能 · 2026-12-13 15:06

- [PH今日热榜 \| 2026-12-13](<https://decohack.com/producthunt-daily-2026-12-13/>)  
  Weaver：您主动的人工智能助手，用于处理电子邮件和消息。；GPT-6.3 Astra：OpenAI的新旗舰产品，能够看、听，并且长时间工作。；Tabifai：人工智能可以构建和修复你的网页抓取工具。  
  Product Hunt 中文 · DecoHack · 2026-12-13 15:00

- [OpenAI 开发者演示如何用 GPT-6.3 Astra 打造带全局光照的浏览器写实游戏 Afterlight](<https://developers.openai.com/blog/building-afterlight-with-astra>)  
  OpenAI 开发者分享用 GPT-6.3 Astra 在 Codex 中从零构建浏览器第一人称写实场景 Afterlight 的过程，重点是让 Astra 从第一性原理实现全局光照，并用 Three.js、C++ path tracer、GLSL 着色器和 WebGPU HDR 输出搭建引擎。  
  OpenAI Developers：Blog（网页） · 2026-12-13 15:00

- [公开一个用GPT 6.3 Astra跑高精度3D的新技巧](<https://mp.weixin.qq.com/s/q2bgdiu4bqriaV7K6l8p3A>)  
  作者分享了一套用GPT 6.3 Astra做高精度3D的提示词技巧：放开单文件体积限制，用Blender建几十万面高模、Cycles烘焙光影后经Meshopt压缩交给Three.js实现60帧实时渲染。提示词还要求先确认不可覆盖的原文件、每轮录制带音轨预览复盘，并启动多个子Agent从材质、穿模、音画卡点、排版四方面挑错迭代。  
  公众号：卡尔的AI沃茨 · 2026-12-13 14:21

- [OpenAI 发布 GPT-6.3 Astra：Terminal-Bench 4.1 得 67.3%，价格不变](<https://www.marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release/>)  
  OpenAI 发布旗舰模型 GPT-6.3 Astra，接替 GPT-6.2 Astra，API 价格不变（$8/$40 每 1M tokens），上下文窗口 1,050,000 tokens。  
  MarkTechPost（RSS） · 2026-12-13 11:17

- [DeepSeek、Kimi、MiniMax 等多家大模型厂商与华为昇腾达成合作](<https://www.ithome.com/1/041/108.htm>)  
  2026 昇腾开源软件大会上，多家大模型厂商围绕算子、推理、训练适配及超节点与昇腾展开合作。MiniMax M4 联合昇腾创新 MSA2 及 MFlashKV 技术，单 Token 所需 KV 容量下降 4 倍；K3.1 Pro 已在昇腾超节点完成 0Day 推理适配。昇腾还与开放原子开源基金会、中国信通院等发起开源软件生态共建倡议。  
  IT之家·人工智能 · 2026-12-13 10:53

- [《黑神话：悟空》制作人冯骥评 GPT-6.3 Astra：真正的大冲击还远远没有开始](<https://www.ithome.com/1/041/099.htm>)  
  《黑神话：悟空》制作人冯骥发文谈 OpenAI GPT-6.3 Astra 使用感受，称其过程输出是降维打击，并判断由于算力产能与组织惯性，前沿 AI 覆盖率仍低，真正的大冲击远未开始。  
  IT之家·人工智能 · 2026-12-13 10:03

- [OpenAI 详解 Codex 持续模式：GPT-6.3 Astra 可自主推进多步骤任务](<https://www.ithome.com/1/041/080.htm>)  
  OpenAI 详解 Codex 的“持续模式”（Persistent Mode），该模式随 GPT-6.3 Astra 一同推出，让 Codex 无需每步等待提示词即可长时间自主迭代推进目标。该功能默认关闭，需在 ChatGPT 桌面应用设置中开启，激活后推理强度固定；休眠等待期间不消耗 Token，但部分任务可能消耗更多 Token、更快触及额度上限。  
  IT之家·人工智能 · 2026-12-13 08:22

- [OpenAI、Anthropic 前安全员工加入 Encode，推动前沿 AI 立法](<https://www.ithome.com/1/041/079.htm>)  
  前 Anthropic 员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 加入非营利组织 Encode，为 AI 政策提供技术建议，并推动加州 SB 27 等法案限制前沿 AI 研发算力。两人称前东家将竞争置于安全之上；OpenAI 反驳称管理层曾两次暂停前沿模型训练，并因 GPT-6.1 Astra 未达安全标准推迟发布。  
  IT之家·人工智能 · 2026-12-13 08:10

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [OpenAI 详解 Codex Persistent Mode：让 GPT-6.3 Astra 无需反复提示持续工作](<https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/>)  
  OpenAI 详解随 Astra 6.3 模型推出的 Codex Persistent Mode，该模式让 Codex 围绕目标自行持续迭代，不必每一步都等待新提示。  
  The Decoder：AI News（RSS） · 2026-12-13 02:41

- [LangChain 如何用 LangSmith 把 Robin 智能体单线程成本降 42%](<https://www.langchain.com/blog/second-frontier-of-intelligence>)  
  LangChain 复盘了用 LangSmith 为内部通用智能体 Robin 做模型路由的实践：按每条线程首条消息判断任务是否开放，开放任务交给 Claude Opus 5.5，明确任务交给 GPT-6.1 Sol。  
  LangChain：Blog（RSS） · 2026-12-13 02:30

- [OpenAI 11月营收目标大面积未达成，增长明显放缓](<https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/>)  
  据《华尔街日报》报道，OpenAI 11月多数营收目标未达成，企业产品销售额差 42%，企业客户销售环比仅增 1%，消费者业务增 6%，年化营收约 500 亿美元。放缓可能原因是年内降价和 GPT 6.2 反响平平，公司希望刚发布的 6.3 Astra 能扭转局面。  
  TechCrunch：AI（RSS） · 2026-12-13 01:27

- [OpenAI公布ChatGPT单次查询能耗与用水数据，被指回避数据中心真实影响](<https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures>)  
  OpenAI本周发布技术报告和博客，称单次ChatGPT查询中位耗电0.33瓦时、用水0.002毫升，平均耗电2.9瓦时、碳排放1.5克CO₂当量。报告承认这些数字只衡量单次查询，不含模型训练、芯片制造和数据中心建设，也未反映对社区的具体影响。OpenAI表示因租用算力而缺乏社区层面数据，未来自建数据中心将披露用水用电信息。  
  The Verge：AI（RSS） · 2026-12-13 01:24

- [Every 通讯：让 AI 智能体从错误中学习的三步方法](<https://every.to/context-window/why-your-ai-skills-don-t-scale-63b77ffd-fc87-4eaf-bff1-c4e2da94f490>)  
  Every 企业 AI 采用负责人 Natalia Quintero 提出三步法，帮助团队共享 AI 使用捷径，其中一名成员借此把客户每月 160 小时的工作流压缩到几分钟。运营负责人 Arielle Shipper 分享让智能体给自己打分、每周生成报告卡、并把每次纠正转化为一条规则的循环。本期还包含 GPT-6.3 Astra 体验、关于上下文管理与 AI 估值的讨论。  
  Every：最新文章（网页） · 2026-12-13 00:00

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

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

[返回面板](../README.md) · [上一页](model-3.md) · [下一页](model-5.md) · 第 4 / 5 页
