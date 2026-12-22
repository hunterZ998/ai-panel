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

## 相关资讯 · 12 条

- [美国“超级智能”工作组梳理四类 SI 风险：涉及儿童保护、金融犯罪和网络攻击，要求联邦机构加强执法](<https://www.ithome.com/1/045/935.htm>)  
  IT之家 12 月 22 日消息，当地时间 12 月 22 日，美国白宫发布了一份备忘录，梳理了现有联邦法律法规在“超级智能”（Super Intelligence）时代的适用范围，明确要求联邦机构利用现有法律权限，加强对人工智能相关…  
  IT之家 · 2026-12-22 20:31

- [白泽驭智完成首轮融资](<https://www.itjuzi.com/investevent/14710410>)  
  白泽驭智是一家智能体安全基础设施企业，致力于建立可验证的运行边界，为人工智能高质量发展与关键领域安全应用提供坚实支撑。定义前沿AI自主网络攻击能力测评体系，打造出具有全球标尺意义的AgentCyberRange。近日，白泽驭智完成首轮…  
  IT桔子 · 2026-12-22 10:24

- [Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it](<https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/>)  
  In an essay on his personal blog on Sunday, Satya Nadella admonished the AI labs, not just for creating this situation,  
  TechCrunch · 2026-12-22 05:55

- [a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse](<https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/>)  
  Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI \(and he has his lis  
  TechCrunch · 2026-12-19 07:43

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
