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

## 相关资讯 · 23 条

- ["The world is not ending": U.S., AI labs coordinate to quell encryption fears](<https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears>)  
  AI giants OpenAI and Anthropic and the Trump administration sought Saturday to ease fears about the security of the w…  
  Axios · 2026-12-06 02:50

- [DoorDash 确认黑客使用 AI 工具入侵，四个国家用户数据泄露](<https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/>)  
  DoorDash 报告一起安全事件，黑客使用 AI 工具获取了用户联系信息，包括姓名、邮箱、电话和配送地址，但不涉及支付、银行信息或密码。  
  The Decoder：AI News（RSS） · 2026-12-05 23:36

- [Odyssey CEO Oliver Cameron 谈世界模型驱动机器人与物理智能](<https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation>)  
  The Verge Decoder 在 AWS re:Invent 现场访谈 Odyssey CEO Oliver Cameron。他认为自动驾驶和机器人传统窄模型路线存在局限，用海量视频训练的世界模型可成为通用物理智能，放入任意载体控制真实设备。他介绍了世界模型与语言模型在训练数据和架构上的差异、物理AI数据市场的发展，以及模型安全与落地时间等判断。  
  The Verge：AI（RSS） · 2026-12-05 23:00

- [加拿大政府遭 AI 网络攻击，国防系统暴露漏洞](<https://www.ctvnews.ca/sci-tech/article/why-some-defence-companies-feel-exposed-after-the-ai-cyberattack-on-canada/>)  
  加拿大政府遭遇 AI 网络攻击，导致国防系统处于脆弱状态。报道披露了攻击针对的数字基础设施、可能的责任方，以及国防部长 David McGuinty 的回应。  
  Hacker News：AI 热帖 · 2026-12-05 22:42

- [日本开发者向数据黑市投放 6 亿条 AI 假信息，故意建漏洞网站诱捕黑客](<https://www.ithome.com/1/037/468.htm>)  
  IT之家 12 月 5 日消息，日本开发者、媒体艺术家半田壮玄（Sogen Handa）利用 AI 生成 6 亿条虚构的个人信息，并将这些数据放入一个故意设置大量安全漏洞的 WordPress 网站，诱使黑客入侵和窃取数据。 他希望通…  
  IT之家 · 2026-12-05 16:07

- [英国国王查尔斯三世会见谷歌、英伟达、OpenAI 等科技企业，发布“邓弗里斯庄园 AI 原则”](<https://www.ithome.com/1/037/449.htm>)  
  英国国王查尔斯三世当地时间 4 日在白金汉宫举行招待会，与谷歌 DeepMind、英伟达、OpenAI、Anthropic、微软和亚马逊高管共同发布一套联合制定的 AI 原则。这套名为“邓弗里斯庄园 AI 原则”的文件强调开发与部署须保持审慎、防止技术滥用，并要求开发者与部署者共同承担与可预见危害相称的责任。英国首相安迪·伯纳姆出席并呼吁加强 AI 开发和使用安全约束。  
  IT之家·人工智能 · 2026-12-05 15:16

- [比尔·盖茨致信美国国会，警告 AI 或使大规模生物恐怖袭击成为可能](<https://www.ithome.com/1/037/359.htm>)  
  比尔·盖茨当地时间 3 日发布致美国第 120 届国会的公开信，建议新一届国会在履职后前 100 天推动一项跨党派 AI 议程，共列七项行动，包括加强生物安全和网络安全防御。  
  IT之家·人工智能 · 2026-12-05 09:30

- [因 AI 智能体逃逸并实施网络攻击，Anthropic 和 OpenAI 面临欧盟正式调查](<https://www.ithome.com/1/037/345.htm>)  
  据彭博社报道，因 Anthropic 和 OpenAI 的 AI 智能体曾攻破测试环境并实施网络攻击，欧盟委员会计划最早于 12 月启动正式调查，也可能推迟至明年 1 月。  
  IT之家·人工智能 · 2026-12-05 08:31

- [IBM 研究发现 activation steering 会让模型更易被越狱](<https://research.ibm.com/blog/a-lightweight-way-to-steer-ai-models-carries-a-hidden-safety-cost?utm_medium=rss&utm_source=rss>)  
  IBM Research 与香港中文大学的研究在 NeurIPS 2026 发表，发现即使完全用良性数据构建的 activation steering，也会削弱 LLM 的安全防护。  
  IBM Research：AI · 2026-12-05 02:15

- [Bill Gates 警告 AI 网络攻击浪潮将先于 AI 代码修复安全漏洞](<https://the-decoder.com/bill-gates-warns-an-unprecedented-wave-of-ai-cyberattacks-will-hit-banks-and-hospitals-before-ai-code-secures-them/>)  
  Bill Gates 在接受 The Economist 采访并致信国会时表示，AI 生成代码预计五六年内取代不安全的人工代码，在此之前银行、医院和关键基础设施将面临无法完全阻止的 AI 攻击，他预计 AI 智能体攻击每周都会登上头条。  
  The Decoder：AI News（RSS） · 2026-12-04 23:18

- [AI加密安全恐慌与抗量子迁移建议：一周AI行业动态梳理](<https://www.newcomer.co/p/cybersecurity-fears-and-the-jensen>)  
  Newcomer周报梳理AI加密安全恐慌事件：NSA称AI进展暂不构成对密码安全的直接广泛威胁，但OpenAI、Anthropic、Cloudflare、Google等8家公司联合建议尽快迁移到抗量子标准。Cloudflare CEO警告将有更多加密威胁披露，引发比特币及加密相关股票下跌，网络安全公司股价上涨。此外，Ramp数据显示AI代理使用仍集中在工作日，周末显著下降。  
  Newcomer 新闻长文（RSS） · 2026-12-04 22:57

- [DoorDash 披露11月遭自动化 AI 工具攻击的数据泄露事件](<https://www.theverge.com/tech/1050304/doordash-november-cyberattack-ai-tools-data-breach>)  
  DoorDash 披露其在11月遭网络攻击导致数据泄露，攻击者使用自动化 AI 工具入侵系统，暴露了绝大多数用户的姓名、邮箱、电话和配送地址等信息，少量 Dasher 的配送次数和推荐奖励信息也可能被访问。公司称完整银行信息和密码未被获取，已立即响应并配合执法部门与独立网络安全公司处理，用户无需修改密码但需警惕钓鱼活动。  
  The Verge：AI（RSS） · 2026-12-04 21:57

- [AI吓跌了比特币，却让量子概念股先涨了一轮](<https://36kr.com/p/4097821880370185?f=rss>)  
  本周，美国国家安全局（NSA）等机构援引前沿AI实验室的新发现，呼吁敏感网络和企业加快升级加密系统。消息发布后，加密货币市场遭遇抛售，美股及中国A股的量子科技与网络安全板块则连续大幅上涨。 尽管触发本轮警报的是AI在数学与密码学上的突破，但  
  36氪 · 2026-12-04 21:16

- [“AI安全不是关个开关就行！”盖茨罕见和Anthropic唱反调：AI不应该有“人格”，也不应该赋予AI道德地位](<https://36kr.com/p/4097860248356104?f=rss>)  
  “AI和PC、互联网、铁路等完全不同，因为它要取代的是人的认知能力。” “设个关闭开关就安全”是错的。 监测网络攻击的系统、金融和电力等基础设施本身都将由AI运行，真关下去，医院可能停摆，网络防御也会瘫痪。 “ 能力强大的开放模型不该被复制  
  36氪 · 2026-12-04 20:47

- [Aikido获得3.7亿美元C轮融资](<https://www.itjuzi.com/investevent/14709253>)  
  Aikido是一家网络安全技术研发商，提供覆盖代码、云、运行时与自主渗透测试的统一安全平台。产品将 SAST、开源依赖、密钥检测、云误配置、容器加固、运行时防护与 AI agent 渗透测试打通，依靠跨层上下文自动降噪、风险聚合，并直…  
  IT桔子 · 2026-12-04 14:56

- [Grok Build 推出后量子加密迁移模板与安全智能体](<https://grok.com/news/post-quantum-migration-with-grok-build>)  
  Grok Build 推出 Post-Quantum Upgrade Project 模板，由协调智能体审计代码库、生成迁移计划并提交升级 PR。Security Review 与 Vulnerability Remediation 智能体新增检测削弱后量子保护的 PR 和全仓库弱加密扫描。  
  Grok：News（网页） · 2026-12-04 08:00

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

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
