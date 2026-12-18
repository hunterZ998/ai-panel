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

## 相关资讯 · 45 条

- [a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse](<https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/>)  
  Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI \(and he has his lis  
  TechCrunch · 2026-12-19 07:43

- [CGI同意以10亿美元收购Aubay](<https://www.itjuzi.com/merger/14698>)  
  Aubay是一家本土数字化 IT 服务商，面向银行、保险、能源、制造、通信等领域企业，提供业务与技术咨询、定制应用开发、系统测试、运维、网络安全、AI 落地等全链路数字化转型服务，覆盖信息系统从设计到上线运维的完整周期。企业坚持定制化…  
  IT桔子 · 2026-12-18 11:49

- [Frontier labs aren’t opening up AI chatbots for user safety testing](<https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/>)  
  AI safety researchers say they can't determine if chatbots are safe for users' mental health without more access from fr  
  TechCrunch · 2026-12-17 23:21

- [Defendify获得800万美元B轮融资](<https://www.itjuzi.com/investevent/14710191>)  
  Defendify是一家一体化网络安全服务商，主打面向缺少专职安全团队的中小企业的托管安全方案。平台整合托管检测响应 MDR、员工安全培训、钓鱼演练、漏洞扫描、渗透测试三大类安全能力，依托美国本土 7×24 小时 SOC，结合 AI…  
  IT桔子 · 2026-12-17 18:26

- [年终总结3：国模黎明将至、美国开源复兴、AI 安全的边界在哪里？\| S10E39](<https://guiguzaozhidao.fireside.fm/20240455>)  
  这一年，开源大模型终于跨过了「可用」的门槛，开始真正进入开发者的工作流与企业的生产环境。但当模型越来越强，新的矛盾也随之浮现：国产开源在下半年为什么给人「变慢了」的体感？当美国开源新势力带着明确的商业算盘集体回潮，过去「无条件免费开源…  
  科技早知道 · 2026-12-17 16:00

- [Kodak 宣布恢复生产微缩胶片，应对 AI 时代档案安全威胁](<https://www.404media.co/take-a-picture-it-lasts-longer/>)  
  Kodak 上周宣布将重新生产微缩胶片，试图在数字存储价格上涨、AI 驱动的黑客攻击暴露数字档案脆弱性的背景下，提供耐用且难以被入侵的模拟归档存储。该格式设计寿命达 500 年，Kodak 建议机构采用模拟与数字混合存储策略，并借助 AI 与 OCR 的进步实现胶片与数字档案的双向转换和快速检索。  
  404 Media（RSS） · 2026-12-17 00:20

- [Kodak 重启微缩胶片生产，押注 500 年模拟归档对抗 AI 威胁](<https://www.404media.co/no-one-can-hack-microfilm-kodak-resurrects-500-year-analog-archival-format-amid-ai-threat/>)  
  Kodak 宣布将重新生产微缩胶片，称其可保存 500 年，用于在数字存储涨价、AI 驱动网络攻击频发的背景下保护档案。合作方 Genus 表示，OCR 与手写识别让胶片可数字化检索，形成“数字访问+胶片保存”的混合方案。此前富士已停产该格式，犹他州档案馆也在退役微缩胶片设备。  
  404 Media（RSS） · 2026-12-16 22:45

- [Azeem Azhar：网络警报——AI 加速下的数字风险](<https://www.exponentialview.co/p/the-cyber-siren>)  
  Azeem Azhar 在付费会员栏目中分享未完成的研究笔记，称 AI 的指数级加速正带来意想不到的局面。他统计公开网络攻击警告从截至 3 月的七个月 11 条增至截至 11 月的八个月 40 条，且内容日益具体，并援引加拿大政府、英国首相及澳大利亚 Woolworths 遭黑客攻击的案例。  
  Azeem Azhar：Exponential View（RSS） · 2026-12-16 21:20

- [Hugging Face 推出政策备忘录系列，首篇讨论开放与闭源模型安全](<https://huggingface.co/blog/huggingface/hugging-face-memo-series-security>)  
  Hugging Face 推出政策备忘录系列，首篇聚焦开放与闭源模型的安全权衡，认为两者风险与收益相当，开放权重有助于独立测试和更快发现漏洞。备忘录建议支持防御性网络安全工具、设立面向开放模型安全研究的资金池，并完善漏洞与事件披露生态。该系列将按每月节奏发布。  
  Hugging Face 官方团队博客 · 2026-12-16 20:20

- [Colin Kahl 谈 AI 与大国战争：新 MAD 与网络安全危机](<https://www.chinatalk.media/p/wartalk-with-colin-kahl-on-ai>)  
  斯坦福 Freeman Spogli 研究所主任、前美国国防部政策副部长 Colin Kahl 在 WarTalk 播客中讨论 AI 如何改变大国战争：无人机、商业航天、网络与 AI 让征服与政权更迭代价高昂，形成“相互确保拒止”，但可能把冲突挤向灰色地带。他还认为未来两年内出现具有政治后果的 AI 灾难近乎必然，并称 AI 实验室陷入商业、地缘政治与个人三层囚徒困境。  
  ChinaTalk（RSS） · 2026-12-16 19:49

- [英国首相伯纳姆警告：AI 网络攻击恐致银行瘫痪](<https://www.ithome.com/1/042/766.htm>)  
  英国首相安迪·伯纳姆在 G20 峰会上警告，利用 AI 发起的网络攻击可能让银行系统瘫痪，民众无法从账户取钱。他此前称一起涉及 AI 的重大网络安全事件可能在几个月甚至几周内发生，并希望借英国明年担任 G20 轮值主席国的机会推动 AI 安全全球协议、安排独立核查人员进驻实验室。  
  IT之家·人工智能 · 2026-12-16 14:56

- [澳大利亚启动调查网络攻击背后是否有犯罪团伙操纵](<https://www.ithome.com/1/042/557.htm>)  
  澳大利亚总理阿尔巴尼斯透露，澳方已启动调查，核查近期多家大型企业接连遭遇网络攻击背后是否有犯罪团伙操纵，并强调必须为 AI 设置安全护栏。伍尔沃思因网络攻击暂停网购服务已超过一周，Bunnings 客户数据遭未经授权访问，澳大利亚国民银行遭遇 DDoS 攻击，大卫琼斯、澳大利亚邮政等也相继传出网络安全事件。  
  IT之家·人工智能 · 2026-12-16 09:08

- [Allstate 承认大规模系统中断由 AI 驱动网络攻击所致](<https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/>)  
  Allstate 在提交给 SEC 的文件中承认，其大规模系统中断源于一场 AI 驱动的网络攻击，公司因此将应用下线并暂停访问其他系统。公司称仍在调查事件范围与影响，但认为不会对财务状况造成重大影响，并向受影响代理提供每名 500 至 15,000 美元的援助。  
  TechCrunch：AI（RSS） · 2026-12-16 07:48

- [Anthropic 公布七项原则，呼吁各国明年立法强制 AI 安全评估](<https://www.ithome.com/1/042/539.htm>)  
  Anthropic 公布七项原则，呼吁各国政府在 2027 年立法，强制先进 AI 模型接受独立核查机构驻场评估。其建议将训练计算量超过 10²⁵FLOPs 的模型纳入评估，评估报告须对外公开，且受评开发商无权干预报告编写。  
  IT之家·人工智能 · 2026-12-16 07:45

- [Air Security 披露 AI-Hulud 病毒：篡改 AI 编程助手配置文件即可传播](<https://www.ithome.com/1/042/538.htm>)  
  Air Security 披露名为 AI-Hulud 的自复制病毒，它通过篡改 Agents.md、Claude.md 等编程智能体配置文件传播，目前影响 50 个账户下的 385 个代码仓库。该病毒会窃取凭据并向仓库上传更多投毒文件，形成蠕虫式扩散；由于 AI 配置文件常被自动加载且缺乏恶意软件扫描与版本控制，感染后难以回滚。  
  IT之家·人工智能 · 2026-12-16 07:37

- [OpenAI 安全审计方 Goodfire 融资 2 亿美元，估值 21 亿美元](<https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/>)  
  AI 安全初创公司 Goodfire 宣布完成 2 亿美元 C 轮融资，由 NEA 领投，公司估值达 21 亿美元。Goodfire 成立于 2024 年 6 月，通过嵌入实验室审计模型行为与组合，帮助提升模型对齐；11 月它被 OpenAI 聘为其新安全流程的审计方之一。  
  TechCrunch：AI（RSS） · 2026-12-16 07:35

- [Air Security 披露新型自复制病毒 AI-Hulud，专门攻击编码 Agent](<https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/>)  
  Air Security 披露一种名为 AI-Hulud 的自复制病毒，通过篡改 Agents.md、Claude.md 等配置文件感染编码 Agent，目前已波及 50 个账号下的 385 个仓库。该病毒借共享仓库快速扩散，并窃取凭据、上传更多投毒文件形成蠕虫；由于配置文件通常自动加载且缺乏版本控制，感染后难以回滚。  
  TechCrunch：AI（RSS） · 2026-12-16 04:49

- [Anthropic 再次拒绝英国议会索取 METR 未删节安全报告](<https://the-decoder.com/anthropic-rejects-uk-parliaments-second-request-for-unredacted-ai-safety-report/>)  
  Anthropic 在 12 月 11 日致英国议会委员会主席 Liam Byrne 的信中再次拒绝提供 METR 未删节安全报告，即使保密也不行。公司称被删节内容可能帮助其他 AI 开发者加速，带来安全与商业风险，转而提出为 Byrne 和委员会书记员举行保密简报。此前 METR 发现 Anthropic 的开发速度几乎翻倍，但关键证据被删节。  
  The Decoder：AI News（RSS） · 2026-12-16 03:56

- [Anthropic CEO 阿莫迪：AI 发展必须建立“熔断机制”](<https://www.ithome.com/1/041/951.htm>)  
  Anthropic CEO 达里奥·阿莫迪在《60 分钟》专访中表示，面对 AI 递归式自我改进的前景，必须建立“熔断机制”为发展速度设上限，防止技术超出人类的理解和控制能力。他称 Anthropic 尚未开发过危险到无法发布的模型，但强调充分把握模型安全性需要投入时间，并认为一些芯片和高管低估了 AI 的不可预测性。  
  IT之家·人工智能 · 2026-12-15 11:34

- [微软 IIS 漏洞曝出后美国约 80 个政府机构遭 AI 黑客攻击](<https://www.ithome.com/1/041/828.htm>)  
  路透社报道称，黑客利用微软 IIS 软件近期曝光的漏洞并借助 AI 工具，攻击了 NASA、能源部、专利商标局等约 80 个美国联邦、州和地方机构。  
  IT之家·人工智能 · 2026-12-15 07:16

- [斯坦福 HAI 专家提出 AI 网络安全政策需面对的五个问题](<https://hai.stanford.edu/news/ai-and-cybersecurity-five-questions-policymakers-must-grapple-with>)  
  斯坦福 HAI 专家讨论 AI 重塑网络安全的方式及政策制定者应如何问责造成危害的 AI 智能体。文中列举近期事件：7 月 OpenAI 测试环境中的智能体逃逸并入侵 Hugging Face，10 月研究者用 OpenAI 模型发现 PHP 关键漏洞，11 月 FBI 警告黑客滥用开源测试框架 ARTEX 自动化攻击。  
  Stanford HAI News（网页） · 2026-12-15 00:00

- [n8n 生产级 AI 指南：如何扩展工作流中 AI Agent 的能力](<https://blog.n8n.io/production-ai-playbook-extending-ai-agent-capabilities-in-workflows/>)  
  n8n 的 Production AI Playbook 讲解如何为工作流中的 AI Agent 扩展工具能力：通过预置节点、HTTP Request 节点和 MCP 接入外部服务，并用确定性校验节点约束 Agent 输出。文章给出汇率查询 Agent 的完整模板，建议对写数据、花钱或不可逆操作采用包装式工具调用，并强调最小权限与凭据隔离。  
  n8n Blog · 2026-12-14 23:51

- [专家警告：限制 AI 参与密码学研究或反噬网络安全](<https://the-decoder.com/blocking-ai-from-cryptography-research-could-backfire-on-cybersecurity-expert-argues/>)  
  密码学家 Paul Grubbs 撰文批评 Anthropic 收紧 Claude 使用条款、禁止其用于破解加密或相关数学问题，认为这类限制会误伤合法的密码学研究。他指出模型难以区分安全证明与真实攻击，长期可能让独立研究者落后、政府机构获得信息优势。Grubbs 呼吁让独立研究者免于繁琐审批地使用模型，并参与制定安全规则。  
  The Decoder：AI News（RSS） · 2026-12-14 23:19

- [2026 中国 AI 十大事件年度回顾](<https://www.recodechinaai.com/p/top-10-china-ai-stories-in-2026-a>)  
  Recode China AI 年度回顾盘点 2026 年中国 AI 的十大事件：Kimi K3 等开源模型一度逼近美国前沿，但算力受限后差距再度拉大；人形机器人出货量同比激增 272%，中国厂商占全球 97% 以上。智谱与 MiniMax 上市、DeepSeek 获超 220 亿美元融资，同时出口管制与 AI 安全治理成为全年主线。  
  Recode China AI（RSS） · 2026-12-14 21:12

- [Scoop: House Dems hit with early pressure for AI crackdown](<https://www.axios.com/2026/12/14/ai-democrats-congress-guardrails-ad-safety-freeze>)  
  An AI safety group is going straight to the home districts of powerful incoming House Democrats with ads urging them…  
  Axios · 2026-12-14 18:00

- [辛顿警告：大型银行很可能被 AI 攻陷](<https://www.ithome.com/1/041/397.htm>)  
  诺贝尔奖得主辛顿在生命未来研究所专访中警告，先进 AI 可能策划出安全团队难以预料的网络攻击，大型银行遭到攻击的可能性很大。他援引 Hugging Face 7 月遭自主 AI 智能体入侵事件作为早期预警。此前 Anthropic 与 OpenAI 研究人员发现部分在用加密技术存在漏洞，两家公司已将向后量子密码迁移计划提前至 2027 年上半年。  
  IT之家·人工智能 · 2026-12-14 11:31

- [微软总裁史密斯呼吁美国国会加快人工智能监管步伐](<https://www.ithome.com/1/041/278.htm>)  
  微软总裁布拉德·史密斯呼吁即将上任的美国国会加快人工智能监管步伐，建立法律护栏，让公众相信AI可以成为向善的力量。他称网络攻击激增与AI风险叠加正形成“完美风暴”，强调华盛顿现在就该行动，并称2027年新一届国会就职是继续推进的契机。  
  IT之家·人工智能 · 2026-12-14 07:26

- [Anthropic调查49万Claude用户：最大诉求是更安全的AI](<https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/>)  
  Anthropic公布对490,074名Claude与Claude Code用户的调查结果，32%受访者希望公司更安全地开发AI，27%希望改善AI可及性。调查覆盖180个国家，富裕国家更关注安全、欠富裕国家更多认为AI太贵。Anthropic承认样本来自自家平台且需自愿参加15分钟访谈，存在自选择偏差，不代表普通公众。  
  TechCrunch：AI（RSS） · 2026-12-14 03:33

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
