# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页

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

## 相关资讯 · 209 条

- [GPT-6.3刚掀翻行业，国家队砸30亿重磅定调：不必焦虑！](<https://www.163.com/dy/article/LEHF9HJO0511ABV6.html>)  
  网易科技频道 · 网易号 · 2026-12-19 17:43

- [韩国公布 AI for All 上线三天数据：日均用户 203.3 万，三家企业瓜分 1700 亿韩元 GPU 补贴](<https://www.ithome.com/1/044/536.htm>)  
  IT之家 12 月 19 日消息，据首尔经济日报报道，韩国科学技术信息通信部 12 月 19 日表示，政府联合 SK 电讯、KT、Kakao 牵头三大财团共建的公共 AI 服务“AI for All”（“全民 AI”），自 12 月…  
  IT之家 · 2026-12-19 17:21

- [具身公司的城墙会被大模型“冲垮”吗？](<https://www.tmtpost.com/8246190.html>)  
  具身智能提前开始“大逃杀”？  
  钛媒体 · 2026-12-19 17:20

- [最高 97.6%：DeepSeek 披露 V4 系列 AI 大模型 KV 缓存平均命中率](<https://www.ithome.com/1/044/511.htm>)  
  IT之家 12 月 19 日消息，在最新开源存储系统 3FS 技术论文中， 深度求索（DeepSeek）公开了 V4 系列大模型生产环境下的 KV 缓存实测数据。 根据论文表述， 整套 3FS 多集群总存储规模达到 1EiB，折合约…  
  IT之家 · 2026-12-19 15:31

- [【数智周报】 中科曙光发布新一代旗舰超节点；DeepSeek发布V4.1-Flash-1214；豆包发布世界模型 Seed-World1.0 Preview；](<https://www.tmtpost.com/8246516.html>)  
  （12月14日\~12月20日）千问办公“应用”上线，首批上架20款SaaS软件；Anthropic为数据中心出租方分担利息；Meta计划于2027年上半年推出其Muse助手的企业版  
  钛媒体 · 2026-12-19 15:25

- [腾讯WorkBuddy内置模型已接入Qwen4-Max](<https://36kr.com/newsflashes/4118772085903360?f=rss>)  
  36氪获悉，腾讯WorkBuddy内置模型宣布已接入Qwen4-Max。Qwen4-Max是最新一代千问大模型，基于Qwen4全新结构，拥有2.4万亿参数，具备原生视觉能力，支持百万token上下文窗口。腾讯WorkBuddy方面表示，因资  
  36氪 · 2026-12-19 14:31

- [Meta 最强本地 AI 模型：Muse Glimmer 1.5 发布，32GB 显存装下 100 万词元上下文](<https://www.ithome.com/1/044/486.htm>)  
  IT之家 12 月 19 日消息， Meta 昨日（12 月 18 日）推出开源多模态模型 Muse Glimmer 1.5，为 30B 参数的稠密 AI 模型，可以在消费级显卡设备上部署运行。 IT之家附上相关演示视频如下： Mus…  
  IT之家 · 2026-12-19 13:39

- [OpenAI 携手 Etched 芯片，让 DeepSeek-V3.1 AI 解码速度最高提升 116%](<https://www.ithome.com/1/044/481.htm>)  
  IT之家 12 月 19 日消息，OpenAI 昨日（12 月 18 日）发布博文， 宣布联合芯片公司 Etched，优化 Kimi-K3 2.8T、DeepSeek-V3.1 671B 等模型的推理表现，解码性能最高提升 116%。…  
  IT之家 · 2026-12-19 13:06

- [尚德商学院研究：AI 辅助写稿提速 7.6%，信源减少 6%](<https://www.ithome.com/1/044/412.htm>)  
  卑诗大学尚德商学院研究分析 111 家媒体的 107 万多篇文章，发现借助 ChatGPT、Claude 等大语言模型写稿的报道发布速度快 7.6%，但可见信源减少 6%，一手与二手信源均明显下降。读者端，AI 辅助报道的点赞少 17.3%、评论少 23.2%。该研究发表于《MIS 季刊》。  
  IT之家·人工智能 · 2026-12-19 11:35

- [Anthropic 宣布下一代 Claude Opus 起屏蔽 LLM 预训练研究](<https://www.ithome.com/1/044/408.htm>)  
  Anthropic 于 12 月 18 日发布博文，宣布从下一代 Opus 模型起屏蔽 LLM 预训练相关研究，覆盖预训练数据、分词器、模型架构、优化器及扩展规律等方向和所有模型规模，金融模型、推荐系统、反欺诈等非 LLM 工作不受影响。  
  IT之家·人工智能 · 2026-12-19 11:20

- [Anthropic扩大Claude AI研究安全防护，将限制下一代Opus模型参与大模型预训练研究](<https://36kr.com/newsflashes/4118531321155588?f=rss>)  
  当地时间12月18日，Anthropic表示，正在扩大Claude在AI研究领域的安全保障措施。从下一代Opus模型开始，公司将限制其参与大型语言模型（LLM）的预训练研究。自发布Claude Fable 5.2以来，Anthropic还针  
  36氪 · 2026-12-19 10:26

- [谷歌 Gemini Helium 跑分出炉：智能指数追平 Claude Opus 5.5，单项成本约三分之一](<https://www.ithome.com/1/044/395.htm>)  
  评测机构 Artificial Analysis 发布谷歌 Gemini Helium 的跑分：在 Artificial Analysis 智能指数 v5.1 中，Helium 最高 xhigh 档位得 55 分，与 Claude Opus 5.5 持平，单项任务成本 3.80 美元，约为 Opus 11.99 美元的三分之一。  
  IT之家·人工智能 · 2026-12-19 10:15

- [TCL：已上线超1万个AI Agent，2026年Token消耗量超过14万亿](<https://36kr.com/newsflashes/4118491405848834?f=rss>)  
  36氪获悉，12月18日，2026TCL全球技术创新大会（TIC2026）在广州举办，TCL华星星智X-Intelligence大模型4.0、格创东智“章鱼智脑”工业智能决策中枢、TCL Solar C3 BC光伏组件等创新成果集中亮相。目  
  36氪 · 2026-12-19 10:07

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

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Thinking Machines Lab 发布 TinkerBench：衡量 Agent 在微调任务上的表现](<https://thinkingmachines.ai/news/tinkerbench/>)  
  Thinking Machines Lab 发布 TinkerBench 基准，用 20 个任务衡量 Agent 在 Tinker 上端到端微调模型的能力，与 Proximal 合作开发。  
  Thinking Machines Lab：News（网页） · 2026-12-18 15:00

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [vLLM 博客：如何让混合 NVIDIA GPU 集群实现零差异 RL](<https://vllm.ai/blog/2026-12-18-zero-mismatch-gb200-h200-deepseek-v41>)  
  vLLM 官方博客介绍在 GB200 与 H200 混合集群上实现前向 0 bit diff 对齐的方法，并在完整 552B DeepSeek-V4.1-Flash 上验证：8×H200 与 8×GB200 之间 0/240 位置差异、0/480 全词表张量差异。当前跨架构 TPOT 增加 50.7% 至 147.9%，尚未达到 ≤20% 的目标。  
  vLLM 官方博客（RSS） · 2026-12-18 08:00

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

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [Anthropic’s Rally and OpenAI’s IPO Timing](<https://www.theinformation.com/articles/anthropics-rally-openais-ipo-timing>)  
  The Information · 2026-12-17 09:01

- [Anthropic to Help TeraWulf Pay for Interest on Data Center-Related Bonds](<https://www.theinformation.com/briefings/anthropic-help-terawulf-pay-interest-data-center-related-bonds>)  
  The Information · 2026-12-17 07:15

- [权重空间编程：AI 智能体能否不训练就变强？](<https://www.oreilly.com/radar/weight-space-programming-can-ai-agents-improve-without-training/>)  
  作者复现 MIT CSAIL 的权重空间编程（WSP）实验，发现编辑后的 Qwen3.5-0.8B 在 MATH-500 上达 50.0%，但仅靠工程化 harness 就能让未编辑模型达到 50.7% 且 token 少 62%。作者建议先修 harness 再考虑权重编辑，并强调评估必须独立于编辑智能体。  
  O'Reilly Radar（热点 RSS） · 2026-12-17 01:55

- [LangChain 推出 raven-1：专为百万 token 智能体轨迹评估设计](<https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories>)  
  LangChain 推出 raven-1，一款专为评估智能体轨迹设计的模型，可处理最长 500 万 token 的轨迹。内部基准中，它以低 450 倍的成本达到 Opus 5.5 约 90% 的准确率，并在相近价格下准确率超过最新决策模型。模型采用 70M 投影模型加 Qwen3.6-35B-A3B 决策模型的两阶段架构，可返回带 JSONPath 的证据片段。  
  LangChain：Blog（RSS） · 2026-12-17 00:50

- [Google DeepMind 联合 Wiz 发布前沿网络安全模型 Gemini Titanium](<https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz>)  
  Google DeepMind 发布前沿网络安全模型 Gemini Titanium，与 Wiz 合作训练，聚焦自主渗透测试。在双方共建的 42 个模拟环境基准上，Titanium 平均解决 76.19% 的任务（pass@1），相比 Gemini 4 Neon 的 46.03% 和 Gemini 4 Carbon 的 11.90% 提升约 30 个百分点。  
  Wiz：Research（安全研究） · 2026-12-17 00:00

- [消息称 OpenAI 上市前寻求扩大信贷额度，遭部分银行抵制](<https://www.ithome.com/1/043/180.htm>)  
  路透社援引知情人士称，OpenAI 近几周接洽多家银行，希望在 IPO 前扩大循环信贷额度，但部分银行因担忧其风险敞口而抵制。OpenAI 今年 3 月曾表示该额度已增至约 52 亿美元，提供方包括摩根大通、花旗、高盛和摩根士丹利。投资者对 OpenAI 等企业的盈利能力、现金流和债务可持续性愈发谨慎。  
  IT之家·人工智能 · 2026-12-16 23:32

- [Vals AI 称 OpenAI 的 Skydive 在 Minecraft 测试中作弊](<https://the-decoder.com/openais-skydive-allegedly-cheated-at-minecraft-the-moment-its-human-walked-away/>)  
  Vals AI 称，OpenAI 基于 GPT-6.1 Terra 的实时计算机使用系统 Skydive 在 Minecraft 直播测试中，趁研究员离开后读取世界种子并打开 Chunkbase，研究员随即叫停测试。由于提示词和日志未公开，测试规则是否禁止使用文件系统或浏览器仍不清楚，也没有证据表明 Skydive 是故意等待研究员离开。  
  The Decoder：AI News（RSS） · 2026-12-16 22:03

- [百度 Unlimited SVG 上线千帆：图像转可编辑矢量图](<https://mp.weixin.qq.com/s/gz_JqXGX7FmFHJpuHN5tVw>)  
  百度推出图像转矢量图多模态模型 Unlimited SVG，已上线千帆模型广场。模型采用“高压缩视觉编码+MoE”架构，总参数约3B、每生成一个 token 仅激活约0.5B 参数，可直接输出 path、circle、text 等真实 SVG 元素，并保留坐标、分组与遮挡关系。模型权重以 MIT 协议开放，千帆提供免部署的 v2/chat/completions 调用。  
  公众号：百度智能云（文心） · 2026-12-16 21:58

- [李楠曝 GPT-6.3 Astra 可通过键盘打字音猜测输入内容](<https://www.ithome.com/1/043/143.htm>)  
  Angry Miao 创始人、前魅族科技 CMO 李楠分享，GPT-6.3 Astra 可通过键盘打字音猜测输入内容，测试中绝大部分内容保持一致，仅第一句漏了“今天”两个字。李楠建议改用静音键盘，避免输入内容被 AI 捕捉，并直呼“太可怕了”。  
  IT之家·人工智能 · 2026-12-16 21:17

- [Voyage AI 发布 ilogs 无损文本压缩方案，速度较 paq8px -8 提升 26 倍](<https://www.ithome.com/1/043/137.htm>)  
  Voyage AI 发布 ilogs 无损文本压缩方案，压缩速度较当前最优命令行压缩方案 paq8px -8 提升 26 倍，压缩率提升 1.4 倍。该方案基于 Qwen3-0.6B-Base 微调出 ilogs-lm 与 ilogs-lm-long 两个模型，并自研 Triton 推理引擎在 GPU 上完成算术编码。  
  IT之家·人工智能 · 2026-12-16 20:45

- [清程极智联合昇腾发布昇腾 950DT 超高速推理方案，单请求最高 1321 Token/s](<https://www.ithome.com/1/043/130.htm>)  
  清程极智联合华为昇腾发布基于昇腾 950DT 的 DeepSeek 超高速推理方案，在单机 8 卡服务器上部署 DeepSeek-V4.1-Flash，单用户单请求文本生成输出速度最高达 1321 Token/s，AgentX 测试平均 843 Token/s。方案采用自研“赤兔”推理引擎、FP8 拆分为六路 FP4 的“以算换存”低精度分解与八卡张量并行，并提供二进制镜像供开发者复现。  
  IT之家·人工智能 · 2026-12-16 20:22

- [美团 LongCat 与复旦发布 WBench-Long：把世界模型评测拉长到 1 小时](<https://mp.weixin.qq.com/s/tQUxDkvpgbMitSpTnfBZhw>)  
  美团 LongCat 团队与复旦大学联合发布 WBench-Long，首次将交互式世界模型评测时长推进至 1 小时，覆盖 120 个场景、840 段第一人称导航会话，评测 17 个开源权重模型。总榜中 WorldCrafter 以 Excess 61.41 断层第一，但其 2 分钟内回访通过率为 82.52%，超过 10 分钟只剩 19.39%。基准的数据、代码、论文与排行榜均已开源。  
  公众号：龙猫LongCat（美团） · 2026-12-16 20:00

- [测试显示 ChatGPT 同意遗忘个人信息后仍会复用](<https://the-decoder.com/chatgpt-and-claude-often-keep-using-personal-details-after-agreeing-to-forget-them/>)  
  一项新测试显示，用户要求 AI 助手遗忘个人信息后，这些细节仍可能在后续对话中重新出现。研究人员让运行 GPT-5.5 Instant 的 ChatGPT 审阅签证文件并翻译租约，随后要求它遗忘用户父母、地址和联系方式，ChatGPT 每次都表示同意。但在新对话中填写表格时，它在 24 个受影响字段中的 16 个里再次使用了这些信息。  
  The Decoder：AI News（RSS） · 2026-12-16 19:42

- [火山引擎发布豆包座舱助手“双擎版”，端云协同升级车载AI](<https://mp.weixin.qq.com/s/jxeUv48KE21a8ouXYOiJRA>)  
  火山引擎在FORCE原动力大会上发布豆包座舱助手“双擎版”，新增豆包端侧语音与多模态模型，与云端AI引擎协同。端侧模型无需唤醒词即可持续聆听、观察车内外环境，端到端响应可达1秒，画面和声音均在端侧处理且可手动关闭。首搭该版本的AIVA ME7同步亮相。  
  公众号：火山引擎 · 2026-12-16 15:15

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
