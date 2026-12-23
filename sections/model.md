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

## 相关资讯 · 91 条

- [AMD 探索开放式内存互连方案，联合 Panmnesia 推动 EPYC 处理器实现跨机架 CXL 内存共享](<https://www.ithome.com/1/046/567.htm>)  
  IT之家 12 月 23 日消息，韩国 AI 互连技术企业 Panmnesia 今日宣布与 AMD 达成合作，推进基于 CXL 的 AI 数据中心发展。 双方计划将 Panmnesia 的 PCIe 6.4-CXL 3.2 Fusio…  
  IT之家 · 2026-12-23 21:06

- [无所不能的代码大模型会顺手吃掉机器人吗？206亿巨头PI联创泼冷水：只靠仿真和看视频，就像当年RLHF一样是死路](<https://36kr.com/p/4124745513636358?f=rss>)  
  语言和符号只是露在水面上的冰山一角——物理世界唯一的验证器，只有物理现实本身。 对谈：Dwarkesh Patel × Sergey Levine 点击上方蓝字关注「奇点折射」，与全球顶尖 AI 决策者同频。 通用大模型现在能一口气干完 4  
  36氪 · 2026-12-23 20:08

- [AI硬件窄门：只解决一件事，能养活一家AI硬件公司吗？](<https://36kr.com/p/4124688424114055?f=rss>)  
  过去两年，AI 硬件赛道最热闹的叙事始终围绕着“取代手机”展开。无数团队拿着大模型这把新锤子，急切地想在物理世界里钉出一座“下一代通用计算平台”。但现实很快给出了冷静的反馈：当产品脱离了真实的使用语境，仅仅为了塞进 AI 而创造一个全能却平  
  36氪 · 2026-12-23 20:03

- [AI芯片越强，供电技术越关键！首程控股布局算力背后的电源生意](<https://36kr.com/p/4121598849388551?f=rss>)  
  AI芯片的性能持续提升，但如何让高密度计算设备在有限空间内获得稳定供电，也成为不容忽视的工程问题。2026年10月，首程控股（0697.HK）旗下基金投资上海沛塬电子有限公司，布局人工智能及高性能计算系统的高功率密度集成电源模组领域。 算力  
  36氪 · 2026-12-23 19:19

- [AI算力竞赛中的隐形关键环节，首程控股为何投资一家精密玻璃元件企业？](<https://36kr.com/p/4121610711207938?f=rss>)  
  当市场聚焦高性能AI芯片及大模型时，高速光通信和光互连也在加速升级。2026年7月，首程控股（0697.HK）旗下基金投资深圳烁光精密科技有限公司，切入AI算力光互连产业链上游的精密制造环节。这家成立于2024年的企业，正在探索通过超快激光  
  36氪 · 2026-12-23 19:18

- [姚期智院士孵化，押注Chiplet芯粒技术！首程控股布局大模型推理算力](<https://36kr.com/p/4121613348655104?f=rss>)  
  人工智能产业的算力需求正在从模型训练延伸至大规模推理。越来越多AI产品进入工作和生活场景后，每一次模型调用都意味着计算资源的持续消耗。2026年，首程控股（0697.HK）参与北极雄芯新一轮融资，投资视角进一步延伸至国产大模型推理算力与Ch  
  36氪 · 2026-12-23 19:15

- [38分钟完成DeepSeek模型昇腾平台部署！首程控股投资国产算力的“效率引擎”](<https://36kr.com/p/4121619551358977?f=rss>)  
  国产AI芯片性能持续提升，但模型能否在不同计算平台上顺利运行，并充分发挥硬件能力，仍是产业化过程中绕不开的问题。2026年6月，首程控股（0697.HK）旗下基金投资智子芯元（深圳）科技有限责任公司，切入人工智能算法及高性能算子的自动化开发  
  36氪 · 2026-12-23 19:12

- [在乌兰察布，揭开中国大模型公司的算力版图](<https://36kr.com/p/4124681232257033?f=rss>)  
  文｜李炤锋 编辑 \| 张雨忻 “这几家客户里，最大的是字节。像我们这样的厂商，很多都靠字节养着。” 谈起国内哪家大模型公司对机房的需求最大，一家AI数据中心（AIDC）运营商的相关负责人陈岩（化名）这样说。在乌兰察布，除了字节，大量租用机房  
  36氪 · 2026-12-23 18:43

- [杨植麟和梁文锋，争当“闪电侠”](<https://www.tmtpost.com/8249698.html>)  
  月之暗面发布首款Flash模型，价格对齐DeepSeek V4.1 Flash  
  钛媒体 · 2026-12-23 17:08

- [淘肯智能宣布完成8000万元天使轮融资](<https://www.itjuzi.com/investevent/14710574>)  
  淘肯智能成立于2026年，是一家大模型推理服务公司，业务覆盖Token工厂等。公司日前宣布已于近期完成8000万元天使轮融资，投后估值1.28亿元。本轮融资由智谱、并行科技、趋境科技、共绩科技等共同参与。本轮资金将主要用于扩建Toke…  
  IT桔子 · 2026-12-23 15:28

- [PH今日热榜 \| 2026-12-23](<https://decohack.com/producthunt-daily-2026-12-23/>)  
  Shop Honestly：在你购物的地方，看到真实的社交媒体评价。；Claude Opus 5.6：Anthropic推出了新的模型，用于编码、设计和3D构建。；Recupra：找回因空缺时段而损失的诊所收入  
  Product Hunt 中文 · DecoHack · 2026-12-23 15:00

- [从200万字到4分钱，Kimi 的杨植麟变了](<https://36kr.com/p/4124213974079110?f=rss>)  
  月之暗面每获得一个付费用户需要投入多少钱？一个付费会员平均每个月消耗多少算力？企业客户的API业务毛利率是多少？海外用户在订阅到期之后，还有多少人愿意继续付费？ 两年多以前，杨植麟曾经遇到过一个幸福的烦恼。 2024年3月，月之暗面宣布，旗  
  36氪 · 2026-12-23 12:03

- [Micro1收购All Hands](<https://www.itjuzi.com/merger/14729>)  
  All Hands是一家开源 AI 技术服务商，主推 OpenHands 自主软件开发智能体平台，项目前身为 OpenDevin。产品采用 MIT 开源许可，不绑定单一大模型，可在隔离沙箱中独立完成代码编写、测试、依赖管理、问题排查等…  
  IT桔子 · 2026-12-23 11:41

- [澜昆微电子获得新一轮数亿元Pre-A轮融资](<https://www.itjuzi.com/investevent/14710506>)  
  澜昆微电子是一家光互连企业。公司聚焦算力互连（scale-up）赛道，重点研发高带宽光接口（OIO）芯片及芯粒集成方案，产品同时覆盖NPO/CPO核心芯片和模块小型化方案。通过与国内头部计算、交换芯片和整机企业的合作，为大规模AI算力…  
  IT桔子 · 2026-12-23 10:04

- [The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](<https://openai.com/index/chatgpt-financial-services-updates>)  
  Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial s…  
  OpenAI · 2026-12-23 03:00

- [德豪润达宣布拟收购临港元企51%股权](<https://www.itjuzi.com/merger/14719>)  
  临港元企是一家AI算力服务商，目前主要从事算力服务，通过采购并持有服务器及配套设施，结合设计与运维能力，向客户提供算力支持。德豪润达12月22日公告，公司拟以现金支付方式，收购上海商汤智能科技有限公司和上海临港数创经济发展有限公司分别…  
  IT桔子 · 2026-12-22 18:10

- [LFM3-DFlash2](<https://www.producthunt.com/products/lfm2>)  
  Run on-device LLMs up to 4.5x faster with draft trees  
  Product Hunt · English · 2026-12-22 03:09

- [Hebbia gets the right answer in 40% fewer steps with GPT-6.3](<https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra>)  
  With GPT-6.3 Astra, Hebbia helps deal teams spend less time piecing together numbers and more time weighing what they…  
  OpenAI · 2026-12-21 08:00

- [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>)  
  Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, wi…  
  OpenAI · 2026-12-21 08:00

- [E265｜AI十倍速的一周：聊聊Skydive、Astra6.3和被吃掉的垂直模型](<https://sv101.fireside.fm/279>)  
  12月11日，OpenAI发布新旗舰模型GPT-6.3 Astra，随后一批实测视频迅速刷屏：Astra把碎纸机里的纸拼了回去，只看笔杆的晃动就能猜出写了什么字，几乎每一条都在展示算力的暴力美学。 三天后，12月14日，OpenAI又…  
  硅谷101 · 2026-12-21 07:00

- [用户称 Opus 5.5 拒绝处理任何“生物相关”代码](<https://news.ycombinator.com/item?id=50968353>)  
  一名生物医学博士后发帖称，Opus 5.5 近日拒绝处理其“机器学习用于生物学”的代码，会话被安全机制标记为 \[bio\]。该用户表示其工作只是分析健康供体的稳态数据，并称 Fable 5.2 目前仍可正常使用。  
  Hacker News：AI 热帖 · 2026-12-20 02:29

- [Scoop: Hassan targets Burgum over AI and data centers](<https://www.axios.com/2026/12/18/hassan-burgum-interior-data-centers-ai>)  
  Sen. Maggie Hassan \(D-N.H.\) is zeroing in on Interior Secretary Doug Burgum — his reported AI investments and his dep…  
  Axios · 2026-12-19 03:00

- [Qodo reviews code 1.5x as fast with 50% fewer tokens](<https://openai.com/business/customer-stories/qodo>)  
  GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings user…  
  OpenAI · 2026-12-18 08:00

- [Google.org 设立研究激活基金，资助科学家验证 AI 生成假设](<https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/>)  
  Google.org 设立新的研究激活基金，为科学家提供算力、技术和资金，帮助其将 AI 辅助提出的假设推进到真实实验。首批九家机构获资助，涵盖癌症风险、抗病香蕉、mRNA 疗法等方向。Google 称，Gemini 模型在 Co-Scientist 等科学智能体框架中可加速假设生成，但实验室验证资源不足成为新瓶颈。  
  Google Blog：Models &amp; Research · 2026-12-18 01:00

- [大模型跨 GPU 节点训练：在哪里切分模型（上篇）](<https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/>)  
  AWS 在 p5en.48xlarge 节点上的内部测试显示，把 TP 16 跨节点切分会损失 47% 吞吐量，而 EFA 静默回退到 TCP sockets 会损失 64%。文章给出五步多节点训练工作流：验证 NCCL 走 EFA、读取节点拓扑、把张量并行留在节点内、按拓扑排序 rank、让调度器就近放置节点。测试中布局的影响远大于节点放置，节点间距拉大 27% 仅损失约三分之一百分点吞吐。  
  AWS Machine Learning Blog · 2026-12-18 00:07

- [大模型跨 GPU 节点切分指南（下）：推理部署](<https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-2-inference/>)  
  AWS 给出跨 GPU 节点推理的五条决策规则：模型放得下就复制，放不下就把 pipeline parallelism 放在节点间、tensor parallelism 留在节点内。  
  AWS Machine Learning Blog · 2026-12-18 00:07

- [用 SageMaker AI optimizer 从基线到最佳模型：微调与托管实战](<https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/>)  
  文章以 Banking77 银行客服意图分类为例，演示 Amazon SageMaker AI optimizer 的智能体如何提出计划、设定评估指标、测试 Bedrock 与 JumpStart 上的现成模型建立基线，再按需进行提示词优化与微调，并在排行榜上比较后部署最佳模型。  
  AWS Machine Learning Blog · 2026-12-18 00:02

- [研究者用 Claude 与 GPT 在数字档案中发现 1593 年莎士比亚法庭文件](<https://the-decoder.com/ai-models-uncover-earliest-known-shakespeare-court-document-from-1593-in-digitized-legal-records/>)  
  一名研究者借助 Claude Fable 5.2 和 GPT-Astra，在 Glyph Machina 数据库中发现了此前未知的 1593 年莎士比亚法庭文件，将莎士比亚与演员 Richard Burbage 的最早已知关联提前了一年半。  
  The Decoder：AI News（RSS） · 2026-12-17 23:19

- [Physical Intelligence 发布机器人模型 π1，任务时长接近七分钟](<https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/>)  
  Physical Intelligence 发布机器人基础模型 π1，训练时同时使用机器人动作数据与语言、图像、视频。内部测试中，π1 的任务时长增长到接近七分钟，目标是完成拆杂货、做饭、组装线束等更长的多步骤任务。  
  The Decoder：AI News（RSS） · 2026-12-17 23:06

- [Stripe &amp; the APIs of the Future](<https://www.a16z.news/p/stripe-and-the-apis-of-the-future>)  
  Releasing GPT-3 as an API and watching how people used it, for instance, is how OpenAI stumbled onto the idea for Cha…  
  a16z · 2026-12-17 23:02

- [IBM Research 提出程序化推理 ProgInf：把请求编译成可自检的 Python 程序](<https://research.ibm.com/blog/programmatic-inference-compiling-requests-into-self-verifying-programs?utm_medium=rss&utm_source=rss>)  
  IBM Research 提出程序化推理 ProgInf，让程序生成器把请求编译成带检查与修复逻辑的 Python 程序，再由 Granite 4.1 基座模型执行其中的模型调用。在 7 项指令遵循基准上，3B 与 8B 平均分分别提升 4.7 和 5.3 分，3B 加 ProgInf 达到直接推理 8B 的水平（42.1 对 41.0）。目前提供托管演示，适配器与工具包计划后续分享。  
  IBM Research：AI · 2026-12-17 23:00

- [国家能源局预计 2030 年中国算力用电将达 8000 亿千瓦时](<https://www.ithome.com/1/043/771.htm>)  
  国家能源局预计，到 2030 年中国算力用电量将达 8000 亿千瓦时，约占全社会用电量的 6%，相当于 8 个三峡电站的年发电量。电力规划设计总院副院长饶建业称，这是现阶段电力规划的基础保障规模而非上限。清鹏 AI 创始人李中阳认为，中国算力扩张主要受制于芯片供应，储能是现阶段实现算电协同的主要技术手段。  
  IT之家·人工智能 · 2026-12-17 22:48

- [博主演示 GPT-6.3 Astra 解析马赛克并识别文字](<https://www.ithome.com/1/043/767.htm>)  
  博主 @笪屹超人 分享，GPT-6.3 Astra 可直接解析马赛克并准确识别其中的文字，操作仅用 1 分 51 秒。该能力受马赛克形式限制，像素越小识别越准，单块尺寸 20×20 像素以上则无法识别。博主建议打码时用纯色不透明色块完整覆盖，或先涂黑再打码。  
  IT之家·人工智能 · 2026-12-17 22:31

- [清华研究者用 GPT-6.3 Astra 构建椭圆曲线密码理论攻击](<https://the-decoder.com/gpt-6-3-astra-helps-a-tsinghua-researcher-build-a-theoretical-attack-on-widely-used-web-and-bitcoin-encryption/>)  
  清华大学研究者 Kaiyi Zhang 称，他用 GPT-6.3 Astra 在 Codex 中构建了求解椭圆曲线离散对数问题的经典算法，对保护比特币和网页流量的椭圆曲线密码学构成理论攻击。该预印本方法目前仍太慢，无法用于现实攻击，在 256 位曲线上也未超越现有方法。Zhang 表示预印本大部分由 AI 生成，尚无人完整核查并理解其中内容。  
  The Decoder：AI News（RSS） · 2026-12-17 20:47

- [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 语音视频对话模型](<https://the-decoder.com/google-releases-gemini-live-1-and-gemini-live-duplex-1-for-voice-and-video-conversations/>)  
  Google 发布 Gemini Live 1 和 Gemini Live Duplex 1 两款语音视频对话模型，均基于 Gemini 4 Live。Live 1 面向生产环境语音智能体，支持 70 多种语言；Duplex 1 主打英语，可边看实时视频边说话并允许用户插话。  
  The Decoder：AI News（RSS） · 2026-12-17 19:56

- [Pluralis 跨 7 国公网部署 DeepSeek V4 Pro，中位速度 17.8 Token/s](<https://www.ithome.com/1/043/642.htm>)  
  Pluralis Research 宣布通过普通公网连接欧洲 7 个国家的 11 张 NVIDIA RTX PRO 6000 显卡，以流水线并行方式部署运行 1.6 万亿参数的 DeepSeek V4 Pro，单路生成速度中位数达 17.8 Token/s。团队还开源了 Lampas 推理引擎、GPU 内核及相关代码，采用 Apache 2.0 许可证。  
  IT之家·人工智能 · 2026-12-17 18:13

- [蚂蚁百灵 Pacemaker：长程 Agent 训推协同调度如何提速](<https://mp.weixin.qq.com/s/lRddZnlESdRe6maFk1Culg>)  
  蚂蚁百灵提出面向长程 Agent 强化学习的训推协同调度系统 Pacemaker，通过显存水位准入、组完成度优先调度和按训练与收尾耗时切换 GPU，让推理端按训练节奏交付完整样本组。  
  公众号：蚂蚁百灵（Ling） · 2026-12-17 17:02

- [寒武纪确认相关芯片支持超节点技术](<https://www.ithome.com/1/043/550.htm>)  
  寒武纪在投资者互动平台回复称，公司相关芯片支持超节点技术，并称正围绕面向大模型的芯片平台与软件平台项目持续投入研发。超节点通过高速互联协议将多个计算节点紧密连接，逻辑上如同一台计算机协同工作。  
  IT之家·人工智能 · 2026-12-17 16:40

- [火山引擎上线知识引擎 veKnow，支持知识编译与企业上下文](<https://www.ithome.com/1/043/542.htm>)  
  火山引擎宣布面向国内企业用户正式上线知识引擎 veKnow，可嫁接企业数据中台，为智能体、小程序等应用提供知识接入、管理与编译服务。veKnow 主打知识编译和企业上下文两项能力，前者可输出 LLM Wiki、知识图谱、本体模型等编译产物，后者在授权条件下贯通个人、团队、企业三层知识。该引擎支持 OpenAPI、MCP、Skill、CLI 等 10 种接入方式，并已上线火山引擎官网。  
  IT之家·人工智能 · 2026-12-17 16:30

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [20VC: Will OpenAI Be Acquired by Microsoft or IPO in 2027? \| Meta Blocks Instinct: Who Wins the Agent Wars \| Investment Committee; ClickHouse at $25B, Rogo at $3.75B or Exa at $7B? \| Bitcoin Collapse and Cyber Stocks Surge: Too Late To Buy Cyber?](<https://thetwentyminutevc.libsyn.com/20vc-will-openai-be-acquired-by-microsoft-or-ipo-in-2027-meta-blocks-instinct-who-wins-the-agent-wars-investment-committee-clickhouse-at-25b-rogo-at-375b-or-exa-at-7b-bitcoin-collapse-and-cyber-stocks-surge-too-late-to-buy-cyber>)  
  AGENDA: 04:30 – Meta Blocks Instinct on WhatsApp as Amazon Blocks Meta 09:19 – The Rise of AI Agents Could Kill a Gen…  
  20VC · 2026-12-17 15:07

- [🔬 A GPU for Biology — Adrian Veres &amp; Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno>)  
  What’s the most valuable thing an AI model can do for a biologist? Sam Sinai has a pretty good answer. Save them an e…  
  Latent Space · 2026-12-17 10:22

- [Hugging Face 开源 SmolSwarm：用自蒸馏训练智能体协作](<https://huggingface.co/blog/smolswarm>)  
  Hugging Face 开源 SmolSwarm 训练方案，通过对 Qwen3.5-9B 自身成功协作轨迹做自蒸馏，得到面向多智能体协作的 SmolSwarm-9B。  
  Hugging Face 官方团队博客 · 2026-12-17 08:00

- [如何用 Torch-TensorRT-RTX 降低 RTX GPU 上扩散模型的推理延迟](<https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/>)  
  NVIDIA 技术博客讲解如何用 torch.export 与 Torch-TensorRT-RTX 编译 FP8 扩散模型，在 RTX GPU 上加速推理。在 FLUX.2 Klein 4B 和 FLUX 3 Image Klein 上，生成速度最高比 PyTorch eager 快 3.30x，峰值显存降低约四分之一。  
  NVIDIA Technical Blog：Agentic AI / Generative AI · 2026-12-17 00:00

- [LG AI Research 推出 CAD Agent：用自然语言驱动 PCB 设计](<https://www.lgresearch.ai/blog/view?seq=766>)  
  LG AI Research 推出 CAD Agent，工程师在终端用文字描述需求，智能体即可直接操作 KiCad 完成元件布局、布线与设计规则检查。该工具由 LLM 与自研 harness 组成，harness 含 50 条设计命令、强化学习布线模型和基于 KiCad 9 的 PCBWorld 设计引擎，结果保存为 .kicad\_pcb 文件。  
  LG AI Research：官方研究博客 · 2026-12-17 00:00

[返回面板](../README.md) · [下一页](model-2.md) · 第 1 / 3 页
