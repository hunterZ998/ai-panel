# 大模型

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页

- [Workflow SDK 新增实验性限流 API experimental\_rateLimit\(\)](<https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits>)  
  Workflow SDK 在 5.8.0 及以上版本中新增实验性 API experimental\_rateLimit\(\)，让同一项目和环境下的所有运行共享同一个 key 的调用配额，避免上千次运行同时触发。调用可限制模型或 API 调用频率，例如 key 设为 "openai"、limit 60、period "1m" 即每分钟最多 60 次；需要等待的调用会挂起运行且不消耗算力。  
  Vercel AI 动态 · 2026-12-08 09:00

- [OpenRouter 实测语义缓存：相似度阈值为何送错答案，如何加一步校验修复](<https://openrouter.ai/blog/tutorials/semantic-caching/>)  
  OpenRouter 发布语义缓存教程与实测：在 4 个嵌入模型（Voyage 4、Gemini Embedding 2、Cohere Embed 5 Fast、Qwen3 Embedding 8B）上，改写问题与近似问题的相似度分数区间重叠，0.75 阈值全部出错，严格阈值 100 题只命中 5 到 27。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [OpenRouter 教程：如何检测 LLM 拒答并回退到另一个模型](<https://openrouter.ai/blog/tutorials/llm-refusal-fallback/>)  
  OpenRouter 发布教程，讲解 LLM 拒答不一定触发 API 错误，其 300 次请求测试中 32 次拒答全部以 HTTP 200 和 finish\_reason: "stop" 返回，不会触发错误回退。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [OpenRouter 发布 LLM API Key 泄露处置指南](<https://openrouter.ai/blog/tutorials/llm-api-key-leaked/>)  
  OpenRouter 发布 LLM API Key 泄露处置指南，按五步走：先禁用泄露的密钥、在 Activity 页导出其消费记录、换用带额度上限和有效期的替代密钥，再排查泄露源头。  
  OpenRouter：Announcements（RSS） · 2026-12-08 08:00

- [Simon Willison 演示 LLM CLI 的推理支持与 openai endpoint 命令用法](<https://simonwillison.net/2026/Dec/7/llm/>)  
  Simon Willison 在 Datasette Advent Day 7 视频中演示 LLM CLI 今年两大新功能，来自 8 月发布的 LLM 0.32。  
  Simon Willison 博客 · 2026-12-08 07:57

- [卡兹克分享100倍优化Prompt及Gemini探索加Claude验证的工作流](<https://mp.weixin.qq.com/s/1Ba9eTDe6_FeLZMoarSNqQ>)  
  作者分享近期社区流行的100倍优化Prompt，核心是给出妄想式目标让Agent跳出原有架构思考，并附上可复制的万能模板。作者用Gemini 4 Neon探索、Claude Fable 5.2独立验证、Codex实现的固定工作流优化AIHOT，合并9个PR上线；并提醒Gemini幻觉多，验证时须让模型直接查看原始代码和数据。  
  公众号：数字生命卡兹克 · 2026-12-08 07:56

- [NVIDIA 在 NeurIPS 开放 Nemotron-Labs-Sigma、GR00T 2 等多款模型与工具](<https://blogs.nvidia.com/blog/neurips-open-models-research/>)  
  NVIDIA 在 NeurIPS 期间集中开放多款模型与工具：14B 参数的 Nemotron-Cascade 采用逐域级联训练，编码基准超越教师模型 DeepSeek-R1-0528 并在 2025 国际信息学奥林匹克获银牌水平；8B 级扩散式文本模型 Nemotron-Labs-Sigma 每步可写超过 16 个 token，为智能体提速，发布两周下载超 4 万次。  
  NVIDIA Blog（RSS） · 2026-12-08 06:09

- [Nathan Lambert 谈 RSI 背后的人为因素：组织比明星研究员更关键](<https://www.interconnects.ai/p/rsis-human-factors>)  
  Nathan Lambert 在 Interconnects 撰文讨论 RSI（递归自我改进）中的人为因素，认为组织架构可能比顶尖个体更重要。他以 Meta 重组 Llama 团队、转向 Muse 为例，称 xAI 因人才流失缺乏规划而受挫，并认为 Anthropic 若持续领先，稳定组织结构的权重高于 Claude Opus 6 的早期访问。  
  Nathan Lambert：Interconnects（RSS） · 2026-12-08 06:01

- [Simon Willison 开源基于 Cohere Transcribe 2 的实时转写 Web 应用](<https://simonwillison.net/2026/Dec/7/transcribe-2/>)  
  Simon Willison 借助 Claude Opus 5.5 构建了一个 Web 应用，为 Cohere 当天发布的 Transcribe 2 语音转文本模型增加实时转写能力，代码开源在 simonw/cohere-transcribe-ui。  
  Simon Willison 博客 · 2026-12-08 05:46

- [Claude Code v2.1.339 发布：新增 Haiku 5.5 模型选项与 Remote Control 功能](<https://github.com/anthropics/claude-code/releases/tag/v2.1.339>)  
  Claude Code v2.1.339 在 Bedrock、Vertex 和 Foundry 的 /model 中加入 Haiku 5.5，并为 Code Mode 新增 Remote Control、/background 和 /fork。该版本还修复了 worktree 被误删、CRLF/LF 混用文件行尾被重写、断线后回复消失及消息重复发送等问题。  
  Claude Code：GitHub Releases（RSS） · 2026-12-08 05:23

- [n8n 作者谈 AI 智能体的隐性成本：何时该用工作流替代](<https://blog.n8n.io/ai-agents-easy-today-costly-tomorrow/>)  
  n8n 作者 Ophir Prusak 分析为什么用纯提示词驱动 AI 智能体处理重复性任务会带来高成本、难维护和不可预测的结果：智能体每次运行都要从头推理，出错时难以调试。他建议用三个问题判断任务类型，重复且步骤明确的任务应改用可视化工作流，只在需要判断的步骤（如会议总结）嵌入 LLM，并可用 n8n Assistant 和 n8n 的 MCP 让 AI 生成可审查的工作流。  
  n8n Blog · 2026-12-08 02:30

- [Meta 发布 ASEA 智能体优化广告推理集群效率](<https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/>)  
  Meta 推出广告服务效率智能体 ASEA，一个协调专用子智能体的顶层编排系统，用于持续优化广告推理集群容量。上线前四个月内贡献了广告推理服务约三分之二的容量效率目标，并帮助一个团队在与前代大致相同的资源占用上上线了每请求计算量约两倍的模型。  
  Meta Engineering Blog（RSS） · 2026-12-08 01:00

- [千问创作首发上线阿里视频生成大模型 HappyWan](<https://mp.weixin.qq.com/s/d-JfICK7SPuEhXt7XyaciQ>)  
  千问创作12月8日首发上线阿里新一代视频生成大模型 HappyWan，即将在千问创作 PC 端和千问 APP 开启首次生成免会员。单次生成时长从最长30秒升级到45秒，支持2-45秒自定义和智能时长；单次最多支持70个参考输入，包括50张图片、10个视频、10个音频；还支持报时间戳对指定片段精准修改，如换人物、改动作、换台词。  
  公众号：千问APP（阿里） · 2026-12-08 00:55

- [在 Amazon SageMaker AI 上用 SGLang 前缀缓存加速 LLM 推理的实测教程](<https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai/>)  
  AWS 团队演示如何在 SageMaker AI 上通过 SGLang DLC 使用前缀缓存部署 LLM，并实测 DeepSeek-R1-Distill-Qwen-1.5B 与 7B 在 ml.g5.xlarge 上的表现。  
  AWS Machine Learning Blog · 2026-12-08 00:19

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

- [AWS 用强化学习训练生物医学数据库 Agent，Qwen3.6-27B 准确率从 47.8% 提升至 73.2%](<https://aws.amazon.com/blogs/machine-learning/optimize-biomedical-database-agents-on-agentcore-with-reinforcement-learning/>)  
  AWS 在 Amazon Bedrock AgentCore 上用 ART 工具包和 GRPO 强化学习，训练了两个基于 Qwen3.6-27B、分别查询 Open Targets 和 GWAS Catalog 的生物医学数据库 Agent。  
  AWS Machine Learning Blog · 2026-12-08 00:15

- [以系统为先：AWS 提出基础模型开发的智能体方法](<https://aws.amazon.com/blogs/machine-learning/foundation-first-an-agentic-approach-to-foundation-model-development/>)  
  AWS 提出一种“智能体优先”的基础模型开发思路：先用现成模型结合企业数据、工具和护栏搭建系统，只有当系统暴露出无法在系统层解决的能力缺口时才训练模型。该框架建议先定义技术指标与业务指标、建立基线系统，再按缺口选择 SFT 或 CPT，并最终用定制模型替换系统中的现成模型。  
  AWS Machine Learning Blog · 2026-12-08 00:12

- [NVIDIA 详解如何在 Vera Rubin 和 Blackwell 上高吞吐部署 Amazon Ergo 编码智能体](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>)  
  NVIDIA 工程师与 RadixArk、SGLang 团队合作为 Amazon Ergo（1.1T 总参数、55B 激活、1M 上下文的开放权重编码模型）优化推理软件，覆盖投机解码、MegaMoE 跨 GPU 专家通信和分层 KV 缓存复用。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-08 00:00

- [Preferred Networks 推出翻译专用 LLM PLaMo 3 Translate 8B API，价格低至海外翻译 API 的 1/30 以下](<https://www.preferred.jp/ja/news/pr2026208>)  
  Preferred Networks 于当日开放翻译特化型 LLM PLaMo 3 Translate 8B 的 API，开发者无需自备 GPU 即可通过 PLaMo 服务器对网站、应用、游戏等实现 53 种语言的高质量自动翻译。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [Preferred Networks 推出 PLaMo 3 Translate 8B 翻译API，价格低至海外API的1/30](<https://www.preferred.jp/ja/news/pr20261208>)  
  Preferred Networks 开始提供 PLaMo 3 Translate 8B 翻译特化 LLM 的 API，支持53种语言，输入100万 token 66日元、输出100万 token 275日元，价格在常用海外翻译API的1/30以下，并到2027年1月31日提供每日约200万字的免费额度。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [迪拜哈利法塔开发商 Emaar 创始人：AI 智能体已接管核心业务，警告大模型厂商须为安全负责否则将起诉](<https://the-decoder.com/burj-khalifa-builder-bets-on-ai-agents-and-warns-labs-theyll-face-lawsuits-if-they-cant-keep-their-models-in-check/>)  
  迪拜哈利法塔开发商 Emaar Properties 创始人 Mohamed Ali Alabbar 表示，AI 智能体已在其公司承担深度面试、股市报告、电商采购与供应链分析、酒店翻新报价审核等核心任务，但结果仍由内部工程师现场核验。他同时称公司近期遭遇大量来自恶意 AI 智能体的网络攻击，要求大型 AI 厂商做好安全，否则将提起诉讼，并呼吁像核能一样建立国际安全规则。  
  The Decoder：AI News（RSS） · 2026-12-07 23:37

- [CoreWeave 拟以每股 60 美元组合价发行股票及认股权证，计划募资约 30 亿美元](<https://www.ithome.com/1/038/291.htm>)  
  AI 云服务商 CoreWeave 向美国 SEC 提交初步招股说明书补充文件，计划发行 700 万股 A 类普通股、5000 万份可分离认股权证及 4300 万份预融资认股权证，预计募集约 30 亿美元，净收入约 29.7 亿美元。  
  IT之家·人工智能 · 2026-12-07 21:57

- [G42 CEO 肖鹏警告：全球 AI 规则来不及阻止重大网络安全或生物技术事故](<https://the-decoder.com/g42-ceo-peng-xiao-warns-global-ai-rules-will-arrive-too-late-to-stop-a-major-cybersecurity-or-biotech-incident/>)  
  G42 CEO 肖鹏在 GITEX AI Summit 2026 上警告，全球 AI 规则将赶不上阻止重大网络安全或生物技术事故，认为只有这类事件才能促使政府与企业联手。他提出对齐人类核心价值与遏制强大 AI 是两大优先事项，并称智能体 AI 或需为每个 AI 员工配 9 名监督者。G42 仍在推进阿联酋数据中心扩张，预计当地数据中心对欧洲过半区域延迟低于 60 毫秒。  
  The Decoder：AI News（RSS） · 2026-12-07 20:04

- [Arena 大模型周榜：Gemini 4 Carbon High 居首，智谱 GLM 5.4 首登两榜](<https://www.ithome.com/1/038/082.htm>)  
  Arena 第 49 周大模型周榜显示，谷歌 Gemini 4 Carbon \(High\) 以 1527 分蝉联综合榜第一，前 10 名排名与上周完全一致。智谱 GLM 5.4 \(Max\) 首次入榜，分别在前端开发榜排第 16、智能体榜排第 27；可灵 Kling 4.0 重新入榜并守住视频榜第 4。国产模型综合榜最高仍是月之暗面 Kimi K3 \(Max\) 的第 22 名。  
  IT之家·人工智能 · 2026-12-07 16:09

- [MiniMax 闫俊杰谈 M4 模型：内部自评 50 分，强化学习算力占比将提升至 50%](<https://www.ithome.com/1/038/002.htm>)  
  12 月 6 日 MiniMax 伙伴日上，创始人闫俊杰介绍 M4 语言模型与 H3 视频模型进展，称 M4 是现在国内最好的模型但内部只做到 50 分。M4 底座规模 2.7T，强化学习目前占整体算力 20%，下一版计划推高到 50%；自研稀疏注意力机制 MSA2 对应约 500 倍效率提升，并把 KV 计算放进 SSD（命名 MFlashKV）。  
  IT之家·人工智能 · 2026-12-07 15:03

- [张朝阳谈 AI 短剧：就是电子榨菜，看多了也有点烦](<https://www.ithome.com/1/037/996.htm>)  
  张朝阳在 2026 搜狐视频关注流国风盛典上谈及 AI 短剧，称其降低了制作门槛、是更大范围的市场选择，能抓住人的爽点，但“就是多巴胺、电子榨菜，看多了也有点烦”。他还表示大模型已在数学、物理等科研中展现价值，但算力与数据中心成本高，商业回报仍需时间证明；关注流对 AI 生成内容保持开放，前提是账号背后为真人。  
  IT之家·人工智能 · 2026-12-07 14:47

- [阿里云灵骏真武 M890 超节点新增宁夏中卫可用区，单集群可达 10 万卡规模](<https://www.ithome.com/1/037/966.htm>)  
  阿里云灵骏真武 M890 超节点实例新增中卫可用区，即日起企业可在云上直接调用，单集群可达 10 万卡规模。该实例采用平头哥自研 GPU 真武 M890，通过自研 Switch 芯片将 64 张卡连成一个计算单元，单实例显存 9TB、互联带宽 51.2TB/s，可支撑数万亿参数大模型的高效推理。  
  IT之家·人工智能 · 2026-12-07 14:32

- [阶跃星辰首席科学家张祥雨谈 Coding 表征、RSI 与 Step 5 架构](<https://mp.weixin.qq.com/s/IyeRWMM8FadW1DMRBare3g>)  
  阶跃星辰首席科学家张祥雨 12 月 2 日在清华大学交叉信息研究院与助理教授吕凯风对话，分享对大模型前沿技术的思考。他提出 Coding 是物理世界一种有语义的表征方式，做数据本质是在设计一个 SOTA 优化器，让模型产生 On-policy 数据是 RSI 最关键的部分，并称在轨迹数据生产上与美国差距最大。  
  公众号：阶跃星辰（Step） · 2026-12-07 14:00

- [Simon Willison 介绍 LLM 生成 UI 的坏味道清单及审查方法](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>)  
  Simon Willison 介绍 Taylor Finley 收集的 LLM 生成界面坏味道 Gist，如 ALL CAPS 小标题、语境泄漏文案和卡片嵌套等 Claude 常见习惯。该 Gist 可粘贴给 agent 执行审查，作者在自己项目中试用后发现了一个此前未清除的问题。  
  Simon Willison 博客 · 2026-12-07 13:33

- [AI沃茨公开用Grok Bot加XHunt MCP定向获取AI一手热点的工作流](<https://mp.weixin.qq.com/s/K6HLOFT0Jhac6E1_ywhH4A>)  
  作者分享了定制AI热点监控的方法：放弃12个平台的全量监控，聚焦46人X List，用Gemini 4 Neon按deepen-task思路重写提示词，改为24小时主路加6小时补路的双路检索，强制一手溯源、事件级去重和覆盖披露。  
  公众号：卡尔的AI沃茨 · 2026-12-07 10:05

- [Hugging Face 团队分享为开源模型训练 harness 适配器的完整方法与实测数据](<https://huggingface.co/blog/harness-adapters-for-all>)  
  Hugging Face 团队介绍如何用 TRL 的异步 GRPO 训练 LoRA 适配器，让开源权重模型更好地适配 Pi、Codex CLI、Hermes Agent 等六种 harness。  
  Hugging Face 官方团队博客 · 2026-12-07 08:00

- [后训练与微调有什么区别：Together AI 两项训练服务对比](<https://www.together.ai/blog/post-training-vs-fine-tuning>)  
  Together AI 发文区分后训练与微调：微调是其 Fine-Tuning 服务代跑训练循环，后训练是其 Post-Training 服务由用户自己编写训练循环、平台提供 GPU 与采样。  
  Together AI 研究与产品博客（RSS） · 2026-12-07 08:00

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

[返回面板](../README.md) · [上一页](model-2.md) · [下一页](model-4.md) · 第 3 / 5 页
