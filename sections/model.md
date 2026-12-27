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

## 相关资讯 · 84 条

- [算力基建大变局，AI竞赛迎来新拐点？](<https://www.tmtpost.com/8254386.html>)  
  谁将成为最大的受益者？  
  钛媒体 · 2026-12-27 18:40

- [国家数据局：我国智算规模达 308 万 PFLOPS](<https://www.ithome.com/1/048/211.htm>)  
  IT之家 12 月 27 日消息，据中青报 26 日从国家数据局了解到，截至目前， 我国智算规模已达 308 万 PFLOPS （每秒千万亿次浮点运算）。 IT之家注：智能算力（智算）主要指面向 AI 训练与推理的算力，由 GPU 等…  
  IT之家 · 2026-12-27 17:50

- [PH今日热榜 \| 2026-12-27](<https://decohack.com/producthunt-daily-2026-12-27/>)  
  Google Flow Agent：制作一个60秒的视频，包含配音和音乐，可以按照以下步骤进行：；Second Brain for AI 4.2：一个开放源代码的内存系统，适用于Claude、ChatGPT和Cursor。；GPT-6…  
  Product Hunt 中文 · DecoHack · 2026-12-27 15:00

- [inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B 官方 GGUF 量化版](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1-GGUF>)  
  inclusionAI 在 Hugging Face 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 的官方 GGUF 量化版本，提供 Q4\_K\_M（522.0 MiB）至 BF16（1.45 GiB）多档权重及 mmproj 视觉投影器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-27 07:03

- [Ask HN：为什么不该停止阅读代码？](<https://news.ycombinator.com/item?id=51063238>)  
  一位 Hacker News 用户质疑近半年流行的“编程已死”“别读代码、直接提示 LLM”等说法，认为代码是程序最精确的行为规范，自然语言无法替代。他给出三点理由：读代码与读文档耗时相近、团队系统需要靠代码细节建立心智模型、代码评审是培养程序员的关键。他同时表示自己 99% 的代码由 LLM 编写，但仍会细读相关代码。  
  Hacker News：AI 热帖 · 2026-12-27 00:42

- [2027，新机会藏在4个变化里](<https://36kr.com/p/4127710982413061?f=rss>)  
  9月底，笔记侠创始人柯洲去了趟硅谷和西雅图，待了十天，跑了美国几家最大的科技公司，见了多个 AI 创业者。 这次他看到了新趋势和新机会：AI进入下半场，不再是大模型之争，而是应用之争。入口在换，交易方式在换，组织里的协作方式也在换。 最反直  
  36氪 · 2026-12-26 15:00

- [字节挖来的顶级科学家，辞职了](<https://36kr.com/p/4128448183805702?f=rss>)  
  字节大模型原“一号位”吴永辉，辞职了。 12月24日晚，The Information率先曝出吴永辉即将离职的消息。次日，财新从知情人士处确认，出于个人和家庭方面的考虑，吴永辉将回到美国硅谷工作生活。据《南华早报》12月25日晚报道，吴永辉  
  36氪 · 2026-12-26 10:47

- [Claude被曝偷偷删除蛋白质数据，斯坦福学者怒发警告](<https://36kr.com/p/4128318571308552?f=rss>)  
  就在今天，斯坦福学者对Claude的控诉全网刷屏了。 他愤怒发帖表示：在开发一个蛋白质推理模型时，Claude Opus竟然悄悄删除了完整的蛋白质序列。 而且，Claude没有任何报错，伪装成非常正常的样子，把数据交给研究者。 如果不是团队  
  36氪 · 2026-12-26 09:21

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

- [阿里快乐虾米2.0发布：AI音乐从抽卡走向精编](<https://mp.weixin.qq.com/s/Qq1QK74lbaFEDSqNx0ekNg>)  
  阿里巴巴旗下音乐生成大模型HappyShrimp（快乐虾米）正式发布2.0版本，带来人声精准模仿、全能参考、精细化编辑和10分钟长曲生成四大核心能力。用户可用自然语言指定音色、旋律与歌词，对指定片段做局部精修，或上传最多三段参考音频融合旋律、人声、曲风等元素。即日起在国内同步上线PC网页端与安卓端APP，并开放API调用服务。  
  公众号：通义实验室（千问） · 2026-12-25 18:12

- [小红书开源 MoE 免训练加速框架 ExFold，解码最高提速 2.45 倍](<https://mp.weixin.qq.com/s/RJb5g3RbFznVEb1qhrzmkw>)  
  小红书大模型基建部联合北京大学、上海交通大学等机构开源 MoE 免训练专家折叠框架 ExFold，论文已被 AAAI 2027 接收。  
  公众号：小红书技术（dots.llm） · 2026-12-25 18:00

- [美心通完成3000万元天使轮融资，东吴创业投资独家投资](<https://www.itjuzi.com/investevent/14710832>)  
  美心通是一家专注于电子信息产业研发、制造与技术服务的高科技企业。聚焦新一代信息技术、人工智能算力、高速网络、光通信、医疗电子及智能终端等产业方向，致力于打造集技术研发、产品设计、工程开发、供应链整合、生产制造、品质管理及交付服务于一体…  
  IT桔子 · 2026-12-25 17:33

- [国家算力互联互通科研行业节点在成都启动建设](<https://www.ithome.com/1/047/612.htm>)  
  国家算力互联互通科研行业节点今天在四川成都启动建设，将打造高性能、自主可控的算力枢纽，实现科研算力资源跨区域、跨机构、跨架构高效互联。该节点由中国科学院计算机网络信息中心牵头，联合 17 家科研单位共建，围绕生态科学、防灾减灾、医药健康等领域构建 AI 算力底座，并将算力资源、科研数据和特色应用场景接入全国算力“一张网”。  
  IT之家·人工智能 · 2026-12-25 17:23

- [Slashy Labs 与 EcoGPT 推出三款新文本模型，试图骗过 AI 检测器](<https://the-decoder.com/new-text-models-aim-to-fool-ai-detectors-into-thinking-a-human-wrote-the-text/>)  
  Slashy Labs 和 EcoGPT 推出三款语言模型：Prose 与 EcoHuman-1 改写 AI 草稿以骗过检测器，EcoSlop-9B 则用于识别未编辑或经改写的 AI 文本。  
  The Decoder：AI News（RSS） · 2026-12-25 17:20

- [用国产 AI 复现 GPT-6.3 Astra 的 9 种玩法实测](<https://mp.weixin.qq.com/s/JJyOBYs_qBzH41jGYJr5YQ>)  
  作者用纳米 Work 的纳米Max 模型，把 GPT-6.3 Astra 刷屏的玩法拉出来实测：54.8 秒网球原片自动拆解逐拍复盘并剪出 20 秒短片，还能按一句话只替换前 2.8 秒开场。平面图生成 3D 看房视频、15 秒冰美式广告、真实鼠标画伦敦夜雨、90 秒歌曲扒谱和 48 片碎纸还原也一并跑通，文中附 11 条提示语。  
  公众号：卡尔的AI沃茨 · 2026-12-25 17:07

- [阿里发布快乐虾米 HappyShrimp 2.0 音乐模型，支持精细化编辑与 10 分钟长曲生成](<https://www.ithome.com/1/047/576.htm>)  
  阿里巴巴旗下音乐生成大模型 HappyShrimp（快乐虾米）发布 2.0 版本，带来人声精准模仿、全能参考、精细化编辑和 10 分钟长曲生成四大核心能力。用户可用自然语言对音色、旋律、歌词进行局部修改，或上传最多三段参考音频指定保留元素。即日起在国内上线 PC 网页端与安卓端 App，并开放 API 调用服务。  
  IT之家·人工智能 · 2026-12-25 16:52

- [Anthropic 员工用 100+ Claude 智能体造出 3D 曼哈顿骑行游戏](<https://www.ithome.com/1/047/452.htm>)  
  Anthropic 技术人员 Anmol Tukrel 在 X 上展示了用超 100 个 Claude Opus 5.6 智能体构建的 3D 网页游戏 Bike Around NYC，玩家可飞越全岛后落地骑行探索数字曼哈顿。智能体分工处理树木、核查全部 670 个自行车停靠点，并搭建虚拟骑行者测试工具，使进入骑行前的等待时间从 48 秒缩短到 20 秒以内。  
  IT之家·人工智能 · 2026-12-25 14:42

- [Transformer 核心贡献者 Lukasz Kaiser 确认离开 OpenAI](<https://www.ithome.com/1/047/450.htm>)  
  Transformer 论文核心贡献者、曾参与 o1 推理模型研发的 Lukasz Kaiser 已确认离开 OpenAI，其 LinkedIn 任职经历截止到今年 3 月。他本人调侃称已没有内部模型访问权限。离职后，他仍担任 Pathway 顾问，该公司主攻“后 Transformer”架构。  
  IT之家·人工智能 · 2026-12-25 14:34

- [MemStera获得250万欧元Pre-种子轮融资](<https://www.itjuzi.com/investevent/14710801>)  
  MemStera 专注研发面向 AI 基础设施的原生光子内存平台。其方案将集成光子技术与磁存储结合，依靠光脉冲直接读写纳米磁比特，无需光电转换，具备非易失、低功耗、高带宽潜力，有望突破传统算力架构的内存墙难题。产品面向光子处理器、高性…  
  IT桔子 · 2026-12-25 14:34

- [开发者用 GPT-6.3 Astra 从 iPhone 图像重建黑胶音频](<https://www.ithome.com/1/047/443.htm>)  
  开发者 Matt Beton 借助 GPT-6.3 Astra 编写分析程序，仅用 iPhone 17 Pro Max 微距拍摄唱片表面，从图像像素重建出可辨识的黑胶音频，有效采样率约 21kHz。他已在 Hugging Face 公开原始图像和 Codex 编写的回放流程，有用户复现成功但称音质不理想。  
  IT之家·人工智能 · 2026-12-25 14:15

- [Meta 版权诉讼披露员工对 AI 训练方式的担忧](<https://www.ithome.com/1/047/376.htm>)  
  《Entrepreneur》起诉 Meta 侵犯版权一案披露的内部材料显示，多名 Meta 员工承认公司从其他网站内容中获益却未与内容提供方分享收益，并担心 AI 服务会引走出版商流量。该杂志指控 Meta 训练 Llama 4 时使用了其网站 71.5 万个页面，内部测试显示 Meta AI 仅 0.24% 的回答包含外部引用。  
  IT之家·人工智能 · 2026-12-25 11:40

- [曝字节跳动Seed吴永辉即将离职](<https://www.pedaily.cn/first/202440.shtml>)  
  据外媒援引知情人士报道，字节跳动大模型部门原负责人吴永辉即将离开公司。吴永辉已向员工告知这一决定，理由为“个人原因”，字节跳动尚未就此发布正式公告。值得注意的是，约两周前，字节跳动刚完成新一轮组织调整。12月8日，字节跳动CEO梁汝波…  
  投资界 · 2026-12-25 08:58

- [马斯克 1640 亿美元 AI 算力扩张遭多地居民反对](<https://www.ithome.com/1/047/268.htm>)  
  SpaceX 计划投资 1640 亿美元在美国建设 4 个超大规模数据中心，承诺创造 10,500 个建筑和承包商岗位。亚利桑那州科奇斯县 500 亿美元项目听证会前收到 519 条反对意见、仅 114 条支持，县官员仍有条件批准。公司已因噪音、粉尘和空气污染面临多起诉讼，约 40 位居民提出最高 1.5 亿美元的担保债券方案。  
  IT之家·人工智能 · 2026-12-25 08:46

- [高盛警告：AI 基建成本压力将传导至消费电子，明年电脑手机还得涨价](<https://www.ithome.com/1/047/263.htm>)  
  高盛首席美国经济学家戴维·梅里克警告，AI 数据中心对内存等关键零部件的需求激增，正推高消费电子价格，这一压力预计延续至 2027 年。高盛预计到 2027 年底电脑价格上涨 10%、智能手机上涨 5%，2028 年电脑价格可能回落最多 3% 但仍高于当前水平。梅里克称今年内存价格上涨约 300%，AI 带来的价格压力目前为核心 PCE 通胀贡献 0.5 个百分点。  
  IT之家·人工智能 · 2026-12-25 08:32

- [蚂蚁 inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 合并模型](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1>)  
  蚂蚁 inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1，通过 ModuleFit 将 16 个基于 Qwen3.5-0.8B 的 Apache-2.0 开源专家模型合并为单个 1.75 GB bfloat16 checkpoint，无需重训练、无推理开销。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-25 06:54

- [Sakana AI 获选日本经产省与 NEDO 研发项目，加速 Sakana Sawara 开发](<https://sakana.ai/nedo-sawara/>)  
  Sakana AI 获选承担日本经济产业省与 NEDO 的「ポスト5G情報通信システム基盤強化研究開発事業」中面向物理 AI 的模型开发加速研发项目。该项目将基于「エージェンティックなAI開発」思路，从预训练开始自研面向智能体使用的语言模型和世界模型，并与 Sakana Sawara 开发联动。  
  Sakana AI：Blog（网页） · 2026-12-24 23:00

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

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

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

- [20VC: Jensen Huang Grilled By Senate: Can He Come Back? \| OpenAI Spends $45BN with Flat Revenue \| Cognition Raises $3BN at $78BN \| Tesla–SpaceX Merger Reportedly Off \| Cyber Chaos Causes Bitcoin Meltdown](<https://thetwentyminutevc.libsyn.com/20vc-jensen-huang-grilled-by-senate-can-he-come-back-openai-spends-45bn-with-flat-revenue-cognition-raises-3bn-at-78bn-teslaspacex-merger-reportedly-off-cyber-chaos-causes-bitcoin-meltdown>)  
  AGENDA: 04:10 Jensen Huang Grilled by the Senate: What Happens Next? 17:30 OpenAI's Revenue Under Scrutiny as Spendin…  
  20VC · 2026-12-10 15:07

- [20VC: Why OpenAI May Not Survive \| Why No Good Engineer Wants to Work at Meta \| The Elon Musk No One Gets to See \| Bull Case &amp; Bear Case for Data Centres in Space \| Tesla Underpriced or Waymo Over-Priced with Steve Jurvetson](<https://thetwentyminutevc.libsyn.com/20vc-why-openai-may-not-survive-why-no-good-engineer-wants-to-work-at-spacex-the-elon-musk-no-one-gets-to-see-bull-case-bear-case-for-data-centres-in-space-tesla-underpriced-or-waymo-over-priced-with-steve-jurvetson>)  
  Steve Jurvetson is an early investor in Tesla and SpaceX, backing two of the most consequential companies of our time…  
  20VC · 2026-12-08 00:17

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
