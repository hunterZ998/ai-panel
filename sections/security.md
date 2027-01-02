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

- [纽约州AI安全新法生效：重大安全事件72小时内必须上报州政府](<https://www.163.com/dy/article/LFKETB6U0511B8LM.html>)  
  网易科技频道 · 网易号 · 2027-01-02 07:49

- [纽约州 AI 安全新法生效：重大安全事件 72 小时内必须上报州政府](<https://www.ithome.com/1/050/853.htm>)  
  IT之家 1 月 2 日消息，据路透社报道，当地时间 1 月 1 日，美国纽约州州长凯茜 · 霍楚尔宣布，在纽约州开展业务的前沿 AI 开发商一旦发生重大安全事件， 必须在 72 小时内上报州政府主管部门 。发布全新模型或对现有模型作…  
  IT之家 · 2027-01-02 07:40

- [AI 辅助攻击 4 个月增 91 倍：网安团队满负荷，超六成从业者称缺人](<https://www.ithome.com/1/050/840.htm>)  
  IT之家 1 月 1 日消息，据 CBS News 于 2026 年 12 月 31 日报道，AI 辅助的网络攻击激增，使网络安全事件响应团队长期处于满负荷状态，部分公司已开始拒接新的委托。 据该媒体报道，网络安全公司 Counter…  
  IT之家 · 2027-01-01 23:15

- [阿莫迪防住了黑客，用户却在防着阿莫迪](<https://36kr.com/p/4135678566933252?f=rss>)  
  阿莫迪防住了黑客，用户却在琢磨怎么防住阿莫迪。 在谷歌披露旗下两款Gemini 4大模型的代码被黑客窃取后，Anthropic CEO阿莫迪在X上证实，公司成功抵御了本周的黑客攻击。 他还表示，新的一年，Anthropic将把安全列为首要任  
  36氪 · 2026-12-31 17:46

- [0security](<https://www.producthunt.com/products/0security>)  
  Open source AI agents that find and fix security holes  
  Product Hunt · English · 2026-12-31 01:01

- [We dug, we pestered, we published: our favorite scoops of 2026](<https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/>)  
  Below is a list of some of our favorites that covered cybersecurity and defense, AI, EVs and autonomous vehicles, ventur  
  TechCrunch · 2026-12-30 07:23

- [AI’s gift to workers in 2027 could be more security holes to patch](<https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/>)  
  AI hasn't brought a job apocalypse yet, but it's squeezing junior programmers while creating construction work and, pote  
  TechCrunch · 2026-12-29 06:30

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

[返回面板](../README.md) · 第 1 / 1 页
