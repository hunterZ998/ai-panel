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

## 相关资讯 · 24 条

- [Figure亮出全球最大机器人训练厂：400台人形机器人24小时干家务，经验实时](<https://www.163.com/dy/article/LEU6TVI505198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-24 16:36

- [具身智能2026：泡沫、出清与底牌](<https://www.tmtpost.com/8251579.html>)  
  供应链成了最后底牌。  
  钛媒体 · 2026-12-24 15:23

- [韩国“超级人形机器人”亮相：身高 2.9 米、重达 2 吨，双臂可举起 600 公斤重物](<https://www.ithome.com/1/046/913.htm>)  
  IT之家 12 月 24 日消息，据韩国媒体 Edaily 当地时间 12 月 23 日报道，韩国机器人企业 KNR Systems 当日首次公开了自主研发的工业机器人“超级人形机器人”（Super Humanoid）的完整原型机，主…  
  IT之家 · 2026-12-24 15:10

- [Enact Intelligence获得战略投资](<https://www.itjuzi.com/investevent/14710683>)  
  Enact Intelligence是一家机器人技术服务商，核心创新为在机器人驱动器内部集成力感知能力，无需额外触觉传感器，构建全身触觉感知系统，配套 AI 运动控制模型，支持机械臂、人形机器人等多种形态。产品瞄准欧洲中小工厂多品种柔…  
  IT桔子 · 2026-12-24 14:26

- [“追觅系”机器人公司魔法原子否认“被变卖”传闻：相关报道信息不实，按既定规划推进融资工作](<https://www.ithome.com/1/046/806.htm>)  
  IT之家 12 月 24 日消息，日前有传闻称追觅考虑将旗下孵化的人形机器人公司魔法原子（MagicLab）进行变卖，其中包括但不限于打包出售、降低估值进行融资。 对此，魔法原子方面今日向《每日经济新闻》表示，相关报道信息不实。魔法原…  
  IT之家 · 2026-12-24 13:30

- [鸿海、川崎重工合资设立 AI 机器人企业，初期聚焦标准半人形机器人](<https://www.ithome.com/1/046/803.htm>)  
  IT之家 12 月 24 日消息，鸿海科技集团本月 22 日宣布与日本工业机器人巨头川崎重工展开合作，双方将共同出资设立 AI 机器人公司。这一合资企业将以“重塑 AI 机器人，赋能真实世界”为核心愿景， 加速推动 AI 机器人的实际…  
  IT之家 · 2026-12-24 13:16

- [“智驱无界，启序新章”第五届中国机器人产业大会在深圳成功举办](<https://36kr.com/p/4125703570362881?f=rss>)  
  12月21-22日，由具身之家、投资家网、深圳湾科技发展有限公司联合主办的“第五届中国机器人产业大会暨2026深圳湾具身智能生态大会”，在深圳南山隆重启幕。 本届大会以“智驱无界 启序新章”为主题，围绕具身智能的技术护城河、规模化交付、产投  
  36氪 · 2026-12-24 12:21

- [孙正义谈具身智能：2040年规模将超20万亿美元，中美将是互相独立的市场](<https://36kr.com/p/4125637709632002?f=rss>)  
  12月23日，挪威主权财富基金旗下播客《In Good Company》上线了其CEO 尼古拉·唐根（Nicolai Tangen）与孙正义的最新对话。两人讨论了近期AI资产价格的回落、算力基础设施的融资风险，以及超级智能和具身智能的商业化  
  36氪 · 2026-12-24 11:03

- [“放弃独立IPO”传闻背后：云鲸还在低谷里](<https://36kr.com/p/4124633834034822?f=rss>)  
  云鲸的IPO故事，出现了另一种讲法。 12月22日，IPO早知道报道称， 云鲸智能有意放弃独立IPO，转而选择并购重组的资本化路径。 报道提到，云鲸曾与九阳股份进行多轮谈判，随后一家头部具身智能企业也开出了新的条件。截至发稿，云鲸与九阳股份  
  36氪 · 2026-12-23 19:38

- [500 TOPS算力背后，具身智能也迎来芯片竞赛！首程控股布局辉羲智能](<https://36kr.com/p/4121617790996488?f=rss>)  
  机器人进入工厂、仓库及商业空间后，需要同时处理视觉、触觉等信息，并在有限的时间内完成感知、决策和动作控制。如何在有限体积、功耗及散热条件下提供稳定计算能力，正成为具身智能工程化的重要课题。2026年10月，首程控股（0697.HK）旗下基金  
  36氪 · 2026-12-23 19:14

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
