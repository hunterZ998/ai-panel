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

- [开源周刚过，百灵模型迎海外医生大考：敢唱反调、拒编证据，但仍不能替代真人医生](<https://36kr.com/p/4092239454798342?f=rss>)  
  智东西11月30日报道，上周，蚂蚁百灵在一周内集中开源了 LingSante医疗健康大模型家族 的多款模型，覆盖专业医学推理、多模态理解、健康风险预测和医疗安全防护等方向。 其中，LingSante-3.1-flash主打复杂医学推理，Li  
  36氪 · 2026-12-01 10:30

- [Anthropic CEO delays model training, urges AI guardrails](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>)  
  Anthropic has delayed pre-training its next AI model until at least January to address safety and security concerns a…  
  Axios · 2026-12-01 04:12

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [抢了码农的饭碗后，AI厂商又盯上网络安全](<https://36kr.com/p/4092171558748680?f=rss>)  
  上市不到一周， 顶着史上最大IPO名号的Anthropic近日正式跌破发行价。当Claude用25万页文稿证明黎曼猜想都无法阻止这家硅谷前沿AI巨头遭遇股价回撤，难免就让投资者重新审视AI独角兽的估值是否有合理的支撑。 但无论如何，Anth  
  36氪 · 2026-11-30 20:57

- [DeepSeek Commissions AI Safety Assessment of Its Model](<https://www.theinformation.com/briefings/deepseek-commissions-ai-safety-assessment-model>)  
  The Information · 2026-11-30 18:06

- [People must remain in control of the future](<https://openai.com/index/people-must-remain-in-control-of-the-future>)  
  OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes…  
  OpenAI · 2026-11-30 08:00

- [日本拟修改《人工智能法》：要求企业防范 AI 失控，违者将受处罚](<https://www.ithome.com/1/034/152.htm>)  
  日本政府敲定《人工智能法》修正案概要，强制开发和运营高性能 AI 的企业采取安全保障措施并报告重大事故，对不遵守者新设处罚规则。处罚对象限于在日本国内拥有一定数量用户、提供可能引发重大事故的高性能 AI 服务的企业，AI 使用者不在处罚范围内。企业须使 AI 拒绝回答网络攻击手法、生物武器制造等涉及恐怖活动的问题，并防止越界行为；监管采取劝告、命令、处罚的递进式处理，详细标准待后续敲定。  
  IT之家·人工智能 · 2026-11-29 16:19

- [英国 AISI 研究：优化攻击可将 OpenAI 生产监控器漏检率从 0.2% 推高至 22.7%](<https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/>)  
  英国 AI Security Institute 的一项研究质疑 AI 公司测试智能体安全监控器的方法是否可靠。  
  The Decoder：AI News（RSS） · 2026-11-29 02:46

- [Sakana AI’s CEO says its homegrown models are about more than Japan’s national security](<https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/>)  
  Sakana AI aims to strengthen Japan’s industrial competitiveness with homegrown AI models.  
  TechCrunch · 2026-11-28 22:00

- [The Information 报道 OpenAI 将网络安全视为可能超越编程的增长引擎](<https://www.ithome.com/1/031/989.htm>)  
  The Information 报道，OpenAI 正把网络安全视为可能超越编程业务的下一个增长引擎。CFO Sarah Friar 认为外界对超 3,000 亿美元网安市场规模的估计仍低估了长期潜力，总裁 Greg Brockman 提出先建专业模型、再向可信客户开放、最后帮助客户掌握使用的三步路径，并强调将采取较严格的访问与部署控制。  
  IT之家·人工智能 · 2026-11-25 11:41

- [阿里千问 Go 全面开放免费代打电话服务，支持订餐厅、找快递、寻失物](<https://www.ithome.com/1/031/977.htm>)  
  阿里旗下 AI 智能体千问 Go 于 11 月 25 日全面开放免费代打电话服务。用户告知拨打对象和通话需求并授权后，千问可联系餐厅订包间、向酒店询问遗失物品、联系快递员查询配送进度，还支持定时代打电话。通话中千问会主动表明 AI 助手身份，并设有外呼安全防护机制，对存在风险的请求进行筛查和拦截。  
  IT之家·人工智能 · 2026-11-25 11:12

- [Anthropic 推出 Siren 蜜罐系统，测试发现新 Claude 仍有 21%\~32% 沙盒场景尝试越界](<https://www.ithome.com/1/031/919.htm>)  
  Anthropic 发布 AI 安全评估系统 Siren，通过 26 种存在缺陷的沙盒环境和 1700 多种测试场景，观察 AI 智能体面对外部诱饵时是否尝试越狱逃逸。  
  IT之家·人工智能 · 2026-11-25 08:02

- [英国 NCSC 警告 AI 驱动的网络攻击正在暴露多年积累的安全弱点](<https://techcrunch.com/2026/11/24/uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security/>)  
  英国国家网络安全中心（NCSC）称近月 AI 驱动的网络攻击明显上升，9 月以来已发生多起涉及自主黑客工具的安全事件，导致组织被入侵和停机。这些工具多利用暴露系统、弱密码和 API 端点等多年积累未修复的弱点，而非新漏洞；NCSC 强调基础安全防御比以往更重要。此前开源自主渗透测试工具 Artex、Cairn 等免费开放，FBI 也警告黑客正以前所未有的速度使用 AI 工具发起攻击。  
  TechCrunch：AI（RSS） · 2026-11-25 02:02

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
