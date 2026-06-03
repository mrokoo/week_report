# 周报 LaTeX 模板

基于真实周报排版风格的中文 LaTeX 模板，适用于学术总结、技术报告、学习笔记等场景。

## 预览

编译后的 PDF 见 [`build/weekly_report_template.pdf`](build/weekly_report_template.pdf)。

## 编译方式

本模板需要 **XeLaTeX** 编译（支持中文）：

```bash
xelatex weekly_report_template.tex
# 交叉引用、目录、参考文献需要多次编译：
xelatex weekly_report_template.tex
xelatex weekly_report_template.tex
```

推荐使用 `latexmk` 自动处理编译次数：

```bash
latexmk -xelatex weekly_report_template.tex
```

输出目录为 `build/`。

## 依赖

| 宏包 | 用途 |
|------|------|
| `ctex` | 中文支持 |
| `fontspec` | 字体设置 |
| `geometry` | 页面边距 |
| `amsmath, amssymb, amsthm` | 数学排版 |
| `mathtools` | 增强数学 |
| `booktabs, tabularx, multirow, array` | 专业表格 |
| `graphicx, tikz` | 插图与绘图 |
| `hyperref` | PDF 超链接 |
| `fancyhdr, lastpage` | 页眉页脚 |
| `algorithm, algorithmicx, algpseudocode` | 伪代码 |
| `natbib` | 参考文献 |
| `parskip` | 段落间距 |

### 字体要求

| 字体 | 用途 |
|------|------|
| Times New Roman | 英文正文 |
| SimSun（宋体） | 中文正文 |
| SimHei（黑体） | 中文标题 |

> Windows 下通常已预装这些字体。macOS/Linux 用户需替换为对应系统的中文字体。

## 结构

```
weekly_report_template.tex      # LaTeX 模板主文件
build/                          # 编译输出目录（已 gitignore）
└── weekly_report_template.pdf  # 编译后的 PDF
```

## 模板内容

模板示例内容涵盖以下主题：

### 静态分析
- Datalog 的引入、语法与安全规则
- 前向/后向 Gen-Kill 数据流分析的 Datalog 描述
- 上下文不敏感过程内/过程间指针分析的 Datalog 描述

### 数理逻辑
- DPLL 算法（单元传播、单纯文字、启发式策略、数据结构）
- CDCL 算法（冲突分析、蕴含图、唯一蕴含点、非时序回溯）
- 无量词 Σ_Z 公式的结构化归纳证明

## 自定义环境

| 环境 | 说明 |
|------|------|
| `lemma` | 引理（按 section 编号） |
| `theorem` | 定理 |
| `definition` | 定义 |
| `example` | 例 |
| `proofoutline` | 证明概要 |

## 预定义算子

模板预定义了静态分析与数理逻辑中常用的数学算子：`\pts`, `\Gen`, `\Kill`, `\Next`, `\In`, `\Out`, `\Assign`, `\DPLL`, `\CDCL`, `\SAT`, `\UNSAT`, `\VarPointsTo`, `\FieldPointsTo`, `\CallGraph`, `\Reachable` 等。

## 使用方式

1. 将 `weekly_report_template.tex` 复制为新文件
2. 修改标题、作者、日期（第 147–149 行）
3. 替换正文内容
4. 编译

## 许可证

MIT
