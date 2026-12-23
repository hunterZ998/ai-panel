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

## 相关资讯 · 17 条

- [软银与大和房屋联手测试人形机器人：从铺设地板做起，缓解日本建筑业用工荒](<https://www.163.com/dy/article/LEQR1IKU0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-23 09:01

- [关注人形机器人标准体系建设\(下\)丨产业标准建设为企业发展设立“标尺”](<https://www.163.com/dy/article/LEQQACAL0512D71I.html>)  
  网易科技频道 · 网易号 · 2026-12-23 08:48

- [热钱退去，具身智能回归商业现实](<https://36kr.com/p/4123252001804550?f=rss>)  
  “上半年站在光里，现在是光着身体站着。”12月份一场圆桌沙龙上，睿恩智能体联合创始人王亚军用这句话概括具身智能这一年的冷热切换。 融资数据也印证了王亚军的感受。据IT桔子数据统计，2026年上半年，国内具身智能融资322笔、总额935亿元，  
  36氪 · 2026-12-22 21:21

- [具身智能不需要“大睡理论”](<https://36kr.com/p/4123176566657027?f=rss>)  
  过去24小时，具身智能的“天”塌了两次。 朋友圈刷屏的，都是同一句话：我要开启“大睡理论”了。 12月21日，OpenAI推出邀请制的Voyager计划，放出一款不公开的前沿模型GPT-Ada。它零样本直接操控真机：机械手会自己开锁，会打开  
  36氪 · 2026-12-22 20:38

- [GAIR 2026：不止会整活，机器人开始用场景交答卷](<https://36kr.com/p/4123247747404036?f=rss>)  
  在GAIR 2026 全球人工智���与机器人大会上，谁不想急吼吼地来一杯由机器人亲手制作的咖啡呢？大会期间，这款机器人所在的展台几乎时刻有人排队，耐心等待机械臂优雅地旋转、倾倒、拉花，看着一杯杯咖啡接连制作出来，平均用时不过两三分钟，就像  
  36氪 · 2026-12-22 20:20

- [Physical Intelligence 发布机器人模型 π1，任务时长接近七分钟](<https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/>)  
  Physical Intelligence 发布机器人基础模型 π1，训练时同时使用机器人动作数据与语言、图像、视频。内部测试中，π1 的任务时长增长到接近七分钟，目标是完成拆杂货、做饭、组装线束等更长的多步骤任务。  
  The Decoder：AI News（RSS） · 2026-12-17 23:06

- [破晓智能发布并开源触觉灵巧世界动作模型 TouchWAM](<https://mp.weixin.qq.com/s/DUKouo3ncEDgy9IQZ6OMEA>)  
  破晓智能发布并全栈开源触觉灵巧世界动作模型 TouchWAM，将视频、动作与触觉纳入统一模型联合学习，可提前预测约 1 秒视频画面、32 步动作及 8 帧触觉信号。  
  公众号：百度智能云（文心） · 2026-12-17 20:18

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
