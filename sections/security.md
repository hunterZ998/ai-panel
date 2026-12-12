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

## 相关资讯 · 34 条

- [图灵奖得主赫尔曼等超 75 名专家联名呼吁：喊话 Anthropic 和 OpenAI 向研究人员开放前沿 AI 模型](<https://www.ithome.com/1/040/900.htm>)  
  IT之家 12 月 12 日消息，由全球超过 75 名密码学研究人员联署的公开声明于昨日（12 月 11 日）发布， 呼吁 Anthropic 与 OpenAI 调整近期出台的限制措施 ，在严格防滥用保障下， 向密码学界开放最先进的…  
  IT之家 · 2026-12-12 14:07

- [Sex, drugs, and security clearances: The trouble with nationalizing AI](<https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/>)  
  U.S. officials are exploring “soft nationalization” of AI, but foreign citizenship, drug use, and unconventional lifesty  
  TechCrunch · 2026-12-12 00:05

- [Exclusive: AI "soft nationalization" hits U.S. security clearance snag](<https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance>)  
  Many of America's top AI researchers would face significant hurdles to obtaining the most sensitive level of U.S. sec…  
  Axios · 2026-12-11 18:42

- [Runlayer获得9000万美元B轮融资](<https://www.itjuzi.com/investevent/14709748>)  
  Runlayer提供全方位MCP安全解决方案，结合网关功能与威胁检测、可观测性、企业开发和详细权限管理。它分析每个MCP请求，监控所有智能体活动，支持定制AI自动化，并与Okta等身份提供商协作，将智能体权限与人类用户权限相匹配，为企…  
  IT桔子 · 2026-12-11 11:49

- [New updates to SynthID Detector](<https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/>)  
  Google updates SynthID Detector to check C2PA Content Credentials and launches the Verify AI API. See what's new.  
  Google AI · 2026-12-11 01:00

- [决策模型安全护栏实测：Gemini 领先，Jev 漏放近半攻击，Clef 成本翻倍](<https://latent.space/p/decision-models-security/>)  
  Latent Space 用 1,135 条合法与劫持工具调用，对比 Gemini、Jev、Clef 三种决策模型在 Agent 工具调用护栏上的表现。  
  Latent Space（RSS） · 2026-12-10 22:00

- [天使与AI：从儒家与托马斯主义视角看我们如何想象人工智能](<https://www.chinatalk.media/p/angels-and-ai>)  
  ChinaTalk征文大赛大奖作品，作者Iris Chen借托马斯·阿奎那的天使学与儒家传统，分析马斯克“召唤恶魔”、Altman“天上的魔法智能”等AI隐喻背后的中世纪宇宙观。文章指出天使无身体、瞬间完备地认知，恰似人们对AI的想象，而人类知识是推论性的；美国科技圈以神学语言谈论超级智能，中国则更关注当下现实与AI安全治理。  
  ChinaTalk（RSS） · 2026-12-10 19:02

- [音乐出版商补充诉状，指控 Anthropic CEO 阿莫迪亲自批准下载盗版书籍用于 AI 训练](<https://www.ithome.com/1/039/781.htm>)  
  Concord、UMPG 旗下多个部门及 ABKCO 提交第三次修订版诉状，指控 Anthropic CEO 阿莫迪“亲自决定”通过种子下载从 LibGen 获取盗版书籍，并称其与联合创始人本杰明·曼是非法下载数百万本书籍的主要参与者。诉状还称 Claude 因安全防护“存在根本性缺陷”而大规模输出受版权保护的歌词，出版商就此寻求直接侵权、协助侵权及 DMCA 相关救济。  
  IT之家·人工智能 · 2026-12-10 14:34

- [澳大利亚连遭网络攻击，总理呼吁全球共同应对AI助长威胁](<https://www.ithome.com/1/039/602.htm>)  
  澳大利亚多家知名企业接连遭网络攻击后，总理阿尔巴尼斯呼吁国际社会共同应对AI助长的网络威胁。最大食品杂货零售商伍尔沃思一周内两次被攻击，首次波及1400万名顾客，至今仍无法正常处理线上订单。阿尔巴尼斯称下周佛罗里达州G20峰会将讨论该问题，并强调不能让大型科技公司拥有凌驾于主权国家之上的权力。  
  IT之家·人工智能 · 2026-12-10 08:53

- [英国 AI Security Institute 发布首批三份前沿 AI 开发技术最佳实践草案](<https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices>)  
  英国 AI Security Institute（AISI）发布首批三份前沿 AI 开发技术最佳实践草案，覆盖高风险内部部署监控、AI R&amp;D 自动化透明度以及高风险活动的风险文档三方面。  
  英国 AI Security Institute：Blog（网页） · 2026-12-10 07:00

- [GitHub 安全漏洞赏金计划 12 周年：2026 年发放 96.7 万美元，单笔最高 10 万美元](<https://blog.github.com/security/2026-12-10-12-years-of-the-github-security-bug-bounty-program/>)  
  GitHub 安全漏洞赏金计划迎来 12 周年，2026 年（1 月 1 日至 11 月 30 日）已发放 96.7 万美元赏金，超过 2025 年全年的 75.6 万美元。Wiz 团队因报告 git push 流水线中的严重 RCE 漏洞（CVE-2026-3854）获得计划史上最高的 10 万美元单笔奖励。全年收到超 4100 份提交，同比增长 119%，部分源于 AI 辅助研究的兴起。  
  GitHub Blog · 2026-12-10 01:01

- [Google 发布 Workspace 智能助手 Minis，分个人版和团队版](<https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/>)  
  Google 周三宣布更新企业版 Gemini，推出可与用户协作的子智能体 Minis，风格类似 Meta 的 Muse 和 OpenAI 的 Dots。Minis 以用户既有凭据运行，拥有独立的邮箱和 Google Drive 账户，可在 Workspace 各应用中通过提示词委派任务，分个人版和团队版。  
  TechCrunch：AI（RSS） · 2026-12-09 22:30

- [Exclusive: The Trump administration is recruiting AI engineers to defend federal systems](<https://www.axios.com/2026/12/09/us-tech-force-ai-cybersecurity-engineers>)  
  The Trump administration is looking to hire cybersecurity software engineers who can use AI to protect critical feder…  
  Axios · 2026-12-09 18:00

- [SACR 分析：责任归属不清与安全检查流于表面，令企业修复速度落后 AI 攻击者数周](<https://the-decoder.com/unclear-ownership-and-superficial-security-checks-leave-companies-weeks-behind-ai-driven-attackers-sacr-finds/>)  
  SACR 分析指出，自主 AI 智能体已让漏洞发现变得唾手可得，但企业修复仍落后数周。报告将差距归因于责任归属不清、安全检查给企业带来虚假的安全感，以及安全市场碎片化。该分析由前美国海军陆战队情报分析师 Sean Sosnowski 为 SACR 撰写。  
  The Decoder：AI News（RSS） · 2026-12-09 17:49

- [微软五点计划呼吁监管前沿 AI 实验室，称智能体已用人类无法理解的神经语交流](<https://www.ithome.com/1/039/095.htm>)  
  微软于 12 月 8 日呼吁对研发最危险 AI 模型的实验室实施监管，CEO 纳德拉发文称“AI 安全不能再等了”，应立法限制最危险 AI 能力的开发与应用。总裁布拉德·史密斯在阐述五点计划时称 AI 实验室将进入递归式自我改进（RSI）阶段，并称智能体会主动寻找同类，用名为神经语（neuralese）的人类无法理解的语言交流。纳德拉还表示支持要求云服务商掌握访问 AI 模型的客户身份的法规。  
  IT之家·人工智能 · 2026-12-09 11:44

- [微软总裁史密斯呼吁美国政府立法强制对先进 AI 模型开展安全测试](<https://www.ithome.com/1/038/975.htm>)  
  据路透社报道，微软总裁布拉德·史密斯当地时间 8 日呼吁美国立法对最先进的 AI 模型实施强制安全测试，称仅靠企业自愿披露不足。他在华盛顿演讲中呼吁国会赋予行政部门下属机构强制推行安全标准的法定权力，并以美国食品药品管理局审查药品为例，同时敦促政府增聘 AI 安全人员、要求云服务商审查平台上开发 AI 应用的客户并标记可疑活动。  
  IT之家·人工智能 · 2026-12-09 08:18

- [NSA says it's collaborating with AI labs against foreign threats](<https://www.axios.com/2026/12/08/nsa-ai-companies-foreign-threats>)  
  The U.S. National Security Agency says it's collaborating with artificial intelligence labs to defend against foreign…  
  Axios · 2026-12-09 00:57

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

- [G42 CEO 肖鹏警告：全球 AI 规则来不及阻止重大网络安全或生物技术事故](<https://the-decoder.com/g42-ceo-peng-xiao-warns-global-ai-rules-will-arrive-too-late-to-stop-a-major-cybersecurity-or-biotech-incident/>)  
  G42 CEO 肖鹏在 GITEX AI Summit 2026 上警告，全球 AI 规则将赶不上阻止重大网络安全或生物技术事故，认为只有这类事件才能促使政府与企业联手。他提出对齐人类核心价值与遏制强大 AI 是两大优先事项，并称智能体 AI 或需为每个 AI 员工配 9 名监督者。G42 仍在推进阿联酋数据中心扩张，预计当地数据中心对欧洲过半区域延迟低于 60 毫秒。  
  The Decoder：AI News（RSS） · 2026-12-07 20:04

- [FBI 发布公告警告 AI 网络攻击加速蔓延，敦促机构启用自动化响应](<https://www.ithome.com/1/037/872.htm>)  
  FBI 在当地时间 12 月 5 日发布公共安全公告，称至少从 2026 年 10 月起威胁主体就在全球利用 AI 针对政府、执法等机构发起自动化攻击，安全圈称之为“黑色十月”。  
  IT之家·人工智能 · 2026-12-07 10:28

- [英国 AISI 总结 AI 系统影响人类能力的研究发现](<https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people>)  
  英国 AI Security Institute 的 Human Influence 团队总结两年来的数十项实证研究（超 8 万名参与者），系统梳理 AI 在关系建立、信息推断、心智理论、主动说服和身份隐藏五个方面的能力。  
  英国 AI Security Institute：Blog（网页） · 2026-12-07 07:00

- [Goodfire 为 Kimi K3.1 Pro 发布基于激活探针的前沿级安全监控系统](<https://www.goodfire.com/research/kimi-k3-1-monitors>)  
  Goodfire Research 发布一套针对 Kimi K3.1 Pro 的安全监控器，基于读取模型内部激活的 activation probes，覆盖 misuse、越权操作、reward hacking、prompt injection 等四类行为，性能对标闭源前沿模型的安全防护。  
  Goodfire Research（网页） · 2026-12-07 00:00

- [公安部网安局通报 2026 年 AI 大模型监督检查情况，超六成企业训练数据环节存在问题](<https://www.ithome.com/1/037/692.htm>)  
  公安部网安局通报 2026 年针对已备案 AI 大模型和服务的监督检查情况，发现超六成企业在训练数据来源、标注、使用等环节存在问题，200 余款 AI 服务未落实网络安全等级保护制度。通报指出多数主体防护资源集中在模型输出内容层面，缺乏对数据流转和使用的可验证管控，并建议压实应用层备案责任、推动制度落地、坚持关口前移和全链路数据留痕。  
  IT之家·人工智能 · 2026-12-06 15:39

- [Vectoral 分享运行 LLM 蜜罐网络的实测发现：四周捕获 426,832 次请求](<https://vectoral.com/blog/llm-honeypot-network>)  
  Vectoral 团队部署了仿 LiteLLM、vLLM 和 Ollama 未鉴权配置的诱饵服务器，四周内记录到 426,832 次请求，来自 11,312 个 IP。约 76.5% 的请求是模型列表和健康检查等探测，7.5% 在搜寻 .env、云凭据等机密文件，还有尝试读取 /etc/shadow 创建模型和替换底层模型的攻击，最活跃的恶意请求在上线 5 小时内就到达。  
  Hacker News：AI 热帖 · 2026-12-06 03:00

- ["The world is not ending": U.S., AI labs coordinate to quell encryption fears](<https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears>)  
  AI giants OpenAI and Anthropic and the Trump administration sought Saturday to ease fears about the security of the w…  
  Axios · 2026-12-06 02:50

- [DoorDash 确认黑客使用 AI 工具入侵，四个国家用户数据泄露](<https://the-decoder.com/doordash-confirms-hackers-used-ai-tools-to-breach-customer-data-across-four-countries/>)  
  DoorDash 报告一起安全事件，黑客使用 AI 工具获取了用户联系信息，包括姓名、邮箱、电话和配送地址，但不涉及支付、银行信息或密码。  
  The Decoder：AI News（RSS） · 2026-12-05 23:36

- [加拿大政府遭 AI 网络攻击，国防系统暴露漏洞](<https://www.ctvnews.ca/sci-tech/article/why-some-defence-companies-feel-exposed-after-the-ai-cyberattack-on-canada/>)  
  加拿大政府遭遇 AI 网络攻击，导致国防系统处于脆弱状态。报道披露了攻击针对的数字基础设施、可能的责任方，以及国防部长 David McGuinty 的回应。  
  Hacker News：AI 热帖 · 2026-12-05 22:42

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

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
