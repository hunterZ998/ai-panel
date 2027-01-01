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

- [“最像人的机械手”：特斯拉第三代“擎天柱”机器人秀拧螺栓绝活，灵巧手部动作刷屏](<https://www.ithome.com/1/050/738.htm>)  
  IT之家 1 月 1 日消息，全球首富埃隆 · 马斯克（Elon Musk）旗下特斯拉公司于美国当地时间 2026 年 12 月 31 日发布视频，首次展示了第三代擎天柱（Optimus Gen 3）的首段实机演示视频， 其拧螺栓的手…  
  IT之家 · 2027-01-01 12:57

- [假肢公司，盯上了机器人的手](<https://36kr.com/p/4136195816547843?f=rss>)  
  一批原本给残疾人士做假肢的公司，正在把生意做到机器人身上。 意大利仿生假肢公司BionIT Labs，12月23日宣布通过SAFE可转换工具融资670万欧元。这笔钱不仅用于扩大原有的假肢业务，也将投入人形机器人灵巧手的研发。 这意味着，Bi  
  36氪 · 2027-01-01 09:24

- [Xiaomi-Robotics-2](<https://www.producthunt.com/products/xiaomi>)  
  One AI model for 200+ real-world robot tasks  
  Product Hunt · English · 2027-01-01 04:38

- [2026年，全球人形机器人商业化十大标志性事件](<https://36kr.com/p/4136059289511685?f=rss>)  
  如果说2025年是人形机器人走出实验室、凭借舞台表演与马拉松赛事完成公众启蒙的一年，那么2026年则是整个行业被拉回商业现实的试金石之年。 这一年，全球出货量从不足两万台跃升至数万台量级，中国供应链与头部整机厂把硬件交付门槛拉低到了前所未有  
  36氪 · 2026-12-31 20:50

- [OpenAI翁家翌炮轰具身圈：训神经网络的都是“骗钱公司”？](<https://36kr.com/p/4135940410763014?f=rss>)  
  “训具身神经网络的公司都是骗钱公司”。 OpenAI 研究工程师翁家翌的这番言论，将过去一周席卷具身智能圈的技术论战推向高潮。 事情始于 12 月 24 日。翁家翌发表长文《用代码击败神经网络》（Beating Neural Nets wi  
  36氪 · 2026-12-31 19:12

- [桐识信息获得天使+轮融资，智平方投资](<https://www.itjuzi.com/investevent/14711267>)  
  桐识信息深耕视觉具身智能领域。企业自研视觉硬件及算法对外供货，同时为合作厂商提供专属算法定制开发服务。近日，桐识信息获得天使+轮融资，智平方投资。  
  IT桔子 · 2026-12-31 17:30

- [Manifold AI流形空间获超3亿元A1轮融资](<https://www.itjuzi.com/investevent/14711223>)  
  Manifold AI成立于2025年，致力于构建具身智能世界模型，并提供AI研究平台支持，专注于科学研究和机器学习模型调试。其核心功能与应用包括：科学研究支持、提供数据管理、分析协作工具及研究流程管理，支持临床与多组学数据整合，并自…  
  IT桔子 · 2026-12-31 16:36

- [中科慧灵宣布完成数千万元人民币A3轮融资](<https://www.itjuzi.com/investevent/14711233>)  
  中科慧灵是一家通用人形机器人和具身智能产品研发商，专注于通用人形机器人与具身智能的落地应用，致力于运用前沿的人工智能与机器人技术，创造出能够替代人类执行高风险、高强度以及单调重复工作的人形机器人与具身智能产品。除了人形机器人本体和“脑…  
  IT桔子 · 2026-12-31 14:06

- [旷行科技获得Pre-A轮融资](<https://www.itjuzi.com/investevent/14711196>)  
  旷行科技成立于2025年，是一家高危作业领域具身智能公司，致力于为高危工业工程领域（资源矿山、能源电力、油气化工、交通城建）提供“机器人+AI大脑”运维解决方案。近日，旷行科技完成Pre-A+轮融资交割工作。本轮投资方主要包括数家产业…  
  IT桔子 · 2026-12-31 11:25

- [影身智能近期连续完成三轮融资，合计金额数亿元](<https://www.itjuzi.com/investevent/14710679>)  
  影身智能专注具身智能技术研发与应用，基于其自主研发的空间大模型和工业场景机器人，为企业提供低成本、高可靠、模块化的软硬件协同方案，以从轻工业柔性工序逐渐切入，落地服务业及多种C端场景。近日，影身智能近期连续完成三轮融资，合计金额数亿元…  
  IT桔子 · 2026-12-31 10:54

- [钛虎机器人连续完成多轮融资，累计金额近10亿元](<https://www.itjuzi.com/investevent/14709880>)  
  钛虎机器人科技是一家机器人高端硬件与机器人整体解决方案提供商，聚焦下一代先进电驱动力单元的研发，为人形机器人、工业自动化、服务机器人、特种应用以及未来交通出行等行业客户提供多系列标准型一体化关节、超轻量协作机器人以及人形机器人等硬件解…  
  IT桔子 · 2026-12-31 10:08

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
