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

- [LogicOrigin获得超亿元天使轮融资](<https://www.itjuzi.com/investevent/14709635>)  
  LogicOrigin专注于具身智能基础模型与通用机器人基础设施研发，分享机器人学习、仿真强化学习、真实场景部署及产品研发进展，致力于让机器人理解世界、采取行动、持续进化。近日，LogicOrigin拿下超亿元天使轮融资，由禾赛科技领…  
  IT桔子 · 2026-12-10 15:12

- [王兴兴：具身智能“GPT时刻”已近临界点，看好太空算力拓展星际文明](<https://www.163.com/dy/article/LDPVAOE80514R9P4.html>)  
  网易科技频道 · 网易号 · 2026-12-10 14:41

- [GPT-6冲击波后，机器人不缺脑子了，开始缺手](<https://36kr.com/p/4106017035503112?f=rss>)  
  过去两年，具身智能行业存在一种思维惯性：将机器人的能力不足归结为模型——看不懂场景、拆不清任务、泛化能力差，都可以笼统归为模型“不够聪明”。 而GPT-6 Astra的出现，让具身智能行业第一次如此直观地感受到，机器人的“大脑”可以进步得如  
  36氪 · 2026-12-10 14:20

- [中国核心资产权重之首：优必选入列中东首只人形机器人 ETF 前十](<https://www.ithome.com/1/039/761.htm>)  
  IT之家 12 月 10 日消息，“人形机器人第一股”优必选科技今天（10 日）下午通过公众号宣布，12 月 8 日，由阿布扎比资管机构 Lunate 推出的中东首只人形机器人 ETF 在阿布扎比证券交易所挂牌上市，共纳入 41 家全…  
  IT之家 · 2026-12-10 13:57

- [地平线世界模型负责人尹炜创业，投身具身智能获得禾赛、余凯投资](<https://www.tmtpost.com/8235286.html>)  
  地平线 “创业黄埔” 再出案例：世界模型负责人尹炜创业投身具身智能赛道。  
  钛媒体 · 2026-12-10 12:16

- [宇树科技王兴兴：具身智能机器人的“GPT 时刻”基本已接近临界点](<https://www.ithome.com/1/039/716.htm>)  
  IT之家 12 月 10 日消息，据每日经济新闻报道，今日在杭州举办的国际人工智能开放创新会议上，宇树科技创始人、董事长兼首席执行官王兴兴表示，具身智能机器人的“GPT 时刻”基本已接近临界点。 王兴兴称，最直接的证据是海外头部的几家…  
  IT之家 · 2026-12-10 12:04

- [埃禾森智能科技完成数千万元人民币天使+轮融资](<https://www.itjuzi.com/investevent/14709508>)  
  埃禾森智能科技专注于研发基于复合材料体系的大面积柔性电子皮肤柔性触觉传感器，其产品面向两类场景：一类是具身智能，包括用于采集训练数据的触觉手套和机器人身体表面的电子皮肤；另一类是大健康智能硬件，包括床垫、人体工学椅、枕头等需要感知人体…  
  IT桔子 · 2026-12-10 10:28

- [中东这只人形机器人ETF新品，优必选、小鹏均进前十](<https://36kr.com/p/4104940058248961?f=rss>)  
  继人工智能、量子计算等科技主题之后，中东资管机构的ETF布局又延伸至人形机器人领域，中国企业在相关产品的跟踪指数中权重超过四分之一。 12月8日，阿布扎比证券交易所正式挂牌海湾地区首只人形机器人ETF，该产品由阿布扎比资产管理机构Lunat  
  36氪 · 2026-12-09 20:47

- [2026年具身智能盘点：量产之后，机器人落地成为新考题](<https://36kr.com/p/4104845101291138?f=rss>)  
  在科技行业的历法里，往往会用一个词语来标记科技发展的刻度。如果要用一个词语来形容今年的具身智能行业，那或许应该是“割裂”。 一面是属于未来的图景，正在以前所未有的速度向现实靠拢，另一面的商业落地却举步维艰。 比如，当走进南昌的平板产线，会看  
  36氪 · 2026-12-09 20:12

- [Reflection Robotics’ new model aims to one-shot electronics manufacturing](<https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/>)  
  It’s been a season of hype for physical AI, but Reflection Robotics took a quieter approach. The team closed a $12 milli  
  TechCrunch · 2026-12-09 20:00

- [年内三笔投资，DeepSeek凑齐“本体-大脑-运动控制”](<https://36kr.com/p/4104847300019720?f=rss>)  
  一笔具身智能投资，在工商层面正式落地。 天眼查信息显示，12 月 3 日，上海温宇瓦力科技（品牌 Winverse AI）完成工商变更，杭州深度求索人工智能基础技术研究有限公司（持股1.25%，认缴出资1.3789万元）等新晋股东登场；公司  
  36氪 · 2026-12-09 19:57

- [苹果的“台灯”机器人明年想进你家，但眼下 Siri AI 还听不懂人话](<https://36kr.com/p/4104829105784323?f=rss>)  
  Siri 可能要长「手」了。 据彭博社记者 Mark Gurman 最新爆料，苹果正在研发一款搭载机械臂的 HomeView。这款设备可以转动屏幕、调整朝向，还能跟随用户的位置移动。 苹果计划争取在 2027 年底前推出，甚至讨论过在明年  
  36氪 · 2026-12-09 19:41

- [银河通用2026全球生态大会举行：发布具身智能全栈成果，携手全球伙伴共赢下一个十年](<https://36kr.com/p/4104869248059142?f=rss>)  
  12月9日，以“万有引力·共赢下一个十年”为主题的银河通用2026全球生态大会在中关村国家自主创新示范区展示中心·颐和厅举行。大会由银河通用机器人主办，汇聚政府、科研院校、产业链上下游企业、投资机构及全球生态合作伙伴，共同探讨通用具身智能的  
  36氪 · 2026-12-09 18:52

- [AMD收购Robotec.ai](<https://www.itjuzi.com/merger/14665>)  
  Robotec.ai是一家深科技软件研发商，为机器人与自主系统提供高保真数字孪生、物理仿真和合成数据，让开发者在实体部署前于虚拟环境中反复验证工况、排查故障、完成 sim-to-real。公司产品分三层：AIKROS 用 2D 流程仿…  
  IT桔子 · 2026-12-09 11:51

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
