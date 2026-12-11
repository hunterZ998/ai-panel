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

- [阿里字节DeepSeek抢饭碗，具身机器人玩家慌了吗？](<https://36kr.com/p/4106457622611456?f=rss>)  
  焦虑的情绪，正在具身智能圈子里蔓延。 一位初创公司的具身智能研发人员告诉Tech星球，他已经考虑过去投基础模型公司。一位关注具身行业的猎头也感受到同样的风向：最近收到越来越多具身从业者转向基础模型的简历。 时常组织行业交流的资深从业者杰西，  
  36氪 · 2026-12-11 08:55

- [Black Forest Labs 收购 mimic robotics，成立机器人部门](<https://press.airstreet.com/p/black-forest-labs-robotics-mimic>)  
  Black Forest Labs 宣布收购约 60 人的苏黎世团队 mimic robotics，并将其组建为专注前沿机器人系统的 Black Forest Labs Robotics 部门。  
  Air Street Press（RSS） · 2026-12-11 04:00

- [宇树科技王兴兴：个人非常看好太空算力，它能让人类文明真正变成星际文明](<https://www.ithome.com/1/040/196.htm>)  
  IT之家 12 月 10 日消息，据每日经济新闻报道，12 月 10 日，在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示， 个人非常看好太空算力 。 王兴兴认为，它（太空算力）解决的问题不只是“算…  
  IT之家 · 2026-12-10 23:48

- [从技术创新到核心壁垒：下一代科技企业的竞争力如何建立丨硬氪NEXT·下一代大会](<https://36kr.com/p/4104643092252161?f=rss>)  
  12月3日，以“洞见下一代科技，链接全球创新力量”为主题的硬氪NEXT·下一代大会在澳门威尼斯人金光会展中心举行。 本次大会由36Kr 硬氪主办，潮域展览、AIE提供支持，赛文思担任行业赞助单位，出海网担任合作媒体。 大会汇聚来自具身智能、  
  36氪 · 2026-12-10 21:18

- [不同赛道的出海样本：中国科技企业的全球化跃迁之路丨硬氪NEXT·下一代大会](<https://36kr.com/p/4106109274965507?f=rss>)  
  12月3日，以“洞见下一代科技，链接全球创新力量”为主题的硬氪NEXT·下一代大会在澳门威尼斯人金光会展中心举行。 本次大会由36Kr 硬氪主办，潮域展览、AIE提供支持，赛文思担任行业赞助单位，出海网担任合作媒体。 大会汇聚来自具身智能、  
  36氪 · 2026-12-10 21:15

- [汽车公司不再讲宏大的AI故事](<https://36kr.com/p/4106353765779203?f=rss>)  
  曾经喊着要激进转型AI业务的汽车公司开始冷静下来。 9月，消费者购买理想i9时，还能勾选一个名为“双马赫M100具身智能套装”的选装项。一个多月后，新款i6上市，类似套装的名字中，“具身智能”四个字已经消失。 图源：理想官方账号截图 这曾是  
  36氪 · 2026-12-10 20:20

- [钛媒体「最佳具身智能企业」揭榜 \| 2026 EDGE AWARDS](<https://www.tmtpost.com/8235984.html>)  
  评选聚焦人形机器人、具身大模型与灵巧操作等最受关注的方向。  
  钛媒体 · 2026-12-10 17:35

- [LogicOrigin获得超亿元天使轮融资](<https://www.itjuzi.com/investevent/14709635>)  
  LogicOrigin专注于具身智能基础模型与通用机器人基础设施研发，分享机器人学习、仿真强化学习、真实场景部署及产品研发进展，致力于让机器人理解世界、采取行动、持续进化。近日，LogicOrigin拿下超亿元天使轮融资，由禾赛科技领…  
  IT桔子 · 2026-12-10 15:12

- [GPT-6冲击波后，机器人不缺脑子了，开始缺手](<https://36kr.com/p/4106017035503112?f=rss>)  
  过去两年，具身智能行业存在一种思维惯性：将机器人的能力不足归结为模型——看不懂场景、拆不清任务、泛化能力差，都可以笼统归为模型“不够聪明”。 而GPT-6 Astra的出现，让具身智能行业第一次如此直观地感受到，机器人的“大脑”可以进步得如  
  36氪 · 2026-12-10 14:20

- [埃禾森智能科技完成数千万元人民币天使+轮融资](<https://www.itjuzi.com/investevent/14709508>)  
  埃禾森智能科技专注于研发基于复合材料体系的大面积柔性电子皮肤柔性触觉传感器，其产品面向两类场景：一类是具身智能，包括用于采集训练数据的触觉手套和机器人身体表面的电子皮肤；另一类是大健康智能硬件，包括床垫、人体工学椅、枕头等需要感知人体…  
  IT桔子 · 2026-12-10 10:28

- [Reflection Robotics’ new model aims to one-shot electronics manufacturing](<https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/>)  
  It’s been a season of hype for physical AI, but Reflection Robotics took a quieter approach. The team closed a $12 milli  
  TechCrunch · 2026-12-09 20:00

- [🔬 Robotics for Personal Cell Therapy with batch size = 1 — Fred Parietti, Multiply Labs](<https://latent.space/p/multiply>)  
  “Ferraris should be rare. Cell therapy should not be rare.” — Fred Parietti One batch can yield five million identica…  
  Latent Space · 2026-12-08 06:44

- [机器人的 ChatGPT 时刻会先出现在中国吗](<https://www.recodechinaai.com/p/will-robotics-chatgpt-moment-come>)  
  作者分析中国具身智能热潮：2026 上半年投资达 93.5 亿元人民币（322 笔，同比增五倍），全球人形机器人出货约 19,100 台、中国厂商占 97% 以上。但 CAICT 报告显示 55.5% 的已披露合同流向高校和科研机构，人形机器人日租金从约 2 万元跌去八成以上，多数厂商认为利润在智能大脑而非硬件，文中还划分了硬件、全栈等四类玩家。  
  Recode China AI（RSS） · 2026-12-07 21:10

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

- [Robotics Tipping Point: A Citrini Field Trip](<https://www.citriniresearch.com/p/robotics-tipping-point-a-citrini>)  
  Under its new branding of “Physical AI” , is robotics evolving from Bay Area backwaters to a true technological renai…  
  Citrini Research · 2026-09-16 22:34

[返回面板](../README.md) · 第 1 / 1 页
