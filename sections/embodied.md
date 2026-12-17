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

- [潜界科技完成天使轮的数亿元人民币融资](<https://www.itjuzi.com/investevent/14710157>)  
  潜界科技是一家UTAM具身全模态世界模型提供商，形成UTAM（Unified Tactile Action Model）具身全模态世界模型。打通视频、语言、机器人状态、动作与触觉等多模态数据的采集、清洗、时间同步、对齐、标注和训练链路…  
  IT桔子 · 2026-12-17 14:35

- [Western获得8000万美元A轮融资](<https://www.itjuzi.com/investevent/14710147>)  
  Western是一家运动部件制造商，专注自研并量产无人机无刷电机与机器人一体化执行器，面向自主飞行器、人形机器人赛道。产品共用一套磁学底层架构，无人机电机适配 1–3 组各类无人机平台，机器人执行器覆盖人形、移动机器人不同扭矩需求。公…  
  IT桔子 · 2026-12-17 14:07

- [上海：将外骨骼机器人等智能康复辅具产品纳入以旧换新补贴范围](<https://www.ithome.com/1/043/366.htm>)  
  IT之家 12 月 17 日消息，上海市商务委等多部门印发《加快上海市“人工智能 + 消费”发展行动方案（2026-2028 年）》，并于今天（17 日）下午发布。其中提出， 培育具身智能机器人消费。 支持研发具备多模态感知和场景自适…  
  IT之家 · 2026-12-17 14:07

- [从“人适应床”到“床适应人”：舒达首发「AI 睡眠世界模型」，开启具身智能卧室新纪元](<https://36kr.com/p/4115714193327617?f=rss>)  
  12月16日，「舒达AI 具身智能睡眠科技课题研讨会」在深圳INNO100 举办。舒达（Serta）特邀中国科学院计算技术研究所张迎伟、CrossFit 中国区负责人“撸铁老爹EZ”、智能硬件与手机生态资深从业者“一匹老万”（万志强）及科技  
  36氪 · 2026-12-17 13:03

- [具身智能公司理格万物获 DeepSeek 等投资，创始人俞涛是 95 后](<https://www.ithome.com/1/043/295.htm>)  
  IT之家 12 月 17 日消息，据投资界今日报道，理格万物（北京）科技有限公司发生工商变更， 新增 Monolith 砺思资本、DeepSeek、红杉中国、逐际动力 。 同时，理格万物（北京）科技有限公司注册资本由 100 万人民币…  
  IT之家 · 2026-12-17 11:02

- [π1发布，机器人操作能力远超GPT，电商打包能连干5小时](<https://36kr.com/p/4115690678503172?f=rss>)  
  12月16日晚，美国机器人模型企业Physical Intelligence（简称PI）正式发布了新一代机器人基础模型π₁，一款动作原生多模态模型。 ▲（图源：X） 不同于此前π₀系列的训练路线，该模型将机器人动作与图像、视频和语言一同纳入  
  36氪 · 2026-12-17 10:32

- [OpenAI 电脑操作 AI 工具 Skydive 破圈控制宇树机器人，37 秒把可乐放进抽屉](<https://www.ithome.com/1/043/240.htm>)  
  IT之家 12 月 17 日消息，根据 Awesome Skydive Robotics 开源项目收录信息，在 OpenAI 于 12 月 14 日推出全新电脑交互功能 Skydive 之后， 将其用于机器人领域的项目涌现，目前已收录…  
  IT之家 · 2026-12-17 10:22

- [硅基方舟获得A轮融资](<https://www.itjuzi.com/investevent/14710109>)  
  硅基方舟是文商体旅行业具身智能应用与生产力服务提供商，以自研 AIE-Agent OS 智能底座和 Arkasil OS 具身操作系统为核心，融合行业知识图谱与具身执行，打造“稳定胜任、持续评测、自主进化”的行业具身智能体。近日，硅基…  
  IT桔子 · 2026-12-17 10:01

- [DeepSeek首次投一位95后](<https://36kr.com/p/4115644776023554?f=rss>)  
  投资界跟踪发现，国家企业信用信息公示系统显示，由俞涛创立的通用具身智能公司理格万物（Grid Robotics）正式完成工商变更，穿透下来首轮全部投资方浮出——Monolith砺思资本、DeepSeek、红杉中国、逐际动力。 这是DeepS  
  36氪 · 2026-12-17 09:40

- [2026年资本对“蜘蛛人”下手了，幕墙清洗机器人初创被青睐](<https://36kr.com/p/4114744896816902?f=rss>)  
  2026年当头部VC同行都在疯狂投人形、具身智能时，几乎没有主流机构在“擦窗/外立面清洁机器人”这个细分方向出手过，而这家老牌机构的出手值得留意。 今年11月，金沙江创投在天使轮投了一家做幕墙清洗机器人的公司云未机器人，公司于2023年11  
  36氪 · 2026-12-16 19:02

- [火山引擎谭待：微短剧监管对 Seedance 收入没有太大影响](<https://www.ithome.com/1/042/978.htm>)  
  火山引擎总裁谭待在 2026 火山引擎原动力大会上回应微短剧专项治理政策，称 Seedance 视频模型收入没有受到太大影响。目前 Seedance 一半以上收入来自海外市场，短剧在国内 AI 视频市场占比也较低，广告营销、具身智能数据合成、实体工业等场景增幅明显。  
  IT之家·人工智能 · 2026-12-16 17:55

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
