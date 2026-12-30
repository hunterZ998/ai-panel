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

## 相关资讯 · 89 条

- [智谱试水AI陪伴产品，或将推出AI硬件？](<https://36kr.com/p/4133348518684418?f=rss>)  
  Tech星球独家获悉，大模型头部企业智谱（北京智谱华章科技股份有限公司）正在招聘乙女游戏方向的AI产品实习生，Base深圳。 该岗位指向一款从0到1的AI陪伴产品：以桌面智能硬件与手机端协同为载体，围绕角色对话、长期记忆、纪念日互动、双人合  
  36氪 · 2026-12-30 08:25

- [DeepSeek拿下半壁江山：中国大模型开始反攻](<https://36kr.com/p/4133388821111554?f=rss>)  
  2026年即将结束，中国大模型交出了一份值得关注的成绩单。 12月28日，大模型API聚合平台OpenRouter更新最新一周的调用数据。12月21日至27日，平台模型总调用量达到280万亿Token，其中DeepSeek旗下三款模型合计贡  
  36氪 · 2026-12-30 08:14

- [中信建投：OpenAI与Anthropic密集发布新模型 OpenAI明年算力支出或超900亿](<https://www.163.com/dy/article/LFCP4EAG05198UNI.html>)  
  网易科技频道 · 网易号 · 2026-12-30 08:14

- [AI芯片采购风向生变，大客户讨论英伟达替代方案，谷歌TPU、AMD芯片进入采购](<https://www.163.com/dy/article/LFCP08S40550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-12-30 08:11

- [Anthropic的野望，与L5的逻辑不自洽](<https://36kr.com/p/4133938662434313?f=rss>)  
  2026年深秋，Anthropic在纳斯达克敲钟，而后股价一路攀升，目前市值已越过两万亿美元。 招股书里，生命科学被郑重写入"进入新市场"的增长章节：Claude将从响应离散指令的工具，进化为能够独立交付结果的"虚拟协作者"（Virtual  
  36氪 · 2026-12-30 08:10

- [谷歌急了，Gemini 4被黑客端走了](<https://36kr.com/p/4133904928155392?f=rss>)  
  谷歌最擅长抓黑客的AI，让黑客偷了。 美国时间12月29日，谷歌发布声明称， 圣诞节期间，一名黑客利用谷歌员工身份凭证相关的安全漏洞，入侵了谷歌的一处云端测试环境，窃取了旗下两款大模型Gemini 4 Hydrogen和Gemini 4 C  
  36氪 · 2026-12-30 08:02

- [突发：谷歌承认两款Gemini最强模型代码被盗，AI格局恐遭黑客颠覆](<https://36kr.com/p/4133885772883457?f=rss>)  
  谷歌被偷家了！ 就在今天（12月30日），谷歌紧急发公告承认，自家两款大模型 Gemini 4 Carbon 和 Gemini 4 Hydrogen ，竟被人 黑进系统直接拷走了代码副本。 消息一出，谷歌母公司Alphabet的股价应声大跌  
  36氪 · 2026-12-30 07:34

- [谷歌两款 Gemini 4 模型部分代码失窃，消息称 FBI 已介入调查](<https://www.ithome.com/1/049/450.htm>)  
  IT之家 12 月 30 日消息，据彭博社今天（30 日）早间报道，谷歌披露，一名黑客攻入部署 Gemini 模型的云端测试环境，窃取了模型代码副本。 越来越多的不法分子盯上 AI 模型开发商，试图攻入内部系统，获取尚未发布的模型。当…  
  IT之家 · 2026-12-30 07:34

- [谷歌AI芯片产量明年或将追平英伟达，消息称Meta已同意大笔TPU算力订单](<https://www.163.com/dy/article/LFCM2GD70511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-30 07:20

- [谷歌 AI 芯片产量明年或将追平英伟达，消息称 Meta 已同意大笔 TPU 算力订单](<https://www.ithome.com/1/049/442.htm>)  
  IT之家 12 月 30 日消息，据路透社今天报道，两名知情人士透露，谷歌正扩大自研 AI 芯片的对外销售规模，不再局限于自家数据中心。该公司预计， 明年其在台积电等代工厂的新品产量将与英伟达大致持平 。 另一名知情人士透露， Met…  
  IT之家 · 2026-12-30 07:03

- [Italy Drops Planned EU AI Data Center Bid Due to Demand Concerns](<https://www.bloomberg.com/news/articles/2026-12-29/italy-drops-planned-eu-ai-data-center-bid-due-to-demand-concerns>)  
  Bloomberg · 2026-12-29 23:06

- [60 of our biggest announcements in 2026](<https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/>)  
  A month-by-month timeline of 60 of our top Google AI launches in 2026, including Gemini 4, Gemini Omni, Pixel 11, and…  
  Google AI · 2026-12-29 23:00

- [谷歌 Gemini 4 测试环境遭入侵：Carbon、Hydrogen 部分模型代码被窃取，正与执法部门合作调查](<https://www.ithome.com/1/049/424.htm>)  
  IT之家 12 月 29 日消息，谷歌今日发布安全公告，称公司于 2026 年 12 月 24 日至 25 日遭遇网络入侵事件。 其中一名攻击者利用涉及员工凭证的漏洞，未经授权访问谷歌托管 Gemini 模型的独立云端测试环境，并获取…  
  IT之家 · 2026-12-29 22:29

- [摩尔线程张建中：中国要在全球智算产业实现领先，关键在于坚持自主研发、实现全产业链自主，推动生态共建](<https://www.ithome.com/1/049/407.htm>)  
  IT之家 12 月 29 日消息，摩尔线程 MUSA 开发者大会今日如期举行，摩尔线程创始人、董事长兼 CEO 张建中发表演讲。 张建中在大会上表示：“AI 时代，算力自主权决定产业主动权。中国要在全球智算产业实现领先， 关键在于坚持…  
  IT之家 · 2026-12-29 21:26

- [AI 开核：英伟达 RTX 40 系列显卡现可解锁隐藏 SM，4090 核心数从 16384 个增至 16896 个](<https://www.ithome.com/1/049/406.htm>)  
  IT之家 12 月 29 日消息，据 VideoCardz，开源工具 nv-uefi-unlocker 最初用于解除英伟达 GeForce RTX 20、30 和 40 系列显卡部分 AI 算力限制，现在可以启用 Ada Lovela…  
  IT之家 · 2026-12-29 21:15

- [只专精一门技术的时代结束了，AI比你学得更快，Wolfram劝年轻人：照需求写代码的程序员正被替代](<https://36kr.com/p/4133249729996293?f=rss>)  
  对谈｜Ryan Peterman × Stephen Wolfram 2023 年 ChatGPT 刚火起来那会儿， Stephen Wolfram 在 AI 圈几乎是刷屏级的存在。 当时大家一边惊叹大模型能写会聊，一边嘲笑它连简单算术都算  
  36氪 · 2026-12-29 21:05

- [AI蓝领火了，36家公司干出5家独角兽，老师傅的饭碗也不稳了](<https://36kr.com/p/4133249681794564?f=rss>)  
  过去几年，关于AI冲击就业的讨论，基本围绕着白领展开。 程序员、文案、设计师轮番被拉出来焦虑，而焊工、电工、管道工这些技术型蓝领，则常被视为“安全区。毕竟，大模型再能写代码，也得有人去拧螺丝。 但这种分工的默契正在被打破。 据硅基君不完全统  
  36氪 · 2026-12-29 21:04

- [半导体产业大衰退，会在2028-2029年吗？](<https://36kr.com/p/4133128841553416?f=rss>)  
  全球半导体行业正经历前所未有的繁荣。人工智能数据中心的建设热潮带动了GPU、高带宽内存（HBM）、DRAM和NAND闪存的大规模消耗，导致消费级内存供应紧张，价格上涨。 然而，笔者认为这种繁荣不会持续。全球半导体行业在2028-2029年面  
  36氪 · 2026-12-29 20:26

- [大模型走过2026年：国产份额破八成，使用成本是怎么卷下来的？](<https://www.tmtpost.com/8255757.html>)  
  挤完泡沫之后，应用层迎来新一轮增长。  
  钛媒体 · 2026-12-29 19:52

- [专访美团大模型负责人蔡勋梁：用5万张国产卡搞训练，换来了什么](<https://36kr.com/p/4133201263732232?f=rss>)  
  访谈｜杨轩 李炤锋 文｜李炤锋 编辑｜张雨忻 2023 年选择用国产 AI 芯片训练大模型时，美团 LongCat 大模型负责人蔡勋梁和团队算过一笔账：训练一个100B（千亿）参数级的大模型，需要几千张卡，“几千张卡其实直接用英伟达就行”，  
  36氪 · 2026-12-29 19:24

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [每日互动携手华为昇腾：Atlas 850E超节点完成交付，夯实可信AI算力底座](<https://36kr.com/p/4133065283200769?f=rss>)  
  12月29日，每日互动·华为昇腾算力交付仪式在每日互动总部园区举行。每日互动CTO叶新江与华为浙江政企业务部副总经理刘忠伟代表双方出席。据华为昇腾介绍，此次是Atlas 850E风冷超节点在浙江的首单交付，也是该算力在数据智能领域的首次合作  
  36氪 · 2026-12-29 18:02

- [国科睿源完成天使轮融资](<https://www.itjuzi.com/investevent/14709761>)  
  国科睿源专注于直流微电网的核心技术与解决方案，致力于通过芯片级创新，为新一代智能网联汽车、算力卫星、AI数据中心、新型智能工业装备等提供边缘侧的底层电力支撑。近日，国科睿源正式宣布完成超千万天使轮（首轮）融资，由藏泽资本、国科先行、杭…  
  IT桔子 · 2026-12-29 17:34

- [长曜信息获得天使轮融资，曦望Sunrise、惠隆创投、顺网科技、天数智芯投资](<https://www.itjuzi.com/investevent/14710998>)  
  长曜信息是一家AI算力基础设施整机研发制造商。具备AI服务器、超节点与交换机的研发制造一体化能力。近日，长曜信息新增多家股东：杭州GPU独角兽曦望持股5.00%，上海GPU上市公司天数智芯持股2.50%。  
  IT桔子 · 2026-12-29 10:49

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

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
