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
## 应用统计 · 数据科学与算法

我用统计建模和机器学习研究电商履约、推荐排序、搜索广告与产品实验，也在探索如何让本地大模型回答能用 SQL 核对的业务问题。

### [Decision Science Lab](https://github.com/itcast-Fff/decision-science-lab)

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
