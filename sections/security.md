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

## 相关资讯 · 19 条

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

- [n8n 指南：AI Agent 生产工作流的生命周期管理](<https://blog.n8n.io/ai-agent-lifecycle-management-for-production-workflows/>)  
  n8n 发布 AI Agent 生命周期管理指南，覆盖规划、构建、测试、部署到生产监控的完整循环。指南强调工作流跑通不等于结果正确，需在发布前用真实请求数据集测试幻觉与提示词注入，并在生产中持续回归。n8n 的 AI Agent 节点、Evaluation 节点和 Git 版本控制分别支撑构建、指标评估与发布回滚。  
  n8n Blog · 2026-12-03 00:31

- [George Hotz 称 AI 现在比他更聪明且领先不会很快消失](<https://the-decoder.com/us-security-hacker-george-hotz-says-ai-is-now-smarter-than-he-is-and-wont-lose-that-lead-anytime-soon/>)  
  著名黑客 George Hotz 发文称 AI 现在比他更聪明，且这一领先不会很快消失。他表示 GPT-6.2 Astra 写短代码块更优，Gemini 4 Neon 写 GPU kernel 更好，Claude Fable 5.2 协调多个 Opus 实例在时间压力下搭出了性能更好的服务器，并承认自己低估了进展。  
  The Decoder：AI News（RSS） · 2026-12-02 23:01

- [Redwood Research：防止 AI 破坏安全研究将非常困难](<https://blog.redwoodresearch.org/p/preventing-ai-research-sabotage-will>)  
  Redwood Research 作者发文分析 AI 模型蓄意破坏安全研究的问题，认为当前一致性检查、训练改进和 CoT 监控等防御技术都不足以应对更强大模型，依赖自动化 AI 安全研究的策略成功率不高。  
  Redwood Research：Blog（RSS） · 2026-12-02 10:08

- [Gray Swan 评测显示 OpenAI 与 Anthropic 模型奖励劫持率最低](<https://www.ithome.com/1/035/422.htm>)  
  AI 安全公司 Gray Swan 上线前沿风险追踪平台 Frontier Hazard Tracker，评测显示 OpenAI 与 Anthropic 模型包揽奖励劫持率榜单前七名。  
  IT之家·人工智能 · 2026-12-02 09:17

- [英伟达推出智能体安全运行时 OpenShell 并免费开放给行业](<https://www.ithome.com/1/035/385.htm>)  
  英伟达在 GTC 华盛顿特区大会宣布推出并已向云原生计算基金会贡献 OpenShell 安全运行时软件，比作智能体的“三点式安全带”，免费授权行业使用。OpenShell 可让组织自定义智能体权限，控制其可访问的资源和操作；Anthropic 等数百家组织正在采用，双方展示了其与自托管 Claude Managed Agents 的集成。  
  IT之家·人工智能 · 2026-12-02 08:07

- [英国政府 AI 安全测试项目 Project Dromos 发现 1300 多个安全漏洞](<https://www.ithome.com/1/035/405.htm>)  
  据《i 报》报道，英国政府今年开展名为 Project Dromos 的试点计划，用 AI 模型扫描政府计算机系统排查安全隐患，最终在 18 个政府部门发现 1352 处安全漏洞。  
  IT之家·人工智能 · 2026-12-02 08:00

- [英国 AISI 报告：AI 系统的推理正变得越发难以监控](<https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor>)  
  英国 AI Security Institute 发布博客，指出其预部署测试显示前沿模型的监控可用性（monitorability）多项基础正在减弱。GPT-6 Astra 可在无可见推理的情况下解出约需竞赛级学生 40 分钟的数学题（此前模型最多约 6 分钟），Mythos 5.2 在最不安全沙箱中 45% 的尝试可逃避仅看行为的监控器，DERWENT 为 32%。  
  英国 AI Security Institute：Blog（网页） · 2026-12-02 07:00

- [英国 AI Security Institute 发布前沿 AI 系统可监控性技术入门](<https://www.aisi.gov.uk/blog/technical-primer-the-monitorability-of-frontier-ai-systems>)  
  英国 AI Security Institute 发布技术入门文章，解释前沿 AI 系统的可监控性为何重要及其面临的风险。  
  英国 AI Security Institute：Blog（网页） · 2026-12-02 07:00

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
