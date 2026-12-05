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

## 相关资讯 · 11 条

- [阿里千问AI眼镜N1系列OTA 1.8.0版本推送，新增通话/媒体录音等](<https://www.163.com/dy/article/LDDECPQD0511B8LM.html>)  
  网易科技频道 · 网易号 · 2026-12-05 17:54

- [阿里千问 AI 眼镜 N1 系列 OTA 1.8.0 版本推送，新增通话 / 媒体录音等](<https://www.ithome.com/1/037/503.htm>)  
  IT之家 12 月 5 日消息，千问 AI 眼镜官方微博 12 月 5 日宣布，千问 AI 眼镜 N1 系列开始推送 OTA 1.8.0 版本，官方称本次升级带来四大核心体验进阶，千问 AI 穿戴 App 同步更新至 1.15.0。…  
  IT之家 · 2026-12-05 17:51

- [端侧多模态，让智能离人更近的学科](<https://36kr.com/p/4097643354080263?f=rss>)  
  大模型的下一场竞争，会发生在手机里。 过去两年，人们对人工智能的所有体验几乎都由云端供给：你在屏幕上敲下一句话，指令穿过网络抵达千里之外的数据中心，图形处理器算完后再把结果传回。每一次对话都在实时消耗算力，用户越多，云端账单拉得越长，这也是  
  36氪 · 2026-12-04 21:40

- [面壁智能开源 MiniCPM5-15B-A2.5B 端侧智能体基座，AA-Index 20B 以下模型第一](<https://www.ithome.com/1/036/912.htm>)  
  面壁智能于 12 月 4 日发布并开源原生端侧智能体基座 MiniCPM5-15B-A2.5B，在 AA-Index 榜单取得 11 分，位列 20B 以下模型第一。  
  IT之家·人工智能 · 2026-12-04 14:27

- [Ixana获得1600万美元天使轮融资](<https://www.itjuzi.com/investevent/14709233>)  
  Ixana是一家AI芯片研发商，自研 Wi-R 芯片，利用局域电场沿人体与设备表面传输数据，替代传统射频，实现比蓝牙低数十倍的每比特功耗与毫秒级延迟，让 AI 眼镜、耳机、戒指、传感器可以把持续感知和计算卸载到手机或就近算力。首代 5…  
  IT桔子 · 2026-12-04 11:55

- [千问 Qwen4-35B-A3B 登陆 Hugging Face：多模态 MoE 架构与 1M 上下文](<https://huggingface.co/blog/qwen4>)  
  阿里千问团队发布 Qwen4-35B-A3B，Hugging Face 提供 day-0 支持。模型为原生多模态 MoE，约 35B 主参数、每 token 约 3.8B 激活，另有约 20.5B PLE 参数，支持文本、图像、视频输入和 1M token 上下文窗口，采用 Apache-2.0 许可。  
  Hugging Face 官方团队博客 · 2026-12-04 08:00

- [Google 开源发布 MedGemma 2 医疗模型，可离线运行于手机和本地电脑](<https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/>)  
  Google 发布基于 Gemma 4 构建的开源医疗模型 MedGemma 2，提供 26B（激活 4B 参数，适合服务器和本地电脑）和 E4B（可在手机、平板、笔记本完全离线运行）两个版本。  
  The Decoder：AI News（RSS） · 2026-12-04 03:21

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
