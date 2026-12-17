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

## 相关资讯 · 26 条

- [梁文锋投了个95后，公司才成立一个月](<https://36kr.com/p/4116247920445697?f=rss>)  
  近日，企查查显示，具身智能公司理格万物完成工商变更，天使轮投资方曝光。 阵容堪称豪华，包括红杉中国、砺思资本、DeepSeek、逐际动力等，投后估值7000万美元。 最大的看点在DeepSeek，此前它极少对外投资，这次却出现在一家9月才成  
  36氪 · 2026-12-17 21:07

- [波士顿动力 Atlas 机器人在现代汽车工厂打工一周：零部件排序完成率 98%，但还是干得太慢](<https://www.ithome.com/1/043/732.htm>)  
  IT之家 12 月 17 日消息，当地时间 12 月 16 日，波士顿动力（Boston Dynamics）公布人形机器人 Atlas 在美国佐治亚州现代汽车集团 Metaplant America（HMGMA）工厂完成为期一周的概念…  
  IT之家 · 2026-12-17 20:35

- [宇树首批“天才少年”赞助名单公布：42 个项目入选，其中有两个高中生](<https://www.ithome.com/1/043/710.htm>)  
  IT之家 12 月 17 日消息，宇树科技今日公布 2026 年度“天才少年”赞助项目评审结果 。 该项目自 2026 年 8 月起首次开放申报，面向高中到研究生学历的学生；截至 10 月 20 日第一期结束，共收到来自海内外中学、高…  
  IT之家 · 2026-12-17 19:18

- [36氪首发丨前智元早期团队获奇绩投资，推出全身 UMI 数采设备](<https://36kr.com/p/4116188484077318?f=rss>)  
  真机级全身协同具身数采系统 Whole Body UMI（图源/企业） 本文约 3500 字，建议阅读 9 分钟 作者丨欧雪 编辑丨袁斯来 硬氪获悉，具身数据与全身遥操作公司歌渡科技已完成数百万元天使轮融资，由奇绩创坛独家投资。本轮融资将用  
  36氪 · 2026-12-17 18:43

- [歌渡科技已完成数百万元天使轮融资](<https://www.itjuzi.com/investevent/14710193>)  
  歌渡科技致力于为机器人精细操作落地提供接触智能数据解决方案，结合可穿戴视觉触觉采集、全身位姿捕捉、VSLAM 定位能力，不需要搭建数采样板间，使用自研的指套采集方案，能够在正常的工作过程中直接采集视觉、触觉、全身位姿等多模态数据，并通…  
  IT桔子 · 2026-12-17 18:39

- [OpenAI Skydive一夜创飞具身智能，宇树才是“大睡理论”面壁人](<https://36kr.com/p/4116051510461958?f=rss>)  
  具身模型，又被创飞了？ OpenAI12月14日发布了Skydive，这是一个替人操作电脑的 AI智能体助手 ，速度和交互方式都有了新升级。 但让人惊讶的是，一群开发者给它接上摄像头和控制界面后，机械臂也开始听指挥了。 抓东西、装礼盒、扫桌  
  36氪 · 2026-12-17 17:43

- [独家｜顺丰在具身智能圈当“捕手” 正让墨奇的机器人在华南仓测试](<https://www.tmtpost.com/8244707.html>)  
  从星动纪元到自变量，再到墨奇智能，顺丰接触的是不同技术路线的具身智能公司。其角色正从机器人企业争取的物流场景客户，延伸为通过产业投资参与技术发展的产业资本。  
  钛媒体 · 2026-12-17 17:42

- [潜界科技完成天使轮的数亿元人民币融资](<https://www.itjuzi.com/investevent/14710157>)  
  潜界科技是一家UTAM具身全模态世界模型提供商，形成UTAM（Unified Tactile Action Model）具身全模态世界模型。打通视频、语言、机器人状态、动作与触觉等多模态数据的采集、清洗、时间同步、对齐、标注和训练链路…  
  IT桔子 · 2026-12-17 14:35

- [Western获得8000万美元A轮融资](<https://www.itjuzi.com/investevent/14710147>)  
  Western是一家运动部件制造商，专注自研并量产无人机无刷电机与机器人一体化执行器，面向自主飞行器、人形机器人赛道。产品共用一套磁学底层架构，无人机电机适配 1–3 组各类无人机平台，机器人执行器覆盖人形、移动机器人不同扭矩需求。公…  
  IT桔子 · 2026-12-17 14:07

- [从“人适应床”到“床适应人”：舒达首发「AI 睡眠世界模型」，开启具身智能卧室新纪元](<https://36kr.com/p/4115714193327617?f=rss>)  
  12月16日，「舒达AI 具身智能睡眠科技课题研讨会」在深圳INNO100 举办。舒达（Serta）特邀中国科学院计算技术研究所张迎伟、CrossFit 中国区负责人“撸铁老爹EZ”、智能硬件与手机生态资深从业者“一匹老万”（万志强）及科技  
  36氪 · 2026-12-17 13:03

- [π1发布，机器人操作能力远超GPT，电商打包能连干5小时](<https://36kr.com/p/4115690678503172?f=rss>)  
  12月16日晚，美国机器人模型企业Physical Intelligence（简称PI）正式发布了新一代机器人基础模型π₁，一款动作原生多模态模型。 ▲（图源：X） 不同于此前π₀系列的训练路线，该模型将机器人动作与图像、视频和语言一同纳入  
  36氪 · 2026-12-17 10:32

- [硅基方舟获得A轮融资](<https://www.itjuzi.com/investevent/14710109>)  
  硅基方舟是文商体旅行业具身智能应用与生产力服务提供商，以自研 AIE-Agent OS 智能底座和 Arkasil OS 具身操作系统为核心，融合行业知识图谱与具身执行，打造“稳定胜任、持续评测、自主进化”的行业具身智能体。近日，硅基…  
  IT桔子 · 2026-12-17 10:01

- [DeepSeek首次投一位95后](<https://36kr.com/p/4115644776023554?f=rss>)  
  投资界跟踪发现，国家企业信用信息公示系统显示，由俞涛创立的通用具身智能公司理格万物（Grid Robotics）正式完成工商变更，穿透下来首轮全部投资方浮出——Monolith砺思资本、DeepSeek、红杉中国、逐际动力。 这是DeepS  
  36氪 · 2026-12-17 09:40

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

- [State of the Themes](<https://www.citriniresearch.com/p/state-of-the-themes-556>)  
  We started in AI, and repeated the blueprint with fiscal primacy, GLP-1s, robotics, energy, defense, healthcare… …and…  
  Citrini Research · 2026-11-05 04:28

- [深度丨宇树上市首份季报：增收不增利，具身智能开始为模型和算力买单](<https://mp.weixin.qq.com/s?__biz=MzA3NzUxMzM5MQ%3D%3D&mid=2453901261&idx=1&sn=66e992da6fed1ed0a81d25ec8da5191c>)  
  Z Finance · 2026-11-01 19:52

- [154. 对Dyna创始人Lindon的3小时访谈：机器人世界的迷雾、分歧与抉择，修心、《沉思录》与王阳明](<https://www.xiaoyuzhoufm.com/episode/6acf81f0195d838e2af1e281?utm_source=rss>)  
  今天我们的嘉宾是一位美国连续创业者，Dyna Robotics创始人兼CEO Lindon Gao。此前，他做过两段生意，一次完整的创业。Dyna可以说是他的第四次创业了。 在硅谷，Dyna和之前来过我们节目的Pi（Physical…  
  张小珺商业访谈录 · 2026-10-15 08:00

[返回面板](../README.md) · 第 1 / 1 页
