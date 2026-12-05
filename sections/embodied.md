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

## 相关资讯 · 25 条

- [具身智能“数据”生意：百亿资本押注，商业化待解](<https://www.tmtpost.com/8229966.html>)  
  人形机器人整机尚未跑通商业化，460亿元融资已涌入数据赛道，跨本体复用、标准化与闭环能力，持续考验商业可持续性  
  钛媒体 · 2026-12-05 18:39

- [人形机器人正在逃离替代窄门](<https://www.tmtpost.com/8229920.html>)  
  算不平替代账，游乐设施或成新解  
  钛媒体 · 2026-12-05 16:52

- [大模型越强，机器人的“大脑”越不值钱](<https://www.tmtpost.com/8229539.html>)  
  具身智能进入“大脑贬值，身体升值”的时代  
  钛媒体 · 2026-12-05 16:01

- [鹿明机器人获数亿元A+轮融资，加速具身智能规模化落地](<https://www.163.com/tech/article/LDCOHQMC00099DKL.html>)  
  网易科技 · 2026-12-05 11:32

- [9点1氪丨小林制药毒保健品已致数百人死亡；英伟达向部分员工发放一次性股票奖励；“一代神车”宝来停产停售](<https://36kr.com/p/4098629352489990?f=rss>)  
  今日热点导览 国内金饰克价涨至1123元 Qwen4-35B开源，平头哥真武芯片提供大规模推理服务 微信读书回应大量账号被封 Anthropic将于12月21日纳入纳斯达克100指数 马斯克：人形机器人预计2027年Q4实现规模化生产 TO  
  36氪 · 2026-12-05 09:09

- [人形机器人公司 Foundation 解雇联合创始人、拖欠工资后濒临崩溃](<https://arstechnica.com/ai/2026/12/robo-soldier-startup-imploding-after-co-founder-firing-missed-payrolls/>)  
  人形机器人初创公司 Foundation 在解雇联合创始人、连续拖欠工资后陷入危机，其 Phantom MK-1 机器人此前仅靠宣传短片示人，几乎没有公开硬件与软件能力证据。  
  Ars Technica：AI（RSS） · 2026-12-05 04:37

- [Multiverse Computing 发布紧凑型机器人模型 Ash-Droid 与 Ash-Libero](<https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>)  
  Multiverse Computing 用 CompactifAI 技术压缩 Physical Intelligence 的 π0.5，发布 Ash-Droid（1.51B 参数）和 Ash-Libero（1.46B 参数）两个 VLA 模型。  
  Hugging Face 社区博客 · 2026-12-04 23:30

- [具身智能的下半场拼的是通用性](<https://36kr.com/p/4097633843107461?f=rss>)  
  具身智能产业的下一轮竞争，有相当一部分会发生在工业和物流自动化市场。面对同一道生产任务，客户的选择可能是现有的专用设备，也可能是装上学习模型的工业机械臂，或者一种新形态的机器人。客户除了看机器现在能按要求完成多少工作，也得考虑换了工件、工位  
  36氪 · 2026-12-04 21:22

- [大模型越强，机器人的“大脑”越不值钱](<https://36kr.com/p/4097835301426822?f=rss>)  
  近日，大模型企业密集招聘具身智能方向人才。 DeepSeek官网正式放出具身智能方向的招聘岗位，挂出的岗位包括多模态理解研究员和Agent数据策略工程师，工作方向覆盖数据、算法、具身智能、机器人仿真和真机验证。 根据《财经》报道，MiniM  
  36氪 · 2026-12-04 21:14

- [微亿智造在港交所上市](<https://www.itjuzi.com/investevent/14709214>)  
  微亿智造是一家工业具身智能机器人公司，致力于提供开箱即用、高度柔性且具备卓越智能水平的工业具身智能机器人（EIIR）产品及解决方案。通过自研的全栈式软硬件系统及全面的系统工程能力，成功开发能自主感知、学习、决策并执行复杂任务的EIIR…  
  IT桔子 · 2026-12-04 10:23

- [微亿智造港交所正式上市](<https://www.itjuzi.com/pre-ipo?comname=%E5%BE%AE%E4%BA%BF%E6%99%BA%E9%80%A0>)  
  微亿智造是一家工业具身智能机器人公司，致力于提供开箱即用、高度柔性且具备卓越智能水平的工业具身智能机器人（EIIR）产品及解决方案。通过自研的全栈式软硬件系统及全面的系统工程能力，成功开发能自主感知、学习、决策并执行复杂任务的EIIR…  
  IT桔子 · 2026-12-04 10:18

- [维泛智能完成数亿元天使轮融资](<https://www.itjuzi.com/investevent/14709211>)  
  维泛智能是一家原生机器人大脑芯片研发商，主要从事具身智能融合芯片研发业务，并提供机器人核心计算方案。近日，维泛智能完成数亿元天使轮融资。本轮融资主要投资方包括老股东燕创集团（连续三轮投资）、乐聚系投资人，以及新股东同新汇金、中关村科学…  
  IT桔子 · 2026-12-04 10:11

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
