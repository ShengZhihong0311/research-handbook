# 第三章：情报站（Conferences & Circles）

> 学术圈地图与审稿黑话解码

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

## 3.4 ICML 2026 投稿指南（实例解析）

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

### 论文格式要求

| 项目 | 要求 |
|------|------|
| **正文页数** | 8 页（不含参考文献、Impact Statement、附录） |
| **参考文献** | 无页数限制 |
| **最终版** | 接收后可额外增加 1 页 |
| **补充材料** | 无单独截止日期，与正文一起提交 |
| **格式文件** | 必须使用官方 Style Files（见 Author Instructions） |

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

### Impact Statement 要求

```
必须包含（不占页数）：
- 潜在更广泛影响
- 伦理考量
- 社会后果

标准模板（可直接使用）：
"This paper presents work whose goal is to advance the field of machine learning.
There are many potential societal consequences of our work, none of which we feel
must be specifically highlighted here."

如有特殊伦理影响需详细讨论
```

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
```