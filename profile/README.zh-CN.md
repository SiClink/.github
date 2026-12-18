<h1 align="center">SiClink</h1>

<p align="center"><a href="./README.md">English</a> | <strong>简体中文</strong></p>

<p align="center">
  <strong>开放神经数据，构建脑机智能。</strong>
</p>

<p align="center">
  SiClink 致力于构建侵入式脑机接口（BCI）基础设施——通过开放高通量神经数据集、可复现解码基准与参考基线，连接大脑皮层信号与硅基智能。
</p>

<p align="center">
  <a href="https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters">
    <img alt="Hugging Face 数据集" src="https://img.shields.io/badge/dataset-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=111827">
  </a>
  <a href="https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge">
    <img alt="Kaggle 挑战赛" src="https://img.shields.io/badge/challenge-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=FFFFFF">
  </a>
  <img alt="聚焦方向：侵入式 BCI" src="https://img.shields.io/badge/focus-invasive%20BCI-111827?style=flat-square">
  <img alt="切入领域：视觉解码" src="https://img.shields.io/badge/domain-visual%20decoding-16A34A?style=flat-square">
</p>

<p align="center">
  <img src="assets/SiClink-framework.jpg" alt="SiClink 侵入式脑机接口框架" width="920">
</p>

<p align="center">
  <a href="#overview">概览</a> ·
  <a href="#releases">开放资源</a> ·
  <a href="#research">研究框架</a> ·
  <a href="#roadmap">路线图</a> ·
  <a href="#community">社区共建</a>
</p>

<a id="overview"></a>

## ✨ 概览

SiClink 致力于构建侵入式神经接口的信息 I/O 层，并发起 **Open Visual BCI Community（OVBC）**，以**视觉解码与重建**为切入点——这是一个具备高信息带宽与可量化评测体系、天然连接神经科学与现代 AI 的领域。

高质量侵入式神经记录采集成本高昂且极少公开，使绝大多数 AI 研究者、视觉科学家与系统工程师难以直接接触真实皮层信号。我们希望从**数据开放**进一步走向**研究共创**：持续向社区开放侵入式视觉皮层数据集、实验范式与可复现基线，让即使没有自有神经科学实验室的研究者与开发者，也能提出真实科学问题、验证新方法，并共同参与下一代数据集与实验设计。

| 🧬 侵入式神经数据 | 👁️ 视觉解码与重建 | 🤝 开放基准与共创 |
| --- | --- | --- |
| 来自柔性微电极阵列的高通量脉冲记录，具备单神经元毫秒级分辨率与跨天追踪能力。 | 可量化的视觉任务，覆盖编码、解码、重建、实时在线系统及未来的电刺激写入。 | 可复现的数据划分、开源基线与透明实验范式，与全球研究社区共同演进。 |

<a id="releases"></a>

## 🚀 开放资源

SiClink 当前已公开发布的数据集、活跃基准与参考代码仓库：

| 开放资源 | 内容说明 | 平台 | 状态 |
| --- | --- | --- | --- |
| [**小鼠视觉皮层神经放电数据集（v1）**](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters) | 128 通道侵入式小鼠视觉皮层在汉字视觉刺激下的脉冲放电记录。 | Hugging Face | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| [**小鼠视觉重建 BCI 挑战赛**](https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge) | 公开三任务基准，评测**未见字符重建**、**跨天泛化**与**单试次解码**能力。 | Kaggle | <img alt="Active" src="https://img.shields.io/badge/status-active-0B5FFF?style=flat-square"> |
| [**SiClink/mouse-visual-reconstruction-baseline**](https://github.com/SiClink/mouse-visual-reconstruction-baseline) | 视觉重建基准官方开源基线实现、数据加载与[评测标准（`SCORING.md`）](https://github.com/SiClink/mouse-visual-reconstruction-baseline/blob/main/SCORING.md)。 | GitHub | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| [**SiClink/neural-to-image-retrieval**](https://github.com/SiClink/neural-to-image-retrieval) | 早期基于公开神经数据的神经信号—图像检索工作，正基于 SiClink 侵入式视觉皮层数据持续迭代。 | GitHub | <img alt="Iterating" src="https://img.shields.io/badge/status-iterating-F59E0B?style=flat-square"> |

<a id="research"></a>

## 🧭 研究框架

我们的侵入式视觉 BCI 开放研究沿四个核心科学与工程阶段逐级演进：

| 阶段 | 核心问题 | 数据与范式重点 | 状态 |
| --- | --- | --- | --- |
| **1. 受控重建与泛化** | 未见视觉结构的重建、跨天神经表征漂移的克服，以及单试次低信噪比脉冲解码。 | 128 通道侵入式小鼠视觉皮层记录；受控汉字刺激下的未见字符 / 跨天 / 单试次划分。 | <img alt="Live" src="https://img.shields.io/badge/stage-live-16A34A?style=flat-square"> |
| **2. 复杂视觉与动态编码 / 解码** | 自然图像与动态视频序列的双向映射、时序动态建模，以及跨个体神经表征对齐。 | 自然图像与视频视觉刺激、更长跨天追踪的多动物队列，以及统一的编码 / 解码基准。 | <img alt="Next" src="https://img.shields.io/badge/stage-next-0B5FFF?style=flat-square"> |
| **3. 低延迟在线系统** | 严格延迟约束下的流式神经解码、在线脉冲分选与特征稳定性，以及实时系统验证。 | 连续流式记录数据、在线分选研究预览与延迟敏感的实时解码基准。 | <img alt="Planned" src="https://img.shields.io/badge/stage-planned-6366F1?style=flat-square"> |
| **4. 双向写入与行为验证** | 刺激—响应建模、刺激模式控制，以及闭环条件下的知觉功能验证。 | 刺激—响应数据集与行为学范式——*坚持读出先行、严格安全门控；仅在获得可重复的行为与安全验证后开放公开赛道。* | <img alt="Exploring" src="https://img.shields.io/badge/stage-exploring-6B7280?style=flat-square"> |

> **评测原则：** 坚持无信息泄漏的数据划分、可复现的开源基线与明确的对照评测，确保指标提升真正源于对神经信息的有效解码，而非数据集捷径。

<a id="roadmap"></a>

## 🗺️ 路线图

数据集与基准按季度节奏持续迭代发布，并随实验验证进展与社区反馈动态演进：

| 阶段 | 发布内容与演进方向 | 数据开放计划 | 状态 |
| --- | --- | --- | --- |
| **当前** | **小鼠视觉皮层数据集 v1 与视觉重建基准** — 128 通道侵入式视觉皮层记录、受控汉字刺激、Kaggle 三任务挑战赛与参考基线。 | **2026 Q4 起**：小鼠视觉皮层记录数据，[首批已开放](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters)。 | <img alt="Live" src="https://img.shields.io/badge/status-live-16A34A?style=flat-square"> |
| **下一阶段** | **动态视觉与实时解码** — 拓展至动态视频与自然视觉刺激、延迟敏感的实时解码基准、更长跨天追踪，以及基于 SiClink 数据更新的检索与解码基线。 | **2027 Q2 起**：计划逐步开放小鼠视觉皮层刺激数据。 | <img alt="Next" src="https://img.shields.io/badge/status-next-0B5FFF?style=flat-square"> |
| **后续规划** | **更高通道扩展与在线分选预览** — 提升通道通量与多动物队列规模，同步发布实验性在线脉冲分选与流式特征预览。 | **2027 Q3 起**：计划逐步开放猕猴视觉皮层记录数据。 | <img alt="Planned" src="https://img.shields.io/badge/status-planned-6366F1?style=flat-square"> |
| **长期探索** | **跨物种（非人灵长类）与双向闭环** — 侵入式非人灵长类视觉皮层记录、跨物种神经表征迁移，以及安全门控下的刺激—响应与行为验证基准。 | **2028 年起**：计划逐步开放猕猴视觉皮层刺激数据。 | <img alt="Exploring" src="https://img.shields.io/badge/status-exploring-6B7280?style=flat-square"> |

<a id="community"></a>

## 🤝 社区共建与参与（OVBC）

通过 **Open Visual BCI Community（OVBC）**，我们以 GitHub 作为开放提案、评测基准与成果共享的核心协作平台，欢迎全球 AI 与视觉开发者、神经科学家、系统工程师及独立研究者共同参与。

| 渠道 | 适用场景 | 入口 |
| --- | --- | --- |
| **课题提案（RFC）** | 提交科学问题、实验范式构想或定制数据采集需求 | [GitHub Discussions · Ideas](https://github.com/orgs/SiClink/discussions/categories/ideas) |
| **成果展示** | 分享论文、技术报告、开源模型与应用演示 | [GitHub Discussions · Show &amp; Tell](https://github.com/orgs/SiClink/discussions/categories/show-and-tell) |
| **基准与代码** | 基线改进、复现笔记与[评测标准（`SCORING.md`）](https://github.com/SiClink/mouse-visual-reconstruction-baseline/blob/main/SCORING.md) | [mouse-visual-reconstruction-baseline](https://github.com/SiClink/mouse-visual-reconstruction-baseline) |
| **竞赛讨论区** | 比赛规则、技术问答与社区方案交流 | [进入 Kaggle 讨论区](https://www.kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge/discussion) |
| **数据集与合作** | [Hugging Face](https://huggingface.co/datasets/SiClink/mouse-visual-cortex-spiking-responses-to-chinese-characters) 数据下载与数据卡；直接合作咨询 | [algorithms@siclink.com](mailto:algorithms@siclink.com) |

### 社区共创机制

- **公开提案与透明反馈：** 社区成员可通过 [Ideas](https://github.com/orgs/SiClink/discussions/categories/ideas) 发起公开 RFC，提出研究课题或数据需求；SiClink 将综合科学价值与实验可行性评估，并在原讨论帖中透明同步采纳、暂缓或进展说明。
- **定制数据采集与联合科研：** 具有高科学价值的提案可进一步评估开展定制化神经数据采集、联合实验研究及论文共著合作。
- **贡献认可与共同治理：** 优秀的社区分析、模型与复现工作将在发布说明与官方渠道获得署名展示与原文链接；长期贡献者将被邀请参与评测标准制定、研究规划与社区治理。

### 许可、知识产权与伦理

- **数据、代码许可与独立知识产权：** 社区充分尊重研究者对独立研究成果的知识产权（联合研究项目的成果归属与署名另行协商约定）。开放数据集优先面向**非商业科研用途**，具体许可条款与引用格式以各数据集数据卡（Data Card）为准；代码仓库遵循各自开源协议。
- **负责任开放：** 所有动物实验均须遵守动物伦理审查与动物福利要求；双向刺激相关协议严格实行安全门控，仅在获得可重复的行为与安全证据后对外开放。
