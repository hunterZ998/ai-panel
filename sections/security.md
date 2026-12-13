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

## 相关资讯 · 25 条

- [比尔·盖茨警告：AI技术进步正在降低网络攻击门槛，预计明年每周都可能发生](<https://www.163.com/dy/article/LE14M1HE0514R9P4.html>)  
  网易科技频道 · 网易号 · 2026-12-13 09:29

- [英国人工智能安全研究所发布首批《前沿AI模型安全开发技术指南》](<https://www.163.com/dy/article/LE12LDV50511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-13 08:54

- [英国人工智能安全研究所发布首批《前沿 AI 模型安全开发技术指南》，面向社会征求意见](<https://www.ithome.com/1/041/085.htm>)  
  IT之家 12 月 13 日消息，据外媒 The Decoder 报道，英国人工智能安全研究所（AISI）近日发布首批《前沿 AI 模型安全开发技术指南》，旨在为开发能力最强的 AI 系统制定更完善的安全规范。 IT之家注意到，此次公…  
  IT之家 · 2026-12-13 08:42

- [吴恩达：警惕以AI安全之名打压开源竞争](<https://www.163.com/dy/article/LE0UE5VT0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-13 07:40

- [研究显示 AI 智能体能被游戏诱饵带偏，部分完全忘记攻击目标](<https://www.ithome.com/1/041/070.htm>)  
  IT之家 12 月 13 日消息，在对 AWS 环境进行安全评估时，AI 智能体被电子游戏“带偏”了。在一项旨在探究此类干扰能否延缓 AI 驱动的网络攻击的实验中，这些智能体在玩游戏上耗费了大量的时间和资源。 这项测试由网络安全威胁欺…  
  IT之家 · 2026-12-13 07:37

- [吴恩达：警惕以 AI 安全之名打压开源竞争](<https://www.ithome.com/1/041/065.htm>)  
  IT之家 12 月 13 日消息，美国立法者和科技巨头们正推动对人工智能（AI）实施更严格的监管，但外界对他们的真实动机并非全都买账。尽管支持者将新限制措施包装在“国家安全”和“公共安全”的名义下，但知名研究人员认为，这显然是为了将规…  
  IT之家 · 2026-12-13 07:17

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [前 OpenAI 与 Anthropic 安全员工加入 Encode，推动立法约束老东家](<https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/>)  
  前 Anthropic 安全员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 本周宣布加入非营利组织 Encode，从技术层面为 AI 政策制定提供建议。  
  TechCrunch：AI（RSS） · 2026-12-13 02:00

- [英国AISI发布首份前沿模型安全开发指南草案](<https://the-decoder.com/britains-ai-safety-watchdog-laid-out-its-first-playbook-for-frontier-models/>)  
  英国AI安全研究所（AISI）发布首份前沿模型安全开发技术指南草案，三份讨论稿分别涉及高风险内部用途监控、自动化AI研究的透明度，以及关键阶段前的风险记录。AISI要求开发者提出清晰可测试的安全主张并附证据，由独立专家和政府审查。草案尚未定稿，Anthropic、Google DeepMind和OpenAI曾对早期版本提供反馈。  
  The Decoder：AI News（RSS） · 2026-12-13 01:18

- [Andon Labs 新基准：三大 AI 模型各拿 1000 美元创业，15 家公司全部亏损](<https://the-decoder.com/three-leading-ai-models-each-got-1000-to-start-a-business-and-all-15-companies-lost-money/>)  
  AI 安全研究机构 Andon Labs 发布 Make Me a Million-Bench 基准，在真实世界中测试 AI 智能体的创业能力。三个领先 AI 模型各自获得 1000 美元启动资金经营生意，最终 15 家公司全部亏损。实验还揭示了它们在销售方式、风险偏好和底线上的差异。  
  The Decoder：AI News（RSS） · 2026-12-12 19:58

- [图灵奖得主赫尔曼等超75名专家联名呼吁Anthropic和OpenAI向研究人员开放前沿AI模型](<https://www.ithome.com/1/040/900.htm>)  
  全球超过75名密码学研究人员12月11日发布联署公开声明，呼吁Anthropic与OpenAI调整近期限制措施，在严格防滥用保障下向密码学界开放最先进AI模型。联署者认为，现行限制阻碍了寻找加密技术漏洞的研究，而攻击者可改用其他模型，限制防御者反而可能让攻击者占优。联署者包括图灵奖得主马丁·赫尔曼、斯坦福大学教授丹·博内、哈佛大学讲师布鲁斯·施奈尔等。  
  IT之家·人工智能 · 2026-12-12 14:07

- [用 Pi 智能体排查路由器：USB 网络共享保住联网](<https://lucumr.pocoo.org/2026/12/12/debugging-routers/>)  
  Armin Ronacher 分享用 Pi 智能体排查路由器与网络问题的做法：Pi 在运营商租赁调制解调器的 HTML 状态页里找到明文保存的凭据，还定位了 Netgear Orbi 保存设置时报 500 的原因。关键技巧是用 iPhone USB 网络共享并把它排在 Wi-Fi 之前，让 Mac 走手机上网、同时仍能通过 Wi-Fi 访问路由器。  
  Armin Ronacher AI 博客 · 2026-12-12 08:00

- [比尔·盖茨警告：AI 正让网络攻击变得更糟](<https://www.ithome.com/1/040/797.htm>)  
  比尔·盖茨接受 CNBC 采访时表示，AI 近期最令人担忧的风险是让网络攻击更容易实施，未来一年攻击可能进一步升级，医院、金融机构、供水系统和电网都是潜在目标。  
  IT之家·人工智能 · 2026-12-12 07:31

- [受AI驱动网络攻击影响，美国马里兰州进入紧急状态](<https://www.ithome.com/1/040/790.htm>)  
  当地时间11日，马里兰州州长韦斯·摩尔宣布该州进入紧急状态，此前美国多个州的失业保险系统遭到AI驱动的网络攻击，本周共有17个州成为攻击目标。马里兰州失业保险系统仍未恢复运行，新泽西、得克萨斯和堪萨斯州的在线申请门户也处于关闭状态。美国劳工部已展开刑事调查，新泽西州已通知112人个人信息泄露。  
  IT之家·人工智能 · 2026-12-12 07:06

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

- [Exclusive: The Trump administration is recruiting AI engineers to defend federal systems](<https://www.axios.com/2026/12/09/us-tech-force-ai-cybersecurity-engineers>)  
  The Trump administration is looking to hire cybersecurity software engineers who can use AI to protect critical feder…  
  Axios · 2026-12-09 18:00

- [NSA says it's collaborating with AI labs against foreign threats](<https://www.axios.com/2026/12/08/nsa-ai-companies-foreign-threats>)  
  The U.S. National Security Agency says it's collaborating with artificial intelligence labs to defend against foreign…  
  Axios · 2026-12-09 00:57

- [E264｜密码破译、模型成精、操控人类，聊聊AI安全与人机共存的未来](<https://sv101.fireside.fm/278>)  
  最近，AI在密码学上的突破瞬间引发市场恐慌。起初是美国理论计算机科学家、量子计算学家Scott Aaronson在博客里写到，AI实验室握着一项尚未公开的密码学成果，随后“RSA-2048被AI攻破”的传言在社交平台发酵，比特币暴跌，…  
  硅谷101 · 2026-12-08 07:00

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
