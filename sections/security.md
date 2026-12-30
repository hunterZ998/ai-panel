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

- [马斯克、奥尔特曼、阿莫迪等五大AI巨头掌门人明年2月赴美国国会，就AI安全](<https://www.163.com/dy/article/LFCN7UJP0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-30 07:41

- [谷歌两款 Gemini 4 模型部分代码失窃，消息称 FBI 已介入调查](<https://www.ithome.com/1/049/450.htm>)  
  IT之家 12 月 30 日消息，据彭博社今天（30 日）早间报道，谷歌披露，一名黑客攻入部署 Gemini 模型的云端测试环境，窃取了模型代码副本。 越来越多的不法分子盯上 AI 模型开发商，试图攻入内部系统，获取尚未发布的模型。当…  
  IT之家 · 2026-12-30 07:34

- [马斯克、奥尔特曼、阿莫迪等五大 AI 巨头掌门人明年 2 月赴美国国会，就 AI 安全问题作证](<https://www.ithome.com/1/049/449.htm>)  
  IT之家 12 月 30 日消息，据彭博社报道，OpenAI、Anthropic、Alphabet、Meta 和 SpaceX 五家科技与 AI 企业的 CEO，将在 2027 年 2 月 9 日出席美国众议院听证会， 就 AI 技术…  
  IT之家 · 2026-12-30 07:31

- [We dug, we pestered, we published: our favorite scoops of 2026](<https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/>)  
  Below is a list of some of our favorites that covered cybersecurity and defense, AI, EVs and autonomous vehicles, ventur  
  TechCrunch · 2026-12-30 07:23

- [Google System Breached by Hacker Who Stole AI Model Code](<https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code>)  
  Bloomberg · 2026-12-29 23:15

- [人类或将永久失业，Anthropic研究员Tao Lin放出最狠预言](<https://36kr.com/p/4133203218179844?f=rss>)  
  这次， 连「转行」这条最后的后路，都要被AI堵死了！ 最近，Anthropic一位负责Claude安全防护的研究员，亲口抛出了一个令人不寒而栗的预言： 如果不放慢AI的速度，未来三年，几乎所有人都将被工作岗位淘汰。 人们会先丢掉眼下的工作，  
  36氪 · 2026-12-29 19:49

- [AI’s gift to workers in 2027 could be more security holes to patch](<https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/>)  
  AI hasn't brought a job apocalypse yet, but it's squeezing junior programmers while creating construction work and, pote  
  TechCrunch · 2026-12-29 06:30

- [Sam Altman proposes a new federal agency, says AI safety ‘requires the attention of the federal government’](<https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/>)  
  "Models are now smarter than people in some important ways," Altman wrote in a post on X.  
  TechCrunch · 2026-12-24 06:19

- [Palo Alto Networks to acquire Terra Security to tackle AI security threats](<https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/>)  
  Palo Alto Networks said the purchase will help organizations patch security flaws before AI attackers can exploit them.  
  TechCrunch · 2026-12-24 02:12

- [Scoop: New AI breakthroughs cut encryption's survival clock](<https://www.axios.com/2026/12/23/ai-encryption-survival-clock>)  
  Major security leaders are quietly preparing for the possibility that they have less than six months to move away fro…  
  Axios · 2026-12-23 18:20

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
