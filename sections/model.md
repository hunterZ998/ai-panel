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

## 相关资讯 · 113 条

- [Edge AI Daily 早报（12月13日）](<https://www.tmtpost.com/8238468.html>)  
  OpenAI发布GPT-6.3 Astra，强化编程与音视频理解、引入持续模式，竞争从单轮回答转向任务交付、成本与权限安全，并同步重置付费用户额度、API价格不变。Google暂停与数据标注商Mercor合作，AI数据供应链被推入地缘…  
  钛媒体 · 2026-12-13 09:12

- [OpenAI 详解 Codex 持续模式：GPT-6.3 Astra 可自主执行多步骤任务](<https://www.ithome.com/1/041/080.htm>)  
  IT之家 12 月 13 日消息，OpenAI 解释了 Codex 的“持续模式”（Persistent Mode）是如何设计来处理多步骤任务的，而无需在每一步都等待新的提示词。 “持续模式”随最新的 Astra 6.3 模型一同推出…  
  IT之家 · 2026-12-13 08:22

- [中国银河证券：2027年AI产业主线转向推理算力 高速互联与端侧AI迎放量机遇](<https://www.163.com/dy/article/LE10C4NV05198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-13 08:14

- [美国得州三分之二拟建数据中心暂无客户，“幽灵”AI项目或推高居民电价](<https://www.163.com/dy/article/LE0UE5FI0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-13 07:40

- [美国得州三分之二拟建数据中心暂无客户，“幽灵”AI 项目或推高居民电价](<https://www.ithome.com/1/041/068.htm>)  
  IT之家 12 月 13 日消息，美国得克萨斯州的一个监管机构发现，在申请接入电网的 429 个数据中心中，有 286 个尚未找到客户，占申请总数的三分之二（67%）。 负责管理该州电网的独立运营商 —— 得州电力可靠性委员会（ERC…  
  IT之家 · 2026-12-13 07:25

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [OpenAI 详解 Codex Persistent Mode：让 GPT-6.3 Astra 无需反复提示持续工作](<https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/>)  
  OpenAI 详解随 Astra 6.3 模型推出的 Codex Persistent Mode，该模式让 Codex 围绕目标自行持续迭代，不必每一步都等待新提示。  
  The Decoder：AI News（RSS） · 2026-12-13 02:41

- [LangChain 如何用 LangSmith 把 Robin 智能体单线程成本降 42%](<https://www.langchain.com/blog/second-frontier-of-intelligence>)  
  LangChain 复盘了用 LangSmith 为内部通用智能体 Robin 做模型路由的实践：按每条线程首条消息判断任务是否开放，开放任务交给 Claude Opus 5.5，明确任务交给 GPT-6.1 Sol。  
  LangChain：Blog（RSS） · 2026-12-13 02:30

- [OpenAI 11月营收目标大面积未达成，增长明显放缓](<https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/>)  
  据《华尔街日报》报道，OpenAI 11月多数营收目标未达成，企业产品销售额差 42%，企业客户销售环比仅增 1%，消费者业务增 6%，年化营收约 500 亿美元。放缓可能原因是年内降价和 GPT 6.2 反响平平，公司希望刚发布的 6.3 Astra 能扭转局面。  
  TechCrunch：AI（RSS） · 2026-12-13 01:27

- [OpenAI公布ChatGPT单次查询能耗与用水数据，被指回避数据中心真实影响](<https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures>)  
  OpenAI本周发布技术报告和博客，称单次ChatGPT查询中位耗电0.33瓦时、用水0.002毫升，平均耗电2.9瓦时、碳排放1.5克CO₂当量。报告承认这些数字只衡量单次查询，不含模型训练、芯片制造和数据中心建设，也未反映对社区的具体影响。OpenAI表示因租用算力而缺乏社区层面数据，未来自建数据中心将披露用水用电信息。  
  The Verge：AI（RSS） · 2026-12-13 01:24

- [消息称特斯拉 20 万美元年薪挖角三星工程师，底薪高出近 70%](<https://www.ithome.com/1/041/045.htm>)  
  IT之家 12 月 12 日消息，据韩媒《每日经济新闻》12 月 10 日报道，三星电子美国得州奥斯汀、泰勒工厂正面临资深工程师流失，特斯拉、台积电及多家 AI 数据中心运营商正在高薪挖角。 报道称，一名拥有 5 年工作经验的三星工程…  
  IT之家 · 2026-12-12 21:38

- [华为张熙伟：明年国内大模型加速迈向 10T 级规模，昇腾会进一步提升软件生态易用性、支撑下一代模型预训练](<https://www.ithome.com/1/041/040.htm>)  
  IT之家 12 月 12 日现场消息，以“AI 新时代共建新生态”为主题的 2026 昇腾开源软件大会，今日在北京中关村国际创新中心举办。 大会现场，华为副总裁、计算产品线总裁张熙伟发表致辞。他表示，AI 产业的发展充满想象和机遇，向…  
  IT之家 · 2026-12-12 20:51

- [Ai2 发布 Molmo 3：4B 与 8B 开源视觉模型支持 3D 空间理解](<https://the-decoder.com/molmo-3-brings-open-source-3d-spatial-understanding-to-compact-vision-models/>)  
  Allen Institute for AI（Ai2）发布 Molmo 3，提供 4B 和 8B 两个版本，可估计以米为单位的距离、判断表面朝向并跨视角匹配同一位置点。据 Ai2 技术报告，其单点距离估计有 83% 接近真值，高于 Gemini 4 Argon 的 62%。权重与训练数据已上传 Hugging Face，代码在 GitHub，8B 版本可在 Ai2 Playground 试用。  
  The Decoder：AI News（RSS） · 2026-12-12 20:41

- [美国与中国 LLM 如何互相借鉴架构设计](<https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on>)  
  Sebastian Raschka 撰文梳理美国与中国实验室在 LLM 架构组件上的相互影响，并给出更新后的架构思路时间线。文章以 RoPE 为例：RoFormer 论文提出该设计后，LLaMA 明确致谢并采用，成为首个中国到美国的架构借鉴箭头。作者称图中实线表示后续团队明确引用或记录使用该组件，虚线表示无法确认直接关联。  
  Ahead of AI（RSS） · 2026-12-12 20:21

- [OpenAI 11 月几乎全部季度目标未达成，仍瞄准 2027 上半年 IPO](<https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/>)  
  据《华尔街日报》数据，OpenAI 11 月几乎全部季度目标未达成，企业业务缺口达 42%，总营收环比仅增长 3%。  
  The Decoder：AI News（RSS） · 2026-12-12 19:01

- [想不起扔在哪的机械硬盘，还有大批人在狂买](<https://www.tmtpost.com/8238141.html>)  
  消费设备转向固态盘，数据中心却仍在为备份、媒体素材和AI训练数据扩充大容量近线盘。2027年需求能否延续，要看长期留存数据和云厂商订单；换更大硬盘还须兼顾读写性能、系统验证与供货节奏。  
  钛媒体 · 2026-12-12 17:55

- [ACE Music v1 Flash 开源：8GB 显存可跑，最长生成 10 分钟歌曲](<https://www.ithome.com/1/040/982.htm>)  
  ACE Music 开源音乐生成模型 ACE Music v1 Flash，这是 ACE Music v1 专为本地推理训练的版本，以 Qwen3.5 2B 为基础改造成循环 Transformer。  
  IT之家·人工智能 · 2026-12-12 17:16

- [OpenAI 高管演示 GPT-6.3 Astra 可按时间要求调整回答节奏](<https://www.ithome.com/1/040/972.htm>)  
  OpenAI 核心产品与平台负责人 Thibault Sottiaux 表示，GPT-6.3 Astra 能较好响应用户的时间限制，可用“两分钟内要答案”或“可花 20 分钟、更看重质量”等指令调整响应节奏和输出质量。  
  IT之家·人工智能 · 2026-12-12 16:32

- [视频宛如实拍，成本狂降9成，GPT-6.3把Claude摁地上摩擦](<https://www.tmtpost.com/8238012.html>)  
  派出子Agent骗过自己，GPT-6.3渲染出的视频已经分不清真假了。  
  钛媒体 · 2026-12-12 14:48

- [月之暗面 Kimi 与华为昇腾完成 K3.1 Pro 超节点训推适配](<https://www.ithome.com/1/040/929.htm>)  
  月之暗面 Kimi 与华为昇腾合作，完成 K3.1 Pro 大模型的超节点训推适配与协同优化，包括 0 Day 推理适配和 128 卡昇腾 Atlas 950 SuperPOD LORA 训练微调验证，打通训练、推理与系统优化完整链路。K3.1 Pro 是 K3.1 系列首个模型，拥有 2.8 万亿参数，原生支持视觉理解，具备百万 token 上下文窗口。  
  IT之家·人工智能 · 2026-12-12 14:40

- [OpenAI 发布 GPT-6.3 Astra，Plus 等套餐额度提升至 3 倍](<https://www.ithome.com/1/040/897.htm>)  
  OpenAI 发布 GPT-6.3 Astra，并完成 ChatGPT 与 Codex 的使用额度重置。ChatGPT Plus、Pro 和 Business 用户的 Astra 额度达到同档套餐下 GPT-6.2 Astra 的 3 倍，新模型即日起向 Plus、Pro、Business、Edu 和 Enterprise 用户开放，API 型号为 gpt-6.3-astra。  
  IT之家·人工智能 · 2026-12-12 13:30

- [OpenAI 发布 GPT-6.3 Astra：单任务成本大幅降低，新增 24 小时持久推理与原生音视频](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)  
  OpenAI 在成立 11 周年当天发布旗舰模型 GPT-6.3 Astra，定位为编码、专业工作和设计模型，面向 Plus、Pro、Business、Enterprise、Edu 及 API 开放。官方称其单任务成本显著低于前代，API 定价与 6.2 持平但速度提升约 25%，并新增最长 24 小时的持久推理模式以及原生音频、视频理解能力。第三方评测显示其在多项基准上接近或领先同期前沿模型，同时在成本效率、3D 渲染与设计任务上获得较多正面反馈。  
  Latent Space（RSS） · 2026-12-12 12:30

- [奥尔特曼：OpenAI 不再做“专才”AI 模型，押注“全能型”选手](<https://www.ithome.com/1/040/835.htm>)  
  在 GPT-6.3 Astra 发布后的记者会上，OpenAI CEO 萨姆·奥尔特曼明确公司未来路线：不再单独打造专用模型，而是聚焦能驾驭多种任务的通用 AI 模型。ChatGPT 和 Codex 项目负责人 Thibault Sottiaux 补充称，公司不再专注开发像 Codex 模型或 Sora 视频生成模型那样高度专业化的模型。  
  IT之家·人工智能 · 2026-12-12 10:31

- [OpenAI 发布 GPT-6.3 Astra，跑分表首次标注单任务成本](<https://www.ithome.com/1/040/832.htm>)  
  OpenAI 发布旗舰模型 GPT-6.3 Astra，首次在基准测试对比表中加入“每项任务的预估成本”，按模型最高工作量计算。其 API 定价与 GPT-6.2 Astra 一致，标准与快速模式速度均提升 25%；ChatGPT Plus、Pro、Business 用户的 Astra 额度为同档套餐下 GPT-6.2 Astra 的 3 倍。  
  IT之家·人工智能 · 2026-12-12 10:21

- [OpenAI 发布 GPT-6.3 Astra，奥尔特曼称 6.2 口碑不佳促 24 天火速迭代](<https://www.ithome.com/1/040/828.htm>)  
  OpenAI 发布新旗舰模型 GPT-6.3 Astra，在编码、视觉设计和协作能力上均有提升，并强化机械与电气工程、金融服务等领域表现。奥尔特曼在记者会上直言“大家对 6.2 有些不满”，称 6.2 口碑不佳是仅隔 24 天迭代的主因。GPT-6.3 Astra 是 OpenAI 首个能理解音频和用户电脑操作等多种上下文的模型，基准测试对比表首次加入每项任务的预估成本。  
  IT之家·人工智能 · 2026-12-12 10:06

- [Anthropic 联合创始人向近 2000 万美国儿童赠股，价值约 24 亿美元](<https://www.ithome.com/1/040/821.htm>)  
  Anthropic 联合创始人、首席算力官汤姆·布朗宣布与妻子捐出部分个人持有的 Anthropic 股票，受益者为 2022 至 2026 年出生的近 2000 万名美国儿童。按周五股价计算，这笔捐赠价值约 24 亿美元，约占其上市后所持约 2.41 亿股的 8%。赠股将通过“特朗普账户”发放，布朗称这只是捐赠的开始。  
  IT之家·人工智能 · 2026-12-12 09:30

- [刚刚，GPT-6.3 Astra 深夜掀桌！审美在线、额度爆涨，网友：该叫 GPT-7](<https://36kr.com/p/4108553687549700?f=rss>)  
  OpenAI 成立十一周年之际，新一代旗舰模型 GPT-6.3 Astra 刚刚正式发布。 新模型全面升级了编程、视觉设计和专业工作等方面的表现，同时还首次具备原生音视频理解能力，并引入 「持续模式」（Persistent Mode）， 允  
  36氪 · 2026-12-12 09:28

- [GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2](<https://36kr.com/p/4108533341095683?f=rss>)  
  鹭羽 发自 凹非寺量子位 \| 公众号 QbitAI 回应了，OpenAI对6.2翻车的回应来了—— 刚刚，OpenAI正式发布新一代旗舰模型 GPT-6.3 Astra ！ 官方号称迄今为止 最强的端到端任务模型 ，主打编程、视觉设计和专业  
  36氪 · 2026-12-12 09:14

- [9点1氪丨苹果推出托管式分期购iPhone机制，逾期未还款手机将受限；OpenAI或于2027年初IPO；B站因电诈问题被约谈](<https://36kr.com/p/4108550207473416?f=rss>)  
  今日热点导览 Anthropic CEO：黄仁勋、扎克伯格不懂AI Meta宣布推出“大脑感知解码器” 羽绒服抽检充绒量不足，知名户外品牌火柴棍被消协点名 山姆回应闲鱼150元开会员：无法进店不予负责 财政部拟于12月18日续发1100亿元  
  36氪 · 2026-12-12 09:13

- [OpenAI 首款消费级 AI 硬件推迟至 2027 年公布，奥尔特曼喊话媒体别跟进爆料](<https://www.ithome.com/1/040/814.htm>)  
  OpenAI 首款消费级 AI 硬件设备将推迟至 2027 年公布，该设备由 OpenAI 与前苹果设计师 Jony Ive 合作开发，原计划 2026 年亮相、2027 年年初发售。奥尔特曼在 GPT-6.3 Astra 记者会上未说明推迟原因，只恳请媒体不要报道泄露消息。报道称该设备可能是不带屏幕、外形酷似冰球的家用音箱，围绕智能助手 Dots 构建。  
  IT之家·人工智能 · 2026-12-12 08:55

- [消息称 OpenAI 今年 Q4 多个核心业务板块营收未达目标，企业产品销售额低于预期 42%](<https://www.ithome.com/1/040/813.htm>)  
  《华尔街日报》报道称，OpenAI 今年第四季度多个核心业务板块营收未达预期，企业产品销售额较目标低 42%，面向重要客户的销售额在 11 月大幅下滑。为扭转此前产品发布遇冷的局面，OpenAI 推出了新模型 GPT-6.3 Astra；公司仍在推进新一轮融资，但已下调融资目标和估值目标。  
  IT之家·人工智能 · 2026-12-12 08:49

- [OpenAI 加速推进上市：最快明年初敲钟，有望刷新 IPO 纪录](<https://www.ithome.com/1/040/808.htm>)  
  OpenAI 已私下向 IPO 行业人士表示，对 2027 年上半年完成上市持乐观态度，并力争最早在 2027 年初做好上市准备。其 CFO 萨拉·弗莱尔与总裁格雷格·布罗克曼此前曾公开提及公司可能于 2027 年启动上市。OpenAI 的募资规模和发行估值尚未敲定，若要赢得投资者认可，定价势必需高于近期融资时 1.25 万亿美元的估值。  
  IT之家·人工智能 · 2026-12-12 08:25

- [OpenAI 发布 GPT-6.3 Astra，实测原生音视频感知与24小时持续模式](<https://mp.weixin.qq.com/s/hyMTfYGVwqakF9zPK97Prg>)  
  OpenAI 发布 GPT-6.3 Astra，已在 ChatGPT、Codex 和 API 全面推送，上下文窗口105万 Token，价格不变，订阅可用量提升至上一代3倍，生成速度提升25%。  
  公众号：数字生命卡兹克 · 2026-12-12 08:02

- [OpenAI 发布 GPT-6.3 Astra：速度提升 25%，首次支持原生音频与视频理解](<https://www.ithome.com/1/040/785.htm>)  
  OpenAI 发布旗舰模型 GPT-6.3 Astra，即日起在 ChatGPT、Codex 中向 Plus、Pro、Business、Edu 和 Enterprise 用户逐步推出，API 名为 gpt-6.3-astra，价格与 GPT-6.2 Astra 持平，输入每百万 Token 8 美元、输出 40 美元。  
  IT之家·人工智能 · 2026-12-12 06:47

- [OpenAI 发布 GPT-6.3 Astra，Simon Willison 评测基准、成本与多模态能力](<https://simonwillison.net/2026/Dec/11/gpt-63-astra/>)  
  Simon Willison 评述 OpenAI 新旗舰模型 GPT-6.3 Astra：Terminal-Bench 4.1 得分高于 Gemini 4 Neon 和 Claude Fable 5.2，每任务成本约为 Fable 的十分之一。  
  Simon Willison 博客 · 2026-12-12 06:30

- [GPT-6.3 Astra](<https://www.producthunt.com/products/openai>)  
  OpenAI's new flagship that sees, hears and works for hours  
  Product Hunt · English · 2026-12-12 05:25

- [OpenAI 发布 GPT-6.3 Astra：直接处理音视频并新增可运行超一天的 persistent 模式](<https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/>)  
  OpenAI 发布 GPT-6.3 Astra，直接以 token 方式处理音频和视频，并推出可在 Codex 和 Responses API 中独立工作数小时甚至超过一天的 persistent 模式。  
  The Decoder：AI News（RSS） · 2026-12-12 04:45

- [OpenAI Releases New GPT-6.3 Astra AI Model Amid Year-End Revenue Push](<https://www.wsj.com/tech/ai/openai-releases-new-gpt-6-3-astra-ai-model-amid-year-end-revenue-push-02b055e9?mod=rss_Technology>)  
  The Wall Street Journal · 2026-12-12 04:20

- [Why taxing AI energy use could gain steam](<https://www.axios.com/2026/12/11/taxing-ai-energy-gain-steam>)  
  Keep an eye on whether a tax on big data centers' energy use gets traction in the next Congress' AI legislative frenz…  
  Axios · 2026-12-11 21:44

- [全球芯片涨价潮再起，AI正在改写半导体价格体系](<https://36kr.com/p/4107580832519812?f=rss>)  
  全球半导体产业迎来新一轮涨价潮。 近日，PI、Semtech、Altera等多家国际半导体厂商陆续发出涨价函。进入2026年第四季度以来，涨价范围已从存储芯片、处理器延伸至模拟芯片、电源管理芯片、被动元件及覆铜板等领域。 当AI算力建设进入  
  36氪 · 2026-12-11 18:20

- [Lucidean获得4400万美元A轮融资](<https://www.itjuzi.com/investevent/14709797>)  
  Lucidean是一家AI网络光互联技术研发商，其 CohZero 平台在保留 IMDD 简单性与低功耗包络的同时，提供相干级链路预算，让超大规模数据中心无需改造现有网络即可提升传输距离与速率。近日，Lucidean获得4400万美元…  
  IT桔子 · 2026-12-11 18:14

- [驭算智能完成数千万元Pre-A轮融资，押注世界模型AI Infra](<https://www.pedaily.cn/first/200050.shtml>)  
  上海国创驭算人工智能科技有限公司12月11日完成数千万元Pre-A轮融资，获风险投资、产业资本与政府资金支持，所募资金将全部用于世界模型AI Infra 方向的研发及市场投入，覆盖世界模型运行优化核心技术、异构算力调度、模型与芯片适配…  
  投资界 · 2026-12-11 16:14

- [Thinking Machines Lab 开源 Inkling 2 Mini Base 基础模型](<https://thinkingmachines.ai/news/inkling-2-mini-base/>)  
  Thinking Machines Lab 发布 Inkling 2 Mini Base，即 Inkling 2 Mini 后训练之前的预训练基础检查点，权重以 Apache 2.0 许可在 Hugging Face 开放，也可在 Tinker 上采样或做 LoRA 微调。  
  Thinking Machines Lab：News（网页） · 2026-12-11 15:00

- [Vercel, Plaid Take IPO Steps; Anthropic’s ‘Culture-Fit’ M&amp;A Process](<https://www.theinformation.com/articles/vercel-plaid-take-ipo-steps-anthropics-culture-fit-m-a-process>)  
  The Information · 2026-12-11 08:40

- [王兴兴：具身智能“GPT时刻”接近临界点](<https://www.pedaily.cn/first/199921.shtml>)  
  据每日经济新闻，在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示，具身智能机器人的“GPT时刻”基本已接近临界点，最直接的证据是什么？大家可以关注海外头部的几家大模型公司——他们在机器人相关领域大规…  
  投资界 · 2026-12-11 08:30

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
