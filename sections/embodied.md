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

## 相关资讯 · 24 条

- [北京人形发布通用轮式人形机器人天轶3.0](<https://www.163.com/dy/article/LEGSQSAD0519DFFO.html>)  
  网易科技频道 · 网易号 · 2026-12-19 12:20

- [豆包座舱助手双擎版首搭AIVA ME7具身智能体落地生活](<https://www.tmtpost.com/8246158.html>)  
  何谓AI汽车，有了新的答案  
  钛媒体 · 2026-12-19 11:18

- [本周具身智能概念股接待调研机构数量较为集中](<https://36kr.com/newsflashes/4118522335203591?f=rss>)  
  本周（12月13日至18日），机构调研热情比上周有所降温。根据Wind统计，有161家上市公司接受机构投资者调研，仅约上周一半。单家企业组织的调研机构数量也有所下滑，本周东微半导接待68家机构调研领跑各公司，海伦哲、新和成、亿嘉和等接待约4  
  36氪 · 2026-12-19 10:17

- [机器人数据的下一道关：标准与流动](<https://www.tmtpost.com/8238446.html>)  
  把训练数据砍掉四分之三，机器人为什么学得反而更好了？  
  钛媒体 · 2026-12-19 09:20

- [9点1氪丨民航局建议非必要不携带充电宝乘机；娃哈哈不少员工月薪只发四五百；获利5316万、罚没2.12亿，证监会巨额罚单落地](<https://36kr.com/p/4118455825174793?f=rss>)  
  今日热点导览 苹果收紧Apple账户限制：中国内地需绑定+86手机号、新增90天换区等待期 证监会：持续完善资本市场稳市机制，加强输入性风险防范应对 工信部等九部门印发《国家人形机器人产业标准体系建设指南（2026版）》 AI对数学研究的影  
  36氪 · 2026-12-19 09:10

- [LionsBot获得8440万美元B+轮融资](<https://www.itjuzi.com/investevent/14710258>)  
  LionsBot是一家商用自主清洁机器人研发商，面向机场、医院、购物中心、仓库、工厂等商业与工业场景，开发 AI 自主洗地、扫地、吸尘机器人。依托自研 LionsOS 机器人操作系统与 LionsCloud 云端集群管控平台，结合激光…  
  IT桔子 · 2026-12-18 16:30

- [歌渡科技已完成数百万元天使轮融资](<https://www.itjuzi.com/investevent/14710193>)  
  歌渡科技致力于为机器人精细操作落地提供接触智能数据解决方案，结合可穿戴视觉触觉采集、全身位姿捕捉、VSLAM 定位能力，不需要搭建数采样板间，使用自研的指套采集方案，能够在正常的工作过程中直接采集视觉、触觉、全身位姿等多模态数据，并通…  
  IT桔子 · 2026-12-17 18:39

- [火山引擎谭待：微短剧监管对 Seedance 收入没有太大影响](<https://www.ithome.com/1/042/978.htm>)  
  火山引擎总裁谭待在 2026 火山引擎原动力大会上回应微短剧专项治理政策，称 Seedance 视频模型收入没有受到太大影响。目前 Seedance 一半以上收入来自海外市场，短剧在国内 AI 视频市场占比也较低，广告营销、具身智能数据合成、实体工业等场景增幅明显。  
  IT之家·人工智能 · 2026-12-16 17:55

- [Ash-Droid 在 8 GB Jetson 上驱动真实机械臂，技能全部来自仿真](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>)  
  Multiverse Computing 演示 Ash-Droid 在 Jetson Orin Nano Super（8 GB）上端到端驱动 SO-101 机械臂，完成取笔入杯和递零食两项仿真学到的任务，全程无遥操作、无云端。  
  Hugging Face 社区博客 · 2026-12-15 23:47

- [Genmo 发布 Mochi 2：45B 参数机器人世界模型](<https://www.marktechpost.com/2026/12/15/genmo-mochi-2-world-model-robot-control/>)  
  Genmo 发布 45B 参数的稀疏 MoE 视频扩散世界模型 Mochi 2，可同时模拟并控制机器人。该模型在 MolmoSpaces 9 个套件上平均得分 59.59%，但使用原始指令时仅 45.84%，经 Gemini 3.7 Flash 改写提示词后达到 59.59%。实时流水线控制至少需要 1 张 NVIDIA B200，4 张 B200 可降低延迟。  
  MarkTechPost（RSS） · 2026-12-15 20:30

- [2026 中国 AI 十大事件年度回顾](<https://www.recodechinaai.com/p/top-10-china-ai-stories-in-2026-a>)  
  Recode China AI 年度回顾盘点 2026 年中国 AI 的十大事件：Kimi K3 等开源模型一度逼近美国前沿，但算力受限后差距再度拉大；人形机器人出货量同比激增 272%，中国厂商占全球 97% 以上。智谱与 MiniMax 上市、DeepSeek 获超 220 亿美元融资，同时出口管制与 AI 安全治理成为全年主线。  
  Recode China AI（RSS） · 2026-12-14 21:12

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
