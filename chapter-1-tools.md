# 第一章：武器库（Tools & Env）

> 科研工具装备指南：从 LaTeX 到实验记录

---

## 1.1 LaTeX 极速起步

**核心原则**：不要从零写 `.tex`，学会套用官方模板。

### 快速上手路径

```
1. 下载目标会议/期刊的官方模板（如 ICML、NeurIPS、AAAI）
2. 用模板提供的 .tex 文件替换内容，而非自己排版
3. 关注三个核心语法即可：
   - \cite{key}          # 引用文献
   - \begin{equation}    # 数学公式
   - \begin{figure}      # 插图
```

### 常用语法速查

| 功能 | 语法示例 |
|------|----------|
| 引用 | `\cite{vaswani2017attention}` |
| 公式 | `\begin{equation} y = f(x) \end{equation}` |
| 图片 | `\begin{figure} \includegraphics{fig.pdf} \end{figure}` |
| 表格 | `\begin{table} \begin{tabular}{lcc} ... \end{tabular} \end{table}` |
| 列表 | `\begin{itemize} \item ... \end{itemize}` |

### 推荐工具

- **编辑器**：VS Code + LaTeX Workshop 插件（实时预览）
- **在线协作**：Overleaf（多人协作、无需本地安装）
- **本地编译**：TeXLive（完整发行版）

---

## 1.2 文献管理：Zotero + BibTeX

**目标**：一键导出参考文献，杜绝手动排版。

### 配置流程

```
1. 安装 Zotero + 浏览器插件
2. 在 Google Scholar/ArXiv 页面直接点击图标收藏论文
3. 导出 BibTeX 格式：右键 → Export Library → BibTeX
4. 在 LaTeX 中使用：
   - 将 .bib 文件放入项目目录
   - 在 .tex 中添加 \bibliography{refs}
   - 编译：pdflatex → bibtex → pdflatex → pdflatex
```

### Zotero 插件推荐

- **Better BibTeX**：自动生成稳定的 citation key
- **ZotFile**：自动重命名、移动附件
- **Zotero PDF Translate**：PDF 内翻译（中文阅读辅助）

---

## 1.3 实验记录：WandB / TensorBoard

**目标**：日均千万级 Token 的 Loss 曲线，必须有迹可循。

### WandB（推荐）

```python
import wandb

# 初始化
wandb.init(project="my-research", name="experiment-001")

# 记录指标
wandb.log({"loss": 0.45, "accuracy": 0.82, "epoch": 10})

# 记录图表、文件
wandb.log({"confusion_matrix": wandb.plot.confusion_matrix(...)})

# 结束
wandb.finish()
```

**优势**：
- 云端同步，团队共享
- 自动对比多组实验
- 超参数追踪
- 交互式可视化

### TensorBoard（本地方案）

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter("runs/exp001")
writer.add_scalar("Loss/train", loss, epoch)
writer.add_scalar("Accuracy/val", acc, epoch)
writer.close()
```

**查看**：`tensorboard --logdir=runs`

---

## 附录：工具清单速查

| 类别 | 推荐工具 | 替代方案 |
|------|----------|----------|
| LaTeX 编辑 | VS Code + LaTeX Workshop | Overleaf |
| 文献管理 | Zotero + Better BibTeX | Mendeley |
| 实验记录 | WandB | TensorBoard |
| 代码管理 | Git + GitHub | GitLab |
| 笔记记录 | Notion / Obsidian | Markdown + VS Code |