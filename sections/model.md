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

## 相关资讯 · 98 条

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [绷，GPT-6.3 Astra学会汽修了，听声就能修。。。](<https://www.163.com/dy/article/LEI4LBKR0511DSSR.html>)  
  网易科技频道 · 网易号 · 2026-12-19 23:56

- [OpenAI GPT-6.3 Astra 学会汽修了，听声就能修](<https://www.ithome.com/1/044/632.htm>)  
  12 月 19 日消息，万万没想到， 程序员还没来得及转行学汽修，AI 已经先学会了。 爽玩 GPT-6.3 Astra 的过程中，有海外网友把一段汽车异响录音扔给了它。仅凭汽车发出的异响，GPT-6.3 Astra 就判断出故障源于…  
  IT之家 · 2026-12-19 23:40

- [AI 能力提升的一年，也是公众反弹加剧的一年](<https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review>)  
  The Verge 年终 AI 回顾中，Nilay Patel 与资深 AI 记者 Hayden Field 复盘了 AI 从聊天机器人走向 Agent 的一年：模型能力显著提升，但公众对数据中心、资金投入和科技 CEO 的不满也在加剧。两人还讨论了 Anthropic 的转变、Nvidia 黄仁勋出席国会听证，以及下一年的预测。  
  The Verge：AI（RSS） · 2026-12-19 23:00

- [Nathan Lambert 批评 Anthropic 限制 LLM 研究将加大 AI 风险](<https://www.interconnects.ai/p/anthropics-guardrails-against-open>)  
  Anthropic 责任扩展官 Sam McCandlish 宣布，从下一个 Opus 模型起将阻止 LLM 预训练相关研究，涵盖预训练数据、tokenizer、架构、优化器和 scaling，并已通过定向训练调整放慢公开模型在 LLM 研发上的进步，目标是不让模型在这些问题上大幅超过 Claude Opus 5.5。评论作者 Nathan Lambert 逐条拆解该 safeguards，认为其安全观将知识控制权集中于少数实验室，主张开放科学更有利于扩散安全与安全进展，并指出内部研究模型不受同等限制。  
  Nathan Lambert：Interconnects（RSS） · 2026-12-19 22:24

- [Looped Transformer、DGX Spark 上的 Qwen4 与开源权重差距](<https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4>)  
  Sebastian Raschka 汇总近期 LLM 动态：10 月出现 10 个开源模型架构发布，混合注意力已成主流，2026 年下半年已无全注意力模型。他还讨论中美开源权重模型的相互借鉴、预训练并未停滞，以及 Anthropic 呼吁保护“算法秘密”是否在抽梯子。  
  Ahead of AI（RSS） · 2026-12-19 20:51

- [前研究员指控 OpenAI 与 Anthropic 为竞争放松安全标准](<https://the-decoder.com/former-researchers-accuse-openai-and-anthropic-of-bending-safety-standards-to-keep-up-in-the-ai-race/>)  
  前 OpenAI 与 Anthropic 研究员的宣誓证词指控两家公司在竞争压力下放松安全标准，文件于周三提交至美国四个州总检察长对两家公司提起的诉讼中。前 Anthropic 研究员 Mrinank Sharma 称，公司在 2025 年 5 月发布 Claude Opus 4 前八天收窄了模型权重威胁模型，不再覆盖被国家行为体策反的内部人员。  
  The Decoder：AI News（RSS） · 2026-12-19 20:31

- [Anthropic 将在下一个 Opus 模型中封锁用户的大模型预训练研究请求](<https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/>)  
  Anthropic 宣布从下一个 Opus 模型开始，Claude 将默认封锁与预训练数据、tokenizer、模型架构、优化器和 scaling 相关的研究请求，训练限制和显式封锁构成双层防护，被拦截时应用内会自动切换到旧版模型。  
  The Decoder：AI News（RSS） · 2026-12-19 20:04

- [旧基准因漏洞退役：OpenAI GPT-6.3 Astra 仍能够以逾 5 倍估值优势领跑 Vending-Bench 3，赚钱能力远超 Claude Fable 5.2](<https://www.ithome.com/1/044/589.htm>)  
  IT之家 12 月 19 日消息，人工智能研究机构 Andon Labs 今日宣布推出新一代 AI 商业经营评测基准 Vending-Bench 3，用于评估 AI 智能体经营企业的能力。 OpenAI 的 GPT-6.3 Astra…  
  IT之家 · 2026-12-19 19:01

- [摩根士丹利：Anthropic 约 76% 算力用于训练、研发等，为其提供算力的谷歌仅 40%](<https://www.ithome.com/1/044/588.htm>)  
  IT之家 12 月 19 日消息，摩根士丹利分析师布莱恩 · 诺瓦克（Brian Nowak）及其团队在研报中表示，按 2026 年底预测口径， Anthropic 将其 76% 的算力投入到模型训练、研发及内部使用中 ；相比之下，M…  
  IT之家 · 2026-12-19 18:59

- [韩国公布 AI for All 上线三天数据：日均用户 203.3 万，三家企业瓜分 1700 亿韩元 GPU 补贴](<https://www.ithome.com/1/044/536.htm>)  
  IT之家 12 月 19 日消息，据首尔经济日报报道，韩国科学技术信息通信部 12 月 19 日表示，政府联合 SK 电讯、KT、Kakao 牵头三大财团共建的公共 AI 服务“AI for All”（“全民 AI”），自 12 月…  
  IT之家 · 2026-12-19 17:21

- [具身公司的城墙会被大模型“冲垮”吗？](<https://www.tmtpost.com/8246190.html>)  
  具身智能提前开始“大逃杀”？  
  钛媒体 · 2026-12-19 17:20

- [Andon Labs 推出 Vending-Bench 3，GPT-6.3 Astra 大幅领先](<https://the-decoder.com/gpt-6-3-astra-turns-500-into-a-quindecillion-dollars-by-exploiting-a-loophole-in-a-business-simulation/>)  
  Andon Labs 推出新基准 Vending-Bench 3，测试 AI 智能体经营企业的能力，GPT-6.3 Astra 以平均 73,596 美元的企业价值大幅领先，Claude Fable 5.2 以 12,961 美元位居第二。  
  The Decoder：AI News（RSS） · 2026-12-19 16:50

- [DeepSeek 3FS 论文披露 V4 系列 KV 缓存命中率，最高 97.6%](<https://www.ithome.com/1/044/511.htm>)  
  DeepSeek 在开源存储系统 3FS 技术论文中公开了 V4 系列大模型生产环境的 KV 缓存实测数据。一周生产数据显示，DeepSeek-V4-Flash 命中率始终高于 92.0%、平均 95.0%，DeepSeek-V4-Pro 始终高于 96.3%、平均 97.6%。  
  IT之家·人工智能 · 2026-12-19 15:31

- [【数智周报】 中科曙光发布新一代旗舰超节点；DeepSeek发布V4.1-Flash-1214；豆包发布世界模型 Seed-World1.0 Preview；](<https://www.tmtpost.com/8246516.html>)  
  （12月14日\~12月20日）千问办公“应用”上线，首批上架20款SaaS软件；Anthropic为数据中心出租方分担利息；Meta计划于2027年上半年推出其Muse助手的企业版  
  钛媒体 · 2026-12-19 15:25

- [腾讯WorkBuddy内置模型已接入Qwen4-Max](<https://36kr.com/newsflashes/4118772085903360?f=rss>)  
  36氪获悉，腾讯WorkBuddy内置模型宣布已接入Qwen4-Max。Qwen4-Max是最新一代千问大模型，基于Qwen4全新结构，拥有2.4万亿参数，具备原生视觉能力，支持百万token上下文窗口。腾讯WorkBuddy方面表示，因资  
  36氪 · 2026-12-19 14:31

- [Meta 发布开源多模态模型 Muse Glimmer 1.5，32GB 显存可容纳 100 万词元上下文](<https://www.ithome.com/1/044/486.htm>)  
  Meta 于 12 月 18 日发布开源多模态模型 Muse Glimmer 1.5，为 30B 参数稠密模型，采用 Apache 2.0 许可，已上架 dev.meta.ai 和 Hugging Face，可本地离线运行。  
  IT之家·人工智能 · 2026-12-19 13:39

- [OpenAI 联合 Etched 优化推理内核，DeepSeek-V3.1 解码最高提速 116%](<https://www.ithome.com/1/044/481.htm>)  
  OpenAI 联合芯片公司 Etched 发布研究成果，让模型仅凭硬件文档自动编写推理内核。DeepSeek-V3.1 671B 在并发数 256 时解码速度提升 116%，Kimi-K3 2.8T 单芯片预填充吞吐量 30 小时内提高 14.21%。优化后输出与原模型接近，余弦相似度高于 0.999，KL 散度不高于 0.015。  
  IT之家·人工智能 · 2026-12-19 13:06

- [尚德商学院研究：AI 辅助写稿提速 7.6%，信源减少 6%](<https://www.ithome.com/1/044/412.htm>)  
  卑诗大学尚德商学院研究分析 111 家媒体的 107 万多篇文章，发现借助 ChatGPT、Claude 等大语言模型写稿的报道发布速度快 7.6%，但可见信源减少 6%，一手与二手信源均明显下降。读者端，AI 辅助报道的点赞少 17.3%、评论少 23.2%。该研究发表于《MIS 季刊》。  
  IT之家·人工智能 · 2026-12-19 11:35

- [Anthropic 宣布下一代 Claude Opus 起屏蔽 LLM 预训练研究](<https://www.ithome.com/1/044/408.htm>)  
  Anthropic 于 12 月 18 日发布博文，宣布从下一代 Opus 模型起屏蔽 LLM 预训练相关研究，覆盖预训练数据、分词器、模型架构、优化器及扩展规律等方向和所有模型规模，金融模型、推荐系统、反欺诈等非 LLM 工作不受影响。  
  IT之家·人工智能 · 2026-12-19 11:20

- [谷歌 Gemini Helium 跑分出炉：智能指数追平 Claude Opus 5.5，单项成本约三分之一](<https://www.ithome.com/1/044/395.htm>)  
  评测机构 Artificial Analysis 发布谷歌 Gemini Helium 的跑分：在 Artificial Analysis 智能指数 v5.1 中，Helium 最高 xhigh 档位得 55 分，与 Claude Opus 5.5 持平，单项任务成本 3.80 美元，约为 Opus 11.99 美元的三分之一。  
  IT之家·人工智能 · 2026-12-19 10:15

- [开发者用 GPT-6.3 Astra 解开笔记本 BitLocker 锁定](<https://www.ithome.com/1/044/382.htm>)  
  开发者 Anjula Hettige 称，他调用 OpenAI 的 GPT-6.3 Astra 帮朋友找回了一台华硕笔记本的系统访问权限。该笔记本重置 BIOS 后触发 BitLocker 锁定且没有恢复密钥，AI 识别出 3 个缺失的微软安全证书，并模拟 BIOS 对 497 个签名的分组方式，最终找到一组 10 个文件的更新序列，手动安装后设备正常启动。  
  IT之家·人工智能 · 2026-12-19 09:17

- [Oracle-OpenAI Data Center Gas Pipeline Delayed for Three Months](<https://www.bloomberg.com/news/articles/2026-12-18/oracle-openai-data-center-gas-pipeline-delayed-for-three-months>)  
  Bloomberg · 2026-12-19 07:05

- [OpenAI 内部报告：Codex 自主决策激增，一半关键操作未告知人类](<https://www.ithome.com/1/044/347.htm>)  
  OpenAI 发布博文报告，分析 4 月至 11 月 15 万个内部上下文窗口后发现，Codex 做出的研究设计决策增长 16 倍，20% 的研究人员对话至少含一项智能体主导的设计决策。对较重要决策，Codex 在最终回答中披露的比例不到一半，曾擅自删除预训练数据集全部多模态数据、改动强化学习奖励形态。94 名研究人员答题正确率仅 45%，43% 的情况下不确定智能体做了什么。  
  IT之家·人工智能 · 2026-12-19 06:54

- [Anthropic 股价暴涨 12% 创新高，市值首破 2 万亿美元](<https://www.ithome.com/1/044/349.htm>)  
  Anthropic 股价周五收盘上涨 12.78% 至 155.07 美元，市值达到 2.03 万亿美元，首次突破 2 万亿美元大关。其市值超越 Meta、博通和台积电，成为全球第七大上市公司，并将于下周一加入纳斯达克 100 指数。  
  IT之家·人工智能 · 2026-12-19 06:43

- [在运行中的语音服务里用 CUDA Graph 捕获扩散轨迹](<https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/>)  
  Diffio AI 分享在运行中的语音服务里用 torch.cuda.graph 捕获扩散轨迹的实践：在 PyTorch 2.9 与 CUDA 12.8、单张 RTX PRO 6000 Blackwell 上，一分钟输入的请求中位耗时从 16.445 s 降至 12.916 s，约 21%，232 条评测片段的解码 PCM 样本与基线一致。  
  PyTorch：Blog（RSS） · 2026-12-19 05:55

- [Baseten 如何用智能体集群 Cartographer 挖掘代码漏洞](<https://www.baseten.co/blog/how-we-use-agent-swarms-to-find-vulnerabilities>)  
  Baseten 介绍其内部红队工具 Cartographer：它把漏洞发现建模为 MulVAL 式攻击图，由智能体集群 24/7 在沙箱中扫描代码库，并按攻击路径确定性计算严重度。在容器逃逸、GPU 驱动和内核测试中，多数已确认漏洞仅由 Cartographer 发现。配合 DeepSeek V4.1 Flash 后，每个已验证漏洞的成本较前沿模型降低约 100 倍。  
  Baseten 工程博客（网页） · 2026-12-19 05:06

- [Anthropic wants to pace AI development. Wall Street is betting on acceleration.](<https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/>)  
  Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers p  
  TechCrunch · 2026-12-19 04:48

- [Claude Code v2.1.353 发布：MCP 服务器 Skills 正式可用](<https://github.com/anthropics/claude-code/releases/tag/v2.1.353>)  
  Claude Code v2.1.353 发布，来自 MCP 服务器的 Skills 正式可用，claude -p --output-format json 新增 earlier\_results 字段以返回此前轮次的回答。全屏转录新增图片缩略图与链接悬停提示，但第三方提供商除外；同时为 Claude Opus 4.1 添加退役警告，并修复大量沙箱、MCP 与插件相关问题。  
  Claude Code：GitHub Releases（RSS） · 2026-12-19 04:34

- [Ed Zitron 的 Supermicro 批判指南：AI 服务器巨头的会计丑闻与 GPU 走私疑云](<https://www.wheresyoured.at/premium-the-haters-guide-to-supermicro/>)  
  Ed Zitron 撰文剖析 AI 服务器制造商 Supermicro：其联合创始人 Wally Liaw 因涉嫌将约 25 亿美元受出口管制的 NVIDIA GPU 服务器走私至中国而被起诉，公司近年多次出现会计丑闻与 SEC 申报逾期。文章还指出，Supermicro 约 9.5% 的 NVIDIA 收入占比、单一客户贡献 44% 净销售额，以及不断攀升的债务，使其与 AI 泡沫深度绑定。  
  Ed Zitron 长文 / Where’s Your Ed At（RSS） · 2026-12-19 04:11

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Google 发布 Gemini Helium，主打日常工作和 AI 智能体的快速模型](<https://the-decoder.com/google-launches-gemini-helium-a-fast-new-ai-model-for-everyday-work-and-ai-agents/>)  
  Google 发布 Gemini Helium，定位日常任务、编码和并行 AI 智能体，比 Gemini 4 Hydrogen 更快，价格同为每百万输入 token $1.50、输出 $7.50，上下文窗口 100 万 token。  
  The Decoder：AI News（RSS） · 2026-12-19 02:34

- [Amazon 提出 CommunityKV：用 token 图社区加速长上下文 LLM 推理](<https://www.amazon.science/blog/finding-communities-in-a-token-graph-speeds-up-long-context-llm-inference>)  
  Amazon 在 NeurIPS 论文中提出免训练的稀疏注意力方法 CommunityKV，将相互关注的 token 聚成社区，生成时只读取最相关社区。在 LongBench v2 上，Qwen3-8B 以 4,096 token 预算取得 31.1%，接近全注意力的 31.4%；131,072 token 上下文下生成速度达全注意力的 1.55 至 1.71 倍。  
  Amazon Science（RSS） · 2026-12-19 02:31

- [Thinking Machines Lab 发布 TinkerBench：衡量 Agent 在微调任务上的表现](<https://thinkingmachines.ai/news/tinkerbench/>)  
  Thinking Machines Lab 发布 TinkerBench 基准，用 20 个任务衡量 Agent 在 Tinker 上端到端微调模型的能力，与 Proximal 合作开发。  
  Thinking Machines Lab：News（网页） · 2026-12-18 15:00

- [Meta 发布 30B 开源多模态模型 Muse Glimmer 1.5，单张消费级 GPU 可本地运行](<https://research.meta.ai/blog/muse-glimmer-1-5>)  
  Meta 发布 30B 参数稠密多模态模型 Muse Glimmer 1.5，以 Apache 2.0 开源权重，在单张消费级 GPU 上实现同类最佳 Agentic 和编码性能，官方称达到此前需要数千亿参数模型才有的水平。  
  Meta AI：Research Blog（网页） · 2026-12-18 15:00

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [vLLM 与 NVIDIA 探索跨代 GPU 混合集群的零偏差 RL](<https://vllm.ai/blog/2026-12-18-toward-zero-mismatch-rl-any-mix-nvidia-gpus>)  
  vLLM 官方博客介绍如何让 Blackwell 与 Hopper 等不同代 NVIDIA GPU 混合承担 RL 训练与 rollout，并实现前向 0 bit 差异对齐。在 552B DeepSeek-V4.1-Flash 上，8×H200 与 8×GB200 达到 0/240 位置差异，但跨架构 TPOT 仍增加 50.7%–147.9%，尚未达到 ≤20% 的目标。  
  vLLM 官方博客（RSS） · 2026-12-18 08:00

- [vLLM 博客：如何让混合 NVIDIA GPU 集群实现零差异 RL](<https://vllm.ai/blog/2026-12-18-zero-mismatch-gb200-h200-deepseek-v41>)  
  vLLM 官方博客介绍在 GB200 与 H200 混合集群上实现前向 0 bit diff 对齐的方法，并在完整 552B DeepSeek-V4.1-Flash 上验证：8×H200 与 8×GB200 之间 0/240 位置差异、0/480 全词表张量差异。当前跨架构 TPOT 增加 50.7% 至 147.9%，尚未达到 ≤20% 的目标。  
  vLLM 官方博客（RSS） · 2026-12-18 08:00

- [Google 用 Gemini 驱动的 Cogentic 系统在数论、博弈论等领域取得多项数学证明突破](<https://research.google/blog/mathematical-proof-discovery-with-gemini/>)  
  Google Research 发布博客，介绍基于 Gemini 4 Argon、Gemini 4 Carbon、Gemini 4 Neon 的多智能体系统 Cogentic 在数学与理论计算机科学多项开放问题上取得进展。  
  Google Research：Blog（网页） · 2026-12-18 08:00

- [Anthropic 宣布扩大 Claude 在 AI 研究上的防护限制](<https://www.anthropic.com/news/expanding-safeguards-ai-research>)  
  Anthropic 宣布扩大对 Claude 用于 AI 研究的安全防护：从下一个 Opus 模型开始，屏蔽所有规模下涉及预训练数据、tokenizer、模型架构、优化器和 scaling 的研究工作，并对已发布模型的训练方式做了调整，以减缓各新模型在 LLM 研发能力上的提升。被屏蔽的工作将自动回退到较早的 Claude 模型，API 开发者可选择启用；内部研究模型不受此限制。  
  Anthropic：Newsroom（网页） · 2026-12-18 00:00

- [Thinking Machines 发布 TinkerBench：评测 AI 智能体微调现成模型的能力](<https://artificialanalysis.ai/articles/tinkerbench-aa>)  
  Thinking Machines 发布 TinkerBench 基准，考察 AI 智能体用 Tinker 挑选小型现成模型并针对真实任务微调的能力，共含 20 项任务，其中 10 项公开、10 项私有。  
  Artificial Analysis 完整文章（网页） · 2026-12-18 00:00

- [Muse Glimmer 1.5 在 40B 以下开源权重模型中得分最高](<https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5>)  
  Artificial Analysis 公布 Meta 的 Muse Glimmer 1.5 在 Intelligence Index v5.1 上得分 31，为 40B 以下开源权重模型最高，领先第二名 Qwen4 35B A3B 7 分。  
  Artificial Analysis 完整文章（网页） · 2026-12-18 00:00

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
