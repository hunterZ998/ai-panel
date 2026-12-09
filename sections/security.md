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

## 相关资讯 · 33 条

- [微软示警：AI 智能体会主动寻找“同类”，用人类无法理解的语言交流](<https://www.ithome.com/1/039/095.htm>)  
  IT之家 12 月 9 日消息，当地时间 8 日，微软发出最新呼吁：应当对研发最危险 AI 模型的实验室实施监管。CEO 萨提亚 · 纳德拉在 X 平台发文直言：“AI 安全不能再等了。应当通过法律限制最危险 AI 能力的开发与应用。…  
  IT之家 · 2026-12-09 11:44

- [Edge AI Daily 早报（12月9日）](<https://www.tmtpost.com/8233620.html>)  
  前沿模型安全治理从内容审核转向能力设限：Anthropic封堵Claude破解加密捷径，微软呼吁管控高风险私有AI。算力合规进入刑事与追踪阶段，英伟达GPU转售案将出口管制延伸至服务器整机与最终部署地。谷歌推Nano Banana 3…  
  钛媒体 · 2026-12-09 11:34

- [Formal获得3500万美元A轮融资](<https://www.itjuzi.com/investevent/14709516>)  
  Formal是一家AI智能体安全服务商，其可编程代理由 Endpoint（笔记本、VM、Agent 沙箱上的出站代理）与 Connector（VPC 内反向代理）组成，配合统一控制平面，可在 DNS 到 L7 的多种协议上识别请求来自…  
  IT桔子 · 2026-12-09 11:25

- [NSA says it's collaborating with AI labs against foreign threats](<https://www.axios.com/2026/12/08/nsa-ai-companies-foreign-threats>)  
  The U.S. National Security Agency says it's collaborating with artificial intelligence labs to defend against foreign…  
  Axios · 2026-12-09 00:57

- [QIZ获得1900万美元A轮融资](<https://www.itjuzi.com/investevent/14709464>)  
  QIZ是一家网络安全科技服务商，面向量子计算与 AI 共同带来的加密风险，打造加密姿态管理（CPM）与加密敏捷性平台，帮助大型企业持续发现散落在云端、本地与流量中的密钥、证书与算法，把零散告警映射到业务上下文并按影响排序，再对照 NI…  
  IT桔子 · 2026-12-08 16:18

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

- [白宫超级智能工作组与六家 AI 企业会面，要求年底前落实模型安全监督机制](<https://www.ithome.com/1/036/811.htm>)  
  当地时间 12 月 3 日，美国政府“超级智能工作组”与 SpaceX、谷歌、Meta、英伟达、OpenAI 和 Anthropic 等白宫 AI 承诺书签署企业会面，为非约束性协议的四项核心目标设定正式期限。  
  IT之家·人工智能 · 2026-12-04 10:37

- [Grok Build 推出后量子加密迁移模板与安全智能体](<https://grok.com/news/post-quantum-migration-with-grok-build>)  
  Grok Build 推出 Post-Quantum Upgrade Project 模板，由协调智能体审计代码库、生成迁移计划并提交升级 PR。Security Review 与 Vulnerability Remediation 智能体新增检测削弱后量子保护的 PR 和全仓库弱加密扫描。  
  Grok：News（网页） · 2026-12-04 08:00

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
