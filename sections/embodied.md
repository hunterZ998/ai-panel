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

## 相关资讯 · 27 条

- [首例！人形机器人值守PIPAC](<https://www.163.com/dy/article/LFBADROS053469M5.html>)  
  网易科技频道 · 网易号 · 2026-12-29 18:38

- [机器人“教官”：时薪10元，宝妈是主力](<https://36kr.com/p/4133035081836290?f=rss>)  
  数据采集，正顺着数据采集众包平台，下沉到县城宝妈、失意小老板、待岗中年人的手里。 顶尖算法工程师年薪最高可达200 万，具身智能行业招聘平均年薪33.38 万；而教机器人干活的人，时薪最低不到10 块，仅是头部工程师的百分之一左右。 同一条  
  36氪 · 2026-12-29 18:36

- [蚂蚁灵波科技正式宣布完成60亿元A轮融资](<https://www.itjuzi.com/investevent/14710994>)  
  蚂蚁灵波科技是蚂蚁集团旗下的具身智能公司，致力于打造机器人的通用大脑。蚂蚁灵波科技正式宣布完成60亿元A轮融资，20余家产业和财务投资机构参投。本轮融资资金将主要用于具身原生基础模型研发以及商业化落地。投资方包括：中国电信人工智能基金…  
  IT桔子 · 2026-12-29 18:05

- [2027，给具身模型CEO们支个招](<https://36kr.com/p/4133110947964677?f=rss>)  
  12月中旬，Physical Intelligence（PI）发布了新一代具身模型π₁，机器人的长程任务能力有了明显提升。不过，相比此前几次模型发布，这一次，国内具身智能圈显得有些安静。 大家最近更关心的是通用大模型的进展。海外，OpenA  
  36氪 · 2026-12-29 17:45

- [AI编译物理世界，拓扑思寻求Pre-A轮融资](<https://36kr.com/p/4124409960189955?f=rss>)  
  具身智能走向量产，但机器人要真正看懂物理世界、记住场景、稳定作业，缺的不是"会动"，而是一张可计算的空间数据底座——知道自己在哪、周围有什么、下一步怎么走。这正是当前具身智能落地最卡脖子的一环。 佛山一家公司想补上这块拼图。拓扑思（TOPO  
  36氪 · 2026-12-29 17:40

- [Xbotics 公布CES 2027参展预告：五大展区亮相，品牌升级现场揭晓](<https://36kr.com/p/4133066467239681?f=rss>)  
  全球消费科技盛会 CES 2027，将于2027年1月6日至9日在美国拉斯维加斯会展中心举办。近日，国内人形机器人企业 Xbotics 正式对外披露参展计划，将携重磅产品及全新解决方案亮相CES 2027北馆 North Hall，展位号1  
  36氪 · 2026-12-29 16:53

- [风口下的灵巧手：使用成本，已成商业闭环拦路虎](<https://36kr.com/p/4132938701219591?f=rss>)  
  灵巧手进厂仍处早期探索阶段。寿命、维护与停机损失这三笔账同时算过来之前，“进入工业产线的少”仍是灵巧手行业最诚实的注脚。 近日，因时科技完成C3轮融资，合计融资金额数亿元人民币，重点推进新系列灵巧手研发及灵巧操作算法团队建设； 网传知情人士  
  36氪 · 2026-12-29 15:46

- [中国Robotaxi西进阿布扎比](<https://36kr.com/p/4132959486027528?f=rss>)  
  在12月的海湾信息技术展（GITEX）上，想找到一家中国科技公司并不那么困难。 除了展馆外墙上不再陌生的华为和阿里云的巨幅地广，宇树科技和它的机器人也占据了展馆过道中的显眼位置。另一些中国公司的产品则需要费点心思辨认。比如展馆入口处停着的几  
  36氪 · 2026-12-29 15:29

- [人形机器人量产前夜，关节模组正在迎来一场变化](<https://www.tmtpost.com/8256328.html>)  
  人形机器人这场竞争，哪家整机企业能笑到最后还不好说，做关节的倒是先成了赢家。  
  钛媒体 · 2026-12-29 15:11

- [韩国发布人形机器人安全指南：满足条件可不设围栏与工人同空间协作](<https://www.ithome.com/1/049/105.htm>)  
  IT之家 12 月 29 日消息，据韩联社于韩国标准时间 12 月 29 日报道，在国际安全标准尚未正式出台之际，韩国政府已率先推出人形机器人相关安全规范。 韩国产业通商部与雇佣劳动部于当地时间 12 月 29 日宣布，已先行制定并发…  
  IT之家 · 2026-12-29 15:07

- [一台MacBook就能训机器人，华人博士生开源世界模型新方案](<https://36kr.com/p/4132814368237321?f=rss>)  
  人形机器人全身运动追踪（Motion Tracking）训练卷疯了！ 自10月SuperMimic发布以来，InstantTrack、BlinkMimic等接连涌现。GitHub上甚至出现了一个专门收录相关成果的项目，目前已经汇集了50个社  
  36氪 · 2026-12-29 15:00

- [智元机器人正式发布超拟人高阶智能机器人NORA](<https://www.163.com/tech/article/LFASGVRH00098IEO.html>)  
  网易科技 · 2026-12-29 14:34

- [优艾智合港交所中止](<https://www.itjuzi.com/pre-ipo?comname=%E4%BC%98%E8%89%BE%E6%99%BA%E5%90%88>)  
  优艾智合是一家工业具身智能科技公司，致力于通过移动操作机器人驱动全球工业客户智能化变革，实现稳定、柔性、高效的生产。为半导体、能源化工、锂电、3C及其他制造、公用事业等诸多行业提供“一脑多态”具身智能机器人解决方案，包含高泛化智能模型…  
  IT桔子 · 2026-12-29 10:29

- [Ant Unit Robbyant Raises $898 Million for Humanoid Expansion](<https://www.bloomberg.com/news/articles/2026-12-29/ant-unit-robbyant-raises-898-million-for-humanoid-expansion>)  
  Bloomberg · 2026-12-29 10:00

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

[返回面板](../README.md) · 第 1 / 1 页
