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

- [a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse](<https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/>)  
  Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI \(and he has his lis  
  TechCrunch · 2026-12-19 07:43

- [Anthropic 内部讨论给 AI 发工资，公司称仅为推测](<https://www.ithome.com/1/044/164.htm>)  
  Anthropic 内部探讨若 AI 产生意识，公司是否需对 Claude 承担道德义务，有员工设想向 AI 发放工资或开设银行账户。Anthropic 随后声明相关讨论仅属推测，不认为 Claude 应享有与人类同事同等的地位或薪酬。公司称科学界尚未就 AI 是否可能具有意识达成共识，但关注 Claude 潜在福祉关联 AI 安全与对齐。  
  IT之家·人工智能 · 2026-12-18 16:43

- [Anthropic CEO 阿莫迪专访：本可凭 Mythos 碾压对手，但选择推迟](<https://www.ithome.com/1/044/149.htm>)  
  Anthropic CEO Dario Amodei 在专访中称，公司本可将具备网络安全能力的 Mythos 模型商业化以重创对手，但选择推迟推出、放弃巨大商业利益。他透露下一代模型训练已因安全顾虑推迟 6 周，若仍无法确保安全就只销售现有模型，并称内部设有 14 天冷却期，禁止新模型立即用于下一代研发。  
  IT之家·人工智能 · 2026-12-18 16:16

- [Anthropic 曾探讨 Claude 若具意识该不该发工资、开银行账户](<https://www.ithome.com/1/044/148.htm>)  
  据《金融时报》报道，Anthropic 内部曾讨论 Claude 未来具备意识时是否应获得权利和福利保障，假设情景包括赋予其与人类同事平等地位、支付薪酬甚至开设银行账户。Anthropic 声明称这些讨论纯属推测，不认为 Claude 应享有与人类同等的地位或报酬；公司同时表示 AI 意识问题在科学界尚无共识，但福利考量与 AI 安全和对齐研究有关联。  
  IT之家·人工智能 · 2026-12-18 16:12

- [OpenAI 发布 GPT-Live-1.2 系统卡，评其生物化学能力为 High](<https://deploymentsafety.openai.com/gpt-live-1-2>)  
  OpenAI 发布 GPT-Live-1.2 与 GPT-Live-1.2 Quip 系统卡，将 GPT-Live-1.2 前端模型在 Preparedness Framework 下评为生物化学能力 High，网络安全与 AI 自我改进为 below High。  
  OpenAI：部署安全与系统卡（网页） · 2026-12-18 15:00

- [CGI同意以10亿美元收购Aubay](<https://www.itjuzi.com/merger/14698>)  
  Aubay是一家本土数字化 IT 服务商，面向银行、保险、能源、制造、通信等领域企业，提供业务与技术咨询、定制应用开发、系统测试、运维、网络安全、AI 落地等全链路数字化转型服务，覆盖信息系统从设计到上线运维的完整周期。企业坚持定制化…  
  IT桔子 · 2026-12-18 11:49

- [自进化 AI 的六种企业实践模式](<https://developers.googleblog.com/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/>)  
  Google 在 Project Chrysalis 第二篇中梳理了受治理的自进化 AI 在六类企业场景中的落地方式，包括 harness 进化、系统工程优化、网络安全防御、营销内容、销售漏斗和个性化知识图谱。文章强调把运行时 Agent 与离线治理闭环分离，用沙箱评测、多目标 Pareto 前沿和安全门控筛选候选改动，并给出 Terminal-Bench 2.0 上约 5% 的通过率提升等案例。  
  Google Developers Blog（RSS） · 2026-12-18 00:00

- [Frontier labs aren’t opening up AI chatbots for user safety testing](<https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/>)  
  AI safety researchers say they can't determine if chatbots are safe for users' mental health without more access from fr  
  TechCrunch · 2026-12-17 23:21

- [Defendify获得800万美元B轮融资](<https://www.itjuzi.com/investevent/14710191>)  
  Defendify是一家一体化网络安全服务商，主打面向缺少专职安全团队的中小企业的托管安全方案。平台整合托管检测响应 MDR、员工安全培训、钓鱼演练、漏洞扫描、渗透测试三大类安全能力，依托美国本土 7×24 小时 SOC，结合 AI…  
  IT桔子 · 2026-12-17 18:26

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [Scoop: House Dems hit with early pressure for AI crackdown](<https://www.axios.com/2026/12/14/ai-democrats-congress-guardrails-ad-safety-freeze>)  
  An AI safety group is going straight to the home districts of powerful incoming House Democrats with ads urging them…  
  Axios · 2026-12-14 18:00

- [The left wants AI to reshape America's national security agenda](<https://www.axios.com/2026/12/13/progressives-ai-arms-race-china-warren>)  
  Progressives helped erode Washington's bipartisan consensus on military intervention, support for Israel and free tra…  
  Axios · 2026-12-13 21:20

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
