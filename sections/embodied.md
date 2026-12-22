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

- [绿源押注原生智能与具身智能，两轮车从“手机外挂”跨入“独立车机时代”](<https://www.163.com/dy/article/LEO58KAG0512D03F.html>)  
  网易科技频道 · 网易号 · 2026-12-22 08:02

- [OpenAI 发布新模型 GPT-Ada：专攻具身智能、芯片设计，但充值了都用不上](<https://36kr.com/p/4122206271115272?f=rss>)  
  距离 GPT-6.3 Astra 发布才过去 10 天，OpenAI 又掏出了一个比它更强的模型。 这一次，你不用着急打开 ChatGPT，看看模型列表里有没有更新，也不用纠结要不要咬咬牙，把 Plus 升级到 Pro。 因为即便你订阅了最  
  36氪 · 2026-12-22 07:54

- [听得见，动得了：人形机器人浪潮，哪些企业准备好了？](<https://36kr.com/p/4121918812966921?f=rss>)  
  特斯拉股东大会之后，Optimus 的进度终于有了一个明确的时间坐标。 对外释放的说法是：产线放到汽车工厂里，年产能目标指向 100 万台，规模化量产的时间点落在 2027 年第四季度。马斯克还补了一句大实话：“原型机不难，真正棘手的，是啃  
  36氪 · 2026-12-21 21:21

- [别嘴犟了，具身智能的「Astra分层套壳」时代要来了](<https://36kr.com/p/4121847663384193?f=rss>)  
  同一个仿真机械臂，两个机器人“大脑”进行PK。 这场PK之外，通用模型刚在另一场真机评测里刷出高分。 第三方模型评测机构Artificial Analysis在AA-Robotics v0.1中，让OpenAI刚发布的GPT-6.3 Ast  
  36氪 · 2026-12-21 20:36

- [家电圈狂卷「多合一」：冰箱能看电视、洗地机能吸尘，噱头OR刚需？](<https://36kr.com/p/4121727264888705?f=rss>)  
  冰箱能看电视、扫地机器人长出了机械臂、洗衣机里一口气塞进了三个滚筒……如今的家电厂商，似乎越来越不能接受自家的产品只能干一件事了。 尤其是在逛了一圈电商平台后，小雷发现，甭管是售价上万元的大家电，还是几十块钱的厨房小家电，都恨不得给自己冠上  
  36氪 · 2026-12-21 19:52

- [索拉智能完成Pre-A轮融资,致力于打造数字化人工智能交互终端零部件](<https://www.pedaily.cn/first/201574.shtml>)  
  惠州市索拉智能科技有限公司12月21日完成数千万元Pre-A轮融资，由苏州趋势投资管理的创投基金投资。该公司2024年4月成立，主营精密执行机构，产品配套小鹏、奇瑞等车企，布局具身智能领域。融资为其补充现金流，带来治理框架与产业资源，…  
  投资界 · 2026-12-21 13:25

- [Physical Intelligence获得逾15亿美元战略投资](<https://www.itjuzi.com/investevent/14710320>)  
  Physical Intelligence是一家机器添加高级智能软件研发商，计划创建可以为各类机器人和机器添加高级智能的软件，希望将用于构建语言模型的技术与自己的控制和指导机器的技术相结合，最终目标是创建一个作为一种通用机器人系统的人…  
  IT桔子 · 2026-12-21 11:54

- [天绛芯华获得种子轮融资](<https://www.itjuzi.com/investevent/14710289>)  
  天绛芯华是一家具身智能场景应用与运营服务商，公司以全栈自研的“灵枢”场景任务大脑为技术底座，围绕具身智能场景应用与运营、公共服务空间解决方案、机器人后市场维保三大业务线，服务具身智能场景应用的全生命周期。近日，天绛芯华获得种子轮融资，…  
  IT桔子 · 2026-12-21 11:44

- [优艾智合机器人今起招股 引入合肥建精东投基石投资有限公司等基石投资者](<https://www.itjuzi.com/investevent/14710301>)  
  优艾智合是一家工业具身智能科技公司，致力于通过移动操作机器人驱动全球工业客户智能化变革，实现稳定、柔性、高效的生产。为半导体、能源化工、锂电、3C及其他制造、公用事业等诸多行业提供“一脑多态”具身智能机器人解决方案，包含高泛化智能模型…  
  IT桔子 · 2026-12-21 10:28

- [优艾智合港交所公开招股](<https://www.itjuzi.com/pre-ipo?comname=%E4%BC%98%E8%89%BE%E6%99%BA%E5%90%88>)  
  优艾智合是一家工业具身智能科技公司，致力于通过移动操作机器人驱动全球工业客户智能化变革，实现稳定、柔性、高效的生产。为半导体、能源化工、锂电、3C及其他制造、公用事业等诸多行业提供“一脑多态”具身智能机器人解决方案，包含高泛化智能模型…  
  IT桔子 · 2026-12-21 10:23

- [LionsBot获得8440万美元B+轮融资](<https://www.itjuzi.com/investevent/14710258>)  
  LionsBot是一家商用自主清洁机器人研发商，面向机场、医院、购物中心、仓库、工厂等商业与工业场景，开发 AI 自主洗地、扫地、吸尘机器人。依托自研 LionsOS 机器人操作系统与 LionsCloud 云端集群管控平台，结合激光…  
  IT桔子 · 2026-12-18 16:30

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
