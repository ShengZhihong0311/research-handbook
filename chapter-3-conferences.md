# 第三章：情报站（Conferences & Circles）

> 学术圈地图、术语解码与论文格式详解

---

## 3.0 学术术语速查表

> 科研入门者必懂的常用术语

### 论文类型与发表形式

| 术语 | 中文 | 解释 |
|------|------|------|
| **Oral** | 口头报告 | 顶会中最高荣誉，通常只有 2-5% 的论文获得。作者需要在会议上做 15-20 分钟的口头报告。 |
| **Spotlight** | 聚光灯报告 | 介于 Oral 和 Poster 之间，通常 5-10% 的论文获得。报告时间较短（5-10 分钟），但关注度较高。 |
| **Poster** | 海报展示 | 最常见的发表形式，约 80-90% 的接收论文。作者在海报区展示并与参观者讨论。 |
| **Workshop** | 研讨会论文 | 附属于主会的专题会议，录用率较高，适合早期研究或特定方向。 |
| **Proceedings** | 会议论文集 | 会议正式收录的论文集合，被视为正式发表。 |
| **Preprint / arXiv** | 预印本 | 未正式发表的论文草稿，发布在 arXiv 等平台。不属于正式发表，可引用但需注明。 |

### 实验与对比

| 术语 | 中文 | 解释 |
|------|------|------|
| **Baseline** | 基线方法 | 用于对比的代表性方法。实验中必须包含 Baseline 对比，证明你的方法有改进。 |
| **Benchmark** | 基准测试 | 标准化的测试数据集和评估指标，用于公平对比不同方法。如 GLUE、ImageNet。 |
| **SOTA** | 当前最佳 | State-of-the-Art，指某个任务上的最高性能。论文通常目标是超越 SOTA。 |
| **Ablation Study** | 消融实验 | 逐模块移除/替换的实验，证明每个模块的必要性。 |
| **Hyperparameter** | 超参数 | 模型训练前需设置的参数（如学习率、层数），需要调优。 |
| **Transfer Learning** | 迁移学习 | 将一个任务的模型用于另一个任务，常见于预训练模型应用。 |

### 审稿流程术语

| 术语 | 中文 | 解释 |
|------|------|------|
| **Desk Reject** | 直接拒稿 | 编辑/主席在进入正式审稿前直接拒稿，常见原因：格式不符、一稿多投、主题不符。 |
| **Double-Blind** | 双盲评审 | 作者和审稿人互不知道身份。论文中必须隐去所有作者信息。ICML/NeurIPS 采用此模式。 |
| **Single-Blind** | 单盲评审 | 审稿人知道作者身份，作者不知道审稿人。无需特殊处理。 |
| **Rebuttal** | 反驳/回复 | 作者回复审稿意见的机会，通常有 5-7 天时间。抓住机会逐条回应。 |
| **Major Revision** | 大修 | 需较大改动才能接受，要认真对待每个意见。 |
| **Minor Revision** | 小修 | 修改后基本可接受，快速完成及时提交。 |
| **Accept** | 接收 | 论文被会议/期刊录用。 |
| **Reject** | 拒稿 | 论文被拒绝，需分析原因改进后投其他会议。 |
| **Camera-Ready** | 最终版本 | 接收后提交的最终排版版本，将正式发表于 Proceedings。 |

### 其他常用术语

| 术语 | 中文 | 解释 |
|------|------|------|
| **Reviewer** | 审稿人 | 负责评审论文的专家，通常每篇论文有 2-4 位审稿人。 |
| **Area Chair (AC)** | 区域主席 | 负责协调某个领域的审稿工作，汇总审稿意见给出最终建议。 |
| **Meta-Review** | 综合评审 | AC 撰写的综合评审意见，汇总各 Reviewer 的意见并给出建议。 |
| **Author Response** | 作者回复 | 同 Rebuttal，作者对审稿意见的正式回复。 |
| **Supplementary Material** | 补充材料 | 附录、代码、视频等补充内容，不计入正文页数。 |

---

## 3.1 顶会地图

### 计算智能 / 演化计算

| 名称 | 类型 | 领域 | 难度 |
|------|------|------|------|
| **TEVC** | 期刊 | 演化计算顶刊 | ⭐⭐⭐⭐⭐ |
| **GECCO** | 会议 | 演化计算顶会 | ⭐⭐⭐⭐ |
| **IEEE Trans. on Cybernetics** | 期刊 | 计算智能 | ⭐⭐⭐⭐⭐ |

### 机器学习 / Agent

| 名称 | 领域 | 投稿周期 | 特点 |
|------|------|----------|------|
| **ICML** | 机器学习 | 年度 | 理论+应用平衡 |
| **NeurIPS** | 机器学习 | 年度 | 规模最大、竞争最激烈 |
| **ICLR** | 深度学习 | 年度 | 开放评审、重视创新 |

### 综合 AI

| 名称 | 领域 | 特点 |
|------|------|------|
| **AAAI** | 综合AI | 涵盖推理、规划、学习等 |
| **IJCAI** | 综合AI | 国际联合会议，历史悠久 |

### 国内重要期刊

| 名称 | 级别 |
|------|------|
| 《计算机学报》 | CCF-A |
| 《软件学报》 | CCF-A |
| 《自动化学报》 | CCF-A |

---

## 3.2 审稿黑话解码

| 术语 | 含义 | 你的应对 |
|------|------|----------|
| **Double-Blind** | 双盲评审：作者和审稿人互不知道身份 | 论文中隐去作者信息，致谢放正文末 |
| **Single-Blind** | 单盲：审稿人知道作者，作者不知道审稿人 | 无需特殊处理 |
| **Rebuttal** | 反驳：回复审稿意见的机会 | 抓住机会，逐条回应，态度诚恳 |
| **Major Revision** | 大修：需较大改动才能接受 | 认真对待每个意见，改动要有据 |
| **Minor Revision** | 小修：修改后基本可接受 | 快速完成，及时提交 |
| **Accept** | 接收 | 恭喜！准备 camera-ready |
| **Reject** | 拒稿 | 分析原因，改进后投其他会议 |

---

## 3.3 Rebuttal 写作要点

```
1. 逐条回应：We thank the reviewer for this insightful comment...
2. 承认合理批评：We acknowledge that...
3. 提供修改证据：We have added Figure X to address this...
4. 坚持正确观点（有理有据）：Our approach differs from X because...
```

### Rebuttal 模板示例

```
Thank you for the constructive feedback. We address each comment below:

**Comment 1**: The reviewer raised concern about...
**Response**: We acknowledge this limitation. In the revised version, we have
added a new experiment (Table 3) comparing our method with X under different
settings. The results show that...

**Comment 2**: ...
**Response**: ...
```

---

## 3.4 ICML 论文格式详解

> 以 ICML 为例，详解顶会论文的具体格式要求

### 页数限制

| 部分 | 要求 |
|------|------|
| **正文** | 不超过 8 页 |
| **参考文献** | 不计入 8 页限制，可无限 |
| **Impact Statement** | 不计入页数，必须包含 |
| **附录** | 不计入 8 页限制，可无限 |
| **Camera-Ready 额度** | 接收后可额外增加 1 页（共 9 页） |

### 字体与排版

| 项目 | 规格 |
|------|------|
| **字体** | Times Roman 或 Computer Modern |
| **正文字号** | 10pt |
| **标题字号** | 按层级递减（Section 12pt, Subsection 11pt） |
| **行距** | 单倍行距 |
| **边距** | 使用官方模板，无需手动设置 |
| **公式字号** | 与正文一致（10pt） |

### 标题格式

```latex
% 标题使用 \title 命令
\title{Your Paper Title Here}

% 作者使用 \author 命令，双盲评审时不填写
% 双盲模式：注释掉 \author 行
% \author{Author Name \and Author Name}
```

### 图片格式规范

| 要求 | 说明 |
|------|------|
| **格式** | PDF、PNG、EPS（优先 PDF） |
| **分辨率** | 至少 300 DPI |
| **宽度** | 单栏图不超过 3.3 英寸，双栏图不超过 7 英寸 |
| **字体** | 图中文字使用 8pt 以上，清晰可读 |
| **标注** | 图标题在图下方，使用 `\caption{}` |

```latex
% 单栏图片
\begin{figure}
  \centering
  \includegraphics[width=0.8\linewidth]{figure.pdf}
  \caption{Description of the figure.}
  \label{fig:example}
\end{figure}

% 双栏图片
\begin{figure*}
  \centering
  \includegraphics[width=0.9\textwidth]{large_figure.pdf}
  \caption{Description of the large figure.}
  \label{fig:large}
\end{figure*}
```

### 表格格式规范

| 要求 | 说明 |
|------|------|
| **位置** | 优先放在首次引用处附近 |
| **标题** | 表标题在表上方 |
| **对齐** | 数值列居中对齐，文本列左对齐 |
| **加粗** | 最佳结果加粗标注 |
| **显著性** | 用 † 或 * 标注统计显著性 |

```latex
\begin{table}
  \centering
  \caption{Comparison of methods on benchmark datasets.}
  \label{tab:comparison}
  \begin{tabular}{lcc}
    \toprule
    Method & Accuracy & F1-Score \\
    \midrule
    Baseline A & 78.2 & 0.76 \\
    Baseline B & 82.1 & 0.81 \\
    \textbf{Ours} & \textbf{86.3$^\dagger$} & \textbf{0.85$^\dagger$} \\
    \bottomrule
  \end{tabular}
\end{table}
```

### 数学公式格式

```latex
% 行内公式
The loss function is defined as $L = \sum_{i=1}^N (y_i - \hat{y}_i)^2$.

% 行间公式（编号）
\begin{equation}
  \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
  \label{eq:attention}
\end{equation}

% 多行公式
\begin{align}
  L &= L_1 + L_2 \label{eq:loss1} \\
    &= \sum_{i} (y_i - f(x_i))^2 + \lambda \|W\|^2 \label{eq:loss2}
\end{align}
```

### 参考文献格式

ICML 使用作者-年份制：

```latex
% 引用格式
\cite{vaswani2017attention}  % 单篇引用
\cite{vaswani2017attention,devlin2019bert}  % 多篇引用
\citep{vaswani2017attention}  % 括号形式：(Vaswani et al., 2017)
\citet{vaswani2017attention}  % 文本形式：Vaswani et al. (2017)

% BibTeX 条目
@inproceedings{vaswani2017attention,
  title={Attention is all you need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and others},
  booktitle={Advances in Neural Information Processing Systems},
  year={2017}
}
```

### Impact Statement 格式

必须包含，不计入页数：

```latex
\section*{Impact Statement}

This paper presents work whose goal is to advance the field of machine learning.
There are many potential societal consequences of our work, none of which we feel
must be specifically highlighted here.

% 如有特殊伦理影响，需详细讨论：
% Alternatively, if your work has specific ethical concerns:
% Our work involves [specific application], which may raise concerns about [X].
% We discuss these implications in Section [Y].
```

### 附录格式

```latex
% 使用 \appendix 命令
\appendix

\section{Proof of Theorem 1}
\label{sec:proof}
...

\section{Additional Experiments}
\label{sec:add-exp}
...
```

### 补充材料格式

| 项目 | 要求 |
|------|------|
| **格式** | 单个 PDF 文件或 ZIP 包 |
| **内容** | 代码、数据、额外实验、详细证明 |
| **大小** | 通常不超过 100MB |
| **提交** | 与正文一起提交，无单独截止日期 |

---

## 3.5 ICML 2026 投稿指南（实例解析）

> 以 ICML 2026 为例，详解顶会投稿流程与政策要求

### 会议基本信息

| 项目 | 内容 |
|------|------|
| **届次** | 第 43 届 |
| **时间** | 2026 年 7 月 6-11 日 |
| **地点** | 韩国首尔 |
| **形式** | 线下会议（含 Tutorials、Workshops、Expo） |

### 重要日期（北京时间需换算）

| 阶段 | 截止时间 (AoE) | 北京时间参考 |
|------|----------------|--------------|
| **投稿系统开放** | 2026-01-08 | — |
| **OpenReview 注册建议** | 2026-01-08 | 提前注册避免激活延迟 |
| **摘要提交** | 2026-01-23 AoE | 1月24日 12:00 UTC+8 |
| **全文提交** | 2026-01-28 AoE | 1月29日 12:00 UTC+8 |

> **AoE (Anywhere on Earth)** = UTC-12 时区，即全球最晚时区。北京时间需加约 12 小时换算。

### 2026 新政策解读

#### 1. 作者参会可选（新）

```
接收后作者可选择：
- 线下参会并报告（推荐）
- 仅收录于 Proceedings（虚拟注册即可）

两种选择待遇相同：
- 均可参评奖项
- 均可获 Oral/Spotlight 荣誉
```

#### 2. 原始版本同步公开（新）

```
所有接收论文将公开：
- Camera-ready 版本
- 原始投稿版本（含补充材料）
- 审稿意见、Meta-review、Rebuttal、讨论记录

拒稿论文可选择是否公开投稿版本和审稿记录
```

#### 3. LLM 审稿新政策

- 审稿过程中 LLM 使用有新规定
- 单人最多只能作为 2 篇论文的互惠审稿人

### 互惠审稿制度（Reciprocal Reviewing）

#### 每篇论文要求

| 规定 | 说明 |
|------|------|
| 至少 1 位作者同意担任审稿人 | 该作者需具备审稿资格（见 Peer Review FAQ） |
| 单人最多担任 2 篇的互惠审稿人 | 新政策限制 |
| 豁免情况 | 所有作者均无资格/已担任其他角色 |

#### 每位作者要求

| 规定 | 说明 |
|------|------|
| 投稿 ≥ 4 篇的作者必须担任审稿人 | Program Chairs 可调整为 ≥ 3 篇 |
| 豁免情况 | 已担任 AC/SAC/其他组织角色 |

> **风险提示**：未满足要求可能被 Desk Reject；审稿不认真可能导致自己论文被拒。

### 双盲评审（Double-Blind）

```
必须遵守：
✓ 论文完全匿名，无任何作者身份信息
✓ 可发 arXiv 预印本，可做学术报告
✗ 审稿期间不得宣传"正在投 ICML"
✗ 已发非匿名版本不得在投稿中引用

如有在线预印本，投稿版本不能引用该预印本
```

### 一稿多投禁令

```
禁止：
- 同一论文同时投多个会议/期刊
- 与已发表/已接收论文高度相似

例外：
- Workshop 报告（无 Proceedings）不违规

注意：
- 同期投多篇 ICML 论文可能被视为 Prior Work
- 若互相引用会导致增量贡献不足
```

### 生成式 AI 使用政策

| 规定 | 说明 |
|------|------|
| **允许** | 使用 LLM 辅助写作/研究，需负全责 |
| **禁止** | LLM 作为作者、Prompt Injection |
| **建议** | 在方法论部分说明 AI 工具使用方式 |

> **Prompt Injection**：在论文中插入特殊文本以操控审稿 LLM → 直接 Desk Reject

### 伦理违规后果

```
违规行为：
- 抄袭
- Prompt Injection
- 审稿期宣传投稿
- 与审稿人串通

后果：
- 论文拒稿
- 个人制裁
- 违规名单可能共享给其他会议/期刊
```

### 征稿主题范围

| 主题 | 子方向 |
|------|--------|
| **通用机器学习** | Active Learning、Clustering、Online Learning、Time Series 等 |
| **深度学习** | 架构、生成模型、理论等 |
| **评估方法** | Methodology、Meta Studies、复现性、Human-in-the-loop |
| **机器学习理论** | Statistical Learning Theory、Bandits、Game Theory |
| **系统与优化** | 系统实现、硬件、分布式方法、凸/非凸优化 |
| **概率方法** | Bayesian、Graphical Models、Monte Carlo |
| **强化学习** | Decision/Control、Planning、Hierarchical RL、Robotics |
| **可信机器学习** | Causality、Fairness、Interpretability、Privacy、Robustness、Safety |
| **应用驱动** | Healthcare、Physical Sciences、Biosciences、Social Sciences、Climate |

---

## 附录：投稿时间线（典型会议）

| 会议 | 投稿截止 | Rebuttal | 最终结果 |
|------|----------|----------|----------|
| NeurIPS | 5月 | 6月 | 9月 |
| **ICML** | **1月28日 AoE** | **2月** | **4月** |
| ICLR | 9月 | 10月 | 12月 |
| AAAI | 8月 | 9月 | 11月 |
| IJCAI | 1月 | 2月 | 4月 |

### 投稿策略建议

```
1. 同一论文不要同时投多个会议（一稿多投违规）
2. Reject 后认真分析原因，针对性改进
3. Major Revision 是好信号，务必认真回复
4. 提前 2-3 周准备投稿，预留格式检查时间
5. 使用官方模板，避免格式问题导致 Desk Reject
```