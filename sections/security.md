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

## 相关资讯 · 9 条

- [Sakana AI CEO 谈自研基础模型 Sawara：不止于日本国家安全](<https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/>)  
  Sakana AI 计划本月启动自研基础模型 Sawara 的训练，目标在 2027 年初训练并发布一个小规模版本，随后推出更大版本。CEO David Ha 表示，Sawara 的长期愿景是支持日本工业与制造业，短期则瞄准网络安全等敏感场景的本地部署需求。Sakana 此前已推出 AI 编排系统 Fugu 和面向日语的语言模型 Namazu。  
  TechCrunch：AI（RSS） · 2026-11-28 22:00

- [英国议会要求 Anthropic 交出 METR 未删节 AI 安全报告](<https://the-decoder.com/uk-parliament-demands-unredacted-metr-safety-report-after-anthropic-redacts-most-of-the-evidence/>)  
  英国下议院商业、创新、科学与贸易委员会主席 Liam Byrne 在 11 月 27 日的致信中，要求 Anthropic 英国和爱尔兰负责人 Pip White 于 12 月 4 日前交出 METR 11 月 5 日报告的完整未删节版本，并说明删节原因。  
  The Decoder：AI News（RSS） · 2026-11-28 21:42

- [卡巴斯基 CEO 警告：AI 短期不会毁灭人类，但正成为黑客新武器](<https://www.ithome.com/1/033/532.htm>)  
  卡巴斯基 CEO 尤金·卡巴斯基警告，AI 短期内不会毁灭人类，但正成为网络攻击的重要工具，安全风险远超此前预期。他指出，AI 辅助网络攻击的能力在不到两年内便已出现，远快于他此前预测的 5 年；随着智能体 AI 普及，攻击者可赋予 AI 足够权限自主执行网络攻击，令传统防御体系承压。  
  IT之家·人工智能 · 2026-11-27 16:05

- [AI Safety Advocates Sour on Anthropic](<https://www.theinformation.com/articles/ai-safety-advocates-sour-anthropic>)  
  The Information · 2026-11-25 23:00

- [UK warns AI-driven cyberattacks are exposing years of weak security](<https://techcrunch.com/2026/11/24/uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security/>)  
  The British cyber agency says that "building strong foundations has never mattered more" as AI hacking tools rely on exp  
  TechCrunch · 2026-11-25 02:02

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
