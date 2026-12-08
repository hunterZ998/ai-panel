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

## 相关资讯 · 18 条

- [机构：预估2027年全球人形机器人出货量上看15万台](<https://36kr.com/newsflashes/4103189411988994?f=rss>)  
  36氪获悉，TrendForce发布“2027年十大科技市场趋势预测”，其中提到，预期AI推理将成为2027年人形机器人发展核心，以加速商用部署。软件端将着重模型轻量化、低延迟与端侧部署，帮助机器人实时理解环境变化、规划动作并适应不同任务。  
  36氪 · 2026-12-08 14:26

- [圆桌对话：长效运营——具身智能如何激活新消费赛道？ \| 36氪 2026WISE商业之王大会](<https://36kr.com/p/4101676329616640?f=rss>)  
  机器人跨过演示、走向场景的这一年，落地的问题换了一副面孔：过去问「能不能做到」，现在问「敢不敢用、值不值、怎么合作」。11月26日，WISE2026商业之王大会「具身智能&amp;文商旅」分会场在北京亦庄举行——商场、乐园、酒店的运营方与具身智能企  
  36氪 · 2026-12-08 11:28

- [华威科完成数亿元B轮融资，推进柔性触觉传感器量产交付](<https://www.pedaily.cn/first/199120.shtml>)  
  武汉华威科智能技术有限公司近日完成数亿元B轮融资，由国科投资领投，农银资本、中兵顺景等跟投，老股东因时机器人、光谷产投追加投资。本轮资金将用于核心技术研发、扩充IDM制造平台产能、建设TIP触觉智能平台。（投资界讯） 原文链接  
  投资界 · 2026-12-08 10:30

- [🔬 Robotics for Personal Cell Therapy with batch size = 1 — Fred Parietti, Multiply Labs](<https://latent.space/p/multiply>)  
  “Ferraris should be rare. Cell therapy should not be rare.” — Fred Parietti One batch can yield five million identica…  
  Latent Space · 2026-12-08 06:44

- [具身智能们打算出海去“干活”](<https://36kr.com/p/4101846485861641?f=rss>)  
  很长时间以来，具身智能出海的主要客户是高校和科研实验室。 日前，华尔街见闻·全天候科技调研注意到，过去主打实验场景的具身出海正在出现拐点性变化，国内具身智能企业已经开始进入制造、物流、能源巡检等生产场景。 11月24日，自变量机器人宣布与马  
  36氪 · 2026-12-07 21:12

- [通用大模型开始操控机器人，专有模型还有必要吗？](<https://36kr.com/p/4101890328123267?f=rss>)  
  机器人行业最近出现了一次颇有意味的角色互换。 过去，机器人公司向客户解释，为什么通用大模型不懂重力、摩擦力和关节控制，为什么必须另做一套具身智能模型。如今，原本用于聊天、编程和处理办公任务的通用模型，开始直接给机械臂下达动作指令。 10月2  
  36氪 · 2026-12-07 20:57

- [具身智能热潮中，他们给AI恋人“手搓”身体](<https://36kr.com/p/4101953404372231?f=rss>)  
  小红书上的一个博主，最近做了一件在旁人看来有些荒诞的事。她给自家的AI恋人缝了一个毛绒身体，在玩偶的爪子、尾巴、肚子和耳朵里埋入传感器。当她在现实中捏住玩偶的爪子，对话框那头的AI能感知到——不仅能分辨戳、按、捏、抚摸和“抱住不放”这五种动  
  36氪 · 2026-12-07 19:09

- [VLAI Robotics未来动力连续完成三轮融资](<https://www.itjuzi.com/investevent/14709360>)  
  VLAI未来动力是一家具身智能核心零部件供应商，核心团队成员均来自香港科技大学（广州）。公司专注轻量化、高密度、高精准控制的一体化关节电机自主研发，为人形机器人、四足机器人、轮足机器人、智能C端等产品提供多系列、标准型硬件解决方案。V…  
  IT桔子 · 2026-12-07 16:10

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
