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

- [北京具身智能机器人产业发展大会在昌平举办](<https://www.163.com/dy/article/LF01AJ5G0514R9OJ.html>)  
  网易科技频道 · 网易号 · 2026-12-25 09:27

- [魔法原子否认变卖传闻](<https://www.pedaily.cn/first/202444.shtml>)  
  12月24日，有消息称，追觅考虑将旗下孵化的人形机器人公司魔法原子（MagicLab）进行变卖，其中包括但不限于打包出售、降低估值进行融资。 就此，魔法原子方面向记者表示，相关报道信息不实。魔法原子目前业务运营和团队运转正常，按既定规…  
  投资界 · 2026-12-25 09:00

- [Kimi组建团队探索具身智能，舞肌前算法研究员加盟](<https://www.pedaily.cn/first/202442.shtml>)  
  据报道，月之暗面（Kimi）已正式组建具身智能研究团队，人员多来自Kimi原多模态预训练团队，目前具身智能核心团队约1人，并有一名来自灵巧手公司舞肌科技的前算法研究员于近期加入。 Kimi已购入机械臂、3D打印机，设立专门的实验空间，…  
  投资界 · 2026-12-25 08:59

- [投资界24h\| 字节Seed一号位吴永辉被爆将离职；FA说，最近都推消费了；Kimi组建具身智能团队](<https://www.pedaily.cn/first/202446.shtml>)  
  2026年12月25日快讯：FA机构近期重点推消费项目，同期一级市场科技赛道融资降温美的集团子公司拟联合三级国资发起10亿智能家居产业基金，拟聚焦上游核心技术布局通源量智完成数千万元天使轮融资，将用于量子计算相关技术研发。（投资界）…  
  投资界 · 2026-12-25 08:57

- [8点1氪丨宏胜多部门降薪，娃哈哈一员工实发月工资8.61元；追觅确认重返CES；美股全线收涨，Anthropic创上市新高](<https://36kr.com/p/4126886746905345?f=rss>)  
  今日热点导览 曝字节跳动Seed吴永辉即将离职 追觅考虑变卖旗下人形机器人公司？魔法原子：正在核查事实 百度、光环新网等入股芯展速 苹果OLED触控屏新款MacBook Pro销量低迷 软银与SpaceX就Starlink Mobile V  
  36氪 · 2026-12-25 08:07

- [【钛晨报】REITs发行交易机制再优化：上交所强调评估定价审慎，推动“长钱长投”；央行与证监会就资本市场流动性保障及稳市机制进行深入讨论；吴永辉将离开字节跳动](<https://www.tmtpost.com/8252494.html>)  
  阿里HappyShrimp 2.0即将上线，音乐生成从“抽卡”转向可编辑｜独家；宏胜多部门降薪，娃哈哈新的董事会已在筹备；Kimi 组建团队探索具身智能，舞肌前算法研究员加盟；英特尔CEO陈立武与儿子成立创投机构，募资规模据称突破80…  
  钛媒体 · 2026-12-25 07:20

- [人形机器人进厂，自动化设备榜前十有五家工控企业](<https://www.tmtpost.com/8252522.html>)  
  79家公司的ESG-V综合评级为AA级3家、A级11家、BBB级18家、BB级16家、B级22家、CCC级7家、CC级1家。怡合达、汇川技术和博实股份分列前三，分别来自其他自动化设备、工控设备和机器人三个领域。  
  钛媒体 · 2026-12-24 21:40

- [Enact Intelligence获得战略投资](<https://www.itjuzi.com/investevent/14710683>)  
  Enact Intelligence是一家机器人技术服务商，核心创新为在机器人驱动器内部集成力感知能力，无需额外触觉传感器，构建全身触觉感知系统，配套 AI 运动控制模型，支持机械臂、人形机器人等多种形态。产品瞄准欧洲中小工厂多品种柔…  
  IT桔子 · 2026-12-24 14:26

- [Asylon Incorporated获得超3000万美元B+轮融资](<https://www.itjuzi.com/investevent/14710607>)  
  Asylon Incorporated是一家安保机器狗研发商，提供无人机、机器狗和软件，作为其机器人安全即服务 \(RaaS\) 。可以通过机器狗和飞行摄像头进行地面巡逻，确保场地安全，这些摄像头的覆盖范围比固定摄像头更大。无人机狗可以被…  
  IT桔子 · 2026-12-23 16:33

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
