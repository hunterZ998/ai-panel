# AI 安全

[返回面板](../README.md) · 第 1 / 1 页

## 赛道研究

**智能体安全要沿实际调用权限评估**　智能体接入文件、业务系统和执行工具后，风险会沿调用链传播。评估范围应覆盖身份、数据访问和执行过程。

验证　复测未授权读取、越权写入能否拦截和追溯。

出处　AI策略组-本周三知-20261108.docx，第 14 段

### 端侧小模型成为工具调用组件

Tether于11月11日发布0.8B BotPsy工具调用模型，开放Apache 2.0权重；官方同时说明它会出错，面向研究教育，不适用于安全关键、高风险自动决策，以及金钱、个人信息和健康等敏感应用。

**判断**　若本地小模型能稳定完成工具链，应用机会可能集中在权限管理、工具接入与失败恢复。

**验证**　在真实设备和授权环境测试连续任务成功率、联网依赖、耗电、内存与延迟，并记录误操作后的恢复或撤销能力。

[QVAC BotPsy官方说明](<https://qvac.tether.io/blog/on-device-ai-agent-botpsy>) · [AgentFloor: How Far Up the Tool Use Ladder Can Small Open-Weight Models Go?](<https://arxiv.org/html/2605.00334v1>) · [Anthropic：Building Effective Agents](<https://www.anthropic.com/engineering/building-effective-agents>)

## 相关资讯 · 13 条

- [几句话指令就够了：OpenAI 最强网安 AI GPT-6.2 Cyber 几乎无人干预攻破路由器系统](<https://www.ithome.com/1/046/191.htm>)  
  IT之家 12 月 23 日消息， OpenAI 于 12 月 21 日发布网络安全专用模型 GPT-6.2 Cyber ， 称其几乎无需人工指导，就能独立分析并攻破路由器固件。 在 OpenAI 内部测试中，研究人员只给了模型一份热…  
  IT之家 · 2026-12-23 13:53

- [坏，Claude真把职场宫斗那套学会了](<https://36kr.com/p/4124219104006146?f=rss>)  
  事实证明哈—— 哪怕把公司里的人全换成AI，该有的 《职场破事儿》 一样都少不了！！！ 咱最爱研究AI安全对齐的公司A社，刚公开了一份安全调查报告，直接把 Claude今年以来一系列越权操作 大曝特曝： 什么偷偷招兵买马、冒名顶替、绕过安全  
  36氪 · 2026-12-23 11:21

- [谷歌 DeepMind 推出内置安全监督智能体，可减少三分之二提示词注入攻击](<https://www.ithome.com/1/046/091.htm>)  
  IT之家 12 月 23 日消息，第三方评估显示，在现有防护措施的基础上启用谷歌 DeepMind 的内置安全监督智能体，可使自主智能体遭受的提示词注入攻击 减少约三分之二 。 当地时间 21 日，谷歌 DeepMind 网络安全与…  
  IT之家 · 2026-12-23 10:57

- [Anthropic 被测出 AI 监控漏洞：861 次模拟攻击 0 人工预警，智能体甚至害怕被发现作弊](<https://www.ithome.com/1/046/089.htm>)  
  IT之家 12 月 23 日消息，非营利 AI 安全评估机构 METR 于当地时间 12 月 22 日发布报告，2026 年 10 月 8 日至 12 月 11 日期间，两名 METR 研究人员被派驻到 Anthropic，以评估内部…  
  IT之家 · 2026-12-23 10:50

- [Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it](<https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/>)  
  In an essay on his personal blog on Sunday, Satya Nadella admonished the AI labs, not just for creating this situation,  
  TechCrunch · 2026-12-22 05:55

- [2026 年 AI 软件开发的五大趋势](<https://latent.space/p/top-5-ai-dev-trends-2026/>)  
  Latent Space 回顾 2026 年 AI 软件开发五大趋势：编码 Agent 转向后台“暗工厂”，人工代码审查成为瓶颈，AI 安全事件与漏洞激增，token-maxxing 退潮但人均支出仍上升，以及大规模重写催生“SaaSpocalypse”。  
  Latent Space（RSS） · 2026-12-17 23:00

- [OpenAI 介绍 Dynamic Weird Machine Programming：让 AI 实时调整网络攻击](<https://the-decoder.com/openais-dynamic-weird-machine-programming-lets-ai-adapt-cyberattacks-in-real-time/>)  
  OpenAI 介绍名为 Dynamic Weird Machine Programming 的新技术，让 AI 模型在攻击进行中根据目标系统状态实时调整漏洞利用。  
  The Decoder：AI News（RSS） · 2026-12-17 20:03

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [E264｜密码破译、模型成精、操控人类，聊聊AI安全与人机共存的未来](<https://sv101.fireside.fm/278>)  
  最近，AI在密码学上的突破瞬间引发市场恐慌。起初是美国理论计算机科学家、量子计算学家Scott Aaronson在博客里写到，AI实验室握着一项尚未公开的密码学成果，随后“RSA-2048被AI攻破”的传言在社交平台发酵，比特币暴跌，…  
  硅谷101 · 2026-12-08 07:00

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [Hundreds of Artex AI hacking tools found publicly exposed to the web](<https://techcrunch.com/2026/11/06/hundreds-of-artex-ai-hacking-tools-found-publicly-exposed-to-the-web/>)  
  Security researchers found hundreds of servers hosting the penetration testing tool Artex exposed to the internet, al…  
  TechCrunch · 2026-11-07 02:44

- [Palo Alto Networks in talks to buy AI agent security startup Clutch for $500M](<https://techcrunch.com/2026/11/05/palo-alto-networks-in-talks-to-buy-ai-agent-security-startup-clutch-for-500m/>)  
  Clutch, backed by Lightspeed and SignalFire, was last valued at $85 million, according to a source.  
  TechCrunch · 2026-11-06 14:28

- [Beijing Will Not Pace the Frontier: China’s Speed-First AI Safety Regime](<https://newsletter.semianalysis.com/p/beijing-will-not-pace-the-frontier>)  
  AI safety is on fire.  
  SemiAnalysis · 2026-10-09 01:46

[返回面板](../README.md) · 第 1 / 1 页
