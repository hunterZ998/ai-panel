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

- [乐享科技旗下元点机器人完成5000台消费级人形机器人量产交付](<https://www.163.com/dy/article/LFCOV8SL0514R9P4.html>)  
  网易科技频道 · 网易号 · 2026-12-30 08:11

- [何小鹏：三到四年后，小鹏人形机器人业务将比汽车更赚钱](<https://www.ithome.com/1/049/446.htm>)  
  IT之家 12 月 30 日消息，小鹏汽车创始人兼 CEO 何小鹏在接受外媒 TechCrunch 采访时提出预测，再过三到四年，公司的人形机器人业务就能比汽车业务赚更多钱。 北京时间今天（30 日）凌晨公开的采访提到，小鹏早在 20…  
  IT之家 · 2026-12-30 07:22

- [【钛晨报】2027年“两新”政策出炉，新购新能源车、家庭清洁机器人等纳入“国补”；事关央企稳市，国资委重磅发声；单抗类生物药首次全国集采，临床主流产品普遍中选](<https://www.tmtpost.com/8257030.html>)  
  创业板做市商制度正式落地；马斯克否认SpaceX获得英伟达特殊价格优惠；六部门出手，四类贷款贴息政策延至2027年底；智元机器人发布首个“具身偶像”；41家机构新增入围基金投顾业务试点；京东六大中心落地宿迁；TCL中环：子公司拟82亿…  
  钛媒体 · 2026-12-30 07:20

- [元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付](<https://www.ithome.com/1/049/430.htm>)  
  IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式。官方表示，这一节点标志着 元点 M1 成为全球首款达成这一量产规模的消费级人形机器人 。 目前，乐享科技…  
  IT之家 · 2026-12-29 22:56

- [智元姚卯青：没有人比我们更懂部署，规模化已成护城河](<https://www.tmtpost.com/8255718.html>)  
  技术叙事主导着2026年上半年整个具身智能行业，那时大家关心的还是技术路线的分歧和优劣：架构的创新、数据的优化、训练的投入、世界模型的引入等等。  
  钛媒体 · 2026-12-29 20:13

- [美国宇树集结400台机器人，只为通宵练洗碗](<https://36kr.com/p/4133109980439304?f=rss>)  
  具身智能的“奥创纪元”来了。 11年前的《复仇者联盟2》里，拥有自我意识的人工智能奥创，给自己制造了一支庞大的机器人大军。即便复仇者们摧毁了它的躯体，奥创依然能够通过网络，在另一具机械躯体上“复活”。 而11年后，科幻电影里的这一幕似乎走进  
  36氪 · 2026-12-29 20:04

- [机器人“教官”：时薪10元，宝妈是主力](<https://36kr.com/p/4133035081836290?f=rss>)  
  数据采集，正顺着数据采集众包平台，下沉到县城宝妈、失意小老板、待岗中年人的手里。 顶尖算法工程师年薪最高可达200 万，具身智能行业招聘平均年薪33.38 万；而教机器人干活的人，时薪最低不到10 块，仅是头部工程师的百分之一左右。 同一条  
  36氪 · 2026-12-29 18:36

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [优艾智合港交所中止](<https://www.itjuzi.com/pre-ipo?comname=%E4%BC%98%E8%89%BE%E6%99%BA%E5%90%88>)  
  优艾智合是一家工业具身智能科技公司，致力于通过移动操作机器人驱动全球工业客户智能化变革，实现稳定、柔性、高效的生产。为半导体、能源化工、锂电、3C及其他制造、公用事业等诸多行业提供“一脑多态”具身智能机器人解决方案，包含高泛化智能模型…  
  IT桔子 · 2026-12-29 10:29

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
