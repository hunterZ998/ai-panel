# 大模型

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页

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

## 相关资讯 · 150 条

- [梁汝波会是字节AI的局限吗？](<https://36kr.com/p/4116251709753607?f=rss>)  
  12月16日，梁汝波出现在上海火山引擎FORCE原动力大会上，发表了一场关于智能与创造力的演讲。 不久前，字节跳动刚刚完成新一轮组织架构调整，梁汝波亲自兼任Seed Model部门负责人，字节的大模型研发由此进入CEO直接管理的阶段。 从幕  
  36氪 · 2026-12-17 21:32

- [梁文锋投了个95后，公司才成立一个月](<https://36kr.com/p/4116247920445697?f=rss>)  
  近日，企查查显示，具身智能公司理格万物完成工商变更，天使轮投资方曝光。 阵容堪称豪华，包括红杉中国、砺思资本、DeepSeek、逐际动力等，投后估值7000万美元。 最大的看点在DeepSeek，此前它极少对外投资，这次却出现在一家9月才成  
  36氪 · 2026-12-17 21:07

- [Ross Perot Jr on AI boom, Data Centers and His Father's Legacy \| The David Rubenstein Show](<https://www.bloomberg.com/news/videos/2026-12-17/ross-perot-jr-on-ai-boom-data-centers-and-legacy-video>)  
  Bloomberg · 2026-12-17 21:06

- [DeepSeek 1214 拿下昇腾 910B4，实测手搓Triton算子飙到 1707 tok/s：AI 越能干，Infra 工程师越稀缺](<https://36kr.com/p/4116159159633672?f=rss>)  
  12 月 14 日，DeepSeek 悄悄放出一版分量极重的更新—— DeepSeek-V4.1-Flash-1214 。 比起刷屏的「自主操作电脑」演示，让 AI Infra 圈子真正坐不住的，其实是官方公告（https://api-do  
  36氪 · 2026-12-17 20:50

- [150年拉马努金难题大结局，GPT-6.3交出完整证明，Lean验证通过](<https://36kr.com/p/4116138670835462?f=rss>)  
  4\! + 1 = 25 = 5² 5\! + 1 = 121 = 11² 7\! + 1 = 5041 = 71² 阶乘加1，什么时候刚好等于一个完全平方数？ 这道题连小学生都能看懂，却足足困住了数学界150年。 早在1876年，法国数学家He  
  36氪 · 2026-12-17 20:40

- [长沙跑出AI制造的先发身位](<https://36kr.com/p/4116092678751749?f=rss>)  
  近年来，面对同一波AI浪潮，不同的城市正在走出不同的切入路径，城市之间的新分野也随之出现。 有的从模型研发切入，比如北京和上海。北京押注大模型基座，推着参数规模和架构不断往上走，智谱把基座模型推到上市门口，月之暗面、百川智能等名字先后出现在  
  36氪 · 2026-12-17 20:37

- [给内娱卖份“换脸险”，会不会是视频模型们的好生意？](<https://36kr.com/p/4116209826879362?f=rss>)  
  真的，视频大模型做To B，最好的生意难道不是给内娱开个换脸险吗？ 就叫“上线保”吧。 剧组一开机，先交一笔钱。哪天要换演员，打个电话，后期带着人和算力来“理赔”。片子平平安安上了线，厂商开开心心收钱。 景鹏宇现在巴不得自己三年前就花过这笔  
  36氪 · 2026-12-17 19:56

- [明年或超 5000 万新手机用上“二手芯”，曝部分厂商开始把从废旧主板拆下的回收存储芯片纳入采购范围](<https://www.ithome.com/1/043/715.htm>)  
  IT之家 12 月 17 日消息，据 21 世纪经济报道，新手机未拆封，内部存储芯片却可能已在旧手机上使用过。 随着 AI 数据中心建设加速，HBM、DRAM 需求持续增长，存储厂商将先进产能优先投向服务器和 AI 应用，通用内存供应…  
  IT之家 · 2026-12-17 19:31

- [十倍速时代，一倍速人生](<https://36kr.com/p/4116100444538374?f=rss>)  
  12月11日，OpenAI新一代大模型GPT-6.3 Astra发布。大模型发展到这一代，其进步不只是回答问题变得更加聪明，而是开始具备持续自主工作的能力：它可以围绕一个复杂任务连续工作超过一天；能够直接理解音频和视频中的动态信息；还可以在  
  36氪 · 2026-12-17 19:12

- [威刚 CES 2027 将展示 KV Cache 卸载方案：让 GPU 显存、DRAM 与 SSD 协同调度，AI 部署成本砍半](<https://www.ithome.com/1/043/676.htm>)  
  IT之家 12 月 17 日消息，威刚科技宣布将参加 CES 2027 国际消费电子展，并公布多项 AI 及存储领域的展示计划。 首先，威刚旗下 TRUSTA 将展出升级版 AI Scaler Toolkit 技术，通过 GPU 显存…  
  IT之家 · 2026-12-17 19:01

- [马斯克夜巡全球第一AI超算，放话约30天翻倍，够250万户用电](<https://36kr.com/p/4116140932793857?f=rss>)  
  12月6日，夜巡完工地，马斯克又立了一个flag。 据Epoch估算，SpaceX旗下的Colossus 2，已是全球已知最大的AI数据中心。 马斯克却说，约30天后，它的规模还要再翻一倍。 一旦兑现，按欧洲智库的数据，仅这一座园区，就会超  
  36氪 · 2026-12-17 18:38

- [程序员把37年前的Word重新写了一遍，再塞进GPU，12,335行代码，连PDF都能生成](<https://36kr.com/p/4116100728522240?f=rss>)  
  AI 编程工具的出现，让开发者开始尝试一些过去想都没想过的玩法。 近日，开发者 Mark Probst 借助 Claude，将一款诞生于 1989 年的经典软件 Microsoft Word for Windows 1.0 重新实现了出来。  
  36氪 · 2026-12-17 18:21

- [化零为整：Pluralis 跨 7 国公网部署 DeepSeek V4 Pro 模型，中位速度 17.8 Token/s](<https://www.ithome.com/1/043/642.htm>)  
  IT之家 12 月 17 日消息，AI 研究团队 Pluralis Research 今日宣布其通过普通公网连接分布在欧洲 7 个国家的 11 张 NVIDIA RTX PRO 6000 显卡，以流水线并行方式成功部署运行 1.6 万…  
  IT之家 · 2026-12-17 18:13

- [GPT-6.3 Astra已经被网友玩坏了，OpenAI估计也没想到](<https://www.163.com/tech/article/LECA9COH00098IEO.html>)  
  网易科技 · 2026-12-17 17:38

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [姚顺雨入职腾讯这一年：把漏水的船，开回主航道](<https://36kr.com/p/4114857802651271?f=rss>)  
  “做好一个强模型更像我有20个特别厉害的人，再加上大量资源，就可以做得很好。” 2025年5月，还在OpenAI做研究的姚顺雨在一次长访谈里聊起大模型研发，说过这句话。几个月后，他就走进了深圳腾讯的大楼。 彼时，腾讯的AI正陷入泥沼：202  
  36氪 · 2026-12-17 12:16

- [DeepSeek等扎堆做具身大脑，具身公司急了](<https://36kr.com/p/4115786126837257?f=rss>)  
  “我们非常焦虑，最近公司内部一直在讨论大模型能不能干掉具身。”北京一家具身公司高管说，最近他被问到最多的就是这个问题，无论是政府部门还是投资人，都很关心这件事。 12月份以来，DeepSeek、Minimax、Kimi、阶跃星辰等国产头部大  
  36氪 · 2026-12-17 12:12

- [群象AI完成1.1亿元A轮融资](<https://www.itjuzi.com/investevent/14710133>)  
  群象AI是深圳极速星空科技有限公司旗下 AI 基础设施与产业应用品牌。连接全国算力集群、智算硬件与企业 AI 应用。群象云算连接芯片资产持有者与算力市场，承担集群组织、专业托管、业务交付与收入结算。近日，群象AI完成1.1亿元A轮融资。  
  IT桔子 · 2026-12-17 11:35

- [Anthropic借170亿美元，专买英伟达芯片](<https://36kr.com/p/4115742473455367?f=rss>)  
  Anthropic正跟高盛、阿波罗谈约170亿美元债务专买英伟达芯片，若谈成即5000亿框架首单，AI算力靠借债付账。 Anthropic上市还不到一个月，又要借钱了—— 170亿美元，全部用来买英伟达芯片 。 彭博社12月16日报道，高盛  
  36氪 · 2026-12-17 11:24

- [芯率智能获得数千万人民币B++轮融资](<https://www.itjuzi.com/investevent/14710108>)  
  芯率智能是一家基于AI应用的芯片良率管理平台国产替代商，聚焦于AI产品服务产线生产过程的工艺控制，通过与产线生产机台及工艺节点结合，积累海量工艺know-how，构建了自有的行业大模型ChipSeek。该模型通过对各个机台和工艺节点的…  
  IT桔子 · 2026-12-17 10:52

- [24岁伯克利退学，三年干出50亿美元独角兽，他预言：大模型每发一次，软件就得重写一次](<https://36kr.com/p/4115695507555842?f=rss>)  
  重写一套软件，往往是企业在业务需求、技术架构和维护成本之间反复权衡后的决定。对于一套拥有数百万行代码、运行了十几年的大型系统而言，这项工程甚至可能耗费数年时间。 但在 Factory 联合创始人兼 CEO Matan Grinberg 看来  
  36氪 · 2026-12-17 10:39

- [π1发布，机器人操作能力远超GPT，电商打包能连干5小时](<https://36kr.com/p/4115690678503172?f=rss>)  
  12月16日晚，美国机器人模型企业Physical Intelligence（简称PI）正式发布了新一代机器人基础模型π₁，一款动作原生多模态模型。 ▲（图源：X） 不同于此前π₀系列的训练路线，该模型将机器人动作与图像、视频和语言一同纳入  
  36氪 · 2026-12-17 10:32

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [当才华开始“按月付费”](<https://36kr.com/p/4115660124046856?f=rss>)  
  1998年，成龙出演《我是谁》。电影中，他逢人便问：“我是谁”，试图解开自己的身份谜团。大模型时代，写代码、写证明，这些活被AI一件件接管之后，“我是谁”重新成了一个要回答的问题。 我的工作是程序的形式化验证研究——用数学方法证明程序在给定  
  36氪 · 2026-12-17 10:04

- [Anthropic’s Rally and OpenAI’s IPO Timing](<https://www.theinformation.com/articles/anthropics-rally-openais-ipo-timing>)  
  The Information · 2026-12-17 09:01

- [Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](<https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/>)  
  Sworn statements from former OpenAI and Anthropic researchers raise questions about whether commercial pressures, employ  
  TechCrunch · 2026-12-17 08:21

- [曝字节芯片业务核心高管施云峰即将离职创业](<https://www.pedaily.cn/first/200878.shtml>)  
  硬氪独家获悉，字节跳动芯片业务核心高管施云峰将于2027年1月正式离职，该消息已于今年9月在内部宣布。 多位知情人士表示，施云峰正在筹备创业，方向为基于AF分离架构的AI推理芯片，产品形态或为CPU，瞄准大规模Agent任务。近期，施…  
  投资界 · 2026-12-17 08:18

- [Anthropic计划再融资170亿美元](<https://www.pedaily.cn/first/200876.shtml>)  
  Anthropic正与多家贷款机构展开谈判，计划通过债务融资筹集约170亿美元，用于采购英伟达的芯片。若交易达成，这将是英伟达今年早些时候宣布的5000亿美元融资合作计划下的首笔交易。 知情人士透露，阿波罗全球管理公司、黑石集团和高盛…  
  投资界 · 2026-12-17 08:13

- [Anthropic to Help TeraWulf Pay for Interest on Data Center-Related Bonds](<https://www.theinformation.com/briefings/anthropic-help-terawulf-pay-interest-data-center-related-bonds>)  
  The Information · 2026-12-17 07:15

- [权重空间编程：AI 智能体能否不训练就变强？](<https://www.oreilly.com/radar/weight-space-programming-can-ai-agents-improve-without-training/>)  
  作者复现 MIT CSAIL 的权重空间编程（WSP）实验，发现编辑后的 Qwen3.5-0.8B 在 MATH-500 上达 50.0%，但仅靠工程化 harness 就能让未编辑模型达到 50.7% 且 token 少 62%。作者建议先修 harness 再考虑权重编辑，并强调评估必须独立于编辑智能体。  
  O'Reilly Radar（热点 RSS） · 2026-12-17 01:55

- [LangChain 推出 raven-1：专为百万 token 智能体轨迹评估设计](<https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories>)  
  LangChain 推出 raven-1，一款专为评估智能体轨迹设计的模型，可处理最长 500 万 token 的轨迹。内部基准中，它以低 450 倍的成本达到 Opus 5.5 约 90% 的准确率，并在相近价格下准确率超过最新决策模型。模型采用 70M 投影模型加 Qwen3.6-35B-A3B 决策模型的两阶段架构，可返回带 JSONPath 的证据片段。  
  LangChain：Blog（RSS） · 2026-12-17 00:50

- [OpenAI Executives Discussed Springtime IPO](<https://www.theinformation.com/articles/openai-executives-discussed-springtime-ipo>)  
  The Information · 2026-12-17 00:46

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

- [All Purpose获得1.8亿美元战略投资](<https://www.itjuzi.com/investevent/14710097>)  
  All Purpose是一个多智能体 AI 协作平台，主打安全可控的集群智能体系。其核心为自适应配置编排层，不再依赖单一基础大模型，而是根据任务需求分配不同角色的 AI 智能体，自主选择适配模型、工具、记忆方案与人类介入规则，实现智能…  
  IT桔子 · 2026-12-16 17:32

- [Neuralwatt获得700万美元种子轮融资](<https://www.itjuzi.com/investevent/14710092>)  
  Neuralwatt是一家AI 算力能源优化软件研发商，专注解决 AI 数据中心电力供给约束痛点。自研 Optimize 功耗调度引擎，毫秒级动态管控 GPU 功耗，在保障业务响应承诺的前提下，充分挖掘现有电力配额内的闲置算力，提升集…  
  IT桔子 · 2026-12-16 17:01

- [复创智源完成种子轮融资，以生物智药大模型重构抗体研发](<https://www.itjuzi.com/investevent/14710085>)  
  复创智源依托上海创智学院，汇聚人工智能、生物医药及产业转化领域的跨学科人才，以MOBIUS生物智药大模型为核心，聚焦下一代免疫药物开发，致力于打造具备“干湿实验闭环”能力的生物智药平台型企业。近日，复创智源完成种子轮融资，本轮融资由复…  
  IT桔子 · 2026-12-16 16:20

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 4 页
