# 数学与Python稀疏估计：构建逻辑的100道练习

## 前言

大约在 2017 年，当我从日本大阪大学的数学系转到统计系时，我开始考虑稀疏估计问题。我研究信息论和图模型已有三十多年。

我找到的第一本书是 T. Hastie、R. Tibshirani 和 M. Wainwright 所著的《Statistical Learning with Sparsity》。我认为它更像是一本专著而非教科书，对于非专业人士来说通读它会很困难。然而，我下载了书中引用的五十多篇论文并全部阅读了。事实上，这本书并没有指导任何内容，只是建议如何学习稀疏性。随着我对材料的理解，统计学与凸优化之间的对比逐渐吸引了我。

另一方面，似乎稀疏性的核心研究成果大约在 2010-2015 年间出现。然而，我仍然认为存在进一步的可能性和扩展。本书包含所有的数学推导和源程序，因此研究生可以借助本书从头开始构建任何流程。

最近，我出版了《Statistical Learning with Math and R》（SLMR）、《Statistical Learning with Math and Python》（SLMP）和《Sparse Estimation with Math and R》（SEMR）。这些书籍背后有着共同的理念（XXMR/XXMP）。它们不仅提供关于统计学习和稀疏估计的知识，还通过遵循推导的每一步和源程序的每一行来帮助构建你大脑中的逻辑。我经常遇到从事机器学习和统计分析的数据科学家进行研究合作，并将我的学生介绍给他们。我最近发现，他们几乎都认为（数学）逻辑，而不是知识和经验，是把握工作本质的最关键能力。我们必要的知识每天都在变化，并且可以在需要时获得。然而，逻辑使我们能够检查互联网上的每一项内容是否正确，并跟上任何变化；没有它，我们甚至可能错过机会。

### SEMP 的独特之处是什么？

我将本书的特点总结如下。

1.  **培养逻辑**
    为了把握学科的本质，我们对每个机器学习问题进行数学建模和求解，并构建相应的程序。SEMP 将“逻辑”灌输到读者的脑海中。读者将同时获得机器学习的知识和思想，这样即使出现新技术，他们也能顺利跟上变化。在解决 100 个问题后，大多数学生会说“我学到了很多”。

2.  **不仅仅是故事**
    如果有编程代码，你可以立即采取行动。如果一本机器学习书籍不提供源代码，那是很遗憾的。即使有可用的软件包，如果我们看不到程序的内部工作原理，我们所能做的就是将数据输入这些程序。在 SEMP 中，大多数流程都提供了程序代码。在读者不理解数学的情况下，代码将帮助他们理解其含义。

3.  **不仅仅是一本操作指南：由大学教授撰写的学术著作。**
    本书解释了如何使用软件包，并为不熟悉它们的人提供了执行示例。然而，由于只能看到输入和输出，我们只能将流程视为一个黑匣子。在这个意义上，读者的满足感将是有限的，因为他们无法获得学科的本质。SEMP 旨在向读者展示机器学习的核心，更像是一本成熟的学术著作。

4.  **解决 100 道练习题：问题根据大学生的反馈进行了改进**
    本书中的练习题已在大学讲座中使用，并根据学生的反馈进行了完善。精选了最佳的 100 道题目。每章（练习题除外）都提供了解决方案，通过阅读本书，你可以解决所有的练习题。

5.  **自成体系**
    我们都曾因“详情请参阅文献 XX”这样的短语而感到沮丧。除非你是热情的读者或研究人员，否则没人会去寻找那些参考文献。在本书中，我们以不需要查阅外部参考文献的方式呈现材料。此外，证明是简单的推导，复杂的证明则放在每章末尾的附录中。SEMP 完成了所有的讨论，包括附录。

6.  **读者页面：问题、讨论和程序文件**
    读者可以通过 [`​bayesnet.​org/​books`](https://bayesnet.org/books) 就本书提出任何问题。

## 致谢

作者感谢杨天乐、新村亮介、龟井智弘和柏原大地对日文手稿的校对。作者感谢河野修一、松井英俊和广濑敬教授在本书出版前三年提供的宝贵建议。这本英文书主要基于共立出版株式会社于 2020 年出版的日文版。作者感谢共立出版株式会社，特别是其编辑部成员石井哲也先生和大谷咲女士。作者还感谢 Springer 的菅野美绪女士为出版做准备并提供手稿建议。

Joe Suzuki
日本大阪
2021 年 9 月

© 作者，根据与 Springer Nature Singapore Pte Ltd. 的独家许可协议，2021 年
J. Suzuki
Sparse Estimation with Math and Python
[`doi.org/10.1007/978-981-16-1438-5_1`](https://doi.org/10.1007/978-981-16-1438-5_1)

# 1. 线性回归

Joe Suzuki^(1  )
(1) 日本大阪府丰中市，大阪大学工程科学研究生院
Joe Suzuki
电子邮件：j-suzuki@sigmath.es.osaka-u.ac.jp



在一般统计学中，我们通常假设样本数量 *N* 大于变量数量 *p*。如果情况并非如此，可能无法使用最小二乘法求解最佳拟合回归系数，或者使用某种信息准则比较总计 `$$2^p$$` 个模型的计算成本过高。

当 *p* 大于 *N*（也称为稀疏情况）时，即使是线性回归，也更常见的是最小化一个修正的目标函数，而非通常的平方误差。该修正函数添加了一项以防止系数过大（即所谓的正则化项）。如果正则化项是一个常数 `$$\lambda $$` 乘以系数向量的 L1-范数（或 L2-范数），则称为 Lasso（或岭回归）。在 Lasso 的情况下，如果 `$$\lambda $$` 的值增大，将会有更多系数变为 0，而当 `$$\lambda $$` 达到某个值时，所有系数最终都将变为 0。从这个意义上说，我们可以说 Lasso 也起到了模型选择的作用。

在本章中，我们将考察 Lasso 的性质，并与岭回归的性质进行比较。之后，我们将研究弹性网络，这是一种结合了岭回归和 Lasso 优点的正则化回归方法。最后，我们将考虑如何选择合适的 `$$\lambda $$` 值。

## 1.1 线性回归

在本章中，令 `$$N\ge 1$$` 和 `$$p\ge 1$$` 为整数，并令矩阵 `$$X\in {\mathbb R}^{N\times p}$$` 的 (*i*, *j*) 元素和向量 `$$y\in {\mathbb R}^N$$` 的第 *k* 个元素分别记为 `$$x_{i,j}$$` 和 `$$y_k$$`。使用这些 *X* 和 *y*，我们寻找使 `$$\Vert y-\beta _0-X\beta \Vert ²$$` 最小化的截距 `$$\beta _0\in {\mathbb R}$$` 和斜率 `$$\beta =[\beta _1,\ldots ,\beta _p]^T$$`。这里，`$$z=[z_1,\ldots ,z_N]^T$$` 的 L2-范数记为 `$$\Vert z\Vert :=\sqrt{\sum _{i=1}^N z_i²}$$`。



首先，为了简化问题，我们假设 *X* 的第 *j* 列 `$(j=1,\ldots , p)$` 和 *y* 已经中心化。也就是说，对于每个 `$j=1,\ldots ,p$`，定义 `$\bar{x}_j:=\frac{1}{N}\sum _{i=1}^N x_{i,j}$`，并假设 `$\bar{x}_j$` 已从每个 `$x_{i,j}$` 中减去，从而满足 `$\bar{x}_j=0$`。类似地，定义 `$\bar{y}:=\frac{1}{N}\sum _{i=1}^N y_{i}$`，我们假设 `$\bar{y}$` 已预先从每个 `$y_{i}$` 中减去，从而满足 `$\bar{y}=0$`。在此条件下，我们需要求解的参数 `$(\hat{\beta }_0,\hat{\beta })$` 之一，例如 `$\hat{\beta }_0$`，始终为 0。特别地，成立 `$0=\frac{\partial }{\partial \beta _0}\sum _{i=1}^N(y_i-\beta _0-\sum _{j=1}^px_{i,j}\beta _j)² =-2N(\bar{y}-\beta _0-\sum _{j=1}^p \bar{x}_{j}\beta _j) =2N{\beta }_0 $`。因此，从现在起，不失一般性，我们可以假设截距 `$\beta _0$` 为零，并在后续计算中使用这一点。

我们首先观察以下等式：
```
\begin{aligned} \left[ \begin{array}{c} \displaystyle \frac{\partial }{\partial \beta _1}\sum _{i=1}^N(y_i-\sum _{k=1}^p \beta _kx_{i,k})²\\ \vdots \\ \displaystyle \frac{\partial }{\partial \beta _p}\sum _{i=1}^N(y_i-\sum _{k=1}^p \beta _kx_{i,k})²\\ \end{array}\right]&= -2 \left[ \begin{array}{c@{\quad }c@{\quad }c} x_{1,1}&{}\cdots &{}x_{N,1}\\ \vdots&{}\ddots &{} \vdots \\ x_{1,p}&{}\cdots &{}x_{N,p}\end{array} \right] \left[ \begin{array}{c} \displaystyle y_1-\sum _{k=1}^p \beta _kx_{1,k}\\[1mm] \vdots \\ \displaystyle y_N-\sum _{k=1}^p \beta _kx_{N,k} \end{array} \right] \nonumber \\&=-2X^T(y-X\beta ). \end{aligned}
```
(1.1)

特别地，每一侧的第 *j* 个元素可以重写如下：
```
-2\sum _{i=1}^Nx_{i,j}(y_i-\sum _{k=1}^p\beta _kx_{i,k}).
```

因此，当我们令 (1.1) 的右侧等于 0，并且如果 `$X^TX$` 可逆，那么 `$\beta$` 变为
```
\hat{\beta }=(X^TX)^{-1}X^Ty.
```
(1.2)

对于 `$p=1$` 的情况，将 *X* 的每一列写为 `$x_1,\ldots ,x_N$`；我们看到
```
\hat{\beta }=\frac{\sum _{i=1}^Nx_iy_i}{\sum _{i=1}^Nx_i²}.
```
(1.3)

如果我们没有执行数据中心化，我们仍然会得到相同的斜率 `$\hat{\beta }$`，尽管截距 `$\hat{\beta }_0$` 将是
```
\hat{\beta }_0=\bar{y}-\sum _{j=1}^p \bar{x}_j\hat{\beta }_j.
```
(1.4)

这里，`$\bar{x}_j\,(j=1,\ldots ,p)$` 和 `$\bar{y}$` 是数据中心化之前的均值。

我们可以使用 Python 实现上述内容，如下所示：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figa_HTML.png](img/499043_1_En_1_Figa_HTML.png)

在本书中，我们更关注稀疏情况，即 *p* 大于 *N* 的情况。在这种情况下，会出现一个问题。当 `$N<p$` 时，矩阵 `$X^TX$` 没有逆矩阵。事实上，由于
```
{{\,\mathrm{rank}\,}}(X^TX)\le {{\,\mathrm{rank}\,}}(X)\le \min \{N,p\}=N<p,
```
`$X^TX$` 是奇异的。此外，当 *X* 恰好有两列相同时，`{{\,\mathrm{rank}\,}}(X)<p`，逆矩阵不存在。

另一方面，如果 *p* 相当大，我们在进行模型选择时，有 *p* 个自变量可供选择作为变量的预测因子。因此，组合是
```
\{\},\{1\},\{2\},\ldots ,\{1,\ldots ,p\}
```
（即我们是否选择每个变量）。这意味着我们必须比较总共 `$2^p$` 个模型。然后，为了通过使用信息准则或交叉验证来提取合适的模型组合，所需的计算资源将随着变量数 *p* 的增加而呈指数增长。

为了处理这类问题，让我们考虑以下内容。设 `$\lambda \ge 0$` 是一个常数。我们向 `$\Vert y-X\beta \Vert ²$` 添加一项，该项对 `$\beta$` 的大小过大进行惩罚。具体来说，我们定义
```
L:=\frac{1}{2N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert _1
```
(1.5)
或
```
L:=\frac{1}{N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert ²_2.
```
(1.6)

我们现在的工作是求解上述某个量的最小化器 `$\beta \in {\mathbb R}^p$`。这里，对于 `$\beta =[\beta _1,\ldots ,\beta _p]^T$`，`$\Vert \beta \Vert _1:=\sum _{j=1}^p|\beta _j|$` 是 L1 范数，`$\Vert \beta \Vert _2:= \sqrt{\sum _{j=1}^p\beta _j²}$` 是 `$\beta$` 的 L2 范数。更具体地说，我们将均值中心化的 `$X\in {\mathbb R}^{N\times p}$` 和 `$y\in {\mathbb R}^N$` 代入 (1.5) 或 (1.6)，然后关于斜率 `$\hat{\beta }\in {\mathbb R}^p$` 最小化它（这分别称为 Lasso 或 Ridge），最后，我们使用 (1.4) 计算 `$\hat{\beta }_0$`。



## 1.2 次导数

为了解决 Lasso 的最小化问题，我们需要一种优化不可微函数的方法。当我们想找到单变量多项式（例如 `f(x)=x³-2x+1`）的极大值或极小值点 *x* 时，我们可以对其求导并求解 `f'(x)=0`。然而，当我们遇到像 `f(x)=x²+x+2|x|` 这样包含绝对值的函数时，我们该怎么办呢？为了解决这个问题，我们需要将微分的概念扩展到一个更一般的形式。

在接下来的论述中，让我们假设 *f* 是凸函数 [4, 6]。一般来说，如果对于任意 `0<α<1` 和 `x,y∈R`，`f(αx+(1-α)y)≤αf(x)+(1-α)f(y)` 成立，我们称 *f* 是凸（向下）的^(¹)。例如，`f(x)=|x|` 是凸的（图 1.1，左），因为它满足 `|αx+(1-α)y|≤α|x|+(1-α)|y|`。要验证这一点，由于两边都是非负的，右边平方减去左边平方得到 `2α(1-α)(|xy|-xy)≥0`。再举一个例子，考虑
```
f(x) = { 1, x ≠ 0
       { 0, x = 0
```
(1.7) 这个函数满足以下条件：`f(α·0+(1-α)·1)=1>1-α=αf(0)+(1-α)f(1)`。因此，它不是凸的（图 1.1，右）。如果函数 *f* 和 *g* 是凸的，那么对于任意 `β,γ≥0`，函数 `βf(x)+γg(x)` 也一定是凸的，因为以下不等式成立：
```
β{f(αx+(1-α)y)} + γ{g(αx+(1-α)y)}
≤ αβf(x) + (1-α)βf(y) + αγg(x) + (1-α)γg(y)
= α{βf(x)+γg(x)} + (1-α){βf(y)+γg(y)}.
```
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig1_HTML.png](img/499043_1_En_1_Fig1_HTML.png)

图 1.1

左：`f(x)=|x|` 是凸的。然而，在原点处，左右两侧的导数不同；因此，它不可微。右：我们不能仅从其形状来判断，但这个函数不是凸的。

接下来，对于任意凸函数 `f: R→R`，任意固定 `x₀∈R`。对于所有 `x∈R`，我们称满足以下条件的所有 `z∈R` 的集合
```
f(x) ≥ f(x₀) + z(x - x₀)
```
(1.8) 是 *f* 在 `x₀` 处的次导数。

如果 *f* 在 `x₀` 处可微，那么次导数将是一个只包含一个元素的集合，即 `f'(x₀)`。^(²) 我们证明如下。

首先，凸函数 *f* 在 `x₀` 处可微；因此，它满足 `f(x)≥f(x₀)+f'(x₀)(x-x₀)`。要理解这一点，由于 *f* 是凸的，`f(αx+(1-α)x₀)≤αf(x)+(1-α)f(x₀)`。这可以改写为 `f(x) ≥ f(x₀) + [f(x₀+α(x-x₀))-f(x₀)] / [α(x-x₀)] * (x-x₀)`。事实上，无论 `x<x₀` 还是 `x>x₀`，我们都有 `lim_{α↘0} [f(x₀+α(x-x₀))-f(x₀)] / [α(x-x₀)] = f'(x₀)` 成立。因此，上述不等式成立。

其次，当凸函数 *f* 在 `x₀` 处可微时，我们可以证明 `f'(x₀)` 是满足 (1.8) 的唯一 *z* 值。特别地，当 `x>x₀` 时，为了满足 (1.8)，我们需要 `[f(x)-f(x₀)] / (x-x₀) ≥ z`。类似地，当 `x<x₀` 时，为了满足 (1.8)，我们需要 `[f(x)-f(x₀)] / (x-x₀) ≤ z`。因此，*z* 需要大于或等于 `x₀` 处的左导数，同时小于或等于 `x₀` 处的右导数。由于 *f* 在 `x₀` 处可微，这两个导数相等；这便完成了证明。



本书的主要关注点特指 `f(x)=|x|` 且 `x_0=0` 的情况。因此，根据 (1.8)，其子导数是满足对于任意 `x \in \mathbb{R}`，`|x| \ge zx` 的 `z` 的集合。这些 `z` 值位于大于等于 `-1` 且小于等于 1 的区间内，并且对于任意 `x`，`|x| \ge zx \ \Longleftrightarrow \ |z| \le 1` 成立。让我们来验证一下。如果对于任意 `x`，`|x| \ge zx` 成立，那么对于 `x>0` 和 `x<0`，分别需要满足 `z \le 1` 和 `z \ge -1`。反之，如果 `-1 \le z \le 1`，那么对于任意 `x \in \mathbb{R}`，`zx \le |z| \cdot |x| \le |x|` 成立。

### 示例 1

通过将情况分为 `x<0`、`x=0` 和 `x>0` 三种，找出使 `x²-3x+|x|` 和 `x²+x+2|x|` 取得最小值的 `x` 值。注意，对于 `x \neq 0`，我们可以求出它们的通常导数，但对于 `f(x)=|x|` 在 `x=0` 处，其子导数是区间 `[-1,1]`。

```
\begin{aligned} x²-3x+|x|&=\left\{ \begin{array}{ll} x²-3x+x,&\ x\ge 0\\ x²-3x-x,&\ x< 0\\ \end{array} \right. = \left\{ \begin{array}{ll} x²-2x,&\ x\ge 0\\ x²-4x,&\ x< 0\\ \end{array} \right. \\ (x²-3x+|x|)'&=\left\{ \begin{array}{ll} 2x-2,&\ x>0\\ 2x-3+[-1,1]=-3+[-1,1]=[-4,-2]\not \ni 0,&\ x= 0\\ 2x-4<0,&\ x<0\. \end{array} \right. \end{aligned}
```

因此，`x²-3x+|x|` 在 `x=1` 处取得最小值（图 1.2，左）。

```
\begin{aligned} x²+x+2|x|&=\left\{ \begin{array}{ll} x²+x+2x,&\ x\ge 0\\ x²+x-2x,&\ x< 0\\ \end{array} \right. = \left\{ \begin{array}{ll} x²+3x,&\ x\ge 0\\ x²-x,&\ x< 0\\ \end{array} \right. \\ (x²+x+2|x|)'&=\left\{ \begin{array}{ll} 2x+3>0,&\ x>0\\ 2x+1+2[-1,1]=1+2[-1,1]=[-1,3]\ni 0,&\ x= 0\\ 2x-1<0,&\ x<0\. \end{array} \right. \end{aligned}
```

因此，`x²+x+2|x|` 在 `x=0` 处取得最小值（图 1.2，右）。我们使用以下代码来绘制图形。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figb_HTML.png](img/499043_1_En_1_Figb_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig2_HTML.png](img/499043_1_En_1_Fig2_HTML.png)

**图 1.2**

`x²-3x+|x|`（左）在 `x=1` 处取得最小值，`x²+x+2|x|`（右）在 `x=0` 处取得最小值。两者在 `x=0` 处均不可导。尽管不可导，但该点对于右侧图形而言是一个最小值点。

`|x|` 在 `x=0` 处的子导数是区间 `[-1,1]`。这一事实总结了本章内容。

## 1.3 Lasso

如第 1.1 节所述，用于最小化以下表达式的方法

```
L:=\frac{1}{2N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert _1 \qquad \qquad \qquad \text {(1.5)}
```

被称为 Lasso [28]。

从 (1.5) 和 (1.6) 的公式化可以看出，Lasso 和 Ridge 在试图控制回归系数 `\beta` 的大小这一意义上是相同的。然而，Lasso 还具有将显著系数保留为非负的特性，这在变量选择中特别有益。让我们考虑其机制。

注意在 (1.5) 中，第一项除以 2 并非本质：如果我们把 `\lambda` 的值加倍，会得到一个等价的公式化。为简单起见，首先让我们假设

```
\frac{1}{N}\sum _{i=1}^Nx_{i,j}x_{i,k}= \left\{ \begin{array}{ll} 1,&\ j=k\\ 0,&\ j\not =k \end{array} \right.
```

(1.9) 成立，并令 `s_j=\frac{1}{N}\sum _{i=1}^N x_{i,j}y_i`。在此假设下，计算变得简单得多。

求解 `L` 关于 `\beta_j` 的子导数得到

```
0\in -\frac{1}{N}\sum _{i=1}^Nx_{i,j}\left( y_i-\sum _{k=1}^px_{i,k}\beta _k\right) +\lambda \left\{ \begin{array}{ll} 1,&\ \beta _j>0\\ {[-1,1]},&\ \beta _j=0\\ -1,&\ \beta _j<0 \end{array} \right.
```

(1.10) 这意味着

```
0\in \left\{ \begin{array}{ll} -s_j+\beta _j+\lambda ,&\ \beta _j>0\\ -s_j+\beta _j+\lambda {[-1,1]},&\ \beta _j=0\\ -s_j+\beta _j-\lambda ,&\ \beta _j<0\. \end{array} \right.
```

![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig3_HTML.png](img/499043_1_En_1_Fig3_HTML.png)

**图 1.3**

当 `\lambda =5` 时，函数 `\mathcal{S}_{\lambda }(x)` 的形状。



因此，我们得到
$$ \beta _j=\left\{ \begin{array}{ll} s_j-\lambda ,&\ s_j>\lambda \\ 0,&\ -\lambda \le s_j\le \lambda \\ s_j+\lambda ,&\ s_j<-\lambda . \end{array} \right. $$
这里，等式右边可以用以下函数重写：
$$\begin{aligned} \mathcal{S}_\lambda (x)=\left\{ \begin{array}{ll} x-\lambda ,&\ x>\lambda \\ 0,&\ -\lambda \le x\le \lambda \\ x+\lambda ,&\ x<-\lambda \end{array} \right. \end{aligned}$$
(1.11)
从而变为
$$\beta _j=\mathcal{S}_\lambda (s_j)$$
。我们使用下面提供的代码，在图 1.3 中绘制了当
$$\lambda =5$$
时
$$\mathcal{S}_\lambda (x)$$
的图像：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figc_HTML.png](img/499043_1_En_1_Figc_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figd_HTML.png](img/499043_1_En_1_Figd_HTML.png)

接下来，让我们考虑不满足 (1.9) 的情况。我们将 (1.10) 重写为
$$0\in -\frac{1}{N}\sum _{i=1}^Nx_{i,j}(r_{i,j}-x_{i,j}\beta _j)+\lambda \left\{ \begin{array}{ll} 1,&\ \beta _j>0\\ {[-1,1]},&\ \beta _j=0\\ -1,&\ \beta _j<0\. \end{array} \right. $$
这里，我们用
$$r_{i,j}$$
表示
$$\displaystyle y_i-\sum _{k\not =j}x_{i,k}\beta _k$$
，并令
$$\displaystyle \frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j}$$
为
$$s_j$$
。接下来，固定
$$\beta _k$$
(
$$k\not =j$$
)，并更新
$$\beta _j$$
。我们从
$$j=1$$
到
$$j=p$$
重复此过程，直到收敛（坐标下降法）。例如，我们可以如下实现该算法：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fige_HTML.png](img/499043_1_En_1_Fige_HTML.png)

请注意，在这里，我们获得
$$\beta$$
的值后，使用
$$\bar{x}_j\,(j=1,\ldots ,p)$$
和
$$\bar{y}$$
来计算
$$\beta _0$$
的值。以下的中心化函数执行数据中心化并返回一个包含 5 个结果的列表。
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figf_HTML.png](img/499043_1_En_1_Figf_HTML.png)

因此，我们可以先对数据进行标准化，然后执行 Lasso，最后恢复数据。这样做的目的是为了同时检查我们的所有数据。因为该算法将所有小于或等于
$$\lambda$$
的
$$\hat{\beta }_j$$
设置为 0，我们不希望它基于索引
$$j=1,\ldots ,p$$
。*X* 的每一列 *j* 除以 `scale[j]`，因此，估计的
$$\beta _j$$
会相应地变大。然后我们也将
$$\beta _j$$
除以 `scale[j]`。

### 示例 2

将美国犯罪数据 https://web.stanford.edu/~hastie/StatLearnSparsity/data.htm 放入文本文件 `crime.txt` 中，我们将每百万居民的犯罪率设置为目标变量，然后通过执行 Lasso 从下面的列表中选择合适的解释变量。

| 列 | 协变量/响应变量 | 变量定义 |
| --- | --- | --- |
| 1 | 响应变量 | 每百万居民的犯罪率 |
| 2 |   | （我们目前不使用此项） |
| 3 | 协变量 | 年度警察经费 |
| 4 | 协变量 | 25 岁以上拥有 4 年高中教育的人口百分比 |
| 5 | 协变量 | 16-19 岁未在高中就读且非高中毕业生的人口百分比 |
| 6 | 协变量 | 18-24 岁在大学就读的人口百分比 |
| 7 | 协变量 | 25 岁以上拥有至少 4 年大学教育的人口百分比 |

我们调用函数 `linear_lasso` 并按如下所述执行：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figg_HTML.png](img/499043_1_En_1_Figg_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig4_HTML.png](img/499043_1_En_1_Fig4_HTML.png)

**图 1.4**

示例 2 的结果。在 Lasso 的情况下，我们看到随着
$$\lambda$$
的增加，系数减小。在某个
$$\lambda$$
值下，所有系数都将为 0。每个系数变为 0 时的
$$\lambda$$
值各不相同。

正如我们在图 1.4 中所看到的，随着
$$\lambda$$
的增加，每个系数的绝对值减小。当
$$\lambda$$
达到某个值时，所有系数都变为 0。换句话说，对于每个
$$\lambda$$
值，非零系数的集合是不同的。$$\lambda$$
越大，所选变量的集合就越小。

在执行坐标下降时，通常从一个足够大的
$$\lambda$$
开始，使得每个系数都为零，然后逐渐减小
$$\lambda$$
。这种方法称为热启动，它利用了这样一个事实：当我们想要计算所有
$$\lambda$$
值的系数
$$\beta$$
时，通过将
$$\beta$$
的初始值设置为前一个
$$\lambda$$
的估计值
$$\beta$$
，可以提高计算性能。例如，我们可以如下编写程序：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figh_HTML.png](img/499043_1_En_1_Figh_HTML.png)

### 示例 3

我们使用热启动方法来重现示例 2 中每个
$$\lambda$$
对应的系数
$$\beta$$
。



![../images/499043_1_En_1_Chapter/499043_1_En_1_Figi_HTML.png](img/499043_1_En_1_Figi_HTML.png)首先，我们让`$$\lambda $$`的值足够大，使得所有`$$\beta _j\,(j=1,\ldots ,p)$$`都为 0，然后在执行坐标下降的同时逐渐减小`$$\lambda $$`的大小。这里，为简单起见，我们假设对于每个`$$j=1,\ldots ,p$$`，都有`$$\sum _{i=1}^Nx_{i,j}²=1$$`；此外，`$$\sum _{i=1}^Nx_{i,j}y_i$$`的值都不同。在这种情况下，使得`$$\beta _j=0\,(j=1,\ldots ,p)$$`的最小`$$\lambda $$`可以通过`$$\displaystyle \lambda =\max _{1\le j\le p}\left| \frac{1}{N}{\sum _{i=1}^Nx_{i,j}y_i}\right| $$`计算得出。特别地，对于任何大于此公式的`$$\lambda $$`，都将满足对于所有`$$j=1,\ldots ,p$$`，`$$\beta _j=0$$`。然后，我们有`$$r_{i,j}=y_i\,(i=1,\ldots ,N)$$`和`$$-\lambda \le -\frac{1}{N}\sum _{i=1}^Nx_{i,j}(r_{i,j}-x_{i,j}\beta _j)\le \lambda $$`成立。因此，当我们减小`$$\lambda $$`的大小时，其中一个`*j*`的值将满足`$$\frac{1}{N}|\sum _{i=1}^Nx_{i,j}(r_{i,j}-x_{i,j}\beta _j)|=\lambda $$`。同样，由于`$$\beta _k=0$$`（`$$k\not =j$$`），如果我们继续减小它，仍然有`$$r_{i,j}=y_i\,(i=1,\ldots ,N)$$`，因此，对于那个`*j*`，`$$|\frac{1}{N}{\sum _{i=1}^Nx_{i,j}y_i}|$$`的值变得小于`$$\lambda $$`。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig5_HTML.png](img/499043_1_En_1_Fig5_HTML.png)

图 1.5

示例 4 的执行结果。顶部的数字表示估计的非零系数的数量。

`glmnet`包经常被使用[11]。

示例 4（*Boston*）使用 Boston 数据集，将第 14 列的变量设为目标变量，其他 13 个变量作为预测变量，我们绘制了一个与前一个类似的图形（图 1.5）。

| 列 | 变量 | 变量定义 |
| --- | --- | --- |
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺的地块比例 |
| 3 | INDUS | 城镇非零售商业用地比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每栋住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单位比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 径向公路的可达性指数 |
| 10 | TAX | 每$10,000 的全额财产税率 |
| 11 | PTRATIO | 城镇师生比例 |
| 12 | BLACK | 城镇黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以$1,000 为单位） |

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figj_HTML.png](img/499043_1_En_1_Figj_HTML.png)到目前为止，我们已经看到了 Lasso 在变量选择过程中如何有用。然而，我们还没有解释为什么我们寻求最小化`$$\beta \in {\mathbb R}^p$$`的(1.5)。为什么我们不考虑最小化以下通常的信息准则`$$\begin{aligned} \frac{1}{2N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert _0 \end{aligned}$$`（1.12）对于`$$\beta $$`？这里，`$$\Vert \cdot \Vert _0$$`表示该向量中非零元素的数量。

Lasso 以及将在下一章讨论的 Ridge，其优点在于最小化是凸的。对于一个全局凸函数，由于最小值和极小值重合，我们可以有效地搜索最优解。另一方面，通过(1.12)的最小化需要变量数`*p*`的指数时间。特别是，由于(1.7)中的函数不是凸的，`$$\Vert \beta \Vert _0$$`也不能是凸的。因此，我们需要考虑最小化(1.5)。一个优化问题只有在存在有效的搜索算法时才变得有意义。

## 1.4 Ridge

在第 1.1 节中，我们对`$$X\in {\mathbb R}^{N\times p},\ y\in {\mathbb R}^N$$`做了一个假设，即矩阵`$$X^TX$$`是可逆的，并且基于此，我们证明了最小化平方误差`$$\Vert y-X\beta \Vert ²$$`的`$$\beta $$`由`$$\hat{\beta }=(X^TX)^{-1}X^Ty$$`给出。



首先，当 `N >= p` 时，`X^TX` 是奇异的可能性并不高，尽管我们可能会遇到另一个问题：当行列式较小时，置信区间会变得显著。为了解决这个问题，我们令 `λ >= 0` 为一个常数，并将 `β` 的范数乘以 `λ` 加到平方误差上。也就是说，考虑最小化以下目标函数的方法：
```
L := (1/N) * ||y - Xβ||² + λ * ||β||²_2
```
（公式 1.6）通常被称为岭回归（Ridge）。对 `L` 关于 `β` 求导得到：
```
0 = -(2/N) * X^T(y - Xβ) + 2λβ
```
如果 `X^TX + λI` 非奇异，我们得到：
```
β̂ = (X^TX + NλI)^{-1} * X^Ty
```
这里，只要 `λ > 0`，即使对于 `N < p` 的情况，`X^TX + NλI` 也是非奇异的。特别是，由于矩阵 `X^TX` 是半正定的，其特征值 `μ_1, ..., μ_p` 都是非负的。因此，`X^TX + NλI` 的特征值可以通过以下方式计算：
```
det(X^TX + NλI - tI) = 0  =>  t = μ_1 + Nλ, ..., μ_p + Nλ > 0
```
因此，所有特征值都是正的。同样，当所有特征值都为正时，它们的乘积 `det(X^TX + NλI)` 也是正的，这等同于说 `X^TX + NλI` 是非奇异的。请注意，无论 `p` 和 `N` 的大小如何，这总是成立的。当 `N < p` 时，`X^TX ∈ R^{p×p}` 的秩小于或等于 `N`，因此该矩阵是奇异的。因此，对于这种情况，以下条件是等价的：
```
λ > 0  <=>  X^TX + NλI 是非奇异的
```
作为岭回归的一个例子，我们可以编写以下程序：
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figk_HTML.png](img/499043_1_En_1_Figk_HTML.png)

**示例 5**

我们使用与示例 2 相同的美国犯罪数据，并执行以下分析。为了控制每个预测变量系数的大小，我们调用函数 `ridge` 然后执行。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figl_HTML.png](img/499043_1_En_1_Figl_HTML.png)

在图 1.6 中，我们绘制了每个系数如何随 `λ` 的值变化。
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig6_HTML.png](img/499043_1_En_1_Fig6_HTML.png)

**图 1.6**

示例 5 的执行结果。基于岭回归，系数 `β` 随 `λ` 的变化。随着 `λ` 变大，每个系数都减小到 0。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figm_HTML.png](img/499043_1_En_1_Figm_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fign_HTML.png](img/499043_1_En_1_Fign_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figo_HTML.png](img/499043_1_En_1_Figo_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figp_HTML.png](img/499043_1_En_1_Figp_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figq_HTML.png](img/499043_1_En_1_Figq_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figr_HTML.png](img/499043_1_En_1_Figr_HTML.png)

## 1.5 Lasso 与 Ridge 的比较

接下来，让我们比较 Lasso 的图 1.4 和 Ridge 的图 1.6。我们可以看到，它们在 `λ` 变大时，每个系数的绝对值都趋近于 0 这一点上是相同的。然而，在 Lasso 的情况下，当 `λ` 达到某个值时，其中一个系数会精确地变为零，并且每个变量达到该值的时间点各不相同。因此，Lasso 可以用于变量选择。

到目前为止，我们已经从分析上展示了这一事实，但从几何角度获得直觉也是很好的。当人们想要比较 Lasso 和 Ridge 时，类似于图 1.7 中的图形被广泛使用。
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig7_HTML.png](img/499043_1_En_1_Fig7_HTML.png)

**图 1.7**

每个椭圆以 `(β̂_1, β̂_2)` 为中心，代表连接所有给出公式 (1.13) 相同值的点的等高线。左图中的菱形是 L1 正则化约束 `|β_1| + |β_2| <= C'`，而右图中的圆是 L2 正则化约束 `β_1² + β_2² <= C`。



令 $p=2$，使得 $X\in {\mathbb R}^{N\times p}$ 由两列 $x_{i,1},x_{i,2}\,(i=1,\ldots ,N)$ 组成。在最小二乘过程中，我们求解使 $\displaystyle S:=\sum _{i=1}^N(y_i-\beta _1x_{i,1}-\beta _2x_{i,2})²$ 最小化的 $\beta _1,\beta _2$ 值。目前，我们分别用 $\hat{\beta }_1,\hat{\beta }_2$ 表示它们。这里，如果我们令 $\hat{y}_i=x_{i,1}\hat{\beta }_1+x_{i,2}\hat{\beta }_2$，则有 $\sum _{i=1}^Nx_{i,1}(y_i-\hat{y}_i)=\sum _{i=1}^Nx_{i,2}(y_i-\hat{y}_i)=0.$ 然而，由于对于任意 $\beta _1,\beta _2$，$y_i-\beta _1x_{i,1}-\beta _2x_{i,2}=y_i-\hat{y}_i-(\beta _1-\hat{\beta }_1)x_{i,1}-(\beta _2-\hat{\beta }_2)x_{i,2}$ 成立，我们可以将待最小化的量 $\displaystyle \sum _{i=1}^N(y_i-\beta _1x_{i,1}-\beta _2x_{i,2})²$ 重写如下：
$$
\begin{aligned} (\beta _1-\hat{\beta }_1)²\sum _{i=1}^Nx_{i,1}²+2(\beta _1-\hat{\beta }_1)(\beta _2-\hat{\beta }_2)\sum _{i=1}^Nx_{i,1}x_{i,2}+(\beta _2-\hat{\beta }_2)²\sum _{i=1}^Nx_{i,2}² +\sum _{i=1}^N(y_i-\hat{y}_i)² \end{aligned}
$$
(1.13) 当然，如果我们在此令 $(\beta _1,\beta _2)=(\hat{\beta }_1,\hat{\beta }_2)$，我们便得到最小值（$=$ RSS）。

因此，我们可以从以下角度看待 Lasso 和 Ridge 问题：最小化量 (1.5) 和 (1.6) 分别等价于寻找满足约束 $\beta _1²+\beta _2²\le C$ 和 $|\beta _1|+|\beta _2|\le C'$ 的 $(\beta _1,\beta _2)$ 值，这些值同时最小化量 (1.13)（这里，$\lambda$ 较大的情况等价于 $C,C'$ 较小的情况）。

Lasso 的情况与图 1.7 左图相同。椭圆以 $(\hat{\beta }_1,\hat{\beta }_2)$ 为中心，代表量 (1.13) 值相同的等高线。我们扩大椭圆（等高线）的尺寸，一旦它与菱形接触，对应的 $(\beta _1,\beta _2)$ 值就是 Lasso 的解。如果菱形很小（$\lambda$ 很大），它更可能只接触到菱形的四个顶点之一。在这种情况下，$\beta _1,\beta _2$ 中的一个值将变为 0。然而，在 Ridge 情况下，如图 1.7 右图所示，一个圆取代了 Lasso 的菱形；因此，$\beta _1=0,\ \beta _2=0$ 发生的可能性较小。

在这种情况下，如果最小二乘解 $(\hat{\beta }_1,\hat{\beta }_2)$ 位于图 1.8 的绿色区域中，那么我们的解将是 $\beta _1=0$ 或 $\beta _2=0$。此外，当菱形很小（$\lambda$ 很大）时，即使 $(\hat{\beta }_1,\hat{\beta }_2)$ 保持不变，绿色区域也会变大，这就是 Lasso 在变量选择中表现良好的原因。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig8_HTML.png](img/499043_1_En_1_Fig8_HTML.png)

图 1.8

绿色区域代表如果椭圆中心 $(\hat{\beta }_1,\hat{\beta }_2)$ 位于其中，则最优解将满足 $\beta _1=0$ 或 $\beta _2=0$ 的区域。

我们不应忽视 Ridge 的一个优势：它在处理多重共线性情况下的表现。也就是说，即使解释变量矩阵包含高度相关的列，它也能处理得很好。我们定义 ${VIF}:=\frac{1}{1-R²_{X_j|X_{-j}}}$ 为 VIF（方差膨胀因子）。这个值越大，第 *j* 列变量被其他变量解释得越好。这里，$R²_{X_j|X_{-j}}$ 表示以 $X_j$ 为目标变量，其他变量为预测变量的决定系数平方。

示例 6

我们计算波士顿数据集的 VIF。它显示第 9 和第 10 个变量（RAD 和 TAX）具有很强的多重共线性。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figs_HTML.png](img/499043_1_En_1_Figs_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figt_HTML.png](img/499043_1_En_1_Figt_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figu_HTML.png](img/499043_1_En_1_Figu_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figv_HTML.png](img/499043_1_En_1_Figv_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figw_HTML.png](img/499043_1_En_1_Figw_HTML.png)

在通常的线性回归中，如果 VIF 很大，估计系数 $\hat{\beta }$ 将不稳定。特别是，如果两列完全相同，则系数无法求解。此外，对于 Lasso，如果两列高度相关，那么通常其中一个会被估计为 0，另一个被估计为非零。然而，在 Ridge 情况下，对于 $\lambda >0$，即使 *X* 的列 *j* 和 *k* 相同，估计也是可解的，并且两者将获得相同的值。



特别地，我们求
$$L=\frac{1}{N}\sum _{i=1}^N(y_i-\sum _{j=1}^px_{i,j}\beta _j)²+\lambda \sum _{j=1}^p\beta _j²$$
关于 $\beta _k,\beta _l$ 的偏导数，并令其等于 0。
$$0=\left\{ \begin{array}{l} \displaystyle -\frac{1}{N}\sum _{i=1}^Nx_{i,k}(y_i-\sum _{j=1}^px_{i,j}\beta _j)+\lambda \beta _k\\[4mm] \displaystyle -\frac{1}{N}\sum _{i=1}^Nx_{i,l}(y_i-\sum _{j=1}^px_{i,j}\beta _j)+\lambda \beta _l.\\ \end{array} \right.$$
然后，将 $x_{i,k}=x_{i,l}$ 代入每个式子，得到
$$\beta _k=\frac{1}{\lambda N}\sum _{i=1}^Nx_{i,k}(y_i-\sum _{j=1}^px_{i,j}\beta _j)=\frac{1}{\lambda N}\sum _{i=1}^Nx_{i,l}(y_i-\sum _{j=1}^px_{i,j}\beta _j)=\beta _l.$$

### 示例 7

我们针对变量 $X_1,X_2,X_3$ 和 $X_4,X_5,X_6$ 之间存在强相关性的情况执行 Lasso。我们生成 $N=500$ 组数据，其分布方式如下：
$$\begin{aligned}&z_1,z_2,\epsilon ,\epsilon _1,\ldots ,\epsilon _6 \sim N(0,1)\\&\left\{ \begin{array}{l} x_j:=z_1+\epsilon _j/5,\ j=1,2,3\\ x_j:=z_2+\epsilon _j/5,\ j=4,5,6\\ \end{array} \right. \\&y:=3z_1-1.5z_2+2\epsilon . \end{aligned}$$
然后，我们对 $X\in {\mathbb R}^{N\times p},\, y\in {\mathbb R}^N$ 应用带有 Lasso 的线性回归分析。我们在图 1.9 中绘制了系数相对于 $\lambda$ 值的变化情况。自然地，人们可能期望每个相关变量应得到相似的系数值，但事实证明 Lasso 并非如此。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figx_HTML.png](img/499043_1_En_1_Figx_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig9_HTML.png](img/499043_1_En_1_Fig9_HTML.png)

**图 1.9**

示例 7 的执行结果。Lasso 的情况与 Ridge 不同：相关变量没有得到相似的估计系数。当我们使用 `glmnet` 包时，其默认横轴是 L1 范数 [11]。这是值 $\sum _{j=1}^p|\beta _j|$，它随着 $\lambda$ 的增加而减小。因此，这里的图形与以 $\lambda$ 或 $\log \lambda$ 为横轴的图形相比，是左右反转的。

## 1.6 弹性网

到目前为止，我们已经讨论了 Lasso 和 Ridge 的优缺点。本节研究一种旨在结合两者优点的方法，即弹性网。具体来说，该方法考虑寻找使以下式子最小化的 $\beta$ 的问题：
$$\begin{aligned} L:=\frac{1}{2N}\Vert y-X\beta \Vert _2²+\lambda \left\{ \frac{1-\alpha }{2}\Vert \beta \Vert _2²+\alpha \Vert \beta \Vert _1\right\} . \end{aligned}$$
(1.14)

对于 Lasso ($\alpha =1$) 的情况，使 (1.14) 最小化的 $\beta _j$ 是 $\displaystyle \hat{\beta }_j=\frac{S_{\lambda }(\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j})}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²}$，而对于 Ridge ($\alpha =0$)) 的情况，它是 $\displaystyle \hat{\beta }_j=\frac{\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j}}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda }$。在一般情况下，它是
$$\begin{aligned} \hat{\beta }_j=\frac{S_{\lambda \alpha }(\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j})}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )}. \end{aligned}$$
(1.15)

这被称为弹性网。对于每个 $j=1,\ldots ,p$，如果我们求 (1.14) 关于 $\beta _j$ 的次导数，我们得到
$$\begin{aligned}&0\in -\frac{1}{N}\sum _{i=1}^Nx_{i,j}(y_i-\sum _{k=1}^px_{i,k}\beta _k)+\lambda (1-\alpha )\beta _j +\lambda \alpha \left\{ \begin{array}{ll} 1,&{}\ \beta _j>0\\ {[-1,1]},&{}\ \beta _j=0\\ -1,&{}\ \beta _j<0 \end{array} \right. \\&\Longleftrightarrow \ 0\in -\frac{1}{N}\sum _{i=1}^Nx_{i,j}r_{i,j}+\left\{ \frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )\right\} \beta _j +\lambda \alpha \left\{ \begin{array}{ll} 1,&{}\ \beta _j>0\\ {[-1,1]},&{}\ \beta _j=0\\ -1,&{}\ \beta _j<0 \end{array} \right. \\&\Longleftrightarrow \ \left\{ \frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )\right\} \beta =\mathcal{S}_{\lambda \alpha }\left( \frac{1}{N}\sum _{i=1}^Nx_{i,j}r_{i,j}\right) . \end{aligned}$$

这里，令 $\displaystyle s_j:=\frac{1}{N}\sum _{i=1}^Nx_{i,j}r_{i,j}$，$\displaystyle t_j:=\frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )$，以及 $\mu :=\lambda \alpha$。我们使用了以下事实：
$$ 0\in -s_j+t_j\beta _j+\mu \left\{ \begin{array}{ll} 1,&{}\ \beta _j>0\\ {[-1,1]},&{}\ \beta _j=0\\ -1,&{}\ \beta _j<0 \end{array} \right. \ \Longleftrightarrow \ t_j\beta _j=\mathcal{S}_\mu (s_j)\ , $$
其中 $\mathcal{S}_\lambda : {\mathbb R}^p\rightarrow {\mathbb R}^p$ 是一个对每个元素返回 $\mathcal{S}_\lambda$ 的函数。

然后，我们可以基于 (1.15) 编写弹性网的程序，如下所示。这里，我们在 `#` 行添加了一个参数 $\alpha$，唯一的关键变化在于 `##` 的三行。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figy_HTML.png](img/499043_1_En_1_Figy_HTML.png)

### 示例 8



如果在示例 7 的`elastic_net`函数中添加额外参数`alpha = 0, 0.25, 0.5, 0.75`，我们将得到图 1.10 所示的图形。随着`$$\alpha $$`趋近于 0，我们可以观察到相关变量的系数如何变得彼此更接近。这一结果揭示了岭回归如何应对多重共线性。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig10_HTML.png](img/499043_1_En_1_Fig10_HTML.png)

图 1.10

示例 8 的执行结果。`$$\alpha $$`越接近 0（模型越接近岭回归），其处理多重共线性的能力就越强，这与`$$\alpha =1$$`（Lasso）的情况形成对比，在后者中，相关变量的系数并未被同等估计。

## 1.7 关于如何设置`$$\lambda $$`的值

为了给`$$\lambda $$`设置一个合适的值，通常使用交叉验证（CV）方法。^(³)

例如，对每个`$$\lambda $$`进行 10 折交叉验证，将数据分为十组，其中 9 组用于估计`$$\beta $$`，1 组用作测试数据，然后评估模型。通过轮换测试组，我们可以总共执行十次这样的评估，然后计算这些评估值的平均值。接着，我们选择具有最高平均评估值的`$$\lambda $$`。如果我们将目标变量和解释变量的样本数据代入 CV 过程，它会评估每个`$$\lambda $$`值，并返回具有最高评估值的`$$\lambda $$`作为输出。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figz_HTML.png](img/499043_1_En_1_Figz_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Fig11_HTML.png](img/499043_1_En_1_Fig11_HTML.png)

图 1.11

示例 9 的执行结果。我们观察到`$$\lambda =21.98$$`是最佳值。

### 示例 9

我们将函数`cv.glmnet`应用于示例 2 和 5 中的美国犯罪数据集，获得最优的`$$\lambda $$`，将其用于常规的 Lasso，然后得到`$$\beta $$`的系数。对于每个`$$\lambda $$`，该函数还提供测试数据的最小二乘值和置信区间（图 1.11）。图中上方的每个数字代表该`$$\lambda $$`对应的非零系数数量。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaa_HTML.png](img/499043_1_En_1_Figaa_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figab_HTML.png](img/499043_1_En_1_Figab_HTML.png)

对于弹性网络，我们必须对`$$(\alpha ,\lambda )$$`执行双重循环交叉验证。函数`cv_glmnet`为我们提供输出`cvm`，其中包含来自交叉验证的评估值。

### 示例 10

我们生成随机数作为数据，并尝试对`$$(\alpha ,\lambda )$$`进行双重循环交叉验证。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figac_HTML.png](img/499043_1_En_1_Figac_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figad_HTML.png](img/499043_1_En_1_Figad_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figae_HTML.png](img/499043_1_En_1_Figae_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaf_HTML.png](img/499043_1_En_1_Figaf_HTML.png)

针对该问题，我们改变了`$$\alpha $$`的值，并比较了最佳`$$\lambda $$`的评估结果，发现差异在 1%以内，`$$\alpha =0$$`到`$$\alpha =1$$`之间。

![../images/499043_1_En_1_Chapter/499043_1_En_1_Figag_HTML.png](img/499043_1_En_1_Figag_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figah_HTML.png](img/499043_1_En_1_Figah_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figai_HTML.png](img/499043_1_En_1_Figai_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaj_HTML.png](img/499043_1_En_1_Figaj_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figak_HTML.png](img/499043_1_En_1_Figak_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figal_HTML.png](img/499043_1_En_1_Figal_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figam_HTML.png](img/499043_1_En_1_Figam_HTML.png)
![../images/499043_1_En_1_Chapter/499043_1_En_1_Figan_HTML.png](img/499043_1_En_1_Figan_HTML.png)

## 练习 1–20

在以下练习中，我们从*N*组*p*个解释变量和一个目标变量数据`$$(x_{1,1},\ldots ,x_{1,p},y_1),\ldots ,(x_{N,1},\ldots ,x_{N,p},y_N)$$`中估计截距`$$\beta _0$$`和系数`$$\beta =(\beta _1,\ldots ,\beta _p)$$`。我们从每个`$$x_{i,j}$$`中减去`$$\bar{x}_j=\frac{1}{N}\sum _{i=1}^Nx_{i,j}\,(j=1,\ldots ,p)$$`，从每个`$$y_i$$`中减去`$$\bar{y}=\frac{1}{N}\sum _{i=1}^Ny_i$$`，使得每个变量的均值为 0，然后估计`$$\beta $$`（估计值记为`$$\hat{\beta }$$`）。最后，我们令`$$\hat{\beta }_0=\bar{y}-\sum _{j=1}^p \bar{x}_j\hat{\beta }_j$$`。再次，我们令`$$X=(x_{i,j})_{1\le i\le N,\, 1\le j\le p}\in {\mathbb R}^{N\times p}$$`和`$$y=(y_i)_{1\le i\le N}\in {\mathbb R}^N$$`。



1.  证明以下两个等式成立。
    $$
    \begin{aligned}
    \left[ \begin{array}{c}
    \displaystyle \frac{\partial }{\partial \beta _1}\sum _{i=1}^N(y_i-\sum _{k=1}^p \beta _kx_{i,k})²\\
    \vdots \\
    \displaystyle \frac{\partial }{\partial \beta _p}\sum _{i=1}^N(y_i-\sum _{k=1}^p \beta _kx_{i,k})²\\
    \end{array}\right]
    &=-2\left[ \begin{array}{c@{\quad }c@{\quad }c}
    x_{1,1}&{}\cdots &{}x_{N,1}\\
    \ \vdots &{}\ddots &{}\vdots \\
    x_{1,p}&{}\cdots &{}x_{N,p}
    \end{array}\right]
    \left[ \begin{array}{c}
    \displaystyle y_1-\sum _{k=1}^p \beta _kx_{1,k}\\
    \vdots \\
    \displaystyle y_N-\sum _{k=1}^p \beta _kx_{N,k}
    \end{array}\right]
    \nonumber \\
    &=-2X^T(y-X\beta ) \qquad \qquad \quad \text {(参见\,(1.1))}.
    \end{aligned}
    $$
    此外，当 $X^TX$ 可逆时，证明使 $\Vert y-X\beta \Vert _2²:=\sum _{i=1}^N(y_i-\sum _{k=1}^p\beta _1x_{i,k})²$ 最小化的 $\beta$ 的值为 $\hat{\beta }=(X^TX)^{-1}X^Ty$。这里，对于 $z=[z_1,\ldots ,z_N]^T\in {\mathbb R}^N$，我们定义 $\Vert z\Vert _2:=\sqrt{z_1²+\cdots +z_N²}$。然后，用 Python 编写一个名为 `linear` 的函数。该函数接受一个矩阵 $X\in {\mathbb R}^{N\times p}$ 和一个向量 $y\in {\mathbb R}^N$ 作为输入，然后计算估计的截距 $\hat{\beta }_0\in {\mathbb R}$ 和估计的斜率 $\hat{\beta }\in {\mathbb R}^{p}$ 作为输出。请完成下面的空格 (1) 和 (2)。这里，函数 `centralize` 用于对 `X` 和 `y` 进行均值中心化处理。在下面的第 3 和第 4 行中，`X` 和 `y` 已经被中心化。
    ![](img/499043_1_En_1_Figao_HTML.png)

2.  对于一个凸（向下）函数 $f: {\mathbb R}\rightarrow {\mathbb R}$，对于 $x_0\in {\mathbb R}$，我们有
    $$
    f(x)\ge f(x_0)+z(x-x_0)\quad (x\in {\mathbb R}) \text {(参见\,(1.18))}.
    $$
    $z\in {\mathbb R}$（次导数）的集合记为 $\partial f({x_0})$。证明以下函数 $f$ 是凸的。此外，在 $x_0=0$ 处，求 $\partial f({x_0})$。

    1.  (a)
        $f(x)=x$

    2.  (b)
        $f(x)=|x|$

    *提示* 对于任意 $0<\alpha <1$ 和 $x,y\in {\mathbb R}$，如果 $f(\alpha x+(1-\alpha )y)\le \alpha f(x)+(1-\alpha )f(y)$ 成立，则我们说 $f$ 是凸的。对于 (b)，证明 $|x|\ge zx\ (x\in {\mathbb R}) \ \Longleftrightarrow \ -1\le z\le 1$。

    1.  (a)
        如果函数 $g(x)$ 和 $h(x)$ 是凸的，证明对于任意 $\beta ,\gamma \ge 0$，函数 $\beta g(x)+\gamma h(x)$ 是凸的。

    2.  (b)
        证明函数 $f(x)= \left\{ \begin{array}{ll} 1,&{}\ x\not =0\\ 0,&{}\ x=0 \end{array} \right.$ 不是凸的。

    3.  (c)
        判断以下关于 $\beta \in {\mathbb R}^p$ 的函数是否是凸的。此外，提供证明。

        1.  (i)
            $\displaystyle \frac{1}{2N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert _0$

        2.  (ii)
            $\displaystyle \frac{1}{2N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert _1$

        3.  (iii)
            $\displaystyle \frac{1}{N}\Vert y-X\beta \Vert ²+\lambda \Vert \beta \Vert ²_2$

        这里，$\Vert \cdot \Vert _0$ 表示非零元素的数量，$\Vert \cdot \Vert _1$ 表示所有元素的绝对值之和，$\Vert \cdot \Vert _2$ 表示每个元素平方和的平方根。此外，令 $\lambda \ge 0$。

3.  对于一个凸函数 $f: {\mathbb R}\rightarrow {\mathbb R}$，假设它在 $x=x_0$ 处可微。回答以下问题。

    1.  (a)
        证明 $f(x)\ge f(x_0)+f'(x_0)(x-x_0)$。

        *提示* 从 $f(\alpha x+(1-\alpha )x_0)\le \alpha f(x)+(1-\alpha )f(x_0)$ 出发，推导以下公式并取极限。
        $$
        f(x)\ge f(x_0)+\frac{f(x_0+\alpha (x-x_0))-f(x)}{\alpha (x-x_0)}(x-x_0).
        $$

    2.  (b)
        证明集合 $\partial f({x_0})$ 仅包含 $f$ 在 $x=x_0$ 处的导数作为其元素。

        *提示* 在上一部分中，你可以进行类似于以下的计算：
        $$
        \begin{aligned}
        &f(x)\ge f(x_0)+z(x-x_0) \quad (x\in {\mathbb R}) \\
        &\Longrightarrow \ \left\{ \begin{array}{ll}
        \displaystyle \frac{f(x)-f(x_0)}{x-x_0}\ge z,&{}\ x>x_0\\
        \displaystyle \frac{f(x)-f(x_0)}{x-x_0}\le z,&{}\ x<x_0
        \end{array} \right. \\
        &\Longrightarrow \lim _{x\rightarrow x_0-0}\frac{f(x)-f(x_0)}{x-x_0}\le z\le \lim _{x\rightarrow x_0+0}\frac{f(x)-f(x_0)}{x-x_0}
        \end{aligned}
        $$
        然而，这种情况仍然留下两种可能性：要么是 $\{f'(x_0)\}$，要么是空集。

4.  求以下函数的局部最小值。此外，使用 Python 绘制范围 $-2\le x\le 2$ 的图形。

    1.  (a)



![$$f(x)=x²-3x+|x|$$](img/499043_1_En_1_Chapter_TeX_IEq350.png)

2.  (b)

    ![$$f(x)=x²+x+2|x|$$](img/499043_1_En_1_Chapter_TeX_IEq351.png)

*提示*   将其分为 3 种情况：![$$x<0$$](img/499043_1_En_1_Chapter_TeX_IEq352.png)、![$$x=0$$](img/499043_1_En_1_Chapter_TeX_IEq353.png)、![$$x>0$$](img/499043_1_En_1_Chapter_TeX_IEq354.png)。

1.  6. 对于![$$x\in {\mathbb R}^{N\times p}$$](img/499043_1_En_1_Chapter_TeX_IEq355.png)的(*i*, *j*)项和![$$y\in {\mathbb R}^N$$](img/499043_1_En_1_Chapter_TeX_IEq356.png)的第*i*个元素，分别记为![$$x_{i,j}$$](img/499043_1_En_1_Chapter_TeX_IEq357.png)和![$$y_i$$](img/499043_1_En_1_Chapter_TeX_IEq358.png)。令![$$\lambda \ge 0$$](img/499043_1_En_1_Chapter_TeX_IEq359.png)；我们希望找到使以下式子最小化的![$$\beta _1,\ldots ,\beta _p$$](img/499043_1_En_1_Chapter_TeX_IEq360.png)：
    ![$$L:=\frac{1}{2N}\sum _{i=1}^N(y_i-\sum _{j=1}^p\beta _jx_{i,j})²+\lambda \sum _{j=1}^p |\beta _j|.$$](img/499043_1_En_1_Chapter_TeX_Equ56.png)
    此处，我们假设
    ![$$\begin{aligned} \frac{1}{N}\sum _{i=1}^Nx_{i,j}x_{i,k}= \left\{ \begin{array}{ll} 1,&{}\ j=k\\ 0,&{}\ j\not =k \end{array}\right. \end{aligned}$$](img/499043_1_En_1_Chapter_TeX_Equ17.png)
    (1.16) 并令![$$s_j=\frac{1}{N}\sum _{i=1}^N x_{i,j}y_i$$](img/499043_1_En_1_Chapter_TeX_IEq361.png)。对于![$$\lambda >0$$](img/499043_1_En_1_Chapter_TeX_IEq362.png)，固定![$$\beta _k$$](img/499043_1_En_1_Chapter_TeX_IEq363.png) (![$$k\not =j$$](img/499043_1_En_1_Chapter_TeX_IEq364.png))不变，求*L*关于![$$\beta _j$$](img/499043_1_En_1_Chapter_TeX_IEq365.png)的次导数。此外，求使最小值达到的![$$\beta _j$$](img/499043_1_En_1_Chapter_TeX_IEq366.png)的值。

    *提示*   考虑以下每种情况：![$$\beta _j>0,\, \beta _j=0,\, \beta _j<0$$](img/499043_1_En_1_Chapter_TeX_IEq367.png)。例如，当![$$\beta _j=0$$](img/499043_1_En_1_Chapter_TeX_IEq368.png)时，我们有![$$-\beta _j+s_j-\lambda [-1,1]\ni 0$$](images/499043_1_En_1_Chapter/499043_1_En_1_Chapter_TeX_IEq369.png)，但这等价于![$$-\lambda \le s_j\le \lambda $$](img/499043_1_En_1_Chapter_TeX_IEq370.png)。

2.  7.

    1.  (a) 令![$$\lambda \ge 0$$](img/499043_1_En_1_Chapter_TeX_IEq371.png)；定义函数![$$S_{\lambda }(x)$$](img/499043_1_En_1_Chapter_TeX_IEq372.png)如下：
        ![$$S_{\lambda }(x):= \left\{ \begin{array}{ll} x-\lambda ,&{}\ x>\lambda \\ 0,&{}\ |x|\le \lambda \\ x+\lambda ,&{}\ x<-\lambda .\\ \end{array} \right. $$](img/499043_1_En_1_Chapter_TeX_Equ57.png)
        对于此函数![$$S_{\lambda }(x)$$](img/499043_1_En_1_Chapter_TeX_IEq373.png)，利用函数![$$(x)_+=\max \{x,0\}$$](img/499043_1_En_1_Chapter_TeX_IEq374.png)和
        ![$$\mathrm{sign}(x)=\left\{ \begin{array}{ll} -1,&{}\ x<0\\ 0,&{}\ x=0\\ 1,&{}\ x>0, \end{array} \right. $$](img/499043_1_En_1_Chapter_TeX_Equ58.png)
        证明它可以重新表示为![$$S_\lambda (x)=\mathrm{sign}(x)(|x|-\lambda )_+$$](img/499043_1_En_1_Chapter_TeX_IEq375.png)。

    2.  (b) 用 Python 编写一个执行(a)的程序。将其命名为`soft.th`。然后，执行以下代码以查看其是否正常工作。
        ![../images/499043_1_En_1_Chapter/499043_1_En_1_Figap_HTML.png](img/499043_1_En_1_Figap_HTML.png)

        *提示*   在 R 语言中，如果我们通过分情况或使用 max 来定义一个函数，它将不会为我们绘制图形。请改用 sign、abs 和 pmax。

3.  8. 对于练习 6 的假设(1.16)不满足的情况，如果我们固定![$$\beta _k\,(k\not =j)$$](img/499043_1_En_1_Chapter_TeX_IEq376.png)然后更新
    ![../images/499043_1_En_1_Chapter/499043_1_En_1_Equ65_HTML.png](img/499043_1_En_1_Equ65_HTML.png)
    对于![$$j=1,\ldots ,p$$](img/499043_1_En_1_Chapter_TeX_IEq377.png)依次进行，通过重复该过程，我们可以求解![$$\beta _1,\ldots ,\beta _p$$](img/499043_1_En_1_Chapter_TeX_IEq378.png)。此外，为了计算截距，首先对数据进行中心化；然后，可以通过令
    ![$$\beta _0:=\bar{y}-\sum _{j=1}^p\beta _j\bar{x}_j.$$](img/499043_1_En_1_Chapter_TeX_Equ59.png)
    来计算截距。此处，我们记![$$\displaystyle \bar{x}_j=\frac{1}{N}\sum ^n_{i=1}x_{i,j}$$](img/499043_1_En_1_Chapter_TeX_IEq379.png)和![$$\displaystyle \bar{y}_j=\frac{1}{N}\sum ^n_{i=1}y_{i}$$](img/499043_1_En_1_Chapter_TeX_IEq380.png)。完成以下空白处并执行程序。此外，通过令![$$\lambda =10,50,100$$](img/499043_1_En_1_Chapter_TeX_IEq381.png)，检查曾经为 0 的系数如何相应变化。
    要执行以下代码，请访问网站 https://web.stanford.edu/~hastie/StatLearnSparsity/data.html 并下载美国犯罪数据。^(⁴) 然后，将其存储在名为`crime.txt`的文件中。^(⁵)
    ![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaq_HTML.png](img/499043_1_En_1_Figaq_HTML.png)

4.  9. 以下代码对美国犯罪数据执行稀疏回归分析。
    ![../images/499043_1_En_1_Chapter/499043_1_En_1_Figar_HTML.png](img/499043_1_En_1_Figar_HTML.png)
    按照上述步骤，通过将第 14 列设为目标变量，其他 13 列设为解释变量，进行类似于波士顿数据集^(⁶)的分析，并以相同方式绘制图形。

| 列 | 变量 | 变量定义 |
| --- | --- | --- |
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺地块的比例 |
| 3 | INDUS | 每个城镇非零售商业用地的比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每个住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单元的比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 放射状高速公路的可达性指数 |
| 10 | TAX | 每$10,000 的全额财产税率 |
| 11 | PTRATIO | 城镇的师生比 |
| 12 | BLACK | 城镇的黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以$1,000 为单位） |



1.  10.坐标下降法从一个较大的`λ`开始，使得所有系数初始为 0，然后逐渐减小`λ`的大小。此外，在每次迭代中，考虑使用上一个`λ`估计的系数作为下一个`λ`迭代的初始值（热启动）。我们考虑以下程序并将其应用于美国犯罪数据。填空。![../images/499043_1_En_1_Chapter/499043_1_En_1_Figas_HTML.png](img/499043_1_En_1_Figas_HTML.png)接下来，设置`λ`足够大，使得所有初始系数为 0，我们执行坐标下降。对于每个`j`，证明当`∑_{i=1}^N x_{i,j}² = 1`和`∑_{i=1}^N x_{i,j} y_i`对于所有`j=1,...,p`都不同时，使得每个变量系数为 0 的最小`λ`由`λ = max_{1≤j≤p} |(1/N) ∑_{i=1}^N x_{i,j} y_i|`给出。

2.  11.将`X^T X`的特征值记为`γ_1,...,γ_p`。利用它们，推导`X^T X`的逆不存在的条件。此外，证明`X^T X + Nλ I`的特征值由`γ_1 + Nλ,...,γ_p + Nλ`给出。而且，当`λ > 0`时，证明`X^T X + Nλ I`总是有逆。这里，我们可以使用一个事实（无需证明）：半正定矩阵的特征值都是非负的。

3.  12.令`λ ≥ 0`。找到使以下表达式最小化的`β`：
    ```
    (1/(2N)) ||y - Xβ||_2² + (λ/2) ||β||_2² := (1/(2N)) ∑_{i=1}^N (y_i - β_1 x_{i,1} - ... - β_p x_{i,p})² + (λ/2) ∑_{j=1}^p β_j² (cf. (1.6))
    ```
    （岭回归）。

4.  13.在练习 1 的线性函数中添加额外参数`λ ≥ 0`，编写一个 R 程序`ridge`来执行练习 12 的过程。执行该程序，并检查你的结果是否与以下示例匹配。![../images/499043_1_En_1_Chapter/499043_1_En_1_Figat_HTML.png](img/499043_1_En_1_Figat_HTML.png)![../images/499043_1_En_1_Chapter/499043_1_En_1_Figau_HTML.png](img/499043_1_En_1_Figau_HTML.png)![../images/499043_1_En_1_Chapter/499043_1_En_1_Figav_HTML.png](img/499043_1_En_1_Figav_HTML.png)![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaw_HTML.png](img/499043_1_En_1_Figaw_HTML.png)![../images/499043_1_En_1_Chapter/499043_1_En_1_Figax_HTML.png](img/499043_1_En_1_Figax_HTML.png)![../images/499043_1_En_1_Chapter/499043_1_En_1_Figay_HTML.png](img/499043_1_En_1_Figay_HTML.png)

5.  14.下面的代码按以下顺序对美国犯罪数据进行分析：在改变`λ`值的同时，它使用函数`ridge`求解系数，并绘制每个系数如何变化的图。在程序中，将`lambda_seq`更改为`log(lambda_seq)`，并将水平轴标签从`lambda`更改为`log(lambda)`。然后，绘制图形。![../images/499043_1_En_1_Chapter/499043_1_En_1_Figaz_HTML.png](img/499043_1_En_1_Figaz_HTML.png)

6.  15.对于给定的`x_{i,1}, x_{i,2}, y_i ∈ ℝ (i=1,...,N)`，使`S := ∑_{i=1}^N (y_i - β_1 x_{i,1} - β_2 x_{i,2})²`最小化的`β_1, β_2`记为`β̂_1, β̂_2`，并且`β̂_1 x_{i,1} + β̂_2 x_{i,2}`记为`ŷ_i`，`(i=1,...,N)`。

    1.  (a) 证明以下两个等式成立。
        1.  i. `∑_{i=1}^N x_{i,1} (y_i - ŷ_i) = ∑_{i=1}^N x_{i,2} (y_i - ŷ_i) = 0`
        2.  ii. 对于任意`β_1, β_2`，`y_i - β_1 x_{i,1} - β_2 x_{i,2} = y_i - ŷ_i - (β_1 - β̂_1) x_{i,1} - (β_2 - β̂_2) x_{i,2}`。
            此外，对于任意`β_1, β_2`，证明量`∑_{i=1}^N (y_i - β_1 x_{i,1} - β_2 x_{i,2})²`可以重写为：
            ```
            (β_1 - β̂_1)² ∑_{i=1}^N x_{i,1}² + 2(β_1 - β̂_1)(β_2 - β̂_2) ∑_{i=1}^N x_{i,1} x_{i,2} + (β_2 - β̂_2)² ∑_{i=1}^N x_{i,2}² + ∑_{i=1}^N (y_i - ŷ_i)² (cf. (1.13))
            ```

    2.  (b)



假设 ![$$\sum _{i=1}^Nx_{i,1}²=\sum _{i=1}^Nx_{i,2}²=1, \ \sum _{i=1}^Nx_{i,1}x_{i,2}=0$$](img/499043_1_En_1_Chapter_TeX_IEq414.png)。在通常的最小二乘法中，我们选择 ![$$\beta _1=\hat{\beta }_1$$](img/499043_1_En_1_Chapter_TeX_IEq415.png)，![$$\beta _2=\hat{\beta }_2$$](img/499043_1_En_1_Chapter_TeX_IEq416.png)。然而，当存在一个约束要求 ![$$|\beta _1|+|\beta _2|$$](img/499043_1_En_1_Chapter_TeX_IEq417.png) 小于或等于某个值时，我们必须将问题视为从一个以 ![$$(\hat{\beta }_1,\hat{\beta }_2)$$](img/499043_1_En_1_Chapter_TeX_IEq419.png) 为中心、半径尽可能小的圆中选择一个点 ![$$(\beta _1,\beta _2)$$](img/499043_1_En_1_Chapter_TeX_IEq418.png)，该点必须位于约束正方形内。固定顶点为 ![$$(1,0),(0,1),(-1,0),(0,-1)$$](img/499043_1_En_1_Chapter_TeX_IEq420.png) 的正方形，并固定一个位于正方形外的点 ![$$(\hat{\beta }_1,\hat{\beta }_2)$$](img/499043_1_En_1_Chapter_TeX_IEq421.png)。然后，考虑以 ![$$(\hat{\beta }_1,\hat{\beta }_2)$$](img/499043_1_En_1_Chapter_TeX_IEq422.png) 为中心的圆。我们扩大这个圆（增加其半径），直到它接触到正方形。现在，画出 ![$$(\hat{\beta }_1,\hat{\beta }_2)$$](img/499043_1_En_1_Chapter_TeX_IEq423.png) 的范围，使得当圆接触到正方形时，接触点的其中一个坐标为 0。

3. (c)

在 (b) 中，如果将正方形替换为半径为 1 的圆（圆与圆相切），会发生什么？

7. 16. 一个矩阵 *X* 由 *p* 个解释变量组成，每个变量有 *N* 个样本。如果它有两列在所有 *N* 个样本中都相等，令 ![$$\lambda &gt;0$$](img/499043_1_En_1_Chapter_TeX_IEq424.png)，执行岭回归，并证明这两个向量的估计系数将相等。*提示* 注意 ![$$L=\frac{1}{N}\sum _{i=1}^N(y_i-\beta _0-\sum _{j=1}^px_{i,j}\beta _j)²+\lambda \sum _{j=1}^p\beta _j².$$](img/499043_1_En_1_Chapter_TeX_Equ63.png) 对其关于 ![$$\beta _k,\beta _l$$](img/499043_1_En_1_Chapter_TeX_IEq425.png) 求偏导，得到 ![$$\displaystyle -\frac{1}{N}\sum _{i=1}^Nx_{i,k}(y_i-\beta _0-\sum _{j=1}^px_{i,j}\beta _j)+\lambda \beta _k$$](img/499043_1_En_1_Chapter_TeX_IEq426.png) 和 ![$$\displaystyle -\frac{1}{N}\sum _{i=1}^Nx_{i,l}(y_i-\beta _0-\sum _{j=1}^px_{i,j}\beta _j)+\lambda \beta _l$$](img/499043_1_En_1_Chapter_TeX_IEq427.png)。两者都必须为 0。将 ![$$x_{i,k}=x_{i,l}$$](img/499043_1_En_1_Chapter_TeX_IEq428.png) 代入每个式子。

8. 17. 我们对 *Y* 是目标变量且变量 ![$$X_1,X_2,X_3$$](img/499043_1_En_1_Chapter_TeX_IEq429.png) 和 ![$$X_4,X_5,X_6$$](img/499043_1_En_1_Chapter_TeX_IEq430.png) 高度相关的情况执行 Lasso 线性回归分析。我们生成 ![$$N=500$$](img/499043_1_En_1_Chapter_TeX_IEq431.png) 组数据，其分布遵循以下关系，然后对 ![$$X\in {\mathbb R}^{N\times p},\, y\in {\mathbb R}^N$$](img/499043_1_En_1_Chapter_TeX_IEq432.png) 应用 Lasso 线性回归分析。![$$\begin{aligned}&amp;z_1,z_2,\epsilon ,\epsilon _1,\ldots ,\epsilon _6 \sim N(0,1)\\&amp;\left\{ \begin{array}{l} x_j:=z_1+\epsilon _j/5,\ j=1,2,3\\ x_j:=z_2+\epsilon _j/5,\ j=4,5,6\\ \end{array} \right. \\&amp;y:=3z_1-1.5z_2+2\epsilon . \end{aligned}$$](img/499043_1_En_1_Chapter_TeX_Equ64.png) 填写下面的空白 (1), (2)。绘制一张图，显示每个系数如何随 ![$$\lambda $$](img/499043_1_En_1_Chapter_TeX_IEq433.png) 变化。![../images/499043_1_En_1_Chapter/499043_1_En_1_Figba_HTML.png](img/499043_1_En_1_Figba_HTML.png)

9. 18. 我们不使用通常的 Lasso 或岭回归，而是寻找使下式最小化的 ![$$\beta _0, \beta $$](img/499043_1_En_1_Chapter_TeX_IEq434.png) 值：![$$\begin{aligned} \frac{1}{2N}\Vert y-\beta _0-X\beta \Vert _2²+\lambda \left\{ \frac{1-\alpha }{2}\Vert \beta \Vert _2²+\alpha \Vert \beta \Vert _1\right\} \qquad {\text {(cf.\,(1.14))}} \end{aligned}$$](img/499043_1_En_1_Chapter_TeX_Equ18.png) (1.17)（我们最初对 *X*, *y* 数据进行均值中心化，令 ![$$\beta _0=0$$](img/499043_1_En_1_Chapter_TeX_IEq435.png)，并在之后恢复其值）。使 (1.14) 最小化的 ![$$\beta _j$$](img/499043_1_En_1_Chapter_TeX_IEq436.png) 在 Lasso 情况下（![$$\alpha =1$$](img/499043_1_En_1_Chapter_TeX_IEq438.png)）由 ![$$\displaystyle \hat{\beta }_j=\frac{S_{\lambda }(\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j})}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²}$$](img/499043_1_En_1_Chapter_TeX_IEq437.png) 给出，在岭回归情况下（![$$\alpha =0$$](img/499043_1_En_1_Chapter_TeX_IEq440.png)）由 ![$$\displaystyle \hat{\beta }_j=\frac{\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j}}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda }$$](img/499043_1_En_1_Chapter_TeX_IEq439.png) 给出，或者在一般情况下由下式给出：![$$\begin{aligned} \hat{\beta }_j=\frac{S_{\lambda \alpha }(\frac{1}{N}\sum _{i=1}^Nr_{i,j}x_{i,j})}{\frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )} \qquad \text {(cf.\,(1.15))} \end{aligned}$$](img/499043_1_En_1_Chapter_TeX_Equ19.png) (1.18)（弹性网络情况）。通过求 (1.17) 关于 ![$$\beta _j$$](img/499043_1_En_1_Chapter_TeX_IEq441.png) 的次导数，并依次证明下面的三个等式，来证明 (1.18) 成立。这里，![$$x_j$$](img/499043_1_En_1_Chapter_TeX_IEq442.png) 表示 *X* 的第 *j* 列。

1. i.

![$$0\in \displaystyle -\frac{1}{N}X^T(y-X\beta )+\lambda (1-\alpha )\beta _j +\lambda \alpha \left\{ \begin{array}{ll} 1,&amp;{}\ \beta _j&gt;0\\ {[-1,1]},&amp;{}\ \beta _j=0\\ -1,&amp;{}\ \beta _j&lt;0 \end{array} \right. $$](images/499043_1_En_1_Chapter/499043_1_En_1_Chapter_TeX_IEq443.png)

2. ii.

![$$\displaystyle 0\in -\frac{1}{N}\sum _{i=1}^Nx_{i,j}r_{i,j}+\left\{ \frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )\right\} \beta _j +\lambda \alpha \left\{ \begin{array}{ll} 1,&amp;{}\ \beta _j&gt;0\\ {[-1,1]},&amp;{}\ \beta _j=0\\ -1,&amp;{}\ \beta _j&lt;0 \end{array} \right. $$](images/499043_1_En_1_Chapter/499043_1_En_1_Chapter_TeX_IEq444.png)

3. iii.

![$$\displaystyle \left\{ \frac{1}{N}\sum _{i=1}^Nx_{i,j}²+\lambda (1-\alpha )\right\} \beta =\mathcal{S}_{\lambda \alpha }\left( \frac{1}{N}\sum _{i=1}^Nx_{i,j}r_{i,j}\right) $$](img/499043_1_En_1_Chapter_TeX_IEq445.png)

此外，修改练习 8 中的函数 `linear.lasso`，使其默认参数为 `alpha = 1`，并通过将公式更改为 (1.18) 来对其进行泛化。此外，通过除以 ![$$\sqrt{\sum _{i=1}^N(y_i-\bar{y})²/N}$$](img/499043_1_En_1_Chapter_TeX_IEq447.png) 来校正 ![$$1-\alpha $$](img/499043_1_En_1_Chapter_TeX_IEq446.png) 的值（`glmnet` 中存在此归一化）。

10. 19.



# 2. 广义线性回归

Joe Suzuki^(1  )(1)日本大阪府丰中市大阪大学工学研究生院 Joe Suzuki 邮箱：j-suzuki@sigmath.es.osaka-u.ac.jp

本章，我们讨论所谓的广义线性回归，它包括逻辑回归（二元和多元情形）、泊松回归和 Cox 回归。我们可以将这些问题表述为最大化似然函数，并通过应用牛顿法来求解：对需要估计的参数求对数似然函数的导数，然后解出使导数值为零的方程。

一般来说，最大似然法的解可能没有有限值，即使应用牛顿法也可能不收敛。但是，如果我们通过 Lasso 对对数似然函数进行正则化，`λ`的值越大，收敛的可能性就越大，并且我们可以选择相关变量。

## 2.1 线性回归中 Lasso 的推广

在第 1 章中，通过中心化`X ∈ ℝ^{N×p}`和`y ∈ ℝ^N`并消除截距`β_0 ∈ ℝ`，对于给定的`λ ≥ 0`，我们得到使下式最小化的`β`值：
$$
\frac{1}{2N}\Vert y-X\beta \Vert²+\lambda \Vert \beta \Vert_1
$$
在本节中，令`W ∈ ℝ^{N×N}`为非负定矩阵，我们得到扩展线性回归的 Lasso 解。
$$
L_0:=\frac{1}{2N}(y-\beta_0-X\beta)^TW(y-\beta_0-X\beta)\ .
$$
为此，我们中心化`X`和`y`的每一列并消除`β_0`。特别地，如果我们中心化
$$
\begin{aligned}
&\left\{ \begin{array}{ll} \displaystyle \bar{X}_{k}:=\frac{\sum _{i=1}^N \sum _{j=1}^N w_{i,j}x_{j,k}}{\sum _{i=1}^N \sum _{j=1}^N w_{i,j}},&{}\ k=1,\ldots ,p\\ \displaystyle \bar{y}:=\frac{\sum _{i=1}^N \sum _{j=1}^N w_{i,j}y_{j}}{\sum _{i=1}^N \sum _{j=1}^N w_{i,j}}\\ \end{array} \right. \\
&\left\{ \begin{array}{ll} \displaystyle x_{i,k} \leftarrow x_{i,k}-\bar{X}_k,&{}\ i=1,\ldots ,N,\ k=1,\ldots ,p \\ \displaystyle y_i \leftarrow y_i-\bar{y},&{}\ i=1,\ldots ,N \end{array} \right.
\end{aligned}
$$
对于`i = 1, ..., N`，考虑权重`W = (w_{i,j})`，我们有`∑_{i=1}^N ∑_{j=1}^N w_{i,j}y_j = 0`和`∑_{i=1}^N ∑_{j=1}^N w_{i,j}x_{i,k} = 0`，这意味着通过将所有行相加得到的方程的解
$$
\begin{aligned}
\hat{\beta}_0=\bar{y}-\sum_{k=1}^p\bar{X}_k\hat{\beta}_k
\end{aligned}
$$
(2.1)
$$
\begin{aligned}
\frac{\partial L_0}{\partial \beta_0}&=-\frac{1}{N}W(y-\beta_0-X\beta)\\
&=-\frac{1}{N} \left[ \begin{array}{c} \sum _{j=1}^N w_{1,j}y_j-\beta_0\sum _{j=1}^N w_{1,j}-\sum _{j=1}^N w_{1,j}\sum _{k=1}^p x_{j,k}\beta_k\\ \vdots \\ \sum _{j=1}^N w_{N,j}y_j-\beta_0\sum _{j=1}^N w_{N,j}-\sum _{j=1}^N w_{N,j}\sum _{k=1}^p x_{j,k}\beta_k\\ \end{array}\right] =\left[ \begin{array}{c} 0\\ \vdots \\ 0 \end{array}\right] \ .
\end{aligned}
$$
为零。一旦我们得到中心化，我们最小化
$$
L(\beta):=\frac{1}{2N}(y-X\beta)^TW(y-X\beta)+\lambda \Vert \beta \Vert_1\ .
$$
如果我们执行 Cholesky 分解`W = M^T M`并定义`V := MX`，`u := My`，我们可以写成
$$
L(\beta)=\frac{1}{2N}\Vert u-V\beta \Vert²_2+\lambda \Vert \beta \Vert_1\ .
$$
从得到的`\hat{\beta}`和(2.1)，我们得到`\hat{\beta}_0`。

我们展示一个实现该过程的 Python 示例程序如下。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figa_HTML.png](img/499043_1_En_2_Figa_HTML.png)

输入到函数`W.linear.lasso`的矩阵`X`有`p`列，对应于变量的数量。函数的输出不是列表，而是一个长度为`p+1`的向量，按顺序包含截距和斜率。

Cholesky 分解对于大小为`N`的矩阵需要`O(N³)`的执行时间，当`N`太大时会发生错误。然而，在本章讨论的问题中，矩阵`W`是对角矩阵，其对角元素为正。在这些情况下，我们可以用`L = diag(sqrt(W))`替换`L = chol(W)`。此外，因为我们考虑的是稀疏情况，我们可以假设`N`与`p`相比不是很大。

## 2.2 二元值的逻辑回归



设 *Y* 为一个取值于 `{0,1}` 的随机变量。我们假设对于每个 `x ∈ ℝ^p`（行向量），存在 `β₀ ∈ ℝ` 和 `β = [β₁, ..., βₚ] ∈ ℝ^p`，使得概率 `P(Y=1 | x)` 满足

```
log(P(Y=1 | x) / P(Y=0 | x)) = β₀ + xβ
```

(2.2)（逻辑回归）。那么，我们可以将 (2.2) 写为

```
P(Y=1 | x) = exp(β₀ + xβ) / (1 + exp(β₀ + xβ))
```

(2.3)

**示例 11**

设 `p = 1` 且 `β₀ = 0`。我们展示由 (2.3) 右侧给出的分布形状，其中 `β ∈ ℝ` 取不同值。`β > 0` 的值越大，`P(Y=1 | x)` 在 `x = 0` 处从几乎为零增长到几乎为一的过程就越突然。我们在图 2.1 中展示了这些曲线。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figb_HTML.png](img/499043_1_En_2_Figb_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figc_HTML.png](img/499043_1_En_2_Figc_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fig1_HTML.png](img/499043_1_En_2_Fig1_HTML.png)

**图 2.1**

示例 11 的执行。设定 `β₀ = 0`，我们绘制当 `β > 0` 变化时 (2.3) 的曲线。



另一方面，如果我们改变变量 `Y`，令 `Y -> 2Y-1`，使得 `Y` 的取值为 `{-1,1}`，那么分布可以表示为
$$
\begin{aligned} P(Y=y \mid x)=\frac{1}{1+\exp \{-y(\beta _0+x\beta )\}}\ . \end{aligned}
$$
(2.4)

特别地，如果 (2.2) 中 `x \in \mathbb{R}^p` 和 `Y \in \{-1,1\}` 的实现值为 `(x_{i},y_i)`，`i=1,\ldots ,N`，那么似然函数为 `\prod _{i=1}^N\frac{1}{1+e^{-y_i(\beta _{0}+x_{i}\beta )}}`，这是 `P(Y=1 \mid x_i)=\frac{e^{\beta _{0}+x_{i}\beta }}{1+e^{\beta _{0}+x_{i}\beta }}= \frac{1}{1+e^{-(\beta _{0}+x_{i}\beta )}}` 和 `P(Y=-1\mid x_i)=\frac{1}{1+e^{\beta _{0}+x_{i}\beta }}` 对于 `i=1,\ldots ,N` 的乘积。

为简便起见，下文我们将最大化似然函数等同于最小化负对数似然函数 `L`。
$$
\begin{aligned} L:=\frac{1}{N}\sum _{i=1}^N \log (1+\exp \{-y_i(\beta _0+x_i\beta )\})\ . \end{aligned}
$$
(2.5)

令 `v_i:=\exp \{-y_i(\beta _0+x_i\beta )\}`，其中 `i=1,\ldots ,N`，并令
$$
u;=\left[ \begin{array}{c} \displaystyle \frac{y_1v_1}{1+v_1}\\[1mm] \vdots \\[0mm] \displaystyle \frac{y_Nv_N}{1+v_N}\\ \end{array} \right] \ .
$$

那么，向量 `\nabla L\in \mathbb{R}^{p+1}` 的第 `j` 个元素为 `\displaystyle \frac{\partial L}{\partial \beta _j}`，`j=0,1,\ldots ,p)`，可以表示为 `\displaystyle \nabla L=-\frac{1}{N}{X}^T u`。事实上，我们观察到 `\displaystyle \frac{\partial L}{\partial \beta _j}=-\frac{1}{N}\sum _{i=1}^Nx_{i,j}y_i\frac{v_i}{1+v_i}, j=0,1,\ldots ,p`。如果我们令
$$
W=\left[ \begin{array}{c@{\quad }c@{\quad }c} \displaystyle \frac{v_1}{(1+v_1)²}&\cdots &0\\[1mm] \vdots &\ddots &\vdots \\[0mm] 0&\cdots &\displaystyle \frac{v_N}{(1+v_N)²}\\ \end{array} \right] \qquad \mathrm{对称矩阵}
$$
那么，矩阵 `\nabla ² L` 的第 (`j`, `k`) 个元素为 `\displaystyle \frac{\partial ² L}{\partial \beta _j\beta _k}`，`j,k=0,1,\ldots ,p`，可以表示为 `\displaystyle \nabla ² L=\frac{1}{N}{X}^TW {X}`。事实上，我们有
$$
\begin{aligned} \displaystyle \frac{\partial ² L}{\partial \beta _j\partial \beta _k}= & {} -\frac{1}{N}\sum _{i=1}^Nx_{i,j}y_i\frac{\partial v_i}{\partial \beta _k}\frac{1}{1+v_i} =-\frac{1}{N}\sum _{i=1}^Nx_{i,j}y_i(-y_ix_{i,k})\frac{v_i}{(1+v_i)²}\\= & {} \frac{1}{N}\sum _{i=1}^Nx_{i,j}x_{i,k}\frac{v_i}{(1+v_i)²}\quad (j,k=0,1,\ldots ,p)\ , \end{aligned}
$$
其中 `y_i²=1`。

接下来，为了获得最大化似然函数的逻辑回归系数，我们给出 `(\beta _0,\beta )` 的初始值，并反复应用牛顿法的更新公式
$$
\begin{aligned} \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] \leftarrow \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] -\{\nabla ² L(\beta _0,\beta )\}^{-1}\nabla L(\beta _0,\beta ) \end{aligned}
$$
(2.6)
以获得解 `\nabla L(\beta _0,\beta )=0`。

如果我们令 `z=X \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] +W^{-1}u`，那么我们有
$$
\begin{aligned}&\left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] - \{\nabla ² L(\beta _0,\beta )\}^{-1}\nabla L(\beta _0,\beta )= \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] +(X^TWX)^{-1}X^Tu \nonumber \\= & {} (X^TWX)^{-1}X^TW(X \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] +W^{-1}u)=(X^TWX)^{-1}X^TWz\ , \end{aligned}
$$
(2.7)
这意味着我们只需要反复执行以下步骤

1.  从 `\beta _0,\beta` 获得 `W`, `z`
2.  从 `W`, `z` 获得 `\beta _0,\beta`。

**示例 12**

我们按照上述步骤执行最大似然解。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figd_HTML.png](img/499043_1_En_2_Figd_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fige_HTML.png](img/499043_1_En_2_Fige_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figf_HTML.png](img/499043_1_En_2_Figf_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figg_HTML.png](img/499043_1_En_2_Figg_HTML.png)

尽管最大似然方法可以估计 `\beta _0,\beta` 的值，但当 `p` 相对于 `N` 较大时，估计值 `\hat{\beta }_0,\hat{\beta }` 的绝对值可能会趋于无穷大。更糟糕的是，`p` 的值越大，该过程发散的可能性就越大。例如，假设 `X` 的秩为 `N` 且 `N<p`。那么，对于任意 `\alpha _1,\ldots ,\alpha _N>0`，都存在 `(\beta _0,\beta )\in \mathbb{R}^{p+1}` 使得 `y_i(\beta _0+x_i\beta )=\alpha _i>0 \ (i=1,\ldots ,N)`。如果我们把 `\beta _0,\beta` 乘以二，似然函数会严格增加。一般来说，`p` 的值越大，这种现象就越常发生。



本节考虑应用 Lasso 来获得一个合理的解，尽管它并未最大化似然函数。其主要思想是，当 *p* 较大时，将几乎为零的系数视为零，以选择相关变量。为此，我们在 (2.5) 中添加一个正则化项：
![$$\begin{aligned} L:=\frac{1}{N}\sum _{i=1}^N \log (1+\exp \{-y_i(\beta _0+x_i\beta )\})+\lambda \Vert \beta \Vert _1 \end{aligned}$$](img/499043_1_En_2_Chapter_TeX_Equ8.png)
(2.8)
并如下扩展牛顿法。我们注意到 (2.7) 是使下式最小化的 ![$$\beta $$](img/499043_1_En_2_Chapter_TeX_IEq67.png)：
![$$\begin{aligned} \frac{1}{2N}(z-X\beta )^TW(z-X\beta )\ . \end{aligned}$$](img/499043_1_En_2_Chapter_TeX_Equ9.png)
(2.9)
事实上，我们观察到
![$$\nabla \left\{ \frac{1}{2}\left( z-X \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] \right) ^TW \left( z-X \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] \right) \right\} =X^TWX \left[ \begin{array}{c} \beta _0\\ \beta \end{array} \right] -X^TWz\ .$$](images/499043_1_En_2_Chapter/499043_1_En_2_Chapter_TeX_Equ38.png)
在对第 2.1 节引入的 *X*、*y* 进行中心化后，我们最小化
![$$\begin{aligned} \frac{1}{2N}\left( z-X \beta \right) ^TW \left( z-X \beta \right) +\lambda \Vert \beta \Vert _1\ , \end{aligned}$$](img/499043_1_En_2_Chapter_TeX_Equ10.png)
(2.10)
其中第 2.1 节中的 *M* 是一个对角矩阵，其对角元素为 ![$$\sqrt{w}_i$$](img/499043_1_En_2_Chapter_TeX_IEq68.png)，![$$i=1,\ldots ,N$$](img/499043_1_En_2_Chapter_TeX_IEq69.png)。换句话说，我们只需重复执行以下步骤：

1.  从 ![$$\beta _0,\beta $$](img/499043_1_En_2_Chapter_TeX_IEq70.png) 得到 *W*、*z*
2.  从 *W*、*z* 得到使 (2.10) 最小化的 ![$$\beta _0,\beta $$](img/499043_1_En_2_Chapter_TeX_IEq71.png)

（代理牛顿法）。使用第 2.1 节中的函数 `W.linear.lasso`，我们只需在示例 12 的程序中更新 ##，如下所示，其中我们假设 *X* 的最左列由 *N* 个 1 组成，且 *X* 包含 ![$$p+1$$](img/499043_1_En_2_Chapter_TeX_IEq72.png) 列。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figh_HTML.png](img/499043_1_En_2_Figh_HTML.png)

### 示例 13

生成数据，我们检验函数 `logistic_lasso` 的行为。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figi_HTML.png](img/499043_1_En_2_Figi_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figj_HTML.png](img/499043_1_En_2_Figj_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figk_HTML.png](img/499043_1_En_2_Figk_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figl_HTML.png](img/499043_1_En_2_Figl_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figm_HTML.png](img/499043_1_En_2_Figm_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fign_HTML.png](img/499043_1_En_2_Fign_HTML.png)

### 示例 14

通过逻辑回归估计参数后，我们对遵循相同分布的每个新数据点进行分类。我们根据估计的 ![$$\beta $$](img/499043_1_En_2_Chapter_TeX_IEq73.png) 评估指数项，无论该指数项是否为正 (2.2)。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figo_HTML.png](img/499043_1_En_2_Figo_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figp_HTML.png](img/499043_1_En_2_Figp_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figq_HTML.png](img/499043_1_En_2_Figq_HTML.png)

请注意，`y` 和 `z` 分别是正确答案和预测值。在本示例中，我们以 90% 的精度预测正确答案。

截至 2021 年，适用于 Python 的 `glmnet` 尚未提供 Windows 版本。`glmnet` 无法在 Google Colaboratory 上运行。但是，对于 Linux (Cent OS)，我们可以如下安装：
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figr_HTML.png](img/499043_1_En_2_Figr_HTML.png)

详情请参见以下链接。

https://glmnet-python.readthedocs.io/_/downloads/en/latest/pdf/

在本章后续内容中，我们将在 Linux 环境下执行 `glmnet`。

另一方面，用于线性回归的函数 `glmnet` 也可用于逻辑回归 [11]。

### 示例 15

以下程序分析数据集 `breastcancer`，该数据集包含 250 个样本（58 个病例和 192 个对照表达数据点），涉及 1,001 个变量：1,000 个基因（*X*：协变量）和一个乳腺癌病例/对照（*Y*：响应）。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figs_HTML.png](img/499043_1_En_2_Figs_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figt_HTML.png](img/499043_1_En_2_Figt_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figu_HTML.png](img/499043_1_En_2_Figu_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fig2_HTML.png](img/499043_1_En_2_Fig2_HTML.png)

**图 2.2** 示例 15 的执行结果。我们针对每个 ![$$\lambda $$](img/499043_1_En_2_Chapter_TeX_IEq74.png) 评估了乳腺癌数据集；左图和右图分别显示了基于二元偏差和错误概率的交叉验证评估。`glmnet` 在图中通过上下界显示置信区间 [11]。我们观察到 ![$$\log \lambda $$](img/499043_1_En_2_Chapter_TeX_IEq75.png) 在 ![$$-4$$](img/499043_1_En_2_Chapter_TeX_IEq76.png) 和 ![$$-3$$](img/499043_1_En_2_Chapter_TeX_IEq77.png) 之间为最佳。因为我们基于样本评估交叉验证，所以我们展示了最佳 ![$$\lambda $$](img/499043_1_En_2_Chapter_TeX_IEq78.png) 的范围。

我们评估每个 ![$$\lambda $$](img/499043_1_En_2_Chapter_TeX_IEq79.png) 的交叉验证值并连接各点（图 2.2）。选项 `cv.glmnet`（默认）基于二元偏差评估交叉验证
![$$-2\sum _{i: y_i=1}\log (1+\exp \{-(\hat{\beta }_0+x_i\hat{\beta })\}) -2\sum _{i: y_i=-1}\log (1+\exp \{\hat{\beta }_0+x_i\hat{\beta } \}) \quad $$](img/499043_1_En_2_Chapter_TeX_Equ39.png)
[11]，其中 ![$$\hat{\beta }$$](img/499043_1_En_2_Chapter_TeX_IEq80.png) 是来自训练数据的估计值，![$$(x_1,y_1),\ldots ,(x_m,y_m)$$](img/499043_1_En_2_Chapter_TeX_IEq81.png) 是测试数据，我们通过多次切换训练和测试数据来评估交叉验证。如果我们指定选项 `ptype = "class"`，则基于错误概率评估交叉验证。



使用`glmnet`，我们获得在最佳性能对应的$\lambda$下具有非零系数的相关基因集合。合适的$\log \lambda$似乎介于$-4$和$-3$之间。设定$\lambda =0.03$，我们执行该流程。

## 2.3 多值逻辑回归

当协变量取$K\ge 2$个值而非两个时，与逻辑曲线相关的概率被推广为
$$
P(Y=k \mid x)=\frac{e^{\beta _{0,k}+x\beta ^{(k)}}}{\sum _{l=1}^Ke^{\beta _{0,l}+x\beta ^{(l)}}} \quad (k=1,\ldots ,K)\ .
$$
(2.11)

迄今为止，我们将$\beta \in {\mathbb R}^p$视为列向量。在本节中，我们将$\beta \in {\mathbb R}^{p\times K}$视为矩阵，将$\beta _j=[\beta _{j,1},\ldots ,\beta _{j,K}]\in {\mathbb R}^K$视为行向量，将$\beta ^{(k)}=[\beta _{1,k},\ldots ,\beta _{p,k}]\in {\mathbb R}^p$视为列向量。给定观测值$(x_1,y_1),\ldots ,(x_N,y_N)\in {\mathbb R}^p\times \{1,\ldots ,K\}$，我们可以计算负对数似然
$$
L:=-\frac{1}{N}\sum _{i=1}^N\sum _{h=1}^KI(y_i=h)\log \frac{\exp \{\beta _{0,h}+x_i\beta ^{(h)}\}}{\sum _{l=1}^K\exp \{\beta _{0,l}+x_i\beta ^{(l)}\}}\ .
$$

类似于二元逻辑回归，我们计算$\nabla L$和$\nabla ² L$。

### 命题 1

$L$的微分由列向量给出
$$
\frac{\partial L}{\partial \beta _{j,k}} =-\frac{1}{N}\sum _{i=1}^Nx_{i,j}\{I(y_i=k) - \pi _{k,i}\}\ ,
$$
其中
$$
\pi _{k,i}:=\frac{\exp (\beta _{0,k}+x_i\beta ^{(k)})}{\sum _{l=1}^K\exp (\beta _{0,l}+x_i\beta ^{(l)})}
$$

证明见附录。

### 命题 2

$L$的二阶微分由矩阵给出
$$
\frac{\partial ² L}{\partial \beta _{j,k}\beta _{j',k'}}=\frac{1}{N}\sum _{i=1}^N x_{i,j}x_{i,j'}w_{i,k,k'}
$$
其中$w_{i,k,k'}$定义为
$$
w_{i,k,k'}:=\left\{ \begin{array}{ll} \pi _{i,k}(1-\pi _{i,k}),&{}\ k'=k\\ -\pi _{i,k}\pi _{i,k'},&{}\ k'\not =k\\ \end{array} \right. \ .
$$
(2.12)

证明见附录。

### 命题 3

（盖尔圆盘定理）设$A=(a_{i,j})\in {\mathbb R}^{n\times n}$为对称矩阵。如果对所有$i=1,\ldots ,n$，有$a_{i,i}\ge \sum _{j\not =i}|a_{i,j}|$，则$A$是非负定的。

证明见附录。

### 命题 4

$L$是凸函数。

**证明**

$W_i=(w_{i,k,k'})\in {\mathbb R}^{K\times K}$是非负定的。事实上，由命题 2 可知，对所有$k=1,\ldots ,K$，有
$$
w_{i,k,k}=\pi _{i,k}(1-\pi _{i,k})=\pi _{i,k}\sum _{k'\not =k}\pi _{i,k'}=\sum _{k'\not =k}|w_{i,k,k'}|
$$
且满足命题 3 的条件。因此，对于任意$\gamma =(\gamma _{j,k})\in {\mathbb R}^{p\times K}$，我们有
$$
\begin{aligned}
&\sum _{j=1}^p\sum _{k=1}^K\sum _{j'=1}^p\sum _{k'=1}^K \gamma _{j,k}\frac{\partial ² L}{\partial \beta _{j,k}\partial \beta _{j',k'}}\gamma _{j'k'}\\
&= \sum _{j=1}^p\sum _{k=1}^K\sum _{j'=1}^p\sum _{k'=1}^K \gamma _{j,k}\left\{ \frac{1}{N}\sum _{i=1}^Nx_{i,j}w_{i,k,k'}x_{i,j'}\right\} \gamma _{j'k'} \\
&=\frac{1}{N}\sum _{i=1}^N\sum _{k=1}^K\sum _{k'=1}^K (\sum _{j=1}^px_{i,j}\gamma _{j,k})w_{i,k,k'}(\sum _{j'=1}^px_{i,j'}\gamma _{j',k'})\ge 0\ ,
\end{aligned}
$$
因此$L$是凸函数。$\square$

类似于上一节的讨论，我们得到最小化以下目标的流程
$$
L:= -\frac{1}{N}\sum _{i=1}^N\sum _{h=1}^KI(y_i=h)\log \frac{\exp \{\beta _{0,h}+x_i\beta ^{(h)}\}}{\sum _{l=1}^K\exp \{\beta _{0,l}+x_i\beta ^{(l)}\}} +\lambda \sum _{k=1}^K\sum _{j=1}^p \Vert \beta _{j,k}\Vert _1\ .
$$
(2.13)

(2.8)中的第二项被推广为
$$
\lambda \sum _{k=1}^K\Vert \beta _k\Vert _1=\lambda \sum _{k=1}^K\sum _{j=1}^p|\beta _{j,k}|\ .
$$

由于计算相当复杂，我们通常近似泰勒展开，使得$\nabla ² L$中当$k'\not =k$时的非对角元素为零。由于目标函数是凸的，收敛性不会有问题。

我们注意到，即使从分子和分母的所有指数中减去$\gamma _0+x\gamma$（其中$\gamma _0\in {\mathbb R}$，$\gamma \in {\mathbb R}^p$），(2.11)的值也不会改变。因此，即使将$\beta _{0,k}+x\beta ^{(k)}$替换为$\beta _{0,k}-\gamma _0+x(\beta ^{(k)}-\gamma )$，(2.13)的第一项也不会改变。然而，第二项会改变。使$\gamma =(\gamma _1,\ldots ,\gamma _p)$最小化的$\gamma _j$是$\beta _{j,1},\ldots ,\beta _{j,K}$的中位数。

### 命题 5



对于一个有限长度的有序序列 $a_1\le \cdots \le a_n$，当 $n=2m+1$ 和 $n=2m$ 时，$x=a_{m+1}$ 和 $x=(a_m+a_{m+1})/2$ 分别使 $f(x)=\sum _{i=1}^n|x-a_i|$ 最小化。因此，$a_1,\ldots ,a_n$ 的中位数使函数 $f$ 最小化。

证明见附录。

通过最小化 (2.13)，满足了条件（选择了中位数）。

基于以上讨论，我们执行以下过程，其中 `logistic_lasso` 中的变量 `v` 在 $k=1,\ldots ,K$ 范围内变化。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figv_HTML.png](img/499043_1_En_2_Figv_HTML.png)

然而，$\beta _{0, k}$ 的值不是唯一的。在 `glmnet` 包中，为了保持唯一性，$\beta _{0,k}$（$k=1,\ldots ,K$）的值被确定为满足 $\sum _{k=1}^K\beta _{0,k}=0$ [11]。当我们得到 $\beta _{0,1},\ldots ,\beta _{0,K}$ 后，我们从中减去它们的算术平均值。

### 示例 16

（*Fisher’s Iris*）使用函数 `multi_lasso`，我们将多值逻辑回归应用于 Fisher’s Iris 数据集，以获得最大似然估计 $\hat{\beta }\in {\mathbb R}^{p\times K}$ 和预测值 $X\hat{\beta }$。我们发现所有 $\hat{\beta }_{2,k}$ 均为零，这是因为对于每个 $j$，只有一个 $k$ 使得 $\beta _{j,k}=0$，即 $\beta _{j,k}$ 是中位数。因此，对于前五十行、接下来的五十行和最后五十行，“1”、“2”和“3”分别具有最大的 $X\hat{\beta }$ 值。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figw_HTML.png](img/499043_1_En_2_Figw_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fig3_HTML.png](img/499043_1_En_2_Fig3_HTML.png)

**图 2.3**

我们绘制了通过 `glmnet` 获得的每个 $\lambda$ 的分数，其中左侧和右侧分数分别是多重偏差和错误概率。截至 2021 年，Python `glmnet` 不显示基于错误概率的交叉验证。该图来自 R `glmnet` 的输出。我们可以选择使分数最小化的 $\lambda$。然而，如果样本量较小，会出现一些模糊。因此，显示了指定置信区间的上下限。上方位置的数字 0、1、2、3 表示对于所选的 $\lambda$，有多少个变量被选为非零。

### 示例 17

（*Fisher’s Iris*）对于示例 16，我们使用 R 包 `glmnet` [11] 通过两种交叉验证程序获得了最优 $\lambda$，如图 2.3 所示。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figx_HTML.png](img/499043_1_En_2_Figx_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figy_HTML.png](img/499043_1_En_2_Figy_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figz_HTML.png](img/499043_1_En_2_Figz_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figaa_HTML.png](img/499043_1_En_2_Figaa_HTML.png)

## 2.4 泊松回归

假设存在 $\mu >0$，使得一个在非负整数上取值的随机变量 $Y$ 的分布为
$$
P(Y=k)=\frac{\mu ^k}{k!}e^{-\mu } \quad (k=0,1,2,\ldots )
$$
(2.14)（泊松分布）。可以验证 $\mu$ 与 $Y$ 的均值一致。此后，我们假设 $\mu$ 依赖于 $x\in {\mathbb R}^p$，并且可以表示为
$$
\mu (x)=E[Y \mid X=x]=e^{\beta _0+x\beta } \quad (x\in {\mathbb R}^p)\ .
$$
给定观测值 $(x_1,y_1),\ldots ,(x_N,y_N)$，似然函数为
$$
\prod _{i=1}^N \frac{\mu _i^{y_i}}{y_i!}e^{-{\mu _i}}
$$
(2.15)，其中 $\mu _i:=\mu (x_i)=e^{\beta _0+x_i\beta }$。我们考虑在估计参数 $\beta _0,\beta$ 时应用 Lasso：最小化负对数似然
$$
L(\beta _0,\beta ):=-\frac{1}{N}\sum _{i=1}^N\{y_i(\beta _0+x_i\beta )-e^{\beta _0+x_i\beta }\}
$$
并添加正则化项：
$$
L(\beta _0,\beta )+\lambda \Vert \beta \Vert _1\.
$$
(2.16) 与逻辑回归类似，如果我们写 $\displaystyle \nabla L=-\frac{1}{N}{X}^Tu$ 和 $\nabla ² L={X}^TW{X}$，我们有
$$
u=\left[ \begin{array}{c} \displaystyle y_1-e^{\beta _0+ x_1\beta }\\ \vdots \\ \displaystyle y_N-e^{\beta _0+ x_N\beta }\\ \end{array} \right]
$$
和
$$
W=\left[ \begin{array}{c@{\quad }c@{\quad }c} \displaystyle e^{\beta _0+ x_1\beta }&{}\cdots &{}0\\ \vdots &{}\ddots &{}\vdots \\ 0&{}\cdots &{}\displaystyle e^{\beta _0+x_N\beta }\\ \end{array} \right] \ .
$$
例如，我们可以如下构建该过程。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figab_HTML.png](img/499043_1_En_2_Figab_HTML.png)

### 示例 18

我们使用人工数据检验了稀疏泊松回归。



![../images/499043_1_En_2_Chapter/499043_1_En_2_Figac_HTML.png](img/499043_1_En_2_Figac_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figad_HTML.png](img/499043_1_En_2_Figad_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figae_HTML.png](img/499043_1_En_2_Figae_HTML.png)

本书中构建的函数`poisson_lasso`执行需要大量时间。对于业务需求，我们可能希望在 Linux 环境中使用函数`glmnet(X, y, family = "poisson")` [11]。

### 示例 19

从一支日本职业棒球队的数据中，包含 9 个项目：安打、本垒打、打点、盗垒、四坏球、触身球、三振、牺牲打和被三振，我们发现了哪些项目与本垒打相关，其中本垒打的频率被假设服从泊松分布。我们得出结论，在最优的`$$\lambda $$`值下，本垒打的数量受安打数量的影响很大，并与盗垒数量和触身球数量略有关系。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figaf_HTML.png](img/499043_1_En_2_Figaf_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figag_HTML.png](img/499043_1_En_2_Figag_HTML.png)

## 2.5 生存分析

在本节中，我们考虑生存分析。问题设置与我们迄今为止考虑的类似：从*N*个响应和*p*个协变量值的元组中，寻找协变量与响应之间的关系。对于生存分析，我们不仅假设响应*Y*（生存时间）取正值*y*，还允许响应采取`$$Y\ge y$$`的形式。如果个体死亡，则获得确切的生存时间。然而，如果调查在死亡时间之前终止（个体转院等），我们认为生存时间已超过该时间。为了区分这两种情况，对于后者，我们添加符号+。我们考虑后者情况的原因是为了利用样本：即使调查在死亡时间之前终止，部分数据仍可用于估计生存分析。

我们基于过去的数据估计协变量系数，并预测未来个体的生存时间。如果我们将 Lasso 应用于该问题，我们可以确定哪些协变量解释生存。

### 示例 20

从肾脏数据集中，我们希望估计肾脏生存时间。协变量的含义列于表 2.1。符号`status = 0`表示调查在死亡前终止，意味着响应取值大于时间。另一方面，`status = 1`表示死亡，意味着协变量取值与时间相同。最右边的四个是协变量。

### 表 2.1

肾脏数据集中变量的含义

| 列 | 变量 | 含义 |
| --- | --- | --- |
| 1 | `id` | 患者 ID |
| 2 | `time` | 时间 |
| 3 | `status` | 0：调查终止，1：死亡 |
| 4 | `age` | 年龄 |
| 5 | `sex` | 性别（男性：1，女性：2） |
| 6 | `disease` | 0：GN，1：AN，2：PKD，3：其他 |
| 7 | `frail` | 虚弱估计 |

如果执行以下操作，对于`status=0`，符号“+”将跟随时间。对于生存时间分析，时间通常以这种方式显示。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figah_HTML.png](img/499043_1_En_2_Figah_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figai_HTML.png](img/499043_1_En_2_Figai_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figaj_HTML.png](img/499043_1_En_2_Figaj_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figak_HTML.png](img/499043_1_En_2_Figak_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figal_HTML.png](img/499043_1_En_2_Figal_HTML.png)

如最后一组数据所示，由于调查终止，如果生存时间较长，符号+会跟随时间。

现在，我们考虑生存分析（Cox 模型）的理论框架。通过`$$P(t&lt;Y&lt;t+\delta \mid Y\ge t)$$`，我们表示个体在时间*t*存活（`$$Y\ge t$$`）的条件下，从*t*存活到`$$t+\delta $$`（`$$t&lt;Y&lt;t+\delta $$`）的概率。通过*S*(*t*)，我们表示生存时间*T*至少为*t*（个体在时间*t*存活）的概率（生存函数）。在生存分析中，我们定义函数为：

`$$h(t):=\lim _{\delta \rightarrow 0}\frac{P(t&lt;Y&lt;t+\delta \mid Y\ge t)}{\delta }$$`

或等价地：

`$$\displaystyle h(t)=-\frac{S'(t)}{S(t)}$$`

（风险函数）。我们将函数*h*表示为不依赖于协变量`$$x\in {\mathbb R}^p$$`（行向量）的`$$h_0(t)$$`与`$$\exp (x\beta )$$`的乘积：

`$$h(t)=h_0(t)\exp (x\beta )\ ,$$`

其中`$$\beta \in {\mathbb R}^p$$`的值未知，需要估计。特别地，我们认为截距`$$\beta _0$$`包含在`$$h_0(t)$$`中，并假设`$$\beta _0=0$$`。

给定观测值`$$(x_1,y_1),\ldots ,(x_N,y_N)\in {\mathbb R}^p\times {\mathbb R}_{\ge 0}$$`，我们估计`$$\beta \in {\mathbb R}^p$$`以最大化*h*(*t*)的似然，其中函数`$$h_0(t)$$`未被使用，因为它不依赖于`$$\beta $$`。如果*p*很大，即在稀疏情况下，类似于广义线性回归，我们可以应用 L1 正则化。

生存分析的主要问题是确定决定生存时间的协变量。

### 示例 21

从肾脏数据集中，我们根据时间推移描绘了疾病 AN、GN 和 PKD 的生存率，如图 2.4 所示。该图是阶梯状的，因为我们从数据中进行了估计。我们稍后将展示如何获得此图。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figam_HTML.png](img/499043_1_En_2_Figam_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Fig4_HTML.png](img/499043_1_En_2_Fig4_HTML.png)

### 图 2.4

每种肾脏疾病的 Kaplan-Meier 曲线

请注意，示例 21 中的变量`time`取死亡前和调查终止前的生存时间。如果我们移除调查终止前的时间，则用于估计的样本数量会减少。但是，如果我们遵循下面的估计过程，我们可以利用调查终止前的数据。



若不存在删失，则我们估计 `S(t)`：

$$
\hat{S}(t):=\frac{1}{N}\sum _{i=1}^N\delta (t_i>t)
$$

(2.17) 其中 `N` 个死亡时间

$$
t_1\le t_2\le \cdots \le t_{N-1}\le t_N
$$

，此处

$$
\delta (t_i>t)
$$

在

$$
t_i>t
$$

时为 1，否则为 0。若

$$
t_1<\cdots <t_N
$$

，则该函数为阶梯函数，在每个

$$
t=t_i
$$

处下降 `1/N`。

接下来，我们考虑可能发生删失的一般情况。令

$$
d_i\ge 1 \ (i=1,\ldots ,k)
$$

为时间区间

$$
[t_i, t_{i+1})
$$

内的死亡数，并假设

$$
t_1<\cdots <t_k
$$

。则总死亡数为

$$
D:=\sum _{i=1}^kd_i\le N
$$

，若假设总样本数为 `N`，则发生 `N-D` 次删失。若用

$$
m_j
$$

表示区间

$$
[t_j,t_{j+1})
$$

内的删失数，则在时间

$$
t_j
$$

之前的存活个体数

$$
n_j
$$

可表示为

$$
n_j:=\sum _{i=j}^k(d_i+m_i)
$$

我们将 Kaplan-Meier 估计定义为

$$
\hat{S}(t) =\left\{ \begin{array}{ll} 1,&\ t<t_1\\[1mm] \displaystyle \prod _{i=1}^l\frac{n_i-d_i}{n_i},&\ t\ge t_1 \end{array} \right.
$$

(2.18) 其中

$$
t_l\le t<t_{l+1}
$$

，

$$
l=1,\ldots ,k
$$

。由于

$$
n_k=d_k+m_k
$$

，若

$$
m_k=0
$$

，则对于

$$
t>t_k
$$

有

$$
\hat{S}(t)=0
$$

。否则，若

$$
m_k>0
$$

，则对于

$$
t>t_k
$$

有

$$
\hat{S}(t)>0
$$

。

若不存在删失，则由

$$
n_j=\sum _{i=j}^kd_i
$$

可得

$$
n_j-d_j=n_{j+1}
$$

，这意味着 (2.18) 变为

$$
\hat{S}(t)=\frac{n_2}{n_1}\times \frac{n_3}{n_2}\times \cdots \times \frac{n_{l+1}}{n_l}=\frac{n_{l+1}}{n_1}= \frac{n_{l+1}}{N}
$$

并与 (2.17) 一致。

Cox (1972) 提出通过最大化偏似然

$$
\prod _{i: \delta _i=1} \frac{e^{x_i\beta }}{\sum _{j\in R_i}e^{x_j\beta }}
$$

(2.19) 来估计参数

$$
\beta
$$

，其中

$$
x_i\in {\mathbb R}^p
$$

和

$$
y_i
$$

分别为协变量和时间，且对于

$$
i=1,\ldots ,N
$$

，

$$
\delta _i=1
$$

和

$$
\delta _i=0
$$

分别表示死亡和删失。

我们将风险集

$$
R_i
$$

定义为满足

$$
y_j\ge y_i
$$

的 `j` 的集合，并将 Lasso 表述如下 [25]：

$$
-\frac{1}{N}\sum _{i: \delta _i=1} \log \frac{e^{x_i\beta }}{\sum _{j\in R_i}e^{x_j\beta }}+\lambda \Vert \beta \Vert _1\ .
$$

(2.20) 为求解，我们类似逻辑回归和泊松回归计算 `u` 和 `W`。下文定义

$$
L:=-\sum _{i: \delta _i=1}\log \frac{e^{x_i\beta }}{\sum _{j\in R_i}e^{x_j\beta }}\ ,
$$

并令

$$
\delta _i=1, {j \in R_i} \Longleftrightarrow {i \in C_j}
$$

。

### 命题 6

`L` 的一阶和二阶导数为

$$
\begin{aligned} \frac{\partial L}{\partial \beta _k}&= -\sum _{i=1}^N x_{i,k}\left\{ \delta _i-\sum _{j \in C_i}\frac{e^{x_i\beta }}{\sum _{h\in R_j}e^{x_h\beta }}\right\} \\ \frac{\partial ² L}{\partial \beta _k\partial \beta _l}&= \sum _{i=1}^N\sum _{h=1}^N x_{i,k}x_{h,l}\sum _{j \in C_i} \frac{e^{x_i\beta }}{(\sum _{r\in R_j}e^{x_r\beta })²}\{I(i=h)\sum _{s \in R_j}e^{x_s\beta }-I(h\in R_j)e^{x_h\beta } \}\ . \end{aligned}
$$

特别地，`L` 是凸函数。

证明见附录。



因此，`u=(u_i)\in {\mathbb R}^N` 和 `W=(w_{i,h})\in {\mathbb R}^{N\times N}` 满足 `\displaystyle \frac{\partial L}{\partial \beta _k}=-X^Tu` 和 `\displaystyle \frac{\partial ² L}{\partial \beta _k\partial \beta _l}= X^TWX`，其定义如下：
```
\begin{aligned} u_i&:=\delta _i-\sum _{j \in C_i}\frac{e^{x_i\beta }}{\sum _{h\in R_j}e^{x_h\beta }}\\ w_{i,h}&:= \sum _{j \in C_i} \frac{e^{x_i\beta }}{(\sum _{r\in R_j}e^{x_r\beta })²}\{I(i=h)\sum _{s \in R_j}e^{x_s\beta } -I(h\in R_j)e^{x_h\beta } \}\ , \end{aligned}
```
其中 `x_1,\ldots ,x_N\in {\mathbb R}^p` 是 `X\in {\mathbb R}^{N\times p}` 的行向量。特别地，`j\in C_i` 意味着当 `i=h` 时 `h\in R_j`，并且如果我们令
```
\pi _{i,j}:=\frac{e^{x_i\beta }}{\sum _{h\in R_j}e^{x_h\beta }}\ ,
```
那么 `W` 的对角元素为
```
w_{i}:= \sum _{j \in C_i} \frac{e^{x_i\beta }}{\sum _{h\in R_j}e^{x_h\beta }}\left( 1-\frac{e^{x_i\beta }}{\sum _{h\in R_j}e^{x_h\beta }} \right) =\sum _{j \in C_i}\pi _{i,j}(1-\pi _{i,j})\ .
```
此外，我们可以将 `u_i` 写为 `u_i=\delta _i-\sum _{j \in C_i}\pi _{i,j}`。

基于以上讨论，我们构建了下面的函数 `cox_lasso`。为避免复杂的计算，我们将 `W` 的非对角元素近似为零。由于目标函数是凸的，因此收敛性不会有问题。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figan_HTML.png](img/499043_1_En_2_Figan_HTML.png)

### 示例 22

我们将数据集 `kidney` 应用于函数 `cox_lasso`。对于所有 `\lambda` 值，该过程均收敛，并且估计结果与通过 `glmnet` [11] 计算的结果一致。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figao_HTML.png](img/499043_1_En_2_Figao_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figap_HTML.png](img/499043_1_En_2_Figap_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figaq_HTML.png](img/499043_1_En_2_Figaq_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figar_HTML.png](img/499043_1_En_2_Figar_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figas_HTML.png](img/499043_1_En_2_Figas_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figat_HTML.png](img/499043_1_En_2_Figat_HTML.png)

### 示例 23

我们下载了淋巴瘤患者的生存时间数据，即 `1846-2568-2-SP.rda` (Alizadeh 2000) [1]

https://www.jstatsoft.org/rt/suppFileMetadata/v039i05/0/722

并执行了以下过程。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figau_HTML.png](img/499043_1_En_2_Figau_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figav_HTML.png](img/499043_1_En_2_Figav_HTML.png)

变量 `x`、`y` 和 `delta` 分别存储了 `N=240` 个样本中 `p=\text {7,399}` 个基因的表达数据、时间以及死亡 (`=1`)/调查终止 (`=0`) 状态。我们执行了以下代码以获得使 CV 最小化的 `\lambda`。我们发现，在 7,399 个基因中，只有 29 个基因的系数非零^(⁷)，并得出结论认为其他基因不影响生存时间。

此外，对于只有 29 个非零元素的 `\hat{\beta}`，我们计算了 `z=X\hat{\beta}`。我们判定这些变量很可能决定了生存时间，并为 `z_i>0` (1) 和 `z_i<0` (-1) 的样本绘制了 Kaplan-Meier 曲线以比较生存时间（图 2.5）。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Figaw_HTML.png](img/499043_1_En_2_Figaw_HTML.png)
![../images/499043_1_En_2_Chapter/499043_1_En_2_Figax_HTML.png](img/499043_1_En_2_Figax_HTML.png)

在 Linux `glmnet` Cox 回归中，时间和状态由一个两列矩阵显示。

![../images/499043_1_En_2_Chapter/499043_1_En_2_Fig5_HTML.png](img/499043_1_En_2_Fig5_HTML.png)

图 2.5

为了研究这 29 个非零系数的基因对生存时间的影响程度，我们为 `z:=X\hat{\beta}` 为正或负的样本集绘制了 Kaplan-Meier 曲线，发现它们的生存时间存在显著差异。

脚注 1© 作者，根据 Springer Nature Singapore Pte Ltd. 的独家许可。2021J. SuzukiSparse Estimation with Math and Python[`doi.org/10.1007/978-981-16-1438-5_3`](https://doi.org/10.1007/978-981-16-1438-5_3)

# 3. Group Lasso

Joe Suzuki^(1  )(1)Graduate School of Engineering Science, Osaka University, Toyonaka, Osaka, JapanJoe SuzukiEmail: j-suzuki@sigmath.es.osaka-u.ac.jp

Group Lasso 是指将变量分为 `K` 组 `k=1,\ldots ,K` 的 Lasso。同一组中的 `p_k` 个变量 `\theta _k=[\theta _{1,k},\ldots ,\theta _{p_k,k}]^T\in {\mathbb R}^{p_k}` 在增加 `\lambda` 值时，其非零系数变为零的时刻是相同的。本章将每个 `\lambda` 下具有非零和零系数的组分别视为活跃组和非活跃组。换句话说，Group Lasso 选择的是活跃组而非活跃变量。不同组的活跃和非活跃状态可能不同。

### 示例 24



(*多重响应*) 对于第 1 章讨论的线性回归，我们仅考虑单一响应。然而，在本节中，我们也将考虑存在*K*个响应的情况。若有*p*个协变量，则需要*pK*个系数。我们考虑的情况是，对于每个`j=1,...,p`，这*K*个系数共享激活/非激活状态[27]。例如，假设在一个棒球联盟中，本垒打数（HRs）和打点数（RBIs）是响应变量，而安打数和保送数是协变量。那么，HRs 与 RBIs 之间存在强相关性，我们预期`p=2`个协变量在`λ ≥ 0`上的解路径对于`K=2`个系数是相似的。我们将在第 3.6 节讨论此问题。

### 示例 25

(*多值逻辑回归*) 对于第 2 章讨论的逻辑回归与分类，我们可能已为每个协变量`j=1,...,p`构建了一个包含`k=1,...,K`的组，以确定哪个协变量在分类任务中起重要作用[27]。例如，在 Fisher 鸢尾花数据集中，尽管有`p × K = 4 × 3 = 12`个参数，但我们可以将它们分为`p=4`（花萼/花瓣，宽度/长度）组，每组包含`K=3`种鸢尾花，以观察`p=4`个激活/非激活状态。当增加`λ`时，对于某个`λ > 0`，由*j*索引的同一变量中的`K=3`个系数会同时变为零。我们将在第 3.7 节讨论此问题。

### 示例 26

(*广义可加模型*) 类似于第 1 章讨论的线性回归，给定数据`X ∈ ℝ^{N×p}, y ∈ ℝ^N`。

我们考虑对于每个`i=1,...,N`，可以写成
`y_i = Σ_{k=1}^K f_k(x_i; θ_k) + ε_i`，
其中`f_k`包含`p_k`个参数`θ_k = [θ_{1,k}, ..., θ_{p_k,k}]^T ∈ ℝ^{p_k}`，噪声`ε_i`服从均值为零、方差未知`σ² > 0`的高斯分布。如果我们将此问题应用于 Lasso，由于我们需要决定是否包含每个函数`f_k`，因此需要决定每个`θ_k`（而非`θ_{j,k}`，`j=1,...,p_k`）是否应作为一个组被激活[23]。我们将在第 3.8 节讨论此问题。

在本章中，我们将 Lasso 的概念推广，将变量分为*K*组，每组包含`p_k`个变量（`k=1,...,K`），给定观测值`z_{i,k} ∈ ℝ^{p_k} (k=1,...,K)`，`y_i ∈ ℝ (i=1,...,N)`，我们考虑寻找
`θ_1 = [θ_{1,1}, ..., θ_{p_1,1}]^T, ..., θ_K = [θ_{1,K}, ..., θ_{p_K,K}]^T`
以最小化
```
(1/2) Σ_{i=1}^N (y_i - Σ_{k=1}^K z_{i,k} θ_k)² + λ Σ_{k=1}^K ||θ_k||_2.
```
(3.1)

虽然与前面章节类似，但本章要求进行数据预处理，如中心化和标准化。此外，除了第 3.6 节外，我们在处理根据标准高斯分布生成的数值数据时，将跳过细节。我们记`||θ_k||_2 := √(Σ_{j=1}^{p_k} θ_{j,k}²)`，并将`z_{i,k}`视为行向量。

注意，(3.1)是第 1 章讨论的线性 Lasso（`p_1 = ... = p_K = 1`，`K = p`）的推广。事实上，如果我们令`x_i := [z_{i,1}, ..., z_{i,p}] ∈ ℝ^{1×p}`（行向量）和`β := [θ_{1,1}, ..., θ_{p,1}]^T`，则有
```
(1/2) Σ_{i=1}^N (y_i - x_i β)² + λ ||β||_1.
```

## 3.1 当存在一个组时



在本节中，我们考虑仅存在一个组的情况：`K=1` 且 `p_k=p`。此时，(3.1) 可以表示为
$$\frac{1}{2}\sum _{i=1}^N(y_i-z_{i,1}\theta _{1})²+\lambda \Vert \theta _1\Vert _2\ .$$
我们通过将 `p_1` 替换为 `p`，将 `z_{i,1}\in {\mathbb R}^{p}` 替换为 `x_i=[x_{i,1},\ldots ,x_{i,p}]`（行向量），并将 `\theta _1\in {\mathbb R}^p` 替换为 `\beta =[\beta _1,\ldots ,\beta _p]^T` 来继续讨论。特别地，我们通过一种不同于坐标下降法的方法来寻找最优的 `\beta`。尽管在第 1 章中第二项是 `\lambda \Vert \beta \Vert _1=\lambda \sum _{j=1}^p|\beta _j|`，但在本节中它是 `\lambda \Vert \beta \Vert _2=\lambda \sqrt{\sum _{j=1}^p \beta _j²}`，这与岭回归中的 `\lambda \Vert \beta \Vert _2²=\lambda \sum _{j=1}^p \beta _j²` 也不同。

对于函数
$$\begin{aligned} f(x,y):=\sqrt{x²+y²}\ , \end{aligned}$$
(3.2)
如果我们设 `y=0`，因为 `f(x,y)=|x|`，从左侧和右侧逼近时的斜率是不同的。另一方面，原点外的偏导数为
$$\begin{aligned} \left\{ \begin{array}{l} f_x(x,y)=x/\sqrt{x²+y²}\\ f_y(x,y)=y/\sqrt{x²+y²} \end{array} \right. \ , \end{aligned}$$
(3.3)
并且它们是连续的。

我们在第 1 章中定义了单变量函数的次导数。类似地，我们定义 `f: {\mathbb R}^\rightarrow {\mathbb R}` 在 `(x_0,y_0)\in {\mathbb R}²` 处的次导数为满足以下条件的 `(u,v)\in {\mathbb R}²` 的集合：
$$\begin{aligned} f(x,y)\ge f(x_0,y_0)+u(x-x_0)+v(y-y_0) \end{aligned}$$
(3.4)
对于所有 `(x,y)\in {\mathbb R}²`。与单变量函数类似，如果 `f` 在 `(x_0,y_0)` 处可微，那么次导数 `(u, v)` 就是 `(x_0,y_0)` 处的导数。

正如我们在第 1 章中所做的那样，我们考虑原点处的次导数。首先，根据定义 (3.4)，(3.2) 在 `(x_0,y_0)=(0,0)` 处的次导数是满足以下条件的 `(u,v)\in {\mathbb R}²` 的集合：
$$\sqrt{x²+y²} \ge ux+vy$$
对于所有 `(x,y)\in {\mathbb R}²`。如果我们令 `x=r\cos \theta , y=r\sin \theta` 且 `u=s\cos \phi ,\ v=s\sin \phi \ (s\ge 0,\ 0\le \phi <2\pi )`，那么对于任意的 `r\ge 0`，`0\le \theta <2\pi`，我们需要 `r\ge rs\cos (\theta -\phi )`。因此，如果 `(u, v)` 在单位圆外（`s>1`），那么它不包含在次导数中。反之，如果它在单位圆内（`s\le 1`），则不等式成立。因此，圆盘 `\{(u,v)\in {\mathbb R}² \mid u²+v²\le 1\}` 就是次导数。

接下来，我们考虑从 `X\in {\mathbb R}^{N\times p}` 和 `y\in {\mathbb R}^N`，`\lambda \ge 0` 中，找到使下式最小化的 `\beta` 的值：
$$\begin{aligned} \frac{1}{2}\Vert y-X\beta \Vert _2²+\lambda \Vert \beta \Vert _2 \end{aligned}$$
(3.5)
其中，对于 `\beta =[\beta _1,\ldots ,\beta _p]^T\in {\mathbb R}^p`，我们记 `\Vert \beta \Vert _2:=\sqrt{\sum _{j=1}^p \beta _j²}`。在本章中，我们不像 (3.5) 中那样将第一项除以 `N`。我们可以将 `N\lambda` 视为 `\lambda`。

对于 (3.5)，如果 `p=1`，给出次导数 `\ni 0` 的方程可以写为
$$\begin{aligned} -X^T(y-X\beta )+\lambda [-1,1]\ni 0\ . \end{aligned}$$
(3.6)
如果 `\beta \not =0`，正如我们在第 1 章中讨论的那样，在 `X^TX` 是单位矩阵的假设下，我们有 `\beta =\mathcal{S}_\lambda (X^Ty)`。如果 `\beta =0`，将 `\beta =0` 代入 (3.6)，我们得到
$$\begin{aligned} |X^Ty|\le \lambda \ . \end{aligned}$$
(3.7)
(3.7) 意味着以 `X^Ty` 为中心、长度为 `\pm \lambda` 的线段包含原点（图 3.1a, b）。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig1_HTML.png](img/499043_1_En_3_Fig1_HTML.png)

图 3.1



对于 `p=1`，若 `X^Ty` 距离原点 `\lambda`，则 `\beta \not =0`。若在 `\lambda` 范围内，则 `\beta =0`。对于 `p=2`，若 `X^Ty` 距离原点 `\lambda`，则 `\beta \not =[0,0]^T`。若在 `\lambda` 范围内，则 `\beta =[0,0]^T`。

假设 `p=2`。当 `(\beta _1,\beta _2)\not =(0,0)` 时，根据 (3.3)，`\Vert \beta \Vert _2` 在 `\beta` 处的次导数为 `\beta /\Vert \beta \Vert _2`，包含零的次导数方程变为
```
-X^T(y-X\beta )+\lambda \frac{\beta }{\Vert \beta \Vert _2}\ni \left[ \begin{array}{c} 0\\ 0 \end{array} \right]
```
(3.8) 这意味着
```
X^TX\beta =X^Ty-\lambda \frac{\beta }{\Vert \beta \Vert _2}
```
(3.9) 因此，原始点 `X^Ty` 因 Lasso 而向原点移动了长度 `\lambda`。另一方面，当 `\beta =0` 时，我们有
```
\text {The}\;\text {solution}\;\text {of}\;(3.5) \ \mathrm{is} \ \beta =0\Longleftrightarrow -X^Ty+ \lambda \left\{ \left[ \begin{array}{l} u\\ v \end{array} \right] \; | \;u²+v²\le 1 \right\} \ni \left[ \begin{array}{c} 0\\ 0 \end{array} \right] \Longleftrightarrow \Vert X^Ty\Vert _2\le \lambda
```
这意味着以 `X^Ty` 为中心、`\lambda` 为半径的圆盘包含原点（图 3.1c, d）。

对于 `p=1`，我们有公式 `\mathcal{S}_\lambda (X^Ty)`。然而，对于 `p\ge 2`，我们等待类似于第 2 章讨论的牛顿法的收敛——重复一个递归方程。我们考虑一种寻找解 `\beta \in {\mathbb R}^p` 的方法。

设定 `\nu >0`，我们重复更新
```
\gamma s:=\beta +\nu X^T(y-X\beta )
```
(3.10)
```
\beta=\left( 1-\frac{\nu \lambda }{\Vert \gamma \Vert _2}\right) _+\gamma
```
(3.11) 以等待 `\beta \in {\mathbb R}^p` 的收敛，其中我们记 `(u)_+:=\max \{0,u\}`。

我们将在下一节给出该方法的验证并指定 `\nu` 的值。

该过程构建如下。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figa_HTML.png](img/499043_1_En_3_Figa_HTML.png)

**示例 27** 人工生成数据，我们执行函数 `gr`。我们在图 3.2 中展示结果，其中我们观察到，当我们增加 `\lambda` 时，*p* 个变量共享使系数变为零的 `\lambda` 值。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figb_HTML.png](img/499043_1_En_3_Figb_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figc_HTML.png](img/499043_1_En_3_Figc_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig2_HTML.png](img/499043_1_En_3_Fig2_HTML.png)

图 3.2

我们对 `p=3` 和 `p=8` 执行函数 `gr`（示例 27），并观察到当我们增加 `\lambda` 时，系数同时变为零。

## 3.2 代理梯度法

当我们交替更新 (3.10) 和 (3.11) 时，序列 `\{\beta _t\}` 不保证收敛到 (3.5) 的解。下面我们证明，通过选择合适的 `\nu >0` 值，我们总能获得正确的解。



假设 $\lambda =0$。那么，我们注意到通过 (3.10) 和 (3.11) 进行的更新等价于
$$\beta _{t+1} \leftarrow \beta _t+\nu X^T(y-X\beta _t)\quad (t=0,1,\ldots )$$
在设定初始值 $\beta _0$ 之后。令 $g(\beta )$ 为 (3.5) 中 $\lambda =0$ 的情况。那么，由于 $-X^T(y-X\beta )$ 是 $g(\beta )$ 关于 $\beta $ 的导数，我们可以将更新写为
$$\begin{aligned} \beta _{t+1} \leftarrow \beta _t-\nu \nabla g(\beta _t)\ . \end{aligned}$$
(3.12) 我们称该过程为梯度法，因为它更新 $\beta $ 的方式使得在最小化 $g$ 时，$g$ 的下降量最大化。

在下文中，我们将 (3.5) 的第二项表示为 $h(\beta ):=\lambda \Vert \beta \Vert _2$，并评估梯度法的一种变体（近端梯度法）的收敛性
$$\beta _{t+1} \leftarrow \beta _t-\nu \{\nabla g(\beta _t)+\partial h(\beta )\}$$
其中 $\lambda >0$，$\partial $ 表示次梯度。如果我们使用函数
$$\displaystyle \mathrm{prox}_h(z):={\arg \min }_{\theta \in {\mathbb R}^p}\left\{ \frac{1}{2}\Vert z-\theta \Vert ²_2+h(\theta )\right\} $$
（近端算子），我们可以将更新表示为
$$\begin{aligned} \beta _{t+1} \leftarrow \mathrm{prox}_{\nu h}(\beta _t-\nu \nabla g(\beta _t))\ . \end{aligned}$$
(3.13) 事实上，(3.13) 将 $\beta _{t+1}$ 替换为使下式最小化的 $\theta \in {\mathbb R}^p$
$$\begin{aligned} \frac{1}{2}\Vert \beta _t-\nu \nabla g(\beta _t)-\theta \Vert _2²+\nu h(\theta )\ , \end{aligned}$$
(3.14) 这可以通过对 (3.14) 关于 $\theta $ 求导来验证。

上述过程给出了一种通用方法，用于寻找由凸函数 $g$ 和 $h$ 之和表示的函数 $f$ 的最小值，其中 $g$ 是可微的。我们可以将 (3.10) 和 (3.11) 应用于标准优化问题，其中 $\gamma $ 和 $\beta $ 分别通过 $\gamma \leftarrow \beta _t-\nu \nabla g(\beta _t)$ 和 $\beta \leftarrow \mathrm{prox}_{\nu h}(\gamma )$ 进行更新。

最后，通过重复应用 (3.13)，我们找到一个合适的 $\nu $，从而得到使 $f=g+h: {\mathbb R}^p\rightarrow {\mathbb R}$ 最小化的 $\beta =\beta ^*$。我们注意到存在一个常数 $L$，使得
$$\begin{aligned} (x-y)^T\nabla ² g(z) (x-y)\le L\Vert x-y\Vert _2² \end{aligned}$$
(3.15) 对于任意 $x,y,z\in {\mathbb R}^p$ 成立。我们称这个 $L$ 为利普希茨常数。事实上，如果一个正交矩阵 $P$ 可以对角化 $X^TX$，那么由 $\nabla ² g(z)=X^TX$ 可知，$P^T(L I-X^TX)P$ 是非负定的，且 $X^TX$ 的最大特征值就是一个利普希茨常数。

在下文中，我们做如下一般性假设：$g$ 和 $h$ 是凸函数，$g$ 是可微的，且 $L>0$ 是一个利普希茨常数。我们定义
$$\begin{aligned} Q(x,y)&:=g(y)+(x-y)^T\nabla g(y)+\frac{L}{2}\Vert x-y\Vert ²+h(x) \end{aligned}$$
(3.16)
$$\begin{aligned} p(y)&:=\mathrm{argmin}_{x\in {\mathbb R}^p}Q(x,y) \end{aligned}$$
(3.17) 对于任意 $x,y\in {\mathbb R}^p$。那么，更新 (3.13) 可以表示为
$$\begin{aligned} \beta _{t+1}\leftarrow p(\beta _t)\ . \end{aligned}$$
(3.18) 这种方法被称为迭代收缩阈值算法（ISTA），我们可以证明，对于 $k$ 次重复，过程 $\beta _{t+1}\leftarrow p(\beta _t)$ 的精度至多为 $O(k^{-1})$。

令 $\nu :=1/L$。

**命题 7**（Beck 和 Teboulle [3]）由 ISTA 生成的序列 $\{\beta _t\}$ 满足
$$f(\beta _k)-f(\beta _*)\le \frac{L\Vert \beta _0-\beta _*\Vert ²_2}{2k}\ ,$$
其中 $\beta _*$ 是最优解。

证明见附录。



接下来，我们对 ISTA 进行修改。使用序列$\{\alpha _t\}$

$$
\begin{aligned}
\alpha _1=1, \quad \alpha _{t+1}:=\frac{1+\sqrt{1+4\alpha _t²}}{2}
\end{aligned}
$$

(3.19) 我们生成$\{\gamma _t\}$以及$\{\beta _t\}$：设定$\gamma _1=\beta _0\in {\mathbb R}^p$，我们通过$\beta _t=p(\gamma _t)$更新序列，并且

$$
\begin{aligned}
\gamma _{t+1}=\beta _t+\frac{\alpha _t-1}{\alpha _{t+1}}(\beta _t-\beta _{t-1})\ .
\end{aligned}
$$

(3.20) 这种方法被称为快速迭代收缩阈值算法（FISTA）。然后，我们实现了性能优于 ISTA 的改进。对于*k*次重复，收敛速度至多为$O(k^{-2})$。

**命题 8**（Beck 和 Teboulle [3]）由 FISTA 生成的序列$\{\beta _t\}$满足

$$
f(\beta _k)-f(\beta _*)\le \frac{L\Vert \beta _0-\beta _*\Vert ²}{(k+1)²}\ ,
$$

其中$\beta _*$是最优值。(⁸) 证明过程参见 Beck 和 Teboulle [3]的第 193 页。利用引理 1，命题 8 可以通过冗长但直接的公式变换得到。如果我们将 group Lasso 中的函数`gr`替换为 FISTA，我们得到以下过程。如果我们执行与示例 27 相同的过程，我们将得到与图 3.2 相同的形状。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figd_HTML.png](img/499043_1_En_3_Figd_HTML.png)

**示例 28**

为了比较 ISTA 和 FISTA 的效率，我们构建了程序（图 3.3）。当$N=100,\ p=1,3$时，我们看不出显著差异。然而，FISTA 可以应用于一般的优化问题，并且对于大规模问题能高效工作。(⁹) 我们在问题 3.8 中展示了该程序。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig3_HTML.png](img/499043_1_En_3_Fig3_HTML.png)

**图 3.3**

ISTA 和 FISTA 之间的收敛速度差异（示例 28）。除非问题规模相当大，否则差异似乎并不显著。

## 3.3 Group Lasso

在下文中，我们以循环方式对单个组应用 group Lasso 过程，以获得$K\ge 1$个组的 group Lasso。我们可以使用组间坐标下降法获得(3.1)的解。如果每个组$k=1,\ldots ,K$包含$p_k$个变量，我们应用第 3.1 节和第 3.2 节介绍的方法，就像$p=p_k$一样。

当我们应用坐标下降法时，我们计算残差

$$
r_{i,k}=y_i-\sum _{h\not =k}z_{i,h}\theta _h\quad (i=1,\ldots ,N)\ .
$$

例如，我们可以构建以下过程。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fige_HTML.png](img/499043_1_En_3_Fige_HTML.png)

请注意，`z`和`theta`是列表。如果组数为 1，它们就是第 1 章讨论的$X,\beta$。

对于单个组，我们已经看到对于$\lambda \ge 0$，变量共享激活/非激活状态。对于多个组，同一组中的变量共享相同的状态，但不同组中的变量则不共享。在执行之前，我们手动将变量输入到分组过程中（分组不是自动构建的）。

**示例 29** 假设我们有四个变量，前两个和后两个变量构成两个独立的组。我们人工生成数据并估计四个变量的系数。当我们增大$\lambda$时，我们观察到前两个和后两个变量共享激活/非激活状态（图 3.4）。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figf_HTML.png](img/499043_1_En_3_Figf_HTML.png)

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig4_HTML.png](img/499043_1_En_3_Fig4_HTML.png)

**图 3.4**

$J=2$，$p_1=p_2=2$的 group Lasso（示例 29）。如果我们增大$\lambda$，我们观察到每个组共享激活/非激活状态。

## 3.4 稀疏 Group Lasso

在下文中，我们将(3.1)的公式扩展为

$$
\begin{aligned}
\frac{1}{2}\sum _{i=1}^N(y_i-\sum _{k=1}^K z_{i,k}\theta _k)²+\lambda \sum _{k=1}^K \{(1-\alpha )\Vert \theta _k\Vert _2+\alpha \Vert \theta _k\Vert _1\}
\end{aligned}
$$

(3.21) 以包含组内和组间的稀疏性[26]。我们将这种扩展的 group Lasso 称为稀疏 group Lasso。区别仅在于与(3.1)相比的第二项，引入了参数$0<\alpha <1$，类似于弹性网络中的做法。

在稀疏 group Lasso 中，虽然非激活组的变量是非激活的，但激活组中的变量可能是激活的或非激活的。从这个意义上说，稀疏 group Lasso 扩展了普通的 group Lasso，并允许激活组包含非激活变量。



若我们对 (3.21) 两边关于 `$\theta _k\in {\mathbb R}^{p_k}$` 求导，则有
$$
\begin{aligned} -\sum _{i=1}^Nz_{i,k}(r_{i,k}-z_{i,k}{\theta }_k)+\lambda (1-\alpha ){s}_k+\lambda \alpha {t}_k= 0 \end{aligned}
$$
(3.22)
其中 `$r_{i,k}:=y_i-\sum _{l\not =k}z_{i,l}\hat{\theta }_l$`，而 `${s}_k, {t}_k\in {\mathbb R}^{p_k}$` 分别是 `$\Vert \theta _k\Vert _2, \Vert \theta _k\Vert _1$` 的次导数。

接下来，我们推导 `$\theta _k=0$` 为最优解的条件，该条件以 `$s_k,t_k$` 表示。

(3.21) 中除系数为 `$1-\alpha $` 的项外，其余部分的最小值在
$$
\theta _k=\mathcal{S}_{\lambda \alpha }\left( \sum _{i=1}^Nz_{i,k}r_{i,k}\right) /\sum _{i=1}^Nz_{i,k}²\ ,
$$
处取得，这意味着 `$\theta _k=0$` 在 (3.22) 中有解的充要条件是
$$
\lambda (1-\alpha )\ge \left\| \mathcal{S}_{\lambda \alpha }\left( \sum _{i=1}^Nz_{i,k}r_{i,k}\right) \right\| _2\ .
$$
于是，对于 `$\alpha =0$` 成立的 (3.11) 被推广为
$$
\begin{aligned} \beta =\left( 1-\frac{\nu \lambda (1-\alpha )}{\Vert \mathcal{S}_{\lambda \alpha }(\gamma )\Vert _2}\right) _+\mathcal{S}_{\lambda \alpha }(\gamma )\ , \end{aligned}
$$
(3.23)
其中 `$(u)_+:=\max \{0,u\}$`。因此，我们可以构造一个交替重复 (3.10) 和 (3.23) 的过程。

尽管我们省略了证明过程，但我们有如下命题。

**命题 9**

对于任意 `$0<\nu <1/L$`，最小化 (3.21) 的 `$\beta \in {\mathbb R}^{p}$` 与 (3.10) 和 (3.23) 的解 `$\beta \in {\mathbb R}^{p}$` 是等价的。

实际过程可以如下构建，其中标记为 ## 的三行与普通 group Lasso 不同。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figg_HTML.png](img/499043_1_En_3_Figg_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figh_HTML.png](img/499043_1_En_3_Figh_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figi_HTML.png](img/499043_1_En_3_Figi_HTML.png)

**示例 30**

我们在与示例 29 相同的设置下，对 `$\alpha =0,0.001,0.01,0.1$` 执行了稀疏 group Lasso。我们发现，`$\alpha $` 的值越大，活跃组中非活跃变量的数量就越多（图 3.5）。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig5_HTML.png](img/499043_1_En_3_Fig5_HTML.png)

**图 3.5**

我们观察到，`$\alpha $` 的值越大，组内活跃/非活跃变量的数量就越多（示例 30）。

## 3.5 重叠 Lasso

我们考虑某些组存在重叠的情况。例如，组为 `$\{1,2,3\},\{3,4,5\}$` 而非 `$\{1,2\},\{3,4\},\{5\}$`。



对于组 `k=1,\ldots ,K`，在变量系数 `\beta _1,\ldots ,\beta _p` 中，我们指定不使用零值的 `\beta _k`。我们准备变量 `\theta _1,\ldots ,\theta _K\in {\mathbb R}^{p}`，使得 `{\mathbb R}^p\ni \beta =\sum _{k=1}^K \theta _k`（参见示例 31），并从数据 `X\in {\mathbb R}^{N\times p}`、`y\in {\mathbb R}^N` 中找到使以下式子最小化的 `\beta` 值：
```
\frac{1}{2}\Vert y-X\sum _{k=1}^K\theta _k\Vert ²_2+\lambda \sum _{k=1}^K\Vert \theta _k\Vert _2
```

### 示例 31
假设我们有五个变量 `\beta _1,\ldots ,\beta _5` 和两个组 `\theta _1,\theta _2`，其中只有系数为 `\beta _3` 的第三个变量可能重叠，并且 `\theta _1` 和 `\theta _2` 分别包含 `\beta _1,\beta _2` 和 `\beta _4,\beta _5`。我们写作
```
\theta _1= \left[ \begin{array}{c} \beta _1\\ \beta _2\\ \beta _{3,1}\\ 0\\ 0 \end{array} \right] ,\ \theta _2= \left[ \begin{array}{c} 0\\ 0\\ \beta _{3,2}\\ \beta _{4}\\ \beta _{5} \end{array} \right] \quad (\beta _3=\beta _{3,1}+\beta _{3,2})\ ,
```
并对 `\beta _1,\beta _2,\beta _{3,1},\beta _{3,2},\beta _4,\beta _5` 求 `L` 的导数。我们将 `X\in {\mathbb R}^{N\times 5}` 的前三列和后三列分别写作 `X_1\in {\mathbb R}^{N\times 3}` 和 `X_2\in {\mathbb R}^{N\times 3}`。如果我们对 `\gamma _1` 和 `\gamma _2`（`\theta _1,\theta _2` 的前三个和后三个元素）求 `L` 的导数，我们有
```
\begin{aligned} \frac{\partial L}{\partial \gamma _1}&=-X_1^T(y-X_1\gamma _1)+\lambda \frac{\gamma _1}{\Vert \gamma _1\Vert _2}\\ \frac{\partial L}{\partial \gamma _2}&=-X_2^T(y-X_2\gamma _2)+\lambda \frac{\gamma _2}{\Vert \gamma _2\Vert _2}\ . \end{aligned}
```
因此，(3.8) 等价于
```
\begin{aligned} -X_1^T(y-X\theta _1)+\lambda \frac{\mathrm{the\ first\ three\ of\ }\theta _1}{\Vert \theta _1\Vert _2}&=0\\ -X_2^T(y-X\theta _2)+\lambda \frac{\mathrm{the\ last\ three\ of\ }\theta _2}{\Vert \theta _2\Vert _2}&=0\ . \end{aligned}
```
如果我们设 `\theta _j=0`，则有 `\Vert X_1^Ty\Vert _2\le \lambda` 和 `\Vert X_2^Ty\Vert _2\le \lambda`，这意味着我们可以独立地优化 `\theta _1` 和 `\theta _2`。

## 3.6 多响应的组 Lasso

从观测值 `X\in {\mathbb R}^{N\times p}`、`\beta \in {\mathbb R}^{p\times K}`、`y\in {\mathbb R}^{N\times K}` 中，我们找到 `\beta \in {\mathbb R}^{p\times K}` 使得
```
L(\beta ):=L_0(\beta )+\lambda \sum _{j=1}^p \Vert \beta _j\Vert _2
```
其中
```
\begin{aligned} L_0(\beta ):=\frac{1}{2}\sum _{i=1}^N\sum _{k=1}^K (y_{i,k}-\sum _{j=1}^p x_{i,j}\beta _{j,k})²\ . \end{aligned}
```
(3.24)

在第 1 章中，我们只考虑了 `K=1` 的情况。如果我们将响应数量扩展到 `K`，即 `y_{i}=[y_{i,1},\ldots ,y_{i,K}]`，我们假设对于 `j=1,\ldots ,p`，`K` 个系数 `\beta _j=[\beta _{j,1},\ldots ,\beta _{j,K}]`（行向量）共享激活/非激活状态。设 `r_{i,k}^{(j)}:=y_{i,k}-\sum _{h\not =j}x_{i,h}\beta _{h,k}`，如果我们对 `\beta _{j,k}` 求 (3.24) 的导数，我们有
```
\sum _{i=1}^N \{-x_{i,j}(r_{i,k}^{(j)}-x_{i,j}\beta _{j,k})\}\ ,
```
这意味着如果我们对 `\beta _j` 求 `L(\beta )` 的导数，我们有
```
\begin{aligned} \beta _j\sum _{i=1}^Nx_{i,j}²-\sum _{i=1}^Nx_{i,j}r_i^{(j)}+\lambda \partial \Vert \beta _j\Vert _2\ , \end{aligned}
```
其中 `r_i^{(j)}:=[r_{i,1}^{(j)},\ldots ,r_{i,K}^{(j)}]`。因此，解为
```
\begin{aligned} \hat{\beta }_j=\frac{1}{\sum _{i=1}^N x_{i,j}²}\left( 1-\frac{\lambda }{\Vert \sum _{i=1}^N x_{i,j}r_i^{(j)}\Vert _2}\right) _+\sum _{i=1}^N x_{i,j}r_i^{(j)}\ . \end{aligned}
```
(3.25)

根据上述讨论，如果我们考虑中心化和标准化，可以构建以下流程。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figj_HTML.png](img/499043_1_En_3_Figj_HTML.png)

在此流程中，我们不必对每个 `j`（每个组）重复更新，而只需更新一次。



示例 32
从一个包含职业棒球队九项数据的数据集，^(¹⁰) 即安打数（H）、本垒打数（HRs）、打点数（RBIs）、盗垒数（SBs）、四坏球数（BB）、触身球数（HBPs）、三振数（SOs）、牺牲打数（SHs）和双杀数（DPs），我们为响应变量 HRs 和 RBIs 在七个变量中找出相关的协变量。通常，我们需要估计系数 `$\beta _{j,k} \ (j=1,\ldots ,7,\ k=1,2)$`，因为 HRs 和 RBIs 是相关的，并且我们让 `$\beta _{j,1},\beta _{j,2}$` 对每个 *j* 共享激活/非激活状态。我们在图 3.6 中绘制了系数随 `$\lambda $` 的变化。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figk_HTML.png](img/499043_1_En_3_Figk_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figl_HTML.png](img/499043_1_En_3_Figl_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figm_HTML.png](img/499043_1_En_3_Figm_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig6_HTML.png](img/499043_1_En_3_Fig6_HTML.png)

图 3.6

我们通过 group Lasso 找出影响 HRs 和 RBIs 的相关变量。对于每种颜色，实线和虚线分别表示 HRs 和 RBIs。SHs 具有负系数，这表明 SHs 与（HBPs, RBIs）呈负相关。即使我们将 `$\lambda $` 增大到足够大，H 和 BB 的系数也不会变为零，而是保持正值，这意味着它们对于 HRs 和 RBIs 是本质上重要的项目。

## 3.7 通过逻辑回归实现 Group Lasso

在第 2 章中，我们考虑了用于二值和多值数据的稀疏估计逻辑回归。在本节中，在 *pK* 个参数中，具有相同 *j* 的系数 `$\beta _{j,k} \ (k=1,\ldots ,K)$` 的变量构成一个组。同一组中的变量共享激活/非激活状态，并且在 *p* 个组之间应用坐标下降法。



在第 2 章中，我们考虑最小化
$$L_0(\beta )+\lambda \sum _{j=1}^p\sum _{k=1}^K|\beta _{j,k}|$$
其中
$$L_0(\beta ):=\sum _{i=1}^N\left[ \sum _{j=1}^p\sum _{k=1}^Ky_{i,k}x_i\beta _{j,k}-\log \left( \sum _{h=1}^K\exp \left( \sum _{j=1}^px_{i,j}\beta _{j,h}\right) \right) \right] $$
当
$$y_{i,k}=\left\{ \begin{array}{ll} 1,&\ y_i=k\\ 0,&\ y_i\not =k \end{array} \right. $$
在本节中，我们将最后一项替换为 L2 范数，并最小化
$$L(\beta ):=L_0(\beta )+\lambda \sum _{j=1}^p\sqrt{\sum _{k=1}^K\beta _{j,k}²}$$
以选择用于分类的相关变量。根据第 2 章中的相同讨论，我们有
$$\begin{aligned} \frac{\partial L_0(\beta )}{\partial \beta _{j,k}}&=-\sum _{i=1}^Nx_{i,j}(y_{i,k}-\pi _{i,k})\\ \frac{\partial ² L_0(\beta )}{\partial \beta _{j,k}\partial \beta _{j',k'}}&=\sum _{i=1}^Nx_{i,j}x_{i,j'}w_{i,k,k'}\ , \end{aligned}$$
其中
$$\pi _{i,k}=\frac{\exp (x_i\beta ^{(k)})}{\sum _{h=1}^K \exp (x_i\beta ^{(h)})}$$
并且应用了(2.​12)。因为
$$w_{i,k,k'}$$
是常数，从在
$$\beta =\gamma $$
处的泰勒展开，我们推导出
$$\begin{aligned} L_0(\beta )&= L_0(\gamma )- \sum _{i=1}^N\sum _{j=1}^px_{ij}(\beta _j-\gamma _j)(y_i-\pi _i) \\&\quad +\frac{1}{2}\sum _{i=1}^N\sum _{j=1}^p\sum _{j'=1}^p x_{i,j}x_{i,j'}(\beta _j-\gamma _j)W_i(\beta _{j'}-\gamma _j')^T, \end{aligned}$$
其中
$$y_i=[y_{i,1},\ldots ,y_{i,K}]^T$$
，
$$\pi _i=[\pi _{i,1},\ldots ,\pi _{i,K}]^T$$
以及
$$W_i=(w_{i,k,k'})$$
是在
$$\beta =\gamma $$
处的常数。我们观察到 Lipschitz 常数至多为*t*，使得
$$(\beta -\gamma )W_i(\beta -\gamma )^T\le {t}\Vert \beta -\gamma \Vert ²\ ,$$
即，
$$t:=2\max _{i,k}\pi _{i,k}(1-\pi _{i,k})$$
。事实上，通过从大小为*K*、元素为
$$2\pi _{i,k}(1-\pi _{i,k}) \ (k=1,\ldots ,K)$$
的对角矩阵中减去
$$W_i=(w_{i,k,k'})$$
得到的矩阵是
$$Q_i=(q_{i,k,k'})$$
，其中
$$ q_{i,k,k'}=\left\{ \begin{array}{ll} \pi _{i,k}(1-\pi _{i,k'}),&\ k'=k\\ \pi _{i,k}\pi _{i,k'},&\ k'\not =k\\ \end{array} \right. \ , $$
并且对于每个
$$k=1,\ldots ,K$$
，有
$$q_{i,k,k}=\pi _{i,k}(1-\pi _{i,k})=\pi _{i,k}\sum _{k'\not =k}\pi _{i,k'}=\sum _{k'\not =k}|q_{i,k,k'}|$$
。因此，根据命题 3，矩阵
$$Q_i$$
是非负定的。因此，第三项的上界由凸函数给出：
$$\frac{t}{2}\sum _{i=1}^N \{\sum _{j=1}^px_{i,j}(\beta _j-\gamma _j)\}\{\sum _{j'=1}^px_{i,j'}(\beta _{j'}-\gamma _j')\}^T$$
我们将(3.16)和(3.17)应用于
$$L(\beta )=L_0(\beta )+\lambda \sum _{j=1}^p\Vert \beta _j\Vert _2$$
其中
$$\Vert \beta _j\Vert _2=\sqrt{\sum _{k=1}^K\beta _{j,k}²}$$
，我们只需要最小化
$$-\sum _{i=1}^N\sum _{j=1}^px_{i,j}(\beta _j-\gamma _j)(y_i-\pi _i)+\frac{t}{2}\sum _{i=1}^N\left\| \sum _{j=1}^px_{i,j}(\beta _j-\gamma _j)\right\| ²_2+\lambda \sum _{j=1}^p\Vert \beta _j\Vert _2\ ,$$
换句话说，最小化^(¹¹)
$$\frac{1}{2}\sum _{i=1}^N \left\| \sum _{j=1}^px_{i,j}(\beta _j-\gamma _j)-\frac{y_i-\pi _i}{t} \right\| _2²+\frac{\lambda }{t}\sum _{j=1}^p\Vert \beta _j\Vert _2$$
如果我们将第一项对
$$\beta _j$$
求导，我们得到
$$\begin{aligned} \sum _{i=1}^N\left\{ x_{i,j}²(\beta _j-\gamma _j)+x_{i,j}\sum _{h\not =j}x_{i,h}(\beta _h-\gamma _h)-x_{i,j}\frac{y_i-\pi _i}{t}\right\} =\beta _j\sum _{i=1}^Nx_{i,j}²-\sum _{i=1}^Nx_{i,j}r^{(j)}_i\ , \end{aligned}$$
其中
$$\begin{aligned} r^{(j)}_i:=\frac{y_i-\pi _i}{t}+\sum _{h=1}^px_{i,h}\gamma _h-\sum _{h\not =j}x_{i,h}\beta _h\ . \end{aligned}$$
(3.26) 因此，
$$\beta _j$$
可以表示为
$$\begin{aligned} \beta _j:= \frac{1}{\sum _{i=1}^Nx_{i,j}²}\left( 1-\frac{\lambda /t}{\Vert \sum _{i=1}^Nx_{i,j}r^{(j)}_{i}\Vert _2}\right) _+\sum _{i=1}^Nx_{i,j}r^{(j)}_{i}\ . \end{aligned}$$
(3.27) 我们假设在每一步中，一个参数从
$$\gamma _1,\ldots ,\gamma _p$$
更新到
$$\beta _1,\ldots ,\beta _p$$
，并构建如下过程：对
$$j=1,\ldots ,p$$
重复(3.26)和(3.27)。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fign_HTML.png](img/499043_1_En_3_Fign_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig7_HTML.png](img/499043_1_En_3_Fig7_HTML.png)

图 3.7

对于 Fisher 的鸢尾花数据，我们观察了系数随
$$\lambda $$
的变化（示例 33）。相同的颜色表示相同的变量，每个变量由
$$K=3$$
个系数组成。我们发现花萼长度起着重要作用



示例 33 对于 Fisher 鸢尾花数据集，我们绘制了 `$\beta$` 随 `$\lambda$` 变化的图形（图 3.7）。相同颜色表示相同变量，每个变量包含 `$K=3$` 个系数。我们发现花萼长度起着重要作用。代码如下。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figo_HTML.png](img/499043_1_En_3_Figo_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figp_HTML.png](img/499043_1_En_3_Figp_HTML.png)

## 3.8 广义可加模型的 Group Lasso

我们再次考虑示例 26。我们预先准备基函数 `$\Phi _{j,k}: {\mathbb R}^{p}\rightarrow {\mathbb R}\ (j=1,\ldots ,p_k,\ k=1,\ldots ,K)$`。从观测值 `$X\in {\mathbb R}^{N\times p}$`，`$y\in {\mathbb R}^N$` 中，我们寻找 `$\theta _{j,k}\ (j=1,\ldots ,p_k)$`，使得残差 `$y-\sum _{h\not =k}f_h(X) \in {\mathbb R}^N$` 与

$$
f_k(X; \theta _k)=\sum _{j=1}^{p_k}\theta _{j,k}\Phi _{j,k}(X)
$$

之间的平方误差最小，其中 `$k=1,\ldots ,K$`。我们对 `$k=1,\ldots ,K$` 循环重复此过程直至收敛。

以这种方式估计函数 *f* 被称为回拟法（backfitting）（Hastie-Tibshirani, 1990）。为了引入 Lasso，我们将其表述如下（Ravikumar *et al.*, 2009）。对于 `$\lambda >0$`，如果我们写

$$
\begin{aligned}
L&:=\frac{1}{2}\Vert y-\sum _{k=1}^Kf_k(X)\Vert ²+\lambda \sum _{k=1}^K\Vert \theta _k\Vert _2\nonumber \\
&=\frac{1}{2}\sum _{i=1}^N\{y_i-\sum _{j=1}^{p_k}\sum _{k=1}^K \Phi _{j,k}(x_i)\theta _{j,k}\}²+\lambda \sum _{k=1}^K\Vert \theta _k\Vert _2
\end{aligned}
$$

(3.28)

并且 `$z_{i,k}:=[\Phi _{1,k}(x_i),\ldots , \Phi _{p_k,k}(x_i)]$`，那么 (3.28) 与 (3.1) 一致。

示例 34 从观测值 `$(x_1,y_1),\ldots ,(x_N,y_N)\in {\mathbb R}\times {\mathbb R}$` 中，我们将 `$y_i$` 对 `$f_1(x_i)+f_2(x_i)$` 进行回归。设定

$$
\begin{aligned}
f_1(x;\alpha ,\beta )&=\alpha +\beta x\\
f_2(x;p,q,r)&=p\cos x+q\cos 2x+r\cos 3x
\end{aligned}
$$

以及 `$J=2$`，`$p_1=2$`，和 `$p_2=3$`，由

$$
z_1=\left[ \begin{array}{c@{\quad }c} 1&{}x_1\\ \vdots &{}\vdots \\ 1&{}x_N \end{array} \right] ,\ z_2=\left[ \begin{array}{c@{\quad }c@{\quad }c} \cos x_1&{}\cos 2x_1&{}\cos 3x_1\\ \vdots &{}\vdots &{}\vdots \\ \cos x_N&{}\cos 2x_N&{}\cos 2x_N\\ \end{array} \right] \ ,
$$

我们寻求获得 `$\theta _1=[\alpha ,\beta ]^T,\ \theta _2=[p,q,r]^T$`。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Fig8_HTML.png](img/499043_1_En_3_Fig8_HTML.png)

图 3.8

将 `$y=f(x)$` 表示为 `$f_1(x),f_2(x)$` 输出之和。我们获得了每个 `$\lambda$` 对应的 `$1,x,\cos x,\cos 2x,\cos 3x$` 的系数（左图），并绘制了系数已获得的函数 `$f_1(x),f_2(x)$`（右图）。

为此，我们编写了以下程序，并获得了如图 3.8 左图所示的系数。然后我们将函数 *f*(*x*) 分解为 `$f_1(x)$` 和 `$f_2(x)$`（图 3.8 右图）。

![../images/499043_1_En_3_Chapter/499043_1_En_3_Figq_HTML.png](img/499043_1_En_3_Figq_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figr_HTML.png](img/499043_1_En_3_Figr_HTML.png)
![../images/499043_1_En_3_Chapter/499043_1_En_3_Figs_HTML.png](img/499043_1_En_3_Figs_HTML.png)

脚注
1
2
3
4

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2021
J. Suzuki
《基于数学与 Python 的稀疏估计》
[`doi.org/10.1007/978-981-16-1438-5_4`](https://doi.org/10.1007/978-981-16-1438-5_4)

# 4. Fused Lasso



Joe Suzuki^(1  )(1)日本大阪府丰中市大阪大学工程科学研究生院 Joe Suzuki 邮箱：j-suzuki@sigmath.es.osaka-u.ac.jpFused Lasso 是寻找最小化以下目标的 $\theta _1,\ldots ,\theta _N$ 的问题：
$$
\begin{aligned} \frac{1}{2}\sum _{i=1}^N(y_i-\theta _i)²+\lambda \sum _{i=1}^{N-1}|\theta _i-\theta _{i+1}| \end{aligned}
$$
(4.1)
给定观测值 $y_1,\ldots ,y_N$ 和常数 $\lambda >0$。输出 $\theta _1,\ldots ,\theta _N$ 分别接近 $y_1,\ldots ,y_N$，并且如果 $y_i,y_{i+1}$ 的值接近，则 $\theta _i,\theta _{i+1}$ 具有相同的值（图 4.1）。然后，对于 $i=1,\ldots ,N-1$，$\lambda >0$ 的值越大，对 $\theta _i\not =\theta _{i+1}$ 的惩罚就越大，这意味着 $\theta _i=\theta _{i+1}$ 更有可能；特别是，$y_i,y_{i+1}$ 接近。如果 $\lambda$ 无限大，我们有 $\theta _1=\cdots =\theta _N$。我们将公式扩展为寻找最小化以下目标的 $\theta _1,\ldots ,\theta _N$：
$$
\begin{aligned} \frac{1}{2}\sum _{i=1}^N(y_i-\theta _i)²+ \mu \sum _{i=1}^N|\theta _i| +\lambda \sum _{i=1}^{N-1}|\theta _i-\theta _{i+1}| \end{aligned}
$$
(4.2)
对于给定的 $\mu ,\lambda \ge 0$（稀疏融合 Lasso）。扩展设置同时惩罚 $\theta _i$ 的大小以及差值 $\theta _i-\theta _{i+1}$。另一个扩展是观测值 $y_1,\ldots ,y_N$ 可能处于 $p\ge 1$ 维空间中，其中差值 $\theta _i-\theta _{i+1}$ 通过（$p$ 维）$L2$ 范数进行评估。

## 4.1 融合 Lasso 的应用

在查看融合 Lasso 过程的内部之前，我们概述其应用并直观地理解其概念。

**示例 35**

我们通过融合 Lasso 分析比较基因组杂交（CGH）数据。

https://web.stanford.edu/ hastie/StatLearnSparsity_files/DATA/cgh.html

CGH 是一种分子细胞遗传学方法，用于分析测试样本 DNA 中相对于倍性的拷贝数变异（CNV），并与未培养细胞的参考样本进行比较。我们使 CNV 在 $\lambda =0.1,1,10,100$ 时平滑（图 4.2）。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figa_HTML.png](img/499043_1_En_4_Figa_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig1_HTML.png](img/499043_1_En_4_Fig1_HTML.png)

**图 4.1**

融合 Lasso。如果维度为一，相邻观测值 $y_i$ 接近，并且它们共享相同的 $\theta _i$，例如上面的 $\{y_2,y_3,y_4\}$ 和 $\{y_5,y_6\}$。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig2_HTML.png](img/499043_1_En_4_Fig2_HTML.png)

**图 4.2**

示例 35 的执行。应用融合 Lasso，我们使 CGH 数据平滑。对于第一个图，我们绘制所有基因的 CGH 平滑结果，对于下面的三个图，我们绘制前五十个基因的平滑结果，其中 $\lambda =0.1,1,10$。我们观察到，$\lambda$ 越大，生成的线越平滑（越不敏感）。



对于多维情况，令 `V={1,2,...,N}` 和 `E`（`{{i,j}|i,j∈V, i≠j}` 的子集）分别为顶点集和边集，并假设 `y_i` 位于顶点 `i`。我们将融合 Lasso 问题表述为最小化以下量
```
(1/2)∑_{i=1}^N(y_i−θ_i)²+λ∑_{\{i,j\}∈E}|θ_i−θ_j|
```
(4.3)，其中给定 `λ≥0`。我们考虑一对 `i,j∈V`（满足 `{i,j}∈E`）是否通过融合 Lasso 过程相连。如果边在一维中相连，则是原始的融合 Lasso。

**示例 36**
以 2020 年在日本传播的新型冠状病毒为例，展示了截至 2020 年 6 月 9 日各都道府县的感染人数。首先，考虑当都道府县彼此相邻时融合 Lasso 的连通性。对于 `λ=50`，我们观察到感染人数的差异，但对于 `λ=150` 或更高，仅强调了疫情扩散的地区，如东京和北海道。在程序中，从邻接矩阵（如果都道府县 `i`、`j` 相邻则为 1，否则为 0）开始，列数为 47，并在每一行生成一个具有相邻边数量的矩阵 `D`，其中相邻都道府县之一的值为 1，另一个的值为 `-1`（多维融合 Lasso 在第 4.4 节中有详细描述）。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figb_HTML.png](img/499043_1_En_4_Figb_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figc_HTML.png](img/499043_1_En_4_Figc_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figd_HTML.png](img/499043_1_En_4_Figd_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fige_HTML.png](img/499043_1_En_4_Fige_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig3_HTML.png](img/499043_1_En_4_Fig3_HTML.png)

**图 4.3**
示例 36 的执行结果。以颜色显示了 2020 年截至 6 月 9 日的新型冠状病毒感染人数。当 `λ=150`（右图）时，可以观察到少数地区之间的差异，例如东京和北海道，这些地区在 4 月宣布的紧急状态持续时间比其他都道府县更长。然而，当 `λ=50`（左图）时，可以观察到较小的差异。

**示例 37**
融合 Lasso 不仅可以显示变量邻接之间的差异，还可以显示二阶差分 `θ_i −2θ_{i+1}+ θ_{i+2}`、三阶差分 `θ_i−3θ_{i+1} + 3θ_{i+2}−θ_{i+3}` 等。可以在多个层次引入差异，这称为趋势滤波（图 4.4）。

我们通过阶数 `k=1,2,3,4` 的趋势滤波，对添加了噪声的 `sinθ`（`0≤θ≤2π`）数据进行平滑处理。此输出显示在图 4.3 中。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figf_HTML.png](img/499043_1_En_4_Figf_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figg_HTML.png](img/499043_1_En_4_Figg_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figh_HTML.png](img/499043_1_En_4_Figh_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig4_HTML.png](img/499043_1_En_4_Fig4_HTML.png)

**图 4.4**
示例 37 的执行结果（趋势滤波过程的输出），其中阶数 `k` 越高，曲线的自由度越多，曲线越容易跟随数据。

## 4.2 通过动态规划求解融合 Lasso

有几种方法可以求解融合 Lasso 问题。

我们考虑基于动态规划 [14] 的解法。



为了找到使 (4.1) 最小化的 `$\theta _1,\ldots ,\theta _N$`，我们得到关于 `$\theta _1$` 的条件，从而获得最优的 `$\theta _2,\ldots ,\theta _N$`。在这种情况下，我们需要最小化 `$h_1(\theta _1,\theta _2):=\frac{1}{2}(y_1-\theta _1)²+\lambda |\theta _2-\theta _1|$`，但 `$\theta _2$` 仍然存在。那么，当 `$\theta _2$` 的值已知时，`$\theta _1$` 的值为
```
\hat{\theta }_1(\theta _2) = \left\{ \begin{array}{ll} y_1-\lambda ,&{}\ y_1> \theta _2+\lambda \\ \theta _2,&{}\ |y_1-\theta _2| \le \lambda \\ y_1+\lambda ,&{}\ y_1< \theta _2-\lambda \\ \end{array} \right. \ .
```
关于 `$\theta _2$` 的最优条件是使以下表达式最小化
```
\frac{1}{2}(y_1-\theta _1)²+\frac{1}{2}(y_2-\theta _2)² +\lambda |\theta _2-\theta _1| +\lambda |\theta _3-\theta _2|\ .
```
然后，变量 `$\theta _1,\theta _3$` 仍然存在，但如果我们用 `$\hat{\theta }_1(\theta _2)$` 替换 `$\theta _1$`，那么当已知 `$\theta _3$` 时，使以下表达式最小化的 `$\theta _2$` 的值，即 `$\hat{\theta }_2(\theta _3)$`
```
h_2(\hat{\theta }_1(\theta _2),\theta _2,\theta _3):= \frac{1}{2}(y_1-\hat{\theta }_1(\theta _2))²+\frac{1}{2}(y_2-\theta _2)² +\lambda |\theta _2-\hat{\theta }_1(\theta _2)| +\lambda |\theta _3-\theta _2|
```
可以表示为 `$\theta _3$` 的函数。由于 `$\hat{\theta }_1(\theta _2)$` 可以通过 `$\theta _3$` 的函数 `$\hat{\theta }_2(\theta _3)$` 来表示，我们将其写为 `$\hat{\theta }_1(\theta _3)$`。如果我们继续这个过程，那么 `$\hat{\theta }_1(\theta _N),\ldots ,\hat{\theta }_{N-1}(\theta _N)$` 将作为 `$\theta _N$` 的函数被获得。如果我们将它们代入 (4.1)，那么问题就简化为最小化以下表达式
```
\begin{aligned}&h_{N}(\hat{\theta }_1(\theta _N),\ldots ,\hat{\theta }_{N-1}(\theta _N),\theta _N, \theta _N) \nonumber \\&:= \frac{1}{2}\sum _{i=1}^{N-1}(y_i-\hat{\theta }_i(\theta _N))²+\frac{1}{2}(y_N-\theta _N)² +\lambda \sum _{i=1}^{N-2}|\hat{\theta }_i(\theta _N)-\hat{\theta }_{i+1}(\theta _N)|+ \lambda |\hat{\theta }_{N-1}(\theta _N)-\theta _N| \end{aligned}
```
(4.4) 关于 `$\theta _N$`。假设我们已经成功获得了 (4.4) 的最优解 `$\theta _N=\theta _N^*$`。那么，`$\theta ^*_{N-1}:=\hat{\theta }_{N-1}(\theta ^*_N)$` 从 `$\theta ^*_{N}$` 的值获得，`$\theta ^*_{N-2}=\hat{\theta }_{N-2}(\theta ^*_{N-1})$` 从 `$\theta ^*_{N-1}$` 获得，依此类推，以获得使 (4.1) 最小化的 `$\theta ^*_1,\ldots ,\theta ^*_N$`。我们推迟求解关于 `$\theta _1,\ldots ,\theta _{N-1}$` 的方程，而是在获得解 `$\theta _N=\theta _N^*$` 之后，首先反向求解 `$\theta _{N-1}=\theta ^*_{N-1},\ldots ,\theta _{1}=\theta ^*_1$`。这种通用策略称为动态规划。

除了 `$i=1$` 的情况外，找到函数 `$\hat{\theta }_i(\theta _{i+1})$` 似乎并不容易。然而，存在 `$L_i,U_i$`，`$i=1,\ldots ,N-1$`，使得
```
\hat{\theta }_i(\theta _{i+1})=\left\{ \begin{array}{ll} L_i,&{}\theta _{i+1}<L_i\\ \theta _{i+1},&{}L_i\le \theta _{i+1}\le U_i\\ U_i,&{}U_i<\theta _{i+1}\\ \end{array} \right. \ .
```
在实际过程中，我们以反向方式找到 `$\theta _N$` 的最优值 `$\theta _N^*$` 以及剩余的 `$\theta _i^*=\hat{\theta }_i(\theta _{i+1}^*)$`，`$i=N-1,\ldots ,1$`。详情请参见附录。根据该过程，我们有以下命题。

**命题 10**

(Johnson [14]) 通过动态规划计算融合 Lasso 的算法在 `O(N)` 时间内完成。

基于上述讨论，我们构建一个计算融合 Lasso 的函数。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figi_HTML.png](img/499043_1_En_4_Figi_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figj_HTML.png](img/499043_1_En_4_Figj_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figk_HTML.png](img/499043_1_En_4_Figk_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figl_HTML.png](img/499043_1_En_4_Figl_HTML.png)

我们还考虑最小化 (4.2) 而不是 (4.1)（稀疏融合 Lasso），这不仅平滑相邻数据，还对 `$\theta _1,\ldots ,\theta _N$` 进行正则化以抑制其大小。



实际上，我们通常考虑 `μ = 0` 时的融合 Lasso。虽然这主要是因为我们并不关心 `θ = [θ₁, ..., θₙ]` 的大小，但我们还有另一个合理的动机：扩展设置下的解可以从非扩展设置下的解得到。

### 命题 11

（Friedman 等人 [10]）设 `θ(0)` 是 `μ = 0` 时的解 `θ ∈ ℝⁿ`。那么，`μ > 0` 时的解 `θ = θ(μ)` 由 `Sₙᵤ(θ(0))` 给出，其中 `Sₙᵤ: ℝⁿ → ℝⁿ` 的第 `i = 1, ..., N` 个元素是 `Sᵤ(zᵢ)`，其中 `z = [z₁, ..., zₙ]ᵀ`（参见 (1.11)）。

证明见附录。

## 4.3 LARS

为了理解下一节介绍的 Lasso 对偶算法，我们考虑一种称为 LARS（最小角回归；Efron 等人 [9]）的稀疏估计处理方法。LARS 是一种稀疏估计算法，它执行与 Lasso 相同的处理，但由于其计算量对于变量数 `p` 是 `O(p²)`，因此实践中通常使用 Lasso。然而，LARS 执行与 Lasso 类似的处理，易于理论分析，并且据说富有启发性。

在线性 Lasso 中，我们确定最大的 `λ`，使得至少一个系数非零。那么，这样的 `λ` 是变量 `j₁` 的 `⟨x⁽ʲ¹⁾, y⟩` 的最大绝对值 `λ₁`，如果平方损失 `‖y - Xβ‖²`（第一项）没有除以 `N`，其中 `x⁽ʲ¹⁾` 是 `X ∈ ℝⁿˣᵖ` 的第 `j` 列，`y ∈ ℝⁿ`。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig5_HTML.png](img/499043_1_En_4_Fig5_HTML.png)

**图 4.5**

LARS：`Δₖ` 包含 `k` 个非零元素和 `p - k` 个零元素，定义了分段线性向量 `β(λ) = βₖ₋₁ + (λₖ - λ)Δₖ₋₁`，给定 `β(λₖ) = βₖ₋₁`。

LARS 定义了一个分段线性向量 `β(λ)`（图 4.5）：假设我们已经获得了 `λ₁, ..., λₖ`，`β₀ = 0, β₁, ..., βₖ₋₁`，以及 `S = {j₁, ..., jₖ}`，其中 `k ≥ 1`。那么，

1.  定义 `Δₖ`，使得前 `k` 个元素非零，其余 `p - k` 个元素为零。

2.  定义
    ```
    β(λ) = βₖ₋₁ + (λₖ - λ)Δₖ
    ```
    (4.5) 以及
    ```
    r(λ) = y - Xβ(λ)
    ```
    (4.6)，其中 `λ ≤ λₖ`。

3.  寻找最大的 `λₖ₊₁ ≤ λₖ` 和 `jₖ₊₁ ∉ S`，使得 `⟨x⁽ʲᵏ⁺¹⁾, r(λₖ₊₁)⟩` 的绝对值为 `λₖ₊₁`，并将 `jₖ` 加入活动集 `S`。

4.  将 `β(λ)` 和 `r(λ)` 的范围限制为 `λₖ₊₁ ≤ λ`，并定义 `βₖ := β(λₖ₊₁)`。

注意，对于第三步，如果我们定义 `uⱼ := ⟨xⱼ, rₖ - λₖXΔₖ⟩` 和 `vⱼ := ⟨xⱼ, XΔₖ₋₁⟩`，其中 `rₖ := y - Xβₖ₋₁`，我们选择 `j ∉ S` 中最大的 `tⱼ := uⱼ / (vⱼ ± 1)` 作为 `λₖ₊₁`。



如果我们选择
$$\Delta _{k}:=\left[ \begin{array}{c} (X_\mathcal{S}^TX_\mathcal{S})^{-1}X_\mathcal{S}^Tr_{k}/\lambda _{k}\\ 0 \end{array} \right] \ , $$
那么对于
$$\lambda \le \lambda _k$$
，其中
$$k=1,\ldots ,p$$
，我们有
$$\langle x^{(j_k)}, y\rangle =\lambda $$
，这里
$$X_\mathcal{S}\in {\mathbb R}^{N\times k}$$
是*X*的子矩阵，由满足
$$j\in \mathcal{S}$$
的
$$x^{(j)}$$
组成。

事实上，根据式(4.6)，如果我们定义
$$H_\mathcal{S}:=X_\mathcal{S}(X_\mathcal{S}^TX_\mathcal{S})^{-1}X_\mathcal{S}^T$$
，那么我们有
$$r(\lambda )=r_{k}-\left( 1-\frac{\lambda }{\lambda _{k}}\right) H_\mathcal{S}r_{k}=(I-H_\mathcal{S})r_{k}+\frac{\lambda }{\lambda _{k}}H_\mathcal{S}r_{k}\ $$
成立。此外，根据
$$\langle x^{(j)},r_{k}\rangle =\pm \lambda _{k}$$
和
$$(x^{(j)})^TH_\mathcal{S}=(H_\mathcal{S}x^{(j)})^T=(x^{(j)})^T$$
，我们有
$$\langle x^{(j)},r(\lambda )\rangle =\langle x^{(j)},(I-H_\mathcal{S})r_{k}+\frac{\lambda }{\lambda _{k}}H_\mathcal{S}r_{k}\rangle =0+ \frac{\lambda }{\lambda _{k}}\langle x^{(j)},r_{k}\rangle =\pm \lambda \ .$$
换句话说，在 LARS 算法中，一旦某个变量加入活跃集，它们将保持相同的关系
$$\langle x^{(j)},r(\lambda )\rangle =\pm \lambda $$
，直到
$$\lambda =0$$
。

例如，在 Python 中，我们可以构建以下过程。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figm_HTML.png](img/499043_1_En_4_Figm_HTML.png)

**示例 38**

我们将 LARS 应用于美国犯罪数据，该数据在第 1 章中曾用于 Lasso 分析。尽管
$$\lambda $$
的尺度不同，但它们具有相似的形状（图 4.6）。该图通过上述函数和以下过程显示。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Fign_HTML.png](img/499043_1_En_4_Fign_HTML.png)

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figo_HTML.png](img/499043_1_En_4_Figo_HTML.png)

![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig6_HTML.png](img/499043_1_En_4_Fig6_HTML.png)

**图 4.6**

我们将 LARS 应用于美国犯罪数据，观察到它们具有相似的形状

## 4.4 对偶 Lasso 问题与广义 Lasso

在本节中，我们以不同于基于动态规划的方法来求解融合 Lasso。尽管该方法对*N*个观测值需要
$$O(N²)$$
的时间，但它可以解决更一般的融合 Lasso 问题。首先，我们引入对偶 Lasso 问题的概念[29]。



**示例 39**
给定观测值 $X\in {\mathbb R}^{N\times p}$，$y\in {\mathbb R}^N$，以及参数 $\lambda >0$，我们寻找使下式最小化的 $\beta \in {\mathbb R}^p$：
$$
\begin{aligned} \frac{1}{2}\Vert y-X\beta \Vert ²_2+\lambda \Vert \beta \Vert _1 \end{aligned}
$$
(4.7)（线性回归 Lasso），其中第一项未除以 $N$（可认为 $N$ 包含在 $\lambda$ 中），即最小化
$$
\frac{1}{2}\Vert r\Vert ²_2+\lambda \Vert \beta \Vert _1
$$
其中 $r:=y-X\beta$。此外，若将 $\alpha \in {\mathbb R}^N$ 视为拉格朗日系数向量，则问题转化为最小化
$$
L(\beta ,r,\alpha ):=\frac{1}{2}\Vert r\Vert ²_2+\lambda \Vert \beta \Vert _1-\alpha ^T(r-y+X\beta )
$$
关于 $\beta ,r$。因此，若我们关于 $\beta ,r$ 最小化该式，则有
$$
\begin{aligned} \min _{\beta \in {\mathbb R}^p}\{-\alpha ^TX\beta +\lambda \Vert \beta \Vert _1\}&= \left\{ \begin{array}{ll} 0,&{}\ \Vert X^T\alpha \Vert _\infty \le \lambda \\ -\infty ,&{}\ \mathrm{otherwise} \end{array} \right. \\ \min _r\left\{ \frac{1}{2}\Vert r\Vert _2²-\alpha ^Tr\right\}&=-\frac{1}{2}\alpha ^T\alpha \ , \end{aligned}
$$
其中 $\Vert X^T\alpha \Vert _\infty$ 是 $|x_j^T\alpha |$ 的最大值，$x_j$ 是 $X$ 的第 $j$ 列。因此，关于 $\beta ,r$ 最小化 (4.7) 与在约束 $\Vert X^T\alpha \Vert _\infty \le \lambda$ 下最大化
$$
\begin{aligned} \frac{1}{2}\{\Vert y\Vert _2²-\Vert y-\alpha \Vert _2²\} \end{aligned}
$$
(4.8)（即最小化 $\frac{1}{2}\Vert y-\alpha \Vert _2²$）是等价的。下文将前者称为原问题，后者称为对偶问题。

该对偶问题涉及选择 $\alpha$ 值，使其满足 $\Vert X^T\alpha \Vert _\infty \le \lambda$（$\alpha$ 被由 $p$ 对平行面组成的多面体包围），并最小化与 $y$ 的距离。

融合 Lasso 给出了一个例子。对于 $y_1,\ldots ,y_N\in {\mathbb R}$ 和 $\lambda >0$，我们希望最小化
$$
\begin{aligned} \frac{1}{2}\Vert y-\theta \Vert ²_2+\lambda \Vert D\theta \Vert _1\ , \end{aligned}
$$
(4.9) 其中 $D=(D_{i,j})\in {\mathbb R}^{(N-1)\times N}$ 定义为
$$
\begin{aligned} D_{i,j}= \left\{ \begin{array}{ll} 1,&{}\ j=i \\ -1,&{}\ j=i+1\\ 0,&{}\ \mathrm{otherwise} \end{array} \right. \end{aligned}
$$
(4.10) 对于 $i=1,\ldots ,N-1$。

同样的思想不仅适用于一维融合 Lasso，也适用于趋势滤波
$$
\displaystyle \frac{1}{2}\sum _{i=1}^N (y_i-\theta _i)²+\sum _{i=1}^{N-2}|\theta _{i}-2\theta _{i+1}+\theta _{i+2}|
$$
及其扩展
$$
\begin{aligned} \displaystyle \frac{1}{2}\sum _{i=1}^N (y_i-\theta _i)²+\sum _{i=1}^{N-2} \left| \frac{\theta _{i+2}-\theta _{i+1}}{x_{i+2}-x_{i+1}}-\frac{\theta _{i+1}-\theta _{i}}{x_{i+1}-x_{i}}\right| \end{aligned}
$$
(4.11) 通过将 $D$ 修改为 $D\in {\mathbb R}^{(N-2)\times N}$，其中
$$
\begin{aligned} D_{i,j}= \left\{ \begin{array}{ll} 1,&{}\ j=i \\ -2,&{}\ j=i+1\\ 1,&{}\ j=i+2\\ 0,&{}\ \mathrm{otherwise} \end{array} \right. \ ,\ D_{i,j}= \left\{ \begin{array}{ll} \displaystyle \frac{1}{x_{i+1}-x_i},&{}\ j=i \\ \displaystyle -\frac{1}{x_{i+1}-x_i}+\frac{1}{x_{i+2}-x_{i+1}},&{}\ j=i+1 \\ \displaystyle -\frac{1}{x_{i+2}-x_{i+1}},&{}\ j=i+2 \\ 0,&{}\ \mathrm{otherwise} \end{array} \right. \ . \end{aligned}
$$
(4.12) 此外，对于多维情况，如果 (4.3) 中的边由 $m$ 个元素 $\{i_1,j_1\},\ldots ,\{i_m,j_m\}$ 组成，那么我们可以构造矩阵 $D\in {\mathbb R}^{m\times N}$，使得对于 $k=1,\ldots ,m$，有 $D_{k,i_k}=1$，$D_{k,j_k}=-1$（其中 $1\le i_k<j_k\le N$），其余 $N-2$ 个元素为零。

**示例 40**
我们将融合 Lasso 问题转化为其对偶形式来求解。若令 $D\in {\mathbb R}^{m\times p}$ 且 $\gamma =D\theta$，则 (4.9) 变为关于 $\theta \in {\mathbb R}^{p}$ 最小化
$$
\frac{1}{2}\Vert y-\theta \Vert _2²+\lambda \Vert \gamma \Vert _1
$$
若引入拉格朗日乘子 $\alpha$，则有
$$
\frac{1}{2}\Vert y-\theta \Vert _2²+\lambda \Vert \gamma \Vert _1+\alpha ^T(D\theta -\gamma )\ .
$$
若通过 $\theta ,\gamma$ 最小化此式，则有
$$
\begin{aligned} \min _\theta \left\{ \frac{1}{2}\Vert y-\theta \Vert _2²+\alpha ^TD\theta \right\}&=\frac{1}{2}\Vert y-D^T\alpha \Vert _2²-\Vert y\Vert ²_2 \\ \min _\gamma \{\lambda \Vert \gamma \Vert _1-\alpha ^T\gamma \}&= \left\{ \begin{array}{ll} 0,&{}\ \Vert \alpha \Vert _\infty \le \lambda \\ -\infty ,&{}\ \mathrm{otherwise} \end{array} \right. \nonumber . \end{aligned}
$$
(4.13) 因此，对偶问题是在约束 $\Vert \alpha \Vert _\infty \le \lambda$ 下最小化 $\frac{1}{2}\Vert y-D^T\alpha \Vert _2²$。若我们得到 $\alpha$ 的解 $\hat{\alpha}$，则通过将 $\hat{\alpha}$ 代入 (4.13) 左侧待最小化的表达式，并对 $\theta$ 求导，可得 $\hat{\theta }=y-D^T\hat{\alpha }$，从而得到 $\theta$ 的值。



广义 Lasso 的原始问题和对偶问题可以扩展如下：

命题 12
对于 `X \in \mathbb{R}^{N \times p}`，`y \in \mathbb{R}^N`，以及 `D \in \mathbb{R}^{m \times p} \ (m \ge 1)`，如果原始问题涉及寻找使以下表达式最小化的 `\beta \in \mathbb{R}^p`：
```
\frac{1}{2}\Vert y-X\beta \Vert ²_2+\lambda \Vert D\beta \Vert _1
```
(4.14)
那么对偶问题涉及寻找使以下表达式最小化的 `\alpha \in \mathbb{R}^m`：
```
\frac{1}{2}\Vert X(X^TX)^{-1}X^Ty-X(X^TX)^{-1}X^TD^T\alpha \Vert ²_2
```
(4.15)
约束条件为 `\Vert \alpha \Vert _\infty \le \lambda`，其中我们假设 `X^TX` 是非奇异的。如果我们得到 `\alpha` 的解 `\hat{\alpha}`，那么 `\beta` 可以通过 `\hat{\beta}=(X^TX)^{-1} (X^Ty-D^T\hat{\alpha})` 获得。

证明过程请参见附录。

我们考虑通过路径算法（Tibshirani and Taylor 2013）来求解这些问题。该算法求解广义 Lasso 的对偶问题，并使得 CRAN 包 `genlasso` 在第一部分中得以执行。

为简化起见，我们假设 (4.15) 中的 `X` 是单位矩阵，且 `DD^T` 是非奇异的。那么，对于每个 `\lambda \ge 0`，我们考虑寻找使以下表达式最小化的 `\alpha` 值的算法：
```
\frac{1}{2}\Vert y-D^T\alpha \Vert ²_2
```
(4.16)
约束条件为 `\Vert \alpha \Vert _\infty \le \lambda`。

为此，我们注意到以下数学性质。

命题 13
(Tibshirani and Taylor 2013) 如果 `\mathbb{R}^{m \times p}` 满足
```
(DD^T)_{i,i}\ge \sum _{j\not =i}|(DD^T)_{i,j}| \quad (i,j=1,\ldots ,m)
```
(4.17)
那么我们有
```
\Vert \alpha _i(\lambda )\Vert _\infty =\lambda \quad \Longrightarrow \quad \Vert \alpha _i(\lambda ')\Vert _\infty =\lambda '\ ,\ \lambda '<\lambda
```
(4.18)

证明过程请参阅论文 (Tibshirani and Taylor [29])。

对于每个 `\lambda`，解 `\hat{\alpha}(\lambda)` 的每个元素最多为 `\lambda`。路径算法利用了命题 13。条件 (4.17) 对于 (4.10) 中的普通融合 Lasso 是成立的，但对于 (4.12) 则不成立。然而，原始论文考虑了一种推广方法来处理这种情况，并且 `genlasso` 包实现了这一思想。本书仅考虑矩阵 `D` 满足 (4.17) 的情况。



首先，令 $\lambda _1$ 和 $i_1$ 分别为最小二乘解 $\hat{\alpha }^{(1)}$（来自 (4.16)）中元素的绝对值最大值及其对应的元素索引 $i$。我们为 $k=2,\ldots ,m$ 定义序列 $\{\lambda _k\}, \{i_k\}, \{s_k\}$ 如下：对于 $\mathcal{S}:=\{i_1,\ldots ,i_{k-1}\}$，令 $\lambda _{k}$ 和 $i_{k}=i$ 分别为 $\alpha _{-\mathcal{S}}$ 中元素的绝对值最大值及其对应的元素索引 $i\not \in \mathcal{S}$，其中 $\alpha _{-\mathcal{S}}$ 使得下式最小化：
$$
\begin{aligned} \frac{1}{2}\Vert y-\lambda D_\mathcal{S}^Ts-D_{-\mathcal{S}}^T\alpha _{-\mathcal{S}}\Vert _2²\ . \end{aligned}
$$
(4.19)
若 $\hat{\alpha }_{i_k}=\lambda _k$，则 $s_{i_k}=1$；否则 $s_{i_k}=-1$。此处，$D_\mathcal{S}\in {\mathbb R}^{k\times p},\ \alpha _\mathcal{S}\in {\mathbb R}^k$ 由 $D,\alpha$ 中对应于 $\mathcal S$ 的行组成，而 $D_{-\mathcal{S}}\in {\mathbb R}^{(m-k)\times p},\ \alpha _{-\mathcal{S}}\in {\mathbb R}^{m-k}$ 由 $D,\alpha$ 的其余行组成。

若我们对 (4.19) 关于 $\alpha _{-\mathcal{S}}$ 求导以使其最小化，则有
$$
\begin{aligned} \alpha _k(\lambda ):=\{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}(y-\lambda D_\mathcal{S}^Ts)\ . \end{aligned}
$$
(4.20)
我们令 $a_i-\lambda b_i$ 为 (4.20) 右侧的第 $i\not \in {\mathcal{S}}$ 个元素，$\lambda _{k}$ 为满足 $a_i-\lambda b_i=\pm \lambda$ 的 $\lambda$ 值，$i_{k}$ 为对应的 $i$。若 $a_i-\lambda _{k}b_i=\lambda _{k}$，则 $s_{k}=1$；否则 $s_{k}=-1$。若令
$$
t_i:=\frac{a_i}{b_i\pm 1}=\frac{\text {the } i \text {th element of } \{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}y}{ \text {the } i \text {th element of} \{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}D_\mathcal{S}^Ts \pm 1}\ ,
$$
则最大值及其对应的 $i$ 分别为 $\lambda _{k}$ 和 $i_{k}$，其中 $\hat{\alpha }(\lambda _{k})_{i_{k}}$ 的符号为 $s_{k}$。然后，我们将 $i_k$ 加入 $\mathcal S$。对于 $j\not \in \mathcal{S}$，我们可以从 (4.20) 计算 $\alpha _k(\lambda _k)$。对于 $j\in \mathcal{S}$，我们有 $\alpha _k(\lambda _k)=\lambda _k$。

例如，我们可以构建以下流程。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figp_HTML.png](img/499043_1_En_4_Figp_HTML.png)

若在函数 `k_order` 中设置 $k=1$，我们得到对应于普通（一维）融合 Lasso 的矩阵 $D$。

此外，原始问题的解可通过下式获得：
$$
\hat{\beta }(\lambda )=y-D^T\hat{\alpha }(\lambda )
$$

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figq_HTML.png](img/499043_1_En_4_Figq_HTML.png)

**示例 41**
使用上述引入的路径算法，我们绘制了对偶/原始问题的系数 ${\alpha }(\lambda )$/$\hat{\beta }(\lambda )$ 随 $\lambda$（横轴）变化的图形。（图 4.7）。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figr_HTML.png](img/499043_1_En_4_Figr_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figs_HTML.png](img/499043_1_En_4_Figs_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figt_HTML.png](img/499043_1_En_4_Figt_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figu_HTML.png](img/499043_1_En_4_Figu_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig7_HTML.png](img/499043_1_En_4_Fig7_HTML.png)

**图 4.7**
示例 41 的执行：对偶（左）和原始（右）问题在 $p=8$ 和 $m=7$ 时的解路径。我们为矩阵 $D$ 选择了一维融合 Lasso。在两条路径中，随着 $\lambda$ 减小，解路径合并。对偶和原始问题的解 $\alpha \in {\mathbb R}^m$ 和 $\beta \in {\mathbb R}^p$ 分别由七种和八种颜色的线条表示。



我们现在考虑一般问题（4.15），其中包含设计矩阵 `X \in \mathbb{R}^{N \times p}`，其秩为 `p`，且矩阵 `D` 满足条件（4.17）。

若令 `\tilde{y} := X(X^T X)^{-1} X^T y`，`\tilde{D} := D(X^T X)^{-1} X^T`，则问题简化为最小化 `\frac{1}{2} \Vert \tilde{y} - \tilde{D} \alpha \Vert_2²`。例如，我们可以构建如下 Python 函数。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figv_HTML.png](img/499043_1_En_4_Figv_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figw_HTML.png](img/499043_1_En_4_Figw_HTML.png)

**示例 42**
当 `D` 是单位矩阵并表示一维融合 Lasso（4.10）时，我们展示了对偶问题和原始问题的解路径（图 4.8）。对于单位矩阵，我们观察到迄今为止所见的线性 Lasso 路径。然而，对于（4.10），设计矩阵不是单位矩阵，路径的性质有所不同。这些执行结果源于以下问题。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figx_HTML.png](img/499043_1_En_4_Figx_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figy_HTML.png](img/499043_1_En_4_Figy_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figz_HTML.png](img/499043_1_En_4_Figz_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figaa_HTML.png](img/499043_1_En_4_Figaa_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figab_HTML.png](img/499043_1_En_4_Figab_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig8_HTML.png](img/499043_1_En_4_Fig8_HTML.png)

**图 4.8**
示例 42 的执行结果。当设计矩阵不是单位矩阵时，对偶路径和原始路径的解路径。**a** 当 `D` 是单位矩阵时，问题简化为线性 Lasso。**b** 当 `D` 表示一维融合 Lasso 时，解路径中出现完全不同的形状。

一般而言，假设我们最小化函数 `g(\beta_1, \ldots, \beta_p) + \lambda h(\beta_1, \ldots, \beta_p)`，其中 `g` 和 `h` 是凸函数，且 `g` 可微。那么，如果第二项可分离为凸的 `p` 个单变量函数，例如 `h(\beta_1, \ldots, \beta_p) = \sum_{j=1}^p h_j(\beta_j)`，则已知通过对目标函数关于 `\beta` 求导获得的更新会收敛到最优值（Tseng 1988）。

然而，融合 Lasso 的原始问题不满足可分离性，因此无法应用坐标下降法。因此，我们考虑动态规划方法和对偶问题。我们考虑另一种解决融合 Lasso 问题的方法。

## 4.5 ADMM

本节考虑一种适用于一般问题的不同方法来解决融合 Lasso。

令 `A \in \mathbb{R}^{d \times m}`，`B \in \mathbb{R}^{d \times n}`，以及 `c \in \mathbb{R}^d`。我们假设 `f: \mathbb{R}^m \rightarrow \mathbb{R}` 和 `g: \mathbb{R}^n \rightarrow \mathbb{R}` 是凸函数，且 `f` 可微。我们将问题表述为寻找 `\alpha \in \mathbb{R}^m`，`\beta \in \mathbb{R}^n` 使得

```
A\alpha + B\beta = c
```

(4.21)

```
f(\alpha) + g(\beta) \quad \mathrm{that\ minimizes}
```

(4.22)

通过拉格朗日乘子

```
L(\alpha, \beta, \gamma) := f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) \ \rightarrow \ \mathrm{min} \quad (\gamma \in \mathbb{R}^d).
```

一般而言，我们有

```
\inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \le L(\alpha, \beta, \gamma) \le \sup_{\gamma} L(\alpha, \beta, \gamma).
```

那么，原始问题和对偶问题的最小值和最大值分别重合。尽管一般情况下，

```
\sup_{\gamma} \inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \le \inf_{\alpha, \beta} \sup_{\gamma} L(\alpha, \beta, \gamma)
```

中的等式可能成立也可能不成立，但在这种情况下，已知如果目标函数和约束是正的，则等式成立（Slater 条件）。

在本书中，我们引入常数 `\rho > 0` 来定义扩展拉格朗日函数

```
L_\rho(\alpha, \beta, \gamma) = f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) + \frac{\rho}{2} \Vert A\alpha + B\beta - c \Vert².
```

(4.23)

设置初始值 `\alpha_0 \in \mathbb{R}^m, \beta_0 \in \mathbb{R}^n, \gamma_0 \in \mathbb{R}^d`，我们对 `t = 1, 2, \ldots` 更新以下步骤（ADMM，交替方向乘子法）：

1.  令 `\alpha_{t+1}` 为最小化 `L_\rho(\alpha, \beta_t, \gamma_t)` 的 `\alpha`。
2.  令 `\beta_{t+1}` 为最小化 `L_\rho(\alpha_{t+1}, \beta, \gamma_t)` 的 `\beta`。
3.  `\gamma_{t+1} \leftarrow \gamma_t + \rho(A\alpha_{t+1} + B\beta_{t+1} - c)`。

我们证明（4.21）和（4.22）的解可以通过重复上述三个步骤获得。ADMM 是一种用于解决凸优化问题的通用方法，不仅适用于融合 Lasso，在接下来的章节中，我们将继续将 ADMM 应用于其他类别的稀疏估计问题。




示例 43
如果我们应用广义 Lasso
$$L_\rho (\alpha ,\beta ,\gamma ):=\frac{1}{2}\Vert y-\alpha \Vert _2²+\lambda \Vert \beta \Vert _1+\mu ^T(D\alpha -\beta )+\frac{\rho }{2}\Vert D\alpha -\beta \Vert ²$$
那么我们有
$$\begin{aligned} \frac{\partial L_\rho }{\partial \alpha }&=\alpha -y+D^T\gamma _t+\rho D^T(D\alpha -\beta _t)\\ \frac{\partial L_\rho }{\partial \beta }&=-\gamma _t+\rho (\beta -D\alpha _{t+1})+\lambda \left\{ \begin{array}{ll} 1,&{}\ \beta >0\\ {[-1,1]},&{}\ \beta =0\\ -1,&{}\ \beta <0 \end{array} \right. \ , \end{aligned}$$
这意味着更新公式如下：
$$ \left\{ \begin{array}{l} \alpha _{t+1}\leftarrow (I+{\rho }D^TD)^{-1}(y+D^T({\rho }\beta _t-\gamma _t))\\ \beta _{t+1}\leftarrow \mathcal{S}_\lambda (\rho D\alpha _{t+1}+\gamma _t)/\rho \\ \gamma _{t+1}\leftarrow \gamma _t+\rho (D\alpha _{t+1}-\beta _{t+1}) \end{array} \right. \ , $$
其中
$$A\in {\mathbb R}^{d\times m}$$,
$$B\in {\mathbb R}^{d\times n}$$,
$$c\in {\mathbb R}^d$$,
$$f: {\mathbb R}^m\rightarrow {\mathbb R}$$,
以及
$$g: {\mathbb R}^n\rightarrow {\mathbb R}$$
分别是
$$A=D$$,
$$B=-I$$,
$$c=0$$,
$$f=\displaystyle \frac{1}{2}\Vert y-\alpha \Vert ²$$,
以及
$$g=\Vert \beta \Vert _1$$
。

为了实现广义 Lasso，我们可以，例如，构造以下函数。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figac_HTML.png](img/499043_1_En_4_Figac_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figad_HTML.png](img/499043_1_En_4_Figad_HTML.png)

示例 44
我们将示例 35 中的 CGH 数据应用于 ADMM，以获得原始问题的解路径（图 4.9）。对于 ADMM，与上一节中的路径算法不同，我们对于特定的
$$\lambda \ge 0$$
获得
$$\theta \in {\mathbb R}^N$$
。

![../images/499043_1_En_4_Chapter/499043_1_En_4_Figae_HTML.png](img/499043_1_En_4_Figae_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Figaf_HTML.png](img/499043_1_En_4_Figaf_HTML.png)
![../images/499043_1_En_4_Chapter/499043_1_En_4_Fig9_HTML.png](img/499043_1_En_4_Fig9_HTML.png)

图 4.9
示例 44 的执行。我们获得了示例 35 中 CGH 数据的解路径。

已知 ADMM 满足以下理论性质。

命题 14
假设函数 `f`、`g` 是凸函数，`f` 是可微的，并且 `A`、`B` 的秩分别为 `m`、`n`。如果 (4.21) 和 (4.22) 的最优解
$$(\alpha _*,\beta _*)$$
存在，那么序列
$$\{\alpha _t\},\{\beta _t\},\{\gamma _t\}$$
满足以下性质：

1.  序列
    $$\{p_t\}$$
    其中
    $$p_t:=f(\alpha _t)+g(\beta _t)$$
    收敛于最优值
    $$p_*$$。

2.  序列
    $$\{\alpha _t\},\{\beta _t\}$$
    分别收敛于唯一值
    $$\alpha _*,\beta _*$$。

3.  序列
    $$\{\gamma _t\}$$
    收敛于一个唯一的
    $$\gamma _*$$
    ，它是 (4.21) 和 (4.22) 的对偶解。

关于命题 14 的证明，请参阅 Mota 的论文 [21]。类似的证明可以在以下文献中找到：S. Boyd *等人*，*通过乘子交替法的分布式优化和统计学习* (2011)[5] 不满足 `A`、`B` 的满秩条件，并且没有证明第二个性质。D. Bertsekas *等人*，*凸分析与优化* [4] 在假设 `B` 是单位矩阵的情况下证明了第二个性质。尽管推导过程冗长，但它们并不包含任何复杂的内容。特别是，Boyd [5] 很容易理解。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2021
J. Suzuki
*使用数学和 Python 进行稀疏估计*
[`doi.org/10.1007/978-981-16-1438-5_5`](https://doi.org/10.1007/978-981-16-1438-5_5)

# 5. 图模型

Joe Suzuki^(1  )(1)日本大阪府丰中市大阪大学工程科学研究生院
Joe Suzuki
电子邮件：j-suzuki@sigmath.es.osaka-u.ac.jp

在本章中，我们研究从观测数据估计图模型结构的问题。在图模型中，每个顶点被视为一个变量，边表示它们之间的依赖关系（条件独立性）。特别是，假设一种所谓的稀疏情况，即顶点数大于变量数。考虑将具有一定程度或以上依赖性的顶点对连接为边的问题。在假设稀疏性的图模型结构估计中，通常使用所谓的无向图，即没有边的方向。

在本章中，我们首先介绍图模型的理论，特别是条件独立性的概念和无向图的分离。然后，我们学习图 Lasso 的算法、使用伪似然进行图模型结构估计以及联合图 Lasso。

## 5.1 图模型




本书讨论的图模型与无向图有关。对于 `p >= 1`，我们定义 `V := {1, ..., p}`，而 `E` 是 `{{i, j} | i != j, i, j in V}` 的一个子集。特别地，`V` 被称为顶点集，其元素称为顶点；`E` 被称为边集，其元素称为边。由它们构成的无向图记为 `(V, E)`。对于 `V` 的子集 `A`、`B`、`C`，当连接 `A` 和 `B` 的所有路径都经过 `C` 的某个顶点时，称 `C` 分离了 `A` 和 `B`，并记为 `A ⊥_E B | C`（图 5.1）。

![顶点集 A 和 B 被另一个顶点集分离。上方三个无向图中的蓝色和绿色顶点分别被红色顶点分离和未被分离。在上方三个图中，连接绿色和蓝色顶点的任何路径上都存在一个红色顶点；而在下方三个图中，至少存在一条连接绿色和蓝色顶点的路径不包含任何红色顶点。例如，在左下方的图中，左侧的两个蓝色顶点可以不经过红色顶点到达绿色顶点。在中下方的图中，两个蓝色和两个绿色顶点可以不经过红色顶点相互连通。在右下方的图中，两个蓝色和一个绿色顶点可以不经过红色顶点相互连通](img/499043_1_En_5_Fig1_HTML.png)

**图 5.1**

下文我们将 `p` 个随机变量 `X_1, ..., X_p` 与顶点 `1, ..., p` 视为等同，并用无向图 `(V, E)` 来表达它们的条件独立性。

对于变量 `X` 和 `Y`，我们将与 `X`、`Y`、`(X, Y)` 相关联的事件的概率分别记为 `P(X)`、`P(Y)` 和 `P(X, Y)`。如果 `P(X)P(Y) = P(X, Y)`，则称 `X` 和 `Y` 独立，并记为 `X ⊥_P Y`。类似地，我们将与 `(X, Y, Z)` 相关联的事件的概率记为 `P(X, Y, Z)`。如果 `P(X, Z)P(Y, Z) = P(X, Y, Z)P(Z)`，则称 `X` 和 `Y` 在给定 `Z` 的条件下独立，并记为 `X ⊥_P Y | Z`。

图模型通过以下图来表达多个条件独立性（CI）关系：对于 `{X_1, ..., X_p}` 的互不相交的子集 `X_A`、`X_B`、`X_C`，边的连接方式满足：

```
X_A ⊥_P X_B | X_C  <=>  A ⊥_E B | C
```

(5.1)

然而，一般来说，对于某些概率分布 `P`，可能不存在满足上述条件的 `(V, E)` 的边集 `E`。

**例 45**
设 `X` 和 `Y` 是等概率取值为 0 和 1 的随机变量，并假设 `Z` 是 `X + Y` 除以 2 的余数。由于 `(X, Y)` 等概率地取四个值，我们有：

```
P(X)P(Y) = P(X, Y)
```

并发现 `X` 和 `Y` 是独立的。然而，`(X, Z)`、`(Y, Z)`、`(X, Y, Z)` 中的每一个都等概率地取四个值，而 `Z` 等概率地取两个值。因此，我们有：

```
P(X, Z)P(Y, Z) = 1/4 * 1/4 != 1/4 * 1/2 = P(X, Y, Z)P(Z)
```

这意味着 `X` 和 `Y` 在给定 `Z` 的条件下不是独立的。根据 (5.1) 中的蕴含关系 `<==`，我们发现 `X`、`Z`、`Y` 并非按此顺序连接。如果我们知道 `Z` 的值，那么我们也知道 `X = Y` 还是 `X != Y`，这意味着它们在给定 `Z` 的条件下不是独立的。此外，`(X, Z)` 和 `(Y, Z)` 都不是独立的，它们应该作为边连接起来。因此，我们需要连接所有三条边，尽管该图无法表达 `X ⊥_P Y`。因此，我们无法通过任何无向图来区分本例中的 CI 关系与不存在非平凡 CI 关系的情况。

然而，如果我们连接所有边，(5.1) 中的蕴含关系 `<==` 就平凡地成立。如果一个无向图对于概率分布 `P` 的边数是最小的，并且 (5.1) 中的蕴含关系 `<==` 成立，那么我们称该无向图是 `P` 的马尔可夫网络。



对于高斯变量，我们可以从协方差矩阵 `$\Sigma \in {\mathbb R}^{p\times p}$` 获得条件独立性（CI）性质。为简化起见，我们假设变量的均值为零。令 `$\Theta $` 为 `$\Sigma $` 的逆矩阵，并将概率密度矩阵写为
`$f(x)=\sqrt{\frac{\det \Theta }{(2\pi )^{p}}}\exp \left\{ -\frac{1}{2}x^T\Theta x \right\} \quad (x\in {\mathbb R}^p)\ .$`
那么，对于 `$\{1,\ldots ,p\}$` 的不相交子集 *A*、*B*、*C*，它们条件独立的充分必要条件是，对于任意 `$x\in {\mathbb R}^p$`，有
`$\begin{aligned} f_{A\cup C}(x_{A\cup C})f_{B\cup C}(x_{B\cup C})=f_{A\cup B\cup C}(x_{A\cup B\cup C})f_C(x_C) \end{aligned}$`
(5.2)
这等价于，对于任意 `$x\in {\mathbb R}^p$`，有
`$\begin{aligned}&-\log \det \Sigma _{A\cup C}-\log \det \Sigma _{B\cup C}+\log \det \Sigma _{A\cup B\cup C}+\log \det \Sigma _{C}\nonumber \\&=x_{A\cup C}^T\Theta _{A\cup C}x_{A\cup C}+x_{B\cup C}^T\Theta _{B\cup C}x_{B\cup C}-x_{A\cup B\cup C}^T\Theta _{A\cup B\cup C}x_{A\cup B\cup C} -x_{C}^T\Theta _{C}x_{C} \end{aligned}$`
(5.3)
其中 `$\Theta _S,x_S$` 分别是 `$\Theta ,x$` 中对应于集合 `$S\subseteq \{1,\ldots ,p\}$` 的元素。在右侧的 `$x_{A\cup B\cup C}^T\Theta _{A\cup B\cup C}x_{A\cup B\cup C}$` 中，值 `$x_i\Theta _{i,j}x_j \ (i\in A,\ j\in B)$` 应为零，因为它们在左侧缺失。因此，我们要求 `$\Theta $` 中由 `$i\in A,\ j\in B$` 和 `$i\in B,\ j\in A$` 索引的元素 `$\Theta _{AB},\Theta _{BA}$` 为零。另一方面，如果 `$\Theta _{AB}=\Theta _{BA}=0$`，则 (5.3) 式两边均为零（命题 15）。

**命题 15** (Lauritzen [18])
`$\Theta _{AB}=\Theta ^T_{BA}=0 \ \Longrightarrow \ \det \Sigma _{A\cup C}\det \Sigma _{B\cup C}=\det \Sigma _{A\cup B\cup C}\det \Sigma _{C}$`

证明见附录。

**例 46**
由于 `$\Theta =\left[ \begin{array}{c@{\quad }c@{\quad }c} \theta _{1,1}&{}0&{}\theta _{1,3}\\ 0&{}\theta _{2,2}&{}\theta _{2,3}\\ \theta _{1,3}&{}\theta _{2,3}&{}\theta _{3,3} \end{array} \right] $` 意味着
`$\displaystyle \Sigma =\frac{1}{\det \Theta }\left[ \begin{array}{c@{\quad }c@{\quad }c} \theta _{2,2}\theta _{3,3}-\theta _{2,3}²&{}\theta _{1,3}\theta _{2,3}&{}-\theta _{1,3}\theta _{2,2}\\ \theta _{1,3}\theta _{2,3}&{}\theta _{1,1}\theta _{3,3}-\theta _{1,3}²&{}-\theta _{2,3}\theta _{1,1}\\ -\theta _{1,3}\theta _{2,2}&{}-\theta _{2,3}\theta _{1,1}&{}\theta _{1,1}\theta _{2,2} \end{array} \right] \ ,$`
我们有
`$\begin{aligned}&\det \Sigma _{\{1,3\}} \det \Sigma _{\{2,3\}}\\&= \frac{1}{(\det \Theta )²}\{(\theta _{2,2}\theta _{3,3}-\theta _{2,3}²)\theta _{1,1}\theta _{2,2}-\theta _{1,3}²\theta _{2,2}²\}\cdot \frac{1}{(\det \Theta )²}\{(\theta _{1,1}\theta _{3,3}-\theta _{1,3}²)\theta _{1,1}\theta _{2,2}-\theta _{2,3}²\theta _{1,1}²\}\\&=\frac{1}{(\det \Theta )⁴}\theta _{1,1}\theta _{2,2}(\theta _{1,1}\theta _{2,2}\theta _{2,3}-\theta _{1,1}\theta _{2,3}²-\theta _{2,2}\theta _{1,3}²)²\\&=\frac{\theta _{1,1}\theta _{2,2}}{(\det \Theta )²}=\det \Sigma _{\{3\}}\det \Sigma _{\{1,2,3\}} \end{aligned}$`

因此，如果 `$X_1,\ldots ,X_p$` 是高斯变量，我们有 `$\Theta _{AB}=\Theta _{BA}^T=0 \ \Longleftrightarrow \ (5.3)$`。于是，我们有以下命题。

**命题 16**
如果 `$X_1,\ldots ,X_p$` 是高斯变量，我们有
`$\Theta _{AB}=\Theta ^T_{BA}=0 \ \Longleftrightarrow \ C \subseteq \{1,2,\ldots ,p\}\ \text {存在使得} X_A\perp \!\!\!\perp _P X_B \mid X_C\ .$`
特别地，对于 `$D\cap (A\cup B)=\phi $`，我们有
`$X_A\perp \!\!\!\perp _P X_B \mid X_C,\ C\subseteq D \ \Longrightarrow \ X_A \perp \!\!\!\perp _P X_B \mid X_D\ .$`

正如我们在例 45 中所见，`$X\perp \!\!\!\perp _P Y$` 并不意味着 `$X\perp \!\!\!\perp _P Y \mid Z$`。然而，对于高斯分布，根据命题 16，不存在这样的例子。该命题在本章（图 5.2）中很有用。



**命题 17**
假设我们构建一个无向图 `(*V*, *E*)`，使得对于 `i,j ∈ V` 和 `S ⊆ V`，有 `{i,j} ∈ E ⟺ X_i ⊥_P X_j | X_S`。那么，对于 `V` 的所有不相交子集 `A`、`B`、`C`，`X_A ⊥_P X_B | X_C ⟺ A ⊥_E B | C` 当且仅当概率 `P` 满足以下条件。

`X_A ⊥_P X_B | X_C ⟺ X_B ⊥_P X_A | X_C` (5.4)

`X_A ⊥_P (X_B ∪ X_D) | X_C ⟹ X_A ⊥_P X_B | X_C, X_A ⊥_P X_D | X_C` (5.5)

`X_A ⊥_P (X_C ∪ X_D) | X_B, X_A ⊥_E X_D | (X_B ∪ X_C) ⟹ X_A ⊥_E (X_B ∪ X_D) | X_C` (5.6)

`X_A ⊥_P X_B | X_C ⟹ X_A ⊥_P X_B | (X_C ∪ X_D)` (5.7)

`X_A ⊥_P X_B | X_C ⟹ X_A ⊥_P X_k | X_C or X_k ⊥_E X_B | X_C` (5.8)

其中 `k ∉ A ∪ B ∪ C`，且对于每个方程，`A`、`B`、`C`、`D` 是 `V` 的不相交子集。

证明见附录。

在这五个关系中，前三个对任何概率模型都成立。第四个对于来自命题 16 的高斯分布成立。我们仅证明最后一个关系对高斯分布成立。如果 `k ∈ A` 或 `k ∈ B`，则该命题显然成立。如果 `X_A ⊥ X_k | C` 和 `X_B ⊥ X_k | C` 都不成立，则与 `X_A ⊥ A_B | X_C` 矛盾，因为该分布是高斯分布。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig2_HTML.png](img/499043_1_En_5_Fig2_HTML.png)

图 5.2

在命题 16 中，对于高斯变量，马尔可夫网络中每条边的存在性等价于精度矩阵中对应元素的非零性。左图和右图中的红色、蓝色、绿色、黄色、黑色和粉色对应

在本章中，我们考虑从由 `p` 个变量 `X_1, ..., X_p` 的 `N` 个元组组成的观测值 `X ∈ ℝ^{N×p}` 中估计马尔可夫网络的边集 `E`。根据命题 16，我们只需要估计精度矩阵 `Θ`，即协方差矩阵的逆。如果我们将观测值 `X` 的每个元素写为 `x_{i,j}`，那么对于 `\bar{x}_j := (1/N) ∑_{i=1}^N x_{i,j}`，人们可能会考虑计算样本协方差矩阵 `S = (s_{i,j})`，其元素为 `s_{i,j} := (1/N) ∑_{i=1}^N (x_{i,j} - \bar{x}_j)²`，并检验每个元素是否为零。

然而，我们立即发现这个过程会导致问题。首先，矩阵 `S` 并不总是可逆的。特别是在稀疏情况下，我们假设变量数 `p` 相对于样本数 `N` 较大，例如从 `N = 100` 个病例/对照的 `p = 10,000` 个基因表达数据中找出哪些基因影响疾病。`S` 是非负定的，可以使用矩阵 `A ∈ ℝ^{N×p}` 表示为 `A^T A`。如果 `p > N`，那么 `S ∈ ℝ^{p×p}` 的秩最多为 `N (< p)`，因此 `S` 不是非奇异的。

即使 `p < N`，由于我们是从样本估计 `Θ`，即使 `X_A ⊥ X_B | X_C`，`S_{AB}` 中对应于 `Θ_{AB}` 的所有元素恰好为零的可能性也很小。因此，如果不应用类似统计检验的方法，我们就无法推断出正确的结论。

## 5.2 图 Lasso

在上一节中，在 `p > N` 的情况下，我们观察到即使我们正确估计了样本协方差矩阵 `S`，也无法正确估计 `X_1, ..., X_p` 之间的条件独立性关系。在本节中，我们使用 Lasso 来考虑区分每个元素 `Θ_{i,j}` 是否为零（图 Lasso [12]）。



我们首先注意到，如果将 `p` 个变量的高斯密度函数表示为 `f_\Theta (x_{1},\ldots ,x_{p})`，则对数似然可以计算为
```
\begin{aligned}
&\frac{1}{N}\sum _{i=1}^N\log f_\Theta (x_{i,1},\ldots ,x_{i,p})\nonumber \\
&=\frac{1}{2}\log \det \Theta -\frac{p}{2}\log (2\pi )-\frac{1}{2N}\sum _{i=1}^N \sum _{j=1}^p \sum _{k=1}^p x_{i,j}\theta _{j,k}x_{i,k}\nonumber \\
&=\frac{1}{2}\{\log \det \Theta -p\log (2\pi )-\mathrm{trace}(S\Theta )\}\ , 
\end{aligned}
```
(5.9) 其中我们使用了
```
\frac{1}{N}\sum _{i=1}^N \sum _{j=1}^p \sum _{k=1}^p x_{i,j}\theta _{j,k}x_{i,k}= \sum _{j=1}^p \sum _{k=1}^p \theta _{j,k}\frac{1}{N}\sum _{i=1}^N x_{i,j}x_{i,k}=\sum _{j=1}^p \sum _{k=1}^p s_{j,k}\theta _{j,k}\ .
```
接下来，我们用 `\lambda \ge 0` 对 (5.9) 进行 L1 正则化。注意，最大化
```
\displaystyle \frac{1}{N}\sum _{i=1}^N\log f_\Theta (x_i)-\frac{1}{2}\lambda \sum _{j\not =k}|\theta _{j,k}|
```
关于非负定 `\Theta` 等价于
```
\begin{aligned} 
\log \det \Theta -\mathrm{trace}(S\Theta )-\lambda \sum _{j\not =k}|\theta _{j,k}|\ . 
\end{aligned}
```
(5.10) 为简便起见，下文我们将矩阵 `A` 的行列式记为 `|A|` 或 `\det A`。

一般来说，如果我们将 `A_{i,j}` 表示为从矩阵 `A\in {\mathbb R}^{p\times p}` 中移除第 `i` 行和第 `j` 列后得到的矩阵，那么我们有
```
\begin{aligned} 
\sum _{j=1}^p (-1)^{k+j}a_{i,j}|A_{k,j}|= \left\{ \begin{array}{ll} 
|A|,&{}\ i=k\\ 
0,&{}\ i\not =k 
\end{array} \right. \ . 
\end{aligned}
```
(5.11) 假设 `|A|\not =0`。如果 `B` 是一个矩阵，其 (`j`, `k`) 元素为 `b_{j,k}=(-1)^{k+j}|A_{k,j}|/|A|`，那么 `AB` 是单位矩阵。事实上，由 (5.11) 可得
```
\sum _{j=1}^p a_{i,j}b_{j,k} =\sum _{j=1}^p a_{i,j}(-1)^{k+j}\frac{|A_{k,j}|}{|A|}= \left\{ \begin{array}{ll} 
1,&{}\ i=k\\ 
0,&{}\ i\not =k 
\end{array} \right. \ . 
```
此后，我们将这样的矩阵 `B` 记为 `A^{-1}`。然后，我们注意到 `|A|` 关于 `a_{i,j}` 的导数是 `(-1)^{i+j}|A_{i,j}|`。事实上，我们观察到，如果在 (5.11) 中令 `i=k`，那么 `|A|` 中 `a_{i,j}` 的系数就是 `(-1)^{i+j}|A_{i,j}|`。此外，如果我们将 `\mathrm{trace} (S\Theta )=\sum _{i=1}^p \sum _{j=1}^p s_{i,j}\theta _{i,j}` 对 `\Theta` 的 (`k`, `h`) 元素 `\theta _{k,h}` 求导，结果就是 `S` 的 (`k`, `h`) 元素 `s_{k,h}`。而且，如果我们将 `\log \det \Theta` 对 `\theta _{k,h}` 求导，我们得到
```
\frac{\partial \log |\Theta |}{\partial \theta _{k,h}}= \frac{1}{|\Theta |}\frac{\partial |\Theta |}{\partial \theta _{k,h}}=\frac{1}{|\Theta |}(-1)^{k+h}|\Theta _{k,h}|\ ,
```
这是 `\Theta ^{-1}` 的 (`h`, `k`) 元素。因为 `\Theta` 是对称的，所以 `\Theta ^{-1}` 也是对称的：
```
\Theta ^T=\Theta \ \Longrightarrow \ (\Theta ^{-1})^T=(\Theta ^{T})^{-1}=\Theta ^{-1}\ .
```
因此，最大化 (5.10) 的 `\Theta` 是以下方程的解
```
\begin{aligned} 
\Theta ^{-1}-S-\lambda \Psi =0\ , 
\end{aligned}
```
(5.12) 其中 `\Psi =(\psi _{j,k})` 在 `s=t` 时为 `\psi _{j,k}=0`，否则为
```
\displaystyle \psi _{j,k}= \left\{ \begin{array}{ll} 
1,&{}\ \theta _{j,k}>0\\ 
{[-1,1]},&{}\ \theta _{j,k}=0\\ 
-1,&{}\ \theta _{j,k}<0 
\end{array} \right. 
```
该解可以通过构建非负定问题的拉格朗日乘子并应用 KKT 条件得到：
```
-\log \det \Theta +\mathrm{trace}(S\Theta )+\lambda \sum _{j\not =k}|\theta _{j,k}|+<\Gamma ,\Theta > \rightarrow \ \mathrm{min}
```
1.  `\Theta \succeq 0`
2.  `\Gamma \succeq 0`, `\Theta ^{-1}-S-\lambda \Psi +<\Gamma ,\partial \Theta >=0`
3.  `<\Gamma ,\Theta >=0` ,



其中 `A\succeq 0` 表示 *A* 是非负定的，`<A,B>` 表示矩阵 *A*、*B* 的内积 `\mathrm{trace}(A^TB)`。由于 `\Gamma ,\Theta \succeq 0`，`<\Gamma ,\Theta >=0` 意味着 `\mathrm{trace}(\Theta \Gamma )=\mathrm{trace}(\Gamma ^{1/2}\Theta \Gamma ^{1/2})=0`，这进一步意味着 `\Gamma =0`，因为 `\Gamma ^{1/2}\Theta \Gamma ^{1/2}\succeq 0`。因此，我们得到 (5.7)。

接下来，我们求解 (5.12) 的解 `\Theta`。令 *W* 为 `\Theta` 的逆矩阵。将矩阵 `\Psi , \Theta , S, W\in {\mathbb R}^{p\times p}` 分解，其中左上角元素的大小为 `(p-1)\times (p-1)`，我们写为
$$
\Psi =\left[ \begin{array}{c@{\quad }c} \Psi _{1,1}&\psi _{1,2}\\ \psi _{2,1}&\psi _{2,2} \end{array} \right] \ ,\ S=\left[ \begin{array}{c@{\quad }c} S_{1,1}&s_{1,2}\\ s_{2,1}&s_{2,2} \end{array} \right] \ ,\ \Theta =\left[ \begin{array}{c@{\quad }c} \Theta _{1,1}&\theta _{1,2}\\ \theta _{2,1}&\theta _{2,2} \end{array} \right]
$$
$$
\begin{aligned} \left[ \begin{array}{c@{\quad }c} W_{1,1}&w_{1,2}\\ w_{2,1}&w_{2,2} \end{array} \right] \left[ \begin{array}{c@{\quad }c} \Theta _{1,1}&\theta _{1,2}\\ \theta _{2,1}&\theta _{2,2} \end{array} \right] = \left[ \begin{array}{c@{\quad }c} I_{p-1}&0\\ 0&1 \end{array} \right] \ , \end{aligned}
$$
(5.13)
其中我们假设 `\theta _{2,2}>0`。如果 `\Sigma` 是正定的，那么 `\Theta` 的特征值是 `\Sigma` 特征值的倒数，并且 `\Theta` 是正定的。因此，如果我们用前 `p-1` 个分量和第 *p* 个分量为零和一的向量相乘，那么该值（二次型）应该是正的。

然后，从 (5.12) 两边的右上部分，我们有
$$
\begin{aligned} w_{1,2}-s_{1,2}-\lambda \psi _{1,2}=0 \end{aligned}
$$
(5.14)
其中 `\Theta ^{-1}` 的右上部分是 `w_{1,2}`。从 (5.13) 两边的右上部分，我们有
$$
\begin{aligned} W_{1,1}\theta _{1,2}+w_{1,2}\theta _{2,2}=0\ . \end{aligned}
$$
(5.15)
如果我们令 `\displaystyle \beta = \left[ \begin{array}{c} \beta _1\\ \vdots \\ \beta _{p-1} \end{array} \right] :=-\frac{\theta _{1,2}}{\theta _{2,2}}`，那么从 (5.14) 和 (5.15)，我们得到以下方程：
$$
\begin{aligned}&W_{1,1}\beta -s_{1,2}+\lambda \phi _{1,2}=0 \end{aligned}
$$
(5.16)
$$
\begin{aligned}&\qquad w_{1,2}=W_{1,1}\beta \end{aligned}
$$
(5.17)
其中 `\phi _{1,2}\in {\mathbb R}^{p-1}` 的第 *j* 个元素是
$$
\displaystyle \left\{ \begin{array}{ll} 1,&\ \beta _j>0\\ {[-1,1]},&\ \beta _{j}=0\\ -1,&\ \beta _{j}<0 \end{array} \right.
$$
。实际上，`\psi _{1,2}\in {\mathbb R}^{p-1}` 的每个元素由 `\theta _{1,2}` 的符号（正/负/零）决定。此外，即使我们翻转符号 `[-1,1]`，`[-1,1]` 中包含的值也包含在其中。由 `\theta _{2,2}>0` 可知，`\beta` 和 `\theta _{1,2}` 中元素的符号相反，并且我们有 `\psi _{1,2}=-\phi _{1,2}`。

我们按如下方式求解 (5.12) 的解：首先，我们求解 (5.16) 的解 `\beta`，将其代入 (5.17)，得到 `w_{1,2}`，由于对称性，它与 `w_{2,1}` 相同。

我们重复这个过程，改变 `W_{1,1},w_{1,2}` 的位置。对于 `j=1,\ldots ,p`，`W_{1,1}` 被视为 *W*，但排除第 *j* 行和第 *j* 列；`w_{1,2}` 是第 *j* 列的 *W*，但排除第 *j* 个元素（图 5.3）。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig3_HTML.png](img/499043_1_En_5_Fig3_HTML.png)

图 5.3

图形 Lasso [12] 的核心部分。更新 `W_{1,1},w_{1,2}`，其中黄色和绿色元素分别是 `W_{1,1}` 和 `w_{1,2}`。与 `w_{1,2}` 相同的值存储在 `w_{2,1}` 中。在这种情况下（`p=4`），我们重复四个步骤。对角线元素与 *S* 的对角线元素保持相同。



如果我们输入 `A:=W_{1,1}\in {\mathbb R}^{(p-1)\times (p-1)}`，`b=s_{1,2}\in {\mathbb R}^{p-1}`，以及 `c_j:=b_j-\sum _{k\not =j}a_{j,k}\beta _k`，那么满足 (5.16) 的每个 `\beta _j` 可通过以下方式计算：
```
\begin{aligned} \beta _j= \left\{ \begin{array}{ll} \displaystyle \frac{c_j-\lambda }{a_{j,j}},&\ c_j>\lambda \\[1mm] 0,&\ -\lambda<c_j<\lambda \\[1mm] \displaystyle \frac{c_j+\lambda }{a_{j,j}},&\ c_j<-\lambda \end{array} \right. \ . \end{aligned}
```
(5.18)

在最后阶段，对于 `j=1,\ldots ,p`，如果我们执行以下一个循环，即可得到 `\Theta` 的估计值：
```
\begin{aligned} \theta _{2,2}&=[w_{2,2}-w_{1,2}^T\beta ]^{-1} \end{aligned}
```
(5.19)
```
\begin{aligned} \theta _{1,2}&=-\beta \theta _{2,2} \end{aligned}
```
(5.20)
其中 (5.19) 由 (5.13) 推导得出，且 `\beta =-\theta _{1,2}/\theta _{2,2}`。
```
\theta _{2,2}(w_{2,2}-w_{1,2}\beta )=\theta _{2,2}w_{2,2}-\theta _{2,2}w_{1,2}(-\theta _{1,2}/\theta _{2,2})=1
```

例如，我们可以构建以下流程：
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figa_HTML.png](img/499043_1_En_5_Figa_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figb_HTML.png](img/499043_1_En_5_Figb_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figc_HTML.png](img/499043_1_En_5_Figc_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figd_HTML.png](img/499043_1_En_5_Figd_HTML.png)

### 示例 47
我们通过连接 *s* 和 *t* 来构建一个无向图，其中 `\theta _{s,t}\not =0` 表示一条边。为此，我们基于 `\Theta =(\theta _{s,t})`（其值为先验已知）生成包含 `N=100` 个 `p=5` 变量元组的数据。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Fige_HTML.png](img/499043_1_En_5_Fige_HTML.png)

对于这些数据，我们使用 Python 函数 `graph_lasso` 来检测是否存在边，该函数能识别矩阵 `Theta` 的每个元素是否为零。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figf_HTML.png](img/499043_1_En_5_Figf_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figg_HTML.png](img/499043_1_En_5_Figg_HTML.png)

对于上述生成的数据，我们在图 5.4 中绘制了 `\lambda =0,0.015,0.03,0.05` 时的无向图。我们观察到，`\lambda` 的值越大，图中的边数就越多。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig4_HTML.png](img/499043_1_En_5_Fig4_HTML.png)

图 5.4

在示例 47 中，我们固定一个无向图并基于该图生成数据。然后，我们从样本中估计该无向图。我们观察到，`\lambda` 的值越大，图中的边数就越多。

在实际的图形 Lasso 数据处理中，会使用 `glasso`（`glasso` 无法在 Windows 环境中使用）。在本书中，我们转而构建了函数 `graphical_lasso`。

### 示例 48
我们可以通过 `glasso` 执行与示例 47 相同的流程。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figh_HTML.png](img/499043_1_En_5_Figh_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figi_HTML.png](img/499043_1_En_5_Figi_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figj_HTML.png](img/499043_1_En_5_Figj_HTML.png)

当我们使用 Python 数值数据的输出绘制图时，无论是有向图还是无向图，都会使用 `igraph` Python 包。使用该包，我们可以从一个大小为 *p* 的对称矩阵 `A=(a_{i,j})` 绘制一个无向图，其中当且仅当 `a_{i,j}\not =0` 时，(*i*, *j*) 相连。此外，我们还用它从精度矩阵 `\Theta` 绘制无向图。例如，我们可以构建以下函数 `adj`。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figk_HTML.png](img/499043_1_En_5_Figk_HTML.png)

然而，要在一次显示中绘制具有数百个顶点的图并不容易。特别是在 `igraph` 包中，即使缩小顶点大小，顶点和边也会重叠。因此，可能更合适的做法是仅使用 R 过程来获取邻接矩阵，而使用其他绘图软件来显示图。^(¹³) 如果显示用于论文提交、重要演示等，使用此应用软件甚至更好。可以说，图形模型结构估计的任务是获取图的数学描述，而不是显示图本身。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig5_HTML.png](img/499043_1_En_5_Fig5_HTML.png)

图 5.5

我们绘制了 `\lambda =0.75` 时前 200 个基因的输出。为了显示，我们使用了绘图应用程序（Cytoscape）而非 `igraph`。

### 示例 49
（*乳腺癌*）我们对数据集 `breastcancer.csv`（`N=250, p=1000`）执行图形 Lasso。该流程的目的是寻找乳腺癌患者基因表达之间的关系。当我们执行以下程序时，我们观察到 `\lambda` 的值越小，执行时间越长。我们绘制了 `\lambda =0.75` 时 `p=1000` 个基因中前 200 个基因的 `glasso` 输出（图 5.5）。执行使用以下代码进行：
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figl_HTML.png](img/499043_1_En_5_Figl_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figm_HTML.png](img/499043_1_En_5_Figm_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Fign_HTML.png](img/499043_1_En_5_Fign_HTML.png)



无向图的边存储在`edges.csv`文件中。我们将该文件输入 Cytoscape 以获得输出结果。

尽管到目前为止，我们已经讨论了图形 Lasso 的算法，但尚未提及如何设置$\lambda$的值，以及图形 Lasso 在大样本量$N$下的正确性（缺失/多余边和参数估计）。

Ravikumar 等人[23]提出了一个理论上保证图形 Lasso 过程正确性的结果：存在一个参数$\alpha$和函数$f$、$g$（由$\Theta$确定），使得当$\lambda$为$f(\alpha)/\sqrt{N}$时，

1.  $\Theta - \hat{\Theta}$的最大元素上界为$g(\alpha)/\sqrt{N}$的概率可以任意小，且
2.  $\Theta$和$\hat{\Theta}$中的边集一致的概率可以任意大

随着样本量$N$的增长，其中$\hat{\Theta}$是通过图形 Lasso 获得的$\Theta$的估计值。

尽管论文建议$\lambda$应为$O(1/\sqrt{N})$，但参数$\alpha$未知且无法从$N$个样本中估计，这意味着无法获得保证正确性的$\lambda$。此外，该理论假设了$\alpha$的范围，我们无法从样本中得知条件是否满足。即使已知$\lambda$值，论文也未证明$\lambda$的选择是最优的。然而，参考文献[23]声称，对于大$N$，在广泛的$\alpha$范围内可以获得一致性，并且参数估计随$O(1/\sqrt{N})$改进。

## 5.3 基于准似然的图模型估计

如果响应变量是连续和离散变量，我们可以通过线性和逻辑回归推断相关的协变量。此外，每个协变量可以是离散的或连续的。

对于响应变量$X_i$，如果协变量是$X_k \ (k\in \pi _i \subseteq \{1,\ldots ,p\}\backslash \{i\})$，我们考虑子集$\pi _i$为$X_i$的父集。即使我们获得了最优父集，也无法最大化数据的（正则化）似然。如果图具有树/森林结构，并且我们从根到叶寻找父集，则可能获得精确的似然。然而，我们可能会想知道根应该在哪里，为什么我们可能人为地假设结构等。

因此，为了近似实现最大化似然，我们独立地获取每个顶点（响应）的父集$\pi _i \ (i=1,\ldots ,p)$。我们可以选择以下之一：

1.  $j\in \pi _i$且$i\in \pi _j$ $\Longrightarrow$ 连接$i$，$j$作为一条边（AND 规则）
2.  $j\in \pi _i$或$i\in \pi _j$ $\Longrightarrow$ 连接$i$，$j$作为一条边（OR 规则），

其中，对于每个响应，$\lambda$的选择可能不同。尽管这种准似然方法[20]可能不是理论性的，但它可以应用于一般情况，与图形 Lasso 相比：

1.  $p$个变量上的分布可能不是高斯分布
2.  $p$个变量中的一些可能是离散的。

该方法的一个缺点是，当$\lambda$较小时，特别是对于大$p$，与图形 Lasso 相比，它相当耗时。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig6_HTML.png](img/499043_1_En_5_Fig6_HTML.png)

图 5.6

通过准似然方法从乳腺癌数据集获得的图模型。当所有变量都是连续变量时（左，示例 50），以及当所有变量都是二元变量时（右，示例 51）



示例 50
我们使用准似然方法为乳腺癌数据集生成一个图。下文将探讨 AND 规则与 OR 规则之间的差异。尽管数据包含 1,000 个变量，但我们仅执行前`p=50`个变量。此时，AND 规则与 OR 规则的差异尚不明显。当`λ=0.1`时，在`p(p-1)/2=1,225`个候选边中，产生了 243 条边（图 5.6，左）。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Figo_HTML.png](img/499043_1_En_5_Figo_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figp_HTML.png](img/499043_1_En_5_Figp_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figq_HTML.png](img/499043_1_En_5_Figq_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figr_HTML.png](img/499043_1_En_5_Figr_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figs_HTML.png](img/499043_1_En_5_Figs_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figt_HTML.png](img/499043_1_En_5_Figt_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figu_HTML.png](img/499043_1_En_5_Figu_HTML.png)

示例 51
我们从*p*个二元变量的*N*个样本（`breastcancer.csv`中数值的±符号）构建一个无向图。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Figv_HTML.png](img/499043_1_En_5_Figv_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figw_HTML.png](img/499043_1_En_5_Figw_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figx_HTML.png](img/499043_1_En_5_Figx_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figy_HTML.png](img/499043_1_En_5_Figy_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figz_HTML.png](img/499043_1_En_5_Figz_HTML.png)

## 5.4 联合图 Lasso

迄今为止，我们已从数据`X ∈ ℝ^{N×p}`生成了无向图。接下来，我们考虑从`X₁ ∈ ℝ^{N₁×p}`和`X₂ ∈ ℝ^{N₂×p}`（`N₁ + N₂ = N`）各自生成一个图（联合图 Lasso）。我们可以假设一个监督学习场景，其中`y ∈ {1, 2}^N`，使得`X₁, X₂`分别由*X*中满足`yᵢ = 1`和`yᵢ = 2`的行*i*生成。其思想是，当两个图具有相似性质时，利用全部*N*个样本：如果分别从`X₁`和`X₂`生成两个图，其估计效果将劣于应用联合图 Lasso 所获得的结果。例如，假设我们为*p*个基因的病例和对照表达数据生成两个基因调控网络。在这种情况下，两个图将是相似的，尽管某些边可能不同。

联合图 Lasso（JGL；Danaher-Witten 2014）[8]将(5.10)式的最大化扩展为

$$
\sum_{i=1}^K N_k \log \det \Theta_k - \mathrm{trace}(S \Theta_k) - P(\Theta_1, \ldots, \Theta_K)
$$

(5.21)

其中`y ∈ {1, 2, ..., K}`（`K ≥ 2`）。

对于`P(Θ₁, ..., Θₖ)`项，我们选择融合 Lasso 或组 Lasso 选项之一。它们的惩罚项分别为

$$
P(\Theta_1, \ldots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{k < k'} \sum_{i,j} |\theta_{i,j}^{(k)} - \theta_{i,j}^{(k')}|
$$

(5.22)

$$
P(\Theta_1, \ldots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{i \neq j} \sqrt{\sum_k {\theta_{i,j}^{(k)}}²}
$$

(5.23)

其中`∑`的索引范围为`k = 1, ..., K`，`i, j = 1, ..., p`。方程(5.22)和(5.23)共享第一项，该项使绝对值较小的项为零，类似于我们之前见过的 Lasso 过程。

在 JGL 中，为求解(5.21)，我们应用 ADMM：定义扩展拉格朗日函数为

$$
L_\rho(\Theta, Z, U) := -\sum_{k=1}^K N_k \{\log \det \Theta_k - \mathrm{trace}(S \Theta_k)\} + P(Z_1, \ldots, Z_K) + \rho \sum_{k=1}^K \langle U_k, \Theta_k - Z_k \rangle + \frac{\rho}{2} \sum_{k=1}^K \|\Theta_k - Z_k\|_F²
$$

(5.24)

并重复以下三个步骤：

1.  (a) `Θ^{(t)} ← argmin_Θ L_ρ(Θ, Z^{(t-1)}, U^{(t-1)})`
2.  (b) `Z^{(t)} ← argmin_Z L_ρ(Θ^{(t)}, Z, U^{(t-1)})`
3.  (c) `U^{(t)} ← U^{(t-1)} + ρ(Θ^{(t)} - Z^{(t)})`



更精确地说，设定 `ρ > 0`，并令 `Θ_k` 和 `Z_k, U_k` 分别为单位矩阵和零矩阵（`k = 1, ..., K`），我们重复上述三个步骤。对于第一步，如果对 (5.24) 关于 `Θ_k` 求导，那么根据与图形 Lasso 类似的讨论，我们有
`-N_k(Θ_k^{-1} - S_k) + ρ(Θ_k - Z_k + U_k) = 0`。
如果我们将等式
`Θ_k^{-1} - (ρ / N_k)Θ_k = S_k - ρ(Z_k / N_k) + ρ(U_k / N_k)`
的两边（对称矩阵）分解为 `VDV^T`（*D*：对角矩阵），由于 `Θ_k` 和 `VDV^T` 共享相同的特征向量，我们可以写成 `Θ_k = V\tilde{D}V^T`，`Θ_k^{-1} = V\tilde{D}^{-1}V^T`。因此，对于对角元素，我们有
`(1 / \tilde{D}_{j,j}) - (ρ / N_k)\tilde{D}_{j,j} = D_{j,j}`，
即，
`\tilde{D}_{j,j} = (N_k / (2ρ)) * (-D_{j,j} + sqrt(D_{j,j}² + 4ρ / N_k))`。
因此，最优的 `Θ_k` 可以使用这个 `\tilde{D}` 写成 `V\tilde{D}V^T`。

第二步在不同类别 *k* 之间执行融合 Lasso。对于 `K = 2`，`genlasso` 和其他融合 Lasso 程序不适用；因此，我们设置了函数 `b.fused`。如果 `y_1` 和 `y_2` 之间的差值最多为 `2λ`，则 `θ_1 = θ_2 = (y_1 + y_2) / 2`。否则，我们从 `y_1, y_2` 中较大的值减去 `λ`，并给较小的值加上 `λ`。从 `λ_2` 得到 `λ_1` 的过程源于第 4.2 节讨论的稀疏融合 Lasso。

我们构建用于融合 Lasso 的 JGL 如下：
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figaa_HTML.png](img/499043_1_En_5_Figaa_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figab_HTML.png](img/499043_1_En_5_Figab_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figac_HTML.png](img/499043_1_En_5_Figac_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figad_HTML.png](img/499043_1_En_5_Figad_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figae_HTML.png](img/499043_1_En_5_Figae_HTML.png)

对于用于组 Lasso 的 JGL，我们可以替换更新 (ii)。令 `A_k[i,j] := Θ_k[i,j] + U_k[i,j]`。那么，对于 `i = j` 不需要更新，而对于 `i ≠ j`，
`Z_k[i,j] = S_{λ_1/ρ}(A_k[i,j]) * (1 - λ_2 / (ρ * sqrt(Σ_{k=1}^K S_{λ_1/ρ}(A_k[i,j])²)))_+`。

我们构建以下代码。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figaf_HTML.png](img/499043_1_En_5_Figaf_HTML.png)

**示例 52**
对于 `K = 2`，通过向数据 `X ∈ R^{N×p}` 添加噪声，我们生成相似的数据 `X' ∈ R^{N×p}`。对于数据 `X, X'` 和参数 `(λ_1, λ) = (10, 0.05), (10, 0.10), (3, 0.03)`，我们使用以下代码执行融合 Lasso JGL。
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figag_HTML.png](img/499043_1_En_5_Figag_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figah_HTML.png](img/499043_1_En_5_Figah_HTML.png)
![../images/499043_1_En_5_Chapter/499043_1_En_5_Figai_HTML.png](img/499043_1_En_5_Figai_HTML.png)

我们观察到，`λ_1` 的值越大，图越稀疏。另一方面，`λ_2` 的值越大，图越相似（图 5.7）。

我们执行组 Lasso JGL（图 5.8）。从示例中可以看出，与融合 Lasso JGL 相比几乎没有差异。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig7_HTML.png](img/499043_1_En_5_Fig7_HTML.png)

**图 5.7**
使用 `(λ_1, λ) = (10, 0.05), (10, 0.10), (3, 0.03)` 执行示例 52（融合 Lasso，`K = 2`）。我们观察到，`λ_1` 的值越大，图越稀疏，而 `λ_2` 的值越大，图越相似。

![../images/499043_1_En_5_Chapter/499043_1_En_5_Fig8_HTML.png](img/499043_1_En_5_Fig8_HTML.png)

**图 5.8**
使用 `(λ_1, λ) = (10, 0.01)` 执行示例 52（组 Lasso，`K = 2`）。

---
脚注
1
2

© 作者，根据 Springer Nature Singapore Pte Ltd. 的独家许可，2021
J. Suzuki
*使用数学和 Python 进行稀疏估计*
[`doi.org/10.1007/978-981-16-1438-5_6`](https://doi.org/10.1007/978-981-16-1438-5_6)

# 6. 矩阵分解




Joe Suzuki^(1  )(1)大阪大学工学研究科，日本大阪府丰中市 Joe Suzuki 邮箱：j-suzuki@sigmath.es.osaka-u.ac.jp

迄今为止，我们所说的 Lasso，是指在回归、分类和图模型中，如果某些变量的估计系数的绝对值显著较小，则将其设为零。在本章中，我们考虑处理矩阵。假设给定数据以矩阵形式呈现，例如在图像处理中。我们希望通过奇异值分解，用一个低秩矩阵来近似图像。然而，从矩阵中获取秩所需的函数并非凸函数。在本章中，我们引入了关于奇异值的矩阵范数，如核范数和谱范数，并将问题表述为凸优化问题，就像我们处理其他 Lasso 类问题一样。

我们列出几个矩阵运算公式，其中将大小为`n x n`的单位矩阵记为`I_n`。

1.  i. `||Z||_F`表示矩阵`Z`的 Frobenius 范数，即`Z ∈ R^{m×n}`中元素平方和的平方根。一般地，我们有
    ```
    ||Z||_F² = trace(Z^T Z)
    ```
    (6.1)
    事实上，因为`Z^T Z`的第(*i*, *j*)个元素`w_{i,j}`是`∑_{k=1}^n z_{k,i} z_{k,j}`，所以我们有
    ```
    trace(Z^T Z) = ∑_{i=1}^n w_{i,i} = ∑_{i=1}^n ∑_{k=1}^m z_{k,i}² = ||Z||_F²
    ```

2.  ii. 对于`l, m, n ≥ 1`以及矩阵`A = (a_{i,j}) ∈ R^{l×m}`、`B = (b_{i,j}) ∈ R^{m×n}`、`C = (c_{i,j}) ∈ R^{n×l}`，`ABC`和`BCA`的第(*i*, *j*)个元素分别为`u_{i,j} := ∑_{k=1}^m ∑_{h=1}^n a_{i,k} b_{k,h} c_{h,j}`和`v_{i,j} := ∑_{k=1}^n ∑_{h=1}^l b_{i,k} c_{k,h} a_{h,j}`。如果取它们的迹，我们有
    ```
    trace(ABC) = ∑_{i=1}^l u_{i,i} = ∑_{i=1}^l ∑_{k=1}^m ∑_{h=1}^n a_{i,k} b_{k,h} c_{h,i} = ∑_{i=1}^m v_{i,i} = trace(BCA)
    ```
    (6.2)

3.  iii. 我们可以选择相互正交的向量作为向量空间的基。如果相互正交的基中向量的长度都为 1，则称该基为标准正交基。`U ∈ R^{n×n}`的列`u_1, ..., u_n ∈ R^n`构成向量空间`R^n`的标准正交基，等价于`U^T U = U U^T = I_n`。此外，如果`U = [u_1, ..., u_n]`由标准正交列向量组成，对于`U_r = [u_{i(1)}, ..., u_{i(r)}] ∈ R^{n×r}`，其中`r ≤ n`且`1 ≤ i(1) ≤ ... ≤ i(r) ≤ n`，`U_r^T U_r ∈ R^{r×r}`是单位矩阵，但`U_r U_r^T ∈ R^{n×n}`不是。

## 6.1 奇异值分解

设`m ≥ n`且`Z ∈ R^{m×n}`。如果我们将非负定矩阵`Z^T Z ∈ R^{n×n}`的特征值和特征向量分别记为`λ_1 ≥ ... ≥ λ_n ∈ R`和`v_1, ..., v_n ∈ R^n`，则有
```
Z^T Z v_i = λ_i v_i
```
其中`v_1, ..., v_n ∈ R^n`具有单位长度。我们假设如果某些特征值相同，我们对其进行正交化，这意味着`v_1, ..., v_n ∈ R^n`构成一个标准正交基。那么，我们有
```
Z^T Z V = V D²
```
其中`V = [v_1, ..., v_n] ∈ R^{n×n}`，`D`是对角矩阵，其元素为`d_1 := √λ_1, ..., d_n := √λ_n`。由`V V^T = I_n`，我们有
```
Z^T Z = V D² V^T
```
(6.3)
假设`d_n > 0`，这意味着`D`是可逆矩阵。我们定义`U ∈ R^{m×n}`为
```
U := Z V D^{-1}
```
那么，`Z`可以写成`Z = U D V^T`，我们称之为`Z`的奇异值分解。由(6.3)和`V^T V = I_n`，我们有
```
U^T U = (Z V D^{-1})^T Z V D^{-1} = D^{-1} V^T Z^T Z V D^{-1} = D^{-1} V^T (V D² V^T) V D^{-1} = I_n
```
`Z^T Z`和`Z`的秩相同。事实上，对于任意`x ∈ R^n`，我们有
```
Z x = 0  =>  Z^T Z x = 0
Z^T Z x = 0  =>  x^T Z^T Z x = 0  =>  ||Z x||² = 0  =>  Z x = 0
```
`Z ∈ R^{m×n}`和`Z^T Z ∈ R^{n×n}`的核空间相同，且列数相等。因此，满足`d_r > 0, d_{r+1} = 0`的`r`值与`Z`的秩一致。




我们现在考虑一般情况 `r ≤ n`。令 `V_r := [v_1, ..., v_r] ∈ ℝ^{n×r}`，`D_r ∈ ℝ^{r×r}` 为对角矩阵，其元素为 `d_1, ..., d_r`。那么，如果我们将 `D_r V_r^T ∈ ℝ^{r×n}`（秩为 `r`）的行向量 `d_1 v_1^T, ..., d_r v_r^T ∈ ℝ^n` 视为 `Z` 的行 `z_i ∈ ℝ^n (i = 1, ..., m)` 的一组基，我们发现存在唯一的 `u_{i,j} ∈ ℝ` 使得 `z_i = Σ_{j=1}^r u_{i,j} d_j v_j^T`。因此，存在唯一的 `U_r = (u_{i,j}) ∈ ℝ^{m×r}` 使得 `Z = U_r D_r V_r^T`。

此外，(6.3) 意味着 `U_r^T U_r = I_r`。事实上，令 `V_{n-r}` 为 `V` 中排除 `V_r` 后的子矩阵。由 `V_r^T V_r = I_r` 和 `V_r^T V_{n-r} = O ∈ ℝ^{r×(n-r)}`，我们有

```
Z^T Z = V D² V^T
⇔ V_r D_r U_r^T U_r D_r V_r^T = V D² V^T
⇔ V^T V_r D_r U_r^T U_r D_r V_r^T V = D²
⇔ [D_r; O] U_r^T U_r [D_r, O] = [D_r², O; O, O]
⇔ U_r^T U_r = I_r .
```

因此，该分解在特征空间 `V` 的基的选择意义下是唯一的（我们通常将其写为 `Z = Σ_{i=1}^r d_i u_i v_i^T`）。

如果 `Z ∈ ℝ^{m×n} (m < n)`，在得到 `Ū ∈ ℝ^{n×m}`、`D ∈ ℝ^{m×m}` 和 `V̄ ∈ ℝ^{m×m}` 使得 `Z^T = Ū D V̄^T` 后，我们将其重写为 `Z = (Ū D V̄^T)^T = V̄ D Ū^T`。如果我们将 `Z` 写为 `Z = U D V^T`，那么 `U = V̄ ∈ ℝ^{m×m}`，`D ∈ ℝ^{m×m}`，`V = Ū ∈ ℝ^{n×m}`，此时 `V` 不是方阵。



示例 53
对于 $Z=\left[ \begin{array}{c@{\quad }c} 0&{}-2\\ 5&{}-4\\ -1&{}1 \end{array} \right] $，我们使用以下代码对 *Z* 和 $Z^T$ 执行奇异值分解。如果我们转置 *Z*，那么 *U* 和 *V* 会互换。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figa_HTML.png](img/499043_1_En_6_Figa_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figb_HTML.png](img/499043_1_En_6_Figb_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figc_HTML.png](img/499043_1_En_6_Figc_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figd_HTML.png](img/499043_1_En_6_Figd_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Fige_HTML.png](img/499043_1_En_6_Fige_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figf_HTML.png](img/499043_1_En_6_Figf_HTML.png)

示例 54
如果 $Z\in {\mathbb R}^{n\times n}$ 是对称矩阵，那么 $Z^TZ=Z²$ 的特征值是 *Z* 特征值的平方。事实上，由
$$\det (Z²-tI)=\det (Z-\sqrt{t}I)\det (Z+\sqrt{t}I)\ ,$$
$\det (Z-\sqrt{t}I)=0,\ \det (Z+\sqrt{t}I)=0$ 的解 $\lambda _1,\ldots ,\lambda _n$ 对应于 $\pm \sqrt{t}$，它们是 *Z* 的特征值，而 $\det (Z²-tI)=0$ 对于 $t\ge 0$ 的解是它们的平方。对于 $t<0$，$Z²-tI$ 是正定矩阵，且 $\det (Z²-tI)>0$。

另一方面，如果我们对 *Z* 进行奇异值分解，那么 *D* 是一个对角矩阵，其元素为 $|\lambda _1|,\ldots ,|\lambda _n|$（*Z* 特征值的绝对值）。因此，如果我们比较特征值分解 $Z=WDW^T$ 和奇异值分解 $Z=UDV^T$，那么我们有
$$\begin{aligned} \lambda _i\ge 0&\ \Longleftrightarrow \ u_i=v_i=w_i \\ \lambda _i< 0&\ \Longleftrightarrow \ u_i=w_i,\ v_i=-w_i\ \mathrm{or}\ u_i=-w_i,\ v_i=w_i \end{aligned}$$
其中 $w_i\in {\mathbb R}^n$ 是与 $u_i,v_i$ 相关的特征向量。如果 *Z* 是非负定矩阵，这些分解是相同的。下面我们对矩阵 $Z=\left[ \begin{array}{c@{\quad }c} 0&5\\ 5&{}-1 \end{array} \right] $ 执行奇异值分解和特征值分解。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figg_HTML.png](img/499043_1_En_6_Figg_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figh_HTML.png](img/499043_1_En_6_Figh_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figi_HTML.png](img/499043_1_En_6_Figi_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figj_HTML.png](img/499043_1_En_6_Figj_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figk_HTML.png](img/499043_1_En_6_Figk_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figl_HTML.png](img/499043_1_En_6_Figl_HTML.png)

## 6.2 Eckart-Young 定理

我们在此陈述 Eckart-Young 定理，该定理在近似低秩替代矩阵中起着至关重要的作用。

### 命题 18

（Eckart-Young 定理）设 $m\le n$。给定观测值 $Z=UDV^T \in {\mathbb R}^{m\times n}$，其中 $U\in {\mathbb R}^{m\times m}$，$V\in {\mathbb R}^{m\times n}$，且 *Z* 的秩为 *m$。使得 $\Vert Z-M\Vert _F$ 最小化的秩至多为 *r* 的矩阵 $M\in {\mathbb R}^{m\times n}$ 由 $UD_rV^T$ 给出，其中 $D_r\in {\mathbb R}^{m\times m}$ 是通过将 $D\in {\mathbb R}^{m\times m}$ 中的元素 $d_{r+1},\cdots ,d_n$ 置零得到的。

证明见附录。

我们可以构建一个函数 `svd.r`，通过秩 *r* 来近似矩阵 `z`，如下所示。它仅减小 *D* 的对角线元素，除了前 *d* 个元素。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figm_HTML.png](img/499043_1_En_6_Figm_HTML.png)

示例 55
执行函数 `svd.r`，我们检查其行为。我们在图 6.1 中展示输出。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Fign_HTML.png](img/499043_1_En_6_Fign_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Fig1_HTML.png](img/499043_1_En_6_Fig1_HTML.png)

图 6.1

我们比较了执行 `svd.r(z,r)` 后得到的矩阵与原始 `z`。水平轴和垂直轴分别显示 *r* 和 Frobenius 范数平方的差异。

示例 56
以下代码用于从原始 `lion.jpg` 获取另一个较低秩的图像文件。通常，如果图像采用 *JPG* 格式，那么每个像素取 256 个灰度值。此外，如果图像是彩色的，我们拥有蓝色、红色和绿色像素的每个信息。例如，如果显示尺寸为 $480\times 360$ 像素，那么它总共有 $480\times 360\times 3$ 个像素。以下代码针对秩 $r=2,5,10,20,50,100$ 执行（图 6.2）。在执行该过程之前，我们需要预先在当前文件夹下生成一个文件夹 `/compressed`。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figo_HTML.png](img/499043_1_En_6_Figo_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Fig2_HTML.png](img/499043_1_En_6_Fig2_HTML.png)

图 6.2

我们使用几个秩 *r* 来近似图像文件 `lion.jpg` 的红色、绿色和蓝色矩阵表示。我们观察到，秩越低，近似图像越不清晰。



对于下一节，我们假设以下情况。假设矩阵 $Z\in {\mathbb R}^{m\times n}$ 中由 $\Omega \subseteq \{1,\ldots ,m\}\times \{1,\ldots ,n\}$ 索引的位置被观测到。给定 $z_{i,j} \ ((i,j)\in \Omega )$，我们希望找到一个秩至多为 $r$ 的矩阵 $M\in {\mathbb R}^{m\times n}$，使得 $M-Z$ 的 Frobenius 范数最小化，即使得下式最小化的 $M$
$$
\begin{aligned} \Vert Z-M\Vert ²_F+\lambda r \end{aligned}
$$
(6.4) 其中 $\lambda >0$。

如果我们固定秩 $r$（这等价于固定某个 $\lambda$），问题就转化为寻找一个秩为 $r$ 的矩阵 $M$，使得
$$
\sum _{(i,j)\in \Omega }(z_{i,j}-m_{i,j})²
$$
最小化。为此，我们定义符号 $[\Omega ,\cdot ,\cdot ]$：对于矩阵 $A=(a_{i,j}),\ B=(b_{i,j})\in {\mathbb R}^{m\times n}$，$[\Omega ,A,B]$ 的 $(i, j)$ 元素为
$$
\left\{ \begin{array}{ll} a_{i,j},&\ (i,j)\in \Omega \\ b_{i,j},&\ (i,j)\not \in \Omega \\ \end{array} \right.
$$

我们将通过奇异值分解将矩阵 $A$ 近似为秩 $r$ 所得到的矩阵记为 $\mathrm{svd}(A,r)$。首先，我们随机初始化矩阵，并重复更新
$$
\begin{aligned} M\leftarrow \mathrm{svd}([\Omega ,Z,M],r)\ . \end{aligned}
$$
(6.5) 例如，我们构建以下过程（此过程会停止在局部最优解，无法收敛到使 (6.4) 最小化的全局最优 $M$）。函数 `+mask+` 对观测位置和未观测位置分别取值 1 和 0；因此，`+1 - mask+` 取相反的值。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figp_HTML.png](img/499043_1_En_6_Figp_HTML.png)

示例 57

为了获得使 (6.4) 最小化的 $M$，我们重复更新 (6.5)。在内层循环中，秩被近似为 $r$，并对未观测值进行 10 次预测。在外层循环中，为了防止陷入局部解，我们改变初始值并执行 5 次，以找到使差值的 Frobenius 范数最小化的解。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figq_HTML.png](img/499043_1_En_6_Figq_HTML.png)

如 (6.4) 所示的优化问题之所以困难，主要原因是计算秩的运算不是凸的。我们证明以下命题

> 对于任意 $A,B\in {\mathbb R}^{m\times n}$ 和 $0<\alpha <1$，
> $$
> \begin{aligned} \mathrm{rank}(\alpha A+(1-\alpha )B)\le \alpha \cdot \mathrm{rank}\,A+(1-\alpha )\,\mathrm{rank}\,B \end{aligned}
> $$
> (6.6)

是错误的，这意味着 (6.4) 的优化问题不是凸的。

示例 58

以下是 (6.6) 的一个反例。如果
$$
\alpha =0.5, \quad A=\left[ \begin{array}{c@{\quad }c} 1&{}0\\ 0&{}0 \end{array} \right] , \quad \ \mathrm{and}\ \ B= \left[ \begin{array}{c@{\quad }c} 0&{}0\\ 0&{}1 \end{array} \right] \ .
$$
则 (6.6) 左边和右边的秩分别为二和一。

## 6.3 范数

如果函数 $\Vert \cdot \Vert : {\mathbb R}^n\rightarrow {\mathbb R}$ 满足
$$
\begin{aligned}\begin{gathered} \Vert \alpha a\Vert =|\alpha | \, \Vert a\Vert \\ \Vert a\Vert = 0 \ \Longleftrightarrow \ a=0\\ \Vert a+b\Vert \le \Vert a\Vert +\Vert b\Vert \end{gathered}\end{aligned}
$$
对于 $\alpha \in {\mathbb R}$，$a,b\in {\mathbb R}^n$，则我们称其为范数。本书中讨论的 L1 和 L2 范数都满足这些条件。我们注意到范数是凸函数。事实上，根据第一个和最后一个条件，对于 $0\le \alpha \le 1$，我们有
$$
\Vert \alpha a+(1-\alpha )b\Vert \le \Vert \alpha a\Vert +\Vert (1-\alpha ) b\Vert = \alpha \Vert a\Vert +(1-\alpha ) \Vert b\Vert \ .
$$
那么，$\Vert b\Vert _*:=\sup _{\Vert a\Vert \le 1}\langle a,b \rangle$ 也满足上述三个条件。事实上，如果 $b$ 中有一个元素非零，那么对于任何在 $b$ 的每个非零元素上与其符号相同的 $a$，我们有 $\langle a,b\rangle >0$。因此，$\Vert b\Vert _*=0\Longleftrightarrow b=0$。此外，我们有
$$
\sup _{\Vert a\Vert \le 1}\langle a,b+c \rangle \le \sup _{\Vert a\Vert \le 1}\langle a,b \rangle + \sup _{\Vert a\Vert \le 1}\langle a,c \rangle \ .
$$
我们将这样的范数 $\Vert \cdot \Vert _*$ 视为 $\Vert \cdot \Vert$ 的对偶范数。

此外，对于矩阵，我们可以类似地定义范数及其对偶形式。下文中，我们用 $d_i(M)$ 表示矩阵 $M\in {\mathbb R}^{m\times n}$ 的第 $i$ 个奇异值。设 $m\ge n$。我们考虑
$$
\Vert M\Vert ^*:=\sup _{\Vert x\Vert _2\le 1}\Vert Mx\Vert _2
$$
为矩阵 $M$ 的谱范数，它也是一个范数：
$$
\sup _{\Vert x\Vert _2\le 1}\Vert (M_1+M_2)x\Vert _2\le \sup _{\Vert x\Vert _2\le 1}\Vert M_1x\Vert _2 +\sup _{\Vert x\Vert _2\le 1}\Vert M_2x\Vert _2
$$

命题 19

矩阵 $M$ 的谱范数 $\Vert M\Vert ^*$ 等于 $M$ 的最大奇异值 $d_1(M)$。



证明我们有
$$\sup _{\Vert x\Vert _2\le 1}\Vert Mx\Vert _2=\sup _{\Vert x\Vert _2\le 1}\Vert UDV^Tx\Vert _2= \sup _{\Vert x\Vert _2\le 1}\Vert DV^Tx\Vert _2= \sup _{\Vert y\Vert _2\le 1}\Vert Dy\Vert _2=d_1(M)\ , $$
其中我们用到了
$$\Vert UDV^Tx\Vert ²=x^TVDU^TUDV^Tx=\Vert DV^Tx\Vert ²$$
以及
$$y^Ty=x^TVV^Tx=x^Tx$$
对于
$$y=V^Tx$$
（
$$y=[1,0,\ldots ,0]^T$$
满足最后一个等式）。
$$\square $$
我们定义矩阵
$$M\in {\mathbb R}^{m\times n}$$
的范数
$$\Vert \cdot \Vert $$
的对偶范数为
$$\Vert M\Vert _*:=\sup _{\Vert Q\Vert \le 1}\langle M,Q \rangle \ ,$$
其中内积
$$\langle M,Q \rangle $$
是
$$M^TQ$$
的迹。我们将*M*的谱范数的对偶
$$\Vert M\Vert _*$$
称为核范数。

我们陈述一个在推导本节结论中起重要作用的不等式。

命题 20 对于矩阵
$$Q,M\in {\mathbb R}^{m\times n}$$
，如果
$$d_1(M),\ldots ,d_n(M)$$
是*M*的奇异值，那么我们有
$$\langle Q,M \rangle \le \Vert Q\Vert ^* \sum _{i=1}^nd_i(M)\ ,$$
其中等式成立当且仅当
$${d}_1(Q)=\cdots ={d}_r(Q)\ge {d}_{r+1}(Q)\ge \cdots \ge {d}_{n}(Q)$$
并且对于每个
$$i=1,\ldots ,r$$
，要么
$$u_i(Q)=u_i(M), v_i(Q)=v_i(M)$$
要么
$$u_i(Q)=-u_i(M), v_i(Q)=-v_i(M)$$
，其中我们对*M*和*Q*进行了奇异值分解：
$$M=\sum _{i=1}^n {d}_i(M){u}_i(M){v}_i(M)$$
，
$$Q=\sum _{i=1}^n {d}_i(Q){u}_i(Q){v}_i(Q)$$
。

证明见附录。

命题 21

矩阵*M*的核范数
$$\Vert M\Vert _*$$
等于*M*的奇异值之和
$$\sum _{i=1}^nd_i(M)$$
。

证明 如果*M*的奇异值分解为
$$M=UDV^T$$
，根据 (6.2)，对于
$$Q=UV^T$$
，我们有
$$\begin{aligned} \langle Q,M \rangle= & {} \langle UV^T,UDV^T \rangle =\mathrm{trace}(VU^TUDV^T)=\mathrm{trace}(V^TVU^TUD)\\= & {} \mathrm{trace}\,D=\sum _{i=1}^r d_i(M), \end{aligned}$$
其中
$$d_i(M)$$
是*M*的第*i*个奇异值。由于*Q*的最大特征值为 1，只需证明
$$\sup _{d_1(Q)\le 1}\langle Q,M \rangle \sum _{i=1}^n d_i(M)$$
。然而，根据命题 20，我们有
$$\sup _{d_1(Q)\le 1}\langle Q,M \rangle \le \sup _{d_1(Q)\le 1}\sum _{i=1}^n d_i(M) d_1(Q)=\sum _{i=1}^n d_i(M)\ ,$$
这就完成了证明。
$$\square $$

特别地，核范数
$$\Vert \cdot \Vert _*$$
是凸的。注意命题 20 可以写成
$$\Vert M\Vert _*\Vert Q\Vert ^*\ge \langle M,Q \rangle $$
。



接下来，我们考虑满足以下条件的矩阵集合 $G\in {\mathbb R}^{m\times n}$：对于任意 $B\in {\mathbb R}^{m\times n}$，有
$$
\begin{aligned} \Vert B\Vert _*\ge \Vert A\Vert _*+ \langle G,B-A \rangle \end{aligned}
$$
(6.7)
该集合是 $\Vert \cdot \Vert _*$ 在 $A\in {\mathbb R}^{m\times n}$ 处的一个次导数。

**命题 22** 设 $r\ge 1$ 为 $A$ 的秩。$G=\sum _{i=1}^nd_i(G)u_i(G)v_i(G)^T$ 是核范数 $\Vert \cdot \Vert _*$ 在矩阵 $A\in {\mathbb R}^{m\times n}$ 处的次导数的充要条件如下：
$$
\begin{aligned}\begin{gathered} d_1(G)=\cdots =d_r(G)=1\\ 1\ge d_{r+1}(G)\ge \cdots \ge d_n(G)\ge 0\\ \mathrm{对于每个}\ i=1,\ldots ,r,\ \mathrm{要么}\ u_i(G)=u_i(A), v_i(G)=v_i(A),\ \mathrm{要么}\\ u_i(G)=-u_i(A), v_i(G)=-v_i(A)。 \end{gathered}\end{aligned}
$$

*证明.* 我们先证明必要性。由于 (6.7) 在 $B$ 为零矩阵时也必须成立，我们有
$$
\langle G,A \rangle \ge \Vert A\Vert _*\ .
$$
结合命题 20 和 21，我们有
$$
\begin{aligned} \Vert A\Vert _*\Vert G\Vert ^*\ge \Vert A\Vert _*\ , \end{aligned}
$$
(6.8)
这意味着 $\Vert G\Vert ^*\ge 1$。另一方面，如果我们将 $B=A+u_*v_*^T$ 代入 (6.7)，其中 $u_*,v_*$ 是 $G$ 的最大奇异值对应的左右奇异向量，那么我们有
$$
\Vert A+u_*v_*^T\Vert _*\ge \Vert A\Vert _*+\langle G,u_*v_*^T \rangle \ .
$$
因为 $\Vert \cdot \Vert _*$ 是凸的（满足三角不等式），我们有
$$
\Vert A\Vert _*+\Vert u_*v_*^T\Vert _* \ge \Vert A\Vert _*+\Vert G\Vert ^*\ ,
$$
这意味着 $\Vert G\Vert ^*\le 1$。由 (6.8) 的等式以及命题 20 和 $d_1(G)=\Vert G\Vert ^*$，必要性得证。

接下来我们证明充分性。如果我们将 $M=B$ 和 $Q=G$ 代入命题 20，当 $\Vert G\Vert ^*=1$ 时，我们有
$$
\begin{aligned} \Vert B\Vert _*\ge \langle G,B \rangle \ . \end{aligned}
$$
(6.9)
此外，在推导出的必要条件下，我们有
$$
\begin{aligned} \langle G,A\rangle =\mathrm{trace}(\sum _{i=1}^rv_i(A)d_iu_i(A)^T\sum _{i=1}^nu_i(G)v_i(G)^T)=\sum _{i=1}^r d_i=\Vert A\Vert _* \ . \end{aligned}
$$
(6.10)
因此，(6.9) 和 (6.10) 意味着 (6.7)，证明完成。$\square$

## 6.4 低秩估计的稀疏估计



在前面的章节中，我们已经证明了矩阵 $M$ 的核范数 $\Vert M\Vert _*=\sum _{i=1}^nd_i(M)$ 是凸函数，并推导了其子导数。接下来，我们将求解使以下目标函数最小化的矩阵 $M\in {\mathbb R}^{m\times n}$：
$$
\begin{aligned} L:=\frac{1}{2}\sum _{(i,j)\in \Omega }(z_{i,j}-m_{i,j})²+\lambda \Vert M\Vert _* \end{aligned}
$$
(6.11)
其中 $Z\in {\mathbb R}^{m\times n}$，$\Omega \subseteq \{(i,j) \mid i=1,\ldots ,n,\ j=1,\ldots ,n\}$，且 $\lambda >0$ [19]。

根据命题 22，当 $M$ 的秩为 $r$ 时，$\Vert \cdot \Vert _*$ 在 $M:=\sum _{i=1}^n d_i u_i v_i^T$ 处的子导数 $G$ 为：
$$
G=\sum _{i=1}^ru_iv_i^T+\sum _{i=r+1}^n\tilde{d}_i\tilde{u}_i \tilde{v}_i^T
$$
其中 $\tilde{u}_{r+1},\ldots ,\tilde{u}_n$ 和 $\tilde{v}_{r+1},\ldots ,\tilde{v}_n$ 是与 $G$ 的奇异值 $1\ge \tilde{d}_{r+1}\cdots \tilde{d}_n$ 相对应的奇异向量。

因此，如果我们对等式 (6.11) 两边关于矩阵 $M=(m_{i,j})$ 求导，可得：
$$
[\Omega , \ M-Z, \ 0]+\lambda G\ ,
$$
其中对 $m_{i,j}$ 求导得到的值为 $\displaystyle \frac{\partial L}{\partial m_{i,j}}$。

接下来，我们证明当 $M$ 的秩 $r<n,m$ 时，$\Vert M\Vert _*$ 无法在没有子导数的情况下对 $M$ 求导。如果我们将 $M$ 写为 $M=\sum _{i=1}^r u_id_iv_i^T$，对于 $\epsilon >0$，我们有：
$$
\frac{\Vert M+\epsilon u_jv_j^T\Vert _*-\Vert M\Vert _*}{\epsilon }=\frac{\sum _{i=1}^rd_i+\epsilon \Vert u_jv_j^T\Vert _*-\sum _{i=1}^rd_i}{\epsilon } =1
$$
$$
\frac{\Vert M-\epsilon u_jv_j^T\Vert _*-\Vert M\Vert _*}{-\epsilon }=\frac{\sum _{i=1}^rd_i-\epsilon \Vert u_jv_j^T\Vert _*-\sum _{i=1}^rd_i}{-\epsilon } =1
$$
其中 $j=1,\ldots ,r$。另一方面，由于当 $j=r+1,\ldots ,n$ 时 $d_j=0$，如果我们从 $M$ 中减去 $\epsilon u_jv_j^T$，那么由于奇异值不能为负，其中一个奇异向量会乘以 $-1$，从而得到 $d_j=\epsilon$。如果我们向 $M$ 加上 $\epsilon u_jv_j^T$，则得到 $d_j=\epsilon$。

假设我们仅在位置 $\Omega \subseteq \{1,\ldots ,m\}\times \{1,\ldots ,n\}$ 处有观测值 $Z\in {\mathbb R}^{m\times n}$，并且我们对 (6.11) 关于 $M=(m_{i,j})$ 取子导数，得到以下方程：
$$
\begin{aligned}{}[\Omega , M-Z,0]+\lambda \left( \sum _{i=1}^ru_iv_i^T+\sum _{k=r+1}^n d_k\tilde{u}_k\tilde{v}_k^T \right) =0\ . \end{aligned}
$$
(6.12)

Mazumder 等人 [19] 证明，当从任意初始值 $M_0$ 开始，并通过以下方式更新 $M_t$：
$$
\begin{aligned} M_{t+1}\leftarrow S_\lambda ([\Omega ,Z,M_t])\ \end{aligned}
$$
(6.13)
直至收敛时，等式 (6.13) 中 $M$ 的两边会重合。这个矩阵 $M$ 满足 (6.12)，其中 $S_\lambda (W)$ 表示一个矩阵，其奇异值 $d_i$（$i=1,\ldots ,n$）被替换为：若 $d_i\ge \lambda$ 则为 $d_i-\lambda$，否则为零。因此，对 $[\Omega ,Z,M]$ 进行奇异值分解，并从奇异值 $d_k$ 中减去 $\min \{\lambda ,d_k\}$，使得得到的奇异值为非负数。

注意，如果在更新 (6.13) 中令 $M_{t+1}=M_{t}=M$，则可以得到 (6.12)。

例如，我们可以构建函数 `soft_svd`，该函数在给定 $Z=UDV^T$ 时返回 $Z'=UD'V^T$，其中 $D$ 和 $D'$ 是对角矩阵，其对角线元素分别为 $d_k$ 和 $d_k':=\max \{d_k-\lambda ,0\}$，$k=1,\ldots .n$。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figr_HTML.png](img/499043_1_En_6_Figr_HTML.png)

那么，更新 (6.13) 可以构建如下：

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figs_HTML.png](img/499043_1_En_6_Figs_HTML.png)

![../images/499043_1_En_6_Chapter/499043_1_En_6_Fig3_HTML.png](img/499043_1_En_6_Fig3_HTML.png)

图 6.3



我们从一张未遮蔽`lion.jpg`位置![$$\Omega $$](img/499043_1_En_6_Chapter_TeX_IEq212.png)的图像中，获得使(6.11)最小化的图像，其中![$$p=0.25,0.5,0.75$$](img/499043_1_En_6_Chapter_TeX_IEq213.png)是（未遮蔽）观测值的比例，![$$\lambda $$](img/499043_1_En_6_Chapter_TeX_IEq214.png)是(6.11)中的参数，且![$$\lambda $$](img/499043_1_En_6_Chapter_TeX_IEq215.png)的值越大，秩越低。

### 示例 59

对于与示例 55 相同的图像，我们构建一个过程，使得在遮蔽部分区域时能够恢复整个图像。更准确地说，我们对![$$p=0.5, 0.25$$](img/499043_1_En_6_Chapter_TeX_IEq216.png)和![$$\lambda =0.5, 0.1$$](img/499043_1_En_6_Chapter_TeX_IEq217.png)应用函数`soft_svd`和`mat_lasso`来恢复图像（图 6.3），其中![$$\lambda $$](img/499043_1_En_6_Chapter_TeX_IEq218.png)的值越大，秩越低。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figt_HTML.png](img/499043_1_En_6_Figt_HTML.png)

## 附录 命题证明

### 命题 18

（Eckart-Young 定理）设![$$m\le n$$](img/499043_1_En_6_Chapter_TeX_IEq219.png)。给定观测值![$$Z=UDV^T \in {\mathbb R}^{m\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq220.png)，其中![$$U\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq221.png)，![$$V\in {\mathbb R}^{m\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq222.png)，且`Z`的秩为`m`。秩至多为`r`且使![$$\Vert Z-M\Vert _F$$](img/499043_1_En_6_Chapter_TeX_IEq224.png)最小化的![$$M\in {\mathbb R}^{m\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq223.png)由![$$UD_rV^T$$](img/499043_1_En_6_Chapter_TeX_IEq225.png)给出，其中![$$D_r\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq226.png)是通过将![$$D\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq228.png)中的元素![$$d_{r+1},\cdots ,d_n$$](img/499043_1_En_6_Chapter_TeX_IEq227.png)置零得到的。

### 证明

在下文中，我们假设![$$Z\in {\mathbb R}^{m\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq229.png) ![$$(m\le n)$$](img/499043_1_En_6_Chapter_TeX_IEq230.png)的奇异值分解可以写为![$$Z=UDV^T$$](img/499043_1_En_6_Chapter_TeX_IEq231.png)，其中![$$(U\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq232.png)，![$$D\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq233.png)，且![$$V\in {\mathbb R}^{n \times m})$$](img/499043_1_En_6_Chapter_TeX_IEq234.png)。

如果![$$M\in {\mathbb R}^{m\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq235.png)的秩为`r`，则存在![$$Q\in {\mathbb R}^{m\times r}$$](img/499043_1_En_6_Chapter_TeX_IEq236.png)和![$$A\in {\mathbb R}^{r\times n}$$](img/499043_1_En_6_Chapter_TeX_IEq237.png)使得![$$M=QA$$](img/499043_1_En_6_Chapter_TeX_IEq238.png)且![$$Q^TQ=I$$](img/499043_1_En_6_Chapter_TeX_IEq239.png)。事实上，由于秩为`r`，我们可以取`Q`的每一列![$$Q_i$$](img/499043_1_En_6_Chapter_TeX_IEq240.png) ![$$(i=1,\ldots ,r)$$](img/499043_1_En_6_Chapter_TeX_IEq241.png)作为基，而`M`的第`j`列![$$(j=1,\ldots ,n)$$](img/499043_1_En_6_Chapter_TeX_IEq242.png)可以写为![$$\sum _{i=1}^rQ_ia_{i,j}$$](img/499043_1_En_6_Chapter_TeX_IEq243.png)。

那么，最优的![$$A=(a_{i,j})$$](img/499043_1_En_6_Chapter_TeX_IEq244.png)可以使用`Q`写为![$$Q^TZ$$](img/499043_1_En_6_Chapter_TeX_IEq245.png)。事实上，如果我们对

![$$\displaystyle \frac{1}{2}\Vert Z-QA\Vert _F²=\frac{1}{2}\sum _{i=1}^m\sum _{j=1}^n(z_{ij}-\sum _{k=1}^rq_{i,k}a_{k,j})²$$](img/499043_1_En_6_Chapter_TeX_Equ50.png)

关于`A`的元素![$$a_{p,q}$$](img/499043_1_En_6_Chapter_TeX_IEq246.png)求导，那么它变为![$$\displaystyle -\sum _{i=1}^m(z_{i,q}-\sum _{k=1}^rq_{i,k}a_{k,q})q_{i,p}$$](img/499043_1_En_6_Chapter_TeX_IEq247.png)，这是![$$-Q^T(Z-QA)=-Q^TZ+A$$](img/499043_1_En_6_Chapter_TeX_IEq248.png)的第(`p`, `q`)个元素。

此外，对于![$$\Sigma =ZZ^T$$](img/499043_1_En_6_Chapter_TeX_IEq249.png)和![$$M:=QQ^TZ$$](img/499043_1_En_6_Chapter_TeX_IEq250.png)，我们有

![$$\Vert Z-M\Vert _F²=\Vert Z^T(I-QQ^T)\Vert _F²=\mathrm{trace}\,\Sigma -\mathrm{trace}(Q^T\Sigma Q)\ ,$$](img/499043_1_En_6_Chapter_TeX_Equ51.png)

这意味着问题简化为寻找使![$$\mathrm{trace}(Q^T\Sigma Q)$$](img/499043_1_En_6_Chapter_TeX_IEq251.png)最大化的`Q`值。事实上，我们从(6.1)推导出

![$$\Vert Z^T(I-QQ^T)\Vert _F²=\mathrm{trace}((I-QQ^T)\Sigma (I-QQ^T))\ ,$$](img/499043_1_En_6_Chapter_TeX_Equ52.png)

且右侧可以转换为

![$$\mathrm{trace}((I-QQ^T)²\Sigma )=\mathrm{trace}((I-QQ^T)\Sigma ) =\mathrm{trace}\, \Sigma -\mathrm{trace}(Q^T\Sigma Q)\ , $$](img/499043_1_En_6_Chapter_TeX_Equ53.png)

其中第一个和最后一个变量使用了(6.2)。因此，问题进一步简化为最大化![$$\mathrm{trace}(Q^T\Sigma Q)$$](img/499043_1_En_6_Chapter_TeX_IEq252.png)。然后，利用![$$U^TU=UU^T=I$$](img/499043_1_En_6_Chapter_TeX_IEq253.png)，![$$Q^TQ=I$$](img/499043_1_En_6_Chapter_TeX_IEq254.png)和![$$R:=U^TQ\in {\mathbb R}^{m\times r}$$](img/499043_1_En_6_Chapter_TeX_IEq255.png)，从

![$$Q^T\Sigma Q=Q^TUD²U^TQ=R^TD² R\ ,$$](img/499043_1_En_6_Chapter_TeX_Equ54.png)

问题简化为在![$$R^TR=Q^TUU^TQ=Q^TQ=I$$](img/499043_1_En_6_Chapter_TeX_IEq257.png)条件下最大化![$$\mathrm{trace}(R^TD² R)$$](img/499043_1_En_6_Chapter_TeX_IEq256.png)。

此外，如果我们令![$$H:=RR^T\in {\mathbb R}^{m\times m}$$](img/499043_1_En_6_Chapter_TeX_IEq258.png)并将其第(`i`, `j`)个元素写为![$$h_{i,j}$$](img/499043_1_En_6_Chapter_TeX_IEq259.png)，那么，正如我们将看到的，![$$h_{1,1}=\cdots =h_{r,r}=1$$](img/499043_1_En_6_Chapter_TeX_IEq260.png)和![$$h_{r+1,r+1}=\cdots =h_{m,m}=0$$](img/499043_1_En_6_Chapter_TeX_IEq261.png)是最优解。



如果我们应用 (6.2)，那么我们有
$$\mathrm{trace}\, H =\mathrm{trace} (RR^T)=\mathrm{trace} (R^TR)=r\ .$$
由 $$h_{i,j}=\sum _{k=1}^rr_{i,k}r_{j,k}$$，我们有 $$h_{i,i}=\sum _{k=1}^rr_{i,k}²\ge 0$$。此外，如果我们将其与通过向 $$R\in {\mathbb R}^{m\times r}$$ 添加 $$m-r$$ 列而得到的 $$S\in {\mathbb R}^{m\times m}$$ $$S^TS=SS^T=I_m$$ 进行比较，那么 $$h_{i,i}$$ 是 *R* 沿第 *i* 行的列的平方和，且不超过 1。因为 $$R^TD²R$$ 的第 (*i*, *j*) 个元素是 $$\sum _{k=1}^mr_{k,i}r_{k,j}d_{k}²$$，由 (6.2)，迹为
$$\mathrm{trace}(R^TD²R)= \mathrm{trace}(RR^TD²)=\sum _{i=1}^mh_{i,i}d_i²$$
由 $$R^TR=I_r$$，我们有 $$\sum _{i=1}^mh_{i,i}=\sum _{i=1}^m\sum _{j=1}^rr_{i,j}²=r$$。因此，$$h_{1,1}=\cdots =h_{r,r}=1$$ 且 $$h_{r+1,r+1}=\cdots =h_{m,m}=0$$ 是解。

那么，对于 $$i=r+1,\ldots ,m$$，$$h_{i,i}=0$$ 意味着 $$\sum _{j=1}^r r_{i,j}²=0$$，即 $$r_{i,j}=0 \ (j=1,\ldots ,r)$$。因此，这个 *R* 可以使用任意正交矩阵 $$R_r\in {\mathbb R}^{r\times r}$$ 写成 $$R= \left[ \begin{array}{c} R_r\\ O \end{array} \right] \in {\mathbb R}^{m\times r}$$，其中 $$O\in {\mathbb R}^{r\times (m-r)}$$ 是零矩阵。

注意，通过将 *U* 的前 *r* 列以外的列替换为零而获得的矩阵 $$U_r$$ 是对应于解的 *Q*。事实上，对于 $$U=[U_r \ U_{m-r}] $$，$$U_r\in {\mathbb R}^{m\times r}$$，$$U_{m-r}\in {\mathbb R}^{m\times (m-r)}$$，以及 $$Q\in {\mathbb R}^{m\times r}$$，我们有 $$\left[ \begin{array}{c} R_r\\ O \end{array} \right] = \left[ \begin{array}{c} U_r^T\\ U_{m-r}^T \end{array} \right] Q$$ 且 $$Q= \left[ \begin{array}{c@{\quad }c} U_r&amp;U_{m-r} \end{array} \right] \left[ \begin{array}{c} R_r\\ O \end{array} \right] =U_rR_r $$。

最后，我们有
$$\begin{aligned} M= & {} QQ^TZ=U_rU_r^TZ= U_rU_r^T [U_r \ U_{m-r}] DV^T\\= & {} U_r [I \ O] DV^T= \left[ \begin{array}{c@{\quad }c} U_r&amp;U_{m-r} \end{array} \right] \left[ \begin{array}{c@{\quad }c} D_r&amp;{}O\\ O&amp;{}O \end{array} \right] V^T=UD_rV^T\ , \end{aligned}$$
这完成了证明。$$\square $$

**命题 20**
对于矩阵 $$Q,M\in {\mathbb R}^{m\times n}$$，如果 $$d_1(M),\ldots ,d_n(M)$$ 是 *M* 的奇异值，那么我们有
$$\langle Q,M \rangle \le \Vert Q\Vert ^* \sum _{i=1}^nd_i(M)\ ,$$
其中等式成立当且仅当
$${d}_1(Q)=\cdots ={d}_r(Q)\ge {d}_{r+1}(Q) = \cdots = {d}_{n}(Q)$$
并且对于每个 $$i=1,\ldots ,r$$，要么 $$u_i(Q)=u_i(M), v_i(Q)=v_i(M)$$，要么 $$u_i(Q)=-u_i(M), v_i(Q)=-v_i(M)$$，其中我们将 *M*、*Q* 奇异分解为 $$M=\sum _{i=1}^n {d}_i(M){u}_i(M){v}_i(M)$$ 和 $$Q=\sum _{i=1}^n {d}_i(Q){u}_i(Q){v}_i(Q)$$。

**证明**
使用 (6.2)，我们有
$$\begin{aligned} \langle Q,M \rangle= & {} \mathrm{trace}(Q^TUDV^T)=\mathrm{trace}(V^TQ^TUD)=\langle U^TQV,D \rangle \\= & {} \sum _{i=1}^nd_i(M)\cdot (U^TQV)_{i,i} = \sum _{i=1}^nd_i(M) u_i(M)^TQv_i(M)\\= & {} \sum _{i=1}^nd_i(M) u_i(M)^Tu_i(Q)d_i(Q)v_i^T(Q)v_i(M)\\\le & {} \sum _{i}d_i(M) d_1(Q)=\Vert M\Vert _*\Vert Q\Vert ^* \end{aligned}$$
等式成立当且仅当对于满足 $$d_i\not =0$$ 的 *i*，
$$u_i(M)^Tu_i(Q)d_i(Q)v_i^T(Q)v_i(M)=d_1(Q)\ ,$$
即 $$d_i(Q)=d_1(q)$$ 且
$$\begin{aligned} u_i(M)^Tu_i(Q)\cdot v_i(Q)^Tv_i(M)=1 \end{aligned}$$
(6.14)
对于 $$i=1,\ldots ,r$$，因为 $$u_i(M),u_i(Q),v_i(M),v_i(Q)$$ 的长度为 1。注意 (6.14) 意味着要么 $$u_i(M)=u_i(Q),\ v_i(Q)=v_i(M)$$，要么 $$u_i(M)=-u_i(Q),\ v_i(Q)=-v_i(M)$$，这完成了证明。$$\square $$

**练习 76-87**

1.  76.

    对于奇异分解，回答以下问题。

    1.  (a)

        对于对称矩阵，奇异值分解和特征值分解之间存在什么关系？对于非负定矩阵呢？

    2.  (b)

        假设 $$m\le n$$。我们将 $$Z\in {\mathbb R}^{m\times n}$$ 的奇异分解定义为奇异分解 $$Z^T=\bar{U}D\bar{V}^T$$ 的转置。在 $$Z=UDV^T$$ 中，*U*、*D*、*V* 的尺寸是多少？

2.  77.证明以下内容：




### 1. (a)

`$$\Vert Z\Vert _F²=\mathrm{trace}(Z^TZ)$$`，其中 `$$\Vert Z\Vert _F$$` 是 `$$Z\in {\mathbb R}^{m\times n}$$` 中 `*mn*` 个元素平方和的平方根（`*Z*` 的 Frobenius 范数）。

*提示*   对于 `$$Z=(z_{i,j})$$`，`$$Z^TZ$$` 的第 `*i*` 个对角元素是 `$$\sum _{j=1}^nz_{i,j}²$$`。

### 2. (b)

令 `$$l,m,n\ge 1$$`。对于矩阵 `$$A\in {\mathbb R}^{l\times m},\ B\in {\mathbb R}^{m\times n},\ C\in {\mathbb R}^{n\times l}$$`，我们有 `$$\mathrm{trace}(ABC)=\mathrm{trace}(BCA).$$`

### 3. 78. 举出一个反例来反驳“矩阵秩是凸函数”这一命题：

> 对于任意 `$$A,B\in {\mathbb R}^{m\times n}$$` 和 `$$0<\alpha <1$$`，我们有 `$$\mathrm{rank}(\alpha A+(1-\alpha )B)\le \alpha \cdot \mathrm{rank}\,A+(1-\alpha )\,\mathrm{rank}\,B\ .$$`

*提示*   找到 `*A*`、`*B*` 使得 `$$m=n=2$$` 且 `$$\mathrm{rank}\,A=\mathrm{rank}\,B=1$$`。

### 4. 79.

当 `$$Z\in {\mathbb R}^{m\times n}$$` 的奇异值分解可以写成 `$$Z=UDV^T$$` 时，^(¹⁴) 我们证明给定 `$$Z=UDV^T$$`，最小化 `$$\Vert Z-M\Vert _F$$` 且秩至多为 `*r*` 的矩阵 `*M*` 是 `$$UD_rV^T$$`（Eckart-Young 定理），其中 `$$D_r$$` 是对角矩阵 `*D*` 使得 `$$d_{r+1}=\cdots =d_n=0$$`。我们假设 `*Z*` 的秩为 `*m*`。

#### 4.1. (a)

如果 `*M*` 的秩为 `*r*`，使用矩阵 `$$Q\in {\mathbb R}^{m\times r}$$`（`$$Q^TQ=I_r$$`，`$$m\ge r$$`），我们可以将其写为 `$$M=QA$$`。事实上，如果秩为 `*r*`，我们可以取 `*Q*` 的列 `$$Q_j \ (j=1,\ldots ,r)$$` 作为基，这意味着 `*M*` 的第 `*j*` 列可以写为 `$$\sum _{i=1}^rQ_ia_{i,j}$$`。证明最优的 `$$A=(a_{i,j})$$` 可以使用矩阵 `*Q*` 写为 `$$Q^TZ$$`。

*提示*   如果我们对 `*A*` 的元素 `$$a_{p,q}$$` 求导 `$$\displaystyle \frac{1}{2}\Vert Z-QA\Vert _F²=\frac{1}{2}\sum _i\sum _j(z_{ij}-\sum _kq_{ik}a_{kj})²$$`，我们得到 `$$\displaystyle -\sum _{i=1}^m(z_{i,q}-\sum _{k=1}^rq_{i,k}a_{k,q})q_{i,p}$$`，这是 `$$-Q^T(Z-QA)$$` 的第 `(*p*, *q*)` 个元素。

#### 4.2. (b)

令 `$$\Sigma :=ZZ^T$$`。证明 `$$\Vert Z-M\Vert _F²=\Vert Z^T(I-QQ^T)\Vert _F²=\mathrm{trace}\,\Sigma -\mathrm{trace}(Q^T\Sigma Q)\ ,$$` 这意味着最小化 `$$\Vert Z-M\Vert _F²$$` 简化为找到使 `$$\mathrm{trace}(Q^T\Sigma Q)$$` 最大化的 `*Q*`。

*提示*   `$$\Vert Z^T(I-QQ^T)\Vert _F²=\mathrm{trace}((I-QQ^T)\Sigma (I-QQ^T))$$` 可以从练习 6.4(a) 推导出来，并从练习 6.4(b) 变为 `$$\mathrm{trace}((I-QQ^T)²\Sigma )$$`。

#### 4.3. (c)

证明 (b) 进一步简化为找到使 `$$\mathrm{trace}(R^TD² R)$$` 最大化的正交矩阵 `$$R\in {\mathbb R}^{m\times r}$$`。

*提示*   证明 `$$Q^T\Sigma Q=Q^TUD²U^TQ$$` 且 `$$ Q \text{ 正交 } \ \Longleftrightarrow \ R:=U^TQ \text{ 正交}^ . $$`

#### 4.4. (d)

令 `$$H=RR^T$$`，`$$h_{i,i} \ (i=1,\ldots ,m)$$` 为对角元素。通过证明以下陈述，证明 `$$h_{1,1}=\cdots =h_{r,r}=1$$`，`$$h_{r+1,r+1}=\cdots =h_{m,m}=0$$` 是最优解。

1.  i.

    `$$\sum _{i=1}^mh_{i,i}=r$$`

2.  ii.

    `$$\mathrm{trace}\,H=r$$`

3.  iii.

    `$$0\le h_{i,i}\le 1$$`

4.  iv.

    `$$\mathrm{trace}(R^TD²R)=\sum _{i=1}^mh_{i,i}d_i²$$`

    *提示*   因为 `*R*` 通过添加列变成方阵正交矩阵，对于方阵，平方行和与列和均为 1。

#### 4.5. (e)

证明 (d) 的解可以使用任意正交矩阵 `$$R_r\in {\mathbb R}^{r\times r}$$` 写为 `$$R=\left[ \begin{array}{c} R_r\\ O\end{array} \right] \in {\mathbb R}^{m\times r}$$`，其中 `$$O\in {\mathbb R}^{r\times (m-r)}$$` 是零矩阵。

#### 4.6. (f)

令 `$$U_+$$` 是矩阵 `*U*`，除了前 `*r*` 列外所有列均为零。证明 `$$U_+$$` 是对应于 (e) 的 `*Q*`，且 `$$M=QQ^TZ=U_+U_+^TZ=UD_rV^T$$`。




*提示*   对于 `U= [U_+ \ U_-]`，`U_+\in {\mathbb R}^{m\times r}`，`U_-\in {\mathbb R}^{m\times (m-r)}`，`Q\in {\mathbb R}^{m\times r}`，我们有 `\left[ \begin{array}{c} R_r\\ O\end{array} \right] =\left[ \begin{array}{c} U_+^T\\ U_-^T \end{array}\right] Q`，由此可推导出 `Q=U_+ R_r`。

5.  80.

    基于练习 6.4，我们构建一个函数 `svd_r` 来用秩 `r` 近似矩阵 `z`。请填空。

    *提示*   在乘法前转置 `ss$v`。

    ![../images/499043_1_En_6_Chapter/499043_1_En_6_Figu_HTML.png](img/499043_1_En_6_Figu_HTML.png)

    对于下面的程序，通过改变 `p` 和 `\lambda` 的值，获得三张图像。

    ![../images/499043_1_En_6_Chapter/499043_1_En_6_Figv_HTML.png](img/499043_1_En_6_Figv_HTML.png)

6.  81.

    以下代码是获取另一个与 `lion.jpg` 具有相同低秩的图像文件的过程。通常，在 `JPG` 格式中，每个像素具有 256 级灰度信息。它包含蓝、红、绿三种颜色的信息。例如，如果我们有垂直和水平方向上 `480 \times 360` 个像素，那么 `480 \times 360 \times 3` 的每个像素将持有 256 个值中的一个。在下面的代码中，秩为 `r = 2,5,10,20,50,100`。这次，我们对红、绿、蓝三色进行低秩近似（图 6.2）。需要提前在当前文件夹下创建一个名为 `/compressed` 的文件夹。

    ![../images/499043_1_En_6_Chapter/499043_1_En_6_Figw_HTML.png](img/499043_1_En_6_Figw_HTML.png)

7.  82.

    假设我们仅观察矩阵 `Z \in {\mathbb R}^{m \times n}` 中 `\Omega \subseteq \{1, \ldots , m \} \times \{1, \ldots , n \}` 位置的值。从 `z_{i, j} \ ((i, j) \in \Omega )` 出发，我们寻找一个秩为 `r` 的矩阵 `M`，使得矩阵 `M` 和 `Z` 之间差的弗罗贝尼乌斯范数最小。在以下过程中，`+mask+` 是一个在观测位置为 1、未观测位置为 0 的矩阵（在 `+1 - mask+` 中，1 和 0 的值反转）。在内循环中，秩被近似为 `r`，并且未观测值被预测十次。在外循环中，为了防止陷入局部解，初始值被改变并执行五次，以找到使差的弗罗贝尼乌斯范数最小的解。请填空并执行该过程。

    ![../images/499043_1_En_6_Chapter/499043_1_En_6_Figx_HTML.png](img/499043_1_En_6_Figx_HTML.png)
    ![../images/499043_1_En_6_Chapter/499043_1_En_6_Figy_HTML.png](img/499043_1_En_6_Figy_HTML.png)

    在下文中，当 `Z` 的奇异值为 `d_1,\ldots ,d_n` 时，我们将和 `\sum _{i=1}^n d_i(Z)` 视为核范数，并记为 `\Vert Z\Vert _*`。此外，我们将最大值 `\max \{d_1,\ldots ,d_n\}` 视为谱范数，并记为 `\Vert Z\Vert ^*`。

1.  83.

    证明以下关于范数的命题。

    1.  (a)

        矩阵范数是凸的。

    2.  (b)

        对偶范数满足范数的定义。

    3.  (c)

        核范数是谱范数的对偶。

2.  84.

    对于大小相同的矩阵 `A` 和 `B`，证明 `\Vert A\Vert _*\Vert B\Vert ^*\ge \langle A, B \rangle`，并推导出等式成立的条件。

3.  85.

    推导核范数 `\Vert \cdot \Vert _*` 在矩阵 `M` 处的次导数。

4.  86.

    对于 `Z\in {\mathbb R}^{m\times n}`，`\Omega \subseteq \{(i,j) \mid i=1,\ldots ,m,\ j=1,\ldots ,n\}`，`\lambda >0`，我们希望找到使下式最小化的 `M\in {\mathbb R}^{m\times n}`：

    $$
    L:=\frac{1}{2}\sum _{(i,j)\in \Omega }(z_{i,j}-m_{i,j})²+\lambda \Vert M\Vert _* \qquad \text {(参见\,(6.11))}\ .
    $$

    (6.15)

    假设我们仅在位置 `\Omega \subseteq \{1,\ldots ,m\}\times \{1,\ldots ,n\}` 处有观测值 `Z\in {\mathbb R}^{m\times n}`，并且我们对 `M=(m_{i,j})` 取 (6.11) 的次导数，得到以下方程：

    $$
    [\Omega , M-Z,0]+\lambda \left( \sum _{i=1}^ru_iv_i^T+\sum _{k=r+1}^n d_k\tilde{u}_k\tilde{v}_k^T \right) =0\ .
    $$

    (6.16)

    Mazumder *等人* (2010)[19] 表明，从任意初始值 `M_0` 开始，并通过以下方式更新 `M_t`：

    $$
    M_{t+1}\leftarrow S_\lambda ([\Omega ,Z,M_t])\ 
    $$

    (6.17)

    直到收敛，(6.17) 中 `M` 的两边会重合。证明这个矩阵 `M` 满足 (6.16)，其中 `S_\lambda (W)` 表示一个矩阵，其奇异值 `d_i`，`i=1,\ldots ,n`，如果 `d_i\ge \lambda` 则替换为 `d_i-\lambda`，否则替换为零。

    *提示*   对 `[\Omega ,Z,M]` 进行奇异值分解，并从奇异值 `d_k` 中减去 `\min \{\lambda ,d_k\}`，使得得到的奇异值为非负。如果我们设 `M_{t+1}=M_{t}=M`，那么我们得到 (6.16)。



5.  87. 我们构建函数 `soft_svd`，该函数在给定 $Z=UDV^T$ 时返回 $Z'=UD'V^T$，其中 $D$ 和 $D'$ 是对角矩阵，其对角元素分别为 $d_k$ 和 $d_k':=\max \{d_k-\lambda ,0\}$，$k=1,\ldots .n$。请填空。

![../images/499043_1_En_6_Chapter/499043_1_En_6_Figz_HTML.png](img/499043_1_En_6_Figz_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figaa_HTML.png](img/499043_1_En_6_Figaa_HTML.png)
![../images/499043_1_En_6_Chapter/499043_1_En_6_Figab_HTML.png](img/499043_1_En_6_Figab_HTML.png)

脚注 1© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可。2021J. Suzuki《数学与 Python 的稀疏估计》[`doi.org/10.1007/978-981-16-1438-5_7`](https://doi.org/10.1007/978-981-16-1438-5_7)

# 7. 多元分析

Joe Suzuki^(1  )(1)日本大阪府丰中市大阪大学工学研究生院 Joe Suzuki 邮箱：j-suzuki@sigmath.es.osaka-u.ac.jp

在本章中，我们考虑多元分析问题的稀疏估计，例如主成分分析和聚类。主成分分析有两种等价的定义：寻找最大化方差的正交向量，以及在降维时寻找最小化重构误差的向量。本章首先介绍主成分分析的稀疏估计方法，其中 SCoTLASS 和 SPCA 较为流行。在每种情况下，目的都是找到一个具有少量非零分量的主成分向量。另一方面，引入稀疏估计对于聚类中的变量选择至关重要。特别地，我们考虑 K-means 和凸聚类问题。后者的优势在于它成为一个凸优化问题，因此不会陷入局部最优解。

## 7.1 主成分分析 (1): SCoTLASS

在下文中，我们假设矩阵 $X = (x_ {i, j}) \in {\mathbb R}^{N \times p}$ 是中心化的：我们从每一列中减去算术平均值，使得每列的平均值为零 $\sum _{i = 1}^Nx_{i, j}= 0 \ (j = 1, \ldots , p)$。

令 $v_1$ 为在 $\Vert v\Vert =1$ 约束下最大化
$$
\begin{aligned} \Vert Xv \Vert ²\ . \end{aligned}
$$
(7.1) 的 $v\in {\mathbb R}^p$。令 $v_2$ 为在 $\Vert v\Vert =1$ 约束下与 $v_1$ 正交且最大化 (7.​1) 的 $v\in {\mathbb R}^p$，依此类推。通过这种方式，寻找标准正交系 $V = [v_1, \ ldots, v_p]$ 被称为主成分分析（PCA）（主成分分析）。我们稍后考虑 $v_1,\ldots ,v_p$ 正交的约束，首先在 $\Vert v\Vert =1$ 下找到最大化 $\Vert Xv\Vert ²$ 的 $v$。对于每个 $j=1,\ldots ,p$，由于这个 $v_j$ 最大化
$$
\Vert Xv_j\Vert ²-\mu (\Vert v_j\Vert ²-1)\ ,
$$
如果我们对 $v_j$ 求导，得到
$$
X^TXv_j-\mu _j v_j =0
$$
更准确地说，使用基于 $X$ 的样本协方差 $\displaystyle \Sigma :=\frac{1}{N}X^TX$ 和 $\displaystyle \lambda _j:=\frac{\mu _j}{N}$，我们可以表示为
$$
\begin{aligned} \Sigma v_j = \lambda _j v_j\ . \end{aligned}
$$
(7.2) 我们注意到 $V$ 的每一列是 $\Sigma$ 的特征空间的基。在某些 $\lambda _1\ge \cdots \ge \lambda _p$ 值冲突的情况下，我们选择特征向量使其正交。因为 $\Sigma$ 是非负定的，具有不同特征值的特征向量是正交的。如果所有特征值都不同，即 $\lambda _1>\cdots >\lambda _p$，那么 $v_1,\ldots ,v_p$ 是正交的。

实际上，我们只使用前 $m$ 个 $(1\le m\le p)$ 而不是全部的 $v_1,\ldots ,v_p$。如果我们将 $X$ 的每一行投影到 $V_m:=[v_1,\ldots ,v_m]\in {\mathbb R}^{p\times m}$，我们得到 $Z:=XV_m\in {\mathbb R}^{N\times m}$。我们将 $p$ 维信息投影到 $m$ 个主成分 $v_1,\ldots ,v_m$ 的空间中，用 $m$ 维的 $Z$ 来近似 $p$ 维空间 $X$。PCA 就是用于这种压缩的线性映射。

尽管有几种方法可以对 PCA 进行稀疏估计，但我们首先考虑限制 PCA 中零元素的数量。



当我们寻找使 `\|Xv\|_2` 最大化的 `v \in \mathbb{R}^p`（其中 `\|v\|_2 = 1`）时，如果限制 `v` 中非零元素的数量 `\|v\|_0`，那么在约束 `\|v\|_0 \le t` 和 `\|v\|_2 = 1`（`t` 为某个整数）下最大化 `v^T X^T X v - \lambda \|v\|_0` 的问题就不是凸问题。另一方面，当我们希望添加约束 `\|v\|_1 \le t \ (t > 0)` 时，在约束 `\|v\|_2 = 1` 下最大化
```
v^T X^T X v - \lambda \|v\|_1
```
(7.3) 的问题也不是凸问题。对于 `u \in \mathbb{R}^N`，在约束 `\|u\|_2 = \|v\|_2 = 1` 下最大化
```
u^T X v - \lambda \|v\|_1
```
(7.4) 的问题被提出（SCoTLASS）[15]（简化分量技术——Lasso）。在 (7.4) 中得到的最优解 `v` 同时也在 (7.3) 中被优化。事实上，对
```
L := -u^T X v + \lambda \|v\|_1 + \frac{\mu}{2}(u^T u - 1) + \frac{\delta}{2}(v^T v - 1)
```
(7.5) 关于 `u` 求导，由 `Xv - \mu u = 0` 和 `\|u\| = 1`，我们得到 `u = \frac{Xv}{\|Xv\|_2}`。如果将其代入 (7.5)，我们得到
```
-\|Xv\|_2 + \lambda \|v\|_1 + \frac{\delta}{2}(v^T v - 1) \ .
```
尽管 (7.5) 在分别对 `u` 和 `v` 求二阶导数时取正值，但它关于 (`u`, `v`) 并不是凸的。

**示例 60**
当 `N = p = 1`，`X > \sqrt{\mu \delta}` 时，它不是凸的。事实上，因为 `L` 是 `u` 和 `v` 的二元函数，我们有
```
\nabla² L = \left[ \begin{array}{c@{\quad }c} \displaystyle \frac{\partial² L}{\partial u²} & \displaystyle \frac{\partial² L}{\partial u \partial v} \\ \displaystyle \frac{\partial² L}{\partial u \partial v} & \displaystyle \frac{\partial² L}{\partial v²} \end{array} \right] = \left[ \begin{array}{c@{\quad }c} \mu & -X \\ -X & \delta \end{array} \right] \ .
```
如果行列式 `\mu \delta - X²` 为负，则 `\nabla² L` 包含一个负特征值。

因此，如果 `\alpha \mapsto f(\alpha, \beta)` 和 `\beta \mapsto f(\alpha, \beta)` 分别关于 `\alpha \in \mathbb{R}^m` 和 `\beta \in \mathbb{R}^n` 是凸的，那么我们称 `f: \mathbb{R}^m \times \mathbb{R}^n \rightarrow \mathbb{R}` 是双凸的。一般来说，联合凸性并不意味着双凸性。

我们转换 (7.4) 的原因在于，我们可以高效地获得 (7.3) 的解：选择一个任意的 `v \in \mathbb{R}^p` 使得 `\|v\|_2 = 1`。重复更新 `u \in \mathbb{R}^N` 和 `v \in \mathbb{R}^p`：

1.  `u \leftarrow \frac{Xv}{\|Xv\|_2}`
2.  `v \leftarrow \frac{\mathcal{S}_\lambda (X^T u)}{\|\mathcal{S}_\lambda (X^T u)\|_2}`



直到 *u*、*v* 值收敛为止，其中 `$$\mathcal{S}_\lambda (z)$$` 是第 1 章引入的函数 `$$\mathcal{S}_\lambda (\cdot )$$`，它对 `$$z=[z_1,\cdots ,z_p]\in {\mathbb R}^p$$` 的每个元素进行操作，其中 `$$\displaystyle v=\frac{\mathcal{S}_\lambda (X^Tu)}{\Vert \mathcal{S}_\lambda (X^Tu)\Vert _2}$$` 和 `$$\displaystyle u=\frac{Xv}{\Vert Xv\Vert _2}$$` 是由 `$$\displaystyle \frac{\partial L}{\partial u}=\frac{\partial L}{\partial v}=0$$` 得到的。事实上，如果我们取 `$$\Vert v\Vert _1$$` 的次导数，对于 `$$j=1,\ldots ,p$$`，当 `$$v_j>0,\ v_j<0,\ v_j=0$$` 时，我们分别得到 `$$1,-1,[-1,1]$$`，这意味着
`$$ \left\{ \begin{array}{ll} (\mathrm{the}\ j-\mathrm{th\ column\ of\ } X^Tu)-\lambda +\delta v_j=0,&{}\ (\mathrm{the}\ j-\mathrm{th\ column\ of\ } X^Tu)>\lambda \\ (\mathrm{the}\ j-\mathrm{th\ column\ of\ } X^Tu)+\lambda +\delta v_j=0,&{}\ (\mathrm{the}\ j-\mathrm{th\ column\ of\ }X^Tu)<-\lambda \\ (\mathrm{the}\ j-\mathrm{th\ column\ of\ } X^Tu)+\lambda [-1,1]\ni 0,&{}\ -\lambda \le (\mathrm{the}\ j-\mathrm{th\ column\ of\ }X^Tu)\le \lambda \\ \end{array} \right. \ , $$`
即 `$$\delta v=-\mathcal{S}_\lambda (X^Tu)$$`。

一般来说，当 `$$\Psi : {\mathbb R}^p\times {\mathbb R}^{p}\rightarrow {\mathbb R}$$` 满足
`$$\begin{aligned} \left\{ \begin{array}{l} f(\beta )\le \Psi (\beta ,\theta ),\ \ \theta \in {\mathbb R}^p\\ f(\beta )=\Psi (\beta ,\beta ) \end{array} \right. \end{aligned}$$` (7.6)
对于 `$$f: {\mathbb R}^p\rightarrow {\mathbb R}$$`，我们称 `$$\Psi $$` 在点 `$$\beta \in {\mathbb R}^p$$` 处对 *f* 进行了**优控制**。

当 `$$\Psi $$` 优控制 *f* 时，如果我们任意选择 `$$\beta ⁰\in {\mathbb R}^p$$` 并通过递推公式
`$$\beta ^{t+1}=\mathrm{arg}\min _{\beta \in {\mathbb R}^p}\Psi (\beta ,\beta ^t)\ ,$$`
生成 `$$\beta ¹,\beta ²,\ldots $$`，我们有
`$$f(\beta ^t)=\Psi (\beta ^t,\beta ^t)\ge \Psi (\beta ^{t+1},\beta ^t)\ge f(\beta ^{t+1})\ .$$`

在 SCoTLASS 中，对于
`$$\begin{aligned} f(v)&:=-\Vert Xv\Vert _2+\lambda \Vert v\Vert _1 \\ \Psi (v,v')&:=-\frac{(Xv)^T(Xv')}{\Vert Xv'\Vert _2}+\lambda \Vert v\Vert _1\ , \end{aligned}$$`
`$$\Psi $$` 在 *v* 处优控制 *f*。事实上，我们通过 Schwartz 不等式验证 (7.6)。

在任意给定 `$$v⁰$$` 后，如果我们通过
`$$v^{t+1}:=\mathrm{arg}\max _{\Vert v\Vert _2=1}\Psi (v,v^t)\ ,$$`
生成 `$$v⁰,v¹,\ldots $$`，那么每个值都表示当时的 `$$\displaystyle \frac{\mathcal{S}_\lambda (X^Tu)}{\Vert \mathcal{S}_\lambda (X^Tu)\Vert _2}$$`，并且它是单调递减的。

例如，我们可以如下构建 SCoTLASS 函数：
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figa_HTML.png](img/499043_1_En_7_Figa_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figb_HTML.png](img/499043_1_En_7_Figb_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figc_HTML.png](img/499043_1_En_7_Figc_HTML.png)

**示例 61**
由于非凸性，即使 `$$\lambda $$` 增加，`$$\Vert Xv\Vert _2$$` 也可能不是单调递减的，尽管 *v* 中零的数量随 `$$\lambda $$` 增加而减少。我们在图 7.1 中展示了下面代码的执行结果。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figd_HTML.png](img/499043_1_En_7_Figd_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Fige_HTML.png](img/499043_1_En_7_Fige_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Fig1_HTML.png](img/499043_1_En_7_Fig1_HTML.png)

**图 7.1**
示例 61 的执行。随着 `$$\lambda $$` 的变化，非零向量的数量和方差之和单调递减。如果我们改变初始值并执行，这些值每次都会不同。随着 `$$\lambda $$` 值的增加，这种趋势变得更加显著。



为了处理不仅第一个主成分，而且多个成分的情况，SCoTLASS 中采用了以下公式。我们设定在 `||v_k||_2 <= 1`、`||v_k||_1 <= c`、`||u_k||_2 <= 1`、`u_k^T u_j = 0` (j=1,...,k-1) 的约束下，对于 `k=1,...,m`，最大化 `u_k^T X v_k`，其中给定 `c > 0`。事实上，如果我们在上游特征向量设置中包含稀疏性，则无法保证它与下游特征向量正交。当 `v_k` 固定时，`u_k` 由下式给出

```
u_k := (P_{k-1}^⊥ X v_k) / ||P_{k-1}^⊥ X v_k||_2
```

(7.7) 其中 `P_{k-1}^⊥ := I - Σ_{i=1}^{k-1} u_i u_i^T`。事实上，给定 `u_1,...,u_{k-1}`，我们有

```
u_j^T P_{k-1}^⊥ X v_k = u_j^T (I - Σ_{i=1}^{k-1} u_i u_i^T) X v_k = 0  (j=1,...,k-1)。
```

最大化 `L = u_k^T X v_k - μ (u_k^T u_k - 1) - λ (Σ_{j=1}^{k-1} u_j u_k^T)²` 的 `u_k` 是 (7.7)。与 `m=1` 的情况相比，从 (7.7) 可以看出，区别仅在于乘以 `P_{k-1}^⊥`，其中对于 `k=1`，`P_{k-1}^⊥` 是单位矩阵。

## 7.2 主成分分析 (2)：SPCA

如果 `m = p`，则 `V` 是非奇异的，这意味着 `X` 可以通过 `Z V^{-1} = Z V^T = X` 从 `Z = X V` 恢复。然而，一般来说，由于我们有 `X V_m V_m^T ≠ X`，`X V_m V_m^T` 和 `X` 并不重合。因为每个样本 `x_i ∈ ℝ^p`（`X` 中的第 i 行向量）被转换为 `x_i V_m`，当我们恢复时得到 `x_i V_m V_m^T`，其差异是 `x_i (I - V_m V_m^T) ∈ ℝ^p`。我们定义重构误差为

```
Σ_{i=1}^N ||x_i (I - V_m V_m^T)||² = Σ_{i=1}^N x_i (I - V_m V_m^T)² x_i^T = Σ_{i=1}^N x_i (I - V_m V_m^T) x_i^T。
```

(7.8) 那么，给定 `X`，当

```
Σ_{i=1}^N x_i V_m V_m^T x_i^T = trace(X V_m V_m^T X^T) = trace(V_m^T X^T X V_m)
= Σ_{j=1}^m v_j^T X^T X v_j = Σ_{j=1}^m ||X v_j||²
```

(7.9) 被最大化时，(7.8) 被最小化。因此，PCA 可以被视为寻找最小化重构误差的 `v_1,...,v_m`。事实上，在 `||v_1||² = ... = ||v_m||² = 1` 的约束下最大化 (7.9) 等价于最大化

```
Σ_{j=1}^m ||X v_j||² - Σ_{j=1}^m λ_j (||v_j||² - 1)。
```

如果我们对 `v_j` 求导，就得到 (7.2)。SPCA（稀疏主成分分析）[32] 是与上一节介绍的 SCoTLASS 不同的另一种 PCA 公式。注意，最小化问题

```
min_{u, v ∈ ℝ^p, ||u||_2 = 1} { (1/N) Σ_{i=1}^N ||x_i - x_i v u^T||_2² + λ_1 ||v||_1 + λ_2 ||v||_2² }
```

(7.10) 对于 `u` 和 `v` 是双凸的，其中 `x_i` 是 `X` 的第 i 行向量。事实上，如果我们考虑约束 `||u||_2 = 1`，我们可以将 (7.10) 表述为

```
L := (1/N) Σ_{i=1}^N x_i x_i^T - (2/N) Σ_{i=1}^N x_i v u^T x_i^T + (1/N) Σ_{i=1}^N x_i v v^T x_i^T + λ_1 ||v||_1 + λ_2 ||v||_2² + μ (u^T u - 1)。
```

我们观察到，如果我们对 `u_j` 和 `v_k` 求两次导，那么在排除 `||v||_1` 项时，结果是非负的。当固定 `v` 优化 `u` 时，解是

```
u = (X^T z) / ||X^T z||_2
```

其中 `z = (z_i) (i=1,...,N)`，`z_1 = x_1 v,..., z_N = x_N v`。事实上，如果我们对 `u_j` 求 `L` 的导数，对于 `j=1,...,p` 的导数值向量满足

```
-(2/N) Σ_{i=1}^N x_i v x_i^T + 2μ u = 0。
```

当固定 `u` 优化 `v` 时，可以应用弹性网的扩展算法。然而，该问题不是凸的（只是双凸的），我们需要执行多次，改变初始值以获得接近最优的解。



如果我们对（7.10）关于 `v_k` 求次导数，同时固定 `u`，那么当约束条件 `||v||²=1` 缺失时，我们有
$$
\left\{ \begin{array}{ll} \displaystyle -\frac{1}{N}\sum _{i=1}^{N} \sum _{j=1}^{k-1} u_jx_{i,k}(r_{i,j,k}-u_jx_{i,k}v_k)+\lambda _1, & \displaystyle \ \frac{1}{N}\sum _{i=1}^{N} \sum _{j=1}^{k-1} r_{i,j}x_{i,k}u_j<-\lambda _1\\[5mm] \displaystyle -\frac{1}{N}\sum _{i=1}^{N} \sum _{j=1}^{k-1} u_jx_{i,k}(r_{i,j,k}-u_jx_{i,k}v_k)-\lambda _1, & \displaystyle \ \frac{1}{N}\sum _{i=1}^{N} \sum _{j=1}^{k-1} r_{i,j}x_{i,k}u_j>\lambda _1\\[5mm] 0, & \displaystyle \ \frac{1}{N}\sum _{i=1}^{N} \sum _{j=1}^{k-1} r_{i,j}x_{i,k}u_j<\lambda _1 \end{array} \right. \ ,
$$
其中 `r_{i,j,k}=x_{i,j}-u_j \sum _{h\not =k}x_{i,h}v_h`。因此，`v_k` 是满足 `||v||_2=1` 的归一化约束，即，
$$
v_k=\displaystyle \frac{\displaystyle \mathcal{S}_\lambda \left( \frac{1}{N} \sum _{i=1}^{N} x_{i,k}\sum _{j=1}^{k-1} r_{i,j,k}u_j \right) }{\displaystyle \sqrt{\sum _{h=1}^{p} \mathcal{S}_\lambda \left( \frac{1}{N} \sum _{i=1}^{N} x_{i,h}\sum _{j=1}^{k-1} r_{i,j,h}u_j \right) ²}} \quad (k=1,\ldots ,p)\ .
$$

![../images/499043_1_En_7_Chapter/499043_1_En_7_Fig2_HTML.png](img/499043_1_En_7_Fig2_HTML.png)

**图 7.2**

示例 62 的执行过程。我们观察了 `lambda = 0.00001`（左）和 `lambda = 0.001`（右）时 `v` 的变化。

**示例 62**
我们在 Python 中构建 SPCA 过程。我们多次改变初始值并分别执行。由于非凸性，我们观察到当增加 `lambda` 值时，非零变量的集合并非单调增长。通过重复该过程，我们观察到向量 `v` 的每个元素如何随迭代次数变化（图 7.2）。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figf_HTML.png](img/499043_1_En_7_Figf_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figg_HTML.png](img/499043_1_En_7_Figg_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figh_HTML.png](img/499043_1_En_7_Figh_HTML.png)

当我们不仅考虑第一个元素，而且考虑直到第 `m` 个元素的稀疏 PCA 时，我们最小化
$$
L:=\frac{1}{N}\sum _{i=1}^N\Vert x_i-x_iV_mU_m^T\Vert _2²+\lambda _1\sum _{j=1}^m\Vert v_j\Vert _1+\lambda _2\sum _{j=1}^m\Vert v_j\Vert _2 +\mu \sum _{j=1}^m(u_j^Tu_j-1)
$$
与 SCoTLASS 相比，该公式不包含正交性条件 `u_j^Tu_k=0 \ (j=1,\ldots ,k-1)`。此外，该公式在最小化重构误差（7.8）时考虑了稀疏性。

然而，SCoTLASS 和 SPCA 的公式并非凸函数，而仅仅是双凸函数。SCoTLASS 声称目标函数随迭代次数递减，而 SPCA 则强调其优点，并且弹性网算法可用于这两个更新公式中的任何一个。

## 7.3 *K*-均值聚类

我们考虑从数据 `x_1,\ldots ,x_N\in \mathbb{R}^p` 和正整数 `K` 中寻找 `{1,\ldots ,N}` 的不相交子集 `C_1,\ldots ,C_K` 以最小化
$$
\sum _{k=1}^K\sum _{i\in C_k}\Vert x_i-\bar{x}_k\Vert _2²
$$
的问题，这就是 *K*-均值聚类，其中 `\bar{x}_k` 是 `C_k` 中数据的算术平均值。Witten-Tibshirani (2010) 将最大化 `p` 个元素的加权和 `\sum _{j=1}^pw_ja_j` 公式化为
$$
\begin{aligned} a_j(C_1,\ldots ,C_K):=\frac{1}{N}\sum _{i=1}^N\sum _{i'=1}^N(x_{i,j}-x_{i',j})²-\sum _{k=1}^K\frac{1}{N_k}\sum _{i\in C_k}\sum _{i'\in C_k}(x_{i,j}-x_{i',j})² \end{aligned}
$$
(7.11)
约束条件为 `||w||_2\le 1`，`||w||_1\le s`，`w\ge 0`（所有元素非负），其中 `s>0`。该问题旨在通过为 `j=1,\ldots ,p` 加权来移除不必要的变量，并使聚类的解释更容易。为了解决这个问题，他们提出了重复以下更新步骤 [31]。

1.  固定 `w_1,\ldots ,w_p`，找到使 `\sum _{j=1}^pw_ja_j(C_1,\ldots ,C_K)` 最大化的 `C_1,\ldots ,C_K`。
2.  固定 `C_1,\ldots ,C_K`，找到使 `\sum _{j=1}^pw_ja_j(C_1,\ldots ,C_K)` 最大的 `w_1,\ldots ,w_p`。

(7.11) 中的第一项是常数，第二项可以写成
$$
\frac{1}{N_k}\sum _{i\in C_k}\sum _{i'\in C_k}(x_{i,j}-x_{i',j})²=2\sum _{i\in C_k}(x_i-\bar{x}_k)²;
$$
因此，当权重 `w_1,\ldots ,w_p` 固定时，为了获得最优的 `C_1,\ldots ,C_N`，我们可以执行以下过程。^¹⁵

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figi_HTML.png](img/499043_1_En_7_Figi_HTML.png)

**示例 63**
人工生成数据（`N=1000,\ p=2`），并针对权重 1 : 1 和 1 : 100 执行函数 `k_means`（图 7.3）。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figj_HTML.png](img/499043_1_En_7_Figj_HTML.png)

比较它们，如果我们将第二个元素设置得较大，那么我们倾向于获得水平聚类。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Fig3_HTML.png](img/499043_1_En_7_Fig3_HTML.png)

**图 7.3**



我们分别以权重 1 : 1（左图）和 1 : 100（右图）执行函数 `k_means`。对于右侧第二个元素权重较大的情况，由于惩罚项更大，生成的聚类在水平方向上更长。

给定 `C_1,\ldots ,C_K`，为了获得使 (7.11) 最大化的 `w_1,\ldots ,w_p` 以及具有非负元素的 `a\in {\mathbb R}^p`，只需在 `\Vert w\Vert _2=1`、`\Vert w\Vert _1\le s`、`w\ge 0` 的约束下，找到使内积 `\sum _{h=1}^pw_ha_h` 最大化的 `w` 值。

**命题 23** 设 `s>0` 且 `a\in {\mathbb R}^p` 具有非负元素。那么，满足 `\Vert w\Vert _2=1` 和 `\Vert w\Vert _1\le s` 且使 `w^Ta` 最大化的 `w` 可以写成
```
w=\frac{\mathcal{S}_\lambda (a)}{\Vert \mathcal{S}_\lambda (a)\Vert _2}
```
(7.12) 其中 `\lambda \ge 0` 为某个值。

证明见附录。

更具体地说，我们可以构建以下过程 [31]。在函数 `w_a` 中，我们通过二分搜索获得这样的 `\lambda`。初始时，我们设置 `\lambda =\max _ia_i/2` 和 `\delta =\lambda /2`。每次迭代，我们将 `\delta` 减半，如果 `\Vert w\Vert _1>s`，则将 `\delta` 加到 `\lambda` 上以使 `\Vert w\Vert` 变小；而如果 `\Vert w\Vert _1<s`，则从 `\lambda` 中减去 `\delta` 以使 `\Vert w\Vert` 变大。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figk_HTML.png](img/499043_1_En_7_Figk_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figl_HTML.png](img/499043_1_En_7_Figl_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figm_HTML.png](img/499043_1_En_7_Figm_HTML.png)

**示例 64** 生成数据并执行函数 `sparse_k_means`，我们观察哪些变量在聚类中起着关键作用。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Fign_HTML.png](img/499043_1_En_7_Fign_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figo_HTML.png](img/499043_1_En_7_Figo_HTML.png)

由于 *K*-means 聚类不是凸问题，我们不能指望通过重复执行函数 `k_means`、`a_comp` 和 `w_a` 来获得最优解。但是，我们可以找到与聚类相关的变量。

## 7.4 凸聚类

给定数据 `x_1,\ldots ,x_N\in {\mathbb R}^p`，我们寻找使下式最小化的 `u_1,\ldots ,u_N\in {\mathbb R}^p`：
```
\frac{1}{2}\sum _{i=1}^N\Vert x_i-u_i\Vert ²+\gamma \sum _{i<j}w_{i,j}\Vert u_i-u_j\Vert _2
```
其中 `\gamma >0`，`w_{i,j}` 是由 `x_i,x_j` 确定的常数，例如 `\exp (-\Vert x_i-x_j\Vert _2²)`。我们将这种聚类方法称为凸聚类。如果 `u_i=u_j`，则认为索引为 *i*、*j* 的样本属于同一个聚类 [7]。

为了通过 ADMM 求解，对于 `U\in {\mathbb R}^{N\times p}`、`V\in {\mathbb R}^{N\times N\times p}`、`\Lambda \in {\mathbb R}^{N\times N\times p}` 和 `\nu >0`，我们定义扩展拉格朗日函数为
```
L_\nu (U,V,\Lambda )&:=\frac{1}{2}\sum _{i\in V}\Vert x_i-u_i\Vert _2²+\gamma \sum _{(i,j)\in E}w_{i,j}\Vert v_{i,j}\Vert +\sum _{(i,j)\in E} \langle \lambda _{i,j},v_{i,j}-u_i+u_j \rangle \nonumber \\
&\qquad +\frac{\nu }{2}\sum _{(i,j)\in E}\Vert v_{i,j}-u_i+u_j\Vert _2²\ ,
```
(7.13) 其中 `u_i \in {\mathbb R}^p \ (i\in V)`、`v_{i,j},\lambda _{i,j}\in {\mathbb R}^p \ ((i,j)\in E)`，当顶点 *i*、*j* 相连且 `j<k` 时，我们记为 (*j*, *k*)，`V:=\{1,\ldots ,N\}` 是顶点集，*E* 是 `\{(i,j) \mid i,j\in V,\ i<j\}` 的子集（`w_{j,i}=w_{i,j}`、`v_{j,i}=v_{i,j}`、`\lambda _{j,i}=\lambda _{i,j}`）。

**命题 24** 假设边集 *E* 是 `\{(i,j) \mid i<j,\ i,j\in V\}`，即所有顶点都相连。如果我们固定 `V,\Lambda` 并记
```
y_i:=x_i+\sum _{j: (i,j)\in E}(\lambda _{i,j}+\nu v_{i,j})-\sum _{j: (j,i)\in E}(\lambda _{j,i}+\nu v_{j,i})\ ,
```
(7.14) 那么当
```
\displaystyle u_i=\frac{y_i+\nu \sum _{j\in V}x_j}{1+N\nu }\ .
```
(7.15) 时，式 (7.13) 取得最小值。

证明见附录。



当我们固定 `$U,\Lambda$` 时，关于 `$V$` 最小化 (7.13) 等价于最小化
`$$\frac{1}{2} \left\| \frac{1}{\nu }(\lambda _{i,j}+\nu v_{i,j})-(u_i-u_j)\right\| _2²+\frac{\gamma }{\nu }w_{i,j}\Vert v_{i,j}\Vert $$`
其中 `$v_{i,j}\in {\mathbb R}^p$`。因此，若将最小化
`$$\sigma \Omega (v)+\frac{1}{2}\Vert u-v\Vert _2²$$`
的解 `$v\in {\mathbb R}^p$` 记为 `$\mathrm{prox}_{\sigma \Omega }(u)$`（其中 `$\Omega : {\mathbb R}^p\rightarrow {\mathbb R}$`），则当
`$$\begin{aligned} v_{i,j}=\mathrm{prox}_{\sigma \Vert \cdot \Vert }(u_i-u_j-\frac{1}{\nu }\lambda _{i,j}), \end{aligned}$$`
(7.16) 时，(7.13) 关于 `$V$` 达到最小，其中 `$\displaystyle \sigma :=\frac{\gamma w_{i,j}}{\nu }$`。

最后，拉格朗日乘子的更新如下：
`$$\begin{aligned} \lambda _{i,j}=\lambda _{i,j}+\nu (v_{i,j}-u_i+u_j) \end{aligned}$$`
(7.17) 基于 (7.15)–(7.17)，我们为扩展拉格朗日函数 (7.13) 构建了 ADMM 过程，其中我们设置样本权重，使得距离大于 `$d$` 的权重为零。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figp_HTML.png](img/499043_1_En_7_Figp_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figq_HTML.png](img/499043_1_En_7_Figq_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figr_HTML.png](img/499043_1_En_7_Figr_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figs_HTML.png](img/499043_1_En_7_Figs_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figt_HTML.png](img/499043_1_En_7_Figt_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figu_HTML.png](img/499043_1_En_7_Figu_HTML.png)

**示例 65**
生成数据后，我们执行聚类。输出如图 7.4 所示。固定 `$\nu =1$`，并将 `$\gamma$` 和 `$d$` 的值分别设为 (1, 0.5) 和 (10, 0.5)。与 *K*-means 聚类相比，该方法通过一对顶点决定是否合并，而无需实现簇内样本的最小化分布和簇间样本的最大化分布。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figv_HTML.png](img/499043_1_En_7_Figv_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Fig4_HTML.png](img/499043_1_En_7_Fig4_HTML.png)

**图 7.4**
示例 65 的执行。我们分别对左右两种情况执行凸聚类，其中 `$\gamma$` 和 `$d$` 为 (1, 0.5) 和 (10, 0.5)。与 `$K\mathrm{-means}$` 聚类相比，凸聚类通常会将距离较远的样本构建成簇（左图）

即使给定簇大小，聚类结果也不会唯一确定，但簇大小会存在偏差。因此，我们使用参数 `$d$` 来限制特定簇的大小。所以，该方法保证了凸性和计算效率，但考虑到调参工作和聚类标准，它并不总是最佳方法。

此外，关于我们在第 7.3 节中讨论的稀疏 *K*-means 聚类，针对本节的凸聚类，(7.13) 中提出了惩罚多余变量的稀疏凸聚类。我们认为以下方法是稀疏凸聚类 [30]。其目的是移除聚类中不必要的变量，使其解释更容易，并节省计算量。

令 `$x^{(j)},u^{(j)}\in {\mathbb R}^N \ (j=1,\ldots ,p)$` 为 `$X,U\in {\mathbb R}^{N\times p}$` 的列向量。我们使用列向量重写 (7.13) 的第一项，并为不必要的变量添加惩罚项 `$\sum _{j=1}^pr_j\Vert u^{(j)}\Vert _2$`。对于 `$U\in {\mathbb R}^{N\times p}$`、`$V\in {\mathbb R}^{N\times N\times p}$` 和 `$\Lambda \in {\mathbb R}^{N\times N\times p}$`，我们定义 ADMM 的扩展拉格朗日函数为
`$$\begin{aligned} L_\nu (U,V,\Lambda )&:=\frac{1}{2}\sum _{j=1}^p\Vert x^{(j)}-u^{(j)}\Vert _2²+\gamma _1\sum _{(i,k)\in E}w_{i,k}\Vert v_{i,k}\Vert +\gamma _2\sum _{j=1}^pr_j\Vert u^{(j)}\Vert _2\nonumber \\&\qquad +\sum _{(i,k)\in E} \langle \lambda _{i,k},v_{i,k}-u_i+u_k \rangle +\frac{\nu }{2}\sum _{(i,k)\in E}\Vert v_{i,k}-u_i+u_k\Vert _2² \ , \end{aligned}$$`
(7.18) 其中 `$r_j$` 是惩罚权重，`$u_1,\ldots ,u_N$` 和 `$u^{(1)},\ldots ,u^{(p)}$` 分别是 `$U\in {\mathbb R}^{N\times p}$` 的行向量和列向量。

当固定 `$V,\Lambda$` 时，关于 `$U$` 的优化如下：

**命题 25**
给定 `$V,\Lambda$`，最小化 (7.18) 的 `$u^{(j)} \ (j=1,\ldots ,p)$` 由最小化下式的 `$u^{(j)}$` 给出：
`$$\frac{1}{2}\Vert G^{-1}y^{(j)}-G u^{(j)}\Vert _2²+\gamma _2 r_j \Vert u^{(j)}\Vert _2$$`
其中 `$y^{(1)},\ldots ,y^{(p)}\in {\mathbb R}^N$` 是 (7.14) 中 `$y_1,\ldots ,y_N\in {\mathbb R}^p$` 的列向量，且
`$$G:=\sqrt{1+N\nu }\,I_N-\frac{\sqrt{1+N\nu }-1}{N}E_N$$`
其中 `$E_N\in {\mathbb R}^{N\times N}$` 的所有元素均为 1。

证明见附录。



请注意，`G`的逆矩阵由下式给出
$$ G^{-1}= \frac{1}{\sqrt{1+N\nu }} \left\{ {I_N+\frac{\sqrt{1+N\nu }-1}{N}E_N} \right\} \ . $$
命题 25 建议通过 group Lasso 求解
$$G, G^{-1}y^{(j)}, \gamma _2 r_j$$
。原始论文在 ADMM 的每个循环中对
$$u^{(j)}$$
进行中心化处理。

在固定
$$U, \Lambda $$
时对 `V` 的优化，以及在固定 `U`、`V` 时对
$$\Lambda $$
的优化，与原始凸聚类中的方法相同。

稀疏凸聚类的处理配置如下。除了设置
$$\gamma _2, r_1,\ldots ,r_p$$
的值并定义
$$G, G^{-1}$$
之外，只有函数 `s_update_u` 的第 # # 行有所不同。特别地，应用了第 3 章中定义的 group Lasso 的函数 `gr`。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figw_HTML.png](img/499043_1_En_7_Figw_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figx_HTML.png](img/499043_1_En_7_Figx_HTML.png)

示例 66
使用示例 65 中的函数以及本次构建的函数 `s_update_u`、`s_convex_cluster`，我们研究稀疏凸聚类的变量选择问题。由于我们应用了 group Lasso，每个
$$u^{(j)}$$
中包含的 `N` 个值同时变为 0。在图 7.5 中，$$\gamma _2$$
的值显示了特定样本的值如何减小。在
$$\gamma = 1$$
和
$$\gamma = 10$$
时，由于
$$\gamma _2$$
，每个
$$ u^{(i)} $$
没有变化。
$$\gamma _1$$
与
$$u_i, u_j$$
存在关系，似乎有影响。执行是根据下面的代码进行的。

![../images/499043_1_En_7_Chapter/499043_1_En_7_Figy_HTML.png](img/499043_1_En_7_Figy_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Figz_HTML.png](img/499043_1_En_7_Figz_HTML.png)
![../images/499043_1_En_7_Chapter/499043_1_En_7_Fig5_HTML.png](img/499043_1_En_7_Fig5_HTML.png)

图 7.5

固定
$$\gamma _1 = 1$$
（左）和
$$\gamma _1 = 100$$
（右），改变
$$ \ gamma_2$$
的值，我们观察了特定样本（
$$i = 5$$
）的
$$u_{i, j}$$
值的变化。对于
$$\gamma = 10$$
，与
$$\gamma =1$$
相比，系数的绝对值减小了。

脚注 1

* * *

1.  在本书中，当我们提到凸时，我们指的是下凸。↩︎

2.  在这种情况下，我们不会将其写为集合
    $$\{f'(x_0)\}$$
    ，而是写为元素
    $$f'(x_0)$$
    。↩︎

3.  请参阅同系列丛书《Python 统计机器学习 100 题》的第 3 章。↩︎

4.  打开窗口，按 Ctrl+A 全选，按 Ctrl+C 复制，在文本编辑器中新建一个文件，然后按 Ctrl+V 粘贴数据。↩︎

5.  要执行程序，您可能需要设置工作目录或提供数据集文件所在位置的路径。↩︎

6.  请安装 MASS 包。↩︎

7.  截至 2021 年，即使是 Linus Python glmnet，Cox 回归的交叉验证也无法工作。最佳值
    $$\lambda =0.119787$$
    是通过 R glmnet 获得的。↩︎

8.  Nesterov 加速梯度法 [22]。↩︎

9.  如果存在
    $$m>0$$
    使得对于任意
    $$x,y\in {\mathbb R}$$
    ，
    $$(\nabla f(x)-\nabla f(y))^T(x-y)\ge \frac{m}{2}\Vert x-y\Vert ²$$
    成立，那么我们称
    $$f: {\mathbb R}\rightarrow {\mathbb R}$$
    是强凸的。在这种情况下，误差可以相对于 `k` 指数级减小（Nesterov, 2007）。↩︎

10.  日本读卖巨人队的击球手，每人至少有一次击球机会。↩︎

11.  在 (3.16) 和 (3.17) 中，假设
    $$\beta ,\gamma $$
    是
    $${\mathbb R}^p$$
    的元素并非必要。↩︎

12.  我们不区分
    $$\{1,2\}$$
    和
    $$\{2,1\}$$
    。↩︎

13.  Cytoscape ([`​cytoscape.​org/​`](https://cytoscape.org/)) 等。↩︎

14.  如果
    $$m\ge n$$
    ，则
    $$U\in {\mathbb R}^{m\times n}$$
    ，
    $$D\in {\mathbb R}^{n\times n}$$
    ，且
    $$V\in {\mathbb R}^{n\times n}$$
    ；如果
    $$m\le n$$
    ，则
    $$U\in {\mathbb R}^{m\times m}$$
    ，
    $$D\in {\mathbb R}^{m\times m}$$
    ，且
    $$V\in {\mathbb R}^{n\times m}$$
    。↩︎

15.  参见 Springer (2020) 出版的《Statistical Learning with Math and R》第 10 章。↩︎
