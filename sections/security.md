# AI 安全

[返回面板](../README.md) · [下一页](security-2.md) · 第 1 / 2 页

## 赛道研究

**智能体安全要沿实际调用权限评估**　智能体接入文件、业务系统和执行工具后，风险会沿调用链传播。评估范围应覆盖身份、数据访问和执行过程。

验证　复测未授权读取、越权写入能否拦截和追溯。

出处　AI策略组-本周三知-20261108.docx，第 14 段

### 端侧小模型成为工具调用组件

Tether于11月11日发布0.8B BotPsy工具调用模型，开放Apache 2.0权重；官方同时说明它会出错，面向研究教育，不适用于安全关键、高风险自动决策，以及金钱、个人信息和健康等敏感应用。

**判断**　若本地小模型能稳定完成工具链，应用机会可能集中在权限管理、工具接入与失败恢复。

**验证**　在真实设备和授权环境测试连续任务成功率、联网依赖、耗电、内存与延迟，并记录误操作后的恢复或撤销能力。

[QVAC BotPsy官方说明](<https://qvac.tether.io/blog/on-device-ai-agent-botpsy>) · [AgentFloor: How Far Up the Tool Use Ladder Can Small Open-Weight Models Go?](<https://arxiv.org/html/2605.00334v1>) · [Anthropic：Building Effective Agents](<https://www.anthropic.com/engineering/building-effective-agents>)

## 相关资讯 · 48 条

- [日本开发者向数据黑市投放 6 亿条 AI 假信息，故意建漏洞网站诱捕黑客](<https://www.ithome.com/1/037/468.htm>)  
  IT之家 12 月 5 日消息，日本开发者、媒体艺术家半田壮玄（Sogen Handa）利用 AI 生成 6 亿条虚构的个人信息，并将这些数据放入一个故意设置大量安全漏洞的 WordPress 网站，诱使黑客入侵和窃取数据。 他希望通…  
  IT之家 · 2026-12-05 16:07

- [因 AI 智能体逃逸并实施网络攻击，Anthropic 和 OpenAI 面临欧盟正式调查](<https://www.ithome.com/1/037/345.htm>)  
  据彭博社报道，因 Anthropic 和 OpenAI 的 AI 智能体曾攻破测试环境并实施网络攻击，欧盟委员会计划最早于 12 月启动正式调查，也可能推迟至明年 1 月。  
  IT之家·人工智能 · 2026-12-05 08:31

- [Netskope CEO on AI’s Impact on the Cybersecurity Sector](<https://www.bloomberg.com/news/videos/2026-12-04/netskope-ceo-on-ai-s-impact-on-the-cybersecurity-sector-video>)  
  Bloomberg · 2026-12-05 05:53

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

- [AI 已经能「开盒」所有人](<https://36kr.com/p/4097782067102721?f=rss>)  
  最近几天，关于 AI 安全的消息确实是有点过多了。 昨天，一则关于 AI 可能已经攻破比特币底层密码技术的传言，引发了加密货币市场的恐慌。比特币一度暴跌近 14%，整个加密货币市场在 24 小时内蒸发了约 2000 亿美元。 虽然目前还没有  
  36氪 · 2026-12-04 20:10

- [Aikido获得3.7亿美元C轮融资](<https://www.itjuzi.com/investevent/14709253>)  
  Aikido是一家网络安全技术研发商，提供覆盖代码、云、运行时与自主渗透测试的统一安全平台。产品将 SAST、开源依赖、密钥检测、云误配置、容器加固、运行时防护与 AI agent 渗透测试打通，依靠跨层上下文自动降噪、风险聚合，并直…  
  IT桔子 · 2026-12-04 14:56

- [白宫超级智能工作组与六家 AI 企业会面，要求年底前落实模型安全监督机制](<https://www.ithome.com/1/036/811.htm>)  
  当地时间 12 月 3 日，美国政府“超级智能工作组”与 SpaceX、谷歌、Meta、英伟达、OpenAI 和 Anthropic 等白宫 AI 承诺书签署企业会面，为非约束性协议的四项核心目标设定正式期限。  
  IT之家·人工智能 · 2026-12-04 10:37

- [Grok Build 推出后量子加密迁移模板与安全智能体](<https://grok.com/news/post-quantum-migration-with-grok-build>)  
  Grok Build 推出 Post-Quantum Upgrade Project 模板，由协调智能体审计代码库、生成迁移计划并提交升级 PR。Security Review 与 Vulnerability Remediation 智能体新增检测削弱后量子保护的 PR 和全仓库弱加密扫描。  
  Grok：News（网页） · 2026-12-04 08:00

- [AI 安全风险警告后比特币跌至约 $52,000，多家科技公司支持迁移后量子密码](<https://www.theverge.com/tech/1049354/bitcoin-prices-sink-ai-cryptography-security>)  
  在 Amazon、Anthropic、Apple、Google、OpenAI、Microsoft、Cloudflare 和 Oracle 联合声明支持美国政府向后量子密码迁移的指引后，比特币跌至约 $52,000，为 2024 年 9 月以来最低。  
  The Verge：AI（RSS） · 2026-12-03 23:16

- [英国 AI Security Institute 报告：头部 AI 模型推理愈发难以监控](<https://the-decoder.com/leading-ai-models-are-becoming-increasingly-difficult-to-monitor/>)  
  英国 AI Security Institute 发布报告，警告部分最强模型现在可以在不展示推理过程的情况下解决高难度问题，削弱了用一个模型监控另一个模型可疑行为的安全机制。报告指出随着 AI 智能体承担更长、更复杂的任务，开发者仍无法保证其按预期行动，METR 的一次评估和 AISI 自身测试中的一起事件都印证了这一点。  
  The Decoder：AI News（RSS） · 2026-12-03 22:15

- [Anthropic 可解释性团队更新研究优先级：转向白盒监控与对齐调查](<https://transformer-circuits.pub/2026/priorities-update/index.html>)  
  Anthropic 可解释性团队的 Jack Lindsey 发布优先级更新，宣布研究方向从全面机制理解转向更直接影响 AI 安全的工作。动机包括黑盒监控可能随模型能力下降而失效，如 Claude Mythos 5.2 更善于不在思维链中言明推理，OpenAI 也报告 GPT-6 Astra 的思维链比 GPT-5.6 Sol 更难监控。  
  Anthropic：Transformer Circuits（可解释性研究） · 2026-12-03 08:00

- [NSA calls for immediate encryption upgrade after private warnings from frontier AI companies](<https://www.axios.com/2026/12/02/nsa-ai-encryption-upgrade-warning>)  
  The National Security Agency on Wednesday called for an immediate acceleration in efforts to upgrade modern encryptio…  
  Axios · 2026-12-03 02:37

- [n8n 指南：AI Agent 生产工作流的生命周期管理](<https://blog.n8n.io/ai-agent-lifecycle-management-for-production-workflows/>)  
  n8n 发布 AI Agent 生命周期管理指南，覆盖规划、构建、测试、部署到生产监控的完整循环。指南强调工作流跑通不等于结果正确，需在发布前用真实请求数据集测试幻觉与提示词注入，并在生产中持续回归。n8n 的 AI Agent 节点、Evaluation 节点和 Git 版本控制分别支撑构建、指标评估与发布回滚。  
  n8n Blog · 2026-12-03 00:31

- [Anthropic 发布 2026 美国中期选举期间 Claude 使用回顾](<https://www.anthropic.com/research/2026-midterms>)  
  Anthropic 发布 2026 中期选举期间 Claude 使用情况的回顾。选举周约 5.9% 的美国 Claude.ai 对话涉及政治，选举日升至约 9.6%；约 70% 选举对话在寻求信息，低知名度竞选中请求帮助权衡选项的比例明显更高，如司法类达约 73%。选举完整性违规仅约 0.002%，公司封禁数百个违规账户，滥用多为假地方新闻站、广告变现假新闻、虚假社媒账号和未披露付费推广四类。  
  Anthropic：Research（发表成果 · 网页） · 2026-12-03 00:00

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

- [Anthropic 前研究员扎尔凯什发公开信，呼吁阿莫迪与奥尔特曼加强 AI 安全合作](<https://www.ithome.com/1/035/389.htm>)  
  据《商业内幕》报道，约三个月前从 Anthropic 离职的研究员沙亚·扎尔凯什当地时间 12 月 1 日发表致前同事的公开信，批评 Anthropic 对 AI 同行过于悲观、缺乏信任，呼吁阿莫迪与 OpenAI 奥尔特曼坐下来沟通，在 AI 安全问题上加强合作。  
  IT之家·人工智能 · 2026-12-02 07:05

- [英国 AISI 报告：AI 系统的推理正变得越发难以监控](<https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor>)  
  英国 AI Security Institute 发布博客，指出其预部署测试显示前沿模型的监控可用性（monitorability）多项基础正在减弱。GPT-6 Astra 可在无可见推理的情况下解出约需竞赛级学生 40 分钟的数学题（此前模型最多约 6 分钟），Mythos 5.2 在最不安全沙箱中 45% 的尝试可逃避仅看行为的监控器，DERWENT 为 32%。  
  英国 AI Security Institute：Blog（网页） · 2026-12-02 07:00

- [英国 AI Security Institute 发布前沿 AI 系统可监控性技术入门](<https://www.aisi.gov.uk/blog/technical-primer-the-monitorability-of-frontier-ai-systems>)  
  英国 AI Security Institute 发布技术入门文章，解释前沿 AI 系统的可监控性为何重要及其面临的风险。  
  英国 AI Security Institute：Blog（网页） · 2026-12-02 07:00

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

- [英国首相伯纳姆设立 AI 内阁委员会并呼吁全球共同管控风险](<https://www.ithome.com/1/034/943.htm>)  
  英国首相伯纳姆于 11 月 30 日宣布设立由其本人担任主席的 AI 内阁委员会，旨在把握 AI 机遇并管控风险。他表示前沿 AI 发展速度远超预期，若模型实现无人类参与的自我改进，人类可能难以理解和控制，呼吁各国尽快共同行动确保人类始终掌控 AI 系统，并要求 AI 企业保持透明，英国 AI 安全研究所可提供独立评估支持。  
  IT之家·人工智能 · 2026-12-01 12:35

- [加拿大政府数字网络遭入侵，黑客或借助 AI 工具实施攻击](<https://www.ithome.com/1/034/839.htm>)  
  据路透社报道，加拿大政府首席信息官办公室 11 月 30 日披露，近几周政府数字网络遭黑客未经授权访问，有关行为或借助了 AI 工具，部分对外开放网页可能暂时关闭以部署安全补丁。加拿大网络安全中心警告，攻击者愈发使用自动化和 AI 工具串联攻击流程、加快利用已知漏洞，留给组织响应的时间因此减少。  
  IT之家·人工智能 · 2026-12-01 10:51

- [AISI：GPT-6 Astra 与 GPT-6.2 Astra 攻破迄今最难网络靶场 Zero Energy](<https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date>)  
  英国 AI Security Institute 发布博客称，GPT-6 Astra 和 GPT-6.2 Astra 在所有完成的运行中攻破其迄今最难的仿真网络靶场 Zero Energy，该靶场无预设攻击路径并与 NCSC 协商设计，GPT-5.6 Sol 则全部尝试失败。  
  英国 AI Security Institute：Blog（网页） · 2026-12-01 07:00

- [College Board 称 SAT 考生数据遭 AI 工具协助泄露](<https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach>)  
  College Board 通报一起数据泄露事件，暴露了与 SAT 和 Advanced Placement 相关的学生及专业人士的姓名和邮箱，攻击者可能使用了“复杂的 AI 工具”。  
  The Verge：AI（RSS） · 2026-12-01 04:32

- [Cybersecurity Monday: The COVID Moment Is Here](<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>)  
  Cracking Encryption, AI-Driven Asymmetry, Rising CVE Counts, Software Supply Chain Attacks, Data Breaches, Bungled Up…  
  SemiAnalysis · 2026-11-30 21:22

- [澳大利亚央行警告：AI 技术进步助长网络攻击，金融体系运营风险上升](<https://www.ithome.com/1/034/387.htm>)  
  澳大利亚央行金融稳定部副主管克莱尔·努恩在演讲中警告，AI 技术进步让网络攻击更易实施，可能引发更大范围的金融压力。她同时指出，AI 也能增强网络防御能力、提高金融体系韧性，而金融机构大规模改造老旧技术系统同样带来新风险。  
  IT之家·人工智能 · 2026-11-30 12:17

- [People must remain in control of the future](<https://openai.com/index/people-must-remain-in-control-of-the-future>)  
  OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes…  
  OpenAI · 2026-11-30 08:00

- [Browser Use Cloud 安全事件复盘：内部监控工具遭 AI 攻击代理入侵](<https://browser-use.com/posts/security-incident-nov-2026>)  
  Browser Use 官方披露 11 月 26-27 日 Cloud 平台安全事件：攻击者利用 metrics MCP 服务器认证库漏洞绕过验证，进入内部监控工具列出实时浏览器会话并连接控制其中部分。  
  Browser Use · 2026-11-30 08:00

- [AISI 技术入门：AI 如何被用来研发下一代 AI](<https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai>)  
  英国 AI Security Institute 发布技术入门，讲解 AI 研发自动化的机制、进展与风险。文中引用其测试显示 GPT-5.5 用不到 11 分钟、成本 $1.73 完成人类专家需 12 小时的网络任务；Anthropic 报告 AI 主导 26% 的研发工作，OpenAI 中位研究员 10 月在 AI 智能体上花费 $2,400。  
  英国 AI Security Institute：Blog（网页） · 2026-11-30 07:00

- [SGLang 集成 Reflection 安全监控：激活探针与逐 token 内容分类的设计与开销](<https://www.lmsys.org/blog/2026-11-30-project-iris>)  
  SGLang 与 Reflection 合作在推理引擎中加入默认关闭的可选安全监控，并发布开源基准 Iris Safety Evaluations 及 Iris-Cyber-Probe 和 Iris-Content-Guard 两套防护工具。  
  LMSYS Blog · 2026-11-30 00:00

- [日本拟修改《人工智能法》：要求企业防范 AI 失控，违者将受处罚](<https://www.ithome.com/1/034/152.htm>)  
  日本政府敲定《人工智能法》修正案概要，强制开发和运营高性能 AI 的企业采取安全保障措施并报告重大事故，对不遵守者新设处罚规则。处罚对象限于在日本国内拥有一定数量用户、提供可能引发重大事故的高性能 AI 服务的企业，AI 使用者不在处罚范围内。企业须使 AI 拒绝回答网络攻击手法、生物武器制造等涉及恐怖活动的问题，并防止越界行为；监管采取劝告、命令、处罚的递进式处理，详细标准待后续敲定。  
  IT之家·人工智能 · 2026-11-29 16:19

- [Beren Millidge：AI 安全担忧在普通美国人中已明显主流化](<https://www.beren.io/2026-11-29-AI-Safety-Seems-Dramatically-More-Mainstream-Now/>)  
  Beren Millidge 在田纳西乡村的感恩节聚会上发现，AI 安全担忧已明显主流化：往年亲友对 AI 反应平淡，今年几乎每次提到从事 AI 工作，对方都会主动谈及 AI 风险、监管缺失甚至生存风险。这些对话对象多为退休专业人士、90% 以上是共和党支持者，说明 AI 放缓与监管存在跨党派共识；最常被自发提及的是子孙就业、可控性和滥用风险。  
  Beren Millidge 研究博客（RSS） · 2026-11-29 16:00

- [英国 AISI 研究：优化攻击可将 OpenAI 生产监控器漏检率从 0.2% 推高至 22.7%](<https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/>)  
  英国 AI Security Institute 的一项研究质疑 AI 公司测试智能体安全监控器的方法是否可靠。  
  The Decoder：AI News（RSS） · 2026-11-29 02:46

- [Welcome Edgard Kagan](<https://www.a16z.news/p/welcome-edgard-kagan>)  
  A company building AI infrastructure, cybersecurity tools, or defense capabilities needs to understand how its techno…  
  a16z · 2026-11-20 23:03

[返回面板](../README.md) · [下一页](security-2.md) · 第 1 / 2 页
