# 计算机科学论文 Method 章节写作指南

适用于人工智能、深度学习、时空预测、图神经网络和 Transformer 等方向的模型方法章节。起草前先核对模型输入、模块职责、计算依赖、输出和训练目标。修订已有稿件时，依据实际采用的方法组织叙述，并保留符号含义、公式标签和引用关系。

## 整体架构

| 逻辑单元 | 读者需要知道什么 |
| --- | --- |
| Overall Architecture | 方法如何解决研究问题，主要模块怎样协作，数据如何流动。 |
| Module Design | 每个模块为何存在，接收什么，以及如何计算。 |
| Feature Fusion / Prediction | 分支如何融合，融合结果怎样转成最终预测。 |
| Optimization | 训练目标是什么，损失项各自约束什么，哪些优化策略与方法有关。 |

可按方法结构合并或调整这些单元。对于并行分支，先交代公共输入，再解释各自的计算和融合方式。训练专用操作的适用条件应放在影响计算的位置。

## 单个模块的六步写法

| 步骤 | 写作任务 |
| --- | --- |
| 模块概述 | 说明模块解决的问题、设计目的和核心机制。 |
| 输入说明 | 指明模块接收什么，以及输入来自哪一步。 |
| 操作描述 | 说明具体计算如何处理输入，以及为何采用这个操作。 |
| 数学表达 | 把相互依赖的核心计算集中展示。 |
| 符号解释 | 在公式后用 `where` 解释新参数、维度、运算轴和特殊运算符。 |
| 输出衔接 | 说明输出的特征含义、必要的维度，以及下游模块如何使用它。 |

六步体现叙述顺序，可以按模块复杂度合并成几个自然段。

## 公式与符号

1. **公式前说明目的和操作。** 用一两句话介绍输入如何被处理。独立展示的公式可在完整引导句后用冒号连接。理解计算所需的输入条件可以在公式前给出。
2. **公式中集中表达计算。** 相互依赖的投影、归一化和聚合可以用 `align` 或 `aligned` 组合，并按引用需要分配编号。
3. **公式后解释新符号。** 公式和 `where` 为同一句时，在公式末尾用逗号，紧接 `where` 从句。前面定义过的符号直接沿用。
4. **用输出接回主线。** 解释该结果代表什么、维度如何变化，以及它交给哪一步处理。

### 英文 LaTeX 示例

假定 $X$ 已在前文定义，包含 $S$ 个位置，每个位置的特征宽度为 $d$。

~~~latex
To capture dependencies among nodes within each cluster, we project
the input features and apply intra-cluster attention:
\begin{align}
  Q &= XW^Q, \quad K = XW^K, \quad V = XW^V, \notag\\
  H &= \operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V,
\end{align}
where $W^Q,W^K\in\mathbb{R}^{d\times d_k}$ and
$W^V\in\mathbb{R}^{d\times d_v}$ are learnable projections, and
$d_k$ and $d_v$ are the query/key and value widths, respectively.
Softmax operates over key positions. The resulting features
$H\in\mathbb{R}^{S\times d_v}$ are passed to the next module.
~~~

实际写作中，将示例里的 `the next module` 换成具体模块名，并说明该模块怎样使用这些特征。

## 段落衔接

| 衔接关系 | 要说明的依赖 | 英文起点 |
| --- | --- | --- |
| 目的 | 下一步解决当前表示缺少的哪种信息。 | `To capture ...` |
| 递进 | 如何在前一步的结果上扩大处理范围或增加能力。 | `We further ...` |
| 因果 | 前一步的输出怎样决定后一步的输入或条件。 | `Based on the resulting ...` |
| 结果 | 输出张量进入哪个模块，以及它在那里发挥什么作用。 | `The resulting representation is then fed into ...` |

原句 `We apply intra-patch attention. We then apply cross-patch attention.` 只交代操作顺序。下面的写法补充了第二步计算的目的。

> Intra-patch attention first captures dependencies among sensors within each patch. To incorporate information from different patches, we apply cross-patch attention to the resulting features.

过渡语的作用是说清这个依赖。

## 七类常见问题

| 问题 | 修订方式 |
| --- | --- |
| 参数和维度过早集中出现 | 先说明计算，后用 `where` 定义新符号。 |
| 小节开头直接罗列操作 | 先给模块的设计目的和核心机制。 |
| 前后计算之间有跳跃 | 交代前一步产生了什么、后一步为什么需要它。 |
| 按代码逐句复述 | 按设计逻辑和数据依赖排列内容。 |
| 符号重复解释 | 在首次需要的位置定义并沿用。 |
| 模块功能、公式与实现细节混写 | 分清计算目的、数学表达、符号定义和输出说明。 |
| 正文、公式和实现的计算顺序不一致 | 核对实际使用的版本与数据流，再统一三者。 |

## Method 写作自查表

### A. 整体结构

- [ ] 先介绍整体架构，再展开具体模块。
- [ ] 模块顺序符合实际数据流和计算依赖。
- [ ] 每个模块的功能定位明确。
- [ ] 模块之间的关系已交代。

### B. 模块叙述

- [ ] 先说明模块的设计目的。
- [ ] 模块输入及其来源明确。
- [ ] 说明了采用当前计算机制的理由。
- [ ] 操作按逻辑递进展开。
- [ ] 输出及其后续用途明确。

### C. 公式与符号

- [ ] 公式集中呈现核心计算。
- [ ] 公式前只交代理解计算所需的信息。
- [ ] 公式后解释了必要的参数、维度及运算规则。
- [ ] 同一符号的含义一致，定义仅在首次需要的位置给出。
- [ ] 公式中的计算顺序与实际实现一致。

### D. 语言与衔接

- [ ] 段落之间有可解释的因果或递进关系。
- [ ] 叙述围绕方法设计组织。
- [ ] 重复解释已合并。
- [ ] 过渡词对应具体的逻辑关系。
- [ ] 读者能沿正文追踪完整的计算流程。

读完每个模块，读者应能回答为什么需要它、它如何工作，以及它的输出对后续方法有什么作用。
