# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页

- [Claude Science 并入 Claude 网页和桌面端](<https://claude.com/blog/claude-science-easier-to-use-and-share>)  
  Anthropic 将 Claude Science 从独立应用并入 Claude 网页和桌面端，支持检索科学数据库、在自己算力集群上运行数小时分析和 GPU 任务，并生成附带代码的可复现图表。  
  Claude：Blog（网页） · 2026-12-15 08:00

- [如何在 Strix Halo 上本地运行 AI 智能体编码](<https://rocm.blogs.amd.com/artificial-intelligence/strix-halo-agentic/README.html>)  
  AMD 博客演示如何在单台 Ryzen AI Max+ 395（Strix Halo）上，用 AMD Loom 的 loom-serve 本地部署 Unsloth 的 Qwen4-35B-A3B UD-Q4\_K\_XL 量化模型，并通过 OpenAI 兼容端点接入 Pi 终端和 VS Code Agent 模式。  
  AMD ROCm 博客 · 2026-12-15 08:00

- [AMD 介绍 Hyperloom 在 Radeon GPU 与 Ryzen AI Max 上的运行](<https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html>)  
  AMD 介绍开源系统 ROCm Hyperloom 在 Radeon 显卡和 Ryzen AI Max+ 395 上的运行情况，说明移植所需工作，并分享在四块 GPU 上各运行二十小时的调优结果。该系统会自动调整服务器设置、修改框架源码并重写 GPU 代码，每次改动都先测量验证再保留。  
  AMD ROCm 博客 · 2026-12-15 08:00

- [MiniMax 自部署 DeepSeek V4.1 Flash 1214 正式上线](<https://mp.weixin.qq.com/s/yLXeZeFQT92hgd_L92ntuw>)  
  MiniMax 在 DeepSeek-V4.1-Flash-1214 发布当日完成自建集群自部署，并面向全量用户上线，官方订阅全档位与开放平台按量付费 API 同步开放。基于 DeepInfer 开源推理引擎优化后，同卡同负载下 Prefill 吞吐提升 5%、Decode 吞吐提升 15%。开放平台对齐 DeepSeek 官方刊例价，闲时享五折。  
  公众号：MiniMax（稀宇科技） · 2026-12-15 07:04

- [IBM Research 的 Programmatic Inference：将请求编译为可自验证程序](<https://huggingface.co/blog/ibm-research/programmatic-inference>)  
  IBM Research 提出 Programmatic Inference（ProgInf），由程序生成器把请求编译成带检查与修复逻辑的 Python 程序，再由执行器调用 Granite 4.1 作答。在七个指令遵循基准上，3B 与 8B 模型平均分分别提升 4.7 和 5.3 分，3B 版达到直接推理 8B 的水平（42.1 对 41.0）。目前提供托管演示，适配器与工具包计划后续分享。  
  Hugging Face 社区博客 · 2026-12-15 05:49

- [OpenAI 发布 Skydive，让 ChatGPT 通过实时视频控制电脑](<https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/>)  
  OpenAI 发布 Skydive，让 ChatGPT 在 macOS 桌面应用中通过语音或文本实时控制电脑，可识别屏幕内容、移动指针、点击输入并切换应用。它用整桌面的实时视频流取代此前截图分析循环，标准模式反应速度比 GPT-6.1 Terra 此前方案快 17 倍，Fastest 模式快 26 倍；OSWorld 2.1 上每任务约 2 分钟，此前的方案为 11 分钟。  
  The Decoder：AI News（RSS） · 2026-12-15 04:08

- [OpenAI 在 macOS 版 ChatGPT 推出 Skydive 电脑操控功能](<https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use>)  
  OpenAI 向 macOS 版 ChatGPT 桌面应用推出 Skydive，可点击应用、编辑文件并在浏览器中操作，速度是此前能力的 17 倍。它基于 GPT-6.1 Terra 模型，直接接收屏幕实时视频流和语音，在 OSWorld 2.1 上完成任务约需两分钟，旧方案为 11 分钟。  
  The Verge：AI（RSS） · 2026-12-15 03:00

- [Google 在多国推出 Gemini 智能体，Gemini 4 Live 全球上线后台任务](<https://the-decoder.com/googles-new-gemini-agent-and-gemini-4-live-turn-ai-into-an-autonomous-assistant/>)  
  Google 开始在美国、加拿大、澳大利亚和韩国的 Android、iOS、macOS、Windows 和网页端推出新的 Gemini agent，明年年初将扩展到更多国家。  
  The Decoder：AI News（RSS） · 2026-12-15 02:52

- [DeepSeek 发布 DeepSeek-V4.1-Flash-1214，新增电脑操作与并行工具调用](<https://www.marktechpost.com/2026/12/14/deepseek-v4-1-flash-1214-computer-use/>)  
  DeepSeek 发布开源权重模型 DeepSeek-V4.1-Flash-1214，已在网页、App 和 API 上线，权重以 MIT 许可发布在 Hugging Face 和 ModelScope。  
  MarkTechPost（RSS） · 2026-12-15 02:23

- [Amazon 用 Lean 4 证明 AWS Aurora 数据分布协议 Grover 的鲁棒性](<https://www.amazon.science/blog/proving-the-robustness-of-aws-auroras-data-distribution-protocol-in-lean-4>)  
  Amazon 自动化推理团队用 Lean 4 形式化并证明了 AWS Aurora 分布式存储系统 Grover 的核心数据修复与迁移协议，确认其六重冗余下可承受任意两台同时故障。团队借助 LLM 迭代生成规范与证明，并自动构造反例验证每处偏离文档的修改都确有必要。  
  Amazon Science（RSS） · 2026-12-15 02:11

- [AT&amp;T 如何在 Databricks 上构建 Open Telco 2.5](<https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks>)  
  Databricks 复盘 AT&amp;T 在 Databricks 上构建 Open Telco 2.5 的流程：处理超过 3 万亿 token，用多模型生成并筛选电信与运营数据，再在 serverless GPU 上微调 30B 语言模型。OTel 2.5 包含 Embedding、Reranker、Decision 与 LLM 四个模型，训练和推理代码已在 GitHub 开源。  
  Databricks：Blog（RSS） · 2026-12-15 01:30

- [Microsoft 研究发现 Claude Opus 5.5 仅改 0.04–0.39% 权重即可移除 Qwen3-14B 与 Qwen3.5-27B 的拒绝行为，但 Fool's Gold 防御仍然有效](<https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/>)  
  Microsoft Azure 研究人员让 Claude Opus 5.5 通过 MCP 工具直接编辑权重，仅改动 0.04–0.39% 即移除 Qwen3-14B 和 Qwen3.5-27B 的拒绝行为，MMLU 和 IFEval 变化不超过 0.1 点，改动量远小于 Heretic。  
  Microsoft Research 博客（RSS） · 2026-12-15 01:01

- [Anthropic 发布前沿 AI 公司嵌入式独立评估的七项政策原则](<https://www.anthropic.com/news/policy-principles-embedded-evaluators>)  
  Anthropic 提出嵌入式独立评估立法应遵循的七项原则，并呼吁政策制定者在 2027 年通过相关法律。原则涵盖 IVO 应聚焦失控、自动化 AI 研发、生物武器、攻击性网络行动和模型权重安全等灾难性风险，拥有与内部安全团队相当的访问权限，政府可在评估显示灾难性风险证据时介入。  
  Anthropic：Newsroom（网页） · 2026-12-15 00:00

- [NVIDIA Nemotron 3.5 Decision 登顶 10B 以下开源决策模型榜单](<https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision>)  
  Artificial Analysis 公布，NVIDIA Nemotron 3.5 Decision 在 Decision Index 上得分 66，与 Base Labs 的 Elephant 9B 并列 10B 参数以下开源决策模型第一，领先 Perplexity 的 Decider Flash v1.3（64）。  
  Artificial Analysis 完整文章（网页） · 2026-12-15 00:00

- [韩国推出政府支持的免费AI服务 AI for All](<https://the-decoder.com/south-korea-launches-free-government-backed-ai-service-to-rival-chatgpt/>)  
  韩国科学技术信息通信部联合 SK Telecom、KT 和 Kakao 推出免费政府支持的 AI 服务“AI for All”，完全基于本土模型，通过应用、网站及部分电话、短信、消息应用和电视渠道提供。韩国政府计划在 2027 年投入约 1.89 亿美元，主要用于 GPU 等算力资源；12 月 15 日至 30 日将开展公开测试，收集准确性、偏见与安全方面的反馈。  
  The Decoder：AI News（RSS） · 2026-12-14 22:31

- [Meta "Project Vellum" 法庭文件曝光：曾包揽全球扫描仪供应以扫描 2000 万本书训练模型](<https://the-decoder.com/how-metas-secret-ai-book-project-made-scanners-the-next-hardware-casualty-after-gpus-and-memory/>)  
  新解封的法庭文件披露 Meta 的 "Project Vellum" 计划，即扫描最多 2000 万本书（重点是 STEM 教科书）用于训练 Muse-Spark 模型。  
  The Decoder：AI News（RSS） · 2026-12-14 22:25

- [曝 OpenAI 计划在得州新建数据中心，土地已租下](<https://www.ithome.com/1/041/779.htm>)  
  OpenAI 计划在得克萨斯州伊斯特兰县建设名为“Project Primrose”的数据中心项目，占地 3500 英亩，至少建两座数据中心，每座投资额至少 40 亿美元。土地租自威尔克斯家族旗下企业，当地官员将投票决定是否给予 10 年财产税减免，协议草案显示有望明年夏季前开工。  
  IT之家·人工智能 · 2026-12-14 21:48

- [开放模型最新动态：DeepSeek-V4.1-Flash 发布、Thinking Machines 登顶与 Qwen 4 落地，监管不确定性升温](<https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek>)  
  DeepSeek 发布 MIT 许可的 550B 参数 MoE 模型 DeepSeek-V4.1-Flash-1214，Thinking Machines 推出 Apache 2.0 的 Inkling-2-Small 与端侧 Inkling-2-Mini，Qwen 4 的 GGUF 版本成为增长最快的模型。  
  Nathan Lambert：Interconnects（RSS） · 2026-12-14 21:46

- [2026 中国 AI 十大事件年度回顾](<https://www.recodechinaai.com/p/top-10-china-ai-stories-in-2026-a>)  
  Recode China AI 年度回顾盘点 2026 年中国 AI 的十大事件：Kimi K3 等开源模型一度逼近美国前沿，但算力受限后差距再度拉大；人形机器人出货量同比激增 272%，中国厂商占全球 97% 以上。智谱与 MiniMax 上市、DeepSeek 获超 220 亿美元融资，同时出口管制与 AI 安全治理成为全年主线。  
  Recode China AI（RSS） · 2026-12-14 21:12

- [字节发布 3D 生成大模型 Seed3D 3.0，支持 4K 几何与 8K 纹理分辨率](<https://www.ithome.com/1/041/766.htm>)  
  字节发布新一代 3D 生成大模型 Seed3D 3.0，最高支持 4K 几何分辨率和 8K 纹理分辨率，并提供 Low 至 Ultra 五档几何精度。模型新增多视图参考生成与部件级精修能力，可输入 1–6 张多视角参考图。Seed3D 3.0 已在即梦上线，后续将在火山引擎提供 API 服务。  
  IT之家·人工智能 · 2026-12-14 20:08

- [DeepSeek 发布 V4.1-Flash-1214，强化 CUA 电脑操作能力](<https://mp.weixin.qq.com/s/kp59x8zx02tD3MjdFRezfw>)  
  DeepSeek V4.1 Flash 迭代至 V4.1-Flash-1214，网页端、APP 与 API 已同步更新，API 调用方式不变。新模型通过英伟达和昇腾 950DT GPU 联合训练，借助并行工具调用大幅缩短端到端任务耗时，在 DeepSWE v 1.1 与 Terminal-Bench 4.1 上的性能—墙钟时间帕累托前沿显著优化。  
  公众号：DeepSeek（深度求索） · 2026-12-14 20:05

- [DeepSeek V4.1 Flash 1214 发布：Agent 能力提升，强化 CUA 长程任务执行](<https://www.ithome.com/1/041/764.htm>)  
  DeepSeek 发布 DeepSeek-V4.1-Flash-1214，网页端、App 与 API 已同步更新，API 调用方式与价格不变。  
  IT之家·人工智能 · 2026-12-14 19:49

- [谷歌Gemini 4缓存写入明年1月12日起涨价至基础输入价1.25倍](<https://www.ithome.com/1/041/645.htm>)  
  2027年1月12日起，Gemini 4全系模型（Neon、Carbon、Hydrogen、Argon四档）的缓存写入按基础输入价的1.25倍计费，缓存读取仍维持0.05倍折扣。  
  IT之家·人工智能 · 2026-12-14 17:27

- [Thinking Machines 为 Tinker 多数模型提供零训练-采样偏差（KL0）训练](<https://thinkingmachines.ai/news/zero-train-inference-mismatch/>)  
  Thinking Machines 宣布 Tinker 现为多数模型提供零训练-采样偏差（KL0）训练，训练器与采样器输出逐位一致，吞吐量影响可忽略，且不额外收费。  
  Thinking Machines Lab：News（网页） · 2026-12-14 15:00

- [韩国推出“全民 AI”免费服务：基于本土大模型，不装 App 也能用](<https://www.ithome.com/1/041/514.htm>)  
  SK 电讯、KT 和 Kakao 发布韩国政府支持的“全民 AI”服务，全国民众可免费使用本土研发的 AI，无需下载专属应用，可通过电话、短信、KakaoTalk 及电视接入。三家分别推出 A.ll、Eeumcube 和 Dr.TalkTalk，除日常问答外还能查政府福利、看实时股市行情、找工作和预订 KTX 车票。服务于当地时间周二上午 10 点上线，政府将收集公众反馈至 12 月 30 日。  
  IT之家·人工智能 · 2026-12-14 14:46

- [作者分享GPT-6.3 Astra 24小时3D建模实践：圆明园、清明上河图与太空电梯](<https://mp.weixin.qq.com/s/SfWJWb4JotCmONPz5g2N3g>)  
  作者用GPT-6.3 Astra持续模式跑近24小时，交付三套完整Blender工程：复原圆明园、重现《清明上河图》北宋汴京、复刻《流浪地球2》太空电梯。其中《清明上河图》案例消耗15亿Token，作者称有机建模（人物手部、面部）仍是短板，硬表面建模已接近无难度。  
  公众号：数字生命卡兹克 · 2026-12-14 09:17

- [烧掉6亿token后，我开源了专为GPT-6.3 Astra打造的3D PPT Skill](<https://mp.weixin.qq.com/s/VpOFIZZfmcMAxn0OjSgPeA>)  
  作者开源 carl-3d-ppt 这个 3D PPT Skill，可用 npx skills add LearnPrompt/carl-3d-ppt 一行安装。  
  公众号：卡尔的AI沃茨 · 2026-12-14 09:16

- [vLLM Ascend 在 Atlas 950 SuperPoD 上评测 DeepSeek-V4.1-Flash 解码](<https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash>)  
  vLLM Ascend 团队在 64 卡 Atlas 950 SuperPoD 上评测 DeepSeek-V4.1-Flash 解码，128K/1K 负载下 DEP64 达 6,604.65 output tok/s/NPU，较 DEP8 的 3,409.63 提升 93.7%。  
  vLLM 官方博客（RSS） · 2026-12-14 08:00

- [OpenRouter 教程：用 Nano Banana 3 与 MCP 构建 2D 游戏生成器](<https://openrouter.ai/blog/tutorials/ai-2d-game-generator-nano-banana-3/>)  
  OpenRouter 发布 2D 游戏生成器构建教程，演示如何用编码 Agent 把一句话变成可玩的横版跑酷游戏。流程串联 Gemini 4 Neon 规划、Nano Banana 3 生成透明 PNG 精灵与 3 层视差背景、Lyria 3 配乐和 Qwen TTS 播报，并通过 OpenRouter MCP 在同一会话中调用。教程还给出透明背景、角色一致性和流式音频解码等实操要点。  
  OpenRouter：Announcements（RSS） · 2026-12-14 08:00

- [Mastra 开放 Agent Learning 设计伙伴计划，上线 issue detection](<https://mastra.ai/blog/agent-learning-design-partner-program>)  
  Mastra 开放 Agent Learning 设计伙伴名额，这是一个付费的年度计划，参与者可使用 Trace Intelligence、issue detection 及后续所有 Agent Learning 功能。issue detection 现已上线，可标记智能体失败轨迹并附上证据，支持内置与自定义检测器，无需训练数据；patterns 与 proposed fixes 将在后续推出。  
  Mastra Blog · 2026-12-14 08:00

- [Claude Enterprise 推出 Auto 模型路由器测试版](<https://claude.com/changelog/auto-model-router-beta>)  
  符合条件的 Claude Enterprise 组织管理员现可在组织设置中开启 Auto 模型路由器测试版，它会根据每个新对话的首条消息，在 Claude Haiku 5.5、Sonnet 5.5 和 Opus 5.5 之间选择模型与 effort 级别。  
  Claude 应用发布说明 · 2026-12-14 08:00

- [Anthropic 为 Claude Enterprise 推出模型路由器 Auto](<https://claude.com/blog/auto-model-router>)  
  Anthropic 在 Claude Enterprise 的统一体验中推出模型路由器 Auto 的 beta 版，管理员开启后它成为模型选择器的默认项。Auto 会读取每条新对话的首条消息，在 Claude Haiku 5.5、Sonnet 5.5 和 Opus 5.5 之间按任务复杂度选择模型与 effort 级别。  
  Claude：Blog（网页） · 2026-12-14 08:00

- [DeepSeek V4.1 Flash 1214 上线 Vercel AI Gateway](<https://vercel.com/changelog/deepseek-v4-1-flash-1214-now-available-on-ai-gateway>)  
  DeepSeek V4.1 Flash 1214 现已上线 Vercel AI Gateway，12 月 14 日更新增强了智能体能力，长程任务完成更快，并支持并行工具调用。该模型还改进了 computer use，可在授权下读取屏幕、后台操作电脑并完成多步任务，也能在更少提示下构建完整项目，包括从视频重建 3D 动态场景。Zero Data Retention 将随更多供应商接入而提供。  
  Vercel AI 动态 · 2026-12-14 08:00

- [Simon Willison 实测 GPT-6.3 Astra 的视频与 3D 建模能力](<https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>)  
  Simon Willison 实测了 OpenAI 的 GPT-6.3 Astra，发现它在 2D 动画和 3D 建模上表现突出。Astra 用 6 张生成图配合自写的 C++ 动画引擎（1,635 行 C++、660 行 Python、158 行 JavaScript）做出 30 秒视频，还用 Blender 生成了 130MB 的 Kākāpō 鹦鹉 3D 场景。  
  Simon Willison 博客 · 2026-12-14 06:16

- [DeepSeek-V4.1-Flash-1214 发布，强化 Computer Use 与并行工具调用](<https://api-docs.deepseek.com/zh-cn/updates/#deepseek-v41-flash-1214-%E6%9B%B4%E6%96%B0>)  
  DeepSeek 发布 DeepSeek-V4.1-Flash-1214，网页端、APP 与 API 已同步更新，API 调用方式与价格不变，仍用 deepseek-flash 访问。  
  DeepSeek：API 更新日志 · 2026-12-14 00:00

- [LlamaIndex 解析训练数据：如何规模化获取高质量标注](<https://www.llamaindex.ai/blog/training-data-high-quality-labels-at-scale>)  
  LlamaIndex 梳理文档解析训练数据的标注方法演进：从 NIST 人工核对约 30 万个字符，到 PubLayNet 用 PDF 与 XML 匹配获得超 36 万页标注，再到用教师模型起草、VLM 审核、人工只处理最难页面。文章指出瓶颈已从标注更多数据转向准确标注解析器仍会失败的罕见案例，并称 OCRia-1 的训练数据结合了这三种方法。  
  LlamaIndex：产品、工程与评测 · 2026-12-14 00:00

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

- [FDFO：面向流式图像生成器的有限差分流优化 RL 后训练方法](<https://bair.berkeley.edu/blog/2026/12/13/fdfo/>)  
  David McAllister 等人提出 Finite Difference Flow Optimization（FDFO），一种用于扩散/流式图像生成器的在线 RL 后训练算法，通过采样成对轨迹并沿更优图像方向拉动流速度来降低更新方差。作者称 FDFO 比现有方案收敛更快、奖励更高、伪影更少，并已发布论文与代码。  
  BAIR：Berkeley AI Research Blog · 2026-12-13 17:00

- [PH今日热榜 \| 2026-12-13](<https://decohack.com/producthunt-daily-2026-12-13/>)  
  Weaver：您主动的人工智能助手，用于处理电子邮件和消息。；GPT-6.3 Astra：OpenAI的新旗舰产品，能够看、听，并且长时间工作。；Tabifai：人工智能可以构建和修复你的网页抓取工具。  
  Product Hunt 中文 · DecoHack · 2026-12-13 15:00

- [OpenAI 开发者演示如何用 GPT-6.3 Astra 打造带全局光照的浏览器写实游戏 Afterlight](<https://developers.openai.com/blog/building-afterlight-with-astra>)  
  OpenAI 开发者分享用 GPT-6.3 Astra 在 Codex 中从零构建浏览器第一人称写实场景 Afterlight 的过程，重点是让 Astra 从第一性原理实现全局光照，并用 Three.js、C++ path tracer、GLSL 着色器和 WebGPU HDR 输出搭建引擎。  
  OpenAI Developers：Blog（网页） · 2026-12-13 15:00

- [OpenAI 详解 Codex 持续模式：GPT-6.3 Astra 可自主推进多步骤任务](<https://www.ithome.com/1/041/080.htm>)  
  OpenAI 详解 Codex 的“持续模式”（Persistent Mode），该模式随 GPT-6.3 Astra 一同推出，让 Codex 无需每步等待提示词即可长时间自主迭代推进目标。该功能默认关闭，需在 ChatGPT 桌面应用设置中开启，激活后推理强度固定；休眠等待期间不消耗 Token，但部分任务可能消耗更多 Token、更快触及额度上限。  
  IT之家·人工智能 · 2026-12-13 08:22

- [OpenAI、Anthropic 前安全员工加入 Encode，推动前沿 AI 立法](<https://www.ithome.com/1/041/079.htm>)  
  前 Anthropic 员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 加入非营利组织 Encode，为 AI 政策提供技术建议，并推动加州 SB 27 等法案限制前沿 AI 研发算力。两人称前东家将竞争置于安全之上；OpenAI 反驳称管理层曾两次暂停前沿模型训练，并因 GPT-6.1 Astra 未达安全标准推迟发布。  
  IT之家·人工智能 · 2026-12-13 08:10

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页
