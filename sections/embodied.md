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

## 相关资讯 · 19 条

- [具身寒冬“画饼”指南](<https://36kr.com/p/4121267981619465?f=rss>)  
  进入2026年底，具身智能公司的高管频繁露面，发布会一场接一场地密集召开，丝毫看不出行业降温的痕迹。 但细看各家具身公司的宣传话术，已经明显转向。本体公司不再只争谁是销量第一了，具身大脑公司也不再只谈泛化了，几乎所有人都把重点放在了“落地”  
  36氪 · 2026-12-21 09:20

- [贾跃亭透露汽车业务及资产出售进展良好，宣布 FFR 将参展 CES 发布教育大脑、ProToken 等](<https://www.ithome.com/1/044/870.htm>)  
  IT之家 12 月 21 日消息，贾跃亭刚刚发文宣布，将携机器人世界 3.0 重返 CES。FFR（FF EAI Robotics Ecosystem）将参展 CES 发布教育大脑、ProToken 等，并向全美顶级学区交付机器人。…  
  IT之家 · 2026-12-21 08:41

- [宇树供应商要IPO了](<https://36kr.com/p/4120336121319685?f=rss>)  
  英伟达看上的灵巧手，要IPO了。 据彭博社报道，灵巧手厂商舞肌已以保密形式向港交所递交上市文件。至此，这个鲜少进入公众视野的具身团队浮出水面。 公司掌门人是95后海归潘韫哲——从美国伊利诺伊大学毕业归国后，他于2019年成立舞肌。起初，团队  
  36氪 · 2026-12-21 07:44

- [7 项核心工艺：北京人形中试验证平台实现“机器人造机器人”](<https://www.ithome.com/1/044/835.htm>)  
  IT之家 12 月 20 日消息，据新华社报道，12 月 19 日在 2026 北京人形全球生态伙伴大会上，北京人形机器人创新中心有限公司 CTO 唐剑介绍，北京人形中试验证平台已实现“机器人造机器人”。 据悉，该平台在国内率先落地“…  
  IT之家 · 2026-12-20 22:24

- [华硕董事长施崇棠：物理 AI 将是下一波重要发展，华硕将推出人形机器人](<https://www.ithome.com/1/044/824.htm>)  
  IT之家 12 月 20 日消息，据台媒《经济日报》今天报道，华硕董事长施崇棠表示，虽然 PC 市场面临下行期，但华硕仍将以创新与扩张两大策略应对，物理 AI 将是下一波重要发展， 华硕也将推出人形机器人 。 IT之家从原报道获悉，施…  
  IT之家 · 2026-12-20 21:12

- [“不务正业”曾毓群：电池之外又造了一个千亿帝国](<https://www.tmtpost.com/8246981.html>)  
  宁王啥都做：矿业、设备、材料、整车、AI算力、具身智能、核电......  
  钛媒体 · 2026-12-20 14:23

- [9点1氪丨民航局建议非必要不携带充电宝乘机；娃哈哈不少员工月薪只发四五百；获利5316万、罚没2.12亿，证监会巨额罚单落地](<https://36kr.com/p/4118455825174793?f=rss>)  
  今日热点导览 苹果收紧Apple账户限制：中国内地需绑定+86手机号、新增90天换区等待期 证监会：持续完善资本市场稳市机制，加强输入性风险防范应对 工信部等九部门印发《国家人形机器人产业标准体系建设指南（2026版）》 AI对数学研究的影  
  36氪 · 2026-12-19 09:10

- [LionsBot获得8440万美元B+轮融资](<https://www.itjuzi.com/investevent/14710258>)  
  LionsBot是一家商用自主清洁机器人研发商，面向机场、医院、购物中心、仓库、工厂等商业与工业场景，开发 AI 自主洗地、扫地、吸尘机器人。依托自研 LionsOS 机器人操作系统与 LionsCloud 云端集群管控平台，结合激光…  
  IT桔子 · 2026-12-18 16:30

- [歌渡科技已完成数百万元天使轮融资](<https://www.itjuzi.com/investevent/14710193>)  
  歌渡科技致力于为机器人精细操作落地提供接触智能数据解决方案，结合可穿戴视觉触觉采集、全身位姿捕捉、VSLAM 定位能力，不需要搭建数采样板间，使用自研的指套采集方案，能够在正常的工作过程中直接采集视觉、触觉、全身位姿等多模态数据，并通…  
  IT桔子 · 2026-12-17 18:39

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
