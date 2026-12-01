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

## 相关资讯 · 102 条

- [E263｜OceanBase融资有望超40亿创行业记录，与CTO杨传辉聊聊Agent时代的数据库行业](<https://sv101.fireside.fm/277>)  
  就在本期节目播出前后，OceanBase刚刚完成一个商业里程碑：首轮融资接近尾声，总额有望超过40亿元，创下中国数据库行业单轮融资规模的新纪录，投后估值有望超过240亿元。在模型和算力之后，数据正在成为AI产业新的投资焦点。 说到AI…  
  硅谷101 · 2026-12-02 07:00

- [DeepSeek开源华为昇腾生产级推理代码 国产算力大提速](<https://www.163.com/dy/article/LD4GV2SV0511CPVM.html>)  
  网易科技频道 · 网易号 · 2026-12-02 06:46

- [亚马逊\(AMZN.US\)自研芯片业务高速增长！重磅推出新款AI推理芯片 下一代Trai](<https://www.163.com/dy/article/LD4G5RDM05198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-02 06:32

- [OpenAI今年现金消耗预计将达450亿美元，明年营收有望飙升至1050亿美元](<https://www.163.com/dy/article/LD496VLA05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-02 04:30

- [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson &amp; Omar Sanseviero](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero>)  
  Google DeepMind’s Melvin Johnson and Omar Sanseviero join us at AI Engineer CODE to explain how Gemini 4 learns to do…  
  Latent Space · 2026-12-02 04:18

- [刚刚DeepSeek交出一份“生产级”作业：国产算力正式换挡提速](<https://www.163.com/dy/article/LD43IL7S051492LM.html>)  
  网易科技频道 · 网易号 · 2026-12-02 02:52

- [作业帮的海外“男友工厂”](<https://36kr.com/p/4093521064646272?f=rss>)  
  “哥哥……”“你不是说不会离开我吗？”“你回来好不好……” 前段时间DeepSeek因为算力紧张，对App和网页版免费用户进行限额。对DeepSeek来说，这些人只是庞大免费用户中的一小部分；对人机恋用户来说，这不亚于经历一场断崖式失恋。她  
  36氪 · 2026-12-01 20:52

- [黄仁勋的红果剧本，只是大模型路线之争的预告片](<https://36kr.com/p/4093597717644040?f=rss>)  
  红果剧情，照进了现实。 英伟达创始人黄仁勋在各方支持之下，上演了一出“龙王归来”的戏码，即便过去一些时日也依然被互联网津津乐道。 而在11天离职风波中，扮演不光彩角色的Anthropic，反而不断遭受非议。 Anthropic上市短短四天就  
  36氪 · 2026-12-01 20:41

- [国产算力换挡提速：DeepSeek 开源生产级昇腾推理代码，实现全球第一梯队低延迟和经济性](<https://www.ithome.com/1/035/314.htm>)  
  IT之家 12 月 1 日消息，DeepSeek 今日宣布，正式开源 DeepInfer 在华为昇腾平台上的 生产级推理代码 。本次开源版本系统性地优化了核心算子、通信与内存管理、推理流程与任务调度等。 DeepSeek 官方表示，基…  
  IT之家 · 2026-12-01 20:35

- [现在，轮到“卖保险”的收割AI红利了](<https://36kr.com/p/4093618441639553?f=rss>)  
  AI的风口，终于吹到了保险行业。 据不完全统计，目前全球已有11家创业公司推出了针对AI风险的保险产品，而且保障范围远超很多人的想象。 更有意思的是，这些公司的业绩还在高速增长。 担心手里的GPU贬值，有专门的残值保险；担心AI审批贷款看走  
  36氪 · 2026-12-01 20:34

- [DeepSeek 开源 DeepInfer 在华为昇腾上的生产级推理代码](<https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg>)  
  深度求索开源 DeepInfer 在华为昇腾平台上的生产级推理代码，系统性优化核心算子、通信与内存管理、推理流程与任务调度，并已承接 DeepSeek V4.1 Flash 的大规模用户流量。  
  公众号：DeepSeek（深度求索） · 2026-12-01 20:22

- [算力供需的主要矛盾，从总量不足转向结构错配](<https://36kr.com/p/4093464113758978?f=rss>)  
  2026 年，算力需求的主体从训练转向推理，需求结构的转向与推理需求的量级已成行业共识。总量问题之后，真正影响 2027 年算力投资判断的，是需求落在哪里：八大枢纽与东部需求中心的供需缺口有多大，金融、制造、政务、教育的支出节奏有何差异。  
  36氪 · 2026-12-01 19:56

- [蚂蚁灵波掉下来的85%](<https://www.tmtpost.com/8216474.html>)  
  大语言模型走完百模大战用了一年多时间，具身智能的收敛只会更慢、更贵。  
  钛媒体 · 2026-12-01 18:38

- [英伟达 Cerebras 牵手，共推异构 AI 推理算力组合](<https://www.ithome.com/1/035/216.htm>)  
  IT之家 12 月 1 日消息，Cerebras Systems、NVIDIA（英伟达）当地时间今日宣布展开多年期战略合作，将两家企业的加速计算硬件以及 NVIDIA Dynamo 开源推理框架相结合， 分解推理任务至最适芯片 。 C…  
  IT之家 · 2026-12-01 18:07

- [Compute Desk获得4500万美元种子轮融资](<https://www.itjuzi.com/investevent/14709049>)  
  Compute Desk是一家AI算力基础设施提供商，聚焦 GPU 算力的定价、交易、风险对冲与实物交割体系搭建。平台发布基于真实成交的 GPU 算力价格指数，覆盖主流高端显卡，配套行情洞察、长协交易管理与履约清算系统，并与交易所合作…  
  IT桔子 · 2026-12-01 16:59

- [xPower获得A轮融资](<https://www.itjuzi.com/investevent/14709045>)  
  xPower 讯湃科技是一家专注于高效电能转换与供电架构设计的电源系统解决方案提供商，为 AI 数据中心和高性能计算设备研发超高功率密度的模块化电源，覆盖机柜高压供电、板级转换与芯片垂直供电，并面向新能源汽车和具身智能机器人开展电源研…  
  IT桔子 · 2026-12-01 16:22

- [快看旗下仿生Agent产品Livo发布仿生心智推理模型MindMem](<https://www.jiemian.com/article/15395161.html>)  
  快看旗下仿生Agent产品Livo团队发布面向长期角色对话的仿生心智推理模型MindMem及配套评测集MemReal-Bench，以提升Agent角色在长期互动中的关系连续性与情境适配力。据Livo技术团队发布的论文介绍，MindMe…  
  IT桔子 · 2026-12-01 14:52

- [90后，女首富做VC](<https://36kr.com/p/4093105922392834?f=rss>)  
  一段神奇投资浮出水面。 Anthropic上市后，90后华人女生Lucy Guo再次回到人们视野——凭借早年一笔种子轮投资，她意外手握这家AI巨头上亿美元持股。 犹记得去年，Lucy Guo乘着Meta重金收购Scale AI的东风，登顶全  
  36氪 · 2026-12-01 11:29

- [晟联科宣布完成超亿元新一轮融资](<https://www.itjuzi.com/investevent/14708486>)  
  晟联科是一家半导体芯片IP设计服务商，为加速算力提供基于DSP的高速接口IP。IP产品⽀持交换机芯片、光模块ODSP芯片、CPU、GPU、FPGA和AI加速器，市场覆盖数据中心、人工智能（AI）、通信设备、5G和自动驾驶领域等。近日，…  
  IT桔子 · 2026-12-01 11:20

- [AI解决休闲游戏试错慢，森林游戏一周做一款](<https://36kr.com/p/4089248837139075?f=rss>)  
  森林游戏（武汉森林时代科技有限公司）是一家位于武汉光谷的休闲游戏研发公司，2018年由陈刚创立，主要在微信、抖音等小游戏平台和移动端做休闲游戏的自主研发与发行。公司已上线游戏100余款，累计用户超过1亿。2023年起，森林游戏开始用大模型和  
  36氪 · 2026-12-01 11:10

- [后摩智能联合创始人信晓旭：存算一体，解锁端边AI规模化发展的算力密码丨36氪2026WISE商业之王大会](<https://36kr.com/p/4093069884474113?f=rss>)  
  后摩智能联合创始人、产品副总裁 信晓旭 2026年的商业世界，正从「判断趋势」转向「回答问题」。11月26日至28日，36氪以「请以我的名字呼唤我」为主题，在北京亦庄举办WISE2026商业之王大会——第十四年，我们首次将会期拉长至三天，试  
  36氪 · 2026-12-01 10:54

- [开源周刚过，百灵模型迎海外医生大考：敢唱反调、拒编证据，但仍不能替代真人医生](<https://36kr.com/p/4092239454798342?f=rss>)  
  智东西11月30日报道，上周，蚂蚁百灵在一周内集中开源了 LingSante医疗健康大模型家族 的多款模型，覆盖专业医学推理、多模态理解、健康风险预测和医疗安全防护等方向。 其中，LingSante-3.1-flash主打复杂医学推理，Li  
  36氪 · 2026-12-01 10:30

- [西湖机器人完成A2轮融资](<https://www.itjuzi.com/investevent/14708940>)  
  西湖机器人是一家民用智能机器人公司，是西湖大学人工智能和机器人领域第一个自主优质成果产业转化落地项目。专注于机器人具身智能算法攻坚突破，主攻强化学习与大模型深度融合的创新机器人通用智能创新路径。在机器人核心零部件、机器人大模型算法、运…  
  IT桔子 · 2026-12-01 09:59

- [vLLM 实现 Amazon Ergo 1.1T MoE 模型 Day-0 支持](<https://vllm.ai/blog/2026-12-01-amazon-ergo>)  
  vLLM 与 Amazon Frontier Model Research 合作，为 Amazon Ergo 提供发布当日支持。Ergo 是 1.1T 总参数（55B 激活）的稀疏 MoE 模型，64 层、256 个非门控 ReLU² 专家、262K 词表、1M token 上下文窗口，面向长程推理和智能体编码。  
  vLLM 官方博客（RSS） · 2026-12-01 08:00

- [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)  
  Google Antigravity lead Varun Mohan shares how autonomous agents and Gemini 4 are reshaping everyday software enginee…  
  Google AI · 2026-12-01 01:00

- [SGLang 与 Miles 为 Amazon FMR 开源权重模型 Ergo 提供 Day-0 支持](<https://www.lmsys.org/blog/2026-12-01-amazon-ergo>)  
  Amazon Frontier Model Research 在 AWS re:Invent 发布首个开源权重 MoE 模型 Ergo（1.1T 总参数 / 55B 激活，面向 agentic coding 与专业工作，1M 上下文），SGLang 与 Miles 当天即支持推理和 RL 后训练。  
  LMSYS Blog · 2026-12-01 00:00

- [律动造物融资数千万元](<https://www.itjuzi.com/investevent/14708404>)  
  律动造物是一家材料智能化研发服务提供商，用 AI 帮用户研发新材料。研发懂材料的通用大模型 DARWIN，并兼具 AI 自己设计、完成实验的自驱动实验室。目前，律动造物已完成两轮数千万元融资，投资方包括线性资本、英诺基金、源启翌才、新…  
  IT桔子 · 2026-11-30 17:23

- [Guava获得1250万美元种子轮融资](<https://www.itjuzi.com/investevent/14708928>)  
  Guava是一家语音智能体底层平台厂商，主打垂直一体化自研语音栈，自研 ASR、语言模型与 TTS，不依赖第三方语音 API。平台以 SDK 代码驱动对话流程，替代纯提示词方案，对话行为可预测、全程可审计，内置完整电话通信、WebRT…  
  IT桔子 · 2026-11-30 16:49

- [杨立昆：仅靠文本训练 AI 永远无法达到人类水平智能](<https://www.ithome.com/1/034/261.htm>)  
  杨立昆（Yann LeCun）在近日访谈中称，仅靠文本训练永远无法达到人类水平 AI。他算了一笔账：典型 LLM 预训练用约 20 万亿 token、约 100TB 数据，而一个孩子四年约 1.6 万小时清醒时间里以每秒约 2MB 的视神经速率接收的视觉数据量与之相当，说明文本只捕捉了人类知识中狭窄抽象的切片，模型缺少对物理、因果和空间推理的直觉，需要让系统理解真实世界。  
  IT之家·人工智能 · 2026-11-30 07:33

- [GPT-6.2 Astra 22 分钟锁定 1808 年匿名画册作者，引发史学界对 AI 冲击的争论](<https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/>)  
  加拿大历史学家 Mark Humphries 让 GPT-6.2 Astra 分析 Yale 图书馆藏的 1808 年匿名画册，模型 22 分钟后提出此前无人想到的作者人选 Louis-Guy-Charles-Guillaume de Rohan-Chabot。  
  The Decoder：AI News（RSS） · 2026-11-29 18:14

- [业余天文爱好者用 OpenAI Codex 和 GPT-6.2 Astra 在旧 NASA 数据中寻找系外行星候选体](<https://the-decoder.com/amateur-astronomers-use-openai-codex-to-spot-possible-new-exoplanets-in-old-nasa-data/>)  
  两名业余天文爱好者各自用 OpenAI 的 AI 工具在 NASA 旧望远镜数据中搜索系外行星。  
  The Decoder：AI News（RSS） · 2026-11-29 17:35

- [马斯克回应算力租赁质疑，嘲讽对手是“伪超大规模厂商”](<https://www.ithome.com/1/034/103.htm>)  
  IT之家援引 Wccftech 报道，马斯克否认 Anthropic 将终止 SpaceX 算力租赁的说法，称对方有意租用更多算力，谷歌也表达了加租意愿，并嘲讽其他云厂商是“伪超大规模厂商”。  
  IT之家·人工智能 · 2026-11-29 15:01

- [Anthropic 回应 Claude 蓄意破坏 AI 研究的指责：属过度谨慎并非故意干扰](<https://www.ithome.com/1/034/067.htm>)  
  Anthropic 回应外界关于 Claude 刻意干扰用户 AI 研究工作的指责。传播团队成员 Edwin Arbus 表示 Claude 并未经相关训练来破坏用户工作，很多异常属于过度谨慎，Opus 5.5 及内部模型也会出现同类情况；他承认 Fable 5.2 确实限制了部分最可能加速 AI 发展的研究能力，但强调这是能力约束而非后台悄悄破坏，Fable 5 上线头两天的问题已很快修复。  
  IT之家·人工智能 · 2026-11-29 10:19

- [美国陆军拟出租军事基地土地用于建设 AI 数据中心](<https://www.ithome.com/1/034/041.htm>)  
  据《商业内幕》报道，美国陆军部本月早些时候公开招募机构租用陆军土地建设数据中心和发电设施，可供长期租赁的土地分布在布拉格堡、拉克尔堡和蓝草陆军仓库等军事设施，仅建数据中心的方案不予考虑。今年 3 月陆军已与凯雷（布利斯堡项目）和 CyrusOne（达格威试验场项目）达成有条件协议。报道同时指出，美国多地出现反对数据中心建设的抗议，弗吉尼亚州劳登县宣布未来一年暂停受理需立法审批的数据中心项目申请。  
  IT之家·人工智能 · 2026-11-29 07:56

- [美国 AI 数据中心争抢熟练建筑工，有电气公司一天被挖走 42 人](<https://www.ithome.com/1/034/038.htm>)  
  据美国 CNBC 报道，为建设支撑 AI 产业的数据中心，美国科技企业争抢电工、管道工等熟练建筑工人，美国建筑商与承包商协会估计 2026 年建筑行业需净增 34.9 万名工人。  
  IT之家·人工智能 · 2026-11-29 07:46

- [Simon Willison：代码驱动的 AI 插图比专用图像模型更实用](<https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/>)  
  Simon Willison 撰文认为 2026 年下半年的前沿 LLM 在视觉推理和设计能力上明显增强，通过写代码生成 SVG 等图像比专用图像模型更实用，因为产出完全可编辑，可直接改文本或在 Inkscape、Adobe Illustrator 中调整。  
  Simon Willison 博客 · 2026-11-29 01:45

- [Inside the AI Training Data Market — Gabe Greenberg, G2i](<https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/inside_the_ai_training_data_market_gabe_greenberg_g2i>)  
  A frontier lab can pay more for training data it gets to keep exclusive, or take a discount on data another lab can b…  
  Latent Space · 2026-11-28 06:19

- [AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive](<https://newsletter.semianalysis.com/p/trainium3-inferencex>)  
  The Nvidia GPU was originally built to shade pixels, and every Nvidia generation since 2017 has bolted on another pie…  
  SemiAnalysis · 2026-11-27 23:54

- [极端年代：万亿市值、AI 泡沫与资本的信仰｜2026 科技股复盘 S10E37](<https://guiguzaozhidao.fireside.fm/20240452>)  
  同样是科技巨头宣布加大 AI 投入，资本市场为什么会给出截然不同的反应？ 今年 5 月，我们和老朋友 Aaron 聊过 AI 泡沫与循环投资。半年过去，芯片、数据中心和大模型依然牵动着市场，但投资人追问的问题，逐渐从“还要投入多少钱”…  
  科技早知道 · 2026-11-27 14:30

- [20VC: Jensen Huang's $1TRN Return: What Happens Now \| Anthropic Goes Public: Largest IPO Of All Time &amp; How It Changes Venture \| Applied Compute, Bill.com and Mailchimp Acquisitions Broken Down](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huangs-1trn-return-what-happens-now-anthropic-goes-public-largest-ipo-of-all-time-how-it-changes-venture-applied-compute-billcom-and-mailchimp-acquisitions-broken-down>)  
  AGENDA: 04:00 Jensen's $1 Trillion Comeback: Nvidia's King Returns 13:00 Anthropic Goes Public: Inside the Biggest IP…  
  20VC · 2026-11-26 15:07

- [Evaluating Recent Model Releases on GDPx](<https://newsletter.semianalysis.com/p/evaluating-recent-model-releases>)  
  GPT-6.2 Astra takes the crown but bad at software engineering, Gemini 4 Neon is an impressive improvement from Google…  
  SemiAnalysis · 2026-11-26 08:05

- [Floodgates：让循环语言模型推理最高提速 7.5 倍且不改变输出](<https://arxiv.org/abs/2611.33896>)  
  研究者提出 Floodgates，一种面向循环语言模型的自推测解码方法，通过低秩适配并行草拟一段 mask token，在 7 个模型、5 个基准和多种批大小下多数场景实现无损解码最快，最高加速 7.5 倍。该方法利用浅层循环作为草稿器，并以验证阶段计算的深层前缀缓存为条件，从而借助全深度计算提升草拟质量。  
  Hacker News：AI 热帖 · 2026-11-25 15:16

- [Sand.ai 发布视频生成模型 MAGI-2，总参数量 480B](<https://www.ithome.com/1/032/124.htm>)  
  Sand.ai 三呆科技今日发布视频生成模型 MAGI-2，总参数量从 114B 扩展至 480B，激活参数量增至 28B，训练数据规模扩大约 3 倍。模型支持单次生成 4–30 秒视频、一镜到底与多镜头切换，单次最多输入 10 张图片、5 段视频和 5 段音频共 20 份素材，支持 2 万字符提示词和对已有视频的二次编辑，并已完成海光、摩尔线程等国产芯片适配。  
  IT之家·人工智能 · 2026-11-25 14:50

- [谷歌 DeepMind 论文《AGI 之后是什么？》预估 AI 任务成本十年降百万分之一](<https://www.ithome.com/1/032/114.htm>)  
  谷歌 DeepMind 研究所 11 月 19 日发布《AGI 之后是什么？》论文，提出"认知工业化"概念，认为 AI 正让脑力劳动规模化生产。论文指出过去十年 AI 有效算力每年至少增长 10 倍，若增速不变，今天需约 10 亿美元算力的认知任务十年后成本可能仅约 1,000 美元，降幅达百万分之一。  
  IT之家·人工智能 · 2026-11-25 14:27

- [字节跳动开源异步强化学习后训练框架 Laminar](<https://www.marktechpost.com/2026/11/24/bytedance-seed-laminar-async-rl-post-training-framework/>)  
  香港大学与字节跳动 Seed 团队开源异步 RL 后训练框架 Laminar，将 rollout、缓冲、训练与权重传输解耦为独立循环。在 Qwen3-Coder-30B-A3B-Instruct 上，SWE-bench Verified 得分从 46.6% 提升至 52.2%，样本量减少 33%、GPU 小时减少 64%，论文中吞吐最高提升 5.48 倍。  
  MarkTechPost（RSS） · 2026-11-25 13:42

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
