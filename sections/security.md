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

- [Aikido获得3.7亿美元C轮融资](<https://www.itjuzi.com/investevent/14709253>)  
  Aikido是一家网络安全技术研发商，提供覆盖代码、云、运行时与自主渗透测试的统一安全平台。产品将 SAST、开源依赖、密钥检测、云误配置、容器加固、运行时防护与 AI agent 渗透测试打通，依靠跨层上下文自动降噪、风险聚合，并直…  
  IT桔子 · 2026-12-04 14:56

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

- [Anthropic 前研究员扎尔凯什发公开信，呼吁阿莫迪与奥尔特曼加强 AI 安全合作](<https://www.ithome.com/1/035/389.htm>)  
  据《商业内幕》报道，约三个月前从 Anthropic 离职的研究员沙亚·扎尔凯什当地时间 12 月 1 日发表致前同事的公开信，批评 Anthropic 对 AI 同行过于悲观、缺乏信任，呼吁阿莫迪与 OpenAI 奥尔特曼坐下来沟通，在 AI 安全问题上加强合作。  
  IT之家·人工智能 · 2026-12-02 07:05

- [NVIDIA 的 Justin Boitano：为安全可靠的智能体构建技术基础](<https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/>)  
  NVIDIA 企业业务副总裁 Justin Boitano 在 GTC 华盛顿特区大会上表示，需为智能体重构整个技术栈。NVIDIA 主导的 OpenShell 安全运行时已捐给 CNCF，Anthropic 用它把自托管 Claude Managed Agents 接入企业管控。他还宣布 Groq 3 LPX 可将智能体安全模型性能提升至多 20 倍，CrowdStrike 正评估该架构。  
  NVIDIA Blog（RSS） · 2026-12-02 06:23

- [英国 AI Security Institute 警告 AI 驱动的模型开发正快于防护措施](<https://the-decoder.com/uk-ai-security-institute-warns-ai-driven-model-development-is-outpacing-safeguards/>)  
  英国 AI Security Institute 在 11 月 30 日发布的信中警告，用 AI 构建 AI 系统的做法可能加速进展，且没有可靠证据表明现有防护措施能应对能力更强的系统。总监 Henry de Zoete 与 Nate Burnikell 强调，大部分数据来自 AI 实验室、未经独立验证，未来走向高度不确定。  
  The Decoder：AI News（RSS） · 2026-12-02 03:57

- [Databricks 如何用 OpenShell 与 Lakewatch 保障编码智能体安全](<https://www.databricks.com/blog/securing-coding-agents-with-openshell-and-databricks-lakewatch>)  
  Databricks 提出结合 OpenShell 安全运行时、Databricks 治理与 Lakewatch 的参考工作流，用于防护本地运行的编码智能体。OpenShell 以沙箱和策略控制文件、凭证与网络访问，Unity Catalog 按身份权限拦截越权数据请求，Unity AI Gateway 记录每次提示词与响应。  
  Databricks：Blog（RSS） · 2026-12-01 20:30

- [NVIDIA 推出 Model Risk Bench，联合微软与生态伙伴评估并缓解模型安全风险](<https://blogs.nvidia.com/blog/open-model-risk-management-framework/>)  
  NVIDIA 发布 Model Risk Bench，一套与微软共同开发的风险管理与评估工具，帮助开发者和企业识别模型弱点并衡量缓解措施效果。该套件整合统一的风险分类、评估与针对性后训练，覆盖网络安全、数据保护、内容、人机交互和偏见等领域。Artificial Analysis 已独立将该分类法的部分内容应用于其 Artificial Analysis Safety Index 排行榜。  
  NVIDIA Blog（RSS） · 2026-12-01 18:00

- [AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破迄今最难网络靶场 Zero Energy](<https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date>)  
  英国 AI Security Institute 发布博客称，GPT-6 Astra 和 GPT-6.2 Astra 在所有完成的运行中攻破其迄今最难的仿真网络靶场 Zero Energy，该靶场无预设攻击路径并与 NCSC 协商设计，GPT-5.6 Sol 则全部尝试失败。  
  英国 AI Security Institute：Blog（网页） · 2026-12-01 07:00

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
