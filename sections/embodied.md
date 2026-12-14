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

## 相关资讯 · 20 条

- [推动人形机器人早日走下展台走上工位](<https://www.163.com/dy/article/LE5UBPCQ053469RG.html>)  
  网易科技频道 · 网易号 · 2026-12-15 06:15

- [资本退烧、路线重估、商业造血，2026年具身智能开启自我校准](<https://36kr.com/p/4111922337924865?f=rss>)  
  编者按： 2026年是商业世界充满变量的一年。具身智能的商业化探路、大模型的技术跃进、现制咖啡的万店洗牌……各个产业赛道都在经历不同程度的结构之变。连线Insight推出年终盘点专题策划“行业年终考”，此篇为第一期，聚焦具身智能赛道。 过去  
  36氪 · 2026-12-14 19:14

- [炸了，强到“惨绝人寰”](<https://36kr.com/p/4111933932062217?f=rss>)  
  周末，朋友圈几乎都在被一件事情刷屏。 OpenAI甩出的新模型直接把全网都整沸腾了，游戏科学创始人—冯骥连夜实测后更是直呼“惨绝人寰”。 余温还没散尽，视线转回到今天周一早盘的A股盘面，游戏板块开盘不到半小时就掀起涨停潮，人形机器人和传感器  
  36氪 · 2026-12-14 19:02

- [价格砍到六折，海外大厂抢着买中国机器人，真相却没那么光鲜](<https://36kr.com/p/4111921773381383?f=rss>)  
  摘要： 中国人形机器人出货量正在全球市场形成压倒性优势，但规模化出海的另一面，是出口合规、技术交付和本地化服务的门槛正在抬高。对于宇树而言，真正的考验不只是机器狗能不能出口，而是如何把硬件优势转化为可持续的全球商业能力。 中国正在人形机器人  
  36氪 · 2026-12-14 18:52

- [慧启动元获得数千万元天使投资](<https://www.itjuzi.com/investevent/14709862>)  
  慧启动元是一家机器人大脑研发公司，聚焦具身智能规模化应用的基础设施，解决机器人从单机能力走向真实作业的系统问题。公司日前宣布获多家产业方数千万元投资，上海某头部具身智能公司等多个产投方参与。  
  IT桔子 · 2026-12-14 14:04

- [中国个人机器人，走向世界](<https://36kr.com/p/4111569219389185?f=rss>)  
  12 月，一台刚下线的启元 T1 在蓝思完成装箱，随首批海外订单启运。同一个月，启元机器人的海外进展密集落地：在迪拜，启元Q1和启元T1登上 GITEX Global 主舞台，出现在一场关于人形机器人规模化的讨论里；在厦门，上纬新材与建发轻  
  36氪 · 2026-12-14 12:39

- [戴盟机器人宣布完成数亿元战略轮融资，半年累计融资10亿](<https://www.itjuzi.com/investevent/14709809>)  
  戴盟机器人致力于研发高分辨率多模态触觉感知、触觉灵巧手软硬件产品及“以人为中心”的穿戴式遥操作数据采集系统，公司日前宣布完成数亿元战略轮融资，本轮投资方包括某全球光模块龙头、鲲鹏资本、湖南能源集团等头部产业资本，以及国信资本、天启资本…  
  IT桔子 · 2026-12-14 10:12

- [子午线光年完成亿元级种子轮融资](<https://www.itjuzi.com/investevent/14703113>)  
  子午线光年面向具身智能、空间智能、自动驾驶等真实物理场景，研发能够理解世界状态、预测状态变化、支撑行动决策的通用物理AI基座模型。近日，子午线光年完成亿元级种子轮融资。公司首轮融资由高瓴创投领投，红杉中国、L2F光源创业者基金跟投，光…  
  IT桔子 · 2026-12-14 09:50

- [连王兴兴都看好的太空算力，究竟谁是这个赛道的隐形冠军？](<https://36kr.com/p/4110091918923650?f=rss>)  
  宇树科技创始人王兴兴，近期在国际人工智能开放创新会议上表示，个人非常看好太空算力。 他给出的理由超出算力本身：未来可以把纯粹用于计算的火箭或飞船送向更远处，“人类的肉体也许出不去，但文明可以先一步走向星际”。 一家机器人公司的CEO为太空算  
  36氪 · 2026-12-14 08:48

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

- [Robotics Tipping Point: A Citrini Field Trip](<https://www.citriniresearch.com/p/robotics-tipping-point-a-citrini>)  
  Under its new branding of “Physical AI” , is robotics evolving from Bay Area backwaters to a true technological renai…  
  Citrini Research · 2026-09-16 22:34

[返回面板](../README.md) · 第 1 / 1 页
