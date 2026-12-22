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

- [Edge AI Daily 早报（12月22日）](<https://www.tmtpost.com/8248688.html>)  
  OpenAI以Voyager向筛选后的企业受控开放未发布GPT-Ada，GPT-6.3 Astra与GPT-Live-1.2把竞争推向推理交付与实时交互；Anthropic年化营收突破470亿美元，限制下一代Opus参与预训练研究，并…  
  钛媒体 · 2026-12-22 08:02

- [AI Scaler霸主启动招股，研发占比暴跌，亏损翻倍](<https://36kr.com/p/4121750482524038?f=rss>)  
  端侧AI芯片赛道再落一子。 12 月 21 日，曦华科技启动招股，计划全球发售 1160.25 万股 H 股，其中香港公开发售 58.02 万股，国际发售 1102.23 万股。发售价每股 38.88 港元，每手 100 股，入场费约 39  
  36氪 · 2026-12-21 20:59

- [江波龙发布首款 LPDIMM 内存：最少只需 1 颗 DRAM，工作功耗降低约 60%](<https://www.ithome.com/1/045/369.htm>)  
  IT之家 12 月 21 日消息，江波龙今日发布首款兼容标准 SODIMM 插槽形态的 LPDDR5 / 5x 可插拔内存产品 —— LPDIMM ，该产品面向新一代笔记本电脑、高性能 Mini PC 及端侧 AI 推理设备等低功耗、…  
  IT之家 · 2026-12-21 20:46

- [谷歌联手英伟达、苹果、英特尔增强 LiteRT 端侧推理](<https://www.ithome.com/1/043/801.htm>)  
  谷歌宣布携手英伟达、苹果、英特尔增强跨平台端侧推理运行时 LiteRT，新增 TensorRT RTX、Core AI、OpenVINO 三个桌面加速后端，开发者用同一套可移植 API 即可调用。  
  IT之家·人工智能 · 2026-12-18 07:24

- [MIT CSAIL 提出 LARS：压缩训练中间激活，让大模型在端侧微调](<https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217>)  
  MIT CSAIL 与哈佛团队提出 LARS 方法，把训练中的中间激活压缩成更简洁的表示，以降低端侧微调的内存峰值。相比主流 PEFT 技术，LARS 在 GPU 上仅用约 77% 的内存、CPU 上约 53%；在 Raspberry Pi 5 上以 128,000 上下文长度微调时比 LoRA 多省 9% 内存，但精度略低于 LoRA。该方法还可与注意力优化、层冻结和量化等工具叠加使用。  
  MIT News（RSS） · 2026-12-18 05:00

- [Lake Browser](<https://www.producthunt.com/products/lake-browser>)  
  Private iPhone browser where your data + AI stays on device  
  Product Hunt · English · 2026-12-17 13:21

- [英伟达遭大劫案，超7600万元芯片被盗/曝苹果CEO对AI进度不满/男子考驾照戴AI眼镜作弊多选题全错](<https://mp.weixin.qq.com/s?__biz=MjM5MjAyNDUyMA%3D%3D&mid=2651115531&idx=1&sn=087292b88852973974d8ee0b78096e24>)  
  APPSO · 2026-11-09 07:59

[返回面板](../README.md) · 第 1 / 1 页
