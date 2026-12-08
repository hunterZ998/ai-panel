# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页

## 赛道研究

**用完成一次任务的总成本比较模型**　模型按能力和价格分档后，高频应用的毛利取决于实际调用次数、重试和成功率。较低的 Token 单价只有在交付质量相当时才有比较意义。

验证　在同一任务集上记录成功率、重试次数和每次成功的成本。

出处　AI策略组-本周三知-20261101.docx，第 16 段

**便宜的模型，完成一项合格任务也更便宜吗？**　周报判断，模型竞争正转向每项成功任务的成本。两个模型即使每百万 Token 的报价相近，完成同一任务所需的输出长度、调用次数和重试也可能让实际账单拉开。

出处　AI策略组-本周三知-20261101.docx · 正文第16段

- 支持 · [MathArena 11 月 13 日新增评测：两个基础单价相同的模型，每题账单相差约 14 倍](<https://matharena.ai/models/gemini_gemini_4_carbon>) · 10 月 BrokenArXiv 同题组中，Carbon 每题 18.06 美元、得分 82.72%，Sol 为 1.30 美元、80.25%。两者列示基础输入/输出价同为每百万 Token 2/10 美元。相近得分下，单价无法区分实际成本；两者推理配置、执行框架不同，且不含人工返工，不能直接当企业工单成本。

- 相关 · [千问公布 Work360 任务成本与用量对照](<https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max>) · 厂商同时报告用量和平均任务成本，印证可测量的成本项。没有同一验收标准下的失败、重试与返工总账，尚不能判定单位成功成本排序发生变化。

### 世界动作模型从伙伴测试走向开放适配

Runway公开Praxis-1权重及推理、微调代码，采用Apache 2.0。

**判断**　若模型可跨本体迁移且适配成本下降，竞争优势可能更多落在真实数据、控制接口和部署反馈。

**验证**　比较跨本体任务成功率、适配数据量和工程时长，并记录推理硬件、控制延迟、人工接管及长时间运行失败。

[Runway Praxis-1公开发布](<https://runway.com/news/company-news/praxis-1-is-now-available>) · [The Embodiment Gap in Robot Foundation Models](<https://arxiv.org/html/2608.18433>)

### 千问 4 Max 的任务成本降幅能否带进业务预算？

阿里在自有 Work360 评测上报告，相比上代，High 推理档消耗的 Token 少了 35%，平均每项任务成本下降约 60%。独立测试方 Spring Prompt 在商品文案测试中测得，千问 4 Max 有 39.3% 可稳定直接发布，定价相近的 GPT-6.1 Terra 为 64.3%。

**判断**　模型选型应按具体交付物分别核算每份合格产出的成本。生成一份文案更便宜，只有在修改和重试没有吃掉节省时，才会降低交付成本。

**验证**　固定商品、合规规则和验收人，对每个模型重复跑相同简报；计入失败调用及编辑工时，再比较每份可上线文案的总成本。

[阿里云发布说明与 Work360 结果](<https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max>) · [Spring Prompt 独立商品文案等任务评测](<https://springprompt.com/blog/qwen4-max-review>)

## 相关资讯 · 103 条

- [863计划40年｜探访芜湖智算中心：澎湃 AI 算力背后的节能密码](<https://www.163.com/dy/article/LDKTC4DU0514R9OJ.html>)  
  网易科技频道 · 网易号 · 2026-12-08 15:31

- [占全球六成，我国变压器产能全球第一](<https://36kr.com/newsflashes/4103235476473352?f=rss>)  
  中国电力企业联合会最新数据显示，今年以来，依托完整的产业体系、产品解决方案和科技创新能力，中国电力装备出口结构持续优化，高端产品出海步伐加快。今年，随着全球AI算力需求爆发、数据中心建设提速，“变压器”这个传统电力设备成了“香饽饽”。数据显  
  36氪 · 2026-12-08 15:06

- [“中国芯片首富”盯上AI算力，花84亿并购光芯片黑马](<https://www.tmtpost.com/8232302.html>)  
  “中国芯片首富”虞仁荣又一次出手了。  
  钛媒体 · 2026-12-08 14:11

- [雷军一年收获11个IPO，押中宇树、智谱、MiniMax](<https://www.tmtpost.com/8232693.html>)  
  雷军一年投出了11个IPO！  
  钛媒体 · 2026-12-08 14:08

- [机构：GPU与ASIC加速竞逐，AI芯片液冷渗透率将逾60%](<https://36kr.com/newsflashes/4103176982775561?f=rss>)  
  36氪获悉，根据TrendForce集邦咨询最新分析，尽管2026年末市场出现一些变化，但是考虑到云端服务供应商（CSP）等对于Agentic AI、大语言模型训练及AI推理等需求仍有一定支撑，估计2027年全球AI芯片出货量可望维持双位数  
  36氪 · 2026-12-08 14:07

- [GPT-6.3和Sonnet 5.6双双偷跑！基模狂卷停不下来了](<https://www.163.com/dy/article/LDKO1S6F0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-12-08 13:58

- [CoreWeave获得30亿美元战略投资](<https://www.itjuzi.com/investevent/14709396>)  
  CoreWeave是一家专注于GPU工作负载的云基础设施提供商。传统的服务提供商并没有为AI/ML、娱乐和生命科学等领域的算力而设计。由于其专业化，CoreWeave声称其服务的速度比传统云厂商快达35倍，成本低80%。近日，Core…  
  IT桔子 · 2026-12-08 13:30

- [Base Labs 在 NeurIPS 2026 展示三篇论文：KV cache 压缩、视觉适配器与持续学习](<https://labs.baseten.co/articles/base-labs-at-neurips-2026>)  
  Base Labs 在 NeurIPS 2026 展示三篇论文。第一篇将两模块 Perceiver 精简为单层单头注意力写入器 Fast Diamond，在 Qwen3-4B 上以每文档 0.05 秒达到 92.5% MCQ 准确率（全上下文 98.3%，Cartridges 80.6%）。  
  Baseten Base Labs：模型研究 · 2026-12-08 13:07

- [Latent Space AINews：NeurIPS 2026 现场报告与 2026 年度百篇论文盘点](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)  
  Latent Space 发布 NeurIPS 2026 现场报告与年度论文盘点。本届会议在悉尼举行，主赛道投稿 30,709 篇，同比增长 42%。作者结合与 alphaXiv 的对谈，给出四位嘉宾各自的年度推荐论文，包括《Finetuning with Sampling》《LeJEPA》《Recursive Language Models》以及小米 MiMo-V2.6 的强化学习训练曲线观察。报告归纳本届 NeurIPS 研究风向重新回到模型构建与训练，扩散架构、预训练与中期训练、可解释性、持续学习、循环 Tr…  
  Latent Space（RSS） · 2026-12-08 12:26

- [Google X Founder Says AI Pushes Humanity Towards Technological Escape Velocity](<https://www.tmtpost.com/8232652.html>)  
  While much of the public conversation surrounding artificial intelligence has focused on chatbots, language models an…  
  钛媒体 · 2026-12-08 12:15

- [阿里视频大模型HappyWan发布：45秒，一次成片，720p价格低至0.6元/秒](<https://www.163.com/tech/article/LDKAS2TB00098IEO.html>)  
  网易科技 · 2026-12-08 10:07

- [微软发布 Sico-GUI 本地安卓操作模型，基于阿里 Qwen3.5 开发](<https://www.ithome.com/1/038/385.htm>)  
  微软 12 月 5 日发布 Sico-GUI 本地 AI 模型，可截屏识别界面并根据指令点击、滑动、输入，替用户操作安卓应用，共 8 亿、20 亿、40 亿、90 亿四种参数规格，基于阿里 Qwen3.5 而非自家 Phi Silica 或 MAI 系列。  
  IT之家·人工智能 · 2026-12-08 10:05

- [阿里巴巴正式发布新一代视频生成大模型HappyWan](<https://www.jiemian.com/article/15419038.html>)  
  阿里巴巴新一代视频生成大模型HappyWan正式发布。HappyWan在生成时长、全能参考、画面质感、多语言适配以及精准编辑等维度全面升级，可单次直出45秒视频，支持70组全模态参考，覆盖数十种语言与方言，支持时间戳精准编辑。  
  IT桔子 · 2026-12-08 09:37

- [Workflow SDK 新增实验性限流 API experimental\_rateLimit\(\)](<https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits>)  
  Workflow SDK 在 5.8.0 及以上版本中新增实验性 API experimental\_rateLimit\(\)，让同一项目和环境下的所有运行共享同一个 key 的调用配额，避免上千次运行同时触发。调用可限制模型或 API 调用频率，例如 key 设为 "openai"、limit 60、period "1m" 即每分钟最多 60 次；需要等待的调用会挂起运行且不消耗算力。  
  Vercel AI 动态 · 2026-12-08 09:00

- [蓝色起源完成超100亿美元A轮融资](<https://www.pedaily.cn/first/199074.shtml>)  
  12月7日，蓝色起源（Blue Origin）宣布完成超过100亿美元的A轮融资，投资方包括亚马逊、英伟达和OpenAI。本轮融资由Coatue和公司创始人杰夫·贝索斯领投，因认购踊跃而超额完成，融资后公司估值超过1400亿美元。（钛媒体）  
  投资界 · 2026-12-08 08:18

- [8点1氪丨优衣库回应VOGUE穿搭挑战争议；袁记云饺在港交所挂牌上市；全球亿万富豪人数首次突破3000人](<https://36kr.com/p/4102817147684361?f=rss>)  
  今日热点导览 特斯拉与SpaceX宣布终止潜在合并谈判 LG电子将在CES2027前推出AI电视 Claude多个模型出现错误率上升，Anthropic：正在调查 比特币暴涨超8%，近18万人爆仓 英伟达GPU出现安全漏洞，数据中心遭黑客入  
  36氪 · 2026-12-08 08:01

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

- [Preferred Networks 推出翻译专用 LLM PLaMo 3 Translate 8B API，价格低至海外翻译 API 的 1/30 以下](<https://www.preferred.jp/ja/news/pr2026208>)  
  Preferred Networks 于当日开放翻译特化型 LLM PLaMo 3 Translate 8B 的 API，开发者无需自备 GPU 即可通过 PLaMo 服务器对网站、应用、游戏等实现 53 种语言的高质量自动翻译。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [Preferred Networks 推出 PLaMo 3 Translate 8B 翻译API，价格低至海外API的1/30](<https://www.preferred.jp/ja/news/pr20261208>)  
  Preferred Networks 开始提供 PLaMo 3 Translate 8B 翻译特化 LLM 的 API，支持53种语言，输入100万 token 66日元、输出100万 token 275日元，价格在常用海外翻译API的1/30以下，并到2027年1月31日提供每日约200万字的免费额度。  
  Preferred Networks：AI 研究与产品 · 2026-12-08 00:00

- [迪拜哈利法塔开发商 Emaar 创始人：AI 智能体已接管核心业务，警告大模型厂商须为安全负责否则将起诉](<https://the-decoder.com/burj-khalifa-builder-bets-on-ai-agents-and-warns-labs-theyll-face-lawsuits-if-they-cant-keep-their-models-in-check/>)  
  迪拜哈利法塔开发商 Emaar Properties 创始人 Mohamed Ali Alabbar 表示，AI 智能体已在其公司承担深度面试、股市报告、电商采购与供应链分析、酒店翻新报价审核等核心任务，但结果仍由内部工程师现场核验。他同时称公司近期遭遇大量来自恶意 AI 智能体的网络攻击，要求大型 AI 厂商做好安全，否则将提起诉讼，并呼吁像核能一样建立国际安全规则。  
  The Decoder：AI News（RSS） · 2026-12-07 23:37

- [GPT-6.3大量灰测流出，OpenAI回来了](<https://36kr.com/p/4101852503737600?f=rss>)  
  GPT-6.3要来了？ 今天早上，OpenAI即将发布GPT-6.3 Astra与GPT-6.3 Sol的消息，已经传遍全网。 最近几天，很多用户陆续发现：在后台选中GPT-6.2 Astra时，会被路由到一个神秘新模型。 有人叫它「Ast  
  36氪 · 2026-12-07 21:10

- [通用大模型开始操控机器人，专有模型还有必要吗？](<https://36kr.com/p/4101890328123267?f=rss>)  
  机器人行业最近出现了一次颇有意味的角色互换。 过去，机器人公司向客户解释，为什么通用大模型不懂重力、摩擦力和关节控制，为什么必须另做一套具身智能模型。如今，原本用于聊天、编程和处理办公任务的通用模型，开始直接给机械臂下达动作指令。 10月2  
  36氪 · 2026-12-07 20:57

- [豆包死磕“10万亿”](<https://36kr.com/p/4101960032666880?f=rss>)  
  今年下半年以来，字节跳动在大模型上呈现出一种很明显的反差。 一方面，字节一直高调传递要做大模型的决心，但主力语言基模却迟迟没有新一代大版本产出。自今年6月下旬发布豆包2.1之后，虽然9月曾对2.1 Pro做过一次升级，但原计划8月推出的豆包  
  36氪 · 2026-12-07 20:48

- [用AI跑了通宵，一觉醒来欠了35.6万元，开发者被催收后怒斥：1341元预算形同虚设，Google预警邮件迟到近10小时](<https://36kr.com/p/4102040023991297?f=rss>)  
  一觉醒来，AI 还在后台“跑”，信用卡却被刷“爆”了。 近日，一位开发者 @sheep1165 在 Reddit 上发帖控诉，自己在 Google Cloud 旗下 AI 开发平台 Vertex AI 上通宵运行 Gemini 2.5 Fl  
  36氪 · 2026-12-07 20:09

- [三大门户的AI避险记](<https://36kr.com/p/4101946560140933?f=rss>)  
  “这个钱是烧不完的。” 2026年11月底，在搜狐视频关注流舞蹈盛典的后台，张朝阳又被记者问到一个老问题：搜狐为什么没有做大模型。这一次，他的回答比过去更直接。他说， 自己对当年没有入场感到庆幸。看到国内外大模型企业持续投入算力，甚至有些后  
  36氪 · 2026-12-07 18:48

- [Hugging Face 团队分享为开源模型训练 harness 适配器的完整方法与实测数据](<https://huggingface.co/blog/harness-adapters-for-all>)  
  Hugging Face 团队介绍如何用 TRL 的异步 GRPO 训练 LoRA 适配器，让开源权重模型更好地适配 Pi、Codex CLI、Hermes Agent 等六种 harness。  
  Hugging Face 官方团队博客 · 2026-12-07 08:00

- [后训练与微调有什么区别：Together AI 两项训练服务对比](<https://www.together.ai/blog/post-training-vs-fine-tuning>)  
  Together AI 发文区分后训练与微调：微调是其 Fine-Tuning 服务代跑训练循环，后训练是其 Post-Training 服务由用户自己编写训练循环、平台提供 GPU 与采样。  
  Together AI 研究与产品博客（RSS） · 2026-12-07 08:00

- [Together AI 实测 Kimi K3.1 Pro API：定价、缓存与代码示例](<https://www.together.ai/blog/kimi-k3-1-pro-api>)  
  Together AI 发布 Kimi K3.1 Pro 的 API 使用指南，模型已在其 Serverless Inference 上线，模型字符串为 moonshotai/Kimi-K3.1-Pro，定价为输入每 1M token $2.00、缓存输入 $0.20、输出 $10.00。  
  Together AI 研究与产品博客（RSS） · 2026-12-07 08:00

- [Manus 2.0 登顶 DesignArena 幻灯片排行榜](<https://manus.im/zh-cn/blog/manus-design-arena-slides>)  
  Manus 2.0 在 Intelligence 发布的 12 月 7 日 DesignArena 幻灯片排行榜中位列综合第一，Elo 评分 1315，领先 Claude Code 中的 Claude Opus 5.5（1311）、Playyy（1285）和 Gamma 5（1248）。  
  Manus：Blog（网页） · 2026-12-07 00:00

- [Anthropic 与 OpenAI 封锁蒸馏后，中国开发者转向 Google 的 Gemini 4](<https://the-decoder.com/chinese-ai-developers-target-googles-gemini-4-for-distillation-after-anthropic-and-openai-lock-down-their-models/>)  
  据 The Information 报道，在 Anthropic 和 OpenAI 加强限制后，中国 AI 开发者转向通过蒸馏获取 Google 新的 Gemini 4 Carbon 与 Gemini 4 Neon 的能力，Google DeepMind 已发现异常访问模式并封禁可疑账号。  
  The Decoder：AI News（RSS） · 2026-12-06 00:07

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
