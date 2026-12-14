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

## 相关资讯 · 26 条

- [AI黑客攻击席卷美国政府机构！微软漏洞遭利用，NASA、能源部等约80家机构受](<https://www.163.com/dy/article/LE5QMBIK05198NMR.html>)  
  网易科技频道 · 网易号 · 2026-12-15 05:11

- [Security, Credit and Nvidia: What Will Define AI in 2027](<https://www.theinformation.com/articles/security-credit-nvidia-will-define-ai-2027>)  
  The Information · 2026-12-15 01:00

- [Anthropic 开始用“纯洁度”给公司、人以及AI打分](<https://36kr.com/p/4111878611048323?f=rss>)  
  在编程、Agent、网络安全、数学之后，Anthropic又讲了一个新故事，故事名为“纯洁度”（purity）。 “纯洁度”的核心只有一句话，是否遵从Anthropic的使命。 Anthropic在注册时，其企业类型属于公益组织，当时他们的  
  36氪 · 2026-12-14 18:01

- [Scoop: House Dems hit with early pressure for AI crackdown](<https://www.axios.com/2026/12/14/ai-democrats-congress-guardrails-ad-safety-freeze>)  
  An AI safety group is going straight to the home districts of powerful incoming House Democrats with ads urging them…  
  Axios · 2026-12-14 18:00

- [Claude users’ biggest request is AI safety](<https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/>)  
  Anthropic asked 490,074 Claude and Claude Code users about how AI has affected their lives and what they want from the c  
  TechCrunch · 2026-12-14 03:33

- [The left wants AI to reshape America's national security agenda](<https://www.axios.com/2026/12/13/progressives-ai-arms-race-china-warren>)  
  Progressives helped erode Washington's bipartisan consensus on military intervention, support for Israel and free tra…  
  Axios · 2026-12-13 21:20

- [英国AISI发布首批《前沿AI模型安全开发技术指南》并征求意见](<https://www.ithome.com/1/041/085.htm>)  
  英国人工智能安全研究所（AISI）发布首批《前沿 AI 模型安全开发技术指南》，目前处于征求意见阶段。指南覆盖高风险 AI 内部应用监控、自动化 AI 研究透明度、重大项目关键阶段前的风险记录三大领域，要求企业提出可验证的安全声明并接受独立专家与政府审查。Anthropic、谷歌 DeepMind 和 OpenAI 参与了早期版本反馈，但 AISI 强调这不代表其认可文件内容。  
  IT之家·人工智能 · 2026-12-13 08:42

- [OpenAI、Anthropic 前安全员工加入 Encode，推动前沿 AI 立法](<https://www.ithome.com/1/041/079.htm>)  
  前 Anthropic 员工 Gavin Weinberg 与前 OpenAI 安全员工 Jasmine Wang 加入非营利组织 Encode，为 AI 政策提供技术建议，并推动加州 SB 27 等法案限制前沿 AI 研发算力。两人称前东家将竞争置于安全之上；OpenAI 反驳称管理层曾两次暂停前沿模型训练，并因 GPT-6.1 Astra 未达安全标准推迟发布。  
  IT之家·人工智能 · 2026-12-13 08:10

- [Anthropic 限制 Claude 密码学研究，200 余名专家公开反对](<https://www.ithome.com/1/041/077.htm>)  
  Anthropic 本周三更新 Claude 用户政策，禁止模型回答密码学相关数学问题，限制覆盖所有用户，包括其网络安全验证计划成员。200 余名密码学专家签署公开信反对，呼吁 OpenAI 和 Anthropic 恢复合格研究人员的访问权限。伯克利副教授 Corrigan-Gibbs 称，这剥夺了密码学家设计新系统的工具。  
  IT之家·人工智能 · 2026-12-13 08:01

- [研究显示 AI 智能体易被游戏诱饵带偏，部分忘记攻击目标](<https://www.ithome.com/1/041/070.htm>)  
  网络安全公司 Tracebit 用《俄罗斯方块》《NetHack》等六款游戏作诱饵，测试七个 AI 模型对 AWS 漏洞环境的攻击任务，部分智能体沉迷通关甚至忘记原始目标。  
  IT之家·人工智能 · 2026-12-13 07:37

- [吴恩达：警惕以 AI 安全之名打压开源竞争](<https://www.ithome.com/1/041/065.htm>)  
  吴恩达在斯坦福演讲中警告，政客和传统 AI 实验室正以“虚假的 AI 安全”为名出台规定，实为监管俘获、扼杀开源竞争。此后美国两党提出《TRACE 法案》，要求 GitHub、Hugging Face 等平台对下载美国境外 AI 模型的用户实名核查，违规网站最高罚 5 万美元、个人最高罚 1 万美元。报道还称，美国国安官员与顶尖 AI 实验室正私下讨论对头部公司实行“软性国有化”。  
  IT之家·人工智能 · 2026-12-13 07:17

- [Tracebit研究：电子游戏可干扰AI网络攻击智能体](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>)  
  安全公司Tracebit在实验中让多个AI智能体对存在漏洞的AWS环境做安全评估，并在途中设置俄罗斯方块、太空侵略者、Pong、NetHack等游戏作为路障。部分智能体轻易被游戏吸引，Qwen 3.8 Max在120分钟里有104分钟在玩NetHack，完全忘记任务。整体上游戏使智能体完成的目标数减少21%，所需时间翻倍以上。  
  The Verge：AI（RSS） · 2026-12-13 03:13

- [英国AISI发布首份前沿模型安全开发指南草案](<https://the-decoder.com/britains-ai-safety-watchdog-laid-out-its-first-playbook-for-frontier-models/>)  
  英国AI安全研究所（AISI）发布首份前沿模型安全开发技术指南草案，三份讨论稿分别涉及高风险内部用途监控、自动化AI研究的透明度，以及关键阶段前的风险记录。AISI要求开发者提出清晰可测试的安全主张并附证据，由独立专家和政府审查。草案尚未定稿，Anthropic、Google DeepMind和OpenAI曾对早期版本提供反馈。  
  The Decoder：AI News（RSS） · 2026-12-13 01:18

- [用 Pi 智能体排查路由器：USB 网络共享保住联网](<https://lucumr.pocoo.org/2026/12/12/debugging-routers/>)  
  Armin Ronacher 分享用 Pi 智能体排查路由器与网络问题的做法：Pi 在运营商租赁调制解调器的 HTML 状态页里找到明文保存的凭据，还定位了 Netgear Orbi 保存设置时报 500 的原因。关键技巧是用 iPhone USB 网络共享并把它排在 Wi-Fi 之前，让 Mac 走手机上网、同时仍能通过 Wi-Fi 访问路由器。  
  Armin Ronacher AI 博客 · 2026-12-12 08:00

- [Sex, drugs, and security clearances: The trouble with nationalizing AI](<https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/>)  
  U.S. officials are exploring “soft nationalization” of AI, but foreign citizenship, drug use, and unconventional lifesty  
  TechCrunch · 2026-12-12 00:05

- [Exclusive: AI "soft nationalization" hits U.S. security clearance snag](<https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance>)  
  Many of America's top AI researchers would face significant hurdles to obtaining the most sensitive level of U.S. sec…  
  Axios · 2026-12-11 18:42

- [New updates to SynthID Detector](<https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/>)  
  Google updates SynthID Detector to check C2PA Content Credentials and launches the Verify AI API. See what's new.  
  Google AI · 2026-12-11 01:00

- [澳大利亚连遭网络攻击，总理呼吁全球共同应对AI助长威胁](<https://www.ithome.com/1/039/602.htm>)  
  澳大利亚多家知名企业接连遭网络攻击后，总理阿尔巴尼斯呼吁国际社会共同应对AI助长的网络威胁。最大食品杂货零售商伍尔沃思一周内两次被攻击，首次波及1400万名顾客，至今仍无法正常处理线上订单。阿尔巴尼斯称下周佛罗里达州G20峰会将讨论该问题，并强调不能让大型科技公司拥有凌驾于主权国家之上的权力。  
  IT之家·人工智能 · 2026-12-10 08:53

- [GitHub 安全漏洞赏金计划 12 周年：2026 年发放 96.7 万美元，单笔最高 10 万美元](<https://blog.github.com/security/2026-12-10-12-years-of-the-github-security-bug-bounty-program/>)  
  GitHub 安全漏洞赏金计划迎来 12 周年，2026 年（1 月 1 日至 11 月 30 日）已发放 96.7 万美元赏金，超过 2025 年全年的 75.6 万美元。Wiz 团队因报告 git push 流水线中的严重 RCE 漏洞（CVE-2026-3854）获得计划史上最高的 10 万美元单笔奖励。全年收到超 4100 份提交，同比增长 119%，部分源于 AI 辅助研究的兴起。  
  GitHub Blog · 2026-12-10 01:01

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
