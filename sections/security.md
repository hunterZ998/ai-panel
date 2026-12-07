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

- [英国首相伯纳姆设立 AI 内阁委员会并呼吁全球共同管控风险](<https://www.ithome.com/1/034/943.htm>)  
  英国首相伯纳姆于 11 月 30 日宣布设立由其本人担任主席的 AI 内阁委员会，旨在把握 AI 机遇并管控风险。他表示前沿 AI 发展速度远超预期，若模型实现无人类参与的自我改进，人类可能难以理解和控制，呼吁各国尽快共同行动确保人类始终掌控 AI 系统，并要求 AI 企业保持透明，英国 AI 安全研究所可提供独立评估支持。  
  IT之家·人工智能 · 2026-12-01 12:35

- [加拿大政府数字网络遭入侵，黑客或借助 AI 工具实施攻击](<https://www.ithome.com/1/034/839.htm>)  
  据路透社报道，加拿大政府首席信息官办公室 11 月 30 日披露，近几周政府数字网络遭黑客未经授权访问，有关行为或借助了 AI 工具，部分对外开放网页可能暂时关闭以部署安全补丁。加拿大网络安全中心警告，攻击者愈发使用自动化和 AI 工具串联攻击流程、加快利用已知漏洞，留给组织响应的时间因此减少。  
  IT之家·人工智能 · 2026-12-01 10:51

- [College Board 称 SAT 考生数据遭 AI 工具协助泄露](<https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach>)  
  College Board 通报一起数据泄露事件，暴露了与 SAT 和 Advanced Placement 相关的学生及专业人士的姓名和邮箱，攻击者可能使用了“复杂的 AI 工具”。  
  The Verge：AI（RSS） · 2026-12-01 04:32

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [Browser Use Cloud 安全事件复盘：内部监控工具遭 AI 攻击代理入侵](<https://browser-use.com/posts/security-incident-nov-2026>)  
  Browser Use 官方披露 11 月 26-27 日 Cloud 平台安全事件：攻击者利用 metrics MCP 服务器认证库漏洞绕过验证，进入内部监控工具列出实时浏览器会话并连接控制其中部分。  
  Browser Use · 2026-11-30 08:00

- [AISI 技术入门：AI 如何被用来研发下一代 AI](<https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai>)  
  英国 AI Security Institute 发布技术入门，讲解 AI 研发自动化的机制、进展与风险。文中引用其测试显示 GPT-5.5 用不到 11 分钟、成本 $1.73 完成人类专家需 12 小时的网络任务；Anthropic 报告 AI 主导 26% 的研发工作，OpenAI 中位研究员 10 月在 AI 智能体上花费 $2,400。  
  英国 AI Security Institute：Blog（网页） · 2026-11-30 07:00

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
