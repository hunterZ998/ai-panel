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

- [超50家支付机构银企直连端口遭AI黑客入侵，有企业数百万元资金被盗划](<https://www.163.com/dy/article/LF6HIL2S055040N3.html>)  
  网易科技频道 · 网易号 · 2026-12-27 22:06

- [圣诞假期黑客借 AI 发起大规模网络攻击，英国网安团队不堪重负](<https://www.ithome.com/1/048/215.htm>)  
  IT之家 12 月 27 日消息，据英国《星期日泰晤士报》报道，在新一代人工智能工具的助推下，黑客正趁圣诞假期对企业发起大规模网络攻击，英国约 14.3 万名网络安全专业人员面临严峻考验。 随着勒索软件攻击数量创下新高， 英国部分获得…  
  IT之家 · 2026-12-27 18:24

- [新加坡警方确认近期多起数据泄露事件涉 AI 攻击工具，已锁定部分相关人员身份](<https://www.ithome.com/1/048/187.htm>)  
  IT之家 12 月 27 日消息，据新加坡亚洲新闻台（CNA）当地时间 12 月 27 日报道，新加坡警察部队（SPF）与新加坡网络安全局（CSA）今日发布联合公告称， 近期波及新加坡多家机构的数据泄露事件涉及人工智能（AI）辅助工具…  
  IT之家 · 2026-12-27 16:28

- [Sam Altman proposes a new federal agency, says AI safety ‘requires the attention of the federal government’](<https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/>)  
  "Models are now smarter than people in some important ways," Altman wrote in a post on X.  
  TechCrunch · 2026-12-24 06:19

- [Palo Alto Networks to acquire Terra Security to tackle AI security threats](<https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/>)  
  Palo Alto Networks said the purchase will help organizations patch security flaws before AI attackers can exploit them.  
  TechCrunch · 2026-12-24 02:12

- [Scoop: New AI breakthroughs cut encryption's survival clock](<https://www.axios.com/2026/12/23/ai-encryption-survival-clock>)  
  Major security leaders are quietly preparing for the possibility that they have less than six months to move away fro…  
  Axios · 2026-12-23 18:20

- [Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it](<https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/>)  
  In an essay on his personal blog on Sunday, Satya Nadella admonished the AI labs, not just for creating this situation,  
  TechCrunch · 2026-12-22 05:55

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
