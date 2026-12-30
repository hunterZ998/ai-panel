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

## 相关资讯 · 87 条

- [韩国拟砸逾9万亿韩元追赶前沿AI，瞄准10万亿参数大模型，拟部署1万块英伟达](<https://www.163.com/dy/article/LFERJIAR05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-31 03:48

- [AI 用 4 分钟破解马航 MH370 坠毁之谜？真相令人失望，模拟扫描被包装成真实发现](<https://www.ithome.com/1/050/058.htm>)  
  IT之家 12 月 30 日消息，X 用户 @ayro0x 昨日发帖称，OpenAI 最新 GPT-6.3 Astra 模型仅用 3 分钟 51 秒就找到了 MH370。相比之下，人类耗时 12 年，花费约 2 亿美元 （IT之家注：…  
  IT之家 · 2026-12-30 23:39

- [玉渊潭天：智谱等国产大模型企业正推进国产芯片适配工作，近期会有好消息发布](<https://www.ithome.com/1/050/053.htm>)  
  IT之家 12 月 30 日消息，据中央广播电视总台新媒体新闻专栏“玉渊潭天”报道，智谱等国产大模型企业正在推进国产芯片适配工作，并在实际模型开发中取得成效。 近期，就会有好消息发布 。 中国国产 AI 芯片的市场格局正在发生显著变化…  
  IT之家 · 2026-12-30 23:05

- [OpenAI 2026：赚到400亿，却失去“第一”](<https://36kr.com/p/4134345520849411?f=rss>)  
  2026年6月，GPT-5发布。和两年前GPT-4发布时的全网沸腾不同，这一次最响的声音是一句略带失望的评语：“没有令人wow的突破感”。但如果你只看这句话，会完全错过OpenAI在这一年真正发生的事情。 GPT-5没有制造惊奇，它制造的是  
  36氪 · 2026-12-30 20:47

- [联想 AI 主机 P7 正式版开售：80GB 内存、至高可运行 125B MoE 大模型，19999 元](<https://www.ithome.com/1/050/011.htm>)  
  IT之家 12 月 30 日消息，联想 AI 主机 P7（正式版）现已开售，搭载 80GB 内存 + 1TB SSD， 售价 19999 元 。 联想 AI 主机 P7 采用此芯 P1 SoC（12 核 Arm v9.2 CPU、45…  
  IT之家 · 2026-12-30 20:20

- [就算没黑客投毒，现在的大模型也会自己学坏](<https://36kr.com/p/4134601325815561?f=rss>)  
  假设你负责给公司的模型做微调。 交上来的训练数据有几万条，一问一答。你抽查了几百条，又让另一个大模型帮忙过了一遍。没发现脏话，没发现危险建议，回答甚至比平时还规矩。 硬要挑点什么，就是有些问题以 “hey,” 开头，有些以 “hi,” 开头  
  36氪 · 2026-12-30 19:24

- [中国科学院研发自进化元求解器：引入 AI 大语言模型智能体自主设计和优化算法，用一套算法解决多个问题](<https://www.ithome.com/1/049/998.htm>)  
  IT之家 12 月 30 日消息，据新华社今日报道，中国科学院软件研究所团队自主研发出自进化元求解器 Yuan-Solver，通过大语言模型智能体自主设计算法、优化求解器，实现不同类型约束与优化问题的协同求解。 中国科学院软件研究所约…  
  IT之家 · 2026-12-30 19:10

- [Anthropic 2026：成人礼已至，账单未清](<https://36kr.com/p/4134342259729154?f=rss>)  
  今年11月19日，Anthropic以每股83美元的发行价在纳斯达克挂牌，募资813亿美元，超越了SpaceX五个月前创下的纪录，成为全球有史以来规模最大的IPO。上市首日收于97.17美元，市值约1.27万亿美元；盘中一度冲至115美元上  
  36氪 · 2026-12-30 18:59

- [巨头砸535亿，扫货DUV光刻机](<https://36kr.com/p/4134490746414855?f=rss>)  
  AI芯片需求持续增长，正在把全球半导体设备市场推向新一轮投资周期。过去，大家关注的是GPU、HBM和先进封装，如今，这场竞争已经向上游延伸，光刻机也成了各大芯片厂商争相锁定的关键设备。 12月30日，报道称，韩国存储巨头SK海力士计划向荷兰  
  36氪 · 2026-12-30 18:45

- [阿莫迪开出200万年薪，急聘“社区网格员”](<https://36kr.com/p/4134442400424454?f=rss>)  
  在美国建AI数据中心，除了芯片和电力，眼下让AI大厂头疼的，还有各个小镇的听证会。 近日，有媒体发现，Anthropic、OpenAI、Meta、谷歌、亚马逊和微软六家大厂，近期都在招聘数据中心社区联络人员，其中不少岗位设在美国各地的小城镇  
  36氪 · 2026-12-30 18:41

- [2026，普通人的护城河失守后](<https://36kr.com/p/4134555972970244?f=rss>)  
  2026年的最后一个月，《黑神话：悟空》的制作人冯骥面对GPT-6.3 Astra，在微博上这样写道：“如果非要找一个词形容这种感受，我脑子里蹦出的第一个词是惨绝人寰。” 而这仅仅是神仙打架的12月份的开始，2026全年狂飙的AI压根不打算  
  36氪 · 2026-12-30 18:35

- [瓦特跳动完成数千万元天使+轮融资](<https://www.itjuzi.com/investevent/14711163>)  
  瓦特跳动（WattDance）成立于2026年，是一家能源智能大脑AI公司，定位为新能源资产与电力网络的“‌智能大脑‌”，致力于通过物理AI大模型实现能源系统的闭环智能控制。‌‌近日，完成数千万元天使+轮融资，本轮由钟鼎资本、深创投联…  
  IT桔子 · 2026-12-30 18:10

- [2026，AI大洗牌：中国与世界的终极较量](<https://36kr.com/p/4134424851882755?f=rss>)  
  如果说2023年是ChatGPT让世界认识AI的一年，2024年是全球科技巨头疯狂投入大模型的一年，2025年是DeepSeek改变行业认知的一年，那么2026年，AI产业真正进入了全面竞争阶段。 这一年，OpenAI继续扩大模型和Agen  
  36氪 · 2026-12-30 17:21

- [大模型从未如此危险](<https://36kr.com/p/4134354623047171?f=rss>)  
  1 Google也被攻破了。 12月29日，Alphabet向美国SEC提交8-K重大网络安全事件报告：圣诞节期间（12月24日至25日），黑客利用一项涉及员工凭证的漏洞，侵入托管Gemini模型的独立云测试环境，拷走了 Gemini 4  
  36氪 · 2026-12-30 16:43

- [恒一纪元完成数亿元天使++轮融资](<https://www.itjuzi.com/investevent/14711138>)  
  恒一纪元是一家面向智能体时代的高性能RISC-V CPU芯片企业，专注于为AI推理与智能体场景打造新一代数据中心CPU。公司业务覆盖数据中心、Agent计算、云计算等主流赛道，输出芯片产品与整体解决方案，满足高算力场景对国产化算力芯片…  
  IT桔子 · 2026-12-30 16:34

- [均路科技：企业AI安全入口](<https://36kr.com/p/4127052791945984?f=rss>)  
  从入口守住企业AI 2026年，大模型正从“回答问题”走向“执行任务”，持有真实权限、接触真实数据的数字员工进入企业。能力每上一个台阶，都需要一层独立的信任基础设施。均路科技定位为企业使用AI的安全防护入口与全过程安全管家，让模型调用、数据  
  36氪 · 2026-12-30 16:29

- [千诀科技完成数亿元B1轮融资](<https://www.itjuzi.com/investevent/14711076>)  
  千诀科技是一家专注于具身大脑研发的高科技公司，对标美国初创公司Physical Intelligence，致力于构建自主决策机器人智能体，帮助机器人迈向通用场景。发布了产品级机器人感知与决策大模型。截至目前，千诀的大模型已经在多个场景…  
  IT桔子 · 2026-12-30 10:56

- [宇生月伴获得近亿人民币Pre-A轮融资](<https://www.itjuzi.com/investevent/14711071>)  
  宇生月伴专注研发多模态语音对话大模型与Voice Agent产品，让人机交互更自然、高效、直观。近日，宇生月伴宣布完成近亿元Pre-A 轮融资，由云启资本、香港科技园共同企业加速基金\(HKSTP Co-Acceleration Fun…  
  IT桔子 · 2026-12-30 09:52

- [Will OpenAI’s IPO Be a Tax Windfall for California?](<https://www.theinformation.com/articles/will-openais-ipo-tax-windfall-california>)  
  The Information · 2026-12-30 09:30

- [SEC Asked Extensive Questions Around Anthropic’s Compute Deals Before IPO](<https://www.theinformation.com/briefings/sec-asked-extensive-questions-around-anthropics-compute-deals-ipo>)  
  The Information · 2026-12-30 08:47

- [60 of our biggest announcements in 2026](<https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/>)  
  A month-by-month timeline of 60 of our top Google AI launches in 2026, including Gemini 4, Gemini Omni, Pixel 11, and…  
  Google AI · 2026-12-29 23:00

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [国科睿源完成天使轮融资](<https://www.itjuzi.com/investevent/14709761>)  
  国科睿源专注于直流微电网的核心技术与解决方案，致力于通过芯片级创新，为新一代智能网联汽车、算力卫星、AI数据中心、新型智能工业装备等提供边缘侧的底层电力支撑。近日，国科睿源正式宣布完成超千万天使轮（首轮）融资，由藏泽资本、国科先行、杭…  
  IT桔子 · 2026-12-29 17:34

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

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 2 页
