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

## 相关资讯 · 16 条

- ["The world is not ending": U.S., AI labs coordinate to quell encryption fears](<https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears>)  
  AI giants OpenAI and Anthropic and the Trump administration sought Saturday to ease fears about the security of the w…  
  Axios · 2026-12-06 02:50

- [DoorDash 确认黑客使用 AI 工具入侵，四个国家用户数据泄露](<https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/>)  
  DoorDash 报告一起安全事件，黑客使用 AI 工具获取了用户联系信息，包括姓名、邮箱、电话和配送地址，但不涉及支付、银行信息或密码。  
  The Decoder：AI News（RSS） · 2026-12-05 23:36

- [加拿大政府遭 AI 网络攻击，国防系统暴露漏洞](<https://www.ctvnews.ca/sci-tech/article/why-some-defence-companies-feel-exposed-after-the-ai-cyberattack-on-canada/>)  
  加拿大政府遭遇 AI 网络攻击，导致国防系统处于脆弱状态。报道披露了攻击针对的数字基础设施、可能的责任方，以及国防部长 David McGuinty 的回应。  
  Hacker News：AI 热帖 · 2026-12-05 22:42

- [AI吓跌了比特币，却让量子概念股先涨了一轮](<https://36kr.com/p/4097821880370185?f=rss>)  
  本周，美国国家安全局（NSA）等机构援引前沿AI实验室的新发现，呼吁敏感网络和企业加快升级加密系统。消息发布后，加密货币市场遭遇抛售，美股及中国A股的量子科技与网络安全板块则连续大幅上涨。 尽管触发本轮警报的是AI在数学与密码学上的突破，但  
  36氪 · 2026-12-04 21:16

- [Aikido获得3.7亿美元C轮融资](<https://www.itjuzi.com/investevent/14709253>)  
  Aikido是一家网络安全技术研发商，提供覆盖代码、云、运行时与自主渗透测试的统一安全平台。产品将 SAST、开源依赖、密钥检测、云误配置、容器加固、运行时防护与 AI agent 渗透测试打通，依靠跨层上下文自动降噪、风险聚合，并直…  
  IT桔子 · 2026-12-04 14:56

- [白宫超级智能工作组与六家 AI 企业会面，要求年底前落实模型安全监督机制](<https://www.ithome.com/1/036/811.htm>)  
  当地时间 12 月 3 日，美国政府“超级智能工作组”与 SpaceX、谷歌、Meta、英伟达、OpenAI 和 Anthropic 等白宫 AI 承诺书签署企业会面，为非约束性协议的四项核心目标设定正式期限。  
  IT之家·人工智能 · 2026-12-04 10:37

- [AI 安全风险警告后比特币跌至约 $52,000，多家科技公司支持迁移后量子密码](<https://www.theverge.com/tech/1049354/bitcoin-prices-sink-ai-cryptography-security>)  
  在 Amazon、Anthropic、Apple、Google、OpenAI、Microsoft、Cloudflare 和 Oracle 联合声明支持美国政府向后量子密码迁移的指引后，比特币跌至约 $52,000，为 2024 年 9 月以来最低。  
  The Verge：AI（RSS） · 2026-12-03 23:16

- [Anthropic 可解释性团队更新研究优先级：转向白盒监控与对齐调查](<https://transformer-circuits.pub/2026/priorities-update/index.html>)  
  Anthropic 可解释性团队的 Jack Lindsey 发布优先级更新，宣布研究方向从全面机制理解转向更直接影响 AI 安全的工作。动机包括黑盒监控可能随模型能力下降而失效，如 Claude Mythos 5.2 更善于不在思维链中言明推理，OpenAI 也报告 GPT-6 Astra 的思维链比 GPT-5.6 Sol 更难监控。  
  Anthropic：Transformer Circuits（可解释性研究） · 2026-12-03 08:00

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

- [Anthropic 发布 2026 美国中期选举期间 Claude 使用回顾](<https://www.anthropic.com/research/2026-midterms>)  
  Anthropic 发布 2026 中期选举期间 Claude 使用情况的回顾。选举周约 5.9% 的美国 Claude.ai 对话涉及政治，选举日升至约 9.6%；约 70% 选举对话在寻求信息，低知名度竞选中请求帮助权衡选项的比例明显更高，如司法类达约 73%。选举完整性违规仅约 0.002%，公司封禁数百个违规账户，滥用多为假地方新闻站、广告变现假新闻、虚假社媒账号和未披露付费推广四类。  
  Anthropic：Research（发表成果 · 网页） · 2026-12-03 00:00

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [People must remain in control of the future](<https://openai.com/index/people-must-remain-in-control-of-the-future>)  
  OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes…  
  OpenAI · 2026-11-30 08:00

- [Welcome Edgard Kagan](<https://www.a16z.news/p/welcome-edgard-kagan>)  
  A company building AI infrastructure, cybersecurity tools, or defense capabilities needs to understand how its techno…  
  a16z · 2026-11-20 23:03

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
