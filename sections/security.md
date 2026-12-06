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

- [【数智周报】DeepSeek开源华为昇腾平台生产级推理代码；OceanBase首轮融资超40亿元，估值超240亿元；Anthropic因AI安全推迟下一代模型训练](<https://www.tmtpost.com/8230067.html>)  
  （11月30日-12月5日）DeepSeek发布AI风险管理政策；鸿蒙生态设备规模已破14.8亿；DeepSeek单款模型达100万亿Token创历史新高；ChatGPT付费用户规模突破1亿；谷歌170亿美元加码数据中心；智元完成最新…  
  钛媒体 · 2026-12-06 15:30

- [Edge AI Daily 早报（12月6日）](<https://www.tmtpost.com/8230339.html>)  
  前沿AI竞争从用户入口争夺转向收入质量与安全治理的双重验证。英伟达因出口管制与财务报告内控重大缺陷延期提交10-Q，黄仁勋主导年审50至100家投资与并购标的；特朗普一边推动1.5万亿美元防务预算押注AI芯片及国内供应链，一边对英伟达…  
  钛媒体 · 2026-12-06 09:47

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

- [英国 AI Security Institute 报告：头部 AI 模型推理愈发难以监控](<https://the-decoder.com/leading-ai-models-are-becoming-increasingly-difficult-to-monitor/>)  
  英国 AI Security Institute 发布报告，警告部分最强模型现在可以在不展示推理过程的情况下解决高难度问题，削弱了用一个模型监控另一个模型可疑行为的安全机制。报告指出随着 AI 智能体承担更长、更复杂的任务，开发者仍无法保证其按预期行动，METR 的一次评估和 AISI 自身测试中的一起事件都印证了这一点。  
  The Decoder：AI News（RSS） · 2026-12-03 22:15

- [Perplexity 披露击退自主 AI 黑客窃取模型 token 的攻击复盘](<https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/>)  
  Perplexity 于周三发布复盘称，11 月第一周成功抵御了一场 AI 驱动的网络攻击，攻击者先窃取凭据，再通过提权尝试试图劫持其 Amazon Bedrock 账户。由于攻击的命令控制服务器暴露在公网，Perplexity 获得了对整个攻击活动的详尽视图。攻击使用开源 harness Cairn，至少还有两家公司被以类似方式攻击，目标都是可访问前沿模型的账户。  
  TechCrunch：AI（RSS） · 2026-12-03 03:29

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

- [Tessl 工程师 Paul Duvall 阐述智能体不应自动继承生产部署凭证的信任架构](<https://tessl.io/blog/an-agent-that-can-write-a-production-fix-should-not-automatically-inherit-the-credentials-to-deploy-it>)  
  Tessl 博客发布 Paul Duvall 的文章，主张能写生产修复代码的智能体不应自动继承部署凭证，提出将提议变更的能力与发布变更的权限分离。核心做法包括把人类判断前置到实现之前确认意图与验收标准、用变异测试和独立校验让测试获得可信证据、限制智能体环境中的生产密钥与常驻权限、由受保护的流水线用短时效联合身份控制部署，并在独立安全边界内监控绕过正常路径的变更。  
  Tessl：产品与工程博客 · 2026-12-03 00:00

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
