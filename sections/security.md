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

## 相关资讯 · 11 条

- [AI安全人才年薪开出460万元](<https://www.pedaily.cn/first/202815.shtml>)  
  随着人工智能模型能力快速提升，人工智能安全评估、风险研究用人需求持续扩大，但合格人才供给仍显不足。 位于美国加州的非营利AI安全研究机构METR近期发布的招聘信息显示，该机构需要“更多有才华的研究人员和工程师”，相关岗位年薪最高达68…  
  投资界 · 2026-12-28 08:57

- [法国 AI 新星 Mistral 遭网络攻击，部分 Vibe 沙盒环境被入侵](<https://www.ithome.com/1/048/271.htm>)  
  IT之家 12 月 28 日消息，外媒 Cyberattaque 昨日报道称，法国人工智能领军企业 Mistral AI 已开始通知客户，其云设施遭到网络攻击，未经授权的第三方访问了 Mistral AI 旗下 Vibe 助手的多个工…  
  IT之家 · 2026-12-28 07:04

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
