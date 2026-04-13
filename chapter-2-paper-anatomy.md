# 第二章：解剖学（Paper Anatomy）

> 论文结构解析：从 Title 到 Acknowledgments

---

## 2.0 论文完整结构概览

一篇标准的学术论文通常按以下顺序组织：

```
Title → Authors → Abstract → Introduction → Related Work
→ Methodology → Experiments → Conclusion → References
→ Appendix → Acknowledgments
```

| 部分 | 页数占比 | 核心功能 |
|------|----------|----------|
| Title + Authors | 顶部 | 定位身份 |
| Abstract | ~0.5 页 | 一句话卖点 |
| Introduction | 1-2 页 | 讲故事、立动机 |
| Related Work | 0.5-1 页 | 定位贡献边界 |
| Methodology | 2-3 页 | 核心创新 |
| Experiments | 1-2 页 | 量化证明 |
| Conclusion | ~0.5 页 | 总结展望 |
| References | 不限 | 学术规范 |
| Appendix | 不限 | 补充细节 |
| Acknowledgments | 不计页数 | 礼节 |

---

## 2.1 Title：好标题 = 一句话卖点

### 格式要求

- **长度**：10-15 个单词为宜，避免过长
- **风格**：简洁明确，直接点明方法或贡献
- **术语**：使用领域通用术语，方便检索

### 常见命名模式

| 模式 | 示例 | 适用场景 |
|------|------|----------|
| 方法名 + 任务 | "Attention Is All You Need" | 创新方法 |
| X + Y: Z | "BERT: Pre-training of Deep Bidirectional Transformers" | 系统命名 |
| 动词 + 名词 | "Learning to Rank" | 描述功能 |
| 问题 + 解决方案 | "Large Language Models are Zero-Shot Reasoners" | 发现型 |
| 副标题式 | "DeepSeek-V3: Technical Report" | 技术报告 |

### 避坑指南

```
❌ 过于笼统："A New Method for Image Classification"
❌ 过于具体："Using 3-Layer CNN with ReLU on CIFAR-10"
❌ 缩写堆砌："A ML/DL/NLP Framework"

✅ 清晰具体："Efficient Image Classification via Knowledge Distillation"
✅ 方法驱动："YOLOv7: Trainable Bag-of-Freebies"
```

---

## 2.2 Authors：作者署名规范

### 作者顺序约定

| 位置 | 含义 |
|------|------|
| **第一作者** | 主要贡献者（通常是研究生） |
| **第二/三作者** | 重要协作者 |
| **中间作者** | 按贡献排序 |
| **最后作者** | 导师/项目负责人（通讯作者） |

### 作者贡献声明（可选但推荐）

部分会议/期刊要求在论文末尾声明每位作者的具体贡献：

```
Author Contributions:
A.B. proposed the method, conducted experiments, and wrote the paper.
C.D. helped with data processing and analysis.
E.F. supervised the project and revised the manuscript.
```

---

## 2.3 Corresponding Author：通讯作者

### 定义

通讯作者（Corresponding Author）是负责与期刊/会议编辑部沟通的作者，通常是导师或项目负责人。

### 标注方式

```
常用符号：
- 邮箱图标（✉）
- 脚注符号（* 或 †）
- 明确标注 "Corresponding author: xxx@xxx.edu"

示例：
Author A*, Author B, Author C†
* Corresponding author: a@university.edu
† Now at Google Research
```

### 职责

| 职责 | 说明 |
|------|------|
| 投稿提交 | 负责提交论文到期刊/会议系统 |
| 审稿沟通 | 收集审稿意见，协调作者回复 |
| 版本修订 | 确保修改稿按时提交 |
| 后续联系 | 论文发表后的读者咨询等 |

---

## 2.4 Abstract：四句话逻辑

### 模板

```
第一句：背景（研究领域的重要性）
第二句：痛点（现有方法的核心缺陷）
第三句：我们的方法（核心创新点）
第四句：实验结论（量化提升 + 意义）
```

### 示例

> 大语言模型在知识问答任务中展现出强大能力。然而，现有方法在处理长文本时面临信息遗忘和推理链断裂的问题。本文提出 Chain-of-Thought Retention 机制，通过显式推理链维护实现长程依赖建模。实验表明，该方法在 LongBench 数据集上较基线提升 12.3%，显著改善了长文本推理能力。

### 长度规范

| 会议/期刊 | 典型要求 |
|-----------|----------|
| ICML/NeurIPS | 150-250 词 |
| AAAI/IJCAI | 150-200 词 |
| 期刊论文 | 200-300 词 |

---

## 2.5 Introduction：讲好"这个坑非填不可"的故事

### 三段式结构

```
段落1：领域重要性（为什么值得研究）
段落2：现有方法的瓶颈（用具体数据/案例支撑）
段落3：我们的贡献（点明创新，呼应痛点）
```

### 常见写作框架

```
【开篇】大背景 → 为什么这个问题重要
【痛点】现有方法 → 具体缺陷 + 数据支撑
【动机】为什么现有方法不够 → 深层原因分析
【方案】我们提出了什么 → 核心创新点
【贡献】贡献列表 → 3-4 条，逐条说明
```

### 写作技巧

1. **用数字说话**："现有方法准确率仅 65%，无法满足工业部署需求"
2. **用案例举例**："在医疗诊断场景，模型误判导致..."
3. **层层递进**：先说大问题，再说小问题，最后引出你的方案
4. **贡献点明确**：用编号列表逐条陈述

### Contribution 段模板

```
Our main contributions are summarized as follows:
• We propose X, a novel framework for Y.
• We design a new mechanism Z that addresses the problem of W.
• We conduct extensive experiments on benchmark datasets,
  demonstrating significant improvements over state-of-the-art methods.
```

---

## 2.6 Related Work：定位贡献边界

### 核心目的

1. **展示领域认知**：证明你了解相关研究脉络
2. **划清贡献边界**：明确你的工作与已有工作的区别
3. **支撑 Introduction**：为痛点分析提供学术依据

### 写作结构

```
【分类综述】按主题分类相关工作
【逐类点评】指出各类方法的优缺点
【定位差异】明确本文与前人工作的区别
```

### 示例框架

```
Related work on X can be broadly categorized into three groups:

**Category 1: Method A-based approaches**
[综述] Early works (Ref1, Ref2) proposed...
[点评] While effective, these methods suffer from...

**Category 2: Method B-based approaches**
[综述] Recent studies (Ref3, Ref4) introduced...
[点评] However, they fail to address...

**Category 3: Hybrid approaches**
[综述] Ref5 combined A and B to...
[点评] The main limitation is...

**Our distinction**: Unlike previous works, our method addresses...
```

### 避坑指南

```
❌ 简单罗列："Ref1 proposed X. Ref2 proposed Y. Ref3 proposed Z."
❌ 自吹自擂："Previous methods are all wrong, only ours works."

✅ 点评有据："Ref1 achieves good results on small datasets,
   but its performance degrades on large-scale data."
✅ 定位清晰："Our work differs from Ref2 in that we..."
```

---

## 2.7 Methodology：把代码逻辑抽象成数学公式

### 核心原则

代码是实现，公式是抽象。方法论部分需要：
- 清晰的数学定义
- 完整的算法流程
- 配图辅助理解

### 从代码到公式的转化

```python
# 代码实现
def attention(Q, K, V):
    scores = Q @ K.T / sqrt(d_k)
    weights = softmax(scores)
    return weights @ V
```

转化为公式：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

### 写作规范

| 要素 | 要求 |
|------|------|
| 符号定义 | 每个符号首次出现时必须定义 |
| 公式编号 | 核心公式需编号，方便引用 |
| 算法伪代码 | 复杂流程用 Algorithm 框展示 |
| 图解辅助 | 关键架构必须配图 |

### 算法伪代码格式

```
\begin{algorithm}
\caption{Algorithm Name}
\begin{algorithmic}[1]
\REQUIRE Input $X$, parameters $\theta$
\ENSURE Output $Y$
\STATE Initialize $Y \gets 0$
\FOR{$i = 1$ to $N$}
    \STATE $Y \gets Y + f(X_i, \theta)$
\ENDFOR
\RETURN $Y$
\end{algorithmic}
\end{algorithm}
```

---

## 2.8 Experiments：标准化模板

### 必备实验

| 类型 | 目的 | 示例 |
|------|------|------|
| **主实验** | 证明方法有效性 | 在 N 个数据集上对比 SOTA |
| **对比实验** | 证明优于现有方法 | vs. Baseline A/B/C |
| **消融实验** | 证明每个模块必要 | 去掉模块 A 后性能下降 X% |
| **参数敏感性** | 证明鲁棒性 | 不同参数设置下的性能 |

### 消融实验详解

**目的**：证明论文中提出的每个模块都是必要的，不是随意添加的。

**设计原则**：
```
1. 逐模块移除：每次去掉一个模块，观察性能变化
2. 逐模块替换：用简单方案替换复杂模块，对比效果
3. 组合验证：不同模块组合的性能对比
```

**表格示例**：

| Model Variant | Accuracy | F1-Score |
|---------------|----------|----------|
| Full Model | **86.3** | **0.85** |
| w/o Module A | 82.1 (-4.2) | 0.81 |
| w/o Module B | 84.5 (-1.8) | 0.83 |
| w/o Module C | 85.0 (-1.3) | 0.84 |

> 解读：去掉 Module A 后性能下降最多，说明该模块最关键。

### 对比实验详解

**目的**：证明你的方法优于现有代表性方法。

**设计原则**：
```
1. 选择代表性 Baseline：经典方法 + 近期 SOTA
2. 使用相同设置：公平对比，统一评估指标
3. 多数据集验证：避免单一数据集的特殊性
```

**表格示例**：

| Method | Dataset A | Dataset B | Dataset C |
|--------|-----------|-----------|-----------|
| Baseline 1 | 78.2 | 75.1 | 72.3 |
| Baseline 2 | 82.1 | 80.5 | 78.9 |
| SOTA 2023 | 84.5 | 82.3 | 81.2 |
| **Ours** | **86.3** | **84.1** | **83.5** |

### 结果图表规范

**表格规范**：
```
| Method | Accuracy | F1-Score | Latency |
|--------|----------|----------|---------|
| Baseline A | 78.2 | 0.76 | 12ms |
| Baseline B | 82.1 | 0.81 | 45ms |
| **Ours** | **86.3** | **0.85** | 18ms |
```

**要点**：
- 加粗你的最佳结果
- 标注统计显著性（† 或 *）
- 注明数据集来源和设置

**图表规范**：
| 图表类型 | 适用场景 |
|----------|----------|
| 折线图 | 训练曲线、随参数变化的趋势 |
| 柱状图 | 多方法性能对比 |
| 热力图 | 注意力可视化、混淆矩阵 |
| 散点图 | 数据分布、相关性分析 |

---

## 2.9 Conclusion：总结与展望

### 结构模板

```
【总结】一句话概括核心贡献
【回顾】简要回顾主要方法和实验结果
【展望】未来可能的研究方向
```

### 写作示例

```
In this paper, we proposed X, a novel framework for Y.
Through extensive experiments on benchmark datasets,
we demonstrated that our method achieves significant
improvements over existing approaches.

Future work includes:
- Extending X to broader application scenarios
- Investigating the theoretical properties of Z
- Exploring the integration with other methods
```

### 避坑指南

```
❌ 过度总结：重复 Abstract 的内容
❌ 新信息：在 Conclusion 引入新概念或结果

✅ 简洁有力：控制在 150-200 词
✅ 合理展望：展望点应与本文紧密相关
```

---

## 2.10 References：参考文献规范

### 格式要求

不同会议/期刊有不同的引用格式要求：

| 会议/期刊 | 格式风格 | 特点 |
|-----------|----------|------|
| ICML/NeurIPS | icml2024_style | 作者-年份制 |
| AAAI | aaai_style | 编号制 |
| IEEE 期刊 | IEEEtran | 编号制 |

### BibTeX 示例

```bibtex
@inproceedings{vaswani2017attention,
  title={Attention is all you need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki},
  booktitle={Advances in Neural Information Processing Systems},
  year={2017}
}

@article{bert2019,
  title={BERT: Pre-training of Deep Bidirectional Transformers},
  author={Devlin, Jacob and Chang, Ming-Wei},
  journal={arXiv preprint arXiv:1810.04805},
  year={2019}
}
```

### 引用规范

```
✅ 必须引用的关键文献：
- 直接对比的 Baseline 方法
- 核心技术来源（如 Transformer 引用原论文）
- 数据集来源论文

❌ 避免：
- 过度自引
- 引用无关文献
- 引用低质量来源（博客、网页）
```

---

## 2.11 Appendix：补充材料

### 内容定位

附录用于存放正文无法容纳但重要的补充内容：

| 内容类型 | 说明 |
|----------|------|
| 证明细节 | 数学定理的完整证明 |
| 实验细节 | 更多实验结果、参数设置 |
| 架构细节 | 网络结构的详细参数 |
| 消融扩展 | 更细粒度的消融实验 |
| 可视化 | 更多可视化案例 |

### 格式规范

```
- 附录不计入正文页数限制
- 使用 \appendix 命令后自动切换编号
- 附录章节编号为 A, B, C...
- 附录内公式编号为 (A.1), (B.1)...
```

### LaTeX 示例

```latex
\appendix

\section{Proof of Theorem 1}
\label{sec:proof}

The detailed proof is as follows...

\section{Additional Experiments}
\label{sec:add-exp}

Table \ref{tab:add} shows additional results...
```

---

## 2.12 Acknowledgments：致谢

### 内容规范

致谢部分用于感谢对研究有帮助但未列为作者的人员/机构：

| 感谢对象 | 示例 |
|----------|------|
| 资助机构 | NSF, 国家自然科学基金等 |
| 计算资源 | 云平台、GPU 支持 |
| 协助人员 | 数据收集、标注协助者 |
| 讨论建议 | 提供宝贵意见的同行 |

### 写作模板

```
This work was supported by [Funding Agency] under Grant No. XXX.
We thank [Name] for helpful discussions and [Name] for assistance
with data collection. We also acknowledge [Platform] for providing
computational resources.
```

### 注意事项

```
- 致谢不计入页数限制
- 双盲评审时可先省略，接收后再补充
- 避免透露作者身份信息（双盲阶段）
```

---

## 附录：论文写作 Checklist

```
□ Title 是否简洁明确（10-15 词）？
□ Authors 顺序是否正确？通讯作者是否标注？
□ Abstract 四句话是否完整？
□ Introduction 是否讲清楚"为什么要研究这个"？
□ Related Work 是否定位清晰？
□ Methodology 每个符号是否都已定义？
□ 实验表格是否标注显著性？
□ 是否有消融实验？
□ Conclusion 是否简洁有力？
□ 参考文献格式是否统一？
□ 图表是否清晰可读？
□ 是否隐去作者信息（双盲会议）？
□ Appendix 是否编号正确？
□ Acknowledgments 是否合规？
```