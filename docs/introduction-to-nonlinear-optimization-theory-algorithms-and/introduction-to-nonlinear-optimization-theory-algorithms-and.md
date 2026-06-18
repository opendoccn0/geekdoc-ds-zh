

# 非线性优化导论

理论、算法及Python与MATLAB应用

第二版

Amir Beck

MOS-SIAM优化系列丛书

# MOS-SIAM优化系列丛书

本系列丛书由数学优化学会与工业与应用数学学会联合出版。丛书包括研究专著、应用书籍、各级教材以及教程。丛书中的书籍不仅需具备高科学质量，还必须促进对优化理论的理解与实践。同时，书籍必须表述清晰，并针对目标读者具备适当的深度。

# 主编

Jesús De Loera
加州大学戴维斯分校

# 编委会

Gennadiy Averkov，马格德堡奥托·冯·格里克大学
Amitabh Basu，约翰斯·霍普金斯大学
Maryam Fazel，华盛顿大学
Serge Gratton，法国国立高等电信工程师学院
Fatma Kılınç-Karzan，卡内基梅隆大学

Simge Küçükyavuz，西北大学
Andrea Lodi，蒙特利尔理工学院
Rekha Thomas，华盛顿大学
Stephen J. Wright，威斯康星大学

# 系列丛书书目

Beck, Amir, *非线性优化导论：理论、算法及Python与MATLAB应用，第二版*
Nie, Jiawang, *矩与多项式优化*
Cartis, Coralia, Gould, Nicholas I. M., and Toint, Philippe L., *非凸优化算法的评估复杂性：理论、计算与展望*
Cui, Ying and Pang, Jong-Shi, *现代非凸非光滑优化*
Shapiro, Alexander, Dentcheva, Darinka, and Ruszczyński, Andrzej, *随机规划讲座：建模与理论，第三版*
Delfour, Michel C., *优化与Hadamard半微分学导论，第二版*
Campi, Marco C. and Garatti, Simone, *情景方法导论*
Beck, Amir, *优化中的一阶方法*
Terlaky, Tamás, Anjos, Miguel F., and Ahmed, Shabbir, editors, *工程应用优化的进展与趋势*
Todd, Michael J., *最小体积椭球：理论与算法*
Bienstock, Daniel, *电力传输系统级联与脆弱性：运筹学视角*
Koch, Thorsten, Hiller, Benjamin, Pfetsch, Marc E., and Schewe, Lars, editors, *评估天然气网络容量*
Corberán, Ángel and Laporte, Gilbert, *弧路由：问题、方法与应用*
Toth, Paolo and Vigo, Daniele, *车辆路由：问题、方法与应用，第二版*
Beck, Amir, *非线性优化导论：理论、算法及MATLAB应用*
Attouch, Hedy, Buttazzo, Giuseppe, and Michaille, Gérard, *Sobolev与BV空间中的变分分析：在偏微分方程与优化中的应用，第二版*
Shapiro, Alexander, Dentcheva, Darinka, and Ruszczyński, Andrzej, *随机规划讲座：建模与理论，第二版*

Locatelli, Marco and Schoen, Fabio, *全局优化：理论、算法与应用*
De Loera, Jesús A., Hemmecke, Raymond, and Köppe, Matthias, *离散优化理论中的代数与几何思想*
Blekherman, Grigory, Parrilo, Pablo A., and Thomas, Rekha R., editors, *半定优化与凸代数几何*
Delfour, M. C., *优化与半微分学导论*
Ulbirch, Michael, *函数空间中变分不等式与约束优化问题的半光滑牛顿方法*
Biegler, Lorenz T., *非线性规划：概念、算法及在化工过程中的应用*
Shapiro, Alexander, Dentcheva, Darinka, and Ruszczyński, Andrzej, *随机规划讲座：建模与理论*
Conn, Andrew R., Scheinberg, Katya, and Vicente, Luis N., *无导数优化导论*
Ferris, Michael C., Mangasarian, Olvi L., and Wright, Stephen J., *基于MATLAB的线性规划*
Attouch, Hedy, Buttazzo, Giuseppe, and Michaille, Gérard, *Sobolev与BV空间中的变分分析：在偏微分方程与优化中的应用*
Wallace, Stein W. and Ziemba, William T., editors, *随机规划的应用*
Grötschel, Martin, editor, *最锋利的切割：Manfred Padberg及其工作的影响*
Renegar, James, *凸优化内点法的数学视角*
Ben-Tal, Aharon and Nemirovski, Arkadi, *现代凸优化讲座：分析、算法与工程应用*
Conn, Andrew R., Gould, Nicholas I. M., and Toint, Philippe L., *信赖域方法*

# 非线性优化导论

理论、算法及Python与MATLAB应用

第二版

**Amir Beck**
特拉维夫大学
以色列特拉维夫

工业与应用数学学会
费城

数学优化学会
费城

版权所有 © 2023 工业与应用数学学会
10 9 8 7 6 5 4 3 2 1

保留所有权利。本书在美国印刷。未经出版商书面许可，不得以任何方式复制、存储或传播本书的任何部分。如需信息，请致函：Society for Industrial and Applied Mathematics, 3600 Market Street, 6th Floor, Philadelphia, PA 19104-2688 USA。

出版商、作者及其雇主不保证本卷所含程序无任何明示或暗示的错误。它们不应被视为解决可能因错误解答而导致人身或财产伤害的问题的唯一依据。如果程序以这种方式使用，风险由用户自行承担，出版商、作者及其雇主对任何此类误用不承担任何责任。

本书中可能使用商标名称，而未包含商标符号。这些名称仅在编辑语境中使用；无意侵犯任何商标。

出版总监 Kivmars H. Bowling
执行编辑 Elizabeth Greenspan
策划编辑 Paula Callaghan
组稿编辑 Rose Kolassiba
执行编辑 Kelly Thomas
制作编辑 Louis R. Primus
文字编辑 Susan Fleshman
制作经理 Donna Witzleben
制作协调员 Cally A. Shrader
排版 Cheryl Hufnagle
平面设计师 Doug Smock

# 美国国会图书馆编目出版数据

名称：Beck, Amir, 作者。
题名：非线性优化导论：理论、算法及Python与MATLAB应用 / Amir Beck，以色列特拉维夫大学。
版本说明：第二版。| 费城：工业与应用数学学会，[2023] | 系列：MOS-SIAM优化系列丛书 | 包含参考文献和索引。| 摘要：“本书是优化领域的现代导论。其目标是提供非线性优化的理论与算法基础，并展示来自应用科学不同领域的多种应用”——由出版商提供。
标识符：LCCN 2023009070 (印刷版) | LCCN 2023009071 (电子书) | ISBN 9781611977615 (平装) | ISBN 9781611977622 (电子书)
主题：LCSH：数学优化。| 非线性理论。| MATLAB。| AMS：泛函分析 – 泛函分析的杂项应用 – 在优化、凸分析、数学规划、经济学中的应用。| 变分法与最优控制；优化 – 最优性条件 – 非上述类别，但属于本节。
分类：LCC QA402.5 .B4224 2023 (印刷版) | LCC QA402.5 (电子书) | DDC 515/.642–dc23/eng/20230531
LC记录可访问 https://lccn.loc.gov/2023009070
LC电子书记录可访问 https://lccn.loc.gov/2023009071

siam 是注册商标。

Mathematical Optimization Society 是注册商标。

献给
我的妻子 Nili
我的女儿们 Noy 和 Vered
我的父母 Nili 和 Itzhak

# 目录

前言

xi

1 数学预备知识

1

1.1 空间 $\mathbb{R}^n$

1

1.2 空间 $\mathbb{R}^{m \times n}$

2

1.3 内积与范数

2

1.4 特征值与特征向量

4

1.5 基本拓扑概念

6

习题

9

答案与解答

11

2 无约束优化的最优性条件

13

2.1 全局与局部最优解

13

2.2 矩阵分类

17

2.3 二阶最优性条件

23

2.4 全局最优性条件

30

2.5 二次函数

31

习题

33

答案与解答

37

3 最小二乘法

43

3.1 超定方程组的“解”

43

3.2 数据拟合

45

3.3 正则化最小二乘法

47

3.4 去噪

49

3.5 非线性最小二乘法

51

3.6 圆拟合

52

5 牛顿法

95

5.1 纯牛顿法

95

#### 10.3 正交回归

10.3 正交回归

## 前言

**第二版前言：** 第二版在第一版的基础上进行了两项重大改进。

1.  在现有MATLAB代码的基础上增加了Python代码，以阐释和展示非线性优化算法及应用的不同方面。自第一版出版以来，Python已成为科学计算领域的主流软件语言之一，并被广泛应用于众多领域，尤其是数据科学领域。对实现感兴趣的读者可以选择参考MATLAB或Python代码，这些代码有时是逐字并列呈现的。新增的关于Python模块CVXPY的章节（第8.5节）描述了如何使用Python求解凸优化问题。
2.  新版包含了超过90道新习题。在总共250道习题中，为许多习题添加了最终答案，并在章节末尾提供了超过70道完整详细的解答，从而有效地提供了更多阐释非线性优化理论和技术的示例。标有（○）的习题附有最终答案，标有（●）的习题附有完整解答。

希望新版本能帮助读者在探索非线性优化这个迷人世界的旅程中受益。

我要感谢Dror Pan审阅本书并提出了极具帮助的意见。

**第一版前言：** 本书源于这样一个理念：优化训练应包含三个基本组成部分：坚实的理论和算法基础、熟悉各种应用，以及将理论和算法应用于实际“现实”问题的能力。本书旨在成为此类广泛训练的基础。本书对非线性优化主要概念的数学推导是严谨的，并特别努力使证明尽可能简单。结果是逐步呈现的，并辅以许多说明性示例。由于目标不是提供百科全书式的概述，因此重点放在最有用和最重要的概念上。理论辅以来自信号处理、经济学和定位等不同科学领域的众多应用讨论。还介绍和研究了一些基本算法，以提供对优化这一重要方面的初步了解。许多主题通过MATLAB程序进行演示，理想情况下，感兴趣的读者会从能够亲自解决问题的能力中获得满足感。本书包含一些与其他经典教科书相比处理方式不同的主题。以下是一些不太常见的议题示例。

-   对平稳性的处理是全面的，并讨论了在稀疏约束下这一重要概念。
-   在信赖域子问题的背景下讨论并说明了“隐藏凸性”的概念。
-   探索并使用了MATLAB工具箱CVX。
-   研究并使用了梯度映射及其性质来分析梯度投影方法。
-   使用下降方向方法处理了二阶必要最优性条件。
-   从理论和算法上研究了圆拟合、切比雪夫中心、费马-韦伯问题、去噪、聚类、总体最小二乘和正交回归等应用，阐释了对偶性等概念。使用MATLAB程序展示了如何实现这些理论。

本书面向具有高等微积分和线性代数基础背景的学生和研究人员，但不要求具备优化理论的先验知识。本书包含超过170道习题，可用于加深对材料的理解。全书描述的MATLAB函数可在 www.siam.org/books/mo19 找到。

本书的纲要如下。**第1章**回顾了理解本书数学推导所必需的一些线性代数和微积分中的重要概念。**第2章**重点讨论光滑无约束问题的局部和全局最优性条件。同时介绍了二次函数及其基本性质。**第3章**介绍并研究了线性和非线性最小二乘问题。讨论了数据拟合、去噪和圆拟合等多种应用。**第4章**介绍并研究了梯度法。本章还讨论了下降方向方法和各种步长策略。考虑了缩放梯度法和阻尼高斯-牛顿法等扩展方法。建立了梯度法与求解费马-韦伯问题的魏茨菲尔德方法之间的联系。**第5章**讨论了牛顿法。**第6章和第7章**的主题是凸集和凸函数及其基本性质。**第8章**介绍了凸优化问题，其中也包括各种应用以及CVX演示。**第9章**重点讨论与凸集上优化问题相关的几个重要主题：平稳性、梯度映射和梯度投影方法。本章最后讨论了稀疏约束问题的结果，阐明了当基础集合非凸时所获得的不同类型的结果。**第10章**的主题是从分离定理和择一定理推导KKT最优性条件，其中仅考虑线性约束问题。**第11章**讨论了将KKT条件扩展到具有非线性约束的问题，其中也考虑了二阶必要条件。研究了这些条件在信赖域和总体最小二乘问题中的应用。本书以**第12章**关于对偶性的讨论结束。在凸性假设下建立了强对偶性。本章还包括大量的示例、应用和MATLAB演示。

我要感谢Dror Pan和Luba Tetruashvili审阅本书并提出了有益的意见。与SIAM工作人员合作非常愉快，特别是Bruce Bailey、Elizabeth Greenspan、Sara Murphy、Gina Rinelli和Kelly Thomas。

## 第1章
### 数学预备知识

在这一简短的章节中，我们将回顾微积分、线性代数和拓扑学中的一些重要概念和结果，这些将在全书中频繁使用。本章绝非对这些主题的全面论述，感兴趣的读者可以在高等微积分和线性代数的书籍中找到更多材料。

#### 1.1 空间 $\mathbb{R}^n$

向量空间 $\mathbb{R}^n$ 是由实分量组成的 $n$ 维列向量的集合，其上定义了逐分量加法运算

$$\begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix} + \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix} = \begin{pmatrix} x_1 + y_1 \\ x_2 + y_2 \\ \vdots \\ x_n + y_n \end{pmatrix}$$

以及标量-向量乘法

$$\lambda \begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix} = \begin{pmatrix} \lambda x_1 \\ \lambda x_2 \\ \vdots \\ \lambda x_n \end{pmatrix},$$

其中上述 $x_1, x_2, \ldots, x_n, \lambda$ 是实数。全书我们将主要关注 $\mathbb{R}^n$ 上的问题，尽管在少数情况下会考虑其他向量空间。我们将 $\mathbb{R}^n$ 的标准基记为 $\mathbf{e}_1, \mathbf{e}_2, \ldots, \mathbf{e}_n$，其中 $\mathbf{e}_i$ 是第 $i$ 个分量为1而其他分量为0的 $n$ 长度列向量。全1和全0的列向量将分别记为 $\mathbf{e}$ 和 $\mathbf{0}$，向量的长度将从上下文中明确。

##### $\mathbb{R}^n$ 的重要子集

*非负象限*是 $\mathbb{R}^n$ 中所有分量非负的向量组成的子集，记为 $\mathbb{R}^n_+$：

$$\mathbb{R}^n_+ = \{(x_1, x_2, \ldots, x_n)^T : x_1, x_2, \ldots, x_n \geq 0\}.$$

类似地，*正象限*由 $\mathbb{R}^n$ 中所有分量均为正的向量组成，记作 $\mathbb{R}^n_{++}$：

$$\mathbb{R}^n_{++} = \{(x_1, x_2, \dots, x_n)^T : x_1, x_2, \dots, x_n > 0\}.$$

对于给定的 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，$\mathbf{x}$ 和 $\mathbf{y}$ 之间的*闭线段*是 $\mathbb{R}^n$ 的一个子集，记作 $[\mathbf{x}, \mathbf{y}]$，定义为

$$[\mathbf{x}, \mathbf{y}] = \{\mathbf{x} + \alpha(\mathbf{y} - \mathbf{x}) : \alpha \in [0, 1]\}.$$

*开线段* $(\mathbf{x}, \mathbf{y})$ 类似地定义为

$$(\mathbf{x}, \mathbf{y}) = \{\mathbf{x} + \alpha(\mathbf{y} - \mathbf{x}) : \alpha \in (0, 1)\}$$

当 $\mathbf{x} \neq \mathbf{y}$ 时；当 $\mathbf{x} = \mathbf{y}$ 时，它是空集 $\emptyset$。*单位单纯形*，记作 $\Delta_n$，是 $\mathbb{R}^n$ 的一个子集，包含所有分量非负且和为 1 的向量：

$$\Delta_n = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{x} \geq 0, \mathbf{e}^T \mathbf{x} = 1\}.$$

## 1.2 空间 $\mathbb{R}^{m \times n}$

所有 $m \times n$ 阶实值矩阵的集合记作 $\mathbb{R}^{m \times n}$。一些将频繁使用的特殊矩阵包括 $n \times n$ 单位矩阵，记作 $\mathbf{I}_n$，以及 $m \times n$ 零矩阵，记作 $\mathbf{0}_{m \times n}$。当维度从上下文中可以明确时，我们将经常省略这些矩阵的下标。

#### 1.3 内积与范数

##### 内积

我们从*内积*的正式定义开始。

**定义 1.1（内积）。** $\mathbb{R}^n$ 上的一个内积是一个映射 $\langle \cdot, \cdot \rangle : \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R}$，具有以下性质：

1.  *（对称性）* 对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，$\langle \mathbf{x}, \mathbf{y} \rangle = \langle \mathbf{y}, \mathbf{x} \rangle$。
2.  *（可加性）* 对于任意 $\mathbf{x}, \mathbf{y}, \mathbf{z} \in \mathbb{R}^n$，$\langle \mathbf{x}, \mathbf{y} + \mathbf{z} \rangle = \langle \mathbf{x}, \mathbf{y} \rangle + \langle \mathbf{x}, \mathbf{z} \rangle$。
3.  *（齐次性）* 对于任意 $\lambda \in \mathbb{R}$ 和 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，$\langle \lambda \mathbf{x}, \mathbf{y} \rangle = \lambda \langle \mathbf{x}, \mathbf{y} \rangle$。
4.  *（正定性）* 对于任意 $\mathbf{x} \in \mathbb{R}^n$，$\langle \mathbf{x}, \mathbf{x} \rangle \geq 0$，且 $\langle \mathbf{x}, \mathbf{x} \rangle = 0$ 当且仅当 $\mathbf{x} = \mathbf{0}$。

**例 1.2。** 也许最广泛使用的内积是所谓的*点积*，定义为

$$\langle \mathbf{x}, \mathbf{y} \rangle = \mathbf{x}^T \mathbf{y} = \sum_{i=1}^n x_i y_i \text{ for any } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n.$$

由于这在某种意义上是“标准”内积，除非明确说明，否则我们将默认假设底层内积是点积。■

**例 1.3。** 点积并非 $\mathbb{R}^n$ 上唯一可能的内积。例如，令 $\mathbf{w} \in \mathbb{R}^n_{++}$。那么很容易证明以下加权点积也是一个内积：

$$\langle \mathbf{x}, \mathbf{y} \rangle_{\mathbf{w}} = \sum_{i=1}^n w_i x_i y_i.$$

##### 向量范数

**定义 1.4（范数）。** $\mathbb{R}^n$ 上的一个范数 $\|\cdot\|$ 是一个函数 $\|\cdot\|: \mathbb{R}^n \to \mathbb{R}$，满足以下条件：

1.  （非负性）对于任意 $\mathbf{x} \in \mathbb{R}^n$，$\|\mathbf{x}\| \geq 0$，且 $\|\mathbf{x}\| = 0$ 当且仅当 $\mathbf{x} = \mathbf{0}$。
2.  （正齐次性）对于任意 $\mathbf{x} \in \mathbb{R}^n$ 和 $\lambda \in \mathbb{R}$，$\|\lambda \mathbf{x}\| = |\lambda| \cdot \|\mathbf{x}\|$。
3.  （三角不等式）对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，$\|\mathbf{x} + \mathbf{y}\| \leq \|\mathbf{x}\| + \|\mathbf{y}\|$。

在 $\mathbb{R}^n$ 上生成范数的一种自然方式是取 $\mathbb{R}^n$ 上的任意内积 $\langle \cdot, \cdot \rangle$，并定义关联范数

$\|\mathbf{x}\| \equiv \sqrt{\langle \mathbf{x}, \mathbf{x} \rangle}$ for all $\mathbf{x} \in \mathbb{R}^n$.

很容易看出这是一个范数。如果内积是点积，那么关联范数就是所谓的*欧几里得范数*或 $l_2$-范数：

$\|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^n x_i^2}$ for all $\mathbf{x} \in \mathbb{R}^n$.

默认情况下，$\mathbb{R}^n$ 上的底层范数是 $\|\cdot\|_2$，下标 2 将经常被省略。欧几里得范数属于 $l_p$ 范数（对于 $p \geq 1$）类，定义为

$\|\mathbf{x}\|_p \equiv \sqrt[p]{\sum_{i=1}^n |x_i|^p}$.

限制 $p \geq 1$ 是必要的，因为对于 $0 < p < 1$，函数 $\|\cdot\|_p$ 实际上不是一个范数（参见练习 1.1）。另一个重要的范数是 $l_\infty$ 范数，由下式给出

$\|\mathbf{x}\|_\infty \equiv \max_{i=1,2,\dots,n} |x_i|$.

毫不奇怪，可以证明（参见练习 1.2）

$\|\mathbf{x}\|_\infty = \lim_{p \to \infty} \|\mathbf{x}\|_p$.

连接两个向量的点积与其范数的一个重要不等式是柯西-施瓦茨不等式，它将在全书中频繁使用。

**引理 1.5（柯西-施瓦茨不等式）。** 对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，

$|\mathbf{x}^T \mathbf{y}| \leq \|\mathbf{x}\|_2 \cdot \|\mathbf{y}\|_2$.

等式成立当且仅当 $\mathbf{x}$ 和 $\mathbf{y}$ 线性相关。

##### 矩阵范数

类似于向量范数，我们可以定义*矩阵范数*的概念。

**定义 1.6。** $\mathbb{R}^{m \times n}$ 上的一个范数 $\|\cdot\|$ 是一个函数 $\|\cdot\|: \mathbb{R}^{m \times n} \to \mathbb{R}$，满足以下条件：

1.  （非负性）对于任意 $\mathbf{A} \in \mathbb{R}^{m \times n}$，$\|\mathbf{A}\| \geq 0$，且 $\|\mathbf{A}\| = 0$ 当且仅当 $\mathbf{A} = \mathbf{0}$。
2.  （正齐次性）对于任意 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 和 $\lambda \in \mathbb{R}$，$\|\lambda \mathbf{A}\| = |\lambda| \cdot \|\mathbf{A}\|$。
3.  （三角不等式）对于任意 $\mathbf{A}, \mathbf{B} \in \mathbb{R}^{m \times n}$，$\|\mathbf{A} + \mathbf{B}\| \leq \|\mathbf{A}\| + \|\mathbf{B}\|$.

许多矩阵范数的例子是通过使用诱导范数的概念生成的，我们现在来描述它。给定一个矩阵 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 和两个范数 $\|\cdot\|_a$ 和 $\|\cdot\|_b$，分别定义在 $\mathbb{R}^n$ 和 $\mathbb{R}^m$ 上，*诱导矩阵范数* $\|\mathbf{A}\|_{a,b}$ 定义为

$$\|\mathbf{A}\|_{a,b} = \max_{\mathbf{x}} \{\|\mathbf{A}\mathbf{x}\|_b : \|\mathbf{x}\|_a \leq 1\}.$$

可以证明，上述定义意味着对于任意 $\mathbf{x} \in \mathbb{R}^n$，不等式

$$\|\mathbf{A}\mathbf{x}\|_b \leq \|\mathbf{A}\|_{a,b}\|\mathbf{x}\|_a$$

成立。诱导矩阵范数确实是一个范数，因为它满足矩阵范数所需的三个性质（参见定义 1.6）：非负性、正齐次性和三角不等式。我们将矩阵范数 $\|\cdot\|_{a,b}$ 称为 $(a,b)$-范数。当 $a = b$ 时（例如，当两个向量范数是 $l_a$-范数时），我们将简单地称其为 $a$-范数，并在表示中省略其中一个下标；即，表示法为 $\|\cdot\|_a$ 而不是 $\|\cdot\|_{a,a}$。

**例 1.7（谱范数）。** 如果 $\|\cdot\|_a = \|\cdot\|_b = \|\cdot\|_2$，那么矩阵 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 的诱导范数是 $\mathbf{A}$ 的最大奇异值：

$$\|\mathbf{A}\|_2 = \|\mathbf{A}\|_{2,2} = \sqrt{\lambda_{\max}(\mathbf{A}^T\mathbf{A})} \equiv \sigma_{\max}(\mathbf{A}).$$

由于欧几里得范数是“标准”向量范数，诱导范数，即谱范数，将成为标准矩阵范数，因此该范数的下标通常会被省略。■

**例 1.8（1-范数）。** 当 $\|\cdot\|_a = \|\cdot\|_b = \|\cdot\|_1$ 时，矩阵 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 的诱导矩阵范数由下式给出

$$\|\mathbf{A}\|_1 = \max_{j=1,2,\ldots,n} \sum_{i=1}^m |A_{i,j}|.$$

该范数也称为*最大绝对列和范数*。■

**例 1.9（$\infty$-范数）。** 当 $\|\cdot\|_a = \|\cdot\|_b = \|\cdot\|_\infty$ 时，矩阵 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 的诱导矩阵范数由下式给出

$$\|\mathbf{A}\|_\infty = \max_{i=1,2,\ldots,m} \sum_{j=1}^n |A_{i,j}|.$$

该范数也称为*最大绝对行和范数*。■

一个不是*诱导*范数的矩阵范数的例子是*弗罗贝尼乌斯范数*，定义为

$$\|\mathbf{A}\|_F = \sqrt{\sum_{i=1}^m \sum_{j=1}^n A_{i,j}^2}, \quad \mathbf{A} \in \mathbb{R}^{m \times n}.$$

#### 1.4 特征值与特征向量

令 $\mathbf{A} \in \mathbb{R}^{n \times n}$。那么一个非零向量 $\mathbf{v} \in \mathbb{C}^n$ 被称为 $\mathbf{A}$ 的*特征向量*，如果存在一个 $\lambda \in \mathbb{C}$（复数域）使得

$$\mathbf{A}\mathbf{v} = \lambda\mathbf{v}.$$

## 1.4. 特征值与特征向量

标量 $\lambda$ 是与特征向量 $\mathbf{v}$ 对应的*特征值*。一般而言，实值矩阵可能具有复特征值，但众所周知，对称矩阵的所有特征值都是实数。对称 $n \times n$ 矩阵 $\mathbf{A}$ 的特征值记为
$$\lambda_1(\mathbf{A}) \geq \lambda_2(\mathbf{A}) \geq \cdots \geq \lambda_n(\mathbf{A}).$$

最大特征值也记为 $\lambda_{\max}(\mathbf{A})(= \lambda_1(\mathbf{A}))$，最小特征值也记为 $\lambda_{\min}(\mathbf{A})(= \lambda_n(\mathbf{A}))$。与特征值相关的最有用的结果之一是谱分解定理，该定理指出任何对称矩阵 $\mathbf{A}$ 都有一个由特征向量构成的标准正交基。

> **定理 1.10（谱分解定理）。** *设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是一个 $n \times n$ 对称矩阵。则存在一个正交矩阵 $\mathbf{U} \in \mathbb{R}^{n \times n}$（$\mathbf{U}^T\mathbf{U} = \mathbf{U}\mathbf{U}^T = \mathbf{I}$）和一个对角矩阵 $\mathbf{D} = \text{diag}(d_1, d_2, \ldots, d_n)$，使得*
$$\mathbf{U}^T\mathbf{A}\mathbf{U} = \mathbf{D}. \tag{1.1}$$

分解式 (1.1) 中矩阵 $\mathbf{U}$ 的列构成了一个由 $\mathbf{A}$ 的特征向量组成的标准正交基，而 $\mathbf{D}$ 的对角元素是相应的特征值。谱分解定理的一个直接推论是，矩阵的迹和行列式可以通过其特征值来表示：
$$\text{Tr}(\mathbf{A}) = \sum_{i=1}^n \lambda_i(\mathbf{A}), \tag{1.2}$$
$$\det(\mathbf{A}) = \prod_{i=1}^n \lambda_i(\mathbf{A}). \tag{1.3}$$

谱分解定理的另一个重要推论是所谓的*瑞利商*的界限。对于对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$，瑞利商定义为
$$R_{\mathbf{A}}(\mathbf{x}) = \frac{\mathbf{x}^T\mathbf{A}\mathbf{x}}{\|\mathbf{x}\|^2} \text{ 对于任意 } \mathbf{x} \neq 0.$$
我们现在可以利用谱分解定理来证明以下引理，该引理给出了瑞利商的下界和上界。

> **引理 1.11。** *设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵。则*
$$\lambda_{\min}(\mathbf{A}) \leq R_{\mathbf{A}}(\mathbf{x}) \leq \lambda_{\max}(\mathbf{A}) \text{ 对于任意 } \mathbf{x} \neq 0.$$

**证明。** 根据谱分解定理，存在一个正交矩阵 $\mathbf{U} \in \mathbb{R}^{n \times n}$ 和一个对角矩阵 $\mathbf{D} = \text{diag}(d_1, d_2, \ldots, d_n)$，使得 $\mathbf{U}^T\mathbf{A}\mathbf{U} = \mathbf{D}$。不失一般性，我们可以假设 $\mathbf{D}$ 的对角元素（即 $\mathbf{A}$ 的特征值）按非递增顺序排列：$d_1 \geq d_2 \geq \cdots \geq d_n$，其中 $d_1 = \lambda_{\max}(\mathbf{A})$，$d_n = \lambda_{\min}(\mathbf{A})$。作变量替换 $\mathbf{x} = \mathbf{U}\mathbf{y}$，并注意到 $\mathbf{U}$ 是一个非奇异矩阵，我们得到
$$\max_{\mathbf{x} \neq 0} \frac{\mathbf{x}^T\mathbf{A}\mathbf{x}}{\|\mathbf{x}\|^2} = \max_{\mathbf{y} \neq 0} \frac{\mathbf{y}^T\mathbf{U}^T\mathbf{A}\mathbf{U}\mathbf{y}}{\|\mathbf{U}\mathbf{y}\|^2} = \max_{\mathbf{y} \neq 0} \frac{\mathbf{y}^T\mathbf{D}\mathbf{y}}{\|\mathbf{y}\|^2} = \max_{\mathbf{y} \neq 0} \frac{\sum_{i=1}^n d_i y_i^2}{\sum_{i=1}^n y_i^2}.$$
由于对所有 $i = 1, 2, \ldots, n$ 都有 $d_i \leq d_1$，因此 $\sum_{i=1}^n d_i y_i^2 \leq d_1 (\sum_{i=1}^n y_i^2)$，从而
$$R_{\mathbf{A}}(\mathbf{x}) = \max_{\mathbf{x} \neq 0} \frac{\mathbf{x}^T\mathbf{A}\mathbf{x}}{\|\mathbf{x}\|^2} \leq \max_{\mathbf{y} \neq 0} \frac{d_1 (\sum_{i=1}^n y_i^2)}{\sum_{i=1}^n y_i^2} = d_1 = \lambda_{\max}(\mathbf{A}).$$
不等式 $R_{\mathbf{A}}(\mathbf{x}) \geq \lambda_{\min}(\mathbf{A})$ 可通过类似论证得出。$\square$

上一个引理中给出的瑞利商的下界和上界分别在对应于最小和最大特征值的特征向量处达到。事实上，如果 $\mathbf{v}$ 和 $\mathbf{w}$ 分别是对应于最小和最大特征值的特征向量，那么

$$R_{\mathbf{A}}(\mathbf{v}) = \frac{\mathbf{v}^T \mathbf{A} \mathbf{v}}{\|\mathbf{v}\|^2} = \frac{\lambda_{\min}(\mathbf{A}) \|\mathbf{v}\|^2}{\|\mathbf{v}\|^2} = \lambda_{\min}(\mathbf{A}),$$

$$R_{\mathbf{A}}(\mathbf{w}) = \frac{\mathbf{w}^T \mathbf{A} \mathbf{w}}{\|\mathbf{w}\|^2} = \frac{\lambda_{\max}(\mathbf{A}) \|\mathbf{w}\|^2}{\|\mathbf{w}\|^2} = \lambda_{\max}(\mathbf{A}).$$

上述事实总结在以下引理中。

> **引理 1.12。** *设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵。则*
$$\min_{\mathbf{x} \neq 0} R_{\mathbf{A}}(\mathbf{x}) = \lambda_{\min}(\mathbf{A}), \quad (1.4)$$
*且 $\mathbf{A}$ 对应于最小特征值的特征向量是问题 (1.4) 的极小化点。此外，*
$$\max_{\mathbf{x} \neq 0} R_{\mathbf{A}}(\mathbf{x}) = \lambda_{\max}(\mathbf{A}), \quad (1.5)$$
*且 $\mathbf{A}$ 对应于最大特征值的特征向量是问题 (1.5) 的极大化点。*

#### 1.5 基本拓扑概念

我们从球的定义开始。

> **定义 1.13（开球，闭球）。** *以 $\mathbf{c} \in \mathbb{R}^n$ 为中心、半径 $r > 0$ 的开球记为 $B(\mathbf{c}, r)$，定义为*
$$B(\mathbf{c}, r) = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{c}\| < r\}.$$
*以 $\mathbf{c}$ 为中心、半径 $r$ 的闭球记为 $B[\mathbf{c}, r]$，定义为*
$$B[\mathbf{c}, r] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{c}\| \leq r\}.$$

注意，球定义中使用的范数不一定是欧几里得范数。通常，如果未指定范数，我们将默认假设它是欧几里得范数。对于某个任意 $r > 0$ 的球 $B(\mathbf{c}, r)$ 也被称为 $\mathbf{c}$ 的一个*邻域*。我们定义的第一个拓扑概念是集合的*内点*。这是一个其邻域包含在该集合中的点。

> **定义 1.14（内点）。** *给定一个集合 $U \subseteq \mathbb{R}^n$，点 $\mathbf{c} \in U$ 是 $U$ 的一个*内点*，如果存在 $r > 0$ 使得 $B(\mathbf{c}, r) \subseteq U$。*

给定集合 $U$ 的所有内点的集合称为该集合的*内部*，记为 $\operatorname{int}(U)$：
$$\operatorname{int}(U) = \{\mathbf{x} \in U : B(\mathbf{x}, r) \subseteq U \text{ 对于某个 } r > 0\}.$$

> **例 1.15。** *以下是之前讨论过的一些集合内部的例子：*
$$\operatorname{int}(\mathbb{R}^n_{++}) = \mathbb{R}^n_{++},$$
$$\operatorname{int}(B[\mathbf{c}, r]) = B(\mathbf{c}, r) \quad (\mathbf{c} \in \mathbb{R}^n, r \in \mathbb{R}_{++}).$$

> **定义 1.16（开集）。** *开集是只包含内点的集合。换句话说，$U \subseteq \mathbb{R}^n$ 是一个开集，如果*
$$\text{对于每个 } \mathbf{x} \in U \text{，存在 } r > 0 \text{ 使得 } B(\mathbf{x}, r) \subseteq U.$$

开集的例子包括 $\mathbb{R}^n$、开球（因此得名）以及正象限 $\mathbb{R}^n_{++}$。一个已知的结果是，任意数量开集的并集是开集，有限数量开集的交集是开集。

> **定义 1.17（闭集）。** *集合 $U \subseteq \mathbb{R}^n$ 被称为闭集，如果它包含 $U$ 中所有收敛点列的极限；也就是说，$U$ 是闭集，如果对于每个满足 $\mathbf{x}_i \to \mathbf{x}^*$（当 $i \to \infty$）的点列 $\{\mathbf{x}_i\}_{i \geq 1} \subseteq U$，都有 $\mathbf{x}^* \in U$。*

一个已知的性质是，集合 $U$ 是闭集当且仅当其补集 $U^c$ 是开集（参见练习 1.15）。闭集的例子包括闭球 $B[\mathbf{c}, r]$、闭线段、非负象限 $\mathbb{R}^n_+$ 和单位单纯形 $\Delta_n$。空间 $\mathbb{R}^n$ 既是闭集也是开集。一个重要的有用结果是，连续函数的水平集和等高集都是闭集。这在以下命题中陈述。

> **命题 1.18（连续函数的水平集和等高集的闭性）。** *设 $f$ 是定义在闭集 $S \subseteq \mathbb{R}^n$ 上的连续函数。则对于任意 $\alpha \in \mathbb{R}$，集合*
$$\text{Lev}(f, \alpha) = \{\mathbf{x} \in S : f(\mathbf{x}) \leq \alpha\},$$
$$\text{Con}(f, \alpha) = \{\mathbf{x} \in S : f(\mathbf{x}) = \alpha\}$$
*是闭集。*

> **定义 1.19（边界点）。** *给定一个集合 $U \subseteq \mathbb{R}^n$，$U$ 的一个边界点是满足以下条件的点 $\mathbf{x} \in \mathbb{R}^n$：$\mathbf{x}$ 的任何邻域都包含至少一个 $U$ 中的点和至少一个其补集 $U^c$ 中的点。*

集合 $U$ 的所有边界点的集合记为 $\text{bd}(U)$，称为 $U$ 的*边界*。

> **例 1.20。** 边界集的一些例子是
$$\text{bd}(B(\mathbf{c}, r)) = \text{bd}(B[\mathbf{c}, r]) = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{c}\| = r\} \quad (\mathbf{c} \in \mathbb{R}^n, r \in \mathbb{R}_{++}),$$
$$\text{bd}(\mathbb{R}^n_{++}) = \text{bd}(\mathbb{R}^n_+) = \{\mathbf{x} \in \mathbb{R}^n_+ : \exists i : x_i = 0\},$$
$$\text{bd}(\mathbb{R}^n) = \emptyset.$$

集合 $U \subseteq \mathbb{R}^n$ 的*闭包*记为 $\text{cl}(U)$，定义为包含 $U$ 的最小闭集：
$$\text{cl}(U) = \bigcap \{T : U \subseteq T, T \text{ 是闭集}\}.$$

闭包集确实是闭集，因为它是闭集的交集。$\text{cl}(U)$ 的另一个等价定义是
$$\text{cl}(U) = U \cup \text{bd}(U).$$

> **例 1.21。**
$$\text{cl}(\mathbb{R}^n_{++}) = \mathbb{R}^n_+,$$
$$\text{cl}(B(\mathbf{c}, r)) = B[\mathbf{c}, r] \quad (\mathbf{c} \in \mathbb{R}^n, r \in \mathbb{R}_{++}),$$
$$\text{cl}((\mathbf{x}, \mathbf{y})) = [\mathbf{x}, \mathbf{y}] \quad (\mathbf{x}, \mathbf{y} \in \mathbb{R}^n, \mathbf{x} \neq \mathbf{y}).$$

定义 1.22（有界性与紧致性）。

1.  若存在 $M > 0$ 使得 $U \subseteq B(0, M)$，则称集合 $U \subseteq \mathbb{R}^n$ 是**有界**的。
2.  若集合 $U \subseteq \mathbb{R}^n$ 是闭集且有界，则称其是**紧致**的。

紧致集的例子包括闭球和线段。非负象限不是紧致的，因为它无界；开球也不是紧致的，因为它不是闭集。

##### 1.5.1 可微性

设 $f$ 是定义在集合 $S \subseteq \mathbb{R}^n$ 上的函数。令 $\mathbf{x} \in \text{int}(S)$ 且 $0 \neq \mathbf{d} \in \mathbb{R}^n$。如果极限

$$\lim_{t \to 0^+} \frac{f(\mathbf{x} + t\mathbf{d}) - f(\mathbf{x})}{t}$$

存在，则称其为 $f$ 在 $\mathbf{x}$ 处沿方向 $\mathbf{d}$ 的*方向导数*，记作 $f'(\mathbf{x}; \mathbf{d})$。对于任意 $i = 1, 2, \ldots, n$，如果极限

$$\frac{\partial f}{\partial x_i}(\mathbf{x}) = \lim_{t \to 0} \frac{f(\mathbf{x} + t\mathbf{e}_i) - f(\mathbf{x})}{t}$$

存在，则称其为 $f$ 在 $\mathbf{x}$ 处的*第 $i$ 个偏导数*。

如果函数 $f$ 在点 $\mathbf{x} \in \mathbb{R}^n$ 处的所有偏导数都存在，则 $f$ 在 $\mathbf{x}$ 处的*梯度*定义为由所有偏导数组成的列向量：

$$\nabla f(\mathbf{x}) = \begin{pmatrix} \frac{\partial f}{\partial x_1}(\mathbf{x}) \\ \frac{\partial f}{\partial x_2}(\mathbf{x}) \\ \vdots \\ \frac{\partial f}{\partial x_n}(\mathbf{x}) \end{pmatrix}.$$

如果定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数 $f$ 的所有偏导数在 $U$ 上存在且连续，则称 $f$ 在 $U$ 上*连续可微*。连续可微性的定义也可以扩展到非开集，其约定是：如果存在一个包含 $C$ 的开集 $U$，使得函数 $f$ 在 $U$ 上也有定义且连续可微，则称 $f$ 在集合 $C$ 上连续可微。在连续可微的设定下，我们有以下关于方向导数的重要公式：

$$f'(\mathbf{x}; \mathbf{d}) = \nabla f(\mathbf{x})^T \mathbf{d}$$

对所有 $\mathbf{x} \in U$ 和 $\mathbf{d} \in \mathbb{R}^n$ 成立。在连续可微的设定下，还可以证明以下近似结果成立。

命题 1.23。设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $f$ 在 $U$ 上连续可微。则

$$\lim_{\mathbf{d} \to 0} \frac{f(\mathbf{x} + \mathbf{d}) - f(\mathbf{x}) - \nabla f(\mathbf{x})^T \mathbf{d}}{\|\mathbf{d}\|} = 0 \text{ 对所有 } \mathbf{x} \in U \text{ 成立}。$$

上述结果的另一种写法如下：

$$f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) + o(\|\mathbf{y} - \mathbf{x}\|),$$

其中 $o(\cdot) : \mathbb{R}_+ \to \mathbb{R}$ 是一个一维函数，满足当 $t \to 0^+$ 时 $\frac{o(t)}{t} \to 0$。

偏导数 $\frac{\partial f}{\partial x_i}$ 本身是实值函数，可以进一步求偏导。$f$ 在 $\mathbf{x} \in U$ 处的 $(i, j)$ 阶偏导数（如果存在）定义为

$$\frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = \frac{\partial}{\partial x_i} \left( \frac{\partial f}{\partial x_j} \right)(\mathbf{x}),$$

如果定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数 $f$ 的所有二阶偏导数在 $U$ 上存在且连续，则称 $f$ 在 $U$ 上*二阶连续可微*。在二阶连续可微的假设下，二阶偏导数是对称的，即对于任意 $i \neq j$ 和任意 $\mathbf{x} \in U$

$$\frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = \frac{\partial^2 f}{\partial x_j \partial x_i}(\mathbf{x}).$$

$f$ 在点 $\mathbf{x} \in U$ 处的*海森矩阵*是 $n \times n$ 矩阵

$$\nabla^2 f(\mathbf{x}) = \begin{pmatrix} \frac{\partial^2 f}{\partial x_1^2}(\mathbf{x}) & \frac{\partial^2 f}{\partial x_1 \partial x_2}(\mathbf{x}) & \cdots & \frac{\partial^2 f}{\partial x_1 \partial x_n}(\mathbf{x}) \\ \frac{\partial^2 f}{\partial x_2 \partial x_1}(\mathbf{x}) & \frac{\partial^2 f}{\partial x_2^2}(\mathbf{x}) & \cdots & \frac{\partial^2 f}{\partial x_2 \partial x_n}(\mathbf{x}) \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\partial^2 f}{\partial x_n \partial x_1}(\mathbf{x}) & \frac{\partial^2 f}{\partial x_n \partial x_2}(\mathbf{x}) & \cdots & \frac{\partial^2 f}{\partial x_n^2}(\mathbf{x}) \end{pmatrix},$$

其中所有二阶偏导数都在 $\mathbf{x}$ 处求值。由于 $f$ 在 $U$ 上二阶连续可微，海森矩阵是对称的。有两个主要的近似结果（线性和二次），它们是泰勒近似定理的直接推论，将在本书中频繁使用，因此在此回顾。

**定理 1.24（线性近似定理）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的二阶连续可微函数，且 $\mathbf{x}, \mathbf{y} \in U$ 满足 $[\mathbf{x}, \mathbf{y}] \subseteq U$。则存在 $\xi \in [\mathbf{x}, \mathbf{y}]$ 使得

$$f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) + \frac{1}{2} (\mathbf{y} - \mathbf{x})^T \nabla^2 f(\xi) (\mathbf{y} - \mathbf{x}).$$

**定理 1.25（二次近似定理）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的二阶连续可微函数，且 $\mathbf{x} \in U$。则

$$f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) + \frac{1}{2} (\mathbf{y} - \mathbf{x})^T \nabla^2 f(\mathbf{x}) (\mathbf{y} - \mathbf{x}) + o(\|\mathbf{y} - \mathbf{x}\|^2), \quad \mathbf{y} \in U.$$

### 习题

- 1.1. ($\bullet$) 证明 $\|\cdot\|_{1/2}$ 不是一个范数。
- 1.2. ($\bullet$) 证明对于任意 $\mathbf{x} \in \mathbb{R}^n$，有
$$\|\mathbf{x}\|_\infty = \lim_{p \to \infty} \|\mathbf{x}\|_p.$$
- 1.3. 设 $\|\cdot\|$ 是 $\mathbb{R}^n$ 上的任意范数。证明对于任意 $\mathbf{x}, \mathbf{y}, \mathbf{z} \in \mathbb{R}^n$
$$\|\mathbf{x} - \mathbf{z}\| \leq \|\mathbf{x} - \mathbf{y}\| + \|\mathbf{y} - \mathbf{z}\|.$$
- 1.4. 证明柯西-施瓦茨不等式（引理 1.5）。证明等号成立当且仅当向量 $\mathbf{x}$ 和 $\mathbf{y}$ 线性相关。
- 1.5. 假设 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 分别配备范数 $\|\cdot\|_b$ 和 $\|\cdot\|_a$。证明诱导矩阵范数 $\|\cdot\|_{a,b}$ 满足三角不等式。即，对于任意 $\mathbf{A}, \mathbf{B} \in \mathbb{R}^{m \times n}$，不等式
$$\|\mathbf{A} + \mathbf{B}\|_{a,b} \leq \|\mathbf{A}\|_{a,b} + \|\mathbf{B}\|_{a,b}$$
成立。
- 1.6. 设 $\|\cdot\|$ 是 $\mathbb{R}^n$ 上的范数。证明范数函数 $f(\mathbf{x}) = \|\mathbf{x}\|$ 在 $\mathbb{R}^n$ 上是连续函数。
- 1.7. （诱导范数定义中最大值的可达性）假设 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 分别配备范数 $\|\cdot\|_b$ 和 $\|\cdot\|_a$，且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。证明存在 $\mathbf{x} \in \mathbb{R}^n$ 使得 $\|\mathbf{x}\|_a \leq 1$ 且 $\|\mathbf{Ax}\|_b = \|\mathbf{A}\|_{a,b}$。
- 1.8. 假设 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 分别配备范数 $\|\cdot\|_b$ 和 $\|\cdot\|_a$。证明诱导矩阵范数 $\|\cdot\|_{a,b}$ 可以通过以下公式计算
$$\|\mathbf{A}\|_{a,b} = \max_{\mathbf{x}} \{\|\mathbf{Ax}\|_b : \|\mathbf{x}\|_a = 1\}.$$
- 1.9. 假设 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 分别配备范数 $\|\cdot\|_b$ 和 $\|\cdot\|_a$。证明诱导矩阵范数 $\|\cdot\|_{a,b}$ 可以通过以下公式计算
$$\|\mathbf{A}\|_{a,b} = \max_{\mathbf{x} \neq 0} \frac{\|\mathbf{Ax}\|_b}{\|\mathbf{x}\|_a}.$$
- 1.10. 设 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{B} \in \mathbb{R}^{n \times k}$，并假设 $\mathbb{R}^m, \mathbb{R}^n$ 和 $\mathbb{R}^k$ 分别配备范数 $\|\cdot\|_c, \|\cdot\|_b$ 和 $\|\cdot\|_a$。证明
$$\|\mathbf{AB}\|_{a,c} \leq \|\mathbf{A}\|_{b,c} \|\mathbf{B}\|_{a,b}.$$
- 1.11. ($\bullet$) 证明例 1.9 中给出的 $\infty$ 矩阵范数公式。
- 1.12. ($\bullet$) 设 $\mathbf{A} \in \mathbb{R}^{m \times n}$。证明
(i) $\frac{1}{\sqrt{n}} \|\mathbf{A}\|_{\infty} \leq \|\mathbf{A}\|_2 \leq \sqrt{m} \|\mathbf{A}\|_{\infty}$,
(ii) $\frac{1}{\sqrt{m}} \|\mathbf{A}\|_1 \leq \|\mathbf{A}\|_2 \leq \sqrt{n} \|\mathbf{A}\|_1$.
- 1.13. 设 $\mathbf{A} \in \mathbb{R}^{m \times n}$。证明
(i) $\|\mathbf{A}\| = \|\mathbf{A}^T\|$（此处 $\|\cdot\|$ 是谱范数），
(ii) $\|\mathbf{A}\|_F^2 = \sum_{i=1}^n \lambda_i(\mathbf{A}^T \mathbf{A})$。
- 1.14. 设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵。证明
$$\max_{\mathbf{x}} \{\mathbf{x}^T \mathbf{A} \mathbf{x} : \|\mathbf{x}\|^2 = 1\} = \lambda_{\max}(\mathbf{A}).$$
- 1.15. 证明集合 $U \subseteq \mathbb{R}^n$ 是闭集当且仅当其补集 $U^c$ 是开集。

1.16. (i) 设 $\{A_i\}_{i\in I}$ 是一族开集，其中 $I$ 是给定的指标集。证明 $\bigcup_{i\in I} A_i$ 是开集。证明如果 $I$ 是有限的，那么 $\bigcap_{i\in I} A_i$ 是开集。
(ii) 设 $\{A_i\}_{i\in I}$ 是一族闭集，其中 $I$ 是给定的指标集。证明 $\bigcap_{i\in I} A_i$ 是闭集。证明如果 $I$ 是有限的，那么 $\bigcup_{i\in I} A_i$ 是闭集。

1.17. 给出一个开集 $A_i, i \in I$ 的例子，使得 $\bigcap_{i\in I} A_i$ 不是开集。

1.18. ($\bullet$) 设 $A, B \subseteq \mathbb{R}^n$。证明 $\text{cl}(A \cap B) \subseteq \text{cl}(A) \cap \text{cl}(B)$。给出一个包含关系是真包含的例子。

1.19. 设 $A, B \subseteq \mathbb{R}^n$。证明 $\text{int}(A \cap B) = \text{int}(A) \cap \text{int}(B)$ 且 $\text{int}(A) \cup \text{int}(B) \subseteq \text{int}(A \cup B)$。给出一个包含关系是真包含的例子。

### 部分习题的完整解答与最终答案

1.1 回忆 $\|\mathbf{x}\|_{1/2} = \left(\sum_{i=1}^n \sqrt{|x_i|}\right)^2$。取 $n=2$ 以及两个向量 $\mathbf{x} = (1, 0)^T$ 和 $\mathbf{y} = (0, 1)^T$。那么 $\|\mathbf{x}+\mathbf{y}\|_{1/2} = \|(1, 1)^T\|_{1/2} = (\sqrt{1} + \sqrt{1})^2 = 4$ 且 $\|\mathbf{x}\|_{1/2} = \|\mathbf{y}\|_{1/2} = 1$。因此，$\|\mathbf{x}+\mathbf{y}\|_{1/2} \not\leq \|\mathbf{x}\|_{1/2} + \|\mathbf{y}\|_{1/2}$，这意味着三角不等式不成立，因此 $\|\cdot\|_{1/2}$ 不是一个范数。

1.2 证明基于以下双边不等式：
$$\max_{i=1,2,\dots,n} |x_i|^p \leq \sum_{i=1}^n |x_i|^p \leq n \max_{i=1,2,\dots,n} |x_i|^p.$$
右边的不等式源于对于任意 $i = 1, 2, \dots, n$，$|x_i|^p \leq \max_{i=1,2,\dots,n} |x_i|^p$；左边的不等式源于观察到 $\max_{i=1,2,\dots,n} |x_i|^p$ 等于某个 $i$ 对应的 $|x_i|^p$。对不等式的所有部分取 $p$ 次方根，我们得到 $\|\mathbf{x}\|_\infty \leq \|\mathbf{x}\|_p \leq \sqrt[p]{n}\|\mathbf{x}\|_\infty$。由于当 $p \to \infty$ 时 $\sqrt[p]{n} \to 1$，根据夹逼定理，结论成立。

1.11 设 $\mathbf{x} \in \mathbb{R}^n$ 满足 $\|\mathbf{x}\|_\infty \leq 1$。那么
$$\|\mathbf{Ax}\|_\infty = \max_{i=1,2,\dots,m} \left| \sum_{j=1}^n a_{ij} x_j \right| \leq \max_{i=1,2,\dots,m} \sum_{j=1}^n |a_{ij}| \cdot |x_j|,$$
其中不等式源于三角不等式。由于 $\|\mathbf{x}\|_\infty \leq 1$，那么对于所有 $j$ 有 $|x_j| \leq 1$，因此 $\|\mathbf{Ax}\|_\infty \leq \max_{i=1,2,\dots,m} \sum_{j=1}^n |a_{ij}|$。所以，$\|\mathbf{A}\|_\infty \leq \max_{i=1,2,\dots,m} \sum_{j=1}^n |a_{ij}|$。为了证明等式成立，令 $\tilde{i}$ 是满足 $\tilde{i} \in \text{argmax}_{i=1,2,\dots,m} \sum_{j=1}^n |a_{ij}|$ 的一个指标。定义 $\tilde{\mathbf{x}}$ 为 $\tilde{x}_j = \text{sign}(a_{\tilde{i}j}) = \begin{cases} 1, & a_{ij} \geq 0, \\ -1, & a_{ij} < 0. \end{cases}$ 那么 $\|\tilde{\mathbf{x}}\|_\infty \leq 1$，因此
$$\|\mathbf{A}\|_\infty \geq \|\mathbf{A}\tilde{\mathbf{x}}\|_\infty \geq (\mathbf{A}\tilde{\mathbf{x}})_{\tilde{i}} = \sum_{j=1}^n a_{\tilde{i}j} \text{sign}(a_{\tilde{i}j}) = \sum_{j=1}^n |a_{\tilde{i}j}| = \max_{i=1,2,\dots,m} \sum_{j=1}^n |a_{ij}|,$$
证明了所需的等式。

1.12 (i) 首先注意对于任意 $\mathbf{x} \in \mathbb{R}^d$
$$\|\mathbf{x}\|_\infty \leq \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^d x_i^2} \leq \sqrt{\sum_{i=1}^d \|\mathbf{x}\|_\infty^2} = \sqrt{d}\|\mathbf{x}\|_\infty.$$
因此，对于任意 $0 \neq \mathbf{x} \in \mathbb{R}^n$，$\frac{\|\mathbf{A}\mathbf{x}\|_2}{\|\mathbf{x}\|_2} \leq \frac{\sqrt{m}\|\mathbf{A}\mathbf{x}\|_\infty}{\|\mathbf{x}\|_\infty} = \sqrt{m}\frac{\|\mathbf{A}\mathbf{x}\|_\infty}{\|\mathbf{x}\|_\infty}$，这意味着 $\|\mathbf{A}\|_2 \leq \sqrt{m}\|\mathbf{A}\|_\infty$。类似地，$\frac{\|\mathbf{A}\mathbf{x}\|_2}{\|\mathbf{x}\|_2} \geq \frac{\|\mathbf{A}\mathbf{x}\|_\infty}{\sqrt{n}\|\mathbf{x}\|_\infty} = \frac{1}{\sqrt{n}}\frac{\|\mathbf{A}\mathbf{x}\|_\infty}{\|\mathbf{x}\|_\infty}$，这意味着 $\|\mathbf{A}\|_2 \geq \frac{1}{\sqrt{n}}\|\mathbf{A}\|_\infty$。

(ii) 设 $\mathbf{x} \in \mathbb{R}^d$，那么 $\sum_{i=1}^d x_i^2 \leq \left(\sum_{i=1}^d |x_i|\right)^2$。取平方根，我们得到 $\|\mathbf{x}\|_2 \leq \|\mathbf{x}\|_1$。根据柯西-施瓦茨不等式，我们也有 $\|\mathbf{x}\|_1 = \sum_{i=1}^d |x_i| \leq \|\mathbf{e}\|_2 \cdot \|\mathbf{x}\|_2 = \sqrt{d}\|\mathbf{x}\|_2$。因此，我们得到对于任意 $\mathbf{x} \in \mathbb{R}^d$，
$$\frac{1}{\sqrt{d}}\|\mathbf{x}\|_1 \leq \|\mathbf{x}\|_2 \leq \|\mathbf{x}\|_1.$$
因此，对于任意非零 $\mathbf{x} \in \mathbb{R}^n$，$\frac{\|\mathbf{A}\mathbf{x}\|_2}{\|\mathbf{x}\|_2} \leq \frac{\|\mathbf{A}\mathbf{x}\|_1}{\frac{1}{\sqrt{n}}\|\mathbf{x}\|_1} = \sqrt{n}\frac{\|\mathbf{A}\mathbf{x}\|_1}{\|\mathbf{x}\|_1}$，这意味着不等式 $\|\mathbf{A}\|_2 \leq \sqrt{n}\|\mathbf{A}\|_1$。最后，$\frac{\|\mathbf{A}\mathbf{x}\|_2}{\|\mathbf{x}\|_2} \geq \frac{\frac{1}{\sqrt{m}}\|\mathbf{A}\mathbf{x}\|_1}{\|\mathbf{x}\|_1} = \frac{1}{\sqrt{m}}\frac{\|\mathbf{A}\mathbf{x}\|_1}{\|\mathbf{x}\|_1}$，所需的不等式 $\|\mathbf{A}\|_2 \geq \frac{1}{\sqrt{m}}\|\mathbf{A}\|_1$ 成立。

1.18 设 $\mathbf{x} \in \text{cl}(A \cap B)$。那么存在一个序列 $\{\mathbf{x}_n\}_{n \geq 1} \subseteq A \cap B$ 使得 $\mathbf{x}_n \to \mathbf{x}$。注意 $\{\mathbf{x}_n\}_{n \geq 1} \subseteq A$，$\mathbf{x}_n \to \mathbf{x}$，因此 $\mathbf{x} \in \text{cl}(A)$。类似地，$\mathbf{x} \in \text{cl}(B)$，我们得出结论 $\mathbf{x} \in \text{cl}(A) \cap \text{cl}(B)$，证明了 $\text{cl}(A \cap B) \subseteq \text{cl}(A) \cap \text{cl}(B)$。一个包含关系是真包含的例子是 $A = (1, 2)$，$B = (2, 3)$。在这种情况下，$\text{cl}(A \cap B) = \emptyset$ 且 $\text{cl}(A) \cap \text{cl}(B) = \{2\}$。

## 第2章

### 无约束优化的最优性条件

#### 2.1 全局最优与局部最优

尽管本节的主要兴趣是讨论函数在整个空间上的最小值点和最大值点，但我们仍将给出函数在给定集合上的全局最小值点和最大值点的更一般定义。

**定义 2.1（全局最小值与最大值）。** *设 $f : S \rightarrow \mathbb{R}$ 定义在集合 $S \subseteq \mathbb{R}^n$ 上。那么*

- 1. $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**全局最小值点**，如果对于任意 $\mathbf{x} \in S$ 有 $f(\mathbf{x}) \geq f(\mathbf{x}^*)$，
- 2. $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**严格全局最小值点**，如果对于任意 $\mathbf{x}^* \neq \mathbf{x} \in S$ 有 $f(\mathbf{x}) > f(\mathbf{x}^*)$，
- 3. $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**全局最大值点**，如果对于任意 $\mathbf{x} \in S$ 有 $f(\mathbf{x}) \leq f(\mathbf{x}^*)$，
- 4. $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**严格全局最大值点**，如果对于任意 $\mathbf{x}^* \neq \mathbf{x} \in S$ 有 $f(\mathbf{x}) < f(\mathbf{x}^*)$。

执行 $f$ 优化的集合 $S$ 也被称为*可行集*，任何点 $\mathbf{x} \in S$ 被称为*可行解*。我们将经常省略形容词“全局”，而只使用术语“最小值点”和“最大值点”。通常也将全局最小值点称为*极小值点*或*全局极小值点*，将全局最大值点称为*极大值点*或*全局极大值点*。

向量 $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**全局最优解**，如果它要么是全局最小值点，要么是全局最大值点。*$f$ 在 $S$ 上的最大值*定义为 $f$ 在 $S$ 上的上确界：
$$\max\{f(\mathbf{x}) : \mathbf{x} \in S\} = \sup\{f(\mathbf{x}) : \mathbf{x} \in S\}.$$
如果 $\mathbf{x}^* \in S$ 是 $f$ 在 $S$ 上的全局最大值点，那么 $f$ 在 $S$ 上的最大值就是 $f(\mathbf{x}^*)$。类似地，*$f$ 在 $S$ 上的最小值*是 $f$ 在 $S$ 上的下确界，
$$\min\{f(\mathbf{x}) : \mathbf{x} \in S\} = \inf\{f(\mathbf{x}) : \mathbf{x} \in S\},$$
并且当 $\mathbf{x}^*$ 是 $f$ 在 $S$ 上的全局最小值点时，它等于 $f(\mathbf{x}^*)$。注意在本书中，我们不会使用上确界/下确界符号，而只使用最小值/最大值符号，使用此符号并不意味着最大值或最小值一定能够达到。与

## 第2章 无约束优化的最优性条件

全局最大值点和最小值点、极小值和极大值总是唯一的。可能存在多个全局最小值点，但极小值只能有一个。$f$ 在 $S$ 上的所有全局最小值点的集合记为

$$\argmin\{f(\mathbf{x}) : \mathbf{x} \in S\},$$

而 $f$ 在 $S$ 上的所有全局最大值点的集合记为

$$\argmax\{f(\mathbf{x}) : \mathbf{x} \in S\}.$$

注意，符号“$f : S \to \mathbb{R}$”特别意味着 $S$ 是 $f$ 的*定义域*，即 $f$ 有定义的 $\mathbb{R}^n$ 的子集。在定义 2.1 中，最小化和最大化是在函数的定义域上进行的。然而，稍后我们也将处理函数 $f : S \to \mathbb{R}$，并讨论在定义域的子集上寻找全局最优点的问题。

**例 2.2.** 考虑定义在单位球 $S = B[0,1] = \{(x,y)^T : x^2 + y^2 \le 1\}$ 上的二维线性函数 $f(x,y) = x + y$。那么，根据柯西-施瓦茨不等式，对于任意 $(x,y)^T \in S$，我们有

$$x + y = (x \quad y) \begin{pmatrix} 1 \\ 1 \end{pmatrix} \le \sqrt{x^2 + y^2} \sqrt{1^2 + 1^2} \le \sqrt{2}.$$

因此，$f$ 在 $S$ 上的极大值以 $\sqrt{2}$ 为上界。另一方面，上界 $\sqrt{2}$ 在 $(x,y) = \left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)$ 处达到。不难看出，这是唯一达到该值的点，因此 $\left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)$ 是 $f$ 在 $S$ 上的严格全局最大值点，极大值为 $\sqrt{2}$。类似的论证表明，$\left(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}\right)$ 是 $f$ 在 $S$ 上的严格全局最小值点，极小值为 $-\sqrt{2}$。$\blacksquare$

**例 2.3.** 考虑定义在整个空间 $\mathbb{R}^2$ 上的二维函数

$$f(x,y) = \frac{x + y}{x^2 + y^2 + 1}$$

该函数的等高线图和曲面图如图 2.1 所示。该函数有两个最优点：一个全局最大值点 $(x,y) = \left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)$ 和一个全局最小值点 $(x,y) = \left(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}\right)$。这些事实的证明将在例 2.36 中给出。该函数的极大值为

$$\frac{\frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}}}{\left(\frac{1}{\sqrt{2}}\right)^2 + \left(\frac{1}{\sqrt{2}}\right)^2 + 1} = \frac{1}{\sqrt{2}},$$

极小值为 $-\frac{1}{\sqrt{2}}$。$\blacksquare$

我们的主要任务通常是寻找和研究全局最小值或最大值点；然而，大多数理论结果只刻画*局部*最小值和最大值，这些是相对于所关注点的邻域而言的最优点。确切的定义如下。

## 2.1. 全局与局部最优

![](img/1c0463bdf4b5518c41bce363910ad9b5_27_0.png)

**定义 2.4（局部最小值和最大值）。** 设 $f : S \rightarrow \mathbb{R}$ 定义在集合 $S \subseteq \mathbb{R}^n$ 上。那么

1.  $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**局部最小值点**，如果存在 $r > 0$，使得对于任意 $\mathbf{x} \in S \cap B(\mathbf{x}^*, r)$，有 $f(\mathbf{x}^*) \leq f(\mathbf{x})$，
2.  $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**严格局部最小值点**，如果存在 $r > 0$，使得对于任意 $\mathbf{x}^* \neq \mathbf{x} \in S \cap B(\mathbf{x}^*, r)$，有 $f(\mathbf{x}^*) < f(\mathbf{x})$，
3.  $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**局部最大值点**，如果存在 $r > 0$，使得对于任意 $\mathbf{x} \in S \cap B(\mathbf{x}^*, r)$，有 $f(\mathbf{x}^*) \geq f(\mathbf{x})$，
4.  $\mathbf{x}^* \in S$ 被称为 $f$ 在 $S$ 上的**严格局部最大值点**，如果存在 $r > 0$，使得对于任意 $\mathbf{x}^* \neq \mathbf{x} \in S \cap B(\mathbf{x}^*, r)$，有 $f(\mathbf{x}^*) > f(\mathbf{x})$。

当然，全局最小值（最大值）点也是局部最小值（最大值）点。与全局最小值和最大值点一样，对于局部最小值和最大值点，我们也将分别使用术语*局部最小值点*和*局部最大值点*。

**例 2.5.** 考虑定义在区间 $[-1, 8]$ 上的一维函数

$$f(x) = \begin{cases} (x-1)^2+2, & -1 \leq x \leq 1, \\ 2, & 1 \leq x \leq 2, \\ -(x-2)^2+2, & 2 \leq x \leq 2.5, \\ (x-3)^2+1.5, & 2.5 \leq x \leq 4, \\ -(x-5)^2+3.5, & 4 \leq x \leq 6, \\ -2x+14.5, & 6 \leq x \leq 6.5, \\ 2x-11.5, & 6.5 \leq x \leq 8, \end{cases}$$

其描述如图 2.2 所示。点 $x = -1$ 是一个严格全局最大值点。点 $x = 1$ 是一个非严格局部最小值点。区间 $(1, 2)$ 中的所有点既是非严格局部最小值点，也是非严格局部最大值点。点 $x = 2$ 是一个局部最大值点。点 $x = 3$ 是一个严格局部最小值点，也是一个非严格全局最小值点。点 $x = 5$ 是一个严格局部最大值点，而 $x = 6.5$ 是一个严格局部最小值点，它也是一个非严格全局最小值点。最后，$x = 8$ 是一个严格局部最大值点。注意，如前所述，$x = 3$ 和 $x = 6.5$ 都是该函数的全局最小值点，尽管它们是严格局部最小值点，但它们是非严格全局最小值点。

![](img/1c0463bdf4b5518c41bce363910ad9b5_28_0.png)

#### 一阶最优性条件

一个众所周知的结果是，对于定义在区间 $(a, b)$ 上且可微的一维函数 $f$，如果点 $x^* \in (a, b)$ 是一个局部最大值或最小值点，那么 $f'(x^*) = 0$。这也被称为费马定理。该结果的多维推广表明，在局部最优点处梯度为零。我们将这种最优性条件称为*一阶最优性条件*，因为它用一阶导数来表达。接下来，我们还将讨论*二阶最优性条件*，它额外使用了二阶（偏）导数的信息。

> **定理 2.6（局部最优点的一阶最优性条件）。** 设 $f : U \rightarrow \mathbb{R}$ 是定义在集合 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $\mathbf{x}^* \in \text{int}(U)$ 是一个局部最优点，且 $f$ 在 $\mathbf{x}^*$ 处的所有偏导数都存在。那么 $\nabla f(\mathbf{x}^*) = 0$。

*证明.* 设 $i \in \{1, 2, \ldots, n\}$，并考虑一维函数 $g(t) = f(\mathbf{x}^* + t\mathbf{e}_i)$。注意 $g$ 在 $t = 0$ 处可微，且 $g'(0) = \frac{\partial f}{\partial x_i}(\mathbf{x}^*)$。由于 $\mathbf{x}^*$ 是 $f$ 的一个局部最优点，因此 $t = 0$ 是 $g$ 的一个局部最优点，这立即意味着 $g'(0) = 0$。最后一个等式恰好等同于 $\frac{\partial f}{\partial x_i}(\mathbf{x}^*) = 0$。由于这对任意 $i \in \{1, 2, \ldots, n\}$ 都成立，因此得出结果 $\nabla f(\mathbf{x}^*) = 0$。$\square$

注意，多变量函数一阶最优性条件的证明强烈依赖于一维函数的一阶最优性条件。定理 2.6 给出了一个*必要*的最优性条件：梯度在所有局部最优点（即函数定义域的内点）处为零；然而，反过来的命题并不成立——可能存在梯度为零但不是局部最优点的点。例如，一维函数 $f(x) = x^3$ 的导数在 $x = 0$ 处为零，但该点既不是局部最小值点也不是局部最大值点。由于梯度为零的点是函数定义域内点中局部最优点的唯一候选点，因此值得为其给出一个明确的定义。

**定义 2.7（驻点）。** 设 $f : U \to \mathbb{R}$ 是定义在集合 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $\mathbf{x}^* \in \text{int}(U)$，且 $f$ 在 $\mathbf{x}^*$ 的某个邻域内可微。那么，如果 $\nabla f(\mathbf{x}^*) = 0$，则 $\mathbf{x}^*$ 被称为 $f$ 的一个**驻点**。

定理 2.6 本质上表明，局部最优点必然是驻点。

**例 2.8.** 考虑一维四次函数 $f(x) = 3x^4 - 20x^3 + 42x^2 - 36x$。为了找到它在 $\mathbb{R}$ 上的局部和全局最优点，我们首先找到它所有的驻点。由于 $f'(x) = 12x^3 - 60x^2 + 84x - 36 = 12(x-1)^2(x-3)$，因此当 $x = 1, 3$ 时，$f'(x) = 0$。导数 $f'(x)$ 在经过 $x = 1$ 时没有改变符号——它在之前和之后都是负的——因此 $x = 1$ 不是局部或全局最优点。另一方面，导数在经过 $x = 3$ 时确实从负变为正，因此它是一个局部最小值点。由于当 $|x| \to \infty$ 时 $f(x) \to \infty$，根据该性质，函数必然有一个全局最小值，因此 $x = 3$ 是全局最小值点。■

#### 2.2 矩阵分类

为了能够刻画通过海森矩阵表达的二阶最优性条件，现在定义“正定性”的概念。

**定义 2.9（正定性）。**
1.  一个对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 被称为**半正定**，记为 $\mathbf{A} \succeq 0$，如果对于每个 $\mathbf{x} \in \mathbb{R}^n$，有 $\mathbf{x}^T \mathbf{A} \mathbf{x} \geq 0$。
2.  一个对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 被称为**正定**，记为 $\mathbf{A} \succ 0$，如果对于每个 $\mathbf{0} \neq \mathbf{x} \in \mathbb{R}^n$，有 $\mathbf{x}^T \mathbf{A} \mathbf{x} > 0$。

在本书中，正定或半正定矩阵总是假设为对称的。矩阵的正定性并不意味着其所有分量都是正的，如下例所示。

**例 2.10.** 设
$$\mathbf{A} = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix}.$$
那么对于任意 $\mathbf{x} = (x_1, x_2)^T \in \mathbb{R}^2$
$$\mathbf{x}^T \mathbf{A} \mathbf{x} = (x_1, x_2) \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = 2x_1^2 - 2x_1x_2 + x_2^2 = x_1^2 + (x_1 - x_2)^2 \geq 0.$$
因此，$\mathbf{A}$ 是半正定的。事实上，由于 $x_1^2 + (x_1 - x_2)^2 = 0$ 当且仅当 $x_1 = x_2 = 0$，因此 $\mathbf{A}$ 是正定的。这个例子说明了一个正定矩阵可能有负分量的事实。■

## 第2章 无约束优化的最优性条件

例2.11. 设

$$\mathbf{A} = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}.$$

这个所有分量均为正的矩阵并非正定矩阵，因为对于 $\mathbf{x} = (1, -1)^T$，有

$$\mathbf{x}^T \mathbf{A} \mathbf{x} = (1, -1) \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} 1 \\ -1 \end{pmatrix} = -2.$$

尽管如上述例子所示，正定矩阵的所有分量不必全为正，但以下结果表明，正定矩阵的*对角*分量的符号为正。

**引理2.12.** *设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 为正定矩阵，则 $\mathbf{A}$ 的对角元素为正。*

*证明.* 由于 $\mathbf{A}$ 正定，故对任意 $i \in \{1, 2, \dots, n\}$，有 $\mathbf{e}_i^T \mathbf{A} \mathbf{e}_i > 0$。由 $\mathbf{e}_i^T \mathbf{A} \mathbf{e}_i = A_{ii}$ 可得结论。$\square$

类似的论证表明，半正定矩阵的对角元素为非负。

**引理2.13.** *设 $\mathbf{A}$ 为半正定矩阵，则 $\mathbf{A}$ 的对角元素为非负。*

与正（半）定性概念密切相关的是负（半）定性和不定性的概念。

**定义2.14**（负（半）定性，不定性）。

1.  对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 称为**半负定**，记作 $\mathbf{A} \preceq 0$，如果对每个 $\mathbf{x} \in \mathbb{R}^n$，有 $\mathbf{x}^T \mathbf{A} \mathbf{x} \leq 0$。
2.  对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 称为**负定**，记作 $\mathbf{A} \prec 0$，如果对每个 $0 \neq \mathbf{x} \in \mathbb{R}^n$，有 $\mathbf{x}^T \mathbf{A} \mathbf{x} < 0$。
3.  对称矩阵 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 称为**不定**，如果存在 $\mathbf{x}$ 和 $\mathbf{y} \in \mathbb{R}^n$ 使得 $\mathbf{x}^T \mathbf{A} \mathbf{x} > 0$ 且 $\mathbf{y}^T \mathbf{A} \mathbf{y} < 0$。

由上述定义立即可知，矩阵 $\mathbf{A}$ 是负（半）定的当且仅当 $-\mathbf{A}$ 是正（半）定的。因此，我们可以证明并陈述所有关于正（半）定矩阵的结果，而相应的负（半）定矩阵的结果将随之立即得出。例如，以下关于负定和半负定矩阵的结果是引理2.12和2.13的直接推论。

**引理2.15.**

(a) *设 $\mathbf{A}$ 为负定矩阵，则 $\mathbf{A}$ 的对角元素为负。*
(b) *设 $\mathbf{A}$ 为半负定矩阵，则 $\mathbf{A}$ 的对角元素为非正。*

当矩阵的对角线同时包含正元素和负元素时，该矩阵是不定的。反之则不成立。

### 2.2. 矩阵的分类

**引理2.16.** 设 $\mathbf{A}$ 为对称 $n \times n$ 矩阵。如果 $\mathbf{A}$ 的对角线中存在正元素和负元素，则 $\mathbf{A}$ 是不定的。

*证明.* 设 $i, j \in \{1, 2, \ldots, n\}$ 为满足 $A_{i,i} > 0$ 和 $A_{j,j} < 0$ 的索引。则

$$\mathbf{e}_i^T \mathbf{A} \mathbf{e}_i = A_{i,i} > 0, \quad \mathbf{e}_j^T \mathbf{A} \mathbf{e}_j = A_{j,j} < 0,$$

因此 $\mathbf{A}$ 是不定的。$\square$

此外，一个矩阵是不定的当且仅当它既不是半正定也不是半负定。使用上述定义来检查矩阵的定性并非易事。因此，我们的主要任务是找到正（半）定矩阵的一个有用刻画。事实证明，一个完整的刻画可以用矩阵的特征值来给出。

**定理2.17（特征值刻画定理）。** 设 $\mathbf{A}$ 为对称 $n \times n$ 矩阵。则

- (a) $\mathbf{A}$ 是正定的当且仅当其所有特征值为正，
- (b) $\mathbf{A}$ 是半正定的当且仅当其所有特征值为非负，
- (c) $\mathbf{A}$ 是负定的当且仅当其所有特征值为负，
- (d) $\mathbf{A}$ 是半负定的当且仅当其所有特征值为非正，
- (e) $\mathbf{A}$ 是不定的当且仅当它至少有一个正特征值和一个负特征值。

*证明.* 我们将证明部分 (a)。其他部分可立即得出或通过类似论证得出。由于 $\mathbf{A}$ 对称，由谱分解定理（定理1.10）可知，存在正交矩阵 $\mathbf{U}$ 和对角矩阵 $\mathbf{D} = \text{diag}(d_1, d_2, \ldots, d_n)$（其对角元素是 $\mathbf{A}$ 的特征值），使得 $\mathbf{U}^T \mathbf{A} \mathbf{U} = \mathbf{D}$。作变量线性变换 $\mathbf{x} = \mathbf{U} \mathbf{y}$，我们得到

$$\mathbf{x}^T \mathbf{A} \mathbf{x} = \mathbf{y}^T \mathbf{U}^T \mathbf{A} \mathbf{U} \mathbf{y} = \mathbf{y}^T \mathbf{D} \mathbf{y} = \sum_{i=1}^n d_i y_i^2.$$

因此，由 $\mathbf{U}$ 的非奇异性，我们可以得出结论：对任意 $\mathbf{x} \neq 0$，$\mathbf{x}^T \mathbf{A} \mathbf{x} > 0$ 当且仅当

$$\sum_{i=1}^n d_i y_i^2 > 0 \text{ 对任意 } \mathbf{y} \neq 0. \qquad (2.1)$$

因此，我们需要证明 (2.1) 成立当且仅当对所有 $i$，$d_i > 0$。事实上，如果 (2.1) 成立，则对任意 $i \in \{1, 2, \ldots, n\}$，将 $\mathbf{y} = \mathbf{e}_i$ 代入不等式意味着 $d_i > 0$。另一方面，如果对任意 $i$，$d_i > 0$，那么对于任何非零向量 $\mathbf{y}$，显然有 $\sum_{i=1}^n d_i y_i^2 > 0$，这意味着 (2.1) 成立。$\square$

由于对称矩阵的迹和行列式分别是其特征值的和与积，特征值刻画定理的一个简单推论如下。

**推论2.18.** 设 $\mathbf{A}$ 为半正定（正定）矩阵，则 $\operatorname{Tr}(\mathbf{A})$ 和 $\det(\mathbf{A})$ 为非负（正）。

由于对角矩阵的特征值就是其对角元素，因此对角矩阵的符号由其对角元素的符号决定。

**引理2.19（对角矩阵的符号）。** 设 $\mathbf{D} = \operatorname{diag}(d_1, d_2, \dots, d_n)$。则

- (a) $\mathbf{D}$ 是正定的当且仅当对所有 $i$，$d_i > 0$，
- (b) $\mathbf{D}$ 是半正定的当且仅当对所有 $i$，$d_i \geq 0$，
- (c) $\mathbf{D}$ 是负定的当且仅当对所有 $i$，$d_i < 0$，
- (d) $\mathbf{D}$ 是半负定的当且仅当对所有 $i$，$d_i \leq 0$，
- (e) $\mathbf{D}$ 是不定的当且仅当存在 $i, j$ 使得 $d_i > 0$ 且 $d_j < 0$。

矩阵的特征值提供了关于矩阵符号的完整信息。然而，我们希望找到其他更简单的方法来检测正（半）定性。我们从一个针对 $2 \times 2$ 矩阵的极其简单的规则开始，该规则指出对于 $2 \times 2$ 矩阵，推论2.18中的条件是必要且充分的。

**命题2.20.** 设 $\mathbf{A}$ 为对称 $2 \times 2$ 矩阵。则 $\mathbf{A}$ 是半正定（正定）的当且仅当 $\operatorname{Tr}(\mathbf{A}), \det(\mathbf{A}) \geq 0$（$\operatorname{Tr}(\mathbf{A}), \det(\mathbf{A}) > 0$）。

*证明.* 我们将证明半正定性的结果。正定性的结果可由类似论证得出。由特征值刻画定理（定理2.17）可知，$\mathbf{A}$ 是半正定的当且仅当 $\lambda_1(\mathbf{A}) \geq 0$ 且 $\lambda_2(\mathbf{A}) \geq 0$。现在，由以下简单事实可得结果：对于任意两个实数 $a, b \in \mathbb{R}$，$a, b \geq 0$ 当且仅当 $a + b \geq 0$ 且 $a \cdot b \geq 0$。因此，$\mathbf{A}$ 是半正定的当且仅当 $\lambda_1(\mathbf{A}) + \lambda_2(\mathbf{A}) = \operatorname{Tr}(\mathbf{A}) \geq 0$ 且 $\lambda_1(\mathbf{A})\lambda_2(\mathbf{A}) = \det(\mathbf{A}) \geq 0$。$\square$

**例2.21.** 考虑矩阵

$$\mathbf{A} = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}, \quad \mathbf{B} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 0.1 \end{pmatrix}.$$

矩阵 $\mathbf{A}$ 是正定的，因为

$$\operatorname{Tr}(\mathbf{A}) = 4 + 3 = 7 > 0, \quad \det(\mathbf{A}) = 4 \cdot 3 - 1 \cdot 1 = 11 > 0.$$

至于矩阵 $\mathbf{B}$，我们有

$$\operatorname{Tr}(\mathbf{B}) = 1 + 1 + 0.1 = 2.1 > 0, \quad \det(\mathbf{B}) = 0.$$

然而，尽管 $\mathbf{B}$ 的迹和行列式均为非负，我们不能得出该矩阵是半正定的结论，因为命题2.20仅对 $2 \times 2$ 矩阵有效。在这个具体例子中，我们可以证明（甚至无需计算特征值）$\mathbf{B}$ 是不定的。事实上，

$$\mathbf{e}_1^T \mathbf{B} \mathbf{e}_1 > 0,$$
$$(\mathbf{e}_2 - \mathbf{e}_3)^T \mathbf{B} (\mathbf{e}_2 - \mathbf{e}_3) = -0.9 < 0. \quad \blacksquare$$

## 2.2. 矩阵的分类

对于任意半正定矩阵 **A**，我们可以按如下方式定义其平方根矩阵 **A**$^{\frac{1}{2}}$。令 **A** = **UDU**$^T$ 为 **A** 的谱分解；即 **U** 是一个正交矩阵，**D** = diag($d_1, d_2, \dots, d_n$) 是一个对角矩阵，其对角元素是 **A** 的特征值。由于 **A** 是半正定的，我们有 $d_1, d_2, \dots, d_n \ge 0$，因此可以定义

$$\mathbf{A}^{\frac{1}{2}} = \mathbf{UEU}^T,$$

其中 **E** = diag($\sqrt{d_1}, \sqrt{d_2}, \dots, \sqrt{d_n}$)。显然，

$$\mathbf{A}^{\frac{1}{2}}\mathbf{A}^{\frac{1}{2}} = \mathbf{UEU}^T\mathbf{UEU}^T = \mathbf{UEEU}^T = \mathbf{UDU}^T = \mathbf{A}.$$

矩阵 **A**$^{\frac{1}{2}}$ 也被称为 *半正定平方根*。尽管分解对 (**U**, **D**) 的选择不唯一，但已知半正定平方根是唯一的。一个著名的正定性检验方法是 *主子式判据*。给定一个 $n \times n$ 矩阵，其左上角 $k \times k$ 子矩阵的行列式称为 *第 k 阶主子式*，记为 $D_k(\mathbf{A})$。例如，$3 \times 3$ 矩阵

$$\mathbf{A} = \begin{pmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{pmatrix}$$

的主子式为

$$D_1(\mathbf{A}) = a_{11}, \quad D_2(\mathbf{A}) = \det \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}, \quad D_3(\mathbf{A}) = \det \begin{pmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{pmatrix}.$$

主子式判据指出，一个对称矩阵是正定的，当且仅当其所有主子式均为正。

> **定理 2.22（主子式判据）。** 设 **A** 是一个 $n \times n$ 对称矩阵。则 **A** 是正定的，当且仅当 $D_1(\mathbf{A}) > 0, D_2(\mathbf{A}) > 0, \dots, D_n(\mathbf{A}) > 0$。

请注意，主子式判据是用于检测矩阵正定性的工具。它不能用于检测正*半定性*。

**例 2.23。** 设

$$\mathbf{A} = \begin{pmatrix} 4 & 2 & 3 \\ 2 & 3 & 2 \\ 3 & 2 & 4 \end{pmatrix}, \quad \mathbf{B} = \begin{pmatrix} 2 & 2 & 2 \\ 2 & 2 & 2 \\ 2 & 2 & -1 \end{pmatrix}, \quad \mathbf{C} = \begin{pmatrix} -4 & 1 & 1 \\ 1 & -4 & 1 \\ 1 & 1 & -4 \end{pmatrix}.$$

矩阵 **A** 是正定的，因为

$$D_1(\mathbf{A}) = 4 > 0, \quad D_2(\mathbf{A}) = \det \begin{pmatrix} 4 & 2 \\ 2 & 3 \end{pmatrix} = 8 > 0, \quad D_3(\mathbf{A}) = \det \begin{pmatrix} 4 & 2 & 3 \\ 2 & 3 & 2 \\ 3 & 2 & 4 \end{pmatrix} = 13 > 0.$$

矩阵 **B** 的主子式是非负的：$D_1(\mathbf{B}) = 2, D_2(\mathbf{B}) = D_3(\mathbf{B}) = 0$；然而，由于它们不是正数，主子式判据除了能说明该矩阵不是正定的之外，无法提供关于其符号的任何信息。由于该矩阵同时具有正和负的对角元素，它实际上是不定的（参见引理 2.16）。至于矩阵 **C**，我们将证明它是负定的。为此，我们将使用主子式判据来证明 $-\mathbf{C}$ 是正定的：

$$D_1(-\mathbf{C}) = 4 > 0, \quad D_2(-\mathbf{C}) = \det \begin{pmatrix} 4 & -1 \\ -1 & 4 \end{pmatrix} = 15 > 0,$$

$$D_3(-\mathbf{C}) = \det \begin{pmatrix} 4 & -1 & -1 \\ -1 & 4 & -1 \\ -1 & -1 & 4 \end{pmatrix} = 50 > 0.$$

一个已知为半正定的重要矩阵类别是 *对角占优* 矩阵。

**定义 2.24（对角占优矩阵）。** *设 A 是一个对称 $n \times n$ 矩阵。则*

1. **A 被称为** *对角占优*，如果

$$|A_{ii}| \geq \sum_{j \neq i} |A_{ij}|$$

*对所有 $i = 1, 2, \ldots, n$ 成立，*

2. **A 被称为** *严格对角占优*，如果

$$|A_{ii}| > \sum_{j \neq i} |A_{ij}|$$

*对所有 $i = 1, 2, \ldots, n$ 成立。*

我们现在将证明，具有非负对角元素的对角占优矩阵是半正定的，而具有正对角元素的严格对角占优矩阵是正定的。

**定理 2.25（对角占优矩阵的正（半）定性）。**

(a) *设 A 是一个对称 $n \times n$ 对角占优矩阵，其对角元素非负。则 A 是半正定的。*

(b) *设 A 是一个对称 $n \times n$ 严格对角占优矩阵，其对角元素为正。则 A 是正定的。*

**证明。** (a) 假设存在矛盾，即 A 有一个负特征值 $\lambda$，并令 $\mathbf{u} \neq 0$ 为对应的特征向量。令 $i \in \{1, 2, \ldots, n\}$ 为使得 $|u_i|$ 在 $|u_1|, |u_2|, \ldots, |u_n|$ 中最大的索引。则由等式 $\mathbf{Au} = \lambda \mathbf{u}$ 我们有

$$|A_{ii} - \lambda| \cdot |u_i| = \left| \sum_{j \neq i} A_{ij} u_j \right| \leq \left( \sum_{j \neq i} |A_{ij}| \right) |u_i| \leq |A_{ii}| |u_i|,$$

这意味着 $|A_{ii} - \lambda| \leq |A_{ii}|$，这与 $\lambda$ 的负性和 $A_{ii}$ 的非负性相矛盾。

(b) 由于由 (a) 部分我们知道 A 是半正定的，我们只需要证明 A 没有零特征值。假设存在矛盾，即存在一个零特征值，这意味着存在一个向量 $\mathbf{u} \neq 0$ 使得 $\mathbf{Au} = 0$。那么，类似于 (a) 部分的证明，令 $i \in \{1, 2, \dots, n\}$ 为使得 $|u_i|$ 在 $|u_1|, |u_2|, \dots, |u_n|$ 中最大的索引，我们得到

$$|A_{ii}| \cdot |u_i| = \left| \sum_{j \neq i} A_{ij} u_j \right| \leq \left( \sum_{j \neq i} |A_{ij}| \right) |u_i| < |A_{ii}| |u_i|,$$

这显然是不可能的，从而确立了 $\mathbf{A}$ 是正定的事实。$\square$

#### 2.3 二阶最优性条件

我们首先陈述必要的二阶最优性条件。

**定理 2.26（必要的二阶最优性条件）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $f$ 在 $U$ 上二次连续可微，且 $\mathbf{x}^* \in U$ 是一个驻点。则以下成立：

(a) 如果 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的局部极小点，则 $\nabla^2 f(\mathbf{x}^*) \succeq 0$。

(b) 如果 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的局部极大点，则 $\nabla^2 f(\mathbf{x}^*) \preceq 0$。

**证明。** (a) 由于 $\mathbf{x}^*$ 是局部极小点，存在一个球 $B(\mathbf{x}^*, r) \subseteq U$，使得对于所有 $\mathbf{x} \in B(\mathbf{x}^*, r)$ 有 $f(\mathbf{x}) \geq f(\mathbf{x}^*)$。令 $\mathbf{d} \in \mathbb{R}^n$ 为一个非零向量。对于任何 $0 < \alpha < \frac{r}{\|\mathbf{d}\|}$，我们有 $\mathbf{x}^*_\alpha \equiv \mathbf{x}^* + \alpha \mathbf{d} \in B(\mathbf{x}^*, r)$，因此对于任何这样的 $\alpha$

$$f(\mathbf{x}^*_\alpha) \geq f(\mathbf{x}^*). \tag{2.2}$$

另一方面，根据线性近似定理（定理 1.24），存在一个向量 $\mathbf{z}_\alpha \in [\mathbf{x}^*, \mathbf{x}^*_\alpha]$ 使得

$$f(\mathbf{x}^*_\alpha) - f(\mathbf{x}^*) = \nabla f(\mathbf{x}^*)^T (\mathbf{x}^*_\alpha - \mathbf{x}^*) + \frac{1}{2} (\mathbf{x}^*_\alpha - \mathbf{x}^*)^T \nabla^2 f(\mathbf{z}_\alpha) (\mathbf{x}^*_\alpha - \mathbf{x}^*).$$

由于 $\mathbf{x}^*$ 是 $f$ 的驻点，并且根据 $\mathbf{x}^*_\alpha$ 的定义，上式简化为

$$f(\mathbf{x}^*_\alpha) - f(\mathbf{x}^*) = \frac{\alpha^2}{2} \mathbf{d}^T \nabla^2 f(\mathbf{z}_\alpha) \mathbf{d}. \tag{2.3}$$

结合 (2.2) 和 (2.3)，可得对于任何 $\alpha \in (0, \frac{r}{\|\mathbf{d}\|})$，不等式 $\mathbf{d}^T \nabla^2 f(\mathbf{z}_\alpha) \mathbf{d} \geq 0$ 成立。最后，利用当 $\alpha \to 0^+$ 时 $\mathbf{z}_\alpha \to \mathbf{x}^*$ 以及 Hessian 矩阵的连续性，我们得到 $\mathbf{d}^T \nabla^2 f(\mathbf{x}^*) \mathbf{d} \geq 0$。由于最后一个不等式对任何 $\mathbf{d} \in \mathbb{R}^n$ 都成立，所需结果得证。

(b) (b) 的证明可通过对函数 $-f$ 应用 (a) 部分的结果立即得出。$\square$

最后一个结果描述了局部最优性的必要条件。下一个定理陈述了严格局部最优性的充分条件。

**定理 2.27（充分的二阶最优性条件）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $f$ 在 $U$ 上二次连续可微，且 $\mathbf{x}^* \in U$ 是一个驻点。则以下成立：

(a) 如果 $\nabla^2 f(\mathbf{x}^*) \succ 0$，则 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的严格局部极小点。

(b) 如果 $\nabla^2 f(\mathbf{x}^*) \prec 0$，则 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的严格局部极大点。

## 2.3. 二阶最优性条件

证明。我们将证明(a)部分。(b)部分可通过考虑函数 $-f$ 得出。假设 $\mathbf{x}^* \in U$ 是一个满足 $\nabla^2 f(\mathbf{x}^*) \succ 0$ 的驻点。由于海森矩阵是连续的，因此存在一个球 $B(\mathbf{x}^*, r) \subseteq U$（$r > 0$），使得对于任意 $\mathbf{x} \in B(\mathbf{x}^*, r)$，都有 $\nabla^2 f(\mathbf{x}) \succ 0$。根据线性近似定理（定理1.24），对于任意 $\mathbf{x} \in B(\mathbf{x}^*, r)$，存在一个向量 $\mathbf{z}_{\mathbf{x}} \in [\mathbf{x}^*, \mathbf{x}]$（因此 $\mathbf{z}_{\mathbf{x}} \in B(\mathbf{x}^*, r)$），使得

$$f(\mathbf{x}) - f(\mathbf{x}^*) = \frac{1}{2}(\mathbf{x} - \mathbf{x}^*)^T \nabla^2 f(\mathbf{z}_{\mathbf{x}})(\mathbf{x} - \mathbf{x}^*). \tag{2.4}$$

由于 $\nabla^2 f(\mathbf{z}_{\mathbf{x}}) \succ 0$，由(2.4)可知，对于任意 $\mathbf{x} \in B(\mathbf{x}^*, r)$ 且 $\mathbf{x} \neq \mathbf{x}^*$，不等式 $f(\mathbf{x}) > f(\mathbf{x}^*)$ 成立，这意味着 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的严格局部最小点。$\square$

请注意，充分条件蕴含了更强的严格局部最优性性质。然而，海森矩阵的正定性并非严格局部最优性的必要条件。例如，一维函数 $f(x) = x^4$ 在 $\mathbb{R}$ 上于 $x = 0$ 处有一个严格局部最小点，但 $f''(0)$ 并非正数。另一个重要概念是鞍点。

**定义 2.28（鞍点）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $f$ 在 $U$ 上连续可微。如果驻点 $\mathbf{x}^* \in U$ 既不是 $f$ 在 $U$ 上的局部最小点，也不是局部最大点，则称其为 $f$ 在 $U$ 上的**鞍点**。

下一个结果给出了一个驻点成为鞍点的关于海森矩阵性质的充分条件。

**定理 2.29（鞍点的充分条件）。** 设 $f : U \to \mathbb{R}$ 是定义在开集 $U \subseteq \mathbb{R}^n$ 上的函数。假设 $f$ 在 $U$ 上二阶连续可微，且 $\mathbf{x}^* \in U$ 是一个驻点。如果 $\nabla^2 f(\mathbf{x}^*)$ 是一个不定矩阵，则 $\mathbf{x}^*$ 是 $f$ 在 $U$ 上的鞍点。

证明。由于 $\nabla^2 f(\mathbf{x}^*)$ 是不定的，它至少有一个正特征值 $\lambda > 0$，对应一个归一化的特征向量，我们记为 $\mathbf{v}$。由于 $U$ 是开集，因此存在 $r > 0$ 使得 $B[\mathbf{x}^*, r] \subseteq U$，特别地，对于任意 $\alpha \in (0, r)$，有 $\mathbf{x}^* + \alpha \mathbf{v} \in U$。根据二次近似定理（定理1.25）并回顾 $\nabla f(\mathbf{x}^*) = 0$，我们有存在一个函数 $g : \mathbb{R}_{++} \to \mathbb{R}$ 满足

$$\frac{g(t)}{t} \to 0 \text{ 当 } t \to 0, \tag{2.5}$$

使得对于任意 $\alpha \in (0, r)$

$$f(\mathbf{x}^* + \alpha \mathbf{v}) = f(\mathbf{x}^*) + \frac{\alpha^2}{2} \mathbf{v}^T \nabla^2 f(\mathbf{x}^*) \mathbf{v} + g(\alpha^2 \|\mathbf{v}\|^2)$$
$$= f(\mathbf{x}^*) + \frac{\lambda \alpha^2}{2} \|\mathbf{v}\|^2 + g(\|\mathbf{v}\|^2 \alpha^2).$$

由于 $\|\mathbf{v}\| = 1$，上式可改写为

$$f(\mathbf{x}^* + \alpha \mathbf{v}) = f(\mathbf{x}^*) + \frac{\lambda \alpha^2}{2} + g(\alpha^2).$$

由(2.5)可知，存在 $\varepsilon_1 \in (0, r)$，使得对于所有 $\alpha \in (0, \varepsilon_1)$，有 $g(\alpha^2) > -\frac{\lambda}{2} \alpha^2$，因此对于所有 $\alpha \in (0, \varepsilon_1)$，有 $f(\mathbf{x}^* + \alpha \mathbf{v}) > f(\mathbf{x}^*)$。这表明 $\mathbf{x}^*$ 不可能是 $f$ 在 $U$ 上的局部最大点。类似的论证——利用 $\nabla^2 f(\mathbf{x}^*)$ 对应于负特征值的特征向量——表明 $\mathbf{x}^*$ 不可能是 $f$ 在 $U$ 上的局部最小点，从而确立了 $\mathbf{x}^*$ 是鞍点的结论。$\square$

另一个重要问题是判断一个函数是否确实具有全局最小化点或最大化点。这就是*达到性*或*存在性*问题。一个非常著名的结果是魏尔斯特拉斯定理，它指出连续函数在紧集上能达到其最小值和最大值。

**定理 2.30（魏尔斯特拉斯定理）。** *设 $f$ 是定义在非空紧集 $C \subseteq \mathbb{R}^n$ 上的连续函数。则存在 $f$ 在 $C$ 上的全局最小点和 $f$ 在 $C$ 上的全局最大点。*

当底层集合非紧时，魏尔斯特拉斯定理不能保证解的存在性，但函数 $f$ 的某些性质即使在非紧的情况下也能保证最优值的达到。这种性质的一个例子是*强制性*。

**定义 2.31（强制性）。** *设 $f : \mathbb{R}^n \to \mathbb{R}$ 是定义在 $\mathbb{R}^n$ 上的连续函数。如果*
$$\lim_{\|\mathbf{x}\| \to \infty} f(\mathbf{x}) = \infty,$$
*则称函数 $f$ 是**强制的**。*

强制函数的一个重要性质（本书将频繁使用）是，强制函数在任何闭集上总能达到全局最小点。

**定理 2.32（强制性下的达到性）。** *设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个连续且强制的函数，并设 $S \subseteq \mathbb{R}^n$ 是一个非空闭集。则 $f$ 在 $S$ 上存在全局最小点。*

**证明。** 设 $\mathbf{x}_0 \in S$ 是 $S$ 中的任意一点。由于函数是强制的，因此存在 $M > 0$ 使得
$$f(\mathbf{x}) > f(\mathbf{x}_0) \text{ 对于任意满足 } \|\mathbf{x}\| > M \text{ 的 } \mathbf{x}. \tag{2.6}$$
由于 $f$ 在 $S$ 上的任何全局最小点 $\mathbf{x}^*$ 都满足 $f(\mathbf{x}^*) \leq f(\mathbf{x}_0)$，由(2.6)可知，$f$ 在 $S$ 上的全局最小点集合与 $f$ 在 $S \cap B[0, M]$ 上的全局最小点集合相同。集合 $S \cap B[0, M]$ 是紧且非空的，因此根据魏尔斯特拉斯定理，存在 $f$ 在 $S \cap B[0, M]$ 上的全局最小点，从而也存在于 $S$ 上。$\square$

**例 2.33。** 考虑函数 $f(x_1, x_2) = x_1^2 + x_2^2$ 在集合
$$C = \{(x_1, x_2) : x_1 + x_2 \leq -1\}$$
上。集合 $C$ 是无界的，因此魏尔斯特拉斯定理不能保证 $f$ 在 $C$ 上存在全局最小点，但由于 $f$ 是强制的且 $C$ 是闭的，定理2.32确实保证了这样一个全局最小点的存在。在这个例子中找到全局最小点也并非难事。有两种可能。一种可能是全局最小点在 $C$ 的内部，那么根据定理2.6，$\nabla f(\mathbf{x}) = 0$，这意味着 $\mathbf{x} = 0$，但零向量不在 $C$ 中，这是不可能的。另一种可能是全局最小点在 $C$ 的边界 $\text{bd}(C) = \{(x_1, x_2) : x_1 + x_2 = -1\}$ 上达到。然后我们可以将 $x_1 = -x_2 - 1$ 代入目标函数，将问题重新表述为在 $\mathbb{R}$ 上最小化 $g(x_2) = (-1 - x_2)^2 + x_2^2$ 的一维优化问题。由于 $g'(x_2) = 2(1 + x_2) + 2x_2$，可知 $g'$ 有唯一根 $x_2 = -0.5$，因此 $x_1 = -0.5$。由于 $(x_1, x_2) = (-0.5, -0.5)$ 是全局最小点的唯一候选点，并且*必须*至少存在一个全局最小点，因此 $(x_1, x_2) = (-0.5, -0.5)$ 是 $f$ 在 $C$ 上的全局最小点。

**例 2.34。** 考虑函数
$$f(x_1, x_2) = 2x_1^3 + 3x_2^2 + 3x_1^2x_2 - 24x_2$$
在 $\mathbb{R}^2$ 上。让我们找出 $f$ 在 $\mathbb{R}^2$ 上的所有驻点并对其进行分类。首先，
$$\nabla f(\mathbf{x}) = \begin{pmatrix} 6x_1^2 + 6x_1x_2 \\ 6x_2 + 3x_1^2 - 24 \end{pmatrix}.$$
因此，驻点满足
$$6x_1^2 + 6x_1x_2 = 0, \quad 6x_2 + 3x_1^2 - 24 = 0.$$
第一个方程等同于 $6x_1(x_1 + x_2) = 0$，意味着要么 $x_1 = 0$，要么 $x_1 + x_2 = 0$。如果 $x_1 = 0$，则由第二个方程得 $x_2 = 4$。如果 $x_1 + x_2 = 0$，则将 $x_1 = -x_2$ 代入第二个方程得到方程 $3x_2^2 - 6x_1 - 24 = 0$，其解为 $x_1 = 4, -2$。总体而言，函数 $f$ 的驻点为 $(0, 4), (4, -4), (-2, 2)$。$f$ 的海森矩阵为
$$\nabla^2 f(x_1, x_2) = 6 \begin{pmatrix} 2x_1 + x_2 & x_1 \\ x_1 & 1 \end{pmatrix}.$$
对于驻点 $(0, 4)$，我们有
$$\nabla^2 f(0, 4) = 6 \begin{pmatrix} 4 & 0 \\ 0 & 1 \end{pmatrix},$$
这是一个正定矩阵，因为它是对角线上元素为正的对角矩阵（见引理2.19）。因此，$(0, 4)$ 是一个严格局部最小点。它不是全局最小点，因为这样的点不存在，因为函数 $f$ 不是下有界的：
$$f(x_1, 0) = 2x_1^3 \to -\infty \text{ 当 } x_1 \to -\infty.$$
$f$ 在 $(4, -4)$ 处的海森矩阵为
$$\nabla^2 f(4, -4) = 6 \begin{pmatrix} 4 & 4 \\ 4 & 1 \end{pmatrix}.$$
由于 $\det(\nabla^2 f(4, -4)) = -6^2 \cdot 12 < 0$，可知 $(4, -4)$ 处的海森矩阵是不定的。实际上，行列式是其两个特征值的乘积——一个必须为正，另一个为负。因此，根据定理2.29，$(4, -4)$ 是一个鞍点。在 $(-2, 2)$ 处的海森矩阵为
$$\nabla^2 f(-2, 2) = 6 \begin{pmatrix} -2 & -2 \\ -2 & 1 \end{pmatrix},$$

## 2.3. 二阶最优性条件

例 2.35. 设

$$f(x_1, x_2) = (x_1^2 + x_2^2 - 1)^2 + (x_2^2 - 1)^2.$$

$f$ 的梯度为

$$\nabla f(\mathbf{x}) = 4 \begin{pmatrix} (x_1^2 + x_2^2 - 1)x_1 \\ (x_1^2 + x_2^2 - 1)x_2 + (x_2^2 - 1)x_2 \end{pmatrix}.$$

驻点满足

$$(x_1^2 + x_2^2 - 1)x_1 = 0, \tag{2.7}$$
$$(x_1^2 + x_2^2 - 1)x_2 + (x_2^2 - 1)x_2 = 0. \tag{2.8}$$

由方程 (2.7)，有两种情况：第一种，$x_1 = 0$，然后由方程 (2.8) $x_2$ 等于 $0, 1, -1$ 中的一个值；第二种情况是 $x_1^2 + x_2^2 = 1$，然后由方程 (2.8)，我们有 $x_2 = 0, \pm 1$，因此 $x_1$ 分别为 $\pm 1, 0$。总体而言，有 5 个驻点：$(0,0), (1,0), (-1,0), (0,1), (0,-1)$。函数的 Hessian 矩阵为

$$\nabla^2 f(\mathbf{x}) = 4 \begin{pmatrix} 3x_1^2 + x_2^2 - 1 & 2x_1x_2 \\ 2x_1x_2 & x_1^2 + 6x_2^2 - 2 \end{pmatrix}.$$

由于

$$\nabla^2 f(0,0) = 4 \begin{pmatrix} -1 & 0 \\ 0 & -2 \end{pmatrix} < 0,$$

因此 $(0,0)$ 是一个严格的局部极大值点。由于 $f(x_1,0) = (x_1^2 - 1)^2 + 1 \to \infty$ 当 $x_1 \to \infty$，该函数无上界，因此 $(0,0)$ 不是全局极大值点。此外，

$$\nabla^2 f(1,0) = \nabla^2 f(-1,0) = 4 \begin{pmatrix} 2 & 0 \\ 0 & -1 \end{pmatrix},$$

这是一个不定矩阵，因此 $(1,0)$ 和 $(-1,0)$ 是鞍点。最后，

$$\nabla^2 f(0,1) = \nabla^2 f(0,-1) = 4 \begin{pmatrix} 0 & 0 \\ 0 & 4 \end{pmatrix} \geq 0.$$

$f$ 在 $(0,1)$ 和 $(0,-1)$ 处的 Hessian 矩阵是半正定的，这一事实不足以断定它们是局部极小值点；它们可能是鞍点。然而，在这种情况下，不难看出 $(0,1)$ 和 $(0,-1)$ 实际上是*全局极小值点*，因为 $f(0,1) = f(0,-1) = 0$，且函数有下界 0。注意，由于存在两个全局极小值点，它们是*非严格*全局极小值，但它们实际上是*严格*局部极小值点，因为每个点都有一个邻域，在该邻域内它是唯一的极小值点。该函数的等高线图和曲面图绘制在图 2.3 中。■

例 2.36. 回到例 2.3，我们现在将研究函数

$$f(x,y) = \frac{x+y}{x^2+y^2+1}$$

的驻点。

函数的梯度为

$$\nabla f(x,y) = \frac{1}{(x^2+y^2+1)^2} \begin{pmatrix} (x^2+y^2+1) - 2(x+y)x \\ (x^2+y^2+1) - 2(x+y)y \end{pmatrix}.$$

因此，函数的驻点满足

$$-x^2 - 2xy + y^2 = -1,$$
$$x^2 - 2xy - y^2 = -1.$$

将两个方程相加得到方程 $xy = \frac{1}{2}$。将两个方程相减得到 $x^2 = y^2$，结合 $x$ 和 $y$ 同号的事实，这意味着 $x = y$。因此，我们得到

$$x^2 = \frac{1}{2},$$

其解为 $x = \pm \frac{1}{\sqrt{2}}$。因此，函数有两个驻点，即 $(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ 和 $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$。我们现在将证明例 2.3 中给出的陈述是正确的：$(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ 是 $f$ 在 $\mathbb{R}^2$ 上的全局极大值点，而 $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$ 是 $f$ 在 $\mathbb{R}^2$ 上的全局极小值点。确实，注意 $f(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}) = \frac{1}{\sqrt{2}}$。此外，对于任意 $(x, y)^T \in \mathbb{R}^2$，

$$f(x, y) = \frac{x + y}{x^2 + y^2 + 1} \leq \sqrt{2} \frac{\sqrt{x^2 + y^2}}{x^2 + y^2 + 1} \leq \sqrt{2} \max_{t \geq 0} \frac{t}{t^2 + 1},$$

其中第一个不等式来自柯西-施瓦茨不等式。由于对于任意 $t \geq 0$，不等式 $t^2 + 1 \geq 2t$ 成立，我们有对于任意 $(x, y)^T \in \mathbb{R}^2$，$f(x, y) \leq \frac{1}{\sqrt{2}}$。因此，$(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ 达到了函数的最大值，因此是 $f$ 在 $\mathbb{R}^2$ 上的全局极大值点。类似的论证表明 $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$ 是 $f$ 在 $\mathbb{R}^2$ 上的全局极小值点。

例 2.37. 设

$$f(x_1, x_2) = -2x_1^2 + x_1x_2^2 + 4x_1^4.$$

函数的梯度为

$$\nabla f(\mathbf{x}) = \begin{pmatrix} -4x_1 + x_2^2 + 16x_1^3 \\ 2x_1x_2 \end{pmatrix},$$

驻点满足方程组

$$-4x_1 + x_2^2 + 16x_1^3 = 0,$$
$$2x_1x_2 = 0.$$

由第二个方程，我们得到要么 $x_1 = 0$，要么 $x_2 = 0$（或两者都为零）。如果 $x_1 = 0$，那么由第一个方程，我们有 $x_2 = 0$。如果 $x_2 = 0$，那么由第一个方程 $-4x_1 + 16x_1^3 = 0$，因此 $x_1(-1 + 4x_1^2) = 0$，所以 $x_1$ 是 $0, 0.5, -0.5$ 这三个值之一。因此函数有三个驻点：$(0,0), (0.5,0), (-0.5,0)$。$f$ 的 Hessian 矩阵为

$$\nabla^2 f(x_1, x_2) = \begin{pmatrix} -4 + 48x_1^2 & 2x_2 \\ 2x_2 & 2x_1 \end{pmatrix}.$$

由于

$$\nabla^2 f(0.5, 0) = \begin{pmatrix} 8 & 0 \\ 0 & 1 \end{pmatrix} > 0,$$

因此 $(0.5,0)$ 是 $f$ 的一个严格局部极小值点。它不是*全局*极小值点，因为函数无下界：$f(-1, x_2) = 2 - x_2^2 \to -\infty$ 当 $x_2 \to \infty$。至于驻点 $(-0.5,0)$，

$$\nabla^2 f(-0.5, 0) = \begin{pmatrix} 8 & 0 \\ 0 & -1 \end{pmatrix},$$

因此由于 Hessian 矩阵是不定的，$(-0.5,0)$ 是 $f$ 的一个鞍点。最后，$f$ 在驻点 $(0,0)$ 处的 Hessian 矩阵为

$$\nabla^2 f(0, 0) = \begin{pmatrix} -4 & 0 \\ 0 & 0 \end{pmatrix}.$$

Hessian 矩阵是半负定的这一事实意味着 $(0,0)$ 要么是 $f$ 的局部极大值点，要么是鞍点。注意

$$f(\alpha^4, \alpha) = -2\alpha^8 + \alpha^6 + 4\alpha^{16} = \alpha^6(-2\alpha^2 + 1 + 4\alpha^{10}).$$

很容易看出，对于足够小的 $\alpha > 0$，上述表达式为正。类似地，

$$f(-\alpha^4, \alpha) = -2\alpha^8 - \alpha^6 + 4\alpha^{16} = \alpha^6(-2\alpha^2 - 1 + 4\alpha^{10}),$$

#### 2.4 全局最优性条件

上一节描述的条件最多只能保证驻点的局部最优性，因为它们只利用了局部信息：给定点处的梯度和 Hessian 矩阵的值。确保点全局最优性的条件必须使用全局信息。例如，当函数的 Hessian 矩阵总是半正定时，所有驻点也都是全局极小值点。稍后，我们将把这个性质称为凸性。

> **定理 2.38.** 设 $f$ 是定义在 $\mathbb{R}^n$ 上的二次连续可微函数。假设对于任意 $\mathbf{x} \in \mathbb{R}^n$，$\nabla^2 f(\mathbf{x}) \succeq 0$。设 $\mathbf{x}^* \in \mathbb{R}^n$ 是 $f$ 的一个驻点。那么 $\mathbf{x}^*$ 是 $f$ 的一个全局极小值点。

**证明.** 由线性近似定理（定理 1.24），对于任意 $\mathbf{x} \in \mathbb{R}^n$，存在一个向量 $\mathbf{z}_{\mathbf{x}} \in [\mathbf{x}^*, \mathbf{x}]$ 使得
$$f(\mathbf{x}) - f(\mathbf{x}^*) = \frac{1}{2}(\mathbf{x} - \mathbf{x}^*)^T \nabla^2 f(\mathbf{z}_{\mathbf{x}})(\mathbf{x} - \mathbf{x}^*).$$
由于 $\nabla^2 f(\mathbf{z}_{\mathbf{x}}) \succeq 0$，我们有 $f(\mathbf{x}) \geq f(\mathbf{x}^*)$，这确立了 $\mathbf{x}^*$ 是 $f$ 的一个全局极小值点的事实。$\square$

**例 2.39.** 设
$$f(\mathbf{x}) = x_1^2 + x_2^2 + x_3^2 + x_1x_2 + x_1x_3 + x_2x_3 + (x_1^2 + x_2^2 + x_3^2)^2.$$
那么
$$\nabla f(\mathbf{x}) = \begin{pmatrix} 2x_1 + x_2 + x_3 + 4x_1(x_1^2 + x_2^2 + x_3^2) \\ 2x_2 + x_1 + x_3 + 4x_2(x_1^2 + x_2^2 + x_3^2) \\ 2x_3 + x_1 + x_2 + 4x_3(x_1^2 + x_2^2 + x_3^2) \end{pmatrix}.$$
那么

显然，$\mathbf{x} = \mathbf{0}$ 是一个驻点。我们将证明它是一个全局极小值点。$f$ 的 Hessian 矩阵为

$$\nabla^2 f(\mathbf{x}) = \begin{pmatrix} 2+4(x_1^2+x_2^2+x_3^2)+8x_1^2 & 1+8x_1x_2 & 1+8x_1x_3 \\ 1+8x_1x_2 & 2+4(x_1^2+x_2^2+x_3^2)+8x_2^2 & 1+8x_2x_3 \\ 1+8x_1x_3 & 1+8x_2x_3 & 2+4(x_1^2+x_2^2+x_3^2)+8x_3^2 \end{pmatrix}.$$

该 Hessian 矩阵是半正定的，因为它可以写成以下三个矩阵的和

$$\nabla^2 f(\mathbf{x}) = \mathbf{A} + \mathbf{B}(\mathbf{x}) + \mathbf{C}(\mathbf{x}),$$

其中

$$\mathbf{A} = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}, \quad \mathbf{B}(\mathbf{x}) = 4(x_1^2+x_2^2+x_3^2)\mathbf{I}_3, \quad \mathbf{C}(\mathbf{x}) = \begin{pmatrix} 8x_1^2 & 8x_1x_2 & 8x_1x_3 \\ 8x_1x_2 & 8x_2^2 & 8x_2x_3 \\ 8x_1x_3 & 8x_2x_3 & 8x_3^2 \end{pmatrix}.$$

对于任意 $\mathbf{x} \in \mathbb{R}^3$，上述三个矩阵都是半正定的；确实，$\mathbf{A} \succeq 0$，因为它是具有正对角元素的对角占优矩阵。矩阵 $\mathbf{B}(\mathbf{x})$ 作为单位矩阵的非负倍数，是半正定的，最后，

$$\mathbf{C}(\mathbf{x}) = 8\mathbf{x}\mathbf{x}^T,$$

因此 $\mathbf{C}(\mathbf{x})$ 作为矩阵 $\mathbf{x}\mathbf{x}^T$ 的正倍数是半正定的（见练习 2.6）。总之，$\nabla^2 f(\mathbf{x})$ 作为三个半正定矩阵的和是半正定的（练习 2.4 的简单推广），因此，由定理 2.38，$\mathbf{x} = \mathbf{0}$ 是 $f$ 在 $\mathbb{R}^3$ 上的全局极小值点。$\blacksquare$

#### 2.5 二次函数

二次函数是一类重要的函数，在许多优化问题的建模中很有用。我们现在将定义并推导与这一重要函数类相关的一些基本结果。

**定义 2.40.** $\mathbb{R}^n$ 上的二次函数是形如

$$f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c, \tag{2.9}$$

的函数，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。

我们将经常把 (2.9) 中的矩阵 $\mathbf{A}$ 称为与二次函数 $f$ 相关联的矩阵。二次函数的梯度和 Hessian 矩阵有简单的解析公式：

$$\nabla f(\mathbf{x}) = 2\mathbf{A}\mathbf{x} + 2\mathbf{b}, \tag{2.10}$$
$$\nabla^2 f(\mathbf{x}) = 2\mathbf{A}. \tag{2.11}$$

由上述公式，我们可以推导出二次函数的几个重要性质，这些性质与其驻点有关。

**引理 2.41.** 设 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。那么

- (a) $\mathbf{x}$ 是 $f$ 的驻点当且仅当 $\mathbf{A}\mathbf{x} = -\mathbf{b}$，
- (b) 如果 $\mathbf{A} \succeq 0$，那么 $\mathbf{x}$ 是 $f$ 的全局极小值点当且仅当 $\mathbf{A}\mathbf{x} = -\mathbf{b}$，
- (c) 如果 $\mathbf{A} \succ 0$，那么 $\mathbf{x} = -\mathbf{A}^{-1}\mathbf{b}$ 是 $f$ 的一个严格全局极小值点。

证明。(a) (a)的证明直接由$f$的梯度公式（公式(2.10)）得出。

(b) 由于$\nabla^2 f(\mathbf{x}) = 2\mathbf{A} \succeq 0$，根据定理2.38可知，全局最小值点恰好是驻点，结合(a)部分即得结果。

(c) 当$\mathbf{A} \succ 0$时，向量$\mathbf{x} = -\mathbf{A}^{-1}\mathbf{b}$是方程$\mathbf{A}\mathbf{x} = -\mathbf{b}$的唯一解，因此由(a)和(b)部分可知，它是$f$的唯一全局最小值点。$\square$

我们注意到，当$\mathbf{A} \succ 0$时，$f$的全局最小值点为$\mathbf{x}^* = -\mathbf{A}^{-1}\mathbf{b}$，因此函数的最小值为

$$f(\mathbf{x}^*) = (\mathbf{x}^*)^T \mathbf{A} \mathbf{x}^* + 2\mathbf{b}^T \mathbf{x}^* + c$$
$$= (-\mathbf{A}^{-1}\mathbf{b})^T \mathbf{A} (-\mathbf{A}^{-1}\mathbf{b}) - 2\mathbf{b}^T \mathbf{A}^{-1}\mathbf{b} + c$$
$$= c - \mathbf{b}^T \mathbf{A}^{-1}\mathbf{b}.$$

二次函数的另一个有用性质是，它们是强制的当且仅当关联矩阵$\mathbf{A}$是正定的。

**引理 2.42（二次函数的强制性）。** 设$f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中$\mathbf{A} \in \mathbb{R}^{n \times n}$是对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，$c \in \mathbb{R}$。则$f$是强制的当且仅当$\mathbf{A} \succ 0$。

**证明。** 如果$\mathbf{A} \succ 0$，那么由引理1.11，$\mathbf{x}^T \mathbf{A} \mathbf{x} \geq \alpha \|\mathbf{x}\|^2$，其中$\alpha = \lambda_{\min}(\mathbf{A}) > 0$。因此我们可以写成

$$f(\mathbf{x}) \geq \alpha \|\mathbf{x}\|^2 + 2\mathbf{b}^T \mathbf{x} + c \geq \alpha \|\mathbf{x}\|^2 - 2\|\mathbf{b}\| \cdot \|\mathbf{x}\| + c = \alpha \|\mathbf{x}\| \left( \|\mathbf{x}\| - 2\frac{\|\mathbf{b}\|}{\alpha} \right) + c,$$

其中我们还使用了柯西-施瓦茨不等式。由于显然当$\|\mathbf{x}\| \to \infty$时，$\alpha \|\mathbf{x}\| (\|\mathbf{x}\| - 2\frac{\|\mathbf{b}\|}{\alpha}) + c \to \infty$，因此当$\|\mathbf{x}\| \to \infty$时，$f(\mathbf{x}) \to \infty$，这证明了$f$的强制性。

现在假设$f$是强制的。我们需要证明$\mathbf{A}$是正定的，或者换句话说，它的所有特征值都是正的。我们首先证明不存在负特征值。假设存在一个负特征值；即存在一个非零向量$\mathbf{v} \in \mathbb{R}^n$和$\lambda < 0$使得$\mathbf{A}\mathbf{v} = \lambda \mathbf{v}$。那么

$$f(\alpha \mathbf{v}) = \lambda \|\mathbf{v}\|^2 \alpha^2 + 2(\mathbf{b}^T \mathbf{v})\alpha + c \to -\infty$$

当$\alpha$趋于$\infty$时，这与$f$是强制的假设矛盾。因此我们得出结论，$\mathbf{A}$的所有特征值都是非负的。我们将证明0不能是$\mathbf{A}$的特征值。反证法，假设存在$\mathbf{v} \neq 0$使得$\mathbf{A}\mathbf{v} = 0$。那么对于任意$\alpha \in \mathbb{R}$

$$f(\alpha \mathbf{v}) = 2(\mathbf{b}^T \mathbf{v})\alpha + c.$$

那么如果$\mathbf{b}^T \mathbf{v} = 0$，我们有当$\alpha \to \infty$时，$f(\alpha \mathbf{v}) \to c$。如果$\mathbf{b}^T \mathbf{v} > 0$，那么当$\alpha \to -\infty$时，$f(\alpha \mathbf{v}) \to -\infty$；如果$\mathbf{b}^T \mathbf{v} < 0$，那么当$\alpha \to \infty$时，$f(\alpha \mathbf{v}) \to -\infty$，这与函数的强制性矛盾。因此我们证明了$\mathbf{A}$是正定的。$\square$

最后一个结果描述了二次函数在整个空间上非负这一性质的一个重要刻画。它是性质“$\mathbf{A} \succeq 0$当且仅当对于任意$\mathbf{x} \in \mathbb{R}^n$有$\mathbf{x}^T \mathbf{A} \mathbf{x} \geq 0$”的推广。

## 定理 2.43（二次函数非负性的刻画）。设$f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中$\mathbf{A} \in \mathbb{R}^{n \times n}$是对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，$c \in \mathbb{R}$。则以下两个命题等价：

- (a) 对于所有$\mathbf{x} \in \mathbb{R}^n$，$f(\mathbf{x}) \equiv \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c \geq 0$。
- (b) $\begin{pmatrix} \mathbf{A} & \mathbf{b} \\ \mathbf{b}^T & c \end{pmatrix} \geq 0$。

**证明。** 假设(b)成立。那么特别地，对于任意$\mathbf{x} \in \mathbb{R}^n$，不等式

$$\begin{pmatrix} \mathbf{x} \\ 1 \end{pmatrix}^T \begin{pmatrix} \mathbf{A} & \mathbf{b} \\ \mathbf{b}^T & c \end{pmatrix} \begin{pmatrix} \mathbf{x} \\ 1 \end{pmatrix} \geq 0$$

成立，这等价于不等式$\mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c \geq 0$，从而证明了(a)的有效性。现在，假设(a)成立。我们首先证明$\mathbf{A} \geq 0$。假设$\mathbf{A}$不是半正定的。那么存在一个对应于$\mathbf{A}$的负特征值$\lambda < 0$的特征向量$\mathbf{v}$：

$$\mathbf{A}\mathbf{v} = \lambda \mathbf{v}.$$

因此，对于任意$\alpha \in \mathbb{R}$

$$f(\alpha \mathbf{v}) = \lambda \|\mathbf{v}\|^2 \alpha^2 + 2(\mathbf{b}^T \mathbf{v})\alpha + c \to -\infty$$

当$\alpha \to -\infty$时，这与$f$的非负性矛盾。我们的目标是证明(b)；即我们想证明对于任意$\mathbf{y} \in \mathbb{R}^n$和$t \in \mathbb{R}$

$$\begin{pmatrix} \mathbf{y} \\ t \end{pmatrix}^T \begin{pmatrix} \mathbf{A} & \mathbf{b} \\ \mathbf{b}^T & c \end{pmatrix} \begin{pmatrix} \mathbf{y} \\ t \end{pmatrix} \geq 0,$$

这等价于

$$\mathbf{y}^T \mathbf{A} \mathbf{y} + 2t \mathbf{b}^T \mathbf{y} + c t^2 \geq 0. \tag{2.12}$$

为了证明(2.12)对于任意$\mathbf{y} \in \mathbb{R}^n$和$t \in \mathbb{R}$成立，我们考虑两种情况。如果$t = 0$，那么(2.12)变为$\mathbf{y}^T \mathbf{A} \mathbf{y} \geq 0$，由于我们已经证明了$\mathbf{A} \geq 0$，这是一个有效的不等式。第二种情况是$t \neq 0$。为了证明在这种情况下(2.12)成立，注意(2.12)等同于不等式

$$t^2 f\left(\frac{\mathbf{y}}{t}\right) = t^2 \left[ \left(\frac{\mathbf{y}}{t}\right)^T \mathbf{A} \left(\frac{\mathbf{y}}{t}\right) + 2\mathbf{b}^T \left(\frac{\mathbf{y}}{t}\right) + c \right] \geq 0,$$

根据$f$的非负性，这是成立的。$\square$

### 习题

- 2.1. (o) 求函数$f(x, y) = x^2 + y^2 + 2x - 3y$在单位球$S = B[0, 1] = \{(x, y) : x^2 + y^2 \leq 1\}$上的全局最小值点和最大值点。
- 2.2. 设$\mathbf{a} \in \mathbb{R}^n$是一个非零向量。证明$\mathbf{a}^T \mathbf{x}$在$B[0, 1] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\| \leq 1\}$上的最大值是$\|\mathbf{a}\|$，并且在$\mathbf{x}^* = \frac{\mathbf{a}}{\|\mathbf{a}\|}$处取得。
- 2.3. (o) 求函数$f(x, y) = 2x - 3y$在集合$S = \{(x, y) : 2x^2 + 5y^2 \leq 1\}$上的全局最小值点和最大值点。
- 2.4. 证明如果$\mathbf{A}, \mathbf{B}$是$n \times n$半正定矩阵，那么它们的和$\mathbf{A} + \mathbf{B}$也是半正定的。
- 2.5. 设$\mathbf{A} \in \mathbb{R}^{n \times n}$和$\mathbf{B} \in \mathbb{R}^{m \times m}$是两个对称矩阵。证明以下两个命题等价：
    - (i) $\mathbf{A}$和$\mathbf{B}$是半正定的。
    - (ii) $\begin{pmatrix} \mathbf{A} & 0_{n \times m} \\ 0_{m \times n} & \mathbf{B} \end{pmatrix}$是半正定的。
- 2.6. ($\bullet$) 设$\mathbf{B} \in \mathbb{R}^{n \times k}$，并设$\mathbf{A} = \mathbf{B}\mathbf{B}^T$。
    - (i) 证明$\mathbf{A}$是半正定的。
    - (ii) 证明$\mathbf{A}$是正定的当且仅当$\mathbf{B}$具有满行秩。
- 2.7. (i) 设$\mathbf{A}$是一个$n \times n$对称矩阵。证明$\mathbf{A}$是半正定的当且仅当存在一个矩阵$\mathbf{B} \in \mathbb{R}^{n \times n}$使得$\mathbf{A} = \mathbf{B}\mathbf{B}^T$。
    - (ii) 设$\mathbf{x} \in \mathbb{R}^n$，并设$\mathbf{A}$定义为
    $$A_{ij} = x_i x_j, \quad i, j = 1, 2, \ldots, n.$$
    证明$\mathbf{A}$是半正定的，并且当$n > 1$时，它*不是*正定矩阵。
- 2.8. ($\bullet$) 设$\mathbf{Q} \in \mathbb{R}^{n \times n}$是一个正定矩阵。证明由
    $$\|\mathbf{x}\|_{\mathbf{Q}} = \sqrt{\mathbf{x}^T \mathbf{Q} \mathbf{x}}$$
    定义的“$\mathbf{Q}$-范数”确实是一个范数。
- 2.9. 设$\mathbf{A}$是一个$n \times n$半正定矩阵。
    - (i) 证明对于任意$i \neq j$
    $$A_{ii} A_{jj} \geq A_{ij}^2.$$
    - (ii) 证明如果对于某个$i \in \{1, 2, \ldots, n\}$有$A_{ii} = 0$，那么$\mathbf{A}$的第$i$行全为零。
- 2.10. 设$\mathbf{A}^\alpha$是由
    $$A_{ij}^\alpha = \begin{cases} \alpha, & i = j, \\ 1, & i \neq j. \end{cases}$$
    定义的$n \times n$矩阵（$n > 1$）。证明$\mathbf{A}^\alpha$是半正定的当且仅当$\alpha \geq 1$。
- 2.11. ($\bullet$) 设$\mathbf{d} \in \Delta_n$（$\Delta_n$是单位单纯形）。证明由
    $$A_{ij} = \begin{cases} d_i - d_i^2, & i = j, \\ -d_i d_j, & i \neq j, \end{cases}$$
    定义的$n \times n$矩阵$\mathbf{A}$是半正定的。
- 2.12. 证明一个$2 \times 2$矩阵$\mathbf{A}$是半负定的当且仅当$\text{Tr}(\mathbf{A}) \leq 0$且$\det(\mathbf{A}) \geq 0$。
- 2.13. ($\bullet$) 设$\mathbf{A} \in \mathbb{R}^{n \times n}$是一个对称矩阵。假设存在两个索引$i \neq j$使得$A_{jj}, A_{ij} \neq 0$且$A_{ii} = 0$。证明$\mathbf{A}$是不定的。

### 练习

2.14. (o) 判断以下每个矩阵是正定/负定/半正定/半负定还是不定：

(i) $\mathbf{A} = \begin{pmatrix} 2 & 2 & 0 & 0 \\ 2 & 2 & 0 & 0 \\ 0 & 0 & 3 & 1 \\ 0 & 0 & 1 & 3 \end{pmatrix}$。

(ii) $\mathbf{B} = \begin{pmatrix} 2 & 2 & 2 \\ 2 & 3 & 3 \\ 2 & 3 & 3 \end{pmatrix}$。

(iii) $\mathbf{C} = \begin{pmatrix} 2 & 1 & 3 \\ 1 & 2 & 1 \\ 3 & 1 & 2 \end{pmatrix}$。

(iv) $\mathbf{D} = \begin{pmatrix} -5 & 1 & 1 \\ 1 & -7 & 1 \\ 1 & 1 & -5 \end{pmatrix}$。

(v) $\mathbf{E} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{pmatrix}$。

(vi) $\mathbf{F} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 2 \end{pmatrix}$。

(vii) $\mathbf{G} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & -1 \end{pmatrix}$。

(viii) $\mathbf{H} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 0.5 \end{pmatrix}$。

(ix) $\mathbf{J} = \begin{pmatrix} 1 & 2 & 0 \\ 2 & 4 & 5 \\ 0 & 5 & 6 \end{pmatrix}$。

2.15. (o) 对于以下每个矩阵，确定使其为正定/负定/半正定/半负定/不定的 $\alpha$ 值：

(a) $\mathbf{B}_{\alpha} = \begin{pmatrix} -1 & \alpha & -1 \\ \alpha & -4 & \alpha \\ -1 & \alpha & -1 \end{pmatrix}$。

(b) $\mathbf{E}_{\alpha} = \begin{pmatrix} 1 & \alpha & 0 & 0 \\ \alpha & 2 & \alpha & 0 \\ 0 & \alpha & 2 & \alpha \\ 0 & 0 & \alpha & 1 \end{pmatrix}$。

2.16. (o) 对于以下每个矩阵，确定使其为正定/负定/半正定/半负定/不定的 $\alpha$ 值：

(i) $\mathbf{A}_{\alpha} = \begin{pmatrix} \alpha & 1 \\ 1 & \alpha \end{pmatrix}$。

(ii) $\mathbf{B}_{\alpha} = \begin{pmatrix} \alpha & 1 & 1 \\ 1 & 1 & 0 \\ 1 & 0 & 2 \end{pmatrix}$。

(iii) $\mathbf{C}_{\alpha} = \begin{pmatrix} \alpha & 0 & 1 \\ 0 & \alpha & 0 \\ 1 & 0 & \alpha \end{pmatrix}$。

2.17. ($\bullet$) (舒尔补引理) 设

$\mathbf{D} = \begin{pmatrix} \mathbf{A} & \mathbf{b} \\ \mathbf{b}^T & c \end{pmatrix}$,

其中 $\mathbf{A} \in \mathbb{R}^{n \times n}, \mathbf{b} \in \mathbb{R}^n, c \in \mathbb{R}$。假设 $\mathbf{A} \succ 0$。证明$^1$ $\mathbf{D} \succeq 0$ 当且仅当 $c - \mathbf{b}^T \mathbf{A}^{-1} \mathbf{b} \geq 0$。

2.18. 证明以下矩阵是正定的：

(i) $\mathbf{A} = \mathbf{I} - \mathbf{w}\mathbf{w}^T$，其中 $\mathbf{w} \in \mathbb{R}^n$ 满足 $\|\mathbf{w}\|_2 < 1$。

(ii) $\mathbf{B} = \begin{pmatrix} 1 & \mathbf{v}^T \\ \mathbf{v} & \mathbf{I} \end{pmatrix}$，其中 $\mathbf{v} \in \mathbb{R}^n$ 满足 $\|\mathbf{v}\|_2 < 1$。

$^1$类似地，可以证明 $\mathbf{D} \succ 0$ 当且仅当 $c - \mathbf{b}^T \mathbf{A}^{-1} \mathbf{b} > 0$。

## 第2章. 无约束优化的最优性条件

2.19. 一个方阵 $\mathbf{P}$ 被称为*投影矩阵*，如果 $\mathbf{P} = \mathbf{P}^T$ 且 $\mathbf{P}^2 = \mathbf{P}$。设 $\mathbf{P} \in \mathbb{R}^{n \times n}$ 是一个投影矩阵。证明

- (i) $\mathbf{I} - \mathbf{P}$ 是一个投影矩阵。
- (ii) 对于任意 $\mathbf{x} \in \mathbb{R}^n$，有 $\|\mathbf{P}\mathbf{x}\|_2^2 + \|(\mathbf{I} - \mathbf{P})\mathbf{x}\|_2^2 = \|\mathbf{x}\|_2^2$。
- (iii) $\mathbf{P}$ 是半正定的。
- (iv) 如果 $\mathbf{P} \neq 0$，那么 $\lambda_{\max}(\mathbf{P}) = 1$。

2.20. (o) 对于以下每个函数，判断它是否是强制的。解释你的结论。

- (i) $f(x_1, x_2) = x_1^4 + x_2^4$。
- (ii) $f(x_1, x_2) = e^{x_1^2} + e^{x_2^2} - x_1^{200} - x_2^{200}$。
- (iii) $f(x_1, x_2) = 2x_1^2 - 8x_1x_2 + x_2^2$。
- (iv) $f(x_1, x_2) = 4x_1^2 + 2x_1x_2 + 2x_2^2$。
- (v) $f(x_1, x_2, x_3) = x_1^3 + x_2^3 + x_3^3$。
- (vi) $f(x_1, x_2) = x_1^2 - 2x_1x_2^2 + x_2^4$。
- (vii) $f(\mathbf{x}) = \frac{\mathbf{x}^T \mathbf{A} \mathbf{x}}{\|\mathbf{x}\|_2 + 1}$，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是正定的。
- (viii) $f(\mathbf{x}) = \frac{\mathbf{x}^T \mathbf{A} \mathbf{x}}{\|\mathbf{x}\|_2 + 1}$，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称的。

2.21. (•) 找一个函数 $f : \mathbb{R}^2 \to \mathbb{R}$，它不是强制的，并且满足对于任意 $\alpha \in \mathbb{R}$，
$$\lim_{|x_1| \to \infty} f(x_1, \alpha x_1) = \lim_{|x_2| \to \infty} f(\alpha x_2, x_2) = \infty.$$

2.22. 对于以下每个函数，找出所有驻点，并根据它们是鞍点、严格/非严格局部/全局最小/最大点进行分类：

- (i) (o) $f(x_1, x_2) = (4x_1^2 - x_2)^2$。
- (ii) (•) $f(x_1, x_2, x_3) = x_1^4 - 2x_1^2 + x_2^2 + 2x_2x_3 + 2x_3^2$。
- (iii) (o) $f(x_1, x_2) = 2x_1^3 - 6x_2^2 + 3x_1^2x_2$。
- (iv) (•) $f(x_1, x_2) = x_1^4 + 2x_1^2x_2 + x_2^2 - 4x_1^2 - 8x_1 - 8x_2$。
- (v) (o) $f(x_1, x_2) = (x_1 - 2x_2)^4 + 64x_1x_2$。
- (vi) (•) $f(x_1, x_2) = 2x_1^3 + 3x_2^2 - 2x_1x_2 + 2x_1 - 3x_2$。
- (vii) (o) $f(x_1, x_2) = x_1^2 + 4x_1x_2 + x_2^2 + x_1 - x_2$。
- (viii) (•) $f(x_1, x_2) = x_1^2 - x_1^2x_2^2 + x_2^4$。
- (ix) (o) $f(x_1, x_2, x_3) = x_1^3 - 5x_1^2 - x_2^2 - 2x_3^2 + 2x_1x_2 - 2x_2x_3$。
- (x) (o) $f(x_1, x_2) = x_1^4 + 2x_1^2x_2 + x_2^2 - 4x_1^2 - 8x_1 - 8x_2 + 20$。
- (xi) (o) $f(x_1, x_2, x_3) = x_1^2 + x_2^2 + x_3^2 - 2x_1x_2x_3$。
- (xii) (•) $f(x_1, x_2) = x_1x_2 + \frac{1}{3}(x_1^3 + x_2^3)$。

2.23. (•) 设 $f(x_1, x_2) = x_1^2 - 2x_1x_2^2 + \frac{1}{2}x_2^4$。

(a) 函数 $f$ 是强制的吗？解释你的答案。

(b) 找出 $f$ 的驻点，并根据它们是鞍点、严格/非严格局部/全局最小/最大点进行分类。

2.24. (•) 设 $f$ 是 $\mathbb{R}^n$ 上的二次连续可微函数。假设对于任意 $\mathbf{x} \in \mathbb{R}^n$，有 $\nabla^2 f(\mathbf{x}) \succ 0$。证明 $f$ 的一个驻点必然是一个严格的全局最小点。

2.25. 设 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称的，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。假设 $\mathbf{A} \succeq 0$。证明 $f$ 在 $\mathbb{R}^n$ 上有下界$^2$当且仅当 $\mathbf{b} \in \text{Range}(\mathbf{A}) = \{\mathbf{A}\mathbf{y} : \mathbf{y} \in \mathbb{R}^n\}$。

### 部分习题的完整解答与最终答案

2.1. $\frac{1}{\sqrt{13}}(2, -3)$-全局最大值点。$(x, y) = \frac{1}{\sqrt{13}}(-2, 3)$-全局最小值点。

2.3. $\frac{1}{\sqrt{95}}(-5, 3)$-全局最小值点。$\frac{1}{\sqrt{95}}(5, -3)$-全局最大值点。

2.6. (i) 由以下事实可得：对于任意 $\mathbf{x} \in \mathbb{R}^n$，
$$\mathbf{x}^T \mathbf{A} \mathbf{x} = \mathbf{x}^T \mathbf{B} \mathbf{B}^T \mathbf{x} = \|\mathbf{B}^T \mathbf{x}\|_2^2 \geq 0.$$

(ii) $\mathbf{A}$ 是正定的当且仅当对于任意 $\mathbf{x} \neq 0$，严格不等式 $\mathbf{x}^T \mathbf{A} \mathbf{x} > 0$ 成立。由于 $\mathbf{x}^T \mathbf{A} \mathbf{x} = \|\mathbf{B}^T \mathbf{x}\|_2^2$，因此 $\mathbf{x}^T \mathbf{A} \mathbf{x} > 0$ 当且仅当 $\mathbf{B}^T \mathbf{x} \neq 0$。因此我们得到 $\mathbf{A}$ 是正定的当且仅当
$$\mathbf{B}^T \mathbf{x} \neq 0 \text{ 对于任意 } \mathbf{x} \neq 0,$$
这等价于说 $\mathbf{B}$ 的行是线性无关的，即 $\mathbf{B}$ 具有满行秩。

2.8. 我们将证明范数所需的三个基本性质。

**非负性：** 对于任意 $\mathbf{x} \in \mathbb{R}^n$，由二次型 $\mathbf{x}^T Q \mathbf{x}$ 的非负性，我们有 $\|\mathbf{x}\|_Q = \sqrt{\mathbf{x}^T Q \mathbf{x}} \geq 0$。此外，$\|\mathbf{x}\|_Q = 0$ 当且仅当 $\mathbf{x}^T Q \mathbf{x} = 0$，由 $Q$ 的正定性可知这意味着 $\mathbf{x} = 0$。

**正齐次性：** 对于任意 $\lambda \in \mathbb{R}$ 和 $\mathbf{x} \in \mathbb{R}^n$，
$$\|\lambda \mathbf{x}\|_Q = \sqrt{(\lambda \mathbf{x})^T Q (\lambda \mathbf{x})} = \sqrt{\lambda^2 (\mathbf{x}^T Q \mathbf{x})} = |\lambda| \sqrt{\mathbf{x}^T Q \mathbf{x}} = |\lambda| \cdot \|\mathbf{x}\|_Q,$$
这建立了 Q-范数的正齐次性。

**三角不等式：** 对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，我们有
$$\|\mathbf{x} + \mathbf{y}\|_Q = \sqrt{(\mathbf{x} + \mathbf{y})^T Q (\mathbf{x} + \mathbf{y})} = \sqrt{\mathbf{x}^T Q \mathbf{x} + \mathbf{y}^T Q \mathbf{y} + 2\mathbf{x}^T Q \mathbf{y}}.$$
我们需要证明 $\|\mathbf{x} + \mathbf{y}\|_Q \leq \|\mathbf{x}\|_Q + \|\mathbf{y}\|_Q$，这等价于不等式
$$\sqrt{\mathbf{x}^T Q \mathbf{x} + \mathbf{y}^T Q \mathbf{y} + 2\mathbf{x}^T Q \mathbf{y}} \leq \sqrt{\mathbf{x}^T Q \mathbf{x}} + \sqrt{\mathbf{y}^T Q \mathbf{y}}.$$
两边平方得到
$$\mathbf{x}^T Q \mathbf{x} + \mathbf{y}^T Q \mathbf{y} + 2\mathbf{x}^T Q \mathbf{y} \leq \mathbf{x}^T Q \mathbf{x} + \mathbf{y}^T Q \mathbf{y} + 2\sqrt{(\mathbf{x}^T Q \mathbf{x})(\mathbf{y}^T Q \mathbf{y})}.$$
因此，我们需要证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，
$$\mathbf{x}^T Q \mathbf{y} \leq \sqrt{\mathbf{x}^T Q \mathbf{x}} \sqrt{\mathbf{y}^T Q \mathbf{y}}.$$
上述不等式成立，因为它可以改写为向量 $Q^{1/2}\mathbf{x}, Q^{1/2}\mathbf{y}$ 的柯西-施瓦茨不等式：
$$(Q^{1/2}\mathbf{x})^T (Q^{1/2}\mathbf{y}) \leq \|Q^{1/2}\mathbf{x}\|_2 \cdot \|Q^{1/2}\mathbf{y}\|_2.$$

$^2$一个函数 $f$ 在集合 $C$ 上有下界，如果存在一个常数 $\alpha$，使得对于任意 $\mathbf{x} \in C$，有 $f(\mathbf{x}) \geq \alpha$。

## 第2章 无约束优化的最优性条件

2.11. 我们将根据定义证明半正定性。设 $\mathbf{x} \in \mathbb{R}^n$。则

$$\mathbf{x}^T \mathbf{A} \mathbf{x} = \sum_{i=1}^n d_i x_i^2 - \sum_{i=1}^n \sum_{j=1}^n d_i d_j x_i x_j = \sum_{i=1}^n d_i x_i^2 - \left( \sum_{i=1}^n d_i x_i \right)^2.$$

因此，我们需要证明对于任意 $\mathbf{d} \in \Delta_n$ 和 $\mathbf{x} \in \mathbb{R}^n$，以下不等式成立：

$$\left( \sum_{i=1}^n d_i x_i \right)^2 \leq \sum_{i=1}^n d_i x_i^2.$$

根据柯西-施瓦茨不等式，最后一个不等式是正确的：

$$\left| \sum_{i=1}^n d_i x_i \right| = \left| \sum_{i=1}^n \sqrt{d_i} (\sqrt{d_i} x_i) \right|$$
$$\leq \sqrt{\sum_{i=1}^n d_i} \cdot \sqrt{\sum_{i=1}^n d_i x_i^2} \quad (\text{C-S})$$
$$\underset{\mathbf{d} \in \Delta_n}{=} \sqrt{\sum_{i=1}^n d_i x_i^2}.$$

2.13. 如果一个 $2 \times 2$ 子矩阵是不定的，那么矩阵本身也是不定的。现在，根据由第 $i, j$ 行和列定义的 $2 \times 2$ 子矩阵是不定的这一事实（因为其行列式为负，意味着它有一个负特征值和一个正特征值），可以得出结论。

2.14. (i) 半正定。(ii) 半正定。(iii) 不定。(iv) 负定。(v) 半正定。(vi) 半正定。(vii) 不定。(viii) 不定。(ix) 不定。

2.15. (a) 如果 $|\alpha| > 2$ 则为不定，如果 $|\alpha| \leq 2$ 则为半负定。
(b) 如果 $|\alpha| < 1$ 则为正定，如果 $|\alpha| = 1$ 则为半正定，如果 $|\alpha| > 1$ 则为不定。

2.16. (i) $\alpha > 1$，正定；$\alpha < -1$，负定；$-1 < \alpha < 1$，不定；$\alpha = 1$，半正定（但不是正定）；$\alpha = -1$，半负定（但不是负定）。
(ii) $\alpha > 1.5$，正定；$\alpha = 1.5$，半正定（但不是正定）；$\alpha < 1.5$，不定。
(iii) $\alpha > 1$，正定；$\alpha = 1$，半正定（但不是正定）；$-1 < \alpha < 1$，不定；$\alpha = -1$，半负定（但不是负定）；$\alpha < -1$，负定。

2.17. 矩阵 $\mathbf{D}$ 是半正定的，当且仅当最小化问题

$$\min_{\mathbf{x}, y} \left\{ \begin{pmatrix} \mathbf{x} \\ y \end{pmatrix}^T \begin{pmatrix} \mathbf{A} & \mathbf{b} \\ \mathbf{b}^T & c \end{pmatrix} \begin{pmatrix} \mathbf{x} \\ y \end{pmatrix} = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} y + c y^2 \right\} \quad (2.13)$$

的值是非负的。固定 $y$ 并对 $\mathbf{x}$ 最小化，我们得到最优的 $\mathbf{x}$ 满足 $\mathbf{x} = -y \mathbf{A}^{-1} \mathbf{b}$。将此表达式代回 (2.13) 的目标函数，最小化问题 (2.13) 简化为

$$\min_y \left\{ (c - \mathbf{b}^T \mathbf{A}^{-1} \mathbf{b}) y^2 \right\}.$$

2.20. (i) 强制的。(ii) 强制的。(iii) 非强制的。(iv) 强制的。(v) 非强制的。(vi) 非强制的。(vii) 强制的。(viii) 非强制的。

2.21. 取 $f(x_1, x_2) = [(x_1 - 1)(x_2 - 1)]^2$。则对于任意 $\alpha \neq 0$，

$$f(x_1, \alpha x_1) = [(x_1 - 1)(\alpha x_1 - 1)]^2 = [\alpha x_1^2 - (\alpha + 1)x_1 + 1]^2 \to \infty$$

当 $|x_1| \to \infty$。此外，当 $\alpha = 0$ 时，

$$f(x_1, 0 \cdot x_1) = f(x_1, 0) = (-x_1 + 1)^2 \to \infty$$

当 $|x_1| \to \infty$。由对称性，$f(\alpha x_2, x_2) \to \infty$ 当 $|x_2| \to \infty$。该函数不是强制的，因为如果我们取任意 $\beta > 1$，$(x_1(\beta), x_2(\beta)) \equiv (\beta, 1 + \frac{1}{\beta - 1})$，我们得到一方面，$\|(x_1(\beta), x_2(\beta))\|_2 = \sqrt{\beta^2 + (1 + \frac{1}{\beta - 1})^2} \to \infty$ 当 $\beta \to \infty$，但另一方面，对于所有 $\beta > 1$，$f(x_1(\beta), x_2(\beta)) = 1$，这表明 $f$ 不是强制的。

2.22. (i) 驻点：$\{(x_1, x_2) : 4x_1^2 = x_2\}$。这些都是非严格全局最小点。

(ii) 函数的梯度为

$$\nabla f(\mathbf{x}) = 2 \begin{pmatrix} 2x_1(x_1^2 - 1) \\ x_2 + x_3 \\ x_2 + 2x_3 \end{pmatrix}.$$

驻点条件 $\nabla f(\mathbf{x}) = 0$ 意味着 $x_1 = 0, 1, -1$ 且 $x_2, x_3 = 0$。$f$ 的海森矩阵为

$$\nabla^2 f(\mathbf{x}) = 2 \begin{pmatrix} 2(x_1^2 - 1) + 4x_1^2 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix}.$$

因此，

$$\nabla^2 f(1, 0, 0) = \nabla^2 f(-1, 0, 0) = 2 \begin{pmatrix} 4 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix} \succ 0,$$

所以 $(1, 0, 0)$ 和 $(-1, 0, 0)$ 是严格局部最小点。此外，在 $(0, 0, 0)$ 处的海森矩阵

$$\nabla^2 f(0, 0, 0) = 2 \begin{pmatrix} -2 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix}$$

是不定的，所以 $(0, 0, 0)$ 是一个鞍点。点 $(1, 0, 0)$ 和 $(-1, 0, 0)$ 也是全局最小点，因为对于任意 $x_2, x_3$，$x_2^2 + 2x_2x_3 + 2x_3^2 \geq 0$（相关矩阵是正定的）。此外，对于所有 $x_1$，$x_1^4 - 2x_1^2 \geq -1$，因为 $x_1^4 - 2x_1^2 + 1 = (x_1^2 - 1)^2 \geq 0$。因此，对于所有 $x_1, x_2, x_3$，$f(x_1, x_2, x_3) \geq -1$，并且由于 $f(1, 0, 0) = f(-1, 0, 0) = -1$，因此它们是全局最小点。

(iii) 两个驻点。$(0, 2)$，严格局部最小点。$(0, 0)$，鞍点。

(iv) 驻点是满足以下条件的点

$$\nabla f(x_1, x_2) = \begin{pmatrix} 4x_1^3 + 4x_1x_2 - 8x_1 - 8 \\ 2x_1^2 + 2x_2 - 8 \end{pmatrix} = 0.$$

将第二个方程乘以 $2x_1$，我们得到 $4x_1^3 + 4x_1x_2 = 16x_1$。从第一个方程中减去这个方程，我们得到 $8x_1 = 8$，即 $x_1 = 1$，这立即意味着 $x_2 = 3$。因此，唯一的驻点是 $(1,3)$。海森矩阵为

$$\nabla^2 f(x_1, x_2) = \begin{pmatrix} 12x_1^2 + 4x_2 - 8 & 4x_1 \\ 4x_1 & 2 \end{pmatrix}.$$

特别地，$\nabla^2 f(1,3) = \begin{pmatrix} 16 & 4 \\ 4 & 2 \end{pmatrix} \succ 0$，因此 $(1,3)$ 是一个严格局部最小点。注意

$$f(x_1, x_2) = x_1^4 + 2x_1^2x_2 + x_2^2 - 4x_1^2 - 8x_1 - 8x_2 = (x_1^2 + x_2 - 4)^2 + 4(x_1 - 1)^2 - 20.$$

因此，对于任意 $x_1, x_2$，$f(x_1, x_2) \geq -20$。此外，$f(1,3) = -20$，这意味着 $(1,3)$ 也是 $f$ 的严格全局最小点。

(v) $(0,0)$，鞍点。$(-1, \frac{1}{2}), (1, -\frac{1}{2})$，严格局部最小点，也是全局最小点。

(vi) 梯度和海森矩阵为

$$\nabla f(x_1, x_2) = \begin{pmatrix} 4x_1 - 2x_2 + 2 \\ -2x_1 + 6x_2 - 3 \end{pmatrix}, \nabla^2 f(x_1, x_2) = \begin{pmatrix} 4 & -2 \\ -2 & 6 \end{pmatrix} \succ 0.$$

满足驻点条件 $\nabla f(\mathbf{x}) = 0$ 的唯一点是 $(x_1, x_2) = (-\frac{3}{10}, \frac{4}{10})$，并且由于海森矩阵在整个空间上是正定的，因此它是函数的严格全局最小点。

(vii) $(\frac{1}{2}, -\frac{1}{2})$，鞍点。

(viii) 我们有

$$\nabla f(x_1, x_2) = \begin{pmatrix} 2x_1 - 2x_1x_2^2 \\ -2x_1^2x_2 + 4x_2^3 \end{pmatrix}, \nabla^2 f(x_1, x_2) = \begin{pmatrix} 2 - 2x_2^2 & -4x_1x_2 \\ -4x_1x_2 & -2x_1^2 + 12x_2^2 \end{pmatrix}.$$

驻点是满足 $x_1(1 - x_2^2) = 0$ 和 $x_2(x_1^2 - 2x_2^2) = 0$ 的点。因此，函数的五个驻点是 $(0,0), (\pm\sqrt{2}, \pm1)$。现在，

$$\nabla^2 f(\alpha\sqrt{2}, \beta) = \begin{pmatrix} 0 & -4\alpha\beta\sqrt{2} \\ -4\alpha\beta\sqrt{2} & 8 \end{pmatrix}, \alpha, \beta \in \{-1, 1\}.$$

这是一个不定矩阵，意味着四个点 $(\pm\sqrt{2}, \pm1)$ 是鞍点。现在，

$$\nabla^2 f(0,0) = \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix}.$$

向量 $(0,0)$ 实际上是一个严格局部最小点，因为当 $|x_2| < 1$ 且 $x_1 \neq 0$ 时，$f(x_1, x_2) = x_1^2(1 - x_2^2) + x_2^4 > 0$。它不是全局最小点，因为 $f(x_1, 2) = 16 - 3x_1^2 \to -\infty$ 当 $x_1 \to \infty$。

(ix) $(2, 4, -2)$，鞍点。$(0, 0, 0)$，严格局部最大点。

(x) $(1, 3)$，严格全局最小点。

(xi) $(0, 0, 0)$，严格局部最小点（但不是全局最小点）。$(1, 1, 1), (1, -1, -1), (-1, 1, -1), (-1, -1, 1)$，鞍点。

## 第3章
最小二乘法

### 3.1 ■ 超定系统的“解”

假设我们有一个如下形式的线性系统

$$\mathbf{Ax} = \mathbf{b},$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$。假设该系统是*超定*的，即 $m > n$。此外，我们假设 $\mathbf{A}$ 具有满列秩；也就是说，$\text{rank}(\mathbf{A}) = n$。在这种情况下，系统通常是*不相容*的（无解），而寻找近似解的一种常见方法是选择使残差 $\mathbf{r} = \mathbf{Ax} - \mathbf{b}$ 的 $l_2$-范数平方最小的解：

$$(\text{LS}) \quad \min_{\mathbf{x} \in \mathbb{R}^n} \|\mathbf{Ax} - \mathbf{b}\|_2^2.$$

问题 (LS) 是一个在整个空间上最小化二次函数的问题。二次目标函数由下式给出

$$f(\mathbf{x}) = \mathbf{x}^T \mathbf{A}^T \mathbf{A} \mathbf{x} - 2\mathbf{b}^T \mathbf{A} \mathbf{x} + \|\mathbf{b}\|^2.$$

由于 $\mathbf{A}$ 具有满列秩，因此对于任意 $\mathbf{x} \in \mathbb{R}^n$，都有 $\nabla^2 f(\mathbf{x}) = 2\mathbf{A}^T \mathbf{A} \succ 0$。（否则，如果 $\mathbf{A}$ 不具有满列秩，则只能保证其半正定性。）因此，根据引理 2.41，唯一的驻点

$$\mathbf{x}_{\text{LS}} = (\mathbf{A}^T \mathbf{A})^{-1} \mathbf{A}^T \mathbf{b} \qquad (3.1)$$

是问题 (LS) 的最优解。向量 $\mathbf{x}_{\text{LS}}$ 被称为系统 $\mathbf{Ax} = \mathbf{b}$ 的*最小二乘解*或*最小二乘估计*。通常不写出 $\mathbf{x}_{\text{LS}}$ 的显式表达式，而是写出定义它的相关方程组：

$$(\mathbf{A}^T \mathbf{A})\mathbf{x}_{\text{LS}} = \mathbf{A}^T \mathbf{b}.$$

上述方程组被称为*法方程*。实际上，我们可以省略系统是超定的假设，只保留 $\mathbf{A}$ 具有满列秩的假设。在此假设下 $m \ge n$，当 $m = n$ 时，矩阵 $\mathbf{A}$ 是非奇异的，最小二乘解实际上就是线性系统的解，即 $\mathbf{A}^{-1}\mathbf{b}$。

#### 示例 3.1. 考虑不相容的线性系统

$x_1 + 2x_2 = 0,$
$2x_1 + x_2 = 1,$
$3x_1 + 2x_2 = 1.$

我们将用 $\mathbf{A}$ 和 $\mathbf{b}$ 表示该系统的系数矩阵和右端向量。最小二乘问题可以明确地写为

$\min_{x_1, x_2} (x_1 + 2x_2)^2 + (2x_1 + x_2 - 1)^2 + (3x_1 + 2x_2 - 1)^2.$

本质上，上述问题的解是使三个方程对应的误差平方和最小的向量。为了找到最小二乘解，我们将求解法方程，

$\begin{pmatrix} 1 & 2 \\ 2 & 1 \\ 3 & 2 \end{pmatrix}^T \begin{pmatrix} 1 & 2 \\ 2 & 1 \\ 3 & 2 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\ 2 & 1 \\ 3 & 2 \end{pmatrix}^T \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix},$

即

$\begin{pmatrix} 14 & 10 \\ 10 & 9 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 5 \\ 3 \end{pmatrix}.$

上述系统的解就是最小二乘估计：

$\mathbf{x}_{\text{LS}} = \begin{pmatrix} 15/26 \\ -8/26 \end{pmatrix} = \begin{pmatrix} 0.5769 \\ -0.3077 \end{pmatrix}.$

注意

$\mathbf{A}\mathbf{x}_{\text{LS}} = \begin{pmatrix} -0.038 \\ 0.846 \\ 1.115 \end{pmatrix},$

因此，包含每个方程误差的残差向量为

$\mathbf{A}\mathbf{x}_{\text{LS}} - \mathbf{b} = \begin{pmatrix} -0.038 \\ -0.154 \\ 0.115 \end{pmatrix}.$

误差的总平方和，即最小二乘问题的最优值，为 $(-0.038)^2 + (-0.154)^2 + 0.115^2 = 0.038.$

#### MATLAB 实现

要在 MATLAB 中找到超定线性系统 $\mathbf{A}\mathbf{x} = \mathbf{b}$ 的最小二乘解，应使用反斜杠运算符 \。因此，示例 3.1 可以通过以下命令求解：

```
A=[1, 2; 2, 1; 3, 2];
b=[0; 1; 1];
A\b

ans =
    0.5769
   -0.3077
```

#### Python 实现

在 Python 中有多种方法可以找到线性系统的最小二乘解。我们将使用著名的 NumPy 模块中的函数 `lstsq`。示例 3.1 中的最小二乘解可以通过以下命令求解

```
import numpy as np
A = np.array([[1, 2], [2, 1], [3, 2]])
b = np.array([0, 1, 1])
xls = np.linalg.lstsq(A, b)
print(xls[0])
```

[ 0.57692308 -0.30769231]

### 3.2 数据拟合

最小二乘法被频繁使用的一个领域是数据拟合。我们首先描述线性拟合问题。假设我们给定一组数据点 $(s_i, t_i), i = 1, 2, \dots, m$，其中 $s_i \in \mathbb{R}^n$ 且 $t_i \in \mathbb{R}$，并假设存在如下形式的线性关系近似成立

$t_i = s_i^T \mathbf{x}, \quad i = 1, 2, \dots, m,$

在最小二乘方法中，目标是找到参数向量 $\mathbf{x} \in \mathbb{R}^n$ 来解决问题

$\min_{\mathbf{x} \in \mathbb{R}^n} \sum_{i=1}^m (s_i^T \mathbf{x} - t_i)^2.$

我们也可以将问题写为

$\min_{\mathbf{x} \in \mathbb{R}^n} \|S\mathbf{x} - \mathbf{t}\|^2,$

其中

$S = \begin{pmatrix} -s_1^T - \\ -s_2^T - \\ \vdots \\ -s_m^T - \end{pmatrix}, \quad \mathbf{t} = \begin{pmatrix} t_1 \\ t_2 \\ \vdots \\ t_m \end{pmatrix}.$

**示例 3.2.** 考虑图 3.1 左图中描述的 $\mathbb{R}^2$ 中的 30 个点。30 个 $x$-坐标为 $x_i = (i-1)/29, i = 1, 2, \dots, 30$，对应的 $y$-坐标由 $y_i = 2x_i + 1 + \epsilon_i$ 定义，其中对于每个 $i$，$\epsilon_i = 0.15 \sin(10i^3)$。在此我们注意到，本书自始至终都避免使用 MATLAB 和 Python 中可用的随机数生成器，因为它们会生成不同的随机数序列。生成这些点并绘制它们的命令是

```
MATLAB
x=linspace(0,1,30)';
eps=sin(10*[1:30].^3)';
y=2*x+1+0.15*eps;
plot(x,y,'*')
```

```
Python
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(0, 1, num = 30)
eps = np.sin(10 * np.arange(1, 31)**3)
y = 2 * x + 1 + 0.15 * eps
plt.plot(x, y, '*')
plt.show()
```

(xii) 梯度为 $\nabla f(x_1, x_2) = \begin{pmatrix} x_2 + x_1^2 \\ x_1 + x_2^2 \end{pmatrix}$。因此，驻点是满足 $x_2 + x_1^2 = 0, x_1 + x_2^2 = 0$ 的点。因此，函数的驻点是 $(0,0)$ 和 $(-1,-1)$。海森矩阵为 $\nabla^2 f(x_1, x_2) = \begin{pmatrix} 2x_1 & 1 \\ 1 & 2x_2 \end{pmatrix}$。由于 $\nabla^2 f(0,0) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ 是不定的，因此 $(0,0)$ 是一个鞍点。同样，$\nabla^2 f(-1,-1) = \begin{pmatrix} -2 & 1 \\ 1 & -2 \end{pmatrix}$，并且由于海森矩阵在 $(-1,-1)$ 处是负定的，因此 $(-1,-1)$ 是函数的一个严格局部极大值点。它不是全局极大值点，因为当 $t \to \infty$ 时，$f(t,0) = \frac{1}{3}t^3 \to \infty$。

2.23. (a) 注意
$$f(x_1, x_2) = (x_1 - x_2^2)^2 - 0.5x_2^4.$$
因此，如果我们取 $x_1 = t^2, x_2 = t$，那么 $f(x_1, x_2) = -0.5t^4$，因此当 $t$ 趋于 $\infty$ 时，函数并不趋于 $\infty$。我们得出结论，该函数不是强制性的。

(b) 我们有
$$\nabla f(\mathbf{x}) = \begin{pmatrix} 2x_1 - 2x_2^2 \\ -4x_1x_2 + 2x_2^3 \end{pmatrix}.$$
唯一满足 $\nabla f(\mathbf{x}) = 0$ 的点是 $(x_1, x_2) = (0,0)$。因此，唯一的驻点是 $(x_1, x_2) = (0,0)$。海森矩阵为
$$\nabla^2 f(\mathbf{x}) = \begin{pmatrix} 2 & -4x_2 \\ -4x_2 & -4x_1 + 6x_2^2 \end{pmatrix},$$
因此 $\nabla^2 f(0) = \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix}$，这是半正定的。因此该点要么是鞍点，要么是局部极小值点。然而，它不可能是局部极小值点，因为我们已经证明 $f(t^2, t) = -0.5t^4 < 0 = f(0,0)$。结论是唯一的驻点是 $(0,0)$，并且它是一个鞍点。

2.24. 设 $\mathbf{x}^*$ 是 $f$ 的一个驻点，且 $\mathbf{x} \neq \mathbf{x}^*$。那么根据线性近似定理，存在 $\mathbf{z} \in [\mathbf{x}^*, \mathbf{x}]$ 使得
$$f(\mathbf{x}) = f(\mathbf{x}^*) + \frac{1}{2}(\mathbf{x} - \mathbf{x}^*)^T \nabla^2 f(\mathbf{z})(\mathbf{x} - \mathbf{x}^*) > f(\mathbf{x}^*),$$
其中不等式源于以下观察：$\nabla^2 f(\mathbf{x})$ 的正定性意味着对于任意 $\mathbf{v} \neq 0$，都有 $\mathbf{v}^T \nabla^2 f(\mathbf{z}) \mathbf{v} > 0$。

给定这30个点，目标是找到一条形如 $y = ax + b$ 的直线来最佳拟合它们。需要“求解”的对应线性系统为

$$\underbrace{\begin{pmatrix} x_1 & 1 \\ x_2 & 1 \\ \vdots & \vdots \\ x_{30} & 1 \end{pmatrix}}_{\mathbf{X}} \begin{pmatrix} a \\ b \end{pmatrix} = \underbrace{\begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_{30} \end{pmatrix}}_{\mathbf{y}}.$$

该系统的最小二乘解为 $(\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$。参数 $a$ 和 $b$ 可以通过以下命令提取

```matlab
u=[x,ones(30,1)]\y;
a=u(1),b=u(2)

plot(x,y,'*')
hold on
plot(x,a*x+b,'--',...,'LineWidth',2);

a =
    2.0805
b =
    0.9535
```

```python
A = np.block([x.reshape((30, 1)),np.ones((30, 1))])
u = np.linalg.lstsq(A, y)
a, b = u[0]
print(a,b)

plt.plot(x, y, '*', x, a * x + b, '--')
plt.show()

2.080547663698539 0.9534536399905529
```

请注意，得到的 $a$ 和 $b$ 的估计值接近用于生成数据的“真实” $a$ 和 $b$（分别为2和1）。最小二乘直线以及这30个点在图3.1的右图中描述。■

![](img/1c0463bdf4b5518c41bce363910ad9b5_58_0.png)

### 3.3. 正则化最小二乘

最小二乘方法也可用于非线性拟合。例如，假设我们给定 $\mathbb{R}^2$ 中的一组点：$(u_i, y_i), i = 1, 2, \dots, m$，并且我们先验地知道这些点近似地通过一个次数至多为 $d$ 的多项式相关联；即存在 $a_0, \dots, a_d$ 使得

$$\sum_{j=0}^d a_j u_i^j \approx y_i, \quad i = 1, \dots, m.$$

该问题的最小二乘方法寻求 $a_0, a_1, \dots, a_d$，它们是线性系统的最小二乘解

$$\underbrace{\begin{pmatrix} 1 & u_1 & u_1^2 & \cdots & u_1^d \\ 1 & u_2 & u_2^2 & \cdots & u_2^d \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & u_m & u_m^2 & \cdots & u_m^d \end{pmatrix}}_{\mathbf{U}} \begin{pmatrix} a_0 \\ a_1 \\ \vdots \\ a_d \end{pmatrix} = \begin{pmatrix} y_0 \\ y_1 \\ \vdots \\ y_m \end{pmatrix}.$$

当然，如果 $m \times (d+1)$ 矩阵是列满秩的，那么最小二乘解是良定义的。这当然特别意味着 $m \geq d+1$。矩阵 $\mathbf{U}$ 由所谓的 *范德蒙德* 矩阵的前 $d+1$ 列组成，

$$\begin{pmatrix} 1 & u_1 & u_1^2 & \cdots & u_1^{m-1} \\ 1 & u_2 & u_2^2 & \cdots & u_2^{m-1} \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & u_m & u_m^2 & \cdots & u_m^{m-1} \end{pmatrix},$$

已知当所有 $u_i$ 互不相同时，该矩阵是可逆的。因此，当 $m \geq d+1$ 且所有 $u_i$ 互不相同时，矩阵 $\mathbf{U}$ 是列满秩的。

#### 3.3 ■ 正则化最小二乘

在某些情况下，最小二乘解并不能给出“真实”向量 $\mathbf{x}$ 的良好估计。例如，当 $\mathbf{A}$ 是欠定时，即方程数少于变量数时，最小二乘问题有多个最优解，并且不清楚应该考虑这些最优解中的哪一个。在这些情况下，应该将关于 $\mathbf{x}$ 的某种先验信息纳入优化模型。一种方法是考虑一个惩罚问题，其中在目标函数中添加一个 *正则化函数* $R(\cdot)$。正则化最小二乘 (RLS) 问题的形式为

$$(\text{RLS}) \quad \min_{\mathbf{x}} \|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2 + \lambda R(\mathbf{x}). \tag{3.2}$$

正常数 $\lambda$ 是 *正则化参数*。随着 $\lambda$ 增大，正则化函数的权重更大。

在许多情况下，正则化取为二次型。特别地，$R(\mathbf{x}) = \|\mathbf{D}\mathbf{x}\|^2$，其中 $\mathbf{D} \in \mathbb{R}^{p \times n}$ 是一个给定的矩阵。二次正则化函数旨在控制 $\mathbf{D}\mathbf{x}$ 的范数，其形式如下：

$$\min_{\mathbf{x}} \|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2 + \lambda\|\mathbf{D}\mathbf{x}\|^2.$$

为了找到该问题的最优解，注意它可以等价地写为

$$\min_{\mathbf{x}} \{ f_{\text{RLS}}(\mathbf{x}) \equiv \mathbf{x}^T (\mathbf{A}^T \mathbf{A} + \lambda \mathbf{D}^T \mathbf{D}) \mathbf{x} - 2\mathbf{b}^T \mathbf{A} \mathbf{x} + \|\mathbf{b}\|^2 \}.$$

由于目标函数的海森矩阵为 $\nabla^2 f_{\text{RLS}}(\mathbf{x}) = 2(\mathbf{A}^T \mathbf{A} + \lambda \mathbf{D}^T \mathbf{D}) \geq 0$，根据引理2.41，任何驻点都是全局最小点。驻点是满足 $\nabla f_{\text{RLS}}(\mathbf{x}) = 0$ 的点，即

$$(\mathbf{A}^T \mathbf{A} + \lambda \mathbf{D}^T \mathbf{D}) \mathbf{x} = \mathbf{A}^T \mathbf{b}.$$

因此，如果 $\mathbf{A}^T \mathbf{A} + \lambda \mathbf{D}^T \mathbf{D} \succ 0$，则RLS解为

$$\mathbf{x}_{\text{RLS}} = (\mathbf{A}^T \mathbf{A} + \lambda \mathbf{D}^T \mathbf{D})^{-1} \mathbf{A}^T \mathbf{b}. \tag{3.3}$$

**例 3.3.** 设 $\mathbf{A} \in \mathbb{R}^{3 \times 3}$ 由下式给出

$$\mathbf{A} = \begin{pmatrix} 2 + 10^{-3} & 3 & 4 \\ 3 & 5 + 10^{-3} & 7 \\ 4 & 7 & 10 + 10^{-3} \end{pmatrix}.$$

该矩阵可以通过以下代码构造

```matlab
B=[1,1,1;1,2,3];
A=B'*B+0.001*eye(3);
```

```python
import numpy as np
B = np.array([[1, 1, 1],[1, 2, 3]])
A = B.T @ B + 0.001 * np.eye(3)
```

“真实”向量选择为 $\mathbf{x}_{\text{true}} = (1,2,3)^T$，而 $\mathbf{b}$ 是 $\mathbf{A}\mathbf{x}_{\text{true}}$ 的一个受扰测量值：

```matlab
x_true=[1;2;3];
b=A*x_true+[0.001;0.002;0.02]
```

```python
x_true = [1, 2, 3]
b = A @ x_true + [0.001, 0.002, 0.02]
print(b)
```

```
b =
   20.0020
   34.0040
   48.0230

[20.002 34.004 48.023]
```

矩阵 $\mathbf{A}$ 实际上是列满秩的，因为它是可逆的，最小二乘解由 $\mathbf{x}_{\text{LS}}$ 给出，其值可以通过以下方式计算

```matlab
A\b
```

```python
print(np.linalg.lstsq(A, b)[0])
```

```
ans =
   3.8135
  -3.6704
   5.8456

[ 3.81352803 -3.6704325  5.84560697]
```

$\mathbf{x}_{\text{LS}}$ 与真实向量 $\mathbf{x}_{\text{true}}$ 相差甚远。解之间的一个区别是，平方范数 $\|\mathbf{x}_{\text{LS}}\|^2 = 62.1862$ 比正确的平方范数 $\|\mathbf{x}_{\text{true}}\|^2 = 14$ 大得多。

为了控制解的范数，我们将添加二次正则化函数 $\|\mathbf{x}\|^2$。因此，正则化解将具有以下形式（参见 (3.3)）

$$\mathbf{x}_{\text{RLS}} = (\mathbf{A}^T\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{A}^T\mathbf{b}.$$

选择正则化参数为 $\lambda = 1$，RLS解变为

```matlab
x_rls=(A'*A+eye(3))\(A'*b)
```

```python
x_rls = np.linalg.solve(A.T @ A + np.eye(3), A.T @ b)
print(x_rls)
```

```
x_rls =
    1.1762
    2.0319
    2.8875

[1.17622884 2.03187035 2.88752887]
```

这比 $\mathbf{x}_{\text{LS}}$ 是 $\mathbf{x}_{\text{true}}$ 的一个好得多的估计。

### 3.4 去噪

正则化常用的一个应用领域是 *去噪*。假设给定信号 $\mathbf{x} \in \mathbb{R}^n$ 的一个含噪测量值：

$$\mathbf{b} = \mathbf{x} + \mathbf{w}.$$

这里 $\mathbf{x}$ 是一个未知信号，$\mathbf{w}$ 是一个未知噪声向量，$\mathbf{b}$ 是已知的测量向量。去噪问题如下：给定 $\mathbf{b}$，找到 $\mathbf{x}$ 的一个“良好”估计。与近似方程 $\mathbf{x} \approx \mathbf{b}$ 相关的最小二乘问题是

$$\min \|\mathbf{x} - \mathbf{b}\|^2.$$

然而，该问题的最优解显然是 $\mathbf{x} = \mathbf{b}$，这是无意义的。这是一个即使相关矩阵（单位矩阵）是列满秩的，最小二乘解也不提供信息的情况。为了找到一个更相关的问题，我们将添加一个正则化项。为此，我们需要利用关于信号的一些先验信息。例如，我们可能预先知道信号在某种意义上是平滑的。在这种情况下，添加一个二次惩罚项是非常自然的，该惩罚项是向量连续分量之差的平方和；即正则化函数为

$$R(\mathbf{x}) = \sum_{i=1}^{n-1} (x_i - x_{i+1})^2.$$

这个二次函数也可以写成 $R(\mathbf{x}) = \|\mathbf{L}\mathbf{x}\|_2^2$，其中 $\mathbf{L} \in \mathbb{R}^{(n-1) \times n}$ 由下式给出

$$\mathbf{L} = \begin{pmatrix} 1 & -1 & 0 & 0 & \cdots & 0 & 0 \\ 0 & 1 & -1 & 0 & \cdots & 0 & 0 \\ 0 & 0 & 1 & -1 & \cdots & 0 & 0 \\ \vdots & \vdots & \vdots & \vdots & & \vdots & \vdots \\ 0 & 0 & 0 & 0 & & 1 & -1 \end{pmatrix}.$$

由此得到的RLS问题为（其中$\lambda$是给定的正则化参数）

$$\min_{\mathbf{x}} \|\mathbf{x} - \mathbf{b}\|^2 + \lambda \|\mathbf{L}\mathbf{x}\|^2,$$

其最优解由下式给出

$$\mathbf{x}_{\text{RLS}}(\lambda) = (\mathbf{I} + \lambda \mathbf{L}^T \mathbf{L})^{-1} \mathbf{b}. \tag{3.4}$$

**示例 3.4.** 考虑由以下命令构造的信号$\mathbf{x} \in \mathbb{R}^{300}$：

```
MATLAB

t=linspace(0,4,300)';
x=sin(t)+t.*(cos(t).^2);
```

```
Python

import numpy as np
import numpy.linalg as la
import matplotlib.pyplot as plt

t = np.linspace(0, 4, num = 300)
x = np.sin(t) + t * (np.cos(t)**2)
```

这是由$x_i = \sin\left(4\frac{i-1}{299}\right) + \left(4\frac{i-1}{299}\right)\cos^2\left(4\frac{i-1}{299}\right), i = 1, 2, \ldots, 300$给出的信号。对每个分量添加一个噪声元素：

```
MATLAB

w=1:300;
b=x+0.1*sin(10*w.^3)';
```

```
Python

w = np.arange(1, 301)
b = x + 0.1 * np.sin(10 * w**3)
```

真实信号和含噪信号如图3.2所示，该图由以下命令$^3$生成：

```
MATLAB

figure(1)
subplot(1,2,1);
plot(w,x,'LineWidth',2);
subplot(1,2,2);
plot(w,b,'LineWidth',2);
```

```
Python

fig = plt.figure()
fig, ax = plt.subplots(1, 2)
ax[0].plot(w, x)
ax[1].plot(w, b)
```

![](img/1c0463bdf4b5518c41bce363910ad9b5_62_0.png)

为了对信号$\mathbf{b}$进行去噪，我们考察由(3.4)给出的RLS问题的最优解，取四个不同的正则化参数值：$\lambda = 1, 10, 100, 1000$。原始真实信号用虚线表示。如图3.3所示，随着$\lambda$增大，RLS解变得更加平滑。当$\lambda = 1$时，RLS解$\mathbf{x}_{\text{RLS}}(1)$不够平滑，非常接近含噪信号$\mathbf{b}$。当$\lambda = 10$时，RLS解是对原始向量$\mathbf{x}$的一个相当好的估计。当$\lambda = 100$时，我们得到一个更平滑的RLS信号，但显然它不如$x_{RLS}(10)$准确，尤其是在边界附近。当$\lambda = 1000$时，RLS解非常平滑，但对原始信号的估计相当差。无论如何，很明显参数$\lambda$的选择是在数据保真度（$x$与$b$的接近程度）和平滑度（$Lx$的大小）之间进行权衡。这四幅图由以下命令生成：

```
MATLAB
L=zeros(299,300);
for i=1:299
    L(i,i)=1;
    L(i,i+1)=-1;
end
I=eye(300);
LTL=L'*L;
x_rls0=(I+1*LTL)\b;
x_rls1=(I+10*LTL)\b;
x_rls2=(I+100*LTL)\b;
x_rls3=(I+1000*LTL)\b;
figure(2)
subplot(2,2,1);
plot(w,x_rls0,'LineWidth',2);
hold on
plot(w,x,':r','LineWidth',2);
hold off
title('\lambda=1');
subplot(2,2,2);
plot(w,x_rls1,'LineWidth',2);
hold on
plot(w,x,':r','LineWidth',2);
hold off
title('\lambda=10');
subplot(2,2,3);
plot(w,x_rls2,'LineWidth',2);
hold on
plot(w,x,':r','LineWidth',2);
hold off
title('\lambda=100');
subplot(2,2,4);
plot(w,x_rls3,'LineWidth',2);
hold on
plot(w,x,':r','LineWidth',2);
hold off
title('\lambda=1000');
```

```
Python
L = np.zeros((299, 300))
for i in range(299):
    L[i, i] = 1
    L[i, i+1] = -1

I = np.eye(300)
LTL = L.T @ L
x_rls0 = la.solve(I + LTL, b)
x_rls1 = la.solve(I + 10 * LTL, b)
x_rls2 = la.solve(I + 100 * LTL, b)
x_rls3 = la.solve(I + 1000 * LTL, b)
fig= plt.figure()
fig, ax = plt.subplots(2,2)
ax[0][0].plot(w, x_rls0)
ax[0][0].plot(w, x, 'r--')
ax[0][0].title.set_text('$\lambda=1$')
ax[0][1].plot(w, x_rls1)
ax[0][1].plot(w, x, 'r--')
ax[0][1].title.set_text('$\lambda=10$')
ax[1][0].plot(w, x_rls2)
ax[1][0].plot(w, x, 'r--')
ax[1][0].title.set_text('$\lambda=100$')
ax[1][1].plot(w, x_rls3)
ax[1][1].plot(w, x, 'r--')
ax[1][1].title.set_text('$\lambda=1000$')
```

$^3$此处及全书，我们提供的是由MATLAB生成的图形，而非Python。

### 3.5 非线性最小二乘

到目前为止考虑的最小二乘问题也被称为“线性最小二乘”，因为它是一种求解一组近似线性等式的方法。当然，也存在给定*非线性方程组*的情况

$f_i(x) \approx c_i, \quad i = 1, 2, \dots, m.$

在这种情况下，适当的优化问题是*非线性最小二乘 (NLS)* 问题，其表述为

$\min \sum_{i=1}^{m} (f_i(x) - c_i)^2.$

![](img/1c0463bdf4b5518c41bce363910ad9b5_64_0.png)

图3.3. *通过RLS解对含噪信号的四种重构。*

与线性最小二乘不同，没有简单的方法来求解NLS问题。在第4.5节中，我们将描述高斯-牛顿法，该方法专门用于求解形如(3.5)的NLS问题，尽管它不能保证收敛到(3.5)的全局最优解，而是收敛到一个驻点。

### 3.6 圆拟合

假设给定$m$个点$\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m \in \mathbb{R}^n$。*圆拟合问题*旨在找到一个圆

$$C(\mathbf{x}, r) = \{\mathbf{y} \in \mathbb{R}^n : \|\mathbf{y} - \mathbf{x}\| = r\}$$

使其最佳拟合这$m$个点。注意，我们使用“圆”一词，尽管该术语通常用于平面（$n=2$），而这里我们考虑一般的$n$维空间$\mathbb{R}^n$。此外，请注意$C(\mathbf{x}, r)$是相应球体$B(\mathbf{x}, r)$的边界集。这种拟合的示例如图3.4所示。圆拟合问题在许多领域都有应用，例如考古学、计算机图形学、坐标计量学、石油工程、统计学等。与该问题相关的非线性（近似）方程为

$$\|\mathbf{x} - \mathbf{a}_i\| \approx r, \quad i = 1, 2, \dots, m.$$

由于我们希望处理可微函数，而范数函数不可微，因此我们将考虑其平方形式：

$$\|\mathbf{x} - \mathbf{a}_i\|^2 \approx r^2, \quad i = 1, 2, \dots, m.$$

与这些方程相关的NLS问题是

$$\min_{\mathbf{x} \in \mathbb{R}^n, r \in \mathbb{R}_+} \sum_{i=1}^m (\|\mathbf{x} - \mathbf{a}_i\|^2 - r^2)^2. \tag{3.6}$$

![](img/1c0463bdf4b5518c41bce363910ad9b5_65_0.png)

图3.4. *10个点（用星号表示）的最佳圆拟合（问题(3.6)的最优解）。*

乍一看，问题(3.6)似乎是一个标准的NLS问题，但在这种情况下，我们可以证明它实际上*等价于*一个线性最小二乘问题，因此可以轻松获得全局最优解。我们首先注意到问题(3.6)等同于

$$\min_{\mathbf{x},r} \left\{ \sum_{i=1}^m (-2\mathbf{a}_i^T\mathbf{x} + \|\mathbf{x}\|^2 - r^2 + \|\mathbf{a}_i\|^2)^2 : \mathbf{x} \in \mathbb{R}^n, r \in \mathbb{R} \right\}. \tag{3.7}$$

通过变量替换$R = \|\mathbf{x}\|^2 - r^2$，上述问题简化为

$$\min_{\mathbf{x} \in \mathbb{R}^n, R \in \mathbb{R}} \left\{ f(\mathbf{x}, R) \equiv \sum_{i=1}^m (-2\mathbf{a}_i^T\mathbf{x} + R + \|\mathbf{a}_i\|^2)^2 : \|\mathbf{x}\|^2 \ge R \right\}. \tag{3.8}$$

注意，变量替换在变量之间施加了一个额外的关系，即约束$\|\mathbf{x}\|^2 \ge R$。我们将证明实际上这个约束可以去掉；也就是说，问题(3.8)等价于线性最小二乘问题

$$\min_{\mathbf{x}, R} \left\{ \sum_{i=1}^m (-2\mathbf{a}_i^T\mathbf{x} + R + \|\mathbf{a}_i\|^2)^2 : \mathbf{x} \in \mathbb{R}^n, R \in \mathbb{R} \right\}. \tag{3.9}$$

确实，(3.9)的任何最优解$(\hat{\mathbf{x}}, \hat{R})$都自动满足$\|\hat{\mathbf{x}}\|^2 \ge \hat{R}$，因为否则，如果$\|\hat{\mathbf{x}}\|^2 < \hat{R}$，我们将有

$$-2\mathbf{a}_i^T\hat{\mathbf{x}} + \hat{R} + \|\mathbf{a}_i\|^2 > -2\mathbf{a}_i^T\hat{\mathbf{x}} + \|\hat{\mathbf{x}}\|^2 + \|\mathbf{a}_i\|^2 = \|\hat{\mathbf{x}} - \mathbf{a}_i\|^2 \ge 0, \quad i = 1, \dots, m.$$

对上述方程中的第一个不等式两边平方并对$i$求和，得到

$$f(\hat{\mathbf{x}}, \hat{R}) = \sum_{i=1}^m (-2\mathbf{a}_i^T\hat{\mathbf{x}} + \hat{R} + \|\mathbf{a}_i\|^2)^2 > \sum_{i=1}^m (-2\mathbf{a}_i^T\hat{\mathbf{x}} + \|\hat{\mathbf{x}}\|^2 + \|\mathbf{a}_i\|^2)^2 = f(\hat{\mathbf{x}}, \|\hat{\mathbf{x}}\|^2),$$

这表明$(\hat{\mathbf{x}}, \|\hat{\mathbf{x}}\|^2)$给出的函数值低于$(\hat{\mathbf{x}}, \hat{R})$，这与$(\hat{\mathbf{x}}, \hat{R})$的最优性相矛盾。综上所述，问题(3.6)等价于线性最小二乘问题(3.9)，也可以写成

$$\min_{\mathbf{y} \in \mathbb{R}^{n+1}} \|\tilde{\mathbf{A}}\mathbf{y} - \mathbf{b}\|^2, \tag{3.10}$$

其中 $\mathbf{y} = \begin{pmatrix} \mathbf{x} \\ R \end{pmatrix}$，且

$$\tilde{\mathbf{A}} = \begin{pmatrix} 2\mathbf{a}_1^T & -1 \\ 2\mathbf{a}_2^T & -1 \\ \vdots & \vdots \\ 2\mathbf{a}_m^T & -1 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} \|\mathbf{a}_1\|^2 \\ \|\mathbf{a}_2\|^2 \\ \vdots \\ \|\mathbf{a}_m\|^2 \end{pmatrix}. \tag{3.11}$$

如果 $\tilde{\mathbf{A}}$ 是列满秩的，那么线性最小二乘问题 (3.10) 的唯一解是

$$\mathbf{y} = (\tilde{\mathbf{A}}^T \tilde{\mathbf{A}})^{-1} \tilde{\mathbf{A}}^T \mathbf{b}.$$

最优的 $\mathbf{x}$ 由 $\mathbf{y}$ 的前 $n$ 个分量给出，半径 $r$ 由下式给出

$$r = \sqrt{\|\mathbf{x}\|^2 - R},$$

其中 $R$ 是 $\mathbf{y}$ 的最后一个（即第 $(n+1)$ 个）分量。我们将上述讨论总结在以下引理中。

> **引理 3.5.** 令 $\mathbf{y} = (\tilde{\mathbf{A}}^T \tilde{\mathbf{A}})^{-1} \tilde{\mathbf{A}}^T \mathbf{b}$，其中 $\tilde{\mathbf{A}}$ 和 $\mathbf{b}$ 由 (3.11) 给出。那么问题 (3.6) 的最优解由 $(\hat{\mathbf{x}}, \hat{r})$ 给出，其中 $\hat{\mathbf{x}}$ 由 $\mathbf{y}$ 的前 $n$ 个分量组成，且 $\hat{r} = \sqrt{\|\hat{\mathbf{x}}\|^2 - y_{n+1}}$。

### 习题

3.1. 令 $\mathbf{A} \in \mathbb{R}^{m \times n}$，$\mathbf{b} \in \mathbb{R}^n$，$\mathbf{L} \in \mathbb{R}^{p \times n}$，且 $\lambda \in \mathbb{R}_{++}$。考虑正则化最小二乘问题

$$(\text{RLS}) \quad \min_{\mathbf{x} \in \mathbb{R}^n} \|\mathbf{A}\mathbf{x} - \mathbf{b}\|_2^2 + \lambda \|\mathbf{L}\mathbf{x}\|_2^2.$$

证明 (RLS) 有唯一解当且仅当 $\text{Null}(\mathbf{A}) \cap \text{Null}(\mathbf{L}) = \{\mathbf{0}\}$，其中对于矩阵 $\mathbf{B}$，$\text{Null}(\mathbf{B})$ 是 $\mathbf{B}$ 的零空间，定义为 $\{\mathbf{x} : \mathbf{B}\mathbf{x} = \mathbf{0}\}$。

3.2. (o) 通过以下代码生成 30 个点 $(x_i, y_i)$，$i = 1, 2, \ldots, 30$：

**MATLAB**
```matlab
x=linspace(0,1,30)'
w=0.1*sin(10*[1:30].^3)'
y=2*x.^2-3*x+1+w
```

**Python**
```python
import numpy as np
x = np.linspace(0, 1, num = 30)
w = 0.1 * np.sin(10 * np.arange(1, 31)**3)
y = 2 * x**2 - 3 * x + 1 + w
```

使用 MATLAB 或 Python 找到在最小二乘意义下最拟合这些点的二次函数 $y = ax^2 + bx + c$。指出最小二乘解找到的参数 $a, b, c$ 是什么，并绘制这些点以及推导出的二次函数。得到的图应类似于图 3.5。

![](img/1c0463bdf4b5518c41bce363910ad9b5_67_0.png)

图 3.5. 30 个点及其最佳二次最小二乘拟合。

3.3. (o) 编写一个 MATLAB 或 Python 函数 `circle_fit`，其输入是一个 $n \times m$ 矩阵 $\mathbf{A}$；$\mathbf{A}$ 的列是 $\mathbb{R}^n$ 中的 $m$ 个向量，需要为这些向量拟合一个圆。函数的调用形式如下：

**MATLAB**
`[x, r] = circle_fit(A)`

**Python**
`x, r = circle_fit(A)`

输出 $(\mathbf{x}, r)$ 是 (3.6) 的最优解。使用该代码在 (3.6) 的意义下找到以下 5 个点的最佳圆拟合

$$\mathbf{a}_1 = \begin{pmatrix} 0 \\ 0 \end{pmatrix}, \quad \mathbf{a}_2 = \begin{pmatrix} 0.5 \\ 0 \end{pmatrix}, \quad \mathbf{a}_3 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \quad \mathbf{a}_4 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}, \quad \mathbf{a}_5 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}.$$

3.4. 将以下问题表述为最小二乘问题，即找到一个矩阵 $\mathbf{A}$ 和一个向量 $\mathbf{b}$，使得问题可以表示为

$$\min_{\mathbf{x}} \|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2.$$

- (a) $\min_{x_1, x_2} (2x_1 + x_2 - 3)^2 + 2(x_1 + x_2 - 3)^2 + (x_2 - 1)^2$。
- (b) $\min_{x_1, x_2} 2x_1^2 - 2x_1x_2 + x_2^2 + 2(3x_1 + 2x_2 - 3)^2 + x_1^2$。
- (c) $\min_{\mathbf{x} \in \mathbb{R}^n} \|\mathbf{x} + \mathbf{w}\|^2 + \mathbf{x}^T \mathbf{D} \mathbf{x}$，其中 $\mathbf{w} \in \mathbb{R}^n$，$\mathbf{D} = \text{diag}(d_1, d_2, \dots, d_n)$ 且对所有 $i$ 有 $d_i > 0$。
- (d) $\min_{\mathbf{x} \in \mathbb{R}^n} \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{f}^T \mathbf{x} + c$，其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是正定矩阵，$\mathbf{f} \in \mathbb{R}^n$ 且 $c \in \mathbb{R}$。

3.5. (o) 在最小二乘意义下，找到 $\mathbb{R}^2$ 中最拟合三个点 $(0,0), (0,1), (1,1)$ 的直线。

3.6. (o) 在 $\mathbb{R}^3$ 中找到形如 $\mathbf{x} = a(1, 2, 1)^T + b(2, -1, 0)^T$ 且最接近 $(1, 0, -1)^T$ 的向量。

3.7. (o) 你可以在本习题中使用 MATLAB 或 Python。

- (i) 在最小二乘意义下，基于 $t^2$ 在 $t = 0, 1, 2, 3, 4$ 处的函数值，找到一个形如 $g(t) = ae^t + be^{2t}$ 的指数函数来近似函数 $t^2$。
- (ii) 得到的平方误差和（在五个采样点处）是多少？
- (iii) 绘制两个函数 $t^2, g(t)$。
- (iv) 如果在近似函数中增加一个常数项，即 $g(t) = ae^t + be^{2t} + c$，平方误差和的改进是多少？

### 部分习题的完整解答与最终答案

3.2. $a = 1.6387, b = -0.25850, c = 0.9108$。

3.3. $\mathbf{x} = \begin{pmatrix} 0.5000 \\ 0.5417 \end{pmatrix}, r = 0.6783$。

3.5. $y = \frac{1}{2}x + \frac{1}{2}$。

3.6. $(0.8, -0.4, 0)^T$。

3.7. (i) $a = 0.5386, b = -0.0045$。

(ii) $0.5415$。

(iv) $a = 0.5817, b = -0.0051, c = -0.4316$，平方误差和为 $0.2363$。

# 第 4 章
### 梯度法

#### 4.1 ■ 下降方向法

在本章中，我们考虑无约束最小化问题
$$\min\{f(\mathbf{x}) : \mathbf{x} \in \mathbb{R}^n\}.$$
我们假设目标函数在 $\mathbb{R}^n$ 上连续可微。我们在第 2 章已经看到，一阶最优性必要条件是梯度在最优点处为零，因此原则上，如果问题存在最优解，可以通过在 $f$ 的所有驻点中找到函数值最小的那个来获得。在第 2 章中给出了几个例子，其中这种方法可以找到 $f$ 的无约束全局最小值，但不幸的是这些是特例。在大多数问题中，这种方法无法实现，原因如下：(i) 求解（通常是非线性的）方程组 $\nabla f(\mathbf{x}) = 0$ 可能是一项非常困难的任务；(ii) 即使可能找到所有驻点，也可能存在无限多个驻点，而找到对应于最小函数值的那个驻点的任务本身就是一个优化问题，其难度可能与原问题相当。因此，我们不试图找到平稳性条件的解析解，而是考虑一种寻找驻点的迭代算法。

本章中我们将考虑的迭代算法具有以下形式
$$\mathbf{x}_{k+1} = \mathbf{x}_k + t_k \mathbf{d}_k, \quad k = 0, 1, 2, \ldots,$$
其中 $\mathbf{d}_k$ 是所谓的*方向*，$t_k$ 是*步长*。我们将仅限于“下降方向”，其定义如下。

**定义 4.1 (下降方向).** *令 $f : \mathbb{R}^n \to \mathbb{R}$ 是 $\mathbb{R}^n$ 上的连续可微函数。一个向量 $\mathbf{0} \neq \mathbf{d} \in \mathbb{R}^n$ 被称为 $f$ 在 $\mathbf{x}$ 处的**下降方向**，如果方向导数 $f'(\mathbf{x}; \mathbf{d})$ 是负的，即*
$$f'(\mathbf{x}; \mathbf{d}) = \nabla f(\mathbf{x})^T \mathbf{d} < 0.$$
*下降方向最重要的性质是，沿着这些方向走足够小的步长会导致目标函数值的下降。*

**引理 4.2 (下降方向的下降性质).** *令 $f$ 是开集 $U$ 上的连续可微函数，且 $\mathbf{x} \in U$。假设 $\mathbf{d}$ 是 $f$ 在 $\mathbf{x}$ 处的一个下降方向。那么*存在 $\varepsilon > 0$，使得对于任意 $t \in (0, \varepsilon]$，都有
$$f(\mathbf{x} + t\mathbf{d}) < f(\mathbf{x})$$

**证明。** 由于 $f'(\mathbf{x}; \mathbf{d}) < 0$，根据方向导数的定义，有
$$\lim_{t \to 0^+} \frac{f(\mathbf{x} + t\mathbf{d}) - f(\mathbf{x})}{t} = f'(\mathbf{x}; \mathbf{d}) < 0.$$
因此，存在一个 $\varepsilon > 0$，使得对于任意 $t \in (0, \varepsilon]$，都有
$$\frac{f(\mathbf{x} + t\mathbf{d}) - f(\mathbf{x})}{t} < 0$$
这直接蕴含了所需的结果。$\square$

我们现在准备好以示意图的方式写出一个通用的下降方向法。

> **示意图：下降方向法**

**初始化：** 任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。
**通用步骤：** 对于任意 $k = 0, 1, 2, \ldots$

(a) 选取一个下降方向 $\mathbf{d}_k$；
(b) 找到一个满足 $f(\mathbf{x}_k + t_k\mathbf{d}_k) < f(\mathbf{x}_k)$ 的步长 $t_k > 0$；
(c) 令 $\mathbf{x}_{k+1} = \mathbf{x}_k + t_k\mathbf{d}_k$；
(d) 如果满足停止准则，则停止，输出 $\mathbf{x}_{k+1}$。

当然，上述示意图算法的描述中缺少许多细节：

-   起始点是什么？
-   如何选择下降方向？
-   应该采用什么步长？
-   停止准则是什么？

在没有指定这些缺失细节的情况下，下降方向法仍然是“概念性的”，无法实现。初始起始点可以任意选择（在没有对最优解的先验猜测的情况下）。不同方法之间的主要区别在于下降方向的选择，本章我们将详细阐述其中一种选择。一个流行的停止准则是 $\|\nabla f(\mathbf{x}_{k+1})\|_2 \leq \varepsilon$。我们将假设步长的选择方式使得 $f(\mathbf{x}_{k+1}) < f(\mathbf{x}_k)$。这意味着该方法被假定为一个*下降方法*，即函数值在迭代过程中递减的方法。寻找步长 $t_k$ 的过程称为*线搜索*，因为它本质上是在一维函数 $g(t) = f(\mathbf{x}_k + t\mathbf{d}_k)$ 上的最小化过程。步长选择规则有许多种。我们在此描述三种常见的选择：

## 4.1 下降方向法

-   常数步长。对于任意 $k$，$t_k = \bar{t} > 0$。
-   精确线搜索。$t_k$ 是 $f$ 沿射线 $\mathbf{x}_k + t\mathbf{d}_k$ 的极小值点：
    $$t_k \in \operatorname{argmin}_{t \ge 0} f(\mathbf{x}_k + t\mathbf{d}_k).$$
-   回溯法。该方法需要三个参数：$s > 0, \alpha \in (0, 1), \beta \in (0, 1)$。$t_k$ 的选择通过以下过程进行。首先，将 $t_k$ 设置为初始猜测值 $s$。然后，当
    $$f(\mathbf{x}_k) - f(\mathbf{x}_k + t_k\mathbf{d}_k) < -\alpha t_k \nabla f(\mathbf{x}_k)^T \mathbf{d}_k$$
    时，我们令 $t_k \leftarrow \beta t_k$。换句话说，步长被选为 $t_k = s\beta^{i_k}$，其中 $i_k$ 是使得条件
    $$f(\mathbf{x}_k) - f(\mathbf{x}_k + s\beta^{i_k}\mathbf{d}_k) \ge -\alpha s\beta^{i_k} \nabla f(\mathbf{x}_k)^T \mathbf{d}_k$$
    成立的最小非负整数。

常数步长策略的主要优点当然是其简单性，但目前尚不清楚如何选择这个常数。一个较大的常数可能导致算法不递减，而一个较小的常数可能导致方法收敛缓慢。精确线搜索的选项初看起来似乎更有吸引力，但并不总是能够实际找到精确的极小值点。第三种选项在某种意义上是后两种方法的折中。它不执行精确的线搜索过程，但它确实找到了一个足够好的步长，其中“足够好”的含义是它满足以下充分下降条件：

$$f(\mathbf{x}_k) - f(\mathbf{x}_k + t_k\mathbf{d}_k) \ge -\alpha t_k \nabla f(\mathbf{x}_k)^T \mathbf{d}_k. \tag{4.1}$$
下一个结果表明，对于足够小的 $t_k$，充分下降条件 (4.1) 总是成立的。

> **引理 4.3（充分下降条件的有效性）。** 设 $f$ 是 $\mathbb{R}^n$ 上的连续可微函数，且 $\mathbf{x} \in \mathbb{R}^n$。假设 $0 \neq \mathbf{d} \in \mathbb{R}^n$ 是 $f$ 在 $\mathbf{x}$ 处的一个下降方向，且 $\alpha \in (0, 1)$。那么存在 $\varepsilon > 0$，使得不等式
$$f(\mathbf{x}) - f(\mathbf{x} + t\mathbf{d}) \ge -\alpha t \nabla f(\mathbf{x})^T \mathbf{d}$$
对所有 $t \in [0, \varepsilon]$ 成立。

**证明。** 由于 $f$ 是连续可微的，因此有（参见命题 1.23）
$$f(\mathbf{x} + t\mathbf{d}) = f(\mathbf{x}) + t \nabla f(\mathbf{x})^T \mathbf{d} + o(t\|\mathbf{d}\|),$$
从而
$$f(\mathbf{x}) - f(\mathbf{x} + t\mathbf{d}) = -\alpha t \nabla f(\mathbf{x})^T \mathbf{d} - (1 - \alpha)t \nabla f(\mathbf{x})^T \mathbf{d} - o(t\|\mathbf{d}\|). \tag{4.2}$$
由于 $\mathbf{d}$ 是 $f$ 在 $\mathbf{x}$ 处的下降方向，我们有
$$\lim_{t \to 0^+} \frac{(1 - \alpha)t \nabla f(\mathbf{x})^T \mathbf{d} + o(t\|\mathbf{d}\|)}{t} = (1 - \alpha) \nabla f(\mathbf{x})^T \mathbf{d} < 0.$$
因此，存在 $\varepsilon > 0$，使得对于所有 $t \in (0, \varepsilon]$，不等式
$$(1 - \alpha)t \nabla f(\mathbf{x})^T \mathbf{d} + o(t\|\mathbf{d}\|) < 0$$
成立，结合 (4.2) 即蕴含了所需的结果。$\square$

我们现在将证明，对于二次函数，精确线搜索步长可以很容易地计算出来。

**例 4.4（二次函数的精确线搜索）。** 设 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中 $\mathbf{A}$ 是一个 $n \times n$ 的正定矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。设 $\mathbf{x} \in \mathbb{R}^n$，且 $\mathbf{d} \in \mathbb{R}^n$ 是 $f$ 在 $\mathbf{x}$ 处的一个下降方向。我们将找到由精确线搜索生成的步长的显式公式，即以下问题的解的表达式

$$\min_{t \ge 0} f(\mathbf{x} + t\mathbf{d}).$$

我们有

$$\begin{aligned} g(t) &= f(\mathbf{x} + t\mathbf{d}) = (\mathbf{x} + t\mathbf{d})^T \mathbf{A} (\mathbf{x} + t\mathbf{d}) + 2\mathbf{b}^T (\mathbf{x} + t\mathbf{d}) + c \\ &= (\mathbf{d}^T \mathbf{A} \mathbf{d}) t^2 + 2(\mathbf{d}^T \mathbf{A} \mathbf{x} + \mathbf{d}^T \mathbf{b}) t + \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c \\ &= (\mathbf{d}^T \mathbf{A} \mathbf{d}) t^2 + 2(\mathbf{d}^T \mathbf{A} \mathbf{x} + \mathbf{d}^T \mathbf{b}) t + f(\mathbf{x}). \end{aligned}$$

由于 $g'(t) = 2(\mathbf{d}^T \mathbf{A} \mathbf{d}) t + 2\mathbf{d}^T (\mathbf{A} \mathbf{x} + \mathbf{b})$ 且 $\nabla f(\mathbf{x}) = 2(\mathbf{A} \mathbf{x} + \mathbf{b})$，因此 $g'(t) = 0$ 当且仅当

$$t = \bar{t} \equiv -\frac{\mathbf{d}^T \nabla f(\mathbf{x})}{2\mathbf{d}^T \mathbf{A} \mathbf{d}}.$$

由于 $\mathbf{d}$ 是 $f$ 在 $\mathbf{x}$ 处的下降方向，因此 $\mathbf{d}^T \nabla f(\mathbf{x}) < 0$，从而 $\bar{t} > 0$，这意味着由精确线搜索规则确定的步长为

$$\bar{t} = -\frac{\mathbf{d}^T \nabla f(\mathbf{x})}{2\mathbf{d}^T \mathbf{A} \mathbf{d}}. \tag{4.3}$$

注意，我们在上述分析中隐含地使用了 $g$ 的二阶导数始终为正这一事实。$\blacksquare$

#### 4.2 梯度法

在梯度法中，下降方向被选为当前点处梯度的负值：$\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$。只要 $\nabla f(\mathbf{x}_k) \neq 0$，这总是一个下降方向，这一点很容易证明——只需注意到

$$f'(\mathbf{x}_k; -\nabla f(\mathbf{x}_k)) = -\nabla f(\mathbf{x}_k)^T \nabla f(\mathbf{x}_k) = -\|\nabla f(\mathbf{x}_k)\|^2 < 0.$$

除了是一个下降方向之外，负梯度也是*最陡*的方向。这意味着归一化方向 $-\nabla f(\mathbf{x}_k)/\|\nabla f(\mathbf{x}_k)\|_2$ 对应于所有归一化方向中最小的方向导数。以下结果给出了正式陈述和证明。

**引理 4.5。** 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个连续可微函数，且 $\mathbf{x} \in \mathbb{R}^n$ 是一个非驻点（$\nabla f(\mathbf{x}) \neq 0$）。那么

$$\min_{\mathbf{d} \in \mathbb{R}^n} \{f'(\mathbf{x}; \mathbf{d}) : \|\mathbf{d}\| = 1\} \tag{4.4}$$

的一个最优解是 $\mathbf{d} = -\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}$。

## 4.2. 梯度法

证明。由于 $f'(\mathbf{x}; \mathbf{d}) = \nabla f(\mathbf{x})^T \mathbf{d}$，问题 (4.4) 等价于
$$\min_{\mathbf{d} \in \mathbb{R}^n} \{\nabla f(\mathbf{x})^T \mathbf{d} : \|\mathbf{d}\| = 1\}.$$
根据柯西-施瓦茨不等式，我们有
$$\nabla f(\mathbf{x})^T \mathbf{d} \geq -\|\nabla f(\mathbf{x})\| \cdot \|\mathbf{d}\| = -\|\nabla f(\mathbf{x})\|.$$
因此，$-\|\nabla f(\mathbf{x})\|$ 是问题 (4.4) 最优值的一个下界。另一方面，将 $\mathbf{d} = -\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}$ 代入 (4.4) 的目标函数，我们得到
$$f'\left(\mathbf{x}; -\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}\right) = -\nabla f(\mathbf{x})^T \left(\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}\right) = -\|\nabla f(\mathbf{x})\|,$$
由此我们得出结论：下界 $-\|\nabla f(\mathbf{x})\|$ 在 $\mathbf{d} = -\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}$ 处达到，这立即表明这是 (4.4) 的一个最优解。$\square$

我们现在将介绍带有标准停止准则的梯度法，该准则为条件 $\|\nabla f(\mathbf{x}_{k+1})\| \leq \varepsilon$。

> **梯度法**

**输入：** $\varepsilon > 0$-容差参数。

**初始化：** 任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。

**一般步骤：** 对于任意 $k = 0, 1, 2, \dots$，执行以下步骤：

(a) 通过在线搜索函数
$$g(t) = f(\mathbf{x}_k - t \nabla f(\mathbf{x}_k))$$
上执行线搜索过程来选取步长 $t_k > 0$；

(b) 令 $\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \nabla f(\mathbf{x}_k)$；

(c) 如果 $\|\nabla f(\mathbf{x}_{k+1})\| \leq \varepsilon$，则停止，$\mathbf{x}_{k+1}$ 即为输出。

**例 4.6（精确线搜索）。** 考虑二维最小化问题
$$\min_{x,y} x^2 + 2y^2 \tag{4.5}$$
其最优解为 $(x, y) = (0, 0)$，对应的最优值为 0。为了调用步长由精确线搜索选择的梯度法，我们构建一个 MATLAB/Python 函数（MATLAB 函数中的文档也适用于 Python 函数），名为 `gradient_method_quadratic`，用于求解形如
$$\min_{\mathbf{x} \in \mathbb{R}^n} \{\mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x}\}$$
的二次问题的（在容差范围内的）最优解，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 为正定矩阵，$\mathbf{b} \in \mathbb{R}^n$。该函数调用带有精确线搜索的梯度法，根据例 4.4，这对应于步长 $t_k = \frac{\|\nabla f(\mathbf{x}_k)\|^2}{2 \nabla f(\mathbf{x}_k)^T \mathbf{A} \nabla f(\mathbf{x}_k)}$。MATLAB 和 Python 版本的函数描述如下。

## 第 4 章. 梯度法

```matlab
function [x,fun_val]=gradient_method_quadratic(A,b,x0,epsilon)
% INPUT
% ======================
% A,b ..... 定义目标函数 x^TAx+2b^Tx 的矩阵和向量
% x0 ...... 方法的起始点
% epsilon . 容差参数
% OUTPUT
% ======================
% x ........ min(x^T A x+2 b^T x) 的一个（在容差范围内的）最优解
% fun_val . 在容差范围内的最优函数值

x=x0;
iter=0;
grad=2*(A*x+b);
while (norm(grad)>epsilon)
    iter=iter+1;
    t=norm(grad)^2/(2*grad'*A*grad);
    x=x-t*grad;
    grad=2*(A*x+b);
    fun_val=x'*A*x+2*b'*x;
    fprintf('iter_number = %3d norm_grad = %2.6f fun_val = %2.6f\n',...
    iter,norm(grad),fun_val);
end
```

```python
import numpy as np
import numpy.linalg as la

def gradient_method_quadratic(A, b, x0, epsilon):
    x = x0
    iter = 0
    grad = 2 * (A @ x + b)
    while la.norm(grad)>epsilon:
        iter = iter + 1
        t = la.norm(grad)**2/(2 * grad @ A @ grad)
        x = x - t * grad
        grad = 2 * (A @ x + b)
        fun_val = x @ A @ x + 2 * b @ x
        print('iter_number = {0:2d}'.format(iter),
              'norm_grad = {0:.4f}'.format(la.norm(grad)),
              'fun_val = {0:.4f}'.format(fun_val))
    return x, fun_val
```

为了使用带有精确线搜索的梯度法求解问题 (4.5)，容差参数 $\varepsilon = 10^{-5}$，初始向量 $\mathbf{x}_0 = (2, 1)^T$，执行了以下操作：

```matlab
[x,fun_val]=gradient_method_quadratic([1,0;0,2],[0;0],[2;1],1e-5)
```

```python
A = np.array([[1, 0], [0, 2]])
b = np.array([0, 0])
x0 = np.array([2.0, 1.0])
x, f_val = gradient_method_quadratic(A, b, x0, 1e-5)
```

输出为

```
iter_number = 1 norm_grad = 1.885618 fun_val = 0.666667
iter_number = 2 norm_grad = 0.628539 fun_val = 0.074074
iter_number = 3 norm_grad = 0.209513 fun_val = 0.008230
iter_number = 4 norm_grad = 0.069838 fun_val = 0.000914
iter_number = 5 norm_grad = 0.023279 fun_val = 0.000102
iter_number = 6 norm_grad = 0.007760 fun_val = 0.000011
iter_number = 7 norm_grad = 0.002587 fun_val = 0.000001
iter_number = 8 norm_grad = 0.000862 fun_val = 0.000000
iter_number = 9 norm_grad = 0.000287 fun_val = 0.000000
iter_number = 10 norm_grad = 0.000096 fun_val = 0.000000
iter_number = 11 norm_grad = 0.000032 fun_val = 0.000000
iter_number = 12 norm_grad = 0.000011 fun_val = 0.000000
iter_number = 13 norm_grad = 0.000004 fun_val = 0.000000
```

因此，该方法在 13 次迭代后停止，得到的解非常接近最优值：

```
x =
1.0e-005 *
0.1254
-0.0627
```

直观地观察迭代过程的进展也非常有启发性。迭代点和目标函数的等高线图如图 4.1 所示。

![](img/1c0463bdf4b5518c41bce363910ad9b5_75_0.png)

如图 4.1 所示，梯度法的一个明显行为是“之字形”效应，这意味着在第 k 次迭代找到的方向 x_{k+1} - x_k 与在第 (k + 1) 次迭代找到的方向 x_{k+2} - x_{k+1} 正交。这是一个普遍性质，其证明现在给出。

引理 4.7。设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由用于求解最小化连续可微函数 $f$ 问题的带有精确线搜索的梯度法生成的序列。那么对于任意 $k = 0, 1, 2, \dots$

$$(\mathbf{x}_{k+2} - \mathbf{x}_{k+1})^T(\mathbf{x}_{k+1} - \mathbf{x}_k) = 0.$$

证明。根据梯度法的定义，我们有 $\mathbf{x}_{k+1} - \mathbf{x}_k = -t_k \nabla f(\mathbf{x}_k)$ 和 $\mathbf{x}_{k+2} - \mathbf{x}_{k+1} = -t_{k+1} \nabla f(\mathbf{x}_{k+1})$。因此，我们希望证明 $\nabla f(\mathbf{x}_k)^T \nabla f(\mathbf{x}_{k+1}) = 0$。如果 $t_k = 0$，那么 $\mathbf{x}_{k+1} - \mathbf{x}_k = 0$，结果立即成立。否则，如果 $t_k > 0$，那么由于

$$t_k \in \operatorname{argmin}_{t \geq 0} \{g(t) \equiv f(\mathbf{x}_k - t \nabla f(\mathbf{x}_k))\},$$
由此可得 $g'(t_k) = 0$。因此，

$$-\nabla f(\mathbf{x}_k)^T \nabla f(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k)) = 0,$$
这意味着所需的结果 $\nabla f(\mathbf{x}_k)^T \nabla f(\mathbf{x}_{k+1}) = 0$ 成立。$\square$

现在让我们考虑一个使用恒定步长的例子。

例 4.8（恒定步长）。考虑与例 4.6 相同的优化问题，

$$\min_{x,y} x^2 + 2y^2.$$

为了使用带有恒定步长的梯度法求解此问题，我们使用以下 MATLAB/Python 函数，该函数对任意目标函数采用带有恒定步长的梯度法。

```matlab
function [x,fun_val]=gradient_method_constant(f,g,x0,t,epsilon)
% 带有恒定步长的梯度法
% INPUT
%=======================================
% f ......... 目标函数
% g ......... 目标函数的梯度
% x0 ........ 初始点
% t ......... 恒定步长
% epsilon ... 容差参数
% OUTPUT
%=======================================
% x ......... min f(x) 的一个（在容差范围内的）最优解
% fun_val ... 最优函数值
x=x0;
grad=g(x);
iter=0;
while (norm(grad)>epsilon)
    iter=iter+1;
    x=x-t*grad;
    fun_val=f(x);
    grad=g(x);
    fprintf('iter_number = %3d norm_grad = %2.6f fun_val = %2.6f \n',... 
        iter,norm(grad),fun_val);
end
```

## 4.2. 梯度法

```python
import numpy as np
import numpy.linalg as la

def gradient_method_constant(f, g, x0, t, epsilon):
    x = x0
    grad = g(x)
    iter = 0
    while la.norm(grad) > epsilon:
        iter = iter + 1
        x = x - t * grad
        fun_val = f(x)
        grad = g(x)
        print('iter_number = {0:3d}'.format(iter),
              'norm_grad = {0:2.6f}'.format(la.norm(grad)),
              'fun_val = {0:2.6f}'.format(fun_val))
    return x, fun_val
```

我们可以通过执行以下命令来使用步长 $t_k = 0.1$ 和初始向量 $x_0 = (2, 1)^T$ 的常数步长梯度法：

```matlab
A=[1,0;0,2];
[x, fun_val]=gradient_method_constant(@(x) x'*A*x, @(x) 2*A*x, [2;1], 0.1, 1e-5);
```

```python
A = np.array([[1, 0], [0, 2]])
f = lambda x : x @ A @ x
g = lambda x : 2 * A @ x
x0 = np.array([2.0, 1.0])
x, fun_val = gradient_method_constant(f, g, x0, 0.1, 1e-5)
```

其冗长的输出为

```
iter_number =   1 norm_grad = 4.000000 fun_val = 3.280000
iter_number =   2 norm_grad = 2.937210 fun_val = 1.897600
iter_number =   3 norm_grad = 2.222791 fun_val = 1.141888
                  :                  :
iter_number =  56 norm_grad = 0.000015 fun_val = 0.000000
iter_number =  57 norm_grad = 0.000012 fun_val = 0.000000
iter_number =  58 norm_grad = 0.000010 fun_val = 0.000000
```

迭代次数过多是由于步长选择得太小。然而，选择过大的步长可能导致迭代序列发散。例如，将常数步长设为100而不是0.1，会导致一个发散的序列。

```
iter_number =   1 norm_grad = 1783.448716 fun_val = 476806.000000
iter_number =   2 norm_grad = 656209.693339 fun_val = 56962873606.000000
iter_number =   3 norm_grad = 256032703.004797 fun_val = 8318300807190406
                  :                  :
iter_number = 119 norm_grad = NaN fun_val = NaN
```

因此，重要的问题是如何选择常数步长，使其既不太大（以确保收敛），也不太小（以确保收敛速度不会太慢）。我们将在第4.7节再次讨论选择常数步长的理论问题。

现在让我们考虑一个使用回溯步长选择规则的例子。

## 第4章. 梯度法

例4.9（通过回溯选择步长）。以下MATLAB/Python函数实现了带有回溯步长选择规则的梯度法。

```matlab
function [x,fun_val]=gradient_method_backtracking(f,g,x0,s,alpha,...
    beta,epsilon)
% Gradient method with backtracking stepsize rule
% INPUT
%========================================
% f ........... objective function
% g ........... gradient of the objective function
% x0 .......... initial point
% s ........... initial choice of stepsize
% alpha,beta ... parameters for the backtracking procedure
% epsilon ... tolerance parameter for stopping rule
% OUTPUT
%========================================
% x ........... optimal solution (up to a tolerance) of min f(x)
% fun_val ... optimal function value
x=x0;
grad=g(x);
fun_val=f(x);
iter=0;
while (norm(grad)>epsilon)
    iter=iter+1;
    t=s;
    while (fun_val-f(x-t*grad)<alpha*t*norm(grad)^2)
        t=beta*t;
    end
    x=x-t*grad;
    fun_val=f(x);
    grad=g(x);
    fprintf('iter_number = %3d norm_grad = %2.6f fun_val = %2.6f \n',...
        iter,norm(grad),fun_val);
end
```

```python
import numpy as np
import numpy.linalg as la

def gradient_method_backtracking(f, g, x0, s, alpha, beta, epsilon):
    x = x0
    grad = g(x)
    fun_val = f(x)
    iter = 0
    while la.norm(grad) > epsilon:
        iter = iter + 1
        t = s
        while fun_val - f(x - t * grad) < alpha * t * la.norm(grad)**2:
            t=beta*t
        x = x - t * grad
        fun_val = f(x)
        grad = g(x)
        print('iter_number = {0:3d}'.format(iter),
              'norm_grad = {0:2.6f}'.format(la.norm(grad)),
              'fun_val = {0:2.6f}'.format(fun_val))
    return x, fun_val
```

## 4.2. 梯度法

与前面的例子一样，我们将考虑最小化函数 $x^2 + 2y^2$ 的问题。为了使用带有回溯步长选择规则的梯度法，初始向量 $\mathbf{x}_0 = (2, 1)^T$，以及参数 $\varepsilon = 10^{-5}, s = 2, \alpha = \frac{1}{4}, \beta = \frac{1}{2}$，我们执行以下操作。

```matlab
A=[1,0;0,2];
[x,fun_val]=gradient_method_backtracking(@(x)x'*A*x,@(x)2*A*x, ...
[2;1],2,0.25,0.5,1e-5);
```

```python
A = np.array([[1, 0], [0, 2]])
f = lambda x : x @ A @ x
g = lambda x : 2 * A @ x
x0 = np.array([2.0, 1.0])
x, fun_val = gradient_method_backtracking(f, g, x0, 2, 0.25, 0.5, 1e-5)
```

得到的输出是

```
iter_number = 1 norm_grad = 2.000000 fun_val = 1.000000
iter_number = 2 norm_grad = 0.000000 fun_val = 0.000000
```

也就是说，带有回溯的梯度法仅在两次迭代后就终止了。事实上，在这种情况下（这可能纯粹是运气的结果），它收敛到了*精确的*最优解。在这个例子中，执行精确线搜索过程没有优势，实际上，通过非精确/回溯线搜索获得了更好的结果。计算经验告诉我们，在实践中，与精确线搜索相比，回溯并没有真正的缺点。

梯度法可能表现得相当糟糕。例如，考虑最小化问题

$$\min_{x,y} x^2 + \frac{1}{100} y^2,$$

并假设我们使用初始向量 $(\frac{1}{100}, 1)^T$ 的回溯梯度法：

```matlab
A=[1,0;0,0.01];
[x,fun_val]=gradient_method_backtracking(@(x)x'*A*x,@(x)2*A*x, ...
[0.01;1],2,0.25,0.5,1e-5);
```

```python
A = np.array([[1, 0], [0, 0.01]])
x0 = np.array([0.01, 1.0])
x, fun_val = gradient_method_backtracking(f, g, x0, 2, 0.25, 0.5, 1e-5)
```

输出是

```
iter_number = 1 norm_grad = 0.028003 fun_val = 0.009704
iter_number = 2 norm_grad = 0.027730 fun_val = 0.009324
iter_number = 3 norm_grad = 0.027465 fun_val = 0.008958
:
:
iter_number = 201 norm_grad = 0.000010 fun_val = 0.000000
```

显然，对于一个二维问题，201次迭代是一个很大的步数。由此产生的主要问题是，我们是否能找到一个量，能在某种意义上预测梯度法收敛所需的迭代次数；这个度量应该在某种意义上量化问题的“难度”。这是一个重要的问题，实际上并没有完整的答案，但在条件数的概念中可以找到部分答案。

#### 4.3 - 条件数

考虑二次最小化问题

$$\min_{\mathbf{x} \in \mathbb{R}^n} \{f(\mathbf{x}) \equiv \mathbf{x}^T \mathbf{A} \mathbf{x}\}, \quad (4.6)$$

其中 $\mathbf{A} \succ 0$。最优解显然是 $\mathbf{x}^* = 0$。带有精确线搜索的梯度法形式为

$$\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \mathbf{d}_k,$$

其中 $\mathbf{d}_k = 2\mathbf{A}\mathbf{x}_k$ 是 $f$ 在 $\mathbf{x}_k$ 处的梯度，由精确最小化规则选择的步长 $t_k$ 为（见公式 (4.3)）

$$t_k = \frac{\mathbf{d}_k^T \mathbf{d}_k}{2\mathbf{d}_k^T \mathbf{A} \mathbf{d}_k}. \quad (4.7)$$

成立

$$\begin{aligned} f(\mathbf{x}_{k+1}) &= \mathbf{x}_{k+1}^T \mathbf{A} \mathbf{x}_{k+1} \\ &= (\mathbf{x}_k - t_k \mathbf{d}_k)^T \mathbf{A} (\mathbf{x}_k - t_k \mathbf{d}_k) \\ &= \mathbf{x}_k^T \mathbf{A} \mathbf{x}_k - 2t_k \mathbf{d}_k^T \mathbf{A} \mathbf{x}_k + t_k^2 \mathbf{d}_k^T \mathbf{A} \mathbf{d}_k \\ &= \mathbf{x}_k^T \mathbf{A} \mathbf{x}_k - t_k \mathbf{d}_k^T \mathbf{d}_k + t_k^2 \mathbf{d}_k^T \mathbf{A} \mathbf{d}_k. \end{aligned}$$

将 (4.7) 中给出的 $t_k$ 表达式代入最后一个方程，我们得到

$$\begin{aligned} f(\mathbf{x}_{k+1}) &= \mathbf{x}_k^T \mathbf{A} \mathbf{x}_k - \frac{1}{4} \frac{(\mathbf{d}_k^T \mathbf{d}_k)^2}{\mathbf{d}_k^T \mathbf{A} \mathbf{d}_k} = \mathbf{x}_k^T \mathbf{A} \mathbf{x}_k \left( 1 - \frac{1}{4} \frac{(\mathbf{d}_k^T \mathbf{d}_k)^2}{(\mathbf{d}_k^T \mathbf{A} \mathbf{d}_k)(\mathbf{x}_k^T \mathbf{A} \mathbf{A}^{-1} \mathbf{A} \mathbf{x}_k)} \right) \\ &= \left( 1 - \frac{(\mathbf{d}_k^T \mathbf{d}_k)^2}{(\mathbf{d}_k^T \mathbf{A} \mathbf{d}_k)(\mathbf{d}_k^T \mathbf{A}^{-1} \mathbf{d}_k)} \right) f(\mathbf{x}_k). \quad (4.8) \end{aligned}$$

我们现在将使用以下著名的结果，也称为*Kantorovich不等式*。

> **引理 4.10 (Kantorovich不等式)。** *设 $\mathbf{A}$ 是一个正定 $n \times n$ 矩阵。那么对于任意 $0 \neq \mathbf{x} \in \mathbb{R}^n$，不等式*

$$\frac{(\mathbf{x}^T \mathbf{x})^2}{(\mathbf{x}^T \mathbf{A} \mathbf{x})(\mathbf{x}^T \mathbf{A}^{-1} \mathbf{x})} \geq \frac{4 \lambda_{\max}(\mathbf{A}) \lambda_{\min}(\mathbf{A})}{(\lambda_{\max}(\mathbf{A}) + \lambda_{\min}(\mathbf{A}))^2} \quad (4.9)$$

*成立。*

*证明。* 记 $m = \lambda_{\min}(\mathbf{A})$ 和 $M = \lambda_{\max}(\mathbf{A})$。矩阵 $\mathbf{A} + Mm\mathbf{A}^{-1}$ 的特征值为 $\lambda_i(\mathbf{A}) + \frac{Mm}{\lambda_i(\mathbf{A})}, i = 1, \dots, n$。容易证明一维函数 $\varphi(t) = t + \frac{Mm}{t}$ 在 $[m, M]$ 上的最大值在端点 $m$ 和 $M$ 处取得，对应的值为

## 4.3. 条件数

$M + m$，因此，由于 $m \leq \lambda_i(\mathbf{A}) \leq M$，可得 $\mathbf{A} + Mm\mathbf{A}^{-1}$ 的特征值小于或等于 $(M + m)$。于是，

$$\mathbf{A} + Mm\mathbf{A}^{-1} \leq (M + m)\mathbf{I}.$$

因此，对于任意 $\mathbf{x} \in \mathbb{R}^n$，

$$\mathbf{x}^T\mathbf{A}\mathbf{x} + Mm(\mathbf{x}^T\mathbf{A}^{-1}\mathbf{x}) \leq (M + m)(\mathbf{x}^T\mathbf{x}),$$

结合简单不等式 $\alpha\beta \leq \frac{1}{4}(\alpha + \beta)^2$（对于任意两个实数 $\alpha, \beta$），可得

$$(\mathbf{x}^T\mathbf{A}\mathbf{x})[Mm(\mathbf{x}^T\mathbf{A}^{-1}\mathbf{x})] \leq \frac{1}{4}[(\mathbf{x}^T\mathbf{A}\mathbf{x}) + Mm(\mathbf{x}^T\mathbf{A}^{-1}\mathbf{x})]^2 \leq \frac{(M + m)^2}{4}(\mathbf{x}^T\mathbf{x})^2,$$

经过一些简单的项重排，即可建立所需的结果。$\square$

回到问题 (4.6) 上梯度方法的收敛速率分析，利用 Kantorovich 不等式，由 (4.8) 可得

$$f(\mathbf{x}_{k+1}) \leq \left(1 - \frac{4Mm}{(M + m)^2}\right)f(\mathbf{x}_k) = \left(\frac{M - m}{M + m}\right)^2 f(\mathbf{x}_k),$$

其中 $M = \lambda_{\max}(\mathbf{A}), m = \lambda_{\min}(\mathbf{A})$。我们将上述讨论总结为以下引理。

> **引理 4.11.** *设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是通过精确线搜索的梯度下降法求解问题 (4.6) 所生成的序列。那么对于任意 $k = 0, 1, \dots$*
>
> $$f(\mathbf{x}_{k+1}) \leq \left(\frac{M - m}{M + m}\right)^2 f(\mathbf{x}_k), \tag{4.10}$$
>
> *其中 $M = \lambda_{\max}(\mathbf{A}), m = \lambda_{\min}(\mathbf{A})$。*

不等式 (4.10) 意味着

$$f(\mathbf{x}_k) \leq c^k f(\mathbf{x}_0),$$

其中 $c = \left(\frac{M - m}{M + m}\right)^2$。也就是说，函数值序列的上界是一个递减的几何序列。在这种情况下，我们称函数值序列以*线性速率*收敛到最优值。收敛速度取决于 $c$；$c$ 越大，收敛速度越慢。量 $c$ 也可以写成

$$c = \left(\frac{\chi - 1}{\chi + 1}\right)^2,$$

其中 $\chi = \frac{M}{m} = \frac{\lambda_{\max}(\mathbf{A})}{\lambda_{\min}(\mathbf{A})}$。由于 $c$ 是 $\chi$ 的增函数，因此梯度方法的行为取决于 $\mathbf{A}$ 的最大与最小特征值之比；这个数被称为*条件数*。虽然条件数可以定义于一般矩阵，但我们将仅限于正定矩阵。

> **定义 4.12 (条件数).** *设 $\mathbf{A}$ 是一个 $n \times n$ 正定矩阵。那么 $\mathbf{A}$ 的条件数定义为*
>
> $$\chi(\mathbf{A}) = \frac{\lambda_{\max}(\mathbf{A})}{\lambda_{\min}(\mathbf{A})}.$$

我们在示例 4.9 中已经发现一个例证：应用于具有大条件数的问题的梯度方法可能需要大量迭代，反之，应用于具有小条件数的问题的梯度方法很可能在少量步骤内收敛。确实，与函数 $x^2 + 0.01y^2$ 相关的矩阵的条件数是 $\frac{1}{0.01} = 100$，这相对较大，是导致收敛需要 201 次迭代的原因；而与函数 $x^2 + 2y^2$ ($x = 2$) 相关的矩阵的小条件数则是所需步骤数少的原因。具有大条件数的矩阵被称为*病态*矩阵，具有小条件数的矩阵被称为*良态*矩阵。当然，到目前为止的整个讨论都是针对二次目标函数这一受限类别，其中 Hessian 矩阵是常数，但条件数的概念也出现在非二次目标函数的背景下。在这种情况下，众所周知，$\mathbf{x}_k$ 收敛到给定驻点 $\mathbf{x}^*$ 的局部速率取决于 $\chi(\nabla^2 f(\mathbf{x}^*))$ 的条件数。我们将不专注于这些理论结果，而是通过一个著名的病态问题来说明它们。

**示例 4.13 (Rosenbrock 函数).** *Rosenbrock 函数*是如下函数：
$$f(x_1, x_2) = 100(x_2 - x_1^2)^2 + (1 - x_1)^2.$$
最优解显然是 $(x_1, x_2) = (1, 1)$，对应的最优值为 0。Rosenbrock 函数在最优解处是极度病态的。确实，
$$\nabla f(\mathbf{x}) = \begin{pmatrix} -400x_1(x_2 - x_1^2) - 2(1 - x_1) \\ 200(x_2 - x_1^2) \end{pmatrix},$$
$$\nabla^2 f(\mathbf{x}) = \begin{pmatrix} -400x_2 + 1200x_1^2 + 2 & -400x_1 \\ -400x_1 & 200 \end{pmatrix}.$$
不难证明 $(x_1, x_2) = (1, 1)$ 是 $f$ 的唯一驻点。此外，
$$\nabla^2 f(1, 1) = \begin{pmatrix} 802 & -400 \\ -400 & 200 \end{pmatrix}$$
因此条件数是

**MATLAB**
```matlab
A=[802,-400;-400,200];
cond(A)

ans =
   2.5080e+003
```

**Python**
```python
import numpy as np
A=np.array([[802, -400], [-400, 200]])
print(np.linalg.cond(A))

2508.009601277225
```

超过 2500 的条件数应该会对梯度方法的收敛速度产生严重影响。那么让我们在 Rosenbrock 函数上应用带回溯的梯度方法，起始向量为 $\mathbf{x}_0 = (2, 5)^T$：

**MATLAB**
```matlab
f=@(x) 100*(x(2)-x(1)^2)^2+(1-x(1))^2;
g=@(x) [-400*(x(2)-x(1)^2)*x(1)-2*(1-x(1));200*(x(2)-x(1)^2)];
[x, fun_val]=gradient_method_backtracking(f,g,[2;5],2,0.25,0.5,1e-5);
```

**Python**
```python
import numpy as np
import numpy.linalg as la
f = lambda x : 100 * (x[1] - x[0]**2)**2 + (1 - x[0])**2
g = lambda x : np.array([-400 * (x[1] - x[0]**2) * x[0] - 2 * (1 - x[0]),
                        200 * (x[1] - x[0]**2)])
x0 = np.array([2.0, 5.0])
x, fun_val = gradient_method_backtracking(f, g, x0, 2, 0.25, 0.5, 1e-5)
```

输出是

```
iter_number = 1 norm_grad = 118.254478 fun_val = 3.221022
iter_number = 2 norm_grad = 0.723051 fun_val = 1.496586
:
:
iter_number = 6889 norm_grad = 0.000019 fun_val = 0.000000
iter_number = 6890 norm_grad = 0.000009 fun_val = 0.000000
```

这次运行需要大量的 6890 次迭代，因此病态效应产生了显著影响。为了更好地理解这次悲观运行的本质，请考虑 Rosenbrock 函数的等高线图以及如图 4.2 所示的迭代点。注意，函数具有围绕唯一驻点 (1,1) 的香蕉形等高线。

![](img/1c0463bdf4b5518c41bce363910ad9b5_83_0.png)

##### 线性系统解的敏感性

条件数在研究线性方程组对右端向量扰动的敏感性方面起着重要作用。具体来说，假设我们给定一个线性系统 Ax = b，为简单起见，让我们假设 A 是正定的。线性系统的解当然是 x = A⁻¹b。现在，假设我们考虑右端不是 b，而是扰动 b + Δb。让我们将新系统的解表示为 x + Δx，即 A(x + Δx) = b + Δb。我们有

x + Δx = A⁻¹(b + Δb) = x + A⁻¹Δb,

因此解的变化是 $\Delta\mathbf{x} = \mathbf{A}^{-1}\Delta\mathbf{b}$。我们的目的是用右端扰动的相对误差 $\frac{\|\Delta\mathbf{b}\|}{\|\mathbf{b}\|}$ 来表示解的相对误差 $\frac{\|\Delta\mathbf{x}\|}{\|\mathbf{x}\|}$ 的界：

$$\frac{\|\Delta\mathbf{x}\|}{\|\mathbf{x}\|} = \frac{\|\mathbf{A}^{-1}\Delta\mathbf{b}\|}{\|\mathbf{x}\|} \leq \frac{\|\mathbf{A}^{-1}\| \cdot \|\Delta\mathbf{b}\|}{\|\mathbf{x}\|} = \frac{\lambda_{\max}(\mathbf{A}^{-1})\|\Delta\mathbf{b}\|}{\|\mathbf{x}\|},$$

其中最后一个等式源于正定矩阵 $\mathbf{D}$ 的谱范数是 $\|\mathbf{D}\| = \lambda_{\max}(\mathbf{D})$ 这一事实。由 $\mathbf{A}$ 的正定性可知 $\lambda_{\max}(\mathbf{A}^{-1}) = \frac{1}{\lambda_{\min}(\mathbf{A})}$，因此我们可以继续等式和不等式的链：

$$\begin{aligned} \frac{\|\Delta\mathbf{x}\|}{\|\mathbf{x}\|} &\leq \frac{1}{\lambda_{\min}(\mathbf{A})} \frac{\|\Delta\mathbf{b}\|}{\|\mathbf{x}\|} = \frac{1}{\lambda_{\min}(\mathbf{A})} \frac{\|\Delta\mathbf{b}\|}{\|\mathbf{A}^{-1}\mathbf{b}\|} \\ &\leq \frac{1}{\lambda_{\min}(\mathbf{A})} \cdot \frac{\|\Delta\mathbf{b}\|}{\lambda_{\min}(\mathbf{A}^{-1})\|\mathbf{b}\|} \\ &= \frac{\lambda_{\max}(\mathbf{A})}{\lambda_{\min}(\mathbf{A})} \frac{\|\Delta\mathbf{b}\|}{\|\mathbf{b}\|} \\ &= \kappa(\mathbf{A}) \frac{\|\Delta\mathbf{b}\|}{\|\mathbf{b}\|}, \end{aligned}$$

其中不等式 (4.11) 源于对于正定矩阵 $\mathbf{A}$，不等式 $\|\mathbf{A}^{-1}\mathbf{b}\| \geq \lambda_{\min}(\mathbf{A}^{-1})\|\mathbf{b}\|$ 成立。确实，

$$\|\mathbf{A}^{-1}\mathbf{b}\| = \sqrt{\mathbf{b}^T\mathbf{A}^{-2}\mathbf{b}} \geq \sqrt{\lambda_{\min}(\mathbf{A}^{-2})\|\mathbf{b}\|^2} = \lambda_{\min}(\mathbf{A}^{-1})\|\mathbf{b}\|.$$

因此我们可以推断，线性系统解对右端扰动的敏感性取决于系数矩阵的条件数。

**示例 4.14.** 作为一个例子，考虑矩阵

$$\mathbf{A} = \begin{pmatrix} 1+10^{-5} & 1 \\ 1 & 1+10^{-5} \end{pmatrix},$$

其条件数大于 200000：

**MATLAB**
```matlab
format long
A=[1+1e-5,1;1,1+1e-5];
cond(A)

ans =
   2.000009999998795e+005
```

**Python**
```python
import numpy as np
import numpy.linalg as la
A = np.array([[1 + 1e-5, 1], [1, 1 + 1e-5]])
print(la.cond(A))

200001.00000054264
```

系统

$$\mathbf{A}\mathbf{x} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$$

#### 4.4 对角缩放

病态问题是一个主要难题，人们已经开发了许多方法来规避它。其中最受欢迎的方法之一是通过对决策变量进行适当的线性变换来“调节”问题。更精确地说，考虑无约束最小化问题

$\min\{f(\mathbf{x}) : \mathbf{x} \in \mathbb{R}^n\}$。

对于给定的非奇异矩阵 $\mathbf{S} \in \mathbb{R}^{n \times n}$，我们进行线性变换 $\mathbf{x} = \mathbf{S}\mathbf{y}$，并得到等价问题

$\min\{g(\mathbf{y}) \equiv f(\mathbf{S}\mathbf{y}) : \mathbf{y} \in \mathbb{R}^n\}$。

由于 $\nabla g(\mathbf{y}) = \mathbf{S}^T \nabla f(\mathbf{S}\mathbf{y}) = \mathbf{S}^T \nabla f(\mathbf{x})$，因此应用于变换后问题的梯度法具有以下形式

$\mathbf{y}_{k+1} = \mathbf{y}_k - t_k \mathbf{S}^T \nabla f(\mathbf{S}\mathbf{y}_k)$。

将上式左乘 $\mathbf{S}$，并使用记号 $\mathbf{x}_k = \mathbf{S}\mathbf{y}_k$，我们得到递推公式

$\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \mathbf{S}\mathbf{S}^T \nabla f(\mathbf{x}_k)$。

定义 $\mathbf{D} = \mathbf{S}\mathbf{S}^T$，我们得到梯度法的以下版本，我们称之为具有缩放矩阵 $\mathbf{D}$ 的*缩放梯度法*：

$\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \mathbf{D} \nabla f(\mathbf{x}_k)$。

根据定义，矩阵 $\mathbf{D}$ 是正定的。当 $\nabla f(\mathbf{x}_k) \neq 0$ 时，方向 $-\mathbf{D}\nabla f(\mathbf{x}_k)$ 是 $f$ 在 $\mathbf{x}_k$ 处的一个下降方向，因为

$f'(\mathbf{x}_k; -\mathbf{D}\nabla f(\mathbf{x}_k)) = -\nabla f(\mathbf{x}_k)^T \mathbf{D} \nabla f(\mathbf{x}_k) < 0$，

其中严格不等式源于矩阵 $\mathbf{D}$ 的正定性。总结以上讨论，我们已经证明，具有缩放矩阵 $\mathbf{D}$ 的缩放梯度法等价于应用于函数 $g(\mathbf{y}) = f(\mathbf{D}^{1/2}\mathbf{y})$ 的梯度法。我们注意到 $g$ 的梯度和海森矩阵由下式给出

$$\nabla g(\mathbf{y}) = \mathbf{D}^{1/2}\nabla f(\mathbf{D}^{1/2}\mathbf{y}) = \mathbf{D}^{1/2}\nabla f(\mathbf{x}),$$
$$\nabla^2 g(\mathbf{y}) = \mathbf{D}^{1/2}\nabla^2 f(\mathbf{D}^{1/2}\mathbf{y})\mathbf{D}^{1/2} = \mathbf{D}^{1/2}\nabla^2 f(\mathbf{x})\mathbf{D}^{1/2},$$

其中 $\mathbf{x} = \mathbf{D}^{1/2}\mathbf{y}$。

缩放梯度法中的步长可以通过第 4.1 节描述的三种选项中的任何一种来选择。通常，在每次迭代中选择不同的缩放矩阵 $\mathbf{D}$ 是有益的，我们在下面明确描述这个版本。

> **缩放梯度法**

**输入：** $\varepsilon > 0$—容差参数。

**初始化：** 任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。
**一般步骤：** 对于任意 $k = 0, 1, 2, \dots$，执行以下步骤：

(a) 选取一个缩放矩阵 $\mathbf{D}_k > 0$。

(b) 通过在线搜索函数
$$g(t) = f(\mathbf{x}_k - t\mathbf{D}_k\nabla f(\mathbf{x}_k))$$
上执行线搜索来选取步长 $t_k$。

(c) 设置 $\mathbf{x}_{k+1} = \mathbf{x}_k - t_k\mathbf{D}_k\nabla f(\mathbf{x}_k)$。

(d) 如果 $\|\nabla f(\mathbf{x}_{k+1})\| \leq \varepsilon$，则停止，$\mathbf{x}_{k+1}$ 即为输出。

注意，停止准则被选择为 $\|\nabla f(\mathbf{x}_{k+1})\| \leq \varepsilon$。一个不同且可能更合适的停止准则可能涉及限制 $\mathbf{D}_k^{1/2}\nabla f(\mathbf{x}_{k+1})$ 的范数。

当然，出现的主要问题是如何选择缩放矩阵 $\mathbf{D}_k$。为了加速生成序列的收敛速度（该速度取决于缩放海森矩阵 $\mathbf{D}_k^{1/2}\nabla^2 f(\mathbf{x}_k)\mathbf{D}_k^{1/2}$ 的条件数），通常选择缩放矩阵使该缩放海森矩阵尽可能接近单位矩阵。当 $\nabla^2 f(\mathbf{x}_k) > 0$ 时，我们实际上可以选择 $\mathbf{D}_k = (\nabla^2 f(\mathbf{x}_k))^{-1}$，此时缩放海森矩阵变为单位矩阵。由此产生的方法

$$\mathbf{x}_{k+1} = \mathbf{x}_k - t_k\nabla^2 f(\mathbf{x}_k)^{-1}\nabla f(\mathbf{x}_k)$$

就是著名的*牛顿法*，这将是第 5 章的主题。牛顿法的一个困难在于它需要完全了解海森矩阵（如果它确实有二阶导数的话），此外，项 $\nabla^2 f(\mathbf{x}_k)^{-1}\nabla f(\mathbf{x}_k)$ 表明在每次迭代中需要求解一个形如 $\nabla^2 f(\mathbf{x}_k)\mathbf{d} = \nabla f(\mathbf{x}_k)$ 的线性系统，这从计算角度来看可能代价高昂。这就是为什么文献中建议使用更简单的缩放矩阵。所有缩放矩阵中最简单的是对角矩阵。对角缩放实际上是一个自然的想法，因为优化问题的病态性通常是由于决策变量的量级差异巨大造成的。例如，如果一个变量以公里为单位，另一个以毫米为单位，那么第一个变量比第二个大 6 个数量级。这个问题本可以在问题建模的初始阶段解决，但如果未解决，则可以通过对角重缩放来解决。对角元素的一个自然选择是

$$D_{ii} = (\nabla^2 f(\mathbf{x}_k))_{ii}^{-1}.$$

采用上述选择，$\mathbf{D}^{1/2} \nabla^2 f(\mathbf{x}_k) \mathbf{D}^{1/2}$ 的对角元素都为 1。当然，这种选择仅在海森矩阵的对角线为正时才可行。

**示例 4.15。** 考虑问题

$$\min\{1000x_1^2 + 40x_1x_2 + x_2^2\}.$$

我们首先使用精确步长的梯度法，初始点为 $(1, 1000)^T$，容差参数 $\varepsilon = 10^{-5}$，使用 MATLAB/Python 函数 `gradient_method_quadratic`，该函数使用精确线搜索。

```matlab
A=[1000,20;20,1];
gradient_method_quadratic(A, [0;0], [1;1000], 1e-5);
```

```python
import numpy as np
import numpy.linalg as la
A = np.array([[1000, 20], [20, 1]])
b = np.array([0, 0])
x0 = np.array([1.0, 1000.0])
x, f_val = gradient_method_quadratic(A, b, x0, 1e-5)
```

```
输出
iter_number = 1 norm_grad = 1199.023961 fun_val = 598776.964973
iter_number = 2 norm_grad = 24186.628410 fun_val = 344412.923902
iter_number = 3 norm_grad = 689.671401 fun_val = 198104.25098
:
:
iter_number = 68 norm_grad = 0.000287 fun_val = 0.000000
iter_number = 69 norm_grad = 0.000008 fun_val = 0.000000
```

迭代次数过多并不奇怪，因为相关矩阵的条件数很大：

```matlab
cond(A)
ans =
1.6680e+003
```

```python
print(la.cond(A))
1668.0010671466664
```

具有对角缩放矩阵的缩放梯度法

$$\mathbf{D} = \begin{pmatrix} \frac{1}{1000} & 0 \\ 0 & 1 \end{pmatrix}$$

应该收敛得更快，因为缩放矩阵 $\mathbf{D}^{1/2} \mathbf{A} \mathbf{D}^{1/2}$ 的条件数要小得多：

```matlab
D=diag(1./diag(A));
A_cond=sqrt(D)*A*sqrt(D);
A_cond
cond(A_cond)

A_cond =
    1.0000    0.6325
    0.6325    1.0000

4.4415
```

```python
D = np.diag(1 / np.diag(A))
A_cond = np.sqrt(D) @ A @ np.sqrt(D)
print(A_cond)
print(la.cond(A_cond))

[[1.         0.63245553]
 [0.63245553 1.        ]]
4.441518440112253
```

为了检查缩放梯度法的性能，我们将使用函数 `gradient_method_quadratic` 的一个轻微修改版本，我们称之为 `gradient_scaled_quadratic`。此函数利用精确线搜索。

```matlab
function [x,fun_val]=gradient_scaled_quadratic(A,b,D,x0,epsilon)
% 输入
% ======================
% A,b ..... 定义目标函数 x^TAx+2b^Tx 的矩阵和向量
% D ........ 缩放矩阵
% x0 ...... 方法的起始点
% epsilon . 容差参数
% 输出
% ======================
% x ........ min(x^TAx+2b^Tx) 的一个最优解（在容差范围内）
% fun_val . 在容差范围内的最优函数值

x=x0;
iter=0;
grad=2*(A*x+b);
while (norm(grad)>epsilon)
    iter=iter+1;
    t=grad'*D*grad/(2*(grad'*D')*A*(D*grad));
    x=x-t*D*grad;
    grad=2*(A*x+b);
    fun_val=x'*A*x+2*b'*x;
    fprintf('iter_number = %3d norm_grad = %2.6f fun_val = %2.6f \n',iter,norm(grad),fun_val);
end
```

```python
def gradient_scaled_quadratic(A, b, D, x0, epsilon):
    x = x0
    iter = 0
    grad = 2 * (A @ x + b)
    while la.norm(grad)>epsilon:
        iter = iter + 1
        t = grad @ D @ grad/(2 * (grad @ D.T) @ A @ (D @ grad))
        x = x - t * D @ grad
        grad = 2 * (A @ x + b)
        fun_val = x @ A @ x + 2 * b @ x
        print('iter_number = {0:2d}'.format(iter),
              'norm_grad = {0:.4f}'.format(la.norm(grad)),
              'fun_val = {0:.4f}'.format(fun_val))
    return x, fun_val
```

#### 4.5. 高斯-牛顿法

运行此代码仅需19次迭代：

```matlab
gradient_scaled_quadratic(A, [0;0], D, [1;1000], 1e-5);
```

```python
x, f_val = gradient_scaled_quadratic(A, b, D, x0, 1e-5)
```

```
Output
iter_number = 1 norm_grad = 10461.338850 fun_val = 102437.875289
iter_number = 2 norm_grad = 4137.812524 fun_val = 10080.228908
:
:
iter_number = 18 norm_grad = 0.000036 fun_val = 0.000000
iter_number = 19 norm_grad = 0.000009 fun_val = 0.000000
ans =
1.0e-006 *
-0.0106
0.3061
```

##### 4.5 ■ 高斯-牛顿法

在第3.5节中，我们考虑了非线性最小二乘问题

$$\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ g(\mathbf{x}) \equiv \sum_{i=1}^m (f_i(\mathbf{x}) - c_i)^2 \right\}. \tag{4.12}$$

我们在此假设对于所有 $i = 1, 2, \dots, m$，函数 $f_1, \dots, f_m$ 在 $\mathbb{R}^n$ 上连续可微，且 $c_1, \dots, c_m \in \mathbb{R}$。该问题有时也用向量值函数表示为

$$F(\mathbf{x}) = \begin{pmatrix} f_1(\mathbf{x}) - c_1 \\ f_2(\mathbf{x}) - c_2 \\ \vdots \\ f_m(\mathbf{x}) - c_m \end{pmatrix},$$

从而具有形式

$$\min \|F(\mathbf{x})\|^2.$$

高斯-牛顿法的一般步骤如下：给定第 $k$ 次迭代点 $\mathbf{x}_k$，下一个迭代点通过最小化 $f_i$ 在 $\mathbf{x}_k$ 处的线性近似的平方和来选择，即

$$\mathbf{x}_{k+1} = \operatorname{argmin}_{\mathbf{x} \in \mathbb{R}^n} \left\{ \sum_{i=1}^m \left[ f_i(\mathbf{x}_k) + \nabla f_i(\mathbf{x}_k)^T (\mathbf{x} - \mathbf{x}_k) - c_i \right]^2 \right\}. \tag{4.13}$$

上述最小化问题本质上是线性最小二乘问题

$$\min_{\mathbf{x} \in \mathbb{R}^n} \|\mathbf{A}_k \mathbf{x} - \mathbf{b}_k\|^2,$$

其中

$$\mathbf{A}_k = \begin{pmatrix} \nabla f_1(\mathbf{x}_k)^T \\ \nabla f_2(\mathbf{x}_k)^T \\ \vdots \\ \nabla f_m(\mathbf{x}_k)^T \end{pmatrix} = J(\mathbf{x}_k)$$

是所谓的*雅可比*矩阵，且

$$\mathbf{b}_k = \begin{pmatrix} \nabla f_1(\mathbf{x}_k)^T \mathbf{x}_k - f_1(\mathbf{x}_k) + c_1 \\ \nabla f_2(\mathbf{x}_k)^T \mathbf{x}_k - f_2(\mathbf{x}_k) + c_2 \\ \vdots \\ \nabla f_m(\mathbf{x}_k)^T \mathbf{x}_k - f_m(\mathbf{x}_k) + c_m \end{pmatrix} = J(\mathbf{x}_k)\mathbf{x}_k - F(\mathbf{x}_k).$$

当然，其基本假设是 $J(\mathbf{x}_k)$ 具有满列秩；否则，(4.13) 中的最小化将不会产生唯一的极小点。在这种情况下，我们也可以写出高斯-牛顿迭代的显式表达式（参见第3章公式(3.1)）：

$$\mathbf{x}_{k+1} = (J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} J(\mathbf{x}_k)^T \mathbf{b}_k.$$

注意，该方法也可以写成

$$\begin{aligned} \mathbf{x}_{k+1} &= (J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} J(\mathbf{x}_k)^T (J(\mathbf{x}_k)\mathbf{x}_k - F(\mathbf{x}_k)) \\ &= \mathbf{x}_k - (J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} J(\mathbf{x}_k)^T F(\mathbf{x}_k). \end{aligned}$$

因此，高斯-牛顿方向为 $\mathbf{d}_k = (J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} J(\mathbf{x}_k)^T F(\mathbf{x}_k)$。注意到 $\nabla g(\mathbf{x}) = 2J(\mathbf{x})^T F(\mathbf{x})$，我们可以得出结论

$$\mathbf{d}_k = \frac{1}{2}(J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} \nabla g(\mathbf{x}_k),$$

这意味着高斯-牛顿法本质上是一种缩放梯度法，其正定缩放矩阵为

$$\mathbf{D}_k = \frac{1}{2}(J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1}.$$

这一事实也解释了为什么高斯-牛顿法是一种下降方向法。到目前为止描述的方法也被称为*纯高斯-牛顿法*，因为不涉及步长。为了将此方法转化为实用算法，引入了步长，从而得到*阻尼高斯-牛顿法*。

> **阻尼高斯-牛顿法**

**输入：** $\varepsilon > 0$ – 容差参数。

**初始化：** 任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。

**一般步骤：** 对于任意 $k = 0, 1, 2, \dots$，执行以下步骤：

(a) 令 $\mathbf{d}_k = (J(\mathbf{x}_k)^T J(\mathbf{x}_k))^{-1} J(\mathbf{x}_k)^T F(\mathbf{x}_k)$。

(b) 通过在线搜索函数
$$h(t) = g(\mathbf{x}_k - t \mathbf{d}_k)$$
上执行线搜索过程来确定 $t_k$。

(c) 令 $\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \mathbf{d}_k$。

(d) 若 $\|\nabla g(\mathbf{x}_{k+1})\| \leq \varepsilon$，则停止，输出 $\mathbf{x}_{k+1}$。

#### 4.6 费马-韦伯问题

梯度法是许多其他方法的基础，这些方法初看起来可能与之无关。一个有趣的例子是费马-韦伯问题。17世纪，皮埃尔·德·费马提出了以下问题：“给定平面上三个不同的点，找到一个点，使其到这三个点的距离之和最小。”意大利物理学家托里拆利解决了这个问题，并定义了一种用尺规作图找到该点的方法（因此该点被称为“托里拆利点”或“托里拆利-费马点”）。后来，德国经济学家韦伯将其推广到空间 $\mathbb{R}^n$ 中任意数量点的问题。今天被称为“费马-韦伯问题”的问题是：给定 $\mathbb{R}^n$ 中的 $m$ 个点：$\mathbf{a}_1, \dots, \mathbf{a}_m$——也称为“锚点”——以及 $m$ 个权重 $\omega_1, \omega_2, \dots, \omega_m > 0$，找到一个点 $\mathbf{x} \in \mathbb{R}^n$，使其到每个点 $\mathbf{a}_1, \dots, \mathbf{a}_m$ 的加权距离之和最小。数学上，该问题可以表述为最小化问题

$$\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}) \equiv \sum_{i=1}^m \omega_i \|\mathbf{x} - \mathbf{a}_i\| \right\}.$$

注意，目标函数在锚点 $\mathbf{a}_1, \dots, \mathbf{a}_m$ 处不可微。该问题是基本的定位问题之一，是*设施选址*问题的一个实例。例如，$\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$ 可以代表城市的位置，而 $\mathbf{x}$ 将是新机场或医院（或任何其他为这些城市服务的设施）的位置；权重可能与每个城市的人口规模成正比。解决该问题的一种流行方法由魏茨费尔德于1937年提出。起点是一阶最优性条件：

$$\nabla f(\mathbf{x}) = 0.$$

注意，我们在此隐含地假设 $\mathbf{x}$ 不是锚点。最后一个等式可以显式地写为

$$\sum_{i=1}^m \omega_i \frac{\mathbf{x} - \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|} = 0.$$

经过一些代数运算，最后一个关系可以写成

$$\left( \sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x} - \mathbf{a}_i\|} \right) \mathbf{x} = \sum_{i=1}^m \frac{\omega_i \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|},$$

这等同于

$$\mathbf{x} = \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x} - \mathbf{a}_i\|}} \sum_{i=1}^m \frac{\omega_i \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|}.$$

因此，我们可以将最优性条件重新表述为 $\mathbf{x} = T(\mathbf{x})$，其中 $T$ 是算子

$$T(\mathbf{x}) \equiv \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x} - \mathbf{a}_i\|}} \sum_{i=1}^m \frac{\omega_i \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|}.$$

因此，寻找 $f$ 的驻点的问题可以重新表述为寻找 $T$ 的不动点的问题。因此，解决该问题的一个自然方法是通过不动点法，即通过迭代

$$\mathbf{x}_{k+1} = T(\mathbf{x}_k).$$

##### 魏茨费尔德法

**初始化：** 选取 $\mathbf{x}_0 \in \mathbb{R}^n$，使得 $\mathbf{x}_0 \neq \mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$。

**一般步骤：** 对于任意 $k = 0, 1, 2, \dots$，计算
$$\mathbf{x}_{k+1} = T(\mathbf{x}_k) = \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}} \sum_{i=1}^m \frac{\omega_i \mathbf{a}_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}. \quad (4.14)$$

注意，该算法仅在迭代点 $\mathbf{x}_k$ 全部不同于 $\mathbf{a}_1, \dots, \mathbf{a}_m$ 时才有定义。尽管该算法最初是作为不动点法提出的，但令人惊讶的事实是它本质上是一种梯度法。确实，

$$\begin{aligned}
\mathbf{x}_{k+1} &= \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}} \sum_{i=1}^m \frac{\omega_i \mathbf{a}_i}{\|\mathbf{x}_k - \mathbf{a}_i\|} \\
&= \mathbf{x}_k - \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}} \sum_{i=1}^m \omega_i \frac{\mathbf{x}_k - \mathbf{a}_i}{\|\mathbf{x}_k - \mathbf{a}_i\|} \\
&= \mathbf{x}_k - \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}} \nabla f(\mathbf{x}_k).
\end{aligned}$$

因此，魏茨费尔德法本质上是梯度法，其步长选择特殊：

$$t_k = \frac{1}{\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x}_k - \mathbf{a}_i\|}}.$$

当然，我们还剩下几个问题。该方法是否定义良好？也就是说，我们能否保证没有一个迭代点 $\mathbf{x}_k$ 等于任何点 $\mathbf{a}_1, \dots, \mathbf{a}_m$？目标函数值序列是否递减？序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 是否收敛到全局最优解？我们将在本节中至少回答其中部分问题。

我们希望证明生成的函数值序列是非递增的。为此，我们定义辅助函数

$$h(\mathbf{y}, \mathbf{x}) \equiv \sum_{i=1}^m \omega_i \frac{\|\mathbf{y} - \mathbf{a}_i\|^2}{\|\mathbf{x} - \mathbf{a}_i\|}, \quad \mathbf{y} \in \mathbb{R}^n, \quad \mathbf{x} \in \mathbb{R}^n \setminus \mathscr{A},$$

其中 $\mathscr{A} \equiv \{\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m\}$。函数 $h(\cdot, \cdot)$ 具有几个重要性质。首先，算子 $T$ 可以通过在所有 $\mathbf{y} \in \mathbb{R}^n$ 上最小化函数 $h(\mathbf{y}, \mathbf{x})$ 来在向量 $\mathbf{x} \notin \mathscr{A}$ 处计算。

**引理 4.16.** *对于任意 $\mathbf{x} \in \mathbb{R}^n \setminus \mathscr{A}$，有*

$$T(\mathbf{x}) = \operatorname{argmin}_{\mathbf{y}} \{h(\mathbf{y}, \mathbf{x}) : \mathbf{y} \in \mathbb{R}^n\}. \quad (4.15)$$

**证明.** 函数 $h(\cdot, \mathbf{x})$ 是一个二次函数，其关联矩阵是正定的。事实上，关联矩阵是 $(\sum_{i=1}^m \frac{\omega_i}{\|\mathbf{x} - \mathbf{a}_i\|}) \mathbf{I}$。因此，根据引理2.41，(4.15) 的唯一全局最小值（我们记为 $\mathbf{y}^*$）是 $h(\cdot, \mathbf{x})$ 的唯一驻点，即使梯度为零的点：

$$\nabla_{\mathbf{y}} h(\mathbf{y}^*, \mathbf{x}) = 0.$$

## 4.6. 费马-韦伯问题

因此，

$$2 \sum_{i=1}^{m} \omega_i \frac{\mathbf{y}^* - \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|} = 0.$$

从最后一个方程中解出 $\mathbf{y}^*$，可得 $\mathbf{y}^* = T(\mathbf{x})$，结论得证。$\square$

引理 4.16 基本上表明，魏茨费尔德方法的更新公式可以写成

$$\mathbf{x}_{k+1} = \operatorname{argmin}\{b(\mathbf{x}, \mathbf{x}_k) : \mathbf{x} \in \mathbb{R}^n\}.$$

我们现在准备证明 $b$ 的其他重要性质，这些性质对于证明序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 非递增至关重要。

**引理 4.17.** 若 $\mathbf{x} \in \mathbb{R}^n \setminus \mathscr{A}$，则

- (a) $b(\mathbf{x}, \mathbf{x}) = f(\mathbf{x})$，
- (b) 对任意 $\mathbf{y} \in \mathbb{R}^n$，有 $b(\mathbf{y}, \mathbf{x}) \geq 2f(\mathbf{y}) - f(\mathbf{x})$，
- (c) $f(T(\mathbf{x})) \leq f(\mathbf{x})$，且 $f(T(\mathbf{x})) = f(\mathbf{x})$ 当且仅当 $\mathbf{x} = T(\mathbf{x})$，
- (d) $\mathbf{x} = T(\mathbf{x})$ 当且仅当 $\nabla f(\mathbf{x}) = 0$。

**证明.** (a) $b(\mathbf{x}, \mathbf{x}) = \sum_{i=1}^{m} \omega_i \frac{\|\mathbf{x} - \mathbf{a}_i\|^2}{\|\mathbf{x} - \mathbf{a}_i\|} = \sum_{i=1}^{m} \omega_i \|\mathbf{x} - \mathbf{a}_i\| = f(\mathbf{x})$。

(b) 对于任意非负数 $a$ 和正数 $b$，不等式

$$\frac{a^2}{b} \geq 2a - b$$

成立。将 $a = \|\mathbf{y} - \mathbf{a}_i\|$ 和 $b = \|\mathbf{x} - \mathbf{a}_i\|$ 代入，可得对任意 $i = 1, 2, \ldots, m$，

$$\frac{\|\mathbf{y} - \mathbf{a}_i\|^2}{\|\mathbf{x} - \mathbf{a}_i\|} \geq 2\|\mathbf{y} - \mathbf{a}_i\| - \|\mathbf{x} - \mathbf{a}_i\|.$$

将上述不等式乘以 $\omega_i$ 并对 $i = 1, 2, \ldots, m$ 求和，我们得到

$$\sum_{i=1}^{m} \omega_i \frac{\|\mathbf{y} - \mathbf{a}_i\|^2}{\|\mathbf{x} - \mathbf{a}_i\|} \geq 2 \sum_{i=1}^{m} \omega_i \|\mathbf{y} - \mathbf{a}_i\| - \sum_{i=1}^{m} \omega_i \|\mathbf{x} - \mathbf{a}_i\|.$$

因此，

$$b(\mathbf{y}, \mathbf{x}) \geq 2f(\mathbf{y}) - f(\mathbf{x}). \tag{4.16}$$

(c) 由于 $T(\mathbf{x}) = \operatorname{argmin}_{\mathbf{y} \in \mathbb{R}^n} b(\mathbf{y}, \mathbf{x})$，可得

$$b(T(\mathbf{x}), \mathbf{x}) \leq b(\mathbf{x}, \mathbf{x}) = f(\mathbf{x}), \tag{4.17}$$

其中最后一个等式由 (a) 部分得出。由引理的 (b) 部分可得

$$b(T(\mathbf{x}), \mathbf{x}) \geq 2f(T(\mathbf{x})) - f(\mathbf{x}), \tag{4.18}$$

从而确立了 $f(T(\mathbf{x})) \leq f(\mathbf{x})$ 这一事实。为了完成证明，我们需要证明 $f(T(\mathbf{x})) = f(\mathbf{x})$ 当且仅当 $T(\mathbf{x}) = \mathbf{x}$。当然，如果 $T(\mathbf{x}) = \mathbf{x}$，那么 $f(T(\mathbf{x})) = f(\mathbf{x})$。为了证明反向蕴含，我们假设 $f(T(\mathbf{x})) = f(\mathbf{x})$。由不等式链 (4.18) 可知 $h(\mathbf{x}, \mathbf{x}) = f(\mathbf{x}) = h(T(\mathbf{x}), \mathbf{x})$。由于 $h(\cdot, \mathbf{x})$ 的唯一最小化点是 $T(\mathbf{x})$，因此可得 $\mathbf{x} = T(\mathbf{x})$。

(d) (d) 的证明通过简单的代数运算即可完成。$\square$

我们现在准备证明在假设所有迭代点都不是锚点的情况下，序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 的下降性质。

**引理 4.18.** *设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由魏茨费尔德方法 (4.14) 生成的序列，其中我们假设对所有 $k \geq 0$，$\mathbf{x}_k \notin \mathscr{A}$。那么我们有以下结论：*

- (a) *序列 $\{f(\mathbf{x}_k)\}$ 是非递增的：对任意 $k \geq 0$，不等式 $f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}_k)$ 成立。*
- (b) *对任意 $k$，$f(\mathbf{x}_k) = f(\mathbf{x}_{k+1})$ 当且仅当 $\nabla f(\mathbf{x}_k) = 0$。*

*证明.* (a) 由于对所有 $k$，$\mathbf{x}_k \notin \mathscr{A}$，此结果通过在引理 4.17 的 (c) 部分中代入 $\mathbf{x} = \mathbf{x}_k$ 即可得出。

(b) 由引理 4.17 的 (c) 部分可知，$f(\mathbf{x}_k) = f(\mathbf{x}_{k+1}) = f(T(\mathbf{x}_k))$ 当且仅当 $\mathbf{x}_k = \mathbf{x}_{k+1} = T(\mathbf{x}_k)$。由引理 4.17 的 (d) 部分，关系式 $f(\mathbf{x}_k) = f(T(\mathbf{x}_k))$ 等价于 $\nabla f(\mathbf{x}_k) = 0$。$\square$

因此我们已经证明，只要我们没有陷入一个驻点，序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 就是严格递减的。其潜在假设 $\mathbf{x}_k \notin \mathscr{A}$ 存在问题，因为它无法轻易得到保证。确保该方法生成的序列不包含锚点的一种方法是选择起始点 $\mathbf{x}_0$，使其函数值严格小于所有锚点的函数值：

$$f(\mathbf{x}_0) < \min\{f(\mathbf{a}_0), f(\mathbf{a}_1), \dots, f(\mathbf{a}_m)\}.$$

这个假设，结合该方法生成的序列函数值的单调性，意味着迭代点不包含锚点。我们将证明，在这个假设下，$\{\mathbf{x}_k\}_{k \geq 0}$ 的任何收敛子序列都收敛到一个驻点。

**定理 4.19.** *设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由魏茨费尔德方法生成的序列，并假设 $f(\mathbf{x}_0) < \min\{f(\mathbf{a}_1), f(\mathbf{a}_2), \dots, f(\mathbf{a}_m)\}$。那么 $\{\mathbf{x}_k\}_{k \geq 0}$ 的所有极限点都是 $f$ 的驻点。*

*证明.* 设 $\{\mathbf{x}_{k_n}\}_{n \geq 0}$ 是 $\{\mathbf{x}_k\}_{k \geq 0}$ 的一个收敛到点 $\mathbf{x}^*$ 的子序列。由该方法的单调性和目标函数的连续性，我们有

$$f(\mathbf{x}^*) \leq f(\mathbf{x}_0) < \min\{f(\mathbf{a}_1), f(\mathbf{a}_2), \dots, f(\mathbf{a}_m)\}.$$

因此，$\mathbf{x}^* \notin \mathscr{A}$，从而 $\nabla f(\mathbf{x}^*)$ 有定义。我们将证明 $\nabla f(\mathbf{x}^*) = 0$。由算子 $T$ 在 $\mathbf{x}^*$ 处的连续性可知，当 $n \to \infty$ 时，$\mathbf{x}_{k_n+1} = T(\mathbf{x}_{k_n}) \to T(\mathbf{x}^*)$。函数值序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 是非递增的且有下界 0，因此收敛到一个值，我们记为 $f^*$。显然，$\{f(\mathbf{x}_{k_n})\}_{n \geq 0}$ 和 $\{f(\mathbf{x}_{k_n+1})\}_{n \geq 0}$ 都收敛到 $f^*$。由 $f$ 的连续性，我们得到 $f(T(\mathbf{x}^*)) = f(\mathbf{x}^*) = f^*$，根据引理 4.17 的 (c) 和 (d) 部分，这意味着 $\nabla f(\mathbf{x}^*) = 0$。$\square$

可以证明，对于费马-韦伯问题，驻点就是全局最优解，因此定理 4.19 表明该方法生成的序列的所有极限点都是全局最优解。事实上，也可以证明整个序列收敛到一个全局最优解，但此分析超出了本书的范围。

#### 4.7 梯度法的收敛性分析

##### 4.7.1 梯度的利普希茨性质

在本节中，我们将对应用于无约束最小化问题的梯度法进行收敛性分析

$$\min\{f(\mathbf{x}) : \mathbf{x} \in \mathbb{R}^n\}.$$

我们将假设目标函数 $f$ 是连续可微的，并且其梯度 $\nabla f$ 在 $\mathbb{R}^n$ 上是利普希茨连续的，这意味着存在 $L > 0$ 使得

$$\|\nabla f(\mathbf{x}) - \nabla f(\mathbf{y})\| \leq L\|\mathbf{x} - \mathbf{y}\| \text{ 对任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n.$$

注意，如果 $\nabla f$ 是利普希茨常数为 $L$ 的，那么对于所有 $\tilde{L} \geq L$，它也是利普希茨常数为 $\tilde{L}$ 的。因此，对于一个具有利普希茨梯度的函数，本质上存在无限多个利普希茨常数。通常，我们感兴趣的是最小的可能利普希茨常数。具有利普希茨常数为 $L$ 的梯度的函数类记为 $C_L^{1,1}(\mathbb{R}^n)$ 或简写为 $C_L^{1,1}$。偶尔，当利普希茨常数的确切值不重要时，我们会省略它，并将该类记为 $C^{1,1}$。对于给定的 $D \subseteq \mathbb{R}^n$，所有在 $D$ 上连续可微且其梯度对任意 $\mathbf{x}, \mathbf{y} \in D$ 满足上述利普希茨条件的函数集合记为 $C_L^{1,1}(D)$。以下是一些 $C^{1,1}$ 函数的简单例子：

- **线性函数.** 给定 $\mathbf{a} \in \mathbb{R}^n$，函数 $f(\mathbf{x}) = \mathbf{a}^T \mathbf{x}$ 属于 $C_0^{1,1}$。
- **二次函数.** 设 $\mathbf{A}$ 是一个 $n \times n$ 对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。那么函数 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$ 是一个 $C^{1,1}$ 函数。

为了计算二次函数 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$ 的一个利普希茨常数，我们可以使用利普希茨连续性的定义：

$$\|\nabla f(\mathbf{x}) - \nabla f(\mathbf{y})\| = 2\|(\mathbf{A}\mathbf{x} + \mathbf{b}) - (\mathbf{A}\mathbf{y} + \mathbf{b})\| = 2\|\mathbf{A}\mathbf{x} - \mathbf{A}\mathbf{y}\| = 2\|\mathbf{A}(\mathbf{x} - \mathbf{y})\| \leq 2\|\mathbf{A}\| \cdot \|\mathbf{x} - \mathbf{y}\|.$$

因此我们得出结论，$\nabla f$ 的一个利普希茨常数是 $2\|\mathbf{A}\|$。

一个有用的事实，如下述结果所述，是对于二次连续可微函数，梯度的利普希茨连续性等价于海森矩阵的有界性。

> **定理 4.20.** *设 $f$ 是 $\mathbb{R}^n$ 上的二次连续可微函数。那么以下两个命题是等价的：*
>
> *(a) $f \in C_L^{1,1}(\mathbb{R}^n)$。*
>
> *(b) 对任意 $\mathbf{x} \in \mathbb{R}^n$，有 $\|\nabla^2 f(\mathbf{x})\| \leq L$。*

**证明.** (b) $\Rightarrow$ (a)。假设对任意 $\mathbf{x} \in \mathbb{R}^n$，有 $\|\nabla^2 f(\mathbf{x})\| \leq L$。那么由微积分基本定理，对所有 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，我们有

$$\nabla f(\mathbf{y}) = \nabla f(\mathbf{x}) + \int_0^1 \nabla^2 f(\mathbf{x} + t(\mathbf{y} - \mathbf{x}))(\mathbf{y} - \mathbf{x}) dt$$
$$= \nabla f(\mathbf{x}) + \left( \int_0^1 \nabla^2 f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) dt \right) \cdot (\mathbf{y} - \mathbf{x}).$$

因此，

$$\|\nabla f(\mathbf{y}) - \nabla f(\mathbf{x})\| = \left\| \left( \int_0^1 \nabla^2 f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) dt \right) \cdot (\mathbf{y} - \mathbf{x}) \right\|$$
$$\leq \left\| \int_0^1 \nabla^2 f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) dt \right\| \|\mathbf{y} - \mathbf{x}\|$$
$$\leq \left( \int_0^1 \|\nabla^2 f(\mathbf{x} + t(\mathbf{y} - \mathbf{x}))\| dt \right) \|\mathbf{y} - \mathbf{x}\|$$
$$\leq L \|\mathbf{y} - \mathbf{x}\|,$$

这就建立了所需的结果 $f \in C_L^{1,1}$。

(a) $\Rightarrow$ (b)。现在假设 $f \in C_L^{1,1}$。那么根据微积分基本定理，对于任意 $\mathbf{d} \in \mathbb{R}^n$ 和 $\alpha > 0$，我们有

$$\nabla f(\mathbf{x} + \alpha \mathbf{d}) - \nabla f(\mathbf{x}) = \int_0^\alpha \nabla^2 f(\mathbf{x} + t \mathbf{d}) dt.$$

因此，

$$\left\| \left( \int_0^\alpha \nabla^2 f(\mathbf{x} + t \mathbf{d}) dt \right) \mathbf{d} \right\| = \|\nabla f(\mathbf{x} + \alpha \mathbf{d}) - \nabla f(\mathbf{x})\| \leq \alpha L \|\mathbf{d}\|.$$

两边除以 $\alpha$ 并取极限 $\alpha \to 0^+$，我们得到

$$\|\nabla^2 f(\mathbf{x}) \mathbf{d}\| \leq L \|\mathbf{d}\|,$$

这意味着 $\|\nabla^2 f(\mathbf{x})\| \leq L$。$\square$

**例 4.21。** 设 $f : \mathbb{R} \to \mathbb{R}$ 由 $f(x) = \sqrt{1 + x^2}$ 给出。那么对于任意 $x \in \mathbb{R}$，

$$0 \leq f''(x) = \frac{1}{(1 + x^2)^{3/2}} \leq 1$$

因此 $f \in C_1^{1,1}$。$\blacksquare$

##### 4.7.2 - 下降引理

对于 $C^{1,1}$ 函数，一个重要的结果是它们在整个空间上可以被一个二次函数从上方界定。这个结果被称为“下降引理”，是基于梯度的方法收敛性证明的基础。

**引理 4.22（下降引理）。** 设 $D \subseteq \mathbb{R}^n$ 且 $f \in C_L^{1,1}(D)$，其中 $L > 0$。那么对于任意满足 $[\mathbf{x}, \mathbf{y}] \subseteq D$ 的 $\mathbf{x}, \mathbf{y} \in D$，有

$$f(\mathbf{y}) \leq f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) + \frac{L}{2} \|\mathbf{x} - \mathbf{y}\|^2.$$

*证明。* 根据微积分基本定理，

$$f(\mathbf{y}) - f(\mathbf{x}) = \int_0^1 \langle \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})), \mathbf{y} - \mathbf{x} \rangle dt.$$

因此，

$$f(\mathbf{y}) - f(\mathbf{x}) = \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle + \int_0^1 \langle \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle dt.$$

于是，

$$|f(\mathbf{y}) - f(\mathbf{x}) - \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle| = \left| \int_0^1 \langle \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle dt \right|$$
$$\leq \int_0^1 |\langle \nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle| dt$$
$$\leq \int_0^1 \|\nabla f(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - \nabla f(\mathbf{x})\| \cdot \|\mathbf{y} - \mathbf{x}\| dt$$
$$\leq \int_0^1 t L \|\mathbf{y} - \mathbf{x}\|^2 dt$$
$$= \frac{L}{2} \|\mathbf{y} - \mathbf{x}\|^2. \quad \square$$

注意，下降引理的证明实际上同时给出了函数的上界和下界：

$$f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) - \frac{L}{2}\|\mathbf{x} - \mathbf{y}\|^2 \leq f(\mathbf{y}) \leq f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) + \frac{L}{2}\|\mathbf{x} - \mathbf{y}\|^2.$$

##### 4.7.3 ■ 梯度法的收敛性

有了下降引理，我们现在可以证明 $C^{1,1}$ 函数的梯度法的收敛性。当然，我们不能保证收敛到全局最优解，但我们可以证明收敛到稳定点，即梯度收敛到零。我们从以下结果开始，它展示了梯度法在每次迭代中的“充分下降”。更准确地说，我们证明在每次迭代中，函数值的减少量至少是梯度范数平方的一个常数倍。

**引理 4.23（充分下降引理）。** 假设 $f \in C_L^{1,1}(\mathbb{R}^n)$。那么对于任意 $\mathbf{x} \in \mathbb{R}^n$ 和 $t > 0$，
$$f(\mathbf{x}) - f(\mathbf{x} - t \nabla f(\mathbf{x})) \geq t \left(1 - \frac{Lt}{2}\right) \|\nabla f(\mathbf{x})\|^2. \quad (4.19)$$

*证明。* 根据下降引理，我们有
$$f(\mathbf{x} - t \nabla f(\mathbf{x})) \leq f(\mathbf{x}) - t \|\nabla f(\mathbf{x})\|^2 + \frac{Lt^2}{2} \|\nabla f(\mathbf{x})\|^2$$
$$= f(\mathbf{x}) - t \left(1 - \frac{Lt}{2}\right) \|\nabla f(\mathbf{x})\|^2.$$
通过简单的项重排即可得到结果。$\square$

我们的目标现在是证明在每种步长选择策略（常数步长、精确线搜索和回溯）中都存在充分下降性质。在常数步长设置中，我们假设 $t_k = \bar{t} \in (0, \frac{2}{L})$。在 (4.19) 中代入 $\mathbf{x} = \mathbf{x}_k$, $t = \bar{t}$ 得到不等式

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq \bar{t} \left(1 - \frac{L\bar{t}}{2}\right) \|\nabla f(\mathbf{x}_k)\|^2. \quad (4.20)$$

注意，梯度法每次迭代保证的下降量是

$$\tilde{t}\left(1-\frac{\tilde{t}L}{2}\right)\|\nabla f(\mathbf{x}_k)\|^2.$$

如果我们希望获得下降量的最大保证界，那么我们需要在 $(0, \frac{2}{L})$ 上最大化 $\tilde{t}\left(1-\frac{\tilde{t}L}{2}\right)$。这个最大值在 $\tilde{t} = \frac{1}{L}$ 处取得，因此一个流行的步长选择是 $\frac{1}{L}$。在这种情况下，我们有

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) = f(\mathbf{x}_k) - f\left(\mathbf{x}_k - \frac{1}{L}\nabla f(\mathbf{x}_k)\right) \geq \frac{1}{2L}\|\nabla f(\mathbf{x}_k)\|^2. \tag{4.21}$$

在精确线搜索设置中，算法的更新公式是

$$\mathbf{x}_{k+1} = \mathbf{x}_k - t_k \nabla f(\mathbf{x}_k),$$

其中 $t_k \in \text{argmin}_{t \geq 0} f(\mathbf{x}_k - t \nabla f(\mathbf{x}_k))$。根据 $t_k$ 的定义，我们知道

$$f(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k)) \leq f\left(\mathbf{x}_k - \frac{1}{L}\nabla f(\mathbf{x}_k)\right),$$

因此我们有

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq f(\mathbf{x}_k) - f\left(\mathbf{x}_k - \frac{1}{L}\nabla f(\mathbf{x}_k)\right) \geq \frac{1}{2L}\|\nabla f(\mathbf{x}_k)\|^2, \tag{4.22}$$

其中最后一个不等式在 (4.21) 中已证明。

在回溯设置中，我们寻找一个足够小的步长 $t_k$，使得

$$f(\mathbf{x}_k) - f(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k)) \geq \alpha t_k \|\nabla f(\mathbf{x}_k)\|^2, \tag{4.23}$$

其中 $\alpha \in (0, 1)$。我们希望找到 $t_k$ 的一个下界。有两种可能性：要么 $t_k = s$（步长的初始值），要么 $t_k$ 由回溯过程确定，这意味着特别是步长 $\tilde{t}_k = t_k / \beta$ 不被接受且不满足 (4.23)，即，

$$f(\mathbf{x}_k) - f\left(\mathbf{x}_k - \frac{t_k}{\beta}\nabla f(\mathbf{x}_k)\right) < \alpha \frac{t_k}{\beta}\|\nabla f(\mathbf{x}_k)\|^2. \tag{4.24}$$

在 (4.19) 中代入 $\mathbf{x} = \mathbf{x}_k, t = \frac{t_k}{\beta}$，我们得到

$$f(\mathbf{x}_k) - f\left(\mathbf{x}_k - \frac{t_k}{\beta}\nabla f(\mathbf{x}_k)\right) \geq \frac{t_k}{\beta}\left(1 - \frac{L t_k}{2\beta}\right)\|\nabla f(\mathbf{x}_k)\|^2,$$

结合 (4.24) 意味着

$$\frac{t_k}{\beta}\left(1 - \frac{L t_k}{2\beta}\right) < \alpha \frac{t_k}{\beta},$$

结合 (4.23) 意味着

$$f(\mathbf{x}_k) - f(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k)) \geq \alpha \min \left\{ s, \frac{2(1-\alpha)\beta}{L} \right\} \|\nabla f(\mathbf{x}_k)\|^2. \quad (4.25)$$

我们将上述讨论，或者更准确地说，三个不等式 (4.20)、(4.22) 和 (4.25)，总结在以下结果中。

**引理 4.24（梯度法的充分下降）。** 设 $f \in C_L^{1,1}(\mathbb{R}^n)$。设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由梯度法求解
$$\min_{\mathbf{x} \in \mathbb{R}^n} f(\mathbf{x})$$
生成的序列，使用以下步长策略之一：

- 常数步长 $\bar{t} \in (0, \frac{2}{L})$，
- 精确线搜索，
- 回溯过程，参数为 $s \in \mathbb{R}_{++}$, $\alpha \in (0, 1)$, 和 $\beta \in (0, 1)$。

那么
$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq M \|\nabla f(\mathbf{x}_k)\|^2, \quad (4.26)$$
其中
$$M = \begin{cases} \bar{t} \left(1 - \frac{\bar{t}L}{2}\right), & \text{常数步长}, \\ \frac{1}{2L}, & \text{精确线搜索}, \\ \alpha \min \left\{ s, \frac{2(1-\alpha)\beta}{L} \right\}, & \text{回溯}. \end{cases}$$

我们现在将证明梯度范数 $\|\nabla f(\mathbf{x}_k)\|$ 收敛到零。

**定理 4.25（梯度法的收敛性）。** 设 $f \in C_L^{1,1}(\mathbb{R}^n)$，并设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由梯度法求解
$$\min_{\mathbf{x} \in \mathbb{R}^n} f(\mathbf{x})$$
生成的序列，使用以下步长策略之一：

- 常数步长 $\bar{t} \in (0, \frac{2}{L})$，
- 精确线搜索，
- 回溯过程，参数为 $s \in \mathbb{R}_{++}$, $\alpha \in (0, 1)$, 和 $\beta \in (0, 1)$。

假设 $f$ 在 $\mathbb{R}^n$ 上有下界，即存在 $m \in \mathbb{R}$ 使得对于所有 $\mathbf{x} \in \mathbb{R}^n$ 有 $f(\mathbf{x}) > m$。那么我们有以下结论：
(a) 序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 是非增的。此外，对于任意 $k \geq 0$，除非 $\nabla f(\mathbf{x}_k) = 0$，否则 $f(\mathbf{x}_{k+1}) < f(\mathbf{x}_k)$。
(b) 当 $k \to \infty$ 时，$\nabla f(\mathbf{x}_k) \to 0$。

**证明。** (a) 由 (4.26) 可知

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq M \|\nabla f(\mathbf{x}_k)\|^2 \geq 0 \qquad (4.27)$$

其中 $M > 0$ 为某个常数，这表明序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 是非增的。此外，由 (4.27) 可知，等式 $f(\mathbf{x}_k) = f(\mathbf{x}_{k+1})$ 成立当且仅当 $\nabla f(\mathbf{x}_k) = 0$。

(b) 由于序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 非增且有下界，因此它收敛。特别地，当 $k \to \infty$ 时，$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \to 0$，结合 (4.27) 可知，当 $k \to \infty$ 时，$\|\nabla f(\mathbf{x}_k)\| \to 0$。$\square$

我们还可以得到梯度法收敛速度的估计，或者更准确地说，是生成序列梯度范数的收敛速度估计。这由以下结果给出。

**定理 4.26（梯度范数的收敛速度）。** *在定理 4.25 的设定下，令 $f^*$ 为收敛序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 的极限。则对于任意 $n = 0, 1, 2, \dots$*

$$\min_{k=0,1,\dots,n} \|\nabla f(\mathbf{x}_k)\| \leq \sqrt{\frac{f(\mathbf{x}_0) - f^*}{M(n+1)}},$$

其中

$$M = \begin{cases} \bar{t}\left(1 - \frac{\bar{t}L}{2}\right), & \text{常数步长}, \\ \frac{1}{2L}, & \text{精确线搜索}, \\ \alpha \min\left\{s, \frac{2\beta(1-\alpha)}{L}\right\}, & \text{回溯线搜索}. \end{cases}$$

**证明。** 将不等式 (4.26) 对 $k = 0, 1, \dots, n$ 求和，我们得到

$$f(\mathbf{x}_0) - f(\mathbf{x}_{n+1}) \geq M \sum_{k=0}^{n} \|\nabla f(\mathbf{x}_k)\|^2.$$

由于 $f(\mathbf{x}_{n+1}) \geq f^*$，因此我们可以得出结论

$$f(\mathbf{x}_0) - f^* \geq M \sum_{k=0}^{n} \|\nabla f(\mathbf{x}_k)\|^2.$$

最后，利用上述不等式以及对于每个 $k = 0, 1, \dots, n$ 显然有 $\|\nabla f(\mathbf{x}_k)\|^2 \geq \min_{k=0,1,\dots,n} \|\nabla f(\mathbf{x}_k)\|^2$ 这一事实，可得

$$f(\mathbf{x}_0) - f^* \geq M(n+1) \min_{k=0,1,\dots,n} \|\nabla f(\mathbf{x}_k)\|^2,$$

从而得到所需结果。$\square$

### 习题

4.1. 设 $f \in C_L^{1,1}(\mathbb{R}^n)$，且 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由常数步长 $t_k = \frac{1}{L}$ 的梯度法生成的序列。假设 $\mathbf{x}_k \to \mathbf{x}^*$。证明：如果对所有 $k \geq 0$ 都有 $\nabla f(\mathbf{x}_k) \neq 0$，那么 $\mathbf{x}^*$ *不是*局部极大值点。

4.2. (●) [10, 习题 1.3.3] 考虑最小化问题
$$\min\{\mathbf{x}^T \mathbf{Q} \mathbf{x} : \mathbf{x} \in \mathbb{R}^2\},$$
其中 $\mathbf{Q}$ 是一个正定的 $2 \times 2$ 矩阵。假设我们使用对角缩放矩阵
$$\mathbf{D} = \begin{pmatrix} Q_{11}^{-1} & 0 \\ 0 & Q_{22}^{-1} \end{pmatrix}.$$
证明上述缩放矩阵在以下意义上改善了 $\mathbf{Q}$ 的条件数：
$$\kappa(\mathbf{D}^{1/2} \mathbf{Q} \mathbf{D}^{1/2}) \leq \kappa(\mathbf{Q}).$$

4.3. (○) 考虑二次最小化问题
$$\min\{\mathbf{x}^T \mathbf{A} \mathbf{x} : \mathbf{x} \in \mathbb{R}^5\},$$
其中 $\mathbf{A}$ 是 $5 \times 5$ 的 Hilbert 矩阵，定义为
$$A_{i,j} = \frac{1}{i+j-1}, \quad i,j = 1,2,3,4,5.$$
该矩阵可以通过以下命令构造：

**MATLAB**
```matlab
A = hilb(5);
```

**Python**
```python
import scipy.linalg
A = scipy.linalg.hilbert(5)
```

使用 MATLAB 或 Python 运行以下方法，并比较当初始向量为 $\mathbf{x}_0 = (1,2,3,4,5)^T$ 时，每种方法达到满足 $\|\nabla f(\mathbf{x})\| \leq 10^{-4}$ 的解 $\mathbf{x}$ 所需的迭代次数：

(a) 使用回溯步长规则且参数为 $\alpha = 0.5, \beta = 0.5, s = 1$ 的梯度法；
(b) 使用回溯步长规则且参数为 $\alpha = 0.1, \beta = 0.5, s = 1$ 的梯度法；
(c) 使用精确线搜索的梯度法；
(d) 对角元素为 $D_{ii} = \frac{1}{A_{ii}}, i = 1,2,3,4,5$ 且使用精确线搜索的对角缩放梯度法；
(e) 对角元素为 $D_{ii} = \frac{1}{A_{ii}}, i = 1,2,3,4,5$ 且使用参数为 $\alpha = 0.5, \beta = 0.5, s = 1$ 的回溯线搜索的对角缩放梯度法。注意，此部分需要编写新代码。

4.4. 考虑 Fermat–Weber 问题
$$\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}) \equiv \sum_{i=1}^m \omega_i \|\mathbf{x} - \mathbf{a}_i\| \right\},$$
其中 $\omega_1, \dots, \omega_m > 0$ 且 $\mathbf{a}_1, \dots, \mathbf{a}_m \in \mathbb{R}^n$ 是 $m$ 个不同的点。令
$$p \in \operatorname{argmin}_{i=1,2,\dots,m} f(\mathbf{a}_i).$$
假设
$$\left\| \sum_{i \neq p} \omega_i \frac{\mathbf{a}_p - \mathbf{a}_i}{\|\mathbf{a}_p - \mathbf{a}_i\|} \right\| > \omega_p.$$

(i) 证明存在一个方向 $\mathbf{d} \in \mathbb{R}^n$ 使得 $f'(\mathbf{a}_p; \mathbf{d}) < 0$。
(ii) 证明存在 $\mathbf{x}_0 \in \mathbb{R}^n$ 满足 $f(\mathbf{x}_0) < \min\{f(\mathbf{a}_1), f(\mathbf{a}_2), \dots, f(\mathbf{a}_p)\}$。解释如何计算这样的向量。

4.5. 在“源定位问题”中，给定 $m$ 个传感器位置 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m \in \mathbb{R}^n$ 以及传感器与位于 $\mathbf{x} \in \mathbb{R}^n$ 的未知“源”之间的近似距离：
$$d_i \approx \|\mathbf{x} - \mathbf{a}_i\|.$$
该问题是在给定位置 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$ 和近似距离 $d_1, d_2, \dots, d_m$ 的情况下，估计 $\mathbf{x}$。一个自然的优化问题表述是考虑 NLS 问题
$$(\text{SL}) \quad \min_{\mathbf{x}} \left\{ f(\mathbf{x}) \equiv \sum_{i=1}^m (\|\mathbf{x} - \mathbf{a}_i\| - d_i)^2 \right\}.$$
我们将传感器集合记为 $\mathscr{A} \equiv \{\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m\}$。

(i) 证明最优性条件 $\nabla f(\mathbf{x}) = 0$（$\mathbf{x} \notin \mathscr{A}$）等价于
$$\mathbf{x} = \frac{1}{m} \left\{ \sum_{i=1}^m \mathbf{a}_i + \sum_{i=1}^m d_i \frac{\mathbf{x} - \mathbf{a}_i}{\|\mathbf{x} - \mathbf{a}_i\|} \right\}.$$
(ii) (o) 证明相应的不动点方法
$$\mathbf{x}_{k+1} = \frac{1}{m} \left\{ \sum_{i=1}^m \mathbf{a}_i + \sum_{i=1}^m d_i \frac{\mathbf{x}_k - \mathbf{a}_i}{\|\mathbf{x}_k - \mathbf{a}_i\|} \right\}$$
是一种梯度法，假设对所有 $k \ge 0$ 都有 $\mathbf{x}_k \notin \mathscr{A}$。步长是多少？

4.6. 源定位问题的另一种表述是最小化以下目标函数：
$$(\text{SL2}) \quad \min_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}) \equiv \sum_{i=1}^m (\|\mathbf{x} - \mathbf{a}_i\|^2 - d_i^2)^2 \right\}.$$
这当然是一个 NLS 问题，因此可以使用 Gauss–Newton 方法来求解。我们将假设 $n = 2$。

(i) 证明只要所有点 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$ 不共线，该方法就是良定义的，这意味着每次迭代求解的线性最小二乘问题都有唯一解。
(ii) (o) 编写一个 MATLAB/Python 函数，实现应用于问题 (SL2) 的阻尼 Gauss–Newton 方法，采用回溯线搜索策略，参数为 $s = 1, \alpha = \beta = 0.5, \epsilon = 10^{-4}$。在二维问题（$n = 2$）上运行该函数，使用 5 个锚点（$m = 5$）和由以下命令生成的数据：

```matlab
A=[3, 1, 4, 1, 5; 9, 2, 6, 5, 3];
x=[2; 10];
eps=sin(10*[1:5].^3)';
dreal=sqrt(sum((A-x*ones(1, 5)).^2))';
d=dreal+0.1*eps;
```

```python
import numpy as np
import numpy.linalg as la
A = np.array([[3, 1, 4, 1, 5], [9, 2, 6, 5, 3]]);
x = np.array([2, 10])
w = np.arange(1, 6)
eps = np.sin(10 * w**3);
dreal = np.sqrt(np.sum((np.tile(x, (5, 1)) - A.T)**2, axis=1))
d = dreal + 0.1 * eps
```

$2\times5$ 矩阵 $\mathbf{A}$ 的列是五个传感器的位置，$\mathbf{x}$ 是源的“真实”位置，$\mathbf{d}$ 是源与传感器之间被干扰的测量距离向量。将你的结果（例如，迭代次数）与使用参数 $s = 1, \alpha = \beta = 0.5, \varepsilon = 10^{-4}$ 的回溯梯度法进行比较。两种方法都从初始向量 $(1000.0, -500.0)^T$ 开始。得到的解是什么？

4.7. ($\bullet$) 设 $f(\mathbf{x}) = \mathbf{x}^T\mathbf{A}\mathbf{x} + 2\mathbf{b}^T\mathbf{x} + c$，其中 $\mathbf{A}$ 是对称的 $n \times n$ 矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。证明 $\nabla f$ 的最小 Lipschitz 常数是 $2\|\mathbf{A}\|$。

4.8. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 定义为 $f(\mathbf{x}) = \sqrt{1 + \|\mathbf{x}\|^2}$。证明 $f \in C_{L}^{1,1}$。

4.9. 设 $f \in C_{L}^{1,1}(\mathbb{R}^m)$，且 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m$。证明由 $g(\mathbf{x}) = f(\mathbf{A}\mathbf{x} + \mathbf{b})$ 定义的函数 $g : \mathbb{R}^n \to \mathbb{R}$ 满足 $g \in C_{\hat{L}}^{1,1}(\mathbb{R}^n)$，其中 $\hat{L} = \|\mathbf{A}\|^2 L$。

4.10. 给出一个函数 $f \in C_{L}^{1,1}(\mathbb{R})$ 和一个起始点 $x_0 \in \mathbb{R}$ 的例子，使得问题 $\min_x f(x)$ 有最优解，但使用常数步长 $t = \frac{2}{L}$ 的梯度法发散。

4.11. ($\bullet$) 假设 $f \in C_{L}^{1,1}(\mathbb{R}^n)$，并且对于任意 $\mathbf{x} \in \mathbb{R}^n$ 都有 $\nabla^2 f(\mathbf{x}) \succeq 0$。假设问题 $\min_{\mathbf{x} \in \mathbb{R}^n} f(\mathbf{x})$ 的最优值为 $f^*$。令 $\{\mathbf{x}_k\}_{k \ge 0}$ 是由常数步长 $\frac{1}{L}$ 的梯度法生成的序列。证明：如果 $\{\mathbf{x}_k\}_{k \ge 0}$ 有界，那么当 $k \to \infty$ 时，$f(\mathbf{x}_k) \to f^*$。

4.12. ($\bullet$) 考虑问题
$$\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}) \equiv \sum_{i=1}^m \sqrt{(\mathbf{a}_i^T \mathbf{x} - b_i)^2 + \eta^2} \right\},$$
其中 $\mathbf{a}_i \in \mathbb{R}^n, b_i \in \mathbb{R}, i = 1, 2, \ldots, m$，且 $\eta > 0$。

(i) 用矩阵 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 和向量 $\mathbf{b} \in \mathbb{R}^m$ 表示 $f$ 在点 $\mathbf{x} \in \mathbb{R}^n$ 处的梯度和 Hessian 矩阵，其中
$$\mathbf{A} = \begin{pmatrix} \mathbf{a}_1^T \\ \mathbf{a}_2^T \\ \vdots \\ \mathbf{a}_m^T \end{pmatrix}, \mathbf{b} = \begin{pmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{pmatrix}.$$
(ii) 证明对于所有 $\mathbf{x} \in \mathbb{R}^n$，$\nabla^2 f(\mathbf{x}) \succeq 0$。
(iii) 证明如果 $\mathbf{A}$ 具有满列秩，那么 $f$ 存在唯一的全局最小化点。
(iv) 证明 $f \in C_{L}^{1,1}$，其中 $L = \frac{\eta}{\|\mathbf{A}\|^2}$。

#### 4.13. (o) 考虑问题
$$\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}) \equiv f_1(\mathbf{x})^2 + f_2(\mathbf{x})^2 + f_3(\mathbf{x})^2 + f_4(\mathbf{x})^2 \right\},$$
其中
$$f_1(\mathbf{x}) = x_1^2 - x_2, f_2(\mathbf{x}) = x_1^2 + x_2, f_3(\mathbf{x}) = x_2^2 - x_1, f_4(\mathbf{x}) = x_2^2 + x_1.$$
(i) 证明 $\mathbf{x} = \mathbf{0}$ 是 $f$ 的一个严格全局极小点。
(ii) 从向量 $(1, 2)^T$ 开始，执行一步高斯-牛顿法。明确写出所得向量及其函数值。
(iii) 从向量 $(1, 2)^T$ 开始，步长为 0.01，执行一步梯度法。明确写出所得向量及其函数值。

(v) 写出使用常数步长 $\frac{1}{L}$ 寻找 $f$ 极小点的梯度法的一般更新步骤。解释为什么该方法生成的序列的任何聚点都是 $f$ 的全局极小点。

### 精选问题的完整解答与最终答案

#### 4.2.
我们首先注意到，对于任何具有特征值 $\lambda_1 \ge \lambda_2$ 的 $2 \times 2$ 正定矩阵 $\mathbf{A}$，有
$$v(\mathbf{A}) \equiv \frac{\mathrm{Tr}(\mathbf{A})^2}{\det(\mathbf{A})} = \frac{(\lambda_1 + \lambda_2)^2}{\lambda_1 \lambda_2} = 2 + \frac{\lambda_1}{\lambda_2} + \frac{\lambda_2}{\lambda_1} = 2 + x(\mathbf{A}) + \frac{1}{x(\mathbf{A})}.$$
由于对于任何 $\mathbf{A}$，$x(\mathbf{A}) \ge 1$，并且函数 $f(x) = 2 + x + \frac{1}{x}$ 在 $[1, \infty)$ 上单调递增，因此对于任意两个 $2 \times 2$ 正定矩阵 $\mathbf{A}_1, \mathbf{A}_2$，有
$$v(\mathbf{A}_1) \ge v(\mathbf{A}_2) \Leftrightarrow x(\mathbf{A}_1) \ge x(\mathbf{A}_2).$$
因此，只需证明 $v(\mathbf{D}^{1/2} \mathbf{Q} \mathbf{D}^{1/2}) \le v(\mathbf{Q})$。显然，
$$v(\mathbf{Q}) = \frac{\mathrm{Tr}(\mathbf{Q})^2}{\det(\mathbf{Q})} = \frac{(Q_{11} + Q_{22})^2}{Q_{11} Q_{22} - Q_{12}^2}.$$
由于
$$\mathbf{D}^{1/2} \mathbf{Q} \mathbf{D}^{1/2} = \begin{pmatrix} 1 & \frac{Q_{12}}{\sqrt{Q_{11} Q_{22}}} \\ \frac{Q_{12}}{\sqrt{Q_{11} Q_{22}}} & 1 \end{pmatrix},$$
我们有 $v(\mathbf{D}^{1/2} \mathbf{Q} \mathbf{D}^{1/2}) = \frac{4}{1 - \frac{Q_{12}^2}{Q_{11} Q_{22}}} = \frac{4 Q_{11} Q_{22}}{Q_{11} Q_{22} - Q_{12}^2}$。剩下的就是证明
$$(*) \quad \frac{4 Q_{11} Q_{22}}{Q_{11} Q_{22} - Q_{12}^2} \le \frac{(Q_{11} + Q_{22})^2}{Q_{11} Q_{22} - Q_{12}^2}.$$
由 $\mathbf{Q}$ 的正定性，$Q_{11} Q_{22} - Q_{12}^2 = \det(\mathbf{Q}) > 0$，因此不等式 $(*)$ 等价于有效的不等式 $4 Q_{11} Q_{22} \le (Q_{11} + Q_{22})^2$。

#### 4.3.
(a) 3301. (b) 3732. (c) 1271. (d) 235. (e) 103.

#### 4.5.
(ii) 步长为 $\frac{1}{2m}$。

#### 4.6.
(ii) 代码得到的解为 $(1.9072, 9.9205)^T$。

#### 4.7.
我们已经在第 4.7.1 节中证明了 $2\|\mathbf{A}\|$ 是 $f$ 的一个 Lipschitz 常数。我们将证明它是最小的可能 Lipschitz 常数。设 $L$ 是 $\nabla f$ 的一个 Lipschitz 常数。我们将证明 $L \geq 2\|\mathbf{A}\|$。设 $\mathbf{x}$ 是 $\mathbf{A}^T\mathbf{A}$ 对应于最大特征值 $\lambda_{\max}(\mathbf{A}^T\mathbf{A}) = \|\mathbf{A}\|^2$ 的一个归一化特征向量。则

$$L^2 = L^2\|\mathbf{x}\|^2 \geq \|\nabla f(\mathbf{x}) - \nabla f(\mathbf{0})\|^2 = \|2\mathbf{A}\mathbf{x}\|^2 = 4\mathbf{x}^T\mathbf{A}^T\mathbf{A}\mathbf{x} = 4\|\mathbf{A}\|^2\|\mathbf{x}\|^2 = 4\|\mathbf{A}\|^2.$$

因此，$L \geq 2\|\mathbf{A}\|$，符合要求。

#### 4.11.
由于 $\nabla^2 f(\mathbf{x}) \succeq 0$，根据定理 2.38，$\nabla f(\mathbf{x}^*) = 0$ 当且仅当 $\mathbf{x}^*$ 是 $f$ 的全局极小点。现在，根据引理 4.23，取 $t = \frac{1}{L}, \mathbf{x} = \mathbf{x}_k$，我们有

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq \frac{1}{2L}\|\nabla f(\mathbf{x}_k)\|^2. \tag{4.28}$$

因此，序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 是非增的，并且它下方有界于 $f^*$。因此，它收敛到某个值 $\tilde{f}$。于是，再次使用 (4.28)，我们得到当 $k \to \infty$ 时 $\nabla f(\mathbf{x}_k) \to 0$。由于 $\{\mathbf{x}_k\}_{k \geq 0}$ 是有界的，因此存在一个收敛到点 $\mathbf{x}^*$ 的子序列 $\{\mathbf{x}_{k_n}\}_{n \geq 0}$。由 $\nabla f$ 的连续性以及 $\nabla f(\mathbf{x}_k) \to 0$ 的事实，可得 $\nabla f(\mathbf{x}^*) = 0$，因此 $\mathbf{x}^*$ 是该极小化问题的一个最优解。最后，由于 $f(\mathbf{x}_k) \to \tilde{f}$，并且 $f$ 是连续的，因此 $\tilde{f} = f(\mathbf{x}^*) = f^*$，证明了所需的结果。

#### 4.12
(i) 注意到

$$f(\mathbf{x}) = g(\mathbf{A}\mathbf{x} - \mathbf{b}),$$

其中 $g : \mathbb{R}^m \to \mathbb{R}$ 由 $g(\mathbf{y}) = \sum_{i=1}^m \sqrt{y_i^2 + \eta^2}$ 给出。则

$$\nabla f(\mathbf{x}) = \mathbf{A}^T \nabla g(\mathbf{A}\mathbf{x} - \mathbf{b}), \quad \nabla^2 f(\mathbf{x}) = \mathbf{A}^T \nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{A},$$

其中 $\nabla g$ 和 $\nabla^2 g$ 计算如下：

$$\nabla g(\mathbf{y}) = \left( \frac{y_i}{\sqrt{y_i^2 + \eta^2}} \right)_{i=1}^m, \quad \nabla^2 g(\mathbf{y}) = \text{diag} \left( \left( \frac{\eta^2}{(y_i^2 + \eta^2)^{3/2}} \right)_{i=1}^m \right). \tag{4.29}$$

(ii) 由于 $\nabla^2 g(\mathbf{y})$ 是一个对角元素为正的对角矩阵，因此对于任何 $\mathbf{y} \in \mathbb{R}^m$，有 $\nabla^2 g(\mathbf{y}) \succ 0$。于是，对于所有 $\mathbf{v} \in \mathbb{R}^n$，

$$\mathbf{v}^T \nabla^2 f(\mathbf{x})\mathbf{v} = \mathbf{v}^T \mathbf{A}^T \nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{A}\mathbf{v} \overset{\mathbf{w} \equiv \mathbf{A}\mathbf{v}}{=} \mathbf{w}^T \nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{w} \overset{\nabla^2 g \succ 0}{\geq} 0,$$

证明了 $\nabla^2 f(\mathbf{x})$ 的半正定性。

(iii) 首先，我们将证明极小点的存在性。回顾对于任何 $\mathbf{z} \in \mathbb{R}^m$，有 $\|\mathbf{z}\|_1 \geq \|\mathbf{z}\|_2$。因此，对于任何 $\mathbf{y} \in \mathbb{R}^m$，

$$g(\mathbf{y}) = \sum_{i=1}^m \sqrt{y_i^2 + \eta^2} \geq \sqrt{\sum_{i=1}^m (y_i^2 + \eta^2)} = \sqrt{\|\mathbf{y}\|_2^2 + m\eta^2}.$$

因此，对于任何 $\mathbf{x} \in \mathbb{R}^n$，

$$f(\mathbf{x}) = g(\mathbf{A}\mathbf{x} - \mathbf{b}) \geq \sqrt{\|\mathbf{A}\mathbf{x} - \mathbf{b}\|_2^2 + m\eta^2} = \sqrt{\mathbf{x}^T\mathbf{A}^T\mathbf{A}\mathbf{x} - 2\mathbf{b}^T\mathbf{A}\mathbf{x} + \|\mathbf{b}\|_2^2 + m\eta^2}. \tag{4.30}$$

最后，由于 $\mathbf{A}$ 具有满列秩，因此 $\mathbf{A}^T\mathbf{A}$ 是正定的，从而根据引理 2.42，(4.30) 中平方根内的二次函数是强制的。因此，$f$ 是强制的，从而拥有一个全局极小点。为了证明唯一性，我们注意到由于 $\mathbf{A}$ 具有满列秩以及 $\nabla^2 g$ 的正定性，可得 $\nabla^2 f(\mathbf{x}) = \mathbf{A}^T \nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{A} \succ 0$，因此根据练习 2.24，存在唯一的全局极小点。

(iv) 注意到对于任何 $\alpha \in \mathbb{R}$，有 $\frac{\eta^2}{(\alpha^2+\eta^2)^{3/2}} \le \frac{\eta^2}{\eta^3} = \frac{1}{\eta}$，因此，根据 (4.29) 中给出的 $\nabla^2 g(y)$ 的公式，对于任何 $y \in \mathbb{R}^m$，有 $\lambda_{\max}(\nabla^2 g(y)) \le \frac{1}{\eta}$。回顾 $\nabla^2 g(y) \succeq 0$，我们得出结论 $\|\nabla^2 g(y)\| = \lambda_{\max}(\nabla^2 g(y)) \le \frac{1}{\eta}$。因此，

$$\|\nabla^2 f(\mathbf{x})\| = \|\mathbf{A}^T \nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{A}\| \le \|\mathbf{A}\|^2 \|\nabla^2 g(\mathbf{A}\mathbf{x} - \mathbf{b})\| \le \frac{\|\mathbf{A}\|^2}{\eta}.$$

最后，根据定理 4.20 得出结果。

(v) 该方法的一般更新步骤为

$$\mathbf{x}_{k+1} = \mathbf{x}_k - \frac{\eta}{\|\mathbf{A}\|^2} \mathbf{A}^T \nabla g(\mathbf{A}\mathbf{x}_k - \mathbf{b}).$$

假设 $\mathbf{x}^*$ 是上述更新步骤生成的序列的一个聚点。则存在一个收敛到 $\mathbf{x}^*$ 的子序列 $\{\mathbf{x}_{k_n}\}_{n \ge 1}$。根据定理 4.25，当 $n \to \infty$ 时 $\nabla f(\mathbf{x}_{k_n}) \to 0$，结合 $\nabla f$ 的连续性以及当 $n \to \infty$ 时 $\mathbf{x}_{k_n} \to \mathbf{x}^*$ 的事实，意味着 $\nabla f(\mathbf{x}^*) = 0$。利用 (ii) 部分，我们得出结论 $\mathbf{x}^*$ 是 $f$ 的一个全局极小点（定理 2.38）。

#### 4.13.
(ii) $(0.4, 0.9412)^T$，函数值为 3.7122。 (iii) $(0.88, 1.28)^T$，函数值为 11.3937。

## 第5章
牛顿法

### 5.1 纯牛顿法

在上一章中，我们考虑了无约束最小化问题

$$\min \{f(\mathbf{x}) : \mathbf{x} \in \mathbb{R}^n\},$$

其中我们假设 $f$ 是连续可微的。我们研究了仅使用一阶信息（即函数值和梯度信息）的梯度法。在本章中，我们假设 $f$ 是二次连续可微的，并将介绍一种*二阶*方法，即除了使用函数值和梯度信息外，还使用海森矩阵的求值。我们将重点讨论牛顿法。牛顿法的主要思想如下：给定一个迭代点 $\mathbf{x}_k$，下一个迭代点 $\mathbf{x}_{k+1}$ 被选为函数在 $\mathbf{x}_k$ 附近二次近似的最小值点：

$$\mathbf{x}_{k+1} = \operatorname{argmin}_{\mathbf{x} \in \mathbb{R}^n} \left\{ f(\mathbf{x}_k) + \nabla f(\mathbf{x}_k)^T(\mathbf{x} - \mathbf{x}_k) + \frac{1}{2}(\mathbf{x} - \mathbf{x}_k)^T \nabla^2 f(\mathbf{x}_k)(\mathbf{x} - \mathbf{x}_k) \right\}. \tag{5.1}$$

除非我们进一步假设 $\nabla^2 f(\mathbf{x}_k)$ 是正定的，否则上述更新公式定义不明确。在这种情况下，最小化问题 (5.1) 的唯一最小值点就是唯一的驻点：

$$\nabla f(\mathbf{x}_k) + \nabla^2 f(\mathbf{x}_k)(\mathbf{x}_{k+1} - \mathbf{x}_k) = 0,$$

这等价于

$$\mathbf{x}_{k+1} = \mathbf{x}_k - (\nabla^2 f(\mathbf{x}_k))^{-1} \nabla f(\mathbf{x}_k). \tag{5.2}$$

向量 $-(\nabla^2 f(\mathbf{x}_k))^{-1} \nabla f(\mathbf{x}_k)$ 被称为*牛顿方向*，由更新公式 (5.2) 诱导的算法被称为*纯牛顿法*。注意，当对于任意 $k$，$\nabla^2 f(\mathbf{x}_k)$ 都是正定时，纯牛顿法本质上是一种缩放梯度法，并且牛顿方向是下降方向。

#### 纯牛顿法

输入：$\varepsilon > 0$-容差参数。

初始化：任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。

一般步骤：对于任意 $k = 0, 1, 2, \dots$，执行以下步骤：

- (a) 计算牛顿方向 $\mathbf{d}_k$，它是线性方程组 $\nabla^2 f(\mathbf{x}_k)\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$ 的解。
- (b) 令 $\mathbf{x}_{k+1} = \mathbf{x}_k + \mathbf{d}_k$。
- (c) 如果 $\|\nabla f(\mathbf{x}_{k+1})\| \le \varepsilon$，则停止，输出 $\mathbf{x}_{k+1}$。

至少，牛顿法要求对于每个 $\mathbf{x} \in \mathbb{R}^n$，$\nabla^2 f(\mathbf{x})$ 都是正定的，这尤其意味着存在唯一的最优解 $\mathbf{x}^*$。然而，这并不足以保证收敛，如下例所示。

**例 5.1.** 考虑定义在实数轴上的函数 $f(x) = \sqrt{1 + x^2}$。$f$ 在 $\mathbb{R}$ 上的最小值点当然是 $x = 0$。$f$ 的一阶和二阶导数分别为

$$f'(x) = \frac{x}{\sqrt{1 + x^2}}, \quad f''(x) = \frac{1}{(1 + x^2)^{3/2}}.$$

因此，（纯）牛顿法的形式为

$$x_{k+1} = x_k - \frac{f'(x_k)}{f''(x_k)} = x_k - x_k(1 + x_k^2) = -x_k^3.$$

因此我们看到，当 $|x_0| \ge 1$ 时，该方法发散；而当 $|x_0| < 1$ 时，该方法非常快速地收敛到正确的解 $x^* = 0$。

尽管为了保证方法的收敛性需要做出很多假设，但牛顿法确实有一个非常吸引人的特点：在某些假设下，可以证明其具有局部*二次*收敛速率，这意味着在最优解附近，误差 $e_k = \|\mathbf{x}_k - \mathbf{x}^*\|$（其中 $\mathbf{x}^*$ 是唯一最优解）满足不等式 $e_{k+1} \le M e_k^2$，其中 $M > 0$ 是某个正数。这个性质本质上意味着每次迭代时，精确位数会翻倍。

**定理 5.2（牛顿法的二次局部收敛性）。** *设 $f$ 是定义在 $\mathbb{R}^n$ 上的二次连续可微函数。假设*
- *存在 $m > 0$，使得对于任意 $\mathbf{x} \in \mathbb{R}^n$，$\nabla^2 f(\mathbf{x}) \succeq m\mathbf{I}$，*
- *存在 $L > 0$，使得对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，$\|\nabla^2 f(\mathbf{x}) - \nabla^2 f(\mathbf{y})\| \le L\|\mathbf{x} - \mathbf{y}\|$。*

*设 $\{\mathbf{x}_k\}_{k \ge 0}$ 是由牛顿法生成的序列，并设 $\mathbf{x}^*$ 是 $f$ 在 $\mathbb{R}^n$ 上的唯一最小值点。那么对于任意 $k = 0, 1, \dots$，不等式*

$$\|\mathbf{x}_{k+1} - \mathbf{x}^*\| \le \frac{L}{2m} \|\mathbf{x}_k - \mathbf{x}^*\|^2 \tag{5.3}$$

*成立。此外，如果 $\|\mathbf{x}_0 - \mathbf{x}^*\| \le \frac{m}{L}$，那么*

$$\|\mathbf{x}_k - \mathbf{x}^*\| \le \frac{2m}{L} \left(\frac{1}{2}\right)^{2^k}, \quad k = 0, 1, 2, \dots. \tag{5.4}$$

证明。设 $k$ 是一个非负整数。那么

$$\begin{aligned} \mathbf{x}_{k+1} - \mathbf{x}^* &= \mathbf{x}_k - (\nabla^2 f(\mathbf{x}_k))^{-1} \nabla f(\mathbf{x}_k) - \mathbf{x}^* \\ &\stackrel{\nabla f(\mathbf{x}^*)=0}{=} \mathbf{x}_k - \mathbf{x}^* + (\nabla^2 f(\mathbf{x}_k))^{-1} (\nabla f(\mathbf{x}^*) - \nabla f(\mathbf{x}_k)) \\ &= \mathbf{x}_k - \mathbf{x}^* + (\nabla^2 f(\mathbf{x}_k))^{-1} \int_0^1 [\nabla^2 f(\mathbf{x}_k + t(\mathbf{x}^* - \mathbf{x}_k))](\mathbf{x}^* - \mathbf{x}_k) dt \\ &= (\nabla^2 f(\mathbf{x}_k))^{-1} \int_0^1 [\nabla^2 f(\mathbf{x}_k + t(\mathbf{x}^* - \mathbf{x}_k)) - \nabla^2 f(\mathbf{x}_k)](\mathbf{x}^* - \mathbf{x}_k) dt. \end{aligned}$$

由于 $\nabla^2 f(\mathbf{x}_k) \succeq m\mathbf{I}$，因此 $\|(\nabla^2 f(\mathbf{x}_k))^{-1}\| \le \frac{1}{m}$。所以，

$$\begin{aligned} \|\mathbf{x}_{k+1} - \mathbf{x}^*\| &\le \|(\nabla^2 f(\mathbf{x}_k))^{-1}\| \left\| \int_0^1 [\nabla^2 f(\mathbf{x}_k + t(\mathbf{x}^* - \mathbf{x}_k)) - \nabla^2 f(\mathbf{x}_k)](\mathbf{x}^* - \mathbf{x}_k) dt \right\| \\ &\le \|(\nabla^2 f(\mathbf{x}_k))^{-1}\| \int_0^1 \left\| [\nabla^2 f(\mathbf{x}_k + t(\mathbf{x}^* - \mathbf{x}_k)) - \nabla^2 f(\mathbf{x}_k)](\mathbf{x}^* - \mathbf{x}_k) \right\| dt \\ &\le \|(\nabla^2 f(\mathbf{x}_k))^{-1}\| \int_0^1 \|\nabla^2 f(\mathbf{x}_k + t(\mathbf{x}^* - \mathbf{x}_k)) - \nabla^2 f(\mathbf{x}_k)\| \cdot \|\mathbf{x}^* - \mathbf{x}_k\| dt \\ &\le \frac{L}{m} \int_0^1 t \|\mathbf{x}_k - \mathbf{x}^*\|^2 dt = \frac{L}{2m} \|\mathbf{x}_k - \mathbf{x}^*\|^2. \end{aligned}$$

我们将通过对 $k$ 进行归纳来证明不等式 (5.4)。注意对于 $k=0$，我们假设了

$$\|\mathbf{x}_0 - \mathbf{x}^*\| \le \frac{m}{L},$$

因此特别地

$$\|\mathbf{x}_0 - \mathbf{x}^*\| \le \frac{2m}{L} \left(\frac{1}{2}\right)^{2^0},$$

这建立了归纳的基础。假设 (5.4) 对某个整数 $k$ 成立，即 $\|\mathbf{x}_k - \mathbf{x}^*\| \le \frac{2m}{L} \left(\frac{1}{2}\right)^{2^k}$；我们将证明它对 $k+1$ 也成立。事实上，由 (5.3) 我们有

$$\|\mathbf{x}_{k+1} - \mathbf{x}^*\| \le \frac{L}{2m} \|\mathbf{x}_k - \mathbf{x}^*\|^2 \le \frac{L}{2m} \left( \frac{2m}{L} \left(\frac{1}{2}\right)^{2^k} \right)^2 = \frac{2m}{L} \left(\frac{1}{2}\right)^{2^{k+1}},$$

从而证明了所需的结果。$\square$

以下是牛顿法在 MATLAB 和 Python 中的非常朴素的实现。

```matlab
function x=pure_newton(f,g,h,x0,epsilon)
% Pure Newton's method
%
% INPUT
% ==============
% f .......... objective function
% g .......... gradient of the objective function
% h .......... Hessian of the objective function
% x0 ......... initial point
% epsilon ..... tolerance parameter
% OUTPUT
% ==============
% x - solution obtained by Newton's method (up to some tolerance)

x=x0;
gval=g(x);
hval=h(x);
iter=0;
while ((norm(gval)>epsilon)&&(iter<10000))
    iter=iter+1;
    x=x-hval\gval;
    fprintf('iter= %2d f(x)=%10.10f\n',iter,f(x))
    gval=g(x);
    hval=h(x);
end
if (iter==10000)
    fprintf('did not converge')
end
```

```python
import numpy as np
import numpy.linalg as la

def pure_newton(f, g, h, x0, epsilon):
    x = x0
    gval = g(x)
    hval = h(x)
    iter = 0
    while la.norm(gval) > epsilon and iter < 10000:
        iter = iter + 1
        x = x - la.solve(hval, gval)
        fun_val = f(x)
        gval = g(x)
        hval = h(x)
        print('iter = {0:3d}'.format(iter),
              'f(x) = {0:2.6f}'.format(fun_val))
    if (iter==10000):
        print('did not converge')
    return x
```

请注意，上述实现没有检查海森矩阵的正定性，它本质上隐含地假设了这一性质成立。如前所述，牛顿法需要相当多的假设来保证收敛，因此所描述的实现包含了一个发散判据（10000次迭代）。

**例 5.3.** 考虑最小化问题

$$\min_{x,y} 100x^4 + 0.01y^4,$$

其最优解显然是 $(x,y) = (0,0)$。这是一个相当病态缩放的问题，事实上，使用初始向量 $\mathbf{x}_0 = (1,1)^T$ 和参数 $(s, \alpha, \beta, \epsilon) = (1, 0.5, 0.5, 10^{-6})$ 的梯度法在巨大的 14612 次迭代后才收敛：

```matlab
f=@(x)100*x(1)^4+0.01*x(2)^4;
g=@(x)[400*x(1)^3;0.04*x(2)^3];
[x,fun_val]=gradient_method_backtracking(f,g,[1;1],1,0.5,0.5,1e-6)
```

## 5.1. 纯牛顿法

```python
import numpy as np
import numpy.linalg as la
f = lambda x : 100 * x[0]**4 + 0.01 * x[1]**4
g = lambda x : np.array([400 * x[0]**3, 0.04 * x[1]**3])
x0 = np.array([1.0, 1.0])
epsilon = 1e-6
x, fun_val = gradient_method_backtracking(f, g, x0, 1, 0.5, 0.5, epsilon)
```

```
Output
iter_number = 1 norm_grad = 90.513620 fun_val = 13.799181
iter_number = 2 norm_grad = 32.381098 fun_val = 3.511932
iter_number = 3 norm_grad = 11.472585 fun_val = 0.887929
:
:
iter_number = 14611 norm_grad = 0.000001 fun_val = 0.000000
iter_number = 14612 norm_grad = 0.000001 fun_val = 0.000000
```

调用纯牛顿法，我们仅在17次迭代后就获得了收敛：

```matlab
h=@(x) [1200*x(1)^2,0;0,0.12*x(2)^2];
pure_newton(f,g,h,[1;1],1e-6)
```

```python
h = lambda x : np.diag([1200 * x[0]**2, 0.12 * x[1]**2])
x = pure_newton(f, g, h, x0, epsilon)
```

```
Output
iter= 1 f(x)=19.7550617284
iter= 2 f(x)=3.9022344155
iter= 3 f(x)=0.7708117364
:
:
iter= 15 f(x)=0.0000000027
iter= 16 f(x)=0.0000000005
iter= 17 f(x)=0.0000000001
```

请注意，定理5.2中描述的牛顿法收敛所需的基本假设并不满足。海森矩阵总是半正定的，但它并非总是正定的，并且不满足利普希茨性质。

上一个例子表明，即使定理5.2的基本假设不满足，牛顿法仍然收敛。然而，一般来说，在没有这些非常严格的假设的情况下，收敛性是无法保证的。

例5.4. 考虑最小化问题

$$\min_{x_1,x_2} \sqrt{x_1^2+1} + \sqrt{x_2^2+1},$$

其最优解为 $\mathbf{x}=0$。该函数的海森矩阵为

$$\nabla^2 f(\mathbf{x}) = \begin{pmatrix} \frac{1}{(x_1^2+1)^{3/2}} & 0 \\ 0 & \frac{1}{(x_2^2+1)^{3/2}} \end{pmatrix} > 0.$$

请注意，尽管海森矩阵是正定的，但不存在 $m > 0$ 使得 $\nabla^2 f(x) \succeq mI$。这种对基本假设的违反在实践中是可见的。事实上，如果我们使用初始向量 $x_0 = (1 - 10^{-8}, 1 - 10^{-8})^T$ 和容差参数 $\epsilon = 10^{-8}$ 的牛顿法，我们将在20次迭代后获得收敛：

```matlab
f=@(x) sqrt(1+x(1)^2)+sqrt(1+x(2)^2);
g=@(x) [x(1)/sqrt(x(1)^2+1);x(2)/sqrt(x(2)^2+1)];
h=@(x) diag([1/(x(1)^2+1)^1.5,1/(x(2)^2+1)^1.5]);
pure_newton(f,g,h,[1-1e-8;1-1e-8],1e-8)
```

```python
import numpy as np
import numpy.linalg as la
f = lambda x : np.sqrt(1 + x[0]**2) + np.sqrt(1 + x[1]**2)
g = lambda x : np.array([x[0] / np.sqrt(1 + x[0]**2),
                        x[1] / np.sqrt(1 + x[1]**2)])
h = lambda x: np.diag([1.0 / (1 + x[0]**2)**1.5,
                       1.0 / (1 + x[1]**2)**1.5])
x0 = np.array([1-1e-8, 1-1e-8])
epsilon = 1e-8
x = pure_newton(f, g, h, x0, epsilon)
```

```
Output
iter=  1 f(x)=2.8284270823
iter=  2 f(x)=2.8284269975
      :
      :
iter=  9 f(x)=2.8281488062
iter= 10 f(x)=2.8275924155
iter= 11 f(x)=2.8259252140
iter= 12 f(x)=2.8209413083
iter= 13 f(x)=2.8061479307
iter= 14 f(x)=2.7631673918
iter= 15 f(x)=2.6461505117
iter= 16 f(x)=2.3855958179
iter= 17 f(x)=2.0741859945
iter= 18 f(x)=2.0004313815
iter= 19 f(x)=2.0000000001
iter= 20 f(x)=2.0000000000
```

请注意，在前9次迭代中，该方法几乎停滞不前。另一方面，使用回溯法和参数 $(s, \alpha, \beta) = (1, 0.5, 0.5)$ 的梯度法仅在7次迭代后就收敛了：

```matlab
[x,fun_val]=gradient_method_backtracking(f,g,x0,1,0.5,0.5,1e-8);
```

```python
x, fun_val = gradient_method_backtracking(f, g, x0, 1, 0.5, 0.5, epsilon)
```

```
iter_number =    1 norm_grad = 0.397514 fun_val = 2.084022
iter_number =    2 norm_grad = 0.016699 fun_val = 2.000139
iter_number =    3 norm_grad = 0.000001 fun_val = 2.000000
iter_number =    4 norm_grad = 0.000001 fun_val = 2.000000
iter_number =    5 norm_grad = 0.000000 fun_val = 2.000000
iter_number =    6 norm_grad = 0.000000 fun_val = 2.000000
iter_number =    7 norm_grad = 0.000000 fun_val = 2.000000
```

如果我们从更远的点 $(10,10)^T$ 开始，情况会严重得多。使用回溯法的梯度法在13次迭代后收敛：

```matlab
[x,fun_val]=gradient_method_backtracking(f,g,[10;10],1,0.5,0.5,1e-8);
```

```python
x0 = np.array([10.0, 10.0])
gradient_method_backtracking(f, g, x0, 1, 0.5, 0.5, epsilon)
```

```
Output
iter_number = 1 norm_grad = 1.405573 fun_val = 18.120635
iter_number = 2 norm_grad = 1.403323 fun_val = 16.146490
:
:
iter_number = 12 norm_grad = 0.000049 fun_val = 2.000000
iter_number = 13 norm_grad = 0.000000 fun_val = 2.000000
```

另一方面，牛顿法发散了：

```matlab
pure_newton(f,g,h,[10;10],1e-8);
```

```python
x = pure_newton(f, g, h, x0, epsilon)
```

```
Output
iter= 1 f(x)=2000.0009999997
iter= 2 f(x)=1999999999.9999990000
iter= 3 f(x)=1999999999999997300000000000.000000
iter= 4 f(x)=199999999999999230000000000000000000....
iter= 5 f(x)= Inf
```

如最后一个例子所示，即使海森矩阵是正定的，纯牛顿法也不能保证生成的函数值序列下降。这个缺点可以通过引入由某种线搜索程序选择的步长来纠正，从而引出所谓的*阻尼牛顿法*。

### 5.2. 阻尼牛顿法

下面我们描述带有回溯步长策略的阻尼牛顿法。当然，也可以使用其他步长策略。

#### 阻尼牛顿法

输入：$\alpha, \beta \in (0, 1)$-回溯过程的参数。
$\varepsilon > 0$-容差参数。

初始化：任意选择 $\mathbf{x}_0 \in \mathbb{R}^n$。
一般步骤：对于任何 $k = 0, 1, 2, \dots$，执行以下步骤：

- (a) 计算牛顿方向 $\mathbf{d}_k$，它是线性系统 $\nabla^2 f(\mathbf{x}_k)\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$ 的解。
- (b) 令 $t_k = 1$。当 $f(\mathbf{x}_k) - f(\mathbf{x}_k + t_k \mathbf{d}_k) < -\alpha t_k \nabla f(\mathbf{x}_k)^T \mathbf{d}_k$ 时，令 $t_k := \beta t_k$。
- (c) $\mathbf{x}_{k+1} = \mathbf{x}_k + t_k \mathbf{d}_k$。
- (d) 如果 $\|\nabla f(\mathbf{x}_{k+1})\| \leq \varepsilon$，则停止，$\mathbf{x}_{k+1}$ 即为输出。

该方法的MATLAB和Python实现如下。

### MATLAB

```matlab
function x=newton_backtracking(f,g,h,x0,alpha,beta,epsilon)
% Newton's method with backtracking
%
% INPUT
%=========================================
% f ......... objective function
% g ......... gradient of the objective function
% h ......... hessian of the objective function
% x0 ........ initial point
% alpha ..... tolerance parameter for the stepsize selection strategy
% beta ...... the proportion in which the stepsize is multiplied
%             at each backtracking step (0<beta<1)
% epsilon ... tolerance parameter for stopping rule
% OUTPUT
%=========================================
% x ......... optimal solution (up to a tolerance) of min f(x)

x=x0;
gval=g(x);
hval=h(x);
d=hval\gval;
iter=0;
while ((norm(gval)>epsilon)&&(iter<10000))
    iter=iter+1;
    t=1;
    while(f(x-t*d)>f(x)-alpha*t*gval'*d)
        t=beta*t;
    end
    x=x-t*d;
    fprintf('iter= %2d f(x)=%10.10f\n',iter,f(x))
    gval=g(x);
    hval=h(x);
    d=hval\gval;
end

if (iter==10000)
    fprintf('did not converge\n')
end
```

#### Python

```python
import numpy as np
import numpy.linalg as la

def newton_backtracking(f, g, h, x0, alpha, beta, epsilon):
    x = x0
    gval = g(x)
    hval = h(x)
    d = la.solve(hval, gval)
    iter = 0
    while la.norm(gval) > epsilon and iter < 10000:
        iter = iter + 1
        t = 1
        while f(x - t * d) > f(x) - alpha * t * gval @ d:
            t = beta * t
        x = x - t * d
        fun_val = f(x)
        gval = g(x)
        hval = h(x)
        print('iter = {0:3d}'.format(iter),
              'f(x) = {0:2.6f}'.format(fun_val))
        d = la.solve(hval, gval)

    if (iter==10000):
        print('did not converge')
    return x
```

例5.5. 继续例5.4，使用与导致纯牛顿法发散的相同初始向量 x₀ = (10, 10)ᵀ 调用牛顿法，结果在17次迭代后收敛。

```matlab
newton_backtracking(f,g,h,[10;10],0.5,0.5,1e-8);
```

```python
newton_backtracking(f, g, h, x0, 0.5, 0.5, epsilon)
```

```
Output
iter=  1 f(x)=4.6688169339
iter=  2 f(x)=2.4101973721
iter=  3 f(x)=2.0336386321
    :
    :
iter= 16 f(x)=2.0000000005
iter= 17 f(x)=2.0000000000
```

### 5.3 Cholesky 分解

在使用牛顿法时，一个自然出现的重要问题是验证 Hessian 矩阵是否正定。如果是正定的，那么另一个问题是如何求解线性方程组 $\nabla^2 f(\mathbf{x}_k)\mathbf{d} = -\nabla f(\mathbf{x}_k)$。这两个问题可以通过使用 Cholesky 分解来解决，我们将在本节中简要回顾。

给定一个 $n \times n$ 的正定矩阵 $\mathbf{A}$，*Cholesky 分解* 是一种如下形式的分解：

$$\mathbf{A} = \mathbf{L}\mathbf{L}^T,$$

其中 $\mathbf{L}$ 是一个对角线元素为正的 $n \times n$ 下三角矩阵。给定一个 Cholesky 分解，求解形如 $\mathbf{A}\mathbf{x} = \mathbf{b}$ 的线性方程组的任务可以通过以下两个步骤轻松完成：

- A. 求解 $\mathbf{L}\mathbf{u} = \mathbf{b}$ 得到解 $\mathbf{u}$。
- B. 求解 $\mathbf{L}^T\mathbf{x} = \mathbf{u}$ 得到解 $\mathbf{x}$。

由于 $\mathbf{L}$ 是一个对角线元素为正的三角矩阵，步骤 A 和 B 可以通过回代或前代法完成，这只需要 $n^2$ 量级的算术运算。计算 Cholesky 分解需要 $n^3$ 量级的运算。

Cholesky 因子 $\mathbf{L}$ 的计算是通过一个简单的递归公式完成的。考虑矩阵 $\mathbf{A}$ 和 $\mathbf{L}$ 的以下分块矩阵划分：

$$\mathbf{A} = \begin{pmatrix} A_{11} & \mathbf{A}_{12} \\ \mathbf{A}_{12}^T & \mathbf{A}_{22} \end{pmatrix}, \quad \mathbf{L} = \begin{pmatrix} L_{11} & 0 \\ \mathbf{L}_{21} & \mathbf{L}_{22} \end{pmatrix},$$

其中 $A_{11} \in \mathbb{R}, \mathbf{A}_{12} \in \mathbb{R}^{1 \times (n-1)}, \mathbf{A}_{22} \in \mathbb{R}^{(n-1) \times (n-1)}, L_{11} \in \mathbb{R}, \mathbf{L}_{21} \in \mathbb{R}^{n-1}, \mathbf{L}_{22} \in \mathbb{R}^{(n-1) \times (n-1)}$。由于 $\mathbf{A} = \mathbf{L}\mathbf{L}^T$，我们有

$$\begin{pmatrix} A_{11} & \mathbf{A}_{12} \\ \mathbf{A}_{12}^T & \mathbf{A}_{22} \end{pmatrix} = \begin{pmatrix} L_{11}^2 & L_{11}\mathbf{L}_{21}^T \\ L_{11}\mathbf{L}_{21} & \mathbf{L}_{21}\mathbf{L}_{21}^T + \mathbf{L}_{22}\mathbf{L}_{22}^T \end{pmatrix}.$$

因此，特别地，

$$L_{11} = \sqrt{A_{11}}, \quad \mathbf{L}_{21} = \frac{1}{\sqrt{A_{11}}} \mathbf{A}_{12}^T,$$

我们因此也可以写成

$$\mathbf{L}_{22}\mathbf{L}_{22}^T = \mathbf{A}_{22} - \mathbf{L}_{21}\mathbf{L}_{21}^T = \mathbf{A}_{22} - \frac{1}{A_{11}} \mathbf{A}_{12}^T\mathbf{A}_{12}.$$

剩下的任务是找到 $(n-1) \times (n-1)$ 矩阵 $\mathbf{A}_{22} - \frac{1}{A_{11}} \mathbf{A}_{12}^T\mathbf{A}_{12}$ 的 Cholesky 分解。通过这种方式继续下去，我们可以计算出矩阵的完整 Cholesky 分解。该过程在以下简单示例中进行了说明。

**示例 5.6.** 令

$$\mathbf{A} = \begin{pmatrix} 9 & 3 & 3 \\ 3 & 17 & 21 \\ 3 & 21 & 107 \end{pmatrix}.$$

我们将 Cholesky 因子记为

$$\mathbf{L} = \begin{pmatrix} l_{11} & 0 & 0 \\ l_{21} & l_{22} & 0 \\ l_{31} & l_{32} & l_{33} \end{pmatrix}.$$

那么

$$l_{11} = \sqrt{9} = 3$$

并且

$$\begin{pmatrix} l_{21} \\ l_{31} \end{pmatrix} = \frac{1}{\sqrt{9}} \begin{pmatrix} 3 \\ 3 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}.$$

我们现在需要找到

$$\mathbf{L}_{22}\mathbf{L}_{22}^T = \mathbf{A}_{22} - \frac{1}{A_{11}} \mathbf{A}_{12}^T \mathbf{A}_{12} = \begin{pmatrix} 17 & 21 \\ 21 & 107 \end{pmatrix} - \frac{1}{9} \begin{pmatrix} 3 \\ 3 \end{pmatrix} (3 \quad 3) = \begin{pmatrix} 16 & 20 \\ 20 & 106 \end{pmatrix}$$

的 Cholesky 分解。

为此，让我们写出

$$\mathbf{L}_{22} = \begin{pmatrix} l_{22} & 0 \\ l_{32} & l_{33} \end{pmatrix}.$$

因此，$l_{22} = \sqrt{16} = 4$ 且 $l_{32} = \frac{1}{\sqrt{16}} \cdot 20 = 5$。因此，我们剩下的任务是找到

$$106 - \frac{1}{16} \cdot (20 \cdot 20) = 81$$

的 Cholesky 分解，这当然是 $l_{33} = \sqrt{81} = 9$。最后，Cholesky 因子为

$$\mathbf{L} = \begin{pmatrix} 3 & 0 & 0 \\ 1 & 4 & 0 \\ 1 & 5 & 9 \end{pmatrix}.$$

只要在计算过程中所有对角线元素 $l_{ii}$ 都是正的，计算 Cholesky 分解的过程就是良定义的，这样计算它们的平方根才是可能的。这些元素的正性等价于待分解矩阵是正定的这一性质。因此，Cholesky 分解过程可以被视为正定性的一个判据，它实际上是许多算法中使用的测试方法。

**示例 5.7.** 让我们检查矩阵

$$\mathbf{A} = \begin{pmatrix} 2 & 4 & 7 \\ 4 & 6 & 7 \\ 7 & 7 & 4 \end{pmatrix}$$

是否正定。我们将调用 Cholesky 分解过程。我们有

$$l_{11} = \sqrt{2}, \quad \begin{pmatrix} l_{21} \\ l_{31} \end{pmatrix} = \frac{1}{\sqrt{2}} \begin{pmatrix} 4 \\ 7 \end{pmatrix}.$$

现在我们需要找到

$$\begin{pmatrix} 6 & 7 \\ 7 & 4 \end{pmatrix} - \frac{1}{2} \begin{pmatrix} 4 \\ 7 \end{pmatrix} (4 \quad 7) = \begin{pmatrix} -2 & -7 \\ -7 & -20.5 \end{pmatrix}$$

的 Cholesky 分解。

此时过程失败，因为我们被要求计算 $-2$ 的平方根，这当然不是一个实数。结论是 $\mathbf{A}$ 不是正定的。■

在 MATLAB 中，Cholesky 分解通过函数 `chol` 执行，在 Python 中相关函数是 `numpy.linalg.cholesky`。因此，例如，示例 5.6 中矩阵的分解可以通过以下 MATLAB/Python 命令完成：

```
MATLAB
A=[9,3,3;3,17,21;3,21,107];
L=chol(A,'lower')

Python
import numpy as np
import numpy.linalg as la
A = np.array([[9,3,3],[3,17,21],[3,21,107]])
L = la.cholesky(A)
print(L)
```

```
L =
     3     0     0
     1     4     0
     1     5     9

[[3. 0. 0.]
 [1. 4. 0.]
 [1. 5. 9.]]
```

MATLAB 函数 `chol` 还可以输出第二个参数，如果矩阵是正定的则为零，如果矩阵不是正定的则为正数，在后一种情况下无法计算 Cholesky 分解。Python 函数 `numpy.linalg.cholesky` 在输入不是正定的情况下会引发错误。例如，对于示例 5.7 中的非正定矩阵，我们可以通过以下命令检测到它不是正定的：

```
MATLAB
A=[2,4,7;4,6,7;7,7,4];
[L,p]=chol(A,'lower');
if (p>0)
    fprintf('matrix is not PD\n')
end

matrix is not PD

Python
import numpy as np
import numpy.linalg as la
A = np.array([[2,4,7],[4,6,7],[7,7,4]])
try:
    L = la.cholesky(A)
except:
    print('matrix is not PD')

matrix is not PD
```

正如已经多次提到的，牛顿法（纯的或非纯的）假设 Hessian 矩阵是正定的，因此我们面临的问题是当 Hessian 矩阵并非总是正定时如何使用牛顿法。有几种方法可以处理这种情况，但也许最简单的是构造一种混合方法，在 Hessian 矩阵正定的迭代中使用牛顿步，或者在 Hessian 矩阵不正定时使用梯度步。该算法在下面详细写出，并包含了一个回溯过程。

### 混合梯度-牛顿法

输入：$\alpha, \beta \in (0, 1)$–回溯过程的参数。$\varepsilon > 0$–容差参数。

初始化：任意选取 $\mathbf{x}_0 \in \mathbb{R}^n$。

一般步骤：对于任何 $k = 0, 1, 2, \dots$，执行以下步骤：

- (a) 如果 $\nabla^2 f(\mathbf{x}_k) \succ 0$，则取 $\mathbf{d}_k$ 为牛顿方向 $\mathbf{d}_k$，即线性方程组 $\nabla^2 f(\mathbf{x}_k)\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$ 的解。否则，设置 $\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$。
- (b) 设置 $t_k = 1$。当 $f(\mathbf{x}_k) - f(\mathbf{x}_k + t_k \mathbf{d}_k) < -\alpha t_k \nabla f(\mathbf{x}_k)^T \mathbf{d}_k$ 时，设置 $t_k := \beta t_k$。
- (c) $\mathbf{x}_{k+1} = \mathbf{x}_k + t_k \mathbf{d}_k$。
- (d) 如果 $\|\nabla f(\mathbf{x}_{k+1})\| \le \varepsilon$，则停止，$\mathbf{x}_{k+1}$ 即为输出。

以下是该方法的 MATLAB 和 Python 实现，其中也包含了 Cholesky 分解。

### MATLAB

```
function x=newton_hybrid(f,g,h,x0,alpha,beta,epsilon)
% Hybrid Newton's method
%
% INPUT
%=========================================
% f ......... objective function
% g ......... gradient of the objective function
% h ......... hessian of the objective function
% x0 ........ initial point
% alpha ..... tolerance parameter for the stepsize selection strategy
% beta ...... the proportion in which the stepsize is multiplied
%             at each backtracking step (0<beta<1)
% epsilon ... tolerance parameter for stopping rule
% OUTPUT
%=========================================
% x ......... optimal solution (up to a tolerance) of min f(x)
% fun_val ... optimal function value

x=x0;
gval=g(x);
hval=h(x);
[L,p]=chol(hval,'lower');
if (p==0)
    d=L'\(L\gval);
else
    d=gval;
end
iter=0;
while ((norm(gval)>epsilon)&&(iter<10000))
    iter=iter+1;
    t=1;
```

while(f(x-t*d)>f(x)-alpha*t*gval'*d)
    t=beta*t;
end
x=x-t*d;
fprintf('iter= %2d f(x)=%10.10f\n',iter,f(x))
gval=g(x);
hval=h(x);
[L,p]=chol(hval,'lower');
if (p==0)
    d=L'\(L\gval);
else
    d=gval;
end
end

if (iter==10000)
    fprintf('did not converge\n')
end

Python

import numpy as np
import numpy.linalg as la
from scipy.linalg import solve_triangular

def netwon_hybrid(f, g, h, x0, alpha, beta, epsilon):
    x = x0
    gval = g(x)
    hval = h(x)
    try:
        L = la.cholesky(hval)
        z = solve_triangular(L, gval, lower = True)
        d = solve_triangular(L.T, z , lower = False)
    except:
        d = gval
    iter = 0
    while la.norm(gval) > epsilon and iter < 10000:
        iter = iter + 1
        t = 1
        while f(x - t * d) > f(x) - alpha * t * gval @ d:
            t = beta * t
        x = x - t * d
        fun_val = f(x)
        gval = g(x)
        hval = h(x)
        print('iter = {0:3d}'.format(iter), 'f(x) = {0:2.6f}'.format(fun_val))
        try:
            L = la.cholesky(hval)
            z = solve_triangular(L, gval, lower = True)
            d = solve_triangular(L.T, z , lower = False)
        except:
            d = gval

    if iter == 10000:
        print('did not converge')
    return x

示例 5.8（Rosenbrock 函数）。回顾在示例 4.13 中引入的 Rosenbrock 函数为 $f(x_1, x_2) = 100(x_2 - x_1^2)^2 + (1 - x_1)^2$，它在极小值点 $(1, 1)$（这是唯一的驻点）附近是严重病态的。在示例 4.13 中，我们采用了带有回溯步长选择策略的梯度法，从起始点 $(2,5)^T$ 收敛到满足 $\|\nabla f(\mathbf{x})\| \le 10^{-5}$ 的点大约需要 6900 次迭代。采用相同的起始点和停止准则，使用混合牛顿法仅需 17 次迭代即可快速收敛：

MATLAB
f=@(x) 100*(x(2)-x(1)^2)^2+(1-x(1))^2;
g=@(x) [-400*(x(2)-x(1)^2)*x(1)-2*(1-x(1)); 200*(x(2)-x(1)^2)];
h=@(x) [-400*x(2)+1200*x(1)^2+2, -400*x(1); -400*x(1), 200];
x=newton_hybrid(f,g,h,[2;5],0.5,0.5,1e-5);

Python
f = lambda x : 100 * (x[1] - x[0]**2)**2 + (1 - x[0])**2
g = lambda x : np.array([-400 * (x[1] - x[0]**2) * x[0] - 2 * (1 - x[0]),
                        200 * (x[1] - x[0]**2)])
h = lambda x: np.array([[-400 * x[1] + 1200 * x[0]**2+2, -400 * x[0]],
                        [-400*x[0], 200]])
x0 = np.array([2.0, 5.0])
epsilon = 1e-5
netwon_hybrid(f, g, h, x0, 0.5, 0.5, epsilon)

输出
iter=  1 f(x)=3.2210220151
iter=  2 f(x)=1.4965858368
      :           :
iter= 16 f(x)=0.0000000000
iter= 17 f(x)=0.0000000000

Rosenbrock 函数的等高线图以及 17 次迭代点如图 5.1 所示。

![](img/1c0463bdf4b5518c41bce363910ad9b5_121_0.png)

### 习题

5.1. (o) 求以下矩阵的 Cholesky 分解（指定下三角因子）：

(i) $\mathbf{A} = \begin{pmatrix} 1 & 2 & 4 & 7 \\ 2 & 13 & 23 & 38 \\ 4 & 23 & 77 & 122 \\ 7 & 38 & 122 & 294 \end{pmatrix}$。

(ii) $\mathbf{B} = \begin{pmatrix} 4 & 14 & 16 \\ 14 & 50 & 58 \\ 16 & 58 & 132 \end{pmatrix}$。

5.2. (o) 设 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是一个正定矩阵。假设 $\mathbf{A}$ 具有 Cholesky 分解 $\mathbf{A} = \mathbf{L}\mathbf{L}^T$（其中 $\mathbf{L} \in \mathbb{R}^{n \times n}$ 是下三角矩阵）。考虑 $(n+1) \times (n+1)$ 矩阵

$\mathbf{B} = \begin{pmatrix} \mathbf{A} & \mathbf{d} \\ \mathbf{d}^T & 1 \end{pmatrix}$，

其中 $\mathbf{d} \in \mathbb{R}^n$。矩阵 $\mathbf{B}$ 为正定的条件是什么？求该矩阵的 Cholesky 分解。

5.3. 考虑优化问题

$\min_{x} \left\{ \frac{1}{3}x^3 - \alpha x : x > 0 \right\}$，

其中 $\alpha > 0$ 是给定参数。

(i) 证明该问题的最优解为 $x^* = \sqrt{\alpha}$。

(ii) 写出纯牛顿法的一般更新步骤（即用 $x_k$ 表示 $x_{k+1}$）。

(iii) 证明如果 $x_k > \sqrt{\alpha}$，则 $x_k > x_{k+1} > \sqrt{\alpha}$。

(iv) 记 $\Delta_k > 0$ 为满足 $x_k = \sqrt{\alpha}(1 + \Delta_k)$ 的正实数。证明 $\Delta_{k+1} = \frac{\Delta_k^2}{2(1+\Delta_k)}$。

(v) 证明 $\Delta_{k+1} \le \frac{\Delta_k}{2}$，并推导出当 $k \to \infty$ 时 $x_k \to \sqrt{\alpha}$。

(vi) 证明 $\Delta_{k+1} \le \frac{\Delta_k^2}{2}$。

5.4. 考虑函数 $f(x_1, x_2) = \sqrt{x_1^2 + x_2^2 + 1} - \alpha_1 x_1 - \alpha_2 x_2$。

(i) 证明如果 $\alpha_1^2 + \alpha_2^2 > 1$，则该函数*不是*下有界的。

(ii) 证明如果 $\alpha_1^2 + \alpha_2^2 < 1$，则该函数是强制的。

(iii) (o) 假设 $\alpha_1 = 0.3, \alpha_2 = 0.5$。求该函数的全局极小值点。

(iv) (o) 假设 $\alpha_1 = 0.3, \alpha_2 = 0.5$，从点 $\mathbf{x}_0 = (1, 1)^T$ 开始，应用一步纯牛顿法。

5.5. 考虑 Freudenstein 和 Roth 测试函数

$f(\mathbf{x}) = f_1(\mathbf{x})^2 + f_2(\mathbf{x})^2, \quad \mathbf{x} \in \mathbb{R}^2$，

(i) (o) 证明函数 $f$ 有三个驻点。找出它们并证明其中一个是全局极小值点，一个是严格局部极小值点，第三个是鞍点。

(ii) 使用 MATLAB/Python 在最小化 $f$ 的问题上应用以下三种方法：

- 1. 带回溯的梯度法，参数为 $(s, \alpha, \beta) = (1, 0.5, 0.5)$。
- 2. 混合梯度-牛顿法，参数为 $(s, \alpha, \beta) = (1, 0.5, 0.5)$。
- 3. 阻尼 Gauss-Newton 法，采用回溯线搜索策略，参数为 $(s, \alpha, \beta) = (1, 0.5, 0.5)$。

所有算法都应使用停止准则 $\|\nabla f(\mathbf{x})\| \leq 10^{-5}$。每个算法应在以下三个起始点上各运行四次：$(-50, 7)^T, (20, 7)^T, (20, -18)^T$。对于每个起始点，比较迭代次数以及每种方法收敛到的点。如果某种方法未收敛，请解释原因。

5.6. 设 $f$ 是一个二次连续可微函数，满足 $L\mathbf{I} \succeq \nabla^2 f(\mathbf{x}) \succeq m\mathbf{I}$，其中 $L > m > 0$，并设 $\mathbf{x}^*$ 是 $f$ 在 $\mathbb{R}^n$ 上的唯一极小值点。

(i) 证明对于任意 $\mathbf{x} \in \mathbb{R}^n$，
$$f(\mathbf{x}) - f(\mathbf{x}^*) \geq \frac{m}{2} \|\mathbf{x} - \mathbf{x}^*\|^2$$

(ii) 设 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由阻尼牛顿法生成的序列，其常数步长为 $t_k = \frac{m}{L}$。证明
$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq \frac{m}{2L} \nabla f(\mathbf{x}_k)^T (\nabla^2 f(\mathbf{x}_k))^{-1} \nabla f(\mathbf{x}_k).$$

(iii) 证明当 $k \to \infty$ 时 $\mathbf{x}_k \to \mathbf{x}^*$。

### 部分习题的完整解答与最终答案

5.1 (i) $\begin{pmatrix} 1 & 0 & 0 & 0 \\ 2 & 3 & 0 & 0 \\ 4 & 5 & 6 & 0 \\ 7 & 8 & 9 & 10 \end{pmatrix}$；(ii) $\begin{pmatrix} 2 & 0 & 0 \\ 7 & 1 & 0 \\ 8 & 2 & 8 \end{pmatrix}$。

5.2 矩阵是正定的当且仅当 $\|\mathbf{L}^{-1}\mathbf{d}\| < 1$。此时，Cholesky 因子为
$$\tilde{\mathbf{L}} = \begin{pmatrix} \mathbf{L} & 0 \\ \mathbf{d}^T \mathbf{L}^{-T} & \sqrt{1 - \|\mathbf{L}^{-1}\mathbf{d}\|^2} \end{pmatrix}.$$

5.4 (iii) $(0.3693, 0.6154)^T$；(iv) $(-0.0947, 0.2517)^T$。

5.5 (i) $(5, 4)$，全局极小值点；$(11.4128, -0.8968)$，严格局部极小值点；$(23.9206, 2.2301)$，鞍点。

# 第 6 章
凸集

在本章中，我们开始探索凸分析，这是分析和理解优化理论与实践方面所必需的数学理论。

### 6.1 ■ 定义与示例

我们从凸集的定义开始。

**定义 6.1（凸集）。** *集合 $C \subseteq \mathbb{R}^n$ 被称为凸集，如果对于任意 $\mathbf{x}, \mathbf{y} \in C$ 和 $\lambda \in [0, 1]$，点 $\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}$ 属于 $C$。*

上述定义等价于说，对于任意 $\mathbf{x}, \mathbf{y} \in C$，线段 $[\mathbf{x}, \mathbf{y}]$ 也在 $C$ 中。$\mathbb{R}^2$ 中凸集和非凸集的示例如图 6.1 所示。我们现在将展示一些凸集的基本示例。

![](img/1c0463bdf4b5518c41bce363910ad9b5_125_0.png)

**图 6.1.** *左边的三个集合是凸的，而右边的三个集合是非凸的。*

**示例 6.2（直线的凸性）。** $\mathbb{R}^n$ 中的直线是形如
$$L = \{\mathbf{z} + t\mathbf{d} : t \in \mathbb{R}\}$$
的集合，其中 $\mathbf{z}, \mathbf{d} \in \mathbb{R}^n$ 且 $\mathbf{d} \neq 0$。为了证明 $L$ 确实是一个凸集，让我们取 $\mathbf{x}, \mathbf{y} \in L$。那么存在 $t_1, t_2 \in \mathbb{R}$ 使得 $\mathbf{x} = \mathbf{z} + t_1\mathbf{d}$ 且 $\mathbf{y} = \mathbf{z} + t_2\mathbf{d}$。因此，对于任意 $\lambda \in [0, 1]$，我们有
$$\lambda \mathbf{x} + (1 - \lambda) \mathbf{y} = \lambda(\mathbf{z} + t_1\mathbf{d}) + (1 - \lambda)(\mathbf{z} + t_2\mathbf{d}) = \mathbf{z} + (\lambda t_1 + (1 - \lambda)t_2)\mathbf{d} \in L.$$

类似地，我们可以证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，闭线段 $[\mathbf{x}, \mathbf{y}]$ 和开线段 $(\mathbf{x}, \mathbf{y})$ 也是凸集。凸集更简单的例子是空集 $\emptyset$ 和整个空间 $\mathbb{R}^n$。*超平面*是形如 $H = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} = b\}$ 的集合，其中 $\mathbf{a} \in \mathbb{R}^n \setminus \{\mathbf{0}\}$，$b \in \mathbb{R}$，而相关的*半空间*是集合 $H^- = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} \leq b\}$。超平面和半空间都是凸集。

**引理 6.3（超平面和半空间的凸性）。** *设 $\mathbf{a} \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ 且 $b \in \mathbb{R}$。则以下集合是凸的：*

(a) *超平面* $H = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} = b\}$，

(b) *半空间* $H^- = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} \leq b\}$，

(c) *开半空间* $\{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} < b\}$。

**证明。** 我们将仅证明半空间的凸性，因为其他两个集合的凸性证明几乎相同。设 $\mathbf{x}, \mathbf{y} \in H^-$ 且 $\lambda \in [0, 1]$。我们将证明 $\mathbf{z} = \lambda \mathbf{x} + (1 - \lambda) \mathbf{y} \in H^-$。事实上，

$$\mathbf{a}^T \mathbf{z} = \mathbf{a}^T [\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}] = \lambda (\mathbf{a}^T \mathbf{x}) + (1 - \lambda) (\mathbf{a}^T \mathbf{y}) \leq \lambda b + (1 - \lambda) b = b,$$

上述等式和不等式链中的不等式源于 $\mathbf{a}^T \mathbf{x} \leq b$，$\mathbf{a}^T \mathbf{y} \leq b$，以及 $\lambda \in [0, 1]$。$\square$

凸集的其他重要例子是闭球和开球。

**引理 6.4（球的凸性）。** *设 $\mathbf{c} \in \mathbb{R}^n$ 且 $r > 0$。设 $\|\cdot\|$ 是定义在 $\mathbb{R}^n$ 上的任意范数。则开球*

$$B(\mathbf{c}, r) = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{c}\| < r\}$$

*和闭球*

$$B[\mathbf{c}, r] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{c}\| \leq r\}$$

*是凸的。*

**证明。** 我们将证明闭球的凸性。开球的凸性证明几乎相同。设 $\mathbf{x}, \mathbf{y} \in B[\mathbf{c}, r]$ 且 $\lambda \in [0, 1]$。则

$$\|\mathbf{x} - \mathbf{c}\| \leq r, \|\mathbf{y} - \mathbf{c}\| \leq r. \tag{6.1}$$

令 $\mathbf{z} = \lambda \mathbf{x} + (1 - \lambda) \mathbf{y}$。我们将证明 $\mathbf{z} \in B[\mathbf{c}, r]$。事实上，

$$\begin{aligned}
\|\mathbf{z} - \mathbf{c}\| &= \|\lambda \mathbf{x} + (1 - \lambda) \mathbf{y} - \mathbf{c}\| \\
&= \|\lambda (\mathbf{x} - \mathbf{c}) + (1 - \lambda) (\mathbf{y} - \mathbf{c})\| \\
&\leq \|\lambda (\mathbf{x} - \mathbf{c})\| + \|(1 - \lambda) (\mathbf{y} - \mathbf{c})\| \quad (\text{三角不等式}) \\
&= \lambda \|\mathbf{x} - \mathbf{c}\| + (1 - \lambda) \|\mathbf{y} - \mathbf{c}\| \quad (0 \leq \lambda \leq 1) \\
&\leq \lambda r + (1 - \lambda) r = r \quad (\text{公式 (6.1)})。
\end{aligned}$$

因此，$\mathbf{z} \in B[\mathbf{c}, r]$，从而证明了结论。$\square$

注意，上述结果对于定义在 $\mathbb{R}^n$ 上的任何范数都成立。*单位球*是球 $B[\mathbf{0}, 1]$。根据所使用的范数不同，存在不同的单位球。$l_1$、$l_2$ 和 $l_\infty$ 球如图 6.2 所示。一如既往，除非另有说明，我们在本书中假设底层范数是 $l_2$-范数，并且球是关于 $l_2$-范数的。凸集的另一个重要例子是椭球。

## 6.1. 定义与示例

![](img/1c0463bdf4b5518c41bce363910ad9b5_127_0.png)

例 6.5（椭球的凸性）。*椭球*是形如
$$E = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c \leq 0\},$$
的集合，其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是半正定矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。记
$$f(\mathbf{x}) \equiv \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c,$$
集合 $E$ 可以重写为
$$E = \{\mathbf{x} \in \mathbb{R}^n : f(\mathbf{x}) \leq 0\}.$$
为了证明 $E$ 的凸性，我们取 $\mathbf{x}, \mathbf{y} \in E$ 和 $\lambda \in [0, 1]$。则 $f(\mathbf{x}) \leq 0$，$f(\mathbf{y}) \leq 0$，因此向量 $\mathbf{z} = \lambda \mathbf{x} + (1 - \lambda)\mathbf{y}$ 满足
$$\mathbf{z}^T \mathbf{Q} \mathbf{z} = (\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})^T \mathbf{Q} (\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})$$
$$= \lambda^2 \mathbf{x}^T \mathbf{Q} \mathbf{x} + (1 - \lambda)^2 \mathbf{y}^T \mathbf{Q} \mathbf{y} + 2\lambda(1 - \lambda)\mathbf{x}^T \mathbf{Q} \mathbf{y}. \tag{6.2}$$
现在，注意 $\mathbf{x}^T \mathbf{Q} \mathbf{y} = (\mathbf{Q}^{1/2}\mathbf{x})^T (\mathbf{Q}^{1/2}\mathbf{y})$，因此根据柯西-施瓦茨不等式，可得
$$\mathbf{x}^T \mathbf{Q} \mathbf{y} \leq \|\mathbf{Q}^{1/2}\mathbf{x}\| \cdot \|\mathbf{Q}^{1/2}\mathbf{y}\| = \sqrt{\mathbf{x}^T \mathbf{Q} \mathbf{x}} \sqrt{\mathbf{y}^T \mathbf{Q} \mathbf{y}} \leq \frac{1}{2}(\mathbf{x}^T \mathbf{Q} \mathbf{x} + \mathbf{y}^T \mathbf{Q} \mathbf{y}), \tag{6.3}$$
其中最后一个不等式源于对于任意两个非负标量 $a, c$，有 $\sqrt{ac} \leq \frac{1}{2}(a + c)$。将不等式 (6.3) 代入 (6.2)，我们得到
$$\mathbf{z}^T \mathbf{Q} \mathbf{z} \leq \lambda \mathbf{x}^T \mathbf{Q} \mathbf{x} + (1 - \lambda)\mathbf{y}^T \mathbf{Q} \mathbf{y},$$
因此
$$f(\mathbf{z}) = \mathbf{z}^T \mathbf{Q} \mathbf{z} + 2\mathbf{b}^T \mathbf{z} + c$$
$$\leq \lambda \mathbf{x}^T \mathbf{Q} \mathbf{x} + (1 - \lambda)\mathbf{y}^T \mathbf{Q} \mathbf{y} + 2\lambda \mathbf{b}^T \mathbf{x} + 2(1 - \lambda)\mathbf{b}^T \mathbf{y} + c$$
$$= \lambda(\mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c) + (1 - \lambda)(\mathbf{y}^T \mathbf{Q} \mathbf{y} + 2\mathbf{b}^T \mathbf{y} + c)$$
$$= \lambda f(\mathbf{x}) + (1 - \lambda)f(\mathbf{y}) \leq 0,$$
从而证明了所需的结果 $\mathbf{z} \in E$。

### 6.2 凸集的代数运算

凸性的一个重要性质是它在集合交集下得以保持。

**引理 6.6。** 设对于任意 $i \in I$，$C_i \subseteq \mathbb{R}^n$ 是凸集，其中 $I$ 是一个索引集（可能无限）。则集合 $\bigcap_{i \in I} C_i$ 是凸的。

**证明。** 假设 $\mathbf{x}, \mathbf{y} \in \bigcap_{i \in I} C_i$ 且 $\lambda \in [0, 1]$。则对于任意 $i \in I$，$\mathbf{x}, \mathbf{y} \in C_i$，并且由于 $C_i$ 是凸的，因此对于任意 $i \in I$，有 $\lambda \mathbf{x} + (1 - \lambda) \mathbf{y} \in C_i$。因此，$\lambda \mathbf{x} + (1 - \lambda) \mathbf{y} \in \bigcap_{i \in I} C_i$。$\square$

**例 6.7（凸多面体）。** 上述结果的一个直接推论是，由一组线性不等式定义的集合，具体来说，
$$P = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A}\mathbf{x} \leq \mathbf{b}\},$$
其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$，是凸的。$P$ 的凸性源于它是半空间的交集：
$$P = \bigcap_{i=1}^m \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A}_i \mathbf{x} \leq b_i\},$$
其中 $\mathbf{A}_i$ 是 $\mathbf{A}$ 的第 $i$ 行。由于半空间是凸的（引理 6.3），因此 $P$ 的凸性得证。形如 $P$ 的集合称为**凸多面体**。$\blacksquare$

凸性在加法、笛卡尔积、线性映射和逆线性映射下也得以保持。现在陈述这个结果，其简单证明留作练习（见练习 6.1）。

**定理 6.8（凸性在加法、交集和线性映射下的保持）。**

(a) 设 $C_1, C_2, \ldots, C_k \subseteq \mathbb{R}^n$ 是凸集，且 $\mu_1, \mu_2, \ldots, \mu_k \in \mathbb{R}$。则集合
$$\mu_1 C_1 + \mu_2 C_2 + \cdots + \mu_k C_k = \left\{ \sum_{i=1}^k \mu_i \mathbf{x}_i : \mathbf{x}_i \in C_i, i = 1, 2, \ldots, k \right\}$$
是凸的。

(b) 设对于任意 $i = 1, 2, \ldots, m$，$C_i \subseteq \mathbb{R}^{k_i}$ 是凸集。则笛卡尔积
$$C_1 \times C_2 \times \cdots \times C_m = \{(\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_m) : \mathbf{x}_i \in C_i, i = 1, 2, \ldots, m\}$$
是凸的。

(c) 设 $M \subseteq \mathbb{R}^n$ 是凸集，且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。则集合
$$\mathbf{A}(M) = \{\mathbf{A}\mathbf{x} : \mathbf{x} \in M\}$$
是凸的。

(d) 设 $D \subseteq \mathbb{R}^m$ 是凸集，且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。则集合
$$\mathbf{A}^{-1}(D) = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A}\mathbf{x} \in D\}$$
是凸的。

定理 6.8 部分 (a) 的一个直接推论是：若 $C \subseteq \mathbb{R}^n$ 是一个凸集且 $\mathbf{b} \in \mathbb{R}^n$，则集合
$$C + \mathbf{b} = \{\mathbf{x} + \mathbf{b} : \mathbf{x} \in C\}$$
也是凸的。

### 6.3 凸包

**定义 6.9（凸组合）。** *给定 $k$ 个向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in \mathbb{R}^n$，这些 $k$ 个向量的凸组合是形如 $\lambda_1 \mathbf{x}_1 + \lambda_2 \mathbf{x}_2 + \dots + \lambda_k \mathbf{x}_k$ 的向量，其中 $\lambda_1, \lambda_2, \dots, \lambda_k$ 是满足 $\lambda_1 + \lambda_2 + \dots + \lambda_k = 1$ 的非负数。*

凸集的定义性质是：集合中任意两点的凸组合仍在该集合中。我们现在将证明，凸集中*任意*个点的凸组合仍在该集合中。

**定理 6.10。** *设 $C \subseteq \mathbb{R}^n$ 是一个凸集，且 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_m \in C$。那么对于任意 $\lambda \in \Delta_m$，关系式 $\sum_{i=1}^m \lambda_i \mathbf{x}_i \in C$ 成立。*

**证明。** 我们将通过对 $m$ 进行归纳来证明该结论。对于 $m = 1$，结论是显然的（它本质上是说 $\mathbf{x}_1 \in C$ 蕴含 $\mathbf{x}_1 \in C$ ..）。归纳假设是：对于任意 $m$ 个向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_m \in C$ 和任意 $\lambda \in \Delta_m$，向量 $\sum_{i=1}^m \lambda_i \mathbf{x}_i$ 属于 $C$。我们现在来证明对于 $m+1$ 个向量的定理。假设 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_{m+1} \in C$ 且 $\lambda \in \Delta_{m+1}$。我们将证明 $\mathbf{z} \equiv \sum_{i=1}^{m+1} \lambda_i \mathbf{x}_i \in C$。如果 $\lambda_{m+1} = 1$，那么 $\mathbf{z} = \mathbf{x}_{m+1} \in C$，结论显然成立。如果 $\lambda_{m+1} < 1$，那么

$$\mathbf{z} = \sum_{i=1}^{m+1} \lambda_i \mathbf{x}_i = \sum_{i=1}^m \lambda_i \mathbf{x}_i + \lambda_{m+1} \mathbf{x}_{m+1} = (1 - \lambda_{m+1}) \underbrace{\sum_{i=1}^m \frac{\lambda_i}{1 - \lambda_{m+1}} \mathbf{x}_i}_{\mathbf{v}} + \lambda_{m+1} \mathbf{x}_{m+1}.$$

由于 $\sum_{i=1}^m \frac{\lambda_i}{1 - \lambda_{m+1}} = \frac{1 - \lambda_{m+1}}{1 - \lambda_{m+1}} = 1$，因此 $\mathbf{v}$（如上式所定义）是 $C$ 中 $m$ 个点的凸组合，从而根据归纳假设，我们有 $\mathbf{v} \in C$。因此，根据凸集的定义，$\mathbf{z} = (1 - \lambda_{m+1})\mathbf{v} + \lambda_{m+1} \mathbf{x}_{m+1} \in C$。$\square$

**定义 6.11（凸包）。** *设 $S \subseteq \mathbb{R}^n$。那么 $S$ 的凸包，记为 $\text{conv}(S)$，是包含所有来自 $S$ 的向量的凸组合的集合：*
$$\text{conv}(S) \equiv \left\{ \sum_{i=1}^k \lambda_i \mathbf{x}_i : \mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S, \lambda \in \Delta_k, k \in \mathbb{N} \right\}.$$

注意，在凸包的定义中，凸组合表示中的向量数量 $k$ 可以是任意正整数。凸包 $\text{conv}(S)$ 是包含 $S$ 的“最小”凸集，这意味着如果另一个凸集 $T$ 包含 $S$，那么 $\text{conv}(S) \subseteq T$。这一性质在下面的引理中得到陈述和证明。

**引理 6.12。** *设 $S \subseteq \mathbb{R}^n$。如果对于某个凸集 $T$ 有 $S \subseteq T$，那么 $\text{conv}(S) \subseteq T$。*

**证明。** 假设确实对于某个凸集 $T$ 有 $S \subseteq T$。为了证明 $\text{conv}(S) \subseteq T$，取 $\mathbf{z} \in \text{conv}(S)$。那么根据凸包的定义，存在 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S \subseteq T$（其中 $k$ 是正整数）和 $\lambda \in \Delta_k$ 使得 $\mathbf{z} = \sum_{i=1}^k \lambda_i \mathbf{x}_i$。根据定理 6.10 和 $T$ 的凸性，可知 $T$ 中元素的任意凸组合仍在 $T$ 中，因此，由于 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in T$，可得 $\mathbf{z} \in T$，从而证明了所需结论。$\square$

图 6.3 给出了一个非凸多面体的凸包示例。

![](img/1c0463bdf4b5518c41bce363910ad9b5_130_0.png)

以下著名结果，称为卡拉西奥多里定理，指出给定集合 $S \subseteq \mathbb{R}^n$ 的子集的凸包中的任何元素，都可以表示为 $S$ 中不超过 $n + 1$ 个向量的凸组合。

**定理 6.13（卡拉西奥多里定理）。** *设 $S \subseteq \mathbb{R}^n$ 且 $\mathbf{x} \in \text{conv}(S)$。那么存在 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_{n+1} \in S$ 使得 $\mathbf{x} \in \text{conv}(\{\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_{n+1}\})$；即存在 $\lambda \in \Delta_{n+1}$ 使得*
$$\mathbf{x} = \sum_{i=1}^{n+1} \lambda_i \mathbf{x}_i.$$

**证明。** 设 $\mathbf{x} \in \text{conv}(S)$。根据凸包的定义，存在 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S$ 和 $\lambda \in \Delta_k$ 使得
$$\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i.$$

我们可以假设对于所有 $i = 1, 2, \dots, k$，$\lambda_i > 0$，因为否则可以省略对应于零系数的向量。如果 $k \le n + 1$，则结论得证。否则，如果 $k \ge n + 2$，那么向量 $\mathbf{x}_2 - \mathbf{x}_1, \mathbf{x}_3 - \mathbf{x}_1, \dots, \mathbf{x}_k - \mathbf{x}_1$，作为 $\mathbb{R}^n$ 中超过 $n$ 个的向量，必然是线性相关的，这意味着存在不全为零的 $\mu_2, \mu_3, \dots, \mu_k$ 使得
$$\sum_{i=2}^k \mu_i (\mathbf{x}_i - \mathbf{x}_1) = 0.$$

定义 $\mu_1 = -\sum_{i=2}^k \mu_i$，我们得到
$$\sum_{i=1}^k \mu_i \mathbf{x}_i = 0,$$

其中系数 $\mu_1, \mu_2, \dots, \mu_k$ 不全为零，并且它们满足 $\sum_{i=1}^k \mu_i = 0$。特别地，存在一个索引 $i$ 使得 $\mu_i < 0$。令 $\alpha \in \mathbb{R}_+$。那么

$$\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i = \sum_{i=1}^k \lambda_i \mathbf{x}_i + \alpha \sum_{i=1}^k \mu_i \mathbf{x}_i = \sum_{i=1}^k (\lambda_i + \alpha \mu_i) \mathbf{x}_i. \tag{6.4}$$

我们有 $\sum_{i=1}^k (\lambda_i + \alpha \mu_i) = 1$，因此表示式 (6.4) 是 $\mathbf{x}$ 的凸组合表示当且仅当

$$\lambda_i + \alpha \mu_i \geq 0 \text{ 对所有 } i = 1, \dots, k. \tag{6.5}$$

由于对于所有 $i$，$\lambda_i > 0$，因此不等式组 (6.5) 对于所有 $\alpha \in [0, \varepsilon]$ 成立，其中 $\varepsilon = \min_{i: \mu_i < 0} \{ -\frac{\lambda_i}{\mu_i} \}$。标量 $\varepsilon$ 是良定义的，因为如前所述，存在一个索引使得 $\mu_i < 0$。如果我们代入 $\alpha = \varepsilon$，那么 (6.5) 仍然成立，但对于 $j \in \text{argmin}_{i: \mu_i < 0} \{ -\frac{\lambda_i}{\mu_i} \}$，有 $\lambda_j + \varepsilon \mu_j = 0$。这意味着我们找到了 $\mathbf{x}$ 作为 $k-1$ 个向量的凸组合的表示。这个过程可以持续进行，直到推导出 $\mathbf{x}$ 作为不超过 $n+1$ 个向量的凸组合的表示。$\square$

**例 6.14。** 对于 $n=2$，考虑以下四个向量：

$$\mathbf{x}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}, \quad \mathbf{x}_2 = \begin{pmatrix} 1 \\ 2 \end{pmatrix}, \quad \mathbf{x}_3 = \begin{pmatrix} 2 \\ 1 \end{pmatrix}, \quad \mathbf{x}_4 = \begin{pmatrix} 2 \\ 2 \end{pmatrix},$$

并令 $\mathbf{x} \in \text{conv}(\{\mathbf{x}_1, \mathbf{x}_2, \mathbf{x}_3, \mathbf{x}_4\})$ 由下式给出

$$\mathbf{x} = \frac{1}{8} \mathbf{x}_1 + \frac{1}{4} \mathbf{x}_2 + \frac{1}{2} \mathbf{x}_3 + \frac{1}{8} \mathbf{x}_4 = \begin{pmatrix} \frac{13}{8} \\ \frac{11}{8} \end{pmatrix}.$$

根据卡拉西奥多里定理，$\mathbf{x}$ 可以表示为四个向量 $\mathbf{x}_1, \mathbf{x}_2, \mathbf{x}_3, \mathbf{x}_4$ 中三个的凸组合。为了找到这样的凸组合，让我们采用定理证明中描述的过程。向量

$$\mathbf{x}_2 - \mathbf{x}_1 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \quad \mathbf{x}_3 - \mathbf{x}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \quad \mathbf{x}_4 - \mathbf{x}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$$

是线性相关的，其线性相关性由方程给出

$$(\mathbf{x}_2 - \mathbf{x}_1) + (\mathbf{x}_3 - \mathbf{x}_1) - (\mathbf{x}_4 - \mathbf{x}_1) = 0.$$

因此我们得到线性相关关系

$$-\mathbf{x}_1 + \mathbf{x}_2 + \mathbf{x}_3 - \mathbf{x}_4 = 0.$$

因此，对于任意 $\alpha \geq 0$，我们可以写出：

$$\mathbf{x} = \left( \frac{1}{8} - \alpha \right) \mathbf{x}_1 + \left( \frac{1}{4} + \alpha \right) \mathbf{x}_2 + \left( \frac{1}{2} + \alpha \right) \mathbf{x}_3 + \left( \frac{1}{8} - \alpha \right) \mathbf{x}_4.$$

上述表示中的权重之和为一，因此我们只需要保证它们是非负的，这意味着结合 $\alpha \geq 0$ 可得 $0 \leq \alpha \leq \frac{1}{8}$。将 $\alpha = \frac{1}{8}$ 代入，我们得到凸组合
$$\mathbf{x} = \frac{3}{8}\mathbf{x}_2 + \frac{5}{8}\mathbf{x}_3.$$
注意在此例中，两个系数被化为零，因此我们得到了一个仅含两个向量的表示，而卡拉西奥多里定理仅能保证一个至多由三个向量构成的表示。$\blacksquare$

### 6.4 ■ 凸锥

如果一个集合 $S$ 满足以下性质，则称之为*锥*：对于任意 $\mathbf{x} \in S$ 和 $\lambda \geq 0$，都有 $\lambda\mathbf{x} \in S$。下面的引理表明，凸锥有一个非常简单且优雅的刻画。

**引理 6.15.** *一个集合 $S$ 是凸锥当且仅当以下性质成立：*
A. $\mathbf{x}, \mathbf{y} \in S \Rightarrow \mathbf{x} + \mathbf{y} \in S$。
B. $\mathbf{x} \in S, \lambda \geq 0 \Rightarrow \lambda\mathbf{x} \in S$。

*证明.* (凸锥 $\Rightarrow$ A,B)。假设 $S$ 是一个凸锥。那么性质 B 由锥的定义可得。为证明性质 A，假设 $\mathbf{x}, \mathbf{y} \in S$。那么由 $S$ 的凸性可知 $\frac{1}{2}(\mathbf{x} + \mathbf{y}) \in S$，因此，由于 $S$ 是一个锥，可得 $\mathbf{x} + \mathbf{y} = 2 \cdot \frac{1}{2}(\mathbf{x} + \mathbf{y}) \in S$。(A,B $\Rightarrow$ 凸锥)。现在假设 $S$ 满足性质 A 和 B。那么由性质 B 可知 $S$ 是一个锥。为证明其凸性，令 $\mathbf{x}, \mathbf{y} \in S$ 且 $\lambda \in [0, 1]$。那么由性质 B 可得 $\lambda\mathbf{x}, (1 - \lambda)\mathbf{y} \in S$，因此由性质 A 可得 $\lambda\mathbf{x} + (1 - \lambda)\mathbf{y} \in S$，从而确立了 $S$ 的凸性。$\square$

以下是一些著名的凸锥例子。

**例 6.16.** 考虑凸多面体
$$C = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A}\mathbf{x} \leq 0\},$$
其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$。集合 $C$ 显然是一个凸集，因为它是一个凸多面体（见例 6.7）。它也是一个锥，因为
$$\mathbf{x} \in C, \lambda \geq 0 \Rightarrow \mathbf{A}\mathbf{x} \leq 0, \lambda \geq 0 \Rightarrow \mathbf{A}(\lambda\mathbf{x}) \leq 0 \Rightarrow \lambda\mathbf{x} \in C.$$
例如，取 $m = n$ 且 $\mathbf{A} = -\mathbf{I}$，则集合 $C$ 简化为非负象限 $\mathbb{R}^n_+$。$\blacksquare$

**例 6.17（洛伦兹锥）。** *洛伦兹锥*，或称*冰淇淋锥*，其边界如图 6.4 所示，定义为
$$L^n = \left\{ \begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} \in \mathbb{R}^{n+1} : \|\mathbf{x}\| \leq t, \mathbf{x} \in \mathbb{R}^n, t \in \mathbb{R} \right\}.$$
洛伦兹锥实际上是一个凸锥。为证明这一点，我们取 $\begin{pmatrix} \mathbf{x} \\ t \end{pmatrix}, \begin{pmatrix} \mathbf{y} \\ s \end{pmatrix} \in L^n$。那么 $\|\mathbf{x}\| \leq t, \|\mathbf{y}\| \leq s$，结合三角不等式可得
$$\|\mathbf{x} + \mathbf{y}\| \leq \|\mathbf{x}\| + \|\mathbf{y}\| \leq t + s,$$
这表明 $\begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} + \begin{pmatrix} \mathbf{y} \\ s \end{pmatrix} \in L^n$，因此性质 A 成立。为证明性质 B，取 $\begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} \in L^n$ 且 $\lambda \geq 0$；那么由于 $\|\mathbf{x}\| \leq t$，容易得出 $\|\lambda\mathbf{x}\| \leq \lambda t$，因此 $\lambda \begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} \in L^n$。$\blacksquare$

![图 6.4. 冰淇淋锥 $L^2$ 的边界。](img/1c0463bdf4b5518c41bce363910ad9b5_133_0.png)

**例 6.18（非负多项式）。** 考虑所有次数至多为 $n-1$ 且在 $\mathbb{R}$ 上非负的多项式的系数集合：

$$K^n = \{\mathbf{x} \in \mathbb{R}^n : x_1 t^{n-1} + x_2 t^{n-2} + \cdots + x_{n-1} t + x_n \geq 0 \text{ 对所有 } t \in \mathbb{R}\}.$$

容易验证这是一个凸锥。让我们考虑两个特殊情况。当 $n=2$ 时，显然

$$K^2 = \{(x_1, x_2)^T : x_1 t + x_2 \geq 0 \text{ 对所有 } t \in \mathbb{R}\} = \{(x_1, x_2) : x_1 = 0, x_2 \geq 0\},$$

因此 $K^2$ 是 $x_2$ 轴的非负部分。对于 $n=3$，我们有

$$K^3 = \{(x_1, x_2, x_3)^T : x_1 t^2 + x_2 t + x_3 \geq 0\}.$$

二次多项式 $\varphi(t) = at^2 + bt + c$ 在 $\mathbb{R}$ 上非负当且仅当 $a, c \geq 0$ 且判别式 $\Delta = b^2 - 4ac$ 非正。因此我们得出结论

$$K^3 = \{(x_1, x_2, x_3)^T : x_1, x_3 \geq 0, x_2^2 \leq 4x_1 x_3\}.$$

类似于凸组合的概念，我们现在定义*锥组合*的概念。

**定义 6.19（锥组合）。** 给定 $k$ 个点 $\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_k \in \mathbb{R}^n$，这 $k$ 个点的*锥组合*是形如 $\lambda_1 \mathbf{x}_1 + \lambda_2 \mathbf{x}_2 + \cdots + \lambda_k \mathbf{x}_k$ 的向量，其中 $\lambda \in \mathbb{R}_+^k$。

容易证明，凸锥 $C$ 中任意点的锥组合仍属于 $C$。这个基本结果的证明留作练习（练习 6.26）。

**引理 6.20.** 设 $C$ 是一个凸锥，且 $\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_k \in C$ 以及 $\lambda_1, \lambda_2, \ldots, \lambda_k \geq 0$。那么 $\sum_{i=1}^k \lambda_i \mathbf{x}_i \in C$。

*锥包*的定义现在就很自然了。

**定义 6.21（锥包）。** *设 $S \subseteq \mathbb{R}^n$。那么 $S$ 的锥包，记为 $cone(S)$，是包含 $S$ 中所有向量的锥组合的集合：*

$$cone(S) \equiv \left\{ \sum_{i=1}^k \lambda_i \mathbf{x}_i : \mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S, \lambda \in \mathbb{R}_+^k, k \in \mathbb{N} \right\}.$$

类似于凸包，集合 $S$ 的锥包是包含 $S$ 的最小凸锥。这个结果的证明留作练习（练习 6.27）。

**引理 6.22.** *设 $S \subseteq \mathbb{R}^n$。如果对于某个凸锥 $T$ 有 $S \subseteq T$，那么 $cone(S) \subseteq T$。*

一个自然的问题是，我们是否可以建立一个类似于卡拉西奥多里定理的关于集合锥包中向量表示的结果。有趣的是，对于锥包我们可以建立一个更强的结果：集合 $S \subseteq \mathbb{R}^n$ 的锥包中的每个向量都可以表示为 $S$ 中至多 $n$ 个向量的凸组合（回顾一下，在卡拉西奥多里定理中需要 $n + 1$ 个向量）。

**定理 6.23（锥表示定理）。** *设 $S \subseteq \mathbb{R}^n$ 且 $\mathbf{x} \in cone(S)$。那么存在 $k$ 个线性无关的向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S$ 使得 $\mathbf{x} \in cone(\{\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k\})$；即存在 $\lambda \in \mathbb{R}_+^k$ 使得*

$$\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i.$$

*此外，$k \leq n$。*

**证明.** *证明类似于卡拉西奥多里定理的证明。设 $\mathbf{x} \in cone(S)$。由锥包的定义，存在 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in S$ 和 $\lambda \in \mathbb{R}_+^k$ 使得*

$$\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i.$$

我们可以假设对所有 $i = 1, 2, \dots, k$ 都有 $\lambda_i > 0$，因为否则可以省略对应于零 $\lambda_i$ 的向量。如果向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k$ 线性无关，则结果得证。否则，如果向量线性相关，则存在不全为零的 $\mu_1, \mu_2, \dots, \mu_k \in \mathbb{R}$ 使得

$$\sum_{i=1}^k \mu_i \mathbf{x}_i = 0.$$

那么对于任意 $\alpha \in \mathbb{R}$

$$\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i = \sum_{i=1}^k \lambda_i \mathbf{x}_i + \alpha \sum_{i=1}^k \mu_i \mathbf{x}_i = \sum_{i=1}^k (\lambda_i + \alpha \mu_i) \mathbf{x}_i. \tag{6.6}$$

表示式 (6.6) 是一个锥表示当且仅当

$$\lambda_i + \alpha \mu_i \geq 0 \text{ 对所有 } i = 1, \dots, k. \tag{6.7}$$

由于对所有 $i$ 都有 $\lambda_i > 0$，因此不等式组 (6.7) 对所有 $\alpha \in I$ 成立，其中 $I$ 是一个具有非空内部的闭区间。注意 $I$ 的一个（但非两个）端点可能是无穷大。如果我们将 $I$ 的一个有限端点（记为 $\tilde{\alpha}$）代入 $\alpha$，那么

## 6.4. 凸锥

我们仍然得到 (6.7) 成立，但此外对于某个索引 $j$ 有 $\lambda_j + \tilde{\alpha}\mu_j = 0$。因此我们得到了 $\mathbf{x}$ 作为至多 $k - 1$ 个向量的锥组合的表示。这个过程可以持续进行，直到我们得到 $\mathbf{x}$ 作为线性无关向量的锥组合的表示。由于向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k$ 是 $\mathbb{R}^n$ 中的线性无关向量，因此 $k \leq n$。$\square$

上述表示定理对以下形式的凸多面体有一个重要应用

$$P = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{Ax} = \mathbf{b}, \mathbf{x} \geq 0\},$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$。我们将不失一般性地假设 $\mathbf{A}$ 的行是线性无关的。由线性等式和非负性约束组成的线性系统经常作为线性规划问题标准形式中的约束出现。非空凸多面体 $P$ 的一个重要性质是它们包含至少一个具有至多 $m$ 个非零元素（$m$ 是约束的数量）的向量。在这方面，一个重要的概念是*基本可行解*。

**定义 6.24（基本可行解）。** 设 $P = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{Ax} = \mathbf{b}, \mathbf{x} \geq 0\}$，其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$。假设 $\mathbf{A}$ 的行是线性无关的。那么 $\hat{\mathbf{x}}$ 是 $P$ 的一个*基本可行解*（缩写为 *bfs*），如果 $\mathbf{A}$ 中对应于 $\hat{\mathbf{x}}$ 正分量索引的列是线性无关的。

显然，由于 $\mathbf{A}$ 的列位于 $\mathbb{R}^m$ 中，因此一个基本可行解至多有 $m$ 个非零元素。

**例 6.25。** 考虑线性系统

$$\begin{aligned} x_1 + x_2 + x_3 &= 6, \\ x_2 + x_3 &= 3, \\ x_1, x_2, x_3 &\geq 0. \end{aligned}$$

该系统的一个基本可行解的例子是 $(x_1, x_2, x_3) = (3, 3, 0)$。这个向量确实是一个基本可行解，因为它满足所有约束，并且对应于正分量的列，即第 1 列和第 2 列，

$$\begin{pmatrix} 1 \\ 0 \end{pmatrix}, \begin{pmatrix} 1 \\ 1 \end{pmatrix},$$

是线性无关的。$\blacksquare$

$P$ 中存在基本可行解（假设 $P$ 非空）直接由定理 6.23 得出。

**定理 6.26。** 设 $P = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{Ax} = \mathbf{b}, \mathbf{x} \geq 0\}$，其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$。如果 $P \neq \emptyset$，那么它包含至少一个基本可行解。

**证明。** 由于 $P \neq \emptyset$，因此 $\mathbf{b} \in \text{cone}(\{\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_n\})$，其中 $\mathbf{a}_i$ 表示 $\mathbf{A}$ 的第 $i$ 列。根据锥表示定理（定理 6.23），$\mathbf{b}$ 可以表示为 $\{\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_n\}$ 中 $k$ 个线性无关向量的锥组合；即存在索引 $i_1 < i_2 < \dots < i_k$ 和 $k$ 个数 $y_{i_1}, y_{i_2}, \dots, y_{i_k} \geq 0$，使得 $\mathbf{b} = \sum_{j=1}^k y_{i_j} \mathbf{a}_{i_j}$ 且 $\mathbf{a}_{i_1}, \mathbf{a}_{i_2}, \ldots, \mathbf{a}_{i_k}$ 线性无关。记 $\bar{\mathbf{x}} = \sum_{j=1}^k y_{i_j} \mathbf{e}_{i_j}$。那么显然 $\bar{\mathbf{x}} \geq 0$，并且

$$\mathbf{A}\bar{\mathbf{x}} = \sum_{j=1}^k y_{i_j} \mathbf{A}\mathbf{e}_{i_j} = \sum_{j=1}^k y_{i_j} \mathbf{a}_{i_j} = \mathbf{b}.$$

因此，$\bar{\mathbf{x}}$ 包含在 $P$ 中，并且满足 $\mathbf{A}$ 中对应于 $\bar{\mathbf{x}}$ 正分量索引的列是线性无关的，这意味着 $P$ 包含一个基本可行解。$\square$

### 6.5 凸集的拓扑性质

我们首先证明凸集的闭包是一个凸集。

**定理 6.27（闭包下的凸性保持）。** 设 $C \subseteq \mathbb{R}^n$ 是一个凸集。那么 $\text{cl}(C)$ 是一个凸集。

**证明。** 设 $\mathbf{x}, \mathbf{y} \in \text{cl}(C)$ 且 $\lambda \in [0, 1]$。那么根据闭包集的定义，存在序列 $\{\mathbf{x}_k\}_{k \geq 0} \subseteq C$ 和 $\{\mathbf{y}_k\}_{k \geq 0} \subseteq C$，使得当 $k \to \infty$ 时 $\mathbf{x}_k \to \mathbf{x}$ 且 $\mathbf{y}_k \to \mathbf{y}$。由于 $C$ 的凸性，对于任何 $k \geq 0$，有 $\lambda \mathbf{x}_k + (1 - \lambda)\mathbf{y}_k \in C$。由于 $\lambda \mathbf{x}_k + (1 - \lambda)\mathbf{y}_k \to \lambda \mathbf{x} + (1 - \lambda)\mathbf{y}$，因此存在一个在 $C$ 中的序列收敛到 $\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}$，这意味着 $\lambda \mathbf{x} + (1 - \lambda)\mathbf{y} \in \text{cl}(C)$。$\square$

证明凸集的内部也是一个凸集更为棘手，我们需要以下技术性且非常有用的结果，称为*线段原理*。

**引理 6.28（线段原理）。** 设 $C$ 是一个凸集，并假设 $\text{int}(C) \neq \emptyset$。假设 $\mathbf{x} \in \text{int}(C)$ 且 $\mathbf{y} \in \text{cl}(C)$。那么对于任何 $\lambda \in (0, 1)$，有 $(1 - \lambda)\mathbf{x} + \lambda \mathbf{y} \in \text{int}(C)$。

**证明。** 由于 $\mathbf{x} \in \text{int}(C)$，存在 $\varepsilon > 0$ 使得 $B(\mathbf{x}, \varepsilon) \subseteq C$。设 $\mathbf{z} = (1 - \lambda)\mathbf{x} + \lambda \mathbf{y}$。为了证明 $\mathbf{z} \in \text{int}(C)$，我们将证明实际上 $B(\mathbf{z}, (1 - \lambda)\varepsilon) \subseteq C$。设 $\mathbf{w}$ 是一个满足 $\|\mathbf{w} - \mathbf{z}\| < (1 - \lambda)\varepsilon$ 的向量。由于 $\mathbf{y} \in \text{cl}(C)$，因此存在 $\mathbf{w}_1 \in C$ 使得

$$\|\mathbf{w}_1 - \mathbf{y}\| < \frac{(1 - \lambda)\varepsilon - \|\mathbf{w} - \mathbf{z}\|}{\lambda}. \tag{6.8}$$

设 $\mathbf{w}_2 = \frac{1}{1 - \lambda}(\mathbf{w} - \lambda \mathbf{w}_1)$。那么

$$\begin{aligned} \|\mathbf{w}_2 - \mathbf{x}\| &= \left\| \frac{\mathbf{w} - \lambda \mathbf{w}_1}{1 - \lambda} - \mathbf{x} \right\| \\ &= \frac{1}{1 - \lambda} \|(\mathbf{w} - \mathbf{z}) + \lambda(\mathbf{y} - \mathbf{w}_1)\| \\ &\leq \frac{1}{1 - \lambda} (\|\mathbf{w} - \mathbf{z}\| + \lambda \|\mathbf{w}_1 - \mathbf{y}\|) \\ &\overset{(6.8)}{<} \varepsilon, \end{aligned}$$

因此，由于 $B(\mathbf{x}, \varepsilon) \subseteq C$，可得 $\mathbf{w}_2 \in C$。最后，由于 $\mathbf{w} = \lambda \mathbf{w}_1 + (1 - \lambda)\mathbf{w}_2$ 且 $\mathbf{w}_1, \mathbf{w}_2 \in C$，我们有 $\mathbf{w} \in C$，线段原理得证。$\square$

线段原理的直接推论是凸集内部的凸性。

**定理 6.29（凸集内部的凸性）。** 设 $C \subseteq \mathbb{R}^n$ 是一个凸集。那么 $\text{int}(C)$ 是凸的。

**证明。** 如果 $\text{int}(C) = \emptyset$，那么定理显然成立。否则，设 $\mathbf{x}_1, \mathbf{x}_2 \in \text{int}(C)$，且 $\lambda \in (0, 1)$。那么根据线段原理，我们有 $\lambda \mathbf{x}_1 + (1-\lambda)\mathbf{x}_2 \in \text{int}(C)$，从而确立了 $\text{int}(C)$ 的凸性。$\square$

线段性质所蕴含的其他拓扑性质在下一个结果中给出。

**引理 6.30。** 设 $C$ 是一个具有非空内部的凸集。那么

- (a) $\text{cl}(\text{int}(C)) = \text{cl}(C)$,
- (b) $\text{int}(\text{cl}(C)) = \text{int}(C)$.

**证明。** (a) 显然，由于 $\text{int}(C) \subseteq C$，包含关系 $\text{cl}(\text{int}(C)) \subseteq \text{cl}(C)$ 成立。为了证明相反方向，设 $\mathbf{x} \in \text{cl}(C)$ 且 $\mathbf{y} \in \text{int}(C)$。那么根据线段原理，对于任何 $k \geq 1$，有 $\mathbf{x}_k = \frac{1}{k}\mathbf{y} + (1-\frac{1}{k})\mathbf{x} \in \text{int}(C)$。由于 $\mathbf{x}$ 是序列 $\{\mathbf{x}_k\}_{k \geq 1} \subseteq \text{int}(C)$ 的极限，因此 $\mathbf{x} \in \text{cl}(\text{int}(C))$。

(b) 包含关系 $\text{int}(C) \subseteq \text{int}(\text{cl}(C))$ 直接由 $C \subseteq \text{cl}(C)$ 得出。为了证明相反的包含关系，我们取 $\mathbf{x} \in \text{int}(\text{cl}(C))$ 并证明 $\mathbf{x} \in \text{int}(C)$。由于 $\mathbf{x} \in \text{int}(\text{cl}(C))$，存在 $\epsilon > 0$ 使得 $B(\mathbf{x}, \epsilon) \subseteq \text{cl}(C)$。设 $\mathbf{y} \in \text{int}(C)$。如果 $\mathbf{y} = \mathbf{x}$，那么结果得证。否则，定义

$$\mathbf{z} = \mathbf{x} + \alpha(\mathbf{x} - \mathbf{y}),$$

其中 $\alpha = \frac{\epsilon}{2\|\mathbf{x}-\mathbf{y}\|}$。由于 $\|\mathbf{z}-\mathbf{x}\| = \frac{\epsilon}{2}$，因此 $\mathbf{z} \in \text{cl}(C)$。因此，根据线段原理，对于任何 $\lambda \in [0, 1)$，特别是对于 $\lambda = \lambda_\alpha = \frac{1}{1+\alpha}$，有 $(1-\lambda)\mathbf{y} + \lambda \mathbf{z} \in \text{int}(C)$。注意到 $(1-\lambda_\alpha)\mathbf{y} + \lambda_\alpha \mathbf{z} = \mathbf{x}$，我们得出结论 $\mathbf{x} \in \text{int}(C)$。$\square$

一般来说，闭集的凸包不一定是闭集。一个经典的例子是闭集

$$S = \{(0, 0)^T\} \cup \{(x, y)^T : xy \geq 1, x \geq 0, y \geq 0\},$$

其凸包由集合

$$\text{conv}(S) = \{(0, 0)^T\} \cup \mathbb{R}^2_{++},$$

给出，它既不是闭集也不是开集。然而，如果集合是紧致的，那么凸包运算保持闭性。如下一个结果的证明所示，这个非平凡的事实源于卡拉西奥多里定理。

**命题 6.31（紧致集凸包的闭性）。** 设 $S \subseteq \mathbb{R}^n$ 是一个紧致集。那么 $\text{conv}(S)$ 是紧致的。

**证明。** 为了证明 $\text{conv}(S)$ 的有界性，注意由于 $S$ 是紧致的，存在 $M > 0$ 使得对于任何 $\mathbf{x} \in S$ 有 $\|\mathbf{x}\| \leq M$。现在，设 $\mathbf{y} \in \text{conv}(S)$。那么根据卡拉西奥多里定理，存在 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_{n+1} \in S$ 和 $\lambda \in \Delta_{n+1}$ 使得 $\mathbf{y} = \sum_{i=1}^{n+1} \lambda_i \mathbf{x}_i$，因此

$$\|\mathbf{y}\| = \left\|\sum_{i=1}^{n+1} \lambda_i \mathbf{x}_i\right\| \leq \sum_{i=1}^{n+1} \lambda_i \|\mathbf{x}_i\| \leq M \sum_{i=1}^{n+1} \lambda_i = M,$$

建立 conv(S) 的有界性。为证明 conv(S) 的闭性，设 {y_k}_{k>=1} ⊆ conv(S) 是 conv(S) 中的一个向量序列，且收敛于 y ∈ R^n。我们的目标是证明 y ∈ conv(S)。根据卡拉西奥多里定理，对于任意 k ≥ 1，存在向量 x_1^k, x_2^k, ..., x_{n+1}^k ∈ S 和 λ^k ∈ Δ_{n+1}，使得

y_k = ∑_{i=1}^{n+1} λ_i^k x_i^k. (6.9)

由 S 和 Δ_{n+1} 的紧性可知，序列 {(λ^k, x_1^k, x_2^k, ..., x_{n+1}^k)}_{k>=1} 存在收敛子列 {(λ^{k_j}, x_1^{k_j}, x_2^{k_j}, ..., x_{n+1}^{k_j})}_{j>=1}，其极限记为

(λ, x_1, x_2, ..., x_{n+1})

其中 λ ∈ Δ_{n+1}，x_1, x_2, ..., x_{n+1} ∈ S。在等式

y_{k_j} = ∑_{i=1}^{n+1} λ_i^{k_j} x_i^{k_j}

中令 j → ∞ 取极限，我们得到

y = ∑_{i=1}^{n+1} λ_i x_i,

这意味着 y ∈ conv(S)，证毕。□

另一个看似简单但实际上需要锥表示定理的拓扑结果是有限点集的锥包的闭性。

**引理 6.32（有限点集锥包的闭性）。** 设 a_1, a_2, ..., a_k ∈ R^n。则 cone({a_1, a_2, ..., a_k}) 是闭集。

**证明。** 根据锥表示定理，cone({a_1, a_2, ..., a_k}) 中的每个元素都可以表示为 {a_1, a_2, ..., a_k} 的某个线性无关子集的锥组合。因此，如果 S_1, S_2, ..., S_N 是 {a_1, a_2, ..., a_k} 的所有由线性无关向量组成的子集，那么

cone({a_1, a_2, ..., a_k}) = ∪_{i=1}^N cone(S_i).

只需证明对于任意 i ∈ {1, 2, ..., N}，cone(S_i) 是闭集即可。事实上，设 i ∈ {1, 2, ..., N}。则

S_i = {b_1, b_2, ..., b_m}

其中 b_1, b_2, ..., b_m 是线性无关向量。我们可以将 cone(S_i) 写为

cone(S_i) = {By : y ∈ R^m_+},

其中 B 是以 b_1, b_2, ..., b_m 为列的矩阵。假设对于所有 k ≥ 1，x_k ∈ cone(S_i) 且 x_k → x̄。我们需要证明 x̄ ∈ cone(S_i)。由于 x_k ∈ cone(S_i)，因此存在 y_k ∈ R^m_+ 使得

x_k = By_k. (6.10)

因此，利用 B 的列线性无关这一事实，我们可以推导出

y_k = (B^T B)^{-1} B^T x_k.

在上式中令 k → ∞ 取极限，我们得到 y_k → ȳ，其中 ȳ = (B^T B)^{-1} B^T x̄，并且由于对于所有 k，y_k ∈ R^m_+，我们也有 ȳ ∈ R^m_+。因此，在 (6.10) 中取极限，我们得出 x̄ = Bȳ 且 ȳ ∈ R^m_+，从而 x̄ ∈ cone(S_i)。□

### 6.6 极点

**定义 6.33（极点）。** *设 S ⊆ R^n 是一个凸集。点 x ∈ S 被称为 S 的**极点**，如果不存在 x_1, x_2 ∈ S (x_1 ≠ x_2) 和 λ ∈ (0, 1)，使得 x = λx_1 + (1-λ)x_2。*

也就是说，极点是集合中不能表示为 S 中两个不同点的非平凡凸组合的点。极点集记为 ext(S)。凸多面体的极点集由其所有顶点组成；例如，参见图 6.5。

![](img/1c0463bdf4b5518c41bce363910ad9b5_139_0.png)

**图 6.5。** *阴影区域是凸集 S = conv{x_1, x_2, x_3, x_4}，其中 x_1 = (2, -1)^T, x_2 = (1, 3)^T, x_3 = (-1, 2)^T, x_4 = (1, 1)^T。极点集为 ext(S) = {x_1, x_2, x_3}。*

我们可以完全刻画形如 P = {x ∈ R^n : Ax = b, x ≥ 0} 的凸多面体的极点，其中 A ∈ R^{m × n} 的行线性无关，b ∈ R^m。回顾（参见第 6.4 节），如果 A 中对应于 x̄ 正分量的列是线性无关的，则 x̄ 被称为 P 的基本可行解。第 6.4 节已证明，如果 P 非空，则它至少有一个基本可行解。有趣的是，P 的极点恰好是 P 的基本可行解，这意味着 A 中对应于正变量的列的线性无关性是极点的代数刻画。

**定理 6.34（极点与基本可行解的等价性）。** *设 P = {x ∈ R^n : Ax = b, x ≥ 0}，其中 A ∈ R^{m × n} 的行线性无关，b ∈ R^m。则 x̄ 是 P 的基本可行解当且仅当它是 P 的极点。*

**证明。** *假设 x̄ 是一个基本可行解，并不失一般性地假设其前 k 个分量为正，其余分量为零：x̄_1 > 0, x̄_2 > 0, ..., x̄_k > 0, x̄_{k+1} = x̄_{k+2} = ... = x̄_n = 0。由于 x̄ 是基本可行解，A 的前 k 列（记为 a_1, a_2, ..., a_k）是线性无关的。假设矛盾地，x̄ ∉ ext(P)。则存在两个不同的向量 y, z ∈ P 和 λ ∈ (0, 1) 使得 x̄ = λy + (1-λ)z。结合 y, z ≥ 0 这一事实，我们可以得出 y 和 z 的最后 n-k 个变量为零。*

因此我们可以写出

$$\sum_{i=1}^{k} y_i \mathbf{a}_i = \mathbf{b},$$
$$\sum_{i=1}^{k} z_i \mathbf{a}_i = \mathbf{b}.$$

将第一个等式减去第二个等式，我们得到

$$\sum_{i=1}^{k} (y_i - z_i) \mathbf{a}_i = 0,$$

并且由于 y ≠ z，我们得出向量 a_1, a_2, ..., a_k 线性相关，这与它们线性无关的假设矛盾。为了证明反方向，假设 x̃ ∈ P 是一个极点，并矛盾地假设 x̃ 不是基本可行解。这意味着对应于正分量的列是线性相关的。不失一般性，让我们假设正变量恰好是前 k 个分量。前 k 列的线性相关意味着存在一个非零向量 y ∈ R^k 使得

$$\sum_{i=1}^{k} y_i \mathbf{a}_i = 0.$$

上述恒等式也可以写为 Aỹ = 0，其中 ỹ = (y, 0_{n-k})。由于 x̃ 的前 k 个分量为正，因此存在一个 ε > 0 使得 x_1 = x̃ + ε ỹ ≥ 0 且 x_2 = x̃ - ε ỹ ≥ 0。此外，Ax_1 = Ax̃ + ε Aỹ = b + ε · 0 = b，类似地 Ax_2 = b。因此我们得出 x_1, x_2 ∈ P；由于 ỹ 不是零向量，这两个向量不同，最后，x̃ = (1/2)x_1 + (1/2)x_2，这与 x̃ 是极点的假设矛盾。□

我们以一个非常重要且著名的定理——克雷因-米尔曼定理——来结束本节，该定理指出紧凸集是其极点的凸包。我们将不加证明地陈述此定理。

**定理 6.35（克雷因-米尔曼）。** 设 S ⊆ R^n 是一个紧凸集。则
$$S = \text{conv}(\text{ext}(S)).$$

### 习题

- 6.1. 证明定理 6.8。
- 6.2. 给出两个凸集 C_1, C_2 的例子，使得它们的并集 C_1 ∪ C_2 不是凸集。
- 6.3. 证明以下集合不是凸集：
$$S = \{\mathbf{x} \in \mathbb{R}^2 : x_1^2 - x_2^2 + x_1 + x_2 \leq 4\}.$$
- 6.4. 证明以下集合不是凸集：
$$S = \{\mathbf{x} \in \mathbb{R}^2 : 3x_1^2 + x_2^2 + 4x_1x_2 - x_1 + 4x_2 \leq 10\}.$$

6.5. (•) 证明
$$\text{conv}\{\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_1, -\mathbf{e}_2\} = \{\mathbf{x} \in \mathbb{R}^2 : |x_1| + |x_2| \leq 1\},$$
其中 $\mathbf{e}_1 = (1, 0)^T, \mathbf{e}_2 = (0, 1)^T$。

6.6. (•) 设 $K$ 是一个凸的、有界的、且对称$^4$的集合，满足 $0 \in \text{int}(K)$。定义闵可夫斯基泛函为
$$p(\mathbf{x}) = \inf\left\{\lambda > 0 : \frac{\mathbf{x}}{\lambda} \in K\right\}, \quad \mathbf{x} \in \mathbb{R}^n.$$
证明 $p(\cdot)$ 是一个范数。

6.7. 证明凸包的以下性质：
(i) 若 $S \subseteq T$，则 $\text{conv}(S) \subseteq \text{conv}(T)$。
(ii) 对于任意 $S \subseteq \mathbb{R}^n$，恒等式 $\text{conv}(\text{conv}(S)) = \text{conv}(S)$ 成立。
(iii) 对于任意 $S_1, S_2 \subseteq \mathbb{R}^n$，以下等式成立：
$$\text{conv}(S_1 + S_2) = \text{conv}(S_1) + \text{conv}(S_2).$$

6.8. 设 $\mathbf{u}_1, \mathbf{u}_2, \mathbf{w}_1, \mathbf{w}_2 \in \mathbb{R}^n$。证明
$$\text{conv}(\{\mathbf{u}_1, \mathbf{u}_2\}) + \text{conv}(\{\mathbf{w}_1, \mathbf{w}_2\}) = \text{conv}(\{\mathbf{u}_1 + \mathbf{w}_1, \mathbf{u}_1 + \mathbf{w}_2, \mathbf{u}_2 + \mathbf{w}_1, \mathbf{u}_2 + \mathbf{w}_2\}).$$

6.9. (•) 设 $C$ 是一个凸集。证明 $\text{cone}(C)$ 是一个凸集。

6.10. 证明集合
$$S = \{(x_1, x_2) : (x_1 - 1)^2 + x_2^2 = 1\}$$
的锥包是集合
$$\{(x_1, x_2) : x_1 > 0\} \cup \{(0, 0)\}.$$
**注：** 这是一个说明闭集的锥包不一定是闭集的例子。

6.11. 证明集合
$$C = \{\mathbf{x} \in \mathbb{R}^2 : x_1 x_2 \geq 1, x_1 \geq 0, x_2 \geq 0\}$$
是闭的且凸的。证明集合
$$D = \{x \in \mathbb{R} : (x, y) \in C \text{ 对于某个 } y\}$$
是凸的但不是闭的。

6.12. (o) 向量 $\mathbf{w} = (1, 1.2, 0.6)^T$ 可以写成凸组合 $\mathbf{w} = \frac{1}{5}\mathbf{x}_1 + \frac{1}{5}\mathbf{x}_2 + \frac{1}{5}\mathbf{x}_3 + \frac{1}{5}\mathbf{x}_4 + \frac{1}{5}\mathbf{x}_5$，其中
$$\mathbf{x}_1 = \begin{pmatrix} 1 \\ 2 \\ -1 \end{pmatrix}, \mathbf{x}_2 = \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}, \mathbf{x}_3 = \begin{pmatrix} 0 \\ 2 \\ 3 \end{pmatrix}, \mathbf{x}_4 = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \mathbf{x}_5 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}.$$
使用卡拉西奥多里定理证明中描述的方法，明确写出向量 $\mathbf{w}$ 作为五个向量 $\mathbf{x}_1, \mathbf{x}_2, \mathbf{x}_3, \mathbf{x}_4, \mathbf{x}_5$ 中四个向量的凸组合的**两种**表示。

6.13. (o) 设 $\mathbf{a}, \mathbf{b} \in \mathbb{R}^n (\mathbf{a} \neq \mathbf{b})$。对于 $\mu$ 的哪些值，集合
$$S_{\mu} = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{a}\| \leq \mu \|\mathbf{x} - \mathbf{b}\|\}$$
是凸的？

6.14. 设 $C \subseteq \mathbb{R}^n$ 是一个非空凸集。对于每个 $\mathbf{x} \in C$，定义 $C$ 在 $\mathbf{x}$ 处的*法锥*为
$$N_C(\mathbf{x}) = \{\mathbf{w} \in \mathbb{R}^n : \langle \mathbf{w}, \mathbf{y} - \mathbf{x} \rangle \leq 0 \text{ 对所有 } \mathbf{y} \in C\},$$
并且当 $\mathbf{x} \notin C$ 时定义 $N_C(\mathbf{x}) = \emptyset$。证明 $N_C(\mathbf{x})$ 是一个闭凸锥。

6.15. 设 $C \subseteq \mathbb{R}^n$ 是一个锥。**对偶锥**定义为
$$C^* = \{\mathbf{y} \in \mathbb{R}^n : \langle \mathbf{y}, \mathbf{x} \rangle \geq 0 \text{ 对所有 } \mathbf{x} \in C\}.$$
(i) 证明 $C^*$ 是一个闭凸锥（即使 $C$ 是非凸的）。
(ii) 证明如果 $C_1, C_2$ 是满足 $C_1 \subseteq C_2$ 的锥，则 $C_2^* \subseteq C_1^*$。
(iii) 证明 $(L^n)^* = L^n$。
(iv) 证明 $K = \left\{\begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} : \|\mathbf{x}\|_1 \leq t\right\}$ 的对偶锥是
$$K^* = \left\{\begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} : \|\mathbf{x}\|_{\infty} \leq t\right\}.$$

6.16. 如果一个锥 $K$ 不包含任何直线，则称其为*尖的*，即 $\mathbf{x}, -\mathbf{x} \in K \Rightarrow \mathbf{x} = \mathbf{0}$。证明如果 $K$ 有非空内部，则 $K^*$ 是尖的。

6.17. 证明开集 $S \subseteq \mathbb{R}^n$ 的凸包是开的。

6.18. 设 $S \subseteq \mathbb{R}^n$。$S$ 的极集定义为
$$S^\circ = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{y}^T \mathbf{x} \leq 1 \text{ 对所有 } \mathbf{x} \in S\}.$$
(i) 证明 $S^\circ$ 是闭的且凸的。
(ii) 求 $B_2[0, 1] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_2 \leq 1\}$，$B_1[0, 1] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_1 \leq 1\}$，$B_{\infty}[0, 1] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_{\infty} \leq 1\}$ 和 $\Delta_n$ 的极集。

6.19. 设 $C \subseteq \mathbb{R}^n$ 是一个闭凸锥。证明以下两个命题是等价的。
(i) 存在两个不同的向量 $\mathbf{x}_1, \mathbf{x}_2 \in C$，使得对于所有 $\alpha \in \mathbb{R}$，$\alpha \mathbf{x}_1 + (1 - \alpha)\mathbf{x}_2 \in C$。
(ii) 存在 $\mathbf{x} \neq \mathbf{0}$，使得 $\mathbf{x}, -\mathbf{x} \in C$。

6.20. 设 $C \subseteq \mathbb{R}^n$ 且 $\alpha, \beta \in \mathbb{R}$。证明以下结论。
(i) $(\alpha + \beta)C \subseteq \alpha C + \beta C$。
(ii) 如果进一步有 $\alpha, \beta \geq 0$ 且 $C$ 是凸的，则 $(\alpha + \beta)C = \alpha C + \beta C$。

6.21. 设 $C \subseteq \mathbb{R}^n$ 是一个具有非空内部的紧凸集。证明 $\text{bd}(C)$ 不是一个凸集。

6.22. 设 $A, B \subseteq \mathbb{R}^n$ 是两个非空集合。证明以下结论：
(i) $\text{conv}(A) \cup \text{conv}(B) \subseteq \text{conv}(A \cup B)$。
(ii) $\text{conv}(A \cap B) \subseteq \text{conv}(A) \cap \text{conv}(B)$。

6.23. 设 $T$ 是一个非空集合。证明 $\text{cone}(\text{conv}(T)) = \text{cone}(T)$。

6.24. 设 $T$ 是一个非空凸集。证明 $\mathbf{x} \in \text{cone}(T)$ 当且仅当存在某个 $\lambda \geq 0$ 和 $\mathbf{y} \in T$ 使得 $\mathbf{x} = \lambda \mathbf{y}$。

6.25. (●) 考虑优化问题
$$(P_a) \quad \min\{\mathbf{a}^T\mathbf{x} : \mathbf{x} \in S\},$$
其中 $S \subseteq \mathbb{R}^n$。设 $\mathbf{x}^* \in S$，并设 $K \subseteq \mathbb{R}^n$ 是所有使得 $\mathbf{x}^*$ 是 $(P_a)$ 的最优解的向量 $\mathbf{a}$ 的集合。证明 $K$ 是一个凸锥。

6.26. 证明引理 6.20。

6.27. (●) 证明引理 6.22。

6.28. (○) 求以下系统的所有基本可行解
$$-4x_2 + x_3 = 6,$$
$$2x_1 - 2x_2 - x_4 = 1,$$
$$x_1, x_2, x_3, x_4 \geq 0.$$

6.29. 设 $S$ 是一个凸集。证明 $\mathbf{x} \in S$ 是 $S$ 的极点当且仅当 $S \setminus \{\mathbf{x}\}$ 是凸的。

6.30. 对于以下每个集合，指出相应的极点：
(i) $\{\mathbf{x} : \mathbf{e}^T\mathbf{x} \leq 1, \mathbf{x} \geq 0\}$。
(ii) $B[\mathbf{c}, r]$，其中 $\mathbf{c} \in \mathbb{R}^n$ 且 $r > 0$。
(iii) $\{(x_1, x_2)^T : 9x_1^2 + 16x_2^2 + 24x_1x_2 - 6x_1 - 8x_2 + 1 \leq 0, x_1 \geq 0, x_2 \geq 0\}$。

6.31. (●) 设 $S = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_\infty \leq 1\}$。证明
$$\text{ext}(S) = \{\mathbf{x} \in \mathbb{R}^n : x_i^2 = 1, i = 1, 2, \dots, n\}.$$

6.32. 设 $S = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_2 \leq 1\}$。证明
$$\text{ext}(S) = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_2 = 1\}.$$

6.33. 设 $S = \{\mathbf{x} : \|\mathbf{x}\|_1 \leq 1\}$。证明
$$\text{ext}(S) = \{\pm \mathbf{e}_i : i = 1, 2, \dots, n\}.$$

6.34. (●) 证明 $\text{ext}(\Delta_n) = \{\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n\}$。

6.35. 设 $X_i \subseteq \mathbb{R}^{n_i}, i = 1, 2, \dots, k$，是凸集。证明
$$\text{ext}(X_1 \times X_2 \times \cdots \times X_k) = \text{ext}(X_1) \times \text{ext}(X_2) \times \cdots \times \text{ext}(X_k).$$

6.36. (●) 对于集合 $S \subseteq \mathbb{R}^n$ 和矩阵 $\mathbf{B} \in \mathbb{R}^{m \times n}$，集合 $\mathbf{B}(S)$ 定义为 $\mathbf{B}(S) \equiv \{\mathbf{Bx} : \mathbf{x} \in S\}$。设 $C \subseteq \mathbb{R}^n$ 是闭凸集，且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。证明以下结论。
(i) 如果 $C$ 是紧的，则 $\text{ext}(\mathbf{A}(C)) \subseteq \mathbf{A}(\text{ext}(C))$。
(ii) 如果 $\mathbf{A}$ 具有满列秩，则 $\text{ext}(\mathbf{A}(C)) = \mathbf{A}(\text{ext}(C))$。

### 部分问题的完整解答与最终答案

6.5. 我们首先证明 $\text{conv}(\{\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_1, -\mathbf{e}_2\}) \subseteq \{\mathbf{x} \in \mathbb{R}^2 : |x_1| + |x_2| \leq 1\}$。设 $\mathbf{x} \in \text{conv}(\{\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_1, -\mathbf{e}_2\})$。则存在 $\lambda \in \Delta_4$ 使得
$$\mathbf{x} = \lambda_1\mathbf{e}_1 + \lambda_2\mathbf{e}_2 - \lambda_3\mathbf{e}_1 - \lambda_4\mathbf{e}_2 = (\lambda_1 - \lambda_3, \lambda_2 - \lambda_4)^T.$$

因此，$|x_1| + |x_2| = |\lambda_1 - \lambda_3| + |\lambda_2 - \lambda_4| \leq |\lambda_1| + |\lambda_2| + |\lambda_3| + |\lambda_4| = 1$。
为证明反方向，假设 $\mathbf{x} \in \mathbb{R}^2$ 满足 $|x_1| + |x_2| \leq 1$。那么我们可以写成
$$x_1 = [x_1]_+ - [x_1]_-, \quad x_2 = [x_2]_+ - [x_2]_-, \tag{*}$$
其中对于一个数 $\alpha \in \mathbb{R}$，我们定义 $[\alpha]_+ = \max\{\alpha, 0\}$ 和 $[\alpha]_- = -\min\{\alpha, 0\}$。显然，$[x_1]_+, [x_1]_-, [x_2]_+, [x_2]_- \geq 0$ 并且
$$|x_1| = [x_1]_+ + [x_1]_-, \quad |x_2| = [x_2]_+ + [x_2]_-.$$
因此，$[x_1]_+ + [x_1]_- + [x_2]_+ + [x_2]_- \leq 1$。此外，由 (*) 式，
$$\mathbf{x} = x_1 \mathbf{e}_1 + x_2 \mathbf{e}_2 = [x_1]_+ \mathbf{e}_1 + [x_1]_- (-\mathbf{e}_1) + [x_2]_+ \mathbf{e}_2 + [x_2]_- (-\mathbf{e}_2).$$
定义
$$\lambda_1 = [x_1]_+ + \frac{1 - ([x_1]_+ + [x_1]_- + [x_2]_+ + [x_2]_-)}{2}, \quad \lambda_2 = [x_2]_+,$$
$$\lambda_3 = [x_1]_- + \frac{1 - ([x_1]_+ + [x_1]_- + [x_2]_+ + [x_2]_-)}{2}, \quad \lambda_4 = [x_2]_-.$$
那么 $\mathbf{x} = \lambda_1 \mathbf{e}_1 + \lambda_2 \mathbf{e}_2 + \lambda_3 (-\mathbf{e}_1) + \lambda_4 (-\mathbf{e}_2)$，其中 $\lambda \in \Delta_4$，因此 $\mathbf{x} \in \text{conv}(\{\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_1, -\mathbf{e}_2\})$。

#### 6.6. 非负性。

设 $\mathbf{x} \in \mathbb{R}^n$。要证明 $p(\mathbf{x}) \geq 0$，只需证明集合 $S_{\mathbf{x}} \equiv \{\lambda > 0 : \frac{\mathbf{x}}{\lambda} \in K\}$ 非空即可。事实上，如果 $\mathbf{x} = 0$，结论是显然的；否则，如果 $\mathbf{x} \neq 0$，我们可以由断言 $0 \in \text{int}(K)$ 推出存在 $\varepsilon > 0$ 使得 $B[0, \varepsilon] \subseteq K$。因此，对于 $\lambda = \frac{\|\mathbf{x}\|}{\varepsilon}$，有 $\frac{\mathbf{x}}{\lambda} \in K$，从而集合 $S_{\mathbf{x}}$ 非空。
现在我们需要证明 $p(\mathbf{x}) = 0$ 当且仅当 $\mathbf{x} = 0$。由关系 $S_0 = \mathbb{R}_{++}$ 可知 $p(0) = 0$。假设 $\mathbf{x} \neq 0$。那么由 $K$ 的有界性可知，存在 $\beta > 0$ 使得对所有 $\lambda < \beta$，有 $\frac{\mathbf{x}}{\lambda} \notin K$。这意味着 $p(\mathbf{x}) \geq \beta > 0$。

#### 正齐次性。

设 $\mathbf{x} \in \mathbb{R}^n$ 且 $\alpha \in \mathbb{R}$。我们将证明 $p(\alpha \mathbf{x}) = |\alpha| p(\mathbf{x})$。当 $\alpha = 0$ 时，由于 $p(0) = 0$，结论显然成立。假设 $\alpha > 0$。那么
$$p(\alpha \mathbf{x}) = \inf \left\{ \lambda > 0 : \frac{\alpha \mathbf{x}}{\lambda} \in K \right\} \stackrel{\lambda = \alpha \mu}{=} \inf \left\{ \alpha \mu > 0 : \frac{\alpha \mathbf{x}}{\alpha \mu} \in K \right\}$$
$$= \alpha \inf \left\{ \mu > 0 : \frac{\mathbf{x}}{\mu} \in K \right\} = \alpha p(\mathbf{x}).$$
如果 $\alpha < 0$，那么由 $K$ 的对称性，
$$p(\alpha \mathbf{x}) = \inf \left\{ \lambda > 0 : \frac{\alpha \mathbf{x}}{\lambda} \in K \right\} = \inf \left\{ \lambda > 0 : \frac{-\alpha \mathbf{x}}{\lambda} \in K \right\} = p(-\alpha \mathbf{x}) = -\alpha p(\mathbf{x}),$$
在任何情况下，我们都得到 $p(\alpha \mathbf{x}) = |\alpha| p(\mathbf{x})$。

#### 三角不等式。

当其中一个（或多个）向量是零向量时，该不等式显然成立，因为 $p(\mathbf{x} + 0) = p(\mathbf{x}) = p(\mathbf{x}) + p(0)$。设 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 是非零向量。那么存在正序列 $\{\lambda_k\}_{k \geq 1}$，$\{\mu_k\}_{k \geq 1}$ 使得当 $k \to \infty$ 时 $\lambda_k \to p(\mathbf{x})$ 且 $\mu_k \to p(\mathbf{y})$，并且对任意 $k$，有 $\frac{\mathbf{x}}{\lambda_k}, \frac{\mathbf{y}}{\mu_k} \in K$。因此，由 $K$ 的凸性，我们有
$$\frac{\mathbf{x} + \mathbf{y}}{\lambda_k + \mu_k} = \frac{\lambda_k}{\lambda_k + \mu_k} \frac{\mathbf{x}}{\lambda_k} + \frac{\mu_k}{\lambda_k + \mu_k} \frac{\mathbf{y}}{\mu_k} \in K,$$
因此 $p(\mathbf{x} + \mathbf{y}) \leq \lambda_k + \mu_k$。在最后一个不等式中取极限 $k \to \infty$，我们得到 $p(\mathbf{x} + \mathbf{y}) \leq p(\mathbf{x}) + p(\mathbf{y})$。

### 练习

6.9. 为证明 cone(C) 是凸的，取 x, y ∈ C 和 λ ∈ [0, 1]。由 cone(C) 的定义可知，存在正整数 k, l，向量 x₁, x₂, ..., xₖ ∈ C，y₁, y₂, ..., yₗ ∈ C 以及 λ ∈ ℝᵏ₊，μ ∈ ℝˡ₊ 使得 x = Σᵢ₌₁ᵏ λᵢxᵢ，y = Σⱼ₌₁ˡ μⱼyⱼ。因此，

λx + (1 - λ)y = Σᵢ₌₁ᵏ λλᵢxᵢ + Σⱼ₌₁ˡ (1 - λ)μⱼyⱼ,

因此 λx + (1 - λ)y 是来自 C 的向量的锥组合；因此，λx + (1 - λ)y ∈ cone(C)。

6.12. 仅有的两种可能表示是 w = 0.36x₁ + 0.24x₂ + 0.24x₃ + 0.16x₄ 和 w = 0.15x₂ + 0.15x₃ + 0.25x₄ + 0.45x₅。

6.13. 当且仅当 μ ≤ 1 时是凸的。

6.25. 为证明 K 是一个凸锥，我们需要证明引理 6.15 中的性质 A 和 B。为建立性质 A，取 a₁, a₂ ∈ K。那么 x* 是 (Pₐ₁) 和 (Pₐ₂) 的最优解。因此，对于任意 x ∈ S，我们有 a₁ᵀx ≥ a₁ᵀx* 且 a₂ᵀx ≥ a₂ᵀx*。因此，对所有 x ∈ S，有 (a₁ + a₂)ᵀx ≥ (a₁ + a₂)ᵀx*，因此 x* 是 (Pₐ₁₊ₐ₂) 的最优解，所以 a₁ + a₂ ∈ K。为证明性质 B，取 a ∈ K 且 λ ≥ 0。向量 x* 是 (Pₐ) 的最优解，这很容易推出它是问题 (Pₗₐ) 的最优解，意味着 λa ∈ K。

6.27. 设 S ⊆ ℝⁿ，并假设 S ⊆ T，其中 T 是一个凸锥。我们将证明 cone(S) ⊆ T。事实上，设 x ∈ cone(S)。那么存在 x₁, x₂, ..., xₖ ∈ S 和 λ₁, λ₂, ..., λₖ ≥ 0 使得 x = Σᵢ₌₁ᵏ λᵢxᵢ。由于 S ⊆ T，因此 x₁, x₂, ..., xₖ ∈ T，并且由于 T 是一个凸锥，所以 x = Σᵢ₌₁ᵏ λᵢxᵢ ∈ T。

6.28. 唯一的基本可行解是 (x₁, x₂, x₃, x₄) = (0.5, 0, 6, 0)。

6.31. (ext(S) ⊆ {-1, 1}ⁿ)。设 x ∈ ext(S)。为证明 x ∈ {-1, 1}ⁿ，假设存在某个索引 i 使得 -1 < xᵢ < 1。那么存在 ε > 0 使得 x + εeᵢ, x - εeᵢ ∈ S。由于 x = ½(x + εeᵢ) + ½(x - εeᵢ)，因此 x 不是极点，这与我们假设 x ∈ ext(S) 矛盾。我们得出结论 x ∈ {-1, 1}ⁿ。({-1, 1}ⁿ ⊆ ext(S))。假设 x ∈ {-1, 1}ⁿ。为证明 x ∈ ext(S)，假设存在不同的向量 y, z ∈ S 和 λ ∈ (0, 1) 使得 x = λy + (1 - λ)z。因此，由于对于任意 i = 1, 2, ..., n，我们有 xᵢ = λyᵢ + (1 - λ)zᵢ，并且 xᵢ ∈ {-1, 1}，-1 ≤ yᵢ, zᵢ ≤ 1，我们得到 yᵢ = zᵢ = xᵢ，这意味着 y = z = x，这与假设 y ≠ z 矛盾。我们得出结论 x ∈ ext(S)。

6.34. 假设 x ∈ Δₙ 不是单位向量。那么存在 i ≠ j 使得 0 < xᵢ, xⱼ < 1。取 ε > 0 使得 xᵢ - ε, xⱼ - ε > 0 且 xᵢ + ε, xⱼ + ε < 1。定义向量 y 和 z 为

yₖ = { xₖ, k ≠ i, j; xᵢ - ε, k = i; xⱼ + ε, k = j, zₖ = { xₖ, k ≠ i, j; xᵢ + ε, k = i; xⱼ - ε, k = j, k = 1, 2, ..., n.

那么 y, z ∈ Δₙ 是不同的，并且 x = ½y + ½z，表明 x 不是极点。设 i ∈ {1, 2, ..., n}。为证明 eᵢ 是极点，假设 eᵢ = λx + (1 - λ)y，其中 λ ∈ (0, 1) 且 x, y ∈ Δₙ。那么 x 和 y 中所有不同于 i 的分量必须为零，这意味着 x = y = eᵢ，表明 eᵢ 确实是 Δₙ 的极点。

6.36. (i) 假设 $\mathbf{y} \in \operatorname{ext}(\mathbf{A}(C))$。那么特别地，$\mathbf{y} \in \mathbf{A}(C)$，因此存在 $\mathbf{x} \in C$ 使得 $\mathbf{y} = \mathbf{A}\mathbf{x}$。由于 $C$ 是紧致且凸的，由 Krein-Milman 定理可知 $C = \operatorname{conv}(\operatorname{ext}(C))$。因此，存在 $\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_k \in \operatorname{ext}(C)$ 和 $\lambda \in \Delta_k$ 使得 $\mathbf{x} = \sum_{i=1}^k \lambda_i \mathbf{x}_i$。如果对于某个 $i \in \{1, 2, \ldots, k\}$ 有 $\lambda_i = 1$，那么 $\mathbf{x} = \mathbf{x}_i \in \operatorname{ext}(C)$，我们就完成了。假设对于所有 $i \in \{1, 2, \ldots, k\}$ 有 $\lambda_i \in (0, 1)$。那么 $\mathbf{x} = \lambda_1 \mathbf{x}_1 + (1 - \lambda_1) \sum_{i=2}^k \frac{\lambda_i}{1 - \lambda_1} \mathbf{x}_i$。因此，

$$\mathbf{x} = \lambda_1 \mathbf{x}_1 + (1 - \lambda) \mathbf{v},$$

其中 $\mathbf{x}_1, \mathbf{v} \in C$，$\lambda_1 \in (0, 1)$。在上述等式两边左乘 $\mathbf{A}$，我们得到 $\mathbf{A}\mathbf{x} = \lambda_1 \mathbf{A}\mathbf{x}_1 + (1 - \lambda_1) \mathbf{A}\mathbf{v}$。最后，由于 $\mathbf{y} \in \operatorname{ext}(\mathbf{A}(C))$，因此 $\mathbf{A}\mathbf{x} = \mathbf{A}\mathbf{x}_1 = \mathbf{A}\mathbf{v}$，从而 $\mathbf{y} = \mathbf{A}\mathbf{x} = \mathbf{A}\mathbf{x}_1 \in \mathbf{A}(\operatorname{ext}(C))$。

(ii) $[\operatorname{ext}(\mathbf{A}(C)) \subseteq \mathbf{A}(\operatorname{ext}(C))]$ 假设 $\mathbf{y} \in \operatorname{ext}(\mathbf{A}(C))$。那么由于特别地 $\mathbf{y} \in \mathbf{A}(C)$，因此存在 $\mathbf{x} \in C$ 使得 $\mathbf{y} = \mathbf{A}\mathbf{x}$。我们将证明 $\mathbf{x} \in \operatorname{ext}(C)$，这将证明关系 $\mathbf{y} \in \mathbf{A}(\operatorname{ext}(C))$。为证明 $\mathbf{x} \in \operatorname{ext}(C)$，假设 $\mathbf{x} = \lambda \mathbf{x}_1 + (1 - \lambda) \mathbf{x}_2$，其中 $\mathbf{x}_1, \mathbf{x}_2 \in C$ 且 $\lambda \in (0, 1)$。那么 $\mathbf{A}\mathbf{x} = \lambda \mathbf{A}\mathbf{x}_1 + (1 - \lambda) \mathbf{A}\mathbf{x}_2$，但由于 $\mathbf{A}\mathbf{x}$ 是 $\mathbf{A}(C)$ 的极点，因此 $\mathbf{A}\mathbf{x}_1 = \mathbf{A}\mathbf{x}_2$，由 $\mathbf{A}$ 是列满秩的事实可知 $\mathbf{x}_1 = \mathbf{x}_2$。这证明了 $\mathbf{x} \in \operatorname{ext}(C)$，从而建立了第一个方向。

$[\mathbf{A}(\operatorname{ext}(C)) \subseteq \operatorname{ext}(\mathbf{A}(C))]$ 假设 $\mathbf{y} \in \mathbf{A}(\operatorname{ext}(C))$。那么存在 $\mathbf{x} \in \operatorname{ext}(C)$ 使得 $\mathbf{y} = \mathbf{A}\mathbf{x}$。为证明 $\mathbf{y} \in \operatorname{ext}(\mathbf{A}(C))$，假设 $\mathbf{y} = \lambda \mathbf{A}\mathbf{x}_1 + (1 - \lambda) \mathbf{A}\mathbf{x}_2$，其中 $\mathbf{x}_1, \mathbf{x}_2 \in C$ 且 $\lambda \in (0, 1)$。因此，$\mathbf{A}\mathbf{x} = \mathbf{A}(\lambda \mathbf{x}_1 + (1 - \lambda) \mathbf{x}_2)$，并且由于 $\mathbf{A}$ 具有列满秩，因此 $\mathbf{x} = \lambda \mathbf{x}_1 + (1 - \lambda) \mathbf{x}_2$。最后，由于 $\mathbf{x}$ 是 $C$ 的极点，因此 $\mathbf{x}_1 = \mathbf{x}_2$，特别地意味着 $\mathbf{A}\mathbf{x}_1 = \mathbf{A}\mathbf{x}_2$，从而建立了关系 $\mathbf{y} \in \operatorname{ext}(\mathbf{A}(C))$。

## 第7章
凸函数

### 7.1 定义与示例

在上一章中，我们介绍了凸集的概念。本章将讨论凸函数的概念，这是优化理论的基础。

**定义 7.1（凸函数）。** *定义在凸集 $C \subseteq \mathbb{R}^n$ 上的函数 $f : C \rightarrow \mathbb{R}$ 被称为凸函数（或在 $C$ 上是凸的），如果对于任意 $\mathbf{x}, \mathbf{y} \in C, \lambda \in [0, 1]$，有*

$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y})。$$

基本不等式 (7.1) 如图 7.1 所示。

![](img/1c0463bdf4b5518c41bce363910ad9b5_147_0.png)

在未指定定义域的情况下，我们自然假设 $f$ 定义在整个空间 $\mathbb{R}^n$ 上。如果当 $\mathbf{x} \neq \mathbf{y}$ 且 $\lambda \in (0, 1)$ 时，(7.1) 中不允许取等号，则该函数被称为*严格凸函数*。

**定义 7.2（严格凸函数）。** *定义在凸集 $C \subseteq \mathbb{R}^n$ 上的函数 $f : C \rightarrow \mathbb{R}$ 被称为严格凸函数，如果对于任意 $\mathbf{x} \neq \mathbf{y} \in C, \lambda \in (0, 1)$，有*

$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) < \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y})。$$

另一个重要概念是*凹性*。如果 $-f$ 是凸函数，则函数 $f$ 被称为*凹函数*。类似地，如果 $-f$ 是严格凸函数，则 $f$ 被称为*严格凹函数*。当然，我们也可以基于凸性的定义，直接写出凹性的定义。函数 $f$ 在凸集 $C \subseteq \mathbb{R}^n$ 上是凹的，当且仅当对于任意 $\mathbf{x}, \mathbf{y} \in C$ 和 $\lambda \in [0, 1]$，有

$$f(\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}) \geq \lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y})。$$

仅凭凸性的定义，我们就可以给出一些凸函数的基本示例。我们首先展示仿射函数的凸性，仿射函数是形如 $f(\mathbf{x}) = \mathbf{a}^T \mathbf{x} + b$ 的函数，其中 $\mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。（如果 $b = 0$，则 $f$ 也被称为*线性函数*。）

**示例 7.3（仿射函数的凸性）。** 设 $f(\mathbf{x}) = \mathbf{a}^T \mathbf{x} + b$，其中 $\mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。为证明 $f$ 是凸函数，取 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 和 $\lambda \in [0, 1]$。则

$$f(\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}) = \mathbf{a}^T (\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}) + b$$
$$= \lambda (\mathbf{a}^T \mathbf{x}) + (1 - \lambda) (\mathbf{a}^T \mathbf{y}) + \lambda b + (1 - \lambda) b$$
$$= \lambda (\mathbf{a}^T \mathbf{x} + b) + (1 - \lambda) (\mathbf{a}^T \mathbf{y} + b)$$
$$= \lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y}),$$

因此特别地有 $f(\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}) \leq \lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y})$，从而凸性得证。当然，如果 $f$ 是仿射函数，那么 $-f$ 也是仿射函数，这意味着仿射函数（事实上，如习题 7.3 所示，只有仿射函数）既是凸的也是凹的。$\blacksquare$

**示例 7.4（范数的凸性）。** 设 $\|\cdot\|$ 是 $\mathbb{R}^n$ 上的一个范数。我们将证明范数函数 $f(\mathbf{x}) = \|\mathbf{x}\|$ 是凸函数。事实上，令 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 且 $\lambda \in [0, 1]$。则根据三角不等式，我们有

$$f(\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}) = \|\lambda \mathbf{x} + (1 - \lambda) \mathbf{y}\|$$
$$\leq \|\lambda \mathbf{x}\| + \|(1 - \lambda) \mathbf{y}\|$$
$$= \lambda \|\mathbf{x}\| + (1 - \lambda) \|\mathbf{y}\|$$
$$= \lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y}),$$

从而确立了 $f$ 的凸性。$\blacksquare$

凸函数的基本性质是，*两个*点 $\mathbf{x}$ 和 $\mathbf{y}$ 的凸组合的函数值小于或等于函数值 $f(\mathbf{x})$ 和 $f(\mathbf{y})$ 的相应凸组合。一个有趣的结果是，凸性意味着这个性质可以推广到*任意*个向量的凸组合。这就是所谓的詹森不等式。

**定理 7.5（詹森不等式）。** 设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。则对于任意 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in C$ 和 $\lambda \in \Delta_k$，以下不等式成立：

$$f\left(\sum_{i=1}^k \lambda_i \mathbf{x}_i\right) \leq \sum_{i=1}^k \lambda_i f(\mathbf{x}_i)。 \tag{7.2}$$

*证明。* 我们将通过对 $k$ 进行归纳来证明不等式 (7.2)。对于 $k = 1$，结果是显然的（它相当于对于任意 $\mathbf{x}_1 \in C$，有 $f(\mathbf{x}_1) \leq f(\mathbf{x}_1)$）。归纳假设是对于任意 $k$ 个向量 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_k \in C$ 和任意 $\lambda \in \Delta_k$，不等式 (7.2) 成立。我们现在将证明对于 $k + 1$ 个向量的情况。假设 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_{k+1} \in C$ 且 $\lambda \in \Delta_{k+1}$。我们将证明

$f(\mathbf{z}) \leq \sum_{i=1}^{k+1} \lambda_i f(\mathbf{x}_i)$，其中 $\mathbf{z} = \sum_{i=1}^{k+1} \lambda_i \mathbf{x}_i$。如果 $\lambda_{k+1} = 1$，则 $\mathbf{z} = \mathbf{x}_{k+1}$，(7.2) 显然成立。如果 $\lambda_{k+1} < 1$，则

$$f(\mathbf{z}) = f\left(\sum_{i=1}^{k+1} \lambda_i \mathbf{x}_i\right)$$
$$= f\left(\sum_{i=1}^{k} \lambda_i \mathbf{x}_i + \lambda_{k+1} \mathbf{x}_{k+1}\right) \tag{7.3}$$
$$= f\left((1-\lambda_{k+1}) \sum_{i=1}^{k} \frac{\lambda_i}{1-\lambda_{k+1}} \mathbf{x}_i + \lambda_{k+1} \mathbf{x}_{k+1}\right) \tag{7.4}$$
$$\leq (1-\lambda_{k+1}) f(\mathbf{v}) + \lambda_{k+1} f(\mathbf{x}_{k+1})。 \tag{7.5}$$

由于 $\sum_{i=1}^{k} \frac{\lambda_i}{1-\lambda_{k+1}} = \frac{1-\lambda_{k+1}}{1-\lambda_{k+1}} = 1$，因此 $\mathbf{v}$ 是 $C$ 中 $k$ 个点的凸组合，从而根据归纳假设，我们有 $f(\mathbf{v}) \leq \sum_{i=1}^{k} \frac{\lambda_i}{1-\lambda_{k+1}} f(\mathbf{x}_i)$，将其与 (7.5) 结合，得到

$$f(\mathbf{z}) \leq \sum_{i=1}^{k+1} \lambda_i f(\mathbf{x}_i)。 \quad \square$$

### 7.2 凸函数的一阶特征

凸函数不一定可微，但如果它们可微，我们可以用利用函数梯度的其他特征来替代詹森不等式的定义。一个重要的特征不等式是*梯度不等式*，它本质上表明凸函数的切超平面总是函数的低估。⁵

**定理 7.6（梯度不等式）。** 设 $f : C \rightarrow \mathbb{R}$ 是定义在非空凸集 $C \subseteq \mathbb{R}^n$ 上的连续可微函数。则 $f$ 在 $C$ 上是凸的，当且仅当对于任意 $\mathbf{x}, \mathbf{y} \in C$，有
$$f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) \leq f(\mathbf{y})。 \tag{7.6}$$

**证明。** 首先假设 $f$ 是凸函数。令 $\mathbf{x}, \mathbf{y} \in C$ 且 $\lambda \in (0, 1]$。如果 $\mathbf{x} = \mathbf{y}$，则 (7.6) 显然成立。因此我们假设 $\mathbf{x} \neq \mathbf{y}$。则
$$f(\lambda \mathbf{y} + (1-\lambda) \mathbf{x}) \leq \lambda f(\mathbf{y}) + (1-\lambda) f(\mathbf{x}),$$
因此
$$\frac{f(\mathbf{x} + \lambda(\mathbf{y} - \mathbf{x})) - f(\mathbf{x})}{\lambda} \leq f(\mathbf{y}) - f(\mathbf{x})。$$
令 $\lambda \rightarrow 0^+$，左边收敛到 $f$ 在 $\mathbf{x}$ 处沿方向 $\mathbf{y} - \mathbf{x}$ 的方向导数，因此
$$f'(\mathbf{x}; \mathbf{y} - \mathbf{x}) \leq f(\mathbf{y}) - f(\mathbf{x})。$$
由于 $f$ 是连续可微的，因此 $f'(\mathbf{x}; \mathbf{y} - \mathbf{x}) = \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x})$，从而 (7.6) 得证。

⁵回顾（见第 1.5.1 节），如果存在一个包含 $C$ 的开集 $U$，函数在 $U$ 上也有定义且连续可微，则称函数 $f$ 在集合 $C$ 上是*连续可微*的。

## 7.2. 凸函数的一阶刻画

为证明反方向，假设梯度不等式成立。设 $\mathbf{z}, \mathbf{w} \in C$，且 $\lambda \in (0, 1)$。我们将证明 $f(\lambda \mathbf{z} + (1-\lambda)\mathbf{w}) \leq \lambda f(\mathbf{z}) + (1-\lambda)f(\mathbf{w})$。令 $\mathbf{u} = \lambda \mathbf{z} + (1-\lambda)\mathbf{w} \in C$。则

$$\mathbf{z} - \mathbf{u} = \frac{\mathbf{u} - (1-\lambda)\mathbf{w}}{\lambda} - \mathbf{u} = -\frac{1-\lambda}{\lambda}(\mathbf{w} - \mathbf{u}).$$

对点对 $\mathbf{z}, \mathbf{u}$ 和 $\mathbf{w}, \mathbf{u}$ 分别应用梯度不等式，我们得到

$$f(\mathbf{u}) + \nabla f(\mathbf{u})^T(\mathbf{z} - \mathbf{u}) \leq f(\mathbf{z}),$$
$$f(\mathbf{u}) - \frac{\lambda}{1-\lambda} \nabla f(\mathbf{u})^T(\mathbf{z} - \mathbf{u}) \leq f(\mathbf{w}).$$

将第一个不等式乘以 $\frac{\lambda}{1-\lambda}$ 并与第二个不等式相加，我们得到

$$\frac{1}{1-\lambda} f(\mathbf{u}) \leq \frac{\lambda}{1-\lambda} f(\mathbf{z}) + f(\mathbf{w}),$$

两边乘以 $1-\lambda$ 后即得所需不等式：

$$f(\mathbf{u}) \leq \lambda f(\mathbf{z}) + (1-\lambda)f(\mathbf{w}). \quad \square$$

下一个结果指出，一个函数是*严格凸*的，当且仅当梯度不等式对任意 $\mathbf{x} \neq \mathbf{y}$ 严格成立。*充分性*部分的证明是定理 7.6 证明的简单修改，但*必要性*部分的证明则不同。

**定理 7.7（严格凸函数的梯度不等式）。** 设 $f : C \to \mathbb{R}$ 是定义在非空凸集 $C \subseteq \mathbb{R}^n$ 上的连续可微函数。则 $f$ 在 $C$ 上是严格凸的，当且仅当

$$f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) < f(\mathbf{y}) \text{ 对任意满足 } \mathbf{x} \neq \mathbf{y} \text{ 的 } \mathbf{x}, \mathbf{y} \in C \text{ 成立}。$$

**证明。** 首先假设 $f$ 是严格凸的。设 $\mathbf{x}, \mathbf{y} \in C, \mathbf{x} \neq \mathbf{y}$ 且 $\alpha \in (0, 1)$。由 $f$ 的严格凸性，

$$f(\mathbf{x} + \alpha(\mathbf{y} - \mathbf{x})) = f((1-\alpha)\mathbf{x} + \alpha\mathbf{y}) < (1-\alpha)f(\mathbf{x}) + \alpha f(\mathbf{y}).$$

对点对 $\mathbf{x}, \mathbf{x} + \alpha(\mathbf{y} - \mathbf{x})$ 应用梯度不等式（定理 7.6），我们有

$$f(\mathbf{x} + \alpha(\mathbf{y} - \mathbf{x})) \geq f(\mathbf{x}) + \alpha \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}).$$

结合最后两个不等式，我们得到

$$f(\mathbf{x}) + \alpha \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) < (1-\alpha)f(\mathbf{x}) + \alpha f(\mathbf{y}),$$

两边减去 $f(\mathbf{x})$ 并除以 $\alpha$，即得严格梯度不等式 $\nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) < f(\mathbf{y}) - f(\mathbf{x})$。

为证明反方向，假设梯度不等式对 $C$ 中任意两个不同向量严格成立。设 $\mathbf{z}, \mathbf{w} \in C, \mathbf{z} \neq \mathbf{w}$，且 $\lambda \in (0, 1)$。我们将证明 $f(\lambda \mathbf{z} + (1-\lambda)\mathbf{w}) < \lambda f(\mathbf{z}) + (1-\lambda)f(\mathbf{w})$。令 $\mathbf{u} = \lambda \mathbf{z} + (1-\lambda)\mathbf{w} \in C$。则

$$\mathbf{z} - \mathbf{u} = \frac{\mathbf{u} - (1-\lambda)\mathbf{w}}{\lambda} - \mathbf{u} = -\frac{1-\lambda}{\lambda}(\mathbf{w} - \mathbf{u}).$$

对点对 $\mathbf{z}, \mathbf{u}$ 和 $\mathbf{w}, \mathbf{u}$ 分别应用梯度不等式，并注意到 $\mathbf{z} \neq \mathbf{u}$ 且 $\mathbf{w} \neq \mathbf{u}$，我们得到

$$f(\mathbf{u}) + \nabla f(\mathbf{u})^T (\mathbf{z} - \mathbf{u}) < f(\mathbf{z}),$$
$$f(\mathbf{u}) - \frac{\lambda}{1-\lambda} \nabla f(\mathbf{u})^T (\mathbf{z} - \mathbf{u}) < f(\mathbf{w}).$$

将第一个不等式乘以 $\frac{\lambda}{1-\lambda}$ 并与第二个不等式相加，我们得到

$$\frac{1}{1-\lambda} f(\mathbf{u}) < \frac{\lambda}{1-\lambda} f(\mathbf{z}) + f(\mathbf{w}),$$

两边乘以 $1-\lambda$ 后即得所需不等式：

$$f(\mathbf{u}) < \lambda f(\mathbf{z}) + (1-\lambda) f(\mathbf{w}). \quad \square$$

从几何上看，梯度不等式本质上表明，对于凸函数，切超平面位于函数曲面的下方。图 7.2 给出了一个二维示意图。

![](img/1c0463bdf4b5518c41bce363910ad9b5_151_0.png)

梯度不等式的一个直接推论是，一阶最优性条件 $\nabla f(\mathbf{x}^*) = 0$ 是全局最优性的充分条件。

**命题 7.8（凸性下平稳性的充分性）。** 设 $f$ 是一个在凸集 $C \subseteq \mathbb{R}^n$ 上凸的连续可微函数。假设对于某个 $\mathbf{x}^* \in C$，有 $\nabla f(\mathbf{x}^*) = 0$。则 $\mathbf{x}^*$ 是 $f$ 在 $C$ 上的全局极小点。

**证明。** 设 $\mathbf{z} \in C$。将 $\mathbf{x} = \mathbf{x}^*$ 和 $\mathbf{y} = \mathbf{z}$ 代入梯度不等式 (7.6)，我们得到

$$f(\mathbf{z}) \geq f(\mathbf{x}^*) + \nabla f(\mathbf{x}^*)^T (\mathbf{z} - \mathbf{x}^*),$$

由 $\nabla f(\mathbf{x}^*) = 0$ 可知 $f(\mathbf{z}) \geq f(\mathbf{x}^*)$，从而证明了 $\mathbf{x}^*$ 是 $f$ 在 $C$ 上的全局极小点。$\quad \square$

我们注意到，命题 7.8 仅确立了平稳性条件 $\nabla f(\mathbf{x}^*) = 0$ 对于保证 $\mathbf{x}^*$ 是全局最优解的充分性。当 $C$ 不是整个空间时，这个条件不是必要的。然而，当 $C = \mathbb{R}^n$ 时，根据定理 2.6，这也是一个必要条件，因此我们可以写出以下陈述。

**定理 7.9（平稳性的必要性和充分性）。** 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个连续可微的凸函数。则 $\nabla f(\mathbf{x}^*) = 0$ 当且仅当 $\mathbf{x}^*$ 是 $f$ 在 $\mathbb{R}^n$ 上的全局最小点。

利用梯度不等式，我们现在可以确定二次函数是凸/严格凸的条件。

**定理 7.10（具有半正定矩阵的二次函数的凸性和严格凸性）。** 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是由 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$ 给出的二次函数，其中 $\mathbf{A} \in \mathbb{R}^{n \times n}$ 是对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。则 $f$ 是（严格）凸的当且仅当 $\mathbf{A} \succeq 0$（$\mathbf{A} \succ 0$）。

**证明。** 根据定理 7.6，$f$ 的凸性等价于梯度不等式的有效性，
$$f(\mathbf{y}) \geq f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) \text{ 对任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n \text{ 成立},$$
这可以明确地写为
$$\mathbf{y}^T \mathbf{A} \mathbf{y} + 2\mathbf{b}^T \mathbf{y} + c \geq \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c + 2(\mathbf{A}\mathbf{x} + \mathbf{b})^T (\mathbf{y} - \mathbf{x}) \text{ 对任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n \text{ 成立}。$$
经过一些项的重新排列，我们可以将上述不等式重写为
$$(\mathbf{y} - \mathbf{x})^T \mathbf{A} (\mathbf{y} - \mathbf{x}) \geq 0 \text{ 对任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n \text{ 成立}。 \tag{7.7}$$
令 $\mathbf{d} = \mathbf{y} - \mathbf{x}$，我们得出不等式 (7.7) 等价于不等式 $\mathbf{d}^T \mathbf{A} \mathbf{d} \geq 0$ 对任意 $\mathbf{d} \in \mathbb{R}^n$ 成立，这等同于说 $\mathbf{A} \succeq 0$。为证明严格凸性变体，注意根据定理 7.7，$f$ 的严格凸性等同于
$$f(\mathbf{y}) > f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}) \text{ 对任意满足 } \mathbf{x} \neq \mathbf{y} \text{ 的 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n \text{ 成立}。$$
与上面相同的论证表明，这等价于
$$\mathbf{d}^T \mathbf{A} \mathbf{d} > 0 \text{ 对任意 } \mathbf{0} \neq \mathbf{d} \in \mathbb{R}^n \text{ 成立},$$
这等同于 $\mathbf{A} \succ 0$。$\square$

凸和非凸二次函数的示例如图 7.3 所示。凸性的另一种一阶刻画是梯度的单调性。在一维情况下，这意味着导数是非递减的，但在 $n$ 维情况下需要单调性的另一个定义。

**定理 7.11（梯度的单调性）。** 假设 $f$ 是在非空凸集 $C \subseteq \mathbb{R}^n$ 上的连续可微函数。则 $f$ 在 $C$ 上是凸的，当且仅当
$$(\nabla f(\mathbf{x}) - \nabla f(\mathbf{y}))^T (\mathbf{x} - \mathbf{y}) \geq 0 \text{ 对任意 } \mathbf{x}, \mathbf{y} \in C \text{ 成立}。 \tag{7.8}$$

**证明。** 首先假设 $f$ 在 $C$ 上是凸的。则根据梯度不等式，对于任意 $\mathbf{x}, \mathbf{y} \in C$，我们有
$$f(\mathbf{x}) \geq f(\mathbf{y}) + \nabla f(\mathbf{y})^T (\mathbf{x} - \mathbf{y}),$$
$$f(\mathbf{y}) \geq f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y} - \mathbf{x}).$$

### 7.3 凸函数的二阶刻画

对于二阶连续可微函数，凸性可以通过海森矩阵的半正定性来刻画。

**定理 7.12（凸性的二阶刻画）。** 设 $f$ 是定义在非空凸集 $C \subseteq \mathbb{R}^n$ 上的二阶连续可微函数。那么
(a) 如果对于任意 $\mathbf{x} \in C$，都有 $\nabla^2 f(\mathbf{x}) \succeq 0$，则 $f$ 在 $C$ 上是凸函数。
(b) 如果 $C$ 是开集，那么 $f$ 在 $C$ 上是凸函数当且仅当对于任意 $\mathbf{x} \in C$，都有 $\nabla^2 f(\mathbf{x}) \succeq 0$。

**证明。** (a) 假设对于所有 $\mathbf{x} \in C$，都有 $\nabla^2 f(\mathbf{x}) \succeq 0$。我们将证明梯度不等式，根据定理 7.6，这足以建立凸性。设 $\mathbf{x}, \mathbf{y} \in C$。那么根据线性近似定理（定理 1.24），存在 $\mathbf{z} \in [\mathbf{x}, \mathbf{y}]$（因此 $\mathbf{z} \in C$）使得

$$f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x}) + \frac{1}{2}(\mathbf{y} - \mathbf{x})^T \nabla^2 f(\mathbf{z})(\mathbf{y} - \mathbf{x}). \tag{7.9}$$

由于 $\nabla^2 f(\mathbf{z}) \succeq 0$，因此 $(\mathbf{y} - \mathbf{x})^T \nabla^2 f(\mathbf{z})(\mathbf{y} - \mathbf{x}) \geq 0$，从而由 (7.9) 可知，不等式 $f(\mathbf{y}) \geq f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y} - \mathbf{x})$ 成立。

(b) 假设 $C$ 是开集。由 (a) 部分，我们只需证明如果 $f$ 在 $C$ 上是凸函数，那么其海森矩阵在 $C$ 上是半正定的。假设 $f$ 在 $C$ 上是凸函数。设 $\mathbf{x} \in C$ 且 $\mathbf{y} \in \mathbb{R}^n$。由于 $C$ 是开集，对于足够小的正数 $\varepsilon$，当 $0 < \lambda < \varepsilon$ 时，有 $\mathbf{x} + \lambda \mathbf{y} \in C$。应用梯度不等式，我们有

$$f(\mathbf{x} + \lambda \mathbf{y}) \geq f(\mathbf{x}) + \lambda \nabla f(\mathbf{x})^T \mathbf{y}. \tag{7.10}$$

此外，根据二次近似定理（定理 1.25），我们有

$$f(\mathbf{x} + \lambda \mathbf{y}) = f(\mathbf{x}) + \lambda \nabla f(\mathbf{x})^T \mathbf{y} + \frac{\lambda^2}{2} \mathbf{y}^T \nabla^2 f(\mathbf{x}) \mathbf{y} + o(\lambda^2 \|\mathbf{y}\|^2),$$

结合 (7.10) 可得不等式

$$\frac{\lambda^2}{2} \mathbf{y}^T \nabla^2 f(\mathbf{x}) \mathbf{y} + o(\lambda^2 \|\mathbf{y}\|^2) \geq 0$$

对于任意 $\lambda \in (0, \varepsilon)$ 成立。将上述不等式除以 $\lambda^2$，我们得到

$$\frac{1}{2} \mathbf{y}^T \nabla^2 f(\mathbf{x}) \mathbf{y} + \frac{o(\lambda^2 \|\mathbf{y}\|^2)}{\lambda^2} \geq 0.$$

最后，令 $\lambda \to 0^+$，我们得出结论：对于任意 $\mathbf{y} \in \mathbb{R}^n$，

$$\mathbf{y}^T \nabla^2 f(\mathbf{x}) \mathbf{y} \geq 0$$

这意味着对于任意 $\mathbf{x} \in C$，都有 $\nabla^2 f(\mathbf{x}) \succeq 0$。$\square$

我们还给出严格凸函数的相应结果，即如果海森矩阵是正定的，那么函数是严格凸的。该结果的证明与定理 7.12(a) 中给出的证明类似，因此留作练习（见练习 7.6）。

**定理 7.13（严格凸性的充分二阶条件）。** *设 $f$ 是定义在非空凸集 $C \subseteq \mathbb{R}^n$ 上的二阶连续可微函数，并且对于任意 $\mathbf{x} \in C$，都有 $\nabla^2 f(\mathbf{x}) \succ 0$。那么 $f$ 在 $C$ 上是严格凸函数。*

请注意，海森矩阵的正定性只是严格凸性的充分条件，而非必要条件。事实上，函数 $f(x) = x^4$ 是严格凸的，但其二阶导数 $f''(x) = 12x^2$ 在 $x = 0$ 时等于零。海森矩阵检验法可以直接确定一维函数 $x^2, e^x, e^{-x}$ 以及 $-\ln(x), x \ln(x)$ 在 $\mathbb{R}_{++}$ 上的严格凸性。一个更复杂的例子是所谓的 *log-sum-exp* 函数，其凸性可以通过海森矩阵检验法来证明。

例 7.14（log-sum-exp 函数的凸性）。考虑函数

$$f(\mathbf{x}) = \ln(e^{x_1} + e^{x_2} + \cdots + e^{x_n}),$$

称为 *log-sum-exp* 函数，定义在整个空间 $\mathbb{R}^n$ 上。我们将使用海森矩阵检验法证明其凸性。$f$ 的偏导数为

$$\frac{\partial f}{\partial x_i}(\mathbf{x}) = \frac{e^{x_i}}{\sum_{k=1}^n e^{x_k}}, \quad i = 1, 2, \ldots, n,$$

因此

$$\frac{\partial^2 f}{\partial x_i \partial x_j}(\mathbf{x}) = \begin{cases} -\frac{e^{x_i} e^{x_j}}{(\sum_{k=1}^n e^{x_k})^2}, & i \neq j, \\ -\frac{e^{x_i} e^{x_j}}{(\sum_{k=1}^n e^{x_k})^2} + \frac{e^{x_i}}{\sum_{k=1}^n e^{x_k}}, & i = j. \end{cases}$$

因此，我们可以将海森矩阵写为

$$\nabla^2 f(\mathbf{x}) = \operatorname{diag}(\mathbf{w}) - \mathbf{w}\mathbf{w}^T,$$

其中 $w_i = \frac{e^{x_i}}{\sum_{j=1}^n e^{x_j}}$。特别地，$\mathbf{w} \in \Delta_n$。为了证明 $\nabla^2 f(\mathbf{x})$ 的半正定性，取 $\mathbf{v} \in \mathbb{R}^n$ 并考虑表达式

$$\mathbf{v}^T \nabla^2 f(\mathbf{x}) \mathbf{v} = \sum_{i=1}^n w_i v_i^2 - (\mathbf{v}^T \mathbf{w})^2.$$

最后一个表达式是非负的，因为对由

$$s_i = \sqrt{w_i} v_i, \quad t_i = \sqrt{w_i}, \quad i = 1, 2, \ldots, n,$$

定义的向量 $\mathbf{s}, \mathbf{t}$ 应用柯西-施瓦茨不等式，可得

$$(\mathbf{v}^T \mathbf{w})^2 = (\mathbf{s}^T \mathbf{t})^2 \leq \|\mathbf{s}\|^2 \|\mathbf{t}\|^2 = \left(\sum_{i=1}^n w_i v_i^2\right) \left(\sum_{i=1}^n w_i\right) \stackrel{\mathbf{w} \in \Delta_n}{=} \sum_{i=1}^n w_i v_i^2,$$

从而确立了不等式 $\mathbf{v}^T \nabla^2 f(\mathbf{x}) \mathbf{v} \geq 0$。由于最后一个不等式对任意 $\mathbf{v} \in \mathbb{R}^n$ 都成立，因此 $\nabla^2 f(\mathbf{x})$ 确实是半正定的。$\blacksquare$

例 7.15（二次除以线性）。设

$$f(x_1, x_2) = \frac{x_1^2}{x_2},$$

定义在 $\mathbb{R} \times \mathbb{R}_{++} = \{(x_1, x_2) : x_2 > 0\}$ 上。$f$ 的海森矩阵为

$$\nabla^2 f(x_1, x_2) = 2 \begin{pmatrix} \frac{1}{x_2} & -\frac{x_1}{x_2^2} \\ -\frac{x_1}{x_2^2} & \frac{x_1^2}{x_2^3} \end{pmatrix}.$$

根据命题 2.20，由于海森矩阵是一个 $2 \times 2$ 矩阵，要证明它是半正定的，只需证明其迹和行列式都是非负的，而事实上，

$$\operatorname{Tr}[\nabla^2 f(x_1, x_2)] = 2 \left[ \frac{1}{x_2} + \frac{x_1^2}{x_2^3} \right] > 0,$$

$$\det[\nabla^2 f(x_1, x_2)] = 4 \left[ \frac{1}{x_2} \cdot \frac{x_1^2}{x_2^3} - \left(\frac{x_1}{x_2^2}\right)^2 \right] = 0,$$

从而确立了 $\nabla^2 f(x_1, x_2)$ 的半正定性，因此 $f$ 是凸函数。$\blacksquare$

### 7.4 保持凸性的运算

有几种重要的运算能保持凸性。首先，凸函数的和仍是凸函数，凸函数与非负数的乘积也是凸函数。

**定理 7.16**（在求和与非负标量乘法下保持凸性）。

(a) 设 $f$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数，且 $\alpha \ge 0$。则 $\alpha f$ 是 $C$ 上的凸函数。

(b) 设 $f_1, f_2, \dots, f_p$ 是凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。则和函数 $f_1 + f_2 + \dots + f_p$ 在 $C$ 上是凸的。

**证明。** (a) 记 $g(\mathbf{x}) \equiv \alpha f(\mathbf{x})$。我们将通过定义证明 $g$ 的凸性。设 $\mathbf{x}, \mathbf{y} \in C$ 且 $\lambda \in [0, 1]$。则

$$g(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) = \alpha f(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) \le \alpha \lambda f(\mathbf{x}) + \alpha (1 - \lambda) f(\mathbf{y}) = \lambda g(\mathbf{x}) + (1 - \lambda)g(\mathbf{y})$$

（$g$ 的定义）
（$f$ 的凸性，$\alpha \ge 0$）
（$g$ 的定义）。

(b) 设 $\mathbf{x}, \mathbf{y} \in C$ 且 $\lambda \in [0, 1]$。对于每个 $i = 1, 2, \dots, p$，由于 $f_i$ 是凸的，我们有

$$f_i(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) \le \lambda f_i(\mathbf{x}) + (1 - \lambda)f_i(\mathbf{y}).$$

将上述不等式对 $i = 1, 2, \dots, k$ 求和，得到不等式

$$g(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) \le \lambda g(\mathbf{x}) + (1 - \lambda)g(\mathbf{y})$$

对所有 $\mathbf{x}, \mathbf{y} \in C$ 和 $\lambda \in [0, 1]$ 成立，其中 $g = f_1 + f_2 + \dots + f_p$。因此我们证明了和函数是凸的。$\square$

另一个保持凸性的重要运算是仿射变量替换。

**定理 7.17**（在仿射变量替换下保持凸性）。设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。设 $\mathbf{A} \in \mathbb{R}^{n \times m}$ 且 $\mathbf{b} \in \mathbb{R}^n$。则由下式定义的函数 $g$

$$g(\mathbf{y}) = f(\mathbf{A}\mathbf{y} + \mathbf{b})$$

在凸集 $D = \{\mathbf{y} \in \mathbb{R}^m : \mathbf{A}\mathbf{y} + \mathbf{b} \in C\}$ 上是凸的。

**证明。** 首先，注意 $D$ 确实是一个凸集，因为它可以表示为 $C$ 的一个平移的逆线性映射（参见定理 6.8）：

$$D = \mathbf{A}^{-1}(C - \mathbf{b}).$$

设 $\mathbf{y}_1, \mathbf{y}_2 \in D$。定义

$$\mathbf{x}_1 = \mathbf{A}\mathbf{y}_1 + \mathbf{b}, \quad (7.11)$$
$$\mathbf{x}_2 = \mathbf{A}\mathbf{y}_2 + \mathbf{b}, \quad (7.12)$$

根据 $D$ 的定义，它们满足 $\mathbf{x}_1, \mathbf{x}_2 \in C$。设 $\lambda \in [0, 1]$。由 $f$ 的凸性，我们有

$$f(\lambda \mathbf{x}_1 + (1 - \lambda)\mathbf{x}_2) \le \lambda f(\mathbf{x}_1) + (1 - \lambda)f(\mathbf{x}_2).$$

将 $\mathbf{x}_1$ 和 $\mathbf{x}_2$ 的表达式 (7.11) 和 (7.12) 代入上述不等式，我们得到
$$f(\mathbf{A}(\lambda\mathbf{y}_1 + (1-\lambda)\mathbf{y}_2) + \mathbf{b}) \leq \lambda f(\mathbf{A}\mathbf{y}_1 + \mathbf{b}) + (1-\lambda)f(\mathbf{A}\mathbf{y}_2 + \mathbf{b}),$$
这等价于
$$g(\lambda\mathbf{y}_1 + (1-\lambda)\mathbf{y}_2) \leq \lambda g(\mathbf{y}_1) + (1-\lambda)g(\mathbf{y}_2),$$
从而证明了 $g$ 的凸性。$\square$

**例 7.18（广义二次除以线性）。** 设 $\mathbf{A} \in \mathbb{R}^{m \times n}$，$\mathbf{b} \in \mathbb{R}^m$，$\mathbf{c} \in \mathbb{R}^n$，且 $d \in \mathbb{R}$。我们假设 $\mathbf{c} \neq 0$。我们将证明二次除以线性函数
$$g(\mathbf{x}) = \frac{\|\mathbf{A}\mathbf{x} + \mathbf{b}\|^2}{\mathbf{c}^T\mathbf{x} + d}$$
在 $D = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{c}^T\mathbf{x} + d > 0\}$ 上是凸的。我们首先证明函数
$$h(\mathbf{y}, t) = \frac{\|\mathbf{y}\|^2}{t}$$
在凸集 $C \equiv \{(\mathbf{y}, t) \in \mathbb{R}^{m+1} : \mathbf{y} \in \mathbb{R}^m, t > 0\}$ 上的凸性。为此，注意 $h = \sum_{i=1}^m h_i$，其中
$$h_i(\mathbf{y}, t) = \frac{y_i^2}{t}.$$
由二次除以线性函数 $\varphi(x, z) = \frac{x^2}{z}$ 在 $\{(x, z) : x \in \mathbb{R}, z > 0\}$ 上的凸性（参见例 7.15），可知对于任意 $i$，$h_i$ 是凸的（具体来说，$h_i$ 是由 $\varphi$ 通过线性变换 $x = y_i, z = t$ 生成的）。因此，$h$ 在 $C$ 上是凸的。函数 $f$ 可以表示为
$$f(\mathbf{x}) = h(\mathbf{A}\mathbf{x} + \mathbf{b}, \mathbf{c}^T\mathbf{x} + d).$$
因此，由于 $f$ 是经过仿射变量替换的函数 $h$，它在定义域 $\{\mathbf{x} \in \mathbb{R}^n : \mathbf{c}^T\mathbf{x} + d > 0\}$ 上是凸的。$\blacksquare$

**例 7.19。** 考虑函数
$$f(x_1, x_2) = x_1^2 + 2x_1x_2 + 3x_2^2 + 2x_1 - 3x_2 + e^{x_1}.$$
为证明 $f$ 的凸性，注意 $f = f_1 + f_2$，其中
$$f_1(x_1, x_2) = x_1^2 + 2x_1x_2 + 3x_2^2 + 2x_1 - 3x_2,$$
$$f_2(x_1, x_2) = e^{x_1}.$$
函数 $f_1$ 是凸的，因为它是一个二次函数，其关联矩阵 $\mathbf{A} = \begin{pmatrix} 1 & 1 \\ 1 & 3 \end{pmatrix}$ 是半正定的，因为 $\text{Tr}(\mathbf{A}) = 4 > 0$，$\det(\mathbf{A}) = 2 > 0$。函数 $f_2$ 是凸的，因为它是由一维凸函数 $\varphi(t) = e^t$ 通过线性变换 $t = x_1$ 生成的。$\blacksquare$

**例 7.20。** 函数 $f(x_1, x_2, x_3) = e^{x_1 - x_2 + x_3} + e^{2x_2} + x_1$ 在 $\mathbb{R}^3$ 上是凸的，因为它是三个凸函数的和：函数 $e^{x_1 - x_2 + x_3}$ 是凸的，因为它是由一维函数 $\varphi(t) = e^t$ 通过线性变量替换 $t = x_1 - x_2 + x_3$ 构造的。出于同样的原因，$e^{2x_2}$ 是凸的。最后，函数 $x_1$ 是线性的，因此是凸的。$\blacksquare$

**例 7.21。** 函数 $f(x_1, x_2) = -\ln(x_1 x_2)$ 在 $\mathbb{R}_{++}^2$ 上是凸的，因为它可以写成
$$f(x_1, x_2) = -\ln(x_1) - \ln(x_2),$$
而 $-\ln(x_1)$ 和 $-\ln(x_2)$ 的凸性源于 $\varphi(t) = -\ln(t)$ 在 $\mathbb{R}_{++}$ 上的凸性。$\blacksquare$

一般来说，凸函数的复合不保持凸性。例如，设 $g(t) = t^2$ 且 $h(t) = t^2 - 4$。则 $g$ 和 $h$ 是凸的。然而，它们的复合
$$s(t) = g(h(t)) = (t^2 - 4)^2$$
不是凸的，如图 7.4 所示。（这也可以从 $s''(t) = 12t^2 - 16$ 看出，因此对于所有 $|t| < \sqrt{\frac{4}{3}}$，$s''(t) < 0$。）下一个结果表明，在*非递减*凸函数与凸函数复合的情况下，凸性得以保持。

**定理 7.22**（在与非递减凸函数复合下保持凸性）。设 $f : C \to \mathbb{R}$ 是凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。设 $g : I \to \mathbb{R}$ 是区间 $I \subseteq \mathbb{R}$ 上的一维非递减凸函数。假设 $C$ 在 $f$ 下的像包含在 $I$ 中：$f(C) \subseteq I$。则由下式定义的 $g$ 与 $f$ 的复合
$$h(\mathbf{x}) \equiv g(f(\mathbf{x})), \quad \mathbf{x} \in C,$$
是 $C$ 上的凸函数。

**证明。** 设 $\mathbf{x}, \mathbf{y} \in C$ 且 $\lambda \in [0, 1]$。则
$$\begin{aligned}
h(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) &= g(f(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})) & (\text{h 的定义}) \\
&\leq g(\lambda f(\mathbf{x}) + (1 - \lambda)f(\mathbf{y})) & (\text{f 的凸性和 g 的单调性}) \\
&\leq \lambda g(f(\mathbf{x})) + (1 - \lambda)g(f(\mathbf{y})) & (\text{g 的凸性}) \\
&= \lambda h(\mathbf{x}) + (1 - \lambda)h(\mathbf{y}) & (\text{h 的定义}),
\end{aligned}$$
从而证明了 $h$ 的凸性。$\square$

**例 7.23。** 函数 $h(\mathbf{x}) = e^{\|\mathbf{x}\|^2}$ 是凸的，因为它可以表示为 $h(\mathbf{x}) = g(f(\mathbf{x}))$，其中 $g(t) = e^t$ 是非递减凸函数，而 $f(\mathbf{x}) = \|\mathbf{x}\|^2$ 是凸函数。$\blacksquare$

## 7.5 $\cdot$ 凸函数的水平集

例 7.24. 函数 $h(\mathbf{x}) = (\|\mathbf{x}\|^2 + 1)^2$ 在 $\mathbb{R}^n$ 上是凸函数，因为它可以表示为 $h(\mathbf{x}) = g(f(\mathbf{x}))$，其中 $g(t) = t^2$ 且 $f(\mathbf{x}) = \|\mathbf{x}\|^2 + 1$。$f$ 和 $g$ 都是凸函数，但注意 $g$ 并非非递减函数。然而，$\mathbb{R}^n$ 在 $f$ 下的像是区间 $[1, \infty)$，函数 $g$ 在该区间上是非递减的。因此，复合函数 $h(\mathbf{x}) = g(f(\mathbf{x}))$ 是凸的。

另一个保持凸性的重要运算是凸函数的逐点最大值。

定理 7.25（凸函数的逐点最大值）。设 $f_1, \dots, f_p : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的 $p$ 个凸函数。则最大值函数
$$f(\mathbf{x}) \equiv \max_{i=1,2,\dots,p} f_i(\mathbf{x})$$
在 $C$ 上是凸函数。

证明。设 $\mathbf{x}, \mathbf{y} \in C$ 且 $\lambda \in [0, 1]$。则
$$f(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) = \max_{i=1,2,\dots,p} f_i(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})$$
$$\leq \max_{i=1,2,\dots,p} \{\lambda f_i(\mathbf{x}) + (1 - \lambda)f_i(\mathbf{y})\}$$
$$\leq \lambda \max_{i=1,2,\dots,p} f_i(\mathbf{x}) + (1 - \lambda) \max_{i=1,2,\dots,p} f_i(\mathbf{y})$$
$$= \lambda f(\mathbf{x}) + (1 - \lambda)f(\mathbf{y})$$
（根据 $f$ 的定义）。
不等式 $(*)$ 源于以下事实：对于任意两个序列 $\{a_i\}_{i=1}^p, \{b_i\}_{i=1}^p$，有
$$\max_{i=1,2,\dots,p} (a_i + b_i) \leq \max_{i=1,2,\dots,p} a_i + \max_{i=1,2,\dots,p} b_i.$$
$\square$

例 7.26（最大值函数的凸性）。设
$$f(\mathbf{x}) = \max\{x_1, x_2, \dots, x_n\}.$$
由于 $f$ 是 $n$ 个线性函数（它们自然是凸函数）的最大值，根据定理 7.25，它是凸的。

例 7.27（前 $k$ 个最大值之和的凸性）。给定向量 $\mathbf{x} = (x_1, x_2, \dots, x_n)^T$。令 $x_{[i]}$ 表示 $\mathbf{x}$ 中第 $i$ 大的值。特别地，$x_{[1]} = \max\{x_1, x_2, \dots, x_n\}$ 且 $x_{[n]} = \min\{x_1, x_2, \dots, x_n\}$。如前例所述，函数 $h(\mathbf{x}) = x_{[1]}$ 是凸的。然而，一般而言，函数 $h(\mathbf{x}) = x_{[i]}$ 并非凸函数。另一方面，函数
$$h_k(\mathbf{x}) = x_{[1]} + x_{[2]} + \dots + x_{[k]},$$
即产生前 $k$ 个最大分量之和的函数，实际上是凸的。为理解这一点，注意 $h_k$ 可以重写为
$$h_k(\mathbf{x}) = \max\{x_{i_1} + x_{i_2} + \dots + x_{i_k} : i_1, i_2, \dots, i_k \in \{1, 2, \dots, n\} \text{ 互不相同}\},$$
因此 $h_k$ 作为线性（从而也是凸）函数的最大值，是一个凸函数。

另一个保持凸性的运算是部分最小化。

定理 7.28。设 $f : C \times D \to \mathbb{R}$ 是定义在集合 $C \times D$ 上的凸函数，其中 $C \subseteq \mathbb{R}^m$ 和 $D \subseteq \mathbb{R}^n$ 是凸集。令
$$g(\mathbf{x}) = \min_{\mathbf{y} \in D} f(\mathbf{x}, \mathbf{y}), \quad \mathbf{x} \in C,$$
其中我们假设上述定义中的最小值是实数。则 $g$ 在 $C$ 上是凸的。

证明。设 $\mathbf{x}_1, \mathbf{x}_2 \in C$ 且 $\lambda \in [0, 1]$。取 $\varepsilon > 0$。则存在 $\mathbf{y}_1, \mathbf{y}_2 \in D$ 使得
$$f(\mathbf{x}_1, \mathbf{y}_1) \leq g(\mathbf{x}_1) + \varepsilon, \tag{7.13}$$
$$f(\mathbf{x}_2, \mathbf{y}_2) \leq g(\mathbf{x}_2) + \varepsilon. \tag{7.14}$$
由 $f$ 的凸性，我们有
$$f(\lambda \mathbf{x}_1 + (1-\lambda)\mathbf{x}_2, \lambda \mathbf{y}_1 + (1-\lambda)\mathbf{y}_2) \leq \lambda f(\mathbf{x}_1, \mathbf{y}_1) + (1-\lambda)f(\mathbf{x}_2, \mathbf{y}_2)$$
$$\stackrel{(7.13),(7.14)}{\leq} \lambda(g(\mathbf{x}_1) + \varepsilon) + (1-\lambda)(g(\mathbf{x}_2) + \varepsilon)$$
$$= \lambda g(\mathbf{x}_1) + (1-\lambda)g(\mathbf{x}_2) + \varepsilon.$$
根据 $g$ 的定义，我们可以得出结论
$$g(\lambda \mathbf{x}_1 + (1-\lambda)\mathbf{x}_2) \leq \lambda g(\mathbf{x}_1) + (1-\lambda)g(\mathbf{x}_2) + \varepsilon.$$
由于上述不等式对任意 $\varepsilon > 0$ 都成立，因此有 $g(\lambda \mathbf{x}_1 + (1-\lambda)\mathbf{x}_2) \leq \lambda g(\mathbf{x}_1) + (1-\lambda)g(\mathbf{x}_2)$，从而确立了 $g$ 的凸性。$\square$

注意，在上述定理中，我们仅假设最小值是实数，但并未假设它一定能取到。

例 7.29（距离函数的凸性）。设 $C \subseteq \mathbb{R}^n$ 是一个非空凸集，$\|\cdot\|$ 是任意范数。由下式定义的*距离*函数
$$d(\mathbf{x}, C) = \min\{\|\mathbf{x} - \mathbf{y}\| : \mathbf{y} \in C\}$$
是凸的，因为函数 $f(\mathbf{x}, \mathbf{y}) = \|\mathbf{x} - \mathbf{y}\|$ 在 $\mathbb{R}^n \times C$ 上是凸的，因此根据定理 7.28，$d(\cdot, C)$ 是凸的。$\blacksquare$

我们首先给出*水平集*的定义。

定义 7.30（水平集）。设 $f : S \to \mathbb{R}$ 是定义在集合 $S \subseteq \mathbb{R}^n$ 上的函数。则 $f$ 在水平 $\alpha$ 处的*水平集*由下式给出
$$\text{Lev}(f, \alpha) = \{\mathbf{x} \in S : f(\mathbf{x}) \leq \alpha\}.$$
凸函数的一个基本性质是其水平集必然是凸的。

定理 7.31（凸函数水平集的凸性）。设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。则对于任意 $\alpha \in \mathbb{R}$，水平集 $\text{Lev}(f, \alpha)$ 是凸的。

证明。设 $\mathbf{x}, \mathbf{y} \in \text{Lev}(f, \alpha)$ 且 $\lambda \in [0, 1]$。则 $f(\mathbf{x}), f(\mathbf{y}) \leq \alpha$。由 $C$ 的凸性可知 $\lambda \mathbf{x} + (1 - \lambda)\mathbf{y} \in C$，结合 $f$ 的凸性可得

$$f(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1 - \lambda)f(\mathbf{y}) \leq \lambda \alpha + (1 - \lambda)\alpha = \alpha,$$

这确立了 $\lambda \mathbf{x} + (1 - \lambda)\mathbf{y} \in \text{Lev}(f, \alpha)$，从而 $\text{Lev}(f, \alpha)$ 是凸的。$\square$

例 7.32. 考虑 $\mathbb{R}^n$ 的以下子集：

$$D = \left\{ \mathbf{x} : (\mathbf{x}^T \mathbf{Q} \mathbf{x} + 1)^2 + \ln \left( \sum_{i=1}^n e^{x_i} \right) \leq 3 \right\},$$

其中 $\mathbf{Q} \succeq 0$ 是一个 $n \times n$ 矩阵。集合 $D$ 作为凸函数的水平集是凸的。具体来说，$D = \text{Lev}(f, 3)$，其中

$$f(\mathbf{x}) = (\mathbf{x}^T \mathbf{Q} \mathbf{x} + 1)^2 + \ln \left( \sum_{i=1}^n e^{x_i} \right).$$

函数 $f$ 确实是凸的，因为它是两个凸函数的和：log-sum-exp 函数（在例 7.14 中已证明是凸的）和函数 $g(\mathbf{x}) = (\mathbf{x}^T \mathbf{Q} \mathbf{x} + 1)^2$，后者作为定义在 $\mathbb{R}_+$ 上的非递减凸函数 $\varphi(t) = (t + 1)^2$ 与凸二次函数 $\mathbf{x}^T \mathbf{Q} \mathbf{x}$（其像是 $\mathbb{R}_+$）的复合，是凸的。$\blacksquare$

所有凸函数都有凸水平集，但反之不成立。也就是说，确实存在非凸函数，其所有水平集都是凸的。满足所有水平集都是凸这一性质的函数称为**拟凸**函数。

定义 7.33（拟凸函数）。定义在凸集 $C \subseteq \mathbb{R}^n$ 上的函数 $f : C \to \mathbb{R}$ 被称为**拟凸**的，如果对于任意 $\alpha \in \mathbb{R}$，集合 $\text{Lev}(f, \alpha)$ 是凸的。

以下例子说明了拟凸函数可能是非凸的。

例 7.34. 一维函数 $f(x) = \sqrt{|x|}$ 显然不是凸的（见图 7.5），但其水平集是凸的：对于任意 $\alpha < 0$，有 $\text{Lev}(f, \alpha) = \emptyset$，而对于任意 $\alpha \geq 0$，相应的水平集是凸的：

$$\text{Lev}(f, \alpha) = \{x : \sqrt{|x|} \leq \alpha\} = \{x : |x| \leq \alpha^2\} = [-\alpha^2, \alpha^2].$$

我们推断非凸函数 $f$ 是拟凸的。$\blacksquare$

例 7.35（线性除以线性）。考虑函数

$$f(\mathbf{x}) = \frac{\mathbf{a}^T \mathbf{x} + b}{\mathbf{c}^T \mathbf{x} + d},$$

其中 $\mathbf{a}, \mathbf{c} \in \mathbb{R}^n$ 且 $b, d \in \mathbb{R}$。为避免平凡情况，我们假设 $\mathbf{c} \neq 0$ 且函数定义在开半空间

$$C = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{c}^T \mathbf{x} + d > 0\}.$$

一般而言，$f$ 并非凸函数，但不难证明它是拟凸函数。事实上，令 $\alpha \in \mathbb{R}$，则对应的水平集为

$$\text{Lev}(f, \alpha) = \{\mathbf{x} \in C : f(\mathbf{x}) \leq \alpha\} = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{c}^T \mathbf{x} + d > 0, (\mathbf{a} - \alpha \mathbf{c})^T \mathbf{x} + (b - \alpha d) \leq 0\},$$

当 $\mathbf{a} \neq \alpha \mathbf{c}$ 时，该集合是两个半空间（它们本身是凸集）的交集，因此是凸集；当 $\mathbf{a} = \alpha \mathbf{c}$ 时，它要么是一个半空间（若 $b - \alpha d \leq 0$），要么是空集（若 $b - \alpha d > 0$）。$\blacksquare$

### 7.6 凸函数的连续性与可微性

定义在非开集上的凸函数不一定连续。例如，考虑定义在区间 $[0, 1]$ 上的函数

$$f(x) = \begin{cases} 1, & x = 0, \\ x^2, & 0 < x \leq 1, \end{cases}$$

容易看出这是一个凸函数，但它显然不是连续函数（如图 7.6 所示）。主要结论是：凸函数在其定义域的内部点处总是连续的。因此，例如在整个空间 $\mathbb{R}^n$ 上凸的函数总是连续的。我们将证明一个更强的结果：凸函数在其定义域的内部点处总是局部 Lipschitz 连续的。

**定理 7.36（凸函数的局部 Lipschitz 连续性）。** 设 $f : C \rightarrow \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。令 $\mathbf{x}_0 \in \text{int}(C)$。则存在 $\varepsilon > 0$ 和 $L > 0$，使得 $B[\mathbf{x}_0, \varepsilon] \subseteq C$，且对所有 $\mathbf{x} \in B[\mathbf{x}_0, \varepsilon]$ 有
$$|f(\mathbf{x}) - f(\mathbf{x}_0)| \leq L \|\mathbf{x} - \mathbf{x}_0\| \quad (7.15)$$

**证明。** 由于 $\mathbf{x}_0 \in \text{int}(C)$，故存在 $\varepsilon > 0$ 使得
$$B_\infty[\mathbf{x}_0, \varepsilon] \equiv \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{x}_0\|_\infty \leq \varepsilon\} \subseteq C.$$
接下来我们证明 $f$ 在 $B_\infty[\mathbf{x}_0, \varepsilon]$ 上有上界。设 $\mathbf{v}_1, \mathbf{v}_2, \ldots, \mathbf{v}_{2^n}$ 是 $B_\infty[\mathbf{x}_0, \varepsilon]$ 的 $2^n$ 个极点；这些向量为 $\mathbf{v}_i = \mathbf{x}_0 + \varepsilon \mathbf{w}_i$，其中 $\mathbf{w}_1, \ldots, \mathbf{w}_{2^n}$ 是 $\{-1, 1\}^n$ 中的向量。显然，对于任意 $\mathbf{x} \in B_\infty[\mathbf{x}_0, \varepsilon]$，存在 $\lambda \in \Delta_{2^n}$ 使得 $\mathbf{x} = \sum_{i=1}^{2^n} \lambda_i \mathbf{v}_i$，因此由 Jensen 不等式，
$$f(\mathbf{x}) = f\left(\sum_{i=1}^{2^n} \lambda_i \mathbf{v}_i\right) \leq \sum_{i=1}^{2^n} \lambda_i f(\mathbf{v}_i) \leq M,$$
其中 $M = \max_{i=1,2,\ldots,2^n} f(\mathbf{v}_i)$。由于对任意 $\mathbb{R}^n$ 中的向量有 $\|\mathbf{x}\|_\infty \leq \|\mathbf{x}\|_2$，因此
$$B_2[\mathbf{x}_0, \varepsilon] = B[\mathbf{x}_0, \varepsilon] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x} - \mathbf{x}_0\|_2 \leq \varepsilon\} \subseteq B_\infty[\mathbf{x}_0, \varepsilon].$$
由此我们得出结论：对任意 $\mathbf{x} \in B[\mathbf{x}_0, \varepsilon]$，有 $f(\mathbf{x}) \leq M$。令 $\mathbf{x} \in B[\mathbf{x}_0, \varepsilon]$ 且 $\mathbf{x} \neq \mathbf{x}_0$（当 $\mathbf{x} = \mathbf{x}_0$ 时，结果 (7.15) 显然成立）。定义
$$\mathbf{z} = \mathbf{x}_0 + \frac{1}{\alpha}(\mathbf{x} - \mathbf{x}_0),$$
其中 $\alpha = \frac{1}{\varepsilon}\|\mathbf{x} - \mathbf{x}_0\|$。显然 $\alpha \in [0, 1]$ 且 $\mathbf{z} \in B[\mathbf{x}_0, \varepsilon]$，特别地 $f(\mathbf{z}) \leq M$。此外，
$$\mathbf{x} = \alpha \mathbf{z} + (1 - \alpha)\mathbf{x}_0.$$
因此，由 Jensen 不等式有
$$f(\mathbf{x}) \leq \alpha f(\mathbf{z}) + (1 - \alpha)f(\mathbf{x}_0)$$
$$\leq f(\mathbf{x}_0) + \alpha(M - f(\mathbf{x}_0))$$
$$= f(\mathbf{x}_0) + \frac{M - f(\mathbf{x}_0)}{\varepsilon}\|\mathbf{x} - \mathbf{x}_0\|.$$
由此可推得 $f(\mathbf{x}) - f(\mathbf{x}_0) \leq L\|\mathbf{x} - \mathbf{x}_0\|$，其中 $L = \frac{M - f(\mathbf{x}_0)}{\varepsilon}$。为证明结论，还需证明 $f(\mathbf{x}) - f(\mathbf{x}_0) \geq -L\|\mathbf{x} - \mathbf{x}_0\|$。为此，定义 $\mathbf{u} = \mathbf{x}_0 + \frac{1}{\alpha}(\mathbf{x}_0 - \mathbf{x})$。显然有 $\|\mathbf{u} - \mathbf{x}_0\| = \varepsilon$，因此 $\mathbf{u} \in B[\mathbf{x}_0, \varepsilon]$，特别地 $f(\mathbf{u}) \leq M$。此外，$\mathbf{x} = \mathbf{x}_0 + \alpha(\mathbf{x}_0 - \mathbf{u})$。因此，
$$f(\mathbf{x}) = f(\mathbf{x}_0 + \alpha(\mathbf{x}_0 - \mathbf{u})) \geq f(\mathbf{x}_0) + \alpha(f(\mathbf{x}_0) - f(\mathbf{u})). \quad (7.16)$$
上述不等式成立是因为
$$\mathbf{x}_0 = \frac{1}{1 + \alpha}(\mathbf{x}_0 + \alpha(\mathbf{x}_0 - \mathbf{u})) + \frac{\alpha}{1 + \alpha}\mathbf{u},$$
因此，由 Jensen 不等式，

$$f(\mathbf{x}_0) \leq \frac{1}{1+\alpha} f(\mathbf{x}_0 + \alpha(\mathbf{x}_0 - \mathbf{u})) + \frac{\alpha}{1+\alpha} f(\mathbf{u}),$$

这等价于不等式 (7.16)（经过一些项的重排）。现在，继续推导 (7.16)，

$$\begin{aligned} f(\mathbf{x}) &\geq f(\mathbf{x}_0) + \alpha(f(\mathbf{x}_0) - f(\mathbf{u})) \\ &\geq f(\mathbf{x}_0) - \alpha(M - f(\mathbf{x}_0)) \\ &= f(\mathbf{x}_0) - \frac{M - f(\mathbf{x}_0)}{\varepsilon} \|\mathbf{x} - \mathbf{x}_0\| \\ &= f(\mathbf{x}_0) - L\|\mathbf{x} - \mathbf{x}_0\|, \end{aligned}$$

所需结果得证。$\square$

凸函数不一定可微，但另一方面，如下面的结果所示，它们在内部点处的所有方向导数都存在。

**定理 7.37（凸函数方向导数的存在性）。** 设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。令 $\mathbf{x} \in \text{int}(C)$。则对任意 $\mathbf{d} \neq 0$，方向导数 $f'(\mathbf{x}; \mathbf{d})$ 存在。

**证明。** 设 $\mathbf{x} \in \text{int}(C)$ 且 $\mathbf{d} \neq 0$。则方向导数（如果存在）是极限

$$\lim_{t \to 0^+} \frac{g(t) - g(0)}{t}, \tag{7.17}$$

其中 $g(t) = f(\mathbf{x} + t\mathbf{d})$。定义 $h(t) \equiv \frac{g(t) - g(0)}{t}$，则极限 (7.17) 可等价地写为

$$\lim_{t \to 0^+} h(t).$$

注意，由于 $\mathbf{x} \in \text{int}(C)$，函数 $g$ 以及 $h$ 在足够小的 $t$ 值处有定义。实际上，我们将取一个 $\varepsilon > 0$，使得对所有 $t \in [0, \varepsilon]$，有 $\mathbf{x} + t\mathbf{d}, \mathbf{x} - t\mathbf{d} \in C$。现在，令 $0 < t_1 < t_2 \leq \varepsilon$。则

$$\mathbf{x} + t_1\mathbf{d} = \left(1 - \frac{t_1}{t_2}\right)\mathbf{x} + \frac{t_1}{t_2}(\mathbf{x} + t_2\mathbf{d}),$$

因此，由 $f$ 的凸性有

$$f(\mathbf{x} + t_1\mathbf{d}) \leq \left(1 - \frac{t_1}{t_2}\right)f(\mathbf{x}) + \frac{t_1}{t_2}f(\mathbf{x} + t_2\mathbf{d}).$$

最后一个不等式可以重写为（经过一些项的重排）

$$\frac{f(\mathbf{x} + t_1\mathbf{d}) - f(\mathbf{x})}{t_1} \leq \frac{f(\mathbf{x} + t_2\mathbf{d}) - f(\mathbf{x})}{t_2},$$

这等价于 $h(t_1) \leq h(t_2)$。因此我们得出结论：函数 $h$ 在 $(0, \varepsilon]$ 上单调非减。接下来只需证明 $h$ 在 $(0, \varepsilon]$ 上有下界。事实上，取 $0 < t \leq \varepsilon$，注意

$$\mathbf{x} = \frac{\varepsilon}{\varepsilon + t}(\mathbf{x} + t\mathbf{d}) + \frac{t}{\varepsilon + t}(\mathbf{x} - \varepsilon\mathbf{d}).$$

因此，由 $f$ 的凸性有

$$f(\mathbf{x}) \leq \frac{\varepsilon}{\varepsilon + t} f(\mathbf{x} + t\mathbf{d}) + \frac{t}{\varepsilon + t} f(\mathbf{x} - \varepsilon\mathbf{d}),$$

经过一些项的重排，可以发现这等价于不等式

$$h(t) = \frac{f(\mathbf{x} + t\mathbf{d}) - f(\mathbf{x})}{t} \geq \frac{f(\mathbf{x}) - f(\mathbf{x} - \varepsilon\mathbf{d})}{\varepsilon},$$

这表明 $h$ 在 $(0, \varepsilon]$ 上有下界。由于 $h$ 在 $(0, \varepsilon]$ 上非减且有下界，因此极限 $\lim_{t \to 0^+} h(t)$ 存在，这意味着方向导数 $f'(\mathbf{x}; \mathbf{d})$ 存在。$\square$

### 7.7 扩展实值函数

到目前为止，我们讨论的都是*实值*函数，即它们的值域在 $\mathbb{R} = (-\infty, \infty)$ 中。考虑定义在整个空间 $\mathbb{R}^n$ 上、值域在 $\mathbb{R} \cup \{\infty\} = (-\infty, \infty]$ 中的函数也是很自然的。这样的函数称为*扩展实值函数*。扩展实值函数的一个非常重要的例子是*指示函数*，其定义如下：给定一个集合 $S \subseteq \mathbb{R}^n$，指示函数 $\delta_S : \mathbb{R}^n \to \mathbb{R} \cup \{\infty\}$ 定义为

$$\delta_S(\mathbf{x}) = \begin{cases} 0 & \text{若 } \mathbf{x} \in S, \\ \infty & \text{若 } \mathbf{x} \notin S. \end{cases}$$

扩展实值函数的*有效定义域*是函数取实数值的向量集合：

$$\operatorname{dom}(f) = \{\mathbf{x} \in \mathbb{R}^n : f(\mathbf{x}) < \infty\}.$$

如果一个扩展实值函数 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\infty\}$ 不恒等于 $\infty$，即存在 $\mathbf{x}_0 \in \mathbb{R}^n$ 使得 $f(\mathbf{x}_0) < \infty$，则称其为*正常*的。类似于实值函数的定义，如果对任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 和 $\lambda \in [0, 1]$，以下不等式成立：

$$f(\lambda\mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y}),$$

其中我们使用关于 $\infty$ 的通常算术规则：

$$a + \infty = \infty \text{ 对任意 } a \in \mathbb{R},$$
$$a \cdot \infty = \infty \text{ 对任意 } a \in \mathbb{R}_{++}.$$

此外，我们还有不太明显的规则 $0 \cdot \infty = 0$。上述扩展实值函数凸性的定义等价于说 $\operatorname{dom}(f)$ 是一个凸集，且 $f$ 在其有效定义域 $\operatorname{dom}(f)$ 上的限制是一个凸函数；即，由 $g(\mathbf{x}) = f(\mathbf{x})$（对任意 $\mathbf{x} \in \operatorname{dom}(f)$）定义的函数 $g : \operatorname{dom}(f) \to \mathbb{R}$ 是 $\operatorname{dom}(f)$ 上的凸实值函数。例如，集合 $C \subseteq \mathbb{R}^n$ 的指示函数 $\delta_C(\cdot)$ 是凸的当且仅当 $C$ 是凸集。

与扩展实值函数相关的一个重要集合是*上图*。假设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\infty\}$。则上图集 $\operatorname{epi}(f) \subseteq \mathbb{R}^{n+1}$ 定义为

$$\operatorname{epi}(f) = \left\{ \begin{pmatrix} \mathbf{x} \\ t \end{pmatrix} : f(\mathbf{x}) \leq t \right\}.$$

图7.7展示了一个上图的例子。不难证明，一个扩展实值函数$f$是凸的，当且仅当其上图集$\text{epi}(f)$是凸的（参见练习7.29）。凸扩展实值函数的一个重要性质是，凸性在最大值运算下得以保持。如前所述，本书不使用“sup”符号，我们总是指函数的最大值或在给定指标集上的最大值。

**定理 7.38（凸性在最大值运算下的保持）。** 设对于任意$i \in I$（$I$为任意指标集），$f_i : \mathbb{R}^n \to \mathbb{R} \cup \{\infty\}$是一个扩展实值凸函数。则函数$f(\mathbf{x}) = \max_{i \in I} f_i(\mathbf{x})$是一个扩展实值凸函数。

**证明。** 该结论源于$\text{epi}(f) = \bigcap_{i \in I} \text{epi}(f_i)$这一事实。对于任意$i \in I$，$f_i$的凸性意味着$\text{epi}(f_i)$的凸性。因此，$\text{epi}(f)$作为凸集的交集，是凸的，从而确立了$f$的凸性。$\square$

定理7.38与定理7.25的区别在于，定理7.38中的函数不一定是实值的，并且指标集$I$可以是无限的。

**例 7.39（支撑函数）。** 设$S \subseteq \mathbb{R}^n$。$S$的*支撑函数*是函数
$$\sigma_S(\mathbf{x}) = \max_{\mathbf{y} \in S} \mathbf{x}^T \mathbf{y}.$$
由于对于每个$\mathbf{y} \in S$，函数$f_{\mathbf{y}}(\mathbf{x}) \equiv \mathbf{y}^T \mathbf{x}$在$\mathbb{R}^n$上是凸的（因为是线性的），根据定理7.38，$\sigma_S$是一个扩展实值凸函数。$\blacksquare$

作为支撑函数的一个例子，让我们考虑单位（欧几里得）球$S = B[0, 1] = \{\mathbf{y} \in \mathbb{R}^n : \|\mathbf{y}\| \le 1\}$。设$\mathbf{x} \in \mathbb{R}^n$。我们将证明
$$\sigma_S(\mathbf{x}) = \|\mathbf{x}\|. \tag{7.18}$$
显然，如果$\mathbf{x} = 0$，则$\sigma_S(\mathbf{x}) = 0$，因此(7.18)对$\mathbf{x} = 0$成立。如果$\mathbf{x} \neq 0$，则对于任意$\mathbf{y} \in S$和$\mathbf{x} \in \mathbb{R}^n$，根据柯西-施瓦茨不等式，我们有
$$\mathbf{x}^T \mathbf{y} \le \|\mathbf{x}\| \cdot \|\mathbf{y}\| \le \|\mathbf{x}\|.$$
另一方面，取$\tilde{\mathbf{y}} = \frac{1}{\|\mathbf{x}\|} \mathbf{x} \in S$，我们有
$$\mathbf{x}^T \tilde{\mathbf{y}} = \|\mathbf{x}\|,$$
从而得到所需的公式(7.18)。

**例 7.40。** 考虑函数
$$f(\mathbf{t}) = \mathbf{d}^T A(\mathbf{t})^{-1} \mathbf{d},$$
其中$\mathbf{d} \in \mathbb{R}^n$，$A(\mathbf{t}) = \sum_{i=1}^m t_i \mathbf{A}_i$，$\mathbf{A}_1, \dots, \mathbf{A}_m$是$n \times n$正定矩阵。我们将证明这个函数在$\mathbb{R}^m_{++}$上是凸的。事实上，对于任意$\mathbf{x} \in \mathbb{R}^n$，函数
$$g_{\mathbf{x}}(\mathbf{t}) = \begin{cases} 2\mathbf{d}^T \mathbf{x} - \mathbf{x}^T A(\mathbf{t}) \mathbf{x}, & \mathbf{t} \in \mathbb{R}^m_{++}, \\ \infty & \text{其他情况}, \end{cases}$$
在$\mathbb{R}^m$上是凸的，因为它在其凸定义域上是仿射函数。相应的最大值函数是
$$\max_{\mathbf{x} \in \mathbb{R}^n} \{2\mathbf{d}^T \mathbf{x} - \mathbf{x}^T A(\mathbf{t}) \mathbf{x}\} = \mathbf{d}^T A(\mathbf{t})^{-1} \mathbf{d}$$
对于$\mathbf{t} \in \mathbb{R}^m_{++}$，其他情况为$\infty$。因此，扩展实值函数
$$\tilde{f}(\mathbf{t}) = \begin{cases} \mathbf{d}^T A(\mathbf{t})^{-1} \mathbf{d}, & \mathbf{t} \in \mathbb{R}^m_{++}, \\ \infty & \text{其他情况}, \end{cases}$$
在$\mathbb{R}^m$上是凸的，这等同于说$f$在$\mathbb{R}^m_{++}$上是凸的。$\blacksquare$

### 7.8 凸函数的最大值

在下一章中，我们将了解到，在凸集上最小化凸函数的问题在某种意义上是“容易的”，但在本节中，我们探讨在凸可行集上最大化凸函数这一困难得多的问题的一些重要性质。首先，我们证明定义在凸集$C$上的非常值凸函数的最大值不能在集合$C$的内点处取得。

**定理 7.41。** 设$f : C \to \mathbb{R}$是凸集$C$上的凸函数，且在$C$上不是常数。则$f$在$\text{int}(C)$中的点处不取得最大值。

**证明。** 假设$\mathbf{x}^* \in \text{int}(C)$是$f$在$C$上的全局最大值点，这会导致矛盾。由于函数不是常数，存在$\mathbf{y} \in C$使得$f(\mathbf{y}) < f(\mathbf{x}^*)$。由于$\mathbf{x}^* \in \text{int}(C)$，存在$\epsilon > 0$使得$\mathbf{z} = \mathbf{x}^* + \epsilon(\mathbf{x}^* - \mathbf{y}) \in C$。因为$\mathbf{x}^* = \frac{\epsilon}{\epsilon+1} \mathbf{y} + \frac{1}{\epsilon+1} \mathbf{z}$，根据$f$的凸性，我们有
$$f(\mathbf{x}^*) \le \frac{\epsilon}{\epsilon+1} f(\mathbf{y}) + \frac{1}{\epsilon+1} f(\mathbf{z}),$$
因此$f(\mathbf{z}) \ge \epsilon(f(\mathbf{x}^*) - f(\mathbf{y})) + f(\mathbf{x}^*) > f(\mathbf{x}^*)$，这与$\mathbf{x}^*$的最优性矛盾。$\square$

当底层集合也是紧集时，下一个结果表明至少存在一个最大值点是该集合的极点。

**定理 7.42。** 设$f : C \to \mathbb{R}$是非空凸紧集$C \subseteq \mathbb{R}^n$上的凸连续函数。则$f$在$C$上至少存在一个最大值点是$C$的极点。

**证明。** 由于$C$是紧集且$f$是连续的，最大值在某个点$\mathbf{x}^* \in C$处取得。根据克雷因-米尔曼定理，$C = \text{conv}(\text{ext}(C))$，这意味着存在$\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_k \in \text{ext}(C)$和$\lambda \in \Delta_k$使得
$$\mathbf{x}^* = \sum_{i=1}^k \lambda_i \mathbf{x}_i,$$
并且对于所有$i = 1, 2, \ldots, k$，$\lambda_i > 0$。因此，根据$f$的凸性，我们有
$$f(\mathbf{x}^*) \leq \sum_{i=1}^k \lambda_i f(\mathbf{x}_i),$$
或等价地
$$\sum_{i=1}^k \lambda_i (f(\mathbf{x}_i) - f(\mathbf{x}^*)) \geq 0. \tag{7.19}$$
由于$\mathbf{x}^*$是$f$在$C$上的最大值点，对于所有$i = 1, 2, \ldots, k$，我们有$f(\mathbf{x}_i) \leq f(\mathbf{x}^*)$。这意味着不等式(7.19)表明非正数的和是非负的，这意味着每一项都为零，即$f(\mathbf{x}_i) = f(\mathbf{x}^*)$。因此，极点$\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_k$都是$f$在$C$上的最大值点。$\square$

**例 7.43。** 考虑问题
$$\max\{\mathbf{x}^T \mathbf{Q} \mathbf{x} : \|\mathbf{x}\|_\infty \leq 1\},$$
其中$\mathbf{Q} \succeq 0$。由于目标函数是凸的，且可行集是凸紧集，因此存在一个最大值点在可行集的极点处。可行集的极点集是$\{-1, 1\}^n$，因此我们得出结论，存在一个最大值点，其每个分量都等于1或$-1$。$\blacksquare$

**例 7.44**（计算$\|\mathbf{A}\|_{1,1}$）。设$\mathbf{A} \in \mathbb{R}^{m \times n}$。回顾
$$\|\mathbf{A}\|_{1,1} = \max\{\|\mathbf{A}\mathbf{x}\|_1 : \|\mathbf{x}\|_1 \leq 1\}.$$
由于该优化问题是在紧凸集上最大化一个凸函数（范数函数与线性函数的复合），因此存在一个最大值点是$l_1$球的极点。注意$l_1$球恰好有$2n$个极点：$\mathbf{e}_1, -\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_2, \ldots, \mathbf{e}_n, -\mathbf{e}_n$。此外，
$$\|\mathbf{A}\mathbf{e}_j\|_1 = \|\mathbf{A}(-\mathbf{e}_j)\|_1 = \sum_{i=1}^m |A_{i,j}|,$$
因此
$$\|\mathbf{A}\|_{1,1} = \max_{j=1,2,\ldots,n} \|\mathbf{A}\mathbf{e}_j\|_1 = \max_{j=1,2,\ldots,n} \sum_{i=1}^m |A_{i,j}|.$$

### 7.9. 凸性与不等式

命题 7.45 (AGM 不等式)。对于任意 $x_1, x_2, \dots, x_n \ge 0$，以下不等式成立：

$$\frac{1}{n} \sum_{i=1}^n x_i \ge \sqrt[n]{\prod_{i=1}^n x_i}. \tag{7.20}$$

更一般地，对于任意 $\lambda \in \Delta_n$，有

$$\sum_{i=1}^n \lambda_i x_i \ge \prod_{i=1}^n x_i^{\lambda_i}. \tag{7.21}$$

证明。对凸函数 $f(x) = -\ln(x)$ 应用 Jensen 不等式，我们有对于任意 $x_1, x_2, \dots, x_n > 0$ 和 $\lambda \in \Delta_n$

$$f\left(\sum_{i=1}^n \lambda_i x_i\right) \le \sum_{i=1}^n \lambda_i f(x_i),$$

因此

$$-\ln\left(\sum_{i=1}^n \lambda_i x_i\right) \le -\sum_{i=1}^n \lambda_i \ln(x_i)$$

或

$$\ln\left(\sum_{i=1}^n \lambda_i x_i\right) \ge \sum_{i=1}^n \lambda_i \ln(x_i).$$

对两边取指数函数，我们有

$$\sum_{i=1}^n \lambda_i x_i \ge e^{\sum_{i=1}^n \lambda_i \ln(x_i)},$$

这与广义 AGM 不等式 (7.21) 相同。对所有 $i$ 代入 $\lambda_i = \frac{1}{n}$ 即得特例 (7.20)。我们仅证明了 $x_1, x_2, \dots, x_n$ 全为正数时的 AGM 不等式。然而，如果存在某个 $i$ 使得 $x_i = 0$，不等式显然成立，因此该不等式对任意 $x_1, x_2, \dots, x_n \ge 0$ 均有效。$\square$

广义 AGM 不等式的一个直接推论是 Young 不等式。

引理 7.46 (Young 不等式)。对于任意 $s, t \ge 0$ 和满足 $\frac{1}{p} + \frac{1}{q} = 1$ 的 $p, q > 1$，有

$$st \le \frac{s^p}{p} + \frac{t^q}{q}. \tag{7.22}$$

证明。由广义 AGM 不等式，对于任意 $x, y \ge 0$，有

$$x^{\frac{1}{p}} y^{\frac{1}{q}} \le \frac{x}{p} + \frac{y}{q}.$$

在上述不等式中令 $x = s^p, y = t^q$，即得结果。$\square$

### 第 7 章. 凸函数

**引理 7.47 (Hölder 不等式)。** *对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 和满足 $\frac{1}{p} + \frac{1}{q} = 1$ 的 $p, q \ge 1$，有*

$$|\mathbf{x}^T \mathbf{y}| \le \|\mathbf{x}\|_p \|\mathbf{y}\|_q.$$

**证明。** 首先，如果 $\mathbf{x} = \mathbf{0}$ 或 $\mathbf{y} = \mathbf{0}$，则不等式显然成立。假设 $\mathbf{x} \neq \mathbf{0}$ 且 $\mathbf{y} \neq \mathbf{0}$。对于任意 $i \in \{1, 2, \dots, n\}$，在 (7.22) 中令 $s = \frac{|x_i|}{\|\mathbf{x}\|_p}$ 和 $t = \frac{|y_i|}{\|\mathbf{y}\|_q}$，得到不等式

$$\frac{|x_i y_i|}{\|\mathbf{x}\|_p \|\mathbf{y}\|_q} \le \frac{1}{p} \frac{|x_i|^p}{\|\mathbf{x}\|_p^p} + \frac{1}{q} \frac{|y_i|^q}{\|\mathbf{y}\|_q^q}.$$

对 $i = 1, 2, \dots, n$ 求和，我们得到

$$\frac{\sum_{i=1}^n |x_i y_i|}{\|\mathbf{x}\|_p \|\mathbf{y}\|_p} \le \frac{1}{p} \frac{\sum_{i=1}^n |x_i|^p}{\|\mathbf{x}\|_p^p} + \frac{1}{q} \frac{\sum_{i=1}^n |y_i|^q}{\|\mathbf{y}\|_q^q} = \frac{1}{p} + \frac{1}{q} = 1.$$

因此，由三角不等式有

$$|\mathbf{x}^T \mathbf{y}| \le \sum_{i=1}^n |x_i y_i| \le \|\mathbf{x}\|_p \|\mathbf{y}\|_q. \quad \square$$

当然，当 $p = q = 2$ 时，Hölder 不等式就是 Cauchy-Schwarz 不等式。另一个可由凸性推导出的不等式是 Minkowski 不等式，它表明 $p$-范数（对于 $p \ge 1$）满足三角不等式。

**引理 7.48 (Minkowski 不等式)。** *设 $p \ge 1$。则对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，不等式*

$$\|\mathbf{x} + \mathbf{y}\|_p \le \|\mathbf{x}\|_p + \|\mathbf{y}\|_p$$

*成立。*

**证明。** 对于 $p = 1$，不等式由 $|x_i + y_i| \le |x_i| + |y_i|$ 求和得到。假设 $p > 1$。我们可以假设 $\mathbf{x} \neq \mathbf{0}, \mathbf{y} \neq \mathbf{0}$ 且 $\mathbf{x} + \mathbf{y} \neq \mathbf{0}$。否则，不等式显然成立。函数 $\varphi(t) = t^p$ 在 $\mathbb{R}_+$ 上是凸的，因为对于 $t > 0$，$\varphi''(t) = p(p-1)t^{p-2} > 0$。因此，由凸性的定义，对于任意满足 $\lambda_1 + \lambda_2 = 1$ 的 $\lambda_1, \lambda_2 \ge 0$ 以及 $t, s \ge 0$，有

$$(\lambda_1 t + \lambda_2 s)^p \le \lambda_1 t^p + \lambda_2 s^p.$$

令 $i \in \{1, 2, \dots, n\}$。将 $\lambda_1 = \frac{\|\mathbf{x}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p}, \lambda_2 = \frac{\|\mathbf{y}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p}, t = \frac{|x_i|}{\|\mathbf{x}\|_p}$ 和 $s = \frac{|y_i|}{\|\mathbf{y}\|_p}$ 代入上述不等式，得到

$$\frac{1}{(\|\mathbf{x}\|_p + \|\mathbf{y}\|_p)^p} (|x_i| + |y_i|)^p \le \frac{\|\mathbf{x}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p} \frac{|x_i|^p}{\|\mathbf{x}\|_p^p} + \frac{\|\mathbf{y}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p} \frac{|y_i|^p}{\|\mathbf{y}\|_p^p}.$$

对 $i = 1, 2, \dots, n$ 求和，我们得到

$$\frac{1}{(\|\mathbf{x}\|_p + \|\mathbf{y}\|_p)^p} \sum_{i=1}^n (|x_i| + |y_i|)^p \le \frac{\|\mathbf{x}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p} + \frac{\|\mathbf{y}\|_p}{\|\mathbf{x}\|_p + \|\mathbf{y}\|_p} = 1,$$

因此

$$\sum_{i=1}^{n}(|x_i| + |y_i|)^p \leq (\|\mathbf{x}\|_p + \|\mathbf{y}\|_p)^p.$$

最后，

$$\|\mathbf{x} + \mathbf{y}\|_p = \left(\sum_{i=1}^{n}|x_i + y_i|^p\right)^{1/p} \leq \left(\sum_{i=1}^{n}(|x_i| + |y_i|)^p\right)^{1/p} \leq \|\mathbf{x}\|_p + \|\mathbf{y}\|_p. \quad \square$$

### 习题

7.1. (o) 判断以下每个集合是否为凸集。解释你的选择。

- (i) $C_1 = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|^2 = 1\}$。
- (ii) $C_2 = \{\mathbf{x} \in \mathbb{R}^n : \max_{i=1,2,\dots,n} x_i \leq 1\}$。
- (iii) $C_3 = \{\mathbf{x} \in \mathbb{R}^n : \min_{i=1,2,\dots,n} x_i \leq 1\}$。
- (iv) $C_4 = \{\mathbf{x} \in \mathbb{R}^n_{++} : \prod_{i=1}^{n} x_i \geq 1\}$。

7.2. 证明集合

$$M = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{x}^T \mathbf{Q} \mathbf{x} \leq (\mathbf{a}^T \mathbf{x})^2, \mathbf{a}^T \mathbf{x} \geq 0\},$$

其中 $\mathbf{Q}$ 是一个 $n \times n$ 正定矩阵，$\mathbf{a} \in \mathbb{R}^n$，是一个凸锥。

7.3. (•) 设 $f : \mathbb{R}^n \to \mathbb{R}$ 既是凸函数也是凹函数。证明 $f$ 是一个仿射函数；即存在 $\mathbf{a} \in \mathbb{R}^n$ 和 $b \in \mathbb{R}$，使得对于任意 $\mathbf{x} \in \mathbb{R}^n$，有 $f(\mathbf{x}) = \mathbf{a}^T \mathbf{x} + b$。

7.4. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个连续可微的凸函数。证明对于任意 $\varepsilon > 0$，函数

$$g_{\varepsilon}(\mathbf{x}) = f(\mathbf{x}) + \varepsilon \|\mathbf{x}\|^2$$

是强制的。

7.5. (•) 设 $f : \mathbb{R}^n \to \mathbb{R}$。证明 $f$ 是凸函数当且仅当对于任意 $\mathbf{x} \in \mathbb{R}^n$ 和 $\mathbf{d} \neq 0$，一维函数 $g_{\mathbf{x},\mathbf{d}}(t) = f(\mathbf{x} + t\mathbf{d})$ 是凸函数。

7.6. (•) 证明定理 7.13。

7.7. 设 $C \subseteq \mathbb{R}^n$ 是一个凸集。设 $f$ 是 $C$ 上的凸函数，$g$ 是 $C$ 上的严格凸函数。证明和函数 $f + g$ 在 $C$ 上是严格凸的。

7.8. (i) 设 $f$ 是定义在凸集 $C$ 上的凸函数。假设 $f$ 在 $C$ 上*不是*严格凸的。证明存在 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n (\mathbf{x} \neq \mathbf{y})$，使得 $f$ 在线段 $[\mathbf{x}, \mathbf{y}]$ 上是仿射的。

(ii) 证明函数 $f(x) = x^4$ 在 $\mathbb{R}$ 上是严格凸的，并且对于 $p > 1$，函数 $g(x) = x^p$ 在 $\mathbb{R}_+$ 上是严格凸的。

7.9. 证明对数求和指数函数 $f(\mathbf{x}) = \ln\left(\sum_{i=1}^{n} e^{x_i}\right)$ 在 $\mathbb{R}^n$ 上*不是*严格凸的。

7.10. 证明以下函数在指定的定义域 $C$ 上是凸函数：

- (i) $f(x_1, x_2, x_3) = -\sqrt{x_1 x_2} + 2x_1^2 + 2x_2^2 + 3x_3^2 - 2x_1 x_2 - 2x_2 x_3$ 在 $\mathbb{R}^3_{++}$ 上。
- (ii) $f(\mathbf{x}) = \|\mathbf{x}\|^4$ 在 $\mathbb{R}^n$ 上。
- (iii) $f(\mathbf{x}) = \sum_{i=1}^{n} x_i \ln(x_i) - (\sum_{i=1}^{n} x_i) \ln(\sum_{i=1}^{n} x_i)$ 在 $\mathbb{R}^n_{++}$ 上。
- (iv) $f(\mathbf{x}) = \sqrt{\mathbf{x}^T \mathbf{Q} \mathbf{x} + 1}$ 在 $\mathbb{R}^n$ 上，其中 $\mathbf{Q} \succeq 0$ 是一个 $n \times n$ 矩阵。

(v) $f(x_1, x_2, x_3) = \max\{\sqrt{x_1^2 + x_2^2 + 20x_3^2 - x_1x_2 - 4x_2x_3 + 1}, (x_1^2 + x_2^2 + x_1 + x_2 + 2)^2\}$，定义域为 $\mathbb{R}^3$。

(vi) $f(x_1, x_2) = (2x_1^2 + 3x_2^2)(\frac{1}{2}x_1^2 + \frac{1}{3}x_2^2)$。

(vii) $f(x_1, x_2) = x_1^6 - x_1^3 - \min\{x_1 + x_2, -x_1^2 - 2x_1x_2 - 2x_2^2\}$，定义域为 $\{\mathbf{x} \in \mathbb{R}^2 : x_1 \geq 1\}$。

(viii) $f(x_1, x_2) = \frac{5x_1^2 + 2x_2^2 - 2x_1x_2 + 2x_1 + 2x_2 + 3}{2x_1 + 3x_2}$，定义域为 $\mathbb{R}_{++}^2$。

(ix) $f(x_1, x_2, x_3) = \sqrt{x_1^2 + 2x_2^2 + 2x_3^2 + 2x_1x_2 + 2x_1x_3 + 7}$，定义域为 $\mathbb{R}^3$。

(x) $f(x_1, x_2) = \frac{x_1^2}{x_2} - 2\frac{x_1}{x_2} + \frac{2}{x_2} - \min\{\sqrt{x_1 + 2x_2}, 3\}$，定义域为 $\mathbb{R}_{++}^2$。

(xi) $f(\mathbf{x}) = -\sqrt{1 - \|\mathbf{x}\|^2}$，定义域为 $B[0, 1] = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\| \leq 1\}$，其中 $\|\cdot\|$ 表示任意范数。

(xii) $f(\mathbf{x}) = -(\sum_{i=1}^n \sqrt{x_i})^2$，定义域为 $\mathbb{R}_{++}^n$。

7.11. 设 $\mathbf{A} \in \mathbb{R}^{m \times n}$，函数 $f : \mathbb{R}^n \to \mathbb{R}$ 定义为
$$f(\mathbf{x}) = \ln\left(\sum_{i=1}^m e^{\mathbf{A}_i \mathbf{x}}\right),$$
其中 $\mathbf{A}_i$ 是 $\mathbf{A}$ 的第 $i$ 行。证明 $f$ 在 $\mathbb{R}^n$ 上是凸函数。

7.12. 证明以下集合是 $\mathbb{R}^{n+2}$ 的一个凸子集：
$$C = \left\{ \begin{pmatrix} \mathbf{x} \\ y \\ z \end{pmatrix} : \|\mathbf{x}\|^2 \leq yz, \mathbf{x} \in \mathbb{R}^n, y, z \in \mathbb{R}_+ \right\}.$$

7.13. 证明函数 $f(x_1, x_2, x_3) = -e^{(-x_1 + x_2 - 2x_3)^2}$ 在 $\mathbb{R}^n$ 上不是凸函数。

7.14. ($\bullet$) 证明几何平均函数 $f(\mathbf{x}) = \sqrt[n]{\prod_{i=1}^n x_i}$ 在 $\mathbb{R}_{++}^n$ 上是凹函数。它在 $\mathbb{R}_{++}^n$ 上是严格凹函数吗？

7.15. (i) 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个凸函数，且关于其每个变量分别单调不减；即对于任意 $i \in \{1, 2, \dots, n\}$ 和固定的 $x_1, x_2, \dots, x_{i-1}, x_{i+1}, \dots, x_n$，一维函数
$$g_i(y) = f(x_1, x_2, \dots, x_{i-1}, y, x_{i+1}, \dots, x_n)$$
关于 $y$ 单调不减。设 $h_1, h_2, \dots, h_n : \mathbb{R}^p \to \mathbb{R}$ 是凸函数。证明复合函数
$$r(z_1, z_2, \dots, z_p) = f(h_1(z_1, z_2, \dots, z_p), \dots, h_n(z_1, z_2, \dots, z_p))$$
是凸函数。

(ii) 证明函数 $f(x_1, x_2) = \ln(e^{x_1^2 + x_2^2} + e^{\sqrt{x_1^2 + 1}})$ 在 $\mathbb{R}^2$ 上是凸函数。

7.16. 设 $f$ 是 $\mathbb{R}^n$ 上的凸函数，$\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 且 $\alpha > 0$。定义 $\mathbf{z} = \mathbf{x} + \frac{1}{\alpha}(\mathbf{x} - \mathbf{y})$。证明
$$f(\mathbf{y}) \geq f(\mathbf{x}) + \alpha(f(\mathbf{x}) - f(\mathbf{z})).$$

7.17. 设 $f$ 是凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。设 $\mathbf{x}_1, \mathbf{x}_3 \in C$ 且 $\mathbf{x}_2 \in [\mathbf{x}_1, \mathbf{x}_3]$。证明如果 $\mathbf{x}_1, \mathbf{x}_2, \mathbf{x}_3$ 互不相同，则
$$\frac{f(\mathbf{x}_3) - f(\mathbf{x}_2)}{\|\mathbf{x}_3 - \mathbf{x}_2\|} \geq \frac{f(\mathbf{x}_2) - f(\mathbf{x}_1)}{\|\mathbf{x}_2 - \mathbf{x}_1\|}.$$

### 练习题

7.18. ($\bullet$) 设 $\phi : \mathbb{R}_{++} \to \mathbb{R}$ 是一个凸函数。则函数 $f : \mathbb{R}_{++}^2 \to \mathbb{R}$ 定义为
$$f(x,y) = y\phi\left(\frac{x}{y}\right), \quad x,y > 0,$$
在 $\mathbb{R}_{++}^2$ 上是凸函数。

7.19. 证明函数 $f(x,y) = -x^p y^{1-p} (0 < p < 1)$ 在 $\mathbb{R}_{++}^2$ 上是凸函数。

7.20. 设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的函数。证明 $f$ 是拟凸函数当且仅当
$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \max\{f(\mathbf{x}), f(\mathbf{y})\} \quad \text{对于任意 } \mathbf{x}, \mathbf{y} \in C, \lambda \in [0, 1].$$

7.21. 设 $f(\mathbf{x}) = \frac{g(\mathbf{x})}{h(\mathbf{x})}$，其中 $g$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数，$h(\mathbf{x}) = \mathbf{a}^T \mathbf{x} + b$，其中 $\mathbf{a} \in \mathbb{R}^n$，$b \in \mathbb{R}$。假设对于所有 $\mathbf{x} \in C$ 有 $h(\mathbf{x}) > 0$。证明 $f$ 在 $C$ 上是拟凸函数。

7.22. 给出一个例子，说明两个拟凸函数的和*不是*拟凸函数。

7.23. ($\bullet$) 设 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中 $\mathbf{A}$ 是 $n \times n$ 对称矩阵，$\mathbf{b} \in \mathbb{R}^n$，$c \in \mathbb{R}$。证明 $f$ 是*拟凸函数*当且仅当 $\mathbf{A} \succeq 0$。

7.24. 函数 $f : C \to \mathbb{R}$ 在凸集 $C \subseteq \mathbb{R}^n$ 上被称为*对数凹函数*，如果对于任意 $\mathbf{x} \in C$ 有 $f(\mathbf{x}) > 0$ 且 $\log(f)$ 在 $C$ 上是凹函数。

(i) 证明函数 $f(\mathbf{x}) = \frac{1}{\sum_{i=1}^n \frac{1}{x_i}}$ 在 $\mathbb{R}_{++}^n$ 上是对数凹函数。

(ii) 证明函数 $f(x) = \frac{e^x}{1+e^x}$ 是对数凹函数。

(iii) 证明函数 $f(\mathbf{x}) = \frac{\prod_{i=1}^n x_i}{\sum_{i=1}^n x_i}$ 在 $\mathbb{R}_{++}^n$ 上是对数凹函数。

(iv) 设 $f$ 是 $\mathbb{R}$ 上的二次连续可微函数，且对于所有 $x \in \mathbb{R}$ 满足 $f(x) > 0$。证明 $f$ 是对数凹函数当且仅当对于所有 $x \in \mathbb{R}$ 有 $f''(x)f(x) \leq (f'(x))^2$。

7.25. 证明如果 $f$ 和 $g$ 是 $\mathbb{R}$ 上的凸函数、二次可微、单调不减且为正函数，则它们的乘积 $fg$ 在 $\mathbb{R}$ 上是凸函数。通过一个例子说明正性假设对于建立凸性是必要的。

7.26. ($\bullet$) 设 $C$ 是 $\mathbb{R}^n$ 的一个凸子集。函数 $f$ 在 $C$ 上被称为*强凸函数*，如果存在 $\sigma > 0$ 使得函数 $f(\mathbf{x}) - \frac{\sigma}{2}\|\mathbf{x}\|^2$ 在 $C$ 上是凸函数。参数 $\sigma$ 被称为*强凸性参数*。在以下问题中，$C$ 是给定的 $\mathbb{R}^n$ 的凸子集。

(i) 证明 $f$ 在 $C$ 上是强凸函数且参数为 $\sigma$ 当且仅当对于任意 $\mathbf{x}, \mathbf{y} \in C$ 和 $\lambda \in [0, 1]$ 有
$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y}) - \frac{\sigma}{2}\lambda(1-\lambda)\|\mathbf{x}-\mathbf{y}\|^2.$$

(ii) 证明 $C$ 上的强凸函数也是 $C$ 上的严格凸函数。

(iii) 假设 $f$ 在 $C$ 上连续可微。证明 $f$ 在 $C$ 上是强凸函数且参数 $\sigma > 0$ 当且仅当对于任意 $\mathbf{x}, \mathbf{y} \in C$ 有
$$f(\mathbf{y}) \geq f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{y}-\mathbf{x}) + \frac{\sigma}{2}\|\mathbf{x}-\mathbf{y}\|^2.$$

(iv) 假设 $f$ 在 $C$ 上连续可微。证明 $f$ 在 $C$ 上是强凸函数且参数 $\sigma > 0$ 当且仅当对于任意 $\mathbf{x}, \mathbf{y} \in C$ 有
$$(\nabla f(\mathbf{x}) - \nabla f(\mathbf{y}))^T(\mathbf{x} - \mathbf{y}) \geq \sigma \|\mathbf{x} - \mathbf{y}\|^2.$$

(v) 假设 $f$ 在 $C$ 上二次连续可微且 $C$ 是开集。证明 $f$ 在 $C$ 上是强凸函数且参数 $\sigma > 0$ 当且仅当对于任意 $\mathbf{x} \in C$ 有 $\nabla^2 f(\mathbf{x}) \succeq \sigma \mathbf{I}$。

7.27. (i) 证明函数 $f(\mathbf{x}) = \sqrt{1 + \|\mathbf{x}\|^2}$ 在 $\mathbb{R}^n$ 上是严格凸函数，但在 $\mathbb{R}^n$ 上不是强凸函数。

(ii) 证明二次函数 $f(\mathbf{x}) = \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c$，其中 $\mathbf{A} = \mathbf{A}^T \in \mathbb{R}^{n \times n}, \mathbf{b} \in \mathbb{R}^n, c \in \mathbb{R}$，是强凸函数当且仅当 $\mathbf{A} \succ 0$，且此时强凸性参数为 $2\lambda_{\min}(\mathbf{A})$。

7.28. 设 $f \in C_L^{1,1}(\mathbb{R}^n)$ 是一个凸函数。对于固定的 $\mathbf{x} \in \mathbb{R}^n$，定义函数
$$g_{\mathbf{x}}(\mathbf{y}) = f(\mathbf{y}) - \nabla f(\mathbf{x})^T \mathbf{y}.$$

(i) 证明 $\mathbf{x}$ 是 $g_{\mathbf{x}}$ 在 $\mathbb{R}^n$ 上的极小值点。

(ii) 证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 有
$$g_{\mathbf{x}}(\mathbf{x}) \leq g_{\mathbf{x}}(\mathbf{y}) - \frac{1}{2L} \|\nabla g_{\mathbf{x}}(\mathbf{y})\|^2.$$

(iii) 证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 有
$$f(\mathbf{y}) \leq f(\mathbf{x}) + \nabla f(\mathbf{x})^T(\mathbf{x} - \mathbf{y}) - \frac{1}{2L} \|\nabla f(\mathbf{x}) - \nabla f(\mathbf{y})\|^2.$$

(iv) 证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 有
$$\langle \nabla f(\mathbf{x}) - \nabla f(\mathbf{y}), \mathbf{x} - \mathbf{y} \rangle \geq \frac{1}{L} \|\nabla f(\mathbf{x}) - \nabla f(\mathbf{y})\|^2.$$

7.29. ($\bullet$) 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{\infty\}$ 是一个扩展实值函数。证明 $f$ 是凸函数当且仅当 $\text{epi}(f)$ 是凸集。

7.30. 证明集合 $S = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{x}^T \mathbf{Q} \mathbf{x} \leq 1\}$ 的支撑函数，其中 $\mathbf{Q} \succ 0$，为 $\sigma_S(\mathbf{y}) = \sqrt{\mathbf{y}^T \mathbf{Q}^{-1} \mathbf{y}}$。

7.31. 设 $S = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} \leq b\}$，其中 $0 \neq \mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。求支撑函数 $\sigma_S$。

7.32. 设 $p > 1$。证明 $S = \{\mathbf{x} \in \mathbb{R}^n : \|\mathbf{x}\|_p \leq 1\}$ 的支撑函数为 $\sigma_S(\mathbf{y}) = \|\mathbf{y}\|_q$，其中 $q$ 由关系式 $\frac{1}{p} + \frac{1}{q} = 1$ 定义。

7.33. ($\bullet$) 设 $f_0, f_1, \dots, f_m$ 是 $\mathbb{R}^n$ 上的凸函数，并考虑扰动函数
$$F(\mathbf{b}) = \min_{\mathbf{x}} \{f_0(\mathbf{x}) : f_i(\mathbf{x}) \leq b_i, i = 1, 2, \dots, m\}.$$
假设对于任意 $\mathbf{b} \in \mathbb{R}^m$，上述 $F(\mathbf{b})$ 定义中的最小化问题都有最优解。证明 $F$ 在 $\mathbb{R}^m$ 上是凸函数。

## 7.34. 设 $C \subseteq \mathbb{R}^n$ 是一个凸集，$\phi_1, \dots, \phi_m$ 是 $C$ 上的凸函数。令 $U$ 为 $\mathbb{R}^m$ 的如下子集：

$$U = \{\mathbf{y} \in \mathbb{R}^m : \phi_1(\mathbf{x}) \leq y_1, \dots, \phi_m(\mathbf{x}) \leq y_m \text{ 对于某个 } \mathbf{x} \in C\}.$$

证明 $U$ 是一个凸集。

#### 7.35. ($ullet$) 求解以下问题的最优解

$$\begin{aligned}
\max \quad & 57x_1^2 + 65x_2^2 + 17x_3^2 + 96x_1x_2 - 32x_1x_3 + 8x_2x_3 + 27x_1 - 84x_2 + 20x_3 \\
\text{s.t.} \quad & x_1 + x_2 + x_3 = 1, \\
& x_1, x_2, x_3 \geq 0.
\end{aligned}$$

提示：利用单位单纯形 $\Delta_n$ 的极点是 $\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$ 这一事实。

## 7.36. 证明对于任意 $x_1, x_2, \dots, x_n \in \mathbb{R}$，以下不等式成立：

$$\frac{\sum_{i=1}^n x_i}{n} \leq \sqrt{\frac{\sum_{i=1}^n x_i^2}{n}}.$$

## 7.37. 证明对于任意 $x_1, x_2, \dots, x_n \in \mathbb{R}_{++}$，以下不等式成立：

$$\frac{\sum_{i=1}^n x_i^2}{\sum_{i=1}^n x_i} \leq \sqrt{\frac{\sum_{i=1}^n x_i^3}{\sum_{i=1}^n x_i}}.$$

## 7.38. 设 $x_1, x_2, \dots, x_n > 0$ 满足 $\sum_{i=1}^n x_i = 1$。证明

$$\sum_{i=1}^n \frac{x_i}{\sqrt{1 - x_i}} \geq \sqrt{\frac{n}{n - 1}}.$$

#### 7.39. 证明对于任意 $a, b, c > 0$，以下不等式成立：

$$\frac{9}{a + b + c} \leq 2\left(\frac{1}{a + b} + \frac{1}{b + c} + \frac{1}{c + a}\right).$$

## 7.40. (i) 证明函数 $f(x) = \frac{1}{1 + e^x}$ 在 $[0, \infty)$ 上是严格凸的。

(ii) 证明对于任意 $a_1, a_2, \dots, a_n \geq 1$，不等式

$$\sum_{i=1}^n \frac{1}{1 + a_i} \geq \frac{n}{1 + \sqrt[n]{a_1 a_2 \cdots a_n}}$$

成立。

#### 7.41. 考虑函数 $f(x_1, x_2, x_3) = 2x_1^2 + x_2^2 - x_3^2 + 2x_1 - 3x_2 + 4x_3$。

(i) 证明对于任意 $\alpha \in \mathbb{R}$，函数 $g_{\alpha}(x_1, x_2) = f(x_1, x_2, \alpha)$ 是凸的。

(ii) ($\circ$) 利用 (i) 的结果求解以下问题的最优解

$$\begin{aligned}
\max_{\mathbf{x} \in \mathbb{R}^3} \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & x_1 + x_2 + x_3 = 1, \\
& x_1, x_2, x_3 \geq 0.
\end{aligned}$$

## 7.42. (●) 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是一个凸函数，$\mathbf{x}, \mathbf{d} \in \mathbb{R}^n$ 满足 $\mathbf{d} \neq 0$。假设存在 $\delta > 0$ 使得
$$f(\mathbf{x} + \lambda \mathbf{d}) \geq f(\mathbf{x}) \text{ 对于所有 } \lambda \in (0, \delta).$$
证明函数 $g(\lambda) \equiv f(\mathbf{x} + \lambda \mathbf{d})$ 在 $[0, \delta)$ 上是非递减的。

## 7.43. 设 $\varphi : \mathbb{R}_{++} \to \mathbb{R}$ 是一个给定的凸函数。定义 $D_{\varphi} : \mathbb{R}_{++}^n \times \mathbb{R}_{++}^n \to \mathbb{R}$ 为
$$D_{\varphi}(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^n y_j \varphi\left(\frac{x_j}{y_j}\right).$$
(i) 证明 $D_{\varphi}$ 在 $\mathbb{R}_{++}^n \times \mathbb{R}_{++}^n$ 上是凸的。
(ii) 证明对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}_{++}^n$，以下不等式成立：
$$D_{\varphi}(\mathbf{x}, \mathbf{y}) \geq \left(\sum_{j=1}^n y_j\right) \varphi\left(\frac{\sum_{j=1}^n x_j}{\sum_{j=1}^n y_j}\right).$$

## 7.44. (●) 设 $S \subseteq \mathbb{R}^n$ 是非空闭集。令 $d_S$ 为距离函数：
$$d_S(\mathbf{x}) \equiv \min_{\mathbf{y} \in S} \|\mathbf{y} - \mathbf{x}\|.$$
证明函数 $f_S(\mathbf{x}) \equiv \|\mathbf{x}\|^2 - d_S^2(\mathbf{x})$ 是凸的。

## 7.45. Huber 函数 $H_{\mu} : \mathbb{R}^n \to \mathbb{R}$（$\mu > 0$ 是给定参数）定义为
$$H_{\mu}(\mathbf{x}) = \begin{cases} \frac{\|\mathbf{x}\|^2}{2\mu}, & \|\mathbf{x}\| \leq \mu, \\ \|\mathbf{x}\| - \frac{\mu}{2}, & \text{其他}. \end{cases}$$
(i) 证明 $H_{\mu}(\mathbf{x}) = \max_{\mathbf{y}} \left\{ \langle \mathbf{x}, \mathbf{y} \rangle - \frac{\mu}{2} \|\mathbf{y}\|^2 : \|\mathbf{y}\| \leq 1 \right\}$。
(ii) 证明 $H_{\mu}$ 是一个凸函数。

## 7.46. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是连续可微的。假设 $f$ 满足
$$f(\mathbf{y}) \leq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle + \frac{L}{2} \|\mathbf{y} - \mathbf{x}\|^2 \text{ 对于任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n.$$
证明函数 $g(\mathbf{x}) = \frac{L}{2} \|\mathbf{x}\|^2 - f(\mathbf{x})$ 是凸的。

#### 7.47. (○) 求解以下问题的最优解
$$\min_{\mathbf{x} \in \mathbb{R}_{++}^n} \left\{ \sum_{j=1}^n x_j - \frac{1}{n} \sum_{j=1}^n \log(x_j) - \log\left(\sum_{j=1}^n x_j\right) \right\}.$$

#### 7.48. 考虑优化问题
$$(\text{P}) \quad \min \left\{ \frac{f(\mathbf{x})}{g(\mathbf{x})} : \mathbf{x} \in S \right\},$$
其中 $f$ 和 $g$ 在 $S$ 上连续，$S$ 是非空紧集。进一步假设对于任意 $\mathbf{x} \in S$，$g(\mathbf{x}) > 0$。定义一维函数
$$h(t) = \min_{\mathbf{x} \in S} \{ f(\mathbf{x}) - t g(\mathbf{x}) \}.$$

(i) 证明 $h$ 是凹的。
(ii) 证明 $h$ 是严格递减的。
(iii) 证明存在唯一的 $\tilde{t} \in \mathbb{R}$ 使得 $h(\tilde{t}) = 0$。
(iv) 证明 $\tilde{t} = v^*$，其中 $v^*$ 是问题 (P) 的最优值。

## 7.49. (•) 设 $f, g : \mathbb{R}^n \to \mathbb{R}$ 是两个非负凸函数。假设以下条件成立：
$$(f(\mathbf{y}) - f(\mathbf{x}))(g(\mathbf{x}) - g(\mathbf{y})) \leq 0 \text{ 对于任意 } \mathbf{x}, \mathbf{y} \in \mathbb{R}^n.$$
证明 $h(\mathbf{x}) \equiv f(\mathbf{x})g(\mathbf{x})$ 是凸的。

## 7.50. 证明函数 $f : [0, 1]^n \to \mathbb{R}$ 定义为
$$f(\mathbf{x}) = -\sqrt{-\sum_{j=1}^n x_j \log(x_j)}$$
是凸的。

## 7.51. [14, Ex. 3.31] 设 $f : \mathbb{R}^n \to \mathbb{R}_+$ 是一个非负凸函数，定义 $g : \mathbb{R}^n \to \mathbb{R}_+$ 为
$$g(\mathbf{x}) = \min_{\alpha > 0} \frac{f(\alpha \mathbf{x})}{\alpha}.$$
(i) 证明 $g$ 是正齐次的，即对于所有 $\beta \in \mathbb{R}_+$ 和 $\mathbf{x} \in \mathbb{R}^n$，$g(\beta \mathbf{x}) = \beta g(\mathbf{x})$。
(ii) 证明 $g$ 是凸的。
(iii) 证明 $g$ 是 $f$ 的最大正齐次下界：如果 $h$ 是正齐次的且对于所有 $\mathbf{x} \in \mathbb{R}^n$ 有 $h(\mathbf{x}) \leq f(\mathbf{x})$，那么对于所有 $\mathbf{x} \in \mathbb{R}^n$ 有 $h(\mathbf{x}) \leq g(\mathbf{x})$。

### 部分问题的完整解答与最终答案

7.1. (i) 非凸。(ii) 凸。(iii) 非凸。(iv) 凸。

7.3. 定义 $g(\mathbf{x}) \equiv f(\mathbf{x}) - f(0)$。则 $g(0) = 0$。由于 $g$ 既是凸的又是凹的，以下两个性质成立：

A. 对于任意 $\mathbf{x}_1, \dots, \mathbf{x}_k \in \mathbb{R}^n$ 和 $\lambda \in \Delta_k$，等式 $g\left(\sum_{i=1}^k \lambda_i \mathbf{x}_i\right) = \sum_{i=1}^k \lambda_i g(\mathbf{x}_i)$ 成立。

B. 对于任意 $\mathbf{x} \in \mathbb{R}^n$，$g(-\mathbf{x}) = -g(\mathbf{x})$ 成立。

性质 B 源于以下事实：$0 = g(0) = g\left(\frac{1}{2}\mathbf{x} + \frac{1}{2}(-\mathbf{x})\right) = \frac{1}{2}g(\mathbf{x}) + \frac{1}{2}g(-\mathbf{x})$。

令 $i \in \{1, 2, \dots, n\}$。我们将证明对于任意 $\alpha \in \mathbb{R}$，$g(\alpha \mathbf{e}_i) = \alpha g(\mathbf{e}_i)$ 成立。如果 $0 \leq \alpha \leq 1$，则由性质 A，
$$g(\alpha \mathbf{e}_i) = g(\alpha \mathbf{e}_i + (1 - \alpha)0) = \alpha g(\mathbf{e}_i) + (1 - \alpha)g(0) = \alpha g(\mathbf{e}_i),$$
符合要求。现在，假设 $\alpha > 1$。则由性质 A，
$$g(\mathbf{e}_i) = g\left(\frac{1}{\alpha} \alpha \mathbf{e}_i + \left(1 - \frac{1}{\alpha}\right)0\right) = \frac{1}{\alpha} g(\alpha \mathbf{e}_i) + \left(1 - \frac{1}{\alpha}\right)g(0) = \frac{1}{\alpha} g(\alpha \mathbf{e}_i),$$
表明

(*) $g(\alpha \mathbf{e}_i) = \alpha g(\mathbf{e}_i)$

对于所有 $\alpha \geq 0$ 成立。由性质 B，该等式对于负的 $\alpha$ 也成立。我们现在准备证明 $g$ 是一个线性函数。事实上，由性质 A 和 (*)，对于任意 $\mathbf{x} \in \mathbb{R}^n$，

$g(\mathbf{x}) = g\left(\frac{1}{n} \sum_{i=1}^n (n x_i) \mathbf{e}_i\right) = \frac{1}{n} \sum_{i=1}^n g(n x_i \mathbf{e}_i) = \sum_{i=1}^n g(\mathbf{e}_i) x_i = \mathbf{a}^T \mathbf{x}$，

其中对于所有 $i$，$a_i = g(\mathbf{e}_i)$。最后，由 $g$ 的定义，我们得到 $f(\mathbf{x}) = \mathbf{a}^T \mathbf{x} + b$，其中 $b = f(0)$。

7.5. 假设 $f$ 是凸的，并令 $\mathbf{x}, \mathbf{d} \in \mathbb{R}^n (\mathbf{d} \neq 0)$。那么由于 $g_{\mathbf{x}, \mathbf{d}}$ 是通过对 $f$ 进行变量的仿射变换构造的，因此 $g_{\mathbf{x}, \mathbf{d}}$ 是凸的。为了证明相反的方向，假设对于任意 $\mathbf{x}, \mathbf{d} \in \mathbb{R}^n, \mathbf{d} \neq 0$，$g_{\mathbf{x}, \mathbf{d}}$ 是凸的。为了证明 $f$ 是凸的，取 $\mathbf{x} \neq \mathbf{y} \in \mathbb{R}^n$ 并令 $\lambda \in [0, 1]$。那么由于 $g_{\mathbf{x}, \mathbf{y}-\mathbf{x}}$ 是凸的，因此

$g_{\mathbf{x}, \mathbf{y}-\mathbf{x}}(1-\lambda) \leq \lambda g_{\mathbf{x}, \mathbf{y}-\mathbf{x}}(0) + (1-\lambda) g_{\mathbf{x}, \mathbf{y}-\mathbf{x}}(1)$，

这等价于 $f(\lambda \mathbf{x} + (1-\lambda) \mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda) f(\mathbf{y})$，从而确立了 $f$ 的凸性。

7.6. 令 $\mathbf{x}, \mathbf{y} \in C$ 是两个不同的向量。那么由线性近似定理（定理 1.24），存在 $\mathbf{z} \in [\mathbf{x}, \mathbf{y}]$ 使得

$f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y}-\mathbf{x}) + \frac{1}{2} (\mathbf{y}-\mathbf{x})^T \nabla^2 f(\mathbf{z}) (\mathbf{y}-\mathbf{x})$。

由于 $\nabla^2 f(\mathbf{z}) > 0$ 且 $\mathbf{x} \neq \mathbf{y}$，我们得出结论 $(\mathbf{y}-\mathbf{x})^T \nabla^2 f(\mathbf{z}) (\mathbf{y}-\mathbf{x}) > 0$，因此对于任意两个不同的向量 $\mathbf{x}, \mathbf{y} \in C$，$f(\mathbf{y}) > f(\mathbf{x}) + \nabla f(\mathbf{x})^T (\mathbf{y}-\mathbf{x})$。因此，由定理 7.7，$f$ 在 $C$ 上是严格凸的。

7.14. 我们首先注意到该函数在 $\mathbb{R}^n_{++}$ 上不是*严格*凹的，因为它在直线 $\{\mathbf{y} \mathbf{e} : y > 0\}$ 上是线性的。事实上，对于任意 $y > 0$，$f(y \mathbf{e}) = \sqrt[n]{y^n} = y$。为了证明 $f$ 确实是凹的，注意

$\nabla f(\mathbf{x}) = \frac{1}{n} \sqrt[n]{\prod_{i=1}^n x_i} \begin{pmatrix} 1/x_1 \\ \vdots \\ 1/x_n \end{pmatrix}$

和

$\nabla^2 f(\mathbf{x})_{ij} = \begin{cases} \frac{1}{n} \left(\frac{1}{n} - 1\right) \sqrt[n]{\prod_{i=1}^n x_i} \frac{1}{x_i^2}, & i = j, \\ \frac{1}{n^2} \sqrt[n]{\prod_{i=1}^n x_i} \frac{1}{x_i x_j}, & \text{其他}. \end{cases}$

因此，我们需要证明形如

$A_{i,j} = \begin{cases} (n-1) d_i^2, & i = j, \\ -d_i d_j, & i \neq j, \end{cases}$

的矩阵是半正定的，其中 $\mathbf{d} \in \mathbb{R}^n_{++}$。事实上，对于任意 $\mathbf{v} \in \mathbb{R}^n$，我们有

$\mathbf{v}^T \mathbf{A} \mathbf{v} = n \sum_{i=1}^n d_i^2 v_i^2 - \left(\sum_{i=1}^n d_i v_i\right)^2$。

令 $\mathbf{s} = \mathbf{e}, \mathbf{t} = \mathbf{d} \circ \mathbf{v}$（逐分量乘积），我们由柯西-施瓦茨不等式可得：
$$\mathbf{v}^T \mathbf{A} \mathbf{v} = \|\mathbf{s}\|^2 \|\mathbf{t}\|^2 - (\mathbf{s}^T \mathbf{t})^2 \ge 0,$$
从而确立了 $\mathbf{A}$ 的半正定性，进而也证明了几何平均函数在正象限上的凹性。

7.18. 假设 $(x_1, y_1), (x_2, y_2) \in \mathbb{R}_{++}^2$，且 $\lambda \in [0, 1]$。则
$$f(\lambda(x_1, y_1) + (1-\lambda)(x_2, y_2)) = (\lambda y_1 + (1-\lambda)y_2) \phi\left(\frac{\lambda x_1 + (1-\lambda)x_2}{\lambda y_1 + (1-\lambda)y_2}\right)$$
$$= (\lambda y_1 + (1-\lambda)y_2) \phi\left(\frac{\lambda y_1}{\lambda y_1 + (1-\lambda)y_2} \cdot \frac{x_1}{y_1} + \frac{(1-\lambda)y_2}{\lambda y_1 + (1-\lambda)y_2} \cdot \frac{x_2}{y_2}\right)$$
$$\stackrel{\phi \text{ 凸}}{\le} (\lambda y_1 + (1-\lambda)y_2) \left[\frac{\lambda y_1}{\lambda y_1 + (1-\lambda)y_2} \phi\left(\frac{x_1}{y_1}\right) + \frac{(1-\lambda)y_2}{\lambda y_1 + (1-\lambda)y_2} \phi\left(\frac{x_2}{y_2}\right)\right]$$
$$= \lambda f(x_1, y_1) + (1-\lambda)f(x_2, y_2),$$
从而确立了 $f$ 的凸性。

7.23. 若 $\mathbf{A} \succeq 0$，则由定理 7.10 可知 $f$ 是凸函数，因此也是拟凸函数。现在假设 $f$ 是拟凸函数，并反设 $\mathbf{A}$ 不是半正定的。因此，$\mathbf{A}$ 至少有一个负特征值。让我们考虑 $\mathbf{A}$ 的一个谱分解：
$$\mathbf{A} = \mathbf{U} \mathbf{D} \mathbf{U}^T,$$
其中 $\mathbf{U}$ 是正交矩阵，$\mathbf{D} = \text{diag}(d_1, d_2, \dots, d_n)$ 是包含 $\mathbf{A}$ 所有特征值的对角矩阵，且不失一般性地假设 $d_1 < 0$。对于任意 $\alpha \in \mathbb{R}$，我们可以写成
$$\text{Lev}(f, \alpha) = \{\mathbf{x} \in \mathbb{R}^n : f(\mathbf{x}) \le \alpha\} = \{\mathbf{U} \mathbf{y} : f(\mathbf{U} \mathbf{y}) \le \alpha\} = \mathbf{U} C_{\alpha},$$
其中 $C_{\alpha} = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{y}^T \mathbf{D} \mathbf{y} + 2(\mathbf{U}^T \mathbf{b})^T \mathbf{y} + c \le \alpha\}$。由于 $f$ 是拟凸的，因此 $\text{Lev}(f, \alpha)$，进而 $C_{\alpha}$，是凸集。考虑由 $A(t) = \binom{t}{\mathbf{0}_{n-1}}$ 定义的线性映射 $A : \mathbb{R} \to \mathbb{R}^n$。那么 $A^{-1}(C_{\alpha}) = E_{\alpha}$，其中
$$E_{\alpha} = \{t \in \mathbb{R} : d_1 t^2 + 2\beta t + c - \alpha \le 0\},$$
且 $\beta = (\mathbf{U}^T \mathbf{b})_1$。因此我们得出结论：对于任意 $\alpha \in \mathbb{R}$，$E_{\alpha}$ 是凸集。然而，对于 $\alpha < c - \frac{\beta^2}{d_1}$，相应的二次方程有两个不同的根，并且由于 $d_1 < 0$，集合 $E_{\alpha}$ 是两个不相交区间的并集，因此不是凸集。我们由此得出了矛盾，从而可以推断出 $\mathbf{A}$ 是半正定的。

7.26. (i) 函数 $f$ 在 $C$ 上关于参数 $\sigma > 0$ 是强凸的，当且仅当 $g(\mathbf{x}) = f(\mathbf{x}) - \frac{\sigma}{2} \|\mathbf{x}\|^2$ 在 $C$ 上是凸的，这等价于对于任意 $\mathbf{x}, \mathbf{y} \in C$ 和 $\lambda \in [0, 1]$，不等式
$$g(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \le \lambda g(\mathbf{x}) + (1-\lambda)g(\mathbf{y})$$
成立。上述不等式等同于
$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) - \frac{\sigma}{2} \|\lambda \mathbf{x} + (1-\lambda)\mathbf{y}\|^2 \le \lambda \left(f(\mathbf{x}) - \frac{\sigma}{2} \|\mathbf{x}\|^2\right) + (1-\lambda) \left(f(\mathbf{y}) - \frac{\sigma}{2} \|\mathbf{y}\|^2\right),$$
结合恒等式
$$\lambda \|\mathbf{x}\|^2 + (1-\lambda) \|\mathbf{y}\|^2 - \|\lambda \mathbf{x} + (1-\lambda)\mathbf{y}\|^2 = \lambda(1-\lambda) \|\mathbf{x} - \mathbf{y}\|^2,$$
即可得到所需结果。

(ii) 如果 $\mathbf{x}, \mathbf{y} \in C$ 不同且 $\lambda \in (0, 1)$，那么由 (i) 部分的结果，

$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y}) - \frac{\sigma}{2}\lambda(1-\lambda)\|\mathbf{x}-\mathbf{y}\|^2 < \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y}),$$

从而确立了 $f$ 的严格凸性。

(iii) $f$ 关于参数 $\sigma > 0$ 是强凸的，当且仅当 $g$（如 (i) 中所定义）在 $C$ 上是凸的，而根据定理 7.6，这等价于梯度不等式的有效性：

$$g(\mathbf{y}) \geq g(\mathbf{x}) + \nabla g(\mathbf{x})^T(\mathbf{y}-\mathbf{x}) \text{ 对于任意 } \mathbf{x}, \mathbf{y} \in C.$$

将 $g$ 的定义代入上式，即得结果。

(iv) 由与前面部分类似的论证可得，但这里我们使用了定理 7.11 关于凸性与梯度单调性等价性的结论。

(v) $f$ 关于参数 $\sigma > 0$ 是强凸的，当且仅当 $g$（如 (i) 中所定义）在 $C$ 上是凸的，而根据定理 7.12，这等同于说

$$(\star) \quad \nabla^2 g(\mathbf{x}) \succeq 0 \text{ 对于所有 } \mathbf{x} \in C.$$

将恒等式 $g(\mathbf{x}) = f(\mathbf{x}) - \frac{\sigma}{2}\|\mathbf{x}\|^2$ 代入 $(\star)$，我们得出结论：关于参数 $\sigma > 0$ 的强凸性等价于关系式 $\nabla^2 f(\mathbf{x}) \succeq \sigma \mathbf{I}$ 对于所有 $\mathbf{x} \in C$ 成立。

7.29. 假设 $f$ 是凸函数。我们将证明 $\text{epi}(f)$ 是一个凸集。假设 $(\mathbf{x}, t), (\mathbf{y}, s) \in \text{epi}(f)$ 且 $\lambda \in [0, 1]$。那么根据上图集的定义，我们有 $f(\mathbf{x}) \leq t, f(\mathbf{y}) \leq s$。由 $f$ 的凸性，我们可以推断出

$$f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y}) \leq \lambda t + (1-\lambda)s,$$

这等价于 $(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}, \lambda t + (1-\lambda)s) \in \text{epi}(f)$，从而确立了上图集的凸性。为了证明反方向，假设 $\text{epi}(f)$ 是凸集，并令 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 且 $\lambda \in [0, 1]$。如果 $\mathbf{x}$ 或 $\mathbf{y}$ 不在 $\text{dom}(f)$ 中，那么詹森不等式 $f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y})$ 是显然的。否则，注意 $(\mathbf{x}, f(\mathbf{x})), (\mathbf{y}, f(\mathbf{y})) \in \text{epi}(f)$，因此，由 $\text{epi}(f)$ 的凸性，

$$\lambda(\mathbf{x}, f(\mathbf{x})) + (1-\lambda)(\mathbf{y}, f(\mathbf{y})) = (\lambda \mathbf{x} + (1-\lambda)\mathbf{y}, \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y})) \in \text{epi}(f),$$

这等价于所需的詹森不等式。

7.33. 令 $\mathbf{b}, \mathbf{c} \in \mathbb{R}^n$ 且 $\lambda \in [0, 1]$。令 $\mathbf{x}_{\mathbf{b}}$ 和 $\mathbf{x}_{\mathbf{c}}$ 分别是计算 $F(\mathbf{b})$ 和 $F(\mathbf{c})$ 所对应问题的最优解。那么对于任意 $i = 1, 2, \ldots, m$，我们有

$$f_i(\lambda \mathbf{x}_{\mathbf{b}} + (1-\lambda)\mathbf{x}_{\mathbf{c}}) \leq \lambda f_i(\mathbf{x}_{\mathbf{b}}) + (1-\lambda)f_i(\mathbf{x}_{\mathbf{c}}) \leq \lambda b_i + (1-\lambda)c_i,$$

因此 $\lambda \mathbf{x}_{\mathbf{b}} + (1-\lambda)\mathbf{x}_{\mathbf{c}}$ 是计算 $F(\lambda \mathbf{b} + (1-\lambda)\mathbf{c})$ 所关联问题的一个可行解。最后，

$$F(\lambda \mathbf{b} + (1-\lambda)\mathbf{c}) \leq f_0(\lambda \mathbf{x}_{\mathbf{b}} + (1-\lambda)\mathbf{x}_{\mathbf{c}}) \leq \lambda f_0(\mathbf{x}_{\mathbf{b}}) + (1-\lambda)f_0(\mathbf{x}_{\mathbf{c}}) = \lambda F(\mathbf{b}) + (1-\lambda)F(\mathbf{c}),$$

从而确立了 $F$ 的凸性。

7.35. 目标函数是凸的，因为与二次函数相关的矩阵

$$\begin{pmatrix} 57 & 48 & -16 \\ 48 & 65 & 4 \\ -16 & 4 & 17 \end{pmatrix}$$

是正定的（例如，可以使用主子式准则进行验证）。因此，由于该问题涉及最大化一个连续凸函数在一个非空紧凸集上的函数，根据定理 7.42，存在一个最优解是极值点。因此，由于 $\Delta_3$ 的极值点是 $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$，所以这些向量中的一个是该问题的最优解。最后，由于 $f(\mathbf{e}_1) = 84, f(\mathbf{e}_2) = -19, f(\mathbf{e}_3) = 37$，我们得出结论 $\mathbf{x} = \mathbf{e}_1$ 是该问题的最优解。

7.41. (ii) $(1,0,0)$ 是一个最优解。

7.42. 设 $\lambda_1 < \lambda_2$ 属于 $(0, \delta)$。那么我们想证明 $f(\mathbf{x} + \lambda_1 \mathbf{d}) \leq f(\mathbf{x} + \lambda_2 \mathbf{d})$。注意

$$\mathbf{x} + \lambda_1 \mathbf{d} = \left(1 - \frac{\lambda_1}{\lambda_2}\right)\mathbf{x} + \frac{\lambda_1}{\lambda_2}(\mathbf{x} + \lambda_2 \mathbf{d}).$$

由于 $\lambda_1 < \lambda_2$，上述关系表明 $\mathbf{x} + \lambda_1 \mathbf{d}$ 是 $\mathbf{x}$ 和 $\mathbf{x} + \lambda_2 \mathbf{d}$ 的凸组合。因此，根据 $f$ 的凸性，

$$f(\mathbf{x} + \lambda_1 \mathbf{d}) = f\left(\left(1 - \frac{\lambda_1}{\lambda_2}\right)\mathbf{x} + \frac{\lambda_1}{\lambda_2}(\mathbf{x} + \lambda_2 \mathbf{d})\right)$$
$$\leq \left(1 - \frac{\lambda_1}{\lambda_2}\right)f(\mathbf{x}) + \frac{\lambda_1}{\lambda_2}f(\mathbf{x} + \lambda_2 \mathbf{d})$$
$$\leq \left(1 - \frac{\lambda_1}{\lambda_2}\right)f(\mathbf{x} + \lambda_2 \mathbf{d}) + \frac{\lambda_1}{\lambda_2}f(\mathbf{x} + \lambda_2 \mathbf{d}) = f(\mathbf{x} + \lambda_2 \mathbf{d}).$$

7.44. 注意

$$d_S^2(\mathbf{x}) = \min_{\mathbf{y} \in S} \|\mathbf{x} - \mathbf{y}\|^2 = \min_{\mathbf{y} \in S} \{\|\mathbf{x}\|^2 - 2\mathbf{x}^T\mathbf{y} + \|\mathbf{y}\|^2\} = \|\mathbf{x}\|^2 - \max_{\mathbf{y} \in S} \{2\mathbf{x}^T\mathbf{y} - \|\mathbf{y}\|^2\}.$$

因此，

$$\|\mathbf{x}\|^2 - d_S^2(\mathbf{x}) = \max_{\mathbf{y} \in S} \{2\mathbf{x}^T\mathbf{y} - \|\mathbf{y}\|^2\}.$$

右侧的函数，因此左侧的函数也是凸的，因为它是仿射函数（因此也是凸函数）的最大值。

7.47. $\mathbf{x} = \frac{2}{n}\mathbf{e}$。

7.49. 首先注意给定的不等式可以写成

$$(\star) \quad f(\mathbf{y})g(\mathbf{x}) + f(\mathbf{x})g(\mathbf{y}) \leq f(\mathbf{x})g(\mathbf{x}) + f(\mathbf{y})g(\mathbf{y}).$$

现在，对于任何 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$ 和 $\lambda \in [0, 1]$，

$$h(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}) = f(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})g(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y})$$
$$\leq (\lambda f(\mathbf{x}) + (1 - \lambda)f(\mathbf{y}))(\lambda g(\mathbf{x}) + (1 - \lambda)g(\mathbf{y}))$$
$$= \lambda^2 f(\mathbf{x})g(\mathbf{x}) + (1 - \lambda)^2 f(\mathbf{y})g(\mathbf{y}) + \lambda(1 - \lambda)(f(\mathbf{x})g(\mathbf{y}) + f(\mathbf{y})g(\mathbf{x}))$$
$$\leq \lambda^2 f(\mathbf{x})g(\mathbf{x}) + (1 - \lambda)^2 f(\mathbf{y})g(\mathbf{y}) + \lambda(1 - \lambda)(f(\mathbf{x})g(\mathbf{x}) + f(\mathbf{y})g(\mathbf{y}))$$
$$= \lambda f(\mathbf{x})g(\mathbf{x}) + (1 - \lambda)f(\mathbf{y})g(\mathbf{y})$$
$$= \lambda h(\mathbf{x}) + (1 - \lambda)h(\mathbf{y}),$$

其中第一个不等式由 $f$ 和 $g$ 的凸性和非负性得出。由于我们已经证明了 Jensen 不等式成立，因此我们得出结论 $h$ 是凸的。

## 第 8 章
### 凸优化

#### 8.1 ■ 定义

*凸优化*问题（或简称*凸问题*）是在凸集上最小化凸函数的问题。更明确地说，凸问题的形式为

$$\begin{aligned} \min \quad & f(\mathbf{x}) \ \text{s.t.} \quad & \mathbf{x} \in C, \end{aligned}$$

其中 $C$ 是一个凸集，$f$ 是 $C$ 上的凸函数。问题 (8.1) 在某种意义上是隐式的，我们通常会考虑凸问题的更明确的表述，例如*函数形式*的凸优化问题，这类凸问题的形式为

$$\begin{aligned} \min \quad & f(\mathbf{x}) \ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \ & h_j(\mathbf{x}) = 0, \quad j = 1, 2, \ldots, p, \end{aligned}$$

其中 $f, g_1, \ldots, g_m : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，$h_1, h_2, \ldots, h_p : \mathbb{R}^n \to \mathbb{R}$ 是仿射函数。注意上述问题确实符合凸问题的一般形式 (8.1)。事实上，目标函数是凸的，可行集是一个凸集，因为它可以写成

$$C = \left( \bigcap_{i=1}^m \text{Lev}(g_i, 0) \right) \cap \left( \bigcap_{j=1}^p \{ \mathbf{x} : h_j(\mathbf{x}) = 0 \} \right),$$

这意味着 $C$ 是凸函数的水平集（必然是凸集）和超平面（也是凸集）的交集，因此是一个凸集。

以下结果展示了凸问题的一个非常重要的性质：所有局部最小值点也是*全局*最小值点。

> **定理 8.1（凸优化中的局部=全局）。** *设 $f : C \to \mathbb{R}$ 是定义在凸集 $C$ 上的凸函数。设 $\mathbf{x}^* \in C$ 是 $f$ 在 $C$ 上的一个局部最小值点。那么 $\mathbf{x}^*$ 是 $f$ 在 $C$ 上的全局最小值点。*

**证明。** 由于 $\mathbf{x}^*$ 是 $f$ 在 $C$ 上的局部最小值点，因此存在 $r > 0$，使得对于任何满足 $\mathbf{x} \in B[\mathbf{x}^*, r]$ 的 $\mathbf{x} \in C$，有 $f(\mathbf{x}) \geq f(\mathbf{x}^*)$。现在令 $\mathbf{y} \in C$ 满足 $\mathbf{y} \neq \mathbf{x}^*$。我们的目标是证明 $f(\mathbf{y}) \geq f(\mathbf{x}^*)$。令 $\lambda \in (0, 1]$ 使得 $\mathbf{x}^* + \lambda(\mathbf{y} - \mathbf{x}^*) \in B[\mathbf{x}^*, r]$。这样的 $\lambda$ 的一个例子是 $\lambda = \frac{r}{\|\mathbf{y}-\mathbf{x}^*\|}$。由于 $\mathbf{x}^* + \lambda(\mathbf{y}-\mathbf{x}^*) \in B[\mathbf{x}^*, r] \cap C$，因此有 $f(\mathbf{x}^*) \leq f(\mathbf{x}^* + \lambda(\mathbf{y}-\mathbf{x}^*))$，从而根据 Jensen 不等式
$$f(\mathbf{x}^*) \leq f(\mathbf{x}^* + \lambda(\mathbf{y}-\mathbf{x}^*)) \leq (1-\lambda)f(\mathbf{x}^*) + \lambda f(\mathbf{y}).$$
因此，$\lambda f(\mathbf{x}^*) \leq \lambda f(\mathbf{y})$，从而得到所需的不等式 $f(\mathbf{x}^*) \leq f(\mathbf{y})$。$\square$

对上述结果稍作修改表明，*严格凸*函数在凸集上的任何局部最小值点都是该函数在该集合上的*严格全局最小值点*。

**定理 8.2。** *设 $f : C \to \mathbb{R}$ 是定义在凸集 $C$ 上的严格凸函数。设 $\mathbf{x}^* \in C$ 是 $f$ 在 $C$ 上的一个局部最小值点。那么 $\mathbf{x}^*$ 是 $f$ 在 $C$ 上的严格全局最小值点。*

凸问题 (8.1) 的最优集是其所有最小值点的集合，即 $\text{argmin}\{f(\mathbf{x}) : \mathbf{x} \in C\}$。这种*最优集*的定义对一般问题也有效。凸问题的一个重要性质是它们的最优集也是凸的。

**定理 8.3（凸优化中最优集的凸性）。** *设 $f : C \to \mathbb{R}$ 是定义在凸集 $C \subseteq \mathbb{R}^n$ 上的凸函数。那么问题*
$$\min\{f(\mathbf{x}) : \mathbf{x} \in C\}, \tag{8.3}$$
*的最优解集，我们记为 $X^*$，是凸的。此外，如果 $f$ 在 $C$ 上是严格凸的，那么问题 (8.3) 至多存在一个最优解。*

**证明。** 如果 $X^* = \emptyset$，则结果平凡成立。假设 $X^* \neq \emptyset$ 并记最优值为 $f^*$。令 $\mathbf{x}, \mathbf{y} \in X^*$ 且 $\lambda \in [0, 1]$。那么根据 Jensen 不等式 $f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) \leq \lambda f^* + (1-\lambda)f^* = f^*$，因此 $\lambda \mathbf{x} + (1-\lambda)\mathbf{y}$ 也是最优的，即属于 $X^*$，这证明了 $X^*$ 的凸性。现在假设 $f$ 是严格凸的且 $X^*$ 非空；为了证明 $X^*$ 是单点集，假设存在 $\mathbf{x}, \mathbf{y} \in X^*$ 且 $\mathbf{x} \neq \mathbf{y}$，这将导致矛盾。那么 $\frac{1}{2}\mathbf{x} + \frac{1}{2}\mathbf{y} \in C$，并且根据 $f$ 的严格凸性，我们有
$$f\left(\frac{1}{2}\mathbf{x} + \frac{1}{2}\mathbf{y}\right) < \frac{1}{2}f(\mathbf{x}) + \frac{1}{2}f(\mathbf{y}) = \frac{1}{2}f^* + \frac{1}{2}f^* = f^*,$$
这与 $f^*$ 是最优值的事实相矛盾。$\square$

凸优化问题包括在凸集上最小化凸函数，但我们也将在凸集上最大化凹函数的问题称为*凸问题*。（事实上，它们可以通过将目标函数乘以 $-1$ 转化为凸函数的最小化问题。）

**例 8.4。** 问题
$$\begin{aligned}
\min \quad & -2x_1 + x_2 \\
\text{s.t.} \quad & x_1^2 + x_2^2 \leq 3
\end{aligned}$$
是凸的，因为目标函数是线性的，因此是凸的，并且单个不等式约束对应于函数 $f(x_1, x_2) = x_1^2 + x_2^2 - 3$，这是一个凸二次函数。另一方面，问题
$$\begin{aligned}
\min \quad & x_1^2 - x_2 \\
\text{s.t.} \quad & x_1^2 + x_2^2 = 3
\end{aligned}$$

是非凸的。目标函数是凸的，但约束是一个非线性等式约束，因此是非凸的。注意，可行集是中心为 (0,0)、半径为 $\sqrt{3}$ 的球的边界。■

#### 8.2. 示例

##### 8.2.1. 线性规划

线性规划（LP）问题是一个优化问题，它包括在满足线性等式和不等式约束的条件下，最小化一个线性目标函数：

$$\begin{aligned} \min \quad & \mathbf{c}^T \mathbf{x} \\ \text{s.t.} \quad & \mathbf{A} \mathbf{x} \leq \mathbf{b}, \\ & \mathbf{B} \mathbf{x} = \mathbf{g}. \end{aligned}$$

这里 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m, \mathbf{B} \in \mathbb{R}^{p \times n}, \mathbf{g} \in \mathbb{R}^p, \mathbf{c} \in \mathbb{R}^n$。由于仿射函数是凸的，这当然是一个凸优化问题。关于 LP 问题的一个有趣观察基于线性函数既是凸函数也是凹函数这一事实。考虑以下 LP 问题：

$$\begin{aligned} \max \quad & \mathbf{c}^T \mathbf{x} \\ \text{s.t.} \quad & \mathbf{A} \mathbf{x} = \mathbf{b}, \\ & \mathbf{x} \geq 0. \end{aligned}$$

在文献中，上述表述通常被称为“标准形式”。上述问题一方面是一个凸优化问题，因为它是在凸集上最大化一个凹函数；但另一方面，它也是一个在凸集上最大化一个凸函数的问题。因此，我们可以根据定理 7.42 推断，如果可行集非空且紧致，则至少存在一个最优解，它是可行集的一个极点。根据定理 6.34，这意味着至少存在一个最优解，它是一个基本可行解。一个更一般的结果（去掉了紧致性假设）被称为“线性规划基本定理”，它指出：如果问题有最优解，那么它必然有一个最优基本可行解。

尽管由于所有涉及函数的线性性，LP 问题类似乎受到很大限制，但它涵盖了大量应用，并对应用数学的许多领域产生了巨大影响。以下是一个可以重新表述为 LP 问题的调度问题示例。

**示例 8.5.** 对于公司的一个新职位，我们需要为编号为 $1, 2, \ldots, n$ 的 $n$ 位候选人按此顺序安排面试（候选人 $i$ 被安排为第 $i$ 个面试）。假设候选人 $i$ 的开始时间必须在区间 $[\alpha_i, \beta_i]$ 内，其中 $\alpha_i < \beta_i$。为确保问题可行，我们假设对于任何 $j > i$，有 $\alpha_i \leq \beta_j$。目标是制定一个寻找 $n$ 个面试开始时间的问题，使得连续面试之间的最小开始时间差最大化。

令 $t_i$ 表示面试 $i$ 的开始时间。目标函数是连续面试开始时间之间的最小差值：

$$f(\mathbf{t}) = \min\{t_2 - t_1, t_3 - t_2, \ldots, t_n - t_{n-1}\},$$

相应的优化问题是

$$\begin{aligned} \max \quad & [\min\{t_2 - t_1, t_3 - t_2, \ldots, t_n - t_{n-1}\}] \\ \text{s.t.} \quad & \alpha_i \leq t_i \leq \beta_i, \quad i = 1, 2, \ldots, n. \end{aligned}$$

注意，我们没有加入 $t_i \le t_{i+1}$（对于 $i = 1, 2, \dots, n-1$）的约束，因为可行性条件将保证在任何情况下，这些约束在最优解中都会得到满足。该问题是凸的，因为它由最大化一个凹函数并满足仿射（因此也是凸的）约束组成。为了证明目标函数确实是凹的，请注意根据定理 7.25，凸函数的最大值是凸函数。凹函数的相应结果（可以通过简单地观察函数的负值获得）是凹函数的最小值是凹函数。因此，由于目标函数是线性（因此也是凹）函数的最小值，它是一个凹函数。为了将问题表述为 LP 问题，我们将问题重新表述为

$$\begin{aligned} \max_{t,s} \quad & s \\ \text{s.t.} \quad & \min\{t_2 - t_1, t_3 - t_2, \dots, t_n - t_{n-1}\} = s, \\ & \alpha_i \le t_i \le \beta_i, \quad i = 1, 2, \dots, n. \end{aligned}$$

我们现在声称，问题 (8.4) 等价于将等式约束替换为不等式约束的相应问题：

$$\begin{aligned} \max_{t,s} \quad & s \\ \text{s.t.} \quad & \min\{t_2 - t_1, t_3 - t_2, \dots, t_n - t_{n-1}\} \ge s, \\ & \alpha_i \le t_i \le \beta_i, \quad i = 1, 2, \dots, n. \end{aligned}$$

“等价”意味着 (8.5) 的任何最优解都满足不等式约束作为等式约束。事实上，假设 (8.5) 存在一个最优解 $(t^*, s^*)$ 严格满足不等式约束，即 $\min\{t_2^* - t_1^*, t_3^* - t_2^*, \dots, t_n^* - t_{n-1}^*\} > s^*$，这会导致矛盾。那么我们可以轻松验证，解 $(t^*, \tilde{s})$（其中 $\tilde{s} = \min\{t_2^* - t_1^*, t_3^* - t_2^*, \dots, t_n^* - t_{n-1}^*\}$）对于 (8.5) 也是可行的，并且具有更大的目标函数值，这与 $(t^*, s^*)$ 的最优性相矛盾。最后，我们可以将不等式 $\min\{t_2 - t_1, t_3 - t_2, \dots, t_n - t_{n-1}\} \ge s$ 重写为对于任何 $i = 1, 2, \dots, n-1$，有 $t_{i+1} - t_i \ge s$，因此我们可以将问题重新表述为以下 LP 问题：

$$\begin{aligned} \max_{t,s} \quad & s \\ \text{s.t.} \quad & t_{i+1} - t_i \ge s, \quad i = 1, 2, \dots, n-1, \\ & \alpha_i \le t_i \le \beta_i, \quad i = 1, 2, \dots, n. \end{aligned}$$

##### 8.2.2 凸二次问题

凸二次问题是在满足仿射约束的条件下，最小化一个凸二次函数的问题。这类问题的一般形式可以写为

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} \\ \text{s.t.} \quad & \mathbf{A} \mathbf{x} \le \mathbf{c}, \end{aligned}$$

其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是半正定的，$\mathbf{b} \in \mathbb{R}^n$，$\mathbf{A} \in \mathbb{R}^{m \times n}$，且 $\mathbf{c} \in \mathbb{R}^m$。一个著名的凸二次问题的例子出现在线性分类领域，接下来将详细描述。

##### 8.2.3 通过线性分离器进行分类

假设我们在 $\mathbb{R}^n$ 中给定两种类型的点：A 类和 B 类。A 类点由

$$\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_m \in \mathbb{R}^n$$

给出，B 类点由

$$\mathbf{x}_{m+1}, \mathbf{x}_{m+2}, \dots, \mathbf{x}_{m+p} \in \mathbb{R}^n$$

给出。

例如，图 8.1 描述了 $\mathbb{R}^2$ 中的两组点：A 类点用星号表示，B 类点用菱形表示。目标是找到一个线性分离器，即一个形式为

$$H(\mathbf{w}, \beta) = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{w}^T \mathbf{x} + \beta = 0\}$$

的超平面，使得 A 类点和 B 类点位于其两侧：

$$\mathbf{w}^T \mathbf{x}_i + \beta < 0, \quad i = 1, 2, \dots, m,$$
$$\mathbf{w}^T \mathbf{x}_i + \beta > 0, \quad i = m+1, m+2, \dots, m+p.$$

我们的基本假设是这两组点是*线性可分的*，这意味着上述不等式组有解。该问题定义不明确，因为存在许多线性分离器，而我们实际上寻求的是一个在某种意义上离所有点尽可能远的分离器。此时，我们需要定义分离器的间隔概念，即分离器到最近点的距离，如图 8.2 所示。因此，分离问题将包括寻找具有最大间隔的分离器。为了计算间隔，我们需要一个点到超平面距离的公式。下一个引理提供了这样一个公式，但其证明推迟到第 10 章（见引理 10.12），届时将推导更一般的结果。

> **引理 8.6.** *设 $H(\mathbf{a}, b) = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} + b = 0\}$，其中 $0 \neq \mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。设 $\mathbf{y} \in \mathbb{R}^n$。那么 $\mathbf{y}$ 与集合 $H$ 之间的距离由下式给出*

$$d(\mathbf{y}, H(\mathbf{a}, b)) = \frac{|\mathbf{a}^T \mathbf{y} + b|}{\|\mathbf{a}\|}.$$

*因此我们得出结论，对应于超平面 $H(\mathbf{w}, -\beta)$（$\mathbf{w} \neq 0$）的间隔为*

$$\min_{i=1,2,\dots,m+p} \frac{|\mathbf{w}^T \mathbf{x}_i + \beta|}{\|\mathbf{w}\|}.$$

到目前为止，我们所考虑的问题因此是

$$\max \left\{ \min_{i=1,2,\dots,m+p} \frac{|\mathbf{w}^T\mathbf{x}_i + \beta|}{\|\mathbf{w}\|} \right\}$$
$$\text{s.t.} \quad \mathbf{w}^T\mathbf{x}_i + \beta < 0, \quad i = 1,2,\dots,m,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta > 0, \quad i = m+1,m+2,\dots,m+p.$$

这是一个相当糟糕的问题表述，因为它不是凸问题，且不易处理。我们的目标是找到该问题的一个凸重构。为此，请注意该问题存在一个自由度：如果 $(\mathbf{w}, \beta)$ 是一个最优解，那么它的任何非零倍数也是最优解，即对于 $\alpha \neq 0$，$(\alpha\mathbf{w}, \alpha\beta)$ 也是最优解。因此，我们可以规定

$$\min_{i=1,2,\dots,m+p} |\mathbf{w}^T\mathbf{x}_i + \beta| = 1,$$

于是问题可以重写为

$$\max \left\{ \frac{1}{\|\mathbf{w}\|} \right\}$$
$$\text{s.t.} \quad \min_{i=1,2,\dots,m+p} |\mathbf{w}^T\mathbf{x}_i + \beta| = 1,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta < 0, \quad i = 1,2,\dots,m,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta > 0, \quad i = m+1,m+2,\dots,m+p.$$

第一个等式与其他不等式约束的结合意味着一个有效的重构是

$$\min \quad \frac{1}{2}\|\mathbf{w}\|^2$$
$$\text{s.t.} \quad \min_{i=1,2,\dots,m+p} |\mathbf{w}^T\mathbf{x}_i + \beta| = 1,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta \leq -1, \quad i = 1,2,\dots,m,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta \geq 1, \quad i = m+1,m+2,\dots,m+p,$$

这里我们还利用了这样一个事实：最大化 $\frac{1}{\|\mathbf{w}\|}$ 在最优解集保持不变的意义上等同于最小化 $\|\mathbf{w}\|^2$。最后，我们移除有问题的“min”等式约束，得到以下问题的凸二次重构：

$$\min \quad \frac{1}{2}\|\mathbf{w}\|^2$$
$$\text{s.t.} \quad \mathbf{w}^T\mathbf{x}_i + \beta \leq -1, \quad i = 1,2,\dots,m,$$
$$\quad \quad \mathbf{w}^T\mathbf{x}_i + \beta \geq 1, \quad i = m+1,m+2,\dots,m+p.$$

移除“min”约束是有效的，因为问题 (8.6) 的任何可行解必然满足 $\min_{i=1,2,\dots,m+p} |\mathbf{w}^T \mathbf{x}_i + \beta| \geq 1$。如果 $(\mathbf{w}, \beta)$ 还是最优解，那么等式必须成立。否则，如果 $\min_{i=1,2,\dots,m+p} |\mathbf{w}^T \mathbf{x}_i + \beta| > 1$，那么一个更好的解（即具有更低的目标函数值）将是 $\frac{1}{\alpha}(\mathbf{w}, \beta)$，其中 $\alpha = \min_{i=1,2,\dots,m+p} |\mathbf{w}^T \mathbf{x}_i + \beta|$。

##### 8.2.4 • 一组点的切比雪夫中心

假设给定 $\mathbb{R}^n$ 中的 $m$ 个点 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$。目标是找到包含所有点的最小半径闭球的中心。这个球被称为*切比雪夫球*，相应的中心是*切比雪夫中心*。用数学术语来说，该问题可以写成（$r$ 表示半径，$\mathbf{x}$ 是中心）

$$\begin{aligned}
\min_{\mathbf{x}, r} \quad & r \\
\text{s.t.} \quad & \mathbf{a}_i \in B[\mathbf{x}, r], \quad i = 1, 2, \dots, m.
\end{aligned}$$

当然，回顾 $B[\mathbf{x}, r] = \{\mathbf{y} : \|\mathbf{y} - \mathbf{x}\| \leq r\}$，可以得出该问题可以写成

$$\begin{aligned}
\min_{\mathbf{x}, r} \quad & r \\
\text{s.t.} \quad & \|\mathbf{x} - \mathbf{a}_i\| \leq r, \quad i = 1, 2, \dots, m.
\end{aligned} \qquad (8.7)$$

这显然是一个凸优化问题，因为它由最小化一个线性（因此是凸的）函数组成，并受凸不等式约束：函数 $\|\mathbf{x} - \mathbf{a}_i\| - r$ 作为范数函数的平移与线性函数 $-r$ 之和是凸的。图 8.3 展示了切比雪夫中心和球的示意图。

图 8.3. 一组 10 个点（星号）的切比雪夫中心（用菱形标记表示）。切比雪夫球的边界是虚线圆。

##### 8.2.5 • 投资组合选择

假设一个投资者希望从编号为 $1, 2, \dots, n$ 的 $n$ 个给定资产中构建一个投资组合。令 $Y_j$ ($j = 1, 2, \dots, n$) 表示资产 $j$ 收益的随机变量。我们假设期望收益是已知的，

$$\mu_j = \mathbb{E}(Y_j), \quad j = 1, 2, \dots, n,$$

并且所有变量对的协方差也是已知的，

$$\sigma_{i,j} = \text{COV}(Y_i, Y_j), \quad i, j = 1, 2, \dots, n.$$

有 $n$ 个决策变量 $x_1, x_2, \dots, x_n$，其中 $x_j$ 表示投资于资产 $j$ 的预算比例。决策变量被约束为非负且总和为 1：$\mathbf{x} \in \Delta_n$。总收益是随机变量，

$$R = \sum_{j=1}^n x_j Y_j,$$

其期望和方差由下式给出

$$\mathbb{E}(R) = \mu^T \mathbf{x}, \quad \mathbb{V}(R) = \mathbf{x}^T \mathbf{C} \mathbf{x},$$

其中 $\mu = (\mu_1, \mu_2, \dots, \mu_n)^T$，$\mathbf{C}$ 是*协方差矩阵*，其元素由 $C_{i,j} = \sigma_{i,j}$ 给出，对于所有 $1 \le i, j \le n$。重要的是要注意，协方差矩阵总是半正定的。投资组合的方差 $\mathbf{x}^T \mathbf{C} \mathbf{x}$ 是建议投资组合 $\mathbf{x}$ 的*风险*。投资组合优化问题有几种表述，它们都被称为“马科维茨模型”，以纪念哈里·马科维茨，他在 1952 年首次提出了这种类型的模型。

问题的一种表述是找到一个在保证最低收益水平约束下最小化风险的投资组合：

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{C} \mathbf{x} \\ \text{s.t.} \quad & \mu^T \mathbf{x} \ge \alpha, \\ & \mathbf{e}^T \mathbf{x} = 1, \\ & \mathbf{x} \ge 0, \end{aligned}$$

其中 $\mathbf{e}$ 是全 1 向量，$\alpha$ 是最低收益值。另一个选择是在风险约束有界的情况下最大化期望收益：

$$\begin{aligned} \max \quad & \mu^T \mathbf{x} \\ \text{s.t.} \quad & \mathbf{x}^T \mathbf{C} \mathbf{x} \le \beta, \\ & \mathbf{e}^T \mathbf{x} = 1, \\ & \mathbf{x} \ge 0, \end{aligned}$$

其中 $\beta$ 是风险的上限。最后，第三种选择是写出一个结合期望收益和风险的目标函数：

$$\begin{aligned} \min \quad & -\mu^T \mathbf{x} + \gamma(\mathbf{x}^T \mathbf{C} \mathbf{x}) \\ \text{s.t.} \quad & \mathbf{e}^T \mathbf{x} = 1, \\ & \mathbf{x} \ge 0, \end{aligned}$$

其中 $\gamma > 0$ 是一个惩罚参数。三个模型 (8.8)、(8.9) 和 (8.10) 中的每一个都依赖于某个参数（$\alpha, \beta$ 或 $\gamma$），其值决定了利润与风险之间的权衡水平。确定这些参数的值不一定是一项简单的任务，它也取决于投资者的主观偏好。这三个模型都是凸优化问题，因为 $\mathbf{x}^T \mathbf{C} \mathbf{x}$ 是一个凸函数（其关联矩阵 $\mathbf{C}$ 是半正定的）。模型 (8.10) 是一个凸二次问题。

##### 8.2.6 ■ 凸 QCQP

二次约束二次问题，简称 QCQP，是一个由最小化一个二次函数组成的问题，受二次不等式和等式约束：

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} + c_0 \\ \text{(QCQP)} \quad \text{s.t.} \quad & \mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i \leq 0, \quad i = 1, 2, \dots, m, \\ & \mathbf{x}^T \mathbf{A}_j \mathbf{x} + 2\mathbf{b}_j^T \mathbf{x} + c_j = 0, \quad j = m+1, m+2, \dots, m+p. \end{aligned}$$

显然，QCQP 不一定是凸问题，但当没有等式约束（$p = 0$）且所有矩阵都是半正定的，即对于 $i = 0, 1, \dots, m$，$\mathbf{A}_i \succeq 0$ 时，该问题是凸的，因此被称为*凸 QCQP*。

##### 8.2.7 ■ 信赖域子问题中的隐凸性

在某些情况下，某个问题不是凸的，但仍然可以重新表述为一个凸优化问题。这种情况有时被称为“隐凸性”。也许最著名的具有这种隐凸性性质的非凸问题是*信赖域子问题*，它由最小化一个二次函数（不一定是凸的）受欧几里得范数约束组成：

$$\text{(TRS)} \quad \min\{\mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c : \|\mathbf{x}\|^2 \leq 1\}.$$

这里 $\mathbf{b} \in \mathbb{R}^n, c \in \mathbb{R}$，$\mathbf{A}$ 是一个 $n \times n$ 的对称矩阵，不一定是半正定的。由于目标函数（可能）是非凸的，问题 (TRS) 是（可能）非凸的。这是一类重要的问题，例如，它作为信赖域方法中的子程序出现，因此得名。我们现在将展示如何将 (TRS) 转换为一个凸优化问题。首先，根据谱分解定理（定理 1.10），存在一个正交矩阵 $\mathbf{U}$ 和一个对角矩阵 $\mathbf{D} = \text{diag}(d_1, d_2, \dots, d_n)$，使得 $\mathbf{A} = \mathbf{U}\mathbf{D}\mathbf{U}^T$，因此 (TRS) 可以重写为

$$\min\{\mathbf{x}^T \mathbf{U}\mathbf{D}\mathbf{U}^T \mathbf{x} + 2\mathbf{b}^T \mathbf{U}\mathbf{U}^T \mathbf{x} + c : \|\mathbf{U}^T \mathbf{x}\|^2 \leq 1\}, \qquad (8.11)$$

其中我们使用了 $\|\mathbf{U}^T \mathbf{x}\| = \|\mathbf{x}\|$ 这一事实。进行线性变量替换 $\mathbf{y} = \mathbf{U}^T \mathbf{x}$，可以得出 (8.11) 简化为

$$\min\{\mathbf{y}^T \mathbf{D} \mathbf{y} + 2\mathbf{b}^T \mathbf{U} \mathbf{y} + c : \|\mathbf{y}\|^2 \leq 1\}.$$

令 $\mathbf{f} = \mathbf{U}^T \mathbf{b}$，我们得到问题的以下表述：

$$\begin{aligned} \min \quad & \sum_{i=1}^n d_i y_i^2 + 2 \sum_{i=1}^n f_i y_i + c \\ \text{(8.12)} \quad \text{s.t.} \quad & \sum_{i=1}^n y_i^2 \leq 1. \end{aligned}$$

该问题仍然是非凸的，因为某些 $d_i$ 可能是负数。此时，我们将使用以下结果，该结果指出最优决策变量的符号实际上是预先已知的。

那么显然 $\tilde{\mathbf{y}}$ 也是 (8.12) 的一个可行解，并且由于 $\mathbf{y}^*$ 是 (8.12) 的一个最优解，因此有

$$f(\mathbf{y}^*) \leq f(\tilde{\mathbf{y}}),$$

这等价于

$$\sum_{i=1}^n d_i(y_i^*)^2 + 2\sum_{i=1}^n f_i y_i^* + c \leq \sum_{i=1}^n d_i(\tilde{y}_i)^2 + 2\sum_{i=1}^n f_i \tilde{y}_i + c.$$

利用 $\tilde{\mathbf{y}}$ 的定义，上述不等式经过大量项的消去后简化为

$$2f_i y_i^* \leq 2f_i(-y_i^*),$$

这蕴含了所需的不等式 $f_i y_i^* \leq 0$。 $\square$

作为引理 8.7 的直接推论，我们有对于任意最优解 $\mathbf{y}^*$，当 $f_i \neq 0$ 时，等式 $\text{sgn}(y_i^*) = -\text{sgn}(f_i)$ 成立，其中符号函数定义为

$$\text{sgn}(x) = \begin{cases} 1, & x \geq 0, \\ -1, & x < 0. \end{cases}$$

当 $f_i = 0$ 时，我们有 $\mathbf{y}^*$ 和 $\tilde{\mathbf{y}}$ 都是最优解的性质（参见引理 8.7 的证明），因此 $\mathbf{y}^*$ 的符号可以任意选择。因此，我们可以进行变量替换 $y_i = -\text{sgn}(f_i)\sqrt{z_i} (z_i \geq 0)$，问题 (8.12) 变为

$$\begin{aligned} \min \quad & \sum_{i=1}^n d_i z_i - 2\sum_{i=1}^n |f_i|\sqrt{z_i} + c \\ \text{s.t.} \quad & \sum_{i=1}^n z_i \leq 1, \\ & z_1, z_2, \dots, z_n \geq 0. \end{aligned}$$

显然这是一个凸优化问题，因为约束是线性的，目标函数是线性项和凸函数 $-\sqrt{z_i}$ 的正倍数的和。总之，我们已经证明了非凸信赖域子问题 (TRS) 等价于凸优化问题 (8.13)。

#### 8.3 正交投影算子

给定一个非空闭凸集 $C$，*正交投影算子* $P_C : \mathbb{R}^n \to C$ 定义为（通常，$\|\cdot\| = \|\cdot\|_2$）

$$P_C(\mathbf{x}) = \text{argmin}\{\|\mathbf{y} - \mathbf{x}\|^2 : \mathbf{y} \in C\}.$$

输入为 $\mathbf{x}$ 的正交投影算子返回 $C$ 中与 $\mathbf{x}$ 最接近的向量。注意，正交投影算子被定义为一个凸优化问题的解，具体来说，是在凸可行集上最小化一个凸二次函数。第一个正交投影定理指出，正交投影算子实际上是良定义的，这意味着 (8.14) 中的优化问题具有唯一的最优解。

**定理 8.8**（第一个投影定理）。*设 $C$ 是一个非空闭凸集。则问题 (8.14) 有唯一的最优解。*

**证明。** 由于 (8.14) 中的目标函数是一个具有正定矩阵的二次函数，根据引理 2.42，目标函数是强制的，因此根据定理 2.32，该问题至少有一个最优解。此外，由于目标函数是严格凸的（同样，因为目标函数是具有正定矩阵的二次函数），根据定理 8.3，存在唯一的最优解。 □

距离函数已在示例 7.29 中定义为

$$d(\mathbf{x}, C) = \min_{\mathbf{y} \in C} \|\mathbf{x} - \mathbf{y}\|.$$

显然，在 $C$ 是非空闭凸集的情况下，距离函数也可以用正交投影表示如下：

$$d(\mathbf{x}, C) = \|\mathbf{x} - P_C(\mathbf{x})\|.$$

计算正交投影算子可能是一项困难的任务，但存在一些简单集合的例子，在这些集合上正交投影可以很容易地计算出来。

**示例 8.9（在非负象限上的投影）。** 设 $C = \mathbb{R}^n_+$。要计算 $\mathbf{x} \in \mathbb{R}^n$ 在 $\mathbb{R}^n_+$ 上的正交投影，我们需要求解凸优化问题

$$\begin{aligned} \min \quad & \sum_{i=1}^n (y_i - x_i)^2 \\ \text{s.t.} \quad & y_1, y_2, \dots, y_n \geq 0. \end{aligned} \tag{8.15}$$

由于这个问题是可分离的，意味着目标函数是每个变量函数的和，并且约束在每个变量都有自己的约束的意义上是可分离的，因此问题 (8.15) 的最优解 $\mathbf{y}^*$ 的第 $i$ 个分量是单变量问题

$$\min\{(y_i - x_i)^2 : y_i \geq 0\}$$

的最优解，其解为 $y_i^* = [x_i]_+$，其中对于实数 $\alpha \in \mathbb{R}$，$[\alpha]_+$ 是 $\alpha$ 的*非负部分*：

$$[\alpha]_+ = \begin{cases} \alpha, & \alpha \geq 0, \\ 0, & \alpha < 0. \end{cases}$$

我们将把非负部分的定义扩展到向量；向量 $\mathbf{v} \in \mathbb{R}^n$ 的非负部分定义为

$$[\mathbf{v}]_+ = ([v_1]_+, [v_2]_+, \dots, [v_n]_+)^T.$$

总之，在 $\mathbb{R}^n_+$ 上的正交投影算子由下式给出

$$P_{\mathbb{R}^n_+}(\mathbf{x}) = [\mathbf{x}]_+.$$ ■

**示例 8.10（在盒子上的投影）。** 盒子是 $\mathbb{R}^n$ 的一个子集，形式为

$$B = [\ell_1, u_1] \times [\ell_2, u_2] \times \cdots \times [\ell_n, u_n] = \{\mathbf{x} \in \mathbb{R}^n : \ell_i \leq x_i \leq u_i\},$$

实际上并不包含在区间内。类似于前一个示例中使用的可分离性论证表明，正交投影由下式给出

$$\mathbf{y} = P_B(\mathbf{x}),$$

其中

$$y_i = \begin{cases} u_i, & x_i \ge u_i, \\ x_i, & \ell_i < x_i < u_i, \\ \ell_i, & x_i \le \ell_i, \end{cases}$$

对于任何 $i = 1, 2, \ldots, n$。

**示例 8.11（在球上的投影）。** 设 $C = B[0, r] = \{\mathbf{y} : \|\mathbf{y}\| \le r\}$。与计算 $P_C(\mathbf{x})$ 相关的优化问题由下式给出

$$\min_{\mathbf{y}} \{\|\mathbf{y} - \mathbf{x}\|^2 : \|\mathbf{y}\|^2 \le r^2\}. \tag{8.16}$$

如果 $\|\mathbf{x}\| \le r$，那么显然 $\mathbf{y} = \mathbf{x}$ 是 (8.16) 的最优解，因为它对应于最优值 0。当 $\|\mathbf{x}\| > r$ 时，(8.16) 的最优解必须属于球的边界，因为否则，根据定理 2.6，它将是目标函数的驻点，即 $2(\mathbf{y} - \mathbf{x}) = 0$，因此 $\mathbf{y} = \mathbf{x}$，这是不可能的，因为 $\mathbf{x} \notin C$。因此我们得出结论，这种情况下的问题等价于

$$\min_{\mathbf{y}} \{\|\mathbf{y} - \mathbf{x}\|^2 : \|\mathbf{y}\|^2 = r^2\},$$

这可以等价地写为

$$\min_{\mathbf{y}} \{-2\mathbf{x}^T\mathbf{y} + r^2 + \|\mathbf{x}\|^2 : \|\mathbf{y}\|^2 = r^2\},$$

上述问题的最优解与以下问题的最优解相同

$$\min_{\mathbf{y}} \{-2\mathbf{x}^T\mathbf{y} : \|\mathbf{y}\|^2 = r^2\}.$$

根据柯西-施瓦茨不等式，目标函数的下界为

$$-2\mathbf{x}^T\mathbf{y} \ge -2\|\mathbf{x}\| \cdot \|\mathbf{y}\| = -2r\|\mathbf{x}\|,$$

另一方面，这个下界在 $\mathbf{y} = r \frac{\mathbf{x}}{\|\mathbf{x}\|}$ 处达到，因此正交投影由下式给出

$$P_{B[0, r]} = \begin{cases} \mathbf{x}, & \|\mathbf{x}\| \le r, \\ r \frac{\mathbf{x}}{\|\mathbf{x}\|}, & \|\mathbf{x}\| > r. \end{cases}$$

#### 8.4 CVX (MATLAB)

CVX 是一个基于 MATLAB 的凸优化建模系统。它由 Michael Grant 和 Stephen Boyd [21] 创建。这个 MATLAB 包实际上是其他凸优化求解器（如 SeDuMi 和 SDPT3）的接口。我们将在此探讨该软件的一些基本功能，但更全面完整的指南可以在 CVX 网站 (cvxr.com) 上找到。CVX 程序的基本结构如下：

```
cvx_begin
{variables declaration}
minimize({objective function}) or maximize({objective function})
subject to
{constraints}
cvx_end
```

##### 变量声明

变量通过命令 `variable` 或 `variables` 声明。因此，例如，

```
variable x(4);
variable z;
variable Y(2,3);
```

声明了三个变量：

- x，一个长度为 4 的列向量，
- z，一个标量，
- Y，一个 2 × 3 矩阵。

相同的声明可以写为

```
variables x(4) z Y(2,3);
```

##### 原子

CVX 仅接受凸函数作为目标函数和约束函数。有几个基本的凸函数，称为“原子”，嵌入在 CVX 中。其中一些原子在下表中给出。

| 函数 | 含义 | 属性 |
| :--- | :--- | :--- |
| norm(x,p) | $(\sum_{i=1}^n |x_i|^p)^{1/p} (p \ge 1)$ | 凸 |
| square(x) | $x^2$ | 凸 |
| sum_square(x) | $\sum_{i=1}^n x_i^2$ | 凸 |
| square_pos(x) | $[x]_+^2$ | 凸，非递减 |
| sqrt(x) | $\sqrt{x}$ | 凹，非递减 |
| inv_pos(x) | $\frac{1}{x} (x > 0)$ | 凸，非递增 |
| max(x) | $\max\{x_1, x_2, \dots, x_n\}$ | 凸，非递减 |
| quad_over_lin(x,y) | $\frac{\|x\|^2}{y} (y > 0)$ | 凸 |
| quad_form(x,P) | $x^T P x (P \succeq 0)$ | 凸 |

此外，CVX 知道对于偶数整数 $p$，函数 $x^p$ 是凸函数，并且仿射函数既是凸的也是凹的。

##### 保持凸性的操作

原子可以通过几种保持凸性的操作来组合：

- 加法，
- 乘以非负标量，

#### 8.4 CVX (MATLAB)

CVX 是一个基于 MATLAB 的凸优化建模系统。它允许你使用自然、高级的语法来表述凸优化问题。CVX 支持多种凸函数和集合，并能自动验证问题的凸性。

##### 8.4.1 CVX 基础

CVX 程序编写在 `cvx_begin` 和 `cvx_end` 命令之间。变量使用 `variable` 命令声明。目标函数使用 `minimize` 或 `maximize` 指定。约束条件以标准的 MATLAB 不等式或等式形式编写。

以下是 CVX 能识别的凸函数和运算示例：

-   非递减凸函数与凸函数的复合，
-   凸函数与仿射变换的复合。

CVX 也知晓，一个凸函数的负值是一个凹函数。CVX 愿意接受的约束条件是以下形式的不等式

```
f(x) <= g(x)
g(x) >= f(x)
```

其中 $f$ 是凸函数，$g$ 是凹函数。等式约束必须是仿射的，语法为（$b$ 和 $s$ 是仿射函数）

```
h(x) == s(x)
```

请注意，等式必须写成 `==` 格式。否则，它将被解释为赋值操作。

**示例 8.12。** 假设我们希望求解最小二乘问题

$$\min \|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2,$$

其中

$$\mathbf{A} = \begin{pmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} 7 \\ 8 \\ 9 \end{pmatrix}.$$

我们可以通过以下 MATLAB 命令找到这个最小二乘问题的解

```
A=[1, 2; 3, 4; 5, 6]; b=[7; 8; 9];
x=(A'*A)\(A'*b)

x =
   -6.0000
    6.5000
```

要通过 CVX 求解此问题，我们可以使用 `sum_square` 函数：

```
cvx_begin
variable x(2)
minimize(sum_square(A*x-b))
cvx_end
```

得到的解符合预期：

```
x

x =
   -6.0000
    6.5000
```

我们也可以通过注意到

$$\|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2 = \mathbf{x}^T \mathbf{A}^T \mathbf{A} \mathbf{x} - 2\mathbf{b}^T \mathbf{A} \mathbf{x} + \|\mathbf{b}\|^2$$

并编写以下命令来求解该问题：

```
cvx_begin
variable x(2)
minimize(quad_form(x, A'*A)-2*b'*A*x)
cvx_end
```

然而，以下程序是*错误的*，CVX 不会接受它：

```
cvx_begin
variable x(2)
minimize(norm(A*x-b)^2)
cvx_end
```

原因是目标函数被写成了平方函数与函数 `norm(Ax-b)` 的复合，而平方函数*不是*非递减的。当然，我们知道 $\|Ax-b|$ 的像仅包含非负值，并且平方函数在该定义域上是非递减的。但是，CVX 并不知道这一点。如果我们坚持进行这样的分解，可以使用 `square_pos` 函数——标量函数 $\varphi(x) = \max\{x, 0\}^2$，它是凸的且非递减的——并编写合法的 CVX 程序：

```
cvx_begin
variable x(2)
minimize(square_pos(norm(A*x-b)))
cvx_end
```

同样值得一提的是，由于最小化范数的问题在最优解相同的意义上等价于最小化范数平方的问题，以下 CVX 程序也将找到最优解，但最优值将是原始问题最优值的平方根：

```
cvx_begin
variable x(2)
minimize(norm(A*x-b))
cvx_end
```

**示例 8.13。** 假设我们希望编写一个 CVX 代码来求解凸优化问题

$$\begin{aligned}
\min \quad & \sqrt{x_1^2 + x_2^2 + 1} + 2\max\{x_1, x_2, 0\} \\
\text{s.t.} \quad & |x_1| + |x_2| + \frac{x_1^2}{x_2} \leq 5, \\
& \frac{1}{x_2} + x_1^4 \leq 10, \\
& x_2 \geq 1, \\
& x_1 \geq 0.
\end{aligned}$$

为了在 CVX 中表述上述问题，理解 $\sqrt{x_1^2 + x_2^2 + 1}$ 为何是凸函数非常重要，因为在 CVX 中直接写 `sqrt(x(1)^2+x(2)^2+1)` 会导致错误信息。由于该表达式被写成一个递增凹函数与一个凸函数的复合，通常它不会产生一个凸函数。$\sqrt{x_1^2 + x_2^2 + 1}$ 是凸函数的一个有效理由是它可以重写为 $\|(x_1, x_2, 1)^T\|$。也就是说，它是范数函数与仿射变换的复合。相应地，CVX 中的正确语法将是 `norm([x;1])`。总体而言，求解 (8.18) 的 CVX 程序如下

```
cvx_begin
variable x(2)
minimize(norm([x;1])+2*max([x;0]))
subject to
norm(x,1)+quad_over_lin(x(1),x(2))<=5
inv_pos(x(2))+x(1)^4<=10
x(2)>=1
x(1)>=0
cvx_end
```

**示例 8.14。** 假设我们希望找到以下五个点的切比雪夫中心

(-1,3), (-3,10), (-1,0), (5,0), (-1,-5)。

回顾一下，寻找一组点 $a_1, a_2, \ldots, a_m$ 的切比雪夫中心的问题由下式给出（参见第 8.2.4 节）

$$\begin{aligned}
\min_{x,r} \quad & r \\
\text{s.t.} \quad & \|x-a_i\| \leq r, \quad i=1,2,\ldots,m,
\end{aligned}$$

因此以下代码将求解该问题：

```
A=[-1,-3,-1,5,-1;3,10,0,0,-5];
cvx_begin
variables x(2) r
minimize(r)
subject to
for i=1:5
    norm(x-A(:,i))<=r
end
cvx_end
```

这将得到最优解

```
x
x =
   -2.0002
    2.5000

r
r =
    7.5664
```

为了绘制这五个点以及切比雪夫圆和中心，我们可以编写

```
plot(A(1,:),A(2,:),'*')
hold on
plot(x(1),x(2),'d')
t=0:0.001:2*pi;
xx=x(1)+r*cos(t);
yy=x(2)+r*sin(t);
plot(xx,yy)
axis equal
axis([-11,7,-6,11])
hold off
```

![](img/1c0463bdf4b5518c41bce363910ad9b5_199_0.png)

图 8.4. *五个点（星号标记）的切比雪夫中心（菱形标记）。*

结果如图 8.4 所示。

**示例 8.15（鲁棒回归）。** 假设我们给定 $\mathbb{R}^2$ 中的 21 个点，由以下 MATLAB 命令生成

```
x=linspace(-5,5,20)';
eps=sin(10*[1:20].^3)';
y=2*x+1+eps;
x=[x;5];
y=[y;-20];
plot(x,y,'*')
hold on
```

![](img/1c0463bdf4b5518c41bce363910ad9b5_199_1.png)

图 8.5. *平面上的 21 个点。点 $(5, -20)$ 是一个离群点。*

生成的图如图 8.5 所示。请注意，点 $(5, -20)$ 是一个离群点；它远离所有其他点，并且似乎不符合其他点的近似直线结构。最小二乘直线，也称为*回归直线*，可以通过以下命令找到（另见第 3 章）

```
A=[x,ones(21,1)];
b=y;
u=A\b;
alpha=u(1);beta=u(2);
plot([-6,6],alpha*[-6,6]+beta);
hold off
```

![](img/1c0463bdf4b5518c41bce363910ad9b5_200_0.png)

得到的直线如图 8.6 所示。从图 8.6 可以清楚地看出，最小二乘直线受到单个离群点的很大影响，这是最小二乘方法的一个已知缺点。另一个选择是将基于 $l_2$ 的目标函数 $\|Ax-b\|_2^2$ 替换为基于 $l_1$ 的目标函数；也就是说，我们可以考虑优化问题

$$\min \|Ax-b\|_1.$$

这种方法的优点是它对离群点不那么敏感，因为离群点不像在最小二乘目标函数中那样受到严厉的惩罚。更具体地说，在最小二乘目标函数中，到直线的距离被平方，而在基于 $l_1$ 的函数中则没有。要使用 CVX 找到这条直线，我们可以运行以下命令

```
plot(x,y,'*')
hold on
cvx_begin
variable u_l1(2)
minimize(norm(A*u_l1-b,1))
cvx_end
alpha_l1=u_l1(1);
beta_l1=u_l1(2);
plot([-6,6],alpha_l1*[-6,6]+beta_l1);
axis([-6,6,-21,15])
hold off
```

相应的图如图 8.7 所示。请注意，得到的直线对离群点不敏感。这就是为什么这条直线也被称为*鲁棒回归直线*。

![](img/1c0463bdf4b5518c41bce363910ad9b5_201_0.png)

图 8.7. 平面上的 21 个点及其鲁棒回归直线。

**示例 8.16（信赖域子问题的求解）。** 考虑信赖域子问题（参见第 8.2.7 节）

$$\begin{aligned}
\min \quad & x_1^2 + x_2^2 + 3x_3^2 + 4x_1x_2 + 6x_1x_3 + 8x_2x_3 + x_1 + 2x_2 - x_3 \\
\text{s.t.} \quad & x_1^2 + x_2^2 + x_3^2 \leq 1,
\end{aligned}$$

这等同于

$$\begin{aligned}
\min \quad & x^T A x + 2b^T x \\
\text{s.t.} \quad & \|x\|^2 \leq 1,
\end{aligned}$$

其中

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 1 & 4 \\ 3 & 4 & 3 \end{pmatrix}, \quad b = \begin{pmatrix} 1/2 \\ 1 \\ -1/2 \end{pmatrix}.$$

该问题是非凸的，因为矩阵 $A$ 不是半正定的：

```
A=[1, 2, 3; 2, 1, 4; 3, 4, 3];
b=[0.5; 1; -0.5];
eig(A)

ans =
   -2.1683
   -0.8093
    7.9777
```

因此，无法直接使用 CVX 求解该问题。相反，我们将使用第 8.2.7 节中描述的技术将问题转化为凸问题，然后我们就能通过 CVX 求解转化后的问题。我们首先计算 $A$ 的谱分解，

```
[U,D]=eig(A);
```

然后计算问题凸重构中的向量 $\mathbf{d}$ 和 $\mathbf{f}$：

```
f=U'*b;
diag(D);
```

我们现在可以使用 CVX 来求解等价问题 (8.13)：

```
cvx_begin
variable z(3)
minimize(d'*z-2*abs(f)'*sqrt(z))
subject to
sum(z)<=1
z>=0
cvx_end
```

然后通过 $y_i = -\text{sgn}(f_i)\sqrt{z_i}$ 计算最优解，接着 $\mathbf{x} = \mathbf{U}y$：

```
y=-sign(f).*sqrt(z);
x=U*y

x =
   -0.2300
   -0.7259
    0.6482
```

#### 8.5 CVXPY (Python)

CVXPY 是一个用于建模凸优化问题的 Python 库。它作为多种凸优化求解器的接口 [1, 16]。我们将探讨该软件的一些基本功能，但更全面完整的指南可以在 CVXPY 网站上找到。

在 CVXPY 代码的开头，显然应该导入该库。

```
import cvxpy as cp
```

##### 变量声明

变量通过 `cp.Variable` 命令声明。因此，例如，

```
x = cp.Variable(4)
z = cp.Variable()
Y = cp.Variable((2,3))
```

声明了三个变量：

-   x，一个长度为 4 的列向量，
-   z，一个标量，
-   Y，一个 2 x 3 的矩阵。

##### 原子函数

CVXPY 仅接受凸函数作为目标函数和约束函数。CVXPY 内置了一些基本的凸函数，称为“原子函数”。下表列出了部分原子函数。

| 函数 | 含义 | 属性 |
| :--- | :--- | :--- |
| cp.norm(x,p) | $\sqrt{\sum_{i=1}^n |x_i|^p} (p \ge 1)$ | $\cup, +, \nearrow +$ |
| cp.sum_squares(x) | $\sum_{i=1}^n x_i^2$ | $\cup, +, \nearrow +$ |
| cp.pos(x) | $[x]_+$ | $\cup, +, \nearrow$ |
| cp.sum_largest(x,k) | $\sum_{i=1}^k x_{[i]}$ | $\cup, +, \nearrow$ |
| cp.sqrt(x) | $\sqrt{x}$ | $\cap, +, \nearrow$ |
| cp.inv_pos(x) | $\frac{1}{x} (x > 0)$ | $\cup, +, \searrow$ |
| cp.max(x) | $\max\{x_1, x_2, \dots, x_n\}$ | $\cup, \nearrow$ |
| cp.quad_over_lin(x,y) | $\frac{\|x\|^2}{y} (y > 0)$ | $\cup, +, \nearrow (x), \searrow (y)$ |
| cp.quad_form(x,P) | $x^T P x (P \succeq 0)$ | $\cup, +$ |

这些函数的相关属性包括凸性（$\cup$）/凹性（$\cap$）、非负性（+）、非递减（$\nearrow$）/非递增（$\searrow$），以及在非负数域上非递减（$\nearrow +$）。CVXPY 还知道，对于偶数整数 $p$，函数 $x^p$ 是凸且非负的，并且仿射函数既是凸的也是凹的。

##### 保持凸性的运算

原子函数可以通过多种保持凸性的运算进行组合：

- 加法，
- 与非负标量相乘，
- 非递减凸函数与凸函数的复合，
- 凸函数与仿射变换的复合。

CVXPY 还知道，凸函数的负数是凹函数。CVXPY 愿意接受的约束是以下形式的不等式：

```
f(x) <= g(x)
g(x) >= f(x)
```

其中 $f$ 是凸函数，$g$ 是凹函数。等式约束必须是仿射的，语法如下（$b$ 和 $s$ 是仿射函数）：

```
h(x) == s(x)
```

请注意，等式必须写成 `==` 格式。否则，它将被解释为赋值操作。

##### 示例 8.17

假设我们希望求解最小二乘问题

$$\min \|Ax - b\|^2,$$

其中

$$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{pmatrix}, \quad b = \begin{pmatrix} 7 \\ 8 \\ 9 \end{pmatrix}.$$

我们可以通过以下 Python 代码找到该最小二乘问题的解：

```
import numpy as np
import numpy.linalg as la
A = np.array([[1, 2], [3, 4], [5, 6]])
b = np.array([7, 8, 9])
x_ls = la.lstsq(A, b)
print(x_ls[0])
```

```
[-6.  6.5]
```

要通过 CVXPY 求解此问题，我们可以使用 `cp.sum_squares` 函数：

```
import cvxpy as cp
x = cp.Variable(2)
objective = cp.Minimize(cp.sum_squares(A @ x - b))
prob = cp.Problem(objective)
prob.solve()
print(x.value)
```

```
[-6.  6.5]
```

另一种选择是使用 `cp.norm` 函数：

```
objective = cp.Minimize(cp.norm(A @ x - b)**2)
prob = cp.Problem(objective)
prob.solve()
print(x.value)
```

```
[-6.  6.5]
```

请注意，CVXPY 接受表达式 `cp.norm(A@x-b)**2` 作为凸函数，因为它是平方函数（在非负数域上是凸且非递减的）与范数函数（是凸且非负的）的复合。

我们也可以通过注意到

$$\|Ax - b\|^2 = x^T A^T A x - 2b^T A x + \|b\|^2$$

并编写以下命令来求解该问题：

## 8.5. CVXPY (Python)

##### 示例 8.18

假设我们希望编写一个 CVXPY 代码来求解凸优化问题

$$\begin{aligned}
\min \quad & \sqrt{x_1^2 + x_2^2 + 1} + 2\max\{x_1, x_2, 0\} \\
\text{s.t.} \quad & |x_1| + |x_2| + \frac{x_1^2}{x_2} \leq 5, \\
& \frac{1}{x_2} + x_1^4 \leq 10, \\
& x_2 \geq 1, \\
& x_1 \geq 0.
\end{aligned}$$

为了在 CVXPY 中编写上述问题，理解 $\sqrt{x_1^2 + x_2^2 + 1}$ 为何是凸函数非常重要，因为在 CVXPY 中直接写 `cp.sqrt(x[0]**2 + x[1]**2 + 1)` 会导致错误信息。原因是该表达式被写成了一个递增凹函数与一个凸函数的复合，这通常不会产生凸函数。$\sqrt{x_1^2 + x_2^2 + 1}$ 是凸函数的一个有效理由是它可以重写为 $\|(x_1, x_2, 1)^T\|$。也就是说，它是范数函数与仿射变换的复合。相应地，在 CVXPY 中的正确语法是 `cp.norm(cp.hstack([x, 1]))`，其中命令 `cp.hstack` 用于堆叠数组。总体而言，求解 (8.18) 的 CVXPY 程序如下：

```
import numpy as np
import cvxpy as cp
x = cp.Variable(2)
objective = cp.Minimize(cp.norm(cp.hstack([x, 1])) + \
                        2 * cp.max(cp.hstack([x, 0])))
constraints = [cp.norm(x, p=1) + cp.quad_over_lin(x[0], x[1]) <= 5,
               cp.inv_pos(x[1]) + x[0]**4 <= 10, x[1] >= 1, x[0] >= 0]
prob = cp.Problem(objective, constraints)
prob.solve()
```

##### 示例 8.19

假设我们希望找到以下五个点的切比雪夫中心：

$$(-1, 3), \quad (-3, 10), \quad (-1, 0), \quad (5, 0), \quad (-1, -5).$$

回顾一下，寻找一组点 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$ 的切比雪夫中心的问题由下式给出（参见第 8.2.4 节）：

$$\begin{aligned}
\min_{\mathbf{x}, r} \quad & r \\
\text{s.t.} \quad & \|\mathbf{x} - \mathbf{a}_i\| \leq r, \quad i = 1, 2, \dots, m,
\end{aligned}$$

因此，以下代码将求解该问题：

```
import cvxpy as cp
import numpy as np
import matplotlib.pyplot as plt

A = np.array([[-1, 3], [-3, 10], [-1, 0], [5, 0], [-1, -5]])
x = cp.Variable(2)
r = cp.Variable()
objective = cp.Minimize(r)
constraints = []
for k in range(5):
    constraints += [cp.norm(x - A[k, :]) <= r]
prob = cp.Problem(objective, constraints)
prob.solve()
```

得到最优解：

```
print(x.value, r.value)
[-1.99996685  2.50000442] 7.566372968416897
```

为了绘制这五个点以及切比雪夫圆和圆心，我们可以编写：

```
ax = plt.figure(1)
plt.plot(A[:, 0],A[:, 1],'*')
t = np.linspace(0, 2 * np.pi, num = 1000)
plt.plot(x.value[0] + r.value*np.cos(t), x.value[1] + r.value*np.sin(t))
plt.plot(x.value[0], x.value[1], 'd')
plt.axis('equal')
plt.show()
```

结果可以在第 8.4 节的图 8.4 中看到。

##### 示例 8.20（稳健回归）

假设我们给定 $\mathbb{R}^2$ 中的 21 个点，由以下命令生成：

```
import numpy as np
import numpy.linalg as la
import cvxpy as cp
import matplotlib.pyplot as plt
x = np.linspace(-5, 5, num = 20)
eps = np.sin(10 * np.arange(1, 21) ** 3)
y = 2 * x + 1 + eps
x = np.hstack([x, 5])
y = np.hstack([y, -20])
plt.plot(x,y,'*')
plt.show()
```

生成的图可以在图 8.5 中看到。

请注意，点 $(5,-20)$ 是一个离群点；它远离所有其他点，并且似乎不符合其他点的近似直线结构。最小二乘直线，也称为*回归直线*，可以通过以下命令找到（另见第 3 章）：

```
A = np.hstack([x.reshape((21, 1)), np.ones((21, 1))])
b = y
u = la.lstsq(A, b)[0]
alpha = u[0]; beta = u[1]
plt.plot(np.array([-6,6]),alpha*np.array([-6,6])+beta)
plt.plot(x,y,'*')
plt.show()
```

得到图 8.6 中绘制的直线。

如图 8.6 所示，最小二乘直线受单个离群点的影响非常大，这是最小二乘方法的一个已知缺点。另一种选择是将基于 $l_2$ 的目标函数 $\|\mathbf{Ax}-\mathbf{b}\|_2^2$ 替换为基于 $l_1$ 的目标函数；也就是说，我们可以考虑优化问题

$$\min \|\mathbf{Ax}-\mathbf{b}\|_1.$$

这种方法的优点是它对离群点不那么敏感，因为离群点不像在最小二乘目标函数中那样受到严重惩罚。更具体地说，在最小二乘目标函数中，到直线的距离被平方，而在基于 $l_1$ 的函数中则没有。为了使用 CVXPY 找到这条直线，我们可以运行以下命令：

```
plt.plot(x,y,'*')
u_11 = cp.Variable(2)
prob = cp.Problem(cp.Minimize(cp.norm(A @ u_11 - b,1)))
prob.solve()
alpha = u_11.value[0]; beta = u_11.value[1]
plt.plot(np.array([-6,6]),alpha*np.array([-6,6])+beta)
```

相应的图在图 8.7 中给出。请注意，得到的直线对离群点不敏感。这就是为什么这条直线也被称为*稳健回归直线*。

##### 示例 8.21（信赖域子问题的求解）

考虑信赖域子问题（参见第 8.2.7 节）：

$$\begin{aligned}
\min \quad & x_1^2 + x_2^2 + 3x_3^2 + 4x_1x_2 + 6x_1x_3 + 8x_2x_3 + x_1 + 2x_2 - x_3 \\
\text{s.t.} \quad & x_1^2 + x_2^2 + x_3^2 \leq 1,
\end{aligned}$$

这等同于

$$\begin{aligned}
\min \quad & \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} \\
\text{s.t.} \quad & \|\mathbf{x}\|^2 \leq 1,
\end{aligned}$$

其中

$$\mathbf{A} = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 1 & 4 \\ 3 & 4 & 3 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} \frac{1}{2} \\ 1 \\ -\frac{1}{2} \end{pmatrix}.$$

该问题是非凸的，因为矩阵 A 不是半正定的：

```
import numpy as np
import numpy.linalg as la
A = np.array([[1, 2, 3], [2, 1, 4], [3, 4, 3]])
b = 0.5 * np.array([1, 2, -1])
d, U = la.eigh(A)
print(d)
[-2.1683478 -0.80932486 7.97767266]
```

因此，无法直接使用 CVXPY 求解该问题。相反，我们将使用第 8.2.7 节中描述的技术将问题转化为凸问题，然后我们就可以通过 CVXPY 求解转化后的问题。我们首先计算问题凸重构中的向量 f（向量 d 已经由 Python 计算得出）：

```
f = U.T @ b
```

现在我们可以使用 CVXPY 来求解等价问题 (8.13)：

```
import cvxpy as cp
z = cp.Variable(3)
objective = cp.Minimize(d.T @ z - 2 * np.abs(f).T @ cp.sqrt(z))
constraints = [cp.sum(z)<=1, z>=0]
prob = cp.Problem(objective, constraints)
opt_val = prob.solve()
```

最优解通过 $y_i = -\text{sgn}(f_i)\sqrt{z_i}$ 计算，然后 $\mathbf{x} = \mathbf{U}\mathbf{y}$：

```python
y = -np.sign(f) * np.sqrt(z.value)
x = U @ y
print(x)

[-0.23004067 -0.72589557  0.64819512]
```

### 练习题

8.1. 考虑问题

$$
\begin{aligned}
\min \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & g(\mathbf{x}) \leq 0, \\
& \mathbf{x} \in X,
\end{aligned}
$$

其中 $f$ 和 $g$ 是 $\mathbb{R}^n$ 上的凸函数，$X \subseteq \mathbb{R}^n$ 是一个凸集。假设 $\mathbf{x}^*$ 是 (P1) 的一个最优解，且满足 $g(\mathbf{x}^*) < 0$。证明 $\mathbf{x}^*$ 也是以下问题的最优解

$$
\begin{aligned}
\min \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & \mathbf{x} \in X.
\end{aligned}
$$

8.2. ($\bullet$) 设 $C = B[\mathbf{x}_0, r]$，其中 $\mathbf{x}_0 \in \mathbb{R}^n$ 和 $r > 0$ 是给定的。求正交投影算子 $P_C$ 的公式。

8.3. 设 $f$ 是 $\mathbb{R}^m$ 上的严格凸函数，$g$ 是 $\mathbb{R}^n$ 上的凸函数。定义函数

$$h(\mathbf{x}) = f(\mathbf{A}\mathbf{x}) + g(\mathbf{x}),$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$。假设 $\mathbf{x}^*$ 和 $\mathbf{y}^*$ 是 $h$ 的极小点。证明 $\mathbf{A}\mathbf{x}^* = \mathbf{A}\mathbf{y}^*$。

8.4. 对于以下每个优化问题，(a) 证明它是凸的，(b) 编写一个求解它的 CVX/CVXPY 代码，(c) 写出最优解和最优值（通过运行 CVX/CVXPY 代码）。**注意：** 为方便读者，每个问题的最优值已给出。

(i) ($\bullet$) (最优值: 5)

$$
\begin{aligned}
\min \quad & x_1^2 + 2x_1x_2 + 2x_2^2 + x_3^2 + 3x_1 - 4x_2 \\
\text{s.t.} \quad & \sqrt{2x_1^2 + x_1x_2 + 4x_2^2 + 4} + \frac{(x_1 - x_2 + x_3 + 1)^2}{x_1 + x_2} \leq 6, \\
& x_1, x_2, x_3 \geq 1.
\end{aligned}
$$

(ii) (最优值: 4.7454)

$$
\begin{aligned}
\max \quad & x_1 + x_2 + x_3 + x_4 \\
\text{s.t.} \quad & (x_1 - x_2)^2 + (x_3 + 2x_4)^4 \leq 5, \\
& x_1 + 2x_2 + 3x_3 + 4x_4 \leq 6, \\
& x_1, x_2, x_3, x_4 \geq 0.
\end{aligned}
$$

(iii) ($\bullet$) (最优值: 686.243)

$$
\begin{aligned}
\min \quad & 5x_1^2 + 4x_2^2 + 7x_3^2 + 4x_1x_2 + 2x_2x_3 + |x_1 - x_2| \\
\text{s.t.} \quad & \frac{x_1^2 + x_2^2}{x_3} + (x_1^2 + x_2^2 + 1)^4 \leq 10, \\
& x_3 \geq 10.
\end{aligned}
$$

(iv) (最优值: 30.6469)

$$
\begin{aligned}
\min \quad & \sqrt{x_1^2 + x_2^2 + 2x_1 + 5} + x_1^2 + 2x_1x_2 + x_2^2 + 2x_1 + 3x_2 \\
\text{s.t.} \quad & \frac{x_1^2}{x_1+x_2} + \left(\frac{x_1^2}{x_2} + 1\right)^8 \leq 100, \\
& x_1 + x_2 \geq 4, \\
& x_2 \geq 1.
\end{aligned}
$$

(v) ($\bullet$) (最优值: 8.5505)

$$
\begin{aligned}
\min \quad & |2x_1 + 3x_2 + x_3| + x_1^2 + x_2^2 + x_3^2 + \sqrt{2x_1^2 + 4x_1x_2 + 7x_2^2 + 10x_2 + 6} \\
\text{s.t.} \quad & \frac{x_1^2+1}{x_2} + 2x_1^2 + 5x_2^2 + 10x_3^2 + 4x_1x_2 + 2x_1x_3 + 2x_2x_3 \leq 7, \\
& x_1 \geq 0, \\
& x_2 \geq 1.
\end{aligned}
$$

对于此问题，还需证明平方根内的表达式始终非负，即对于所有 $x_1, x_2$，$2x_1^2 + 4x_1x_2 + 7x_2^2 + 10x_2 + 6 \geq 0$。

(vi) ($\bullet$) (最优值: 3.47729)

$$
\begin{aligned}
\min \quad & \frac{1}{2x_2+3x_3} + 5x_1^2 + 4x_2^2 + 7x_3^2 + \frac{x_1^2+x_1+1}{x_2+x_3} \\
\text{s.t.} \quad & \max\{x_1 + x_2, x_2^2\} + (x_1^2 + 4x_1x_2 + 5x_2^2 + 1)^2 \leq 10, \\
& x_1, x_2, x_3 \geq 0.1.
\end{aligned}
$$

(vii) (最优值: 3.6458)

$$
\begin{aligned}
\min \quad & \sqrt{2x_1^2 + 3x_2^2 + x_3^2 + 4x_1x_2 + 7} + (x_1^2 + x_2^2 + x_3^2 + 1)^2 \\
\text{s.t.} \quad & \frac{(x_1+x_2)^2}{x_3^3+1} + x_1^8 \leq 7, \\
& x_1^2 + x_2^2 + 4x_3^2 + 2x_1x_2 + 2x_1x_3 + 2x_2x_3 \leq 10, \\
& x_1, x_2, x_3 \geq 0.
\end{aligned}
$$

(viii) (最优值: 1.64031)

$$
\begin{aligned}
\min \quad & \frac{x_1^4+2x_1^2x_2^2+x_1^4}{x_1^4+2x_1^2x_2^2+x_2^4} + \sqrt{x_3^2+1} \\
\text{s.t.} \quad & x_1^2 + x_2^2 + 2x_3^2 + 2x_1x_2 + 2x_1x_3 + 2x_2x_3 \leq 100, \\
& x_1 + x_2 + x_3 = 2, \\
& x_1 + x_2 \geq 1.
\end{aligned}
$$

(ix) (最优值: 20.2167)

$$
\begin{aligned}
\min \quad & \frac{x_1^4}{x_2^2} + \frac{x_2^4}{x_1^2} + 2x_1x_2 + |x_1+5| + |x_2+5| + |x_3+5| \\
\text{s.t.} \quad & ((x_1^2 + x_2^2 + x_3^2 + 1)^2 + 1)^2 + x_1^4 + x_2^4 + x_3^4 \leq 200, \\
& \max\{x_1^2 + 4x_1x_2 + 9x_2^2, x_1, x_2\} \leq 40, \\
& x_1 \geq 1, \\
& x_2 \geq 1.
\end{aligned}
$$

(x) (最优值: 0.0246914)

$$
\begin{aligned}
\min \quad & (x_1 + x_2 + x_3)^8 + x_1^2 + x_2^2 + 3x_3^2 + 2x_1x_2 + 2x_2x_3 + 2x_1x_3 \\
\text{s.t.} \quad & (|x_1 - 2x_2| + 1)^4 + \frac{1}{x_3} \leq 10, \\
& 2x_1 + 2x_2 + x_3 \leq 1, \\
& 0 \leq x_3 \leq 1.
\end{aligned}
$$

(xi) (最优值: 0.9167)

$$
\begin{aligned}
\min \quad & \max\{|x_1 - x_2|, |x_2 - x_3|, |x_1 - x_3|\} + x_1^2 + 2x_2^2 + 3x_3^2 - 2x_2x_3 \\
\text{s.t.} \quad & (4x_1^2 + 6x_2^2 - 2x_1x_2 + 1)^4 + \frac{x_3^2}{x_1 + x_2} \leq 150, \\
& x_1 + x_2 \geq 1.
\end{aligned}
$$

(xii) (最优值: 10.1623)

$$
\begin{aligned}
\min \quad & \sqrt{2x_1^2 + 4x_1x_2 + 3x_2^2 + 1} + 7 \\
\text{s.t.} \quad & ((x_1^2 + x_2^2)^2 + 1)^2 \leq 100x_1, \\
& \frac{x_1^2 + 4x_2^2 + 4x_1x_2}{2x_1 + x_2 + x_3} \leq 10, \\
& 1 \leq x_1, x_2, x_3 \leq 10.
\end{aligned}
$$

(xiii) (最优值: 2.883)

$$
\begin{aligned}
\min \quad & \sqrt{x_1^2 + 4x_1x_2 + 5x_2^2 + 2x_1 + 8x_2 + 5} - \frac{x_2}{x_2 + 1} \\
\text{s.t.} \quad & (|x_1 - 1| + |x_2 - 1|)^2 + \frac{x_1^4 - x_2^2}{x_1^2 + x_2} \leq 7, \\
& x_2 \geq 1.
\end{aligned}
$$

(xiv) (最优值: -3.125)

$$
\begin{aligned}
\min \quad & x_1^2 + (4x_1 + 5x_2)^2 - (3x_1 + 4x_2 + 1)^2 \\
\text{s.t.} \quad & \sqrt{x_1^2 + x_2^2 + 1} \leq 3\sqrt{x_2}, \\
& \frac{x_1^2 - x_2^2}{x_2} \leq \min\{x_2 - |x_1 + 3x_2|, 7\} + 1, \\
& x_2 \geq 1.
\end{aligned}
$$

(xv) (最优值: 12.9107)

$$
\begin{aligned}
\min \quad & \sqrt{x_1^2 + 4x_2^2 + 1} + (x_1 + x_2)^2 + (x_2 + x_3)^2 + (x_1 + x_3)^2 - x_1^2 - x_2^2 \\
\text{s.t.} \quad & x_1^2 - 4x_1\sqrt{x_2} + 5x_2 \leq 10, \\
& x_1 + x_2 + x_3 \leq 10, \\
& x_1 \geq 4, \\
& 0 \leq x_2 \leq 1.
\end{aligned}
$$

(xvi) (最优值: 4.89898)

$$
\begin{aligned}
\min \quad & \sqrt{x_1^2 + 2x_2^2 + 2x_3^2 + 2x_1x_2 + 2x_1x_3 + 7} \\
\text{s.t.} \quad & \frac{x_1^2}{x_2} - 2\frac{x_1}{x_2} + \frac{2}{x_2} \leq 0.5, \\
& \max\{x_1 + x_2, (x_1^2 - 1)^2\} - \min\{\sqrt{x_1 + 2x_2}, 3\} \leq 1, \\
& x_1, x_2, x_3 \geq 1.
\end{aligned}
$$

8.5. (o) 设 $\mathbf{A} \in \mathbb{R}^{4 \times 10}$ 由 $A_{ij} = \frac{1}{i+j}$ 给出（$i = 1, 2, 3, 4$, $j = 1, 2, \ldots, 10$）。记 $\mathbf{A}$ 的 10 列为 $\mathbf{a}_1, \mathbf{a}_2, \ldots, \mathbf{a}_{10} \in \mathbb{R}^4$。编写一个 CVX/CVXPY 代码来求解以下凸优化问题：

$$\min_{\mathbf{x} \in \mathbb{R}^4} \sum_{i=1}^{10} \sqrt{\|\mathbf{x} - \mathbf{a}_i\|_2^2 + 1}.$$

写出该问题的最优解和最优值（通过运行 CVX/CVXPY 代码）。

### 练习题

8.6. (o) 假设我们在平面上给定 40 个点。这些点中的每一个都属于两个类别之一。具体来说，有 14 个类别 1 的点和 26 个类别 2 的点。这些点由以下 MATLAB/Python 命令生成并绘制：

```matlab
% MATLAB
x=sin(10*([1:40].^3))';
y=sin(124*([1:40].^3))';
cl=[2*x<y+0.5]+1;
A1=[x(cl==1),y(cl==1)];
A2=[x(cl==2),y(cl==2)];
figure(1)
plot(A1(:,1),A1(:,2),'*','MarkerSize',6)
hold on
plot(A2(:,1),A2(:,2),'d','MarkerSize',6)
hold off
```

```python
#### Python
import numpy as np
import matplotlib.pyplot as plt
x = np.sin(10 * np.arange(1, 41)**3)
y = np.sin(124 * np.arange(1, 41)**3)
cl = (2 * x < y + 0.5) + 1
I1 = cl==1
I2 = cl==2
x1 = x[I1] # x-components of class 1 points
y1 = y[I1] # y-components of class 1 points
x2 = x[I2] # x-components of class 2 points
y2 = y[I2] # y-components of class 2 points
plt.plot(x1,y1,'*')
plt.plot(x2,y2,'d')
plt.show()
```

这些点的绘图如图 8.8 所示。注意在 MATLAB 代码中，$\mathbf{A}_1 \in \mathbb{R}^{14 \times 2}$ 的行是类别 1 的 14 个点，$\mathbf{A}_2 \in \mathbb{R}^{26 \times 2}$ 的行是类别 2 的 26 个点。编写一个基于 CVX/CVXPY 的代码来寻找分离这两类点的最大间隔线。生成点的绘图以及分离超平面，并以 $y = mx + n$ 的形式明确写出分离超平面的公式。

8.7. 证明以下问题是凸的，即它是在凸可行集上最小化一个凸函数。

$$
\begin{aligned}
\min \quad & \log(e^{x_1-x_2} + e^{x_2+x_3}) \\
\text{s.t.} \quad & x_1^2 + x_2^2 + 2x_3^2 + 2x_1x_2 + 2x_1x_3 + 2x_2x_3 \leq 1, \\
& (x_1 + x_2 + 2x_3)(2x_1 + 4x_2 + x_3)(x_1 + x_2 + x_3) \geq 1, \\
& e^{e^{x_1}} + [x_2]_+^3 \leq 7, \\
& x_1, x_2, x_3 \geq \frac{1}{10}.
\end{aligned}
$$

8.8. ($\bullet$) 考虑以下关于变量 $\mathbf{x} = (x_1, x_2, x_3)^T$ 的优化问题：

$$
\begin{aligned}
\min \quad & \sqrt{e^{x_1+x_2} + e^{x_1-x_2}} \\
\text{s.t.} \quad & x_1x_3 - x_2^2 \geq 0, \\
& x_1 + x_3 \geq 0, \\
& e^{2x_1^2+2x_2^2+2x_3^2} - 2e^{x_1^2+x_2^2+x_3^2} \leq 0, \\
& (x_1 + x_3)^2 + (x_2 + x_3)^2 + 2|x_1x_2 + x_1x_3 + x_2x_3 + x_3^2| \leq 7x_1 - x_2 + 10.
\end{aligned}
$$

将该问题重新表述为一个凸优化问题。

#### 8.9. (o) 证明以下优化问题可以转化为凸优化问题，并编写求解该问题的 CVX/CVXPY 代码。

$$\min \frac{4x_1^2 + 2x_1x_2 + 5x_2^2}{x_1 + x_2} + (x_1^2 + x_2^2 + 1)^2$$
$$\text{s.t.} \quad \frac{x_1}{x_1 + 1} + \frac{x_2}{x_2 + 1} \geq 1,$$
$$3x_1^2 \leq x_2\sqrt{2x_1 + 3x_2},$$
$$x_1, x_2 \geq 1.$$

写出最优解和最优值（通过运行 CVX/CVXPY 代码）。

#### 8.10. 考虑问题

$$\min \quad ax_1^2 + bx_2^2 + cx_1x_2$$
$$(\text{Q}) \quad \text{s.t.} \quad 1 \leq x_1 \leq 2,$$
$$0 \leq x_2 \leq x_1,$$
其中 $a, b, c \in \mathbb{R}$。

(a) 证明问题 (Q) 存在最小值点。

(b) 证明如果 $a < 0, b < 0$，且 $c^2 - 4ab \leq 0$，则问题 (Q) 的最优值为
$$4\min\{a, a + b + c\}.$$

(c) 证明如果 $a > 0, b > 0$，且 $c^2 < 4ab$，则问题 (Q) 有唯一解。

#### 8.11. 考虑问题

$$(\text{P}) \quad \max\{g(\mathbf{y}) : f_1(\mathbf{y}) \leq 0, f_2(\mathbf{y}) \leq 0\},$$
其中 $g : \mathbb{R}^n \to \mathbb{R}$ 是凹函数，$f_1, f_2 : \mathbb{R}^n \to \mathbb{R}$ 是凸函数。假设问题 $\max\{g(\mathbf{y}) : f_1(\mathbf{y}) \leq 0\}$ 有唯一解 $\tilde{\mathbf{y}}$。令 $Y^*$ 为问题 (P) 的最优解集。

证明以下两个选项中恰好有一个成立：
(i) $f_2(\tilde{\mathbf{y}}) \leq 0$，此时 $Y^* = \{\tilde{\mathbf{y}}\}$。
(ii) $f_2(\tilde{\mathbf{y}}) > 0$，此时 $Y^* = \text{argmax}\{g(\mathbf{y}) : f_1(\mathbf{y}) \leq 0, f_2(\mathbf{y}) = 0\}$。

#### 8.12. 考虑问题
$$\min_{\mathbf{x} \in \mathbb{R}^n_+} \frac{\alpha + \beta \sum_{i=1}^n x_i^2}{\sum_{i=1}^n x_i + 1},$$
其中 $\alpha, \beta > 0$。
(i) 证明该问题存在形如 $\mathbf{x} = t\mathbf{e}$ 的最优解，其中 $t \geq 0$。
提示：利用目标函数关于变量置换的对称性。
(ii) 证明该问题的最优解为 $x_i = \frac{-1 + \sqrt{1 + \frac{\alpha}{\beta}n}}{n}, i = 1, 2, \ldots, n$。

### 部分问题的完整解答与最终答案

#### 8.2
计算 $P_C(\mathbf{x})$ 对应的优化问题是
$$\min_{\mathbf{y}} \{\|\mathbf{y} - \mathbf{x}\|^2 : \|\mathbf{y} - \mathbf{x}_0\|^2 \leq r^2\}.$$
作变量替换 $\mathbf{z} = \mathbf{y} - \mathbf{x}_0$，得到以下最小化问题：
$$\min_{\mathbf{z}} \{\|\mathbf{z} - (\mathbf{x} - \mathbf{x}_0)\|^2 : \|\mathbf{z}\|^2 \leq r^2\}.$$
最后一个问题的最优解是 $P_{B[0,r]}(\mathbf{x} - \mathbf{x}_0)$，因此我们根据到中心 $l_2$-球的正交投影公式（例 8.11）得出
$$P_C(\mathbf{x}) = P_{B[0,r]}(\mathbf{x} - \mathbf{x}_0) + \mathbf{x}_0 = \begin{cases} \mathbf{x}_0 + r \frac{\mathbf{x} - \mathbf{x}_0}{\|\mathbf{x} - \mathbf{x}_0\|}, & \|\mathbf{x} - \mathbf{x}_0\| > r, \\ \mathbf{x}, & \text{其他情况}. \end{cases}$$

#### 8.4
(i) 目标函数是一个二次函数，其关联矩阵为 $\mathbf{A} = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 1 \end{pmatrix}$。根据主子式判据（$D_1(\mathbf{A}) = D_2(\mathbf{A}) = D_3(\mathbf{A}) = 1$），这是一个半正定矩阵，因此，根据定理 7.10，目标函数是凸的。第一个约束函数是凸的，因为它是两个凸函数的和：
- $f(x_1, x_2) = \sqrt{2x_1^2 + x_1x_2 + 4x_2^2 + 4}$。根号内的表达式为
$$2x_1^2 + x_1x_2 + 4x_2^2 + 4 = \frac{1}{2}(x_1 + x_2)^2 + \frac{3}{2}x_1^2 + \frac{7}{2}x_2^2 + 4,$$
因此 $f(x_1, x_2, x_3) = \|(\frac{1}{\sqrt{2}}(x_1 + x_2), \sqrt{\frac{3}{2}}x_1, \sqrt{\frac{7}{2}}x_2, 2)^T\|_2$ 作为 $l_2$-范数与仿射映射的复合是凸的。
- $g(x_1, x_2, x_3) = \frac{(x_1 - x_2 + x_3 + 1)^2}{x_1 + x_2}$，这是一个凸函数，因为它是分母为正的广义二次除以线性函数。
线性约束显然是凸的。

以下是求解该问题的 CVX 和 CVXPY 代码：

```
CVX

cvx_begin
variable x(3)
minimize(x'*[1,1,0;1,2,0;0,0,1]*x+[3,-4,0]*x)
subject to
norm([1/sqrt(2)*(x(1)+x(2)); sqrt(3/2)*x(1); sqrt(7/2)*x(2);2])+...
quad_over_lin(x(1)-x(2)+x(3)+1,x(1)+x(2))<=6
x>=1
cvx_end
```

```
CVXPY

import numpy as np
import cvxpy as cp
P = np.array([[1,1,0],[1,2,0],[0,0,1]])
x = cp.Variable(3)
objective = cp.Minimize(cp.quad_form(x,P)+3*x[0]-4*x[1])
constraints = [cp.norm(cp.hstack([1.0/np.sqrt(2)*(x[0]+x[1]),\n                                np.sqrt(1.5)*x[0],\n                                np.sqrt(3.5)*x[1],2]))\n              +cp.quad_over_lin(x[0]-x[1]+x[2]+1,x[0]+x[1])<=6,
              x>=1]
prob = cp.Problem(objective,constraints)
opt_value = prob.solve()
print(x.value, opt_value)
```

运行代码，我们发现最优解为 $(x_1, x_2, x_3) = (1, 1, 1)$，最优值为 5。

(iii) 目标函数是两个凸函数的和，因此是凸的：
- $f(x_1, x_2, x_3) = 5x_1^2 + 4x_2^2 + 7x_3^2 + 4x_1x_2 + 2x_2x_3$，这是一个二次函数，其关联矩阵为 $\begin{pmatrix} 5 & 2 & 0 \\ 2 & 4 & 1 \\ 0 & 1 & 7 \end{pmatrix}$。由于关联矩阵是正定的（作为严格对角占优矩阵），因此 $f$ 是凸的（实际上是严格凸的）。
- $g(x_1, x_2, x_3) = |x_1 - x_2|$，它是凸的，因为它是在凸函数 $\varphi(t) = |t|$ 中进行线性变量替换 $t = x_1 - x_2$ 构造而成。

约束 $x_3 \geq 10$ 是线性的，因此是凸的。第一个约束是凸的，因为其关联函数是两个凸函数的和：广义二次除以线性函数 $(x_1, x_2, x_3) \mapsto \frac{x_1^2 + x_2^2}{x_3}$ 和函数 $(x_1, x_2, x_3) \mapsto (x_1^2 + x_2^2 + 1)^4$，后者作为一维函数 $\varphi(t) = t^4$ 与凸二次函数 $h(x_1, x_2, x_3) = x_1^2 + x_2^2 + 1$ 的复合是凸的。复合规则适用，因为 $\varphi$ 在 $[0, \infty)$ 上是凸且非递减的，并且 $h$ 的值域包含在 $[0, \infty)$ 中。

以下是求解该问题的 CVX 和 CVXPY 代码：

```
CVX

A=[5,2,0;2,4,1;0,1,7];
cvx_begin
variable x(3)
minimize(x'*A*x+abs(x(1)-x(2)))
subject to
quad_over_lin([x(1);x(2)],x(3))+...
square_pos(square_pos(x(1)^2+x(2)^2+1))<=10
x(3)>=10
cvx_end
```

```
CVXPY

import numpy as np
import cvxpy as cp
A = np.array([[5, 2, 0],[2, 4, 1],[0, 1, 7]])
x = cp.Variable(3)
objective = cp.Minimize(cp.quad_form(x,A)+cp.abs(x[0]-x[1]))
constraints = [cp.quad_over_lin(x[0:2], x[2])+\n               (cp.sum_squares(cp.hstack([x[0:2],1])))**4<=10,\n               x[2]>=10]
prob = cp.Problem(objective, constraints)
opt_value = prob.solve(verbose=True)
print(x.value, opt_value)
```

运行代码，我们发现最优解为 $(x_1, x_2, x_3) = (0.1031, -0.8742, 10)$，最优值为 686.243。

(v) 根号内的表达式是正的，因为它可以改写为以下形式：

$$2x_1^2 + 4x_1x_2 + 7x_2^2 + 10x_2 + 6 = \left\| \begin{pmatrix} \sqrt{2}(x_1 + x_2) \\ \sqrt{5}(x_2 + 1) \\ 1 \end{pmatrix} \right\|^2.$$

目标函数是三个凸函数的和，因此是凸的：
- $|2x_1 + 3x_2 + x_3|$，作为绝对值函数与线性映射的复合是凸的。
- $x_1^2 + x_2^2 + x_3^2$，作为二次函数是凸的，其对应矩阵是正定的（单位矩阵）。
- $\sqrt{2x_1^2 + 4x_1x_2 + 7x_2^2 + 10x_2 + 6} = \|(\sqrt{2}(x_1 + x_2), \sqrt{5}(x_2 + 1), 1)^T\|$，作为 $l_2$-范数与仿射变量替换的复合是凸的。

线性约束显然是凸的。第一个约束是凸的，因为其对应的函数是两个凸函数的和，因此是凸的：
- $-\frac{x_1^2+1}{x_2} = -\frac{\|(x_1,1)\|^2}{x_2}$，作为广义二次除以线性函数是凸的。
- $2x_1^2 + 5x_2^2 + 10x_3^2 + 4x_1x_2 + 2x_1x_3 + 2x_2x_3$，这是一个二次函数，其关联矩阵为 $\mathbf{A} = \begin{pmatrix} 2 & 2 & 1 \\ 2 & 5 & 1 \\ 1 & 1 & 10 \end{pmatrix}$。根据主子式判据（$D_1(\mathbf{A}) = 2, D_2(\mathbf{A}) = 6, D_3(\mathbf{A}) = 57$），该矩阵是正定的，因此该函数是凸的。

以下是求解该问题的 CVX 和 CVXPY 代码：

```
CVX

A=[2,2,1;2,5,1;1,1,10];
cvx_begin
variables x1 x2 x3
minimize(abs(2*x1+3*x2+x3)+x1^2+x2^2+x3^2+...
norm([sqrt(2)*(x1+x2);sqrt(5)*(x2+1); 1]))
```

约束条件为
`quad_over_lin([x1;1],x2)+[x1;x2;x3]'*A*[x1;x2;x3]<=7`
`x1>=0`
`x2>=1`
`cvx_end`

#### CVXPY

```python
import cvxpy as cp
import numpy as np
A = np.array([[2,2,1],[2,5,1],[1,1,10]])
print(A)
x=cp.Variable(3)
objective = cp.Minimize(cp.abs(2*x[0]+3*x[1]+x[2])\n                        +x[0]**2+x[1]**2+x[2]**2+\n                        cp.norm(cp.hstack([np.sqrt(2)*\n                        (x[0]+x[1]),\n                        np.sqrt(5)*\n                        (x[1]+1),1])))
constraints = [cp.quad_over_lin(cp.hstack([x[0],1]), x[1])+\n               cp.quad_form(x,A)<=7, x[0]>=0, x[1]>=1]
prob = cp.Problem(objective, constraints)

opt_value = prob.solve(verbose=True)
print(x.value, opt_value)
```

运行代码，我们发现最优值为 8.5505，最优解为 $(0, 1, -0.4317)^T$。

(vi) 目标函数是凸函数，因为它是以下三个凸函数的和：

- $\frac{1}{2x_2+3x_3}$，这是凸函数，因为凸的一维倒数函数 $\varphi(t) = \frac{1}{t}$（定义在正数上）经过了线性变量替换 $t = 2x_2 + 3x_3$。
- $5x_1^2 + 4x_2^2 + 7x_3^2$。这是凸函数，因为它是具有正定关联矩阵（对角线上元素为正的对角矩阵）的二次函数。
- $\frac{x_1^2+x_1+1}{x_2+x_3} = \frac{\left\|\left(x_1+\frac{1}{2}, \sqrt{\frac{3}{4}}\right)^T\right\|}{x_2+x_3}$。这是凸函数，因为它是广义的二次除以线性函数。

线性不等式约束显然是凸的。剩下的就是证明函数 $f(x_1, x_2, x_3) = \max\{x_1 + x_2, x_3^2\} + (x_1^2 + 4x_1x_2 + 5x_2^2 + 1)^2$ 是凸的。这是正确的，因为它是以下两个凸函数的和：

- $\max\{x_1 + x_2, x_3^2\}$，这是凸函数，因为它是两个凸函数的最大值——线性函数 $x_1 + x_2$ 和凸二次函数 $(x_1, x_2, x_3) \mapsto x_3^2$。
- $(x_1^2 + 4x_1x_2 + 5x_2^2 + 1)^2$。这个函数的凸性遵循复合规则。它是凸且非递减函数 $\varphi(t) = t^2$（定义在 $\mathbb{R}_+$ 上）与函数 $g(x_1, x_2) = x_1^2 + 4x_1x_2 + 5x_2^2 + 1$ 的复合。为了完成证明，我们需要证明 $g$ 是凸的且非负的。这两个性质成立，因为 $g$ 等于 1 加上关联矩阵为 $\begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$ 的二次型，该矩阵是正定的，因为其迹和行列式均为正。因此，$g$ 是凸的且为正。

以下是求解该问题的 CVX 和 CVXPY 代码：

```matlab
cvx_begin
variables x1 x2 x3
minimize(inv_pos(2*x2+3*x3)+5*x1^2+4*x2^2+7*x3^2+...
    quad_over_lin([x1+0.5;sqrt(3/4)],x2+x3))
max(x1+x2,x3^2)+pow_pos(norm([x1+2*x2;x2;1]),4)<=10
x1>=0.1
x2>=0.1
x3>=0.1
cvx_end
```

```python
import cvxpy as cp
import numpy as np
x = cp.Variable(3)
obj = cp.inv_pos(2*x[1]+3*x[2])+5*x[0]**2+4*x[1]**2+7*x[2]**2
obj = obj + cp.quad_over_lin(cp.hstack([x[0]+0.5,\n    np.sqrt(0.75)]),\n    x[1]+x[2])

objective = cp.Minimize(obj)
constraints = [cp.max(cp.hstack([x[0]+x[1],x[2]**2]))+\n    cp.norm(cp.hstack([x[0]+2*x[1], x[1],1]))**4<=10,\n    x>=0.1]
prob = cp.Problem(objective, constraints)
opt_value = prob.solve(verbose=True)
print(x.value, opt_value)
```

运行代码，我们发现最优值为 3.47729，最优解为 $(x_1, x_2, x_3) = (0.1, 0.4079, 0.261)$。

8.5 最优值为 10.1236，最优解为 $(0.2002, 0.1593, 0.134, 0.1163)^T$。

8.6 最优超平面为 $y = 1.9598x - 0.5364$。

8.8 由于平方根函数在非负数上是严格递增的，因此我们可以将目标函数替换为 $e^{x_1+x_2} + e^{x_1-x_2}$，这是凸函数，因为它是 $e^{x_1+x_2}$ 和 $e^{x_1-x_2}$ 的和，而每一个都是凸函数，因为它是通过对指数函数（凸函数）进行线性变量替换构造的。

约束 $x_1x_3 - x_2^2 \ge 0$ 等价于

$$4x_2^2 \le (x_1 + x_3)^2 - (x_1 - x_3)^2$$

或等价于

$$4x_2^2 + (x_1 - x_3)^2 \le (x_1 + x_3)^2,$$

这与以下形式相同（利用约束 $x_1 + x_3 \ge 0$）

$$\left\| \begin{pmatrix} 2x_2 \\ x_1 - x_3 \end{pmatrix} \right\| \le x_1 + x_3,$$

这显然是凸的。

第三个约束等价于

$$(e^{x_1^2+x_2^2+x_3^2} - 1)^2 \le 1.$$

上述是一个凸约束，因为函数 $e^{x_1^2+x_2^2+x_3^2}$ 是凸的，它是凸递增函数 $e^t$ 与凸函数 $x_1^2 + x_2^2 + x_3^2$（关联矩阵为 $2\mathbf{I}$ 的二次函数，该矩阵是正定的）的复合。最后，函数 $(x_1, x_2, x_3) \mapsto (e^{x_1^2+x_2^2+x_3^2}-1)^2$ 是凸函数，因为 $e^{x_1^2+x_2^2+x_3^2}-1 \geq 0$，且平方函数在非负数上是凸的且递增的。

最后一个约束实际上是

$$(|x_1+x_3|+|x_2+x_3|)^2 - 7x_1 + x_2 \leq 10.$$

这是一个凸约束，因为函数 $(|x_1+x_3|+|x_2+x_3|)^2$ 是凸且递增（在非负值上）的平方函数与 $|x_1+x_3|+|x_2+x_3|$ 的复合，后者是非负的，并且作为经过线性变量替换的 $l_1$-范数函数是凸的。

8.9 最优值为 19.0701。最优解为 $(x_1, x_2) = (1.000, 1.2508)$。

## 第9章
凸集上的优化

### 9.1 ■ 平稳性

在本章中，我们将考虑约束优化问题 (P)，其形式为

(P) $\min_{\text{s.t.}} f(\mathbf{x}) \quad \mathbf{x} \in C,$

其中 $f$ 是连续可微函数，$C$ 是一个闭凸集。在第2章中，我们讨论了连续可微函数的*平稳点*概念，即梯度为零的点。已经证明，平稳性是点成为无约束局部最优点的必要条件。当考虑形式为 (P) 的约束问题时，情况更为复杂，此时我们不再考察函数的平稳点，而是需要考虑*问题*的平稳点概念。

**定义 9.1（约束问题的平稳点）。** *设 $f$ 是定义在闭凸集 $C$ 上的连续可微函数。那么 $\mathbf{x}^* \in C$ 被称为 (P) 的**平稳点**，如果对于任意 $\mathbf{x} \in C$，都有 $\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq 0$。*

平稳性实际上意味着在 $\mathbf{x}^*$ 处不存在 $f$ 的可行下降方向。这表明平稳性实际上是 (P) 取得局部最小值的必要条件。

**定理 9.2（平稳性作为最优性的必要条件）。** *设 $f$ 是定义在闭凸集 $C$ 上的连续可微函数，且 $\mathbf{x}^*$ 是 (P) 的一个局部最小值点。那么 $\mathbf{x}^*$ 是 (P) 的一个平稳点。*

*证明。* 设 $\mathbf{x}^*$ 是 (P) 的一个局部最小值点，并假设（反证法）$\mathbf{x}^*$ 不是 (P) 的平稳点。那么存在 $\mathbf{x} \in C$ 使得 $\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) < 0$。因此，$f'(\mathbf{x}^*; \mathbf{d}) < 0$，其中 $\mathbf{d} = \mathbf{x} - \mathbf{x}^*$，从而根据引理 4.2，存在 $\epsilon \in (0, 1)$ 使得对于所有 $t \in (0, \epsilon)$，都有 $f(\mathbf{x}^* + t\mathbf{d}) < f(\mathbf{x}^*)$。由于 $C$ 是凸的，我们有 $\mathbf{x}^* + t\mathbf{d} = (1-t)\mathbf{x}^* + t\mathbf{x} \in C$，这导致结论：$\mathbf{x}^*$ *不是* (P) 的局部最小值点，这与假设 $\mathbf{x}^*$ 是 (P) 的局部最小值点相矛盾。$\square$

**例 9.3（$C = \mathbb{R}^n$）。** 如果 $C = \mathbb{R}^n$，那么 (P) 的平稳点是满足以下条件的点 $\mathbf{x}^*$：

$\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq 0$ (9.1)

对于所有 $\mathbf{x} \in \mathbb{R}^n$。将 $\mathbf{x} = \mathbf{x}^* - \nabla f(\mathbf{x}^*)$ 代入 (9.1)，我们得到 $-\|\nabla f(\mathbf{x}^*)\|^2 \geq 0$，这意味着

$$\nabla f(\mathbf{x}^*) = 0.$$

因此，当问题是无约束时，函数的平稳点概念与*最小化问题*的平稳点概念是一致的。

**例 9.4**（$C = \mathbb{R}^n_+$）。考虑优化问题

$$(\text{Q}) \quad \begin{array}{ll} \min & f(\mathbf{x}) \\ \text{s.t.} & x_i \geq 0, \quad i = 1, 2, \ldots, n, \end{array}$$

其中 $f$ 是定义在 $\mathbb{R}^n_+$ 上的连续可微函数。向量 $\mathbf{x}^* \in \mathbb{R}^n_+$ 是 (Q) 的平稳点当且仅当

$$\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq 0 \text{ 对所有 } \mathbf{x} \geq 0,$$

这等价于

$$\nabla f(\mathbf{x}^*)^T\mathbf{x} - \nabla f(\mathbf{x}^*)^T\mathbf{x}^* \geq 0 \text{ 对所有 } \mathbf{x} \geq 0. \qquad (9.2)$$

我们现在使用以下技术性结果：

$$\mathbf{a}^T\mathbf{x} + b \geq 0 \text{ 对所有 } \mathbf{x} \geq 0 \text{ 当且仅当 } \mathbf{a} \geq 0 \text{ 且 } b \geq 0.$$

使用这个简单结果，可以得出 (9.2) 成立当且仅当

$$\nabla f(\mathbf{x}^*) \geq 0 \quad \text{且} \quad \nabla f(\mathbf{x}^*)^T\mathbf{x}^* \leq 0. \qquad (9.3)$$

由于 $\nabla f(\mathbf{x}^*) \geq 0$ 且 $\mathbf{x}^* \geq 0$，我们可以得出结论：(9.3) 成立当且仅当

$$\nabla f(\mathbf{x}^*) \geq 0 \quad \text{且} \quad x_i^* \frac{\partial f}{\partial x_i}(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, n.$$

我们可以将上述条件简洁地写为：

$$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) \begin{cases} = 0, & x_i^* > 0, \\ \geq 0, & x_i^* = 0. \end{cases}$$

**例 9.5**（单位和集上的平稳性）。考虑优化问题

$$(\text{R}) \quad \begin{array}{ll} \min & f(\mathbf{x}) \\ \text{s.t.} & \mathbf{e}^T\mathbf{x} = 1, \end{array}$$

其中 $f$ 是定义在 $\mathbb{R}^n$ 上的连续可微函数。可行集

$$U = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{e}^T\mathbf{x} = 1\} = \left\{ \mathbf{x} \in \mathbb{R}^n : \sum_{i=1}^n x_i = 1 \right\}$$

被称为*单位和集*。点 $\mathbf{x}^* \in U$ 是 (R) 的平稳点当且仅当

(I) $\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq 0$ 对所有满足 $\mathbf{e}^T\mathbf{x} = 1$ 的 $\mathbf{x}$ 成立。

我们将证明条件 (I) 等价于以下简单明确的条件：

(II) $\frac{\partial f}{\partial x_1}(\mathbf{x}^*) = \frac{\partial f}{\partial x_2}(\mathbf{x}^*) = \cdots = \frac{\partial f}{\partial x_n}(\mathbf{x}^*)$。

我们首先证明 (II) 蕴含 (I)。事实上，假设 $\mathbf{x}^* \in U$ 满足 (II)。那么对于任意 $\mathbf{x} \in U$，有

$$\nabla f(\mathbf{x}^*)^T(\mathbf{x}-\mathbf{x}^*) = \sum_{i=1}^n \frac{\partial f}{\partial x_i}(\mathbf{x}^*)(x_i - x_i^*) = \frac{\partial f}{\partial x_1}(\mathbf{x}^*)\left(\sum_{i=1}^n x_i - \sum_{i=1}^n x_i^*\right) = \frac{\partial f}{\partial x_1}(\mathbf{x}^*)(1-1) = 0,$$

特别地，$\nabla f(\mathbf{x}^*)^T(\mathbf{x}-\mathbf{x}^*) \geq 0$。因此我们证明了 (I) 成立。为了证明反方向，取满足 (I) 的 $\mathbf{x}^* \in U$，并假设 (II) 不成立。这意味着存在两个不同的下标 $i \neq j$ 使得

$$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) > \frac{\partial f}{\partial x_j}(\mathbf{x}^*).$$

定义向量 $\mathbf{x} \in U$ 为

$$x_k = \begin{cases} x_k^*, & k \notin \{i, j\}, \\ x_i^* - 1, & k = i, \\ x_j^* + 1, & k = j. \end{cases}$$

那么

$$\nabla f(\mathbf{x}^*)^T(\mathbf{x}-\mathbf{x}^*) = \frac{\partial f}{\partial x_i}(\mathbf{x}^*)(x_i - x_i^*) + \frac{\partial f}{\partial x_j}(\mathbf{x}^*)(x_j - x_j^*) = -\frac{\partial f}{\partial x_i}(\mathbf{x}^*) + \frac{\partial f}{\partial x_j}(\mathbf{x}^*) < 0,$$

这与 (I) 成立的假设相矛盾。因此我们得出结论，(I) 蕴含 (II)。$\blacksquare$

**例 9.6（单位球上的平稳性）。** 考虑优化问题

$$(\text{S}) \quad \begin{aligned} &\min \quad f(\mathbf{x}) \\ &\text{s.t.} \quad \|\mathbf{x}\| \leq 1, \end{aligned}$$

其中 $f$ 是 $B[0, 1]$ 上的连续可微函数。点 $\mathbf{x}^* \in B[0, 1]$ 是问题 (S) 的平稳点当且仅当

$$\nabla f(\mathbf{x}^*)^T(\mathbf{x}-\mathbf{x}^*) \geq 0 \text{ 对所有满足 } \|\mathbf{x}\| \leq 1 \text{ 的 } \mathbf{x} \text{ 成立}, \tag{9.4}$$

这等价于

$$\min\{\nabla f(\mathbf{x}^*)^T\mathbf{x} - \nabla f(\mathbf{x}^*)^T\mathbf{x}^* : \|\mathbf{x}\| \leq 1\} \geq 0.$$

我们现在使用以下事实：

> [A] 对于任意 $\mathbf{a} \in \mathbb{R}^n$，问题 $\min\{\mathbf{a}^T\mathbf{x} : \|\mathbf{x}\| \leq 1\}$ 的最优值为 $-\|\mathbf{a}\|$。

事实上，如果 $\mathbf{a} = 0$，那么显然最优值为 $0 = -\|\mathbf{a}\|$。如果 $\mathbf{a} \neq 0$，那么由柯西-施瓦茨不等式，对于任意 $\mathbf{x} \in B[0, 1]$ 有

$$\mathbf{a}^T\mathbf{x} \geq -\|\mathbf{a}\| \cdot \|\mathbf{x}\| \geq -\|\mathbf{a}\|,$$

因此

$$\min\{\mathbf{a}^T \mathbf{x} : \|\mathbf{x}\| \leq 1\} \geq -\|\mathbf{a}\|.$$

另一方面，下界 $-\|\mathbf{a}\|$ 在 $\mathbf{x} = -\frac{\mathbf{a}}{\|\mathbf{a}\|}$ 处达到，因此事实 [A] 得证。

回到单位球上平稳点的刻画，由事实 [A] 可知 (9.4) 等同于

$$-\nabla f(\mathbf{x}^*)^T \mathbf{x}^* \geq \|\nabla f(\mathbf{x}^*)\|. \tag{9.5}$$

然而，由柯西-施瓦茨不等式，我们有以下不等式成立：

$$-\nabla f(\mathbf{x}^*)^T \mathbf{x}^* \leq \|\nabla f(\mathbf{x}^*)\| \cdot \|\mathbf{x}^*\| \leq \|\nabla f(\mathbf{x}^*)\|,$$

我们得出结论：$\mathbf{x}^*$ 是 (S) 的平稳点当且仅当

$$\|\nabla f(\mathbf{x}^*)\| = -\nabla f(\mathbf{x}^*)^T \mathbf{x}^*. \tag{9.6}$$

上述条件是平稳性性质的一个简单而明确的刻画。然而，我们可以通过以下论证找到一个更具信息量的平稳性刻画：令 $\mathbf{x}^*$ 是满足 (9.6) 的点。我们分两种情况讨论：

- 如果 $\nabla f(\mathbf{x}^*) = 0$，那么 (9.6) 自动成立。
- 如果 $\nabla f(\mathbf{x}^*) \neq 0$，那么 $\|\mathbf{x}^*\| = 1$，因为否则，如果 $\|\mathbf{x}^*\| < 1$，我们由（再次！）柯西-施瓦茨不等式有

$$-\nabla f(\mathbf{x}^*)^T \mathbf{x}^* \leq \|\nabla f(\mathbf{x}^*)\| \cdot \|\mathbf{x}^*\| < \|\nabla f(\mathbf{x}^*)\|,$$

这与 (9.6) 矛盾。因此我们得出结论：当 $\nabla f(\mathbf{x}^*) \neq 0$ 时，$\mathbf{x}^*$ 是平稳点当且仅当 $\|\mathbf{x}^*\| = 1$ 且

$$-\nabla f(\mathbf{x}^*)^T \mathbf{x}^* = \|\nabla f(\mathbf{x}^*)\| \cdot \|\mathbf{x}^*\|. \tag{9.7}$$

最后一个等式等价于存在 $\lambda \leq 0$ 使得 $\nabla f(\mathbf{x}^*) = \lambda \mathbf{x}^*$。为了证明这一点，注意如果存在这样的 $\lambda$，那么确实有

$$-\nabla f(\mathbf{x}^*)^T \mathbf{x}^* = -\lambda \|\mathbf{x}^*\|^2 \stackrel{\lambda \leq 0}{=} \|\lambda \mathbf{x}^*\| \cdot \|\mathbf{x}^*\| = \|\nabla f(\mathbf{x}^*)\| \cdot \|\mathbf{x}^*\|,$$

因此 (9.7) 成立。反过来，如果 (9.7) 成立，这意味着柯西-施瓦茨不等式作为等式成立，因此，由引理 1.5，存在 $\lambda \in \mathbb{R}$ 使得 $\nabla f(\mathbf{x}^*) = \lambda \mathbf{x}^*$。参数 $\lambda$ 必须是非正的，因为否则 (9.7) 的左边将是负数，而右边将是正数，与 (9.7) 中的等式矛盾。

总之，$\mathbf{x}^*$ 是 (S) 的平稳点当且仅当要么 $\nabla f(\mathbf{x}^*) = 0$，要么 $\|\mathbf{x}^*\| = 1$ 且存在 $\lambda \leq 0$ 使得 $\nabla f(\mathbf{x}^*) = \lambda \mathbf{x}^*$。$\blacksquare$

总结这四个例子，我们在下表中明确写出每个平稳性条件。

| 可行集 | 明确的平稳性条件 |
| :--- | :--- |
| $\mathbb{R}^n$ | $\nabla f(\mathbf{x}^*) = 0$ |
| $\mathbb{R}^n_+$ | $\frac{\partial f}{\partial x_i}(\mathbf{x}^*) \begin{cases} = 0, & x_i^* > 0, \\ \geq 0, & x_i^* = 0. \end{cases}$ |
| $\{\mathbf{x} \in \mathbb{R}^n : \mathbf{e}^T \mathbf{x} = 1\}$ | $\frac{\partial f}{\partial x_1}(\mathbf{x}^*) = \cdots = \frac{\partial f}{\partial x_n}(\mathbf{x}^*)$ |
| $B[0, 1]$ | $\nabla f(\mathbf{x}^*) = 0$ 或 $\|\mathbf{x}^*\| = 1$ 且 $\exists \lambda \leq 0 : \nabla f(\mathbf{x}^*) = \lambda \mathbf{x}^*$ |

### 9.2 凸问题中的平稳性

平稳性是局部最优性的必要最优性条件。然而，当目标函数额外被假设为凸函数时，平稳性是最优性的必要*且充分*条件。

**定理 9.7。** *令 $f$ 是闭凸集 $C \subseteq \mathbb{R}^n$ 上的连续可微凸函数。那么 $\mathbf{x}^* \in C$ 是*

$$
\begin{aligned}
(\mathrm{P}) \quad & \min_{\mathbf{x}} \quad f(\mathbf{x}) \\
& \text{s.t.} \quad \mathbf{x} \in C
\end{aligned}
$$

*的平稳点当且仅当 $\mathbf{x}^*$ 是 (P) 的最优解。*

**证明。** *如果 $\mathbf{x}^*$ 是 (P) 的最优解，那么由定理 9.2，可知 $\mathbf{x}^*$ 是 (P) 的平稳点。为了证明平稳性条件的充分性，假设 $\mathbf{x}^*$ 是 (P) 的平稳点，并令 $\mathbf{x} \in C$。那么*

$$
f(\mathbf{x}) \geq f(\mathbf{x}^*) + \nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq f(\mathbf{x}^*),
$$

*其中第一个不等式来自凸函数的梯度不等式（定理 7.6），第二个不等式来自平稳点的定义。因此我们证明了 $\mathbf{x}^*$ 是 (P) 的全局最小点，反方向得证。$\square$*

### 9.3 正交投影再探

我们可以利用平稳性性质来建立正交投影算子的一个重要性质。这个刻画将被称为*第二投影定理*。从几何上看，它表明对于给定的闭凸集 $C$，$\mathbf{x} \in \mathbb{R}^n$ 和 $\mathbf{y} \in C$，$\mathbf{x} - P_C(\mathbf{x})$ 与 $\mathbf{y} - P_C(\mathbf{x})$ 之间的夹角大于或等于 90 度。这一现象如图 9.1 所示。

![](img/1c0463bdf4b5518c41bce363910ad9b5_223_0.png)

**定理 9.8（第二投影定理）。** *令 $C$ 是非空闭凸集，$\mathbf{x} \in \mathbb{R}^n$。那么 $\mathbf{z} = P_C(\mathbf{x})$ 当且仅当 $\mathbf{z} \in C$ 且*

$$
(\mathbf{x} - \mathbf{z})^T(\mathbf{y} - \mathbf{z}) \leq 0 \text{ 对任意 } \mathbf{y} \in C \text{ 成立}. \tag{9.8}
$$

**证明。** $\mathbf{z} = P_C(\mathbf{x})$ 当且仅当它是以下问题的最优解
$$\min_{\mathbf{y} \in C} g(\mathbf{y}) \equiv \|\mathbf{y} - \mathbf{x}\|^2.$$
因此，由于 $g$ 是凸函数，根据定理 9.7 可知，$\mathbf{z} = P_C(\mathbf{x})$ 当且仅当
$$\nabla g(\mathbf{z})^T(\mathbf{y} - \mathbf{z}) \geq 0 \text{ 对所有 } \mathbf{y} \in C,$$
这与 (9.8) 相同。$\square$

正交投影算子的另一个重要性质由以下定理给出，该定理也建立了 $P_C$ 所谓的 *非扩张性* 性质。

**定理 9.9.** *设 $C$ 为非空闭凸集。则*
1. *对于任意 $\mathbf{v}, \mathbf{w} \in \mathbb{R}^n$
$$(P_C(\mathbf{v}) - P_C(\mathbf{w}))^T(\mathbf{v} - \mathbf{w}) \geq \|P_C(\mathbf{v}) - P_C(\mathbf{w})\|^2,$$ (9.9)
2. *(非扩张性) 对于任意 $\mathbf{v}, \mathbf{w} \in \mathbb{R}^n$
$$\|P_C(\mathbf{v}) - P_C(\mathbf{w})\| \leq \|\mathbf{v} - \mathbf{w}\|.$$ (9.10)

**证明。** 回忆根据定理 9.8，对于任意 $\mathbf{x} \in \mathbb{R}^n$ 和 $\mathbf{y} \in C$，我们有
$$(\mathbf{x} - P_C(\mathbf{x}))^T(\mathbf{y} - P_C(\mathbf{x})) \leq 0.$$ (9.11)
将 $\mathbf{x} = \mathbf{v}$ 和 $\mathbf{y} = P_C(\mathbf{w})$ 代入，我们得到
$$(\mathbf{v} - P_C(\mathbf{v}))^T(P_C(\mathbf{w}) - P_C(\mathbf{v})) \leq 0.$$ (9.12)
将 $\mathbf{x} = \mathbf{w}$ 和 $\mathbf{y} = P_C(\mathbf{v})$ 代入，我们得到
$$(\mathbf{w} - P_C(\mathbf{w}))^T(P_C(\mathbf{v}) - P_C(\mathbf{w})) \leq 0.$$ (9.13)
将两个不等式 (9.12) 和 (9.13) 相加，得到
$$(P_C(\mathbf{w}) - P_C(\mathbf{v}))^T(\mathbf{v} - \mathbf{w} + P_C(\mathbf{w}) - P_C(\mathbf{v})) \leq 0,$$
因此
$$(P_C(\mathbf{v}) - P_C(\mathbf{w}))^T(\mathbf{v} - \mathbf{w}) \geq \|P_C(\mathbf{v}) - P_C(\mathbf{w})\|^2,$$
这就证明了所需的不等式 (9.9)。
要证明 (9.10)，注意如果 $P_C(\mathbf{v}) = P_C(\mathbf{w})$，不等式显然成立。如果 $P_C(\mathbf{v}) \neq P_C(\mathbf{w})$，那么根据柯西-施瓦茨不等式，我们有
$$(P_C(\mathbf{v}) - P_C(\mathbf{w}))^T(\mathbf{v} - \mathbf{w}) \leq \|P_C(\mathbf{v}) - P_C(\mathbf{w})\| \cdot \|\mathbf{v} - \mathbf{w}\|,$$
结合 (9.9) 得到不等式
$$\|P_C(\mathbf{v}) - P_C(\mathbf{w})\|^2 \leq \|P_C(\mathbf{v}) - P_C(\mathbf{w})\| \cdot \|\mathbf{v} - \mathbf{w}\|.$$
两边除以 $\|P_C(\mathbf{v}) - P_C(\mathbf{w})\|$ 即得 (9.10)。$\square$

回到平稳性，下一个结果用正交投影算子给出了平稳性的另一个有用表示。

**定理 9.10.** 设 $f$ 是定义在非空闭凸集 $C$ 上的连续可微函数，且 $s > 0$。那么 $\mathbf{x}^* \in C$ 是问题

$$
\begin{aligned}
(\mathrm{P}) \quad & \min_{\mathbf{x} \in C} f(\mathbf{x})
\end{aligned}
$$

的平稳点，当且仅当

$$
\mathbf{x}^* = P_C(\mathbf{x}^* - s \nabla f(\mathbf{x}^*)).
$$

(9.14)

**证明。** 根据第二个投影定理（定理 9.8），$\mathbf{x}^* = P_C(\mathbf{x}^* - s \nabla f(\mathbf{x}^*))$ 当且仅当

$$
(\mathbf{x}^* - s \nabla f(\mathbf{x}^*) - \mathbf{x}^*)^T (\mathbf{x} - \mathbf{x}^*) \leq 0 \text{ 对任意 } \mathbf{x} \in C.
$$

上述关系等价于

$$
\nabla f(\mathbf{x}^*)^T (\mathbf{x} - \mathbf{x}^*) \geq 0 \text{ 对任意 } \mathbf{x} \in C,
$$

即平稳性。$\square$

注意条件 (9.14) 似乎依赖于参数 $s$，但由于它与平稳性等价，它本质上 *独立于* $s$。

### 9.4 梯度投影法

平稳性条件

$$
\mathbf{x}^* = P_C(\mathbf{x}^* - s \nabla f(\mathbf{x}^*))
$$

(9.15)

自然地引出了以下用于求解问题 (P) 的算法，称为 *梯度投影法*。该算法可以看作是求解 (9.15) 的不动点方法。

**梯度投影法**

**输入：** $\varepsilon > 0$-容差参数。

**初始化：** 任意选取 $\mathbf{x}_0 \in C$。

**一般步骤：** 对于任意 $k = 0, 1, 2, \dots$ 执行以下步骤：

(a) 通过线搜索过程选取步长 $t_k$。

(b) 令 $\mathbf{x}_{k+1} = P_C(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k))$。

(c) 如果 $\|\mathbf{x}_k - \mathbf{x}_{k+1}\| \leq \varepsilon$，则停止，输出 $\mathbf{x}_{k+1}$。

显然，在无约束情况下，即 $C = \mathbb{R}^n$ 时，梯度投影法就是第 4 章研究的梯度法。

选择步长 $t_k$ 有几种策略。我们将考虑两种选择：

- 常数步长。对所有 $k$，$t_k = \bar{t}$。
- 回溯法。

我们将在下文中详细阐述回溯过程的具体细节。

#### 9.4.1 充分下降与梯度映射

为了建立该方法的收敛性，我们将为 $C^{1,1}$ 函数证明一个充分下降引理，类似于为梯度法证明的充分下降引理（引理 4.23）。

**引理 9.11（约束问题的充分下降引理）。** 假设 $f \in C^{1,1}_L(C)$，其中 $C$ 是非空闭凸集。那么对于任意 $\mathbf{x} \in C$ 和 $t \in (0, \frac{2}{L})$，以下不等式成立：

$$f(\mathbf{x}) - f(P_C(\mathbf{x} - t \nabla f(\mathbf{x}))) \geq t \left(1 - \frac{Lt}{2}\right) \left\| \frac{1}{t} (\mathbf{x} - P_C(\mathbf{x} - t \nabla f(\mathbf{x}))) \right\|^2. \tag{9.16}$$

**证明。** 为简便起见，我们记 $\mathbf{x}^+ = P_C(\mathbf{x} - t \nabla f(\mathbf{x}))$。根据下降引理（引理 4.22），我们有

$$f(\mathbf{x}^+) \leq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{x}^+ - \mathbf{x} \rangle + \frac{L}{2} \|\mathbf{x} - \mathbf{x}^+\|^2. \tag{9.17}$$

根据第二个投影定理（定理 9.8），我们有

$$\langle \mathbf{x} - t \nabla f(\mathbf{x}) - \mathbf{x}^+, \mathbf{x} - \mathbf{x}^+ \rangle \leq 0,$$

由此可得

$$\langle \nabla f(\mathbf{x}), \mathbf{x}^+ - \mathbf{x} \rangle \leq -\frac{1}{t} \|\mathbf{x}^+ - \mathbf{x}\|^2,$$

结合 (9.17) 得到

$$f(\mathbf{x}^+) \leq f(\mathbf{x}) + \left(-\frac{1}{t} + \frac{L}{2}\right) \|\mathbf{x}^+ - \mathbf{x}\|^2.$$

因此，考虑到 $\mathbf{x}^+$ 的定义，即得所需结果。$\square$

引理 9.11 的结果是引理 4.23 中在无约束情况下推导出的充分下降性质的推广。事实上，当 $C = \mathbb{R}^n$ 时，得到的不等式与引理 4.23 中得到的不等式完全相同。

定义 *梯度映射* 为

$$G_M(\mathbf{x}) = M \left[ \mathbf{x} - P_C \left( \mathbf{x} - \frac{1}{M} \nabla f(\mathbf{x}) \right) \right],$$

其中 $M > 0$。我们假设 $f$ 和 $C$ 的身份从上下文中是清楚的。注意在无约束情况下 $G_M(\mathbf{x}) = \nabla f(\mathbf{x})$，因此梯度映射是通常梯度算子的扩展。此外，根据定理 9.10，$G_M(\mathbf{x}) = \mathbf{0}$ 当且仅当 $\mathbf{x}$ 是 (P) 的平稳点。这意味着我们可以将 $\|G_L(\mathbf{x})\|$ 视为 *最优性度量*。引理 9.11 的结果本质上表明

$$f(\mathbf{x}) - f(P_C(\mathbf{x} - t \nabla f(\mathbf{x}))) \geq t \left(1 - \frac{Lt}{2}\right) \|G_{\frac{1}{t}}(\mathbf{x})\|^2. \tag{9.18}$$

## 9.4. 梯度投影法

梯度映射 $G_M(\mathbf{x})$ 的范数关于参数 $M$ 的重要单调性性质。

**引理 9.12.** 设 $f$ 是定义在非空闭凸集 $C$ 上的连续可微函数。假设 $L_1 \geq L_2 > 0$。则

$\|G_{L_1}(\mathbf{x})\| \geq \|G_{L_2}(\mathbf{x})\| \qquad (9.19)$

且

$\frac{\|G_{L_1}(\mathbf{x})\|}{L_1} \leq \frac{\|G_{L_2}(\mathbf{x})\|}{L_2} \qquad (9.20)$

对于任意 $\mathbf{x} \in \mathbb{R}^n$。

**证明。** 回忆根据第二个投影定理，对于任意 $\mathbf{v} \in \mathbb{R}^n$ 和 $\mathbf{w} \in C$，以下不等式成立：

$\langle \mathbf{v} - P_C(\mathbf{v}), P_C(\mathbf{v}) - \mathbf{w} \rangle \geq 0$。

将 $\mathbf{v} = \mathbf{x} - \frac{1}{L_1} \nabla f(\mathbf{x})$ 和 $\mathbf{w} = P_C(\mathbf{x} - \frac{1}{L_2} \nabla f(\mathbf{x}))$ 代入上述不等式，可得

$\left\langle \mathbf{x} - \frac{1}{L_1} \nabla f(\mathbf{x}) - P_C\left(\mathbf{x} - \frac{1}{L_1} \nabla f(\mathbf{x})\right), P_C\left(\mathbf{x} - \frac{1}{L_1} \nabla f(\mathbf{x})\right) - P_C\left(\mathbf{x} - \frac{1}{L_2} \nabla f(\mathbf{x})\right) \right\rangle \geq 0,$

或

$\left\langle \frac{1}{L_1} G_{L_1}(\mathbf{x}) - \frac{1}{L_1} \nabla f(\mathbf{x}), \frac{1}{L_2} G_{L_2}(\mathbf{x}) - \frac{1}{L_1} G_{L_1}(\mathbf{x}) \right\rangle \geq 0$。

交换 $L_1$ 和 $L_2$ 的角色，得到以下不等式：

$\left\langle \frac{1}{L_2} G_{L_2}(\mathbf{x}) - \frac{1}{L_2} \nabla f(\mathbf{x}), \frac{1}{L_1} G_{L_1}(\mathbf{x}) - \frac{1}{L_2} G_{L_2}(\mathbf{x}) \right\rangle \geq 0$。

将第一个不等式乘以 $L_1$，第二个乘以 $L_2$，然后相加，我们得到

$\left\langle G_{L_1}(\mathbf{x}) - G_{L_2}(\mathbf{x}), \frac{1}{L_2} G_{L_2}(\mathbf{x}) - \frac{1}{L_1} G_{L_1}(\mathbf{x}) \right\rangle \geq 0,$

经过一些项的展开，可以看出这等同于

$\frac{1}{L_1} \|G_{L_1}(\mathbf{x})\|^2 + \frac{1}{L_2} \|G_{L_2}(\mathbf{x})\|^2 \leq \left(\frac{1}{L_1} + \frac{1}{L_2}\right) G_{L_1}(\mathbf{x})^T G_{L_2}(\mathbf{x})$。

使用柯西-施瓦茨不等式，我们得到

$\frac{1}{L_1} \|G_{L_1}(\mathbf{x})\|^2 + \frac{1}{L_2} \|G_{L_2}(\mathbf{x})\|^2 \leq \left(\frac{1}{L_1} + \frac{1}{L_2}\right) \|G_{L_1}(\mathbf{x})\| \cdot \|G_{L_2}(\mathbf{x})\|. \qquad (9.21)$

注意，如果 $G_{L_2}(\mathbf{x}) = 0$，那么根据上述不等式，可得 $G_{L_1}(\mathbf{x}) = 0$，这意味着在这种情况下不等式 (9.19) 和 (9.20) 显然成立。假设 $G_{L_2}(\mathbf{x}) \neq 0$，并定义 $t = \frac{\|G_{L_1}(\mathbf{x})\|}{\|G_{L_2}(\mathbf{x})\|}$。那么根据 (9.21)

$\frac{1}{L_1} t^2 - \left(\frac{1}{L_1} + \frac{1}{L_2}\right) t + \frac{1}{L_2} \leq 0$。

由于二次函数的根为 $t = 1, \frac{L_1}{L_2}$，我们得到

$$1 \leq t \leq \frac{L_1}{L_2},$$

这表明

$$\|G_{L_2}(\mathbf{x})\| \leq \|G_{L_1}(\mathbf{x})\| \leq \frac{L_1}{L_2}\|G_{L_2}(\mathbf{x})\|.$$

#### 9.4.2 回溯法

有了梯度映射的定义，我们现在能够类似于无约束问题下降方法的回溯过程定义（见第4章），来定义回溯步长选择策略。该过程需要三个参数 $(s, \alpha, \beta)$，其中 $s > 0, \alpha \in (0, 1), \beta \in (0, 1)$。$t_k$ 的选择如下：首先，将 $t_k$ 设置为等于初始猜测值 $s$。然后，当

$$f(\mathbf{x}_k) - f(P_C(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k))) < \alpha t_k \|G_{\frac{1}{t_k}}(\mathbf{x}_k)\|^2$$

时，我们设置 $t_k := \beta t_k$。换句话说，步长选择为 $t_k = s \beta^{i_k}$，其中 $i_k$ 是使条件

$$f(\mathbf{x}_k) - f(P_C(\mathbf{x}_k - s \beta^{i_k} \nabla f(\mathbf{x}_k))) \geq \alpha s \beta^{i_k} \|G_{\frac{1}{s \beta^{i_k}}}(\mathbf{x}_k)\|^2$$

成立的最小非负整数。

注意，对于 $C^{1,1}$ 函数，回溯过程是有限的。事实上，如果 $f \in C_{L}^{1,1}(C)$，那么将 $\mathbf{x} = \mathbf{x}_k$ 代入 (9.18) 我们得到

$$f(\mathbf{x}_k) - f(P_C(\mathbf{x}_k - t \nabla f(\mathbf{x}_k))) \geq t \left(1 - \frac{Lt}{2}\right) \|G_{\frac{1}{t}}(\mathbf{x}_k)\|^2.$$

因此，由于不等式 $t \leq \frac{2(1-\alpha)}{L}$ 等价于 $1 - \frac{Lt}{2} \geq \alpha$，我们得出结论：对于任何 $t \leq \frac{2(1-\alpha)}{L}$，不等式

$$f(\mathbf{x}_k) - f(P_C(\mathbf{x}_k - t \nabla f(\mathbf{x}_k))) \geq \alpha t \|G_{\frac{1}{t}}(\mathbf{x}_k)\|^2$$

成立，这意味着当 $t_k$ 小于或等于 $\frac{2(1-\alpha)}{L}$ 时，回溯过程结束。

我们也可以计算 $t_k$ 的下界：要么 $t_k$ 等于 $s$，要么回溯过程被调用，这意味着步长 $\frac{t_k}{\beta}$ 不满足由下式给出的回溯条件

$$f(\mathbf{x}_k) - f(P_C(\mathbf{x}_k - t_k \nabla f(\mathbf{x}_k))) \geq \alpha t_k \|G_{\frac{1}{t_k}}(\mathbf{x}_k)\|^2.$$

特别地，根据上述讨论，我们可以得出结论 $\frac{t_k}{\beta} > \frac{2(1-\alpha)}{L}$，因此 $t_k > \frac{2(1-\alpha)\beta}{L}$。总结来说，在回溯过程中，所选步长 $t_k$ 满足

$$t_k \geq \min \left\{ s, \frac{2(1-\alpha)\beta}{L} \right\}.$$

#### 9.4.3 梯度投影法的收敛性

我们将分析当 $f \in C_L^{1,1}(C)$ 时梯度投影法的收敛性。我们从以下引理开始，该引理展示了梯度投影法生成的序列的连续函数值的充分下降。

**引理 9.13.** *考虑问题*

$$
\begin{aligned}
(\mathrm{P}) \quad & \min \quad f(\mathbf{x}) \\
& \text { s.t. } \quad \mathbf{x} \in C,
\end{aligned}
$$

*其中 $C \subseteq \mathbb{R}^n$ 是一个非空闭凸集且 $f \in C_L^{1,1}(C)$。令 $\{\mathbf{x}_k\}_{k \geq 0}$ 为求解问题 (P) 的梯度投影法生成的序列，使用常数步长 $t_k = \bar{t} \in (0, \frac{2}{L})$ 或使用参数为 $(s, \alpha, \beta)$ 且满足 $s > 0, \alpha \in (0, 1), \beta \in (0, 1)$ 的回溯过程选择的步长。那么对于任何 $k \geq 0$*

$$
f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq M \|G_d(\mathbf{x}_k)\|^2, \tag{9.23}
$$

*其中*

$$
M = \begin{cases}
\bar{t}\left(1 - \frac{\bar{t}L}{2}\right), & \text { 常数步长, } \\
\alpha \min \left\{s, \frac{2(1-\alpha)\beta}{L}\right\}, & \text { 回溯, }
\end{cases}
$$

*且*

$$
d = \begin{cases}
1/\bar{t}, & \text { 常数步长, } \\
1/s, & \text { 回溯. }
\end{cases}
$$

**证明.** 常数步长设置的结果通过将 $t = \bar{t}$ 和 $\mathbf{x} = \mathbf{x}_k$ 代入 (9.18) 得出。至于回溯过程，根据其定义，我们有

$$
f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq \alpha t_k \|G_{1/t_k}(\mathbf{x}_k)\|^2.
$$

现在，根据 (9.22) 中给出的 $t_k$ 的下界以及 $t_k \leq s$ 的事实（这通过梯度映射的单调性性质（引理 9.12）意味着 $\|G_{1/t_k}(\mathbf{x}_k)\| \geq \|G_{1/s}(\mathbf{x}_k)\|$），结果得证。 $\square$

我们现在准备证明梯度投影法生成的序列的梯度映射的范数收敛到零。

**定理 9.14 (梯度投影法的收敛性).** *考虑问题*

$$
\begin{aligned}
(\mathrm{P}) \quad & \min \quad f(\mathbf{x}) \\
& \text { s.t. } \quad \mathbf{x} \in C,
\end{aligned}
$$

*其中 $C$ 是一个非空闭凸集且 $f \in C_L^{1,1}(C)$ 有下界。令 $\{\mathbf{x}_k\}_{k \geq 0}$ 为求解问题 (P) 的梯度投影法生成的序列，使用常数步长 $t_k = \bar{t} \in (0, \frac{2}{L})$ 或使用参数为 $(s, \alpha, \beta)$ 且满足 $s > 0, \alpha, \beta \in (0, 1)$ 的回溯过程选择的步长。那么我们有以下结论：*

*(a) 序列 $\{f(\mathbf{x}_k)\}$ 是非增的。此外，除非 $\mathbf{x}_k$ 是 (P) 的稳定点，否则 $f(\mathbf{x}_{k+1}) < f(\mathbf{x}_k)$。*

*(b) 当 $k \rightarrow \infty$ 时，$G_d(\mathbf{x}_k) \rightarrow 0$，其中 $d$ 如引理 9.13 中所定义。*

**证明.** (a) 根据引理 9.13，我们有

$$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \geq M \|G_d(\mathbf{x}_k)\|^2. \tag{9.24}$$

由于 $M > 0$，很容易得出 $f(\mathbf{x}_k) \geq f(\mathbf{x}_{k+1})$，并且等式成立当且仅当 $G_d(\mathbf{x}_k) = 0$，这等同于说 $\mathbf{x}_k$ 是 (P) 的稳定点。

(b) 由于序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 是非增且有下界的，因此它收敛。因此，特别地，当 $k \to \infty$ 时，$f(\mathbf{x}_k) - f(\mathbf{x}_{k+1}) \to 0$，结合 (9.24) 意味着当 $k \to \infty$ 时，$\|G_d(\mathbf{x}_k)\| \to 0$。 $\square$

我们也可以得到梯度投影法收敛速度的估计，但在约束情况下，它将以梯度映射的范数形式给出。

**定理 9.15** (梯度投影法中梯度映射范数的收敛速度). *在定理 9.14 的设定下，令 $f^*$ 为收敛序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 的极限。那么对于任何 $n = 0, 1, 2, \dots$*

$$\min_{k=0,1,\dots,n} \|G_d(\mathbf{x}_k)\| \leq \sqrt{\frac{f(\mathbf{x}_0) - f^*}{M(n+1)}},$$

其中

$$M = \begin{cases} \bar{t}\left(1 - \frac{\bar{t}L}{2}\right), & \text{常数步长}, \\ \alpha \min\left\{s, \frac{2(1-\alpha)\beta}{L}\right\}, & \text{回溯}, \end{cases}$$

且

$$d = \begin{cases} 1/\bar{t}, & \text{常数步长}, \\ 1/s, & \text{回溯}. \end{cases}$$

**证明.** 将不等式 (9.23) 对 $k = 0, 1, \dots, n$ 求和，我们得到

$$f(\mathbf{x}_0) - f(\mathbf{x}_{n+1}) \geq M \sum_{k=0}^n \|G_d(\mathbf{x}_k)\|^2.$$

由于 $f(\mathbf{x}_{n+1}) \geq f^*$，因此我们可以写成

$$f(\mathbf{x}_0) - f^* \geq M \sum_{k=0}^n \|G_d(\mathbf{x}_k)\|^2.$$

最后，利用上述不等式以及明显的事实

$$\sum_{k=0}^n \|G_d(\mathbf{x}_k)\|^2 \geq (n+1) \min_{k=0,1,\dots,n} \|G_d(\mathbf{x}_k)\|^2,$$

可以得出

$$f(\mathbf{x}_0) - f^* \geq M(n+1) \min_{k=0,1,\dots,n} \|G_d(\mathbf{x}_k)\|^2,$$

从而建立了所需的结果。 $\square$

#### 9.4.4 凸情形

当假设目标函数是凸函数时，约束问题 (P) 变为凸问题，并且可以建立更强的收敛结果。我们将专注于常数步长设置，并证明序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 收敛到 (P) 的最优解。此外，我们将建立函数值序列 $\{f(\mathbf{x}_k)\}_{k \geq 0}$ 收敛到最优值的收敛速度结果。

**定理 9.16 (函数值序列的收敛速度).** 考虑问题

$$
\begin{aligned}
(\mathrm{P}) \quad & \min \quad f(\mathbf{x}) \\
& \text { s.t. } \quad \mathbf{x} \in C,
\end{aligned}
$$

其中 $C$ 是一个非空闭凸集且 $f \in C^{1,1}(C)$ 在 $C$ 上是凸的。令 $\{\mathbf{x}_k\}_{k \geq 0}$ 为求解问题 (P) 的梯度投影法生成的序列，使用常数步长 $t_k = \bar{t} \in (0, \frac{1}{L}]$。假设最优解集（记为 $X^*$）非空，并令 $f^*$ 为 (P) 的最优值。那么

(a) 对于任何 $k \geq 0$ 和 $\mathbf{x}^* \in X^*$，
$$2\bar{t}(f(\mathbf{x}_{k+1}) - f(\mathbf{x}^*)) \leq \|\mathbf{x}_k - \mathbf{x}^*\|^2 - \|\mathbf{x}_{k+1} - \mathbf{x}^*\|^2, \tag{9.25}$$

(b) 对于任何 $n \geq 0$，
$$f(\mathbf{x}_n) - f^* \leq \frac{\|\mathbf{x}_0 - \mathbf{x}^*\|^2}{2\bar{t}n}. \tag{9.26}$$

**证明.** 根据下降引理，我们有
$$f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}_k) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}_k \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2. \tag{9.27}$$

令 $\mathbf{x}^*$ 为 (P) 的一个最优解。那么梯度不等式意味着 $f(\mathbf{x}_k) \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_k - \mathbf{x}^* \rangle$，结合 (9.27) 得到
$$f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_k - \mathbf{x}^* \rangle + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}_k \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2. \tag{9.28}$$

根据第二个投影定理（定理 9.8），我们有
$$\langle \mathbf{x}_k - \bar{t} \nabla f(\mathbf{x}_k) - \mathbf{x}_{k+1}, \mathbf{x}^* - \mathbf{x}_{k+1} \rangle \leq 0,$$
因此
$$\langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}^* \rangle \leq \frac{1}{\bar{t}} \langle \mathbf{x}_k - \mathbf{x}_{k+1}, \mathbf{x}_{k+1} - \mathbf{x}^* \rangle. \tag{9.29}$$

因此，结合 (9.28)、(9.29) 并利用不等式 $\bar{t} \leq \frac{1}{L}$，我们得到
$$\begin{aligned}
f(\mathbf{x}_{k+1}) & \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_k - \mathbf{x}^* \rangle + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}_k \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 \\
& = f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}^* \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 \\
& \leq f(\mathbf{x}^*) + \frac{1}{\bar{t}} \langle \mathbf{x}_k - \mathbf{x}_{k+1}, \mathbf{x}_{k+1} - \mathbf{x}^* \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 \\
& \leq f(\mathbf{x}^*) + \frac{1}{\bar{t}} \langle \mathbf{x}_k - \mathbf{x}_{k+1}, \mathbf{x}_{k+1} - \mathbf{x}^* \rangle + \frac{1}{2\bar{t}} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 \\
& = f(\mathbf{x}^*) + \frac{1}{2\bar{t}} (\|\mathbf{x}_k - \mathbf{x}^*\|^2 - \|\mathbf{x}_{k+1} - \mathbf{x}^*\|^2),
\end{aligned}$$
从而建立了 (a) 部分。

为证明第 (b) 部分，将不等式 (9.25) 对 $k = 0, 1, 2, \dots, n-1$ 求和，得到

$$\|\mathbf{x}_n - \mathbf{x}^*\|^2 - \|\mathbf{x}_0 - \mathbf{x}^*\|^2 \leq 2\tilde{t} \sum_{k=0}^{n-1} (f(\mathbf{x}^*) - f(\mathbf{x}_{k+1})) \leq 2\tilde{t}n(f(\mathbf{x}^*) - f(\mathbf{x}_n)),$$

其中最后一个不等式利用了生成序列函数值的单调性。因此，

$$f(\mathbf{x}_n) - f^* \leq \frac{\|\mathbf{x}_0 - \mathbf{x}^*\|^2 - \|\mathbf{x}_n - \mathbf{x}^*\|^2}{2\tilde{t}n} \leq \frac{\|\mathbf{x}_0 - \mathbf{x}^*\|^2}{2\tilde{t}n},$$

如所要求。$\square$

注意，当常数步长选择为 $\tilde{t} = \frac{1}{L}$ 时，结果 (9.26) 变为

$$f(\mathbf{x}_n) - f^* \leq \frac{L\|\mathbf{x}_0 - \mathbf{x}^*\|^2}{2n}.$$

定理 9.16 中得到的 $O(1/n)$ 收敛速率称为*次线性收敛速率*。我们还可以推导出序列本身的收敛性，为此我们注意到，由 (9.25) 可知该序列满足一个称为 *Fejér 单调性* 的性质，我们在下面的引理中明确陈述。

**引理 9.17（梯度投影法生成序列的 Fejér 单调性）。** *在定理 9.16 的设定下，序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 对于任意 $\mathbf{x}^* \in X^*$ 和 $k \geq 0$ 满足以下不等式：*
$$\|\mathbf{x}_{k+1} - \mathbf{x}^*\| \leq \|\mathbf{x}_k - \mathbf{x}^*\|.$$

**证明。** 证明由 (9.25) 以及 $f(\mathbf{x}^*) \leq f(\mathbf{x}_{k+1})$ 这一事实得出。$\square$

我们现在准备证明序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 收敛到一个最优解。

**定理 9.18（梯度投影法生成序列的收敛性）。** *在定理 9.16 的设定下，使用常数步长 $t_k = \tilde{t} \in (0, \frac{1}{L}]$ 的梯度投影法生成的序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 收敛到一个最优解。*

**证明。** 结果由序列的 Fejér 单调性得出。首先，由定理 9.16 的第 (b) 部分可知 $f(\mathbf{x}_k) \to f^*$，其中 $f^*$ 是问题 (P) 的最优值，因此由 $f$ 的连续性，序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 的任何极限点都是最优解。此外，由 Fejér 单调性性质，对于任意 $\mathbf{x}^* \in X^*$，我们有 $\|\mathbf{x}_k - \mathbf{x}^*\| \leq \|\mathbf{x}_0 - \mathbf{x}^*\|$，这意味着序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 是有界的，从而确立了该序列至少有一个极限点的事实。为了证明整个序列的收敛性，令 $\tilde{\mathbf{x}}$ 为序列 $\{\mathbf{x}_k\}_{k \geq 0}$ 的一个极限点，即存在一个子序列 $\{\mathbf{x}_{k_j}\}_{j \geq 0}$ 使得 $\mathbf{x}_{k_j} \to \tilde{\mathbf{x}}$。由于 $\tilde{\mathbf{x}} \in X^*$，由 Fejér 单调性可知，对于任意 $k \geq 0$

$$\|\mathbf{x}_{k+1} - \tilde{\mathbf{x}}\| \leq \|\mathbf{x}_k - \tilde{\mathbf{x}}\|.$$

因此，$\{\|\mathbf{x}_k - \tilde{\mathbf{x}}\|\}_{k \geq 0}$ 是一个非递增序列，它有下界（由零界定），因此收敛。由于当 $j \to \infty$ 时 $\|\mathbf{x}_{k_j} - \tilde{\mathbf{x}}\| \to 0$，由此可知整个序列 $\{\|\mathbf{x}_k - \tilde{\mathbf{x}}\|\}_{k \geq 0}$ 收敛到零，从而当 $k \to \infty$ 时 $\mathbf{x}_k \to \tilde{\mathbf{x}}$。$\square$

### 9.5. 稀疏约束问题

到目前为止，我们考虑了可行集 $C$ 为凸集的问题。在本节中，我们将研究一类可行集为非凸集的问题。因此，到目前为止推导出的任何结果都不适用于这类问题，我们将看到，除了凸情况和非凸情况之间的一些相似之处外，在可获得的结果类型方面存在实质性差异。

#### 9.5.1 定义与记号

在本节中，我们考虑在稀疏约束下最小化一个连续可微目标函数的问题。更具体地说，我们考虑问题

$$\begin{aligned} (\mathrm{S}) \quad & \min \quad f(\mathbf{x}) \ & \text { s.t. } \quad\|\mathbf{x}\|_{0} \leq s, \end{aligned}$$

其中 $f: \mathbb{R}^{n} \rightarrow \mathbb{R}$ 是一个有下界的连续可微函数，其梯度具有 Lipschitz 常数 $L_{f}$，$s>0$ 是一个小于 $n$ 的整数，$\|\mathbf{x}\|_{0}$ 是所谓的 $\mathbf{x}$ 的 $\ell_{0}$-范数，它计算 $\mathbf{x}$ 中非零分量的个数：

$$\|\mathbf{x}\|_{0}=|\{i: x_{i} \neq 0\}|.$$

重要的是要注意，$\ell_{0}$-范数实际上*不是*一个范数。事实上，它不满足齐次性性质，因为对于 $\lambda \neq 0$，有 $\|\lambda \mathbf{x}\|_{0}=\|\mathbf{x}\|_{0}$。我们不假设 $f$ 是凸函数。约束集当然是非凸的，并且本章的大部分分析对问题 (S) 不成立。尽管如此，这类问题很重要，并且在压缩感知等领域有许多应用，因此值得研究它并理解如何调整凸集上的“经典”结果以使其对问题 (S) 有效。首先，我们从一些记号开始。对于给定的向量 $\mathbf{x} \in \mathbb{R}^{n}$，$\mathbf{x}$ 的支撑集定义为

$$I_{1}(\mathbf{x}) \equiv\{i: x_{i} \neq 0\}$$

其补集为

$$I_{0}(\mathbf{x}) \equiv\{i: x_{i}=0\}.$$

我们用 $C_{s}$ 表示至多 $s$-稀疏的向量 $\mathbf{x}$ 的集合，即它们最多有 $s$ 个非零元素：

$$C_{s}=\left\{\mathbf{x}:\|\mathbf{x}\|_{0} \leq s\right\}.$$

在此记号下，问题 (S) 可以写为

$$\min \left\{f(\mathbf{x}): \mathbf{x} \in C_{s}\right\}.$$

对于向量 $\mathbf{x} \in \mathbb{R}^{n}$ 和 $i \in\{1,2, \ldots, n\}$，$\mathbf{x}$ 中第 $i$ 大的绝对值分量记为 $M_{i}(\mathbf{x})$，因此特别地

$$M_{1}(\mathbf{x}) \geq M_{2}(\mathbf{x}) \geq \cdots \geq M_{n}(\mathbf{x}).$$

此外，$M_{1}(\mathbf{x})=\max _{i=1, \ldots, n}\left|x_{i}\right|$ 且 $M_{n}(\mathbf{x})=\min _{i=1, \ldots, n}\left|x_{i}\right|$。

#### 9.5.2 L-平稳性

我们首先将平稳性的概念扩展到问题 (S) 的情况。我们将使用正交投影来表征平稳性。回顾一下，$\mathbf{x}^*$ 是在闭凸集 $C$ 上最小化一个连续可微函数的问题的平稳点，当且仅当

$$\mathbf{x}^* = P_C(\mathbf{x}^* - s\nabla f(\mathbf{x}^*)), \tag{9.30}$$

其中 $s$ 是任意正数。有趣的是（参见定理 9.10），条件 (9.30)——尽管用参数 $s$ 表示——实际上并不依赖于 $s$。当 $C = C_s$ 时，关系 (9.30) 不再是一个有效的条件，因为正交投影在非凸集上不是唯一的，并且实际上是一个多值映射，这意味着它的值构成一个由下式给出的集合：

$$P_{C_s}(\mathbf{x}) = \operatorname{argmin}_{\mathbf{y}} \{\|\mathbf{y} - \mathbf{x}\| : \mathbf{y} \in C_s\}.$$

$P_{C_s}(\mathbf{x})$ 中向量的存在性由 $C_s$ 的闭性和函数 $\|\mathbf{y} - \mathbf{x}\|$（关于 $\mathbf{y}$）的强制性得出。为了将 (9.30) 扩展到稀疏约束问题 (S)，我们引入“L-平稳性”的概念。

**定义 9.19。** 向量 $\mathbf{x}^* \in C_s$ 被称为 (S) 的一个 L-平稳点，如果它满足关系

$$[\mathrm{NC}_L] \quad \mathbf{x}^* \in P_{C_s} \left(\mathbf{x}^* - \frac{1}{L}\nabla f(\mathbf{x}^*)\right). \tag{9.31}$$

如前所述，正交投影算子 $P_{C_s}(\cdot)$ 不是单值的。在这种情况下，正交投影 $P_{C_s}(\mathbf{x})$ 包含所有由 $\mathbf{x}$ 中绝对值最大的 $s$ 个分量组成且其他位置为零的向量。通常，绝对值最大的 $s$ 个分量可能有多种选择，每种选择都会在集合 $P_{C_s}(\mathbf{x})$ 中产生另一个向量。例如，

$$P_{C_2}((2, 1, 1)^T) = \{(2, 1, 0)^T, (2, 0, 1)^T\}.$$

下面我们将证明，在假设 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 的情况下，只要 $L > L_f$，L-平稳性就是最优性的必要条件。

在证明这个结果之前，我们描述 $[\mathrm{NC}_L]$ 的一个更明确的表示。

**引理 9.20。** 对于任意 $L > 0$，$\mathbf{x}^* \in C_s$ 满足 $[\mathrm{NC}_L]$ 当且仅当

$$\left|\frac{\partial f}{\partial x_i}(\mathbf{x}^*)\right| \begin{cases} \leq LM_s(\mathbf{x}^*) & \text{if } i \in I_0(\mathbf{x}^*), \\ = 0 & \text{if } i \in I_1(\mathbf{x}^*). \end{cases} \tag{9.32}$$

**证明。** $[\mathrm{NC}_L] \Rightarrow (9.32)$。假设 $\mathbf{x}^* \in C_s$ 满足 $[\mathrm{NC}_L]$。注意，对于任意索引 $j \in \{1, 2, \dots, n\}$，$P_{C_s}(\mathbf{x}^* - \frac{1}{L}\nabla f(\mathbf{x}^*))$ 中任何向量的第 $j$ 个分量要么为零，要么等于 $x_j^* - \frac{1}{L}\frac{\partial f}{\partial x_j}(\mathbf{x}^*)$。现在，由于 $\mathbf{x}^* \in P_{C_s}(\mathbf{x}^* - \frac{1}{L}\nabla f(\mathbf{x}^*))$，由此可知，如果 $i \in I_1(\mathbf{x}^*)$，则 $x_i^* = x_i^* - \frac{1}{L}\frac{\partial f}{\partial x_i}(\mathbf{x}^*)$，因此 $\frac{\partial f}{\partial x_i}(\mathbf{x}^*) = 0$。如果 $i \in I_0(\mathbf{x}^*)$，则 $|x_i^* - \frac{1}{L}\frac{\partial f}{\partial x_i}(\mathbf{x}^*)| \leq M_s(\mathbf{x}^*)$，结合 $x_i^* = 0$ 这一事实意味着 $|\frac{\partial f}{\partial x_i}(\mathbf{x}^*)| \leq LM_s(\mathbf{x}^*)$，因此 (9.32) 成立。

### 9.5. 稀疏约束问题

设 $\{\mathbf{x}^*\}$。若 $\|\mathbf{x}^*\|_0 = s$，则 $M_s(\mathbf{x}^*) \neq 0$ 且 $|I_1(\mathbf{x}^*)| = s$。由 (9.32) 得，

$$\left| x_i^* - \frac{1}{L} \frac{\partial f}{\partial x_i}(\mathbf{x}^*) \right| \begin{cases} = |x_i^*|, & i \in I_1(\mathbf{x}^*), \\ \leq M_s(\mathbf{x}^*), & i \in I_0(\mathbf{x}^*). \end{cases}$$

因此，向量 $\mathbf{x}^* - \frac{1}{L} \nabla f(\mathbf{x}^*)$ 包含了 $\mathbf{x}^*$ 中绝对值最大的 $s$ 个分量，而所有其他分量的绝对值均小于或等于它们，从而 $[\mathrm{NC}_L]$ 成立。$\square$

显然，条件 (9.32) 依赖于常数 $L$；对于较小的 $L$ 值，该条件更为严格。这表明非凸情形下的情况有所不同。在继续展示 $L$-平稳性在何种条件下是必要最优性条件之前，我们将证明以下技术性且有用的结果。该分析严重依赖于下降引理（引理 4.22）。我们回顾该引理指出：若 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 且 $L \geq L_f$，则

$$f(\mathbf{y}) \leq b_L(\mathbf{y}, \mathbf{x}),$$

其中

$$b_L(\mathbf{y}, \mathbf{x}) \equiv f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle + \frac{L}{2} \|\mathbf{x} - \mathbf{y}\|^2. \tag{9.33}$$

**引理 9.21.** *假设 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 且 $L > L_f$。则对于任意满足*

$$\mathbf{y} \in P_{C_s} \left( \mathbf{x} - \frac{1}{L} \nabla f(\mathbf{x}) \right), \tag{9.34}$$

*的 $\mathbf{x} \in C_s$ 和 $\mathbf{y} \in C_s$，我们有*

$$f(\mathbf{x}) - f(\mathbf{y}) \geq \frac{L - L_f}{2} \|\mathbf{x} - \mathbf{y}\|^2. \tag{9.35}$$

*证明.* 注意 (9.34) 可写为

$$\mathbf{y} \in \operatorname{argmin}_{\mathbf{z} \in C_s} \left\| \mathbf{z} - \left( \mathbf{x} - \frac{1}{L} \nabla f(\mathbf{x}) \right) \right\|^2. \tag{9.36}$$

由于

$$b_L(\mathbf{z}, \mathbf{x}) = f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{z} - \mathbf{x} \rangle + \frac{L}{2} \|\mathbf{z} - \mathbf{x}\|^2$$
$$= \frac{L}{2} \left\| \mathbf{z} - \left( \mathbf{x} - \frac{1}{L} \nabla f(\mathbf{x}) \right) \right\|^2 + \underbrace{f(\mathbf{x}) - \frac{1}{2L} \|\nabla f(\mathbf{x})\|^2}_{\text{constant w.r.t. } \mathbf{z}},$$

因此，最小化问题 (9.36) 等价于

$$\mathbf{y} \in \operatorname{argmin}_{\mathbf{z} \in C_s} b_L(\mathbf{z}, \mathbf{x}).$$

这意味着

$$b_L(\mathbf{y}, \mathbf{x}) \leq b_L(\mathbf{x}, \mathbf{x}) = f(\mathbf{x}). \tag{9.37}$$

现在，由下降引理得

$$f(\mathbf{x}) - f(\mathbf{y}) \geq f(\mathbf{x}) - b_{L_f}(\mathbf{y}, \mathbf{x}),$$

结合 (9.37) 和恒等式

$$b_{L_f}(\mathbf{y}, \mathbf{x}) = b_L(\mathbf{y}, \mathbf{x}) - \frac{L - L_f}{2} \|\mathbf{x} - \mathbf{y}\|^2$$

即得 (9.35)。$\square$

我们现在准备证明在条件 $L > L_f$ 下 $L$-平稳性性质的必要性。

**定理 9.22** ($L$-平稳性作为必要最优性条件)。*假设 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 且 $L > L_f$。设 $\mathbf{x}^*$ 是 (S) 的一个最优解。则*

(i) $\mathbf{x}^*$ 是一个 $L$-平稳点，

(ii) *集合 $P_{C_s}(\mathbf{x}^* - \frac{1}{L} \nabla f(\mathbf{x}^*))$ 是一个单点集。*$^6$

*证明.* 我们将同时证明两部分。假设相反，存在一个向量

$$\mathbf{y} \in P_{C_s}\left(\mathbf{x}^* - \frac{1}{L} \nabla f(\mathbf{x}^*)\right), \tag{9.38}$$

且 $\mathbf{y} \neq \mathbf{x}^*$。在引理 9.21 中令 $\mathbf{x} = \mathbf{x}^*$，我们有

$$f(\mathbf{x}^*) - f(\mathbf{y}) \geq \frac{L - L_f}{2} \|\mathbf{x}^* - \mathbf{y}\|^2,$$

这与 $\mathbf{x}^*$ 的最优性矛盾。因此我们得出结论，$\mathbf{x}^*$ 是集合 $P_{C_s}(\mathbf{x}^* - \frac{1}{L} \nabla f(\mathbf{x}^*))$ 中的唯一向量。$\square$

总结一下，我们已经证明，在 $\nabla f$ 满足 Lipschitz 条件下，对于任意 $L > L_f$，$L$-平稳性是一个必要最优性条件。

### 9.5.3 $\cdot$ 迭代硬阈值方法

求解问题 (S) 的一种方法是采用梯度投影算法的如下自然推广。该方法可视为一种旨在“强制”满足 $L$-平稳条件 (9.31) 的不动点方法：

$$\mathbf{x}^{k+1} \in P_{C_s}\left(\mathbf{x}^k - \frac{1}{L} \nabla f(\mathbf{x}^k)\right), \quad k = 0, 1, 2, \ldots \tag{9.39}$$

该方法在文献中被称为*迭代硬阈值 (IHT)* 方法，我们将采用这一术语。

> **IHT 方法**
> **输入：** 常数 $L > L_f$。
> - **初始化：** 选择 $\mathbf{x}_0 \in C_s$。
> - **一般步骤：** $\mathbf{x}^{k+1} \in P_{C_s}\left(\mathbf{x}^k - \frac{1}{L} \nabla f(\mathbf{x}^k)\right), \quad k = 0, 1, 2, \ldots$

可以证明，IHT 方法的一般步骤等价于关系

$$\mathbf{x}^{k+1} \in \operatorname{argmin}_{\mathbf{x} \in C_s} h_L(\mathbf{x}, \mathbf{x}^k),$$

其中 $h_L(\mathbf{x}, \mathbf{y})$ 由 (9.33) 定义。（另见引理 9.21 的证明。）

IHT 方法的几个基本性质总结在以下引理中。

**引理 9.23.** *假设 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 且 $f$ 有下界。设 $\{\mathbf{x}^k\}_{k \geq 0}$ 是由 IHT 方法以常数步长 $\frac{1}{L}$ 生成的序列，其中 $L > L_f$。则*

- (a) $f(\mathbf{x}^k) - f(\mathbf{x}^{k+1}) \geq \frac{L - L_f}{2} \|\mathbf{x}^k - \mathbf{x}^{k+1}\|^2$,
- (b) $\{f(\mathbf{x}^k)\}_{k \geq 0}$ 是一个非增序列，
- (c) $\|\mathbf{x}^k - \mathbf{x}^{k+1}\| \to 0$,
- (d) *对于每个 $k = 0, 1, 2, \dots$，若 $\mathbf{x}^k \neq \mathbf{x}^{k+1}$，则 $f(\mathbf{x}^{k+1}) < f(\mathbf{x}^k)$。*

**证明.** 部分 (a) 通过将 $\mathbf{x} = \mathbf{x}^k, \mathbf{y} = \mathbf{x}^{k+1}$ 代入 (9.35) 得到。部分 (b) 直接由部分 (a) 得出。为证明 (c)，注意由于 $\{f(\mathbf{x}^k)\}_{k \geq 0}$ 是一个非增序列且有下界（由 $f$ 有下界可知），它收敛到某个极限 $\ell$，因此当 $k \to \infty$ 时 $f(\mathbf{x}^k) - f(\mathbf{x}^{k+1}) \to \ell - \ell = 0$。因此，由部分 (a) 和 $L > L_f$ 的事实，极限 $\|\mathbf{x}^k - \mathbf{x}^{k+1}\| \to 0$ 成立。最后，(d) 是 (a) 的直接推论。$\square$

如前所述，IHT 算法可视为求解 $L$-平稳性条件的不动点方法。以下定理指出，由 IHT 方法以常数步长 $\frac{1}{L}$ 生成的序列的所有聚点确实是 $L$-平稳点。

**定理 9.24.** *假设 $f \in C_{L_f}^{1,1}(\mathbb{R}^n)$ 且 $f$ 有下界。设 $\{\mathbf{x}^k\}_{k \geq 0}$ 是由 IHT 方法以步长 $\frac{1}{L}$ 生成的序列，其中 $L > L_f$。则 $\{\mathbf{x}^k\}_{k \geq 0}$ 的任何聚点都是一个 $L$-平稳点。*

**证明.** 假设 $\mathbf{x}^*$ 是序列的一个聚点。则存在一个收敛到 $\mathbf{x}^*$ 的子序列 $\{\mathbf{x}^{k_n}\}_{n \geq 0}$。由引理 9.23，

$$f(\mathbf{x}^{k_n}) - f(\mathbf{x}^{k_n+1}) \geq \frac{L - L_f}{2} \|\mathbf{x}^{k_n} - \mathbf{x}^{k_n+1}\|^2.$$

由于 $\{f(\mathbf{x}^{k_n})\}_{n \geq 0}$ 和 $\{f(\mathbf{x}^{k_n+1})\}_{n \geq 0}$ 作为非增且有下界的序列都收敛到同一极限，因此当 $n \to \infty$ 时 $f(\mathbf{x}^{k_n}) - f(\mathbf{x}^{k_n+1}) \to 0$，结合 (9.41) 可得当 $n \to \infty$ 时 $\mathbf{x}^{k_n+1} \to \mathbf{x}^*$。回顾对于所有 $n \geq 0$，

$$\mathbf{x}^{k_n+1} \in P_{C_s}\left(\mathbf{x}^{k_n} - \frac{1}{L} \nabla f(\mathbf{x}^{k_n})\right).$$

设 $i \in I_1(\mathbf{x}^*)$。由 $\mathbf{x}^{k_n}$ 和 $\mathbf{x}^{k_n+1}$ 收敛到 $\mathbf{x}^*$，可知存在一个 $N$ 使得

$$x_i^{k_n}, x_i^{k_n+1} \neq 0 \text{ 对所有 } n > N,$$因此，对于 $n > N$，
$$x_i^{k_n+1} = x_i^{k_n} - \frac{1}{L} \frac{\partial f}{\partial x_i}(\mathbf{x}^{k_n}).$$

令 $n$ 趋于无穷大，并利用 $\nabla f$ 的连续性，我们得到
$$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) = 0.$$
现在令 $i \in I_0(\mathbf{x}^*)$。如果存在无穷多个索引 $k_n$ 使得 $x_i^{k_n+1} \neq 0$，那么与之前的情况类似，对于这些索引我们有 $x_i^{k_n+1} = x_i^{k_n} - \frac{1}{L} \frac{\partial f}{\partial x_i}(\mathbf{x}^{k_n})$，这意味着（通过取极限）$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) = 0$。特别地，$\left| \frac{\partial f}{\partial x_i}(\mathbf{x}^*) \right| \leq L M_s(\mathbf{x}^*)$。另一方面，如果存在一个 $M > 0$ 使得对于所有 $n > M$ 都有 $x_i^{k_n+1} = 0$，那么
$$\left| x_i^{k_n} - \frac{1}{L} \frac{\partial f}{\partial x_i}(\mathbf{x}^{k_n}) \right| \leq M_s\left( \mathbf{x}^{k_n} - \frac{1}{L} \nabla f(\mathbf{x}^{k_n}) \right) = M_s(\mathbf{x}^{k_n+1}).$$
因此，令 $n$ 趋于无穷大，同时利用函数 $M_s$ 的连续性，我们得到
$$\left| \frac{\partial f}{\partial x_i}(\mathbf{x}^*) \right| \leq L M_s(\mathbf{x}^*),$$
因此，根据引理 9.20，所需结果得证。$\square$

### 习题

9.1. 设 $f$ 是定义在非空闭凸集 $C \subseteq \mathbb{R}^n$ 上的连续可微凸函数。证明 $\mathbf{x}^* \in C$ 是问题
$$(\text{P}) \quad \min\{f(\mathbf{x}) : \mathbf{x} \in C\}$$
的最优解，当且仅当
$$\langle \nabla f(\mathbf{x}), \mathbf{x}^* - \mathbf{x} \rangle \leq 0 \text{ 对所有 } \mathbf{x} \in C.$$

9.2. ($\bullet$) 考虑 Huber 函数
$$H_{\mu}(\mathbf{x}) = \begin{cases} \frac{\|\mathbf{x}\|^2}{2\mu}, & \|\mathbf{x}\| \leq \mu, \\ \|\mathbf{x}\| - \frac{\mu}{2}, & \text{其他}, \end{cases}$$
其中 $\mu > 0$ 是给定参数。证明 $H_{\mu} \in C^{1,1}_{\frac{1}{\mu}}$。

9.3. 考虑最小化问题
$$(\text{Q}) \quad \begin{aligned} \min \quad & 2x_1^2 + 3x_2^2 + 4x_3^2 + 2x_1x_2 - 2x_1x_3 - 8x_1 - 4x_2 - 2x_3 \\ \text{s.t.} \quad & x_1, x_2, x_3 \geq 0. \end{aligned}$$
(i) 证明向量 $(\frac{17}{7}, 0, \frac{6}{7})^T$ 是 (Q) 的一个最优解。
(ii) 使用 MATLAB/Python 实现梯度投影法，采用常数步长 $\frac{1}{L}$，其中 $L$ 是目标函数梯度的 Lipschitz 常数。以零向量初始化该方法。展示前 100 次迭代的函数值和产生的解。

9.4. 考虑最小化问题
$$(\text{P}) \quad \min\{f(\mathbf{x}) : \mathbf{a}^T\mathbf{x} = 1, \mathbf{x} \in \mathbb{R}^n\},$$
其中 $f$ 是 $\mathbb{R}^n$ 上的连续可微函数，且 $\mathbf{a} \in \mathbb{R}^n_{++}$。证明满足 $\mathbf{a}^T\mathbf{x}^* = 1$ 的 $\mathbf{x}^*$ 是 (P) 的一个驻点，当且仅当
$$\frac{\frac{\partial f}{\partial x_1}(\mathbf{x}^*)}{a_1} = \frac{\frac{\partial f}{\partial x_2}(\mathbf{x}^*)}{a_2} = \cdots = \frac{\frac{\partial f}{\partial x_n}(\mathbf{x}^*)}{a_n}.$$

9.5. 考虑最小化问题
$$(\text{P}) \quad \min\{f(\mathbf{x}) : \mathbf{x} \in \Delta_n\},$$
其中 $f$ 是 $\Delta_n$ 上的连续可微函数。证明 $\mathbf{x}^* \in \Delta_n$ 是 (P) 的一个驻点，当且仅当存在 $\mu \in \mathbb{R}$ 使得
$$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) \begin{cases} = \mu, & x_i^* > 0, \\ \ge \mu, & x_i^* = 0. \end{cases}$$

9.6. 令
$$\text{Box}[\ell, \mathbf{u}] \equiv \{\mathbf{x} \in \mathbb{R}^n : \ell_i \le x_i \le u_i, i = 1, 2, \ldots, n\},$$
其中 $\ell, \mathbf{u} \in \mathbb{R}^n$ 是满足 $\ell \le \mathbf{u}$ 的给定向量。考虑最小化问题
$$(\text{P}) \quad \min\{f(\mathbf{x}) : \mathbf{x} \in \text{Box}[\ell, \mathbf{u}]\},$$
其中 $f$ 是 $\text{Box}[\ell, \mathbf{u}]$ 上的连续可微函数。证明 $\mathbf{x}^* \in \text{Box}[\ell, \mathbf{u}]$ 是 (P) 的一个驻点，当且仅当
$$\frac{\partial f}{\partial x_i}(\mathbf{x}^*) \begin{cases} = 0, & \ell_i < x_i^* < u_i, \\ \le 0, & x_i^* = u_i, \\ \ge 0, & x_i^* = \ell_i. \end{cases}$$

9.7. 设 $S \subseteq \mathbb{R}^n$ 是一个非空闭凸集，且 $f \in C_L^{1,1}(S)$ 是 $S$ 上的凸函数。假设问题
$$(\text{P}) \quad \min\{f(\mathbf{x}) : \mathbf{x} \in S\}$$
的最优值（记为 $f^*$）是有限的。证明对于任意 $\mathbf{x} \in S$，以下不等式成立：
$$f(\mathbf{x}) - f^* \ge \frac{1}{2L}\|G_L(\mathbf{x})\|^2,$$
其中 $G_L(\mathbf{x}) = L[\mathbf{x} - P_S(\mathbf{x} - \frac{1}{L}\nabla f(\mathbf{x}))]$。

9.8. ($\bullet$) 设 $f \in C_L^{1,1}(S)$ 是定义在非空闭凸集 $S \subseteq \mathbb{R}^n$ 上的强凸函数，强凸参数为 $\sigma > 0$，即（参见习题 7.26）
$$f(\mathbf{y}) \ge f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x} \rangle + \frac{\sigma}{2}\|\mathbf{x} - \mathbf{y}\|^2 \text{ 对所有 } \mathbf{x}, \mathbf{y} \in S.$$
考虑问题
$$(\text{P}) \quad \begin{aligned} &\min \quad f(\mathbf{x}) \\ &\text{s.t.} \quad \mathbf{x} \in S, \end{aligned}$$
其中 $S$ 是一个非空闭凸集。令 $\{\mathbf{x}_k\}_{k \geq 0}$ 是由梯度投影法求解问题 (P) 生成的序列，采用常数步长 $t_k = \frac{1}{L}$。令 $\mathbf{x}^*$ 是 (P) 的最优解，$f^*$ 是 (P) 的最优值。证明存在常数 $c \in [0, 1)$ 使得对于任意 $k \geq 0$
$$\|\mathbf{x}_{k+1} - \mathbf{x}^*\| \leq c \|\mathbf{x}_k - \mathbf{x}^*\|.$$
求出 $c$ 的显式表达式。

9.9. (o) 考虑函数
$$f(x_1, x_2, x_3) = x_1^2 + x_2^2 + x_3^2 - 2x_1x_2x_3.$$
(a) 找出 $f$ 的所有驻点，并根据它们是鞍点、严格/非严格局部/全局最小/最大点进行分类。
(b) 该函数在集合 $C_1 = \{\mathbf{x} \in \mathbb{R}^3 : |x_i| \leq \frac{1}{2}, i = 1, 2, 3\}$ 上是凸函数吗？在集合 $C_2 = \{\mathbf{x} \in \mathbb{R}^3 : |x_i| \leq 2, i = 1, 2, 3\}$ 上是凸函数吗？
(c) 考虑问题
$$(\text{P}) \quad \min \{f(x_1, x_2, x_3) : x_1 \geq -1, x_2 \geq -2, x_3 \geq -3\}.$$
描述用于求解问题 (P) 的梯度投影法的一般更新步骤，初始向量为 $\mathbf{x}^0 = (-2, -1, -1)^T$，步长为 0.1。显式计算该方法得到的前两个迭代向量 $\mathbf{x}^1, \mathbf{x}^2$。
(d) 编写一个 MATLAB/Python 代码来实现 (c) 中描述的算法。运行该方法 100 次迭代。得到的向量和函数值是多少？

9.10. (a) 证明 $(x_1, x_2) = (1, 1)$ 是以下问题的最优解（你实际上不需要尝试求解该问题）
$$\begin{aligned} \min \quad & \sqrt{x_1^2 + x_2^2 + 1} - x_1 - 2x_2 \\ \text{s.t.} \quad & 0 \leq x_1 \leq 1, 0 \leq x_2 \leq 1. \end{aligned}$$
(b) 已知（参见习题 4.8）函数 $f : \mathbb{R}^n \to \mathbb{R}$ 定义为 $f(\mathbf{x}) = \sqrt{\|\mathbf{x}\|_2^2 + 1}$ 满足 $f \in C_1^{1,1}$（意味着它是可微的，且其梯度是 Lipschitz 连续的，常数为 1）。基于此，求函数 $g : \mathbb{R}^2 \to \mathbb{R}$ 的梯度的 Lipschitz 常数，该函数定义为
$$g(\mathbf{x}) = \sqrt{x_1^2 + 2x_1x_2 + 2x_2^2 + 1} - 7x_1 + 13x_2.$$

9.11. 在“源定位问题”中，我们已知 $m$ 个传感器的位置 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m \in \mathbb{R}^n$ 以及传感器与位于 $\mathbf{x} \in \mathbb{R}^n$ 的未知“源”之间的近似距离：
$$d_i \approx \|\mathbf{x} - \mathbf{a}_i\|.$$
该问题是在给定位置 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$ 和近似距离 $d_1, d_2, \dots, d_m > 0$ 的情况下，寻找/估计 $\mathbf{x}$。以下将该问题自然表述为最小化问题的形式在习题 4.5 中引入：
$$(\text{SL}) \quad \min_{\mathbf{x} \in \mathbb{R}^n} \left\{ \sum_{i=1}^m (\|\mathbf{x} - \mathbf{a}_i\| - d_i)^2 \right\}.$$

(i) 证明问题 (SL) 等价于问题

(SL2) $\min_{\mathbf{x}, \mathbf{u}_1, \dots, \mathbf{u}_m} f(\mathbf{x}, \mathbf{u}_1, \dots, \mathbf{u}_m) \equiv \sum_{i=1}^m (\|\mathbf{x} - \mathbf{a}_i\|^2 - 2d_i \mathbf{u}_i^T(\mathbf{x} - \mathbf{a}_i) + d_i^2)$
s.t. $\|\mathbf{u}_i\| \leq 1, i = 1, \dots, m$,
$\mathbf{x} \in \mathbb{R}^n$,

其等价性在于：$\mathbf{x}$ 是 (SL) 的最优解，当且仅当存在 $(\mathbf{u}_1, \mathbf{u}_2, \dots, \mathbf{u}_m)$ 使得 $(\mathbf{x}, \mathbf{u}_1, \mathbf{u}_2, \dots, \mathbf{u}_m)$ 是 (SL2) 的最优解。

(ii) 证明 $L = 4\sqrt{\frac{m^2}{4} + \sum_{i=1}^m d_i^2}$ 是 $\nabla f$ 的一个 Lipschitz 常数。

(iii) 写出使用常数步长 $\frac{1}{L}$ 的梯度投影法求解问题 (SL2) 的一般更新步骤。

### 精选问题的完整解答与最终答案

9.2. $H_\mu$ 的梯度由下式给出

$\nabla H_\mu(\mathbf{x}) = \begin{cases} \frac{\mathbf{x}}{\mu}, & \|\mathbf{x}\| \leq \mu, \\ \frac{\mathbf{x}}{\|\mathbf{x}\|}, & \text{else}. \end{cases}$

容易看出 $\nabla H_\mu(\mathbf{x}) = \frac{1}{\mu} P_{B[0, \mu]}(\mathbf{x})$，其中 $B[0, \mu]$ 是以 0 为中心、半径为 $\mu$ 的闭球。根据正交投影算子的非扩张性（定理 9.9），我们可以推断出对于任意 $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$，不等式

$\|\nabla H_\mu(\mathbf{x}) - \nabla H_\mu(\mathbf{y})\| = \frac{1}{\mu} \|P_{B[0, \mu]}(\mathbf{x}) - P_{B[0, \mu]}(\mathbf{y})\| \leq \frac{1}{\mu} \|\mathbf{x} - \mathbf{y}\|$

成立，从而得到所需结果。

9.8. 根据下降引理（引理 4.22），我们有

$f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}_k) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}_k \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2$. (9.42)

$f$ 的强凸性意味着 $f(\mathbf{x}_k) \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_k - \mathbf{x}^* \rangle - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2$，将其与 (9.42) 结合得到

$f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_k - \mathbf{x}^* \rangle - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2 + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}_k \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2$. (9.43)

根据第二投影定理（定理 9.8），我们有

$\langle \mathbf{x}_k - \frac{1}{L} \nabla f(\mathbf{x}_k) - \mathbf{x}_{k+1}, \mathbf{x}^* - \mathbf{x}_{k+1} \rangle \leq 0$，

因此

$\langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}^* \rangle \leq L \langle \mathbf{x}_k - \mathbf{x}_{k+1}, \mathbf{x}_{k+1} - \mathbf{x}^* \rangle$. (9.44)

因此，结合 (9.43) 和 (9.44)，我们得到

$$f(\mathbf{x}_{k+1}) \leq f(\mathbf{x}^*) + \langle \nabla f(\mathbf{x}_k), \mathbf{x}_{k+1} - \mathbf{x}^* \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2$$
$$\leq f(\mathbf{x}^*) + L \langle \mathbf{x}_k - \mathbf{x}_{k+1}, \mathbf{x}_{k+1} - \mathbf{x}^* \rangle + \frac{L}{2} \|\mathbf{x}_k - \mathbf{x}_{k+1}\|^2 - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2$$
$$= f(\mathbf{x}^*) + \frac{L}{2} (\|\mathbf{x}_k - \mathbf{x}^*\|^2 - \|\mathbf{x}_{k+1} - \mathbf{x}^*\|^2) - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2.$$

由于 $\mathbf{x}^*$ 是 (P) 的最优解，我们得出 $f(\mathbf{x}_{k+1}) \geq f(\mathbf{x}^*)$，因此

$$\frac{L}{2} (\|\mathbf{x}_k - \mathbf{x}^*\|^2 - \|\mathbf{x}_{k+1} - \mathbf{x}^*\|^2) - \frac{\sigma}{2} \|\mathbf{x}_k - \mathbf{x}^*\|^2 \geq 0,$$

这意味着

$$\|\mathbf{x}_{k+1} - \mathbf{x}^*\|^2 \leq \left(1 - \frac{\sigma}{L}\right) \|\mathbf{x}_k - \mathbf{x}^*\|^2.$$

因此，$c$ 的表达式为 $c = \sqrt{1 - \frac{\sigma}{L}}$。

9.9. (a) $(0,0,0)^T$-严格局部最小值（非全局最小值）；$(1,1,1)^T, (1,-1,-1)^T, (-1,1,-1)^T, (-1,-1,1)^T$-鞍点。
(b) 在 $C_1$ 上是凸的；在 $C_2$ 上是非凸的。
(c) $\mathbf{x}^1 = (-1, -0.4, -0.4)^T$, $\mathbf{x}_2 = (-0.768, -0.24, -0.24)^T$。
(d) 经过 100 次迭代后，该方法达到 $\mathbf{x}^{100} = 10^{-9}(-0.2332, -0.0284, -0.0284)^T$，其值为 $f^* = 5.599 \cdot 10^{-20}$。

# 第 10 章
### 线性约束问题的最优性条件

在上一章中，我们讨论了*平稳性*的概念，这是对于具有可微目标函数和闭凸可行集的问题的一个必要最优性条件。这个概念的主要缺点之一是，对于大多数可行集，验证该条件是否满足相当困难，而使用它来实际解决底层的优化问题则更加困难。本章的主要目标是推导一个更容易处理的等价最优性条件。我们将针对线性约束问题的特殊情况建立所谓的 KKT 条件。

#### 10.1 分离定理与择一定理

我们从一个关于凸集的非常简单但强大的结果开始，即一个点与一个闭凸集之间的分离定理。这个结果将是后面讨论的所有最优性条件的基础。给定一个非空集合 $S \subseteq \mathbb{R}^n$，一个超平面 $H = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T\mathbf{x} = b\}$（$\mathbf{a} \in \mathbb{R}^n \setminus \{0\}$，$b \in \mathbb{R}$）被称为*严格分离*一个点 $\mathbf{y} \notin S$ 与 $S$，如果

$$\mathbf{a}^T\mathbf{y} > b$$

并且

$$\mathbf{a}^T\mathbf{x} \leq b \text{ for all } \mathbf{x} \in S.$$

一个点与一个闭凸集之间分离的示意图见图 10.1。我们的下一个结果表明，只要一个点不属于一个闭凸集，它总是可以被严格分离。

![](img/1c0463bdf4b5518c41bce363910ad9b5_243_0.png)

**定理 10.1（严格分离定理）。** 设 $C \subseteq \mathbb{R}^n$ 是一个非空闭凸集，且 $\mathbf{y} \notin C$。则存在 $\mathbf{p} \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ 和 $\alpha \in \mathbb{R}$ 使得
$$\mathbf{p}^T \mathbf{y} > \alpha$$
并且
$$\mathbf{p}^T \mathbf{x} \leq \alpha \text{ for all } \mathbf{x} \in C.$$

**证明。** 根据第二投影定理（定理 9.8），向量 $\bar{\mathbf{x}} = P_C(\mathbf{y}) \in C$ 满足
$$(\mathbf{y} - \bar{\mathbf{x}})^T (\mathbf{x} - \bar{\mathbf{x}}) \leq 0 \text{ for all } \mathbf{x} \in C,$$
这等价于
$$(\mathbf{y} - \bar{\mathbf{x}})^T \mathbf{x} \leq (\mathbf{y} - \bar{\mathbf{x}})^T \bar{\mathbf{x}} \text{ for all } \mathbf{x} \in C.$$
记 $\mathbf{p} = \mathbf{y} - \bar{\mathbf{x}} \neq \mathbf{0}$（因为 $\mathbf{y} \notin C$）且 $\alpha = (\mathbf{y} - \bar{\mathbf{x}})^T \bar{\mathbf{x}}$。那么对于所有 $\mathbf{x} \in C$，我们有 $\mathbf{p}^T \mathbf{x} \leq \alpha$。另一方面，
$$\mathbf{p}^T \mathbf{y} = (\mathbf{y} - \bar{\mathbf{x}})^T \mathbf{y} = (\mathbf{y} - \bar{\mathbf{x}})^T (\mathbf{y} - \bar{\mathbf{x}}) + (\mathbf{y} - \bar{\mathbf{x}})^T \bar{\mathbf{x}} = \|\mathbf{y} - \bar{\mathbf{x}}\|^2 + \alpha > \alpha,$$
从而证明了结果。$\square$

如前所述，严格分离定理极其重要，因为它是许多最优性条件的基础。我们首先用它来证明一个*择一定理*，在文献中被称为*Farkas 引理*。我们称其为择一定理，因为它本质上指出两个系统（“择一”）中恰好有一个是可行的。

**引理 10.2（Farkas 引理）。** 设 $\mathbf{c} \in \mathbb{R}^n$ 且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。则以下系统中*恰好有一个*有解：

I. $\mathbf{A}\mathbf{x} \leq \mathbf{0}, \mathbf{c}^T \mathbf{x} > 0$。

II. $\mathbf{A}^T \mathbf{y} = \mathbf{c}, \mathbf{y} \geq \mathbf{0}$。

在继续证明该引理之前，让我们先看一个例子。为此，考虑以下例子：
$$\mathbf{A} = \begin{pmatrix} 1 & 5 \\ -1 & 2 \end{pmatrix}, \quad \mathbf{c} = \begin{pmatrix} -1 \\ 9 \end{pmatrix}.$$

陈述系统 I *不可行*意味着系统 $\mathbf{A}\mathbf{x} \leq \mathbf{0}$ 蕴含不等式 $\mathbf{c}^T \mathbf{x} \leq 0$。因此，相关的问题是：当两个不等式
$$x_1 + 5x_2 \leq 0,$$
$$-x_1 + 2x_2 \leq 0$$
成立时，不等式 $-x_1 + 9x_2 \leq 0$ 是否成立。这个问题的答案是肯定的。事实上，我们可以通过注意到将第二个不等式乘以 2 加到第一个不等式上，就得到了所需的不等式 $-x_1 + 9x_2 \leq 0$，从而看出这种蕴含关系。因此，证明这种蕴含关系的论据是，行向量 $\mathbf{c}^T$ 可以写成 $\mathbf{A}$ 的行的锥组合，或者换句话说，$\mathbf{c}$ 是 $\mathbf{A}^T$ 的列的锥组合：
$$\begin{pmatrix} 1 \\ 5 \end{pmatrix} + 2 \begin{pmatrix} -1 \\ 2 \end{pmatrix} = \begin{pmatrix} -1 \\ 9 \end{pmatrix}$$

#### 10.2 ■ KKT条件

一个有趣的问题是：一个线性不等式组（“基础系统”）蕴含另一个线性不等式（“新不等式”）是否总是等价于这个新不等式可以写成基础系统中不等式的锥组合？根据**法卡斯引理**，这个问题的答案是肯定的！我们实际上更愿意从本讨论的精神来阐述法卡斯引理。这是可以做到的，因为一个替代定理（指出两个陈述A和B中恰好有一个为真）等价于一个结果（指出B等价于A的否定）。

**引理 10.3（法卡斯引理，第二种表述）。** *设 $\mathbf{c} \in \mathbb{R}^n$ 且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。则以下两个命题等价：*

- A. 蕴含关系 $\mathbf{A}\mathbf{x} \leq 0 \Rightarrow \mathbf{c}^T\mathbf{x} \leq 0$ 成立。
- B. 存在 $\mathbf{y} \in \mathbb{R}^m_+$ 使得 $\mathbf{A}^T\mathbf{y} = \mathbf{c}$。

*证明。* 假设系统B是可行的，即存在 $\mathbf{y} \in \mathbb{R}^m_+$ 使得 $\mathbf{A}^T\mathbf{y} = \mathbf{c}$。为了说明蕴含关系A成立，假设对于某个 $\mathbf{x} \in \mathbb{R}^n$ 有 $\mathbf{A}\mathbf{x} \leq 0$。然后从左边用 $\mathbf{y}^T$ 乘以这个不等式（由于 $\mathbf{y} \geq 0$，这是一个有效的操作）得到

$$\mathbf{y}^T\mathbf{A}\mathbf{x} \leq 0.$$

最后，利用 $\mathbf{c}^T = \mathbf{y}^T\mathbf{A}$ 这一事实，我们得到所需的不等式

$$\mathbf{c}^T\mathbf{x} \leq 0.$$

反方向则远不那么明显。假设蕴含关系A成立，我们来证明系统B是可行的。假设相反，系统B不可行，并考虑以下闭凸集：

$$S = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{x} = \mathbf{A}^T\mathbf{y} \text{ 对于某个 } \mathbf{y} \in \mathbb{R}^m_+\}.$$

上述集合的闭性由引理6.32得出。B的不可行性意味着 $\mathbf{c} \notin S$。根据定理10.1，存在一个向量 $\mathbf{p} \in \mathbb{R}^n \setminus \{0\}$ 和 $\alpha \in \mathbb{R}$ 使得 $\mathbf{p}^T\mathbf{c} > \alpha$ 且

$$\mathbf{p}^T\mathbf{x} \leq \alpha \text{ 对所有 } \mathbf{x} \in S. \tag{10.1}$$

由于 $\mathbf{0} \in S$，我们可以得出 $\alpha \geq 0$，因此也有 $\mathbf{p}^T\mathbf{c} > 0$。此外，(10.1) 等价于

$$\mathbf{p}^T\mathbf{A}^T\mathbf{y} \leq \alpha \text{ 对所有 } \mathbf{y} \geq 0$$

或等价于

$$(\mathbf{A}\mathbf{p})^T\mathbf{y} \leq \alpha \text{ 对所有 } \mathbf{y} \geq 0, \tag{10.2}$$

$\beta \to \infty$。取足够大的 $\beta$ 将与 (10.2) 矛盾。因此我们得出了与蕴含关系A成立的假设（使用向量 $\mathbf{p}$）相矛盾的结论，从而B成立。$\square$

下一个替代定理，称为“戈丹定理”，很大程度上基于法卡斯引理。

**定理 10.4（戈丹替代定理）。** 设 $\mathbf{A} \in \mathbb{R}^{m \times n}$。则以下两个系统中恰好有一个有解：

- A. $\mathbf{A}\mathbf{x} < 0$。
- B. $\mathbf{p} \neq 0, \mathbf{A}^T\mathbf{p} = 0, \mathbf{p} \geq 0$。

**证明。** 假设系统A有解。我们将证明系统B不可行。假设相反，B是可行的，即存在 $\mathbf{p} \neq 0$ 满足 $\mathbf{A}^T\mathbf{p} = 0, \mathbf{p} \geq 0$。从左边用 $\mathbf{x}^T$ 乘以等式 $\mathbf{A}^T\mathbf{p} = 0$ 得到

$(\mathbf{A}\mathbf{x})^T\mathbf{p} = 0$，

由于 $\mathbf{A}\mathbf{x} < 0$ 且 $0 \neq \mathbf{p} \geq 0$，这是不可能的。

现在假设系统A没有解。注意系统A等价于（$s$ 是一个标量）

$\mathbf{A}\mathbf{x} + s\mathbf{e} \leq 0$，
$s > 0$。

上述系统可以重写为

$\tilde{\mathbf{A}} \begin{pmatrix} \mathbf{x} \\ s \end{pmatrix} \leq 0, \quad \mathbf{c}^T \begin{pmatrix} \mathbf{x} \\ s \end{pmatrix} > 0$，

其中 $\tilde{\mathbf{A}} = (\mathbf{A} \quad \mathbf{e})$ 且 $\mathbf{c} = \mathbf{e}_{n+1}$。因此，A的不可行性等价于系统

$\tilde{\mathbf{A}}\mathbf{w} \leq 0, \quad \mathbf{c}^T\mathbf{w} > 0, \quad \mathbf{w} \in \mathbb{R}^{n+1}$

的不可行性。

根据法卡斯引理，存在 $\mathbf{z} \in \mathbb{R}^m_+$ 使得

$\begin{pmatrix} \mathbf{A}^T \\ \mathbf{e}^T \end{pmatrix} \mathbf{z} = \mathbf{c}$；

即存在 $\mathbf{z} \in \mathbb{R}^m_+$ 使得

$\mathbf{A}^T\mathbf{z} = 0, \quad \mathbf{e}^T\mathbf{z} = 1$。

由于 $\mathbf{e}^T\mathbf{z} = 1$，特别地，$\mathbf{z} \neq 0$，我们已经证明了存在 $0 \neq \mathbf{z} \in \mathbb{R}^m_+$ 使得 $\mathbf{A}^T\mathbf{z} = 0$，即系统B是可行的。$\square$

## 10.2. KKT条件

定理 10.5（线性约束问题的KKT条件；必要最优性条件）。考虑最小化问题

(P) $\min f(\mathbf{x})$ s.t. $\mathbf{a}_i^T \mathbf{x} \leq b_i, \quad i = 1, 2, \ldots, m,$

其中 $f$ 在 $\mathbb{R}^n$ 上连续可微，$\mathbf{a}_1, \mathbf{a}_2, \ldots, \mathbf{a}_m \in \mathbb{R}^n$，$b_1, b_2, \ldots, b_m \in \mathbb{R}$，并设 $\mathbf{x}^*$ 是 (P) 的一个局部最小点。则存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 使得

$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \mathbf{a}_i = 0$ (10.3)

且

$\lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = 0, \quad i = 1, 2, \ldots, m.$ (10.4)

证明。由于 $\mathbf{x}^*$ 是 (P) 的一个局部最小点，根据定理9.2，$\mathbf{x}^*$ 是一个驻点，这意味着对于每个满足 $\mathbf{a}_i^T \mathbf{x} \leq b_i$（对于任意 $i = 1, 2, \ldots, m$）的 $\mathbf{x} \in \mathbb{R}^n$，有 $\nabla f(\mathbf{x}^*)^T(\mathbf{x} - \mathbf{x}^*) \geq 0$。让我们将有效约束集记为

$I(\mathbf{x}^*) = \{i : \mathbf{a}_i^T \mathbf{x}^* = b_i\}$。

通过变量替换 $\mathbf{y} = \mathbf{x} - \mathbf{x}^*$，我们得到对于任何满足 $\mathbf{a}_i^T(\mathbf{y} + \mathbf{x}^*) \leq b_i$（对于任意 $i = 1, 2, \ldots, m$）的 $\mathbf{y} \in \mathbb{R}^n$，有 $\nabla f(\mathbf{x}^*)^T \mathbf{y} \geq 0$，即对于任何满足以下条件的 $\mathbf{y} \in \mathbb{R}^n$：

$\mathbf{a}_i^T \mathbf{y} \leq 0, \quad i \in I(\mathbf{x}^*)$，
$\mathbf{a}_i^T \mathbf{y} \leq b_i - \mathbf{a}_i^T \mathbf{x}^*, \quad i \notin I(\mathbf{x}^*)$。

我们将证明实际上可以移除上述系统中的第二组不等式，即以下蕴含关系是有效的：

$\mathbf{a}_i^T \mathbf{y} \leq 0$ 对所有 $i \in I(\mathbf{x}^*)$ $\Rightarrow \nabla f(\mathbf{x}^*)^T \mathbf{y} \geq 0$。

假设 $\mathbf{y}$ 满足 $\mathbf{a}_i^T \mathbf{y} \leq 0$ 对所有 $i \in I(\mathbf{x}^*)$。由于对于所有 $i \notin I(\mathbf{x}^*)$ 有 $b_i - \mathbf{a}_i^T \mathbf{x}^* > 0$，因此存在足够小的 $\alpha > 0$ 使得 $^7$ $\mathbf{a}_i^T(\alpha \mathbf{y}) \leq b_i - \mathbf{a}_i^T \mathbf{x}^*$。因此，由于对于任何 $i \in I(\mathbf{x}^*)$ 还有 $\mathbf{a}_i^T(\alpha \mathbf{y}) \leq 0$，根据驻点条件，$\nabla f(\mathbf{x}^*)^T(\alpha \mathbf{y}) \geq 0$，从而 $\nabla f(\mathbf{x}^*)^T \mathbf{y} \geq 0$。因此我们证明了

$\mathbf{a}_i^T \mathbf{y} \leq 0$ 对所有 $i \in I(\mathbf{x}^*)$ $\Rightarrow \nabla f(\mathbf{x}^*)^T \mathbf{y} \geq 0$。

因此，根据法卡斯引理，存在 $\lambda_i \geq 0, i \in I(\mathbf{x}^*)$，使得

$-\nabla f(\mathbf{x}^*) = \sum_{i \in I(\mathbf{x}^*)} \lambda_i \mathbf{a}_i$。

对于所有 $i \notin I(\mathbf{x}^*)$，定义 $\lambda_i = 0$，我们得到对于所有 $i = 1, 2, \ldots, m$，有 $\lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = 0$，并且

$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \mathbf{a}_i = 0$

如要求所示。$\square$

$^7$ 事实上，如果对于所有 $i \notin I(\mathbf{x}^*)$ 有 $\mathbf{a}_i^T \mathbf{y} \leq 0$，那么我们可以取 $\alpha = 1$。否则，记 $J = \{i \notin I(\mathbf{x}^*) : \mathbf{a}_i^T \mathbf{y} > 0\}$ 并取 $\alpha = \min_{i \in J} \frac{b_i - \mathbf{a}_i^T \mathbf{x}^*}{\mathbf{a}_i^T \mathbf{y}}$。

KKT条件是必要的最优性条件，但当目标函数为凸函数时，它们既是必要的也是充分的全局最优性条件。

##### 定理 10.6（凸线性约束问题的KKT条件；必要且充分的最优性条件）
考虑最小化问题

(P) $\min f(\mathbf{x})$ s.t. $\mathbf{a}_i^T \mathbf{x} \leq b_i, i = 1, 2, \ldots, m,$

其中 $f$ 是 $\mathbb{R}^n$ 上的凸连续可微函数，$\mathbf{a}_1, \mathbf{a}_2, \ldots, \mathbf{a}_m \in \mathbb{R}^n$，$b_1, b_2, \ldots, b_m \in \mathbb{R}$，并令 $\mathbf{x}^*$ 为 (P) 的一个可行解。那么 $\mathbf{x}^*$ 是 (P) 的最优解，当且仅当存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 使得

$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \mathbf{a}_i = 0$ (10.5)

且

$\lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = 0, \quad i = 1, 2, \ldots, m.$ (10.6)

**证明。** 如果 $\mathbf{x}^*$ 是 (P) 的最优解，那么根据定理 10.5，存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 使得 (10.5) 和 (10.6) 成立。为证明充分性，假设 $\mathbf{x}^*$ 是 (P) 的一个可行解，且满足 (10.5) 和 (10.6)。令 $\mathbf{x}$ 为 (P) 的任意可行解。定义函数

$h(\mathbf{x}) = f(\mathbf{x}) + \sum_{i=1}^m \lambda_i(\mathbf{a}_i^T \mathbf{x} - b_i)$。

那么由 (10.5) 可得 $\nabla h(\mathbf{x}^*) = 0$，并且由于 $h$ 是凸函数，根据命题 7.8 可知 $\mathbf{x}^*$ 是 $h$ 在 $\mathbb{R}^n$ 上的极小点，结合 (10.6) 意味着

$f(\mathbf{x}^*) = f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = h(\mathbf{x}^*) \leq h(\mathbf{x}) = f(\mathbf{x}) + \sum_{i=1}^m \lambda_i(\mathbf{a}_i^T \mathbf{x} - b_i) \leq f(\mathbf{x})$

其中最后一个不等式源于 $\lambda_i \geq 0$ 且对于 $i = 1, 2, \ldots, m$ 有 $\mathbf{a}_i^T \mathbf{x} - b_i \leq 0$。我们由此证明了 $\mathbf{x}^*$ 是 (P) 的全局最优解。$\square$

KKT条件中出现的标量 $\lambda_1, \ldots, \lambda_m$ 也称为拉格朗日乘子，每个乘子都与一个相应的约束相关联：$\lambda_i$ 是与第 $i$ 个约束 $\mathbf{a}_i^T \mathbf{x} \leq b_i$ 相关联的乘子。注意，与不等式约束相关联的乘子是非负的。条件 (10.6) 在文献中被称为互补松弛条件。我们也可以将定理 10.5 和 10.6 推广到同时存在线性等式约束的情况。主要区别在于，与等式约束相关联的乘子不受非负限制。包含等式约束的变体的证明基于一个简单的观察：一个线性等式约束 $\mathbf{a}^T \mathbf{x} = b$ 可以写成两个不等式约束，即 $\mathbf{a}^T \mathbf{x} \leq b$ 和 $-\mathbf{a}^T \mathbf{x} \leq -b$。

##### 定理 10.7（线性约束问题的KKT条件）
考虑最小化问题

(Q) $\min f(\mathbf{x})$ s.t. $\mathbf{a}_i^T \mathbf{x} \leq b_i, \quad i = 1, 2, \ldots, m,$ $\mathbf{c}_j^T \mathbf{x} = d_j, \quad j = 1, 2, \ldots, p,$

其中 $f$ 是 $\mathbb{R}^n$ 上的连续可微函数，$\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m, \mathbf{c}_1, \mathbf{c}_2, \dots, \mathbf{c}_p \in \mathbb{R}^n$，$b_1, b_2, \dots, b_m, d_1, d_2, \dots, d_p \in \mathbb{R}$。那么我们有以下结论：

(a) (KKT条件的必要性) 如果 $\mathbf{x}^*$ 是 (Q) 的一个局部极小点，那么存在 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 和 $\mu_1, \mu_2, \dots, \mu_p \in \mathbb{R}$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \mathbf{a}_i + \sum_{j=1}^p \mu_j \mathbf{c}_j = 0 \qquad (10.7)$$

且

$$\lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = 0, \quad i = 1, 2, \dots, m. \qquad (10.8)$$

(b) (凸情况下的充分性) 如果进一步假设 $f$ 在 $\mathbb{R}^n$ 上是凸函数，并且 $\mathbf{x}^*$ 是 (Q) 的一个可行解，对于该解存在 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 和 $\mu_1, \mu_2, \dots, \mu_p \in \mathbb{R}$ 使得 (10.7) 和 (10.8) 成立，那么 $\mathbf{x}^*$ 是 (Q) 的最优解。

**证明。** (a) 考虑等价问题

$$(Q') \quad \begin{aligned} \min \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & \mathbf{a}_i^T \mathbf{x} \le b_i, \quad i = 1, 2, \dots, m, \\ & \mathbf{c}_j^T \mathbf{x} \le d_j, \quad j = 1, 2, \dots, p, \\ & -\mathbf{c}_j^T \mathbf{x} \le -d_j, \quad j = 1, 2, \dots, p. \end{aligned}$$

由于 $\mathbf{x}^*$ 是 (Q) 的最优解，它也是 $(Q')$ 的最优解，因此，根据定理 10.5，存在乘子 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 和 $\mu_1^+, \mu_1^-, \mu_2^+, \mu_2^-, \dots, \mu_p^+, \mu_p^- \ge 0$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \mathbf{a}_i + \sum_{j=1}^p \mu_j^+ \mathbf{c}_j - \sum_{j=1}^p \mu_j^- \mathbf{c}_j = 0 \qquad (10.9)$$

且

$$\lambda_i(\mathbf{a}_i^T \mathbf{x}^* - b_i) = 0, \quad i = 1, 2, \dots, m, \qquad (10.10)$$
$$\mu_j^+(\mathbf{c}_j^T \mathbf{x}^* - d_j) = 0, \quad j = 1, 2, \dots, p, \qquad (10.11)$$
$$\mu_j^-(-\mathbf{c}_j^T \mathbf{x}^* + d_j) = 0, \quad j = 1, 2, \dots, p. \qquad (10.12)$$

因此，我们得到 (10.7) 和 (10.8) 成立，其中 $\mu_j = \mu_j^+ - \mu_j^-, j = 1, 2, \dots, p$。

(b) 为证明第二部分，假设 $\mathbf{x}^*$ 满足 (10.7) 和 (10.8)。那么它也满足 (10.9)、(10.10)、(10.11) 和 (10.12)，其中

$$\mu_j^+ = [\mu_j]_+ = \max\{\mu_j, 0\}, \mu_j^- = [\mu_j]_- = -\min\{\mu_j, 0\},$$

根据定理 10.6，这意味着 $\mathbf{x}^*$ 是 $(Q')$ 的最优解，因此也是 (Q) 的最优解。$\square$

我们注意到，如果存在乘子使得 (10.7) 和 (10.8) 成立，则可行点 $\mathbf{x}^*$ 被称为 *KKT点*。

KKT条件的一种非常流行的表示方式是通过拉格朗日函数，我们将在一般非线性规划问题的背景下介绍：

$$\begin{aligned} \min \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \\ & h_j(\mathbf{x}) = 0, \quad j = 1, 2, \ldots, p. \end{aligned}$$

这里 $f, g_1, g_2, \ldots, g_m, h_1, h_2, \ldots, h_p$ 都是 $\mathbb{R}^n$ 上的连续可微函数。相关的拉格朗日函数形式为

$$L(\mathbf{x}, \lambda, \mu) = f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j h_j(\mathbf{x}).$$

在问题 (Q) 的线性约束情况下，条件 (10.7) 等同于

$$\nabla_{\mathbf{x}} L(\mathbf{x}, \lambda, \mu) = \nabla f(\mathbf{x}) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}) = 0.$$

回到问题 (Q)，如果我们进一步定义矩阵 $\mathbf{A}$ 和 $\mathbf{C}$ 以及向量 $\mathbf{b}$ 和 $\mathbf{d}$ 为

$$\mathbf{A} = \begin{pmatrix} \mathbf{a}_1^T \\ \mathbf{a}_2^T \\ \vdots \\ \mathbf{a}_m^T \end{pmatrix}, \quad \mathbf{C} = \begin{pmatrix} \mathbf{c}_1^T \\ \mathbf{c}_2^T \\ \vdots \\ \mathbf{c}_p^T \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{pmatrix}, \quad \mathbf{d} = \begin{pmatrix} d_1 \\ d_2 \\ \vdots \\ d_p \end{pmatrix},$$

那么问题 (Q) 的约束可以写成

$$\mathbf{A}\mathbf{x} \leq \mathbf{b}, \quad \mathbf{C}\mathbf{x} = \mathbf{d}.$$

拉格朗日函数也可以写成

$$L(\mathbf{x}, \lambda, \mu) = f(\mathbf{x}) + \lambda^T(\mathbf{A}\mathbf{x} - \mathbf{b}) + \mu^T(\mathbf{C}\mathbf{x} - \mathbf{d}),$$

条件 (10.7) 的形式为

$$\nabla_{\mathbf{x}} L(\mathbf{x}, \lambda, \mu) = \nabla f(\mathbf{x}) + \mathbf{A}^T \lambda + \mathbf{C}^T \mu = 0.$$

**例 10.8.** 考虑问题

$$\begin{aligned} \min \quad & \frac{1}{2}(x_1^2 + x_2^2 + x_3^2) \\ \text{s.t.} \quad & x_1 + x_2 + x_3 = 3. \end{aligned}$$

由于该问题是凸问题，KKT条件是必要且充分的。该问题的拉格朗日函数为

$$L(x_1, x_2, x_3, \mu) = \frac{1}{2}(x_1^2 + x_2^2 + x_3^2) + \mu(x_1 + x_2 + x_3 - 3).$$

KKT条件为（我们也将在KKT系统中包含可行性条件）

$$\begin{aligned} \frac{\partial L}{\partial x_1} &= x_1 + \mu = 0, \\ \frac{\partial L}{\partial x_2} &= x_2 + \mu = 0, \\ \frac{\partial L}{\partial x_3} &= x_3 + \mu = 0, \\ x_1 + x_2 + x_3 &= 3. \end{aligned}$$

由前三个等式可得 $x_1 = x_2 = x_3 = -\mu$。将其代入最后一个方程，得到 $\mu = -1$，因此 KKT 系统的唯一解为 $x_1 = x_2 = x_3 = 1, \mu = -1$。于是，该问题的唯一最优解为 $(x_1, x_2, x_3) = (1, 1, 1)$。■

**例 10.9.** 考虑问题

$$\begin{aligned} \min \quad & x_1^2 + 2x_2^2 + 4x_1x_2 \\ \text{s.t.} \quad & x_1 + x_2 = 1, \\ & x_1, x_2 \ge 0. \end{aligned}$$

该问题是非凸的，因为与二次目标函数相关的矩阵 $\mathbf{A} = \begin{pmatrix} 1 & 2 \\ 2 & 2 \end{pmatrix}$ 是不定的。然而，KKT 条件仍然是最优性的必要条件。该问题的拉格朗日函数为

$L(x_1, x_2, \mu, \lambda_1, \lambda_2) = x_1^2 + 2x_2^2 + 4x_1x_2 + \mu(x_1 + x_2 - 1) - \lambda_1x_1 - \lambda_2x_2, \quad \lambda_1, \lambda_2 \in \mathbb{R}_+, \mu \in \mathbb{R}$。

KKT 条件为

$$\begin{aligned} \frac{\partial L}{\partial x_1} &= 2x_1 + 4x_2 + \mu - \lambda_1 = 0, \\ \frac{\partial L}{\partial x_2} &= 4x_2 + 4x_1 + \mu - \lambda_2 = 0, \\ \lambda_1 x_1 &= 0, \\ \lambda_2 x_2 &= 0, \\ x_1 + x_2 &= 1, \\ x_1, x_2 &\ge 0, \\ \lambda_1, \lambda_2 &\ge 0. \end{aligned}$$

我们将分析分为四种情况。

-   $\lambda_1 = \lambda_2 = 0$。在此情况下，我们得到三个方程
    $$\begin{aligned} 2x_1 + 4x_2 + \mu &= 0, \\ 4x_2 + 4x_1 + \mu &= 0, \\ x_1 + x_2 &= 1, \end{aligned}$$
    其解为 $x_1 = 0, x_2 = 1, \mu = -4$。因此我们得到 $(x_1, x_2) = (0, 1)$ 是一个 KKT 点。

-   $\lambda_1, \lambda_2 > 0$。在此情况下，由互补松弛条件可得 $x_1 = x_2 = 0$，这与约束 $x_1 + x_2 = 1$ 矛盾。

-   $\lambda_1 > 0, \lambda_2 = 0$。在此情况下，由互补松弛条件有 $x_1 = 0$，从而 $x_2 = 1$，这已被证明是一个 KKT 点（注意相应的拉格朗日乘子为 $\lambda_1 = \lambda_2 = 0$，因此该点实际上属于第一种情况）。

-   $\lambda_1 = 0, \lambda_2 > 0$。此时 $x_2 = 0$ 且 $x_1 = 1$。KKT 系统中的前两个方程简化为
    $$\begin{aligned} 2 + \mu &= 0, \\ 4 + \mu - \lambda_2 &= 0. \end{aligned}$$
    该系统的解为 $\mu = -2, \lambda_2 = 2$。因此我们得到 $(1, 0)$ 也是一个 KKT 点。

总结一下，有两个 KKT 点：(0,1) 和 (1,0)。由于该问题是在一个紧集上最小化一个连续函数，根据魏尔斯特拉斯定理（定理 2.30），它存在一个全局最优解。KKT 条件是最优性的必要条件，因此最优解要么是 (0,1)，要么是 (1,0)。由于各自的目标函数值分别为 2 和 1，因此 (1,0) 是该问题的全局最优解。■

**例 10.10（到仿射空间的正交投影）。** 设 C 为仿射空间

$$C = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{Ax} = \mathbf{b}\},$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}$ 且 $\mathbf{b} \in \mathbb{R}^m$。我们假设 $\mathbf{A}$ 的行是线性无关的。给定 $\mathbf{y} \in \mathbb{R}^n$，与寻找 $P_C(\mathbf{y})$ 问题相关的优化问题是

$$\begin{aligned} \min \quad & \|\mathbf{x} - \mathbf{y}\|^2 \\ \text{s.t.} \quad & \mathbf{Ax} = \mathbf{b}. \end{aligned}$$

这是一个线性约束的凸优化问题，因此 KKT 条件是必要且充分的。拉格朗日函数为

$$L(\mathbf{x}, \lambda) = \|\mathbf{x} - \mathbf{y}\|^2 + 2\lambda^T(\mathbf{Ax} - \mathbf{b}) = \|\mathbf{x}\|^2 - 2(\mathbf{y} - \mathbf{A}^T\lambda)^T\mathbf{x} - 2\lambda^T\mathbf{b} + \|\mathbf{y}\|^2, \quad \lambda \in \mathbb{R}^m.$$

因此，KKT 条件为

$$\begin{aligned} \nabla_{\mathbf{x}} L(\mathbf{x}, \lambda) &= 2\mathbf{x} - 2(\mathbf{y} - \mathbf{A}^T\lambda) = 0, \\ \mathbf{Ax} &= \mathbf{b}. \end{aligned}$$

第一个方程可以写成

$$\mathbf{x} = \mathbf{y} - \mathbf{A}^T\lambda. \tag{10.13}$$

将 $\mathbf{x}$ 的这个表达式代入第二个方程，得到方程

$$\mathbf{A}(\mathbf{y} - \mathbf{A}^T\lambda) = \mathbf{b},$$

这等同于

$$\mathbf{AA}^T\lambda = \mathbf{Ay} - \mathbf{b}.$$

因此，

$$\lambda = (\mathbf{AA}^T)^{-1}(\mathbf{Ay} - \mathbf{b}),$$

这里我们使用了 $\mathbf{AA}^T$ 是非奇异的这一事实，因为 $\mathbf{A}$ 的行是线性无关的。将上述 $\lambda$ 的表达式代入 (10.13)，我们得到

$$P_C(\mathbf{y}) = \mathbf{y} - \mathbf{A}^T(\mathbf{AA}^T)^{-1}(\mathbf{Ay} - \mathbf{b}).$$

注意，到仿射空间的投影本身就是一个仿射变换。■

在最后一个例子中，我们将拉格朗日函数中的拉格朗日乘子乘以了 2。这样做是为了简化计算，并且总是允许将拉格朗日乘子乘以一个正常数。

## 10.2. KKT 条件

**例 10.11（到超平面的正交投影）。** 考虑超平面

$H = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} = b\}$,

其中 $0 \neq \mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。由于超平面是仿射空间的一个特例，我们可以使用上一个例子中得到的公式来推导到 $H$ 的投影的显式表达式：

$P_H(\mathbf{y}) = \mathbf{y} - \mathbf{a}(\mathbf{a}^T \mathbf{a})^{-1}(\mathbf{a}^T \mathbf{y} - b) = \mathbf{y} - \frac{\mathbf{a}^T \mathbf{y} - b}{\|\mathbf{a}\|^2} \mathbf{a}$。

作为上一个例子的推论，我们可以写出一个结果，提供点到超平面距离的显式表达式。（该结果已在引理 8.6 中陈述，但未给出证明。）

**引理 10.12（点到超平面的距离）。** 设 $H = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} = b\}$，其中 $0 \neq \mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。则

$d(\mathbf{y}, H) = \frac{|\mathbf{a}^T \mathbf{y} - b|}{\|\mathbf{a}\|}$。

**证明。**

$d(\mathbf{y}, H) = \|\mathbf{y} - P_H(\mathbf{y})\| = \left\|\mathbf{y} - \left(\mathbf{y} - \frac{\mathbf{a}^T \mathbf{y} - b}{\|\mathbf{a}\|^2} \mathbf{a}\right)\right\| = \frac{|\mathbf{a}^T \mathbf{y} - b|}{\|\mathbf{a}\|}$。

**例 10.13（到半空间的正交投影）。** 设

$H^- = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}^T \mathbf{x} \leq b\}$,

其中 $0 \neq \mathbf{a} \in \mathbb{R}^n$ 且 $b \in \mathbb{R}$。相应的优化问题是

$\min_{\mathbf{x}} \|\mathbf{x} - \mathbf{y}\|^2$

s.t. $\mathbf{a}^T \mathbf{x} \leq b$。

该问题的拉格朗日函数为

$L(\mathbf{x}, \lambda) = \|\mathbf{x} - \mathbf{y}\|^2 + 2\lambda(\mathbf{a}^T \mathbf{x} - b)$, $\lambda \geq 0$,

KKT 条件为

$2(\mathbf{x} - \mathbf{y}) + 2\lambda \mathbf{a} = 0$,

$\lambda(\mathbf{a}^T \mathbf{x} - b) = 0$,

$\mathbf{a}^T \mathbf{x} \leq b$,

$\lambda \geq 0$。

如果 $\lambda = 0$，则 $\mathbf{x} = \mathbf{y}$，并且当 $\mathbf{a}^T \mathbf{y} \leq b$ 时 KKT 条件得到满足。也就是说，当 $\mathbf{a}^T \mathbf{y} \leq b$ 时，最优解为 $\mathbf{x} = \mathbf{y}$，这并不奇怪，因为对于任何凸集 $C$，只要 $\mathbf{y} \in C$，就有 $P_C(\mathbf{y}) = \mathbf{y}$。现在假设 $\lambda > 0$；那么由互补松弛条件可知

$\mathbf{a}^T \mathbf{x} = b$。

因此 $\lambda = \frac{\mathbf{a}^T\mathbf{y}-b}{\|\mathbf{a}\|^2}$。当 $\mathbf{a}^T\mathbf{y} > b$ 时，乘子 $\lambda$ 确实为正。因此我们得到，当 $\mathbf{a}^T\mathbf{y} > b$ 时，最优解为

$$\mathbf{x} = \mathbf{y} - \frac{\mathbf{a}^T\mathbf{y}-b}{\|\mathbf{a}\|^2}\mathbf{a}.$$

总结一下，

$$P_H(\mathbf{y}) = \begin{cases} \mathbf{y}, & \mathbf{a}^T\mathbf{y} \leq b, \\ \mathbf{y} - \frac{\mathbf{a}^T\mathbf{y}-b}{\|\mathbf{a}\|^2}\mathbf{a}, & \mathbf{a}^T\mathbf{y} > b. \end{cases}$$

上述表达式也可以紧凑地写成

$$P_H(\mathbf{y}) = \mathbf{y} - \frac{[\mathbf{a}^T\mathbf{y}-b]_+}{\|\mathbf{a}\|^2}\mathbf{a}.$$

到超平面的正交投影的示意图可在图 10.2 中找到。

![](img/1c0463bdf4b5518c41bce363910ad9b5_254_0.png)

**例 10.14.** 考虑优化问题

$$\min\{\mathbf{x}^T\mathbf{Q}\mathbf{x} + 2\mathbf{c}^T\mathbf{x} : \mathbf{A}\mathbf{x} = \mathbf{b}\},$$

其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是一个正定矩阵，$\mathbf{c} \in \mathbb{R}^n$，$\mathbf{b} \in \mathbb{R}^m$，且 $\mathbf{A}$ 是一个行线性无关的 $m \times n$ 矩阵。该问题的拉格朗日函数为

$$L(\mathbf{x}, \lambda) = \mathbf{x}^T\mathbf{Q}\mathbf{x} + 2\mathbf{c}^T\mathbf{x} + 2\lambda^T(\mathbf{A}\mathbf{x}-\mathbf{b}),$$

KKT 条件为

$$\nabla_{\mathbf{x}}L(\mathbf{x}, \lambda) = 2[\mathbf{Q}\mathbf{x} + \mathbf{c} + \mathbf{A}^T\lambda] = 0,$$

$$\mathbf{A}\mathbf{x} = \mathbf{b}.$$

第一个方程意味着

$$\mathbf{x} = -\mathbf{Q}^{-1}(\mathbf{c} + \mathbf{A}^T\lambda). \tag{10.15}$$

将 $\mathbf{x}$ 的这个表达式代入可行性约束，我们得到

$$-\mathbf{A}\mathbf{Q}^{-1}(\mathbf{c} + \mathbf{A}^T\lambda) = \mathbf{b},$$

#### 10.3 正交回归

引理10.12中给出的点到超平面距离公式有一个有趣的应用，即正交回归问题，我们现在来回顾一下。考虑$\mathbb{R}^n$中的点$\mathbf{a}_1, \dots, \mathbf{a}_m$。对于给定的$0 \neq \mathbf{x} \in \mathbb{R}^n$和$y \in \mathbb{R}$，我们定义超平面

$H_{\mathbf{x},y} := \{\mathbf{a} \in \mathbb{R}^n : \mathbf{x}^T\mathbf{a} = y\}$。

在正交回归问题中，我们寻求找到一个非零向量$\mathbf{x} \in \mathbb{R}^n$和$y \in \mathbb{R}$，使得点$\mathbf{a}_1, \dots, \mathbf{a}_m$到$H_{\mathbf{x},y}$的欧几里得距离平方和最小；即，该问题由下式给出

$\min_{\mathbf{x},y} \left\{ \sum_{i=1}^m d(\mathbf{a}_i, H_{\mathbf{x},y})^2 : 0 \neq \mathbf{x} \in \mathbb{R}^n, y \in \mathbb{R} \right\}$。

正交回归问题的解如图10.3所示。

![](img/1c0463bdf4b5518c41bce363910ad9b5_255_0.png)

正交回归问题的最优解在下一个结果中描述，其证明强烈依赖于点到超平面的距离公式。

**命题10.15。** 设$\mathbf{a}_1, \dots, \mathbf{a}_m \in \mathbb{R}^n$，并令$\mathbf{A}$为由下式给出的矩阵

$\mathbf{A} = \begin{pmatrix} \mathbf{a}_1^T \\ \mathbf{a}_2^T \\ \vdots \\ \mathbf{a}_m^T \end{pmatrix}$。

那么问题(10.17)的一个最优解由$\mathbf{x}$给出，它是矩阵$\mathbf{A}^T(\mathbf{I}_m - \frac{1}{m}\mathbf{e}\mathbf{e}^T)\mathbf{A}$对应于最小特征值的特征向量，且$y = \frac{1}{m}\sum_{i=1}^m \mathbf{a}_i^T\mathbf{x}$。这里$\mathbf{e}$是长度为$m$的全1向量。问题(10.17)的最优函数值为$\lambda_{\min}[\mathbf{A}^T(\mathbf{I}_m - \frac{1}{m}\mathbf{e}\mathbf{e}^T)\mathbf{A}]$。

证明。根据引理10.12，点$\mathbf{a}_i$到$H_{\mathbf{x},y}$的欧几里得距离平方由下式给出

$$d(\mathbf{a}_i, H_{\mathbf{x},y})^2 = \frac{(\mathbf{a}_i^T \mathbf{x} - y)^2}{\|\mathbf{x}\|^2}, \quad i = 1, \dots, m.$$

由此可知，(10.17)等同于

$$\min_{\mathbf{x}, y} \left\{ \sum_{i=1}^m \frac{(\mathbf{a}_i^T \mathbf{x} - y)^2}{\|\mathbf{x}\|^2} : 0 \neq \mathbf{x} \in \mathbb{R}^n, y \in \mathbb{R} \right\}. \tag{10.18}$$

固定$\mathbf{x}$并首先对$y$最小化，我们得到最优的$y$由下式给出

$$y = \frac{1}{m} \sum_{i=1}^m \mathbf{a}_i^T \mathbf{x} = \frac{1}{m} \mathbf{e}^T \mathbf{A} \mathbf{x}.$$

使用上述$y$的表达式，我们得到

$$\begin{aligned} \sum_{i=1}^m (\mathbf{a}_i^T \mathbf{x} - y)^2 &= \sum_{i=1}^m \left( \mathbf{a}_i^T \mathbf{x} - \frac{1}{m} \mathbf{e}^T \mathbf{A} \mathbf{x} \right)^2 \\ &= \sum_{i=1}^m (\mathbf{a}_i^T \mathbf{x})^2 - \frac{2}{m} \sum_{i=1}^m (\mathbf{e}^T \mathbf{A} \mathbf{x})(\mathbf{a}_i^T \mathbf{x}) + \frac{1}{m} (\mathbf{e}^T \mathbf{A} \mathbf{x})^2 \\ &= \sum_{i=1}^m (\mathbf{a}_i^T \mathbf{x})^2 - \frac{1}{m} (\mathbf{e}^T \mathbf{A} \mathbf{x})^2 = \|\mathbf{A} \mathbf{x}\|^2 - \frac{1}{m} (\mathbf{e}^T \mathbf{A} \mathbf{x})^2 \\ &= \mathbf{x}^T \mathbf{A}^T \left( \mathbf{I}_m - \frac{1}{m} \mathbf{e} \mathbf{e}^T \right) \mathbf{A} \mathbf{x}. \end{aligned}$$

因此，我们得到了(10.17)的如下重新表述，即一个最小化瑞利商的问题：

$$\min_{\mathbf{x}} \left\{ \frac{\mathbf{x}^T [\mathbf{A}^T (\mathbf{I}_m - \frac{1}{m} \mathbf{e} \mathbf{e}^T) \mathbf{A}] \mathbf{x}}{\|\mathbf{x}\|^2} : \mathbf{x} \neq 0 \right\}.$$

因此，根据引理1.12，该问题的一个最优解是矩阵$\mathbf{A}^T (\mathbf{I}_m - \frac{1}{m} \mathbf{e} \mathbf{e}^T) \mathbf{A}$对应于最小特征值的特征向量；最优函数值是最小特征值$\lambda_{\min}[\mathbf{A}^T (\mathbf{I}_m - \frac{1}{m} \mathbf{e} \mathbf{e}^T) \mathbf{A}]$。$\square$

### 习题

10.1. ($\bullet$) 证明以下集合的对偶锥

$$M = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A} \mathbf{x} \geq 0\} \quad (\mathbf{A} \in \mathbb{R}^{m \times n})$$

是

$$M^* = \{\mathbf{A}^T \mathbf{v} : \mathbf{v} \in \mathbb{R}^m_+\}.$$

10.2. (非齐次Farkas引理) 设$\mathbf{A} \in \mathbb{R}^{m \times n}$，$\mathbf{c} \in \mathbb{R}^n$，$\mathbf{b} \in \mathbb{R}^m$，且$d \in \mathbb{R}$。假设存在$\mathbf{y} \geq 0$使得$\mathbf{A}^T \mathbf{y} = \mathbf{c}$。证明以下两个系统中恰好有一个是可行的：
A. $\mathbf{A} \mathbf{x} \leq \mathbf{b}, \mathbf{c}^T \mathbf{x} > d$。
B. $\mathbf{A}^T \mathbf{y} = \mathbf{c}, \mathbf{b}^T \mathbf{y} \leq d, \mathbf{y} \geq 0$。

10.3. 设$\mathbf{A} \in \mathbb{R}^{m \times n}$且$\mathbf{c} \in \mathbb{R}^n$。证明以下两个系统中恰好有一个是可行的：
A. $\mathbf{A} \mathbf{x} \geq 0, \mathbf{x} \geq 0, \mathbf{c}^T \mathbf{x} > 0$。
B. $\mathbf{A}^T \mathbf{y} \geq \mathbf{c}, \mathbf{y} \leq 0$。

10.4. (•) 证明Motzkin择一定理：系统
(I) $\begin{aligned} \mathbf{A} \mathbf{d} &< 0, \\ \mathbf{B} \mathbf{d} &\leq 0 \end{aligned}$
有解当且仅当系统
(II) $\begin{aligned} \mathbf{A}^T \mathbf{u} + \mathbf{B}^T \mathbf{y} &= 0, \\ \mathbf{u}, \mathbf{y} &\geq 0, \quad \mathbf{u} \neq 0, \end{aligned}$
无解（这里$\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{B} \in \mathbb{R}^{k \times n}$）。

10.5. 证明以下Gordan择一定理的非齐次版本：给定$\mathbf{A} \in \mathbb{R}^{m \times n}$，以下两个系统中恰好有一个是可行的：
A. $\mathbf{A} \mathbf{z} < \mathbf{b}$。
B. $\mathbf{A}^T \mathbf{y} = 0, \mathbf{b}^T \mathbf{y} \leq 0, \mathbf{y} \geq 0, \mathbf{y} \neq 0$。

10.6. 设$\mathbf{A} \in \mathbb{R}^{m \times n}$。证明以下两个命题等价。
A. 系统$\mathbf{A} \mathbf{x} = 0, \mathbf{x} > 0$无解。
B. 存在一个向量$\mathbf{y} \in \mathbb{R}^n$使得$\mathbf{A}^T \mathbf{y} \leq 0$且$\mathbf{A}^T \mathbf{y}$不是零向量。

10.7. 设$\mathbf{A} \in \mathbb{R}^{m \times n}$且$\mathbf{b} \in \mathbb{R}^m$。证明以下两个系统中恰好有一个是可行的：
A. $\mathbf{A} \mathbf{x} = \mathbf{b}$。
B. $\mathbf{A}^T \mathbf{y} = 0, \mathbf{b}^T \mathbf{y} = 1$。

10.8. 考虑最大化问题
$\begin{aligned} \max \quad & x_1^2 + 2x_1x_2 + 2x_2^2 - 3x_1 + x_2 \\ \text{s.t.} \quad & x_1 + x_2 = 1, \\ & x_1, x_2 \geq 0. \end{aligned}$
(i) 该问题是凸问题吗？
(ii) (o) 找出该问题的所有KKT点。
(iii) (o) 找出该问题的最优解。

10.9. (•) 考虑问题
$\begin{aligned} \min \quad & -x_1x_2x_3 \\ \text{s.t.} \quad & x_1 + 3x_2 + 6x_3 \leq 48, \\ & x_1, x_2, x_3 \geq 0. \end{aligned}$
(i) 写出该问题的KKT条件。
(ii) 找出该问题的最优解。

10.10. 考虑问题
$$\begin{aligned}
\min \quad & x_1^2 + 2x_2^2 + x_1 \\
\text{s.t.} \quad & x_1 + x_2 \leq a,
\end{aligned}$$
其中$a \in \mathbb{R}$是一个参数。

(i) 证明对于任意$a \in \mathbb{R}$，该问题有唯一最优解（无需实际求解）。
(ii) (o) 求解该问题（解将以参数$a$表示）。
(iii) 设$f(a)$为参数$a$对应问题的最优值。写出$f$的显式表达式并证明它是凸函数。

10.11. (o) 考虑问题
$$\begin{aligned}
\min \quad & x_1^2 + x_2^2 + x_3^2 + x_1x_2 + x_2x_3 - 2x_1 - 4x_2 - 6x_3 \\
\text{s.t.} \quad & x_1 + x_2 + x_3 \leq 1.
\end{aligned}$$

(i) 该问题是凸问题吗？
(ii) 找出该问题的所有KKT点。
(iii) 找出该问题的最优解。

10.12. 考虑问题
$$\begin{aligned}
\min \quad & x_1^2 + x_2^2 + x_3^2 \\
\text{s.t.} \quad & x_1 + 2x_2 + 3x_3 \geq 4, \\
& x_3 \leq 1.
\end{aligned}$$

(i) 写出KKT条件。
(ii) 无需求解KKT系统，证明该问题有唯一最优解且该解满足KKT条件。
(iii) (o) 使用KKT系统找出该问题的最优解。

10.13. (o) 使用KKT条件求解问题
$$\begin{aligned}
\min \quad & x_1^2 + x_2^2 \\
\text{s.t.} \quad & -2x_1 - x_2 + 10 \leq 0, \\
& x_2 \geq 0.
\end{aligned}$$

10.14. ($\bullet$) 考虑问题
$$\min_{x_1, x_2} \{x_1^2 + ax_2^2 + x_1x_2 + x_1 : x_1 + x_2 \leq 1\},$$
其中$a \in \mathbb{R}$是一个给定参数。

(a) 对于哪些$a$值，KKT条件是充分的？
(b) 写出该问题的KKT条件。
(c) 对于每个$a$值，找出该问题的最优解（如果存在）。

#### 10.15. (o) 考虑问题
$$\min_{\mathbf{x} \in \mathbb{R}^n} \{\|\mathbf{x}\|^2 - \mathbf{c}^T \mathbf{x} : \mathbf{d}^T \mathbf{x} \leq 0\},$$
其中 $\mathbf{c}, \mathbf{d} \in \mathbb{R}^n$ 且 $\mathbf{d} \neq 0$。求该问题的最优解。

#### 10.16. 考虑问题
$$\begin{aligned} \min_{\mathbf{x}} \quad & \frac{1}{2} \mathbf{x}^T \mathbf{Q} \mathbf{x} + \mathbf{d}^T \mathbf{x} \\ \text{s.t.} \quad & \mathbf{a}_1^T \mathbf{x} \leq b_1, \\ & \mathbf{a}_2^T \mathbf{x} = b_2, \end{aligned}$$
其中 $\mathbf{Q} \in \mathbb{R}^{n \times n} (n \geq 3)$ 是正定矩阵，$\mathbf{d}, \mathbf{a}_1, \mathbf{a}_2 \in \mathbb{R}^n$，且 $b_1, b_2 \in \mathbb{R}$。假设 $\mathbf{a}_1^T \mathbf{Q}^{-1} \mathbf{a}_1 = \mathbf{a}_2^T \mathbf{Q}^{-1} \mathbf{a}_2 = 2, \mathbf{a}_2^T \mathbf{Q}^{-1} \mathbf{a}_1 = 0, \mathbf{a}_1 \neq 0, \mathbf{a}_2 \neq 0$。
(a) 对于问题 (Q)，KKT 条件是否是必要且充分的？请解释你的答案。
(b) 证明该问题是可行的。
(c) 显式地写出 KKT 条件。
(d) (o) 求该问题的最优解。

## 10.17. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，$\mathbf{A} \in \mathbb{R}^{m \times n}$ 是行满秩矩阵。考虑由下式定义的函数 $h : \mathbb{R}^m \to \mathbb{R}$：
$$h(\mathbf{y}) = \min_{\mathbf{x}} \{f(\mathbf{x}) : \mathbf{A} \mathbf{x} = \mathbf{y}\}.$$
假设对于任意 $\mathbf{y} \in \mathbb{R}^m$，上述问题都存在一个极小值点。
(a) 证明 $h$ 是一个凸函数。
(b) (o) 假设对于某个 $\mathbf{b} \in \mathbb{R}^n$，有 $f(\mathbf{x}) = \|\mathbf{x} - \mathbf{b}\|_2^2$。给出 $h$ 的显式表达式。
(c) (o) 在 (b) 的设定下，求问题
$$\min_{\mathbf{y} \in \mathbb{R}^m} h(\mathbf{y})$$
的全局极小值点。

#### 10.18. (•) 考虑问题
$$\text{(P)} \quad \min \{f(\mathbf{x}) : \mathbf{A} \mathbf{x} = \mathbf{b}\},$$
其中 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m$，且 $f$ 在 $\mathbb{R}^m$ 上是凸函数且连续可微。证明 $\mathbf{x}^*$ 是 (P) 的最优解当且仅当 $\nabla f(\mathbf{x}^*) \perp \text{Null}(\mathbf{A})$。

#### 10.19. 考虑优化问题
$$\text{(P)} \quad \min \left\{ \sum_{j=1}^n f_j(x_j) : \sum_{j=1}^n x_j = 1, x_j \geq 0, j = 1, 2, \ldots, n \right\},$$
其中 $f_1, f_2, \ldots, f_n : \mathbb{R} \to \mathbb{R}$ 在 $\mathbb{R}$ 上连续可微。证明如果 $\mathbf{x}^*$ 是 (P) 的最优解，则存在 $\mu \in \mathbb{R}$ 使得
$$f_j'(x_j^*) \begin{cases} = \mu & \text{若 } x_j^* > 0, \\ \geq \mu & \text{若 } x_j^* = 0. \end{cases}$$

### 部分问题的完整解答与最终答案

#### 10.1. $M$ 的对偶锥由下式给出

$$M^* = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{y}^T \mathbf{x} \geq 0 \text{ 对所有 } \mathbf{x} \in M\},$$

这意味着 $\mathbf{y} \in M^*$ 当且仅当

$$\mathbf{y}^T \mathbf{x} \geq 0 \text{ 对任何满足 } \mathbf{A}\mathbf{x} \geq 0 \text{ 的 } \mathbf{x},$$

即当且仅当以下蕴含关系成立：

$$-\mathbf{A}\mathbf{x} \leq 0 \Rightarrow (-\mathbf{y})^T \mathbf{x} \leq 0.$$

根据 Farkas 引理，该蕴含关系成立当且仅当存在 $\mathbf{v} \in \mathbb{R}^m_+$ 使得 $-\mathbf{A}^T \mathbf{v} = -\mathbf{y}$。因此我们得出表示 $M^* = \{\mathbf{A}^T \mathbf{v} : \mathbf{v} \in \mathbb{R}^m_+\}$ 的有效性。

## 10.4. 假设系统 (I) 有解；我们将证明系统 (II) 不可行。反设 (II) 是可行的，即存在 $\mathbf{u}, \mathbf{y} \geq 0, \mathbf{u} \neq 0$ 满足 $\mathbf{A}^T \mathbf{u} + \mathbf{B}^T \mathbf{y} = 0$。在系统 (I) 中，我们将不等式 $\mathbf{A}\mathbf{d} < 0$ 左乘 $\mathbf{u}^T$，将不等式 $\mathbf{B}\mathbf{d} \leq 0$ 左乘 $\mathbf{y}^T$，最后将两个不等式相加得到不等式

$$(\mathbf{A}^T \mathbf{u} + \mathbf{B}^T \mathbf{y})^T \mathbf{d} < 0,$$

这与假设 $\mathbf{A}^T \mathbf{u} + \mathbf{B}^T \mathbf{y} = 0$ 矛盾。现在假设系统 (I) 无解。注意系统 (I) 等价于（$s$ 是标量）

$$\mathbf{A}\mathbf{d} + s\mathbf{e} \leq 0,$$
$$\mathbf{B}\mathbf{d} \leq 0,$$
$$s > 0.$$

上述系统可以改写为

$$\tilde{\mathbf{A}} \begin{pmatrix} \mathbf{d} \\ s \end{pmatrix} \leq 0, \quad \mathbf{c}^T \begin{pmatrix} \mathbf{d} \\ s \end{pmatrix} > 0,$$

其中 $\tilde{\mathbf{A}} = \begin{pmatrix} \mathbf{A} & \mathbf{e} \\ \mathbf{B} & 0 \end{pmatrix}$ 且 $\mathbf{c} = \mathbf{e}_{n+1}$。因此 (I) 的不可行性等价于系统

$$\tilde{\mathbf{A}}\mathbf{w} \leq 0, \quad \mathbf{c}^T \mathbf{w} > 0, \quad \mathbf{w} \in \mathbb{R}^{n+1}$$

的不可行性。根据 Farkas 引理，存在 $\mathbf{z} \in \mathbb{R}^{m+k}_+$ 使得 $\tilde{\mathbf{A}}^T \mathbf{z} = \mathbf{c}$，如果我们记 $\mathbf{z} = \begin{pmatrix} \mathbf{u} \\ \mathbf{y} \end{pmatrix}, \mathbf{u} \in \mathbb{R}^m, \mathbf{y} \in \mathbb{R}^k$，那么我们得出

$$\begin{pmatrix} \mathbf{A}^T & \mathbf{B}^T \\ \mathbf{e}^T & 0 \end{pmatrix} \begin{pmatrix} \mathbf{u} \\ \mathbf{y} \end{pmatrix} = \mathbf{c}.$$

因此我们证明了存在 $\mathbf{u} \in \mathbb{R}^m_+, \mathbf{y} \in \mathbb{R}^k_+$ 使得

$$\mathbf{A}^T \mathbf{u} + \mathbf{B}^T \mathbf{y} = 0, \mathbf{e}^T \mathbf{u} = 1.$$

由于 $\mathbf{e}^T \mathbf{u} = 1$，特别地可得 $\mathbf{u} \neq 0$，从而建立了系统 (II) 的可行性。

#### 10.8. (ii) (0, 1)，唯一的 KKT 点。(iii) (0, 1)，全局极小值点。

#### 10.9. (i) 该问题的拉格朗日函数为

$L(x_1, x_2, x_3, \lambda, \mu_1, \mu_2, \mu_3) = -x_1x_2x_3 + \lambda(x_1 + 3x_2 + 6x_3 - 48) - \mu_1x_1 - \mu_2x_2 - \mu_3x_3,$

因此 KKT 系统为

$-x_2x_3 + \lambda - \mu_1 = 0,$
$-x_1x_3 + 3\lambda - \mu_2 = 0,$
$-x_1x_2 + 6\lambda - \mu_3 = 0,$
$\lambda, \mu_1, \mu_2, \mu_3 \ge 0,$
$x_1 + 3x_2 + 6x_3 \le 48,$
$x_1, x_2, x_3 \ge 0,$
$\lambda(x_1 + 3x_2 + 6x_3 - 48) = 0,$
$\mu_1x_1 = \mu_2x_2 = \mu_3x_3 = 0.$

(ii) 将第一个 KKT 方程乘以 $x_1$，第二个乘以 $x_2$，第三个乘以 $x_3$，并利用互补松弛条件 $\mu_1x_1 = \mu_2x_2 = \mu_3x_3 = 0$，我们得到

$-x_1x_2x_3 + \lambda x_1 = 0,$
$-x_1x_2x_3 + 3\lambda x_2 = 0,$
$-x_1x_2x_3 + 6\lambda x_3 = 0.$

我们将分析分为两种情况。

**情况 I：** $\lambda > 0$。在此情况下，由互补松弛性，

$x_1 + 3x_2 + 6x_3 = 48.$

将 (10.19) 中的第一个方程减去第二个方程，我们得到 $x_1 = 3x_2$，而将第一个方程减去第三个方程得到 $x_1 = 6x_3$。将其代入 (10.20)，我们得出 $(x_1, x_2, x_3) = \left(16, \frac{16}{3}, \frac{16}{6}\right)$ 是一个 KKT 点。

**情况 II：** $\lambda = 0$。在此情况下，(10.19) 中的每个方程都意味着目标函数值为 $-x_1x_2x_3 = 0$。无需找到相应的 KKT 点，因为它们对应的目标函数值（即 0）大于 KKT 点 $\left(16, \frac{16}{3}, \frac{16}{6}\right)$ 的目标函数值 $-\frac{16^3}{18}$。

由于可行集是紧致的且目标函数是连续的，根据魏尔斯特拉斯定理（定理 2.30），该问题存在最优解，并且由于 KKT 条件是必要的（定理 10.5），我们得出结论 $\left(16, \frac{16}{3}, \frac{16}{6}\right)$ 是唯一的最优解。

## 10.10. (ii) 最优解为 $(x_1, x_2) = \begin{cases} \left(-\frac{1}{2}, 0\right), & a \ge -\frac{1}{2}, \\ \left(\frac{2}{3}a - \frac{1}{6}, \frac{1}{3}a + \frac{1}{6}\right), & a < -\frac{1}{2}. \end{cases}$

#### 10.11. (i) 是的，该问题是凸问题。(ii) $(-0.5, 0, 1.5)$ 是该问题的唯一 KKT 点。
(iii) $(-0.5, 0, 1.5)$ 是该问题的最优解。

## 10.12. (iii) $\left(\frac{2}{7}, \frac{4}{7}, \frac{6}{7}\right)$ 是该问题的最优解。

#### 10.13. $(x_1, x_2) = (4, 2)$ 是该问题的最优解。

## 10.14. (a) 当问题是凸问题时，KKT 条件是充分的。由于约束是线性的，因此是凸的，所以该问题是凸问题当且仅当目标函数是凸的。由于目标函数是二次函数，它是凸的当且仅当关联矩阵 $\mathbf{A} = \begin{pmatrix} 1 & \frac{1}{2} \\ \frac{1}{2} & a \end{pmatrix}$ 是半正定的，当且仅当其迹和行列式非负：$\text{Tr}(\mathbf{A}) = 1 + a \ge 0$，$\det(\mathbf{A}) = a - \frac{1}{4} \ge 0$。我们得出结论：该问题是凸的当且仅当 $a \ge \frac{1}{4}$，并且在这些情况下，KKT 条件是充分的。

(b) 该问题的拉格朗日函数为（为线性不等式约束关联一个非负拉格朗日乘子 $\lambda$）

$L(x_1, x_2, \lambda) = x_1^2 + a x_2^2 + x_1 x_2 + x_1 + \lambda(x_1 + x_2 - 1)$。

KKT 系统为

$$\begin{aligned} \frac{\partial L}{\partial x_1} &= 2x_1 + x_2 + 1 + \lambda = 0, \\ \frac{\partial L}{\partial x_2} &= x_1 + 2a x_2 + \lambda = 0, \\ \lambda(x_1 + x_2 - 1) &= 0, \\ x_1 + x_2 &\le 1, \\ \lambda &\ge 0. \end{aligned}$$

(c) 如果 $a < \frac{1}{4}$，该问题没有极小值点，因为其极小值为 $-\infty$。为证明这一点，注意在这种情况下，关联矩阵 $\mathbf{A}$ 不是半正定的，这意味着它有一个特征向量 $\mathbf{v} = (v_1, v_2)^T$ 对应于一个负特征值 $\mu < 0$。考虑向量 $\mathbf{x}^{(\beta)} = -\text{sign}(v_1 + v_2)\beta \mathbf{v}$，其中 $\beta \ge 0$。首先注意，对于任何 $\beta \ge 0$，向量 $\mathbf{x}^{(\beta)}$ 是可行的。事实上，$x_1^{(\beta)} + x_2^{(\beta)} = -\text{sign}(v_1 + v_2)(\beta v_1 + \beta v_2) = -|v_1 + v_2|\beta \le 0 < 1$。此外，目标函数在 $\mathbf{x}^{(\beta)}$ 处的值为

$f(\mathbf{x}^{(\beta)}) \equiv (\mathbf{x}^{(\beta)})^T \mathbf{A} \mathbf{x}^{(\beta)} + x_1^{(\beta)} = \mu \beta^2 \|\mathbf{v}\|^2 - \text{sign}(v_1 + v_2)\beta v_1$

因此，由于 $\mu < 0$，当 $\beta \to \infty$ 时，$f(\mathbf{x}^{(\beta)}) \to -\infty$，这表明在 $a < \frac{1}{4}$ 的情况下，该问题没有极小值点。我们现在假设 $a \ge \frac{1}{4}$ 并考虑两种情况。

**情况 I：** $\lambda = 0$。在这种情况下，根据 KKT 系统的前两个方程，

$$\begin{aligned} 2x_1 + x_2 &= -1, \\ x_1 + 2a x_2 &= 0. \end{aligned}$$

如果 $a = \frac{1}{4}$，上述系统不一致。否则，如果 $a > \frac{1}{4}$，该系统的解为 $(x_1, x_2) = \left(-\frac{2a}{4a-1}, \frac{1}{4a-1}\right)$。只要 $-\frac{2a}{4a-1} + \frac{1}{4a-1} \le 1$，即 $a \ge \frac{1}{3}$，这就是 KKT 系统的一个解。由于当 $a \ge \frac{1}{4}$ 时 KKT 条件是充分的，我们得出结论：当 $a \ge \frac{1}{3}$ 时，$(x_1, x_2) = \left(-\frac{2a}{4a-1}, \frac{1}{4a-1}\right)$ 是该问题的最优解。

**情况 II：** $\lambda > 0$。根据互补松弛条件 $x_1 + x_2 = 1$，结合 KKT 系统的前两个方程，得到线性系统

$$\begin{aligned} 2x_1 + x_2 + \lambda &= -1, \\ x_1 + 2a x_2 + \lambda &= 0, \\ x_1 + x_2 &= 1, \end{aligned}$$

其唯一解为 $(x_1, x_2, \lambda) = \left(1 - \frac{1}{a}, \frac{1}{a}, \frac{1}{a} - 3\right)$。只要 $\frac{1}{a} - 3 = \lambda > 0$，即只要 $a < \frac{1}{3}$，这就是一个 KKT 点。因此，由于对于任何 $a \ge \frac{1}{4}$ 该问题是凸的，我们得出结论：对于任何 $\frac{1}{4} \le a < \frac{1}{3}$，最优解为 $\left(1 - \frac{1}{a}, \frac{1}{a}\right)$。

**总结：** $a < \frac{1}{4}$，无最优解。$\frac{1}{4} \le a < \frac{1}{3}$，最优解为 $\left(1 - \frac{1}{a}, \frac{1}{a}\right)$。$a \ge \frac{1}{3}$，最优解为 $\left(-\frac{2a}{4a-1}, \frac{1}{4a-1}\right)$。

10.15. 唯一最优解为 $\frac{c}{2} - \frac{[d^T c]}{2\|d\|^2} d$。

10.16. (d) 如果 $-a_1^T Q^{-1} d \le b_1$，最优解为 $\mathbf{x} = -Q^{-1}(d + \alpha a_2)$，其中 $\alpha = -\frac{1}{2}(a_2^T Q^{-1} d + b_2)$。如果 $-a_1^T Q^{-1} d > b_1$，最优解为 $\mathbf{x} = -Q^{-1} d - \beta Q^{-1} a_1 - \gamma Q^{-1} a_2$，其中 $\beta = -\frac{1}{2}(b_1 + a_1^T Q^{-1} d)$，$\gamma = -\frac{1}{2}(b_2 + a_2^T Q^{-1} d)$。

10.17. (b) $b(\mathbf{y}) = (A\mathbf{b} - \mathbf{y})^T (AA^T)^{-1} (A\mathbf{b} - \mathbf{y})$。(c) $\mathbf{y} = A\mathbf{b}$ 是 $b$ 的全局极小值点。

10.18. 根据定理 10.7，一个可行点 $\mathbf{x}^*$ 是 (P) 的最优解当且仅当存在 $\mathbf{y} \in \mathbb{R}^n$ 使得

$$\nabla f(\mathbf{x}^*) + A^T \mathbf{y} = 0.$$

上述等价于包含关系 $\nabla f(\mathbf{x}^*) \in \text{Range}(A^T)$。利用关系 $\text{Range}(A^T) = \text{Null}(A)^\perp$ 可得结果。

## 第 11 章
KKT 条件

在本章中，我们将进一步发展第 10 章讨论的 KKT 条件，但我们将考虑一般约束，而不仅限于线性约束。Karush–Kuhn–Tucker (KKT) 条件最初以 Harold Kuhn 和 Albert Tucker 的名字命名，他们于 1951 年首次发表了这些条件。后来发现 William Karush 在其 1939 年的硕士论文中就推导出了必要条件，因此这些条件以这三位研究人员的名字命名。

### 11.1 ■ 不等式约束问题

我们将通过分析不等式约束问题开始对 KKT 条件的探索

(P) $\min f(\mathbf{x})$ s.t. $g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m,$ (11.1)

其中 $f, g_1, \ldots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微函数。我们的首要任务是推导最优性必要条件。为此，我们将定义可行下降方向的概念。

**定义 11.1（可行下降方向）。** *考虑问题*

$\min h(\mathbf{x})$
s.t. $\mathbf{x} \in C$,

*其中 $h$ 在集合 $C \subseteq \mathbb{R}^n$ 上连续可微。那么，一个向量 $\mathbf{d} \neq 0$ 被称为在 $\mathbf{x} \in C$ 处的**可行下降方向**，如果 $\nabla h(\mathbf{x})^T \mathbf{d} < 0$，并且存在 $\varepsilon > 0$ 使得对于所有 $t \in [0, \varepsilon]$，$\mathbf{x} + t\mathbf{d} \in C$。*

显然，一个点 $\mathbf{x}$ 的局部最优性必要条件是它没有任何可行下降方向。

**引理 11.2。** *考虑问题*

(G) $\min f(\mathbf{x})$
s.t. $\mathbf{x} \in C$,

*其中 $f$ 是集合 $C \subseteq \mathbb{R}^n$ 上的连续可微函数。如果 $\mathbf{x}^*$ 是 (G) 的一个局部最优解，那么在 $\mathbf{x}^*$ 处没有可行下降方向。*

**证明。** 证明采用反证法。如果存在一个可行下降方向，即一个向量 **d** 和 $\epsilon_1 > 0$ 使得对于所有 $t \in [0, \epsilon_1]$，$\mathbf{x}^* + t\mathbf{d} \in C$ 且 $\nabla f(\mathbf{x}^*)^T \mathbf{d} < 0$，那么根据方向导数的定义（另见引理 4.2），存在一个 $\epsilon_2 < \epsilon_1$ 使得对于所有 $t \in (0, \epsilon_2]$，$f(\mathbf{x}^* + t\mathbf{d}) < f(\mathbf{x}^*)$，这与 $\mathbf{x}^*$ 的局部最优性矛盾。$\square$

我们现在可以将局部最优性的必要条件写成一组严格线性不等式不可行的形式。在此之前，我们提及以下术语：给定一组不等式

$$g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m,$$

其中 $g_i : \mathbb{R}^n \to \mathbb{R}$ 是函数，以及一个向量 $\tilde{\mathbf{x}} \in \mathbb{R}^n$，在 $\tilde{\mathbf{x}}$ 处的*有效约束*是在 $\tilde{\mathbf{x}}$ 处作为等式成立的约束。有效约束的集合表示为

$$I(\tilde{\mathbf{x}}) = \{i : g_i(\tilde{\mathbf{x}}) = 0\}.$$

**引理 11.3。** *设 $\mathbf{x}^*$ 是问题*

$$\begin{aligned} \min \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \end{aligned}$$

*的一个局部极小值点，其中 $f, g_1, \ldots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微函数。设 $I(\mathbf{x}^*)$ 是 $\mathbf{x}^*$ 处的有效约束集：*

$$I(\mathbf{x}^*) = \{i : g_i(\mathbf{x}^*) = 0\}.$$

*那么不存在向量 $\mathbf{d} \in \mathbb{R}^n$ 使得*

$$\begin{aligned} \nabla f(\mathbf{x}^*)^T \mathbf{d} &< 0, \\ \nabla g_i(\mathbf{x}^*)^T \mathbf{d} &< 0, \quad i \in I(\mathbf{x}^*). \end{aligned} \tag{11.2}$$

**证明。** 假设 **d** 满足不等式组 (11.2)。那么根据引理 4.2，存在 $\epsilon_1 > 0$ 使得对于任何 $t \in (0, \epsilon_1)$ 和 $i \in I(\mathbf{x}^*)$，$f(\mathbf{x}^* + t\mathbf{d}) < f(\mathbf{x}^*)$ 且 $g_i(\mathbf{x}^* + t\mathbf{d}) < g_i(\mathbf{x}^*) = 0$。对于任何 $i \notin I(\mathbf{x}^*)$，我们有 $g_i(\mathbf{x}^*) < 0$，因此，根据所有 $g_i$ 的连续性，存在 $\epsilon_2 > 0$ 使得对于任何 $t \in (0, \epsilon_2)$ 和 $i \notin I(\mathbf{x}^*)$，$g_i(\mathbf{x}^* + t\mathbf{d}) < 0$。因此我们可以得出结论：对于所有 $t \in (0, \min\{\epsilon_1, \epsilon_2\})$，

$$\begin{aligned} f(\mathbf{x}^* + t\mathbf{d}) &< f(\mathbf{x}^*), \\ g_i(\mathbf{x}^* + t\mathbf{d}) &< 0, \quad i = 1, 2, \ldots, m, \end{aligned}$$

这与 $\mathbf{x}^*$ 的局部最优性矛盾。$\square$

因此我们已经证明，局部最优性的一个必要条件是某个严格不等式组不可行。我们现在可以调用 Gordan 的择一定理（定理 10.4）来获得所谓的 Fritz John 条件。

**定理 11.4**（不等式约束问题的 Fritz John 条件）。*设 $\mathbf{x}^*$ 是问题*

$$\begin{aligned} \min \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \end{aligned}$$

*的一个局部极小值点，其中 $f, g_1, \ldots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微函数。那么存在乘子*

## 第11章 KKT条件

$\lambda_0, \lambda_1, \ldots, \lambda_m \geq 0$，且不全为零，使得

$$\lambda_0 \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) = 0, \quad (11.3)$$
$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, m.$$

**证明。** 由引理11.3可知，以下不等式组无解：

$$(\text{S}) \quad \begin{aligned} \nabla f(\mathbf{x}^*)^T \mathbf{d} &< 0, \ \nabla g_i(\mathbf{x}^*)^T \mathbf{d} &< 0, \quad i \in I(\mathbf{x}^*), \end{aligned} \quad (11.4)$$

其中 $I(\mathbf{x}^*) = \{i : g_i(\mathbf{x}^*) = 0\} = \{i_1, i_2, \ldots, i_k\}$。系统 (S) 可改写为

$$\mathbf{A} \mathbf{d} < 0,$$

其中

$$\mathbf{A} = \begin{pmatrix} \nabla f(\mathbf{x}^*)^T \ \nabla g_{i_1}(\mathbf{x}^*)^T \ \vdots \ \nabla g_{i_k}(\mathbf{x}^*)^T \end{pmatrix}.$$

根据Gordan择一定理（定理10.4），系统 (S) 不可行当且仅当存在向量 $\eta = (\lambda_0, \lambda_{i_1}, \ldots, \lambda_{i_k})^T \neq 0$ 使得

$$\mathbf{A}^T \eta = 0, \quad \eta \geq 0,$$

这等价于

$$\lambda_0 \nabla f(\mathbf{x}^*) + \sum_{i \in I(\mathbf{x}^*)} \lambda_i \nabla g_i(\mathbf{x}^*) = 0,$$
$$\lambda_i \geq 0, \quad i \in I(\mathbf{x}^*).$$

对于任意 $i \notin I(\mathbf{x}^*)$，定义 $\lambda_i = 0$，我们得到

$$\lambda_0 \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) = 0$$

并且对于任意 $i \in \{1, 2, \ldots, m\}$，有 $\lambda_i g_i(\mathbf{x}^*) = 0$，符合要求。$\square$

Fritz John条件的一个主要缺点在于它允许 $\lambda_0$ 为零。$\lambda_0 = 0$ 的情况信息量不大，因为此时条件 (11.3) 变为

$$\sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) = 0,$$

这意味着有效约束的梯度 $\{\nabla g_i(\mathbf{x}^*)\}_{i \in I(\mathbf{x}^*)}$ 线性相关。此条件与目标函数无关，意味着可能存在许多满足Fritz John条件但并非局部极小点的点。如果我们增加一个假设，即在 $\mathbf{x}^*$ 处有效约束的梯度线性无关，那么我们就可以建立KKT条件，它与 $\lambda_0 = 1$ 时的Fritz John条件相同。

#### 定理11.5（不等式约束问题的KKT条件）

设 $\mathbf{x}^*$ 是问题

$$\begin{aligned} \min \quad & f(\mathbf{x}) \ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \dots, m, \end{aligned}$$

的局部极小点，其中 $f, g_1, \dots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微函数。令

$$I(\mathbf{x}^*) = \{i : g_i(\mathbf{x}^*) = 0\}$$

为有效约束集。假设有效约束的梯度 $\{\nabla g_i(\mathbf{x}^*)\}_{i \in I(\mathbf{x}^*)}$ 线性无关。则存在乘子 $\lambda_1, \lambda_2, \dots, \lambda_m \geq 0$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) = 0, \tag{11.5}$$

$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m. \tag{11.6}$$

**证明。** 由Fritz John条件可知，存在 $\tilde{\lambda}_0, \tilde{\lambda}_1, \dots, \tilde{\lambda}_m \geq 0$，不全为零，使得

$$\tilde{\lambda}_0 \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \tilde{\lambda}_i \nabla g_i(\mathbf{x}^*) = 0, \tag{11.7}$$

$$\tilde{\lambda}_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m. \tag{11.8}$$

我们有 $\tilde{\lambda}_0 \neq 0$，因为否则，如果 $\tilde{\lambda}_0 = 0$，由 (11.7) 和 (11.8) 可得

$$\sum_{i \in I(\mathbf{x}^*)} \tilde{\lambda}_i \nabla g_i(\mathbf{x}^*) = 0,$$

其中标量 $\tilde{\lambda}_i, i \in I(\mathbf{x}^*)$ 不全为零，这与基本假设 $\{\nabla g_i(\mathbf{x}^*)\}_{i \in I(\mathbf{x}^*)}$ 线性无关相矛盾，因此 $\tilde{\lambda}_0 > 0$。定义 $\lambda_i = \frac{\tilde{\lambda}_i}{\tilde{\lambda}_0}$，结果直接由 (11.7) 和 (11.8) 得出。$\square$

有效约束的梯度线性无关的条件是文献中称为“约束规格”的众多假设类型之一。

### 11.2 不等式与等式约束问题

利用隐函数定理，可以将KKT条件推广到同时包含等式约束的问题。我们将不加证明地陈述这一推广。

#### 定理11.6（不等式/等式约束问题的KKT条件）

设 $\mathbf{x}^*$ 是问题

$$\begin{aligned} \min \quad & f(\mathbf{x}) \ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \dots, m, \ & h_j(\mathbf{x}) = 0, \quad j = 1, 2, \dots, p. \end{aligned} \tag{11.9}$$

的局部极小点，其中 $f, g_1, \dots, g_m, h_1, h_2, \dots, h_p$ 是 $\mathbb{R}^n$ 上的连续可微函数。假设有效约束和等式约束的梯度

$$\{\nabla g_i(\mathbf{x}^*) : i \in I(\mathbf{x}^*)\} \cup \{\nabla h_j(\mathbf{x}^*) : j = 1, 2, \dots, p\}$$

线性无关（其中如前所述 $I(\mathbf{x}^*) = \{i : g_i(\mathbf{x}^*) = 0\}$）。则存在乘子 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 和 $\mu_1, \mu_2, \dots, \mu_p \in \mathbb{R}$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}^*) = 0,$$

$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m.$$

我们现在将为我们的术语增加两个概念：KKT点和正则性。第一个概念在前一章关于线性约束问题的讨论中已经涉及，现在将其扩展。

#### 定义11.7（KKT点）

考虑最小化问题 (11.9)，其中 $f, g_1, \dots, g_m, h_1, h_2, \dots, h_p$ 是 $\mathbb{R}^n$ 上的连续可微函数。一个可行点 $\mathbf{x}^*$ 被称为 **KKT点**，如果存在 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 和 $\mu_1, \mu_2, \dots, \mu_p \in \mathbb{R}$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}^*) = 0,$$

$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m.$$

#### 定义11.8（正则性）

考虑最小化问题 (11.9)，其中 $f, g_1, \dots, g_m, h_1, h_2, \dots, h_p$ 是 $\mathbb{R}^n$ 上的连续可微函数。一个可行点 $\mathbf{x}^*$ 被称为 **正则的**，如果不等式约束中的有效约束和等式约束的梯度

$$\{\nabla g_i(\mathbf{x}^*) : i \in I(\mathbf{x}^*)\} \cup \{\nabla h_j(\mathbf{x}^*) : j = 1, 2, \dots, p\}$$

线性无关。

在上述定义的术语中，定理11.6指出，一个正则点局部最优的必要最优性条件是它是一个KKT点。在线性约束的情况下，不需要正则性的额外要求，因为不需要这样的假设；参见定理10.7。

#### 例11.9

考虑问题

$$\begin{aligned} \min \quad & x_1 + x_2 \ \text{s.t.} \quad & x_1^2 + x_2^2 = 1. \end{aligned}$$

注意，由于等式约束是非线性的，这不是一个凸优化问题。此外，由于该问题是在一个非空紧集上最小化一个连续函数，因此最小化器存在（根据魏尔斯特拉斯定理，定理2.30）。

让我们首先讨论KKT条件对于这个问题是否是必要的。由于根据定理11.6我们知道KKT条件是正则点的必要最优性条件，我们将找出该问题的非正则点。这些点正是那些有效约束的梯度集（此处由 $\{2(x_1^*, x_2^*)\}$ 给出）线性相关的点 $\mathbf{x}^*$；这只能在 $x_1^* = x_2^* = 0$ 时发生，即在一个不可行点处。结论是该问题没有非正则点，因此KKT条件是必要的最优性条件。

为了写出KKT条件，我们将构造拉格朗日函数：

$$L(x_1, x_2, \lambda) = x_1 + x_2 + \lambda(x_1^2 + x_2^2 - 1).$$

KKT条件为

$$\frac{\partial L}{\partial x_1} = 1 + 2\lambda x_1 = 0,$$
$$\frac{\partial L}{\partial x_2} = 1 + 2\lambda x_2 = 0,$$
$$x_1^2 + x_2^2 = 1.$$

由前两个条件可知，$\lambda \neq 0$，因此 $x_1 = x_2 = -\frac{1}{2\lambda}$。将 $x_1, x_2$ 的表达式代入最后一个方程，得到

$$\left(-\frac{1}{2\lambda}\right)^2 + \left(-\frac{1}{2\lambda}\right)^2 = 1,$$

从而 $\lambda = \pm \frac{1}{\sqrt{2}}$。因此，该问题有两个KKT点：$(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ 和 $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$。由于最优解确实存在，且KKT条件对于此问题是必要的，因此这两个点中至少有一个是最优解。显然，目标函数值较小（$-\sqrt{2}$）的点 $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$ 是最优解。$\blacksquare$

**例 11.10.** 考虑一个与上例等价的问题：

$$\begin{aligned}
\min \quad & x_1 + x_2 \\
\text{s.t.} \quad & (x_1^2 + x_2^2 - 1)^2 = 0.
\end{aligned}$$

写出KKT条件得到

$$1 + 4\lambda x_1(x_1^2 + x_2^2 - 1) = 0,$$
$$1 + 4\lambda x_2(x_1^2 + x_2^2 - 1) = 0,$$
$$(x_1^2 + x_2^2 - 1)^2 = 0.$$

这个方程组当然是不可行的，因为第一个和第三个方程的组合会给出不可能的方程 $1 = 0$。KKT条件在此处不满足并不奇怪，因为所有可行点实际上都是不规则点。确实，约束的梯度为 $(\frac{4x_1(x_1^2+x_2^2-1)}{4x_2(x_1^2+x_2^2-1)})$，对于任何可行点，它都是零向量。$\blacksquare$

**例 11.11.** 考虑优化问题

$$\begin{aligned}
\min \quad & 2x_1 + 3x_2 - x_3 \\
\text{s.t.} \quad & x_1^2 + x_2^2 + x_3^2 = 1, \\
& x_1^2 + 2x_2^2 + 2x_3^2 = 2.
\end{aligned}$$

该问题确实存在最优解，因为它是在一个非空紧集上最小化一个连续函数。KKT系统为

$$2 + 2(\lambda + \mu)x_1 = 0,$$
$$3 + 2(\lambda + 2\mu)x_2 = 0,$$
$$-1 + 2(\lambda + 2\mu)x_3 = 0,$$
$$x_1^2 + x_2^2 + x_3^2 = 1,$$
$$x_1^2 + 2x_2^2 + 2x_3^2 = 2.$$

显然，由前三个方程可知 $\lambda + \mu \neq 0, \lambda + 2\mu \neq 0$，并且
$$x_1 = -\frac{1}{\lambda + \mu}, \quad x_2 = -\frac{3}{2(\lambda + 2\mu)}, \quad x_3 = \frac{1}{2(\lambda + 2\mu)}.$$
令 $t_1 = \frac{1}{\lambda + \mu}, t_2 = \frac{1}{2(\lambda + 2\mu)}$，我们得到 $x_1 = -t_1, x_2 = -3t_2, x_3 = t_2$。将这些表达式代入约束条件，我们得到
$$t_1^2 + 10t_2^2 = 1,$$
$$t_1^2 + 20t_2^2 = 2,$$
这意味着 $t_1^2 = 0$，这是不可能的。我们得出结论，不存在KKT点。因此，由于已经观察到最优解确实存在，可以推断它是一个不规则点。为了找到不规则点，注意约束的梯度由下式给出
$$\begin{pmatrix} 2x_1 & 2x_2 & 2x_3 \end{pmatrix}, \quad \begin{pmatrix} 2x_1 & 4x_2 & 4x_3 \end{pmatrix}.$$
这两个梯度在以下两种情况下线性相关。
(A) $x_1 = 0$。在这种情况下，问题变为
$$\begin{aligned} \min \quad & 3x_2 - x_3 \\
\text{s.t.} \quad & x_2^2 + x_3^2 = 1, \end{aligned}$$
其最优解为 $(x_2, x_3) = \left(-\frac{3}{\sqrt{10}}, \frac{1}{\sqrt{10}}\right)$，得到的目标函数值为 $-\sqrt{10}$。
(B) $x_2 = x_3 = 0$。然而，在这种情况下，约束条件简化为 $x_1^2 = 1, x_1^2 = 2$，这是不可能的。
结论是，该问题的最优解为
$$(x_1, x_2, x_3) = \left(0, -\frac{3}{\sqrt{10}}, \frac{1}{\sqrt{10}}\right)$$
最优值为 $-\sqrt{10}$。$\blacksquare$

### 11.3 凸情形

KKT条件是在正则性条件下的必要最优性条件。当问题是凸问题时，KKT条件*总是*充分的，不需要额外的条件。

**定理 11.12**（KKT条件对于凸优化问题的充分性）。
设 $\mathbf{x}^*$ 是以下问题的可行解
$$\begin{aligned} \min \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \\
& h_j(\mathbf{x}) = 0, \quad j = 1, 2, \ldots, p, \end{aligned} \tag{11.10}$$
其中 $f, g_1, \ldots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微凸函数，$h_1, h_2, \ldots, h_p$ 是仿射函数。假设存在乘子 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 和 $\mu_1, \mu_2, \ldots, \mu_p \in \mathbb{R}$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}^*) = 0,$$
$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, m.$$

那么 $\mathbf{x}^*$ 是 (11.10) 的一个最优解。

**证明。** 设 $\mathbf{x}$ 是 (11.10) 的一个可行解。我们将证明 $f(\mathbf{x}) \geq f(\mathbf{x}^*)$。注意函数

$$s(\mathbf{x}) = f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j h_j(\mathbf{x})$$

是凸函数，并且由于 $\nabla s(\mathbf{x}^*) = \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}^*) = 0$，根据命题 7.8，$\mathbf{x}^*$ 是 $s$ 在 $\mathbb{R}^n$ 上的极小点，特别地 $s(\mathbf{x}^*) \leq s(\mathbf{x})$。因此我们可以得出结论

$$f(\mathbf{x}^*) = f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j h_j(\mathbf{x}^*) \quad (\lambda_i g_i(\mathbf{x}^*) = 0, h_j(\mathbf{x}^*) = 0)$$
$$= s(\mathbf{x}^*)$$
$$\leq s(\mathbf{x})$$
$$= f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j h_j(\mathbf{x})$$
$$\leq f(\mathbf{x}) \quad (\lambda_i \geq 0, g_i(\mathbf{x}) \leq 0, h_j(\mathbf{x}) = 0),$$

这表明 $\mathbf{x}^*$ 是 (11.10) 的一个最优解。$\square$

在凸情形下，我们可以找到一个不同于正则性的条件来保证KKT条件的必要性。这个条件称为*Slater条件*。Slater条件与正则性条件一样，是关于问题约束的条件。我们说，对于一组凸不等式

$$g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m,$$

其中 $g_1, g_2, \ldots, g_m$ 是给定的凸函数，如果存在 $\hat{\mathbf{x}} \in \mathbb{R}^n$ 使得

$$g_i(\hat{\mathbf{x}}) < 0, \quad i = 1, 2, \ldots, m,$$

则Slater条件得到满足。

注意，Slater条件要求存在一个严格满足约束的点，而不像正则性条件那样，需要关于作为最优解候选点的先验知识。这就是为什么检查Slater条件的有效性通常比检查正则性条件容易得多的原因。

接下来，陈述并证明在Slater条件下，对于具有凸不等式的问题，KKT条件的必要性。

**定理 11.13（Slater条件下KKT条件的必要性）。** 设 $\mathbf{x}^*$ 是以下问题的最优解

$$\begin{aligned} \min \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \end{aligned} \tag{11.11}$$

其中 $f, g_1, \dots, g_m$ 是 $\mathbb{R}^n$ 上的连续可微函数。此外，$g_1, g_2, \dots, g_m$ 是 $\mathbb{R}^n$ 上的凸函数。假设存在 $\hat{\mathbf{x}} \in \mathbb{R}^n$ 使得
$$g_i(\hat{\mathbf{x}}) < 0, \quad i = 1, 2, \dots, m.$$
那么存在乘子 $\lambda_1, \lambda_2, \dots, \lambda_m \ge 0$ 使得
$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) = 0, \tag{11.12}$$
$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m. \tag{11.13}$$

**证明。** 根据定理 11.4，由于 $\mathbf{x}^*$ 是 (11.11) 的最优解，因此Fritz John条件得到满足。也就是说，存在不全为零的 $\tilde{\lambda}_0, \tilde{\lambda}_1, \dots, \tilde{\lambda}_m \ge 0$，使得
$$\tilde{\lambda}_0 \nabla f(\mathbf{x}^*) + \sum_{i=1}^m \tilde{\lambda}_i \nabla g_i(\mathbf{x}^*) = 0,$$
$$\tilde{\lambda}_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m. \tag{11.14}$$
我们需要证明的是 $\tilde{\lambda}_0 > 0$，那么条件 (11.12) 和 (11.13) 将在 $\lambda_i = \frac{\tilde{\lambda}_i}{\tilde{\lambda}_0}, i = 1, 2, \dots, m$ 下得到满足。为了证明 $\tilde{\lambda}_0 > 0$，假设其为零；那么
$$\sum_{i=1}^m \tilde{\lambda}_i \nabla g_i(\mathbf{x}^*) = 0. \tag{11.15}$$
根据梯度不等式，对于所有 $i = 1, 2, \dots, m$，我们有
$$0 > g_i(\hat{\mathbf{x}}) \ge g_i(\mathbf{x}^*) + \nabla g_i(\mathbf{x}^*)^T (\hat{\mathbf{x}} - \mathbf{x}^*).$$
将第 $i$ 个不等式乘以 $\tilde{\lambda}_i$ 并对 $i = 1, 2, \dots, m$ 求和，我们得到
$$0 > \sum_{i=1}^m \tilde{\lambda}_i g_i(\mathbf{x}^*) + \left[ \sum_{i=1}^m \tilde{\lambda}_i \nabla g_i(\mathbf{x}^*) \right]^T (\hat{\mathbf{x}} - \mathbf{x}^*), \tag{11.16}$$
其中不等式是严格的，因为并非所有 $\tilde{\lambda}_i$ 都为零。将恒等式 (11.14) 和 (11.15) 代入 (11.16)，我们得到不可能的陈述 $0 > 0$，从而证明了结果。$\square$

**例 11.14.** 考虑凸优化问题
$$\begin{aligned}
\min \quad & x_1^2 - x_2 \\
\text{s.t.} \quad & x_2 = 0.
\end{aligned}$$
拉格朗日函数为
$$L(x_1, x_2, \lambda) = x_1^2 - x_2 + \lambda x_2.$$
由于该问题是线性约束的凸问题，KKT条件是必要且充分的（定理 10.7）。条件为
$$\begin{aligned}
2x_1 &= 0, \\
-1 + \lambda &= 0, \\
x_2 &= 0,
\end{aligned}$$
它们在 $(x_1, x_2) = (0, 0)$ 处得到满足，这就是最优解。

现在，考虑问题的另一种表述形式：

$$\begin{aligned} \min \quad & x_1^2 - x_2 \\ \text{s.t.} \quad & x_2^2 \leq 0. \end{aligned}$$

Slater条件不满足，因为约束无法被严格满足，因此KKT条件在最优解处不一定成立。此情况下的KKT条件为

$$\begin{aligned} 2x_1 &= 0, \\ -1 + 2\lambda x_2 &= 0, \\ \lambda x_2^2 &= 0, \\ x_2^2 &\leq 0, \\ \lambda &\geq 0. \end{aligned}$$

上述系统是不可行的，因为$x_2 = 0$，从而等式$-1 + 2\lambda x_2 = 0$不可能成立。■

更精细的分析可以表明，在存在仿射约束的情况下，可以在一个广义Slater条件下证明KKT条件的必要性。该条件指出：存在一个点，它严格满足所有非线性不等式约束，并且满足仿射等式和不等式约束。

**定义 11.15（广义Slater条件）。** 考虑系统

$$\begin{aligned} g_i(\mathbf{x}) &\leq 0, \quad i = 1, 2, \ldots, m, \\ h_j(\mathbf{x}) &\leq 0, \quad j = 1, 2, \ldots, p, \\ s_k(\mathbf{x}) &= 0, \quad k = 1, 2, \ldots, q, \end{aligned}$$

其中$g_i, i = 1, 2, \ldots, m$是凸函数，$h_j, s_k, j = 1, 2, \ldots, p, k = 1, 2, \ldots, q$是仿射函数。那么，如果存在$\hat{\mathbf{x}} \in \mathbb{R}^n$使得

$$\begin{aligned} g_i(\hat{\mathbf{x}}) &< 0, \quad i = 1, 2, \ldots, m, \\ h_j(\hat{\mathbf{x}}) &\leq 0, \quad j = 1, 2, \ldots, p, \\ s_k(\hat{\mathbf{x}}) &= 0, \quad k = 1, 2, \ldots, q, \end{aligned}$$

则称**广义Slater条件**得到满足。

现在陈述广义Slater条件下KKT条件的必要性。

**定理 11.16（广义Slater条件下KKT条件的必要性）。** 设$\mathbf{x}^*$是问题

$$\begin{aligned} \min \quad & f(\mathbf{x}) \\ \text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \\ & h_j(\mathbf{x}) \leq 0, \quad j = 1, 2, \ldots, p, \\ & s_k(\mathbf{x}) = 0, \quad k = 1, 2, \ldots, q, \end{aligned}$$

的最优解，其中$f, g_1, \ldots, g_m$是$\mathbb{R}^n$上的连续可微凸函数，$h_j, s_k, j = 1, 2, \ldots, p, k = 1, 2, \ldots, q$是仿射函数。假设存在$\hat{\mathbf{x}} \in \mathbb{R}^n$使得

$$\begin{aligned} g_i(\hat{\mathbf{x}}) &< 0, \quad i = 1, 2, \ldots, m, \\ h_j(\hat{\mathbf{x}}) &\leq 0, \quad j = 1, 2, \ldots, p, \\ s_k(\hat{\mathbf{x}}) &= 0, \quad k = 1, 2, \ldots, q. \end{aligned}$$

那么存在乘子$\lambda_1, \lambda_2, \dots, \lambda_m, \eta_1, \eta_2, \dots, \eta_p \ge 0, \mu_1, \mu_2, \dots, \mu_q \in \mathbb{R}$使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \eta_j \nabla h_j(\mathbf{x}^*) + \sum_{k=1}^q \mu_k \nabla s_k(\mathbf{x}^*) = 0,$$

$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \dots, m,$$

$$\eta_j h_j(\mathbf{x}^*) = 0, \quad j = 1, 2, \dots, p.$$

### 11.3 凸情形

**例 11.17。** 考虑凸优化问题

$$\begin{aligned} \min \quad & 4x_1^2 + x_2^2 - x_1 - 2x_2 \\ \text{s.t.} \quad & 2x_1 + x_2 \le 1, \\ & x_1^2 \le 1. \end{aligned}$$

Slater条件在$(\hat{x}_1, \hat{x}_2) = (0, 0)$处得到满足（$2 \cdot 0 + 0 \le 1, 0^2 - 1 < 0$），因此KKT条件是必要且充分的。拉格朗日函数为

$$L(x_1, x_2, \lambda_1, \lambda_2) = 4x_1^2 + x_2^2 - x_1 - 2x_2 + \lambda_1(2x_1 + x_2 - 1) + \lambda_2(x_1^2 - 1),$$

KKT系统为

$$\frac{\partial L}{\partial x_1} = 8x_1 - 1 + 2\lambda_1 + 2\lambda_2 x_1 = 0, \qquad (11.17)$$

$$\frac{\partial L}{\partial x_2} = 2x_2 - 2 + \lambda_1 = 0, \qquad (11.18)$$

$$\lambda_1(2x_1 + x_2 - 1) = 0,$$

$$\lambda_2(x_1^2 - 1) = 0,$$

$$2x_1 + x_2 \le 1,$$

$$x_1^2 \le 1,$$

$$\lambda_1, \lambda_2 \ge 0.$$

我们将考虑四种情况。

**情况 I：** 如果$\lambda_1 = \lambda_2 = 0$，则由前两个方程得$x_1 = \frac{1}{8}, x_2 = 1$，这不是可行解。

**情况 II：** 如果$\lambda_1 > 0, \lambda_2 > 0$，则由互补松弛条件得

$$2x_1 + x_2 = 1,$$

$$x_1^2 = 1.$$

该系统的两个解为$(1, -1), (-1, 3)$。将第一个解代入KKT系统的第一个方程（方程(11.17)）得到

$$7 + 2\lambda_1 + 2\lambda_2 = 0,$$

由于$\lambda_1, \lambda_2 > 0$，这是不可能的。将第二个解代入KKT系统的第二个方程（方程(11.18)）得到方程

$$4 + \lambda_1 = 0,$$

由于$\lambda_1 > 0$，该方程无解。

**情况 III：** 如果$\lambda_1 > 0, \lambda_2 = 0$，则由互补松弛条件我们有

$$2x_1 + x_2 = 1, \tag{11.19}$$

将其与(11.17)和(11.18)联立（注意$\lambda_2 = 0$）得到方程组

$$8x_1 - 1 + 2\lambda_1 = 0,$$
$$2x_2 - 2 + \lambda_1 = 0,$$
$$2x_1 + x_2 = 1,$$

其唯一解为$(x_1, x_2, \lambda_1) = (\frac{1}{16}, \frac{7}{8}, \frac{1}{4})$，我们得到$(x_1, x_2, \lambda_1, \lambda_2) = (\frac{1}{16}, \frac{7}{8}, \frac{1}{4}, 0)$满足KKT系统。因此，$(x_1, x_2) = (\frac{1}{16}, \frac{7}{8})$是一个KKT点，并且由于问题是凸的，它是一个最优解。原则上，我们不必检查第四种情况，因为我们已经找到了一个最优解，但可能存在额外的最优解，如果我们的目标是找到*所有*最优解，那么应该涵盖所有情况。

**情况 IV：** 如果$\lambda_1 = 0, \lambda_2 > 0$，则由互补松弛条件我们有$x_1^2 = 1$。由(11.18)我们有$x_2 = 1$。因此，此情况下的两个候选解为$(1, 1)$和$(-1, 1)$。点$(1, 1)$不满足问题的第一个约束，因此不可行。将$(x_1, x_2) = (-1, 1)$和$\lambda_1 = 0$代入(11.17)得到

$$-9 - 2\lambda_2 = 0,$$

这与$\lambda_2$的正性矛盾。

总之，问题的唯一最优解是$(x_1, x_2) = (\frac{1}{16}, \frac{7}{8})$。$\blacksquare$

### 11.4 约束最小二乘

考虑问题

$$(\text{CLS}) \quad \begin{aligned} \min \quad & \|\mathbf{Ax} - \mathbf{b}\|^2 \\ \text{s.t.} \quad & \|\mathbf{x}\|^2 \leq \alpha, \end{aligned}$$

其中$\mathbf{A} \in \mathbb{R}^{m \times n}$假设为列满秩，$\mathbf{b} \in \mathbb{R}^m$，且$\alpha > 0$。我们将此问题称为*约束最小二乘*（CLS）问题。在第3.3节中，我们考虑了正则化最小二乘（RLS）问题，其形式为$^8$ $\min\{\|\mathbf{Ax} - \mathbf{b}\|^2 + \mu\|\mathbf{x}\|^2\}$。这两个问题的关联在于，它们都通过一个二次正则化项来正则化最小二乘解。在RLS问题中，正则化是通过惩罚函数完成的，而在CLS问题中，正则化是通过将其作为约束来实现的。

问题(CLS)是一个凸问题，并且满足Slater条件，因为$\hat{\mathbf{x}} = \mathbf{0}$严格满足问题的约束。为了解决该问题，我们首先构造拉格朗日函数：

$$L(\mathbf{x}, \lambda) = \|\mathbf{Ax} - \mathbf{b}\|^2 + \lambda(\|\mathbf{x}\|^2 - \alpha) \quad (\lambda \geq 0).$$

KKT条件为

$$\nabla_{\mathbf{x}} L = 2\mathbf{A}^T(\mathbf{Ax} - \mathbf{b}) + 2\lambda\mathbf{x} = \mathbf{0},$$
$$\lambda(\|\mathbf{x}\|^2 - \alpha) = 0,$$
$$\|\mathbf{x}\|^2 \leq \alpha,$$
$$\lambda \geq 0.$$

有两种选择。第一种，$\lambda = 0$，然后由第一个方程我们有
$$\mathbf{x} = \mathbf{x}_{\text{LS}} \equiv (\mathbf{A}^T\mathbf{A})^{-1}\mathbf{A}^T\mathbf{b}.$$
这是一个KKT点，因此是最优解，当且仅当$\mathbf{x}_{\text{LS}}$是可行的，即$\|\mathbf{x}_{\text{LS}}\|^2 \leq \alpha$。这并不令人惊讶，因为很明显，当无约束最小化器（$\mathbf{x}_{\text{LS}}$）满足约束时，它也是约束问题的最优解。

另一方面，如果$\|\mathbf{x}_{\text{LS}}\|^2 > \alpha$，那么$\lambda > 0$。由互补松弛条件我们有$\|\mathbf{x}\|^2 = \alpha$，并且KKT系统中的第一个方程意味着
$$\mathbf{x} = \mathbf{x}_{\lambda} \equiv (\mathbf{A}^T\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{A}^T\mathbf{b}.$$
因此，乘子$\lambda > 0$应选择以满足$\|\mathbf{x}_{\lambda}\|^2 = \alpha$；即$\lambda$是方程
$$f(\lambda) \equiv \|(\mathbf{A}^T\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{A}^T\mathbf{b}\|^2 - \alpha = 0. \tag{11.20}$$
的解。

我们有$f(0) = \|(\mathbf{A}^T\mathbf{A})^{-1}\mathbf{A}^T\mathbf{b}\|^2 - \alpha = \|\mathbf{x}_{\text{LS}}\|^2 - \alpha > 0$，并且不难证明$f$是一个严格递减函数，满足$f(\lambda) \to -\alpha$当$\lambda \to \infty$。因此，存在唯一的$\lambda$使得$f(\lambda) = 0$，并且这个$\lambda$可以通过例如简单的二分法找到。总之，CLS问题的最优解由下式给出
$$\mathbf{x} = \begin{cases} \mathbf{x}_{\text{LS}}, & \|\mathbf{x}_{\text{LS}}\|^2 \leq \alpha, \\ (\mathbf{A}^T\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{A}^T\mathbf{b}, & \|\mathbf{x}_{\text{LS}}\|^2 > \alpha, \end{cases}$$
其中$\lambda$是$f$在$[0, \infty)$上的唯一根。我们现在将构建一个用于解决CLS问题的MATLAB/Python函数。为此，我们需要编写一个执行二分算法的MATLAB/Python函数。用于寻找标量方程$f(x) = 0$根的二分法描述如下。

> **二分法**

**输入：** $\varepsilon > 0$—容差参数。$a < b$—满足$f(a)f(b) < 0$的两个数。

**初始化：** 取$l_0 = a, u_0 = b$。

**一般步骤：** 对于任何$k = 0, 1, 2, \dots$执行以下步骤：

(a) 取$x_k = \frac{u_k + l_k}{2}$。

(b) 如果$f(l_k) \cdot f(x_k) > 0$，定义$l_{k+1} = x_k, u_{k+1} = u_k$。否则，定义$l_{k+1} = l_k, u_{k+1} = x_k$。

(c) 如果$u_{k+1} - l_{k+1} \leq \varepsilon$，则停止，$x_k$为输出。

下面给出了实现二分法的MATLAB和Python函数。

```
MATLAB

function z=bisection(f,lb,ub,eps)
%INPUT
%====================
%f .................... a scalar function
%lb ................... the initial lower bound
%ub ................... the initial upper bound
%eps .................. tolerance parameter
%OUTPUT
%====================
```

## 11.4. 约束最小二乘

对于约束最小二乘问题，注意公式 (11.20) 中给出的标量函数 $f$ 满足 $f(0) > 0$。因此，剩下的就是找到一个满足 $f(u) < 0$ 的点 $u > 0$。为此，我们将从猜测 $u = 1$ 开始，然后进行更新 $u \leftarrow 2u$，直到 $f(u) < 0$。实现这些思想的 MATLAB/Python 函数如下所示。

```matlab
function x_cls=cls(A,b,alpha)
%INPUT
%=================
%A .................... an mxn matrix
%b .................... an m-length vector
%alpha ................ positive scalar
%OUTPUT
%=================
% x_cls ............... an optimal solution of
%                     min{||A*x-b||:||x||^2<=alpha}
d=size(A);
n=d(2);
x_ls=A\b;
if (norm(x_ls)^2<=alpha)
    x_cls=x_ls;
else
    f=@(lam) norm((A'*A+lam*eye(n))\(A'*b))^2-alpha;
    u=1;
    while (f(u)>0)
        u=2*u;
    end
    lam=bisection(f,0,u,1e-7);
    x_cls=(A'*A+lam*eye(n))\(A'*b);
end
```

```python
import numpy as np
import numpy.linalg as la

def cls(A, b, alpha):
    n = A.shape[1]
    x_ls = la.lstsq(A, b)[0]
    if (la.norm(x_ls)**2) <= alpha:
        x_cls = x_ls
    else:
        ATA = A.T @ A
        ATb = A.T @ b
        f = lambda lam : la.norm(la.solve(ATA + lam*np.eye(n),ATb))**2 - alpha
        u=1
        while f(u) > 0:
            u = 2 * u
        lam = bisection(f, 0, u, 1e-7)
        x_cls = la.solve(ATA + lam * np.eye(n),ATb)
    return x_cls
```

例如，假设我们选取 $\mathbf{A}$ 和 $\mathbf{b}$ 为

```matlab
A=[1,2;3,1;2,3];
b=[2;3;4];
```

```python
import numpy as np
import numpy.linalg as la

A = np.array([[1, 2], [3, 1], [2, 3]])
b = np.array([2, 3, 4])
```

最小二乘解及其平方范数可以很容易地求得：

```matlab
x_ls=A\b
norm(x_ls)^2
```

```python
x_ls = la.lstsq(A, b)[0]
print(x_ls)
print(la.norm(x_ls)**2)
```

```
x_ls =
    0.7600
    0.7600

ans =
    1.1552

[0.76 0.76]
1.1552000000000004
```

如果我们使用 `cls` 函数，并选取一个大于 1.1552 的 α，那么显然我们会得到最小二乘解：

```matlab
cls(A,b,1.5)
```

```python
x_cls = cls(A,b,1.5)
print(x_cls)
```

```
ans =
    0.7600
    0.7600

[0.76 0.76]
```

另一方面，选取一个小于 1.1552 的 α 会得到一个不同的解（二分法输出被抑制）：

```matlab
cls(A,b,0.5)
```

```python
x_cls = cls(A,b,0.5)
print(x_cls)
```

```
ans =
    0.5
    0.5

[0.5 0.5]
```

为了双重检查结果，我们可以运行 CVX/CVXPY，

```matlab
cvx_begin
variable x_cvx(2)
minimize(norm(A*x_cvx-b))
norm(x_cvx)<=sqrt(0.5)
cvx_end
```

```python
import cvxpy as cp
x_cp = cp.Variable(2)
obj = cp.Minimize(cp.norm(A @ x_cp - b))
con = [cp.norm(x_cp) <= np.sqrt(0.5)]
prob = cp.Problem(obj,con)
prob.solve()
```

并得到相同的结果：

```matlab
x_cvx
```

```python
print(x_cp.value)
```

```
x_cvx =
    0.5000
    0.5000

[0.5 0.5]
```

### 11.5 ■ 二阶最优性条件

#### 11.5.1 ■ 不等式约束问题的必要条件

我们也可以在一般的非凸情况下建立二阶最优性必要条件。我们将首先陈述并证明不等式约束问题的结果。

定理 11.18（不等式约束问题的二阶必要条件）。考虑问题

$$\min_{\text{s.t.}} f_0(\mathbf{x}) \quad f_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \tag{11.21}$$

其中 $f_0, f_1, \ldots, f_m$ 在 $\mathbb{R}^n$ 上二次连续可微。设 $\mathbf{x}^*$ 是问题 (11.21) 的一个局部最小值点，并假设 $\mathbf{x}^*$ 是正则的，这意味着集合 $\{\nabla f_i(\mathbf{x}^*)\}_{i \in I(\mathbf{x}^*)}$ 是线性无关的，其中

$$I(\mathbf{x}^*) = \{i \in \{1, 2, \ldots, m\} : f_i(\mathbf{x}^*) = 0\}.$$

将拉格朗日函数记为

$$L(\mathbf{x}, \lambda) = f_0(\mathbf{x}) + \sum_{i=1}^m \lambda_i f_i(\mathbf{x}).$$

那么存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 使得

$$\nabla_{\mathbf{x}} L(\mathbf{x}^*, \lambda) = 0,$$

$$\lambda_i f_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, m,$$

并且

$$\mathbf{y}^T \nabla_{\mathbf{xx}}^2 L(\mathbf{x}^*, \lambda) \mathbf{y} = \mathbf{y}^T \left[ \nabla^2 f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(\mathbf{x}^*) \right] \mathbf{y} \geq 0$$

对于所有 $\mathbf{y} \in \Lambda(\mathbf{x}^*)$，其中

$$\Lambda(\mathbf{x}^*) \equiv \{\mathbf{d} \in \mathbb{R}^n : \nabla f_i(\mathbf{x}^*)^T \mathbf{d} = 0, i \in I(\mathbf{x}^*)\}.$$

证明。设 $\mathbf{d} \in D(\mathbf{x}^*)$，其中

$$D(\mathbf{x}^*) = \{\mathbf{d} \in \mathbb{R}^n : \nabla f_i(\mathbf{x}^*)^T \mathbf{d} \leq 0, i \in I(\mathbf{x}^*) \cup \{0\}\}.$$

从这一点开始直到进一步说明，我们将假设 $\mathbf{d}$ 是固定的。设 $\mathbf{z} \in \mathbb{R}^n$，并设 $i \in \{0, 1, 2, \ldots, m\}$。定义

$$\mathbf{x}(t) \equiv \mathbf{x}^* + t\mathbf{d} + \frac{t^2}{2}\mathbf{z}$$

以及一维函数

$$g_i(t) \equiv f_i(\mathbf{x}(t)), \quad i \in I(\mathbf{x}^*) \cup \{0\}.$$

那么

$$g_i'(t) = (\mathbf{d} + t\mathbf{z})^T \nabla f_i(\mathbf{x}(t)),$$

根据二次逼近定理（定理 1.25），我们有

$$g_i(t) = f_i(\mathbf{x}^*) + (\nabla f_i(\mathbf{x}^*)^T \mathbf{d})t + (\mathbf{d}^T \nabla^2 f_i(\mathbf{x}^*) \mathbf{d} + \nabla f_i(\mathbf{x}^*)^T \mathbf{z}) \frac{t^2}{2} + o(t^2). \tag{11.22}$$

因此，对于任何 $i \in I(\mathbf{x}^*) \cup \{0\}$，有两种情况：

1.  $\nabla f_i(\mathbf{x}^*)^T \mathbf{d} < 0$，在这种情况下，对于足够小的 $t > 0$，有 $f_i(\mathbf{x}(t)) < f_i(\mathbf{x}^*)$。
2.  $\nabla f_i(\mathbf{x}^*)^T \mathbf{d} = 0$。在这种情况下，根据 (11.22)，如果 $\nabla f_i(\mathbf{x}^*)^T \mathbf{z} + \mathbf{d}^T \nabla^2 f_i(\mathbf{x}^*) \mathbf{d} < 0$，那么对于足够小的 $t$，有 $f_i(\mathbf{x}(t)) < f_i(\mathbf{x}^*)$。

作为结论，由于 $\mathbf{x}^*$ 是问题 (11.21) 的一个局部最小值点，以下关于 $\mathbf{z}$ 的严格不等式系统（回忆 $\mathbf{d}$ 是固定的）没有解：

$$\nabla f_i(\mathbf{x}^*)^T \mathbf{z} + \mathbf{d}^T \nabla^2 f_i(\mathbf{x}^*) \mathbf{d} < 0, \quad i \in J(\mathbf{x}^*) \cup \{0\}, \tag{11.23}$$

其中

$$J(\mathbf{x}^*) = \{i \in I(\mathbf{x}^*) : \nabla f_i(\mathbf{x}^*)^T \mathbf{d} = 0\}.$$

确实，如果系统 (11.23) 有解，那么对于足够小的 $t$，向量 $\mathbf{x}(t)$ 将是一个满足 $f_0(\mathbf{x}(t)) < f_0(\mathbf{x}^*)$ 的可行解，这与 $\mathbf{x}^*$ 的局部最优性相矛盾。系统 (11.23) 可以写成

$$\mathbf{A}\mathbf{z} < \mathbf{b},$$

其中 $\mathbf{A}$ 是行向量为 $\nabla f_i(\mathbf{x}^*)^T$（$i \in J(\mathbf{x}^*) \cup \{0\}$）的矩阵，$\mathbf{b}$ 是分量为 $-\mathbf{d}^T \nabla^2 f_i(\mathbf{x}^*) \mathbf{d}$（$i \in J(\mathbf{x}^*) \cup \{0\}$）的向量。根据非齐次 Gordan 定理（参见练习 10.5），我们得知存在 $\mathbf{y}$ 使得 $\mathbf{A}^T \mathbf{y} = 0$，$\mathbf{b}^T \mathbf{y} \leq 0$，$\mathbf{y} \geq 0$，$\mathbf{y} \neq 0$，这意味着存在 $0 \leq y_i$（$i \in J(\mathbf{x}^*) \cup \{0\}$），不全为零，使得

$$\sum_{i \in J(\mathbf{x}^*) \cup \{0\}} y_i \nabla f_i(\mathbf{x}^*) = 0 \tag{11.24}$$

以及

$$\sum_{i \in J(\mathbf{x}^*) \cup \{0\}} y_i (-\mathbf{d}^T \nabla^2 f_i(\mathbf{x}^*) \mathbf{d}) \leq 0,$$

即，

$$\mathbf{d}^T \left[ \sum_{i \in J(\mathbf{x}^*) \cup \{0\}} y_i \nabla^2 f_i(\mathbf{x}^*) \right] \mathbf{d} \geq 0.$$

根据 $\mathbf{x}^*$ 的正则性和 (11.24)，我们有 $y_0 > 0$，因此通过定义 $\lambda_i = \frac{y_i}{y_0}$（对于 $i \in J(\mathbf{x}^*)$）和 $\lambda_i = 0$（对于 $i \in I(\mathbf{x}^*) \setminus J(\mathbf{x}^*)$），我们得到

$$\nabla f_0(\mathbf{x}^*) + \sum_{i \in I(\mathbf{x}^*)} \lambda_i \nabla f_i(\mathbf{x}^*) = 0, \tag{11.25}$$

## 11.5. 二阶最优性条件

$i \notin I(\mathbf{x}^*)$，我们得到

$$\nabla f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla f_i(\mathbf{x}^*) = 0,$$
$$\lambda_i f_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, m,$$
$$\mathbf{d}^T \left[ \nabla^2 f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(\mathbf{x}^*) \right] \mathbf{d} \geq 0 \qquad (11.26)$$

对于任意 $\mathbf{d} \in D(\mathbf{x}^*)$。剩下需要证明的是，对于所有 $\mathbf{d} \in \Lambda(\mathbf{x}^*)$，(11.26) 成立。事实上，如果 $\mathbf{d} \in \Lambda(\mathbf{x}^*)$，那么 $\mathbf{d}$ 或 $-\mathbf{d}$ 中有一个属于 $D(\mathbf{x}^*)$。因此，存在某个 $c \in \{-1, 1\}$ 使得 $c\mathbf{d} \in D(\mathbf{x}^*)$，从而有

$$(c\mathbf{d})^T \left[ \nabla^2 f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(\mathbf{x}^*) \right] (c\mathbf{d}) \geq 0,$$

这等价于

$$\mathbf{d}^T \left[ \nabla^2 f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(\mathbf{x}^*) \right] \mathbf{d} \geq 0,$$

于是结论得证。$\square$

#### 11.5.2 等式与不等式约束问题的二阶必要条件

当问题同时包含等式和不等式约束时，可以证明一个类似的结果，下面不加证明地陈述。

**定理 11.19**（等式与不等式约束问题的二阶必要条件）。考虑问题

$$\begin{aligned}
\min \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \\
& h_j(\mathbf{x}) = 0, \quad j = 1, 2, \ldots, p,
\end{aligned} \qquad (11.27)$$

其中 $f, g_1, \ldots, g_m, h_1, \ldots, h_p$ 在 $\mathbb{R}^n$ 上二次连续可微。设 $\mathbf{x}^*$ 是问题 (11.27) 的一个局部极小点，并假设 $\mathbf{x}^*$ 是正则的，即 $\{\nabla g_i(\mathbf{x}^*), \nabla h_j(\mathbf{x}^*), i \in I(\mathbf{x}^*), j = 1, 2, \ldots, p\}$ 线性无关，其中

$$I(\mathbf{x}^*) = \{i \in \{1, 2, \ldots, m\} : g_i(\mathbf{x}^*) = 0\}.$$

那么存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 和 $\mu_1, \mu_2, \ldots, \mu_p \in \mathbb{R}$ 使得

$$\nabla f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla h_j(\mathbf{x}^*) = 0,$$
$$\lambda_i g_i(\mathbf{x}^*) = 0, \quad i = 1, 2, \ldots, m,$$

并且对于所有满足 $\nabla g_i(\mathbf{x}^*)^T \mathbf{d} = 0$（对所有 $i \in I(\mathbf{x}^*)$）和 $\nabla h_j(\mathbf{x}^*)^T \mathbf{d} = 0$（对所有 $j = 1, 2, \ldots, p$）的 $\mathbf{d} \in \mathbb{R}^n$，有

$$\mathbf{d}^T \left[ \nabla^2 f_0(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i \nabla^2 g_i(\mathbf{x}^*) + \sum_{j=1}^p \mu_j \nabla^2 h_j(\mathbf{x}^*) \right] \mathbf{d} \geq 0.$$

#### 示例 11.20

考虑问题

$$\begin{aligned}
\min \quad & (2x_1 - 1)^2 + x_2^2 \\
\text{s.t.} \quad & b(x_1, x_2) \equiv -2x_1 + x_2^2 = 0.
\end{aligned}$$

我们首先注意到，由于该问题是在一个闭集上最小化一个强制性的目标函数，因此最优解确实存在。此外，该问题没有非正则点，因为约束函数 $b$ 的梯度始终不等于零向量。因此，最优解是该问题的 KKT 点之一。该问题的拉格朗日函数为

$$L(x_1, x_2, \mu) = (2x_1 - 1)^2 + x_2^2 + \mu(-2x_1 + x_2^2),$$

KKT 系统为

$$\frac{\partial L}{\partial x_1} = 4(2x_1 - 1) - 2\mu = 0,$$
$$\frac{\partial L}{\partial x_2} = 2x_2 + 2\mu x_2 = 0,$$
$$-2x_1 + x_2^2 = 0.$$

由第二个方程

$$2(1 + \mu)x_2 = 0,$$

因此有两种情况。一种情况是 $x_2 = 0$；那么由第三个方程得 $x_1 = 0$，再由第一个方程得 $\mu = -2$。第二种情况是 $\mu = -1$，那么由第一个方程得 $4(2x_1 - 1) = -2$，即 $x_1 = \frac{1}{4}$，然后 $x_2 = \pm \frac{1}{\sqrt{2}}$。因此我们得到三个 KKT 点：$(x_1, x_2, \mu) = (0, 0, -2), (\frac{1}{4}, \frac{1}{\sqrt{2}}, -1), (\frac{1}{4}, -\frac{1}{\sqrt{2}}, -1)$。

注意

$$\nabla_{xx}^2 L(x_1, x_2, \mu) = \begin{pmatrix} 8 & 0 \\ 0 & 2(1 + \mu) \end{pmatrix}.$$

注意对于点 $(x_1, x_2, \mu) = (\frac{1}{4}, \frac{1}{\sqrt{2}}, -1), (\frac{1}{4}, -\frac{1}{\sqrt{2}}, -1)$，拉格朗日函数的 Hessian 矩阵是半正定的：

$$\nabla_{xx}^2 L(x_1, x_2, \mu) = \begin{pmatrix} 8 & 0 \\ 0 & 0 \end{pmatrix} \succeq 0.$$

因此，这些点满足二阶必要条件。另一方面，对于第一个点 $(0, 0)$，其中 $\mu = -2$，Hessian 矩阵为

$$\nabla_{xx}^2 L(x_1, x_2, \mu) = \begin{pmatrix} 8 & 0 \\ 0 & -2 \end{pmatrix},$$

这不是一个半正定矩阵。为了检查在 $(0, 0)$ 处二阶条件的有效性，注意

$$\nabla b(x_1, x_2) = \begin{pmatrix} -2 \\ 2x_2 \end{pmatrix},$$

因此 $\nabla b(0, 0) = \begin{pmatrix} -2 \\ 0 \end{pmatrix}$。因此我们需要检查对于所有满足 $\nabla b(0, 0)^T \mathbf{d} = 0$ 的 $\mathbf{d}$，是否有

$$\mathbf{d}^T \nabla_{xx}^2 L(x_1, x_2, \mu) \mathbf{d} \geq 0.$$

由于条件 $\nabla b(0,0)^T \mathbf{d} = 0$ 转化为 $d_1 = 0$，我们需要检查对于任意 $d_2$，是否有

$$(0 \quad d_2) \nabla_{\mathbf{x}\mathbf{x}}^2 L(x_1, x_2, \mu) \begin{pmatrix} 0 \\ d_2 \end{pmatrix} \geq 0.$$

然而，上述不等式等价于对于任意 $d_2$，$-2d_2^2 \geq 0$，这当然是不正确的。

结论是 $(0,0)$ 不满足二阶必要条件，因此不能是最优解。最优解必须是 $(\frac{1}{4}, \frac{1}{\sqrt{2}})$ 或 $(\frac{1}{4}, -\frac{1}{\sqrt{2}})$（或两者都是）。由于这些点具有相同的目标函数值，因此它们是该问题的最优解。■

### 11.6 信赖域子问题的最优性条件

在第 8.2.7 节中，我们考虑了信赖域子问题 (TRS)，即在范数约束下最小化一个（可能）非凸的二次函数：

$$(\text{TRS}) \quad \min\{f(\mathbf{x}) \equiv \mathbf{x}^T \mathbf{A} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c : \|\mathbf{x}\|^2 \leq \alpha\},$$

其中 $\mathbf{A} = \mathbf{A}^T \in \mathbb{R}^{n \times n}$，$\mathbf{b} \in \mathbb{R}^n$，$c \in \mathbb{R}$，且 $\alpha \in \mathbb{R}_{++}$。注意这里我们考虑的是第 8.2.7 节中给出模型的轻微扩展，因为范数约束有一个一般的上界，而不是 1。我们已经看到该问题可以重新表述为一个凸优化问题。在本节中，我们将探讨该问题“易解性”的另一个方面：该问题具有必要且充分的最优性条件。我们将展示这些最优性条件可以用来开发一个求解该问题的算法。我们首先陈述必要且充分的条件。

**定理 11.21（问题 (TRS) 的必要且充分条件）。** *向量 $\mathbf{x}^*$ 是问题 (TRS) 的最优解，当且仅当存在 $\lambda^* \geq 0$ 使得*

$$(\mathbf{A} + \lambda^* \mathbf{I})\mathbf{x}^* = -\mathbf{b}, \quad (11.28)$$
$$\|\mathbf{x}^*\|^2 \leq \alpha, \quad (11.29)$$
$$\lambda^*(\|\mathbf{x}^*\|^2 - \alpha) = 0, \quad (11.30)$$
$$\mathbf{A} + \lambda^* \mathbf{I} \succeq 0. \quad (11.31)$$

**证明。** *充分性：* 为证明充分性，我们假设 $\mathbf{x}^*$ 对于某个 $\lambda^* \geq 0$ 满足 (11.28)–(11.31)。定义函数

$$h(\mathbf{x}) = f(\mathbf{x}) + \lambda^*(\|\mathbf{x}\|^2 - \alpha) = \mathbf{x}^T(\mathbf{A} + \lambda^* \mathbf{I})\mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c - \alpha \lambda^*. \quad (11.32)$$

那么由 (11.31) 知 $h$ 是一个凸二次函数。由 (11.28) 可知 $\nabla h(\mathbf{x}^*) = 0$，结合 $h$ 的凸性，这意味着 $\mathbf{x}^*$ 是 $h$ 在 $\mathbb{R}^n$ 上的无约束极小点（见命题 7.8）。设 $\mathbf{x}$ 是一个可行点，即 $\|\mathbf{x}\|^2 \leq \alpha$。那么

$$f(\mathbf{x}) \geq f(\mathbf{x}) + \lambda^*(\|\mathbf{x}\|^2 - \alpha) \quad (\lambda^* \geq 0, \|\mathbf{x}\|^2 - \alpha \leq 0)$$
$$= h(\mathbf{x}) \quad (\text{由 (11.32)})$$
$$\geq h(\mathbf{x}^*) \quad (\mathbf{x}^* \text{ 是 } h \text{ 的极小点})$$
$$= f(\mathbf{x}^*) + \lambda^*(\|\mathbf{x}^*\|^2 - \alpha)$$
$$= f(\mathbf{x}^*) \quad (\text{由 (11.30)})$$

我们已经证明了 $\mathbf{x}^*$ 是该问题的全局最优解。

**必要性：** 为证明必要性，请注意二阶必要最优性条件得到满足，因为 (TRS) 的所有可行点都是正则的。事实上，正则性条件指出，当约束处于激活状态时，即当 $\|\mathbf{x}^*\|^2 = \alpha$ 时，约束的梯度不是零向量；而实际上，由于此时的梯度为 $2\mathbf{x}^*$，它不等于零向量（因为 $\|\mathbf{x}^*\|^2 = \alpha$）。

如果 $\|\mathbf{x}^*\|^2 < \alpha$，那么二阶必要最优性条件（参见定理 11.18）恰好就是 (11.28)-(11.31)。如果 $\|\mathbf{x}^*\|^2 = \alpha$，那么根据二阶必要最优性条件，存在 $\lambda^* \ge 0$ 使得

$$(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{x}^* = -\mathbf{b}, \quad (11.33)$$
$$\|\mathbf{x}^*\|^2 \le \alpha, \quad (11.34)$$
$$\lambda^*(\|\mathbf{x}^*\|^2 - \alpha) = 0, \quad (11.35)$$
$$\mathbf{d}^T(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{d} \ge 0 \quad \text{for all } \mathbf{d} \text{ satisfying } \mathbf{d}^T\mathbf{x}^* = 0. \quad (11.36)$$

剩下需要证明的是，不等式 (11.36) 对于任意 $\mathbf{d}$ 都成立，而不仅仅是对那些与 $\mathbf{x}^*$ 正交的 $\mathbf{d}$。假设相反，存在一个 $\mathbf{d}$ 使得 $\mathbf{d}^T\mathbf{x}^* \ne 0$ 且 $\mathbf{d}^T(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{d} < 0$。考虑点 $\tilde{\mathbf{x}} = \mathbf{x}^* + t\mathbf{d}$，其中 $t = -2\frac{\mathbf{d}^T\mathbf{x}^*}{\|\mathbf{d}\|^2}$。向量 $\tilde{\mathbf{x}}$ 是一个可行点，因为

$$\|\tilde{\mathbf{x}}\|^2 = \|\mathbf{x}^* + t\mathbf{d}\|^2 = \|\mathbf{x}^*\|^2 + 2t\mathbf{d}^T\mathbf{x}^* + t^2\|\mathbf{d}\|^2$$
$$= \|\mathbf{x}^*\|^2 - 4\frac{(\mathbf{d}^T\mathbf{x}^*)^2}{\|\mathbf{d}\|^2} + 4\frac{(\mathbf{d}^T\mathbf{x}^*)^2}{\|\mathbf{d}\|^2}$$
$$= \|\mathbf{x}^*\|^2 \le \alpha.$$

此外，

$$f(\tilde{\mathbf{x}}) = \tilde{\mathbf{x}}^T\mathbf{A}\tilde{\mathbf{x}} + 2\mathbf{b}^T\tilde{\mathbf{x}} + c$$
$$= (\mathbf{x}^* + t\mathbf{d})^T\mathbf{A}(\mathbf{x}^* + t\mathbf{d}) + 2\mathbf{b}^T(\mathbf{x}^* + t\mathbf{d}) + c$$
$$= \underbrace{(\mathbf{x}^*)^T\mathbf{A}\mathbf{x}^* + 2\mathbf{b}^T\mathbf{x}^* + c}_{f(\mathbf{x}^*)} + t^2\mathbf{d}^T\mathbf{A}\mathbf{d} + 2t\mathbf{d}^T(\mathbf{A}\mathbf{x}^* + \mathbf{b})$$
$$= f(\mathbf{x}^*) + t^2\mathbf{d}^T(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{d} + 2t\mathbf{d}^T((\mathbf{A} + \lambda^*\mathbf{I})\mathbf{x}^* + \mathbf{b}) - \lambda^*t\left[t\|\mathbf{d}\|^2 + 2\mathbf{d}^T\mathbf{x}^*\right]$$
$$= f(\mathbf{x}^*) + t^2\mathbf{d}^T(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{d}$$
$$< f(\mathbf{x}^*),$$

这与 $\mathbf{x}^*$ 的最优性相矛盾。$\square$

定理 11.21 可用于构造求解信赖域子问题的算法。我们将做出以下假设，这在文献中相当常见：

$$-\mathbf{b} \notin \text{Range}(\mathbf{A} - \lambda_{\min}(\mathbf{A})\mathbf{I}). \quad (11.37)$$

在此条件下，不可能存在向量 $\mathbf{x}$ 使得 $(\mathbf{A} - \lambda_{\min}(\mathbf{A})\mathbf{I})\mathbf{x} = -\mathbf{b}$。这意味着最优性条件中的乘子 $\lambda^*$ 必须不同于 $-\lambda_{\min}(\mathbf{A})$。条件 (11.37) 被认为是相当温和的，因为矩阵 $\mathbf{A} - \lambda_{\min}(\mathbf{A})\mathbf{I}$ 的值域空间的秩至多为 $n-1$。因此，至少当 $\mathbf{A}$ 和 $\mathbf{b}$ 是由连续随机分布生成时，$-\mathbf{b}$ *不* 在此空间中的概率为 1。

## 11.6. 信赖域子问题的最优性条件

我们将考虑两种情况。

**情况 I：** $\mathbf{A} \succ 0$。由于在此情况下问题是凸的，$\mathbf{x}^*$ 是 (TRS) 的最优解当且仅当存在 $\lambda^* \ge 0$ 使得

$$
(\mathbf{A} + \lambda^*\mathbf{I})\mathbf{x}^* = -\mathbf{b}, \quad \lambda^*(\|\mathbf{x}^*\|^2 - \alpha) = 0, \quad \|\mathbf{x}^*\|^2 \le \alpha.
$$

如果 $\lambda^* = 0$，那么 $\mathbf{A}\mathbf{x}^* = -\mathbf{b}$，因此 $\mathbf{x}^* = -\mathbf{A}^{-1}\mathbf{b}$。这将是最优解当且仅当 $\|\mathbf{A}^{-1}\mathbf{b}\|^2 \le \alpha$。如果 $\lambda^* > 0$，那么 $\|\mathbf{x}^*\|^2 = \alpha$，因此最优解由 $\mathbf{x}^* = -(\mathbf{A} + \lambda^*\mathbf{I})^{-1}\mathbf{b}$ 给出，其中 $\lambda^*$ 是严格递减函数

$$
f(\lambda) = \|(\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{b}\|^2 - \alpha
$$

在 $(0, \infty)$ 上的唯一根。

**情况 II：** $\mathbf{A} \not\succ 0$。在此情况下，条件 (11.31) 结合 $\lambda^*$ 的非负性等同于 $\lambda^* \ge -\lambda_{\min}(\mathbf{A})(\ge 0)$。在假设 (11.37) 下，$\lambda^*$ 不可能等于 $-\lambda_{\min}(\mathbf{A})$，因此我们可以假设 $\lambda^* > -\lambda_{\min}(\mathbf{A})$。特别地，$\lambda^* > 0$，因此我们有 $\|\mathbf{x}^*\|^2 = \alpha$ 以及 $\mathbf{A} + \lambda^*\mathbf{I} \succ 0$。因此，(11.28) 给出

$$
\mathbf{x}^* = -(\mathbf{A} + \lambda^*\mathbf{I})^{-1}\mathbf{b}, \tag{11.38}
$$

从而 $\|\mathbf{x}^*\|^2 = \|(\mathbf{A} + \lambda^*\mathbf{I})^{-1}\mathbf{b}\|^2 = \alpha$。因此，最优解由 (11.38) 给出，其中 $\lambda^*$ 选为严格递减函数 $f(\lambda) = \|(\mathbf{A} + \lambda\mathbf{I})^{-1}\mathbf{b}\|^2 - \alpha$ 在 $(-\lambda_{\min}(\mathbf{A}), \infty)$ 上的唯一根。

下面通过函数 `trs` 给出了在 MATLAB/Python 中实现的求解信赖域子问题的算法。该函数使用二分法来寻找 $\lambda^*$。请注意，该函数利用了当 $\lambda \to -\lambda_{\min}(\mathbf{A})^+$ 时 $f(\lambda) \to \infty$ 的事实，通过取初始下界为 $-\lambda_{\min}(\mathbf{A}) + \epsilon$（其中 $\epsilon > 0$ 为某个小值）。

```matlab
function x_trs=trs(A,b,alpha)
%INPUT
%=================
%A .................... an nxn matrix
%b .................... an n-length vector
%alpha ................ positive scalar
%OUTPUT
%=================
% x_trs ............... an optimal solution of
%                      min{x'*A*x+2b'*x: ||x||^2<=alpha}

n=length(b);
f=@(lam) norm((A+lam*eye(n))\b)^2-alpha;
[L,p]=chol(A,'lower');
% the case when A is positive definite
if (p==0)
    x_naive=-L'\(L\b);
    if(norm(x_naive)^2<=alpha)
        x_trs=x_naive;
    else
        u=1;
        while (f(u)>0)
            u=2*u;
        end
        lam=bisection(f,0,u,1e-7);
        x_trs=-(A+lam*eye(n))\b;
    end
else
%when A is not positive definite
u=max(1,-min(eig(A))+1e-7);
while (f(u)>0)
    u=2*u;
end
lam=bisection(f,-min(eig(A))+1e-7,u,1e-7);
x_trs=-(A+lam*eye(n))\b;
end
```

```python
import numpy as np
import numpy.linalg as la

def trs(A,b,alpha):
    n = len(b)
    f = lambda lam : la.norm(la.solve(A + lam * np.eye(n), b))**2 - alpha
    try:
        L = la.cholesky(A)
        x_naive = -la.solve(L.T, la.solve(L, b))
        if la.norm(x_naive)**2 <= alpha:
            x_trs = x_naive
        else:
            u=1
            while f(u) > 0:
                u = 2 * u
            lam = bisection(f, 0, u, 1e-7)
            x_trs = -la.solve(A + lam * np.eye(n), b)
    except:
        u = 1;
        while f(u) > 0:
            u = 2 * u
        w,v=la.eigh(A)
        lam = bisection(f, -np.min(w) + 1e-7, u, 1e-7)
        x_trs=-la.solve(A + lam * np.eye(n), b)
    return x_trs
```

例如，我们可以使用 MATLAB/Python 函数 `trs` 来求解例 8.16。

```matlab
A=[1,2,3;2,1,4;3,4,3];
b=[0.5;1;-0.5];
x_trs = trs(A, b, 1)

x_trs =
   -0.2300
   -0.7259
    0.6482
```

```python
import numpy as np
import numpy.linalg as la
A = np.array([[1, 2, 3],[2, 1, 4],[3, 4, 3]])
b = np.array([0.5, 1, -0.5])
x_trs = trs(A, b, 1)
print(x_trs)
[-0.23004542 -0.72589654  0.64819228]
```

这当然与例 8.16 中获得的解相同。

### 11.7 • 全最小二乘

给定一个近似线性系统 $Ax \approx b$（$A \in \mathbb{R}^{m \times n}, b \in \mathbb{R}^m$），第 3 章讨论的最小二乘问题可以看作是寻找最小范数扰动的问题线性系统右侧的扰动，使得所得系统是相容的：

$$\min_{\mathbf{w},\mathbf{x}} \quad \|\mathbf{w}\|^2 \quad \text{s.t.} \quad \mathbf{A}\mathbf{x} = \mathbf{b} + \mathbf{w}, \quad \mathbf{w} \in \mathbb{R}^m.$$

这是第3章中给出的最小二乘问题的另一种表述，但两者完全等价，因为将 $\mathbf{w}$ 的表达式（$\mathbf{w} = \mathbf{A}\mathbf{x} - \mathbf{b}$）代入目标函数，即可得到该问题的著名表述，即最小化函数 $\|\mathbf{A}\mathbf{x} - \mathbf{b}\|^2$（定义在 $\mathbb{R}^n$ 上）。最小二乘问题本质上假设右侧是未知的且受噪声影响，而矩阵 $\mathbf{A}$ 是已知且固定的。然而，在许多应用中，矩阵 $\mathbf{A}$ 并非精确已知，也受噪声影响。在这些情况下，考虑一个不同的问题更为合理，即*总体最小二乘问题*，其中寻求找到对右侧向量和矩阵的最小范数扰动，使得所得扰动系统是相容的：

$$\min_{\mathbf{E},\mathbf{w},\mathbf{x}} \quad \|\mathbf{E}\|_F^2 + \|\mathbf{w}\|^2 \quad \text{s.t.} \quad (\mathbf{A} + \mathbf{E})\mathbf{x} = \mathbf{b} + \mathbf{w}, \quad \mathbf{E} \in \mathbb{R}^{m \times n}, \mathbf{w} \in \mathbb{R}^m.$$

注意，这里我们使用 Frobenius 范数作为矩阵范数。问题 (TLS) 不是一个凸问题，因为约束是二次*等式*约束。然而，尽管问题非凸，我们可以使用 KKT 条件来显著简化它，甚至最终求解它。技巧是固定 $\mathbf{x}$，然后针对变量 $\mathbf{E}$ 和 $\mathbf{w}$ 求解问题：

$$\min_{\mathbf{E},\mathbf{w}} \quad \|\mathbf{E}\|_F^2 + \|\mathbf{w}\|^2 \quad \text{s.t.} \quad (\mathbf{A} + \mathbf{E})\mathbf{x} = \mathbf{b} + \mathbf{w}.$$

问题 ($P_{\mathbf{x}}$) 是一个具有线性约束的凸问题，因此 KKT 条件是必要且充分的（定理 10.7）。问题 ($P_{\mathbf{x}}$) 的拉格朗日函数为

$$L(\mathbf{E}, \mathbf{w}, \boldsymbol{\lambda}) = \|\mathbf{E}\|_F^2 + \|\mathbf{w}\|^2 + 2\boldsymbol{\lambda}^T[(\mathbf{A} + \mathbf{E})\mathbf{x} - \mathbf{b} - \mathbf{w}].$$

根据 KKT 条件，($\mathbf{E}, \mathbf{w}$) 是 ($P_{\mathbf{x}}$) 的最优解，当且仅当存在 $\boldsymbol{\lambda} \in \mathbb{R}^m$ 使得

$$2\mathbf{E} + 2\boldsymbol{\lambda}\mathbf{x}^T = 0 \quad (\nabla_{\mathbf{E}}L = 0), \tag{11.39}$$
$$2\mathbf{w} - 2\boldsymbol{\lambda} = 0 \quad (\nabla_{\mathbf{w}}L = 0), \tag{11.40}$$
$$(\mathbf{A} + \mathbf{E})\mathbf{x} = \mathbf{b} + \mathbf{w} \quad (\text{可行性}). \tag{11.41}$$

由 (11.40) 可得 $\boldsymbol{\lambda} = \mathbf{w}$。将其代入 (11.39) 得到

$$\mathbf{E} = -\mathbf{w}\mathbf{x}^T. \tag{11.42}$$

结合 (11.42) 和 (11.41)，我们有 $(\mathbf{A} - \mathbf{w}\mathbf{x}^T)\mathbf{x} = \mathbf{b} + \mathbf{w}$，因此

$$\mathbf{w} = \frac{\mathbf{A}\mathbf{x} - \mathbf{b}}{\|\mathbf{x}\|^2 + 1}, \tag{11.43}$$

进而，将上述结果代入 (11.42)，我们得到

$$\mathbf{E} = -\frac{(\mathbf{A}\mathbf{x} - \mathbf{b})\mathbf{x}^T}{\|\mathbf{x}\|^2 + 1}. \tag{11.44}$$

最后，将 (11.43) 和 (11.44) 代入问题 $(P_x)$ 的目标函数，我们得到问题 $(P_x)$ 的值等于 $\frac{\|Ax-b\|^2}{\|x\|^2+1}$。因此，TLS 问题简化为

$$(TLS') \quad \min_{x \in \mathbb{R}^n} \frac{\|Ax-b\|^2}{\|x\|^2+1}.$$

这样我们就证明了以下结果。

**定理 11.22.** $x$ 是 $(TLS')$ 的最优解，当且仅当 $(x, E, w)$ 是 $(TLS)$ 的最优解，其中 $E = -\frac{(Ax-b)x^T}{\|x\|^2+1}$ 且 $w = \frac{Ax-b}{\|x\|^2+1}$。

新的表述 $(TLS')$ 比原始表述简单得多。然而，目标函数仍然是非凸的，剩下的问题是我们是否能有效地找到这个简化表述的最优解。利用问题的特殊结构，我们将展示实际上可以通过*齐次化*论证来高效地求解该问题。事实上，问题 $(TLS')$ 等价于

$$\min_{x \in \mathbb{R}^n, t \in \mathbb{R}} \left\{ \frac{\|Ax-tb\|^2}{\|x\|^2+t^2} : t=1 \right\},$$

这等同于（记 $y = \binom{x}{t}$）

$$f^* = \min_{y \in \mathbb{R}^{n+1}} \left\{ \frac{y^TBy}{\|y\|^2} : y_{n+1}=1 \right\}, \tag{11.45}$$

其中

$$B = \begin{pmatrix} A^TA & -A^Tb \\ -b^TA & \|b\|^2 \end{pmatrix}.$$

现在，让我们去掉问题 (11.45) 中的约束，考虑以下问题：

$$g^* = \min_{y \in \mathbb{R}^{n+1}} \left\{ \frac{y^TBy}{\|y\|^2} : y \neq 0 \right\}. \tag{11.46}$$

这是一个最小化与矩阵 $B$ 相关的所谓瑞利商（见第 1.4 节）的问题，因此最优解是对应于 $B$ 的最小特征值的向量；参见引理 1.12。当然，得到的解不一定满足约束 $y_{n+1}=1$，但在相当温和的条件下，可以提取问题 (11.45) 的最优解。

**引理 11.23.** 设 $y^*$ 是 (11.46) 的一个最优解，并假设 $y_{n+1}^* \neq 0$。那么 $\tilde{y} = \frac{1}{y_{n+1}^*}y^*$ 是 (11.45) 的一个最优解。

**证明。** 注意，由于 (11.46) 是通过将约束 $y_{n+1}=1$ 替换为 $y \neq 0$ 从 (11.45) 形成的，我们有

$$f^* \geq g^*.$$

然而，$\tilde{y}$ 是问题 (11.45) 的一个可行点（$\tilde{y}_{n+1}=1$），并且我们有

$$\frac{\tilde{y}^TB\tilde{y}}{\|\tilde{y}\|^2} = \frac{\frac{1}{(y_{n+1}^*)^2}(y^*)^TBy^*}{\frac{1}{(y_{n+1}^*)^2}\|y^*\|^2} = \frac{(y^*)^TBy^*}{\|y^*\|^2} = g^*.$$

因此，$\tilde{y}$ 达到了问题 (11.45) 最优值的下界 $g^*$，从而它是 (11.45) 的一个最优解，并且两个问题 (11.45) 和 (11.46) 的最优值因此相同。$\square$

剩下的就是找到一个可计算的条件，在该条件下 $y_{n+1}^* \neq 0$。以下定理给出了这样一个条件，并总结了 TLS 问题的求解方法。

**定理 11.24.** *假设以下条件成立：*
$$\lambda_{\min}(\mathbf{B}) < \lambda_{\min}(\mathbf{A}^T\mathbf{A}), \tag{11.47}$$
*其中*
$$\mathbf{B} = \begin{pmatrix} \mathbf{A}^T\mathbf{A} & -\mathbf{A}^T\mathbf{b} \\ -\mathbf{b}^T\mathbf{A} & \|\mathbf{b}\|^2 \end{pmatrix}.$$
*那么问题 (TLS') 的最优解由 $\frac{1}{y_{n+1}}\mathbf{v}$ 给出，其中 $\mathbf{y} = \begin{pmatrix} \mathbf{v} \\ y_{n+1} \end{pmatrix}$ 是对应于 $\mathbf{B}$ 最小特征值的特征向量。*

*证明。* 根据引理 11.23，我们需要证明的是在条件 (11.47) 下，(11.46) 的一个最优解 $\mathbf{y}^*$ 必须满足 $y_{n+1}^* \neq 0$。假设相反，$y_{n+1}^* = 0$。那么
$$\lambda_{\min}(\mathbf{B}) = \frac{(\mathbf{y}^*)^T\mathbf{B}\mathbf{y}^*}{\|\mathbf{y}^*\|^2} = \frac{\mathbf{v}^T\mathbf{A}^T\mathbf{A}\mathbf{v}}{\|\mathbf{v}\|^2} \geq \lambda_{\min}(\mathbf{A}^T\mathbf{A}),$$
这与 (11.47) 矛盾。$\square$

### 习题

11.1. ($\bullet$) 考虑优化问题
$$(\text{P}) \quad \begin{aligned} \min \quad & x_1 - 4x_2 + x_3 \\ \text{s.t.} \quad & x_1 + 2x_2 + 2x_3 = -2, \\ & x_1^2 + x_2^2 + x_3^2 \leq 1. \end{aligned}$$
(i) 给定问题 (P) 的一个 KKT 点，它是否一定是最优解？
(ii) 使用 KKT 条件找到该问题的最优解。

11.2. 考虑优化问题
$$(\text{P}) \quad \min\{\mathbf{a}^T\mathbf{x} : \mathbf{x}^T\mathbf{Q}\mathbf{x} + 2\mathbf{b}^T\mathbf{x} + c \leq 0\},$$
其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是正定矩阵，$\mathbf{a} (\neq 0), \mathbf{b} \in \mathbb{R}^n$，且 $c \in \mathbb{R}$。
(i) 对于 $\mathbf{Q}, \mathbf{b}, c$ 的哪些值，该问题是可行的？
(ii) 对于 $\mathbf{Q}, \mathbf{b}, c$ 的哪些值，KKT 条件构成全局最优性的必要条件？
(iii) 对于 $\mathbf{Q}, \mathbf{b}, c$ 的哪些值，KKT 条件构成全局最优性的充分条件？
(iv) ($\circ$) 在 (ii) 部分的条件下，使用 KKT 条件找到 (P) 的最优解。

#### 11.3. (●) 考虑优化问题

min $x_1^4 - 2x_2^2 - x_2$
s.t. $x_1^2 + x_2^2 + x_2 \leq 0$.

- (i) 该问题是否为凸问题？
- (ii) 证明该问题存在最优解。
- (iii) 找出所有 KKT 点。对于每个点，判断其是否满足二阶必要条件。
- (iv) 找出该问题的最优解。

#### 11.4. (○) 考虑优化问题

min $x_1^2 - x_2^2 - x_3^2$
s.t. $x_1^4 + x_2^4 + x_3^4 \leq 1$.

- (i) 该问题是否为凸问题？
- (ii) 找出该问题的所有 KKT 点。
- (iii) 找出该问题的最优解。

#### 11.5. 考虑优化问题

min $-2x_1^2 + 2x_2^2 + 4x_1$
s.t. $x_1^2 + x_2^2 - 4 \leq 0$,
$x_1^2 + x_2^2 - 4x_1 + 3 \leq 0$.

- (i) 证明该问题存在最优解。
- (ii) (○) 找出所有 KKT 点。
- (iii) (○) 找出该问题的最优解。

#### 11.6. (○) 使用 KKT 条件找出以下每个问题的最优解：

(i)

min $3x_1^2 + x_2^2$
s.t. $x_1 - x_2 + 8 \leq 0$,
$x_2 \geq 0$.

(ii)

min $3x_1^2 + x_2^2$
s.t. $3x_1^2 + x_2^2 + x_1 + x_2 + 0.1 \leq 0$,
$x_2 + 10 \geq 0$.

(iii)

min $2x_1 + x_2$
s.t. $4x_1^2 + x_2^2 - 2 \leq 0$,
$4x_1 + x_2 + 3 \leq 0$.

(iv)

min $x_1^3 + x_2^3$
s.t. $x_1^2 + x_2^2 \leq 1$.

(v)

min $x_1^4 - x_2^2$
s.t. $x_1^2 + x_2^2 \leq 1$,
$2x_2 + 1 \leq 0$.

(vi)

min $x_1x_2$
s.t. $x_1^2 + x_2^2 \leq 1$,
$x_1 + x_2 \geq 1$.

#### 11.7. (●) 考虑问题

min $x_1$
s.t. $(x_1 - 3)^2 + (x_2 - 2)^2 \geq 13$,
$(x_1 - 4)^2 + x_2^2 \leq 16$.

- (a) 找出该问题的所有不规则点（如果存在）。
- (b) 找出该问题的所有 KKT 点。
- (c) 找出该问题的最优解。

#### 11.8. (○) 考虑问题

max $(x_1 + 1)^2 + (x_2 + 1)^2$
s.t. $-x_1^2 - x_2^2 \geq -2$
$x_2 \leq 1$.

- (a) 无需解题，判断以下说法的真假：该问题的任何全局最优解都必须满足 KKT 条件。
- (b) 找出该问题的所有 KKT 点。
- (c) 找出该问题的一个最优解。

#### 11.9. (○) 设 $a > 0$。找出以下问题的所有最优解

max $\{x_1x_2x_3 : a^2x_1^2 + x_2^2 + x_3^2 \leq 1\}$.

## 11.10. (i) 找出向量 $\mathbf{y} \in \mathbb{R}^3$ 在集合

$C = \{\mathbf{x} \in \mathbb{R}^3 : x_1^2 + 2x_2^2 + 3x_3^2 \leq 1\}$

上的正交投影公式。

该公式应依赖于一个单一参数，该参数是某个严格递减一维函数的根。

(ii) 编写一个 MATLAB/Python 函数，其输入是一个三维向量，输出是该输入在 $C$ 上的正交投影。

(iii) (○) 使用 (ii) 中的代码，找出点 $(3, 1, 4)^T$ 在 $C$ 上的正交投影。

#### 11.11. 考虑优化问题

min $2x_1x_2 + \frac{1}{2}x_3^2$
(P) s.t. $2x_1x_3 + \frac{1}{2}x_2^2 \leq 0$,
$2x_2x_3 + \frac{1}{2}x_1^2 \leq 0$.

- (i) 证明问题 (P) 的最优解为 $\mathbf{x}^* = (0, 0, 0)^T$。
- (ii) 证明 $\mathbf{x}^*$ 不满足二阶最优性必要条件。

#### 11.12. ($ullet$) 考虑问题

$$
\begin{aligned}
(\mathrm{P}) \quad & \min \quad x_1 x_3 - x_3^2 - x_2 x_3 + x_1 - x_2 - x_3 \\
& \text { s.t. } \quad -x_1 + x_2 + 2 x_3 = 3.
\end{aligned}
$$

- (a) 该问题是否为凸问题？
- (b) 找出该问题的所有 KKT 点。
- (c) 在 (b) 中得到的点中，找出满足二阶必要条件的点。
- (d) 该问题是否存在全局最小值点？如果存在，找出所有全局最小值点。

#### 11.13. 考虑问题

$$
\begin{aligned}
& \max \quad x_1^3 + x_2^3 + x_3^3 \\
& \text { s.t. } \quad x_1^2 + x_2^2 + x_3^2 = 1.
\end{aligned}
$$

- (a) 该问题是否为凸问题？
- (b) 证明该问题的所有局部最大值点也都是 KKT 点。
- (c) ($\circ$) 找出该问题的所有 KKT 点。
- (d) ($\circ$) 找出该问题的所有最优解。

## 11.14. ($\circ$) 考虑优化问题

$$
\min _{x_1, x_2}\left\{x_1^2+\frac{1}{4} x_2^2: -x_1^2+a x_2+2 a \leq 0\right\},
$$

其中 $a>0$ 是给定参数。

- (a) 该问题是否为凸问题？
- (b) 找出该问题的所有 KKT 点（表示为 $a$ 的函数）。
- (c) 在 (b) 中得到的点中，找出满足二阶必要条件的点。
- (d) 该问题是否存在全局最小值点？如果存在，找出所有全局最小值点。

#### 11.15. 考虑凸优化问题

$$
(\mathrm{P}) \quad \begin{array}{ll}
\min & f_0(\mathbf{x}) \\
\text { s.t. } & f_i(\mathbf{x}) \leq 0, \quad i=1,2, \ldots, m,
\end{array}
$$

其中 $f_0$ 是连续可微的凸函数，$f_1, f_2, \ldots, f_m$ 是连续可微的严格凸函数。设 $\mathbf{x}^*$ 是 (P) 的一个可行解。假设满足以下条件：存在 $y_i \geq 0, i \in\{0\} \cup I\left(\mathbf{x}^*\right)$，它们不全为零，使得

$$
y_0 \nabla f_0\left(\mathbf{x}^*\right)+\sum_{i \in I\left(\mathbf{x}^*\right)} y_i \nabla f_i\left(\mathbf{x}^*\right)=0.
$$

证明 $\mathbf{x}^*$ 是 (P) 的一个最优解。

#### 11.16. 考虑优化问题

$$
\begin{aligned}
\min \quad & \mathbf{c}^T \mathbf{x} \\
\text{s.t.} \quad & f_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m,
\end{aligned}
$$

其中 $\mathbf{c} \neq 0$ 且 $f_1, f_2, \ldots, f_m$ 在 $\mathbb{R}^n$ 上连续。证明如果 $\mathbf{x}^*$ 是该问题的一个局部最小值点，则 $I(\mathbf{x}^*) \neq \emptyset$。

#### 11.17. 考虑问题

$$
\min_{\mathbf{x} \in \mathbb{R}^n} \max_{i=1,2,\ldots,m} f_i(\mathbf{x}),
$$

其中 $f_1, f_2, \ldots, f_m : \mathbb{R}^n \to \mathbb{R}$ 是连续可微函数。假设 $\mathbf{x}^*$ 是该问题的一个全局最小值点。证明存在向量 $\lambda \in \mathbb{R}^m_+$ 使得

$$
\sum_{i=1}^m \lambda_i \nabla f_i(\mathbf{x}^*) = 0,
$$

$$
\sum_{i=1}^m \lambda_i = 1,
$$

$$
\lambda_i = 0 \text{ 如果 } f_i(\mathbf{x}^*) < \max\{f_1(\mathbf{x}^*), f_2(\mathbf{x}^*), \ldots, f_m(\mathbf{x}^*)\}.
$$

#### 11.18. 考虑 QCQP 问题

$$
\begin{aligned}
(\text{QCQP}) \quad \min \quad & \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} \\
\text{s.t.} \quad & \mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i \leq 0, \quad i = 1, 2, \ldots, m,
\end{aligned}
$$

其中 $\mathbf{A}_0, \mathbf{A}_1, \ldots, \mathbf{A}_m \in \mathbb{R}^{n \times n}$ 是对称矩阵，$\mathbf{b}_0, \mathbf{b}_1, \ldots, \mathbf{b}_m \in \mathbb{R}^n$，且 $c_1, c_2, \ldots, c_m \in \mathbb{R}$。假设 $\mathbf{x}^*$ 满足以下条件：存在 $\lambda_1, \lambda_2, \ldots, \lambda_m \geq 0$ 使得

$$
\left(\mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i\right) \mathbf{x}^* + \left(\mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i\right) = 0,
$$

$$
\lambda_i \left[(\mathbf{x}^*)^T \mathbf{A}_i (\mathbf{x}^*) + 2\mathbf{b}_i^T \mathbf{x}^* + c_i\right] = 0, \quad i = 1, 2, \ldots, m,
$$

$$
(\mathbf{x}^*)^T \mathbf{A}_i (\mathbf{x}^*) + 2\mathbf{b}_i^T \mathbf{x}^* + c_i \leq 0, \quad i = 1, 2, \ldots, m,
$$

$$
\mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \succeq 0.
$$

证明 $\mathbf{x}^*$ 是 (QCQP) 的一个最优解。

### 精选问题的完整解答与最终答案

## 11.1. (i) 答案是肯定的——任何满足 KKT 条件的点都必须是该问题的最优解，因为该问题是凸问题（参见定理 11.12）。要证明该问题的凸性，注意它包含一个线性函数的最小化，这显然是凸的。约束条件是凸的，因为第一个是线性的，第二个是凸的，因为其对应的函数 $f(x_1, x_2, x_3) = x_1^2 + x_2^2 + x_3^2 - 1$ 是一个二次函数，其关联矩阵是正定的（$\mathbf{I}_3$）。

(ii) 该问题的拉格朗日函数为（$\lambda_1 \in \mathbb{R}, \lambda_2 \geq 0$）

$L(x_1, x_2, x_3) = x_1 - 4x_2 + x_3 + \lambda_1(x_1 + 2x_2 + 2x_3 + 2) + \lambda_2(x_1^2 + x_2^2 + x_3^2 - 1)$.

因此 KKT 条件为

$$
\begin{aligned}
1 + \lambda_1 + 2\lambda_2 x_1 &= 0, \\
-4 + 2\lambda_1 + 2\lambda_2 x_2 &= 0, \\
1 + 2\lambda_1 + 2\lambda_2 x_3 &= 0, \\
x_1 + 2x_2 + 2x_3 &= -2, \\
x_1^2 + x_2^2 + x_3^2 &\leq 1, \\
\lambda_2 &\geq 0, \\
\lambda_2(x_1^2 + x_2^2 + x_3^2 - 1) &= 0.
\end{aligned}
$$

我们首先注意到 $\lambda_2$ 必须为正，因为否则，如果 $\lambda_2 = 0$，那么由前两个方程可得 $1 + \lambda_1 = 0$ 和 $-4 + 2\lambda_1 = 0$，这显然是不可能的。因此，由于 $\lambda_2 > 0$，那么根据互补松弛条件（KKT 系统中的最后一个方程）我们有

$$
x_1^2 + x_2^2 + x_3^2 = 1. \tag{11.48}
$$

将第一个 KKT 方程加上第二个方程的两倍和第三个方程的两倍，并利用关系式 $x_1 + 2x_2 + 2x_3 = -2$，可得

$$
-5 + 9\lambda_1 - 4\lambda_2 = 0,
$$

因此

$$
\lambda_2 = \frac{-5 + 9\lambda_1}{4}.
$$

因此，利用 KKT 条件中的前三个方程，我们得到

$$
x_1 = 2\frac{1 + \lambda_1}{5 - 9\lambda_1}, x_2 = 2\frac{-4 + 2\lambda_1}{5 - 9\lambda_1}, x_3 = 2\frac{1 + 2\lambda_1}{5 - 9\lambda_1}. \tag{11.49}
$$

将上述表达式代入 (11.48)，我们得到

$$
\frac{4}{(5 - 9\lambda_1)^2} \left[ (1 + \lambda_1)^2 + (-4 + 2\lambda_1)^2 + (1 + 2\lambda_1)^2 \right] = 1, \tag{11.50}
$$

这等价于 $45\lambda_1^2 - 50\lambda_1 - 47 = 0$。该方程的两个根为 $\lambda_1 = 1.718778, -0.607667$。负根对应于负的 $\lambda_2$，因此不合格。因此我们得到 $\lambda_1 = 1.718778$，从而通过将 $\lambda_1$ 的值代入 (11.49) 可以得到该问题的最优解，即最优解为 $(x_1, x_2, x_3) = (-0.5194, 0.1074, -0.8478)$。

## 11.2. (iv) 最优解为 $\mathbf{x}^* = -\mathbf{Q}^{-1}(\mathbf{b} + \alpha\mathbf{a})$，其中 $\alpha = \sqrt{\frac{\mathbf{b}^T\mathbf{Q}^{-1}\mathbf{b} - c}{\mathbf{a}^T\mathbf{Q}^{-1}\mathbf{a}}}$。

#### 11.3. (i) 该问题不是凸问题，因为目标函数是非凸的。事实上，目标函数的海森矩阵为

$$
\begin{pmatrix} 12x_1^2 & 0 \\ 0 & -4 \end{pmatrix},
$$

由于其对角线上的负元素 $(-4)$，它不是半正定的。

## 11.4. (i) 否。(ii) 九个KKT点：$(0,0,0), (0,0,\pm 1), (0,\pm 1,0), (0,\pm \sqrt{0.5}, \pm \sqrt{0.5})$。

(iii) 四个最优解：$(0, \pm \sqrt{0.5}, \pm \sqrt{0.5})$。

#### 11.5. (ii) 两个KKT点：$(1,0)$ 和 $(2,0)$。(iii) 最优解：$(2,0)$。

#### 11.6. (i) $(-2,6)$。(ii) $(-0.02722, 0.08167)$。(iii) $(-0.5, -1)$。(iv) $(0,-1), (-1,0)$。(v) $(0,-1)$。(vi) $(0,1), (1,0)$。

#### 11.7 (a) 为找出所有不规则点，我们考虑几种情况。

**情况 I：** 仅第一个约束是起作用的。在此设定下，不规则点的要求是第一个约束的梯度，即 $2\begin{pmatrix} x_1 - 3 \\ x_2 - 2 \end{pmatrix}$，为零向量，这意味着 $x_1 = 3, x_2 = 2$，但 $(x_1, x_2) = (3,2)$ 不是问题的可行点（不满足第一个约束）。

**情况 II：** 仅第二个约束是起作用的。在此设定下，不规则点应满足约束 $2\begin{pmatrix} x_1 - 4 \\ x_2 \end{pmatrix}$ 的梯度为零向量，即 $x_1 = 4, x_2 = 0$，但 $(x_1, x_2) = (4,0)$ 不是问题的可行点（不满足第一个约束）。

**情况 III：** 两个约束都是起作用的，这意味着

$(x_1 - 3)^2 + (x_2 - 2)^2 = 13,$
$(x_1 - 4)^2 + x_2^2 = 16.$

上述方程组的两个解是 $(x_1, x_2) = (0,0)$ 和 $(x_1, x_2) = (6.4, 3.2)$。在 $(x_1, x_2) = (0,0)$ 处，约束的梯度集（乘以2之前）是线性无关集

$\left\{ \begin{pmatrix} x_1 - 3 \\ x_2 - 2 \end{pmatrix}, \begin{pmatrix} x_1 - 4 \\ x_2 \end{pmatrix} \right\} = \left\{ \begin{pmatrix} -3 \\ -2 \end{pmatrix}, \begin{pmatrix} -4 \\ 0 \end{pmatrix} \right\},$

这表明 $(x_1, x_2) = (0,0)$ 不是不规则点。类似地，$(x_1, x_2) = (6.4, 3.2)$ 也不是不规则点，因为该点处约束的梯度集是 $\left\{ \begin{pmatrix} 3.4 \\ 1.2 \end{pmatrix}, \begin{pmatrix} 2.4 \\ 3.2 \end{pmatrix} \right\}$，它是线性无关的。

结论是该问题没有任何不规则点。

(b) 问题的拉格朗日函数是（$\lambda_1, \lambda_2 \geq 0$ 是两个非负乘子）：

KKT条件是

$$\frac{\partial L}{\partial x_1} = 1 - 2\lambda_1(x_1 - 3) + 2\lambda_2(x_1 - 4) = 0,$$
$$\frac{\partial L}{\partial x_2} = -2\lambda_1(x_2 - 2) + 2\lambda_2 x_2 = 0,$$
$$\lambda_1[(x_1 - 3)^2 + (x_2 - 2)^2 - 13] = 0,$$
$$\lambda_2[(x_1 - 4)^2 + x_2^2 - 16] = 0,$$
$$(x_1 - 3)^2 + (x_2 - 2)^2 \geq 13,$$
$$(x_1 - 4)^2 + x_2^2 \leq 16,$$
$$\lambda_1, \lambda_2 \geq 0.$$

为找出所有KKT点，我们将考虑几种情况。

**情况 I：** $\lambda_1 = \lambda_2 = 0$。在此情况下，KKT系统中的第一个方程变为不可能的方程 $1 = 0$。

**情况 II：** $\lambda_1 > 0, \lambda_2 > 0$。在此情况下，根据互补松弛条件，我们得到方程组

$$(x_1 - 3)^2 + (x_2 - 2)^2 = 13,$$
$$(x_1 - 4)^2 + x_2^2 = 16,$$

根据(c)部分，其解为 $(0,0), (6.4, 3.2)$。将 $(x_1, x_2) = (0,0)$ 代入KKT系统的第二个方程，我们得到 $4\lambda_1 = 0$，这在假设 $\lambda_1 > 0$ 下是不可能的。将 $(x_1, x_2) = (6.4, 3.2)$ 代入KKT系统的前两个方程，我们得到方程组

$$1 - 6.8\lambda_1 + 4.8\lambda_2 = 0,$$
$$-2.4\lambda_1 + 6.4\lambda_2 = 0,$$

其解为正向量 $(\lambda_1, \lambda_2) = (\frac{1}{5}, \frac{3}{40})$。因此，$(x_1, x_2) = (6.4, 3.2)$ 是问题的一个KKT点。

**情况 III：** $\lambda_1 > 0, \lambda_2 = 0$。根据互补松弛条件，

$$(x_1 - 3)^2 + (x_2 - 2)^2 = 13. \tag{11.52}$$

此外，将 $\lambda_2 = 0$ 代入KKT系统的前两个方程，我们得到 $1 - 2\lambda_1(x_1 - 3) = 0, -2\lambda_1(x_2 - 2) = 0$，这意味着 $x_1 = \frac{1}{2\lambda_1} + 3, x_2 = 2$。将这些值代入 (11.52)，我们得到 $\frac{1}{4\lambda_1^2} = 13$，这意味着 $\lambda_1 = \frac{1}{\sqrt{52}}$，因此我们得到了KKT点 $(x_1, x_2) = (3 + \sqrt{13}, 2)$，其对应的乘子为 $(\lambda_1, \lambda_2) = (\frac{1}{\sqrt{52}}, 0)$。

**情况 IV：** $\lambda_1 = 0, \lambda_2 > 0$。根据互补松弛条件，

$$(x_1 - 4)^2 + x_2^2 = 16. \tag{11.53}$$

将 $\lambda_1 = 0$ 代入KKT系统的前两个方程，我们得到 $1 + 2\lambda_2(x_1 - 4) = 0, 2\lambda_2 x_2 = 0$，这意味着 $x_1 = -\frac{1}{2\lambda_2} + 4, x_2 = 0$。将这些值代入 (11.53)，我们得到 $\frac{1}{4\lambda_2^2} = 16$，这意味着 $\lambda_2 = \frac{1}{8}$，因此我们得到了KKT点 $(x_1, x_2) = (0, 0)$，其对应的乘子为 $(\lambda_1, \lambda_2) = (0, \frac{1}{8})$。

(ii) 可行集是非空且紧致的，因为它可以重写为

$\{(x_1, x_2) : x_1^2 + (x_2 + 0.5)^2 \leq 0.25\}$，

即，一个中心为 $(0, -0.5)$、半径为 $0.5$ 的闭球。因此，由于问题是在一个非空紧致集上最小化一个连续函数，根据魏尔斯特拉斯定理，它存在一个最优解。

(iii) 问题的拉格朗日函数是

$L(x_1, x_2, \lambda) = x_1^4 - 2x_2^2 - x_2 + \lambda(x_1^2 + x_2^2 + x_2) = x_1^4 + \lambda x_1^2 + (\lambda - 2)x_2^2 + (\lambda - 1)x_2$

KKT条件是

$4x_1^3 + 2\lambda x_1 = 0,$
$2(\lambda - 2)x_2 + \lambda - 1 = 0,$
$x_1^2 + x_2^2 + x_2 \leq 0,$
$\lambda \geq 0,$
$\lambda(x_1^2 + x_2^2 + x_2) = 0.$

如果 $\lambda = 0$，那么根据KKT系统的前两个方程，$x_1 = 0$ 且 $-4x_2 = 1$，这意味着 $(x_1, x_2) = (0, -\frac{1}{4})$ 是一个KKT点（对应的乘子为 $\lambda = 0$）。如果 $\lambda > 0$，那么根据互补松弛条件，我们有

$x_1^2 + x_2^2 + x_2 = 0.$

此外，根据第一个KKT方程，我们有

$x_1(2x_1^2 + \lambda) = 0,$

根据 $\lambda$ 的正性，这意味着 $x_1 = 0$，因此根据 (11.51)，$x_2$ 等于 $0$ 或 $-1$。因此我们得到了两个额外的KKT点：$(0, 0)$，乘子为 $\lambda = 1$（根据第二个KKT条件）；以及 $(0, -1)$，乘子为 $\lambda = 3$。总结一下，三个KKT点及其对应的乘子是

$(0, -\frac{1}{4}, 0), (0, 0, 1), (0, -1, 3).$

我们现在将检查每个点是否满足二阶必要条件。拉格朗日函数的海森矩阵是

$\begin{pmatrix} 12x_1^2 + 2\lambda & 0 \\ 0 & 2(\lambda - 2) \end{pmatrix}$。

当 $\lambda \geq 2$ 时，上述矩阵是半正定的，因此显然点 $(x_1, x_2, \lambda) = (0, -1, 3)$ 满足二阶必要条件。由于点 $(x_1, x_2, \lambda) = (0, -\frac{1}{4}, 0)$ 严格满足约束，因此在这种情况下，二阶必要条件意味着拉格朗日函数的海森矩阵是半正定的。然而，这里并非如此，因为 $\lambda = 0$。约束在点 $(x_1, x_2, \lambda) = (0, 0, 1)$ 处是起作用的，该点处约束的梯度是 $\begin{pmatrix} 2x_1 \\ 2x_2 + 1 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$。我们现在需要检查对于所有满足 $\mathbf{d}^T \begin{pmatrix} 0 \\ 1 \end{pmatrix} = 0$ 的 $\mathbf{d}$，即 $d_2 = 0$，是否满足

$\mathbf{d}^T \begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix} \mathbf{d} \geq 0$

。因此，问题在于

$(d_1, 0) \begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix} \begin{pmatrix} d_1 \\ 0 \end{pmatrix} = 2d_1^2 \geq 0,$

这显然是成立的。总结一下，在三个KKT点中，$(0,0)$ 和 $(0,-1)$ 也满足二阶必要条件。点 $(0, -\frac{1}{4})$ 是一个不满足二阶条件的KKT点。

(iv) 最优解的候选点是那些同时满足二阶必要条件的KKT点和不规则点（如果存在的话）。对于只有一个约束的问题，不规则点是指约束起作用且约束梯度为零向量的点。约束的梯度是 $\begin{pmatrix} 2x_1 \\ 2x_2 + 1 \end{pmatrix}$，当且仅当 $x_1 = 0, x_2 = -\frac{1}{2}$ 时等于零向量。然而，该点严格满足约束，因此不存在不规则点。因此，最优解要么是 $(0,0)$，要么是 $(0,-1)$。由于目标函数对应的值分别为 $0$ 和 $-1$，因此最优解是 $(x_1, x_2) = (0, -1)$。

总结来说，该问题存在三个KKT点：$(0,0),(3+\sqrt{13},2),(6.4,3.2)$。
(c) 首先注意到，由于该问题是在一个非空紧集上最小化一个连续函数，因此最优解必然存在。此外，根据(a)部分，不存在不规则点，因此最优解必然是目标值最低的KKT点，从而$(x_1,x_2) = (0,0)$是该问题的最优解。

11.8. (a) 正确。 (b) $(-1,-1),(1,1),(-1,1)$。 (c) $(1,1)$。

11.9. $\left(\frac{1}{\sqrt{3a}},\frac{1}{\sqrt{3}},\frac{1}{\sqrt{3}}\right),\left(-\frac{1}{\sqrt{3a}},-\frac{1}{\sqrt{3}},\frac{1}{\sqrt{3}}\right),\left(\frac{1}{\sqrt{3a}},-\frac{1}{\sqrt{3}},-\frac{1}{\sqrt{3}}\right),\left(-\frac{1}{\sqrt{3a}},\frac{1}{\sqrt{3}},-\frac{1}{\sqrt{3}}\right)$。

11.10. (iii) $(0.7230,0.1370,0.3828)^T$。

11.12. (a) 目标函数是一个二次函数，其关联矩阵为

$$\begin{pmatrix} 0 & 0 & 0.5 \\ 0 & 0 & -0.5 \\ 0.5 & -0.5 & -1 \end{pmatrix}.$$

上述矩阵是不定的，因为

$$\begin{pmatrix} 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & 0 & 0.5 \\ 0 & 0 & -0.5 \\ 0.5 & -0.5 & -1 \end{pmatrix} \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = -1 < 0,$$
$$\begin{pmatrix} 0 & -2 & 1 \end{pmatrix} \begin{pmatrix} 0 & 0 & 0.5 \\ 0 & 0 & -0.5 \\ 0.5 & -0.5 & -1 \end{pmatrix} \begin{pmatrix} 0 \\ -2 \\ 1 \end{pmatrix} = 1 > 0.$$

因此，该问题是非凸的。
(b) 该问题的拉格朗日函数为

$$L(x_1,x_2,x_3;\lambda) = x_1x_3 - x_3^2 - x_2x_3 + x_1 - x_2 - x_3 + \lambda(-x_1 + x_2 + 2x_3 - 3).$$

因此，KKT系统为

$$\frac{\partial L}{\partial x_1} = x_3 + 1 - \lambda = 0,$$
$$\frac{\partial L}{\partial x_2} = -x_3 - 1 + \lambda = 0,$$
$$\frac{\partial L}{\partial x_3} = x_1 - 2x_3 - x_2 - 1 + 2\lambda = 0,$$
$$-x_1 + x_2 + 2x_3 = 3.$$

第一个和第二个方程是相同的，因此实际上系统为

$$x_3 = \lambda - 1,$$
$$x_1 - x_2 - 2x_3 = -2\lambda + 1,$$
$$-x_1 + x_2 + 2x_3 = 3.$$

将最后两个方程相加，我们得到 $-2\lambda + 4 = 0$，这意味着 $\lambda = 2$，因此，由第一个方程得 $x_3 = 1$。由第三个（或等价地，由第二个）方程，我们得到 $x_1 - x_2 = 2x_3 - 3 = -1$。因此，KKT点的集合为

$$\{(x_1,x_2,x_3,\lambda) = (\alpha,\alpha+1,1,2) : \alpha \in \mathbb{R}\}.$$

(c) (b)部分中的所有点都满足二阶必要条件。为证明这一点，取 $\mathbf{d} \in \mathbb{R}^3$ 使得

$$ (*) \quad -d_1 + d_2 + 2d_3 = 0. $$

则

$$ \mathbf{d}^T \begin{pmatrix} 0 & 0 & 0.5 \\ 0 & 0 & -0.5 \\ 0.5 & -0.5 & -1 \end{pmatrix} \mathbf{d} = d_1 d_3 - d_2 d_3 - d_3^2 = d_3(d_1 - d_2) - d_3^2 \stackrel{(*)}{=} 2d_3^2 - d_3^2 = d_3^2 \geq 0. $$

(d) 所有KKT点都是该问题的全局极小点，因为利用关系式 $x_1 - x_2 = 2x_3 - 3$，我们可以将目标函数 $f$ 写为

$$ f(x_1, x_2, x_3) = x_3(x_1 - x_2) - x_3^2 + x_1 - x_2 - x_3 = x_3(2x_3 - 3) - x_3^2 + 2x_3 - 3 - x_3 = x_3^2 - 2x_3 - 3, $$

而上述关于 $x_3$ 的函数的极小点是 $x_3 = 1$，对应的极小值为 $-4$。这意味着所有满足 $x_3 = 1, x_1 - x_2 = -1$ 的点构成了该问题的全局极小点集，而这恰好就是KKT点的集合。

11.13. (c) 14个KKT点：$(\pm 1, 0, 0), (0, \pm 1, 0), (0, 0, \pm 1), \pm(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0), \pm(\frac{1}{\sqrt{2}}, 0, \frac{1}{\sqrt{2}}), \pm(0, \frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$，以及 $\pm(\frac{1}{\sqrt{3}}, \frac{1}{\sqrt{3}}, \frac{1}{\sqrt{3}})$。

(d) $(1, 0, 0), (0, 1, 0), (0, 0, 1)$。

11.14. (a) 该问题是非凸的。

(b) 如果 $a < 1$，KKT点为 $(\sqrt{2(a - a^2)}, -2a), (-\sqrt{2(a - a^2)}, -2a), (0, -2)$。如果 $a \geq 1$，唯一的KKT点是 $(0, -2)$。

(c) 如果 $a < 1$，满足二阶必要最优性条件的点是 $(\sqrt{2(a - a^2)}, -2a), (-\sqrt{2(a - a^2)}, -2a)$。如果 $a \geq 1$，唯一满足二阶KKT条件的点是 $(0, -2)$。

(d) 该问题存在全局极小点。如果 $a < 1$，全局极小点是 $(\sqrt{2(a - a^2)}, -2a), (-\sqrt{2(a - a^2)}, -2a), (0, -2)$。如果 $a \geq 1$，全局极小点是 $(0, -2)$。

## 第12章
对偶性

### 12.1 动机与定义

对偶问题（我们稍后将正式定义）可以被看作是寻找给定优化问题界限的一种方法。我们从一个例子开始。

例12.1. 考虑问题

(P) $\min \quad x_1^2 + x_2^2 + 2x_1$
$\quad$ s.t. $\quad x_1 + x_2 = 0$.

问题(P)当然不是一个难题，可以通过消去 $x_2$（利用关系 $x_2 = -x_1$）将其转化为一维问题来求解，从而将目标函数转化为 $2x_1^2 + 2x_1$。该函数的（无约束）极小点是 $x_1 = -\frac{1}{2}$，因此最优解是 $(-\frac{1}{2}, \frac{1}{2})$，对应的最优值为 $f^* = -\frac{1}{2}$。

我们希望进行的理论练习是通过求解无约束问题来寻找问题值的下界。例如，通过消去唯一约束得到的无约束问题是

(P$_0$) $\min x_1^2 + x_2^2 + 2x_1$.

(P$_0$)的最优值是(P)最优值的一个下界。我们可以用以下符号表示这一事实：

val(P$_0$) $\leq$ val(P).

凸问题(P$_0$)的最优解在驻点 $x_1 = -1, x_2 = 0$ 处达到，对应的最优值为 $-1$（这确实是 $f^*$ 的一个下界）。

为了找到其他下界，我们使用以下技巧。取一个实数 $\mu$，并考虑以下问题，它与问题(P)等价：

$\min \quad x_1^2 + x_2^2 + 2x_1 + \mu(x_1 + x_2)$
$\quad$ s.t. $\quad x_1 + x_2 = 0$.

(12.1)

我们有，对于所有 $\mu \in \mathbb{R}$
$$\text{val}(\mathbb{P}_\mu) \leq \text{val}(\mathbb{P}).$$

$(\mathbb{P}_\mu)$的最优解在驻点 $(x_1, x_2) = (-1 - \frac{\mu}{2}, -\frac{\mu}{2})$ 处达到，对应的最优值（我们记为 $q(\mu)$）是

$$q(\mu) \equiv \text{val}(\mathbb{P}_\mu) = \left(-1 - \frac{\mu}{2}\right)^2 + \left(-\frac{\mu}{2}\right)^2 + 2\left(-1 - \frac{\mu}{2}\right) + \mu(-1 - \mu) = -\frac{\mu^2}{2} - \mu - 1.$$

例如，$q(0) = -1$ 是由 $(\mathbb{P}_0)$ 得到的下界。最让我们感兴趣的是通过此技术获得的最佳（即最大的）下界。最佳下界是以下问题的解

$$(\text{D}) \quad \max\{q(\mu) : \mu \in \mathbb{R}\}.$$

这个问题将被称为*对偶问题*，根据其构造，它的最优值是原始问题 $(\text{P})$（我们将称之为*原始问题*）最优值的一个下界：

$$\text{val}(\text{D}) \leq \text{val}(\text{P}).$$

在这种情况下，对偶问题的最优解在 $\mu = -1$ 处达到，对偶问题的对应最优值为 $-\frac{1}{2}$，这恰好等于 $f^*$，意味着通过此技术获得的最佳下界实际上*等于*最优值 $f^*$。稍后，我们将把这一性质称为“强对偶性”，并讨论其成立的条件。■

#### 12.1.1 ■ 对偶问题的定义

考虑一般模型

$$\begin{aligned} f^* &= \min \quad f(\mathbf{x}) \\ &\text{s.t.} \quad g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m, \\ &\qquad \quad b_j(\mathbf{x}) = 0, \quad j = 1, 2, \ldots, p, \\ &\qquad \quad \mathbf{x} \in X, \end{aligned}$$

其中 $f, g_i, b_j$ ($i = 1, 2, \ldots, m$, $j = 1, 2, \ldots, p$) 是定义在集合 $X \subseteq \mathbb{R}^n$ 上的函数。问题(12.2)将被称为原始问题。此时，我们不对函数做任何假设（甚至不假设它们是连续的）。该问题的拉格朗日函数为

$$L(\mathbf{x}, \lambda, \mu) = f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j b_j(\mathbf{x}) \quad (\mathbf{x} \in X, \lambda \in \mathbb{R}_+^m, \mu \in \mathbb{R}^p),$$

其中 $\lambda_1, \lambda_2, \ldots, \lambda_m$ 是与不等式约束关联的非负拉格朗日乘子，$\mu_1, \mu_2, \ldots, \mu_p$ 是与等式约束关联的拉格朗日乘子。*对偶目标函数* $q : \mathbb{R}_+^m \times \mathbb{R}^p \to \mathbb{R} \cup \{-\infty\}$ 定义为

$$q(\lambda, \mu) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda, \mu).$$

注意，即使最小值不一定能达到，我们也使用“min”符号。此外，(12.3)中最小化问题的最优值并不总是有限的；可能存在某些 $(\lambda, \mu)$ 使得 $q(\lambda, \mu) = -\infty$。因此，很自然地将对偶目标函数的定义域定义为

$$\text{dom}(q) = \{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^p : q(\lambda, \mu) > -\infty\}.$$

*对偶问题*由下式给出

$$q^* = \max_{\substack{\text{s.t.}} \quad (\lambda, \mu) \in \text{dom}(q).} q(\lambda, \mu) \qquad (12.4)$$

我们首先证明对偶问题总是凸的；它由在一个凸可行集上最大化一个凹函数组成。

**定理 12.2（对偶问题的凸性）。** *考虑问题 (12.2)，其中 $f, g_i, h_j$ ($i = 1, 2, \dots, m, j = 1, 2, \dots, p$) 是定义在集合 $X \subseteq \mathbb{R}^n$ 上的函数，并令 $q$ 为 (12.3) 中定义的函数。那么*

(a) $\text{dom}(q)$ 是一个凸集，

(b) $q$ 在 $\text{dom}(q)$ 上是一个凹函数。

**证明。** (a) 为了建立 $\text{dom}(q)$ 的凸性，取 $(\lambda_1, \mu_1), (\lambda_2, \mu_2) \in \text{dom}(q)$ 和 $\alpha \in [0, 1]$。那么根据 $\text{dom}(q)$ 的定义，我们有

$$\min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda_1, \mu_1) > -\infty, \qquad (12.5)$$
$$\min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda_2, \mu_2) > -\infty. \qquad (12.6)$$

因此，由于拉格朗日函数 $L(\mathbf{x}, \lambda, \mu)$ 关于 $\lambda, \mu$ 是仿射的，我们得到

$$q(\alpha\lambda_1 + (1-\alpha)\lambda_2, \alpha\mu_1 + (1-\alpha)\mu_2) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \alpha\lambda_1 + (1-\alpha)\lambda_2, \alpha\mu_1 + (1-\alpha)\mu_2)$$
$$= \min_{\mathbf{x} \in X} [\alpha L(\mathbf{x}, \lambda_1, \mu_1) + (1-\alpha)L(\mathbf{x}, \lambda_2, \mu_2)]$$
$$\geq \alpha \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda_1, \mu_1) + (1-\alpha) \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda_2, \mu_2)$$
$$= \alpha q(\lambda_1, \mu_1) + (1-\alpha)q(\lambda_2, \mu_2)$$
$$> -\infty.$$

因此，$\alpha(\lambda_1, \mu_1) + (1-\alpha)(\lambda_2, \mu_2) \in \text{dom}(q)$，从而建立了 $\text{dom}(q)$ 的凸性。

(b) 如 (a) 部分的证明中所述，$L(\mathbf{x}, \lambda, \mu)$ 关于 $(\lambda, \mu)$ 是一个仿射函数。特别地，它关于 $(\lambda, \mu)$ 是一个凹函数。因此，由于 $q(\lambda, \mu)$ 是凹函数的最小值，它必然是凹的。这直接源于凸函数的最大值是凸函数（定理 7.38）这一事实。$\square$

注意，$-q$ 实际上是 $\mathbb{R}^m_+ \times \mathbb{R}^p$ 上的一个扩展实值凸函数，如第 7.7 节所定义，而 $-q$ 的有效域正是本节定义的域。第一个重要结果与构造对偶问题的动机密切相关：最优对偶值是原始最优值的一个下界。这个结果被称为*弱对偶定理*，并且，不足为奇，其证明相当简单。

**定理 12.3（弱对偶定理）。** *考虑原始问题 (12.2) 及其对偶问题 (12.4)。那么*

$$q^* \leq f^*,$$

*其中 $q^*, f^*$ 分别是最优对偶值和原始值。*

**证明。** 让我们将原始问题的可行集表示为

$$S = \{\mathbf{x} \in X : g_i(\mathbf{x}) \leq 0, h_j(\mathbf{x}) = 0, i = 1, 2, \dots, m, j = 1, 2, \dots, p\}.$$

那么对于任何 $(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^p$，我们有

$$q(\lambda, \mu) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda, \mu) \leq \min_{\mathbf{x} \in S} L(\mathbf{x}, \lambda, \mu) = \min_{\mathbf{x} \in S} \left[ f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \mu_j h_j(\mathbf{x}) \right] \leq \min_{\mathbf{x} \in S} f(\mathbf{x}),$$

其中最后一个不等式源于 $\lambda_i \geq 0$ 且对于任何 $\mathbf{x} \in S$，$g_i(\mathbf{x}) \leq 0$，$h_j(\mathbf{x}) = 0$（$i = 1, 2, \ldots, m$，$j = 1, 2, \ldots, p$）。因此我们得到

$$q(\lambda, \mu) \leq \min_{\mathbf{x} \in S} f(\mathbf{x})$$

对于任何 $(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^p$。通过对 $(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^p$ 取最大值，结果得证。$\square$

弱对偶定理指出，对偶最优值是原始最优值的一个下界。例 12.1 说明了这个下界可以是紧的。然而，下界不一定是紧的，下一个例子表明它可能完全不提供信息。

**例 12.4.** 考虑问题

$$\begin{aligned} \min \quad & x_1^2 - 3x_2^2 \\ \text{s.t.} \quad & x_1 = x_2^3. \end{aligned}$$

解决这个问题并不困难。将 $x_1 = x_2^3$ 代入目标函数，我们得到该问题等价于无约束的一维最小化问题

$$\min_{x_2} x_2^6 - 3x_2^2.$$

由于目标函数是强制的，因此存在最优解。最后一个问题的驻点是以下方程的解

$$6x_2^5 - 6x_2 = 0,$$

即，

$$6x_2(x_2^4 - 1) = 0.$$

因此，驻点是 $x_2 = 0, \pm 1$，从而最优解的唯一候选点是 $(0, 0), (1, 1), (-1, -1)$。比较相应的目标函数值，可知该问题的最优解是 $(1, 1), (-1, -1)$，最优值为 $f^* = -2$。

让我们构造对偶问题。拉格朗日函数为

$$L(x_1, x_2, \mu) = x_1^2 - 3x_2^2 + \mu(x_1 - x_2^3) = x_1^2 + \mu x_1 - 3x_2^2 - \mu x_2^3.$$

显然，对于任何 $\mu \in \mathbb{R}$

$$\min_{x_1, x_2} L(x_1, x_2, \mu) = -\infty,$$

因此对偶最优值为 $q^* = -\infty$，这是对原始最优值 $f^* = -2$ 的一个极差的下界。$\blacksquare$

### 12.2. 凸情况下的强对偶性

在凸情况下，我们可以在相当温和的条件下证明强对偶性成立；即原始和对偶最优值相等。类似于 KKT 条件的推导，我们将依赖分离定理来建立该结果。第 10.1 节中的严格分离定理（定理 10.1）指出，一个点可以与任何闭凸集严格分离。我们将需要该结果的一个变体，该变体指出一个点可以与任何凸集（不一定是闭的）分离。注意分离不是严格的，事实上它也包括点在凸集边界上的情况，因此该定理被称为*支撑超平面定理*。尽管该定理对任何凸集 $C$ 都成立，但我们仅对 $C$ 具有非空内部的情况提供证明。

**定理 12.5（支撑超平面定理）。** *令 $C \subseteq \mathbb{R}^n$ 为一个非空凸集，并令 $\mathbf{y} \notin C$。那么存在 $\mathbf{0} \neq \mathbf{p} \in \mathbb{R}^n$ 使得*

$$\mathbf{p}^T \mathbf{x} \leq \mathbf{p}^T \mathbf{y} \text{ 对于任何 } \mathbf{x} \in C.$$

**证明。** 证明针对 $C$ 具有非空内部的情况。由于 $\mathbf{y} \notin \text{int}(C)$，因此 $\mathbf{y} \notin \text{int}(\text{cl}(C))$。（回想一下，根据引理 6.30，$\text{int}(C) = \text{int}(\text{cl}(C))$。）因此，存在一个序列 $\{\mathbf{y}_k\}_{k \geq 1}$ 满足 $\mathbf{y}_k \notin \text{cl}(C)$ 且 $\mathbf{y}_k \to \mathbf{y}$。由于 $\text{cl}(C)$ 根据定理 6.27 是凸的，并且根据其定义是闭的，因此根据严格分离定理（定理 10.1），存在 $\mathbf{0} \neq \mathbf{p}_k \in \mathbb{R}^n$ 使得

$$\mathbf{p}_k^T \mathbf{x} < \mathbf{p}_k^T \mathbf{y}_k$$

对于所有 $\mathbf{x} \in \text{cl}(C)$。将上述不等式除以 $\|\mathbf{p}_k\| \neq 0$，我们得到

$$\frac{\mathbf{p}_k^T}{\|\mathbf{p}_k\|} (\mathbf{x} - \mathbf{y}_k) < 0 \text{ 对于任何 } \mathbf{x} \in \text{cl}(C). \tag{12.7}$$

由于序列 $\{\frac{\mathbf{p}_k}{\|\mathbf{p}_k\|}\}_{k \geq 1}$ 是有界的，因此存在一个子序列 $\{\frac{\mathbf{p}_k}{\|\mathbf{p}_k\|}\}_{k \in T}$ 使得当 $k \xrightarrow{T} \infty$ 时，$\frac{\mathbf{p}_k}{\|\mathbf{p}_k\|} \to \mathbf{p}$，其中 $\mathbf{p} \in \mathbb{R}^n$。显然，$\|\mathbf{p}\| = 1$，因此特别地 $\mathbf{p} \neq \mathbf{0}$。在不等式 (12.7) 中取 $k \xrightarrow{T} \infty$ 的极限，我们得到

$$\mathbf{p}^T (\mathbf{x} - \mathbf{y}) \leq 0 \text{ 对于任何 } \mathbf{x} \in \text{cl}(C),$$

由于 $C \subseteq \text{cl}(C)$，这直接蕴含了结果。$\square$

我们现在可以推导出两个不相交凸集之间的分离定理。

**定理 12.6（两个凸集的分离）。** *令 $C_1, C_2 \subseteq \mathbb{R}^n$ 为两个非空凸集，且 $C_1 \cap C_2 = \emptyset$。那么存在 $\mathbf{0} \neq \mathbf{p} \in \mathbb{R}^n$ 使得*

$$\mathbf{p}^T \mathbf{x} \leq \mathbf{p}^T \mathbf{y} \text{ 对于任何 } \mathbf{x} \in C_1, \mathbf{y} \in C_2.$$

**证明。** 集合 $C_1 - C_2$ 是一个凸集（根据定理 6.8 的 (a) 部分），并且由于 $C_1 \cap C_2 = \emptyset$，因此 $\mathbf{0} \notin C_1 - C_2$。根据支撑超平面定理（定理 12.5），存在 $\mathbf{0} \neq \mathbf{p} \in \mathbb{R}^n$ 使得

$$\mathbf{p}^T (\mathbf{x} - \mathbf{y}) \leq \mathbf{p}^T \mathbf{0} = 0 \text{ 对于任何 } \mathbf{x} \in C_1, \mathbf{y} \in C_2,$$

这与所需结果相同。$\square$

## 12.2. 凸情形下的强对偶性

我们现在将推导一个结果，它是Farkas引理的非线性版本。主要区别在于必须假设一个Slater型条件。稍后，这个引理将成为证明强对偶性结果的关键。

**定理 12.7（非线性Farkas引理）。** 设 $X \subseteq \mathbb{R}^n$ 是一个凸集，$f, g_1, g_2, \dots, g_m$ 是定义在 $X$ 上的凸函数。假设存在 $\hat{\mathbf{x}} \in X$ 使得
$$g_1(\hat{\mathbf{x}}) < 0, g_2(\hat{\mathbf{x}}) < 0, \dots, g_m(\hat{\mathbf{x}}) < 0.$$
设 $c \in \mathbb{R}$。则以下两个命题等价。

(a) 以下蕴含关系成立：
$$\mathbf{x} \in X, g_i(\mathbf{x}) \leq 0, i = 1, 2, \dots, m \Rightarrow f(\mathbf{x}) \geq c.$$

(b) 存在 $\lambda_1, \lambda_2, \dots, \lambda_m \geq 0$ 使得
$$\min_{\mathbf{x} \in X} \left\{ f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) \right\} \geq c. \tag{12.8}$$

**证明。** 蕴含关系 (b) $\Rightarrow$ (a) 相当直接。事实上，假设存在 $\lambda_1, \lambda_2, \dots, \lambda_m \geq 0$ 使得 (12.8) 成立，并设 $\mathbf{x} \in X$ 满足 $g_i(\mathbf{x}) \leq 0, i = 1, 2, \dots, m$。那么由 (12.8) 我们有
$$f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) \geq c,$$
因此，由于 $g_i(\mathbf{x}) \leq 0, \lambda_i \geq 0$，
$$f(\mathbf{x}) \geq c - \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) \geq c.$$
为了证明 (a) $\Rightarrow$ (b)，我们假设蕴含关系 (a) 成立。考虑以下两个集合：
$$S = \{\mathbf{u} = (u_0, u_1, \dots, u_m) : \exists \mathbf{x} \in X \text{ s.t. } f(\mathbf{x}) \leq u_0, g_i(\mathbf{x}) \leq u_i, i = 1, 2, \dots, m\},$$
$$T = \{(u_0, u_1, \dots, u_m) : u_0 < c, u_1 \leq 0, u_2 \leq 0, \dots, u_m \leq 0\}.$$
注意 $S, T$ 是非空凸集，并且，根据蕴含关系 (a) 的有效性，$S \cap T = \emptyset$。因此，由定理 12.6（两个凸集的分离定理），存在一个向量 $\mathbf{a} = (a_0, a_1, \dots, a_m) \neq 0$，使得
$$\min_{(u_0, u_1, \dots, u_m) \in S} \sum_{j=0}^m a_j u_j \geq \max_{(u_0, u_1, \dots, u_m) \in T} \sum_{j=0}^m a_j u_j. \tag{12.9}$$
首先注意 $\mathbf{a} \geq 0$。这是因为如果存在一个负分量，比如 $a_i < 0$，那么通过取 $u_i$ 为一个趋向于 $-\infty$ 的负数，同时固定其他所有分量为零，我们得到 (12.9) 右边的最大值为 $\infty$，这是不可能的。由于 $\mathbf{a} \geq 0$，因此右边是 $a_0 c$，我们从而得到
$$\min_{(u_0, u_1, \dots, u_m) \in S} \sum_{j=0}^m a_j u_j \geq a_0 c. \tag{12.10}$$

现在我们将证明 $a_0 > 0$。假设相反，$a_0 = 0$。那么

$$\min_{(u_0, u_1, \dots, u_m) \in S} \sum_{j=1}^m a_j u_j \geq 0.$$

然而，由于我们可以取 $u_i = g_i(\hat{\mathbf{x}}), i = 1, 2, \dots, m$，我们可以推断出

$$\sum_{j=1}^m a_j g_j(\hat{\mathbf{x}}) \geq 0,$$

这是不可能的，因为对所有 $j$ 都有 $g_j(\hat{\mathbf{x}}) < 0$，并且 $(a_1, a_2, \dots, a_m)$ 中至少存在一个非零分量。由于 $a_0 > 0$，我们可以将 (12.10) 除以 $a_0$ 得到

$$\min_{(u_0, u_1, \dots, u_m) \in S} \left\{ u_0 + \sum_{j=1}^m \tilde{a}_j u_j \right\} \geq c, \tag{12.11}$$

其中 $\tilde{a}_j = \frac{a_j}{a_0}$。定义

$$\tilde{S} = \{\mathbf{u} = (u_0, u_1, \dots, u_m) : \exists \mathbf{x} \in X \text{ s.t. } f(\mathbf{x}) = u_0, g_i(\mathbf{x}) = u_i, i = 1, 2, \dots, m\}.$$

那么显然 $\tilde{S} \subseteq S$。因此，

$$\min_{(u_0, u_1, \dots, u_m) \in S} \left\{ u_0 + \sum_{j=1}^m \tilde{a}_j u_j \right\} \leq \min_{(u_0, u_1, \dots, u_m) \in \tilde{S}} \left\{ u_0 + \sum_{j=1}^m \tilde{a}_j u_j \right\}$$

$$= \min_{\mathbf{x} \in X} \left\{ f(\mathbf{x}) + \sum_{j=1}^m \tilde{a}_j g_j(\mathbf{x}) \right\},$$

结合 (12.11) 得到期望的结果

$$\min_{\mathbf{x} \in X} \left\{ f(\mathbf{x}) + \sum_{j=1}^m \tilde{a}_j g_j(\mathbf{x}) \right\} \geq c. \quad \square$$

我们现在能够在Slater型条件下证明凸情形下的强对偶性结果。

**定理 12.8（带不等式约束的凸问题的强对偶性）。** 考虑优化问题

$$f^* = \min_{\substack{\text{s.t.} \ g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \dots, m, \ \mathbf{x} \in X}} f(\mathbf{x}) \tag{12.12}$$

其中 $X$ 是一个凸集，$f, g_i, i = 1, 2, \dots, m$，是定义在 $X$ 上的凸函数。假设存在 $\hat{\mathbf{x}} \in X$ 使得 $g_i(\hat{\mathbf{x}}) < 0, i = 1, 2, \dots, m$，并且问题 (12.12) 具有有限最优值。那么对偶问题的最优值

$$q^* = \max\{q(\lambda) : \lambda \in \text{dom}(q)\}, \tag{12.13}$$

其中

$$q(\lambda) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda),$$

可以达到，并且原始问题和对偶问题的最优值相同：

$$f^* = q^*.$$

**证明。** 由于 $f^* > -\infty$ 是 (12.12) 的最优值，因此蕴含关系

$$\mathbf{x} \in X, g_i(\mathbf{x}) \leq 0, \quad i = 1, 2, \ldots, m \Rightarrow f(\mathbf{x}) \geq f^*,$$

成立，因此由非线性Farkas引理（定理 12.7）我们有存在 $\tilde{\lambda}_1, \tilde{\lambda}_2, \ldots, \tilde{\lambda}_m \geq 0$ 使得

$$q(\tilde{\lambda}) = \min_{\mathbf{x} \in X} \left\{ f(\mathbf{x}) + \sum_{j=1}^m \tilde{\lambda}_j g_j(\mathbf{x}) \right\} \geq f^*,$$

结合弱对偶定理（定理 12.3）得到

$$q^* \geq q(\tilde{\lambda}) \geq f^* \geq q^*.$$

因此 $f^* = q^*$ 且 $\tilde{\lambda}$ 是对偶问题的一个最优解。$\square$

**例 12.9。** 考虑问题

$$\begin{aligned} \min \quad & x_1^2 - x_2 \\ \text{s.t.} \quad & x_2^2 \leq 0. \end{aligned}$$

该问题是凸的但不满足Slater条件。最优解显然是 $x_1 = x_2 = 0$，因此 $f^* = 0$。拉格朗日函数为

$$L(x_1, x_2, \lambda) = x_1^2 - x_2 + \lambda x_2^2 \quad (\lambda \geq 0),$$

对偶目标函数为

$$q(\lambda) = \min_{x_1, x_2} L(x_1, x_2, \lambda) = \begin{cases} -\infty, & \lambda = 0, \\ -\frac{1}{4\lambda}, & \lambda > 0. \end{cases}$$

因此对偶问题是

$$\max \left\{ -\frac{1}{4\lambda} : \lambda > 0 \right\}.$$

对偶最优值为 $q^* = 0$，所以我们确实有等式 $f^* = q^*$。然而，强对偶定理（定理 12.8）指出对偶问题存在一个最优解，而在这个例子中显然不是这样。这个性质不成立的原因是，在这个例子中Slater条件不满足——不存在 $\tilde{x}_2$ 使得 $\tilde{x}_2^2 < 0$。$\blacksquare$

**例 12.10。** ([10]) 考虑凸优化问题

$$\begin{aligned} \min \quad & e^{-x_2} \\ \text{s.t.} \quad & \sqrt{x_1^2 + x_2^2} - x_1 \leq 0. \end{aligned}$$

注意可行集实际上是

$$F = \{(x_1, x_2) : x_1 \geq 0, x_2 = 0\}.$$

该约束始终作为等式约束被满足，因此Slater条件不满足。由于 $x_2$ 必须为0，因此最优值为 $f^* = 1$。该问题的拉格朗日函数为

$$L(x_1, x_2, \lambda) = e^{-x_2} + \lambda(\sqrt{x_1^2 + x_2^2} - x_1) \quad (\lambda \geq 0).$$

对偶目标函数为

$$q(\lambda) = \min_{x_1, x_2} L(x_1, x_2, \lambda).$$

我们将证明无论 $\lambda$ 取何值，这个最小值都是0。首先，对所有 $x_1, x_2$ 都有 $L(x_1, x_2, \lambda) \ge 0$，因此 $q(\lambda) \ge 0$。另一方面，对于任意 $\varepsilon > 0$，如果我们取 $x_2 = -\ln \varepsilon$，$x_1 = \frac{x_2^2 - \varepsilon^2}{2\varepsilon}$，我们有

$$\sqrt{x_1^2 + x_2^2} - x_1 = \sqrt{\frac{(x_2^2 - \varepsilon^2)^2}{4\varepsilon^2} + x_2^2} - \frac{x_2^2 - \varepsilon^2}{2\varepsilon}$$
$$= \sqrt{\frac{(x_2^2 + \varepsilon^2)^2}{4\varepsilon^2}} - \frac{x_2^2 - \varepsilon^2}{2\varepsilon}$$
$$= \frac{x_2^2 + \varepsilon^2}{2\varepsilon} - \frac{x_2^2 - \varepsilon^2}{2\varepsilon}$$
$$= \varepsilon.$$

因此，

$$L(x_1, x_2, \lambda) = e^{-x_2} + \lambda(\sqrt{x_1^2 + x_2^2} - x_1) = \varepsilon + \lambda \varepsilon = (1 + \lambda)\varepsilon.$$

因此，对所有 $\lambda \ge 0$ 都有 $q(\lambda) = 0$。所以对偶问题是“平凡的”问题

$$\max\{0 : \lambda \ge 0\},$$

其最优值显然为 $q^* = 0$。因此我们得到存在对偶间隙 $f^* - q^* = 1$，这是Slater条件不满足的结果。■

我们也可以在仅假设 $q^* = f^*$（没有任何凸性假设）的情况下推导出互补松弛条件。

**定理 12.11（互补松弛条件）。** 考虑问题 (12.12)，其中$^9$ $f, g_i, i = 1, 2, \ldots, m$，是定义在集合 $X$ 上的函数，并假设 $f^* = q^*$，其中 $q^*$ 是由 (12.13) 给出的对偶问题的最优值。如果 $\mathbf{x}^*, \lambda^*$ 分别是原始问题和对偶问题的最优解，那么

$$\mathbf{x}^* \in \operatorname{argmin} L(\mathbf{x}, \lambda^*),$$
$$\lambda_i^* g_i(\mathbf{x}^*) = 0, i = 1, 2, \ldots, m.$$

**证明。** 我们有

$$q^* = q(\lambda^*) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda^*) \le L(\mathbf{x}^*, \lambda^*) = f(\mathbf{x}^*) + \sum_{i=1}^m \lambda_i^* g_i(\mathbf{x}^*) \le f(\mathbf{x}^*) = f^*,$$

其中最后一个不等式源于 $\lambda_i^* \ge 0, g_i(\mathbf{x}^*) \le 0$ 的事实。因此，由于 $q^* = f^*$，上述不等式和等式链中的所有不等式都作为等式成立，这意味着 $\mathbf{x}^* \in \operatorname{argmin}_{\mathbf{x} \in X} L(\mathbf{x}, \lambda^*)$ 且 $\sum_{i=1}^m \lambda_i^* g_i(\mathbf{x}^*) = 0$，根据 $\lambda_i^* \ge 0, g_i(\mathbf{x}^*) \le 0$ 的事实，这意味着对所有 $i = 1, 2, \ldots, m$ 都有 $\lambda_i^* g_i(\mathbf{x}^*) = 0$。□

更精细的分析可以证明，例如，以下处理线性等式和不等式约束以及非线性约束的强对偶定理。

$^9$对 $f, g_i, i = 1, 2, \ldots, m$ 和 $X$ 没有做任何假设。特别地，我们不假设凸性。

##### 定理 12.12. 考虑优化问题

$$f^* = \min_{\substack{\text{s.t.} \ g_i(\mathbf{x}) \leq 0, \ h_j(\mathbf{x}) \leq 0, \ s_k(\mathbf{x}) = 0, \ \mathbf{x} \in X}} f(\mathbf{x})$$
$$i = 1, 2, \ldots, m,$$
$$j = 1, 2, \ldots, p,$$
$$k = 1, 2, \ldots, q,$$
$$(12.14)$$

其中 $X$ 是一个凸集，且 $f, g_i, i = 1, 2, \ldots, m$ 是 $X$ 上的凸函数。函数 $h_j, s_k, j = 1, 2, \ldots, p, k = 1, 2, \ldots, q$ 是仿射函数。假设存在 $\hat{\mathbf{x}} \in \text{int}(X)$，使得 $g_i(\hat{\mathbf{x}}) < 0, i = 1, 2, \ldots, m, h_j(\hat{\mathbf{x}}) \leq 0, j = 1, 2, \ldots, p, s_k(\hat{\mathbf{x}}) = 0, k = 1, 2, \ldots, q$。那么，如果问题 (12.14) 具有有限最优值，则对偶问题的最优值

$$q^* = \max\{q(\lambda, \eta, \mu) : (\lambda, \eta, \mu) \in \text{dom}(q)\},$$

其中 $q : \mathbb{R}_+^m \times \mathbb{R}_+^p \times \mathbb{R}^q \to \mathbb{R} \cup \{-\infty\}$ 由下式给出

$$q(\lambda, \eta, \mu) = \min_{\mathbf{x} \in X} L(\mathbf{x}, \lambda, \eta, \mu) = \min_{\mathbf{x} \in X} \left[ f(\mathbf{x}) + \sum_{i=1}^m \lambda_i g_i(\mathbf{x}) + \sum_{j=1}^p \eta_j h_j(\mathbf{x}) + \sum_{k=1}^q \mu_k s_k(\mathbf{x}) \right],$$

是可以达到的，并且原始问题和对偶问题的最优值相同：

$$f^* = q^*.$$

##### 示例 12.13. 在本例中，我们将证明一个事实：对于给定的原始问题，并不存在“唯一”的对偶问题，并且在某些情况下，这些不同的对偶问题会导致不同的对偶最优值。考虑一个简单的二维问题

$$\min \quad x_1^3 + x_2^3$$
$$\text{s.t.} \quad x_1 + x_2 \geq 1,$$
$$\quad \quad \quad x_1, x_2 \geq 0.$$

不难验证（例如，通过找到所有 KKT 点）该问题的最优解为 $(x_1, x_2) = (\frac{1}{2}, \frac{1}{2})$，因此原始最优值为 $f^* = (\frac{1}{2})^3 + (\frac{1}{2})^3 = \frac{1}{4}$。我们将考虑构建对偶问题的两种可能选项。如果我们取基础集合为

$$X = \{(x_1, x_2) : x_1, x_2 \geq 0\},$$

那么原始问题可以写为

$$\min \quad x_1^3 + x_2^3$$
$$\text{s.t.} \quad x_1 + x_2 \geq 1,$$
$$\quad \quad \quad (x_1, x_2) \in X.$$

由于目标函数在 $X$ 上是凸的，因此该问题实际上是一个凸优化问题。因此，由于此处满足 Slater 条件（例如，$(x_1, x_2) = (1, 1) \in X$ 满足 $x_1 + x_2 > 1$），我们从定理 12.8 得出结论：强对偶性成立。此情况下的对偶问题是通过将单个对偶变量 $\lambda$ 与线性不等式约束 $x_1 + x_2 \geq 1$ 相关联来构建的。构建对偶问题的第二种选项是将基础集合 $X$ 取为整个二维空间，并将拉格朗日乘子与三个线性约束中的每一个相关联。在这种情况下，强对偶定理的假设不成立，因为 $x_1^3 + x_2^3$ 在 $\mathbb{R}^2$ 上不是凸函数。因此，拉格朗日函数为 $(\lambda, \eta_1, \eta_2 \in \mathbb{R}_+)$

$$L(x_1, x_2, \lambda, \eta_1, \eta_2) = x_1^3 + x_2^3 - \lambda(x_1 + x_2 - 1) - \eta_1 x_1 - \eta_2 x_2.$$

由于三次函数在实数线上的最小值总是 $-\infty$，因此

$$\min_{x_1, x_2} L(x_1, x_2, \lambda, \eta_1, \eta_2) = \min_{x_1} [x_1^3 - (\lambda + \eta_1)x_1] + \min_{x_2} [x_2^3 - (\lambda + \eta_2)x_2] + \lambda = -\infty - \infty + \lambda = -\infty.$$

因此，$q^* = -\infty$，对偶间隙是无限的。结论是，构建对偶问题的方式极其重要，并可能导致非常不同的对偶间隙。

### 12.3 ■ 示例

#### 12.3.1 ■ 线性规划

考虑线性规划问题

$$\begin{aligned} \min \quad & \mathbf{c}^T \mathbf{x} \ \text{s.t.} \quad & \mathbf{A} \mathbf{x} \leq \mathbf{b}, \end{aligned}$$

其中 $\mathbf{c} \in \mathbb{R}^n$, $\mathbf{A} \in \mathbb{R}^{m \times n}$, 且 $\mathbf{b} \in \mathbb{R}^m$。我们将假设该问题是可行且下有界的，并且在此条件下，定理 12.12 中给出的 Slater 条件得到满足，因此强对偶性成立。拉格朗日函数为 $(\lambda \geq 0)$

$$L(\mathbf{x}, \lambda) = \mathbf{c}^T \mathbf{x} + \lambda^T (\mathbf{A} \mathbf{x} - \mathbf{b}) = (\mathbf{c} + \mathbf{A}^T \lambda)^T \mathbf{x} - \mathbf{b}^T \lambda,$$

对偶目标函数由下式给出

$$q(\lambda) = \min_{\mathbf{x} \in \mathbb{R}^n} L(\mathbf{x}, \lambda) = \min_{\mathbf{x} \in \mathbb{R}^n} (\mathbf{c} + \mathbf{A}^T \lambda)^T \mathbf{x} - \mathbf{b}^T \lambda = \begin{cases} -\mathbf{b}^T \lambda, & \mathbf{c} + \mathbf{A}^T \lambda = 0, \ -\infty & \text{其他情况}. \end{cases}$$

因此，对偶问题是

$$\begin{aligned} \max \quad & -\mathbf{b}^T \lambda \ \text{s.t.} \quad & \mathbf{A}^T \lambda = -\mathbf{c}, \ & \lambda \geq 0. \end{aligned}$$

如前所述，如果原始问题是可行的，则满足 Slater 条件，并且在最优值有限的假设下，强对偶性成立。

#### 12.3.2 ■ 严格凸二次规划

考虑以下一般严格凸二次规划问题：

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{f}^T \mathbf{x} \ \text{s.t.} \quad & \mathbf{A} \mathbf{x} \leq \mathbf{b}, \end{aligned} \tag{12.15}$$

其中 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是正定矩阵，$\mathbf{f} \in \mathbb{R}^n$, $\mathbf{A} \in \mathbb{R}^{m \times n}$, 且 $\mathbf{b} \in \mathbb{R}^m$。该问题的拉格朗日函数为

$$(\lambda \in \mathbb{R}^m_+) \quad L(\mathbf{x}, \lambda) = \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{f}^T \mathbf{x} + 2\lambda^T (\mathbf{A} \mathbf{x} - \mathbf{b}) = \mathbf{x}^T \mathbf{Q} \mathbf{x} + 2(\mathbf{A}^T \lambda + \mathbf{f})^T \mathbf{x} - 2\mathbf{b}^T \lambda.$$

为了找到对偶目标函数，我们需要对 $\mathbf{x}$ 最小化拉格朗日函数。拉格朗日函数的最小值在拉格朗日函数的驻点处取得，该驻点是以下方程的解

$$\nabla_{\mathbf{x}} L(\mathbf{x}^*, \lambda) = 2\mathbf{Q} \mathbf{x}^* + 2(\mathbf{A}^T \lambda + \mathbf{f}) = 0,$$

因此

$$\mathbf{x}^* = -\mathbf{Q}^{-1}(\mathbf{f} + \mathbf{A}^T \lambda).$$

将此值代回拉格朗日函数，我们得到

$$q(\lambda) = L(\mathbf{x}^*, \lambda)$$
$$= (\mathbf{f} + \mathbf{A}^T \lambda)^T \mathbf{Q}^{-1} \mathbf{Q} \mathbf{Q}^{-1} (\mathbf{f} + \mathbf{A}^T \lambda) - 2(\mathbf{f} + \mathbf{A}^T \lambda)^T \mathbf{Q}^{-1} (\mathbf{f} + \mathbf{A}^T \lambda) - 2\mathbf{b}^T \lambda$$
$$= -(\mathbf{f} + \mathbf{A}^T \lambda)^T \mathbf{Q}^{-1} (\mathbf{f} + \mathbf{A}^T \lambda) - 2\mathbf{b}^T \lambda$$
$$= -\lambda^T \mathbf{A} \mathbf{Q}^{-1} \mathbf{A}^T \lambda - 2\mathbf{f}^T \mathbf{Q}^{-1} \mathbf{A}^T \lambda - \mathbf{f}^T \mathbf{Q}^{-1} \mathbf{f} - 2\mathbf{b}^T \lambda$$
$$= -\lambda^T \mathbf{A} \mathbf{Q}^{-1} \mathbf{A}^T \lambda - 2(\mathbf{A} \mathbf{Q}^{-1} \mathbf{f} + \mathbf{b})^T \lambda - \mathbf{f}^T \mathbf{Q}^{-1} \mathbf{f}.$$

对偶问题是

$$\max\{q(\lambda) : \lambda \geq 0\}.$$

这个问题也是一个凸二次问题。然而，与原始问题 (12.15) 相比，它的优势在于其可行集“更简单”。事实上，我们可以开发一种求解问题 (12.15) 的方法，该方法基于应用于对偶问题的梯度投影法。作为说明，我们开发了一种计算由一组线性不等式定义的多面体上的正交投影的方法。

**示例 12.14.** 给定一个多面体

$$S = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{A} \mathbf{x} \leq \mathbf{b}\},$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m$，我们希望计算给定点 $\mathbf{y}$ 的正交投影。与仿射空间不同（在仿射空间上，正交投影可以通过第 10.2 节示例 10.10 中推导的简单公式计算），多面体上的正交投影没有简单的表达式，但利用对偶性，我们将证明可以推导出一种寻找投影的方法。对于给定的 $\mathbf{y} \in \mathbb{R}^n$，计算 $P_S(\mathbf{y})$ 的问题可以写为

$$\min \quad \|\mathbf{x} - \mathbf{y}\|^2$$
$$\text{s.t.} \quad \mathbf{A} \mathbf{x} \leq \mathbf{b}.$$

该问题符合一般模型 (12.15)，其中 $\mathbf{Q} = \mathbf{I}$ 且 $\mathbf{f} = -\mathbf{y}$。因此，对偶问题是（忽略常数项）

$$\max \quad -\lambda^T \mathbf{A} \mathbf{A}^T \lambda - 2(-\mathbf{A} \mathbf{y} + \mathbf{b})^T \lambda$$
$$\text{s.t.} \quad \lambda \geq 0.$$

我们假设 $S$ 非空，并且在此假设下，根据定理 12.12，强对偶性成立。我们可以用梯度投影法（在第 9.4 节中介绍）求解对偶问题。如果我们使用恒定步长，则可以选择为 $\frac{1}{L}$，其中 $L$ 是目标函数梯度的 Lipschitz 常数，由 $L = 2\lambda_{\max}(\mathbf{A} \mathbf{A}^T)$ 给出。该方法的一般步骤将是

$$\lambda_{k+1} = \left[ \lambda_k + \frac{2}{L} (-\mathbf{A} \mathbf{A}^T \lambda_k + \mathbf{A} \mathbf{y} - \mathbf{b}) \right]_+.$$

如果该方法在第 $N$ 次迭代时停止，则根据 (12.16)，原始最优解（在容差范围内）为

$$\mathbf{x}^* = \mathbf{y} - \mathbf{A}^T \lambda_N.$$

下面描述了实现此基于对偶的方法的 MATLAB 和 Python 函数。

## 12.3. 示例

```matlab
function x=proj_polytope(y,A,b,N)
%INPUT
%================
% y ............... n维向量
% A ............... mxn矩阵
% b ............... m维向量
% N ............... 迭代次数
%OUTPUT
%================
% x ............... x=P_S(y)，其中 S = {x: Ax<=b}
d=size(A);
m=d(1);
n=d(2);
lam=zeros(m,1);
L=2*norm(A)^2;
g=A*y-b;
for k=1:N
    lam=lam+2/L*(-A*(A'*lam)+g);
    lam=max(lam,0);
end
x=y-A'*lam;
```

```python
import numpy as np
import numpy.linalg as la

def proj_polytope(y, A, b, N):
    m, n = A.shape
    lam = np.zeros((m, ))
    L = 2 * la.norm(A, 2)**2
    g = A @ y - b
    for k in range(N):
        lam = lam + 2.0/L * (-A @ (A.T @ lam) + g)
        lam = np.maximum(lam, 0)
    return y - A.T @ lam
```

例如，考虑集合

$S = \{(x_1, x_2): x_1 + x_2 \leq 1, x_1 \geq 0, x_2 \geq 0\}$。

这是平面上顶点为 (0,0)、(0,1)、(1,0) 的三角形。假设我们希望找到点 (2, -1) 在 S 上的正交投影。那么，采用基于对偶的方法进行100次迭代后，得到的解是顶点 (1,0)，

```matlab
A=[1,1;-1,0;0,-1];
b=[1;0;0];
y=[2;-1];
x=proj_polytope(y,A,b,100)

x =
    1.0000
   -0.0000
```

```python
A = np.array([[1, 1], [-1, 0], [0, -1]])
b = np.array([1, 0 ,0])
y = np.array([2, -1])
x = proj_polytope(y, A, b, 100)
print(x)

[ 1.00000143e+00 -8.80856607e-07]
```

该方法的一个有趣性质在仅进行少数几次迭代时就能显现。例如，经过5次迭代后，估计的原始解为

```matlab
x=proj_polytope(y,A,b,5)

x =
    1.5926
   -0.3663
```

```python
x = proj_polytope(y, A, b, 5)
print(x)

[ 1.59259259 -0.36625514]
```

这当然不是原始问题的可行解。事实上，如图12.1所示，所有迭代点都是不可行的，但它们收敛到最优解，而最优解当然是可行的。这证明了基于对偶的方法会生成相对于原始问题的不可行点。■

![](img/1c0463bdf4b5518c41bce363910ad9b5_316_0.png)

#### 12.3.3 ■ 凸二次问题的对偶

现在我们将考虑问题 (12.15)，其中 Q 是半正定而非正定的。在这种情况下，由于 Q 不一定可逆，因此无法按照第12.3.2节描述的方法构造对偶问题。为了写出对偶问题，我们将利用这样一个事实：由于 Q ≥ 0，因此存在一个矩阵 D ∈ R^{n×n} 使得 Q = D^T D。因此，该问题可以重写为

```
min   x^T D^T D x + 2f^T x
s.t.  Ax ≤ b.
```

现在我们可以引入一个额外的变量向量 z 来重写问题：

```
min_{x,z}   ||z||^2 + 2f^T x
s.t.        Ax ≤ b,
            z = Dx.
```

新表述的拉格朗日函数为

```
(λ ∈ R^m_+, μ ∈ R^n)   L(x, z, λ, μ) = ||z||^2 + 2f^T x + 2λ^T(Ax - b) + 2μ^T(z - Dx)
                      = ||z||^2 + 2μ^T z + 2(f + A^T λ - D^T μ)^T x - 2b^T λ.
```

拉格朗日函数关于 $\mathbf{x}$ 和 $\mathbf{z}$ 是可分离的，因此我们可以分别对 $\mathbf{x}$ 和 $\mathbf{z}$ 进行最小化：

$$\min_{\mathbf{x}} (\mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{D}^T \boldsymbol{\mu})^T \mathbf{x} = \begin{cases} 0, & \mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{D}^T \boldsymbol{\mu} = 0, \\ -\infty, & \text{其他情况}, \end{cases}$$

$$\min_{\mathbf{z}} \|\mathbf{z}\|^2 + 2\boldsymbol{\mu}^T \mathbf{z} = -\|\boldsymbol{\mu}\|^2.$$

因此，

$$q(\boldsymbol{\lambda}, \boldsymbol{\mu}) = \min_{\mathbf{x}, \mathbf{z}} L(\mathbf{x}, \mathbf{z}, \boldsymbol{\lambda}, \boldsymbol{\mu}) = \begin{cases} -\|\boldsymbol{\mu}\|^2 - 2\mathbf{b}^T \boldsymbol{\lambda}, & \mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{D}^T \boldsymbol{\mu} = 0, \\ -\infty, & \text{其他情况}. \end{cases}$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\|\boldsymbol{\mu}\|^2 - 2\mathbf{b}^T \boldsymbol{\lambda} \\ \text{s.t.} \quad & \mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{D}^T \boldsymbol{\mu} = 0, \\ & \boldsymbol{\lambda} \in \mathbb{R}^m_+, \boldsymbol{\mu} \in \mathbb{R}^n. \end{aligned}$$

#### 12.3.4 ■ 凸QCQP问题

考虑QCQP问题

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} + c_0 \\ \text{s.t.} \quad & \mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i \leq 0, \quad i = 1, 2, \ldots, m, \end{aligned}$$

其中 $\mathbf{A}_i \succeq 0$ 是 $n \times n$ 矩阵，$\mathbf{b}_i \in \mathbb{R}^n$，$c_i \in \mathbb{R}$，$i = 0, 1, \ldots, m$。我们将考虑两种情况。

**情况 I：** 当 $\mathbf{A}_0 \succ 0$ 时，可以如下构造对偶问题。拉格朗日函数为

$$(\boldsymbol{\lambda} \in \mathbb{R}^m_+) \quad L(\mathbf{x}, \boldsymbol{\lambda}) = \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} + c_0 + \sum_{i=1}^m \lambda_i (\mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i)$$

$$= \mathbf{x}^T \left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right) \mathbf{x} + 2 \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right)^T \mathbf{x} + c_0 + \sum_{i=1}^m \lambda_i c_i.$$

拉格朗日函数关于 $\mathbf{x}$ 的最小值在其梯度为零向量的点处取得：

$$2 \left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right) \tilde{\mathbf{x}} = -2 \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right).$$

因此，

$$\tilde{\mathbf{x}} = -\left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right)^{-1} \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right).$$

将此表达式代回拉格朗日函数，我们得到对偶目标函数的如下表达式：

$$q(\boldsymbol{\lambda}) = \min_{\mathbf{x}} L(\mathbf{x}, \boldsymbol{\lambda}) = L(\tilde{\mathbf{x}}, \boldsymbol{\lambda})$$

$$= \tilde{\mathbf{x}}^T \left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right) \tilde{\mathbf{x}} + 2 \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right)^T \tilde{\mathbf{x}} + c_0 + \sum_{i=1}^m \lambda_i c_i$$

$$= -\left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right)^T \left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right)^{-1} \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right) + c_0 + \sum_{i=1}^m \lambda_i c_i.$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\left(\mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i\right)^T\left(\mathbf{A}_0+\sum_{i=1}^m \lambda_i \mathbf{A}_i\right)^{-1}\left(\mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i\right)+c_0+\sum_{i=1}^m \lambda_i c_i \\ \text{s.t.} \quad & \lambda_i \geq 0, \quad i=1,2, \ldots, m . \end{aligned}$$

**情况 II：** 当 $\mathbf{A}_0$ 不是正定但仍然是半正定时，上述对偶问题定义不明确，因为矩阵 $\mathbf{A}_0+\sum_{i=1}^m \lambda_i \mathbf{A}_i$ 不一定可逆。然而，我们可以通过将半正定矩阵 $\mathbf{A}_i$ 分解为 $\mathbf{A}_i=\mathbf{D}_i^T \mathbf{D}_i\left(\mathbf{D}_i \in \mathbb{R}^{n \times n}\right)$ 并写出等价表述来构造一个不同的对偶问题：

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{D}_0^T \mathbf{D}_0 \mathbf{x}+2 \mathbf{b}_0^T \mathbf{x}+c_0 \\ \text{s.t.} \quad & \mathbf{x}^T \mathbf{D}_i^T \mathbf{D}_i \mathbf{x}+2 \mathbf{b}_i^T \mathbf{x}+c_i \leq 0, \quad i=1,2, \ldots, m . \end{aligned}$$

现在，我们可以引入额外的变量 $\mathbf{z}_i \in \mathbb{R}^n(i=0,1,2, \ldots, m)$，并定义 $\mathbf{z}_i=\mathbf{D}_i \mathbf{x}$，从而得到如下表述：

$$\begin{aligned} \min \quad & \left\|\mathbf{z}_0\right\|^2+2 \mathbf{b}_0^T \mathbf{x}+c_0 \\ \text{s.t.} \quad & \left\|\mathbf{z}_i\right\|^2+2 \mathbf{b}_i^T \mathbf{x}+c_i \leq 0, \quad i=1,2, \ldots, m, \\ & \mathbf{z}_i=\mathbf{D}_i \mathbf{x}, \quad i=0,1, \ldots, m . \end{aligned}$$

拉格朗日函数为 $(\lambda \in \mathbb{R}_+^m, \mu_i \in \mathbb{R}^n, i=0,1, \ldots, m)$

$$\begin{aligned} L\left(\mathbf{x}, \mathbf{z}_0, \ldots, \mathbf{z}_m, \lambda, \mu_0, \ldots, \mu_m\right) & =\left\|\mathbf{z}_0\right\|^2+2 \mathbf{b}_0^T \mathbf{x}+c_0+\sum_{i=1}^m \lambda_i\left(\left\|\mathbf{z}_i\right\|^2+2 \mathbf{b}_i^T \mathbf{x}+c_i\right)+2 \sum_{i=0}^m \mu_i^T\left(\mathbf{z}_i-\mathbf{D}_i \mathbf{x}\right) \\ & =\left\|\mathbf{z}_0\right\|^2+2 \mu_0^T \mathbf{z}_0+\sum_{i=1}^m\left(\lambda_i\left\|\mathbf{z}_i\right\|^2+2 \mu_i^T \mathbf{z}_i\right)+2\left(\mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i-\sum_{i=0}^m \mathbf{D}_i^T \mu_i\right)^T \mathbf{x} \\ & +c_0+\sum_{i=1}^m c_i \lambda_i . \end{aligned}$$

注意，对于任意 $\lambda \in \mathbb{R}_+, \mu \in \mathbb{R}^n$，我们有

$$g(\lambda, \mu) \equiv \min _{\mathbf{z}} \lambda\|\mathbf{z}\|^2+2 \mu^T \mathbf{z}=\left\{\begin{array}{ll}-\frac{\|\mu\|^2}{\lambda}, & \lambda>0, \\ 0, & \lambda=0, \mu=0, \\ -\infty, & \lambda=0, \mu \neq 0 .\end{array}\right.$$

由于拉格朗日函数关于 $\mathbf{z}_i$ 和 $\mathbf{x}$ 是可分离的，我们可以对每个变量向量分别进行最小化，

$$\begin{aligned} \min _{\mathbf{z}_0}\left[\left\|\mathbf{z}_0\right\|^2+2 \mu_0^T \mathbf{z}_0\right] & =g\left(1, \mu_0\right)=-\left\|\mu_0\right\|^2, \\ \min _{\mathbf{z}_i}\left[\lambda_i\left\|\mathbf{z}_i\right\|^2+2 \mu_i^T \mathbf{z}_i\right] & =g\left(\lambda_i, \mu_i\right), \\ \min _{\mathbf{x}}\left(\mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i-\sum_{i=0}^m \mathbf{D}_i^T \mu_i\right)^T \mathbf{x} & =\left\{\begin{array}{ll}0, & \mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i-\sum_{i=0}^m \mathbf{D}_i^T \mu_i=0, \\ -\infty, & \text { 其他情况, }\end{array}\right. \end{aligned}$$

并推导出

$$\begin{aligned} q\left(\lambda, \mu_0, \ldots, \mu_m\right) & =\min _{\mathbf{x}, \mathbf{z}_0, \ldots, \mathbf{z}_m} L\left(\mathbf{x}, \mathbf{z}_0, \ldots, \mathbf{z}_m, \lambda, \mu_0, \ldots, \mu_m\right) \\ & =\left\{\begin{array}{ll}g\left(1, \mu_0\right)+\sum_{i=1}^m g\left(\lambda_i, \mu_i\right)+c_0+\sum_{i=1}^m c_i \lambda_i & \text { 如果 } \mathbf{b}_0+\sum_{i=1}^m \lambda_i \mathbf{b}_i-\sum_{i=0}^m \mathbf{D}_i^T \mu_i=0, \\ -\infty, & \text { 其他情况. }\end{array}\right. \end{aligned}$$

因此，对偶问题为

$$\begin{aligned} \max \quad & g(1, \mu_0) + \sum_{i=1}^m g(\lambda_i, \mu_i) + c_0 + \sum_{i=1}^m c_i \lambda_i \\ \text{s.t.} \quad & \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i - \sum_{i=0}^m \mathbf{D}_i^T \mu_i = 0, \\ & \lambda \in \mathbb{R}_+^m, \mu_0, \dots, \mu_m \in \mathbb{R}^n. \end{aligned}$$

#### 12.3.5 非凸二次约束二次规划

现在考虑二次约束二次规划问题

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} + c_0 \\ \text{s.t.} \quad & \mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i \leq 0, \quad i = 1, 2, \dots, m, \end{aligned}$$

其中 $\mathbf{A}_i = \mathbf{A}_i^T \in \mathbb{R}^{n \times n}$，$\mathbf{b}_i \in \mathbb{R}^n$，$c_i \in \mathbb{R}$，$i = 0, 1, \dots, m$。我们不假设 $\mathbf{A}_i$ 是半正定的，因此该问题通常是非凸的，凸情况下的技术不适用。我们首先构造拉格朗日函数（$\lambda \in \mathbb{R}_+^m$）：

$$\begin{aligned} L(\mathbf{x}, \lambda) &= \mathbf{x}^T \mathbf{A}_0 \mathbf{x} + 2\mathbf{b}_0^T \mathbf{x} + c_0 + \sum_{i=1}^m \lambda_i (\mathbf{x}^T \mathbf{A}_i \mathbf{x} + 2\mathbf{b}_i^T \mathbf{x} + c_i) \\ &= \mathbf{x}^T \left( \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i \right) \mathbf{x} + 2 \left( \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \right)^T \mathbf{x} + c_0 + \sum_{i=1}^m \lambda_i c_i. \end{aligned}$$

主要思想是使用对偶目标函数的以下表示：

$$q(\lambda) = \min_{\mathbf{x}} L(\mathbf{x}, \lambda) = \max_t \{ t : L(\mathbf{x}, \lambda) \geq t \text{ for any } \mathbf{x} \in \mathbb{R}^n \}. \tag{12.17}$$

上述方程本质上表明，$L(\mathbf{x}, \lambda)$ 在 $\mathbf{x} \in \mathbb{R}^n$ 上的最小值实际上是该函数的最大下界。我们现在将使用定理 2.43（关于二次函数非负性的刻画）来推导，命题

$$L(\mathbf{x}, \lambda) \geq t \text{ for all } \mathbf{x} \in \mathbb{R}^n$$

等价于

$$\begin{pmatrix} \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i & \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \\ (\mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i)^T & c_0 + \sum_{i=1}^m \lambda_i c_i - t \end{pmatrix} \succeq 0,$$

结合 (12.17) 可得对偶问题为

$$\begin{aligned} \max_{t, \lambda_i} \quad & t \\ \text{s.t.} \quad & \begin{pmatrix} \mathbf{A}_0 + \sum_{i=1}^m \lambda_i \mathbf{A}_i & \mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i \\ (\mathbf{b}_0 + \sum_{i=1}^m \lambda_i \mathbf{b}_i)^T & c_0 + \sum_{i=1}^m \lambda_i c_i - t \end{pmatrix} \succeq 0, \\ & \lambda_i \geq 0, \quad i = 1, 2, \dots, m. \end{aligned} \tag{12.18}$$

上述问题作为对偶问题是凸的，但由于原问题是非凸的，因此当然不能保证强对偶性。我们还注意到，对偶问题 (12.18) 的形式与迄今为止推导的所有对偶问题都不同，因为并非所有约束都表示为不等式或等式约束，而是形如 $\mathbf{B}_0 + \sum_{i=1}^m \lambda_i \mathbf{B}_i \succeq 0$，其中 $\mathbf{B}_i$ 是给定的矩阵。这种类型的约束称为*线性矩阵不等式*。由线性函数的最小化或最大化，受线性不等式/等式和线性矩阵不等式约束组成的优化问题称为半定规划问题，它们属于一类更大的问题，称为*锥问题*；另见第 12.3.9 节。

#### 12.3.6 到单位单纯形的正交投影

给定向量 $\mathbf{y} \in \mathbb{R}^n$，我们希望计算向量 $\mathbf{y}$ 到 $\Delta_n$ 的正交投影。相应的优化问题为

$$\begin{aligned} \min \quad & \|\mathbf{x} - \mathbf{y}\|^2 \\ \text{s.t.} \quad & \mathbf{e}^T \mathbf{x} = 1, \\ & \mathbf{x} \geq 0. \end{aligned}$$

我们将为线性等式约束 $\mathbf{e}^T \mathbf{x} = 1$ 引入拉格朗日乘子 $\lambda \in \mathbb{R}$，并得到拉格朗日函数

$$\begin{aligned} L(\mathbf{x}, \lambda) &= \|\mathbf{x} - \mathbf{y}\|^2 + 2\lambda(\mathbf{e}^T \mathbf{x} - 1) = \|\mathbf{x}\|^2 - 2(\mathbf{y} - \lambda \mathbf{e})^T \mathbf{x} + \|\mathbf{y}\|^2 - 2\lambda \\ &= \sum_{j=1}^n (x_j^2 - 2(y_j - \lambda)x_j) + \|\mathbf{y}\|^2 - 2\lambda. \end{aligned}$$

因此，产生的问题关于变量 $x_j$ 是可分离的，因此最优的 $x_j$ 是以下一维问题的解

$$\min_{x_j \geq 0} [x_j^2 - 2(y_j - \lambda)x_j].$$

上述问题的最优解为

$$x_j = \begin{cases} y_j - \lambda, & y_j \geq \lambda, \\ 0, & \text{else} \end{cases} = [y_j - \lambda]_+,$$

最优值为 $-[y_j - \lambda]_+^2$。因此，对偶问题为

$$\max_{\lambda \in \mathbb{R}} \left\{ g(\lambda) \equiv -\sum_{j=1}^n [y_j - \lambda]_+^2 - 2\lambda + \|\mathbf{y}\|^2 \right\}.$$

根据对偶问题的基本性质，对偶目标函数是凹的。为了实际求解对偶问题，我们注意到

$$\lim_{\lambda \to \infty} g(\lambda) = \lim_{\lambda \to -\infty} g(\lambda) = -\infty.$$

因此，由于 $-g$ 是一个强制且可微的函数，因此存在一个在点 $\lambda$ 处达到的对偶问题的最优解，其中

$$g'(\lambda) = 0,$$

这意味着

$$\sum_{j=1}^n [y_j - \lambda]_+ = 1.$$

## 12.3. 示例

函数 $b(\lambda) = \sum_{j=1}^n [y_j - \lambda]_+ - 1$ 在 $\mathbb{R}$ 上是非增函数，并且实际上在 $(-\infty, \max_j y_j]$ 上是严格递减的。此外，通过记 $y_{\max} = \max_{j=1,2,\dots,n} y_j$，$y_{\min} = \min_{j=1,2,\dots,n} y_j$，我们有

$$b(y_{\max}) = -1,$$
$$b\left(y_{\min} - \frac{2}{n}\right) = \sum_{j=1}^n y_j - n y_{\min} + 2 - 1 > 0,$$

因此我们可以调用二分法在区间 $[y_{\min} - \frac{2}{n}, y_{\max}]$ 上找到函数 $b$ 的唯一根 $\lambda$，然后定义 $P_{\Delta_n}(\mathbf{y}) = [\mathbf{y} - \lambda \mathbf{e}]_+$。MATLAB 和 Python 实现如下。

```matlab
function xp=proj_unit_simplex(y)
% INPUT
% ====================
% y ........a column vector
% OUTPUT
% ====================
% xp ........the orthogonal projection of y onto the unit simplex

f=@(lam) sum(max(y-lam,0))-1;
n=length(y);
lb=min(y)-2/n;
ub=max(y);
lam=bisection(f,lb,ub,1e-10);
xp=max(y-lam,0);
```

```python
import numpy as np
def proj_unit_simplex(y):
    f = lambda lam : np.sum(np.maximum(y - lam, 0)) - 1
    n = len(y)
    lb = np.min(y) - 2.0 / n
    ub = np.max(y)
    lam = bisection(f, lb, ub, 1e-10)
    return np.maximum(y - lam, 0)
```

作为健全性检查，让我们计算向量 $(-1, 1, 0.3)^T$ 到 $\Delta_3$ 的正交投影，

```matlab
y=[-1;1;0.3];
xp=proj_unit_simplex(y)

xp =
     0
     0.8500
     0.1500
```

```python
y = np.array([-1, 1, 0.3])
xp = proj_unit_simplex(y)
print(xp)

[0.   0.85 0.15]
```

并将其与 CVX/CVXPY 的结果进行比较，结果相同，这并不意外：

```matlab
cvx_begin
variable x(3)
minimize(norm(x-y))
sum(x)==1
x>=0
cvx_end

x =
     0
     0.8500
     0.1500
```

```python
import cvxpy as cp
x = cp.Variable(3)
obj = cp.Minimize(cp.norm(x - y))
con = [cp.sum(x) == 1, x>=0]

prob = cp.Problem(obj,con)
prob.solve()
print(x.value)

[1.47772423e-11 8.50009289e-01 1.49990711e-01]
```

#### 12.3.7 切比雪夫中心问题的对偶

回顾一下，在切比雪夫中心问题中（另见第 8.2.4 节），给定一组点 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m \in \mathbb{R}^n$，我们寻找一个点 $\mathbf{x} \in \mathbb{R}^n$，它是包含这些点的最小半径球的中心

$$\min_{\mathbf{x}, r} \quad r \\ \text{s.t.} \quad \|\mathbf{x} - \mathbf{a}_i\| \leq r, \quad i = 1, 2, \dots, m.$$

直接为这个公式找到对偶问题并非易事，但实际上我们可以考虑一个不同的等价公式，可以更容易地构造对偶。该问题可以重新表述为

$$\min_{\mathbf{x}, \gamma} \quad \gamma \\ \text{s.t.} \quad \|\mathbf{x} - \mathbf{a}_i\|^2 \leq \gamma, \quad i = 1, 2, \dots, m,$$

其中 $\gamma$ 表示半径的平方。这两个问题是等价的，因为最小化半径等价于最小化半径的平方。拉格朗日函数为（$\lambda \in \mathbb{R}^m_+$）

$$L(\mathbf{x}, \gamma, \lambda) = \gamma + \sum_{i=1}^m \lambda_i (\|\mathbf{x} - \mathbf{a}_i\|^2 - \gamma) \\ = \gamma \left(1 - \sum_{i=1}^m \lambda_i\right) + \sum_{i=1}^m \lambda_i \|\mathbf{x} - \mathbf{a}_i\|^2.$$

除非 $\sum_{i=1}^m \lambda_i = 1$，否则上述表达式的最小值必须是 $-\infty$，在这种情况下，我们有

$$\min_{\gamma} \gamma \left(1 - \sum_{i=1}^m \lambda_i\right) = 0.$$

因此，我们剩下的任务是找到以下问题的最优值

$$\min_{\mathbf{x}} \sum_{i=1}^m \lambda_i \|\mathbf{x} - \mathbf{a}_i\|^2$$

## 12.3. 示例

当 $\lambda \in \Delta_m$ 时，上述最小化问题的目标函数可以写为

$$\sum_{i=1}^m \lambda_i \|\mathbf{x} - \mathbf{a}_i\|^2 = \|\mathbf{x}\|^2 - 2 \left( \sum_{i=1}^m \lambda_i \mathbf{a}_i \right)^T \mathbf{x} + \sum_{i=1}^m \lambda_i \|\mathbf{a}_i\|^2. \quad (12.19)$$

最小值在梯度为零的点处取得，即

$$\mathbf{x}^* = \sum_{i=1}^m \lambda_i \mathbf{a}_i = \mathbf{A}\lambda, \quad (12.20)$$

其中 $\mathbf{A}$ 是一个 $n \times m$ 矩阵，其列向量为 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m$。将此表达式代回 (12.19)，我们得到对偶目标函数为

$$q(\lambda) = \|\mathbf{A}\lambda\|^2 - 2(\mathbf{A}\lambda)^T(\mathbf{A}\lambda) + \sum_{i=1}^m \lambda_i \|\mathbf{a}_i\|^2 = -\|\mathbf{A}\lambda\|^2 + \sum_{i=1}^m \lambda_i \|\mathbf{a}_i\|^2.$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\|\mathbf{A}\lambda\|^2 + \sum_{i=1}^m \lambda_i \|\mathbf{a}_i\|^2 \\ \text{s.t.} \quad & \lambda \in \Delta_m. \end{aligned}$$

我们实际上可以编写一个 MATLAB/Python 函数来解决这个问题。为此，我们将使用梯度投影法，步长为常数 $\frac{1}{L}$，其中 $L = 2\lambda_{\max}(\mathbf{A}^T\mathbf{A})$ 是目标函数梯度的 Lipschitz 常数。在每次迭代中，我们还将使用 MATLAB/Python 函数 `proj_unit_simplex` 来找到到单位单纯形的正交投影。请注意，推导出的方法也是一种基于对偶的方法，并且它结合了另一种用于计算投影的基于对偶的方法。

```matlab
function [xp, r] = chebyshev_center(A)
% INPUT
% ============
% A ....... a matrix whose columns are points in R^m
% OUTPUT
% ============
% xp ....... the Chebyshev center of the points
% r ....... radius of the Chebyshev circle

d = size(A);
m = d(2);
Q = A' * A;
L = 2 * norm(A)^2;
b = sum(A.^2)';
% initialization with the uniform vector
lam = 1/m * ones(m, 1);
old_lam = zeros(m, 1);
while (norm(lam - old_lam) > 1e-5)
    old_lam = lam;
    lam = proj_unit_simplex(lam + 1/L * (-2 * Q * lam + b));
end
xp = A * lam;
r = 0;
for i = 1:m
    r = max(r, norm(xp - A(:, i)));
end
```

```python
import numpy as np
import numpy.linalg as la

def chebyshev_center(A):
    m = A.shape[1]
    Q = A.T @ A
    L = 2.0 * la.norm(A, 2)**2
    b = np.sum(A**2, axis = 0)
    lam = 1.0 / m * np.ones((m,))
    old_lam = np.zeros((m,))
    while la.norm(lam - old_lam) > 1e-5:
        old_lam = np.copy(lam)
        lam = proj_unit_simplex(lam + 1.0 / L * (-2 * Q @ lam + b))
    xp = A @ lam
    r = 0
    for i in range(m):
        r = np.maximum(r, la.norm(xp - A[:, i]))
    return xp, r
```

示例 12.15。回到示例 8.14，假设我们希望找到以下五个点的切比雪夫中心

$$(-1,3), \quad (-3,10), \quad (-1,0), \quad (5,0), \quad (-1,-5).$$

为此，我们可以调用刚刚描述的 MATLAB/Python 函数 chebyshev_center：

```matlab
A=[-1,-3,-1,5,-1;3,10,0,0,-5];
[xp,r]=chebyshev_center(A);
```

```python
A = np.array([[-1, -3, -1, 5, -1],
              [3, 10, 0, 0, -5]])
xp, r=chebyshev_center(A)
```

切比雪夫中心和半径为

```matlab
xp, r
```

```python
print(xp, r)
```

```
xp =
   -2.0000
    2.5000
r =
    7.5664
```

```
[-2.00000089  2.50000667] 7.566379702504551
```

这些结果与示例 8.14 中 CVX 和示例 8.19 中 CVXPY 得到的结果相同（在数值容差范围内）。■

#### 12.3.8 ■ 范数和的最小化

考虑问题

$$\min_{\mathbf{x} \in \mathbb{R}^n} \sum_{i=1}^m \|\mathbf{A}_i \mathbf{x} + \mathbf{b}_i\|, \tag{12.21}$$

其中 $\mathbf{A}_i \in \mathbb{R}^{k_i \times n}, \mathbf{b}_i \in \mathbb{R}^{k_i}, i = 1, 2, \ldots, m$。乍一看，似乎无法为一个无约束问题找到对偶。然而，我们可以使用变量解耦技术将问题重新表述为一个具有仿射约束的问题。具体来说，问题 (12.21) 等同于

$$\min_{\mathbf{x}, \mathbf{y}_i} \sum_{i=1}^m \|\mathbf{y}_i\|$$
$$\text{s.t.} \quad \mathbf{y}_i = \mathbf{A}_i \mathbf{x} + \mathbf{b}_i, \quad i = 1, 2, \ldots, m.$$

将拉格朗日乘子向量 $\lambda_i \in \mathbb{R}^{k_i}$ 与第 $i$ 组约束 $\mathbf{y}_i = \mathbf{A}_i \mathbf{x} + \mathbf{b}_i$ 相关联，我们得到以下拉格朗日函数：

$$L(\mathbf{x}, \mathbf{y}_1, \mathbf{y}_2, \ldots, \mathbf{y}_m, \lambda_1, \lambda_2, \ldots, \lambda_m) = \sum_{i=1}^m \|\mathbf{y}_i\| + \sum_{i=1}^m \lambda_i^T (\mathbf{y}_i - \mathbf{A}_i \mathbf{x} - \mathbf{b}_i)$$
$$= \sum_{i=1}^m \left[ \|\mathbf{y}_i\| + \lambda_i^T \mathbf{y}_i \right] - \left( \sum_{i=1}^m \mathbf{A}_i^T \lambda_i \right)^T \mathbf{x} - \sum_{i=1}^m \mathbf{b}_i^T \lambda_i.$$

由于拉格朗日函数关于 $\mathbf{x}, \mathbf{y}_1, \mathbf{y}_2, \ldots, \mathbf{y}_m$ 的可分离性，对偶目标函数由下式给出

$$q(\lambda_1, \lambda_2, \ldots, \lambda_m) = \sum_{i=1}^m \min_{\mathbf{y}_i \in \mathbb{R}^{k_i}} \left[ \|\mathbf{y}_i\| + \lambda_i^T \mathbf{y}_i \right] + \min_{\mathbf{x} \in \mathbb{R}^n} \left[ -\left( \sum_{i=1}^m \mathbf{A}_i^T \lambda_i \right)^T \mathbf{x} \right] - \sum_{i=1}^m \mathbf{b}_i^T \lambda_i.$$

显然，

$$\min_{\mathbf{x} \in \mathbb{R}^n} \left[ -\left( \sum_{i=1}^m \mathbf{A}_i^T \lambda_i \right)^T \mathbf{x} \right] = \begin{cases} 0, & \sum_{i=1}^m \mathbf{A}_i^T \lambda_i = 0, \\ -\infty, & \text{其他情况}. \end{cases} \qquad (12.22)$$

此外，对于任意 $\mathbf{a} \in \mathbb{R}^k$，我们有

$$\min_{\mathbf{y} \in \mathbb{R}^k} \|\mathbf{y}\| + \mathbf{a}^T \mathbf{y} = \begin{cases} 0, & \|\mathbf{a}\| \le 1, \\ -\infty, & \|\mathbf{a}\| > 1. \end{cases} \qquad (12.23)$$

要证明这个结果，请注意当 $\|\mathbf{a}\| \le 1$ 时，根据柯西-施瓦茨不等式，对于任意 $\mathbf{y} \in \mathbb{R}^k$，我们有

$$\mathbf{a}^T \mathbf{y} \ge -\|\mathbf{a}\| \cdot \|\mathbf{y}\| \ge -\|\mathbf{y}\|$$

因此，对于任意 $\mathbf{y} \in \mathbb{R}^k$，$\|\mathbf{y}\| + \mathbf{a}^T \mathbf{y} \ge 0$，并且此外 $\|\mathbf{0}\| + \mathbf{a}^T \mathbf{0} = 0$，这意味着 $\min_{\mathbf{y} \in \mathbb{R}^k} \|\mathbf{y}\| + \mathbf{a}^T \mathbf{y} = 0$。如果 $\|\mathbf{a}\| > 1$，那么取 $\mathbf{y}_\alpha = -\alpha \mathbf{a}$，我们得到 $\|\mathbf{y}_\alpha\| + \mathbf{a}^T \mathbf{y}_\alpha = \alpha \|\mathbf{a}\|(1 - \|\mathbf{a}\|) \to -\infty$ 当 $\alpha \to \infty$，从而确立了结果 (12.23)。因此我们得出结论，对于任意 $i = 1, 2, \ldots, m$

$$\min_{\mathbf{y}_i \in \mathbb{R}^{k_i}} \left[ \|\mathbf{y}_i\| + \lambda_i^T \mathbf{y}_i \right] = \begin{cases} 0, & \|\lambda_i\| \le 1, \\ -\infty, & \text{其他情况}, \end{cases}$$

结合 (12.22) 意味着对偶目标函数为

$$q(\lambda_1, \lambda_2, \ldots, \lambda_m) = \begin{cases} -\sum_{i=1}^m \lambda_i^T \mathbf{b}_i, & \|\lambda_i\| \le 1, i = 1, 2, \ldots, m, \\ & \sum_{i=1}^m \mathbf{A}_i^T \lambda_i = 0, \\ -\infty, & \text{其他情况}. \end{cases}$$

因此，对偶问题为

$$\max \quad -\sum_{i=1}^m \mathbf{b}_i^T \lambda_i$$
$$\text{s.t.} \quad \sum_{i=1}^m \mathbf{A}_i^T \lambda_i = 0,$$
$$\|\lambda_i\| \le 1, \quad i = 1, 2, \ldots, m.$$

#### 12.3.9 ■ 锥对偶性

锥优化问题是以下形式的凸优化问题

$$\begin{aligned} &\min \quad \mathbf{a}^T \mathbf{x} \\ &(\mathrm{C}) \quad \text{s.t.} \quad \mathbf{A} \mathbf{x} = \mathbf{b}, \\ &\qquad \qquad \mathbf{x} \in K, \end{aligned}$$

其中 $K \subseteq \mathbb{R}^n$ 是一个非空闭凸锥，且 $\mathbf{a} \in \mathbb{R}^n$, $\mathbf{A} \in \mathbb{R}^{m \times n}$, $\mathbf{b} \in \mathbb{R}^m$。我们的目标是找到对偶问题的表达式。为此，让我们将拉格朗日乘子向量 $\mathbf{y} \in \mathbb{R}^m$ 与等式约束 $\mathbf{A} \mathbf{x} = \mathbf{b}$ 相关联，得到拉格朗日函数

$$L(\mathbf{x}, \mathbf{y}) = \mathbf{a}^T \mathbf{x} - \mathbf{y}^T (\mathbf{A} \mathbf{x} - \mathbf{b}) = (\mathbf{a} - \mathbf{A}^T \mathbf{y})^T \mathbf{x} + \mathbf{b}^T \mathbf{y}.$$

为了构造对偶问题，我们需要在 $\mathbf{x} \in K$ 上最小化拉格朗日函数：

$$q(\mathbf{y}) = \min_{\mathbf{x} \in K} L(\mathbf{x}, \mathbf{y}) = \mathbf{b}^T \mathbf{y} + \min_{\mathbf{x} \in K} (\mathbf{a} - \mathbf{A}^T \mathbf{y})^T \mathbf{x}.$$

我们现在将使用以下容易验证的事实：对于任意 $\mathbf{d} \in \mathbb{R}^n$，有

$$\min_{\mathbf{x} \in K} \mathbf{d}^T \mathbf{x} = \begin{cases} 0, & \mathbf{d} \in K^*, \\ -\infty, & \mathbf{d} \notin K^*, \end{cases}$$

其中 $K^*$ 是在练习 6.15 中定义的对偶锥

$$K^* = \{\mathbf{z} \in \mathbb{R}^n : \mathbf{z}^T \mathbf{x} \geq 0 \text{ 对于任意 } \mathbf{x} \in K\}.$$

最后一个事实几乎是同义反复。如果 $\mathbf{d} \in K^*$，那么根据对偶锥的定义，对于任意 $\mathbf{x} \in K$，$\mathbf{d}^T \mathbf{x} \geq 0$，并且 $\mathbf{d}^T \mathbf{0} = 0$（回想一下 $\mathbf{0} \in K$，因为 $K$ 是一个非空闭锥），因此 $\min_{\mathbf{x} \in K} \mathbf{d}^T \mathbf{x} = 0$。另一方面，如果 $\mathbf{d} \notin K^*$，那么这意味着存在 $\mathbf{x}_0 \in K$ 使得 $\mathbf{d}^T \mathbf{x}_0 < 0$。因此，取任意 $\alpha > 0$，我们有 $\alpha \mathbf{x}_0 \in K$，并且我们得到 $\mathbf{d}^T (\alpha \mathbf{x}_0) = \alpha (\mathbf{d}^T \mathbf{x}_0) \to -\infty$ 当 $\alpha$ 趋于 $\infty$，因此 $\min_{\mathbf{x} \in K} \mathbf{d}^T \mathbf{x} = -\infty$。总之，对偶目标函数为

$$q(\mathbf{y}) = \begin{cases} \mathbf{b}^T \mathbf{y}, & \mathbf{a} - \mathbf{A}^T \mathbf{y} \in K^*, \\ -\infty, & \mathbf{a} - \mathbf{A}^T \mathbf{y} \notin K^*. \end{cases}$$

因此，对偶问题为

$$\begin{aligned} &(\mathrm{DC}) \quad \max \quad \mathbf{b}^T \mathbf{y} \\ &\qquad \quad \text{s.t.} \quad \mathbf{a} - \mathbf{A}^T \mathbf{y} \in K^*. \end{aligned}$$

我们现在可以调用凸问题的强对偶定理（定理 12.12）并陈述所谓的*锥对偶定理*的一个版本。

**定理 12.16（锥对偶定理）。** *考虑原始问题和对偶问题 (C) 和 (DC)。假设存在 $\mathbf{x} \in \operatorname{int}(K)$ 使得 $\mathbf{A} \mathbf{x} = \mathbf{b}$，并且问题 (C) 下方有界。那么对偶问题 (DC) 有一个最优解，并且我们有*

$$\operatorname{val}(C) = \operatorname{val}(DC).$$

#### 12.3.10 ■ 去噪

假设我们收到一个被噪声污染的信号。用数学术语表示，模型为

$$\mathbf{y} = \mathbf{x} + \mathbf{w},$$

其中 $\mathbf{x} \in \mathbb{R}^n$ 是无噪声信号，$\mathbf{w} \in \mathbb{R}^n$ 是未知的噪声向量，$\mathbf{y} \in \mathbb{R}^n$ 是观测到的已知向量。“干净”和“有噪声”信号的示例可以在图 12.2 中找到。

## 12.3. 示例

![](img/1c0463bdf4b5518c41bce363910ad9b5_327_0.png)

这些图是通过以下 MATLAB/Python 命令生成的

```
MATLAB
n=1000;
t=linspace(0,1,n)';
x=sin(10*t);
figure
plot(t,x,'LineWidth',1)
axis([0,1,-1.5,1.5]);
u1=0.5*sin(27*[1:n].^3)'+0.5;
u2=0.5*cos(13*[1:n].^3)'+0.5;
w=sqrt(-2*log(u1)).*cos(2*pi*u2)
y=x+0.05*w;
figure
plot(t,y,'LineWidth',1)
axis([0,1,-1.5,1.5]);
```

```
Python
import numpy as np
import numpy.linalg as la
import matplotlib.pyplot as plt
n = 1000
t = np.linspace(0, 1, num = n)
x = np.sin(10 * t)
plt.plot(t, x)
plt.axis([0, 1, -1.5, 1.5])
plt.show()
u1=.5*np.sin(27*np.arange(1,n+1)**3)+.5
u2=.5*np.cos(13*np.arange(1,n+1)**3)+.5
a = 2 * np.pi
w=np.sqrt(-2*np.log(u1))*np.cos(a*u2)
y = x + 0.05 * w
plt.plot(t,y)
plt.axis([0, 1, -1.5, 1.5])
plt.show()
```

目标是从观测向量 **y** 中重构出真实信号。一种常见的去噪方法是利用关于真实图像的一些先验信息。自然信息是信号的平滑性。这种信息可以通过添加一个二次惩罚函数来融入，该函数在某种意义上度量了信号的平滑性。例如，一种标准方法是求解优化问题

$$\min \|\mathbf{x} - \mathbf{y}\|^2 + \lambda \sum_{i=1}^{n-1} (x_i - x_{i+1})^2,$$

其中 $\lambda > 0$ 是某个预先确定的正则化参数。该问题也可以写成

$$\min \|\mathbf{x} - \mathbf{y}\|^2 + \lambda \|\mathbf{L}\mathbf{x}\|^2, \quad (12.24)$$

其中

$$\mathbf{L} = \begin{pmatrix} 1 & -1 & 0 & 0 & 0 & \cdots & 0 \\ 0 & 1 & -1 & 0 & 0 & \cdots & 0 \\ 0 & 0 & 1 & -1 & 0 & \cdots & 0 \\ 0 & 0 & 0 & 1 & -1 & \cdots & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 0 & 0 & 0 & 0 & 0 & 1 & -1 \end{pmatrix}.$$

问题 (12.24) 是一个正则化最小二乘问题（参见第 3.3 节），其最优解可以通过写出平稳性条件来推导

$$2(\mathbf{x} - \mathbf{y}) + 2\lambda \mathbf{L}^T \mathbf{L} \mathbf{x} = 0.$$

因此，

$$\mathbf{x} = (\mathbf{I} + \lambda \mathbf{L}^T \mathbf{L})^{-1} \mathbf{y}. \quad (12.25)$$

当 $\lambda = 100$ 时，该问题的解可以通过以下 MATLAB/Python 命令获得

```
MATLAB
L=zeros(n-1,n);
for i=1:n-1
    L(i,i)=1;
    L(i,i+1)=-1;
end
lambda=100;
xde=(eye(n)+lambda*L'*L)\y;
figure
plot(t,xde,'LineWidth',1);
axis([0,1,-1.5,1.5]);
```

```
Python
L = np.zeros((n-1, n))
for i in range(n-1):
    L[i, i] = 1
    L[i, i+1] = -1
lam = 100
xde = la.solve(np.eye(n) + lam * L.T @ L, y)
plt.plot(t, xde)
plt.axis([0, 1, -1.5, 1.5])
plt.show()
```

从而得到图 12.3 中所示的相对较好的重构结果。二次正则化方法并非对所有类型的信号都有效。例如，假设我们有一个由以下 MATLAB/Python 命令生成的含噪阶跃信号

```
MATLAB
x=zeros(n,1);
x(1:250)=1;
x(251:500)=3;
x(751:1000)=2;
```

```
Python
x = np.zeros((n,))
x[0:250] = 1
x[250:500] = 3
x[750:1000] = 2
```

## 12.3. 示例

```
figure
plot(1:n,x,'.')
axis([0,n,-1,4]);
u1=0.5*sin(27*[1:n].^3)'+0.5;
u2=0.5*cos(13*[1:n].^3)'+0.5;
a=2*pi;
w=sqrt(-2*log(u1)).*cos(a*u2);
y=x+0.05*w;
figure
plot(1:n,y,'.')
axis([0,n,-1,4]);
```

```
plt.plot(x,'.')
plt.axis([0, n, -1, 4])
plt.show()
u1=.5*np.sin(27*np.arange(1,n+1)**3)+.5
u2=.5*np.cos(13*np.arange(1,n+1)**3)+.5
a = 2 * np.pi
w=np.sqrt(-2*np.log(u1))*np.cos(a*u2)
y = x + 0.05 * w
plt.plot(y, '.')
plt.axis([0, n, -1, 4])
plt.show()
```

![](img/1c0463bdf4b5518c41bce363910ad9b5_329_0.png)

“真实”和“含噪”的阶跃信号如图 12.4 所示。不幸的是，无论选择的正则化参数 λ 取何值，二次正则化方法都无法产生良好的结果。事实上，正则化最小二乘解 (12.25) 并不是一个好的重构，因为它无法正确处理三个断点。原因是跳跃点对惩罚函数 ||Lx||² 贡献了较大的值，因为它们的值被平方了。因此，在某种意义上，正则化最小二乘解试图“平滑”跳跃点，导致了图 12.5 中的重构结果。

另一种能够克服此缺点的去噪方法是求解以下问题，其中正则化项采用 l₁-范数：

min||x−y||² + λ||Lx||₁. (12.26)

我们希望构造问题 (12.26) 的对偶问题。为此，注意该问题等价于优化问题

min_{x,z} ||x−y||² + λ||z||₁
s.t. z = Lx.

该问题的拉格朗日函数为

L(x, z, μ) = ||x−y||² + λ||z||₁ + μᵀ(Lx−z)
= ||x−y||² + (Lᵀμ)ᵀx + λ||z||₁ − μᵀz.

![](img/1c0463bdf4b5518c41bce363910ad9b5_330_0.png)

![](img/1c0463bdf4b5518c41bce363910ad9b5_330_1.png)

## 12.3. 示例

拉格朗日函数关于 $\mathbf{x}$ 和 $\mathbf{z}$ 是可分离的，因此我们可以分别进行最小化。$\|\mathbf{x} - \mathbf{y}\|^2 + (\mathbf{L}^T \boldsymbol{\mu})^T \mathbf{x}$ 关于 $\mathbf{x}$ 的最小值在梯度为零时达到，

$$2(\mathbf{x} - \mathbf{y}) + \mathbf{L}^T \boldsymbol{\mu} = 0,$$

因此 $\mathbf{x} = \mathbf{y} - \frac{1}{2} \mathbf{L}^T \boldsymbol{\mu}$。将此值代回拉格朗日函数的 $\mathbf{x}$ 部分，我们得到

$$\min_{\mathbf{x}} \|\mathbf{x} - \mathbf{y}\|^2 + (\mathbf{L}^T \boldsymbol{\mu})^T \mathbf{x} = -\frac{1}{4} \boldsymbol{\mu}^T \mathbf{L} \mathbf{L}^T \boldsymbol{\mu} + \boldsymbol{\mu}^T \mathbf{L} \mathbf{y}.$$

此外，

$$\min_{\mathbf{z}} \lambda \|\mathbf{z}\|_1 - \boldsymbol{\mu}^T \mathbf{z} = \begin{cases} 0, & \|\boldsymbol{\mu}\|_{\infty} \leq \lambda, \\ -\infty, & \text{else}. \end{cases}$$

综上所述，对偶目标函数为

$$q(\boldsymbol{\mu}) = \min_{\mathbf{x}, \mathbf{z}} L(\mathbf{x}, \mathbf{z}, \boldsymbol{\mu}) = \begin{cases} -\frac{1}{4} \boldsymbol{\mu}^T \mathbf{L} \mathbf{L}^T \boldsymbol{\mu} + \boldsymbol{\mu}^T \mathbf{L} \mathbf{y}, & \|\boldsymbol{\mu}\|_{\infty} \leq \lambda, \\ -\infty, & \text{else}. \end{cases}$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\frac{1}{4} \boldsymbol{\mu}^T \mathbf{L} \mathbf{L}^T \boldsymbol{\mu} + \boldsymbol{\mu}^T \mathbf{L} \mathbf{y} \\ \text{s.t.} \quad & \|\boldsymbol{\mu}\|_{\infty} \leq \lambda. \end{aligned} \quad (12.27)$$

由于对偶问题的可行集是一个盒子，我们可以采用梯度投影法来求解它。为此，我们需要知道其梯度的利普希茨常数的一个上界。为了找到这样一个上界，注意

$$\|\mathbf{L}\mathbf{x}\|^2 = \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 \leq 2 \left( \sum_{i=1}^{n-1} x_i^2 + \sum_{i=1}^{n-1} x_{i+1}^2 \right) \leq 4 \|\mathbf{x}\|^2.$$

因此

$$\lambda_{\max}(\mathbf{L}\mathbf{L}^T) = \lambda_{\max}(\mathbf{L}^T\mathbf{L}) \leq 4.$$

因此，由于 (12.27) 目标函数的梯度的利普希茨常数为 $\frac{1}{2} \lambda_{\max}(\mathbf{L}\mathbf{L}^T)$，由此可知利普希茨常数的上界为 2。其结果是，我们可以对问题 (12.27) 采用常数步长 $\frac{1}{2}$ 的梯度投影法，并且收敛性由定理 9.16 和 9.18 保证。具体来说，该方法将表示为

$$\boldsymbol{\mu}_{k+1} = P_C \left( \boldsymbol{\mu}_k - \frac{1}{4} \mathbf{L} \mathbf{L}^T \boldsymbol{\mu}_k + \frac{1}{2} \mathbf{L} \mathbf{y} \right),$$

其中

$$C = \{ \mathbf{z} \in \mathbb{R}^{n-1} : -\lambda \leq z_i \leq \lambda, i = 1, 2, \dots, n-1 \}.$$

如果梯度投影法的结果是 $\boldsymbol{\mu}^*$，那么原始最优解（在某个容差范围内）将是 $\mathbf{x}^* = \mathbf{y} - \frac{1}{2} \mathbf{L}^T \boldsymbol{\mu}^*$。以下是当 $\lambda = 1$ 时，采用 1000 次梯度投影法迭代的简短 MATLAB/Python 代码：

```
MATLAB
lam=1;
mu=zeros(n-1,1);
for i=1:1000
    mu=mu-0.25*L*(L'*mu)+0.5*(L*y);
    mu=lam*mu./max(abs(mu),lam);
end
xde=y-0.5*L'*mu;
figure
plot(1:n,xde,'.')
axis([0,n,-1,4])
```

```
Python
lam = 1
mu = np.zeros((n-1, ))
for i in range(1000):
    mu+=-0.25*L@(L.T@mu)+0.5*(L@y)
    d=np.maximum(np.abs(mu),lam)
    mu=lam*mu/d

xde = y - 0.5 * L.T @ mu
plt.plot(xde, '.')
plt.axis([0, n, -1, 4])
plt.show()
```

结果如图 12.6 所示。这个结果比任何二次正则化重构都要好得多，并且它很好地捕捉到了断点。

![](img/1c0463bdf4b5518c41bce363910ad9b5_332_0.png)

#### 12.3.11 ■ 线性分离问题的对偶

在第 8.2.3 节中，我们考虑了寻找一个最大间隔超平面来分离两组点的问题。我们假设给定的已分类点为 $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_m \in \mathbb{R}^n$。对于每个 $i$，我们给定一个标量 $y_i$，如果 $\mathbf{x}_i$ 属于 A 类，则 $y_i$ 等于 1，如果属于 B 类，则等于 -1。线性分离问题由下式给出

$$\min \quad \frac{1}{2}\|\mathbf{w}\|^2$$
$$\text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + \beta) \geq 1, \quad i = 1, 2, \dots, m. \tag{12.28}$$

公式 (12.28) 的缺点是它仅在两类点线性可分时才相关。然而，在许多实际情况中，两类点并非线性可分，在这种情况下，我们需要找到一个允许违反约束的公式，同时在目标函数中添加一个惩罚项，该惩罚项等于约束违反量的总和。新公式如下：

$$\min \quad \frac{1}{2}\|\mathbf{w}\|^2 + C \sum_{i=1}^m \xi_i$$
$$\text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + \beta) \geq 1 - \xi_i, \quad i = 1, 2, \dots, m,$$
$$\xi_i \geq 0, \quad i = 1, 2, \dots, m,$$

其中 $C > 0$ 是一个给定的参数。我们将问题改写为稍有不同的形式：

$$
\begin{aligned}
\min \quad & \frac{1}{2}\|\mathbf{w}\|^2 + C(\mathbf{e}^T \boldsymbol{\xi}) \\
\text{s.t.} \quad & \mathbf{Y}(\mathbf{Xw} + \beta \mathbf{e}) \geq \mathbf{e} - \boldsymbol{\xi}, \\
& \boldsymbol{\xi} \geq 0,
\end{aligned}
$$

其中 $\mathbf{Y} = \text{diag}(y_1, y_2, \dots, y_m)$，$\mathbf{X}$ 是一个 $m \times n$ 矩阵，其行向量为 $\mathbf{x}_1^T, \mathbf{x}_2^T, \dots, \mathbf{x}_m^T$。我们首先构造拉格朗日函数（$\boldsymbol{\alpha} \in \mathbb{R}^m_+$）

$$
\begin{aligned}
L(\mathbf{w}, \beta, \boldsymbol{\xi}, \boldsymbol{\alpha}) &= \frac{1}{2}\|\mathbf{w}\|^2 + C(\mathbf{e}^T \boldsymbol{\xi}) - \boldsymbol{\alpha}^T [\mathbf{YXw} + \beta \mathbf{Ye} - \mathbf{e} + \boldsymbol{\xi}] \\
&= \frac{1}{2}\|\mathbf{w}\|^2 - \mathbf{w}^T [\mathbf{X}^T \mathbf{Y} \boldsymbol{\alpha}] - \beta(\boldsymbol{\alpha}^T \mathbf{Ye}) + \boldsymbol{\xi}^T (C\mathbf{e} - \boldsymbol{\alpha}) + \boldsymbol{\alpha}^T \mathbf{e}.
\end{aligned}
$$

拉格朗日函数关于 $\mathbf{w}$、$\beta$ 和 $\boldsymbol{\xi}$ 是可分离的，因此

$$
q(\boldsymbol{\alpha}) = \left[ \min_{\mathbf{w}} \frac{1}{2}\|\mathbf{w}\|^2 - \mathbf{w}^T [\mathbf{X}^T \mathbf{Y} \boldsymbol{\alpha}] \right] + \left[ \min_{\beta} (-\beta(\boldsymbol{\alpha}^T \mathbf{Ye})) \right] + \left[ \min_{\boldsymbol{\xi} \geq 0} \boldsymbol{\xi}^T (C\mathbf{e} - \boldsymbol{\alpha}) \right] + \boldsymbol{\alpha}^T \mathbf{e}.
$$

由于

$$
\begin{aligned}
\min_{\mathbf{w}} \frac{1}{2}\|\mathbf{w}\|^2 - \mathbf{w}^T [\mathbf{X}^T \mathbf{Y} \boldsymbol{\alpha}] &= -\frac{1}{2}\boldsymbol{\alpha}^T \mathbf{YXX}^T \mathbf{Y} \boldsymbol{\alpha}, \\
\min_{\beta} (-\beta(\boldsymbol{\alpha}^T \mathbf{Ye})) &= \begin{cases} 0, & \boldsymbol{\alpha}^T \mathbf{Ye} = 0, \\ -\infty, & \text{其他情况}, \end{cases} \\
\min_{\boldsymbol{\xi} \geq 0} \boldsymbol{\xi}^T (C\mathbf{e} - \boldsymbol{\alpha}) &= \begin{cases} 0, & \boldsymbol{\alpha} \leq C\mathbf{e}, \\ -\infty, & \text{其他情况}, \end{cases}
\end{aligned}
$$

由此可得对偶目标函数为

$$
q(\boldsymbol{\alpha}) = \begin{cases} \boldsymbol{\alpha}^T \mathbf{e} - \frac{1}{2}\boldsymbol{\alpha}^T \mathbf{YXX}^T \mathbf{Y} \boldsymbol{\alpha}, & \boldsymbol{\alpha}^T \mathbf{Ye} = 0, \ 0 \leq \boldsymbol{\alpha} \leq C\mathbf{e}, \\ -\infty, & \text{其他情况}. \end{cases}
$$

因此，对偶问题为

$$
\begin{aligned}
\max \quad & \boldsymbol{\alpha}^T \mathbf{e} - \frac{1}{2}\boldsymbol{\alpha}^T \mathbf{YXX}^T \mathbf{Y} \boldsymbol{\alpha} \\
\text{s.t.} \quad & \boldsymbol{\alpha}^T \mathbf{Ye} = 0, \\
& 0 \leq \boldsymbol{\alpha} \leq C\mathbf{e}.
\end{aligned}
$$

我们也可以将对偶问题写成以下形式：

$$
\begin{aligned}
\max \quad & \sum_{i=1}^m \alpha_i - \frac{1}{2} \sum_{i=1}^m \sum_{j=1}^m \alpha_i \alpha_j y_i y_j (\mathbf{x}_i^T \mathbf{x}_j) \\
\text{s.t.} \quad & \sum_{i=1}^m y_i \alpha_i = 0, \\
& 0 \leq \alpha_i \leq C, \quad i = 1, 2, \dots, m.
\end{aligned}
$$

#### 12.3.12 几何规划示例

*几何规划*问题是一类如下形式的优化问题

其中 $f, g_1, g_2, \dots, g_m$ 是*正项式*，$b_1, b_2, \dots, b_p$ 是*单项式*，$\beta_1, \beta_2, \dots, \beta_m$，$\gamma_1, \gamma_2, \dots, \gamma_p$ 是正实数。在几何规划的背景下，单项式是形如 $\phi(\mathbf{x}) = c \prod_{j=1}^n x_j^{\alpha_j}$ 的函数 $\phi : \mathbb{R}^n_{++} \to \mathbb{R}$，其中 $c > 0$ 且 $\alpha_1, \alpha_2, \dots, \alpha_n \in \mathbb{R}$。正项式是单项式的和。几何规划问题不是凸问题，但它们可以很容易地转化为凸优化问题。此外，它们的对偶可以通过一个巧妙的论证显式地推导出来。我们不在最一般的情况下展示推导过程，而是通过一个简单的例子来说明。考虑几何规划问题

$$
\begin{aligned}
\min \quad & \frac{1}{t_1 t_2 t_3} + t_2 t_3 \\
\text{s.t.} \quad & 2t_1 t_3 + t_1 t_2 \leq 4, \\
& t_1, t_2, t_3 > 0.
\end{aligned}
$$

我们将进行变量替换 $t_i = e^{x_i}$，这将问题转化为

$$
\begin{aligned}
\min_{x_1, x_2, x_3} \quad & e^{-x_1 - x_2 - x_3} + e^{x_2 + x_3} \\
\text{s.t.} \quad & e^{\ln 2 + x_1 + x_3} + e^{x_1 + x_2} \leq 4.
\end{aligned}
$$

转化后的问题是凸问题，因此我们展示了如何将非凸的几何规划问题转化为凸问题。为了找到这个问题的对偶，我们将考虑以下等价问题：

$$
\begin{aligned}
\min \quad & e^{y_1} + e^{y_2} \\
\text{s.t.} \quad & e^{y_3} + e^{y_4} \leq 4, \\
& y_1 = -x_1 - x_2 - x_3, \\
& y_2 = x_2 + x_3, \\
& y_3 = x_1 + x_3 + \ln 2, \\
& y_4 = x_1 + x_2.
\end{aligned} \quad (12.29)
$$

我们现在将构造拉格朗日函数。第一个约束将与非负乘子 $w$ 相关联，对于四个线性约束，我们关联拉格朗日乘子 $u_1, u_2, u_3, u_4$：

$$
\begin{aligned}
L(\mathbf{y}, \mathbf{x}, w, \mathbf{u}) &= e^{y_1} + e^{y_2} + w(e^{y_3} + e^{y_4} - 4) - u_1(y_1 + x_1 + x_2 + x_3) \\
&\quad - u_2(y_2 - x_2 - x_3) - u_3(y_3 - x_1 - x_3 - \ln 2) - u_4(y_4 - x_1 - x_2) \\
&= [e^{y_1} - u_1 y_1] + [e^{y_2} - u_2 y_2] \\
&\quad + [w e^{y_3} - u_3 y_3] + [w e^{y_4} - u_4 y_4] \\
&\quad - x_1(u_1 - u_3 - u_4) - x_2(u_1 - u_2 - u_4) - x_3(u_1 - u_2 - u_3) \\
&\quad + (\ln 2)u_3 - 4w.
\end{aligned}
$$

我们将使用以下简单但技术性的引理。注意，我们采用约定 $0 \ln 0 = 0$。

> **引理 12.17.** *设 $\lambda \geq 0$ 且 $a \in \mathbb{R}$。则*
> $$
> \min_{y \in \mathbb{R}} [\lambda e^y - ay] = \begin{cases} a - a \ln\left(\frac{a}{\lambda}\right), & \lambda > 0, \quad a \geq 0, \\ 0, & \lambda = a = 0, \\ -\infty, & \lambda \geq 0, \quad a < 0, \\ -\infty, & \lambda = 0, \quad a > 0. \end{cases}
> $$
> *如果 $\lambda > 0$ 且 $a > 0$，则最优解为 $y = \ln\left(\frac{a}{\lambda}\right)$。*

## 12.3. 示例

证明。如果 $\lambda = 0$，那么显然，最小值为 0 当且仅当 $a = 0$，否则为 $-\infty$。如果 $\lambda > 0$，则

$$
\min_{y \in \mathbb{R}} [\lambda e^y - ay] = \lambda \min_{y \in \mathbb{R}} \left[ e^y - \frac{a}{\lambda} y \right],
$$

并且两个最小化问题的最优解是相同的。如果 $a < 0$，那么最小值为 $-\infty$，因为取 $y \to -\infty$ 可得目标函数趋于 $-\infty$。如果 $a = 0$，则（未达到的）最小值为 0。如果 $a > 0$，那么最优解是驻点，即方程 $e^y = \frac{a}{\lambda}$ 的解，也就是 $y = \ln\left(\frac{a}{\lambda}\right)$。将此表达式代回目标函数，我们得到最优值为

$$
\lambda \left[ \frac{a}{\lambda} - \frac{a}{\lambda} \ln\left(\frac{a}{\lambda}\right) \right] = a - a \ln\left(\frac{a}{\lambda}\right). \quad \square
$$

基于引理 12.17 以及关系式

$$
\min_{x_1} [-x_1(u_1 - u_3 - u_4)] = \begin{cases} 0, & u_1 - u_3 - u_4 = 0, \\ -\infty, & \text{其他情况}, \end{cases}
$$
$$
\min_{x_2} [-x_2(u_1 - u_2 - u_4)] = \begin{cases} 0, & u_1 - u_2 - u_4 = 0, \\ -\infty, & \text{其他情况}, \end{cases}
$$
$$
\min_{x_3} [-x_3(u_1 - u_2 - u_3)] = \begin{cases} 0, & u_1 - u_2 - u_3 = 0, \\ -\infty, & \text{其他情况}, \end{cases}
$$

我们得到对偶问题为

$$
\max \quad u_1 - u_1 \ln u_1 + u_2 - u_2 \ln u_2 + u_3 - u_3 \ln\left(\frac{u_3}{w}\right) + u_4 - u_4 \ln\left(\frac{u_4}{w}\right) + (\ln 2)u_3 - 4w
$$
$$
\text{s.t.} \quad u_1 - u_3 - u_4 = 0,
$$
$$
\quad u_1 - u_2 - u_4 = 0,
$$
$$
\quad u_1 - u_2 - u_3 = 0,
$$
$$
\quad u_1, u_2, u_3, u_4, w \geq 0.
$$

为了使问题定义良好并与引理 12.17 保持一致，函数 $-u \ln\left(\frac{u}{w}\right)$ 在 $u = w = 0$ 时取值为 0，在 $u > 0, w = 0$ 时取值为 $-\infty$。

有趣的是，我们实际上可以求解这个对偶问题。确实，注意到目标函数中依赖于 $w$ 的表达式是

$$
(u_3 + u_4) \ln w - 4w,
$$

我们推断在最优解处 $w = \frac{u_3 + u_4}{4}$。对偶问题的约束意味着 $u_2 = u_3 = u_4$ 且 $u_1 = 2u_2$。因此，记 $u_2, u_3, u_4$ 的共同值为 $\alpha (\geq 0)$，我们得出 $u_1 = 2\alpha$ 且 $w = \frac{\alpha}{2}$。将其代入对偶问题，我们得到对偶问题简化为一维问题

$$
\max \{3(1 - \ln 2)\alpha - 3\alpha \ln(\alpha) : \alpha \geq 0\}.
$$

该问题的最优解在导数为零的点达到，

$$
3(1 - \ln 2) - 3 - 3 \ln \alpha = 0,
$$

即在 $\alpha = \frac{1}{2}$ 处，因此

$$
u_1 = 1, \quad u_2 = u_3 = u_4 = \frac{1}{2}, \quad w = \frac{1}{4}.
$$

我们也可以找到原问题的最优解。为此，我们将首先计算最优的 $y_1, y_2, y_3, y_4$：

$$y_1 = \ln u_1 = 0, \quad y_2 = \ln u_2 = -\ln 2, \quad y_3 = \ln \left(\frac{u_3}{w}\right) = \ln 2, \quad y_4 = \ln \left(\frac{u_4}{w}\right) = \ln 2.$$

因此，根据 (12.29) 的约束条件，我们有

$$\begin{aligned} x_1 + x_2 + x_3 &= 0, \\ x_2 + x_3 &= -\ln 2, \\ x_1 + x_3 &= 0, \\ x_1 + x_2 &= \ln 2, \end{aligned}$$

其解为 $x_1 = \ln 2, x_2 = 0, x_3 = -\ln 2$。因此，原问题的最优解为

$$t_1 = e^{x_1} = 2, \quad t_2 = e^{x_2} = 1, \quad t_3 = e^{x_3} = \frac{1}{2}.$$

### 习题

12.1. 考虑凸优化问题

$$\begin{aligned} \min \quad & x_1^2 + 0.5x_2^2 + x_1x_2 - 2x_1 - 3x_2 \\ \text{s.t.} \quad & x_1 + x_2 \leq 1. \end{aligned}$$

- (i) 找出一个对偶问题并求解。
- (ii) (o) 找出原问题的一个最优解。

12.2. 写出以下问题的对偶问题

$$\begin{aligned} \min \quad & x_1 - 4x_2 + x_3^4 \\ \text{s.t.} \quad & x_1 + x_2 + x_3^2 \leq 2, \\ & x_1 \geq 0, \\ & x_2 \geq 0. \end{aligned}$$

求解该对偶问题。

12.3. 考虑问题

$$\begin{aligned} \min \quad & x_1^2 + 2x_2^2 + 2x_1x_2 + x_1 - x_2 - x_3 \\ \text{s.t.} \quad & x_1 + x_2 + x_3 \leq 1, \\ & x_3 \leq 1. \end{aligned}$$

- (i) 该问题是凸问题吗？
- (ii) 找出一个对偶问题并求解。
- (iii) (o) 利用对偶最优解，找出原问题的一个最优解。

12.4. 考虑问题

$$\begin{aligned} \min \quad & x_1^2 + x_2^2 \\ \text{s.t.} \quad & x_1 + x_2 \geq 1. \end{aligned}$$

- (i) 该问题是凸问题吗？
- (ii) 该问题是否存在最优解？
- (iii) 写出一个对偶问题。求解它。
- (iv) 利用对偶性，找出原问题的一个最优解。

12.5. (•) 考虑问题

$$\begin{aligned} \min \quad & 3x_1^2 + x_1x_2 + 2x_2^2 \\ \text{s.t.} \quad & 3x_1^2 + x_1x_2 + 2x_2^2 + x_1 - x_2 \geq 1, \\ & x_1 \geq 2x_2. \end{aligned}$$

- (i) 该问题是凸问题吗？
- (ii) 找出一个对偶问题。该对偶问题是凸问题吗？

12.6. 找出以下凸优化问题的对偶问题

$$\begin{aligned} \min \quad & \sum_{i=1}^n (x_i \ln x_i - x_i) \\ \text{s.t.} \quad & \mathbf{Ax} \leq \mathbf{b}, \\ & \mathbf{x} > \mathbf{0}, \end{aligned}$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m$。

12.7. 找出以下凸最小化问题的对偶问题：

$$\begin{aligned} \min \quad & \sum_{i=1}^n (a_i x_i^2 + b_i x_i + e^{\alpha_i x_i}) \\ \text{s.t.} \quad & \sum_{i=1}^n x_i = 1, \end{aligned}$$

其中 $\mathbf{a}, \boldsymbol{\alpha} \in \mathbb{R}_{++}^n, \mathbf{b} \in \mathbb{R}^n$。

12.8. 考虑凸优化问题

$$\begin{aligned} \min \quad & \sum_{j=1}^n x_j \ln \frac{x_j}{c_j} \\ \text{s.t.} \quad & \mathbf{Ax} \geq \mathbf{b}, \\ & \sum_{j=1}^n x_j = 1, \\ & \mathbf{x} > \mathbf{0}, \end{aligned}$$

其中 $\mathbf{c} > \mathbf{0}, \mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m$。找出一个对偶问题。

12.9. 考虑以下问题（也称为*二阶锥规划*）：

$$\begin{aligned} \min \quad & \mathbf{g}^T \mathbf{x} \\ \text{s.t.} \quad & \|\mathbf{A}_i \mathbf{x} + \mathbf{b}_i\| \leq \mathbf{c}_i^T \mathbf{x} + d_i, \quad i = 1, 2, \ldots, k, \end{aligned}$$

其中 $\mathbf{g} \in \mathbb{R}^n, \mathbf{A}_i \in \mathbb{R}^{m_i \times n}, \mathbf{b}_i \in \mathbb{R}^{m_i}, \mathbf{c}_i \in \mathbb{R}^n, d_i \in \mathbb{R}, i = 1, 2, \ldots, k$。找出一个对偶问题。

12.10. (•) 考虑原优化问题

$$\begin{aligned} \min \quad & \sum_{j=1}^n \frac{c_j}{x_j} \\ \text{s.t.} \quad & \mathbf{a}^T \mathbf{x} \leq b, \\ & \mathbf{x} > \mathbf{0}, \end{aligned}$$

其中 $\mathbf{a} \in \mathbb{R}_{++}^n, \mathbf{c} \in \mathbb{R}_{++}^n, b \in \mathbb{R}_{++}$。

- (i) 找出一个具有单一对偶决策变量的对偶问题。
- (ii) 求解对偶问题和原问题。

12.11. 考虑以下关于变量 $\alpha \in \mathbb{R}$ 和 $\mathbf{q} \in \mathbb{R}^n$ 的优化问题：

$$\begin{aligned} \min \quad & \alpha \\ \text{(P)} \quad \text{s.t.} \quad & \mathbf{A}\mathbf{q} = \alpha \mathbf{f}, \\ & \|\mathbf{q}\|^2 \leq \varepsilon, \end{aligned}$$

其中 $\mathbf{A} \in \mathbb{R}^{m \times n}, 0 \neq \mathbf{f} \in \mathbb{R}^m, \varepsilon \in \mathbb{R}_{++}$。另外假设 $\mathbf{A}$ 的行是线性无关的。

- (i) 解释为什么问题 (P) 满足强对偶性。
- (ii) 找出问题 (P) 的一个对偶问题。（不要为二次约束分配拉格朗日乘子。）
- (iii) 求解在 (ii) 中得到的对偶问题。
- (iv) (o) 利用对偶最优解，找出问题 (P) 的最优解。

12.12. 令 $\mathbf{a} \in \mathbb{R}^n_{++}$，考虑问题

$$\begin{aligned} \min \quad & \sum_{i=1}^n -\log(x_i + a_i) \\ \text{s.t.} \quad & \sum_{i=1}^n x_i = 1, \\ & \mathbf{x} \geq 0. \end{aligned}$$

找出一个具有单一对偶决策变量的对偶问题。强对偶性是否成立？

12.13. 令 $\mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3 \in \mathbb{R}^n$，考虑费马-韦伯问题

$$\min \{\|\mathbf{x} - \mathbf{a}_1\| + \|\mathbf{x} - \mathbf{a}_2\| + \|\mathbf{x} - \mathbf{a}_3\|\}.$$

找出一个对偶问题。

12.14. 找出以下原问题的对偶问题：

$$\begin{aligned} \min \quad & \sum_{i=1}^n x_i \ln\left(\frac{x_i}{a_i}\right) + \|\mathbf{x}\|^2 + 2\mathbf{a}^T\mathbf{x} \\ \text{s.t.} \quad & \mathbf{x}^T\mathbf{A}\mathbf{x} + 2\mathbf{b}^T\mathbf{x} + c \leq 0, \\ & \mathbf{x} \geq 0, \end{aligned}$$

其中 $\alpha \in \mathbb{R}^n_{++}, \mathbf{a} \in \mathbb{R}^n, \mathbf{A} \succ 0, \mathbf{b} \in \mathbb{R}^n, c \in \mathbb{R}$。

12.15. 令 $\mathbf{a}_1, \mathbf{a}_2, \dots, \mathbf{a}_m \in \mathbb{R}^n$ 且 $b_1, b_2, \dots, b_m \in \mathbb{R}$，考虑寻找多面体 $S = \{\mathbf{x} \in \mathbb{R}^n : \mathbf{a}_i^T\mathbf{x} < b_i, i = 1, 2, \dots, m\}$ 的所谓解析中心的问题，其形式为

$$\text{(A)} \quad \min \left\{ -\sum_{i=1}^m \ln(b_i - \mathbf{a}_i^T\mathbf{x}) : \mathbf{x} \in S \right\}.$$

找出 (A) 的一个对偶问题。

12.16. 令 $f : \mathbb{R}^n \to \mathbb{R}$ 定义为（$k$ 是一个小于 $n$ 的正整数）

$$f(\mathbf{x}) = \sum_{i=1}^k x_{[i]},$$

其中 $x_{[i]}$ 是向量 $\mathbf{x}$ 中第 $i$ 大的值。我们在例 7.27 中已经看到 $f$ 是凸函数。

- (i) 证明对于任意 $\mathbf{x} \in \mathbb{R}^n$，$f(\mathbf{x})$ 是以下问题的最优值

$$\begin{aligned} (\mathrm{P}) \quad & \max \quad \mathbf{x}^T \mathbf{y} \\ & \text { s.t. } \quad \mathbf{e}^T \mathbf{y}=k, \\ & \quad \quad \quad 0 \leq \mathbf{y} \leq \mathbf{e} . \end{aligned}$$

- (ii) 对于任意 $\alpha \in \mathbb{R}$，证明 $f(\mathbf{x}) \leq \alpha$ 当且仅当存在 $\lambda \in \mathbb{R}_+^n$ 和 $u \in \mathbb{R}$ 使得

$$k u+\mathbf{e}^T \lambda \leq \alpha, \quad u \mathbf{e}+\lambda \geq \mathbf{x} .$$

- (iii) 令 $\mathbf{Q} \in \mathbb{R}^{n \times n}$ 是一个正定矩阵。找出以下问题的对偶问题

$$\begin{aligned} & \min \quad \mathbf{x}^T \mathbf{Q} \mathbf{x} \\ & \text { s.t. } \quad f(\mathbf{x}) \leq \alpha . \end{aligned}$$

12.17. 考虑不等式约束问题

$$f^*=\min _{\text { s.t. }} f(\mathbf{x}) \quad g_i(\mathbf{x}) \leq 0, \quad i=1,2, \ldots, m,$$

其中 $f, g_1, g_2, \ldots, g_m$ 是 $\mathbb{R}^n$ 上的凸函数。假设存在 $\hat{\mathbf{x}} \in \mathbb{R}^n$ 使得

$$g_i(\hat{\mathbf{x}})<0, \quad i=1,2, \ldots, m,$$

并且该问题有下界，即 $f^*>-\infty$。同时考虑由下式给出的对偶问题

$$\max \{q(\lambda): \lambda \in \operatorname{dom}(q)\},$$

其中 $q(\lambda)=\min _{\mathbf{x}} L(\mathbf{x}, \lambda), \operatorname{dom}(q)=\left\{\lambda \in \mathbb{R}_+^m: \min L(\mathbf{x}, \lambda)>-\infty\right\}$。令 $\lambda^*$ 是对偶问题的一个最优解。证明

$$\sum_{i=1}^m \lambda_i^* \leq \frac{f(\hat{\mathbf{x}})-f^*}{\min _{i=1,2, \ldots, m}\left(-g_i(\hat{\mathbf{x}})\right)} .$$

12.18. 考虑优化问题（约定 $0 \ln 0=0$）

$$\begin{aligned} & \min \quad x_1+2 x_2+3 x_3+4 x_4+\sum_{i=1}^4 x_i \ln x_i \\ & \text { s.t. } \quad \sum_{i=1}^4 x_i=1, \\ & \quad \quad \quad x_1, x_2, x_3, x_4 \geq 0 . \end{aligned}$$

- (i) 证明该问题不可能有多于一个最优解。
- (ii) 找出一个具有单一对偶决策变量的对偶问题。
- (iii) 求解该对偶问题。
- (iv) (o) 找出原问题的最优解。

12.19. 找出以下优化问题的对偶问题

$$\begin{aligned} & \min \quad x_1+2 x_2^2+x_3^2+\sqrt{4 x_1^2+x_1 x_3+x_3^2+2} \\ & \text { s.t. } \quad x_1+x_2^2+4 x_3^2 \leq 5, \\ & \quad \quad \quad x_1+x_2+x_3 \leq 15 . \end{aligned}$$

#### 12.20. (•) 考虑问题

$$\min x_1^2 - x_2^4 + x_3^2 + \sqrt{x_1^2 + x_3^2}$$
$$\text{s.t.} \quad x_1^2 + x_2^4 + x_3^2 + x_3 \leq 4.$$

- (i) 找出一个对偶问题。
- (ii) 该对偶问题是否是凸的？

#### 12.21. 考虑优化问题

(P) $\min -6x_1 + 2x_2 + 4x_3^2$
$$\text{s.t.} \quad 2x_1 + 2x_2 + x_3 \leq 0,$$
$$-2x_1 + 4x_2 + x_3^2 = 0,$$
$$x_2 \geq 0.$$

- (i) 该问题是否是凸的？
- (ii) 为问题 (P) 找出一个对偶问题。不要为约束 $x_2 \geq 0$ 分配拉格朗日乘子。
- (iii) 求出对偶问题的最优解。

#### 12.22. (•) 考虑以下优化问题：

(P) $\min_{\mathbf{x} \in \mathbb{R}^n, t \in \mathbb{R}} \frac{1}{2} \|\mathbf{x}\|_2^2 + ct$
$$\text{s.t.} \quad \mathbf{Ax} = \mathbf{b} + t\mathbf{e},$$
$$t \geq 0,$$
其中 $\mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m, c \in \mathbb{R}$，并且通常 $\mathbf{e}$ 是全1向量。另外假设 $\mathbf{A}$ 的行是线性无关的。

- (i) 为问题 (P) 找出一个对偶问题（不要为非负约束分配拉格朗日乘子）。
- (ii) 求解在 (i) 中得到的对偶问题。
- (iii) 求出问题 (P) 的最优解。

## 12.23. 考虑优化问题（约定 $0 \log 0 = 0$）

$$\min \mathbf{a}^T \mathbf{x} + \sum_{i=1}^n x_i \log x_i$$
$$\text{s.t.} \quad \mathbf{x} \in \Delta_n,$$
其中 $\mathbf{a} \in \mathbb{R}^n$，$\Delta_n$ 是单位单纯形。

- (i) 证明该问题不可能有超过一个最优解。
- (ii) 找出一个具有单个对偶决策变量的对偶问题。
- (iii) 求解该对偶问题。
- (iv) (o) 求出原始问题的最优解。

## 12.24. (•) 设 $\mathbf{E} \in \mathbb{R}^{k \times n}, \mathbf{f} \in \mathbb{R}^n, \mathbf{a} \in \mathbb{R}^m, \mathbf{A} \in \mathbb{R}^{m \times n}, \mathbf{b} \in \mathbb{R}^m_+$，以及 $\mathbf{c}_1, \mathbf{c}_2, \dots, \mathbf{c}_p \in \mathbb{R}^n$。考虑问题

(P) $\min_{\mathbf{x} \in \mathbb{R}^n, \mathbf{z} \in \mathbb{R}^m} \frac{1}{2} \|\mathbf{Ex}\|^2 + \frac{1}{2} \|\mathbf{z}\|^2 + \mathbf{f}^T \mathbf{x} + \mathbf{a}^T \mathbf{z} + \sum_{i=1}^p e^{\mathbf{c}_i^T \mathbf{x}}$
$$\text{s.t.} \quad \mathbf{Ax} + \mathbf{z} = \mathbf{b},$$
$$\mathbf{z} \geq 0.$$
假设 $\mathbf{E}$ 具有满列秩。

- (a) 证明问题 (P) 存在全局最小值点。
- (b) 写出问题 (P) 的一个对偶问题。

#### 12.25. 考虑问题

$$\min_{\mathbf{x},\mathbf{y}\in\mathbb{R}^n} \sqrt{\|\mathbf{x}\|^2+4}+\mathbf{a}^T\mathbf{y}+\|\mathbf{x}\|$$
$$\text{s.t.} \quad \mathbf{B}\mathbf{x}+\mathbf{C}\mathbf{y}\leq\mathbf{d},$$
$$\|\mathbf{y}\|\leq 1,$$
其中 $\mathbf{a}\in\mathbb{R}^n$, $\mathbf{B},\mathbf{C}\in\mathbb{R}^{m\times n}$, $\mathbf{d}\in\mathbb{R}^m$。找出一个对偶问题。

#### 12.26. 考虑以下凸优化问题：

$$(\text{P}) \quad \min_{\mathbf{x}\geq 0} \|\mathbf{A}\mathbf{x}+\mathbf{b}\|_2+\|\mathbf{L}\mathbf{x}\|_1+\|\mathbf{M}\mathbf{x}\|_2^2+\sum_{i=1}^n x_i\log x_i$$
其中 $\mathbf{A}\in\mathbb{R}^{m\times n}$, $\mathbf{b}\in\mathbb{R}^m$, $\mathbf{L}\in\mathbb{R}^{p\times n}$, $\mathbf{M}\in\mathbb{R}^{q\times n}$。写出问题 (P) 的一个对偶问题。不要进行任何会破坏问题凸性的变换。

#### 12.27. 考虑问题

$$(\text{G}) \quad \min_{\mathbf{x}} \mathbf{x}^T\mathbf{Q}\mathbf{x}+2\mathbf{b}^T\mathbf{x}$$
$$\text{s.t.} \quad \mathbf{x}^T\mathbf{Q}\mathbf{x}+2\mathbf{c}^T\mathbf{x}+d\leq 0,$$
其中 $\mathbf{Q}\in\mathbb{R}^{n\times n}$ 是正定矩阵，$\mathbf{b},\mathbf{c}\in\mathbb{R}^n$，且 $d\in\mathbb{R}$。

- (a) 在数据（$\mathbf{Q},\mathbf{b},\mathbf{c},d$）满足什么（显式）条件时，问题是可行的？
- (b) (o) 在数据（$\mathbf{Q},\mathbf{b},\mathbf{c},d$）满足什么（显式）条件时，强对偶性成立？
- (c) 为问题 (G) 找出一个单变量的对偶问题。
- (d) (o) 假设 $\mathbf{Q}=\mathbf{I}$。假设 (b) 部分的条件成立，求出原始问题 (G) 的最优解。**提示：** 将问题重新表述为寻找某点在某集合上的正交投影问题。

## 12.28. ($\bullet$) 考虑以下关于变量 $\mathbf{x},y$ 的问题：

$$(P) \quad \min_{\mathbf{x}\in\mathbb{R}^n,y\in\mathbb{R}} \left\{\frac{1}{2}\mathbf{x}^T\mathbf{Q}\mathbf{x} : \mathbf{A}\mathbf{x}+y\mathbf{b}=\mathbf{d}\right\},$$
其中 $\mathbf{A}\in\mathbb{R}^{m\times n}$, $\mathbf{b},\mathbf{d}\in\mathbb{R}^m$，且 $\mathbf{Q}\in\mathbb{R}^{n\times n}$ 是正定矩阵。假设 $\mathbf{A}$ 具有满行秩。

- (a) 写出问题 (P) 的一个对偶问题，使得强对偶性成立。解释为什么强对偶性成立。
- (b) 问题 (P) 是否具有唯一的最优解？如果答案是“是”，则证明这一点。否则，给出一个 $\mathbf{Q},\mathbf{A},\mathbf{b},\mathbf{d}$ 的例子，使得最优解不唯一。
- (c) 写出使用恒定步长求解问题 (P) 的投影梯度法：明确描述一般的更新步骤，包括梯度、正交投影和步长。
- (d) 求出对偶问题的最优解。
- (e) 求出原始问题的最优解。

#### 12.29. (•) 考虑问题

(P1) $\min_{\mathbf{x}} \left\{ \sum_{i=1}^{n} e^{\alpha_i x_i} : \sum_{i=1}^{n} x_i \geq 1 \right\}$,
其中 $\alpha_1, \alpha_2, \dots, \alpha_n > 0$。

- (a) 写出问题 (P1) 的 KKT 条件。
- (b) 无需解出问题，证明该问题至多有一个最优解。
- (c) 问题 (P1) 的目标函数是否是强制的？
- (d) 求出问题 (P1) 的最优解。
- (e) 现在考虑问题

(P2) $\min_{\mathbf{x}} \left\{ \sum_{i=1}^{n} e^{\alpha_i x_i} : \sum_{i=1}^{n} x_i = 1, x_i \geq 0 \right\}$,
其中对任意 $i$ 有 $\alpha_i > 0$。找出问题 (P2) 的一个具有单个变量的对偶问题。解释为什么强对偶性成立。

#### 12.30. 考虑问题

(P) $\min \frac{\sum_{i=1}^{n} a_i x_i - \sum_{i=1}^{n} \sqrt{x_i}}{\sum_{i=1}^{n} x_i = 1, x_i \geq 0, i = 1, 2, \dots, n}$,
其中 $a_1, a_2, \dots, a_n \in \mathbb{R}$。

- (a) 找出一个具有单个变量的对偶问题，并解释为什么强对偶性成立。
- (b) 解释如何利用 (a) 部分中对偶问题的最优解来求解原始问题。

#### 12.31. (•) 考虑优化问题

(P) $\min_{\mathbf{x} \in \mathbb{R}^n} \left\{ \frac{1}{2} \|\mathbf{x} - \mathbf{d}\|^2 + \|\mathbf{Ax}\| \right\}$,
其中 $\mathbf{d} \in \mathbb{R}^n$ 且 $\mathbf{A} \in \mathbb{R}^{m \times n}$。

- (a) 找出问题 (P) 的一个对偶问题。
- (b) 假设 $\mathbf{AA}^T = \mathbf{I}$。求出对偶问题以及原始问题 (P) 的最优解。

#### 12.32. 考虑优化问题

(P) $\min \left\{ \sum_{i=1}^{n} x_i \log x_i + \mathbf{c}^T \mathbf{x} : \mathbf{Bx} = 0, \sum_{i=1}^{n} x_i = 1, \mathbf{x} \geq 0 \right\}$,
其中 $\mathbf{c} \in \mathbb{R}^n$ 且 $\mathbf{B} \in \mathbb{R}^{m \times n}$。找出问题 (P) 的一个形如

$\max \{ q(\mathbf{y}) : \mathbf{y} \in \mathbb{R}^m \}$ 的对偶问题,
其中 $q : \mathbb{R}^m \to \mathbb{R}$ 是一个显式给出的凹函数。

## 12.33. 设 $\alpha \in \mathbb{R}_{++}$ 并定义集合
$$T_{\alpha} = \left\{ \mathbf{x} \in \mathbb{R}^n : \sum_{j=1}^n x_j = 1, 0 \le x_j \le \alpha \right\}.$$
- (i) (o) 对于 $\alpha$ 的哪些值，集合 $T_{\alpha}$ 非空？
- (ii) 找出一个具有单个对偶决策变量的对偶问题，用于求解给定向量 $\mathbf{y} \in \mathbb{R}^n$ 在 $T_{\alpha}$ 上的正交投影。
- (iii) 编写一个 MATLAB/Python 函数，用于基于 (ii) 中找到的对偶问题计算在集合 $T_{\alpha}$ 上的正交投影。函数调用形式为
`xp=proj_bound(y, alpha)`
其中 y 是应被投影到 $T_{\alpha}$ 上的点，xp 是得到的投影。该函数应检查集合 $T_{\alpha}$ 是否非空。
- (iv) 编写一个基于 CVX/CVXPY 的函数，用于求解在 $T_{\alpha}$ 上的正交投影。函数调用形式为
`xp=proj_bound_cvx(y, alpha)`
- (v) (o) 使用在 (iii) 和 (iv) 部分构建的 MATLAB/Python 函数，计算向量 $(0.5, 0.7, 0.1, 0.3, 0.1)^T$ 在 $T_{0.3}$ 上的正交投影。
- (vi) 使用以下命令比较两个函数在具有 10000 个变量的问题上的 CPU 时间：

```
MATLAB
rand('seed', 314);
n=10000;
x=rand(n,1);
tic,proj_bound(x, 0.01);toc
tic,proj_bound_cvx(x, 0.01);toc

Python
import numpy as np
np.random.seed(52)
n = 10000
x=np.random.uniform(0,1,size=(n,))
%timeit proj_bound(x, 0.01)
%timeit proj_bound_cvx(x, 0.01)
```

### 部分问题的完整解答与最终答案

12.1. (ii) 最优解 $(x_1, x_2) = (-1, 2)$。
12.3. (ii) 最优解 $(x_1, x_2, x_3) = (-1.5, 1, 1)$。
12.4. (i) 该问题不是凸的，因为目标函数不是凸的。事实上，目标函数的海森矩阵是 $\begin{pmatrix} 12x_1^2 & 0 \\ 0 & -4 \end{pmatrix}$，由于其对角线上有一个负数，因此不是半正定的。
(ii) 该问题是在一个非空紧集（实际上是一个闭球）上最小化一个连续函数。因此，根据魏尔斯特拉斯定理（定理 2.30），该问题存在最优解。
(iii) 该问题的拉格朗日函数为
$$L(x_1, x_2, \lambda) = x_1^4 - 2x_2^2 - x_2 + \lambda(x_1^2 + x_2^2 + x_2) = x_1^4 + \lambda x_1^2 + (\lambda - 2)x_2^2 + (\lambda - 1)x_2.$$
利用拉格朗日函数的可分离性，我们有
$$q(\lambda) = \min_{x_1, x_2} L(x_1, x_2, \lambda) = \min_{x_1} \{x_1^4 + \lambda x_1^2\} + \min_{x_2} \{(\lambda - 2)x_2^2 + (\lambda - 1)x_2\}.$$现在，

$$\min_{x_2} \{(\lambda-2)x_2^2 + (\lambda-1)x_2\} = \begin{cases} -\infty, & \lambda \le 2, \\ -\frac{(\lambda-1)^2}{4(\lambda-2)}, & \lambda > 2, \end{cases}$$

并且对于 $\lambda > 2$，我们有

$$\min_{x_1} \{x_1^4 + \lambda x_1^2\} = 0.$$

因此，我们得到对偶问题为

$$\max \left\{ -\frac{(\lambda-1)^2}{4(\lambda-2)} : \lambda > 2 \right\}.$$

为了求解对偶问题，我们首先注意到目标函数的导数为 $-\frac{(\lambda-1)(\lambda-3)}{4(\lambda-2)^2}$。由于对偶目标函数在 $\lambda > 2$ 上是凹的（定理 12.2），因此任何导数为零的点必然是该函数的全局极大值点（命题 7.8）。因此，最优解在 $\lambda = 3$ 处取得，对偶最优值为 $-1$。

(iv) 假设强对偶性成立。由于问题是非凸的，我们无法预先知道这一点。在强对偶性假设下，原问题的最优解必须满足（见定理 12.11）

$$\mathbf{x}^* \in \operatorname{argmin}_{\mathbf{x}} L(\mathbf{x}, 3).$$

因此，$x_1^* = 0$ 且 $x_2^* = -\frac{\lambda-1}{2(\lambda-2)} \bigg|_{\lambda=3} = -1$。由于 $(x_1^*, x_2^*) = (0, -1)$ 是原问题的一个可行解，且其值与对偶最优值相同，根据弱对偶性（定理 12.3），$(x_1^*, x_2^*) = (0, -1)$ 必然是原问题的一个最优解。

12.5. (i) 该问题不是凸问题，因为第一个约束是非凸的。事实上，与第一个约束相关的函数是二次函数 $f(\mathbf{x}) = -3x_1^2 - x_1x_2 - 2x_2^2 - x_1 + x_2 + 1$，其对应的矩阵 $\begin{pmatrix} -3 & -0.5 \\ -0.5 & -2 \end{pmatrix}$ 不是半正定的，因此不是凸的。

(ii) 对偶问题将是凸的，因为对偶问题总是凸的。为了简化对偶问题的构造，我们首先注意到该问题可以写成

$$\begin{aligned} \min \quad & \mathbf{x}^T \mathbf{Q} \mathbf{x} \\ \text{s.t.} \quad & -\mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c \le 0, \\ & \mathbf{d}^T \mathbf{x} \le 0, \end{aligned}$$

其中 $\mathbf{Q} = \begin{pmatrix} 3 & 0.5 \\ 0.5 & 2 \end{pmatrix}$，$\mathbf{b} = \begin{pmatrix} -0.5 \\ 0.5 \end{pmatrix}$，$c = 1$，$\mathbf{d} = \begin{pmatrix} -1 \\ 2 \end{pmatrix}$。该问题的拉格朗日函数为

$$\begin{aligned} L(\mathbf{x}, \lambda, \mu) &= \mathbf{x}^T \mathbf{Q} \mathbf{x} + \lambda(-\mathbf{x}^T \mathbf{Q} \mathbf{x} + 2\mathbf{b}^T \mathbf{x} + c) + \mu \mathbf{d}^T \mathbf{x} \\ &= (1-\lambda)\mathbf{x}^T \mathbf{Q} \mathbf{x} + (2\lambda \mathbf{b} + \mu \mathbf{d})^T \mathbf{x} + \lambda c. \end{aligned}$$

当 $\lambda < 1$ 时，拉格朗日函数是凸的，因此其最小值在梯度为零时取得，即当

$$2(1-\lambda)\mathbf{Q}\mathbf{x} + 2\lambda \mathbf{b} + \mu \mathbf{d} = 0.$$

因此，

$$\mathbf{x} = -\frac{1}{2(1-\lambda)} \mathbf{Q}^{-1}(2\lambda \mathbf{b} + \mu \mathbf{d}).$$

将此表达式代回拉格朗日函数，我们得到对于 $\lambda < 1$，对偶目标函数为

$$q(\lambda, \mu) = -\frac{1}{4(1-\lambda)}(2\lambda\mathbf{b} + \mu\mathbf{d})^T \mathbf{Q}^{-1}(2\lambda\mathbf{b} + \mu\mathbf{d}) + \lambda c.$$

当 $\lambda \ge 1$ 时，最小值为 $-\infty$，因此对偶目标函数为

$$q(\lambda, \mu) = \begin{cases} -\frac{1}{4(1-\lambda)}(2\lambda\mathbf{b} + \mu\mathbf{d})^T \mathbf{Q}^{-1}(2\lambda\mathbf{b} + \mu\mathbf{d}) + \lambda c, & 0 \le \lambda < 1, \mu \ge 0, \\ -\infty, & \text{其他情况}. \end{cases}$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\frac{1}{4(1-\lambda)}(2\lambda\mathbf{b} + \mu\mathbf{d})^T \mathbf{Q}^{-1}(2\lambda\mathbf{b} + \mu\mathbf{d}) + \lambda c \\ \text{s.t.} \quad & 0 \le \lambda < 1, \mu \ge 0. \end{aligned}$$

12.10. (i) 我们只为线性不等式约束 $\mathbf{a}^T \mathbf{x} \le b$ 引入一个拉格朗日乘子。拉格朗日函数为

$$(\lambda \ge 0) \quad L(\mathbf{x}, \lambda) = \sum_{j=1}^n \frac{c_j}{x_j} + \lambda(\mathbf{a}^T \mathbf{x} - b) = \sum_{j=1}^n \left( \frac{c_j}{x_j} + \lambda a_j x_j \right) - \lambda b.$$

为了找到对偶目标函数，应在 $\mathbb{R}^n_{++}$ 上最小化拉格朗日函数。由于拉格朗日函数是可分离的，对于每个 $j \in \{1, 2, \dots, n\}$，最优的 $x_j$ 满足 $-\frac{c_j}{x_j^2} + \lambda a_j = 0$，因此

$$x_j = \sqrt{\frac{c_j}{\lambda a_j}}. \tag{12.30}$$

因此，对偶目标函数为

$$q(\lambda) = \sum_{j=1}^n \left( \frac{c_j}{\sqrt{\frac{c_j}{\lambda a_j}}} + \lambda a_j \sqrt{\frac{c_j}{\lambda a_j}} \right) - \lambda b = 2 \left( \sum_{j=1}^n \sqrt{a_j c_j} \right) \sqrt{\lambda} - \lambda b,$$

因此对偶问题为

$$(\text{D}) \quad \max \left\{ 2 \left( \sum_{j=1}^n \sqrt{a_j c_j} \right) \sqrt{\lambda} - \lambda b : \lambda \ge 0 \right\}.$$

(ii) 简单的计算表明，对于任意 $e, d > 0$，有

$$\max \{ 2d\sqrt{\lambda} - e\lambda : \lambda \ge 0 \} = \frac{d^2}{e},$$

且极大值点为 $\lambda = \left( \frac{d}{e} \right)^2$。因此，对偶问题的最优解为

$$\lambda^* = \left( \frac{\sum_{j=1}^n \sqrt{a_j c_j}}{b} \right)^2,$$

对偶（以及原问题）的最优值为 $\frac{(\sum_{j=1}^n \sqrt{a_j c_j})^2}{b}$。将 $\lambda = \lambda^*$ 代入 (12.30) 得到原问题的最优解

$$x_j^* = \sqrt{\frac{c_j}{a_j}} \frac{b}{\sum_{j=1}^n \sqrt{a_j c_j}}, \quad j = 1, 2, \ldots, n.$$

12.11. (iv) $\mathbf{q} = -\sqrt{\varepsilon} \frac{\mathbf{A}^T \mathbf{z}}{\|\mathbf{A}^T \mathbf{z}\|}, \alpha = -\sqrt{\frac{\varepsilon}{\mathbf{1}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{1}}}$，其中 $\mathbf{z} = \frac{1}{\mathbf{1}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{1}} (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{f}$。

12.18. (iv) $\mathbf{x} = (0.6439, 0.2369, 0.0871, 0.0321)^T$。

12.20. 我们首先将问题重新表述为

$$\begin{aligned}
\min \quad & x_1^2 - x_2^4 + x_3^2 + \sqrt{y_1^2 + y_3^2} \\
\text{s.t.} \quad & x_1^2 + x_2^4 + x_3^2 + x_3 \leq 4, \\
& y_1 = x_1, \\
& y_3 = x_3.
\end{aligned}$$

该问题的拉格朗日函数为（$\lambda \geq 0, \mu, \eta \in \mathbb{R}$）

$$\begin{aligned}
L(x_1, x_2, x_3, y_1, y_3, \lambda, \mu, \eta) \\
&= x_1^2 - x_2^4 + x_3^2 + \sqrt{y_1^2 + y_3^2} + \lambda(x_1^2 + x_2^4 + x_3^2 + x_3 - 4) + \mu(y_1 - x_1) + \eta(y_3 - x_3) \\
&= (1 + \lambda)x_1^2 - \mu x_1 + (-1 + \lambda)x_2^4 + (1 + \lambda)x_3^2 + (\lambda - \eta)x_3 \\
&\quad + \sqrt{y_1^2 + y_3^2} + \mu y_1 + \eta y_3 - 4\lambda.
\end{aligned}$$

我们有

$$\begin{aligned}
\min_{x_1} (1 + \lambda)x_1^2 - \mu x_1 &= -\frac{\mu^2}{4(1 + \lambda)} \quad \left(x_1 = \frac{\mu}{2(1 + \lambda)}\right), \\
\min_{x_3} (1 + \lambda)x_3^2 + (\lambda - \eta)x_3 &= -\frac{(\lambda - \eta)^2}{4(1 + \lambda)} \quad \left(x_3 = -\frac{\lambda - \eta}{2(1 + \lambda)}\right), \\
\min_{x_2} (-1 + \lambda)x_2^4 &= \begin{cases} 0, & \lambda \geq 1, \\ -\infty, & \lambda < 1, \end{cases} \\
\min_{y_1, y_3} \sqrt{y_1^2 + y_3^2} + \mu y_1 + \eta y_3 &= \begin{cases} 0, & \mu^2 + \eta^2 \leq 1, \\ -\infty, & \text{其他情况}. \end{cases}
\end{aligned}$$

总体而言，我们得到对偶问题为

$$\begin{aligned}
\max \quad & -\frac{\mu^2}{4(1 + \lambda)} - \frac{(\lambda - \eta)^2}{4(1 + \lambda)} - 4\lambda \\
\text{s.t.} \quad & \lambda \geq 1, \\
& \mu^2 + \eta^2 \leq 1.
\end{aligned}$$

(ii) 对偶问题是凸的，因为对偶问题总是凸的。

12.22. (i) 该问题的一个拉格朗日函数为

$$L(\mathbf{x}, t; \lambda) = \frac{1}{2}\|\mathbf{x}\|_2^2 + c t + \lambda^T (\mathbf{A} \mathbf{x} - \mathbf{b} - t \mathbf{e}) = \frac{1}{2}\|\mathbf{x}\|_2^2 + (\mathbf{A}^T \lambda)^T \mathbf{x} + (c - \mathbf{e}^T \lambda)t - \mathbf{b}^T \lambda.$$

对偶目标函数为

$$q(\lambda) = \min_{\mathbf{x}, t \geq 0} L(\mathbf{x}, t; \lambda) = -\mathbf{b}^T \lambda + \min_{\mathbf{x}} \left\{ \frac{1}{2}\|\mathbf{x}\|_2^2 + (\mathbf{A}^T \lambda)^T \mathbf{x} \right\} + \min_{t \geq 0} (c - \mathbf{e}^T \lambda)t.$$由于

$$\min_{\mathbf{x}} \left\{ \frac{1}{2} \|\mathbf{x}\|^2 + (\mathbf{A}^T \boldsymbol{\lambda})^T \mathbf{x} \right\} = -\frac{1}{2} \boldsymbol{\lambda}^T \mathbf{A} \mathbf{A}^T \boldsymbol{\lambda}, \text{ (在 } \mathbf{x} = -\mathbf{A}^T \boldsymbol{\lambda} \text{ 处取得)},$$

$$\min_{t \ge 0} (c - \mathbf{e}^T \boldsymbol{\lambda})t = \begin{cases} 0, & \mathbf{e}^T \boldsymbol{\lambda} \le c, \\ -\infty, & \text{其他情况}, \end{cases}$$

因此，对偶目标函数为

$$q(\boldsymbol{\lambda}) = \begin{cases} -\frac{1}{2} \boldsymbol{\lambda}^T \mathbf{A} \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{b}^T \boldsymbol{\lambda}, & \mathbf{e}^T \boldsymbol{\lambda} \le c, \\ -\infty, & \text{其他情况}. \end{cases}$$

于是，对偶问题为

$$\max_{\boldsymbol{\lambda}} \left\{ -\frac{1}{2} \boldsymbol{\lambda}^T \mathbf{A} \mathbf{A}^T \boldsymbol{\lambda} - \boldsymbol{\lambda}^T \mathbf{b} : \mathbf{e}^T \boldsymbol{\lambda} \le c \right\}.$$

(ii) 为不等式约束关联一个拉格朗日乘子 $\alpha \ge 0$，对偶问题的 KKT 条件为

$$\begin{aligned} \mathbf{A} \mathbf{A}^T \boldsymbol{\lambda} + \mathbf{b} + \alpha \mathbf{e} &= 0, \\ \alpha (\mathbf{e}^T \boldsymbol{\lambda} - c) &= 0, \\ \mathbf{e}^T \boldsymbol{\lambda} &\le c, \\ \alpha &\ge 0. \end{aligned}$$

由第一个 KKT 方程，我们有

$$\boldsymbol{\lambda} = -(\mathbf{A} \mathbf{A}^T)^{-1} (\mathbf{b} + \alpha \mathbf{e}). \tag{12.31}$$

如果 $\alpha = 0$，则由 (12.31) 得 $\boldsymbol{\lambda} = -(\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b}$。只要 $\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} + c \ge 0$，这就是 KKT 系统的一个解，因此也是一个最优对偶解。

如果 $\alpha > 0$，则由互补松弛条件可知 $\mathbf{e}^T \boldsymbol{\lambda} = c$。将 (12.31) 的 $\boldsymbol{\lambda}$ 表达式代入此方程，可得 $-\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} (\mathbf{b} + \alpha \mathbf{e}) = c$，这意味着

$$\alpha = -\frac{\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} + c}{\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{e}}. \tag{12.32}$$

上述表达式非负当且仅当 $\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} + c \le 0$。因此我们得出结论，在条件 $\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} + c \le 0$ 下，对偶最优解为

$$\boldsymbol{\lambda} = -(\mathbf{A} \mathbf{A}^T)^{-1} (\mathbf{b} + \alpha \mathbf{e}) \text{，其中 } \alpha = -\frac{\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} + c}{\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{e}}.$$

综合两种情况，我们可以得出对偶问题的最优解为

$$\boldsymbol{\lambda}^* = -(\mathbf{A} \mathbf{A}^T)^{-1} (\mathbf{b} + \alpha \mathbf{e}) \text{，其中 } \alpha = \frac{[-\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{b} - c]_+}{\mathbf{e}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{e}}.$$

(iii) 记原问题的最优解为 $(x^*, t^*)$。则

$$x^* = -A^T \lambda^* = A^T(AA^T)^{-1}(b + \alpha e).$$

为求 $t^*$，将 $(x, t) = (x^*, t^*)$ 代入原问题的等式约束系统：

$$Ax^* = b + t^*e.$$

因此，

$$AA^T(AA^T)^{-1}(b + \alpha e) = b + t^*e.$$

于是，$b + \alpha e = b + t^*e$，这意味着 $t^* = \alpha$，这也满足 $t^* \ge 0$ 的要求。我们得出结论，原问题的最优解为

$$x^* = A^T(AA^T)^{-1}(b + t^*e), \quad t^* = \frac{[-e^T(AA^T)^{-1}b - c]_+}{e^T(AA^T)^{-1}e}.$$

12.23. $x_i = \frac{e^{-a_i}}{\sum_{j=1}^n e^{-a_j}}, \quad i = 1, 2, ..., n.$

12.24. (a) 为证明全局最小值的存在性，我们将证明目标函数是强制的，因此根据定理 2.32，最优解必然存在（注意可行集非空且闭）。由于 $E$ 是列满秩的，对于任意 $x \in \mathbb{R}^n$，有 $\|Ex\|^2 \ge \lambda_{\min}(E^T E)\|x\|^2$，其中 $\lambda_{\min}(E^T E) > 0$。再加上指数项总是非负的，我们得到目标函数满足

$$f(x, z) \ge \frac{\lambda_{\min}(E^T E)}{2}\|x\|^2 + \frac{1}{2}\|z\|^2 + f^T x + a^T z$$
$$\ge \frac{\lambda_{\min}(E^T E)}{2}\|x\|^2 + \frac{1}{2}\|z\|^2 - \|f\|\cdot\|x\| - \|a\|\cdot\|z\|$$

因此它显然是强制的。

(b) 为写出对偶问题，我们将用附加变量重写问题：

$$\min_{x,z,w,u} \frac{1}{2}\|w\|^2 + \frac{1}{2}\|z\|^2 + f^T x + a^T z + \sum_{i=1}^p e^{u_i}$$
$$\text{s.t.} \quad Ax + z = b,$$
$$w = Ex,$$
$$u = Cx,$$
$$z \ge 0,$$

其中 $C$ 是一个矩阵，其行是 $c_1^T, c_2^T, ..., c_p^T$。该问题的一个拉格朗日函数是

注意

$$\min_{\mathbf{w}} \left\{ \frac{1}{2} \|\mathbf{w}\|^2 + \boldsymbol{\eta}^T \mathbf{w} \right\} = -\frac{1}{2} \|\boldsymbol{\eta}\|^2,$$

$$\min_{\mathbf{z} \geq 0} \left\{ \frac{1}{2} \|\mathbf{z}\|^2 + (\boldsymbol{\lambda} + \mathbf{a})^T \mathbf{z} \right\} = -\frac{1}{2} \|[-\boldsymbol{\lambda} - \mathbf{a}]_+\|^2,$$

$$\min_{\mathbf{x}} (\mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{E}^T \boldsymbol{\eta} - \mathbf{C}^T \boldsymbol{\mu})^T \mathbf{x} = \begin{cases} 0, & \mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{E}^T \boldsymbol{\eta} - \mathbf{C}^T \boldsymbol{\mu} = 0, \\ -\infty, & \text{其他情况}. \end{cases}$$

$$\min_{\mathbf{u}} \left\{ \sum_{i=1}^p e^{u_i} + \boldsymbol{\mu}^T \mathbf{u} \right\} = \begin{cases} \sum_{i=1}^p (-\mu_i + \mu_i \log(-\mu_i)), & \boldsymbol{\mu} \leq 0, \\ -\infty, & \text{其他情况}. \end{cases}$$

因此，对偶问题为

$$\begin{aligned} \max \quad & -\frac{1}{2} \|\boldsymbol{\eta}\|^2 - \frac{1}{2} \|[-\boldsymbol{\lambda} - \mathbf{a}]_+\|^2 + \sum_{i=1}^p (-\mu_i + \mu_i \log(-\mu_i)) - \mathbf{b}^T \boldsymbol{\lambda} \\ \text{s.t.} \quad & \mathbf{f} + \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{E}^T \boldsymbol{\eta} - \mathbf{C}^T \boldsymbol{\mu} = 0, \\ & \boldsymbol{\mu} \leq 0. \end{aligned}$$

12.27. (b) $d - \mathbf{c}^T \mathbf{Q}^{-1} \mathbf{c} < 0$ (d) $-\mathbf{c} + \frac{r}{\max\{r, \|-\mathbf{b} + \mathbf{c}\|_2\}} (-\mathbf{b} + \mathbf{c})$，其中 $r = \sqrt{\|\mathbf{c}\|^2 - d}$。

12.28. (a) 拉格朗日函数为

$$L(\mathbf{x}, y; \boldsymbol{\lambda}) = \frac{1}{2} \mathbf{x}^T \mathbf{Q} \mathbf{x} + \boldsymbol{\lambda}^T (\mathbf{A} \mathbf{x} + y \mathbf{b} - \mathbf{d}) = \frac{1}{2} \mathbf{x}^T \mathbf{Q} \mathbf{x} + (\mathbf{A}^T \boldsymbol{\lambda})^T \mathbf{x} + y (\mathbf{b}^T \boldsymbol{\lambda}) - \mathbf{d}^T \boldsymbol{\lambda}.$$

因此，

$$q(\boldsymbol{\lambda}) = \min_{\mathbf{x}, y} L(\mathbf{x}, y, \boldsymbol{\lambda}) = \min_{\mathbf{x}} \left\{ \frac{1}{2} \mathbf{x}^T \mathbf{Q} \mathbf{x} + (\mathbf{A}^T \boldsymbol{\lambda})^T \mathbf{x} \right\} + \min_y y (\mathbf{b}^T \boldsymbol{\lambda}) - \mathbf{d}^T \boldsymbol{\lambda}.$$

我们有

$$\min_{\mathbf{x}} \left\{ \frac{1}{2} \mathbf{x}^T \mathbf{Q} \mathbf{x} + (\mathbf{A}^T \boldsymbol{\lambda})^T \mathbf{x} \right\} = -\frac{1}{2} \boldsymbol{\lambda}^T \mathbf{A} \mathbf{Q}^{-1} \mathbf{A}^T \boldsymbol{\lambda},$$

且最优解在

$$\mathbf{x} = -\mathbf{Q}^{-1} \mathbf{A}^T \boldsymbol{\lambda}. \qquad (12.33)$$

处取得。

同时，

$$\min_y y (\mathbf{b}^T \boldsymbol{\lambda}) = \begin{cases} 0, & \mathbf{b}^T \boldsymbol{\lambda} = 0, \\ -\infty, & \mathbf{b}^T \boldsymbol{\lambda} \neq 0. \end{cases}$$

因此，对偶问题为

$$(\text{D}) \quad \max \left\{ -\frac{1}{2} \boldsymbol{\lambda}^T \mathbf{A} \mathbf{Q}^{-1} \mathbf{A}^T \boldsymbol{\lambda} - \mathbf{d}^T \boldsymbol{\lambda} : \mathbf{b}^T \boldsymbol{\lambda} = 0 \right\}.$$

强对偶性成立，因为这是一个可行的、有下界的线性约束凸规划。可行性由 $(\mathbf{x}, y) = (\mathbf{A}^T (\mathbf{A} \mathbf{A}^T)^{-1} \mathbf{d}, 0)$ 是一个可行解这一事实得出。

(b) 不。例如，取 $\mathbf{A} = (1), b = 0, d = 1$ 的情况。那么在这种情况下，所有形如 $(1, y)$ 的向量都是问题的最优解。

(c) 由于可行集（我们记为 $C$）是一个仿射集，相应的正交投影算子由下式给出

$$P_C\left[\begin{pmatrix} \mathbf{x} \\ y \end{pmatrix}\right] = \begin{pmatrix} \mathbf{x} \\ y \end{pmatrix} - \begin{pmatrix} \mathbf{A}^T \\ \mathbf{b}^T \end{pmatrix}\left[\begin{pmatrix} \mathbf{A} & \mathbf{b} \end{pmatrix}\begin{pmatrix} \mathbf{A}^T \\ \mathbf{b}^T \end{pmatrix}\right]^{-1} (\mathbf{A}\mathbf{x} + y\mathbf{b} - d)$$
$$= \begin{pmatrix} \mathbf{x} \\ y \end{pmatrix} - \begin{pmatrix} \mathbf{A}^T \\ \mathbf{b}^T \end{pmatrix}(\mathbf{A}\mathbf{A}^T + \mathbf{b}\mathbf{b}^T)^{-1}(\mathbf{A}\mathbf{x} + y\mathbf{b} - d). \quad (12.34)$$

常数步长可以取为目标函数梯度的 Lipschitz 常数，即 $L = \lambda_{\max}(\mathbf{Q})$。因此，算法为

$$\begin{pmatrix} \mathbf{x}^{k+1} \\ y^{k+1} \end{pmatrix} = P_C\left[\begin{pmatrix} \mathbf{x}^k \\ y^k \end{pmatrix} - \frac{1}{L}\begin{pmatrix} \mathbf{Q}\mathbf{x}^k \\ 0 \end{pmatrix}\right] = P_C\left[\begin{pmatrix} \mathbf{x}^k - \frac{1}{L}\mathbf{Q}\mathbf{x}^k \\ y^k \end{pmatrix}\right]$$

其中 $L = \lambda_{\max}(\mathbf{Q})$，$P_C$ 由 (12.34) 给出。

(d) 对偶问题可以写为

$$(\text{D}') \quad \min \left\{ \frac{1}{2} \lambda^T \mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T \lambda + \mathbf{d}^T \lambda : \mathbf{b}^T \lambda = 0 \right\}.$$

上述问题的 KKT 条件为

$$\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T \lambda + \mathbf{d} + \mu \mathbf{b} = 0,$$
$$\mathbf{b}^T \lambda = 0.$$

由第一个方程，

$$(*) \quad \lambda = -(\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T)^{-1}(\mathbf{d} + \mu \mathbf{b}).$$

将上述方程代入 KKT 系统的第二个方程，我们得到

$$\mathbf{b}^T(\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T)^{-1}(\mathbf{d} + \mu \mathbf{b}) = 0$$

因此

$$(**) \quad \mu = -\frac{\mathbf{b}^T(\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T)^{-1}\mathbf{d}}{\mathbf{b}^T(\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T)^{-1}\mathbf{b}}.$$

总结一下，最优 $\lambda$ 由 $(*)$ 给出，其中 $\mu$ 由 $(**)$ 给出。

(e) 由 (12.33)，最优 $\mathbf{x}$ 为

$$\mathbf{x}^* = -\mathbf{Q}^{-1}\mathbf{A}^T \lambda = \mathbf{Q}^{-1}\mathbf{A}^T(\mathbf{A}\mathbf{Q}^{-1}\mathbf{A}^T)^{-1}(\mathbf{d} + \mu \mathbf{b}),$$

其中 $\mu$ 由 $(**)$ 给出。为求最优 $y$（我们记为 $y^*$），将 $(\mathbf{x}, y) = (\mathbf{x}^*, y^*)$ 代入原问题的方程组，得到

$$\mathbf{d} = \mathbf{A}\mathbf{x}^* + y^*\mathbf{b} = \mathbf{d} + \mu \mathbf{b} + y^*\mathbf{b},$$

因此，如果 $\mathbf{b} \neq 0$，则 $y^* = -\mu$，其中 $\mu$ 由 $(**)$ 给出。如果 $\mathbf{b} = 0$，则 $y^*$ 可以任意选择。

12.29. (a) 拉格朗日函数为

$$(\lambda \geq 0) \quad L(\mathbf{x}; \lambda) = \sum_{i=1}^{n} (e^{\alpha_i x_i} - \lambda x_i) + \lambda.$$

因此，KKT条件为

$$\alpha_i e^{\alpha_i x_i} - \lambda = 0, \quad i = 1, 2, \dots, n,$$
$$\sum_{i=1}^{n} x_i \geq 1,$$
$$\lambda \left( \sum_{i=1}^{n} x_i - 1 \right) = 0,$$
$$\lambda \geq 0.$$

(b) 目标函数是严格凸的，因为其海森矩阵是正定矩阵 $\text{diag}((\alpha_i^2 e^{\alpha_i x_i})_{i=1}^n)$；该矩阵的正定性源于它是一个对角矩阵且对角线元素均为正（引理2.19）。目标函数的严格凸性结合可行集（半空间）的凸性意味着至多存在一个最优解（定理8.3）。

(c) 目标函数不是强制性的，因为，例如，如果我们取 $\mathbf{x} = t\mathbf{e}$，那么当 $t \to -\infty$ 时，$\sum_{i=1}^{n} e^{\alpha_i x_i} = \sum_{i=1}^{n} e^{\alpha_i t} \to 0$。

(d) 为了找到 (P1) 的最优解，我们将求解KKT系统。注意，由KKT系统的第一组方程可知 $\lambda > 0$。此外，求解这些方程我们得到

$$x_i = \frac{1}{\alpha_i} \log \left( \frac{\lambda}{\alpha_i} \right). \tag{12.35}$$

由于 $\lambda > 0$，互补松弛条件意味着 $\sum_{i=1}^{n} x_i = 1$，因此，

$$\sum_{i=1}^{n} \frac{1}{\alpha_i} \log \left( \frac{\lambda}{\alpha_i} \right) = 1,$$

所以，

$$\left( \sum_{i=1}^{n} \alpha_i^{-1} \right) \log(\lambda) = 1 + \sum_{i=1}^{n} \alpha_i^{-1} \log(\alpha_i).$$

因此，

$$\log(\lambda) = \frac{1 + \sum_{i=1}^{n} \alpha_i^{-1} \log(\alpha_i)}{\sum_{i=1}^{n} \alpha_i^{-1}}.$$

将上述结果代入 (12.35)，我们得到

$$x_i = -\alpha_i^{-1} \log(\alpha_i) + \alpha_i^{-1} \frac{1 + \sum_{j=1}^{n} \alpha_j^{-1} \log(\alpha_j)}{\sum_{j=1}^{n} \alpha_j^{-1}}, \quad i = 1, 2, \dots, n.$$

(e) 为等式约束关联一个拉格朗日乘子，我们得到拉格朗日函数：

$$L(\mathbf{x}; \lambda) = \sum_{i=1}^{n} (e^{\alpha_i x_i} - \lambda x_i) + \lambda.$$

因此，对偶目标函数为

$$q(\lambda) = \min_{\mathbf{x}} L(\mathbf{x}; \lambda) = \sum_{i=1}^n \min_{x_i \ge 0} (e^{\alpha_i x_i} - \lambda x_i) + \lambda.$$

对于任意 $i$，我们有

$$\min_{x_i \ge 0} \{e^{\alpha_i x_i} - \lambda x_i\} = \begin{cases} \frac{\lambda}{\alpha_i} - \frac{\lambda}{\alpha_i} \log\left(\frac{\lambda}{\alpha_i}\right), & \lambda \ge \alpha_i, \\ 1, & \text{其他情况}. \end{cases}$$
$$= \max\left\{\frac{\lambda}{\alpha_i}, 1\right\} - \max\left\{\frac{\lambda}{\alpha_i}, 1\right\} \log\left(\max\left\{\frac{\lambda}{\alpha_i}, 1\right\}\right).$$

注意，一维问题 $\min_{x_i \ge 0} \{e^{\alpha_i x_i} - \lambda x_i\}$ 的极小点是 $x_i = \frac{1}{\alpha_i} \log\left(\max\left\{\frac{\lambda}{\alpha_i}, 1\right\}\right)$。因此我们得出结论，对偶问题为

$$\max_{\lambda \in \mathbb{R}} \left\{ \lambda + \sum_{i=1}^n \left[ \max\left\{\frac{\lambda}{\alpha_i}, 1\right\} - \max\left\{\frac{\lambda}{\alpha_i}, 1\right\} \log\left(\max\left\{\frac{\lambda}{\alpha_i}, 1\right\}\right) \right] \right\}.$$

强对偶性成立，因为原问题是一个具有有限最优值的线性约束凸问题，它是在一个非空紧集上最小化一个连续函数。

12.31. (a) 首先，我们将问题重写为

$$\min \left\{ \frac{1}{2} \|\mathbf{x} - \mathbf{d}\|^2 + \|\mathbf{z}\| : \mathbf{z} = \mathbf{A}\mathbf{x} \right\}.$$

该问题的一个拉格朗日函数为

$$L(\mathbf{x}, \mathbf{z}, \mathbf{y}) = \frac{1}{2} \|\mathbf{x} - \mathbf{d}\|^2 + \|\mathbf{z}\| + \mathbf{y}^T(\mathbf{z} - \mathbf{A}\mathbf{x}) = \frac{1}{2} \|\mathbf{x} - \mathbf{d}\|^2 - (\mathbf{A}^T \mathbf{y})^T \mathbf{x} + \|\mathbf{z}\| + \mathbf{y}^T \mathbf{z}.$$

因此，一个对偶问题为

$$q(\mathbf{y}) = \min_{\mathbf{x}, \mathbf{z}} L(\mathbf{x}, \mathbf{z}, \mathbf{y}) = \min_{\mathbf{x}} \left\{ \frac{1}{2} \|\mathbf{x} - \mathbf{d}\|^2 - (\mathbf{A}^T \mathbf{y})^T \mathbf{x} \right\} + \min_{\mathbf{z}} \{ \|\mathbf{z}\| + \mathbf{y}^T \mathbf{z} \}$$
$$= \begin{cases} -\frac{1}{2} \mathbf{y}^T \mathbf{A}\mathbf{A}^T \mathbf{y} - (\mathbf{A}\mathbf{d})^T \mathbf{y}, & \|\mathbf{y}\| \le 1, \\ -\infty, & \text{其他情况}. \end{cases}$$

注意，最优的 $\mathbf{x}$ 由下式给出

$$(\star) \quad \mathbf{x} = \mathbf{d} + \mathbf{A}^T \mathbf{y}.$$

因此，一个对偶问题为

$$\max_{\mathbf{y}} \left\{ -\frac{1}{2} \mathbf{y}^T \mathbf{A}\mathbf{A}^T \mathbf{y} - (\mathbf{A}\mathbf{d})^T \mathbf{y} : \|\mathbf{y}\| \le 1 \right\}.$$

(b) 如果 $\mathbf{A}\mathbf{A}^T = \mathbf{I}$，那么极小化形式的对偶问题变为

$$\min_{\mathbf{y}} \left\{ \frac{1}{2} \|\mathbf{y}\|^2 + (\mathbf{A}\mathbf{d})^T \mathbf{y} : \|\mathbf{y}\| \le 1 \right\},$$

经过一些项的重新排列，可以重写为（忽略常数项）

$$\min \left\{ \frac{1}{2} \|\mathbf{y} + \mathbf{Ad}\|^2 : \|\mathbf{y}\| \leq 1 \right\}.$$

因此，记 $C = \{\mathbf{x} : \|\mathbf{x}\| \leq 1\}$，我们得到对偶问题的最优解为

$$\mathbf{y} = P_C(-\mathbf{Ad}) = -\frac{\mathbf{Ad}}{\max\{\|\mathbf{Ad}\|, 1\}}.$$

利用 ($\star$)，我们得出原问题的最优解为

$$\mathbf{x} = \mathbf{d} + \mathbf{A}^T\mathbf{y} = \mathbf{d} - \frac{\mathbf{A}^T\mathbf{Ad}}{\max\{\|\mathbf{Ad}\|, 1\}}.$$

12.33. (i) $\{\alpha : n\alpha \geq 1\}$。 (v) $\mathbf{x} = (0.3, 0.3, 0.0667, 0.2667, 0.0667)^T$。

### 参考文献注释

**第1章** 关于多维微积分和线性代数的全面处理，读者可以参考 [26, 31, 35, 36, 37] 以及 [10] 的附录A。

**第2章** 第2.1–2.3节关于最优性条件的主题是经典的，也可以在许多其他书籍中找到，例如 [2, 32]。主子式准则也被称为“西尔维斯特准则”，其证明可以在例如 [26] 中找到。

**第3章** 关于最小二乘法及其推广的全面研究可以在 [12] 中找到。关于圆拟合的讨论遵循 [5]。MATLAB 的优秀指南是书籍 [22]。

**第4章** 梯度法在许多书籍中都有讨论；例如，参见 [10, 29, 33]。关于高斯-牛顿法的更多背景和收敛结果可以在书籍 [30] 中找到。魏茨费尔德的原始论文发表在 [41]。第4.6节的分析遵循 [7]。

**第5章** 关于牛顿法的更多细节和进一步推广可以在例如 [10, 17, 19, 29, 30] 中找到。混合牛顿法可以在 [40] 中找到。关于大量优化方法的优秀参考书是 [30]。

**第6章和第7章** 关于凸分析的经典参考文献是 [34]。书籍 [11] 也包含了该主题的全面处理。

**第8章** 大量凸优化问题的例子可以在 [14] 以及 [9] 中找到。描述投资组合优化模型的马科维茨原始论文是 [25]。CVX MATLAB 软件及其用户指南可以在 [21] 中找到。CVX 软件使用两个锥优化求解器：SeDuMi [38] 和 SDPT3 [39]。CVXPY 在 [16, 1] 中描述。第8.2.7节中描述的将信赖域子问题重新表述为凸问题的方法遵循论文 [12]。

**第9章** 平稳性是优化中的一个基本概念，可以在许多来源中找到，例如 [10]。梯度映射在 [29] 中得到了广泛研究。梯度投影法的收敛性分析遵循 [6, 7]。关于稀疏约束问题的讨论基于 [4]。迭代硬阈值法最初在 [13] 中提出和研究。

**第10章** 分离定理和择一定理的推广和扩展可以在 [34, 11, 23] 中找到。关于正交回归问题的讨论遵循 [5]。

**第11章** 关于KKT条件的全面处理，包括本书未介绍的变体，可以在 [2, 10] 中找到。二阶必要条件的推导遵循论文 [8]。最优性条件和算法

求解信赖域子问题及其推广形式的相关文献可参见[28, 27, 18]。总体最小二乘问题最初在[20]中提出，并被众多学者广泛研究和推广；相关综述论文及参考文献可参见[24]。通过KKT条件推导总体最小二乘问题的简化形式的方法源自[3]。

## 第12章

对偶性是优化领域的经典主题，在许多其他优化书籍中均有涵盖；例如可参见[2, 10, 11, 14, 23, 34]。求解去噪问题的对偶算法基于Chambolle提出的求解全变差正则化二维去噪问题的算法[15]。关于几何规划中对偶性的更多内容可参见[32]。

### 参考文献

[1] A. Agrawal, R. Verschueren, S. Diamond, and S. Boyd. 凸优化问题的重写系统。*J. Control Decis.*, 5(1):42–60, 2018. (引用见第190, 343页)

[2] M. S. Bazaraa, H. D. Sherali, and C. M. Shetty. *非线性规划：理论与算法*。Wiley-Interscience, Hoboken, NJ, 第三版, 2006. (引用见第343, 344页)

[3] A. Beck and A. Ben-Tal. 关于总体最小二乘问题的Tikhonov正则化求解。*SIAM J. Optim.*, 17(1):98–118, 2006. (引用见第344页)

[4] A. Beck and Y. C. Eldar. 稀疏约束非线性优化：最优性条件与算法。*SIAM J. Optim.*, 23(3):1480–1509, 2013. (引用见第343页)

[5] A. Beck and D. Pan. 关于GPS定位与圆拟合问题的求解。*SIAM J. Optim.*, 22(1):108–134, 2012. (引用见第343页)

[6] A. Beck and M. Teboulle. 用于线性逆问题的快速迭代收缩阈值算法。*SIAM J. Imaging Sci.*, 2(1):183–202, 2009. (引用见第343页)

[7] A. Beck and M. Teboulle. 基于梯度的算法及其在信号恢复问题中的应用。载于*信号处理与通信中的凸优化*，第42–88页。Cambridge University Press, Cambridge, UK, 2010. (引用见第343页)

[8] A. Ben-Tal. 非线性规划中的二阶及相关极值条件。*J. Optim. Theory Appl.*, 31(2):143–165, 1980. (引用见第343页)

[9] A. Ben-Tal and A. Nemirovski. *现代凸优化讲座：分析、算法与工程应用*。MPS/SIAM Series on Optimization 2. Society for Industrial and Applied Mathematics (SIAM), Philadelphia, PA, 2001. (引用见第343页)

[10] D. P. Bertsekas. *非线性规划*。Athena Scientific, Belmont, MA, 第二版, 1999. (引用见第89, 298, 343, 344页)

[11] D. P. Bertsekas. *凸分析与优化*。Athena Scientific, Belmont, MA, 2003. 与Angelia Nedić和Asuman E. Ozdaglar合著。 (引用见第343, 344页)

[12] A. Björck. *最小二乘问题的数值方法*。Society for Industrial and Applied Mathematics (SIAM), Philadelphia, PA, 1996. (引用见第343页)

[13] T. Blumensath and M. E. Davies. 稀疏近似的迭代阈值法。*J. Fourier Anal. Appl.*, 14(5–6):629–654, 2008. (引用见第343页)

[14] S. Boyd and L. Vandenberghe. *凸优化*。Cambridge University Press, Cambridge, UK, 2004. (引用见第165, 343, 344页)

[15] A. Chambolle. 一种全变差最小化算法及其应用。*J. Math. Imaging Vision*, 20(1–2):89–97, 2004. 数学与图像分析特刊。 (引用见第344页)

[16] S. Diamond and S. Boyd. CVXPY：一种用于凸优化的Python嵌入式建模语言。*J. Mach. Learn. Res.*, 17(83):1–5, 2016. (引用见第190, 343页)

[17] R. Fletcher. *实用优化方法。第一卷：无约束优化*。John Wiley & Sons, Chichester, UK, 1980. (引用见第343页)

[18] C. Fortin and H. Wolkowicz. 信赖域子问题与半定规划。*Optim. Methods Softw.*, 19(1):41–67, 2004. (引用见第344页)

[19] P. E. Gill, W. Murray, and M. H. Wright. *实用优化*。Academic Press, New York, 1981. (引用见第343页)

[20] G. H. Golub and C. F. Van Loan. 总体最小二乘问题分析。*SIAM J. Numer. Anal.*, 17(6):883–893, 1980. (引用见第344页)

[21] M. Grant and S. Boyd. CVX：用于规范化凸编程的Matlab软件，版本2.0 beta。http://cvxr.com/cvx, 2013年9月。 (引用见第182, 343页)

[22] D. J. Higham and N. J. Higham. *MATLAB指南*。Society for Industrial and Applied Mathematics (SIAM), Philadelphia, PA, 第二版, 2005. (引用见第343页)

[23] O. L. Mangasarian. *非线性规划*。McGraw-Hill, New York, 1969. (引用见第343, 344页)

[24] I. Markovsky and S. Van Huffel. 总体最小二乘方法概述。*Signal Process.*, 87(10):2283–2302, 2007. (引用见第344页)

[25] H. Markowitz. 投资组合选择。*J. Finance*, 7:77–91, 1952. (引用见第343页)

[26] C. Meyer. *矩阵分析与应用线性代数*。Society for Industrial and Applied Mathematics (SIAM), Philadelphia, PA, 2000. (引用见第343页)

[27] J. J. Moré. 信赖域子问题的推广。*Optim. Methods Softw.*, 2:189–209, 1993. (引用见第344页)

[28] J. J. Moré and D. C. Sorensen. 计算信赖域步长。*SIAM J. Sci. Statist. Comput.*, 4(3):553–572, 1983. (引用见第344页)

[29] Y. Nesterov. *凸优化入门讲座：基础课程*。Applied Optimization 87. Kluwer Academic Publishers, Boston, MA, 2004. (引用见第343页)

[30] J. Nocedal and S. J. Wright. *数值优化*。Springer Series in Operations Research and Financial Engineering. Springer, New York, 第二版, 2006. (引用见第343页)

[31] J. M. Ortega and W. C. Rheinboldt. *多变量非线性方程的迭代解法*，Classics in Applied Mathematics 30. Society for Industrial and Applied Mathematics (SIAM), Philadelphia, PA, 2000. 1970年原版重印。 (引用见第343页)

[32] A. L. Peressini, F. E. Sullivan, and J. J. Uhl, Jr. *非线性规划数学*。Undergraduate Texts in Mathematics. Springer-Verlag, New York, 1988. (引用见第343, 344页)

[33] B. T. Polyak. *优化导论*。Translations Series in Mathematics and Engineering. Optimization Software Inc. Publications Division, New York, 1987. 由俄文翻译，Dimitri P. Bertsekas作序。 (引用见第343页)

[34] R. T. Rockafellar. *凸分析*。Princeton Mathematical Series 28. Princeton University Press, Princeton, NJ, 1970. (引用见第343, 344页)

[35] W. Rudin. *实分析*。McGraw-Hill, New York, 1976. (引用见第343页)

[36] S. Strang. *微积分*。Wellesley-Cambridge Press, Wellesley, MA, 1991. (引用见第343页)

[37] S. Strang. *线性代数导论*。Wellesley-Cambridge Press, Wellesley, MA, 第四版, 2009. (引用见第343页)

[38] J. F. Sturm. 使用SeDuMi 1.02，一个用于对称锥优化的MATLAB工具箱。*Optim. Methods Softw.*, 11(1–4):625–653, 1999. (引用见第343页)

[39] K. C. Toh, M. J. Todd, and R. H. Tütüncü. SDPT3——一个用于半定规划的MATLAB软件包，版本1.3。*Optim. Methods Softw.*, 11(1–4):545–581, 1999. (引用见第343页)

[40] L. Vandenberghe. *应用数值计算*。2011. 讲义，与S. Boyd合作。 (引用见第343页)

[41] E. V. Weiszfeld. 关于使给定n个点距离之和最小的点。*Tôhoku Math. J.*, 43:355–386, 1937. (引用见第343页)

### 索引

-   活动约束, 235, 254
-   仿射函数, 136
-   argmax, 14
-   argmin, 14
-   算术几何平均不等式, 157
-   回溯法, 59, 216
-   基本可行解, 123
-   二分法, 265
-   边界点, 7
-   边界集, 7
-   下有界, 37
-   有界集, 8
-   Carathéodory定理, 118
-   Cauchy–Schwarz不等式, 3
-   切比雪夫球, 177
-   切比雪夫中心, 177, 186, 193, 310
-   Cholesky分解, 104
-   圆拟合, 52
-   分类, 174, 320
-   闭球, 6
-   闭线段, 2
-   闭集, 7
-   闭包, 7
-   强制性, 25
-   紧集, 8
-   互补松弛性, 236, 299
-   凹函数, 136
-   条件数, 68, 69
-   锥, 120
-   锥组合, 121
-   锥对偶定理, 314
-   锥包, 121
-   锥问题, 308
-   锥表示定理, 122
-   常数步长, 59
-   约束最小二乘, 264
-   约束规范, 256
-   连续可微, 8
-   等高线集, 7
-   凸组合, 117
-   凸函数, 135
-   凸包, 117
-   凸优化, 171
-   凸多面体, 116
-   凸问题, 171
-   凸集, 113
-   CVX, 182
-   CVXPY, 190
-   阻尼高斯-牛顿法, 77, 78
-   阻尼牛顿法, 101
-   数据拟合, 45
-   去噪, 49
-   下降方向, 57
-   下降方向法, 58
-   下降引理, 84
-   下降法, 58
-   对角占优矩阵, 22
-   方向导数, 8
-   距离函数, 148, 181
-   点积, 2
-   对偶锥, 130, 244
-   对偶目标函数, 292
-   对偶问题, 291
-   有效域, 153
-   特征值, 5
-   特征向量, 4
-   椭球, 115
-   上图, 153
-   欧几里得范数, 3
-   精确线搜索, 59
-   扩展实值函数, 153
-   极点, 127
-   设施选址, 79
-   Farkas引理, 232
-   可行下降方向, 253
-   可行集, 13
-   可行解, 13
-   Fejér单调性, 220
-   费马定理, 16
-   Fermat–Weber问题, 79, 89
-   第一投影定理, 180
-   Fritz John条件, 254
-   Frobenius范数, 4
-   满列秩, 43
-   函数
    -   距离, 148, 181
    -   对偶目标, 292
    -   Huber, 226
    -   二次, 31
    -   Rosenbrock, 70
-   广义Slater条件, 262
-   几何规划, 321
-   全局最大值与最小值, 13
-   全局最优解, 13
-   Gordan定理, 234, 245, 254
-   梯度, 8
-   梯度不等式, 137
-   梯度映射, 214
-   梯度法, 60
-   梯度投影法, 213
-   海森矩阵, 9
-   隐式凸性, 179, 189, 195
-   Hölder不等式, 158
-   Huber函数, 226
-   超平面, 114

### 索引

单位矩阵，2
病态矩阵，70
不定矩阵，18
指示函数，153
诱导矩阵范数，4
不等式
    詹森不等式，136
    坎托罗维奇不等式，68
    线性矩阵不等式，307
    闵可夫斯基不等式，158
    强凸不等式，135
内积，2
内部，6
内点，6
迭代硬阈值，224

雅可比矩阵，78
詹森不等式，136

坎托罗维奇不等式，68
KKT条件，234，253
KKT点，237，257
克雷因-米尔曼定理，128

拉格朗日乘子，236
拉格朗日函数，238
最小二乘，43
    线性最小二乘，51
    正则化最小二乘，47，264，316
    总体最小二乘，276
水平集，7，148
直线，113
线搜索，58
线段原理，124
线性逼近定理，9
线性拟合，45
线性函数，136
线性最小二乘，51
线性矩阵不等式，307
线性规划，123，173，301
线性收敛率，69
梯度的利普希茨连续性，83
局部极大点，15
局部极小点，15
对数求和指数，142
洛伦兹锥，120

矩阵范数，3
最大值，13
极大化点，13
最小值，13
极小化点，13

闵可夫斯基泛函，129
闵可夫斯基不等式，158
单项式，322
莫茨金定理，245

负定，18
半负定，18
邻域，6
牛顿方向，95
牛顿法，74，95
    阻尼牛顿法，101
    纯牛顿法，95
非扩张，212
非线性法卡斯引理，296
非线性拟合，47
非线性最小二乘，51，77
非负象限，1
非负部分，181
范数
    对角占优范数，22
    单位范数，2
    不定范数，18
    诱导矩阵范数，4
    平方根范数，21
    严格对角占优范数，22
法锥，130
法方程组，43

开球，6
开线段，2
开集，7
最优集，172
正交投影，180
正交回归，243
超定方程组，43

偏导数，8
尖锥，130
正定，17
正象限，2
半正定，17
正项式，322
原问题，292
主子式判据，21
真，153
纯牛顿法，95

Q-范数，34
二次约束二次规划，179，283
二次逼近定理，9
二次函数，31
二次问题，174
二次除以线性，143，145

拟凸函数，149

瑞利商，5，244，278
实值，153
正则性，257
正则化参数，47
正则化最小二乘，47，264，316

稳健回归，187，194
罗森布罗克函数，70

鞍点，24
缩放梯度法，73
第二投影定理，211
半定规划，308
两个凸集的分离，295
分离定理，231
集合
    有界集，8
    开集，7
符号函数，180
单点集，224
斯莱特条件，260
源定位问题，90
稀疏约束问题，221

谱分解，5
谱范数，4
矩阵的平方根，21
标准基，1
驻点，17，207
严格全局极大点，13
严格全局极小点，13
严格局部极大点，15
严格局部极小点，15
严格分离定理，232
严格凹函数，136
严格凸函数，135
严格对角占优矩阵，22
强凸性参数，161
强对偶性，295
强凸函数，161，227

次线性收敛率，220
充分下降引理，85，214

支撑，221
支撑函数，154
支撑超平面定理，295

总体最小二乘，276

信赖域子问题，179，273

单位和集，208

魏尔斯特拉斯定理，25

良态矩阵，70

范德蒙德，47

单位单纯形，2，308

弱对偶定理，293

杨不等式，157

# 非线性优化导论

本书建立在成功的第一版框架之上，是优化领域的现代导论。作者的目标是提供非线性优化的理论和算法基础，并展示来自应用科学不同领域的多种应用。

- 逐步而严谨地构建理论、算法、应用和实际实现之间的联系；
- 包含广泛的应用，如圆拟合、切比雪夫中心、费马-韦伯问题、去噪、聚类、总体最小二乘和正交回归；
- 从理论和算法两方面研究应用，阐释对偶性等概念；
- 包含优化书籍中通常不涉及的若干主题，如稀疏约束优化中的最优性条件、隐凸性和总体最小二乘。

本书使用Python和MATLAB程序来展示如何实现这些理论。书中描述并使用了极其流行的CVX工具箱（MATLAB）和CVXPY模块（Python）。

超过250道理论、算法和数值练习题可增强读者对主题的理解。（其中超过70道提供了详细解答，许多其他题目也提供了最终答案。）理论和算法主题通过Python和MATLAB示例加以说明。

**阿米尔·贝克**是特拉维夫大学数学科学学院的教授。他的研究兴趣在于连续优化，包括理论和算法分析及其应用。他发表了大量论文，并在国际会议上做过特邀报告。他曾获得INFORMS法卡斯奖（2022年）、以卓越教学著称的萨洛蒙·西蒙·马尼奖以及亨利·陶布研究奖。他担任多家期刊的编委会成员。他的研究得到了多个资助机构的支持，包括以色列科学基金会、德以基金会、美以双边基金会、以色列科学与能源部以及欧盟。

有关MOS和SIAM书籍、期刊、会议、会员资格或活动的更多信息，请联系：

工业与应用数学学会
3600 Market Street, 6th Floor
Philadelphia, PA 19104-2688 USA
+1-215-382-9800
siam@siam.org • www.siam.org

数学优化学会
3600 Market Street, 6th Floor
Philadelphia, PA 19104-2688 USA
+1-215-382-9800 x319
service@mathopt.org • www.mathopt.org

M032