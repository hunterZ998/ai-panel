# 全信源资讯

[返回面板](../README.md) · [上一页](all-12.md) · [下一页](all-14.md) · 第 13 / 23 页

- [Mistral AI 发布 1.24B 开源多模态嵌入模型 Mistral Multimodal Embed（Clipstral）](<https://www.marktechpost.com/2026/12/01/mistral-ai-releases-mistral-multimodal-embed-clipstral/>)  
  Mistral AI 发布开源权重嵌入模型 Mistral Multimodal Embed，代号 Clipstral，参数量 1.24B，支持图像、视频和多语言文本统一编码到 1,024 维向量空间，采用 Apache 2.0 许可。  
  MarkTechPost（RSS） · 2026-12-02 00:09

- [Google 将 Preferred Sources 更名为 Favorites 并扩展出版商工具](<https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/>)  
  Google 将 Publishers 的 Preferred Sources 功能更名为 Favorites 并扩展到 Search、Discover、News 等更多场景，同时把出版商搜索资料推向全球。  
  TechCrunch：AI（RSS） · 2026-12-02 00:01

- [GITEX GLOBAL 在迪拜开幕：美国科技巨头、欧洲厂商与中国对手罕见同场](<https://the-decoder.com/gitex-global-turns-dubai-into-a-rare-venue-where-us-tech-giants-european-providers-and-chinese-rivals-still-overlap/>)  
  GITEX GLOBAL 于12月7日至11日在迪拜举办第46届展会，主办方预计超6000家参展商和约20万专业观众。华为担任白金赞助商，Microsoft、AWS、Google、Nvidia、AMD、Intel、Oracle 及 Mistral AI 均现身展场或议程，宇树、优必选、AgiBot、LimX Dynamics 等人形机器人集中亮相。  
  The Decoder：AI News（RSS） · 2026-12-02 00:01

- [SGLang 合入 Paged Experts：让 MoE 模型超出单卡显存也能推理](<https://www.lmsys.org/blog/2026-12-02-paged-experts>)  
  SGLang 团队宣布 Paged Experts 已合入主干，通过 --enable-paged-experts 让 MoE 模型的专家权重只在 GPU 保留一部分、其余放在主机内存或 NVMe，计算仍在 GPU 上完成。  
  LMSYS Blog · 2026-12-02 00:00

- [OpenBMB 的 MiniCPM5-15B-A2.5B 成为 4B 以下激活参数最高分开源权重模型](<https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters>)  
  OpenBMB 的 MiniCPM5-15B-A2.5B 在 Artificial Analysis Intelligence Index 上得分 11，是激活参数低于 4B 的开源权重模型中最高分。  
  Artificial Analysis 完整文章（网页） · 2026-12-02 00:00

- [NVIDIA 与 Arc Institute 发布 CodonFM-5B 和 CodonFM-5B-CDWT，用于 RNA 序列设计与变异效应预测](<https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/>)  
  CodonFM 家族新增两个 50 亿参数开源 RNA 基础模型 CodonFM-5B 与 CodonFM-5B-CDWT，支持变异效应预测和密码子优化。在 A549 细胞中，CodonFM 优化序列的蛋白表达量较野生型提升近 4 倍（GFP）和 2 倍（荧光素酶）；在 ClinVar 数据集上，两个 5B 模型区分致病同义变异优于更小的 CodonFM 模型及其他评估方法。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-02 00:00

- [AI 中期'备灾'该做什么：掌控数字身份与注意力](<https://anil.recoil.org/notes/ai-prepping>)  
  剑桥学者 Anil Madhavapeddy 撰文讨论 AI 中期'备灾'，认为与其囤积应急措施，不如从掌控数字身份和管理注意力入手。  
  Hacker News：AI 热帖 · 2026-12-02 00:00

- [Google 在 Ironwood TPU 上基准测试 MoE 训练：DeepSeek-V3 671B 预训练优化实践](<https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/>)  
  Google Cloud 公布在第七代 TPU Ironwood 上运行 DeepSeek-V3 671B 预训练的基准结果：2,048、4,096、8,192 芯片分别达到 4,997、4,790、3,689 tokens/sec/chip，EMFU 为 57%、55%、45%。  
  Google Developers Blog（RSS） · 2026-12-02 00:00

- [Sarvam AI 详解 MXFP8 注意力中的因果性修复](<https://www.sarvam.ai/blogs/causal-mxfp8-attention>)  
  Sarvam AI 提出一种因果 MXFP8 注意力 kernel，修复块缩放量化中未来 token 通过共享 V 缩放影响可见 token 输出的因果泄漏问题。方法将每个 token 的 V 缩放折入 P 矩阵，边界块单独处理，完整块仍走 MXFP8 批量路径，前向两个矩阵乘均可用 MXFP8。反向传播用反量化的 BF16 代理实现，边界开销随序列长度线性增长。  
  Sarvam AI（网页） · 2026-12-02 00:00

- [Tessl 教程：搭建每周检查文档漂移并自动开 PR 的 Agent 循环](<https://tessl.io/blog/build-an-agent-that-opens-a-pr-whenever-your-docs-drift>)  
  Tessl 发布系列教程第二部分，讲解如何把第一部分构建的文档检查扩展成定时运行的循环：用 SKILL.md 写下比对 CLI 与 README.md 的指令，打包为 docs-sync 插件，通过 tessl env create 创建带写权限的环境，并在 tessl.json 的 schedules 里设为每周一 08:00 运行。  
  Tessl：产品与工程博客 · 2026-12-02 00:00

- [智谱 GLM-5.4 旗舰模型 API 上线](<https://docs.bigmodel.cn/cn/update/new-releases#2026-12-02>)  
  智谱开放平台宣布 GLM-5.4 新一代旗舰模型 API 上线。模型采用 Loop Transformer 架构，通过 Scaling Loop 循环复用网络层实现更深度推理，官方称智能水平比肩 2–3T 级模型；同时具备原生视觉编程能力，支持视频创作、游戏开发、3D 建模与机械设计，并增强了多阶段任务拆解、自我验证与自主工具调用能力。  
  智谱开放平台：模型与产品发布记录（网页） · 2026-12-02 00:00

- [AI2 发布开源深度研究智能体 DR Tulu 2 与 DR-Anything 训练框架](<https://huggingface.co/blog/allenai/dr-tulu2>)  
  AI2 发布开源深度研究智能体 DR Tulu 2 及环境构建框架 DR-Anything。基于 Qwen3.5-4B 的 DR-Tulu2-4B 不经蒸馏、直接用 RL 训练，在十个基准中的九个上领先最强开源基线 Tongyi DeepResearch 平均 9.7 分，并以 128k 上下文窗口和最多 150 次工具调用训练。  
  Hugging Face 社区博客 · 2026-12-01 23:56

- [IBM Research 通过配置改进 CUGA harness，VAKRA 多跳任务成功率从 19% 提升至 52.8%](<https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra>)  
  IBM Research 团队在 VAKRA 基准上用 GPT-OSS-120B 测试开源智能体 CUGA，不改模型、只改进 harness（工具选择、多步执行、答案生成），使 CUGA 在全部四项能力上超过使用同一模型的 LangGraph ReAct 参考智能体，多跳任务成功率从 19% 升至 52.8%。  
  Hugging Face 社区博客 · 2026-12-01 23:50

- [Ed Zitron 长文分析超 4.6 万亿美元 AI 承诺背后的 Rot-Com 泡沫](<https://www.wheresyoured.at/the-rot-bomb-bubble/>)  
  Ed Zitron 撰文提出 Rot-Bomb Bubble 论点，援引美联储 11 月金融稳定报告称超大规模云厂商有超 3 万亿美元表外融资安排，加上 Anthropic 超 8950 亿美元承诺与 OpenAI 在微软、亚马逊、Oracle 的超 7180 亿美元 RPO，合计约 4.6 万亿美元。文章梳理了超大规模云厂商的表外承诺结构，并讨论了 AI 算力基建投资与相关债务链条的风险。  
  Ed Zitron 长文 / Where’s Your Ed At（RSS） · 2026-12-01 23:25

- [实测字节 Seed Audio 1.5 与 Seed TTS 3.0，梳理AI视频语音工作流怎么选](<https://mp.weixin.qq.com/s/IaK4B_ijzKi7iptrw3p7Rg>)  
  作者实测字节新上线的 Seed Audio 1.5 和 Seed TTS 3.0 两个语音模型，对比二者在AI视频创作中的定位差异。  
  公众号：卡尔的AI沃茨 · 2026-12-01 23:19

- [What Anthropic’s quantum algorithms mean for lattice-based proof systems and Jolt](<https://www.a16z.news/p/what-anthropics-quantum-algorithms>)  
  It’s a timely and informed orientation on what’s important \(and why\) with Anthropic’s cryptography news yesterday.  
  a16z · 2026-12-01 23:03

- [Sakana AI 发布官方移动应用](<https://sakana.ai/sakana-ai-app/>)  
  Sakana AI 在 App Store 和 Google Play 上线官方移动应用 Sakana AI アプリ，将网页版 Sakana Chat 的相同功能带到手机端，可免费下载，目前面向日本、美国、加拿大、澳大利亚、新西兰、韩国、新加坡及中国台湾地区等国家和地区提供。  
  Sakana AI：Blog（网页） · 2026-12-01 23:00

- [Nvidia 联合 SpaceX 设计面向卫星的 Kyber Galaxy 太空 AI 服务器](<https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space>)  
  Nvidia 宣布与 SpaceX 共同设计了 Kyber Galaxy 太空 AI 服务器方案，可连接 72 块 Rubin GPU 和 36 颗 Vera CPU，把地面服务器的算力密度压缩到三分之一的体积，采用无线缆、抗辐射设计并通过散热器向太空真空释放热量。  
  The Verge：AI（RSS） · 2026-12-01 22:55

- [AI Mobile Testing](<https://www.producthunt.com/products/qa-tech>)  
  QA agents test and verify your app before every release  
  Product Hunt · English · 2026-12-01 22:45

- [《纽约时报》要求摄影师避免使用 Adobe Photoshop 2027 以防 AI 编辑标记](<https://www.ithome.com/1/035/345.htm>)  
  据 The Verge 报道，《纽约时报》要求旗下自由摄影师在执行拍摄任务时避免使用 Adobe Photoshop 2027（28.0.0 版本及后续更新）。原因是该版本部分工具会以用户难以察觉的方式使用生成式 AI，且 AI 标记混乱，连自动选区等原有工具也被归入 AI 工具，可能导致照片元数据被打上 AI 编辑标记。报社此前表示不会修图或数字篡改，仅允许最低限度的色彩调整。  
  IT之家·人工智能 · 2026-12-01 22:18

- [n8n 发布预览版自愈工作流，Assistant 自动排查失败并起草修复](<https://blog.n8n.io/introducing-self-healing-workflows/>)  
  n8n 推出自愈工作流预览（n8n 2.50.5 起），生产环境工作流失败时 n8n Assistant 会后台调查原因并起草修复，以 diff 形式送入 Inbox 等人审核，任何变更都不会自动发布。  
  n8n Blog · 2026-12-01 22:00

- [AWS 宣布 Claude 可在 AWS re:Invent 上首次本地部署，通过 AI Factories 和 Bedrock 提供](<https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/>)  
  AWS 与 Anthropic 在 AWS re:Invent 上宣布，企业客户将首次能在自己的数据中心运行 Claude，通过 AWS 的 AI Factories 服务和 Bedrock 提供。  
  TechCrunch：AI（RSS） · 2026-12-01 22:00

- [PyTorch 博客：TLX.ops 如何连接内核研究与真实性能](<https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/>)  
  TLX.ops 将面向特定架构的 SOTA TLX 内核转化为可复用实现，覆盖 GEMM（含低精度与分组变体）、attention、MoE、归一化与融合算子。其展示的 GEMM 内核相比厂商库 cuBLAS/hipBLASLt 最高取得 1.4x 加速，并针对 NVIDIA Hopper/Blackwell 与 AMD MI300x/MI350x 做架构级优化。  
  PyTorch：Blog（RSS） · 2026-12-01 21:45

- [OpenAI 200 亿美元融资推进受阻，上季度亏损约 135 亿美元令投资者迟疑](<https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/>)  
  据《金融时报》报道，OpenAI 已将本轮融资目标从 300 亿美元下调至最多 200 亿美元，估值从至少 1.4 万亿美元降至 1.25 万亿美元，并延长了投资者的决定期限。  
  The Decoder：AI News（RSS） · 2026-12-01 21:29

- [OceanBase 首轮融资规模预计超 40 亿元，CEO 杨冰全员信定调全球化 AI Data Infra](<https://www.ithome.com/1/035/320.htm>)  
  据新浪科技报道，OceanBase 首轮融资规模预计超过 40 亿元，有望创下中国数据库行业单轮融资纪录，融资交易仍在进行中，具体信息将于 1 月份说明。CEO 杨冰在全员信中表示，OceanBase 下一阶段要成为一家全球化的 AI Data Infra 公司，坚持湖库一体、多模融合、Agent 友好、开源开放四大原则，让中国原创的数据技术服务全世界。  
  IT之家·人工智能 · 2026-12-01 20:58

- [豆包工作启动医护专项计划：全国医生护士免费领 6 个月会员](<https://www.ithome.com/1/035/316.htm>)  
  豆包工作 12 月 1 日发起“医护专项计划”，面向全国医生、护士群体免费发放 6 个月医疗体验会员套餐。豆包工作医生工作台已全面上线，覆盖临床循证、文献检索、教学科研与科普患教等场景，并与中华医学会杂志社、人民卫生出版社等机构合作建设权威数据库。  
  IT之家·人工智能 · 2026-12-01 20:43

- [DeepSeek 开源 DeepInfer 华为昇腾生产级推理代码，DeepSeek-V4.1-Flash 线上首字时延 P50 达 277ms](<https://www.ithome.com/1/035/314.htm>)  
  DeepSeek 于 12 月 1 日宣布开源 DeepInfer 在华为昇腾平台上的生产级推理代码，涵盖核心算子、通信与内存管理、推理流程与任务调度等优化，并称其在昇腾上实现全球第一梯队的低延迟和经济性。  
  IT之家·人工智能 · 2026-12-01 20:35

- [Nvidia 发布面向太空的 Kyber Galaxy 系统，拟将 72 块 Rubin GPU 送入 SpaceX 太阳能卫星](<https://the-decoder.com/nvidia-unveils-kyber-galaxy-to-put-72-rubin-gpus-on-solar-powered-spacex-satellites-while-lenders-balk-at-orbital-collateral/>)  
  Nvidia 在华盛顿 GTC 上发布 Nvidia Space Computing 平台，核心是 SpaceX 下一代年发射的 Kyber Galaxy 系统，基于 Vera Rubin NVL72，通过 NVLink 连接 72 块 Rubin GPU 和 36 个 Vera CPU。  
  The Decoder：AI News（RSS） · 2026-12-01 20:31

- [Databricks 如何用 OpenShell 与 Lakewatch 保障编码智能体安全](<https://www.databricks.com/blog/securing-coding-agents-with-openshell-and-databricks-lakewatch>)  
  Databricks 提出结合 OpenShell 安全运行时、Databricks 治理与 Lakewatch 的参考工作流，用于防护本地运行的编码智能体。OpenShell 以沙箱和策略控制文件、凭证与网络访问，Unity Catalog 按身份权限拦截越权数据请求，Unity AI Gateway 记录每次提示词与响应。  
  Databricks：Blog（RSS） · 2026-12-01 20:30

- [OpenAI Codex 获得浏览器和桌面控制能力，可自主构建并测试 Web 应用](<https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/>)  
  OpenAI 宣布其编码智能体 Codex 现可在 Codex Cloud 中控制浏览器和桌面，从而构建并测试新功能或复现 bug。任务在 OpenAI 虚拟机上持续运行，用户可实时观看、通过私密预览链接试用成品或 SSH 直连虚拟机；演示中 Codex 构建了 2D 格斗游戏并在浏览器中以手机格式测试，还可用于客服工单的 bug 诊断。  
  The Decoder：AI News（RSS） · 2026-12-01 20:28

- [DeepSeek 开源 DeepInfer 在华为昇腾上的生产级推理代码](<https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg>)  
  深度求索开源 DeepInfer 在华为昇腾平台上的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度，并已承接 DeepSeek V4.1 Flash 的大规模用户流量。  
  公众号：DeepSeek（深度求索） · 2026-12-01 20:22

- [Mistral AI 深入解析 Voxtral Transcribe 3 语音识别模型的架构与训练方法](<https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/>)  
  Mistral AI 发布技术博客，详解 Voxtral Transcribe 3 与 Voxtral Transcribe Realtime 3 的架构和四阶段训练，语言支持扩展到 53 种，Small 版基于 Mistral Small 4，Mini 版基于 Ministral 3B，价格 $0.003/min。  
  Mistral AI：News（网页） · 2026-12-01 20:00

- [O'Reilly Radar 2026 年 12 月趋势观察：GPT-6.2 Astra、Qwen4-Max、GLM-5.4 等新模型密集登场](<https://www.oreilly.com/radar/radar-trends-to-watch-december-2026/>)  
  O'Reilly Radar 12 月趋势盘点指出，OpenAI 发布 GPT 6.2 Astra 与 Sol 并强调更低解题成本，阿里 Qwen4-Max 以 2.4 万亿参数、100 万 token 上下文窗口成为 Qwen4 系列首款模型。  
  O'Reilly Radar（热点 RSS） · 2026-12-01 19:54

- [Valve 取消 2027 年 2 月 Steam Next Fest，因游戏提交量激增](<https://www.theverge.com/games/1047879/steam-next-fest-february-2027-canceled-ai-slop>)  
  Valve 因游戏提交内容大幅增加，取消了原定 2027 年 2 月的 Steam Next Fest，将集中精力保证 2027 年 6 月场顺利举办。  
  The Verge：AI（RSS） · 2026-12-01 19:48

- [蚂蚁 inclusionAI 发布 Qwen3.8-27B-UBTree 投机解码草稿模型](<https://huggingface.co/inclusionAI/Qwen3.8-27B-UBTree>)  
  蚂蚁 inclusionAI 在 HuggingFace 发布 Qwen3.8-27B-UBTree-B16，作为 Qwen3.8-27B 的投机解码草稿模型，采用五层并行草稿网络与可训练 bigram 选择器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-01 19:35

- [Cerebras 与英伟达达成多年期合作，共推异构 AI 推理算力组合](<https://www.ithome.com/1/035/216.htm>)  
  Cerebras 与 NVIDIA 当地时间 12 月 1 日宣布多年期战略合作，将双方加速计算硬件与 NVIDIA Dynamo 开源推理框架结合，把推理任务分解到最适芯片：Cerebras 晶圆级芯片的大容量 SRAM 适合解码（词元生成），NVIDIA 超级芯片在预填充（提示处理）更高效，部署在单一互联集群可实现更快整体推理。  
  IT之家·人工智能 · 2026-12-01 19:07

- [英伟达与 SpaceX 合作开发太空计算平台 Kyber Galaxy，计划 2027 年发射](<https://www.ithome.com/1/035/220.htm>)  
  英伟达宣布与 SpaceX 合作，基于 Vera Rubin NVL72 开发太空计算平台，计划 2027 年通过 SpaceX 火箭发射。双方联合设计的 Kyber Galaxy 内置 Rubin GPU 和 36 颗 Vera CPU，通过 NVLink 互联；搭载该系统的轨道数据中心将集成至 SpaceX 卫星，依靠太阳能供电并部署在近地轨道，采用无缆线设计，具备抗辐射和单粒子翻转恢复能力。  
  IT之家·人工智能 · 2026-12-01 18:58

- [Anthropic 未发布 Claude 模型发现格密码理论弱点，OpenAI 限制内部 AI 密码学研究](<https://the-decoder.com/openai-warns-an-ai-encryption-breakthrough-could-melt-the-internet-as-anthropics-models-find-a-theoretical-weakness/>)  
  Anthropic 未发布的内部 Claude 模型发现一种针对结构化格密码的新攻击，更快地求解了一个 14 年前的数学难题，并在 GitHub 发布四篇相关论文。  
  The Decoder：AI News（RSS） · 2026-12-01 18:37

- [英伟达推出 GeoNeMo 地理空间开源工具包，用 AI 智能体加速卫星数据分析](<https://www.ithome.com/1/035/209.htm>)  
  英伟达推出开源工具包 GeoNeMo，用于构建地理空间基础模型和 AI 智能体，以缩短卫星数据分析周期。该工具包整合 AI 智能体技能与工具，以及加速地理空间和雷达数据处理的 NVIDIA cuGeo、cuRF 等软件库，并提供参考设计和模型调优工具。AWS 正探索通过旗下云技术部署 GeoNeMo，Esri 与英伟达共同开发加速地理空间计算和 GeoAI 系统。  
  IT之家·人工智能 · 2026-12-01 18:15

- [英伟达推出 Model Risk Bench 模型风险评估套件](<https://www.ithome.com/1/035/210.htm>)  
  英伟达推出 Model Risk Bench 工具集，基于其与微软在风险管理和模型评估领域的联合研究成果，汇集统一的风险定义、评估方法与后训练技术，覆盖从发现模型弱点到衡量风险缓解效果的完整流程。  
  IT之家·人工智能 · 2026-12-01 18:10

- [用 Google Antigravity 从单个提示词构建交互式 3D 数学探索应用](<https://dev.to/googleai/learning-about-anything-with-antigravity-5d4h>)  
  作者展示在 Google Antigravity 中用一条 /goal 提示词，经 Orchestrator 模式自主运行 28 分钟，生成素数主题的独立 HTML 应用 Prime Prism 3D。  
  Google AI（DEV 专栏） · 2026-12-01 18:08

- [NVIDIA 推出开源 Aerial Sense，用 5G/6G 信号实现感知](<https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>)  
  NVIDIA 发布开源产品组合 Aerial Sense，可从 5G 及未来 6G 信号中提取信息，无需专用雷达硬件即可检测、跟踪和定位物体。借助 Neural MTI 等 AI 技术，NVIDIA 估计其检测精度比非加速的通信感知融合方法最高提升 1.4 倍。该组合包含软件、开发者工具、数据集和示例应用，开发者现已可开始构建。  
  NVIDIA Blog（RSS） · 2026-12-01 18:00

- [NVIDIA 与医疗领袖用 AI 加速研究，让患者更快获得更好治疗](<https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/>)  
  NVIDIA 在 GTC Washington, D.C. 展示与美国生命科学机构的合作，将 AI 用于生物医学研究、治疗方案开发和医疗机器人。  
  NVIDIA Blog（RSS） · 2026-12-01 18:00

- [Microsoft AI chief reveals when AI development should stop](<https://www.axios.com/2026/12/01/microsoft-ai-ceo-mustafa-suleyman-axios-show>)  
  AI companies should stop developing models they can't reliably control, Microsoft AI CEO Mustafa Suleyman said in an…  
  Axios · 2026-12-01 18:00

- [NVIDIA 与合作伙伴加速美国制造业扩张，支持芯片生产、就业与本地供应商](<https://blogs.nvidia.com/blog/america-industrial-expansion-chip-production-jobs-local-suppliers/>)  
  NVIDIA 及其合作伙伴正在美国扩大制造产能，以应对加速计算需求，并与 Cadence、Siemens、Synopsys 等工业软件厂商合作，把 AI 智能体、物理仿真和加速计算引入制造工作流。  
  NVIDIA Blog（RSS） · 2026-12-01 18:00

[返回面板](../README.md) · [上一页](all-12.md) · [下一页](all-14.md) · 第 13 / 23 页
