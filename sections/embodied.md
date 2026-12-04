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

## 相关资讯 · 37 条

- [具身智能的下半场拼的是通用性](<https://36kr.com/p/4097633843107461?f=rss>)  
  具身智能产业的下一轮竞争，有相当一部分会发生在工业和物流自动化市场。面对同一道生产任务，客户的选择可能是现有的专用设备，也可能是装上学习模型的工业机械臂，或者一种新形态的机器人。客户除了看机器现在能按要求完成多少工作，也得考虑换了工件、工位  
  36氪 · 2026-12-04 21:22

- [大模型越强，机器人的“大脑”越不值钱](<https://36kr.com/p/4097835301426822?f=rss>)  
  近日，大模型企业密集招聘具身智能方向人才。 DeepSeek官网正式放出具身智能方向的招聘岗位，挂出的岗位包括多模态理解研究员和Agent数据策略工程师，工作方向覆盖数据、算法、具身智能、机器人仿真和真机验证。 根据《财经》报道��Mini  
  36氪 · 2026-12-04 21:14

- [整机叙事退潮，具身智能进入确定性比拼时代](<https://36kr.com/p/4097761119437833?f=rss>)  
  AI迭代，出了名的快，具身智能的演变也跟上了AI大模型的迭代速度，仅2026年上下半年的变化，就仿佛穿越了一个周期。 一个最直观的感受是，疯狂的投资人，开始收手了。 2026年上半年，国内具身智能领域发生322起融资事件，融资总额高达935  
  36氪 · 2026-12-04 19:14

- [机器人比量产，何小鹏想拿利润“超车”马斯克？](<https://36kr.com/p/4097710397380231?f=rss>)  
  美国当地时间12月3日，特斯拉的2026年度股东大会上，埃隆·马斯克称，公司人形机器人Optimus希望在明年第四季度实现有规模的生产。 他还说，做Demo不难，难的是让机器人“离了人”，在真实的环境里，持续工作。Optimus几乎所有的零  
  36氪 · 2026-12-04 18:42

- [圆桌对话：预见新场景——立足当下落地痛点，共同预见未来可能性 \| 36氪 2026WISE商业之王大会](<https://36kr.com/p/4097733899912192?f=rss>)  
  机器人跨过演示、走向场景的这一年，落地的问题换了一副面孔：过去问「能不能做到」，现在问「敢不敢用、值不值、怎么合作」。11月26日，WISE2026商业之王大会「具身智能&amp;文商旅」分会场在北京亦庄举行——商场、乐园、酒店的运营方与具身智能企  
  36氪 · 2026-12-04 18:17

- [逐际动力张巍：今天市面上的人形，都不是未来规模化应用的机器人](<https://36kr.com/p/4097703517422600?f=rss>)  
  制造具身智能机器人，需要几条产线？ 在逐际动力创始人张巍的构想里，除了制造本体的物理产线，还需要一条持续生产模型与技能的数字产线。因为在他看来，具身智能本质上是制造业。 对于物理产线，在近日举行的首届LIMX DAY上，他直言：“人形机器人  
  36氪 · 2026-12-04 17:23

- [特斯拉机器人明年交付，目标年产百万台，马斯克：全球没对手](<https://36kr.com/p/4097562911835394?f=rss>)  
  只剩大概一年，你就能真正买到特斯拉的擎天柱（Optimus）人形机器人了！ 而且在老马的算盘里，这玩意儿远期要撑起特斯拉大约80%的营收。 刚刚结束的特斯拉2026年度股东大会，信息密度大到离谱。 老马不仅第一次把机器人的交付时间表拍在了桌  
  36氪 · 2026-12-04 15:22

- [从“造脑”到“造身”：大模型公司走向具身智能](<https://36kr.com/p/4097282559645312?f=rss>)  
  12月初，两条招聘信息在AI行业里引起关注。DeepSeek在官网“多模态理解研究员”序列下正式挂出了具身智能方向，团队使命一栏写着一句话：“AGI绝不会止步于文本，迈向AGI的关键一环，在于让模型拥有理解物理世界、改变物理世界的能力”。两  
  36氪 · 2026-12-04 11:53

- [马斯克：特斯拉Optimus人形机器人预计2027年Q4规模化生产](<https://www.163.com/dy/article/LDA33EI20511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-04 10:39

- [微亿智造在港交所上市](<https://www.itjuzi.com/investevent/14709214>)  
  微亿智造是一家工业具身智能机器人公司，致力于提供开箱即用、高度柔性且具备卓越智能水平的工业具身智能机器人（EIIR）产品及解决方案。通过自研的全栈式软硬件系统及全面的系统工程能力，成功开发能自主感知、学习、决策并执行复杂任务的EIIR…  
  IT桔子 · 2026-12-04 10:23

- [微亿智造港交所正式上市](<https://www.itjuzi.com/pre-ipo?comname=%E5%BE%AE%E4%BA%BF%E6%99%BA%E9%80%A0>)  
  微亿智造是一家工业具身智能机器人公司，致力于提供开箱即用、高度柔性且具备卓越智能水平的工业具身智能机器人（EIIR）产品及解决方案。通过自研的全栈式软硬件系统及全面的系统工程能力，成功开发能自主感知、学习、决策并执行复杂任务的EIIR…  
  IT桔子 · 2026-12-04 10:18

- [维泛智能完成数亿元天使轮融资](<https://www.itjuzi.com/investevent/14709211>)  
  维泛智能是一家原生机器人大脑芯片研发商，主要从事具身智能融合芯片研发业务，并提供机器人核心计算方案。近日，维泛智能完成数亿元天使轮融资。本轮融资主要投资方包括老股东燕创集团（连续三轮投资）、乐聚系投资人，以及新股东同新汇金、中关村科学…  
  IT桔子 · 2026-12-04 10:11

- [Infinite Hands: Healthcare’s Robotics Moment](<https://www.a16z.news/p/infinite-hands-healthcares-robotics>)  
  The spreading wide my narrow Hands To gather Paradise — Emily Dickinson, “I dwell in Possibility” AI is democratizing…  
  a16z · 2026-12-04 02:30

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

- [中国出台机器人及相关技术出口管制新规](<https://arstechnica.com/gadgets/2026/11/chinas-new-export-rules-may-block-us-access-to-robotics-hardware/>)  
  中国商务部11月30日宣布扩大出口管制，覆盖65公斤以上足式与轮式机器人、具备无线或卫星通信等特性以及特定速度、跳跃、攀爬性能的机器人，年底前生效。新规还限制机械臂和腿的集成关节等硬件部件出口，Tesla 等依赖中国零部件的美国公司，如用中国组件制造 Optimus 人形机器人，可能受到较大影响。  
  Ars Technica：AI（RSS） · 2026-12-01 06:07

- [3D 操作草图让机器人数据生成变得可控](<https://research.beingbeyond.com/sketch>)  
  研究团队提出用 3D 操作草图同时引导视频生成与机器人动作恢复，让数据生成更可控。在 72 个案例中，Sketch 轨迹重放成功率为 40.3%，Do as I Do 为 18.1%；仿真闭环策略整体成功率 Sketch 达 22.04%，Phantom 为 13.82%，DexImit 为 6.25%。在 Adam-U 真机上，648 条演示时 Sketch 在 100 次试验中成功 41 次。  
  BeingBeyond：具身智能研究 · 2026-12-01 00:00

- [机器人 AI 创业公司 Embo 获 1.1 亿美元种子轮融资，打造机器人世界模型](<https://the-decoder.com/robotics-startup-embo-raises-110-million-in-seed-funding-to-build-world-model-ai-for-robots/>)  
  机器人 AI 创业公司 Embo 宣布完成 1.1 亿美元种子轮融资，由 Andreessen Horowitz 领投，Khosla Ventures、DST Global 和 Nvidia 参投。  
  The Decoder：AI News（RSS） · 2026-11-28 18:48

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

- [优理奇机器人（UniX AI）完成5亿元Pre-A轮融资，推动具身智能规模化落地](<https://www.pedaily.cn/first/190983.shtml>)  
  优理奇智能科技（苏州）有限公司完成5亿元Pre-A轮融资，老股东谢诺投资、涌铧投资超额追加投资，新进机构含绿地集团、柯力传感等。本轮融资将支持其深化具身智能研发与产品迭代，拓展物业、酒店等场景应用，推动产业化落地。（投资界讯） 原文链接  
  投资界 · 2026-11-09 14:47

- [刻行时空完成新一轮近亿元融资，向机器人部署态数据公司全面迈进](<https://www.pedaily.cn/first/190951.shtml>)  
  上海刻行时空科技有限公司完成新一轮近亿元融资，本轮由咏归基金领投，天机TIANJI、常州智融等跟投，本轮资金将重点投入：为机器人提供多样性数据与能力评测的预部署环境高精度姿态追踪与多维度标注的数据理解专用模型加速机器人落地的“采集-训…  
  投资界 · 2026-11-09 13:49

- [原方智能完成数千万元天使轮融资，推进世界模型研发与家庭场景落地](<https://www.pedaily.cn/first/190928.shtml>)  
  11月9日消息，原方（南京）智能科技有限公司近日完成数千万元天使轮融资，由金雨茂物领投，我乐家居、南京市创新投资集团跟投。公司专注具身智能世界模型研发，以家庭服务为核心场景，融资将用于核心技术攻关、产品开发及团队建设，加速技术落地应用…  
  投资界 · 2026-11-09 11:17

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
