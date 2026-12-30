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

## 相关资讯 · 21 条

- [3.8万台出货与0笔十亿融资之间：「合流 · 2026」把具身智能拉回真实工位](<https://36kr.com/p/4134328848328455?f=rss>)  
  2026 年前三季度，全球人形机器人出货量突破 3.8 万台，其中上半年超过 60% 流向文娱商演与科教数采，进入智能制造和仓储物流的合计只占 18%；同期中国具身智能赛道单笔 10 亿元以上的大额融���，从 6 月的 10 笔跌至 11  
  36氪 · 2026-12-30 14:33

- [原力灵机临界点签约共研，回应大模型冲击](<https://www.tmtpost.com/8257564.html>)  
  12月29日的签约仪式后，两位创始人用30多分钟回答了同一个问题，通用大模型冲到面前之后，模型加灵巧手的组合还剩多少空间。  
  钛媒体 · 2026-12-30 11:56

- [Counterpoint：2035 年全球物理 AI 设备出货量将超 3500 万台](<https://www.ithome.com/1/049/598.htm>)  
  IT之家 12 月 30 日消息，CES 2027 即将开幕，物理 AI 预计将成为本届展会的核心焦点。随着人形机器人与自动驾驶技术逐步从概念演示走向商业落地，相关产业链也在持续扩张。 据 Counterpoint Research…  
  IT之家 · 2026-12-30 11:42

- [纬钛机器人发布首款视触觉数采手套](<https://www.163.com/tech/article/LFD419P700098IEO.html>)  
  网易科技 · 2026-12-30 11:24

- [千诀科技完成数亿元B1轮融资](<https://www.itjuzi.com/investevent/14711076>)  
  千诀科技是一家专注于具身大脑研发的高科技公司，对标美国初创公司Physical Intelligence，致力于构建自主决策机器人智能体，帮助机器人迈向通用场景。发布了产品级机器人感知与决策大模型。截至目前，千诀的大模型已经在多个场景…  
  IT桔子 · 2026-12-30 10:56

- [美国宇树集结400台机器人，只为通宵练洗碗](<https://36kr.com/p/4133109980439304?f=rss>)  
  具身智能的“奥创纪元”来了。 11年前的《复仇者联盟2》里，拥有自我意识的人工智能奥创，给自己制造了一支庞大的机器人大军。即便复仇者们摧毁了它的躯体，奥创依然能够通过网络，在另一具机械躯体上“复活”。 而11年后，科幻电影里的这一幕似乎走进  
  36氪 · 2026-12-29 20:04

- [机器人“教官”：时薪10元，宝妈是主力](<https://36kr.com/p/4133035081836290?f=rss>)  
  数据采集，正顺着数据采集众包平台，下沉到县城宝妈、失意小老板、待岗中年人的手里。 顶尖算法工程师年薪最高可达200 万，具身智能行业招聘平均年薪33.38 万；而教机器人干活的人，时薪最低不到10 块，仅是头部工程师的百分之一左右。 同一条  
  36氪 · 2026-12-29 18:36

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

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
