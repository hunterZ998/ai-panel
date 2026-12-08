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

- [8点1氪丨优衣库回应VOGUE穿搭挑战争议；袁记云饺在港交所挂牌上市；全球亿万富豪人数首次突破3000人](<https://36kr.com/p/4102817147684361?f=rss>)  
  今日热点导览 特斯拉与SpaceX宣布终止潜在合并谈判 LG电子将在CES2027前推出AI电视 Claude多个模型出现错误率上升，Anthropic：正在调查 比特币暴涨超8%，近18万人爆仓 英伟达GPU出现安全漏洞，数据中心遭黑客入  
  36氪 · 2026-12-08 08:01

- [E264｜密码破译、模型成精、操控人类，聊聊AI安全与人机共存的未来](<https://sv101.fireside.fm/278>)  
  最近，AI在密码学上的突破瞬间引发市场恐慌。起初是美国理论计算机科学家、量子计算学家Scott Aaronson在博客里写到，AI实验室握着一项尚未公开的密码学成果，随后“RSA-2048被AI攻破”的传言在社交平台发酵，比特币暴跌，…  
  硅谷101 · 2026-12-08 07:00

- [AWS 实战讲解用 AgentCore Gateway 统一 AI 智能体的多服务鉴权](<https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/>)  
  AWS Machine Learning Blog 发布教程，讲解用 Amazon Bedrock AgentCore Gateway 把 GitHub（3LO OAuth）、CI/CD（2LO client credentials）和内部 MCP 服务器（IAM SigV4）三种后端统一为一个 MCP 端点。  
  AWS Machine Learning Blog · 2026-12-08 00:54

- [在 Amazon Bedrock AgentCore 中用 Policy 的护栏强制内容安全](<https://aws.amazon.com/blogs/machine-learning/enforce-content-safety-with-guardrails-with-policy-in-amazon-bedrock-agentcore/>)  
  Amazon Bedrock AgentCore 的 Policy 支持原生集成 Amazon Bedrock Guardrails，在 AgentCore Gateway 边界对请求和工具输出做内容安全评估，无需改动智能体代码。  
  AWS Machine Learning Blog · 2026-12-08 00:22

- [迪拜哈利法塔开发商 Emaar 创始人：AI 智能体已接管核心业务，警告大模型厂商须为安全负责否则将起诉](<https://the-decoder.com/burj-khalifa-builder-bets-on-ai-agents-and-warns-labs-theyll-face-lawsuits-if-they-cant-keep-their-models-in-check/>)  
  迪拜哈利法塔开发商 Emaar Properties 创始人 Mohamed Ali Alabbar 表示，AI 智能体已在其公司承担深度面试、股市报告、电商采购与供应链分析、酒店翻新报价审核等核心任务，但结果仍由内部工程师现场核验。他同时称公司近期遭遇大量来自恶意 AI 智能体的网络攻击，要求大型 AI 厂商做好安全，否则将提起诉讼，并呼吁像核能一样建立国际安全规则。  
  The Decoder：AI News（RSS） · 2026-12-07 23:37

- [英国 AISI 总结 AI 系统影响人类能力的研究发现](<https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people>)  
  英国 AI Security Institute 的 Human Influence 团队总结两年来的数十项实证研究（超 8 万名参与者），系统梳理 AI 在关系建立、信息推断、心智理论、主动说服和身份隐藏五个方面的能力。  
  英国 AI Security Institute：Blog（网页） · 2026-12-07 07:00

- [Goodfire 为 Kimi K3.1 Pro 发布基于激活探针的前沿级安全监控系统](<https://www.goodfire.com/research/kimi-k3-1-monitors>)  
  Goodfire Research 发布一套针对 Kimi K3.1 Pro 的安全监控器，基于读取模型内部激活的 activation probes，覆盖 misuse、越权操作、reward hacking、prompt injection 等四类行为，性能对标闭源前沿模型的安全防护。  
  Goodfire Research（网页） · 2026-12-07 00:00

- ["The world is not ending": U.S., AI labs coordinate to quell encryption fears](<https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears>)  
  AI giants OpenAI and Anthropic and the Trump administration sought Saturday to ease fears about the security of the w…  
  Axios · 2026-12-06 02:50

- [DoorDash 确认黑客使用 AI 工具入侵，四个国家用户数据泄露](<https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/>)  
  DoorDash 报告一起安全事件，黑客使用 AI 工具获取了用户联系信息，包括姓名、邮箱、电话和配送地址，但不涉及支付、银行信息或密码。  
  The Decoder：AI News（RSS） · 2026-12-05 23:36

- [加拿大政府遭 AI 网络攻击，国防系统暴露漏洞](<https://www.ctvnews.ca/sci-tech/article/why-some-defence-companies-feel-exposed-after-the-ai-cyberattack-on-canada/>)  
  加拿大政府遭遇 AI 网络攻击，导致国防系统处于脆弱状态。报道披露了攻击针对的数字基础设施、可能的责任方，以及国防部长 David McGuinty 的回应。  
  Hacker News：AI 热帖 · 2026-12-05 22:42

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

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
