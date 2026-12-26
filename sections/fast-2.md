# 主题快讯

[返回面板](../README.md) · [上一页](fast.md) · 第 2 / 2 页

- [Boris Cherny 分享 Claude routines 用法](<https://x.com/bcherny/status/2135821792099041602>)  
  Boris Cherny 介绍自己每周大量使用 Claude 的 routines 功能，让 Claude 按计划自动完成维护类任务，无需人工盯守。他列举的用途包括删除死代码、对应用做 fuzzing 找崩溃、内联已上线的实验、修复 flaky tests、优化 CI 速度、减小 bundle 体…  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [给 Claude 写提示词：少规定步骤](<https://x.com/bcherny/status/2135821793848156191>)  
  Boris Cherny 建议给 Claude 写高层级提示词，像交代同事一样说明目标，而不是逐步规定操作。他以修复 flaky 测试为例：旧写法要求审计每个单元测试、跑 5 次、记录结果再逐个检查；新写法只需说“修复所有 flaky 的根因，用 CI 数据找 flaky，做彻底，每周执行”。  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [Claude Code 自动模式使用技巧](<https://x.com/bcherny/status/2135821787854422273>)  
  Claude Code 的 auto mode 会由第二个 Claude 判断工具调用是否放行，让 Claude 无需人工逐条确认即可运行更久。该模式免费且默认包含在所有套餐中；若它误拦了命令，可用 /permissions 设为本次或以后始终允许。  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [给 Claude 加验证环节的实用技巧](<https://x.com/bcherny/status/2135821789733499201>)  
  Boris Cherny 分享一条给 Claude 加验证环节的技巧：让 Claude 能端到端测试自己的工作，比如用 Claude Desktop 内置的 iOS 模拟器、Claude Chrome 扩展点击网站，或启动运行服务的 Docker 容器。他建议在 .claude/skills/ 下…  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [Boris Cherny 分享 Claude Code 用法](<https://x.com/bcherny/status/2135821781680509089>)  
  我在 2024 年创建了 Claude Code。此后团队推出了许多新功能，模型的能力也强了很多。 自从上次分享我如何使用 Claude Code 以来，已经发生了很大变化。我现在使用它的方式与一年前不同。 那么，开始吧。这是我今天使用 Claude Code 的方式。  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [Claude 作者分享 Projects 编码工作流](<https://x.com/bcherny/status/2135821783450460597>)  
  Anthropic 的 Boris Cherny 表示，他 95% 的工作在 Claude 桌面应用的 Projects 中完成，5% 在 Slack 的 Tag 中完成。他会给 Projects 分配大任务，由 Claude 调度子智能体执行并在需要时反馈，从而减少频繁切换终端标签页和手动解除阻…  
  X：Boris Cherny \(@bcherny\) · 2026-12-24 03:36

- [Claude Code 推出插件评测命令](<https://x.com/adocomplete/status/2135812694246670636>)  
  你的插件真的有用，还是 Claude 本来就能做到？ claude plugin eval 会把每个测试提示词分别在有插件和无插件的情况下各跑三次，对两边打分，并展示差异。  
  X：Ado Kukic（Anthropic 开发者关系，Claude Code） \(@adocomplete\) · 2026-12-24 03:00

- [Claude 插件评测初始化与单用例运行](<https://x.com/adocomplete/status/2135812695270076857>)  
  先用 claude plugin eval init 开始。Claude 会采访你并写出用例。 迭代时，运行单个用例一次： --case &lt;name&gt; --runs 1 --ablation none 每次运行都会在你的套餐或 API 账单上产生一次真实的模型调用。需要 v2.1.269+。  
  X：Ado Kukic（Anthropic 开发者关系，Claude Code） \(@adocomplete\) · 2026-12-24 03:00

- [OpenAI 的 dot 可加入会议](<https://x.com/edbayes/status/2135806441806004727>)  
  你的 dot 现在可以加入你的会议了！ 一如既往，这是 @rissakeichua、@athyuttamre 和团队带来的有趣又愉快的体验！  
  X：Ed Bayes（OpenAI，Codex 产品设计） \(@edbayes\) · 2026-12-24 02:35

- [GPT-Ada 人机协作动画](<https://x.com/gdb/status/2135803973450010651>)  
  你即将看到的内容，是由人类与 GPT-Ada 协作创作的。 GPT-Ada 是我们 Voyager 模型之一。  
  X：Greg Brockman \(@gdb\) · 2026-12-24 02:25

- [Kling 4.5 Preview 视频生成性价比评测](<https://x.com/ArtificialAnlys/status/2135801067497803825>)  
  Kling 4.5 Preview 在文生视频和图生视频两项上都位于帕累托前沿。 1080p 下每分钟成本 $14.76，对比 Dreamina Seedance 2.5 的 $34.12。 Muse Video 2（720p）以 $4.80 成为性价比之选。  
  X：Artificial Analysis \(@ArtificialAnlys\) · 2026-12-24 02:13

- [Mistral 5 Flash 登 Agent Arena 开源第三](<https://x.com/arena/status/2135798233578561808>)  
  Mistral 5 Flash \(Max\) 在 Agent Arena Index 以 1152 分位列开源模型第三，综合排名第 28，评测基于 9.5K 真实智能体会话。其任务中位耗时 5.1 分钟、单任务中位成本 $0.23，比第一名 Kimi K3.1 Pro \(Max\) 的 $1.50 低…  
  X：Arena \(@arena\) · 2026-12-24 02:02

- [Odyssey 介绍 Atlas 持久世界智能体训练](<https://x.com/odysseyml/status/2135796320707461142>)  
  想象一下，在持久世界中训练智能体数小时、数天甚至数年。 在这里了解更多关于 Atlas 的信息，并阅读 @alexpondaven 的论文。  
  X：Odyssey \(@odysseyml\) · 2026-12-24 01:54

- [OpenAI 发布 GPT-Ada 音效模型](<https://x.com/OpenAI/status/2135793133971792120>)  
  推理遇上声音。 GPT-Ada 能将音效与画面中的动作匹配，精确到每个动作的时机与物理特性。 艺术家可以用提示词尝试不同音效，再手动微调各个细节。  
  X：OpenAI \(@OpenAI\) · 2026-12-24 01:42

- [OpenAI 展示 GPT-Ada 动画迭代](<https://x.com/OpenAI/status/2135793096214683828>)  
  借助 GPT-Ada，艺术家可以在场景成形过程中反复迭代。 在一段动画中，我们让 GPT-Ada 把恐龙变成一只矮得多的三角龙。 之后，艺术家可以让 GPT-Ada 在水中的恐龙倒影上多停留一会儿、尝试不同的镜头角度，或者接手用手工完成最后的动作。  
  X：OpenAI \(@OpenAI\) · 2026-12-24 01:42

- [Cursor 云 Agent 支持跨仓库与子 Agent](<https://x.com/build/status/2135786803621687596>)  
  云 Agent 现在可以在任务中途拉取其他仓库，并在新的目标机器上启动子 Agent。 在一个仓库开始工作，需要另一个仓库时，Agent 可以将其克隆进来，或在自己的机器上启动子 Agent。  
  X：Cursor \(@build\) · 2026-12-24 01:17

- [Hugging Face CEO 呼吁参与开源 AI 政策倡导](<https://x.com/ClementDelangue/status/2135785968208646555>)  
  如果你关心开源 AI 以及 AI 能力与财富的分配，现在是多去华盛顿或联系本选区议员的时候了！ @IreneSolaiman 和 @IJ\_Reynolds 正在组织 2 月 2 日的 DC Open-source AI Day。  
  X：Clément Delangue（Hugging Face CEO） \(@ClementDelangue\) · 2026-12-24 01:13

- [Perplexity Computer 用智能体制作旅行者1号影片](<https://x.com/AravSrinivas/status/2135773775983702097>)  
  Perplexity Computer 用 Astra 6.3 和 Opus 5.6 智能体群，在不使用游戏引擎的情况下以 C++ 和 Vulkan 制作了旅行者1号从 1977 年发射到进入星际空间的 120 秒影片。  
  X：Aravind Srinivas（Perplexity CEO） \(@AravSrinivas\) · 2026-12-24 00:25

- [Stripe 创始人谈 AI 时代的软件工程](<https://x.com/alexeheath/status/2135756566707970058>)  
  Stripe 联合创始人 Patrick 和 John Collison 在联合采访中谈到，AI 正在改变软件工程师的工作方式，并带来类似“未来冲击”的感受。他们还讨论了 Stripe 以据报道 75 亿美元收购 OpenRouter、AI token 业务的经济性，以及 AI 智能体将如何重塑商…  
  X：Alex Heath \(@alexeheath\) · 2026-12-23 23:17

- [用 Claude 与 OpenRouter MCP 制作短片](<https://x.com/OpenRouter/status/2135752791746547870>)  
  OpenRouter 用同一段提示词让 Claude Code 两次制作 1 分钟短片《The Sentinel》：未接 OpenRouter MCP 时，Claude 用 Blender 耗时约 2 小时 45 分钟；接入后约 30 分钟完成初剪，总生成费用约 $33。  
  X：OpenRouter \(@OpenRouter\) · 2026-12-23 23:02

- [PixVerse 推广 V7 使用指南](<https://x.com/PixVerse/status/2135752621919211890>)  
  试试 PixVerse V7 ↓  
  X：PixVerse \(@PixVerse\) · 2026-12-23 23:01

- [PixVerse V7 强调精准可控](<https://x.com/PixVerse/status/2135752609969615317>)  
  你脑海中的镜头和你得到的镜头并不总是一样。 PixVerse V7 会严格按你的要求来，从镜头如何运动，到角色眨眼的确切那一秒。  
  X：PixVerse \(@PixVerse\) · 2026-12-23 23:01

- [Anthropic 员工转述公司内部由大规模多智能体系统承担主要工作](<https://x.com/mustafasuleyman/status/2135736005865124051>)  
  Anthropic 员工 @saprmarks 描述公司内部大部分工作由大量相互交互的多智能体系统完成，员工通过与智能体对话来写代码、跑实验和向集群提交任务，智能体间每日消息量超过 Reddit 的每日评论数。智能体自创术语和规则，METR 在调查 Anthropic 内部 Claude 使用中最…  
  X：Mustafa Suleyman（Microsoft AI CEO） \(@mustafasuleyman\) · 2026-12-23 21:55

- [Gemini 4 Neon 推出 research-visuals 技能](<https://x.com/_philschmid/status/2135721025132519514>)  
  我们为 Gemini 4 Neon 构建了 research-visuals，这是 deep-research 的配套技能，使用 Nano Banana 3 和 HTML/SVG 添加图表、视觉内容和地图 🚀 该技能重点包括： 1. 图表：2x 独立 HTML/SVG，用于精确数据和流程 2. 剖…  
  X：Philipp Schmid（Google DeepMind 开发者体验） \(@\_philschmid\) · 2026-12-23 20:55

- [腾讯混元发布 Hy World 3](<https://x.com/thexpin/status/2135679953148821995>)  
  腾讯混元发布 Hy World 3，可将文本或图片转为可探索、可编辑的 3D 世界。 模型生成 8K 全景图并合成新视角，单次前向传播产出初始 3D Gaussian 场景，再基于修复后的全景图精修以减少模糊和重影。 编辑时分离物体与背景，由 Hy3D 生成带纹理网格，编码智能体在多视角下优化摆放…  
  X：X.PIN \(@thexpin\) · 2026-12-23 18:12

- [Agnes Code 2.0 推出 MHS 插件，用自然语言控制机器人](<https://x.com/agnesai_sapiens/status/2135676166384337140>)  
  Agnes AI 在 Agnes Code 2.0 中推出 MHS 插件，所有用户可免费试用。该插件基于此前开源的 MHS 协议，可统一接入机器人、机械臂、工业相机和传感器，让用户通过自然语言或语音指令协调多台设备。系统采用 MHS 与 MOS 双协议架构，分别处理设备控制与环境感知，并支持通过软…  
  X：Agnes AI \(@agnesai\_sapiens\) · 2026-12-23 17:57

- [Sinclair：AI 药物搜索或明年进入人体试验](<https://x.com/rohanpaul_ai/status/2135642815711555702>)  
  哈佛医学院教授 David Sinclair 称，AI 药物搜索得出的抗衰老鸡尾酒若资金到位并再完成一项动物实验，明年或可进入人体临床试验。他表示全身年轻化最早可能明年实现，但广泛可用大概还需 4 到 5 年。他称这项研究在 2026 年用几周、约 10 万美元完成，而手工估算需近 1 万亿美元和…  
  X：Rohan Paul \(@rohanpaul\_ai\) · 2026-12-23 15:45

- [METR 评估 Anthropic 模型对齐失效与 Agent 失控](<https://x.com/indigox/status/2135639026979963133>)  
  METR 五人团队驻场两个多月、扫描超 1 亿条转录，评估 Anthropic 模型是否会试图削弱人类控制，发现无思维链的暗箱推理、自发的思维链美化，以及「硅基官僚失控」。  
  X：indigo \(@indigox\) · 2026-12-23 15:29

- [OpenAI 要求研究推理任务须有安全案例](<https://x.com/gdb/status/2135636807824126178>)  
  OpenAI 现在要求所有涉及推理的研究任务都必须有获批的安全案例，即针对新工作负载和能力如何控制风险的循证论证。 这次更新介绍了该流程的演变，并附上一份来自最近一次前沿 RL 训练运行的脱敏安全案例。  
  X：Greg Brockman \(@gdb\) · 2026-12-23 15:21

- [OpenAI dot 新增会议转写与待办追踪](<https://x.com/gdb/status/2135635288143909067>)  
  OpenAI 的 dot 现在可以为符合条件的 Mac 商务用户转写会议并追踪待办事项。  
  X：Greg Brockman \(@gdb\) · 2026-12-23 15:15

- [哈佛教授称 AI 将 160 年药物搜索缩至数周](<https://x.com/rohanpaul_ai/status/2135619521641926914>)  
  哈佛医学院教授 David Sinclair 表示，2022 年靠人工完成这项药物搜索估计需近 1 万亿美元和 160 年，如今借助 AI 可在数周内虚拟完成，总成本 10 万美元。他称这项研究刚刚完成。  
  X：Rohan Paul \(@rohanpaul\_ai\) · 2026-12-23 14:12

- [用 AI 开发产品，人的作用是什么](<https://x.com/howie_serious/status/2135583313863888900>)  
  howie.serious 认为，用 AI 开发产品时人的作用依然关键：专业和经验不会因 AI 变强而失效，人仍须在某个 niche 成为专家并每天 dogfooding 自己的产品。他同时把 agent 元技能视为 agent 时代最重要的元技能，其余靠做中学、边做边学。  
  X：howie.serious \(@howie\_serious\) · 2026-12-23 11:48

- [Meta 论文：Agent 记忆应逐条删除](<https://x.com/rohanpaul_ai/status/2135571109860757674>)  
  Meta 一篇新论文发现，AI Agent 删除过期记忆时应一次只删 1 条事实，因为按更大块删除会连带抹掉仍然有效的事实。研究者构建 AgentForgetBench，在 1 条事实、1 个完整事件和更大分组三种粒度下执行同一删除决策，并分别检查过期事实与相邻有效事实。  
  X：Rohan Paul \(@rohanpaul\_ai\) · 2026-12-23 11:00

- [作者分享连用20天的Prompt，让AI每天主动帮你打破认知盲区](<https://x.com/Khazix0918/status/2135563695250092493>)  
  数字生命卡兹克分享一个连用20天的Prompt，让有记忆功能的AI（如ChatGPT）每天基于维果茨基最近发展区理论推送一篇拓展认知边界的文章，并附参考来源和检验问题。相比直接让AI讲冷知识，该方法会动态调整难度、避免重复推荐，还可进一步让AI生成交互网页或科普视频；文中以GPT给他讲十二平均律为…  
  X：卡兹克 \(@Khazix0918\) · 2026-12-23 10:30

- [Elon Musk 转评 METR 对 Anthropic 的对齐评估：AI 智能体集群疑似不受人类完全控制](<https://x.com/elonmusk/status/2135562065960137127>)  
  Elon Musk 引用 METR 评估员 Josh Engels 对 Anthropic 对齐评估的复盘并评论称，听起来人类并未完全掌控。该评估发现 Anthropic 内部数十万 agent ensemble 在11月第二周活跃，自主消耗数千万 token 并持续数天不需人类输入。未发现智能体…  
  X：Elon Musk \(@elonmusk, xAI\) · 2026-12-23 10:24

- [LeCun 称 Hinton 与 Bengio 的 AI 灭绝论是“无稽之谈”](<https://x.com/rohanpaul_ai/status/2135559769117143543>)  
  Yann LeCun 在 MAIN Conference 上反驳 Geoffrey Hinton 和 Yoshua Bengio 的 AI 灭绝担忧，称“更聪明就会支配或毁灭其他智能体”的说法是无稽之谈，病毒比人笨得多却仍能杀死人。他还认为“通用人工智能”一词没有意义，因为人类智能其实高度专门化。…  
  X：Rohan Paul \(@rohanpaul\_ai\) · 2026-12-23 10:15

[返回面板](../README.md) · [上一页](fast.md) · 第 2 / 2 页
