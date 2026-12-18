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

## 相关资讯 · 28 条

- [九部门发布人形机器人产业标准体系建设指南](<https://www.163.com/dy/article/LEEP91BH0550WHYR.html>)  
  网易科技频道 · 网易号 · 2026-12-18 16:39

- [九部门发布人形机器人产业标准体系建设指南](<https://www.163.com/dy/article/LEEOVKA005346RC6.html>)  
  网易科技频道 · 网易号 · 2026-12-18 16:34

- [LionsBot获得8440万美元B+轮融资](<https://www.itjuzi.com/investevent/14710258>)  
  LionsBot是一家商用自主清洁机器人研发商，面向机场、医院、购物中心、仓库、工厂等商业与工业场景，开发 AI 自主洗地、扫地、吸尘机器人。依托自研 LionsOS 机器人操作系统与 LionsCloud 云端集群管控平台，结合激光…  
  IT桔子 · 2026-12-18 16:30

- [刚刚，Anthropic联手Arm抢定物理AI标准，英飞凌、恩智浦等200家客户先行，宇树G1已接入相关框架](<https://36kr.com/p/4117343054024961?f=rss>)  
  当具身智能企业还在竞相训练模型、推动人形机器人尽早进厂时，Anthropic 正在探索另一条物理 AI 的落地路径： 让工厂和实验室里已经存在的各类设备接入大模型，协同起来干活。 当地时间 12 月 16 日，Anthropic 联手芯片设  
  36氪 · 2026-12-18 16:26

- [中国石油发布能源化工具身智能大脑：无人实验室完成验证，样品瓶识别准确率达 98%](<https://www.ithome.com/1/044/013.htm>)  
  IT之家 12 月 18 日消息，据“中国石油报”公众号今日报道，中国石油数智研究院发布面向能源化工行业的具身智能大脑，并在无人实验室完成应用验证。从样品识别、容器抓取到定量移液、跨工位送检， 机器人自主完成连续作业 。 官方介绍称，…  
  IT之家 · 2026-12-18 14:59

- [AI卷到了床上](<https://36kr.com/p/4117233608855558?f=rss>)  
  科技圈的下一场竞争，可能发生在人睡着以后。 2026年，睡眠突然挤满了科技圈的人。小米出身的管理者接连把创业方向押在睡眠上，做人形机器人的智元出现在两家睡眠创业公司的股东名单里，美国公司Eight Sleep获得15亿美元估值，产品是一套起  
  36氪 · 2026-12-18 13:36

- [猎头今年赚翻了](<https://36kr.com/p/4117040353020163?f=rss>)  
  世人只知AI圈天价薪酬，却不知猎头闷声发财。 这一年热流涌动——2025年下半年至今年夏天，AI和具身竞赛拉开，头部创业公司融资火爆，挖人行情随之如日中天。 “某头部猎头做成一个具身智能AI算法专家千万级别的单，费率高达26%，单单一笔回款  
  36氪 · 2026-12-18 09:36

- [35亿理财风波发酵之际，宇树科技正忙着拓展地方“朋友圈”](<https://36kr.com/p/4116385177487361?f=rss>)  
  上市刚刚4个月，具身智能龙头宇树科技就要拿六成募资去做理财。 12月15日，宇树科技发布公告称，计划使用不超过35亿元的闲置募集资金（含超募资金）进行阶段性现金管理，购买安全性高、流动性好的保本型产品，期限为董事会审议通过后12个月。 今年  
  36氪 · 2026-12-18 08:14

- [梁文锋投了个95后，公司才成立一个月](<https://36kr.com/p/4116247920445697?f=rss>)  
  近日，企查查显示，具身智能公司理格万物完成工商变更，天使轮投资方曝光。 阵容堪称豪华，包括红杉中国、砺思资本、DeepSeek、逐际动力等，投后估值7000万美元。 最大的看点在DeepSeek，此前它极少对外投资，这次却出现在一家9月才成  
  36氪 · 2026-12-17 21:07

- [歌渡科技已完成数百万元天使轮融资](<https://www.itjuzi.com/investevent/14710193>)  
  歌渡科技致力于为机器人精细操作落地提供接触智能数据解决方案，结合可穿戴视觉触觉采集、全身位姿捕捉、VSLAM 定位能力，不需要搭建数采样板间，使用自研的指套采集方案，能够在正常的工作过程中直接采集视觉、触觉、全身位姿等多模态数据，并通…  
  IT桔子 · 2026-12-17 18:39

- [潜界科技完成天使轮的数亿元人民币融资](<https://www.itjuzi.com/investevent/14710157>)  
  潜界科技是一家UTAM具身全模态世界模型提供商，形成UTAM（Unified Tactile Action Model）具身全模态世界模型。打通视频、语言、机器人状态、动作与触觉等多模态数据的采集、清洗、时间同步、对齐、标注和训练链路…  
  IT桔子 · 2026-12-17 14:35

- [Western获得8000万美元A轮融资](<https://www.itjuzi.com/investevent/14710147>)  
  Western是一家运动部件制造商，专注自研并量产无人机无刷电机与机器人一体化执行器，面向自主飞行器、人形机器人赛道。产品共用一套磁学底层架构，无人机电机适配 1–3 组各类无人机平台，机器人执行器覆盖人形、移动机器人不同扭矩需求。公…  
  IT桔子 · 2026-12-17 14:07

- [火山引擎谭待：微短剧监管对 Seedance 收入没有太大影响](<https://www.ithome.com/1/042/978.htm>)  
  火山引擎总裁谭待在 2026 火山引擎原动力大会上回应微短剧专项治理政策，称 Seedance 视频模型收入没有受到太大影响。目前 Seedance 一半以上收入来自海外市场，短剧在国内 AI 视频市场占比也较低，广告营销、具身智能数据合成、实体工业等场景增幅明显。  
  IT之家·人工智能 · 2026-12-16 17:55

- [Ash-Droid 在 8 GB Jetson 上驱动真实机械臂，技能全部来自仿真](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>)  
  Multiverse Computing 演示 Ash-Droid 在 Jetson Orin Nano Super（8 GB）上端到端驱动 SO-101 机械臂，完成取笔入杯和递零食两项仿真学到的任务，全程无遥操作、无云端。  
  Hugging Face 社区博客 · 2026-12-15 23:47

- [Genmo 发布 Mochi 2：45B 参数机器人世界模型](<https://www.marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control/>)  
  Genmo 发布 45B 参数的稀疏 MoE 视频扩散世界模型 Mochi 2，可同时模拟并控制机器人。该模型在 MolmoSpaces 9 个套件上平均得分 59.59%，但使用原始指令时仅 45.84%，经 Gemini 3.7 Flash 改写提示词后达到 59.59%。实时流水线控制至少需要 1 张 NVIDIA B200，4 张 B200 可降低延迟。  
  MarkTechPost（RSS） · 2026-12-15 20:30

- [🔬 Robotics for Personal Cell Therapy with batch size = 1 — Fred Parietti, Multiply Labs](<https://latent.space/p/multiply>)  
  “Ferraris should be rare. Cell therapy should not be rare.” — Fred Parietti One batch can yield five million identica…  
  Latent Space · 2026-12-08 06:44

- [Infinite Hands: Healthcare’s Robotics Moment](<https://www.a16z.news/p/infinite-hands-healthcares-robotics>)  
  The spreading wide my narrow Hands To gather Paradise — Emily Dickinson, “I dwell in Possibility” AI is democratizing…  
  a16z · 2026-12-04 02:30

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

[返回面板](../README.md) · 第 1 / 1 页
