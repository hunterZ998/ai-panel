# 具身智能

[返回面板](../README.md) · 第 1 / 1 页

## 赛道研究

**用真机复测检验仿真训练的收益**　世界模型有助于复现昂贵或少见的训练场景。长时程漂移、摩擦和接触力误差会影响迁移，因此要在相同任务上比较真机表现。

验证　观察引入仿真前后的真机任务成功率、接管次数与训练成本。

出处　AI策略组-本周三知-20261101.docx，第 5 段

**仿真得分能预测机器人在真机上的表现吗？**　周报把仿真用于机器人策略评测，也指出摩擦、接触力和长时程漂移会限制评测的可信度。据此可检验：在涉及接触的操作中，仿真给策略排出的名次或估计的成功率，可能偏离同一任务的真机结果。

出处　AI策略组-本周三知-20261101.docx · 正文第5段

- 支持 · [同任务比较中，仿真场景与真机的匹配程度影响策略排名](<https://www.withplayground.ai/blog/sim-to-real-gap>) · 同任务评测中，未复刻真机场景的仿真排名与真机排名相关系数为 0.75；场景匹配的研究中为 0.91。跨团队、跨场景的 260 组比较中，仅 73% 选出同一胜者。结果支持跨场景使用时需真机核验；视觉、设备也会影响排序，无法单独归因于摩擦误差。

- 削弱 · [Genie Sim 的 22 组配对测试中，仿真与真机得分高度一致](<https://arxiv.org/html/2611.15020v1>) · 局部反例。研究者用真机数据微调策略并对齐场景，在 22 组机器人和任务配对上测得评分相关系数 0.9686、平均绝对误差 0.0405。对这些已经校准的任务，仿真可以较好预测真机评分。该结果未检验向新材质、新设备或新生产线迁移。

## 相关资讯 · 34 条

- [Infinite Hands: Healthcare’s Robotics Moment](<https://www.a16z.news/p/infinite-hands-healthcares-robotics>)  
  The spreading wide my narrow Hands To gather Paradise — Emily Dickinson, “I dwell in Possibility” AI is democratizing…  
  a16z · 2026-12-04 02:30

- [“梁文锋们”进军具身智能](<https://www.163.com/dy/article/LD974EGP05199NPP.html>)  
  网易科技频道 · 网易号 · 2026-12-04 02:30

- [创立OpenAI是为了在人类阵营抗衡谷歌？马斯克1小时长谈宇宙意义与生命未来：未来人机差距就像肉眼追子弹](<https://36kr.com/p/4096443923498243?f=rss>)  
  在特斯拉的展示空间里，一辆金色的 Cybercab 停在正后方，两侧各站着一台 Optimus 人形机器人。坐在 埃隆·马斯克 对面的，是美国犹太裔主流文化评论杂志《Tablet》的资深主编利尔·莱博维茨（Liel Leibovitz）。  
  36氪 · 2026-12-03 21:14

- [阿里字节小米，开始抢机器人饭碗？](<https://36kr.com/p/4096397341967364?f=rss>)  
  12月1日，DeepSeek被曝正在小规模招聘具身智能人才；12月2日，小米发布了一款具身智能新模型；12月3日，又传出消息，MiniMax和月之暗面也开始物色具身智能方向的人才。 短短三天，四家AI公司都有了新动作。 AI办公、AI编程、  
  36氪 · 2026-12-03 21:07

- [RSI 是一个好概念，但有些实话还是要说](<https://36kr.com/p/4096443894367497?f=rss>)  
  “无限加速”“左脚踩右脚”，是 RSI（Recursive Self-Improvement，递归自我改进）最诱人的想象。 具身智能领域，它意味着机器获得改进自己的能力，再用更强的自己制造下一次进步。沿着这个设想走下去，通往更高智能的道路，  
  36氪 · 2026-12-03 20:50

- [Omdia：2031 年人形机器人出货量将超 112 万台，灵巧手与触觉感知是商用核心瓶颈](<https://www.ithome.com/1/036/596.htm>)  
  IT之家 12 月 3 日消息，人形机器人代表着一个快速增长的新兴市场，当前部署主要集中在低风险、容错率较高的企业级岗位。现阶段人形机器人的运动控制与环境感知技术已取得显著进展，但具备触觉反馈的灵巧操作手仍是制约其大规模落地的关键瓶颈…  
  IT之家 · 2026-12-03 20:24

- [具身智能最大谎言被拆穿](<https://36kr.com/p/4096318115775235?f=rss>)  
  热血PPT外，机器替人，正在反噬具身智能。 “机器替人”是融资故事，不是生意。 替人喊得越响，退潮来得越快。 现在，大家终于回过味来了——“替人”原来是具身智能最性感的坑。 过去两年，投资人最爱听的故事是“一个机器人顶三个普工”，发布会大屏  
  36氪 · 2026-12-03 19:23

- [这12家企业，撑起人形机器人数据的半边天](<https://36kr.com/p/4096347779531529?f=rss>)  
  2026年春节后，海天瑞声接到智元的一笔真机遥操订单。项目起步投入逾100台机器人，稳定运行后扩至数百台。同年，智元孵化了自己的数据供应商觅蜂科技。觅蜂董事长姚卯青称，智元同样是觅蜂的客户，采购时先看现有数据能否覆盖需求，缺的任务再派人采集  
  36氪 · 2026-12-03 18:41

- [央地企协同：天津东疆、中国信通院工物所联合星忆智能，共建具身智能数据跨境服务中心](<https://36kr.com/p/4096267788485126?f=rss>)  
  具身智能出海迎来制度级基础设施。作为首批试点企业，星忆智能将深度参与物理数据跨境全流程落地验证，推动“合规+金融”服务机制在真实业务场景跑通，助力中国具身智能安全、高效走向全球。 12 月 2 日，2026（第二届）“人工智能 +” 产业生  
  36氪 · 2026-12-03 18:26

- [大模型天才，集体转向机器人](<https://36kr.com/p/4096261676811008?f=rss>)  
  大模型行业还在疯狂抢人， 一批做大模型的人，却开始转身去造机器人了。 近日，据《晚点LatePost》报道，前Kimi、混元研究总监谭旭加入智元机器人，负责下一代具身模型研发。 无独有偶。《Z Finance》也报道称，前OpenAI研究员  
  36氪 · 2026-12-03 18:14

- [上富电技获得战略投资](<https://www.itjuzi.com/investevent/14709158>)  
  上富电技是一家汽车辅助驾驶安全服务商，主营产品包括超声波感应系统、影像监测系统、微波雷达探测系统和先进驾驶辅助系统\(ADAS\)。近日，上富电技获得战略投资，智元机器人投资。  
  IT桔子 · 2026-12-03 17:07

- [夏仙创新获得数千万人民币种子轮融资](<https://www.itjuzi.com/investevent/14709133>)  
  夏仙创新专注机器人操作零样本泛化，提出以物体为中心的 ORGA 架构，让机器人从少量示教中理解物体结构、空间约束与交互关系，而非死记动作轨迹，从而在新物体、新场景、新本体中举一反三完成操作。近日，夏仙创新获得数千万人民币种子轮融资，广…  
  IT桔子 · 2026-12-03 16:50

- [智元机器人两个月估值涨百亿，港股IPO仍无下文](<https://36kr.com/p/4095006092657413?f=rss>)  
  给葡萄缝针的机械臂、自动驾驶自行车、螃蟹壳做的火星车，这些B站科技区的硬核发明，都出自UP主“稚晖君”之手。这位拥有280多万粉丝的博主还有一个身份：智元机器人联合创始人、总裁兼CTO彭志辉。 12月1日，中新经纬从智元机器人处获悉， 智元  
  36氪 · 2026-12-02 21:02

- [用心理学解释，为什么我们认为AI和人形机器人有关](<https://36kr.com/p/4094976059949824?f=rss>)  
  许多年前，家里一位长辈问我的职业，我说在做自媒体，主要写AI。他随即问我，你是不是写机器人的？这样的情况发生过不止一次。我可以笃定地说，这些年关于我的职业，澄清最多的问题就是“AI不是机器人”。 再后来，随着具身智能这个所谓赛道的兴起，我发  
  36氪 · 2026-12-02 20:28

- [白泽通境完成种子轮近亿元融资](<https://www.itjuzi.com/investevent/14709129>)  
  白泽通境聚焦‌基础世界模型‌研究，旨在让机器人和无人机真正走进各行各业 。探索”‌隐空间 + 因果推理 + 无标注视频 Scaling‌”的技术路线，将“落地”放在首位 。‌应用场景‌：这套“机器人大脑”不仅应用于‌人形机器人‌，还可…  
  IT桔子 · 2026-12-02 18:13

- [NVIDIA 副总裁 Rev Lebaredian：美国制造业回流靠人机协作](<https://blogs.nvidia.com/blog/gtc-washington-dc-rev-lebaredian/>)  
  NVIDIA 物理 AI 模拟副总裁 Rev Lebaredian 在 GTC 华盛顿站宣布推出人形机器人与导航新开放模型、获安全认证的机器人芯片，以及与 Agile Robots 合作的研究型人形机器人。其中 GR00T 2 在五次演示后任务成功率达 95%，IGX Thor 芯片已获 TÜV Rheinland 安全认证，Agile ONE SN 将于 2027 年初面世。  
  NVIDIA Blog（RSS） · 2026-12-02 09:19

- [我国 AI 核心产业规模超 1.2 万亿元，企业数量超 6600 家](<https://www.ithome.com/1/035/412.htm>)  
  据央视新闻报道，"人工智能 + 制造"专项行动实施以来，我国人工智能核心产业规模超过 1.2 万亿元，企业数量超过 6600 家。规上制造业企业人工智能技术应用普及率超 30%，人形机器人整机产品超 400 款，AI 手机、AI 电脑等智能终端上半年出货量超一亿台。工业和信息化部将持续推动攻坚高端芯片、底层算法等关键核心技术，并前瞻布局类脑智能、世界模型等前沿技术。  
  IT之家·人工智能 · 2026-12-02 08:42

- [MIT 讲座探讨 AI 玩具与聊天机器人对儿童的影响](<https://news.mit.edu/2026/children-ai-and-chatbots-1201>)  
  MIT 举办 Arthur Miller 科学伦理讲座，主题为“人工伴侣：AI 玩具对童年未来的意义”，设置研究展示与专家讨论环节。Snorble CEO Mike Rizkalla 称物理 AI 与 humanoid robotics 投资从 2010-2020 年的不足 $4 billion 增至 2020 年的 $4.9 billion。  
  MIT News（RSS） · 2026-12-02 06:00

- [MIT CSAIL 与 CMU 提出 Workspace Models，帮机器人学习复杂技能](<https://news.mit.edu/2026/new-form-memory-helps-robots-learn-complex-skills-1201>)  
  MIT CSAIL 与 CMU 提出 Workspace Models，让大型视觉语言模型在离线阶段完成推理，把关键细节蒸馏进小型模块，使机械臂能在毫秒级规划下一步动作。在虚拟与真实机械臂测试中，该系统取放方块成功率约 92%，比次优的智能体关键帧方案高约 25 个百分点，且是具备长期记忆推理能力的模型中最快的。  
  MIT News（RSS） · 2026-12-02 05:35

- [Hugging Face 报告：机器人数据成为平台第二大数据集类型](<https://techcrunch.com/2026/12/01/theres-a-lot-of-open-source-robotics-data-all-of-a-sudden/>)  
  Hugging Face 半年度《State of Open Source》报告显示，2026 年机器人数据已超过除文本生成外的所有类别，成为平台上第二受欢迎的数据集类型。报告称，数千人正录制自家机器人的遥测数据并上传，用于训练物理 AI 模型。  
  TechCrunch：AI（RSS） · 2026-12-02 04:50

- [GITEX GLOBAL 在迪拜开幕：美国科技巨头、欧洲厂商与中国对手罕见同场](<https://the-decoder.com/gitex-global-turns-dubai-into-a-rare-venue-where-us-tech-giants-european-providers-and-chinese-rivals-still-overlap/>)  
  GITEX GLOBAL 于12月7日至11日在迪拜举办第46届展会，主办方预计超6000家参展商和约20万专业观众。华为担任白金赞助商，Microsoft、AWS、Google、Nvidia、AMD、Intel、Oracle 及 Mistral AI 均现身展场或议程，宇树、优必选、AgiBot、LimX Dynamics 等人形机器人集中亮相。  
  The Decoder：AI News（RSS） · 2026-12-02 00:01

- [NVIDIA 以能源、机器人、医疗与量子研究基础设施加速美国领导力](<https://nvidianews.nvidia.com/news/nvidia-accelerates-us-leadership-with-infrastructure-across-energy-robotics-healthcare-and-quantum-research>)  
  NVIDIA 宣布其平台与软件正扩展美国生产力与研究，覆盖能源管理、机器人、无线感知、聚变研究、医疗和量子计算。NVIDIA DSX AI Factory Platform 让 AI 工厂可根据电网信号临时放缓或暂停可等待的工作负载，Nscale 早期测试中在收到电网信号后将 GPU 功耗降低 25%。  
  NVIDIA：Newsroom（RSS） · 2026-12-01 18:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [Skild AI 用开源运行时 OpenShell 为智能体机器人加上安全沙箱](<https://www.skild.ai/blogs/skild-nvidia-openshell>)  
  Skild AI 展示用开源运行时 OpenShell 为写代码控制机器人的智能体构建安全沙箱，限制其可改文件与可访问服务。智能体通过唯一的 Python 解释器调用机器人本地 API，硬件限制由独立进程校验；OpenShell 默认拒绝外连，仅放行语言模型 API、机器人本地 API 和 Skild 博客。  
  Skild AI 官方博客 · 2026-12-01 08:00

- [3D 操作草图让机器人数据生成变得可控](<https://research.beingbeyond.com/sketch>)  
  研究团队提出用 3D 操作草图同时引导视频生成与机器人动作恢复，让数据生成更可控。在 72 个案例中，Sketch 轨迹重放成功率为 40.3%，Do as I Do 为 18.1%；仿真闭环策略整体成功率 Sketch 达 22.04%，Phantom 为 13.82%，DexImit 为 6.25%。在 Adam-U 真机上，648 条演示时 Sketch 在 100 次试验中成功 41 次。  
  BeingBeyond：具身智能研究 · 2026-12-01 00:00

- [Token卷到触觉了！机器人终于有了通用手感](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247942770&idx=1&sn=8fa8b6872870888a01b478c05b7bbaac>)  
  量子位 · 2026-11-10 13:24

- [中国卷大模型，美国缺机器人：在硅谷做具身智能背后的「中国启示录」](<https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA%3D%3D&mid=2247748707&idx=2&sn=9961a7f19de98ddc48368a8305639d3b>)  
  AI科技评论 · 2026-11-10 09:30

- [500小时人类视觉-触觉数据，到底能让机器人学到什么？\| GAIR Paper 140](<https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA%3D%3D&mid=2247748650&idx=2&sn=b1bb761d93a9cf76643161b247f47a27>)  
  AI科技评论 · 2026-11-09 16:16

- [苹果罕见公布人形机器人进展，宇树 G1 背着一台跑千问的 Mac mini](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115625&idx=1&sn=5c60f9caed20fc1741a5bd18de6c45e4>)  
  APPSO · 2026-11-09 15:41

- [具身智能出海，物流先行](<https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw%3D%3D&mid=2247940695&idx=2&sn=6c551886ee57dd136d7f99371d2c7fb0>)  
  量子位 · 2026-11-09 15:07

- [State of the Themes](<https://www.citriniresearch.com/p/state-of-the-themes-556>)  
  We started in AI, and repeated the blueprint with fiscal primacy, GLP-1s, robotics, energy, defense, healthcare… …and…  
  Citrini Research · 2026-11-05 04:28

- [深度丨宇树上市首份季报：增收不增利，具身智能开始为模型和算力买单](<https://mp.weixin.qq.com/s?__biz=MzA3NzUxMzM5MQ%3D%3D&mid=2453901261&idx=1&sn=66e992da6fed1ed0a81d25ec8da5191c>)  
  Z Finance · 2026-11-01 19:52

- [154. 对Dyna创始人Lindon的3小时访谈：机器人世界的迷雾、分歧与抉择，修心、《沉思录》与王阳明](<https://www.xiaoyuzhoufm.com/episode/6acf81f0195d838e2af1e281?utm_source=rss>)  
  今天我们的嘉宾是一位美国连续创业者，Dyna Robotics创始人兼CEO Lindon Gao。此前，他做过两段生意，一次完整的创业。Dyna可以说是他的第四次创业了。 在硅谷，Dyna和之前来过我们节目的Pi（Physical…  
  张小珺商业访谈录 · 2026-10-15 08:00

- [Robotics Tipping Point: A Citrini Field Trip](<https://www.citriniresearch.com/p/robotics-tipping-point-a-citrini>)  
  Under its new branding of “Physical AI” , is robotics evolving from Bay Area backwaters to a true technological renai…  
  Citrini Research · 2026-09-16 22:34

[返回面板](../README.md) · 第 1 / 1 页
