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

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 10:39

- [优艾智合港交所中止](<https://www.itjuzi.com/pre-ipo?comname=%E4%BC%98%E8%89%BE%E6%99%BA%E5%90%88>)  
  优艾智合是一家工业具身智能科技公司，致力于通过移动操作机器人驱动全球工业客户智能化变革，实现稳定、柔性、高效的生产。为半导体、能源化工、锂电、3C及其他制造、公用事业等诸多行业提供“一脑多态”具身智能机器人解决方案，包含高泛化智能模型…  
  IT桔子 · 2026-12-29 10:29

- [上海：加强具身模型、操作系统、具身智能芯片、高性能电池、关节模组、灵巧手等软硬件攻关](<https://www.ithome.com/1/048/880.htm>)  
  IT之家 12 月 29 日消息，上海市人民政府办公厅近日印发《上海市关于深入推进“模塑申城”加快智能经济发展的实施方案》，其中提到加快具身智能产品实景推广。 IT之家注意到， 该《方案》提及加强具身模型、操作系统、具身智能芯片、高性…  
  IT之家 · 2026-12-29 10:15

- [Ant Unit Robbyant Raises $898 Million for Humanoid Expansion](<https://www.bloomberg.com/news/articles/2026-12-29/ant-unit-robbyant-raises-898-million-for-humanoid-expansion>)  
  Bloomberg · 2026-12-29 10:00

- [LG Innotek 将在 CES 2027 展出约 40 款物理 AI 产品，含人形机器人掌心镜头](<https://www.ithome.com/1/048/808.htm>)  
  IT之家 12 月 28 日消息，据美通社（PR Newswire）于美国东部时间 12 月 28 日发布的官方新闻稿，LG Innotek CEO 文赫洙（Moon Hyuksoo）当天宣布将参加 CES 2027 消费电子展，发布…  
  IT之家 · 2026-12-28 23:15

- [失去郎咸朋，昆仑行还行不行？](<https://36kr.com/p/4131715319113478?f=rss>)  
  注册90天，融资数十亿元，估值破10亿美元。 这个速度放在2026年的具身智能赛道，很难找到第二个样本。 昆仑行机器人是资本“投人”逻辑最极致的一次下注。 昆仑行由原阿里集团副总裁、阿里云中国区总裁任庚创办。任庚更早之前在华为任海外国家CE  
  36氪 · 2026-12-28 21:49

- [OpenAI初代机器人负责人“倒戈”：端到端学习十年，不如让大模型替人写代码](<https://36kr.com/p/4131793554564616?f=rss>)  
  具身智能的行业明灯OpenAI，又来语不惊人死不休了。 大圣诞的，OpenAI副总裁、消费级硬件负责人、早期机器人研究负责人 Peter Welinder还不忘上网扔炸弹： 我没想到，我们最终会通过把机器人工程师的工作自动化，来实现通用机器  
  36氪 · 2026-12-28 20:21

- [子念科技宣布完成数千万人民币天使+轮融资](<https://www.itjuzi.com/investevent/14710876>)  
  子念科技专注于 Character Robotics（角色机器人）的研发，公司以“让所有 IP 角色动起来”为愿景，围绕角色的外观、动作、神态与互动方式开展研发，推动角色从静态收藏走向动态互动。近日，子念科技宣布完成数千万人民币天使+…  
  IT桔子 · 2026-12-28 11:04

- [灵童机器人完成近亿元Pre-A轮融资](<https://www.itjuzi.com/investevent/14710853>)  
  灵童机器人以“AI原生硬件”为核心定位，首创桌面级具身人形机器人。通过自主研发的微型仿生骨骼系统与智能材料应用，攻克了机器人小型化技术瓶颈，产品搭载多模态情绪交互引擎，融合语音识别、表情反馈和肢体动作协同技术，构建具备情感陪伴功能的个…  
  IT桔子 · 2026-12-28 09:55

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
