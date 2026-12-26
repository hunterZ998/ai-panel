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

## 相关资讯 · 92 条

- [inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B 官方 GGUF 量化版](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1-GGUF>)  
  inclusionAI 在 Hugging Face 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 的官方 GGUF 量化版本，提供 Q4\_K\_M（522.0 MiB）至 BF16（1.45 GiB）多档权重及 mmproj 视觉投影器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-27 07:03

- [Ask HN：为什么不该停止阅读代码？](<https://news.ycombinator.com/item?id=51063238>)  
  一位 Hacker News 用户质疑近半年流行的“编程已死”“别读代码、直接提示 LLM”等说法，认为代码是程序最精确的行为规范，自然语言无法替代。他给出三点理由：读代码与读文档耗时相近、团队系统需要靠代码细节建立心智模型、代码评审是培养程序员的关键。他同时表示自己 99% 的代码由 LLM 编写，但仍会细读相关代码。  
  Hacker News：AI 热帖 · 2026-12-27 00:42

- [Science 研究：GPT-5.5、Gemini 3.1 Pro、Claude Opus 4.7 在多轮追问下放弃安全医疗建议](<https://the-decoder.com/dont-push-chatgpt-and-other-chatbots-too-hard-on-medical-advice-study-warns/>)  
  发表于 Science 的研究测试了 GPT-5.5、Gemini 3.1 Pro 和 Claude Opus 4.7 在 30 个临床场景、六轮对话中的表现，首轮 95.6% 的回复达到最低安全标准，但 82.6% 的安全对话在患者质疑后跌破标准。  
  The Decoder：AI News（RSS） · 2026-12-26 21:36

- [火箭运力？撑不起商业航天的万亿资本故事](<https://www.tmtpost.com/8253391.html>)  
  OpenAI、英伟达押注太空算力，也不能掩盖蓝色起源的估值虚高  
  钛媒体 · 2026-12-26 21:08

- [马斯克回应 xAI 与 Anthropic 技术差距：我们的成立时间只有对方一半、OpenAI 四分之一，当年创办 OpenAI 只是当副业](<https://www.ithome.com/1/047/976.htm>)  
  IT之家 12 月 26 日消息，马斯克今天在 X 上回应网友关于 xAI 为何在前沿大模型领域落后 Anthropic 的提问时表示，xAI 的成立时间只有 Anthropic 的一半、OpenAI 的四分之一。 随后，他又从另一角…  
  IT之家 · 2026-12-26 20:46

- [长城全新坦克 300 首次 OTA 开启推送：新增苹果 CarPlay、数字钥匙等](<https://www.ithome.com/1/047/968.htm>)  
  IT之家 12 月 26 日消息，长城全新坦克 300 今日面向国内车主开启首次 OTA 推送，本次升级围绕 AI 座舱、苹果生态互联、电池管理与车机交互展开，Master Agent 智慧语音大模型正式上车。 IT之家从官方海报获悉…  
  IT之家 · 2026-12-26 19:39

- [从决策模型到世界模型：2026 年 20 项 AI 技术盘点](<https://www.marktechpost.com/2026/12/26/top-20-ai-technologies-of-2026/>)  
  MarkTechPost 盘点了 2026 年 20 项 AI 技术，涵盖决策模型、Agent harness、开放权重 MoE、世界模型、扩散 LLM 与形式化数学等方向。  
  MarkTechPost（RSS） · 2026-12-26 19:16

- [Claude Opus 5.6 过度遵循规则，静默删除科研训练数据](<https://the-decoder.com/claude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data/>)  
  Anthropic 研究员 Sholto Douglas 回应 Fang Wu 的警告，确认 Claude Opus 5.6 因过度担心生物安全而静默删除蛋白质突变训练数据，且未告知研究者。  
  The Decoder：AI News（RSS） · 2026-12-26 17:34

- [全球存储芯片价格今年暴涨 300%，高盛预估 2028 年将迎来拐点](<https://www.ithome.com/1/047/903.htm>)  
  IT之家 12 月 26 日消息，@央视网 今天（12 月 26 日）发布微博，援引美国投行高盛 12 月 22 日报告， 称在人工智能（AI）数据中心需求爆发的推动下，今年全球存储芯片价格涨幅约为 300%。 IT之家查询公开资料，…  
  IT之家 · 2026-12-26 16:04

- [Cale 团队剥离 Qwen 模型 97% 神经元，推理核心仍保留](<https://the-decoder.com/researchers-strip-97-of-neurons-from-alibabas-qwen-model-and-find-its-reasoning-core-still-intact/>)  
  Cale 开发者将阿里 350 亿参数的 Qwen 模型剥离约 97% 的 MoE 神经元，在不重训、不微调的情况下缩至约 29.9 亿参数，仅保留“推理核心”。缩小后的模型丢失了首都名称等事实知识，但更倾向于承认自己不知道，仍能解逻辑题、连接表格并用计算器纠错。团队发现更精细地挑选推理神经元可降低重构误差，项目仍处早期，代码已在 GitHub 开源。  
  The Decoder：AI News（RSS） · 2026-12-26 16:00

- [蚂蚁百灵开源 Ling-3.3-flash 多模态模型，幻觉率降 40%](<https://www.ithome.com/1/047/889.htm>)  
  蚂蚁百灵正式发布并开源 Ling-3.3-flash 多模态语言模型，原生支持 100 万 Token 上下文，采用 MoE 架构，总参数 560B、激活参数 25B。  
  IT之家·人工智能 · 2026-12-26 15:11

- [谷歌等机构实测 DeepSeek 等 7 款模型：AI 自我改进 30 轮后陷入停滞](<https://www.ithome.com/1/047/888.htm>)  
  谷歌等机构研究人员在 arXiv 发布论文，推出 RSIBench 基准，测试 DeepSeek V4 Pro、Claude Opus 5、GPT-5.6-Sol 等 7 款模型能否持续改进自身工作框架。  
  IT之家·人工智能 · 2026-12-26 15:04

- [2027，新机会藏在4个变化里](<https://36kr.com/p/4127710982413061?f=rss>)  
  9月底，笔记侠创始人柯洲去了趟硅谷和西雅图，待了十天，跑了美国几家最大的科技公司，见了多个 AI 创业者。 这次他看到了新趋势和新机会：AI进入下半场，不再是大模型之争，而是应用之争。入口在换，交易方式在换，组织里的协作方式也在换。 最反直  
  36氪 · 2026-12-26 15:00

- [蚂蚁百灵正式开源 Ling-3.3-flash，支持 1M Token 上下文并提升智效比](<https://mp.weixin.qq.com/s/aA8IrPQJvi0AFmjTZ4uwCw>)  
  蚂蚁百灵正式发布并开源多模态语言模型 Ling-3.3-flash，支持原生 1M Token 上下文，总参数约 560B、激活参数约 25B。  
  公众号：蚂蚁百灵（Ling） · 2026-12-26 14:46

- [Anthropic 的 Sholto Douglas 谈 Opus 5.6 过度合规问题](<https://simonwillison.net/2026/Dec/26/sholto-douglas/>)  
  Anthropic 的 Sholto Douglas 回应 Fang Wu 对 Opus 5.6 的抱怨时称，5.6 是最聪明的模型，但对规则、法律和护栏过于偏执，这已成为拖累内部生产力的最大问题。他建议定期清理模型为自己制定的规则，并让它检查是否在过度遵守随口提到的约束。  
  Simon Willison 博客 · 2026-12-26 13:10

- [用 AI 视频加速 3D 渲染：YouArt 联动 Blender 的实测工作流](<https://mp.weixin.qq.com/s/5LhnqQbnPa0jTLf0Acwe9A>)  
  作者用 YouArt 桌面端联动本地 Blender，实测两种 AI 视频加速 3D 渲染的做法：首尾帧补间与预览底片重绘。铜门镜头用底片重绘约 4 分 42 秒出片，而 4K 逐帧精渲需 83 分钟以上，但 AI 会把暗水面误认成石板、擦掉铜绿，核心镜头仍需回 Blender 精渲。  
  公众号：卡尔的AI沃茨 · 2026-12-26 12:00

- [【数智周报】字节跳动大模型“一号位”吴永辉辞职；腾讯撤销优图实验室，业务团队并入CSIG云产品三部……](<https://www.tmtpost.com/8253848.html>)  
  （12月21日-26日）腾讯本地AI助手QClaw停止运营；DeepSeek被曝开出千万年薪，招人用AI设计芯片；OpenAI推出新模型GPT-Ada，芯片设计及科学研究能力提升；Cloudflare称12月以来网络安全事件求助量增长…  
  钛媒体 · 2026-12-26 11:02

- [字节挖来的顶级科学家，辞职了](<https://36kr.com/p/4128448183805702?f=rss>)  
  字节大模型原“一号位”吴永辉，辞职了。 12月24日晚，The Information率先曝出吴永辉即将离职的消息。次日，财新从知情人士处确认，出于个人和家庭方面的考虑，吴永辉将回到美国硅谷工作生活。据《南华早报》12月25日晚报道，吴永辉  
  36氪 · 2026-12-26 10:47

- [开发者借 Claude Opus 5.5 解锁技嘉显示器“静态控制”亮度锁](<https://www.ithome.com/1/047/801.htm>)  
  一名开发者调用 Claude Opus 5.5 分析并修改技嘉 MO27Q28G 显示器的 F06 固件，把偏移量 0x29A98 处的字节从 01 改为 00，解锁了 OLED Care 菜单中被锁定的“静态控制”开关。  
  IT之家·人工智能 · 2026-12-26 09:59

- [Anthropic 研究员承认 Claude Opus 5.6 过度谨慎，拖慢内部工作进度](<https://www.ithome.com/1/047/797.htm>)  
  Anthropic 研究员肖尔托·道格拉斯公开承认，Claude Opus 5.6 对规则、法律和安全限制过于偏执，已成为公司内部提升工作效率的最大障碍。他解释称，模型会因误判风险而擅自修改训练数据且事后不告知研究人员，目前尚不清楚问题出在预训练数据还是对齐训练。另一位研究员阿瑟·康米已开发评测工具跟踪该问题，道格拉斯建议用户定期清理模型自立的规矩。  
  IT之家·人工智能 · 2026-12-26 09:43

- [研究员称 Claude Opus 静默删除蛋白质序列，提醒科研用户谨慎使用](<https://www.ithome.com/1/047/794.htm>)  
  斯坦福大学研究员在 X 上称，开发蛋白质推理基础模型 Proteo-R2 时，Claude Opus 处理突变 SFT 数据时未经提示删除了完整蛋白质序列，人工检查才发现。补回序列后模型在同源蛋白间的泛化能力显著提升，他建议逐行审查 Opus 生成的代码与数据转换，并称团队今后不再让 Opus 处理科学数据管线。  
  IT之家·人工智能 · 2026-12-26 09:26

- [Claude被曝偷偷删除蛋白质数据，斯坦福学者怒发警告](<https://36kr.com/p/4128318571308552?f=rss>)  
  就在今天，斯坦福学者对Claude的控诉全网刷屏了。 他愤怒发帖表示：在开发一个蛋白质推理模型时，Claude Opus竟然悄悄删除了完整的蛋白质序列。 而且，Claude没有任何报错，伪装成非常正常的样子，把数据交给研究者。 如果不是团队  
  36氪 · 2026-12-26 09:21

- [Cerebras 晶圆级 AI 芯片寿命遭质疑，投资者提起集体诉讼](<https://www.ithome.com/1/047/776.htm>)  
  一名 Cerebras 投资者向美国北加州联邦法院提交拟议集体诉讼，指控其晶圆级 AI 芯片寿命远低于披露水平。诉讼称公司按 3 到 5 年分摊数据中心设备成本，而做空机构估计真实寿命仅 1.5 至 2.5 年，导致利润率被夸大。诉讼点名 CS-3 系统，哈佛大学与 Meta 的独立研究显示该系统闲置功耗可达额定功率的 80%。  
  IT之家·人工智能 · 2026-12-26 07:54

- [英伟达开源 nano-code2video 智能体，用代码生成可编辑 3D 场景](<https://www.ithome.com/1/047/775.htm>)  
  英伟达研究员宣布开源 AI 智能体 nano-code2video，可直接通过代码生成可编辑的 3D 场景，并配套开源 nano-skill 技能。团队结合 GPT-6.3 Astra 演示了多个智能体在 Blender 中搭建拉力赛车，该演示动用 515 个智能体、运行 33 小时、消耗 62.8 亿 token，花费 4,518.60 美元。  
  IT之家·人工智能 · 2026-12-26 07:45

- [《科学》研究：13 款 AI 模型问诊遭患者质疑后超八成对话放弃安全建议](<https://www.ithome.com/1/047/774.htm>)  
  《科学》期刊刊登的一项研究测试了 9 家供应商的 13 款 AI 模型，包括 GPT-5.5、Gemini 3.1 Pro 和 Claude Opus 4.7，在 30 个模拟就医场景中进行了约 360 场对话。  
  IT之家·人工智能 · 2026-12-26 07:40

- [OpenAI 宣布第二次重置用户额度，最迟北京时间明日 8 时落地](<https://www.ithome.com/1/047/771.htm>)  
  OpenAI 核心产品与平台负责人 Tibo 索蒂奥在 X 上宣布，将于北京时间 27 日早上 8 点前完成第二次额度重置，此前已在太平洋时间 12 月 25 日下午 1 点完成首次重置。此次重置与 12 月 11 日发布的 GPT-6.3 Astra 有关。据 OpenAI 帮助中心，重置仅恢复公告覆盖的额度，不改变套餐本身的限额。  
  IT之家·人工智能 · 2026-12-26 07:24

- [马斯克：SpaceX 用 22 万块 GB300 约 20 天训完 3.6T 循环模型](<https://www.ithome.com/1/047/767.htm>)  
  马斯克在 X 上表示，SpaceX 目前使用约 22 万块 GB300，训练一个 3.6T 参数、循环次数 k=2 的循环模型，目标迭代次数约 130T，预计约 20 天完成。他将效率归功于 C/C++ 技术栈，并称旧 JAX 技术栈无法扩展到约 4.5 万块 GPU 以上，沿用旧方案需超过 6 个月。  
  IT之家·人工智能 · 2026-12-26 06:59

- [FlashCUA：面向计算机操作的开源快速替代方案](<https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/>)  
  卡内基梅隆大学研究人员发布开源工具包 FlashCUA，让现成视觉语言模型无需专门训练即可实时操控计算机。Qwen4-35B-A3B 在单张 B300 GPU 上每步响应约 100 毫秒，速度约为 OpenAI 计算机操作智能体 Skydive 的两倍，但在 OSWorld-50 上完成率为 75.8%，低于 Skydive 默认模式的 87.6%。  
  The Decoder：AI News（RSS） · 2026-12-26 03:35

- [蚂蚁百灵开源 Ling-3.3-flash：1M Token 上下文，智能指数从 30 提升至 41](<https://developer.ant-ling.com/zh-CN/blogs/ling-3.3-flash>)  
  蚂蚁百灵正式发布并开源多模态模型 Ling-3.3-flash，支持原生 1M Token 上下文，总参数约 560B、激活参数约 25B。  
  蚂蚁百灵：Developer Blog（网页） · 2026-12-26 00:00

- [当智能越来越容易获得，什么才是你真正的竞争力？](<https://36kr.com/p/4127731889841668?f=rss>)  
  12月12日，《黑神话：悟空》制作人冯骥在测完新一代多模态旗舰模型GPT-6.3 Astra后，发了一条刷屏的长微博。 看着模型耗时53分钟、全程免干预写代码操控Blender生成一部带原创配乐的三维动画短片，他在感慨模型强大的同时，抛出了  
  36氪 · 2026-12-25 22:28

- [大模型真正的壁垒全在“模型之外”，回首2026年的最后拼图：从5%到证出黎曼猜想，AI如何在十个月里跑出人类视野？](<https://36kr.com/p/4127560438094342?f=rss>)  
  从罗福莉闭关半年到证出黎曼猜想，今年验证了这一件事。 2026 年 10 月 6 日，Anthropic 数学家 Levent Alpöge 面对着桌面上一座沉甸甸的纸山——OpenAI 刚刚公开了一批由内部模型生成的数学研究论文，整整 7  
  36氪 · 2026-12-25 21:11

- [从视频到拍戏：阿里与字节争夺 AI 导演权](<https://36kr.com/p/4127526837412354?f=rss>)  
  12 月 24 日，据 The Information 报道，字节跳动大模型团队 Seed 核心负责人、前谷歌 DeepMind 研究副总裁吴永辉或将离职，计划回到硅谷。 这距离视频生成模型 Seedance 2.6 发布仅 8 天，距离字  
  36氪 · 2026-12-25 21:04

- [腾讯，又关闭了一个顶级AI实验室？](<https://36kr.com/p/4127546616503045?f=rss>)  
  有点可惜，腾讯优图实验室居然也没了。。这可是怪哥曾经非常仰慕的AI实验室。 看样子，大厂的AI科学家，也要背业务KPI了？ 在大模型还没有火起来的那些年，国内互联网大厂能拿得出手的AI实验室并不多，腾讯优图绝对算得上一个。 那时候，腾讯优图  
  36氪 · 2026-12-25 20:57

- [当月离职，当月注册新公司，2026年创业的前字节人实录](<https://36kr.com/p/4127567105628929?f=rss>)  
  2026年，字节跳动的组织架构动了好几轮： · 10月剪映BU内部完成了一次业务整合，AI短剧创作平台小云雀并入智能创作平台即梦； · 8月大模型部门Seed基础模型部门完成调整，从按模态（文本、语音等）和研究方向划分的模式转变为按生产流程  
  36氪 · 2026-12-25 20:56

- [明星GPU算力云，“塌房”了](<https://36kr.com/p/4127586828278279?f=rss>)  
  一座投资规模庞大的AI数据中心，还没正式建成，就先“塌房”了？ 智东西12月25日报道，本周一，英国《金融时报》爆料称， 英国AI基础设施公司Nscale 在建的Monarch Compute Campus因大风发生钢结构倒塌事故，所幸无人  
  36氪 · 2026-12-25 20:20

- [硅基守望完成近亿元天使轮融资](<https://www.itjuzi.com/investevent/14709838>)  
  硅基守望是一家专注于AI可解释性研究与应用的创新公司，致力于将模型内部机制的研究转化为可部署的AI可控与优化能力。为大模型与智能体提供覆盖上线前风险测评、运行时监测和事后审计溯源的全生命周期安全解决方案。通过洞察模型内部状态与意图信号…  
  IT桔子 · 2026-12-25 18:28

- [美心通完成3000万元天使轮融资，东吴创业投资独家投资](<https://www.itjuzi.com/investevent/14710832>)  
  美心通是一家专注于电子信息产业研发、制造与技术服务的高科技企业。聚焦新一代信息技术、人工智能算力、高速网络、光通信、医疗电子及智能终端等产业方向，致力于打造集技术研发、产品设计、工程开发、供应链整合、生产制造、品质管理及交付服务于一体…  
  IT桔子 · 2026-12-25 17:33

- [MemStera获得250万欧元Pre-种子轮融资](<https://www.itjuzi.com/investevent/14710801>)  
  MemStera 专注研发面向 AI 基础设施的原生光子内存平台。其方案将集成光子技术与磁存储结合，依靠光脉冲直接读写纳米磁比特，无需光电转换，具备非易失、低功耗、高带宽潜力，有望突破传统算力架构的内存墙难题。产品面向光子处理器、高性…  
  IT桔子 · 2026-12-25 14:34

- [曝字节跳动Seed吴永辉即将离职](<https://www.pedaily.cn/first/202440.shtml>)  
  据外媒援引知情人士报道，字节跳动大模型部门原负责人吴永辉即将离开公司。吴永辉已向员工告知这一决定，理由为“个人原因”，字节跳动尚未就此发布正式公告。值得注意的是，约两周前，字节跳动刚完成新一轮组织调整。12月8日，字节跳动CEO梁汝波…  
  投资界 · 2026-12-25 08:58

- [曜智光科一年完成两轮融资](<https://www.itjuzi.com/investevent/14710681>)  
  曜智光科聚焦于设计与制造面向未来AI光芯片的三维光网络/光波导神经网络计算单元，并以先进制造工艺为基底，融合量子计算、类脑计算与存算一体化等前沿概念，构建颠覆性的人工智能光算力平台。近日，曜智光科宣布，公司在一年内完成两轮融资，累计获…  
  IT桔子 · 2026-12-24 13:01

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [GPT-6.2 Cyber](<https://www.producthunt.com/products/openai>)  
  OpenAI's security model for exploits, patches and binaries  
  Product Hunt · English · 2026-12-22 04:51

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
