# 数学与R语言稀疏估计：100道逻辑构建练习






![](img/e27da7dcc93efb526ee3284205ed4153_0_0.png)





![](img/e27da7dcc93efb526ee3284205ed4153_2_0.png)



## 前言

我大约在2017年开始考虑稀疏估计问题，当时我从日本大阪大学的数学系转到了统计系。我研究信息论和图模型已有30多年。

我找到的第一本书是T. Hastie、R. Tibshirani和M. Wainwright所著的《Statistical Learning with Sparsity》。我认为它更像是一本专著而非教科书，对于非专业人士来说通读会很困难。然而，我下载了书中引用的50多篇论文并全部阅读了。事实上，这本书并没有指导任何内容，只是建议如何学习稀疏性。随着我对材料的理解，统计学和凸优化之间的对比逐渐吸引了我。

另一方面，关于稀疏性的核心研究成果似乎在2010-2015年左右出现。然而，我仍然认为存在进一步的可能性和扩展。本书包含所有的数学推导和源程序，因此研究生可以在本书的帮助下从头开始构建任何程序。

最近，我出版了《Statistical Learning with Math and R》（SLMR）和《Statistical Learning with Math and Python》（SLMP），并将出版《Sparse Estimation with Math and Python》（SEMP）。这些书籍背后有着共同的理念（XXMR/XXMP）。它们不仅提供关于统计学习和稀疏估计的知识，还通过遵循推导的每一步和源程序的每一行来帮助构建你大脑中的逻辑。我经常与从事机器学习和统计分析研究合作的数据科学家会面，并将我的学生介绍给他们。我最近发现，他们几乎所有人都认为（数学）逻辑，而不是知识和经验，是掌握他们工作本质的最关键能力。我们所需的知识每天都在变化，并且可以在需要时获得。然而，逻辑使我们能够检查互联网上的每一项内容是否正确，并跟上任何变化；没有它，我们甚至可能错过机会。

## 《SEMR》的独特之处是什么？

我将本书的特点总结如下：

- 1. 培养逻辑
为了掌握学科的本质，我们对每个机器学习问题进行数学建模和求解，并构建这些程序。《SEMR》将“逻辑”灌输到读者的头脑中。读者将获得机器学习的知识和思想，这样即使出现新技术，他们也能顺利跟上变化。在解决100个问题后，大多数学生会说“我学到了很多”。
- 2. 不仅仅是故事
如果提供了编程代码，你可以立即采取行动。如果一本机器学习书籍不提供源代码，那是很遗憾的。即使有可用的软件包，如果我们看不到程序的内部工作原理，我们所能做的就是将数据输入这些程序。在《SEMR》中，大多数程序都提供了程序代码。在读者不理解数学的情况下，代码将帮助他们理解其含义。
- 3. 不仅仅是一本操作指南：一本由大学教授撰写的学术书籍。
本书解释了如何使用软件包，并为不熟悉它们的人提供了执行示例。然而，由于只能看到输入和输出，我们只能将该过程视为一个黑匣子。在这个意义上，读者的满足感将是有限的，因为他们无法获得学科的本质。《SEMR》旨在向读者展示机器学习的核心，更像是一本成熟的学术著作。
- 4. 解决100道练习题：问题根据大学生的反馈进行了改进
本书中的练习题已在大学讲座中使用，并根据学生的反馈进行了完善。精选了100道最佳问题。每章（练习题除外）都解释了解决方案，通过阅读本书，你可以解决所有的练习题。
- 5. 自包含
我们都曾因“详情请参阅文献XX”这样的短语而感到沮丧。除非你是热情的读者或研究人员，否则没有人会去寻找那些参考文献。在本书中，我们以不需要查阅外部参考文献的方式呈现材料。此外，证明是简单的推导，复杂的证明在每章末尾的附录中给出。《SEMR》完成了所有的讨论，包括附录。
- 6. 读者页面：问题、讨论和程序文件。读者可以通过 https://bayesnet.org/books 就本书提出任何问题。

日本大阪
2021年3月

Joe Suzuki

**致谢** 作者感谢田乐杨、新村亮介和龟井智弘审阅了日文手稿。这本英文书主要基于共立出版株式会社于2020年出版的日文版。作者感谢共立出版株式会社，特别是其编辑成员石井哲也先生和大谷咲女士。作者还感谢Springer出版社的菅野美绪女士，她为出版做了准备并对手稿提供了建议。



# 第1章
线性回归

在一般统计学中，我们通常假设样本数量 $N$ 大于变量数量 $p$。如果情况并非如此，可能无法使用最小二乘法求解最佳拟合回归系数，或者使用某种信息准则比较总共 $2^p$ 个模型的计算成本过高。

当 $p$ 大于 $N$（也称为稀疏情况）时，即使是线性回归，更常见的做法是最小化修正的目标函数，而不是通常的平方误差，该函数添加了一项以防止系数过大（即所谓的正则化项）。如果正则化项是常数 $\lambda$ 乘以系数向量的L1范数（或L2范数），则称为Lasso（或Ridge）。在Lasso的情况下，如果 $\lambda$ 的值增加，将会有更多系数变为0，当 $\lambda$ 达到某个值时，所有系数最终都将变为0。从这个意义上说，我们可以说Lasso也起到了模型选择的作用。

在本章中，我们将研究Lasso的性质，并与Ridge进行比较。之后，我们将研究弹性网络，这是一种结合了Ridge和Lasso优点的正则化回归方法。最后，我们考虑如何选择合适的 $\lambda$ 值。

## 1.1 线性回归

在本章中，令 $N \geq 1$ 和 $p \geq 1$ 为整数，并令矩阵 $X \in \mathbb{R}^{N \times p}$ 的 $(i, j)$ 元素和向量 $y \in \mathbb{R}^N$ 的第 $k$ 个元素分别表示为 $x_{i,j}$ 和 $y_k$。使用这些 $X$ 和 $y$，我们寻找使 $\|y - \beta_0 - X\beta\|^2$ 最小化的截距 $\beta_0 \in \mathbb{R}$ 和斜率 $\beta = [\beta_1, \ldots, \beta_p]^T$。这里，$z = [z_1, \ldots, z_N]^T$ 的L2范数表示为 $\|z\| := \sqrt{\sum_{i=1}^N z_i^2}$。

首先，为简单起见，我们假设 $X$ 的第 $j$ 列（$j = 1, \dots, p$）和 $y$ 已经中心化。也就是说，对于每个 $j = 1, \dots, p$，定义 $\bar{x}_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}$，并假设每个 $x_{i,j}$ 已减去 $\bar{x}_j$，使得 $\bar{x}_j = 0$ 成立。类似地，定义 $\bar{y} := \frac{1}{N} \sum_{i=1}^N y_i$，我们假设每个 $y_i$ 已预先减去 $\bar{y}$，使得 $\bar{y} = 0$ 成立。在此条件下，我们需要求解的参数之一（$\hat{\beta}_0, \hat{\beta}$），例如 $\hat{\beta}_0$，始终为0。特别地，

$$0 = \frac{\partial}{\partial \beta_0} \sum_{i=1}^N (y_i - \beta_0 - \sum_{j=1}^p x_{i,j} \beta_j)^2 = -2N(\bar{y} - \beta_0 - \sum_{j=1}^p \bar{x}_j \beta_j) = 2N \beta_0$$

成立。因此，从现在开始，不失一般性，我们可以假设截距 $\beta_0$ 为零，并在后续计算中使用这一点。

我们首先观察以下等式：

$$\begin{bmatrix} \frac{\partial}{\partial \beta_1} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \\ \vdots \\ \frac{\partial}{\partial \beta_p} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \end{bmatrix} = -2 \begin{bmatrix} x_{1,1} & \cdots & x_{N,1} \\ \vdots & \ddots & \vdots \\ x_{1,p} & \cdots & x_{N,p} \end{bmatrix} \begin{bmatrix} y_1 - \sum_{k=1}^p \beta_k x_{1,k} \\ \vdots \\ y_N - \sum_{k=1}^p \beta_k x_{N,k} \end{bmatrix} = -2X^T(y - X\beta). \quad (1.1)$$

特别地，每一侧的第 $j$ 个元素可以重写为

$$-2 \sum_{i=1}^N x_{i,j} (y_i - \sum_{k=1}^p \beta_k x_{i,k}).$$

因此，当我们令 (1.1) 的右侧等于0，并且如果 $X^T X$ 可逆，则 $\beta$ 变为

$$\hat{\beta} = (X^T X)^{-1} X^T y. \quad (1.2)$$

对于 $p = 1$ 的情况，将 $X$ 的每一列写为 $x_1, \dots, x_N$，我们看到

$$\hat{\beta} = \frac{\sum_{i=1}^N x_i y_i}{\sum_{i=1}^N x_i^2}. \quad (1.3)$$

如果我们没有执行数据中心化，我们仍然会得到相同的斜率 $\hat{\beta}$，尽管截距 $\hat{\beta}_0$ 将是

$$\hat{\beta}_0 = \bar{y} - \sum_{j=1}^p \bar{x}_j \hat{\beta}_j. \quad (1.4)$$

这里，$\bar{x}_j$（$j = 1, \dots, p$）和 $\bar{y}$ 是数据中心化之前的均值。
我们可以使用R语言实现上述内容，如下所示：

```r
inner.prod = function(x, y) return(sum(x * y))
linear = function(X, y) {
  n = nrow(X); p = ncol(X)
  X = as.matrix(X); x.bar = array(dim = p); for (j in 1:p) x.bar[j] = mean(X[, j])
  for (j in 1:p) X[, j] = X[, j] - x.bar[j]       ## mean-centering for X
  y = as.vector(y); y.bar = mean(y); y = y - y.bar  ## mean-centering for y
  beta = as.vector(solve(t(X) %*% X) %*% t(X) %*% y)
  beta.0 = y.bar - sum(x.bar * beta)
  return(list(beta = beta, beta.0 = beta.0))
}
```

在本书中，我们更关注稀疏情况，即 $p$ 大于 $N$ 的情况。在这种情况下，会出现一个问题。当 $N < p$ 时，矩阵 $X^T X$ 没有逆矩阵。事实上，由于

$$\text{rank}(X^T X) \leq \text{rank}(X) \leq \min\{N, p\} = N < p,$$

$X^T X$ 是奇异的。此外，当 $X$ 恰好有两列相同时，$\text{rank}(X) < p$，逆矩阵不存在。

另一方面，如果 $p$ 相当大，我们在进行模型选择时，有 $p$ 个自变量可供选择作为变量的预测因子。因此，组合是

$$\{\}, \{1\}, \{2\}, \dots, \{1, \dots, p\}$$

（即我们是否选择每个变量）。这意味着我们必须比较总共 $2^p$ 个模型。然后，为了使用信息准则或交叉验证提取合适的模型组合，所需的计算资源将随着变量数量 $p$ 的增加而呈指数增长。

为了处理这类问题，让我们考虑以下内容。令 $\lambda \geq 0$ 为常数。我们向 $\|y - X\beta\|^2$ 添加一项，对 $\beta$ 过大的大小进行惩罚。具体来说，我们定义

$$L := \frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1 \qquad (1.5)$$

或

$$L := \frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2. \qquad (1.6)$$

我们现在的工作是求解上述某个量的最小化器 $\beta \in \mathbb{R}^p$。这里，对于 $\beta = [\beta_1, \dots, \beta_p]^T$，$\|\beta\|_1 := \sum_{j=1}^p |\beta_j|$ 是L1范数，$\|\beta\|_2 := \sqrt{\sum_{j=1}^p \beta_j^2}$ 是 $\beta$ 的L2范数。更具体地说，我们代入均值中心化$X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$ 代入 (1.5) 或 (1.6)，然后关于斜率 $\hat{\beta} \in \mathbb{R}^p$ 最小化它（这分别称为 Lasso 或 Ridge），最后我们使用 (1.4) 计算 $\hat{\beta}_0$。

## 1.2 次导数

为了解决 Lasso 的最小化问题，我们需要一种优化不可微函数的方法。当我们想找到单变量多项式（例如 $f(x) = x^3 - 2x + 1$）的极大值或极小值点 $x$ 时，我们可以对其求导并求解 $f'(x) = 0$。然而，当我们遇到像 $f(x) = x^2 + x + 2|x|$ 这样包含绝对值的函数时，该怎么办呢？为了解决这个问题，我们需要将微分的概念扩展到更一般的形式。

在接下来的所有论述中，让我们假设 $f$ 是凸函数 [4, 6]。一般来说，如果对于任意 $0 < \alpha < 1$ 和 $x, y \in \mathbb{R}$，满足

$$f(\alpha x + (1 - \alpha)y) \leq \alpha f(x) + (1 - \alpha)f(y)$$

则称 $f$ 是凸（向下）$^1$ 函数。例如，$f(x) = |x|$ 是凸函数（图 1.1，左），因为满足

$$|\alpha x + (1 - \alpha)y| \leq \alpha|x| + (1 - \alpha)|y|$$

要验证这一点，由于两边都是非负的，右边平方减去左边平方得到 $2\alpha(1 - \alpha)(|xy| - xy) \geq 0$。再举一个例子，考虑

$$f(x) = \begin{cases} 1, & x \neq 0 \\ 0, & x = 0. \end{cases} \quad (1.7)$$

这个函数满足以下条件：

$$f(\alpha \cdot 0 + (1 - \alpha) \cdot 1) = 1 > 1 - \alpha = \alpha f(0) + (1 - \alpha)f(1)$$

因此，它不是凸函数（图 1.1，右）。如果函数 $f, g$ 是凸函数，那么对于任意 $\beta, \gamma \geq 0$，函数 $\beta f(x) + \gamma g(x)$ 也一定是凸函数，因为以下不等式成立：

$$\begin{aligned} & \beta\{f(\alpha x + (1 - \alpha)y)\} + \gamma\{g(\alpha x + (1 - \alpha)y)\} \\ & \leq \alpha \beta f(x) + (1 - \alpha)\beta f(y) + \alpha \gamma g(x) + (1 - \alpha)\gamma g(y) \\ & = \alpha\{\beta f(x) + \gamma g(x)\} + (1 - \alpha)\{\beta f(y) + \gamma g(y)\}. \end{aligned}$$

$^1$ 在本书中，当我们提到凸函数时，均指凸向下函数。

![](img/e27da7dcc93efb526ee3284205ed4153_13_0.png)

图 1.1 左：$f(x) = |x|$ 是凸函数。然而，在原点处，左右两侧的导数不同；因此，它不可微。右：我们不能简单地从其形状判断，但这个函数不是凸函数

接下来，对于任意凸函数 $f : \mathbb{R} \to \mathbb{R}$，任意固定 $x_0 \in \mathbb{R}$。对于所有 $x \in \mathbb{R}$，我们称满足

$$f(x) \geq f(x_0) + z(x - x_0) \quad (1.8)$$

的所有 $z \in \mathbb{R}$ 的集合为 $f$ 在 $x_0$ 处的次导数。

如果 $f$ 在 $x_0$ 处可微，那么次导数将是一个只包含一个元素的集合，即 $f'(x_0)$。$^2$ 我们证明如下。

首先，凸函数 $f$ 在 $x_0$ 处可微；因此，它满足 $f(x) \geq f(x_0) + f'(x_0)(x - x_0)$。要看到这一点，由于 $f$ 是凸函数，

$$f(\alpha x + (1 - \alpha)x_0) \leq \alpha f(x) + (1 - \alpha)f(x_0).$$

这可以改写为

$$f(x) \geq f(x_0) + \frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)}(x - x_0).$$

事实上，无论 $x < x_0$ 还是 $x > x_0$，我们都有

$$\lim_{\alpha \searrow 0} \frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)} = f'(x_0)$$

成立。因此，上述等式成立。

接下来，当凸函数 $f$ 在 $x_0$ 处可微时，我们可以证明 $f'(x_0)$ 是满足 (1.8) 的唯一 $z$ 值。特别地，当 $x > x_0$ 时，要满足 (1.8)，我们需要 $\frac{f(x) - f(x_0)}{x - x_0} \geq z$。类似地，当 $x < x_0$ 时，要满足 (1.8)，我们需要 $\frac{f(x) - f(x_0)}{x - x_0} \leq z$。因此，$z$ 需要大于或等于 $x_0$ 处的左导数，同时小于或等于 $x_0$ 处的右导数。由于 $f$ 在 $x_0$ 处可微，这两个导数相等；这完成了证明。

$^2$ 在这种情况下，我们不会将其写成集合 $\{f'(x_0)\}$，而是写成元素 $f'(x_0)$。

本书的主要关注点正是 $f(x) = |x|$ 且 $x_0 = 0$ 的情况。因此，根据 (1.8)，其在 $x_0$ 处的次导数是满足对于任意 $x \in \mathbb{R}$，$|x| \ge zx$ 的 $z$ 的集合。这些 $z$ 值位于大于或等于 $-1$ 且小于或等于 1 的区间内，并且对于任意 $x$，$|x| \ge zx \iff |z| \le 1$ 成立。让我们确认一下。如果对于任意 $x$，$|x| \ge zx$ 成立，那么对于 $x > 0$ 和 $x < 0$，分别需要 $z \le 1$ 和 $z \ge -1$ 成立。反之，如果 $-1 \le z \le 1$，那么对于任意 $x \in \mathbb{R}$，$zx \le |z||x| \le |x|$ 成立。

**例 1** 通过分为 $x < 0$、$x = 0$ 和 $x > 0$ 三种情况，找到使 $x^2 - 3x + |x|$ 和 $x^2 + x + 2|x|$ 取得最小值的 $x$ 值。注意，对于 $x \neq 0$，我们可以找到它们的通常导数，但对于 $f(x) = |x|$ 在 $x = 0$ 处，其在 $x_0$ 处的次导数是区间 $[-1, 1]$。

$$x^2 - 3x + |x| = \begin{cases} x^2 - 3x + x, & x \ge 0 \\ x^2 - 3x - x, & x < 0 \end{cases} = \begin{cases} x^2 - 2x, & x \ge 0 \\ x^2 - 4x, & x < 0 \end{cases}$$

$$(x^2 - 3x + |x|)' = \begin{cases} 2x - 2, & x > 0 \\ 2x - 3 + [-1, 1] = -3 + [-1, 1] = [-4, -2] \not\ni 0, & x = 0 \\ 2x - 4 < 0, & x < 0. \end{cases}$$

因此，$x^2 - 3x + |x|$ 在 $x = 1$ 处取得最小值（图 1.2，左）。

$$x^2 + x + 2|x| = \begin{cases} x^2 + x + 2x, & x \ge 0 \\ x^2 + x - 2x, & x < 0 \end{cases} = \begin{cases} x^2 + 3x, & x \ge 0 \\ x^2 - x, & x < 0 \end{cases}$$

$$(x^2 + x + 2|x|)' = \begin{cases} 2x + 3 > 0, & x > 0 \\ 2x + 1 + 2[-1, 1] = 1 + 2[-1, 1] = [-1, 3] \not\ni 0, & x = 0 \\ 2x - 1 < 0, & x < 0. \end{cases}$$

因此，$x^2 + x + 2|x|$ 在 $x = 0$ 处取得最小值（图 1.2，右）。我们使用以下代码绘制图形。

```
curve(x ^ 2 - 3 * x + abs(x), -2, 2, main = "y = x^2 - 3x + |x|")
points(1, -1, col = "red", pch = 16)
curve(x ^ 2 + x + 2 * abs(x), -2, 2, main = "y = x^2 + x + 2|x|")
points(0, 0, col = "red", pch = 16)
```

$f(x) = |x|$ 在 $x = 0$ 处的次导数是区间 $[-1, 1]$。这一事实总结了本章内容。

![](img/e27da7dcc93efb526ee3284205ed4153_15_0.png)

图 1.2 $x^2 - 3x + |x|$（左）在 $x = 1$ 处取得最小值，$x^2 + x + 2|x|$（右）在 $x = 0$ 处取得最小值。两者在 $x = 0$ 处都不可微。尽管不可微，但该点是右图的最小值点

## 1.3 Lasso

如第 1.1 节所述，用于最小化

$$L := \frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1 \quad (1.5)$$

的方法称为 Lasso [28]。

从 (1.5) 和 (1.6) 的公式中，我们可以看出 Lasso 和 Ridge 在试图控制回归系数 $\beta$ 的大小方面是相同的。然而，Lasso 还具有将显著系数保留为非负的特性，这在变量选择中特别有益。让我们考虑其机制。

注意在 (1.5) 中，第一项除以 2 并非本质：如果我们把 $\lambda$ 的值加倍，会得到一个等价的公式。为了简化，首先让我们假设

$$\frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,k} = \begin{cases} 1, & j = k \\ 0, & j \neq k \end{cases} \quad (1.9)$$

成立，并令 $s_j = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} y_i$。在此假设下，计算变得简单得多。

图 1.3 当 $\lambda = 5$ 时函数 $S_{\lambda}(x)$ 的形状

![](img/e27da7dcc93efb526ee3284205ed4153_16_0.png)

求解 $L$ 关于 $\beta_j$ 的次导数得到

$$0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \left( y_i - \sum_{k=1}^{p} x_{i,k} \beta_k \right) + \lambda \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0, \end{cases} \quad (1.10)$$

这意味着

$$0 \in \begin{cases} -s_j + \beta_j + \lambda, & \beta_j > 0 \\ -s_j + \beta_j + \lambda[-1, 1], & \beta_j = 0 \\ -s_j + \beta_j - \lambda, & \beta_j < 0. \end{cases}$$

因此，我们有

$$\beta_j = \begin{cases} s_j - \lambda, & s_j > \lambda \\ 0, & -\lambda \le s_j \le \lambda \\ s_j + \lambda, & s_j < -\lambda. \end{cases}$$

这里，右边可以使用以下函数重写：

$$S_{\lambda}(x) = \begin{cases} x - \lambda, & x > \lambda \\ 0, & -\lambda \le x \le \lambda \\ x + \lambda, & x < -\lambda, \end{cases} \quad (1.11)$$

因此变为 $\beta_j = S_{\lambda}(s_j)$。我们使用下面提供的代码在图 1.3 中绘制了 $\lambda = 5$ 时 $S_{\lambda}(x)$ 的图形：

```r
soft.th = function(lambda, x) return(sign(x) * pmax(abs(x) - lambda, 0))
curve(soft.th(5, x), -10, 10, main = "soft.th(lambda, x)")
segments(-5, -4, -5, 4, lty = 5, col = "blue"); segments(5, -4, 5, 4, lty = 5, col = "blue")
text(-0.2, 1, "lambda = 5", cex = 1.5, col = "red")
```

接下来，让我们考虑不满足条件(1.9)的情况。我们通过以下方式重写(1.10)：

$$0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j}(r_{i,j} - x_{i,j}\beta_j) + \lambda \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0. \end{cases}$$

这里，我们将 $y_i - \sum_{k \neq j} x_{i,k}\beta_k$ 记为 $r_{i,j}$，并将 $\frac{1}{N} \sum_{i=1}^{N} r_{i,j}x_{i,j}$ 记为 $s_j$。接下来，固定 $\beta_k$ ($k \neq j$)，并更新 $\beta_j$。我们从 $j = 1$ 到 $j = p$ 重复此过程，直到收敛（坐标下降法）。例如，我们可以如下实现该算法：

```r
linear.lasso = function(X, y, lambda = 0, beta = rep(0, ncol(X))) {
  n = nrow(X); p = ncol(X)
  res = centralize(X, y)   ## centering (please refer to below code)
  X = res$X; y = res$y
  eps = 1; beta.old = beta
  while (eps > 0.001) {     ## wait for this loop to converge
    for (j in 1:p) {
      r = y - as.matrix(X[, -j]) %*% beta[-j]
      beta[j] = soft.th(lambda, sum(r * X[, j]) / n) / (sum(X[, j] * X[, j]) / n)
    }
    eps = max(abs(beta - beta.old)); beta.old = beta
  }
  beta = beta / res$X.sd   ## restore each variable coefficient to that of before standardized
  beta.0 = res$y.bar - sum(res$X.bar * beta)
  return(list(beta = beta, beta.0 = beta.0))
}
```

注意，在这里，我们获得 $\beta$ 的值后，使用 $\bar{x}_j$ ($j = 1, \dots, p$) 和 $\bar{y}$ 来计算 $\beta_0$ 的值。下面的 `centralize` 函数执行数据中心化，并返回一个包含五个结果的列表。

```r
centralize = function(X, y, standardize = TRUE) {
  X = as.matrix(X)
  n = nrow(X); p = ncol(X)
  X.bar = array(dim = p)           ## mean of each column of X
  X.sd = array(dim = p)            ## standard deviation of each column of X
  for (j in 1:p) {
    X.bar[j] = mean(X[, j])
    X[, j] = (X[, j] - X.bar[j])   ## centering each column of X
    X.sd[j] = sqrt(var(X[, j]))
    if (standardize == TRUE) X[, j] = X[, j] / X.sd[j]   ## standardize each column of X
  }
  if (is.matrix(y)) {              ## the case when y is a matrix
    K = ncol(y)
    y.bar = array(dim = K)          ## mean of y
    for (k in 1:K) {
      y.bar[k] = mean(y[, k])
      y[, k] = y[, k] - y.bar[k]   ## centering y
    }
  } else {
    y.bar = mean(y)
    y = y - y.bar                   ## centering y
  }
  return(list(X = X, y = y, X.bar = X.bar, X.sd = X.sd, y.bar = y.bar))
}
```

因此，我们可以先对数据进行标准化，然后执行 Lasso，最后恢复数据。这样做的目的是为了同时检查我们的所有数据。因为该算法会将所有小于或等于 $\lambda$ 的 $\hat{\beta}_j$ 设为 0，我们不希望它基于索引 $j = 1, \dots, p$。$X$ 的每一列 $j$ 都除以 $scale[j]$，因此估计的 $\beta_j$ 会相应地变大。然后我们也用 $scale[j]$ 除以 $\beta_j$。

**示例 2** 将美国犯罪数据 [https://web.stanford.edu/~hastie/StatLearnSparsity/data.html](https://web.stanford.edu/~hastie/StatLearnSparsity/data.html) 放入文本文件 `crime.txt`，我们设定每百万居民的犯罪率作为目标变量，然后通过执行 Lasso 从下面的列表中选择合适的解释变量。

| 列 | 协变量/响应 | 变量定义 |
| :--- | :--- | :--- |
| 1 | 响应变量 | 每百万居民的犯罪率 |
| 2 | | （我们目前不使用此变量） |
| 3 | 协变量 | 年度警察经费 |
| 4 | 协变量 | 25岁以上拥有4年高中教育的人口百分比 |
| 5 | 协变量 | 16-19岁未在高中就读且非高中毕业生的人口百分比 |
| 6 | 协变量 | 18-24岁在大学就读的人口百分比 |
| 7 | 协变量 | 25岁以上拥有至少4年大学教育的人口百分比 |

我们调用函数 `linear.lasso` 并按如下描述执行：

```r
df = read.table("crime.txt")
x = df[, 3:7]; y = df[, 1]; p = ncol(x); lambda.seq = seq(0, 200, 0.1)
plot(lambda.seq, xlim = c(0, 200), ylim = c(-10, 20), xlab = "lambda", ylab = "beta",
     main = "each coefficient's value for each lambda", type = "n", col = "red")
for (j in 1:p) {
    coef.seq = NULL
    for (lambda in lambda.seq) coef.seq = c(coef.seq, linear.lasso(x, y, lambda)$beta[j])
    par(new = TRUE); lines(lambda.seq, coef.seq, col = j)
}
legend("topright",
       legend = c("annual police funding", "% of people 25 years+ with 4 yrs. of high school",
                  "% of 16-19 year-olds not in highschool and not highschool graduates",
                  "% of people 25 years+ with at least 4 years of college"),
       col = 1:p, lwd = 2, cex = .8)
```

### 每个 λ 对应的系数值

![图 1.4 示例 2 的结果。在 Lasso 的情况下，我们看到随着 λ 增大，系数减小。在某个 λ 处，所有系数都将变为 0。每个系数变为 0 的 λ 值各不相同](img/e27da7dcc93efb526ee3284205ed4153_19_0.png)

如图 1.4 所示，随着 λ 增大，每个系数的绝对值减小。当 λ 达到某个值时，所有系数都变为 0。换句话说，对于每个 λ 值，非零系数的集合是不同的。λ 越大，所选变量的集合就越小。

在执行坐标下降时，通常从一个足够大的 λ 开始，使得每个系数都为零，然后逐渐减小 λ。这种方法称为热启动，它利用了这样一个事实：当我们想要计算所有 λ 值对应的系数 β 时，通过将 β 的初始值设置为前一个 λ 的估计 β，可以提高计算性能。例如，我们可以如下编写程序：

```r
warm.start = function(X, y, lambda.max = 100) {
  dec = round(lambda.max / 50); lambda.seq = seq(lambda.max, 1, -dec)
  r = length(lambda.seq); p = ncol(X); coef.seq = matrix(nrow = r, ncol = p)
  coef.seq[1, ] = linear.lasso(X, y, lambda.seq[1])$beta
  for (k in 2:r) coef.seq[k, ] = linear.lasso(X, y, lambda.seq[k], coef.seq[(k - 1), ])$beta
  return(coef.seq)
}
```

**示例 3** 我们使用热启动方法来重现示例 2 中每个 $\lambda$ 对应的系数 $\beta$。

```r
crime = read.table("crime.txt"); X = crime[, 3:7]; y = crime[, 1]
coef.seq = warm.start(X, y, 200)
p = ncol(X); lambda.max = 200; dec = round(lambda.max / 50)
lambda.seq = seq(lambda.max, 1, -dec)
plot(log(lambda.seq), coef.seq[, 1], xlab = "log(lambda)", ylab = "coefficients",
     ylim = c(min(coef.seq), max(coef.seq)), type = "n")
for (j in 1:p) lines(log(lambda.seq), coef.seq[, j], col = j)
```

首先，我们使 $\lambda$ 的值足够大，使得所有 $\beta_j$ ($j = 1, \dots, p$) 都为 0，然后在执行坐标下降的同时逐渐减小 $\lambda$ 的大小。这里，为简单起见，我们假设对于每个 $j = 1, \dots, p$，有 $\sum_{i=1}^N x_{i,j}^2 = 1$；此外，$\sum_{i=1}^N x_{i,j} y_i$ 的值都不同。在这种情况下，使得 $\beta_j = 0$ ($j = 1, \dots, p$) 的最小 $\lambda$ 可以通过 $\lambda = \max_{1 \le j \le p} \left| \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \right|$ 计算。特别地，对于任何大于此公式的 $\lambda$，都将满足对于所有 $j = 1, \dots, p$，$\beta_j = 0$。那么，我们有 $r_{i,j} = y_i$ ($i = 1, \dots, N$)，并且

$$-\lambda \le -\frac{1}{N} \sum_{i=1}^N x_{i,j} (r_{i,j} - x_{i,j} \beta_j) \le \lambda$$

成立。因此，当我们减小 $\lambda$ 的大小时，某个 $j$ 值将满足 $\frac{1}{N} | \sum_{i=1}^N x_{i,j} (r_{i,j} - x_{i,j} \beta_j) | = \lambda$。同样，由于 $\beta_k = 0$ ($k \ne j$)，如果我们继续减小它，仍然有 $r_{i,j} = y_i$ ($i = 1, \dots, N$)，因此该 $j$ 对应的 $| \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i |$ 的值变得小于 $\lambda$。

作为 Lasso 的标准 R 包，`glmnet` 经常被使用 [11]。

**示例 4（波士顿）** 使用 MASS 包中的波士顿数据集，将第 14 列的变量设为目标变量，其余 13 个变量作为预测变量，我们绘制一个类似于前一个的图形（图 1.5）。

## 1.3 Lasso

图 1.5 示例 4 的执行结果。顶部的数字表示非零估计系数的数量

![](img/e27da7dcc93efb526ee3284205ed4153_21_0.png)

| 列 | 变量 | 变量定义 |
|---|---|---|
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺的地块所占比例 |
| 3 | INDUS | 各城镇非零售商业用地所占比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块临河则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每栋住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单位所占比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 径向公路可达性指数 |
| 10 | TAX | 每 $10,000 的全额房产税率 |
| 11 | PTRATIO | 各城镇的师生比 |
| 12 | BLACK | 各城镇的黑人比例 |
| 13 | LSTAT | 人口中低收入阶层的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以 $1,000 为单位） |

```r
library(glmnet); library(MASS)
df = Boston; x = as.matrix(df[, 1:13]); y = df[, 14]
fit = glmnet(x, y); plot(fit, xvar = "lambda", main = "BOSTON")
```

到目前为止，我们已经了解了 Lasso 在变量选择过程中如何发挥作用。然而，我们尚未解释为何要对 $\beta \in \mathbb{R}^p$ 寻求最小化 (1.5)。为何不考虑最小化以下常见的信息准则

$$\frac{1}{2N}\|y - X\beta\|^2 + \lambda\|\beta\|_0$$

呢？这里，$\|\cdot\|_0$ 表示该向量中非零元素的数量。

Lasso 以及将在下一章讨论的 Ridge 的优势在于，其最小化问题是凸的。对于一个全局凸函数，局部最小值也被视为全局最小值，从而可以有效地找到最优解。另一方面，通过 (1.12) 进行最小化需要变量数量 $p$ 的指数级时间。特别是，由于 (1.7) 中的函数不是凸的，$\|\beta\|_0$ 也不可能是凸的。因此，我们需要转而考虑最小化 (1.5)。一个优化问题只有在存在有效的搜索算法时才变得有意义。

## 1.4 Ridge

在第 1.1 节中，我们对 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$ 做了一个假设，即矩阵 $X^T X$ 是可逆的，并且基于此，我们证明了使平方误差 $\|y - X\beta\|^2$ 最小化的 $\beta$ 由 $\hat{\beta} = (X^T X)^{-1}X^T y$ 给出。

首先，当 $N \ge p$ 时，$X^T X$ 是奇异的可能性并不高，尽管我们可能会遇到另一个问题：当行列式较小时，置信区间会变得很大。为了应对这一点，我们令 $\lambda \ge 0$ 为一个常数，并在平方误差上加上 $\beta$ 的范数乘以 $\lambda$。也就是说，考虑最小化以下式子的方法被普遍使用

$$L := \frac{1}{N}\|y - X\beta\|^2 + \lambda\|\beta\|_2^2$$

这种方法被称为 Ridge。对 $L$ 关于 $\beta$ 求导得到

$$0 = -\frac{2}{N}X^T(y - X\beta) + 2\lambda\beta.$$

如果 $X^T X + \lambda I$ 非奇异，我们得到

$$\hat{\beta} = (X^T X + N\lambda I)^{-1}X^T y.$$

这里，只要 $\lambda > 0$，即使对于 $N < p$ 的情况，$X^T X + N\lambda I$ 也是非奇异的。特别是，由于矩阵 $X^T X$ 是半正定的，其特征值 $\mu_1, \dots, \mu_p$ 都是非负的。因此，$X^T X + N\lambda I$ 的特征值可以通过以下方式计算

$$\det(X^T X + N\lambda I - tI) = 0 \implies t = \mu_1 + N\lambda, \dots, \mu_p + N\lambda > 0,$$

因此它们都是正的。

同样，当所有特征值都为正时，它们的乘积 $\det(X^T X + N\lambda I)$ 也是正的，这等同于说 $X^T X + N\lambda I$ 是非奇异的。请注意，无论 $p, N$ 的大小如何，这总是成立的。当 $N < p$ 时，$X^T X \in \mathbb{R}^{p \times p}$ 的秩小于或等于 $N$，因此该矩阵是奇异的。因此，对于这种情况，以下条件是等价的：

$\lambda > 0 \iff X^T X + N\lambda I$ 是非奇异的。

作为 Ridge 情况的一个例子，我们可以编写以下程序：

```r
ridge = function(X, y, lambda = 0) {
  X = as.matrix(X); p = ncol(X); n = length(y)
  res = centralize(X, y); X = res$X; y = res$y
  ## the process of Ridge is only the next one line
  beta = drop(solve(t(X) %*% X + n * lambda * diag(p)) %*% t(X) %*% y)
  beta = beta / res$X.sd  ## restore data to those of before standardized
  beta.0 = res$y.bar - sum(res$X.bar * beta)
  return(list(beta = beta, beta.0 = beta.0))
}
```

**示例 5** 我们使用与示例 2 相同的美国犯罪数据，并进行以下分析。为了控制每个预测变量的系数大小，我们调用函数 `ridge` 然后执行。

```r
df = read.table("crime.txt")
x = df[, 3:7]; y = df[, 1]; p = ncol(x); lambda.seq = seq(0, 100, 0.1)
plot(lambda.seq, xlim = c(0, 100), ylim = c(-10, 20), xlab = "lambda", ylab = "beta",
     main = "each coefficient's value for each lambda", type = "n", col = "red")
for (j in 1:p) {
  coef.seq = NULL
  for (lambda in lambda.seq) coef.seq = c(coef.seq, ridge(X, y, lambda)$beta[j])
  par(new = TRUE); lines(lambda.seq, coef.seq, col = j)
}
legend("topright",
       legend = c("annual police funding", "% of people 25 years+ with 4 yrs of high school",
                  "% of 16-19 year-olds not in highschool and not highschool graduates",
                  "% of people 25 years+ with at least 4 years of college"),
       col = 1:p, lwd = 2, cex = .8)
```

在图 1.6 中，我们绘制了每个系数如何随 $\lambda$ 的值变化。

### 每个 $\lambda$ 对应的系数值

![](img/e27da7dcc93efb526ee3284205ed4153_24_0.png)

图 1.6 示例 5 的执行结果。基于 Ridge 的系数 $\beta$ 随 $\lambda$ 的变化。随着 $\lambda$ 变大，每个系数都减小到 0

```r
crime = read.table("crime.txt")
X = crime[, 3:7]
y = crime[, 1]
linear(X, y)
```

```
$beta
[1] 10.9806703 -6.0885294  5.4803042  0.3770443  5.5004712
$beta.0
[1] 489.6486
```

```r
ridge(X, y)
```

```
$beta
[1] 10.9806703 -6.0885294  5.4803042  0.3770443  5.5004712
$beta.0
[1] 489.6486
```

```r
ridge(X, y, 200)
```

```
$beta
[1] 0.056351799 -0.019763974  0.077863094 -0.017121797 -0.007039304
$beta.0
[1] 716.4044
```

## 1.5 Lasso 与 Ridge 的比较

接下来，让我们比较 Lasso 的图 1.4 和 Ridge 的图 1.6。我们可以看到，它们在 $\lambda$ 变大时，每个系数的绝对值都趋近于 0 这一点上是相同的。然而，在 Lasso 的情况下，当 $\lambda$ 达到某个值时，其中一个系数会精确地变为零，并且每个变量发生这种情况的时间点各不相同。因此，Lasso 可用于变量选择。

到目前为止，我们已经从分析的角度展示了这一事实，但从几何角度获得直觉也是很好的。图 1.7 中的类似图形在比较 Lasso 和 Ridge 时被广泛使用。

令 $p = 2$，使得 $X \in \mathbb{R}^{N \times p}$ 由两列 $x_{i,1}, x_{i,2} (i = 1, \dots, N)$ 组成。在最小二乘过程中，我们求解使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1, \beta_2$ 值。目前，我们分别用 $\hat{\beta}_1, \hat{\beta}_2$ 表示它们。

这里，如果我们令 $\hat{y}_i = x_{i,1}\hat{\beta}_1 + x_{i,2}\hat{\beta}_2$，我们有

![](img/e27da7dcc93efb526ee3284205ed4153_25_0.png)

图 1.7 每个椭圆以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心，代表连接所有给出相同 (1.13) 值的点的等高线。左图中的菱形是 L1 正则化约束 $|\beta_1| + |\beta_2| \le C'$，而右图中的圆是 L2 正则化约束 $\beta_1^2 + \beta_2^2 \le C$

$$\sum_{i=1}^{N} x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^{N} x_{i,2}(y_i - \hat{y}_i) = 0.$$

然而，由于对于任意 $\beta_1, \beta_2$，

$$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}$$

成立，我们可以将需要最小化的量 $\sum_{i=1}^{N} (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 重写为

$$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^{N} x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^{N} x_{i,1}x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^{N} x_{i,2}^2 + \sum_{i=1}^{N} (y_i - \hat{y}_i)^2 \quad (1.13)$$

当然，如果我们在此处令 $(\beta_1, \beta_2) = (\hat{\beta}_1, \hat{\beta}_2)$，我们就能得到最小值（= RSS）。

因此，我们可以从以下角度来理解 Lasso 和 Ridge 问题：最小化量 (1.5) 和 (1.6) 分别等价于在满足约束条件 $\beta_1^2 + \beta_2^2 \le C$ 和 $|\beta_1| + |\beta_2| \le C'$ 的前提下，寻找使量 (1.13) 最小化的 $(\beta_1, \beta_2)$ 的值（这里，$\lambda$ 较大的情况等价于 $C, C'$ 较小的情况）。

Lasso 的情况与图 1.7 左图相同。椭圆以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心，代表 (1.13) 值相同的等高线。我们扩大椭圆（等高线）的大小，一旦它与菱形接触，对应的 $(\beta_1, \beta_2)$ 值就是 Lasso 的解。如果菱形很小（$\lambda$ 很大），它更可能只接触到菱形的四个顶点之一。在这种情况下，$\beta_1, \beta_2$ 中的一个值将变为 0。然而，在 Ridge 的情况下，如图 1.7 右图所示，一个圆取代了 Lasso 的菱形；因此，$\beta_1 = 0, \beta_2 = 0$ 的情况发生的可能性较小。

在这种情况下，如果最小二乘解 $(\hat{\beta}_1, \hat{\beta}_2)$ 位于图 1.8 的绿色区域内，那么我们的解将是 $\beta_1 = 0$ 或 $\beta_2 = 0$。此外，当菱形很小（$\lambda$ 很大）时，即使 $(\hat{\beta}_1, \hat{\beta}_2)$ 保持不变，绿色区域也会变大，这就是 Lasso 在变量选择中表现良好的原因。

我们不应忽视 Ridge 的一个优点：它在处理多重共线性情况时的表现。也就是说，即使解释变量矩阵包含高度相关的列，它也能处理得很好。我们定义

$$VIF := \frac{1}{1 - R_{X_j|X_{-j}}^2}$$

为 VIF（方差膨胀因子）。这个值越大，第 $j$ 列变量被其他变量解释得越好。这里，$R_{X_j|X_{-j}}^2$ 表示以 $X_j$ 为目标变量，其他变量为预测变量的决定系数平方。

## 1.5 Lasso 与 Ridge 的比较

图 1.8 绿色区域代表如果椭圆中心 $(\hat{\beta}_1, \hat{\beta}_2)$ 位于其中，则最优解将满足 $\beta_1 = 0$ 或 $\beta_2 = 0$ 的区域

![](img/e27da7dcc93efb526ee3284205ed4153_27_0.png)

**示例 6** 我们计算波士顿数据集的 VIF。结果表明，第九和第十个变量（RAD 和 TAX）具有很强的多重共线性。

```r
R2 = function(x, y) {
  y.hat = lm(y - x)$fitted.values; y.bar = mean(y)
  RSS = sum((y - y.hat) ^ 2); TSS = sum((y - y.bar) ^ 2)
  return(1 - RSS / TSS)
}
vif = function(x) {
  p = ncol(x); values = array(dim = p)
  for (j in 1:p) values[j] = 1 / (1 - R2(x[, -j], x[, j]))
  return(values)
}
library(MASS); x = as.matrix(Boston); vif(x)
```

```r
[1] 1.831537 2.352186 3.992503 1.095223 4.586920 2.260374 3.100843
[8] 4.396007 7.808198 9.205542 1.993016 1.381463 3.581585 3.855684
```

在通常的线性回归中，如果 VIF 很大，估计系数 $\hat{\beta}$ 将会不稳定。特别是，如果两列完全相同，则系数无法求解。此外，对于 Lasso，如果两列高度相关，那么通常其中一个会被估计为 0，另一个被估计为非零。然而，在 Ridge 的情况下，对于 $\lambda > 0$，即使 $X$ 的列 $j, k$ 相同，估计也是可解的，并且两者将获得相同的值。

特别地，我们求

$$L = \frac{1}{N} \sum_{i=1}^{N} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j)^2 + \lambda \sum_{j=1}^{p} \beta_j^2$$

关于 $\beta_k, \beta_l$ 的偏导数，并令其等于 0。

$$0 = \begin{cases} -\frac{1}{N} \sum_{i=1}^N x_{i,k}(y_i - \sum_{j=1}^p x_{i,j}\beta_j) + \lambda\beta_k \\ -\frac{1}{N} \sum_{i=1}^N x_{i,l}(y_i - \sum_{j=1}^p x_{i,j}\beta_j) + \lambda\beta_l. \end{cases}$$

然后，将 $x_{i,k} = x_{i,l}$ 代入每个式子，得到

$$\beta_k = \frac{1}{\lambda N} \sum_{i=1}^N x_{i,k}(y_i - \sum_{j=1}^p x_{i,j}\beta_j) = \frac{1}{\lambda N} \sum_{i=1}^N x_{i,l}(y_i - \sum_{j=1}^p x_{i,j}\beta_j) = \beta_l.$$

**示例 7** 我们对变量 $X_1, X_2, X_3$ 和 $X_4, X_5, X_6$ 具有强相关性的情况执行 Lasso。我们生成 $N = 500$ 组数据，其分布如下：

$$z_1, z_2, \epsilon, \epsilon_1, \dots, \epsilon_6 \sim N(0, 1)$$
$$\begin{cases} x_j := z_1 + \epsilon_j/5, & j = 1, 2, 3 \\ x_j := z_2 + \epsilon_j/5, & j = 4, 5, 6 \end{cases}$$
$$y := 3z_1 - 1.5z_2 + 2.\epsilon$$

然后，我们对 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$ 应用带 Lasso 的线性回归分析。我们在图 1.9 中绘制了系数相对于 $\lambda$ 值的变化情况。自然地，人们可能期望每个相关变量应获得相似的系数值，但事实证明 Lasso 并非如此。

```r
n = 500; x = array(dim = c(n, 6)); z = array(dim = c(n, 2))
for (i in 1:2) z[, i] = rnorm(n)
y = 3 * z[, 1] - 1.5 * z[, 2] + 2 * rnorm(n)
for (j in 1:3) x[, j] = z[, 1] + rnorm(n) / 5
for (j in 4:6) x[, j] = z[, 2] + rnorm(n) / 5
glm.fit = glmnet(x, y); plot(glm.fit)
legend("topleft", legend = c("X1", "X2", "X3", "X4", "X5", "X6"), col = 1:6,
       lwd = 2, cex = .8)
```

## 1.6 弹性网

到目前为止，我们已经讨论了 Lasso 和 Ridge 的优缺点。本节研究一种旨在结合两者优点的方法，即弹性网。具体来说，该方法考虑寻找使以下式子最小化的 $\beta$ 的问题

![](img/e27da7dcc93efb526ee3284205ed4153_29_0.png)

图 1.9 示例 7 的执行结果。Lasso 的情况与 Ridge 不同：相关变量没有获得相似的估计系数。当我们使用 glmnet 包时，其默认横轴是 L1 范数 [11]。这是值 $\sum_{j=1}^p |\beta_j|$，它随着 $\lambda$ 的增加而减小。因此，这里的图与以 $\lambda$ 或 $\log \lambda$ 为横轴的图相比是左右反转的。

$$L := \frac{1}{2N} \|y - X\beta\|_2^2 + \lambda \left\{ \frac{1-\alpha}{2} \|\beta\|_2^2 + \alpha \|\beta\|_1 \right\}. \quad (1.14)$$

对于 Lasso（$\alpha=1$）的情况，使 (1.14) 最小化的 $\beta_j$ 是 $\hat{\beta}_j = \frac{S_{\lambda}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2}$，而对于 Ridge（$\alpha=0$）的情况，它是 $\hat{\beta}_j = \frac{\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j}}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda}$。在一般情况下，它是

$$\hat{\beta}_j = \frac{S_{\lambda \alpha}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha)}. \quad (1.15)$$

这被称为弹性网。对于每个 $j = 1, \dots, p$，如果我们求 (1.14) 关于 $\beta_j$ 的次导数，我们得到

$$0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} (y_i - \sum_{k=1}^{p} x_{i,k} \beta_k) + \lambda(1 - \alpha)\beta_j + \lambda \alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$$
$$\Longleftrightarrow 0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} r_{i,j} + \left\{ \frac{1}{N} \sum_{i=1}^{N} x_{i,j}^2 + \lambda(1 - \alpha) \right\} \beta_j + \lambda \alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$$
$$\Longleftrightarrow \left\{ \frac{1}{N} \sum_{i=1}^{N} x_{i,j}^2 + \lambda(1 - \alpha) \right\} \beta = S_{\lambda \alpha} \left( \frac{1}{N} \sum_{i=1}^{N} x_{i,j} r_{i,j} \right).$$

这里，令 $s_j := \frac{1}{N} \sum_{i=1}^{N} x_{i,j} r_{i,j}$，$t_j := \frac{1}{N} \sum_{i=1}^{N} x_{i,j}^2 + \lambda(1 - \alpha)$，以及 $\mu := \lambda \alpha$。我们使用了以下事实：
$$0 \in -s_j + t_j \beta_j + \mu \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases} \Longleftrightarrow t_j \beta_j = S_{\mu}(s_j),$$
其中 $S_{\lambda} : \mathbb{R}^p \rightarrow \mathbb{R}^p$ 是一个对每个元素返回 $S_{\lambda}$ 的函数。

然后，我们可以根据 (1.15) 编写弹性网的程序，如下所示。这里，我们在 # 行添加了一个参数 $\alpha$，唯一本质的变化在于 ## 的三行。

```r
linear.lasso = function(X, y, lambda = 0, beta = rep(0, ncol(X)), alpha = 1)
{
  X = as.matrix(X); n = nrow(X); p = ncol(X); X.bar = array(dim = p)
  for (j in 1:p) {X.bar[j] = mean(X[, j]); X[, j] = X[, j] - X.bar[j]}
  y.bar = mean(y); y = y - y.bar
  scale = array(dim = p)
  for (j in 1:p) {scale[j] = sqrt(sum(X[, j] ^ 2) / n); X[, j] = X[, j] / scale[j]}
  eps = 1; beta.old = beta
  while (eps > 0.001) {
    for (j in 1:p) {
      r = y - as.matrix(X[, -j]) %*% beta[-j]
      beta[j] = soft.th(lambda * alpha, sum(r * X[, j]) / n) / (sum(X[, j] * X[, j]) / n + lambda * (1 - alpha))
    }
    eps = max(abs(beta - beta.old)); beta.old = beta
  }
  for (j in 1:p) beta[j] = beta[j] / scale[j]
  beta.0 = y.bar - sum(X.bar * beta)
  return(list(beta = beta, beta.0 = beta.0))
}
```

## 1.7 关于如何设置 λ 的值

要执行 Lasso，通常使用 CRAN 包 `glmnet`。到目前为止，我们已尝试从头解释计算背后的理论；然而，使用该包中的预编译函数也是一个好主意。
为了设置合适的 λ 值，通常使用交叉验证（CV）方法。³
例如，对每个 λ 进行十折交叉验证，将数据分为十组，其中九组用于估计 β，一组用作测试数据，然后评估模型。通过切换测试组，我们可以总共执行十次此评估，然后计算这些评估值的平均值。接着，我们选择具有最高平均评估值的 λ。如果我们将目标变量和解释变量的样本数据代入函数 `cv.glmnet`，它会评估每个 λ 值，并返回具有最高评估值的 λ 作为输出。

**示例 9** 我们将函数 `cv.glmnet` 应用于示例 2 和 5 中的美国犯罪数据集，获得最优 λ，将其用于常规 Lasso，然后获得 β 的系数。对于每个 λ，该函数还提供测试数据的最小二乘值和置信区间（图 1.11）。图中上方的每个数字代表该 λ 的非零系数数量。

```r
library(glmnet)
df = read.table("crime.txt"); x = as.matrix(df[, 3:7]); y = as.vector(df[,
1])
cv.fit = cv.glmnet(x, y); plot(cv.fit)
lambda.min = cv.fit$lambda.min; lambda.min
```

```
[1] 20.03869
```

```r
fit = glmnet(x, y, lambda = lambda.min); fit$beta
```

```
5 x 1 sparse Matrix of class "dgCMatrix"
        s0
V3  9.656911
V4 -2.527286
V5  3.229431
V6  .
V7  .
```

对于弹性网，我们必须对 (α, λ) 执行双重循环交叉验证。函数 `cv.glmnet` 为我们提供输出 `cvm`，其中包含来自交叉验证的评估值。

> ³ 请参阅同系列的《统计机器学习数学100题（R语言版）》第3章。

**图 1.10** 示例 8 的执行结果。α 越接近 0（模型越接近 Ridge），它处理共线性的能力就越强，这与 α = 1（Lasso）的情况相反，后者相关变量的系数并非等同估计。

**示例 8** 如果我们在示例 7 的 `glm.fit = glmnet(x, y)` 中添加额外参数 `alpha = 0, 0.25, 0.5, 0.75`，我们得到图 1.10 的图形。随着 α 趋近于 0，我们可以观察到相关变量的系数如何变得彼此接近。这一结果揭示了 Ridge 如何应对共线性。

**图 1.11** 示例 9 的执行结果。使用 cv.glmnet，我们获得每个 λ 的评估值（测试数据的残差平方和）。这在图中由红点表示。此外，上下延伸的线是实际值的置信区间。这里的最优值大约是 log λ_min = 3 (λ_min = 20)。顶部的每个数字 5, . . . , 5, 4, 4, 3, . . . , 3, 2, 1, 1, 1 代表非零系数的数量。

**示例 10** 我们生成随机数作为数据，并尝试对 (α, λ) 进行双重循环交叉验证。

```r
n = 500; x = array(dim = c(n, 6)); z = array(dim = c(n, 2))
for (i in 1:2) z[, i] = rnorm(n)
y = 3 * z[, 1] - 1.5 * z[, 2] + 2 * rnorm(n)
for (j in 1:3) x[, j] = z[, 1] + rnorm(n) / 5
for (j in 4:6) x[, j] = z[, 2] + rnorm(n) / 5
best.score = Inf
for (alpha in seq(0, 1, 0.01)) {
  res = cv.glmnet(x, y, alpha = alpha)
  lambda = res$lambda.min; min.cvm = min(res$cvm)
  if (min.cvm < best.score) {alpha.min = alpha; lambda.min = lambda; best.score = min.cvm}
}
alpha.min
```

```
[1] 0.47
```

```r
lambda.min
```

```
[1] 0.05042894
```

```r
glmnet(x, y, alpha = alpha.min, lambda = lambda.min)$beta
```

```
6 x 1 sparse Matrix of class "dgCMatrix"
           s0
V1  1.0562856
V2  0.9382231
V3  0.9258483
V4 -0.3443867
V5          .
V6          .
```

```r
glm.fit = glmnet(x, y, alpha = alpha.min)
plot(glm.fit)
```

我们在图 1.12 中绘制了 α 为最优（在交叉验证意义上）时的系数值图。

**图 1.12** 示例 7 中六个变量的系数估计值。这里，我们使用交叉验证的最优 α 作为参数。

# 习题 1–20

在以下习题中，我们从 N 组 p 个解释变量和一个目标变量数据 (x₁,₁, ..., x₁,ₚ, y₁), ..., (xₙ,₁, ..., xₙ,ₚ, yₙ) 中估计截距 β₀ 和系数 β = (β₁, ..., βₚ)。我们从每个 xᵢ,ⱼ 中减去 x̄ⱼ = 1/N Σᵢ₌₁ᴺ xᵢ,ⱼ (j = 1, ..., p)，从每个 yᵢ 中减去 ȳ = 1/N Σᵢ₌₁ᴺ yᵢ，使得每个变量的均值为 0，然后估计 β（估计值记为 β̂）。最后，我们令 β̂₀ = ȳ - Σⱼ₌₁ᵖ x̄ⱼβ̂ⱼ。再次，我们令 X = (xᵢ,ⱼ)₁≤ᵢ≤ₙ, ₁≤ⱼ≤ₚ ∈ ℝᴺˣᵖ 和 y = (yᵢ)₁≤ᵢ≤ₙ ∈ ℝᴺ。

1. 证明以下两个等式成立：

$$\begin{bmatrix} \frac{\partial}{\partial \beta_1} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \\ \vdots \\ \frac{\partial}{\partial \beta_p} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \end{bmatrix} = -2 \begin{bmatrix} x_{1,1} & \cdots & x_{N,1} \\ \vdots & \ddots & \vdots \\ x_{1,p} & \cdots & x_{N,p} \end{bmatrix} \begin{bmatrix} y_1 - \sum_{k=1}^p \beta_k x_{1,k} \\ \vdots \\ y_N - \sum_{k=1}^p \beta_k x_{N,k} \end{bmatrix} = -2X^T(y - X\beta). \text{(cf. (1.1))}$$

此外，当 $X^T X$ 可逆时，证明使 $\|y - X\beta\|_2^2 := \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2$ 最小化的 $\beta$ 值由 $\hat{\beta} = (X^T X)^{-1} X^T y$ 给出。这里，对于 $z = [z_1, \dots, z_N]^T \in \mathbb{R}^N$，我们定义 $\|z\|_2 := \sqrt{z_1^2 + \cdots + z_N^2}$。然后，用 R 语言编写一个名为 `linear` 的函数程序。该函数接受矩阵 $X \in \mathbb{R}^{N \times p}$ 和向量 $y \in \mathbb{R}^N$ 作为输入，然后计算估计的截距 $\hat{\beta}_0 \in \mathbb{R}$ 和估计的斜率 $\hat{\beta} \in \mathbb{R}^p$ 作为输出。请完成下面的空白 (1),(2)。这里，使用了对 $X, y$ 进行均值中心化的函数 `centralize`。在下面的第三和第四行中，$X, y$ 已经被中心化了。

```r
linear = function(X, y) {
  n = nrow(X); p = ncol(X)
  res = centralize(X, y, standardize = FALSE)
  X = res$X; y = res$y
  beta = as.vector(## blank (1) ##)
  beta.0 = ## blank (2) ##
  return(list(beta = beta, beta.0 = beta.0))
}
```

2. 对于一个凸（向下）函数 $f : \mathbb{R} \to \mathbb{R}$，对于 $x_0 \in \mathbb{R}$，我们有

$$f(x) \geq f(x_0) + z(x - x_0) \quad (x \in \mathbb{R}). \quad \text{(cf. (1.8))}$$

$z \in \mathbb{R}$ 的集合（次导数）记为 $\partial f(x_0)$。证明以下函数 $f$ 是凸的。此外，在 $x_0 = 0$ 处，求 $\partial f(x_0)$。

- (a) $f(x) = x$
- (b) $f(x) = |x|$

*提示* 对于任意 $0 < \alpha < 1$ 和 $x, y \in \mathbb{R}$，如果 $f(\alpha x + (1 - \alpha)y) \leq \alpha f(x) + (1 - \alpha) f(y)$ 成立，则称 $f$ 是凸的。对于 (b)，证明 $|x| \geq zx$ ($x \in \mathbb{R}$) $\Longleftrightarrow -1 \leq z \leq 1$。

3. (a) 如果函数 $g(x), h(x)$ 是凸的，证明对于任意 $\beta, \gamma \geq 0$，函数 $\beta g(x) + \gamma h(x)$ 是凸的。

(b) 证明函数 $f(x) = \begin{cases} 1, & x \neq 0 \\ 0, & x = 0 \end{cases}$ 不是凸的。

(c) 判断以下关于 $\beta \in \mathbb{R}^p$ 的函数是否是凸的。此外，提供证明。

- i. $\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_0$
- ii. $\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1$
- iii. $\frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2$

这里，$\|\cdot\|_0$ 表示非零元素的数量，$\|\cdot\|_1$ 表示所有元素绝对值的和，$\|\cdot\|_2$ 表示每个元素平方和的平方根。此外，令 $\lambda \geq 0$。

4. 对于一个凸函数 $f : \mathbb{R} \to \mathbb{R}$，假设它在 $x = x_0$ 处可微。回答以下问题。

(a) 证明 $f(x) \geq f(x_0) + f'(x_0)(x - x_0)$。
*提示* 从 $f(\alpha x + (1 - \alpha)x_0) \leq \alpha f(x) + (1 - \alpha)f(x_0)$ 出发，推导出以下公式并取极限。

$$f(x) \geq f(x_0) + \frac{f(x_0 + \alpha(x - x_0)) - f(x)}{\alpha(x - x_0)}(x - x_0).$$

(b) 证明集合 $\partial f(x_0)$ 仅包含 $f$ 在 $x = x_0$ 处的导数作为其元素。
*提示* 在最后部分，你可以进行类似于以下的计算：

$$f(x) \geq f(x_0) + z(x - x_0) \quad (x \in \mathbb{R})$$
$$\implies \begin{cases} \frac{f(x) - f(x_0)}{x - x_0} \geq z, & x > x_0 \\ \frac{f(x) - f(x_0)}{x - x_0} \leq z, & x < x_0 \end{cases}$$
$$\implies \lim_{x \to x_0 - 0} \frac{f(x) - f(x_0)}{x - x_0} \leq z \leq \lim_{x \to x_0 + 0} \frac{f(x) - f(x_0)}{x - x_0}.$$

然而，这种情况仍然留下两种可能性：要么是 $\{f'(x_0)\}$，要么是空集。

5. 求以下函数的局部最小值。此外，使用 R 语言绘制范围 $-2 \leq x \leq 2$ 的图形。

- (a) $f(x) = x^2 - 3x + |x|$
- (b) $f(x) = x^2 + x + 2|x|$

*提示* 分为三种情况：$x < 0$，$x = 0$，$x > 0$。

6. $x \in \mathbb{R}^{N \times p}$ 的 $(i, j)$ 项和 $y \in \mathbb{R}^N$ 的第 $i$ 个元素分别记为 $x_{i,j}$ 和 $y_i$。令 $\lambda \geq 0$；我们想找到使以下式子最小化的 $\beta_1, \dots, \beta_p$$$L := \frac{1}{2N} \sum_{i=1}^{N} (y_i - \sum_{j=1}^{p} \beta_j x_{i,j})^2 + \lambda \sum_{j=1}^{p} |\beta_j|.$$

此处，我们假设

$$\frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,k} = \begin{cases} 1, & j = k \\ 0, & j \neq k \end{cases} \quad (1.16)$$

并令 $s_j = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} y_i$。对于 $\lambda > 0$，固定 $\beta_k (k \neq j)$ 不变，求 $L$ 关于 $\beta_j$ 的次导数。此外，求使 $L$ 达到最小值的 $\beta_j$ 的值。

*提示* 考虑以下每种情况：$\beta_j > 0$，$\beta_j = 0$，$\beta_j < 0$。例如，当 $\beta_j = 0$ 时，我们有 $-\beta_j + s_j - \lambda[-1, 1] \ni 0$，但这等价于 $-\lambda \leq s_j \leq \lambda$。

7. (a) 令 $\lambda \geq 0$；定义函数 $S_{\lambda}(x)$ 如下：

$$S_{\lambda}(x) := \begin{cases} x - \lambda, & x > \lambda \\ 0, & |x| \leq \lambda \\ x + \lambda, & x < -\lambda. \end{cases}$$

对于此函数 $S_{\lambda}(x)$，利用函数 $(x)_+ = \max\{x, 0\}$ 以及

$$\text{sign}(x) = \begin{cases} -1, & x < 0 \\ 0, & x = 0 \\ 1, & x > 0 \end{cases}$$

证明它可以重新表示为 $S_{\lambda}(x) = \text{sign}(x)(|x| - \lambda)_+$。

(b) 用 R 语言编写一个执行 (a) 的程序。将其命名为 `soft.th`。然后，执行以下代码以查看其是否正确工作。

```
curve(soft.th(5, x), -10, 10)
```

*提示* 在 R 语言中，如果我们通过分情况或使用 `max` 来定义一个函数，它将不会为我们绘制图形。请改用 `sign`、`abs` 和 `pmax`。

8. 对于不满足练习 6 假设 (1.16) 的情况，如果我们固定 $\beta_k (k \neq j)$，然后按顺序对 $j = 1, \ldots, p$ 更新

$$\begin{cases} r_i := y_i - \sum_{k \neq j} \beta_k x_{i,k} & (i = 1, \dots, n) \\ \beta_j := S_{\lambda} \left( \frac{1}{n} \sum_{i=1}^{n} x_{i,j} r_i \right) / \left( \frac{1}{n} \sum_{i=1}^{n} x_{i,j}^2 \right) \end{cases}$$

通过重复此过程，我们可以求解出 $\beta_1, \ldots, \beta_p$。此外，为了计算截距，首先对数据进行中心化；然后，可以通过令

$$\beta_0 := \bar{y} - \sum_{j=1}^p \beta_j \bar{x}_j.$$

来计算截距。此处，我们记 $\bar{x}_j = \frac{1}{N} \sum_{i=1}^n x_{i,j}$ 和 $\bar{y}_j = \frac{1}{N} \sum_{i=1}^n y_i$。完成以下空白处并执行程序。此外，通过令 $\lambda = 10, 50, 100$，检查曾经为 0 的系数如何相应变化。

要执行以下代码，请访问网站 https://web.stanford.edu/~hastie/StatLearnSparsity/data.html 并下载美国犯罪数据。然后，将其存储在名为 crime.txt 的文件中。

```
linear.lasso = function(X, y, lambda = 0) {
  X = as.matrix(X); n = nrow(X); p = ncol(X)
  res = centralize(X, y); X = res$X; y = res$y
  eps = 1; beta = rep(0, p); beta.old = rep(0, p)
  while (eps > 0.001) {
    for (j in 1:p) {
      r = ## 空白 (1) ##
      beta[j] = soft.th(lambda, sum(r * X[, j]) / n)
    }
    eps = max(abs(beta - beta.old)); beta.old = beta
  }
  beta = beta / res$X.sd
  beta.0 = ## 空白 (2) ##
  return(list(beta = beta, beta.0 = beta.0))
}
crime = read.table("crime.txt"); X = crime[, 3:7]; y = crime[, 1]
linear.lasso(X, y, 10); linear.lasso(X, y, 50); linear.lasso(X, y, 100)
```

9. glmnet 是一个常用于执行 Lasso 的 R 包。以下代码使用 glmnet 对美国犯罪数据进行稀疏回归分析。

```
library(glmnet)
df = read.table("crime.txt"); x = as.matrix(df[, 3:7]); y = df[, 1]
fit = glmnet(x, y); plot(fit, xvar = "lambda")
```

参照上述内容，通过将第 14 列设为目标变量，其余 13 列设为解释变量，对波士顿数据集$^6$进行类似分析，并以相同方式绘制图形。

| 列 | 变量 | 变量定义 |
| :--- | :--- | :--- |
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺的地块所占比例 |
| 3 | INDUS | 城镇非零售商业用地所占比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每栋住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单位所占比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 放射状高速公路的可达性指数 |
| 10 | TAX | 每 $10,000 的全额财产税率 |
| 11 | PTRATIO | 城镇师生比 |
| 12 | BLACK | 城镇黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以 $1,000 为单位） |

10. 坐标下降法从一个较大的 $\lambda$ 开始，使得所有系数初始为 0，然后逐渐减小 $\lambda$ 的大小。此外，在每次迭代中，考虑使用上一个 $\lambda$ 估计的系数作为下一个 $\lambda$ 迭代的初始值（热启动）。我们考虑以下程序并将其应用于美国犯罪数据。填写空白处。

```
warm.start = function(X, y, lambda.max = 100) {
  dec = round(lambda.max / 50); lambda.seq = seq(lambda.max, 1, -dec)
  r = length(lambda.seq); p = ncol(X); coef.seq = matrix(nrow = r, ncol = p)
  coef.seq[1, ] = linear.lasso(X, y, lambda.seq[1])$beta
  for (k in 2:r) coef.seq[k, ] = ## 空白 ##
  return(coef.seq)
}
crime = read.table("crime.txt"); X = crime[, 3:7]; y = crime[, 1]
coef.seq = warm.start(X, y, 200)
p = ncol(X)
lambda.max = 200
dec = round(lambda.max / 50)
lambda.seq = seq(lambda.max, 1, -dec)
plot(log(lambda.seq), coef.seq[, 1], xlab = "log(lambda)", ylab = "Coefficient",
     ylim = c(min(coef.seq), max(coef.seq)), type = "n")
for (j in 1:p) lines(log(lambda.seq), coef.seq[, j], col = j)
```

接下来，设置足够大的 $\lambda$ 使得所有初始系数为 0，我们执行坐标下降法。对于每个 $j$，证明当 $\sum_{i=1}^N x_{i,j}^2 = 1$ 且对于所有 $j = 1, \dots, p$，$\sum_{i=1}^N x_{i,j}y_i$ 各不相同时，使得每个变量系数为 0 的最小 $\lambda$ 由 $\lambda = \max_{1 \le j \le p} \left| \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \right|$ 给出。此外，执行以下代码：

```
x = as.matrix(X); y = as.vector(y); cv = cv.glmnet(x, y); plot(cv)
```

数字 $n$ 的含义是什么？

11. 记 $X^T X$ 的特征值为 $\gamma_1, \dots, \gamma_p$。利用它们推导 $X^T X$ 的逆不存在的条件。此外，证明 $X^T X + N\lambda I$ 的特征值为 $\gamma_1 + N\lambda, \dots, \gamma_p + N\lambda$。而且，只要满足 $\lambda > 0$，证明 $X^T X + N\lambda I$ 总是有逆。此处，我们可以使用一个事实（无需证明）：半正定矩阵的特征值都是非负的。

12. 令 $\lambda \ge 0$。求使下式最小化的 $\beta$

$$\frac{1}{2N} \|y - X\beta\|_2^2 + \frac{\lambda}{2} \|\beta\|_2^2 := \frac{1}{2N} \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \dots - \beta_p x_{i,p})^2 + \frac{\lambda}{2} \sum_{j=1}^p \beta_j^2 \text{ (cf. (1.8))}$$

（岭回归）。

13. 在练习 1 的函数 `linear` 中添加额外参数 $\lambda \ge 0$，编写一个执行练习 1.7 过程的 R 程序 `ridge`。执行该程序，并检查你的结果是否与以下示例匹配。

```
crime = read.table("crime.txt")
X = crime[, 3:7]
y = crime[, 1]
linear(X, y)
```

```
$beta
[1] 10.9806703 -6.0885294  5.4803042  0.3770443  5.5004712
$beta.0
[1] 489.6486
```

函数 `ridge` 的输出应如下所示：

```
ridge(X, y)
```

```
$beta
[1] 10.9806703 -6.0885294  5.4803042  0.3770443  5.5004712
$beta.0
[1] 489.6486
```

```
ridge(x, y, 200)
```

```
$beta
[1] 0.056351799 -0.019763974  0.077863094 -0.017121797 -0.007039304
$beta.0
[1] 716.4044
```

14. 下面的代码按以下顺序对美国犯罪数据进行分析：在改变 λ 值的同时，使用函数 ridge 求解系数，并绘制每个系数如何变化的图形。在程序中，将 lambda.seq 改为 log(lambda.seq)，并将水平轴标签从 lambda 改为 log(lambda)。然后，绘制图形（并更改标题（主要部分））。

```
df = read.table("crime.txt"); x = df[, 3:7]; y = df[, 1]; p = ncol(x)
lambda.max = 3000; lambda.seq = seq(1, lambda.max)
plot(lambda.seq, xlim = c(0, lambda.max), ylim = c(-12, 12),
     xlab = "lambda", ylab = "coefficients", main = "changes in
     coefficients according to lambda",
     type = "n", col = "red")          ## 这 1 行
for (j in 1:p) {
    coef.seq = NULL
    for (lambda in lambda.seq) coef.seq = c(coef.seq, ridge(x, y, lambda)$
    beta[j])
    par(new = TRUE)
    lines(lambda.seq, coef.seq, col = j)      ## 这 1 行
}
legend("topright",
       legend = c("年度警察经费", "25 岁以上拥有 4 年高中学历的人口百分比",
                  "16-19 岁未在高中就读且非高中毕业生的人口百分比",
                  "25 岁以上拥有至少 4 年大学学历的人口百分比"),
       col = 1:p, lwd = 2, cex = .8)
```

15. 对于给定的 $x_{i,1}, x_{i,2}, y_i \in \mathbb{R} (i = 1, \dots, N)$，使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1, \beta_2$ 记为 $\hat{\beta}_1, \hat{\beta}_2$，而 $\hat{\beta}_1 x_{i,1} + \hat{\beta}_2 x_{i,2}$ 记为 $\hat{y}_i, (i = 1, \dots, N)$。

(a) 证明以下两个等式成立：
i. $\sum_{i=1}^N x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^N x_{i,2}(y_i - \hat{y}_i) = 0$。
ii. 对于任意 $\beta_1, \beta_2$，
$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}$。

此外，对于任意 $\beta_1, \beta_2$，证明量 $\sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 可以重写为

$$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^N x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^N x_{i,1} x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^N x_{i,2}^2 + \sum_{i=1}^N (y_i - \hat{y}_i)^2. \text{ (参见 (1.13))}$$

(b) 假设 $\sum_{i=1}^N x_{i,1}^2 = \sum_{i=1}^N x_{i,2}^2 = 1$，$\sum_{i=1}^N x_{i,1} x_{i,2} = 0$。在通常的最小二乘法中，我们选择 $\beta_1 = \hat{\beta}_1$，$\beta_2 = \hat{\beta}_2$。然而，当存在约束要求 $|\beta_1| + |\beta_2|$ 小于或等于某个值时，我们必须将问题视为从一个以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心（半径尽可能小）的圆中选择一个点 $(\beta_1, \beta_2)$，该点必须位于约束的正方形内。固定顶点为 $(1, 0)$、$(0, 1)$、$(-1, 0)$、$(0, -1)$ 的正方形，并固定正方形外的一点 $(\hat{\beta}_1, \hat{\beta}_2)$。然后，考虑以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心的圆。我们扩大圆（增加其半径）直到它接触到正方形。现在，画出 $(\hat{\beta}_1, \hat{\beta}_2)$ 的范围，使得当圆接触到正方形时，接触点的其中一个坐标为0。

(c) 在 (b) 中，如果将正方形替换为半径为1的圆（圆与圆相切），会发生什么？

16. 一个矩阵 $X$ 由 $p$ 个解释变量组成，每个变量有 $N$ 个样本。如果它有两列在所有 $N$ 个样本中都相等，令 $\lambda > 0$，执行岭回归，并证明这两个向量的估计系数将相等。

*提示* 注意

$$L = \frac{1}{N} \sum_{i=1}^N (y_i - \beta_0 - \sum_{j=1}^p x_{i,j} \beta_j)^2 + \lambda \sum_{j=1}^p \beta_j^2.$$

分别对 $\beta_k$、$\beta_l$ 求偏导，得到 $-\frac{1}{N} \sum_{i=1}^N x_{i,k} (y_i - \beta_0 - \sum_{j=1}^p x_{i,j} \beta_j) + \lambda \beta_k$ 和 $-\frac{1}{N} \sum_{i=1}^N x_{i,l} (y_i - \beta_0 - \sum_{j=1}^p x_{i,j} \beta_j) + \lambda \beta_l$。两者都必须为0。将 $x_{i,k} = x_{i,l}$ 代入每个式子。

17. 我们对 $Y$ 是目标变量且变量 $X_1, X_2, X_3$ 与 $X_4, X_5, X_6$ 高度相关的情况执行 Lasso 线性回归分析。我们生成 $N = 500$ 组数据，其分布遵循以下关系，然后对 $X \in \mathbb{R}^{N \times p}$、$y \in \mathbb{R}^N$ 应用 Lasso 线性回归分析。

$z_1, z_2, \epsilon, \epsilon_1, \dots, \epsilon_6 \sim N(0, 1)$
$\begin{cases} x_j := z_1 + \epsilon_j/5, & j = 1, 2, 3 \\ x_j := z_2 + \epsilon_j/5, & j = 4, 5, 6 \end{cases}$
$y := 3z_1 - 1.5z_2 + 2.\epsilon$

填写下面的空白 (1)、(2)。绘制图形显示每个系数如何随 $\lambda$ 变化。

```r
n = 500; x = array(dim = c(n, 6)); z = array(dim = c(n, 2))
for (i in 1:2) z[, i] = rnorm(n)
y = ## blank (1) ##
for (j in 1:3) x[, j] = z[, 1] + rnorm(n) / 5
for (j in 4:6) x[, j] = z[, 2] + rnorm(n) / 5
glm.fit = glmnet(## blank (2) ##); plot(glm.fit)
```

18. 不使用通常的 Lasso 或岭回归，我们寻找使下式最小化的 $\beta_0, \beta$ 值
$$\frac{1}{2N} \|y - \beta_0 - X\beta\|_2^2 + \lambda \left\{ \frac{1-\alpha}{2} \|\beta\|_2^2 + \alpha \|\beta\|_1 \right\} \quad (\text{参见 } (1.14)) \quad (1.17)$$
（我们对 $X, y$ 数据进行均值中心化，最初令 $\beta_0 = 0$，稍后恢复其值）。
在 Lasso ($\alpha = 1$) 的情况下，使 (1.14) 最小化的 $\beta_j$ 由 $\hat{\beta}_j = \frac{S_{\lambda}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2}$ 给出；在岭回归 ($\alpha = 0$) 的情况下，由 $\hat{\beta}_j = \frac{\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j}}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda}$ 给出；或者在一般情况下，由
$$\hat{\beta}_j = \frac{S_{\lambda \alpha}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha)} \quad (\text{参见 } (1.15)) \quad (1.18)$$
（弹性网情况）给出。通过求 (1.17) 关于 $\beta_j$ 的次导数，并依次证明下面的三个等式，证明 (1.18) 成立。这里，$x_j$ 表示 $X$ 的第 $j$ 列。

i. $0 \in -\frac{1}{N} X^T(y - X\beta) + \lambda(1-\alpha)\beta_j + \lambda\alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0; \end{cases}$
ii. $0 = -\frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j} + \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha) \right\} \beta_j + \lambda\alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0; \end{cases}$
iii. $\left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha) \right\} \beta = S_{\lambda \alpha} \left( \frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j} \right)$.

此外，修改练习 8 中的函数 `linear.lasso`，使其默认参数为 `alpha = 1`，并通过将公式更改为 (1.18) 来推广它。

另外，通过除以 $\sqrt{\sum_{i=1}^N (y_i - \bar{y})^2 / N}$ 来校正 $1 - \alpha$ 的值（`glmnet` 中存在此归一化）。

19. 对于练习 1.7 中的函数 `glm.fit = glmnet(x, y)`，添加选项 `alpha = 0.3` 并查看输出。`alpha = 0`（岭回归）和 `alpha = 1`（Lasso）之间有什么区别？

20. 即使对于弹性网的情况，我们也需要为 $\alpha$ 选择最优值。在下面提供的程序中，`glmnet` 函数的输出 `cvm` 包含了针对特定 $\alpha$ 值的每个 $\lambda$ 的平方误差。然后，它将该 $\alpha$ 赋值为平方误差的最小值（该最小值由某个 $\lambda$ 达到），算法比较每个 $\alpha$ 并返回具有最小平方误差的那个。一旦我们获得最优的 $\alpha$，就绘制一个类似于练习 1.7 的图形。

```r
1 alpha = seq(0.01, 0.99, 0.01); m = length(alpha); mse = array(dim = m)
2 for (i in 1:m) {cvg = cv.glmnet(x, y, alpha = alpha[i]); mse[i] = min(cvg$cvm)}
3 best.alpha = alpha[which.min(mse)]; best.alpha
4 cva = cv.glmnet(x, y, alpha = best.alpha)
5 best.lambda = cva$lambda.min; best.lambda
```

# 第2章
广义线性回归

在本章中，我们考虑所谓的广义线性回归，它包括逻辑回归（二元和多元情况）、泊松回归和 Cox 回归。我们可以将这些问题表述为最大化似然函数，并通过应用牛顿法来求解：对参数求对数似然函数的导数，并解出导数为零的方程。

一般来说，最大似然法的解可能没有有限值，即使应用牛顿法也可能不收敛。然而，如果我们通过 Lasso 正则化对数似然函数，$\lambda$ 的值越大，收敛的可能性就越大，并且我们可以选择相关变量。

### 2.1 线性回归中 Lasso 的推广

在第1章中，对 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$ 进行中心化并消除截距 $\beta_0 \in \mathbb{R}$ 后，对于给定的 $\lambda \geq 0$，我们得到使下式最小化的 $\beta$ 值

$$\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1$$

在本节中，令 $W \in \mathbb{R}^{N \times N}$ 为非负定矩阵，我们得到扩展线性回归的 Lasso 解。

$$L_0 := \frac{1}{2N} (y - \beta_0 - X\beta)^T W (y - \beta_0 - X\beta) .$$

为此，我们对 $X$ 和 $y$ 的每一列进行中心化，并消除 $\beta_0$。特别是，如果我们对以下内容进行中心化

$$\begin{cases} \bar{X}_k := \frac{\sum_{i=1}^N \sum_{j=1}^N w_{i,j} x_{j,k}}{\sum_{i=1}^N \sum_{j=1}^N w_{i,j}}, & k = 1, \dots, p \\ \bar{y} := \frac{\sum_{i=1}^N \sum_{j=1}^N w_{i,j} y_j}{\sum_{i=1}^N \sum_{j=1}^N w_{i,j}} \end{cases}$$
$$\begin{cases} x_{i,k} \leftarrow x_{i,k} - \bar{X}_k, & i = 1, \dots, N, \ k = 1, \dots, p \\ y_i \leftarrow y_i - \bar{y}, & i = 1, \dots, N \end{cases}$$

对于 $i = 1, \dots, N$，考虑权重 $W = (w_{i,j})$，我们有 $\sum_{i=1}^N \sum_{j=1}^N w_{i,j} y_j = 0$ 和 $\sum_{i=1}^N \sum_{j=1}^N w_{i,j} x_{i,k} = 0$，这意味着通过将所有行相加得到的方程

$$\frac{\partial L_0}{\partial \beta_0} = -\frac{1}{N} W(y - \beta_0 - X\beta)$$
$$= -\frac{1}{N} \left[ \begin{matrix} \sum_{j=1}^N w_{1,j} y_j - \beta_0 \sum_{j=1}^N w_{1,j} - \sum_{j=1}^N w_{1,j} \sum_{k=1}^p x_{j,k} \beta_k \\ \vdots \\ \sum_{j=1}^N w_{N,j} y_j - \beta_0 \sum_{j=1}^N w_{N,j} - \sum_{j=1}^N w_{N,j} \sum_{k=1}^p x_{j,k} \beta_k \end{matrix} \right] = \left[ \begin{matrix} 0 \\ \vdots \\ 0 \end{matrix} \right].$$

的解

$$\hat{\beta}_0 = \bar{y} - \sum_{k=1}^p \bar{X}_k \hat{\beta}_k \tag{2.1}$$

为零。一旦我们得到中心化，我们就最小化

$$L(\beta) := \frac{1}{2N} (y - X\beta)^T W(y - X\beta) + \lambda \|\beta\|_1.$$

如果我们执行 Cholesky 分解 $W = M^T M$ 并定义 $V := MX$，$u := My$，我们可以写成

$$L(\beta) = \frac{1}{2N} \|u - V\beta\|_2^2 + \lambda \|\beta\|_1.$$

从得到的 $\hat{\beta}$ 和 (2.1)，我们得到 $\hat{\beta}_0$。

我们展示一个实现该过程的示例 R 程序：

```r
1  W.linear.lasso = function(X, y, W, lambda = 0) {
2    n = nrow(X); p = ncol(X); X.bar = array(dim = p)
3    for (k in 1:p) {
4      X.bar[k] = sum(W %*% X[, k]) / sum(W)
5      X[, k] = X[, k] - X.bar[k]
6    }
7    y.bar = sum(W %*% y) / sum(W); y = y - y.bar
8    L = chol(W)
9    # L = sqrt(W)
```

## 2.1 线性回归中Lasso的推广

```r
10  u = as.vector(L %*% y); V = L %*% X
11  beta = linear.lasso(V, u, lambda)$beta
12  beta.0 = y.bar - sum(X.bar * beta)
13  return(c(beta.0, beta))
14 }
```

作为函数 `W.linear.lasso` 输入的矩阵 X 有 p 列，对应于变量的数量。该函数的输出不是一个列表，而是一个长度为 p + 1 的向量，按顺序包含截距和斜率。

对于大小为 N 的矩阵，Cholesky 分解需要 O(N^3) 的执行时间，并且当 N 过大时会发生错误。然而，在本章讨论的问题中，矩阵 W 是对角矩阵，且对角元素为正。在这些情况下，我们可以用 `L = diag(sqrt(W))` 替换 `L = chol(W)`。此外，由于我们考虑的是稀疏情况，可以假设 N 相对于 p 并不大。

## 2.2 二值数据的逻辑回归

设 Y 是一个取值于 {0, 1} 的随机变量。我们假设对于每个 x ∈ R^p（行向量），存在 β_0 ∈ R 和 β = [β_1, ..., β_p] ∈ R^p，使得概率 P(Y = 1 | x) 满足

log P(Y = 1 | x) / P(Y = 0 | x) = β_0 + xβ (2.2)

（逻辑回归）。那么，我们可以将 (2.2) 写为

P(Y = 1 | x) = exp(β_0 + xβ) / (1 + exp(β_0 + xβ)) . (2.3).

**例 11** 设 p = 1 且 β_0 = 0。我们展示由 (2.3) 右侧给出的分布形状，其中 β ∈ R 取不同值。β > 0 的值越大，P(Y = 1 | x) 在 x = 0 处从几乎为零增长到几乎为一的过程就越突然。我们在图 2.1 中展示了这些曲线。

```r
1  f = function(x) return(exp(beta.0 + beta * x) / (1 + exp(beta.0 + beta * x)))
2  beta.0 = 0; beta.seq = c(0, 0.2, 0.5, 1, 2, 10)
3  m = length(beta.seq)
4  beta = beta.seq[1]
5  plot(f, xlim = c(-10, 10), ylim = c(0, 1), xlab = "x", ylab = "y",
6      col = 1, main = "Logistic Curve")
7  for (i in 2:m) {
8    beta = beta.seq[i]
9    par(new = TRUE)
10   plot(f, xlim = c(-10, 10), ylim = c(0, 1), xlab = "", ylab = "",
11       axes = FALSE, col = i)
12  }
13  legend("topleft", legend = beta.seq, col = 1:length(beta.seq), lwd = 2, cex = .8)
14  par(new = FALSE)
```

图 2.1 例 11 的执行结果。设定 $\beta_0 = 0$，我们绘制当 $\beta > 0$ 变化时 (2.3) 的曲线

### 逻辑曲线

![](img/e27da7dcc93efb526ee3284205ed4153_48_0.png)

另一方面，如果我们通过 $Y \rightarrow 2Y - 1$ 变换变量 $Y$，使得 $Y$ 取值于 $\{-1, 1\}$，那么分布可以表示为

$$P(Y = y \mid x) = \frac{1}{1 + \exp\{-y(\beta_0 + x\beta)\}}. \tag{2.4}$$

特别地，如果 (2.2) 中 $x \in \mathbb{R}^p$ 和 $Y \in \{-1, 1\}$ 的实现值为 $(x_i, y_i)$，$i = 1, \ldots, N$，那么似然函数为 $\prod_{i=1}^N \frac{1}{1 + e^{-y_i(\beta_0 + x_i\beta)}}$，这是 $P(Y = 1 \mid x_i) = \frac{e^{\beta_0 + x_i\beta}}{1 + e^{\beta_0 + x_i\beta}} = \frac{1}{1 + e^{-(\beta_0 + x_i\beta)}}$ 和 $P(Y = -1 \mid x_i) = \frac{1}{1 + e^{\beta_0 + x_i\beta}}$ 对于 $i = 1, \ldots, N$ 的乘积。

为简化起见，在下文中，我们将最大化似然函数等同于最小化负对数似然函数 $L$。

$$L := \frac{1}{N} \sum_{i=1}^N \log(1 + \exp\{-y_i(\beta_0 + x_i\beta)\}). \tag{2.5}$$

令 $v_i := \exp\{-y_i(\beta_0 + x_i\beta)\}$，$i = 1, \ldots, N$，以及

$$u := \begin{bmatrix} \frac{y_1 v_1}{1 + v_1} \\ \vdots \\ \frac{y_N v_N}{1 + v_N} \end{bmatrix}.$$

那么，向量 $\nabla L \in \mathbb{R}^{p+1}$（其第 $j$ 个元素是 $\frac{\partial L}{\partial \beta_j}$，$j = 0, 1, \ldots, p$）可以表示为 $\nabla L = -\frac{1}{N} X^T u$。事实上，我们观察到 $\frac{\partial L}{\partial \beta_j} = -\frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \frac{v_i}{1 + v_i}$（$j = 0, 1, \ldots, p$）。如果我们令

$$W = \begin{bmatrix} \frac{v_1}{(1 + v_1)^2} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \frac{v_N}{(1 + v_N)^2} \end{bmatrix} \quad \text{对称矩阵}$$

那么矩阵 $\nabla^2 L$（其 $(j, k)$ 元素是 $\frac{\partial^2 L}{\partial \beta_j \partial \beta_k}$，$j, k = 0, 1, \ldots, p$）可以表示为 $\nabla^2 L = \frac{1}{N} X^T W X$。事实上，我们有

$$\frac{\partial^2 L}{\partial \beta_j \partial \beta_k} = -\frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \frac{\partial v_i}{\partial \beta_k} \frac{1}{1 + v_i} = -\frac{1}{N} \sum_{i=1}^N x_{i,j} y_i (-y_i x_{i,k}) \frac{v_i}{(1 + v_i)^2}$$
$$= \frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,k} \frac{v_i}{(1 + v_i)^2} \quad (j, k = 0, 1, \ldots, p),$$

其中 $y_i^2 = 1$。

接下来，为了获得最大化似然函数的逻辑回归系数，我们给出 $(\beta_0, \beta)$ 的初始值，并反复应用牛顿法的更新步骤
$$\begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \leftarrow \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - \{\nabla^2 L(\beta_0, \beta)\}^{-1} \nabla L(\beta_0, \beta) \tag{2.6}$$

以获得解 $\nabla L(\beta_0, \beta) = 0$。

如果我们令 $z = X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + W^{-1} u$，那么我们有

$$\begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - \{\nabla^2 L(\beta_0, \beta)\}^{-1} \nabla L(\beta_0, \beta) = \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + (X^T WX)^{-1} X^T u$$
$$= (X^T WX)^{-1} X^T W (X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + W^{-1} u) = (X^T WX)^{-1} X^T W z, \quad (2.7)$$

这意味着我们只需要反复执行以下步骤：

1.  从 $\beta_0, \beta$ 获得 $W, z$，以及
2.  从 $W, z$ 获得 $\beta_0, \beta$。

**例 12** 我们按照上述过程执行最大似然解。

```r
### 数据生成
N = 1000; p = 2; X = matrix(rnorm(N * p), ncol = p); X = cbind(rep(1, N), X)
beta = rnorm(p + 1); y = array(N); s = as.vector(X %*% beta); prob = 1 / (1 + exp(s))
for (i in 1:N) {if (runif(1) > prob[i]) y[i] = 1 else y[i] = -1}
beta
```

```
[1] -0.5859092  0.1610445  0.4134176
```

```r
### 计算最大似然解
beta = Inf; gamma = rnorm(p + 1)
while (sum((beta - gamma) ^ 2) > 0.001) {
  beta = gamma
  s = as.vector(X %*% beta)
  v = exp(-s * y)
  u = y * v / (1 + v)
  w = v / (1 + v) ^ 2
  z = s + u / w
  W = diag(w)
  gamma = as.vector(solve(t(X) %*% W %*% X) %*% t(X) %*% W %*% z) ##
  print(gamma)
}
beta  ## 我们希望估计的真实值
```

```
[1] -0.68982062  0.06228453  0.37459366
```

通过重复牛顿法的循环，临时估计值逐渐接近真实值。

```
[1] -0.8248500 -0.3305656 -0.6027963
[1] -0.4401921  0.2054357  0.6739074
[1] -0.68982062  0.06228453  0.37459366
[1] -0.68894021  0.07094424  0.40108031
```

虽然最大似然法可以估计 $\beta_0, \beta$ 的值，但当 $p$ 相对于 $N$ 较大时，估计值 $\hat{\beta}_0, \hat{\beta}$ 的绝对值可能会趋于无穷大。更糟糕的是，$p$ 的值越大，该过程发散的可能性就越大。例如，假设 $X$ 的秩为 $N$ 且 $N < p$。那么，对于任意 $\alpha_1, \dots, \alpha_N > 0$，存在 $(\beta_0, \beta) \in \mathbb{R}^{p+1}$ 使得 $y_i(\beta_0 + x_i\beta) = \alpha_i > 0$（$i = 1, \dots, N$）。如果我们把 $\beta_0, \beta$ 乘以二，似然函数会严格增加。一般来说，$p$ 的值越大，这种现象就越常发生。

本节考虑应用 Lasso 来获得一个合理的解，尽管它并不最大化似然函数。主要思想是当 $p$ 较大时，将几乎为零的系数视为零，以选择相关变量。为此，我们在 (2.5) 中添加一个正则化项：

$$L := \frac{1}{N} \sum_{i=1}^N \log(1 + \exp\{-y_i(\beta_0 + x_i\beta)\}) + \lambda\|\beta\|_1 \quad (2.8)$$

并扩展牛顿法如下。我们注意到 (2.7) 是使下式最小化的 $\beta$

$$\frac{1}{2N}(z - X\beta)^T W(z - X\beta) . \quad (2.9)$$

事实上，我们观察到

$$\nabla \left\{ \frac{1}{2} \left( z - X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \right)^T W \left( z - X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \right) \right\} = X^T W X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - X^T W z .$$

在对第 2.1 节引入的 $X$，$y$ 进行中心化后，我们最小化

$$\frac{1}{2N}(z - X\beta)^T W(z - X\beta) + \lambda\|\beta\|_1 , \quad (2.10)$$

其中第 2.1 节中的 $M$ 是一个对角矩阵，其对角元素为 $\sqrt{w_i}$，$i = 1, \dots, N$。换句话说，我们只需要反复执行以下步骤：

1.  从 $\beta_0$, $\beta$ 获得 $W$, $z$，以及
2.  从 $W$, $z$ 获得使 (2.10) 最小化的 $\beta_0$, $\beta$

（代理牛顿法）。使用第 2.1 节中的函数 `w.linear.lasso`，我们只需要在例 12 的程序中更新 ## 部分，如下所示，其中我们假设 $X$ 的最左列由 $N$ 个 1 组成，并且 $X$ 包含 $p + 1$ 列。

```r
logistic.lasso = function(X, y, lambda) {
  p = ncol(X)
  beta = Inf; gamma = rnorm(p)
  while (sum((beta - gamma) ^ 2) > 0.01) {
    beta = gamma
    s = as.vector(X %*% beta)
    v = as.vector(exp(-s * y))
```

## 2.2 二值逻辑回归

|   | z |   |   |
|---|---|---|---|
| y |   | -1 | 1 |
|   | -1 | 70 | 3 |
|   | 1 | 7 | 20 |

请注意，$y$ 和 $z$ 分别是正确答案和预测值。在此示例中，我们以 90% 的精度预测正确答案。

另一方面，用于线性回归的函数 `glmnet` 也可用于逻辑回归 [11]。

**示例 15** 以下程序分析了数据集 `breastcancer`，该数据集包含 250 个样本（58 个病例和 192 个对照表达数据点），涉及 1,001 个变量：1,000 个基因（$X$：协变量）和一个乳腺癌病例/对照（$Y$：响应）。

```r
1 library(glmnet)
2 df = read.csv("breastcancer.csv")
3 ## 将 breastcancer.csv 放在当前目录下
4 x = as.matrix(df[, 1:1000])
5 y = as.vector(df[, 1001])
6 cv = cv.glmnet(x, y, family = "binomial")
7 cv2 = cv.glmnet(x, y, family = "binomial", type.measure = "class")
8 par(mfrow = c(1, 2))
9 plot(cv)
10 plot(cv2)
11 par(mfrow = c(1, 1))
```

我们评估每个 $\lambda$ 的 CV 值并连接绘图（图 2.2）。选项 `cv.glmnet`（默认）基于二元偏差评估 CV

$$-2 \sum_{i:y_i=1} \log(1 + \exp\{-(\hat{\beta}_0 + x_i\hat{\beta})\}) - 2 \sum_{i:y_i=-1} \log(1 + \exp\{\hat{\beta}_0 + x_i\hat{\beta}\})$$

[11]，其中 $\hat{\beta}$ 是来自训练数据的估计，$(x_1, y_1), \dots, (x_m, y_m)$ 是测试数据，我们通过多次交换训练和测试数据来评估 CV。如果指定选项 `type.measure = "class"`，则基于错误概率评估 CV。

使用 `glmnet`，我们获得具有非零系数的相关基因集，对应于给出最佳性能的 $\lambda$。看来合适的 $\log \lambda$ 在 $-4$ 和 $-3$ 之间。设置 $\lambda = 0.03$，我们执行以下过程，其中我们使用 `beta = drop(glm$beta)` 而不是矩阵表达式 `beta = glm$beta`，因为前者更容易实现 `beta[beta != 0]`。

```r
1 glm = glmnet(x, y, lambda = 0.03, family = "binomial")
2 beta = drop(glm$beta); beta[beta != 0]
```

![](img/e27da7dcc93efb526ee3284205ed4153_54_0.png)

## 2.3 多值逻辑回归

当协变量取 $K \geq 2$ 个值而不是两个时，与逻辑曲线相关的概率被推广为

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x\beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x\beta^{(l)}}} \quad (k = 1, \dots, K) . \tag{2.11}$$

到目前为止，我们将 $\beta \in \mathbb{R}^p$ 视为列向量。在本节中，我们将 $\beta \in \mathbb{R}^{p \times K}$ 视为矩阵，$\beta_j = [\beta_{j,1}, \dots, \beta_{j,K}] \in \mathbb{R}^K$ 视为行向量，$\beta^{(k)} = [\beta_{1,k}, \dots, \beta_{p,k}] \in \mathbb{R}^p$ 视为列向量。给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{1, \dots, K\}$，我们可以评估负对数似然

$$L := -\frac{1}{N} \sum_{i=1}^N \sum_{h=1}^K I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i\beta^{(h)}\}}{\sum_{l=1}^K \exp\{\beta_{0,l} + x_i\beta^{(l)}\}} .$$

类似于二元逻辑回归，我们计算 $\nabla L$ 和 $\nabla^2 L$。

**命题 1** *$L$ 的微分由列向量给出*

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^N x_{i,j} \{I(y_i = k) - \pi_{k,i}\} ,$$

其中

$$\pi_{k,i} := \frac{\exp(\beta_{0,k} + x_i \beta^{(k)})}{\sum_{l=1}^K \exp(\beta_{0,l} + x_i \beta^{(l)})}.$$

证明见附录。

**命题 2** *$L$ 的二阶微分由矩阵给出*

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'},$$

其中 $w_{i,k,k'}$ 定义为

$$w_{i,k,k'} := \begin{cases} \pi_{i,k}(1 - \pi_{i,k}), & k' = k \\ -\pi_{i,k}\pi_{i,k'}, & k' \neq k \end{cases} . \tag{2.12}$$

证明见附录。

**命题 3** *（Gershgorin）设 $A = (a_{i,j}) \in \mathbb{R}^{n \times n}$ 是一个对称矩阵。如果对于所有 $i = 1, \dots, n$，$a_{i,i} \geq \sum_{j \neq i} |a_{i,j}|$，则 $A$ 是非负定的。*

证明见附录。

**命题 4** *$L$ 是凸的。*

**证明** $W_i = (w_{i,k,k'}) \in \mathbb{R}^{K \times K}$ 是非负定的。事实上，由命题 2，我们有

$$w_{i,k,k} = \pi_{i,k}(1 - \pi_{i,k}) = \pi_{i,k} \sum_{k' \neq k} \pi_{i,k'} = \sum_{k' \neq k} |w_{i,k,k'}|$$

对于所有 $k = 1, \dots, K$，并且满足命题 3 的条件。因此，对于任意 $\gamma = (\gamma_{j,k}) \in \mathbb{R}^{p \times K}$，我们有

$$\sum_{j=1}^p \sum_{k=1}^K \sum_{j'=1}^p \sum_{k'=1}^K \gamma_{j,k} \frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} \gamma_{j',k'}$$
$$= \sum_{j=1}^p \sum_{k=1}^K \sum_{j'=1}^p \sum_{k'=1}^K \gamma_{j,k} \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j} w_{i,k,k'} x_{i,j'} \right\} \gamma_{j',k'}$$
$$= \frac{1}{N} \sum_{i=1}^N \sum_{k=1}^K \sum_{k'=1}^K (\sum_{j=1}^p x_{i,j} \gamma_{j,k}) w_{i,k,k'} (\sum_{j'=1}^p x_{i,j'} \gamma_{j',k'}) \geq 0 ,$$

并且 $L$ 是凸的。$\square$

根据与上一节类似的讨论，我们得到最小化以下目标的过程

$$L := -\frac{1}{N} \sum_{i=1}^{N} \sum_{h=1}^{K} I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i \beta^{(h)}\}}{\sum_{l=1}^{K} \exp\{\beta_{0,l} + x_i \beta^{(l)}\}} + \lambda \sum_{k=1}^{K} \sum_{j=1}^{p} \|\beta_{j,k}\|_1$$

(2.8) 中的第二项被推广为

$$\lambda \sum_{k=1}^{K} \|\beta_k\|_1 = \lambda \sum_{k=1}^{K} \sum_{j=1}^{p} |\beta_{j,k}|.$$

由于计算相当复杂，我们经常近似泰勒展开，使得 $\nabla^2 L$ 的非对角元素对于 $k' \neq k$ 为零。因为目标函数是凸的，所以收敛不会有问题。

我们注意到，即使我们从分子和分母的所有指数中减去 $\gamma_0 + x\gamma$（对于任意 $\gamma_0 \in \mathbb{R}, \gamma \in \mathbb{R}^p$），(2.11) 的值也不会改变。因此，即使我们用 $\beta_{0,k} - \gamma_0 + x(\beta^{(k)} - \gamma)$ 替换 $\beta_{0,k} + x\beta^{(k)}$，(2.13) 的第一项也不会改变。然而，第二项会改变。使 $\gamma = (\gamma_1, \dots, \gamma_p), \sum_{k=1}^{K} |\beta_{j,k} - \gamma_j|$ 最小化的 $\gamma_j$ 是 $\beta_{j,1}, \dots, \beta_{j,K}$ 的中位数。

**命题 5** *对于有限长度的有序序列 $a_1 \le \cdots \le a_n$，当 $n = 2m + 1$ 和 $n = 2m$ 时，$x = a_{m+1}$ 和 $x = (a_m + a_{m+1})/2$ 分别最小化 $f(x) = \sum_{i=1}^{n} |x - a_i|$。因此，$a_1, \dots, a_n$ 的中位数最小化函数 $f$。*

证明见附录。

通过最小化 (2.13)，满足条件（选择中位数）。

基于上述讨论，我们执行以下过程，其中 `logistic.lasso` 中的变量 $v$ 在 $k = 1, \dots, K$ 上取值。

```r
multi.lasso = function(X, y, lambda) {
  X = as.matrix(X)
  p = ncol(X)
  n = nrow(X)
  K = length(table(y))
  beta = matrix(1, nrow = K, ncol = p)
  gamma = matrix(0, nrow = K, ncol = p)
  while (norm(beta - gamma, "F") > 0.1) {
    gamma = beta
    for (k in 1:K) {
      r = 0
      for (h in 1:K) {if (k != h) r = r + exp(as.vector(X %*% beta[h, ]))}
      v = exp(as.vector(X %*% beta[k, ])) / r
      u = as.numeric(y == k) - v / (1 + v)
      w = v / (1 + v) ^ 2
      z = as.vector(X %*% beta[k, ]) + u / w
      beta[k, ] = w.linear.lasso(X[, 2:p], z, diag(w), lambda = lambda)
    }
    print(beta[k, ])
  }
  for (j in 1:p) {
    med = median(beta[, j])
```

for (h in 1:K) beta[h, j] = beta[h, j] - med
}
}
return(beta)
}
```

然而，$\beta_{0,k}$ 的值并非唯一。在 `glmnet` 包中，为了保持唯一性，$\beta_{0,k}, k = 1, \dots, K$ 的值被确定为满足 $\sum_{k=1}^K \beta_{0,k} = 0$ [11]。当我们得到 $\beta_{0,1}, \dots, \beta_{0,K}$ 后，我们从中减去它们的算术平均值。

**示例 16** *(Fisher's Iris)* 使用 `multi.lasso` 函数，我们将多值逻辑回归应用于 Fisher's Iris 数据集，以获得最大似然估计 $\hat{\beta} \in \mathbb{R}^{p \times K}$ 和预测值 $X\hat{\beta}$。我们发现所有 $\hat{\beta}_{2,k}$ 均为零，这是因为对于每个 $j$，$\beta_{j,k}$ 仅对一个 $k$ 为零，使得 $\beta_{j,k}$ 成为中位数。因此，对于前 50 行、接下来的 50 行和最后的 50 行，“1”、“2”和“3”分别具有最大的 $X\hat{\beta}$ 值。

```
df = iris
x = matrix(0, 150, 4); for (j in 1:4) x[, j] = df[[j]]
X = cbind(1, x)
y = c(rep(1, 50), rep(2, 50), rep(3, 50))
beta = multi.lasso(x, y, 0.01)
x %*% t(beta)
```

**示例 17** *(Fisher's Iris)* 对于示例 16，我们使用 R 包 `glmnet` [11] 通过两种 CV 程序获得了最优 $\lambda$，如图 2.3 所示。

```
library(glmnet)
df = iris
x = as.matrix(df[, 1:4]); y = as.vector(df[, 5])
n = length(y); u = array(dim = n)
for (i in 1:n) if (y[i] == "setosa") u[i] = 1 else
  if (y[i] == "versicolor") u[i] = 2 else u[i] = 3
u = as.numeric(u)
cv = cv.glmnet(x, u, family = "multinomial")
cv2 = cv.glmnet(x, u, family = "multinomial", type.measure = "class")
par(mfrow = c(1, 2)); plot(cv); plot(cv2); par(mfrow = c(1, 1))
lambda = cv$lambda.min; result = glmnet(x, y, lambda = lambda, family
  = "multinomial")
beta = result$beta; beta.0 = result$a0
v = rep(0, n)
for (i in 1:n) {
  max.value = -Inf
  for (j in 1:3) {
    value = beta.0[j] + sum(beta[[j]] * x[i, ])
    if (value > max.value) {v[i] = j; max.value = value}
  }
}
table(u, v)
```

## 2 广义线性回归

![](img/e27da7dcc93efb526ee3284205ed4153_58_0.png)

|   |   | z |   |
|---|---|---|---|
|   | y | -1 | 1 |
|   | -1 | 70 | 3 |
|   | 1 | 7 | 20 |

## 2.4 泊松回归

假设存在 $\mu > 0$，使得一个取值于非负整数的随机变量 $Y$ 的分布为

$$P(Y = k) = \frac{\mu^k}{k!} e^{-\mu} \quad (k = 0, 1, 2, \dots) \quad (2.14)$$

（泊松分布）。可以验证 $\mu$ 与 $Y$ 的均值一致。此后，我们假设 $\mu$ 依赖于 $x \in \mathbb{R}^p$，并且可以表示为

$$\mu(x) = E[Y \mid X = x] = e^{\beta_0 + x\beta} \quad (x \in \mathbb{R}^p).$$

给定观测值 $(x_1, y_1), \ldots, (x_N, y_N)$，似然函数为

$$\prod_{i=1}^N \frac{\mu_i^{y_i}}{y_i!} e^{-\mu_i} \qquad (2.15)$$

其中 $\mu_i := \mu(x_i) = e^{\beta_0 + x_i\beta}$。我们考虑在估计参数 $\beta_0, \beta$ 时应用 Lasso：最小化负对数似然

$$L(\beta_0, \beta) := -\frac{1}{N} \sum_{i=1}^N \{y_i(\beta_0 + x_i\beta) - e^{\beta_0 + x_i\beta}\}$$

加上正则化项：

$$L(\beta_0, \beta) + \lambda \|\beta\|_1. \qquad (2.16)$$

类似于逻辑回归，如果我们令 $\nabla L = -\frac{1}{N} X^T u$ 和 $\nabla^2 L = X^T W X$，我们有

$$u = \begin{bmatrix} y_1 - e^{\beta_0 + x_1\beta} \\ \vdots \\ y_N - e^{\beta_0 + x_N\beta} \end{bmatrix}$$

以及

$$W = \begin{bmatrix} e^{\beta_0 + x_1\beta} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & e^{\beta_0 + x_N\beta} \end{bmatrix}.$$

例如，我们可以如下构建该过程：

```r
poisson.lasso = function(X, y, lambda) {
  beta = rnorm(p + 1); gamma = rnorm(p + 1)
  while (sum((beta - gamma) ^ 2) > 0.0001) {
    beta = gamma
    s = as.vector(X %*% beta)
    w = exp(s)
    u = y - w
    z = s + u / w
    W = diag(w)
    gamma = W.linear.lasso(X[, 2:(p + 1)], z, W, lambda)
    print(gamma)
  }
  return(gamma)
}
```

**示例 18** 我们使用人工数据检验了稀疏泊松回归。

```
n = 100; p = 3
beta = rnorm(p + 1)
X = matrix(rnorm(n * p), ncol = p); X = cbind(1, X)
s = as.vector(X %*% beta)
y = rpois(n, lambda = exp(s))
beta
poisson.lasso(X, y, 0.2)
```

本书中构建的函数 `poisson.lasso` 执行需要较长时间。对于商业用途，我们可能希望使用函数 `glmnet(X, y, family = "poisson")` [11]。

**示例 19** 对于 R 包 `MASS` 中关于出生率的数据集 `birthwt`，我们执行了泊松回归。变量的含义列于表 2.1。由于第一个变量（出生体重是否超过 2.5 公斤）与最后一个变量（出生体重）重叠，我们将其删除。我们将第一季度的医生访问次数作为响应变量，并基于其他八个协变量执行回归（样本数：$N = 189$），其中我们选择基于 CV 的最优值作为 $\lambda$ 值。结果发现，母亲年龄（age）、母亲体重（lwt）和母亲高血压（ht）是主要因素。

**表 2.1** `birthwt` 数据集中变量的含义

| 列 | 变量名 | 含义 |
| :--- | :--- | :--- |
| 1 | low | 出生体重低于 2.5 公斤的指标（0 = 较高，1 = 较低） |
| 2 | age | 母亲年龄（岁） |
| 3 | lwt | 母亲末次月经时的体重（磅） |
| 4 | race | 母亲种族（1 = 白人，2 = 黑人，3 = 其他） |
| 5 | smoke | 妊娠期间吸烟状况（0 = 否，1 = 是） |
| 6 | ptl | 既往早产次数 |
| 7 | ht | 高血压病史（0 = 否，1 = 是） |
| 8 | ui | 子宫易激惹性（0 = 否，1 = 是） |
| 9 | ftv | 第一季度的医生访问次数 |
| 10 | bwt | 出生体重（克） |

```r
library(glmnet)
library(MASS)
data(birthwt)
df = birthwt[, -1]
dy = df[, 8]
dx = data.matrix(df[, -8])
cvfit = cv.glmnet(x = dx, y = dy, family = "poisson", standardize = TRUE)
coef(cvfit, s = "lambda.min")
```

```
9 x 1 sparse Matrix of class "dgCMatrix"
1
(Intercept) -1.180159594
age          0.030900888
lwt          0.001653569
race         .
smoke        .
ptl          .
ht          -0.007016192
ui           .
bwt          .
```

## 2.5 生存分析

在本节中，我们考虑生存分析。问题设置与我们迄今为止考虑的类似：从 $N$ 个响应和 $p$ 个协变量值的元组中，寻找协变量与响应之间的关系。对于生存分析，我们不仅假设响应 $Y$（生存时间）取正值 $y$，还允许响应采取 $Y \geq y$ 的形式。如果个体死亡，则获得确切的生存时间。然而，如果调查在死亡时间之前终止（个体转院等），我们认为生存时间已超过该时间。为了区分这两种情况，对于后者，我们添加符号 +。我们考虑后者情况的原因是为了利用样本：即使调查在死亡时间之前终止，部分数据仍可用于估计生存分析。

我们基于历史数据估计协变量系数，并预测未来个体的生存时间。如果我们将 Lasso 应用于该问题，我们可以确定哪些协变量解释了生存情况。

**示例 20** 从 `kidney` 数据集中，我们希望估计肾脏生存时间。协变量的含义列于表 2.2。符号 `status` = 0 表示调查在死亡前终止，意味着响应值大于时间值。另一方面，status = 1 表示死亡，意味着协变量取值与时间值相同。最右边的四个是协变量。

**表 2.2** `kidney` 数据集中变量的含义

| 列 | 变量 | 含义 |
|---|---|---|
| 1 | Id | 患者 ID |
| 2 | Time | 时间 |
| 3 | Status | 0：调查终止，1：死亡 |
| 4 | Age | 年龄 |
| 5 | Sex | 性别（男性：1，女性：2） |
| 6 | Disease | 0：GN，1：AN，2：PKD，3：其他 |
| 7 | Frail | 虚弱程度估计 |

```r
library(survival)
data(kidney)
kidney
```

```
  id time status age sex disease frail
1  1    8      1  28   1   Other   2.3
2  1   16      1  28   1   Other   2.3
3  2   23      1  48   2      GN   1.9
4  2   13      0  48   2      GN   1.9
...
```

```r
y = kidney$time
delta = kidney$status
Surv(y, delta)
```

```
[1]  8  16  23 13+  22  28 447 318  30  12  24 245   7
[14]  9 511  30  53 196  15 154   7 333 141  8+  96  38
[27] 149+ 70+ 536 25+  17  4+ 185 177 292 114 22+ 159+  15
[40] 108+ 152 562 402 24+  13  66  39 46+  12  40 113+ 201
[53] 132 156  34  30   2  25 130  26  27  58  5+  43 152
[66]  30 190  5+ 119   8 54+  16+  6+  78  63  8+
```

如最后一组数据所示，由于调查终止，如果生存时间较长，则符号 + 跟随时间值。

现在，我们考虑生存分析的理论框架（Cox 模型）。通过 $P(t < Y < t + \delta \mid Y \ge t)$，我们表示在给定个体在时间 $t$ 存活（$Y \ge t$）的事件下，其从时间 $t$ 存活到 $t + \delta$（$t < Y < t + \delta$）的概率。通过 $S(t)$，我们表示生存时间 $T$ 至少为 $t$（个体在时间 $t$ 存活）的概率（生存函数）。在生存分析中，我们定义函数

## 2.5 生存分析

图 2.4 每种肾脏疾病的 Kaplan-Meier 曲线

![](img/e27da7dcc93efb526ee3284205ed4153_63_0.png)

$$h(t) := \lim_{\delta \to 0} \frac{P(t < Y < t + \delta \mid Y \ge t)}{\delta}$$

或者，等价地，由下式给出：

$$h(t) = -\frac{S'(t)}{S(t)}$$

（风险函数）。我们将函数 $h$ 表示为不依赖于协变量 $x \in \mathbb{R}^p$（行向量）的 $h_0(t)$ 与 $\exp(x\beta)$ 的乘积：

$$h(t) = h_0(t) \exp(x\beta) \text{ ,}$$

其中 $\beta \in \mathbb{R}^p$ 的值是未知的，需要进行估计。特别地，我们认为截距 $\beta_0$ 包含在 $h_0(t)$ 中，并假设 $\beta_0 = 0$。

给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}_{\ge 0}$，我们估计使 $h(t)$ 的似然最大化的 $\beta \in \mathbb{R}^p$，其中函数 $h_0(t)$ 未被使用，因为它不依赖于 $\beta$。如果 $p$ 很大，即在稀疏情况下，类似于广义线性回归，我们可以应用 L1 正则化。

生存分析的主要问题是识别决定生存时间的协变量。

**示例 21** 从 R 包 `survival` 中的 `kidney` 数据集，我们在图 2.4 中描绘了疾病 AN、GN 和 PKD 随时间推移的生存率。该图是阶梯状的，因为我们从数据中进行了估计。我们稍后将展示如何获得此图。

```r
fit = survfit(Surv(time, status) ~ disease, data = kidney)
plot(fit, xlab = "time", ylab = "survival rate", col = c("red", "green", "blue", "black"))
legend(300, 0.8, legend = c("Other", "GN", "AN", "PKD"),
       lty = 1, col = c("red", "green", "blue", "black"))
```

请注意，示例 21 中的变量 `time` 取的是死亡前和调查终止前的生存时间。如果我们移除调查终止前的时间，那么用于估计的样本数量就会减少。然而，如果我们遵循下面的估计过程，我们就可以利用调查终止前的数据。

如果没有调查终止，那么我们从 $N$ 个死亡时间 $t_1 \le t_2 \le \cdots \le t_{N-1} \le t_N$ 估计 $S(t)$

$$\hat{S}(t) := \frac{1}{N} \sum_{i=1}^{N} \delta(t_i > t) \quad (2.17)$$

其中 $\delta(t_i > t)$ 在 $t_i > t$ 时为 1，否则为 0。如果 $t_1 < \cdots < t_N$，该函数是阶梯状的，并在每个 $t = t_i$ 处下降 $1/N$。

接下来，我们考虑可能发生调查终止的一般情况。令 $d_i \ge 1$（$i = 1, \ldots, k$）为时间区间 $[t_i, t_{i+1})$ 内的死亡人数，并假设 $t_1 < \cdots < t_k$。那么，总死亡人数为 $D := \sum_{i=1}^{k} d_i \le N$，如果我们假设总样本数为 $N$，则会发生 $N - D$ 次调查终止。如果用 $m_j$ 表示区间 $[t_j, t_{j+1})$ 内的调查终止次数，那么在时间 $t_j$ 之前立即存活的个体数 $n_j$ 可以表示为

$$n_j := \sum_{i=j}^{k} (d_i + m_i)$$

我们将 Kaplan-Meier 估计定义为

$$\hat{S}(t) = \begin{cases} 1, & t < t_1 \\ \prod_{i=1}^{l} \frac{n_i - d_i}{n_i}, & t \ge t_1 \end{cases} \quad (2.18)$$

对于 $t_l \le t < t_{l+1}$，$l = 1, \ldots, k$。由于 $n_k = d_k + m_k$，如果 $m_k = 0$，那么对于 $t > t_k$，$\hat{S}(t) = 0$。否则，如果 $m_k > 0$，那么对于 $t > t_k$，$\hat{S}(t) > 0$。

如果没有调查终止，那么由 $n_j = \sum_{i=j}^{k} d_i$ 可得 $n_j - d_j = n_{j+1}$，这意味着 (2.18) 变为

$$\hat{S}(t) = \frac{n_2}{n_1} \times \frac{n_3}{n_2} \times \cdots \times \frac{n_{l+1}}{n_l} = \frac{n_{l+1}}{n_1} = \frac{n_{l+1}}{N}$$

并与 (2.17) 一致。

Cox (1972) 提出最大化偏似然

$$\prod_{i:\delta_i=1} \frac{e^{x_i\beta}}{\sum_{j\in R_i} e^{x_j\beta}} \quad (2.19)$$

以估计参数 $\beta$，其中 $x_i \in \mathbb{R}^p$ 和 $y_i$ 分别是协变量和时间，并且对于 $i = 1, \dots, N$，$\delta_i = 1$ 和 $\delta_i = 0$ 分别表示死亡和调查终止。

我们将风险集 $R_i$ 定义为满足 $y_j \ge y_i$ 的 $j$ 的集合，并将 Lasso 公式化如下 [25]：

$$-\frac{1}{N} \sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j\in R_i} e^{x_j\beta}} + \lambda\|\beta\|_1. \quad (2.20)$$

为了获得解，我们类似于逻辑回归和泊松回归来计算 $u$ 和 $W$。在下文中，我们定义

$$L := -\sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j\in R_i} e^{x_j\beta}},$$

并令 $\delta_i = 1$，$j \in R_i \Longleftrightarrow i \in C_j$。

**命题 6** *$L$ 的一阶和二阶微分为*

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j\in C_i} \frac{e^{x_i\beta}}{\sum_{h\in R_j} e^{x_h\beta}} \right\}$$

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j\in C_i} \frac{e^{x_i\beta}}{(\sum_{r\in R_j} e^{x_r\beta})^2} \{I(i=h) \sum_{s\in R_j} e^{x_s\beta} - I(h \in R_j) e^{x_h\beta}\}.$$

*特别地，$L$ 是凸的。*

证明见附录。

因此，$u = (u_i) \in \mathbb{R}^N$ 和 $W = (w_{i,h}) \in \mathbb{R}^{N \times N}$ 满足 $\frac{\partial L}{\partial \beta_k} = -X^T u$ 和 $\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = X^T W X$，由下式给出：

$$u_i := \delta_i - \sum_{j\in C_i} \frac{e^{x_i\beta}}{\sum_{h\in R_j} e^{x_h\beta}}$$

$$w_{i,h} := \sum_{j\in C_i} \frac{e^{x_i\beta}}{(\sum_{r\in R_j} e^{x_r\beta})^2} \{I(i=h) \sum_{s\in R_j} e^{x_s\beta} - I(h \in R_j) e^{x_h\beta}\},$$

其中 $x_1, \dots, x_N \in \mathbb{R}^p$ 是 $X \in \mathbb{R}^{N \times p}$ 的行。特别地，$j \in C_i$ 意味着当 $i = h$ 时 $h \in R_j$，如果我们令

$$\pi_{i,j} := \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}}$$

那么 $W$ 的对角元素为

$$w_i := \sum_{j \in C_i} \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \left( 1 - \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right) = \sum_{j \in C_i} \pi_{i,j} (1 - \pi_{i,j})$$

此外，我们可以写成 $u_i = \delta_i - \sum_{j \in C_i} \pi_{i,j}$。

基于上述讨论，我们在下面构建函数 `cox.lasso`。为避免复杂的计算，我们将 $W$ 的非对角元素近似为零。由于目标函数是凸的，收敛性不会有问题。

```r
cox.lasso = function(X, y, delta, lambda = lambda) {
  delta[1] = 1
  n = length(y)
  w = array(dim = n); u = array(dim = n)
  pi = array(dim = c(n, n))
  beta = rnorm(p); gamma = rep(0, p)
  while (sum((beta - gamma) ^ 2) > 10 ^ (-4)) {
    beta = gamma
    s = as.vector(X %*% beta)
    v = exp(s)
    for (i in 1:n) {(for (j in 1:n) pi[i, j] = v[i] / sum(v[j:n]))}
    for (i in 1:n) {
      u[i] = delta[i]
      w[i] = 0
      for (j in 1:i) if (delta[j] == 1) {
        u[i] = u[i] - pi[i, j]
        w[i] = w[i] + pi[i, j] * (1 - pi[i, j])
      }
    }
    z = s + u / w; W = diag(w)
    print(gamma)
    gamma = W.linear.lasso(X, z, W, lambda = lambda)[-1]
  }
  return(gamma)
}
```

**示例 22** 我们将数据集 `kidney` 应用于函数 `cox.lasso`。该过程对于所有 $\lambda$ 值都收敛，并且估计值与通过 `glmnet[11]` 计算的结果一致。

```r
df = kidney
index = order(df$time)
df = df[index, ]
n = nrow(df); p = 4
y = as.numeric(df[[2]])
delta = as.numeric(df[[3]])
x = as.numeric(df[[4]])
for (j in 5:7) x = cbind(x, as.numeric(df[[j]]))
z = Surv(y, delta)
cox.lasso(X, y, delta, 0)
```

```
[1] 0 0 0 0
[1]  0.0101287 -1.7747758 -0.3887608  1.3532378
[1]  0.01462571 -1.69299527 -0.41598742  1.38980788
[1]  0.01591941 -1.66769665 -0.42331475  1.40330234
[1]  0.01628935 -1.66060178 -0.42528537  1.40862969
```

```r
cox.lasso(X, y, delta, 0.1)
```

```
[1] 0 0 0 0
[1]  0.00000000 -1.04944510 -0.08990115  1.00822550
[1]  0.00000000 -0.98175893 -0.06107446  0.97534148
[1]  0.00000000 -0.96078476 -0.05449001  0.96180929
[1]  0.00000000 -0.95475614 -0.05306296  0.95673222
```

```r
cox.lasso(X, y, delta, 0.2)
```

```
[1] 0 0 0 0
[1]  0.0000000 -0.5366227  0.0000000  0.7234343
[1]  0.0000000 -0.5142360  0.0000000  0.6890634
[1]  0.0000000 -0.5099687  0.0000000  0.6800883
```

```r
glmnet(X, z, family = "cox", lambda = 0.1)$beta
```

```
4 x 1 sparse Matrix of class "dgCMatrix"
          s0
X  .
  -0.87359015
  -0.05659599
   0.92923820
```

**示例 23** 我们下载了淋巴瘤患者的生存时间数据，即 1846-2568-2-SP.rda (Alizadeh, 2000) [1] https://www.jstatsoft.org/rt/suppFileMetadata/v039i05/0/722，并执行了以下过程：

```r
library(survival)
load("LymphomaData.rda"); attach("LymphomaData.rda")
names(patient.data); x = t(patient.data$x)
y = patient.data$time; delta = patient.data$status; Surv(y, delta)
```

图 2.5 为了检验这28个非零系数的基因对生存时间的影响程度，我们为 $z := X\hat{\beta}$ 为正或负的样本集绘制了 Kaplan-Meier 曲线，以发现它们在生存时间上的显著差异。

变量 x、y 和 delta 存储了 $p = 7,399$ 个基因的表达数据、时间以及 $N = 240$ 个样本的死亡（= 1）/调查终止（= 0）状态。我们执行以下代码以获得使交叉验证误差（CV）最小化的 $\lambda$。我们发现，在7,399个基因中，只有28个基因的系数非零，并得出结论认为其他基因不影响生存时间。

此外，对于只有28个元素非零的 $\hat{\beta}$，我们计算了 $z = X\hat{\beta}$。我们判定这些变量很可能决定了生存时间，并为 $z_i > 0$（1）和 $z_i < 0$（-1）的样本绘制了 Kaplan-Meier 曲线，以比较生存时间（图 2.5）。

```r
library(ranger); library(ggplot2); library(dplyr); library(ggfortify)
cv.fit = cv.glmnet(x, Surv(y, delta), family = "cox")
fit2 = glmnet(x, Surv(y, delta), lambda = cv.fit$lambda.min, family = "cox")
z = sign(drop(x %*% fit2$beta))
fit3 = survfit(Surv(y, delta) ~ z)
autoplot(fit3)
mean(y[z == 1])
mean(y[z == -1])
```

## 附录：命题证明

**命题 1** *$L$ 的微分由列向量给出*

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\},$$

其中

$$\pi_{k,i} := \frac{\exp(\beta_{0,k} + x_i \beta^{(k)})}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta^{(l)})}.$$

**证明** *对*

$$L := -\frac{1}{N} \sum_{i=1}^{N} \sum_{h=1}^{K} I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i \beta_h\}}{\sum_{l=1}^{K} \exp\{\beta_{0,l} + x_i \beta_l\}}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} \sum_{h=1}^{K} I(y_i = h)$$
$$\left\{ (\beta_{0,h} + x_i \beta_h) - \log \left[ \sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l) \right] \right\}$$

关于 $\beta_{j,k}$（$j = 1, \dots, p$, $k = 1, \dots, K$）求导，我们得到

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \sum_{h=1}^{K} I(y_i = h) \left\{ I(h = k) - \frac{\exp\{\beta_{0,k} + x_i \beta_k\}}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \left\{ I(y_i = k) - \frac{\exp\{\beta_{0,k} + x_i \beta_k\}}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\}.$$

**命题 2** *$L$ 的二阶微分由矩阵给出*

$$\frac{\partial^2 L}{\partial \beta_{j,k} \beta_{j',k}} = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,j'} w_{i,k,k'}$$

其中 $w_{i,k,k'}$ 定义为

$$w_{i,k,k'} := \begin{cases} \pi_{i,k}(1 - \pi_{i,k}), & k' = k \\ -\pi_{i,k}\pi_{i,k'}, & k' \neq k \end{cases} . \tag{2.12}$$

**证明** 对于 $k' = k$，关于 $\beta_{j',k}$（$j' = 1, \dots, p$）求导，我们得到

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k}} = \frac{\partial}{\partial \beta_{j',k}} \left[ -\frac{1}{N} \sum_{i=1}^N x_{i,j} \{I(y_i = k) - \pi_{k,i}\} \right] = \frac{1}{N} \sum_{i=1}^N x_{i,j} \frac{\partial \pi_{k,i}}{\partial \beta_{j',k}}$$
$$= \frac{1}{N} \sum_{i=1}^N x_{i,j} \frac{x_{i,j'} \exp(\beta_{0,k} + x_i \beta_k) \{\sum_{l=1}^K \exp(\beta_{0,l} + x_i \beta_l)\} - x_{i,j'} \{\exp(\beta_{0,k} + x_i \beta_k)\}^2}{\{\sum_{l=1}^K \exp(\beta_{0,l} + x_i \beta_l)\}^2}$$
$$= \frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k} (1 - \pi_{i,k}) .$$

对于 $k' \neq k$，关于 $\beta_{j',k'}$（$j' = 1, \dots, p$）求导，我们得到

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \frac{\partial}{\partial \beta_{j',k'}} \left[ -\frac{1}{N} \sum_{i=1}^N x_{i,j} \{I(y_i = k) - \pi_{k,i}\} \right] = \frac{1}{N} \sum_{i=1}^N x_{i,j} \frac{\partial \pi_{k,i}}{\partial \beta_{j',k'}}$$
$$= \frac{1}{N} \sum_{i=1}^N x_{i,j} \exp(\beta_{0,k} + x_i \beta_k) \left\{ -\frac{x_{i,j'} \exp(\beta_{0,k'} + x_i \beta_{k'})}{\{\sum_{l=1}^K \exp(\beta_{0,l} + x_i \beta_l)\}^2} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k} \pi_{i,k'} .$$

**命题 3**（Gershgorin）设 $A = (a_{i,j}) \in \mathbb{R}^{n \times n}$ 为对称矩阵。如果对于所有 $i = 1, \dots, n$，有 $a_{i,i} \geq \sum_{j \neq i} |a_{i,j}|$，则 $A$ 是非负定的。

**证明** 对于方阵 $A = (a_{j,k}) \in \mathbb{R}^{n \times n}$ 的任意特征值 $\lambda$，存在一个特征向量 $x = [x_1, \dots, x_n]^T$ 和 $1 \leq i \leq n$，使得 $x_i = 1$ 且 $|x_j| \leq 1$，$j \neq i$。因此，由

$$a_{i,i} + \sum_{j \neq i} a_{i,j} x_j = \sum_{j=1}^n a_{i,j} x_j = \lambda x_i = \lambda ,$$

我们有

$$|\lambda - a_{i,i}| = |\sum_{j \neq i} a_{i,j} x_j| \leq \sum_{j \neq i} |a_{i,j}|$$

以及

$$a_{i,i} - \sum_{j \neq i} |a_{i,j}| \leq \lambda \leq a_{i,i} + \sum_{j \neq i} |a_{i,j}| ,$$

至少对于一个 $1 \leq i \leq n$ 成立，这意味着如果对于 $i = 1, \dots, n$，有 $a_{i,i} \geq \sum_{j \neq i} |a_{i,j}|$，那么所有特征值都是非负的，矩阵 $A$ 是非负定的。$\square$

**命题 5** *对于有限长度的有序序列 $a_1 \le \cdots \le a_n$，当 $n = 2m + 1$ 和 $n = 2m$ 时，$x = a_{m+1}$ 和 $x = (a_m + a_{m+1})/2$ 分别使 $f(x) = \sum_{i=1}^n |x - a_i|$ 最小化。因此，$a_1, \dots, a_n$ 的中位数使函数 $f$ 最小化。*

**证明** *如果 $n = 2m + 1$ 且 $a_{i-1} < a_i = \cdots = a_{m+1} = \cdots = a_j < a_{j+1}, i \le m + 1 \le j$，那么 $f$ 在 $a_{m+1}$ 处的次导数为*

$$(j - i + 1)[-1, 1] - (i - 1) + (n - j) = [n - 2j, n - 2i + 2]$$
$$= [2m - 2j + 1, 2m - 2i + 3] \supseteq [-1, 1]$$

*并且包含零。如果 $n = 2m$ 且 $a_m \ne a_{m+1}$，那么 $f$ 在 $(a_m + a_{m+1})/2$ 处的次导数为零。最后，如果 $n = 2m$ 且 $a_{i-1} < a_i = \cdots = a_m = a_{m+1} = \cdots = a_j < a_{j+1}, i \le m, m + 1 \le j$，那么 $f$ 在 $(a_m + a_{m+1})/2$ 处的次导数为*

$$(j - i + 1)[-1, 1] - (i - 1) + (n - j) = [n - 2j, n - 2i + 2] = [2m - 2j, 2m - 2i + 2] \supseteq [-2, 2]$$

*并且包含零。因此，在任何情况下，$x$ 都使 $f(x)$ 最小化。*

**命题 6** *$L$ 的一阶和二阶微分为*

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_{i\beta}}}{\sum_{h \in R_j} e^{x_{h\beta}}} \right\}$$

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_{i\beta}}}{(\sum_{r \in R_j} e^{x_{r\beta}})^2}$$
$$\{I(i = h) \sum_{s \in R_j} e^{x_{s\beta}} - I(h \in R_j) e^{x_{h\beta}} \}.$$

*特别地，$L$ 是凸的。*

**证明** *由于对于 $S_i = \sum_{h \in R_i} e^{x_{h\beta}}$，我们有*

$$\sum_{i:\delta_i=1} \sum_{j \in R_i} \frac{x_{j,k} e^{x_{j\beta}}}{S_i} = \sum_{j=1}^N \sum_{i \in C_j} \frac{x_{j,k} e^{x_{j\beta}}}{S_i} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{e^{x_{i\beta}}}{S_j},$$

*$\nabla L = -X^T u$ 的每个元素推导如下：*

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i:\delta_i=1} \left\{ x_{i,k} - \frac{\sum_{j \in R_i} x_{j,k} e^{x_{j\beta}}}{\sum_{h \in R_i} e^{x_{h\beta}}} \right\}$$
$$= -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_{i\beta}}}{\sum_{h \in R_j} e^{x_{h\beta}}} \right\}.$$

另一方面，$\nabla^2 L = X^T W X$ 的每个元素推导如下：

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{\partial}{\partial \beta_l} \left( \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right)$$
$$= \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{1}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ x_{i,l} e^{x_i \beta} \sum_{s \in R_j} e^{x_s \beta} - e^{x_i \beta} \sum_{h \in R_j} x_{h,l} e^{x_h \beta} \}$$
$$= \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(i=h) \sum_{s \in R_j} e^{x_s \beta} - I(h \in R_j) e^{x_h \beta} \} .$$

因此，我们有
$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} w_{i,h} ,$$

其中
$$w_{i,h} = \begin{cases} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ \sum_{s \in R_j} e^{x_s \beta} - I(i \in R_j) e^{x_h \beta} \}, & h = i \\ -\sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(h \in R_j) e^{x_h \beta} \}, & h \neq i \end{cases} .$$

此外，由 $i \in R_j$，这样的 $W = (w_{i,j})$ 满足对于每个 $i = 1, \dots, N$，有 $w_{i,i} = \sum_{h \neq i} |w_{i,h}|$。根据命题 3，$W$ 是非负定的。因此，对于任意 $[z_1, \dots, z_p] \in \mathbb{R}^p$，我们有
$$\sum_{k=1}^p \sum_{l=1}^p \sum_{i=1}^N \sum_{h=1}^N z_k z_l x_{i,k} x_{h,l} w_{i,h} \geq 0 ,$$

其中 $L$ 是非负定的（其海森矩阵是非负定的）。$\square$

## 习题 21–34

21. 设 $Y$ 是一个取值于 $\{0, 1\}$ 的随机变量。我们假设存在 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$，使得对于每个 $x \in \mathbb{R}^p$，条件概率 $P(Y = 1 \mid x)$ 可以表示为
$$\log \frac{P(Y = 1 \mid x)}{P(Y = 0 \mid x)} = \beta_0 + x\beta \quad (\text{cf. } (2.2)) \tag{2.21}$$
（逻辑回归）。

## 22. 对于 $L(\beta_0, \beta) := \sum_{i=1}^N \log\{1 + \exp(-y_i(\beta_0 + x_i\beta))\}$，证明以下等式，其中 $v_i := \exp\{-y_i(\beta_0 + x_i\beta)\}$。

(a) 矩阵 $\nabla L$ 的第 $j$ 个元素为 $\frac{\partial L}{\partial \beta_j}$ ($j = 0, 1, \dots, p$)，可表示为 $\nabla L = -X^T u$，其中

$$u = \begin{bmatrix} \frac{y_1 v_1}{1 + v_1} \\ \vdots \\ \frac{y_N v_N}{1 + v_N} \end{bmatrix}.$$

(b) 矩阵 $\nabla^2 L$ 的 $(j, k)$ 个元素为 $\frac{\partial^2 L}{\partial \beta_j \partial \beta_k}$ ($j, k = 0, 1, \dots, p$)，可表示为 $\nabla^2 L = X^T W X$，其中

$$W = \begin{bmatrix} \frac{v_1}{(1 + v_1)^2} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \frac{v_N}{(1 + v_N)^2} \end{bmatrix} \text{ 为对角矩阵}.$$

此外，令 $\lambda = 0$，我们构建如下估计逻辑回归系数的流程。首先，给出 $(\beta_0, \beta)$ 的初始值，并通过牛顿法更新该值直至收敛。执行以下代码，并检查收敛性。特别地，观察当 $p$ 增大时，该流程趋于发散。

```r
### 数据生成
N = 1000; p = 2; X = matrix(rnorm(N * p), ncol = p); X = cbind(rep(1, N), X)
beta = rnorm(p + 1); y = array(N); s = as.vector(X %*% beta); prob = 1 / (1 + exp(s))
for (i in 1:N) {if (runif(1) > prob[i]) y[i] = 1 else y[i] = -1}
beta
#### 最大似然计算
beta = Inf; gamma = rnorm(p + 1)
while (sum((beta - gamma) ^ 2) > 0.001) {
    beta = gamma
    s = as.vector(X %*% beta)
    v = exp(-s * y)
    u = y * v / (1 + v)
    w = v / (1 + v) ^ 2
    z = s + u / w
    W = diag(w)
    gamma = as.vector(solve(t(X) %*% W %*% X) %*% t(X) %*% W %*% z)
    print(gamma)
}
```

## 23. 证明当 $\lambda = 0$ 时，使似然最大化的 $(\beta_0, \beta)$ 会发散。

(a) $N < p$，且 $X$ 的秩为 $N$。
*提示* 在练习 2.5 中，如果我们将 $-X^T u = 0$ 左乘 $-X$，则变为 $XX^T u = 0$。由于 $XX^T$ 可逆，除非 $u = 0$，否则 $XX^T u = 0$ 不会达到平稳解。此外，对于有限的 $(\beta_0, \beta)$，$u$ 不可能为零。

(b) 存在 $(\beta_0, \beta)$ 使得对所有 $i = 1, \dots, N$，$y_i(\beta_0 + x_i \beta) > 0$。
*提示* 如果这样的 $(\beta_0, \beta)$ 存在，那么 $(2\beta_0, 2\beta)$ 将使 $L$ 更小。

### 24. 以下流程分析 `breastcancer` 数据集，该数据集包含 256 个样本（58 个病例和 192 个对照）的 1,000 个协变量（1,000 个基因的表达数据）和一个二元响应（病例/对照）。识别影响乳腺癌的相关基因。

```r
df = read.csv("breastcancer.csv")
x = as.matrix(df[, 1:1000])
y = as.vector(df[, 1001])
cv = cv.glmnet(x, y, family = "binomial")
cv2 = cv.glmnet(x, y, family = "binomial", type.measure = "class")
par(mfrow = c(1, 2))
plot(cv)
plot(cv2)
par(mfrow = c(1, 1))
```

函数 `cv.glmnet` 分别基于二元偏差

$$\frac{1}{N} \sum_{i=1}^N -\log P(Y = y_i \mid X = x_i)$$

和错误率（如果未指定任何选项以及选项为 `type.measure = "class"` 时）来评估测试数据。
根据 CV 填入最优 $\lambda$，完成以下代码，并找到系数非零的基因。

```r
glm = glmnet(x, y, lambda = ## 空白 ##, family = "binomial")
```

*提示* 使用 `beta = drop(glm$beta)` 而不是 `beta = glm$beta`。这样，构建类似 `beta[beta != 0]` 的代码会更容易。

## 25. 如果响应变量取 $K \ge 2$ 个值而非二元值，逻辑回归可以扩展如下。

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x \beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x \beta^{(l)}}} \quad (k = 1, \dots, K). \quad (\text{参见 } (2.11)) \quad (2.25)$$

(a) 即使我们从分子和分母的指数中减去 $\gamma_0 + x \gamma$（对于任意 $\gamma_0 \in \mathbb{R}$，$\gamma \in \mathbb{R}^p$），(2.25) 仍然成立。

(b) (2.24) 的第二项可以扩展为 $\lambda \sum_{k=1}^K \|\beta_k\|_1 = \lambda \sum_{k=1}^K \sum_{j=1}^p |\beta_{j,k}|$。即使我们将 $\beta_{0,k} + x \beta^{(k)}$ 替换为 $\beta_{0,k} - \gamma_0 + x(\beta^{(k)} - \gamma)$，第一项也不会改变，但第二项会改变。可以验证，对于 $\gamma = (\gamma_1, \dots, \gamma_p)$，使 $\sum_{k=1}^K |\beta_{j,k} - \gamma_j|$ 最小化的 $\gamma_j$ 值是 $\beta_{j,1}, \dots, \beta_{j,K}$ 的中位数。我们如何从原始的 $\beta_{j,1}, \dots, \beta_{j,K}$ ($j = 1, \dots, p$) 获得最小的 Lasso 评估？

(c) 在 `glmnet` 包中，为了保持 $\beta_{0,k}$ 值的唯一性，设定 $\sum_{k=1}^K \beta_{0,k} = 0$。获得原始的 $\beta_{0,1}, \dots, \beta_{0,K}$ 后，应执行什么计算才能得到唯一的 $\beta_{0,1}, \dots, \beta_{0,K}$？

## 26. 对 $n = 150$ 和 $p = 4$ 的 Iris 数据集执行以下流程。通过 `cv.glmnet` 输出两个图形，并在 CV 意义下找到最优 $\lambda$。此外，找到关于 $\lambda$ 的 $\beta_0$ 和 $\beta$，并使用 150 个协变量执行它。

```r
library(glmnet)
df = read.table("iris.txt", sep = ",")
x = as.matrix(df[, 1:4])
y = as.vector(df[, 5])
y = as.numeric(y == "Iris-setosa")
cv = cv.glmnet(x, y, family = "binomial")
cv2 = cv.glmnet(x, y, family = "binomial", type.measure = "class")
par(mfrow = c(1, 2))
plot(cv)
plot(cv2)
par(mfrow = c(1, 1))
lambda = cv$lambda.min
result = glmnet(x, y, lambda = lambda, family = "binomial")
beta = result$beta
beta.0 = result$a0
f = function(x) return(exp(beta.0 + x %*% beta))
z = array(dim = 150)
for (i in 1:150) z[i] = drop(f(x[i, ]))
yy = (z > 1)
sum(yy == y)
```

我们评估的不是 $K = 2$ 而是 $K = 3$ 的正确率。填空并执行。

```r
library(glmnet)
df = read.table("iris.txt", sep = ",")
x = as.matrix(df[, 1:4]); y = as.vector(df[, 5]); n = length(y); u = array(dim = n)
for (i in 1:n) if (y[i] == "Iris-setosa") u[i] = 1 else
  if (y[i] == "Iris-versicolor") u[i] = 2 else u[i] = 3
u = as.numeric(u)
cv = cv.glmnet(x, u, family = "multinomial")
cv2 = cv.glmnet(x, u, family = "multinomial", type.measure = "class")
par(mfrow = c(1, 2)); plot(cv); plot(cv2); par(mfrow = c(1, 1))
lambda = cv$lambda.min; result = glmnet(x, y, lambda = lambda, family = "multinomial")
beta = result$beta; beta.0 = result$a0
v = array(dim = n)
for (i in 1:n) {
  max.value = -Inf
  for (j in 1:3) {
```

## 27. 如果响应变量 $Y$ 取 $K \geq 2$ 个值而非两个，则与逻辑斯蒂曲线相关的概率可推广如下：

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x\beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x\beta^{(l)}}} \quad (k = 1, \dots, K). \quad (\text{cf. } (2.11))$$

首先，给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{1, \dots, K\}$，我们可以计算负对数似然

$$L := -\frac{1}{N} \sum_{i=1}^N \sum_{h=1}^K I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i\beta^{(h)}\}}{\sum_{l=1}^K \exp\{\beta_{0,l} + x_i\beta^{(l)}\}}$$

。利用 $L$ 的二阶导数为

$$\frac{\partial^2 L}{\partial \beta_{j,k} \beta_{j',k'}} = \begin{cases} \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k}(1 - \pi_{i,k}), & k' = k \\ \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k} \pi_{i,k'}, & k' \neq k \end{cases},$$

这一事实，我们可以将其写为 $\sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'}$。证明对于每个 $i = 1, 2, \dots n$，矩阵 $W_i = (w_{i,k,k'}) \in \mathbb{R}^{K \times K}$ 是非负定的。

## 28. 我们假设泊松分布的参数 $\mu := E[Y] > 0$

$$P(Y = k) = \frac{\mu^k}{k!} e^{-\mu} \quad (k = 0, 1, 2, \dots) \quad (\text{cf. } (2.14))$$

可以表示为

$$\mu(x) = E[Y \mid X = x] = e^{\beta_0 + x\beta} \quad (x \in \mathbb{R}^p)$$

，其中 $x \in \mathbb{R}^p$。那么，给定观测值 $(x_1, y_1), \dots, (x_N, y_N)$，似然函数为

$$\prod_{i=1}^N \frac{\mu_i^{y_i}}{y_i!} e^{-\mu_i} \quad (\text{cf. } (2.15)) \quad (2.26)$$

其中 $\mu_i := \mu(x_i) = e^{\beta_0 + x_i\beta}$。为了得到 $\beta_0, \beta$，我们最小化

$$\frac{1}{N} L(\beta_0, \beta) + \lambda \|\beta\|_1 \quad (\text{cf. } (2.16)) \quad (2.27)$$

其中 $L(\beta_0, \beta) := -\sum_{i=1}^N \{y_i(\beta_0 + x_i\beta) - e^{\beta_0 + x_i\beta}\}$，如果我们应用 Lasso。

(a) 如何从 (2.26) 推导出 (2.27)？

(b) 如果我们写 $\nabla L = -X^T u$，证明

$$u = \begin{bmatrix} y_1 - e^{\beta_0 + x_1\beta} \\ \vdots \\ y_N - e^{\beta_0 + x_N\beta} \end{bmatrix}.$$

(c) 如果我们写 $\nabla L = X^T W X$，证明

$$W = \begin{bmatrix} e^{\beta_0 + x_1\beta} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & e^{\beta_0 + x_N\beta} \end{bmatrix} \quad (\text{对角矩阵}).$$

我们对 $\lambda \ge 0$ 执行泊松回归。填写空白并执行该过程。

```
1  ## 数据生成
2  N = 1000
3  p = 7
4  beta = rnorm(p + 1)
5  X = matrix(rnorm(N * p), ncol = p)
6  X = cbind(rep(1, N), X)
7  s = X %*% beta
8  y = rpois(N, lambda = exp(s))
9  beta
10 ## 计算 ML 估计
11 lambda = 100
12 beta = Inf
13 gamma = rnorm(p + 1)
14 while (sum((beta - gamma) ^ 2) > 0.01) {
15   beta = gamma
16   s = as.vector(X %*% beta)
17   w = ## 空白 (1) ##
18   u = ## 空白 (2) ##
19   z = ## 空白 (3) ##
20   W = diag(w)
21   gamma = # 空白 (4) #
22   print(gamma)
23 }
```

接下来，我们考虑生存分析，特别是 Cox 模型。使用表示死亡和调查终止的随机变量 $T, C \ge 0$，我们定义 $Y := \min\{T, C\}$。对于 $t \ge 0$，令 $S(t)$ 为事件 $T > t$ 的概率：

$$h(t) := -\frac{S'(t)}{S(t)}$$

或等价地，

$$h(t) := \lim_{\delta \to 0} \frac{P(t < Y < t + \delta \mid Y \geq t)}{\delta}.$$

Cox 模型可以表示为仅依赖于协变量 $x \in \mathbb{R}$ 的 $h_0(t)$（风险函数）的乘积：

$$h(t) = h_0(t) \exp(x\beta).$$

特别地，我们将常数 $\beta_0$ 视为包含在 $h_0(t)$ 中，并假设 $\beta_0 = 0$。给定 $(x_1, y_1), \ldots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}_{\geq 0}$，我们估计使 $h(t)$ 的似然最大化的 $\beta \in \mathbb{R}^p$。然而，$h_0$ 不用于计算 ML 估计，因为它是常数。当 $p$ 很大时，即在稀疏情况下，考虑 L1 正则化，类似于其他回归模型。

### 29. 我们从 `kidney` 数据集中估计肾病患者的生存时间。

| 列 | 变量 | 含义 |
|---|---|---|
| 1 | id | 患者 ID |
| 2 | time | 时间 |
| 3 | status | 0：调查终止，1：死亡 |
| 4 | age | 年龄 |
| 5 | sex | 性别（男性：1，女性：2） |
| 6 | disease | 0：GN，1：AN，2：PKD，3：其他 |
| 7 | frail | 虚弱程度估计 |

我们首先执行以下代码：

```r
1 library(survival)
2 data(kidney)
3 names(kidney)
4 y = kidney$time
5 delta = kidney$status
6 Surv(y, delta)
```

(a) 函数 `Surv` 执行什么过程？

(b) 我们绘制每种肾病的生存时间曲线。将疾病的曲线替换为性别的曲线，并添加标签和图例。

```r
1 fit = survfit(Surv(time, status) ~ disease, data = kidney)
2 plot(fit, xlab = "Time", ylab = "Error Rate", col = c("red", "green", "blue", "black"))
3 legend(300, 0.8, legend = c("Others", "GN", "AN", "PKD"), lty = 1, col = c("red", "green", "blue", "black"))
4 ## 同时执行以下代码。
5 library(ranger); library(ggplot2); library(dplyr); library(ggfortify); autoplot(fit)
```

## 30. 练习 29 中的变量 `time` 同时考虑了生存时间和调查终止前的时间。令 $t_1 < t_2 < \cdots < t_k$ ($k \leq N$) 为有序的生存时间（不包括调查终止）。如果在时间 $t_i$ 有 $d_i$ 例死亡，其中 $i = 1, \dots, k$，则总死亡数为 $D = \sum_{j=1}^k d_j$。如果 $N$ 个样本中没有发生调查终止，则 $D = N$。如果用 $m_j$ ($j = 1, \dots, k$) 表示在区间 $[t_j, t_{j+1})$ 内的调查终止数，则在 $t_j$ 之前立即存活的幸存者数量（风险集的大小）为

$$n_j = \sum_{i=j}^k (d_i + m_i) \quad (j = 1, \dots, k).$$

那么，生存时间 $T$ 大于 $t$ 的概率 $S(t)$ 可以估计为（Kaplan-Meier 估计）：对于 $t_l \le t < t_{l+1}$，

$$\hat{S}(t) = \begin{cases} 1, & t < t_1 \\ \prod_{i=1}^l \frac{n_i - d_i}{n_i}, & t \ge t_1. \end{cases} \quad \text{(cf. (2.18))}$$

当在 $t_l \le t < t_{l+1}, l = 1, \dots, k$ 期间没有发生调查终止时，估计值会变成什么？

### 31. Cox (1972) 提出最大化偏似然函数

$$\prod_{i:\delta_i=1} \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}} \quad \text{(cf. (2.19))}$$

以估计参数 $\beta$，其中 $x_i \in \mathbb{R}^p$ 和 $y_i$ 分别是协变量和时间，对于 $i = 1, \dots, N$，$\delta_i = 1$ 和 $\delta_i = 0$ 分别对应于死亡和调查终止。

另一方面，$R_i$ 是满足 $y_j \ge y_i$ 的索引 $j$ 的集合。我们将 Lasso 表述如下：

$$-\frac{1}{N} \sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}} + \lambda \|\beta\|_1. \quad \text{(cf. (2.20))}$$

为了解决该问题，类似于逻辑斯蒂和泊松回归，我们计算 $u, W$，其中 $L$ 定义如下：

$$L := -\sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}}.$$

(a) 令 $j \in R_i$，$\delta_i = 1 \Longleftrightarrow i \in C_j$。证明

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i:\delta_i=1} \left\{ x_{i,k} - \frac{\sum_{j \in R_i} x_{j,k} e^{x_j \beta}}{\sum_{h \in R_i} e^{x_h \beta}} \right\}$$
$$= -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_j \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right\}.$$

在 $\nabla L = -X^T u$ 中表示 $u$。

*提示* 对于 $S_i = \sum_{h \in R_i} e^{x_h \beta}$，我们有

$$\sum_{i:\delta_i=1} \sum_{j \in R_i} \frac{x_{j,k} e^{x_j \beta}}{S_i} = \sum_{j=1}^N \sum_{i \in C_j} \frac{x_{j,k} e^{x_j \beta}}{S_i} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{e^{x_i \beta}}{S_j}.$$

(b) $\nabla^2 L = X^T W X$ 的每个元素可以表示为

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{\partial}{\partial \beta_l} \left( \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right)$$
$$= \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{1}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ x_{i,l} e^{x_i \beta} \sum_{s \in R_j} e^{x_s \beta} - e^{x_i \beta} \sum_{h \in R_j} x_{h,l} e^{x_h \beta} \}$$
$$= \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(i=h) \sum_{s \in R_j} e^{x_s \beta} - I(h \in R_j) e^{x_h \beta} \}.$$

求 $W$ 的对角元素。

*提示* 当 $i=h$ 时，$j \in C_i$ 意味着 $h \in R_j$。

### 32. 对于数据 1846-2568-2-SP.rda (Alizadeh, 2000) https://www.jstatsoft.org/rt/suppFileMetadata/v039i05/0/722（恶性淋巴瘤生存时间），回答以下问题：

(a) 下载数据并执行以下过程：

```r
library(survival)
load("LymphomaData.rda"); attach("LymphomaData.rda")
names(patient.data); x = t(patient.data$x)
y = patient.data$time; delta = patient.data$status; Surv(y, delta)
```

变量 x、y 和 delta 分别存储 $p = 7,399$ 个基因的表达数据、时间和死亡（$= 1$）或调查终止（$= 0$）。样本量为 $N = 240$。执行以下代码，找到使 CV 最小的 $\lambda$，并找出在 7,399 个基因中有多少个具有非零系数。此外，输出 cv.fit。

```r
cv.fit = cv.glmnet(x, Surv(y, delta), family = "cox")
```

(b) 填写空白，并为满足 $x_i \beta > 0$ 和 $x_i \beta < 0$ 的样本绘制 Kaplan-Meier 曲线以区分它们。

# 第3章
Group Lasso

Group Lasso 是 Lasso 的一种扩展，其中变量被划分为 $K$ 组，$k = 1, \ldots, K$。同一组内的 $p_k$ 个变量 $\theta_k = [\theta_{1,k}, \ldots, \theta_{p_k,k}]^T \in \mathbb{R}^{p_k}$ 共享相同的非零系数变为零的时刻（当我们增加 $\lambda$ 值时）。本章将每个 $\lambda$ 下具有非零系数和零系数的组分别视为活跃组和非活跃组。换句话说，Group Lasso 选择的是活跃组而非活跃变量。不同组的活跃/非活跃状态可能不同。

**示例 24（多响应）** 对于第1章讨论的线性回归，我们只考虑一个响应变量。然而，在本节中，我们还考虑存在 $K$ 个响应变量的情况。如果有 $p$ 个协变量，我们需要 $pK$ 个系数。我们考虑这样一种情况：对于每个 $j = 1, \ldots, p$，$K$ 个系数共享相同的活跃/非活跃状态 [27]。例如，假设在一个棒球联盟中，本垒打（HRs）和打点（RBIs）的数量是响应变量，安打和保送的数量是协变量。那么，HRs 和 RBIs 之间的相关性很强，我们预期 $p = 2$ 个协变量在 $\lambda \ge 0$ 上的解路径在 $K = 2$ 个系数之间是相似的。我们将在第 3.6 节讨论这个问题。

**示例 25（多值逻辑回归）** 对于第2章讨论的逻辑回归和分类，我们可能已经为每个协变量 $j = 1, \ldots, p$ 构建了一个包含 $k = 1, \ldots, K$ 的组，以确定哪个协变量在分类任务中起重要作用 [27]。例如，在 Fisher 的鸢尾花数据集中，虽然有 $p \times K = 4 \times 3 = 12$ 个参数，但我们可以将它们分为 $p = 4$（花萼/花瓣，宽度/长度）组，每组包含 $K = 3$ 种鸢尾花物种，以观察 $p = 4$ 个活跃/非活跃状态。当我们增加 $\lambda$ 时，对于某个 $\lambda > 0$，由索引 $j$ 标识的同一变量中的 $K = 3$ 个系数会同时变为零。我们将在第 3.7 节讨论这个问题。

**示例 26（广义可加模型）** 与第1章讨论的线性回归类似，我们给定数据 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$。我们考虑这样一种情况：对于每个 $i = 1, \dots, N$，我们可以写成

$$y_i = \sum_{k=1}^K f_k(x_i; \theta_k) + \epsilon_i,$$

其中 $f_k$ 包含 $p_k$ 个参数 $\theta_k = [\theta_{1,k}, \dots, \theta_{p_k,k}] \in \mathbb{R}^{p_k}$，噪声 $\epsilon_i$ 服从均值为零、方差未知 $\sigma^2 > 0$ 的高斯分布。如果我们将问题应用于 Lasso，由于我们需要决定是否包含每个函数 $f_k$，因此我们需要决定每个 $\theta_k$（而不是每个 $\theta_{j,k}$，$j = 1, \dots, p_k$）是否应该作为一个整体是活跃的 [23]。我们将在第 3.8 节讨论这个问题。

在本章中，我们推广 Lasso 的概念，将变量划分为 $K$ 组，每组包含 $p_k$ 个变量（$k = 1, \dots, K$），给定观测值 $z_{i,k} \in \mathbb{R}^{p_k}$（$k = 1, \dots, K$），$y_i \in \mathbb{R}$（$i = 1, \dots, N$），我们考虑寻找以下值的问题：

$$\theta_1 = [\theta_{1,1}, \dots, \theta_{p_1,1}]^T, \dots, \theta_K = [\theta_{1,K}, \dots, \theta_{p_K,K}]^T.$$
使得下式最小化：

$$\frac{1}{2} \sum_{i=1}^N \left(y_i - \sum_{k=1}^K z_{i,k} \theta_k\right)^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2 \qquad (3.1)$$

虽然与前面的章节类似，但本章要求进行数据预处理，如中心化和标准化。此外，除了第 3.6 节外，我们在处理根据标准高斯分布生成的数值数据时，会跳过细节。我们记 $\|\theta_k\|_2 := \sqrt{\sum_{j=1}^{p_k} \theta_{j,k}^2}$，并将 $z_{i,k}$ 视为行向量。

注意，(3.1) 是第1章讨论的线性 Lasso（$p_1 = \dots = p_K = 1$，$K = p$）的推广。事实上，如果我们令 $x_i := [z_{i,1}, \dots, z_{i,p}] \in \mathbb{R}^{1 \times p}$（行向量）且 $\beta := [\theta_{1,1}, \dots, \theta_{p,1}]^T$，我们得到

$$\frac{1}{2} \sum_{i=1}^N (y_i - x_i \beta)^2 + \lambda \|\beta\|_1.$$

### 3.1 当只有一组存在时

在本节中，我们考虑只有一组存在的情况，即 $K = 1$ 且 $p_k = p$。那么，(3.1) 可以表示为

$$\frac{1}{2} \sum_{i=1}^{N} (y_i - z_{i,1}\theta_1)^2 + \lambda \|\theta_1\|_2.$$

我们通过将 $p_1$ 替换为 $p$，将 $z_{i,1} \in \mathbb{R}^p$ 替换为 $x_i = [x_{i,1}, \dots, x_{i,p}]$（行向量），并将 $\theta_1 \in \mathbb{R}^p$ 替换为 $\beta = [\beta_1, \dots, \beta_p]^T$ 来继续讨论。特别是，我们通过一种不同于坐标下降法的方法来寻找最优的 $\beta$。虽然第1章中的第二项是 $\lambda\|\beta\|_1 = \lambda \sum_{j=1}^p |\beta_j|$，但本节中它是 $\lambda\|\beta\|_2 = \lambda \sqrt{\sum_{j=1}^p \beta_j^2}$，这与岭回归的 $\lambda\|\beta\|_2^2 = \lambda \sum_{j=1}^p \beta_j^2$ 也不同。

对于函数

$$f(x, y) := \sqrt{x^2 + y^2},$$

如果我们设 $y = 0$，因为 $f(x, y) = |x|$，从左和从右接近时的斜率是不同的。另一方面，原点外的偏导数为

$$\begin{cases} f_x(x, y) = x/\sqrt{x^2 + y^2} \\ f_y(x, y) = y/\sqrt{x^2 + y^2} \end{cases},$$

并且它们是连续的。

我们在第1章中定义了单变量函数的次导数。类似地，我们定义 $f : \mathbb{R} \to \mathbb{R}$ 在 $(x_0, y_0) \in \mathbb{R}^2$ 处的次导数为满足以下条件的 $(u, v) \in \mathbb{R}^2$ 的集合：

$$f(x, y) \geq f(x_0, y_0) + u(x - x_0) + v(y - y_0)$$

对于所有 $(x, y) \in \mathbb{R}^2$。与单变量函数类似，如果 $f$ 在 $(x_0, y_0)$ 处可微，次导数 $(u, v)$ 就是 $(x_0, y_0)$ 处的导数。

正如我们在第1章所做的那样，我们考虑原点处的次导数。首先，根据定义 (3.4)，(3.2) 在 $(x_0, y_0) = (0, 0)$ 处的次导数是满足以下条件的 $(u, v) \in \mathbb{R}^2$ 的集合：

$$\sqrt{x^2 + y^2} \geq ux + vy$$

对于所有 $(x, y) \in \mathbb{R}^2$。如果我们令 $x = r \cos \theta$，$y = r \sin \theta$ 且 $u = s \cos \phi$，$v = s \sin \phi$（$s \geq 0$，$0 \leq \phi < 2\pi$），我们需要对于任意 $r \geq 0$，$0 \leq \theta < 2\pi$，满足 $r \geq rs \cos(\theta - \phi)$。因此，如果 $(u, v)$ 在单位圆外（$s > 1$），则它不包含在次导数中。相反，如果它在单位圆内（$s \leq 1$），不等式成立。因此，圆盘 $\{(u, v) \in \mathbb{R}^2 \mid u^2 + v^2 \leq 1\}$ 就是次导数。

接下来，我们考虑从 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$，$\lambda \geq 0$ 中寻找使下式最小化的 $\beta$ 值：

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|\beta\|_2$$

其中对于 $\beta = [\beta_1, \dots, \beta_p]^T \in \mathbb{R}^p$，我们记 $\|\beta\|_2 := \sqrt{\sum_{j=1}^p \beta_j^2}$。在本章中，我们不像 (3.5) 那样将第一项除以 $N$。我们可以将 $N\lambda$ 视为 $\lambda$。

33. 假设即使应用了 Lasso，逻辑回归和支持向量机（SVM）也是相似的。

a. 以下代码对南非心脏病数据集执行逻辑回归的 Lasso 和 SVM：https://www2.stat.duke.edu/~cr173/Sta102_Sp14/Project/heart.pdf。由于这些过程在单独的包 glmnet 和 sparseSVM 中，绘图不同，并且第一个图没有图例。因此，我们使用包输出的系数来构建图形。同时输出 SVM 的图形。

```r
library(ElemStatLearn)
library(glmnet)
library(sparseSVM)
data(SAheart)
df = SAheart
df[, 5] = as.numeric(df[, 5])
x = as.matrix(df[, 1:9]); y = as.vector(df[, 10])
p = 9
binom.fit = glmnet(x, y, family = "binomial")
svm.fit = sparseSVM(x, y)
par(mfrow = c(1, 2))
plot(binom.fit); plot(svm.fit, xvar = "norm")
par(mfrow = c(1, 1))
#### 输出看起来相似，但我们不确定它们是否接近，因为没有图例。
#### 所以，我们从头开始制作了一个图形。
coef.binom = binom.fit$beta; coef.svm = coef(svm.fit)[2:(p + 1), ]
norm.binom = apply(abs(coef.binom), 2, sum); norm.binom = norm.binom / max(norm.binom)
norm.svm = apply(abs(coef.svm), 2, sum); norm.svm = norm.svm / max(norm.svm)
par(mfrow = c(1, 2))
plot(norm.binom, xlim = c(0, 1), ylim = c(min(coef.binom), max(coef.binom)),
    main = "Logistic Regression", xlab = "Norm", ylab = "Coefficient", type = "n")
for (i in 1:p) lines(norm.binom, coef.binom[i, ], col = i)
legend("topleft", legend = colnames(df), col = 1:p, lwd = 2, cex = .8)
par(mfrow = c(1, 1))
```

b. 根据过去白血病患者的基因表达数据，我们为每个未来的患者区分急性淋巴细胞白血病（ALL）和急性髓系白血病（AML）。特别是，我们的目标是确定应该检查哪些基因来区分它们。为此，我们从以下网站下载训练数据文件 leukemia_big.csv：https://web.stanford.edu/~hastie/CASI_files/DATA/leukemia.html。数据包含 N = 72 名患者（47 名 ALL 和 25 名 AML）和 p = 7,128 个基因的样本：https://www.ncc.go.jp/jp/rcc/about/pediatric_leukemia/index.html。

执行以下代码后，输出通过逻辑回归和 SVM 获得的系数。在大多数基因组数据中，行和列分别是基因和样本。然而，与我们迄今为止看到的数据集类似，行和列分别是样本和基因。

```r
df = read.csv("http://web.stanford.edu/~hastie/CASI_files/DATA/leukemia_big.csv")
dim(df)
names = colnames(df)
x = t(as.matrix(df))
y = as.numeric(substr(names, 1, 3) == "ALL")
p = 7128
binom.fit = glmnet(x, y, family = "binomial")
svm.fit = sparseSVM(x, y)
coef.binom = binom.fit$beta; coef.svm = coef(svm.fit)[2:(p + 1), ]
norm.binom = apply(abs(coef.binom), 2, sum); norm.binom = norm.binom / max(norm.binom)
norm.svm = apply(abs(coef.svm), 2, sum); norm.svm = norm.svm / max(norm.svm)
```

## 3.1 Lasso的解

(a) $\beta \neq 0$ ($p = 1$)

(b) $\beta = 0$ ($p = 1$)

![](img/e27da7dcc93efb526ee3284205ed4153_87_0.png)

![](img/e27da7dcc93efb526ee3284205ed4153_87_1.png)

(c) $\beta \neq \begin{bmatrix} 0 \\ 0 \end{bmatrix}$ ($p = 2$)

(d) $\beta = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$ ($p = 2$)

![](img/e27da7dcc93efb526ee3284205ed4153_87_2.png)

![](img/e27da7dcc93efb526ee3284205ed4153_87_3.png)

**图 3.1** 对于 $p = 1$，如果 $X^T y$ 距离原点的距离为 $\lambda$，则 $\beta \neq 0$。如果在 $\lambda$ 范围内，则 $\beta = 0$。对于 $p = 2$，如果 $X^T y$ 距离原点的距离为 $\lambda$，则 $\beta \neq [0, 0]^T$。如果在 $\lambda$ 范围内，则 $\beta = [0, 0]^T$。

对于 (3.5)，如果 $p = 1$，给出次梯度 $\ni 0$ 的方程写为

$$-X^T(y - X\beta) + \lambda[-1, 1] \ni 0 \, .$$

如果 $\beta \neq 0$，正如我们在第 1 章中讨论的，在 $X^T X$ 是单位矩阵的假设下，我们有 $\beta = \mathcal{S}_\lambda(X^T y)$。如果 $\beta = 0$，将 $\beta = 0$ 代入 (3.6)，我们有

$$|X^T y| \leq \lambda \, .$$

(3.7) 意味着以 $X^T y$ 为中心、长度为 $\pm \lambda$ 的线段包含原点（图 3.1a, b）。

假设 $p = 2$。当 $(\beta_1, \beta_2) \neq (0, 0)$ 时，由 (3.3) 可知，$\|\beta\|_2$ 在 $\beta$ 处的次梯度为 $\beta / \|\beta\|_2$，给出包含零的次梯度的方程变为

$$-X^T(y - X\beta) + \lambda \frac{\beta}{\|\beta\|_2} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix} \, ,$$

这意味着

$$X^T X \beta = X^T y - \lambda \frac{\beta}{\|\beta\|_2} \, .$$

因此，原始点 $X^T y$ 由于 Lasso 而向原点移动了长度 $\lambda$。另一方面，当 $\beta = 0$ 时，我们有

(3.5) 的解为 $\beta = 0 \Longleftrightarrow -X^T y + \lambda \left\{ \begin{bmatrix} u \\ v \end{bmatrix} \middle| u^2 + v^2 \le 1 \right\} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix} \Longleftrightarrow \|X^T y\|_2 \le \lambda$，

这意味着以 $X^T y$ 为中心、半径为 $\lambda$ 的圆盘包含原点（图 3.1c, d）。

对于 $p = 1$，我们有公式 $S_\lambda(X^T y)$。然而，对于 $p \ge 2$，我们等待类似于第 2 章讨论的牛顿法的收敛——重复一个递归方程。我们考虑一种寻找解 $\beta \in \mathbb{R}^p$ 的方法。

设定 $\nu > 0$，我们重复更新

$\gamma := \beta + \nu X^T (y - X\beta)$ (3.10)

$\beta = \left( 1 - \frac{\nu \lambda}{\|\gamma\|_2} \right)_+ \gamma$ (3.11)

以等待 $\beta \in \mathbb{R}^p$ 的收敛，其中我们记 $(u)_+ := \max\{0, u\}$。

我们给出该方法的验证并指定 $\nu$ 的值。

该过程构建如下。

```r
gr = function(X, y, lambda) {
  nu = 1 / max(eigen(t(X) %*% X)$values)
  p = ncol(X)
  beta = rep(1, p); beta.old = rep(0, p)
  while (max(abs(beta - beta.old)) > 0.001) {
    beta.old = beta
    gamma = beta + nu * t(X) %*% (y - X %*% beta)
    beta = max(1 - lambda * nu / norm(gamma, "2"), 0) * gamma
  }
  return(beta)
}
```

**示例 27** 人工生成数据，我们执行函数 gr。我们在图 3.2 中展示结果，其中我们观察到当增加 $\lambda$ 时，$p$ 个变量共享系数变为零的 $\lambda$ 值。

```r
### 数据生成
n = 100
p = 3
X = matrix(rnorm(n * p), ncol = p); beta = rnorm(p); epsilon = rnorm(n)
y = 0.1 * X %*% beta + epsilon
### 显示系数的变化
lambda = seq(1, 50, 0.5)
m = length(lambda)
beta = matrix(nrow = m, ncol = p)
for (i in 1:m) {
  est = gr(X, y, lambda[i])
  for (j in 1:p) beta[i, j] = est[j]
}
y.max = max(beta); y.min = min(beta)
plot(lambda[1]:lambda[m], ylim = c(y.min, y.max),
     xlab = "lambda", ylab = "Coefficients", type = "n")
for (j in 1:p) lines(lambda, beta[, j], col = j + 1)
legend("topright", legend = paste("Coefficients", 1:p), lwd = 2, col =
       2:(p + 1))
segments(lambda[1], 0, lambda[m], 0)
```

## 3.2 近端梯度法

当我们交替更新 (3.10) 和 (3.11) 时，序列 $\{\beta_t\}$ 不保证收敛到 (3.5) 的解。下面我们证明，通过选择合适的 $\nu > 0$，我们总能获得正确的解。

假设 $\lambda = 0$。那么，我们注意到通过 (3.10) 和 (3.11) 的更新相当于

$\beta_{t+1} \leftarrow \beta_t + \nu X^T(y - X\beta_t)$ ($t = 0, 1, \ldots$)

在设定初始值 $\beta_0$ 之后。令 $g(\beta)$ 为 $\lambda = 0$ 时的 (3.5)。那么，由于 $-X^T(y - X\beta)$ 是 $g(\beta)$ 关于 $\beta$ 的导数，我们可以将更新写为

$\beta_{t+1} \leftarrow \beta_t - \nu \nabla g(\beta_t)$ . (3.12)

我们称该过程为梯度法，因为它在最小化 $g$ 时更新 $\beta$ 以使 $g$ 的下降最大化。

在下文中，我们将 (3.5) 的第二项表示为 $h(\beta) := \lambda\|\beta\|_2$，并评估梯度法变体（近端梯度）的收敛性

$\beta_{t+1} \leftarrow \beta_t - \nu\{\nabla g(\beta_t) + \partial h(\beta)\}$

对于 $\lambda > 0$，其中 $\partial$ 表示次梯度。如果我们使用函数

$\mathrm{prox}_h(z) := \arg \min_{\theta \in \mathbb{R}^p} \left\{ \frac{1}{2}\|z - \theta\|_2^2 + h(\theta) \right\}$

（近端操作），我们可以将更新表示为

$\beta_{t+1} \leftarrow \mathrm{prox}_{\nu h}(\beta_t - \nu \nabla g(\beta_t))$ . (3.13)

实际上，(3.13) 将最小化

$\frac{1}{2}\|\beta_t - \nu \nabla g(\beta_t) - \theta\|_2^2 + \nu h(\theta)$ , (3.14)

的 $\theta \in \mathbb{R}^p$ 代入 $\beta_{t+1}$，这可以通过对 (3.14) 关于 $\theta$ 求导来检验。

上述过程给出了一个通用方法，用于寻找由可微凸函数 $g$ 和凸函数 $h$ 之和表示的函数 $f$ 的最小值。我们可以将 (3.10) 和 (3.11) 应用于标准优化问题，其中 $\gamma$ 和 $\beta$ 分别通过 $\gamma \leftarrow \beta_t - \nu \nabla g(\beta_t)$ 和 $\beta \leftarrow \mathrm{prox}_{\nu h}(\gamma)$ 更新。

最后，通过重复应用 (3.13)，我们找到一个合适的 $\nu$，使得我们获得最小化 $f = g + h : \mathbb{R}^p \to \mathbb{R}$ 的 $\beta = \beta^*$。我们注意到存在一个常数 $L$，使得

$(x - y)^T \nabla^2 g(z)(x - y) \le L \|x - y\|_2^2$ (3.15)

对于任意 $x, y, z \in \mathbb{R}^p$。我们称这个 $L$ 为利普希茨常数。实际上，如果正交矩阵 $P$ 对角化 $X^T X$，由 $\nabla^2 g(z) = X^T X$，$P^T (LI - X^T X)P$ 是非负定的，且 $X^T X$ 的最大特征值是利普希茨常数。

在下文中，我们做以下一般性假设：$g, h$ 是凸函数，$g$ 是可微的，且 $L > 0$ 是利普希茨常数。我们定义

$Q(x, y) := g(y) + (x - y)^T \nabla g(y) + \frac{L}{2} \|x - y\|^2 + h(x)$ (3.16)

$p(y) := \mathrm{argmin}_{x \in \mathbb{R}^p} Q(x, y)$ (3.17)

对于任意 $x, y \in \mathbb{R}^p$。那么，更新 (3.13) 可以表示为

$\beta_{t+1} \leftarrow p(\beta_t)$ . (3.18)

这种方法称为 ISTA（迭代收缩阈值算法），我们可以证明过程 $\beta_{t+1} \leftarrow p(\beta_t)$ 的精度在 $k$ 次重复时至多为 $O(k^{-1})$。

令 $\nu := 1/L$。

**命题 7** (Beck and Teboulle, 2009 [3]) *由 ISTA 生成的序列 $\{\beta_t\}$ 满足*

$f(\beta_k) - f(\beta_*) \le \frac{L \|\beta_0 - \beta_*\|_2^2}{2k}$ ,

其中 $\beta_*$ 是最优解。

证明见附录。

接下来，我们修改 ISTA。使用序列 $\{\alpha_t\}$

$\alpha_1 = 1$, $\alpha_{t+1} := \frac{1 + \sqrt{1 + 4\alpha_t^2}}{2}$ (3.19)

我们生成 $\{\gamma_t\}$ 以及 $\{\beta_t\}$：设定 $\gamma_1 = \beta_0 \in \mathbb{R}^p$，我们通过 $\beta_t = p(\gamma_t)$ 和

![](img/e27da7dcc93efb526ee3284205ed4153_91_0.png)

图 3.2. 我们对 $p=3$ 和 $p=8$ 执行函数 $\text{gr}$（示例 27），并观察到当增加 $\lambda$ 时，系数同时变为零

$$\gamma_{t+1} = \beta_t + \frac{\alpha_t - 1}{\alpha_{t+1}} (\beta_t - \beta_{t-1}) . \tag{3.20}$$

这种方法称为 FISTA（快速迭代收缩阈值算法）。然后，我们实现了性能优于 ISTA 的改进。收敛速率在 $k$ 次重复时至多为 $O(k^{-2})$。

**命题 8** (Beck and Teboulle, 2009 [3]) *由 FISTA 生成的序列 $\{\beta_t\}$ 满足*

$$f(\beta_k) - f(\beta_*) \le \frac{L \|\beta_0 - \beta_*\|_2^2}{(k+1)^2} ,$$

其中 $\beta_*$ 是最优值。$^1$

证明见 Beck and Teboulle (2009) 第 193 页。使用引理 1，命题 8 可以通过冗长但简单的公式变换得到。如果我们将组 Lasso 中的函数 $\text{gr}$ 替换为 FISTA，我们得到以下过程。如果我们执行与示例 27 相同的过程，我们会得到与图 3.2 相同的形状。

```r
fista = function(X, y, lambda) {
  nu = 1 / max(eigen(t(X) %*% X)$values)
  p = ncol(X)
  alpha = 1
  beta = rep(1, p); beta.old = rep(1, p)
  gamma = beta
  while (max(abs(beta - beta.old)) > 0.001) {
    print(beta)
    beta.old = beta
    w = gamma + nu * t(X) %*% (y - X %*% gamma)
    beta = max(1 - lambda * nu / norm(w, "2"), 0) * w
```

$^1$ Nesterov 的加速梯度法 (2007) [22]。

## 3.3 分组Lasso

接下来，我们以循环方式对每个组应用分组Lasso过程，以获得适用于 $K \geq 1$ 个组的分组Lasso。我们可以使用组间坐标下降法求解式(3.1)。如果每个组 $k = 1, \dots, K$ 包含 $p_k$ 个变量，我们应用第3.1节和第3.2节介绍的方法，如同 $p = p_k$ 一样。

应用坐标下降法时，我们计算残差

$r_{i,k} = y_i - \sum_{h \neq k} z_{i,h} \theta_h \quad (i = 1, \dots, N)$。

例如，我们可以构建以下过程。

```
group.lasso = function(z, y, lambda = 0) {
  J = length(z)
  theta = list(); for (j in 1:J) theta[[j]] = rep(0, ncol(z[[j]]))
  for (m in 1:10) {
    for (j in 1:J) {
      r = y; for (k in 1:J) (if (k != j) r = r - z[[k]] %*% theta[[k]])
      theta[[j]] = gr(z[[j]], r, lambda)  # fista(X, r, lambda) is ok
    }
  }
  return(theta)
}
```

请注意，z和theta是列表。如果组数为1，它们就是第1章中讨论的 $X$ 和 $\beta$。

对于单个组，我们已经看到，对于 $\lambda \ge 0$，变量共享激活/非激活状态。对于多个组，同一组内的变量共享相同的状态，但不同组的变量则不共享。在执行过程之前，我们手动将变量输入过程进行分组（分组不是自动构建的）。

**示例 29** 假设我们有四个变量，前两个和后两个变量构成两个独立的组。我们人工生成数据并估计四个变量的系数。当增大 $\lambda$ 时，我们观察到前两个和后两个变量共享激活/非激活状态（图3.4）。

```
#### Data Generation
N = 100; J = 2
u = rnorm(n); v = u + rnorm(n)
s = 0.1 * rnorm(n); t = 0.1 * s + rnorm(n); y = u + v + s + t + rnorm(n)
z = list(); z[[1]] = cbind(u, v); z[[2]] = cbind(s, t)
### Display the coefficients that change with lambda
lambda = seq(1, 500, 10); m = length(lambda); beta = matrix(nrow = m, ncol = 4)
for (i in 1:m) {
    est = group.lasso(z, y, lambda[i])
    beta[i, ] = c(est[[1]][1], est[[1]][2], est[[2]][1], est[[2]][2])
}
y.max = max(beta); y.min = min(beta)
plot(lambda[1]:lambda[m], ylim = c(y.min, y.max),
     xlab = "lambda", ylab = "Coefficients", type = "n")
lines(lambda, beta[, 1], lty = 1, col = 2); lines(lambda, beta[, 2], lty = 2, col = 2)
lines(lambda, beta[, 3], lty = 1, col = 4); lines(lambda, beta[, 4], lty = 2, col = 4)
legend("topright", legend = c("Group1", "Group1", "Group2", "Group2"),
       lwd = 1, lty = c(1, 2), col = c(2, 2, 4, 4))
segments(lambda[1], 0, lambda[m], 0)
```

## 3.4 稀疏分组Lasso

接下来，我们将式(3.1)的公式扩展为

$$\frac{1}{2} \sum_{i=1}^{N} (y_i - \sum_{k=1}^{K} z_{i,k} \theta_k)^2 + \lambda \sum_{k=1}^{K} \{(1 - \alpha) \|\theta_k\|_2 + \alpha \|\theta_k\|_1\} \quad (3.21)$$

以包含组内和组间的稀疏性[26]。我们将这个扩展的分组Lasso称为稀疏分组Lasso。区别仅在于式(3.1)的第二项，引入了参数 $0 < \alpha < 1$，类似于弹性网络中的做法。

在稀疏分组Lasso中，虽然非激活组的变量是非激活的，但激活组中的变量可能是激活的或非激活的。从这个意义上说，稀疏分组Lasso扩展了普通的分组Lasso，允许激活组包含非激活变量。

如果我们将式(3.21)两边对 $\theta_k \in \mathbb{R}^{p_k}$ 求导，我们得到

$$-\sum_{i=1}^{N} z_{i,k}(r_{i,k} - z_{i,k} \theta_k) + \lambda(1 - \alpha)s_k + \lambda \alpha t_k = 0 \quad (3.22)$$

其中 $r_{i,k} := y_i - \sum_{l \neq k} z_{i,l} \hat{\theta}_l$，$s_k, t_k \in \mathbb{R}^{p_k}$ 分别是 $\|\theta_k\|_2$ 和 $\|\theta_k\|_1$ 的次导数。

接下来，我们推导 $\theta_k = 0$ 为最优解的条件，用 $s_k, t_k$ 表示。

式(3.21)中除系数为 $1 - \alpha$ 的项外的最小值为

$$\theta_k = S_{\lambda\alpha}\left(\sum_{i=1}^N z_{i,k}r_{i,k}\right) \Bigg/ \sum_{i=1}^N z_{i,k}^2,$$

这意味着 $\theta_k = 0$ 在式(3.22)中有解的一个必要条件是

$$\lambda(1-\alpha) \geq \left\| S_{\lambda\alpha}\left(\sum_{i=1}^N z_{i,k}r_{i,k}\right) \right\|_2.$$

然后，对于 $\alpha = 0$ 成立的式(3.11)被扩展为

$$\beta = \left(1 - \frac{\nu\lambda(1-\alpha)}{\|S_{\lambda\alpha}(\gamma)\|_2}\right)_+ S_{\lambda\alpha}(\gamma), \quad (3.23)$$

其中 $(u)_+ := \max\{0, u\}$。因此，我们可以构建一个交替重复式(3.10)和式(3.23)的过程。

尽管我们省略了证明，但我们有以下命题。

**命题 9** *对于任意 $0 < \nu < \frac{1}{L}$，使式(3.21)最小化的 $\beta \in \mathbb{R}^p$ 与作为式(3.10)和式(3.23)解的 $\beta \in \mathbb{R}^p$ 是等价的。*

实际过程可以构建如下，其中标记为 ## 的三行与普通分组Lasso不同。

```
sparse.group.lasso = function(z, y, lambda = 0, alpha = 0) {
  J = length(z)
  theta = list(); for (j in 1:J) theta[[j]] = rep(0, ncol(z[[j]]))
  for (m in 1:10) {
    for (j in 1:J) {
      r = y; for (k in 1:J) {if (k != j) r = r - z[[k]] %*% theta[[k]]}
      theta[[j]] = sparse.gr(z[[j]], r, lambda, alpha)
        ##
    }
  }
  return(theta)
}

sparse.gr = function(X, y, lambda, alpha = 0) {
  nu = 1 / max(2 * eigen(t(X) %*% X)$values)
  p = ncol(X)
  beta = rnorm(p); beta.old = rnorm(p)
  while (max(abs(beta - beta.old)) > 0.001) {
    beta.old = beta
    gamma = beta + nu * t(X) %*% (y - X %*% beta)
    delta = soft.th(lambda * alpha, gamma)
      ##
    beta = max(1 - lambda * nu * (1 - alpha) / norm(delta, "2"), 0) *
      delta   ##
  }
  return(beta)
}
```

示例 30 我们在与示例29相同的设置下，对 α = 0, 0.001, 0.01, 0.1 执行了稀疏分组Lasso。我们发现，α 值越大，激活组中非激活的变量数量就越多（图3.5）。

## 3.5 重叠Lasso

我们考虑某些组重叠的情况。例如，组是 {1, 2, 3}, {3, 4, 5}，而不是 {1, 2}, {3, 4}, {5}。

对于组 k = 1, . . . , K，在变量的系数 β1, . . . , βp 中，我们指定不使用零值的 βk。我们准备变量 θ1, . . . , θK ∈ Rp，使得 Rp ∋ β = ∑k=1^K θk（见示例31），并从数据 $X \in \mathbb{R}^{N \times p}$, $y \in \mathbb{R}^N$ 中找到使下式最小的 β 值

$$\frac{1}{2}\|y - X\sum_{k=1}^K \theta_k\|_2^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$$

**示例 31** 假设我们有五个变量 $\beta_1, \dots, \beta_5$ 和两个组 $\theta_1, \theta_2$，只有系数为 $\beta_3$ 的第三个变量可能重叠，并且 $\theta_1$ 和 $\theta_2$ 分别包含 $\beta_1, \beta_2$ 和 $\beta_4, \beta_5$。我们写成

$$\theta_1 = \begin{bmatrix} \beta_1 \ \beta_2 \ \beta_{3,1} \ 0 \ 0 \end{bmatrix}, \quad \theta_2 = \begin{bmatrix} 0 \ 0 \ \beta_{3,2} \ \beta_4 \ \beta_5 \end{bmatrix} \quad (\beta_3 = \beta_{3,1} + \beta_{3,2}),$$

并对 $\beta_1, \beta_2, \beta_{3,1}, \beta_{3,2}, \beta_4, \beta_5$ 求 $L$ 的导数。我们将 $X \in \mathbb{R}^{N \times 5}$ 的前三列和后三列分别写为 $X_1 \in \mathbb{R}^{N \times 3}$ 和 $X_2 \in \mathbb{R}^{N \times 3}$。如果我们对 $\gamma_1$ 和 $\gamma_2$（$\theta_1, \theta_2$ 的前三个和后三个元素）求 $L$ 的导数，我们得到

$$\frac{\partial L}{\partial \gamma_1} = -X_1^T(y - X_1\gamma_1) + \lambda \frac{\gamma_1}{\|\gamma_1\|_2}$$
$$\frac{\partial L}{\partial \gamma_2} = -X_2^T(y - X_2\gamma_2) + \lambda \frac{\gamma_2}{\|\gamma_2\|_2}.$$

因此，式(3.8)等价于

$$-X_1^T(y - X\theta_1) + \lambda \frac{(\text{the first 3 of } \theta_1)}{\|\theta_1\|_2} = 0$$
$$-X_2^T(y - X\theta_2) + \lambda \frac{(\text{the last 3 of } \theta_2)}{\|\theta_2\|_2} = 0.$$

如果我们设 $\theta_j = 0$，则有 $\|X_1^T y\|_2 \le \lambda$ 和 $\|X_2^T y\|_2 \le \lambda$，这意味着我们可以独立地优化 $\theta_1$ 和 $\theta_2$。

## 3.6 多响应分组Lasso

从观测值 $X \in \mathbb{R}^{N \times p}$, $\beta \in \mathbb{R}^{p \times K}$, $y \in \mathbb{R}^{N \times K}$ 中，我们找到 $\beta \in \mathbb{R}^{p \times K}$ 使得

$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \|\beta_j\|_2$$

其中

## 3.6 多响应的Group Lasso

$$L_0(\beta) := \frac{1}{2} \sum_{i=1}^N \sum_{k=1}^K (y_{i,k} - \sum_{j=1}^p x_{i,j} \beta_{j,k})^2. \tag{3.24}$$

在第1章中，我们只考虑了$K = 1$的情况。如果我们将响应变量的数量扩展到$K$，即$y_i = [y_{i,1}, \dots, y_{i,K}]$，我们假设对于$j = 1, \dots, p$，$K$个系数$\beta_j = [\beta_{j,1}, \dots, \beta_{j,K}]$（行向量）共享激活/非激活状态。令$r_{i,k}^{(j)} := y_{i,k} - \sum_{h \neq j} x_{i,h} \beta_{h,k}$，如果我们将(3.24)对$\beta_{j,k}$求导，我们得到

$$\sum_{i=1}^N \{-x_{i,j}(r_{i,k}^{(j)} - x_{i,j} \beta_{j,k})\},$$

这意味着如果我们将$L(\beta)$对$\beta_j$求导，我们得到

$$\beta_j \sum_{i=1}^N x_{i,j}^2 - \sum_{i=1}^N x_{i,j} r_i^{(j)} + \lambda \partial \|\beta_j\|_2,$$

其中$r_i^{(j)} := [r_{i,1}^{(j)}, \dots, r_{i,K}^{(j)}]$。因此，解为

$$\hat{\beta}_j = \frac{1}{\sum_{i=1}^N x_{i,j}^2} \left(1 - \frac{\lambda}{\|\sum_{i=1}^N x_{i,j} r_i^{(j)}\|_2}\right)_+ \sum_{i=1}^N x_{i,j} r_i^{(j)}. \tag{3.25}$$

根据上述讨论，如果我们考虑中心化和标准化，我们可以构建以下过程。

```r
gr.multi.linear.lasso = function(X, Y, lambda) {
  n = nrow(X); p = ncol(X); K = ncol(Y)
  ## Centralization——the function centralize is defined in Chapter 1
  res = centralize(X, Y)
  X = res$X
  Y = res$y
  ## Computation of Coefficients
  beta = matrix(rnorm(p * K), p, K); gamma = matrix(0, p, K)
  while (norm(beta - gamma, "F") / norm(beta, "F") > 10 ^ (-2)) {
    gamma = beta      ## Store the beta values (for comparison)
    R = Y - X %*% beta
    for (j in 1:p) {
      r = R + as.matrix(X[, j]) %*% t(beta[j, ])
      M = t(X[, j]) %*% r
      beta[j, ] = sum(X[, j] ^ 2) ^ (-1) * max(1 - lambda / sqrt(sum(M ^ 2)), 0) * M
      R = r - as.matrix(X[, j]) %*% t(beta[j, ])
    }
  }
  ## Intercept
  for (j in 1:p) beta[j, ] = beta[j, ] / res$X.sd[j]
  beta.0 = res$y.bar - as.vector(res$X.bar %*% beta)
  return(rbind(beta.0, beta))
}
```

图 3.6 我们通过group Lasso找到影响HRs和RBIs的相关变量。对于每种颜色，实线和虚线分别表示HRs和RBIs。SHs具有负系数，这表明SHs与(HBPs, RBIs)呈负相关。即使我们使$\lambda$足够大，H和BB的系数也不会变为零，保持正值，这意味着它们对于HRs和RBIs本质上是重要的项目。

![](img/e27da7dcc93efb526ee3284205ed4153_99_0.png)

在这个过程中，我们不必对每个$j$（每个组）重复更新，而可能只更新一次。

**示例 32** 从一个包含一支职业棒球队九项数据的数据集${}^3$中，即安打数（H）、本垒打（HRs）、打点（RBIs）、盗垒（SBs）、四坏球保送（BB）、触身球（HBPs）、三振（SOs）、牺牲打（SHs）和双杀（DPs），我们为响应变量HRs和RBIs在七个变量中找到相关的协变量。通常，我们需要估计系数$\beta_{j,k}$（$j=1,\dots,7$，$k=1,2$），因为HRs和RBIs是相关的，并且我们让每个$j$的$\beta_{j,1}, \beta_{j,2}$共享激活/非激活状态。我们在图3.6中绘制了系数随$\lambda$的变化。

```r
df = read.csv("giants_2019.csv")
X = as.matrix(df[, -c(2, 3)])
Y = as.matrix(df[, c(2, 3)])
lambda.min = 0; lambda.max = 200
lambda.seq = seq(lambda.min, lambda.max, 5)
m = length(lambda.seq)
beta.1 = matrix(0, m, 7); beta.2 = matrix(0, m, 7)
j = 0
for (lambda in lambda.seq) {
  j = j + 1
  beta = gr.multi.linear.lasso(X, Y, lambda)
  for (k in 1:7) {
    beta.1[j, k] = beta[k + 1, 1]; beta.2[j, k] = beta[k + 1, 2]
  }
}
beta.max = max(beta.1, beta.2); beta.min = min(beta.1, beta.2)
```

${}^3$ 日本读卖巨人队的击球手，每人至少有一次击球机会。

```r
plot(0, xlim = c(lambda.min, lambda.max), ylim = c(beta.min, beta.max),
     xlab = "lambda", ylab = "Coefficients", main = "Hitters with many HR
and RBI")
for (k in 1:7) {
  lines(lambda.seq, beta.1[, k], lty = 1, col = k + 1)
  lines(lambda.seq, beta.2[, k], lty = 2, col = k + 1)
}
legend("bottomright", c("H", "SB", "BB", "SH", "SO", "HBP", "DP"),
       lty = 2, col = 2:8)
```

## 3.7 通过Logistic回归的Group Lasso

在第2章中，我们考虑了用于二元和多值分类的稀疏估计的logistic回归。在本节中，在$pK$个参数中，具有相同$j$的系数$\beta_{j,k} (k = 1, \dots, K)$的变量构成一个组。同一组中的变量共享激活/非激活状态，并且在$p$个组之间应用坐标下降法。

在第2章中，我们考虑最小化

$$L_0(\beta) + \lambda \sum_{j=1}^p \sum_{k=1}^K |\beta_{j,k}|$$

其中

$$L_0(\beta) := \sum_{i=1}^N \left[ \sum_{j=1}^p \sum_{k=1}^K y_{i,k} x_i \beta_{j,k} - \log \left( \sum_{h=1}^K \exp \left( \sum_{j=1}^p x_{i,j} \beta_{j,h} \right) \right) \right]$$

当$y_{i,k} = \begin{cases} 1, & y_i = k \\ 0, & y_i \neq k \end{cases}$时。在本节中，我们将最后一项替换为L2范数，并最小化

$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \sqrt{\sum_{k=1}^K \beta_{j,k}^2}$$

以选择用于分类的相关变量。根据第2章的相同讨论，我们有

$$\frac{\partial L_0(\beta)}{\partial \beta_{j,k}} = - \sum_{i=1}^N x_{i,j} (y_{i,k} - \pi_{i,k})$$

$$\frac{\partial^2 L_0(\beta)}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'}$$

其中$\pi_{i,k} = \frac{\exp(x_i \beta^{(k)})}{\sum_{h=1}^K \exp(x_i \beta^{(h)})}$并且应用了(2.12)。因为$w_{i,k,k'}$是常数，从$\beta = \gamma$处的泰勒展开，我们推导出

$L_0(\beta) = L_0(\gamma) - \sum_{i=1}^N \sum_{j=1}^p x_{ij}(\beta_j - \gamma_j)(y_i - \pi_i) + \frac{1}{2} \sum_{i=1}^N \sum_{j=1}^p \sum_{j'=1}^p x_{i,j} x_{i,j'}(\beta_j - \gamma_j) W_i (\beta_{j'} - \gamma_{j'})^T$

其中$y_i = [y_{i,1}, \dots, y_{i,K}]^T$，$\pi_i = [\pi_{i,1}, \dots, \pi_{i,K}]^T$和$W_i = (w_{i,k,k'})$是$\beta = \gamma$处的常数。我们观察到Lipschitz常数至多为$t$，使得

$(\beta - \gamma) W_i (\beta - \gamma)^T \le t \|\beta - \gamma\|^2$

即$t := 2 \max_{i,k} \pi_{i,k}(1 - \pi_{i,k})$。事实上，通过从大小为$K$的对角矩阵（其元素为$2\pi_{i,k}(1 - \pi_{i,k})$（$k = 1, \dots, K$））中减去$W_i = (w_{i,k,k'})$得到的矩阵是$Q_i = (q_{i,k,k'})$，其中

$q_{i,k,k'} = \begin{cases} \pi_{i,k}(1 - \pi_{i,k'}), & k' = k \\ \pi_{i,k} \pi_{i,k'}, & k' \neq k \end{cases}$

并且对于每个$k = 1, \dots, K$，

$q_{i,k,k} = \pi_{i,k}(1 - \pi_{i,k}) = \pi_{i,k} \sum_{k' \neq k} \pi_{i,k'} = \sum_{k' \neq k} |q_{i,k,k'}|$

因此，根据命题3，矩阵$Q_i$是非负定的。

因此，根据(3.16)、(3.17)，为了最小化$L(\beta) = L_0(\beta) + \lambda \sum_{i=1}^p \|\beta_j\|_2$，其中$\|\beta_j\|_2 = \sqrt{\sum_{k=1}^K \beta_{j,k}^2}$，我们只需要最小化

$- \sum_{i=1}^N \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j)(y_i - \pi_i) + \frac{t}{2} \sum_{i=1}^N \left\| \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j) \right\|_2^2 + \lambda \sum_{j=1}^p \|\beta_j\|_2$

换句话说，最小化${}^4$

$\frac{1}{2} \sum_{i=1}^N \left\| \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j) - \frac{y_i - \pi_i}{t} \right\|_2^2 + \frac{\lambda}{t} \sum_{j=1}^p \|\beta_j\|_2$

如果我们将第一项对$\beta_j$求导，我们得到

${}^4$ 在(3.16)、(3.17)中假设$\beta, \gamma$是$\mathbb{R}^p$的元素并非本质。

$$\sum_{i=1}^{N} \left\{ x_{i,j}^2 (\beta_j - \gamma_j) + x_{i,j} \sum_{h \neq j} x_{i,h} (\beta_h - \gamma_h) - x_{i,j} \frac{y_i - \pi_i}{t} \right\} = \beta_j \sum_{i=1}^{N} x_{i,j}^2 - \sum_{i=1}^{N} x_{i,j} r_i^{(j)}$$

其中

$$r_i^{(j)} := \frac{y_i - \pi_i}{t} + \sum_{h=1}^{p} x_{i,h} \gamma_h - \sum_{h \neq j} x_{i,h} \beta_h . \tag{3.26}$$

因此，$\beta_j$可以表示为

$$\beta_j := \frac{1}{\sum_{i=1}^{N} x_{i,j}^2} \left( 1 - \frac{\lambda / t}{\| \sum_{i=1}^{N} x_{i,j} r_i^{(j)} \|_2} \right)_+ \sum_{i=1}^{N} x_{i,j} r_i^{(j)} . \tag{3.27}$$

我们假设在每一步中，一个参数从$\gamma_1, \dots, \gamma_p$更新到$\beta_1, \dots, \beta_p$，并构建如下过程：对$j = 1, \dots, p$重复(3.26)、(3.27)。

```r
gr.multi.lasso = function(X, y, lambda) {
  n = nrow(X); p = ncol(X); K = length(table(y))
  beta = matrix(1, p, K)
  gamma = matrix(0, p, K)
  Y = matrix(0, n, K); for (i in 1:n) Y[i, y[i]] = 1
  while (norm(beta - gamma, "F") > 10 ^ (-4)) {
    gamma = beta
    eta = X %*% beta
    P = exp(eta); for (i in 1:n) P[i, ] = P[i, ] / sum(P[i, ])
    t = 2 * max(P * (1 - P))
    R = (Y - P) / t
    for (j in 1:p) {
      r = R + as.matrix(X[, j]) %*% t(beta[j, ])
      M = t(X[, j]) %*% r
      beta[j, ] = sum(X[, j] ^ 2) ^ (-1) * max(1 - lambda / t / sqrt(sum(M ^ 2)), 0) * M
      R = r - as.matrix(X[, j]) %*% t(beta[j, ])
    }
  }
  return(beta)
}
```

示例 33 对于Fisher的鸢尾花数据集，我们绘制了$\beta$随$\lambda$变化的图（图3.7）。相同的颜色表示相同的变量，每个变量包含$K = 3$个系数。我们发现花萼长度起着重要作用。代码如下。

图 3.7 对于 Fisher 的鸢尾花数据，我们观察了系数随 λ 的变化（示例 33）。相同颜色表示相同变量，每个变量由 K = 3 个系数组成。我们发现花萼长度起着重要作用

![](img/e27da7dcc93efb526ee3284205ed4153_103_0.png)

```r
df = iris
X = cbind(df[[1]], df[[2]], df[[3]], df[[4]])
y = c(rep(1, 50), rep(2, 50), rep(3, 50))
lambda.seq = c(10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 125, 150)
m = length(lambda.seq); p = ncol(X); K = length(table(y))
alpha = array(dim = c(m, p, K))
for (i in 1:m) {
  res = gr.multi.lasso(X, y, lambda.seq[i])
  for (j in 1:p) {for (k in 1:K) alpha[i, j, k] = res[j, k]}
}
plot(0, xlim = c(0, 150), ylim = c(min(alpha), max(alpha)), type = "n",
     xlab = "lambda", ylab = "Coefficients", main = "Each lambda and its Coefficients")
for (j in 1:p) {for (k in 1:K) lines(lambda.seq, alpha[, j, k], col = j + 1)}
legend("topright", legend = c("Sepal Length", "Sepal Width", "Petal Length", "Petal Width"),
       lwd = 2, col = 2:5)
```

## 3.8 广义可加模型的组 Lasso

我们再次考虑示例 26。我们预先准备基函数 Φ_{j,k} : ℝ^p → ℝ (j = 1, ..., p_k, k = 1, ..., K)。从观测值 X ∈ ℝ^{N×p}, y ∈ ℝ^N 中，我们找到 θ_{j,k} (j = 1, ..., p_k)，使得残差 y - Σ_{h≠k} f_h(X) ∈ ℝ^N 与

$f_k(X; \theta_k) = \sum_{j=1}^{p_k} \theta_{j,k} \Phi_{j,k}(X)$

之间的平方误差最小，其中 $k = 1, \dots, K$。我们对 $k = 1, \dots, K$ 循环重复此过程直到收敛。以这种方式估计函数 $f$ 称为回拟合（backfitting）（Hastie-Tibshirani, 1990）。为了引入 Lasso，我们将其表述如下（Ravikumar et al., 2009）。对于 $\lambda > 0$，如果我们写

$L := \frac{1}{2} \|y - \sum_{k=1}^K f_k(X)\|^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$
$= \frac{1}{2} \sum_{i=1}^N \{y_i - \sum_{j=1}^{p_k} \sum_{k=1}^K \Phi_{j,k}(x_i)\theta_{j,k}\}^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$ (3.28)

并且 $z_{i,k} := [\Phi_{1,k}(x_i), \dots, \Phi_{p_k,k}(x_i)]$，那么 (3.28) 与 (3.1) 一致。

**示例 34** 从观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 中，我们将 $y_i$ 对 $f_1(x_i) + f_2(x_i)$ 进行回归。设定

$f_1(x; \alpha, \beta) = \alpha + \beta x$
$f_2(x; p, q, r) = p \cos x + q \cos 2x + r \cos 3x$

以及 $J = 2$, $p_1 = 2$, $p_2 = 3$，并从

$z_1 = \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}$, $z_2 = \begin{bmatrix} \cos x_1 & \cos 2x_1 & \cos 3x_1 \\ \vdots & \vdots & \vdots \\ \cos x_N & \cos 2x_N & \cos 3x_N \end{bmatrix}$,

![](img/e27da7dcc93efb526ee3284205ed4153_104_0.png)

**图 3.8** 将 $y = f(x)$ 表示为 $f_1(x)$ 和 $f_2(x)$ 输出之和。我们获得了每个 $\lambda$ 对应的 $1, x, \cos x, \cos 2x, \cos 3x$ 的系数（左图），并绘制了系数已获得的函数 $f_1(x)$ 和 $f_2(x)$（右图）

我们寻求获得 $\theta_1 = [\alpha, \beta]^T$, $\theta_2 = [p, q, r]^T$。

为此，我们编写了以下程序，并获得了如图 3.8 左图所示的系数。然后我们将函数 $f(x)$ 分解为 $f_1(x)$ 和 $f_2(x)$（图 3.8 右图）。

```r
#### Data Generation
n = 100; J = 2; x = rnorm(n); y = x + cos(x)
z[[1]] = cbind(rep(1, n), x)
z[[2]] = cbind(cos(x), cos(2 * x), cos(3 * x))
### Display the Change of the Coefficients
lambda = seq(1, 200, 5); m = length(lambda); beta = matrix(nrow = m, ncol = 5)
for (i in 1:m) {
  est = group.lasso(z, y, lambda[i])
  beta[i, ] = c(est[[1]][1], est[[1]][2], est[[2]][1], est[[2]][2], est[[2]][3])
}
y.max = max(beta); y.min = min(beta)
plot(lambda[1]:lambda[m], ylim = c(y.min, y.max),
     xlab = "lambda", ylab = "Coefficients", type = "n")
lines(lambda, beta[, 1], lty = 1, col = 2); lines(lambda, beta[, 2], lty = 2, col = 2)
lines(lambda, beta[, 3], lty = 1, col = 4); lines(lambda, beta[, 4], lty = 2, col = 4)
lines(lambda, beta[, 5], lty = 3, col = 4)
legend("topright", legend = c("1", "x", "cos x", "cos 2x", "cos 3x"),
       lwd = 1, lty = c(1, 2, 1, 2, 3), col = c(2, 2, 4, 4, 4))
segments(lambda[1], 0, lambda[m], 0)
i = 5 # lambda[5] is used
f.1 = function(x) beta[i, 1] + beta[i, 2] * x
f.2 = function(x) beta[i, 3] * cos(x) + beta[i, 4] * cos(2 * x) + beta[i, 5] * cos(3 * x)
f = function(x) f.1(x) + f.2(x)
curve(f.1(x), -5, 5, col = "red", ylab = "Function Value")
curve(f.2(x), -5, 5, col = "blue", add = TRUE)
curve(f(x), -5, 5, add = TRUE)
legend("topleft", legend = c("f = f.1 + f.2", "f.1", "f.2"),
       col = c(1, "red", "blue"), lwd = 1)
```

## 附录：命题证明

**命题 7** (Beck and Teboulle, 2009 [3]) *ISTA 生成的序列 $\{\beta_t\}$ 满足*
$$f(\beta_k) - f(\beta_*) \le \frac{L\|\beta_0 - \beta_*\|_2^2}{2k},$$
*其中 $\beta_*$ 是最优解。*

*证明：* 在证明命题 7 之前，我们先证明以下引理：

### 引理 1

$$f(x) - f(p(y)) \geq \frac{L}{2} \|p(y) - y\|^2 + L(y - x)^T(p(y) - y)$$

*引理 1 的证明*

我们注意到，一般来说，对于任意 $x, y \in \mathbb{R}^p$，我们有

$$f(x) \leq Q(x, y) \tag{3.29}$$

事实上，$g$ 是凸且可微的；根据泰勒定理，我们有

$$g(x) = g(y) + (x - y)^T \nabla g(y) + \frac{1}{2}(x - y)^T \nabla^2 g(y + \theta(x - y))(x - y) \leq g(y) + (y - x)^T \nabla g(y) + \frac{L}{2} \|x - y\|^2.$$

那么，$Q(x, y)$ 关于 $x$ 的次导数包含 0 的条件表示为

$$\nabla g(y) + L(p(y) - y) + \gamma(y) = 0, \tag{3.30}$$

其中 $\gamma(y)$ 是 $h(x)$ 在 $x = p(y)$ 处的次导数。根据 $g, h$ 的凸性，我们可以写成

$$g(x) \geq g(y) + (x - y)^T \nabla g(y)$$
$$h(x) \geq h(p(y)) + (x - p(y))^T \gamma(y).$$

由这些和 (3.30)，我们得到不等式

$$f(x) - Q(p(y), y) = g(x) + h(x) - Q(p(y), y)$$
$$\geq g(y) + (x - y)^T \nabla g(y) + h(p(y)) + (x - p(y))^T \gamma(y)$$
$$- \{g(y) + (p(y) - y)^T \nabla g(y) + \frac{L}{2} \|p(y) - y\|^2 + h(p(y))\}$$
$$= -\frac{L}{2} \|p(y) - y\|^2 + (x - p(y))^T (\nabla g(y) + \gamma(y))$$
$$= -\frac{L}{2} \|p(y) - y\|^2 + L(x - y + y - p(y))^T (y - p(y))$$
$$= \frac{L}{2} \|p(y) - y\|^2 + L(x - y)^T (y - p(y)). \tag{3.31}$$

因此，由 (3.29) 和 (3.31)，引理 1 得证。$\square$

*命题 7 的证明* 如果在引理 1 中代入 $x := \beta_*$, $y := \beta_t$，并利用 $p(\beta_t) = \beta_{t+1}$，我们有

$$\frac{2}{L}\{f(\beta_*) - f(\beta_{t+1})\} \geq \|\beta_{t+1} - \beta_t\|^2 + 2(\beta_t - \beta_*)^T(\beta_{t+1} - \beta_t)$$
$$= \langle \beta_{t+1} - \beta_t, \beta_{t+1} - \beta_t + 2(\beta_t - \beta_*) \rangle$$
$$= \langle (\beta_{t+1} - \beta_*) - (\beta_t - \beta_*), (\beta_{t+1} - \beta_*) + (\beta_t - \beta_*) \rangle$$
$$= \|\beta_* - \beta_{t+1}\|^2 - \|\beta_* - \beta_t\|^2,$$

其中 $\langle \cdot, \cdot \rangle$ 表示相关线性空间中的内积。如果对 $t = 0, 1, \ldots, k - 1$ 求和，我们有

$$\frac{2}{L}\{kf(\beta_*) - \sum_{t=0}^{k-1} f(\beta_{t+1})\} \geq \|\beta_* - \beta_k\|^2 - \|\beta_* - \beta_0\|^2. \tag{3.32}$$

接下来，如果在引理 1 中代入 $x := \beta_t$, $y := \beta_t$，那么我们有

$$\frac{2}{L}\{f(\beta_t) - f(\beta_{t+1})\} \geq \|\beta_t - \beta_{t+1}\|^2.$$

如果在两边乘以 $t$ 后对 $t = 0, 1, \ldots, k - 1$ 求和，我们有

$$\frac{2}{L} \sum_{t=0}^{k-1} t\{f(\beta_t) - f(\beta_{t+1})\} = \frac{2}{L} \sum_{t=0}^{k-1} \{tf(\beta_t) - (t+1)f(\beta_{t+1}) + f(\beta_{t+1})\}$$
$$= \frac{2}{L}\{-kf(\beta_k) + \sum_{t=0}^{k-1} f(\beta_{t+1})\} \geq \sum_{t=0}^{k-1} t\|\beta_t - \beta_{t+1}\|^2. \tag{3.33}$$

最后，将 (3.32) 和 (3.33) 的两边相加，我们得到

$$\frac{2k}{L}\{f(\beta_*) - f(\beta_k)\} \geq \|\beta_* - \beta_k\|^2 - \|\beta_* - \beta_0\|^2 + \sum_{t=0}^{k-1} t\|\beta_t - \beta_{t+1}\|^2$$
$$\geq -\|\beta_0 - \beta_*\|^2,$$

这证明了命题 7。$\square$

## 练习 35–46

34. 对于函数 $f(x, y) := \sqrt{x^2 + y^2}$，回答以下问题。

- (a) 求 $f(x, y)$ 在 $(x, y) \neq (0, 0)$ 处的次导数。
- (b) 设 $p \geq 2$。对于 $\beta \in \mathbb{R}^p$，当 $\beta \neq 0$ 时，对 L2 范数 $\|\beta\|_2$ 求导。
- (c) 两个变量的次导数定义为满足以下条件的集合 $(u, v) \in \mathbb{R}^2$

## 练习 35–46

101

$$f(x, y) \geq f(x_0, y_0) + u(x - x_0) + v(y - y_0) \quad (\text{参见}(3.4))$$

对于 $(x, y) \in \mathbb{R}^2$。求 $f(x, y)$ 在 $(x, y) = (0, 0)$ 处的次导数。

*提示* 令 $x = r \cos \theta$, $y = r \sin \theta$, $u = s \cos \phi$, 且 $v = s \sin \phi$ ($s \geq 0$, $0 \leq \phi < 2\pi$)。那么，对于所有 $r \geq 0$, $0 \leq \theta < 2\pi$，需要满足 $r \geq rs \cos(\theta - \phi)$。

35. 设 $X \in \mathbb{R}^{N \times p}$, $y \in \mathbb{R}^N$, 且 $\lambda > 0$。我们希望找到 $\beta \in \mathbb{R}^p$ 以最小化

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|\beta\|_2. \quad (\text{参见} (3.5))$$

(a) 证明 $\beta = 0$ 是解的必要且充分条件是 $\|X^T y\|_2 \leq \lambda$。

*提示* 如果我们取次导数，包含零的条件如下：

$$-X^T(y - X\beta) + \lambda \frac{\beta}{\|\beta\|_2} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix} \quad (\text{参见} (3.8))$$

将 $\beta = 0$ 代入方程。

(b) 证明如果 $\beta \neq 0$ 是一个解，那么 $\beta$ 满足

$$X^T X \beta = X^T y - \lambda \frac{\beta}{\|\beta\|_2}. \quad (\text{参见} (3.9))$$

36. 设 $\nu > 0$。给定 $\beta \in \mathbb{R}^p$ 的一个初始值，我们重复

$$\gamma := \beta + \nu X^T(y - X\beta) \quad (\text{参见} (3.10))$$

$$\beta = \left(1 - \frac{\nu \lambda}{\|\gamma\|_2}\right)_+ \gamma \quad (\text{参见} (3.11))$$

以获得练习 35 中 $\beta \in \mathbb{R}^p$ 的最优解，其中 $(u)_+ := \max\{0, u\}$。对于 $\nu$，我们选择 $X^T X$ 的最大特征值的倒数，并构建以下过程。填写空白并定义函数 $gr$。然后，使用后续过程检查该函数。

```r
gr = function(X, y, lambda) {
  nu = 1 / max(2 * eigen(t(X) %*% X)$values)
  p = ncol(X)
  beta = rep(1, p); beta.old = rep(0, p)
  while (max(abs(beta - beta.old)) > 0.001) {
    beta.old = beta
    gamma = ## 空白(1) ##
    beta = ## 空白(2) ##
  }
  return(beta)
}

### 数据生成
n = 100
p = 3
X = matrix(rnorm(n * p), ncol = p); beta = rnorm(p); epsilon = rnorm(n)
y = 0.1 * X %*% beta + epsilon
### 显示随 lambda 变化的系数
lambda = seq(1, 50, 0.5)
m = length(lambda)
beta = matrix(nrow = m, ncol = p)
for (i in 1:m) {
  est = gr(X, y, lambda[i])
  for (j in 1:p) beta[i, j] = est[j]
}
y.max = max(beta); y.min = min(beta)
plot(lambda[1]:lambda[m], ylim = c(y.min, y.max),
     xlab = "lambda", ylab = "系数", type = "n")
for (j in 1:p) lines(lambda, beta[, j], col = j + 1)
legend("topright", legend = paste("系数", 1:p), lwd = 2, col
       = 2:(p + 1))
segments(lambda[1], 0, lambda[m], 0)
```

37. 我们将常数 $L$ 视为 Lipschitz 常数，并满足

$$(x - y)^T \nabla^2 g(z)(x - y) \leq L \|x - y\|_2^2 \quad (\text{参见 } (3.15)) \qquad (3.34)$$

对于任意 $x, y, z \in \mathbb{R}^p$。证明当 $g(z) = \frac{1}{2} \|y - Xz\|^2$ 时，Lipschitz 常数至多是 $X^T X$ 的最大特征值。

38. 我们修改练习 46 (ISTA) 如下，以获得更好的性能 (FISTA)。
设 $\{\alpha_t\}$ 是一个序列，其中 $\alpha_1 = 1$ 且 $\alpha_{t+1} := (1 + \sqrt{1 + 4\alpha_t^2})/2$。我们生成 $\{\beta\}$ 和 $\{\gamma\}$，使得 $\beta_0 \in \mathbb{R}^p$, $\gamma_1 = \beta_0$, $\beta_t = p(\gamma_t)$

$$\gamma_{t+1} = \beta_t + \frac{\alpha_t - 1}{\alpha_{t+1}} (\beta_t - \beta_{t-1}) \qquad (\text{参见 } (3.20))$$

(迭代收缩阈值算法，ISTA)。

(a) 基于归纳法证明 $\alpha_t \geq (t + 1)/2$。
(b) 填写下面程序中的空白，用 fista 替换练习 36 中的函数 gr，并检查是否获得相同的执行结果。

```r
fista = function(X, y, lambda) {
  nu = 1 / max(2 * eigen(t(X) %*% X)$values)
  p = ncol(X)
  alpha = 1
  beta = rnorm(p); beta.old = rnorm(p)
  gamma = beta
  while (max(abs(beta - beta.old)) > 0.001) {
    print(beta)
    beta.old = beta
    w = ## 空白(1) ##
    beta = ## 空白(2) ##
    alpha.old = alpha
    alpha = (1 + sqrt(1 + 4 * alpha ^ 2)) / 2
    gamma = beta + (alpha.old - 1) / alpha * (beta - beta.old)
  }
  return(beta)
}
```

39. 为了比较 ISTA 和 FISTA 之间的效率，我们构建以下程序。填写空白，并执行过程以检查差异。

```r
### 数据生成
n = 100; p = 1 # p = 3
X = matrix(rnorm(n * p), ncol = p); beta = rnorm(p); epsilon = rnorm(n)
y = 0.1 * X %*% beta + epsilon
lambda = 0.01
nu = 1 / max(eigen(t(X) %*% X)$values)
p = ncol(X)
m = 10
### ISTA 的性能
beta = rep(1, p); beta.old = rep(0, p)
t = 0; val = matrix(0, m, p)
while (t < m) {
  t = t + 1; val[t, ] = beta
  beta.old = beta
  gamma = ## 空白(1) ##
  beta = ## 空白(2) ##
}
eval = array(dim = m)
val.final = val[m, ]; for (i in 1:m) eval[i] = norm(val[i, ] - val.final, "2")
plot(1:m, ylim = c(0, eval[1]), type = "n",
     xlab = "重复次数", ylab = "L2 误差", main = "ISTA 与 FISTA 的比较")
lines(eval, col = "blue")
### FISTA 的性能
beta = rep(1, p); beta.old = rep(0, p)
alpha = 1; gamma = beta
t = 0; val = matrix(0, m, p)
while (t < m) {
  t = t + 1; val[t, ] = beta
  beta.old = beta
  w = ## 空白(3) ##
  beta = ## 空白(4) ##
  alpha.old = alpha
  alpha = ## 空白(5) ##
  gamma = ## 空白(6) ##
}
val.final = val[m, ]; for (i in 1:m) eval[i] = norm(val[i, ] - val.final, "2")
lines(eval, col = "red")
legend("topright", c("FISTA", "ISTA"), lwd = 1, col = c("red", "blue"))
```

40. 我们考虑将单组的 group Lasso 过程扩展到 $K$ 组的情况，类似于坐标下降法的过程，以获得

$$\frac{1}{2} \sum_{i=1}^{N} \left(y_i - \sum_{k=1}^{J} z_{i,k} \theta_k\right)^2 + \lambda \sum_{k=1}^{K} \|\theta_k\|_2 \quad (\text{参见} (3.1)) \quad (3.35)$$

的解。

填写空白并构建 group Lasso。然后，为以下过程执行该函数以检查其行为。

```r
group.lasso = function(z, y, lambda = 0) {
    J = length(z)
    theta = list(); for (j in 1:J) theta[[j]] = rep(0, ncol(z[[j]]))
    for (m in 1:10) {
        for (j in 1:J) {
            r = y; for (k in 1:J) {if (k != j) r = r - ## 空白(1) ##}
            theta[[j]] = ## 空白(2) ##
        }
    }
    return(theta)
}

### 数据生成
N = 100; J = 2
u = rnorm(n); v = u + rnorm(n)
s = 0.1 * rnorm(n); t = 0.1 * s + rnorm(n); y = u + v + s + t + rnorm(n)
z = list(); z[[1]] = cbind(u, v); z[[2]] = cbind(s, t)
### 显示随 lambda 变化的系数
lambda = seq(1, 500, 10); m = length(lambda); beta = matrix(nrow = m, ncol = 4)
for (i in 1:m) {
    est = group.lasso(z, y, lambda[i])
    beta[i, ] = c(est[[1]][1], est[[1]][2], est[[2]][1], est[[2]][2])
}
y.max = max(beta); y.min = min(beta)
plot(lambda(1):lambda[m], ylim = c(y.min, y.max),
     xlab = "lambda", ylab = "系数", type = "n")
lines(lambda, beta[, 1], lty = 1, col = 2); lines(lambda, beta[, 2], lty = 2, col = 2)
lines(lambda, beta[, 3], lty = 1, col = 4); lines(lambda, beta[, 4], lty = 2, col = 4)
legend("topright", legend = c("组1", "组1", "组2", "组2"),
       lwd = 1, lty = c(1, 2), col = c(2, 2, 4, 4))
segments(lambda[1], 0, lambda[m], 0)
```

41. 为了在组内和组间都包含稀疏性，我们将公式 (3.35) 扩展为

$$\frac{1}{2} \sum_{i=1}^{N} \left(y_i - \sum_{k=1}^{K} z_{i,k} \theta_k\right)^2 + \lambda \sum_{k=1}^{K} ((1-\alpha)\|\theta_k\|_2 + \alpha\|\theta_k\|_1) \quad (0 < \alpha < 1) \quad (\text{参见} (3.21)) \quad (3.36)$$

(稀疏 group Lasso)。在普通 group Lasso 中，活跃组仅包含活跃变量，而在稀疏 group Lasso 中，它可能包含非活跃变量。换句话说，稀疏 group Lasso 扩展了 group Lasso，并允许活跃组包含非活跃变量。

## 3 组套索

(a) 证明 (3.36) 中除第二项外的最小值为

$$S_{\lambda\alpha}\left(\sum_{i=1}^N z_{i,k}r_{i,k}\right)$$

(b) 证明 $\theta_j = 0$ 为解的充要条件是

$$\lambda(1-\alpha) \ge \left\|S_{\lambda\alpha}\left(\sum_{i=1}^N z_{i,k}r_{i,k}\right)\right\|_2$$

(c) 证明普通组套索的更新公式

$$\beta \leftarrow \left(1 - \frac{\nu\lambda}{\|\gamma\|_2}\right)_+ \gamma$$ 在扩展设定下变为

$$\beta \leftarrow \left(1 - \frac{\nu\lambda(1-\alpha)}{\|S_{\lambda\alpha}(\gamma)\|_2}\right)_+ S_{\lambda\alpha}(\gamma)$$ (参见 (3.23))

42. 我们构建一个实现稀疏组套索的函数。填写空白处，并执行练习 40 中的步骤以检验其有效性。

```
1 sparse.group.lasso = function(z, y, lambda = 0, alpha = 0) {
2   J = length(z)
3   theta = list(); for (j in 1:J) theta[[j]] = rep(0, ncol(z[[j]]))
4   for (m in 1:10) {
5     for (j in 1:J) {
6       r = y; for (k in 1:J) {if (k != j) r = r - z[[k]] %*% theta[[k]]}
7       theta[[j]] = ## 空白(1) ##
8     }
9   }
10  return(theta)
11 }
12
13 sparse.gr = function(X, y, lambda, alpha = 0) {
14   nu = 1 / max(2 * eigen(t(X) %*% X)$values)
15   p = ncol(X)
16   beta = rnorm(p); beta.old = rnorm(p)
17   while (max(abs(beta - beta.old)) > 0.001) {
18     beta.old = beta
19     gamma = beta + nu * t(X) %*% (y - X %*% beta)
20     delta = ## 空白(2) ##
21     beta = ## 空白(3) ##
22   }
23   return(beta)
24 }
```

43. 我们考虑某些组重叠的情况。例如，组为 {1, 2, 3}, {3, 4, 5} 而非 {1, 2}, {3, 4}, {5}。我们准备变量 $\theta_1, \dots, \theta_K \in \mathbb{R}^p$，使得 $\mathbb{R}^p \ni \beta = \sum_{k=1}^K \theta_k$ (参见例 31)，并从数据 $X \in \mathbb{R}^{N \times p}$, $y \in \mathbb{R}^N$ 中找到使下式最小化的 $\beta$ 值

$$\frac{1}{2} \|y - X \sum_{k=1}^K \theta_k\|_2^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$$

我们将 $X \in \mathbb{R}^5$ 的前三列和后三列分别记为 $X_1 \in \mathbb{R}^3$ 和 $X_2 \in \mathbb{R}^3$，并令

$$\theta_1 = \begin{bmatrix} \beta_1 \\ \beta_2 \\ \beta_{3,1} \\ 0 \\ 0 \end{bmatrix}, \quad \theta_2 = \begin{bmatrix} 0 \\ 0 \\ \beta_{3,2} \\ \beta_4 \\ \beta_5 \end{bmatrix} \quad (\beta_3 = \beta_{3,1} + \beta_{3,2}).$$

用 $\theta_1, \theta_2, X_1$, $X_2, y, \lambda$ 分别表示与 $\theta_1 = 0$, $\theta_2 = 0$ 等价的条件。

提示 对要最小化的方程关于 $\beta_1, \beta_2, \beta_{3,1}, \beta_{3,2}, \beta_4, \beta_5$ 求导。

44. 从观测值 $X \in \mathbb{R}^{N \times p}$, $\beta \in \mathbb{R}^{p \times K}$ 和 $y \in \mathbb{R}^{N \times K}$ 中，我们找到使下式最小化的 $\beta \in \mathbb{R}^{p \times K}$

$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \|\beta_j\|_2$$

其中

$$L_0(\beta) := \frac{1}{2} \sum_{i=1}^N \sum_{k=1}^K (y_{i,k} - \sum_{j=1}^p x_{i,j} \beta_{j,k})^2.$$

证明

$$\hat{\beta}_j = \frac{1}{\sum_{i=1}^N x_{i,j}^2} \left( 1 - \frac{\lambda}{\| \sum_{i=1}^N x_{i,j} r_i^{(j)} \|_2} \right)_+ \sum_{i=1}^N x_{i,j} r_i^{(j)}$$

是解。

45. 从观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 中，我们用 $f_1(x_i) + f_2(x_i)$ 回归 $y_i$。令

$$f_1(x; \alpha, \beta) = \alpha + \beta x$$
$$f_2(x; p, q, r) = p \cos x + q \cos 2x + r \cos 3x$$

且 $J = 2$, $p_1 = 2$, $p_2 = 3$。为此，我们从下式得到 $\theta_1 = [\alpha, \beta]^T$, $\theta_2 = [p, q, r]^T$

$$z_1 = \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}, \quad z_2 = \begin{bmatrix} \cos x_1 & \cos 2x_1 & \cos 3x_1 \\ \vdots & \vdots & \vdots \\ \cos x_N & \cos 2x_N & \cos 3x_N \end{bmatrix}.$$

填写空白处，并执行该步骤。

```
1  ## 数据生成
2  n = 100; J = 2; x = rnorm(n); y = x + cos(x)
3  z[[1]] = cbind(rep(1, n), x)
4  z[[2]] = cbind(## 空白(1) ##)
5  ## 显示随 lambda 变化的系数
6  lambda = seq(1, 200, 5); m = length(lambda); beta = matrix(nrow = m,
7      ncol = 5)
8  for (i in 1:m) {
9      est = ## 空白(2) ##
10     beta[i, ] = c(est[[1]][1], est[[1]][2], est[[2]][1], est[[2]][2],
11         est[[2]][3])
12 }
13 y.max = max(beta); y.min = min(beta)
14 plot(lambda[1]:lambda[m], ylim = c(y.min, y.max),
15     xlab = "lambda", ylab = "系数", type = "n")
16 lines(lambda, beta[, 1], lty = 1, col = 2); lines(lambda, beta[, 2],
17     lty = 2, col = 2)
18 lines(lambda, beta[, 3], lty = 1, col = 4); lines(lambda, beta[, 4],
19     lty = 2, col = 4)
20 lines(lambda, beta[, 5], lty = 3, col = 4)
21 legend("topright", legend = c("1", "x", "cos x", "cos 2x", "cos 3x"),
22     lwd = 1, lty = c(1, 2, 1, 2, 3), col = c(2, 2, 4, 4, 4))
23 segments(lambda[1], 0, lambda[m], 0)
24
25 i = 5  # 使用 lambda[5] 的值
26 f.1 = function(x) beta[i, 1] + beta[i, 2] * x
27 f.2 = function(x) beta[i, 3] * cos(x) + beta[i, 4] * cos(2 * x) +
28     beta[i, 5] * cos(3 * x)
29 f = function(x) f.1(x) + f.2(x)
30 curve(f.1(x), -5, 5, col = "red", ylab = "函数值")
31 curve(f.2(x), -5, 5, col = "blue", add = TRUE)
32 curve(f(x), -5, 5, add = TRUE)
33 legend("topleft", legend = c("f = f.1 + f.2", "f.1", "f.2"),
34     col = c(1, "red", "blue"), lwd = 1)
```

46. 以下函数 `gr.multi.lasso` 估计具有多个值的逻辑回归的系数。填写空白处，并检查该步骤是否运行。

```
1  gr.multi.lasso = function(X, y, lambda) {
2      n = nrow(X); p = ncol(X); K = length(table(y))
3      beta = matrix(1, p, K)
4      gamma = matrix(0, p, K)
5      Y = matrix(0, n, K); for (i in 1:n) Y[i, y[i]] = 1
6      while (norm(beta - gamma, "F") > 10 ^ (-4)) {
7          gamma = beta
8          eta = X %*% beta
9          P = ## 空白(1) ##
10         t = 2 * max(P * (1 - P))
11         R = (Y - P) / t
12         for (j in 1:p) {
13           r = R + as.matrix(X[, j]) %*% t(beta[j, ])
14           M = ## 空白(2) ##
15           beta[j, ] = sum(X[, j] ^ 2) ^ (-1) *
16             max(1 - lambda / t / sqrt(sum(M ^ 2)), 0) * M
17           R = r - as.matrix(X[, j]) %*% t(beta[j, ])
18         }
19     }
20     return(beta)
21 }
22 ## 执行步骤
23 df = iris
24 X = cbind(df[[1]], df[[2]], df[[3]], df[[4]])
25 y = c(rep(1, 50), rep(2, 50), rep(3, 50))
26 lambda.seq = c(10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 125, 150)
27 m = length(lambda.seq); p = ncol(X); K = length(table(y))
28 alpha = array(dim = c(m, p, K))
29 for (i in 1:m) {
30   res = gr.multi.lasso(X, y, lambda.seq[i])
31   for (j in 1:p) {for (k in 1:K) alpha[i, j, k] = res[j, k]}
32 }
33 plot(0, xlim = c(0, 150), ylim = c(min(alpha), max(alpha)), type = "n",
34      xlab = "lambda", ylab = "系数", main = "随 lambda 变化的系数")
35 for (j in 1:p) {for (k in 1:K) lines(lambda.seq, alpha[, j, k], col =
36      j + 1)}
37 legend("topright", legend = c("花萼长度", "花萼宽度", "花瓣
38      长度", "花瓣宽度"),
39      lwd = 2, col = 2:5)
```

# 第 4 章
## 融合套索

融合套索是寻找使下式最小化的 $\theta_1, \dots, \theta_N$ 的问题

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=1}^{N-1} |\theta_i - \theta_{i+1}| \quad (4.1)$$

给定观测值 $y_1, \dots, y_N$ 和常数 $\lambda > 0$。
输出 $\theta_1, \dots, \theta_N$ 分别接近 $y_1, \dots, y_N$，并且如果 $y_i, y_{i+1}$ 的值接近，则 $\theta_i, \theta_{i+1}$ 共享相同的值（图 4.1）。那么，对于 $i = 1, \dots, N - 1$，$\lambda > 0$ 的值越大，对 $\theta_i \neq \theta_{i+1}$ 的惩罚就越大，这意味着 $\theta_i = \theta_{i+1}$ 的可能性更大；特别是，$y_i, y_{i+1}$ 接近。如果 $\lambda$ 无限大，我们有 $\theta_1 = \dots = \theta_N$。我们将公式扩展到寻找使下式最小化的 $\theta_1, \dots, \theta_N$

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \mu \sum_{i=1}^N |\theta_i| + \lambda \sum_{i=1}^{N-1} |\theta_i - \theta_{i+1}| \quad (4.2)$$

给定 $\mu, \lambda \ge 0$（稀疏融合套索）。扩展设定同时惩罚 $\theta_i$ 的大小以及差值 $\theta_i - \theta_{i+1}$。另一个扩展是观测值 $y_1, \dots, y_N$ 可能处于 $p \ge 1$ 维空间，其中差值 $\theta_i - \theta_{i+1}$ 通过（$p$ 维）L2 范数评估。

### 4.1 融合套索的应用

在查看融合套索过程的内部之前，我们概述了 CRAN 包 `genlasso` [2] 在各种数据上的应用。

## 4 融合Lasso

图 4.1 融合Lasso。如果维度为一，相邻观测值 $y_i$ 彼此接近，并且它们共享相同的 $\theta_i$，例如上图中的 $\{y_2, y_3, y_4\}$ 和 $\{y_5, y_6\}$。

![](img/e27da7dcc93efb526ee3284205ed4153_117_0.png)

**示例 35** 我们通过融合Lasso分析比较基因组杂交（CGH）数据。
https://web.stanford.edu/~hastie/StatLearnSparsity_files/DATA/cgh.html
CGH是一种分子细胞遗传学方法，用于分析测试样本DNA相对于参考样本（无需培养细胞）的拷贝数变异（CNVs）。我们对 $\lambda = 0.1, 1, 10, 100$ 进行了CNVs平滑处理（图 4.2）。

```r
library(genlasso)
df = read.table("cgh.txt"); y = df[[1]]; N = length(y)
out = fusedlasso1d(y)
plot(out, lambda = 0.1, xlab = "gene #", ylab = "Copy Number Variation",
     main = "gene # 1-1000")
```

对于多维情况，令 $V = \{1, 2, \dots, N\}$ 和 $E$（$\{(i, j) \mid i, j \in V, i \neq j\}$ 的子集）分别为顶点集和边集，并假设 $y_i$ 位于顶点 $i$。我们将融合Lasso问题表述为最小化以下量：

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{\{i,j\} \in E} |\theta_i - \theta_j| \quad (4.3)$$

其中给定 $\lambda \geq 0$。我们考虑一对 $i, j \in V$ 且 $\{i, j\} \in E$ 是否通过融合Lasso过程连接。如果边在一维中连接，则是原始的融合Lasso（图 4.3）。

**示例 36** 对于2020年在日本传播的新型冠状病毒，展示了截至2020年6月9日各县的感染人数。首先，考虑当各县彼此相邻时融合Lasso的连通性。对于 $\lambda = 50$，我们观察到感染人数的差异，但对于 $\lambda = 150$ 或更高，仅强调了疫情蔓延的地区，如东京和北海道。在程序中，从邻接矩阵（如果县 $i, j$ 相邻则为1，否则为0）开始，列数为47，并在每一行生成一个具有相邻边数量的矩阵 $D$，其中相邻县之一的值为1，另一个的值为 $-1$（多维融合Lasso在第4.4节详细描述）。

由tikzDevice版本0.12.3于2020-07-30 08:29:56创建

基因# 1-1000

![](img/e27da7dcc93efb526ee3284205ed4153_118_0.png)

λ = 0.1

![](img/e27da7dcc93efb526ee3284205ed4153_118_1.png)

λ = 1

![](img/e27da7dcc93efb526ee3284205ed4153_118_2.png)

λ = 10

![](img/e27da7dcc93efb526ee3284205ed4153_118_3.png)

图 4.2 示例 35 的执行。应用融合Lasso，我们使CGH数据平滑。对于第一张图，我们绘制了所有基因的CGH平滑曲线，对于其下方的三张图，我们绘制了前五十个基因在 λ = 0.1, 1, 10 时的平滑曲线。我们观察到，λ 越大，生成的线越平滑（越不敏感）。

![](img/e27da7dcc93efb526ee3284205ed4153_119_0.png)

**图 4.3** 示例 36 的执行。以颜色显示了2020年截至6月9日的新型冠状病毒感染人数。当 λ = 150（右）时，可以观察到少数地区之间的差异，例如东京和北海道，这些地区在4月宣布的紧急状态持续时间比其他县更长。然而，当 λ = 50（左）时，可以观察到较小的差异。

```r
library(genlasso)
library(NipponMap)
mat = read.table("adj.txt")
mat = as.matrix(mat)           ## 日本47个县的邻接矩阵
y = read.table("2020_6_9.txt")
y = as.numeric(y[[1]])         ## 47个县各自的冠状病毒感染人数

k = 0; u = NULL; v = NULL
for (i in 1:46) for (j in (i + 1):47) if (mat[i, j] == 1) {
    k = k + 1; u = c(u, i); v = c(v, j)
}
m = length(u)
D = matrix(0, m, 47)
for (k in 1:m) {D[k, u[k]] = 1; D[k, v[k]] = -1}
res = fusedlasso(y, D = D)
z = coef(res, lambda = 50)$beta   # lambda = 150
cc = round((10 - log(z)) * 2 - 1)
cols = NULL
for (k in 1:47) cols = c(cols, heat.colors(12)[cc[k]])  ## 47个县各自的颜色
JapanPrefMap(col = cols, main = "lambda = 50")  ## 绘制日本地图的函数
```

**示例 37** 融合Lasso不仅可以显示变量相邻之间的差异，还可以显示二阶差分 $\theta_i - 2\theta_{i+1} + \theta_{i+2}$、三阶差分 $\theta_i - 3\theta_{i+1} + 3\theta_{i+2} - \theta_{i+3}$ 等。可以在多个层次引入差分，这称为趋势滤波。

## 4.1 融合Lasso的应用

![](img/e27da7dcc93efb526ee3284205ed4153_120_0.png)

![](img/e27da7dcc93efb526ee3284205ed4153_120_1.png)

![](img/e27da7dcc93efb526ee3284205ed4153_120_2.png)

![](img/e27da7dcc93efb526ee3284205ed4153_120_3.png)

图 4.4 示例 37 的执行（趋势滤波过程的输出），其中阶数 k 越高，曲线的自由度越多，曲线越容易跟随数据。

使用 `genlasso` 准备的函数 `trendfilter`，我们通过阶数 k = 1, 2, 3, 4 的趋势滤波对添加了噪声的 sin θ, 0 ≤ θ ≤ 2π 数据进行平滑处理。此输出如图 4.4 所示。

```r
library(genlasso)
n = 50; y = sin(1:n / n * 2 * pi) + rnorm(n)  ## 数据生成
out = trendfilter(y, ord = 3); k = 1  # k = 2, 3, 4
plot(out, lambda = k, main = paste("k = ", k))
```

## 4.2 通过动态规划求解融合Lasso

有几种方法可以解决融合Lasso问题。
我们考虑基于动态规划的解法（N. Johnson, 2013）[14]。
为了找到最小化 (4.1) 的 $\theta_1, \dots, \theta_N$，我们获得关于 $\theta_1$ 的条件，使得最优的 $\theta_2, \dots, \theta_N$ 被获得。在这种情况下，我们需要最小化

$$h_1(\theta_1, \theta_2) := \frac{1}{2}(y_1 - \theta_1)^2 + \lambda|\theta_2 - \theta_1|$$

但 $\theta_2$ 仍然存在。那么，当 $\theta_2$ 的值已知时，$\theta_1$ 的值为

$$\hat{\theta}_1(\theta_2) = \begin{cases} y_1 - \lambda, & y_1 > \theta_2 + \lambda \\ \theta_2, & |y_1 - \theta_2| \le \lambda \\ y_1 + \lambda, & y_1 < \theta_2 - \lambda \end{cases}$$

关于 $\theta_2$ 的最优条件是最小化

$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \theta_1| + \lambda|\theta_3 - \theta_2|$$

然后，变量 $\theta_1, \theta_3$ 仍然存在，但如果我们用 $\hat{\theta}_1(\theta_2)$ 替换 $\theta_1$，那么当我们知道 $\theta_3$ 时，$\theta_2$ 的值，即最小化

$$h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3) := \frac{1}{2}(y_1 - \hat{\theta}_1(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \hat{\theta}_1(\theta_2)| + \lambda|\theta_3 - \theta_2|$$

的 $\hat{\theta}_2(\theta_3)$ 可以表示为 $\theta_3$ 的函数。
由于 $\hat{\theta}_1(\theta_2)$ 可以通过 $\theta_3$ 的函数 $\hat{\theta}_2(\theta_3)$ 表示，我们将其写为 $\hat{\theta}_1(\theta_3)$。如果我们继续这个过程，那么 $\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N)$ 将作为 $\theta_N$ 的函数被获得。
如果我们将它们代入 (4.1)，那么问题就简化为最小化

$$h_N(\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N), \theta_N, \theta_N)$$
$$:= \frac{1}{2} \sum_{i=1}^{N-1} (y_i - \hat{\theta}_i(\theta_N))^2 + \frac{1}{2}(y_N - \theta_N)^2 + \lambda \sum_{i=1}^{N-2} |\hat{\theta}_i(\theta_N) - \hat{\theta}_{i+1}(\theta_N)| + \lambda|\hat{\theta}_{N-1}(\theta_N) - \theta_N|$$

关于 $\theta_N$。假设我们成功获得了 (4.4) 的最优解 $\theta_N = \theta_N^*$。那么，从 $\theta_N^*$ 的值可以得到 $\theta_{N-1}^* := \hat{\theta}_{N-1}(\theta_N^*)$，从 $\theta_{N-1}^*$ 可以得到 $\theta_{N-2}^* = \hat{\theta}_{N-2}(\theta_{N-1}^*)$，依此类推，以获得最小化 (4.1) 的 $\theta_1^*, \dots, \theta_N^*$。我们推迟向前求解关于 $\theta_1, \dots, \theta_{N-1}$ 的方程，而是在获得解 $\theta_N = \theta_N^*$ 之后，首先向后求解 $\theta_{N-1} = \theta_{N-1}^*, \dots, \theta_1 = \theta_1^*$。这种通用策略称为动态规划。

## 4.2 通过动态规划求解融合 Lasso

除了 $i = 1$ 的情况外，似乎不容易找到函数 $\hat{\theta}_i(\theta_{i+1})$。然而，存在 $L_i, U_i, i = 1, \dots, N - 1$ 使得

$$\hat{\theta}_i(\theta_{i+1}) = \begin{cases} L_i, & \theta_{i+1} < L_i \\ \theta_{i+1}, & L_i \le \theta_{i+1} \le U_i \\ U_i, & U_i < \theta_{i+1} \end{cases}$$

在实际过程中，我们以逆向方式找到 $\theta_N$ 的最优值 $\theta_N^*$ 以及剩余的 $\theta_i^* = \hat{\theta}_i(\theta_{i+1}^*), i = N - 1, \dots, 1$。详情请参见附录。根据该过程，我们有以下命题。

**命题 10** (N. Johnson, 2013 [14]) *通过动态规划计算融合 Lasso 的算法在 $O(N)$ 时间内完成。*

基于上述讨论，我们构建一个计算融合 Lasso 的函数。

```r
clean = function(z) {
  m = length(z)
  j = 2; while (z[1] >= z[j] && j < m) j = j + 1
  k = m - 1; while (z[m] <= z[k] && k > 1) k = k - 1
  if (j > k) return(z[c(1, m)]) else return(z[c(1, j:k, m)])
}

fused = function(y, lambda = lambda) {
  if (lambda == 0) return(y)
  n = length(y)
  L = array(dim = n - 1)
  U = array(dim = n - 1)
  G = function(i, theta) {
    if (i == 1) theta - y[1]
    else G(i - 1, theta) * (theta > L[i - 1] && theta < U[i - 1]) +
      lambda * (theta >= U[i - 1]) - lambda * (theta <= L[i - 1]) + theta -
      y[i]
  }
  theta = array(dim = n)
  L[1] = y[1] - lambda; U[1] = y[1] + lambda; z = c(L[1], U[1])
  if (n > 2) for (i in 2:(n - 1)) {
    z = c(y[i] - 2 * lambda, z, y[i] + 2 * lambda); z = clean(z)
    m = length(z)
    j = 1; while (G(i, z[j]) + lambda <= 0) j = j + 1
    if (j == 1) {L[i] = z[m]; j = 2}
    else L[i] = z[j - 1] - (z[j] - z[j - 1]) * (G(i, z[j - 1]) + lambda) /
      (-G(i, z[j - 1]) + G(i, z[j]))
    k = m; while (G(i, z[k]) - lambda >= 0) k = k - 1
    if (k == m) {U[i] = z[1]; k = m - 1}
    else U[i] = z[k] - (z[k + 1] - z[k]) * (G(i, z[k]) - lambda) /
      (-G(i, z[k]) + G(i, z[k + 1]))
    z = c(L[i], z[j:k], U[i])
  }
  z = c(y[n] - lambda, z, y[n] + lambda); z = clean(z)
  m = length(z)
  j = 1; while (G(n, z[j]) <= 0 && j < m) j = j + 1
  if (j == 1) theta[n] = z[1]
  else theta[n] = z[j - 1] - (z[j] - z[j - 1]) * G(n, z[j - 1]) / (-G(n, z[j - 1]) + G(n, z[j]))
  for (i in n:2) {
    if (theta[i] < L[i - 1]) theta[i - 1] = L[i - 1]
    if (L[i - 1] <= theta[i] && theta[i] <= U[i - 1]) theta[i - 1] = theta[i]
    if (theta[i] > U[i - 1]) theta[i - 1] = U[i - 1]
  }
  return(theta)
}
```

我们还考虑最小化 (4.2) 而非 (4.1)（稀疏融合 Lasso），这不仅平滑了相邻数据，还对 $\theta_1, \dots, \theta_N$ 进行正则化以抑制其大小。

实际上，我们通常考虑 $\mu = 0$ 下的融合 Lasso。尽管这很大，因为我们不关心 $\theta = [\theta_1, \dots, \theta_N]$ 的大小，但我们有另一个合理的动机：扩展设置下的解可以从非扩展设置下的解获得。

> **命题 11** (Friedman et al., 2007 [10]) *设 $\theta(0)$ 是 $\mu = 0$ 下的解 $\theta \in \mathbb{R}^N$。那么，$\mu > 0$ 下的解 $\theta = \theta(\mu)$ 由 $\mathcal{S}_{\mu}^N(\theta(0))$ 给出，其中 $\mathcal{S}_{\mu}^N : \mathbb{R}^N \to \mathbb{R}^N$ 的第 $i = 1, \dots, N$ 个元素是 $\mathcal{S}_{\mu}(z_i)$，对于 $z = [z_1, \dots, z_N]^T$（参见 (1.11)）。*

证明请参见附录。

## 4.3 LARS

为了理解下一节介绍的 Lasso 对偶算法，考虑一种称为 LARS（最小角回归；B. Efron et al., 2004 [9]）的稀疏估计处理方法。LARS 是一种稀疏估计算法，执行与 Lasso 相同的处理，但由于其计算量对于变量数 $p$ 是 $O(p^2)$，因此实践中通常使用 Lasso。然而，LARS 执行类似于 Lasso 的处理，易于理论分析，并且据说富有启发性。

在线性 Lasso 中，我们确定最大的 $\lambda$，使得至少一个系数非零。那么，这样的 $\lambda$ 是变量 $j$ 的 $\langle x^{(j)}, y \rangle$ 的最大绝对值 $\lambda_0$，如果平方损失 $\|y - X\beta\|^2$（第一项）未除以 $N$，其中 $x^{(j)}$ 是 $X \in \mathbb{R}^{N \times p}$ 的第 $j$ 列，$y \in \mathbb{R}^N$。

LARS 定义了一个分段线性向量 $\beta(\lambda)$（图 4.5）：假设我们已经获得了 $\lambda_0, \lambda_1, \lambda_{k-1}, \beta_0 = 0, \beta_1, \beta_{k-1}$，以及 $\mathcal{S} = \{j_1, \dots, j_{k-1}\}$，对于 $k \ge 1$。那么，

1. 定义 $\Delta_{k-1}$，使得前 $k$ 个非零，其余 $p - k$ 个为零。
2. 定义

$$\beta(\lambda) = \beta_{k-1} + (\lambda_{k-1} - \lambda)\Delta_{k-1} .$$ (4.5)

以及

$$r(\lambda) = y - X\beta(\lambda)$$ (4.6)

对于 $\lambda \le \lambda_{k-1}$。

3. 寻找最大的 $\lambda_k \le \lambda_{k-1}$ 和 $j_k \notin S$，使得 $\langle x^{(j_k)}, r(\lambda_k) \rangle$ 的绝对值为 $\lambda_k$，并将 $j_k$ 加入活动集 $S$。

4. 将 $\beta(\lambda)$ 和 $r(\lambda)$ 的范围限制为 $\lambda_k \le \lambda$，并定义 $\beta_k := \beta(\lambda_k)$。

注意，对于第三步，如果我们定义 $u_j := \langle x_j, r_{k-1} - \lambda_{k-1}X\Delta_{k-1} \rangle$ 和 $v_j := \langle x_j, X\Delta_{k-1} \rangle$，其中 $r_{k-1} := y - X\beta_{k-1}$，我们选择 $j \notin S$ 中最大的 $t_j := u_j / (v_j \pm 1)$ 作为 $\lambda_k$。

如果我们选择

$$\Delta_{k-1} := [(X_S^T X_S)^{-1} X_S^T r_{k-1} / \lambda_{k-1}; 0],$$

那么对于 $\lambda \le \lambda_k$，我们有 $\langle x^{(j_k)}, y \rangle = \lambda$，对于 $k = 0, 1, \dots, p - 1$，其中 $X_S \in \mathbb{R}^{N \times k}$ 是由 $j \in S$ 的 $x^{(j)}$ 组成的 $X$ 的子矩阵。

事实上，从 (4.6) 可知，如果我们定义 $H_S := X_S(X_S^T X_S)^{-1} X_S^T$，那么我们有

$$r(\lambda) = r_k - (1 - \lambda/\lambda_{k-1}) H_S r_k = (I - H_S) r_k + \lambda/\lambda_{k-1} H_S r_k.$$

成立。此外，从 $\langle x^{(j)}, r_k \rangle = \pm \lambda_k$ 和 $(x^{(j)})^T H_S = (H_S x^{(j)})^T = (x^{(j)})^T$，我们有

$$\langle x^{(j)}, r(\lambda) \rangle = \langle x^{(j)}, (I - H_S) r_k + \lambda/\lambda_k H_S r_k \rangle = 0 + \lambda/\lambda_k \langle x^{(j)}, r_k \rangle = \pm \lambda.$$

换句话说，在 LARS 中，一旦一个变量加入活动集，它们就共享相同的关系 $\langle x^{(j)}, r(\lambda) \rangle = \pm \lambda$，直到 $\lambda = 0$。

例如，在 R 语言中，我们可以构建以下过程。

```r
lars = function(X, y) {
  X = as.matrix(X); n = nrow(X); p = ncol(X); X.bar = array(dim = p)
  for (j in 1:p) {X.bar[j] = mean(X[, j]); X[, j] = X[, j] - X.bar[j]}
  y.bar = mean(y); y = y - y.bar
  scale = array(dim = p)
  for (j in 1:p) {scale[j] = sqrt(sum(X[, j] ^ 2) / n); X[, j] = X[, j] /
    scale[j]}
  beta = matrix(0, p + 1, p); lambda = rep(0, p + 1)
  for (i in 1:p) {
    lam = abs(sum(X[, i] * y))
    if (lam > lambda[1]) {i.max = i; lambda[1] = lam}
  }
  r = y; index = i.max; Delta = rep(0, p)
  for (k in 2:p) {
    Delta[index] = solve(t(X[, index]) %*% X[, index]) %*%
      t(X[, index]) %*% r / lambda[k - 1]
    u = t(X[, -index]) %*% (r - lambda[k - 1] * X %*% Delta)
    v = -t(X[, -index]) %*% (X %*% Delta)
    t = u / (v + 1)
    for (i in 1:(p - k + 1)) if (t[i] > lambda[k]) {lambda[k] = t[i]; i.max
      = i}
    t = u / (v - 1)
    for (i in 1:(p - k + 1)) if (t[i] > lambda[k]) {lambda[k] = t[i]; i.max
      = i}
    j = setdiff(1:p, index)[i.max]
    index = c(index, j)
    beta[k, ] = beta[k - 1, ] + (lambda[k - 1] - lambda[k]) * Delta
    r = y - X %*% beta[k, ]
  }
  for (k in 1:(p + 1)) for (j in 1:p) {beta[k, j] = beta[k, j] / scale[j]}
  return(list(beta = beta, lambda = lambda))
}
```

**示例 38** 我们将 LARS 应用于第 1 章中应用 Lasso 的美国犯罪数据。尽管 $\lambda$ 的尺度不同，但它们具有相似的形状（图 4.6）。该图通过上述函数和以下过程显示。

```r
df = read.table("crime.txt"); X = as.matrix(df[, 3:7]); y = df[, 1]
res = lars(X, y)
beta = res$beta; lambda = res$lambda
p = ncol(beta)
plot(0:8000, ylim = c(-7.5, 15), type = "n",
    xlab = "lambda", ylab = "beta", main = "LARS (USA Crime Data)")
abline(h = 0)
for (j in 1:p) lines(lambda[1:(p)], beta[1:(p), j], col = j)
legend("topright",
    legend = c("Annual Police Funding in $/Resident", "25 yrs.+ with 4
    yrs. of High School",
                "16 to 19 yrs. not in High School ...",
                "18 to 24 yrs. in College",
                "25 yrs.+ in College"),
    col = 1:p, lwd = 2, cex = .8)
```

在五个关系中，前三个对任何概率模型都成立。第四个对于高斯分布根据命题 16 成立。我们仅证明最后一个关系对于高斯分布成立。如果 $k \in A$ 或 $k \in B$，则该关系显然成立。如果 $X_A \perp\!\!\!\perp X_k|C$ 和 $X_B \perp\!\!\!\perp X_k|C$ 都不成立，则与 $X_A \perp\!\!\!\perp X_B|X_C$ 矛盾，因为分布是高斯分布。

### LARS（美国犯罪数据）

![](img/e27da7dcc93efb526ee3284205ed4153_126_0.png)

图 4.6 我们将 LARS 应用于美国犯罪数据，并观察到它们具有相似的形状

## 4.4 对偶 Lasso 问题与广义 Lasso

在本节中，我们以不同于基于动态规划的方法来求解融合 Lasso。尽管该方法对 $N$ 个观测值需要 $O(N^2)$ 的时间，但它可以解决更一般的融合 Lasso 问题。首先，我们引入对偶 Lasso 问题的概念 [29]。

**例 39** 给定观测值 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及参数 $\lambda > 0$，我们寻找使下式最小化的 $\beta \in \mathbb{R}^p$

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\beta\|_1 \quad (4.7)$$

（线性回归 Lasso），其中第一项没有除以 $N$（可以认为 $N$ 包含在 $\lambda$ 中），这是最小化

$$\frac{1}{2}\|r\|_2^2 + \lambda\|\beta\|_1$$

其中 $r := y - X\beta$。此外，如果我们把 $\alpha \in \mathbb{R}^N$ 视为拉格朗日系数向量，该问题就简化为最小化

$L(\beta, r, \alpha) := \frac{1}{2}\|r\|_2^2 + \lambda\|\beta\|_1 - \alpha^T(r - y + X\beta)$

关于 $\beta, r$。因此，如果我们关于 $\beta, r$ 最小化它，我们有

$\min_{\beta \in \mathbb{R}^p} \{-\alpha^T X\beta + \lambda\|\beta\|_1\} = \begin{cases} 0, & \|X^T\alpha\|_\infty \le \lambda \\ -\infty, & \text{otherwise} \end{cases}$

$\min_r \left\{ \frac{1}{2}\|r\|_2^2 - \alpha^T r \right\} = -\frac{1}{2}\alpha^T\alpha$

其中 $\|X^T\alpha\|_\infty$ 是 $|x_j^T\alpha|$ 的最大值，$x_j$ 是 $X$ 的第 $j$ 列。因此，关于 $\beta, r$ 最小化 (4.7) 与在 $\|X^T\alpha\|_\infty \le \lambda$ 的约束下，关于 $\alpha \in \mathbb{R}^N$ 最大化

$\frac{1}{2}\{\|y\|_2^2 - \|y - \alpha\|_2^2\}$

即最小化 $\frac{1}{2}\|y - \alpha\|_2^2$，是等价的。在下文中，前者和后者分别被称为原问题和对偶问题。这个对偶问题涉及选择 $\alpha$ 值，使得 $\|X^T\alpha\|_\infty \le \lambda$（$\alpha$ 被一个由 $p$ 对平行面组成的多面体所包围），并且使与 $y$ 的距离最小化。

融合 Lasso 给出了一个例子。对于 $y_1, \dots, y_N \in \mathbb{R}$ 和 $\lambda > 0$，我们希望最小化

$\frac{1}{2}\|y - \theta\|_2^2 + \lambda\|D\theta\|_1$

其中 $D = (D_{i,j}) \in \mathbb{R}^{(N-1) \times N}$ 是

$D_{i,j} = \begin{cases} 1, & j = i \\ -1, & j = i + 1 \\ 0, & \text{otherwise} \end{cases}$

对于 $i = 1, \dots, N - 1$。

同样的思想不仅可以应用于一维融合 Lasso，还可以应用于趋势滤波

$\frac{1}{2}\sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} |\theta_i - 2\theta_{i+1} + \theta_{i+2}|$

及其扩展

$\frac{1}{2}\sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} \left| \frac{\theta_{i+2} - \theta_{i+1}}{x_{i+2} - x_{i+1}} - \frac{\theta_{i+1} - \theta_i}{x_{i+1} - x_i} \right|$

通过修改 $D \in \mathbb{R}^{(N-2) \times N}$ 为

$$D_{i,j} = \begin{cases} 1, & j = i \\ -2, & j = i + 1 \\ 1, & j = i + 2 \\ 0, & \text{otherwise} \end{cases}, \quad D_{i,j} = \begin{cases} \frac{1}{x_{i+1} - x_i}, & j = i \\ -\frac{1}{x_{i+1} - x_i} + \frac{1}{x_{i+2} - x_{i+1}}, & j = i + 1 \\ -\frac{1}{x_{i+2} - x_{i+1}}, & j = i + 2 \\ 0, & \text{otherwise} \end{cases}$$

(4.12)

此外，对于多维情况，如果 (4.3) 中的边由 $m$ 个元素 $\{i_1, j_1\}, \dots, \{i_m, j_m\}$ 组成，那么我们可以构造矩阵 $D \in \mathbb{R}^{m \times N}$，使得对于 $k = 1, \dots, m$，有 $D_{k,i_k} = 1$，$D_{k,j_k} = -1$，其中 $1 \leq i_k < j_k \leq N$，其余 $N - 2$ 个元素为零。

**例 40** 我们将融合 Lasso 问题转化为其对偶形式来求解。如果我们令 $D \in \mathbb{R}^{m \times p}$ 且 $\gamma = D\theta$，那么 (4.9) 变为最小化

$$\frac{1}{2}\|y - \theta\|_2^2 + \lambda\|\gamma\|_1$$

关于 $\theta \in \mathbb{R}^p$。如果我们引入拉格朗日乘子 $\alpha$，那么我们有

$$\frac{1}{2}\|y - \theta\|_2^2 + \lambda\|\gamma\|_1 + \alpha^T(D\theta - \gamma).$$

如果我们通过 $\theta$，$\gamma$ 最小化这个式子，我们有

$$\min_{\theta} \left\{ \frac{1}{2}\|y - \theta\|_2^2 + \alpha^T D\theta \right\} = \frac{1}{2}\|y - D^T\alpha\|_2^2 - \|y\|_2^2$$

(4.13)

$$\min_{\gamma} \{\lambda\|\gamma\|_1 - \alpha^T\gamma\} = \begin{cases} 0, & \|\alpha\|_{\infty} \leq \lambda \\ -\infty, & \text{otherwise} \end{cases}.$$

因此，对偶问题在 $\|\alpha\|_{\infty} \leq \lambda$ 的约束下最小化

$$\frac{1}{2}\|y - D^T\alpha\|_2^2$$

如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，那么通过将 $\hat{\alpha}$ 代入 (4.13) 左侧待最小化的式子，并对 $\theta$ 求导，我们得到 $\hat{\theta} = y - D^T\hat{\alpha}$，从而获得 $\theta$ 的值。

广义 Lasso 的原问题和对偶问题可以扩展如下：

**命题 12** 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $D \in \mathbb{R}^{m \times p}$（$m \geq 1$），如果原问题涉及寻找使下式最小化的 $\beta \in \mathbb{R}^p$

那么对偶问题涉及寻找使下式最小化的 $\alpha \in \mathbb{R}^m$

$$\frac{1}{2}\|X(X^TX)^{-1}X^Ty - X(X^TX)^{-1}X^TD^T\alpha\|_2^2 \quad (4.15)$$

在 $\|\alpha\|_\infty \le \lambda$ 的约束下，其中我们假设 $X^TX$ 是非奇异的。如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，我们得到 $\beta$ 为 $\hat{\beta} = y - D^T\hat{\alpha}$。

证明见附录。

我们考虑通过路径算法（R. Tibshirani and J. Taylor, 2013）来解决这些问题。该过程求解广义 Lasso 的对偶问题，并使 CRAN 包 `genlasso` 在第一部分中执行。

为简单起见，我们假设 (4.15) 中的 $X$ 是单位矩阵，并且 $DD^T$ 是非奇异的。那么，对于每个 $\lambda \ge 0$，我们考虑寻找使下式最小化的 $\alpha$ 值的过程

$$\frac{1}{2}\|y - D^T\alpha\|_2^2 \quad (4.16)$$

在 $\|\alpha\|_\infty \le \lambda$ 的约束下。

为此，我们注意到下面的数学性质。

**命题 13** (R. Tibshirani and J. Taylor, 2013) *如果 $D \in \mathbb{R}^{m \times p}$ 满足*

$$(DD^T)_{i,i} \ge \sum_{j \neq i} |(DD^T)_{i,j}| \quad (i, j = 1, \dots, m), \quad (4.17)$$

我们有

$$\|\alpha_i(\lambda)\|_\infty = \lambda \implies \|\alpha_i(\lambda')\|_\infty = \lambda', \quad \lambda' < \lambda. \quad (4.18)$$

证明请参阅论文 (R. Tibshirani and J. Taylor, 2011 [29])。

对于每个 $\lambda$，解 $\hat{\alpha}(\lambda)$ 的每个元素最多为 $\lambda$。路径算法使用了命题 13。条件 (4.17) 对于 (4.10) 中的普通融合 Lasso 是满足的，但对于 (4.12) 则不成立。然而，原始论文考虑了一种推广来处理这种情况，并且包 `genlasso` 实现了这一思想。本书仅考虑矩阵 $D$ 满足 (4.17) 的情况。

首先，令 $\lambda_1$ 和 $i_1$ 分别为 (4.16) 的最小二乘解 $\hat{\alpha}^{(1)}$ 中元素的最大绝对值和对应的元素索引 $i$。我们定义序列 $\{\lambda_k\}, \{i_k\}, \{s_k\}$，其中 $k = 2, \dots, m$，如下：对于 $\mathcal{S} := \{i_1, \dots, i_{k-1}\}$，令 $\lambda_k$ 和 $i_k = i$ 分别为 $\alpha_{-\mathcal{S}}$ 中元素的最大绝对值和对应的元素索引 $i \notin \mathcal{S}$，其中 $\alpha_{-\mathcal{S}}$ 最小化

$$\frac{1}{2}\|y - \lambda D_{\mathcal{S}}^T s - D_{-\mathcal{S}}^T \alpha_{-\mathcal{S}}\|_2^2. \quad (4.19)$$

如果 $\hat{\alpha}_{i_k} = \lambda_k$，那么我们有 $s_{i_k} = 1$；否则，$s_{i_k} = -1$。这里，$D_{\mathcal{S}} \in \mathbb{R}^{k \times p}$，$\alpha_{\mathcal{S}} \in \mathbb{R}^k$ 由 $D$，$\alpha$ 中与 $\mathcal{S}$ 对应的行组成，而 $D_{-\mathcal{S}} \in \mathbb{R}^{(m-k) \times p}$，$\alpha_{-\mathcal{S}} \in \mathbb{R}^{m-k}$ 由 $D$，$\alpha$ 的其他行组成。

## 4.4 双重 Lasso 问题与广义 Lasso

$$\alpha_k(\lambda) := \{D_{-S}D_{-S}^T\}^{-1}D_{-S}(y - \lambda D_S^T s) .$$

(4.20)

我们令 $a_i - \lambda b_i$ 为 (4.20) 右侧第 $i \notin S$ 个元素，$\lambda_k$ 为使得 $a_i - \lambda b_i = \pm \lambda$ 成立的 $\lambda$ 值，$i_k$ 为 $i$。若 $a_i - \lambda_k b_i = \lambda_k$，则 $s_k = 1$；否则 $s_k = -1$。若令

$$t_i := \frac{a_i}{b_i \pm 1} = \frac{\{D_{-S}D_{-S}^T\}^{-1}D_{-S}y \text{ 的第 } i \text{ 个元素}}{\{D_{-S}D_{-S}^T\}^{-1}D_{-S}D_S^T s \text{ 的第 } i \text{ 个元素} \pm 1} .$$

则最大值及其对应的 $i$ 分别为 $\lambda_k$ 和 $i_k$，其中 $\hat{\alpha}(\lambda_k)_{i_k}$ 的符号为 $s_k$。接着，我们将 $i_k$ 加入集合 $S$。对于 $j \notin S$，我们可以从 (4.20) 计算 $\alpha_k(\lambda_k)$。对于 $j \in S$，我们有 $\alpha_k(\lambda_k) = \lambda_k$。

例如，我们可以构建以下过程。

```r
fused.dual = function(y, D) {
  m = nrow(D)
  lambda = rep(0, m); s = rep(0, m); alpha = matrix(0, m, m)
  alpha[1, ] = solve(D %*% t(D)) %*% D %*% y
  for (j in 1:m) if (abs(alpha[1, j]) > lambda[1]) {
    lambda[1] = abs(alpha[1, j])
    index = j
    if (alpha[1, j] > 0) s[j] = 1 else s[j] = -1
  }
  for (k in 2:m) {
    U = solve(D[-index, ] %*% t(as.matrix(D[-index, , drop = FALSE])))
    V = D[-index, ] %*% t(as.matrix(D[index, , drop = FALSE]))
    u = U %*% D[-index, ] %*% y
    v = U %*% V %*% s[index]
    t = u / (v + 1)
    for (j in 1:(m - k + 1)) if (t[j] > lambda[k]) {lambda[k] = t[j]; h = j; r = 1}
    t = u / (v - 1)
    for (j in 1:(m - k + 1)) if (t[j] > lambda[k]) {lambda[k] = t[j]; h = j; r = -1}
    alpha[k, index] = lambda[k] * s[index]
    alpha[k, -index] = u - lambda[k] * v
    h = setdiff(1:m, index)[h]
    if (r == 1) s[h] = 1 else s[h] = -1
    index = c(index, h)
  }
  return(list(alpha = alpha, lambda = lambda))
}
```

如果我们选择以下设置，就得到了普通（一维）融合 Lasso。

```r
m = p - 1; D = matrix(0, m, p); for (i in 1:m) {D[i, i] = 1; D[i, i + 1] = -1}
```

此外，原始问题的解可以通过以下方式获得

$$\hat{\beta}(\lambda) = y - D^T \hat{\alpha}(\lambda)$$

```r
fused.prime = function(y, D) {
  res = fused.dual(y, D)
  return(list(beta = t(y - t(D) %*% t(res$alpha)), lambda = res$lambda))
}
```

**示例 41** 使用上述引入的路径算法，我们绘制了双重/原始问题的系数 $\alpha(\lambda)/\beta(\lambda)$ 随 $\lambda$（横轴）变化的图形。（图 4.7）。

```r
p = 8; y = sort(rnorm(p)); m = p - 1; s = 2 * rbinom(m, 1, 0.5) - 1
D = matrix(0, m, p); for (i in 1:m) {D[i, i] = s[i]; D[i, i + 1] = -s[i]}
par(mfrow = c(1, 2))
res = fused.dual(y, D); alpha = res$alpha; lambda = res$lambda
lambda.max = max(lambda); m = nrow(alpha)
alpha.min = min(alpha); alpha.max = max(alpha)
plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(alpha.min, alpha.max),
     type = "n",
     xlab = "lambda", ylab = "alpha", main = "Dual Problem")
u = c(0, lambda); v = rbind(0, alpha); for (j in 1:m) lines(u, v[, j], col = j)
res = fused.prime(y, D); beta = res$beta
beta.min = min(beta); beta.max = max(beta)
plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(beta.min, beta.max),
     type = "n",
     xlab = "lambda", ylab = "beta", main = "Prime Problem")
w = rbind(0, beta); for (j in 1:p) lines(u, w[, j], col = j)
par(mfrow = c(1, 1))
```

我们现在考虑一般问题 (4.15)，其中包含设计矩阵 $X \in \mathbb{R}^{N \times p}$（秩为 $p$），且矩阵 $D$ 满足 (4.17)。
若令 $\tilde{y} := X(X^T X)^{-1} X^T y$，$\tilde{D} := D(X^T X)^{-1} X^T$，则问题简化为最小化

$$\frac{1}{2} \|\tilde{y} - \tilde{D}\alpha\|_2^2.$$

例如，我们可以构建以下 R 语言函数。

```r
fused.dual.general = function(X, y, D) {
  X.plus = solve(t(X) %*% X) %*% t(X)
  D.tilde = D %*% X.plus
  y.tilde = X %*% X.plus %*% y
  return(fused.dual(y.tilde, D.tilde))
}
fused.prime.general = function(X, y, D) {
  X.plus = solve(t(X) %*% X) %*% t(X)
  D.tilde = D %*% X.plus
  y.tilde = X %*% X.plus %*% y
  res = fused.dual.general(X, y, D)
  m = nrow(D)
  beta = matrix(0, m, p)
  for (k in 1:m) beta[k, ] = X.plus %*% (y.tilde - t(D.tilde) %*% res$alpha[
    k, ])
  return(list(beta = beta, lambda = res$lambda))
}
```

双重问题

原始问题

![](img/e27da7dcc93efb526ee3284205ed4153_132_0.png)

图 4.7 示例 41 的执行结果：双重（左）和原始（右）问题在 $p = 8$ 和 $m = 7$ 时的解路径。我们为矩阵 $D$ 选择了一维融合 Lasso。在两条路径中，随着 $\lambda$ 减小，解路径会合并。双重和原始问题的解 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^p$ 分别由七种和八种颜色的线条表示。

**示例 42** 当 $D$ 是单位矩阵并表示一维融合 Lasso (4.10) 时，我们展示了双重和原始问题的解路径（图 4.8）。对于单位矩阵，我们观察到迄今为止所见的线性 Lasso 路径。然而，对于 (4.10)，设计矩阵不是单位矩阵，路径的性质有所不同。这些执行结果源于以下问题。

```r
n = 20; p = 10; beta = rnorm(p + 1)
X = matrix(rnorm(n * p), n, p); y = cbind(1, X) %*% beta + rnorm(n)
# D = diag(p)  ## Use one of the two D
D = array(dim = c(p - 1, p))
for (i in 1:(p - 1)) {D[i, ] = 0; D[i, i] = 1; D[i, i + 1] = -1}
par(mfrow = c(1, 2))
res = fused.dual.general(X, y, D); alpha = res$alpha; lambda = res$lambda
lambda.max = max(lambda); m = nrow(alpha)
alpha.min = min(alpha); alpha.max = max(alpha)
plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(alpha.min, alpha.max),
     type = "n",
     xlab = "lambda", ylab = "alpha", main = "Dual Problem")
u = c(0, lambda); v = rbind(0, alpha); for (j in 1:m) lines(u, v[, j], col = j)
res = fused.prime.general(X, y, D); beta = res$beta
beta.min = min(beta); beta.max = max(beta)
plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(beta.min, beta.max),
     type = "n",
     xlab = "lambda", ylab = "beta", main = "Primary Problem")
w = rbind(0, beta); for (j in 1:p) lines(u, w[, j], col = j)
par(mfrow = c(1, 1))
```

一般来说，假设我们最小化如下函数

(a) $D$：单位矩阵

![](img/e27da7dcc93efb526ee3284205ed4153_133_0.png)

(b) $D$：一维融合 Lasso

![](img/e27da7dcc93efb526ee3284205ed4153_133_1.png)

图 4.8 示例 42 的执行结果。当设计矩阵不是单位矩阵时，双重和原始路径的解路径。a 当 $D$ 是单位矩阵时，问题简化为线性 Lasso。b 当 $D$ 表示一维融合 Lasso 时，解路径中出现完全不同的形状。

$g(\beta_1, \dots, \beta_p) + \lambda h(\beta_1, \dots, \beta_p)$

其中 $g, h$ 为凸函数，且 $g$ 可微。那么，如果第二项可以分离为凸的 $p$ 个单变量函数，例如 $h(\beta_1, \dots, \beta_p) = \sum_{j=1}^p h_j(\beta_j)$，则已知通过对目标函数关于 $\beta$ 求导获得的更新会收敛到最优值（Tseng, 1988）。

然而，融合 Lasso 的原始问题不满足可分离性，我们无法应用坐标下降法。因此，我们考虑动态规划方法和对偶问题。我们考虑另一种解决融合 Lasso 问题的方法。

## 4.5 ADMM

本节考虑一种适用于一般问题的不同方法来解决融合 Lasso。

令 $A \in \mathbb{R}^{d \times m}$，$B \in \mathbb{R}^{d \times n}$，$c \in \mathbb{R}^d$。我们假设 $f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，且 $f$ 可微。我们将寻找 $\alpha \in \mathbb{R}^m$，$\beta \in \mathbb{R}^n$ 使得

$A\alpha + B\beta = c$ (4.21)
最小化 $f(\alpha) + g(\beta)$ (4.22)

的问题通过拉格朗日乘子法表述为

$L(\alpha, \beta, \gamma) := f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) \to \min \quad (\gamma \in \mathbb{R}^d : \text{待定常数})$.

一般来说，我们有

$\inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \leq L(\alpha, \beta, \gamma) \leq \sup_{\gamma} L(\alpha, \beta, \gamma)$.

那么，原始问题和对偶问题的最小值和最大值分别相等。虽然一般来说，

$\sup_{\gamma} \inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \leq \inf_{\alpha, \beta} \sup_{\gamma} L(\alpha, \beta, \gamma)$

中的等式可能成立也可能不成立，但在这种情况下，已知如果目标函数和约束是正的，则等式成立（Slater 条件）。

在本书中，我们引入一个常数 $\rho > 0$ 来定义扩展拉格朗日函数

$L_{\rho}(\alpha, \beta, \gamma) = f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) + \frac{\rho}{2}\|A\alpha + B\beta - c\|^2$. (4.23)

设定初始值 $\alpha_0 \in \mathbb{R}^m$, $\beta_0 \in \mathbb{R}^n$, $\gamma_0 \in \mathbb{R}^d$，我们对 $t = 1, 2, \dots$ 更新以下步骤（ADMM，交替方向乘子法）：

1.  令 $\alpha_{t+1}$ 为使 $L_\rho(\alpha, \beta_t, \gamma_t)$ 最小化的 $\alpha$
2.  令 $\beta_{t+1}$ 为使 $L_\rho(\alpha_{t+1}, \beta, \gamma_t)$ 最小化的 $\beta$
3.  $\gamma_{t+1} \leftarrow \gamma_t + \rho(A\alpha_{t+1} + B\beta_{t+1} - c)$

我们证明，通过重复上述三个步骤，可以得到 (4.21) 和 (4.22) 的解。ADMM 是一种用于求解凸优化问题的通用方法，不仅适用于融合 Lasso，在后续章节中，我们还将 ADMM 应用于其他类别的稀疏估计问题。

**示例 43** 如果我们将其应用于广义 Lasso

$L_\rho(\alpha, \beta, \gamma) := \frac{1}{2}\|y - \alpha\|_2^2 + \lambda\|\beta\|_1 + \mu^T(D\alpha - \beta) + \frac{\rho}{2}\|D\alpha - \beta\|^2$

那么我们有

$\frac{\partial L_\rho}{\partial \alpha} = \alpha - y + D^T\gamma_t + \rho D^T(D\alpha - \beta_t)$

$\frac{\partial L_\rho}{\partial \beta} = -\gamma_t + \rho(\beta - D\alpha_{t+1}) + \lambda \begin{cases} 1, & \beta > 0 \\ [-1, 1], & \beta = 0 \\ -1, & \beta < 0 \end{cases}$

这意味着更新公式如下：

$\begin{cases} \alpha_{t+1} \leftarrow (I + \rho D^T D)^{-1}(y + D^T(\rho\beta_t - \gamma_t)) \\ \beta_{t+1} \leftarrow S_\lambda(\rho D\alpha_{t+1} + \gamma_t)/\rho \\ \gamma_{t+1} \leftarrow \gamma_t + \rho(D\alpha_{t+1} - \beta_{t+1}) \end{cases}$

其中 $A \in \mathbb{R}^{d \times m}$, $B \in \mathbb{R}^{d \times n}$, $c \in \mathbb{R}^d$, $f : \mathbb{R}^m \to \mathbb{R}$, 和 $g : \mathbb{R}^n \to \mathbb{R}$ 分别为 $A = D$, $B = -I$, $c = 0$, $f = \frac{1}{2}\|y - \alpha\|^2$, 和 $g = \|\beta\|_1$。

为了实现广义 Lasso，我们可以例如构建以下函数。

```r
admm = function(y, D, lambda) {
  K = ncol(D); L = nrow(D)
  theta.old = rnorm(K); theta = rnorm(K); gamma = rnorm(L); mu = rnorm(L)
  rho = 1
  while (max(abs(theta - theta.old) / theta.old) > 0.001) {
    theta.old = theta
    theta = solve(diag(K) + rho * t(D) %*% D) %*% (y + t(D) %*% (rho * gamma - mu))
    gamma = soft.th(lambda, rho * D %*% theta + mu) / rho
    mu = mu + rho * (D %*% theta - gamma)
  }
  return(theta)
}
```

## 4.5 ADMM

图 4.9 示例 44 的执行。我们获得了示例 35 中 CGH 数据的解路径

### 融合 Lasso 的解路径

![](img/e27da7dcc93efb526ee3284205ed4153_136_0.png)

示例 44 我们将示例 35 中的 CGH 数据应用于 ADMM，以获得主问题的解路径（图 4.9）。对于 ADMM，与上一节的路径算法不同，我们针对特定的 $\lambda \geq 0$ 获得 $\theta \in \mathbb{R}^N$。

```r
df = read.table("cgh.txt"); y = df[[1]][101:110]; N = length(y)
D = array(dim = c(N - 1, N)); for (i in 1:(N - 1)) {D[i, ] = 0; D[i, i] = 1;
    D[i, i + 1] = -1}
lambda.seq = seq(0, 0.5, 0.01); M = length(lambda.seq)
theta = list(); for (k in 1:M) theta[[k]] = admm(y, D, lambda.seq[k])
x.min = min(lambda.seq); x.max = max(lambda.seq)
y.min = min(theta[[1]]); y.max = max(theta[[1]])
plot(lambda.seq, xlim = c(x.min, x.max), ylim = c(y.min, y.max), type = "n",
    xlab = "lambda", ylab = "Coefficients", main = "Fused Lasso Solution
    Path")
for (k in 1:N) {
    value = NULL; for (j in 1:M) value = c(value, theta[[j]][k])
    lines(lambda.seq, value, col = k)
}
```

已知 ADMM 满足以下理论性质。

**命题 14** 假设函数 $f, g$ 是凸函数，$f$ 是可微的，且 $A, B$ 的秩分别为 $m, n$。如果 (4.21) 和 (4.22) 的最优解 $(\alpha_*, \beta_*)$ 存在，则序列 $\{\alpha_t\}, \{\beta_t\}, \{\gamma_t\}$ 满足以下性质：

1.  序列 $\{p_t\}$，其中 $p_t := f(\alpha_t) + g(\beta_t)$，收敛到最优值 $p_*$。
2.  序列 $\{\alpha_t\}, \{\beta_t\}$ 分别收敛到唯一值 $\alpha_*, \beta_*$。
3.  序列 $\{\gamma_t\}$ 收敛到唯一的 $\gamma_*$，它是 (4.21) 和 (4.22) 的对偶解。

关于命题 14 的证明，请参阅 Joao F. C. Mota 2011 年的论文 [21]。类似的证明可以在以下文献中找到：S. Boyd 等人的 *Distributed optimization and statistical learning via the alternating method of multipliers* (2011) [5] 未满足 $A$, $B$ 的满秩条件，且未证明第二个性质。D. Bertsekas 等人的 *Convex analysis and optimization* (2003) [4] 在假设 $B$ 是单位矩阵的情况下证明了第二个性质。尽管推导过程冗长，但它们并不包含任何复杂的内容。特别是，S. Boyd (2011) [5] 很容易理解。

## 附录：命题证明

**命题 10** (N. Johnson, 2013 [14]) *通过动态规划计算融合 Lasso 的算法在 $O(N)$ 内完成。*

证明 在下文中，对于 $i = 1, \dots, N - 1$，我们考虑当已知 $\theta_{i+1} = \theta_{i+1}^*$ 是最优时，如何获得 $\theta_i = \theta_i^*$。对于从

$$h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*)$$
$$= \frac{1}{2} \sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\}^2 + \frac{1}{2} (y_i - \theta_i)^2 + \lambda \sum_{j=1}^{i-2} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)| + \lambda |\hat{\theta}_{i-1}(\theta_i) - \theta_i| + \lambda |\theta_i - \theta_{i+1}^*|$$

中移除最后一项 $\lambda |\theta_i - \theta_{i+1}^*|$ 得到的量

$$\frac{1}{2} \sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\}^2 + \frac{1}{2} (y_i - \theta_i)^2 + \lambda \sum_{j=1}^{i-2} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)| + \lambda |\hat{\theta}_{i-1}(\theta_i) - \theta_i|$$

我们对 $\theta_i$ 求导以定义

$$g_i(\theta_i) := -\sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\} \frac{d\hat{\theta}_j(\theta_i)}{d\theta_i} - (y_i - \theta_i) + \lambda \sum_{j=1}^{i-2} \frac{d}{d\theta_i} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)| + \lambda \frac{d}{d\theta_i} |\hat{\theta}_{i-1}(\theta_i) - \theta_i|.$$

正如我们稍后将注意到的，对于常数 $a, b$，我们将有 $\hat{\theta}_j(\theta) = \theta + a$ 或 $\hat{\theta}_j(\theta) = b$，这意味着对于 $j = 1, \dots, i - 1$，$\frac{d\hat{\theta}_j(\theta_i)}{d\theta_i}$ 要么是零，要么是一。对于包含绝对值的其他项，我们无法求导，因此应用次导数。

因此，对于每种情况，我们可以获得 $\theta_i^* = \hat{\theta}_i(\theta_{i+1}^*)$：

1.  对于 $\theta_i > \theta_{i+1}^*$，如果我们将 $\lambda |\theta_i - \theta_{i+1}^*|$ 对 $\theta_i$ 求导，它变为 $\lambda$。那么，$\theta_i$ 的值不依赖于 $\theta_{i+1}^*$。我们令
    $$\frac{d}{d\theta_i} h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*) = g_i(\theta_i) + \lambda = 0$$
    的解 $\theta_i$ 为 $\hat{\theta}_i(\theta_{i+1}^*) := L_i$。

2.  对于 $\theta_i < \theta_{i+1}^*$，如果我们将 $\lambda|\theta_i - \theta_{i+1}^*|$ 对 $\theta_i$ 求导，它变为 $-\lambda$。那么，$\theta_i$ 的值不依赖于 $\theta_{i+1}^*$。我们令 $\theta_i$ 的解
    $$\frac{d}{d\theta_i} h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*) = g_i(\theta_i) - \lambda = 0$$
    为 $\hat{\theta}_i(\theta_{i+1}^*) := U_i$。

3.  对于其他情况，即对于 $L_i < \theta_{i+1}^* < U_i$，我们有 $\hat{\theta}_i(\theta_{i+1}^*) = \theta_{i+1}^*$。

例如，如果 $i = 1$，那么我们有 $g_1(\theta_1) = \theta_1 - y_1$。如果 $\theta_1 > \theta_2^*$，那么求解 $g_1(\theta_1) + \lambda = 0$，我们有 $\hat{\theta}_1(\theta_2^*) = y_1 - \lambda = L_1$。如果 $\theta_1 < \theta_2^*$，那么求解 $g_1(\theta_1) - \lambda = 0$，我们有 $\hat{\theta}_1(\theta_2^*) = y_1 + \lambda = U_1$。此外，如果 $L_1 < \theta_2^* < U_1$，我们有 $\hat{\theta}_1(\theta_2^*) = \theta_2^*$。因此，我们有
$$L_1 = \hat{\theta}_1(\theta_2^*) > \theta_2^* \implies \lambda|\theta_2^* - \theta_1(\theta_2^*)| = -\lambda(\theta_2^* - L_1)$$
$$U_1 = \hat{\theta}_1(\theta_2^*) < \theta_2^* \implies \lambda|\theta_2^* - \theta_1(\theta_2^*)| = \lambda(\theta_2^* - U_1)$$
$$L_1 \le \theta_2^* \le U_1 \iff \hat{\theta}_1(\theta_2^*) = \theta_2^*,$$
这意味着
$$\hat{\theta}_1(\theta_2) := \begin{cases} L_1 = y_1 - \lambda, & \theta_2 < L_1 \\ \theta_2, & L_1 \le \theta_2 \le L_2 \\ U_1 = y_1 + \lambda, & U_1 < \theta_2 \end{cases}.$$
因此，我们可以将 $g_2(\theta_2)$ 写为如下形式：
$$g_2(\theta_2) = \frac{d}{d\theta_2} \left\{ \frac{1}{2}(y_1 - \hat{\theta}(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\hat{\theta}_1(\theta_2) - \theta_2| \right\}$$
$$= \begin{cases} \theta_2 - y_2 - \lambda, & \theta_2 < L_1 \\ 2\theta_2 - y_2 - y_1, & L_1 \le \theta_2 \le U_1 \\ \theta_2 - y_2 + \lambda, & U_1 < \theta_2 \end{cases}$$
$$= g_1(\theta_2)I[L_1 \le \theta_2 \le U_1] + \lambda I[\theta_2 > U_1] - \lambda I[\theta_2 < L_1] + \theta_2 - y_2,$$
其中如果条件 $A$ 为真，则 $I[A] = 1$；否则，$I[A] = 0$。类似地，我们求解
$$0 = \frac{d}{d\theta_2} h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3^*) = \begin{cases} g_2(\theta_2) + \lambda, & \theta_2 > \theta_3^* \\ g_2(\theta_2) - \lambda, & \theta_2 < \theta_3^* \end{cases}$$
并得到 $L_2, U_2$。此外，对于 $i = 2, \dots, N$，我们有
$$g_i(\theta_i) = g_{i-1}(\theta_i)I[L_{i-1} \le \theta_i \le U_{i-1}] + \lambda I[\theta_i > U_{i-1}] - \lambda I[\theta_i < L_{i-1}] + \theta_i - y_i. \quad (4.24)$$

另一方面，$g_i(\theta_i)$ 是一条具有分段非负斜率的直线，其节点为 $L_1, \dots, L_{i-1}, U_1, \dots, U_{i-1}$。

那么，$g_i(\theta_i)$ 的前三项分别介于 $-\lambda$ 和 $\lambda$ 之间，且 $g_i(\theta_i) \pm \lambda = 0$ 的解在 $y_i - 2\lambda \le \theta_i \le y_i + 2\lambda$ 范围内。事实上，由 (4.24) 可得

$$g_i(\theta_i) \begin{cases} > \lambda, & \theta_i > y_i + 2\lambda \\ < -\lambda, & \theta_i < y_i - 2\lambda \end{cases}.$$

包含这两个值的节点至多有 $2i$ 个，我们将其表示为 $x_1 < \dots < x_{2i}$。如果 $g_i(x_k) + \lambda \le 0$ 且 $g_i(x_{k+1}) + \lambda \ge 0$，那么

$$L_i := x_k + (x_{k+1} - x_k) \frac{|g_i(x_k) + \lambda|}{|g_i(x_k) + \lambda| + |g_i(x_{k+1}) + \lambda|}$$

就是解。类似地，我们令 $U_i$ 为满足 $g_i(\theta_i) - \lambda = 0$ 的 $\theta_i$。特别地，对于 $i = N$，我们有 $\theta_N = \theta_{N+1}$，并且不存在像 $h_2, \dots, h_{N-1}$ 中那样的最后一项。因此，我们得到 $\theta_N$ 满足

$$0 = \frac{d}{d\theta_N} h_N(\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N), \theta_N, \theta_N) = g_N(\theta_N) = 0$$

而不是 $g_N(\theta_N) \pm \lambda = 0$。

最后，我们评估该过程的效率。如果

$$x_1 < \dots < x_r \le L_{i-1} < x_{r+1} < \dots < x_{s-1} < U_{i-1} \le x_s < \dots < x_{2i},$$

我们可以在搜索 $L_i, U_i$ 时排除 $x_1, \dots, x_r$ 和 $x_s, \dots, x_{2i}$。事实上，由 (4.24) 可知，$g_i(\theta_i) \pm \lambda = 0$ 的解不依赖于 $U_{i-1}$ 之上的 $U_j$ 和 $L_{i-1}$ 之下的 $L_j$（$j = 1, \dots, i - 2$），这意味着 $g_i$ 的构造不依赖于它们，并且 $y_i - 2\lambda, L_{i-1}, x_{r+1}, \dots, x_{s-1}, U_{i-1}, y_i + 2\lambda$ 是节点。

此外，用于搜索 $L_i, U_i$ 的节点也会被用于搜索 $L_j, U_j$（$j = i + 1, \dots, N - 1$）。然而，如果我们移除一个节点，那么它将不会用于未来的搜索。另外，每次最多添加四个节点，这意味着总共最多添加 $4N$ 个节点。因此，如果我们从外部搜索 $L_i, U_i$，那么被排除的节点总数也至多为 $4N$。因此，计算量至多与 $N$ 成正比。

最后，如果我们对 $i = N - 1, \dots, 1$ 应用以下步骤

$$\theta_i^* := \begin{cases} U_i, & \theta_{i+1}^* > U_i \\ \theta_{i+1}^*, & L_i \le \theta_{i+1}^* \le U_i \\ L_i, & \theta_{i+1}^* < L_i \end{cases}$$

我们得到 $\{\theta_i^*\}_{i=1}^N$。

### 附录：命题 133 的证明

**命题 11**（Friedman 等人，2007 [10]）设 $\theta(0)$ 是 $\mu = 0$ 时的解 $\theta \in \mathbb{R}^N$。那么，$\mu > 0$ 时的解 $\theta = \theta(\mu)$ 由 $\mathcal{S}_\mu^N(\theta(0))$ 给出，其中 $\mathcal{S}_\mu^N : \mathbb{R}^N \to \mathbb{R}^N$ 的第 $i = 1, \dots, N$ 个元素是 $\mathcal{S}_\mu(z_i)$，其中 $z = [z_1, \dots, z_N]^T$（参见 (1.11)）。

**证明：** 对 (4.2) 关于 $\theta_i$（$i = 2, \dots, N - 1$）求导并令其为零，我们有

$$-y_i + \theta_i(\mu) + \mu \partial |\theta_i| + \lambda \partial |\theta_i - \theta_{i-1}| + \lambda \partial |\theta_i - \theta_{i+1}| = 0 \quad (i = 2, \dots, N - 1).$$

因此，只需证明对于 $\mu \ge 0$ 和每个 $i = 2, \dots, N - 1$，存在

$$s_i(\mu) = \begin{cases} 1, & \theta_i > 0 \\ [-1, 1], & \theta_i = 0 \\ -1, & \theta_i < 0 \end{cases} \quad t_i(\mu) = \begin{cases} 1, & \theta_i > \theta_{i-1} \\ [-1, 1], & \theta_i = \theta_{i-1} \\ -1, & \theta_i < \theta_{i-1} \end{cases} \quad u_i(\mu) = \begin{cases} 1, & \theta_i > \theta_{i+1} \\ [-1, 1], & \theta_i = \theta_{i+1} \\ -1, & \theta_i < \theta_{i+1} \end{cases}$$

使得

$$f_i(\mu) := -y_i + \theta_i(\mu) + \mu s_i(\mu) + \lambda t_i(\mu) + \lambda u_i(\mu) = 0 \qquad (4.25)$$
$$\theta_i(\mu) = \mathcal{S}_\mu(\theta_i(0)) \qquad (4.26)$$

其中我们将 $\theta_i(\mu)$ 简写为 $\theta_i$。

值得注意的是，我们可以假设存在 $(s_i(0), t_i(0), u_i(0))$ 使得 $f_i(0) = 0$。事实上，$\theta_i(0)$ 满足 $f_i(0) = 0$，并且

$$f_i(0) = -y_i + \theta_i(0) + \lambda t_i(0) + \lambda u_i(0) = 0. \qquad (4.27)$$

此外，由于从 (4.26) 的定义我们观察到 $\mathcal{S}_\mu(x)$ 关于 $x \in \mathbb{R}$ 单调递减，我们有

$$\begin{cases} \theta_i(0) = \theta_j(0) \implies \theta_i(\mu) = \mathcal{S}_\mu(\theta_i(0)) = \mathcal{S}_\mu(\theta_j(0)) = \theta_j(\mu) \\ \theta_i(0) < \theta_j(0) \implies \theta_i(\mu) = \mathcal{S}_\mu(\theta_i(0)) \le \mathcal{S}_\mu(\theta_j(0)) = \theta_j(\mu) \end{cases}$$

对于 $\mu \ge 0$ 和每个 $i, j = 1, \dots, N$（$i \ne j$）。因此，

$$t_i(0) = \begin{cases} 1, & \theta_i(0) > \theta_{i-1}(0) \\ [-1, 1], & \theta_i(0) = \theta_{i-1}(0) \\ -1, & \theta_i(0) < \theta_{i-1}(0) \end{cases}$$
$$\implies t_i(0) = \begin{cases} 1 \text{ 或 } [-1, 1], & \theta_i(0) > \theta_{i-1}(0) \\ [-1, 1], & \theta_i(0) = \theta_{i-1}(0) \\ -1 \text{ 或 } [-1, 1], & \theta_i(0) < \theta_{i-1}(0) \end{cases}$$
$$\implies t_i(\mu) = [-1, 1].$$

因此，如果我们把 $t_i(0), t_i(\mu)$ 视为类似于 $\{1\}, [-1, 1], \{-1\}$ 的集合，我们有

$$t_i(0) \subseteq t_i(\mu) . \qquad (4.28)$$

类似地，我们有

$$u_i(0) \subseteq u_i(\mu) . \qquad (4.29)$$

由 (4.26)，对于满足 $|\theta_i(0)| > \mu$ 的 $i$，我们有 $\theta_i(\mu) = \theta_i(0) \pm \mu$；对于满足 $|\theta_i(0)| \le \mu$ 的 $i$，我们有 $\theta_i(\mu) = 0$。

对于第一种情况，我们有

$$\begin{cases} \theta_i(0) > \mu \iff \theta_i(\mu) = \theta_i(0) - \mu \iff s_i(0) = 1 \\ \theta_i(0) < -\mu \iff \theta_i(\mu) = \theta_i(0) + \mu \iff s_i(0) = -1 \end{cases}$$

此外，由 $s_i(0) \subseteq s_i(\mu)$，我们可以假设 $s_i(\mu) = s_i(0)$。由 (4.28)、(4.29)，如果我们把 $t_i(0), u_i(0)$ 的值代入 $t_i(\mu), u_i(\mu)$，关系式成立。因此，将 $\theta_i(\mu) = \theta_i(0) - s_i(0)\mu$ 和 $(s_i(\mu), t_i(\mu), u_i(\mu)) = (s_i(0), t_i(0), u_i(0))$ 代入 (4.25)，由 (4.25)、(4.27) 可得

$$f_i(\mu) = -y_i + \theta_i(0) - s_i(0)\mu + s_i(0)\mu + \lambda t_i(0) + \lambda u_i(0) = 0 .$$

对于后一种情况，对于满足 $|\theta_i(0)| \le \mu$ 的 $i$，$s_i(0)$ 的次导数应为 $[-1, 1]$。因此，如果我们输入 $s_i(\mu) = \theta_i(0)/\mu \in [-1, 1]$，$s_i(\mu)$ 就成为 $|\theta_i(\mu)|$ 的一个次微分。同样由 (4.28)、(4.29)，即使我们把 $t_i(0), u_i(0)$ 的值代入 $t_i(\mu), u_i(\mu)$，关系式也成立。因此，将 $\theta_i(\mu) = 0$ 和 $(s_i(\mu), t_i(\mu), u_i(\mu)) = (\theta_i(0)/\mu, t_i(0), u_i(0))$ 代入 $f_i(\mu) = 0$，由 (4.25)、(4.27) 可得

$$f_i(\mu) = -y_i + \mu \cdot \frac{\theta_i(0)}{\mu} + \lambda t_i(0) + \lambda u_i(0) = 0 .$$

**命题 12** 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $D \in \mathbb{R}^{m \times p}$（$m \ge 1$），如果原始问题找到使下式最小化的 $\beta \in \mathbb{R}^p$

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|D\beta\|_1 \,, \qquad (4.14)$$

那么对偶问题在 $\|\alpha\|_\infty \le \lambda$ 的约束下找到使下式最小化的 $\alpha \in \mathbb{R}^m$

$$\frac{1}{2} \|X(X^T X)^{-1} X^T y - X(X^T X)^{-1} X^T D^T \alpha\|_2^2 \qquad (4.15)$$

其中我们假设 $X^T X$ 是非奇异的。如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，那么我们得到 $\beta$ 为 $\hat{\beta} = y - D^T \hat{\alpha}$。

**证明：** 如果我们令 $D \in \mathbb{R}^{m \times p}$，$\gamma = D\beta$，那么原始问题可以看作是关于 $\beta \in \mathbb{R}^p$ 最小化

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\gamma\|_1$$

引入拉格朗日乘子 $\alpha$，我们有

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\gamma\|_1 + \alpha^T(D\beta - \gamma)$$

如果我们对 $\beta$ 和 $\gamma$ 取最小值，那么我们有

$$\min_{\beta} \left\{ \frac{1}{2}\|y - X\beta\|_2^2 + \alpha^T D\beta \right\} = \frac{1}{2}\|y - X(X^T X)^{-1}(X^T y - D^T \alpha)\|_2^2 + \alpha^T D(X^T X)^{-1}(X^T y - D^T \alpha)$$
$$\min_{\gamma} \{\lambda\|\gamma\|_1 - \alpha^T \gamma\} = \begin{cases} 0, & \|\alpha\|_\infty \le \lambda \\ -\infty, & \text{否则} \end{cases}$$

由 $-X^T(y - X\beta) + D^T \alpha = 0$，我们有 $\beta = (X^T X)^{-1}(X^T y - D^T \alpha)$。因此，最小值可以写为

$$\frac{1}{2}\|(I - X(X^T X)^{-1}X^T)y + X(X^T X)^{-1}D^T \alpha\|_2^2 + \alpha^T D(X^T X)^{-1}(X^T y - D^T \alpha)$$
$$\sim \frac{1}{2}\{X(X^T X)^{-1}D^T \alpha\}^T X(X^T X)^{-1}D^T \alpha + \alpha^T D(X^T X)^{-1}X^T y - \alpha^T D(X^T X)^{-1}D^T \alpha$$
$$\sim -\frac{1}{2}\|X(X^T X)^{-1}X^T y - X(X^T X)^{-1}D^T \alpha\|_2^2,$$

其中 $A \sim B$ 表示等价关系 $A - B$，这是一个与 $\alpha$ 无关的常数。对偶问题相当于在 $\|\alpha\|_\infty \le \lambda$ 的约束下最大化该值并最小化

$$\frac{1}{2}\|X(X^T X)^{-1}X^T y - X(X^T X)^{-1}D^T \alpha\|_2^2$$

## 习题 47–61

47. 执行以下融合 Lasso 过程。

(a) 我们希望从观测值 $y = (y_1, \dots, y_N)$ 中获得使下式最小化的平滑输出 $\theta = (\theta_1, \dots, \theta_N)$

$$\frac{1}{2}\sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=2}^N |\theta_i - \theta_{i-1}| \quad (\text{参见 } (4.1)) \quad (4.30)$$

其中 $\lambda \ge 0$ 是控制输出大小的参数。以下过程平滑了染色体区域中基因拷贝数比的数据

## 48. 我们希望通过动态规划，从观测值 $y_1, \dots, y_N$ 中获得使 (4.30) 最小化的 $\theta_1, \dots, \theta_N$。

(a) 关于 $\theta_1$ 的最小化条件

$$h_1(\theta_1, \theta_2) := \frac{1}{2}(y_1 - \theta_1)^2 + \lambda|\theta_2 - \theta_1|$$

包含另一个变量 $\theta_2$。当 $\theta_2$ 值已知时，最优的 $\theta_1$ 可以写为

$$\hat{\theta}_1(\theta_2) = \begin{cases} y_1 - \lambda, & y_1 \ge \theta_2 + \lambda \\ \theta_2, & |y_1 - \theta_2| < \lambda \\ y_1 + \lambda, & y_1 \le \theta_2 - \lambda \end{cases}$$

关于 $\theta_2$ 的最小化条件

$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \theta_1| + \lambda|\theta_3 - \theta_2|$$

包含其他变量 $\theta_1, \theta_3$。然而，如果我们用 $\hat{\theta}_1(\theta_2)$ 替换 $\theta_1$，它可以写为

$h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3) := \frac{1}{2}(y_1 - \hat{\theta}_1(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \hat{\theta}_1(\theta_2)| + \lambda|\theta_3 - \theta_2|,$

当 $\theta_3$ 值已知时，这就是 $\hat{\theta}_2(\theta_3)$ 的值，它可以写成 $\theta_3$ 的函数。证明寻找 $\theta_1, \dots, \theta_N$ 的问题可以简化为寻找使以下式子最小化的 $\theta_N$ 值

$\frac{1}{2} \sum_{i=1}^{N-1} (y_i - \hat{\theta}_i(\theta_N))^2 + \frac{1}{2}(y_N - \theta_N)^2 + \lambda \sum_{i=1}^{N-2} |\hat{\theta}_i(\theta_N) - \hat{\theta}_{i+1}(\theta_N)| + \lambda|\hat{\theta}_{N-1}(\theta_N) - \theta_N|$

（参见 (4.4)）。

(b) 当我们在 (a) 中获得 $\theta_N$ 后，如何获得 $\theta_1, \dots, \theta_{N-1}$ 的值？

## 49. 当我们通过动态规划求解融合 Lasso 时，计算时间与 $y \in \mathbb{R}^N$ 的长度 $N$ 成正比。解释这一事实的根本原因。

### 50. 当我们寻找使下式最小化的 $	heta_i$ 值时

$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=1}^N |\theta_i| + \mu \sum_{i=2}^N |\theta_i - \theta_{i-1}|$

（参见 (4.2)），(4.31)

不失一般性，只需在 $\lambda = 0$ 的条件下获得 $\{\theta_i\}$ 即可。事实上，对于 $\lambda = 0$ 时的解 $\hat{\theta}(0)$，$S_\lambda(\hat{\theta}(0))$ 就是对于一般 $\lambda$ 的解。下面，对于 $y_1, y_2, \dots, y_{N-1}, y_N \in \mathbb{R}, \lambda, \mu \ge 0$，我们证明存在

$s_i(\lambda) = \begin{cases} 1, & \theta > 0 \\ [-1, 1], & \theta = 0 \\ -1, & \theta < 0 \end{cases}$

$t_i(\lambda) = \begin{cases} 1, & \theta_i > \theta_{i-1} \\ [-1, 1], & \theta_i = \theta_{i-1} \\ -1, & \theta_i < \theta_{i-1} \end{cases}$

$u_i(\lambda) = \begin{cases} 1, & \theta_i > \theta_{i+1} \\ [-1, 1], & \theta_i = \theta_{i+1} \\ -1, & \theta_i < \theta_{i+1} \end{cases}$

使得

$f_i(\lambda) := -y_i + \theta_i(\lambda) + \lambda s_i(\lambda) + \mu t_i(\lambda) + \mu u_i(\lambda) = 0 \quad (i = 2, \dots, N-1)$

（参见 (4.25)），

$\theta_i(\lambda) = S_\lambda(\theta_i(0))$

（参见 (4.26)）

其中我们假设存在 $(s_i(0), t_i(0), u_i(0))$ 使得 $f_i(0) = 0$。

(a) 证明 $-y_i + \theta_i(0) + \mu t_i(0) + \mu u_i(0) = 0$。

(b) 对于 $i, j = 1, \dots, N$ ($i \neq j$)，证明 $\theta_i(0) = \theta_j(0) \Longrightarrow \theta_i(\lambda) = \theta_j(\lambda)$ 且 $\theta_i(0) < \theta_j(0) \Longrightarrow \theta_i(\lambda) \le \theta_j(\lambda)$。

(c) 如果我们将解 $t_i(0), t_i(\lambda)$ 视为集合（$\{1\}, [-1, 1], \{-1\}$），证明 $t_i(0) \subseteq t_i(\lambda)$。

(d) 当 $|\theta_i(0)| \ge \lambda$ 时，证明 $(s_i(\lambda), t_i(\lambda), u_i(\lambda)) = (s_i(0), t_i(0), u_i(0))$ 是 $f_i(\lambda) = 0$ 的解。

(e) 当 $|\theta_i(0)| < \lambda$ 时，证明 $(s_i(\lambda), t_i(\lambda), u_i(\lambda)) = (\theta_i(0)/\lambda, t_i(0), u_i(0))$ 是 $f_i(\lambda) = 0$ 的解。

(f) 令 $\hat{\theta}_i(\lambda_1, \lambda_2)$ ($i = 1, \dots, N$) 为使 (4.31) 最小化的 $\theta_i$。证明 $\hat{\theta}_i(\lambda_1, \lambda_2) = S_{\lambda_1}(\hat{\theta}_i(0, \lambda_2))$。

## 51. 当我们基于练习 50 来最小化 (4.31) 时，在获得 $\lambda = 0$ 的解之后，需要什么过程来获得 $\lambda \neq 0$ 的解？请指定 R 语言函数。

## 52. 在线性回归 Lasso 中，存在一个最小的 $\lambda$，使得没有变量是活跃的。令 $\lambda_0$ 为这样的 $\lambda$。在 LARS 中，它是当 $r_0 := y$ 时 $\langle r_0, x_j \rangle$ 的最大值。令 $\mathcal{S}$ 为活跃变量的索引集。最初，我们有 $\mathcal{S} = j$。在 LARS 中，如果我们减小 $\lambda$ 值，只有活跃变量的系数会增加。证明如果一个索引 $j$ 在 $\lambda$ 处变为活跃，那么对于 $\lambda' \le \lambda$，有
$$< x^{(j)}, r(\lambda) > = \pm \lambda$$
其中 $r(\lambda)$ 是 $\lambda$ 对应的残差，$x^{(j)}$ 表示矩阵 $X$ 的第 $j$ 列。

### 53. 我们按如下方式构建 LARS 函数。填写空白处，并执行该过程。

```r
lars = function(X, y) {
  X = as.matrix(X); n = nrow(X); p = ncol(X); X.bar = array(dim = p)
  for (j in 1:p) {X.bar[j] = mean(X[, j]); X[, j] = X[, j] - X.bar[j]}
  y.bar = mean(y); y = y - y.bar
  scale = array(dim = p)
  for (j in 1:p) {scale[j] = sqrt(sum(X[, j] ^ 2) / n); X[, j] = X[, j] / scale[j]}
  beta = matrix(0, p + 1, p); lambda = rep(0, p + 1)
  for (i in 1:p) {
    lam = abs(sum(X[, i] * y))
    if (lam > lambda[1]) {i.max = i; lambda[1] = lam}
  }
  r = y; index = i.max; Delta = rep(0, p)
  for (k in 2:p) {
    Delta[index] = solve(t(X[, index]) %*% X[, index]) %*%
      t(X[, index]) %*% r / lambda[k - 1]
    u = t(X[, -index]) %*% (r - lambda[k - 1] * X %*% Delta)
    v = -t(X[, -index]) %*% (X %*% Delta)
    t = ## 空白(1) ##
    for (i in 1:(p - k + 1)) if (t[i] > lambda[k]) {lambda[k] = t[i]; i.max = i}
    t = u / (v - 1)
    for (i in 1:(p - k + 1)) if (t[i] > lambda[k]) {lambda[k] = t[i]; i.max = i}
    j = setdiff(1:p, index)[i.max]
    index = c(index, j)
    beta[k, ] = ## 空白(2) ##
    r = y - X %*% beta[k, ]
  }
  for (k in 1:(p + 1)) for (j in 1:p) beta[k, j] = beta[k, j] / scale[j]
  return(list(beta = beta, lambda = lambda))
}
df = read.table("crime.txt"); X = as.matrix(df[, 3:7]); y = df[, 1]
res = lars(X, y)
beta = res$beta; lambda = res$lambda
p = ncol(beta)
plot(0:8000, ylim = c(-7.5, 15), type = "n",
     xlab = "lambda", ylab = "beta", main = "LARS(USA Crime Data)")
abline(h = 0) for (j in 1:p)
lines(lambda[1:(p)], beta[1:(p), j], col = j)
legend("topright",
       legend = c("annual police funding", "people 25 years+ with 4 yrs.
                 of high school",
                 "16--19 year-olds not in highschool and not highschool graduates",
                 "18--24 year-olds in college",
                 "people 25 years+ with at least 4 years of college"),
       col = 1:p, lwd = 2, cex = .8)
```

## 54. 从融合 Lasso 出发，我们考虑扩展公式（广义 Lasso）：对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，$\beta \in \mathbb{R}^p$，以及 $D \in \mathbb{R}^{m \times p}$ ($m \le p$)，我们最小化
$$\frac{1}{2}\|y - X\beta\|^2 + \lambda\|D\beta\|_1. \tag{4.32}$$
为什么普通的线性回归 Lasso 是 (4.32) 的一个特例？普通的融合 Lasso 呢？对于下面的两种情况（趋势滤波），应该给定什么样的 $D$？

-   i. $\frac{1}{2}\sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} |\theta_i - 2\theta_{i+1} + \theta_{i+2}|$
-   ii. $\frac{1}{2}\sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} \left| \frac{\theta_{i+2} - \theta_{i+1}}{x_{i+2} - x_{i+1}} - \frac{\theta_{i+1} - \theta_i}{x_{i+1} - x_i} \right|$ (参见 (4.13)) (4.33)

### 55. 从下面的每个原始问题推导出对偶问题。

(a) 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $\lambda > 0$，寻找使下式最小化的 $\beta \in \mathbb{R}^p$
$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\beta\|_1 \tag{参见 (4.7)}$$
（原始问题）。在 $\|X^T\alpha\|_\infty \le \lambda$ 的条件下，寻找使下式最大化的 $\alpha \in \mathbb{R}^N$
$$\frac{1}{2}\{\|y\|_2^2 - \|y - \alpha\|_2^2\}$$
（对偶问题）。

(b) 对于 $\lambda \ge 0$ 和 $D \in \mathbb{R}^{m \times N}$，寻找使下式最小化的 $\theta \in \mathbb{R}^N$

## 56. 假设我们通过求解对偶问题来解决融合Lasso。令 $\lambda_1$ 和 $i_1$ 分别为 $\|y - D^T\alpha\|_2^2$ 的解 $\hat{\alpha}^{(1)}$ 中绝对值最大的元素及其索引 $i$。对于 $k = 2, \dots, m$，我们执行以下过程来定义序列 $\{\lambda_k\}$、$\{i_k\}$、$\{s_k\}$。对于 $\mathcal{S} := \{i_1, \dots, i_{k-1}\}$，令 $\lambda_k$ 和 $i_k$ 分别为最小化下式的解 $\alpha_{-\mathcal{S}}$ 中绝对值最大的元素及其索引 $i$

$$\frac{1}{2}\|y - \lambda D_{\mathcal{S}}^T s - D_{-\mathcal{S}}^T \alpha_{-\mathcal{S}}\|_2^2$$

（参见 (4.19)）。

如果 $\hat{\alpha}_{i_k} = \lambda_k$，则 $s_{i_k} = 1$，否则 $s_{i_k} = -1$，其中 $D_{\mathcal{S}} \in \mathbb{R}^{k \times p}$、$\alpha_{\mathcal{S}} \in \mathbb{R}^k$ 由对应于 $\mathcal{S}$ 的行组成，而 $D_{-\mathcal{S}} \in \mathbb{R}^{(m-k) \times p}$、$\alpha_{-\mathcal{S}} \in \mathbb{R}^{m-k}$ 由其余行组成。如果我们对 $\alpha_{-\mathcal{S}}$ 求导以最小化该式，解为

$$\alpha_k(\lambda) := \{D_{-\mathcal{S}} D_{-\mathcal{S}}^T\}^{-1} D_{-\mathcal{S}}(y - \lambda D_{\mathcal{S}}^T s)$$

（参见 (4.20)）。

如果我们设 $i \notin \mathcal{S}$ 的元素为 $a_i - \lambda b_i$，那么 $a_i, b_i$ 是什么？此外，我们如何获得 $i_k, \lambda_k$？

### 57. 我们构建一个程序来获取对偶和原始融合Lasso问题的解。填写空白处，并执行该过程。

```r
fused.dual = function(y, D) {
  m = nrow(D)
  lambda = rep(0, m); s = rep(0, m); alpha = matrix(0, m, m)
  alpha[1, ] = solve(D %*% t(D)) %*% D %*% y
  for (j in 1:m) if (abs(alpha[1, j]) > lambda[1]) {
    lambda[1] = abs(alpha[1, j])
    index = j
    if (alpha[1, j] > 0) ## 空白(1) ##
  }
}
```

```r
10  for (k in 2:m) {
11    U = solve(D[-index, ] %*% t(as.matrix(D[-index, , drop = FALSE])))
12    V = D[-index, ] %*% t(as.matrix(D[index, , drop = FALSE]))
13    u = U %*% D[-index, ] %*% y
14    v = U %*% V %*% s[index]
15    t = u / (v + 1)
16    for (j in 1:(m - k + 1)) if (t[j] > lambda[k]) {lambda[k] = t[j]; h = j; r = 1}
17    t = u / (v - 1)
18    for (j in 1:(m - k + 1)) if (t[j] > lambda[k]) {lambda[k] = t[j]; h = j; r = -1}
19    alpha[k, index] = ## 空白(2) ##
20    alpha[k, -index] = ## 空白(3) ##
21    h = setdiff(1:m, index)[h]
22    if (r == 1) s[h] = 1 else s[h] = -1
23    index = c(index, h)
24  }
25  return(list(alpha = alpha, lambda = lambda))
26}
27m = p - 1; D = matrix(0, m, p); for (i in 1:m) {D[i, i] = 1; D[i, i + 1] = -1}
28fused.prime = function(y, D){
29  res = fused.dual(y, D)
30  return(list(beta = t(y - t(D) %*% t(res$alpha)), lambda = res$lambda))
31}
32p = 8; y = sort(rnorm(p)); m = p - 1; s = 2 * rbinom(m, 1, 0.5) - 1
33D = matrix(0, m, p); for (i in 1:m) {D[i, i] = s[i]; D[i, i + 1] = -s[i]}
34par(mfrow = c(1, 2)) res = fused.dual(y, D); alpha =
35res$alpha; lambda = res$lambda
36lambda.max = max(lambda); m =
37nrow(alpha) alpha.min = min(alpha); alpha.max = max(alpha)
38plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(alpha.min, alpha.max),
39     type = "n", xlab = "lambda", ylab = "alpha", main = "对偶问题")
40u = c(0, lambda); v = rbind(0, alpha); for (j in 1:m) lines(u, v[, j], col = j) res = fused.prime(y, D); beta = res$beta
41beta.min = min(beta); beta.max = max(beta)
42plot(0:lambda.max, xlim = c(0, lambda.max), ylim = c(beta.min, beta.max),
43     type = "n", xlab = "lambda", ylab = "beta", main = "原始问题")
44w = rbind(0, beta); for (j in 1:p) lines(u, w[, j], col = j)
45par(mfrow = c(1, 1))
```

### 58. 如果广义Lasso的设计矩阵不是单位矩阵，那么对于 $X^+ := (X^T X)^{-1} X^T$、$	ilde{y} := X X^+ y$、$	ilde{D} := D X^+$，问题简化为最小化
$$\frac{1}{2} \|\tilde{y} - \tilde{D} \alpha\|_2^2.$$
将函数 `fused.dual` 和 `fused.prime` 扩展为 `fused.dual.general` 和 `fused.prime.general`，并执行以下过程。

```r
1  n = 20;  p = 10;  beta = rnorm(p + 1)
2  X = matrix(rnorm(n * p),  n,  p);  y = cbind(1,  X) %*% beta + rnorm(n)
3  # D = diag(p)   ## 二选一使用
4  D = array(dim = c(p - 1,  p))
5  for (i in 1:(p - 1)) {D[i,  ] = 0;  D[i,  i] = 1;  D[i,  i + 1] = -1}
6  par(mfrow = c(1,  2))
7  res = fused.dual.general(X,  y,  D);  alpha = res$alpha;  lambda = res$lambda
8  lambda.max = max(lambda);  m = nrow(alpha)
9  alpha.min = min(alpha);  alpha.max = max(alpha)
10 plot(0:lambda.max,  xlim = c(0,  lambda.max),  ylim = c(alpha.min,  alpha.max),
11      type = "n",  xlab = "lambda",  ylab = "alpha",  main = "对偶问题")
12 u = c(0,  lambda);  v = rbind(0,  alpha);  for (j in 1:m) lines(u,  v[,  j],  col = j)
13 res = fused.prime.general(X,  y,  D);  beta = res$beta
14 beta.min = min(beta);  beta.max = max(beta)
15 plot(0:lambda.max,  xlim = c(0,  lambda.max),  ylim = c(beta.min,  beta.max),
16      type = "n",  xlab = "lambda",  ylab = "beta",  main = "原始问题")
17 w = rbind(0,  beta);  for (j in 1:p) lines(u,  w[,  j],  col = j)
18 par(mfrow = c(1,  1))
```

## 59. 设 $A \in \mathbb{R}^{d \times m}$、$B \in \mathbb{R}^{d \times n}$ 和 $c \in \mathbb{R}^d$。我们假设 $f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，且 $f$ 可微。我们通过向拉格朗日乘子添加常数 $\rho > 0$ 来构造在 $A\alpha + B\beta = c$ 约束下最小化 $f(\alpha) + g(\beta)$ 的问题

$$f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) \to \min \quad (\gamma \in \mathbb{R}^d)$$

写作

$$L_{\rho}(\alpha, \beta, \gamma) := f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) + \frac{\rho}{2}\|A\alpha + B\beta - c\|^2$$
（参见 (4.23)）。

如果我们重复由三个方程表达的更新，在某些条件下可以获得最优解（ADMM，交替方向乘子法）。

$$\begin{cases} \alpha_{t+1} \leftarrow \alpha \in \mathbb{R}^m \text{ 使 } L_{\rho}(\alpha, \beta_t, \gamma_t) \text{ 最小化} \\ \beta_{t+1} \leftarrow \beta \in \mathbb{R}^n \text{ 使 } L_{\rho}(\alpha_{t+1}, \beta, \gamma_t) \text{ 最小化} \\ \gamma_{t+1} \leftarrow \gamma_t + \rho(A\alpha_{t+1} + B\beta_{t+1} - c) \end{cases}$$

假设我们将类似的更新应用于广义Lasso：

$$L_{\rho}(\theta, \gamma, \mu) := \frac{1}{2}\|y - \theta\|_2^2 + \lambda\|\gamma\|_1 + \mu^T(D\theta - \gamma) + \frac{\rho}{2}\|D\theta - \gamma\|^2$$

回答以下问题。

### (a) $A \in \mathbb{R}^{d \times m}$、$B \in \mathbb{R}^{d \times n}$、$c \in \mathbb{R}^d$、$f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 分别是什么？

#### (b) 证明更新由以下给出：

$$\begin{cases} \theta_{t+1} \leftarrow (I + \rho D^T D)^{-1}(y + D^T(\rho \gamma_t - \mu_t)) \\ \gamma_{t+1} \leftarrow \mathcal{S}_{\lambda}(\rho D \theta_{t+1} + \mu_t)/\rho \\ \mu_{t+1} \leftarrow \mu_t + \rho(D \theta_{t+1} - \gamma_{t+1}) \end{cases}$$

提示

$$\frac{\partial L_{\rho}}{\partial \theta} = \theta - y + D^T \mu_t + \rho D^T(D \theta - \gamma_t)$$

$$\frac{\partial L_{\rho}}{\partial \gamma} = -\mu_t + \rho(\gamma - D \theta_{t+1}) + \lambda \begin{cases} 1, & \gamma > 0 \\ [-1, 1], & \gamma = 0 \\ -1, & \gamma < 0 \end{cases}$$

### 60. 填写下面的空白，构建实现广义Lasso的函数 `admm`。

```r
admm = function(y, D, lambda) {
  K = ncol(D); L = nrow(D)
  theta.old = rnorm(K); theta = rnorm(K); gamma = rnorm(L); mu = rnorm(L)
  rho = 1
  while (max(abs(theta - theta.old) / theta.old) > 0.001) {
    theta.old = theta
    theta = ## 空白(1) ##
    gamma = ## 空白(2) ##
    mu = mu + ## 空白(3) ##
  }
  return(theta)
}
```

### 61. 使用练习60，对于以下每种情况，填写空白以执行该过程。

#### (a) (4.33) 中的Lasso（趋势滤波）。数据可从以下地址下载

https://web.stanford.edu/~hastie/StatLearnSparsity_files/DATA/airPollution.txt

```r
## 向量输入 df = read.table("airpollution.txt", header = TRUE)
index = order(df[[3]])
y = df[[1]][index]; N = length(y)
x = df[[3]] + rnorm(N) * 0.01
# 原始数据包含相同的整数值，并添加了一些扰动
x = x[index] ## 设置矩阵 D
D = matrix(0, ncol = N, nrow = N - 2)
for (i in 1:(N - 2)) D[i, ] = 0
for (i in 1:(N - 2)) D[i, i] = 1 / (x[i + 1] - x[i])
for (i in 1:(N - 2)) D[i, i + 1] = -1 / (x[i + 1] - x[i]) - 1 / (x[i + 2] - x[i + 1])
for (i in 1:(N - 2)) D[i, i + 2] = ## 空白(1) ##
## 计算 theta
```

# 第5章
图模型

本章我们探讨从观测数据中估计图模型结构的问题。在图模型中，每个顶点被视为一个变量，边表示它们之间的依赖关系（条件独立性）。特别地，我们假设一种所谓的稀疏情况，即顶点数量大于变量数量。考虑将具有一定程度或更高依赖性的顶点对连接为边的问题。在假设稀疏性的图模型结构估计中，通常使用所谓的无向图，即没有边方向的图。

本章首先介绍图模型的理论，特别是条件独立性的概念和无向图的分离性。然后，我们学习图Lasso算法、使用伪似然进行图模型结构估计以及联合图Lasso。

## 5.1 图模型

本书讨论的图模型与无向图有关。对于 $p \geq 1$，我们定义 $V := \{1, \ldots, p\}$，$E$ 是 $\{\{i, j\} \mid i \neq j, i, j \in V\}$ 的子集。<sup>1</sup> 特别地，$V$ 称为顶点集，其元素称为顶点，$E$ 称为边集，其元素称为边。由它们组成的无向图记为 $(V, E)$。对于 $V$ 的子集 $A, B, C$，当连接 $A, B$ 的所有路径都经过 $C$ 的某个顶点时，称 $C$ 分离 $A$ 和 $B$，记为 $A \perp_E B \mid C$（图5.1）。

<sup>1</sup> 我们不区分 $\{1, 2\}$ 和 $\{2, 1\}$。

红色顶点分离了蓝色和绿色顶点。

![](img/e27da7dcc93efb526ee3284205ed4153_153_0.png)

红色顶点未分离蓝色和绿色顶点。

![](img/e27da7dcc93efb526ee3284205ed4153_153_1.png)

**图5.1** 顶点集 $A$、$B$ 被另一个顶点集分离。上方三个无向图中的蓝色和绿色顶点分别被红色顶点分离和未分离。在上方三个图中，连接绿色和蓝色顶点的任何路径上都有一个红色顶点，而在下方三个图中，至少存在一条连接绿色和蓝色顶点且不包含任何红色顶点的路径。例如，在左下方的图中，两个左侧蓝色顶点可以不经过红色顶点到达绿色顶点。在中下方的图中，两个蓝色和两个绿色顶点可以不经过红色顶点相互连通。在右下方的图中，两个蓝色和一个绿色顶点可以不经过红色顶点相互连通。

在下文中，我们将 $p$ 个随机变量 $X_1, \ldots, X_p$ 与顶点 $1, \ldots, p$ 等同起来，并用无向图 $(V, E)$ 表示它们的条件独立性。

对于变量 $X, Y$，我们将与 $X, Y, (X, Y)$ 相关的事件的概率分别记为 $P(X), P(Y)$ 和 $P(X, Y)$。如果 $P(X)P(Y) = P(X, Y)$，则称 $X, Y$ 独立，记为 $X \perp_P Y$。类似地，我们将与 $(X, Y, Z)$ 相关的事件的概率记为 $P(X, Y, Z)$。如果 $P(X, Z)P(Y, Z) = P(X, Y, Z)P(Z)$，则称 $X, Y$ 在给定 $Z$ 的条件下独立，记为 $X \perp_P Y \mid Z$。

图模型通过以下图表达多个条件独立性（CI）关系：对于 $\{X_1, \ldots, X_p\}$ 的不相交子集 $X_A, X_B, X_C$，边连接的方式满足

$$X_A \perp_P X_B \mid X_C \iff A \perp_E B \mid C .$$

然而，一般来说，对于某些概率 $P$，这样的边集 $E$ 可能不存在于 $(V, E)$ 中。

**例45** 设 $X, Y$ 是等概率取零和一的随机变量，并假设 $Z$ 是 $X + Y$ 除以二的余数。由于 $(X, Y)$ 等概率取四个值，我们有

$P(X)P(Y) = P(X, Y)$

并发现 $X, Y$ 独立。然而，$(X, Z)$、$(Y, Z)$、$(X, Y, Z)$ 中的每一个都等概率取四个值，而 $Z$ 等概率取两个值。因此，我们有

$P(X, Z)P(Y, Z) = \frac{1}{4} \cdot \frac{1}{4} \neq \frac{1}{4} \cdot \frac{1}{2} = P(X, Y, Z)P(Z)$，

这意味着 $X, Y$ 在给定 $Z$ 的条件下不独立。从 (5.1) 中的蕴含关系 $\Longleftarrow$，我们发现 $X, Z, Y$ 不按此顺序连接。如果我们知道 $Z$ 的值，那么我们也知道 $X = Y$ 还是 $X \neq Y$，这意味着它们在给定 $Z$ 的条件下不独立。此外，$(X, Z)$ 和 $(Y, Z)$ 都不独立，它们应该作为边连接。因此，我们需要连接所有三条边，尽管该图无法表达 $X \perp_P Y$。因此，我们无法通过任何无向图区分本例中的CI关系与不存在非平凡CI关系的情况。

然而，如果我们连接所有边，(5.1) 中的蕴含关系 $\Longleftarrow$ 平凡成立。我们称概率 $P$ 的一个无向图是 $P$ 的马尔可夫网络，如果边的数量最小且 (5.1) 中的蕴含关系 $\Longleftarrow$ 成立。

然而，对于高斯变量，我们可以从协方差矩阵 $\Sigma \in \mathbb{R}^{p \times p}$ 获得CI性质。为简单起见，我们假设变量的均值为零。设 $\Theta$ 为 $\Sigma$ 的逆矩阵，并将概率密度矩阵写为

$f(x) = \sqrt{\frac{\det \Theta}{(2\pi)^p}} \exp \left\{ -\frac{1}{2} x^T \Theta x \right\} \quad (x \in \mathbb{R}^p)$。

那么，$\{1, \dots, p\}$ 的不相交子集 $A, B, C$ 条件独立的充分必要条件是

$f_{A \cup C}(x_{A \cup C}) f_{B \cup C}(x_{B \cup C}) = f_{A \cup B \cup C}(x_{A \cup B \cup C}) f_C(x_C)$ (5.2)

对于任意 $x \in \mathbb{R}^p$，这等价于

$- \log \det \Sigma_{A \cup C} - \log \det \Sigma_{B \cup C} + \log \det \Sigma_{A \cup B \cup C} + \log \det \Sigma_C$
$= x_{A \cup C}^T \Theta_{A \cup C} x_{A \cup C} + x_{B \cup C}^T \Theta_{B \cup C} x_{B \cup C} - x_{A \cup B \cup C}^T \Theta_{A \cup B \cup C} x_{A \cup B \cup C} - x_C^T \Theta_C x_C$ (5.3)

对于任意 $x \in \mathbb{R}^p$，其中 $\Theta_S, x_S$ 分别是 $\Theta, x$ 中对应于集合 $S \subseteq \{1, \dots, p\}$ 的元素。在右侧的 $x_{A \cup B \cup C}^T \Theta_{A \cup B \cup C} x_{A \cup B \cup C}$ 中，$x_i \Theta_{i,j} x_j$（$i \in A$，$j \in B$）的值应为零，因为它们在左侧缺失。因此，我们需要 $\Theta$ 中由 $i \in A, j \in B$ 和 $i \in B, j \in A$ 索引的元素 $\Theta_{AB}, \Theta_{BA}$ 为零。另一方面，如果 $\Theta_{AB} = \Theta_{BA} = 0$，则 (5.3) 的两边都为零（命题15）。

### 命题15 (Lauritzen, 1996[18])

$\Theta_{AB} = \Theta_{BA}^T = 0 \implies \det \Sigma_{A \cup C} \det \Sigma_{B \cup C} = \det \Sigma_{A \cup B \cup C} \det \Sigma_C$

证明见附录。

### 例46

因为 $\Theta = \begin{bmatrix} \theta_{1,1} & 0 & \theta_{1,3} \\ 0 & \theta_{2,2} & \theta_{2,3} \\ \theta_{1,3} & \theta_{2,3} & \theta_{3,3} \end{bmatrix}$ 意味着

$\Sigma = \frac{1}{\det \Theta} \begin{bmatrix} \theta_{2,2}\theta_{3,3} - \theta_{2,3}^2 & \theta_{1,3}\theta_{2,3} & -\theta_{1,3}\theta_{2,2} \\ \theta_{1,3}\theta_{2,3} & \theta_{1,1}\theta_{3,3} - \theta_{1,3}^2 & -\theta_{2,3}\theta_{1,1} \\ -\theta_{1,3}\theta_{2,2} & -\theta_{2,3}\theta_{1,1} & \theta_{1,1}\theta_{2,2} \end{bmatrix}$，

我们有

$\det \Sigma_{\{1,3\}} \det \Sigma_{\{2,3\}}$
$= \frac{1}{(\det \Theta)^2} \{(\theta_{2,2}\theta_{3,3} - \theta_{2,3}^2)\theta_{1,1}\theta_{2,2} - \theta_{1,3}^2\theta_{2,2}^2\} \cdot \frac{1}{(\det \Theta)^2} \{(\theta_{1,1}\theta_{3,3} - \theta_{1,3}^2)\theta_{1,1}\theta_{2,2} - \theta_{2,3}^2\theta_{1,1}^2\}$
$= \frac{1}{(\det \Theta)^4} \theta_{1,1}\theta_{2,2}(\theta_{1,1}\theta_{2,2}\theta_{2,3} - \theta_{1,1}\theta_{2,3}^2 - \theta_{2,2}\theta_{1,3}^2)^2$
$= \frac{\theta_{1,1}\theta_{2,2}}{(\det \Theta)^2} = \det \Sigma_{\{3\}} \det \Sigma_{\{1,2,3\}}$

因此，如果 $X_1, \dots, X_p$ 是高斯分布，我们有 $\Theta_{AB} = \Theta_{BA}^T = 0 \iff (5.3)$。因此，我们有以下命题。

### 命题16

如果 $X_1, \dots, X_p$ 是高斯分布，我们有

$\Theta_{AB} = \Theta_{BA}^T = 0 \iff 存在 C \subseteq \{1, 2, \dots, p\} 使得 X_A \perp_P X_B \mid X_C$。

特别地，对于 $D \cap (A \cup B) = \phi$，我们有

$X_A \perp_P X_B \mid X_C, C \subseteq D \implies X_A \perp_P X_B \mid X_D$。

正如我们在例45中看到的，$X \perp_P Y$ 并不意味着 $X \perp_P Y \mid Z$。然而，对于高斯分布，根据命题16，不存在这样的例子。该命题在本章中很有用（图5.2）。

### 命题17 (Pearl and Paz, 1985)

假设我们构造一个无向图 $(V, E)$，使得对于 $i, j \in V$ 和 $S \subseteq V$，$\{i, j\} \in E \iff X_i \perp_P X_j \mid X_S$。那么，对于 $V$ 的所有不相交子集 $A, B, C$，$X_A \perp_P X_B \mid X_C \iff A \perp_E B \mid C$ 当且仅当概率 $P$ 满足以下条件：

$X_A \perp_P X_B \mid X_C \iff X_B \perp_P X_A \mid X_C$

(5.4)

## 5.1 图模型

马尔可夫网络

精度矩阵 $\Theta$

![](img/e27da7dcc93efb526ee3284205ed4153_156_0.png)

图 5.2 在命题17中，对于高斯变量，马尔可夫网络中每条边的存在性等价于精度矩阵中对应元素的非零性。左右两侧的红、蓝、绿、黄、黑、粉色相互对应。

$X_A \perp_P (X_B \cup X_D) \mid X_C \Longrightarrow X_A \perp_P X_B \mid X_C, X_A \perp_P X_D \mid X_C$ (5.5)

$X_A \perp_P (X_C \cup X_D) \mid X_B, X_A \perp_E X_D \mid (X_B \cup X_C) \Longrightarrow X_A \perp_E (X_B \cup X_D) \mid X_C$ (5.6)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D)$ (5.7)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_k \mid X_C$ 或 $X_k \perp_E X_B \mid X_C$ (5.8)

其中 $k \notin A \cup B \cup C$，且每个方程中的 $A, B, C, D$ 是 $V$ 的互不相交子集。

证明见附录。

我们声称高斯分布 $P$ 满足 (5.4)–(5.8)，这意味着如果我们构造一个无向图 $(V, E)$，使得对于 $i, j \in V$ 和 $S \subseteq V$，有 $\{i, j\} \in E \Longleftrightarrow X_i \perp_P X_j \mid X_S$，那么 $X_A \perp_P X_B \mid X_C \Longleftrightarrow A \perp_E B \mid C$。

在这五个关系中，前三个对任何概率模型都成立。第四个对于来自命题16的高斯分布是成立的。我们只需证明最后一个关系对高斯分布成立。如果 $k \in A$ 或 $k \in B$，则该关系显然成立。如果 $X_A \perp X_k|C$ 和 $X_B \perp X_k|C$ 都不成立，则与 $X_A \perp A_B|X_C$ 矛盾，因为该分布是高斯分布。

在本章中，我们考虑从由 $p$ 个变量 $X_1, \dots, X_p$ 的 $N$ 个元组组成的观测值 $X \in \mathbb{R}^{N \times p}$ 中估计马尔可夫网络的边集 $E$。根据命题17，我们只需要估计精度矩阵 $\Theta$，即协方差矩阵的逆。如果我们将观测值 $X$ 的每个元素写为 $x_{i,j}$，那么对于 $\bar{x}_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}$，人们可能会考虑计算样本协方差矩阵 $S = (s_{i,j})$，其元素为 $s_{i,j} := \frac{1}{N} \sum_{i=1}^N (x_{i,j} - \bar{x}_j)^2$，并检验每个元素是否为零。

然而，我们立即发现这个过程会导致问题。首先，矩阵 $S$ 并不总是可逆的。特别是在稀疏情况下，我们假设变量数 $p$ 相对于样本数 $N$ 较大，例如在 $N = 100$ 个病例/对照的 $p = 10, 000$ 个基因表达数据中寻找哪些基因影响疾病时。$S$ 是非负定的，可以使用矩阵 $A \in \mathbb{R}^{N \times p}$ 表示为 $A^T A$。如果 $p > N$，那么 $S \in \mathbb{R}^{p \times p}$ 的秩最多为 $N (< p)$，因此 $S$ 不是非奇异的。

即使 $p < N$，由于我们是从样本估计 $\Theta$，即使 $X_A \perp\!\!\!\!\perp X_B \mid X_C$，$S_{AB}$ 中对应于 $\Theta_{AB}$ 的所有元素恰好为零的可能性也很小。因此，如果不应用任何类似统计检验的方法，我们就无法推断出正确的结论。

## 5.2 图 Lasso

在上一节中，在 $p > N$ 的情况下，我们观察到即使我们正确估计了样本协方差矩阵 $S$，也无法获得 $X_1, \ldots, X_p$ 之间条件独立关系的正确估计。在本节中，我们使用 Lasso 来考虑区分每个元素 $\Theta_{i,j}$ 是否为零（图 Lasso [12]）。

我们首先注意到，如果我们将 $p$ 个变量的高斯密度函数表示为 $f_{\Theta}(x_1, \ldots, x_p)$，则对数似然可以计算为

$$\frac{1}{N} \sum_{i=1}^N \log f_{\Theta}(x_{i,1}, \ldots, x_{i,p})$$
$$= \frac{1}{2} \log \det \Theta - \frac{p}{2} \log(2\pi) - \frac{1}{2N} \sum_{i=1}^N \sum_{j=1}^p \sum_{k=1}^p x_{i,j} \theta_{j,k} x_{i,k}$$
$$= \frac{1}{2} \{\log \det \Theta - p \log(2\pi) - \text{trace}(S\Theta)\}, \quad (5.9)$$

其中我们使用了

$$\frac{1}{N} \sum_{i=1}^N \sum_{j=1}^p \sum_{k=1}^p x_{i,j} \theta_{j,k} x_{i,k} = \sum_{j=1}^p \sum_{k=1}^p \theta_{j,k} \frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,k} = \sum_{j=1}^p \sum_{k=1}^p s_{j,k} \theta_{j,k}.$$

接下来，我们用 $\lambda \ge 0$ 对 (5.9) 进行 L1 正则化。注意，关于非负定 $\Theta$ 最大化

$$\frac{1}{N} \sum_{i=1}^{N} \log f_{\Theta}(x_i) - \frac{1}{2} \lambda \sum_{j \neq k} |\theta_{j,k}|$$

等价于

$$\log \det \Theta - \text{trace}(S\Theta) - \lambda \sum_{j \neq k} |\theta_{j,k}| \, .$$

在下文中，为简单起见，我们将矩阵 $A$ 的行列式写为 $|A|$ 或 $\det A$。

通常，如果我们用 $A_{i,j}$ 表示从矩阵 $A \in \mathbb{R}^{p \times p}$ 中移除第 $i$ 行和第 $j$ 列得到的矩阵，那么我们有

$$\sum_{j=1}^{p} (-1)^{k+j} a_{i,j} |A_{k,j}| = \begin{cases} |A|, & i = k \\ 0, & i \neq k \end{cases} \, .$$

假设 $|A| \neq 0$。如果 $B$ 是一个矩阵，其 $(j, k)$ 元素为 $b_{j,k} = (-1)^{k+j} |A_{k,j}| / |A|$，那么 $AB$ 是单位矩阵。事实上，根据 (5.11)，我们有

$$\sum_{j=1}^{p} a_{i,j} b_{j,k} = \sum_{j=1}^{p} a_{i,j} (-1)^{k+j} \frac{|A_{k,j}|}{|A|} = \begin{cases} 1, & i = k \\ 0, & i \neq k \end{cases} \, .$$

此后，我们将这样的矩阵 $B$ 表示为 $A^{-1}$。然后，我们注意到 $|A|$ 关于 $a_{i,j}$ 的导数是 $(-1)^{i+j} |A_{i,j}|$。事实上，我们观察到，如果在 (5.11) 中令 $i = k$，那么 $|A|$ 中 $a_{i,j}$ 的系数是 $(-1)^{i+j} |A_{i,j}|$。此外，如果我们将 $\text{trace}(S\Theta) = \sum_{i=1}^{p} \sum_{j=1}^{p} s_{i,j} \theta_{i,j}$ 对 $\Theta$ 的 $(k, h)$ 元素 $\theta_{k,h}$ 求导，它就变成 $S$ 的 $(k, h)$ 元素 $s_{k,h}$。而且，如果我们将 $\log \det \Theta$ 对 $\theta_{k,h}$ 求导，我们有

$$\frac{\partial \log |\Theta|}{\partial \theta_{k,h}} = \frac{1}{|\Theta|} \frac{\partial |\Theta|}{\partial \theta_{k,h}} = \frac{1}{|\Theta|} (-1)^{k+h} |\Theta_{k,h}| \, ,$$

这是 $\Theta^{-1}$ 的 $(h, k)$ 元素。因为 $\Theta$ 是对称的，所以 $\Theta^{-1}$ 也是对称的：

$$\Theta^T = \Theta \implies (\Theta^{-1})^T = (\Theta^T)^{-1} = \Theta^{-1} \, .$$

因此，使 (5.10) 最大化的 $\Theta$ 是以下方程的解

$$\Theta^{-1} - S - \lambda \Psi = 0 \, ,$$

其中 $\Psi = (\psi_{j,k})$ 在 $j = k$ 时 $\psi_{j,k} = 0$，否则

$$\psi_{j,k} = \begin{cases} 1, & \theta_{j,k} > 0 \\ [-1, 1], & \theta_{j,k} = 0 \\ -1, & \theta_{j,k} < 0 \end{cases}$$

该解可以通过构建非负定问题的拉格朗日乘子并应用 KKT 条件获得：

$$-\log \det \Theta + \text{trace}(S\Theta) + \lambda \sum_{j \neq k} |\theta_{j,k}| + <\Gamma, \Theta> \rightarrow \min$$

1. $\Theta \succeq 0$
2. $\Gamma \succeq 0, \Theta^{-1} - S - \lambda \Psi + <\Gamma, \partial \Theta> = 0$
3. $<\Gamma, \Theta> = 0$

其中 $A \succeq 0$ 表示 $A$ 是非负定的，$<A, B>$ 表示矩阵 $A, B$ 的内积 $\text{trace}(A^T B)$。因为 $\Gamma, \Theta \succeq 0$，$<\Gamma, \Theta> = 0$ 意味着 $\text{trace}(\Theta \Gamma) = \text{trace}(\Gamma^{1/2} \Theta \Gamma^{1/2}) = 0$，这进一步意味着 $\Gamma = 0$，因为 $\Gamma^{1/2} \Theta \Gamma^{1/2} \succeq 0$。因此，我们得到 (5.7)。

接下来，我们得到 (5.12) 的解 $\Theta$。令 $W$ 为 $\Theta$ 的逆矩阵。将矩阵 $\Psi, \Theta, S, W \in \mathbb{R}^{p \times p}$ 分解，左上角元素的大小为 $(p-1) \times (p-1)$，我们写为

$$\Psi = \begin{bmatrix} \Psi_{1,1} & \psi_{1,2} \\ \psi_{2,1} & \psi_{2,2} \end{bmatrix}, \quad S = \begin{bmatrix} S_{1,1} & s_{1,2} \\ s_{2,1} & s_{2,2} \end{bmatrix}, \quad \Theta = \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix}$$

$$\begin{bmatrix} W_{1,1} & w_{1,2} \\ w_{2,1} & w_{2,2} \end{bmatrix} \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix} = \begin{bmatrix} I_{p-1} & 0 \\ 0 & 1 \end{bmatrix}, \quad (5.13)$$

其中我们假设 $\theta_{2,2} > 0$。如果 $\Sigma$ 是正定的，那么 $\Theta$ 的特征值是 $\Sigma$ 特征值的倒数，并且 $\Theta$ 是正定的。因此，如果我们用前 $p-1$ 个分量和第 $p$ 个分量为零和一的向量相乘，那么该值（二次型）应该是正的。

然后，从 (5.12) 两边的右上部分，我们有

$$w_{1,2} - s_{1,2} - \lambda \psi_{1,2} = 0 \quad (5.14)$$

其中 $\Theta^{-1}$ 的右上部分是 $w_{1,2}$。从 (5.13) 两边的右上部分，我们有

$$W_{1,1} \theta_{1,2} + w_{1,2} \theta_{2,2} = 0. \quad (5.15)$$

如果我们令 $\beta = \begin{bmatrix} \beta_1 \\ \vdots \\ \beta_{p-1} \end{bmatrix} := -\frac{\theta_{1,2}}{\theta_{2,2}}$，那么根据 (5.14), (5.15)，我们得到以下方程：

## 5.2 图形套索

$W_{1,1}\beta - s_{1,2} + \lambda \phi_{1,2} = 0$ (5.16)

$w_{1,2} = W_{1,1}\beta$, (5.17)

其中，$\phi_{1,2} \in \mathbb{R}^{p-1}$ 的第 $j$ 个元素为 $\begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$。实际上，$\psi_{1,2} \in \mathbb{R}^{p-1}$ 的每个元素由 $\theta_{1,2}$ 的符号（正/负/零）决定。此外，即使我们翻转符号 $[-1, 1]$，其值也包含在 $[-1, 1]$ 中。由 $\theta_{2,2} > 0$ 可知，$\beta$ 和 $\theta_{1,2}$ 中元素的符号相反，因此我们有 $\psi_{1,2} = -\phi_{1,2}$。

我们按如下方式求解 (5.12)：首先，求解 (5.16) 得到 $\beta$，将其代入 (5.17) 得到 $w_{1,2}$，由于对称性，它与 $w_{2,1}$ 相同。我们重复此过程，改变 $W_{1,1}$ 和 $w_{1,2}$ 的位置。对于 $j = 1, \dots, p$，$W_{1,1}$ 被视为 $W$，但排除第 $j$ 行和第 $j$ 列；$w_{1,2}$ 是 $W$ 的第 $j$ 列，但排除第 $j$ 个元素（图 5.3）。

如果我们输入 $A := W_{1,1} \in \mathbb{R}^{(p-1) \times (p-1)}$，$b = s_{1,2} \in \mathbb{R}^{p-1}$，以及 $c_j := b_j - \sum_{k \neq j} a_{j,k} \beta_k$，那么满足 (5.16) 的每个 $\beta_j$ 计算如下：

$\beta_j = \begin{cases} \frac{c_j - \lambda}{a_{j,j}}, & c_j > \lambda \\ 0, & -\lambda < c_j < \lambda \\ \frac{c_j + \lambda}{a_{j,j}}, & c_j < -\lambda \end{cases}$ (5.18)

在最后阶段，对于 $j = 1, \dots, p$，如果我们执行以下一个循环，就可以得到 $\Theta$ 的估计值：

$\theta_{2,2} = [w_{2,2} - w_{1,2}\beta]^{-1}$ (5.19)

$\theta_{1,2} = -\beta \theta_{2,2}$, (5.20)

其中 (5.19) 由 (5.13) 和 $\beta = -\theta_{1,2}/\theta_{2,2}$ 推导得出。

$$\theta_{2,2}(w_{2,2} - w_{1,2}\beta) = \theta_{2,2}w_{2,2} - \theta_{2,2}w_{1,2}(-\theta_{1,2}/\theta_{2,2}) = 1$$

例如，我们可以构建以下过程。

```r
inner.prod = function(x, y) return(sum(x * y))  ## already appeared
soft.th = function(lambda, x) return(sign(x) * pmax(abs(x) - lambda, 0))  ## already appeared
graph.lasso = function(s, lambda = 0) {
  W = s; p = ncol(s); beta = matrix(0, nrow = p - 1, ncol = p)
  beta.out = beta; eps.out = 1
  while (eps.out > 0.01) {
    for (j in 1:p) {
      a = W[-j, -j]; b = s[-j, j]
      beta.in = beta[, j]; eps.in = 1
      while (eps.in > 0.01) {
        for (h in 1:(p - 1)) {
          cc = b[h] - inner.prod(a[h, -h], beta[-h, j])
          beta[h, j] = soft.th(lambda, cc) / a[h, h]
        }
        eps.in = max(beta[, j] - beta.in); beta.in = beta[, j]
      }
      W[-j, j] = W[-j, -j] %*% beta[, j]
    }
    eps.out = max(beta - beta.out); beta.out = beta
  }
  theta = matrix(nrow = p, ncol = p)
  for (j in 1:p) {
    theta[j, j] = 1 / (W[j, j] - W[j, -j] %*% beta[, j])
    theta[-j, j] = -beta[, j] * theta[j, j]
  }
  return(theta)
}
```

**示例 47** 我们通过连接满足 $\theta_{s,t} \neq 0$ 的 $s, t$ 来构建一个无向图，其中边表示这种关系。为此，我们基于 $\Theta = (\theta_{s,t})$（其值是先验已知的）生成由 $N = 100$ 个 $p = 5$ 个变量的元组组成的数据。

```r
library(MultiRNG)
Theta = matrix(c(  2,  0.6,    0,    0,  0.5,  0.6,    2, -0.4,  0.3,
                  0,    0, -0.4,    2,
                       -0.2,    0,    0,  0.3, -0.2,    2, -0.2,  0.5,    0,
                  0, -0.2,    2),
               nrow = 5)
Sigma = solve(Theta)
meanvec = rep(0, 5)
dat = draw.d.variate.normal(no.row = 20, d = 5, mean.vec = meanvec,
                           cov.mat = Sigma)
# average: mean.vec, cov matric: cov.mat, sample #: no.row, variable #: d
s = t(dat) %*% dat / nrow(dat)
```

## 5.2 图形套索

对于这些数据，我们使用 R 语言函数 `graph.lasso` 来检测是否存在边，该函数识别矩阵 Theta 的每个元素是否为零。

```
Theta
```

```
     [,1] [,2] [,3] [,4] [,5]
[1,]  2.0  0.6  0.0  0.0  0.5
[2,]  0.6  2.0 -0.4  0.3  0.0
[3,]  0.0 -0.4  2.0 -0.2  0.0
[4,]  0.0  0.3 -0.2  2.0 -0.2
[5,]  0.5  0.0  0.0 -0.2  2.0
```

```
graph.lasso(s)
```

```
     [,1]        [,2]        [,3]        [,4]        [,5]
[1,]  2.1854523  0.49532753 -0.12472222 -0.04480949  0.46042784
[2,]  0.4962869  1.75439746 -0.2578557  0.17696543 -0.04818041
[3,] -0.1258535 -0.25806533  2.0279864 -0.47076829  0.13461843
[4,] -0.0435247  0.17742249 -0.4710045  2.22329991 -0.45533867
[5,]  0.4595971 -0.04867342  0.1350065 -0.45560256  2.20517785
```

```
graph.lasso(s, lambda = 0.015)
```

```
     [,1]        [,2]        [,3]        [,4]        [,5]
[1,]  2.12573980  0.4372959 -0.06516687  0.0000000  0.39343910
[2,]  0.43823782  1.7088250 -0.17041729  0.1011818  0.00000000
[3,] -0.06538542 -0.1708783  1.97559922 -0.3728077  0.04907338
[4,]  0.00000000  0.1010347 -0.37528158  2.1517477 -0.34531269
[5,]  0.39473905  0.0000000  0.04930174 -0.3453602  2.14001693
```

```
graph.lasso(s, lambda = 0.03)
```

```
     [,1]        [,2]        [,3]        [,4]        [,5]
[1,]  2.0764031  0.37682657 -0.0002649865  0.00000000  0.3254736
[2,]  0.3769137  1.67661814 -0.0963712162  0.03264331  0.0000000
[3,]  0.0000000 -0.09711355  1.9435147152 -0.29372726  0.0000000
[4,]  0.0000000  0.03199325 -0.2935709011  2.10377862 -0.2659885
[5,]  0.3271177  0.0000000  0.0000000000 -0.26606666  2.0965524
```

```
graph.lasso(s, lambda = 0.05)
```

| | [,1] | [,2] | [,3] | [,4] | [,5] |
|---|---|---|---|---|---|
| [1,] | 2.0259641 | 0.30684893 | 0.00000000 | 0.0000000 | 0.2421536 |
| [2,] | 0.3068663 | 1.64928815 | -0.03096349 | 0.0000000 | 0.0000000 |
| [3,] | 0.0000000 | -0.03157345 | 1.91889676 | -0.2112410 | 0.0000000 |
| [4,] | 0.0000000 | 0.00000000 | -0.21143915 | 2.0642104 | -0.1808793 |
| [5,] | 0.2423494 | 0.00000000 | 0.00000000 | -0.1809381 | 2.0549861 |

对于上述生成的数据，我们在图 5.4 中绘制了 $\lambda = 0, 0.015, 0.03, 0.05$ 的无向图。我们观察到，$\lambda$ 的值越大，图中的边数就越多。

在实际的图形套索数据处理中，通常使用 `glasso` R 包（使用选项 `rho` 来指定 $\lambda$）。在本书中，我们构建了函数 `graphical.lasso`，但该过程并未针对更精细的细节进行优化。在本节的剩余部分，我们将使用 `glasso`。

**示例 48** 我们可以通过 `glasso` 执行与示例 47 相同的过程。

```r
library(glasso)
solve(s); glasso(s, rho = 0); glasso(s, rho = 0.015)
glasso(s, rho = 0.030); glasso(s, rho = 0.045)
```

当我们使用 R 语言数值数据的图形输出时，对于有向图和无向图，都使用 `igraph` R 包。使用该包，我们从大小为 $p$ 的对称矩阵 $A = (a_{i,j})$ 绘制一个无向图，其中当且仅当 $a_{i,j} \neq 0$ 时，$(i, j)$ 相连。此外，我们使用它从精度矩阵 $\Theta$ 绘制无向图。例如，我们可以构建以下函数 `adj`。

```r
library(igraph)
adj = function(mat) {
  p = ncol(mat); ad = matrix(0, nrow = p, ncol = p)
  for (i in 1:(p - 1)) for (j in (i + 1):p) {
    if (mat[i, j] == 0) ad[i, j] = 0 else ad[i, j] = 1
  }
  g = graph.adjacency(ad, mode = "undirected")
  plot(g)
}
```

**图 5.4** 在示例 47 中，我们固定一个无向图并基于该图生成数据。从这些数据中，我们从样本中估计无向图。我们观察到，$\lambda$ 的值越大，图中的边数就越多。

**图 5.5** 我们绘制了 $\lambda = 0.75$ 时前 200 个基因的 `glasso` 输出。为了显示，我们使用了绘图应用程序（Cytoscape）而不是 `igraph`。

然而，很难在一次显示中绘制具有数百个顶点的图。特别是在 `igraph` 包中，即使缩小顶点大小，顶点和边也会重叠。因此，可能更适合仅使用 R 过程来获取邻接矩阵，而使用其他绘图软件程序来显示图。$^2$ 使用此方法，如果显示用于论文提交、重要演示等，使用应用软件甚至更好。可以说，图形模型结构估计的任务是获取图的数学描述，而不是显示图本身。

**示例 49** *（乳腺癌）* 我们对数据集 breast-cancer.csv（$N = 250$，$p = 1000$）执行图形套索。该过程的目的是寻找乳腺癌患者基因表达之间的关系。当我们执行以下程序时，我们观察到 $\lambda$ 的值越小，执行时间越长。我们绘制了 $\lambda = 0.75$ 时前 200 个基因（共 $p = 1000$ 个）的 `glasso` 输出（图 5.5）。执行使用以下代码进行。

library(glasso); library(igraph)
df = read.csv("breastcancer.csv")
w = matrix(nrow = 250, ncol = 1000)
for (i in 1:1000) w[, i] = as.numeric(df[[i]])
x = w; s = t(x) %*% x / 250
fit = glasso(s, rho = 0.75); sum(fit$wi == 0)
y = NULL; z = NULL
for (i in 1:999) for (j in (i + 1):1000) if (fit$wi[i, j] != 0) {y = c(y, i); z = c(z, j)}
edges = cbind(y, z)
write.csv(edges, "edges.csv")

无向图的边存储在 edges.csv 中。我们将该文件输入到 Cytoscape 中以获得输出。

尽管到目前为止，我们已经讨论了图形 Lasso 的算法，但尚未提及如何设置 $\lambda$ 的值，以及图形 Lasso 在大样本量 $N$ 下的正确性（缺失/多余的边和参数估计）。

Ravikumar 等人 2011 [23] 提出了一个理论上保证图形 Lasso 过程正确性的结果：存在一个参数 $\alpha$ 和由 $\Theta$ 确定的函数 $f, g$，使得当 $\lambda$ 为 $f(\alpha)/\sqrt{N}$ 时，

1.  $\Theta - \hat{\Theta}$ 的最大元素的上界为 $g(\alpha)/\sqrt{N}$ 的概率可以任意小，并且
2.  $\Theta$ 和 $\hat{\Theta}$ 中的边集一致的概率可以任意大

随着样本量 $N$ 的增长，其中 $\hat{\Theta}$ 是通过图形 Lasso 获得的 $\Theta$ 的估计值。

尽管该论文建议 $\lambda$ 应为 $O(1/\sqrt{N})$，但参数 $\alpha$ 未知且无法从 $N$ 个样本中估计，这意味着无法获得保证正确性的 $\lambda$。此外，该理论假设了 $\alpha$ 的一个范围，我们无法从样本中得知该条件是否满足。即使已知 $\lambda$ 值，该论文也未证明 $\lambda$ 的选择是最优的。然而，参考文献 [23] 声称，对于大的 $N$，在广泛的 $\alpha$ 范围内可以获得一致性，并且参数估计随 $O(1/\sqrt{N})$ 改进。

## 5.3 基于准似然的图模型估计

如果响应是连续和离散变量，我们可以通过线性和逻辑回归推断相关的协变量。此外，每个协变量可以是离散的或连续的。

对于响应 $X_i$，如果协变量是 $X_k$ ($k \in \pi_i \subseteq \{1, \dots, p\} \setminus \{i\}$)，我们考虑子集 $\pi_i$ 为 $X_i$ 的父集。即使我们获得了最优父集，我们也无法最大化数据的（正则化）似然。如果图具有树/森林结构，并且我们从根到叶寻找父集，则可能获得精确的似然。然而，我们可能会想知道根应该在哪里，为什么我们可能人为地假设这种结构等。

因此，为了近似实现最大化似然，我们独立地获取每个顶点（响应）的父集 $\pi_i$ ($i = 1, \dots, p$)。我们可以选择以下之一：

1.  $j \in \pi_i$ 且 $i \in \pi_j \implies$ 将 $i, j$ 连接为一条边（AND 规则）
2.  $j \in \pi_i$ 或 $i \in \pi_j \implies$ 将 $i, j$ 连接为一条边（OR 规则），

其中，对于每个响应，$\lambda$ 的选择可能不同。

尽管这种准似然方法 [20] 可能没有理论依据，但它可以应用于一般情况，与图形 Lasso 相比：

1.  $p$ 个变量上的分布可能不是高斯分布
2.  $p$ 个变量中的一些可能是离散的。

该方法的一个缺点是，当 $\lambda$ 较小时，特别是对于大的 $p$，与图形 Lasso 相比，它相当耗时。

如果我们使用 R 语言实现，我们可以使用 `glmnet` 包：选项 `family = "gaussian"`（默认）、`family = "binomial"` 和 `family = "multinomial"` 分别用于连续、二元和多元变量。

**示例 50** 我们使用 `glmnet` 通过准似然方法为乳腺癌数据集生成一个图。在下面，我们检查 AND 和 OR 规则之间的差异。尽管数据包含 1,000 个变量，但我们只执行前 $p = 50$ 个变量。然后，AND 和 OR 规则之间的差异无法看出。对于 $\lambda = 0.1$，在 $p(p - 1)/2 = 1,225$ 个候选边中有 243 条边（图 5.6，左）。

```r
library(glmnet)
df = read.csv("breastcancer.csv")
n = 250; p = 50; w = matrix(nrow = n, ncol = p)
for (i in 1:p) w[, i] = as.numeric(df[[i]])
x = w[, 1:p]; fm = rep("gaussian", p); lambda = 0.1
fit = list()
for (j in 1:p) fit[[j]] = glmnet(x[, -j], x[, j], family = fm[j],
    lambda = lambda)
ad = matrix(0, p, p)
for (i in 1:p) for (j in 1:(p - 1)) {
    k = j
    if (j >= i) k = j + 1
    if (fit[[i]]$beta[j] != 0) ad[i, k] = 1 else ad[i, k] = 0
}
#### AND
for (i in 1:(p - 1)) for (j in (i + 1):p) {
    if (ad[i, j] != ad[i, j]) {ad[i, j] = 0; ad[j, i] = 0}
}
u = NULL; v = NULL
for (i in 1:(p - 1)) for (j in (i + 1):p) {
    if (ad[i, j] == 1) {u = c(u, i); v = c(v, j)}
}
u
```

```
[1] 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2
[23] 2 2 3 3 3 3 3 3 3 3 3 3 4 4 4 4 4 4 4 5 5 5
[199] 30 30 31 31 31 31 31 31 31 32 32 33 33 34 34 34 35 35 36 36 36 37
[221] 37 37 38 38 38 38 38 38 40 40 42 42 43 43 43 44 44 45 45 47 47 47 49
```

```r
v
```

```
[1] 2 12 13 18 22 23 24 28 41 46 48 50 4 5 10 16 18 21 23 26 27 34
[23] 37 43 9 10 15 19 20 21 24 29 38 50 5 8 17 18 21 23 46 9 20 21
[199] 48 50 34 36 39 44 47 49 50 33 45 37 49 35 36 45 41 42 38 39 45 38
[221] 42 46 39 45 46 49 50 41 42 49 50 47 49 50 48 50 46 50 48 49 50 50
```

```r
adj(ad)
#### OR
for (i in 1:(p - 1)) for (j in (i + 1):p) {
    if (ad[i, j] != ad[i, j]) {ad[i, j] = 1; ad[j, i] = 1}
}
adj(ad)
```

**示例 51** 我们从 $p$ 个二元变量的 $N$ 个样本（breastcancer.csv 中值的 $\pm$ 符号）构建一个无向图。

```r
library(glmnet)
df = read.csv("breastcancer.csv")
w = matrix(nrow = 250, ncol = 1000); for (i in 1:1000) w[, i] = as.numeric(df[[i]])
w = (sign(w) + 1) / 2  ## transforming it to binary
p = 50; x = w[, 1:p]; fm = rep("binomial", p); lambda = 0.15
fit = list()
for (j in 1:p) fit[[j]] = glmnet(x[, -j], x[, j], family = fm[j], lambda = lambda)
ad = matrix(0, nrow = p, ncol = p)
for (i in 1:p) for (j in 1:(p - 1)) {
  k = j
  if (j >= i) k = j + 1
  if (fit[[i]]$beta[j] != 0) ad[i, k] = 1 else ad[i, k] = 0
}
for (i in 1:(p - 1)) for (j in (i + 1):p) {
  if (ad[i, j] != ad[i, j]) {ad[i, j] = 0; ad[j, i] = 0}
}
sum(ad); adj(ad)
```

我们可以通过为示例 50 和 51 中的数组 fm 中的每个响应设置选项 "gaussian"、"binomial"、"multinomial" 之一来混合连续和离散变量。

## 5.4 联合图形 Lasso

到目前为止，我们已经从数据 $X \in \mathbb{R}^{N \times p}$ 生成了无向图。接下来，我们考虑从 $X_1 \in \mathbb{R}^{N_1 \times p}$ 和 $X_2 \in \mathbb{R}^{N_2 \times p}$ ($N_1 + N_2 = N$) 中的每一个生成一个图（联合图形 Lasso）。我们可以假设一个监督学习，其中 $y \in \{1, 2\}^N$，使得 $X_1, X_2$ 分别来自 $X$ 中 $y_i = 1$ 和 $y_i = 2$ 的行 $i$。其思想是当两个图共享相似特性时利用 $N$ 个样本：如果我们分别从 $X_1$ 和 $X_2$ 生成两个图，估计结果将比应用联合图形 Lasso 获得的结果差。例如，假设我们为 $p$ 个基因的病例和对照表达数据生成两个基因调控网络。在这种情况下，两个图将是相似的，尽管某些边可能不同。

联合图形 Lasso（JGL；Danaher-Witten，2014）[8] 将 (5.10) 的最大化扩展为

$$\sum_{i=1}^K N_k \log \det \Theta_k - \text{trace}(S\Theta_k) - P(\Theta_1, \dots, \Theta_K), \quad (5.21)$$

对于 $y \in \{1, 2, \dots, K\}$ ($K \ge 2$)。

对于 $P(\Theta_1, \dots, \Theta_K)$ 项，我们选择融合 Lasso 和组 Lasso 选项之一。它们的惩罚项分别是，

## 5.4 联合图套索

$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{k < k'} \sum_{i,j} |\theta_{i,j}^{(k)} - \theta_{i,j}^{(k')}| \quad (5.22)$

$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{i \neq j} \sqrt{\sum_k \theta_{i,j}^{(k)2}}, \quad (5.23)$

其中，$\sum$ 的索引范围为 $k = 1, \dots, K$，$i, j = 1, \dots, p$。公式 (5.22) 和 (5.23) 共享第一项，该项使绝对值较小的项为零，类似于我们见过的 Lasso 过程。

在 JGL 中，为了求解 (5.21)，我们应用 ADMM：我们定义扩展拉格朗日函数为

$L_{\rho}(\Theta, Z, U) := -\sum_{k=1}^K N_k \{\log \det \Theta_k - \text{trace}(S\Theta_k)\} + P(Z_1, \dots, Z_K)$
$+ \rho \sum_{k=1}^K \langle U_k, \Theta_k - Z_k \rangle + \frac{\rho}{2} \sum_{k=1}^K \|\Theta_k - Z_k\|_F^2$

并重复以下三个步骤：

- i. $\Theta^{(t)} \leftarrow \text{argmin}_{\Theta} L_{\rho}(\Theta, Z^{(t-1)}, U^{(t-1)})$
- ii. $Z^{(t)} \leftarrow \text{argmin}_Z L_{\rho}(\Theta^{(t)}, Z, U^{(t-1)})$
- iii. $U^{(t)} \leftarrow U^{(t-1)} + \rho(\Theta^{(t)} - Z^{(t)})$。

更准确地说，设定 $\rho > 0$，并令 $\Theta_k$ 和 $Z_k$，$U_k$ 对于 $k = 1, \dots, K$ 分别为单位矩阵和零矩阵，我们重复上述三个步骤。对于第一步，如果对 $L_{\rho}(\Theta, Z, U)$ 关于 $\Theta$ 求导，那么根据与图套索类似的讨论，我们有

$-N_k(\Theta_k^{-1} - S_k) + \rho(\Theta_k - Z_k + U_k) = 0$。

如果我们对等式

$\Theta_k^{-1} - \frac{\rho}{N_k} \Theta_k = S_k - \rho \frac{Z_k}{N_k} + \rho \frac{U_k}{N_k}$

的两边（对称矩阵）进行分解，得到 $VDV^T$（$D$：对角矩阵），由于 $\Theta_k$ 和 $VDV^T$ 共享相同的特征向量，我们可以写成 $\Theta_k = V\tilde{D}V^T$，$\Theta_k^{-1} = V\tilde{D}^{-1}V^T$。因此，对于对角元素，我们有

$\frac{1}{\tilde{D}_{j,j}} - \frac{\rho}{N_k} \tilde{D}_{j,j} = D_{j,j}$，

即

$\tilde{D}_{j,j} = \frac{N_k}{2\rho} \left(-D_{j,j} + \sqrt{D_{j,j}^2 + 4\rho/N_k}\right)$。

因此，最优的 $\Theta_k$ 可以使用这个 $\tilde{D}$ 写成 $V\tilde{D}V^T$。

第二步在不同类别 $k$ 之间执行融合 Lasso。对于 $K = 2$，genlasso 和其他融合 Lasso 过程不适用；因此，我们设置了函数 `b.fused`。如果 $y_1$ 和 $y_2$ 之间的差值最多为 $2\lambda$，则 $\theta_1 = \theta_2 = (y_1 + y_2)/2$。否则，我们从 $y_1, y_2$ 中较大的值减去 $\lambda$，并给较小的值加上 $\lambda$。从 $\lambda_2$ 得到 $\lambda_1$ 的过程源于第 4.2 节讨论的稀疏融合 Lasso。

我们如下构建用于融合 Lasso 的 JGL。

```r
# genlasso 仅在大小至少为三时有效
b.fused = function(y, lambda) {
  if (y[1] > y[2] + 2 * lambda) {a = y[1] - lambda; b = y[2] + lambda}
  else if (y[1] < y[2] - 2 * lambda) {a = y[1] + lambda; b = y[2] - lambda}
  else {a = (y[1] + y[2]) / 2; b = a}
  return(c(a, b))
}
# 融合 Lasso，不仅比较相邻项，还比较所有相邻值
fused = function(y, lambda.1, lambda.2) {
  K = length(y)
  if (K == 1) theta = y
  else if (K == 2) theta = b.fused(y, lambda.2)
  else {
    L = K * (K - 1) / 2; D = matrix(0, nrow = L, ncol = K)
    k = 0
    for (i in 1:(K - 1)) for (j in (i + 1):K) {
      k = k + 1; D[k, i] = 1; D[k, j] = -1
    }
    out = genlasso(y, D = D)
    theta = coef(out, lambda = lambda.2)
  }
  theta = soft.th(lambda.1, theta)
  return(theta)
}
# 联合图套索
jgl = function(X, lambda.1, lambda.2) {  # X 以列表形式给出
  K = length(X); p = ncol(X[[1]]); n = array(dim = K); S = list()
  for (k in 1:K) {n[k] = nrow(X[[k]]); S[[k]] = t(X[[k]]) %*% X[[k]] / n[k]}
  rho = 1; lambda.1 = lambda.1 / rho; lambda.2 = lambda.2 / rho
  Theta = list(); for (k in 1:K) Theta[[k]] = diag(p)
  Theta.old = list(); for (k in 1:K) Theta.old[[k]] = diag(rnorm(p))
  U = list(); for (k in 1:K) U[[k]] = matrix(0, nrow = p, ncol = p)
  Z = list(); for (k in 1:K) Z[[k]] = matrix(0, nrow = p, ncol = p)
  epsilon = 0; epsilon.old = 1
  while (abs((epsilon - epsilon.old) / epsilon.old) > 0.0001) {
    Theta.old = Theta; epsilon.old = epsilon
    ## 更新 (i)
    for (k in 1:K) {
      mat = S[[k]] - rho * Z[[k]] / n[k] + rho * U[[k]] / n[k]
      svd.mat = svd(mat)
      V = svd.mat$v
      D = svd.mat$d
      DD = n[k] / (2 * rho) * (-D + sqrt(D ^ 2 + 4 * rho / n[k]))
      Theta[[k]] = V %*% diag(DD) %*% t(V)
    }
    ## 更新 (ii)
    for (i in 1:p) for (j in 1:p) {
      A = NULL; for (k in 1:K) A = c(A, Theta[[k]][i, j] + U[[k]][i, j])
      if (i == j) B = fused(A, 0, lambda.2) else B = fused(A, lambda.1, lambda.2)
      for (k in 1:K) Z[[k]][i, j] = B[k]
    }
    ## 更新 (iii)
    for (k in 1:K) U[[k]] = U[[k]] + Theta[[k]] - Z[[k]]
    ## 检验收敛性
    epsilon = 0
    for (k in 1:K) {
      epsilon.new = max(abs(Theta[[k]] - Theta.old[[k]]))
      if (epsilon.new > epsilon) epsilon = epsilon.new
    }
  }
  return(Z)
}
```

对于用于组套索的 JGL，我们可以替换更新 (ii)。令 $A_k[i, j] := \Theta_k[i, j] + U_k[i, j]$。那么，对于 $i = j$ 不需要更新，而对于 $i \neq j$，有

$$Z_k[i, j] = S_{\lambda_1/\rho}(A_k[i, j]) \left( 1 - \frac{\lambda_2}{\rho \sqrt{\sum_{k=1}^K S_{\lambda_1/\rho}(A_k[i, j])^2}} \right)_+$$

我们构建以下代码，其中不需要函数 b.fused 和 genlasso。

```r
## 用以下内容替换更新 (ii)
for (i in 1:p) for (j in 1:p) {
  A = NULL; for (k in 1:K) A = c(A, Theta[[k]][i, j] + U[[k]][i, j])
  if (i == j) B = A
  else {B = soft.th(lambda.1 / rho, A) *
    max(1 - lambda.2 / rho / sqrt(norm(soft.th(lambda.1 / rho, A), "2") ^ 2), 0)}
  for (k in 1:K) Z[[k]][i, j] = B[k]
}
```

**示例 52** 对于 $K = 2$，向数据 $X \in \mathbb{R}^{N \times p}$ 添加噪声，我们生成相似的数据 $X' \in \mathbb{R}^{N \times p}$。对于数据 $X, X'$ 和参数 $(\lambda_1, \lambda) = (10, 0.05), (10, 0.10), (3, 0.03)$，我们使用以下代码执行融合 Lasso JGL。

```r
#### 数据生成与执行
p = 10; K = 2; N = 100; n = array(dim = K); for (k in 1:K) n[k] = N / K
X = list(); X[[1]] = matrix(rnorm(n[k] * p), ncol = p)
for (k in 2:K) X[[k]] = X[[k - 1]] + matrix(rnorm(n[k] * p) * 0.1, ncol = p)
## 更改 lambda.1,lambda.2 值以执行
Theta = jgl(X, 3, 0.01)
par(mfrow = c(1, 2)); adj(Theta[[1]]); adj(Theta[[2]])
```

我们观察到，$\lambda_1$ 的值越大，图越稀疏。另一方面，$\lambda_2$ 的值越大，图越相似（图 5.7）。

(a) $\lambda_1 = 10, \lambda_2 = 0.05$

(b) $\lambda_1 = 10, \lambda_2 = 0.10$

(c) $\lambda_1 = 3, \lambda_2 = 0.03$

|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|----|
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 0  |
| 2 |   | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |    |
| 3 |   |   | 0 | 0 | 0 | 1 | 0 | 0 | 1 |    |
| 4 |   |   |   | 1 | 1 | 1 | 0 | 0 | 1 |    |
| 5 |   |   |   |   | 0 | 1 | 1 | 1 | 1 |    |
| 6 |   |   |   |   |   | 0 | 1 | 1 | 0 |    |
| 7 |   |   |   |   |   |   | 0 | 1 | 1 |    |
| 8 |   |   |   |   |   |   |   | 1 | 1 |    |
| 9 |   |   |   |   |   |   |   |   | 1 |    |

|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|----|
| 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0  |
| 2 |   | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |    |
| 3 |   |   | 0 | 0 | 0 | 1 | 0 | 1 | 1 |    |
| 4 |   |   |   | 1 | 1 | 1 | 0 | 0 | 0 |    |
| 5 |   |   |   |   | 1 | 0 | 1 | 0 | 1 |    |
| 6 |   |   |   |   |   | 0 | 0 | 1 | 1 |    |
| 7 |   |   |   |   |   |   | 0 | 1 | 1 |    |
| 8 |   |   |   |   |   |   |   | 1 | 1 |    |
| 9 |   |   |   |   |   |   |   |   | 1 |    |

图 5.7 使用 $(\lambda_1, \lambda) = (10, 0.05), (10, 0.10), (3, 0.03)$ 执行示例 52（融合 Lasso，$K = 2$）。我们观察到，$\lambda_1$ 的值越大，图越稀疏，而 $\lambda_2$ 的值越大，图越相似。

图 5.8 使用 $(\lambda_1, \lambda) = (10, 0.01)$ 执行示例 52（组套索，$K = 2$）

我们执行了组套索 JGL（图 5.8）。从该示例中，与融合 Lasso JGL 相比，几乎看不出差异。

## 附录：命题证明

命题 15 (Lauritzen, 1996 [18])

$\Theta_{AB} = \Theta_{BA}^T = 0 \implies \det \Sigma_{A \cup C} \det \Sigma_{B \cup C} = \det \Sigma_{A \cup B \cup C} \det \Sigma_C$

证明：应用证明 $a = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} \end{bmatrix}$, $b = \begin{bmatrix} 0 \\ \Theta_{CB} \end{bmatrix}$, $c = \begin{bmatrix} 0 & \Theta_{BC} \end{bmatrix}$, $d = \Theta_{BB}$,

$$e = a - bd^{-1}c = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} \end{bmatrix} - \begin{bmatrix} 0 \\ \Theta_{CB} \end{bmatrix} \Theta_{BB}^{-1} \begin{bmatrix} 0 & \Theta_{BC} \end{bmatrix}$$
$$= \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix},$$

代入

$$\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \begin{bmatrix} e^{-1} & -e^{-1}bd^{-1} \\ -ed^{-1}c & d^{-1} + d^{-1}ce^{-1}bd^{-1} \end{bmatrix}, \quad (5.24)$$

我们有

$$\begin{bmatrix} \Sigma_{A \cup C} & * \\ * & * \end{bmatrix} = \Theta^{-1} = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} & 0 \\ \Theta_{CA} & \Theta_{CC} & \Theta_{CB} \\ 0 & \Theta_{BC} & \Theta_{BB} \end{bmatrix}^{-1}$$
$$= \begin{bmatrix} \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}^{-1} & * \\ * & * \end{bmatrix},$$

这意味着

$$(\Sigma_{A \cup C})^{-1} = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}, \quad (5.25)$$

其中 (5.24) 源于

$$\begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} e^{-1} & -e^{-1}bd^{-1} \\ -d^{-1}ce^{-1} & d^{-1}(I + ce^{-1}bd^{-1}) \end{bmatrix}$$
$$= \begin{bmatrix} ae^{-1} - bd^{-1}ce^{-1} & -ae^{-1}bd^{-1} + bd^{-1}(I + ce^{-1}bd^{-1}) \\ ce^{-1} - ce^{-1} & -ce^{-1}bd^{-1} + I + ce^{-1}bd^{-1} \end{bmatrix} = \begin{bmatrix} I & 0 \\ 0 & I \end{bmatrix}.$$

类似地，我们有

$$(\Sigma_C)^{-1} = \Theta_{CC} - \begin{bmatrix} \Theta_{CA} & \Theta_{CB} \end{bmatrix} \begin{bmatrix} \Theta_{AA} & 0 \\ 0 & \Theta_{BB} \end{bmatrix}^{-1} \begin{bmatrix} \Theta_{AC} \\ \Theta_{BC} \end{bmatrix}$$
$$= \Theta_{CC} - \Theta_{CA}(\Theta_{AA})^{-1}\Theta_{AC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC}.$$

因此，我们有

$$\det \begin{bmatrix} I & (\Theta_{AA})^{-1}\Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix} = \det(\Sigma_C)^{-1} .$$

(5.26)

此外，根据恒等式

$$\begin{bmatrix} \Theta_{AA}^{-1} & 0 \\ 0 & I \end{bmatrix} \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix} = \begin{bmatrix} I & (\Theta_{AA})^{-1}\Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}$$

以及 (5.25)、(5.26)，我们有

$$\det \Sigma_{A \cup C} = \frac{\det(\Sigma_C)}{\det \Theta_{AA}} .$$

(5.27)

另一方面，根据

$$\det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = \det \begin{bmatrix} a & b \\ c & d \end{bmatrix} \det \begin{bmatrix} I & O \\ -d^{-1}c & I \end{bmatrix} = \det(a - bd^{-1}c) \det d ,$$

我们有

$$\det \Theta = \det \begin{bmatrix} \Theta_{AA} & \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \\ \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} & \Theta_{B \cup C} \end{bmatrix} = \det \begin{bmatrix} \Theta_{B \cup C} & \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \\ \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} & \Theta_{AA} \end{bmatrix}$$

$$= \det \left\{ \Theta_{B \cup C} - \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \Theta_{AA} \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} \right\} \cdot \det \Theta_{AA} = \frac{\det \Theta_{AA}}{\det \Sigma_{B \cup C}} .$$

(5.28)

将 (5.27) 和 (5.28) 两边相乘，我们有

$$\det \Theta = \frac{\det \Sigma_C}{\det \Sigma_{A \cup C} \det \Sigma_{B \cup C}} .$$

由 $\det \Theta = (\det \Sigma)^{-1}$，这证明了该命题。

□

**命题 17** (Pearl 和 Paz, 1985) 假设我们构造一个无向图 $(V, E)$，使得对于 $i, j \in V$ 和 $S \subseteq V$，有 $\{i, j\} \in E \Longleftrightarrow X_i \perp_P X_j \mid X_S$。那么，对于 $V$ 的所有不相交子集 $A, B, C$，$X_A \perp_P X_B \mid X_C \Longleftrightarrow A \perp_E B \mid C$ 当且仅当概率 $P$ 满足以下条件：

$$X_A \perp_P X_B \mid X_C \Longleftrightarrow X_B \perp_P X_A \mid X_C$$

(5.4)

$$X_A \perp_P (X_B \cup X_D) \mid X_C \Longrightarrow X_A \perp_P X_B \mid X_C, X_A \perp_P X_D \mid X_C$$

(5.5)

$$X_A \perp_P (X_C \cup X_D) \mid X_B, X_A \perp_E X_D \mid (X_B \cup X_C) \Longrightarrow X_A \perp_E (X_B \cup X_D) \mid X_C$$

(5.6)

$$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D)$$

(5.7)

$$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_k \mid X_C \text{ 或 } X_k \perp_E X_B \mid X_C$$

(5.8)

对于 $k \notin A \cup B \cup C$，其中每个方程中的 $A, B, C, D$ 是 $V$ 的不相交子集。

*证明：* 注意前四个条件意味着

$X_A \perp_P X_B \mid X_C \Longleftrightarrow X_i \perp_P X_j \mid X_C \quad i \in A, j \in B$

因为 (5.5) 的逆命题随后成立：

$X_A \perp_P X_B \mid X_C, X_A \perp_P X_D \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D), X_A \perp_P X_D \mid (X_C \cup X_B)$
$\Longrightarrow X_A \perp_P (X_B \cup X_D) \mid X_C$.

其中使用了 (5.6) 和 (5.7)。因此，只需证明

$X_i \perp_P X_j \mid X_S \Longleftrightarrow i \perp_E j \mid S$

对于 $i, j \in U$ 和 $S \subseteq U$。根据无向图的构造，$\Longleftarrow$ 是显然的。

对于 $\Longrightarrow$，如果 $|S| = p - 2$，该定理成立，因为 $(V, E)$ 就是这样构造的。假设该定理对于 $|S| = r \le p - 2$ 成立，并且 $S'$ 的大小为 $|S'| = r - 1$，令 $k \notin S' \cup \{i, j\}$。

1.  根据 (5.7)，我们有 $i \perp_P j \mid (S' \cup k)$。
2.  根据 (5.8)，我们有 $i \perp_P k \mid S'$ 或 $j \perp_P k \mid S'$，这意味着根据 (5.7) 我们有 $i \perp_P k \mid (S' \cup j)$。
3.  由于 $S' \cup j$ 和 $S' \cup k$ 的大小为 $r$，根据归纳假设，从第一和第二点，我们有 $i \perp_E j \mid (S' \cup k)$ 和 $i \perp_E k \mid (S' \cup j)$。
4.  根据 (5.6)，从第三点，我们有 $i \perp_E j \mid S'$，

这建立了 $\Longrightarrow$。

## 练习 62–75

62. 在 (a) 到 (f) 的图中，红色顶点在哪些图中分隔了蓝色和绿色顶点？

![](img/e27da7dcc93efb526ee3284205ed4153_176_0.png)

63. 设 $X, Y$ 是取值为 0 和 1 的独立二元变量，设 $Z$ 是它们之和除以 2 的余数。证明 $X, Y$ 在给定 $Z$ 的条件下不是条件独立的。注意 $X = 1$ 和 $Y = 1$ 的概率 $p$ 和 $q$ 不一定是 0 和 0.5，并且我们不假设 $p = q$。

64. 对于精度矩阵 $\Theta = (\theta_{i,j})_{i,j=1,2,3}$，其中 $\theta_{12} = \theta_{21} = 0$，证明

$$\det \Sigma_{\{1,2,3\}} \det \Sigma_{\{3\}} = \det \Sigma_{\{1,3\}} \det \Sigma_{\{2,3\}}$$

其中 $\Sigma_S$ 表示 $\Sigma$ 的由索引集 $S \subseteq \{1, 2, 3\}$ 对应的行和列组成的子矩阵。

65. 假设我们将均值为零、精度矩阵为 $\Theta$ 的 $p$ 个高斯变量的概率密度函数表示为

$$f(x) = \sqrt{\frac{\det \Theta}{(2\pi)^p}} \exp \left\{ -\frac{1}{2} x^T \Theta x \right\} \quad (x \in \mathbb{R}^p)$$

并设 $A, B, C$ 是 $\{1, \dots, p\}$ 的不相交子集。证明如果对于任意 $x \in \mathbb{R}^p$，有

$$f_{A \cup C}(x_{A \cup C}) f_{B \cup C}(x_{B \cup C}) = f_{A \cup B \cup C}(x_{A \cup B \cup C}) f_C(x_C) \quad (\text{cf. (5.2)})$$

那么对于 $i \in A$, $j \in B$ 和 $i \in B$, $j \in A$，有 $\theta_{i,j} = 0$。

66. 假设 $X \in \mathbb{R}^{N \times p}$ 是 $N$ 个样本，每个样本都根据 $p$ 个变量的高斯分布 $N(0, \Sigma)$ ($\Sigma \in \mathbb{R}^{p \times p}$) 生成，并设 $S := \frac{1}{N} X^T X$, $\Theta := \Sigma^{-1}$。证明以下陈述。

(a) 假设 $\lambda = 0$ 且 $N < p$。那么 $S$ 不存在逆矩阵

$$\Theta^{-1} - S - \lambda \psi = 0 \quad (5.30)$$

并且 $\Theta$ 不存在最大似然估计。

*提示* $S$ 的秩最多为 $N$，且 $S \in \mathbb{R}^{p \times p}$。

(b) $S\Theta$ 的迹，其中 $\Theta = (\theta_{s,t})$，可以写为

## 67. 设 $A_{i,j}$ 和 $|B|$ 分别为从矩阵 $A \in \mathbb{R}^{p \times p}$ 中移除第 $i$ 行和第 $j$ 列得到的子矩阵，以及 $B \in \mathbb{R}^{m \times m}$ ($m \leq p$) 的行列式。那么，我们有

$$\sum_{j=1}^{p} (-1)^{k+j} a_{i,j} |A_{k,j}| = \begin{cases} |A|, & i = k \\ 0, & i \neq k \end{cases} . \quad \text{(参见 (5.11))}$$

(a) 当 $|A| \neq 0$ 时，设 $B$ 是一个矩阵，其 $(j, k)$ 元素为 $b_{j,k} = (-1)^{k+j} |A_{k,j}| / |A|$。证明 $AB$ 是单位矩阵。此后，我们将此矩阵 $B$ 记为 $A^{-1}$。

(b) 证明如果对 $|A|$ 关于 $a_{i,j}$ 求导，则结果为 $(-1)^{i+j} |A_{i,j}|$。

(c) 证明如果对 $\log |A|$ 关于 $a_{i,j}$ 求导，则结果为 $(-1)^{i+j} |A_{i,j}| / |A|$，即 $A^{-1}$ 的 $(j, i)$ 元素。

(d) 证明如果对 $S\Theta$ 的迹关于 $\Theta$ 的 $(s, t)$ 元素 $\theta_{s,t}$ 求导，则结果为 $S$ 的 $(t, s)$ 元素。

*提示* 对 $\text{trace}(S\Theta) = \sum_{i=1}^{p} \sum_{j=1}^{p} s_{i,j} \theta_{j,i}$ 关于 $\theta_{s,t}$ 求导。

(e) 证明使 (5.31) 最大化的 $\Theta$ 是 (5.12) 的解，其中 $\Psi = (\psi_{s,t})$ 在 $s = t$ 时为 $\psi_{s,t} = 0$，否则为

$$\psi_{s,t} = \begin{cases} 1, & \theta_{s,t} > 0 \\ [-1, 1], & \theta_{s,t} = 0 \\ -1, & \theta_{s,t} < 0 \end{cases}$$

*提示* 如果对 $\log \det \Theta$ 关于 $\theta_{s,t}$ 求导，根据 (d)，结果为 $\Theta^{-1}$ 的 $(t, s)$ 元素。然而，由于 $\Theta$ 是对称的，$\Theta^{-1}$：$\Theta^T = \Theta \implies (\Theta^{-1})^T = (\Theta^T)^{-1} = \Theta^{-1}$ 也是对称的。

### 68. 假设我们有

$$\Psi = \begin{bmatrix} \Psi_{1,1} & \psi_{1,2} \\ \psi_{2,1} & \psi_{2,2} \end{bmatrix}, \quad S = \begin{bmatrix} S_{1,1} & s_{1,2} \\ s_{2,1} & s_{2,2} \end{bmatrix}, \quad \Theta = \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix}$$

$$\begin{bmatrix} W_{1,1} & w_{1,2} \\ w_{2,1} & w_{2,2} \end{bmatrix} \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix} = \begin{bmatrix} I_{p-1} & 0 \\ 0 & 1 \end{bmatrix} \quad (\text{参见 } (5.13)) \quad (5.32)$$

其中 $\Psi, \Theta, S \in \mathbb{R}^{p \times p}$，且 $W$ 满足 $W\Theta = I$，左上部分为 $(p-1) \times (p-1)$，并假设 $\theta_{2,2} > 0$。

(a) 分别从 (5.30) 和 (5.32) 的右上部分推导出

$$w_{1,2} - s_{1,2} - \lambda \psi_{1,2} = 0 \quad (\text{参见 } (5.14)) \quad (5.33)$$

和

$$W_{1,1}\theta_{1,2} + w_{1,2}\theta_{2,2} = 0 \quad (\text{参见 } (5.15)) \quad (5.34)$$

*提示* $\Theta^{-1}$ 的右上部分是 $w_{1,2}$。

(b) 设 $\beta = \begin{bmatrix} \beta_1 \\ \vdots \\ \beta_{p-1} \end{bmatrix} := -\frac{\theta_{1,2}}{\theta_{2,2}}$。证明从 (5.33) 和 (5.34) 可以得到两个方程：

$$W_{1,1}\beta - s_{1,2} + \lambda \phi_{1,2} = 0 \quad (\text{参见 } (5.16)) \quad (5.35)$$

$$w_{1,2} = W_{1,1}\beta \quad (\text{参见 } (5.17)), \quad (5.36)$$

其中 $\phi_{1,2} \in \mathbb{R}^{p-1}$ 的第 $j$ 个元素为 $\begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$。

*提示* $\psi_{2,2} \in \mathbb{R}^{p-1}$ 的每个元素的符号由 $\theta_{1,2}$ 的符号决定。由于 $\theta_{2,2} > 0$，$\beta$ 和 $\theta_{1,2}$ 的符号相反；因此，$\psi_{1,2} = -\phi_{1,2}$。

### 69. 我们通过以下方式获得 (5.30) 的解：求解关于 $eta$ 的 (5.35)，将其代入 (5.36)，得到 $w_{1,2}$，由于对称性，它与 $w_{2,1}$ 相同。

我们重复此过程，改变 $W_{1,1}$ 和 $w_{1,2}$ 的位置。对于 $j = 1, \dots, p$，$W_{1,1}$ 被视为除第 $j$ 行和第 $j$ 列外的 $W$，而 $w_{1,2}$ 被视为第 $j$ 列中除第 $j$ 个元素外的 $W$。

在最后阶段，对于 $j = 1, \dots, p$，如果我们执行以下一个循环，就可以得到 $\Theta$ 的估计值：

$$\theta_{2,2} = [w_{2,2} - w_{1,2}\beta]^{-1} \quad (\text{参见 (5.19)}) \qquad (5.37)$$
$$\theta_{1,2} = -\beta\theta_{2,2} \quad (\text{参见 (5.20)}) \qquad (5.38)$$

(a) 设 $A := W_{1,1} \in \mathbb{R}^{(p-1)\times(p-1)}$，$b = s_{1,2} \in \mathbb{R}^{p-1}$，且 $c_j := b_j - \sum_{k \neq j} a_{j,k}\beta_k$。证明满足 (5.35) 的每个 $\beta_j$ 可以通过以下公式计算：

$$\beta_j = \begin{cases} \frac{c_j - \lambda}{a_{j,j}}, & c_j > \lambda \\ 0, & -\lambda < c_j < \lambda \quad (\text{参见 (5.18)}) \qquad (5.39) \\ \frac{c_j + \lambda}{a_{j,j}}, & c_j < -\lambda \end{cases}$$

(b) 从 (5.32) 推导出 (5.37)。

### 70. 我们按如下方式构建图形 Lasso。

```r
library(glasso)
solve(s); glasso(s, rho=0); glasso(s, rho = 0.01)
```

执行每一步，并比较结果。

```r
inner.prod = function(x, y) return(sum(x * y))
soft.th = function(lambda, x) return(sign(x) * pmax(abs(x) - lambda, 0))
graph.lasso = function(s, lambda = 0) {
  W = s; p = ncol(s); beta = matrix(0, nrow = p - 1, ncol = p)
  beta.out = beta; eps.out = 1
  while (eps.out > 0.01) {
    for (j in 1:p) {
      a = W[-j, -j]; b = s[-j, j]
      beta.in = beta[, j]; eps.in = 1
      while (eps.in > 0.01) {
        for (h in 1:(p - 1)) {
          cc = b[h] - inner.prod(a[h, -h], beta[-h, j])
          beta[h, j] = soft.th(lambda, cc) / a[h, h]
        }
        eps.in = max(beta[, j] - beta.in); beta.in = beta[, j]
      }
      W[-j, j] = W[-j, -j] %*% beta[, j]
    }
    eps.out = max(beta - beta.out); beta.out = beta
  }
  theta = matrix(nrow = p, ncol = p)
  for (j in 1:p) {
    theta[j, j] = 1 / (W[j, j] - W[j, -j] %*% beta[, j])
    theta[-j, j] = -beta[, j] * theta[j, j]
  }
  return(theta)
}
```

`graph.lasso` 函数定义的哪些行对应于公式 (5.36)–(5.39)？

然后，我们可以通过连接每个满足 $\theta_{s,t} \neq 0$ 的 $s, t$ 作为边来构建无向图 $G$。基于先验已知的矩阵 $\Theta = (\theta_{s,t})$，生成 $p = 5$ 和 $N = 20$ 的数据。

```r
library(MultiRNG)
Theta = matrix(c( 2, 0.6, 0, 0, 0.5, 0.6, 2, -0.4,
0.3, 0, 0, -0.4, 2, -0.2, 0, 0, 0.3, -0.2, 2,
-0.2, 0.5, 0, 0, -0.2, 2), nrow = 5)
Sigma = ## 空白 ##; meanvec = rep(0, 5)
# 均值: mean.vec, 协方差矩阵: cov.mat, 样本数: no.row, 变量数: d
# 生成样本矩阵
dat = draw.d.variate.normal(no.row = 20, d = 5, mean.vec = meanvec, cov.mat = Sigma)
```

此外，执行以下代码，并检查精度矩阵 $\Theta$ 是否被正确估计。

```r
s = t(dat) %*% dat / nrow(dat); graph.lasso(s); graph.lasso(s, lambda = 0.01)
```

### 71. 下面定义的函数 `adj` 在给定一个大小为 $p$ 的对称矩阵时，当且仅当元素非零时，将每个 $(i, j)$ 连接为一条边，以构建一个无向图。对 breastcancer.csv 数据执行此操作。

```r
library(igraph)
adj = function(mat) {
  p = ncol(mat); ad = matrix(0, nrow = p, ncol = p)
  for (i in 1:(p - 1)) for (j in (i + 1):p) {
    if (## 空白 ##) {ad[i, j] = 0} else {ad[i, j] = 1}
  }
  g = graph.adjacency(ad, mode = "undirected")
  plot(g)
}

library(glasso)
df = read.csv("breastcancer.csv")
w = matrix(nrow = 250, ncol = 1000)
for (i in 1:1000) w[, i] = as.numeric(df[[i]])
x = w; s = t(x) %*% x / 250
fit = glasso(s, rho = 1); sum(fit$wi == 0); adj(fit$wi)
fit = glasso(s, rho = 0.5); sum(fit$wi == 0); adj(fit$wi)
y = NULL; z = NULL
for (i in 1:999) for (j in (i + 1):1000) {
  if (mat[i, j] != 0) {y = c(y, i); z = c(z, j)}
}
```

### 72. 以下代码通过拟似然方法和 glmnet 包生成一个无向图。我们考察使用 AND 规则和 OR 规则之间的差异，其中原始数据包含 $p = 1,000$ 个变量，但为了节省时间，仅对前 $p = 50$ 个基因执行。通过修改 AND 规则的代码来执行 OR 规则的情况。

```r
library(glmnet)
df = read.csv("breastcancer.csv")
n = 250; p = 50; w = matrix(nrow = n, ncol = p)
for (i in 1:p) w[, i] = as.numeric(df[[i]])
x = w[, 1:p]; fm = rep("gaussian", p); lambda = 0.1
fit = list()
for (j in 1:p) fit[[j]] = glmnet(x[, -j], x[, j], family = fm[j],
    lambda = lambda)
ad = matrix(0, p, p)
for (i in 1:p) for (j in 1:(p - 1)) {
  k = j
  if (j >= i) k = j + 1
  if (fit[[i]]$beta[j] != 0) {ad[i, k] = 1} else {ad[i, k] = 0}
}
#### AND
for (i in 1:(p - 1)) for (j in (i + 1):p) {
  if (ad[i, j] != ad[i, j]) {ad[i, j] = 0; ad[j, i] = 0}
}
u = NULL; v = NULL
for (i in 1:(p - 1)) for (j in (i + 1):p) {
  if (ad[i, j] == 1) {u = c(u, i); v = c(v, j)}
}
#### OR
```

我们对 breastcancer.csv 的符号 $\pm$ 执行拟似然方法。

```r
library(glmnet)
df = read.csv("breastcancer.csv")
w = matrix(nrow = 250, ncol = 1000); for (i in 1:1000) w[, i] = as.
    numeric(df[[i]])
w = (sign(w) + 1) / 2  ## 转换为二值
p = 50; x = w[, 1:p]; fm = rep("binomial", p); lambda = 0.15
fit = list()
for (j in 1:p) fit[[j]] = glmnet(x[, -j], x[, j], family = fm[j],
    lambda = lambda)
ad = matrix(0, nrow = p, ncol = p)
for (i in 1:p) for (j in 1:(p - 1)) {
   k = j
   if (j >= i) k = j + 1
   if (fit[[i]]$beta[j] != 0) {ad[i, k] = 1} else {ad[i, k] = 0}
}
for (i in 1:(p - 1)) for (j in (i + 1):p) {
   if (ad[i, j] != ad[i, j]) {ad[i, j] = 0; ad[j, i] = 0}
}
sum(ad); adj(ad)
```

我们如何处理同时包含连续值和离散值的数据？

## 73. 联合图 Lasso (JGL) 寻找使下式最大化的 $\Theta_1, \dots, \Theta_K$：

$$\sum_{i=1}^K N_k\{\log \det \Theta_k - \text{trace}(S\Theta_k)\} - P(\Theta_1, \dots, \Theta_K) \quad (\text{cf. } (5.21)) \quad (5.40)$$

给定 $X \in \mathbb{R}^{N \times p}$，$y \in \{1, 2, \dots, K\}^N$ ($K \geq 2$)。假设 $P(\Theta_1, \dots, \Theta_K)$ 表示融合 Lasso 惩罚项：

$$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{k < k'} \sum_{i,j} |\theta_{i,j}^{(k)} - \theta_{i,j}^{(k')}|, \quad (\text{cf. } (5.22))$$

其中 $\sum$ 中的索引范围为 $k = 1, \dots, K$，$i, j = 1, \dots, p$。在 JGL 中，为了获得 (5.40) 的解，我们应用第 4 章介绍的 ADMM。我们定义扩展拉格朗日函数为：

$$L_{\rho}(\Theta, Z, U) := -\sum_{k=1}^K N_k\{\log \det \Theta_k - \text{trace}(S\Theta_k)\}$$
$$+P(Z_1, \dots, Z_K) + \rho \sum_{k=1}^K <U_k, \Theta_k - Z_k> + \frac{\rho}{2} \sum_{k=1}^K \|\Theta_k - Z_k\|_F^2 \quad (\text{cf. } (5.23))$$

并重复以下步骤：

- i. $\Theta^{(t)} \leftarrow \text{argmin}_{\Theta} L_{\rho}(\Theta, Z^{(t-1)}, U^{(t-1)})$
- ii. $Z^{(t)} \leftarrow \text{argmin}_{Z} L_{\rho}(\Theta^{(t)}, Z, U^{(t-1)})$
- iii. $U^{(t)} \leftarrow U^{(t-1)} + \rho(\Theta^{(t)} - Z^{(t)})$

更准确地说，设定 $\rho > 0$，并令 $\Theta_k$ 和 $Z_k$，$U_k$ 分别为 $k = 1, \dots, K$ 的单位矩阵和零矩阵，重复上述三个步骤。

(a) 证明如果我们在第一步中对 $\Theta_k$ 求导 (5.40)，则得到：

$$-N_k(\Theta_k^{-1} - S_k) + \rho(\Theta_k - Z_k + U_k) = 0.$$

(b) 我们希望在第一步中获得最优的 $\Theta_k$。为此，我们将对称矩阵的两边分解：

$$\Theta_k^{-1} - \frac{\rho}{N_k}\Theta_k = S_k - \rho\frac{Z_k}{N_k} + \rho\frac{U_k}{N_k}$$

为 $VDV^T$，并从对角矩阵 $D$ 获得 $\tilde{D}$，使得：

$$\tilde{D}_{j,j} = \frac{N_k}{2\rho}(-D_{j,j} + \sqrt{D_{j,j}^2 + 4\rho/N_k})$$

证明 $V\tilde{D}V^T$ 是最优的 $\Theta$。

(c) 在第二步中，对于 $K = 2$，我们需要一个针对两个值的融合 Lasso 过程。令 $y_1, y_2$ 为两组数据。推导使下式最小化的 $\theta_1, \theta_2$：

$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + |\theta_1 - \theta_2|.$$

### 74. 我们构建融合 Lasso JGL。填写空白处，并执行该过程。

```r
#### 针对大小为 2 的融合 Lasso
b.fused = function(y, lambda) {
  if (y[1] > y[2] + 2 * lambda) {a = y[1] - lambda; b = y[2] + lambda}
  else if (y[1] < y[2] - 2 * lambda) {a = y[1] + lambda; b = y[2] - lambda}
  else {a = (y[1] + y[2]) / 2; b = a}
  return(c(a, b))
}
#### 比较所有邻接值的融合 Lasso
fused = function(y, lambda.1, lambda.2) {
  K = length(y)
  if (K == 1) {theta = y}
  else if (K == 2) {theta = b.fused(y, lambda.2)}
  else {
    L = K * (K - 1) / 2; D = matrix(0, nrow = L, ncol = K)
    k = 0
    for (i in 1:(K - 1)) for (j in (i + 1):K) {
      k = k + 1; ## 空白 (1) ##
    }
    out = genlasso(y, D = D)
    theta = coef(out, lambda = lambda.2)
  }
  theta = soft.th(lambda.1, theta)
  return(theta)
}
#### 联合图 Lasso
jgl = function(X, lambda.1, lambda.2) {  # X 以列表形式给出
  K = length(X); p = ncol(X[[1]]); n = array(dim = K); S = list()
  for (k in 1:K) {n[k] = nrow(X[[k]]); S[[k]] = t(X[[k]]) %*% X[[k]] / n[k]}
  rho = 1; lambda.1 = lambda.1 / rho; lambda.2 = lambda.2 / rho
  Theta = list(); for (k in 1:K) Theta[[k]] = diag(p)
  Theta.old = list(); for (k in 1:K) Theta.old[[k]] = diag(rnorm(p))
  U = list(); for (k in 1:K) U[[k]] = matrix(0, nrow = p, ncol = p)
  Z = list(); for (k in 1:K) Z[[k]] = matrix(0, nrow = p, ncol = p)
  epsilon = 0; epsilon.old = 1
  while (abs((epsilon - epsilon.old) / epsilon.old) > 0.0001) {
    Theta.old = Theta; epsilon.old = epsilon
    ## 更新 (i)
    for (k in 1:K) {
      mat = S[[k]] - rho * Z[[k]] / n[k] + rho * U[[k]] / n[k]
      svd.mat = svd(mat)
      V = svd.mat$v
      D = svd.mat$d
      DD = ## 空白 (2) ##
      Theta[[k]] = ## 空白 (3) ##
    }
    ## 更新 (ii)
    for (i in 1:p) for (j in 1:p) {
      A = NULL; for (k in 1:K) A = c(A, Theta[[k]][i, j] + U[[k]][i, j])
      if (i == j) {B = fused(A, 0, lambda.2)} else {B = fused(A, lambda.1, lambda.2)}
      for (k in 1:K) Z[[k]][i,j] = B[k]
    }
    ## 更新 (iii)
    for (k in 1:K) U[[k]] = U[[k]] + Theta[[k]] - Z[[k]]
    ## 测试收敛性
    epsilon = 0
    for (k in 1:K) {
      epsilon.new = max(abs(Theta[[k]] - Theta.old[[k]]))
      if (epsilon.new > epsilon) epsilon = epsilon.new
    }
  }
  return(Z)
}

#### 数据生成与执行
p = 10; K = 2; N = 100; n = array(dim = K); for (k in 1:K) n[k] = N / K
X = list(); X[[1]] = matrix(rnorm(n[k] * p), ncol = p)
for (k in 2:K) X[[k]] = X[[k - 1]] + matrix(rnorm(n[k] * p) * 0.1, ncol = p)

#### 更改 lambda.1, lambda.2 并执行
Theta = jgl(X, 3, 0.01)
par(mfrow = c(1, 2)); adj(Theta[[1]]); adj(Theta[[2]])
```

## 75. 对于 group Lasso，只需替换第二步。令 $A_k[i, j] = \Theta_k[i, j] + U_k[i, j]$。那么，对于 $i = j$ 不需要更新，而对于 $i \neq j$，有：

$$Z_k[i, j] = S_{\lambda_1/\rho}(A_k[i, j]) \left( 1 - \frac{\lambda_2}{\rho \sqrt{\sum_{k=1}^K S_{\lambda_1/\rho}(A_k[i, j])^2}} \right)_+$$

我们构建代码。填写空白处，并像前一个练习一样执行该过程。

```r
for (i in 1:p) for (j in 1:p) {
  A = NULL; for (k in 1:K) A = c(A, Theta[[k]][i, j] + U[[k]][i, j])
  if (i == j) {B = A} else {B = ## 空白 ##}
  for (k in 1:K) Z[[k]][i, j] = B[k]
}
```

## 第六章
矩阵分解

迄今为止，我们所说的 Lasso 是指在回归、分类和图模型中，如果某些变量的估计系数的绝对值显著较小，则将其设为零。在本章中，我们考虑处理矩阵。假设给定数据以矩阵形式呈现，例如在图像处理中。我们希望通过奇异值分解，用一个低秩矩阵来近似图像。然而，从矩阵中获取秩所需的函数并非凸函数。在本章中，我们引入了关于奇异值的矩阵范数，如核范数和谱范数，并将问题表述为凸优化问题，就像我们处理其他 Lasso 类问题一样。

我们列出几个矩阵运算的公式，其中我们将大小为 $n \times n$ 的单位矩阵记为 $I_n$。

-   i. 我们用 $\|Z\|_F$ 表示矩阵 $Z$ 的 Frobenius 范数，即 $Z \in \mathbb{R}^{m \times n}$ 中元素平方和的平方根。一般地，我们有

$$\|Z\|_F^2 = \text{trace}(Z^T Z) \text{ .} \tag{6.1}$$

事实上，由于 $Z^T Z$ 的第 $(i, j)$ 个元素 $w_{i,j}$ 是 $\sum_{k=1}^n z_{k,i} z_{k,j}$，我们有

$$\text{trace}(Z^T Z) = \sum_{i=1}^n w_{i,i} = \sum_{i=1}^n \sum_{k=1}^m z_{k,i}^2 = \|Z\|_F^2 \text{ .}$$

-   ii. 对于 $l, m, n \geq 1$ 和矩阵 $A = (a_{i,j}) \in \mathbb{R}^{l \times m}$，$B = (b_{i,j}) \in \mathbb{R}^{m \times n}$，$C = (c_{i,j}) \in \mathbb{R}^{n \times l}$，$ABC$ 和 $BCA$ 的第 $(i, j)$ 个元素分别为 $u_{i,j} := \sum_{k=1}^m \sum_{h=1}^n a_{i,k} b_{k,h} c_{h,j}$ 和 $v_{i,j} := \sum_{k=1}^n \sum_{h=1}^l b_{i,k} c_{k,h} a_{h,j}$。如果我们取它们的迹，我们有

$$\text{trace}(ABC) = \sum_{i=1}^{l} u_{i,i} = \sum_{i=1}^{l} \sum_{k=1}^{m} \sum_{h=1}^{n} a_{i,k} b_{k,h} c_{h,i} = \sum_{i=1}^{m} v_{i,i} = \text{trace}(BCA) \text{ .}$$

-   iii. 我们可以选择相互正交的向量作为向量空间的基。如果相互正交基中的向量长度为 1，则称该基为标准正交基。$U \in \mathbb{R}^{n \times n}$ 的列 $u_1, \cdots, u_n \in \mathbb{R}^n$ 构成向量空间 $\mathbb{R}^n$ 的标准正交基，等价于 $U^T U = U U^T = I_n$。此外，如果 $U = [u_1, \cdots, u_n]$ 由标准正交列向量组成，对于 $U_r = [u_{i(1)}, \cdots, u_{i(r)}] \in \mathbb{R}^{n \times r}$，其中 $r \leq n$ 且 $1 \leq i(1) \leq \cdots \leq i(r) \leq n$，$U_r^T U_r \in \mathbb{R}^{r \times r}$ 是单位矩阵，但 $U_r U_r^T \in \mathbb{R}^{n \times n}$ 不是。

## 6.1 奇异值分解

设 $m \geq n$ 且 $Z \in \mathbb{R}^{m \times n}$。如果我们将非负定矩阵 $Z^T Z \in \mathbb{R}^{n \times n}$ 的特征值和特征向量分别记为 $\lambda_1 \geq \cdots \geq \lambda_n \in \mathbb{R}$ 和 $v_1, \ldots, v_n \in \mathbb{R}^n$，我们有

$Z^T Z v_i = \lambda_i v_i$ ,

其中 $v_1, \ldots, v_n \in \mathbb{R}^n$ 具有单位长度。我们假设如果某些特征值相同，我们对其进行正交化，这意味着 $v_1, \ldots, v_n \in \mathbb{R}^n$ 构成一个标准正交基。那么，我们有

$Z^T Z V = V D^2$ ,

其中 $V = [v_1, \ldots, v_n] \in \mathbb{R}^{n \times n}$，$D$ 是一个对角矩阵，其元素为 $d_1 := \sqrt{\lambda_1}, \ldots, d_n := \sqrt{\lambda_n}$。由 $V V^T = I_n$，我们有

$Z^T Z = V D^2 V^T$ .

假设 $d_n > 0$，这意味着 $D$ 是可逆矩阵。我们定义 $U \in \mathbb{R}^{m \times n}$ 为

$U := Z V D^{-1}$ .

那么，$Z$ 可以写成 $Z = U D V^T$，我们称之为 $Z$ 的奇异值分解。由 (6.3) 和 $V^T V = I_n$，我们有

$U^T U = (Z V D^{-1})^T Z V D^{-1} = D^{-1} V^T Z^T Z V D^{-1} = D^{-1} V^T (V D^2 V^T) V D^{-1} = I_n$ .

$Z^T Z$ 和 $Z$ 的秩相同。事实上，对于任意 $x \in \mathbb{R}^n$，我们有

$Zx = 0 \implies Z^T Zx = 0$

$Z^T Zx = 0 \implies x^T Z^T Zx = 0 \implies \|Zx\|^2 = 0 \implies Zx = 0$

$Z \in \mathbb{R}^{m \times n}$ 和 $Z^T Z \in \mathbb{R}^{n \times n}$ 的核空间相同，并且列数相等。因此，满足 $d_r > 0$，$d_{r+1} = 0$ 的 $r$ 值与 $Z$ 的秩一致。

我们现在考虑一般情况 $r \leq n$。令 $V_r := [v_1, \dots, v_r] \in \mathbb{R}^{n \times r}$，$D_r \in \mathbb{R}^{r \times r}$ 是一个对角矩阵，其元素为 $d_1, \dots, d_r$。那么，如果我们将 $D_r V_r^T \in \mathbb{R}^{r \times n}$（秩：$r$）的行向量 $d_1 v_1^T, \dots, d_r v_r^T \in \mathbb{R}^n$ 视为 $Z$ 的行 $z_i \in \mathbb{R}^n$（$i = 1, \dots, m$）的基，我们发现存在唯一的 $u_{i,j} \in \mathbb{R}$ 使得 $z_i = \sum_{j=1}^r u_{i,j} d_j v_j^T$。因此，满足 $Z = U_r D_r V_r^T$ 的 $U_r = (u_{i,j}) \in \mathbb{R}^{m \times r}$ 是唯一的。

此外，(6.3) 意味着 $U_r^T U_r = I_r$。事实上，令 $V_{n-r}$ 为 $V$ 中排除 $V_r$ 的子矩阵。由 $V_r^T V_r = I_r$ 和 $V_r^T V_{n-r} = O \in \mathbb{R}^{r \times (n-r)}$，我们有

$Z^T Z = V D^2 V^T \iff V_r D_r U_r^T U_r D_r V_r^T = V D^2 V^T$
$\iff V^T V_r D_r U_r^T U_r D_r V_r^T V = D^2$
$\iff \begin{bmatrix} D_r & O \end{bmatrix} U_r^T U_r \begin{bmatrix} D_r & O \end{bmatrix} = \begin{bmatrix} D_r^2 & O \\ O & O \end{bmatrix}$
$\iff U_r^T U_r = I_r$ .

因此，分解在特征空间 $V$ 的基的选择上是唯一的（我们通常将其写为 $Z = \sum_{i=1}^r d_i u_i v_i^T$）。

如果 $Z \in \mathbb{R}^{m \times n}$（$m < n$），在得到 $\tilde{U} \in \mathbb{R}^{n \times m}$，$D \in \mathbb{R}^{m \times m}$ 和 $\tilde{V} \in \mathbb{R}^{m \times m}$ 使得 $Z^T = \tilde{U} D \tilde{V}^T$ 后，我们将其重写为 $Z = (\tilde{U} D \tilde{V}^T)^T = \tilde{V} D \tilde{U}^T$。如果我们将 $Z$ 写为 $Z = U D V^T$，那么 $U = \tilde{V} \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times m}$，$V = \tilde{U} \in \mathbb{R}^{n \times m}$，其中 $V$ 不是方阵。

**示例 53** 对于 $Z = \begin{bmatrix} 0 & -2 \\ 5 & -4 \\ -1 & 1 \end{bmatrix}$，我们使用以下代码执行 $Z$ 和 $Z^T$ 的奇异值分解。如果我们转置 $Z$，那么 $U$ 和 $V$ 会互换。

```r
z = matrix(c(0, 5, -1, -2, -4, 1), nrow = 3); z
```

```
     [,1] [,2]
[1,]    0   -2
[2,]    5   -4
[3,]   -1    1
```

```r
svd(z)
```

```
$d
[1] 6.681937 1.533530
$u
         [,1]       [,2]
[1,] -0.1987442  0.97518046
[2,] -0.9570074 -0.21457290
[3,]  0.2112759 -0.05460347
$v
         [,1]       [,2]
[1,] -0.7477342 -0.6639982
[2,]  0.6639982 -0.7477342
```

```r
svd(t(z))
```

```
$d
[1] 6.681937 1.533530
$u
         [,1]       [,2]
[1,] -0.7477342  0.6639982
[2,]  0.6639982  0.7477342
$v
         [,1]       [,2]
[1,] -0.1987442 -0.97518046
[2,] -0.9570074  0.21457290
[3,]  0.2112759  0.05460347
```

**示例 54** 如果 $Z \in \mathbb{R}^{n \times n}$ 是对称的，那么 $Z^T Z = Z^2$ 的特征值是 $Z$ 的特征值的平方。事实上，由

$$\det(Z^2 - tI) = \det(Z - \sqrt{t}I) \det(Z + \sqrt{t}I) \,,$$

$\det(Z - \sqrt{t}I) = 0$ 和 $\det(Z + \sqrt{t}I) = 0$ 的解 $\lambda_1, \ldots, \lambda_n$ 对应于 $\pm \sqrt{t}$，它们是 $Z$ 的特征值，而 $\det(Z^2 - tI) = 0$ 对于 $t \ge 0$ 的解是它们的平方。对于 $t < 0$，$Z^2 - tI$ 是正定的，且 $\det(Z^2 - tI) > 0$。

另一方面，如果我们对 $Z$ 进行奇异值分解，那么 $D$ 是一个对角矩阵，其元素为 $|\lambda_1|, \ldots, |\lambda_n|$（$Z$ 的特征值的绝对值）。因此，如果我们比较特征值分解 $Z = WDW^T$ 和奇异值分解 $Z = UDV^T$，那么我们有

$$\begin{aligned} \lambda_i \ge 0 & \Longleftrightarrow u_i = v_i = w_i \\ \lambda_i < 0 & \Longleftrightarrow u_i = w_i, \; v_i = -w_i \text{ 或 } u_i = -w_i, \; v_i = w_i, \end{aligned}$$

其中 $w_i \in \mathbb{R}^n$ 是与 $u_i, v_i$ 相关的特征向量。如果 $Z$ 是非负定的，这些分解是相同的。下面我们执行矩阵 $Z = \begin{bmatrix} 0 & 5 \\ 5 & -1 \end{bmatrix}$ 的奇异值分解和特征值分解。

z = matrix(c(0, 5, 5, -1), nrow = 2); z

```
     [,1] [,2]
[1,]    0    5
[2,]    5   -1
```

svd(z)

```
$d
[1] 5.524938 4.524938
$u
          [,1]       [,2]
[1,]  0.6710053 -0.7414525
[2,] -0.7414525 -0.6710053
$v
          [,1]       [,2]
[1,] -0.6710053 -0.7414525
[2,]  0.7414525 -0.6710053
```

eigen(z)

```
$values
[1]  4.524938 -5.524938
$vectors
          [,1]       [,2]
[1,] -0.7414525 -0.6710053
[2,] -0.6710053  0.7414525
```

## 6.2 Eckart-Young定理

我们在此陈述Eckart-Young定理，该定理在近似低秩替代矩阵中起着至关重要的作用。

**命题 18** (Eckart-Young定理) 设 $m \leq n$。给定观测值 $Z = U D V^T \in \mathbb{R}^{m \times n}$，其中 $U \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{n \times n}$，且 $Z$ 的秩为 $m$。使得 $\|Z - M\|_F$ 最小化的、秩至多为 $r$ 的矩阵 $M \in \mathbb{R}^{m \times n}$ 由 $U D_r V^T$ 给出，其中 $D_r \in \mathbb{R}^{m \times m}$ 是通过将 $D \in \mathbb{R}^{m \times m}$ 中的元素 $d_{r+1}, \cdots, d_n$ 置零得到的。

证明见附录。

我们可以构建一个函数 `svd.r`，通过秩 $r$ 来近似矩阵 `z`，如下所示。它仅将 $D$ 的对角线元素（前 $d$ 个元素除外）置零。

图 6.1 我们比较了执行 svd.r(z, r) 后得到的矩阵与原始矩阵 z。水平轴和垂直轴分别显示 r 和 Frobenius 范数平方的差异。

![](img/e27da7dcc93efb526ee3284205ed4153_191_0.png)

```r
svd.r = function(z, r) {
  n = min(nrow(z), ncol(z))
  ss = svd(z)
  tt = ss$u %*% diag(c(ss$d[1:r], rep(0, n - r))) %*% t(ss$v)
  return(tt)
}
```

**示例 55** 执行函数 svd.r，我们检查其行为。输出结果如图 6.1 所示。

```r
m = 200; n = 150; z = matrix(rnorm(m * n), nrow = m)
F.norm = NULL; for (r in 1:n) {m = svd.r(z, r); F.norm = c(F.norm, norm(z - m, "F") ^ 2)}
plot(1:n, F.norm, type = "l", xlab = "Rank", ylab = "Squared Frobenius Norm")
```

**示例 56** 以下代码用于从原始 lion.jpg 获取另一个较低秩的图像文件。通常，如果图像采用 JPG 格式，则每个像素具有 256 个灰度值。此外，如果图像是彩色的，我们拥有蓝色、红色和绿色像素的信息。例如，如果显示尺寸为 480 × 360 像素，则总共有 480 × 360 × 3 个像素。以下代码针对秩 r = 2, 5, 10, 20, 50, 100 执行（图 6.2）。在执行该过程之前，我们需要预先在当前文件夹下生成一个文件夹 /compressed。

185

秩 2

秩 10

![](img/e27da7dcc93efb526ee3284205ed4153_192_0.png)

![](img/e27da7dcc93efb526ee3284205ed4153_192_1.png)

秩 10

秩 20

![](img/e27da7dcc93efb526ee3284205ed4153_192_2.png)

![](img/e27da7dcc93efb526ee3284205ed4153_192_3.png)

秩 50

秩 100

![](img/e27da7dcc93efb526ee3284205ed4153_192_4.png)

![](img/e27da7dcc93efb526ee3284205ed4153_192_5.png)

图 6.2 我们使用若干秩 $r$ 来近似图像文件 lion.jpg 的红、绿、蓝矩阵表示。我们观察到，秩越低，近似图像越不清晰。

```r
library(jpeg)
image = readJPEG('lion.jpg')
rank.seq = c(2, 5, 10, 20, 50, 100)
mat = array(0, dim = c(nrow(image), ncol(image), 3))
for (j in rank.seq) {
  for (i in 1:3) mat[, , i] = svd.r(image[, , i], j)
  writeJPEG(mat, paste("compressed/lion_compressed", "_mat_rank_", j, ".jpg", sep = ""))
}
```

对于下一节，我们假设以下情况。假设矩阵 $Z \in \mathbb{R}^{m \times n}$ 中由 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 索引的位置被观测到。给定 $z_{i,j} ((i, j) \in \Omega)$，我们希望找到秩至多为 $r$ 的矩阵 $M \in \mathbb{R}^{m \times n}$，使得 $M - Z$ 的 Frobenius 范数最小，即使得下式最小的 $M$

$$\|Z - M\|_F^2 + \lambda r$$

(6.4)

其中 $\lambda > 0$。

如果我们固定秩 $r$（这等价于固定某个 $\lambda$），问题就变成寻找秩为 $r$ 的矩阵 $M$，使得下式最小

$$\sum_{(i,j) \in \Omega} (z_{i,j} - m_{i,j})^2$$

为此，我们定义符号 $[\Omega, \cdot, \cdot]: [\Omega, A, B]$，其 $(i, j)$ 元素为

$$\begin{cases} a_{i,j}, & (i, j) \in \Omega \\ b_{i,j}, & (i, j) \notin \Omega \end{cases}$$

其中矩阵 $A = (a_{i,j})$，$B = (b_{i,j}) \in \mathbb{R}^{m \times n}$。

我们将通过奇异值分解用秩 $r$ 近似矩阵 $A$ 所得的矩阵记为 $\text{svd}(A, r)$。首先，我们随机初始化矩阵并重复更新

$$M \leftarrow \text{svd}([\Omega, Z, M], r).$$

(6.5)

例如，我们构建以下过程（此过程在局部最优处停止，无法收敛到使 (6.4) 最小的全局最优 $M$）。函数 $\text{mask}$ 对观测位置取 1，对未观测位置取 0；因此，$1 - \text{mask}$ 取相反的值。

```r
mat.r = function(z, mask, r) {
  z = as.matrix(z)
  min = Inf
  m = nrow(z); n = ncol(z)
  for (j in 1:5) {
    guess = matrix(rnorm(m * n), nrow = m)
    for (i in 1:10) guess = svd.r(mask * z + (1 - mask) * guess, r)
    value = norm(mask * (z - guess), "F")
    if (value < min) {min.mat = guess; min = value}
  }
  return(min.mat)
}
```

**示例 57** 为了获得使 (6.4) 最小的 $M$，我们重复更新 (6.5)。在内层循环中，秩被近似为 $r$，并对未观测值进行十次预测。在外层循环中，为了防止陷入局部解，我们改变初始值并执行五次，以找到使差值的 Frobenius 范数最小的解。

```r
library(jpeg)
image = readJPEG('lion.jpg')
m = nrow(image); n = ncol(image)
mask = matrix(rbinom(m * n, 1, 0.5), nrow = m)
rank.seq = c(2, 5, 10, 20, 50, 100)
mat = array(0, dim = c(nrow(image), ncol(image), 3))
for (j in rank.seq) {
  for (i in 1:3) mat[, , i] = mat.r(image[, , i], mask, j)
  writeJPEG(mat, paste("compressed/lion_compressed", "_mat_rank_", j, ".jpg", sep = ""))
}
```

如 (6.4) 所示的优化问题之所以困难，主要原因是计算秩的运算不是凸的。我们证明命题

对于任意 $A, B \in \mathbb{R}^{m \times n}$ 和 $0 < \alpha < 1$，

$$\text{rank}(\alpha A + (1 - \alpha)B) \leq \alpha \cdot \text{rank} A + (1 - \alpha) \text{rank} B \quad (6.6)$$

是错误的，这意味着 (6.4) 的优化问题不是凸的。

**示例 58** 以下是 (6.6) 的一个反例。如果

$$\alpha = 0.5, \quad A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \quad \text{and} \quad B = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix},$$

则 (6.6) 左边的秩为 2，右边的秩为 1。

## 6.3 范数

如果函数 $\| \cdot \| : \mathbb{R}^n \to \mathbb{R}$ 满足以下条件，则我们认为它是一个范数：

$$\|\alpha a\| = |\alpha| \|a\|$$
$$\|a\| = 0 \iff a = 0$$
$$\|a + b\| \leq \|a\| + \|b\|$$

其中 $\alpha \in \mathbb{R}$，$a, b \in \mathbb{R}^n$。本书中讨论的 L1 和 L2 范数满足这些条件。我们注意到范数是一个凸函数。事实上，根据第一个和最后一个条件，对于 $0 \leq \alpha \leq 1$，我们有

$$\|\alpha a + (1 - \alpha)b\| \leq \|\alpha a\| + \|(1 - \alpha)b\| = \alpha\|a\| + (1 - \alpha)\|b\|.$$

那么，$\|b\|_* := \sup_{\|a\| \leq 1} \langle a, b \rangle$ 也满足上述三个条件。事实上，如果 $b$ 中有一个元素非零，那么对于任何在 $b$ 的每个非零元素上与其符号相同的 $a$，我们有 $\langle a, b \rangle > 0$。因此，$\|b\|_* = 0 \iff b = 0$。此外，我们有

$$\sup_{\|a\| \leq 1} \langle a, b+c \rangle \leq \sup_{\|a\| \leq 1} \langle a, b \rangle + \sup_{\|a\| \leq 1} \langle a, c \rangle .$$

我们将这样的范数 $\|\cdot\|_*$ 视为 $\|\cdot\|$ 的对偶范数。

此外，对于矩阵，我们可以类似地定义范数及其对偶形式。下文中，我们用 $d_i(M)$ 表示矩阵 $M \in \mathbb{R}^{m \times n}$ 的第 $i$ 个奇异值。设 $m \geq n$。我们考虑

$$\|M\|^* := \sup_{\|x\|_2 \leq 1} \|Mx\|_2$$

为矩阵 $M$ 的谱范数，它也是一个范数：

$$\sup_{\|x\|_2 \leq 1} \|(M_1 + M_2)x\|_2 \leq \sup_{\|x\|_2 \leq 1} \|M_1x\|_2 + \sup_{\|x\|_2 \leq 1} \|M_2x\|_2$$

**命题 19** *矩阵 $M$ 的谱范数 $\|M\|^*$ 等于 $M$ 的最大奇异值 $d_1(M)$。*

**证明** 我们有

$$\sup_{\|x\|_2 \leq 1} \|Mx\|_2 = \sup_{\|x\|_2 \leq 1} \|UDV^Tx\|_2 = \sup_{\|x\|_2 \leq 1} \|DV^Tx\|_2 = \sup_{\|y\|_2 \leq 1} \|Dy\|_2 = d_1(M) ,$$

其中我们使用了 $\|UDV^Tx\|^2 = x^TVDU^TUDV^Tx = \|DV^Tx\|^2$ 以及对于 $y = V^Tx$ 有 $y^Ty = x^TVV^Tx = x^Tx$（$y = [1, 0, \dots, 0]^T$ 满足最后一个等式）。$\square$

我们定义矩阵 $M \in \mathbb{R}^{m \times n}$ 的范数 $\|\cdot\|^*$ 的对偶为

$$\|M\|_* := \sup_{\|Q\|^* \leq 1} \langle M, Q \rangle ,$$

其中内积 $\langle M, Q \rangle$ 是 $M^TQ$ 的迹。我们将 $M$ 的谱范数的对偶 $\|M\|_*$ 视为核范数。

我们陈述一个在推导本节结论中起重要作用的不等式。

**命题 20** *对于矩阵 $Q, M \in \mathbb{R}^{m \times n}$，如果 $d_1(M), \dots, d_n(M)$ 是 $M$ 的奇异值，那么我们有*

$$\langle Q, M \rangle \leq \|Q\|^* \sum_{i=1}^n d_i(M) ,$$

当且仅当

$$d_1(Q) = \cdots = d_r(Q) \geq d_{r+1}(Q) \geq \cdots \geq d_n(Q)$$

时等号成立。

并且对于每个 $i = 1, \dots, r$，要么 $u_i(Q) = u_i(M)$，$v_i(Q) = v_i(M)$，要么 $u_i(Q) = -u_i(M)$，$v_i(Q) = -v_i(M)$，其中我们对 $M$ 和 $Q$ 进行了奇异值分解：$M = \sum_{i=1}^n d_i(M) u_i(M) v_i(M)$，$Q = \sum_{i=1}^n d_i(Q) u_i(Q) v_i(Q)$。

证明见附录。

**命题 21** 矩阵 $M$ 的核范数 $\|M\|_*$ 等于其奇异值之和 $\sum_{i=1}^n d_i(M)$。

**证明** 若 $M$ 的奇异值分解为 $M = UDV^T$，由 (6.2) 式，取 $Q = UV^T$，我们有

$$\langle Q, M \rangle = \langle UV^T, UDV^T \rangle = \text{trace}(VU^T UDV^T) = \text{trace}(V^T V U^T U D) = \text{trace} D = \sum_{i=1}^r d_i(M),$$

其中 $d_i(M)$ 是 $M$ 的第 $i$ 个奇异值。由于 $Q$ 的最大特征值为 1，只需证明 $\sup_{d_i(Q) \le 1} \langle Q, M \rangle \le \sum_{i=1}^n d_i(M)$。然而，由命题 20，我们有

$$\sup_{d_i(Q) \le 1} \langle Q, M \rangle \le \sup_{d_i(Q) \le 1} \sum_{i=1}^n d_i(M) d_1(Q) = \sum_{i=1}^n d_i(M),$$

这就完成了证明。$\square$

特别地，核范数 $\|\cdot\|_*$ 是凸的。注意命题 20 可以写成 $\|M\|_* \|Q\|_* \ge \langle M, Q \rangle$。

接下来，我们考虑集合 $G \in \mathbb{R}^{m \times n}$，使得对于任意 $B \in \mathbb{R}^{m \times n}$，

$$\|B\|_* \ge \|A\|_* + \langle G, B - A \rangle \qquad (6.7)$$

成立，该集合是 $\|\cdot\|_*$ 在 $A \in \mathbb{R}^{m \times n}$ 处的一个次导数。

**命题 22** 设 $r \ge 1$ 是 $A$ 的秩。$G = \sum_{i=1}^n d_i(G) u_i(G) v_i(G)^T$ 是核范数 $\|\cdot\|_*$ 在矩阵 $A \in \mathbb{R}^{m \times n}$ 处的次导数的充要条件如下：

$$d_1(G) = \cdots = d_r(G) = 1$$
$$1 \ge d_{r+1}(G) \ge \cdots \ge d_n(G) \ge 0$$
并且对于每个 $i = 1, \dots, r$，要么 $u_i(G) = u_i(A)$，$v_i(G) = v_i(A)$，要么
$$u_i(G) = -u_i(A), v_i(G) = -v_i(A).$$

*证明* 我们先证必要性。由于 (6.7) 式即使在 $B$ 为零矩阵时也必须成立，我们有

$\langle G, A \rangle \geq \|A\|_*$。

结合命题 20 和 21，我们有

$\|A\|_* \|G\|^* \geq \|A\|_*$, (6.8)

这意味着 $\|G\|^* \geq 1$。另一方面，如果我们将 $B = A + u_* v_*^T$ 代入 (6.7) 式，其中 $u_*$，$v_*$ 是 $G$ 的最大奇异值对应的左右奇异向量，那么我们有

$\|A + u_* v_*^T\|_* \geq \|A\|_* + \langle G, u_* v_*^T \rangle$。

因为 $\|\cdot\|_*$ 是凸的（三角不等式），我们有

$\|A\|_* + \|u_* v_*^T\|_* \geq \|A\|_* + \|G\|^*$,

这意味着 $\|G\|^* \leq 1$。由 (6.8) 式的等号成立以及命题 20 和 $d_1(G) = \|G\|^*$，必要性得证。

接下来我们证充分性。如果我们将 $M = B$ 和 $Q = G$ 代入命题 20，当 $\|G\|^* = 1$ 时，我们有

$\|B\|_* \geq \langle G, B \rangle$. (6.9)

此外，在推导出的必要条件下，我们有

$\langle G, A \rangle = \text{trace} \left( \sum_{i=1}^r v_i(A) d_i u_i(A)^T \sum_{j=1}^n u_j(G) v_j(G)^T \right) = \sum_{j=1}^r d_i = \|A\|_*$. (6.10)

因此，(6.9) 和 (6.10) 意味着 (6.7)，这就完成了证明。$\square$

## 6.4 低秩估计的稀疏估计

在前面的章节中，我们证明了 $M$ 的核范数 $\|M\|_* = \sum_{i=1}^n d_i(M)$ 是凸的，并推导了其次导数。下面我们求解使下式最小化的矩阵 $M \in \mathbb{R}^{m \times n}$：

$L := \frac{1}{2} \sum_{(i,j) \in \Omega} (z_{i,j} - m_{i,j})^2 + \lambda \|M\|_*$ (6.11)

其中 $Z \in \mathbb{R}^{m \times n}$，$\Omega \subseteq \{(i, j) \mid i = 1, \dots, m, j = 1, \dots, n\}$，且 $\lambda > 0$ [19]。

由命题 22，$\| \cdot \|_*$ 在 $M := \sum_{i=1}^n d_i u_i v_i^T$ 处的次导数 $G$ 为

$$G = \sum_{i=1}^r u_i v_i^T + \sum_{i=r+1}^n \tilde{d}_i \tilde{u}_i \tilde{v}_i^T$$

当 $M$ 的秩为 $r$ 时，其中 $\tilde{u}_{r+1}, \dots, \tilde{u}_n$ 和 $\tilde{v}_{r+1}, \dots, \tilde{v}_n$ 是与 $G$ 的奇异值 $1 \ge \tilde{d}_{r+1}, \dots, \tilde{d}_n$ 相关的奇异向量。

因此，如果我们对 (6.11) 式两边关于矩阵 $M = (m_{i,j})$ 求导，我们得到

$$[\Omega, M - Z, 0] + \lambda G \,,$$

其中对 $m_{i,j}$ 求导得到的值是 $\frac{\partial L}{\partial m_{i,j}}$。

接下来，我们证明当 $M$ 的秩 $r < n, m$ 时，$\|M\|_*$ 不能在没有次导数的情况下对 $M$ 求导。如果我们将 $M$ 写为 $M = \sum_{i=1}^r u_i d_i v_i^T$，对于 $\epsilon > 0$，我们有

$$\frac{\|M + \epsilon u_j v_j^T\|_* - \|M\|_*}{\epsilon} = \frac{\sum_{i=1}^r d_i + \epsilon \|u_j v_j^T\|_* - \sum_{i=1}^r d_i}{\epsilon} = 1$$
$$\frac{\|M - \epsilon u_j v_j^T\|_* - \|M\|_*}{-\epsilon} = \frac{\sum_{i=1}^r d_i - \epsilon \|u_j v_j^T\|_* - \sum_{i=1}^r d_i}{-\epsilon} = 1$$

对于 $j = 1, \dots, r$。另一方面，因为对于 $j = r + 1, \dots, n$，$d_j = 0$，如果我们将 $\epsilon u_j v_j^T$ 从 $M$ 中减去，那么由于奇异值不能为负，其中一个奇异向量会乘以 $-1$，我们得到 $d_j = \epsilon$。如果我们将 $\epsilon u_j v_j^T$ 加到 $M$ 上，我们得到 $d_j = \epsilon$。

假设我们仅在位置 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 处有观测值 $Z \in \mathbb{R}^{m \times n}$，并且我们对 (6.11) 式关于 $M = (m_{i,j})$ 取次导数，得到以下方程：

$$[\Omega, M - Z, 0] + \lambda \left( \sum_{i=1}^r u_i v_i^T + \sum_{k=r+1}^n d_k \tilde{u}_k \tilde{v}_k^T \right) = 0 \,.$$

Mazumder 等人 (2010) [19] 证明，当从任意初始值 $M_0$ 开始，并通过以下方式更新 $M_t$ 直到收敛时，

$$M_{t+1} \leftarrow S_{\lambda}([\Omega, Z, M_t])$$

(6.13) 式中 $M$ 的两边会重合。这个矩阵 $M$ 满足 (6.12) 式，其中 $S_{\lambda}(W)$ 表示一个矩阵，其奇异值 $d_i, i = 1, \dots, n$ 被替换为：如果 $d_i \ge \lambda$ 则为 $d_i - \lambda$，否则为零。因此，对 $[\Omega, Z, M]$ 进行奇异值分解，并从奇异值 $d_k$ 中减去 $\min\{\lambda, d_k\}$，使得得到的奇异值非负。

注意，如果在更新 (6.13) 中令 $M_{t+1} = M_t = M$，则可以得到 (6.12) 式。例如，我们可以构造函数 `soft.svd`，给定 $Z = U D V^T$，返回 $Z' = U D' V^T$，其中 $D$ 和 $D'$ 是对角矩阵，对角元素分别为 $d_k$ 和 $d'_k := \max\{d_k - \lambda, 0\}, k = 1, \dots n$。

```r
soft.svd = function(lambda, z) {
  n = ncol(z); ss = svd(z); dd = pmax(ss$d - lambda, 0)
  return(ss$u %*% diag(dd) %*% t(ss$v))
}
```

那么，更新 (6.13) 可以构建如下。

```r
mat.lasso = function(lambda, z, mask) {
  z = as.matrix(z); m = nrow(z); n = ncol(z)
  guess = matrix(rnorm(m * n), nrow = m)
  for (i in 1:20) guess = soft.svd(lambda, mask * z + (1 - mask) * guess)
  return(guess)
}
```

**示例 59** 对于与示例 55 相同的图像，我们构建一个过程，使得当我们遮盖部分图像时，我们能恢复整个图像。更准确地说，我们对 $p = 0.5, 0.25$ 和 $\lambda = 0.5, 0.1$ 应用函数 `soft.svd` 和 `mat.lasso` 来恢复图像（图 6.3），其中 $\lambda$ 的值越大，秩越低。

![](img/e27da7dcc93efb526ee3284205ed4153_199_0.png)

![](img/e27da7dcc93efb526ee3284205ed4153_199_1.png)

![](img/e27da7dcc93efb526ee3284205ed4153_199_2.png)

![](img/e27da7dcc93efb526ee3284205ed4153_199_3.png)

**图 6.3** 我们从 lion.jpg 未遮盖位置 $\Omega$ 的图像中获得最小化 (6.11) 的图像，其中 $p = 0.25, 0.5, 0.75$ 是（未遮盖）观测值的比例，$\lambda$ 是 (6.11) 中的参数，且 $\lambda$ 的值越大，秩越低

```r
library(jpeg)
image = readJPEG('lion.jpg')
m = nrow(image[, , 1]); n = ncol(image[, , 1])
p = 0.5
lambda = 0.5
mat = array(0, dim = c(m, n, 3))
mask = matrix(rbinom(m * n, 1, p), ncol = n)
for (i in 1:3) mat[, , i] = mat.lasso(lambda, image[, , i], mask)
writeJPEG(mat, paste("compressed/lion_compressed", "_mat_soft.jpg", sep = ""))
```

## 附录：命题证明

**命题 18** (Eckart-Young 定理) 设 $m \leq n$。给定观测值 $Z = U D V^T \in \mathbb{R}^{m \times n}$，其中 $U \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{n \times n}$，且 $Z$ 的秩为 $m$。秩至多为 $r$ 且使 $\|Z - M\|_F$ 最小的 $M \in \mathbb{R}^{m \times n}$ 由 $U D_r V^T$ 给出，其中 $D_r \in \mathbb{R}^{m \times m}$ 是通过将 $D \in \mathbb{R}^{m \times m}$ 中的元素 $d_{r+1}, \cdots, d_n$ 置零得到的。

**证明** 在下文中，我们假设 $Z \in \mathbb{R}^{m \times n}$ ($m \leq n$) 的奇异值分解可以写为 $Z = U D V^T$，其中 ($U \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times m}$，且 $V \in \mathbb{R}^{n \times m}$)。

如果 $M \in \mathbb{R}^{m \times n}$ 的秩为 $r$，则存在 $Q \in \mathbb{R}^{m \times r}$ 和 $A \in \mathbb{R}^{r \times n}$ 使得 $M = Q A$ 且 $Q^T Q = I$。事实上，由于秩为 $r$，我们可以取 $Q$ 的每一列 $Q_i$ ($i = 1, \ldots, r$) 作为基，$M$ 的第 $j$ 列 ($j = 1, \ldots, n$) 可以写为 $\sum_{i=1}^r Q_i a_{i,j}$。

那么，最优的 $A = (a_{i,j})$ 可以用 $Q$ 表示为 $Q^T Z$。事实上，如果我们对

$$\frac{1}{2} \|Z - Q A\|_F^2 = \frac{1}{2} \sum_{i=1}^m \sum_{j=1}^n (z_{ij} - \sum_{k=1}^r q_{i,k} a_{k,j})^2$$

关于 $A$ 的元素 $a_{p,q}$ 求导，那么它变为 $- \sum_{i=1}^m (z_{i,q} - \sum_{k=1}^r q_{i,k} a_{k,q}) q_{i,p}$，这是 $-Q^T (Z - Q A) = -Q^T Z + A$ 的 $(p, q)$ 元素。

此外，对于 $\Sigma = Z Z^T$ 和 $M := Q Q^T Z$，我们有

$$\|Z - M\|_F^2 = \|Z^T (I - Q Q^T)\|_F^2 = \text{trace } \Sigma - \text{trace}(Q^T \Sigma Q) \,,$$

这意味着问题简化为寻找使 $\text{trace}(Q^T \Sigma Q)$ 最大化的 $Q$ 值。事实上，我们从 (6.1) 推导出

$\|Z^T(I - QQ^T)\|_F^2 = \text{trace}((I - QQ^T)\Sigma(I - QQ^T))$

而右侧可以转换为

$\text{trace}((I - QQ^T)^2\Sigma) = \text{trace}((I - QQ^T)\Sigma) = \text{trace}\Sigma - \text{trace}(Q^T\Sigma Q)$

其中第一个和最后一个等式使用了 (6.2)。因此，问题进一步简化为最大化 $\text{trace}(Q^T\Sigma Q)$。然后，利用 $U^T U = UU^T = I$，$Q^T Q = I$ 以及 $R := U^T Q \in \mathbb{R}^{m \times r}$，从

$Q^T \Sigma Q = Q^T Z Z^T Q = Q^T U D^2 U^T Q = R^T D^2 R$

问题简化为在 $R^T R = Q^T U U^T Q = Q^T Q = I$ 的条件下最大化 $\text{trace}(R^T D^2 R)$。

此外，如果我们令 $H := RR^T \in \mathbb{R}^{m \times m}$ 并将其 $(i, j)$ 元素记为 $h_{i,j}$，那么，正如我们将看到的，$h_{1,1} = \cdots = h_{r,r} = 1$ 且 $h_{r+1,r+1} = \cdots = h_{m,m} = 0$ 是最优解。

如果我们应用 (6.2)，那么我们有

$\text{trace} H = \text{trace}(RR^T) = \text{trace}(R^T R) = r$

由 $h_{i,j} = \sum_{k=1}^r r_{i,k} r_{j,k}$，我们有 $h_{i,i} = \sum_{k=1}^r r_{i,k}^2 \ge 0$。此外，如果我们将其与通过向 $R \in \mathbb{R}^{m \times r}$ 添加 $m - r$ 列而获得的 $S \in \mathbb{R}^{m \times m}$ $S^T S = SS^T = I_m$ 进行比较，那么 $h_{i,i}$ 是 $R$ 沿第 $i$ 行的列的平方和，并且不超过 1。因为 $R^T D^2 R$ 的 $(i, j)$ 元素是 $\sum_{k=1}^m r_{k,i} r_{k,j} d_k^2$，由 (6.2)，迹为

$\text{trace}(R^T D^2 R) = \text{trace}(RR^T D^2) = \sum_{i=1}^m h_{i,i} d_i^2$

由 $R^T R = I_r$，我们有 $\sum_{i=1}^m h_{i,i} = \sum_{i=1}^m \sum_{j=1}^r r_{i,j}^2 = r$。因此，$h_{1,1} = \cdots = h_{r,r} = 1$ 且 $h_{r+1,r+1} = \cdots = h_{m,m} = 0$ 是解。

那么，对于 $i = r + 1, \ldots, m$，$h_{i,i} = 0$ 意味着 $\sum_{j=1}^r r_{i,j}^2 = 0$，即 $r_{i,j} = 0$ ($j = 1, \ldots, r$)。因此，这个 $R$ 可以使用任意正交矩阵 $R_r \in \mathbb{R}^{r \times r}$ 写成 $R = \begin{bmatrix} R_r \ O \end{bmatrix} \in \mathbb{R}^{m \times r}$，其中 $O \in \mathbb{R}^{r \times (m-r)}$ 是零矩阵。

注意，通过将 $U$ 除前 $r$ 列外替换为零而获得的矩阵 $U_r$ 是对应于解的 $Q$。事实上，对于 $U = [U_r \ U_{m-r}]$，

附录：命题证明

195

$U_r \in \mathbb{R}^{m \times r}$，$U_{m-r} \in \mathbb{R}^{m \times (m-r)}$，且 $Q \in \mathbb{R}^{m \times r}$，我们有 $\begin{bmatrix} R_r \ O \end{bmatrix} = \begin{bmatrix} U_r^T \ U_{m-r}^T \end{bmatrix} Q$ 且 $Q = [U_r \quad U_{m-r}] \begin{bmatrix} R_r \ O \end{bmatrix} = U_r R_r$。

最后，我们有

$$M = QQ^T Z = U_r U_r^T Z = U_r U_r^T [U_r \quad U_{m-r}] DV^T = U_r [I \quad O] DV^T = [U_r \quad U_{m-r}] \begin{bmatrix} D_r & O \\ O & O \end{bmatrix} V^T = U D_r V^T,$$

这完成了证明。$\square$

**命题 20** *对于矩阵 $Q, M \in \mathbb{R}^{m \times n}$，如果 $d_1(M), \ldots, d_n(M)$ 是 $M$ 的奇异值，那么我们有*

$$\langle Q, M \rangle \leq \|Q\|^* \sum_{i=1}^n d_i(M),$$

*其中等式成立当且仅当*

$$d_1(Q) = \cdots = d_r(Q) \geq d_{r+1}(Q) = \cdots = d_n(Q) = 0$$

*并且对于每个 $i = 1, \ldots, r$，要么 $u_i(Q) = u_i(M)$，$v_i(Q) = v_i(M)$，要么 $u_i(Q) = -u_i(M)$，$v_i(Q) = -v_i(M)$，其中我们将 $M, Q$ 奇异分解为 $M = \sum_{i=1}^n d_i(M) u_i(M) v_i(M)$ 和 $Q = \sum_{i=1}^n d_i(Q) u_i(Q) v_i(Q)$。*

**证明** *使用 (6.2)，我们有*

$$\langle Q, M \rangle = \text{trace}(Q^T U D V^T) = \text{trace}(V^T Q^T U D) = \langle U^T Q V, D \rangle$$
$$= \sum_{i=1}^n d_i(M) \cdot (U^T Q V)_{i,i} = \sum_{i=1}^n d_i(M) u_i(M)^T Q v_i(M)$$
$$= \sum_{i=1}^n d_i(M) u_i(M)^T u_i(Q) d_i(Q) v_i^T(Q) v_i(M)$$
$$\leq \sum_i d_i(M) d_1(Q) = \|M\|_* \|Q\|^*$$

*等式成立当且仅当对于 $d_i \neq 0$ 的 $i$，*

$$u_i(M)^T u_i(Q) d_i(Q) v_i^T(Q) v_i(M) = d_1(Q),$$

*即 $d_i(Q) = d_1(q)$ 且*

$$u_i(M)^T u_i(Q) \cdot v_i(Q)^T v_i(M) = 1 \qquad (6.14)$$

对于 $i = 1, \dots, r$，因为 $u_i(M), u_i(Q), v_i(M), v_i(Q)$ 的长度为 1。注意 (6.14) 意味着要么 $u_i(M) = u_i(Q)$，$v_i(Q) = v_i(M)$，要么 $u_i(M) = -u_i(Q)$，$v_i(Q) = -v_i(M)$，这完成了证明。$\square$

## 练习 76–87

76. 对于奇异分解，回答以下问题。

(a) 对于对称矩阵，奇异值分解和特征值分解之间存在什么关系？对于非负定矩阵呢？

(b) 假设 $m \leq n$。我们将 $Z \in \mathbb{R}^{m \times n}$ 的奇异分解定义为奇异分解 $Z^T = \bar{U} D \bar{V}^T$ 的转置。在 $Z = U D V^T$ 中，$U, D, V$ 的尺寸是多少？

77. 证明以下内容：

(a) $\|Z\|_F^2 = \text{trace}(Z^T Z)$，其中 $\|Z\|_F$ 是 $Z \in \mathbb{R}^{m \times n}$ 中 $mn$ 个元素的平方和的平方根（$Z$ 的 Frobenius 范数）。

提示 对于 $Z = (z_{i,j})$，$Z^T Z$ 的第 $i$ 个对角元素是 $\sum_{j=1}^n z_{i,j}^2$。

(b) 设 $l, m, n \geq 1$。对于矩阵 $A \in \mathbb{R}^{l \times m}$，$B \in \mathbb{R}^{m \times n}$，$C \in \mathbb{R}^{n \times l}$，我们有 $\text{trace}(ABC) = \text{trace}(BCA)$。

78. 提出一个反例来反驳“矩阵秩是凸函数”的说法：

对于任意 $A, B \in \mathbb{R}^{m \times n}$ 和 $0 < \alpha < 1$，我们有

$$\text{rank}(\alpha A + (1 - \alpha)B) \leq \alpha \cdot \text{rank} A + (1 - \alpha) \text{rank} B.$$

提示 找到 $A, B$ 使得 $m = n = 2$，秩 $A$ = 秩 $B = 1$。

79. 当 $Z \in \mathbb{R}^{m \times n}$ 的奇异分解可以写成 $Z = U D V^T$ 时，$^1$ 我们证明给定 $Z = U D V^T$，最小化 $\|Z - M\|_F$ 且秩至多为 $r$ 的矩阵 $M$ 是 $U D_r V^T$（Eckart–Young 定理），其中 $D_r$ 是对角矩阵 $D$，使得 $d_{r+1} = \dots = d_n = 0$。我们假设 $Z$ 的秩为 $m$。

(a) 如果 $M$ 的秩为 $r$，使用矩阵 $Q \in \mathbb{R}^{m \times r}$（$Q^T Q = I_r$，$m \geq r$），我们可以将其写为 $M = QA$。事实上，如果秩为 $r$，我们可以取 $Q$ 的列 $Q_j$（$j = 1, \dots, r$）作为基，这意味着 $M$ 的第 $j$ 列可以写为 $\sum_{i=1}^r Q_i a_{i,j}$。证明最优的 $A = (a_{i,j})$ 可以使用矩阵 $Q$ 写为 $Q^T Z$。

提示 如果我们对 $\frac{1}{2}\|Z - QA\|_F^2 = \frac{1}{2} \sum_i \sum_j (z_{ij} - \sum_k q_{ik} a_{kj})^2$ 关于 $A$ 的元素 $a_{p,q}$ 求导，我们得到 $-\sum_{i=1}^{m} (z_{i,q} - \sum_{k=1}^{r} q_{i,k} a_{k,q}) q_{i,p}$，这是 $-Q^T(Z - QA)$ 的 $(p, q)$ 元素。

$^1$ 如果 $m \geq n$，那么 $U \in \mathbb{R}^{m \times n}$，$D \in \mathbb{R}^{n \times n}$，且 $V \in \mathbb{R}^{n \times n}$；如果 $m \leq n$，那么 $U \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times m}$，且 $V \in \mathbb{R}^{n \times m}$。

(b) 设 $\Sigma := ZZ^T$。证明
$$\|Z - M\|_F^2 = \|Z^T(I - QQ^T)\|_F^2 = \text{trace } \Sigma - \text{trace}(Q^T \Sigma Q),$$
这意味着最小化 $\|Z - M\|_F^2$ 简化为寻找使 $\text{trace}(Q^T \Sigma Q)$ 最大化的 $Q$。
*提示* $\|Z^T(I - QQ^T)\|_F^2 = \text{trace}((I - QQ^T)\Sigma(I - QQ^T))$ 可以从练习 77(a) 推导出来，并从练习 77(b) 变为 $\text{trace}((I - QQ^T)^2 \Sigma)$。

(c) 证明 (b) 进一步简化为寻找使 $\text{trace}(R^T D^2 R)$ 最大化的正交矩阵 $R \in \mathbb{R}^{m \times r}$。
*提示* 证明 $Q^T \Sigma Q = Q^T U D^2 U^T Q$ 且
$$Q \text{ 正交} \iff R := U^T Q \text{ 正交}.$$

(d) 设 $H = RR^T$，$h_{i,i}$（$i = 1, \dots, m$）为对角元素。通过证明以下陈述，证明 $h_{1,1} = \cdots = h_{r,r} = 1$，$h_{r+1,r+1} = \cdots = h_{m,m} = 0$ 是最优解。
i. $\sum_{i=1}^{m} h_{i,i} = r$
ii. $\text{trace } H = r$
iii. $0 \le h_{i,i} \le 1$
iv. $\text{trace}(R^T D^2 R) = \sum_{i=1}^{m} h_{i,i} d_i^2$
*提示* 因为 $R$ 通过添加列变成方正交矩阵，对于方阵，行和列的平方和都是一。

(e) 证明 (d) 的解可以使用任意正交矩阵 $R_r \in \mathbb{R}^{r \times r}$ 写成 $R = \begin{bmatrix} R_r \ O \end{bmatrix} \in \mathbb{R}^{m \times r}$，其中 $O \in \mathbb{R}^{r \times (m-r)}$ 是零矩阵。

(f) 设 $U_+$ 是 $U$ 除前 $r$ 列外所有列都为零的矩阵。证明 $U_+$ 是对应于 (e) 的 $Q$，且 $M = QQ^T Z = U_+ U_+^T Z = U D_r V^T$。
*提示* 对于 $U = [U_+ \ U_-]$，$U_+ \in \mathbb{R}^{m \times r}$，且 $U_- \in \mathbb{R}^{m \times (m-r)}$，$Q \in \mathbb{R}^{m \times r}$，我们有 $\begin{bmatrix} R_r \ O \end{bmatrix} = \begin{bmatrix} U_+^T \ U_-^T \end{bmatrix} Q$，由此我们推导出 $Q = U_+ R_r$。

80. 基于练习 79，我们构建一个函数 `svd.r` 来通过秩 $r$ 近似矩阵 $z$。填空。
*提示* 在乘法前转置 `ss$v`。

```
r
svd.r = function(z, r) {
  n = min(nrow(z), ncol(z)); ss = svd(z)
```

return(ss$u %*% diag(c(ss$d[1:r], rep(0, n - r)))) %*% ## 空白 (1) ##
}
### 如果假设 r 至少为 2，则以下代码是可行的。
svd.r = function(z, r) {
  ss = svd(z); return(ss$u[, 1:r] %*% diag(ss$d[1:r]) %*% ## 空白 (2) ##)
}
```

此外，执行以下代码以检查其行为。

```
m = 100; n = 80; z = matrix(rnorm(m * n), nrow = m)
F.norm = NULL
for (r in 1:n) {m = svd.r(z, r); F.norm = c(F.norm, norm(z - m, "F"))}
plot(1:n, F.norm, type = "l", xlab = "Rank", ylab = "Squared Frobenius norm")
```

81. 以下代码是获取另一个与 lion.jpg 具有相同低秩的图像文件的过程。通常，在 JPG 格式中，每个像素具有 256 级灰度信息。它包含蓝色、红色和绿色三种颜色的信息。例如，如果我们有 480 × 360 像素的垂直和水平尺寸，那么 480 × 360 × 3 的每个像素将持有 256 个值中的一个。在下面的代码中，秩为 r = 2, 5, 10, 20, 50, 100。这次，我们对红色、绿色和蓝色进行低秩近似（图 6.2）。需要预先在当前文件夹下创建一个名为 /compressed 的文件夹。

```
library(jpeg)
image = readJPEG('lion.jpg')
rank.seq = c(2, 5, 10, 20, 50, 100)
mat = array(0, dim = c(nrow(image), ncol(image), 3))
for (j in rank.seq) {
  for (i in 1:3) mat[, , i] = svd.r(image[, , i], j)
  writeJPEG(mat,
            paste("compressed/lion_compressed", "_svd_rank_", j, ".jpg", sep = ""))
}
```

82. 假设我们仅观察矩阵 Z ∈ ℝ^{m×n} 中 Ω ⊆ {1, ..., m} × {1, ..., n} 位置的值。从 z_{i,j} ((i, j) ∈ Ω)，我们找到秩为 r 的矩阵 M，使得矩阵 M 和 Z 之间的差的 Frobenius 范数最小。在以下过程中，mask 是一个矩阵，其在观测位置为 1，在未观测位置为 0（在 1 - mask 中，值 1 和 0 被反转）。在内层循环中，秩被近似为 r，并且未观测值被预测十次。在外层循环中，为了防止陷入局部解，初始值被改变并执行五次，以找到使差的 Frobenius 范数最小的解。填写空白并执行该过程。

```
mat.r = function(z, mask, r) {
  z = as.matrix(z)
  min = Inf
  m = nrow(z); n = ncol(z)
  for (j in 1:5) {
    guess = matrix(rnorm(m * n), nrow = m)
    for (i in 1:10) guess = svd.r(mask * z + (1 - mask) * guess, r)
    value = norm(mask * (z - guess), "F")
    if (value < min) {min.mat = ## 空白 (1) ##; min = ## 空白 (2) ##}
  }
  return(min.mat)
}

library(jpeg)
image = readJPEG('lion.jpg')
m = nrow(image); n = ncol(image)
mask = matrix(rbinom(m * n, 1, 0.5), nrow = m)
rank.seq = c(2, 5, 10, 20, 50, 100)
mat = array(0, dim = c(nrow(image), ncol(image), 3))
for (j in rank.seq) {
  for (i in 1:3) mat[, , i] = mat.r(image[, , i], mask, j)
  writeJPEG(mat,
            paste("compressed/lion_compressed", "_mat_rank_", j, ".jpg"
            , sep = ""))
}
```

在下文中，当 $Z$ 的奇异值为 $d_1, \dots, d_n$ 时，我们将和 $\sum_{i=1}^n d_i(Z)$ 视为核范数，并记为 $\|Z\|_*$。此外，我们将最大值 $\max\{d_1, \dots, d_n\}$ 视为谱范数，并记为 $\|Z\|^*$。

83. 证明以下关于范数的命题。

(a) 矩阵范数是凸的。
(b) 对偶范数满足范数的定义。
(c) 核范数是谱范数的对偶。

84. 对于相同大小的矩阵 $A$ 和 $B$，证明 $\|A\|_* \|B\|^* \geq \langle A, B \rangle$，并推导出等式成立的条件。

85. 推导核范数 $\|\cdot\|_*$ 在矩阵 $M$ 处的次导数。

86. 对于 $Z \in \mathbb{R}^{m \times n}$，$\Omega \subseteq \{(i, j) \mid i = 1, \dots, m, \; j = 1, \dots, n\}$，$\lambda > 0$，我们希望找到最小化以下目标的 $M \in \mathbb{R}^{m \times n}$：

$$L := \frac{1}{2} \sum_{(i, j) \in \Omega} (z_{i, j} - m_{i, j})^2 + \lambda \|M\|_* \quad (\text{cf. } (6.11)). \tag{6.15}$$

假设我们仅在位置 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 处有观测值 $Z \in \mathbb{R}^{m \times n}$，并且我们对 $M = (m_{i, j})$ 取 (6.11) 的次导数，得到以下方程：

$$[\Omega, M - Z, 0] + \lambda \left( \sum_{i=1}^r u_i v_i^T + \sum_{k=r+1}^n d_k \tilde{u}_k v_k^T \right) = 0. \tag{6.16}$$

Mazumder 等人 (2010) [19] 表明，从任意初始值 $M_0$ 开始，并通过以下方式更新 $M_t$

$$M_{t+1} \leftarrow S_{\lambda}([\Omega, Z, M_t])$$

直到收敛，(6.17) 中 $M$ 的两边会重合。证明这个矩阵 $M$ 满足 (6.16)，其中 $S_{\lambda}(W)$ 表示一个矩阵，其奇异值 $d_i$，$i = 1, \dots, n$，如果 $d_i \ge \lambda$ 则替换为 $d_i - \lambda$，否则替换为零。

*提示* 对 $[\Omega, Z, M]$ 进行奇异值分解，并从奇异值 $d_k$ 中减去 $\min\{\lambda, d_k\}$，使得得到的奇异值为非负。如果我们设 $M_{t+1} = M_t = M$，则我们得到 (6.16)。

87. 我们构建函数 `soft.svd`，给定 $Z = U D V^T$，返回 $Z' = U D' V^T$，其中 $D$ 和 $D'$ 是对角矩阵，其对角线元素为 $d_k$ 和 $d'_k := \max\{d_k - \lambda, 0\}, k = 1, \dots, n$。填写空白。

```
soft.svd = function(lambda, z) {
  n = ncol(z); ss = svd(z); dd = pmax(ss$d - lambda, 0)
  return(## 空白 ##)
}
```

对于下面的程序，通过改变 $p$ 和 $\lambda$ 的值来获得三张图像。

```
mat.lasso = function(lambda, z, mask) {
  z = as.matrix(z); m = nrow(z); n = ncol(z)
  guess = matrix(rnorm(m * n), nrow = m)
  for (i in 1:20) guess = soft.svd(lambda, mask * z + (1 - mask) * guess)
  return(guess)
}

library(jpeg)
image = readJPEG('lion.jpg')
m = nrow(image[, , 1]); n = ncol(image[, , 1])
p = 0.5
lambda = 0.5
mat = array(0, dim = c(m, n, 3))
mask = matrix(rbinom(m * n, 1, p), ncol = n)
for (i in 1:3) mat[, , i] = mat.lasso(lambda, image[, , i], mask)
writeJPEG(mat, paste("compressed/lion_compressed", "_mat_soft.jpg", sep = ""))
```

## 第 7 章
多元分析

在本章中，我们考虑多元分析问题中的稀疏估计，例如主成分分析和聚类。主成分分析有两种等价的定义：找到最大化方差的正交向量，以及找到在降维时最小化重构误差的向量。本章首先介绍主成分分析的稀疏估计方法，其中 SCoTLASS 和 SPCA 很受欢迎。在每种情况下，目的都是找到具有少量非零分量的主成分向量。另一方面，引入稀疏估计对于聚类选择变量至关重要。特别是，我们考虑 K-means 和凸聚类问题。后者的优势在于它成为一个凸优化问题，因此不会陷入局部最优解。

### 7.1 主成分分析 (1): SCoTLASS

在下文中，我们假设矩阵 $X = (x_{i,j}) \in \mathbb{R}^{N \times p}$ 是中心化的：我们从每列中减去算术平均值，每列的平均值为零 $\sum_{i=1}^N x_{i,j} = 0 \ (j = 1, \dots, p)$。
令 $v_1$ 为在 $\|v\| = 1$ 约束下最大化
$$\|Xv\|^2. \tag{7.1}$$
的 $v \in \mathbb{R}^p$。
令 $v_2$ 为在 $\|v\| = 1$ 约束下与 $v_1$ 正交且最大化 (7.1) 的 $v \in \mathbb{R}^p$，依此类推。通过这种方式，找到标准正交系 $V = [v_1, \dots, v_p]$ 被称为主成分分析 (PCA)。我们稍后考虑 $v_1, \dots, v_p$ 正交的约束，首先在 $\|v\| = 1$ 下找到最大化 $\|Xv\|^2$ 的 $v$。对于每个 $j = 1, \dots, p$，因为这个 $v_j$ 最大化

$\|Xv_j\|^2 - \mu(\|v_j\|^2 - 1)$，

如果我们对 $v_j$ 求导，我们有

$X^T Xv_j - \mu_j v_j = 0$

更准确地说，使用基于 $X$ 的样本协方差 $\Sigma := \frac{1}{N} X^T X$ 和 $\lambda_j := \frac{\mu_j}{N}$，我们可以表示为

$\Sigma v_j = \lambda_j v_j$ . (7.2)

我们注意到 $V$ 的每一列是 $\Sigma$ 的特征空间的基。在某些 $\lambda_1 \ge \cdots \ge \lambda_p$ 值冲突的情况下，我们选择特征向量使其正交。因为 $\Sigma$ 是非负定的，具有不同特征值的特征向量是正交的。如果所有特征值都不同，即 $\lambda_1 > \cdots > \lambda_p$，那么 $v_1, \dots, v_p$ 是正交的。

实际上，我们只使用前 $m$ 个 ($1 \le m \le p$) 而不是全部的 $v_1, \dots, v_p$。如果我们将 $X$ 的每一行投影到 $V_m := [v_1, \dots, v_m] \in \mathbb{R}^{p \times m}$，我们得到 $Z := X V_m \in \mathbb{R}^{N \times m}$。我们将 $p$ 维信息投影到 $m$ 个主成分 $v_1, \dots, v_m$ 的空间中，以用 $m$ 维的 $Z$ 近似 $p$ 维空间 $X$。PCA 就是这种压缩的线性映射。

尽管有几种方法可以对 PCA 进行稀疏估计，但我们首先考虑限制 PCA 中零元素的数量。

当我们找到在 $\|v\|_2 = 1$ 约束下最大化 $\|Xv\|_2$ 的 $v \in \mathbb{R}^p$ 时，如果我们限制 $v$ 中非零元素的数量 $\|v\|_0$，那么在 $\|v\|_0 \le t$，$\|v\|_2 = 1$ 约束下最大化

$v^T X^T X v - \lambda \|v\|_0$

的公式（对于某个整数 $t$）不是凸的。另一方面，当我们希望添加约束 $\|v\|_1 \le t$ ($t > 0$) 时，在 $\|v\|_2 = 1$ 约束下最大化

$v^T X^T X v - \lambda \|v\|_1$ (7.3)

的公式不是凸的。

最大化由 $u$，从 $Xv - \mu u = 0$，$\|u\| = 1$，我们有 $u = \frac{Xv}{\|Xv\|_2}$。如果将其代入 (7.5)，我们得到
$$-\|Xv\|_2 + \lambda\|v\|_1 + \frac{\delta}{2}(v^T v - 1).$$

尽管 (7.5) 在分别对 $u$、$v$ 求两次导时取正值，但它关于 $(u, v)$ 并非凸函数。

**例 60** 当 $N = p = 1$，$X > \sqrt{\mu\delta}$ 时，它不是凸函数。事实上，因为 $L$ 是 $u$、$v$ 的二元函数，我们有
$$\nabla^2 L = \begin{bmatrix} \frac{\partial^2 L}{\partial u^2} & \frac{\partial^2 L}{\partial u \partial v} \\ \frac{\partial^2 L}{\partial u \partial v} & \frac{\partial^2 L}{\partial v^2} \end{bmatrix} = \begin{bmatrix} \mu & -X \\ -X & \delta \end{bmatrix}.$$
如果行列式 $\mu\delta - X^2$ 为负，则 $\nabla^2 L$ 包含一个负特征值。

因此，如果 $\alpha \mapsto f(\alpha, \beta)$ 和 $\beta \mapsto f(\alpha, \beta)$ 分别关于 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^n$ 是凸的，那么我们称 $f : \mathbb{R}^m \times \mathbb{R}^n \to \mathbb{R}$ 是双凸的。一般来说，凸性并不意味着双凸性。

我们变换 (7.4) 的原因是我们可以有效地获得 (7.3) 的解：选择一个任意的 $v \in \mathbb{R}^p$ 使得 $\|v\|_2 = 1$。重复更新 $u \in \mathbb{R}^N$，$v \in \mathbb{R}^p$：
1. $u \leftarrow \frac{Xv}{\|Xv\|_2}$
2. $v \leftarrow \frac{\mathcal{S}_\lambda(X^T u)}{\|\mathcal{S}_\lambda(X^T u)\|_2}$
直到 $u$、$v$ 的值收敛，其中 $\mathcal{S}_\lambda(z)$ 是第 1 章引入的函数 $\mathcal{S}_\lambda(\cdot)$，它对 $z = [z_1, \cdots, z_p] \in \mathbb{R}^p$ 的每个元素进行操作，其中 $v = \frac{\mathcal{S}_\lambda(X^T u)}{\|\mathcal{S}_\lambda(X^T u)\|_2}$ 和 $u = \frac{Xv}{\|Xv\|_2}$ 是由 $\frac{\partial L}{\partial u} = \frac{\partial L}{\partial v} = 0$ 得到的。

事实上，如果我们取 $\|v\|_1$ 的次导数，对于 $j = 1, \dots, p$，当 $v_j > 0$、$v_j < 0$、$v_j = 0$ 时，我们分别得到 $1$、$-1$、$[-1, 1]$，这意味着
$$\begin{cases} (X^T u \text{ 的第 } j \text{ 列}) - \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) > \lambda, \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) < -\lambda, \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda[-1, 1] \ni 0, & -\lambda \le (X^T u \text{ 的第 } j \text{ 列}) \le \lambda \end{cases}.$$
即 $\delta v = -\mathcal{S}_\lambda(X^T u)$。

一般来说，当 $\Psi : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}$ 满足
$$\begin{cases} f(\beta) \le \Psi(\beta, \theta), & \theta \in \mathbb{R}^p \\ f(\beta) = \Psi(\beta, \beta) \end{cases} \tag{7.6}$$
对于 $f : \mathbb{R}^p \to \mathbb{R}$，我们称 $\Psi$ 在点 $\beta \in \mathbb{R}^p$ 处优控 $f$。
当 $\Psi$ 优控 $f$ 时，如果我们任意选择 $\beta^0 \in \mathbb{R}^p$ 并通过递推公式生成 $\beta^1, \beta^2, \ldots$

$$\beta^{t+1} = \arg \min_{\beta \in \mathbb{R}^p} \Psi(\beta, \beta^t) \,,$$

我们有

$$f(\beta^t) = \Psi(\beta^t, \beta^t) \geq \Psi(\beta^{t+1}, \beta^t) \geq f(\beta^{t+1}) \,.$$

在 SCoTLASS 中，对于

$$f(v) := -\|Xv\|_2 + \lambda\|v\|_1$$
$$\Psi(v, v') := -\frac{(Xv)^T(Xv')}{\|Xv'\|_2} + \lambda\|v\|_1 \,,$$

$\Psi$ 在 $v$ 处优控 $f$。事实上，我们通过 Schwartz 不等式验证 (7.6)。
任意给出 $v^0$ 后，如果通过以下方式生成 $v^0, v^1, \ldots$

$$v^{t+1} := \arg \max_{\|v\|_2=1} \Psi(v, v^t) \,,$$

那么每个值都表示当时的 $\frac{S_\lambda(X^Tu)}{\|S_\lambda(X^Tu)\|_2}$，并且它是单调递减的。

例如，我们可以如下构建 SCoTLASS 函数。

```r
soft.th = function(lambda, z) return(sign(z) * pmax(abs(z) - lambda, 0))
#### even if z is a vector, soft.th() works
SCoTLASS = function(lambda, X) {
  n = nrow(X); p = ncol(X); v = rnorm(p); v = v / norm(v, "2")
  for (k in 1:200) {
    u = X %*% v; u = u / norm(u, "2"); v = t(X) %*% u
    v = soft.th(lambda, v); size = norm(v, "2")
    if (size > 0) v = v / size else break
  }
  if (norm(v, "2") == 0) print("all the elements of v are zero"); return(v)
}
```

**例 61** 由于非凸性，即使 $\lambda$ 增加，$\|Xv\|_2$ 也可能不是单调递减的，尽管 $v$ 中零的个数随 $\lambda$ 增加而减少。我们在图 7.1 中展示了下面代码的执行结果。

### 7.1 主成分分析 (1): SCoTLASS

205

![](img/e27da7dcc93efb526ee3284205ed4153_212_0.png)

```r
#### Data Generation
n = 100; p = 50; X = matrix(rnorm(n * p), nrow = n); lambda.seq = 0:10 / 10

m = 5; SS = array(dim = c(m, 11)); TT = array(dim = c(m, 11))
for (j in 1:m) {
  S = NULL; T = NULL
  for (lambda in lambda.seq) {
    v = SCoTLASS(lambda, X); S = c(S, sum(sign(v ^ 2))); T = c(T, norm(X %*% v, "2"))
  }
  SS[j, ] = S; TT[j, ] = T
}
## Display
par(mfrow = c(1, 2))
SS.min = min(SS); SS.max = max(SS)
plot(lambda.seq, xlim = c(0, 1), ylim = c(SS.min, SS.max),
     xlab = "lambda", ylab = "# of nonzero vectors")
for (j in 1:m) lines(lambda.seq, SS[j, ], col = j + 1)
legend("bottomleft", paste0(1:5, "-th"), lwd = 1, col = 2:(m + 1))
TT.min = min(TT); TT.max = max(TT)
plot(lambda.seq, xlim = c(0, 1), ylim = c(TT.min, TT.max), xlab = "lambda", ylab = "Variance Sum")
for (j in 1:m) lines(lambda.seq, TT[j, ], col = j + 1)
legend("bottomleft", paste0(1:5, "-th"), lwd = 1, col = 2:(m + 1))
par(mfrow = c(1, 1))
```

为了处理不仅是第一个主成分，而且是多个成分的情况，在 SCoTLASS 中进行了以下表述。我们表述为最大化

$u_k^T X v_k$

在约束条件

$\|v_k\|_2 \leq 1$，$\|v_k\|_1 \leq c$，$\|u_k\|_2 \leq 1$，$u_k^T u_j = 0$，$(j = 1, \dots, k-1)$

下，对于 $k = 1, \dots, m$，给定 $c > 0$。事实上，如果我们在上游特征向量设置中包含稀疏性，则无法保证它与下游特征向量正交。当 $v_k$ 固定时，$u_k$ 由下式给出

$$u_k := \frac{P_{k-1}^\perp X v_k}{\|P_{k-1}^\perp X v_k\|_2} \qquad (7.7)$$

其中 $P_{k-1}^\perp := I - \sum_{i=1}^{k-1} u_i u_i^T$。事实上，给定 $u_1, \dots, u_{k-1}$，我们有

$$u_j^T P_{k-1}^\perp X v_k = u_j^T (I - \sum_{i=1}^{k-1} u_i u_i^T) X v_k = 0 \quad (j = 1, \dots, k-1).$$

最大化 $L = u_k^T X v_k - \mu (u_k^T u_k - 1)$ 的 $u_k$ 是 (公式 7-6)。与 $m=1$ 的情况相比，从 (7.7) 看，区别仅在于乘以 $P_{k-1}^\perp$，其中对于 $k=1$，$P_{k-1}^\perp$ 是单位矩阵。

### 7.2 主成分分析 (2): SPCA

如果 $m = p$，则 $V$ 是非奇异的，这意味着 $X$ 可以通过 $ZV^{-1} = ZV^T = X$ 从 $Z = XV$ 恢复。然而，一般来说，由于我们有 $XV_m V_m^T \neq X$，$XV_m V_m^T$ 和 $X$ 并不重合。因为每个样本 $x_i \in \mathbb{R}^p$（$X$ 中的第 $i$ 个行向量）被转换为 $x_i V_m$，当我们恢复时得到 $x_i V_m V_m^T$，差异是 $x_i (I - V_m V_m^T) \in \mathbb{R}^p$。我们定义重构误差为

$$\sum_{i=1}^N \|x_i (I - V_m V_m^T)\|^2 = \sum_{i=1}^N x_i (I - V_m V_m^T)^2 x_i^T = \sum_{i=1}^N x_i (I - V_m V_m^T) x_i^T. \quad (7.8)$$

那么，给定 $X$，(7.8) 在以下情况时最小化

$$\sum_{i=1}^N x_i V_m V_m^T x_i^T = \text{trace}(XV_m V_m^T X^T) = \text{trace}(V_m^T X^T X V_m)$$
$$= \sum_{j=1}^m v_j^T X^T X v_j = \sum_{j=1}^m \|X v_j\|^2 \qquad (7.9)$$

被最大化。因此，PCA 可以被视为寻找最小化重构误差的 $v_1, \dots, v_m$。事实上，在 $\|v_1\|^2 = \dots = \|v_m\|^2 = 1$ 的约束下最大化 (7.9) 等价于最大化

$$\sum_{j=1}^{m} \|Xv_j\|^2 - \sum_{j=1}^{m} \lambda_j (\|v_j\|^2 - 1).$$

如果我们对 $v_j$ 求导，我们得到 (7.2)。
SPCA（稀疏主成分分析）[32] 是与上一节介绍的 SCoTLASS 不同的另一种 PCA 表述。注意，最小化问题

$$\min_{u,v \in \mathbb{R}^p, \|u\|_2=1} \left\{ \frac{1}{N} \sum_{i=1}^{N} \|x_i - x_i v u^T\|_2^2 + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2^2 \right\} \quad (7.10)$$

关于 $u, v$ 是双凸的，其中 $x_i$ 是 $X$ 的第 $i$ 个行向量。事实上，如果我们考虑约束 $\|u\|_2 = 1$，我们可以将 (7.10) 表述为

$$L := \frac{1}{N} \sum_{i=1}^{N} x_i x_i^T - \frac{2}{N} \sum_{i=1}^{N} x_i v u^T x_i^T + \frac{1}{N} \sum_{i=1}^{N} x_i v v^T x_i^T + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2^2 + \mu (u^T u - 1).$$

我们观察到，如果我们分别对 $u_j$ 和 $v_k$ 求两次导，那么在排除 $\|v\|_1$ 项时，结果是非负的。
当 $v$ 固定时，我们对 $u$ 进行优化，解为

$$u = \frac{X^T z}{\|X^T z\|_2}$$

其中 $z = (z_i)$（$i = 1, \dots, N$），$z_1 = x_1 v, \dots, z_N = x_N v$。事实上，如果我们对 $L$ 关于 $u_j$ 求导，对于 $j = 1, \dots, p$ 的导数值向量满足

$$-\frac{2}{N} \sum_{i=1}^{N} x_i v x_i^T + 2\mu u = 0.$$

当 $u$ 固定时，我们对 $v$ 进行优化，可以应用弹性网的扩展算法。然而，该问题不是凸的（只是双凸的），我们需要执行多次，改变初始值以获得接近最优的解。
如果我们固定 $u$，对 (7.10) 关于 $v_k$ 取次导数，那么当缺少约束 $\|v\|^2 = 1$ 时，我们有

$$\begin{cases} -\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} u_j x_{i,k} (r_{i,j,k} - u_j x_{i,k} v_k) + \lambda_1, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j < -\lambda_1 \\ -\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} u_j x_{i,k} (r_{i,j,k} - u_j x_{i,k} v_k) - \lambda_1, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j > \lambda_1 \\ 0, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j < \lambda_1 \end{cases}$$

其中 $r_{i,j,k} = x_{i,j} - u_j \sum_{h \neq k} x_{i,h} v_h$。因此，$v_k$ 是满足 $\|v\|_2 = 1$ 的归一化约束，即

$$v_k = \frac{\mathcal{S}_{\lambda}\left(\frac{1}{N} \sum_{i=1}^{N} x_{i,k} \sum_{j=1}^{k-1} r_{i,j,k} u_j\right)}{\sqrt{\sum_{h=1}^{p} \mathcal{S}_{\lambda}\left(\frac{1}{N} \sum_{i=1}^{N} x_{i,h} \sum_{j=1}^{k-1} r_{i,j,h} u_j\right)^2}} \quad (k=1, \ldots, p).$$

**示例 62** 我们在 R 语言中构建 SPCA 过程。我们多次改变初始值并分别执行。由于非凸性，我们观察到当增加 $\lambda$ 值时，非零变量的集合并非单调增长。通过重复该过程，我们观察到向量 $v$ 的每个元素如何随迭代次数变化（图 7.2）。

```r
#### Data Generation
n = 100; p = 5; x = matrix(rnorm(n * p), ncol = p)
#### Computation of u, v
lambda = 0.001; m = 100
g = array(dim = c(m, p))
for (j in 1:p) x[, j] = x[, j] - mean(x[, j])
for (j in 1:p) x[, j] = x[, j] / sqrt(sum(x[, j] ^ 2))
r = rep(0, n)
v = rnorm(p)
for (h in 1:m) {
  z = x %*% v
  u = as.vector(t(x) %*% z)
  if (sum(u ^ 2) > 0.00001) u = u / sqrt(sum(u ^ 2))
  for (k in 1:p) {
    for (i in 1:n) r[i] = sum(u * x[i, ]) - sum(u ^ 2) * sum(x[i, -k]
      * v[-k])
    S = sum(x[, k] * r) / n
    v[k] = soft.th(lambda, S)
  }
  if (sum(v ^ 2) > 0.00001) v = v / sqrt(sum(v ^ 2))
  g[h, ] = v
}
#### Graph Display
g.max = max(g); g.min = min(g)
plot(1:m, ylim = c(g.min, g.max), type = "n",
    xlab = "# Repetition", ylab = "Each element of v", main = "lambda
    = 0.001")
for (j in 1:p) lines(1:m, g[, j], col = j + 1)
```

当我们不仅考虑第一个元素，而且考虑直到第 $m$ 个元素的稀疏 PCA 时，我们最小化

$$L := \frac{1}{N} \sum_{i=1}^{N} \|x_i - x_i V_m U_m^T\|_2^2 + \lambda_1 \sum_{j=1}^{m} \|v_j\|_1 + \lambda_2 \sum_{j=1}^{m} \|v_j\|_2 + \mu \sum_{j=1}^{m} (u_j^T u_j - 1)$$

与 SCoTLASS 相比，未包含正交性条件 $u_j^T u_k = 0$ ($j = 1, \dots, k - 1$)。此外，该公式在最小化重构误差 (7.8) 时考虑了稀疏性。

然而，SCoTLASS 和 SPCA 的公式并非凸，而仅仅是双凸的。SCoTLASS 声称目标函数随迭代次数减少，而 SPCA 声称其优点，并且弹性网算法可用于任一更新公式。

### 7.3 $K$-均值聚类

我们考虑从数据 $x_1, \dots, x_N \in \mathbb{R}^p$ 和正整数 $K$ 中找到 $\{1, \dots, N\}$ 的不相交子集 $C_1, \dots, C_K$ 以最小化

$$\sum_{k=1}^{K} \sum_{i \in C_k} \|x_i - \bar{x}_k\|_2^2$$

的问题，即 $K$-均值聚类，其中 $\bar{x}_k$ 是 $C_k$ 中数据的算术平均值。Witten-Tibshirani (2010) 在约束 $\|w\|_2 \le 1, \|w\|_1 \le s, w \ge 0$（所有元素非负）下，对于 $s > 0$，将最大化 $p$ 个元素的加权和 $\sum_{j=1}^{p} w_j a_j$ 公式化为

$$a_j(C_1, \dots, C_K) := \frac{1}{N} \sum_{i=1}^N \sum_{i'=1}^N (x_{i,j} - x_{i',j})^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2$$

该问题通过为 $j = 1, \dots, p$ 加权来移除不必要的变量，并使聚类的解释更容易。为了解决这个问题，他们提出了重复以下更新 [31]。

1.  固定 $w_1, \dots, w_p$，找到使 $\sum_{j=1}^p w_j a_j(C_1, \dots, C_K)$ 最大化的 $C_1, \dots, C_K$
2.  固定 $C_1, \dots, C_K$，找到使 $\sum_{j=1}^p w_j a_j(C_1, \dots, C_K)$ 最大化的 $w_1, \dots, w_p$

(7.11) 中的第一项是常数，第二项可以写为

$$\frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2 = 2 \sum_{i \in C_k} (x_i - \bar{x}_k)^2$$

；因此，当权重 $w_1, \dots, w_p$ 固定时，为了获得最优的 $C_1, \dots, C_N$，我们可以执行以下过程。

```r
k.means = function(X, K, weights = w) {
  n = nrow(X); p = ncol(X)
  y = sample(1:K, n, replace = TRUE); center = array(dim = c(K, p))
  for (h in 1:10) {
    for (k in 1:K) {
      if (sum(y[] == k) == 0) center[k, ] = Inf else
        for (j in 1:p) center[k, j] = mean(X[y[] == k, j])
    }
    for (i in 1:n) {
      S.min = Inf
      for (k in 1:K) {
        if (center[k, 1] == Inf) break
        S = sum((X[i, ] - center[k, ]) ^ 2 * w)
        if (S < S.min) {S.min = S; y[i] = k}
      }
    }
  }
  return(y)
}
```

**示例 63** 人工生成数据（$N = 1000$, $p = 2$），并针对权重 $1 : 1$ 和 $1 : 100$ 执行函数 k.means（图 7.3）。

```r
#### Data Generation
K = 10; p = 2; n = 1000; X = matrix(rnorm(p * n), nrow = n, ncol = p)
w = c(1, 1); y = k.means(X, K, w)
#### Display Output
plot(-3:3, -3:3, xlab = "x", ylab = "y", type = "n")
points(X[, 1], X[, 2], col = y + 1)
```

> 1 参见 Springer (2020) 出版的《Statistical Learning with Math and R》第 10 章。

图 7.3 我们针对权重 1 : 1（左）和 1 : 100（右）执行函数 k.means。对于右侧第二个元素权重较大的情况，由于惩罚更大，生成的聚类在水平方向上更长。

比较它们，如果我们使第二个元素变大，那么我们倾向于获得水平聚类。

给定 $C_1, \dots, C_K$，为了获得使 (7.11) 最大化的 $w_1, \dots, w_p$ 和具有非负元素的 $a \in \mathbb{R}^p$，只需在 $\|w\|_2 = 1$、$\|w\|_1 \le s$、$w \ge 0$ 的约束下，找到使内积 $\sum_{h=1}^p w_h a_h$ 最大化的 $w$ 值。

**命题 23** 设 $s > 0$ 且 $a \in \mathbb{R}^p$ 具有非负元素。那么，满足 $\|w\|_2 = 1$、$\|w\|_1 \le s$ 且使 $w^T a$ 最大化的 $w$ 可以写为

$$w = \frac{S_{\lambda}(a)}{\|S_{\lambda}(a)\|_2}$$

对于某个 $\lambda \ge 0$。

证明见附录。

更准确地说，我们可以构建以下过程 [31]。在函数 w.a 中，我们通过二分搜索获得这样的 $\lambda$。开始时，我们设置 $\lambda = \max_i a_i / 2$ 和 $\delta = \lambda / 2$。每次我们将 $\delta$ 除以 2，如果 $\|w\|_1 > s$，则将 $\delta$ 加到 $\lambda$ 上以使 $\|w\|$ 变小；如果 $\|w\|_1 < s$，则从 $\lambda$ 中减去 $\delta$ 以使 $\|w\|$ 变大。

```r
sparse.k.means = function(X, K, s) {
  p = ncol(X); w = rep(1, p)
  for (h in 1:10) {
    y = k.means(X, K, w)
    a = comp.a(X, y)
    w = w.a(a, s)
  }
  return(list(w = w, y = y))
}

w.a = function(a, s) {
  w = rep(1, p)
  a = a / sqrt(sum(a ^ 2))
  if (sum(a) < s) return(a)
  p = length(a)
  lambda = max(a) / 2
  delta = lambda / 2
  for (h in 1:10) {
    for (j in 1:p) w[j] = soft.th(lambda, a[j])
    ww = sqrt(sum(w ^ 2))
    if (ww == 0) w = 0 else w = w / ww
    if (sum(w) > s) lambda = lambda + delta else lambda = lambda - delta
    delta = delta / 2
  }
  return(w)
}

comp.a = function(X, y) {
  n = nrow(X); p = ncol(X); a = array(dim = p)
  for (j in 1:p) {
    a[j] = 0
    for (i in 1:n) for (h in 1:n) a[j] = a[j] + (X[i, j] - X[h, j]) ^ 2 / n
    for (k in 1:K) {
      S = 0
      index = which(y == k)
      if (length(index) == 0) break
      for (i in index) for (h in index) S = S + (X[i, j] - X[h, j]) ^ 2
      a[j] = a[j] - S / length(index)
    }
  }
  return(a)
}
```

**示例 64** 生成数据并执行函数 sparse.k.means，我们观察哪些变量在聚类中起关键作用。

```r
p = 10; n = 100; X = matrix(rnorm(p * n), nrow = n, ncol = p)
sparse.k.means(X, 5, 1.5)
```

```
$w
[1] 0.00659343 0.00000000 0.74827158 0.00000000
[5] 0.00000000 0.00000000 0.00000000 0.65736124
[9] 0.00000000 0.08900768
$y
[1] 2 2 3 2 2 5 2 5 2 3 1 3 2 4 3 2 1 5 5 4 1 1 2 2
[25] 2 3 3 4 2 4 2 2 3 1 1 4 2 3 2 5 2 2 1 1 4 1 4 2
[49] 3 1 5 4 5 3 5 4 4 1 3 3 2 3 3 3 3 5 2 1 3 4 3 3
[73] 5 4 4 3 5 2 2 5 3 4 3 3 4 1 2 1 3 3 5 5 1 2 4 4
[97] 5 4 2 2
```

由于 $K$-均值聚类不是凸问题，我们无法通过重复执行 `k.means`、`a.comp` 和 `w.a` 函数来获得最优解。然而，我们可以找到用于聚类的相关变量。

### 7.4 凸聚类

给定数据 $x_1, \dots, x_N \in \mathbb{R}^p$，我们寻找 $u_1, \dots, u_N \in \mathbb{R}^p$ 以最小化

$$\frac{1}{2} \sum_{i=1}^N \|x_i - u_i\|^2 + \gamma \sum_{i<j} w_{i,j} \|u_i - u_j\|_2$$

其中 $\gamma > 0$，$w_{i,j}$ 是由 $x_i, x_j$ 确定的常数，例如 $\exp(-\|x_i - x_j\|_2^2)$。我们将这种聚类方法称为凸聚类。如果 $u_i = u_j$，我们认为索引为 $i, j$ 的样本属于同一个簇 [7]。

为了通过 ADMM 求解，对于 $U \in \mathbb{R}^{N \times p}$，$V \in \mathbb{R}^{N \times N \times p}$ 和 $\Lambda \in \mathbb{R}^{N \times N \times p}$，我们定义扩展拉格朗日函数为

$$L_\nu(U, V, \Lambda) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \gamma \sum_{(i,j) \in E} w_{i,j} \|v_{i,j}\| + \sum_{(i,j) \in E} \langle \lambda_{i,j}, v_{i,j} - u_i + u_j \rangle + \frac{\nu}{2} \sum_{(i,j) \in E} \|v_{i,j} - u_i + u_j\|_2^2, \quad (7.13)$$

其中 $u_i \in \mathbb{R}^p$ ($i \in V$)，$v_{i,j}, \lambda_{i,j} \in \mathbb{R}^p$ ($(i,j) \in E$)，当顶点 $i, j$ 相连且 $j < k$ 时，我们写作 $(j,k)$，$V := \{1, \dots, N\}$ 是顶点集，$E$ 是 $\{(i,j) \mid i, j \in V, i < j\}$ 的子集（$w_{j,i} = w_{i,j}$，$v_{j,i} = v_{i,j}$，$\lambda_{j,i} = \lambda_{i,j}$）。

**命题 24** 假设边集 $E$ 为 $\{(i,j) \mid i < j, i, j \in V\}$，即所有顶点都相连。如果我们固定 $V, \Lambda$ 并记

$$y_i := x_i + \sum_{j:(i,j) \in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j:(j,i) \in E} (\lambda_{j,i} + \nu v_{j,i}), \quad (7.14)$$

那么当

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu}. \quad (7.15)$$

时，(7.13) 取得最小值。

证明见附录。

当我们固定 $U, \Lambda$ 时，(7.13) 关于 $V$ 的最小化问题等价于关于 $v_{i,j} \in \mathbb{R}^p$ 最小化

$$\frac{1}{2} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - (u_i - u_j) \right\|_2^2 + \frac{\gamma}{\nu} w_{i,j} \|v_{i,j}\|$$

因此，如果我们记最小化

$$\sigma \Omega(v) + \frac{1}{2} \|u - v\|_2^2$$

的 $v \in \mathbb{R}^p$ 为 $\text{prox}_{\sigma \Omega}(u)$，那么当

$$v_{i,j} = \text{prox}_{\sigma \|\cdot\|}(u_i - u_j - \frac{1}{\nu} \lambda_{i,j}), \tag{7.16}$$

时，(7.13) 关于 $V$ 取得最小值，其中 $\sigma := \frac{\gamma w_{i,j}}{\nu}$。

最后，拉格朗日系数的更新如下：

$$\lambda_{i,j} = \lambda_{i,j} + \nu(v_{i,j} - u_i + u_j) \tag{7.17}$$

基于 (7.15)–(7.17)，我们构建了扩展拉格朗日函数 (7.13) 的 ADMM 过程，其中我们设置样本的权重，使得距离大于 `dd` 的权重为零。

```r
#### 计算权重
vw = function(x, mu = 1, dd = 0) {
  n = nrow(x)
  w = array(dim = c(n, n))
  for (i in 1:n) for (j in 1:n) w[i, j] = exp(-mu * sum((x[i, ] - x[j, ])^2))
  if (dd > 0) for (i in 1:n) {
    dis = NULL
    for (j in 1:n) dis = c(dis, sqrt(sum((x[i, ] - x[j, ])^2)))
    index = which(dis > dd)
    w[i, index] = 0
  }
  return(w)
}
#### L2 范数的近端算子（group Lasso）
prox = function(x, tau) {
  if (sum(x^2) == 0) return(x) else return(max(0, 1 - tau / sqrt(sum(x^2))) * x)
}
#### 更新 u
update.u = function(v, lambda) {
  u = array(dim = c(n, d))
  z = 0; for (i in 1:n) z = z + x[i, ]
  y = x
  for (i in 1:n) {
    if (i < n) for (j in (i + 1):n) y[i, ] = y[i, ] + lambda[i, j, ] + nu * v[i, j, ]
    if (1 < i) for (j in 1:(i - 1)) y[i, ] = y[i, ] - lambda[j, i, ] - nu * v[j, i, ]
    u[i, ] = (y[i, ] + nu * z) / (n * nu + 1)
  }
  return(u)
}
```

```r
#### 更新 v
update.v = function(u, lambda) {
  v = array(dim = c(n, n, d))
  for (i in 1:(n - 1)) for (j in (i + 1):n) {
    v[i, j, ] = prox(u[i, ] - u[j, ] - lambda[i, j, ] / nu, gamma * w[
      i, j] / nu)
  }
  return(v)
}
#### 更新 lambda
update.lambda = function(u, v, lambda) {
  for (i in 1:(n - 1)) for (j in (i + 1):n) {
    lambda[i, j, ] = lambda[i, j, ] + nu * (v[i, j, ] - u[i, ] + u[j,
      ])
  }
  return(lambda)
}
### 重复更新 u, v, lambda 共 max_iter 次
convex.cluster = function() {
  v = array(rnorm(n * n * d), dim = c(n, n, d))
  lambda = array(rnorm(n * n * d), dim = c(n, n, d))
  for (iter in 1:max_iter) {
    u = update.u(v, lambda); v = update.v(u, lambda); lambda = update.
    lambda(u, v, lambda)
  }
  return(list(u = u, v = v))
}
```

示例 65 生成数据，我们执行聚类。输出如图 7.4 所示。固定 $\nu = 1$，并将 $\gamma$ 和 `dd` 的值分别设置为 (1, 0.5) 和 (10, 0.5)。与 $K$-均值聚类相比，这种方法通过一对顶点来决定是否合并，而无需实现簇内样本的最小化分布和簇间样本的最大化分布。

![图 7.4 示例 65 的执行结果。我们分别对左右两种情况执行了凸聚类，其中 $\gamma$ 和 `dd` 分别为 (1, 0.5) 和 (10, 0.5)。与 $K$-均值聚类相比，凸聚类通常会将距离较远的样本构建成一个簇（左图）](img/e27da7dcc93efb526ee3284205ed4153_222_0.png)

```r
### 数据生成
n = 50; d = 2; x = matrix(rnorm(n * d), n, d)
### 凸聚类
w = ww(x, 1, dd = 0.5)
gamma=1 # gamma = 10
nu = 1; max_iter = 1000; v = convex.cluster()$v
### 邻接矩阵
a = array(0, dim = c(n, n))
for (i in 1:(n - 1)) for (j in (i + 1):n) {
  if (sqrt(sum(v[i, j, ] ^ 2)) < 1 / 10 ^ 4) {a[i, j] = 1; a[j, i] = 1}
}
### 显示图形
k = 0
y = rep(0, n)
for (i in 1:n) {
  if (y[i] == 0) {
    k = k + 1
    y[i] = k
    if (i < n) for (j in (i + 1):n) if (a[i, j] == 1) y[j] = k
  }
}
plot(0, xlim = c(-3, 3), ylim = c(-3, 3), type = "n", main = "gamma = 10")
points(x[, 1], x[, 2], col = y + 1)
```

即使给定簇的大小，聚类结果也不会唯一确定，但簇的大小会存在偏差。因此，我们使用参数 `dd` 来限制特定簇的大小。因此，这种方法保证了凸性和计算效率，但考虑到调参工作和聚类标准，它并不总是最佳方法。

此外，关于我们在第 7.3 节中考虑的稀疏 $K$-均值聚类，对于本节的凸聚类，(7.13) 中提出了惩罚多余变量的稀疏凸聚类。我们认为以下方法是稀疏凸聚类（B. Wang et al., 2018）[30]。其目的是移除聚类中不必要的变量，使其更易于解释，并节省计算量。

令 $x^{(j)}, u^{(j)} \in \mathbb{R}^N$ ($j = 1, \dots, p$) 为 $X, U \in \mathbb{R}^{N \times p}$ 的列向量。我们使用列向量重写 (7.13) 的第一项，并为不必要的变量添加惩罚项 $\sum_{j=1}^p r_j \|u^{(j)}\|_2$。对于 $U \in \mathbb{R}^{N \times p}$，$V \in \mathbb{R}^{N \times N \times p}$，$\Lambda \in \mathbb{R}^{N \times N \times p}$，我们定义 ADMM 的扩展拉格朗日函数为

$$L_{\nu}(U, V, \Lambda) := \frac{1}{2} \sum_{j=1}^p \|x^{(j)} - u^{(j)}\|_2^2 + \gamma_1 \sum_{(i,k) \in E} w_{i,k} \|v_{i,k}\| + \gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2 + \sum_{(i,k) \in E} \langle \lambda_{i,k}, v_{i,k} - u_i + u_k \rangle + \frac{\nu}{2} \sum_{(i,k) \in E} \|v_{i,k} - u_i + u_k\|_2^2,$$

(7.18)

其中 $r_j$ 是惩罚的权重，$u_1, \ldots, u_N$ 和 $u^{(1)}, \ldots, u^{(p)}$ 分别是 $U \in \mathbb{R}^{N \times p}$ 的行向量和列向量。

当固定 $V, \Lambda$ 时，关于 $U$ 的优化如下所述。

**命题 25** 给定 $V, \Lambda$，最小化 (7.18) 的 $u^{(j)}$ ($j = 1, \ldots, p$) 由最小化下式的 $u^{(j)}$ 给出

$$\frac{1}{2} \|G^{-1} y^{(j)} - G u^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2$$

其中 $y^{(1)}, \ldots, y^{(p)} \in \mathbb{R}^N$ 是 (7.14) 中 $y_1, \ldots, y_N \in \mathbb{R}^p$ 的列向量，且

$$G := \sqrt{1 + N \nu} I_N - \frac{\sqrt{1 + N \nu} - 1}{N} E_N$$

其中 $E_N \in \mathbb{R}^{N \times N}$ 的所有元素均为 1。

证明见附录。

注意 $G$ 的逆矩阵由下式给出

$$G^{-1} = \frac{1}{\sqrt{1 + N \nu}} \left\{ I_N + \frac{\sqrt{1 + N \nu} - 1}{N} E_N \right\}.$$

命题 25 建议通过 group Lasso 求解 $G, G^{-1} y^{(j)}, \gamma_2 r_j$。原始论文在 ADMM 的每个循环中对 $u^{(j)}$ 进行中心化处理。

当固定 $U, \Lambda$ 时关于 $V$ 的优化，以及当固定 $U, V$ 时关于 $\Lambda$ 的优化，与原始凸聚类相同。

稀疏凸聚类的处理配置如下。除了设置 $\gamma_2, r_1, \ldots, r_p$ 的值并定义 $G, G^{-1}$ 之外，只有函数 `s.update_u` 中的 `tt #` 行不同。特别是，应用了第 3 章中定义的 group Lasso 函数 `gr`。

```r
s.update_u = function(G, G.inv, v, lambda) {
  u = array(dim = c(n, d))
  y = x
  for (i in 1:n) {
    if (i < n) for (j in (i + 1):n) y[i, ] = y[i, ] + lambda[i, j, ] + nu * v[i, j, ]
    if (i < 1) for (j in 1:(i - 1)) y[i, ] = y[i, ] - lambda[j, i, ] - nu * v[j, i, ]
  }
  for (j in 1:d) u[, j] = gr(G, G.inv %*% y[, j], gamma.2 * r[j])
  for (j in 1:d) u[, j] = u[, j] - mean(u[, j])
  return(u)
}
s.convex.cluster = function() {
  ## 设置 gamma.2, r[1], ..., r[p]
  G = sqrt(1 + n * nu) * diag(n) - (sqrt(1 + n * nu) - 1) / n * matrix(1, n, n)
}
```

## 附录：命题证明

**命题 23** 设 $s > 0$ 且 $a \in \mathbb{R}^p$ 的元素非负。那么，对于满足 $\|w\|_2 = 1$ 且 $\|w\|_1 \le s$ 的 $w$，使 $w^T a$ 最大化的 $w$ 可以写成

$$w = \frac{S_\lambda(a)}{\|S_\lambda(a)\|_2}$$

其中 $\lambda \ge 0$。

**证明：** 要使 $w_1, \dots, w_p$ 最小化拉格朗日函数

$$L := \sum_{j=1}^{p} -w_j a_j + \frac{\lambda_1}{2} (w^T w - 1) + \lambda_2 \left( \sum_{j=1}^{p} w_j - s \right) - \sum_{j=1}^{p} \mu_j w_j$$

等价于存在 $\lambda_1, \lambda_2, \mu_1, \dots, \mu_p \ge 0$（KKT 条件）使得

$$-a_j + \lambda_1 w_j + \lambda_2 - \mu_j = 0 \quad (7.19)$$
$$\mu_j w_j = 0 \quad (7.20)$$
$$w_j \ge 0 \quad (7.21)$$

对于 $j = 1, \dots, p$，以及

$$w^T w \le 1 \quad (7.22)$$
$$\sum_{j=1}^{p} w_j \le s \quad (7.23)$$
$$\lambda_1 (w^T w - 1) = 0 \quad (7.24)$$
$$\lambda_2 \left( \sum_{j=1}^{p} w_j - s \right) = 0. \quad (7.25)$$

因此，只需证明存在满足这些条件的 $\lambda_1, \lambda_2, \mu_1, \dots, \mu_p$。首先，由于 $w_j \ge 0$，由 (7.19) 可得 $\lambda_1 w_j = a_j + \mu_j - \lambda_2 \ge 0$。当 $a_j - \lambda_2 \ge 0$ 时，若 $\mu_j > 0$，则 $\lambda_1 w_j > 0$，$\mu_j w_j > 0$，这与 (7.20) 矛盾；因此，我们有 $\mu_j = 0$。当 $a_j - \lambda_2 < 0$ 时，由 (7.20) 可得 $\mu_j = \lambda_2 - a_j$ 且 $w_j = 0$。因此，我们有 $\lambda_1 w = S_{\lambda_2}(a)$。由于 $w^T w = 1$，我们可以选择 $\lambda_1 \neq 0$，命题得证。

**命题 24** 假设边集 $E$ 为 $\{(i, j) \mid i < j, i, j \in V\}$，即所有顶点都相连。如果固定 $V$，$\Lambda$ 并记

$$y_i := x_i + \sum_{j:(i,j)\in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j:(j,i)\in E} (\lambda_{j,i} + \nu v_{j,i}) \quad (7.14)$$

那么当

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu} . \quad (7.26)$$

时，(7.13) 被最小化。

**证明：** 当 $V$，$\Lambda$ 固定时，关于 $U$ 的优化是最小化

$$f(U) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \frac{\nu}{2} \sum_{(i,j) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_i + u_j \right\|_2^2 .$$

注意 $f(U)$ 中依赖于 $u_i$ 的项可以写成

$$\frac{\nu}{2} \left\{ \sum_{j \in V:(i,j) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_i + u_j \right\|_2^2 + \sum_{j \in V:(j,i) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_j + u_i \right\|_2^2 \right\} .$$

如果我们将 $f(U)$ 对 $u_i$ 求导，得到

$$-(x_i - u_i) - \sum_{j \in V:(i,j) \in E} (\lambda_{i,j} + \nu v_{i,j} - \nu(u_i - u_j)) + \sum_{j \in V:(j,i) \in E} (\lambda_{i,j} + \nu v_{i,j} - \nu(u_j - u_i)) = 0 ,$$

即

$$u_i - \nu \sum_{j \neq i} (u_j - u_i) = x_i + \sum_{j:(i,j) \in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j:(j,i) \in E} (\lambda_{i,j} + \nu v_{i,j}) .$$

因此，我们有

$$(N\nu + 1)u_i - \nu \sum_{j \in V} u_j = y_i . \quad (7.27)$$

如果我们将 (7.27) 两边对 $i \in V$ 求和，

$$\sum_{i \in V} u_i = \sum_{i \in V} y_i \quad (7.28)$$

那么由 (7.27)(7.28) 以及 $\sum_{j \in V} y_j = \sum_{j \in V} x_j$，

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu}$$

是最优解。$\square$

**命题 25** 给定 $V$，$\Lambda$，使 (7.18) 最小化的 $u^{(j)}$（$j = 1, \dots, p$）由使下式最小化的 $u^{(j)}$ 给出

$$\frac{1}{2} \|G^{-1} y^{(j)} - G u^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2$$

其中 $y^{(1)}, \dots, y^{(p)} \in \mathbb{R}^N$ 是 (7.14) 中 $y_1, \dots, y_N \in \mathbb{R}^p$ 的列向量，且

$$G := \sqrt{1 + N\nu} I_N - \frac{\sqrt{1 + N\nu} - 1}{N} E_N$$

其中 $E_N \in \mathbb{R}^{N \times N}$ 的所有元素均为 1。

**证明：** 如果我们将 (7.18) 中除第三项外的所有项对 $u_i$ 的第 $j$ 个元素（即 $a_j$ 的第 $i$ 个元素）求导，那么由 (7.27) 可得

$$(N\nu + 1)u_{i,j} - \nu \sum_{k \in V} u_{k,j} - y_{i,j} \, , \quad (7.29)$$

其中

$$y_{i,j} := x_{i,j} + \sum_{k:(i,k) \in E} (\lambda_{i,k,j} + \nu v_{i,k,j}) - \sum_{k:(k,i) \in E} (\lambda_{i,k,j} + \nu v_{i,k,j}) \, .$$

如果我们将 (7.29) 写成矩阵形式，得到

$$\{(N\nu + 1)I_N - \nu E_N\}[u^{(1)}, \dots, u^{(p)}] - y \, ,$$

其中 $y$ 是行向量为 $y_1, \dots, y_N \in \mathbb{R}^p$ 的矩阵，$I_N \in \mathbb{R}^{N \times N}$ 是单位矩阵，$E_N \in \mathbb{R}^{N \times N}$ 是所有元素均为 1 的矩阵。注意由 $E_N^2 = N E_N$ 可知 $M := (N\nu + 1)I_N - \nu E_N \in \mathbb{R}^{N \times N}$ 可以写成对称矩阵 $G$ 的平方。事实上，

$$N \left( \frac{\sqrt{1 + N\nu} - 1}{N} \right)^2 - 2 \frac{(\sqrt{1 + \nu N} - 1)}{N} \cdot \sqrt{1 + N\nu} = \frac{1}{N} - \frac{1 + \nu N}{N} = -\nu \, ,$$

且 (7.29) 可以写成

$$GG[u^{(1)}, \dots, u^{(p)}] - [y^{(1)}, \dots, y^{(p)}].$$

因此，如果我们考虑 $\gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2$ 的次导数，我们发现优化问题简化为对每个 $j = 1, \dots, p$，找到使下式最小化的 $u^{(j)}$ 的值

$$\frac{1}{2} \|G^{-1}y^{(j)} - Gu^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2$$

# 练习 88–100

在以下内容中，假设 $X \in \mathbb{R}^{N \times p}$ 是中心化的，即 $X = (x_{i,j})$，$\sum_{i=1}^N x_{i,j} = 0$（$j = 1, \dots, p$），且 $x_i$ 表示一个行向量。

88. $V_1 \in \mathbb{R}^p$，其长度为 1 且最大化 $\|Xv\|$，称为第一主成分向量。在与第一主成分向量到第 $i - 1$ 主成分向量正交且长度为 1 的向量中，最大化 $\|Xv_i\|$ 的 $V_i \in \mathbb{R}^p$ 称为第 $i$ 主成分向量。我们希望为 $i = 1, \dots, m$（$m \le p$）找到它。

    (a) 证明第一主成分向量是 $\Sigma := X^T X / N$ 的特征向量。

    (b) 证明当特征值不同时，特征向量是正交的。此外，证明特征向量可以正交化。如果特征值相同，我们应该怎么做？

    (c) 为了获得前 $m$ 个主成分向量，我们选择具有最大 $m$ 个特征值的向量并进行归一化。为什么我们可以忽略“与第一主成分向量到第 $i - 1$ 主成分向量正交”的条件？

89. 对于练习 88 中定义的主成分向量 $V_m := [v_1, \dots, v_m]$，证明 $(I - V_m V_m^T)^2 = I - V_m V_m^T$。此外，证明练习 88 中定义的 $V_m$ 与最小化重构误差 $\sum_{i=1}^N x_i (I - V_m V_m^T) x_i^T$ 的 $V_m \in \mathbb{R}^{N \times m}$ 一致。

90. 当我们为 $\|v\|_2 = 1$ 找到最大化 $\|Xv\|_2$ 的 $v \in \mathbb{R}^p$ 时，我们可以限制 $v$ 中非零元素的数量：在 $\|v\|_0 \le t$ 和 $\|v\|_2 = 1$ 下最大化 $v^T X^T X v - \lambda \|v\|_0$。然而，这种修改失去了问题的凸性；因此，我们可以考虑替代方案：在约束 $\|v\|_1 \le t$（$t > 0$）下进行相同的最大化

$$\max_{\|v\|_2=1} \{v^T X^T X v - \lambda \|v\|_1\}$$

(SCoTLASS)。然而，它仍然不是凸的。因此，我们考虑问题

$$\max_{\|u\|_2=\|v\|_2=1} \{u^T X v - \lambda\|v\|_1\} \quad (\text{cf. } 7.4) \quad (7.32)$$

其中 $u \in \mathbb{R}^N$。

(a) 证明在 (7.32) 中得到的 $v$ 能优化 (7.31)。

提示 如果我们对

$$L := -u^T X v + \lambda\|v\|_1 + \frac{\mu}{2}(u^T u - 1) + \frac{\delta}{2}(v^T v - 1) \quad (\text{cf. } 7.5) \quad (7.33)$$

关于 $u$ 求导，我们得到 $Xv - \mu u = 0$，即 $u = \frac{Xv}{\|Xv\|_2}$。将其代入 $u^T Xv$。

(b) 我们转换 (7.4) 的原因在于我们可以高效地获得 (7.3) 的解：选择任意 $v \in \mathbb{R}^p$ 使得 $\|v\|_2 = 1$。重复更新 $u \in \mathbb{R}^N$，$v \in \mathbb{R}^p$：

- i. $u \leftarrow \frac{Xv}{\|Xv\|_2}$
- ii. $v \leftarrow \frac{S_\lambda(X^T u)}{\|S_\lambda(X^T u)\|_2}$

直到 $u, v$ 的值收敛，其中 $S_\lambda(z)$ 是第 1 章引入的函数 $S_\lambda(\cdot)$，它作用于 $z = [z_1, \cdots, z_p] \in \mathbb{R}^p$ 的每个元素。由 $\frac{\partial L}{\partial u} = \frac{\partial L}{\partial v} = 0$，推导出 $v = \frac{S_\lambda(X^T u)}{\|S_\lambda(X^T u)\|_2}$ 和 $u = \frac{Xv}{\|Xv\|_2}$。

提示 如果我们取 $\|v\|_1$ 的次导数，对于 $v > 0, v < 0, v = 0$，它分别是 $1, -1, [-1, 1]$，这意味着

$$\begin{cases} (X^T u \text{ 的第 } j \text{ 列}) - \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) > \lambda \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) < -\lambda \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda[-1, 1] \ni 0, & -\lambda \le (X^T u \text{ 的第 } j \text{ 列}) \le \lambda \end{cases}$$

对于每个 $j = 1, \dots, p$，即 $\delta v = S_\lambda(X^T u)$。

91. 如果 $\beta \mapsto f(\alpha, \beta)$ 和 $\alpha \mapsto f(\alpha, \beta)$ 分别关于 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^n$ 是凸的，我们称二元函数 $f : \mathbb{R}^m \times \mathbb{R}^n \to \mathbb{R}$ 是双凸的。

(a) 证明二元函数 (7.33) 关于 $u, v$ 是双凸的。

提示 因为 $\|v\|_1$ 是凸的，用 $u_j$ 和 $v_k$ 对其求两次导数，并判断解是否非负。

(b) 一般来说，双凸性并不意味着凸性。当 $N = p = 1$，$X > \sqrt{\mu\delta}$ 时，证明它不是凸的。

提示 因为 $L$ 是 $u, v$ 的二元函数，我们有
$$\nabla^2 L = \begin{bmatrix} \frac{\partial^2 L}{\partial u^2} & \frac{\partial^2 L}{\partial u \partial v} \\ \frac{\partial^2 L}{\partial u \partial v} & \frac{\partial^2 L}{\partial v^2} \end{bmatrix} = \begin{bmatrix} \mu & -X \\ -X & \delta \end{bmatrix}.$$ 如果行列式 $\mu \delta - X^2$ 为负，则它包含一个负特征值。

92. 一般来说，如果 $\Psi : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}$，那么 $f : \mathbb{R}^p \to \mathbb{R}$ 满足
$$\begin{cases} f(\beta) \leq \Psi(\beta, \theta), & \theta \in \mathbb{R}^p \\ f(\beta) = \Psi(\beta, \beta) \end{cases} \quad (\text{cf. } (7.6))$$
我们称 $\Psi$ 在 $\beta \in \mathbb{R}^p$ 处控制（majorizes）$f$。

(a) 假设 $\Psi$ 控制 $f$。证明如果我们任意选择 $\beta^0 \in \mathbb{R}^p$ 并通过
$$\beta^{t+1} = \arg \min_{\beta \in \mathbb{R}^p} \Psi(\beta, \beta^t)$$
生成 $\beta^1, \beta^2, \ldots$，我们有以下不等式：
$$f(\beta^t) = \Psi(\beta^t, \beta^t) \geq \Psi(\beta^{t+1}, \beta^t) \geq f(\beta^{t+1}).$$

(b) 如果我们定义 $f(v) := -\|Xv\|_2 + \lambda \|v\|_1$，$\Psi(v, v') := -\frac{(Xv)^T(Xv')}{\|Xv'\|_2} + \lambda \|v\|_1$，那么利用施瓦茨不等式证明 $\Psi$ 在 $v$ 处控制 $f$。

(c) 假设我们任意选择 $v^0$ 并通过 $v^{t+1} := \arg \max_{\|v\|_2=1} \Psi(v, v^t)$ 生成 $v^0, v^1, \ldots$。将右侧值表示为 $X, v, \lambda$。同时证明它与 $\frac{\mathcal{S}_\lambda(X^T u)}{\|\mathcal{S}_\lambda(X^T u)\|_2}$ 一致。

93. 对于以下过程（SCoTLASS），填写空白，并对样本执行。

```r
soft.th = function(lambda, z) return(sign(z) * pmax(abs(z) - lambda, 0))
### 即使 z 是一个向量，soft.th 也有效
SCoTLASS = function(lambda, X) {
  n = nrow(X); p = ncol(X); v = rnorm(p); v = v / norm(v, "2")
  for (k in 1:200) {
    u = X %*% v; u = u / norm(u, "2"); v = ## 空白 ##
    v = soft.th(lambda, v); size = norm(v, "2")
    if (size > 0) v = v / size else break
  }
  if (norm(v, "2") == 0) print("v 的所有元素均为零");
  return(v)
}
### 样本
```

```r
n = 100; p = 50; X = matrix(rnorm(n * p), nrow = n); lambda.seq = 0:10 / 10
S = NULL; T = NULL
for (lambda in lambda.seq) {
    v = SCOTLASS(lambda, X)
    S = c(S, sum(sign(v ^ 2)))
    T = c(T, norm(X %*% v, "2"))
}
plot(lambda.seq, S, xlab = "lambda", ylab = "# 非零向量")
plot(lambda.seq, T, xlab = "lambda", ylab = "方差和")
```

94. 我们提出一个与 SCOTLASS 不同的稀疏 PCA 问题（SPCA，稀疏主成分分析）：

$$\min_{u, v \in \mathbb{R}^p, \|u\|_2=1} \left\{ \frac{1}{N} \sum_{i=1}^N \|x_i - x_i v u^T\|_2^2 + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2^2 \right\} \quad (\text{cf. } 7.8)$$

$$(7.34)$$

对于此方法，当我们固定 $u$ 并关于 $v$ 进行优化时，可以应用弹性网过程。证明以下各项。

(a) 函数 (7.34) 关于 $u, v$ 是双凸的。

*提示* 当我们考虑约束 $\|u\|_2 = 1$ 时，(7.34) 可以写成

$$L := \frac{1}{N} \sum_{i=1}^N x_i x_i^T - \frac{2}{N} \sum_{i=1}^N u^T x_i^T x_i v + \frac{1}{N} \sum_{i=1}^N v^T x_i^T x_i v + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2 + \mu(u^T u - 1).$$

证明当对此方程关于 $u_j$ 求两次导数时，它是非负的，并且当关于 $v_k$ 求两次导数（除了 $\|v\|_1$）时，它仍然是非负的。

(b) 当我们固定 $v$ 并关于 $u$ 进行优化时，最优解由下式给出

$$u = \frac{X^T z}{\|X^T z\|_2},$$

其中 $z_1 = v^T x_1, \dots, z_N = v^T x_N$。

*提示* 将 $L$ 关于 $u_j$ 求导，证明关于

$$j = 1, \dots, p \text{ 的导数向量满足 } -\frac{2}{N} \sum_{i=1}^N x_i^T x_i v + 2\mu u = 0.$$

95. 我们使用 R 语言构建 SPCA 过程。重复该过程以观察向量 $v$ 的每个元素如何随迭代次数变化。填写空白，执行该过程，并将输出显示为图形。

```r
### 数据生成
n = 100; p = 5; x = matrix(rnorm(n * p), ncol = p)
### 计算 u,v
lambda = 0.001; m = 100
g = array(dim = c(m, p))
for (j in 1:p) x[, j] = x[, j] - mean(x[, j])
for (j in 1:p) x[, j] = x[, j] / sqrt(sum(x[, j] ^ 2))
r = rep(0, n)
v = rnorm(p)
for (h in 1:m) {
    z = x %*% v
    u = as.vector(t(x) %*% z)
    if (sum(u ^ 2) > 0.00001) u = u / sqrt(sum(u ^ 2))
    for (k in 1:p) {
        for (i in 1:n) r[i] = sum(u * x[i, ]) - sum(u ^ 2) * sum(x[i, -k] * v[-k])
        S = sum(x[, k] * r) / n
        v[k] = ## 空白 (1) ##
    }
    if (sum(v ^ 2) > 0.00001) v = ## 空白 (2) ##
    g[h, ] = v
}
### 显示图形
g.max = max(g); g.min = min(g)
plot(1:m, ylim = c(g.min, g.max), type = "n",
     xlab = "# 重复次数", ylab = "v 的每个元素", main = "lambda = 0.001")
for (j in 1:p) lines(1:m, g[, j], col = j + 1)
```

96. 对多个分量（而非第一主成分）执行稀疏 PCA 并不容易，SCoTLASS 需要以下条件：在

$$\|v_k\|_2 \le 1, \|v_k\|_1 \le c, \|u_k\|_2 \le 1, u_k^T u_j = 0 (j = 1, \dots, k - 1).$$

下，关于 $u_k, v_k$ 最大化 $u_k^T X v_k$。

证明当固定 $v_k$ 时，$u_k$ 的值由下式给出

$$u_k := \frac{P_{k-1}^\perp X v_k}{\|P_{k-1}^\perp X v_k\|_2} \quad (\text{cf. } (7.7))$$

其中 $P_{k-1}^\perp := I - \sum_{i=1}^{k-1} u_i u_i^T$。

*提示* 当给定 $u_1, \dots, u_{k-1}$ 时，证明 $u_j P_{k-1}^\perp X v_k = u_j (I - \sum_{i=1}^{k-1} u_i u_i^T) X v_k = 0 (j = 1, \dots, k - 1)$，并且最大化 $L = u_k^T X v_k - \mu(u_k^T u_k - 1)$ 的 $u_k$ 是 $u_k = X v_k / (u_k^T X v_k)$。

97. $K$-均值聚类是一个寻找 $\{1, \dots, N\}$ 的不相交子集 $C_1, \dots, C_K$ 以最小化

$$\sum_{k=1}^K \sum_{i \in C_k} \|x_i - \bar{x}_k\|_2^2$$

从 $x_1, \dots, x_N \in \mathbb{R}^p$ 和正整数 $K$ 出发，其中 $\bar{x}_k$ 是索引属于 $C_k$ 的样本的算术平均值。Witten-Tibshirani (2010) 提出了最大化加权和的公式

$$\sum_{h=1}^p w_h \left\{ \frac{1}{N} \sum_{i=1}^N \sum_{j=1}^N d_{i,j,h}^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i,j \in C_k} d_{i,j,h}^2 \right\} \quad (7.35)$$

其中 $w_h \ge 0, h = 1, \dots, p$，且 $d_{i,j,h} := |x_{i,h} - x_{j,h}|$，约束条件为 $\|w\|_2 \le 1, \|w\|_1 \le s$，以及 $w \ge 0$（$s > 0$），这里 $N_k$ 是 $C_k$ 中的样本数量。

(a) 以下是一个通用的 $K$-均值聚类过程。填写空白处并执行它。

```
k.means = function(X, K, weights = w) {
  n = nrow(X); p = ncol(X)
  y = sample(1:K, n, replace = TRUE)
  center = array(dim = c(K, p))
  for (h in 1:10) {
    for (k in 1:K) {
      if (sum(y[] == k) == 0) center[k, ] = Inf else
        for (j in 1:p) center[k, j] = ## 空白 (1) ##
    }
    for (i in 1:n) {
      S.min = Inf
      for (k in 1:K) {
        if (center[k, 1] == Inf) break
        S = sum((X[i, ] - center[k, ]) ^ 2 * w)
        if (S < S.min) {S.min = S; ## 空白(2) ##}
      }
    }
  }
  return(y)
}
### 数据生成
K = 10; p = 2; n = 1000; X = matrix(rnorm(p * n), nrow = n,
  ncol = p)
w = c(1, 1); y = k.means(X, K, w)
### 显示输出
plot(-3:3, -3:3, xlab = "x", ylab = "y", type = "n")
points(X[, 1], X[, 2], col = y + 1)
```

(b) 为了在给定 $C_1, \dots, C_K$ 的情况下，获得使 $\sum_{j=1}^p w_j a_j$ 最大化的 $w_1, \dots, w_p$，其中

$$a_j(C_1, \dots, C_K) := \frac{1}{N} \sum_{i=1}^N \sum_{i'=1}^N (x_{i,j} - x_{i',j})^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2 \quad (\text{参见 } (7.11))$$

我们需要在 $\|w\|_2 = 1, \|w\|_1 \le s$ 且 $w \ge 0$ 的约束下，找到使 $\sum_{h=1}^p w_h a_h$ 最大化的 $w$ 值，其中 $a \in \mathbb{R}^p$ 的元素非负。我们定义 $\lambda > 0$，并考虑 $\|w\|_1 < s$ 和 $\|w\|_1 = s$ 两种情况，其中 $\|w\|_1 = s$ 时 $w$ 满足 $\|w\|_1 = s$。假设 $a \in \mathbb{R}^p$ 的元素非负。

基于以下事实

$$w = \frac{S_{\lambda}(a)}{\|S_{\lambda}(a)\|_2}$$

（参见 (7.12)）

在元素非负的 $w \in \mathbb{R}^p$ 中最大化 $w^T a$，我们构建了以下过程。填写空白处并执行它。

```
w.a = function(a, s) {
  a = a/sqrt(sum(a^2))
  if (sum(a) < s) return(a)
  p = length(a)
  lambda = max(a) / 2
  delta = lambda / 2
  for (h in 1:10) {
    for (j in 1:p) w[j] = soft.th(lambda, ## 空白(1) ##)
    ww = sqrt(sum(w ^ 2))
    if (ww == 0) w = 0 else w = w / ww
    if (sum(w) > s) lambda = lambda + delta else lambda = ## 空白(2) ##
    delta = delta / 2
  }
  return(w)
}
```

98. 以下是基于练习 97 的稀疏 $K$-均值过程，其中添加了以下函数。填写空白处并执行它。

```
sparse.k.means = function(X, K, s) {
  p = ncol(X); w = rep(1, p)
  for (h in 1:10) {
    y = k.means(## 空白 (1) ##)
    a = comp.a(## 空白 (2) ##)
    w = w.a(## 空白 (3) ##)
  }
  return(list(w = w, y = y))
}
comp.a = function(X, y) {
  n = nrow(X); p = ncol(X); a = array(dim = p)
  for (j in 1:p) {
    a[j] = 0
    for (i in 1:n) for (h in 1:n) a[j] = a[j] + (X[i, j] - X[h, j]) ^ 2 / n
    for (k in 1:K) {
      S = 0
      index = which(y == k)
      if (length(index) == 0) break
      for (i in index) for (h in index) S = S + (X[i, j] - X[h, j]) ^ 2
      a[j] = a[j] - S / length(index)
    }
  }
  return(a)
}
```

练习 88–100

229

```
### 执行以下两行
p = 10; n = 100; X = matrix(rnorm(p * n), nrow = n, ncol = p)
sparse.k.means(X, 5, 1.5)
```

99. 给定数据 $x_1, \dots, x_N \in \mathbb{R}^p$ 和参数 $\gamma > 0$，找到使下式最小化的 $u_1, \dots, u_N \in \mathbb{R}^p$

$$\frac{1}{2} \sum_{i=1}^N \|x_i - u_i\|^2 + \gamma \sum_{i<j} w_{i,j} \|u_i - u_j\|_2,$$

其中 $w_{i,j}$ 由 $x_i, x_j$ 确定，例如 $\exp(-\|x_i - x_j\|_2^2)$。如果 $u_i = u_j$，我们认为它们属于同一个簇。我们定义扩展拉格朗日函数

$$L_\nu(U, V, \Lambda) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \gamma \sum_{(i,j) \in E} w_{i,j} \|v_{i,j}\| + \sum_{(i,j) \in E} \langle \lambda_{i,j}, v_{i,j} - u_i + u_j \rangle + \frac{\nu}{2} \sum_{(i,j) \in E} \|v_{i,j} - u_i + u_j\|_2^2 \quad (\text{参见 } (7.13))$$

其中 $U \in \mathbb{R}^{N \times p}$，$V \in \mathbb{R}^{N \times N \times p}$，$\Lambda \in \mathbb{R}^{N \times N \times p}$，以通过 ADMM 获得聚类的解。填写空白处并执行它。解释在固定 $V$ 和 $\Lambda$ 时对 $U$ 的优化过程、固定 $\Lambda$ 和 $U$ 时对 $V$ 的优化过程，以及固定 $U$ 和 $V$ 时对 $\Lambda$ 的优化过程。

```
ww = function(x, mu = 1, dd = 0) {
  n = nrow(x)
  w = array(dim = c(n, n))
  for (i in 1:n) for (j in 1:n) w[i, j] = exp(-mu * sum((x[i, ] - x[j, ]) ^ 2))
  if (dd > 0) for (i in 1:n) {
    dis = NULL
    for (j in 1:n) dis = c(dis, sqrt(sum((x[i, ] - x[j, ]) ^ 2)))
    index = which(dis > dd)
    w[i, index] = 0
  }
  return(w)
}

prox = function(x, tau) {
  if (sum(x ^ 2) == 0) return(x) else return(max(0, 1 - tau / sqrt(sum(x ^ 2))) * x)
}

update.u = function(v, lambda) {
  u = array(dim = c(n, d))
  z = 0; for (i in 1:n) z = z + x[i, ]
  y = x
  for (i in 1:n) {
    if (i < n) for (j in (i + 1):n) y[i, ] = y[i, ] + lambda[i, j, ] + nu * v[i, j, ]
    if (1 < i) for (j in 1:(i - 1)) y[i, ] = y[i, ] - lambda[j, i, ] - nu * v[j, i, ]
    u[i, ] = (y[i, ] + nu * z) / (n * nu + 1)
  }
  return(u)
}

update.v = function(u, lambda) {
  v = array(dim = c(n, n, d))
  for (i in 1:(n - 1)) for (j in (i + 1):n) {
    v[i, j, ] = prox(u[i, ] - u[j, ] - lambda[i, j, ] / nu, gamma
      * w[i, j] / nu)
  }
  return(v)
}

update.lambda = function(u, v, lambda) {
  for (i in 1:(n - 1)) for (j in (i + 1):n) {
    lambda[i, j, ] = lambda[i, j, ] + nu * (v[i, j, ] - u[i, ] + u
      [j, ])
  }
  return(lambda)
}

### 重复更新 u, v, lambda 共 max_iter 次
convex.cluster = function() {
  v = array(rnorm(n * n * d), dim = c(n, n, d))
  lambda = array(rnorm(n * n * d), dim = c(n, n, d))
  for (iter in 1:max_iter) {
    u = ## 空白 (1) ##
    v = ## 空白 (2) ##
    lambda = ## 空白 (3) ##
  }
  return(list(u = u, v = v))
}

### 数据生成
n = 50; d = 2; x = matrix(rnorm(n * d), n, d)
### 凸聚类
w = ww(x, 1, dd = 1); gamma = 10; nu = 1; max_iter = 1000; v = convex.cluster()$v
### 邻接矩阵
a = array(0, dim = c(n, n))
for (i in 1:(n - 1)) for (j in (i + 1):n) {
  if (sqrt(sum(v[i, j, ] ^ 2)) < 1 / 10 ^ 4) {a[i, j] = 1; a[j, i]
    = 1}
}
### 显示
k = 0
y = rep(0, n)
for (i in 1:n) {
  if (y[i] == 0) {
    k = k + 1
    y[i] = k
    if (i < n) for (j in (i + 1):n) if (a[i, j] == 1) y[j] = k
  }
}
plot(0, xlim = c(-3, 3), ylim = c(-3, 3), type = "n", main = "gamma = 10")
points(x[, 1], x[, 2], col = y + 1)
```

100. 设 $x^{(j)}, u^{(j)} \in \mathbb{R}^N$（$j = 1, \dots, p$）是 $X, U \in \mathbb{R}^{N \times p}$ 的列向量。我们定义扩展拉格朗日函数为

$L_v(U, V, \Lambda) := \frac{1}{2} \sum_{j=1}^p \|x^{(j)} - u^{(j)}\|_2^2 + \gamma_1 \sum_{(i,k) \in E} w_{i,k} \|v_{i,k}\| + \gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2 + \sum_{(i,k) \in E} \langle \lambda_{i,k}, v_{i,k} - u_i + u_k \rangle + \frac{\nu}{2} \sum_{(i,k) \in E} \|v_{i,k} - u_i + u_k\|_2^2 \quad (\text{参见 } (7.18))$

用于关于 $U \in \mathbb{R}^{N \times p}$，$V \in \mathbb{R}^{N \times N \times p}$，$\Lambda \in \mathbb{R}^{N \times N \times p}$ 的凸优化（稀疏凸聚类），其中 $r_j$ 是第 $j$ 个变量惩罚的权重。以下是代码。与普通凸聚类不同，添加了参数 $\gamma_2, r_1, \dots, r_p$，并且函数 `s.update.u` 和 `s.convex.cluster` 已被修改。解释为什么凸聚类和稀疏凸聚类之间需要这些差异。

```
s.update.u = function(v, lambda) {
  u = array(dim = c(n, d))
  y = x
  for (i in 1:n) {
    if (i < n) for (j in (i + 1):n) y[i, ] = y[i, ] + lambda[i, j, ] + nu * v[i, j, ]
    if (1 < i) for (j in 1:(i - 1)) y[i, ] = y[i, ] - lambda[j, i, ] - nu * v[j, i, ]
  }
  for (j in 1:d) u[, j] = gr(G, G.inv %*% y[, j], gamma.2 * r[j])
  for (j in 1:d) u[, j] = u[, j] - mean(u[, j])
  return(u)
}
s.convex.cluster = function() {
  ## gamma.2, r[1], ..., r[p]
  G = sqrt(1 + n * nu) * diag(n) - (sqrt(1 + n * nu) - 1) / n %*% matrix(1, n, n)
  G.inv = (1 + n * nu) ^ (-0.5) %*% (diag(n) + (sqrt(1 + n * nu) - 1) / n * matrix(1, n, n))
  v = array(rnorm(n * n * d), dim = c(n, n, d))
  lambda = array(rnorm(n * n * d), dim = c(n, n, d))
  for (iter in 1:max_iter) {
    u = s.update.u(v, lambda); v = update.v(u, lambda)
    lambda = update.lambda(u, v, lambda)
  }
  return(list(u = u, v = v))
}
```

## 参考文献

1.  Alizadeh, A., Eisen, M., Davis, R.E., Ma, C., Lossos, I., Rosenwald, A., Boldrick, J., Sabet, H., Tran, T., Yu, X., Powell, J., Marti, G., Moore, T., Hudson, J., Lu, L., Lewis, D., Tibshirani, R., Sherlock, G., Chan, W., Greiner, T., Weisenburger, D., Armitage, K., Levy, R., Wilson, W., Greve, M., Byrd, J., Botstein, D., Brown, P., Staudt, L.: 通过基因表达谱分析鉴定弥漫性大B细胞淋巴瘤的分子和临床亚型。Nature 403, 503–511 (2000)
2.  Arnold, T., Tibshirani, R.: genlasso：广义lasso问题的路径算法。R软件包版本 1.5
3.  Beck, A., Teboulle, M.: 用于线性逆问题的快速迭代收缩阈值算法。SIAM J. Imaging Sci. 2, 183–202 (2009)
4.  Bertsekas, D.: 凸分析与优化。Athena Scientific, Nashua (2003)
5.  Boyd, S., Parikh, N., Chu, E., Peleato, B., Eckstein, J.: 通过交替方向乘子法实现分布式优化与统计学习。Found. Trends Mach. Learn. 3(1), 1–124 (2011)
6.  Boyd, S., Vandenberghe, L.: 凸优化。Cambridge University Press, Cambridge (2004)
7.  Chi, E.C., Lange, K.: 用于凸聚类的分裂方法。J. Comput. Graph. Stat. (在线访问) (2014)
8.  Danaher, P., Witten, D.: 用于跨多个类别进行逆协方差估计的联合图形lasso。J. R. Stat. Soc. Ser. B 76(2), 373–397 (2014)
9.  Efron, B., Hastie, T., Johnstone, I., Tibshirani, B.: 最小角回归。Ann. Stat. 32(2), 407–499 (2004)
10. Friedman, J., Hastie, T., Hoefling, H., Tibshirani, R.: 路径坐标优化。Ann. Appl. Stat. 1(2), 302–332 (2007)
11. Friedman, J., Hastie, T., Simon, N., Tibshirani, R.: glmnet：lasso和弹性网正则化的广义线性模型。R软件包版本 4.0 (2015)
12. Friedman, J., Hastie, T., Tibshirani, R.: 使用图形lasso进行稀疏逆协方差估计。Biostatistics 9, 432–441 (2008)
13. Jacob, L., Obozinski, G., Vert, J.-P.: 具有重叠的组lasso和图形lasso。见：第26届国际机器学习会议论文集，加拿大蒙特利尔 (2009)
14. Johnson, N.: 用于融合lasso和‘0-分割的动态规划算法。J. Comput. Graph. Stat. 22(2), 246–260 (2013)
15. Jolliffe, I.T., Trendafilov, N.T., Uddin, M.: 基于lasso的改进主成分技术。J. Comput. Graph. Stat. **12**, 531–547 (2003)
16. Suzuki, J.: 用数学和R进行统计学习。Springer, Berlin (2020)
17. Kawano, S., Matsui, H., Hirose, K.: 稀疏估计的统计建模。Kyoritsu-Shuppan, Tokyo (2018) (日文)
18. Lauritzen, S.L.: 图模型。Oxford University Press, Oxford (1996)
19. Mazumder, R., Hastie, T., Tibshirani, R.: 用于学习大型不完整矩阵的谱正则化算法。J. Mach. Learn. Res. **11**, 2287–2322 (2010)
20. Meinshausen, N., Bühlmann, P.: 使用lasso进行高维图和变量选择。Ann. Stat. **34**, 1436–1462 (2006)
21. Mota, J., Xavier, J., Aguiar, P., Püschel, M.: 交替方向乘子法应用于多面体约束函数的收敛性证明。Optimization and Control, Mathematics arXiv (2011)
22. Nesterov, Y.: 最小化复合目标函数的梯度方法。技术报告 76，鲁汶天主教大学运筹学与计量经济学中心 (CORE) (2007)
23. Ravikumar, P., Liu, H., Lafferty, J., Wasserman, L.: 稀疏加性模型。J. R. Stat. Soc. Ser. B **71**(5), 1009–1030 (2009)
24. Ravikumar, P., Wainwright, M.J., Raskutti, G., Yu, B.: 通过最小化1-惩罚对数行列式散度进行高维协方差估计。Electron. J. Stat. **5**, 935–980 (2011)
25. Simon, N., Friedman, J., Hastie, T., Tibshirani, R.: 通过坐标下降法实现Cox比例风险模型的正则化路径。J. Stat. Softw. **39**(5), 1–13 (2011)
26. Simon, N., Friedman, J., Hastie, T., Tibshirani, R.: 一种稀疏组lasso。J. Comput. Graph. Stat. **22**(2), 231–245 (2013)
27. Simon, N., Friedman, J., Hastie, T.: 用于组惩罚多响应和多项式回归的分块下降算法。Computation, Mathematics arXiv (2013)
28. Tibshirani, R.: 通过lasso进行回归收缩与选择。J. R. Stat. Soc. Ser. B **58**, 267–288 (1996)
29. Tibshirani, R., Taylor, J.: 广义lasso的解路径。Ann. Stat. **39**(3), 1335–1371 (2011)
30. Wang, B., Zhang, Y., Sun, W., Fang, Y.: 稀疏凸聚类。J. Comput. Graph. Stat. **27**(2), 393–403 (2018)
31. Witten, D., Tibshirani, R.: 用于聚类中特征选择的框架。J. Am. Stat. Assoc. **105**(490), 713–726 (2010)
32. Zou, H., Hastie, T., Tibshirani, R.: 稀疏主成分分析。J. Comput. Graph. Stat. **15**(2), 265–286 (2006)