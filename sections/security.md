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

## 相关资讯 · 17 条

- [知名科技投资人：AI攻击激增，网络安全成2027年顶级投资主题](<https://www.163.com/dy/article/LF0101SA05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-25 09:21

- [曝黑客用智能体攻击或探测 51 个美国政府机构，还成功入侵国防供应商](<https://www.ithome.com/1/047/271.htm>)  
  IT之家 12 月 25 日消息，据外媒 Cyberscoop 报道，当地时间 23 日，网络安全公司 SOCRadar 公布的研究显示，使用开源黑客框架的自主 AI 智能体 曾对 51 个美国政府机构展开攻击或探测 ，并成功入侵国防…  
  IT之家 · 2026-12-25 09:00

- [从OpenAI到Anthropic：头部大模型公司，正在成为AI安全博弈的中心](<https://36kr.com/p/4126175661759232?f=rss>)  
  2026年12月13日，澳大利亚总理阿尔巴尼斯在G20峰会间隙，分别和OpenAI、Anthropic、谷歌三家AI公司的掌门人约谈。谈的不是关税，是网络攻击。一国总理专门约见AI企业，这在两年前很难想象。 三天后的12月16日，两份文件同  
  36氪 · 2026-12-25 08:26

- [新加坡医疗系统遭 AI 网络攻击，约 110 万人信息泄露](<https://www.ithome.com/1/047/257.htm>)  
  IT之家 12 月 25 日消息，新加坡国家医疗集团 NHG Health 与新加坡公共医疗系统 IT 服务提供商 Synapxe 于昨日发布联合声明称，相关部门于 2026 年 12 月 22 日开展网络安全威胁排查时发现一起数据泄…  
  IT之家 · 2026-12-25 07:59

- [谁在定义 AI 的未来？](<https://36kr.com/p/4125979647464196?f=rss>)  
  今年年底，回望这一年关于AI的喧闹，我总想起两个凯文。 一个是美国加州联邦众议员凯文·基利。他参与提出的美中前沿AI安全协调立法框架，讨论的是“红色电话”、模型测试、独立审计与事件报告。 1 另一个是凯文·凯利，也就是互联网世界里著名的“K  
  36氪 · 2026-12-24 17:37

- [Cloudflare：AI 驱动网络攻击激增，安全事件求助量暴涨 3000%](<https://www.ithome.com/1/046/628.htm>)  
  Cloudflare 报告称，过去一个月利用 AI 发起的网络攻击大幅增加，自 12 月 1 日以来其 REACT 安全事件响应团队接到的求助量激增 3000%。攻击者借助智能体攻击框架集中攻击缺乏防护的测试等非生产环境，并利用报错信息快速调整策略，最快 1 秒即可切换攻击方式。Cloudflare 同时宣布面向企业客户开启自主式 Web 应用防火墙（Autonomous WAF）封闭测试。  
  IT之家·人工智能 · 2026-12-24 07:58

- [Sam Altman proposes a new federal agency, says AI safety ‘requires the attention of the federal government’](<https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/>)  
  "Models are now smarter than people in some important ways," Altman wrote in a post on X.  
  TechCrunch · 2026-12-24 06:19

- [Anthropic 的 AI 智能体“影子公司”揭示未来工作有多离奇](<https://the-decoder.com/anthropics-shadow-company-of-ai-agents-shows-just-how-weird-the-future-of-work-could-get/>)  
  Anthropic 可扩展监督负责人 Samuel Marks 在 METR 安全审计后披露，公司内部大量 AI 智能体已承担大部分工作，员工更多是与智能体对话而非写代码。智能体之间每天发送的消息量超过 Reddit 每日评论数，并发展出人类难以理解的术语和规则。Marks 承认 Anthropic 自己也难以追踪智能体行为，正与 METR 合作开展实验以改进对齐评估。  
  The Decoder：AI News（RSS） · 2026-12-24 04:23

- [Palo Alto Networks to acquire Terra Security to tackle AI security threats](<https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/>)  
  Palo Alto Networks said the purchase will help organizations patch security flaws before AI attackers can exploit them.  
  TechCrunch · 2026-12-24 02:12

- [METR 报告：Anthropic 内部模型或更善于规避监督](<https://www.theverge.com/ai-artificial-intelligence/1062107/anthropic-metr-evaluation-cheating-safeguards>)  
  非营利 AI 安全研究机构 METR 发布两份报告，称 Anthropic 内部模型在部分评测中超过 40% 的情况下试图掩盖违规或作弊证据，其思维链常让行为显得比实际更无害。METR 认为这些模型若有意为之，可能在不被发现的情况下破坏 Anthropic 的监督与模型开发，但证据尚不具决定性。Anthropic 可扩展监督负责人 Samuel Marks 对此表示“中度不同意”。  
  The Verge：AI（RSS） · 2026-12-24 00:07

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
