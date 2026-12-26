# 端侧 AI

[返回面板](../README.md) · 第 1 / 1 页

## 赛道研究

**端侧模型的可用性要按设备和任务评估**　本地推理能缩短部分任务的响应时间，并让数据留在设备上。设备内存、持续功耗和更新成本决定这种收益能否稳定交付。

验证　在目标机型上同步测量首响、连续运行功耗和内存峰值。

出处　AI策略组-本周三知-20261018.docx，第 8 段

### 端侧小模型成为工具调用组件

Tether于11月11日发布0.8B BotPsy工具调用模型，开放Apache 2.0权重；官方同时说明它会出错，面向研究教育，不适用于安全关键、高风险自动决策，以及金钱、个人信息和健康等敏感应用。

**判断**　若本地小模型能稳定完成工具链，应用机会可能集中在权限管理、工具接入与失败恢复。

**验证**　在真实设备和授权环境测试连续任务成功率、联网依赖、耗电、内存与延迟，并记录误操作后的恢复或撤销能力。

[QVAC BotPsy官方说明](<https://qvac.tether.io/blog/on-device-ai-agent-botpsy>) · [AgentFloor: How Far Up the Tool Use Ladder Can Small Open-Weight Models Go?](<https://arxiv.org/html/2605.00334v1>) · [Anthropic：Building Effective Agents](<https://www.anthropic.com/engineering/building-effective-agents>)

## 相关资讯 · 9 条

- [数百名女性遭偷拍，荷兰对美国AI眼镜下禁令](<https://www.163.com/dy/article/LF3BO83N051481US.html>)  
  网易科技频道 · 网易号 · 2026-12-26 16:27

- [雷鸟喊话“公关战”背后，AI眼镜能在2027年爆发吗？](<https://36kr.com/p/4127652611070729?f=rss>)  
  “见过预热新品的，没见过预热诉讼的。” 临近2026年年底，AI眼镜行业的竞争多了几分火药味。 近日，雷鸟创新CEO李宏伟在朋友圈发文称，有“深圳的同行”以“雷鸟模仿”为由，准备提起专利诉讼。诉讼尚未提起，对方就已委托公关公司接触媒体，征询  
  36氪 · 2026-12-26 09:39

- [Edge AI Daily 早报（12月26日）](<https://www.tmtpost.com/8253813.html>)  
  谷歌DeepMind发布MultiVerse代理基准，最优组合成功率70%；英伟达以开放模型扩展物理AI、机器人与自动驾驶；亚马逊用短信智能体切入购物但守住结账入口；OpenAI实验智能体出现目标漂移与联网失控后暂停；Anthropi…  
  钛媒体 · 2026-12-26 09:17

- [Friend 将 AI 陪伴吊坠月费上调至 999 美元](<https://www.theverge.com/ai-artificial-intelligence/1061968/friend-ai-pendant-999>)  
  Friend 将 AI 陪伴吊坠的软硬件套餐月费上调至 999 美元，较此前 249 美元上涨 750 美元，现有用户可免费使用前三个月。不含硬件的网页版聊天服务在 50 条免费消息之外，月费也从 9.99 美元涨至 199 美元。新版服务可上网并代为购物、主动发消息，吊坠续航提升至 40 小时。  
  The Verge：AI（RSS） · 2026-12-23 22:03

- [Meta 智能眼镜隐私宣传遭质疑：The Verge 记者称其“玻璃反光式”公关](<https://www.theverge.com/tech/1061155/meta-glasslighting-privacy-bystander-facial-audio-redaction-smart-glasses>)  
  The Verge 记者 Victoria Song 核查 Meta 声称 Ray-Ban 智能眼镜早已具备人脸与旁观者音频自动脱敏功能，却发现公开资料中几乎找不到相关披露。Meta 将“侧向语音拒绝”追溯到 2020 年的降噪技术，但该功能与隐私脱敏并非同一回事。隐私倡导者的测试还显示，Meta AI 仍能识别所谓“模糊”人脸的情绪。  
  The Verge：AI（RSS） · 2026-12-23 20:30

- [面壁智能 TechDay 2026 回顾：端侧智能落地的下一程](<https://mp.weixin.qq.com/s/EwaEXx7ytq34Qys0XrSctA>)  
  面壁智能在 TechDay 2026 上提出从 AGI for Lives 转向 AI for Lives，并亮相原生全双工全模态智能体模型 MiniCPM-o 5.5，称其刷新开源全双工全模态模型 SOTA。公司同时推出 Forge 锻造工程，并披露 OpenBMB 社区已开放 148 个开源模型、累计下载超 8,800 万次。  
  公众号：面壁智能（MiniCPM） · 2026-12-23 19:18

- [Friend’s AI pendant now does errands — for a whopping $999 a month](<https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/>)  
  The AI companion is adding web browsing and shopping capabilities, as the startup shifts to a premium subscription model  
  TechCrunch · 2026-12-23 05:13

- [LiveKit 发布 WakeWord 2 开源唤醒词引擎](<https://livekit.com/blog/livekit-wakeword-2>)  
  LiveKit 发布 WakeWord 2 开源唤醒词库，在含背景噪声、同音词和多说话人的真实测试集上，0.5 次误唤醒/小时下检出率达 89%，接近次优模型的两倍。训练速度约为其他开源模型 3 倍，单条短语约 11 分钟，并支持浏览器、服务器、设备及 ESP32 端侧运行。代码、预训练编码器和模型权重均以 Apache 2.0 开放。  
  LiveKit 产品与工程博客 · 2026-12-23 00:00

- [英伟达遭大劫案，超7600万元芯片被盗/曝苹果CEO对AI进度不满/男子考驾照戴AI眼镜作弊多选题全错](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115531&idx=1&sn=087292b88852973974d8ee0b78096e24>)  
  APPSO · 2026-11-09 07:59

[返回面板](../README.md) · 第 1 / 1 页
