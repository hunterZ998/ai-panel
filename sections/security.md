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

- [纳德拉发长文警告：AI正在向全世界征收一笔永久性的税](<https://36kr.com/p/4121162719547399?f=rss>)  
  随着AI对网络安全的影响增大，网上出现了一个令人费解的场面。 黑客买AI发动网络攻击，银行买同样的AI来抵御攻击。 摩根大通董事长兼CEO杰米·戴蒙（Jamie Dimon）此前就曾抱怨，称银行花钱请AI公司来抵御AI带来的威胁，简直就像“  
  36氪 · 2026-12-21 07:56

- [微软CEO纳德拉：前沿AI模型应优先供给网络安全防御人员使用，且按成本价提](<https://www.163.com/dy/article/LELGSG5D0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-21 07:27

- [a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse](<https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/>)  
  Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI \(and he has his lis  
  TechCrunch · 2026-12-19 07:43

- [Mercor 承认安全事件后部分客户暂停项目](<https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/>)  
  AI 数据标注公司 Mercor 公开承认，一起安全事件影响了其基础设施的“有限部分”，部分客户因此临时暂停了少量项目。CEO Brendan Foody 称事件在 24 小时内得到控制，预计本周恢复大部分暂停项目，但未说明事件性质或是否有数据泄露。此前 Forbes 报道 Google 和 Anthropic 已暂停与 Mercor 的合作。  
  TechCrunch：AI（RSS） · 2026-12-18 04:58

- [疑似 AI 驱动的网络攻击持续波及美国私营部门与政府机构](<https://the-decoder.com/suspected-ai-powered-cyberattacks-continue-to-hit-the-private-sector-and-us-government/>)  
  美国保险公司 Allstate 将持续数周的 IT 中断归咎于疑似 AI 驱动的攻击，并于 12 月 15 日向 SEC 提交文件说明情况。美国国务院也因“潜在安全事件”下线部分系统，路透社称约 80 家机构受 Microsoft IIS 漏洞入侵影响。报道指出，DeepSeek 最新开源模型等新模型能以更低成本发起至少与约六个月前西方前沿模型同等有效的攻击。  
  The Decoder：AI News（RSS） · 2026-12-18 03:25

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [Scoop: House Dems hit with early pressure for AI crackdown](<https://www.axios.com/2026/12/14/ai-democrats-congress-guardrails-ad-safety-freeze>)  
  An AI safety group is going straight to the home districts of powerful incoming House Democrats with ads urging them…  
  Axios · 2026-12-14 18:00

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
