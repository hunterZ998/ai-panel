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

## 相关资讯 · 15 条

- [OpenAI 安全部门大洗牌：高管与研究员闹翻，首席研究官亲自接管](<https://www.ithome.com/1/044/483.htm>)  
  OpenAI 撤回了今年夏季对安全团队汇报架构的调整，安全主管 Saachi Jain 改为向首席研究官 Mark Chen 汇报。此前安全部门由 7 月晋升的 Mia Glaese 领导，她与部分一线安全研究员在向第三方评估人员开放内部系统访问权限等问题上存在分歧，并在夏季解雇 3 名研究人员事件中遭质疑。  
  IT之家·人工智能 · 2026-12-19 13:21

- [a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse](<https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/>)  
  Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI \(and he has his lis  
  TechCrunch · 2026-12-19 07:43

- [本周 AI：责任负担日益加重](<https://www.oreilly.com/radar/this-week-in-ai-the-growing-burden-of-responsibility/>)  
  O'Reilly 年终一期回顾了 AI 能力与安全措施之间的落差：Anthropic 将下一代前沿模型训练推迟至 1 月，Future of Life Institute 的 AI Safety Index 中 11 家公司无一高于 C。  
  O'Reilly Radar（热点 RSS） · 2026-12-19 01:53

- [CGI同意以10亿美元收购Aubay](<https://www.itjuzi.com/merger/14698>)  
  Aubay是一家本土数字化 IT 服务商，面向银行、保险、能源、制造、通信等领域企业，提供业务与技术咨询、定制应用开发、系统测试、运维、网络安全、AI 落地等全链路数字化转型服务，覆盖信息系统从设计到上线运维的完整周期。企业坚持定制化…  
  IT桔子 · 2026-12-18 11:49

- [Anthropic 宣布扩大 Claude 在 AI 研究上的防护限制](<https://www.anthropic.com/news/expanding-safeguards-ai-research>)  
  Anthropic 宣布扩大对 Claude 用于 AI 研究的安全防护：从下一个 Opus 模型开始，屏蔽所有规模下涉及预训练数据、tokenizer、模型架构、优化器和 scaling 的研究工作，并对已发布模型的训练方式做了调整，以减缓各新模型在 LLM 研发能力上的提升。被屏蔽的工作将自动回退到较早的 Claude 模型，API 开发者可选择启用；内部研究模型不受此限制。  
  Anthropic：Newsroom（网页） · 2026-12-18 00:00

- [Frontier labs aren’t opening up AI chatbots for user safety testing](<https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/>)  
  AI safety researchers say they can't determine if chatbots are safe for users' mental health without more access from fr  
  TechCrunch · 2026-12-17 23:21

- [Defendify获得800万美元B轮融资](<https://www.itjuzi.com/investevent/14710191>)  
  Defendify是一家一体化网络安全服务商，主打面向缺少专职安全团队的中小企业的托管安全方案。平台整合托管检测响应 MDR、员工安全培训、钓鱼演练、漏洞扫描、渗透测试三大类安全能力，依托美国本土 7×24 小时 SOC，结合 AI…  
  IT桔子 · 2026-12-17 18:26

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [Scoop: House Dems hit with early pressure for AI crackdown](<https://www.axios.com/2026/12/14/ai-democrats-congress-guardrails-ad-safety-freeze>)  
  An AI safety group is going straight to the home districts of powerful incoming House Democrats with ads urging them…  
  Axios · 2026-12-14 18:00

- [The left wants AI to reshape America's national security agenda](<https://www.axios.com/2026/12/13/progressives-ai-arms-race-china-warren>)  
  Progressives helped erode Washington's bipartisan consensus on military intervention, support for Israel and free tra…  
  Axios · 2026-12-13 21:20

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
