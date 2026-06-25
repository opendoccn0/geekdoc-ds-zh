# 神经网络统计学习：面向统计学家和数据科学家的 Python 指南




## 前言

本书旨在整合两种数据科学建模技术：算法建模与数据建模。本书将通过神经网络探讨第一种技术，通过统计方法探讨第二种技术。

第一位作者（BBP）对神经网络的兴趣始于认识到神经网络与统计数据分析方法之间的并行关系。这种兴趣促使他于1998年在SINAPE（巴西概率与统计国家研讨会）的迷你课程上，就该主题撰写了简短的讲义。

第二位作者（CRR）在1999年访问巴西时注意到了这些讲义，并邀请BBP在1999年和2000年短期访问宾夕法尼亚州立大学（PSU）统计系，最终于2003年访问一年。在此期间，他们撰写了本书的初稿，作为PSU多元分析中心的技术报告。

该技术报告引起了Chapman & Hall/CRC出版社的关注，他们提出出版该手稿，前提是作者需补充算法和计算方法，包括示例。2018年，BBP成为巴西国家科学计算实验室（LNCC）的客座研究员，并开始与第三位作者（FBO）合作。FBO是LNCC的教授，研究兴趣在于计算与神经网络，特别是在安全与隐私领域。

## 致谢

作者感谢CAPES（巴西教育部机构）在BBP访问宾夕法尼亚州立大学期间提供的一年资助，感谢UFRJ提供的休假，以及FAPERJ（里约热内卢州卡洛斯·查加斯·菲略研究支持基金会）提供的访问资助，使作者得以在巴西国家科学计算实验室（LNCC）完成本书。

作者感谢Claudio Téllez和Matheus Aranha审阅手稿。作者也感谢Renata和Lawrence Hamtil校对。

作者感谢Taylor and Francis出版社的David Grubbs，他是一位支持且耐心的编辑。

## 1 引言

在本章中，我们以Breiman提出的两种统计文化——数据建模（推断）和算法建模（预测）为参考，简要概述统计学习及其与经典统计学的关系。

本书描述了使用人工神经网络的算法建模进行数据分析的技术。它也提醒统计学家注意神经网络研究人员在数据科学领域进行的并行工作。

在这一应用领域（数据科学）中，重要的是要展示大多数神经网络模型与流行的统计技术相似或相同，例如广义线性模型、分类、聚类、投影寻踪回归、广义加性模型、主成分分析、因子分析等。相比之下，神经网络算法的实现效率较低，因为：

- 1. 它们基于生物学或工程标准，例如在芯片上拟合网络的难易程度，而非基于成熟的统计或优化标准。
- 2. 深度神经网络旨在大规模并行计算机上进行训练。在个人计算机上，标准的统计优化标准通常比神经网络实现更高效。

在计算过程中，我们有以下层次框架。层次结构的顶部是计算层面。它试图回答的问题是：正在计算什么以及为什么？下一层是算法，它描述计算如何进行，最后是实现层面，它给出算法设施的细节和步骤。

神经网络的研究涉及神经科学、心理学、工程、计算机科学和数学等不同领域的科学家。所有这些群体都提出了不同的问题：神经科学家和心理学家想了解动物大脑如何工作，工程师和计算机科学家想构建智能机器，数学家则想理解网络作为复杂系统的基本性质。

神经网络的数学研究并不特别关注统计学，而主要关注非线性动力学、几何学、概率论和其他数学领域。相比之下，神经网络研究不仅可以指出新的应用来刺激统计学，还可以为其提供新型的非线性建模。我们相信，神经网络将成为应用统计学的标准技术，这不仅因为生物学是其灵感来源，还因为统计学家面临的一系列问题的解决方案可以为神经网络研究做出贡献。

**图 1.1**
人工智能路线图。

因此，在本书中，我们将专注于计算过程层次结构的顶部，即正在做什么以及为什么，以及神经网络模型和统计模型如何关联以解决数据科学家的实际问题。更多细节请参见Gurney [82]、Sarle [187]和Amari [7]。

图1.1描绘了人工智能（AI）几个领域之间的关系。机器学习中的一些主题可以通过数学验证，但并非全部。数学基础中的一些重要点是不可判定的[17]。图中的阴影区域表示本书的范围。

本书的组织结构如下：第2章和第3章介绍人工神经网络（ANN）的一些基础知识。第4章介绍多元统计主题。第5章讨论参数和非参数回归模型，第6章讨论推断结果、生存分析、控制图和时间序列。

## 2 神经网络基本概念

本章讨论神经网络的基础知识。描述了符号主义与连接主义、激活函数、网络架构、McCulloch-Pitt神经元、Rosenblatt感知器、Widrow的Adaline和Madaline以及网络训练。关联了函数逼近、统计方法和Kolmogorov逼近定理。介绍了模型选择、术语：神经网络与统计术语，以及神经网络的原始历史类型。

### 2.1 人工智能：符号主义与连接主义

我们可以将人工智能视为体现在人造机器中的智能行为。关于什么是智能的概念超出了本指南的范围。它包括以下组成部分：学习、推理、问题解决、感知和语言理解。

从计算的早期开始，就存在两种不同的方法来开发可能体现这种行为的机器。其中一种试图将知识捕获为一组不可约的语义对象或符号，并根据一组形式化规则来操作这些符号。这些规则共同构成了处理符号的配方或算法。这种方法是符号范式，可以描述为包含三个阶段：

- 选择要研究的智能活动。
- 开发能够模仿的逻辑符号结构（例如“如果条件1和条件2...那么结果”）。
- 将此结构的效率与真实的智能活动进行比较。

请注意，符号人工智能更关注模仿智能，而不是解释它。与此同时，还有另一条研究路线，它使用的机器架构大致基于人脑。这些人工神经网络应该从示例中学习，其“知识”存储在分布在一组权重中的表示中。

连接主义或神经网络方法的前提是，直觉知识无法在一组形式化规则中被捕获。它假设

### 2.2 大脑与神经网络

大脑的物理结构对于模拟大脑功能和理解心智至关重要。对于联结主义者而言，心理过程是大量简单计算连接单元（神经元）行为的聚合结果，这些单元交换着合作与竞争的信号。

这些单元相互连接的形式对于最终产生的心理过程至关重要，正是这一事实使得这种方法被命名为*联结主义*。

这种方法的一些特点如下：

-   信息处理不是集中和顺序的，而是并行且空间分布的。
-   信息存储在连接中，并随着新信息的到来而调整。
-   它对某些计算单元的故障具有鲁棒性。

更多细节请参见 Carvalho [31]。

人工神经网络的研究工作受到了我们对生物神经系统，特别是大脑知识的启发。大脑还有其他我们在此不关心的特征，例如脑叶，或者比神经细胞（神经元）更低层次的描述，并且具有不规则的形状，如图 2.1 所示。

我们将关注使神经元能够作为信息处理设备运行的形态特征。这一特征在于从细胞体发出的纤维束。其中一种纤维——轴突——负责将信息传递给其他神经元。所有其他纤维都是树突，它们携带从其他神经元传递来的信息。树突被其他神经元的突触小体包围，如图 2.1(c) 所示。神经元高度互联。物理细节见表 2.1，我们可以看到大脑是一个非常复杂的系统，一个真正的大脑模型将非常复杂。科学家和医疗专业人员需要详细的模型。然而，统计学家和工程师发现，更简单的模型可以轻松构建并有效操作。作为统计学家，我们将持这样的观点：大脑模型被用作构建人工神经网络的灵感，就像鸟的翅膀是飞机机翼的灵感一样。表 2.1 还以处理器 IBM zEC12 为参考进行了两项比较。

更多细节请参见 Wilde [223]、Gurney [82] 和 Carvalho [31]。

### 2.3 人工神经网络与图示

一个人工神经元可以通过三个基本要素来识别：

1.  一组突触，每个突触都有一个权重特征，当权重为正时，表示突触是兴奋性的；当权重为负时，表示是抑制性的。连接到神经元 $k$ 的突触 $j$ 的输入信号 $x_j$ 乘以突触权重 $w_{jk}$。
2.  求和——对输入信号进行加权求和（按各自的突触权重）。
3.  激活函数——限制神经元输出的幅度。

图 2.2 展示了一个人工神经元模型，以网络图形式呈现。

-   神经元用圆圈和方框表示，而神经元之间的连接用箭头表示。
-   圆圈代表观测变量，名称显示在圆圈内。
-   方框代表根据一个或多个参数计算出的值。方框内的符号表示函数类型。
-   箭头表示箭头的源是箭头目的地计算函数的参数。每个箭头通常有一个权重或待估计的参数。
-   粗线表示两端的值需要通过相同的准则（如最小二乘法、最大似然法等）进行拟合。

**图 2.2**
人工神经元模型。

-   人工神经网络由若干人工神经元组成，基于生物神经元的排列方式。
-   每个人工神经元由一个或多个输入和一个输出构成。这些输入可能是其他神经元的输出，而输出可能是其他神经元的输入。输入乘以权重并与一个常数求和；然后这个总和通过激活函数。该函数的目标是激活或抑制下一个神经元。
-   从数学上讲，我们用以下形式描述第 $k$ 个神经元：

$$u_k = \sum_{j=1}^{p} w_{kj}x_j \text{ 且 } y_k = \varphi(u_k - w_{k0}), \quad (2.1)$$

其中 $x_0, x_1, \ldots, x_p$ 是输入；$w_{k1}, \ldots, w_{kp}$ 是突触权重；$u_k$ 是线性组合的输出；$w_{k0}$ 是偏置；$\varphi(\cdot)$ 是激活函数，$y_k$ 是神经元输出。

人工神经网络的第一层称为*输入层*，由输入 $x_p$ 构成，最后一层是*输出层*。中间层称为*隐藏层*。
层数和每层神经元的数量由问题的性质决定。
一个值向量一次性呈现给人工神经网络的所有输出单元，称为*案例、示例、模式、样本*等。更多细节请参见 Sarle [187] 和 Haykin [86]。

### 2.4 激活函数

神经元的激活函数可以是多种类型。最常见的类型如图 2.3 所示。

恒等函数的导数是 1。阶跃函数的导数未定义，这就是它不被使用的原因。

如图 2.3d 和 2.3e 所示的 Sigmoid 函数易于计算。逻辑函数的导数是 $\varphi_1(x)(1 - \varphi_1(x))$。

对于双曲正切，导数是

$1 - \varphi_3^2(x)$。 (2.2)

另见 Haykin [86]、Iyengar 等 [99] 和 Orr [156]。

### 2.5 网络架构

架构指的是神经网络中神经元的组织方式。有三种不同类别的网络架构（见 Haykin [86]）。

1.  **单层前馈网络**
在分层神经网络（图 2.4）中，神经元按层组织。一个由*源节点*组成的输入层投射到一个神经元*输出层*，但反之则不然。这种网络严格属于前馈类型。

2.  **多层前馈网络**
这些网络有一个或多个*隐藏层*（图 2.5）。每一层中的神经元仅以它们前一层神经元的输出作为输入。
这种架构涵盖了大多数统计应用。如果每一层中的每个神经元都连接到相邻前一层的每个节点，则称该神经网络是全连接的；否则，它是部分连接的。

3.  **循环网络**
在循环网络中，至少有一个神经元与前一层的另一个神经元连接，并创建一个反馈回路（图 2.6）。
这种架构主要用于优化问题。

**图 2.3** 激活函数：图形和 ANN 表示（续）。

a) 恒等函数（斜坡）。

b) 阶跃或阈值函数。

c) 分段线性函数。

**图 2.3**
（续）

$y = \varphi_1(x) = \frac{1}{1 + \exp(-ax)}$

d) 逻辑函数（sigmoid）。

$y = \varphi_2(x) = 2\varphi_1(x) - 1 = \frac{1 - \exp(-ax)}{1 + \exp(-ax)}$

e) 对称 sigmoid。

$y = \varphi_3(x) = \tanh\left(\frac{x}{2}\right) = \varphi_2(x)$

f) 双曲正切函数。

**图 2.3**
（续）

**表 2.1**
大脑的一些物理特征。

| 神经元数量 | 860 亿 |
| :--- | :--- |
| 突触总数（主处理器的晶体管数量） | 602 万亿（超过 27 亿） |
| 突触/神经元数量 | 7 000 |
| 运算频率（处理器频率） | 平均高达 100 赫兹（超过 50 亿，5 吉赫兹） |
| 人脑体积 | 1 200 cm$^3$ |
| 神经元树突长度 | 2 $\mu$m |
| 大脑重量 | 1.4 kg |
| 神经元重量 | 1.2 $\times$ 10$^{-9}$ g |
| 突触 | 兴奋性和抑制性 |

i. 正常 $\varphi(x) = \Phi(x)$

ii. 小波 $\varphi(x) = \Psi(x)$

g) 径向基函数（一些示例）。

$\varphi(x) = \sum \sum 2^{j/2} \Psi (2^j x - k)$

h) 小波变换。

$y = \varphi(x) = \max(x, 0) = \begin{cases} x & x \geq 0 \\ 0 & x < 0 \end{cases}$

i) 修正线性单元（ReLU）函数。

**图 2.3**

### 2.6 网络训练

网络的训练包括调整突触或权重，其目标是优化网络的性能。从统计学的角度来看，训练对应于在给定一组数据和一个估计准则的情况下，估计模型的参数。

训练可以如下进行：

- 监督学习是带有教师的学习。在这种情况下，每个输入向量及其输出都是已知的，因此我们可以有序地修改网络突触权重以实现预期目标。
- 无监督学习是没有教师的学习。在这种情况下，我们没有对应于每个输入向量的输出。
    - 自组织训练对应于，例如，聚类分析和主成分分析的统计方法。
    - 强化学习训练对应于，例如，信用分配问题。这是将整体结果的信用或责任分配给学习机器做出的每个内部决策的问题。

**图 2.4**
单层网络。

**图 2.5**
多层网络。

### 2.7 柯尔莫哥洛夫定理

大多数传统的多元数据分析过程可以建模为一个映射

$$f : A \rightarrow B$$

其中 $A$ 和 $B$ 是有限集。考虑 Murtagh [148] 中的以下示例：

- (i) $B$ 是一组离散类别，$A$ 是一组表征 $n$ 个观测值的 $m$ 维向量。映射 $f$ 是一个聚类函数，选择合适的 $f$ 是聚类分析的领域。
- (ii) 在降维技术（PCA、FA 等）中，$B$ 是一个包含 $n$ 个点的空间，其维度低于 $A$。在这些情况下，数据分析师的问题是在不精确知道 $B$ 的情况下找到映射 $f$。
- (iii) 当精确知道 $B$ 时，$B$ 的维度低于 $A$，并且 $f$ 将通过判别分析和回归等方法来确定。

大多数神经网络算法也可以被描述为确定一个非线性 $f$ 的方法，其中 $f : A \rightarrow B$，$A$ 是一组 $n$ 个 $m$ 维描述向量，而 $B$ 的某些成员是先验已知的。此外，一些最常见的神经网络据说执行与统计方法相似的任务，例如，多层感知器与回归分析，Kohonen 网络与多维标度，自适应共振理论（ART）与聚类分析。

因此，确定 $f$ 至关重要，这得益于安德烈·柯尔莫哥洛夫关于连续函数表示和逼近的一个定理，我们将在下文简要介绍其历史和发展。

1900年，大卫·希尔伯特教授在巴黎国际数学家大会上提出了23个问题，从这些问题的讨论中“可以期待科学的进步”。其中一些问题与应用有关，从中推导出关于问题解的存在性（而非构造性）的见解。

希尔伯特的第十三个问题对神经网络领域产生了一些影响，因为柯尔莫哥洛夫在1957年解决了它。柯尔莫哥洛夫定理的一个现代变体见于 Rojas [180, p. 265]（或 Bose and Liang [24, p. 158]）。

**定理 2.1（柯尔莫哥洛夫定理）** *“任何在 $I_n = [0, 1]^m$ 上关于 $n$ 个变量 $x_1, x_2, \dots, x_m$ 的连续函数 $f(x_1, x_2, \dots, x_m)$ 都可以表示为*

$$f(x_1, \dots, x_m) = \sum_{q=1}^{2m+1} g \left( \sum_{p=1}^{m} \lambda_p h_q(x_p) \right)$$

*其中 $g$ 和 $h_q$（对于 $q = 1, \dots, 2m + 1$）是单变量函数，$\lambda_p$（对于 $p = 1, \dots, m$）是常数，并且 $g_q$ 函数不依赖于 $f(x_1, \dots, x_m)$。”*

柯尔莫哥洛夫定理陈述了连续函数的精确表示，但没有指出如何获得这些函数。然而，如果我们想逼近一个函数，我们并不要求精确的可重复性，而只要求有界的近似误差。这是神经网络中采用的方法。

从柯尔莫哥洛夫的工作出发，几位作者改进了这种表示，允许在逼近中使用 Sigmoid 函数、傅里叶函数、径向基函数和小波函数。

柯尔莫哥洛夫定理在神经网络中的一些应用见于 Mitchell [145, p. 105]。

- **布尔函数。** 每个布尔函数都可以由某个具有两层神经元的网络精确表示，尽管在最坏情况下，所需的隐藏神经元数量随着网络输入数量呈指数增长。
- **连续函数。** 每个有界连续函数都可以由一个具有两层的网络以任意小的误差来逼近。这种情况下的结果适用于在隐藏层使用 Sigmoid 激活函数，在输出层使用（无阈值的）线性激活函数的网络。所需的隐藏神经元数量取决于要逼近的函数。
- **任意函数。** 任何函数都可以由一个具有三层神经元的网络以任意精度逼近。同样，输出层使用线性激活函数，两个隐藏层使用 Sigmoid 激活函数，并且每个隐藏层所需的神经元数量也取决于要逼近的函数。

### 2.8 模型选择

我们已经看到，数据科学家的兴趣是从 $A$ 到 $B$ 找到或学习一个函数 $f$。在某些情况下（降维、聚类分析），我们没有关于 $B$ 的精确知识，因此使用“无监督”学习一词。相反，“监督”一词通常应用于需要确定 $f$ 但已知 $B$ 的某些知识（例如，判别分析和回归分析）的情况。

在监督学习的情况下，用于确定 $f$ 的算法包括以下阶段：学习，其中使用训练集 $B' \subset B$ 确定映射 $f$；测试，使用测试集 $B'' \subset B$（$B''$ 与 $B'$ 不同）来评估 $f$ 的表现；以及应用。测试和应用阶段统称为泛化。

在多层网络中，柯尔莫哥洛夫的结果为要使用的层数提供了指导。然而，某些问题可能使用两个隐藏层更容易解决。每个隐藏层的单元数量以及用于估计网络权重的训练迭代次数也需要指定。在本节中，我们将讨论这些问题中的每一个。

**图 2.7**
网络拟合：实线表示高方差，虚线表示高偏差。

#### 2.8.1 泛化

泛化是指网络计算的输入-输出映射对于未使用的测试数据是正确的。假设训练将使用网络将应用的环境中的代表性样本。

给定一个大型网络，将数据加载到网络中可能会导致系统记住训练数据，并插入数据中不存在的、要建模的基础函数的特征（如噪声）。

神经网络的训练可以看作是一个曲线拟合问题，如果我们不断改进拟合，最终只会对训练数据得到非常好的拟合。结果，神经网络将无法泛化（插值或预测其他样本值）。

#### 2.8.2 偏差-方差权衡：训练的早停法

考虑图 2.7 中从网络的两次训练中获得的两个函数。
数据由函数 $h(x)$ 生成，数据来自

$$y(x) = h(x) + \epsilon. \tag{2.3}$$

训练数据用圆圈（$\circ$）表示，新数据用加号（$+$）表示。
虚线曲线代表一个简单的模型，它在拟合新数据方面做得不好。我们说该模型存在偏差。实线代表一个更复杂的模型，它在拟合数据方面做得非常出色，因为误差接近于零。然而，它在预测测试数据（或新数据）的值方面可能做得不好。

#### 2.8.3 结构选择

大量的层和神经元会减少偏差，但同时会增加方差。在实践中，通常的做法是尝试几种类型的神经网络，并使用交叉验证来评估其在测试数据上的表现，从而选择拟合效果良好且最简单的网络。

我们可以通过以下两种方式之一来实现这一目标：

-   网络增长；
-   网络剪枝。

#### 2.8.4 网络增长

选择多层网络层数的一种可能策略是考虑一系列规模递增的嵌套网络，如Haykin [85, p. 215]所建议。

-   $p$ 个具有单层且规模递增的网络：$h'_1 < h'_2 < \dots < h'_p$。
-   $g$ 个具有两个隐藏层的网络：第一层规模为 $h_p$，第二层规模递增：$h''_1 < h''_2 < \dots < h''_g$。

类似于之前介绍的早停法，交叉验证方法可用于选择层数以及神经元数量。

#### 2.8.5 网络剪枝

在设计多层感知器时，我们正在构建一个非线性模型，以描述产生用于训练网络的输入-输出样本的现象。与统计学类似，我们需要一个衡量模型（网络）与观测数据拟合程度的度量。

因此，性能度量应包含一个用于选择模型结构（网络参数数量）的标准。统计文献中描述了各种识别或选择标准。与这些方法相关的Akaike、Hannan、Rissanen和Schwartz等名字，其共同的组合形式为：

> $$\left( \begin{array}{c} \text{模型复杂度} \ \text{标准} \end{array} \right) = \left( \begin{array}{c} \text{性能} \ \text{度量} \end{array} \right) + \left( \begin{array}{c} \text{模型复杂度} \ \text{惩罚项} \end{array} \right)$$

各种标准之间的基本区别在于模型复杂度惩罚项。

在反向传播学习或其他监督学习程序的背景下，学习目标是找到一个使总风险最小化的权重向量

> $$R(W) = E_s(W) + \lambda E_c(W) \quad (2.4)$$

其中 $E_s(W)$ 是一个标准性能度量，它同时依赖于网络和输入数据。在反向传播学习中，它通常被定义为均方误差。此外，$E_c(W)$ 是一个仅依赖于模型的复杂度惩罚项。

正则化参数 $\lambda$ 表示复杂度项相对于性能度量的重要性。当 $\lambda = 0$ 时，网络完全由训练样本决定。当 $\lambda$ 很大时，意味着训练样本不可靠。

请注意，这个带有均方误差的风险函数与统计学中的岭回归以及Tikhonov关于不适定问题或正则化理论的工作密切相关（参见Orr [156] 和 Haykin [85, p. 219]）。

Haykin [85, p. 220] 描述的神经网络中使用的一种复杂度惩罚项是

$$E\{w\} = \sum_i \frac{(w_i/w_o)^2}{1 + (w_i/w_o)^2}, \quad (2.5)$$

其中 $w_0$ 是一个预设参数。使用此标准，值较小的权重 $w_i$ 应被消除。

另一种消除网络中连接的方法，直接作用于单元的消除，由Park等人 [159] 提出并应用。它包括应用PCA（主成分分析），步骤如下：

-   (i) 初始训练一个具有任意大的隐藏模式数量 $P$ 的网络；
-   (ii) 对隐藏层输出的协方差矩阵应用PCA；
-   (iii) 选择重要成分的数量 $P^*$（通过常用标准之一：特征值大于1、解释方差比例等）；
-   (iv) 如果 $P^* < P$，则通过检查隐藏模式与所选主成分之间的相关性，从 $P$ 个节点中选出 $P^*$ 个。

请注意，得到的网络并不总是具有最优数量的单元。网络可能会通过增加少量单元来提高其性能。

### 2.9 McCulloch-Pitt 神经元

McCulloch-Pitt 神经元是一种二进制阈值的计算单元，也称为线性阈值单元（LTU）。该神经元接收输入的加权和，如果该和大于阈值，则输出值为1，如图2.9所示。

数学上，我们将此模型表示为

$$y_k = \varphi \left( \sum_{j=1}^p \omega_{kj} - \omega_o \right), \quad (2.6)$$

其中 $y_k$ 是神经元 $k$ 的输出，$\omega_{jk}$ 是神经元 $j$ 到神经元 $k$ 的权重，$x_j$ 是神经元 $j$ 的输出，$\omega_o$ 是神经元 $k$ 的阈值，$\varphi$ 是定义为

$$\varphi(\text{input}) = \begin{cases} 1 & \text{if input} \ge \omega_0 \\ -1 & \text{otherwise} \end{cases}. \quad (2.7)$$

的激活函数。

### 2.10 Rosenblatt 感知器

Rosenblatt 感知器是一个包含多个 McCulloch-Pitt 神经元的模型。图2.10展示了一个具有两层神经元的此类模型。
单层感知器等价于一个线性判别器：

$\omega_j x_j - \omega_0$ (2.8)

该感知器创建一个输出，指示其属于类别1或-1（或0）。即

$y = \text{Out} = \begin{cases} 1 & \sum \omega_i x_i - \omega_0 \geq 0 \\ 0 & \text{otherwise}. \end{cases}$ (2.9)

常数 $\omega_0$ 在计算术语中被称为阈值或偏置。在感知器中，权重是约束条件，变量是输入。由于目标是估计（或学习）最优权重，与其他线性判别器一样，下一步是训练感知器。

感知器使用样本通过顺序学习程序进行训练以确定权重，步骤如下：样本按顺序呈现，对于每个错误的输出，调整权重以纠正错误。如果输出正确，则不调整权重。该过程的方程为：

$\omega_i(t + 1) = \omega_i(t) + \Delta \omega_i(t)$ (2.10)
$\omega_0(t + 1) = \omega_0(t) + \Delta \omega_0(t)$ (2.11)

以及

$$\Delta \omega_i(t) = (y - \hat{y})x_i$$ (2.12)
$$\Delta \omega_0(t) = (y - \hat{y}).$$ (2.13)

形式上，时刻 $t$ 的实际权重是 $\omega_i(t)$，新权重是 $\omega_i(t + 1)$，$\Delta \omega_i(t)$ 是调整或校正因子，$y$ 是正确值或真实响应，$\hat{y}$ 是感知器输出，$a$ 是输出 $\hat{y} = f(a)$ 的激活值（$a = \omega_i x_i$）。

初始权重值通常是开区间 $(0, 1)$ 内的随机数。样本的顺序呈现无限期地持续，直到满足某个停止标准。例如，如果呈现了100个样本且没有错误，训练将完成。然而，如果存在错误，则所有100个样本将再次呈现给感知器。每个呈现周期称为一个epoch。为了使学习和收敛更快，可以在算法中进行一些修改。例如，

-   (i) 归一化数据：所有输入变量必须在开区间 $(0, 1)$ 内。
-   (ii) 在权重更新过程中引入一个*学习率* $\alpha$，即 $\alpha \omega_i$。$\alpha$ 的值是开区间 $(0, 1)$ 内的一个数。

感知器收敛定理指出，当两类线性可分时，训练保证收敛，但不保证其速度。因此，如果存在一个线性判别器并且可以无误地分离类别，训练过程将找到该直线或分离平面，但不知道需要多长时间才能找到它（图2.11）。

表2.2说明了本节针对图2.11示例的计算结果。这里在一个epoch内实现了收敛。此处 $\alpha = 0.25$。

### 2.11 Widrow的Adaline与Madaline

另一种由Widrow和Hoff开发的神经元模型被称为ADALINE（自适应线性元件），它使用最小均方误差（LMS）方法进行训练。其泛化形式是由多个ADALINE组成的结构，即MADALINE。

感知器（或LTU）与ADALINE的主要区别在于激活函数。感知器使用阶跃或阈值函数，而ADALINE使用恒等函数，如图2.12所示。

对于一组样本，训练的性能度量为

$$D_{MLS} = (\tilde{y} - y)^2. \tag{2.14}$$

LMS训练的目标是找到使$D_{MLS}$最小化的权重。

对于一个二维神经元，设$w_0 = -1$，$w_1 = 0.5$，$w_2 = 0.3$，$x_1 = 2$，$x_2 = 1$，比较ADALINE和感知器的训练过程，其激活值为：

$a = 2 \times 0.5 + 1 \times 0.3 - 1 = 0.3.$ (2.15)

表2.3给出了该样本情况下的更新结果。

**表2.3**
权重更新比较。

| | 感知器 | Adaline |
|---|---|---|
| $\tilde{y}$ | 1 | 0.3 |
| $w_1(t+1)$ | $0.5 + (0 - 1).2 = -1.5$ | $0.5 + (0 - 0.3) = -0.1$ |
| $w_2(t+1)$ | $0.3 + (0 - 1).2 = -0.7$ | $0.3 + (0 - 0.3).1 = 0$ |
| $w_0(t+1)$ | $-1 + (0 - 1) = -2$ | $-1 + (0 - 0.3) = -1.3$ |

用于更新权重的技术称为梯度下降。感知器和LMS都在寻找一个线性分隔器。只有当类别是线性可分时，才能得到合适的直线或平面。为了克服这一限制，可以使用下一章更通用的神经网络模型。

### 2.12 术语

尽管许多神经网络与统计模型相似，但在神经计算领域已经发展出了一套不同的术语。表2.4有助于将神经网络语言翻译成统计学语言[188]。本节的参考文献中提供了一些进一步的术语表。有些术语相当专业，例如，我们建议统计和数据挖掘术语参考Addrians和Zanringe [5]，统计学家和神经科学家参考Gurney [82]。

**表2.4**
术语

| 神经网络术语 | 统计学术语 |
| :--- | :--- |
| 从带噪声的数据中泛化并评估其准确性 | 统计推断 |
| 希望能够泛化到的所有案例的集合 | 总体 |
| 总体中某个值的函数，例如均值或全局最优的突触权重 | 参数 |
| 样本中某个值的函数，例如均值或学习到的突触权重 | 统计量 |
| 神经元、神经码、单元、节点、处理元件 | 一个简单的线性或非线性计算元件，接受一个或多个输入，计算其函数，并可能将结果导向一个或多个其他神经元 |
| 神经网络 | 一类灵活的非线性回归和判别模型、数据降维模型以及非线性动力系统，由通常数量众多且以复杂方式互连、通常分层组织的神经元构成 |
| 统计方法 | 线性回归和判别分析、模拟退火、随机搜索 |
| 架构 | 模型 |
| 训练、学习、自适应 | 估计、模型拟合、优化 |
| 分类 | 判别分析 |
| 映射、函数逼近 | 回归 |
| 有监督学习 | 回归、判别分析 |
| 无监督学习、自组织 | 主成分分析、聚类分析、数据降维 |
| 竞争学习 | 聚类分析 |
| 赫布学习、Cottrell-Munzo-Zipser技术 | 主成分分析 |
| 训练集 | 样本、构建样本 |
| 测试集、验证集 | 留出样本 |
| 模式、向量、示例、案例 | 观测、案例 |
| 二元（0/1）、二值或双极（-1/1） | 二元、二分 |
| 输入 | 自变量、预测变量、回归变量、解释变量、载体 |
| 输出 | 预测值 |
| 前向传播 | 预测 |
| 训练值 | 因变量、响应变量 |
| 目标值 | 观测值 |
| 训练参数 | 包含输入和目标值的观测 |
| 移位寄存器、（抽头）（时间）延迟（线）、输入窗口 | 滞后值 |
| 误差 | 残差 |
| 噪声 | 误差项 |
| 泛化 | 插值、外推、预测 |
| 误差条 | 置信区间 |
| 预测 | 预报 |
| ADALINE（自适应线性神经元） | 线性两组判别分析（非Fisher，而是通用的） |
| （无隐藏层）感知器 | 广义线性模型（GLIM） |
| 激活函数、信号函数、传递函数 | GLIM中的逆链接函数 |
| Softmax | 多项逻辑函数 |
| 压缩函数 | 定义域无限的有界函数 |
| 半线性函数 | 可微的非递减函数 |
| Phi-机 | 线性模型 |
| 线性单隐藏层感知器 | 最大冗余分析、工具变量的主成分 |
| 单隐藏层感知器 | 投影追踪回归 |
| 权重、突触权重 | （回归系数、参数估计） |
| 偏置 | 截距 |
| 统计量的期望值与相应真实值（参数）之差 | 偏差 |
| OLS（正交最小二乘） | 前进逐步回归 |
| 概率神经网络 | 核判别分析 |
| 广义回归神经网络 | 核回归 |
| 拓扑分布式编码 | （广义）可加模型 |
| 自适应向量量化 | K-means聚类分析的收敛性存疑的迭代算法 |
| 自适应共振理论 $2^n d$ | Hartigan的leader算法 |
| 学习向量量化 | 使用初步聚类分析的一种分段线性判别分析形式 |
| 对向传播 | 基于k-means聚类的回归图 |
| 编码、自联想 | 降维（自变量和因变量相同） |
| 异联想 | 回归、判别分析（自变量和因变量不同） |
| 时期 | 迭代 |
| 连续训练、增量训练、在线训练、瞬时训练 | 通过差分方程每次更新一个观测的估计值，如随机逼近中 |
| 批量训练、离线训练 | 在每次完整遍历数据后更新估计值，如大多数非线性回归算法中 |
| 快捷方式、跳线、旁路连接、直接线性前馈（从输入到输出的直接连接） | 主效应 |
| 函数链接 | 迭代项或变换 |
| 二阶网络 | 二次回归、响应面模型 |
| 高阶网络 | 多项式回归、带迭代项的线性模型 |
| 内星、外星 | 收敛性存疑的近似算术平均或质心的迭代算法 |
| Delta规则、ADALINE规则、Widrow-Hoff规则、LMS规则 | 通过最小二乘训练线性感知器的收敛性存疑的迭代算法，类似于随机逼近 |
| LMS（最小均方） | OLS（普通最小二乘）（见上文LMS规则） |
| 通过最小化平方误差中位数进行训练 | LMS（最小中位数平方） |
| 广义Delta规则 | 通过最小二乘训练非线性感知器的收敛性存疑的迭代算法，类似于随机逼近 |

| 神经网络术语 | 统计学术语 |
|---|---|
| 反向传播 | 计算多层感知器的导数及基于此的各种算法（如广义Delta规则） |
| 权重衰减，正则化 | 收缩估计，岭回归 |
| 抖动 | 添加到输入以平滑估计的随机噪声 |
| 生长，剪枝，脑损伤，自组织，个体发育 | 子集选择，模型选择，事前估计 |
| 最优脑外科医生 | Wald检验 |
| 相对熵，交叉熵 | Kullback-Leibler散度 |
| 证据框架 | 经验贝叶斯估计 |

更多细节请参阅 Gurney [82]、Kasabov [109]、Addrians 和 Zanringe [5]、Fausett [69]、Stegemann 和 Buenfeld [198]、Sarle [187]、Sarle [188] 以及 Arminger 和 Enache [8]。

### 2.13 Python 简明运行指南

Python 是一种非常灵活的编程语言，可用于多种操作系统。事实上，其中一些系统已经预装了 Python。如果需要安装，你可以使用操作系统中的包管理器，例如，如下所示。

```
sudo apt-get install python
```

另一个选择是从官方网站<sup>1</sup>下载软件。
一些系统默认没有安装科学计算库。一个解决方案是使用如下命令安装这些库：

<sup>1</sup>https://www.python.org/downloads/

```
sudo apt-get install python-numpy python-scipy
sudo apt-get install python-matplotlib python-sklearn
```

另一个选择是使用 `pip` 命令，它用于安装和管理软件包。

```
sudo apt-get install python-pip
python -m pip install numpy scipy matplotlib sklearn
```

根据操作系统的不同，安装命令可能会有所变化。另一个解决方案是安装一个科学 Python 发行版²。如果你在 Windows 上安装了 Anaconda（一个科学 Python 发行版），那么你可以使用 **Anaconda Navigator** 软件或在 **Anaconda Prompt** 中使用 `conda` 命令来安装包，如下所示。

```
conda install -c anaconda pandas
```

我们可以使用任何文本编辑器编写程序，并通过命令行运行它。我们可以使用操作系统上的集成开发环境（IDE），如 Spyder，或在网页浏览器上使用 Jupyter notebook。我们可以在命令行界面中使用 Python 在笔记本上交互式地运行命令，或者通过操作系统命令提示符上的可执行文件 `python` 命令运行。如果操作系统配置了 PATH 以便找到 python，我们可以在任何目录或文件夹中运行。否则，我们需要找到 python 安装在哪个目录或文件夹中。在 Python 提示符下，我们可以运行经典的 `print("Hello World!")`。在 Windows 上，我们会有如下输出。

```
C:\Users\MyLogin\Desktop>..\Anaconda2\python.exe
Python 2.7 |Anaconda, Inc.| (...) [...] on win32
Type "help", "copyright", "credits" or "license" ....
>>> print ("Hello World!")
Hello World!
```

²https://scipy.org/install.html

```
>>> exit()

C:\Users\MyLogin\Desktop>
```

我们直接从 ..\Anaconda2 目录调用了 Python。如果你安装了 Anaconda，你可以调用 **Anaconda Prompt**，并输入 `python` 而无需担心正确的目录。要退出 Python，你可以输入 `quit()`，要关闭 Anaconda Prompt，你可以输入 `exit`。
在 Linux 上，情况略有不同，输出如下。

```
MyLogin@MyMachine:~$ python
Python 2.7 (default, ...)
[GCC 4.8.4] on linux2
Type "help", "copyright", "credits" or "license" ...
>>> print("Hello World!")
Hello World!
>>> exit()
MyLogin@MyMachine:~$
```

有关一些 Python 命令的快速参考，请参阅附录 A。我们不必交互式运行，而是可以将命令组织到一个文件中，并在命令行中将该文件作为脚本运行。此外，我们可以使用命令行参数来设置变量。参见程序 2.1 中的 Python 编程示例。第 1 行调用用于收集参数的库，即用户插入的参数。第一个参数在第 4 行收集，第二个在第 5 行收集。第 2 行调用用于统计的库，该库在第 8 行中使用。注意第 7 行和第 8 行只是一条命令行。在某些情况下，我们可以拆分命令行。在这种情况下，`print` 中的符号 + 允许我们拆分命令行。

#### 程序 2.1
在 Python 中计算二项式。

```
1  import sys # load system module
2  import scipy.stats # load statistics module
3
4  f = int(sys.argv[1]) # extract the 1st argument
5  s = int(sys.argv[2]) # extract the 2nd argument
6
7  print ( "Binomial("+str(f)+","+str(s)+") = "+
8  str(scipy.special.comb(f, s, exact=True)) )
```

![](img/7620273a47b00576c3cb6bfd66ff79ba_45_0.png)

**图 2.13**
Python 中的正态分布。

我们可以在命令行中运行它。根据操作系统的不同，命令行中可能有不同的提示符，但我们如下运行 Python 脚本。

```
$ python test.py 5 3
Binomial(5,3) = 10

$ python test.py 3 5
Binomial(3,5) = 0
```

请注意，Python 脚本的文件名通常具有小写的扩展名 ".py"。

我们还可以创建一个包含 500 个样本的数据集，这些样本服从均值为 0、标准差为 1 的正态分布。之后，我们可以绘制直方图及其正态分布。图 2.13 显示了程序 2.2 中脚本的一个可能结果。此示例在使用前加载模块。通常，我们在脚本开头设置所有模块。第 2 行生成数据集，该数据集被视为示例的样本。第 5 行生成直方图。第 8 行生成一个包含 100 个元素的元组 x，范围从 -5 到 5。第 9 行计算概率密度函数（PDF）。第 12 行绘制 PDF，第 13 行显示带有绘图的直方图。使用像 Spider 这样的 IDE，程序员可以更有效地探索变量并学习 Python 编程语言。

#### 程序 2.2
Python 中的正态分布

```
1  from scipy.stats import norm
2  sample = norm.rvs(loc=0, scale=1, size=500)
3
4 from pylab import hist
5 hist(sample, density=True, alpha=.5)
6
7 from numpy import linspace
8 x = linspace(-5,5,100)
9 pdf = norm.pdf(x)
10
11 from pylab import plot, show
12 plot(x, pdf, 'blue')
13 show()
```

## 一些常见的神经网络模型

本章介绍常见的神经网络：多层前馈网络、联想网络、Hopfield 网络、循环网络、径向基函数网络、小波网络、卷积网络和混合专家网络。文中提到了神经网络与统计模型之间的接口，也提到了深度学习。

### 3.1 多层前馈网络

本节讨论使用多个按层排列的感知器的网络。该模型能够解决非线性可分的问题，如图 3.1 所示（使用 ADALINE 的层没有意义，因为其结果输出将是线性的）。为了训练，需要一个新的学习规则。
原始的感知器学习无法扩展到多层网络，因为输出函数不可微。如果要调整网络中任何位置的权重，必须知道它对网络输出的影响，从而知道误差。为此，必须找到误差或准则函数相对于该权重的导数，就像在 ADALINE 的 Delta 规则中使用的那样。因此，新的激活函数必须是非线性的，否则无法实现非线性可分函数，尽管它是可微的。在多层网络中最常用且成功的是 sigmoid 函数。
在给出广义 Delta 规则（称为反向传播）的一般公式之前，我们针对图 3.1(a) 的异或（XOR）问题，使用图 3.2 的网络，给出一个数值示例，使用以下输入和初始权重。
图 3.2 的神经网络有一个包含 2 个神经元的隐藏层，一个包含 4 个样本的输入层和一个输出层神经元。
表 3.1 展示了 XOR 问题中一个样本 (1, 1) 的前向计算。
表 3.2 给出了 XOR 示例的误差反向传播的计算。
表 3.3 给出了该算法步骤的权重调整。
此更新过程的性能与任何梯度下降算法一样存在相同的缺点。在神经网络文献中，已经提出了几种启发式规则来提高其性能，例如将输入归一化为

## 一些常见的神经网络模型

(e) 可由两层感知器分离。

图 3.1
问题类别。

## 多层前馈网络

**图 3.2**
前馈网络。

**表 3.1**
前向计算。

| 神经元 | 输入 | 输出 |
| :--- | :--- | :--- |
| 3 | .1 + .3 + .2 + .6 | 1/(1 + exp(-.6)) = .65 |
| 4 | -2.2 + .4 - .3 - .1 | 1/(1 + exp(.1)) = .48 |
| 5 | .5 × .65 - .4 × .48 + .4 = .53 | 1/(1 + exp(-.53)) = .63 |

在开区间 (0, 1) 内。初始权重在区间 -0.5 和 0.5 之间随机选择。包含动量参数可以加速收敛。这里，我们只介绍该算法的一般公式。

#### 反向传播算法

设 $L$ 为层数。不同的层记为 $\mathcal{L}_1$（输入层）、$\mathcal{L}_2, \dots, \mathcal{L}_M$（输出层）。我们假设输出有 $M$ 个神经元。当神经元 $i$ 和 $j$ 连接时，一个权重 $w_{ij}$ 与该连接相关联。在多层前馈网络中，只有后续层中的神经元才能连接：

**表 3.2**
误差反向传播。

| 神经元 | 误差 | 趋势调整 |
| :--- | :--- | :--- |
| 5 | .63 × (1 - .63) × (0 - .63) = -.147 | -.147 |
| 4 | .48 × (1 - .48) × (-.147) × (-.4) = .015 | .015 |
| 3 | .65 × (1 - .65) × (-.147) × (-.4) = -.017 | -.017 |

**表 3.3**
权重调整。

| 权重 | 值 |
|---|---|
| $w_{45}$ | $-.4 + (-.147) \times .48 = -.47$ |
| $w_{35}$ | $.5 + (-.147) \times .65 = .40$ |
| $w_{24}$ | $.4 + (.015) \times 1 = .42$ |
| $w_{23}$ | $.3 + (-.017) \times 1 = .28$ |
| $w_{14}$ | $-.2 + (.015) \times 1 = .19$ |
| $w_{13}$ | $.1 + (-.017) \times 1 = .08$ |
| $w_{05}$ | $.4 + (-.147) = .25$ |
| $w_{04}$ | $-.3 + (.015) = -.29$ |
| $w_{03}$ | $.2 + (-.017) = .18$ |

$\omega_{ij} = 0 \Rightarrow i \in \mathcal{L}_{l+1}, \ j \in \mathcal{L}_l \ 1 \leq l \leq L - 1.$

状态由输入和神经元 $j$ 决定，并由 $z_j$ 表征。网络运行如下。输入层将 $z_j$ 分配给 $\mathcal{L}_1$ 中的神经元 $j$。$\mathcal{L}_2$ 中神经元的输出为

$$z_k = f \left( \sum_{j \in \mathcal{L}_1} \omega_{kj} z_j \right) \ k \in \mathcal{L}_2, \tag{3.1}$$

其中 $f$ 是一个激活函数，对所有参数值都有导数。对于任意层中的神经元 $m$，我们简写为

$$a_m = \sum_{j \in \mathcal{L}_{l-1}} \omega_{mj} z_j \ 2 \leq l \leq L, \tag{3.2}$$

其中第 $l - 1$ 层的输出是已知的，

$$z_m = f(a_m) \ m \in \mathcal{L}_l. \tag{3.3}$$

我们专注于当一个样本（或模式）呈现给网络时权重的选择。期望输出、真实值或目标将记为 $t_k, k \in \mathcal{L}_L (k = 1, \dots, M)$。

我们希望调整权重的初始猜测以减小

$$D_{LMS} = \sum_{k \in \mathcal{L}_L} (t_k - f(a_k))^2. \tag{3.4}$$

如果函数 $f$ 是非线性的，那么 $D$ 是权重的非线性函数，多层网络的梯度下降算法如下。

权重的更新与 $D$ 关于权重的梯度成正比，权重 $\omega_{mj}$ 的变化量为

$$\Delta\omega_{mj} = -\alpha \frac{\partial D}{\partial \omega_{mj}} \quad m \in \mathcal{L}_l, \; j \in \mathcal{L}_{l-1}, \qquad (3.5)$$

其中 $\alpha$ 称为*学习率*。对于最后一层和倒数第二层，通过将 (3.3) 和 (3.4) 代入 (3.5) 得到更新，我们有

$$\begin{aligned} \Delta\omega_{mj} &= -\alpha \frac{\partial}{\partial \omega_{mj}} \sum_{p \in \mathcal{L}_L} \left[ t_p - f \left( \sum_{q \in \mathcal{L}_{L-1}} \omega_{pq} z_q \right) \right]^2 \\ &= -\alpha 2 \sum_{p \in \mathcal{L}_L} (t_p - f(a_p)) (-f'(a_p)) \sum_{g \in \mathcal{L}_{L-1}} \delta_{pm} \delta_{gj} z_g \qquad (3.6) \\ &= -\alpha 2 (t_m - f(a_m)) f'(a_m) z_j \quad m \in \mathcal{L}_L, j \in \mathcal{L}_{L-1}. \end{aligned}$$

我们假设神经元能够计算函数 $f$ 及其导数 $f'$。误差 $2\alpha (t_m - f(a_m)) f'(a_m)$ 可以被发送回（或传播回）神经元 $j \in \mathcal{L}_{L-1}$。值 $z_j$ 存在于神经元 $j$ 中，因此神经元可以计算 $\Delta\omega_{mj}$。以类似的方式，可以推导出以 $\mathcal{L}_{L-1}$ 结尾的权重的更新，因此

$$\begin{aligned} \Delta\omega_{mj} &= -\alpha \frac{\partial}{\partial \omega_{mj}} \sum_{p \in \mathcal{L}_L} \left\{ t_p - f \left[ \sum_{g \in \mathcal{L}_{L-1}} \omega_{pg} f(\omega_{qr} z_r) \right] \right\}^2 \\ &= -\alpha 2 \sum_{p \in \mathcal{L}_L} [t_p - f(a_p)] (-f'(a_p)) \sum_{g \in \mathcal{L}_{L-1}} \delta_{gm} \delta_{xj} z_r \qquad (3.7) \\ &= -\alpha 2 \sum_{p \in \mathcal{L}_L} (t_p - f(a_p)) f'(a_p) \omega_{pm} f'(a_m) z_j, \quad m \in \mathcal{L}_{L-1}, j \in \mathcal{L}_{L-2}. \end{aligned}$$

现在，$2\alpha \sum_{p \in \mathcal{L}_L} [t_p - f(a_p)] f'(a_p) \omega_{pm}$ 是从层 $\mathcal{L}_L$ 发送到层 $\mathcal{L}_{L-1}$ 中神经元 $m$ 的误差的加权和。神经元 $m$ 使用 $\omega_{pm}, p \in \mathcal{L}_p$ 计算这个量，将这个量乘以 $f'(a_m)$，并将其发送给神经元 $j$，神经元 $j$ 可以计算 $\Delta\omega_{mj}$ 并更新 $\omega_{mj}$。

这个权重更新是按层递减的顺序对每一层进行的，直到 $\Delta_{mj}, m \in \mathcal{L}_2, j \in \mathcal{L}_1$。这就是熟悉的反向传播算法。注意，对于 sigmoid（对称或逻辑）和双曲激活函数，其导数的性质使得实现反向传播算法更容易。更多细节请参见 Wilde [223] 和 Picton [166]。

### 3.2 联想网络和 Hopfield 网络

在无监督学习中，我们有以下几类学习规则：

- 竞争学习
- Hebbian 学习

当使用竞争学习时，神经元之间相互竞争以更新权重。这些算法已用于分类、信号提取、聚类。使用这些规则的网络示例有 ART（自适应共振理论）和 SOM（自组织映射）网络。

Hebbian 学习基于神经学家 Hebb 的权重实际化工作。该算法已用于特征提取、联想记忆。使用这些规则的网络示例有：Hopfield 和 PCA（主成分分析）网络。到目前为止，我们讨论的神经网络都是以监督方式训练的。在本节中，我们从联想网络开始，引入允许无监督学习的简单规则。尽管它们的规则很简单，但它们构成了后面章节中更强大网络的基础。

联想记忆的功能是识别先前学习过的输入向量，即使在添加了一些噪声的情况下也是如此。我们可以区分三种联想网络：

- *异联想网络*：将 $p$ 维空间中的 $m$ 个输入向量 $x^1, x^2, \dots, x^m$ 映射到 $k$ 维空间中的 $m$ 个输出向量 $y^1, y^2, \dots, y^m$，使得 $x^i \rightarrow y^i$。
- *自联想网络*是异联想网络的特殊子集，其中每个向量与自身相关联，即对于 $i = 1, \dots, n$，$y^i = x^i$。网络的功能是纠正带噪声的输入向量。
- *模式识别*（聚类）网络是异联想网络的一种特殊类型。每个向量与标量（类别）$i$ 相关联。网络的目标是识别输入模式的类别。

图 3.3 总结了这三种网络。

这三种联想网络可以用单层神经元实现。图 3.4 显示了无反馈的异联想网络的结构。

设 $W = (\omega_{ij})$ 为 $p \times k$ 权重矩阵。行向量 $x = (x_1, \dots, x_p)$ 和恒等激活产生激活

$$y_{1 \times k} = x_{1p} W_{p \times k}.$$

获得 $W$ 元素以记忆一组 $n$ 个关联 $(x^i y^i)$ 的基本规则是

$$W_{p \times k} = \sum_{i=1}^{n} x_{p \times 1}^{i'} \circ y_{1k}^{i},$$

### 3.3 联想网络与Hopfield网络

**图 3.3**
联想网络的类型。

**图 3.4**
联想网络。

对于 $n$ 个观测值，令 $X$ 为 $n \times p$ 矩阵，其行是输入向量；$Y$ 为 $n \times k$ 矩阵，其行是输出向量。因此，

$$W_{p \times k} = X'_{p \times n} \circ Y_{nk}.$$
(3.10)

用矩阵表示，我们也有

$$Y = XW.$$
(3.11)

尽管缺乏生物学依据，但获得权重矩阵的一种解决方案是 OLAM（最优线性联想记忆）。如果 $n = p$，$X$ 是方阵且可逆，则 (3.8) 的解为

$$W = X^{-1}Y.$$
(3.12)

如果 $n < p$ 且输入向量线性无关，最优解为

$$W_{p \times k} = (X'_{pn} X_{np})^{-1} X'_{pn} Y,$$
(3.13)

它最小化 $||WX - Y||^2$，且 $(X'X)^{-1}X'$ 是 $X$ 的伪逆。如果输入向量线性相关，我们必须使用正则化理论（类似于岭回归）。

更新权重的生物学依据是使用 Hebb 规则

$$W = \eta X'Y$$ (3.14)

其中 $\eta$ 是 $(0, 1)$ 中的学习参数。

联想网络可用于识别（如人脸、图形等）、压缩（如图像）和函数优化（如 Hopfield 网络）。

我们将通过文献中的一些例子来介绍这些联想网络。

考虑 Abdi 等人 [1] 的例子，我们希望使用 Hebb 学习将一组示意图人脸（如图 3.5 所示）存储在联想记忆中。每张人脸由一个 4 维二进制向量表示，记为 $x^i$，其中每个元素对应图 3.6 中的一个特征。

假设我们从 $\eta = 1$ 开始。

$$W_0 = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

第一张人脸通过修改权重存储到记忆中：

$$W_1 = W_0 + \begin{bmatrix} 1 \\ 1 \\ 1 \\ -1 \end{bmatrix} [1 \quad 1 \quad 1 \quad -1] = \begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 \\ -1 & -1 & -1 & -1 \end{bmatrix},$$

第二张人脸存储为：

$$W_2 = W_1 + \begin{bmatrix} -1 \\ -1 \\ 1 \\ 1 \end{bmatrix} [-1 \quad -1 \quad 1 \quad 1] = \begin{bmatrix} 2 & 2 & 0 & 0 \\ 2 & 2 & 0 & 0 \\ 0 & 0 & 2 & -2 \\ 0 & 0 & -2 & +2 \end{bmatrix},$$

依此类推，直到

$$W_{10} = W_9 + \begin{bmatrix} 1 \\ 1 \\ -1 \\ 1 \end{bmatrix} [1 \quad 1 \quad -1 \quad 1] = \begin{bmatrix} 10 & 2 & 2 & 6 \\ 2 & -10 & 2 & -2 \\ 2 & 2 & 10 & -2 \\ 6 & -2 & -2 & 10 \end{bmatrix}.$$

另一个重要的联想网络是 Hopfield 网络。在介绍中，我们紧密遵循 Chester [38]。Hopfield 网络是递归的、全互连的，每个神经元将其输出馈送到所有其他神经元。其概念是所有神经元在一个封闭的反馈回路中来回传输信号，直到它们的状态变得稳定。Hopfield 拓扑结构如图 3.7 所示。

图 3.8 提供了具有九个神经元的 Hopfield 网络示例。操作如下：

假设有三个 9 维向量 $\alpha$、$\beta$ 和 $\gamma$。

$$\alpha = (101010101) \quad \beta = (110011001) \quad \gamma = (010010010).$$

将这些向量中的每个 0 替换为 $-1$，将它们转换为双极形式 $\alpha^*$、$\beta^*$、$\gamma^*$。

$$\alpha^* = (1 \ -1 \ 1 \ -1 \ 1 \ -1 \ 1 \ -1 \ 1)'$$
$$\beta^* = (1 \ 1 \ -1 \ -1 \ 1 \ 1 \ -1 \ -1 \ 1)'$$
$$\gamma^* = (-1 \ 1 \ -1 \ -1 \ 1 \ -1 \ -1 \ 1 \ -1)'.$$

**图 3.7**
Hopfield 网络架构。

权重矩阵为

$$W = \alpha^* \alpha^{*\prime} + \beta^* \beta^{*\prime} + \gamma^* \gamma^{*\prime}, \quad (3.21)$$

其中主对角线被置零（没有神经元馈送到自身）。这成为图 3.8 示例中的矩阵。

Hopfield 网络动力学及其连续扩展的研究是一个重要课题，包括网络容量的研究。需要多少个神经元来存储一定数量的模式？注意，双极形式允许更大的存储能量（Lyapunov）函数。这些函数更与优化相关，而非统计应用。

我们以 Fausett [69] 的一个例子结束本节，该例子使用 BAM（双向联想记忆）网络进行数据比较。BAM 网络用于将字母与简单的双极码关联起来。

考虑使用（离散）BAM 网络（具有双极向量）将两个简单的字母（由 $5 \times 3$ 模式给出）映射到以下双极码的可能性，如 (3.22) 所示。

$$\begin{matrix} \cdot & \# & \cdot \\ \# & \cdot & \# \\ \# & \# & \# \\ \# & \cdot & \# \\ \# & \cdot & \# \end{matrix} \quad \begin{matrix} \cdot & \# & \# \\ \# & \cdot & \cdot \\ \# & \cdot & \cdot \\ \# & \cdot & \cdot \\ \cdot & \# & \# \end{matrix} \quad (3.22)$$
$$(-1, 1) \quad \quad \quad (1, 1)$$

权重矩阵由 (3.23) 给出，如下所示。

| 来源 | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| A | 0 | -1 | 1 | -1 | 1 | 1 | 1 | -3 | 3 |
| B | -1 | 0 | -3 | -1 | 1 | 1 | -3 | 1 | -1 |
| C | 1 | -3 | 0 | 1 | -1 | -1 | 3 | -1 | 1 |
| D | -1 | -1 | 1 | 0 | -3 | 1 | 1 | 1 | -1 |
| E | 1 | 1 | -1 | -3 | 0 | -1 | -1 | -1 | 1 |
| F | 1 | 1 | -1 | 1 | -1 | 0 | -1 | -1 | 1 |
| G | 1 | -3 | 3 | 1 | -1 | -1 | 0 | -1 | 1 |
| H | -3 | 1 | -1 | 1 | -1 | -1 | -1 | 0 | -3 |
| I | 3 | -1 | 1 | -1 | 1 | 1 | 1 | -3 | 0 |

突触权重矩阵，节点 $A - I$。

开始 a b 开始 a 开始 a b
$A = 1$ $A = 1$ $A = 1$ $A = 1$ $A = 1$ $A = 1$ $A = 1$
$B = 1$ $B \rightarrow 0$ $B = 0$ $B = 1$ $B = 1$ $B = 0$ $B = 0$ $B = 0$
$C = 1$ $C = 1$ $C = 1$ $C = 0$ $C = 0$ $C = 0$ $C \rightarrow 1$ $C = 1$
$D = 1$ $D \rightarrow 0$ $D \rightarrow 1$ $D = 0$ $D = 0$ $D = 1$ $D = 1$ $D = 1$
$E = 1$ $E \rightarrow 0$ $E = 0$ $E = 1$ $E = 1$ $E = 0$ $E = 0$ $E = 0$
$F = 1$ $F \rightarrow 0$ $F \rightarrow 1$ $F = 1$ $F = 1$ $F = 0$ $F \rightarrow 1$ $F = 1$
$G = 1$ $G = 1$ $G = 1$ $G = 0$ $G = 0$ $G = 1$ $G = 1$ $G = 1$
$H = 1$ $H \rightarrow 0$ $H = 0$ $H = 0$ $H = 0$ $H = 0$ $H = 0$ $H = 0$
$I = 1$ $I = 1$ $I = 1$ $I = 0$ $I \rightarrow 1$ $I = 0$ $I \rightarrow 1$ $I = 1$

示例 1 示例 2 示例 3

**图 3.8**
Hopfield 网络示例。矩阵显示了神经元之间的突触权重。每个示例显示了神经元的初始状态（代表一个输入向量）。状态转换由箭头表示，因为单个节点在响应其他节点状态变化时逐个更新。在示例 2 中，网络输出收敛到一个存储的向量。在示例 1 和 3 中，稳定输出是一个自发吸引子，与三个存储的向量都不相同。存储向量中 1 位的密度相对较高，并且这些向量共享足够多的共同位位置，使得它们远非正交，所有这些都可能使矩阵有些奇特，或许促使其在示例 1 和 3 中收敛到自发吸引子。

$(\text{to store } A \rightarrow -11) \quad (C \rightarrow 11) \quad (\mathbf{W}, \text{to store both})$

$$
\begin{bmatrix}
1 & -1 \\
-1 & 1 \\
1 & -1 \\
-1 & 1 \\
1 & -1 \\
-1 & 1 \\
-1 & 1 \\
-1 & 1 \\
-1 & 1 \\
-1 & 1 \\
1 & -1 \\
-1 & 1 \\
-1 & 1 \\
1 & -1 \\
-1 & 1
\end{bmatrix}
\quad
\begin{bmatrix}
-1 & -1 \\
1 & 1 \\
1 & 1 \\
1 & 1 \\
-1 & -1 \\
-1 & -1 \\
1 & 1 \\
-1 & -1 \\
-1 & -1 \\
1 & 1 \\
-1 & -1 \\
-1 & -1 \\
-1 & -1 \\
1 & 1 \\
1 & 1
\end{bmatrix}
\quad
\begin{bmatrix}
0 & -2 \\
0 & 2 \\
2 & 0 \\
0 & 2 \\
0 & -2 \\
-2 & 0 \\
0 & 2 \\
-2 & 0 \\
-2 & 0 \\
0 & 2 \\
0 & -2 \\
-2 & 0 \\
-2 & 0 \\
2 & 0 \\
0 & 2
\end{bmatrix}
\quad . \quad (3.23)
$$

为了说明双向联想记忆网络（BAM）的使用，我们首先演示当输入模式 $A$ 或模式 $C$ 的 $x$ 向量时，网络能给出正确的 $Y$ 向量：

#### 输入模式 A

$[-1 \quad -1 \quad -1 \quad 1 \quad 1 \quad 1 \quad -1 \quad 1 \quad 1] \boldsymbol{W} = (-14, 16) \rightarrow (-1, 1). \qquad (3.24)$

#### 输入模式 C

$[-1 \quad 1 \quad 1 \quad -1 \quad -1 \quad 1 \quad -1 \quad 1 \quad -1 \quad 1 \quad -1 \quad 1 \quad -1 \quad 1 \quad -1] \boldsymbol{W} = (14, 16) \rightarrow (1, 1). \qquad (3.25)$

为了观察网络的双向特性，请注意 $Y$ 向量也可以作为输入。对于从 $Y$ 层发送到 $X$ 层的信号，权重矩阵是矩阵 $\boldsymbol{W}$ 的转置，即：

$\boldsymbol{W}^T = \begin{bmatrix} 0 & 0 & 2 & 0 & 0 & -2 & 0 & -2 & -2 & 0 & 0 & -2 & -2 & 2 & 0 \\ 0 & 0 & 2 & 0 & 0 & -2 & 0 & -2 & -2 & 0 & 0 & -2 & -2 & 2 & 0 \end{bmatrix}. \qquad (3.26)$

对于与模式 $A$ 相关的输入向量，即 $(-1, 1)$，我们有

$(-1, 1)\boldsymbol{W}^T =$
$(-1, 1) \begin{bmatrix} 0 & 0 & 2 & 0 & 0 & -2 & 0 & -2 & -2 & 0 & 0 & -2 & -2 & 2 & 0 \\ 0 & 0 & 2 & 0 & 0 & -2 & 0 & -2 & -2 & 0 & 0 & -2 & -2 & 2 & 0 \end{bmatrix} \qquad (3.27)$
$= [-2 \quad 2 \quad -2 \quad 2 \quad -2 \quad 2 \quad 2 \quad 2 \quad 2 \quad 2 \quad -2 \quad 2 \quad 2 \quad -2 \quad 2]$
$\rightarrow [-1 \quad 1 \quad -1 \quad 1 \quad -1 \quad 1 \quad 1 \quad 1 \quad 1 \quad 1 \quad -1 \quad 1 \quad 1 \quad -1 \quad 1]$，
这就是模式 $A$。

类似地，如果我们输入与模式 $C$ 相关的向量，即 $(1, 1)$，我们得到

$(-1, 1)\boldsymbol{W}^T =$
$(-1, 1) \begin{bmatrix} 0 & 0 & 2 & 0 & 0 & -2 & 0 & -2 & -2 & 0 & 0 & -2 & -2 & 2 & 0 \\ -2 & 2 & 0 & 2 & -2 & 0 & 0 & 0 & 2 & -2 & 0 & 0 & 0 & 2 \end{bmatrix} \qquad (3.28)$
$= [-2 \quad 2 \quad 2 \quad 2 \quad -2 \quad -2 \quad 2 \quad -2 \quad -2 \quad 2 \quad -2 \quad -2 \quad -2 \quad -2 \quad 2]$
$\rightarrow [-1 \quad 1 \quad 1 \quad 1 \quad -1 \quad -1 \quad 1 \quad -1 \quad -1 \quad 1 \quad -1 \quad -1 \quad -1 \quad -1 \quad 1]$，
这就是模式 $C$。

该网络也可以用于 $x$ 向量、$y$ 向量或两者都带有噪声的输入。

### 3.3 径向基函数网络

径向基函数网络是一种单隐藏层前馈网络，具有线性输出传递函数和隐藏层中的非线性传递函数 $h(\cdot)$。可以使用多种类型的非线性函数。

径向函数最通用的公式是

$h(x) = \Phi \quad (x - c)R^{-1}(x - c) \quad , \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \

### 3.4 小波神经网络

用一组正交基函数来逼近函数在许多领域都很常见，尤其是在统计学中。一个例子是傅里叶展开，其基函数由不同频率的正弦和余弦组成。另一个是分类时间序列或方波的沃尔什展开，其中频率的概念被序列的概念所取代，序列给出了单位区间上“过零点”的数量。近年来，人们对另一种类型的基函数——*小波*——的开发和使用产生了浓厚的兴趣。

小波相对于傅里叶展开的主要优势在于，小波作为局部逼近器，而傅里叶展开具有全局特性。因此，当数据是非平稳时，小波具有显著优势。

在本节中，我们将概述神经网络为何以及如何被用于实现小波应用。首先介绍一些小波的结果。另见 Morettin [146] 和 Hubbard [91]。

#### 3.4.1 小波

为了介绍函数的小波基，我们从一个*父小波*或*尺度函数* $\phi$ 开始，使得

$$\phi(x) = \sqrt{2} \sum_k l_k \phi(2x - k), \tag{3.35}$$

通常，归一化为 $\int_{-\infty}^{\infty} \phi(x)dx = 1$。母小波通过以下方式获得

$$\psi(x) = \sqrt{2} \sum_k h_k \phi(2x - k) \tag{3.36}$$

其中 $l_k$ 和 $h_k$ 的关系为

$$h_k = (-1)^k l_k. \tag{3.37}$$

方程 (3.35) 和 (3.36) 被称为*伸缩方程*，系数 $l_k$ 和 $h_k$ 分别是低通和高通滤波器。

我们假设这些函数生成 $L_2(\mathbb{R})$ 的一个标准正交系，记为 $\{\phi_{j_0, k}(x)\} \cup \{\psi_{j,k}(x)\}_{j \ge j_0, k}$，其中 $\phi_{j_0, k}(x) = 2^{j_0/2} \phi(2^{j_0}x - k)$，$\psi_{j,k}(x) = 2^{j/2} \psi(2^j x - k)$，对于 $j \ge j_0$ 在粗尺度上。

对于任何 $f \in L_2(\mathbb{R})$，我们可以考虑展开式

$$f(x) = \sum_{k=-\infty}^{\infty} \alpha_k \phi_{j_0, k}(x) + \sum_{j \ge j_0} \sum_{k=-\infty}^{\infty} \beta_{j,k} \psi_{j,k}(x) \tag{3.38}$$

对于某个粗尺度 $j_0$，其中真实的小波系数由下式给出

$$\alpha_k = \int_{-\infty}^{\infty} f(x) \phi_{j_0, k}(x) dx \quad \beta_{j,k} = \int_{-\infty}^{\infty} f(x) \psi_{j,k}(x) dx. \tag{3.39}$$

估计值将采取以下形式

$$\hat{f}(x) = \sum_{k=-\infty}^{\infty} \hat{\alpha}_k \phi_{j_0, k}(x) + \sum_{j \ge j_0} \sum_{k=-\infty}^{\infty} \hat{\beta}_{j,k} \psi(x), \tag{3.40}$$

其中 $\hat{\alpha}_k$ 和 $\hat{\beta}_k$ 分别是 $\alpha_k$ 和 $\beta_{jk}$ 的估计值。

在获得估计值 $\hat{f}(x)$ 的过程中，有几个问题值得关注：

- (i) 小波基的选择；
- (ii) 阈值策略的选择（哪些 $\hat{\alpha}_j$ 和 $\hat{\beta}_{jk}$ 应进入 $\hat{f}(x)$ 的表达式；$j_0$ 的值；对于有限样本，逼近中的参数数量）；
- (iii) 阈值方案中出现的进一步参数的选择；
- (iv) 尺度参数（噪声水平）的估计。

这些问题在 Morettin [147] 和 Abramovich 等人 [2] 中有讨论。

关于小波基的选择，一些可能性包括 Haar 小波，它对分类类型数据很有用。它基于

$$\phi(x) = 1 \quad 0 \leq x < 1$$
$$\psi(x) = \begin{cases} 1 & 0 \leq x < 1/2 \\ -1 & 1/2 \leq x < 1 \end{cases} \qquad (3.41)$$

展开式为

$$f(x) = \alpha_0 + \sum_{j=0}^{J} \sum_{k=0}^{2^j-1} \beta_{jk} \psi_{jk}(x). \qquad (3.42)$$

其他常见的小波有：Shannon 小波，其母函数为

$$\psi(x) = \frac{\sin(\pi x/2)}{\pi x/2} \cos(3\pi x/2), \qquad (3.43)$$

以及 Morlet 小波，其母函数为

$$\psi(x) = e^{iwx} e^{-x^2/2}, \qquad (3.44)$$

其中 $i = \sqrt{-1}$，$w$ 是固定频率。图 3.11 显示了这些小波的图形。图 3.12 说明了小波的局部特性。

图 3.12 给出了小波变换的一个例子。在图 3.12 中，一个小波 (b) 依次与函数 (a) 的不同部分进行比较。该部分与小波的乘积是一个新函数；该函数所围成的面积就是小波系数。在 (c) 中，小波与函数中看起来像小波的部分进行比较。两者的乘积始终为正，从而得到 (d) 中所示的大系数。（两个负函数的乘积为正。）在 (e) 中，小波与函数中缓慢变化的部分进行比较，得到 (f) 中所示的小系数。信号在不同尺度上进行分析，使用不同宽度的小波。“你通过调整小波的宽度来捕捉信号的节奏，”Yves Meyer 说。

图 3.13（顶部）显示了原始信号，随后是信号在五个相差 2 倍的尺度上的小波变换。底部的图表描绘了剩余的低频部分。

#### 3.4.2 小波网络和径向基小波网络

一方面，我们已经看到（第 2.7 节 - 柯尔莫哥洛夫定理）神经网络已被确立为从输入和输出数据拟合非线性模型的通用逼近工具。另一方面，小波分解作为一种强大的逼近工具而出现。由于离散小波变换与单隐层神经网络之间的相似性，人们提出了将小波和神经网络结合起来的想法。这导致了 Iyengar 等人 [99] 中讨论并在此总结的小波网络。

形成小波网络有两种主要方法。在第一种方法中，小波分量与感知器的估计分量解耦。本质上，数据在某些小波上进行分解，然后输入到神经网络中。我们称这种方法为径向基小波神经网络，如图 3.14 所示。

在第二种方法中，小波理论和神经网络被结合成一种单一的方法。在小波网络中，小波的位置和伸缩以及权重都被优化。小波网络的神经元是一个多维小波，其中伸缩和平移系数被视为神经元参数。小波网络的输出是几个多维小波的线性组合。

图 3.15 和 3.16 给出了小波神经元（wavelon）和小波网络的一般表示。

**观察。** 将小波基重写为以下形式是有用的

$\Psi_{a,b} = |a|^{-1} \frac{x-b}{a} \quad a > 0, -\infty < b < \infty \text{ with } a = 2^j, b = k2^{-j}$。

这些网络的详细讨论见 Zhang 和 Benveniste [231]。另见 Iyengar 等人 [99] 和 Martin 和 Morris [141] 以获取更多参考。

### 3.5 专家混合网络

考虑学习一个函数的问题，其中函数的形式在输入空间的不同区域发生变化（另见径向基和小波网络部分）。这类问题可以使用专家混合或模块化网络来简化。

在这类网络中，我们为每个不同的区域分配不同的专家网络，然后使用一个额外的“门控”网络（该网络也接收输入数据）来推断应该使用哪个专家来确定输出。一种更通用的方法允许将合适的分解作为学习过程的一部分来发现。

图 3.17 显示了几种可能的分解。

这类分解与统计学中的模型混合、广义加性和树模型有关（见第 5.2 节）。

### 3.6 神经网络与统计模型接口

本书剩余章节将应用这些网络来替代统计模型，解决数据分析中的不同问题。因此，有必要回顾一下与神经网络和统计模型以及一般统计问题相关的统计文献。

Arminger 和 Polozik [10] 阐述了多层前馈网络与若干线性模型的关系。他们表明，这些网络可以等效地执行：线性回归、线性判别、多元回归、probit 回归、logit 回归、广义线性模型、具有已知平滑函数的广义可加模型、投影寻踪以及 LISREL（具有混合因变量）。其他相关论文包括：Cheng 和 Titterington [36]、Sarle [187]、Stern [199]、Warner 和 Misra [216]、Schumacher 等人 [189]、Vach 等人 [213] 以及 De Veaux 等人 [55]。

人们广泛尝试比较神经网络的性能，但似乎无法得出确定性的结论；一些例子包括 Balakrishnan 等人 [13]、Mangiameli 等人 [138]、Mingoti 和 Lima [144] 关于聚类分析的研究，以及 Tu [211]、Ennis 等人 [63] 和 Schwarzer 等人 [190] 关于逻辑回归的研究。

Tibshirani [207]、Hwang 和 Ding [92]、Chryssolouriz 等人 [40] 以及 De Veaux 等人 [55] 研究了神经网络的统计区间。关于神经网络的贝叶斯分析，请参阅 Mackay [136]、Neal [149]、Lee, Lee [122, 119]、Insua 和 Müller [97]、Paige 和 Butler [158]，以及 Titterington [208] 的综述。

理论统计结果见于 Murtagh [148]、Poli 和 Jones [168]、Jordan [101]、Faraggi 和 Simon [65]、Ripley [177]、Lowe [134]、Martin 和 Morris [141]，以及 Cheng 和 Titterington [36] 和 Titterington [208] 的综述论文。渐近性和进一步的结果可以在 White [219, 220, 221, 222]、Swanson 和 White [203, 204] 以及 Kuan 和 White [113] 的一系列论文中找到。与神经网络和统计学相关的书籍有：Smith [195]、Bishop [20]、Ripley [177]、Neal [149] 和 Lee [119]。关于工程和应用科学的实践观点，请参阅 Silva 等人 [193]。神经网络也应用于密码学（参见 Coutinho 等人 [51]）和智能电网（参见 Raza 和 Khosravi [175]），关于智能电网的更多信息请参见 Borges de Oliveira [23]。

Tu [211]、Schwarzer 等人 [190] 和 Zhang [230] 讨论了使用神经网络与统计建模的陷阱。关于接口的进一步参考：统计检验、方法（例如，生存分析、多元分析等）以及其他内容在本书相应章节中给出。

### 3.7 Python 中一些常见的神经网络

本节将使用神经网络来拟合数据、进行分类计算，以及使用 Hopfield 网络和 BAM 进行记忆。

#### 3.7.1 拟合数据

在 2.2 节中，我们学习了如何创建数据集、绘制其直方图并计算其概率密度函数。有人可能会问如何使用神经网络计算正态分布。实际上，当我们知道解决问题的函数或算法时，并不推荐使用神经网络。然而，对于大数据，即当数据量过大时，神经网络可能提供比已知算法更快的解决方案。为了用神经网络近似正态分布，我们使用 Scikit-learn `sklearn` 库中 `neural_network` 模块的 `MLPRegressor` 命令，参见 Pedregosa 等人 [162]。代码在程序 3.1 中，它使用了与程序 2.2 示例中相同的命令，并生成了图 3.18 中的结果。然而，我们以更专业的方式重写了它。第 1 到 4 行调用模块，其中每个 `as` 为模块提供了一个缩写。除了神经网络模型外，两个程序使用相同的模块。这样，我们需要在使用模块中的每个命令之前写出缩写。这可能看起来很奇怪，但当多个模块有同名命令时，它可以避免冲突。

**程序 3.1**
使用神经网络在 Python 中生成正态分布。

```
1 import scipy.stats as ss
2 import numpy as np
3 import matplotlib.pyplot as plt
4 import sklearn.neural_network as nn
5
6 sample = ss.norm.rvs(loc=0,scale=1,size=500)
7 H=plt.hist(sample,density=True,alpha=.5,color=['#999999'])
8 x = np.linspace(-5,5,100)
9 pdf = ss.norm.pdf(x)
10 plt.plot(x,pdf,'b')
11
12 y=H[0]
13 x = np.frombuffer(H[1][0:10]+0.25).reshape(-1, 1)
14 plt.scatter(x, y, c='b', marker="D")
15
16 NN = nn.MLPRegressor(activation='tanh', solver='lbfgs')
17 NN.fit(x, y)
18
19 test_x = np.arange(-5, 5, 0.1).reshape(-1, 1)
20 test_y = NN.predict(test_x)
21
22 plt.scatter(test_x,test_y, s=10, c='r', marker="o")
23
24 plt.xlim(-5,5)
25 plt.ylim(0,0.5)
26
27 plt.show()
```

在程序 3.1 中，我们在第 16 行定义了激活函数 `tanh`。其他选项有 `identity`、`logistic` 和 `relu`。如果我们不设置参数 `activation='tanh'`，当前默认值是 `relu`，当神经网络有多个隐藏层时，这更有趣。在这种情况下，网络架构也被称为深度学习或深度神经网络。默认是一个包含 100 个神经元的隐藏层。因此，命令

```
MLPRegressor(activation='tanh')
```

等同于

```
MLPRegressor(hidden_layer_sizes=(100), activation='tanh').
```

如果我们想设置一个具有四个隐藏层的神经网络，分别包含 500、400、300、200、100 个神经元，我们需要将命令参数设置为 `hidden_layer_sizes=(500, 400, 300, 200, 100)`。

除了使用神经网络通过点拟合曲线外，我们还可以使用 `MLPRegressor` 命令来近似曲线。在程序 3.2 中，我们找到一个神经网络来近似曲线 $\sin(x) + x$。图 3.19 显示了其输出。

**程序 3.2**
使用神经网络近似 $\sin(x) + x$。

```
1  import numpy as np
2  import matplotlib.pyplot as plt
3  from sklearn.neural_network import MLPRegressor
4
5  x = np.arange(0, 10, .005).reshape(-1, 1)
6  y = (np.sin(x)+x).ravel()
7
8  NN = MLPRegressor(activation='tanh', solver='lbfgs')
9  NN.fit(x, y)
10
11 test_x = np.arange(0, 10, 0.5).reshape(-1, 1)
12 test_y = NN.predict(test_x)
13
14 plt.scatter(x, y, c='b', marker='.')
15 plt.scatter(test_x, test_y, s=25, c='r', marker='D')
16
17 plt.xlim(0, 10)
18 plt.ylim(0, 10)
19
20 plt.show()
```

在程序 3.2 中，如果我们用 $\sin(2x) + x$ 替换 $\sin(x) + x$，拟合曲线的难度会增加。因此，我们需要扩大隐藏层。我们可以改变的另一个参数是求解器。我们使用的是 `lbfgs`，一种拟牛顿法。其他选项是随机梯度下降 `sgd` 和另一种基于随机梯度的优化器 `adam`。

#### 3.7.2 分类

创建用于分类的神经网络的命令是 `MLPClassifier`。幸运的是，它的参数与 `MLPRegressor` 命令中使用的参数相似。程序 3.3 展示了一个分类示例。库从第 1 到 5 行加载。第 7 和 8 行创建了我们称为 `sample` 的数据集，包含 8 个点，分为两种类型。第 10 和 13 行调整坐标轴。第 15 行创建了一个具有两个隐藏层的神经网络，该网络在第 16 行进行训练。如果我们在第 15 行插入参数 `verbose`，第 16 行将显示有关训练的信息。我们可以插入一个参数

#### 3.7.3 Hopfield 网络

让我们使用另一个库，NeuPy – Python 中的神经网络。根据您操作系统上安装的库版本，您可能需要安装一个早期版本的 Neupy¹。我们可以使用 `pip` 命令选择特定版本，如下例所示。

```
python -m pip install neupy==0.6.5
```

您可以在 Python 包索引 (PyPI)² 仓库中找到版本列表。该库在 Hopfield 网络中使用零和一，而不是使用 -1 和 1 来设置数据。我们在程序 3.5 的第 10 到 40 行用矩阵绘制了基本运算的符号。一个名为 `image` 的函数接收矩阵并输出图像，该函数在第 5 到 8 行中给出。

¹http://neupy.com
²https://pypi.org/project/neupy/#history

#### 程序 3.5

一个记忆运算符号的 Hopfield 网络。

```python
import numpy as np
import matplotlib.pyplot as plt
from neupy import algorithms

def image(matrix):
    plt.imshow(matrix.reshape(5,5), cmap=plt.cm.binary);
    plt.axis('off')
    plt.show()

plus = np.matrix([
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
])

times = np.matrix([
    1, 0, 0, 0, 1,
    0, 1, 0, 1, 0,
    0, 0, 1, 0, 0,
    0, 1, 0, 1, 0,
    1, 0, 0, 0, 1,
])

minus = np.matrix([
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
])

obelus = np.matrix([
    0, 0, 1, 0, 0,
    0, 0, 0, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 0, 0, 0,
    0, 0, 1, 0, 0,
])

image(plus)
image(times)
image(minus)
image(obelus)

operations = np.concatenate([plus, times, minus,
                             obelus])
nn = algorithms.DiscreteHopfieldNetwork()
nn.train(operations)

part = np.matrix([
    0, 0, 0, 0, 1,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 1, 0, 0, 0,
    1, 0, 0, 0, 1,
])
image(part)

result = nn.predict(part)
image(result)
```

程序 3.5 在第 42 到 45 行输出四种基本运算的图像，在第 47 行连接符号，在第 48 和 49 行记忆符号，在第 58 行显示符号的一部分，在第 60 行进行预测，并在第 61 行呈现正确的符号。图 3.22 首先描绘了这些运算，即加号 3.22(a)、乘号 3.22(b)、减号 3.22(c)、除号 3.22(d)。随后，它在图 3.22(e) 中呈现了带有部分信息的符号。最后，它在图 3.22(f) 中输出了正确的结果。

要使用 BAM，我们可以修改程序 3.5 来运行程序 3.6，该程序执行相同的操作，但在第 36 到 39 行输出的是与符号相关联的向量，而不是图像。在第 43 行，我们设置了 BAM。输出是

```
[[0 1 0 0]]
```

与第 37 行一致。

#### 程序 3.6

一个记忆运算符号的 BAM 网络。

```python
import numpy as np
from neupy import algorithms

plus = np.matrix([
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
])

times = np.matrix([
    1, 0, 0, 0, 1,
    0, 1, 0, 1, 0,
    0, 0, 1, 0, 0,
    0, 1, 0, 1, 0,
    1, 0, 0, 0, 1,
])

minus = np.matrix([
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
])

obelus = np.matrix([
    0, 0, 1, 0, 0,
    0, 0, 0, 0, 0,
    1, 1, 1, 1, 1,
    0, 0, 0, 0, 0,
    0, 0, 1, 0, 0,
])

plus_hint = np.matrix([[1, 0, 0, 0]])
times_hint = np.matrix([[0, 1, 0, 0]])
minus_hint = np.matrix([[0, 0, 1, 0]])
obelus_hint = np.matrix([[0, 0, 0, 1]])

operations = np.concatenate([plus, times, minus,
     obelus])
hints = np.concatenate([plus_hint, times_hint,
     minus_hint, obelus_hint])
nn = algorithms.DiscreteBAM()
nn.train(operations, hints)

part = np.matrix([
    0, 0, 0, 0, 1,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 1, 0, 0, 0,
    1, 0, 0, 0, 1,
])

part, result = nn.predict(part)
print(result)
```

## 4 多变量统计神经网络模型

本章将神经网络用于执行多变量统计分析，例如聚类与标度网络分析、竞争网络、学习向量量化、自适应共振理论（ART）网络和自组织映射（SOM）网络。此外，本章还介绍了降维方法：线性与非线性主成分分析（PCA）、独立成分分析（ICA）、因子分析（FA）、对应分析（CA）、多维标度。同时，也介绍了这些方法对应的网络：PCA网络、非线性PCA网络、FA网络、CA网络和ICA网络。

### 4.1 聚类与标度网络

#### 4.1.1 竞争网络

本节将介绍一些基于竞争学习的网络，用于聚类，以及一个与多维标度（Kohonen映射网络）作用相似的网络。
竞争最极端的形式是“赢者通吃”，适用于竞争性无监督学习的情况。
本节讨论的几种网络使用相同的学习算法（权重更新）。
假设有一个包含 $M$ 个神经元的单层网络，每个神经元都有自己的权重集 $w_j$。输入 $x^i$ 被送入所有神经元。激活函数为恒等函数。图4.1展示了“赢者通吃”网络的架构。
根据赢者准则，对输入向量响应最佳的节点被宣布为赢家：

$$O_l = \min_{j=1...c} \left\{ d^2(y_j, w_j) \right\} \quad (4.1)$$

其中 $d$ 是 $y_j$ 到聚类原型或中心的距离度量。权重的变化根据以下公式计算：

$$w_i(k+1) = w_l(k) + \alpha(x^i - w_i(k)) \quad (4.2)$$

![](img/7620273a47b00576c3cb6bfd66ff79ba_82_0.png)

**图 4.1**
通用“赢者通吃”网络。

其中 $\alpha$ 是学习率，可能在每次迭代时递减。
我们现在引用 Mehrotra 等人 [142] 的一个例子来说明这个简单的竞争网络。
设集合 $n$ 包含6个三维向量 $x^1, x^2, \dots, x^6$，
$$n = \{x_1^1 = (1.1, 1.7, 1.8), x_2^2 = (0, 0, 0), x_3^3 = (0, 0.5, 1.5),$$
$$x_4^4 = (1, 0, 0), x_5^5 = (0.5, 0.5, 0.5), x_6^6 = (1, 1, 1)\}.$$
(4.3)
我们从一个包含三个输入节点和三个处理单元（输出节点）$A, B, C$ 的网络开始。$A, B, C$ 的连接强度最初是随机选择的，由权重矩阵给出：
$$W(0) = \begin{pmatrix} w_1 \ w_2 \ w_3 \end{pmatrix} = \begin{pmatrix} 0.2 & 0.7 & 0.3 \ 0.1 & 0.1 & 0.9 \ 1 & 1 & 1 \end{pmatrix}.$$
(4.4)
为简化计算，我们使用学习率 $\eta = 0.5$ 并更新权重（公式 (4.2)）。我们比较欧几里得距离的平方来选择赢家：$d_{j,l}^2 \equiv d^2(w_j, l_l)$ 指的是处理节点 $j$ 的当前位置与第 $l$ 个模式之间的欧几里得距离的平方。
对于 $t = 1$，呈现的样本是 $x_1^1 = (1.1, 1.7, 1.8)$。$A$ 与 $x_1^1$ 之间的欧几里得距离平方为 $d_{1,1}^2 = (1.1 - 0.2)^2 + (1.7 - 0.7)^2 + (1.8 - 0.3)^2 = 4.1$。类似地，$d_{2,1}^2 = 4.4$，$d_{3,1}^2 = 1.1$。
$C$ 是“赢家”，因为 $d_{3,1}^2 < d_{1,1}^2$ 且 $d_{3,1}^2 < d_{2,1}^2$。因此，$A$ 和 $B$ 不受此样本影响，而 $C$ 向样本移动一半距离（因为 $\eta = 0.5$）。得到的权重矩阵为：

$$W(1) = \begin{pmatrix} w_1 \ w_2 \ w_3 \end{pmatrix} = \begin{pmatrix} 0.2 & 0.7 & 0.3 \ 0.1 & 0.1 & 0.9 \ 1.05 & 1.35 & 1.4 \end{pmatrix} . \quad (4.5)$$

$t = 2$：呈现样本 $x_2^2 = (0, 0, 0)$，$d_{1,2}^2 = 0.6$，$d_{2,2}^2 = 0.8$，$d_{3,2}^2 = 4.9$，因此 $A$ 是赢家。$A$ 的权重被更新。修改后的权重向量为 $w_1 : (0.1, 0.35, 0.15)$。

类似地，我们有：

$t = 3$：呈现样本 $x_3^3 = (0, 0.5, 1.5)$，$d_{2,3}^2 = 0.5$ 最小，因此 $B$ 是赢家并被更新。修改后的权重向量为 $w_2 : (0.05, 0.3, 1.2)$。

$t = 4$：呈现样本 $x_4^4 = (1, 0, 0)$，$d_{1,4}^2 = 1$，$d_{2,4}^2 = 2.4$，$d_{3,4}^2 = 3.8$，因此 $A$ 是赢家并被更新：$w_1 : (0.55, 0.2, 0.1)$。

$t = 5$：呈现 $x_5^5 = (0.5, 0.5, 0.5)$，赢家 $A$ 被更新：$w_1(5) = (0.5, 0.35, 0.3)$。

$t = 6$：呈现 $x_6^6 = (1, 1, 1)$，赢家 $C$ 被更新：$w_3(6) = (1, 1.2, 1.2)$。

$t = 7$：呈现 $x_1^1$，赢家 $C$ 被更新：$w_3(7) = (1.05, 1.45, 1.5)$。

$t = 8$：呈现样本 $x_2^2$。赢家 $A$ 被更新为 $w_1(8) = (0.25, 0.2, 0.15)$。

$t = 9$：呈现样本 $x_3^3$。赢家 $B$ 被更新为 $w_1(9) = (0, 0.4, 1.35)$。

$t = 10$：呈现样本 $x_4^4$。赢家 $A$ 被更新为 $w_1(10) = (0.6, 0.1, 0.1)$。

$t = 11$：呈现样本 $x_5^5$。赢家 $A$ 被更新为 $w_1(11) = (0.55, 0.3, 0.3)$。

$t = 12$：呈现样本 $x_6^6$。赢家 $C$ 被更新，$w_3(12) = (1, 1.2, 1.25)$。

此时，权重矩阵为

$$W(12) = \begin{pmatrix} w_1 \ w_2 \ w_3 \end{pmatrix} = \begin{pmatrix} 0.55 & 0.3 & 0.3 \ 0 & 0.4 & 1.35 \ 1 & 1.2 & 1.25 \end{pmatrix} . \quad (4.6)$$

节点 $A$ 被样本 $x_2^2$、$x_4^4$ 和 $x_5^5$ 反复激活，节点 $B$ 仅被 $x_3^3$ 激活，节点 $C$ 被 $x_1^1$ 和 $x_6^6$ 激活。$x_2^2$、$x_4^4$ 和 $x_5^5$ 的质心是 $(0.5, 0.2, 0.2)$，节点 $A$ 的权重向量向此位置收敛的趋势由以下进程表明：

$(0.2, 0.7, 0.3) \rightarrow (0.1, 0.35, 0.15) \rightarrow (0.55, 0.2, 0.1) \rightarrow (0.5, 0.35, 0.3) \rightarrow$
$(0.25, 0.2, 0.15) \rightarrow (0.6, 0.1, 0.1) \rightarrow (0.55, 0.3, 0.3) \ldots \quad (4.7)$

将竞争学习算法解释为聚类过程很有吸引力，但这样做的优点是有争议的，如一个简单的例子所示，该过程将数字0、2、3、5、6聚类为 $A = (0, 2)$、$(3, 5)$、$(6)$，而不是更自然的分组 $A = (0)$、$B = (2, 3)$ 和 $C = (5, 6)$。

关于此过程与k-means聚类关系的进一步讨论，请参见 Mehrotra 等人 [142, p. 168]。

#### 4.1.2 学习向量量化（LVQ）

这里我们再次引用 Mehrotra 等人 [142, p. 173] 的结果。

无监督学习和聚类可以作为解决分类问题的有用预处理步骤。学习向量量化器（LVQ）是“赢者通吃”网络在此类任务中的应用，并说明了如何将无监督学习机制应用于解决监督学习任务，其中每个训练模式的类别归属是已知的。

LVQ中的每个节点都与一个任意选择的类别标签相关联。为每个类别选择的节点数量大致与属于该类别的训练模式数量成正比，假设每个聚类具有大致相同数量的模式。新的更新规则可以转述如下。

当来自类别 $C(i)$ 的模式 $i$ 呈现给网络时，令赢家节点 $j^*$ 属于类别 $C(j^*)$。如果 $C(i) = C(j^*)$，则赢家 $j^*$ 向模式 $i$ 移动，否则远离 $i$。

该算法被称为 LVQ1，以区别于该算法的更新变体。在 LVQ1 算法中，权重更新规则使用一个学习率 $\eta(t)$，它是时间 $t$ 的函数，例如 $\eta(t) = 1/t$ 或 $\eta(t) = a[1 - (t/A)]$，其中 $a$ 和 $A$ 是正常数且 $A > 1$。

以下示例说明了在上一节的输入样本上运行 LVQ1 算法的结果。

通过任意将第一个和最后一个样本与类别1关联，其余样本与类别2关联，将数据转化为分类问题。因此，训练集为：$T = \{(x_1, 1), (x_2, 0), \dots, (x_6, 1)\}$，其中 $x^1 = (1.1, 1.7, 1, 8)$，$x^2 = (0, 0, 0)$，$x^3 = (0, 0.5, 1.5)$，$x^4 = (1, 0, 0)$，$x^5 = (0.5, 0.5, 0.5)$，$x^6 = (1, 1, 1)$。

初始权重矩阵为

$$W(0) = \begin{pmatrix} w_1 : & 0.2 & 0.7 & 0.3 \ w_2 : & 0.1 & 0.1 & 1.9 \ w_3 : & 1 & 1 & 1 \end{pmatrix} .$$

由于类别2的样本数量是类别1的两倍，我们将第一个节点（$w_1$）标记为与类别1关联，另外两个节点与类别2关联。令 $\eta(t) = 0.5$ 直到 $t = 6$，然后 $\eta(t) = 0.25$ 直到 $t = 12$，之后 $\eta(t) = 0.1$。这里只写出网络每次权重更新迭代中单个权重向量的变化，而不是整个权重矩阵。

- 1. 样本 $x_1^1$，赢家 $w_3$（距离 1.07），$w_3$ 变为 (0.95, 0.65, 0.60)。
- 2. 样本 $x_2^2$，赢家 $w_1$（距离 0.79），$w_1$ 变为 (0.30, 1.05, 0.45)。
- 3. 样本 $x_3^3$，赢家 $w_2$（距离 0.73），$w_2$ 变为 (0.05, 0.30, 1.20)。
- 4. 样本 $x_4$，赢家 $w_3$（距离 0.89），$w_3$ 变为 (0.97, 0.33, 0.30)。
- ...
- 156. 样本 $x_6$，赢家 $w_1$（距离 0.56），$w_1$ 变为 (1.04, 1.33, 1.38)。
- 157. 样本 $x_1$，赢家 $w_1$（距离 0.57），$w_1$ 变为 (1.05, 1.37, 1.42)。
- 158. 样本 $x_2$，赢家 $w_3$（距离 0.58），$w_3$ 变为 (0.46, 0.17, 0.17)。

159. 采样 $x_3$，获胜者 $w_2$（距离 0.02），$w_2$ 更新为 (0.00, 0.49, 1.48)。
160. 采样 $x_4$，获胜者 $w_3$（距离 0.58），$w_3$ 更新为 (0.52, 0.15, 0.15)。
161. 采样 $x_5$，获胜者 $w_3$（距离 0.50），$w_3$ 更新为 (0.52, 0.18, 0.18)。
162. 采样 $x_6$，获胜者 $w_1$（距离 0.56），$w_1$ 更新为 (1.05, 1.33, 1.38)。

请注意，输入样本与权重向量之间的关联在模式呈现的第二轮循环后趋于稳定，尽管权重向量仍在继续变化。

Mehrotra 等人 [142] 还提到了一种称为 LVQ2 学习算法的变体，它使用了不同的学习规则，但更新规则与 LVQ1 类似。

在该过程的一个应用中，Patazopoulos 等人 [160] 应用 LVQ 网络，基于提取的形态计量和纹理特征来区分良性细胞和恶性细胞。另一个 LVQ 网络也被应用于尝试在患者层面进行区分。数据由 470 份来自同等数量尿路上皮病变患者的尿液样本组成。为了研究目的，共测量了 45,452 个细胞。训练样本分别使用了 30% 的患者和细胞。该研究包括 50 例结石症、61 例炎症、99 例良性前列腺增生、5 例原位癌、71 例 I 级膀胱移行细胞癌 (TCCB) 和 184 例 II 级和 III 级 TCCB。

该应用能够正确分类 95.42% 的良性细胞和 86.75% 的恶性细胞。在患者层面，LVQ 网络能够正确分类 100% 的良性病例和 95.6% 的恶性病例。总体准确率分别为 90.63% 和 97.57%。Maksimovic 和 Popovic [137] 比较了用于分类四肢瘫痪者手臂运动的替代网络。研究了以下手部运动：I - 在身体侧面近端上下移动；II - 在肩膀高度以上左右移动；III - 上臂（肱骨）内旋/外旋。

图 4.2 展示了所使用的神经网络的正确分类百分比。

Vuckovic 等人 [215] 使用神经网络，根据任意受试者 1 秒长的全频谱 EEG 序列来分类警觉与嗜睡状态。实验数据收集自 17 名受试者。两位 EEG 解读专家提供了专业知识，用于训练比较中使用的三个人工神经网络 (ANN)：具有恒等激活函数的单层感知器（Widrow-Hoff 优化）、具有 Sigmoid 激活函数的感知器（Levenberg-Marquart 优化）和 LVQ 网络。

LVQ 网络产生了最佳的分类效果。验证使用了 12 名志愿者，使用 $t$ 统计量，人类评估与网络之间的匹配度为 94.37 ± 1.95%。

![img/7620273a47b00576c3cb6bfd66ff79ba_86_0.png](img/7620273a47b00576c3cb6bfd66ff79ba_86_0.png)

图 4.2
所有 ANN 和所有测试运动试验的分类成功率。

#### 4.1.3 自适应谐振理论 (ART) 网络

自适应谐振理论 (ART) 模型是执行聚类并允许聚类数量变化的神经网络。ART 与其他聚类方法的主要区别在于，ART 允许用户通过一个称为 *警戒参数* 的用户定义常数来控制同一聚类成员之间的相似程度。

本节我们概述更简单的 ART 网络版本，称为 ART1。图 4.3 所示的 ART1 网络架构由两层神经元组成。$F_1$ 神经元和 $F_2$（聚类）神经元以及一个重置单元共同控制放置在同一聚类单元上的模式或样本元素的相似程度。

ART1 网络仅接受二进制输入。对于连续输入，开发了具有更复杂 $F_1$ 层的 ART2 网络以适应连续输入。

输入层 $F_1$ 接收并保持输入模式，第二层 $F_2$ 以与给定输入相关联的模式进行响应。如果返回的模式与输入模式足够相似，则匹配成功。然而，如果差异显著，则层间会进行通信，直到发现匹配，否则将围绕新的输入向量形成一个新的模式聚类。

训练算法如图 4.4 所示（Mehrotra 等人 [142] 或 Fausett [69]）。

Mehrotra 等人 [142] 的以下示例说明了计算过程。

![img/7620273a47b00576c3cb6bfd66ff79ba_87_0.png](img/7620273a47b00576c3cb6bfd66ff79ba_87_0.png)

考虑一组向量 {(1, 1, 0, 0, 0, 0, 1), (0, 0, 1, 1, 1, 1, 0), (1, 0, 1, 1, 1, 1, 0), (0, 0, 0, 1, 1, 1, 0), 和 (1, 1, 0, 1, 1, 1, 0)} 使用 ART1 算法进行聚类。设警戒参数 ρ = 0.7。

我们从一个节点开始，其自上而下的权重全部初始化为 1，即 $t_{l,1}(0) = 1$，自下而上的权重设置为 $b_{1,l}(0) = 1/8$。这里 n = 7，初始 m = 1。给定第一个输入向量 (1, 1, 0, 0, 0, 0, 1)，我们计算

$y_1 = 1/8 \times 1 + 1/8 \times 1 + 1/8 \times 0 + ... + 1/8 \times 0 + 1/8 \times 1 = 3/8$, (4.9)

并且 $y_1$ 被宣布为无争议的获胜者。由于

$\sum_{l=1}^7 t_{l,1}x_l / \sum_{l=1}^7 x_l = 3/3 = 1 > 0.7$, (4.10)

满足警戒条件，更新后的权重为

$b_{1,l}(1) = \begin{cases} 1/(0.5 + 3) = 1/3.5 & \text{对于 } l = 1, 2, 7; \\ 0 & \text{其他情况。} \end{cases}$ (4.11)

同样，

$t_{l,1}(1) = t_{l,1}(0)x_l$. (4.12)

初始化每个自上而下的权重 $t_{l,j}(0) = 1$；
初始化每个自下而上的权重 $b_{j,l}(0) = \frac{1}{n+1}$；
当网络尚未稳定时，**执行**
1.  呈现一个随机选择的模式 $x = (x_1, \dots, x_n)$ 进行学习。
2.  令活动集 $A$ 包含所有节点；为每个节点 $j \in A$ 计算 $y_j = b_{j,1}x_1 + \dots + b_{j,n}x_n$；
    (a) 令 $j^*$ 为 $A$ 中具有最大 $y_j$ 的节点，平局时任意打破；
    (b) 计算 $s^* = (s_1^*, \dots, s_n^*)$，其中 $s_l^* = t_{l,j^*}x_l$；
    (c) 使用给定的警戒参数 $\rho$ 比较 $s^*$ 和 $x$ 之间的相似性：
        如果 $\frac{\sum_{l=1}^n s_l^*}{\sum_{l=1}^n x_l} \le \rho$，则从集合 $A$ 中移除 $j^*$
        否则将 $x$ 与节点 $j^*$ 关联并更新权重：
        $$b_{j^*,l}(\text{new}) = \frac{t_{l,j^*}(\text{old})x_l}{0.5 + \sum_{l=1}^n t_{l,j^*}(\text{old})x_l}$$
        $$t_{l,j^*}(\text{new}) = t_{l,j^*}(\text{old})x_l$$
        直到 $A$ 为空或 $x$ 已与某个节点 $j$ 关联；
3.  如果 $A$ 为空，则创建一个新节点，其权重向量与当前输入模式 $x$ 一致；
**结束-循环**

##### 图 4.4
ART1 中更新权重的算法。

这些方程产生以下权重矩阵。

$$B(1) = \left[ \frac{1}{3.5} \quad \frac{1}{3.5} \quad 0 \quad 0 \quad 0 \quad 0 \quad \frac{1}{3.5} \right]^T, \quad T(1) = [1 \quad 1 \quad 0 \quad 0 \quad 0 \quad 0 \quad 1]^T, \quad (4.13)$$

现在，我们呈现第二个样本 $(0, 0, 1, 1, 1, 1, 0)$。这产生 $y_1 = 0$，但无争议的获胜者不满足警戒阈值，因为 $\sum_l t_{l,1}x_l / \sum_l x_l = 0 < 0.7$。因此必须生成第二个节点，其自上而下的权重与样本相同，自下而上的权重在样本中对应于零的位置为零，其余新的自下而上权重等于 $1/(0.5 + 0 + 0 + 1 + 1 + 1 + 1 + 0)$。

新的权重矩阵为

$$B(2) = \left[ \begin{array}{ccccccc} \frac{1}{3.5} & \frac{1}{3.5} & 0 & 0 & 0 & 0 & \frac{1}{3.5} \\ 0 & 0 & \frac{1}{4.5} & \frac{1}{4.5} & \frac{1}{4.5} & \frac{1}{4.5} & 0 \end{array} \right]^T \quad (4.14)$$

和

$$T(2) = \begin{bmatrix} 1 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 1 & 1 & 1 & 1 & 0 \end{bmatrix}^T$$

当第三个向量 $(1, 0, 1, 1, 1, 1, 0)$ 呈现给该网络时，

$$y_1 = \frac{1}{3.5} \text{ 和 } y_2 = \frac{4}{4.5} \quad (4.15)$$

是节点输出，第二个节点是明显的获胜者。警戒测试成功，因为 $\sum_{l=1}^7 t_{l,2}x_l / \sum_{l=1}^7 x_l = \frac{4}{5} \ge 0.7$。因此，第二个节点的权重被调整，每个自上而下的权重是旧自上而下权重与样本 $(1, 0, 1, 1, 1, 1, 0)$ 对应元素的乘积，而每个自下而上的权重是通过将此量除以 $0.5 + \sum_l t_{l,2}x_l = 4.5$ 得到的。这导致权重矩阵没有变化，因此 $B(3) = B(2)$ 且 $T(3) = T(2)$。

当第四个向量 $(0, 0, 0, 1, 1, 1, 0)$ 呈现给该网络时，

$$y_1 = \frac{1}{3.5} \text{ 和 } y_2 = \frac{3}{4.5} \quad (4.16)$$

是节点输出，第二个节点是明显的获胜者。警戒测试成功，因为 $\sum_{l=1}^7 t_{l,2}x_l / \sum_{l=1}^7 x_l = \frac{3}{3} \ge 0.7$。因此，第二个节点的权重被调整，每个自上而下的权重是旧自上而下权重与样本 $(0, 0, 0, 1, 1, 1, 0)$ 对应元素的乘积，而每个自下而上的权重是通过将此量除以 $0.5 + \sum_l t_{l,2}x_l = 3.5$ 得到的。产生的权重矩阵为

$$B(4) = \begin{bmatrix} \frac{1}{3.5} & \frac{1}{3.5} & 0 & 0 & 0 & 0 & \frac{1}{3.5} \\ 0 & 0 & 0 & \frac{1}{3.5} & \frac{1}{3.5} & \frac{1}{3.5} & 0 \end{bmatrix}^T, \quad T(4) = \begin{bmatrix} 1 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 0 \end{bmatrix}^T. \quad (4.17)$$

当第五个向量 $(1, 1, 0, 1, 1, 1, 0)$ 呈现给该网络时，

$$y_1 = \frac{2}{3.5} \text{ 和 } y_2 = \frac{3}{4.5} \quad (4.18)$$

是节点输出，第二个节点是明显的获胜者。警戒测试失败，因为 $\sum_{l=1}^7 t_{l,2}x_l / \sum_{l=1}^7 x_l = \frac{3}{5} < 0.7$。因此，活动集 $A$ 缩减为仅包含第一个节点，该节点成为新的获胜者（无争议）。警戒测试对该节点也失败，$\sum_l t_{l,1}x_l / \sum_{l=1}^7 x_l = \frac{2}{5} \le 0.7$。需要创建第三个节点因此，所创建的权重矩阵为

$$B(5) = \begin{bmatrix} \frac{1}{3.5} & \frac{1}{3.5} & 0 & 0 & 0 & 0 & \frac{1}{3.5} \\ 0 & 0 & 0 & \frac{1}{3.5} & \frac{1}{3.5} & \frac{1}{3.5} & 0 \\ \frac{1}{5.5} & \frac{1}{5.5} & 0 & \frac{1}{5.5} & \frac{1}{5.5} & 0 & 0 \end{bmatrix}^T, \quad T(5) = \begin{bmatrix} 1 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 0 \\ 1 & 1 & 0 & 1 & 1 & 1 & 0 \end{bmatrix}^T$$

我们现在再次遍历所有样本。这可以按随机顺序进行，但我们选择与早期循环相同的顺序。在第三个向量呈现后，权重矩阵再次被修改为以下形式：

$$B(8) = \begin{bmatrix} \frac{1}{3.5} & \frac{1}{3.5} & 0 & 0 & 0 & 0 & \frac{1}{3.5} \\ 0 & 0 & 0 & \frac{1}{3.5} & \frac{1}{3.5} & \frac{1}{3.5} & 0 \\ \frac{1}{4.5} & 0 & 0 & \frac{1}{4.5} & \frac{1}{4.5} & \frac{1}{4.5} & 0 \end{bmatrix}^T, \quad T(8) = \begin{bmatrix} 1 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 & 1 & 1 & 0 \end{bmatrix}^T$$

后续的样本呈现不会导致权重的进一步变化，$T(8)$ 代表了给定样本的原型。因此，网络已经稳定。更多细节请参见 Mehrotra 等人 [142]。

接下来，我们描述一些 ART 神经网络的应用。

Santos [184] 和 Santos 等人 [186] 使用神经网络和分类树诊断涂片阴性肺结核（SPNT），该病占报告的肺结核病例的 30%。数据来自 2001 年 3 月至 2002 年 9 月期间，从里约热内卢联邦大学教学医院保健单元转诊的 136 名患者。

仅使用症状和身体状况来构建神经网络和分类树。协变量向量包含 3 个连续变量和 23 个二元变量。

在此应用中，一个 ART 神经网络识别出三组患者。在每一组中，诊断结果来自一个单隐层前馈网络。神经网络的灵敏度为 71% 至 84%，特异性为 61% 至 83%，表现略优于分类树。文献中基于实验室结果的统计模型显示灵敏度为 49% 至 100%，特异性为 16% 至 86%。Santos [184] 和 Santos 等人 [186] 的神经网络仅使用了临床信息。

Rozenthal [182] 和 Rozenthal 等人 [183] 应用 ART 神经网络分析了 53 名符合《精神疾病诊断与统计手册》（DSM-IV）标准并接受神经心理学测试的精神分裂症患者（无成瘾、身体能力正常、年龄在 50 岁以下）的数据。精神分裂症患者表现出至少两种功能症状模式：那些有幻觉、思维混乱和自尊心低（阴性维度）；那些言语贫乏和思维混乱（瓦解维度）。该神经网络的应用（以及作为比较的经典统计聚类）指出了两个重要的聚类。低智商和阴性维度聚类在聚类数量增加时保持稳定。该聚类似乎充当了一个吸引子，影响了更严重的病例，并且不易对治疗产生反应。表 4.1 至 4.4 展示了该研究的结果。

##### 表 4.1

根据教育水平、智商和发病年龄呈现的样本。

| 教育水平 | 患者人数 (n = 53) | 智商 (m ± dp) | 发病年龄 (m ± dp) |
|---|---|---|---|
| 大学 | 22 | 84.91 ± 07.59 | 21.64 ± 5.58 |
| 高中 | 19 | 80.84 ± 0.07 | 19.5 ± 6.13 |
| 小学 | 12 | 75.75 ± 08.88 | 16.67 ± 3.89 |

##### 表 4.2

根据神经心理学发现的聚类模式。

| | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | RAVLT¹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 第一组 (n = 20) | 77.6 | 7.7 | 7.0 | -0.05 | 4.2 | 11.2 | 2.7 | 0.05 | 4.2 | -1.8 | -4.2 | 8.3 |
| 第二组 (n = 3) | 84 | 2.0 | 24.1 | -3.1 | 4.6 | 11.6 | 2.0 | 100 | 5.5 | -1.8 | 9.1 | 11.5 |

¹ Rey 听觉词语学习测验 (RAVLT)。

##### 表 4.3

根据神经心理学发现的三种聚类模式。

| | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | RAVLT¹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 第一组 (n = 20) | 77.6 | 7.7 | 7.0 | -0.05 | 4.2 | 11.2 | 2.7 | 0.05 | 4.2 | -1.8 | -4.2 | 8.3 |
| 第二组a (n = 20) | 84.7 | -0.5 | 57.1 | -14.1 | 4.5 | 10.9 | 1.9 | 1 | 5.0 | -1.7 | -9.1 | 11.4 |
| 第二组b (n = 13) | 84.9 | 3.7 | 29 | -4.0 | 4.7 | 12.1 | 2.1 | 1 | 5.8 | -1.8 | 20.8 | 11.6 |

¹ Rey 听觉词语学习测验 (RAVLT)。

Chiu 等人 [39] 基于 ART 神经网络开发了一个用于动脉脉搏的自组织聚类系统。该技术在临床神经生理学实验室中提供了至少三种新的诊断工具。首先，受意外人工运动（即物理干扰）影响的片段可以通过 ART2 神经网络根据状态分布图轻松确定。其次，在将 ART2 网络应用于输入模式（即最小心脏周期）后，将创建几个类别。这些脉搏信号类别对于医生在常规临床使用中的诊断很有用。第三，状态分布图提供了一种替代方法，以协助医生评估异常和正常自主控制的迹象。该方法在自主神经系统的检查中显示出临床适用性。

##### 表 4.4

根据神经心理学发现的四种聚类模式。

| | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | RAVLT¹ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 第一组 (n = 20) | 77.6 | 7.7 | 7.0 | -0.05 | 4.2 | 11.2 | 2.7 | 0.05 | 4.2 | -1.8 | -4.2 | 8.3 |
| 第二组c (n = 14) | 80.86 | 0.81 | 12.2 | 6.8 | 4.7 | 10.9 | 2.2 | 1 | 6.0 | -2.0 | 0.9 | 11.4 |
| 第二组d (n = 11) | 85.1 | -1.4 | 51.90 | -12.0 | 4.9 | 11.6 | 2.0 | 1 | 4.7 | -1.7 | -21.2 | 11.2 |
| 第二组e (n = 8) | 90.0 | 7.7 | 43.0 | -6.7 | 4.2 | 12.5 | 1.7 | 1 | 5.6 | -1.6 | 55.4 | 12 |

¹ Rey 听觉词语学习测验 (RAVLT)。

Ishihara 等人 [98] 构建了一个基于 ART 神经网络的感性工学系统，以帮助设计师以最小的努力创造出符合消费者潜在需求的产品。感性工学是一种将人类感觉转化为产品设计的技术。统计模型（线性回归、因子分析、多维标度、质心聚类等）用于分析感觉-设计关系，并为感性工学系统构建规则。尽管可靠，但它们耗时且消耗资源，并且需要与数学约束相关的专业知识。他们发现，他们的 ART 神经网络能够在感性工学系统中快速、自动地构建规则。其规则的分类和特征选择也略优于传统多元分析的结果。

#### 4.1.4 自组织映射（SOM）网络

自组织映射，有时称为拓扑有序映射或 Kohonen 自组织特征映射，与多维标度方法密切相关。其目标是通过较小空间中的点来表示原始空间中的所有点，从而尽可能地保留距离和邻近关系。

有 *m* 个聚类单元排列成一维或二维阵列。

聚类神经元的权重向量作为与该聚类相关的输入模式的示例。在自组织过程中，权重向量与输入模式最匹配（通常是最小欧几里得距离的平方）的聚类神经元被选为获胜者。获胜神经元及其相邻单元（根据聚类神经元的拓扑结构）在二维中通常的拓扑结构中更新其权重（如图 4.5 所示）。

![](img/7620273a47b00576c3cb6bfd66ff79ba_93_0.png)

用于一维和二维阵列的 Kohonen SOM 神经网络的架构及其拓扑结构如图 4.6 至 4.10 所示。图 4.11 展示了 Kohonen SOM 神经网络的权重更新算法（来自 [69]），图 4.12 展示了该算法中神经元的墨西哥帽互连。

Braga 等人 [27] 使用了来自两个双变量正态分布的 1000 个等概率样本，方差为 1，均值向量为 $\mu_1 = (4, 4), \mu_2 = (12, 12)$。分布和数据如图 4.13 和 4.14 所示。

拓扑结构使得每个神经元有 4 个其他相邻神经元。预期生成的映射将保留统计特性，即，对映射的目视检查应能显示数据的分布情况。

图 4.15 给出了初始条件（权重）。图 4.16、4.17 和 4.18 展示了经过一些交互后的映射。

Lourenço [130] 将 SOM 网络、模糊集和经典预测方法相结合，用于短期电力负荷预测。该方法建立了各种负荷曲线，并以语言方式处理气候变量以及来自统计模型的变量。最终模型包括一个分类器方案、一个预测方案和一个改进估计的程序。分类器通过 SOM 神经网络实现。预测器使用统计预测技术（移动平均、指数平滑和 ARMA 类型）。

## 80 多变量统计神经网络模型

**图 4.6**
Kohonen 自组织映射。

**图 4.7**
聚类单元的线性阵列。

**图 4.8**
自组织映射架构。

**图 4.9**
矩形网格的邻域。

**图 4.10**
六边形网格的邻域。

步骤 0 初始化权重 $w_{ij}$
设置拓扑邻域参数。
设置学习率参数。

步骤 1 当停止条件为假时，执行步骤 2-8。

步骤 2 对于每个输入向量 $x$，执行步骤 3-5。

步骤 3 对于每个 $j$，计算：
$D(j) = \sum_i (w_{ij} - x_i)^2$

步骤 4 找到索引 $J$，使得 $D(J)$ 最小。

步骤 5 对于 $J$ 指定邻域内的所有单元以及所有 $i$：
$w_{ij}(\text{new}) = w_{ij}(\text{old}) + \alpha[x_i - w_{ij}(\text{old})]$

步骤 6 更新学习率。

步骤 7 在指定时间减小拓扑邻域的半径。

步骤 8 测试停止条件。

图 4.11
SOM 中更新权重的算法。

图 4.12
墨西哥帽互连。

图 4.13
两个聚类的正态密度函数。

图 4.14
用于 SOM 训练的正态聚类样本。

## 聚类与缩放网络

83

图 4.15
初始权重。

图 4.16
50 次迭代后的 SOM 权重。

图 4.17
300 次迭代后的 SOM 权重。

图 4.18
4500 次迭代后的 SOM 权重。

模型）。模糊逻辑程序使用气候变量来改进预测。（另见 Kartalopoulos [108]。）完整系统如图 4.19 所示。

**图 4.19**
分类器预测系统。

该分类器使用了一个具有 12 个神经元的 SOM 网络，排列成四行三列。1993 年的模式分类如表 4.5 和表 4.6 所示。

**表 4.5**
与 SOM 神经元关联的星期几。

| 1星期日 | 2星期日 | 3星期六 |
|---|---|---|
| 4星期六 | 5星期六 | 6星期一至星期五 |
| 7星期一至星期五 | 8星期一至星期五 | 9星期一至星期五 |
| 10星期一至星期五 | 11星期一至星期五 | 12星期一至星期五 |

**表 4.6**
与 SOM 神经元关联的季节。

| 1 | 2 | 3 |
|---|---|---|
| 4 | 5 | 6冬季 |
| 7夏季 | 8春季 | 9冬季 |
| 10夏季 | 11秋季 | 12冬季 |

所提出的方法比巴西电力系统目前用于预测高峰时段负荷的方法有所改进。Draghici 和 Potter [61] 预测了 HIV 耐药性。由于耐药性是影响 HIV 治疗失败的一个重要因素，预测 HIV 蛋白酶突变体耐药性的能力可能有助于开发更有效、更持久的治疗方案。

他们预测了 HIV 对两种当前蛋白酶抑制剂的耐药性。该问题从两个角度进行了研究。首先，基于 HIV 蛋白酶-药物抑制剂复合物的结构特征构建了一个预测器。特定结构由其抑制剂与蛋白酶之间的接触列表表示。接下来，基于各种耐药突变体的序列数据构建了一个分类器。在这两种情况下，首先使用 SOM 网络以无监督方式提取重要特征并对模式进行聚类。随后，基于训练集中的已知模式进行标记。

分类器的预测性能通过交叉验证来衡量。使用结构信息的分类器以 60% 到 70% 之间的准确率正确分类了先前未见过的突变体。在更丰富的序列上测试了几种架构，准确率为 68%，覆盖率为 69%。然后将多个网络组合成各种多数投票方案。最佳组合在先前未见过的数据上平均达到 85% 的覆盖率和 78% 的准确率。这比随机分类器预期的 33% 准确率高出两倍多。

Hsu 等人 [90] 描述了一种无监督的动态分层自组织方法，该方法建议了适当的聚类数量，用于在微阵列数据中执行类别发现和标记基因识别。在类别发现过程中，所提出的算法识别出能够最好地区分一个类别与其他类别的相应预测基因集。该方法结合了分层聚类的优点和自组织方法对噪声的鲁棒性。

应用于两种癌症类型的 DNA 微阵列数据集的所提出算法已证明其能够产生最合适的聚类数量。此外，通过无监督算法识别出的相应标记基因也与特定癌症类别具有很强的生物学关系。在包含三种白血病类型的白血病微阵列数据上测试的算法能够确定三个主要聚类和一个次要聚类。为四个聚类构建的预测模型表明，较小聚类的预测强度通常较低，因此被标记为不确定聚类。进一步分析表明，不确定聚类可以进一步细分，并且细分与其原始聚类中的两个相关。使用结肠癌微阵列数据进行的另一个测试自动得出了两个聚类，这与数据中的类别数量（癌变和正常）一致。

Mangiameli 等人 [138] 比较了 SOM 网络和七种分层聚类方法的性能：单链接、完全链接、平均链接、质心法、Ward 法、两阶段密度法和 k-近邻法。总共构建了 252 个经验数据集，以模拟几个层次的缺陷，包括离散度、异常观测、无关变量、非均匀聚类。更多细节见表 4.7 至表 4.9。

实验结果是明确的；SOM 网络优于当今常用的所有七种分层聚类算法。此外，SOM 网络的性能在所有这些数据缺陷下都表现出鲁棒性。SOM 的优势在广泛的“混乱数据”条件下得以保持，这些条件是经验数据集的典型特征。此外，随着数据中离散度的增加，SOM 网络相对于分层聚类方法的性能优势增加到主导水平。

在测试的 252 个数据集中，SOM 网络是 191 个数据集最准确的方法，占数据的 75.8%。在 87.3% 的数据集中，SOM 网络的准确率排名第一或第二。对于高离散度数据集，SOM 网络在 90.2% 的情况下最准确，在 91.5% 的情况下排名第一或第二。SOM 网络的平均准确率通常达到 85% 或更高，而其他技术的平均准确率在 35% 到 70% 之间。在研究的 252 个数据集中，只有六个数据集导致了较差的 SOM 结果。这六个数据集出现在数据离散度较低的情况下，其中一个主导聚类包含 60% 或更多的观测值，并且总共有四个或更多聚类。尽管在这些数据条件下性能相对较差，但 SOM 正确分类了平均 72% 的观测值。

这些发现似乎与 Balakrishnan 等人 [13] 报告的 SOM 网络在应用于 108 个数据集时与 *k*-均值聚类方法相比表现不佳相矛盾。

Pereira 等人 [164] 将 SOM 网络应用于伽马射线暴，并提出了存在 5 个爆发聚类。这一结果得到了前馈网络和主成分分析的证实。

### 4.2 降维网络

在本节中，我们将介绍一些旨在处理数据降维问题的神经网络，参见 Tura [212]。

在许多情况下，首先将数据的维度降低到可管理的大小，同时尽可能保留原始信息，然后再进行分析是有用的，甚至是必要的。

有时，一个表面上高维的现象实际上是由少数变量（有时称为“潜在变量”或“因子”）控制的。与所收集的与该现象相关的数据中出现的冗余可能源于，例如：

- 收集的许多变量可能无关。
- 许多变量将是相关的（因此数据中包含一些冗余信息），并且应该找到一组新的不相关或独立的变量。

降低数据维度的一个重要原因是某些作者所称的：“维度诅咒和空空间现象”。维度诅咒现象是指，在没有简化假设的情况下，以给定的推断精度所需的样本量

##### 表 4.7
数据集设计。

| 数据集 | 设计因素 | 数据集数量 |
| :--- | :--- | :--- |
| 基础数据 | 2,3,4 或 5 个聚类；4,6 或 8 个变量；低、中或高离散度 | 36 |
| 无关变量 | 基础数据加 1 或 2 个无关变量 | 72 |
| 聚类密度 | 基础数据加 10% 或 60% 密度 | 72 |
| 异常值 | 基础数据加 10% 或 20% 异常值 | 72 |

##### 表 4.8
聚类间的平均距离。

| 聚类数量 | 平均距离（单位） |
| :--- | :--- |
| 2 | 5.03 |
| 3 | 5.31 |
| 4 | 5.33 |
| 5 | 5.78 |

##### 表 4.9
数据集构建基础。

| 离散度水平 | 平均聚类标准差（单位） | 标准差范围 |
| :--- | :--- | :--- |
| 高 | 7.72 | 3 |
| 中 | 3.72 | 6 |
| 低 | 1.91 | 12 |

精度随变量数量呈指数增长。导致维度灾难的空空间现象，其根源在于高维空间本质上是稀疏的。例如，对于一维标准正态分布 $N(0, 1)$，约70%的质量集中在均值为零、半径为一个标准差的区间（球）内。而对于10维的 $N(0, I)$ 分布，同样的（超）球体仅包含0.02%的质量，需要超过3个标准差的半径才能包含70%的质量。

降维方法中的一个相关概念是样本的内在维度，它被定义为能够充分解释现象的独立变量数量。这是一个定义宽松的概念，通常通过试错过程来获得一个令人满意的值。

降维技术有多种，可分为两类：排除变量和不排除变量。主要技术包括：

-   变量选择：
    -   专家意见；
    -   自动方法：所有可能的回归、最佳子集回归、向后剔除、逐步回归等。
-   使用原始变量：
    -   主成分；
    -   因子分析；
    -   对应分析；
    -   多维尺度分析；
    -   非线性主成分；
    -   独立成分分析；
    -   其他。

本书关注的是后一组技术（其中一些已经描述过：投影寻踪、GAM、多维尺度分析等）。总体概述也可参见 Correia-Perpinan [50]。

现在，我们转向这些降维方法中将使用的数据矩阵的一些通用特性和常见操作。

#### 4.2.1 数据矩阵的基本结构

大多数降维技术中的一个常见操作是将数据矩阵分解为其基本结构（参见 Clausen [46]）。

我们将数据集、数据矩阵记为 $X$，子集 $i$ 中变量 $j$ 的具体观测值记为 $x_{ij}$。$X$ 的维度为 ($n \times p$)，对应于 $p$ 个变量的 $n$ 次观测 ($n > p$)。

任何数据矩阵都可以分解为其特征分量：

$$X_{n \times p} = U_{n \times p} d_{p \times p} V'_{p \times p}, \quad (4.21)$$

这被称为“奇异值分解”，即 SVD。

$U$ 矩阵“总结”了 $X$ 行中的信息，$V$ 矩阵“总结”了 $X$ 列中的信息，$d$ 矩阵是一个对角矩阵，其对角线元素是奇异值，是表示 $U$ 和 $V$ 中每个维度相对重要性的权重，并按从大到小的顺序排列。

如果 $X$ 不包含冗余信息，则 $U$、$V$ 和 $d$ 的维度将等于 $X$ 的最小维度 $p$。该维度称为秩。

如果 $S$ 是一个对称矩阵，其基本结构为：

$$S = UdV' = UdU' = VdV'. \quad (4.22)$$

$X$、$X.X'$ 或 $X'.X$ 的分解揭示了相同的结构：

$$X_{n \times p} = UdV' \quad (4.23)$$
$$XX'_{(n \times n)} = Ud^2U' \quad (4.24)$$
$$X'X_{(p \times p)} = Vd^2V'. \quad (4.25)$$

一个矩形矩阵 $X$ 可以构成对称矩阵（$XX'$ 和 $X'X$），并且可以利用它们的特征结构来获得 $X$ 的结构。如果 $XX' = UD$ 且 $X'X = VDV'$，那么 $X = UD^{\frac{1}{2}}V$。

$U$ 和 $V$ 中对应于特征值 $D_i$ 的列也是相关的。如果 $U_i$ 是 $XX'$ 对应于 $D_i$ 的特征向量，那么 $X'X$ 对应于 $D_i$ 的特征向量等于或正比于 $U_i'X$。

一些降维技术共享相同的分解算法 SVD。它们仅在数据的预分解变换和潜在变量的预分解后变换上有所不同。将使用以下变换：

-   均值偏差
    $$x_{ij} = x_{ij} - \bar{X}_j, \quad (4.26)$$
    其中 $x_j$ 是列（变量 j）的均值。
-   标准化
    $$z_{ij} = \frac{x_{ij} - \bar{X}_j}{S_j}, \quad (4.27)$$
    其中 $\bar{X}_j$ 和 $S_j$ 是列（变量 j）的均值和标准差。
-   单位长度
    $$x_{ij}^* = \frac{x_{ij}}{x_{ij}^2 \frac{1}{2}}. \quad (4.28)$$

双重中心化

$$x_{ij}^* = x_{ij} - \bar{X}_i - \bar{X}_j + \bar{X}_{ij}$$

通过减去行均值和列均值，然后加回总均值得到。

对于分类和频率数据

$$x_{ij}^* = \frac{x_{ij}}{\left( \sum_i x_{ij} \sum_j x_{ij} \right)^{\frac{1}{2}}} = \frac{x_{ij}}{(x_{\bullet j} x_{i \bullet})^{\frac{1}{2}}}$$

通过这些变换，可以得到以下矩阵：

协方差矩阵

$$C = \frac{1}{n} (\mathbf{X} - \bar{\mathbf{X}})' (\mathbf{X} - \bar{\mathbf{X}}')$$

来自均值校正后的数据。

R-相关矩阵

$$R = \frac{1}{n} \mathbf{Z}_c' \mathbf{Z}_c,$$

其中 $\mathbf{Z}_c$ 表示矩阵 $\mathbf{X}$ 在观测数内按列标准化。

Q-相关矩阵

$$Q = \frac{1}{p} \mathbf{Z}_r' \mathbf{Z}_r,$$

其中 $\mathbf{Z}_r$ 表示矩阵 $\mathbf{X}$ 在行内标准化，$p$ 是变量数。

#### 4.2.2 一些降维技术的机制

现在，我们概述 SVD 算法与降维算法之间的关系，其中一些可以使用神经网络计算。

##### 4.2.2.1 主成分分析 (PCA)

在数据集上应用 PCA 时，目标是：

从原始变量中获得一组新的变量（因子、潜在变量），这些变量是不相关的。

降维网络

91

-   希望这些新变量中的一小部分能够解释数据的大部分变异；也就是说，数据可以在较低维度中合理表示，并保留大部分原始信息。
-   这些新变量可以被合理地解释。

该过程通过对 $C$-相关矩阵或 $R$-相关矩阵应用 SVD 来执行。由于 PCA 对变换不是不变的，通常使用 $R$ 矩阵（另见 Dunteman [62] 和 Jackson [100]）。

##### 4.2.2.2 非线性主成分

给定数据矩阵 $X$，此过程包括在某个函数 $\phi(X)$ 上执行 SVD 算法。

在统计文献中，早期的参考文献是 Gnanadesikan [79]，它与核主成分、主曲线以及独立成分分析中的信息最大化方法密切相关。后者将在后面概述。

##### 4.2.2.3 因子分析 (FA)

因子分析的目的也是降低变量集的维度，并旨在用较少数量的假设变量来表示一组变量（参见 [112]）。

PCA 和 FA 之间的主要区别在于：

-   PCA 分解总方差。在标准化变量的情况下，它产生 $R$ 的分解。相比之下，FA 找到约化矩阵 $R - U$ 的分解，其中 $U$ 是与变量相关的“独特”方差的对角矩阵。独特方差是每个变量方差中与其余 $p - 1$ 个变量没有共同之处的部分。
-   PCA 是一种不考虑底层模型而分解相关矩阵的过程。相比之下，FA 有一个基于许多假设的底层模型，包括变量的正态分布。
-   FA 的重点在于将 $X_i$ 解释为假设的未观测公共因子的线性函数加上该变量特有的因子，而 PCA 的重点在于将主成分表示为 $X_i$ 的线性函数。与 PCA 相反，FA 模型没有提供从变量到因子的唯一变换。

##### 4.2.2.4 对应分析 (CA)

对应分析将数据矩阵的行和列表示为低维空间中的点，特别适用于（双向）列联表（参见 Clausen [46] 和 Weller and Romney [217]）。

对数线性模型 (LLM) 也是一种广泛用于分析列联表的方法

##### 4.2.2.5 多维尺度分析

在此，我们将描述多维尺度分析的经典或度量方法，该方法与前述的降维方法密切相关，因为它同样基于SVD算法。我们将不概述替代映射和序数方法。

在多维尺度分析中，我们已知每对观测值之间的距离 $d_{rs}$。给定数据矩阵 $\boldsymbol{X}$，有多种方法可以衡量观测值对之间的距离。由于其中许多方法产生的距离度量不满足三角不等式，因此使用“相异性”一词。

对于连续数据 $\boldsymbol{X}$，最常见的选择是欧几里得距离 $d^2 = \boldsymbol{X}\boldsymbol{X}'$。这取决于变量的测量尺度。一种解决方法是使用相对于观测值协方差矩阵 $\hat{\Sigma}$ 的马氏距离。

对于分类数据，常用的相异性基于简单匹配系数，即两个观测值 $r$ 和 $s$ 共有的特征比例 $c_{rs}$。由于该比例介于零和一之间，因此相异性为 $d_{rs} = 1 - c_{rs}$。

对于序数数据，我们将其视为连续数据，使用其秩次，但需重新缩放到 $(0, 1)$ 范围，以便每个原始特征被赋予相等的权重。

对于连续、分类和序数特征的混合，一个广泛使用的程序是：为每个特征定义一个相异性 $d_{rs}^f$ 和一个指示符 $I_{rs}^f$，仅当特征 $f$ 在两个观测值中都有记录时，$I_{rs}^f$ 才为1。此外，如果特征 $f$ 是分类特征且两个观测值都缺失，则 $I_{rs}^f = 0$。那么

$$d_{rs} = \frac{\sum_f I_{rs}^f d_{rs}^f}{\sum_f I_{rs}^f}. \tag{4.37}$$

在多维尺度分析的经典或度量方法中，也称为主坐标分析，我们假设相异性是由 $p$ 维空间中 $n$ 个点之间的欧几里得距离导出的。步骤如下：

- 从数据矩阵获得距离矩阵 $\boldsymbol{T}$（$\boldsymbol{X}\boldsymbol{X}'$ 或 $\boldsymbol{X}\boldsymbol{\Sigma}\boldsymbol{X}'$）。
- 对相异性矩阵 $\boldsymbol{T}$ 进行双重中心化，记为 $\boldsymbol{T}^*$。
- 使用SVD算法分解矩阵 $\boldsymbol{T}^*$。
- 从最多 $p$ 个非零向量中，在二维（或三维）空间中表示观测值。

更多细节请参见 Cox 和 Cox [52]。

##### 4.2.2.6 独立成分分析（ICA）

如果先描述鸡尾酒会的机制，ICA模型将更容易解释。在鸡尾酒会上，有发言者在交谈，同时麦克风（也称为成分的潜在来源）记录发言者的对话。

在鸡尾酒会上，有 $p$ 个麦克风在 $n$ 个时刻记录或观察 $m$ 位与会者或发言者。此符号与传统多元统计一致。观察到的对话由真实但未观察到的对话混合而成。麦克风并非单独记录对话；对话是混合的。问题是从记录的混合对话中解混或恢复原始对话。

ICA与其他降维方法的关系如图4.20所示，如Hyvärinen [94]所讨论。线条表示紧密联系，线条旁边的文字显示了建立联系所需的假设。

![](img/7620273a47b00576c3cb6bfd66ff79ba_108_0.png)

**图4.20** ICA与其他降维方法的关系。线条表示紧密联系，线条旁边的文字显示了建立联系所需的假设。

在我们形式化ICA方法之前，应该提到基础ICA的根源可以追溯到1950年代Darmois的工作（见Darmois [54]）和1960年代Rao的工作（见Kagan等人 [104]），这些工作涉及线性结构中随机变量的表征。直到最近，这才被ICA研究人员（Comon [47], Jutten和Taleb [103], Fiori [71]）所认识，他们遗憾这种延迟可能阻碍了进展。

对于源分离的一般问题，我们使用统计潜变量模型。假设我们有 $p$ 个 $m$ 个独立成分的线性混合，由下式给出

$$\begin{bmatrix} x_{i1} \\ \vdots \\ x_{ip} \end{bmatrix} = \begin{bmatrix} a_{11}.s_{i1} + \dots + a_{1m}.s_{im} \\ \vdots \\ a_{p1}.s_{i1} + \dots + a_{pm}.s_{im} \end{bmatrix} = \begin{bmatrix} a_{11} & \dots & a_{1m} \\ \vdots & \ddots & \vdots \\ a_{p1} & \dots & a_{pm} \end{bmatrix} \begin{bmatrix} s_{i1} \\ \vdots \\ s_{im} \end{bmatrix}$$

$$\boldsymbol{x}_i = \boldsymbol{A}\boldsymbol{s}_i. \quad (4.38)$$

实际上，更一般的解混情况考虑非线性变换和一个附加误差项

$$\boldsymbol{x}_i = f(\boldsymbol{s}_i) + \boldsymbol{\epsilon}_i. \quad (4.39)$$

模型 (4.38) 是盲源分离方法的基础。“盲”意味着我们对混合矩阵知之甚少或一无所知，并且必须对源 $s_i$ 做出很少的假设。

PCA和FA技术背后的原则是将成分 $s_i$ 的数量限制为较小，即 $m < p$，并且基于获得不相关的源。

ICA考虑 $p = m$ 的情况，获得 $\boldsymbol{A}$ 的估计，并找到尽可能独立的成分 $s_i$。

在估计矩阵 $\boldsymbol{A}$ 之后，我们可以计算其逆矩阵，并简单地通过以下方式获得独立成分：

$$\boldsymbol{s} = \boldsymbol{W}\boldsymbol{x} \quad (4.40)$$

该过程的一些特点是：

- 我们将成分的方差固定为1。
- 我们无法确定成分的顺序。
- 为了估计 $\boldsymbol{A}$，最多只能有一个成分是高斯分布的。独立成分必须是非高斯的。

估计ICA模型的关键是非高斯性和独立性。有几种方法：最大似然和网络熵、互信息和Kulback-Leibler散度、非线性互相关、非线性PCA、高阶累积量和加权协方差矩阵，参见Hyvärinen [94]。关于贝叶斯方法，参见Rowe [181]。

在此，我们概述网络熵最大化的Infomax原理，它等价于最大似然（见Hyvärinen和Oja [96]）。这里，我们遵循Stone和Porril [201] 以及Stone [200]。

考虑方程 (4.40)，$\boldsymbol{s} = \boldsymbol{W}\boldsymbol{x}$。如果信号或源 $s$ 具有累积密度函数（cdf）$g$，那么根据概率积分变换，$g(s)$ 的分布具有均匀分布并具有最大熵。

解混矩阵 $\boldsymbol{W}$ 可以通过最大化联合分布 $\boldsymbol{U} = (U_1, \dots, U_p) = (g_1(s_1), \dots, g_p(s_p))$ 的熵 $H(\boldsymbol{U})$ 来找到，其中 $s_i = \boldsymbol{W}\boldsymbol{x}_i$。正确的 $g_i$ 与 $\boldsymbol{x}_i$ 的cdf具有相同的形式，这足以用sigmoid函数来近似这些cdf，

$$U_i = \tanh(s_i). \quad (4.41)$$

给定 $\boldsymbol{U} = g(\boldsymbol{W}\boldsymbol{x})$，熵 $H(\boldsymbol{U})$ 与 $H(\boldsymbol{x})$ 的关系为：

$$H(\boldsymbol{U}) = H(\boldsymbol{x}) + E \log \left| \frac{\partial \boldsymbol{U}}{\partial \boldsymbol{x}} \right| . \quad (4.42)$$

给定我们希望找到最大化 $H(\boldsymbol{U})$ 的 $\boldsymbol{W}$，我们可以忽略 (4.42) 中的 $H(\boldsymbol{x})$。现在，

$$\frac{\partial \boldsymbol{U}}{\partial \boldsymbol{x}} = \left| \frac{\partial \boldsymbol{U}}{\partial \boldsymbol{s}} \right| \left| \frac{\partial \boldsymbol{s}}{\partial \boldsymbol{x}} \right| = \prod_{i=1}^{p} g'(s_i) |\boldsymbol{W}|. \quad (4.43)$$

因此，方程 (4.42) 变为

$$H(U) = H(\boldsymbol{x}) + E \sum_{i=1}^{p} g'(s_i') + \log |\boldsymbol{W}|. \quad (4.44)$$

给定一个大小为 $n$ 的样本，项 $E(\sum_{i=1}^p g(s_i))$ 可以估计为

$$E \sum_{i=1}^p g(s_i) \approx \frac{1}{n} \sum_{j=1}^n \sum_{i=1}^p \log g'_i \left(s_i^{(j)}\right). \tag{4.45}$$

忽略 $H(\boldsymbol{x})$，方程 (4.44) 产生一个新函数，该函数与 $H(\boldsymbol{U})$ 相差 $H(\boldsymbol{x})$。

$$h(\boldsymbol{W}) = \frac{1}{n} \sum_j \sum_i \log g'_i (s_i^*) + \log |\boldsymbol{W}|. \tag{4.46}$$

定义累积分布函数 $g_i = \tanh$ 并回顾 $g' = (1 - g^2)$，我们得到

$$h(\boldsymbol{W}) = \frac{1}{n} \sum_{j=1}^n \sum_{i=1}^p \log(1 - s_i^{*2}) + \log |\boldsymbol{W}| \tag{4.47}$$

其关于 $\boldsymbol{W}$ 的最大化得到

$$\nabla \boldsymbol{W} = \frac{\partial H(\boldsymbol{W})}{\partial \boldsymbol{W}} = \frac{\partial h(\boldsymbol{W})}{\partial (\boldsymbol{W})} = (\boldsymbol{W}')^{-1} + 2.\boldsymbol{s}.\boldsymbol{x}', \tag{4.48}$$

并且可以通过对 $\boldsymbol{W}$ 进行大小为 $\eta$ 的小步调整来找到一个解混矩阵

$$\Delta \boldsymbol{W} = \eta \quad \boldsymbol{W}'^{-1} - 2.\boldsymbol{s}.\boldsymbol{x}' . \tag{4.49}$$

经过重新缩放后，可以证明（参见 Lee [122, p. 41, p. 45]）一个更通用的表达式是

$$\Delta \boldsymbol{W} \approx \begin{cases} (\boldsymbol{I} - \tanh(\boldsymbol{s})\boldsymbol{s}' - \boldsymbol{s}\boldsymbol{s}')\boldsymbol{W} & \text{超高斯} \\ (\boldsymbol{I} + \tanh(\boldsymbol{s})\boldsymbol{s}' - \boldsymbol{s}\boldsymbol{s}')\boldsymbol{W} & \text{亚高斯} \end{cases} . \tag{4.50}$$

超高斯随机变量通常具有“尖峰”概率密度函数（PDF）和重尾，即 PDF 在零点和变量的大值处相对较大，而在中间值处较小。一个典型的例子是拉普拉斯（或双指数）分布。相比之下，亚高斯随机变量通常具有“平坦”的 PDF，在零点附近相当恒定，而在变量的大值处非常小。一个典型的例子是均匀分布。

我们以 Lee [122, p. 32] 中两个模拟示例来说明 ICA 和 PCA 的应用，结束本节。第一个模拟示例涉及两个均匀分布的源 $s_1$ 和 $s_2$。

源通过以下方式线性混合：

$$\boldsymbol{x} = \boldsymbol{A}\boldsymbol{s} \tag{4.51}$$
$$\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 1 & 2 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} s_1 \\ s_2 \end{bmatrix} .$$

**图 4.21**
均匀源的 PCA 和 ICA 变换。左上：原始源的散点图。右上：混合信号。左下：使用 PCA 恢复的源。右下：使用 ICA 恢复的源。

图 4.21 显示了应用混合变换以及应用 PCA 和 ICA 的结果。我们看到 PCA 仅对数据进行球形化（去相关），而 ICA 不仅对数据进行球形化，还对其进行旋转，使得 $\hat{s}_1 = u_1$ 和 $\hat{s}_2 = u_2$ 具有与 $s_1$ 和 $s_2$ 相同的方向。

图 4.22 中的第二个示例显示了两个语音信号 $s_1$ 和 $s_2$ 的时间序列。信号如前一个示例在方程 (4.51) 中线性混合。解表明恢复的源被置换了并且被缩放了。

#### 4.2.3 PCA 网络

有几种用于执行 PCA 的神经网络架构（参见 Diamantaras 和 Kung [59] 以及 Hertz 等人 [87]）。它们可以是：

- 自联想器类型。网络被训练以最小化
$$\sum_{i=1}^n \sum_{k=1}^p (y_{ik}(x - x_{ik}))^2 \quad (4.52)$$

**图 4.22**
语音信号的 PCA 和 ICA 变换（顶部：原始源，第二行：混合信号，第三行：使用 PCA 恢复的源，底部：使用 ICA 恢复的源）。

或

$||x' - F_1(x)|| = ||A'(x - \mu)||.$ (4.53)

具有两层和恒等激活函数的架构如图 4.23 所示。

- 基于 Oja（赫布）规则的网络
  网络被训练以找到最小化 $\sum_{i=1}^{n} ||x_i - W'Wx_i||^2$ (4.54) 的 $W$，其架构如图 4.24 和 4.25 所示。

已经提出了几种更新规则，所有这些规则都遵循相同的矩阵方程

$\Delta W_l = \eta_l y_l x_l' - K_l W_l,$ (4.55)

其中 $x_l$ 和 $y_l$ 是输入和输出向量，$\eta_l$ 是学习率，$W_l$ 是第 $l$ 次迭代的权重矩阵，$K_l$ 是一个矩阵，其选择取决于特定算法，例如以下：

**图 4.23**
自联想 PCA 网络。

**图 4.24**
Oja 规则 PCA 网络架构。

1. Williams 规则：$K_l = y_l y_l'$

2. Oja-Karhunen 规则：$K_t = 3D(y_l y_l') + 2L(y_n y_n')$

3. Sanger 规则：$K_l = L(y_l y_l')$

其中 $D(A)$ 是一个对角矩阵，其对角线元素与 $A$ 的相同，$L(A)$ 是一个矩阵，其主对角线及以上元素为零。其他元素与 $A$ 的相同。例如：

$$D \begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 0 & 5 \end{bmatrix} \quad L \begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 3 & 0 \end{bmatrix}.$$

为了说明涉及的计算，考虑表 4.10 中 $p = 3$ 个变量的 $n = 4$ 个样本。

**表 4.10**
数据 $p = 3$，$n = 4$。

| n | $x_1$ | $x_2$ | $x_3$ |
|---|---|---|---|
| 1 | 1.3 | 3.2 | 3.7 |
| 2 | 1.4 | 2.8 | 4.1 |
| 3 | 1.5 | 3.1 | 4.6 |
| 4 | 1.1 | 3.0 | 4.8 |

协方差矩阵是

$$S^2 = \frac{1}{5} \begin{bmatrix} 0.10 & 0.01 & -0.11 \\ 0.01 & 0.10 & -0.10 \\ -0.11 & -0.10 & 0.94 \end{bmatrix},$$

特征值和特征向量如表 4.11 所示。

现在，我们将使用神经网络架构计算第一个主成分。

我们选择所有 $l$ 值的 $\eta_l = 1.0$，并选择初始值 $w_1 = 0.3$，$w_2 = 0.4$ 和 $w_3 = 0.5$。对于第一个输入 $x_1 = (0, 0.2, -0.7)$，我们有

$$y = (0.3, 0.4, 0.5).(0, 0.2, -0.7) = -0.27,$$
$$\triangle W = (-0.27(0, 0.2, -0.7) - (-0.27)^2.(0.3, 0.4, 0.5)),$$
$$W = (0.3, 0.4, 0.5) + \triangle W = (0.278, 0.316, 0.652).$$

**表 4.11**
协方差矩阵 $S^2$ 的 SVD。

| 特征值 | 特征向量 | | |
| --- | --- | --- | --- |
| | $V_1$ | $V_2$ | $V_3$ |
| $d_1$ 0.965 | -0.823 | 0.553 | -0.126 |
| $d_2$ 0.090 | -0.542 | -0.832 | -0.115 |
| $d_3$ 0.084 | -0.169 | -0.026 | -0.985 |

对于下一个输入 $x_2 = (0.1, -0.2, -0.3)$，我们有

$y = -0.231,$ (4.61)
$\triangle W = (-0.231(0.10, -0.20, -0.30) - (-0.231)^2.(0.278, 0.316, 0.651)),$ (4.62)
$W = (0.278, 0.316, 0.652) + \triangle W = (0.240, 0.346, 0.687).$ (4.63)

随后呈现的 $x_3, x_4,$ 和 $x_5$ 分别将权重矩阵更改为 $(0.272, 0.351, 0.697)$、$(0.238, 0.313, 0.751)$ 和 $(0.172, 0.293, 0.804)$。这个过程重复进行，循环遍历输入向量 $x_1, x_2, \dots, x_5$。在第二次迭代结束时，权重变为 $(-0.008, -0.105, 0.989)$，在第三次交互结束时，权重变为 $(-0.111, -0.028, 1.004)$。权重调整过程以这种方式继续，从而得到第一个主成分。

Diamantaras 和 Kung [59] 中提到了进一步的应用。大多数应用在人脸、元音、语音识别中。Diamantaras 和 Kung [59] 以及 Nicole [153] 中介绍了替代规则性能的比较。后者作者还将神经计算 PCA 的替代算法与使用 Fisher 鸢尾花数据 [72] 的经典批量 SVD 进行了比较。

#### 4.2.4 非线性 PCA 网络

非线性 PCA 网络被训练以最小化：

$$\frac{1}{n} \sum_{i=1}^{n} \|\boldsymbol{x}_i - \boldsymbol{W}' \varphi(\boldsymbol{W} \boldsymbol{x})\|^2$$

其中 $\varphi$ 是一个具有标量参数的非线性函数。

由于根据 Kolmogorov 定理，函数 $\varphi$ 可以用正弦函数的和来近似，因此非线性 PCA 网络的架构如图 4.26 所示。

Diamantaras 和 Kung [59] 中给出了在人脸识别上的应用。

#### 4.2.5 FA 网络

人工神经网络在因子分析中的应用已经使用两种类型的架构实现：

**1) 使用自联想网络**

Sun 和 Lai [202] 实现的这个网络称为 SunFA。

该概念在于通过两个因子对称矩阵 $\boldsymbol{F}_{p \times m}$ 和 $\boldsymbol{F}'_{p \times m}$ 的叉积（或外积）来表示相关矩阵 $\boldsymbol{R} = (r_{ij})$。

这里的网络架构是图 4.23 的架构，当有 $m$ 个公因子时...网络训练的目标是最小化函数

$$E = (r_{12} - \sum_{k=1}^m f_{1k}f_{2k})^2 + (r_{13} - \sum_{k=1}^m f_{1k}f_{3k})^2 + \dots + (r_{1p} - \sum_{k=1}^m f_{1k}f_{pk})^2 + (r_{23} - \sum_{k=1}^m f_{2k}f_{3k})^2 + \dots + (r_{2p} - \sum_{k=1}^m f_{2k}f_{pk})^2 + \dots + (r_{p-1,p} - \sum_{k=1}^m f_{p-1,k}f_{pk})^2.$$

Sun 和 Lai [202] 报告了将该方法应用于测量12名学生能力（言语、数字等）的结果，以及将他们的方法与另外四种方法（因子分析、主轴法、最大似然法和图像分析）进行比较的模拟结果。

他们使用了五个相关矩阵，样本量分别为 $n = 82, 164$ 和 $328$，因子矩阵为 $A$、$B$ 和 $C$。从每个相关矩阵中抽取了十组相关子矩阵。他们发现 SunFA 是最佳方法。

##### 2) 使用 PCA（Hebbian）网络

这里使用 PCA 网络来提取相关矩阵的主成分，并选择将在因子分析中使用的因子（成分）数量 $m$。然后，第二个 PCA 网络提取在前一步分析中选定的 $m$ 个因子。

Delichere 和 Memmi [57]、Delichere 和 Memmi [56] 以及 Calvo [30] 都使用了这个流程。Delichere 和 Memmi 使用一种称为广义 Hebbian 算法（GHA）的更新算法，而 Calvo 使用自适应主成分提取（APEX）。参见 Diamantaras 和 Kung [59]。

我们概述一下 Calvo 的应用。数据由八名学生在四个科目（数学、生物、法语和拉丁语）中的学校成绩组成。第一个 PCA 网络显示，第一个主成分解释了总方差的 $73\%$，第二个主成分解释了 $27\%$。

第二个网络使用了图 4.27 所示的架构。

Calvo 得到了表 4.12 和 4.13 以及图 4.28 和 4.29 中的结果，他还报告说，特征值与使用商业软件（SPPS）获得的结果在 ($\pm 0.01$) 范围内相等。

#### 4.2.6 对应分析（CA）网络

唯一概述了如何将神经网络用于 CA 的参考文献是 Lebart [117]。其明显的架构与用于 SVD 或 PCA 的架构相同，如图 4.30 所示。这里，我们取

$$Z_{ij} = \frac{f_{ij} - f_{i\bullet}f_{\bullet j}}{\sqrt{f_{i\bullet}f_{\bullet j}}}.$$

遗憾的是，目前似乎还没有任何基于真实数据的应用。

**图 4.27**
因子分析 APEX 网络。

**图 4.28**
因子空间中的原始变量。

**图 4.29**
因子空间中的学生。

**表 4.12**
四个科目的学校成绩。

| 学生 | 数学 | 生物 | 法语 | 拉丁语 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 13 | 12.5 | 8.5 | 9.5 |
| 2 | 14.5 | 14.5 | 15.5 | 15 |
| 3 | 5.5 | 7 | 14 | 11.5 |
| 4 | 14 | 14 | 12 | 12.5 |
| 5 | 11 | 10 | 5.5 | 7 |
| 6 | 8 | 8 | 8 | 8 |
| 7 | 6 | 7 | 11 | 9.5 |
| 8 | 6 | 6 | 5 | 5.5 |

**表 4.13**
保留的两个因子的载荷。

| | 因子 1 | 因子 2 |
|---|---|---|
| 数学 | -0.4759 | -0.5554 |
| 生物 | -0.5284 | -0.4059 |
| 法语 | -0.4477 | 0.6298 |
| 拉丁语 | -0.5431 | 0.3647 |

#### 4.2.7 独立成分分析（ICA）网络

ICA 的通常流程遵循以下步骤：

- 标准化数据。
- 白化（去相关，即应用 PCA）。
- 获得独立成分（例如，Informax，即 NPCA）。

一种可能的架构如图 4.31 所示，其中

$$x = Qs + \varepsilon$$

步骤如下：

- 白化：$v_k = Vx_k$。
- 独立成分：$y_k = Wv_k$。

现在，我们介绍一些 ICA 的近期应用。

Fisher 鸢尾花数据：Lee [122] 将基于 ICA 的分类与分类算法进行了比较。该数据集包含 3 个类别，每个类别指一种鸢尾花类型，4 个变量，每个类别有 50 个观测值。训练集包含 75% 的观测值，测试集包含 25%。测试数据中的分类错误为 3%。使用 boosting 的简单分类和 k-means 聚类分别给出了 4.8% 和 4.12% 的错误率。图 4.32 展示了独立方向（基向量）。

**图 4.32**
独立成分混合分类的示例。有 4 个不同的类别，每个类别由两个独立变量和偏置项生成。该算法能够找到每个类别的独立方向（基向量）和偏置项。

Draghici 和 Potter [61] 实现了一种基于 ICA 方法的数据挖掘技术，为不同的 HIV 疗法生成可靠的独立数据集。他们考虑了一个包含三种算法的耦合模型：

i. ICA 模型用于数据精炼和归一化。该模型接受特定患者的 CD4+、CD8+ 和病毒载量数据的混合，并使用从其他 HIV 库获得的更广泛的数据集对其进行归一化。ICA 用于分离嵌入在所考虑库中的独立模式组。

ii. 聚类（Kohonen 映射）网络用于选择由 ICA 算法选择的、接近所考虑输入数据的模式。这两种机制有助于选择相似数据，并通过丢弃不相关的数据集来改进系统。

iii. 最后，使用非线性回归模型来预测 CD4+、CD8+ 和病毒载量的未来突变。

作者指出，与使用一组联立微分方程的常规数学建模相比，他们的方法具有一系列优势，后者需要专家将动态行为纳入方程中。

同样值得关注的还有 Karhunen 等人 [107]、Lee 等人 [123] 和 Giannakopoulos 等人 [77]。

接下来，我们讨论 Hyvärinen 等人 [95] 提到的一些金融应用示例：

i. 将 ICA 作为 PCA 的补充工具应用于股票投资组合研究，使得数据的潜在结构更容易被观察到。这有助于最小化投资策略中的风险。

ii. ICA 被应用于寻找影响同一零售连锁店所有商店现金流的共同基本因素。可以分析管理行动的影响。

iii. 时间序列预测。ICA 已被用于预测时间序列数据，首先预测共同成分，然后转换回原始序列。

在金融领域的进一步应用见于 Chan 和 Cha [35] 以及 Cha 和 Chan [33]。Girolami [78] 的著作也给出了将 ICA 聚类应用于瑞士银行纸币伪造数据的应用。

### 4.3 分类网络

如前所述，模式识别中的两个重要任务是模式分类和聚类或向量量化。这里，我们讨论分类问题，其任务是将具有多个测量特征的对象分配到几个不同类别中的一个。设一个对象（过程、图像、个体等）由 $k$ 维向量 $\mathbf{x} = (x_1, \dots, x_k)$ 表征，并设 $c_1, c_2, \dots, c_L$ 为表示每个类别的标签。

目标是构建一个算法，该算法将利用向量 $\mathbf{x}$ 的分量 $x_1, \dots, x_k$ 中包含的信息，将该向量分配到 $L$ 个不同类别中的一个。通常，模式分类器或判别函数计算 $L$ 个函数（相似性度量）$P_1, P_2, \dots, P_L$，并将向量 $\mathbf{x}$ 分配到具有最高相似性度量的类别。

在分类问题研究的60多年里，已经提出了许多有用的思想和技术。开创性的工作是 Fisher [72] 和 Rao [172]。综述和比较可见于 Raudys [174]、Asparouhov 和 Krzanowski [11]、Bose [25] 以及 Michie 等人 [143]。

用于分类的神经网络模型已在前面的章节中介绍过。图 3.1(d) 和 3.1(e) 以及图 4.33 至 4.36 展示了神经分类器的分类体系和示例。

## 分类网络

| 结构 | 决策区域类型 | 异或问题 | 区域交错的类别 | 最通用的区域形状 |
| :--- | :--- | :--- | :--- | :--- |
| 单层 | 由超平面界定的半平面 | [图示] | [图示] | [图示] |
| 两层 | 通常为凸区域 | [图示] | [图示] | [图示] |
| 三层 | 任意形状（复杂度受节点数量限制） | [图示] | [图示] | [图示] |

图 4.33
分类法与决策区域。由具有硬限幅非线性的单层和多层感知器可形成的决策区域类型。阴影表示 A 类区域。平滑的闭合轮廓界定了输入分布。

这里我们给出一些使用神经网络解决分类问题的例子。

我们首先介绍概率神经网络在破产预测中的应用。Yang 等人 [228] 使用了 1984 年至 1989 年间 122 家公司的数据，构建了一个针对美国石油和天然气行业的破产预警模型。数据包含五个比率，用于将石油和天然气公司分为破产和非破产两组。这五个比率分别是：净现金流与总资产之比、总债务与总资产之比、勘探费用与总储量之比、流动能力与总储量之比，以及基于逐年变化率计算的总储量趋势。前四个比率经过了通货膨胀调整。数据分为两个独立的集合：一个包含调整后的比率，另一个则未调整。

这 122 家公司被随机分为三组：训练数据集（33 家非破产公司和 11 家破产公司）、验证数据集（26 家非破产公司和 14 家破产公司）和测试数据集（30 家非破产公司和 8 家破产公司）。

测试了四种分类方法：FISHER 表示 Fisher 判别分析，FF 表示前馈网络，PNN 表示概率神经网络，PNN* 表示未经数据归一化的概率神经网络。数据归一化形式为：x* = x/||x||。

表 4.14 展示了结果，我们可以看到分类模型的排名为：FISHER、BP、PNN 和 PNN*。

表 4.14
正确分类的公司数量及百分比。

| | 未调整数据 | | | 调整后数据 | | |
|---|---|---|---|---|---|---|
| | 总体 | 非破产 | 破产 | 总体 | 非破产 | 破产 |
| | n = 38 | n = 30 | n = 8 | n = 38 | n = 30 | n = 8 |
| FISHER | 27 (71 %) | 20 (67 %) | 7 (88 %) | 33 (87 %) | 26 (87 %) | 7 (88 %) |
| BP | 28 (74 %) | 24 (80 %) | 4 (50 %) | 30 (79 %) | 30 (100 %) | 0 (0 %) |
| PNN | 25 (66 %) | 24 (80 %) | 1 (13 %) | 26 (68 %) | 24 (80 %) | 2 (25 %) |
| PNN* | 28 (74 %) | 24 (80 %) | 4 (50 %) | 32 (84 %) | 27 (90 %) | 5 (63 %) |

Bounds 等人 [26] 在诊断腰背疾病时，比较了前馈网络、径向基函数、三组临床医生以及一些统计分类方法。数据集涉及 200 名腰背疾病患者。

腰背疾病被分为四个诊断类别：SLBP（单纯性腰背痛）、ROOTP（神经根压迫）、SPARTH（脊柱病理，由肿瘤、炎症或感染引起）、AIB（异常疾病行为，伴有显著的心理因素）。

对于每位患者，数据通过一份列出了所有相关临床特征的勾选表收集。患者数据使用总数据的两个不同子集进行分析。第一个数据集（全面评估）包含全部 145 个勾选表条目，这对应于包括特殊检查在内的所有信息。第二个数据集使用了每位患者 86 个勾选表条目的子集，这些条目对应于一组非常有限的、可由辅助医务人员收集的症状。

四个诊断类别各有 50 名患者。每个类别中的 50 名患者中，有 25 名被选入训练数据集，其余用于测试集。

使用的神经网络包括：用于单个诊断（$y = 1$）和其余三个诊断（$y = 0$）的前馈网络、具有两个输出（用于四类诊断）的前馈网络、具有两个输出的独立网络组合，以及训练后运行 10 次前馈网络的平均值。该网络有一个隐藏层。

径向基网络被设计用于识别所有四个诊断类别。研究探索了中心数量、中心位置以及不同基函数选择的影响。

这些数据还测试了另外两种分类方法和 CCAD（计算机辅助诊断）系统。结果摘要见表 4.15 和表 4.16。径向基函数、CCAD 和 MLP 的性能都相当好。

Santos 等人 [185] 和 Santos 等人 [186] 使用前馈网络诊断甲型肝炎和肺结核，并将该网络与逻辑回归进行了比较。甲型肝炎数据 [185] 涵盖了来自

| 组别 | 决策区域 | 计算单元 | 代表性分类器 |
|---|---|---|---|
| 概率型 | （重叠的 A 和 B 圆形图像） | 分布依赖型 | 高斯混合模型 |
| 超平面型 | （超平面分隔区域的图像） | Sigmoid 型 | 多层感知器、玻尔兹曼机 |
| 感受野（核）型 | （感受野图像） | 核型 | 势函数法、CMAC |
| 样本型 | （样本图像） | 欧几里得范数 | K-近邻、LVQ |

**图 4.35**
四个基本分类器组。

| 组别 | 决策区域 | 计算单元 | 代表性分类器 |
|---|---|---|---|
| 概率型 | （决策区域图像） | 分布依赖型 | 高斯、高斯混合模型 |
| 全局型 | （决策区域图像） | Sigmoid 型 | 多层感知器、高阶多项式网络 |
| 局部型 | （决策区域图像） | 核型 | 径向基函数、核判别 |
| 近邻型 | （决策区域图像） | 欧几里得范数 | K-近邻、学习向量量化器 |
| 规则形成型 | （决策区域图像） | 阈值逻辑 | 二元决策树、超球体 |

图 4.36
分类器分类法。

##### 表 4.15

症状评估：测试诊断的正确百分比。

| 分类方法 | 单纯性腰背痛 | 神经根痛 | 脊柱病理 | 异常疾病行为 | 平均值 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **临床医生：** | | | | | |
| 布里斯托尔神经外科医生 | 60 | 72 | 70 | 84 | 71 |
| 格拉斯哥骨科医生 | 80 | 80 | 68 | 76 | 76 |
| 布里斯托尔全科医生 | 60 | 60 | 72 | 80 | 68 |
| **CCAD** | 60 | 92 | 80 | 96 | 82 |
| **MLP** | | | | | |
| 最佳 50-20-2 | 52 | 92 | 88 | 100 | 83 |
| 平均 50-20-2 | 43 | 91 | 87 | 98 | 80 |
| 最佳 50-0-2 | 44 | 92 | 88 | 96 | 80 |
| 平均 50-0-2 | 41 | 89 | 84 | 96 | 77 |
| **径向基函数** | 60 | 88 | 80 | 96 | 81 |
| **最近类均值 (CCM) (欧几里得)** | | | | | |
| 50 个输入 | 56 | 92 | 88 | 96 | 63 |
| 86 个输入 | 68 | 88 | 84 | 96 | 84 |
| **最近类均值 (CCM) (标量积)** | | | | | |
| 50 个输入 (K=22) | 16 | 96 | 44 | 96 | 63 |
| 86 个输入 (K=4) | 92 | 84 | 60 | 84 | 80 |
| **K 近邻 (KNN) (欧几里得)** | | | | | |
| 50 个输入 (K=22) | 88 | 84 | 76 | 84 | 83 |
| 86 个输入 (K=4) | 92 | 80 | 84 | 80 | 84 |
| **K 近邻 (KNN) (标量积)** | | | | | |
| 50 个输入 (K=3) | 24 | 100 | 56 | 92 | 68 |
| 86 个输入 (K=6) | 100 | 84 | 56 | 84 | 81 |

##### 表 4.16

全面评估：测试诊断的正确百分比。

| 分类方法 | 单纯性腰背痛 | 神经根痛 | 脊柱病理 | 异常疾病行为 | 平均值 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **临床医生：** | | | | | |
| 布里斯托尔神经外科医生 | 96 | 92 | 60 | 80 | 82 |
| 格拉斯哥骨科医生 | 88 | 88 | 80 | 80 | 84 |
| 布里斯托尔全科医生 | 76 | 92 | 64 | 92 | 81 |
| **CCAD** | 100 | 92 | 80 | 88 | 90 |
| **MLP** | | | | | |
| 最佳 50-20-2 | 76 | 96 | 92 | 96 | 90 |
| 平均 50-20-2 | 63 | 90 | 87 | 95 | 83 |
| 最佳 50-0-2 | 76 | 92 | 88 | 96 | 88 |
| 平均 50-0-2 | 59 | 88 | 85 | 96 | 82 |
| **径向基函数** | 76 | 92 | 92 | 96 | 89 |
| **最近类均值 (CCM) (欧几里得)** | | | | | |
| 85 个输入 | 100 | 92 | 72 | 88 | 88 |
| 145 个输入 | 100 | 88 | 76 | 88 | 88 |
| **最近类均值 (CCM) (标量积)** | | | | | |
| 85 个输入 (K=22) | 12 | 92 | 48 | 100 | 63 |
| 145 个输入 (K=4) | 100 | 72 | 68 | 80 | 80 |
| **K 近邻 (KNN) (欧几里得)** | | | | | |
| 85 个输入 (K=19) | 100 | 84 | 80 | 80 | 86 |
| 145 个输入 (K=4) | 96 | 88 | 80 | 80 | 86 |
| **K 近邻 (KNN) (标量积)** | | | | | |
| 85 个输入 (K=19) | 48 | 96 | 52 | 92 | 68 |
| 145 个输入 (K=4) | 92 | 92 | 72 | 76 | 83 |

来自里约热内卢州各地区的调查样本。乙型肝炎的血清阳性率为36.6%。在研究收集的66个变量中，有7个变量反映了关于个体、居住环境和社会经济因素的信息，测试样本包含762名随机选择的个体。表4.17展示了多层感知机和逻辑回归模型的结果。

##### 表4.17
敏感性（真阳性）和特异性（真阴性）。

| 错误 | 模型 | |
| :--- | :--- | :--- |
| | 多层感知机 | 逻辑回归 |
| 敏感性 (%) | 70 | 52 |
| 特异性 (%) | 99 | 99 |

肺结核数据[186]涵盖了里约热内卢联邦大学医院（HUCFF）的136名患者。它包含23个变量，测试样本包含45名患者。使用多层感知机（MLP）和分类与回归树（CART）模型进行了比较。表4.18总结了测试数据中的结果。

##### 表4.18
敏感性和特异性。

| 错误 | 模型 | |
| :--- | :--- | :--- |
| | 多层感知机 | 分类与回归树 |
| 敏感性 (%) | 73 | 40 |
| 特异性 (%) | 67 | 70 |

Asparoukhov和Krzanowski [11]对使用医学二元数据的分类方法（包括神经网络）进行了总体比较。表4.19复制了他们的三个表格之一，以说明所使用的方法（他们还有一个类似的表格，针对变量数量较多（15-17个）和中等（10个）的情况）。
他们提出：

-   对于大样本，所有有效的分类器都是传统的（IBM - 独立二元模型行为，LDF - 线性判别函数，LLM - 二阶对数线性模型）。
-   对于小样本，大多数有效的分类器是非传统的（MLP - 多层感知机，LVQ - 学习向量量化神经网络，MIP - 混合整数规划）。

Arminger等人[9]在信用风险分析中比较了逻辑判别回归树和神经网络。因变量是信用是否已偿还。预测变量是性别、就业状况、婚姻状况以及是否拥有汽车和电话。测试数据的结果如表4.20所示。

##### 表4.19
留一法错误率（对于6个变量¹乘以10³）。

| 判别程序 | 数据集 | | | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | 心理学 | | 肺部 | | 血栓 | | 癫痫 | | 动脉瘤 | |
| | = | ≠ | = | ≠ | = | ≠ | = | ≠ | = | ≠ |
| **线性分类器** | | | | | | | | | | |
| IBM | 239 | 283 | 147 | 139 | 228 | 284 | 168 | 186 | 23 | 21 |
| LDF | 244 | 223 | 147 | 139 | 272 | 275 | 147 | 147 | 53 | 46 |
| LD | 229 | 266 | 147 | 167 | 302 | 343 | 193 | 186 | 28 | 25 |
| MIP | - | | | 139 | | 325 | | 101 | | 23 |
| **二次分类器** | | | | | | | | | | |
| Bahadur(2) | 219 | 201 | 152 | 139 | 243 | 343 | 197 | 155 | 23 | 21 |
| LLM (2) | 206 | 207 | 151 | 144 | 250 | 304 | 153 | 116 | 23 | 21 |
| QDF | 215 | 207 | - | - | 265 | 314 | 153 | 178 | - | - |
| **最近邻分类器** | | | | | | | | | | |
| kNN-Hills(L) | 273(2) | 266(1) | 187(1) | 185(1) | 265(1) | 294(1) | 153(2) | 217(1) | 363(1) | 306(1) |
| kNN-Hall(L) | 230(2) | 217(2) | 166(1) | 144(1) | 257(1) | 324(1) | 102(2) | 124(1) | 23(1) | 21(1) |
| **其他非参数分类器** | | | | | | | | | | |
| 核函数 | 247 | 234 | 166 | 144 | 243 | 363 | 143 | 124 | 23 | 21 |
| 傅里叶 | 271 | 223 | 166 | 154 | 316 | 373 | 177 | 147 | 23 | 21 |
| MLP(3) | | 207 | | 139 | | 284 | | 132 | | 25 |
| LVQ(c) | | 190(6) | | 146(6) | | 226(6) | | 109(6) | | 37(4) |

¹ = 先验概率。
≠ = 类别个体数除以设计集大小。
kNN-Hills(L) 和 kNN-Hall(L) = 程序阶数。
MLP(h) = 隐藏层神经元数量。
LVQ(c) = 每个类别的码本数量。

##### 表4.20
信用数据分类。

| | MLP | LR | CART |
| :--- | :--- | :--- | :--- |
| 良好信用 | 53 | 66 | 65 |
| 不良信用 | 70 | 68 | 66 |
| 总体 | 66 | 67 | 66 |

从贷款人的角度来看，MLP更有效。

Desai等人[58]在信用合作社环境中，使用来自三家信用合作社的数据（随机分成10个数据集），探讨了前馈网络、混合专家网络和线性判别分析在构建信用评分模型方面的能力。每个信用合作社的数据分别包含962、918和853个观测值。每个数据集的三分之一用作测试。通用模型（所有数据）和每个信用合作社的定制模型的结果分别在表4.21和表4.22中给出。

##### 表4.21
通用模型。

| 数据集 | 正确分类百分比 | | | | | | | |
|---|---|---|---|---|---|---|---|---|
| | mlp_g | | mmn_g | | lda_g | | lr_g | |
| | % 总体 | % 不良 | % 总体 | % 不良 | % 总体 | % 不良 | % 总体 | % 不良 |
| 1 | 79.97 | 28.29 | 80.12 | 28.95 | 79.80 | 27.63 | 80.30 | 33.55 |
| 2 | 82.96 | 35.06 | 81.80 | 38.31 | 80.60 | 31.82 | 81.40 | 35.06 |
| 3 | 81.04 | 36.44 | 79.20 | 47.46 | 82.40 | 37.29 | 82.70 | 40.68 |
| 4 | 82.88 | 33.80 | 83.33 | 38.03 | 83.49 | 40.85 | 83.49 | 44.37 |
| 5 | 79.21 | 32.88 | 78.59 | 43.15 | 80.60 | 37.67 | 80.01 | 39.04 |
| 6 | 81.04 | 53.69 | 80.73 | 35.57 | 80.58 | 38.93 | 81.35 | 42.95 |
| 7 | 80.73 | 44.30 | 79.82 | 44.97 | 80.73 | 36.24 | 82.57 | 41.61 |
| 8 | 78.89 | 50.00 | 79.82 | 41.96 | 80.58 | 32.88 | 81.35 | 39.73 |
| 9 | 81.92 | 43.87 | 80.43 | 32.90 | 81.04 | 30.97 | 81.35 | 33.55 |
| 10 | 79.51 | 62.50 | 80.73 | 32.64 | 81.35 | 33.33 | 82.42 | 40.28 |
| 平均值 | 80.75 | 42.08 | 80.46 | 38.39 | 81.12 | 34.76 | 81.70 | 39.08 |
| p值¹ | | | 0.191 | 0.197 | 0.98 | 0.035 | 0.83 | 0.19 |

¹ p值是用于将mlp_g结果与其他三种方法进行比较的单尾配对t检验。

结果表明，混合专家模型在分类不良信用风险方面表现更好。

West [218]研究了五种神经网络模型的信用评分准确性：多层感知机（MLP）、混合专家、径向基函数、学习向量量化和模糊自适应共振。使用两个真实数据集，通过10折交叉验证测试了神经网络信用评分模型。结果与线性判别分析、逻辑回归、k近邻、核密度估计和决策树进行了比较。

结果表明，前馈网络可能不是最准确的神经网络模型，混合专家和径向基函数都应考虑用于信用评分应用。逻辑回归是传统方法中最准确的。

表4.23总结了结果。

Markham和Ragsdale [140]提出了一种基于线性判别函数（标记为马氏距离度量 - MDM）和前馈网络组合的分类方法。数据集的特征如表4.24所示。将数据分割为验证集和测试集的过程重复了30次。结果如表4.25所示。

##### 表4.22
定制模型。

| 数据集 | 样本 | 正确分类百分比 | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | mlp_c | | lda_c | | lr_c | |
| | | % 总体 | % 不良 | % 总体 | % 不良 | % 总体 | % 不良 |
| *信用合作社 L:* | | | | | | | |
| 1 | 14.88 | 83.33 | 32.00 | 83.30 | 16.00 | 82.70 | 24.00 |
| 2 | 17.26 | 87.50 | 31.03 | 82.70 | 20.69 | 81.00 | 34.48 |
| 3 | 17.26 | 86.90 | 41.38 | 83.90 | 31.03 | 82.10 | 37.93 |
| 4 | 22.02 | 81.55 | 37.84 | 84.52 | 32.43 | 82.74 | 37.84 |
| 5 | 18.45 | 82.14 | 29.03 | 77.40 | 16.13 | 78.00 | 38.71 |
| 6 | 17.26 | 83.33 | 41.38 | 81.55 | 27.59 | 82.74 | 41.38 |
| 7 | 21.43 | 80.36 | 16.67 | 78.50 | 08.33 | 80.95 | 30.56 |
| 8 | 17.86 | 79.76 | 56.67 | 82.14 | 10.00 | 81.55 | 23.33 |
| 9 | 16.67 | 85.71 | 32.14 | 86.31 | 32.14 | 86.90 | 39.29 |
| 10 | 18.45 | 83.33 | 29.03 | 79.76 | 19.35 | 80.36 | 29.03 |
| *信用合作社 M:* | | | | | | | |
| 1 | 26.77 | 85.43 | 79.71 | 86.60 | 70.97 | 87.40 | 73.53 |
| 2 | 26.77 | 88.58 | 76.47 | 85.40 | 18.64 | 88.20 | 79.41 |
| 3 | 20.47 | 85.43 | 80.77 | 87.40 | 31.58 | 85.80 | 75.00 |
| 4 | 23.63 | 90.94 | 75.00 | 90.20 | 35.14 | 89.00 | 75.00 |
| 5 | 24.02 | 89.37 | 88.52 | 89.90 | 22.22 | 86.60 | 81.97 |
| 6 | 26.38 | 88.58 | 74.63 | 88.19 | 12.96 | 86.22 | 71.64 |
| 7 | 26.77 | 85.43 | 74.63 | 85.04 | 28.30 | 86.22 | 77.61 |
| 8 | 25.59 | 88.19 | 75.38 | 86.61 | 28.89 | 87.40 | 67.69 |
| 9 | 27.59 | 87.40 | 72.86 | 85.43 | 31.37 | 86.61 | 67.14 |
| 10 | 24.41 | 90.55 | 82.26 | 89.37 | 21.05 | 89.37 | 80.65 |
| *信用合作社 N:* | | | | | | | |
| 1 | 25.43 | 75.86 | 49.15 | 75.40 | 18.64 | 78.50 | 27.11 |
| 2 | 24.57 | 77.15 | 40.35 | ··· | 31.58 | 75.50 | 24.56 |
| 3 | 15.95 | 81.90 | 35.14 | 83.20 | 35.14 | 84.10 | 35.14 |
| 4 | 19.40 | 77.15 | 44.44 | 78.90 | 22.22 | 80.60 | 28.89 |
| 5 | 23.28 | 76.72 | 24.07 | 75.40 | 12.96 | 75.90 | 18.52 |
| 6 | 22.84 | 79.31 | 35.85 | 75.00 | 28.30 | 76.22 | 26.42 |
| 7 | 19.40 | 81.90 | 31.11 | 80.60 | 28.89 | 81.03 | 28.89 |
| 8 | 21.98 | 74.13 | 37.25 | 74.57 | 31.37 | 75.43 | 31.37 |
| 9 | 24.57 | 80.17 | 47.37 | 77.59 | 21.05 | 78.88 | 21.05 |
| 10 | 21.98 | 77.59 | 19.61 | 77.16 | 21.57 | 76.72 | 19.61 |
| 平均值 | | 83.19 | 49.72 | 82.35 | 38.49 | 82.67 | 44.93 |
| *p值*¹ | | | | 0.018 | 5.7E-7 | 0.109 | 0.0007 |

··· = 缺失值。
¹ *p*值是用于将mlp_c结果与其他两种方法进行比较的单尾配对*t*检验。

最后，关于分类模型比较的最新参考文献是Bose [25]。关于神经网络分类的进一步结果可参见Lippmann [127, 128, 129]、Ripley [176]和[140]。

##### 表 4.23
神经网络模型的信用评分错误率。

| 神经网络模型<sup>a</sup> | 德国信用数据<sup>b</sup> | | | 澳大利亚信用数据<sup>b</sup> | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | 良好信用 | 不良信用 | 总体 | 良好信用 | 不良信用 | 总体 |
| MOE | 0.1428 | 0.4775 | 0.2434 | 0.1457 | 0.1246 | 0.1332 |
| RBF | 0.1347 | 0.5299 | 0.2540 | 0.1315 | 0.1274 | 0.1286 |
| MLP | 0.1352 | 0.5753 | 0.2672 | 0.1540 | 0.1326 | 0.1416 |
| LVQ | 0.2493 | 0.4814 | 0.3163 | 0.1710 | 0.1713 | 0.1703 |
| FAR | 0.4039 | 0.4883 | 0.4277 | 0.2566 | 0.2388 | 0.2461 |
| 参数模型 | | | | | | |
| 线性判别 | 0.2771 | 0.2667 | 0.2740 | 0.0782 | 0.1906 | 0.1404 |
| 逻辑回归 | 0.1186 | 0.5133 | 0.2370 | 0.1107 | 0.1409 | 0.1275 |
| 非参数模型 | | | | | | |
| K近邻 | 0.2257 | 0.5533 | 0.3240 | 0.1531 | 0.1332 | 0.1420 |
| 核密度估计 | 0.1557 | 0.6300 | 0.3080 | 0.1857 | 0.1514 | 0.1666 |
| CART | 0.2063 | 0.5457 | 0.3044 | 0.1922 | 0.1201 | 0.1562 |

<sup>a</sup> 神经网络结果为10次重复实验的平均值。
<sup>b</sup> 报告的结果为10个独立留出样本的组错误率平均值。

##### 表 4.24
数据特征。

| 数据集 | 1 | 2 |
| :--- | :--- | :--- |
| 问题领域 | 石油质量评级 | 银行倒闭预测 |
| 组数 | 3 | 2 |
| 观测数 | 56 | 162 |
| 变量数 | 5 | 19 |

##### 表 4.25
三组石油质量和两组银行倒闭数据集上的分类方法比较。

| 样本 | 三组石油质量 | | | 两组银行倒闭 | | |
|---|---|---|---|---|---|---|
| | MDM | NN1 | NN2 | MDM | NN1 | NN2 |
| 1 | 22.22 | 18.52 | 3.70 | 10.00 | 3.75 | 2.50 |
| 2 | 14.81 | 18.52 | 11.11 | 17.50 | 10.00 | 7.50 |
| 3 | 11.11 | 11.11 | 0 | 20.00 | 11.25 | 7.50 |
| 4 | 11.11 | 0 | 0 | 15.00 | 10.00 | 5.00 |
| 5 | 18.52 | 22.22 | 14.81 | 11.25 | 6.25 | 3.75 |
| 6 | 3.70 | 0 | 0 | 11.25 | 5.00 | 1.25 |
| 7 | 14.81 | 0 | 0 | 12.50 | 8.75 | 5.00 |
| 8 | 29.63 | 22.22 | 11.11 | 13.75 | 7.50 | 3.75 |
| 9 | 7.41 | 0 | 0 | 12.50 | 6.25 | 5.00 |
| 10 | 18.52 | 7.41 | 0 | 12.50 | 7.50 | 2.50 |
| 11 | 3.70 | 0 | 0 | 17.50 | 8.75 | 6.25 |
| 12 | 18.52 | 11.11 | 0 | 20.00 | 11.25 | 7.50 |
| 13 | 7.41 | 0 | 0 | 15.00 | 6.25 | 3.75 |
| 14 | 7.41 | 0 | 0 | 13.75 | 5.00 | 5.00 |
| 15 | 11.11 | 0 | 0 | 16.25 | 6.25 | 2.50 |
| 16 | 7.41 | 0 | 0 | 18.75 | 10.00 | 6.25 |
| 17 | 18.52 | 7.41 | 3.70 | 25.00 | 13.75 | 8.75 |
| 18 | 11.11 | 3.70 | 0 | 13.75 | 10.00 | 6.25 |
| 19 | 3.70 | 0 | 0 | 16.25 | 8.75 | 5.00 |
| 20 | 14.81 | 7.41 | 0 | 13.75 | 6.25 | 3.75 |
| 21 | 11.11 | 0 | 0 | 15.00 | 7.50 | 3.75 |
| 22 | 14.81 | 3.70 | 0 | 13.75 | 6.25 | 2.50 |
| 23 | 25.93 | 18.52 | 11.11 | 15.00 | 8.75 | 5.00 |
| 24 | 22.22 | 11.11 | 11.11 | 20.00 | 10.00 | 6.25 |
| 25 | 18.52 | 7.41 | 0 | 15.00 | 11.25 | 5.00 |
| 26 | 14.81 | 7.41 | 0 | 17.50 | 8.75 | 5.00 |
| 27 | 7.41 | 0 | 0 | 18.75 | 8.75 | 7.50 |
| 28 | 14.81 | 3.70 | 3.70 | 16.25 | 5.00 | 2.50 |
| 29 | 0 | 0 | 0 | 15.00 | 6.25 | 3.75 |
| 30 | 14.81 | 7.41 | 3.70 | 16.25 | 7.50 | 5.00 |
| 平均值 | 13.33 | 6.42 | 2.47 | 15.63 | 8.08 | 4.83 |

### 4.4 使用Python的多元统计神经网络模型

在本节中，我们使用SOM进行聚类，并使用NeuPy库拟合数据。也可以使用其他库；例如，PyMVPA¹，即Python多元模式分析，参见Hanke等人[84]。

¹http://www.pymvpa.org/

#### 4.4.1 聚类

scikit-learn库提供了一个手写数字数据集，该数据集最初由美国国家标准与技术研究院（NIST）收集。每个数字由一个8x8像素的矩阵表示。使用SOM，我们可以在网络不学习数字含义的情况下组织整个数据集。程序4.1使用NeuPy库，特别是其SOFM命令（来自SOM算法的自组织特征映射实现）来组织这些数字。

**程序 4.1**
使用SOM对数字进行聚类。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import gridspec
from neupy import algorithms

print("Loading the dataset...")
from sklearn import datasets
dataset = datasets.load_digits()
digits = dataset.data

print("Training in a grid...")
sofm = algorithms.SOFM(
    n_inputs = 64,
    learning_radius = 2,
    features_grid = (10, 10),
    shuffle_data = True,
)
sofm.train(digits, epochs = 20)
clusters = sofm.predict(digits).argmax(axis = 1)

print("Gathering the clustered digits...")
plt.figure(figsize = (8, 8))
grid = gridspec.GridSpec(10, 10)
for position in range(100):
    if len(digits[clusters == position]) == 0:
        d = np.zeros(64)
    else:
        d = digits[clusters == position][0]
    plt.subplot(grid[position])
    plt.imshow(d.reshape((8,8)), cmap = 'Greys')
    plt.axis('off')
plt.show()
```

该程序分为三个部分：第6至9行加载数据集，第11至19行进行训练，第21至32行收集聚类后的数字。我们在第15行设置了一个10x10的网格进行训练。因此，我们在第23行设置的相同尺寸的网格中呈现100个数字。第13行的输入代表一个8x8像素矩阵中的图像。注意，向量`clusters`可能不包含所有数字的位置。在这种情况下，我们无法恢复该数字，因为没有与之关联的位置。因此，我们需要验证该位置是否在向量`clusters`中。第25行验证`clusters`中是否存在某个位置，如果不存在，则第26行插入空白。否则，第28行可以恢复`clusters`中该位置的数字。

**图 4.37**
20个周期后的数字聚类。

图4.37展示了程序4.1在20个周期后的输出。注意，第22<sup>个</sup>位置在聚类中未找到。因此，第26行用空白填充了第22<sup>个</sup>位置。

我们还使用了一个名为Fashion-MNIST的数据集，其名称源自著名的MNIST（修改后的美国国家标准与技术研究院）数据库。与手写数字不同，Fashion-MNIST包含60,000张用于训练的服装图像和10,000张用于测试的图像。每张图像都是28x28像素的灰度图。有关该数据集的更多细节，请参见Xiao等人[227]。目标是将每件衣物组织到一个聚类中。然而，我们不知道需要多少个聚类。程序4.2给出了一个解决方案，该程序可能需要几分钟时间从互联网加载数据集并进行训练。最后也是最短的步骤是将聚类后的衣物收集到一张图像中。我们没有使用整个数据集，而是在第9行只选择了600张图像。SOM算法接收一个784 = 28 × 28像素的向量作为输入，并将衣物组织到一个20 × 30的网格中。第17行确保衣物没有被排序。向量`cluster`的元素包含衣物在聚类中的位置。有些衣物可能没有被聚类。因此，我们在第28行用白色图像填充空白。除了更改周期数外，我们还可以取消第18行的注释（移除`#`符号）以查看训练过程的详细信息。

**程序 4.2**
使用SOM进行聚类。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import gridspec
from neupy import algorithms

print("Loading the dataset...")
from sklearn.datasets import fetch_openml
dataset = fetch_openml(name = "Fashion-MNIST")
clothes = dataset.data[:600]

print("Training in a grid...")
sofm = algorithms.SOFM(
    n_inputs = 784,
    learning_radius = 10,
    features_grid = (20, 30),
    reduce_radius_after = 10,
    shuffle_data = True,
#    verbose = True
)
sofm.train(clothes, epochs = 2)
clusters = sofm.predict(clothes).argmax(axis = 1)

print("Gathering the clustered clothes...")
plt.figure(figsize = (15, 10))
grid = gridspec.GridSpec(20, 30)
for position in range(600):
    if len(clothes[clusters == position]) == 0:
        clothing = np.zeros(784)
    else:
        clothing = clothes[clusters == position][0]
    plt.subplot(grid[position])
    plt.imshow(clothing.reshape((28,28)), cmap = 'Greys')
    plt.axis('off')
plt.show()
```

#### 4.4.2 数据拟合

与程序 3.2 类似，我们可以使用自组织映射（SOM）来拟合曲线 sin(x) + x。我们在程序 4.4 中列出了实现代码。第 7 行和第 8 行组织了点的坐标，供第 17 行使用这些点来训练网络。第 10 行绘制了函数图像，第 20 行在图 4.40 所示的图形上标记了来自 SOM 的点。

##### 程序 4.4
使用 SOM 近似 sin(x) + x。

```python
1 import numpy as np
2 import matplotlib.pyplot as plt
3 from neupy import algorithms
4
5 x = np.arange(0, 10, .1)
6 y = (np.sin(x)+x).ravel()
7 v=np.concatenate((x,y)).reshape(2,100)
8 v=np.transpose(v)
9
10 plt.scatter(x, y, c='gray', marker=".")
11
12 sofm = algorithms.SOFM(
13     n_inputs=2,
14     features_grid=(1, 100),
15     learning_radius=2,
16 )
17 sofm.train(v, epochs=20)
18
19 weights = sofm.weight.reshape((2, 1, 100))
20 plt.scatter(weights[0,:,:],weights[1,:,:], marker="D", color='black')
21
22 plt.xlim(0, 10)
23 plt.ylim(0, 10)
24
25 plt.show()
```

我们不使用函数，而是使用数据集作为输入，用 SOM 拟合其点。程序 4.5 中的命令 `db.make_moons` 提供了数据集。第 14 行展示了数据集中的 80 个点，第 15 行和第 16 行展示了网络找到的点。

##### 程序 4.5
使用 SOM 拟合点。

```python
1 import matplotlib.pyplot as plt
2 from sklearn import datasets as db
3 from neupy import algorithms
4
5 sample, targets = db.make_moons(n_samples=80, random_state=0)
6
7  sofm = algorithms.SOFM(
8      n_inputs=2,
9      features_grid=(1, 80),
10     learning_radius=2,
11 )
12 sofm.train(sample, epochs=100)
13
14 plt.scatter(sample[:,0], sample[:,1], marker="o",
15     color='#AAAAAA')
16 weights = sofm.weight.reshape((2, 1, 80))
17 plt.scatter(weights[0,:,:], weights[1,:,:], marker="D",
18     color='black')
19 plt.show()
```

图 4.41 展示了程序 4.5 的两种可能输出：一种是如图 4.41(a) 所示设置为 20 个 epoch，另一种是如图 4.41(b) 所示设置为 200 个 epoch。
请注意，通过比较图 4.40 和图 3.19，可以看出 SOM 的拟合效果并不理想。

## 5 回归神经网络模型

本章研究回归模型。一方面，本章介绍了参数模型：广义线性模型网络（GLIMN）、逻辑回归网络和回归网络。另一方面，也介绍了非参数回归和分类网络、概率神经网络、广义回归神经网络、广义可加模型网络、回归和分类树网络，以及投影寻踪和前馈网络。

### 5.1 广义线性模型网络（GLIMNs）

广义（迭代）线性模型（GLIM）涵盖了数据分析中最常用的许多统计方法（参见 Nelder 和 McCullagh [150]）。除了具有正态分布误差的线性模型外，广义线性模型还包括用于二元响应变量的 logit 和 probit 模型，以及用于计数数据的对数线性（泊松回归）模型。
广义线性模型由三个组成部分构成：

1.  一个随机分量，其形式为响应变量 $Y$，其分布来自指数族，该族包括：正态分布、泊松分布、二项分布、伽马分布、逆正态分布、负二项分布等。
2.  一个线性预测器
    $$\eta_i = \alpha_0 + \alpha_1 x_{i1} + \dots + \alpha_k x_{ik} \quad (5.1)$$
    $y_i$ 依赖于该预测器。$x'$ 是独立（协变量、预测变量）变量。
3.  一个连接函数 $L(\mu_i)$，它将期望 $\mu_i = E(Y_i)$ 与线性预测器 $\eta_i$ 联系起来
    $$L(\mu_i) = \eta_i. \quad (5.2)$$

指数族分布包括许多常见分布，其参数具有一些良好的统计性质（充分性、达到克拉美-罗下界）。该族的成员可以表示为一般形式

$$f(y, \theta, \phi) = \exp \frac{y\theta - b(\theta)}{\alpha(\phi) + c(y, \phi)} \quad (5.3)$$

表 5.1
广义线性模型：均值、方差和偏差函数。

| | $\eta$ | $\vee(\mu)$ | $D(\hat{\mu})$ |
|---|---|---|---|
| 正态 | $\mu$ | 1 | $(y - \hat{\mu})^2$ |
| 二项 | $\ln[\mu/(1 - \mu)]$ | $\mu(1 - \mu)$ | $2\Sigma \{[y \ln(y/\hat{\mu})] + (n - y) \ln[(n - y)/(n - \hat{\mu})]\}$ |
| 泊松 | $\log \mu$ | $\mu$ | $2\Sigma [y \ln(y/\hat{\mu}) - (y - \hat{\mu})]$ |
| 伽马 | $\mu^{-1}$ | $\mu^2$ | $2\Sigma [-\ln(y/\hat{\mu}) - (y - \hat{\mu})/\hat{\mu}]$ |

如果 $\phi$ 已知，则 $\theta$ 被称为*自然*或*典范*参数。当 $\alpha(\phi) = \phi$ 时，$\phi$ 被称为*离散*或*尺度*参数。可以证明
$$E(Y) = b'(\theta) = \mu \quad \text{且} \quad \text{Var}(Y) = \alpha(\phi)b''(\theta) = \alpha(\phi) \vee(\theta). \tag{5.4}$$
拟合模型可以被视为用一组拟合值 $\boldsymbol{\mu} = (\hat{\mu}_1, \dots, \hat{\mu}_n)$ 替换一组数据值 $\boldsymbol{y} = (y_i \dots y_n)$ 的方法，这些拟合值源自一个涉及（通常）相对较少参数的模型。最常用的差异度量之一是由似然比的对数构成的，称为偏差（D）。
表 5.1 给出了对于 $\boldsymbol{y}$ 的某些分布，在典范连接 $\theta = \eta$ 下的一些常用连接函数选择。
与 GLIM 模型等效的神经网络架构是一个感知器，以预测变量作为输入，一个输出。没有隐藏层，激活函数被选择为与连接函数（$L$）的逆函数一致。该网络如图 5.1 所示。
接下来，我们将讨论一些特定情况：逻辑回归和回归模型神经网络。

#### 5.1.1 逻辑回归网络

逻辑模型处理的是我们观察到一个二元响应变量 $y$ 和 $k$ 个协变量 $x$ 的情况。逻辑回归模型是一个广义线性模型，其中 $y_1 \dots y_n$ 服从二项分布，并使用 logit 连接函数。方程

##### 广义线性模型网络（GLIMNs）

![](img/7620273a47b00576c3cb6bfd66ff79ba_147_0.png)

**图 5.1**
GLIM 网络。

其形式为

$$p = P(Y = 1/x) = \frac{1}{1 + \exp(-\beta_0 - \sum_{i=1}^{k} \beta_i x_i)} = \Lambda \left( \beta_0 + \sum_{i=1}^{k} \beta_i x_i \right)$$ (5.5)

其中 $\Lambda$ 表示逻辑函数。该模型可以用给定协变量 $x$ 时观察到 1 的对数几率来表示：

$$\log tp = \log \frac{P}{1 - \beta} = \beta_0 + \sum_{i=1}^{k} \beta_i x_i.$$ (5.6)

线性逻辑回归模型的一个自然扩展是包含二次项和乘积交互项：

$$P = \Lambda \left( \beta_0 + \sum_{i=1}^{k} \beta_i x_i + \sum_{i=1}^{k} \gamma_i x_i^2 + \sum_{i<j} \delta_{ij} x_i x_j \right).$$ (5.7)

其他建模概率 $p$ 的方法包括广义加性模型（第 5.2.3 节）和前馈神经网络。

对于线性逻辑模型，方程 (5.6) 的神经网络架构如图 5.1 所示，其中 sigmoid 链接函数 $k$ 作为输出神经元的激活函数。

一个具有 $r$ 个神经元的隐藏层和 sigmoid 激活函数的前馈网络形式为：

$$P = \Lambda \left( w_0 + \sum_{j=1}^{r} w_j \Lambda \left( w_{0j} + \sum_{j=1}^{k} w_{ij} x_i \right) \right).$$ (5.8)

这种神经网络表示是前馈网络与逻辑回归进行分析比较的基础。对于没有隐藏层且使用 sigmoid 激活函数的神经网络，方程 (5.8) 简化为 (5.6)，这种网络在神经网络文献中被称为逻辑感知器。因此，将具有隐藏层的神经网络与线性逻辑回归进行比较是没有意义的。关于此及相关度量，以及这两种模型之间其他比较的讨论，请参见 Schwarzer 等人 [190] 和 Tu [211]。Ciampi 和 Zhang [44] 使用十个医疗数据集，尝试改进比较方法，并以逻辑回归为起点设计一个至少与逻辑模型一样好的神经网络。

扩展到多分类情况是通过考虑 $K > 1$ 个输出来实现的。图 5.2 的神经网络的特点是权重 $\beta_{ij} (j = 1, \dots, K)$ 到输出 $y_j$，通过以下方式获得：

$$p_j = \Lambda \quad \beta_{oj} + \sum_{i=1}^{k} \beta_{ij} x_i \quad .$$

从统计学角度看，该网络等同于定义为以下形式的多项式或多分类逻辑模型：

$$p_j = P(y_j = 1/\underset{\sim}{x}) = \frac{\Lambda(x, \beta_j)}{\sum_{j=1}^{k} \Lambda(x, \beta_j)}.$$

权重可以解释为回归系数，最大似然通过反向传播最大似然获得。

有大量文献，特别是在医学领域，对这两种模型（LR 和 ANN）进行了比较。这里，我们仅提供一些主要来自统计文献的有用参考。本节最后以两个应用结束，展示了 Schumacher 等人 [189] 中给出的模型等价性的一些数值方面。

感兴趣的应用和比较包括：个人信用风险评分 [9]、国家国际信用评分 [48]、用于离散选择的多分类逻辑模型 [32]、破产风险评分 [73, 124, 28] 以及一些医学应用 [83, 157, 152, 22]。

第一个例子来自 Finney [70]，数据包含 $N = 39$ 个二元响应，表示在以平均吸入速率 $R$ 吸入一定体积空气后，手指皮肤是否存在血管收缩（$y = 1$）或不存在（$y = 0$）。

表 5.2 展示了两个逻辑回归模型的常规分析结果。第一个模型仅考虑一个协变量 $x_1 = \log R$，即

$$P(y = 1/\underset{\sim}{x}) = \Lambda(\beta_0 + \beta_1 x_1).$$

第二个模型考虑使用第二个协变量，即

![](img/7620273a47b00576c3cb6bfd66ff79ba_149_0.png)

图 5.2
多分类逻辑网络。

$P(y|x) = \Lambda(\beta_0 + \beta_1 + \beta_2 x_2)$, (5.12)

其中 $x_1 = \log$ 和 $x_2 = \log V$。

在第一种情况下，结果显示吸入速率的对数对血管收缩概率的影响边缘显著。

一个等效于该模型的 ANN 将是一个具有两个输入神经元（$x_0 = 1, x_1 = \log R$）的前馈网络。使用学习率 $\eta = 0.001$ 进行最后几次迭代的 ML-BP，我们得到 $w_0 = -0.469$ 和 $w_1 = 1.335$，Kullback-Leibler 度量为 $E^* = 24.554$。

对于具有两个协变量的模型，结果显示两个协变量对血管收缩概率有显著影响。一个具有三个输入神经元（$x0 = 1, x1 = \log R, x2 = \log V$）的感知器，如果使用 ML-BP，应该给出相似的结果。这几乎实现了（$w_0 = 2.938, w_1 = 4.650, w_2 = 4.240$），尽管反向传播算法要求学习率从初始值 $\eta = 0.2$ 多次更改为 $\eta = 0.000001$，涉及大约 20,000 次迭代，以获得与负对数似然（$L = -14.632$）相当的 Kullback-Leibler 距离值 $E^* = 14.73$。

第二个例子是一项研究，旨在检查无创超声测量在区分良性和恶性乳腺肿瘤中的作用。收集了 $N = 458$ 名女性的超声测量值和特征（$x_1, \dots, x_p$）。

经核实，病例为 $325$ 例良性（$y = 0$）和 $133$ 例恶性（$y = 1$）肿瘤。使用逻辑模型的初步分析表明三个协变量显著，这一指示加上六个变量之间存在多重共线性问题，建议使用年龄、肿瘤中的动脉数量（AT）和对侧乳房中的动脉数量（AC）。结果如表 5.3 所示。

与 ANN 的比较如表 5.4 所示。

##### 表 5.2

血管收缩数据的逻辑回归分析结果。

| 变量 | 回归系数 | 标准误 | P 值 | 神经网络 |
| :--- | :--- | :--- | :--- | :--- |
| 截距 | -0.470 | 0.439 | - | -0.469 |
| Log R | 1.336 | 0.665 | 0.045 | 1.335 |
| | | (L = 24.543) | | (E = 24.554) |
| 截距 | -2.924 | 1.288 | - | -2.938 |
| Log R | -4.631 | 1.789 | 0.010 | -4.651 |
| Log V | 5.221 | 1.858 | 0.005 | 5.240 |
| | | (L = 14.632) | | (E = 14.73) |

##### 表 5.3

乳腺肿瘤数据的逻辑回归分析结果。

| 变量 | 系数 | 标准误 | P 值 | 神经网络权重 |
| :--- | :--- | :--- | :--- | :--- |
| 截距 | -8.178 | 0.924 | | w0 = -8.108 |
| 年龄 | 0.070 | 0.017 | 0.0001 | w1 = 0.069 |
| log AT+1 | 5.187 | 0.575 | 0.0001 | w2 = 5.162 |
| log AC+1 | -1.074 | 0.437 | 0.0014 | w3 = -1.081 |
| | | L=79.99 | | E=80.003 |

#### 5.1.2 回归网络

回归网络是具有恒等链接函数的 GLIM 模型。由于线性特性，引入隐藏层对模型架构没有影响，架构保持如图 5.1 所示。

一些作者比较了计量经济学模型和回归模型与通常具有一个隐藏层的前馈网络的预测性能。实际上，他们比较了线性模型与非线性模型，在这种情况下，是一种特殊的投影寻踪模型，以 sigmoid 作为平滑函数（见第 5.2.5 节）。对于方程组，可以通过考虑神经网络中的 k 个输出来获得扩展，如图 5.2 所示。同样，输出激活函数是恒等函数。

接下来，我们描述一些回归模型与神经网络的比较。

Gorr 等人 [80] 比较了线性回归、逐步多项式回归和一个具有三个隐藏单元的前馈神经网络，使用一个招生委员会用来预测学生平均绩点（GPA）的指数，作为专业学校入学资格的依据。招生决策要预测的因变量是过去两年所修所有课程的总 GPA。招生决策基于线性决策规则。

$LDR = math + chem + eng + zool + 10Tot + 2Res + 4PTran, \quad (5.13)$

其中是数学、化学、英语、动物学的成绩；以及总 GPA。其他变量是二元变量，表示居住地、先修课程部分学分的转移以及所有先修课程学分的转移。

尽管没有一种经验方法在统计上显著优于招生委员会指数，但对隐藏层权重和输出的分析

##### 表 5.4

基于逻辑回归、CART 和具有 $j$ 个隐藏单元的前馈神经网络（NN(J)）的乳腺肿瘤数据分类规则结果。

| 方法 | 灵敏度 (%) | 特异度 (%) | 正确分类百分比 |
| :--- | :---: | :---: | :---: |
| 逻辑回归 | 95.5 | 90.2 | 91.7 |
| CART | 97.9 | 89.5 | 91.9 |
| NN(1) | 95.5 | 92.0 | 93.0 |
| NN(2) | 97.0 | 92.0 | 93.4 |
| NN(3) | 96.2 | 92.3 | 93.4 |
| NN(4) | 94.7 | 93.5 | 93.9 |
| NN(6) | 97.7 | 94.8 | 95.6 |
| NN(8) | 97.7 | 95.4 | 96.1 |
| NN(10) | 98.5 | 98.5 | 98.5 |
| NN(15) | 99.2 | 98.2 | 98.5 |
| NN(20) | 99.2 | 99.1 | 99.1 |
| NN(40) | 99.2 | 99.7 | 99.6 |

单位在数据中识别出三种不同的模式。结果通过使用预测的四分位数展示了非常有趣的比较。

Church 和 Curram [41] 比较了通过神经网络和计量经济学模型（伦敦商学院、国家经济与社会研究所、英格兰银行和高盛方程）获得的个人支出预测。没有一个模型能够解释 1980 年代末和 1990 年代初支出增长的下降。这项神经网络应用的总结如下：

- 神经网络使用了与每个计量经济学模型完全相同的协变量和观测值。这些网络产生了与计量经济学模型相似的结果。
- 在所有模型中，神经网络使用了 10 个神经元和一个隐藏层。
- 因变量和协变量被重新缩放至 0.2 到 0.8 的区间内。
- 最后一个练习使用了一个神经网络，其输入来自所有模型的所有变量。这个网络能够解释增长的下降，但它是一个参数过多的网络。
- 除了预测比较外，还对每个变量进行了敏感性分析，因此网络使用数据的平均值进行测试，并改变每个变量以验证每个变化对因变量预测的影响程度。

Qi 和 Maddala [171] 给出了另一个使用神经网络和线性回归的计量经济学模型比较。他们将经济因素与股票市场联系起来，并在其背景下得出结论：神经网络模型可以在可预测性方面改进线性回归模型，但在盈利能力方面则不然。其他计量经济学应用请参见 Silva 等人 [192] 和 Tkacz [209]。

在医学领域，Laper 等人 [115] 比较了神经网络和线性回归在从九个被认为相关的围产期变量预测出生体重方面的表现。结果显示，九个变量中有七个，即胎龄、母亲体重指数 (BMI)、婴儿性别、母亲身高、吸烟状况、产次和孕次，与出生体重相关。他们发现神经网络的表现略优于线性回归，并且发现出生体重与另外两个变量（母亲年龄和社会阶层）之间没有显著关系。

Balkin 和 Lim [15] 给出了神经网络在拟合响应曲面中的应用。他们使用逆多项式的模拟结果表明，神经网络可以成为响应曲面方法学的有用模型。

### 5.2 非参数回归与分类网络

在此，我们将神经网络文献中发现的一些非参数统计方法与模型联系起来。初步概述可参见 Picton [166]。

#### 5.2.1 概率神经网络 (PNNs)

假设我们有 $C$ 个类别，并希望将一个向量 $x$ 分类到这些类别之一。贝叶斯分类器基于 $p(k/x) \propto \pi_k p_k(x)$，其中 $\pi_k$ 是观测值来自类别 $k$ 的先验概率，$p_k(x)$ 是 $x$ 在类别 $C = k$ 的观测值中被观察到的概率。

通常，概率 $\pi_k$ 和密度 $p(\cdot)$ 必须从数据中估计。一种强大的非参数技术来估计这些函数是基于核方法，并由 Parzen 提出（Ripley [177, p. 184]）。

核 $K$ 是一个有界且积分为一的函数。一个合适的例子是多元正态密度函数。我们使用 $K(x - y)$ 作为 $x$ 与 $y$ 接近程度的度量。组 $k$ 内 $x$ 的经验分布为每个样本赋予质量 $\frac{1}{m_k}$。密度 $p_k(x)$ 的局部估计可以通过对所有这些贡献求和得到，权重为 $K(x - x_2)$，即 Ripley [177, p. 182]。

$$\hat{p}_j(x) = \frac{1}{n_j} \sum_{i=1}^{n_j} K(x - x_i). \quad (5.14)$$

这是以每个类别中的每个样本为中心的核函数的平均值。然后，根据贝叶斯定理，我们有

$$\hat{p}(k/x) = \frac{\pi_k \hat{p}_k(x)}{\sum_{j=1}^C \pi_j \hat{p}_j(x)} = \frac{\frac{\pi_k}{n_k} \sum_{[i]=k} K(x - x_k)}{\sum_i \frac{\pi_{[i]}}{n_{[i]}} K(x - x_i)}. \quad (5.15)$$

当先验概率由 $n_k/n$ 估计时，(5.15) 简化为

$$p(k/x) = \frac{\sum_{[i]=k} K(x - x_i)}{\sum_i K(x - x_i)}. \quad (5.16)$$

这个估计被称为 Parzen 估计和概率神经网络 Patterson [161, p. 352]。

在具有高斯基函数的径向基函数网络中，假设正态分布是聚类分布的良好近似。Parzen 的核非参数方法通过核函数的和来近似模式空间中特定类别的密度函数，一个可能的核是高斯函数。正如我们所看到的，一个类别的概率密度函数由以下方程近似

$$p_k(x) = \frac{1}{2\pi^{n/2}\sigma^2} \frac{1}{n_K} \sum_{j=1}^{n_k} e^{-(x-x_{kj})^2/2\sigma^2}, \quad (5.17)$$

其中 $\sigma^2$ 需要确定。选择一个大的值会导致过度泛化，选择一个太小的值会导致过拟合。$\sigma$ 的值应该取决于类别中的模式数量。使用的一个函数是

$$\sigma = an_k^{-b} \quad a > 0, 0 < b < 1. \tag{5.18}$$

使用一个三层网络，类似于径向基函数网络 (RBFN) 网络，隐藏层中的每个单元以单个项为中心。输出层中的每个单元的权重为 1，并且具有线性输出函数，该层将来自隐藏层的所有对应于同一类别数据的输出相加。该输出表示输入数据属于该单元所代表类别的概率。关于数据属于哪个类别的最终决定仅仅是输出层中具有最大值的单元。如果值被归一化，它们将介于 0 和 1 之间。在某些网络中，包含一个额外的层，使其成为赢者通吃的决策；每个单元具有二进制输出。

图 5.3 显示了一个找到三类数据的网络。有两个输入变量，对于三类数据，A 类有四个样本，B 类有三个样本，C 类有两个样本；因此隐藏层中的神经元数量。

PNN 的优点是无需训练。隐藏单元中的权重值（即高斯函数的中心）就是值本身。如果数据量很大，可以进行一些聚类以减少隐藏层 $k$ 中所需的单元数量。

Specht [197] 提到了 PNN 在心电图分类中的应用，使用 46 维向量输入模式，使用 249 名患者的数据进行训练，63 名患者的数据进行测试。PNN 与其他网络的比较可以在 Kim 和 Chun [111] 中看到。

#### 5.2.2 广义回归神经网络 (GRNNs)

广义回归神经网络由 Specht [196] 命名，它在非参数统计文献中已被称为 Nadaraya-Watson 估计量。

GRNN 的思想是使用概率论中给定 $n$ 个输出 $y_1, \dots, y_n$ 和 $n$ 个输入向量 $\boldsymbol{x}_1, \dots, \boldsymbol{x}_n$ 的以下方程来近似一个函数，用于 $y$ 对 $\boldsymbol{x}$ 的回归

$$\bar{y}(\boldsymbol{x}) = E(y/\boldsymbol{x}) = \frac{\int y f(\boldsymbol{x}, y) dy}{\int f(\boldsymbol{x}, y) dy}, \tag{5.19}$$

其中 $f(\boldsymbol{x}, y)$ 是 $(\boldsymbol{x}, y)$ 的联合概率密度函数。

与 PNN 一样，我们通过高斯函数的和来近似条件密度函数。然后，$y$ 对 $\boldsymbol{x}$ 的回归由下式给出

$$\hat{y}(\hat{\boldsymbol{x}}) = \frac{\sum_{j=1}^n y_j e^{-d_j^2/2\sigma^2}}{\sum_{j=1}^n e^{-d_j^2/2\sigma^2}} \tag{5.20}$$

作为 Nadaraya-Watson 估计量的特定形式：

$$\hat{y}(x) = \frac{y_i K(x - x_i)}{K(x - x_i)}. \quad (5.21)$$

$d_j$ 的值是当前输入与训练集样本中第 $j$ 个输入之间的距离。径向 $\sigma$ 再次由下式给出

$$\sigma = an^{-b/n}. \quad (5.22)$$

GRNN 的架构类似于 PNN，不同之处在于输出层中的权重不是设置为 1，而是设置为训练集中输出 $y$ 的相应值。此外，必须计算高斯层输出的总和，以便最终输出可以除以该总和。图 5.4 显示了具有两个变量输入和一组 10 个数据点的单个输出的架构。

#### 5.2.3 广义加性模型网络

广义加性模型 (GAM) 将输出 $y$ 与向量输入 $x = (x_1, \dots, x_I)$ 联系起来，由下式给出

$$E(Y) = \mu, \quad (5.23)$$

$$h(\mu) = \eta = \sum_{i=0}^{I} f_i(x_i). \quad (5.24)$$

#### 5.2.4 回归与分类树网络

回归树是一种分箱与平均化的过程。该过程在Fox [75]和Fox [74]中针对$y$对$x$的样本回归进行了阐述，旨在对特定合理选择的区域内，$x$对应值的$y$值进行平均。一些示例如图5.6所示。

与回归树密切相关的是分类树，其中响应变量是分类变量而非定量变量。

回归和分类树模型可分别表示为：

$$Y = \alpha_1 I_1(x) + \dots + I_L(x), \quad (5.26)$$
$$logit(p) = \gamma_1 I_1(x) + \dots + I_L(x), \quad (5.27)$$

其中$I$是预测变量空间$L$个子集的特征函数，这些子集构成一个划分。

Ciampi和Lechevalier [43]给出了以下分类树。

树的叶子节点代表划分的集合。每个叶子节点通过一系列涉及分类器（输入）的二元问题到达；这些问题由每个节点处的数据确定。

这些树可以表示为神经网络。图5.8展示了图5.7中树的这种表示。

隐藏层的激活函数对负输入取值-1，对正输入取值1。连接第二隐藏层到输出层的权重由数据确定，并由对应树叶子节点的类别概率的logit给出。

**图5.6**
回归树$\hat{y}$。

(a) 应用于每千名婴儿死亡率与人均GDP（以美元计）之间关系的分箱估计器。使用了十个分箱。

(b) 实线表示由树隐含的、将职业声望与收入相关联的估计回归函数；虚线表示局部线性回归。

**图5.7**
决策树。

**图5.8**
分类树网络。

#### 5.2.5 投影寻踪与前馈网络

广义可加模型拟合

$y_i = \alpha + f_1(x_1) + \dots + f_I(x_I).$ (5.28)

投影寻踪回归（PPR）模型拟合

$y_i = \alpha + f_1(z_{i1}) + \dots + f_I(z_{iI}),$ (5.29)

其中$z_1$是$x$的线性组合

$z_{ij} = \alpha_{j1}x_{i1} + \alpha_{j2}x_{i2} + \dots + \alpha_{jp}x_{ip} = \alpha'_j x_i.$ (5.30)

因此，投影寻踪回归模型可以捕捉$x$之间的某些交互作用。该模型的拟合通过最小二乘法拟合$\alpha_1$获得，

**图5.9**
GAM网络。

然后，如同GAM拟合一样，从该模型的残差$R_1$中拟合$\hat{f}_1(\hat{\alpha}_1'x)$，估计$\hat{\alpha}_2$，然后拟合$\hat{f}_2(\hat{\alpha}_2x)$，依此类推。

该模型可以写为

$$y_k = f(x) = \alpha_k + \sum_{j=1}^I f_{ik}(\alpha_j + \alpha_j'x) \quad (5.31)$$

适用于多输出$y$。

方程(5.31)适用于前馈网络，例如，如果函数$f_j$是S形函数，并且我们考虑恒等输出。

显然，前馈神经网络是PPR的一个特例，它将平滑函数$f_j$取为逻辑斯蒂函数。反之，在PPR中，我们可以用逻辑斯蒂函数的和来近似每个平滑函数$f_i$。

前馈网络在使用少量隐藏神经元进行函数逼近时可能效果良好的另一个启发式原因是，第一阶段允许将$x$投影到一个维度低得多的$z$空间。

#### 5.2.6 示例

Ciampi和Lechevalier [43]分析了一个包含189名分娩妇女的真实数据集。输出变量为1表示母亲分娩了正常体重的婴儿，0表示母亲分娩了异常低体重（< 2500克）的婴儿。在怀孕期间观察了几个变量：两个连续变量（年龄（岁）和母亲末次月经前的体重）和六个二元变量。

他们应用了分类树网络、GAM网络以及两者的组合。图5.8给出了他们的分类网络。他们的GAM和组合网络分别如图5.9和图5.10所示。每个网络的误分类数分别为：GAM为50；分类树为48；网络组合为43。

**图5.10**
网络组合。

### 5.3 使用Python的回归神经网络模型

在本节中，我们有一个用于分类和交叉验证的概率神经网络模型，其基于的概念类似于第3.7.2节介绍的多层前馈网络。类似地，我们创建一个包含20个点的数据集，其中10个代表一种类型，另外10个代表另一种类型。我们使用每种类型的5个点来训练PNN，另外5个点来测试网络。因此，PNN尝试预测该点是类型1还是类型0。在我们的示例中，程序3.4预测了8个正确和3个错误。预测、类型和错误的向量如下。

```
Prediction:        [0 1 0 0 1 0 0 1 1 0]
Types:             [0 1 0 0 1 1 0 0 1 1]
Errors:            [0 0 0 0 0 1 0 1 0 1]
```

由于我们在第12行末尾设置了`shuffle=False`并使用相同的参数，生成的数据集与程序3.4中的数据集相同。要生成不同的数据集和输出，请设置`shuffle=True`。将程序5.1与程序3.4以及图5.11与图3.21进行比较。

##### 程序5.1
使用PNN进行分类和交叉验证。

```python
import numpy as np
from matplotlib import pyplot as plt
from matplotlib.colors import ListedColormap as cm
from sklearn import datasets, model_selection
from neupy.algorithms import PNN

sample, types = datasets.make_moons(noise=.5,
    n_samples=20, random_state=0)

sample_train, sample_test, types_train, types_test = model_selection.train_test_split(
    sample, types, test_size=10, shuffle=False)

pnn = PNN(std=0.1)
pnn.train(sample_train, types_train)
Z = pnn.predict(sample_test)

plt.scatter(sample_train[:, 0], sample_train[:, 1],
          marker='.', c=types_train,
          cmap=cm(['#050505', '#AAAAAA']))

plt.scatter(sample_test[:, 0], sample_test[:, 1],
          marker='x', c=types_test,
          cmap=cm(['#050505', '#AAAAAA']))

print("Prediction:\t", Z)
print("Types:\t\t", types_test)
S = np.logical_xor(Z, types_test, casting='same_kind')
S = S * 1
print("Errors:\t\t", S)

plt.scatter(sample_test[:, 0], sample_test[:, 1],
          marker='o', s=S * 200,
          color='#050505', facecolors='none')

plt.show()
```

程序5.1中的第32行在图5.11所示的图中用圆圈突出了错误。

程序5.2执行与程序5.1相同的功能，但它不使用PNN，而是使用GRNN。实际上，这些网络最适合回归问题。

##### 程序5.2
使用GRNN进行分类和交叉验证。

```python
import numpy as np
from matplotlib import pyplot as plt
from matplotlib.colors import ListedColormap as cm
from sklearn import datasets, model_selection
from neupy.algorithms import GRNN

sample, types = datasets.make_moons(noise=.5,
          n_samples=20, random_state=0)
```

#### 5.11 分类与使用PNN的交叉验证

```python
sample_train, sample_test, types_train, types_test = model_selection.train_test_split(
    sample, types, test_size=10, shuffle=False)

grnn = GRNN(std=0.1)
grnn.train(sample_train, types_train)
Z = grnn.predict(sample_test)

plt.scatter(sample_train[:, 0], sample_train[:, 1],
        marker='.', c=types_train,
        cmap=cm(['#050505', '#AAAAAA']))

plt.scatter(sample_test[:, 0], sample_test[:, 1],
        marker='x', c=types_test,
        cmap=cm(['#050505', '#AAAAAA']))

Z = (np.round(Z[:, 0]) > 0) * 1
print("Prediction:\t", Z)
print("Types:\t\t", types_test)
S = np.logical_xor(Z, types_test, casting='same_kind')
S = S * 1
print("Errors:\t\t", S)

plt.scatter(sample_test[:, 0], sample_test[:, 1],
        marker='o', s=S * 200,
        color='#050505', facecolors='none')

plt.show()
```

##### 程序5.3

使用GRNN近似 $\sin(x) + x$。

```python
import numpy as np
import matplotlib.pyplot as plt
from neupy.algorithms import GRNN

x = np.arange(0, 10, .005).reshape(-1, 1)
y = (np.sin(x) + x).ravel()

grnn = GRNN(std=0.1)
grnn.train(x, y)

test_x = np.arange(0, 10, 0.5).reshape(-1, 1)
test_y = grnn.predict(test_x)

plt.scatter(x, y, c='gray', marker=".")
plt.scatter(test_x, test_y, s=25, c='black', marker="D")

plt.xlim(0, 10)
plt.ylim(0, 10)

plt.show()
```

##### 图5.12

使用GRNN近似 $\sin(x) + x$。

程序5.3在图5.12中的输出远优于程序4.4在图4.40和程序3.2在图3.19中的输出。

# 第6章 生存分析与其他网络

使用神经网络研究进一步的数据分析统计方法：生存分析网络、时间序列预测网络和质量控制图网络。简要提及统计推断，即点估计方法、区间估计、统计检验和贝叶斯方法。

### 6.1 生存分析网络

如果 $T$ 是一个表示个体失效或死亡时间的非负随机变量，我们可以通过以下任意一种方式指定 $T$ 的分布：概率密度函数 $f(t)$、累积分布函数 $F(t)$、生存函数 $S(t)$、风险函数 $h(t)$ 或累积风险函数 $H(t)$。它们之间的关系为：

$$F(t) = \int_0^t f(u)du$$
$$f(t) = F'(t) = \frac{d}{dt}F(t)$$
$$S(t) = 1 - F(t)$$
$$h(t) = \frac{f(t)}{S(t)} = -\frac{d}{dt}[\ln S(t)]$$
$$H(t) = \int_0^t h(u)du$$
$$h(t) = H'(t)$$
$$S(t) = \exp[-H(t)].$$

生存数据的一个显著特征是不完全观测的出现。这一特征被称为*删失*，它可能由于时间限制或其他限制而产生，具体取决于研究。

删失有不同的类型。

- 右删失发生在事件在预定的研究期限前未被观察到，或某些竞争事件（例如，其他原因导致的死亡）导致对个体实验单位的随访中断时。
- 左删失发生在起始点位于实验单位开始观察之前的时间时（例如，在艾滋病患者生存研究中感染HIV病毒的时间）。
- 区间删失发生在事件的确切时间未知，但我们知道它落在区间 $I_i$ 内时（例如，当观测被分组时）。

目标是从观察到的生存和删失时间中估计上述函数。这可以通过假设 $T$ 的某种参数分布或使用非参数方法来完成。最大似然技术可以拟合生存分布的参数模型。生存函数的常用非参数估计量是Kaplan-Meier估计量。当要比较两组或更多组患者时，使用对数秩检验或Mantel-Hanszel检验。

Kalbfleish和Prentice [106] 描述了密度的一般类别和带有估计程序的非参数程序。

通常，我们有与生存时间 $T$ 相关的协变量。这种关系可以是线性的（$\beta'x$）或非线性的（$g(\gamma; x)$）。Louzada-Neto [131] 和 Louzada-Neto [132] 研究了将生存时间与协变量联系起来的一般模型类别。在这里，我们描述Louzada-Neto模型的三个最常见的特例。

第一类模型是*加速失效时间*（AFT）模型

$$\log T = -\beta'x + W, \tag{6.2}$$

其中 $W$ 是一个随机变量。然后取指数得到

$$T = \exp(-\beta'x) e^W \text{ 或 } T' = e^W = T \exp(\beta'x), \tag{6.3}$$

其中 $T'$ 具有不依赖于 $\beta$ 的风险函数 $h_0$。如果 $h_j(t)$ 是第 $j$ 个患者的风险函数，则有

$$h_j(t) = h_0(t \exp \beta'x) \exp \beta'x. \tag{6.4}$$

第二类是*比例优势*（PO）模型，其中回归是在生存对数优势上，对应于在固定时间 $t'_0$ 时死亡或未死亡作为二元响应的线性逻辑模型。

$$\log \frac{S_j(t)}{1 - S_j(t)} = \beta'x + \log \frac{S_0(t)}{1 - S_0(t)} \tag{6.5}$$

或

$$\frac{S_j(t)}{1 - S_j(t)} = \frac{S_0(t)}{1 - S_0(t)} \exp \beta'x. \tag{6.6}$$

第三类是*比例风险*或*Cox回归模型*（PH），由下式给出

$$\log h_j(t) = \beta'x + \log h_0(t), \tag{6.7}$$
$$h_j(t) = h_0(t) \exp \beta'x. \tag{6.8}$$

##### 图6.1

生存数据的回归模型类别 [131]。AF = 加速失效。PH/AF = 混合模型。EPH = 扩展PH。EAF = 扩展AF。EPH/EAF = 扩展混合。EH = 扩展风险。

Ciampi和Etezadi-Amoli [42] 将模型 (6.2) 和 (6.7) 扩展为混合模型。他们扩展了这两个模型，并增加了三个模型以形成更全面的模型 [133]。参见图6.1。

Ripley [179] 研究了七种神经网络在乳腺癌预后建模中的应用；她的模型基于模型 (6.2) 到 (6.5) 的替代实现，并允许删失。在这里，我们概述文献的重要结果。

加速失效时间（AFT）模型使用回归网络的架构实现，其中删失时间使用Xiang等人 [226] 中的某种缺失值方法进行估计。

对于Cox比例风险模型，Faraggi和Simon [66] 用神经网络的输出 $f(x_j, \theta)$ 替代线性函数 $\beta x_j$，即

$$L_c(\theta) = \prod_{i \in \dots} \frac{\exp \left( \sum_{h=1}^H \alpha_h / [1 + \exp(-w_h^t x_i)] \right)}{\sum_{j \in R_i} \exp \left( \sum_{h=1}^H \alpha_h / [1 + \exp(-w_h^t x_j)] \right)}$$ (6.9)

并通过牛顿-拉弗森法通过最大似然获得估计值。
相应的网络如图6.2所示。

作为一个例子，Faraggi和Simon [66] 考虑了与506名处于3期和4期的前列腺癌患者相关的数据。协变量是：分期、年龄、体重和治疗（0.2；1或5毫克己烯雌酚或安慰剂）。

结果在下面的表6.1、6.2和6.3中给出，针对以下模型：

- (a) 一阶PH模型（4个参数）；
- (b) 二阶（交互作用）PH模型（10个参数）；
- (c) 具有两个隐藏节点的神经网络模型（12个参数）；
- (d) 具有三个隐藏节点的神经网络模型（18个参数）。

##### 图6.2

生存数据的神经网络模型（单隐藏层神经网络）。

##### 表6.1

模型中包含因素的汇总统计。

| | 完整数据 | 训练集 | 验证集 |
|---|---|---|---|
| 样本量 | 475 | 238 | 237 |
| 3期 | 47.5% | 47.6% | 47.4% |
| 4期 | 52.5% | 52.4% | 52.6% |
| 中位年龄 | 73岁 | 73岁 | 73岁 |
| 中位体重 | 98-0 | 97-0 | 99-0 |
| 治疗：低剂量 | 49.9% | 48.3% | 51.5% |
| 治疗：高剂量 | 50.1% | 51.7% | 48.5% |
| 中位生存期 | 33个月 | 33个月 | 34个月 |
| 删失比例 | 28.8% | 29.8% | 27.7% |

比例优势和比例风险的实现也由Liestol等人 [126] 和Biganzoli等人 [18] 完成。

##### 表 6.2

一阶、二阶和神经网络比例风险模型的对数似然与 $c$ 统计量。

| 模型 | 参数数量 | 训练数据对数似然 | 训练数据 $c$ | 测试数据对数似然 | 测试数据 $c$ |
|---|---|---|---|---|---|
| 一阶 PH | 4 | -814.3 | 0.608 | -831.0 | 0.607 |
| 二阶 PH | 10 | -805.6 | 0.648 | -834.8 | 0.580 |
| 神经网络 $H = 2$ | 12 | -801.2 | 0.646 | -834.5 | 0.600 |
| 神经网络 $H = 3$ | 18 | -794.9 | 0.661 | -860.0 | 0.582 |

##### 表 6.3

使用 $2^4$ 析因设计对比估计的主效应和高阶交互作用，以及从不同模型获得的预测值。

| 效应 | PH 一阶 | PH 二阶 | 神经网络 $H = 2$ | 神经网络 $H = 3$ |
|---|---|---|---|---|
| 阶段 | 0.300 | 0.325 | 0.451 | 0.450 |
| $Rx^*$ | -0.130 | -0.248 | -0.198 | -0.260 |
| 年龄 | 0.323 | 0.315 | 0.219 | 0.278 |
| 体重 | -0.249 | -0.238 | -0.302 | -0.581 |
| 阶段 $\times$ $Rx$ | 0 | -0.256 | -0.404 | -0.655 |
| 阶段 $\times$ 年龄 | 0 | -0.213 | -0.330 | -0.415 |
| 阶段 $\times$ $Wt^*$ | 0 | -0.069 | -0.032 | -0.109 |
| $Rx$ $\times$ 年龄 | 0 | 0.293 | 0.513 | 0.484 |
| $Rx$ $\times$ $Wt$ | 0 | -0.195 | -0.025 | 0.051 |
| 阶段 $\times$ $Rx$ $\times$ 年龄 | 0 | 0 | 0.360 | 0.475 |
| 阶段 $\times$ $Rx$ $\times$ $Wt$ | 0 | 0 | 0.026 | 0.345 |
| 阶段 $\times$ 年龄 $\times$ $Wt$ | 0 | 0 | -0.024 | 0.271 |
| $Rx$ $\times$ 年龄 $\times$ $Wt$ | 0 | 0 | 0.006 | -0.363 |
| 阶段 $\times$ $Rx$ $\times$ 年龄 $\times$ $Wt$ | 0 | 0 | 0.028 | -0.128 |

* $Rx$ = 治疗，$Wt$ = 体重。

Liestol 等人 [126] 使用神经网络构建了协变量形式如下的 Cox 模型。

设 $T$ 为随机生存时间变量，$I_k$ 为区间 $t_{k-1} < t < t_k$，$k = 1, \dots, K$，其中 $0 < t_0 < t_1 < \dots < t_k < \infty$。

条件概率可以指定模型

$$P(T \in I_k / T > t_{k-1}, x) = \frac{1}{1 + \exp \left( -\beta_{0k} - \sum_{i=1}^{1} \beta_{ik} x_i \right)} \quad (6.10)$$

对于 $k = 1, \ldots, K$。

相应的神经网络是具有 $k$ 个输出的多项式逻辑网络，参见图 6.3。

![](img/7620273a47b00576c3cb6bfd66ff79ba_170_0.png)

**图 6.3**
对数几率生存网络。

第 $k^{\text{th}}$ 个输出神经元中的输出 $o_k$ 对应于在区间 $I_k$ 内死亡的条件概率。

个体 $n$ 的数据包括回归变量 $x^n$ 和向量 $(y_1^n, \ldots, y^n)$，其中 $y_k^n$ 是个体 $n$ 在 $I_k$ 中死亡的指示变量，$k_n \leq K$ 是 $n$ 被观察到的区间数。因此，$y_1^n, \ldots, y^n k_{n-1}$ 全为 0，如果 $n$ 在 $I_{kn}$ 中死亡，则 $y^n k_n = 1$，并且

$$o_k = f(x, w) = \Lambda \quad \beta_{0k} + \sum_{i=1}^{1} \beta_{ik} x_i \quad , \quad (6.11)$$

需要优化的函数为

$$E^*(w) = \sum_{h=1}^{N} \sum_{k=1}^{K_n} -\log (1 - |y_k^n - f(x^n, w)|) \quad (6.12)$$

其中 $w = (\beta_{01}, \ldots, \beta_{0k}, \beta_{11}, \ldots, \beta_{Ik})$，并且在比例风险假设下施加限制 $\beta_{1j} = \beta_2 = \beta_{3j} = \beta_{4j} = \ldots = \beta_j$。其他实现方式可参见 Biganzoli 等人 [18]。

![](img/7620273a47b00576c3cb6bfd66ff79ba_171_0.png)

**图 6.4**
非线性生存网络。显示输入节点和权重的两层前馈神经网络：输入节点（•），输出（和隐藏）节点（O），协变量 $Z_j$，连接权重 $w_{ij}$，输出值 $o_1^{(2)}$。

一个直接的推广是用回归变量的非线性替代线性，如图 6.4 所示添加一个隐藏层。

Liestol 等人 [126] 的一个例子使用了 205 名黑色素瘤患者的数据，其中 53 人死亡；包含了 8 个协变量。

研究了几个网络，似然的负值（解释为预测误差）在下面的表 6.4 中给出。

**表 6.4**
恶性黑色素瘤患者生存模型的交叉验证。

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 预测误差 | 172.6 | 170.7 | 168.6 | 181.3 | 167.0 | 168.0 | 170.2 |
| 变化 | | -1.9 | -4.0 | 8.7 | -5.6 | -4.6 | -2.4 |

第 1 列 = 线性模型。第 2 列 = 带有权重衰减的线性模型。第 3 列 = 带有非比例风险惩罚项的线性模型。第 4 列 = 具有比例风险的非线性模型。第 5 列 = 带有非比例风险惩罚项的非线性模型。第 6 列 = 在第一和第二区间以及第三和第四区间具有比例风险的非线性模型。第 7 列 = 具有非比例风险的非线性模型。

具有两个隐藏节点的非线性模型的主要结果是：

比例风险模型产生了较差的预测，当使用标准权重衰减时，两个隐藏节点模型的测试对数似然降低了 8.7（第 4 列），如果不使用权重衰减，降低得更多。

通过使用适度的非比例模型获得了测试对数似然的提高。在非比例模型的似然中添加惩罚项或假设前两个和最后两个时间区间具有比例性，以相似的量改善了测试对数似然（前一种情况（第 5 列）为 5.6，后一种情况（第 6 列）为 4.6）。除了权重衰减外，不对权重施加任何限制给出了略差的结果（第 7 列，改善 2.4）。

总之，对于这个小数据集，与简单线性模型相比，可以获得的改进是适度的。大部分增益可以通过在线性但非比例模型的似然中添加合适的惩罚项来获得。

Biganzoli 等人 [18] 的一个例子是在 Efron 的脑癌和头颈癌以及 Kalbfleish 和 Prentice 的肺癌研究数据集中应用神经网络，使用图 6.5 的网络架构。生存曲线拟合的结果见图 6.6 和 6.7。

另一个参考是 Bakker 等人 [12]，他们使用神经贝叶斯方法，利用马尔可夫链蒙特卡洛 (MCMC) 和指数激活函数拟合 Cox 生存模型。其他应用可见于 Lapuerta 等人 [116]、Ohno-Machado 等人 [155]、Mariani 等人 [139]、Biganzoli 等人 [19]、Groves 等人 [81]、Faraggi 等人 [67, 64]、Ohno-Machado [154]、Ripley 和 Ripley [178] 以及 Pereira 和 R. [165]。

### 6.2 时间序列预测

时间序列是按时间顺序观察的一组数据；尽管时间可以被空间、深度等替代。相邻的观测值是相关的，时间序列数据的研究包括对这种依赖性进行建模。

时间序列由一组观测值 $\{y(t), t \in T\}$ 表示，其中 $T$ 是一组索引（时间、空间等）。

$Y$ 和 $T$ 的性质可以是离散集或连续集。此外，$y$ 可以是单变量或多变量，$T$ 可以具有单维或多维元素。例如，$(Y, Z)_{(t,s)}$ 可以表示 2002 年美国每周 $t$ 和州 $s$ 的流感病例数 $Y$ 和脑膜炎病例数 $Z$。

时间序列研究有两个主要目标：第一，理解产生时间序列的潜在机制；第二，预测其未来值。感兴趣的问题是：

![](img/7620273a47b00576c3cb6bfd66ff79ba_173_0.png)

**图 6.5** 部分逻辑回归神经网络 (PLANN)。单元（节点）用圆圈表示，单元之间的连接用虚线表示。输入层有 $J$ 个用于时间 $a$ 和协变量的单元，外加一个单元 (0)。隐藏层有 $H$ 个单元，外加单元 (0)。单个输出单元 ($K = 1$) 计算条件失败概率 $x_1$，$x_2$ 是单元与隐藏和输出单元连接的权重 $w_a$，而 $w$ 分别是输入和隐藏单元之间以及隐藏和输出单元之间连接的权重。

- 描述数据中的行为。
- 发现数据中的周期性。
- 预测序列。
- 估计连接输入序列 $X$ 和生成系统输出序列 $Y$ 的传递函数 $v(t)$。例如，在线性情况下

$$Y(t) = \sum_{u=0}^{\infty} u(t)X(t - u). \quad (6.13)$$

- 给定 $v$ 和 $X$ 预测 $Y$。
- 通过模拟 $X$ 研究系统的行为。
- 通过改变 $X$ 来控制 $Y$。

#### 6.2.1 使用神经网络进行预测

最常用的架构是一个前馈网络，其输入是时间序列的 $p$ 个滞后值，输出为一个值。与第 5.1.2 节的回归模型类似，如果没有隐藏层且输出激活函数是恒等函数，则该网络等价于一个线性 $AR(p)$ 模型。如果有一个或多个隐藏层，且隐藏层神经元使用 sigmoid 激活函数，则神经网络表现为非线性自回归。

大多数时间序列神经网络应用的架构和实现都紧密遵循回归实现方式。在回归神经网络中，我们将协变量作为前馈网络的输入。而在这里，我们使用时间序列的滞后值作为输入。

Hill 等人 [88] 和 Zhang 等人 [229] 综述了人工神经网络在预测中的应用。这里我们将描述一些近期和非标准的应用。

Raposo [173] 分析的序列之一是著名的 Box-Jenkins 航空乘客数据，该数据基于 1949 年至 1960 年每月的国际乘客数量。该序列的模型成为具有趋势的季节性数据的标准基准模型：乘法季节性综合移动平均模型，也称为 $SARIMA(0, 1, 1)_{12}(0, 1, 1)$。

表 6.6 比较了 Box-Jenkins 模型和神经网络在 1958 年至 1960 年期间的平均绝对百分比误差（MAPE）结果。

##### 表 6.6
航空客运量预测。

| 年份 | MAPE % | | | |
|---|---|---|---|---|
| | (12:2:1) | (13:2:1) | (14:2:1) | SARIMA |
| 1958 | 7.63 | 6.44 | 5.00 | 7.75 |
| 1959 | 6.32 | 4.90 | 7.75 | 10.86 |
| 1960 | 7.39 | 7.93 | 11.91 | 15.55 |

(a:b:c) - 各层神经元数量：a - 输入层，b - 隐藏层，c - 输出层。

Faraway 和 Chatfield [68] 也使用神经网络分析了航空数据。

Park 等人 [159] 分析了另一个经典时间序列——年度太阳黑子数据。他们的结果在表 6.7 和 6.8 中给出，分别对应训练数据（88 个观测值）和预测期（12 个观测值）。他们在此使用了第 2.8 节描述的 PCA 方法。

Chakraborty 等人 [34] 提出了一种使用神经网络的多变量时间序列预测方法。他们使用了 1972 年 8 月至 1980 年 11 月期间布法罗（$x_t$）、明尼阿波利斯（$y_t$）和堪萨斯城（$z_t$）的月度面粉价格指数，这些数据此前曾被 Tiag 和 Tsay 使用自回归综合移动平均（ARIMA）(1, 1) 多变量模型分析过。他们使用了两类前馈网络：对每个序列进行单独建模，以及如图 6.8 和 6.9 所示的组合建模。

##### 表 6.7
网络结构与 AR(2) 模型的结果。

| 网络结构 | 均方误差 (MSE) | 平均绝对误差$^7$ (MAE) |
| :--- | :--- | :--- |
| 2:11:1 | 156.2792 | 9.8539 |
| 2:3:1 | 154.4879 | 9.4056 |
| 2:2:1* | 151.9368 | 9.2865 |
| 2:1:1 | 230.2508 | 12.2454 |
| 2:0:1** | 233.8252 | 12.1660 |
| AR(2) | 222.9554 | 11.8726 |

* = 提出的最优结构。
** = 无隐藏单元的网络。

##### 表 6.8
基于未训练数据的神经网络模型和 AR(2) 模型产生的预测误差摘要。

| 模型 | 均方误差 (MSE) | 平均绝对误差 (MAE) |
| :--- | :--- | :--- |
| 2:11:1 | 160.8409 | 9.2631 |
| 2:3:1 | 158.9064 | 9.1710 |
| 2:2:1* | 157.7880 | 9.1522 |
| 2:1:1 | 180.7608 | 11.0378 |
| 2:0:1 | 180.4559 | 12.1861 |
| AR(2) | 177.2645 | 11.5624 |

* = 由 PCA 方法选择的模型。

结果如表 6.9 和 6.10 所示。
在前面的例子中，使用真实序列方法的初步分析有助于设计神经网络的架构。时间序列模型与神经网络更明确的结合是：Tseng 等人 [210] 改进了 ARIMA

##### 表 6.9

分别建模与预测的均方误差（MSE）$\times 10^3$。

| 网络 | | 布法罗 MSE | 明尼阿波利斯 MSE | 堪萨斯城 MSE |
|---|---|---|---|---|
| 2-2-1 | 训练 | 3.398 | 3.174 | 3.526 |
| | 单滞后 | 4.441 | 4.169 | 4.318 |
| | 多滞后 | 4.483 | 5.003 | 5.909 |
| 4-4-1 | 训练 | 3.352 | 3.076 | 3.383 |
| | 单滞后 | 9.787 | 8.047 | 3.370 |
| | 多滞后 | 10.317 | 9.069 | 6.483 |
| 6-6-1 | 训练 | 2.774 | 2.835 | 1.633 |
| | 单滞后 | 12.102 | 9.655 | 8.872 |
| | 多滞后 | 17.646 | 14.909 | 13.776 |

##### 表 6.10

组合模型以及 Tiao 和 Tsay 建模与预测的均方误差（MSE）和变异系数（CV）$\times 10^3$。

| 模型 | | 布法罗 MSE | CV | 明尼阿波利斯 MSE | CV | 堪萨斯城 MSE | CV |
|---|---|---|---|---|---|---|---|
| 6-6-1 网络 | 训练 | 1.446 | 7.573 | 1.554 | 7.889 | 1.799 | 8.437 |
| | 单滞后 | 3.101 | 11.091 | 3.169 | 11.265 | 2.067 | 9.044 |
| | 多滞后 | 3.770 | 12.229 | 3.244 | 11.389 | 2.975 | 10.850 |
| 8-8-1 网络 | 训练 | 0.103 | 2.021 | 0.090 | 1.898 | 0.383 | 3.892 |
| | 单滞后 | 0.087 | 1.857 | 0.072 | 1.697 | 1.353 | 7.316 |
| | 多滞后 | 0.107 | 2.059 | 0.070 | 1.674 | 1.521 | 7.757 |
| Tiao/Tsay | 训练 | 2.549 | 10.054 | 5.097 | 14.285 | 8.645 | 18.493 |
| | 单滞后 | 2.373 | 9.701 | 4.168 | 12.917 | 7.497 | 17.222 |
| | 多滞后 | 72.346 | 53.564 | 137.534 | 74.204 | 233.413 | 96.096 |

使用前馈网络进行预测，该网络使用了序列的对数值、其预测值以及从序列的 ARIMA 拟合中获得的残差；Calôba 等人 [29] 在将序列从其低频和高频信号中分解后使用了神经网络；Cigizoglu [45] 使用从时间序列模型生成的数据来训练神经网络。周期项和滞后值被用于预测土耳其的河流流量。

Portugal [169] 对结构时间序列模型和神经网络进行了比较。Pino 等人 [167] 尝试使用神经网络预测非可逆时间序列，Donaldson 和 Kamstra [60] 则结合了预测。在 Terasvirta 等人 [205]、Kajitani 等人 [105] 和 Ghiassi 等人 [76] 的研究中，可以看到与时间序列模型的进一步比较以及对经典时间序列数据的应用。

使用神经网络及其扩展（称为随机神经网络）对非线性时间序列进行建模，可以在 Poli 和 Jones [168]、Stern [199]、Lai 和 Wong [114] 以及 Shamseldin 和 O'Connor [191] 的研究中看到。

Machado 等人 [135]、Lourenço [130] 和 Li 等人 [125] 提出了使用神经网络和模糊集组合进行预测的方法。

最后，Venkatachalam 和 Sohl [214] 展示了使用神经网络选择经典预测方法的尝试。有关使用网络进行自动建模，请参阅 Balkin 和 Ord [14]。

### 6.3 控制图网络

控制图用于识别生产过程中的变异。变异通常有两种原因：偶然原因和可查明原因。偶然原因，或自然原因，是所有过程固有的。可查明原因代表机器调整不当、操作错误以及原材料缺陷，最好将这些原因从过程中消除。

当观测数据以大小为 $n$ 的样本收集并计算均值 $\bar{X}_1, \bar{X}_2, \dots$ 时，会估计过程均值（$\mu$）和方差（$\sigma^2$）。假设样本均值相互独立，并且 $\bar{X}_i$ 服从分布 $N(\mu_j, \frac{\sigma^2}{n})$，$i = 1, 2, \dots$，并且需要维持条件 $\mu = \mu_0$。当样本分布发生变化（$\mu \neq \mu_0$）时，过程均值会发生偏移。控制图中的决策基于样本均值，当在第一个阶段 $N$ 满足以下条件时，会发出失控信号：

$$\delta_N = \frac{|\bar{X}_N - \mu_0|}{\sigma / \sqrt{n_0}} > c, \quad (6.19)$$

其中通常 $c = 3$，样本大小为 4 或 5。此程序用于检测过程均值的偏移。然而，扰动也可能导致过程变异性量的偏移或变化。可以使用类似的决策程序来处理来自过程的样本极差的行为，并将发出变异性失控的信号。类似地，$\sigma$ 的控制图通常基于

$|\bar{R} - \sigma_R| > 3$ (6.20)

或

$\bar{R} \pm 3A_m\bar{R}$, (6.21)

其中 $\bar{R}$ 是多个样本极差 $R$ 的平均极差，$A_n$ 是一个依赖于 $n$ 的常数，它将 $\sigma$ 与 $E(R)$ 和 $V(R)$ 联系起来。

已经提出了几种基于这些统计量和图表的信号，例如：连续三个以上的值超过均值 $2\sigma$；连续八个值高于均值等。这些规则将检测数据中的趋势、正弦波和其他模式。

这些规则也可以使用神经网络来实现，我们现在将描述其中一些是如何工作的。它们都使用模拟结果，并在错误决策百分比和 ARL（平均运行长度）方面与经典统计图进行比较，ARL 定义为在控制图发出失控信号之前从过程中观察到的预期样本数。

Prybutok 等人 [170] 使用了一个具有 5 个输入（样本大小）、一个具有 5 个神经元的单隐藏层和 1 个输出神经元的前馈网络。激活函数是 sigmoid；神经网络根据输出是否落在区间 (0, 0.5) 或 (0.5, 1) 内，将控制图分别分类为“受控”或“失控”。

比较了各种规则（参见 Prybutok 等人 [170]），例如 $C_4$=如果最近八个标准化样本均值中有八个在 0 到 -3 之间，或者如果最近八个中有八个在 0 到 3 之间，则发出信号。规则用 $C_i$ 表示，其组合用 $C_{ijkl}$ 表示。

对于 $|\mu - \mu_0|$ 取值 (0, 0.2, 0.4, 0.6, 0.8, 1, 2, 3) 的八种偏移，神经网络模型与无补充运行规则的标准休哈特 $\bar{X}$ 控制图的 ARL 比率列于表 6.11。Prybutok 等人 [170] 中提供了包含其他规则的进一步表格。

Smith [194] 通过考虑同时 X-bar 和 $R$ 图的单一模型，并研究位置和方差偏移，扩展了先前的工作。她应用了两组前馈网络。

第一组仅使用一个输出、sigmoid 激活函数、两个隐藏层、每个隐藏层 3 或 10 个神经元，并解释为：0 到 0.3（均值偏移），0.3 到 0.7（受控），0.7 到 1（方差偏移）。

##### 表 6.11

平均运行长度比率：神经网络模型 $Cn_{ij}$ 与无运行规则的休哈特控制图（$C_1$）。

| 控制图 | 偏移（$\mu$） | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | 0.0 | 0.2 | 0.4 | 0.6 | 0.8 | 1.0 | 2.0 | 3.0 |
| $ARL^*$ | 370.40 | 308.43 | 200.08 | 119.67 | 71.55 | 43.89 | 6.30 | 2.00 |
| $C_1$ | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| $Cn_{54}$ | 0.13 | 0.14 | 0.16 | 0.18 | 0.21 | 0.24 | 0.27 | 0.19 |
| $Cn_{55}$ | 0.25 | 0.27 | 0.30 | 0.33 | 0.38 | 0.38 | 0.46 | 0.32 |
| $Cn_{56}$ | 0.47 | 0.55 | 0.60 | 0.67 | 0.68 | 0.72 | 0.71 | 0.44 |
| $Cn_{57}$ | 0.95 | 0.99 | 1.31 | 1.41 | 1.48 | 1.44 | 1.19 | 0.68 |
| $Cn_{62}$ | 0.18 | 0.19 | 0.22 | 0.25 | 0.30 | 0.32 | 0.43 | 0.34 |
| $Cn_{63}$ | 0.24 | 0.26 | 0.29 | 0.32 | 0.37 | 0.43 | 0.50 | 0.36 |
| $Cn_{64}$ | 0.33 | 0.34 | 0.36 | 0.39 | 0.44 | 0.48 | 0.55 | 0.43 |
| $Cn_{65}$ | 0.42 | 0.40 | 0.44 | 0.48 | 0.53 | 0.56 | 0.67 | 0.53 |
| $Cn_{66}$ | 0.56 | 0.53 | 0.57 | 0.60 | 0.63 | 0.69 | 0.76 | 0.56 |
| $Cn_{67}$ | 0.78 | 0.71 | 0.72 | 0.78 | 0.82 | 0.79 | 0.90 | 0.63 |
| $Cn_{68}$ | 1.15 | 1.02 | 0.94 | 1.01 | 1.02 | 1.08 | 1.04 | 0.75 |
| $Cn_{71}$ | 0.25 | 0.26 | 0.27 | 0.33 | 0.33 | 0.38 | 0.44 | 0.07 |
| $Cn_{72}$ | 0.49 | 0.52 | 0.52 | 0.60 | 0.61 | 0.63 | 0.70 | 0.42 |
| $Cn_{73}$ | 0.88 | 0.92 | 0.96 | 1.01 | 1.02 | 1.09 | 0.98 | 0.63 |
| $Cn_{74}$ | 1.56 | 1.61 | 1.71 | 1.72 | 1.69 | 1.56 | 1.47 | 0.90 |

$ARL = ARL_{C_1}(\mu)$ 为休哈特控制图的值。

##### 表 6.12

控制图和神经网络的错误决策。

| 训练/测试集 | 输入 | 隐藏层大小 | 神经网络错误百分比 | 休哈特控制错误百分比 |
| --- | --- | --- | --- | --- |
| A | 全部 | 3 | 16.8 | 27.5 |
| A | 全部 | 10 | 11.7 | 27.5 |
| A | 统计量 | 3 | 28.5 | 27.5 |
| B | 全部 | 3 | 0.8 | 0.5 |
| B | 全部 | 10 | 0.5 | 0.5 |
| B | 统计量 | 3 | 0.0（无） | 0.5 |

输出用于对模式进行分类，代码为：平坦 (0, 0)、正弦波 (1, 1)、趋势 (0, 1) 和双峰 (1, 0)。输出在 (0, 0.4] 被视为 0，在 (0.6, 1) 被视为 1。表 6.13 给出了 Smith [194] 获得的一些结果。

Hwarng [93] 提出了一种在存在自相关的情况下监控过程偏移的神经网络方法。对 AR (1)（一阶自回归）过程的研究表明，基于神经网络的监控

##### 表 6.13
期望输出向量。

| 模式 | 期望输出向量 | 备注 |
| :--- | :--- | :--- |
| 上升趋势 | [1,0,0,0,0] | – |
| 下降趋势 | [-1,0,0,0,0] | – |
| 系统性变异 (I) | [0,1,0,0,0] | 第一个观测值高于受控均值 |
| 系统性变异 (II) | [0,-1,0,0,0] | 第一个观测值低于受控均值 |
| 周期 (I) | [0,0,1,0,0] | 正弦波 |
| 周期 (II) | [0,0,-1,0,0] | 余弦波 |
| 混合 (I) | [0,0,0,1,0] | 第一个分布的均值大于受控均值 |
| 混合 (II) | [0,0,0,-1,0] | 第一个分布的均值小于受控均值 |
| 向上偏移 | [0,0,0,0,1] | – |
| 向下偏移 | [0,0,0,0,-1] | – |

在所研究的案例中，该方案优于其他五种控制图。他使用了一个具有 50 · 30 · 1（输入-隐藏-输出）神经元结构的前馈网络。

Cheng [37] 给出了一个使用神经网络的更复杂的模式识别过程控制图。通过仿真比较了前馈网络和专家混合模型的性能。该多层网络有 16 个输入（原始观测值），隐藏层有 12 个神经元，以及 5 个输出，用于识别表 6.14 中给出的模式。使用了双曲激活函数。

专家混合模型由三个专家组成（选择基于实验），使用与前馈网络相同的输入。每个专家具有与前馈网络相同的结构。门控网络的输出层有 3 个神经元元素，隐藏层有 4 个神经元。

结果似乎表明，专家混合模型在正确识别模式方面表现更好。

### 6.4 一些统计推断结果

在本节中，我们描述一些为使用神经网络而开发的推断程序。我们特别概述了关于点估计（贝叶斯、似然、稳健）、区间估计（参数化、自助法）和显著性检验（F 检验和非线性检验）的一些结果。
关于此处概述的预测区间的更详细说明，另见 Hwang 和 Ding [92]。

##### 表 6.14
模式识别网络。

| 输入点数 | 噪声 σ | 300 次中正确数 | 300 次中遗漏数（平坦） | 300 次中遗漏数（斜坡） | 300 次中遗漏数（正弦波） | 300 次中遗漏数（双峰） |
|---|---|---|---|---|---|---|
| 5 | 0.1 | 288 | 0 | 0 | 10 | 2 |
| 5 | 0.2 | 226 | 39 | 15 | 10 | 10 |
| 5 | 0.3 | 208 | 32 | 39 | 18 | 3 |
| 10 | 0.1 | 292 | 0 | 0 | 5 | 3 |
| 10 | 0.2 | 268 | 3 | 7 | 16 | 6 |
| 10 | 0.3 | 246 | 9 | 17 | 23 | 5 |
| 20 | 0.1 | 297 | 0 | 0 | 0 | 3 |
| 20 | 0.2 | 293 | 0 | 0 | 0 | 7 |
| 20 | 0.3 | 280 | 6 | 1 | 1 | 12 |
| 所有网络平均 | 88.8% | 3.3% | 2.9% | 3.1% | 1.9% |

#### 6.4.1 估计方法

拟合神经网络的标准方法是*反向传播*，这是一种最小化平方和的梯度下降算法。这里我们概述一些其他替代估计方法的细节。
由于最常用的激活函数是 Sigmoid 函数，我们提供一些进一步的结果。首先考虑最大似然估计；我们遵循 Schumacher 等人 [189] 和 Faraggi 与 Simon [65] 的方法。
逻辑（Sigmoid）激活函数将输出 y 与输入 x 关联起来，假设

$P_x(Y = 1/x) = \wedge \omega_0 + \sum_{i=1}^{I} \omega_i x_{ji} = p(x, \omega)$, (6.22)
其中 $\wedge(u) = 1/(1 + e^u)$ 是 Sigmoid 或逻辑函数。
如第 5.1 节所述，作为非线性回归模型的此激活函数是广义线性模型的一个特例，即

$E(Y/x) = p(x, \omega)$, $V(Y/x) = p(x, \omega)(1 - p(x, \omega))$。 (6.23)
权重 ω 的最大似然估计量由对数似然函数获得

$L(\omega) = \sum_{j=1}^{n} [y_j \log p(x_i, \omega) + (1 - y_j) \log(1 - p(x_j \omega))]$, (6.24)
其中 $(x_j, y_j)$ 是模式 j 的观测值。

最大化 $L(\omega)$ 等价于最小化 Kulback-Leiber 散度

$$\sum_{j=1}^{n} \left[ y_j \log \frac{y_j}{p(x_j \omega)} + (1 - y_j) \log \frac{1 - y_j}{1 - p(x_j, \omega)} \right]. \quad (6.25)$$

它可以写成

$$\sum_{j=1}^{n} -\log (1 - |y_j - p(x, \omega)|), \quad (6.26),$$

这使得 $y$ 和 $p(y, \omega)$ 之间距离的解释更加清晰。此时，为了比较，我们回顾一下反向传播最小二乘估计方法（或学习规则）中使用的准则函数

$$\sum_{j=1}^{n} (y_j - p(x_j, \omega))^2. \quad (6.27)$$

由于最大似然准则与 Kulback-Leiber 的关系，基于方程 (6.25) 的估计被称为最大似然反向传播。在神经网络术语中，它也被称为相对熵或交叉熵方法。

#### 6.4.2 贝叶斯方法

神经网络的贝叶斯方法主要依赖于 MCMC（马尔可夫链蒙特卡洛）。这里，我们遵循 Lee [122] 并回顾用于神经网络的先验分布。所有方法都从输出 $y$ 的相同基本模型开始

$$y_i = \beta_0 + \sum_{j=1}^{k} \beta_j \frac{1}{1 + \exp(-\omega_{j0} - \sum_{h=1}^{p} \omega_{jh} x_{ih})} + \epsilon_i, \quad (6.28)$$
$$\epsilon_i \sim N(0, \sigma^2). \quad (6.29)$$

贝叶斯模型为：

- **Insua 和 Müller (1998)**
  模型的有向无环图（DAG）见图 6.10。
  参数和超参数的分布为：

$$y_i \sim N\left(\sum_{j=0}^m \beta_j \wedge (\omega_j' x_i), \sigma^2\right), \quad i=1, \ldots, N$$
$$\beta_j \sim N(\mu_\beta, \sigma_\beta^2), \quad j=0, \ldots, m$$
$$\omega_j - \omega \gamma_j \sim N_p(\mu_\gamma, \mathbf{S}_\gamma), \quad j=1, \ldots, m$$
$$\mu_\beta \sim N(a_\beta, A_\beta)$$
$$\mu_\gamma \sim N_p(a_\gamma, \mathbf{A}_\gamma)$$
$$\sigma_\beta^2 \sim \Gamma^{-1}\left(\frac{c_\beta}{2}, \frac{C_\beta}{2}\right)$$
$$\mathbf{S}_\gamma \sim \text{Wish}^{-1}\left(c_\gamma, (c_\gamma \mathbf{C}_\gamma)^{-1}\right)$$
$$\sigma^2 \sim \Gamma^{-1}\left(\frac{s}{2}, \frac{S}{2}\right).$$

有一些固定的超参数需要指定。Insua 和 Müller [97] 将其中许多指定为与数据相同的尺度。由于某些拟合算法在数据重新缩放后（或有时仅在重新缩放后）效果更好，使得 $|x_{ih}|, |y_i| \leq 1$，因此起始超参数的一种选择是：$a_\beta = 0, A_\beta = 1, a_\gamma = \mathbf{0}, \mathbf{A}_\gamma = \mathbf{I}_p, c_\beta = 1, C_\beta = 1, c_\gamma = p + 1, \mathbf{C}_\gamma = \frac{1}{p+1} \mathbf{I}_p, s = 1, S = \frac{1}{10}$。

- **Neal 模型 (1996)**
  Neal 的四阶段模型包含的参数比前一个模型更多。模型的 DAG 图见图 6.11。

  每个原始参数（$\beta$ 和 $\gamma$）被视为均值为零且具有各自标准差的单变量正态分布。这些标准差是两个超参数的乘积，一个用于图中链接的起始节点，一个用于目标节点。

关于此模型有两点需要提及。首先，Neal [149] 使用双曲正切激活函数而不是逻辑函数。这些在神经网络方面本质上是等效的，主要区别在于它们的范围是从 -1 到 1，而不是 0 到 1。第二点是 Neal 还讨论了对参数使用 $t$ 分布而不是正态分布。

- **MacKay 模型 (1992)**
  MacKay 从使用非正常先验的想法开始，但知道后验会是非正常的，他使用数据将超参数固定为单个值。在他的模型下，参数和超参数的分布为：

$$y_i \sim N \left( \sum_{j=0}^{m} \beta_j \wedge (\omega_j' x_i)(\gamma_j' x_i), \frac{1}{\nu} \right), \quad i = 1, \ldots, N \qquad (6.38)$$

$$\beta_j \sim N \left( 0, \frac{1}{\alpha_1} \right), \quad j = 0, \ldots, m \qquad (6.39)$$

$$\omega_j h \sim N_p \left( 0, \frac{1}{\alpha_2} \right), \quad j = 1, \ldots, m \quad h = 1, \ldots, p \qquad (6.40)$$

$$\omega_j 0 \sim N_p \left( 0, \frac{1}{\alpha_3} \right), \quad j = 1, \ldots, m \qquad (6.41)$$

$$\alpha_k \propto 1, \quad k = 1, 2, 3 \qquad (6.42)$$

$$\nu \propto 1. \qquad (6.43)$$

Mackay [136] 利用数据找到超参数 $\alpha$ 和 $\nu$ 的后验众数，然后将其固定在众数处。

所综述的三个模型都相当复杂，并使用MCMC进行拟合。

##### Lee模型（1998）

响应变量 $y$ 的模型为
$$y_i = \beta_0 + \sum_{j=1}^k \beta_j \frac{1}{1 + \exp(-\gamma_{j0} - \sum_{h=1}^p \omega_{jh} x_{ih})} + \epsilon_i, \quad (6.44)$$
$$\epsilon_i \overset{iid}{\sim} N(0, \sigma^2).$$
Lee [118] 没有指定一个合适的先验，而是使用了非信息性不正常先验
$$\pi(\beta, \omega, \sigma^2) = (2\pi)^{-d/2} \frac{1}{\sigma^2}, \quad (6.45)$$
其中 $d$ 是模型的维度（参数个数）。这个先验与线性回归的标准非信息性先验成比例。该模型也使用MCMC进行拟合。

本小节以一些关于感兴趣的估计问题的参考文献结束。Belue和Bauer [16] 给出了一些实验设计程序，以实现对神经网络参数估计的更高精度。Copobianco [49] 概述了神经网络的稳健估计框架。Aitkin和Foxall [6] 将前馈神经网络重新表述为一个潜变量模型，并构建了似然函数，该函数使用有限混合和EM（期望最大化）算法进行最大化。

#### 6.4.3 区间估计

前馈神经网络的区间估计本质上使用了非线性回归模型和岭回归（正则化）的最小二乘标准结果。这里我们总结Chryssolouriz等人 [40] 和De Veaux等人 [55] 的结果。

本质上，他们使用了非线性回归最小二乘法的标准结果
$$S(\omega) = \sum (y_i - f(X, \omega))^2 \quad (6.46)$$
或者当使用权重衰减时的正则化
$$S(\omega) = \sum (y_i - f(X, \omega))^2 + k \alpha \sum \omega_i^2. \quad (6.47)$$

相应的预测区间由 $t$ 分布得到

$$t_{n-p}s\sqrt{1+g'_0(JJ)^{-1}g_0} \quad (6.48)$$
$$t_{n-p^*}s^*\sqrt{1+g'_0(J'J+kI)^{-1}(J'J+kI)^{-1}g_0} \quad (6.49)$$

其中 $s = (\text{残差平方和})/(n-p) = RSS/(n-p)$，$p$ 是参数个数，$J$ 是一个矩阵，其元素为 $\partial f(\omega, x_i)/\partial\omega_j$，$g_0$ 是一个向量，其元素为 $\partial f(x_0\omega)/\partial\omega_j$，并且

$$k = y - f(X\omega^*) + J\omega^*, \quad (6.50)$$
$$s^* = RSS/(n - tr(2H - H^2)) \quad (6.51)$$
$$H = J(J'J + \alpha I)^{-1}J \quad (6.52)$$
$$p^* = tr(2H - H^2), \quad (6.53)$$

其中 $H = J(J'J + \alpha I)^{-1}J'$，$\omega^*$ 是真实参数值。

作者给出了一个应用，De Veaux等人 [55] 也展示了一些模拟结果。

Tibshirani [207] 比较了七种估计神经网络预测区间的方法：(1) delta法；(2) 使用忽略信息矩阵二阶导数的近似来近似delta；(3) 正则化估计量；(4) 和 (5) 近似三明治估计量；(6) 和 (7) 自助法估计量。

在这些示例和模拟中，Tibshirani发现自助法提供了对预测值标准误差最准确的估计。非模拟方法（delta、正则化、三明治估计量）忽略了由于随机选择初始值而产生的变异性。

#### 6.4.4 统计检验

这里介绍了两种使用神经网络的统计检验。

Adams [3] 使用以下程序来检验关于神经网络参数（权重）的假设。该检验可用于检验输入和输出变量之间的非线性关系。为了实施该检验，首先需要计算网络的自由度。

如果 $n$ 是观测数，$p$ 是估计的参数个数，则自由度（df）计算为

$$df = n - p. \quad (6.54)$$

对于一个具有 $m$ 个隐藏层的多层前馈网络，输入层指定为0，输出层指定为 $m+1$。对于 $L_{m+1}$ 个输出和隐藏层中的 $L_m$ 个神经元，我们有

$$df = n - p + (L_{m+1} - 1)(L_n + 1). \quad (6.55)$$

参数个数为

$$P = \sum_{i=1}^{m+1} (L_{i-1}L_1 + L_i).$$

对于一个4:6:2的网络，即4个输入、6个隐藏神经元和2个输出，每个输出的自由度为

$$df = n - 44 + (2 - 1)(6 + 1) = n - 37.$$

对于一个通过最小二乘训练的前馈网络，我们可以构建模型平方和。因此，任何子模型都可以使用 $F$ 检验进行检验

$$F = \frac{(SSE_0 - SSE)/(df_0 - df)}{SSE/df},$$

其中 $SSE_0$ 是子模型的平方和，$SSE$ 是全模型的平方和。

上述检验基于似然比检验。Lee等人 [121] 提出了一种替代方法，使用Rao得分检验或拉格朗日乘数检验。Blake和Kapetanios [21] 也建议了一种Wald等效检验。另见Lee [120]。

Rao检验（见Kiani [110]）用于检验时间序列非线性的实现（使用一个隐藏层的神经网络）如下：

- (i) 将 $y_t$ 对截距和 $y_{t-1}, \dots, y_{t-k}$ 进行回归，保存残差（$\hat{u}_t$）、残差平方和 $SSE_1$ 和预测值 $\hat{y}_t$，
- (ii) 使用嵌套线性回归 $y_t = \pi y + u_t(y = (y_{t-1}, \dots, y_{t-k})$ 的神经网络模型，将 $\hat{u}_t$ 对 $y_{t-1}, \dots, y_{t-k}$ 进行回归，保存神经元输出的矩阵 $\Psi$ 用于主成分分析。
- (iii) 将 $\hat{e}_t$（(ii)中线性回归的残差）对 $\Psi^*$（$\Psi$ 的主成分）和 $X$ 矩阵进行回归，并获得 $R^2$，因此

$$TS = nR^2 \sim \chi^2(g)$$

其中 $g$ 是步骤(iii)中使用的主成分个数。

图6.12中的神经网络阐明了该过程。
关于该检验行为的模拟结果可以在参考文献中看到。
应用在Kiani [110] 中描述，功效特性在Terasvirta等人 [206] 中讨论。

### 6.5 使用Python进行预测

在本节中，我们使用一个包含Python pandas库的数据集来预测股市波动。类似的模型可用于预测房价以及任何其他先前值与后续值相关的时间序列。你可以使用Python的scikit-survival库进行Cox比例模型。对于控制图，你可以使用径向基函数网络，参见Addeh等人 [4]。

给出的示例需要数据集 `stocks.csv`，该数据集可在地址 `http://www.lncc.br/~borges/Statistical-Learning/` 获取，作为本书的补充材料。图6.13描绘了数据。时间在 $x$ 轴上，股市收盘价在 $y$ 轴上。该数据集有一列日期和一列数值，如下所示。

| 日期 | 收盘价 |
|---|---|
| 4/25/2011 | 15.77 |
| 4/26/2011 | 15.62 |
| 4/27/2011 | 15.35 |
| 4/28/2011 | 14.62 |
| 4/29/2011 | 14.75 |

你可以使用任何包含日期和数值的数据集。此外，你可以使用电子表格创建新数据集，并将数据保存为逗号分隔值（CSV）文件。

考虑到我们想用现有数据测试预测模型，我们需要将数据集分为用于训练神经网络的数据和用于测试预测的数据。图6.14左侧描绘了用于训练的数据，右侧描绘了用于测试的数据。

请注意，日期的特定标签与股票价格无关。我们标记时间的方式并不重要。因此，无论是农历、阳历还是阴阳历都不重要。因此，我们不能将日期作为网络的输入。然而，早期收集的数据是相关的，我们需要两个轴来找到一条平面曲线，即我们需要 $x$ 和 $y$。实际上，时间序列是随时间收集的数据点序列。关键的见解是如何设定 $x$ 和 $y$ 之间的关系。如果 $s$ 是序列，我们需要设定

$y_i \leftarrow s_i$ 或 $y_i = s_i$，

然后

$x_i \leftarrow s_{i-1}$ 或 $x_i = s_{i-1}$，

对于序列 $s$ 中的每个 $i$。考虑有序对 $(x_i, y_i)$，序列 $x$ 和 $y$ 应该具有相同数量的项。因此，我们丢失了序列 $y$ 中的第一项和序列 $x$ 中的最后一项，这样的序列比序列 $s$ 少一项。程序6.1在第26到29行设置序列。第6行读取数据集，第8行打印其开头。第10和11行按时间索引数据集，第12行显示差异。第14和15行生成图6.13。第17到20行将数据分为训练和测试。第22到25行生成图6.14。第36到38行仅为第40到45行生成的图6.15设置日期。

**程序6.1**
股市预测。

```python
1  import pandas as pd
2  import matplotlib.pyplot as plt
3  from sklearn.neural_network import MLPRegressor
4  from datetime import timedelta
```

## A
命令参考

本附录按字母顺序介绍了内部和外部 Python 命令的参考，并提供了命令行界面的几个示例。

### 内部命令

我们介绍一些 Python 标准库中的命令，即内置命令。

**def *function*(*parameters*)**
定义一个新的*函数*及其*参数*。

```
>>> def prime(n):
...     if n in [2,3,5] or 2**n%n==2 and 3**n%n==3 and 5**n%n==5:
...         print("I guess %d is a prime number." %(n))
...     else:
...         print("I guess %d is not a prime number." %(n))
...
>>> prime(7)
I guess 7 is a prime number.
>>> prime(2)
I guess 2 is a prime number.
>>> prime(101)
I guess 101 is a prime number.
>>> prime(102)
I guess 102 is not a prime number.
>>>
```

**for *i* in *object*:**
遍历每个*可迭代*对象的*i*。此命令需要缩进以标记要迭代的命令块。

```
>>> t=""
>>> s="Statistics"
>>> for i in s:
...     t=t+i
...     print(t)
...
S
St
Sta
Stat
Stati
Statis
Statist
Statisti
Statistic
Statistics
>>>
>>> t=""
>>> for i in range(5):
...     for j in range(5):
...             t=t+str(i)+str(j)
...     print(t)
...     t=""
...
0001020304
1011121314
2021222324
3031323334
4041424344
>>>
```

**if c:**
如果逻辑条件 c 满足，则运行一个命令块。该块必须缩进以标记该块。

```
>>> a=1
>>> b=2
>>>
>>> if a<b:
...     if a!=b:
...             if a==a or b==b:
...                     print("Conditions fulfilled!")
...
Conditions fulfilled!
>>>
>>> if (a>b)^(a<b): print("Either a>b or a<b")
...
Either a>b or a<b
>>> if a==b:
...     print("Equal")
... else:
...     print("Different")
...
Different
>>>
```

**import module**
从 Python 代码加载模块，类似于其他语言中的库。当 Python 运行 import 时，程序员可以使用模块中的命令。你可以使用语法 `from module import resource` 来导入特定资源。

```
>>> numpy.sqrt(2)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'numpy' is not defined
>>> import numpy
>>> numpy.sqrt(2)
1.4142135623730951
>>> sqrt(2)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'sqrt' is not defined
>>> from numpy import sqrt
>>> sqrt(2)
1.4142135623730951
>>>
```

**int(string, base)**
截断一个数字，并将以某种进制编写的字符串转换为十进制整数，例如，命令 `int("9")`、`int(9.9)` 和 `int("1001", 2)` 返回相同的值，即 9。

```
>>> int("9")
9
>>> int(9.9)
9
>>> int("1001",2)
9
>>>
```

**len(O)**
返回对象 O 中的元素数量。

```
>>> a={42,51,13,11}
>>> len(a)
4
>>> b='Hello World!'
>>> len(b)
12
>>> c="Hello World!"
>>> len(c)
12
>>> a
set([11, 42, 51, 13])
>>> b
'Hello World!'
>>> c
'Hello World!'
>>>
```

**max()**
返回最大的参数或最大的元素。

```
>>> max(42,51,13,11)
51
>>> a={42,51,13,11}
>>> max(a)
51
>>>
```

**min()**
返回最小的参数或最小的元素。

```
>>> min(42,51,13,11)
11
>>> a={42,51,13,11}
>>> min(a)
11
>>>
```

**print(messages)**
将*消息*打印到屏幕上，例如，`print( ("apple", 45, "banana") )` 将打印 `("apple", 45, "banana")`。

```
>>> print( ("apple", 45, "banana") )
('apple', 45, 'banana')
>>> print("Hello World!")
Hello World!
>>>
```

**quit()**
停止解释 Python 命令。

```
MacBook:~ user$ python
>>> quit()
MacBook:~ user$ exit
logout
Saving session...
...copying shared history...
...saving history...truncating history files...
...completed.
Deleting expired sessions...6 completed.

[Process completed]
```

**range(start, stop, step)**
返回一个可迭代对象，包含从 *start* 到 *stop*，间隔为 *step* 的 $\frac{stop-start}{step}$ 个元素。如果我们只使用参数 *stop*，则序列从零到 *stop - 1*。

```
>>> range(5)
[0, 1, 2, 3, 4]
>>> range(1,6,2)
[1, 3, 5]
>>>
```

**str(n)**
将数字 *n* 转换为字符串。

```
>>> str(9)
'9'
>>> str(9.9)
'9.9'
>>>
```

### 外部命令

我们介绍一些来自其他库的命令，它们不是内置命令。要运行它们，我们可能需要安装该库，并且需要运行内部命令 `import`。

**datetime.timedelta(days=i)**
返回 *i* 天后的日期。

```
>>> import datetime
>>> a=datetime.date.today()
>>> b=datetime.timedelta(days=5)
>>> a
datetime.date(2019, 11, 11)
>>> b
datetime.timedelta(days=5)
>>> a+b
datetime.date(2019, 11, 16)
>>>
```

**matplotlib.gridspec.GridSpec(r, c)**
返回一个具有 *r* 行和 *c* 列的网格，用于定位图形。

![](img/7620273a47b00576c3cb6bfd66ff79ba_203_0.png)

**图 A.1**
matplotlib.gridspec.GridSpec

```
>>> import matplotlib.gridspec
>>> import matplotlib.pyplot
>>> G=matplotlib.gridspec.GridSpec(3,3)
>>> matplotlib.pyplot.subplot(G[0:,0])
<matplotlib.axes.AxesSubplot object at 0x113a93d50>
>>> matplotlib.pyplot.subplot(G[0,1])
<matplotlib.axes.AxesSubplot object at 0x11514f190>
>>> matplotlib.pyplot.subplot(G[0,2])
<matplotlib.axes.AxesSubplot object at 0x113ee2310>
>>> matplotlib.pyplot.subplot(G[2,1:])
<matplotlib.axes.AxesSubplot object at 0x113b88e10>
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.1。

**matplotlib.pyplot.axis('off')**
关闭绘图中的坐标轴。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.axis('off')
>>> (0.0, 1.0, 0.0, 1.0)
>>> matplotlib.pyplot.show()
>>> matplotlib.pyplot.axis('on')
(0.0, 1.0, 0.0, 1.0)
>>> matplotlib.pyplot.show()
>>>
```

**matplotlib.pyplot.contourf(X, Y, Z, levels=[ l_1, ... ])**
准备数组 X、Y 和 Z 的等高线图，其中 level 确定等高线的数量及其位置。

```
>>> import matplotlib.pyplot
>>> import numpy
>>> x=numpy.linspace(0,3,10)
>>> y=numpy.linspace(0,3,10)
>>> X,Y=numpy.meshgrid(x,y)
>>> Z=X*Y
>>> matplotlib.pyplot.contourf(X,Y,Z,cmap='gray_r')
<matplotlib.contour.QuadContourSet instance at 0x10b181a28>
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.2。

**matplotlib.pyplot.figure(figsize = (w, h))**
创建一个宽度为 w 英寸、高度为 h 英寸的新图形。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.figure(figsize=(2,5))
<matplotlib.figure.Figure object at 0x106355e90>
>>> matplotlib.pyplot.show()
>>>
```

**matplotlib.pyplot.hist(array, density=True, alpha=f)**
准备数组的直方图，其中 density=True 要求其面积总和为 1，alpha 是一个从 0（透明图像）到 1（不透明图像）的浮点数 f。图 A.3 显示了直方图。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.hist([1,3,1,2,1,2],color='gray')
(array([3., 0., 0., 0., 0., 2., 0., 0., 0., 1.]),
```

### matplotlib.pyplot.contourf

```
array([1., 1.2, 1.4, 1.6, 1.8, 2., 2.2, 2.4, 2.6, 2.8, 3.]),
<a list of 10 Patch objects>)
>>> matplotlib.pyplot.show()
>>>
```

### matplotlib.pyplot.imshow(G)

准备一个包含光栅图形 G 的图形。

```
>>> import matplotlib.pyplot
>>> import numpy
>>> a=numpy.array([[1,2,3],[4,5,6],[7,8,9]])
>>> matplotlib.pyplot.imshow(a,cmap='gray')
<matplotlib.image.AxesImage object at 0x11122c990>
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.4。

### matplotlib.pyplot.legend()

为绘图准备图例。

**图 A.3**
matplotlib.pyplot.hist

**图 A.4**
matplotlib.pyplot.imshow

**图 A.5**
matplotlib.pyplot.legend

```
>>> import matplotlib.pyplot
>>> import numpy
>>> x=numpy.arange(10)
>>> y1=2*x
>>> y2=3*x
>>> matplotlib.pyplot.plot(x,y1,'-',label='y=2x',c='gray')
[<matplotlib.lines.Line2D object at 0x1128196d0>]
>>> matplotlib.pyplot.plot(x,y2,'--',label='y=3x',c='gray')
[<matplotlib.lines.Line2D object at 0x112819190>]
>>> matplotlib.pyplot.legend()
<matplotlib.legend.Legend object at 0x113065ad0>
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.5。

**matplotlib.pyplot.plot(X,Y)**
准备一个绘图，其坐标为 $(x_i, y_i)$，其中 $x_i \in X$ 且 $y_i \in Y$。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.plot([1,3,2],[5,4,6],color='grey')
[<matplotlib.lines.Line2D object at 0x121f80438>]
>>> matplotlib.pyplot.show()
```

**图 A.6**
matplotlib.pyplot.plot

它生成图 A.6。

**matplotlib.pyplot.scatter(X, Y, marker='D')**
准备一个散点图，其坐标为 $(x_i, y_i)$，其中 $x_i \in X$ 且 $y_i \in Y$，参数 *marker='D'* 将图中的点显示为菱形。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.scatter([1,3,2],[5,4,6],color='gray')
<matplotlib.collections.PathCollection object at 0x120391c18>
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.7。

**matplotlib.pyplot.show()**
显示准备好的图形。函数 **show()** 使图 A.2、A.3、A.6 和 A.7 出现。

**matplotlib.pyplot.subplot(grid)**
准备一个包含 *grid* 个子图的图形。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.subplots(2,3)
```

**图 A.7**
matplotlib.pyplot.scatter

```
(<matplotlib.figure.Figure object at 0x10f962310>,
array([[<matplotlib.axes.AxesSubplot object at 0x115eae290>,
<matplotlib.axes.AxesSubplot object at 0x1174cb710>,
<matplotlib.axes.AxesSubplot object at 0x117548a50>],
[<matplotlib.axes.AxesSubplot object at 0x1175aca10>,
<matplotlib.axes.AxesSubplot object at 0x11762e910>,
<matplotlib.axes.AxesSubplot object at 0x117562910>]],
dtype=object))
>>> matplotlib.pyplot.show()
>>>
```

该示例生成图 A.8。

**matplotlib.pyplot.xlim(left, right)**
设置 *x* 轴的 *left* 限制和 *right* 限制。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.xlim(1,5)
(1, 5)
>>> matplotlib.pyplot.show()
>>>
```

**图 A.8**
matplotlib.pyplot.subplot

**matplotlib.pyplot.xticks(ticks, labels, rotation=r)**
在位置 *ticks* 设置 x 轴的刻度，使用 *labels* 标签，并旋转角度 *r*。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.xticks([1,2,3],['a','b','c'],rotation=90)
([<matplotlib.axis.XTick object at 0x114aa4410>,
<matplotlib.axis.XTick object at 0x11292f490>,
<matplotlib.axis.XTick object at 0x11304c3d0>],
<a list of 3 Text xticklabel objects>)
>>> matplotlib.pyplot.show()
>>>
```

类似于 *yticks*。

**matplotlib.pyplot.ylim(left, right)**
设置 y 轴的 *left* 限制和 *right* 限制。

```
>>> import matplotlib.pyplot
>>> matplotlib.pyplot.ylim(1,3)
(1, 3)
>>> matplotlib.pyplot.show()
>>>
```

### neupy.algorithms.DiscreteBAM()

创建一个离散 BAM 网络。一些方法如下：

**train(X, y)** 返回使用样本 *X* 和目标值 *y* 训练的神经网络模型。

**predict(X)** 与方法 **predict_output** 相同。

**predict_input(y)** 根据输出 *y* 恢复输入 *X*，并返回输入和输出数据。

**predict_output(X)** 根据输入 *X* 恢复输出 *y*，并返回输入和输出数据。

```
>>> import neupy.algorithms
>>> import numpy
>>> a = numpy.matrix([0, 0])
>>> b = numpy.matrix([0, 1])
>>> c = numpy.matrix([1, 0])
>>> d = numpy.matrix([1, 1])
>>> data=numpy.concatenate([a,b,c,d])
>>> a = numpy.matrix([0])
>>> b = numpy.matrix([1])
>>> c = numpy.matrix([1])
>>> d = numpy.matrix([0])
>>> target=numpy.concatenate([a,b,c,d])
>>> NN = neupy.algorithms.DiscreteBAM()
>>> NN.train(data,target)
>>> q = numpy.matrix([1, 1])
>>> print('predictions:\n', NN.predict(q))
predictions:
(array([[1, 1]]), array([[0]]))
```

### neupy.algorithms.DiscreteHopfieldNetwork()

返回一个离散 Hopfield 网络。它有两个重要方法：

**train(array)** 生成一个使用 *array* 训练的神经网络。

**predict(D)** 返回基于数据 *D* 的预测。

```
>>> import neupy.algorithms
>>> import numpy
>>> a = numpy.matrix([
... 0, 0, 0,
... 0, 1, 1,
... 1, 0, 1,
... 1, 1, 0])
>>> NN = neupy.algorithms.DiscreteHopfieldNetwork()
>>> NN.train(a)
>>> b = numpy.matrix([
... 0, 0, 0,
... 0, 1, 0,
... 1, 0, 0,
... 1, 1, 0])
>>> print('predictions:\n', NN.predict(b).reshape(4,3))
predictions:
[[0 0 0]
 [0 1 1]
 [1 0 1]
 [1 1 0]]
>>>
```

### neupy.algorithms.GRNN(std=s)

返回一个广义回归神经网络 (GRNN)，其中 *s* 是概率密度函数 (PDF) 的标准差。其方法类似于 **neupy.algorithms.PNN**。

```
>>> import neupy.algorithms
>>> x=     [[0, 0],
...          [0, 1],
...          [1, 0],
...          [1, 1]]
>>> y = [0, 1, 1, 0]
>>> NN = neupy.algorithms.GRNN()
>>> NN.train(x, y)
>>> print('predictions:', NN.predict(x))
predictions:  [[7.44015195e-44]
 [1.00000000e+00]
 [1.00000000e+00]
 [7.44015195e-44]]
>>>
```

### neupy.algorithms.PNN(std=s)

返回一个概率神经网络 (PNN)，其中 *s* 是概率密度函数 (PDF) 的标准差。它具有以下方法：

**train(X, y)** 返回使用样本 *X* 和目标值 *y* 训练的 PNN 模型。

**predict(D)** 返回基于数据 *D* 的 PNN 预测。

```
>>> import neupy.algorithms
>>> x=     [[0, 0],
...         [0, 1],
...         [1, 0],
...         [1, 1]]
>>> y = [0, 1, 1, 0]
>>> NN = neupy.algorithms.PNN()
>>> NN.train(x, y)
>>> print('predictions:', NN.predict(x))
predictions: [0 1 1 0]
```

**neupy.algorithms.SOFM(parameters)**
创建一个自组织映射并返回它，其中 *parameters* 可以是：

**n_inputs = *i*** 定义输入神经元的数量 *i*。
**learning_radius = *r*** 定义到获胜神经元的邻域半径 *r*。
**features_grid = *g*** 定义一个 *n* 维网格 *g*。
**reduce_radius_after = *a*** 定义训练轮数 *a*，每轮将 **learning_radius** 减 1，直到为 0。
**shuffle_data = *L*** 默认情况下打乱数据，当 *L* 为 *True* 时打乱，若不打乱则使用 *False*。
**verbose = True** 显示训练处理步骤。

它具有以下方法：
**train(data, epochs = *i*)** 返回使用 *data* 训练 *i* 轮的网络。
**predict(data)** 返回基于 *data* 的网络预测。

```
>>> import neupy.algorithms
>>> import numpy
>>>
>>> data = numpy.array([
...     [-0, 0.2, 0.3],
...     [0.1, 0.8, 0.9],
...     [0.85, -0.3, 0.78],
...     [0.97, 0.85, 0.8],
... ])
>>>
>>> sofm = neupy.algorithms.SOFM(
...     n_inputs=3,
...     n_outputs=3,
... )
>>> sofm.train(data)
>>> print(sofm.predict(data))
[[0 1 0]
 [0 0 1]
 [0 0 1]
 [0 0 1]]
>>>
```

### numpy.arange(start, stop, step)

返回一个数组，包含从 *start* 到 *stop*，间隔为 *step* 的 $\frac{stop-start}{step}$ 个元素。

```
>>> import numpy
>>> numpy.arange(1,6,2)
array([1, 3, 5])
>>>
```

### numpy.argmax(array, axis = a)

返回 *array* 中最大元素的索引，从零开始。要在特定维度中搜索，只需设置 *a*。

```
>>> import numpy
>>> numpy.argmax([[1,2],[3,4],[5,6],[7,8]])
7
>>> numpy.argmax([[1,2],[3,4],5])
1
>>> numpy.argmax([[1,2],[3,4],[5,6],[7,8]],axis=0)
array([3, 3])
>>> numpy.argmax([[1,2],[3,4],[5,6],[7,8]],axis=1)
array([1, 1, 1, 1])
```

### numpy.concatenate([arrays], axis=a)

返回一个数组，该数组是 *arrays* 的连接，其中 *axis* 定义 *arrays* 将如何连接，*a* 是维度（从默认的零开始），元素在该维度上连接。如果 *a* 是 *None*（而非整数），数组将被展平。请注意，除轴 *a* 外的所有其他维度必须匹配。

### numpy.concatenate(a)

```
>>> import numpy
>>> a=numpy.array([[1,2],[3,4],[4,5]])
>>> a
array([[1, 2],
       [3, 4],
       [4, 5]])
>>> numpy.concatenate(a)
array([1, 2, 3, 4, 4, 5])
>>>
```

### numpy.frombuffer(buffer)

从一个*缓冲区*返回一个一维数组。

```
>>> import numpy
>>> b=numpy.array([1,2,3])
>>> b
array([1, 2, 3])
>>> numpy.frombuffer(b)
array([  4.94065646e-324,   9.88131292e-324,   1.48219694e-323])
>>> numpy.frombuffer(b, dtype=int)
array([1, 2, 3])
>>>
```

### numpy.linspace(start, stop, n)

返回一个包含 *n* 个元素的数组，这些元素在 *start* 和 *stop* 之间均匀分布。

```
>>> import numpy
>>> numpy.linspace(1,5,3)
array([ 1.,  3.,  5.])
>>>
```

### numpy.logical_xor(X, Y)

返回逻辑异或的真值，即元素级别的 *X* 或 *Y*。

```
>>> import numpy
>>> x=numpy.array([1,2,3])
>>> y=numpy.array([1,0,4])
>>> numpy.logical_xor(x,y)
array([False,  True, False], dtype=bool)
>>> numpy.logical_xor(True,False)
True
>>> numpy.logical_xor(1,0)
True
>>> numpy.logical_xor(True,True)
False
>>> numpy.logical_xor(1,1)
False
>>>
```

### numpy.matrix(elements)

返回由这些元素构成的矩阵。

```
>>> import numpy
>>> numpy.matrix([[1,2,3],[4,5,6]])
matrix([[1, 2, 3],
        [4, 5, 6]])
>>> a=numpy.matrix([1,2,3])
>>> b=numpy.matrix([4,5,6])
>>> a*b.transpose()
matrix([[32]])
>>> a.transpose()*b
matrix([[ 4,  5,  6],
        [ 8, 10, 12],
        [12, 15, 18]])
>>>
```

### numpy.meshgrid(x, y)

返回两个矩阵 $X$ 和 $Y$，使得 $(X_{ij}, Y_{ij})$ 是 $x$ 和 $y$ 笛卡尔积中的元素 $(x_i, y_j)$。$X$ 的每一行由 $x$ 给出，$Y$ 的每一列由 $y$ 给出。

```
>>> import numpy
>>> x=numpy.array([1,2,3])
>>> y=numpy.array([4,5])
>>> a,b = numpy.meshgrid(x,y)
>>> a
array([[1, 2, 3],
       [1, 2, 3]])
>>> b
array([[4, 4, 4],
       [5, 5, 5]])
>>>
```

### numpy.ravel(A)

返回 A 的一维数组。

```
>>> import numpy
>>> a=numpy.array([[1,2,3],[4,5,6]])
>>> a
array([[1, 2, 3],
       [4, 5, 6]])
>>> numpy.ravel(a)
array([1, 2, 3, 4, 5, 6])
>>> a.ravel()
array([1, 2, 3, 4, 5, 6])
>>> numpy.array([[1,2,3],[4,5,6]])
array([[1, 2, 3],
       [4, 5, 6]])
>>> numpy.array([[1,2,3],[4,5,6]]).ravel()
array([1, 2, 3, 4, 5, 6])
>>>
```

### numpy.reshape(A, r, c)

基于数组 A 返回一个具有 r 行和 c 列的数组。我们也可以使用语法 A.reshape(r, c) 来转换数组 A。命令 A.reshape(-1) 将 A 转换为一维数组。我们也可以将 -1 设置为 r 或 c，用于单特征或单样本的情况。

```
>>> A = numpy.array([[1,2,3],[4,5,6]])
>>> numpy.reshape(A,-1)
array([1, 2, 3, 4, 5, 6])
>>> numpy.reshape(A,-1).reshape(3,2)
array([[1, 2],
       [3, 4],
       [5, 6]])
>>> numpy.reshape(A,-1).reshape(2,3)
array([[1, 2, 3],
       [4, 5, 6]])
>>>
```

### numpy.sin(x)

返回数字 x 的 sin(x)，但如果 x 是一个数组，则返回一个包含每个元素正弦值的数组。

```
>>> import numpy
>>> numpy.sin(numpy.pi/2)
1.0
>>> numpy.sin([0,1,2,3])
array([ 0. ,  0.84147098,  0.90929743,  0.14112001])
>>>
```

### numpy.transpose(a)

返回数组 a 的转置。

```
>>> import numpy
>>> numpy.array([[1,2,3],[4,5,6]])
array([[1, 2, 3],
       [4, 5, 6]])
>>> numpy.array([[1,2,3],[4,5,6]]).transpose()
array([[1, 4],
       [2, 5],
       [3, 6]])
>>> a=numpy.array([[1,2,3],[4,5,6]])
>>> a
array([[1, 2, 3],
       [4, 5, 6]])
>>> numpy.transpose(a)
array([[1, 4],
       [2, 5],
       [3, 6]])
>>> a.transpose()
array([[1, 4],
       [2, 5],
       [3, 6]])
>>>
```

### numpy.zeros(z)

返回一个包含 z 个零的数组。

```
>>> import numpy
>>> numpy.zeros(3)
array([ 0.,  0.,  0.])
>>>
```

### pandas.DataFrame.head(n)

返回 DataFrame 对象的前 *n* 个元素。如果未指定 *n*，则默认为 5。

```
>>> import pandas
>>> f=pandas.read_csv("/Downloads/stocks.csv")
>>> f.head()
Date  Close
0  4/25/2011  15.77
1  4/26/2011  15.62
2  4/27/2011  15.35
3  4/28/2011  14.62
4  4/29/2011  14.75
>>> f.head(2)
Date  Close
0  4/25/2011  15.77
1  4/26/2011  15.62
>>>
```

### pandas.Timestamp(O)

将对象 *O* 转换为 pandas 对象的日期和时间格式。

```
>>> import pandas
>>> pandas.Timestamp('2017.01.31')
Timestamp('2017-01-31 00:00:00')
>>>
```

### pandas.read_csv("F")

读取 CSV 格式的文件 *F* 并返回其 DataFrame。

```
>>> import pandas
>>> pandas.read_csv("/Downloads/stocks.csv")
Date       Close
0    4/25/2011  15.770000
1    4/26/2011  15.620000
2    4/27/2011  15.350000
3    4/28/2011  14.620000
4    4/29/2011  14.750000
5    5/2/2011   15.990000
6    5/3/2011   16.700001
7    5/4/2011   17.080000
8    5/5/2011   18.200001
9    5/6/2011   18.400000
10   5/9/2011   17.160000
11   5/10/2011  15.910000
12   5/11/2011  16.950001
13   5/12/2011  16.030001
14   5/13/2011  17.070000
15   5/16/2011  18.240000
16   5/17/2011  17.549999
17   5/18/2011  16.230000
18   5/19/2011  15.520000
19   5/20/2011  17.430000
20   5/23/2011  18.270000
21   5/24/2011  17.820000
22   5/25/2011  17.070000
23   5/26/2011  16.090000
24   5/27/2011  15.980000
25   5/31/2011  15.450000
26   6/1/2011   18.299999
27   6/2/2011   18.090000
28   6/3/2011   17.950001
29   6/6/2011   18.490000
...          ...          ...
1980 3/8/2019   16.049999
1981 3/11/2019  14.330000
1982 3/12/2019  13.770000
1983 3/13/2019  13.410000
1984 3/14/2019  13.500000
1985 3/15/2019  12.880000
1986 3/18/2019  13.100000
1987 3/19/2019  13.560000
1988 3/20/2019  13.910000
1989 3/21/2019  13.630000
1990 3/22/2019  16.480000
1991 3/25/2019  16.330000
1992 3/26/2019  14.680000
1993 3/27/2019  15.150000
1994 3/28/2019  14.430000
1995 3/29/2019  13.710000
1996 4/1/2019   13.400000
1997 4/2/2019   13.360000
1998 4/3/2019   13.740000
1999 4/4/2019   13.580000
2000 4/5/2019   12.820000
2001 4/8/2019   13.180000
2002 4/9/2019   14.280000
2003 4/10/2019  13.300000
2004  4/11/2019  13.020000
2005  4/12/2019  12.010000
2006  4/15/2019  12.320000
2007  4/16/2019  12.180000
2008  4/17/2019  12.600000
2009  4/18/2019  12.090000

[2010 rows x 2 columns]
>>>
```

### pandas.set_index(i)

将 *i* 设置为 DataFrame 的索引。

```
>>> import pandas
>>> f=pandas.read_csv("/Downloads/stocks.csv")
>>> f.set_index(['Date'])
Close
Date
4/25/2011  15.770000
4/26/2011  15.620000
4/27/2011  15.350000
4/28/2011  14.620000
4/29/2011  14.750000
5/2/2011   15.990000
5/3/2011   16.700001
5/4/2011   17.080000
5/5/2011   18.200001
5/6/2011   18.400000
5/9/2011   17.160000
5/10/2011  15.910000
5/11/2011  16.950001
5/12/2011  16.030001
5/13/2011  17.070000
5/16/2011  18.240000
5/17/2011  17.549999
5/18/2011  16.230000
5/19/2011  15.520000
5/20/2011  17.430000
5/23/2011  18.270000
5/24/2011  17.820000
5/25/2011  17.070000
5/26/2011  16.090000
5/27/2011  15.980000
5/31/2011  15.450000
6/1/2011   18.299999
6/2/2011   18.090000
6/3/2011   17.950001
6/6/2011   18.490000
...
3/8/2019   16.049999
3/11/2019  14.330000
3/12/2019  13.770000
3/13/2019  13.410000
3/14/2019  13.500000
3/15/2019  12.880000
3/18/2019  13.100000
3/19/2019  13.560000
3/20/2019  13.910000
3/21/2019  13.630000
3/22/2019  16.480000
3/25/2019  16.330000
3/26/2019  14.680000
3/27/2019  15.150000
3/28/2019  14.430000
3/29/2019  13.710000
4/1/2019   13.400000
4/2/2019   13.360000
4/3/2019   13.740000
4/4/2019   13.580000
4/5/2019   12.820000
4/8/2019   13.180000
4/9/2019   14.280000
4/10/2019  13.300000
4/11/2019  13.020000
4/12/2019  12.010000
4/15/2019  12.320000
4/16/2019  12.180000
4/17/2019  12.600000
4/18/2019  12.090000

[2010 rows x 1 columns]
>>>
```

### pandas.to_datetime(O)

将对象 O 转换为 Python 日期和时间对象格式。

```
>>> import pandas
>>> f=pandas.read_csv("/Downloads/stocks.csv")
>>> pandas.to_datetime(f['Date'])
0       2011-04-25
1       2011-04-26
2       2011-04-27
3       2011-04-28
4       2011-04-29
5       2011-05-02
6       2011-05-03
7       2011-05-04
8       2011-05-05
9       2011-05-06
10      2011-05-09
11      2011-05-10
12      2011-05-11
13      2011-05-12
14      2011-05-13
```

15      2011-05-16
16      2011-05-17
17      2011-05-18
18      2011-05-19
19      2011-05-20
20      2011-05-23
21      2011-05-24
22      2011-05-25
23      2011-05-26
24      2011-05-27
25      2011-05-31
26      2011-06-01
27      2011-06-02
28      2011-06-03
29      2011-06-06
...
1980    2019-03-08
1981    2019-03-11
1982    2019-03-12
1983    2019-03-13
1984    2019-03-14
1985    2019-03-15
1986    2019-03-18
1987    2019-03-19
1988    2019-03-20
1989    2019-03-21
1990    2019-03-22
1991    2019-03-25
1992    2019-03-26
1993    2019-03-27
1994    2019-03-28
1995    2019-03-29
1996    2019-04-01
1997    2019-04-02
1998    2019-04-03
1999    2019-04-04
2000    2019-04-05
2001    2019-04-08
2002    2019-04-09
2003    2019-04-10
2004    2019-04-11
2005    2019-04-12
2006    2019-04-15
2007    2019-04-16
2008    2019-04-17
2009    2019-04-18
名称: Date, 长度: 2010, 数据类型: datetime64[ns]
>>>

**scipy.special.comb(k, n, exact=True)**
返回从 *n* 个元素中选择 *k* 个的组合数。参数 *exact=True* 返回一个长整数，而不是使用浮点精度进行四舍五入。

```
>>> import scipy.special
>>> scipy.special.comb(5, 2)
array(9.999999999999998)
>>> scipy.special.comb(5, 2, exact=True)
10
>>>
```

### scipy.stats.norm.pdf(X)

返回一个数组，其中包含数组 X 中每个元素的概率密度函数 (PDF) 值，即对于每个 $x \in X$，该函数计算

$$\frac{\exp\left(-\frac{x^2}{2}\right)}{\sqrt{2\pi}}$$

```
>>> import scipy.stats
>>> scipy.stats.norm.pdf([1,3,5])
array([ 2.41970725e-01,  4.43184841e-03,  1.48671951e-06])
>>>
```

### scipy.stats.norm.rvs(loc=l, scale=s, size=n)

为连续统计分布生成随机变量，其中位置参数 *loc* 代表均值 *l*，*scale* 代表标准差 *s*，*size* 决定返回数组中变量的数量 *n*。

```
>>> import scipy.stats
>>> scipy.stats.norm.rvs(loc=9, scale=.1, size=4)
array([ 9.06958065,  8.95592511,  9.07394299,  8.90148694])
>>> scipy.stats.norm.rvs(loc=9, scale=.1, size=4)
array([ 8.99935205,  9.12326591,  9.00818677,  9.05582916])
>>>
```

### sklearn.datasets.fetch_openml(name = "D")

从 OpenML$^1$ 仓库下载并返回数据集 *D*。

```
>>> import sklearn.datasets
>>> D=sklearn.datasets.fetch_openml('tic-tac-toe')
>>> D
```

$^1$https://openml.org/

### sklearn.datasets.load_digits()

加载并返回一个包含用于分类的 8 × 8 数字图像的数据集。

```
>>> import sklearn.datasets
>>> digits = sklearn.datasets.load_digits()
>>> print(digits.data)
[[ 0.  0.  5. ...  0.  0.  0.]
 [ 0.  0.  0. ... 10.  0.  0.]
 [ 0.  0.  0. ... 16.  9.  0.]
 ...
 [ 0.  0.  1. ...  6.  0.  0.]
 [ 0.  0.  2. ... 12.  0.  0.]
 [ 0.  0. 10. ... 12.  1.  0.]]
>>> print(digits.data.shape)
(1797, 64)
>>>
```

### sklearn.datasets.make_moons(n_samples=s)

返回一个包含 $2s$ 个元素的样本数组 $X$ 和一个包含 $s$ 个元素的标签数组 $y$。如果未定义参数 $n\_samples$，该命令默认生成 100 个点。参数 $noise=n$ 为数据 $X$ 添加高斯噪声的标准差。如果我们想避免打乱数据 $X$，需要使用参数 $shuffle=False$。如果我们想重现该实验，需要使用一个整数设置随机状态，例如使用参数 $random\_state=0$。

```
>>> import sklearn.datasets
>>> X,y=sklearn.datasets.make_moons(n_samples=10)
>>> X
array([[ 6.12323400e-17,  1.00000000e+00],
       [ 1.70710678e+00, -2.07106781e-01],
       [ 0.00000000e+00,  5.00000000e-01],
       [ 2.92893219e-01, -2.07106781e-01],
       [ 2.00000000e+00,  5.00000000e-01],
       [ 7.07106781e-01,  7.07106781e-01],
       [ 1.00000000e+00,  0.00000000e+00],
       [-7.07106781e-01,  7.07106781e-01],
       [-1.00000000e+00,  1.22464680e-16],
       [ 1.00000000e+00, -5.00000000e-01]])
>>> y
array([0, 1, 1, 1, 1, 0, 0, 0, 0, 1])
>>>
```

### sklearn.decomposition.PCA(n_components = c, random_state = 0)

返回一个具有 $c$ 个主成分的 PCA。我们使用 random_state = 0 以实现实验的可重复性。方法 **fit_transform(D)** 将 PCA 应用于数据 $D$。

```
>>> import sklearn.decomposition
>>> import numpy
>>> a=numpy.array([[1,2,3],[4,5,6],[7,8,9]])
>>> PCA=sklearn.decomposition.PCA(n_components=2)
>>> PCA.fit_transform(a)
array([[ 5.19615242e+00,  6.24556048e-17],
       [-0.00000000e+00, -0.00000000e+00],
       [-5.19615242e+00,  6.24556048e-17]])
>>> a
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
>>>
```

### sklearn.model_selection.train_test_split(A, shuffle=False)

将数组 $A$ 拆分为四个数组，并返回用于训练和测试的样本和标签数组。我们使用 **shuffle=False** 以获得相同的结果。

```
>>> import sklearn.model_selection
>>> a=range(10)
>>> sklearn.model_selection.train_test_split(a)
[[3, 5, 1, 0, 4, 8, 2], [7, 6, 9]]
>>> sklearn.model_selection.train_test_split(a,shuffle=False)
[[0, 1, 2, 3, 4, 5, 6], [7, 8, 9]]
>>>
```

### sklearn.neural_network.MLPClassifier(activation='f', solver='s')

返回一个基于多层感知器分类器的人工神经网络。激活函数 $f$ 可以是：

- **identity** – 线性瓶颈，即 $f(x) = x$；
- **logistic** – 逻辑 S 形函数，即 $f(x) = 1/(1 + \exp(-x))$；
- **tanh** – 双曲正切函数，即 $f(x) = \tanh(x)$；
- **relu** – 修正线性单元函数，即 $f(x) = \max(0, x)$。

如果未声明参数 activation，默认函数是 **relu**。用于权重优化的求解器 $s$ 可以是：

- **lbfgs** – Broyden-Fletcher-Goldfarb-Shanno 算法，一种拟牛顿法；
- **sgd** – 随机梯度下降；
- **adam** – 一种基于随机梯度的优化器。

我们可以使用其他参数，例如，**hidden_layer_sizes**，其默认值为一个包含 100 个神经元的隐藏层。参数 *hidden_layer_sizes=(500, 400, 300, 200, 100)* 设置了五个隐藏层，分别包含从 500 到 100 个神经元。参数 **verbose = True** 显示训练处理步骤。

此命令有四个重要方法：

- **fit(X, y)** 返回使用样本 *X* 和目标值 *y* 训练的神经网络模型。
- **predict(D)** 返回基于输入数据 *D* 的预测值。
- **predict_proba(D)** 返回基于输入数据 *D* 的预测值的概率。
- **score(X,y)** 返回在 *X* 和 *y* 上的准确率。

```
>>> import sklearn.neural_network
>>> x = [[0, 0],
...       [0, 1],
...       [1, 0],
...       [1, 1]]
>>> y = [0, 1, 1, 0]
>>> NN = sklearn.neural_network.MLPClassifier(activation='tanh',
...       solver='lbfgs')
>>> NN.fit(x, y)
MLPClassifier(activation='tanh', alpha=0.0001, batch_size='auto',
beta_1=0.9,beta_2=0.999,early_stopping=False,epsilon=1e-08,
hidden_layer_sizes=(100,), learning_rate='constant',
learning_rate_init=0.001, max_iter=200, momentum=0.9,
n_iter_no_change=10, nesterovs_momentum=True, power_t=0.5,
random_state=None, shuffle=True,solver='lbfgs',tol=0.0001,
validation_fraction=0.1, verbose=False, warm_start=False)
>>> print('score:', NN.score(x, y))
score: 1.0
>>> print('predictions:', NN.predict(x))
predictions: [0 1 1 0]
>>>
```

### sklearn.neural_network.MLPRegressor()

返回一个基于多层感知器回归器的人工神经网络。除了 **predict_proba(D)** 之外，其参数和方法与命令 **sklearn.neural_network.MLPClassifier()** 类似。在这种情况下，方法 **score(X,y)** 返回 R 平方值，而不是准确率。

```
>>> import sklearn.neural_network
>>> x = [[0, 0],
...       [0, 1],
...       [1, 0],
...       [1, 1]]
>>> y = [0, 1, 1, 0]
>>> NN = sklearn.neural_network.MLPRegressor(activation='tanh',
...       solver='lbfgs')
>>> NN.fit(x, y)
MLPRegressor(activation='tanh', alpha=0.0001, batch_size='auto',
beta_1=0.9, beta_2=0.999, early_stopping=False, epsilon=1e-08,
hidden_layer_sizes=(100,), learning_rate='constant',
learning_rate_init=0.001, max_iter=200, momentum=0.9,
n_iter_no_change=10, nesterovs_momentum=True, power_t=0.5,
random_state=None, shuffle=True, solver='lbfgs', tol=0.0001,
validation_fraction=0.1, verbose=False, warm_start=False)
>>> print('score:', NN.score(x, y))
score: 0.9999988676278221
>>> print('predictions: \n', NN.predict(x))
predictions:
[3.50179813e-04 9.99600703e-01 9.99358686e-01 6.62589540e-04]
>>>
```

### sys.argv[ n ]

返回命令行参数编号 n 的字符串。在以下示例中，系统没有参数，因为它是在命令行中运行的。

```
>>> import sys
>>> sys.argv[0]
''
>>>
```

### time.process_time()

返回当前进程的处理时间，以秒为单位的浮点数。

```
>>> import time
>>> time.process_time()
1.244904
>>> time.process_time()-time.process_time()
-6.00000000172534e-06
>>>
```

## 参考文献

[1] Abdi, H., Edelman, H., Valentin, D., and Edelman, B. (1999). *神经网络*. 社会科学定量应用丛书第124号. 出版物.

[2] Abramovich, F., Barley, T. C., and Sapatinas, T. (2000). 小波分析及其统计应用. *皇家统计学会杂志D辑*, 49(1):1–29.

[3] Adams, J. B. (1999). 使用参数化前馈网络预测腌黄瓜产量. *应用统计学杂志*, 26:165–176.

[4] Addeh, A., Khormali, A., and Golilarz, N. A. (2018). 使用具有新训练算法和实用特征的RBF神经网络进行控制图模式识别. *ISA汇刊*, 79:202–216.

[5] Addrians, P. and Zanringe, D. (1996). *数据挖掘*. Addison-Wesley, 第2版.

[6] Aitkin, M. and Foxall, R. (2003). 使用多层感知器对人工神经网络进行统计建模. *统计与计算*, 13:227–239.

[7] Amari, S. (1993). 网络与混沌：统计与概率方面. 载于 *神经计算的数学方法*, 第1–39页. Chapman & Hall.

[8] Arminger, G. and Enache, D. (1996). 统计模型与人工神经网络. 载于 Bock, H.-H. and Polasek, W., 编辑, *数据分析与信息系统*, 第243–260页, 海德堡. Springer.

[9] Arminger, G., Enache, D., and Bonne, T. (1997). 分析信用风险数据：逻辑判别、分类树分析和前馈网络的比较. *计算统计学*, 12:293–310.

[10] Arminger, G. and Polozik, W. (1996). 数据分析与信息系统，统计与概念方法。分类数据分析与知识组织研究. 载于 *统计模型与神经网络*, 第7卷, 第243–260页. Springer.

[11] Asparoukhov, O. K. and Krzanowski, W. J. (2001). 二元变量判别程序的比较. *计算统计与数据分析*, 38:139–160.

[12] Bakker, B., Heskes, T., Neijt, J., and Kappen, B. (2004). 使用神经-贝叶斯方法改进Cox生存分析. *医学统计学*, 23(19):2989–3012.

[13] Balakrishnan, P. V. S., Cooper, M. C., Jacob, M., and Lewis, P. A. (1994). 使用无监督学习研究神经网络的分类能力：与k-means聚类的比较. *心理测量学*, 59(4):509–525.

[14] Balkin, S. D. and Ord, J. K. (2000). 单变量时间序列的自动神经网络建模. *国际预测杂志*, 16:509–515.

[15] Balkin, S. D. J. and Lim, D. K. J. (2000). 响应面方法的神经网络方法. *统计学通讯 - 理论与方法*, 29(9/10):2215–2227.

[16] Belue, L. M. and Bauer, K. W. (1999). 为单输出多层感知器设计实验. *统计计算与模拟杂志*, 64:301–332.

[17] Ben-David, S., Hrubeš, P., Moran, S., Shpilka, A., and Yehudayoff, A. (2019). 可学习性可能是不可判定的. *自然机器智能*, 1(1):44.

[18] Biganzoli, E., Baracchi, P., and Marubini, E. (1998). 用于分析删失生存数据的前馈神经网络：一种部分逻辑回归方法. *医学统计学*, 17:1169–1186.

[19] Biganzoli, E., Baracchi, P., and Marubini, E. (2002). 删失生存数据神经网络模型的通用框架. *神经网络*, 15:209–218.

[20] Bishop, C. M. (1995). *模式识别神经网络*. Clarendon Press, 牛津.

[21] Blake, A. P. and Kapetanios, G. (2003). 用于忽略非线性的径向基函数人工神经网络检验. *计量经济学杂志*, 6(2):357–373.

[22] Boll, D., Geomini, P. A. M. J., Brölmann, H. A. M., Sijmons, E. A., Heintz, P. M., and Mol, B. W. J. (2003). 附件肿块的术前评估：临床估计与临床预测规则的准确性比较. *国际妇产科杂志*, 110:519–523.

[23] Borges de Oliveira, F. (2017). *关于智能电表系统的隐私保护协议：智能电网中的安全与隐私*. 国际出版, Cham.

[24] Bose, N. K. and Liang, P. (1996). *神经网络基础：图、算法与应用*. McGraw-Hill Inc., 第2版.

[25] Bose, S. (2003). 多层统计分类器. *计算统计与数据分析*, 42:685–701.

[26] Bounds, D. G., Lloyd, P. J., and Mathew, B. G. (1990). 神经网络与其他模式识别方法在腰背疾病诊断中的比较. *神经网络*, 3:583–591.

[27] Braga, A. P., Ludemir, T. B., and Carvalho, A. C. P. L. F. (2000). *人工神经网络：理论与应用*. Editora LTC, 圣保罗.

[28] Brockett, P. H., Cooper, W. W., Golden, L. L., and Xia, X. (1997). 应用神经网络预测财产和因果保险公司破产的案例研究. *运筹学会杂志*, 48:1153–1162.

[29] Calôba, G. M., Calôba, L. P., and Saliby, E. (2002). 人工神经网络与“经典”技术合作预测澳大利亚啤酒销售系列的需求. *运筹研究*, 22(3):345–358.

[30] Calvo, R. (1997). 教育研究中的因子分析：人工神经网络视角. 载于 *PACES/SPICIS 97会议论文集*.

[31] Carvalho, L. V. (1997). *数据挖掘*. Editora Erika, 圣保罗.

[32] Carvalho, M. C. M., Dougherty, M. S., Fowkes, A. S., and Wardman, M. R. (1998). 预测出行需求：logit与人工神经网络方法的比较. *运筹学会杂志*, 49:717–722.

[33] Cha, S. M. and Chan, L. E. (2002). 将独立成分分析应用于金融因子模型. 载于 *智能数据工程与自动学习，IDEAL 2000，数据挖掘、金融工程与智能代理*, 第538–544页, 布鲁日. Springer.

[34] Chakraborthy, K., Mehrotra, K., Mohan, C. K., and Ranka, S. (1992). 使用神经网络预测多元时间序列的行为. *神经网络*, 5:961–970.

[35] Chan, L. W. and Cha, S. M. (2001). 金融中独立因子模型的选择. 载于 *第三届国际独立成分分析会议论文集*, 第161–166页.

[36] Cheng, B. and Titterington, D. M. (1994). 神经网络：从统计学角度的综述（附讨论）. *统计科学*, 9:2–54.

[37] Cheng, C. S. (1997). 用于控制图模式分析的神经网络方法. *国际生产研究杂志*, 35:667–697.

[38] Chester, M. (1993). *神经网络：教程*. Prentice Hall.

[39] Chiu, C. C., Yeh, S. J., and Chen, C. H. (2000). 使用神经网络的自组织动脉压力脉冲分类：理论考虑与临床适用性. *生物医学计算机*, 30(2):71–88.

[40] Chryssolouriz, G., Lee, M., and Ramsey, A. (1996). 神经网络模型的置信区间预测. *IEEE神经网络汇刊*, 7:229–232.

[41] Church, K. B. and Curram, S. P. (1996). 预测消费者支出：计量经济学与神经网络模型的比较. *国际预测杂志*, 12:255–267.

[42] Ciampi, A. and Etezadi-Amoli, J. (1985). 用于在协变量分析删失生存数据时检验比例风险和加速失效时间假设的通用模型. *统计学通讯A辑*, 14:651–667.

[43] Ciampi, A. and Lechevalier, Y. (1997). 作为神经网络构建模块的统计模型. *统计学通讯 - 理论与方法*, 26(4):991–1009.

[44] Ciampi, A. and Zhang, F. (2002). 训练反向传播人工神经网络的新方法：来自临床研究的十个数据集的经验评估. *医学统计学*, 21:1309–1330.

[45] Cigizoglu, H. K. (2003). 将ARIMA模型纳入人工神经网络流量预测. *环境计量学*, 14(4):417–427.

[46] Clausen, S. E. (1998). *应用对应分析：导论*. 社会科学定量应用丛书第121号. SAGE Publications.

[47] Comon, P. (1994). 独立成分分析，一个新概念？ *信号处理*, 3:287–314.

[48] Cooper, J. C. B. (1999). 人工神经网络与多元统计：来自经济学的应用. *应用统计学杂志*, 26:909–921.

[49] Copobianco, E. (2000). 神经网络与统计推断：寻求稳健高效的学习. *统计与数据分析杂志*, 32:443–445.

[50] Correia-Perpinan, M. A. (1997). 降维技术综述. 技术报告CS-96-09, 谢菲尔德大学.

[51] Coutinho, M., de Oliveira Albuquerque, R., Borges, F., García Villalba, L. J., and Kim, T.-H. (2018). 学习完美安全的密码学以保护与对抗性神经密码学的通信. *传感器*, 18(5).

## 参考文献

[52] Cox, T. and Cox, M. (2000). *多维标度，第二版*. Chapman & Hall/CRC 统计与应用概率专著. CRC Press.

[53] Cramer, H. (1939). 论通过某些傅里叶积分表示函数. *美国数学学会汇刊*, 46:191–201.

[54] Darmois, G. (1953). 随机关系的一般分析：线性因子分析的特别研究. *国际统计学会评论*, 21(1/2):2–8.

[55] De Veaux, R. D., Schweinsberg, J., Schumi, J., and Ungar, L. H. (1998). 通过非线性回归获得神经网络的预测区间. *技术计量学*, 40(4):273–282.

[56] Delichere, M. and Memmi, D. (2002a). 用于文本文档的神经因子分析. 载于 *自然语言自动处理*.

[57] Delichere, M. and Memmi, D. (2002b). 用于文档处理的神经降维. 载于 *欧洲人工神经网络研讨会*.

[58] Desai, V. S., Crook, J. N., and Overstreet, G. A. (1996). 在信用合作社环境中神经网络与线性评分模型的比较. *欧洲运筹学杂志*, 95:24–37.

[59] Diamantaras, K. I. and Kung, S. Y. (1996). *主成分神经网络：理论与应用*. Wiley.

[60] Donaldson, R. G. and Kamstra, M. (1996). 使用神经网络进行预测组合. *预测杂志*, 15:49–61.

[61] Draghici, S. and Potter, R. B. (2003). 使用神经网络预测HIV耐药性. *生物信息学*, 19(1):98–107.

[62] Dunteman, G. H. (1989). *主成分分析*. 社会科学定量应用丛书第69号. SAGE Publications.

[63] Ennis, M., Hinton, G., Naylor, D., Revow, M., and Tibshirani, R. (1998). 在GUSTO数据库上统计学习方法的比较. *医学统计学*, 17:2501–2508.

[64] Faraggi, D., LeBlanc, M., and Crowley, J. (2001). 使用回归树理解神经网络：应用于多发性骨髓瘤生存数据. *医学统计学*, 20:2965–2976.

[65] Faraggi, D. and Simon, R. (1995a). 作为统计分类模型的最大似然神经网络. *统计规划与推断杂志*, 46:93–104.

[66] Faraggi, D. and Simon, R. (1995b). 用于生存数据的神经网络模型. *医学统计学*, 14:73–82.

[67] Faraggi, D., Simon, R., Yaskily, E., and Kramar, A. (1997). 用于删失数据的贝叶斯神经网络模型. *生物计量学杂志*, 39:519–532.

[68] Faraway, J. and Chatfield, C. (1998). 使用神经网络进行时间序列预测：基于航空公司数据的比较研究. *应用统计学*, 47:231–250.

[69] Fausett, L. (1994). *神经网络基础：架构、算法与应用*. Prentice Hall.

[70] Finney, D. J. (1947). *概率单位分析：S形响应曲线的统计处理*. Macmillan, Oxford.

[71] Fiori, S. (2003). 独立成分分析技术概述及其在合成孔径雷达图像处理中的应用. *神经网络*, 16:453–467.

[72] Fisher, R. A. (1936). 多重测量在分类学问题中的应用. *优生学年鉴*, 7:179–188.

[73] Fletcher, D. and Goss, E. (1993). 使用神经网络进行预测：基于破产数据的应用. *信息与管理*, 24:159–167.

[74] Fox, J. (2000a). *多重与广义非参数回归*, 社会科学定量应用丛书第131卷. SAGE Publications.

[75] Fox, J. (2000b). *非参数简单回归*, 社会科学定量应用丛书第130卷. SAGE Publications.

[76] Ghiassi, M., Saidane, H., and Zimbra, D. K. (2005). 用于预测序列事件的动态人工神经网络模型. *国际预测杂志*, 21:341–362.

[77] Giannakopoulos, X., Karhunen, J., and Oja, E. (1999). 用于独立成分分析和盲源分离的神经算法实验比较. *国际神经网络系统杂志*, 9:99–114.

[78] Girolami, M. (1999). *自组织神经网络：独立成分分析与盲源分离*. Springer.

[79] Gnandesikan, R. (1991). *多元观测统计数据分析方法*. Wiley, 第二版.

[80] Gorr, W. L., Nagin, D., and Szczypula, J. (1994). 用于预测学生平均绩点的人工神经网络与统计模型的比较研究. *国际预测杂志*, 10:17–34.

[81] Groves, D. J., Smye, S. W., Kinsey, S. E., Richards, S. M., Chessells, J. M., Eden, O. B., and Basley, C. C. (1999). 用于儿童急性淋巴细胞白血病风险分层的Cox回归与神经网络的比较. *神经计算与应用*, 8:257–264.

[82] Gurney, K. (1997). *神经网络导论*. Taylor & Francis, Inc., Abingdon.

[83] Hammad, T. A., Abdel-Wahab, M. F., DeClaris, N., El-Sahly, A., El-Kady, N., and Strickland, G. T. (1996). 用于建模曼氏血吸虫病流行病学的神经网络使用评估. *皇家热带医学与卫生学会汇刊*, 90:372–376.

[84] Hanke, M., Halchenko, Y. O., Sederberg, P. B., Hanson, S. J., Haxby, J. V., and Pollmann, S. (2009). PyMVPA：用于fMRI数据多变量模式分析的Python工具箱. *神经信息学*, 7(1):37–53.

[85] Haykin, S. (1999). *神经网络：全面基础*. Prentice Hall, 第二版.

[86] Haykin, S. S. (2009). *神经网络与学习机器*. Pearson Education, Upper Saddle River, 第三版.

[87] Hertz, J., Krogh, A., and Palmer, R. G. (1991). *神经计算理论导论*. Addison-Wesley.

[88] Hill, T., Marquez, L., O'Connor, M., and Remus, W. (1994). 用于预测和决策的人工神经网络模型. *国际预测杂志*, 10:5–15.

[89] Hochreiter, S. and Schmidhuber, J. (1997). 长短期记忆. *神经计算*, 9(8):1735–1780.

[90] Hsu, A. L., Tang, S. L., and Halgamuge, S. K. (2003). 一种用于微阵列数据癌症类别发现和标记基因识别的无监督层次动态自组织方法. *生物信息学*, 19:2131–2140.

[91] Hubbard, B. B. (1998). *小波眼中的世界：一项数学技术诞生的故事，第二版*. Taylor & Francis.

[92] Hwang, J. T. G. and Ding, A. A. (1997). 人工神经网络的预测区间. *美国统计协会杂志*, 92:748–757.

[93] Hwarng, H. B. (2002). 检测AR(1)过程中的均值偏移. *决策科学研究所2002年年会论文集*, 第2395–2400页.

[94] Hyvärinen, A. (1999). 独立成分分析综述. *神经计算综述*, 2:94–128.

[95] Hyvärinen, A., Karhunen, J., and Oja, E. (2001). *独立成分分析*. Wiley, New York.

[96] Hyvärinen, A. and Oja, E. (2000). 独立成分分析：算法与应用. *神经网络*, 13:411–430.

[97] Insua, D. R. and Müller, P. (1998). *用于非参数回归的前馈神经网络*, 第181–193页. Springer, New York.

[98] Ishihara, S., Ishihara, K., Nagamashi, M., and Matsubara, Y. (1995). 使用自组织神经网络构建感性工程专家系统的自动构建器. *国际工业工效学杂志*, 15(1):13–24.

[99] Iyengar, S. S., Cho, E. C., and Phola, V. V. (2002). *小波网络基础与应用*. Chapman & Hall.

[100] Jackson, J. E. (1991). *主成分用户指南*. Wiley.

[101] Jordan, M. I. (1995). 为什么是逻辑函数？关于概率与神经网络的教程讨论. 报告9503, MIT计算认知科学.

[102] Jordan, M. I. and Jacobs, R. A. (1994). 专家层次混合模型与EM算法. *神经计算*, 6:181–214.

[103] Jutten, C. and Taleb, A. (2000). 源分离：从尘土到尘土. 载于 *ICA 2000会议论文集*.

[104] Kagan, A. M., Linnik, Y., and Rao, C. R. (1973). *数学统计中的表征问题*. Wiley.

[105] Kajitani, Y., Hipel, K. W., and Mcleod, A. I. (2005). 使用前馈神经网络预测非线性时间序列：加拿大猞猁数据的案例研究. *预测杂志*, 24(2):105–117.

[106] Kalbfleish, J. D. and Prentice, R. L. (2002). *失效数据的统计分析*. Wiley, 第二版.

[107] Karhunen, J., Oja, E., Wang, L., and Joutsensalo, J. (1997). 一类用于独立成分分析的神经网络. *IEEE神经网络汇刊*, 8:486–504.

[108] Kartalopoulos, S. V. (1996). *理解神经网络与模糊逻辑：基本概念与应用*. IEEE Press.

[109] Kasabov, N. K. (1996). *神经网络基础：模糊系统与知识工程*. MIT Press.

[110] Kiani, K. (2003). 论神经网络非线性检验的性能：来自G5国家的证据. *堪萨斯州立大学经济系*.

[111] Kim, S. H. and Chun, S. H. (1998). 使用双极预测数组进行分级预测：概率神经网络在股票市场指数中的应用. *国际预测杂志*, 14(3):323–337.

## 参考文献

[112] Kin, J. O. and Mueller, C. W. (1978). *因子分析导论*. 社会科学定量应用丛书第13卷. SAGE Publications.

[113] Kuan, C.-M. and White, H. (1994). 人工神经网络：计量经济学视角. *计量经济学评论*, 13:1–91.

[114] Lai, T. L. and Wong, S. P. S. (2001). 具有非线性时间序列应用的随机神经网络. *美国统计协会杂志*, 96:968–981.

[115] Laper, R. J. A., Dalton, K. J., Prager, R. W., Forsstrom, J. J., Selbmann, H. K., and Derom, R. (1995). 神经网络在影响出生体重的围产期变量排序中的应用. *斯堪的纳维亚临床与实验室研究杂志*, 55 (suppl 22):83–93.

[116] Lapuerta, P., Azen, S. P., and LaBree, L. (1995). 神经网络在预测冠状动脉疾病风险中的应用. *计算机与生物医学研究*, 28:38–52.

[117] Lebart, L. (1997). 对应分析与神经网络. 载于*第四届多维数据分析国际会议论文集*, 第47–58页. K. Fernandes Aquirre (编).

[118] Lee, H. K. H. (1998a). *神经网络的模型选择与模型平均*. 博士论文, 卡内基梅隆大学统计系.

[119] Lee, H. K. H. (2004). *基于神经网络的贝叶斯非参数方法*. 工业与应用数学学会.

[120] Lee, T. H. (2001). 回归模型中被忽略非线性的神经网络检验与非参数核检验. *非线性动力学与计量经济学研究*, 4.

[121] Lee, T. H., White, H., and Granger, C. W. J. (1993). 时间序列模型中被忽略非线性的检验. *计量经济学杂志*, 56:269–290.

[122] Lee, T. W. (1998b). *独立成分分析：理论与应用*. Kluwer Academic Publishers.

[123] Lee, T. W., Girolami, M., and Sejnowski, T. J. (1999). 使用扩展信息最大化算法进行混合亚高斯和超高斯源的独立成分分析. *神经计算*, 11:417–441.

[124] Lenard, M. J., Alam, P., and Madey, G. R. (1995). 神经网络与定性响应模型在审计师持续经营不确定性决策中的应用. *决策科学*, 26:209–226.

[125] Li, X., Ang, C. L., and Gray, R. (1999). 具有非线性时间序列应用的随机神经网络. *预测杂志*, 18:181–204.

[126] Liestol, K., Andersen, P. K., and Andersen, U. (1994). 生存分析与神经网络. *医学统计*, 13:1189–1200.

[127] Lippmann, R. (1988). 用于计算的神经网络. 载于*ICASSP-88，国际声学、语音与信号处理会议*, 第1–6页, Los Alamitos. IEEE Computer Society.

[128] Lippmann, R. P. (1989). 使用神经网络的模式分类. *IEEE通信杂志*, 11:47–64.

[129] Lippmann, R. P. (1991). 神经网络模式分类器的批判性概述. *信号处理神经网络*, 30:266–275.

[130] Lourenço, P. M. (1998). *结合统计方法与计算智能的短期电力负荷预测模型*. 博士论文, 里约热内卢天主教大学.

[131] Louzada-Neto, F. (1997). 用于可靠性与生存分析的扩展风险回归模型. *寿命数据分析*, 3:367–381.

[132] Louzada-Neto, F. (1999). 生命数据建模：一种图形化方法. *商业与工业应用随机模型*, 15:123–129.

[133] Louzada-Neto, F. and Pereira, B. B. (2000). 生存分析模型. *科学与健康集体*, 8(1):8–26.

[134] Lowe, D. (1999). 统计与神经网络：接口进展. 载于*径向基函数网络与统计*, 第65–95页. 牛津大学出版社.

[135] Machado, M. A. S., Souza, R. C., Caldeva, A. M., and Braga, M. J. F. (2002). 使用模糊神经网络进行电力预测. *海军研究*, 15:99–108.

[136] Mackay, D. J. C. (1992). *自适应方法的贝叶斯方法*. 博士论文, 加州理工学院.

[137] Maksimovic, R. and Popovic, M. (1999). 通过自动运动评估对四肢瘫痪进行分类. *医学工程与物理*, 21(5):313–327.

[138] Mangiameli, P., Chen, S. K., and West, D. (1996). SOM神经网络与层次聚类方法的比较. *欧洲运筹学杂志*, 93(2):402–417.

[139] Mariani, L., Coradin, D., Bigangoli, E., Boracchi, P., Marubini, E., Pillot, S., Salvadori, R., Veronesi, V., Zucali, R., and Rilke, F. (1997). 异时性对侧乳腺癌的预后因素：线性Cox回归模型及其人工神经网络扩展的比较. *乳腺癌研究与治疗*, 44:167–178.

[140] Markham, I. S. and Ragsdale, C. T. (1995). 结合神经网络与统计预测器解决判别分析中的分类问题. *决策科学*, 26:229–242.

[141] Martin, E. B. and Morris, A. J. (1999). 统计与神经网络. 载于*人工神经网络与多元统计*, 第195–258页. 牛津大学出版社.

[142] Mehrotra, K., Mohan, C. K., and Ranka, S. (1997). *人工神经网络基础*. MIT Press, Cambridge.

[143] Michie, D., Spiegelhalter, D. J., and Taylor, C. C., 编辑 (2009). *机器学习、神经与统计分类*. Overseas Press, New Delhi.

[144] Mingoti, S. A. and Lima, J. O. (2006). 比较SOM神经网络与模糊c均值、K均值及传统层次聚类算法. *欧洲运筹学杂志*, 174(3):1742–1759.

[145] Mitchell, T. M. (1997). *机器学习*. McGraw-Hill Inc., 第2版.

[146] Morettin, P. A. (1996). 从傅里叶到小波的真实序列分析. 载于*计算统计学论文集*, 第111–122页. Physica-Verlag.

[147] Morettin, P. A. (1997). 统计中的小波（教程文本）. 载于*第三届基于L1范数及相关方法的统计数据分析国际会议*, Neuchâtel. (www.ime.usp.br/ pam/papers.html).

[148] Murtagh, F. (1994). 神经网络及相关“大规模并行”统计方法：简要概述. *国际统计评论*, 62(3):275–288.

[149] Neal, R. M. (1996). *神经网络的贝叶斯学习*. Springer, New York.

[150] Nelder, J. A. and McCullagh, P. (1989). *广义线性模型*. CRC Press/Chapman & Hall, 第2版.

[151] Ng, S.-K. and McLachlan, G. J. (2007). 用于层次数据二元分类的混合专家网络扩展. *人工智能在医学中*, 41(1):57–67.

[152] Nguyen, T., Malley, R., Inkelis, S. K., and Kupperman, N. (2002). 使用人工神经网络与逻辑回归分析比较儿科脑膜炎球菌疾病不良结局的预测模型. *临床流行病学杂志*, 55:687–695.

[153] Nicole, S. (2000). 用于主成分提取的前馈神经网络. *计算统计与数据分析*, 33:425–437.

[154] Ohno-Machado, L. (1997). Cox比例风险模型与人工神经网络在医学预后中的比较. *生物医学中的计算机*, 27:55–65.

[155] Ohno-Machado, L., Walker, M. G., and Musen, M. A. (1995). 用于生存分析的层次神经网络. 载于*第八届世界医学信息大会*, Vancouver.

[156] Orr, M. J. L. (1996). 径向基函数网络导论. 技术报告, 爱丁堡大学自适应与神经计算研究所. (www.anc.ed.ac.uk/ mjo/papers/intro.ps).

[157] Ottenbacher, K. J., Smith, P. M., Illig, S. B., Limm, E. T., Fiedler, R. C., and Granger, C. V. (2001). 比较逻辑回归与神经网络预测中风患者再入院. *临床流行病学杂志*, 54:1159–1165.

[158] Paige, R. L. and Butler, R. W. (2001). 神经网络中的贝叶斯推断. *生物计量学*, 88(3):623–641.

[159] Park, Y. R., Murray, T. J., and Chen, C. (1994). 使用分层感知器神经网络预测太阳黑子. *IEEE神经网络汇刊*, 7(2):501–505.

[160] Patazopoulos, D., P. P. K., Pauliakis, A., Iokim-liossi, A., and Dimopoulos, M. A. (1998). 静态细胞术与神经网络在下尿路病变鉴别中的应用. *泌尿学*, 51(6):946–950.

[161] Patterson, D. W. (1998). *人工神经网络：理论与应用*. Prentice Hall, Upper Saddle River.

[162] Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., and Duchesnay, E. (2011). Scikit-learn：Python中的机器学习. *机器学习研究杂志*, 12:2825–2830.

[163] Peng, F., Jacobs, R. A., and Tanner, M. A. (1996). 混合专家模型与层次混合专家模型中的贝叶斯推断及其在语音识别中的应用. *美国统计协会杂志*, 91:953–960.

[164] Pereira, B. B., Rao, C. R., Oliveira, R. L., and Nascimento, E. M. (2010). 结合无监督与监督神经网络在伽马射线暴聚类分析中的应用. *数据科学杂志*, 8(2):327–338.

[165] Pereira, B. d. B. and R., R. C. (2005). 生存分析神经网络. *学习与非线性模型 - 巴西神经网络学会杂志*, 2(2):50–60.

## 参考文献

[166] Picton, P. (2000). *神经网络*. Palgrave Macmillan, London, 第2版.

[167] Pino, R., de la Fuente, D., Parreno, J., and Pviore, P. (2002). 人工神经网络在非平稳、不可逆时间序列预测中的应用. *Qiiestiiio*, 26:461–482.

[168] Poli, I. and Jones, R. D. (1994). 一种用于预测的神经网络模型. *美国统计协会杂志*, 89(425):117–121.

[169] Portugal, M. S. (1995). 神经网络与真实序列方法：一项预测练习. *巴西经济学杂志*, 49:611–629.

[170] Prybutok, V. R., Sanford, C. C., and Nam, K. T. (1994). 神经网络与休哈特$\bar{X}$控制图应用的比较. *经济质量控制*, 9:143–164.

[171] Qi, M. and Maddala, G. S. (1999). 经济因素与股票市场：一个新的视角. *预测杂志*, 18:151–166.

[172] Rao, C. R. (1949). 关于多特征判别中出现的一些问题. *Sankya*, 9:343–365.

[173] Raposo, C. M. (1992). *神经网络在时间序列预测中的应用*. 博士论文, COPPE - 里约热内卢联邦大学.

[174] Raudys, Š. (2001). *统计与神经分类器：一种集成设计方法*. Springer, London.

[175] Raza, M. Q. and Khosravi, A. (2015). 基于人工智能的智能电网和建筑负荷需求预测技术综述. *可再生与可持续能源评论*, 50:1352–1372.

[176] Ripley, B. D. (1994). 神经网络及相关分类方法（附讨论）. *皇家统计学会杂志B辑*, 56:409–456.

[177] Ripley, B. D. (1996). *模式识别与神经网络*. 剑桥大学出版社.

[178] Ripley, B. D. and Ripley, R. M. (1998). 人工神经网络：医学前景. 载于《生存分析中的神经网络统计方法》. Landes Biosciences Publishing.

[179] Ripley, R. M. (1998). *用于乳腺癌预后的神经网络模型*. 博士论文. 牛津大学工程科学系. (www.stats.ox.ac.uk/ ruth/index.html).

[180] Rojas, R. (1996). *神经网络：系统性导论*. Springer.

[181] Rowe, D. B. (2003). *多元贝叶斯统计模型用于源分离与信号解混*. Chapman & Hall/CRC.

[182] Rozenthal, M. (1997). *使用人工神经网络研究精神分裂症的神经心理学方面*. 精神病学博士, 里约热内卢联邦大学.

[183] Rozenthal, M., Engelhart, E., and Carvalho, L. A. V. (1998). 自适应共振理论在寻找精神分裂症神经心理学模式中的应用. 系统与计算机科学技术报告, COPPE - 里约热内卢联邦大学.

[184] Santos, A. M. (2003). *神经网络与分类树在少菌型肺结核诊断中的应用*. 博士论文, 里约热内卢联邦大学.

[185] Santos, A. M., Seixas, J. M., Pereira, B. B., Medronho, R. A., Campos, M. R., and Calôba, L. P. (2005). 使用人工神经网络和逻辑回归预测甲型肝炎. *巴西流行病学杂志*, 8(2):117–126.

[186] Santos, A. M., Seixas, J. M., Pereira, B. B., Mello, F. C. Q., and Kritski, A. (2006). 神经网络：预测涂片阴性肺结核的应用. 载于《健康科学统计方法进展：应用于癌症与艾滋病研究、基因组序列与生存分析》, 第279–292页. Springer.

[187] Sarle, W. S. (1994). 神经网络与统计模型. 载于《第19届SAS用户组国际会议论文集》. (http://citeseer.nj.nec.com/sarle94neural.html).

[188] Sarle, W. S. (1996). 神经网络与统计术语.

[189] Schumacher, M., Roßner, R., and Vach, W. (1996). 神经网络与逻辑回归. 第一部分. *计算统计与数据分析*, 21:661–682.

[190] Schwarzer, G., Vach, W., and Schumacher, M. (2000). 关于人工神经网络在肿瘤学预后和诊断分类中的误用. *医学统计*, 19:541–561.

[191] Shamseldin, D. Y. and O'Connor, K. M. (2001). 一种用于更新河流流量预测的非线性神经网络技术. *水文学与地球系统科学*, 5:577–597.

[192] Silva, A. B. M., Portugal, M. S., and Cechim, A. L. (2001). 人工神经网络与敏感性分析：在巴西进口需求中的应用. *应用经济学*, 5:645–693.

[193] Silva, I. N. d., Hernane Spatti, D., Andrade Flauzino, R., Liboni, L. H. B., and dos Reis Alves, S. F. (2017). *人工神经网络：实践课程*. Springer International Publishing, Cham.

[194] Smith, A. E. (1994). 使用神经计算的X-bar和R控制图. *国际生产研究杂志*, 32:277–286.

[195] Smith, M. (1993). *用于统计建模的神经网络*. Van Nostrand Reinhold.

[196] Specht, D. F. (1991). 一种通用回归神经网络. *IEEE神经网络汇刊*, 2(6):568–576.

[197] Specht, D. F. (1998). 用于分类、映射或联想记忆的概率神经网络. 载于《国际神经网络会议论文集》, 第1卷, 第525–532页.

[198] Stegemann, J. A. and Buenfeld, N. R. (1999). 回归问题基本神经网络术语表. *神经计算与应用*, 8(4):290–296.

[199] Stern, H. S. (1996). 应用统计中的神经网络（附讨论）. *技术计量学*, 38:205–220.

[200] Stone, J. V. (2004). *独立成分分析：教程导论*. MIT Press, Cambridge.

[201] Stone, J. V. and Porril, J. (1998). 独立成分分析与投影追踪：教程导论. 技术报告, 谢菲尔德大学心理学系.

[202] Sun, K. T. and Lai, Y. S. (2002). 将神经网络技术应用于因子分析. 载于《中华民国国家科学委员会会议论文集》, 第12卷, 第19–30页.

[203] Swanson, N. R. and White, H. (1995). 使用线性模型和人工神经网络评估期限结构信息的模型选择方法. *商业与经济统计杂志*, 13(3):265–75.

[204] Swanson, N. R. and White, H. (1997). 使用灵活与固定规范以及线性与非线性计量经济模型预测经济时间序列. *国际预测杂志*, 13(4):439–461.

[205] Terasvirta, T., Dijk, D. V., and Medeiros, M. C. (2005). 用于预测宏观经济时间序列的线性模型、平滑转换自回归和神经网络：重新审视. *国际预测杂志*, 21:755–774.

[206] Terasvirta, T., Lin, C. F., and Granger, C. W. J. (1993). 神经网络线性性检验的功率特性. *时间序列分析杂志*, 14:209–220.

[207] Tibshirani, R. (1996). 神经网络模型某些误差估计的比较. *神经计算*, 8:152–163.

[208] Titterington, D. M. (2004). 神经网络及相关模型的贝叶斯方法. *统计科学*, 19(1):128–139.

[209] Tkacz, G. (2002). 加拿大GDP增长的神经网络预测. *国际预测杂志*, 17:57–69.

[210] Tseng, F.-M., Yu, H.-C., and Tzeng, G.-H. (2002). 结合神经网络模型与季节性时间序列ARIMA模型. *技术预测与社会变革*, 69(1):71–87.

[211] Tu, J. V. (1996). 使用人工神经网络与逻辑回归预测医疗结果的优缺点. *临床流行病学杂志*, 49:1225–1231.

[212] Tura, B. R. (2001). 数据挖掘在医学中的应用. 硕士论文, 医学院, 里约热内卢联邦大学.

[213] Vach, W., Robner, R., and Schumacher, M. (1996). 神经网络与逻辑回归. 第二部分. *计算统计与数据分析*, 21:683–701.

[214] Venkatachalam, A. R. and Sohl, J. E. (1999). 一个智能模型选择与预测系统. *预测杂志*, 18:167–180.

[215] Vuckovic, A., Radivojevic, V., Chen, A. C. N., and Popovic, D. (2002). 通过人工神经网络从EEG自动识别警觉性和嗜睡性. *医学工程与物理*, 24(5):349–360.

[216] Warner, B. and Misra, M. (1996). 将神经网络理解为统计工具. *美国统计学家*, 50:284–293.

[217] Weller, S. and Romney, A. K. (1990). *度量标度：对应分析*. 社会科学定量应用系列第75号. SAGE Publications.

[218] West, D. (2000). 神经网络信用评分模型. *计算机与运筹学*, 27:1131–1152.

[219] White, H. (1989a). 人工神经网络中的学习：统计视角. *神经计算*, 1(4):425–464.

[220] White, H. (1989b). 神经网络学习与统计. *AI专家*, 4(12):48–52.

[221] White, H. (1989c). 单隐藏层前馈网络模型学习的一些渐近结果. *美国统计协会杂志*, 84(408):1003–1013.

[222] White, H. (1996). 使用人工神经网络的参数统计估计. 载于《神经网络的数学视角》, 第719–775页. L Erlbaum Associates.

## 参考文献

[223] Wilde, D. (1997). *神经网络模型*. Springer, 第2版.

[224] Wold, H. (1938). *平稳时间序列分析研究*. Almquist & Wiksells, 斯德哥尔摩.

[225] Wu, C. H. and McLarty, J. W. (2000). *神经网络与基因组信息学*. Elsevier.

[226] Xiang, A., Lapuerta, P., Ryutov, Buckley, J., and Azen, S. (2000). 神经网络方法与Cox回归在删失生存数据分析中的性能比较. *计算统计与数据分析*, 34:243–257.

[227] Xiao, H., Rasul, K., and Vollgraf, R. (2017). Fashion-MNIST：一个用于机器学习算法基准测试的新型图像数据集.

[228] Yang, Z., Platt, M. B., and Platt, H. D. (1999). 概率神经网络在破产预测中的应用. *商业研究杂志*, 44(2):67–74.

[229] Zhang, G., Patuwo, B. E., and Hu, M. Y. (1998). 人工神经网络预测：技术现状. *国际预测杂志*, 14:35–62.

[230] Zhang, G. P. (2007). 避免神经网络研究中的陷阱. *IEEE系统、人与控制论汇刊 - C部分：应用与评论*, 37(1):3–16.

[231] Zhang, Q. and Benveniste, A. (1992). 小波网络. *IEEE神经网络汇刊*, 3(6):889–898.

## Taylor & Francis

Taylor & Francis 集团

http://taylorandfrancis.com

## 索引

- 激活函数, 6
- 任意函数, 15
- 人工
    - 智能, 2, 3
    - 神经网络, 1, 4, 5, 7, 71
    - 神经元, 5, 7
- 反向传播, 18, 33, 171, 172
- 布尔函数, 15
- 大脑, 4, 6
- 删失, 151
- 连续函数, 15
- 决策树, 143
- 特征值, 19, 89
- 特征向量, 89
- 训练周期, 17
- 前馈网络, 8
    - 多层, 8
    - 单层, 8
- 风险函数, 151
- 隐藏层, 7, 18
- 输入层, 7
- Kohonen自组织映射, 78
- 层, 7, 8, 17, 18
- 线性阈值单元, 19
- 多层, 8, 15, 18
- 神经元, 4, 7, 8
- 输出层, 7
- 过拟合, 17, 140
- Parzen, 139
- Python
    - 分类, 58, 60, 147
    - 命令, 183
    - 交叉验证, 60, 147
    - 外部命令, 188
    - Fashion, 122
    - 拟合, 56, 150
    - 广义回归神经网络, 148
    - 手写数字数据集, 121
    - 安装, 28
    - 记忆, 64
    - 神经网络, 56
    - 概率神经网络, 147
    - 回归, 56, 148
    - 自组织, 121
    - 标准库, 183
    - 股票市场, 177
- 循环网络, 8
- 强化学习, 12
- 自组织, 12, 78
- 单层, 8
- 监督学习, 12, 15, 18, 70
- 补充材料, 178
- 生存函数, 151
- 时间序列, 158, 179
- 拓扑有序映射, 78
- 不可判定, 2
- 无监督学习, 12, 37, 67, 70
- 异或, 33