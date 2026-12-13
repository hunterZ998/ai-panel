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

- [AI科学家、产业掌舵者齐聚，具身智能“图灵测试”圆满落幕](<https://www.163.com/dy/article/LE2CGJ3K05129QAF.html>)  
  网易科技频道 · 网易号 · 2026-12-13 21:05

- [LG Display 将于 CES 2027 展示新型机器人显示屏，专为人形机器人打造](<https://www.ithome.com/1/041/194.htm>)  
  IT之家 12 月 13 日消息，LG Display 昨日宣布，公司将于明年 1 月在美国拉斯维加斯的 CES 2027 展会上，展示全球首款专为人形机器人打造的 Real-Face Display（真实面孔显示屏），同步展示新一代…  
  IT之家 · 2026-12-13 17:03

- [仙工智能叶杨笙：具身智能不等“ChatGPT 时刻”，先把机器人放进真实场景](<https://www.ithome.com/1/041/190.htm>)  
  IT之家 12 月 13 日消息，在 GEIA 中国具身智能与人形机器人创新周上，仙工智能联合创始人叶杨笙在具身智能模型与数据论坛，发表主题演讲《加速场景部署，不再等待具身智能的 ChatGPT 时刻》。 IT之家注：“ChatGPT…  
  IT之家 · 2026-12-13 16:51

- [王兴兴：具身智能“GPT时刻”接近临界点](<https://www.pedaily.cn/first/199921.shtml>)  
  据每日经济新闻，在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示，具身智能机器人的“GPT时刻”基本已接近临界点，最直接的证据是什么？大家可以关注海外头部的几家大模型公司——他们在机器人相关领域大规…  
  投资界 · 2026-12-11 08:30

- [AMD 教程：用 Warp 与 MuJoCo Warp 在 GPU 上训练机器人强化学习](<https://rocm.blogs.amd.com/artificial-intelligence/mujoco-warp/README.html>)  
  AMD 发布教程，演示在 AMD Instinct GPU 上用开源库 Warp 和 MuJoCo Warp 做机器人强化学习。教程从构建 Docker 镜像、编写第一个 Warp kernel 开始，并行模拟 4096 个 Unitree Go1 四足机器人副本，在共享策略下训练其行走，物理模拟与 PyTorch 策略均留在 GPU 上。  
  AMD ROCm 博客 · 2026-12-11 08:00

- [LogicOrigin获得超亿元天使轮融资](<https://www.itjuzi.com/investevent/14709635>)  
  LogicOrigin专注于具身智能基础模型与通用机器人基础设施研发，分享机器人学习、仿真强化学习、真实场景部署及产品研发进展，致力于让机器人理解世界、采取行动、持续进化。近日，LogicOrigin拿下超亿元天使轮融资，由禾赛科技领…  
  IT桔子 · 2026-12-10 15:12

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
