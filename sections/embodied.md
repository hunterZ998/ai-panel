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

- [宇树科技回应“拟用不超 35 亿元闲置资金理财”：35 亿元是最大额度，后续也会根据募投项目进度进行调整](<https://www.ithome.com/1/042/776.htm>)  
  IT之家 12 月 16 日消息，宇树科技昨日（15 日）发布公告， 宣布将使用最高不超过 35 亿元的部分闲置募集资金（含超募资金）进行阶段性现金管理 。 宇树科技募集资金投资项目拟分二至三年投入，总投资金额达 42.02 亿元，包…  
  IT之家 · 2026-12-16 14:58

- [国产 GPU 训练性能逼近国际主流：天数智芯完成具身智能模型 2 万步零中断训练](<https://www.ithome.com/1/042/751.htm>)  
  IT之家 12 月 16 日消息，据《科创板日报》报道，国内通用 GPU 及 AI 算力系统厂商天数智芯完成具身智能强化学习框架 RLinf 适配，相关代码已正式 合入 RLinf 官方主线 。 开发者可直接使用官方训练示例，在天数智…  
  IT之家 · 2026-12-16 14:44

- [2026，具身智能失意者“联盟”](<https://36kr.com/p/4114339683309447?f=rss>)  
  2026年，具身智能一边前进，一边倒下。 据第一财经2026年11月的统计，综合IT桔子数据库和企查查信息，从2025年初到2026年11月，机器人行业至少有29家公司走向破产、解散或停止运营。它们拿到过多轮融资，被知名机构押注，估值一度走  
  36氪 · 2026-12-16 11:54

- [物理AI的Scaling，群核从真实世界找答案](<https://36kr.com/p/4113454730069508?f=rss>)  
  12月12日，GPT-6.3 Astra的发布轰动了海内外的具身智能圈。GPT-6.2 Astra版本发布时，在Current Robotics的真机测试中，18项任务的平均成功率只有45.6%，GPT-6.3 Astra将其直接拉到了惊人  
  36氪 · 2026-12-15 20:26

- [梁文锋，来抢机器人的饭碗了](<https://36kr.com/p/4113369473681153?f=rss>)  
  一边做投资，一边自己招兵买马，梁文锋对具身赛道表现出极大的热情。 这不，DeepSeek又入股了一家成立于今年8月，名为温宇瓦力的具身智能创业公司。这是今年下半年DeepSeek在具身智能赛道的第三次出手。此前，DeepSeek斥资1.41  
  36氪 · 2026-12-15 19:31

- [具身数据的双重转向](<https://36kr.com/p/4113252648933000?f=rss>)  
  下一批数据该怎么采？ 过去，答案可能在项目启动前就已经写进需求清单：多少场景、多少任务、多少小时。现在，在一些项目中，答案开始由训练结果给出。先采小样、跑训练、看评测，再围绕失败补采数据。 变化看似只发生在采集现场，实则指向 数据公司的生意  
  36氪 · 2026-12-15 19:01

- [五八智能获得近1.39亿元战略投资](<https://www.itjuzi.com/investevent/14710006>)  
  五八智能是中国兵器装备集团旗下专注仿生智能与机器人研发的国有高新技术企业，重点布局“大安全”和“大工业”业务方向，深耕通用型人形机器人、行业级四足机器狗技术突破和产品研发。天玛智控12月15日公告，公司拟与某国有基金组建联合体，通过上…  
  IT桔子 · 2026-12-15 18:29

- [人形机器人的商业死穴：做得越像人，用户越不敢买](<https://36kr.com/p/4113227299129093?f=rss>)  
  智人对他者的排斥是刻骨铭心的。 撰文 \| 谭寅亮 中欧国际工商学院决策科学与管理信息系统教授 2026年2月2日，特斯拉宣布第三代Optimus即将亮相，并抛出“年产百万台”的量产目标；马斯克进一步确认将以德克萨斯州为核心推进规模化制造，同  
  36氪 · 2026-12-15 18:08

- [Reflection Robotics 发布机器人基础模型 RM-1，瞄准电子制造一次性学习](<https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/>)  
  Reflection Robotics 推出首个机器人基础模型 RM-1，基于 Transformer，可与数百万现有工厂机械臂兼容，经简短演示即可学会分拣、紧固等任务。公司称其区别于视觉-语言-动作和世界-动作模型，训练数据为数万小时视频，并搭配自研相机系统实现亚毫米精度。Reflection 正与多家大型制造商合作，将模型部署到产线机器人上。  
  TechCrunch：AI（RSS） · 2026-12-09 20:00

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
