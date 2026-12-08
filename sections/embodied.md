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

## 相关资讯 · 22 条

- [地瓜机器人CEO王丛：明后年或现出货量数万台级的具身智能厂商](<https://www.163.com/dy/article/LDLV2FNH0530NLC9.html>)  
  网易科技频道 · 网易号 · 2026-12-09 01:19

- [天翼电信终端公司联合优必选发布人形机器人营业员“小优”，计划向全国数万家电信营业厅拓展](<https://www.ithome.com/1/038/935.htm>)  
  IT之家 12 月 8 日消息，据优必选官方消息，天翼电信终端公司近日联合优必选，在 2026 数智科技生态大会发布超仿生人形机器人营业员“小优”， 计划逐步向全国数万家电信营业厅网点拓展 。 IT之家了解到，“小优”基于优必选超仿生…  
  IT之家 · 2026-12-08 22:53

- [三个月三次出手，DeepSeek再投一家具身智能公司](<https://36kr.com/p/4103495124961030?f=rss>)  
  12月8日，据天眼查信息，上海温宇瓦力科技有限公司近期发生工商变更，杭州深度求索人工智能基础技术研究有限公司，也就是DeepSeek的运营主体，新增成为该公司股东，持股比例1.2512%，认缴出资额1.3789万元人民币。这也是近三个月里，  
  36氪 · 2026-12-08 20:25

- [聚焦具身智能感知硬件 比目智能寻求天使轮融资](<https://36kr.com/p/4071271852430465?f=rss>)  
  国内具身智能上游基础设施服务商比目智能正式启动运营，团队聚焦工业级感知与数据采集硬件赛道，不涉足机器人本体研发，致力于从上游环节降低具身智能的规模化落地门槛。 锚定数据采集痛点，做上游中立硬件服务商 当前具身智能产业正从实验室演示向真实场景  
  36氪 · 2026-12-08 19:57

- [机构：预估2027年全球人形机器人出货量上看15万台](<https://36kr.com/newsflashes/4103189411988994?f=rss>)  
  36氪获悉，TrendForce发布“2027年十大科技市场趋势预测”，其中提到，预期AI推理将成为2027年人形机器人发展核心，以加速商用部署。软件端将着重模型轻量化、低延迟与端侧部署，帮助机器人实时理解环境变化、规划动作并适应不同任务。  
  36氪 · 2026-12-08 14:26

- [圆桌对话：长效运营——具身智能如何激活新消费赛道？ \| 36氪 2026WISE商业之王大会](<https://36kr.com/p/4101676329616640?f=rss>)  
  机器人跨过演示、走向场景的这一年，落地的问题换了一副面孔：过去问「能不能做到」，现在问「敢不敢用、值不值、怎么合作」。11月26日，WISE2026商业之王大会「具身智能&amp;文商旅」分会场在北京亦庄举行——商场、乐园、酒店的运营方与具身智能企  
  36氪 · 2026-12-08 11:28

- [🔬 Robotics for Personal Cell Therapy with batch size = 1 — Fred Parietti, Multiply Labs](<https://latent.space/p/multiply>)  
  “Ferraris should be rare. Cell therapy should not be rare.” — Fred Parietti One batch can yield five million identica…  
  Latent Space · 2026-12-08 06:44

- [机器人的 ChatGPT 时刻会先出现在中国吗](<https://www.recodechinaai.com/p/will-robotics-chatgpt-moment-come>)  
  作者分析中国具身智能热潮：2026 上半年投资达 93.5 亿元人民币（322 笔，同比增五倍），全球人形机器人出货约 19,100 台、中国厂商占 97% 以上。但 CAICT 报告显示 55.5% 的已披露合同流向高校和科研机构，人形机器人日租金从约 2 万元跌去八成以上，多数厂商认为利润在智能大脑而非硬件，文中还划分了硬件、全栈等四类玩家。  
  Recode China AI（RSS） · 2026-12-07 21:10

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
