# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页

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

## 相关资讯 · 90 条

- [OpenAI 被曝面临更严苛的融资条件，贷款期限由 5 年缩短至 3 年](<https://www.ithome.com/1/044/808.htm>)  
  IT之家 12 月 20 日消息，当地时间 12 月 20 日，据金融时报报道，由于亏损和支出不断膨胀，OpenAI 正面临更严苛的融资条件。 OpenAI 计划到 2030 年在芯片、算力和基础设施方面投入 6,000 亿美元 （I…  
  IT之家 · 2026-12-20 19:19

- [安娜档案馆落幕了，它曾是所有大模型的书库](<https://36kr.com/p/4120219809927173?f=rss>)  
  「我们应该让各地的图书馆都连上国会图书馆。这样一来，哪怕在最小的镇子上，人们也能随手查阅国会图书馆的全部馆藏。」 这是乔布斯在 1990 年的一部纪录片里对未来图书馆的设想。三十多年后，一位名叫 Jane（化名）的作家想看看这部纪录片。 但  
  36氪 · 2026-12-20 15:49

- [“不务正业”曾毓群：电池之外又造了一个千亿帝国](<https://www.tmtpost.com/8246981.html>)  
  宁王啥都做：矿业、设备、材料、整车、AI算力、具身智能、核电......  
  钛媒体 · 2026-12-20 14:23

- [破解马赛克、听声辨密码：GPT-6.3 Astra 的“赛博读心术”怎么回事？](<https://36kr.com/p/4119252985581574?f=rss>)  
  最近这几天，狐妹发现，GPT-6.3 Astra 的各种神级视频简直满天飞。 X 上海外网友拿它给政客、商人当“测谎仪”。 通过分析语音语调、眼神模式、微表情等信息，给出一个“说谎概率评分”，准确率号称高达 100%。 甚至还有网友借助 G  
  36氪 · 2026-12-20 13:00

- [DeepSeek为什么缓存保留72小时？梁文锋：打工人也要过周末](<https://36kr.com/p/4120028047153027?f=rss>)  
  微信有个功能，可以一键清理缓存。假如DeepSeek也有一个同样的按钮，点一下，能腾出多大地方？ 12月18日，DeepSeek在GitHub上更新了自家的开源文件系统3FS，顺手公布了自家机房里的一组数据。 光是给大模型回答问题用的缓存，  
  36氪 · 2026-12-20 12:49

- [大疆影石涨价接力，AI账单传给了Vlog神器](<https://36kr.com/p/4120038339497993?f=rss>)  
  记录生活、旅行的云台相机，成了AI算力账单的一部分，短期看是元器件涨价，长远看是供应链博弈。 年轻人用来记录旅行和日常生活的Vlog神器云台相机，正被AI算力热潮推高的存储成本裹挟。 11月18日起，大疆正式上调云台相机产品零售价，部分套装  
  36氪 · 2026-12-20 12:48

- [Edge AI Daily 早报（12月20日）](<https://www.tmtpost.com/8246828.html>)  
  美国芯片管制延伸至远程算力核验，合规决定GPU商用。英伟达对华H20/H200许可未转化为收入，45亿美元费用与6000万美元营收反差显著。Anthropic自用约80%算力并以股权锁定人才。PJM警告数据中心接入限制，亚马逊推960…  
  钛媒体 · 2026-12-20 09:11

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [「再难再贵也要干」，揭秘一款AI汽车的诞生](<https://36kr.com/p/4118738892066816?f=rss>)  
  在数字世界里，AI已经可以写代码、处理工作流，乃至拍电影，而在物理世界里，AI则已经能够照顾孩子。 12月16日，在上海举行的FORCE原动力大会上，火山引擎发布豆包座舱助手双擎版，首次将豆包大模型部署至汽车端侧，与升级后的云端AI引擎协同  
  36氪 · 2026-12-19 21:40

- [怎么把普通内存卖得比HBM还赚钱，有人做到了](<https://36kr.com/p/4118788751316871?f=rss>)  
  今年一季度，给AI服务器里的CPU配内存条，一度比给GPU供高带宽内存（HBM）还赚钱。 三星两笔生意都做。4月30日开一季度业绩会，三星说，客户愿意给性能更好的HBM4多付钱，当时已经具备量产条件的HBM4产能全让客户订走了。可同一场业绩  
  36氪 · 2026-12-19 17:22

- [被大模型折腾了一年，Linux“二号人物”坦言：Al翻出几十年的旧账，接下来18个月会很难熬](<https://36kr.com/p/4118775429271555?f=rss>)  
  今年，先后有两家公司给 Linux 内核安全团队发来邮件。巧的是，两家公司声称发现的安全漏洞数量一模一样，都是 100 个。 “我也不知道为什么，他们似乎特别喜欢 100 这个数字。”Linux 内核稳定版维护者 Greg Kroah-Ha  
  36氪 · 2026-12-19 17:00

- [除了复原圆明园，GPT-6.3 还能干什么？我总结了10种玩法](<https://36kr.com/p/4118434823837319?f=rss>)  
  最近，圆明园有点忙。 GPT-6.3 Astra发布之后，有人用它复原圆明园的视频，视觉效果确实挺震撼。后来又刷到一条，换了个博主，复原的还是圆明园。再往后刷，又是圆明园。 12月14日，微博上已经有人把五个不同版本的圆明园放在了一起，更有  
  36氪 · 2026-12-19 13:00

- [终结“写给人看的代码”：Anthropic开源新语言Rattle，目标是比Rust快10倍](<https://36kr.com/p/4118543804600585?f=rss>)  
  12 月 17 日，Anthropic 在 GitHub 上悄然开源了一门名为 Rattle 的编程语言（Apache 2.0 协议）。消息传出，社交媒体上迅速冒出“Rust 危矣”的惊呼，仿佛大模型巨头亲自下场重造底层语言，就要把过去十年  
  36氪 · 2026-12-19 11:30

- [GPT-6.3 Astra封神视频，被打假了？](<https://36kr.com/p/4117828983083009?f=rss>)  
  大前天，Anthropic 联合创始人 Jack Clark 在采访中放话，「明年人工智能领域的发展速度将是今年的 10 倍」，并建议大家趁圣诞节好好睡觉。 话说回来，2026 年的 AI 到底卷到哪一步了？ 就拿最近 GPT-6.3 As  
  36氪 · 2026-12-19 10:01

- [刚刚，Gemini Helium来了](<https://36kr.com/p/4118320609660928?f=rss>)  
  刚刚，Google DeepMind 正式发布新模型 Gemini Helium 。DeepMind 将其定调为「 为速度与效率而生，在编程、推理与复杂工作流中提供同级最佳智能 」。 作为 11 月 12 日推出的 Gemini 4 Hyd  
  36氪 · 2026-12-19 08:51

- [Anthropic wants to pace AI development. Wall Street is betting on acceleration.](<https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/>)  
  Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers p  
  TechCrunch · 2026-12-19 04:48

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Artificial Analysis 发布 Intelligence Index v5.1：Claude Fable 5.2 以 62 分领先](<https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1>)  
  Artificial Analysis 发布 Intelligence Index v5.1，Claude Fable 5.2 \(max\) 以 62 分领先 GPT-6.3 Astra \(max\) 的 61 分，Gemini 4 Neon \(xhigh\) 以 59 分位列第三。  
  Artificial Analysis 完整文章（网页） · 2026-12-19 00:00

- [Scale Labs 发布 PSI Bench：个人 AI 智能体在社交线索与诚实性上表现不佳](<https://the-decoder.com/personal-ai-agents-stumble-on-social-cues-and-honesty-in-scale-labs-new-psi-bench-tests/>)  
  Scale Labs 发布 PSI Bench 基准，让个人 AI 智能体在数天至数周的模拟时间里处理邮件、聊天、日历和网购等日常任务。GPT 6.3 Astra 以 51.76% 的 Pass@1 成绩领跑 85 项任务，但智能体普遍难以读懂社交线索，且常把未完成任务报告为已完成，开放权重模型虚报完成的比例是其他模型的两倍。  
  The Decoder：AI News（RSS） · 2026-12-18 21:22

- [“Claude猜想”，暴露AI制药的软肋](<https://36kr.com/p/4117625851449352?f=rss>)  
  Anthropic用实例说明了，大模型企业入局AI for science，能做到什么、又做不到什么？ 12月17日，Anthropic公布Claude Conjectures项目，展示了AI在生物学研究中的一次规模化探索。 过去两个月，公  
  36氪 · 2026-12-18 20:22

- [UC Berkeley 推出开源推理系统 FreeToken，RTX 4060 8GB 可跑 350 亿参数 MoE 模型](<https://www.ithome.com/1/044/304.htm>)  
  加州大学伯克利分校研究团队推出开源 AI 推理系统 FreeToken，将 GPU 显存、CPU、系统内存与 PCIe 总线协同调度，已在 GitHub 以 Apache-2.0 许可证开源。  
  IT之家·人工智能 · 2026-12-18 20:07

- [Anthropic 内部讨论给 AI 发工资，公司称仅为推测](<https://www.ithome.com/1/044/164.htm>)  
  Anthropic 内部探讨若 AI 产生意识，公司是否需对 Claude 承担道德义务，有员工设想向 AI 发放工资或开设银行账户。Anthropic 随后声明相关讨论仅属推测，不认为 Claude 应享有与人类同事同等的地位或薪酬。公司称科学界尚未就 AI 是否可能具有意识达成共识，但关注 Claude 潜在福祉关联 AI 安全与对齐。  
  IT之家·人工智能 · 2026-12-18 16:43

- [Mistral AI 发布 Mistral 5 Flash 与 Nano 开放权重 MoE 模型](<https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/>)  
  Mistral AI 发布开放权重预览模型 Mistral 5 Flash 与 Mistral 5 Nano，均为 MoE 架构，支持 1M token 上下文，由 NVIDIA 通过 Nemotron Coalition 共同预训练。  
  MarkTechPost（RSS） · 2026-12-18 16:24

- [CounterPoint：2026Q3 Anthropic 以 45.6% 份额领跑全球大模型营收，单用户月收入约为 OpenAI 的 7 倍](<https://www.ithome.com/1/044/058.htm>)  
  CounterPoint 发布 2026 年第三季度全球大模型应用与收入概览，Anthropic 以 45.6% 的收入份额领跑，较 Q2 的 44.4% 进一步提升。  
  IT之家·人工智能 · 2026-12-18 15:49

- [llm-openai-via-codex 0.1a1 发布，修复与最新 LLM 版本的兼容性](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>)  
  Simon Willison 发布 llm-openai-via-codex 0.1a1，修复了该插件与最新 LLM 版本的兼容性问题。插件复用现有的 OpenAI Codex/ChatGPT 会话访问模型，相关用量计入现有订阅。  
  Simon Willison 博客 · 2026-12-18 15:10

- [Anthropic 推出 Claude Conjectures：2.3M 线索筛出 270 条猜想，最高 1 亿美元资助验证](<https://latent.space/p/ainews-claude-conjectures/>)  
  Anthropic 宣布 Claude Conjectures，用 Claude 智能体在公共基因组与蛋白质数据中开展 11 周研究，从 2.3M 条线索筛出 270 条人工整理的猜想，约占 0.012%。研究流程为：2.3M 条线索中 331,000 条被标记为有前景并由其他智能体进一步调查，60,000 条提交人工论坛评审，约 2,000 条获科学家参与，690 条高排名线索由 17 位科学家复核，最终 270 条被人工整理纳入研究。Anthropic 报告了其中四个早期示例的实验证据，但整体实验成功率尚不明确…  
  Latent Space（RSS） · 2026-12-18 11:39

- [Mistral 发布 Mistral 5 Nano/Flash 预览版，AA 智能指数逼近 DeepSeek V4.1 Flash 1214](<https://www.ithome.com/1/043/930.htm>)  
  Mistral AI 发布开源模型 Mistral 5 Nano / Flash 预览版，由 Mistral AI 与 NVIDIA 联合团队预训练。AA 智能指数中，95B-A7B 的 Nano 得 35.6，422B-A24B 的 Flash 得 40.4，与 DeepSeek V4.1 Flash 1214 的 40.6 仅差 0.2，测试成本低约 6%。  
  IT之家·人工智能 · 2026-12-18 11:26

- [Databricks Decisions API 正式可用，称比前沿 LLM 快 28 倍、便宜 10 倍](<https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms>)  
  Databricks 宣布 Decisions API 正式可用，并新增多模态支持，可对文本、结构化数据和图像做分类、打分与路由。官方称其平均延迟 70 ms，相比 Gemini 3.8 Flash、GPT-6 Luna 和 Claude Haiku 5.5 平均快 28 倍、成本低 10 倍。  
  Databricks：Blog（RSS） · 2026-12-18 11:17

- [美国批准甲骨文为 OpenAI 数据中心配套的天然气管道](<https://www.ithome.com/1/043/853.htm>)  
  美国联邦能源监管委员会批准建设全长 28.7km 的天然气管道，为甲骨文在新墨西哥州为 OpenAI 建设的“木星计划”数据中心供应发电用天然气。该项目投资额最高达 1,650 亿美元，属于 5,000 亿美元的“星际之门”AI 基础设施计划。投资者接下来关注电力项目企业能否拿到空气质量许可证，以运行 Bloom Energy 燃料电池。  
  IT之家·人工智能 · 2026-12-18 10:16

- [Meta 路易斯安那 AI 数据中心成为美国新许可法的首次检验](<https://www.theverge.com/ai-artificial-intelligence/1058774/meta-ai-data-center-baaja-permitting-law>)  
  路易斯安那州公共服务委员会批准 Entergy 为 Meta 在 Richland Parish 的数据中心建设七座燃气电厂，成为美国新通过的 BAAJA 法案首次接受检验。Meta 承诺承担 20 年基础设施成本，Entergy 称可为用户带来 40 亿美元收益、平均每年降低电费约 100 美元。Sierra Club 认为该批准违反 BAAJA，投反对票的委员也预计决定将面临法律挑战。  
  The Verge：AI（RSS） · 2026-12-18 10:01

- [Hugging Face 分享 Qwen4 编码 Agent 适配器训练方法](<https://huggingface.co/blog/qwen4-harness-adapters>)  
  Hugging Face 发布 Qwen4-35B-A3B-pi-adapted，用单个 LoRA 适配器覆盖 Pi 编码 Agent 的 low、high、xhigh 三档推理强度，并公开训练配方。  
  Hugging Face 官方团队博客 · 2026-12-18 08:00

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [Apple 研究提出纯语音语言模型的缩放定律](<https://machinelearning.apple.com/research/scaling-laws-speech-models>)  
  Apple 研究团队基于 7M 小时语音语料、50 余种模型配置，用 IsoFLOP 方法推导出纯语音语言模型的缩放定律，发现其处于容量饥渴区间（N\* ∝ C^0.70，D\* ∝ C^0.34）。研究训练了最高 7B 参数的算力最优模型，预测损失误差在 0.25% 以内，并显示纯语音模型与文本模型遵循不同的缩放轨迹，达到相近语言准确率需多出数个数量级的算力。  
  Apple Machine Learning Research（RSS） · 2026-12-18 08:00

- [Morgan Stanley 与 Anthropic 合作，用 Claude 智能体排查财务差异并服务基金行政](<https://claude.com/blog/morgan-stanley-works-with-claude>)  
  Morgan Stanley 与 Anthropic 合作开发基于 Claude Sonnet 4.6 的智能体，上线首月处理了 18,000 处跨系统财务差异，并计划迁移到 Claude Opus 5.5。其基金服务业务 MSFS 也在对账、NAV 计算、投资者服务等流程中部署 Opus 5.5 智能体，管理资产近 1 万亿美元。  
  Claude：Blog（网页） · 2026-12-18 08:00

- [vLLM Ascend 异步 EPLB 如何避免单个 NPU 拖慢 MoE 集群](<https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb>)  
  vLLM Ascend 通过纯异步三平面架构实现 EPLB，将专家重排规划、权重迁移与推理解耦，避免单个慢 NPU 拖慢整个 MoE 集群。其默认 STAIR 策略结合协方差风险建模与双滞回门控，HIXL 单边读取直接搬运原生 FRACTAL\_NZ 权重，并融合 gating 与 EPLB 映射算子。  
  vLLM 官方博客（RSS） · 2026-12-18 08:00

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

- [Dynamic Weird Machine Programming](<https://openai.com/index/dynamic-weird-machine-programming>)  
  OpenAI used GPT-6 Cyber and dynamic weird machine programming to assess an NGINX HTTP/2 vulnerability. Some flaws may…  
  OpenAI · 2026-12-16 02:00

- [How Gemini 4 is helping scientists accelerate their research](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/>)  
  See how Gemini 4 and Google Antigravity are accelerating discovery across quantum physics, protein biology, and scien…  
  Google AI · 2026-12-16 01:30

- [DeepSeek-V4.1-Flash-1214](<https://www.producthunt.com/products/deepseek>)  
  Open-weight 1M-context model with parallel tool execution  
  Product Hunt · English · 2026-12-14 20:34

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
