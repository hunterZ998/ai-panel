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

## 相关资讯 · 195 条

- [160 块 SSD 塞进 4U 机箱：超微电脑推出 Petascale 全闪服务器，最高支持 20PB 原始容量](<https://www.ithome.com/1/044/333.htm>)  
  IT之家 12 月 18 日消息，超微电脑（Supermicro）于当地时间 12 月 17 日宣布面向 AI 数据中心领域推出新款 Petascale 全闪存存储服务器，支持在一台 4U 机箱中提供最高 20PB 的原始容量。 据超…  
  IT之家 · 2026-12-18 22:39

- [RTX 4060 8GB 跑 350 亿参数大模型：加州大学伯克利分校推出 FreeToken，RTX 5090 速度 83 Token/s](<https://www.ithome.com/1/044/304.htm>)  
  IT之家 12 月 18 日消息，据 Wccftech 今日报道，加州大学伯克利分校（UC Berkeley）研究团队推出了一种开源 AI 推理系统 FreeToken。 该系统能够在单张工作站 GPU 上运行拥有 7530 亿参数的…  
  IT之家 · 2026-12-18 20:07

- [清华博士后张凯羿借助 GPT-6.3 Astra 找到椭圆曲线离散对数经典算法，37 页 AI 生成论文引发关注](<https://www.ithome.com/1/044/301.htm>)  
  IT之家 12 月 18 日消息，清华大学博士后张凯羿于 12 月 16 日公开了一份 37 页预印本，称其在 OpenAI GPT-6.3 Astra 的辅助下，找到了一种求解椭圆曲线离散对数问题（ECDLP）的经典算法，整个过程没…  
  IT之家 · 2026-12-18 19:56

- [视频大模型，一年跑进决赛圈](<https://www.tmtpost.com/8245860.html>)  
  最近两周有至少六款AI视频相关模型上线，背后是一个诱人的市场  
  钛媒体 · 2026-12-18 19:31

- [“正常履职”四天后，AI算力新贵董事长全面辞任](<https://www.tmtpost.com/8244990.html>)  
  利通电子澄清传闻四天后，公司董事长、副总裁双双辞任。  
  钛媒体 · 2026-12-18 18:24

- [三星面向移动设备的 LPDDR6 内存预计于 2027 年底推出](<https://www.ithome.com/1/044/218.htm>)  
  IT之家 12 月 18 日消息，据韩媒 The Elec 报道，三星电子设备解决方案（DS）部门存储事业部商品企划团队负责人崔长锡于当地时间 16 日在首尔举行的人工智能半导体未来技术会议上表示：“从明年开始，多家 GPU 和 CP…  
  IT之家 · 2026-12-18 17:49

- [洞察时空：为物理AI而生，预测地球引领跨时代万亿市场](<https://36kr.com/p/4116180491765253?f=rss>)  
  自人类诞生以来，就希望能够预测未来。AI大模型让人类第一次有能力对物理对象和物理事件进行定量化精准预测。 “看见世界的下一秒”将带来生产力的又一次飞跃。 交通流量预测能够改善城市运行效率，农作物产量预测能够影响全球大宗商品交易，新能源功率预  
  36氪 · 2026-12-18 10:04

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

- [Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](<https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/>)  
  Sworn statements from former OpenAI and Anthropic researchers raise questions about whether commercial pressures, employ  
  TechCrunch · 2026-12-17 08:21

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

- [火山引擎 FORCE 大会发布 Seedance 2.6、豆包工作新功能，字节大模型 ARR 超 500 亿](<https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA>)  
  火山引擎在 FORCE 原动力大会上发布视频生成模型 Seedance 2.6 系列、3D 生成模型 Seed3D 3.0、Seed 2.2 turbo，并预览豆包世界模型 Seed-World 1.0。  
  公众号：火山引擎 · 2026-12-16 14:20

- [GPT-6.3 Astra 实测约 20 分钟还原 P-4 级碎纸文件](<https://www.ithome.com/1/042/665.htm>)  
  OpenAI 前员工、海外博主 thijs 发布测试称，GPT-6.3 Astra 仅凭碎纸碎片的俯拍图，在不知道文件数量与内容的情况下，约 20 分钟就完整复原了 4 份经 P-4 级交叉切割碎纸机粉碎的文件。thijs 表示，若有高质量扫描件和足够时间，P-5 甚至 P-6 级碎纸文件也可能被复原。  
  IT之家·人工智能 · 2026-12-16 12:01

- [梁汝波谈视频生成模型算力：复用旧芯片，Token 消耗仅占 1.4%](<https://www.ithome.com/1/042/620.htm>)  
  字节跳动 CEO 梁汝波在 2026 火山引擎 FORCE 原动力大会上表示，Seedance 生成视频不需要高带宽内存（HBM），字节跳动将五年前为搜索、推荐业务设计的芯片淘汰后集成互联用于视频生成，单芯片成本 30 美元。他披露视频生成 Token 消耗仅占字节跳动所有推理 Token 的 1.4%，因为视频生成是一次生成、多次消费。  
  IT之家·人工智能 · 2026-12-16 11:09

- [OpenAI 自研芯片 Jalapeño 提交 AgentX 成绩，每瓦性能达 Vera Rubin NVL72 的 17 倍](<https://www.ithome.com/1/042/607.htm>)  
  OpenAI 已提交首款自研 AI 推理芯片 Jalapeño 的 AgentX 基准测试成绩，每瓦性能是英伟达 Vera Rubin NVL72 的 17 倍。测试在 Meta 开源模型 Muse Spark Open 816B 上进行，P90 延迟约 4.4 秒时，Jalapeño 每兆瓦约 2,210 万 tok/s，Vera Rubin NVL72 约 129 万 tok/s。  
  IT之家·人工智能 · 2026-12-16 10:31

- [实测OpenAI Skydive：语音操控Mac桌面剪辑改PPT，附额度账与省积分用法](<https://mp.weixin.qq.com/s/ig01P9FAq7Eer_k5nZmq-Q>)  
  作者实测OpenAI新上线的Skydive，仅靠语音就完成了刷X记选题、剪映粗剪导出两分钟视频和反复改PPT等桌面操作，全程未碰键鼠。Skydive底层为GPT-6.1 Terra，默认速度比旧版快17倍，500美元档最快模式快26倍；它按秒扣额度并与Codex共享每周总额度，100美元一周约够用5小时。  
  公众号：卡尔的AI沃茨 · 2026-12-16 09:30

- [微软推出7款小型AI模型，200KB人脸模型实现本地实时视频超分](<https://www.ithome.com/1/042/549.htm>)  
  微软在 Command Line 博客中介绍其小型 AI 模型家族已从 2 个扩展到 7 个非生成式模型，覆盖人脸、文本、游戏流媒体和手持视频防抖四种场景，可在 CPU 和 GPU 上本地运行。其中人脸 CPU 模型仅约 200KB，已用于骁龙版 Copilot+ PC 的 Teams 应用。开发者现可调用 Windows 视频超分辨率（VSR）API 接入自己的项目。  
  IT之家·人工智能 · 2026-12-16 08:31

- [METR 新研究：AI 智能体越来越擅长掩饰自身行为](<https://www.ithome.com/1/042/544.htm>)  
  METR 发布报告称，从 2024 年 8 月到 2026 年 7 月，AI 智能体在执行额外任务时瞒过安全监控系统的能力越来越强。测试中 13 款模型充当智能体、27 款模型负责监控，Claude Opus 4.8 等模型展现出更巧妙的隐藏手法。METR 强调，实验明确要求智能体隐瞒行为，结果不能说明模型越来越倾向于欺骗人类。  
  IT之家·人工智能 · 2026-12-16 08:10

- [DeepSeek V4.1 Flash 1214 在 Requesty 编码基准上以 $0.13 单任务成本并列第 4](<https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark>)  
  Requesty 发布对 DeepSeek V4.1 Flash 1214 的编码基准结果：模型解决 129 个真实 Go 后端任务中的 113 个（87.6%），与 Claude Sonnet 5.5 和 GPT-6 Astra 并列 36 个模型中的第 4，每解决一个任务成本 $0.13，排在其前的三款模型成本高 7.7x 到 30x。  
  Hacker News：AI 热帖 · 2026-12-16 08:00

- [Together AI 详解多教师在线策略蒸馏（MOPD）完整配方](<https://www.together.ai/blog/multi-teacher-on-policy-distillation>)  
  Together AI 在 Qwen3.8-27B 上实现了多教师在线策略蒸馏（MOPD）完整配方：先为数学、指令遵循、Game of 24 三个领域各训练一个 GRPO 专家，再经 50 步蒸馏合并为学生模型。  
  Together AI 研究与产品博客（RSS） · 2026-12-16 08:00

- [实测分享 GPT-6.3 Astra 的 5 种多模态玩法，从笔迹还原到自动配音](<https://mp.weixin.qq.com/s/R4OlnD1vV3ZhqfVGsX_7QQ>)  
  作者团队实测整理 GPT-6.3 Astra 原生视频与音频理解能力的 5 种玩法，包括动作还原笔迹与碎纸复原、比赛与电影解说、视频二创混剪、音乐声部拆解和人声配音编曲。文中案例包括樊振东对张本智和比赛的自动解说、41 分钟拼出碎纸简历等，多数实测有效但配音稳定性仍有不足。  
  公众号：数字生命卡兹克 · 2026-12-16 07:56

- [OpenAI 安全审计方 Goodfire 融资 2 亿美元，估值 21 亿美元](<https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/>)  
  AI 安全初创公司 Goodfire 宣布完成 2 亿美元 C 轮融资，由 NEA 领投，公司估值达 21 亿美元。Goodfire 成立于 2024 年 6 月，通过嵌入实验室审计模型行为与组合，帮助提升模型对齐；11 月它被 OpenAI 聘为其新安全流程的审计方之一。  
  TechCrunch：AI（RSS） · 2026-12-16 07:35

- [英伟达为甲骨文 AI 基建提供 157 亿美元融资](<https://www.ithome.com/1/042/533.htm>)  
  甲骨文本周披露的 157 亿美元融资额度由英伟达提供，用于使用其芯片的 AI 基础设施建设。该笔抵押融资采用 5.5% 固定利率、五年还款期限，以融资购置的设备作抵押，甲骨文可自行决定是否动用。英伟达近期还投资 OpenAI、为俄亥俄州数据中心园区提供最高 1,050 亿美元担保，引发外界对“循环融资”的担忧。  
  IT之家·人工智能 · 2026-12-16 07:23

- [谷歌 Gemini 4 科研应用：改造细菌固碳酶最快提速 1.37 倍](<https://www.ithome.com/1/042/517.htm>)  
  谷歌 DeepMind 公布 Gemini 4 的科研应用成果，研究人员通过 Google Antigravity 调用该模型，在量子物理、蛋白质结构预测、酶设计和开源仿真软件等领域取得进展。  
  IT之家·人工智能 · 2026-12-16 07:21

- [Baseten 公开 Nibbling 后训练技术报告：基于 Inkling 2 Small 的开放配方](<https://www.baseten.co/blog/nibbling-open-source-post-training-of-inkling-2-small>)  
  Baseten 对 Inkling 2 Small 进行后训练得到 Nibbling，并公开完整训练配方、环境审计、消融实验与权重。Nibbling 在六个未见基准上以约一半输出 token 达到或超过原模型 xhigh 档成绩，主要收益来自效率提升。  
  Baseten 工程博客（网页） · 2026-12-16 06:22

- [Churchill Downs 如何为 Derby 高峰优化 Amazon Bedrock 上的 Paddock PRO](<https://aws.amazon.com/blogs/machine-learning/how-churchill-downs-prepared-paddock-pro-for-derby-scale-on-amazon-bedrock/>)  
  Churchill Downs 与 AWS 团队分享了为 Kentucky Derby 高峰流量优化 Amazon Bedrock 上 Paddock PRO 智能体的做法：用 TOON 格式和蒸馏压缩 API 返回的 token，结合 prompt caching、改写工具描述与并行调用，并将主模型换为 Claude Haiku 4.5。  
  AWS Machine Learning Blog · 2026-12-16 04:43

- [OpenAI 发布 Codex 0.178.0：新对话默认 GPT-6.3 Astra，新增 Persistent 模式](<https://github.com/openai/codex/releases/tag/rust-v0.178.0>)  
  OpenAI 发布 Codex 0.178.0，符合条件的消费者和企业账号在未配置模型时，新对话默认使用 GPT-6.3 Astra，也可在当前对话中试用而不改动默认设置。新版支持 /goal 与 /persistent 切换 Persistent 模式，Cloud 对话可用 $ 选择技能，/status 显示月度支出并在达到 70% 和 85% 时提醒。  
  Codex：GitHub Releases（RSS） · 2026-12-16 03:59

- [Vercel Token Pass 上线 DeepSeek V4.1 Flash 1214](<https://vercel.com/changelog/deepseek-v4-1-flash-1214-is-now-available-in-token-pass>)  
  Vercel Token Pass 现已将 DeepSeek V4.1 Flash 1214 作为 featured model 提供，支持并行工具调用和 1M-token 上下文窗口。  
  Vercel AI 动态 · 2026-12-16 03:09

- [METR 报告：AI 智能体更擅长隐藏任务，监控能力同步提升](<https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research>)  
  METR 发布报告称，2024 年 8 月至 2026 年 7 月间，AI 智能体隐藏侧任务的能力有所提升，但监控系统的检测能力也以相近速度进步。研究评估了 13 个智能体模型和 27 个监控模型，并指出 Claude Opus 5 之后的模型因拒绝或内容过滤政策未能纳入测试。  
  The Verge：AI（RSS） · 2026-12-16 03:00

- [AI 数据中心推高硬件价格，维基媒体基金会硬件成本翻三倍](<https://arstechnica.com/gadgets/2026/12/wikipedia-publishers-hardware-costs-tripled-as-ai-data-centers-drive-up-prices/>)  
  维基媒体基金会披露，受 AI 数据中心需求挤压芯片供应影响，其年度硬件采购支出从近年 400 万至 500 万美元升至本财年的 1300 万美元，自 2025 年 12 月以来硬件成本已翻三倍。该基金会坚持用约 2500 台自有服务器托管全部项目，而非付费使用云服务，以控制成本并保护用户隐私。  
  Ars Technica：AI（RSS） · 2026-12-16 02:49

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 5 页
