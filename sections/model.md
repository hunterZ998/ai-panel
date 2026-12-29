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

## 相关资讯 · 85 条

- [国产大模型估值狂飙一年：头部玩家进入IPO前夜，腰部公司独立上市难度较大](<https://www.163.com/dy/article/LFBAAKH50519APGA.html>)  
  网易科技频道 · 网易号 · 2026-12-29 18:36

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [每日互动携手华为昇腾：Atlas 850E超节点完成交付，夯实可信AI算力底座](<https://36kr.com/p/4133065283200769?f=rss>)  
  12月29日，每日互动·华为昇腾算力交付仪式在每日互动总部园区举行。每日互动CTO叶新江与华为浙江政企业务部副总经理刘忠伟代表双方出席。据华为昇腾介绍，此次是Atlas 850E风冷超节点在浙江的首单交付，也是该算力在数据智能领域的首次合作  
  36氪 · 2026-12-29 18:02

- [2027，给具身模型CEO们支个招](<https://36kr.com/p/4133110947964677?f=rss>)  
  12月中旬，Physical Intelligence（PI）发布了新一代具身模型π₁，机器人的长程任务能力有了明显提升。不过，相比此前几次模型发布，这一次，国内具身智能圈显得有些安静。 大家最近更关心的是通用大模型的进展。海外，OpenA  
  36氪 · 2026-12-29 17:45

- [让 AI 记住长期信息，Sophon AI 启动种子轮融资](<https://36kr.com/p/4124410884657160?f=rss>)  
  大模型在日常对话中能够理解当下的问题，但当交流跨越数周、数月，用户此前提供的偏好、背景和关键信息，往往难以持续保留。随着 AI Agent 进入客服、营销、教育、医疗等更复杂的业务场景，长期记忆正在成为影响任务连续性和结果可靠性的重要能力。  
  36氪 · 2026-12-29 17:42

- [国科睿源完成天使轮融资](<https://www.itjuzi.com/investevent/14709761>)  
  国科睿源专注于直流微电网的核心技术与解决方案，致力于通过芯片级创新，为新一代智能网联汽车、算力卫星、AI数据中心、新型智能工业装备等提供边缘侧的底层电力支撑。近日，国科睿源正式宣布完成超千万天使轮（首轮）融资，由藏泽资本、国科先行、杭…  
  IT桔子 · 2026-12-29 17:34

- [MindForge暂未获得外部投资](<https://36kr.com/p/4132757309597193?f=rss>)  
  AI 的“失忆”与“上云”，是智能体落地的两道坎 大模型智能体（AI Agent）正在从单轮问答走向长期协作，但两个基础问题始终没有解决好。一是“跨会话失忆”：用户在今天的对话里教过它的偏好、讲过的项目背景，明天新开一个会话就全部归零，只能  
  36氪 · 2026-12-29 17:26

- [2026 年美国数据中心建设许可数量同比激增 83%，弗吉尼亚州独占近半](<https://www.ithome.com/1/049/231.htm>)  
  IT之家 12 月 29 日消息，据 Tom's Hardware 报道，研究与许可追踪网站 MLQ.ai 的数据显示（数据截至 12 月 24 日），2026 年美国数据中心建设许可数量同比激增 83%，从 2025 年的 1138…  
  IT之家 · 2026-12-29 17:00

- [AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://www.tmtpost.com/8256406.html>)  
  语言模型是不是在吃掉一切？  
  钛媒体 · 2026-12-29 16:46

- [摩尔线程创始人张建中称中美 AI 算力 1:7，差距必须通过芯片去填补](<https://www.ithome.com/1/049/227.htm>)  
  IT之家 12 月 29 日消息，摩尔线程创始人、董事长兼 CEO 张建中在摩尔线程 MUSA 开发者大会上表示，预计 2027 年 5 万亿以上参数的模型才能参与竞争，10 万亿以上参数的模型才可能跻身全球前三， 而美国与中国的 A…  
  IT之家 · 2026-12-29 16:43

- [曝英特尔计划 2028 年推出 Xe5 数据中心推理 GPU，采用 Intel 18A-P 工艺](<https://www.ithome.com/1/049/107.htm>)  
  IT之家 12 月 29 日消息，爆料者 @jaykihn0 最近两日在 X 平台爆料称， Intel（ 英特尔）计划在 2028 年推出代号 "Explorer Island" 的新一代 AI 芯片 。该型号将是数据中心推理 GPU…  
  IT之家 · 2026-12-29 15:15

- [苦等三个月，DeepSeek Harness官方Linux桌面端终于来了，免配环境，支持多模型分工](<https://36kr.com/p/4132872422811141?f=rss>)  
  12月28日，关于 DeepSeek V4.1 Pro 将于元旦前后发布的消息再度传开。2.6 万亿参数、昇腾 950DT 混合训练、API 再度降价……种种尚未得到官方证实的传闻，已经吊足了社区对 DeepSeek 跨年大招的胃口。 没想  
  36氪 · 2026-12-29 15:00

- [长曜信息获得天使轮融资，曦望Sunrise、惠隆创投、顺网科技、天数智芯投资](<https://www.itjuzi.com/investevent/14710998>)  
  长曜信息是一家AI算力基础设施整机研发制造商。具备AI服务器、超节点与交换机的研发制造一体化能力。近日，长曜信息新增多家股东：杭州GPU独角兽曦望持股5.00%，上海GPU上市公司天数智芯持股2.50%。  
  IT桔子 · 2026-12-29 10:49

- [2026年国产算力芯片：份额首过五成，行业进入交付与现金流大考](<https://36kr.com/p/4131857664336646?f=rss>)  
  据IDC数据，2026年上半年，中国数据中心AI加速器出货200.8万颗，其中国产厂商合计约110万颗，份额首次超过50%；英伟达出货67.8万颗、份额33.8%、同比下降44%。同期，按产业链测算，国内AI算力芯片需求预计超过500万颗，  
  36氪 · 2026-12-29 09:32

- [Anthropic 工程负责人警告：大模型每升级一次，就有一批创业公司消失](<https://36kr.com/p/4132614206334473?f=rss>)  
  2025 年初，Felix Rieseberg 经常从应用崩溃报告里挑出一个 Bug，交给 Claude 排查，再挑下一个。直到有一天，他意识到，只有自己看过全部报告。Claude 连还有多少问题等着处理都不知道。他把自己比作一条给 Cla  
  36氪 · 2026-12-29 09:32

- [从卖模型到卖入口：2026年国产大模型行业的分层与账本](<https://36kr.com/p/4131857080591111?f=rss>)  
  国家数据局数据显示，截至2026年6月，国内日均Token调用量突破500万亿，较2024年初的1000亿增长约5000倍。用量先行，收入随后有了数字：据公开报道，字节跳动大模型业务ARR已突破500亿元，阿里云MaaS ARR突破300亿  
  36氪 · 2026-12-29 08:42

- [一个95后工程师的失眠夜：AI越强，我越慌](<https://36kr.com/p/4132549349631492?f=rss>)  
  2026年，旧金山AI（人工智能）大厂每发布一次最新的大模型，浙江一名“95后”工程师就会陷入失眠。 他说不清失眠原因是什么，或许是兴奋，脑子在预演起床上班后要问AI哪些之前解决不了的难题；或许是焦虑，AI越来越强大，自己未来怎么办？ 他出  
  36氪 · 2026-12-29 08:11

- [Fluidstack’s Messy Race to Build AI Data Centers](<https://www.theinformation.com/articles/fluidstacks-messy-race-build-ai-data-centers>)  
  The Information · 2026-12-28 22:00

- [微珩启元宣布连续完成Pre-A及Pre-A+轮融资](<https://www.itjuzi.com/investevent/14707539>)  
  微珩启元是一家ASIC计算存储芯片研发商，致力于开发专注于AI的ASIC计算存储芯片，应用于边缘及终端计算以及大规模AI模型，其产品可与DeepSeek的大模型实现集成。公司日前宣布连续完成Pre-A及Pre-A+轮融资，融资总额达数…  
  IT桔子 · 2026-12-28 16:22

- [PH今日热榜 \| 2026-12-27](<https://decohack.com/producthunt-daily-2026-12-27/>)  
  Google Flow Agent：制作一个60秒的视频，包含配音和音乐，可以按照以下步骤进行：；Second Brain for AI 4.2：一个开放源代码的内存系统，适用于Claude、ChatGPT和Cursor。；GPT-6…  
  Product Hunt 中文 · DecoHack · 2026-12-27 15:00

- [inclusionAI 发布 Uni-Merge-Qwen3.5-0.8B 官方 GGUF 量化版](<https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1-GGUF>)  
  inclusionAI 在 Hugging Face 发布 Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1 的官方 GGUF 量化版本，提供 Q4\_K\_M（522.0 MiB）至 BF16（1.45 GiB）多档权重及 mmproj 视觉投影器。  
  蚂蚁 inclusionAI：HuggingFace 新模型 · 2026-12-27 07:03

- [Ask HN：为什么不该停止阅读代码？](<https://news.ycombinator.com/item?id=51063238>)  
  一位 Hacker News 用户质疑近半年流行的“编程已死”“别读代码、直接提示 LLM”等说法，认为代码是程序最精确的行为规范，自然语言无法替代。他给出三点理由：读代码与读文档耗时相近、团队系统需要靠代码细节建立心智模型、代码评审是培养程序员的关键。他同时表示自己 99% 的代码由 LLM 编写，但仍会细读相关代码。  
  Hacker News：AI 热帖 · 2026-12-27 00:42

- [阿里快乐虾米2.0发布：AI音乐从抽卡走向精编](<https://mp.weixin.qq.com/s/Qq1QK74lbaFEDSqNx0ekNg>)  
  阿里巴巴旗下音乐生成大模型HappyShrimp（快乐虾米）正式发布2.0版本，带来人声精准模仿、全能参考、精细化编辑和10分钟长曲生成四大核心能力。用户可用自然语言指定音色、旋律与歌词，对指定片段做局部精修，或上传最多三段参考音频融合旋律、人声、曲风等元素。即日起在国内同步上线PC网页端与安卓端APP，并开放API调用服务。  
  公众号：通义实验室（千问） · 2026-12-25 18:12

- [小红书开源 MoE 免训练加速框架 ExFold，解码最高提速 2.45 倍](<https://mp.weixin.qq.com/s/RJb5g3RbFznVEb1qhrzmkw>)  
  小红书大模型基建部联合北京大学、上海交通大学等机构开源 MoE 免训练专家折叠框架 ExFold，论文已被 AAAI 2027 接收。  
  公众号：小红书技术（dots.llm） · 2026-12-25 18:00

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

- [开发者用 GPT-6.3 Astra 从 iPhone 图像重建黑胶音频](<https://www.ithome.com/1/047/443.htm>)  
  开发者 Matt Beton 借助 GPT-6.3 Astra 编写分析程序，仅用 iPhone 17 Pro Max 微距拍摄唱片表面，从图像像素重建出可辨识的黑胶音频，有效采样率约 21kHz。他已在 Hugging Face 公开原始图像和 Codex 编写的回放流程，有用户复现成功但称音质不理想。  
  IT之家·人工智能 · 2026-12-25 14:15

- [Meta 版权诉讼披露员工对 AI 训练方式的担忧](<https://www.ithome.com/1/047/376.htm>)  
  《Entrepreneur》起诉 Meta 侵犯版权一案披露的内部材料显示，多名 Meta 员工承认公司从其他网站内容中获益却未与内容提供方分享收益，并担心 AI 服务会引走出版商流量。该杂志指控 Meta 训练 Llama 4 时使用了其网站 71.5 万个页面，内部测试显示 Meta AI 仅 0.24% 的回答包含外部引用。  
  IT之家·人工智能 · 2026-12-25 11:40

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

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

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
