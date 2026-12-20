## Hi there 👋

<!--
**itcast-Fff/itcast-Fff** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<!-- decision-science-lab:begin -->
## 应用统计 · 数据科学与 AI Agent

我关注两个问题。业务指标的变化能否用数据解释？模型给出的结论能否逐步核对？下面的项目使用公开数据，支持 CPU 本地复现。

### [多轮 Agent · 对话、工具与故障恢复](https://github.com/itcast-Fff/decision-science-lab/tree/main/journey)

用公开对话验证模型能否记住用户要求，结合本地时刻表和模拟回执检验最终操作。支持 CPU 实时推理及离线回放。

| 方向 | 项目和结果 |
| :--- | :--- |
| [多轮评测](https://github.com/itcast-Fff/decision-science-lab/blob/main/journey/EVALUATION.md) | MultiWOZ 2.2 的 489 段对话中，规则方案有 246 段终态完全正确，完整方案为 291 段。提供逐轮回放、消融和按对话配对的区间估计。 |
| [工具规划](https://github.com/itcast-Fff/decision-science-lab/blob/main/journey/results/compact_plan_summary.csv) | 32 个固定模拟案例共 168 步。改用状态摘要、工具名与示例后，本地 Qwen 需要程序纠正的工具建议从 127 次降到 26 次。 |
| [执行与恢复](https://github.com/itcast-Fff/decision-science-lab/blob/main/journey/tools.py) | 查车、报价、确认、模拟写入、回查和核验。SQLite 记录检查点和幂等键，覆盖超时、过期与回执丢失。对话预测条件下有 204/271 个任务通过最终凭证核验。 |
| [中文订单追问](https://github.com/itcast-Fff/decision-science-lab/tree/main/field_agent) | 连续追问月份、州和指标，支持贡献分解及只读 SQL 核对。Olist 订单上的 54 组四轮模板均通过回归测试。 |

[本机演示与复现](https://github.com/itcast-Fff/decision-science-lab/tree/main/journey) · [给其他模型打分](https://github.com/itcast-Fff/decision-science-lab/blob/main/agent_eval/score_dialogues.py) · [故障消融](https://github.com/itcast-Fff/decision-science-lab/blob/main/journey/results/faults.csv) · [测试](https://github.com/itcast-Fff/decision-science-lab/tree/main/journey_tests)

### [数据与 Agent 工作台](https://github.com/itcast-Fff/decision-science-lab/blob/main/LAB.md)

[下载项目](https://github.com/itcast-Fff/decision-science-lab/archive/refs/heads/main.zip) · [Windows 与 CPU 复现](https://github.com/itcast-Fff/decision-science-lab/blob/main/LAB.md) · [自动化测试](https://github.com/itcast-Fff/decision-science-lab/tree/main/lab_tests)

| 方向 | 作品 | 离线结果 |
| :--- | :--- | :--- |
| 数据分析 | [电商履约诊断](https://github.com/itcast-Fff/decision-science-lab/tree/main/delivery_risk#月度服务结果诊断) | 复核 19 个月的订单，发现 2018 年 3 月有 168 单在承诺日当天签收。按自然日统计，晚到率从 21.36% 修正为 18.96%。 |
| 数据科学 | [随机实验设计与复盘](https://github.com/itcast-Fff/decision-science-lab/tree/main/experiment_lab) | 对 6.4 万名客户进行实验分析。2,000 次 A/A 模拟中，四次查看遇显著即停的误报率为 11.70%，校正后为 3.05%。 |
| Agent 评测 | [财报工具调用与错误分析](https://github.com/itcast-Fff/decision-science-lab/tree/main/agent_eval) | 140 道 FinQA 单步题，计算器组答对 57 道，增加参数和年份检查后答对 66 道。轻量分类器配合计算器答对 72 道。 |
| Agent 应用 | [订单分析助手](https://github.com/itcast-Fff/decision-science-lab/tree/main/field_agent) | 中文提问后执行只读 SQL，核对环比与各州贡献并导出简报。自编回归题中完成 28/30 道可答题，拦截 12/12 道范围外请求。 |
| 检索增强问答 | [企业财报证据检索](https://github.com/itcast-Fff/decision-science-lab/tree/main/report_rag) | 在 FinQA 开发集 883 题上比较 6 种方案，页内 Recall@3 从 BM25 的 69.36% 升至 84.49%。去掉结构等特征后降至 74.29%。 |

### [更多数据科学与算法项目](https://github.com/itcast-Fff/decision-science-lab)

| 项目 | 数据与方法 | 主要发现 |
| :--- | :--- | :--- |
| [Delivery Risk · 电商履约预警](https://github.com/itcast-Fff/decision-science-lab/tree/main/delivery_risk) | SQL · 逻辑回归 · 梯度提升树 · 滚动回测 | 33,368 笔订单，每日复核约 10%。同样的 3,400 个名额，逻辑回归命中 663 笔到期未见签收的订单，比线路规则多 115 笔。 |
| [Metric Lens · 中文问数助手](https://github.com/itcast-Fff/decision-science-lab/tree/main/metric_lens) | Qwen2.5 · llama.cpp · 约束解码 · SQLite | 在 CPU 上比较 6 种方案。自编回归集上答对 87/90 道可答题，3 道请求澄清，另拦下 30 道范围外请求。提供本地网页和逐题记录。 |
| [短视频推荐 · 序列与多任务精排](https://github.com/itcast-Fff/decision-science-lab/tree/main/recommender/experiments) | KuaiRand · 双塔 · SASRec · MMoE · PLE | 固定双塔候选，给 LightGBM 增加 SASRec 分数，长观看 NDCG@5 从 0.3361 升至 0.3493。11 组对照覆盖位置编码与任务门控。 |
| [搜索广告 · 点击后转化预估](https://github.com/itcast-Fff/decision-science-lab/tree/main/sponsored_search/experiments) | 阿里妈妈 · DIN · DeepFM · 概率校准 | 47.8 万条点击，14 组对照。验证集选中的树与均值池化融合将测试 LogLoss 从 0.081581 降到 0.081401，与 DIN 融合的差值区间跨零。 |
| [增长投放 · 人群与内容选择](https://github.com/itcast-Fff/decision-science-lab/tree/main/growth) | 6.4 万人随机实验 · Python · AIPW | 相同覆盖率下，个性化策略较随机触达每千人估计多 6.77 人访问。仅更换内容的收益尚不确定。 |
| [搜索体验 · 点击率差异排查](https://github.com/itcast-Fff/decision-science-lab/tree/main/search) | 40 万条搜索事件 · SQL · 指标分解 | 从整次会话改为首次搜索窗口，两组点击率差距从 49.57 缩至 25.10 个百分点。 |
| [内容治理 · 有限审核容量](https://github.com/itcast-Fff/decision-science-lab/tree/main/moderation) | 5,574 条短信 · 文本分类 · 风险估计 | 固定阈值时，复核上限从 3% 提至 5% 未改变本批结果。人工判断质量会改变策略选择。 |

[体验中文问数助手](https://github.com/itcast-Fff/decision-science-lab/tree/main/metric_lens#在本机体验) · [推荐与广告 CPU 复现指南](https://github.com/itcast-Fff/decision-science-lab/blob/main/CPU.md) · [下载三个决策案例的离线看板](https://github.com/itcast-Fff/decision-science-lab/raw/main/dashboard.html) · [数据决策案例复现](https://github.com/itcast-Fff/decision-science-lab#复现)

推荐与广告项目均在 CPU 上训练，提供三次训练的逐次结果与用户配对区间。案例使用公开历史数据与 AI 辅助开发。所有结果均为离线估计或情景测算。
<!-- decision-science-lab:end -->
