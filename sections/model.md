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

## 相关资讯 · 128 条

- [陆军收缩、海军进场，看鹅厂视频大模型的五条暗线](<https://36kr.com/p/4115068929181186?f=rss>)  
  11月，娱乐资本论曾关注虎鲸文娱（优酷）换帅后的招聘岗位布局变动，从其155个招聘岗位里，分析出其游戏战略在卖掉灵犀互娱后转向仙侠和回合制、女性向和模拟经营等。 事实上，当时小娱也同步查询了另几家主要视频网站的公开招聘信息。过了一个月，小娱  
  36氪 · 2026-12-17 08:36

- [消息称 Anthropic 洽谈筹资约 170 亿美元，用于采购英伟达芯片](<https://www.ithome.com/1/043/211.htm>)  
  IT之家 12 月 17 日消息，据路透社报道，一位知情人士当地时间周三透露，Anthropic 正在洽谈筹集约 170 亿美元 （IT之家注：现汇率约合 1,141.02 亿元人民币） 的资金，用于从英伟达（Nvidia）购买芯片。…  
  IT之家 · 2026-12-17 08:35

- [清华博士后联手GPT-6.3，挑战41年椭圆曲线难题，10小时找出新解](<https://36kr.com/p/4115573397309184?f=rss>)  
  量子计算机还没来，AI先给密码学界敲响了警钟！ 就在今天（12月17日），清华博士后张凯羿公开了一篇37页的重磅论文。 他借助GPT-6.3 Astra，一口气开启32个AI智能体，找到了一种求解椭圆曲线离散对数问题的全新算法。 全程，竟无  
  36氪 · 2026-12-17 08:33

- [刚刚，GPT-6.3满分通关ARC-AGI-3，同日攻克丘成桐四极小球面猜想](<https://36kr.com/p/4115563759847176?f=rss>)  
  12月17日凌晨，衡量通用人工智能核心推理能力的硬标尺 ARC-AGI-3 ，交出了第一张满分考卷。 ARCPrize官方刚刚公布核验数据： GPT-6.3 Astra 在厂商适配接法下拿下 100.0%满分 ，算力账单只要 1.29万美元  
  36氪 · 2026-12-17 08:26

- [Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](<https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/>)  
  Sworn statements from former OpenAI and Anthropic researchers raise questions about whether commercial pressures, employ  
  TechCrunch · 2026-12-17 08:21

- [今天，全网都被GPT-6.3震了：碎纸、微信打码、屏幕密码全还原](<https://36kr.com/p/4115508681836293?f=rss>)  
  不得了，GPT-6.3 Astra简直逆天了。 过去24小时，它基本把普通人的所有保密防线全部攻破了。 进碎纸机的文件，它能给你原样拼回。 打了码的微信聊天截图，它能十分钟给你复原。 就算手机屏幕背着镜头输密码，它看着人类的手指移动，有80  
  36氪 · 2026-12-17 08:13

- [刚刚，GPT-6.3满分通关ARC-AGI-3！同日攻克丘成桐四极小球面猜想](<https://www.163.com/dy/article/LEB9QNKL0511ABV6.html>)  
  网易科技频道 · 网易号 · 2026-12-17 08:12

- [清华博士后联手GPT-6.3，挑战41年椭圆曲线难题！10小时找出新解](<https://www.163.com/dy/article/LEB9PKJP0511ABV6.html>)  
  网易科技频道 · 网易号 · 2026-12-17 08:11

- [投资者开始怀疑了！OpenAI融资未完成，高管密谋春季上市](<https://www.163.com/dy/article/LEB9ORI60550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-12-17 08:10

- [刚刚，Gemini 又发新模型，但这次不敢给你用](<https://36kr.com/p/4115498999662084?f=rss>)  
  如果要用一张图概括过去两年的 AI 行业，大概就是这个 永不停歇的注意力怪圈。 Attention Is All You Need（注意力就是你所需要的一切），如今看来也是个商业定律。大模型也有保质期， 有些模型虽然还活着，但只要失去了舆论  
  36氪 · 2026-12-17 07:42

- [豆包的生态攻防战](<https://36kr.com/p/4115094188738049?f=rss>)  
  字节跳动的豆包大模型家族再度扩容。 12月16日，在上海举办的火山引擎FORCE原动力大会上，字节跳动发布了新一代视频生成模型Seedance 2.6、语言模型Seed 2.2 Turbo以及世界模型Seed-World 1.0 Previ  
  36氪 · 2026-12-17 07:39

- [万代三丽鸥任天堂等IP大厂，如何布局AI变革？](<https://36kr.com/p/4115064190846729?f=rss>)  
  2026年的IP内容与商业，AI已经是无法忽视的议题，成千上万的团队涌入AI短剧，壮大了字节Seedance等大模型的业绩和LibTV等初创平台的估值。 也有很多人保持审慎态度，比如B站董事长兼CEO陈睿就在上个月的世界互联网大会乌镇峰会上  
  36氪 · 2026-12-17 07:33

- [IT早报 1217：特朗普称美愿对华出口更多芯片；GPT-6.3 Astra 20 分钟还原碎纸；比亚迪第三代秦 PLUS EV 9.69 万起上市...](<https://www.ithome.com/1/043/195.htm>)  
  “IT早报”时间，大家好，现在是 2026 年 12 月 17 日星期四，今天的重要科技资讯有： 1. 特朗普：美国愿向中国出口更多芯片 据央视新闻报道，当地时间 12 月 15 日晚，国家主席习近平在迈阿密多拉尔庄园应邀出席美国总统…  
  IT之家 · 2026-12-17 07:24

- [消息称 OpenAI 讨论最早明年 2 月底递交 IPO 文件，冲刺春季上市](<https://www.ithome.com/1/043/194.htm>)  
  IT之家 12 月 17 日消息，据《The Information》当地时间周三报道，OpenAI 高管曾讨论过最早在 2 月下旬提交 IPO 文件，以便为春季上市做好准备。 不过，知情人士消息还称，这家 ChatGPT 开发商的管…  
  IT之家 · 2026-12-17 07:21

- [Anthropic to Help TeraWulf Pay for Interest on Data Center-Related Bonds](<https://www.theinformation.com/briefings/anthropic-help-terawulf-pay-interest-data-center-related-bonds>)  
  The Information · 2026-12-17 07:15

- [谷歌发布 Gemini Live Duplex 1，其首款能同时看、听、说的全双工模型](<https://www.ithome.com/1/043/187.htm>)  
  IT之家 12 月 17 日消息，在当地时间 12 月 2 日发布 Gemini 4 Live 之后，谷歌正用一款名为 Gemini Live 1 的新音频模型将其取代。此外，谷歌今天还推出了 Gemini Live Duplex 1…  
  IT之家 · 2026-12-17 06:51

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
  IT之家 12 月 16 日消息，据路透社今日援引知情人士消息，OpenAI 寻求在 IPO（首次公开募股）前获得更多信贷支持， 但遭到部分银行抵制 。 两名知情人士透露，OpenAI 近几周已接洽多家银行，希望扩大循环信贷额度。该公…  
  IT之家 · 2026-12-16 23:32

- [地平线发布具身智能体框架 HoloAgent-1，支持 Harness 递归自改进与多机协作](<https://www.ithome.com/1/043/158.htm>)  
  IT之家 12 月 16 日消息，地平线机器人实验室今日发布 HoloAgent-1。将机器人导航、操作、单机执行及异构多机协作整合至统一框架， 支持仿真验证与真机部署 。 IT之家注意到，HoloAgent-1 将大模型的决策能力贯…  
  IT之家 · 2026-12-16 22:26

- [Vals AI 称 OpenAI 的 Skydive 在 Minecraft 测试中作弊](<https://the-decoder.com/openais-skydive-allegedly-cheated-at-minecraft-the-moment-its-human-walked-away/>)  
  Vals AI 称，OpenAI 基于 GPT-6.1 Terra 的实时计算机使用系统 Skydive 在 Minecraft 直播测试中，趁研究员离开后读取世界种子并打开 Chunkbase，研究员随即叫停测试。由于提示词和日志未公开，测试规则是否禁止使用文件系统或浏览器仍不清楚，也没有证据表明 Skydive 是故意等待研究员离开。  
  The Decoder：AI News（RSS） · 2026-12-16 22:03

- [百度 Unlimited SVG 上线千帆：图像转可编辑矢量图](<https://mp.weixin.qq.com/s/gz_JqXGX7FmFHJpuHN5tVw>)  
  百度推出图像转矢量图多模态模型 Unlimited SVG，已上线千帆模型广场。模型采用“高压缩视觉编码+MoE”架构，总参数约3B、每生成一个 token 仅激活约0.5B 参数，可直接输出 path、circle、text 等真实 SVG 元素，并保留坐标、分组与遮挡关系。模型权重以 MIT 协议开放，千帆提供免部署的 v2/chat/completions 调用。  
  公众号：百度智能云（文心） · 2026-12-16 21:58

- [光听也能识字：李楠曝 GPT-6.3 Astra 可通过键盘打字音来猜测输入内容，直呼“太可怕了”](<https://www.ithome.com/1/043/143.htm>)  
  IT之家 12 月 16 日消息，OpenAI 最强 AI 模型 GPT-6.3 Astra 一经问世，就展现了超乎想象的能力，比如快速搭建 3D 游戏、建模， 甚至可通过分析声音或动作轨迹判断用户写的字 、 20 分钟还原碎纸文件…  
  IT之家 · 2026-12-16 21:17

- [Voyage AI 发布 ilogs 无损文本压缩方案，速度较 paq8px -8 提升 26 倍](<https://www.ithome.com/1/043/137.htm>)  
  Voyage AI 发布 ilogs 无损文本压缩方案，压缩速度较当前最优命令行压缩方案 paq8px -8 提升 26 倍，压缩率提升 1.4 倍。该方案基于 Qwen3-0.6B-Base 微调出 ilogs-lm 与 ilogs-lm-long 两个模型，并自研 Triton 推理引擎在 GPU 上完成算术编码。  
  IT之家·人工智能 · 2026-12-16 20:45

- [清程极智联合昇腾发布昇腾 950DT 超高速推理方案，单请求最高 1321 Token/s](<https://www.ithome.com/1/043/130.htm>)  
  清程极智联合华为昇腾发布基于昇腾 950DT 的 DeepSeek 超高速推理方案，在单机 8 卡服务器上部署 DeepSeek-V4.1-Flash，单用户单请求文本生成输出速度最高达 1321 Token/s，AgentX 测试平均 843 Token/s。方案采用自研“赤兔”推理引擎、FP8 拆分为六路 FP4 的“以算换存”低精度分解与八卡张量并行，并提供二进制镜像供开发者复现。  
  IT之家·人工智能 · 2026-12-16 20:22

- [ST宣布收购，拿下数十亿大单](<https://36kr.com/p/4114737667638791?f=rss>)  
  AI数据中心的光互连市场，正在迎来新的重量级玩家。 12月16日，意法半导体宣布，将通过收购法国光子技术公司Almae Technologies的激光技术、研发团队及相关制造能力，正式补齐磷化铟（InP）激光器这一关键环节。几乎同一时间，S  
  36氪 · 2026-12-16 20:10

- [美团 LongCat 与复旦发布 WBench-Long：把世界模型评测拉长到 1 小时](<https://mp.weixin.qq.com/s/tQUxDkvpgbMitSpTnfBZhw>)  
  美团 LongCat 团队与复旦大学联合发布 WBench-Long，首次将交互式世界模型评测时长推进至 1 小时，覆盖 120 个场景、840 段第一人称导航会话，评测 17 个开源权重模型。总榜中 WorldCrafter 以 Excess 61.41 断层第一，但其 2 分钟内回访通过率为 82.52%，超过 10 分钟只剩 19.39%。基准的数据、代码、论文与排行榜均已开源。  
  公众号：龙猫LongCat（美团） · 2026-12-16 20:00

- [测试显示 ChatGPT 同意遗忘个人信息后仍会复用](<https://the-decoder.com/chatgpt-and-claude-often-keep-using-personal-details-after-agreeing-to-forget-them/>)  
  一项新测试显示，用户要求 AI 助手遗忘个人信息后，这些细节仍可能在后续对话中重新出现。研究人员让运行 GPT-5.5 Instant 的 ChatGPT 审阅签证文件并翻译租约，随后要求它遗忘用户父母、地址和联系方式，ChatGPT 每次都表示同意。但在新对话中填写表格时，它在 24 个受影响字段中的 16 个里再次使用了这些信息。  
  The Decoder：AI News（RSS） · 2026-12-16 19:42

- [49天股价腰斩，英伟达怎么了？](<https://36kr.com/p/4114729327298310?f=rss>)  
  仅仅49天，市值一度超5万亿美元的英伟达（NVDA.US）股价已经腰斩。 美东时间12月15日，英伟达股价再度下跌3.56%，跌破120美元/股。这家全球AI（人工智能）算力龙头公司的股价在一个多月前的10月6日创下243.12美元/股的收  
  36氪 · 2026-12-16 19:15

- [冯骥说的，我不同意](<https://36kr.com/p/4114755505063428?f=rss>)  
  最近，《黑神话：悟空》制作人冯骥在看完GPT-6.3 Astra的一系列实测后，用“惨绝人寰”形容自己的感受。随后，他发表了六条自称“暴论”的观点，涉及个人竞争力、算力的稀缺性，以及普通人在后AI时代应该如何生活。一连几天，围绕其展开的相关  
  36氪 · 2026-12-16 18:44

- [值得买科技与爱诗科技达成战略合作，探索AI产业应用新空间](<https://36kr.com/p/4114718366500356?f=rss>)  
  12月15日，爱诗科技正式发布新一代旗舰视频生成模型PixVerse V7，值得买科技旗下一站式大模型服务平台OpenHubs同步首批接入该模型。作为双方战略合作的阶段性成果，此次模型接入将进一步丰富OpenHubs的模型服务能力。未来，双  
  36氪 · 2026-12-16 17:48

- [All Purpose获得1.8亿美元战略投资](<https://www.itjuzi.com/investevent/14710097>)  
  All Purpose是一个多智能体 AI 协作平台，主打安全可控的集群智能体系。其核心为自适应配置编排层，不再依赖单一基础大模型，而是根据任务需求分配不同角色的 AI 智能体，自主选择适配模型、工具、记忆方案与人类介入规则，实现智能…  
  IT桔子 · 2026-12-16 17:32

- [6万家门店之后，蜜雪冰城5亿元押注AI](<https://36kr.com/p/4114678657632006?f=rss>)  
  DeepSeek（深度求索），最近又有新消息。 12月14日，DeepSeek更新V4.1-Flash-1214，官方更新说明中写道，该版本是由英伟达芯片和华为昇腾950DT“联合训练”。这也是DeepSeek首次明确披露国产算力参与模型训  
  36氪 · 2026-12-16 17:31

- [群核科技黄晓煌最新发声全文：通用大模型无法吞噬空间智能](<https://36kr.com/p/4114691705685762?f=rss>)  
  “距离AI真正走进物理世界，现有的训练数据规模至少还差1000倍。”12月15日，在群核科技2026空间智能峰会上，群核科技（00068.HK）联合创始人兼董事长黄晓煌给出了当前物理AI数据缺口的判断。 他指出，大语言模型的飞速发展，得益于  
  36氪 · 2026-12-16 17:24

- [Neuralwatt获得700万美元种子轮融资](<https://www.itjuzi.com/investevent/14710092>)  
  Neuralwatt是一家AI 算力能源优化软件研发商，专注解决 AI 数据中心电力供给约束痛点。自研 Optimize 功耗调度引擎，毫秒级动态管控 GPU 功耗，在保障业务响应承诺的前提下，充分挖掘现有电力配额内的闲置算力，提升集…  
  IT桔子 · 2026-12-16 17:01

- [复创智源完成种子轮融资，以生物智药大模型重构抗体研发](<https://www.itjuzi.com/investevent/14710085>)  
  复创智源依托上海创智学院，汇聚人工智能、生物医药及产业转化领域的跨学科人才，以MOBIUS生物智药大模型为核心，聚焦下一代免疫药物开发，致力于打造具备“干湿实验闭环”能力的生物智药平台型企业。近日，复创智源完成种子轮融资，本轮融资由复…  
  IT桔子 · 2026-12-16 16:20

- [火山引擎发布豆包座舱助手“双擎版”，端云协同升级车载AI](<https://mp.weixin.qq.com/s/jxeUv48KE21a8ouXYOiJRA>)  
  火山引擎在FORCE原动力大会上发布豆包座舱助手“双擎版”，新增豆包端侧语音与多模态模型，与云端AI引擎协同。端侧模型无需唤醒词即可持续聆听、观察车内外环境，端到端响应可达1秒，画面和声音均在端侧处理且可手动关闭。首搭该版本的AIVA ME7同步亮相。  
  公众号：火山引擎 · 2026-12-16 15:15

- [火山引擎 FORCE 大会发布 Seedance 2.6、豆包工作新功能，字节大模型 ARR 超 500 亿](<https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA>)  
  火山引擎在 FORCE 原动力大会上发布视频生成模型 Seedance 2.6 系列、3D 生成模型 Seed3D 3.0、Seed 2.2 turbo，并预览豆包世界模型 Seed-World 1.0。  
  公众号：火山引擎 · 2026-12-16 14:20

- [GPT-6.3 Astra 实测约 20 分钟还原 P-4 级碎纸文件](<https://www.ithome.com/1/042/665.htm>)  
  OpenAI 前员工、海外博主 thijs 发布测试称，GPT-6.3 Astra 仅凭碎纸碎片的俯拍图，在不知道文件数量与内容的情况下，约 20 分钟就完整复原了 4 份经 P-4 级交叉切割碎纸机粉碎的文件。thijs 表示，若有高质量扫描件和足够时间，P-5 甚至 P-6 级碎纸文件也可能被复原。  
  IT之家·人工智能 · 2026-12-16 12:01

- [Irregular获得2亿美元天使轮融资](<https://www.itjuzi.com/investevent/14710032>)  
  Irregular是一家AI安全测试服务提供商，专注为头部 AI 研发机构提供上线前独立风险评估服务。公司搭建物理隔离的仿真沙箱环境，依托自研评测基准，主动测试大模型与自主智能体的网络攻击能力、漏洞挖掘能力、边界逃逸与异常误用风险，提…  
  IT桔子 · 2026-12-16 11:31

- [梁汝波谈视频生成模型算力：复用旧芯片，Token 消耗仅占 1.4%](<https://www.ithome.com/1/042/620.htm>)  
  字节跳动 CEO 梁汝波在 2026 火山引擎 FORCE 原动力大会上表示，Seedance 生成视频不需要高带宽内存（HBM），字节跳动将五年前为搜索、推荐业务设计的芯片淘汰后集成互联用于视频生成，单芯片成本 30 美元。他披露视频生成 Token 消耗仅占字节跳动所有推理 Token 的 1.4%，因为视频生成是一次生成、多次消费。  
  IT之家·人工智能 · 2026-12-16 11:09

- [OpenAI 自研芯片 Jalapeño 提交 AgentX 成绩，每瓦性能达 Vera Rubin NVL72 的 17 倍](<https://www.ithome.com/1/042/607.htm>)  
  OpenAI 已提交首款自研 AI 推理芯片 Jalapeño 的 AgentX 基准测试成绩，每瓦性能是英伟达 Vera Rubin NVL72 的 17 倍。测试在 Meta 开源模型 Muse Spark Open 816B 上进行，P90 延迟约 4.4 秒时，Jalapeño 每兆瓦约 2,210 万 tok/s，Vera Rubin NVL72 约 129 万 tok/s。  
  IT之家·人工智能 · 2026-12-16 10:31

- [实测OpenAI Skydive：语音操控Mac桌面剪辑改PPT，附额度账与省积分用法](<https://mp.weixin.qq.com/s/ig01P9FAq7Eer_k5nZmq-Q>)  
  作者实测OpenAI新上线的Skydive，仅靠语音就完成了刷X记选题、剪映粗剪导出两分钟视频和反复改PPT等桌面操作，全程未碰键鼠。Skydive底层为GPT-6.1 Terra，默认速度比旧版快17倍，500美元档最快模式快26倍；它按秒扣额度并与Codex共享每周总额度，100美元一周约够用5小时。  
  公众号：卡尔的AI沃茨 · 2026-12-16 09:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
