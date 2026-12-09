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

- [中国具身智能需要直面房间里的大象](<https://36kr.com/p/4104459746182657?f=rss>)  
  今年9月，OpenAI的GPT-6 Astra展示了直接操控机器人的能力。 Anthropic发布Claude Fable 5.2之后也有类似动作。根据该公司公布的内部测试结果，这款模型在RoboDojo双臂机器人仿真评测中取得64.9%的  
  36氪 · 2026-12-09 12:06

- [AMD收购Robotec.ai](<https://www.itjuzi.com/merger/14665>)  
  Robotec.ai是一家深科技软件研发商，为机器人与自主系统提供高保真数字孪生、物理仿真和合成数据，让开发者在实体部署前于虚拟环境中反复验证工况、排查故障、完成 sim-to-real。公司产品分三层：AIKROS 用 2D 流程仿…  
  IT桔子 · 2026-12-09 11:51

- [9英寸+机械臂，苹果的桌面机器人来了](<https://36kr.com/p/4104399384430087?f=rss>)  
  知名记者马克·古尔曼，又扔出来一条关于苹果的消息。 这次主角不是手机，也不是眼镜， 是那台被传了很久的桌面机器人——HomeView的机械臂版本，内部代号J595。 苹果现在的目标，是2027年底之前把它正式推向市场，最快明年6月的WWDC  
  36氪 · 2026-12-09 11:42

- [当具身智能告别Demo，工程能力如何走向家庭机器人](<https://36kr.com/p/4104394597811715?f=rss>)  
  具身行业的冷风，猝不及防地吹起来。据IT桔子统计，今年10月，国内具身智能赛道仅有33起融资，较8月的91起融资，缩水近三分之二。 如果把目光放得更远一点，具身智能仍是近两年少数被资本集体押注的方向：同一数据库口径下，2025年全年国内具身  
  36氪 · 2026-12-09 10:55

- [瑞士机器人科技企业Flexion Robotics研发分层式机器人自主软件栈，提升机器人自主作业能力 \| 瑞士创新100强](<https://36kr.com/p/4104349946795652?f=rss>)  
  图源Flexion Robotics 瑞士机器人科技公司Flexion Robotics成立于2024年，公司致力于研发分层式机器人自主软件栈。该软件栈集成了多种模型，可将命令、运动和控制功能相统一，通过仿真训练与强化学习，使机器人对单一指  
  36氪 · 2026-12-09 10:45

- [三个月三次出手，DeepSeek再投一家具身智能公司](<https://36kr.com/p/4103495124961030?f=rss>)  
  12月8日，据天眼查信息，上海温宇瓦力科技有限公司近期发生工商变更，杭州深度求索人工智能基础技术研究有限公司，也就是DeepSeek的运营主体，新增成为该公司股东，持股比例1.2512%，认缴出资额1.3789万元人民币。这也是近三个月里，  
  36氪 · 2026-12-08 20:25

- [聚焦具身智能感知硬件 比目智能寻求天使轮融资](<https://36kr.com/p/4071271852430465?f=rss>)  
  国内具身智能上游基础设施服务商比目智能正式启动运营，团队聚焦工业级感知与数据采集硬件赛道，不涉足机器人本体研发，致力于从上游环节降低具身智能的规模化落地门槛。 锚定数据采集痛点，做上游中立硬件服务商 当前具身智能产业正从实验室演示向真实场景  
  36氪 · 2026-12-08 19:57

- [🔬 Robotics for Personal Cell Therapy with batch size = 1 — Fred Parietti, Multiply Labs](<https://latent.space/p/multiply>)  
  “Ferraris should be rare. Cell therapy should not be rare.” — Fred Parietti One batch can yield five million identica…  
  Latent Space · 2026-12-08 06:44

- [机器人的 ChatGPT 时刻会先出现在中国吗](<https://www.recodechinaai.com/p/will-robotics-chatgpt-moment-come>)  
  作者分析中国具身智能热潮：2026 上半年投资达 93.5 亿元人民币（322 笔，同比增五倍），全球人形机器人出货约 19,100 台、中国厂商占 97% 以上。但 CAICT 报告显示 55.5% 的已披露合同流向高校和科研机构，人形机器人日租金从约 2 万元跌去八成以上，多数厂商认为利润在智能大脑而非硬件，文中还划分了硬件、全栈等四类玩家。  
  Recode China AI（RSS） · 2026-12-07 21:10

- [人形机器人公司 Foundation 解雇联合创始人、拖欠工资后濒临崩溃](<https://arstechnica.com/ai/2026/12/robo-soldier-startup-imploding-after-co-founder-firing-missed-payrolls/>)  
  人形机器人初创公司 Foundation 在解雇联合创始人、连续拖欠工资后陷入危机，其 Phantom MK-1 机器人此前仅靠宣传短片示人，几乎没有公开硬件与软件能力证据。  
  Ars Technica：AI（RSS） · 2026-12-05 04:37

- [Multiverse Computing 发布紧凑型机器人模型 Ash-Droid 与 Ash-Libero](<https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>)  
  Multiverse Computing 用 CompactifAI 技术压缩 Physical Intelligence 的 π0.5，发布 Ash-Droid（1.51B 参数）和 Ash-Libero（1.46B 参数）两个 VLA 模型。  
  Hugging Face 社区博客 · 2026-12-04 23:30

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
