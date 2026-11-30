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

## 相关资讯 · 10 条

- [日本拟修改《人工智能法》：要求企业防范 AI 失控，违者将受处罚](<https://www.ithome.com/1/034/152.htm>)  
  日本政府敲定《人工智能法》修正案概要，强制开发和运营高性能 AI 的企业采取安全保障措施并报告重大事故，对不遵守者新设处罚规则。处罚对象限于在日本国内拥有一定数量用户、提供可能引发重大事故的高性能 AI 服务的企业，AI 使用者不在处罚范围内。企业须使 AI 拒绝回答网络攻击手法、生物武器制造等涉及恐怖活动的问题，并防止越界行为；监管采取劝告、命令、处罚的递进式处理，详细标准待后续敲定。  
  IT之家·人工智能 · 2026-11-29 16:19

- [英国 AISI 研究：优化攻击可将 OpenAI 生产监控器漏检率从 0.2% 推高至 22.7%](<https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/>)  
  英国 AI Security Institute 的一项研究质疑 AI 公司测试智能体安全监控器的方法是否可靠。  
  The Decoder：AI News（RSS） · 2026-11-29 02:46

- [Sakana AI’s CEO says its homegrown models are about more than Japan’s national security](<https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/>)  
  Sakana AI aims to strengthen Japan’s industrial competitiveness with homegrown AI models.  
  TechCrunch · 2026-11-28 22:00

- [英国议会要求 Anthropic 交出 METR 未删节 AI 安全报告](<https://the-decoder.com/uk-parliament-demands-unredacted-metr-safety-report-after-anthropic-redacts-most-of-the-evidence/>)  
  英国下议院商业、创新、科学与贸易委员会主席 Liam Byrne 在 11 月 27 日的致信中，要求 Anthropic 英国和爱尔兰负责人 Pip White 于 12 月 4 日前交出 METR 11 月 5 日报告的完整未删节版本，并说明删节原因。  
  The Decoder：AI News（RSS） · 2026-11-28 21:42

- [卡巴斯基 CEO 警告：AI 短期不会毁灭人类，但正成为黑客新武器](<https://www.ithome.com/1/033/532.htm>)  
  卡巴斯基 CEO 尤金·卡巴斯基警告，AI 短期内不会毁灭人类，但正成为网络攻击的重要工具，安全风险远超此前预期。他指出，AI 辅助网络攻击的能力在不到两年内便已出现，远快于他此前预测的 5 年；随着智能体 AI 普及，攻击者可赋予 AI 足够权限自主执行网络攻击，令传统防御体系承压。  
  IT之家·人工智能 · 2026-11-27 16:05

- [AI Safety Advocates Sour on Anthropic](<https://www.theinformation.com/articles/ai-safety-advocates-sour-anthropic>)  
  The Information · 2026-11-25 23:00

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
