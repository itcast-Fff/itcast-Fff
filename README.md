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
## 应用统计 · 推荐算法与广告预估

我关注短视频推荐、搜索广告和产品实验。项目结合机器学习与统计评估，记录模型收益、运行成本和适用条件。

### [Decision Science Lab](https://github.com/itcast-Fff/decision-science-lab)

| 项目 | 数据与方法 | 主要发现 |
| :--- | :--- | :--- |
| [短视频推荐 · 召回到重排](https://github.com/itcast-Fff/decision-science-lab/tree/main/recommender) | KuaiRand · PyTorch 双塔 · LightGBM · C++17 | 随机曝光候选池中，加入精排后长观看 NDCG@5 从 0.3220 升至 0.3361。重排可把前五项的平均主标签数从 3.81 增至 4.31。 |
| [搜索广告 · 点击后转化率](https://github.com/itcast-Fff/decision-science-lab/tree/main/sponsored_search) | 阿里妈妈 · DeepFM · 概率校准 | 47.8 万条点击按时间切分。测试日 AUC 为 0.6843，校准后预测成交总数与实际之比为 0.9985。 |
| [增长投放 · 人群与内容选择](https://github.com/itcast-Fff/decision-science-lab/tree/main/growth) | 6.4 万人随机实验 · Python · AIPW | 相同覆盖率下，个性化策略较随机触达每千人估计多 6.77 人访问。仅更换内容的收益尚不确定。 |
| [搜索体验 · 点击率差异排查](https://github.com/itcast-Fff/decision-science-lab/tree/main/search) | 40 万条搜索事件 · SQL · 指标分解 | 从整次会话改为首次搜索窗口，两组点击率差距从 49.57 缩至 25.10 个百分点。 |
| [内容治理 · 有限审核容量](https://github.com/itcast-Fff/decision-science-lab/tree/main/moderation) | 5,574 条短信 · 文本分类 · 风险估计 | 固定阈值时，复核上限从 3% 提至 5% 未改变本批结果。人工判断质量会改变策略选择。 |

[算法项目 CPU 复现指南](https://github.com/itcast-Fff/decision-science-lab/blob/main/CPU.md) · [下载三个决策案例的离线看板](https://github.com/itcast-Fff/decision-science-lab/raw/main/dashboard.html) · [数据决策案例复现](https://github.com/itcast-Fff/decision-science-lab#复现)

案例使用公开历史数据与 AI 辅助开发。所有结果均为离线估计或情景测算。
<!-- decision-science-lab:end -->
