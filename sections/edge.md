# 端侧 AI

[返回面板](../README.md) · 第 1 / 1 页

## 赛道研究

**端侧模型的可用性要按设备和任务评估**　本地推理能缩短部分任务的响应时间，并让数据留在设备上。设备内存、持续功耗和更新成本决定这种收益能否稳定交付。

验证　在目标机型上同步测量首响、连续运行功耗和内存峰值。

出处　AI策略组-本周三知-20261018.docx，第 8 段

### 端侧小模型成为工具调用组件

Tether于11月11日发布0.8B BotPsy工具调用模型，开放Apache 2.0权重；官方同时说明它会出错，面向研究教育，不适用于安全关键、高风险自动决策，以及金钱、个人信息和健康等敏感应用。

**判断**　若本地小模型能稳定完成工具链，应用机会可能集中在权限管理、工具接入与失败恢复。

**验证**　在真实设备和授权环境测试连续任务成功率、联网依赖、耗电、内存与延迟，并记录误操作后的恢复或撤销能力。

[QVAC BotPsy官方说明](<https://qvac.tether.io/blog/on-device-ai-agent-botpsy>) · [AgentFloor: How Far Up the Tool Use Ladder Can Small Open-Weight Models Go?](<https://arxiv.org/html/2605.00334v1>) · [Anthropic：Building Effective Agents](<https://www.anthropic.com/engineering/building-effective-agents>)

## 相关资讯 · 7 条

- [端侧多模态，让智能离人更近的学科](<https://36kr.com/p/4097643354080263?f=rss>)  
  大模型的下一场竞争，会发生在手机里。 过去两年，人们对人工智能的所有体验几乎都由云端供给：你在屏幕上敲下一句话，指令穿过网络抵达千里之外的数据中心，图形处理器算完后再把结果传回。每一次对话都在实时消耗算力，用户越多，云端账单拉得越长，这也是  
  36氪 · 2026-12-04 21:40

- [从千亿到几十亿参数，面壁智能解读端侧普惠AI的两条交叉曲线](<https://36kr.com/p/4097558965191685?f=rss>)  
  12月1日至4日，2026企业家博鳌论坛系列活动在海南博鳌举行。作为系列活动之一，以“AI赋能 质效双升”为主题的2026人工智能与产业数字化创新论坛于2日举行。论坛期间，面壁智能副总裁周树峰表示，密度定律推动智能从云端走向端侧，智能普惠的  
  36氪 · 2026-12-04 16:47

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [我国 AI 核心产业规模超 1.2 万亿元，企业数量超 6600 家](<https://www.ithome.com/1/035/412.htm>)  
  据央视新闻报道，"人工智能 + 制造"专项行动实施以来，我国人工智能核心产业规模超过 1.2 万亿元，企业数量超过 6600 家。规上制造业企业人工智能技术应用普及率超 30%，人形机器人整机产品超 400 款，AI 手机、AI 电脑等智能终端上半年出货量超一亿台。工业和信息化部将持续推动攻坚高端芯片、底层算法等关键核心技术，并前瞻布局类脑智能、世界模型等前沿技术。  
  IT之家·人工智能 · 2026-12-02 08:42

- [NVIDIA 在 GTC D.C. 推出 OpenShell 沙箱运行时并扩展本地 AI 系统](<https://blogs.nvidia.com/blog/local-ai-openshell-rtx-spark-gtc-dc/>)  
  NVIDIA 在 GTC Washington, D.C. 发布 OpenShell 开放安全智能体运行时，通过沙箱和用户自定义安全策略限制 Agent 权限，将进入 Perplexity 的 Portable Computer（本周稍晚 beta）和 ServiceNow 的 Arc 桌面 Agent。  
  NVIDIA Blog（RSS） · 2026-12-01 18:00

- [Arm 演示端侧实时语音翻译：Qwen3-TTS、Phonon-31M 等模型组合运行在手机与树莓派上](<https://huggingface.co/blog/Arm/edge-ai-in-wonderland>)  
  Arm 作者在 Arm Create 深圳演示了一个完全离线运行的实时语音翻译应用，由四段流水线组成：Silero VAD 检测语音、Parakeet TDT 0.6B 做 25 种欧洲语言的语音识别、腾讯 Hy-MT2 1.8B 以 2-bit 量化用 600 MB 内存翻译 33 种语言、再由 Qwen3-TTS 0.6B 或 Gradium Phonon-31M 合成语音。Qwen3-TTS 0.6B Custom Voice 在三星 Galaxy S26 上用单个 Arm CPU 核配合 SME2 加速实现…  
  Hugging Face 社区博客 · 2026-11-30 19:16

- [英伟达遭大劫案，超7600万元芯片被盗/曝苹果CEO对AI进度不满/男子考驾照戴AI眼镜作弊多选题全错](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115531&idx=1&sn=087292b88852973974d8ee0b78096e24>)  
  APPSO · 2026-11-09 07:59

[返回面板](../README.md) · 第 1 / 1 页
