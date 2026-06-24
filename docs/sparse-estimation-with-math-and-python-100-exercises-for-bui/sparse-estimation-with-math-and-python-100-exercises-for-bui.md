# 数学与Python稀疏估计：构建逻辑的100道练习






![](img/b3e5497dae0cef2e187245150cf9b652_0_0.png)




![](img/b3e5497dae0cef2e187245150cf9b652_2_0.png)


# 前言

大约在2017年，当我从日本大阪大学的数学系转到统计系时，我开始思考稀疏估计问题。我研究信息论和图模型已有三十多年。

我找到的第一本书是T. Hastie、R. Tibshirani和M. Wainwright所著的《Statistical Learning with Sparsity》。我认为它更像是一本专著而非教科书，对于非专业人士来说通读它会很困难。然而，我下载了书中引用的五十多篇论文并全部阅读了。事实上，这本书并没有指导任何内容，只是建议如何学习稀疏性。随着我对材料的理解，统计学和凸优化之间的对比逐渐吸引了我。

另一方面，似乎稀疏性的核心研究成果在2010-2015年左右已经出现。然而，我仍然认为存在进一步的可能性和扩展。本书包含所有的数学推导和源程序，因此研究生可以在本书的帮助下从头开始构建任何流程。

最近，我出版了《Statistical Learning with Math and R》（SLMR）、《Statistical Learning with Math and Python》（SLMP）和《Sparse Estimation with Math and R》（SEMR）。这些书籍背后有一个共同的理念（XXMR/XXMP）。它们不仅提供关于统计学习和稀疏估计的知识，还通过遵循推导的每一步和源程序的每一行来帮助构建你大脑中的逻辑。我经常遇到从事机器学习和统计分析的数据科学家进行研究合作，并将我的学生介绍给他们。我最近发现，他们几乎所有人都认为（数学）逻辑，而不是知识和经验，是把握工作本质的最关键能力。我们所需的知识每天都在变化，并且可以在需要时获得。然而，逻辑使我们能够检查互联网上的每一项内容是否正确，并跟上任何变化；没有它，我们甚至可能错过机会。

# SEMP的独特之处是什么？

我将本书的特点总结如下。

1.  发展逻辑

为了把握学科的本质，我们对每个机器学习问题进行数学建模和求解，并构建这些程序。SEMP将“逻辑”灌输到读者的头脑中。读者将获得机器学习的知识和思想，这样即使出现新技术，他们也能顺利跟上变化。在解决100个问题后，大多数学生会说“我学到了很多”。

2.  不仅仅是故事

如果提供编程代码，你可以立即采取行动。如果一本机器学习书籍不提供源代码，那是很遗憾的。即使有可用的软件包，如果我们看不到程序的内部工作原理，我们所能做的就是将数据输入这些程序。在SEMP中，大多数流程都提供了程序代码。在读者不理解数学的情况下，代码将帮助他们理解其含义。

3.  不仅仅是一本操作指南：一本由大学教授撰写的学术书籍。

本书解释了如何使用软件包，并为不熟悉它们的人提供了执行示例。然而，由于只能看到输入和输出，我们只能将流程视为一个黑匣子。在这个意义上，读者的满足感将是有限的，因为他们无法获得学科的本质。SEMP旨在向读者展示机器学习的核心，更像是一本成熟的学术书籍。

4.  解决100道练习题：问题根据大学生的反馈进行了改进

本书中的练习题已在大学讲座中使用，并根据学生的反馈进行了完善。精选了最佳的100道题目。每章（练习题除外）都提供了解决方案，通过阅读本书，你可以解决所有的练习题。

5.  自包含

我们都曾因“详情请参阅文献XX”这样的短语而感到沮丧。除非你是热情的读者或研究人员，否则没人会去寻找那些参考文献。在本书中，我们以不需要查阅外部参考文献的方式呈现材料。此外，证明是简单的推导，复杂的证明则在每章末尾的附录中给出。SEMP完成了所有的讨论，包括附录。

6.  读者页面：问题、讨论和程序文件

读者可以通过[https://bayesnet.org/books](https://bayesnet.org/books)就本书提出任何问题。

日本大阪
2021年9月

Joe Suzuki

**致谢** 作者感谢田乐杨、新村亮介、龟井智博和柏原大地检查日文手稿。作者感谢河野修一、松井英俊和广濑敬教授在本书出版前三年提供的有益建议。这本英文书主要基于2020年由共立出版株式会社出版的日文版。作者感谢共立出版株式会社，特别是其编辑部成员石井哲也和大谷咲。作者还感谢Springer出版社的菅野美绪女士为出版做准备并提供手稿建议。



## 第1章
线性回归

在一般统计学中，我们通常假设样本数量 $N$ 大于变量数量 $p$。如果情况并非如此，可能无法使用最小二乘法求解最佳拟合回归系数，或者使用某种信息准则比较总共 $2^p$ 个模型的计算成本过高。

当 $p$ 大于 $N$（也称为稀疏情况）时，即使是线性回归，更常见的做法是最小化修正后的目标函数，而不是通常的平方误差，该函数添加了一项以防止系数过大（即所谓的正则化项）。如果正则化项是常数 $\lambda$ 乘以系数向量的L1-范数（或L2-范数），则称为Lasso（或Ridge）。在Lasso的情况下，如果 $\lambda$ 的值增加，将会有更多系数变为0，当 $\lambda$ 达到某个值时，所有系数最终都将变为0。从这个意义上说，我们可以说Lasso也起到了模型选择的作用。

在本章中，我们将研究Lasso的性质，并与Ridge进行比较。之后，我们将研究弹性网络，这是一种结合了Ridge和Lasso优点的正则化回归方法。最后，我们考虑如何选择合适的 $\lambda$ 值。

### 1.1 线性回归

在本章中，令 $N \geq 1$ 和 $p \geq 1$ 为整数，并令矩阵 $X \in \mathbb{R}^{N \times p}$ 的 $(i, j)$ 元素和向量 $y \in \mathbb{R}^N$ 的第 $k$ 个元素分别表示为 $x_{i,j}$ 和 $y_k$。使用这些 $X$ 和 $y$，我们寻找使 $\|y - \beta_0 - X\beta\|^2$ 最小化的截距 $\beta_0 \in \mathbb{R}$ 和斜率 $\beta = [\beta_1, \ldots, \beta_p]^T$。这里，$z = [z_1, \ldots, z_N]^T$ 的L2-范数表示为 $\|z\| := \sqrt{\sum_{i=1}^N z_i^2}$。

首先，为简单起见，我们假设 $X$ 的第 $j$ 列（$j = 1, \dots, p$）和 $y$ 已经中心化。也就是说，对于每个 $j = 1, \dots, p$，定义 $\bar{x}_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}$，并假设每个 $x_{i,j}$ 已减去 $\bar{x}_j$，使得 $\bar{x}_j = 0$ 成立。类似地，定义 $\bar{y} := \frac{1}{N} \sum_{i=1}^N y_i$，我们假设每个 $y_i$ 已预先减去 $\bar{y}$，使得 $\bar{y} = 0$ 成立。在此条件下，我们需要求解的参数之一（$\hat{\beta}_0, \hat{\beta}$），例如 $\hat{\beta}_0$，始终为0。特别地，

$$0 = \frac{\partial}{\partial \beta_0} \sum_{i=1}^N (y_i - \beta_0 - \sum_{j=1}^p x_{i,j} \beta_j)^2 = -2N(\bar{y} - \beta_0 - \sum_{j=1}^p \bar{x}_j \beta_j) = 2N\beta_0$$

成立。因此，从现在开始，不失一般性，我们可以假设截距 $\beta_0$ 为零，并在后续计算中使用这一点。

我们首先观察以下等式：

$$\begin{bmatrix} \frac{\partial}{\partial \beta_1} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \\ \vdots \\ \frac{\partial}{\partial \beta_p} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \end{bmatrix} = -2 \begin{bmatrix} x_{1,1} & \cdots & x_{N,1} \\ \vdots & \ddots & \vdots \\ x_{1,p} & \cdots & x_{N,p} \end{bmatrix} \begin{bmatrix} y_1 - \sum_{k=1}^p \beta_k x_{1,k} \\ \vdots \\ y_N - \sum_{k=1}^p \beta_k x_{N,k} \end{bmatrix} = -2X^T(y - X\beta). \quad (1.1)$$

特别地，每一侧的第 $j$ 个元素可以重写如下：

$$-2 \sum_{i=1}^N x_{i,j} (y_i - \sum_{k=1}^p \beta_k x_{i,k}).$$

因此，当我们令 (1.1) 的右侧等于0，并且如果 $X^T X$ 可逆，那么 $\beta$ 变为

$$\hat{\beta} = (X^T X)^{-1} X^T y. \quad (1.2)$$

对于 $p = 1$ 的情况，将 $X$ 的每一列写为 $x_1, \dots, x_N$；我们看到

$$\hat{\beta} = \frac{\sum_{i=1}^N x_i y_i}{\sum_{i=1}^N x_i^2}. \quad (1.3)$$

如果我们没有执行数据中心化，我们仍然会得到相同的斜率 $\hat{\beta}$，尽管截距 $\hat{\beta}_0$ 将是

$$\hat{\beta}_0 = \bar{y} - \sum_{j=1}^p \bar{x}_j \hat{\beta}_j. \quad (1.4)$$

这里，$\bar{x}_j$（$j = 1, \ldots, p$）和 $\bar{y}$ 是数据中心化之前的均值。
我们可以使用Python实现上述内容，如下所示：

```python
def linear(X, y):
    p = X.shape[1]
    x_bar = np.zeros(p)
    for j in range(p):
        x_bar[j] = np.mean(X[:, j])
    for j in range(p):
        X[:, j] = X[:, j] - x_bar[j]    # Centralize X
    y_bar = np.mean(y)
    y = y - y_bar                        # Centralize y
    beta = np.dot(
        np.linalg.inv(np.dot(X.T, X)),
        np.dot(X.T, y)
    )
    beta_0 = y_bar - np.dot(x_bar, beta)
    return beta, beta_0
```

在本书中，我们更关注稀疏情况，即当 $p$ 大于 $N$ 时。在这种情况下，会出现一个问题。当 $N < p$ 时，矩阵 $X^T X$ 没有逆矩阵。事实上，由于
$$\text{rank}(X^T X) \leq \text{rank}(X) \leq \min\{N, p\} = N < p,$$
$X^T X$ 是奇异的。此外，当 $X$ 恰好有两列相同时，$\text{rank}(X) < p$，逆矩阵不存在。

另一方面，如果 $p$ 相当大，我们在进行模型选择时，有 $p$ 个自变量可供选择作为变量的预测因子。因此，组合是
$$\{\}, \{1\}, \{2\}, \ldots, \{1, \ldots, p\}$$
（即我们是否选择每个变量）。这意味着我们必须比较总共 $2^p$ 个模型。然后，为了使用信息准则或交叉验证提取合适的模型组合，所需的计算资源将随着变量数量 $p$ 的增加而呈指数增长。

为了处理这类问题，让我们考虑以下内容。令 $\lambda \geq 0$ 为一个常数。我们向 $\|y - X\beta\|^2$ 添加一项，对 $\beta$ 过大的大小进行惩罚。具体来说，我们定义
$$L := \frac{1}{2N}\|y - X\beta\|^2 + \lambda\|\beta\|_1 \tag{1.5}$$
或
$$L := \frac{1}{N}\|y - X\beta\|^2 + \lambda\|\beta\|_2^2. \tag{1.6}$$

我们现在的工作是求解上述某个量的最小化器 $\beta \in \mathbb{R}^p$。这里，对于 $\beta = [\beta_1, \ldots, \beta_p]^T$，$\|\beta\|_1 := \sum_{j=1}^p |\beta_j|$ 是L1-范数，$\|\beta\|_2 := \sqrt{\sum_{j=1}^p \beta_j^2}$ 是 $\beta$ 的L2-范数。更具体地说，我们将均值中心化的 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$ 代入 (1.5) 或 (1.6)，然后关于

### 1.2 次导数

为了解决 Lasso 的最小化问题，我们需要一种优化不可微函数的方法。当我们想找到单变量多项式（例如 $f(x) = x^3 - 2x + 1$）的极大值或极小值点 $x$ 时，我们可以对其求导并求解 $f'(x) = 0$。然而，当我们遇到像 $f(x) = x^2 + x + 2|x|$ 这样包含绝对值的函数时，该怎么办呢？为了解决这个问题，我们需要将微分的概念扩展到一个更一般的形式。

在接下来的论述中，我们假设 $f$ 是凸函数 [4, 6]。一般来说，如果对于任意 $0 < \alpha < 1$ 和 $x, y \in \mathbb{R}$，满足

$$f(\alpha x + (1 - \alpha)y) \leq \alpha f(x) + (1 - \alpha)f(y)$$

则称 $f$ 是凸（向下）的$^1$。例如，$f(x) = |x|$ 是凸函数（图 1.1，左），因为

$$|\alpha x + (1 - \alpha)y| \leq \alpha|x| + (1 - \alpha)|y|$$

成立。要验证这一点，由于两边都是非负的，右边平方减去左边平方得到 $2\alpha(1 - \alpha)(|xy| - xy) \geq 0$。再举一个例子，考虑

$$f(x) = \begin{cases} 1, & x \neq 0 \\ 0, & x = 0 \end{cases} \quad (1.7)$$

这个函数满足以下条件：

$$f(\alpha \cdot 0 + (1 - \alpha) \cdot 1) = 1 > 1 - \alpha = \alpha f(0) + (1 - \alpha)f(1).$$

因此，它不是凸函数（图 1.1，右）。如果函数 $f, g$ 是凸函数，那么对于任意 $\beta, \gamma \geq 0$，函数 $\beta f(x) + \gamma g(x)$ 也一定是凸函数，因为以下不等式成立：

$$\begin{aligned} &\beta\{f(\alpha x + (1 - \alpha)y)\} + \gamma\{g(\alpha x + (1 - \alpha)y)\} \\ &\leq \alpha\beta f(x) + (1 - \alpha)\beta f(y) + \alpha\gamma g(x) + (1 - \alpha)\gamma g(y) \\ &= \alpha\{\beta f(x) + \gamma g(x)\} + (1 - \alpha)\{\beta f(y) + \gamma g(y)\}. \end{aligned}$$

接下来，对于任意凸函数 $f : \mathbb{R} \to \mathbb{R}$，固定 $x_0 \in \mathbb{R}$。对于所有 $x \in \mathbb{R}$，我们称满足

$$f(x) \geq f(x_0) + z(x - x_0) \quad (1.8)$$

的所有 $z \in \mathbb{R}$ 的集合为 $f$ 在 $x_0$ 处的次导数。

如果 $f$ 在 $x_0$ 处可微，那么次导数将是一个只包含一个元素的集合，即 $f'(x_0)$。$^2$ 我们证明如下。

首先，凸函数 $f$ 在 $x_0$ 处可微；因此，它满足 $f(x) \geq f(x_0) + f'(x_0)(x - x_0)$。要看到这一点，由于 $f$ 是凸函数，
$$f(\alpha x + (1 - \alpha)x_0) \leq \alpha f(x) + (1 - \alpha)f(x_0).$$

这可以改写为
$$f(x) \geq f(x_0) + \frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)}(x - x_0).$$

事实上，无论 $x < x_0$ 还是 $x > x_0$，我们都有
$$\lim_{\alpha \searrow 0} \frac{f(x_0 + \alpha(x - x_0)) - f(x_0)}{\alpha(x - x_0)} = f'(x_0).$$

成立。因此，上述不等式成立。

接下来，当凸函数 $f$ 在 $x_0$ 处可微时，我们可以证明 $f'(x_0)$ 是满足 (1.8) 的唯一 $z$ 值。特别地，当 $x > x_0$ 时，要满足 (1.8)，我们需要 $\frac{f(x) - f(x_0)}{x - x_0} \geq z$。类似地，当 $x < x_0$ 时，要满足 (1.8)，我们需要 $\frac{f(x) - f(x_0)}{x - x_0} \leq z$。因此，$z$ 需要大于或等于 $x_0$ 处的左导数，同时小于或等于右导数。由于 $f$ 在 $x_0$ 处可微，这两个导数相等；这就完成了证明。

本书的主要关注点正是 $f(x) = |x|$ 且 $x_0 = 0$ 的情况。因此，根据 (1.8)，其在 $x_0$ 处的次导数是满足对于任意 $x \in \mathbb{R}$，$|x| \ge zx$ 的 $z$ 的集合。这些 $z$ 值位于大于或等于 $-1$ 且小于或等于 $1$ 的区间内，并且

对于任意 $x$，$|x| \ge zx \iff |z| \le 1$

成立。让我们确认一下。如果对于任意 $x$，$|x| \ge zx$ 成立，那么对于 $x > 0$ 和 $x < 0$，分别需要 $z \le 1$ 和 $z \ge -1$ 成立。反之，如果 $-1 \le z \le 1$，那么对于任意 $x \in \mathbb{R}$，$zx \le |z||x| \le |x|$ 成立。

**例 1** 通过分为 $x < 0$、$x = 0$ 和 $x > 0$ 三种情况，求 $x^2 - 3x + |x|$ 和 $x^2 + x + 2|x|$ 取得最小值时的 $x$ 值。注意，对于 $x \neq 0$，我们可以求它们的通常导数，但对于 $f(x) = |x|$ 在 $x = 0$ 处，其在 $x = 0$ 处的次导数是区间 $[-1, 1]$。

$$x^2 - 3x + |x| = \begin{cases} x^2 - 3x + x, & x \ge 0 \\ x^2 - 3x - x, & x < 0 \end{cases} = \begin{cases} x^2 - 2x, & x \ge 0 \\ x^2 - 4x, & x < 0 \end{cases}$$

$$(x^2 - 3x + |x|)' = \begin{cases} 2x - 2, & x > 0 \\ 2x - 3 + [-1, 1] = -3 + [-1, 1] = [-4, -2] \neq 0, & x = 0 \\ 2x - 4 < 0, & x < 0. \end{cases}$$

因此，$x^2 - 3x + |x|$ 在 $x = 1$ 处取得最小值（图 1.2，左）。

$$x^2 + x + 2|x| = \begin{cases} x^2 + x + 2x, & x \ge 0 \\ x^2 + x - 2x, & x < 0 \end{cases} = \begin{cases} x^2 + 3x, & x \ge 0 \\ x^2 - x, & x < 0 \end{cases}$$

$$(x^2 + x + 2|x|)' = \begin{cases} 2x + 3 > 0, & x > 0 \\ 2x + 1 + 2[-1, 1] = 1 + 2[-1, 1] = [-1, 3] \ni 0, & x = 0 \\ 2x - 1 < 0, & x < 0. \end{cases}$$

因此，$x^2 + x + 2|x|$ 在 $x = 0$ 处取得最小值（图 1.2，右）。我们使用以下代码来绘制图形。

```python
x = np.arange(-2, 2, 0.1)
y = x**2 - 3 * x + np.abs(x)
plt.plot(x, y)
plt.scatter(1, -1, c="red")
plt.title("$y = x^2 - 3x + |x|$")

x = np.arange(-2, 2, 0.1)
y = x**2 + x + 2 * np.abs(x)
plt.plot(x, y)
plt.scatter(0, 0, c="red")
plt.title("$y = x^2 + x + 2|x|$")
```

$f(x) = |x|$ 在 $x = 0$ 处的次导数是区间 $[-1,1]$。这一事实总结了本章内容。

**图 1.1** 左：$f(x) = |x|$ 是凸函数。然而，在原点处，左右两侧的导数不同；因此，它不可微。右：我们不能简单地从其形状判断，但这个函数不是凸函数。

**图 1.2** $x^2 - 3x + |x|$（左）在 $x = 1$ 处取得最小值，$x^2 + x + 2|x|$（右）在 $x = 0$ 处取得最小值。两者在 $x = 0$ 处都不可微。尽管不可微，但该点是右侧图形的最小值点。

### 1.3 Lasso

如第 1.1 节所述，用于最小化

$$L := \frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1 \quad (1.5)$$

的方法称为 Lasso [28]。

从 (1.5) 和 (1.6) 的公式化可以看出，Lasso 和 Ridge 在试图控制回归系数 $\beta$ 的大小这一点上是相同的。然而，Lasso 还具有将显著系数保留为非负的特性，这在变量选择中特别有益。让我们考虑其机制。

注意，在 (1.5) 中，第一项除以 2 并非本质：如果我们把 $\lambda$ 的值加倍，会得到一个等价的公式化。为了简化，首先让我们假设

$$\frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,k} = \begin{cases} 1, & j = k \\ 0, & j \neq k \end{cases} \quad (1.9)$$

成立，并令 $s_j = \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i$。在此假设下，计算变得简单得多。

求解 $L$ 关于 $\beta_j$ 的次导数得到

$$0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \left( y_i - \sum_{k=1}^{p} x_{i,k} \beta_k \right) + \lambda \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases} \quad (1.10)$$

这意味着

$$0 \in \begin{cases} -s_j + \beta_j + \lambda, & \beta_j > 0 \\ -s_j + \beta_j + \lambda[-1, 1], & \beta_j = 0 \\ -s_j + \beta_j - \lambda, & \beta_j < 0. \end{cases}$$

因此，我们有

$$\beta_j = \begin{cases} s_j - \lambda, & s_j > \lambda \\ 0, & -\lambda \le s_j \le \lambda \\ s_j + \lambda, & s_j < -\lambda. \end{cases}$$

这里，右边可以用以下函数重写：

$$\mathcal{S}_{\lambda}(x) = \begin{cases} x - \lambda, & x > \lambda \\ 0, & -\lambda \le x \le \lambda \\ x + \lambda, & x < -\lambda \end{cases} \quad (1.11)$$

因此变为 $\beta_j = \mathcal{S}_{\lambda}(s_j)$。我们使用下面提供的代码在图 1.3 中绘制了 $\lambda = 5$ 时 $\mathcal{S}_{\lambda}(x)$ 的图形：

```python
def soft_th(lam, x):
    return np.sign(x) * np.maximum(np.abs(x) - lam, np.zeros(1))
```

**图 1.3** $\lambda = 5$ 时函数 $\mathcal{S}_{\lambda}(x)$ 的形状

$^1$ 在本书中，当我们提到凸时，我们指的是向下凸。

$^2$ 在这种情况下，我们不会将其写为集合 $\{f'(x_0)\}$，而是写为元素 $f'(x_0)$。

### 1.3 Lasso

```python
x = np.arange(-10, 10, 0.1)
y = soft_th(5, x)
plt.plot(x, y, c="black")
plt.title(r"${\cal S}_{\lambda}(x)$", size=24)
plt.plot([-5, -5], [-4, 4], c="blue", linestyle="dashed")
plt.plot([5, 5], [-4, 4], c="blue", linestyle="dashed")
plt.text(-2, 1, r"$\lambda=5$", c="red", size=16)
```

接下来，让我们考虑不满足式(1.9)的情况。我们将式(1.10)改写为：

$$0 \in -\frac{1}{N} \sum_{i=1}^{N} x_{i,j}(r_{i,j} - x_{i,j}\beta_j) + \lambda \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0. \end{cases}$$

这里，我们将 $y_i - \sum_{k \neq j} x_{i,k}\beta_k$ 记为 $r_{i,j}$，并将 $\frac{1}{N} \sum_{i=1}^{N} r_{i,j}x_{i,j}$ 记为 $s_j$。接下来，固定 $\beta_k$ ($k \neq j$)，并更新 $\beta_j$。我们从 $j = 1$ 到 $j = p$ 重复此过程，直到收敛（坐标下降法）。例如，我们可以如下实现该算法：

```python
def linear_lasso(X, y, lam=0, beta=None):
    n, p = X.shape
    if beta is None:
        beta = np.zeros(p)
    X, y, X_bar, X_sd, y_bar = centralize(X, y)    # Centralize
    eps = 1
    beta_old = copy.copy(beta)
    while eps > 0.00001:    # Wait the convergence of this loop
        for j in range(p):
            r = y
            for k in range(p):
                if j != k:
                    r = r - X[:, k] * beta[k]
            z = (np.dot(r, X[:, j]) / n) / (np.dot(X[:, j], X[:, j]) / n)
            beta[j] = soft_th(lam, z)
        eps = np.linalg.norm(beta - beta_old, 2)
        beta_old = copy.copy(beta)
    beta = beta / X_sd    # Recover the coefficients to before normalization
    beta_0 = y_bar - np.dot(X_bar, beta)
    return beta, beta_0
```

请注意，在这里，我们获得 $\beta$ 的值后，使用 $\bar{x}_j$ ($j = 1, \dots, p$) 和 $\bar{y}$ 来计算 $\beta_0$ 的值。以下的 `centralize` 函数执行数据中心化，并返回一个包含5个结果的列表。

```python
def centralize(X0, y0, standardize=True):
    X = copy.copy(X0)
    y = copy.copy(y0)
    n, p = X.shape
    X_bar = np.zeros(p)    # Mean of each column of X
    X_sd = np.zeros(p)    # SD of each column of X
    for j in range(p):
        X_bar[j] = np.mean(X[:, j])
        X[:, j] = X[:, j] - X_bar[j]    # Centralize each column of X
        X_sd[j] = np.std(X[:, j])
        if standardize is True:
            X[:, j] = X[:, j] / X_sd[j]    # Centralize each column of X
    if np.ndim(y) == 2:
        K = y.shape[1]
        y_bar = np.zeros(K)  # Mean of y
        for k in range(K):
            y_bar[k] = np.mean(y[:, k])
            y[:, k] = y[:, k] - y_bar[k]  # Centralize y
    else:  # when y is a vector
        y_bar = np.mean(y)
        y = y - y_bar
    return X, y, X_bar, X_sd, y_bar
```

因此，我们可以先对数据进行标准化，然后执行 Lasso，最后恢复数据。这样做的目的是为了同时检查我们的所有数据。因为该算法会将所有小于或等于 $\lambda$ 的 $\hat{\beta}_j$ 设为0，我们不希望这基于索引 $j = 1, \dots, p$。$X$ 的每一列 $j$ 都除以 $\text{scale}[j]$，因此，估计的 $\beta_j$ 会相应地变大。然后，我们也用 $\beta_j$ 除以 $\text{scale}[j]$。

**示例 2** 将美国犯罪数据 https://web.stanford.edu/hastie/StatLearnSparsity/data.htm 放入文本文件 *crime.txt* 中，我们将每百万居民的犯罪率设为目标变量，然后通过执行 Lasso 从下面的列表中选择合适的解释变量。

| 列 | 协变量/响应 | 变量定义 |
| :--- | :--- | :--- |
| 1 | 响应变量 | 每百万居民的犯罪率 |
| 2 | | （我们目前不使用此项） |
| 3 | 协变量 | 年度警察经费 |
| 4 | 协变量 | 25岁以上拥有4年高中教育的人口百分比 |
| 5 | 协变量 | 16-19岁未在高中就读且非高中毕业生的人口百分比 |
| 6 | 协变量 | 18-24岁在大学就读的人口百分比 |
| 7 | 协变量 | 25岁以上拥有至少4年大学教育的人口百分比 |

我们调用函数 `linear_lasso` 并按如下描述执行：

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
lambda_seq = np.arange(0, 200, 0.1)
plt.xlim(0, 200)
plt.ylim(-10, 20)
plt.xlabel(r"$\lambda$")
plt.ylabel(r"$\beta$")
plt.title(r"Coefficients for each $\lambda$")
labels = ["annual police funding", "% of people 25 years+ with 4 yrs. of high school",
          "% of 16--19 year-olds not in highschool and not highschool graduates",
          "% of people 25 years+ with at least 4 years of college"]
r = len(lambda_seq)
coef_seq = np.zeros((r, p))
for i in range(r):
    coef_seq[i, :], _ = linear_lasso(X, y, lambda_seq[i])
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j], label=labels[j])
plt.legend(loc="upper right")
```

## 每个 $\lambda$ 对应的系数值

![](img/b3e5497dae0cef2e187245150cf9b652_19_0.png)

如图1.4所示，随着 $\lambda$ 的增大，每个系数的绝对值减小。当 $\lambda$ 达到某个值时，所有系数都变为0。换句话说，对于每个 $\lambda$ 值，非零系数的集合是不同的。$\lambda$ 越大，所选变量的集合就越小。

在执行坐标下降法时，通常从一个足够大的 $\lambda$ 开始，使得每个系数都为零，然后逐渐减小 $\lambda$。这种方法称为热启动，它利用了这样一个事实：当我们想要计算所有 $\lambda$ 值的系数 $\beta$ 时，可以通过将 $\beta$ 的初始值设置为前一个 $\lambda$ 的估计 $\beta$ 来提高计算性能。例如，我们可以如下编写程序：

```python
def warm_start(X, y, lambda_max=100):
    dec = np.round(lambda_max / 50)
    lambda_seq = np.arange(lambda_max, 1, -dec)
    r = len(lambda_seq)
    p = X.shape[1]
    beta = np.zeros(p)
    coef_seq = np.zeros((r, p))
    for k in range(r):
        beta, _ = linear_lasso(X, y, lambda_seq[k], beta)
        coef_seq[k, :] = beta
    return coef_seq
```

## 示例 3

我们使用热启动方法来重现示例2中每个 $\lambda$ 对应的系数 $\beta$。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
coef_seq = warm_start(X, y, 200)
lambda_max = 200; dec = round(lambda_max / 50)
lambda_seq = np.arange(lambda_max, 1, -dec)
plt.ylim(np.min(coef_seq), np.max(coef_seq))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
plt.xlim(0, 200)
plt.ylim(-10, 20)
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j])
```

首先，我们使 $\lambda$ 的值足够大，使得所有 $\beta_j$ ($j = 1, \dots, p$) 都为0，然后在执行坐标下降法的同时逐渐减小 $\lambda$ 的大小。这里，为简单起见，我们假设对于每个 $j = 1, \dots, p$，有 $\sum_{i=1}^N x_{i,j}^2 = 1$；此外，$\sum_{i=1}^N x_{i,j} y_i$ 的值都不同。在这种情况下，使得 $\beta_j = 0$ ($j = 1, \dots, p$) 的最小 $\lambda$ 可以通过 $\lambda = \max_{1 \le j \le p} \left| \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \right|$ 计算得出。特别地，对于任何大于此公式的 $\lambda$，都将满足对于所有 $j = 1, \dots, p$，$\beta_j = 0$。那么，我们有 $r_{i,j} = y_i$ ($i = 1, \dots, N$)，并且

> $$-\lambda \le -\frac{1}{N} \sum_{i=1}^N x_{i,j}(r_{i,j} - x_{i,j}\beta_j) \le \lambda$$

成立。因此，当我们减小 $\lambda$ 的大小时，某个 $j$ 值将满足 $\frac{1}{N} |\sum_{i=1}^N x_{i,j}(r_{i,j} - x_{i,j}\beta_j)| = \lambda$。同样，由于 $\beta_k = 0$ ($k \ne j$)，如果我们继续减小它，仍然有 $r_{i,j} = y_i$ ($i = 1, \dots, N$)，因此，该 $j$ 对应的 $|\frac{1}{N} \sum_{i=1}^N x_{i,j} y_i|$ 的值将变得小于 $\lambda$。

`glmnet` 包经常被使用 [11]。

## 示例 4 (波士顿)

使用波士顿数据集，将第14列的变量设为目标变量，其余13个变量作为预测变量，我们绘制一个与前一个类似的图形（图1.5）。

### 1.3 Lasso

图 1.5 示例 4 的执行结果。顶部的数字表示非零估计系数的数量

![](img/b3e5497dae0cef2e187245150cf9b652_21_0.png)

| 列 | 变量 | 变量定义 |
|---|---|---|
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺的地块所占比例 |
| 3 | INDUS | 各城镇非零售商业用地所占比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每栋住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单位所占比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 径向公路可达性指数 |
| 10 | TAX | 每 $10,000 的全额财产税率 |
| 11 | PTRATIO | 各城镇的师生比 |
| 12 | BLACK | 各城镇的黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以 $1,000 为单位） |

```python
from sklearn.datasets import load_boston
boston = load_boston()
x = boston.data
y = boston.target
n, p = x.shape
lambda_seq = np.arange(0.0001, 20, 0.01)
r = len(lambda_seq)
plt.xlim(-5, 2)
plt.ylim(-18, 6)
plt.xlabel(r"$\log\lambda$")
plt.ylabel("Coefficients")
plt.title("BOSTON")
coef_seq = np.zeros((r, p))
for i in range(r):
    coef_seq[i, :], _ = linear_lasso(x, y, lam=lambda_seq[i])
for j in range(p):
    plt.plot(np.log(lambda_seq), coef_seq[:, j])
```

到目前为止，我们已经了解了 Lasso 在变量选择过程中如何发挥作用。然而，我们尚未解释为什么我们要寻求最小化 (1.5) 式中的 $\beta \in \mathbb{R}^p$。为什么我们不考虑最小化以下常见的信息准则

$$\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_0 \quad (1.12)$$

来求解 $\beta$ 呢？这里，$\|\cdot\|_0$ 表示该向量中非零元素的数量。Lasso 以及将在下一章讨论的 Ridge 的优势在于，其最小化问题是凸的。对于一个全局凸函数，由于最小值点和极小值点重合，我们可以有效地搜索最优解。另一方面，使用 (1.12) 式进行最小化需要变量数量 $p$ 的指数级时间。特别是，由于 (1.7) 式中的函数不是凸的，$\|\beta\|_0$ 也不可能是凸的。因此，我们需要转而考虑最小化 (1.5) 式。一个优化问题只有在存在有效的搜索算法时才变得有意义。

### 1.4 Ridge

在第 1.1 节中，我们对 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$ 做了一个假设，即矩阵 $X^T X$ 是可逆的，并且基于此，我们证明了使平方误差 $\|y - X\beta\|^2$ 最小化的 $\beta$ 由 $\hat{\beta} = (X^T X)^{-1} X^T y$ 给出。

首先，当 $N \ge p$ 时，$X^T X$ 是奇异的可能性并不高，尽管我们可能会遇到另一个问题：当行列式很小时，置信区间会变得很大。为了解决这个问题，我们令 $\lambda \ge 0$ 为一个常数，并在平方误差上加上 $\beta$ 的范数乘以 $\lambda$。也就是说，考虑最小化以下式子的方法

$$L := \frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2 \quad (1.6)$$

被广泛使用。这种方法被称为 Ridge。对 $L$ 关于 $\beta$ 求导得到

$$0 = -\frac{2}{N} X^T (y - X\beta) + 2\lambda\beta.$$

如果 $X^T X + \lambda I$ 不是奇异的，我们得到

$$\hat{\beta} = (X^T X + N\lambda I)^{-1} X^T y.$$

这里，只要 $\lambda > 0$，即使对于 $N < p$ 的情况，我们也有 $X^T X + N\lambda I$ 是非奇异的。特别是，由于矩阵 $X^T X$ 是半正定的，其特征值 $\mu_1, \dots, \mu_p$ 都是非负的。因此，$X^T X + N\lambda I$ 的特征值可以通过以下方式计算

$$\det(X^T X + N\lambda I - tI) = 0 \implies t = \mu_1 + N\lambda, \dots, \mu_p + N\lambda > 0$$

并且，它们都是正的。

同样，当所有特征值都为正时，它们的乘积 $\det(X^T X + N\lambda I)$ 也是正的，这等同于说 $X^T X + N\lambda I$ 是非奇异的。请注意，无论 $p, N$ 的大小如何，这总是成立的。当 $N < p$ 时，$X^T X \in \mathbb{R}^{p \times p}$ 的秩小于或等于 $N$，因此该矩阵是奇异的。因此，对于这种情况，以下条件是等价的：

$$\lambda > 0 \iff X^T X + N\lambda I \text{ 是非奇异的。}$$

作为 Ridge 情况的一个例子，我们可以编写以下程序：

```python
def ridge(X, y, lam=0):
    n, p = X.shape
    X, y, X_bar, X_sd, y_bar = centralize(X, y)
    beta = np.dot(
        np.linalg.inv(np.dot(X.T, X) + n * lam * np.eye(p)),
        np.dot(X.T, y)
    )
    beta = beta / X_sd
    beta_0 = y_bar - np.dot(X_bar, beta)
    return beta, beta_0
```

**示例 5** 我们使用与示例 2 相同的美国犯罪数据，并进行以下分析。为了控制每个预测变量的系数大小，我们调用函数 `ridge` 然后执行。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
lambda_seq = np.arange(0, 200, 0.1)
plt.xlim(0, 100)
plt.ylim(-10, 20)
plt.xlabel(r"$\lambda$")
plt.ylabel(r"$\beta$")
plt.title(r"The Coefficients for each $\lambda$")
labels = ["annual police funding", "% of people 25 years+ with 4 yrs. of high school",
          "% of 16--19 year-olds not in highschool and not highschool graduates",
          "% of people 25 years+ with at least 4 years of college"]
r = len(lambda_seq)
beta = np.zeros(p)
coef_seq = np.zeros((r, p))
for i in range(r):
    beta, beta_0 = ridge(X, y, lambda_seq[i])
    coef_seq[i, :] = beta
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j], label=labels[j])
plt.legend(loc="upper_right")
```

在图 1.6 中，我们绘制了每个系数如何随 $\lambda$ 的值变化。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
y = df[:, 0]
linear(X, y)
```

(array([10.98067026, -6.08852939, 5.4803042, 0.37704431, 5.50047122]), 489.6485969690333)

```python
ridge(X, y)
```

(array([10.98067026, -6.08852939, 5.4803042, 0.37704431, 5.50047122]), 717.96)

### 每个 $\lambda$ 对应的系数值

![](img/b3e5497dae0cef2e187245150cf9b652_24_0.png)

图 1.6 示例 5 的执行结果。基于 Ridge 的系数 $\beta$ 随 $\lambda$ 的变化。随着 $\lambda$ 变大，每个系数都减小到 0

```python
ridge(X, y, 200)
```

(array([ 0.0563518 , -0.01976397,  0.07786309, -0.0171218 ,
       -0.0070393 ]), 717.96)

### 1.5 Lasso 与 Ridge 的比较

接下来，让我们比较 Lasso 的图 1.4 和 Ridge 的图 1.6。我们可以看到，它们在 $\lambda$ 变大时，每个系数的绝对值都趋近于 0 这一点上是相同的。然而，在 Lasso 的情况下，当 $\lambda$ 达到某个值时，其中一个系数会精确地变为零，并且每个变量发生这种情况的时间点各不相同。因此，Lasso 可以用于变量选择。

到目前为止，我们已经从分析的角度展示了这一事实，但从几何角度获得直觉也是很好的。当人们想要比较 Lasso 和 Ridge 时，类似于图 1.7 中的图形被广泛使用。

令 $p = 2$，使得 $X \in \mathbb{R}^{N \times p}$ 由两列 $x_{i,1}, x_{i,2}$ ($i = 1, \dots, N$) 组成。在最小二乘过程中，我们求解使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1, \beta_2$ 值。目前，我们分别用 $\hat{\beta}_1, \hat{\beta}_2$ 表示它们。这里，如果我们令 $\hat{y}_i = x_{i,1}\hat{\beta}_1 + x_{i,2}\hat{\beta}_2$，我们有

![](img/b3e5497dae0cef2e187245150cf9b652_25_0.png)

图 1.7 每个椭圆以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心，代表连接所有给出相同 (1.13) 式值的点的等高线。左图中的菱形是 L1 正则化约束 $|\beta_1| + |\beta_2| \le C$，而右图中的圆是 L2 正则化约束 $\beta_1^2 + \beta_2^2 \le C$

$$\sum_{i=1}^{N} x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^{N} x_{i,2}(y_i - \hat{y}_i) = 0.$$

然而，由于对于任意 $\beta_1, \beta_2$，

$$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}$$

成立，我们可以将需要最小化的量 $\sum_{i=1}^{N} (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 重写如下：

$$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^{N} x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^{N} x_{i,1}x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^{N} x_{i,2}^2 + \sum_{i=1}^{N} (y_i - \hat{y}_i)^2 \quad (1.13)$$

当然，如果我们在此处令 $(\beta_1, \beta_2) = (\hat{\beta}_1, \hat{\beta}_2)$，我们就能得到最小值（= RSS）。

因此，我们可以从以下角度看待 Lasso 和 Ridge 问题：最小化量 (1.5) 和 (1.6) 等价于寻找满足约束条件 $\beta_1^2 + \beta_2^2 \le C$ 和 $|\beta_1| + |\beta_2| \le C'$ 的 $(\beta_1, \beta_2)$ 值，同时这些值也最小化量 (1.13)（这里，$\lambda$ 较大的情况等价于 $C, C'$ 较小的情况）。

Lasso 的情况与图 1.7 左图相同。椭圆以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心，代表量 (1.13) 值相同的等高线。我们扩大椭圆（等高线）的大小，一旦它与菱形接触，对应的 $(\beta_1, \beta_2)$ 值就是 Lasso 的解。如果菱形很小（$\lambda$ 很大），它更可能只接触到菱形的四个顶点之一。在这种情况下，$\beta_1, \beta_2$ 中的一个值将变为 0。然而，在 Ridge 的情况下，如图 1.7 右图所示，一个圆取代了 Lasso 的菱形；因此，$\beta_1 = 0, \beta_2 = 0$ 发生的可能性较小。

在这种情况下，如果最小二乘解 $(\hat{\beta}_1, \hat{\beta}_2)$ 位于图 1.8 的绿色区域内，那么我们的解将是 $\beta_1 = 0$ 或 $\beta_2 = 0$。此外，当菱形很小（$\lambda$ 很大）时，即使 $(\hat{\beta}_1, \hat{\beta}_2)$ 保持不变，绿色区域也会变大，这就是 Lasso 在变量选择中表现良好的原因。

我们不应忽视 Ridge 的一个优势：它在处理多重共线性情况时的表现。也就是说，即使解释变量矩阵包含高度相关的列，它也能处理得很好。我们定义

$$VIF := \frac{1}{1 - R_{X_j|X_{-j}}^2}$$

为 VIF（方差膨胀因子）。这个值越大，第 $j$ 列变量被其他变量解释得越好。这里，$R_{X_j|X_{-j}}^2$ 表示以 $X_j$ 为目标变量，其他变量为预测变量的决定系数平方。

### 1.5 Lasso 与 Ridge 的比较

图 1.8 绿色区域代表如果椭圆中心 $(\hat{\beta}_1, \hat{\beta}_2)$ 位于其中，则最优解将满足 $\beta_1 = 0$ 或 $\beta_2 = 0$ 的区域

![](img/b3e5497dae0cef2e187245150cf9b652_27_0.png)

**示例 6** 我们计算波士顿数据集的 VIF。它显示第 9 和第 10 个变量（RAD 和 TAX）具有很强的多重共线性。

```python
from sklearn.linear_model import LinearRegression
from sklearn.datasets import load_boston
```

```python
def R2(x, y):
    model = LinearRegression()
    model.fit(x, y)           # 训练模型
    y_hat = model.predict(x)  # 显示预测值
    y_bar = np.mean(y)
    RSS = np.dot(y - y_hat, y - y_hat)
    TSS = np.dot(y - y_bar, y - y_bar)
    return 1 - RSS / TSS
```

```python
def vif(x):
    p = x.shape[1]
    values = np.zeros(p)
    for j in range(p):
        ind = [i for i in range(p) if i != j]
        values[j] = 1 / (1 - R2(x[:, ind], x[:, j]))
    return values
```

```python
boston = load_boston()
n = boston.data.shape[0]
z = np.concatenate([boston.data, boston.target.reshape([n, 1])], 1)
vif(z)
```

array([1.83153668, 2.35218589, 3.99250315, 1.09522267, 4.58692024,
       2.26037436, 3.10084282, 4.39600725, 7.80819843, 9.20554209,
       1.99301566, 1.38146295, 3.5815848 , 3.85568427])

在通常的线性回归中，如果 VIF 很大，估计的系数 $\hat{\beta}$ 将不稳定。特别是，如果两列完全相同，则系数无法求解。此外，对于 Lasso，如果两列高度相关，那么通常其中一个会被估计为 0，另一个为非零。然而，在 Ridge 的情况下，对于 $\lambda > 0$，即使 $X$ 的列 $j, k$ 相同，估计也是可解的，并且两者将获得相同的值。

特别地，我们找到

$$L = \frac{1}{N} \sum_{i=1}^{N} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j)^2 + \lambda \sum_{j=1}^{p} \beta_j^2$$

关于 $\beta_k, \beta_l$ 的偏导数并令其等于 0。

$$0 = \begin{cases} -\frac{1}{N} \sum_{i=1}^{N} x_{i,k} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j) + \lambda \beta_k \\ -\frac{1}{N} \sum_{i=1}^{N} x_{i,l} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j) + \lambda \beta_l. \end{cases}$$

然后，将 $x_{i,k} = x_{i,l}$ 代入每个方程得到

$$\beta_k = \frac{1}{\lambda N} \sum_{i=1}^{N} x_{i,k} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j) = \frac{1}{\lambda N} \sum_{i=1}^{N} x_{i,l} (y_i - \sum_{j=1}^{p} x_{i,j} \beta_j) = \beta_l.$$

**示例 7** 我们对变量 $X_1, X_2, X_3$ 和 $X_4, X_5, X_6$ 具有强相关性的情况执行 Lasso。我们生成 $N = 500$ 组以下列方式分布的数据：

$$z_1, z_2, \epsilon, \epsilon_1, \dots, \epsilon_6 \sim N(0, 1)$$
$$\begin{cases} x_j := z_1 + \epsilon_j/5, & j = 1, 2, 3 \\ x_j := z_2 + \epsilon_j/5, & j = 4, 5, 6 \end{cases}$$
$$y := 3z_1 - 1.5z_2 + 2\epsilon.$$

然后，我们对 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$ 应用带有 Lasso 的线性回归分析。我们在图 1.9 中绘制了系数相对于 $\lambda$ 值的变化情况。自然地，人们可能期望每个相关变量应获得相似的系数值，但事实证明 Lasso 并非如此。

图 1.9 示例 7 的执行结果。Lasso 的情况与 Ridge 不同：相关变量没有获得相似的估计系数。当我们使用 glmnet 包时，其默认横轴是 L1 范数 [11]。这是值 $\sum_{j=1}^p |\beta_j|$，随着 $\lambda$ 增大而减小。因此，这里的图与以 $\lambda$ 或 $\log \lambda$ 为横轴的图相比是左右反转的

![](img/b3e5497dae0cef2e187245150cf9b652_29_0.png)

```python
n = 500
x = np.zeros((n, 6))
z = np.zeros((n, 5))
for k in range(2):
    z[:, k] = np.random.randn(n)
y = 3 * z[:, 0] - 1.5 * z[:, 1] + 2 * np.random.randn(n)
for j in range(3):
    x[:, j] = z[:, 0] + np.random.randn(n) / 5
for j in range(3, 6):
    x[:, j] = z[:, 1] + np.random.randn(n) / 5
lambda_seq = np.arange(0.1, 20, 0.1)
p = 6
r = len(lambda_seq)
coef_seq = np.zeros((r, p))
cols = ["blue", "red", "green", "yellow", "purple", "orange"]
for i in range(r):
    coef_seq[i, :], _ = linear_lasso(x, y, lambda_seq[i])
for j in range(p):
    plt.plot(-np.log(lambda_seq), coef_seq[:, j] + 0.01 * j,
             c=cols[j], label="X"+str(j+1))
plt.xlabel(r"$-\log \lambda$")
plt.ylabel(r"$\beta$")
plt.legend(loc="upper left")
plt.title("Lasso")
```

### 1.6 弹性网络

到目前为止，我们已经讨论了 Lasso 和 Ridge 的优缺点。本节研究一种旨在结合两者优点的方法，即弹性网络。具体来说，该方法考虑寻找最小化以下问题的 $\beta$：

$$L := \frac{1}{2N} \|y - X\beta\|_2^2 + \lambda \left\{ \frac{1 - \alpha}{2} \|\beta\|_2^2 + \alpha \|\beta\|_1 \right\}.$$

对于 Lasso（$\alpha = 1$）的情况，最小化 (1.14) 的 $\beta_j$ 是 $\hat{\beta}_j = \frac{S_{\lambda} \left( \frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j} \right)}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2}$，而对于 Ridge（$\alpha = 0$）的情况，它是 $\hat{\beta}_j = \frac{\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j}}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda}$。在一般情况下，它是

$$\hat{\beta}_j = \frac{S_{\lambda \alpha} \left( \frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j} \right)}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1 - \alpha)}.$$

这被称为弹性网络。对于每个 $j = 1, \dots, p$，如果我们找到 (1.14) 关于 $\beta_j$ 的次导数，我们得到

$$0 \in -\frac{1}{N} \sum_{i=1}^N x_{i,j} \left( y_i - \sum_{k=1}^p x_{i,k} \beta_k \right) + \lambda(1 - \alpha)\beta_j + \lambda \alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$$
$$\iff 0 \in -\frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j} + \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1 - \alpha) \right\} \beta_j + \lambda \alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$$
$$\iff \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1 - \alpha) \right\} \beta_j = S_{\lambda \alpha} \left( \frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j} \right).$$

这里，令 $s_j := \frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j}$，$t_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1 - \alpha)$，以及 $\mu := \lambda \alpha$。我们使用了以下事实：

$$0 \in -s_j + t_j \beta_j + \mu \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases} \iff t_j \beta_j = S_{\mu}(s_j),$$

其中 $S_{\lambda} : \mathbb{R}^p \to \mathbb{R}^p$ 是一个对每个元素返回 $S_{\lambda}$ 的函数。然后，我们可以基于 (1.15) 编写弹性网络的程序，如下所示。这里，我们在 # 行添加了一个参数 $\alpha$，唯一本质的变化在于 ## 的三行。

## 1 线性回归

```python
def elastic_net(X, y, lam=0, alpha=1, beta=None):
    n, p = X.shape
    if beta is None:
        beta = np.zeros(p)
    X, y, X_bar, X_sd, y_bar = centralize(X, y)  # 中心化
    eps = 1
    beta_old = copy.copy(beta)
    while eps > 0.00001:  # 等待收敛
        for j in range(p):
            r = y
            for k in range(p):
                if j != k:
                    r = r - X[:, k] * beta[k]
            z = ((np.dot(r, X[:, j]) / n)
                 / (np.dot(X[:, j], X[:, j]) / n + (1-alpha) * lam))  ##
            beta[j] = soft_th(lam * alpha, z)  ##
        eps = np.linalg.norm(beta - beta_old, 2)
        beta_old = copy.copy(beta)
    beta = beta / X_sd  # 恢复到归一化之前
    beta_0 = y_bar - np.dot(X_bar, beta)
    return beta, beta_0
```

示例 8 如果我们向示例 7 的 `elastic_net` 函数添加额外的参数 `alpha = 0, 0.25, 0.5, 0.75`，我们将得到图 1.10 所示的图形。当 α 趋近于 0 时，我们可以观察到相关变量的系数如何变得彼此更接近。这一结果揭示了岭回归如何应对共线性。

### 1.7 关于如何设置 λ 的值

为了设置一个合适的 λ 值，通常使用交叉验证（CV）的方法。³

例如，对于每个 λ 的 10 折 CV 将数据分成十组，其中 9 组用于估计 β，1 组用作测试数据，然后评估模型。通过轮换测试组，我们可以总共执行十次这样的评估，然后计算这些评估值的平均值。接着，我们选择具有最高平均评估值的 λ。如果我们将目标变量和解释变量的样本数据输入 CV 过程，它会评估每个 λ 值，并返回具有最高评估值的 λ 作为输出。

³ 请参阅同系列丛书《统计机器学习的 100 个 Python 数学问题》的第 3 章。

![](img/b3e5497dae0cef2e187245150cf9b652_32_0.png)

图 1.10 示例 8 的执行结果。α 越接近 0（模型越接近岭回归），其处理共线性的能力就越强，这与 α = 1（Lasso）的情况形成对比，后者的相关变量系数并未被同等估计。

```python
def cv_linear_lasso(x, y, alpha=1, k=10):
    lam_max = np.max(np.dot(x.T, y) / np.dot(x.T, x))
    lam_seq = np.array(range(100))**3 / 1000000 * lam_max
    n = len(y)
    m = int(n / k)
    r = n % k
    S_min = np.inf
    for lam in lam_seq:
        S = 0
        for i in range(k):
            if i < k - r:
                index = list(range(i*m, i*m + m))
            else:
                index = list(range(i*m + (i-k+r), i*m + (m+i-k+r+1)))
            # 当 k 不能整除 n 时
            _index = list(set(range(n)) - set(index))
            beta, beta0 = elastic_net(x[_index, ], y[_index], lam, alpha)
            z = np.linalg.norm((y[index] - beta0 - np.dot(x[index], beta)), 2)
            S = S + z**2
            if S < S_min:
                S_min = S.copy()
                lam_best = lam.copy()
                beta0_best = beta0.copy()
                beta_best = beta.copy()
    return lam_best, beta0_best, beta_best, S_min
```

![](img/b3e5497dae0cef2e187245150cf9b652_33_0.png)

**示例 9** 我们将函数 `cv.glmnet` 应用于示例 2 和 5 中的美国犯罪数据集，获得最优的 λ，将其用于常规 Lasso，然后得到 β 的系数。对于每个 λ，该函数还提供测试数据的最小二乘值和置信区间（图 1.11）。图上方的每个数字代表该 λ 对应的非零系数数量。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
lam, beta0, beta, S = cv_linear_lasso(X, y)
print(lam)
print(beta0)
print(beta)
coef_seq = warm_start(X, y, 200)
lambda_max = 200; dec = round(lambda_max / 50)
lambda_seq = np.arange(lambda_max, 1, -dec)
plt.ylim(np.min(coef_seq), np.max(coef_seq))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
plt.xlim(0, 200)
plt.ylim(-10, 20)
plt.axvline(x=lam, ymin=-10, ymax=10, linestyle="dotted")
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j])
```

21.98869501247591

526.7401583585395

[ 9.49890024 -3.79670916  2.65033978 -0.          0.        ]

对于弹性网络，我们必须对 ($\alpha$, $\lambda$) 进行双重循环交叉验证。函数 `cv_glmnet` 为我们提供输出 `cvm`，其中包含来自交叉验证的评估值。

**示例 10** 我们生成随机数作为数据，并尝试对 ($\alpha$, $\lambda$) 进行双重循环交叉验证。

```python
def cv_elastic_net(x, y, k=10):
    alpha_seq = np.array(range(100)) / 100
    S_min = np.inf
    for alpha in alpha_seq:
        lam, beta0, beta, S = cv_linear_lasso(x, y, alpha)
        if S < S_min:
            S_min = S
            alpha_best = alpha
            lam_best = lam
            beta0_best = beta0
            beta_best = beta
    return alpha_best, lam_best, beta0_best, beta_best, S_min
```

```python
n = 500
x = np.zeros((n, 6))
z = np.zeros((n, 5))
for k in range(2):
    z[:, k] = np.random.randn(n)
y = 3 * z[:, 0] - 1.5 * z[:, 1] + 2 * np.random.randn(n)
for j in range(3):
    x[:, j] = z[:, 0] + np.random.randn(n) / 5
for j in range(3, 6):
    x[:, j] = z[:, 1] + np.random.randn(n) / 5
```

```python
alpha, lam, beta0, beta, S = cv_elastic_net(x, y)
print(alpha)
print(lam)
print(beta0)
print(beta)
# 这需要几分钟时间
```

(0.0,
0.06660858976616851,
0.166197171110289,
array([ 0.98333899, 0.77917583, 1.05583717, -0.59773368,
-0.28610801, -0.41979427]),
1972.5496370799037)

对于这个问题，我们改变了 α 的值，并比较了最优 λ 的评估值，发现差异在 1% 以内，从 α = 0 到 α = 1。

```python
cv_linear_lasso(x, y, 0.25)
```

(0.06660858976616851,
0.1667019530624516,
array([ 0.99240591, 0.74705903, 1.07761022, -0.62468351,
-0.25569043, -0.41320489]),
1973.9053313348543)

```python
cv_linear_lasso(x, y, 0.5)
```

(0.06660858976616851,
0.1675987168505645,
array([ 1.00638204, 0.70007431, 1.11000396, -0.66610247,
-0.21322657, -0.40465777]),
1976.004724295339)

```python
cv_linear_lasso(x, y, 0.75)
```

(0.03410359796027827,
0.17092073219461879,
array([ 1.06034454, 0.58048353, 1.20950206, -0.80771883,
-0.1158561, -0.38012772]),
1979.6713327063603)

```python
cv_linear_lasso(x, y, 1)
```

(0.004262949745034784,
0.17335426286917477,
array([ 1.1003082,  0.50674482,  1.27446802, -0.91031579,
       -0.06158655, -0.35752962]),
1982.905505623398)

## 习题 1–20

在以下习题中，我们从 $N$ 组 $p$ 个解释变量和一个目标变量数据 $(x_{1,1}, \dots, x_{1,p}, y_1), \dots, (x_{N,1}, \dots, x_{N,p}, y_N)$ 中估计截距 $\beta_0$ 和系数 $\beta = (\beta_1, \dots, \beta_p)$。我们从每个 $x_{i,j}$ 中减去 $\bar{x}_j = \frac{1}{N} \sum_{i=1}^N x_{i,j} (j = 1, \dots, p)$，从每个 $y_i$ 中减去 $\bar{y} = \frac{1}{N} \sum_{i=1}^N y_i$，使得每个变量的均值为 0，然后估计 $\beta$（估计值记为 $\hat{\beta}$）。最后，我们令 $\hat{\beta}_0 = \bar{y} - \sum_{j=1}^p \bar{x}_j \hat{\beta}_j$。再次，我们令 $X = (x_{i,j})_{1 \le i \le N, 1 \le j \le p} \in \mathbb{R}^{N \times p}$ 和 $y = (y_i)_{1 \le i \le N} \in \mathbb{R}^N$。

1. 证明以下两个等式成立。

$$\begin{bmatrix} \frac{\partial}{\partial \beta_1} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \\ \vdots \\ \frac{\partial}{\partial \beta_p} \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2 \end{bmatrix} = -2 \begin{bmatrix} x_{1,1} & \cdots & x_{N,1} \\ \vdots & \ddots & \vdots \\ x_{1,p} & \cdots & x_{N,p} \end{bmatrix} \begin{bmatrix} y_1 - \sum_{k=1}^p \beta_k x_{1,k} \\ \vdots \\ y_N - \sum_{k=1}^p \beta_k x_{N,k} \end{bmatrix} = -2X^T(y - X\beta) \quad (\text{cf. (1.1)}).$$

此外，当 $X^T X$ 可逆时，证明使 $\|y - X\beta\|_2^2 := \sum_{i=1}^N (y_i - \sum_{k=1}^p \beta_k x_{i,k})^2$ 最小化的 $\beta$ 值由 $\hat{\beta} = (X^T X)^{-1} X^T y$ 给出。这里，对于 $z = [z_1, \dots, z_N]^T \in \mathbb{R}^N$，我们定义 $\|z\|_2 := \sqrt{z_1^2 + \dots + z_N^2}$。然后，用 Python 编写一个名为 `linear` 的函数程序。该函数接受矩阵 $X \in \mathbb{R}^{N \times p}$ 和向量 $y \in \mathbb{R}^N$ 作为输入，然后计算估计的截距 $\hat{\beta}_0 \in \mathbb{R}$ 和估计的斜率 $\hat{\beta} \in \mathbb{R}^p$ 作为输出。请完成下面的空白 (1) 和 (2)。这里，使用了对 $X$、$y$ 进行均值中心化的函数 `centralize`。在下面的第 3 行和第 4 行中，$X$、$y$ 已经被中心化。

```python
def linear(X, y):
    p = X.shape[1]
    x_bar = np.zeros(p)
    for j in range(p):
        x_bar[j] = np.mean(X[:, j])
    for j in range(p):
        X[:, j] = X[:, j] - x_bar[j]    # 中心化 X
    y_bar = np.mean(y)
    y = y - y_bar                        # 中心化 y
    beta = ## 空白 (1) ##
    beta_0 = ## 空白 (2) ##
    return beta, beta_0
```

## 练习 1–20

2. 对于一个凸（向下）函数 $f : \mathbb{R} \to \mathbb{R}$，对于 $x_0 \in \mathbb{R}$，我们有
$$f(x) \geq f(x_0) + z(x - x_0) \quad (x \in \mathbb{R}) \quad (\text{参见}(1.18)).$$
$z \in \mathbb{R}$ 的集合（次导数）记为 $\partial f(x_0)$。证明以下函数 $f$ 是凸的。此外，在 $x_0 = 0$ 时，求 $\partial f(x_0)$。

- (a) $f(x) = x$
- (b) $f(x) = |x|$

*提示* 对于任意 $0 < \alpha < 1$ 和 $x, y \in \mathbb{R}$，如果 $f(\alpha x + (1 - \alpha)y) \leq \alpha f(x) + (1 - \alpha)f(y)$ 成立，则我们称 $f$ 是凸的。对于 (b)，证明 $|x| \geq zx (x \in \mathbb{R}) \Longleftrightarrow -1 \leq z \leq 1$。

3.

- (a) 如果函数 $g(x), h(x)$ 是凸的，证明对于任意 $\beta, \gamma \geq 0$，函数 $\beta g(x) + \gamma h(x)$ 是凸的。
- (b) 证明函数 $f(x) = \begin{cases} 1, & x \neq 0 \\ 0, & x = 0 \end{cases}$ 不是凸的。
- (c) 判断以下关于 $\beta \in \mathbb{R}^p$ 的函数是否是凸的。此外，提供证明。
    - (i) $\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_0$
    - (ii) $\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1$
    - (iii) $\frac{1}{N} \|y - X\beta\|^2 + \lambda \|\beta\|_2^2$

这里，$\|\cdot\|_0$ 表示非零元素的数量，$\|\cdot\|_1$ 表示所有元素绝对值的和，$\|\cdot\|_2$ 表示每个元素平方和的平方根。此外，令 $\lambda \geq 0$。

4. 对于一个凸函数 $f : \mathbb{R} \to \mathbb{R}$，假设它在 $x = x_0$ 处可微。回答以下问题。

- (a) 证明 $f(x) \geq f(x_0) + f'(x_0)(x - x_0)$。
    *提示* 从 $f(\alpha x + (1 - \alpha)x_0) \leq \alpha f(x) + (1 - \alpha)f(x_0)$ 出发，推导出以下公式并取极限。
    $$f(x) \geq f(x_0) + \frac{f(x_0 + \alpha(x - x_0)) - f(x)}{\alpha(x - x_0)}(x - x_0).$$
- (b) 证明集合 $\partial f(x_0)$ 仅包含 $f$ 在 $x = x_0$ 处的导数作为其元素。
    *提示* 在上一部分中，你可以进行类似于以下的计算：
    $$f(x) \geq f(x_0) + z(x - x_0) \quad (x \in \mathbb{R})$$
    $$\implies \begin{cases} \frac{f(x) - f(x_0)}{x - x_0} \geq z, & x > x_0 \\ \frac{f(x) - f(x_0)}{x - x_0} \leq z, & x < x_0 \end{cases}$$
    $$\implies \lim_{x \to x_0 - 0} \frac{f(x) - f(x_0)}{x - x_0} \leq z \leq \lim_{x \to x_0 + 0} \frac{f(x) - f(x_0)}{x - x_0}$$
    然而，这种情况仍然留下两种可能性：要么是 $\{f'(x_0)\}$，要么是空集。

5. 求以下函数的局部最小值。此外，使用 Python 绘制 $-2 \leq x \leq 2$ 范围内的图像。

- (a) $f(x) = x^2 - 3x + |x|$
- (b) $f(x) = x^2 + x + 2|x|$

*提示* 将其分为 3 种情况：$x < 0$，$x = 0$，$x > 0$。

6. $x \in \mathbb{R}^{N \times p}$ 的 $(i, j)$ 元素和 $y \in \mathbb{R}^N$ 的第 $i$ 个元素分别记为 $x_{i,j}$ 和 $y_i$。令 $\lambda \geq 0$；我们想要找到使以下式子最小化的 $\beta_1, \ldots, \beta_p$
$$L := \frac{1}{2N} \sum_{i=1}^N \left(y_i - \sum_{j=1}^p \beta_j x_{i,j}\right)^2 + \lambda \sum_{j=1}^p |\beta_j|.$$
这里，我们假设
$$\frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,k} = \begin{cases} 1, & j = k \\ 0, & j \neq k \end{cases} \quad (1.16)$$
并令 $s_j = \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i$。对于 $\lambda > 0$，固定 $\beta_k$ ($k \neq j$)，求 $L$ 关于 $\beta_j$ 的次导数。此外，求使 $L$ 达到最小值的 $\beta_j$ 的值。

*提示* 考虑以下每种情况：$\beta_j > 0$，$\beta_j = 0$，$\beta_j < 0$。例如，当 $\beta_j = 0$ 时，我们有 $-\beta_j + s_j - \lambda[-1, 1] \ni 0$，但这等价于 $-\lambda \leq s_j \leq \lambda$。

7. (a) 令 $\lambda \geq 0$；定义函数 $S_{\lambda}(x)$ 如下：
$$S_{\lambda}(x) := \begin{cases} x - \lambda, & x > \lambda \\ 0, & |x| \leq \lambda \\ x + \lambda, & x < -\lambda. \end{cases}$$
对于这个函数 $S_{\lambda}(x)$，利用函数 $(x)_+ = \max\{x, 0\}$ 证明它可以重新表示为 $S_{\lambda}(x) = \text{sign}(x)(|x| - \lambda)_{+}$。

- (b) 用 Python 编写一个执行 (a) 的程序。将其命名为 `soft_th`。然后，执行以下代码以查看其是否正常工作。

```python
x = np.arange(-10, 10, 0.1)
y = soft_th(5, x)
plt.plot(x, y, c="black")
plt.title(r"$\{\cal S\}_{\lambda}(x)$", size=24)
plt.plot([-5, -5], [-4, 4], c="blue", linestyle="dashed")
plt.plot([5, 5], [-4, 4], c="blue", linestyle="dashed")
plt.text(-2, 1, r"$\lambda=5$", c="red", size=16)
```

*提示* 在 R 语言中，如果我们通过分情况或使用 `max` 来定义函数，它将不会为我们绘制图形。请改用 `sign`、`abs` 和 `pmax`。

8. 对于练习 6 的假设 (1.16) 不满足的情况，如果我们固定 $\beta_k$ ($k \neq j$) 然后更新
$$\begin{cases} r_i := y_i - \sum_{k \neq j} \beta_k x_{i,k} & (i = 1, \dots, n) \\ \beta_j := S_{\lambda} \left( \frac{1}{n} \sum_{i=1}^n x_{i,j} r_i \right) / \left( \frac{1}{n} \sum_{i=1}^n x_{i,j}^2 \right) \end{cases}$$
对 $j = 1, \dots, p$ 依次进行，通过重复该过程，我们可以求解 $\beta_1, \dots, \beta_p$。此外，为了计算截距，首先对数据进行中心化；然后，可以通过令
$$\beta_0 := \bar{y} - \sum_{j=1}^p \beta_j \bar{x}_j.$$
来计算截距。这里，我们记 $\bar{x}_j = \frac{1}{N} \sum_{i=1}^n x_{i,j}$ 和 $\bar{y}_j = \frac{1}{N} \sum_{i=1}^n y_i$。完成以下空白并执行程序。此外，通过令 $\lambda = 10, 50, 100$，检查曾经为 0 的系数如何相应变化。

要执行以下代码，请访问网站 https://web.stanford.edu/hastie/StatLearnSparsity/data.html 并下载美国犯罪数据。$^4$ 然后，将其存储在名为 crime.txt 的文件中。$^5$

$^4$ 打开窗口，按 Ctrl+A 全选，按 Ctrl+C 复制，在文本编辑器中新建一个文件，然后按 Ctrl+V 粘贴数据。

$^5$ 要执行该程序，你可能需要设置工作目录或提供数据集文件所在位置的路径。

```python
def linear_lasso(X, y, lam=0, beta=None):
    n, p = X.shape
    if beta is None:
        beta = np.zeros(p)
    X, y, X_bar, X_sd, y_bar = centralize(X, y)    # 中心化
    eps = 1
    beta_old = copy.copy(beta)
    while eps > 0.00001:    # 等待收敛
        for j in range(p):
            r = ## 空白(1) ##
            for k in range(p):
                if j != k:
                    r = r - X[:, k] * beta[k]
            z = (np.dot(r, X[:, j]) / n) / (np.dot(X[:, j], X[:, j]) / n)
            beta[j] = soft_th(lam, z)
        eps = np.linalg.norm(beta - beta_old, 2)
        beta_old = copy.copy(beta)
    beta = beta / X_sd    # 恢复到归一化之前
    beta_0 = ## 空白(2) ##
    return beta, beta_0
```

9. 以下代码对美国犯罪数据执行带稀疏性的回归分析。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
lambda_seq = np.arange(0, 200, 0.1)
plt.xlim(0, 200)
plt.ylim(-10, 20)
plt.xlabel(r"$\lambda$")
plt.ylabel(r"$\beta$")
plt.title(r"Coefficients for each $\lambda$")
labels = ["annual police funding", "% of people 25 years+ with 4 yrs. of high school",
          "% of 16-19 year-olds not in highschool and not highschool graduates",
          "% of people 25 years+ with at least 4 years of college"]
r = len(lambda_seq)
coef_seq = np.zeros((r, p))
for i in range(r):
    coef_seq[i, :], _ = linear_lasso(X, y, lambda_seq[i])
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j], label=labels[j])
plt.legend(loc="upper right")
```

按照上述步骤，通过将第 14 列设置为目标变量，其他 13 列设置为解释变量，进行类似于波士顿数据集$^6$ 的分析，并以相同方式绘制图形。

> $^6$ 请安装 MASS 包。

| 列 | 变量 | 变量定义 |
| :--- | :--- | :--- |
| 1 | CRIM | 城镇人均犯罪率 |
| 2 | ZN | 住宅用地中超过 25,000 平方英尺的地块所占比例 |
| 3 | INDUS | 城镇非零售商业用地所占比例 |
| 4 | CHAS | 查尔斯河虚拟变量（如果地块与河流接壤则为 1；否则为 0） |
| 5 | NOX | 一氧化氮浓度（千万分之一） |
| 6 | RM | 每个住宅的平均房间数 |
| 7 | AGE | 1940 年之前建造的自住单元所占比例 |
| 8 | DIS | 到波士顿五个就业中心的加权距离 |
| 9 | RAD | 放射状高速公路的可达性指数 |
| 10 | TAX | 每 $10,000 的全额财产税率 |
| 11 | PTRATIO | 城镇师生比 |
| 12 | BLACK | 城镇黑人比例 |
| 13 | LSTAT | 人口中低地位人群的百分比 |
| 14 | MEDV | 自住房屋的中位数价值（以 $1,000 为单位） |

10. 坐标下降法从一个较大的 $\lambda$ 开始，使得所有系数初始为 0，然后逐渐减小 $\lambda$ 的大小。此外，在每次迭代中，考虑使用上一个 $\lambda$ 估计的系数作为下一个 $\lambda$ 迭代的初始值（热启动）。我们考虑以下程序并将其应用于美国犯罪数据。填空。

```python
def warm_start(X, y, lambda_max=100):
    dec = np.round(lambda_max / 50)
    lambda_seq = np.arange(lambda_max, 1, -dec)
    r = len(lambda_seq)
    p = X.shape[1]
    beta = np.zeros(p)
    coef_seq = np.zeros((r, p))
    for k in range(r):
        beta, _ = linear_lasso(X, y, lambda_seq[k], beta)
        coef_seq[k, :] = ## 空白 ##
    return coef_seq

df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
p = X.shape[1]
y = df[:, 0]
coef_seq = warm_start(X, y, 200)
lambda_max = 200; dec = round(lambda_max / 50)
lambda_seq = np.arange(lambda_max, 1, -dec)
plt.ylim(np.min(coef_seq), np.max(coef_seq))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
plt.xlim(0, 200)
plt.ylim(-10, 20)
for j in range(p):
    plt.plot(lambda_seq, coef_seq[:, j])
```

接下来，设置足够大的 $\lambda$ 使得所有初始系数为 0，我们执行坐标下降法。对于每个 $j$，证明当 $\sum_{i=1}^N x_{i,j}^2 = 1$ 且对于所有 $j = 1, \dots, p$，$\sum_{i=1}^N x_{i,j} y_i$ 各不相同时，使得每个变量系数为 0 的最小 $\lambda$ 由 $\lambda = \max_{1 \le j \le p} \left| \frac{1}{N} \sum_{i=1}^N x_{i,j} y_i \right|$ 给出。

11. 记 $X^T X$ 的特征值为 $\gamma_1, \dots, \gamma_p$。利用它们，推导出 $X^T X$ 的逆矩阵不存在的条件。此外，证明 $X^T X + N\lambda I$ 的特征值为 $\gamma_1 + N\lambda, \dots, \gamma_p + N\lambda$。并且，当 $\lambda > 0$ 成立时，证明 $X^T X + N\lambda I$ 总是存在逆矩阵。这里，我们可以使用一个无需证明的事实：半正定矩阵的特征值都是非负的。

12. 设 $\lambda \ge 0$。求使下式最小化的 $\beta$

$$\frac{1}{2N} \|y - X\beta\|_2^2 + \frac{\lambda}{2} \|\beta\|_2^2 := \frac{1}{2N} \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \dots - \beta_p x_{i,p})^2 + \frac{\lambda}{2} \sum_{j=1}^p \beta_j^2 \text{(cf.(1.6))}$$

（岭回归）。

13. 在练习1的 `linear` 函数基础上增加参数 $\lambda \ge 0$，编写一个R程序 `ridge` 来执行练习12的过程。运行该程序，并检查你的结果是否与以下示例匹配。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, [i for i in range(2, 7)]]
y = df[:, 0]
linear(X, y)
```

(array([10.98067026, -6.08852939, 5.4803042, 0.37704431, 5.50047122]), 489.6485969690333)

```python
ridge(X, y)
```

(array([10.98067026, -6.08852939, 5.4803042, 0.37704431, 5.50047122]), 717.96)

```python
ridge(X, y, 200)
```

(array([10.98067026, -6.08852939, 5.4803042, 0.37704431, 5.50047122]), 717.96)

14. 下面的代码按照以下顺序对美国犯罪数据进行分析：在改变 $\lambda$ 值的同时，使用 `ridge` 函数求解系数，并绘制每个系数如何变化的图形。在程序中，将 `lambda_seq` 改为 `log(lambda_seq)`，并将横轴标签从 `lambda` 改为 `log(lambda)`。然后，绘制图形。

```python
1 df = np.loadtxt("crime.txt", delimiter="\t")
2 X = df[:, [i for i in range(2, 7)]]
3 p = X.shape[1]
4 y = df[:, 0]
5 lambda_seq = np.arange(0, 200, 0.1)
6 plt.xlim(0, 100)
7 plt.ylim(-10, 20)
8 plt.xlabel(r"$\lambda$")
9 plt.ylabel(r"$\beta$")
10 plt.title(r"Coefficients for each $\lambda$")
11 labels = ["annual_police_funding", "%_of_people_25_years+_with_4_yrs._of_high_school",
12           "%_of_16--19_year-olds_not_in_highschool_and_not_highschool_graduates",
13           "%_of_people_25_years+_with_at_least_4_years_of_college"]
14 r = len(lambda_seq)
15 beta = np.zeros(p)
16 coef_seq = np.zeros((r, p))
17 for i in range(r):
18     beta, beta_0 = ridge(X, y, lambda_seq[i])
19     coef_seq[i, :] = beta
20 for j in range(p):
21     plt.plot(lambda_seq, coef_seq[:, j], label=labels[j])
22 plt.legend(loc="upper_right")
```

15. 对于给定的 $x_{i,1}, x_{i,2}, y_i \in \mathbb{R} (i = 1, \dots, N)$，使 $S := \sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 最小化的 $\beta_1, \beta_2$ 记为 $\hat{\beta}_1, \hat{\beta}_2$，而 $\hat{\beta}_1 x_{i,1} + \hat{\beta}_2 x_{i,2}$ 记为 $\hat{y}_i, (i = 1, \dots, N)$。

(a) 证明以下两个等式成立。
i $\sum_{i=1}^N x_{i,1}(y_i - \hat{y}_i) = \sum_{i=1}^N x_{i,2}(y_i - \hat{y}_i) = 0$
ii 对于任意 $\beta_1, \beta_2$，
$y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2} = y_i - \hat{y}_i - (\beta_1 - \hat{\beta}_1)x_{i,1} - (\beta_2 - \hat{\beta}_2)x_{i,2}$

此外，对于任意 $\beta_1, \beta_2$，证明量 $\sum_{i=1}^N (y_i - \beta_1 x_{i,1} - \beta_2 x_{i,2})^2$ 可以重写为
$(\beta_1 - \hat{\beta}_1)^2 \sum_{i=1}^N x_{i,1}^2 + 2(\beta_1 - \hat{\beta}_1)(\beta_2 - \hat{\beta}_2) \sum_{i=1}^N x_{i,1}x_{i,2} + (\beta_2 - \hat{\beta}_2)^2 \sum_{i=1}^N x_{i,2}^2 + \sum_{i=1}^N (y_i - \hat{y}_i)^2$ (cf. (1.13))

(b) 假设 $\sum_{i=1}^N x_{i,1}^2 = \sum_{i=1}^N x_{i,2}^2 = 1$，$\sum_{i=1}^N x_{i,1}x_{i,2} = 0$。在通常的最小二乘法中，我们选择 $\beta_1 = \hat{\beta}_1$，$\beta_2 = \hat{\beta}_2$。然而，当存在约束要求 $|\beta_1| + |\beta_2|$ 小于或等于某个值时，我们必须将问题视为从一个以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心、半径尽可能小的圆中选择一个点 $(\beta_1, \beta_2)$，该点必须位于约束的正方形内。固定顶点为 (1, 0), (0, 1), (−1, 0), (0, −1) 的正方形，并固定一个在正方形外的点 $(\hat{\beta}_1, \hat{\beta}_2)$。然后，考虑以 $(\hat{\beta}_1, \hat{\beta}_2)$ 为中心的圆。我们扩大圆（增加其半径）直到它接触到正方形。现在，画出 $(\hat{\beta}_1, \hat{\beta}_2)$ 的范围，使得当圆接触到正方形时，接触点的其中一个坐标为0。

(c) 在 (b) 中，如果将正方形替换为半径为1的圆（圆与圆相切），会发生什么？

16. 一个矩阵 X 由 p 个解释变量组成，每个变量有 N 个样本。如果它有两列在所有 N 个样本中都相等，设 $\lambda > 0$，执行岭回归，并证明这两个向量的估计系数将相等。

提示 注意

$$L = \frac{1}{N} \sum_{i=1}^{N} (y_i - \beta_0 - \sum_{j=1}^{p} x_{i,j} \beta_j)^2 + \lambda \sum_{j=1}^{p} \beta_j^2.$$

分别对 $\beta_k$ 和 $\beta_l$ 求偏导，得到 $-\frac{1}{N} \sum_{i=1}^{N} x_{i,k} (y_i - \beta_0 - \sum_{j=1}^{p} x_{i,j} \beta_j) + \lambda \beta_k$ 和 $-\frac{1}{N} \sum_{i=1}^{N} x_{i,l} (y_i - \beta_0 - \sum_{j=1}^{p} x_{i,j} \beta_j) + \lambda \beta_l$。两者都必须为0。将 $x_{i,k} = x_{i,l}$ 代入每个式子。

17. 我们对 Y 为目标变量，且变量 $X_1, X_2, X_3$ 和 $X_4, X_5, X_6$ 高度相关的情况执行 Lasso 线性回归分析。我们生成 N = 500 组数据，其分布遵循以下关系，然后对 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$ 应用 Lasso 线性回归分析。

$$z_1, z_2, \epsilon, \epsilon_1, \dots, \epsilon_6 \sim N(0, 1)$$
$$\begin{cases} x_j := z_1 + \epsilon_j/5, & j = 1, 2, 3 \\ x_j := z_2 + \epsilon_j/5, & j = 4, 5, 6 \end{cases}$$
$$y := 3z_1 - 1.5z_2 + 2\epsilon.$$

填写下面的空白 (1),(2)。绘制显示每个系数如何随 $\lambda$ 变化的图形。

```python
1 n = 500
2 x = np.zeros((n, 6))
3 z = np.zeros((n, 5))
4 for k in range(2):
5     z[:, k] = np.random.randn(n)
6 y = ## Blank(1) ##
7 for j in range(3):
8     x[:, j] = z[:, 0] + np.random.randn(n) / 5
9 for j in range(3, 6):
10    x[:, j] = z[:, 1] + np.random.randn(n) / 5
11 lambda_seq = np.arange(0.1, 20, 0.1)
12 p = 6
13 r = len(lambda_seq)
14 coef_seq = np.zeros((r, p))
15 cols = ["blue", "red", "green", "yellow", "purple", "orange"]
16 for i in range(r):
17     coef_seq[i, :], _ = ## Blank(2) ##
18 for j in range(p):
19     plt.plot(-np.log(lambda_seq), coef_seq[:, j] + 0.01 * j,
20              c=cols[j], label="X"+str(j+1))
21 plt.xlabel(r"$-\log\_\lambda$")
22 plt.ylabel(r"$\beta$")
23 plt.legend(loc="upper\_left")
24 plt.title("Lasso")
```

18. 不使用通常的 Lasso 或 Ridge，我们寻找使下式最小化的 $\beta_0, \beta$ 值

$$\frac{1}{2N} \|y - \beta_0 - X\beta\|_2^2 + \lambda \left\{ \frac{1-\alpha}{2} \|\beta\|_2^2 + \alpha \|\beta\|_1 \right\} \quad (\text{cf.}(1.14)) \quad (1.17)$$

（我们首先对 $X$，$y$ 数据进行中心化，初始设 $\beta_0 = 0$，之后再恢复其值）。

在 Lasso ($\alpha = 1$) 的情况下，使 (1.14) 最小化的 $\beta_j$ 由 $\hat{\beta}_j = \frac{S_{\lambda}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2}$ 给出；在 Ridge ($\alpha = 0$) 的情况下，由 $\hat{\beta}_j = \frac{\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j}}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda}$ 给出；或者在一般情况下，由

$$\hat{\beta}_j = \frac{S_{\lambda \alpha}(\frac{1}{N} \sum_{i=1}^N r_{i,j} x_{i,j})}{\frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha)} \quad (\text{cf.}(1.15)) \quad (1.18)$$

（弹性网络情况）给出。通过求 (1.17) 关于 $\beta_j$ 的次导数，并依次证明下面的三个等式，来证明 (1.18) 成立。这里，$x_j$ 表示 $X$ 的第 $j$ 列。

i. $0 \in -\frac{1}{N} X^T(y - X\beta) + \lambda(1-\alpha)\beta_j + \lambda\alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$

ii. $0 \in -\frac{1}{N} \sum_{i=1}^N x_{i,j} r_{i,j} + \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j}^2 + \lambda(1-\alpha) \right\} \beta_j + \lambda\alpha \begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$

iii. $\left\{\frac{1}{N} \sum_{i=1}^{N} x_{i, j}^{2}+\lambda(1-\alpha)\right\} \beta=S_{\lambda \alpha}\left(\frac{1}{N} \sum_{i=1}^{N} x_{i, j} r_{i, j}\right)$

此外，修改练习8中的函数 `linear_lasso`，使其默认参数为 alpha = 1，并通过将公式更改为 (1.18) 来推广它。此外，通过除以 $\sqrt{\sum_{i=1}^{N}\left(y_{i}-\bar{y}\right)^{2} / N}$ 来校正 $1-\alpha$ 的值（此归一化存在于 `glmnet` 中）。

19. 构建函数 `elastic_net`，该函数在 `linear_lasso` 中包含弹性网络参数 $\alpha$。

20. 构建函数 `cv_linear_lasso`，通过交叉验证获得最佳 $\lambda$ 值。

## 第2章
广义线性回归

在本章中，我们考虑所谓的广义线性回归，它包括逻辑回归（二元和多元情况）、泊松回归和Cox回归。我们可以将这些问题表述为最大化似然函数，并通过应用牛顿法来求解：对对数似然函数关于待估参数求导，并求解导数值为零的方程。

一般来说，最大似然法的解可能没有有限值，即使应用牛顿法也可能不收敛。然而，如果我们通过Lasso对对数似然函数进行正则化，$\lambda$ 的值越大，收敛的可能性就越大，并且我们可以选择相关变量。

### 2.1 线性回归中Lasso的推广

在第1章中，通过对 $X \in \mathbb{R}^{N \times p}$ 和 $y \in \mathbb{R}^N$ 进行中心化并消除截距 $\beta_0 \in \mathbb{R}$，我们得到使下式最小化的 $\beta$ 值

$$\frac{1}{2N} \|y - X\beta\|^2 + \lambda \|\beta\|_1$$

对于给定的 $\lambda \geq 0$。在本节中，令 $W \in \mathbb{R}^{N \times N}$ 为非负定矩阵，我们得到扩展线性回归的Lasso解。

$$L_0 := \frac{1}{2N} (y - \beta_0 - X\beta)^T W (y - \beta_0 - X\beta) .$$

为此，我们对 $X$ 和 $y$ 的每一列进行中心化，并消除 $\beta_0$。特别是，如果我们对以下进行中心化

$$
\begin{cases}
\bar{X}_k := \frac{\sum_{i=1}^N \sum_{j=1}^N w_{i,j} x_{j,k}}{\sum_{i=1}^N \sum_{j=1}^N w_{i,j}}, & k = 1, \dots, p \\
\bar{y} := \frac{\sum_{i=1}^N \sum_{j=1}^N w_{i,j} y_j}{\sum_{i=1}^N \sum_{j=1}^N w_{i,j}}
\end{cases}
$$

$$
\begin{cases}
x_{i,k} \leftarrow x_{i,k} - \bar{X}_k, & i = 1, \dots, N, \quad k = 1, \dots, p \\
y_i \leftarrow y_i - \bar{y}, & i = 1, \dots, N
\end{cases}
$$

对于 $i = 1, \dots, N$，考虑权重 $W = (w_{i,j})$，我们有 $\sum_{i=1}^N \sum_{j=1}^N w_{i,j} y_j = 0$ 和 $\sum_{i=1}^N \sum_{j=1}^N w_{i,j} x_{i,k} = 0$，这意味着通过将所有行相加得到的方程

$$
\frac{\partial L_0}{\partial \beta_0} = -\frac{1}{N} W(y - \beta_0 - X\beta)
$$

$$
= -\frac{1}{N} \left[ \begin{array}{c}
\sum_{j=1}^N w_{1,j} y_j - \beta_0 \sum_{j=1}^N w_{1,j} - \sum_{j=1}^N w_{1,j} \sum_{k=1}^p x_{j,k} \beta_k \\
\vdots \\
\sum_{j=1}^N w_{N,j} y_j - \beta_0 \sum_{j=1}^N w_{N,j} - \sum_{j=1}^N w_{N,j} \sum_{k=1}^p x_{j,k} \beta_k
\end{array} \right] = \left[ \begin{array}{c}
0 \\
\vdots \\
0
\end{array} \right].
$$

的解

$$
\hat{\beta}_0 = \bar{y} - \sum_{k=1}^p \bar{X}_k \hat{\beta}_k \tag{2.1}
$$

为零。一旦我们得到中心化，我们最小化

$$
L(\beta) := \frac{1}{2N} (y - X\beta)^T W(y - X\beta) + \lambda \|\beta\|_1.
$$

如果我们执行Cholesky分解 $W = M^T M$ 并定义 $V := MX$，$u := My$，我们可以写成

$$
L(\beta) = \frac{1}{2N} \|u - V\beta\|_2^2 + \lambda \|\beta\|_1.
$$

从得到的 $\hat{\beta}$ 和 (2.1)，我们得到 $\hat{\beta}_0$。

我们展示一个实现该过程的示例Python程序如下。

```python
def W_linear_lasso(X, y, W, lam=0):
    n, p = X.shape
    X_bar = np.zeros(p)
    for k in range(p):
        X_bar[k] = np.sum(np.dot(W, X[:, k])) / np.sum(W)
        X[:, k] = X[:, k] - X_bar[k]
    y_bar = np.sum(np.dot(W, y)) / np.sum(W)
    y = y - y_bar
    L = np.linalg.cholesky(W)  #
    # L = np.sqrt(W)
    u = np.dot(L, y)
    V = np.dot(L, X)
    beta, beta_0 = linear_lasso(V, u, lam)
    beta_0 = y_bar - np.dot(X_bar, beta)
    return beta_0, beta
```

输入到函数 W.linear.lasso 的矩阵 X 有 $p$ 列，对应于变量的数量。函数的输出不是列表，而是一个长度为 $p + 1$ 的向量，按顺序包含截距和斜率。

Cholesky分解对于大小为 $N$ 的矩阵需要 $O(N^3)$ 的执行时间，并且当 $N$ 太大时会发生错误。然而，在本章讨论的问题中，矩阵 $W$ 是对角矩阵，其对角元素为正。在这些情况下，我们可以将 $L = \text{chol}(W)$ 替换为 $L = \text{diag}(\text{sqrt}(W))$。此外，因为我们考虑的是稀疏情况，我们可以假设 $N$ 相对于 $p$ 不是很大。

### 2.2 二元值的逻辑回归

令 $Y$ 为一个取值于 $\{0, 1\}$ 的随机变量。我们假设对于每个 $x \in \mathbb{R}^p$（行向量），存在 $\beta_0 \in \mathbb{R}$ 和 $\beta = [\beta_1, \ldots, \beta_p] \in \mathbb{R}^p$，使得概率 $P(Y = 1 \mid x)$ 满足

$$\log \frac{P(Y = 1 \mid x)}{P(Y = 0 \mid x)} = \beta_0 + x\beta \qquad (2.2)$$

（逻辑回归）。那么，我们可以将 (2.2) 写成

$$P(Y = 1 \mid x) = \frac{\exp(\beta_0 + x\beta)}{1 + \exp(\beta_0 + x\beta)} . \qquad (2.3)$$

**示例 11** 令 $p = 1$ 且 $\beta_0 = 0$。我们展示由 (2.3) 右侧给出的分布形状，其中 $\beta \in \mathbb{R}$ 取不同值。$\beta > 0$ 的值越大，$P(Y = 1 \mid x)$ 在 $x = 0$ 处从几乎零增长到几乎一的速度就越快。我们在图 2.1 中显示这些曲线。

图 2.1 示例 11 的执行。设置 $\beta_0 = 0$，绘制当 $\beta > 0$ 变化时 (2.3) 的曲线

## 逻辑曲线

![](img/b3e5497dae0cef2e187245150cf9b652_50_0.png)

```python
def f(x):
    return np.exp(beta_0 + np.dot(beta, x)) / (1 + np.exp(beta_0 + np.dot(beta, x)))
```

```python
beta_0 = 0
beta_seq = np.array([0, 0.2, 0.5, 1, 2, 10])
m = len(beta_seq)
x = np.arange(-10, 10)
for i in range(m):
    beta = beta_seq[i]
    plt.plot(x, f(x), label=beta_seq[i])
plt.title("Logistic$_{\sqcup}$Curve")
plt.xlabel("$x$")
plt.ylabel("$P(Y=1|x)$")
plt.legend()
```

另一方面，如果我们改变变量 $Y$ 为 $Y \rightarrow 2Y - 1$，使得 $Y$ 取值于 $\{-1, 1\}$，那么分布可以表示为

$$P(Y = y \mid x) = \frac{1}{1 + \exp\{-y(\beta_0 + x\beta)\}} \quad (2.4)$$

特别地，如果 (2.2) 中 $x \in \mathbb{R}^p$ 和 $Y \in \{-1, 1\}$ 的实现值为 $(x_i, y_i)$，$i = 1, \ldots, N$，那么似然函数由 $\prod_{i=1}^N \frac{1}{1 + e^{-y_i(\beta_0 + x_i\beta)}}$ 给出，这是 $P(Y = 1 \mid x_i) = \frac{e^{\beta_0 + x_i\beta}}{1 + e^{\beta_0 + x_i\beta}} = \frac{1}{1 + e^{-(\beta_0 + x_i\beta)}}$ 和 $P(Y = -1 \mid x_i) = \frac{1}{1 + e^{\beta_0 + x_i\beta}}$ 对于 $i = 1, \ldots, N$ 的乘积。

### 2.2 二元值的逻辑回归

为简单起见，在下文中，我们将最大化似然函数等同于最小化负对数似然函数 $L$。

$$L := \frac{1}{N} \sum_{i=1}^{N} \log(1 + \exp\{-y_i(\beta_0 + x_i \beta)\}) .$$

令 $v_i := \exp\{-y_i(\beta_0 + x_i \beta)\}$ 对于 $i = 1, \dots, N$，以及

$$u := \begin{bmatrix} \frac{y_1 v_1}{1 + v_1} \\ \vdots \\ \frac{y_N v_N}{1 + v_N} \end{bmatrix} .$$

那么，向量 $\nabla L \in \mathbb{R}^{p+1}$ 的第 $j$ 个元素是 $\frac{\partial L}{\partial \beta_j}$，$j = 0, 1, \dots, p)$，可以表示为 $\nabla L = -\frac{1}{N} X^T u$。事实上，我们观察到 $\frac{\partial L}{\partial \beta_j} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} y_i \frac{v_i}{1 + v_i}$，$j = 0, 1, \dots, p$。如果我们令

$$W = \begin{bmatrix} \frac{v_1}{(1 + v_1)^2} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \frac{v_N}{(1 + v_N)^2} \end{bmatrix}$$

为对称矩阵

那么矩阵 $\nabla^2 L$ 的 $(j, k)$ 个元素是 $\frac{\partial^2 L}{\partial \beta_j \partial \beta_k}$，$j, k = 0, 1, \dots, p$，可以表示为 $\nabla^2 L = \frac{1}{N} X^T W X$。事实上，我们有

$$\frac{\partial^2 L}{\partial \beta_j \partial \beta_k} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} y_i \frac{\partial v_i}{\partial \beta_k} \frac{1}{1 + v_i} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} y_i (-y_i x_{i,k}) \frac{v_i}{(1 + v_i)^2}$$

$$= \frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,k} \frac{v_i}{(1 + v_i)^2} \quad (j, k = 0, 1, \dots, p) ,$$

其中 $y_i^2 = 1$。

接下来，为了获得最大化似然函数的逻辑回归系数，我们给出 $(\beta_0, \beta)$ 的初始值，并反复应用牛顿法的更新

$$\begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \leftarrow \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - \{\nabla^2 L(\beta_0, \beta)\}^{-1} \nabla L(\beta_0, \beta)$$

以获得解 $\nabla L(\beta_0, \beta) = 0$。

若令 $z = X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + W^{-1}u$，则有

$$\begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - \{\nabla^2 L(\beta_0, \beta)\}^{-1}\nabla L(\beta_0, \beta) = \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + (X^T W X)^{-1}X^T u$$
$$= (X^T W X)^{-1}X^T W (X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} + W^{-1}u) = (X^T W X)^{-1}X^T W z, \quad (2.7)$$

这意味着我们只需重复执行以下步骤：

1.  从 $\beta_0, \beta$ 得到 $W, z$
2.  从 $W, z$ 得到 $\beta_0, \beta$

**示例 12** 我们按照上述过程执行最大似然解。

```python
# Data Generation
N = 100
p = 2
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p+1)
y = np.zeros(N)
s = np.dot(X, beta)
prob = 1 / (1 + np.exp(s))
for i in range(N):
    if np.random.rand(1) > prob[i]:
        y[i] = 1
    else:
        y[i] = -1
beta
```

```
array([-0.81079152, -1.47218155, -0.83982509])
```

```python
# Maximum Likelihood
beta = np.inf
gamma = np.random.randn(p + 1)
while np.sum((beta - gamma) ** 2) > 0.001:
    beta = gamma.copy()
    s = np.dot(X, beta)
    v = np.exp(-s * y)
    u = y * v / (1 + v)
    w = v / (1 + v)**2
    z = s + u / w
    W = np.diag(w)
    gamma = np.dot(np.linalg.inv(X.T @ W @ X), np.dot(X.T @ W, z))
    print(gamma)
beta  # True value that we want to estimate
```

```
[-1.12324225 -0.85771748 -0.36066433]
[-0.80611951 -1.44915024 -0.29276421]
[-0.82491224 -1.55607692 -0.34673332]
[-0.8264095  -1.56222086 -0.34933877]
array([-0.82491224, -1.55607692, -0.34673332])
```

## 2.2 二值逻辑回归

尽管最大似然法可以估计 $\beta_0, \beta$ 的值，但当 $p$ 相对于 $N$ 较大时，估计值 $\hat{\beta}_0, \hat{\beta}$ 的绝对值可能会趋于无穷大。更糟糕的是，$p$ 值越大，该过程越可能发散。例如，假设 $X$ 的秩为 $N$ 且 $N < p$。那么，对于任意 $\alpha_1, \dots, \alpha_N > 0$，都存在 $(\beta_0, \beta) \in \mathbb{R}^{p+1}$ 使得 $y_i(\beta_0 + x_i\beta) = \alpha_i > 0$ ($i = 1, \dots, N$)。如果我们把 $\beta_0, \beta$ 乘以二，似然值会严格增加。一般来说，$p$ 值越大，这种现象就越常见。

本节考虑应用 Lasso 来获得一个合理的解，尽管它并不最大化似然。主要思想是当 $p$ 较大时，将几乎为零的系数视为零，以选择相关变量。为此，我们在 (2.5) 中添加一个正则化项：

$$L := \frac{1}{N} \sum_{i=1}^N \log(1 + \exp\{-y_i(\beta_0 + x_i\beta)\}) + \lambda \|\beta\|_1 \qquad (2.8)$$

并扩展牛顿法如下。我们注意到 (2.7) 是使下式最小化的 $\beta$

$$\frac{1}{2N} (z - X\beta)^T W(z - X\beta) . \qquad (2.9)$$

事实上，我们观察到

$$\nabla \left\{ \frac{1}{2} \left( z - X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \right)^T W \left( z - X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} \right) \right\} = X^T W X \begin{bmatrix} \beta_0 \\ \beta \end{bmatrix} - X^T W z .$$

在对第 2.1 节引入的 $X$、$y$ 进行中心化后，我们最小化

$$\frac{1}{2N} (z - X\beta)^T W(z - X\beta) + \lambda \|\beta\|_1 , \qquad (2.10)$$

其中第 2.1 节中的 $M$ 是一个对角矩阵，其对角元素为 $\sqrt{w_i}$，$i = 1, \dots, N$。换句话说，我们只需重复执行以下步骤：

1.  从 $\beta_0, \beta$ 得到 $W$, $z$
2.  从 $W$, $z$ 得到使 (2.10) 最小化的 $\beta_0, \beta$

（代理牛顿法）。使用第 2.1 节中的函数 W.1linear.1asso，我们只需在示例 12 的程序中更新如下，其中我们假设 $X$ 的最左列由 $N$ 个 1 组成，且 $X$ 包含 $p + 1$ 列。

```python
def logistic_lasso(X, y, lam):
    p = X.shape[1]  # The # of columns of X
    beta = np.inf
    gamma = np.random.randn(p)
    while np.sum((beta - gamma)**2) > 0.001:
        beta = gamma.copy()
        s = np.dot(X, beta)
        v = np.exp(-s * y)
        u = y * v / (1 + v)
        w = v / (1 + v)**2
        z = s + u / w
        W = np.diag(w)
        gamma_0, gamma_1 = W_linear_lasso(X[:, range(1, p)], z, W, lam=lam)
        gamma = np.block([gamma_0, gamma_1]).copy()
        print(gamma)
    return gamma
```

**示例 13** 生成数据，我们检验函数 logistic_lasso 的行为。

```python
N = 100
p = 2
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p + 1)
print("beta="); print(beta)
y = np.ones(N)
s = np.dot(X, beta)
prob = 1 / (1 + np.exp(s))
for i in range(N):
    if np.random.rand(1) > prob[i]:
        y[i] = 1
    else:
        y[i] = -1
logistic_lasso(X, y, 0)
```

```
beta =
[-0.74451699 -1.40996626  0.72926292]
[-0.66662151 -1.23002776  0.74550222]
[-0.79256796 -1.26486596  0.99343505]
[-0.80749642 -1.28328022  1.02360588]
[-0.80782486 -1.28383105  1.0241864 ]
array([-0.80782486, -1.28383105,  1.0241864 ])
```

```python
logistic_lasso(X, y, 0.1)
```

```
[-0.58006802 -0.73272669  0.55364352]
[-0.63901795 -0.84193378  0.61518347]
[-0.64743703 -0.86011847  0.6259664 ]
array([-0.64743703, -0.86011847,  0.6259664 ])
```

```python
logistic_lasso(X, y, 0.2)
```

```
[-0.73352188  0.          2.47938777]
[-0.07004071 -1.00192829 -0.65714631]
[-0.65983552 -0.19937181  0.89707531]
[-0.46344351 -0.55417572  0.1973774 ]
[-0.53717144 -0.51514945  0.28751053]
[-0.53754742 -0.51518541  0.29365835]
array([-0.53754742, -0.51518541,  0.29365835])
```

**示例 14** 通过逻辑回归估计参数后，我们对遵循相同分布的每个新数据点进行分类。我们根据估计的 $\beta$ 计算指数，并判断该指数是否为正 (2.2)。

```python
def table_count(m, u, v):
    n = u.shape[0]
    count = np.zeros([m, m])
    for i in range(n):
        count[int(u[i]), int(v[i])] += 1
    return(count)
```

```python
# Data Generation
N = 100
p = 2
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p+1)
y = np.zeros(N)
s = np.dot(X, beta)
prob = 1 / (1 + np.exp(s))
for i in range(N):
    if np.random.rand(1) > prob[i]:
        y[i] = 1
    else:
        y[i] = -1
print(beta)
# Parameter Estimation
beta_est = logistic_lasso(X, y, 0.1)
# Classification
for i in range(N):
    if np.random.rand(1) > prob[i]:
        y[i] = 1
    else:
        y[i] = int(-1)
z = np.sign(np.dot(X, beta_est))  # +1 and -1 when Exponent is positive and negative
table_count(2, (y+1)/2, (z+1)/2)
```

```
[ 0.31899217 -1.36202397 -0.61280765]
[ 0.56703041 -1.26748288 -0.       ]
[ 0.57475899 -1.27135914 -0.19724678]
[ 0.57967281 -1.28529588 -0.20215297]
array([[19., 21.],
       [ 8., 52.]])
```

请注意，y 和 z 分别是正确答案和预测值。在本例中，我们以 90% 的精度预测了正确答案。

截至 2021 年，Python 版的 glmnet 尚不适用于 Windows。glmnet 无法在 Google Colaboratory 上运行。但是，对于 Linux (Cent OS)，我们可以按如下方式安装：

```
git clone https://github.com/bbalasub1/glmnet_python.git
cd glmnet_python
python setup.py install
```

详情请参见以下链接。

https://glmnet-python.readthedocs.io/_/downloads/en/latest/pdf/

在本章后续内容中，我们在 Linux 环境上执行 glmnet。另一方面，用于线性回归的函数 glmnet 也可用于逻辑回归 [11]。

**示例 15** 以下程序分析了 breastcancer 数据集，该数据集包含 250 个样本（58 个病例和 192 个对照表达数据点），涉及 1,001 个变量：1,000 个基因（X：协变量）和乳腺癌的病例/对照（Y：响应）。

```python
# Linux (not available for Windows, Google Colaboratory)
import numpy as np
import matplotlib.pyplot as plt
import glmnet_python
from glmnet import glmnet
import sys
from cvglmnet import cvglmnet
from cvglmnetCoef import cvglmnetCoef
from cvglmnetPlot import cvglmnetPlot
```

## 2.2 二值逻辑回归

```python
# 将 "breastcancer.csv" 放在 Linux 系统的某个文件夹中。
x = np.loadtxt("breastcancer.csv", delimiter=",", skiprows=1, usecols=range(1000))
y = np.loadtxt("breastcancer.csv", delimiter=",", skiprows=1, dtype="unicode", usecols=1000)
n = len(y)
yy = np.ones(n)
for i in range(n):
    if y[i] == "control":
        yy[i] = 1
    else:
        yy[i] = -1
fit1 = cvglmnet(x=x.copy(), y=yy.copy(), ptype="deviance", family="binomial")
fit2 = cvglmnet(x=x.copy(), y=yy.copy(), ptype="class", family="binomial")
beta = cvglmnetCoef(fit1)
np.sum(beta != 0)
```

```python
# 绘制交叉验证图。
fig = plt.figure()
cvglmnetPlot(fit1)
fig.savefig("img1.png")
fig2 = plt.figure()
cvglmnetPlot(fit2)
fig2.savefig("img2.png")
# 注意 "img1.png" 和 "img2.png" 已在 Linux 机器的文件夹中生成
```

我们评估每个 $\lambda$ 的交叉验证值，并将这些点连接成图（图 2.2）。选项 cv.glmnet（默认）基于二值偏差评估交叉验证：

$$-2 \sum_{i:y_i=1} \log(1+\exp\{-(\hat{\beta}_0 + x_i\hat{\beta})\}) - 2 \sum_{i:y_i=-1} \log(1+\exp\{\hat{\beta}_0 + x_i\hat{\beta}\})$$

![](img/b3e5497dae0cef2e187245150cf9b652_57_0.png)

[11]，其中 $\hat{\beta}$ 是从训练数据 $(x_1, y_1), \dots, (x_m, y_m)$ 得到的估计，我们通过多次交换训练和测试数据来评估交叉验证。如果我们指定选项 ptype = "class"，则基于错误概率评估交叉验证。

使用 glmnet，我们得到一组相关基因，其系数对于给出最佳性能的 $\lambda$ 是非零的。合适的 log $\lambda$ 似乎在 $-4$ 和 $-3$ 之间。设定 $\lambda = 0.03$，我们执行该过程。

### 2.3 多值逻辑回归

当协变量取 $K \geq 2$ 个值而非两个时，与逻辑曲线相关的概率被推广为

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x\beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x\beta^{(l)}}} \quad (k = 1, \dots, K). \tag{2.11}$$

到目前为止，我们将 $\beta \in \mathbb{R}^p$ 视为列向量。在本节中，我们将 $\beta \in \mathbb{R}^{p \times K}$ 视为矩阵，$\beta_j = [\beta_{j,1}, \dots, \beta_{j,K}] \in \mathbb{R}^K$ 视为行向量，$\beta^{(k)} = [\beta_{1,k}, \dots, \beta_{p,k}] \in \mathbb{R}^p$ 视为列向量。给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{1, \dots, K\}$，我们可以评估负对数似然

$$L := -\frac{1}{N} \sum_{i=1}^N \sum_{h=1}^K I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i\beta^{(h)}\}}{\sum_{l=1}^K \exp\{\beta_{0,l} + x_i\beta^{(l)}\}}.$$

类似于二值逻辑回归，我们计算 $\nabla L$ 和 $\nabla^2 L$。

**命题 1** *$L$ 的微分由列向量给出*

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^N x_{i,j} \{I(y_i = k) - \pi_{k,i}\},$$

其中

$$\pi_{k,i} := \frac{\exp(\beta_{0,k} + x_i\beta^{(k)})}{\sum_{l=1}^K \exp(\beta_{0,l} + x_i\beta^{(l)})}.$$

证明见附录。

**命题 2** *$L$ 的二阶微分由矩阵给出*

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \frac{1}{N} \sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'}$$

其中 $w_{i,k,k'}$ 定义为

$$w_{i,k,k'} := \begin{cases} \pi_{i,k}(1 - \pi_{i,k}), & k' = k \\ -\pi_{i,k}\pi_{i,k'}, & k' \neq k \end{cases} \quad (2.12)$$

证明见附录。

**命题 3** (Gershgorin) 设 $A = (a_{i,j}) \in \mathbb{R}^{n \times n}$ 是一个对称矩阵。如果对于所有 $i = 1, \dots, n$，有 $a_{i,i} \geq \sum_{j \neq i} |a_{i,j}|$，则 $A$ 是非负定的。

证明见附录。

**命题 4** $L$ 是凸函数。

**证明** $W_i = (w_{i,k,k'}) \in \mathbb{R}^{K \times K}$ 是非负定的。事实上，由命题 2，我们有

$$w_{i,k,k} = \pi_{i,k}(1 - \pi_{i,k}) = \pi_{i,k} \sum_{k' \neq k} \pi_{i,k'} = \sum_{k' \neq k} |w_{i,k,k'}|$$

对于所有 $k = 1, \dots, K$，命题 3 的条件得到满足。因此，对于任意 $\gamma = (\gamma_{j,k}) \in \mathbb{R}^{p \times K}$，我们有

$$\sum_{j=1}^p \sum_{k=1}^K \sum_{j'=1}^p \sum_{k'=1}^K \gamma_{j,k} \frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} \gamma_{j',k'}$$
$$= \sum_{j=1}^p \sum_{k=1}^K \sum_{j'=1}^p \sum_{k'=1}^K \gamma_{j,k} \left\{ \frac{1}{N} \sum_{i=1}^N x_{i,j} w_{i,k,k'} x_{i,j'} \right\} \gamma_{j',k'}$$
$$= \frac{1}{N} \sum_{i=1}^N \sum_{k=1}^K \sum_{k'=1}^K \left( \sum_{j=1}^p x_{i,j} \gamma_{j,k} \right) w_{i,k,k'} \left( \sum_{j'=1}^p x_{i,j'} \gamma_{j',k'} \right) \geq 0 \,,$$

且 $L$ 是凸函数。$\square$

根据与上一节类似的讨论，我们得到最小化以下目标的算法：

$$L := -\frac{1}{N} \sum_{i=1}^N \sum_{h=1}^K I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i \beta^{(h)}\}}{\sum_{l=1}^K \exp\{\beta_{0,l} + x_i \beta^{(l)}\}} + \lambda \sum_{k=1}^K \sum_{j=1}^p \|\beta_{j,k}\|_1 \, . \quad (2.13)$$

(2.8) 中的第二项被推广为

$$\lambda \sum_{k=1}^K \|\beta_k\|_1 = \lambda \sum_{k=1}^K \sum_{j=1}^p |\beta_{j,k}| \, .$$

由于计算相当复杂，我们通常近似泰勒展开，使得 $\nabla^2 L$ 的非对角元素在 $k' \neq k$ 时为零。因为目标函数是凸的，所以收敛性没有问题。

我们注意到，即使我们从分子和分母的所有指数中减去 $\gamma_0 + x\gamma$（对于任意 $\gamma_0 \in \mathbb{R}, \gamma \in \mathbb{R}^P$），(2.11) 的值也不会改变。因此，即使我们用 $\beta_{0,k} - \gamma_0 + x(\beta^{(k)} - \gamma)$ 替换 $\beta_{0,k} + x\beta^{(k)}$，(2.13) 的第一项也不会改变。然而，第二项会改变。使 $\gamma = (\gamma_1, \dots, \gamma_p), \sum_{k=1}^K |\beta_{j,k} - \gamma_j|$ 最小化的 $\gamma_j$ 是 $\beta_{j,1}, \dots, \beta_{j,K}$ 的中位数。

**命题 5** *对于有限长度的有序序列 $a_1 \le \cdots \le a_n$，当 $n = 2m + 1$ 时，$x = a_{m+1}$ 使 $f(x) = \sum_{i=1}^n |x - a_i|$ 最小；当 $n = 2m$ 时，$x = (a_m + a_{m+1})/2$ 使 $f(x)$ 最小。因此，$a_1, \dots, a_n$ 的中位数使函数 $f$ 最小化。*

证明见附录。

通过最小化 (2.13)，条件得到满足（选择中位数）。

基于以上讨论，我们执行以下算法，其中 logistic_lasso 中的变量 v 遍历 $k = 1, \dots, K$。

```python
def multi_lasso(X, y, lam):
    n, p = X.shape
    K = len(set(y))
    beta = np.ones((K, p))
    gamma = np.zeros((K, p))
    while np.linalg.norm(beta - gamma, 2) > 0.1:
        gamma = beta.copy()
        for k in range(K):
            r = 0
            for h in range(K):
                if (k != h):
                    r = r + np.exp(np.dot(X, beta[h, :]))
            v = np.exp(np.dot(X, beta[k, :])) / r
            u = (y == k) - v / (1 + v)
            w = v / (1 + v) ** 2
            z = np.dot(X, beta[k, :]) + u / w
            beta_0, beta_1 = W_linear_lasso(X[:, range(1, p)], z, np.diag(w), lam=lam)
            beta[k, :] = np.block([beta_0, beta_1]).copy()
    for j in range(p):
        med = np.median(beta[:, j])
        for h in range(K):
            beta[h, j] = beta[h, j] - med
    return beta
```

然而，$\beta_{0,k}$ 的值不是唯一的。在 glmnet 包中，为了保持唯一性，$\beta_{0,k}, k = 1, \dots, K$ 的值被确定为满足 $\sum_{k=1}^K \beta_{0,k} = 0$ [11]。当我们得到 $\beta_{0,1}, \dots, \beta_{0,K}$ 后，我们从中减去它们的算术平均值。

**示例 16** *(Fisher's Iris) 使用函数 multi_lasso，我们将多值逻辑回归应用于 Fisher's Iris 数据集，得到最大似然估计 $\hat{\beta} \in \mathbb{R}^{P \times K}$ 和预测值 $X\hat{\beta}$。我们发现所有 $\hat{\beta}_{2,k}$ 都为零，这是因为对于每个 $j$，$\beta_{j,k}$ 的中位数恰好是零，因此对于只有一个 $k$ 使得 $\beta_{j,k}$ 是中位数的情况，$\beta_{j,k} = 0$。结果是，对于前五十行、中间五十行和最后五十行，“1”、“2”和“3”分别具有最大的 $X\hat{\beta}$ 值。*

### 2.4 泊松回归

假设存在 $\mu > 0$，使得一个取值为非负整数的随机变量 $Y$ 的分布为

$$P(Y = k) = \frac{\mu^k}{k!} e^{-\mu} \quad (k = 0, 1, 2, \dots) \tag{2.14}$$

（泊松分布）。可以验证 $\mu$ 与 $Y$ 的均值一致。此后，我们假设 $\mu$ 依赖于 $x \in \mathbb{R}^p$，并且可以表示为

$$\mu(x) = E[Y \mid X = x] = e^{\beta_0 + x\beta} \quad (x \in \mathbb{R}^p).$$

给定观测值 $(x_1, y_1), \dots, (x_N, y_N)$，似然函数为

$$\prod_{i=1}^N \frac{\mu_i^{y_i}}{y_i!} e^{-\mu_i} \qquad (2.15)$$

其中 $\mu_i := \mu(x_i) = e^{\beta_0 + x_i\beta}$。我们考虑在估计参数 $\beta_0, \beta$ 时应用 Lasso：最小化负对数似然

$$L(\beta_0, \beta) := -\frac{1}{N} \sum_{i=1}^N \{y_i(\beta_0 + x_i\beta) - e^{\beta_0 + x_i\beta}\}$$

并加上正则化项：

$$L(\beta_0, \beta) + \lambda \|\beta\|_1. \qquad (2.16)$$

与逻辑回归类似，如果我们记 $\nabla L = -\frac{1}{N} X^T u$ 和 $\nabla^2 L = X^T W X$，则有

$$u = \begin{bmatrix} y_1 - e^{\beta_0 + x_1\beta} \\ \vdots \\ y_N - e^{\beta_0 + x_N\beta} \end{bmatrix}$$

以及

$$W = \begin{bmatrix} e^{\beta_0 + x_1\beta} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & e^{\beta_0 + x_N\beta} \end{bmatrix}.$$

例如，我们可以按如下方式构建算法。

```python
def poisson_lasso(X, y, lam):
    p = X.shape[1]   # p counts the column of all ones
    beta = np.random.randn(p)
    gamma = np.random.randn(p)
    while np.sum((beta - gamma)**2) > 0.0001:
        beta = gamma
        s = np.dot(X, beta)
        w = np.exp(s)
        u = y - w
        z = s + u / w
        gamma_0, gamma_1 = W_linear_lasso(X[:, range(1, p)], z, np.diag(w), lam)
        gamma = np.block([gamma_0, gamma_1]).copy()
        print(gamma)
    return gamma
```

示例 18 我们使用人工数据检验了稀疏泊松回归。

```python
N = 100    # In case lambda is too small, the ML estimate cannot be obtained
p = 3
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p + 1)
s = np.dot(X, beta)
y = np.random.poisson(lam=np.exp(s))
print(beta)
```

```python
poisson_lasso(X, y, 2)
```

```
[ 3.12183094 -0.54257015 -0.26485385  0.84111825]
[ 3.06153241 -0.19837984 -0.          0.21303604]
[ 2.56383389 -0.          -0.          0.         ]
[ 2.25075354 -0.          -0.          0.         ]
[ 2.19020644 -0.          -0.          0.         ]
[ 2.18789952 -0.01555931 -0.          0.         ]
[ 2.18777851 -0.01567294 -0.          0.         ]
array([ 2.18777851, -0.01567294, -0.        ,  0.        ])
```

本书中构建的函数 `poisson_lasso` 执行需要较长时间。在商业应用中，我们可能希望使用 Linux 环境下的函数 `glmnet(X, y, family = "poisson")` [11]。

示例 19 我们从一支日本职业棒球队的数据（包含 9 个项目：安打、本垒打、打点、盗垒、四坏球、触身球、三振、牺牲打和被三振）中，探究了哪些项目与本垒打相关，其中本垒打的频率被假设服从泊松分布。我们得出结论：在最优 $\lambda$ 值下，本垒打的数量受安打数的影响很大，并与盗垒数和触身球数有轻微关联。

```python
# run on Linux (not on Windows, Google Colaboratory)
import numpy as np
import matplotlib.pyplot as plt
import glmnet_python
from glmnet import glmnet
import sys
from cvglmnet import cvglmnet
from cvglmnetCoef import cvglmnetCoef
from cvglmnetPlot import cvglmnetPlot

df = np.loadtxt("giants_2019.txt", delimiter="\t")
index = list(set(range(9)) - {1, 2})
X = np.array(df[:, index])
y = np.array(df[:, 1])
cvfit = cvglmnet(x=X.copy(), y=y.copy(), family="poisson")
cvglmnetCoef(cvfit)
```

```
array([[1.25767815],
       [0.00358497],
       [0.        ],
       [0.0156667 ],
       [0.        ],
       [0.        ],
       [0.        ],
       [0.        ]]))
```

### 2.5 生存分析

在本节中，我们考虑生存分析。问题设定与我们迄今为止考虑的类似：从 $N$ 个响应和 $p$ 个协变量值的元组中，寻找协变量与响应之间的关系。对于生存分析，我们不仅假设响应 $Y$（生存时间）取正值 $y$，还允许响应取 $Y \geq y$ 的形式。如果个体死亡，则获得确切的生存时间。然而，如果调查在死亡时间之前终止（例如个体转院等），我们认为生存时间已超过该时间。为了区分这两种情况，对于后者，我们添加符号 +。我们考虑后者情况的原因是为了利用样本：即使调查在死亡时间之前终止，部分数据仍可用于估计生存分析。

我们基于历史数据估计协变量系数，并预测未来个体的生存时间。如果我们将 Lasso 应用于该问题，我们可以确定哪些协变量解释了生存情况。

示例 20 从肾脏数据集中，我们希望估计肾脏生存时间。协变量的含义列于表 2.1。符号 `status = 0` 表示调查在死亡前终止，意味着响应值大于 `time`。另一方面，`status = 1` 表示死亡，意味着协变量值等于 `time`。最右侧的四个是协变量。

如果执行以下代码，`status=0` 的时间后将跟随符号“+”。在生存时间分析中，时间通常以这种方式显示。

```python
import pandas as pd
df = pd.read_csv("kidney.csv")
df.drop(df.columns[0], axis=1, inplace=True)
df
```

```
   id  time  status  age  sex disease  frail
0   1     8       1   28    1   Other    2.3
1   1    16       1   28    1   Other    2.3
2   2    23       1   48    2      GN    1.9
3   2    13       0   48    2      GN    1.9
4   3    22       1   32    1   Other    1.2
.. ...   ...     ...  ...  ...     ...    ...
71 36    16       0   42    2   Other    0.7
72 37     6       0   52    2     PKD    2.1
73 37    78       1   52    2     PKD    2.1
74 38    63       1   60    1     PKD    1.2
75 38     8       0   60    1     PKD    1.2

[76 rows x 7 columns]
```

表 2.1 肾脏数据集中变量的含义

| 列 | 变量 | 含义 |
| :--- | :--- | :--- |
| 1 | id | 患者 ID |
| 2 | time | 时间 |
| 3 | status | 0：调查终止，1：死亡 |
| 4 | age | 年龄 |
| 5 | sex | 性别（男性：1，女性：2） |
| 6 | disease | 0：GN，1：AN，2：PKD，3：其他 |
| 7 | frail | 虚弱程度估计 |

### 2.5 生存分析

```python
def Surv(y, delta):
    n = len(y)
    z = []
    for i in range(n):
        if delta[i] == 0:
            z.append(str(y[i]) + "+")
        else:
            z.append(str(y[i]))
    return z
```

```python
y = df["time"]
delta = df["status"]
print(Surv(y, delta))
```

['8', '16', '23', '13+', '22', '28', '447', '318', '30', '12', '24', '245', '7', '9', '511', '30', '53', '196', '15', '154', '7', '333', '141', '8+', '96', '38', '149+', '70+', '536', '25+', '17', '4+', '185', '177', '292', '114', '22+', '159+', '15', '108+', '152', '562', '402', '24+', '13', '66', '39', '46+', '12', '40', '113+', '201', '132', '156', '34', '30', '2', '25', '130', '26', '27', '58', '5+', '43', '152', '30', '190', '5+', '119', '8', '54+', '16+', '6+', '78', '63', '8+']

如最后一组数据所示，由于调查终止，如果生存时间较长，则在时间后会跟随符号 +。

现在，我们考虑生存分析（Cox模型）的理论框架。我们用 $P(t < Y < t + \delta \mid Y \ge t)$ 表示个体在时间 $t$ 存活（$Y \ge t$）的条件下，从时间 $t$ 存活到 $t + \delta$（$t < Y < t + \delta$）的概率。我们用 $S(t)$ 表示生存时间 $T$ 至少为 $t$（个体在时间 $t$ 存活）的概率（生存函数）。在生存分析中，我们定义函数为

$$h(t) := \lim_{\delta \to 0} \frac{P(t < Y < t + \delta \mid Y \ge t)}{\delta}$$

或等价地定义为

$$h(t) = -\frac{S'(t)}{S(t)}$$

（风险函数）。我们将函数 $h$ 表示为不依赖于协变量 $x \in \mathbb{R}^p$（行向量）的 $h_0(t)$ 与 $\exp(x\beta)$ 的乘积：

$$h(t) = h_0(t) \exp(x\beta)$$

其中 $\beta \in \mathbb{R}^p$ 的值未知，需要估计。特别地，我们认为截距 $\beta_0$ 包含在 $h_0(t)$ 中，并假设 $\beta_0 = 0$。

图 2.4 每种肾脏疾病的 Kaplan-Meier 曲线

![](img/b3e5497dae0cef2e187245150cf9b652_68_0.png)

给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}_{\ge 0}$，我们估计使 $h(t)$ 的似然最大化的 $\beta \in \mathbb{R}^p$，其中函数 $h_0(t)$ 未被使用，因为它不依赖于 $\beta$。如果 $p$ 很大，即在稀疏情况下，类似于广义线性回归，我们可以应用 L1 正则化。

生存分析的主要问题是识别决定生存时间的协变量。

**例 21** 从肾脏数据集中，我们绘制了图 2.4 中疾病 AN、GN 和 PKD 随时间推移的生存率。该图是阶梯状的，因为我们从数据中进行了估计。我们稍后将展示如何获得此图。

```python
from lifelines import KaplanMeierFitter
kmf = KaplanMeierFitter()
ax = None
for name, group in df.groupby("disease"):
    kmf.fit(group["time"], event_observed=group["status"],
            label="Kidney Disease: " + str(name))
    if ax is None:
        ax = kmf.plot()
    else:
        ax = kmf.plot(ax=ax)
plt.title("Kaplan-Meier Curve")
plt.show()
```

请注意，例 21 中的变量 time 取的是死亡和调查终止前的生存时间。如果我们移除调查终止前的时间，那么用于估计的样本数量会减少。但是，如果我们遵循下面的估计过程，我们可以利用调查终止前的数据。

如果没有调查终止，那么我们从 $N$ 个死亡时间 $t_1 \le t_2 \le \cdots \le t_{N-1} \le t_N$ 估计 $S(t)$

$$\hat{S}(t) := \frac{1}{N} \sum_{i=1}^{N} \delta(t_i > t) \quad (2.17)$$

其中 $\delta(t_i > t)$ 在 $t_i > t$ 时为 1，否则为 0。如果 $t_1 < \cdots < t_N$，该函数是阶梯状的，并在每个 $t = t_i$ 处减少 $1/N$。

接下来，我们考虑可能发生调查终止的一般情况。令 $d_i \ge 1$（$i = 1, \dots, k$）为时间区间 $[t_i, t_{i+1})$ 内的死亡数，并假设 $t_1 < \cdots < t_k$。那么，总死亡数为 $D := \sum_{i=1}^k d_i \le N$，如果我们假设总样本数为 $N$，则会发生 $N - D$ 次调查终止。如果用 $m_j$ 表示区间 $[t_j, t_{j+1})$ 内的调查终止数，那么在时间 $t_j$ 之前立即存活的个体数 $n_j$ 可以表示为

$$n_j := \sum_{i=j}^{k} (d_i + m_i)$$

我们将 Kaplan-Meier 估计定义为

$$\hat{S}(t) = \begin{cases} 1, & t < t_1 \\ \prod_{i=1}^{l} \frac{n_i - d_i}{n_i}, & t \ge t_1 \end{cases} \quad (2.18)$$

对于 $t_l \le t < t_{l+1}$，$l = 1, \dots, k$。由于 $n_k = d_k + m_k$，如果 $m_k = 0$，那么对于 $t > t_k$，$\hat{S}(t) = 0$。否则，如果 $m_k > 0$，那么对于 $t > t_k$，$\hat{S}(t) > 0$。

如果没有调查终止，那么由 $n_j = \sum_{i=j}^{k} d_i$ 可得 $n_j - d_j = n_{j+1}$，这意味着 (2.18) 变为

$$\hat{S}(t) = \frac{n_2}{n_1} \times \frac{n_3}{n_2} \times \cdots \times \frac{n_{l+1}}{n_l} = \frac{n_{l+1}}{n_1} = \frac{n_{l+1}}{N}$$

并与 (2.17) 一致。

Cox (1972) 提出最大化偏似然

$$\prod_{i:\delta_i=1} \frac{e^{x_i \beta}}{\sum_{j \in R_i} e^{x_j \beta}} \quad (2.19)$$

以估计参数 $\beta$，其中 $x_i \in \mathbb{R}^p$ 和 $y_i$ 分别是协变量和时间，对于 $i = 1, \dots, N$，$\delta_i = 1$ 和 $\delta_i = 0$ 分别表示死亡和调查终止。

我们将风险集 $R_i$ 定义为满足 $y_j \ge y_i$ 的 $j$ 的集合，并将 Lasso 表述如下 [25]：

$$-\frac{1}{N} \sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}} + \lambda \|\beta\|_1. \tag{2.20}$$

为了获得解，我们类似于逻辑回归和泊松回归计算 $u$ 和 $W$。在下文中，我们定义

$$L := -\sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}},$$

并令 $\delta_i = 1$，$j \in R_i \Longleftrightarrow i \in C_j$。

**命题 6** *$L$ 的一阶和二阶导数为*

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_i\beta}}{\sum_{h \in R_j} e^{x_h\beta}} \right\}$$

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i\beta}}{(\sum_{r \in R_j} e^{x_r\beta})^2} \{I(i=h) \sum_{s \in R_j} e^{x_s\beta} - I(h \in R_j) e^{x_h\beta}\}.$$

*特别地，$L$ 是凸的。*

证明见附录。

因此，$u = (u_i) \in \mathbb{R}^N$ 和 $W = (w_{i,h}) \in \mathbb{R}^{N \times N}$ 满足 $\frac{\partial L}{\partial \beta_k} = -X^T u$ 和 $\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = X^T W X$，给出如下：

$$u_i := \delta_i - \sum_{j \in C_i} \frac{e^{x_i\beta}}{\sum_{h \in R_j} e^{x_h\beta}}$$

$$w_{i,h} := \sum_{j \in C_i} \frac{e^{x_i\beta}}{(\sum_{r \in R_j} e^{x_r\beta})^2} \{I(i=h) \sum_{s \in R_j} e^{x_s\beta} - I(h \in R_j) e^{x_h\beta}\},$$

其中 $x_1, \dots, x_N \in \mathbb{R}^p$ 是 $X \in \mathbb{R}^{N \times p}$ 的行。特别地，$j \in C_i$ 意味着当 $i = h$ 时 $h \in R_j$，如果我们令

$$\pi_{i,j} := \frac{e^{x_i\beta}}{\sum_{h \in R_j} e^{x_h\beta}},$$

那么 $W$ 的对角元素为

$$w_i := \sum_{j \in C_i} \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \left( 1 - \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right) = \sum_{j \in C_i} \pi_{i,j} (1 - \pi_{i,j}) .$$

此外，我们可以写成 $u_i = \delta_i - \sum_{j \in C_i} \pi_{i,j}$。

基于上述讨论，我们在下面构建函数 cox_lasso。为避免复杂的计算，我们将 $W$ 的非对角元素近似为零。由于目标函数是凸的，收敛性不会有问题。

```python
def cox_lasso(X, y, delta, lam):
    delta[0] = 1
    n = len(y)
    w = np.zeros(n)
    u = np.zeros(n)
    pi = np.zeros((n, n))
    beta = np.random.randn(p)
    gamma = np.zeros(p)
    while np.sum((beta - gamma)**2) > 10**(-4):
        beta = gamma.copy()
        s = np.dot(X, beta)
        v = np.exp(s)
        for i in range(n):
            for j in range(n):
                pi[i, j] = v[i] / np.sum(v[j:n])
        for i in range(n):
            u[i] = delta[i]
            w[i] = 0
            for j in range(i+1):
                if delta[j] == 1:
                    u[i] = u[i] - pi[i, j]
                    w[i] = w[i] + pi[i, j] * (1 - pi[i, j])
            z = s + u / w
        W = np.diag(w)
        print(gamma)
        gamma0, gamma = W_linear_lasso(X, z, W, lam=lam)
    return gamma
```

**例 22** 我们将肾脏数据集应用于函数 cox_lasso。该过程对于所有 $\lambda$ 值都收敛，并且估计值与通过 glmnet [11] 计算的结果一致。

```python
df = df.sort_values("time")
y = df["time"]
p = 4
delta = df["status"]
X = df[["age", "sex", "disease", "frail"]].copy()
size_mapping = {"GN": 1, "AN": 2, "PKD": 3, "Other": 0}
X["disease"] = df["disease"].map(size_mapping)
X = np.array(X); y = np.array(y); delta = np.array(delta)
cox_lasso(X, y, delta, 0)
```

## 附录 命题证明

**命题 1** *$L$ 的微分由列向量给出*

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\},$$

其中

$$\pi_{k,i} := \frac{\exp(\beta_{0,k} + x_i \beta^{(k)})}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta^{(l)})}$$

**证明** *对*

$$L := -\frac{1}{N} \sum_{i=1}^{N} \sum_{h=1}^{K} I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i \beta_h\}}{\sum_{l=1}^{K} \exp\{\beta_{0,l} + x_i \beta_l\}}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} \sum_{h=1}^{K} I(y_i = h) \left\{ (\beta_{0,h} + x_i \beta_h) - \log \left[ \sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l) \right] \right\}$$

关于 $\beta_{j,k}$ ($j = 1, \dots, p$, $k = 1, \dots, K$) 求导，我们得到

$$\frac{\partial L}{\partial \beta_{j,k}} = -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \sum_{h=1}^{K} I(y_i = h) \left\{ I(h = k) - \frac{\exp\{\beta_{0,k} + x_i \beta_k\}}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \left\{ I(y_i = k) - \frac{\exp\{\beta_{0,k} + x_i \beta_k\}}{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\}.$$

**命题 2** $L$ 的二阶微分由矩阵给出

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k}} = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,j'} w_{i,k,k'}$$

其中 $w_{i,k,k'}$ 定义为

$$w_{i,k,k'} := \begin{cases} \pi_{i,k}(1 - \pi_{i,k}), & k' = k \\ -\pi_{i,k}\pi_{i,k'}, & k' \neq k \end{cases} \quad (2.21)$$

**证明** 对于 $k' = k$，关于 $\beta_{j',k}$ ($j' = 1, \dots, p$) 求导，我们得到

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k}} = \frac{\partial}{\partial \beta_{j',k}} \left[ -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\} \right] = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} \frac{\partial \pi_{k,i}}{\partial \beta_{j',k}}$$
$$= \frac{1}{N} \sum_{i=1}^{N} x_{i,j} \frac{x_{i,j'} \exp(\beta_{0,k} + x_i \beta_k) \{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)\} - x_{i,j'} \{\exp(\beta_{0,k} + x_i \beta_k)\}^2}{\{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)\}^2}$$
$$= \frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,j'} \pi_{i,k}(1 - \pi_{i,k}).$$

对于 $k' \neq k$，关于 $\beta_{j',k'}$ ($j' = 1, \dots, p$) 求导，我们得到

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \frac{\partial}{\partial \beta_{j',k'}} \left[ -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} \{I(y_i = k) - \pi_{k,i}\} \right] = \frac{1}{N} \sum_{i=1}^{N} x_{i,j} \frac{\partial \pi_{k,i}}{\partial \beta_{j',k'}}$$
$$= \frac{1}{N} \sum_{i=1}^{N} x_{i,j} \exp(\beta_{0,k} + x_i \beta_k) \left\{ -\frac{x_{i,j'} \exp(\beta_{0,k'} + x_i \beta_{k'})}{\{\sum_{l=1}^{K} \exp(\beta_{0,l} + x_i \beta_l)\}^2} \right\}$$
$$= -\frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,j'} \pi_{i,k} \pi_{i,k'}.$$

**命题 3** (Gershgorin) 设 $A = (a_{i,j}) \in \mathbb{R}^{n \times n}$ 为对称矩阵。如果对所有 $i = 1, \dots, n$，有 $a_{i,i} \ge \sum_{j \neq i} |a_{i,j}|$，则 $A$ 是非负定的。

*证明* 对于方阵 $A = (a_{j,k}) \in \mathbb{R}^{n \times n}$ 的任意特征值 $\lambda$，存在一个特征向量 $x = [x_1, \dots, x_n]^T$ 和 $1 \le i \le n$，使得 $x_i = 1$ 且 $|x_j| \le 1, j \neq i$。因此，由

$$a_{i,i} + \sum_{j \neq i} a_{i,j} x_j = \sum_{j=1}^n a_{i,j} x_j = \lambda x_i = \lambda,$$

我们有

$$|\lambda - a_{i,i}| = |\sum_{j \neq i} a_{i,j} x_j| \le \sum_{j \neq i} |a_{i,j}|$$

以及

$$a_{i,i} - \sum_{j \neq i} |a_{i,j}| \le \lambda \le a_{i,i} + \sum_{j \neq i} |a_{i,j}|$$

至少对一个 $1 \le i \le n$ 成立，这意味着如果对 $i = 1, \dots, n$ 有 $a_{i,i} \ge \sum_{j \neq i} |a_{i,j}|$，那么所有特征值都是非负的，矩阵 $A$ 是非负定的。$\square$

**命题 5** *对于有限长度的有序序列 $a_1 \le \dots \le a_n$，当 $n = 2m + 1$ 和 $n = 2m$ 时，$x = a_{m+1}$ 和 $x = (a_m + a_{m+1})/2$ 分别使 $f(x) = \sum_{i=1}^n |x - a_i|$ 最小化。因此，$a_1, \dots, a_n$ 的中位数使函数 $f$ 最小化。*

*证明* 如果 $n = 2m + 1$ 且 $a_{i-1} < a_i = \dots = a_{m+1} = \dots = a_j < a_{j+1}, i \le m + 1 \le j$，那么 $f$ 在 $a_{m+1}$ 处的次导数为

$$(j - i + 1)[-1, 1] - (i - 1) + (n - j) = [n - 2j, n - 2i + 2] = [2m - 2j + 1, 2m - 2i + 3] \supseteq [-1, 1]$$

并且包含零。如果 $n = 2m$ 且 $a_m \neq a_{m+1}$，那么 $f$ 在 $(a_m + a_{m+1})/2$ 处的次导数为零。最后，如果 $n = 2m$ 且 $a_{i-1} < a_i = \dots = a_m = a_{m+1} = \dots = a_j < a_{j+1}, i \le m, m + 1 \le j$，那么 $f$ 在 $(a_m + a_{m+1})/2$ 处的次导数为

$$(j - i + 1)[-1, 1] - (i - 1) + (n - j) = [n - 2j, n - 2i + 2] = [2m - 2j, 2m - 2i + 2] \supseteq [-2, 2]$$

并且包含零。因此，在任何情况下，$x$ 都使 $f(x)$ 最小化。$\square$

**命题 6** *$L$ 的一阶和二阶微分是*

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right\}$$

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(i = h) \sum_{s \in R_j} e^{x_s \beta} - I(h \in R_j) e^{x_h \beta} \}.$$

*特别地，$L$ 是凸的。*

**示例 23** 我们下载了淋巴瘤患者的生存时间数据，即 1846-2568-2-SP.rda (Alizadeh 2000) [1] https://www.jstatsoft.org/rt/suppFileMetadata/v039i05/0/722 并执行了以下过程。

```python
# For Linux (Not run for Windows, Google Colaboratory)
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import glmnet_python
from glmnet import glmnet
from glmnetCoef import glmnetCoef
import sys
from cvglmnet import cvglmnet
from cvglmnetCoef import cvglmnetCoef
from cvglmnetPlot import cvglmnetPlot
import os
import rpy2.robjects as robjects
from rpy2.robjects import pandas2ri
from rpy2.robjects.packages import importr
from lifelines import KaplanMeierFitter
```

```python
# For Linux (Not run for Windows, Google Colaboratory)
# The best coefficients (29 out of 7339 are nonzero)
base = importr("base")
base.load("LymphomaData.rda")
w = robjects.globalenv["patient.data"]
X = np.array(w[0]).T
y = np.array(w[1])
delta = np.array(w[2])
w = np.concatenate([y.reshape(240, 1), delta.reshape(240, 1)], axis=1)
fit = glmnet(x=X.copy(), y=w.copy(), family="cox")
beta = glmnetCoef(fit, s=np.float64([0.119787]))
print(np.sum(beta != 0))
```

变量 x、y 和 delta 存储了 $p = 7,399$ 个基因的表达数据、时间以及 $N = 240$ 个样本的死亡 (= 1)/调查终止 (= 0)。我们执行了以下代码以获得使 CV 最小化的 $\lambda$。我们发现，在 7,399 个基因中，只有 29 个基因的系数非零$^1$，并得出结论认为其他基因不影响生存时间。

此外，对于只有 29 个非零元素的 $\hat{\beta}$，我们计算了 $z = X\hat{\beta}$。我们决定这些变量很可能决定了生存时间，并绘制了 $z_i > 0$ (1) 和 $z_i < 0$ (-1) 样本的 Kaplan-Meier 曲线以比较生存时间（图 2.5）。

```python
# Run on Linux (Not run on Windows, Google Colaboratory)
# Kaplan-Meier Curve
z = np.sign(np.dot(X, beta))
df2 = pd.DataFrame(np.concatenate([y.reshape(240, 1), delta.reshape(240, 1),
                                   z], axis=1))
df2.columns = ["time", "status", "sign"]
fig = plt.figure()
kmf = KaplanMeierFitter()
ax = None
for name, group in df2.groupby("sign"):
    kmf.fit(group["time"], event_observed=group["status"],
            label="z=" + str(name))
    if ax is None:
        ax = kmf.plot()
    else:
        ax = kmf.plot(ax=ax)
```

```python
plt.title("Kaplan-Meier Curve")
fig.savefig("img7.png")
```

在 Linux glmnet Cox 回归中，时间和状态通过两列矩阵显示。

$^1$ 截至 2021 年，即使对于 Linux Python glmnet，Cox 回归的交叉验证也无法工作。最优值 $\lambda = 0.119787$ 是通过 R glmnet 获得的。

图 2.5 为了研究 29 个非零系数基因对生存时间的影响程度，我们绘制了 $z := X\hat{\beta}$ 为正或负的样本集的 Kaplan-Meier 曲线，发现它们的生存时间存在显著差异

![](img/b3e5497dae0cef2e187245150cf9b652_74_0.png)

[0. 0. 0. 0.]
[ 0.01040435 -1.69922874 -0.37006456  1.33247026]
[ 0.01478169 -1.62855181 -0.39817939  1.37401145]
[ 0.01617577 -1.60856503 -0.40774093  1.39195184]
[ 0.01662548 -1.60439502 -0.41119496  1.40049655]
array([ 0.01677754, -1.60458131, -0.4126315 ,  1.40493287])

```
cox_lasso(X, y, delta, 0.1)
```

[0. 0. 0. 0.]
[ 0.         -0.98983782 -0.07406672  0.99470671]
[ 0.         -0.92966863 -0.04539257  0.96386323]
[ 0.         -0.91059805 -0.03888951  0.95106996]
array([ 0.        , -0.90501453, -0.03749662,  0.94617483])

```
cox_lasso(X, y, delta, 0.2)
```

[0. 0. 0. 0.]
[ 0.         -0.50389115 -0.          0.71911635]
[ 0.         -0.48225495 -0.          0.68596913]
array([ 0.        , -0.47819129, -0.        ,  0.67707016])

## 附录 命题的证明

**证明** 由于 $S_i = \sum_{h \in R_i} e^{x_h \beta}$，我们有

$$\sum_{i: \delta_i=1} \sum_{j \in R_i} \frac{x_{j,k} e^{x_j \beta}}{S_i} = \sum_{j=1}^N \sum_{i \in C_j} \frac{x_{j,k} e^{x_j \beta}}{S_i} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{e^{x_j \beta}}{S_j}$$

$\nabla L = -X^T u$ 的每个元素推导如下：

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i: \delta_i=1} \left\{ x_{i,k} - \frac{\sum_{j \in R_i} x_{j,k} e^{x_j \beta}}{\sum_{h \in R_i} e^{x_h \beta}} \right\} = -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_j \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right\}$$

另一方面，$\nabla^2 L = X^T W X$ 的每个元素推导如下：

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{\partial}{\partial \beta_l} \left( \frac{e^{x_i \beta}}{\sum_{h \in R_j} e^{x_h \beta}} \right)$$
$$= \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{1}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ x_{i,l} e^{x_i \beta} \sum_{s \in R_j} e^{x_s \beta} - e^{x_i \beta} \sum_{h \in R_j} x_{h,l} e^{x_h \beta} \}$$
$$= \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(i=h) \sum_{s \in R_j} e^{x_s \beta} - I(h \in R_j) e^{x_h \beta} \}$$

因此，我们有

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} w_{i,h}$$

其中

$$w_{i,h} = \begin{cases} \sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ \sum_{s \in R_j} e^{x_s \beta} - I(i \in R_j) e^{x_h \beta} \}, & h=i \\ -\sum_{j \in C_i} \frac{e^{x_i \beta}}{(\sum_{r \in R_j} e^{x_r \beta})^2} \{ I(h \in R_j) e^{x_h \beta} \}, & h \neq i \end{cases}$$

此外，由 $i \in R_j$，这样的 $W = (w_{i,j})$ 满足对每个 $i = 1, \dots, N$，$w_{i,i} = \sum_{h \neq i} |w_{i,h}|$。根据命题 3，$W$ 是非负定的。因此，对于任意 $[z_1, \dots, z_p] \in \mathbb{R}^p$，我们有

$$\sum_{k=1}^p \sum_{l=1}^p \sum_{i=1}^N \sum_{h=1}^N z_k z_l x_{i,k} x_{h,l} w_{i,h} \geq 0$$

其中 $L$ 是非负定的（其 Hessian 矩阵是非负定的）。

$\square$

## 练习 21–33

21. 设 $Y$ 是一个取值于 $\{0, 1\}$ 的随机变量。我们假设存在 $\beta_0 \in \mathbb{R}$ 和 $\beta \in \mathbb{R}^p$，使得对于每个 $x \in \mathbb{R}^p$，条件概率 $P(Y = 1 \mid x)$ 可以表示为

$$\log \frac{P(Y = 1 \mid x)}{P(Y = 0 \mid x)} = \beta_0 + x\beta \quad (\text{参见}(2.22)) \qquad (2.22)$$

（逻辑回归）。

(a) 证明 (2.22) 可以表示为

$$P(Y = 1 \mid x) = \frac{\exp(\beta_0 + x\beta)}{1 + \exp(\beta_0 + x\beta)} \quad (\text{参见}(2.2)) \qquad (2.23)$$

(b) 设 $p = 1$ 且 $\beta_0 = 0$。以下过程通过计算 (2.23) 的右侧对于各种 $\beta \in \mathbb{R}$ 的值来绘制曲线。填写空白并执行 $\beta = 0$ 的过程。随着 $\beta$ 增长，形状如何演变？

```python
def f(x):
    return (np.exp(beta_0 + np.dot(beta, x))
            / (1 + np.exp(beta_0 + np.dot(beta, x))))
```

```python
beta_0 = 0
beta_seq = np.array([0, 0.2, 0.5, 1, 2, 10])
m = len(beta_seq)
x = np.arange(-10, 10)
for i in range(m):
    beta = ## 空白(1) ##
    plt.plot(## 空白(2) ##, label=beta_seq[i])
plt.title("Logistic\_Curve")
plt.xlabel("$x$")
plt.ylabel("$P(Y=1|x)$")
plt.legend()
```

(c) 对于逻辑回归 (2.22)，当实现值 $x \in \mathbb{R}^p$ 和 $Y \in \{0, 1\}$ 为 $(x_i, y_i)$ $(i = 1, \dots, N)$ 时，似然函数由 $\prod_{i=1}^N \frac{e^{y_i(\beta_0 + x_i\beta)}}{1 + e^{\beta_0 + x_i\beta}}$ 给出。在其 Lasso 评估中

$$-\frac{1}{N} \sum_{i=1}^N [y_i(\beta_0 + x_i\beta) - \log(1 + e^{\beta_0 + x_i\beta})] + \lambda \|\beta\|_1, \qquad (2.24)$$

$Y$ 取值于 $\{0, 1\}$。然而，通常使用 (2.25) 中的替代表达式，其中 $Y$ 取值于 $\{-1, 1\}$：

$$\frac{1}{N} \sum_{i=1}^N \log(1 + \exp\{-y_i(\beta_0 + x_i\beta)\}) + \lambda\|\beta\|_1 \quad (\text{参见 } (2.8)). \quad (2.25)$$

证明如果我们将 $y_i = 0$ 替换为 $y_i = -1$，那么 (2.24) 等价于 (2.25)。

此后，我们用 $X \in \mathbb{R}^{N \times (p+1)}$ 表示矩阵，其中 $(i, j)$ 元素为 $x_{i,j}$（$j = 1, \dots, p$），最左列（第 0 列）是由 $N$ 个 1 组成的向量，并令 $x_i = [x_{i,1}, \dots, x_{i,p}]$。我们假设随机变量 $Y$ 取值于 $\{-1, 1\}$。

22. 对于 $L(\beta_0, \beta) := \sum_{i=1}^N \log\{1 + \exp(-y_i(\beta_0 + x_i\beta))\}$，证明以下等式，其中 $v_i := \exp\{-y_i(\beta_0 + x_i\beta)\}$。

(a) 矩阵 $\nabla L$，其第 $j$ 个元素为 $\frac{\partial L}{\partial \beta_j}$（$j = 0, 1, \dots, p$），可以表示为 $\nabla L = -X^T u$，其中

$$u = \begin{bmatrix} \frac{y_1 v_1}{1 + v_1} \\ \vdots \\ \frac{y_N v_N}{1 + v_N} \end{bmatrix}.$$

(b) 矩阵 $\nabla^2 L$，其 $(j, k)$ 元素为 $\frac{\partial^2 L}{\partial \beta_j \partial \beta_k}$（$j, k = 0, 1, \dots, p$），可以表示为 $\nabla^2 L = X^T W X$，其中

$$W = \begin{bmatrix} \frac{v_1}{(1 + v_1)^2} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \frac{v_N}{(1 + v_N)^2} \end{bmatrix} \quad (\text{对角矩阵}).$$

此外，令 $\lambda = 0$，我们构建如下估计逻辑回归系数的过程。首先，我们给出 $(\beta_0, \beta)$ 的初始值，并通过牛顿法更新该值直至收敛。执行以下操作，并检查收敛性。特别地，观察当 $p$ 变大时，该过程倾向于发散。

```python
# 数据生成
N = 100
p = 2
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p+1)
y = np.zeros(N)
s = np.dot(X, beta)
prob = 1 / (1 + np.exp(s))
for i in range(N):
    if np.random.rand(1) > prob[i]:
        y[i] = 1
    else:
        y[i] = -1
beta
```

```python
# 最大似然计算
beta = np.inf
gamma = np.random.randn(p + 1)
while np.sum((beta - gamma)**2) > 0.001:
    beta = gamma.copy()
    s = np.dot(X, beta)
    v = np.exp(-s * y)
    u = y * v / (1 + v)
    w = v / (1 + v)**2
    z = s + u / w
    W = np.diag(w)
    gamma = np.dot(np.linalg.inv(X.T @ W @ X), np.dot(X.T @ W, z))
    ##
    print(gamma)
beta  # 我们想要估计的真实值
```

23. 证明当 $\lambda = 0$ 时，最大化似然函数的 $(\beta_0, \beta)$ 发散。

(a) $N < p$，且 $X$ 的秩为 $N$。
*提示* 在练习 22 中，如果我们将 $-X^T u = 0$ 左乘 $-X$，则变为 $XX^T u = 0$。由于 $XX^T$ 可逆，除非 $u = 0$，否则 $XX^T u = 0$ 不会达到平稳解。此外，对于有限的 $(\beta_0, \beta)$，$u$ 不可能为零。

(b) 存在 $(\beta_0, \beta)$ 使得对所有 $i = 1, \dots, N$，$y_i(\beta_0 + x_i\beta) > 0$。
*提示* 如果这样的 $(\beta_0, \beta)$ 存在，$(2\beta_0, 2\beta)$ 将使 $L$ 更小。

24. 以下过程分析数据集 breastcancer，该数据集包含 1,000 个协变量（1,000 个基因的表达数据）和 256 个样本（58 个病例和 192 个对照）的一个二元响应（病例/对照）。识别影响乳腺癌的相关基因。

```python
# 将 "breastcancer.csv" 放在 Linux 文件夹中
x = np.loadtxt("breastcancer.csv", delimiter=",", skiprows=1,
               usecols=range(1000))
y = np.loadtxt("breastcancer.csv", delimiter=",", skiprows=1,
               dtype="unicode", usecols=1000)
n = len(y)
yy = np.ones(n)
for i in range(n):
    if y[i] == "control":
        yy[i] = 1
    else:
        yy[i] = -1
fit1 = cvglmnet(x=x.copy(), y=yy.copy(), ptype="deviance", family="binomial")
```

25. 如果响应取 $K \geq 2$ 个值而不是二元值，逻辑回归可以扩展如下。

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x\beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x\beta^{(l)}}} \quad (k = 1, \dots, K) \quad (\text{参见}(2.11)) \quad (2.26)$$

(a) 即使我们从分子和分母的指数中减去 $\gamma_0 + x\gamma$（对于任意 $\gamma_0 \in \mathbb{R}$，$\gamma \in \mathbb{R}^P$），(2.26) 仍然正确。

(b) (2.25) 的第二项可以扩展为 $\lambda \sum_{k=1}^K \|\beta_k\|_1 = \lambda \sum_{k=1}^K \sum_{j=1}^p |\beta_{j,k}|$。即使我们将 $\beta_{0,k} + x\beta^{(k)}$ 替换为 $\beta_{0,k} - \gamma_0 + x(\beta^{(k)} - \gamma)$，第一项也不会改变，但第二项会改变。可以验证，对于 $\gamma = (\gamma_1, \dots, \gamma_p)$，使 $\sum_{k=1}^K |\beta_{j,k} - \gamma_j|$ 最小化的 $\gamma_j$ 值是 $\beta_{j,1}, \dots, \beta_{j,K}$ 的中位数。我们如何从原始的 $\beta_{j,1}, \dots, \beta_{j,K}$（$j = 1, \dots, p$）获得最小的 Lasso 评估？

(c) 在 `glmnet` 包中，为了保持 $\beta_{0,k}$ 值的唯一性，设置为 $\sum_{k=1}^K \beta_{0,k} = 0$。获得原始的 $\beta_{0,1}, \dots, \beta_{0,K}$ 后，应执行什么计算以获得唯一的 $\beta_{0,1}, \dots, \beta_{0,K}$？

26. 填写以下空白并配置识别三种鸢尾花的过程，其中 `table_count(m, u, v)` 是一个函数，用于显示 $i = 1, \dots, n$ 处 $u[i], v[i]$ 对的频率，$u, v$ 是长度均为 $n$ 且取值为 0 到 $m - 1$ 的向量。

```python
from sklearn.datasets import load_iris
iris = load_iris()
X = np.array(iris["data"])
y = np.array(iris["target"], dtype='float64')
cvfit3 = cvglmnet(x=X.copy(), y=y.copy(),
                   ptype='deviance', family='multinomial')
lam_min = (cvfit3['lambda_min'])
beta = cvglmnetCoef(cvfit)
print(lam_min)
print(beta)

fig3 = plt.figure()
cvglmnetPlot(cvfit3)
fig3.savefig("img3.png")
```

## 27. 如果响应变量 $Y$ 取 $K \geq 2$ 个值而非两个，则与逻辑斯蒂曲线相关的概率可推广如下：

$$P(Y = k \mid x) = \frac{e^{\beta_{0,k} + x\beta^{(k)}}}{\sum_{l=1}^K e^{\beta_{0,l} + x\beta^{(l)}}} \quad (k = 1, \dots, K) \text{(参见 (2.11))}$$

首先，给定观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \{1, \dots, K\}$，我们可以计算负对数似然

$$L := -\frac{1}{N} \sum_{i=1}^N \sum_{h=1}^K I(y_i = h) \log \frac{\exp\{\beta_{0,h} + x_i\beta^{(h)}\}}{\sum_{l=1}^K \exp\{\beta_{0,l} + x_i\beta^{(l)}\}}$$

。利用 $L$ 的二阶导数为

$$\frac{\partial^2 L}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \begin{cases} \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k} (1 - \pi_{i,k}), & k' = k \\ \sum_{i=1}^N x_{i,j} x_{i,j'} \pi_{i,k} \pi_{i,k'}, & k' \neq k \end{cases}$$

这一事实，我们将其写为 $\sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'}$。证明对于每个 $i = 1, 2, \dots n$，矩阵 $W_i = (w_{i,k,k'}) \in \mathbb{R}^{K \times K}$ 是非负定的。

## 28. 我们假设泊松分布的参数 $\mu := E[Y] > 0$

$$P(Y = k) = \frac{\mu^k}{k!} e^{-\mu} \quad (k = 0, 1, 2, \dots) \text{(参见 (2.14))}$$

可以表示为

$$\mu(x) = E[Y \mid X = x] = e^{\beta_0 + x\beta} \quad (x \in \mathbb{R}^p)$$

对于 $x \in \mathbb{R}^p$。那么，给定观测值 $(x_1, y_1), \dots, (x_N, y_N)$，似然函数为

$$\prod_{i=1}^N \frac{\mu_i^{y_i}}{y_i!} e^{-\mu_i} \quad (\text{参见}(2.15)) \qquad (2.27)$$

其中 $\mu_i := \mu(x_i) = e^{\beta_0 + x_i \beta}$。为了得到 $\beta_0, \beta$，我们最小化

$$\frac{1}{N} L(\beta_0, \beta) + \lambda \|\beta\|_1 \quad (\text{参见}(2.16)) \qquad (2.28)$$

其中 $L(\beta_0, \beta) := -\sum_{i=1}^N \{y_i(\beta_0 + x_i \beta) - e^{\beta_0 + x_i \beta}\}$，如果我们应用 Lasso。

(a) 如何从 (2.27) 推导出 (2.28)？

(b) 如果我们写 $\nabla L = -X^T u$，证明

$$u = \begin{bmatrix} y_1 - e^{\beta_0 + x_1 \beta} \\ \vdots \\ y_N - e^{\beta_0 + x_N \beta} \end{bmatrix}.$$

(c) 如果我们写 $\nabla^2 L = X^T W X$，证明

$$W = \begin{bmatrix} e^{\beta_0 + x_1 \beta} & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & e^{\beta_0 + x_N \beta} \end{bmatrix} \quad (\text{对角矩阵}).$$

我们对 $\lambda \ge 0$ 执行泊松回归。填写空白并执行该过程。

```python
def poisson_lasso(X, y, lam):
    p = X.shape[1]  # p 计算全为1的列
    beta = np.random.randn(p)
    gamma = np.random.randn(p)
    while np.sum((beta - gamma)**2) > 0.0001:
        beta = gamma
        s = np.dot(X, beta)
        w = np.exp(s)
        u = y - w
        z = s + u / w
        gamma_0, gamma_1 = W_linear_lasso(
            X[:, range(1, p)], z, np.diag(w), lam)
        gamma = np.block([gamma_0, gamma_1]).copy()
        print(gamma)
    return gamma
```

```python
N = 100    # 如果 lambda 太小，可能不会输出估计值
p = 3
X = np.random.randn(N, p)
X = np.concatenate([np.ones(N).reshape(N, 1), X], axis=1)
beta = np.random.randn(p + 1)
s = np.dot(X, beta)
y = np.random.poisson(lam=np.exp(s))
print(beta)
```

```python
poisson_lasso(X, y, 2)
```

接下来，我们考虑生存分析，特别是 Cox 模型。使用表示死亡和调查终止的随机变量 $T, C \geq 0$，我们定义 $Y := \min\{T, C\}$。对于 $t \geq 0$，令 $S(t)$ 为事件 $T > t$ 的概率：

$$h(t) := -\frac{S'(t)}{S(t)}$$

或等价地，

$$h(t) := \lim_{\delta \to 0} \frac{P(t < Y < t + \delta \mid Y \geq t)}{\delta}.$$

Cox 模型可以表示为仅依赖于协变量 $x \in \mathbb{R}$ 的 $h_0(t)$（风险函数）的乘积：

$$h(t) = h_0(t) \exp(x\beta)$$

特别地，我们将常数 $\beta_0$ 视为包含在 $h_0(t)$ 中，并假设 $\beta_0 = 0$。给定 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R}^p \times \mathbb{R}_{\geq 0}$，我们估计使 $h(t)$ 的似然最大化的 $\beta \in \mathbb{R}^p$。然而，$h_0$ 不用于计算极大似然估计，因为它是常数。当 $p$ 很大时，即在稀疏情况下，考虑 L1 正则化，类似于其他回归模型。

## 29. 我们从肾脏数据集中估计肾脏患者的生存时间。

| 列 | 变量 | 含义 |
| :--- | :--- | :--- |
| 1 | id | 患者 ID |
| 2 | time | 时间 |
| 3 | status | 0：调查终止，1：死亡 |
| 4 | age | 年龄 |
| 5 | sex | 性别（男性：1，女性：2） |
| 6 | disease | 0：GN，1：AN，2：PKD，3：其他 |
| 7 | frail | 虚弱估计 |

我们为每种肾脏疾病绘制生存时间曲线。将疾病的曲线替换为性别的曲线，并添加标签和图例。

```python
import pandas as pd
from lifelines import KaplanMeierFitter
```

```python
df = pd.read_csv("kidney.csv")
df.drop(df.columns[0], axis=1, inplace=True)
df
```

```python
kmf = KaplanMeierFitter()
ax = None
for name, group in df.groupby("disease"):
    kmf.fit(group["time"], event_observed=group["status"],
            label="Kidney Disease " + str(name))
    if ax is None:
        ax = kmf.plot()
    else:
        ax = kmf.plot(ax=ax)
plt.title("Kaplan-Meier Curve")
plt.show()
```

## 30. 练习 29 中的变量 time 同时考虑了生存时间和调查终止前的时间。令 $t_1 < t_2 < \cdots < t_k$ ($k \le N$) 为有序的生存时间（不包括调查终止）。如果在时间 $t_i$ 有 $d_i$ 例死亡，其中 $i = 1, \dots, k$，则总死亡人数为 $D = \sum_{j=1}^k d_j$。如果 $N$ 个样本中没有发生调查终止，则 $D = N$。如果我们用 $m_j$ ($j = 1, \dots, k$) 表示在区间 $[t_j, t_{j+1})$ 内的调查终止数量，则在 $t_j$ 之前立即存活的幸存者数量（风险集的大小）为

$$n_j = \sum_{i=j}^k (d_i + m_i) \quad (j = 1, \dots, k).$$

那么，生存时间 $T$ 大于 $t$ 的概率 $S(t)$ 可以估计为（Kaplan-Meier 估计）：对于 $t_l \le t < t_{l+1}$，

$$\hat{S}(t) = \begin{cases} 1, & t < t_1 \\ \prod_{i=1}^l \frac{n_i - d_i}{n_i}, & t \ge t_1 \end{cases} \quad (\text{参见}(2.18))$$

当在 $t_l \le t < t_{l+1}, l = 1, \dots, k$ 期间没有发生调查终止时，估计值会变成什么？

## 31. Cox (1972) 提出最大化偏似然函数

$$\prod_{i:\delta_i=1} \frac{e^{x_i \beta}}{\sum_{j \in R_i} e^{x_j \beta}} \quad (\text{参见}(2.19))$$

以估计参数 $\beta$，其中 $x_i \in \mathbb{R}^p$ 和 $y_i$ 分别是协变量和时间，并且对于 $i = 1, \dots, N$，$\delta_i = 1$ 和 $\delta_i = 0$ 分别对应于死亡和调查终止。
另一方面，$R_i$ 是满足 $y_j \ge y_i$ 的索引 $j$ 的集合。我们将 Lasso 公式化如下。

$$-\frac{1}{N} \sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}} + \lambda \|\beta\|_1 \quad (\text{参见 (2.20)}).$$

为了求解，类似于逻辑斯蒂和泊松回归，我们计算 $u, W$，其中 $L$ 定义如下：

$$L := -\sum_{i:\delta_i=1} \log \frac{e^{x_i\beta}}{\sum_{j \in R_i} e^{x_j\beta}}$$

(a) 令 $j \in R_i$，$\delta_i = 1 \iff i \in C_j$。证明

$$\frac{\partial L}{\partial \beta_k} = -\sum_{i:\delta_i=1} \left\{ x_{i,k} - \frac{\sum_{j \in R_i} x_{j,k} e^{x_j\beta}}{\sum_{h \in R_i} e^{x_h\beta}} \right\}$$
$$= -\sum_{i=1}^N x_{i,k} \left\{ \delta_i - \sum_{j \in C_i} \frac{e^{x_i\beta}}{\sum_{h \in R_j} e^{x_h\beta}} \right\}.$$

在 $\nabla L = -X^T u$ 中表达 $u$。
*提示* 对于 $S_i = \sum_{h \in R_i} e^{x_h\beta}$，我们有

$$\sum_{i:\delta_i=1} \sum_{j \in R_i} \frac{x_{j,k} e^{x_j\beta}}{S_i} = \sum_{j=1}^N \sum_{i \in C_j} \frac{x_{j,k} e^{x_j\beta}}{S_i} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{e^{x_i\beta}}{S_j}$$

(b) $\nabla^2 L = X^T W X$ 的每个元素可以表示为

$$\frac{\partial^2 L}{\partial \beta_k \partial \beta_l} = \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{\partial}{\partial \beta_l} \left( \frac{e^{x_i\beta}}{\sum_{h \in R_j} e^{x_h\beta}} \right)$$
$$= \sum_{i=1}^N x_{i,k} \sum_{j \in C_i} \frac{1}{(\sum_{r \in R_j} e^{x_r\beta})^2} \left( x_{i,l} e^{x_i\beta} \sum_{s \in R_j} e^{x_s\beta} - e^{x_i\beta} \sum_{h \in R_j} x_{h,l} e^{x_h\beta} \right)$$
$$= \sum_{i=1}^N \sum_{h=1}^N x_{i,k} x_{h,l} \sum_{j \in C_i} \frac{e^{x_i\beta}}{(\sum_{r \in R_j} e^{x_r\beta})^2} \left\{ I(i=h) \sum_{s \in R_j} e^{x_s\beta} - I(h \in R_j) e^{x_h\beta} \right\}.$$

找出 $W$ 的对角元素。
*提示* 当 $i = h$ 时，$j \in C_i$ 意味着 $h \in R_j$。

## 第3章
组Lasso

组Lasso是将变量划分为$K$组$k = 1, \ldots, K$的Lasso方法。同一组中的$p_k$个变量$\theta_k = [\theta_{1,k}, \ldots, \theta_{p_k,k}]^T \in \mathbb{R}^{p_k}$在增大$\lambda$值时，其非零系数变为零的时刻是相同的。本章将每个$\lambda$对应的组分为活跃组（系数非零）和非活跃组（系数为零）。换言之，组Lasso选择的是活跃组而非活跃变量。不同组的活跃/非活跃状态可能不同。

**示例24** *（多响应）* 对于第1章讨论的线性回归，我们只考虑了一个响应变量。然而，在本节中，我们还考虑存在$K$个响应变量的情况。如果有$p$个协变量，则需要$pK$个系数。我们考虑的情况是，对于每个$j = 1, \ldots, p$，$K$个系数共享相同的活跃/非活跃状态[27]。例如，假设在一个棒球联盟中，本垒打（HR）和打点（RBI）的数量是响应变量，安打和保送的数量是协变量。那么，HR和RBI之间的相关性很强，我们预期在$\lambda \ge 0$上，$p = 2$个协变量的解路径在$K = 2$个系数之间是相似的。我们将在第3.6节讨论这个问题。

**示例25** *（多值逻辑回归）* 对于第2章讨论的逻辑回归和分类，我们可能已经为每个协变量$j = 1, \ldots, p$构建了一个包含$k = 1, \ldots, K$的组，以确定哪个协变量在分类任务中起重要作用[27]。例如，在Fisher鸢尾花数据集中，虽然有$p \times K = 4 \times 3 = 12$个参数，但我们可以将它们分为$p = 4$组（花萼/花瓣，宽度/长度），每组包含$K = 3$种鸢尾花物种，以观察$p = 4$个活跃/非活跃状态。当增大$\lambda$时，对于某个$\lambda > 0$，由$j$索引的同一变量中的$K = 3$个系数会同时变为零。我们将在第3.7节讨论这个问题。

**示例26** *（广义可加模型）* 与第1章讨论的线性回归类似，给定数据$X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$。我们考虑对于每个$i = 1, \dots, N$，可以写成

$$y_i = \sum_{k=1}^K f_k(x_i; \theta_k) + \epsilon_i \,,$$

其中$f_k$包含$p_k$个参数$\theta_k = [\theta_{1,k}, \dots, \theta_{p_k,k}]^T \in \mathbb{R}^{p_k}$，噪声$\epsilon_i$服从均值为零、方差未知$\sigma^2 > 0$的高斯分布。如果我们将问题应用于Lasso，由于我们需要决定是否包含每个函数$f_k$，因此需要决定每个$\theta_k$（而非每个$\theta_{j,k}, j = 1, \dots, p_k$）是否作为一个组是活跃的[23]。我们将在第3.8节讨论这个问题。

在本章中，我们将Lasso的概念推广，将变量划分为$K$组，每组包含$p_k$个变量（$k = 1, \dots, K$），给定观测值$z_{i,k} \in \mathbb{R}^{p_k}$（$k = 1, \dots, K$），$y_i \in \mathbb{R}$（$i = 1, \dots, N$），我们考虑寻找以下值的问题：

$$\theta_1 = [\theta_{1,1}, \dots, \theta_{p_1,1}]^T, \dots, \theta_K = [\theta_{1,K}, \dots, \theta_{p_K,K}]^T$$

以最小化

$$\frac{1}{2} \sum_{i=1}^N \left(y_i - \sum_{k=1}^K z_{i,k} \theta_k \right)^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2 \,.$$

虽然与前面章节类似，但本章需要进行中心化和归一化等数据预处理。此外，除了第3.6节，我们在处理根据标准高斯分布生成的数值数据时，会跳过细节。我们记$\|\theta_k\|_2 := \sqrt{\sum_{j=1}^{p_k} \theta_{j,k}^2}$，并将$z_{i,k}$视为行向量。

注意，(3.1)是第1章讨论的线性Lasso（$p_1 = \dots = p_K = 1, K = p$）的推广。事实上，如果我们令$x_i := [z_{i,1}, \dots, z_{i,p}] \in \mathbb{R}^{1 \times p}$（行向量）和$\beta := [\theta_{1,1}, \dots, \theta_{p,1}]^T$，则有

$$\frac{1}{2} \sum_{i=1}^N (y_i - x_i \beta)^2 + \lambda \|\beta\|_1 \,.$$

### 3.1 当存在一个组时

在本节中，我们考虑只存在一个组的情况：$K = 1$且$p_k = p$。那么，(3.1)可以表示为

$$\frac{1}{2} \sum_{i=1}^N (y_i - z_{i,1} \theta_1)^2 + \lambda \|\theta_1\|_2 \,.$$

我们通过将$p_1$替换为$p$，$z_{i,1} \in \mathbb{R}^p$替换为$x_i = [x_{i,1}, \dots, x_{i,p}]$（行向量），以及$\theta_1 \in \mathbb{R}^p$替换为$\beta = [\beta_1, \dots, \beta_p]^T$来继续讨论。特别是，我们通过一种不同于坐标下降的方法来寻找最优的$\beta$。虽然第1章中的第二项是$\lambda\|\beta\|_1 = \lambda \sum_{j=1}^p |\beta_j|$，但本节中是$\lambda\|\beta\|_2 = \lambda \sqrt{\sum_{j=1}^p \beta_j^2}$，这与岭回归的$\lambda\|\beta\|_2^2 = \lambda \sum_{j=1}^p \beta_j^2$也不同。

对于函数

$$f(x, y) := \sqrt{x^2 + y^2} \,,$$

如果设$y = 0$，因为$f(x, y) = |x|$，从左和从右接近时的斜率不同。另一方面，原点外的偏微分为

$$\begin{cases} f_x(x, y) = x/\sqrt{x^2 + y^2} \\ f_y(x, y) = y/\sqrt{x^2 + y^2} \end{cases} \,,$$

并且它们是连续的。

我们在第1章定义了单变量函数的次导数。类似地，我们定义$f : \mathbb{R}^2 \to \mathbb{R}$在$(x_0, y_0) \in \mathbb{R}^2$处的次导数为满足以下条件的$(u, v) \in \mathbb{R}^2$的集合：

$$f(x, y) \geq f(x_0, y_0) + u(x - x_0) + v(y - y_0)$$

对于所有$(x, y) \in \mathbb{R}^2$。与单变量函数类似，如果$f$在$(x_0, y_0)$处可微，则次导数$(u, v)$就是$(x_0, y_0)$处的导数。

正如我们在第1章所做的，我们考虑原点处的次导数。首先，根据定义(3.4)，(3.2)在$(x_0, y_0) = (0, 0)$处的次导数是满足以下条件的$(u, v) \in \mathbb{R}^2$的集合：

$$\sqrt{x^2 + y^2} \geq ux + vy$$

对于所有$(x, y) \in \mathbb{R}^2$。如果我们令$x = r \cos \theta$，$y = r \sin \theta$，$u = s \cos \phi$，$v = s \sin \phi$（$s \geq 0$，$0 \leq \phi < 2\pi$），则对于任意$r \geq 0$，$0 \leq \theta < 2\pi$，我们需要$r \geq rs \cos(\theta - \phi)$。因此，如果$(u, v)$在单位圆外（$s > 1$），则它不包含在次导数中。相反，如果它在单位圆内（$s \leq 1$），则不等式成立。因此，圆盘$\{(u, v) \in \mathbb{R}^2 \mid u^2 + v^2 \leq 1\}$就是次导数。

接下来，我们考虑从$X \in \mathbb{R}^{N \times p}$和$y \in \mathbb{R}^N$，$\lambda \geq 0$中，寻找使以下式子最小化的$\beta$值：

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\beta\|_2$$

其中对于$\beta = [\beta_1, \dots, \beta_p]^T \in \mathbb{R}^p$，我们记$\|\beta\|_2 := \sqrt{\sum_{j=1}^p \beta_j^2}$。在本章中，我们不像(3.5)那样将第一项除以$N$。我们可以将$N\lambda$视为$\lambda$。

对于(3.5)，如果$p = 1$，给出次导数$\ni 0$的方程写为

$$-X^T(y - X\beta) + \lambda[-1, 1] \ni 0 \,.$$

32. 对于数据1846-2568-2-SP.rda（Alizadeh, 2000）
https://www.jstatsoft.org/rt/suppFileMetadata/v039i05/0/722
（恶性淋巴瘤生存时间），回答以下问题。

(a) 填空，并获取$\lambda = 0.119787$时的系数$\beta$。有多少个系数是非零的？注意，在Linux glmnet的Cox回归中，时间和状态显示在矩阵的两列中。

```python
# 在Linux上运行（Windows、Google Colaboratory不运行）
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import glmnet_python
from glmnet import glmnet
from glmnetCoef import glmnetCoef
import sys
from cvglmnet import cvglmnet
from cvglmnetCoef import cvglmnetCoef
from cvglmnetPlot import cvglmnetPlot
import os
import rpy2.robjects as robjects
from rpy2.robjects import pandas2ri
from rpy2.robjects.packages import importr
from lifelines import KaplanMeierFitter
```

```python
# 在Linux上运行（Windows、Google Colaboratory不运行）
# 最优系数（7339个中有29个非零）
base = importr("base")
base.load("LymphomaData.rda")
w = robjects.globalenv["patient.data"]
X = np.array(w[0]).T
y = np.array(w[1])
delta = np.array(w[2])
v = ## 空白 ##
fit = glmnet(x=X.copy(), y=v.copy(), family="cox")
beta = glmnetCoef(fit, s=np.float64([0.119787]))
print(np.sum(beta != 0))
```

变量x、y和delta存储了$p = 7,339$个基因的表达数据、时间以及死亡（= 1）或调查终止（= 0）。样本量为$N = 240$。

(b) 填空，并为$x_i\beta > 0$的样本和$x_i\beta < 0$的样本绘制Kaplan-Meier曲线以区分它们。

```python
# 在Linux上运行（Windows、Google Colaboratory不运行）
# Kaplan-Meier曲线
z = np.sign(np.dot(X, beta))
df2 = pd.DataFrame(np.concatenate([y.reshape(240, 1),
    df2.columns = ["time", "status", "sign"]
fig = plt.figure()
kmf = KaplanMeierFitter()
ax = None
for name, group in df2.groupby("##_空白(1)_##"):
    kmf.fit(group["##_空白(2)_##"], event_observed=group["##_空白(3)_##"],
            label="z_=" + str(name))
    if ax is None:
        ax = kmf.plot()
    else:
        ax = kmf.plot(ax=ax)
```

```python
plt.title("Kaplan-Meier_Curve")
fig.savefig("img7.png")
```

33. 根据过去白血病患者的基因表达数据，我们为每位未来患者区分急性淋巴细胞白血病（ALL）和急性髓系白血病（AML）。特别是，我们的目标是确定应该检查哪些基因来区分它们。为此，我们从以下网站下载训练数据文件leukemia_big.csv。

https://web.stanford.edu/hastie/CASI_files/DATA/leukemia.html

数据包含$N = 72$名患者（47名ALL和25名AML）的样本和$p = 7,128$个基因。此外，使用逻辑回归，获取区分ALL和AML的$\beta$，并通过将训练数据作为测试数据执行来评估性能。

![](img/b3e5497dae0cef2e187245150cf9b652_92_0.png)

**图 3.1** 当 $p=1$ 时，若 $X^Ty$ 距离原点的距离为 $\lambda$，则 $\beta \neq 0$。若在 $\lambda$ 范围内，则 $\beta = 0$。当 $p=2$ 时，若 $X^Ty$ 距离原点的距离为 $\lambda$，则 $\beta \neq [0, 0]^T$。若在 $\lambda$ 范围内，则 $\beta = [0, 0]^T$。

若 $\beta \neq 0$，如我们在第 1 章所讨论的，在 $X^TX$ 为单位矩阵的假设下，我们有 $\beta = S_\lambda(X^Ty)$。若 $\beta = 0$，将 $\beta = 0$ 代入 (3.6)，我们得到

$$|X^Ty| \leq \lambda .$$

(3.7) 意味着以 $X^Ty$ 为中心、长度为 $\pm \lambda$ 的线段包含原点（图 3.1a, b）。

假设 $p=2$。当 $(\beta_1, \beta_2) \neq (0, 0)$ 时，由 (3.3) 可知，$\|\beta\|_2$ 在 $\beta$ 处的次导数为 $\beta / \|\beta\|_2$，包含零的次导数方程变为

$$-X^T(y - X\beta) + \lambda \frac{\beta}{\|\beta\|_2} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix} ,$$

这意味着

$$X^TX\beta = X^Ty - \lambda \frac{\beta}{\|\beta\|_2} .$$

因此，原始点 $X^Ty$ 由于 Lasso 而向原点移动了长度 $\lambda$。另一方面，当 $\beta = 0$ 时，我们有

(3.5) 的解为 $\beta = 0 \Longleftrightarrow -X^Ty + \lambda \left\{ \begin{bmatrix} u \\ v \end{bmatrix} \mid u^2 + v^2 \le 1 \right\} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix}$
$\Longleftrightarrow \|X^Ty\|_2 \le \lambda$，
这意味着以 $X^Ty$ 为中心、半径为 $\lambda$ 的圆盘包含原点（图 3.1c, d）。

对于 $p = 1$，我们有公式 $S_{\lambda}(X^Ty)$。然而，对于 $p \ge 2$，我们等待类似于第 2 章讨论的牛顿法的收敛——重复一个递归方程。我们考虑一种寻找解 $\beta \in \mathbb{R}^p$ 的方法。
设定 $\nu > 0$，我们重复更新

$\gamma := \beta + \nu X^T(y - X\beta)$ (3.10)
$\beta = \left(1 - \frac{\nu\lambda}{\|\gamma\|_2}\right)_+ \gamma$ (3.11)
以等待 $\beta \in \mathbb{R}^p$ 的收敛，其中我们记 $(u)_+ := \max\{0, u\}$。

我们将在下一节给出该方法的验证并指定 $\nu$ 的值。
该过程构建如下。

```python
def gr(X, y, lam):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    eps = 1
    while eps > 0.001:
        gamma = beta + nu * X.T @ (y - X @ beta)
        beta = max(1 - lam * nu / np.linalg.norm(gamma, 2), 0) * gamma
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

**示例 27** 人工生成数据，我们执行函数 `gr`。我们在图 3.2 中展示结果，其中我们观察到，当增加 $\lambda$ 时，$p$ 个变量共享使系数变为零的 $\lambda$ 值。

```python
n = 100
p = 3
X = randn(n, p)
beta = randn(p)
epsilon = randn(n)
y = 0.1 * X @ beta + epsilon
lambda_seq = np.arange(1, 50, 0.5)
m = len(lambda_seq)
beta_est = np.zeros((m, p))
for i in range(m):
    est = gr(X, y, lambda_seq[i])
    beta_est[i, :] = est
```

![](img/b3e5497dae0cef2e187245150cf9b652_94_0.png)

图 3.2 我们对 $p = 3$ 和 $p = 8$ 执行函数 gr（示例 27），并观察到当增加 $\lambda$ 时，系数同时变为零。

```python
plt.xlim(0, 50)
plt.ylim(np.min(beta_est), np.max(beta_est))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["Coeff_1", "Coeff_2", "Coeff_3"]
for i in range(p):
    plt.plot(lambda_seq, beta_est[:, i], label="{}".format(labels[i]))
plt.legend(loc="upper_right")
plt.show()
```

### 3.2 代理梯度法

当我们交替更新 (3.10) 和 (3.11) 时，序列 $\{\beta_t\}$ 不保证收敛到 (3.5) 的解。下面我们证明，通过选择合适的 $\nu > 0$ 值，我们总能获得正确的解。

假设 $\lambda = 0$。那么，我们注意到通过 (3.10) 和 (3.11) 的更新相当于

$$\beta_{t+1} \leftarrow \beta_t + \nu X^T(y - X\beta_t) \quad (t = 0, 1, \dots)$$

在设定初始值 $\beta_0$ 之后。令 $g(\beta)$ 为 (3.5) 中 $\lambda = 0$ 的情况。那么，由于 $-X^T(y - X\beta)$ 是 $g(\beta)$ 关于 $\beta$ 的导数，我们可以将更新写为

$$\beta_{t+1} \leftarrow \beta_t - \nu \nabla g(\beta_t) . \tag{3.12}$$

我们称该过程为梯度法，因为它在最小化 $g$ 时更新 $\beta$ 以使 $g$ 的下降最大化。

在下文中，我们将 (3.5) 的第二项表示为 $h(\beta) := \lambda\|\beta\|_2$，并评估梯度法变体（代理梯度）的收敛性

$$\beta_{t+1} \leftarrow \beta_t - \nu\{\nabla g(\beta_t) + \partial h(\beta)\}$$

对于 $\lambda > 0$，其中 $\partial$ 表示次梯度。如果我们使用函数

$$\mathrm{prox}_h(z) := \arg\min_{\theta \in \mathbb{R}^p} \left\{ \frac{1}{2}\|z - \theta\|_2^2 + h(\theta) \right\}$$

（代理操作），我们可以将更新表示为

$$\beta_{t+1} \leftarrow \mathrm{prox}_{\nu h}(\beta_t - \nu \nabla g(\beta_t)). \tag{3.13}$$

事实上，(3.13) 将最小化

$$\frac{1}{2}\|\beta_t - \nu \nabla g(\beta_t) - \theta\|_2^2 + \nu h(\theta), \tag{3.14}$$

的 $\theta \in \mathbb{R}^p$ 代入 $\beta_{t+1}$，这可以通过对 (3.14) 关于 $\theta$ 求导来检验。

上述过程给出了一个通用方法，用于寻找由可微凸函数 $g$ 和凸函数 $h$ 之和表示的函数 $f$ 的最小值。我们可以将 (3.10) 和 (3.11) 应用于标准优化问题，其中 $\gamma$ 和 $\beta$ 分别通过 $\gamma \leftarrow \beta_t - \nu \nabla g(\beta_t)$ 和 $\beta \leftarrow \mathrm{prox}_{\nu h}(\gamma)$ 更新。

最后，通过重复应用 (3.13)，我们找到一个合适的 $\nu$，使得我们获得最小化 $f = g + h : \mathbb{R}^p \to \mathbb{R}$ 的 $\beta = \beta^*$。我们注意到存在一个常数 $L$，使得

$$(x - y)^T \nabla^2 g(z)(x - y) \le L\|x - y\|_2^2 \tag{3.15}$$

对于任意 $x, y, z \in \mathbb{R}^p$。我们称这个 $L$ 为 Lipschitz 常数。事实上，如果一个正交矩阵 $P$ 对角化 $X^T X$，由 $\nabla^2 g(z) = X^T X$，$P^T(LI - X^T X)P$ 是非负定的，并且 $X^T X$ 的最大特征值是一个 Lipschitz 常数。

在下文中，我们做以下一般性假设：$g, h$ 是凸函数，$g$ 是可微的，且 $L > 0$ 是一个 Lipschitz 常数。我们定义

$$Q(x, y) := g(y) + (x - y)^T \nabla g(y) + \frac{L}{2}\|x - y\|^2 + h(x) \tag{3.16}$$
$$p(y) := \arg\min_{x \in \mathbb{R}^p} Q(x, y) \tag{3.17}$$

对于任意 $x, y \in \mathbb{R}^p$。那么，更新 (3.13) 可以表示为

$$\beta_{t+1} \leftarrow p(\beta_t). \tag{3.18}$$

这种方法称为迭代收缩阈值算法（ISTA），我们可以证明过程 $\beta_{t+1} \leftarrow p(\beta_t)$ 的精度在 $k$ 次重复后最多为 $O(k^{-1})$。

令 $\nu := 1/L$。

**命题 7**（Beck 和 Teboulle [3]）*由 ISTA 生成的序列 $\{\beta_t\}$ 满足*
$$f(\beta_k) - f(\beta_*) \le \frac{L\|\beta_0 - \beta_*\|_2^2}{2k}$$
*其中 $\beta_*$ 是最优解。*

证明见附录。

接下来，我们修改 ISTA。使用序列 $\{\alpha_t\}$
$$\alpha_1 = 1, \quad \alpha_{t+1} := \frac{1 + \sqrt{1 + 4\alpha_t^2}}{2} \tag{3.19}$$
我们生成 $\{\gamma_t\}$ 以及 $\{\beta_t\}$：设定 $\gamma_1 = \beta_0 \in \mathbb{R}^p$，我们通过 $\beta_t = p(\gamma_t)$ 和
$$\gamma_{t+1} = \beta_t + \frac{\alpha_t - 1}{\alpha_{t+1}}(\beta_t - \beta_{t-1}). \tag{3.20}$$
更新序列。

这种方法称为快速迭代收缩阈值算法（FISTA）。然后，我们实现了性能优于 ISTA 的改进。收敛率在 $k$ 次重复后最多为 $O(k^{-2})$。

**命题 8**（Beck 和 Teboulle [3]）*由 FISTA 生成的序列 $\{\beta_t\}$ 满足*
$$f(\beta_k) - f(\beta_*) \le \frac{L\|\beta_0 - \beta_*\|_2^2}{(k+1)^2}$$
*其中 $\beta_*$ 是最优值。*$^1$

证明见 Beck 和 Teboulle [3] 的第 193 页。使用引理 1，命题 8 可以通过冗长但简单的公式变换得到。如果我们将 group Lasso 中的函数 $g_{\mathbf{r}}$ 替换为 FISTA，我们得到以下过程。如果我们执行与示例 27 相同的过程，我们会得到与图 3.2 相同的形状。

$^1$ Nesterov 的加速梯度法 [22]。

### 3.2 代理梯度法

![](img/b3e5497dae0cef2e187245150cf9b652_97_0.png)

% Created by tikzDevice version 0.12.3 on 2020-05-27 19:25:44

图 3.3 ISTA 与 FISTA 在收敛速度上的差异（示例 28）。除非问题规模相当大，否则这种差异似乎并不显著。

```python
def fista(X, y, lam):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    alpha = 1
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    gamma = np.zeros(p)
    eps = 1
    while eps > 0.001:
        w = gamma + nu * X.T @ (y - X @ gamma)
        beta = max(1 - lam * nu / np.linalg.norm(w, 2), 0) * w
        alpha_old = copy.copy(alpha)
        alpha = (1 + np.sqrt(1 + 4 * alpha**2)) / 2
        gamma = beta + (alpha_old - 1) / alpha * (beta - beta_old)
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

示例 28 为了比较 ISTA 和 FISTA 的效率，我们构建了程序（图 3.3）。当 $N = 100$，$p = 1, 3$ 时，我们看不出显著差异。然而，FISTA 可以应用于一般的优化问题，并且对于大规模问题非常有效。² 我们在问题 3.8 中展示了该程序。

> ² 如果存在 $m > 0$，使得对于任意 $x, y \in \mathbb{R}$，都有 $(\nabla f(x) - \nabla f(y))^T (x - y) \geq \frac{m}{2} \|x - y\|^2$，那么我们称 $f : \mathbb{R} \to \mathbb{R}$ 是强凸的。在这种情况下，误差可以相对于 $k$ 指数级减小（Nesterov, 2007）。

### 3.3 组 Lasso

接下来，我们以循环方式对每个组应用组 Lasso 过程，以获得 $K \geq 1$ 个组的组 Lasso。我们可以使用组间坐标下降法来获得 (3.1) 的解。如果每个组 $k = 1, \dots, K$ 包含 $p_k$ 个变量，我们就像 $p = p_k$ 一样，应用第 3.1 节和第 3.2 节中介绍的方法。

当我们应用坐标下降法时，我们计算残差

$r_{i,k} = y_i - \sum_{h \neq k} z_{i,h} \theta_h \quad (i = 1, \dots, N)$。

例如，我们可以构建以下过程。

```python
def group_lasso(z, y, lam=0):
    J = len(z)
    theta = []
    for i in range(J):
        theta.append(np.zeros(z[i].shape[1]))
    for m in range(10):
        for j in range(J):
            r = copy.copy(y)
            for k in range(J):
                if k != j:
                    r = r - z[k] @ theta[k]
            theta[j] = gr(z[j], r, lam)
    return theta
```

注意 z 和 theta 是列表。如果组数为 1，它们就是第 1 章中讨论的 $X$ 和 $\beta$。

对于单个组，我们已经看到对于 $\lambda \geq 0$，变量共享激活/非激活状态。对于多个组，同一组中的变量共享相同的状态，但不同组中的变量则不然。我们在执行之前手动将变量输入到分组过程中（分组不是自动构建的）。

**示例 29** 假设我们有四个变量，前两个和后两个变量构成两个独立的组。我们人工生成数据并估计四个变量的系数。当我们增大 $\lambda$ 时，我们观察到前两个和后两个变量共享激活/非激活状态（图 3.4）。

图 3.4 $J = 2, p_1 = p_2 = 2$ 的组 Lasso（示例 29）。如果我们增大 $\lambda$，我们观察到每个组共享激活/非激活状态。

![](img/b3e5497dae0cef2e187245150cf9b652_99_0.png)

```python
n = 100
J = 2
u = randn(n)
v = u + randn(n)
s = 0.1 * randn(n)
t = 0.1 * s + randn(n)
y = u + v + s + t + randn(n)
z = []
z = np.array([np.array([u, v]).T, np.array([s, t]).T])
lambda_seq = np.arange(0, 500, 10)
m = len(lambda_seq)
beta = np.zeros((m, 4))
for i in range(m):
    est = group_lasso(z, y, lambda_seq[i])
    beta[i, :] = np.array([est[0][0], est[0][1], est[1][0], est[1][1]])
plt.xlim(0, 500)
plt.ylim(np.min(beta), np.max(beta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["Group_1", "Group_1", "Group_2", "Group_2"]
cols = ["red", "blue"]
lins = ["solid", "dashed"]
for i in range(4):
    plt.plot(lambda_seq, beta[:, i], color=cols[i//2],
             linestyle=lins[i % 2], label="{}".format(labels[i]))
plt.legend(loc="upper_right")
plt.axvline(0, color="black")
```

### 3.4 稀疏组 Lasso

接下来，我们将 (3.1) 的公式扩展为

$$\frac{1}{2} \sum_{i=1}^{N} \left(y_i - \sum_{k=1}^{K} z_{i,k} \theta_k\right)^2 + \lambda \sum_{k=1}^{K} \{(1 - \alpha) \|\theta_k\|_2 + \alpha \|\theta_k\|_1\} \quad (3.21)$$

以包含组内和组间的稀疏性 [26]。我们将这个扩展的组 Lasso 称为稀疏组 Lasso。区别仅在于 (3.1) 的第二项，引入了参数 $0 < \alpha < 1$，类似于弹性网中的做法。

在稀疏组 Lasso 中，虽然非激活组的变量是非激活的，但激活组中的变量可能是激活的或非激活的。从这个意义上说，稀疏组 Lasso 扩展了普通的组 Lasso，并允许激活组具有非激活变量。

如果我们对 (3.21) 两边关于 $\theta_k \in \mathbb{R}^{p_k}$ 求导，我们得到

$$-\sum_{i=1}^{N} z_{i,k}(r_{i,k} - z_{i,k} \theta_k) + \lambda(1 - \alpha)s_k + \lambda \alpha t_k = 0 \quad (3.22)$$

其中 $r_{i,k} := y_i - \sum_{l \neq k} z_{i,l} \hat{\theta}_l$，$s_k, t_k \in \mathbb{R}^{p_k}$ 分别是 $\|\theta_k\|_2$ 和 $\|\theta_k\|_1$ 的次导数。

接下来，我们推导 $\theta_k = 0$ 在 $s_k, t_k$ 方面为最优的条件。

(3.21) 中除系数为 $1 - \alpha$ 的项之外的最小值在以下位置达到

$$\theta_k = S_{\lambda \alpha} \left( \sum_{i=1}^{N} z_{i,k} r_{i,k} \right) / \sum_{i=1}^{N} z_{i,k}^2,$$

这意味着 $\theta_k = 0$ 在 (3.22) 中有解的必要且充分条件是

$$\lambda(1 - \alpha) \geq \left\| S_{\lambda \alpha} \left( \sum_{i=1}^{N} z_{i,k} r_{i,k} \right) \right\|_2.$$

那么，对于 $\alpha = 0$ 成立的 (3.11) 被扩展为

$$\beta = \left( 1 - \frac{\nu \lambda(1 - \alpha)}{\|S_{\lambda \alpha}(\gamma)\|_2} \right)_+ S_{\lambda \alpha}(\gamma), \quad (3.23)$$

其中 $(u)_+ := \max\{0, u\}$。因此，我们可以构建一个交替重复 (3.10) 和 (3.23) 的过程。

虽然我们省略了证明，但我们有以下命题。

**命题 9** *对于任意 $0 < \nu < 1/L$，最小化 (3.21) 的 $\beta \in \mathbb{R}^p$ 与作为 (3.10) 和 (3.23) 解的 $\beta \in \mathbb{R}^p$ 是等价的。*

实际过程可以如下构建，其中标记为 ## 的三行与普通组 Lasso 不同。

```python
def soft_th(lam, x):
    return np.sign(x) * np.maximum(np.abs(x) - lam, 0)
```

```python
def sparse_gr(X, y, lam, alpha):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    eps = 1
    while eps > 0.001:
        gamma = beta + nu * X.T @ (y - X @ beta)
        delta = soft_th(lam * alpha, gamma)
        ##
        beta = np.zeros(p)
        if np.linalg.norm(delta, 2) > 0:
            beta = max(1 - lam * nu * (1-alpha) / np.linalg.norm(delta, 2), 0) * delta  ##
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

```python
def sparse_group_lasso(z, y, lam=0, alpha=0):
    J = len(z)
    theta = []
    for i in range(J):
        theta.append(np.zeros(z[i].shape[1]))
    for m in range(10):
        for j in range(J):
            r = copy.copy(y)
            for k in range(J):
                if k != j:
                    r = r - z[k] @ theta[k]
            theta[j] = sparse_gr(z[j], r, lam, alpha)
            ##
    return theta
```

**示例 30** 我们在与示例 29 相同的设置下，对 $\alpha = 0, 0.001, 0.01, 0.1$ 执行了稀疏组 Lasso。我们发现 $\alpha$ 的值越大，激活组中非激活的变量数量就越多（图 3.5）。

### 3.5 重叠 Lasso

我们考虑某些组重叠的情况。例如，组是 $\{1, 2, 3\}, \{3, 4, 5\}$，而不是 $\{1, 2\}, \{3, 4\}, \{5\}$。

对于组 $k = 1, \dots, K$，在变量的系数 $\beta_1, \dots, \beta_p$ 中，我们指定不使用零的 $\beta_k$。我们准备变量 $\theta_1, \dots, \theta_K \in \mathbb{R}^p$，使得 $\mathbb{R}^p \ni \beta = \sum_{k=1}^K \theta_k$（见示例 31），并找到使以下式子最小化的 $\beta$ 值

### 3.6 多响应的 Group Lasso

从观测数据 $X \in \mathbb{R}^{N \times p}$，$\beta \in \mathbb{R}^{p \times K}$，$y \in \mathbb{R}^{N \times K}$ 中，我们寻找 $\beta \in \mathbb{R}^{p \times K}$ 使得
$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \|\beta_j\|_2$$
其中
$$L_0(\beta) := \frac{1}{2} \sum_{i=1}^N \sum_{k=1}^K (y_{i,k} - \sum_{j=1}^p x_{i,j}\beta_{j,k})^2. \quad (3.24)$$
在第1章中，我们只考虑了 $K = 1$ 的情况。如果我们将响应变量的数量扩展到 $K$，即 $y_i = [y_{i,1}, \dots, y_{i,K}]$，我们假设对于 $j = 1, \dots, p$，$K$ 个系数 $\beta_j = [\beta_{j,1}, \dots, \beta_{j,K}]$（行向量）共享激活/非激活状态。令 $r_{i,k}^{(j)} := y_{i,k} - \sum_{h \neq j} x_{i,h}\beta_{h,k}$，如果我们将 (3.24) 对 $\beta_{j,k}$ 求导，得到
$$\sum_{i=1}^N \{-x_{i,j}(r_{i,k}^{(j)} - x_{i,j}\beta_{j,k})\},$$
这意味着如果我们将 $L(\beta)$ 对 $\beta_j$ 求导，得到
$$\beta_j \sum_{i=1}^N x_{i,j}^2 - \sum_{i=1}^N x_{i,j}r_i^{(j)} + \lambda \partial \|\beta_j\|_2,$$
其中 $r_i^{(j)} := [r_{i,1}^{(j)}, \dots, r_{i,K}^{(j)}]$。因此，解为
$$\hat{\beta}_j = \frac{1}{\sum_{i=1}^N x_{i,j}^2} \left( 1 - \frac{\lambda}{\|\sum_{i=1}^N x_{i,j} r_i^{(j)}\|_2} \right)_+ \sum_{i=1}^N x_{i,j} r_i^{(j)} . \quad (3.25)$$

根据上述讨论，如果我们考虑中心化和标准化，可以构建以下过程。

```python
def gr_multi_linear_lasso(X, Y, lam):
    n, p = X.shape
    K = Y.shape[1]
    X, Y, x_bar, x_sd, y_bar = centralize(X, Y)
    beta = np.zeros((p, K))
    gamma = np.zeros((p, K))
    eps = 1
    while eps > 0.01:
        gamma = copy.copy(beta)
        R = Y - X @ beta
        for j in range(p):
            r = R + X[:, j].reshape(n, 1) @ beta[j, :].reshape(1, K)
            M = X[:, j] @ r
            beta[j, :] = (max(1 - lam / np.sqrt(np.sum(M*M)), 0)
                          / np.sum(X[:, j] * X[:, j])) * M
            R = r - X[:, j].reshape(n, 1) @ beta[j, :].reshape(1, K)
        eps = np.linalg.norm(beta - gamma)
    for j in range(p):
        beta[j, :] = beta[j, :] / x_sd[j]
    beta_0 = y_bar - x_bar @ beta
    return [beta_0, beta]
```

在这个过程中，我们不必为每个 $j$（每个组）重复更新，而可以只更新一次。

**例 32** 从一个包含一支职业棒球队$^3$九项数据的数据集中，即安打数（H）、本垒打数（HRs）、打点（RBIs）、盗垒数（SBs）、四坏球保送（BB）、触身球（HBPs）、三振数（SOs）、牺牲打（SHs）和双杀打（DPs），我们为响应变量 HRs 和 RBIs 在七个协变量中寻找相关变量。通常，我们需要估计系数 $\beta_{j,k}$（$j=1,\dots,7$，$k=1,2$），因为 HRs 和 RBIs 是相关的，并且我们让每个 $j$ 的 $\beta_{j,1}, \beta_{j,2}$ 共享激活/非激活状态。我们在图 3.6 中绘制了系数随 $\lambda$ 的变化。

```python
df = np.loadtxt("giants_2019.txt", delimiter="\t")
index = list(set(range(9)) - {1, 2})
X = np.array(df[:, index])
Y = np.array(df[:, [1, 2]])
lambda_seq = np.arange(0, 200, 5)
m = len(lambda_seq)
beta_1 = np.zeros((m, 7))
beta_2 = np.zeros((m, 7))
```

$^3$ 日本读卖巨人队的击球手，每人至少有一次击球机会。

## 拥有众多 HRs 和 RBIs 的击球手

图 3.6 我们通过 group Lasso 找到影响 HRs 和 RBIs 的相关变量。对于每种颜色，实线和虚线分别表示 HRs 和 RBIs。SHs 具有负系数，这表明 SHs 和（HBPs, RBIs）具有负相关性。即使我们使 $\lambda$ 足够大，H 和 BB 的系数也不会变为零，保持正值，这意味着它们是 HRs 和 RBIs 的本质重要项目。

```python
for i in range(m):
    beta = gr_multi_linear_lasso(X, Y, lambda_seq[i])
    beta_1[i, :] = beta[1][:, 0]
    beta_2[i, :] = beta[1][:, 1]
beta_max = np.max(np.array([beta_1, beta_2]))
beta_min = np.min(np.array([beta_1, beta_2]))
```

```python
plt.xlim(0, 200)
plt.ylim(beta_min, beta_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["Hits", "Stolen_base", "Walks", "Hit_by_pitch", "Strikeouts", "Sacrifice_bunts", "Double_play"]
cols = ["red", "green", "blue", "cyan", "magenta", "yellow", "gray"]
lins = ["solid", "dashed"]
for i in range(7):
    plt.plot(lambda_seq, beta_1[:, i], color=cols[i], linestyle=lins[0],
             label="{}".format(labels[i]))
    plt.plot(lambda_seq, beta_2[:, i], color=cols[i], linestyle=lins[1],
             label="{}".format(labels[i]))
plt.legend(loc="upper_right")
```

### 3.7 通过 Logistic 回归实现 Group Lasso

在第2章中，我们考虑了用于二分类和多分类的稀疏估计逻辑回归。在本节中，在 $pK$ 个参数中，具有相同 $j$ 的系数 $\beta_{j,k} (k = 1, \dots, K)$ 的变量组成一个组。同一组中的变量共享激活/非激活状态，并且坐标下降法应用于 $p$ 个组。

在第2章中，我们考虑最小化
$$L_0(\beta) + \lambda \sum_{j=1}^p \sum_{k=1}^K |\beta_{j,k}|$$
其中
$$L_0(\beta) := \sum_{i=1}^N \left[ \sum_{j=1}^p \sum_{k=1}^K y_{i,k} x_i \beta_{j,k} - \log \left( \sum_{h=1}^K \exp \left( \sum_{j=1}^p x_{i,j} \beta_{j,h} \right) \right) \right]$$
当 $y_{i,k} = \begin{cases} 1, & y_i = k \\ 0, & y_i \neq k \end{cases}$。在本节中，我们将最后一项替换为 L2 范数并最小化
$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \sqrt{\sum_{k=1}^K \beta_{j,k}^2}$$
以选择用于分类的相关变量。根据第2章的相同讨论，我们有
$$\frac{\partial L_0(\beta)}{\partial \beta_{j,k}} = - \sum_{i=1}^N x_{i,j} (y_{i,k} - \pi_{i,k})$$
$$\frac{\partial^2 L_0(\beta)}{\partial \beta_{j,k} \partial \beta_{j',k'}} = \sum_{i=1}^N x_{i,j} x_{i,j'} w_{i,k,k'}$$
其中 $\pi_{i,k} = \frac{\exp(x_i \beta^{(k)})}{\sum_{h=1}^K \exp(x_i \beta^{(h)})}$ 并且应用了 (2.12)。因为 $w_{i,k,k'}$ 是常数，从 $\beta = \gamma$ 处的泰勒展开，我们推导出
$$L_0(\beta) = L_0(\gamma) - \sum_{i=1}^N \sum_{j=1}^p x_{ij} (\beta_j - \gamma_j) (y_i - \pi_i)$$
$$+ \frac{1}{2} \sum_{i=1}^N \sum_{j=1}^p \sum_{j'=1}^p x_{i,j} x_{i,j'} (\beta_j - \gamma_j) W_i (\beta_{j'} - \gamma_{j'})^T$$

其中 $y_i = [y_{i,1}, \dots, y_{i,K}]^T$, $\pi_i = [\pi_{i,1}, \dots, \pi_{i,K}]^T$ 以及 $W_i = (w_{i,k,k'})$ 是在 $\beta = \gamma$ 时的常数。我们观察到 Lipschitz 常数至多为 $t$，满足

$$(\beta - \gamma) W_i (\beta - \gamma)^T \le t \|\beta - \gamma\|^2,$$

即 $t := 2 \max_{i,k} \pi_{i,k}(1 - \pi_{i,k})$。事实上，通过从一个大小为 $K$ 的对角矩阵（其元素为 $2\pi_{i,k}(1 - \pi_{i,k})$ ($k = 1, \dots, K$)）中减去 $W_i = (w_{i,k,k'})$ 所得到的矩阵是 $Q_i = (q_{i,k,k'})$，其中

$$q_{i,k,k'} = \begin{cases} \pi_{i,k}(1 - \pi_{i,k'}), & k' = k \\ \pi_{i,k}\pi_{i,k'}, & k' \neq k \end{cases},$$

并且对于每个 $k = 1, \dots, K$，

$$q_{i,k,k} = \pi_{i,k}(1 - \pi_{i,k}) = \pi_{i,k} \sum_{k' \neq k} \pi_{i,k'} = \sum_{k' \neq k} |q_{i,k,k'}|$$

因此，根据命题 3，矩阵 $Q_i$ 是非负定的。于是，第三项被以下凸函数所上界限定：

$$\frac{t}{2} \sum_{i=1}^N \{\sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j)\}\{\sum_{j'=1}^p x_{i,j'}(\beta_{j'} - \gamma_{j'})\}^T$$

我们将 (3.16) 和 (3.17) 应用于 $L(\beta) = L_0(\beta) + \lambda \sum_{j=1}^p \|\beta_j\|_2$，其中 $\|\beta_j\|_2 = \sqrt{\sum_{k=1}^K \beta_{j,k}^2}$，我们只需最小化

$$-\sum_{i=1}^N \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j)(y_i - \pi_i) + \frac{t}{2} \sum_{i=1}^N \left\| \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j) \right\|_2^2 + \lambda \sum_{j=1}^p \|\beta_j\|_2,$$

换句话说，最小化$^4$

$$\frac{1}{2} \sum_{i=1}^N \left\| \sum_{j=1}^p x_{i,j}(\beta_j - \gamma_j) - \frac{y_i - \pi_i}{t} \right\|_2^2 + \frac{\lambda}{t} \sum_{j=1}^p \|\beta_j\|_2$$

如果我们对第一项关于 $\beta_j$ 求导，我们得到

$$\sum_{i=1}^{N} \left\{ x_{i,j}^2 (\beta_j - \gamma_j) + x_{i,j} \sum_{h \neq j} x_{i,h} (\beta_h - \gamma_h) - x_{i,j} \frac{y_i - \pi_i}{t} \right\} = \beta_j \sum_{i=1}^{N} x_{i,j}^2 - \sum_{i=1}^{N} x_{i,j} r_i^{(j)},$$

其中

$$r_i^{(j)} := \frac{y_i - \pi_i}{t} + \sum_{h=1}^{p} x_{i,h} \gamma_h - \sum_{h \neq j} x_{i,h} \beta_h. \tag{3.26}$$

因此，$\beta_j$ 可以表示为

$$\beta_j := \frac{1}{\sum_{i=1}^{N} x_{i,j}^2} \left( 1 - \frac{\lambda/t}{\| \sum_{i=1}^{N} x_{i,j} r_i^{(j)} \|_2} \right)_+ \sum_{i=1}^{N} x_{i,j} r_i^{(j)}. \tag{3.27}$$

我们假设在每一步中，一个参数从 $\gamma_1, \dots, \gamma_p$ 更新到 $\beta_1, \dots, \beta_p$，并构建如下过程：对 $j = 1, \dots, p$ 重复执行 (3.26) 和 (3.27)。

```python
def gr_multi_lasso(X, y, lam):
    n = X.shape[0]
    p = X.shape[1]
    K = len(np.unique(y))
    beta = np.ones((p, K))
    Y = np.zeros((n, K))
    for i in range(n):
        Y[i, y[i]] = 1
    eps = 1
    while eps > 0.001:
        gamma = copy.copy(beta)
        eta = X @ beta
        P = np.exp(eta)
        for i in range(n):
            P[i, :] = P[i, :] / np.sum(P[i, :])
        t = 2 * np.max(P*(1-P))
        R = (Y-P) / t
        for j in range(p):
            r = R + X[:, j].reshape(n, 1) @ beta[j, :].reshape(1, K)
            M = X[:, j] @ r
            beta[j, :] = (max(1 - lam / t / np.sqrt(np.sum(M*M)), 0)
                          / np.sum(X[:, j]*X[:, j])) * M
            R = r - X[:, j].reshape(n, 1) @ beta[j, :].reshape(1, K)
        eps = np.linalg.norm(beta - gamma)
    return beta
```

**示例 33** 对于 Fisher 的鸢尾花数据集，我们绘制了 $\beta$ 随 $\lambda$ 变化的图表（图 3.7）。相同的颜色表示相同的变量，每个变量包含 $K = 3$ 个系数。我们发现花萼长度起着重要作用。代码如下。

## 随 $\lambda$ 变化的系数

![](img/b3e5497dae0cef2e187245150cf9b652_109_0.png)

图 3.7 对于 Fisher 的鸢尾花数据，我们观察了系数随 $\lambda$ 的变化（示例 33）。相同的颜色表示相同的变量，每个变量由 $K = 3$ 个系数组成。我们发现花萼长度起着重要作用。

```python
from sklearn.datasets import load_iris
iris = load_iris()
X = np.array(iris["data"])
y = np.array(iris["target"])
```

```python
lambda_seq = np.arange(10, 151, 10)
m = len(lambda_seq)
p = X.shape[1]
K = 3
alpha = np.zeros((m, p, K))
for i in range(m):
    res = gr_multi_lasso(X, y, lambda_seq[i])
    alpha[i, :, :] = res
plt.xlim(0, 150)
plt.ylim(np.min(alpha), np.max(alpha))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
handles = []
labels = ["Sepal_length", "Sepal_width", "Petal_length", "Petal_width"]
cols = ["red", "green", "blue", "cyan"]
for i in range(4):
    for k in range(K):
        line, = plt.plot(lambda_seq, alpha[:, i, k], color=cols[i], label="{}".format(labels[i]))
        handles.append(line)
plt.legend(handles, labels, loc="upper_right")
```

### 3.8 广义可加模型的 Group Lasso

我们再次考虑示例 26。我们预先准备基函数 $\Phi_{j,k} : \mathbb{R}^p \to \mathbb{R} (j = 1, \dots, p_k, k = 1, \dots, K)$。从观测值 $X \in \mathbb{R}^{N \times p}, y \in \mathbb{R}^N$ 中，我们寻找 $\theta_{j,k} (j = 1, \dots, p_k)$，使得残差 $y - \sum_{h \neq k} f_h(X) \in \mathbb{R}^N$ 与

$$f_k(X; \theta_k) = \sum_{j=1}^{p_k} \theta_{j,k} \Phi_{j,k}(X)$$

之间的平方误差最小化，其中 $k = 1, \dots, K$。我们对 $k = 1, \dots, K$ 循环重复此过程直至收敛。以这种方式估计函数 $f$ 被称为回拟法（backfitting）（Hastie-Tibshirani, 1990）。为了引入 Lasso，我们进行如下公式化（Ravikumar et al., 2009）。对于 $\lambda > 0$，如果我们写

$$L := \frac{1}{2} \|y - \sum_{k=1}^K f_k(X)\|^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$$
$$= \frac{1}{2} \sum_{i=1}^N \{y_i - \sum_{j=1}^{p_k} \sum_{k=1}^K \Phi_{j,k}(x_i)\theta_{j,k}\}^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2 \quad (3.28)$$

并且 $z_{i,k} := [\Phi_{1,k}(x_i), \dots, \Phi_{p_k,k}(x_i)]$，那么 (3.28) 与 (3.1) 一致。

**示例 34** 从观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 中，我们将 $y_i$ 对 $f_1(x_i) + f_2(x_i)$ 进行回归。设定

$$f_1(x; \alpha, \beta) = \alpha + \beta x$$
$$f_2(x; p, q, r) = p \cos x + q \cos 2x + r \cos 3x$$

并且 $J = 2, p_1 = 2$, 以及 $p_2 = 3$，由

$$z_1 = \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}, z_2 = \begin{bmatrix} \cos x_1 & \cos 2x_1 & \cos 3x_1 \\ \vdots & \vdots & \vdots \\ \cos x_N & \cos 2x_N & \cos 3x_N \end{bmatrix},$$

我们寻求获得 $\theta_1 = [\alpha, \beta]^T, \theta_2 = [p, q, r]^T$。

为此，我们编写了以下程序，并获得了如图 3.8 左侧所示的系数。然后我们将函数 $f(x)$ 分解为 $f_1(x)$ 和 $f_2(x)$（图 3.8 右侧）。

### 3.8 广义可加模型的 Group Lasso

![](img/b3e5497dae0cef2e187245150cf9b652_111_0.png)

图 3.8 将 $y = f(x)$ 表示为 $f_1(x)$ 和 $f_2(x)$ 输出之和。我们获得了每个 $\lambda$ 对应的 $1, x, \cos x, \cos 2x, \cos 3x$ 的系数（左侧），并绘制了系数已获得的函数 $f_1(x)$ 和 $f_2(x)$（右侧）。

```python
n = 100
J = 2
x = randn(n)
y = x + np.cos(x)
z = [np.array([np.ones(n), x]).T, np.array([np.cos(x), np.cos(2*x), np.cos(3*x)]).T]
lambda_seq = np.arange(1, 200, 5)
m = len(lambda_seq)
beta = np.zeros((m, 5))
for i in range(m):
    est = group_lasso(z, y, lambda_seq[i])
    beta[i, :] = np.array([est[0][0], est[0][1], est[1][0], est[1][1], est[1][2]])
```

```python
plt.xlim(0, 200)
plt.ylim(np.min(beta), np.max(beta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["1", "$x$", r"$\cos x$", r"$\cos 2x$", r"$\cos 3x$"]
cols = ["red", "blue"]
lins = ["solid", "dashed", "dashdot"]
plt.plot(lambda_seq, beta[:, 0], color=cols[0], linestyle=lins[0],
         label="{}".format(labels[0]))
plt.plot(lambda_seq, beta[:, 1], color=cols[0], linestyle=lins[1],
         label="{}".format(labels[1]))
plt.plot(lambda_seq, beta[:, 2], color=cols[1], linestyle=lins[0],
         label="{}".format(labels[2]))
plt.plot(lambda_seq, beta[:, 3], color=cols[1], linestyle=lins[1],
         label="{}".format(labels[3]))
plt.plot(lambda_seq, beta[:, 4], color=cols[1], linestyle=lins[2],
         label="{}".format(labels[4]))
plt.legend(loc="upper_right")
plt.axvline(0, color="black")
```

i = 5
def f_1(x):
    return beta[i, 0] + beta[i, 1] * x
def f_2(x):
    return beta[i, 2] * np.cos(x) + beta[i, 3] * np.cos(2*x) + beta[i, 4] * np.cos(3*x)
def f(x):
    return f_1(x) + f_2(x)
x_seq = np.arange(-5, 5, 0.1)
plt.xlim(-5, 5)
plt.ylim(-5, 5)
plt.xlabel("$x$")
plt.ylabel("系数")
labels = ["$f_1(x) + f_2(x)$", "$f_1(x)$", "$f_2(x)$"]
cols = ["black", "red", "blue"]
plt.plot(x_seq, f(x_seq), color=cols[0], label="{}".format(labels[0]))
plt.plot(x_seq, f_1(x_seq), color=cols[1], label="{}".format(labels[1]))
plt.plot(x_seq, f_2(x_seq), color=cols[2], label="{}".format(labels[2]))
plt.legend()

## 附录 命题证明

**命题 7** (Beck and Teboulle [3]) *ISTA 生成的序列 $\{\beta_t\}$ 满足*

$$f(\beta_k) - f(\beta_*) \leq \frac{L\|\beta_0 - \beta_*\|_2^2}{2k}$$

*其中 $\beta_*$ 是最优解。*

**证明** 在证明命题 7 之前，我们先证明以下引理：

### 引理 1

$$f(x) - f(p(y)) \geq \frac{L}{2}\|p(y) - y\|^2 + L(y - x)^T(p(y) - y)$$

*引理 1 的证明* 我们注意到，一般情况下，对于任意 $x, y \in \mathbb{R}^p$，我们有

$$f(x) \leq Q(x, y) \tag{3.29}$$

事实上，$g$ 是凸且可微的；根据泰勒定理，我们有

$$g(x) = g(y) + (x - y)^T \nabla g(y) + \frac{1}{2}(x - y)^T \nabla^2 g(y + \theta(x - y))(x - y) \leq g(y) + (y - x)^T \nabla g(y) + \frac{L}{2}\|x - y\|_2^2.$$

那么，$Q(x, y)$ 关于 $x$ 的次导数包含 0 的条件表示为

$$\nabla g(y) + L(p(y) - y) + \gamma(y) = 0 \,,$$

其中 $\gamma(y)$ 是 $h(x)$ 在 $x = p(y)$ 处的次导数。由 $g, h$ 的凸性，我们可以写出

$$g(x) \geq g(y) + (x - y)^T \nabla g(y)$$
$$h(x) \geq h(p(y)) + (x - p(y))^T \gamma(y) \,.$$

由这些不等式和 (3.30)，我们得到不等式

$$f(x) - Q(p(y), y) = g(x) + h(x) - Q(p(y), y)$$
$$\geq g(y) + (x - y)^T \nabla g(y) + h(p(y)) + (x - p(y))^T \gamma(y)$$
$$- \{g(y) + (p(y) - y)^T \nabla g(y) + \frac{L}{2} \|p(y) - y\|^2 + h(p(y))\}$$
$$= -\frac{L}{2} \|p(y) - y\|^2 + (x - p(y))^T (\nabla g(y) + \gamma(y))$$
$$= -\frac{L}{2} \|p(y) - y\|^2 + L(x - y + y - p(y))^T (y - p(y))$$
$$= \frac{L}{2} \|p(y) - y\|^2 + L(x - y)^T (y - p(y)) \,.$$

因此，由 (3.29) 和 (3.31)，引理 1 得证。$\square$

*命题 7 的证明* 如果在引理 1 中代入 $x := \beta_*$, $y := \beta_t$，并利用 $p(\beta_t) = \beta_{t+1}$，我们有

$$\frac{2}{L} \{f(\beta_*) - f(\beta_{t+1})\} \geq \|\beta_{t+1} - \beta_t\|^2 + 2(\beta_t - \beta_*)^T (\beta_{t+1} - \beta_t)$$
$$= \langle \beta_{t+1} - \beta_t, \beta_{t+1} - \beta_t + 2(\beta_t - \beta_*) \rangle$$
$$= \langle (\beta_{t+1} - \beta_*) - (\beta_t - \beta_*), (\beta_{t+1} - \beta_*) + (\beta_t - \beta_*) \rangle$$
$$= \|\beta_* - \beta_{t+1}\|^2 - \|\beta_* - \beta_t\|^2 \,,$$

其中 $\langle \cdot, \cdot \rangle$ 表示相关线性空间中的内积。如果我们将它们对 $t = 0, 1, \ldots, k - 1$ 求和，我们有

$$\frac{2}{L} \{k f(\beta_*) - \sum_{t=0}^{k-1} f(\beta_{t+1})\} \geq \|\beta_* - \beta_k\|^2 - \|\beta_* - \beta_0\|^2 \,.$$

接下来，如果在 **1** 中代入 $x := \beta_t$, $y := \beta_t$，那么我们有

$$\frac{2}{L} \{f(\beta_t) - f(\beta_{t+1})\} \geq \|\beta_t - \beta_{t+1}\|^2.$$

如果我们将两边乘以 $t$ 后对 $t = 0, 1, \dots, k-1$ 求和，我们有

$$\frac{2}{L} \sum_{t=0}^{k-1} t\{f(\beta_t) - f(\beta_{t+1})\} = \frac{2}{L} \sum_{t=0}^{k-1} \{tf(\beta_t) - (t+1)f(\beta_{t+1}) + f(\beta_{t+1})\}$$
$$= \frac{2}{L} \{-kf(\beta_k) + \sum_{t=0}^{k-1} f(\beta_{t+1})\} \geq \sum_{t=0}^{k-1} t\|\beta_t - \beta_{t+1}\|^2.$$

(3.33)

最后，将 (3.32) 和 (3.33) 的两边相加，我们得到

$$\frac{2k}{L} \{f(\beta_*) - f(\beta_k)\} \geq \|\beta_* - \beta_k\|^2 - \|\beta_* - \beta_0\|^2 + \sum_{t=0}^{k-1} t\|\beta_t - \beta_{t+1}\|^2$$
$$\geq -\|\beta_0 - \beta_*\|^2,$$

这证明了命题 7。$\square$

## 练习 34–46

34. 对于函数 $f(x, y) := \sqrt{x^2 + y^2}$，回答以下问题。

- (a) 求 $f(x, y)$ 在 $(x, y) \neq (0, 0)$ 处的次导数。
- (b) 设 $p \geq 2$。对于 $\beta \in \mathbb{R}^p$，当 $\beta \neq 0$ 时，求 L2 范数 $\|\beta\|_2$ 的导数。
- (c) 两个变量的次导数定义为满足以下条件的集合 $(u, v) \in \mathbb{R}^2$：
$$f(x, y) \geq f(x_0, y_0) + u(x - x_0) + v(y - y_0) \quad (\text{cf. } (3.4))$$
对于 $(x, y) \in \mathbb{R}^2$。求 $f(x, y)$ 在 $(x, y) = (0, 0)$ 处的次导数。
*提示* 令 $x = r \cos \theta$, $y = r \sin \theta$, $u = s \cos \phi$, $v = s \sin \phi$ ($s \geq 0$, $0 \leq \phi < 2\pi$)。那么，对于所有 $r \geq 0$, $0 \leq \theta < 2\pi$，需要满足 $r \geq rs \cos(\theta - \phi)$。

35. 设 $X \in \mathbb{R}^{N \times p}$, $y \in \mathbb{R}^N$, 且 $\lambda > 0$。我们希望找到 $\beta \in \mathbb{R}^p$ 以最小化

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|\beta\|_2 \quad (\text{cf. } (3.5)) .$$

- (a) 证明 $\beta = 0$ 是解的必要且充分条件是 $\|X^T y\|_2 \le \lambda$。
*提示* 如果我们取次导数，包含零的条件如下：

$$-X^T(y - X\beta) + \lambda \frac{\beta}{\|\beta\|_2} \ni \begin{bmatrix} 0 \\ 0 \end{bmatrix} \quad (\text{cf. } (3.8))$$

将 $\beta = 0$ 代入方程。

- (b) 证明如果 $\beta \neq 0$ 是一个解，那么 $\beta$ 满足

$$X^T X\beta = X^T y - \lambda \frac{\beta}{\|\beta\|_2} \quad (\text{cf. } (3.9)).$$

36. 设 $\nu > 0$。给定 $\beta \in \mathbb{R}^p$ 的初始值，我们重复

$$\gamma := \beta + \nu X^T(y - X\beta) \quad (\text{cf. } (3.10))$$
$$\beta = \left(1 - \frac{\nu\lambda}{\|\gamma\|_2}\right)_+ \gamma \quad (\text{cf. } (3.11))$$

以获得练习 3.8 中 $\beta \in \mathbb{R}^p$ 的最优解，其中 $(u)_+ := \max\{0, u\}$。对于 $\nu$，我们选择 $X^T X$ 的最大特征值的倒数，并构建以下过程。填写空白并定义函数 gr。然后，使用以下过程检查该函数。

```python
def gr(X, y, lam):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    eps = 1
    while eps > 0.001:
        gamma = ## 空白(1) ##
        beta = ## 空白(2) ##
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

```python
n = 100
p = 3
X = randn(n, p)
beta = randn(p)
epsilon = randn(n)
y = 0.1 * X @ beta + epsilon
lambda_seq = np.arange(1, 50, 0.5)
m = len(lambda_seq)
beta_est = np.zeros((m, p))
for i in range(m):
    est = gr(X, y, lambda_seq[i])
    beta_est[i, :] = est
```

```python
plt.xlim(0, 50)
plt.ylim(np.min(beta_est), np.max(beta_est))
plt.xlabel(r"$\lambda$")
plt.ylabel("系数")
labels = ["系数_1", "系数_2", "系数_3"]
for i in range(p):
    plt.plot(lambda_seq, beta_est[:, i], label="{}".format(labels[i]))
plt.legend(loc="upper_right")
plt.show()
```

37. 我们将常数 $L$ 视为 Lipschitz 常数，并满足

$$(x - y)^T \nabla^2 g(z)(x - y) \le L \|x - y\|_2^2 \quad (\text{cf. } (3.15)) \quad (3.34)$$

对于任意 $x, y, z \in \mathbb{R}^p$。证明当 $g(z) = \frac{1}{2} \|y - Xz\|^2$ 时，Lipschitz 常数至多是 $X^T X$ 的最大特征值。

38. 我们修改练习 3.8 (ISTA) 如下，以获得更好的性能 (FISTA)。设 $\{\alpha_t\}$ 是一个序列，其中 $\alpha_1 = 1$ 且 $\alpha_{t+1} := (1 + \sqrt{1 + 4\alpha_t^2})/2$。我们生成 $\{\beta\}$ 和 $\{\gamma\}$，使得 $\beta_0 \in \mathbb{R}^p$, $\gamma_1 = \beta_0$, $\beta_t = p(\gamma_t)$

$$\gamma_{t+1} = \beta_t + \frac{\alpha_t - 1}{\alpha_{t+1}}(\beta_t - \beta_{t-1}) \quad (\text{cf. } (3.20))$$

(迭代收缩阈值算法，ISTA)。

- (a) 基于归纳法证明 $\alpha_t \ge (t + 1)/2$。
- (b) 填写下面程序中的空白，将练习 3.8 中的函数 $g_T$ 替换为 fista，并检查是否获得相同的执行结果。

```python
def fista(X, y, lam):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    alpha = 1
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    gamma = np.zeros(p)
    eps = 1
    while eps > 0.001:
        w = ## 空白(1) ##
        beta = ## 空白(2) ##
        alpha_old = copy.copy(alpha)
        alpha = (1 + np.sqrt(1 + 4 * alpha**2)) / 2
        gamma = beta + (alpha_old - 1) / alpha * (beta - beta_old)
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

39. 为了比较 ISTA 和 FISTA 之间的效率，我们构建以下程序。填写空白，并执行该过程以检查差异。

## 40. 我们考虑将单组的组 Lasso 过程扩展到 $K$ 组的情况，类似于坐标下降法的过程，以获得以下问题的解

$$\frac{1}{2} \sum_{i=1}^N (y_i - \sum_{k=1}^J z_{i,k} \theta_k)^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2 \quad (\text{cf. } (3.1)). \quad (3.35)$$

填空并构建组 Lasso。然后，执行以下过程的函数以检验其行为。

```python
def group_lasso(z, y, lam=0):
    J = len(z)
    theta = []
    for i in range(J):
        theta.append(np.zeros(z[i].shape[1]))
    for m in range(10):
        for j in range(J):
            r = copy.copy(y)
            for k in range(J):
                if k != j:
                    r = r - ## Blank(1) ##
            theta[j] = ## Blank(2) ##
    return theta
```

```python
n = 100
J = 2
u = randn(n)
v = u + randn(n)
s = 0.1 * randn(n)
t = 0.1 * s + randn(n)
y = u + v + s + t + randn(n)
z = []
z = np.array([np.array([u, v]).T, np.array([s, t]).T])
lambda_seq = np.arange(0, 500, 10)
m = len(lambda_seq)
beta = np.zeros((m, 4))
for i in range(m):
    est = group_lasso(z, y, lambda_seq[i])
    beta[i, :] = np.array([est[0][0], est[0][1], est[1][0], est[1][1]])
plt.xlim(0, 500)
plt.ylim(np.min(beta), np.max(beta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["Group_1", "Group_1", "Group_2", "Group_2"]
cols = ["red", "blue"]
lins = ["solid", "dashed"]
for i in range(4):
    plt.plot(lambda_seq, beta[:, i], color=cols[i//2],
             linestyle=lins[i % 2], label="{}".format(labels[i]))
plt.legend(loc="upper_right")
plt.axvline(0, color="black")
```

## 41. 为了不仅在组内实现稀疏性，而且在组间也实现稀疏性，我们将公式 (3.35) 扩展为

$$\frac{1}{2} \sum_{i=1}^{N} (y_i - \sum_{k=1}^{K} z_{i,k} \theta_k)^2 + \lambda \sum_{k=1}^{K} \{(1-\alpha) \|\theta_k\|_2 + \alpha \|\theta_k\|_1\} \quad (0 < \alpha < 1) \quad (\text{cf. } (3.21))$$

(3.36)

（稀疏组 Lasso）。在普通组 Lasso 中，活跃组仅包含活跃变量，而在稀疏组 Lasso 中，它可能包含非活跃变量。换句话说，稀疏组 Lasso 扩展了组 Lasso，并允许活跃组包含非活跃变量。

(a) 证明 (3.36) 中除乘以 $(1 - \alpha)$ 的项外的最小值为

$$\theta_k = S_{\lambda\alpha} \left( \sum_{i=1}^N z_{i,k} r_{i,k} \right) / \sum_{i=1}^N z_{i,k}^2$$

(b) 证明 $\theta_j = 0$ 为解的充要条件是

$$\lambda(1 - \alpha) \ge \left\| S_{\lambda\alpha} \left( \sum_{i=1}^N z_{i,k} r_{i,k} \right) \right\|_2.$$

(c) 证明普通组 Lasso 的更新公式

$$\beta \leftarrow \left( 1 - \frac{\nu\lambda}{\|\gamma\|_2} \right)_+ \gamma$$ 在扩展设定下变为

$$\beta \leftarrow \left( 1 - \frac{\nu\lambda(1 - \alpha)}{\|S_{\lambda\alpha}(\gamma)\|_2} \right)_+ S_{\lambda\alpha}(\gamma) \quad (\text{cf. (3.23)}) \quad (3.37)$$

## 42. 我们构建一个实现稀疏组 Lasso 的函数。填空，并执行练习 3.8 中的过程以检验其有效性。

```python
def sparse_gr(X, y, lam, alpha):
    p = X.shape[1]
    nu = 1 / np.max(np.linalg.eigvals(X.T @ X))
    beta = np.zeros(p)
    beta_old = np.zeros(p)
    eps = 1
    while eps > 0.001:
        gamma = beta + nu * X.T @ (y - X @ beta)
        delta = soft_th(lam * alpha, gamma)
        beta = np.zeros(p)
        if np.linalg.norm(delta, 2) > 0:
            beta = ## Blank(1) ##
        eps = np.max(np.abs(beta - beta_old))
        beta_old = copy.copy(beta)
    return beta
```

```python
def sparse_group_lasso(z, y, lam=0, alpha=0):
    J = len(z)
    theta = []
    for i in range(J):
        theta.append(np.zeros(z[i].shape[1]))
    for m in range(10):
        for j in range(J):
            r = copy.copy(y)
            for k in range(J):
                if k != j:
                    r = r - z[k] @ theta[k]
            theta[j] = ## Blank(2) ##
    return theta
```

## 43. 我们考虑某些组重叠的情况。例如，组是 $\{1, 2, 3\}, \{3, 4, 5\}$ 而不是 $\{1, 2\}, \{3, 4\}, \{5\}$。我们准备变量 $\theta_1, \dots, \theta_K \in \mathbb{R}^p$，使得 $\mathbb{R}^p \ni \beta = \sum_{k=1}^K \theta_k$（参见例 31），并从数据 $X \in \mathbb{R}^{N \times p}$, $y \in \mathbb{R}^N$ 中找到使以下式子最小化的 $\beta$ 值

$$\frac{1}{2} \|y - X \sum_{k=1}^K \theta_k\|_2^2 + \lambda \sum_{k=1}^K \|\theta_k\|_2$$

我们将 $X \in \mathbb{R}^5$ 的前三列和后三列分别写为 $X_1 \in \mathbb{R}^3$ 和 $X_2 \in \mathbb{R}^3$，并令

$$\theta_1 = \begin{bmatrix} \beta_1 \\ \beta_2 \\ \beta_{3,1} \\ 0 \\ 0 \end{bmatrix}, \quad \theta_2 = \begin{bmatrix} 0 \\ 0 \\ \beta_{3,2} \\ \beta_4 \\ \beta_5 \end{bmatrix} \quad (\beta_3 = \beta_{3,1} + \beta_{3,2}).$$

用 $\theta_1, \theta_2, X_1, X_2, y, \lambda$ 分别表示与 $\theta_1 = 0$, $\theta_2 = 0$ 等价的条件。

*提示* 对要最小化的方程关于 $\beta_1, \beta_2, \beta_{3,1}, \beta_{3,2}, \beta_4, \beta_5$ 求导。

## 44. 从观测值 $X \in \mathbb{R}^{N \times p}$, $\beta \in \mathbb{R}^{p \times K}$, 和 $y \in \mathbb{R}^{N \times K}$ 中，我们找到使以下式子最小化的 $\beta \in \mathbb{R}^{p \times K}$

$$L(\beta) := L_0(\beta) + \lambda \sum_{j=1}^p \|\beta_j\|_2$$

其中

$$L_0(\beta) := \frac{1}{2} \sum_{i=1}^N \sum_{k=1}^K (y_{i,k} - \sum_{j=1}^p x_{i,j} \beta_{j,k})^2.$$

证明

$$\hat{\beta}_j = \frac{1}{\sum_{i=1}^N x_{i,j}^2} \left( 1 - \frac{\lambda}{\|\sum_{i=1}^N x_{i,j} r_i^{(j)}\|_2} \right)_+ \sum_{i=1}^N x_{i,j} r_i^{(j)}$$

是解。

## 45. 从观测值 $(x_1, y_1), \dots, (x_N, y_N) \in \mathbb{R} \times \mathbb{R}$ 中，我们用 $f_1(x_i) + f_2(x_i)$ 回归 $y_i$。令

$$f_1(x; \alpha, \beta) = \alpha + \beta x$$
$$f_2(x; p, q, r) = p \cos x + q \cos 2x + r \cos 3x$$

且 $J = 2, p_1 = 2, p_2 = 3$。为此，我们从以下式子中获得 $\theta_1 = [\alpha, \beta]^T, \theta_2 = [p, q, r]^T$

$$z_1 = \begin{bmatrix} 1 & x_1 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}, \quad z_2 = \begin{bmatrix} \cos x_1 & \cos 2x_1 & \cos 3x_1 \\ \vdots & \vdots & \vdots \\ \cos x_N & \cos 2x_N & \cos 3x_N \end{bmatrix}.$$

填空，并执行该过程。

```python
n = 100
J = 2
x = randn(n)
y = x + np.cos(x)
z = [np.array([np.ones(n), x]).T,
     np.array([np.cos(x), np.cos(2*x), np.cos(3*x)]).T]
lambda_seq = np.arange(1, 200, 5)
m = len(lambda_seq)
beta = np.zeros((m, 5))
for i in range(m):
    est = ## Blank (1)##
    beta[i, :] = np.array([est[0][0], est[0][1],
                            est[1][0], est[1][1], est[1][2]])
```

```python
plt.xlim(0, 200)
plt.ylim(np.min(beta), np.max(beta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
labels = ["1", "$x$", r"$\cos x$", r"$\cos 2x$", r"$\cos 3x$"]
cols = ["red", "blue"]
lins = ["solid", "dashed", "dashdot"]
plt.plot(lambda_seq, beta[:, 0], color=cols[0], linestyle=lins[0],
         label="{}".format(labels[0]))
plt.plot(lambda_seq, beta[:, 1], color=cols[0], linestyle=lins[1],
         label="{}".format(labels[1]))
plt.plot(lambda_seq, beta[:, 2], color=cols[1], linestyle=lins[0],
         label="{}".format(labels[2]))
plt.plot(lambda_seq, beta[:, 3], color=cols[1], linestyle=lins[1],
         label="{}".format(labels[3]))
plt.plot(lambda_seq, beta[:, 4], color=cols[1], linestyle=lins[2],
         label="{}".format(labels[4]))
plt.legend(loc="upper_right")
plt.axvline(0, color="black")
```

## 46. 以下函数 `gr_multi_lasso` 估计具有多个值的逻辑回归的系数。填空，并检查该过程是否运行。

```python
from sklearn.datasets import load_iris
```

## 第4章
融合套索

融合套索是寻找使以下表达式最小化的 $\theta_1, \dots, \theta_N$ 的问题：

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=1}^{N-1} |\theta_i - \theta_{i+1}| \quad (4.1)$$

给定观测值 $y_1, \dots, y_N$ 和常数 $\lambda > 0$。
输出 $\theta_1, \dots, \theta_N$ 分别接近 $y_1, \dots, y_N$，并且如果 $y_i, y_{i+1}$ 的值接近，则 $\theta_i, \theta_{i+1}$ 会取相同的值（图 4.1）。那么，对于 $i = 1, \dots, N - 1$，$\lambda > 0$ 的值越大，对 $\theta_i \neq \theta_{i+1}$ 的惩罚就越大，这意味着 $\theta_i = \theta_{i+1}$ 的可能性更高；特别是当 $y_i, y_{i+1}$ 接近时。如果 $\lambda$ 无限大，我们有 $\theta_1 = \dots = \theta_N$。我们将公式扩展为寻找使以下表达式最小化的 $\theta_1, \dots, \theta_N$：

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \mu \sum_{i=1}^N |\theta_i| + \lambda \sum_{i=1}^{N-1} |\theta_i - \theta_{i+1}| \quad (4.2)$$

给定 $\mu, \lambda \ge 0$（稀疏融合套索）。扩展的设置同时惩罚 $\theta_i$ 的大小以及差值 $\theta_i - \theta_{i+1}$。另一个扩展是观测值 $y_1, \dots, y_N$ 可能处于 $p \ge 1$ 维空间中，其中差值 $\theta_i - \theta_{i+1}$ 通过（$p$ 维）$L2$ 范数来评估。

### 4.1 融合套索的应用

在深入探讨融合套索过程的内部机制之前，我们概述其应用并直观地把握其概念。

图 4.1 融合套索。如果维度为一，相邻观测值 $y_i$ 接近，并且它们共享相同的 $\theta_i$，例如上面的 $\{y_2, y_3, y_4\}$ 和 $\{y_5, y_6\}$

![](img/b3e5497dae0cef2e187245150cf9b652_124_0.png)

**示例 35** 我们通过融合套索分析比较基因组杂交（CGH）数据。https://web.stanford.edu/hastie/StatLearnSparsity_files/DATA/cgh.html

CGH 是一种分子细胞遗传学方法，用于分析测试样本与参考样本（无需培养细胞）的 DNA 中相对于倍性水平的拷贝数变异（CNVs）。我们对 $\lambda = 0.1, 1, 10, 100$ 进行 CNVs 平滑处理（图 4.2）。

```python
# 使用本章将定义的 fused 函数
df = np.loadtxt("cgh.txt", delimiter="\t")
y = df
n = len(y)
lam = 1
soln = fused(y, lam)
plt.xlabel("Gene_#")
plt.ylabel("Ratio__(log)___")
plt.scatter(np.arange(n), y, s=1)
plt.plot(soln, color="red")
```

对于多维情况，令 $V = \{1, 2, \ldots, N\}$ 和 $E$（$\{\{i, j\} \mid i, j \in V, i \neq j\}$ 的子集）分别为顶点集和边集，并假设 $y_i$ 位于顶点 $i$。我们将融合套索问题表述为最小化以下量：

$$\frac{1}{2} \sum_{i=1}^{N} (y_i - \theta_i)^2 + \lambda \sum_{\{i, j\} \in E} |\theta_i - \theta_j| \quad (4.3)$$

给定 $\lambda \geq 0$。我们考虑一对 $i, j \in V$ 且 $\{i, j\} \in E$ 是否通过融合套索过程连接。如果边在一维中连接，它就是原始的融合套索。

**示例 36** 对于 2020 年在日本传播的新型冠状病毒，展示了截至 2020 年 6 月 9 日各都道府县的感染人数。首先，考虑当都道府县彼此相邻时融合套索的连通性。对于 $\lambda = 50$，我们观察到感染人数的差异，但对于 $\lambda = 150$ 或更高，仅强调了感染已扩散的地区，如东京和北海道。在程序中，从邻接矩阵（如果都道府县 $i, j$ 相邻则为 1，否则为 0）开始，列数为 47，并在每一行生成一个具有与相邻边相同行数的矩阵 $D$，其中相邻都道府县之一的值为 1，另一个的值为 $-1$（多维融合套索在第 4.4 节详细描述）。

```python
from japanmap import pref_names, pref_code, picture
from pylab import rcParams
```

```python
# 我们可以通过更改此函数来更改颜色
def rgb(minimum, maximum, value):
    minimum, maximum = float(minimum), float(maximum)
    ratio = 2 * (value - minimum) / (maximum - minimum)
    r = 255
    g = int(max(0, 255 * (ratio / 2)))
    b = 0
    return r, g, b
```

```python
# 使用本章将定义的 admm 函数
lam = 50
mat = np.loadtxt("adj.txt", delimiter=",")
y = np.loadtxt("2020_6_9.txt", delimiter=",")
u = []; v = []
for i in range(46):
    for j in range(i+1, 47):
        if mat[i, j] == 1:
            u.append(i); v.append(j)
m = len(u)
D = np.zeros((m, 47))
for k in range(m):
    D[k, u[k]] = 1; D[k, v[k]] = -1
z = admm(y, D, lam)
cc = np.round((10 - np.log(z)) * 2 - 1)
min_cc = np.min(cc); max_cc = np.max(cc)
data = {}
for i in range(47):
    data[i+1] = rgb(min_cc, max_cc, cc[i])
```

```python
rcParams["figure.figsize"] = 8, 8
plt.imshow(picture())
plt.imshow(picture(data))
```

**示例 37** 融合套索不仅可以显示变量邻接之间的差异，还可以显示二阶差分 $\theta_i - 2\theta_{i+1} + \theta_{i+2}$、三阶差分 $\theta_i - 3\theta_{i+1} + 3\theta_{i+2} - \theta_{i+3}$ 等。差分可以在多个层次上引入，这称为趋势滤波（图 4.4）。

我们通过阶数 $k = 1, 2, 3, 4$ 的趋势滤波对添加了噪声的 $\sin \theta, 0 \le \theta \le 2\pi$ 数据进行平滑处理。此输出如图 4.3 所示。

```python
n = 50
x = np.array(range(n))
y = np.sign(x / n * 2 * np.pi) + randn(n)
lam = 1
```

**图 4.2** 示例 35 的执行。应用融合套索，我们使 CGH 数据平滑。对于第一个图，我们绘制了所有基因的 CGH 平滑结果，对于其下方的三个图，我们绘制了前五十个基因在 λ = 0.1, 1, 10 时的平滑结果。我们观察到 λ 越大，生成的线越平滑（越不敏感）

**图 4.3** 示例 36 的执行。以颜色显示了 2020 年截至 6 月 9 日新型冠状病毒感染人数。当 $\lambda = 150$（右）时，可以观察到少数地区之间的差异，例如东京和北海道，这些地区在 4 月宣布的紧急状态持续时间比其他都道府县更长。然而，当 $\lambda = 50$（左）时，可以观察到较小的差异

```python
def k_order(n, k):
    D = np.zeros((n-1, n))
    for i in range(n-1):
        D[i, i] = 1
        D[i, i+1] = -1
    for j in range(1, k):
        DD = np.zeros((n-j-1, n-j))
        for i in range(n-j-2):
            DD[i, i] = 1
            DD[i, i+1] = -1
        D = np.dot(DD, D)
    return D
```

```python
# 使用本章将定义的 admm 函数
k = 4
D = k_order(n, k)
soln = admm(y, D, lam)
plt.xlabel("position")
plt.ylabel("trend_filtering_estimate")
plt.scatter(np.arange(n), y, s=1)
plt.plot(soln, color="red")
```

### 4.2 通过动态规划求解融合Lasso

求解融合Lasso问题有多种方法。我们考虑基于动态规划[14]的解法。为了找到使(4.1)最小化的 $\theta_1, \dots, \theta_N$，我们首先推导关于 $\theta_1$ 的条件，使得最优的 $\theta_2, \dots, \theta_N$ 可以被确定。在这种情况下，我们需要最小化

$$h_1(\theta_1, \theta_2) := \frac{1}{2}(y_1 - \theta_1)^2 + \lambda|\theta_2 - \theta_1|$$

但 $\theta_2$ 仍然存在。那么，当 $\theta_2$ 的值已知时，$\theta_1$ 的值为

$$\hat{\theta}_1(\theta_2) = \begin{cases} y_1 - \lambda, & y_1 > \theta_2 + \lambda \\ \theta_2, & |y_1 - \theta_2| \le \lambda \\ y_1 + \lambda, & y_1 < \theta_2 - \lambda \end{cases}$$

关于 $\theta_2$ 的最优条件是最小化

$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \theta_1| + \lambda|\theta_3 - \theta_2|.$$

此时，变量 $\theta_1, \theta_3$ 仍然存在，但如果我们用 $\hat{\theta}_1(\theta_2)$ 替换 $\theta_1$，那么当已知 $\theta_3$ 时，使下式最小化的 $\theta_2$ 的值，即 $\hat{\theta}_2(\theta_3)$，可以表示为 $\theta_3$ 的函数。

$$h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3) := \frac{1}{2}(y_1 - \hat{\theta}_1(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \hat{\theta}_1(\theta_2)| + \lambda|\theta_3 - \theta_2|$$

由于 $\hat{\theta}_1(\theta_2)$ 可以通过 $\theta_3$ 的函数 $\hat{\theta}_2(\theta_3)$ 来表示，我们将其写作 $\hat{\theta}_1(\theta_3)$。如果我们继续这个过程，那么 $\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N)$ 将作为 $\theta_N$ 的函数被获得。如果我们将它们代入(4.1)，那么问题就简化为最小化

$$h_N(\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N), \theta_N, \theta_N)$$
$$:= \frac{1}{2} \sum_{i=1}^{N-1} (y_i - \hat{\theta}_i(\theta_N))^2 + \frac{1}{2}(y_N - \theta_N)^2 + \lambda \sum_{i=1}^{N-2} |\hat{\theta}_i(\theta_N) - \hat{\theta}_{i+1}(\theta_N)| + \lambda|\hat{\theta}_{N-1}(\theta_N) - \theta_N|$$

(4.4)

关于 $\theta_N$。假设我们已经成功获得了(4.4)的最优解 $\theta_N = \theta_N^*$。那么，$\theta_{N-1}^* := \hat{\theta}_{N-1}(\theta_N^*)$ 可以从 $\theta_N^*$ 的值得出，$\theta_{N-2}^* = \hat{\theta}_{N-2}(\theta_{N-1}^*)$ 可以从 $\theta_{N-1}^*$ 得出，依此类推，以获得使(4.1)最小化的 $\theta_1^*, \dots, \theta_N^*$。我们推迟求解关于 $\theta_1, \dots, \theta_{N-1}$ 的方程，而是在获得解 $\theta_N = \theta_N^*$ 之后，首先反向求解 $\theta_{N-1} = \theta_{N-1}^*, \dots, \theta_1 = \theta_1^*$。这种通用策略称为动态规划。

除了 $i=1$ 的情况外，找到函数 $\hat{\theta}_i(\theta_{i+1})$ 似乎并不容易。然而，存在 $L_i, U_i, i=1, \dots, N-1$ 使得

$$\hat{\theta}_i(\theta_{i+1}) = \begin{cases} L_i, & \theta_{i+1} < L_i \\ \theta_{i+1}, & L_i \le \theta_{i+1} \le U_i \\ U_i, & U_i < \theta_{i+1} \end{cases}$$

在实际过程中，我们以反向方式找到 $\theta_N$ 的最优值 $\theta_N^*$ 以及剩余的 $\theta_i^* = \hat{\theta}_i(\theta_{i+1}^*), i=N-1, \dots, 1$。详细信息请参见附录。根据该过程，我们有以下命题。

**命题 10** (Johnson [14]) *通过动态规划计算融合Lasso的算法在 $O(N)$ 时间内完成。*

基于上述讨论，我们构建一个计算融合Lasso的函数。

```python
def clean(z):
    m = len(z)
    j = 1
    while (z[0] >= z[j] and j < m-1):
        j = j + 1
    k = m - 2
    while (z[m-1] <= z[k] and k > 0):
        k = k - 1
    if j > k:
        return z[[0, m-1]]
    else:
        z_append = np.append(z[j:(k+1)], z[m-1])
        return np.append(z[0], z_append)
```

```python
def G(i, theta, L, U, lam):
    if i == 0:
        return theta - y[0]
    elif (theta > L[i-1] and theta < U[i-1]):
        return G(i-1, theta, L, U, lam) + theta - y[i]
    elif theta >= U[i-1]:
        return lam + theta - y[i]
    else:
        return -lam + theta - y[i]
```

```python
def fused(y, lam):
    if lam == 0:
        return y
    n = len(y)
    L = np.zeros(n-1)
    U = np.zeros(n-1)
    theta = np.zeros(n)
    L[0] = y[0] - lam
    U[0] = y[0] + lam
    z = [L[0], U[0]]
    if n > 2:
        for i in range(1, n-1):
            z = np.append(y[i] - 2*lam, z)
            z = np.append(z, y[i] + 2*lam)
            z = clean(z)
            m = len(z)
            j = 0
            while G(i, z[j], L, U, lam) + lam <= 0:
                j = j + 1
            if j == 0:
                L[i] = z[m-1]
                j = 1
            else:
                L[i] = z[j-1] - ((z[j] - z[j-1]) * (G(i, z[j-1], L, U, lam) + lam) / (-G(i, z[j-1], L, U, lam) + G(i, z[j], L, U, lam)))
            k = m - 1
            while G(i, z[k], L, U, lam) - lam >= 0:
                k = k - 1
            if k == m - 1:
                U[i] = z[0]
                k = m - 2
            else:
                U[i] = z[k] - ((z[k+1] - z[k]) * (G(i, z[k], L, U, lam) - lam)
                                / (-G(i, z[k], L, U, lam) + G(i, z[k+1], L, U, lam)))
                z = z[j:(k+1)]
                z = np.append(L[i], z)
                z = np.append(z, U[i])
            z = np.append(y[n-1] - lam, z)
            z = np.append(z, y[n-1] + lam)
            z = clean(z)
            m = len(z)
            j = 0
            while (G(n-1, z[j], L, U, lam) <= 0 and j < m-1):
                j = j + 1
            if j == 0:
                theta[n-1] = z[0]
            else:
                theta[n-1] = (z[j-1]
                                - ((z[j] - z[j-1]) * G(n-1, z[j-1], L, U, lam)
                                    / (-G(n-1, z[j-1], L, U, lam) + G(n-1, z[j], L, U, lam))))
            for i in range(n-1, 0, -1):
                if theta[i] < L[i-1]:
                    theta[i-1] = L[i-1]
                elif theta[i] > U[i-1]:
                    theta[i-1] = U[i-1]
                else:
                    theta[i-1] = theta[i]
            return theta
```

```python
lam = 1
n = 10
y = sorted(randn(n))
print(fused(y, lam))
```

我们还考虑最小化(4.2)而非(4.1)（稀疏融合Lasso），这不仅平滑了相邻数据，还对 $\theta_1, \dots, \theta_N$ 进行正则化以抑制其大小。

实际上，我们通常考虑 $\mu = 0$ 下的融合Lasso。虽然这在很大程度上是因为我们不关心 $\theta = [\theta_1, \dots, \theta_N]$ 的大小，但我们还有另一个合理的动机：扩展设置下的解可以从非扩展设置下的解获得。

> **命题 11** (Friedman et al. [10]) 设 $\theta(0)$ 是 $\mu = 0$ 下的解 $\theta \in \mathbb{R}^N$。那么，$\mu > 0$ 下的解 $\theta = \theta(\mu)$ 由 $\mathcal{S}_\mu^N(\theta(0))$ 给出，其中 $\mathcal{S}_\mu^N : \mathbb{R}^N \to \mathbb{R}^N$ 的第 $i = 1, \dots, N$ 个元素是 $\mathcal{S}_\mu(z_i)$，对于 $z = [z_1, \dots, z_N]^T$（参见(1.11)）。

证明请参见附录。

### 4.3 LARS

为了理解下一节介绍的Lasso对偶算法，我们考虑一种称为LARS（最小角回归；Efron et al. [9]）的稀疏估计处理方法。LARS是一种执行与Lasso相同处理的稀疏估计算法，但由于其计算量对于变量数 $p$ 是 $O(p^2)$，因此实践中通常使用Lasso。然而，LARS执行类似于Lasso的处理，易于理论分析，并且据说富有启发性。

在线性Lasso中，我们确定最大的 $\lambda$，使得至少一个系数非零。那么，这样的 $\lambda$ 是变量 $j_1$ 的 $\langle x^{(j_1)}, y \rangle$ 的最大绝对值 $\lambda_1$，如果平方损失 $\|y - X\beta\|^2$（第一项）没有除以 $N$，其中 $x^{(j)}$ 是 $X \in \mathbb{R}^{N \times p}$ 的第 $j$ 列，$y \in \mathbb{R}^N$。

LARS定义了一个分段线性向量 $\beta(\lambda)$（图4.5）：假设我们已经获得了 $\lambda_1, \dots, \lambda_k$，$\beta_0 = 0$，$\beta_1, \dots, \beta_{k-1}$，以及 $\mathcal{S} = \{j_1, \dots, j_k\}$，其中 $k \ge 1$。那么，

1. 定义 $\Delta_k$，使得前 $k$ 个元素非零，其余 $p - k$ 个元素为零。
2. 定义
$$\beta(\lambda) = \beta_{k-1} + (\lambda_k - \lambda)\Delta_k .$$
以及
$$r(\lambda) = y - X\beta(\lambda)$$
对于 $\lambda \le \lambda_k$。
3. 寻找最大的 $\lambda_{k+1} \le \lambda_k$ 和 $j_{k+1} \notin \mathcal{S}$，使得 $\langle x^{(j_{k+1})}, r(\lambda_{k+1}) \rangle$ 的绝对值为 $\lambda_{k+1}$，并将 $j_k$ 加入活动集 $\mathcal{S}$。
4. 将 $\beta(\lambda)$ 和 $r(\lambda)$ 的范围限制为 $\lambda_{k+1} \le \lambda$，并定义 $\beta_k := \beta(\lambda_{k+1})$。

注意，对于第三步，如果我们定义 $u_j := \langle x_j, r_k - \lambda_k X \Delta_k \rangle$ 和 $v_j := \langle x_j, X \Delta_{k-1} \rangle$，其中 $r_k := y - X\beta_{k-1}$，我们选择 $j \notin \mathcal{S}$ 中最大的 $t_j := \frac{u_j}{v_j \pm 1}$ 作为 $\lambda_{k+1}$。

如果我们选择
$$\Delta_k := \left[ \begin{array}{c} (X_S^T X_S)^{-1} X_S^T r_k / \lambda_k \\ 0 \end{array} \right],$$
那么对于 $k = 1, \dots, p$，当 $\lambda \le \lambda_k$ 时，我们有 $\langle x^{(j_k)}, y \rangle = \lambda$，其中 $X_S \in \mathbb{R}^{N \times k}$ 是由 $j \in S$ 的 $x^{(j)}$ 组成的 $X$ 的子矩阵。

事实上，根据 (4.6)，如果我们定义 $H_S := X_S(X_S^T X_S)^{-1} X_S^T$，那么我们有
$$r(\lambda) = r_k - \left( 1 - \frac{\lambda}{\lambda_k} \right) H_S r_k = (I - H_S)r_k + \frac{\lambda}{\lambda_k} H_S r_k$$
成立。此外，根据 $\langle x^{(j)}, r_k \rangle = \pm \lambda_k$ 和 $(x^{(j)})^T H_S = (H_S x^{(j)})^T = (x^{(j)})^T$，我们有
$$\langle x^{(j)}, r(\lambda) \rangle = \langle x^{(j)}, (I - H_S)r_k + \frac{\lambda}{\lambda_k} H_S r_k \rangle = 0 + \frac{\lambda}{\lambda_k} \langle x^{(j)}, r_k \rangle = \pm \lambda.$$
换句话说，在 LARS 中，一旦一个变量加入活动集，它们就保持相同的关系 $\langle x^{(j)}, r(\lambda) \rangle = \pm \lambda$，直到 $\lambda = 0$。

例如，在 Python 中，我们可以构建以下过程。

```python
def lars(X, y):
    n, p = X.shape
    X_bar = np.zeros(p)
    for j in range(p):
        X_bar[j] = np.mean(X[:, j])
        X[:, j] = X[:, j] - X_bar[j]
    y_bar = np.mean(y)
    y = y - y_bar
    scale = np.zeros(p)
    for j in range(p):
        scale[j] = np.sqrt(np.sum(X[:, j] * X[:, j]) / n)
        X[:, j] = X[:, j] / scale[j]
    beta = np.zeros((p+1, p))
    lambda_seq = np.zeros(p+1)
    for j in range(p):
        lam = np.abs(np.sum(X[:, j] * y))
        if lam > lambda_seq[0]:
            j_max = j
            lambda_seq[0] = lam
    r = copy.copy(y)
    f_s = list(range(p))
    index = [j_max]
    Delta = np.zeros(p)
    for k in range(1, p):
        sub_s = list(set(f_s) - set(index))
        Delta[index] = (np.linalg.inv(X[:, index].T @ X[:, index])) @ X[:, index].T @ r / lambda_seq[k-1]
        u = X[:, sub_s].T @ (r - lambda_seq[k-1] * X @ Delta)
        v = -X[:, sub_s].T @ (X @ Delta)
        t = u / (v+1)
        for i in range(0, p-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                i_max = i
        t = u / (v-1)
        for i in range(0, p-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                i_max = i
        j = sub_s[i_max]
        index.append(j)
        beta[k, :] = beta[k-1, :] + (lambda_seq[k-1] - lambda_seq[k]) * Delta
        r = y - X @ beta[k, :]
    for k in range(p+1):
        for j in range(p):
            beta[k, j] = beta[k, j] / scale[j]
    return([beta, lambda_seq])
```

示例 38 我们将 LARS 应用于第 1 章中应用过 Lasso 的美国犯罪数据。尽管 $\lambda$ 的尺度不同，但它们具有相似的形状（图 4.6）。该图通过上述函数和以下过程显示。

```python
df = np.loadtxt("crime.txt", delimiter="\t")
X = df[:, 2:7]
y = df[:, 0]
res = lars(X, y)
beta, lambda_seq = res
p = beta.shape[1]
```

```python
plt.xlim(0, 8000)
plt.ylim(-7.5, 15)
plt.xlabel(r"$\lambda$")
plt.title(r"Coefficients for each $\lambda$")
labels = ["annual police funding", "% of people 25 years+ with 4 yrs. of high school",
          "% of 16--19 year-olds not in highschool and not highschool graduates",
          "% of people 25 years+ with at least 4 years of college"]
cols = ["black", "red", "green", "blue", "cyan"]
for i in range(0, 5):
    plt.plot(lambda_seq[0:p], beta[0:p, i], color=cols[i],
             label="{}".format(labels[i]))
plt.legend(loc="upper right")
```

### 4.4 对偶 Lasso 问题与广义 Lasso

在本节中，我们以不同于基于动态规划的方法来求解融合 Lasso。尽管该方法对于 $N$ 个观测值需要 $O(N^2)$ 的时间，但它可以解决更一般的融合 Lasso 问题。首先，我们引入对偶 Lasso 问题 [29] 的概念。

### LARS（美国犯罪数据）

![](img/b3e5497dae0cef2e187245150cf9b652_135_0.png)

图 4.6 我们将 LARS 应用于美国犯罪数据，并观察到它们具有相似的形状

示例 39 给定观测值 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及参数 $\lambda > 0$，我们寻找使下式最小化的 $\beta \in \mathbb{R}^p$

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|\beta\|_1 \quad (4.7)$$

（线性回归 Lasso），其中第一项没有除以 $N$（可以认为 $N$ 包含在 $\lambda$ 中），这是最小化

$$\frac{1}{2} \|r\|_2^2 + \lambda \|\beta\|_1$$

其中 $r := y - X\beta$。此外，如果我们把 $\alpha \in \mathbb{R}^N$ 看作拉格朗日系数向量，那么问题就简化为最小化

$$L(\beta, r, \alpha) := \frac{1}{2} \|r\|_2^2 + \lambda \|\beta\|_1 - \alpha^T(r - y + X\beta)$$

关于 $\beta$，$r$。因此，如果我们关于 $\beta$，$r$ 最小化它，我们有

$$\min_{\beta \in \mathbb{R}^p} \{-\alpha^T X \beta + \lambda \|\beta\|_1\} = \begin{cases} 0, & \|X^T \alpha\|_\infty \le \lambda \\ -\infty, & \text{otherwise} \end{cases}$$
$$\min_r \left\{ \frac{1}{2} \|r\|_2^2 - \alpha^T r \right\} = -\frac{1}{2} \alpha^T \alpha,$$

其中 $\|X^T \alpha\|_\infty$ 是 $|x_j^T \alpha|$ 的最大值，$x_j$ 是 $X$ 的第 $j$ 列。因此，关于 $\beta$，$r$ 最小化 (4.7) 与在 $\|X^T \alpha\|_\infty \le \lambda$ 条件下关于 $\alpha \in \mathbb{R}^N$ 最大化

$$\frac{1}{2} \{\|y\|_2^2 - \|y - \alpha\|_2^2\} \quad (4.8)$$

，即最小化 $\frac{1}{2} \|y - \alpha\|_2^2$，是等价的。在下文中，前者和后者分别被称为原问题和对偶问题。这个对偶问题涉及选择 $\alpha$ 值，使得 $\|X^T \alpha\|_\infty \le \lambda$（$\alpha$ 被由 $p$ 对平行面组成的多面体包围），并且使到 $y$ 的距离最小。

融合 Lasso 给出了一个例子。对于 $y_1, \dots, y_N \in \mathbb{R}$ 和 $\lambda > 0$，我们希望最小化

$$\frac{1}{2} \|y - \theta\|_2^2 + \lambda \|D\theta\|_1, \quad (4.9)$$

其中 $D = (D_{i,j}) \in \mathbb{R}^{(N-1) \times N}$ 是

$$D_{i,j} = \begin{cases} 1, & j = i \\ -1, & j = i + 1 \\ 0, & \text{otherwise} \end{cases} \quad (4.10)$$

对于 $i = 1, \dots, N - 1$。

同样的思想不仅适用于一维融合 Lasso，也适用于趋势滤波

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} |\theta_i - 2\theta_{i+1} + \theta_{i+2}|$$

及其扩展

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} \left| \frac{\theta_{i+2} - \theta_{i+1}}{x_{i+2} - x_{i+1}} - \frac{\theta_{i+1} - \theta_i}{x_{i+1} - x_i} \right| \quad (4.11)$$

通过修改 $D = \mathbb{R}^{(N-2) \times N}$ 为

$$D_{i,j} = \begin{cases} 1, & j = i \\ -2, & j = i + 1 \\ 1, & j = i + 2 \\ 0, & \text{otherwise} \end{cases} , \quad D_{i,j} = \begin{cases} \frac{1}{x_{i+1} - x_i}, & j = i \\ -\frac{1}{x_{i+1} - x_i} + \frac{1}{x_{i+2} - x_{i+1}}, & j = i + 1 \\ -\frac{1}{x_{i+2} - x_{i+1}}, & j = i + 2 \\ 0, & \text{otherwise} \end{cases} .$$

(4.12)

此外，对于多维情况，如果 (4.3) 中的边由 $m$ 个元素 $\{i_1, j_1\}, \dots, \{i_m, j_m\}$ 组成，那么我们可以构造矩阵 $D \in \mathbb{R}^{m \times N}$，使得对于 $k = 1, \dots, m$，$D_{k,i_k} = 1$，$D_{k,j_k} = -1$，其中 $1 \leq i_k < j_k \leq N$，其余 $N - 2$ 个元素为零。

**示例 40** 我们将融合 Lasso 问题转化为其对偶形式来求解。如果我们令 $D \in \mathbb{R}^{m \times p}$ 且 $\gamma = D\theta$，那么 (4.9) 变为最小化

$$\frac{1}{2} \|y - \theta\|_2^2 + \lambda \|\gamma\|_1$$

关于 $\theta \in \mathbb{R}^p$。如果我们引入拉格朗日乘子 $\alpha$，那么我们有

$$\frac{1}{2} \|y - \theta\|_2^2 + \lambda \|\gamma\|_1 + \alpha^T (D\theta - \gamma) .$$

如果我们通过 $\theta$，$\gamma$ 最小化这个式子，我们有

$$\min_{\theta} \left\{ \frac{1}{2} \|y - \theta\|_2^2 + \alpha^T D\theta \right\} = \frac{1}{2} \|y - D^T \alpha\|_2^2 - \|y\|_2^2$$

(4.13)

$$\min_{\gamma} \{ \lambda \|\gamma\|_1 - \alpha^T \gamma \} = \begin{cases} 0, & \|\alpha\|_{\infty} \leq \lambda \\ -\infty, & \text{otherwise} \end{cases} .$$

因此，对偶问题在 $\|\alpha\|_{\infty} \leq \lambda$ 条件下最小化

$$\frac{1}{2} \|y - D^T \alpha\|_2^2$$

。如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，那么通过将 $\hat{\alpha}$ 代入 (4.13) 的左侧待最小化部分，并对 $\theta$ 求导，我们得到 $\hat{\theta} = y - D^T \hat{\alpha}$，从而获得 $\theta$ 的值。

广义 Lasso 的原问题和对偶问题可以扩展如下：

**命题 12** 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $D \in \mathbb{R}^{m \times p}$（$m \geq 1$），如果原问题涉及寻找使下式最小化的 $\beta \in \mathbb{R}^p$

$$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|D\beta\|_1 ,$$

(4.14)

## 4.4 对偶Lasso问题与广义Lasso

那么对偶问题涉及寻找使以下式子最小化的 $\alpha \in \mathbb{R}^m$

$$\frac{1}{2} \|X(X^T X)^{-1} X^T y - X(X^T X)^{-1} X^T D^T \alpha\|_2^2 \quad (4.15)$$

且满足 $\|\alpha\|_\infty \le \lambda$，其中我们假设 $X^T X$ 是非奇异的。如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，那么 $\beta$ 可以通过 $\hat{\beta} = (X^T X)^{-1}(X^T y - D^T \hat{\alpha})$ 获得。

证明过程请参见附录。

我们考虑通过路径算法（Tibshirani and Taylor 2013）来求解这些问题。该过程求解广义Lasso的对偶问题，并使CRAN包 `genlasso` 在第一部分中得以执行。

为简化起见，我们假设 (4.15) 中的 $X$ 是单位矩阵，且 $DD^T$ 是非奇异的。那么，对于每个 $\lambda \ge 0$，我们考虑寻找使以下式子最小化的 $\alpha$ 值的过程

$$\frac{1}{2} \|y - D^T \alpha\|_2^2 \quad (4.16)$$

且满足 $\|\alpha\|_\infty \le \lambda$。

为此，我们注意到以下数学性质。

**命题 13** (Tibshirani and Taylor 2013) *如果 $\mathbb{R}^{m \times p}$ 满足*

$$(DD^T)_{i,i} \ge \sum_{j \ne i} |(DD^T)_{i,j}| \quad (i, j = 1, \dots, m), \quad (4.17)$$

*那么我们有*

$$\|\alpha_i(\lambda)\|_\infty = \lambda \implies \|\alpha_i(\lambda')\|_\infty = \lambda', \quad \lambda' < \lambda. \quad (4.18)$$

证明过程请参阅论文 (Tibshirani and Taylor [29])。

对于每个 $\lambda$，解 $\hat{\alpha}(\lambda)$ 的每个元素最多为 $\lambda$。路径算法利用了命题13。条件 (4.17) 对于 (4.10) 中的普通融合Lasso是成立的，但对于 (4.12) 则不成立。然而，原始论文考虑了一种处理该情况的推广方法，并且包 `genlasso` 实现了这一思想。本书仅考虑矩阵 $D$ 满足 (4.17) 的情况。

首先，令 $\lambda_1$ 和 $i_1$ 分别为 (4.16) 的最小二乘解 $\hat{\alpha}^{(1)}$ 中元素的最大绝对值及其对应的元素索引 $i$。我们定义序列 $\{\lambda_k\}$、$\{i_k\}$、$\{s_k\}$（$k = 2, \dots, m$）如下：对于 $\mathcal{S} := \{i_1, \dots, i_{k-1}\}$，令 $\lambda_k$ 和 $i_k = i$ 分别为 $\alpha_{-\mathcal{S}}$ 中不属于 $\mathcal{S}$ 的元素 $i$ 的最大绝对值及其索引，其中 $\alpha_{-\mathcal{S}}$ 使下式最小化

$$\frac{1}{2} \|y - \lambda D_{\mathcal{S}}^T s - D_{-\mathcal{S}}^T \alpha_{-\mathcal{S}}\|_2^2. \quad (4.19)$$

如果 $\hat{\alpha}_{i_k} = \lambda_k$，那么 $s_{i_k} = 1$；否则，$s_{i_k} = -1$。这里，$D_{\mathcal{S}} \in \mathbb{R}^{k \times p}$，$\alpha_{\mathcal{S}} \in \mathbb{R}^k$ 由 $D$ 和 $\alpha$ 中对应于 $\mathcal{S}$ 的行组成，而 $D_{-\mathcal{S}} \in \mathbb{R}^{(m-k) \times p}$，$\alpha_{-\mathcal{S}} \in \mathbb{R}^{m-k}$ 由 $D$ 和 $\alpha$ 的其他行组成。

如果我们对 (4.19) 关于 $\alpha_{-\mathcal{S}}$ 求导以使其最小化，我们得到

$$\alpha_k(\lambda) := \{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}(y - \lambda D_{\mathcal{S}}^T s) .$$

我们令 $a_i - \lambda b_i$ 为 (4.20) 右侧第 $i \notin \mathcal{S}$ 个元素，$\lambda_k$ 为使得 $a_i - \lambda b_i = \pm \lambda$ 成立的 $\lambda$，而 $i_k$ 为 $i$。如果 $a_i - \lambda_k b_i = \lambda_k$，那么 $s_k = 1$；否则，$s_k = -1$。如果我们令

$$t_i := \frac{a_i}{b_i \pm 1} = \frac{\{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}y \text{ 的第 } i \text{ 个元素}}{\{D_{-\mathcal{S}}D_{-\mathcal{S}}^T\}^{-1}D_{-\mathcal{S}}D_{\mathcal{S}}^T s \text{ 的第 } i \text{ 个元素} \pm 1} .$$

那么最大值及其对应的 $i$ 分别是 $\lambda_k$ 和 $i_k$，其中 $\hat{\alpha}(\lambda_k)_{i_k}$ 的符号是 $s_k$。然后，我们将 $i_k$ 添加到 $\mathcal{S}$ 中。对于 $j \notin \mathcal{S}$，我们可以从 (4.20) 计算 $\alpha_k(\lambda_k)$。对于 $j \in \mathcal{S}$，我们有 $\alpha_k(\lambda_k) = \lambda_k$。

例如，我们可以构建以下过程。

```python
def fused_dual(y, D):
    m = D.shape[0]
    lambda_seq = np.zeros(m)
    s = np.zeros(m)
    alpha = np.zeros((m, m))
    alpha[0, :] = np.linalg.pinv(D @ D.T) @ D @ y
    for j in range(m):
        if np.abs(alpha[0, j]) > lambda_seq[0]:
            lambda_seq[0] = np.abs(alpha[0, j])
            index = [j]
            if alpha[0, j] > 0:
                s[j] = 1
            else:
                s[j] = -1
    f_s = list(range(m))
    for k in range(1, m):
        sub_s = list(set(f_s) - set(index))
        U = np.linalg.pinv(D[sub_s, :] @ D[sub_s, :].T)
        V = D[sub_s, :] @ D[index, :].T
        u = U @ D[sub_s, :] @ y
        v = U @ V @ s[index]
        t = u / (v+1)
        for i in range(0, m-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                h = i
                r = 1
        t = u / (v-1)
        for i in range(0, m-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                h = i
                r = -1
        alpha[k, index] = lambda_seq[k] * s[index]
        alpha[k, sub_s] = u - lambda_seq[k] * v
        h = sub_s[h]
        index.append(h)
        if r == 1:
            s[h] = 1
        else:
            s[h] = -1
    return [alpha, lambda_seq]
```

如果在函数 `k_order` 中设置 $k = 1$，我们得到对应于普通（一维）融合Lasso的矩阵 $D$。
此外，原始问题的解可以通过以下方式获得
$$\hat{\beta}(\lambda) = y - D^T \hat{\alpha}(\lambda)$$

```python
def fused_prime(y, D):
    alpha, lambda_seq = fused_dual(y, D)
    m = D.shape[0]
    return [np.tile(y, (m, 1)).T - D.T @ alpha.T, lambda_seq]
```

**示例 41** 使用上面介绍的路径算法，我们绘制对偶/原始问题的系数 $\alpha(\lambda)/\hat{\beta}(\lambda)$ 关于 $\lambda$（横轴）的图形。（图 4.7）。

```python
p = 8
m = p - 1
D = (np.eye(p) + np.diag([-1]*(p-1), k=1))[:-1]
y = sorted(randn(p))
```

```python
alpha, lambda_seq = fused_dual(y, D)
lambda_max = np.max(lambda_seq)
alpha_min = np.min(alpha)
alpha_max = np.max(alpha)

plt.xlim(0, lambda_max)
plt.ylim(alpha_min, alpha_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, m):
    plt.plot(lambda_seq, alpha[:, i])
```

```python
beta, lambda_seq = fused_prime(y, D)
beta_min = np.min(beta)
beta_max = np.max(beta)
```

```python
plt.xlim(0, lambda_max)
plt.ylim(beta_min, beta_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, p):
    plt.plot(lambda_seq, beta[i, :])
```

我们现在考虑当矩阵 $D$ 满足 (4.17) 时，包含秩为 $p$ 的设计矩阵 $X \in \mathbb{R}^{N \times p}$ 的一般问题 (4.15)。

### 对偶问题

### 原始问题

![](img/b3e5497dae0cef2e187245150cf9b652_141_0.png)

图 4.7 示例 41 的执行：关于 $p = 8$ 和 $m = 7$ 的对偶（左）和原始（右）问题的解路径。我们为矩阵 $D$ 选择一维融合Lasso。在两条路径中，随着 $\lambda$ 减小，解路径合并。对偶和原始问题的解 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^p$ 分别由七种和八种颜色的线表示。

如果我们令 $\tilde{y} := X(X^T X)^{-1} X^T y$，$\tilde{D} := D(X^T X)^{-1} X^T$，那么问题简化为最小化

$$\frac{1}{2} \|\tilde{y} - \tilde{D}\alpha\|_2^2.$$

例如，我们可以构建以下Python函数。

```python
def fused_dual_general(X, y, D):
    X_plus = np.linalg.inv(X.T @ X) @ X.T
    D_tilde = D @ X_plus
    y_tilde = X @ X_plus @ y
    return fused_dual(y_tilde, D_tilde)
```

```python
def fused_prime_general(X, y, D):
    p = X.shape[1]
    m = D.shape[0]
    X_plus = np.linalg.inv(X.T @ X) @ X.T
    D_tilde = D @ X_plus
    y_tilde = X @ X_plus @ y
    alpha, lambda_seq = fused_dual(y_tilde, D_tilde)
    beta = np.zeros((m, p))
    for k in range(m):
        beta[k, :] = X_plus @ (y.T - D_tilde.T @ alpha[k, :])
    return [beta, lambda_seq]
```

示例 42 当 $D$ 为单位矩阵并表示一维融合 Lasso (4.10) 时，我们展示对偶问题和原始问题的解路径（图 4.8）。对于单位矩阵，我们观察到迄今为止所见的线性 Lasso 路径。然而，对于 (4.10)，设计矩阵不是单位矩阵，路径的性质有所不同。这些执行源于以下问题。

```python
n = 20
p = 10
beta = randn(p+1)
X = randn(n*p).reshape((n, p))
X_0 = np.insert(X, 0, np.ones(n), axis=1)
y = X_0 @ beta + randn(n)
m = p - 1
D = (np.eye(p) + np.diag([-1]*(p-1), k=1))[:-1]
alpha, lambda_seq = fused_dual_general(X, y, D)
```

```python
lambda_max = np.max(lambda_seq)
alpha_min = np.min(alpha)
alpha_max = np.max(alpha)
```

```python
plt.xlim(0, lambda_max)
plt.ylim(alpha_min, alpha_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, m):
    plt.plot(lambda_seq, alpha[:, i])
```

```python
beta, lambda_seq = fused_prime_general(X, y, D)
beta_min = np.min(beta)
beta_max = np.max(beta)
```

```python
plt.xlim(0, lambda_max)
plt.ylim(beta_min, beta_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, p):
    plt.plot(lambda_seq, beta[:, i])
```

一般来说，假设我们最小化如下函数

$g(\beta_1, \dots, \beta_p) + \lambda h(\beta_1, \dots, \beta_p)$

其中 $g, h$ 为凸函数，且 $g$ 可微。那么，如果第二项可分离为凸的 $p$ 个单变量函数，例如 $h(\beta_1, \dots, \beta_p) = \sum_{j=1}^p h_j(\beta_j)$，则已知通过对目标函数关于 $\beta$ 求导得到的更新会收敛到最优值 (Tseng 1988)。

(a) $D$ 单位矩阵

![](img/b3e5497dae0cef2e187245150cf9b652_143_0.png)

(b) $D$ 一维融合 Lasso

![](img/b3e5497dae0cef2e187245150cf9b652_143_1.png)

图 4.8 示例 42 的执行。当设计矩阵不是单位矩阵时，对偶路径和原始路径的解路径。a 当 $D$ 为单位矩阵时，问题简化为线性 Lasso。b 当 $D$ 表示一维融合 Lasso 时，解路径中出现完全不同的形状

然而，融合 Lasso 的原始问题不满足可分离性，我们无法应用坐标下降法。因此，我们考虑动态规划方法和对偶问题。我们考虑另一种解决融合 Lasso 问题的方法。

### 4.5 ADMM

本节考虑一种适用于一般问题的不同方法来解决融合 Lasso。

设 $A \in \mathbb{R}^{d \times m}$，$B \in \mathbb{R}^{d \times n}$，$c \in \mathbb{R}^d$。我们假设 $f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，且 $f$ 可微。我们将寻找 $\alpha \in \mathbb{R}^m$，$\beta \in \mathbb{R}^n$ 使得

$$A\alpha + B\beta = c \quad (4.21)$$
$$f(\alpha) + g(\beta) \text{ 最小化} \quad (4.22)$$

的问题通过拉格朗日乘子表述为

$$L(\alpha, \beta, \gamma) := f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) \to \min \quad (\gamma \in \mathbb{R}^d).$$

一般来说，我们有

$$\inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \leq L(\alpha, \beta, \gamma) \leq \sup_{\gamma} L(\alpha, \beta, \gamma).$$

那么，原始问题和对偶问题的最小值和最大值分别重合。尽管一般来说，

$$\sup_{\gamma} \inf_{\alpha, \beta} L(\alpha, \beta, \gamma) \leq \inf_{\alpha, \beta} \sup_{\gamma} L(\alpha, \beta, \gamma)$$

中的等式可能成立也可能不成立，但在这种情况下，已知如果目标函数和约束是正的，则等式成立（Slater 条件）。

在本书中，我们引入常数 $\rho > 0$ 来定义扩展拉格朗日函数

$$L_{\rho}(\alpha, \beta, \gamma) = f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) + \frac{\rho}{2}\|A\alpha + B\beta - c\|^2. \quad (4.23)$$

设置初始值 $\alpha_0 \in \mathbb{R}^m$，$\beta_0 \in \mathbb{R}^n$，$\gamma_0 \in \mathbb{R}^d$，我们对 $t = 1, 2, \dots$ 更新以下步骤（ADMM，交替方向乘子法）：

1.  令 $\alpha_{t+1}$ 为最小化 $L_{\rho}(\alpha, \beta_t, \gamma_t)$ 的 $\alpha$
2.  令 $\beta_{t+1}$ 为最小化 $L_{\rho}(\alpha_{t+1}, \beta, \gamma_t)$ 的 $\beta$
3.  $\gamma_{t+1} \leftarrow \gamma_t + \rho(A\alpha_{t+1} + B\beta_{t+1} - c)$

我们证明 (4.21) 和 (4.22) 的解可以通过重复上述三个步骤获得。ADMM 是一种用于解决凸优化问题的通用方法，不仅限于融合 Lasso，在接下来的章节中，我们将继续将 ADMM 应用于其他类别的稀疏估计问题。

**示例 43** 如果我们将其作为广义 Lasso 应用

$L_{\rho}(\alpha, \beta, \gamma) := \frac{1}{2} \|y - \alpha\|_2^2 + \lambda \|\beta\|_1 + \mu^T (D\alpha - \beta) + \frac{\rho}{2} \|D\alpha - \beta\|^2$

那么我们有

$\frac{\partial L_{\rho}}{\partial \alpha} = \alpha - y + D^T \gamma_t + \rho D^T (D\alpha - \beta_t)$

$\frac{\partial L_{\rho}}{\partial \beta} = -\gamma_t + \rho(\beta - D\alpha_{t+1}) + \lambda \begin{cases} 1, & \beta > 0 \\ [-1, 1], & \beta = 0 \\ -1, & \beta < 0 \end{cases}$

这意味着更新公式如下：

$\begin{cases} \alpha_{t+1} \leftarrow (I + \rho D^T D)^{-1}(y + D^T (\rho \beta_t - \gamma_t)) \\ \beta_{t+1} \leftarrow S_{\lambda}(\rho D\alpha_{t+1} + \gamma_t)/\rho \\ \gamma_{t+1} \leftarrow \gamma_t + \rho(D\alpha_{t+1} - \beta_{t+1}) \end{cases}$

其中 $A \in \mathbb{R}^{d \times m}$，$B \in \mathbb{R}^{d \times n}$，$c \in \mathbb{R}^d$，$f : \mathbb{R}^m \to \mathbb{R}$，$g : \mathbb{R}^n \to \mathbb{R}$ 分别为 $A = D$，$B = -I$，$c = 0$，$f = \frac{1}{2} \|y - \alpha\|^2$，$g = \|\beta\|_1$。

为了实现广义 Lasso，我们可以例如构建以下函数。

```python
def soft_th(lam, x):
    return np.sign(x) * np.maximum(np.abs(x) - lam, 0)
```

```python
def admm(y, D, lam):
    L, K = D.shape
    theta_old = np.zeros(K)
    theta = np.zeros(K)
    gamma = np.zeros(L)
    mu = np.zeros(L)
    rho = 1
    eps = 1
    while eps > 0.001:
        theta = (np.linalg.inv(np.eye(K) + rho * D.T @ D)
                 @ (y + D.T @ (rho * gamma - mu)))
        gamma = soft_th(lam, rho * D @ theta + mu) / rho
        mu = mu + rho * (D @ theta - gamma)
        eps = np.max(np.abs(theta - theta_old))
        theta_old = copy.copy(theta)
    return theta
```

138

4 融合 Lasso

图 4.9 示例 44 的执行。我们获得示例 35 中 CGH 数据的解路径

## 融合 Lasso 的解路径

![](img/b3e5497dae0cef2e187245150cf9b652_146_0.png)

**示例 44** 我们将示例 35 中的 CGH 数据应用于 ADMM，以获得原始问题的解路径（图 4.9）。对于 ADMM，与上一节中的路径算法不同，我们针对特定的 $\lambda \geq 0$ 获得 $\theta \in \mathbb{R}^N$。

```python
df = np.loadtxt("cgh.txt", delimiter="\t")
y = df[100:110]
N = len(y)
D = (np.eye(N) + np.diag([-1]*(N-1), k=1))[:-1]
lambda_seq = np.arange(0, 0.5, 0.01)
M = len(lambda_seq)
theta = np.zeros((10, M))
for k in range(M):
    theta[:, k] = admm(y, D, lambda_seq[k])
```

```python
plt.xlim(0, 0.5)
plt.ylim(np.min(theta), np.max(theta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, 10):
    plt.plot(lambda_seq, theta[i, :])
```

已知 ADMM 满足以下理论性质。

**命题 14** 假设函数 $f, g$ 是凸函数，$f$ 可微，且 $A, B$ 的秩分别为 $m, n$。如果 (4.21) 和 (4.22) 的最优解 $(\alpha_*, \beta_*)$ 存在，则序列 $\{\alpha_t\}, \{\beta_t\}, \{\gamma_t\}$ 满足以下性质：

1.  序列 $\{p_t\}$，其中 $p_t := f(\alpha_t) + g(\beta_t)$，收敛到最优值 $p_*$。
2.  序列 $\{\alpha_t\}, \{\beta_t\}$ 分别收敛到唯一值 $\alpha_*, \beta_*$。
3.  序列 $\{\gamma_t\}$ 收敛到唯一的 $\gamma_*$，它是 (4.21) 和 (4.22) 的对偶解。

关于命题14的证明，请参阅Mota的论文[21]。类似的证明可以在以下文献中找到：S. Boyd等人的论文*Distributed optimization and statistical learning via the alternating method of multipliers* (2011)[5]未满足$A$、$B$的满秩条件，且未证明第二个性质。D. Bertsekas等人的论文*Convex analysis and optimization*[4]在假设$B$为单位矩阵的情况下证明了第二个性质。这些证明虽然推导过程冗长，但并不复杂。特别是，Boyd[5]的证明易于理解。

## 附录 命题证明

**命题10**（Johnson [14]）*通过动态规划计算融合Lasso的算法在$O(N)$时间内完成。*

**证明** 在下文中，对于$i = 1, \dots, N - 1$，我们考虑在已知$\theta_{i+1} = \theta_{i+1}^*$为最优解的情况下，如何获得$\theta_i = \theta_i^*$。对于从

$$h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*)$$
$$= \frac{1}{2} \sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\}^2 + \frac{1}{2}(y_i - \theta_i)^2$$
$$+ \lambda \sum_{j=1}^{i-2} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)|$$
$$+ \lambda |\hat{\theta}_{i-1}(\theta_i) - \theta_i|$$
$$+ \lambda |\theta_i - \theta_{i+1}^*|$$

中移除最后一项$\lambda |\theta_i - \theta_{i+1}^*|$后得到的量

$$\frac{1}{2} \sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\}^2 + \frac{1}{2}(y_i - \theta_i)^2 + \lambda \sum_{j=1}^{i-2} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)| + \lambda |\hat{\theta}_{i-1}(\theta_i) - \theta_i|$$

我们对$\theta_i$求导以定义

$$g_i(\theta_i) := - \sum_{j=1}^{i-1} \{y_j - \hat{\theta}_j(\theta_i)\} \frac{d\hat{\theta}_j(\theta_i)}{d\theta_i} - (y_i - \theta_i)$$
$$+ \lambda \sum_{j=1}^{i-2} \frac{d}{d\theta_i} |\hat{\theta}_j(\theta_i) - \hat{\theta}_{j+1}(\theta_i)|$$
$$+ \lambda \frac{d}{d\theta_i} |\hat{\theta}_{i-1}(\theta_i) - \theta_i| .$$

正如我们稍后将注意到的，对于常数$a, b$，我们将有$\hat{\theta}_j(\theta) = \theta + a$或$\hat{\theta}_j(\theta) = b$，这意味着对于$j = 1, \dots, i - 1$，$\frac{d\hat{\theta}_j(\theta_i)}{d\theta_i}$要么为零，要么为一。对于包含绝对值的其他项，我们无法直接求导，需应用次导数。

因此，对于每种情况，我们可以获得$\theta_i^* = \hat{\theta}_i(\theta_{i+1}^*)$：

1.  对于$\theta_i > \theta_{i+1}^*$，如果我们将$\lambda|\theta_i - \theta_{i+1}^*|$对$\theta_i$求导，结果为$\lambda$。此时，$\theta_i$的值不依赖于$\theta_{i+1}^*$。我们令

    $$\frac{d}{d\theta_i} h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*) = g_i(\theta_i) + \lambda = 0$$

    的解$\theta_i$为$\hat{\theta}_i(\theta_{i+1}^*) := L_i$。

2.  对于$\theta_i < \theta_{i+1}^*$，如果我们将$\lambda|\theta_i - \theta_{i+1}^*|$对$\theta_i$求导，结果为$-\lambda$。此时，$\theta_i$的值不依赖于$\theta_{i+1}^*$。我们令$\theta_i$的解

    $$\frac{d}{d\theta_i} h_i(\hat{\theta}_1(\theta_i), \dots, \hat{\theta}_{i-1}(\theta_i), \theta_i, \theta_{i+1}^*) = g_i(\theta_i) - \lambda = 0$$

    为$\hat{\theta}_i(\theta_{i+1}^*) := U_i$。

3.  对于其他情况，即$L_i < \theta_{i+1}^* < U_i$，我们有$\hat{\theta}_i(\theta_{i+1}^*) = \theta_{i+1}^*$。

例如，如果$i = 1$，则我们有$g_1(\theta_1) = \theta_1 - y_1$。如果$\theta_1 > \theta_2^*$，则解$g_1(\theta_1) + \lambda = 0$，我们得到$\hat{\theta}_1(\theta_2^*) = y_1 - \lambda = L_1$。如果$\theta_1 < \theta_2^*$，则解$g_1(\theta_1) - \lambda = 0$，我们得到$\hat{\theta}_1(\theta_2^*) = y_1 + \lambda = U_1$。此外，如果$L_1 < \theta_2 < U_1$，我们有$\hat{\theta}_1(\theta_2^*) = \theta_2^*$。因此，我们有

$$L_1 = \hat{\theta}_1(\theta_2^*) > \theta_2^* \implies \lambda|\theta_2^* - \theta_1(\theta_2^*)| = -\lambda(\theta_2^* - L_1)$$
$$U_1 = \hat{\theta}_1(\theta_2^*) < \theta_2^* \implies \lambda|\theta_2^* - \theta_1(\theta_2^*)| = \lambda(\theta_2^* - U_1)$$
$$L_1 \le \theta_2^* \le U_1 \iff \hat{\theta}_1(\theta_2^*) = \theta_2^*,$$

这意味着

$$\hat{\theta}_1(\theta_2) := \begin{cases} L_1 = y_1 - \lambda, & \theta_2 < L_1 \\ \theta_2, & L_1 \le \theta_2 \le U_1 \\ U_1 = y_1 + \lambda, & U_1 < \theta_2 \end{cases}.$$

因此，我们可以将$g_2(\theta_2)$写为：

$$g_2(\theta_2) = \frac{d}{d\theta_2} \left\{ \frac{1}{2}(y_1 - \hat{\theta}(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\hat{\theta}_1(\theta_2) - \theta_2| \right\}$$
$$= \begin{cases} \theta_2 - y_2 - \lambda, & \theta_2 < L_1 \\ 2\theta_2 - y_2 - y_1, & L_1 \le \theta_2 \le U_1 \\ \theta_2 - y_2 + \lambda, & U_1 < \theta_2 \end{cases}$$
$$= g_1(\theta_2)I[L_1 \le \theta_2 \le U_1] + \lambda I[\theta_2 > U_1] - \lambda I[\theta_2 < L_1] + \theta_2 - y_2,$$

其中，如果条件$A$为真，则$I[A] = 1$；否则，$I[A] = 0$。类似地，我们解

$$0 = \frac{d}{d\theta_2} h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3^*) = \begin{cases} g_2(\theta_2) + \lambda, & \theta_2 > \theta_3^* \\ g_2(\theta_2) - \lambda, & \theta_2 < \theta_3^* \end{cases}$$

并得到$L_2, U_2$。此外，对于$i = 2, \dots, N$，我们有

$$g_i(\theta_i) = g_{i-1}(\theta_i)I[L_{i-1} \le \theta_i \le U_{i-1}] + \lambda I[\theta_i > U_{i-1}] - \lambda I[\theta_i < L_{i-1}] + \theta_i - y_i. \quad (4.24)$$

另一方面，$g_i(\theta_i)$是一条具有分段非负斜率的直线，其节点为

$$L_1, \dots, L_{i-1}, U_1, \dots, U_{i-1}.$$

那么，$g_i(\theta_i)$的前三项分别介于$-\lambda$和$\lambda$之间，且$g_i(\theta_i) \pm \lambda = 0$的解在$y_i - 2\lambda \le \theta_i \le y_i + 2\lambda$范围内。事实上，由(4.24)可得

$$g_i(\theta_i) \begin{cases} > \lambda, & \theta_i > y_i + 2\lambda \\ < -\lambda, & \theta_i < y_i - 2\lambda \end{cases}.$$

最多有$2i$个节点包含这两个，我们将其表示为$x_1 < \dots < x_{2i}$。如果$g_i(x_k) + \lambda \le 0$且$g_i(x_{k+1}) + \lambda \ge 0$，则

$$L_i := x_k + (x_{k+1} - x_k) \frac{|g_i(x_k) + \lambda|}{|g_i(x_k) + \lambda| + |g_i(x_{k+1}) + \lambda|}$$

是解。类似地，我们令$U_i$为满足$g_i(\theta_i) - \lambda = 0$的$\theta_i$。特别地，对于$i = N$，我们有$\theta_N = \theta_{N+1}$，且不存在像$h_2, \dots, h_{N-1}$中的最后一项。因此，我们得到满足

$$0 = \frac{d}{d\theta_N} h_N(\hat{\theta}_1(\theta_N), \dots, \hat{\theta}_{N-1}(\theta_N), \theta_N, \theta_N) = g_N(\theta_N) = 0$$

的$\theta_N$，而非$g_N(\theta_N) \pm \lambda = 0$。

最后，我们评估该过程的效率。如果

$$x_1 < \dots < x_r \le L_{i-1} < x_{r+1} < \dots < x_{s-1} < U_{i-1} \le x_s < \dots < x_{2i},$$

我们可以在搜索$L_i, U_i$时排除$x_1, \ldots, x_r$和$x_s, \ldots, x_{2i}$。事实上，由(4.24)我们发现$g_i(\theta_i) \pm \lambda = 0$的解不依赖于$U_{i-1}$以上的$U_j$和$L_{i-1}$以下的$L_j, j = 1, \ldots, i - 2$，这意味着$g_i$的构建不依赖于它们，并且$y_i - 2\lambda, L_{i-1}, x_{r+1}, \ldots, x_{s-1}, U_{i-1}, y_i + 2\lambda$是节点。

此外，用于搜索$L_i, U_i$的节点也将用于搜索$L_j, U_j (j = i + 1, \ldots, N - 1)$。然而，如果我们移除一个节点，它将不会用于未来的搜索。此外，每次最多添加四个节点，这意味着总共最多添加$4N$个节点。因此，如果我们从外部搜索$L_i, U_i$，被排除的节点总数最多也是$4N$。因此，计算量最多与$N$成正比。

最后，如果我们对$i = N - 1, \ldots, 1$应用以下步骤

$$\theta_i^* := \begin{cases} U_i, & \theta_{i+1}^* > U_i \\ \theta_{i+1}^*, & L_i \le \theta_{i+1}^* \le U_i \\ L_i, & \theta_{i+1}^* < L_i \end{cases}$$

我们得到$\{\theta_i^*\}_{i=1}^N$。

**命题11**（Friedman等人[10]）设$\theta(0)$为$\mu = 0$时的解$\theta \in \mathbb{R}^N$。那么，$\mu > 0$时的解$\theta = \theta(\mu)$由$\mathcal{S}_\mu^N(\theta(0))$给出，其中$\mathcal{S}_\mu^N : \mathbb{R}^N \to \mathbb{R}^N$的第$i = 1, \ldots, N$个元素为$\mathcal{S}_\mu(z_i)$，其中$z = [z_1, \ldots, z_N]^T$（参见(1.11)）。

**证明** 将(4.2)对$\theta_i (i = 2, \ldots, N - 1)$求导并令其为零，我们有

$$-y_i + \theta_i + \mu \partial |\theta_i| + \lambda \partial |\theta_i - \theta_{i-1}| + \lambda \partial |\theta_i - \theta_{i+1}| = 0 \quad (i = 2, \ldots, N - 1).$$

因此，只需证明对于$\mu \ge 0$和每个$i = 2, \ldots, N - 1$，存在

$$s_i(\mu) = \begin{cases} 1, & \theta_i > 0 \\ [-1, 1], & \theta_i = 0 \\ -1, & \theta_i < 0 \end{cases}, \quad t_i(\mu) = \begin{cases} 1, & \theta_i > \theta_{i-1} \\ [-1, 1], & \theta_i = \theta_{i-1} \\ -1, & \theta_i < \theta_{i-1} \end{cases}, \quad u_i(\mu) = \begin{cases} 1, & \theta_i > \theta_{i+1} \\ [-1, 1], & \theta_i = \theta_{i+1} \\ -1, & \theta_i < \theta_{i+1} \end{cases}$$

使得

$$f_i(\mu) := -y_i + \theta_i(\mu) + \mu s_i(\mu) + \lambda t_i(\mu) + \lambda u_i(\mu) = 0 \quad (4.25)$$
$$\theta_i(\mu) = \mathcal{S}_\mu(\theta_i(0)), \quad (4.26)$$

其中我们将$\theta_i(\mu)$简写为$\theta_i$。

值得注意的是，我们可以假设存在$(s_i(0), t_i(0), u_i(0))$使得$f_i(0) = 0$。事实上，$\theta(0)$满足$f_i(0) = 0$，且

$$f_i(0) = -y_i + \theta_i(0) + \lambda t_i(0) + \lambda u_i(0) = 0. \quad (4.27)$$

此外，由于从(4.26)的定义中，我们观察到 $S_{\mu}(x)$ 在 $x \in \mathbb{R}$ 上单调递减，因此我们有

$$\begin{cases} \theta_i(0) = \theta_j(0) \implies \theta_i(\mu) = S_{\mu}(\theta_i(0)) = S_{\mu}(\theta_j(0)) = \theta_j(\mu) \\ \theta_i(0) < \theta_j(0) \implies \theta_i(\mu) = S_{\mu}(\theta_i(0)) \le S_{\mu}(\theta_j(0)) = \theta_j(\mu) \end{cases}$$

对于 $\mu \ge 0$ 以及每个 $i, j = 1, \dots, N$ ($i \neq j$)。因此，

$$t_i(0) = \begin{cases} 1, & \theta_i(0) > \theta_{i-1}(0) \\ [-1, 1], & \theta_i(0) = \theta_{i-1}(0) \\ -1, & \theta_i(0) < \theta_{i-1}(0) \end{cases}$$

$$\implies t_i(0) = \begin{cases} 1 \text{ 或 } [-1, 1], & \theta_i(0) > \theta_{i-1}(0) \\ [-1, 1], & \theta_i(0) = \theta_{i-1}(0) \\ -1 \text{ 或 } [-1, 1], & \theta_i(0) < \theta_{i-1}(0) \end{cases}$$

$$\implies t_i(\mu) = [-1, 1].$$

因此，如果我们把 $t_i(0), t_i(\mu)$ 视为类似于 $\{1\}, [-1, 1], \{-1\}$ 的集合，我们有

$$t_i(0) \subseteq t_i(\mu) . \tag{4.28}$$

类似地，我们有

$$u_i(0) \subseteq u_i(\mu) . \tag{4.29}$$

由(4.26)，对于满足 $|\theta_i(0)| > \mu$ 的 $i$，我们有 $\theta_i(\mu) = \theta_i(0) \pm \mu$；对于满足 $|\theta_i(0)| \le \mu$ 的 $i$，我们有 $\theta_i(\mu) = 0$。对于第一种情况，我们有

$$\begin{cases} \theta_i(0) > \mu \iff \theta_i(\mu) = \theta_i(0) - \mu \iff s_i(0) = 1 \\ \theta_i(0) < -\mu \iff \theta_i(\mu) = \theta_i(0) + \mu \iff s_i(0) = -1 \end{cases}$$

此外，由 $s_i(0) \subseteq s_i(\mu)$，我们可以假设 $s_i(\mu) = s_i(0)$。由(4.28)和(4.29)，如果我们将 $t_i(0), u_i(0)$ 的值代入 $t_i(\mu), u_i(\mu)$，该关系仍然成立。因此，将 $\theta_i(\mu) = \theta_i(0) - s_i(0)\mu$ 和 $(s_i(0), t_i(\mu), u_i(\mu)) = (s_i(0), t_i(0), u_i(0))$ 代入(4.25)，由(4.25)到(4.27)，我们有

$$f_i(\mu) = -y_i + \theta_i(0) - s_i(0)\mu + s_i(0)\mu + \lambda t_i(0) + \lambda u_i(0) = 0 .$$

对于后一种情况，对于满足 $|\theta_i(0)| \le \mu$ 的 $i$，$s_i(0)$ 的次导数应为 $[-1, 1]$。因此，如果我们输入 $s_i(\mu) = \theta_i(0)/\mu \in [-1, 1]$，$s_i(\mu)$ 就成为 $|\theta_i(\mu)|$ 的一个次微分。同样由(4.28)和(4.29)，即使我们将 $t_i(0), u_i(0)$ 的值代入 $t_i(\mu), u_i(\mu)$，该关系仍然成立。因此，将 $\theta_i(\mu) = 0$ 和 $(s_i(\mu), t_i(\mu), u_i(\mu)) = (\theta_i(0)/\mu, t_i(0), u_i(0))$ 代入 $f_i(\mu) = 0$，由(4.25)和(4.27)，我们有

$f_i(\mu) = -y_i + \mu \cdot \frac{\theta_i(0)}{\mu} + \lambda t_i(0) + \lambda u_i(0) = 0$.

**命题 12** 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $D \in \mathbb{R}^{m \times p}$ ($m \ge 1$)，如果原始问题找到使下式最小化的 $\beta \in \mathbb{R}^p$

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|D\beta\|_1, \tag{4.30}$$

那么对偶问题在 $\|\alpha\|_\infty \le \lambda$ 的约束下，找到使下式最小化的 $\alpha \in \mathbb{R}^m$

$$\frac{1}{2}\|X(X^T X)^{-1}X^T y - X(X^T X)^{-1}X^T D^T \alpha\|_2^2 \tag{4.31}$$

其中我们假设 $X^T X$ 是非奇异的。如果我们得到 $\alpha$ 的解 $\hat{\alpha}$，我们得到 $\beta$ 为 $\hat{\beta} = y - D^T \hat{\alpha}$。

**证明** 如果我们令 $D \in \mathbb{R}^{m \times p}$，$\gamma = D\beta$，那么原始问题可以视为关于 $\beta \in \mathbb{R}^p$ 最小化

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\gamma\|_1$$

引入拉格朗日乘子 $\alpha$，我们有

$$\frac{1}{2}\|y - X\beta\|_2^2 + \lambda\|\gamma\|_1 + \alpha^T(D\beta - \gamma).$$

如果我们对 $\beta, \gamma$ 取最小值，那么我们有

$$\min_{\beta} \left\{ \frac{1}{2}\|y - X\beta\|_2^2 + \alpha^T D\beta \right\}$$
$$= \frac{1}{2}\|y - X(X^T X)^{-1}(X^T y - D^T \alpha)\|_2^2 + \alpha^T D(X^T X)^{-1}(X^T y - D^T \alpha)$$
$$\min_{\gamma} \{\lambda\|\gamma\|_1 - \alpha^T \gamma\} = \begin{cases} 0, & \|\alpha\|_\infty \le \lambda \\ -\infty, & \text{否则} \end{cases}.$$

由 $-X^T(y - X\beta) + D^T \alpha = 0$，我们有 $\beta = (X^T X)^{-1}(X^T y - D^T \alpha)$。因此，最小值可以写为

$$\frac{1}{2}\|(I - X(X^T X)^{-1}X^T)y + X(X^T X)^{-1}D^T \alpha\|_2^2 + \alpha^T D(X^T X)^{-1}(X^T y - D^T \alpha)$$
$$\sim \frac{1}{2}(X(X^T X)^{-1}D^T \alpha)^T X(X^T X)^{-1}D^T \alpha + \alpha^T D(X^T X)^{-1}X^T y - \alpha^T D(X^T X)^{-1}D^T \alpha$$
$$\sim -\frac{1}{2}\|X(X^T X)^{-1}X^T y - X(X^T X)^{-1}D^T \alpha\|_2^2,$$

其中 $A \sim B$ 表示等价关系 $A - B$，这是一个与 $\alpha$ 无关的常数。对偶问题等价于在 $\|\alpha\|_\infty \le \lambda$ 的约束下，最大化该值并最小化

$$\frac{1}{2} \|X(X^T X)^{-1} X^T y - X(X^T X)^{-1} D^T \alpha\|_2^2$$

## 练习 47–61

47. 执行以下融合 Lasso 过程。

(a) 我们希望从观测值 $y = (y_1, \dots, y_N)$ 中获得使下式最小化的平滑输出 $\theta = (\theta_1, \dots, \theta_N)$

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=2}^N |\theta_i - \theta_{i-1}| \quad (\text{参见 } (4.1)) \quad (4.32)$$

其中 $\lambda \ge 0$ 是控制输出大小的参数。以下过程平滑了通过比较基因组杂交（CGH）测量的病例组和对照组患者染色体区域内基因拷贝数比率的数据。从以下网址下载数据

https://web.stanford.edu/ hastie/StatLearnSparsity_files/DATA/cgh.html

填写空白处，并执行该过程以观察对于 $\lambda = 0.1, 1, 10, 100, 1000$ 可以获得何种平滑过程。

```python
# 使用本章定义的 fused 函数
df = np.loadtxt("cgh.txt", delimiter="\t")
y = df
n = len(y)
lam = 1
soln = ## 空白 ##
plt.xlabel("Gene_#")
plt.ylabel("Ratio_ (log)_")
plt.scatter(np.arange(n), y, s=1)
plt.plot(soln, color="red")
```

(b) 融合 Lasso 可以考虑二阶差分 $\theta_i - 2\theta_{i+1} + \theta_{i+2}$、三阶差分 $\theta_i - 3\theta_{i+1} + 3\theta_{i+2} - \theta_{i+3}$ 等，以及一阶差分 $\theta_i - \theta_{i+1}$（趋势滤波）。使用本章定义的 admm 函数，我们希望为添加了随机噪声的数据 $\sin \theta$ ($0 \le \theta \le 2\pi$) 执行趋势滤波。适当确定 $\lambda$ 的值，然后执行 $k = 1, 2, 3, 4$ 阶的趋势滤波，以显示类似于 (a) 的图形。

```python
n = 50
x = np.array(range(n))
y = np.sign(x / n * 2 * np.pi) + randn(n)
lam = 1
```

```python
D = k_order(n, 4)
soln = ## 空白 ##
plt.xlabel("position")
plt.ylabel("trend_filtering_estimate")
plt.scatter(np.arange(n), y, s=1)
plt.plot(soln, color="red")
```

48. 我们希望通过动态规划从观测值 $y_1, \dots, y_N$ 中获得使 (4.32) 最小化的 $\theta_1, \dots, \theta_N$。

(a) 关于 $\theta_1$ 的最小化条件

$$h_1(\theta_1, \theta_2) := \frac{1}{2}(y_1 - \theta_1)^2 + \lambda|\theta_2 - \theta_1|$$

包含另一个变量 $\theta_2$。当 $\theta_2$ 值已知时，最优的 $\theta_1$ 可以写为

$$\hat{\theta}_1(\theta_2) = \begin{cases} y_1 - \lambda, & y_1 \ge \theta_2 + \lambda \\ \theta_2, & |y_1 - \theta_2| < \lambda \\ y_1 + \lambda, & y_1 \le \theta_2 - \lambda \end{cases}.$$

关于 $\theta_2$ 的最小化条件

$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \theta_1| + \lambda|\theta_3 - \theta_2|$$

包含其他变量 $\theta_1, \theta_3$。然而，如果我们用 $\hat{\theta}_1(\theta_2)$ 替换 $\theta_1$，它可以写为

$$h_2(\hat{\theta}_1(\theta_2), \theta_2, \theta_3) := \frac{1}{2}(y_1 - \hat{\theta}_1(\theta_2))^2 + \frac{1}{2}(y_2 - \theta_2)^2 + \lambda|\theta_2 - \hat{\theta}_1(\theta_2)| + \lambda|\theta_3 - \theta_2|,$$

当 $\theta_3$ 值已知时，$\hat{\theta}_2(\theta_3)$ 的值可以写为 $\theta_3$ 的函数。证明寻找 $\theta_1, \dots, \theta_N$ 的问题可以简化为寻找使下式最小化的 $\theta_N$ 值

$$\frac{1}{2}\sum_{i=1}^{N-1}(y_i - \hat{\theta}_i(\theta_N))^2 + \frac{1}{2}(y_N - \theta_N)^2 + \lambda\sum_{i=1}^{N-2}|\hat{\theta}_i(\theta_N) - \hat{\theta}_{i+1}(\theta_N)| + \lambda|\hat{\theta}_{N-1}(\theta_N) - \theta_N| \quad (\text{参见}(4.4)).$$

(b) 当我们在 (a) 中获得 $\theta_N$ 后，如何获得 $\theta_1, \dots, \theta_{N-1}$ 的值？

## 49. 当我们通过动态规划求解融合 Lasso 时，计算时间与 $y \in \mathbb{R}^N$ 的长度 $N$ 成正比。请解释这一事实的根本原因。

## 50. 当我们寻找使下式最小化的 $\theta_i$ 值时

$$\frac{1}{2} \sum_{i=1}^N (y_i - \theta_i)^2 + \lambda \sum_{i=1}^N |\theta_i| + \mu \sum_{i=2}^N |\theta_i - \theta_{i-1}| \quad (\text{参见 } (4.2)), \quad (4.33)$$

不失一般性，只需在 $\lambda = 0$ 的条件下求得 $\{\theta_i\}$ 即可。事实上，对于 $\lambda = 0$ 时的解 $\theta(0)$，$S_\lambda(\theta(0))$ 就是任意 $\lambda$ 下的解。下文针对 $y_1, y_2, \dots, y_{N-1}, y_N \in \mathbb{R}, \lambda, \mu \ge 0$，我们证明存在

$$s_i(\lambda) = \begin{cases} 1, & \theta > 0 \\ [-1, 1], & \theta = 0 \\ -1, & \theta < 0 \end{cases}, \quad t_i(\lambda) = \begin{cases} 1, & \theta_i > \theta_{i-1} \\ [-1, 1], & \theta_i = \theta_{i-1} \\ -1, & \theta_i < \theta_{i-1} \end{cases}, \quad u_i(\lambda) = \begin{cases} 1, & \theta_i > \theta_{i-1} \\ [-1, 1], & \theta_i = \theta_{i-1} \\ -1, & \theta_i < \theta_{i-1} \end{cases}$$

使得

$$f_i(\lambda) := -y_i + \theta_i(\lambda) + \lambda s_i(\lambda) + \mu t_i(\lambda) + \mu u_i(\lambda) = 0 \quad (i = 2, \dots, N-1) \quad (\text{参见 } (4.25))$$
$$\theta_i(\lambda) = S_\lambda(\theta_i(0)) \quad (\text{参见 } (4.26))$$

其中我们假设存在 $(s_i(0), t_i(0), u_i(0))$ 使得 $f_i(0) = 0$。

- (a) 证明 $-y_i + \theta_i(0) + \mu t_i(0) + \mu u_i(0) = 0$。
- (b) 对于 $i, j = 1, \dots, N$ ($i \neq j$)，证明 $\theta_i(0) = \theta_j(0) \implies \theta_i(\lambda) = \theta_j(\lambda)$ 且 $\theta_i(0) < \theta_j(0) \implies \theta_i(\lambda) \le \theta_j(\lambda)$。
- (c) 若将解 $t_i(0), t_i(\lambda)$ 视为集合 $(\{1\}, [-1, 1], \{-1\})$，证明 $t_i(0) \subseteq t_i(\lambda)$。
- (d) 当 $|\theta_i(0)| \ge \lambda$ 时，证明 $(s_i(\lambda), t_i(\lambda), u_i(\lambda)) = (s_i(0), t_i(0), u_i(0))$ 是 $f_i(\lambda) = 0$ 的解。
- (e) 当 $|\theta_i(0)| < \lambda$ 时，证明 $(s_i(\lambda), t_i(\lambda), u_i(\lambda)) = (\theta_i(0)/\lambda, t_i(0), u_i(0))$ 是 $f_i(\lambda) = 0$ 的解。
- (f) 设 $\hat{\theta}_i(\lambda, \mu)$ ($i = 1, \dots, N$) 为使 (4.33) 最小化的 $\theta_i$。证明 $\hat{\theta}_i(\lambda, \mu) = S_\lambda(\hat{\theta}_i(0, \mu))$。

## 51. 当我们基于练习 4.5 最小化 (4.33) 时，在获得 $\lambda = 0$ 的解后，需要什么过程来获得 $\lambda \neq 0$ 的解？请指定 Python 函数。

## 52. 在线性回归 Lasso 中，存在一个最小的 $\lambda$ 使得没有变量是活跃的。设 $\lambda_0$ 为这样的 $\lambda$。在 LARS 中，它是当 $r_0 := y$ 时 $\langle r_0, x_j \rangle$ 的最大值。设 $\mathcal{S}$ 为活跃变量的索引集。最初，我们有 $\mathcal{S} = \emptyset$。在 LARS 中，如果我们减小 $\lambda$ 值，只有活跃变量的系数会增加。证明如果索引 $j$ 在 $\lambda$ 处变为活跃，则对于 $\lambda' \le \lambda$，有
$$\langle x^{(j)}, r(\lambda) \rangle = \pm \lambda$$
其中 $r(\lambda)$ 是 $\lambda$ 对应的残差，$x^{(j)}$ 表示矩阵 $X$ 的第 $j$ 列。

## 53. 我们按如下方式构建 LARS 函数。填写空白处，并执行该过程。

```python
def lars(X, y):
    n, p = X.shape
    X_bar = np.zeros(p)
    for j in range(p):
        X_bar[j] = np.mean(X[:, j])
        X[:, j] = X[:, j] - X_bar[j]
    y_bar = np.mean(y)
    y = y - y_bar
    scale = np.zeros(p)
    for j in range(p):
        scale[j] = np.sqrt(np.sum(X[:, j] * X[:, j]) / n)
        X[:, j] = X[:, j] / scale[j]
    beta = np.zeros((p+1, p))
    lambda_seq = np.zeros(p+1)
    for j in range(p):
        lam = np.abs(np.sum(X[:, j] * y))
        if lam > lambda_seq[0]:
            j_max = j
            lambda_seq[0] = lam
    r = copy.copy(y)
    f_s = list(range(p))
    index = [j_max]
    Delta = np.zeros(p)
    for k in range(1, p):
        sub_s = list(set(f_s) - set(index))
        Delta[index] = (np.linalg.inv(X[:, index].T @ X[:, index])
                        @ X[:, index].T @ r / lambda_seq[k-1])
        u = X[:, sub_s].T @ (r - lambda_seq[k-1] * X @ Delta)
        v = -X[:, sub_s].T @ (X @ Delta)
        t = ## 空白(1) ##
        for i in range(0, p-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                i_max = i
        t = u / (v-1)
        for i in range(0, p-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                i_max = i
        j = sub_s[i_max]
        index.append(j)
        beta[k, :] = ## 空白(2) ##
        r = y - X @ beta[k, :]
    for k in range(p+1):
        for j in range(p):
            beta[k, j] = beta[k, j] / scale[j]
    return([beta, lambda_seq])
```

## 54. 从融合 Lasso 出发，我们考虑扩展公式（广义 Lasso）：对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，$\beta \in \mathbb{R}^p$，以及 $D \in \mathbb{R}^{m \times p}$ ($m \le p$)，我们最小化

$$\frac{1}{2}\|y - X\beta\|^2 + \lambda\|D\beta\|_1. \tag{4.34}$$

为什么普通线性回归 Lasso 是 (4.34) 的一个特例？普通融合 Lasso 呢？对于以下两种情况（趋势滤波），应给出什么样的 $D$？

- i. $\frac{1}{2} \sum_{i=1}^{N} (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} |\theta_i - 2\theta_{i+1} + \theta_{i+2}|$
- ii. $\frac{1}{2} \sum_{i=1}^{N} (y_i - \theta_i)^2 + \sum_{i=1}^{N-2} \left| \frac{\theta_{i+2} - \theta_{i+1}}{x_{i+2} - x_{i+1}} - \frac{\theta_{i+1} - \theta_i}{x_{i+1} - x_i} \right|$ (参见 (4.11)) (4.35)

## 55. 从以下每个原始问题推导对偶问题。

- (a) 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $\lambda > 0$，寻找使下式最小化的 $\beta \in \mathbb{R}^p$

$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|\beta\|_1$ (参见(4.7))

(原始问题)。在 $\|X^T \alpha\|_\infty \le \lambda$ 的约束下，寻找使下式最大化的 $\alpha \in \mathbb{R}^N$

$\frac{1}{2} \{\|y\|_2^2 - \|y - \alpha\|_2^2\}$

(对偶问题)。

- (b) 对于 $\lambda \ge 0$ 和 $D \in \mathbb{R}^{m \times N}$，寻找使下式最小化的 $\theta \in \mathbb{R}^N$

$\frac{1}{2} \|y - \theta\|_2^2 + \lambda \|D\theta\|_1$

(原始问题)。在 $\|\alpha\|_\infty \le \lambda$ 的约束下，寻找使下式最小化的 $\alpha \in \mathbb{R}^N$

$\frac{1}{2} \|y - D^T \alpha\|_2^2$

(对偶问题)。

- (c) 对于 $X \in \mathbb{R}^{N \times p}$，$y \in \mathbb{R}^N$，以及 $D \in \mathbb{R}^{m \times p}$ ($m \ge 1$)，寻找使下式最小化的 $\beta \in \mathbb{R}^p$

$\frac{1}{2} \|y - X\beta\|_2^2 + \lambda \|D\beta\|_1$

(原始问题)。在 $\|\alpha\|_\infty \le \lambda$ 的约束下，寻找使下式最小化的 $\alpha \in \mathbb{R}^m$

$\frac{1}{2} \|X(X^T X)^{-1} X^T y - X(X^T X)^{-1} D^T \alpha\|_2^2$ (参见 (4.15))

(对偶问题)。

## 56. 假设我们将融合 Lasso 作为对偶问题来求解。设 $\lambda_1$ 和 $i_1$ 分别是 $\|y - D^T \alpha\|_2^2$ 的解 $\hat{\alpha}^{(1)}$ 中元素的绝对值最大值及其索引 $i$。对于 $k = 2, \dots, m$，我们执行以下过程来定义序列 $\{\lambda_k\}$、$\{i_k\}$、$\{s_k\}$。对于 $\mathcal{S} := \{i_1, \dots, i_{k-1}\}$，设 $\lambda_k$ 和 $i_k$ 分别是使下式最小化的解 $\alpha_{-\mathcal{S}}$ 中元素的绝对值最大值及其索引 $i$

$$\frac{1}{2} \|y - \lambda D_{\mathcal{S}}^T s - D_{-\mathcal{S}}^T \alpha_{-\mathcal{S}}\|_2^2. \quad (\text{参见 } (4.19))$$

如果 $\hat{\alpha}_{i_k} = \lambda_k$，则 $s_{i_k} = 1$，否则 $s_{i_k} = -1$，其中 $D_{\mathcal{S}} \in \mathbb{R}^{k \times p}$，$\alpha_{\mathcal{S}} \in \mathbb{R}^k$ 由对应于 $\mathcal{S}$ 的行组成，$D_{-\mathcal{S}} \in \mathbb{R}^{(m-k) \times p}$，$\alpha_{-\mathcal{S}} \in \mathbb{R}^{m-k}$ 由其余行组成。如果我们对 $\alpha_{-\mathcal{S}}$ 求导以最小化它，解为

$$\alpha_k(\lambda) := \{D_{-\mathcal{S}} D_{-\mathcal{S}}^T\}^{-1} D_{-\mathcal{S}} (y - \lambda D_{\mathcal{S}}^T s) \quad (\text{参见 } (4.20)).$$

如果我们将 $i \notin \mathcal{S}$ 的元素设为 $a_i - \lambda b_i$，那么 $a_i, b_i$ 是什么？此外，我们如何获得 $\hat{\lambda}_k, \lambda_k$？

## 57. 我们构建一个程序来获取对偶和原始融合 Lasso 问题的解。填写空白处，并执行该过程。

```python
def fused_dual(y, D):
    m = D.shape[0]
    lambda_seq = np.zeros(m)
    s = np.zeros(m)
    alpha = np.zeros((m, m))
    alpha[0, :] = np.linalg.pinv(D @ D.T) @ D @ y
    for j in range(m):
        if np.abs(alpha[0, j]) > lambda_seq[0]:
            lambda_seq[0] = np.abs(alpha[0, j])
            index = [j]
            if alpha[0, j] > 0:
                ## 空白(1) ##
    f_s = list(range(m))
    for k in range(1, m):
        sub_s = list(set(f_s) - set(index))
        U = np.linalg.pinv(D[sub_s, :] @ D[sub_s, :].T)
        V = D[sub_s, :] @ D[index, :].T
        u = U @ D[sub_s, :] @ y
        v = U @ V @ s[index]
        t = u / (v+1)
        for i in range(0, m-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                h = i
                r = 1
        t = u / (v-1)
        for i in range(0, m-k):
            if t[i] > lambda_seq[k]:
                lambda_seq[k] = t[i]
                h = i
                r = -1
        alpha[k, index] = ## 空白(2) ##
        alpha[k, sub_s] = ## 空白(3) ##
        h = sub_s[h]
        index.append(h)
        if r == 1:
            s[h] = 1
        else:
            s[h] = -1
    return [alpha, lambda_seq]
```

## 58. 如果广义Lasso的设计矩阵不是单位矩阵，那么对于 $X^+ := (X^T X)^{-1} X^T$，$\tilde{y} := X X^+ y$，$\tilde{D} := D X^+$，问题简化为最小化
$$\frac{1}{2} \|\tilde{y} - \tilde{D} \alpha\|_2^2.$$
将函数 `fused_dual` 和 `fused_prime` 扩展为 `fused_dual_general` 和 `fused_prime_general`，并执行以下过程。

```python
n = 20
p = 10
beta = randn(p+1)
X = randn(n*p).reshape((n, p))
X_0 = np.insert(X, 0, np.ones(n), axis=1)
y = X_0 @ beta + randn(n)
m = p - 1
D = (np.eye(p) + np.diag([-1]*(p-1), k=1))[:-1]
alpha, lambda_seq = fused_dual_general(X, y, D)
```

```python
lambda_max = np.max(lambda_seq)
alpha_min = np.min(alpha)
alpha_max = np.max(alpha)
```

```python
plt.xlim(0, lambda_max)
plt.ylim(alpha_min, alpha_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, m):
    plt.plot(lambda_seq, alpha[:, i])
```

```python
beta, lambda_seq = fused_prime_general(X, y, D)
beta_min = np.min(beta)
beta_max = np.max(beta)
```

```python
plt.xlim(0, lambda_max)
plt.ylim(beta_min, beta_max)
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, p):
    plt.plot(lambda_seq, beta[:, i])
```

## 59. 设 $A \in \mathbb{R}^{d \times m}$，$B \in \mathbb{R}^{d \times n}$，且 $c \in \mathbb{R}^d$。我们假设 $f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 是凸函数，且 $f$ 是可微的。我们通过向拉格朗日乘子添加一个常数 $\rho > 0$ 来表述在约束 $A\alpha + B\beta = c$ 下最小化 $f(\alpha) + g(\beta)$ 的问题

$$f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) \to \min \quad (\gamma \in \mathbb{R}^d)$$

写作

$$L_\rho(\alpha, \beta, \gamma) := f(\alpha) + g(\beta) + \gamma^T(A\alpha + B\beta - c) + \frac{\rho}{2}\|A\alpha + B\beta - c\|^2 \quad (\text{参见}(4.23)).$$

如果我们重复由三个方程表达的更新，可以在某些条件下获得最优解（ADMM，交替方向乘子法）。

$$\begin{cases} \alpha_{t+1} \leftarrow \alpha \in \mathbb{R}^m \text{ 使 } L_\rho(\alpha, \beta_t, \gamma_t) \text{ 最小化} \\ \beta_{t+1} \leftarrow \beta \in \mathbb{R}^n \text{ 使 } L_\rho(\alpha_{t+1}, \beta, \gamma_t) \text{ 最小化} \\ \gamma_{t+1} \leftarrow \gamma_t + \rho(A\alpha_{t+1} + B\beta_{t+1} - c) \end{cases}$$

假设我们将类似的更新应用于广义Lasso：

$$L_\rho(\theta, \gamma, \mu) := \frac{1}{2}\|y - \theta\|_2^2 + \lambda\|\gamma\|_1 + \mu^T(D\theta - \gamma) + \frac{\rho}{2}\|D\theta - \gamma\|^2$$

回答以下问题。

(a) $A \in \mathbb{R}^{d \times m}$，$B \in \mathbb{R}^{d \times n}$，$c \in \mathbb{R}^d$，$f : \mathbb{R}^m \to \mathbb{R}$ 和 $g : \mathbb{R}^n \to \mathbb{R}$ 分别是什么？

(b) 证明更新由以下给出：

$$\begin{cases} \theta_{t+1} \leftarrow (I + \rho D^T D)^{-1}(y + D^T(\rho\gamma_t - \mu_t)) \\ \gamma_{t+1} \leftarrow S_\lambda(\rho D\theta_{t+1} + \mu_t)/\rho \\ \mu_{t+1} \leftarrow \mu_t + \rho(D\theta_{t+1} - \gamma_{t+1}) \end{cases}$$

提示

$$\frac{\partial L_\rho}{\partial \theta} = \theta - y + D^T\mu_t + \rho D^T(D\theta - \gamma_t)$$

$$\frac{\partial L_\rho}{\partial \gamma} = -\mu_t + \rho(\gamma - D\theta_{t+1}) + \lambda \begin{cases} 1, & \gamma > 0 \\ [-1, 1], & \gamma = 0 \\ -1, & \gamma < 0 \end{cases}$$

## 60. 填写下面的空白，并构建实现广义Lasso的函数 `admm`。

```python
def admm(y, D, lam):
    L, K = D.shape
    theta_old = np.zeros(K)
    theta = np.zeros(K)
    gamma = np.zeros(L)
    mu = np.zeros(L)
    rho = 1
    eps = 1
    while eps > 0.001:
        theta = ## 空白(1) ##
        gamma = ## 空白(2) ##
        mu = mu + ## 空白(3) ##
        eps = np.max(np.abs(theta - theta_old))
        theta_old = copy.copy(theta)
    return theta
```

## 61. 使用练习4.5，对于以下每种情况，填写空白以执行该过程。

(a) (4.35)中的Lasso（趋势滤波）。数据可从以下地址下载

```
https://web.stanford.edu/hastie/StatLearnSparsity_files/DATA/airPollution.txt
```

```python
df = np.loadtxt("airpollution.txt", delimiter="\t")
y = df[2]
N = len(y)
```

```python
D = k_order(N, 1)
```

```python
lambda_seq = np.arange(0, 0.5, 0.01)
M = len(lambda_seq)
theta = np.zeros((10, M))
for k in range(M):
    theta[:, k] = ## 空白 ##
```

```python
plt.xlim(0, 0.5)
plt.ylim(np.min(theta), np.max(theta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, 10):
    plt.plot(lambda_seq, theta[i, :])
```

(b) 查看融合Lasso中解路径的合并，我们使用练习4.5(a)中的CGH数据。

```python
df = np.loadtxt("cgh.txt", delimiter="\t")
y = df[100:110]
N = len(y)
D = (np.eye(N) + np.diag([-1]*(N-1), k=1))[:-1]
lambda_seq = np.arange(0, 0.5, 0.01)
M = len(lambda_seq)
theta = np.zeros((10, M))
for k in range(M):
    theta[:, k] = ## 空白 ##
```

```python
plt.xlim(0, 0.5)
plt.ylim(np.min(theta), np.max(theta))
plt.xlabel(r"$\lambda$")
plt.ylabel("Coefficients")
for i in range(0, 10):
    plt.plot(lambda_seq, theta[i, :])
```

## 第5章
图模型

在本章中，我们研究从观测数据估计图模型结构的问题。在图模型中，每个顶点被视为一个变量，边表示它们之间的依赖关系（条件独立性）。特别地，我们假设一种所谓的稀疏情况，即顶点数大于变量数。考虑将具有一定程度或更高依赖性的顶点对连接为边的问题。在假设稀疏性的图模型结构估计中，通常使用所谓的无向图（没有边的方向）。

在本章中，我们首先介绍图模型的理论，特别是条件独立性的概念和无向图的分离性。然后，我们学习图Lasso算法、使用伪似然进行图模型结构估计以及联合图Lasso。

### 5.1 图模型

本书讨论的图模型与无向图有关。对于 $p \geq 1$，我们定义 $V := \{1, \dots, p\}$，$E$ 是 $\{\{i, j\} \mid i \neq j, i, j \in V\}$ 的子集。^1 特别地，$V$ 称为顶点集，其元素称为顶点，$E$ 称为边集，其元素称为边。由它们组成的无向图记为 $(V, E)$。对于 $V$ 的子集 $A, B, C$，当连接 $A, B$ 的所有路径都经过 $C$ 的某个顶点时，称 $C$ 分离 $A$ 和 $B$，记为 $A \perp\!\!\perp_E B \mid C$（图5.1）。

^1 我们不区分 $\{1, 2\}$ 和 $\{2, 1\}$。

红色顶点分离了蓝色和绿色顶点。

![](img/b3e5497dae0cef2e187245150cf9b652_164_0.png)

红色顶点没有分离蓝色和绿色顶点。

![](img/b3e5497dae0cef2e187245150cf9b652_164_1.png)

**图5.1** 顶点集 $A, B$ 被另一个顶点集分离。在上方三个无向图中，蓝色和绿色顶点分别被红色顶点分离和未被分离。在上方三个图中，连接绿色和蓝色顶点的任何路径上都有一个红色顶点，而在下方三个图中，至少有一条连接绿色和蓝色顶点的路径不包含任何红色顶点。例如，在左下方的图中，两个左侧蓝色顶点可以不经过红色顶点到达绿色顶点。在中下方的图中，两个蓝色和两个绿色顶点可以不经过红色顶点相互连通。在右下方的图中，两个蓝色和一个绿色顶点可以不经过红色顶点相互连通。

在下文中，我们将 $p$ 个随机变量 $X_1, \ldots, X_p$ 与顶点 $1, \ldots, p$ 等同起来，并用无向图 $(V, E)$ 表达它们的条件独立性。

对于变量 $X, Y$，我们将与 $X, Y, (X, Y)$ 相关的事件的概率分别记为 $P(X), P(Y)$ 和 $P(X, Y)$。如果 $P(X)P(Y) = P(X, Y)$，则称 $X, Y$ 独立，记为 $X \perp_P Y$。类似地，我们将与 $(X, Y, Z)$ 相关的事件的概率记为 $P(X, Y, Z)$。如果 $P(X, Z)P(Y, Z) = P(X, Y, Z)P(Z)$，则称 $X, Y$ 在给定 $Z$ 的条件下独立，记为 $X \perp_P Y \mid Z$。

图模型通过以下图表达多个条件独立性（CI）关系：对于 $\{X_1, \ldots, X_p\}$ 的不相交子集 $X_A, X_B, X_C$，边连接的方式使得

$$X_A \perp_P X_B \mid X_C \iff A \perp_E B \mid C.$$

然而，一般来说，对于某些概率 $P$，这样的边集 $E$ 可能不存在。

**例45** 设 $X, Y$ 是等概率取0和1的随机变量，并假设 $Z$ 是 $X + Y$ 除以2的余数。因为 $(X, Y)$ 等概率地取四个值，我们有

$P(X)P(Y) = P(X, Y)$

并且发现 $X, Y$ 是独立的。然而，$(X, Z), (Y, Z), (X, Y, Z)$ 中的每一个都等概率地取四个值，而 $Z$ 等概率地取两个值。因此，我们有

$P(X, Z)P(Y, Z) = \frac{1}{4} \cdot \frac{1}{4} \neq \frac{1}{4} \cdot \frac{1}{2} = P(X, Y, Z)P(Z)$，

这意味着在给定 $Z$ 的条件下，$X, Y$ 不是条件独立的。从 (5.1) 中的蕴含关系 $\Longleftarrow$，我们发现 $X, Z, Y$ 在此顺序下不是连接的。如果我们知道 $Z$ 的值，那么我们也知道 $X = Y$ 还是 $X \neq Y$，这意味着在给定 $Z$ 的条件下它们不是独立的。此外，$(X, Z), (Y, Z)$ 都不是独立的，它们应该作为边连接起来。因此，我们需要连接所有三条边，尽管该图无法表达 $X \perp_p Y$。因此，我们无法通过任何无向图来区分本例中的 CI 关系与不存在非平凡 CI 关系的情况。

然而，如果我们连接所有边，(5.1) 中的蕴含关系 $\Longleftarrow$ 就平凡地成立。我们说，对于概率 $P$ 的一个无向图是 $P$ 的马尔可夫网络，如果其边数是最小的，并且 (5.1) 中的蕴含关系 $\Longleftarrow$ 成立。

对于高斯变量，我们可以从协方差矩阵 $\Sigma \in \mathbb{R}^{P \times P}$ 获得 CI 性质。为简单起见，我们假设变量的均值为零。令 $\Theta$ 为 $\Sigma$ 的逆矩阵，并将概率密度矩阵写为

$f(x) = \sqrt{\frac{\det \Theta}{(2\pi)^p}} \exp \left\{ -\frac{1}{2} x^T \Theta x \right\} \quad (x \in \mathbb{R}^P)$。

那么，对于 $\{1, \dots, p\}$ 的不相交子集 $A, B, C$，它们在给定 $C$ 的条件下独立的充分必要条件是

$f_{A \cup C}(x_{A \cup C}) f_{B \cup C}(x_{B \cup C}) = f_{A \cup B \cup C}(x_{A \cup B \cup C}) f_C(x_C)$ (5.2)

对于任意 $x \in \mathbb{R}^p$，这等价于

$-\log \det \Sigma_{A \cup C} - \log \det \Sigma_{B \cup C} + \log \det \Sigma_{A \cup B \cup C} + \log \det \Sigma_C$
$= x_{A \cup C}^T \Theta_{A \cup C} x_{A \cup C} + x_{B \cup C}^T \Theta_{B \cup C} x_{B \cup C} - x_{A \cup B \cup C}^T \Theta_{A \cup B \cup C} x_{A \cup B \cup C} - x_C^T \Theta_C x_C$ (5.3)

对于任意 $x \in \mathbb{R}^p$，其中 $\Theta_S, x_S$ 分别是 $\Theta, x$ 中对应于集合 $S \subseteq \{1, \dots, p\}$ 的元素。在右侧的 $x_{A \cup B \cup C}^T \Theta_{A \cup B \cup C} x_{A \cup B \cup C}$ 中，$x_i \Theta_{i,j} x_j$（$i \in A$，$j \in B$）的值应为零，因为它们在左侧缺失。因此，我们要求 $\Theta$ 中由 $i \in A, j \in B$ 和 $i \in B, j \in A$ 索引的元素 $\Theta_{AB}, \Theta_{BA}$ 为零。另一方面，如果 $\Theta_{AB} = \Theta_{BA} = 0$，那么 (5.3) 的两边都为零（命题 15）。

## 命题 15 (Lauritzen [18])

$\Theta_{AB} = \Theta_{BA}^T = 0 \implies \det \Sigma_{A \cup C} \det \Sigma_{B \cup C} = \det \Sigma_{A \cup B \cup C} \det \Sigma_C$

证明见附录。

## 示例 46

因为 $\Theta = \begin{bmatrix} \theta_{1,1} & 0 & \theta_{1,3} \\ 0 & \theta_{2,2} & \theta_{2,3} \\ \theta_{1,3} & \theta_{2,3} & \theta_{3,3} \end{bmatrix}$ 意味着

$\Sigma = \frac{1}{\det \Theta} \begin{bmatrix} \theta_{2,2}\theta_{3,3} - \theta_{2,3}^2 & \theta_{1,3}\theta_{2,3} & -\theta_{1,3}\theta_{2,2} \\ \theta_{1,3}\theta_{2,3} & \theta_{1,1}\theta_{3,3} - \theta_{1,3}^2 & -\theta_{2,3}\theta_{1,1} \\ -\theta_{1,3}\theta_{2,2} & -\theta_{2,3}\theta_{1,1} & \theta_{1,1}\theta_{2,2} \end{bmatrix}$，

我们有

$\det \Sigma_{\{1,3\}} \det \Sigma_{\{2,3\}}$
$= \frac{1}{(\det \Theta)^2} \{(\theta_{2,2}\theta_{3,3} - \theta_{2,3}^2)\theta_{1,1}\theta_{2,2} - \theta_{1,3}^2\theta_{2,2}^2\} \cdot \frac{1}{(\det \Theta)^2} \{(\theta_{1,1}\theta_{3,3} - \theta_{1,3}^2)\theta_{1,1}\theta_{2,2} - \theta_{2,3}^2\theta_{1,1}^2\}$
$= \frac{1}{(\det \Theta)^4} \theta_{1,1}\theta_{2,2}(\theta_{1,1}\theta_{2,2}\theta_{2,3} - \theta_{1,1}\theta_{2,3}^2 - \theta_{2,2}\theta_{1,3}^2)^2$
$= \frac{\theta_{1,1}\theta_{2,2}}{(\det \Theta)^2} = \det \Sigma_{\{3\}} \det \Sigma_{\{1,2,3\}}$

因此，如果 $X_1, \ldots, X_p$ 是高斯变量，我们有 $\Theta_{AB} = \Theta_{BA}^T = 0 \iff (5.3)$。因此，我们有以下命题。

## 命题 16

如果 $X_1, \ldots, X_p$ 是高斯变量，我们有

$\Theta_{AB} = \Theta_{BA}^T = 0 \iff 存在 C \subseteq \{1, 2, \ldots, p\} 使得 X_A \perp_P X_B \mid X_C$。

特别地，对于 $D \cap (A \cup B) = \phi$，我们有

$X_A \perp_P X_B \mid X_C, C \subseteq D \implies X_A \perp_P X_B \mid X_D$。

正如我们在示例 45 中看到的，$X \perp_P Y$ 并不意味着 $X \perp_P Y \mid Z$。然而，对于高斯分布，根据命题 16，不存在这样的例子。该命题在本章中很有用（图 5.2）。

## 命题 17

[Pearl and Paz, 1985] 假设我们构造一个无向图 $(V, E)$，使得对于 $i, j \in V$ 和 $S \subseteq V$，$\{i, j\} \in E \iff X_i \perp_P X_j \mid X_S$。那么，对于 $V$ 的所有不相交子集 $A, B, C$，$X_A \perp_P X_B \mid X_C \iff A \perp_E B \mid C$ 当且仅当概率 $P$ 满足以下条件。

$X_A \perp_P X_B \mid X_C \iff X_B \perp_P X_A \mid X_C$ (5.4)

### 5.1 图模型

159

![](img/b3e5497dae0cef2e187245150cf9b652_167_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_167_1.png)

![](img/b3e5497dae0cef2e187245150cf9b652_167_2.png)

![](img/b3e5497dae0cef2e187245150cf9b652_167_3.png)

图 5.2 在命题 16 中，对于高斯变量，马尔可夫网络中每条边的存在等价于精度矩阵中对应元素的非零性。左图和右图中的红、蓝、绿、黄、黑、粉色对应

$X_A \perp_P (X_B \cup X_D) \mid X_C \Longrightarrow X_A \perp_P X_B|X_C, X_A \perp_P X_D \mid X_C$ (5.5)

$X_A \perp_P (X_C \cup X_D) \mid X_B, X_A \perp_E X_D \mid (X_B \cup X_C) \Longrightarrow X_A \perp_E (X_B \cup X_D) \mid X_C$ (5.6)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D)$ (5.7)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_k \mid X_C$ 或 $X_k \perp_E X_B|X_C$ (5.8)

对于 $k \notin A \cup B \cup C$，其中每个方程中的 $A, B, C, D$ 是 $V$ 的不相交子集。

证明见附录。

在这五个关系中，前三个对任何概率模型都成立。第四个对于高斯分布根据命题 16 成立。我们只证明最后一个关系对高斯分布成立。如果 $k \in A$ 或 $k \in B$，则该关系显然成立。如果 $X_A \perp X_k|C$ 和 $X_B \perp X_k|C$ 都不成立，则与 $X_A \perp A_B|X_C$ 矛盾，因为该分布是高斯分布。

在本章中，我们考虑从由 $p$ 个变量 $X_1, \ldots, X_p$ 的 $N$ 个元组组成的观测值 $X \in \mathbb{R}^{N \times p}$ 中估计马尔可夫网络的边集 $E$。根据命题 16，我们只需要估计精度矩阵 $\Theta$，即协方差矩阵的逆。如果我们将观测值 $X$ 的每个元素写为 $x_{i,j}$，那么对于 $\bar{x}_j := \frac{1}{N} \sum_{i=1}^N x_{i,j}$，人们可能会考虑计算样本协方差

矩阵 $S = (s_{i,j})$，其元素为 $s_{i,j} := \frac{1}{N} \sum_{i=1}^N (x_{i,j} - \bar{x}_j)^2$，并检验每个元素是否为零。

然而，我们立即发现这个过程会导致问题。首先，矩阵 $S$ 并不总是可逆的。特别是在稀疏情况下，我们假设变量数 $p$ 相对于样本数 $N$ 较大，例如在从 $N = 100$ 个病例/对照的 $p = 10, 000$ 个基因表达数据中寻找哪些基因影响疾病时。$S$ 是非负定的，可以使用矩阵 $A \in \mathbb{R}^{N \times p}$ 表示为 $A^T A$。如果 $p > N$，那么 $S \in \mathbb{R}^{p \times p}$ 的秩最多为 $N (< p)$，因此 $S$ 不是非奇异的。

即使 $p < N$，由于我们是从样本估计 $\Theta$，即使 $X_A \perp\!\!\!\!\!\!\perp X_B \mid X_C$，对应于 $\Theta_{AB}$ 的 $S_{AB}$ 的所有元素恰好为零的可能性也很小。因此，如果不应用类似统计检验的方法，我们就无法推断出正确的结论。

### 5.2 图 Lasso

在上一节中，在 $p > N$ 的情况下，我们观察到即使我们正确估计了样本协方差矩阵 $S$，也无法正确估计 $X_1, \ldots, X_p$ 之间的 CI 关系。在本节中，我们使用 Lasso 来考虑区分每个元素 $\Theta_{i,j}$ 是否为零（图 Lasso[12]）。

我们首先注意到，如果我们将 $p$ 个变量的高斯密度函数表示为 $f_{\Theta}(x_1, \ldots, x_p)$，则对数似然可以计算为

$$\frac{1}{N} \sum_{i=1}^{N} \log f_{\Theta}(x_{i,1}, \ldots, x_{i,p})$$
$$= \frac{1}{2} \log \det \Theta - \frac{p}{2} \log(2\pi) - \frac{1}{2N} \sum_{i=1}^{N} \sum_{j=1}^{p} \sum_{k=1}^{p} x_{i,j} \theta_{j,k} x_{i,k}$$
$$= \frac{1}{2} \{\log \det \Theta - p \log(2\pi) - \text{trace}(S\Theta)\}, \quad (5.9)$$

其中我们使用了

$$\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{p} \sum_{k=1}^{p} x_{i,j} \theta_{j,k} x_{i,k} = \sum_{j=1}^{p} \sum_{k=1}^{p} \theta_{j,k} \frac{1}{N} \sum_{i=1}^{N} x_{i,j} x_{i,k} = \sum_{j=1}^{p} \sum_{k=1}^{p} s_{j,k} \theta_{j,k}.$$

接下来，我们用 $\lambda \geq 0$ 对 (5.9) 进行 L1 正则化。注意，关于非负定 $\Theta$ 最大化

$$\frac{1}{N} \sum_{i=1}^{N} \log f_{\Theta}(x_i) - \frac{1}{2} \lambda \sum_{j \neq k} |\theta_{j,k}|$$

等价于

## 5.2 图形套索

$$\log \det \Theta - \text{trace}(S\Theta) - \lambda \sum_{j \neq k} |\theta_{j,k}| \, .$$

(5.10)

为简便起见，下文将矩阵 $A$ 的行列式记为 $|A|$ 或 $\det A$。

一般地，若用 $A_{i,j}$ 表示从矩阵 $A \in \mathbb{R}^{p \times p}$ 中删去第 $i$ 行和第 $j$ 列后得到的矩阵，则有

$$\sum_{j=1}^{p} (-1)^{k+j} a_{i,j} |A_{k,j}| = \begin{cases} |A|, & i = k \\ 0, & i \neq k \end{cases} \, .$$

(5.11)

假设 $|A| \neq 0$。若矩阵 $B$ 的 $(j, k)$ 元素为 $b_{j,k} = (-1)^{k+j} |A_{k,j}| / |A|$，则 $AB$ 为单位矩阵。事实上，由式 (5.11) 可得

$$\sum_{j=1}^{p} a_{i,j} b_{j,k} = \sum_{j=1}^{p} a_{i,j} (-1)^{k+j} \frac{|A_{k,j}|}{|A|} = \begin{cases} 1, & i = k \\ 0, & i \neq k \end{cases} \, .$$

此后，我们将这样的矩阵 $B$ 记为 $A^{-1}$。接着，我们注意到 $|A|$ 对 $a_{i,j}$ 的导数为 $(-1)^{i+j} |A_{i,j}|$。事实上，我们观察到，若在式 (5.11) 中令 $i = k$，则 $|A|$ 中 $a_{i,j}$ 的系数为 $(-1)^{i+j} |A_{i,j}|$。此外，若将 $\text{trace}(S\Theta) = \sum_{i=1}^{p} \sum_{j=1}^{p} s_{i,j} \theta_{i,j}$ 对 $\Theta$ 的 $(k, h)$ 元素 $\theta_{k,h}$ 求导，则结果为 $S$ 的 $(k, h)$ 元素 $s_{k,h}$。再者，若将 $\log \det \Theta$ 对 $\theta_{k,h}$ 求导，我们有

$$\frac{\partial \log |\Theta|}{\partial \theta_{k,h}} = \frac{1}{|\Theta|} \frac{\partial |\Theta|}{\partial \theta_{k,h}} = \frac{1}{|\Theta|} (-1)^{k+h} |\Theta_{k,h}| \, ,$$

这正是 $\Theta^{-1}$ 的 $(h, k)$ 元素。由于 $\Theta$ 是对称的，$\Theta^{-1}$ 也是对称的：

$$\Theta^T = \Theta \implies (\Theta^{-1})^T = (\Theta^T)^{-1} = \Theta^{-1} \, .$$

因此，使式 (5.10) 最大化的 $\Theta$ 是以下方程的解：

$$\Theta^{-1} - S - \lambda \Psi = 0 \, ,$$

(5.12)

其中 $\Psi = (\psi_{j,k})$，当 $s = t$ 时 $\psi_{j,k} = 0$，否则

$$\psi_{j,k} = \begin{cases} 1, & \theta_{j,k} > 0 \\ [-1, 1], & \theta_{j,k} = 0 \\ -1, & \theta_{j,k} < 0 \end{cases}$$

该解可通过构建非负定问题的拉格朗日乘子并应用 KKT 条件得到：

$-\log \det \Theta + \text{trace}(S\Theta) + \lambda \sum_{j \neq k} |\theta_{j,k}| + <\Gamma, \Theta> \rightarrow \min$

1. $\Theta \succeq 0$
2. $\Gamma \succeq 0, \Theta^{-1} - S - \lambda \Psi + <\Gamma, \partial \Theta> = 0$
3. $<\Gamma, \Theta> = 0$

其中 $A \succeq 0$ 表示 $A$ 是非负定的，$<A, B>$ 表示矩阵 $A, B$ 的内积 $\text{trace}(A^T B)$。由于 $\Gamma, \Theta \succeq 0$，$<\Gamma, \Theta> = 0$ 意味着 $\text{trace}(\Theta \Gamma) = \text{trace}(\Gamma^{1/2} \Theta \Gamma^{1/2}) = 0$，这进一步意味着 $\Gamma = 0$，因为 $\Gamma^{1/2} \Theta \Gamma^{1/2} \succeq 0$。因此，我们得到式 (5.7)。

接下来，我们求解式 (5.12) 的解 $\Theta$。令 $W$ 为 $\Theta$ 的逆矩阵。将矩阵 $\Psi, \Theta, S, W \in \mathbb{R}^{p \times p}$ 分块，其中左上角元素块的大小为 $(p-1) \times (p-1)$，我们写作

$\Psi = \begin{bmatrix} \Psi_{1,1} & \psi_{1,2} \\ \psi_{2,1} & \psi_{2,2} \end{bmatrix}, \quad S = \begin{bmatrix} S_{1,1} & s_{1,2} \\ s_{2,1} & s_{2,2} \end{bmatrix}, \quad \Theta = \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix}$

$\begin{bmatrix} W_{1,1} & w_{1,2} \\ w_{2,1} & w_{2,2} \end{bmatrix} \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix} = \begin{bmatrix} I_{p-1} & 0 \\ 0 & 1 \end{bmatrix}, \quad (5.13)$

其中我们假设 $\theta_{2,2} > 0$。若 $\Sigma$ 是正定的，则 $\Theta$ 的特征值是 $\Sigma$ 特征值的倒数，且 $\Theta$ 是正定的。因此，若我们用前 $p-1$ 个零和最后一个 1 构成的向量相乘，则其值（二次型）应为正。

然后，由式 (5.12) 两边的右上部分，我们有

$w_{1,2} - s_{1,2} - \lambda \psi_{1,2} = 0 \quad (5.14)$

其中 $\Theta^{-1}$ 的右上部分为 $w_{1,2}$。由式 (5.13) 两边的右上部分，我们有

$W_{1,1} \theta_{1,2} + w_{1,2} \theta_{2,2} = 0. \quad (5.15)$

若令 $\beta = \begin{bmatrix} \beta_1 \\ \vdots \\ \beta_{p-1} \end{bmatrix} := -\frac{\theta_{1,2}}{\theta_{2,2}}$，则由式 (5.14)、(5.15) 可得以下方程：

$W_{1,1} \beta - s_{1,2} + \lambda \phi_{1,2} = 0 \quad (5.16)$
$w_{1,2} = W_{1,1} \beta \quad (5.17)$

![](img/b3e5497dae0cef2e187245150cf9b652_171_0.png)

图 5.3 图形套索的核心部分 [12]。更新 $W_{1,1}$、$w_{1,2}$，其中黄色和绿色元素分别为 $W_{1,1}$ 和 $w_{1,2}$。$w_{2,1}$ 中存储的值与 $w_{1,2}$ 相同。在此例中（$p=4$），我们重复四个步骤。对角线元素与 $S$ 的对角线元素保持相同

其中 $\phi_{1,2} \in \mathbb{R}^{p-1}$ 的第 $j$ 个元素为 $\begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$。事实上，$\psi_{1,2} \in \mathbb{R}^{p-1}$ 的每个元素由 $\theta_{1,2}$ 的符号（正/负/零）决定。此外，即使我们翻转符号 $[-1, 1]$，其包含的值也包含在其中。由 $\theta_{2,2} > 0$ 可知，$\beta$ 中元素的符号与 $\theta_{1,2}$ 的符号相反，因此我们有 $\psi_{1,2} = -\phi_{1,2}$。

我们按如下方式求解式 (5.12)：首先，求解式 (5.16) 得到 $\beta$，将其代入式 (5.17) 得到 $w_{1,2}$，由于对称性，$w_{1,2}$ 与 $w_{2,1}$ 相同。我们重复此过程，改变 $W_{1,1}$、$w_{1,2}$ 的位置。对于 $j = 1, \dots, p$，$W_{1,1}$ 被视为 $W$，但排除第 $j$ 行和第 $j$ 列；$w_{1,2}$ 是 $W$ 的第 $j$ 列，但排除第 $j$ 个元素（图 5.3）。

若输入 $A := W_{1,1} \in \mathbb{R}^{(p-1) \times (p-1)}$、$b = s_{1,2} \in \mathbb{R}^{p-1}$ 和 $c_j := b_j - \sum_{k \neq j} a_{j,k} \beta_k$，则满足式 (5.16) 的每个 $\beta_j$ 计算如下：

$$\beta_j = \begin{cases} \frac{c_j - \lambda}{a_{j,j}}, & c_j > \lambda \\ 0, & -\lambda < c_j < \lambda \\ \frac{c_j + \lambda}{a_{j,j}}, & c_j < -\lambda \end{cases} \quad (5.18)$$

在最后阶段，对于 $j = 1, \dots, p$，若执行以下一个循环，即可得到 $\Theta$ 的估计值：

$$\theta_{2,2} = [w_{2,2} - w_{1,2}^T \beta]^{-1} \quad (5.19)$$
$$\theta_{1,2} = -\beta \theta_{2,2} \quad (5.20)$$

其中式 (5.19) 由式 (5.13) 和 $\beta = -\theta_{1,2} / \theta_{2,2}$ 推导得出。

$$\theta_{2,2}(w_{2,2} - w_{1,2} \beta) = \theta_{2,2} w_{2,2} - \theta_{2,2} w_{1,2} (-\theta_{1,2} / \theta_{2,2}) = 1$$

例如，我们可以构建以下过程：

```python
import copy as c
```

```python
def inner_prod(x, y):
    return np.dot(x, y)
```

```python
def soft_th(lambd, x):
    return np.sign(x) * np.maximum(np.abs(x) - lambd, 0)
```

```python
def graph_lasso(s, lambd=0):
    s = np.array(s)
    W = s; p = s.shape[1]; beta = np.zeros((p-1, p)); w = s.shape[0]
    beta_out = beta; eps_out = 1
    while eps_out > 0.01:
        for j in range(p):
            a = np.delete(np.delete(W, j, 0), j, 1); b = np.delete(s, j, 0)[:, j]
            beta_in = beta[:, j]; eps_in = 1
            while eps_in > 0.01:
                for h in range(p - 1):
                    cc = b[h] - inner_prod(np.delete(a, h, 1)[h, :],
                                          np.delete(beta, h, 0)[:, j])
                    beta[h, j] = soft_th(lambd, cc) / a[h, h]
                eps_in = np.max(beta[:, j]-beta_in); beta_in = beta[:, j]
            m = list(np.arange(j)); n = list(np.arange(j+1, w)); z = m + n
            W[z, j] = np.dot(a, beta[:, j])
        eps_out = np.max(beta - beta_out); beta_out = beta
    theta = np.zeros((p, p))
    for j in range(p - 1):
        m1 = list(np.arange(j)); n1 = list(np.arange(j+1, p)); z1 = m1 + n1
        theta[j, j] = 1 / (W[j, j] - np.dot(np.delete(W, j, 1)[j, :], beta[:, j]))
        theta[z1, j] = -beta[:, j] * theta[j, j]
    return theta
```

**示例 47** 我们通过连接满足 $\theta_{s,t} \neq 0$ 的 $s, t$ 作为边来构建一个无向图。为此，我们基于 $\Theta = (\theta_{s,t})$（其值先验已知）生成包含 $N = 100$ 组 $p = 5$ 个变量的数据。

```python
Theta = np.array([  2,  0.6,    0,    0,  0.5,  0.6,    2, -0.4,  0.3,
                   0,
                   0, -0.4,    2, -0.2,    0,    0,  0.3, -0.2,    2,
                  -0.2,
                 0.5,    0,    0, -0.2,    2]).reshape(-1, 5)
Sigma = np.linalg.inv(Theta)
meanvex = np.repeat(0, 5)
dat = np.random.multivariate_normal(meanvex, Sigma, 20)
# 使用选项 meanvec、Sigma、行数和 d 生成样本矩阵
s = np.dot(dat.T, dat) / dat.shape[0]
```

对于该数据，我们使用 Python 函数 `graph_lasso` 检测是否存在边，该函数识别矩阵 `Theta` 的每个元素是否为零。

print(Theta)
print(graph_lasso(s))
print(graph_lasso(s, lambd=0.015))
print(graph_lasso(s, lambd=0.03))
print(graph_lasso(s, lambd=0.05))

[[ 2.    0.6   0.    0.    0.5]
 [ 0.6   2.   -0.4   0.3   0. ]
 [ 0.   -0.4   2.   -0.2   0. ]
 [ 0.    0.3  -0.2   2.   -0.2]
 [ 0.5   0.    0.   -0.2   2. ]]

[[ 1.97807006  1.15728552 -0.47649035 -0.27201922  0.        ]
 [ 1.03974561  4.60685141 -1.19481008 -0.8518516   0.        ]
 [-0.73633181 -1.44366959  2.69452257 -0.03160908  0.        ]
 [-0.40712817 -0.8482483  -0.07650469  3.18838575  0.        ]
 [ 0.36613546  0.08564106 -0.04754625 -0.38631843  0.        ]]

[[ 1.9071585   0.96123405 -0.3886621  -0.18630648  0.        ]
 [ 0.90432894  4.241687   -0.96802707 -0.6299007   0.        ]
 [-0.6214451  -1.12295673  2.5529065  -0.02865047  0.        ]
 [-0.30195558 -0.5775031  -0.05234382  3.06818812  0.        ]
 [ 0.30589661  0.         -0.         -0.29761716  0.        ]]

[[ 1.84222688  0.80205932 -0.31234238 -0.10776763  0.        ]
 [ 0.77783835  3.97015221 -0.77375336 -0.43162047  0.        ]
 [-0.51480995 -0.86542667  2.44687863 -0.00580757  0.        ]
 [-0.20418144 -0.35635536 -0.01732597  2.98291302  0.        ]
 [ 0.2499727  -0.         -0.         -0.22831951  0.        ]]

[[ 1.77360739  0.63208313 -0.22271588 -0.00973984  0.        ]
 [ 0.62803796  3.73503704 -0.54997438 -0.19226862  0.        ]
 [-0.38590969 -0.59218519  2.34789316 -0.         0.        ]
 [-0.08426312 -0.11344623 -0.          2.91895008  0.        ]
 [ 0.18224283 -0.         -0.         -0.14007189  0.        ]]]

对于上述生成的数据，我们在图5.4中绘制了λ = 0, 0.015, 0.03, 0.05的无向图。我们观察到，λ的值越大，图中的边数就越多。

在实际的图形Lasso数据处理中，使用的是`glasso`（`glasso`无法在Windows环境中使用）。在本书中，我们转而构建了`graphical_lasso`函数。

**示例48** 我们可以通过`glasso`执行与示例47相同的过程。

```python
from sklearn.covariance import graphical_lasso
```

![](img/b3e5497dae0cef2e187245150cf9b652_174_0.png)

图5.4 在示例47中，我们固定一个无向图并基于该图生成数据。然后，我们从样本中估计出无向图。我们观察到，λ的值越大，图中的边数就越多

```python
print(np.linalg.inv(s))
print(graphical_lasso(s, alpha=0))
print(graphical_lasso(s, alpha=0.5))
```

[[ 2.39109383  1.71968295 -0.94265006 -0.68594036  0.44167997]
 [ 1.71968295  5.17956576 -1.58852429 -1.1280933   0.1937837 ]
 [-0.94265006 -1.58852429  2.85509452  0.11153456 -0.13675178]
 [-0.68594036 -1.1280933   0.11153456  3.3223082  -0.46550057]
 [ 0.44167997  0.1937837  -0.13675178 -0.46550057  1.54146689]]

(array([[ 0.60991308, -0.15321605,  0.10785499,  0.05203513, -0.13021614],
       [-0.15321605,  0.29148676,  0.11071387,  0.06893388,  0.03789647],
       [ 0.10785499,  0.11071387,  0.44607469,  0.0461012 ,  0.00867337],
       [ 0.05203513,  0.06893388,  0.0461012 ,  0.34548595,  0.08484593],
       [-0.13021614,  0.03789647,  0.00867337,  0.08484593,  0.70767143]]),
array([[ 2.39109383,  1.71968295, -0.94265006, -0.68594036,  0.44167997],
       [ 1.71968295,  5.17956576, -1.58852429, -1.1280933 ,  0.1937837 ],
       [-0.94265006, -1.58852429,  2.85509452,  0.11153456, -0.13675178],
       [-0.68594036, -1.1280933 ,  0.11153456,  3.3223082 , -0.46550057],
       [ 0.44167997,  0.1937837 , -0.13675178, -0.46550057,  1.54146689]]))

(array([[0.60991308, 0.       , 0.       , 0.       , 0.       ],
       [0.       , 0.29148676, 0.       , 0.       , 0.       ],
       [0.       , 0.       , 0.44607469, 0.       , 0.       ],
       [0.       , 0.       , 0.       , 0.34548595, 0.       ],
       [0.       , 0.       , 0.       , 0.       , 0.70767143]]),
array([[ 1.63957789,  0.       , -0.       , -0.       ,  0.       ],
       [ 0.       ,  3.43068757, -0.       , -0.       , -0.       ],
       [-0.       , -0.       ,  2.24177703, -0.       , -0.       ],
       [-0.       , -0.       , -0.       ,  2.89447373, -0.1      ],
       [ 0.       , -0.       , -0.       , -0.       ,  1.41308517]]))

当我们使用Python的数值数据输出绘制图时，无论是有向图还是无向图，都会使用`igraph` Python包。利用该包，我们可以从一个大小为$p$的对称矩阵$A = (a_{i,j})$绘制一个无向图，其中当且仅当$a_{i,j} \neq 0$时，节点$(i, j)$相连。此外，我们还用它来从精度矩阵$\Theta$绘制无向图。例如，我们可以构建如下`adj`函数。

```python
def adj(mat):
    p = mat.shape[1]; ad = np.zeros((p, p))
    for i in range(p - 1):
        for j in range((i + 1), p):
            if mat[i, j] == 0:
                ad[i, j] = 0
            else:
                ad[i, j] = 1
    g = igraph.Graph.Adjacency(ad.tolist(), mode=igraph.ADJ_MAX)
    g.vs["label"] = list(range(g.vcount()))
    return igraph.plot(g, bbox=(300, 300))
```

然而，要在一次显示中绘制具有数百个顶点的图并不容易。特别是在`igraph`包中，即使缩小顶点大小，顶点和边也会重叠。因此，可能更合适的做法是仅使用R程序来获取邻接矩阵，而使用其他绘图软件来显示图形。² 如果显示用于论文提交、重要演示等，使用这种应用软件甚至更好。可以说，图形模型结构估计的任务是获取图的数学描述，而不是显示图本身。

**示例49** *(乳腺癌)* 我们对数据集`breast-cancer.csv`（$N = 250$, $p = 1000$）执行图形Lasso。该过程的目的是寻找乳腺癌患者基因表达之间的关系。当我们执行以下程序时，我们观察到$\lambda$的值越小，执行时间越长。我们绘制了$\lambda = 0.75$时，前200个基因（共$p = 1000$个）的`glasso`输出（图5.5）。执行使用以下代码：

```python
import pandas as pd
```

```python
df = pd.read_csv("breastcancer.csv")
df.drop(df.columns[len(df.columns) - 1], axis=1, inplace=True)
df = df.values
```

² 例如Cytoscape (https://cytoscape.org/)。

![](img/b3e5497dae0cef2e187245150cf9b652_176_0.png)

图5.5 我们绘制了$\lambda = 0.75$时前200个基因的输出。为了显示，我们使用了绘图应用程序（Cytoscape）而不是`igraph`

```python
w = np.zeros((250, 1000))
for i in range(1000):
    w[:, i] = df[:, i]
x = w; s = np.dot(x.T, x) / 250
fit = graphical_lasso(s, 0.75)
print(np.sum(list(map(lambda x: x == 0, fit[1]))))
y = pd.DataFrame(columns=["y"]); z = pd.DataFrame(columns=["z"])
for i in range(999):
    for j in range((i + 1), 1000):
        if fit[1][i, j] != 0:
            y = y.append(pd.DataFrame({"y": [i]}))
            z = z.append(pd.DataFrame({"z": [j]}))
y.index = np.arange(i, len(y) + 1)
z.index = np.arange(i, len(z) + 1)
edges = pd.concat([y, z], axis=1)
edges.to_csv("edges.csv")
```

无向图的边存储在`edges.csv`中。我们将该文件输入Cytoscape以获得输出。

尽管到目前为止，我们已经讨论了图形Lasso的算法，但我们尚未提及如何设置$\lambda$的值，以及图形Lasso在大样本量$N$下的正确性（缺失/多余的边和参数估计）。

Ravikumar等人[23]提出了一个理论上保证图形Lasso过程正确性的结果：存在一个参数$\alpha$和由$\Theta$确定的函数$f, g$，使得当$\lambda$为$f(\alpha)/\sqrt{N}$时，

1.  $\Theta - \hat{\Theta}$的最大元素被$g(\alpha)/\sqrt{N}$上界限定的概率可以任意小，并且
2.  $\Theta$和$\hat{\Theta}$中的边集一致的概率可以任意大

随着样本量$N$的增长，其中$\hat{\Theta}$是通过图形Lasso获得的$\Theta$的估计值。

尽管该论文建议$\lambda$应为$O(1/\sqrt{N})$，但参数$\alpha$是未知的，无法从$N$个样本中估计，这意味着无法获得保证正确性的$\lambda$。此外，该理论假设了$\alpha$的一个范围，我们无法从样本中得知该条件是否满足。即使已知$\lambda$值，该论文也没有证明$\lambda$的选择是最优的。然而，参考文献[23]声称，对于大的$N$，在广泛的$\alpha$范围内可以获得一致性，并且参数估计以$O(1/\sqrt{N})$的速度改进。

### 5.3 基于准似然的图形模型估计

如果响应变量是连续和离散变量，我们可以通过线性和逻辑回归推断相关的协变量。此外，每个协变量可以是离散的或连续的。

对于响应变量$X_i$，如果协变量是$X_k$（$k \in \pi_i \subseteq \{1, \dots, p\} \setminus \{i\}$），我们考虑子集$\pi_i$为$X_i$的父集。即使我们获得了最优父集，我们也无法最大化数据的（正则化）似然。如果图具有树/森林结构，并且我们从根到叶寻找父集，那么可能获得精确的似然。然而，我们可能会想知道根应该在哪里，为什么我们要人为地假设这种结构等等。

因此，为了近似地实现最大化似然，我们独立地获取每个顶点（响应变量）的父集$\pi_i$（$i = 1, \dots, p$）。我们可以选择以下之一：

- 1. $j \in \pi_i$ 且 $i \in \pi_j \implies$ 连接$i, j$作为一条边（AND规则）
- 2. $j \in \pi_i$ 或 $i \in \pi_j \implies$ 连接$i, j$作为一条边（OR规则），

其中，对于每个响应变量，$\lambda$的选择可能不同。

尽管这种准似然方法[20]可能没有理论依据，但与图形Lasso相比，它可以应用于一般情况：

- 1. $p$个变量上的分布可能不是高斯分布
- 2. $p$个变量中的一些可能是离散的。

该方法的一个缺点是，当$\lambda$较小时，特别是对于大的$p$，与图形Lasso相比，它相当耗时。

**示例50** 我们使用准似然方法为乳腺癌数据集生成一个图。在下文中，我们检查了AND和OR 规则。尽管数据包含 1,000 个变量，但我们仅执行前 $p = 50$ 个变量。此时，AND 规则和 OR 规则之间的差异无法显现。当 $\lambda = 0.1$ 时，在 $p(p - 1)/2 = 1,225$ 个候选边中，有 243 条边（图 5.6，左）。

```python
from IPython.core.display import display, SVG
import igraph
import pandas as pd
from sklearn.linear_model import ElasticNet
```

```python
df = pd.read_csv("breastcancer.csv")
df.drop(df.columns[len(df.columns) - 1], axis=1, inplace=True)
df = df.values
```

```python
n = 250; p = 50
w = np.zeros((n, p))
for i in range(p):
    w[:, i] = df[:, i]
x = w[:, range(p)]; lambd = 0.1
model = list()
for j in range(p):
    m2 = list(np.arange(j)); n2 = list(np.arange(j + 1, p)); z2 = m2 + n2
    model.append(ElasticNet(alpha=lambd, l1_ratio=1).fit(X=x[:, z2], y=x[:, j]))
ad = np.zeros((p, p))
for i in range(p):
    for j in range(p - 1):
        k = j
        if j >= i:
            k = j + 1
        if model[i].coef_[j] != 0:
            ad[i, k] = 1
        else:
            ad[i, k] = 0
```

![](img/b3e5497dae0cef2e187245150cf9b652_178_0.png)

## 5.3 基于准似然的图模型估计

```python
# for AND
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] != ad[i, j]:
            ad[i, j] = 0; ad[j, i] = 0
u = list(); v = list()
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] == 1:
            u.append(i)
            v.append(j)
print(u, v)
print(ad)
adj(ad)
```

[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 6, 6, 6, 7, 7, 7, 7, 7, 7, 7, 8, 8, 8, 8, 8, 8, 8, 8, 9, 9, 9, 9, 9, 9, 9, 10, 10, 10, 10, 10, 10, 11, 11, 11, 11, 11, 11, 11, 11, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 13, 13, 14, 14, 14, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 15, 16, 16, 16, 16, 16, 16, 16, 17, 17, 17, 17, 17, 17, 17, 17, 17, 18, 18, 18, 18, 18, 19, 19, 19, 20, 20, 20, 20, 20, 21, 21, 21, 21, 21, 21, 22, 22, 22, 22, 22, 22, 22, 23, 23, 23, 23, 23, 23, 24, 24, 24, 24, 25, 25, 25, 25, 25, 26, 26, 26, 26, 27, 27, 27, 27, 28, 28, 28, 28, 28, 29, 29, 29, 29, 29, 29, 30, 30, 30, 30, 30, 30, 30, 31, 31, 32, 32, 33, 33, 33, 34, 34, 35, 35, 35, 36, 36, 36, 37, 37, 37, 37, 37, 39, 39, 41, 41, 42, 42, 42, 43, 43, 44, 44, 46, 46, 46, 48] [1, 11, 12, 17, 21, 22, 23, 27, 40, 45, 47, 49, 3, 4, 9, 15, 17, 20, 22, 25, 26, 33, 36, 42, 8, 9, 14, 18, 19, 20, 23, 28, 37, 49, 4, 7, 16, 17, 20, 22, 45, 8, 19, 20, 27, 29, 31, 9, 10, 14, 20, 23, 24, 30, 32, 38, 40, 44, 7, 11, 13, 17, 29, 35, 43, 46, 11, 12, 14, 16, 40, 48, 9, 13, 17, 18, 20, 28, 44, 45, 49, 17, 24, 27, 31, 33, 36, 41, 11, 15, 19, 27, 41, 47, 16, 17, 28, 32, 34, 40, 42, 46, 19, 21, 24, 27, 38, 39, 42, 44, 49, 14, 15, 16, 24, 44, 17, 22, 25, 26, 29, 30, 31, 40, 45, 46, 48, 19, 24, 28, 30, 35, 20, 23, 26, 34, 40, 42, 47, 48, 19, 24, 41, 43, 26, 43, 47, 22, 23, 33, 36, 41, 22, 28, 29, 34, 35, 49, 24, 27, 31, 34, 36, 46, 49, 27, 32, 34, 39, 40, 41, 28, 38, 44, 47, 38, 39, 41, 45, 49, 36, 39, 41, 42, 48, 28, 30, 46, 49, 29, 38, 44, 47, 49, 30, 31, 44, 46, 47, 49, 33, 35, 38, 43, 46, 48, 49, 32, 44, 46, 48, 34, 35, 44, 40, 41, 37, 38, 44, 37, 41, 45, 38, 44, 45, 48, 49, 40, 41, 48, 49, 46, 48, 49, 47, 49, 45, 49, 47, 48, 49, 49]

[[0. 1. 0. ... 1. 0. 1.]
 [1. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 1.]
 ...
 [1. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 1.]
 [1. 0. 1. ... 0. 1. 0.]]

```python
# for OR
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] != ad[j, i]:
            ad[i, j] = 1; ad[j, i] = 1
print(ad)
adj(ad)
```

[[0. 1. 0. ... 1. 0. 1.]
 [1. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 1.]
 ...
 [1. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 1.]
 [1. 0. 1. ... 0. 1. 0.]]

## 示例 5.1

我们从 $p$ 个二元变量的 $N$ 个样本（breastcancer.csv 中值的 $\pm$ 符号）构建一个无向图。

```python
from sklearn.linear_model import LogisticRegression
import scipy.stats as ss
```

```python
df = pd.read_csv("breastcancer.csv")
df.drop(df.columns[len(df.columns) - 1], axis=1, inplace=True)
df = df.values
```

```python
w = np.zeros((250, 1000))
for i in range(1000):
    w[:, i] = df[:, i]
w = (np.sign(w) + 1) / 2
p = 50; x = w[:, range(p)]; lambd = 0.15
x[x == 0] = -1
model = list()
for j in range(p):
    m3 = list(np.arange(j)); n3 = list(np.arange(j+1, p)); z3 = m3 + n3
    model.append(LogisticRegression(C=(1/(250*lambd)), penalty="l1", solver="liblinear",
                                    fit_intercept=True).fit(X=x[:, z3], y=x[:, j]))
```

```python
print(model[1].coef_)
ad = np.zeros((p, p))
for i in range(p):
    for j in range(p - 1):
        k = j
        if j >= i:
            k = j + 1
        if model[i].coef_[:, j] != 0:
            ad[i, k] = 1
        else:
            ad[i, k] = 0
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] != ad[i, j]:
            ad[i, j] = 0; ad[j, i] = 0
print(ad)
print(np.sum(ad)); adj(ad)
```

```
[[0.         0.         0.         0.03113447 0.         0.        ]
 [0.         0.         0.         0.         0.0374947  0.        ]
 [0.         0.         0.         0.         0.         0.        ]
 [0.         0.         0.         0.03081407 0.         0.        ]
 [0.05838555 0.00054114 0.         0.         0.         0.        ]
 [0.         0.         0.14071421 0.13826125 0.         0.        ]
 [0.         0.0691467  0.         0.15840297 0.         0.        ]
 [0.         0.         0.         0.         0.         0.        ]
 [0.         ]]
[[0. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 0.]
 ...
 [0. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 0. 0.]
 [0. 0. 0. ... 0. 1. 0.]]
210.0
```

### 5.4 联合图 Lasso

到目前为止，我们已经从数据 $X \in \mathbb{R}^{N \times p}$ 生成了无向图。接下来，我们考虑从 $X_1 \in \mathbb{R}^{N_1 \times p}$ 和 $X_2 \in \mathbb{R}^{N_2 \times p}$（$N_1 + N_2 = N$）分别生成一个图（联合图 Lasso）。我们可以假设一个监督学习，其中 $y \in \{1, 2\}^N$，使得 $X_1, X_2$ 分别来自 $X$ 中 $y_i = 1$ 和 $y_i = 2$ 的行 $i$。其思想是，当两个图具有相似性质时，利用 $N$ 个样本：如果分别从 $X_1$ 和 $X_2$ 生成两个图，其估计结果将比应用联合图 Lasso 所获得的结果更差。例如，假设我们为 $p$ 个基因的病例和对照表达数据生成两个基因调控网络。在这种情况下，两个图将是相似的，尽管某些边可能不同。

联合图 Lasso（JGL；Danaher-Witten 2014）[8] 将 (5.10) 的最大化扩展为

$$\sum_{i=1}^{K} N_k \log \det \Theta_k - \text{trace}(S\Theta_k) - P(\Theta_1, \dots, \Theta_K) \quad (5.21)$$

其中 $y \in \{1, 2, \dots, K\}$（$K \geq 2$）。

对于 $P(\Theta_1, \dots, \Theta_K)$ 项，我们选择融合 Lasso 或组 Lasso 选项之一。它们的惩罚项分别为

$$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{k < k'} \sum_{i,j} |\theta_{i,j}^{(k)} - \theta_{i,j}^{(k')}| \quad (5.22)$$

$$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{i \neq j} \sqrt{\sum_k \theta_{i,j}^{(k)2}}, \quad (5.23)$$

其中 $\sum$ 的索引范围为 $k = 1, \dots, K$，$i, j = 1, \dots, p$。方程 (5.22) 和 (5.23) 共享第一项，该项使绝对值较小的项为零，类似于我们见过的 Lasso 过程。

在 JGL 中，为了获得 (5.21) 的解，我们应用 ADMM：我们定义扩展拉格朗日函数为

$$L_{\rho}(\Theta, Z, U) := -\sum_{k=1}^{K} N_k \{\log \det \Theta_k - \text{trace}(S\Theta_k)\} + P(Z_1, \dots, Z_K)$$
$$+ \rho \sum_{k=1}^{K} \langle U_k, \Theta_k - Z_k \rangle + \frac{\rho}{2} \sum_{k=1}^{K} \|\Theta_k - Z_k\|_F^2 \quad (5.24)$$

并重复以下三个步骤：

- (a) $\Theta^{(t)} \leftarrow \text{argmin}_{\Theta} L_{\rho}(\Theta, Z^{(t-1)}, U^{(t-1)})$
- (b) $Z^{(t)} \leftarrow \text{argmin}_{Z} L_{\rho}(\Theta^{(t)}, Z, U^{(t-1)})$
- (c) $U^{(t)} \leftarrow U^{(t-1)} + \rho(\Theta^{(t)} - Z^{(t)})$

更准确地说，设定 $\rho > 0$，并令 $\Theta_k$ 和 $Z_k$，$U_k$ 分别为 $k = 1, \dots, K$ 的单位矩阵和零矩阵，我们重复上述三个步骤。对于第一步，如果对 (5.24) 关于 $\Theta_k$ 求导，那么根据与图 Lasso 类似的讨论，我们有

$$-N_k(\Theta_k^{-1} - S_k) + \rho(\Theta_k - Z_k + U_k) = 0.$$

如果我们对两边（对称矩阵）进行分解

## 5.4 联合图套索

$$\Theta_k^{-1} - \frac{\rho}{N_k}\Theta_k = S_k - \rho\frac{Z_k}{N_k} + \rho\frac{U_k}{N_k}$$

将其表示为 $VDV^T$（$D$：对角矩阵），由于 $\Theta_k$ 和 $VDV^T$ 共享相同的特征向量，我们可以写成 $\Theta_k = V\tilde{D}V^T$，$\Theta_k^{-1} = V\tilde{D}^{-1}V^T$。因此，对于对角元素，我们有

$$\frac{1}{\tilde{D}_{j,j}} - \frac{\rho}{N_k}\tilde{D}_{j,j} = D_{j,j}$$

即，

$$\tilde{D}_{j,j} = \frac{N_k}{2\rho}\left(-D_{j,j} + \sqrt{D_{j,j}^2 + 4\rho/N_k}\right)$$

因此，最优的 $\Theta_k$ 可以使用这个 $\tilde{D}$ 表示为 $V\tilde{D}V^T$。

第二步在不同类别 $k$ 之间执行融合套索。对于 $K = 2$，genlasso 和其他融合套索程序不适用；因此，我们设置了函数 b.fused。如果 $y_1$ 和 $y_2$ 之间的差值最多为 $2\lambda$，则 $\theta_1 = \theta_2 = (y_1 + y_2)/2$。否则，我们从 $y_1$、$y_2$ 中较大的值减去 $\lambda$，并给较小的值加上 $\lambda$。从 $\lambda_2$ 得到 $\lambda_1$ 的过程源于第 4.2 节讨论的稀疏融合套索。

我们如下构建用于融合套索的 JGL：

```python
from scipy import sparse
```

```python
# 使用第4章中的 fused_dual 和 fused_prime
def fused_2(y, D, lam_0):
    beta, lam = fused_prime(y, D)
    m, p = D.shape
    i = 0
    for k in range(1, m):
        if lam[k-1] < lam_0 <= lam[k]:
            i = k
    if lam_0 > lam[m-1]:
        beta_0 = beta[m-1, ]
    elif i == 0:
        beta_0 = beta[0, ]
    else:
        beta_0 = (beta[i-1, ]
                  + (lam_0 - lam[i-1]) / (lam[i] - lam[i-1]) * (beta[i, ] - beta[i-1, ]))
    return beta_0
```

```python
# genlasso 仅在大小至少为三时才有效
def b_fused(y, lambd):
    if y[0] > y[1] + 2 * lambd:
        a = y[0] - lambd; b = y[1] + lambd
    elif y[0] < y[1] - 2 * lambd:
        a = y[0] + lambd; b = y[1] - lambd
    else:
        a = (y[0] + y[1]) / 2; b = a
    return [a, b]
```

```python
# 与所有配对进行比较的融合套索
def graph_fused(y=[], lambd1=None, lambd2=None):
    K = len(y)
    if K == 1: theta = y
    elif K == 2: theta = b_fused(y, lambd2)
    else:
        y = np.array(y)
        L = K * (K - 1) / 2; D = np.zeros((int(L), K))
        k = 0
        for i in range(K - 1):
            for j in range(i + 1, K):
                D[k, i] = 1; D[k, j] = -1; k = k + 1
        theta = fused_2(y, D, lambd2)
    theta = soft_th(lambd1, theta)
    return theta
```

```python
# 联合图套索
def jgl(X, lambd1, lambd2):
    K = len(X); p = np.array(X[1]).shape[1]; n = np.zeros(K); S = list()
    for k in range(K):
        n[k] = X[k].shape[0]; S.append(np.dot(X[k].T, X[k]) / n[k])
    rho = 1; lambd1 = lambd1 / rho; lambd2 = lambd2 / rho
    Theta = [0] * K
    for k in range(K): Theta[k] = np.diag([1] * p)
    Theta_old = [0] * K
    for k in range(K): Theta_old[k] = np.diag(np.random.normal(size=p))
    U = [0] * K
    for k in range(K): U[k] = np.zeros((p, p))
    Z = [0] * K
    for k in range(K): Z[k] = np.zeros((p, p))
    epsilon = 0; epsilon_old = 1; h = 0
    while np.abs(epsilon - epsilon_old) > 0.0001 * epsilon_old:
        h = h + 1
        Theta_old = c.deepcopy(Theta); epsilon_old = epsilon
        # 更新 (a)
        for k in range(K):
            mat = S[k] - rho * Z[k] / n[k] + rho * U[k] / n[k]
            u, s, v = np.linalg.svd(mat)
            DD = n[k] / (2 * rho) * (-s + np.sqrt(np.square(s) + 4 * rho / n[k]))
            Theta[k] = np.dot(np.dot(v.T, np.diag(DD)), v)
        # 更新 (b)
        for i in range(p):
            for j in range(p):
                A = list()
                for k in range(K): A.append(Theta[k][i, j] + U[k][i, j])
                if i == j: B = graph_fused(A, 0, lambd2)
                else: B = graph_fused(A, lambd1, lambd2)
                for k in range(K): Z[k][i, j] = B[k]
        # 更新 (c)
        for k in range(K):
            U[k] = U[k] + Theta[k] - Z[k]
        # 检查收敛性
        epsilon = 0
        for k in range(K):
            epsilon_new = np.max(np.abs(Theta[k] - Theta_old[k]))
            if epsilon_new > epsilon: epsilon = epsilon_new
    print("epsilon:", epsilon)
    print("M:", np.abs(epsilon - epsilon_old))
    print("epsilon_old*0.0001:", epsilon_old * 0.0001)
    print("The number of while loop:", h)
    return Z
```

## 5.4 联合图套索

对于用于组套索的 JGL，我们可以替换更新 (ii)。令 $A_k[i, j] := \Theta_k[i, j] + U_k[i, j]$。那么，对于 $i = j$ 不需要更新，而对于 $i \neq j$，

$$Z_k[i, j] = S_{\lambda_1/\rho}(A_k[i, j]) \left( 1 - \frac{\lambda_2}{\rho \sqrt{\sum_{k=1}^K S_{\lambda_1/\rho}(A_k[i, j])^2}} \right)_+$$

我们构建以下代码。

```python
# 用以下内容替换更新 (b)（此代码不能单独运行）
for i in range(p):
    for j in range(p):
        A = list()
        for k in range(K): A.append(Theta[k][i, j] + U[k][i, j])
        if i == j:
            B = A
        else:
            B = soft_th(lambda1 / rho, A) * np.max(
                1 - lambda2 / rho / np.sqrt(
                    np.linalg.norm(soft_th(lambda1 / rho, A), 2) ** 2), 0)
        for k in range(K):
            Z[k][i, j] = B[k]
```

**示例 52** 对于 $K = 2$，我们向数据 $X \in \mathbb{R}^{N \times p}$ 添加噪声，生成相似的数据 $X' \in \mathbb{R}^{N \times p}$。对于数据 $X, X'$ 和参数 $(\lambda_1, \lambda) = (10, 0.05)$、$(10, 0.10)$、$(3, 0.03)$，我们使用以下代码执行融合套索 JGL。

```python
p = 10; K = 2; N = 100; n = np.zeros(K); X = list()
for k in range(K):
    n[k] = N / K
    X.append(np.random.normal(size=(int(n[k]), p)))
for k in range(1, K-1):
    X[k] = X[k - 1] + np.random.normal(size=(int(n[k]), p)) * 0.1
Theta = jgl(X, 3, 0.01)
print(Theta[0])
adj(Theta[0])
adj(Theta[1])
```

```python
p = 10; K = 3; N = 100; n = np.zeros(K); X = list()
for k in range(K):
    n[k] = N / K
    X.append(np.random.normal(size=(int(n[k]), p)))
for k in range(1, K-1):
    X[k] = X[k - 1] + np.random.normal(size=(int(n[k]), p)) * 0.1
Theta2 = jgl(X, 3, 0.01)
adj(Theta2[0])
adj(Theta2[1])
```

```python
adj(Theta2[2])
```

(a) $\lambda_1 = 10, \lambda_2 = 0.05$

![](img/b3e5497dae0cef2e187245150cf9b652_186_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_186_1.png)

(b) $\lambda_1 = 10, \lambda_2 = 0.10$

![](img/b3e5497dae0cef2e187245150cf9b652_186_2.png)

![](img/b3e5497dae0cef2e187245150cf9b652_186_3.png)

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
| 3 |   |   | 0 | 0 | 1 | 1 | 0 | 1 | 1 |    |
| 4 |   |   |   | 1 | 1 | 1 | 0 | 0 | 0 |    |
| 5 |   |   |   |   | 1 | 0 | 1 | 0 | 1 |    |
| 6 |   |   |   |   |   | 0 | 0 | 1 | 1 |    |
| 7 |   |   |   |   |   |   | 0 | 1 | 1 |    |
| 8 |   |   |   |   |   |   |   | 1 | 1 |    |
| 9 |   |   |   |   |   |   |   |   | 1 |    |

图 5.7 示例 52（融合套索，$K = 2$）在 $(\lambda_1, \lambda) = (10, 0.05), (10, 0.10), (3, 0.03)$ 下的执行结果。我们观察到，$\lambda_1$ 的值越大，图越稀疏；$\lambda_2$ 的值越大，图越相似。

![](img/b3e5497dae0cef2e187245150cf9b652_186_4.png)

![](img/b3e5497dae0cef2e187245150cf9b652_186_5.png)

图 5.8 示例 52（组套索，$K = 2$）在 $(\lambda_1, \lambda) = (10, 0.01)$ 下的执行结果

我们观察到，$\lambda_1$ 的值越大，图越稀疏。另一方面，$\lambda_2$ 的值越大，图越相似（图 5.7）。我们执行了组套索 JGL（图 5.8）。从示例中可以看出，与融合套索 JGL 相比，几乎没有观察到差异。

## 附录 命题证明

**命题 15** (Lauritzen [18])

$\Theta_{AB} = \Theta_{BA}^T = 0 \implies \det \Sigma_{A \cup C} \det \Sigma_{B \cup C} = \det \Sigma_{A \cup B \cup C} \det \Sigma_C$

*证明：* 应用*证明* $a = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} \end{bmatrix}$, $b = \begin{bmatrix} 0 \\ \Theta_{CB} \end{bmatrix}$, $c = \begin{bmatrix} 0 & \Theta_{BC} \end{bmatrix}$, $d = \Theta_{BB}$,

$e = a - bd^{-1}c = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} \end{bmatrix} - \begin{bmatrix} 0 \\ \Theta_{CB} \end{bmatrix} \Theta_{BB}^{-1} \begin{bmatrix} 0 & \Theta_{BC} \end{bmatrix}$
$= \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}$,

代入

$\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \begin{bmatrix} e^{-1} & -e^{-1}bd^{-1} \\ -ed^{-1}c & d^{-1} + d^{-1}ce^{-1}bd^{-1} \end{bmatrix}$, (5.25)

我们得到

$\begin{bmatrix} \Sigma_{A \cup C} & * \\ * & * \end{bmatrix} = \Theta^{-1} = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} & 0 \\ \Theta_{CA} & \Theta_{CC} & \Theta_{CB} \\ 0 & \Theta_{BC} & \Theta_{BB} \end{bmatrix}^{-1}$
$= \begin{bmatrix} \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}^{-1} & * \\ * & * \end{bmatrix}$,

这意味着

$(\Sigma_{A \cup C})^{-1} = \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}$, (5.26)

其中 (5.25) 源于

$\begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} e^{-1} & -e^{-1}bd^{-1} \\ -d^{-1}ce^{-1} & d^{-1}(I + ce^{-1}bd^{-1}) \end{bmatrix}$
$= \begin{bmatrix} ae^{-1} - bd^{-1}ce^{-1} & -ae^{-1}bd^{-1} + bd^{-1}(I + ce^{-1}bd^{-1}) \\ ce^{-1} - ce^{-1} & -ce^{-1}bd^{-1} + I + ce^{-1}bd^{-1} \end{bmatrix} = \begin{bmatrix} I & 0 \\ 0 & I \end{bmatrix}$.

类似地，我们有

$(\Sigma_C)^{-1} = \Theta_{CC} - [\Theta_{CA} \quad \Theta_{CB}] \begin{bmatrix} \Theta_{AA} & 0 \\ 0 & \Theta_{BB} \end{bmatrix}^{-1} \begin{bmatrix} \Theta_{AC} \\ \Theta_{BC} \end{bmatrix}$
$= \Theta_{CC} - \Theta_{CA}(\Theta_{AA})^{-1}\Theta_{AC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC}$.

因此，我们有

$\det \begin{bmatrix} I & (\Theta_{AA})^{-1}\Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix} = \det(\Sigma_C)^{-1}$. (5.27)

此外，根据恒等式

$\begin{bmatrix} \Theta_{AA}^{-1} & 0 \\ 0 & I \end{bmatrix} \begin{bmatrix} \Theta_{AA} & \Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix} = \begin{bmatrix} I & (\Theta_{AA})^{-1}\Theta_{AC} \\ \Theta_{CA} & \Theta_{CC} - \Theta_{CB}(\Theta_{BB})^{-1}\Theta_{BC} \end{bmatrix}$

以及 (5.26) 和 (5.27)，我们有

$\det \Sigma_{A \cup C} = \frac{\det(\Sigma_C)}{\det \Theta_{AA}}$. (5.28)

另一方面，根据

$\det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = \det \begin{bmatrix} a & b \\ c & d \end{bmatrix} \det \begin{bmatrix} I & O \\ -d^{-1}c & I \end{bmatrix} = \det(a - bd^{-1}c) \det d$ ,

我们有

$\det \Theta = \det \begin{bmatrix} \Theta_{AA} & \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \\ \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} & \Theta_{B \cup C} \end{bmatrix} = \det \begin{bmatrix} \Theta_{B \cup C} & \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \\ \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} & \Theta_{AA} \end{bmatrix}$
$= \det \left\{ \Theta_{B \cup C} - \begin{bmatrix} 0 \\ \Theta_{CA} \end{bmatrix} \Theta_{AA} \begin{bmatrix} 0 & \Theta_{CA} \end{bmatrix} \right\} \cdot \det \Theta_{AA} = \frac{\det \Theta_{AA}}{\det \Sigma_{B \cup C}}$. (5.29)

将 (5.28) 和 (5.29) 的两边相乘，我们得到

$\det \Theta = \frac{\det \Sigma_C}{\det \Sigma_{A \cup C} \det \Sigma_{B \cup C}}$ .

由 $\det \Theta = (\det \Sigma)^{-1}$，这证明了该命题。 $\square$

**命题 16** [Pearl and Paz, 1985] 假设我们构造一个无向图 $(V, E)$，使得对于 $i, j \in V$ 和 $S \subseteq V$，有 $\{i, j\} \in E \Longleftrightarrow X_i \perp_P X_j \mid X_S$。那么，对于 $V$ 的所有不相交子集 $A, B, C$，$X_A \perp_P X_B \mid X_C \Longleftrightarrow A \perp_E B \mid C$ 当且仅当概率 $P$ 满足以下条件：

$X_A \perp_P X_B \mid X_C \Longleftrightarrow X_B \perp_P X_A \mid X_C$ (5.4)

$X_A \perp_P (X_B \cup X_D) \mid X_C \Longrightarrow X_A \perp_P X_B \mid X_C, X_A \perp_P X_D \mid X_C$ (5.5)

$X_A \perp_P (X_C \cup X_D) \mid X_B, X_A \perp_E X_D \mid (X_B \cup X_C) \Longrightarrow X_A \perp_E (X_B \cup X_D) \mid X_C$ (5.6)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D)$ (5.7)

$X_A \perp_P X_B \mid X_C \Longrightarrow X_A \perp_P X_k \mid X_C$ 或 $X_k \perp_E X_B \mid X_C$ (5.8)

对于 $k \notin A \cup B \cup C$，其中每个方程中的 $A, B, C, D$ 是 $V$ 的不相交子集。

*证明：* 注意前四个条件意味着

$X_A \perp_P X_B \mid X_C \Longleftrightarrow X_i \perp_P X_j \mid X_C$ $i \in A, j \in B$ (5.30)

因为 (5.5) 的逆命题随后成立：

$X_A \perp_P X_B \mid X_C$, $X_A \perp_P X_D \mid X_C \Longrightarrow X_A \perp_P X_B \mid (X_C \cup X_D)$,
$X_A \perp_P X_D \mid (X_C \cup X_B)$
$\Longrightarrow X_A \perp_P (X_B \cup X_D) \mid X_C$,
其中使用了 (5.6) 和 (5.7)。因此，只需证明

$X_i \perp_P X_j \mid X_S \Longleftrightarrow i \perp_E j \mid S$

对于 $i, j \in U$ 和 $S \subseteq U$。根据无向图的构造，$\Longleftarrow$ 是显然的。

对于 $\Longrightarrow$，如果 $|S| = p - 2$，该定理成立，因为 $(V, E)$ 就是这样构造的。假设该定理对于 $|S| = r \le p - 2$ 成立，并且 $S'$ 的大小为 $|S'| = r - 1$，令 $k \notin S' \cup \{i, j\}$。

1.  由 (5.7)，我们有 $i \perp_P j \mid (S' \cup k)$。
2.  由 (5.8)，我们有 $i \perp_P k \mid S'$ 或 $j \perp_P k \mid S'$，这意味着由 (5.7) 我们有 $i \perp_P k \mid (S' \cup j)$。
3.  由于 $S' \cup j$ 和 $S' \cup k$ 的大小为 $r$，根据归纳假设，由第一和第二点，我们有 $i \perp_E j \mid (S' \cup k)$ 和 $i \perp_E k \mid (S' \cup j)$。
4.  由 (5.6)，根据第三点，我们有 $i \perp_E j \mid S'$，

这证明了 $\Longrightarrow$。

## 练习 62–75

62. 在 (a) 到 (f) 的哪个图中，红色顶点分隔了蓝色和绿色顶点？

![](img/b3e5497dae0cef2e187245150cf9b652_190_0.png)

63. 设 $X, Y$ 是取值为零和一且相互独立的二元变量，设 $Z$ 是它们之和除以二的余数。证明 $X, Y$ 在给定 $Z$ 的条件下不是条件独立的。注意 $X = 1$ 和 $Y = 1$ 的概率 $p$ 和 $q$ 不一定为 0 和 1，并且我们不假设 $p = q$。

64. 对于精度矩阵 $\Theta = (\theta_{i,j})_{i,j=1,2,3}$，其中 $\theta_{12} = \theta_{21} = 0$，证明

$$\det \Sigma_{\{1,2,3\}} \det \Sigma_{\{3\}} = \det \Sigma_{\{1,3\}} \det \Sigma_{\{2,3\}}$$

其中 $\Sigma_S$ 表示 $\Sigma$ 的由索引 $S \subseteq \{1, 2, 3\}$ 的行和列组成的子矩阵。

65. 假设我们将均值为零、精度矩阵为 $\Theta$ 的 $p$ 个高斯变量的概率密度函数表示为

$$f(x) = \sqrt{\frac{\det \Theta}{(2\pi)^p}} \exp \left\{ -\frac{1}{2} x^T \Theta x \right\} \quad (x \in \mathbb{R}^p)$$

并设 $A, B, C$ 是 $\{1, \dots, p\}$ 的不相交子集。证明如果对于任意 $x \in \mathbb{R}^p$，

$$f_{A \cup C}(x_{A \cup C}) f_{B \cup C}(x_{B \cup C}) = f_{A \cup B \cup C}(x_{A \cup B \cup C}) f_C(x_C) \quad (\text{cf. (5.2)})$$

那么对于 $i \in A$, $j \in B$ 和 $i \in B$, $j \in A$，有 $\theta_{i,j} = 0$。

66. 假设 $X \in \mathbb{R}^{N \times p}$ 是 $N$ 个样本，每个样本都根据 $p$ 个变量的高斯分布 $N(0, \Sigma)$ ($\Sigma \in \mathbb{R}^{p \times p}$) 生成，并设 $S := \frac{1}{N} X^T X$, $\Theta := \Sigma^{-1}$。证明以下陈述。

(a) 假设 $\lambda = 0$ 且 $N < p$。那么，$S$ 不存在逆矩阵，并且 $\Theta$ 不存在最大似然估计。
*提示* $S$ 的秩至多为 $N$，且 $S \in \mathbb{R}^{p \times p}$。
(b) $S\Theta$ 的迹，其中 $\Theta = (\theta_{s,t})$，可以写成$$\frac{1}{N} \sum_{i=1}^{N} \left( \sum_{s=1}^{p} \sum_{t=1}^{p} x_{i,s} \theta_{s,t} x_{i,t} \right)$$

*提示* 如果矩阵 $A$ 和 $B$ 的乘积 $AB$ 和 $BA$ 有定义，则它们具有相等的迹，并且当 $A = X^T$ 且 $B = X\Theta$ 时，

$$\text{trace}(S\Theta) = \frac{1}{N} \text{trace}(X^T X \Theta) = \frac{1}{N} \text{trace}(X \Theta X^T)$$

(c) 如果我们将 $p$ 个高斯变量的概率密度函数表示为 $f_{\Theta}(x_1, \dots, x_p)$，那么对数似然 $\frac{1}{N} \sum_{i=1}^{N} \log f_{\Theta}(x_{i,1}, \dots, x_{i,p})$ 可以写成

$$\frac{1}{2} \{ \log \det \Theta - p \log(2\pi) - \text{trace}(S\Theta) \} \quad (\text{参见 } (5.4)).$$

(d) 对于 $\lambda \ge 0$，关于 $\Theta$ 最大化 $\frac{1}{N} \sum_{i=1}^{N} \log f_{\Theta}(x_i) - \frac{1}{2} \lambda \sum_{s \neq t} |\theta_{s,t}|$ 等价于最大化

$$\log \det \Theta - \text{trace}(S\Theta) - \lambda \sum_{s \neq t} |\theta_{s,t}| \quad (\text{参见 } (5.5)). \tag{5.31}$$

67. 设 $A_{i,j}$ 和 $|B|$ 分别表示从矩阵 $A \in \mathbb{R}^{p \times p}$ 中移除第 $i$ 行和第 $j$ 列得到的子矩阵，以及矩阵 $B \in \mathbb{R}^{m \times m}$ ($m \le p$) 的行列式。那么，我们有

$$\sum_{j=1}^{p} (-1)^{k+j} a_{i,j} |A_{k,j}| = \begin{cases} |A|, & i = k \\ 0, & i \neq k \end{cases} \quad (\text{参见 } (5.6)).$$

(a) 当 $|A| \neq 0$ 时，设 $B$ 是一个矩阵，其 $(j, k)$ 元素为 $b_{j,k} = (-1)^{k+j} |A_{k,j}| / |A|$。证明 $AB$ 是单位矩阵。此后，我们将此矩阵 $B$ 记为 $A^{-1}$。

(b) 证明如果我们将 $|A|$ 对 $a_{i,j}$ 求导，结果为 $(-1)^{i+j} |A_{i,j}|$。

(c) 证明如果我们将 $\log |A|$ 对 $a_{i,j}$ 求导，结果为 $(-1)^{i+j} |A_{i,j}| / |A|$，即 $A^{-1}$ 的 $(j, i)$ 元素。

(d) 证明如果我们将 $S\Theta$ 的迹对 $\Theta$ 的 $(s, t)$ 元素 $\theta_{s,t}$ 求导，结果为 $S$ 的 $(t, s)$ 元素。

*提示* 将 $\text{trace}(S\Theta) = \sum_{i=1}^{p} \sum_{j=1}^{p} s_{i,j} \theta_{j,i}$ 对 $\theta_{s,t}$ 求导。

(e) 证明使 (5.31) 最大化的 $\Theta$ 是 (5.12) 的解，其中 $\Psi = (\psi_{s,t})$ 在 $s = t$ 时 $\psi_{s,t} = 0$，否则

$$\psi_{s,t} = \begin{cases} 1, & \theta_{s,t} > 0 \\ [-1, 1], & \theta_{s,t} = 0 \\ -1, & \theta_{s,t} < 0 \end{cases}$$

*提示* 如果我们将 $\log \det \Theta$ 对 $\theta_{s,t}$ 求导，根据 (d)，结果为 $\Theta^{-1}$ 的 $(t, s)$ 元素。然而，由于 $\Theta$ 是对称的，$\Theta^{-1}$：$\Theta^T = \Theta \implies (\Theta^{-1})^T = (\Theta^T)^{-1} = \Theta^{-1}$ 也是对称的。

68. 假设我们有

$$\Psi = \begin{bmatrix} \Psi_{1,1} & \psi_{1,2} \\ \psi_{2,1} & \psi_{2,2} \end{bmatrix}, \quad S = \begin{bmatrix} S_{1,1} & s_{1,2} \\ s_{2,1} & s_{2,2} \end{bmatrix}, \quad \Theta = \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix}$$
$$\begin{bmatrix} W_{1,1} & w_{1,2} \\ w_{2,1} & w_{2,2} \end{bmatrix} \begin{bmatrix} \Theta_{1,1} & \theta_{1,2} \\ \theta_{2,1} & \theta_{2,2} \end{bmatrix} = \begin{bmatrix} I_{p-1} & 0 \\ 0 & 1 \end{bmatrix} \quad (\text{参见 (5.8)}) \qquad (5.32)$$

其中 $\Psi, \Theta, S \in \mathbb{R}^{p \times p}$，且 $W$ 满足 $W\Theta = I$，左上部分为 $(p - 1) \times (p - 1)$，并假设 $\theta_{2,2} > 0$。

(a) 从 (5.32) 推导

$$w_{1,2} - s_{1,2} - \lambda \psi_{1,2} = 0 \quad (\text{参见 (5.9)}) \qquad (5.33)$$

和

$$W_{1,1} \theta_{1,2} + w_{1,2} \theta_{2,2} = 0 \quad (\text{参见 (5.10)}) \qquad (5.34)$$

*提示* $\Theta^{-1}$ 的右上部分是 $w_{1,2}$。

(b) 设 $\beta = \begin{bmatrix} \beta_1 \\ \vdots \\ \beta_{p-1} \end{bmatrix} := -\frac{\theta_{1,2}}{\theta_{2,2}}$。证明从 (5.33) 和 (5.34) 可以得到两个方程：

$$W_{1,1} \beta - s_{1,2} + \lambda \phi_{1,2} = 0 \quad (\text{参见 (5.11)}) \qquad (5.35)$$
$$w_{1,2} = W_{1,1} \beta \quad (\text{参见 (5.12)}) \qquad (5.36)$$

其中 $\phi_{1,2} \in \mathbb{R}^{p-1}$ 的第 $j$ 个元素为 $\begin{cases} 1, & \beta_j > 0 \\ [-1, 1], & \beta_j = 0 \\ -1, & \beta_j < 0 \end{cases}$。

*提示* $\psi_{2,2} \in \mathbb{R}^{p-1}$ 的每个元素的符号由 $\theta_{1,2}$ 的符号决定。由于 $\theta_{2,2} > 0$，$\beta$ 和 $\theta_{1,2}$ 的符号相反；因此，$\psi_{1,2} = -\phi_{1,2}$。

69. 我们通过以下方式获得 (5.12) 的解：求解关于 $\beta$ 的 (5.35)，将其代入 (5.36)，得到 $w_{1,2}$，由于对称性，它与 $w_{2,1}$ 相同。

我们重复此过程，改变 $W_{1,1}$ 和 $w_{1,2}$ 的位置。对于 $j = 1, \dots, p$，$W_{1,1}$ 被视为除第 $j$ 行和第 $j$ 列外的 $W$，而 $w_{1,2}$ 被视为第 $j$ 列中除第 $j$ 个元素外的 $W$。

在最后阶段，对于 $j = 1, \dots, p$，如果我们执行以下一个循环，就得到了 $\Theta$ 的估计：

$$\theta_{2,2} = [w_{2,2} - w_{1,2}\beta]^{-1} \quad (\text{参见 } (5.14)) \qquad (5.37)$$
$$\theta_{1,2} = -\beta\theta_{2,2} \quad (\text{参见 } (5.15)) \qquad (5.38)$$

(a) 设 $A := W_{1,1} \in \mathbb{R}^{(p-1)\times(p-1)}$，$b = s_{1,2} \in \mathbb{R}^{p-1}$，且 $c_j := b_j - \sum_{k \neq j} a_{j,k}\beta_k$。证明满足 (5.35) 的每个 $\beta_j$ 可以通过以下方式计算：

$$\beta_j = \begin{cases} \frac{c_j - \lambda}{a_{j,j}}, & c_j > \lambda \\ 0, & -\lambda < c_j < \lambda \quad (\text{参见 } (5.13)) \qquad (5.39) \\ \frac{c_j + \lambda}{a_{j,j}}, & c_j < -\lambda \end{cases}$$

(b) 从 (5.32) 推导 (5.37)。

70. 我们按如下方式构建图形 Lasso。填写空白处。

```python
# soft_th 和 inner_prod 在其他地方定义
def graph_lasso(s, lambd=0):
    s = np.array(s)
    W = s; p = s.shape[1]; beta = np.zeros((p-1, p)); w = s.shape[0]
    beta_out = beta; eps_out = 1
    while eps_out > 0.01:
        for j in range(p):
            a = np.delete(np.delete(W, j, 0), j, 1); b = np.delete(s, j, 0)[:, j]
            beta_in = beta[:, j]; eps_in = 1
            while eps_in > 0.01:
                for h in range(p - 1):
                    cc = ## 空白(1) ##
                    beta[h, j] = ## 空白(2) ##
                eps_in = np.max(beta[:, j]-beta_in); beta_in = beta[:, j]
            m = list(np.arange(j)); n = list(np.arange(j+1, w)); z = m + n
            W[z, j] = np.dot(a, beta[:, j])
        eps_out = np.max(beta - beta_out); beta_out = beta
    theta = np.zeros((p, p))
    for j in range(p - 1):
        m1 = list(np.arange(j)); n1 = list(np.arange(j+1, p)); z1 = m1 + n1
        theta[j, j] = 1 / (W[j, j] - np.dot(np.delete(W, j, 1)[j, :], beta[:, j]))
        theta[z1, j] = -beta[:, j] * theta[j, j]
    return theta
```

函数 `graph_lasso` 的定义中，哪些行对应于方程 (5.36)–(5.39)？

然后，我们可以通过连接每个满足 $\theta_{s,t} \neq 0$ 的 $s, t$ 作为边来构建一个无向图 $G$。基于一个先验已知的矩阵 $\Theta = (\theta_{s,t})$，生成 $p = 5$ 和 $N = 20$ 的数据。

```python
Theta = np.array([ 2, 0.6, 0, 0, 0.5, 0.6, 2, -0.4, 0.3, 0,
2    0, -0.4, 2, -0.2, 0, 0, 0.3, -0.2, 2,
3    -0.2, 0.5, 0, 0, -0.2, 2]).reshape(-1, 5)
Sigma = np.linalg.inv(Theta)
meanvex = np.repeat(0, 5)
dat = np.random.multivariate_normal(meanvex, Sigma, 20)
```

此外，执行以下代码，并检查精度矩阵 $\Theta$ 是否被正确估计。

```python
# 通过 meanvecESigmaEno.rowEand d 生成样本矩阵
s = np.dot(dat.T, dat) / dat.shape[0]
```

```python
print(Theta)
print(graph_lasso(s))
print(graph_lasso(s, lambd=0.01))
```

71. 下面定义的函数 `adj` 在给定一个大小为 $p$ 的对称矩阵时，当且仅当元素非零时，将每个 $(i, j)$ 连接为一条边，以构建一个无向图。对 `breastcancer.csv` 数据执行此操作。

```python
import pandas as pd
```

```python
def adj(mat):
    p = mat.shape[1]; ad = np.zeros((p, p))
    for i in range(p - 1):
        for j in range((i + 1), p):
            if ## 空白 ##
                ad[i, j] = 0
            else:
                ad[i, j] = 1
    g = igraph.Graph.Adjacency(ad.tolist(), mode=igraph.ADJ_MAX)
    g.vs["label"] = list(range(g.vcount()))
    return igraph.plot(g, bbox=(300, 300))
```

```python
df = pd.read_csv("breastcancer.csv")
df.drop(df.columns[len(df.columns)-1], axis=1, inplace=True)
df = df.values
```

```python
w = np.zeros((250, 1000))
for i in range(1000):
    w[:, i] = df[:, i]
x = w; s = np.dot(x.T, x) / 250
fit = graphical_lasso(s, 0.75)
print(np.sum(list(map(lambda x: x == 0, fit[1]))))
y = pd.DataFrame(columns=["y"]); z = pd.DataFrame(columns=["z"])
for i in range(999):
    for j in range((i + 1), 1000):
        if fit[1][i, j] != 0:
            y = y.append(pd.DataFrame({"y": [i]}))
            z = z.append(pd.DataFrame({"z": [j]}))
y.index = np.arange(1, len(y) + 1)
```

## 第六章
矩阵分解

迄今为止，我们所说的 Lasso 是指在回归、分类和图模型中，如果某些变量的估计系数的绝对值显著较小，则将其设为零。在本章中，我们考虑处理矩阵。假设给定数据以矩阵形式呈现，例如在图像处理中。我们希望通过奇异值分解，用一个低秩矩阵来近似图像。然而，从矩阵中获取秩所需的函数并非凸函数。在本章中，我们引入了关于奇异值的矩阵范数，如核范数和谱范数，并将问题表述为凸优化问题，就像我们为其他 Lasso 类所做的那样。

我们列出几个矩阵运算的公式，其中我们将大小为 $n \times n$ 的单位矩阵记为 $I_n$。

-   i. 我们用 $\|Z\|_F$ 表示矩阵 $Z$ 的 Frobenius 范数，即 $Z \in \mathbb{R}^{m \times n}$ 中元素平方和的平方根。通常，我们有

$$\|Z\|_F^2 = \text{trace}(Z^T Z) .$$

事实上，由于 $Z^T Z$ 的第 $(i, j)$ 个元素 $w_{i,j}$ 是 $\sum_{k=1}^n z_{k,i} z_{k,j}$，我们有

$$\text{trace}(Z^T Z) = \sum_{i=1}^n w_{i,i} = \sum_{i=1}^n \sum_{k=1}^m z_{k,i}^2 = \|Z\|_F^2 .$$

-   ii. 对于 $l, m, n \geq 1$ 以及矩阵 $A = (a_{i,j}) \in \mathbb{R}^{l \times m}$，$B = (b_{i,j}) \in \mathbb{R}^{m \times n}$，$C = (c_{i,j}) \in \mathbb{R}^{n \times l}$，$ABC$ 和 $BCA$ 的第 $(i, j)$ 个元素分别为 $u_{i,j} := \sum_{k=1}^m \sum_{h=1}^n a_{i,k} b_{k,h} c_{h,j}$ 和 $v_{i,j} := \sum_{k=1}^n \sum_{h=1}^l b_{i,k} c_{k,h} a_{h,j}$。如果我们取它们的迹，我们有

72. 以下代码通过准似然方法生成一个无向图。我们检查使用 AND 规则和 OR 规则之间的差异，其中原始数据包含 $p = 1,000$ 个变量，但为了节省时间，执行时仅使用前 $p = 50$ 个基因。通过修改 AND 规则的代码来执行 OR 规则的情况。

```python
df = pd.read_csv("breastcancer.csv")
df.drop(df.columns[len(df.columns) - 1], axis=1, inplace=True)
df = df.values
```

```python
n = 250; p = 50
w = np.zeros((n, p))
for i in range(p):
    w[:, i] = df[:, i]
x = w[:, range(p)]; lambd = 0.1
model = list()
for j in range(p):
    m2 = list(np.arange(j)); n2 = list(np.arange(j+1, p)); z2 = m2 + n2
    model.append(ElasticNet(alpha=lambd, l1_ratio=1).fit(X=x[:, z2], y=x[:, j]))
ad = np.zeros((p, p))
for i in range(p):
    for j in range(p - 1):
        k = j
        if j >= i:
            k = j + 1
        if model[i].coef_[j] != 0:
            ad[i, k] = 1
        else:
            ad[i, k] = 0
```

```python
# for AND
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] != ad[i, j]:
            ad[i, j] = 0; ad[j, i] = 0
u = list(); v = list()
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] == 1:
           u.append(i)
           v.append(j)
print(u, v)
print(ad)
adj(ad)
```

我们对 breastcancer.csv 的符号 $\pm$ 执行准似然方法。

```python
w = np.zeros((250, 1000))
for i in range(1000):
    w[:, i] = df[:, i]
w = (np.sign(w) + 1) / 2
```

```python
p = 50; x = w[:, range(p)]; lambd = 0.15
x[x == 0] = -1
model = list()
for j in range(p):
    m3 = list(np.arange(j)); n3 = list(np.arange(j+1, p)); z3 = m3 + n3
    model.append(LogisticRegression(
        C=(1 / (250*lambd)), penalty="l1", solver="liblinear",
        fit_intercept=True).fit(X=x[:, z3], y=x[:, j]))
print(model[1].coef_)
ad = np.zeros((p, p))
for i in range(p):
    for j in range(p - i):
        k = j
        if j >= i:
            k = j + 1
        if model[i].coef_[:, j] != 0:
            ad[i, k] = 1
        else:
            ad[i, k] = 0
for i in range(p - 1):
    for j in range(i + 1, p):
        if ad[i, j] != ad[i, j]:
            ad[i, j] = 0; ad[j, i] = 0
print(ad)
print(np.sum(ad)); adj(ad)
```

我们如何处理同时包含连续值和离散值的数据？

73. 联合图 Lasso (JGL) 寻找使下式最大化的 $\Theta_1, \dots, \Theta_K$

$$\sum_{i=1}^K N_k\{\log \det \Theta_k - \text{trace}(S\Theta_k)\} - P(\Theta_1, \dots, \Theta_K) \quad (\text{cf. } (5.16)) \quad (5.40)$$

给定 $X \in \mathbb{R}^{N \times p}$，$y \in \{1, 2, \dots, K\}^N$ ($K \ge 2$)。假设 $P(\Theta_1, \dots, \Theta_K)$ 表示融合 Lasso 惩罚项

$$P(\Theta_1, \dots, \Theta_K) := \lambda_1 \sum_k \sum_{i \neq j} |\theta_{i,j}^{(k)}| + \lambda_2 \sum_{k < k'} \sum_{i,j} |\theta_{i,j}^{(k)} - \theta_{i,j}^{(k')}| (\text{cf. } (5.17)),$$

其中 $\sum$ 中的索引范围是 $k = 1, \dots, K$，$i, j = 1, \dots, p$。在 JGL 中，为了获得 (5.40) 的解，我们应用第 4 章介绍的 ADMM。我们定义扩展拉格朗日函数为

$$L_{\rho}(\Theta, Z, U) := -\sum_{k=1}^K N_k\{\log \det \Theta_k - \text{trace}(S\Theta_k)\} + P(Z_1, \dots, Z_K)$$
$$+ \rho \sum_{k=1}^K <U_k, \Theta_k - Z_k> + \frac{\rho}{2} \sum_{k=1}^K \|\Theta_k - Z_k\|_F^2$$

并重复以下步骤：

-   (a) $\Theta^{(t)} \leftarrow \text{argmin}_{\Theta} L_{\rho}(\Theta, Z^{(t-1)}, U^{(t-1)})$
-   (b) $Z^{(t)} \leftarrow \text{argmin}_Z L_{\rho}(\Theta^{(t)}, Z, U^{(t-1)})$
-   (c) $U^{(t)} \leftarrow U^{(t-1)} + \rho(\Theta^{(t)} - Z^{(t)})$

更具体地说，设定 $\rho > 0$，并令 $\Theta_k$ 和 $Z_k, U_k$ 分别为单位矩阵和零矩阵（$k = 1, \dots, K$），重复上述三个步骤。

(a) 证明如果我们在第一步中对 $\Theta_k$ 求导 (5.40)，则我们有
$$-N_k(\Theta_k^{-1} - S_k) + \rho(\Theta_k - Z_k + U_k) = 0.$$

(b) 我们希望在第一步中获得最优的 $\Theta_k$。为此，我们将对称矩阵
$$\Theta_k^{-1} - \frac{\rho}{N_k}\Theta_k = S_k - \rho\frac{Z_k}{N_k} + \rho\frac{U_k}{N_k}$$
的两边分解为 $VDV^T$，并从对角矩阵 $D$ 中获得 $\tilde{D}$，使得
$$\tilde{D}_{j,j} = \frac{N_k}{2\rho}(-D_{j,j} + \sqrt{D_{j,j}^2 + 4\rho/N_k})$$
证明 $V\tilde{D}V^T$ 是最优的 $\Theta$。

(c) 在第二步中，对于 $K = 2$，我们需要一个针对两个值的融合 Lasso 过程。令 $y_1, y_2$ 为两组数据。推导使下式最小化的 $\theta_1, \theta_2$
$$\frac{1}{2}(y_1 - \theta_1)^2 + \frac{1}{2}(y_2 - \theta_2)^2 + |\theta_1 - \theta_2|.$$

74. 我们构建融合 Lasso JGL。填写空白处，并执行该过程。

```python
def graph_fused(y=[], lambd1=None, lambd2=None):
    K = len(y)
    if K == 1: theta = y
    elif K == 2: theta = b_fused(y, lambd2)
    else:
        y = np.array(y)
        L = K * (K - 1) / 2; D = np.zeros((int(L), K))
        k = 0
        for i in range(K - 1):
            for j in range(i + 1, K):
                D[k, i] = 1; D[k, j] = -1; k = k + 1
        theta = ## 空白(1) ##
    theta = soft_th(lambd1, theta)
    return theta
```

```python
# Joint Graphical Lasso
def jgl(X, lambd1, lambd2):
    K = len(X); p = np.array(X[1]).shape[1]; n = np.zeros(K); S = list()
    for k in range(K):
        n[k] = X[k].shape[0]; S.append(np.dot(X[k].T, X[k]) / n[k])
    rho = 1; lambd1 = lambd1 / rho; lambd2 = lambd2 / rho
    Theta = [0] * K
    for k in range(K): Theta[k] = np.diag([1] * p)
    Theta_old = [0] * K
    for k in range(K): Theta_old[k] = np.diag(np.random.normal(size=p))
    U = [0] * K
    for k in range(K): U[k] = np.zeros((p, p))
    Z = [0] * K
    for k in range(K): Z[k] = np.zeros((p, p))
    epsilon = 0; epsilon_old = 1; h = 0
    while np.abs(epsilon - epsilon_old) > 0.0001 * epsilon_old:
        h = h + 1
        Theta_old = c.deepcopy(Theta); epsilon_old = epsilon
        # (a)
        for k in range(K):
            mat = S[k] - rho * Z[k] / n[k] + rho * U[k] / n[k]
            u, s, v = np.linalg.svd(mat)
            DD = ## 空白(2) ##
            Theta[k] = ## 空白(3) ##
        # (b)
        for i in range(p):
            for j in range(p):
                A = list()
                for k in range(K): A.append(Theta[k][i, j] + U[k][i, j])
                if i == j: B = graph_fused(A, 0, lambd2)
                else: B = graph_fused(A, lambd1, lambd2)
                for k in range(K): Z[k][i, j] = B[k]
        # (c)
        for k in range(K):
            U[k] = U[k] + Theta[k] - Z[k]
        # Convergence Check
        epsilon = 0
        for k in range(K):
            epsilon_new = np.max(np.abs(Theta[k] - Theta_old[k]))
            if epsilon_new > epsilon: epsilon = epsilon_new
    print("epsilon:", epsilon)
    print("M:", np.abs(epsilon - epsilon_old))
    print("epsilon_old * 0.0001:", epsilon_old * 0.0001)
    print("The number of while loop:", h)
    return Z
```

75. 对于组 Lasso，只需替换第二步。令 $A_k[i, j] = \Theta_k[i, j] + U_k[i, j]$。那么，对于 $i = j$ 不需要更新，而对于 $i \neq j$，有

$$Z_k[i, j] = S_{\lambda_1/\rho}(A_k[i, j]) \left( 1 - \frac{\lambda_2}{\rho \sqrt{\sum_{k=1}^K S_{\lambda_1/\rho}(A_k[i, j])^2}} \right)_+$$

我们构建代码。填写空白处，并像前一个练习一样执行该过程。

```python
# Replace (b) by the following
for i in range(p):
    for j in range(p):
        A = list()
        for k in range(K): A.append(Theta[k][i, j] + U[k][i, j])
        if i == j:
            B = A
        else:
            B = ## 空白 ##
            np.sqrt(np.linalg.norm(soft_th(lambd1 / rho, A), 2) ** 2, 0)
        for k in range(K):
            Z[k][i, j] = B[k]
```

trace(ABC) = \sum_{i=1}^l u_{i,i} = \sum_{i=1}^l \sum_{k=1}^m \sum_{h=1}^n a_{i,k} b_{k,h} c_{h,i} = \sum_{i=1}^m v_{i,i} = trace(BCA) .

iii. 我们可以选择相互正交的向量作为向量空间的基。如果相互正交基中的向量长度为1，则该基被称为标准正交基。$U \in \mathbb{R}^{n \times n}$ 的列 $u_1, \cdots, u_n \in \mathbb{R}^n$ 构成向量空间 $\mathbb{R}^n$ 的标准正交基，等价于 $U^T U = U U^T = I_n$。此外，如果 $U = [u_1, \cdots, u_n]$ 由标准正交列向量组成，对于 $U_r = [u_{i(1)}, \cdots, u_{i(r)}] \in \mathbb{R}^{n \times r}$，其中 $r \le n$ 且 $1 \le i(1) \le \cdots \le i(r) \le n$，$U_r^T U_r \in \mathbb{R}^{r \times r}$ 是单位矩阵，但 $U_r U_r^T \in \mathbb{R}^{n \times n}$ 不是。

### 6.1 奇异值分解

设 $m \ge n$ 且 $Z \in \mathbb{R}^{m \times n}$。如果我们将非负定矩阵 $Z^T Z \in \mathbb{R}^{n \times n}$ 的特征值和特征向量分别记为 $\lambda_1 \ge \cdots \ge \lambda_n \in \mathbb{R}$ 和 $v_1, \ldots, v_n \in \mathbb{R}^n$，我们有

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

$$Zx = 0 \implies Z^T Zx = 0$$
$$Z^T Zx = 0 \implies x^T Z^T Zx = 0 \implies \|Zx\|^2 = 0 \implies Zx = 0$$

$Z \in \mathbb{R}^{m \times n}$ 和 $Z^T Z \in \mathbb{R}^{n \times n}$ 的核空间相同，且列数相等。因此，满足 $d_r > 0$，$d_{r+1} = 0$ 的 $r$ 值与 $Z$ 的秩一致。

我们现在考虑一般情况 $r \leq n$。令 $V_r := [v_1, \dots, v_r] \in \mathbb{R}^{n \times r}$，$D_r \in \mathbb{R}^{r \times r}$ 是一个对角矩阵，其元素为 $d_1, \dots, d_r$。那么，如果我们将 $D_r V_r^T \in \mathbb{R}^{r \times n}$（秩：$r$）的行向量 $d_1 v_1^T, \dots, d_r v_r^T \in \mathbb{R}^n$ 视为 $Z$ 的行 $z_i \in \mathbb{R}^n$（$i = 1, \dots, m$）的基，我们发现存在唯一的 $u_{i,j} \in \mathbb{R}$ 使得 $z_i = \sum_{j=1}^r u_{i,j} d_j v_j^T$。因此，使得 $Z = U_r D_r V_r^T$ 的 $U_r = (u_{i,j}) \in \mathbb{R}^{m \times r}$ 是唯一的。

此外，(6.3) 意味着 $U_r^T U_r = I_r$。事实上，令 $V_{n-r}$ 为 $V$ 中排除 $V_r$ 的子矩阵。由 $V_r^T V_r = I_r$ 和 $V_r^T V_{n-r} = O \in \mathbb{R}^{r \times (n-r)}$，我们有

$$Z^T Z = V D^2 V^T \iff V_r D_r U_r^T U_r D_r V_r^T = V D^2 V^T$$
$$\iff V^T V_r D_r U_r^T U_r D_r V_r^T V = D^2$$
$$\iff \begin{bmatrix} D_r & O \end{bmatrix} U_r^T U_r \begin{bmatrix} D_r & O \end{bmatrix} = \begin{bmatrix} D_r^2 & O \\ O & O \end{bmatrix}$$
$$\iff U_r^T U_r = I_r.$$

因此，该分解在特征空间 $V$ 的基的选择上是唯一的（我们通常将其写为 $Z = \sum_{i=1}^r d_i u_i v_i^T$）。

如果 $Z \in \mathbb{R}^{m \times n}$（$m < n$），在得到 $\tilde{U} \in \mathbb{R}^{n \times m}$，$D \in \mathbb{R}^{m \times m}$ 和 $\tilde{V} \in \mathbb{R}^{m \times m}$ 使得 $Z^T = \tilde{U} D \tilde{V}^T$ 后，我们将其重写为 $Z = (\tilde{U} D \tilde{V}^T)^T = \tilde{V} D \tilde{U}^T$。如果我们将 $Z$ 写为 $Z = U D V^T$，那么 $U = \tilde{V} \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times n}$，$V = \tilde{U} \in \mathbb{R}^{n \times m}$，其中 $V$ 不是方阵。

**示例 53** 对于 $Z = \begin{bmatrix} 0 & -2 \\ 5 & -4 \\ -1 & 1 \end{bmatrix}$，我们使用以下代码执行 $Z$ 和 $Z^T$ 的奇异值分解。如果我们转置 $Z$，那么 $U$ 和 $V$ 会互换。

```python
Z = np.array([0, 5, -1, -2, -4, 1]).reshape(-1, 3).T
print(Z)
```

```
[[ 0 -2]
 [ 5 -4]
 [-1  1]]
```

```python
u, s, vh = np.linalg.svd(Z)
print("u:", u, "\n" "s:", s, "\n" "vh:", vh)
```

```
u: [[-0.19874421  0.97518046  0.09759001]
 [-0.95700744 -0.2145729   0.19518001]
 [ 0.21127591 -0.05460347  0.97590007]]
s: [6.68193729 1.53352992]
vh: [[-0.74773421  0.66399816]
 [-0.66399816 -0.74773421]]
```

```python
u2, s2, vh2 = np.linalg.svd(Z.T)
print("u2:", u2, "\n" "s2:", s2, "\n" "vh2:", vh2)
```

```
u2: [[ 0.74773421  0.66399816]
 [-0.66399816  0.74773421]]
s2: [6.68193729 1.53352992]
vh2: [[ 0.19874421  0.95700744 -0.21127591]
 [-0.97518046  0.2145729   0.05460347]
 [ 0.09759001  0.19518001  0.97590007]]
```

**示例 54** 如果 $Z \in \mathbb{R}^{n \times n}$ 是对称的，那么 $Z^T Z = Z^2$ 的特征值是 $Z$ 的特征值的平方。事实上，由

$$\det(Z^2 - tI) = \det(Z - \sqrt{t}I) \det(Z + \sqrt{t}I) \,,$$

$\det(Z - \sqrt{t}I) = 0$ 和 $\det(Z + \sqrt{t}I) = 0$ 的解 $\lambda_1, \ldots, \lambda_n$ 对应于 $\pm \sqrt{t}$，它们是 $Z$ 的特征值，而 $\det(Z^2 - tI) = 0$ 对于 $t \ge 0$ 的解是它们的平方。对于 $t < 0$，$Z^2 - tI$ 是正定的，且 $\det(Z^2 - tI) > 0$。

另一方面，如果我们对 $Z$ 进行奇异值分解，那么 $D$ 是一个对角矩阵，其元素为 $|\lambda_1|, \ldots, |\lambda_n|$（$Z$ 的特征值的绝对值）。因此，如果我们比较特征值分解 $Z = WDW^T$ 和奇异值分解 $Z = UDV^T$，那么我们有

$$\begin{aligned} \lambda_i \ge 0 & \Longleftrightarrow u_i = v_i = w_i \\ \lambda_i < 0 & \Longleftrightarrow u_i = w_i, \; v_i = -w_i \text{ 或 } u_i = -w_i, \; v_i = w_i \end{aligned}$$

其中 $w_i \in \mathbb{R}^n$ 是与 $u_i, v_i$ 相关的特征向量。如果 $Z$ 是非负定的，这些分解是一致的。下面我们执行矩阵 $Z = \begin{bmatrix} 0 & 5 \\ 5 & -1 \end{bmatrix}$ 的奇异值分解和特征值分解。

```python
Z = np.array([0, 5, 5, -1]).reshape(-1, 2).T; print(Z)
```

```
[[ 0  5]
 [ 5 -1]]
```

```python
u3, s3, vh3 = np.linalg.svd(Z.T)
print("u3:", u3, "\n" "s3:", s3, "\n" "vh3:", vh3)
```

```
u3: [[ 0.67100532 -0.74145253]
 [-0.74145253 -0.67100532]]
s3: [5.52493781 4.52493781]
vh3: [[-0.67100532  0.74145253]
 [-0.74145253 -0.67100532]]
```

```python
val, vec = np.linalg.eig(Z)
print("values:", val, "\n" "vectors:", vec)
```

```
values: [ 4.52493781 -5.52493781]
vectors: [[ 0.74145253 -0.67100532]
 [ 0.67100532  0.74145253]]
```

### 6.2 Eckart-Young 定理

我们在此陈述 Eckart-Young 定理，该定理在近似低秩替代矩阵中起着至关重要的作用。

> **命题 18** (Eckart-Young 定理) 设 $m \leq n$。给定观测值 $Z = U D V^T \in \mathbb{R}^{m \times n}$，其中 $U \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{m \times n}$，且 $Z$ 的秩为 $m$。使得 $\|Z - M\|_F$ 最小化的秩至多为 $r$ 的矩阵 $M \in \mathbb{R}^{m \times n}$ 由 $U D_r V^T$ 给出，其中 $D_r \in \mathbb{R}^{m \times m}$ 是通过将 $D \in \mathbb{R}^{m \times m}$ 中的元素 $d_{r+1}, \cdots, d_n$ 置零得到的。

证明见附录。

我们可以构建一个函数 `svd.r`，通过秩 $r$ 来近似矩阵 `z`，如下所示。它仅将 $D$ 的对角线元素中除前 $d$ 个以外的元素减小。

```python
def svd_r(z, r):
    u, s, vh = np.linalg.svd(z)
    sigma = np.zeros((z.shape[0], z.shape[1]))
    for i in range(r):
        sigma[i, i] = s[i]
    tt = np.dot(np.dot(u, sigma), vh)
    return tt
```

图 6.1 我们比较了执行 svd.r(z, r) 后得到的矩阵与原始矩阵 z。水平轴和垂直轴分别表示 r 和 Frobenius 范数平方的差异。

![](img/b3e5497dae0cef2e187245150cf9b652_204_0.png)

**示例 55** 执行函数 svd.r，我们检查其行为。输出如图 6.1 所示。

```python
m = 100; n = 80; z = np.random.normal(size=m*n).reshape(m, -1)
F_norm = list()
for r in range(n):
    m = svd_r(z, r)
    F_norm.append(np.linalg.norm(z-m, ord="fro") ** 2)
print(np.array(F_norm).shape)
plt.plot(list(range(n)), F_norm)
plt.xlabel("rank")
plt.ylabel("squared Frobenius norm")
plt.show()
```

**示例 56** 以下代码用于从原始 lion.jpg 获取另一个较低秩的图像文件。通常，如果图像采用 JPG 格式，则每个像素具有 256 个灰度值。此外，如果图像是彩色的，我们拥有蓝色、红色和绿色像素的信息。例如，如果显示尺寸为 480 × 360 像素，则总共有 480 × 360 × 3 个像素。以下代码针对秩 r = 2, 5, 10, 20, 50, 100 执行（图 6.2）。在执行该过程之前，我们需要预先在当前文件夹下生成一个文件夹 /compressed。

```python
from PIL import Image
image = np.array(Image.open("lion.jpg"))
rank_seq = [2, 5, 10, 20, 50, 100]
mat = np.zeros((image.shape[0], image.shape[1], 3))
fig = plt.figure(figsize=(40, 35)); k = 1
for j in rank_seq:
    for i in range(3): mat[:, :, i] = svd_r(image[:, :, i], j)
    Image.fromarray(np.uint8(mat)).save("compressed/lion_compressed_mat_rank_%d.jpg" % j)
    Im = Image.open("compressed/lion_compressed_mat_rank_%d.jpg" % j)
    fig.add_subplot(3, 2, k)
    imshow(Im)
    k = k + 1
```

### 6.2 Eckart-Young 定理

**图 6.2** 我们用若干秩 $r$ 来近似图像文件 lion.jpg 的红、绿、蓝矩阵表示。我们观察到，秩越低，近似图像越不清晰。

对于下一节，我们假设以下情况。假设矩阵 $Z \in \mathbb{R}^{m \times n}$ 中由 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 索引的位置被观测到。给定 $z_{i,j}$ $((i, j) \in \Omega)$，我们希望找到一个秩至多为 $r$ 的矩阵 $M \in \mathbb{R}^{m \times n}$，使得 $M - Z$ 的 Frobenius 范数最小化，即使得下式最小化的 $M$：

$$\|Z - M\|_F^2 + \lambda r$$

其中 $\lambda > 0$。

如果我们固定秩 $r$（这等价于固定某个 $\lambda$），问题就转化为寻找一个秩为 $r$ 的矩阵 $M$，使得下式最小化：

$$\sum_{(i,j) \in \Omega} (z_{i,j} - m_{i,j})^2$$

为此，我们定义符号 $[\Omega, \cdot, \cdot]: [\Omega, A, B]$，其 $(i, j)$ 元素为：

$$\begin{cases} a_{i,j}, & (i, j) \in \Omega \\ b_{i,j}, & (i, j) \notin \Omega \end{cases}$$

其中 $A = (a_{i,j})$, $B = (b_{i,j}) \in \mathbb{R}^{m \times n}$。

我们将通过奇异值分解将矩阵 $A$ 近似为秩 $r$ 所得到的矩阵记为 $\text{svd}(A, r)$。首先，我们随机初始化矩阵，并重复更新：

$$M \leftarrow \text{svd}([\Omega, Z, M], r) .$$

例如，我们构建以下过程（此过程会停止在局部最优解，无法收敛到使 (6.4) 最小化的全局最优 $M$）。函数 $\text{mask}$ 对观测位置取值为 1，对未观测位置取值为 0；因此，$1 - \text{mask}$ 取相反的值。

```python
def mat_r(z, mask, r):
    min = np.inf
    m = z.shape[0]; n = z.shape[1]
    for j in range(5):
        guess = np.random.normal(size=m*n).reshape(m, -1)
        for i in range(10):
            guess = svd_r(mask * z + (1 - mask) * guess, r)
            value = np.linalg.norm(mask * (z - guess), ord="fro")
            if value < min: min_mat = guess; min = value
    return min_mat
```

**示例 57** 为了获得使 (6.4) 最小化的 $M$，我们重复更新 (6.5)。在内层循环中，秩被近似为 $r$，并对未观测值进行 10 次预测。在外层循环中，为了防止陷入局部解，我们改变初始值并执行 5 次，以找到使差值的 Frobenius 范数最小的解。

```python
image = np.array(Image.open("lion.jpg"))
m = image.shape[0]; n = image.shape[1]
mask = np.random.binomial(1, 0.5, size=m*n).reshape(m, -1)
rank_seq = [2, 5, 10, 20, 50, 100]
fig = plt.figure(figsize=(40, 35)); k = 1
mat = np.zeros((image.shape[0], image.shape[1], 3))
for j in rank_seq:
    for i in range(3): mat[:, :, i] = mat_r(image[:, :, i], mask, j)
    Image.fromarray(np.uint8(mat)).save("compressed/lion2_compressed_mat_rank_%d.jpg" % j)
    Im = Image.open("compressed/lion2_compressed_mat_rank_%d.jpg" % j)
    fig.add_subplot(3, 2, k)
    imshow(Im)
    k = k + 1
```

如 (6.4) 所示的优化问题之所以困难，主要原因是计算秩的运算不是凸的。我们证明以下命题：

对于任意 $A, B \in \mathbb{R}^{m \times n}$ 和 $0 < \alpha < 1$，
$$\operatorname{rank}(\alpha A + (1 - \alpha)B) \leq \alpha \cdot \operatorname{rank} A + (1 - \alpha) \operatorname{rank} B \quad (6.6)$$
是错误的，这意味着 (6.4) 的优化问题不是凸的。

**示例 58** 以下是 (6.6) 的一个反例。如果
$$\alpha = 0.5, \quad A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \quad \text{and} \quad B = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix},$$
则 (6.6) 左边的秩为 2，右边的秩为 1。

### 6.3 范数

如果函数 $\| \cdot \| : \mathbb{R}^n \to \mathbb{R}$ 满足以下条件，则称其为范数：
$$\|\alpha a\| = |\alpha| \|a\|$$
$$\|a\| = 0 \iff a = 0$$
$$\|a + b\| \leq \|a\| + \|b\|$$
其中 $\alpha \in \mathbb{R}$, $a, b \in \mathbb{R}^n$。本书中讨论的 L1 和 L2 范数都满足这些条件。我们注意到范数是凸函数。事实上，根据第一个和最后一个条件，对于 $0 \leq \alpha \leq 1$，我们有
$$\|\alpha a + (1 - \alpha)b\| \leq \|\alpha a\| + \|(1 - \alpha)b\| = \alpha\|a\| + (1 - \alpha)\|b\|.$$
那么，$\|b\|_* := \sup_{\|a\| \leq 1} \langle a, b \rangle$ 也满足上述三个条件。事实上，如果 $b$ 中有一个元素非零，那么对于任何在 $b$ 的每个非零元素上与其符号相同的 $a$，我们有 $\langle a, b \rangle > 0$。因此，$\|b\|_* = 0 \iff b = 0$。此外，我们有
$$\sup_{\|a\| \leq 1} \langle a, b + c \rangle \leq \sup_{\|a\| \leq 1} \langle a, b \rangle + \sup_{\|a\| \leq 1} \langle a, c \rangle.$$
我们将这样的范数 $\| \cdot \|_*$ 视为 $\| \cdot \|$ 的对偶范数。

此外，对于矩阵，我们可以类似地定义范数及其对偶形式。下文中，我们用 $d_i(M)$ 表示矩阵 $M \in \mathbb{R}^{m \times n}$ 的第 $i$ 个奇异值。设 $m \geq n$。我们考虑
$$\|M\|_* := \sup_{\|x\|_2 \leq 1} \|Mx\|_2$$
为矩阵 $M$ 的谱范数，它也是一个范数：
$$\sup_{\|x\|_2 \leq 1} \|(M_1 + M_2)x\|_2 \leq \sup_{\|x\|_2 \leq 1} \|M_1x\|_2 + \sup_{\|x\|_2 \leq 1} \|M_2x\|_2$$

**命题 19** 矩阵 $M$ 的谱范数 $\|M\|^{*}$ 等于 $M$ 的最大奇异值 $d_1(M)$。

证明 我们有

$$\sup_{\|x\|_2 \le 1} \|Mx\|_2 = \sup_{\|x\|_2 \le 1} \|UDV^Tx\|_2 = \sup_{\|x\|_2 \le 1} \|DV^Tx\|_2 = \sup_{\|y\|_2 \le 1} \|Dy\|_2 = d_1(M),$$

其中我们使用了 $\|UDV^Tx\|^2 = x^TVDU^TUDV^Tx = \|DV^Tx\|^2$ 和 $y^Ty = x^TVV^Tx = x^Tx$（对于 $y = V^Tx$，$y = [1, 0, \dots, 0]^T$ 满足最后一个等式）。

我们将矩阵 $M \in \mathbb{R}^{m \times n}$ 的范数 $\|\cdot\|$ 的对偶定义为

$$\|M\|_* := \sup_{\|Q\| \le 1} \langle M, Q \rangle,$$

其中内积 $\langle M, Q \rangle$ 是 $M^TQ$ 的迹。我们将 $M$ 的谱范数的对偶 $\|M\|_*$ 称为核范数。

我们陈述一个在推导本节结论中起重要作用的不等式。

**命题 20** 对于矩阵 $Q, M \in \mathbb{R}^{m \times n}$，如果 $d_1(M), \dots, d_n(M)$ 是 $M$ 的奇异值，那么我们有

$$\langle Q, M \rangle \le \|Q\|^* \sum_{i=1}^n d_i(M),$$

当且仅当

$$d_1(Q) = \cdots = d_r(Q) \ge d_{r+1}(Q) \ge \cdots \ge d_n(Q)$$

并且对于每个 $i = 1, \dots, r$，要么 $u_i(Q) = u_i(M), v_i(Q) = v_i(M)$，要么 $u_i(Q) = -u_i(M), v_i(Q) = -v_i(M)$ 时等号成立，其中我们对 $M, Q$ 进行了奇异值分解：$M = \sum_{i=1}^n d_i(M)u_i(M)v_i(M), Q = \sum_{i=1}^n d_i(Q)u_i(Q)v_i(Q)$。

证明见附录。

**命题 21** 矩阵 $M$ 的核范数 $\|M\|_*$ 等于 $M$ 的奇异值之和 $\sum_{i=1}^n d_i(M)$。

证明 如果 $M$ 的奇异值分解为 $M = UDV^T$，根据 (6.2)，对于 $Q = UV^T$，我们有

$$\langle Q, M \rangle = \langle UV^T, UDV^T \rangle = \text{trace}(VU^TUDV^T) = \text{trace}(V^TVU^TUD)$$
$$= \text{trace} D = \sum_{i=1}^r d_i(M),$$

其中 $d_i(M)$ 是 $M$ 的第 $i$ 个奇异值。由于 $Q$ 的最大特征值为 1，只需证明 $\sup_{d_i(Q)\le 1} \langle Q, M \rangle \le \sum_{i=1}^n d_i(M)$。然而，根据命题 20，我们有

$$\sup_{d_i(Q)\le 1} \langle Q, M \rangle \le \sup_{d_i(Q)\le 1} \sum_{i=1}^n d_i(M)d_1(Q) = \sum_{i=1}^n d_i(M) \,,$$

这完成了证明。$\square$

特别地，核范数 $\|\cdot\|_*$ 是凸的。注意命题 20 可以写成 $\|M\|_*\|Q\|^* \ge \langle M, Q \rangle$。

接下来，我们考虑满足以下条件的 $G \in \mathbb{R}^{m \times n}$ 的集合：

$$\|B\|_* \ge \|A\|_* + \langle G, B - A \rangle \qquad (6.7)$$

对于任意 $B \in \mathbb{R}^{m \times n}$，该集合是 $\|\cdot\|_*$ 在 $A \in \mathbb{R}^{m \times n}$ 处的次导数。

**命题 22** 设 $r \ge 1$ 是 $A$ 的秩。$G = \sum_{i=1}^n d_i(G)u_i(G)v_i(G)^T$ 是矩阵 $A \in \mathbb{R}^{m \times n}$ 处核范数 $\|\cdot\|_*$ 的次导数的充要条件如下：

$$d_1(G) = \cdots = d_r(G) = 1$$
$$1 \ge d_{r+1}(G) \ge \cdots \ge d_n(G) \ge 0$$
并且对于每个 $i = 1, \dots, r$，要么 $u_i(G) = u_i(A)$, $v_i(G) = v_i(A)$，要么
$$u_i(G) = -u_i(A), v_i(G) = -v_i(A).$$

*证明* 我们先证明必要性。由于即使 $B$ 是零矩阵时 (6.7) 也必须成立，我们有

$$\langle G, A \rangle \ge \|A\|_* \,.$$

结合命题 20 和 21，我们有

$$\|A\|_*\|G\|^* \ge \|A\|_* \,, \qquad (6.8)$$

这意味着 $\|G\|^* \ge 1$。另一方面，如果我们将 $B = A + u_*v_*^T$ 代入 (6.7)，其中 $u_*, v_*$ 是 $G$ 的最大奇异值对应的左、右奇异向量，那么我们有

$$\|A + u_*v_*^T\|_* \ge \|A\|_* + \langle G, u_*v_*^T \rangle \,.$$

因为 $\|\cdot\|_*$ 是凸的（三角不等式），我们有

$$\|A\|_* + \|u_*v_*^T\|_* \ge \|A\|_* + \|G\|_* \,,$$

这意味着 $\|G\|^* \leq 1$。由 (6.8) 的等式以及命题 20 和 $d_1(G) = \|G\|^*$，必要性的证明完成。

接下来我们证明充分性。如果我们将 $M = B$ 和 $Q = G$ 代入命题 20，当 $\|G\|^* = 1$ 时，我们有

$\|B\|_* \geq \langle G, B \rangle$ . (6.9)

此外，在推导出的必要条件下，我们有

$\langle G, A \rangle = \text{trace}(\sum_{i=1}^r v_i(A)d_i u_i(A)^T \sum_{i=1}^n u_i(G)v_i(G)^T) = \sum_{i=1}^r d_i = \|A\|_*$ . (6.10)

因此，(6.9) 和 (6.10) 意味着 (6.7)，这完成了证明。$\square$

### 6.4 低秩估计的稀疏估计

在前面的章节中，我们证明了 $M$ 的核范数 $\|M\|_* = \sum_{i=1}^n d_i(M)$ 是凸的，并推导了其子导数。下面我们求解使以下式子最小化的矩阵 $M \in \mathbb{R}^{m \times n}$

$L := \frac{1}{2} \sum_{(i,j) \in \Omega} (z_{i,j} - m_{i,j})^2 + \lambda \|M\|_*$ (6.11)

其中 $Z \in \mathbb{R}^{m \times n}$，$\Omega \subseteq \{(i, j) \mid i = 1, \dots, n, j = 1, \dots, n\}$，且 $\lambda > 0$ [19]。

根据命题 22，$\|\cdot\|_*$ 在 $M := \sum_{i=1}^n d_i u_i v_i^T$ 处的子导数 $G$ 为

$G = \sum_{i=1}^r u_i v_i^T + \sum_{i=r+1}^n \tilde{d}_i \tilde{u}_i \tilde{v}_i^T$

当 $M$ 的秩为 $r$ 时，其中 $\tilde{u}_{r+1}, \dots, \tilde{u}_n$ 和 $\tilde{v}_{r+1}, \dots, \tilde{v}_n$ 是与 $G$ 的奇异值 $1 \geq \tilde{d}_{r+1} \cdots \tilde{d}_n$ 相关的奇异向量。

因此，如果我们对 (6.11) 两边关于矩阵 $M = (m_{i,j})$ 求导，我们得到

$[\Omega, M - Z, 0] + \lambda G$ ,

其中关于 $m_{i,j}$ 求导的值为 $\frac{\partial L}{\partial m_{i,j}}$。

接下来，我们证明当 $M$ 的秩为 $r < n, m$ 时，$\|M\|_*$ 不能在没有子导数的情况下关于 $M$ 求导。如果我们写 $M = \sum_{i=1}^r u_i d_i v_i^T$，对于 $\epsilon > 0$，我们有

$$\frac{\|M + \epsilon u_j v_j^T\|_* - \|M\|_*}{\epsilon} = \frac{\sum_{i=1}^r d_i + \epsilon\|u_j v_j^T\|_* - \sum_{i=1}^r d_i}{\epsilon} = 1$$

$$\frac{\|M - \epsilon u_j v_j^T\|_* - \|M\|_*}{-\epsilon} = \frac{\sum_{i=1}^r d_i - \epsilon\|u_j v_j^T\|_* - \sum_{i=1}^r d_i}{-\epsilon} = 1$$

对于 $j = 1, \dots, r$。另一方面，因为对于 $j = r + 1, \dots, n$，$d_j = 0$，如果我们从 $M$ 中减去 $\epsilon u_j v_j^T$，那么因为奇异值不能为负，其中一个奇异向量会乘以 $-1$，并且我们有 $d_j = \epsilon$。如果我们向 $M$ 加上 $\epsilon u_j v_j^T$，我们有 $d_j = \epsilon$。

假设我们仅在位置 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 处有观测值 $Z \in \mathbb{R}^{m \times n}$，并且我们对 (6.11) 关于 $M = (m_{i,j})$ 取子导数以得到以下方程。

$$[\Omega, M - Z, 0] + \lambda \left( \sum_{i=1}^r u_i v_i^T + \sum_{k=r+1}^n d_k \tilde{u}_k \tilde{v}_k^T \right) = 0. \tag{6.12}$$

Mazumder 等人 [19] 证明，当从任意初始值 $M_0$ 开始并通过以下方式更新 $M_t$

$$M_{t+1} \leftarrow S_{\lambda}([\Omega, Z, M_t]) \tag{6.13}$$

直到收敛时，(6.13) 中 $M$ 的两边重合。这个矩阵 $M$ 满足 (6.12)，其中 $S_{\lambda}(W)$ 表示一个矩阵，其奇异值 $d_i, i = 1, \dots, n$，如果 $d_i \ge \lambda$ 则替换为 $d_i - \lambda$，否则替换为零。因此，对 $[\Omega, Z, M]$ 进行奇异值分解，并从奇异值 $d_k$ 中减去 $\min\{\lambda, d_k\}$，使得得到的奇异值为非负。

注意，如果在更新 (6.13) 中设置 $M_{t+1} = M_t = M$，则可以得到 (6.12)。

例如，我们可以构建函数 `soft_svd`，给定 $Z = U D V^T$，返回 $Z' = U D' V^T$，其中 $D$ 和 $D'$ 是对角矩阵，对角元素分别为 $d_k$ 和 $d'_k := \max\{d_k - \lambda, 0\}, k = 1, \dots, n$。

```python
def soft_svd(lambd, z):
    u, s, vh = np.linalg.svd(z)
    sigma = np.zeros((z.shape[0], z.shape[1]))
    for i in range(r):
        sigma[i, i] = s[i]
    return np.dot(np.dot(u, sigma), vh)
```

然后，更新 (6.13) 可以构建如下：

```python
def mat_lasso(lambd, z, mask):
    m = z.shape[0]; n = z.shape[1]
    guess = np.random.normal(size=m*n).reshape(m, -1)
    for i in range(20):
        guess = soft_svd(lambd, mask * z + (1-mask) * guess)
    return guess
```

![](img/b3e5497dae0cef2e187245150cf9b652_212_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_212_1.png)

![](img/b3e5497dae0cef2e187245150cf9b652_212_2.png)

![](img/b3e5497dae0cef2e187245150cf9b652_212_3.png)

图 6.3 我们从 lion.jpg 未遮蔽位置 Ω 的图像中获得最小化 (6.11) 的图像，其中 p = 0.25, 0.5, 0.75 是（未遮蔽）观测值的比例，λ 是 (6.11) 中的参数，λ 值越大，秩越低。

例 59 对于与例 55 相同的图像，我们构建一个过程，使得当我们遮蔽部分时可以恢复整个图像。更准确地说，我们对 p = 0.5, 0.25 和 λ = 0.5, 0.1 应用函数 soft_svd 和 mat_lasso 来恢复图像（图 6.3），其中 λ 值越大，秩越低。

```python
1 image = np.array(Image.open("lion.jpg"))
2 m = image[:, :, 1].shape[0]; n = image[:, :, 1].shape[1]
3 p = 0.5; lambd = 0.5
4 mat = np.zeros((m, n, 3))
5 mask = np.random.binomial(1, p, size=m*n).reshape(-1, n)
6 for i in range(3):
7     mat[:, :, i] = mat_lasso(lambd, image[:, :, i], mask)
8 Image.fromarray(np.uint8(mat)).save("compressed/lion3_compressed_mat_soft.jpg")
9 i = Image.open("compressed/lion3_compressed_mat_soft.jpg")
10 imshow(i)
```

## 附录 命题证明

**命题 18** (Eckart-Young 定理) 设 $m \leq n$。给定观测值 $Z = U D V^T \in \mathbb{R}^{m \times n}$，其中 $U \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{m \times n}$，且 $Z$ 的秩为 $m$。秩至多为 $r$ 且最小化 $\|Z - M\|_F$ 的 $M \in \mathbb{R}^{m \times n}$ 由 $U D_r V^T$ 给出，其中 $D_r \in \mathbb{R}^{m \times m}$ 是通过将 $D \in \mathbb{R}^{m \times m}$ 中的元素 $d_{r+1}, \cdots, d_n$ 置零得到的。

**证明** 在下文中，我们假设 $Z \in \mathbb{R}^{m \times n}$ ($m \leq n$) 的奇异值分解可以写为 $Z = U D V^T$，其中 ($U \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times m}$，且 $V \in \mathbb{R}^{n \times m}$)。

如果 $M \in \mathbb{R}^{m \times n}$ 的秩为 $r$，则存在 $Q \in \mathbb{R}^{m \times r}$ 和 $A \in \mathbb{R}^{r \times n}$ 使得 $M = QA$ 且 $Q^T Q = I$。事实上，由于秩为 $r$，我们可以取 $Q$ 的每一列 $Q_i$ ($i = 1, \ldots, r$) 作为基，并且 $M$ 的第 $j$ 列 ($j = 1, \ldots, n$) 可以写为 $\sum_{i=1}^r Q_i a_{i,j}$。

那么，最优的 $A = (a_{i,j})$ 可以使用 $Q$ 写为 $Q^T Z$。事实上，如果我们对

$$\frac{1}{2}\|Z - QA\|_F^2 = \frac{1}{2} \sum_{i=1}^m \sum_{j=1}^n (z_{ij} - \sum_{k=1}^r q_{i,k} a_{k,j})^2$$

关于 $A$ 的元素 $a_{p,q}$ 求导，那么它变为 $-\sum_{i=1}^m (z_{i,q} - \sum_{k=1}^r q_{i,k} a_{k,q}) q_{i,p}$，这是 $-Q^T(Z - QA) = -Q^T Z + A$ 的 $(p, q)$ 元素。

此外，对于 $\Sigma = ZZ^T$ 和 $M := QQ^T Z$，我们有

$$\|Z - M\|_F^2 = \|Z^T(I - QQ^T)\|_F^2 = \text{trace } \Sigma - \text{trace}(Q^T \Sigma Q)$$

这意味着问题简化为找到使 $\text{trace}(Q^T \Sigma Q)$ 最大化的 $Q$ 值。事实上，我们从 (6.1) 推导出

$$\|Z^T(I - QQ^T)\|_F^2 = \text{trace}((I - QQ^T)\Sigma(I - QQ^T))$$

并且右边可以转换为

$$\text{trace}((I - QQ^T)^2 \Sigma) = \text{trace}((I - QQ^T)\Sigma) = \text{trace } \Sigma - \text{trace}(Q^T \Sigma Q)$$

其中第一个和最后一个变量使用了 (6.2)。因此，问题进一步简化为最大化 $\text{trace}(Q^T \Sigma Q)$。然后，利用 $U^T U = UU^T = I$，$Q^T Q = I$ 和 $R := U^T Q \in \mathbb{R}^{m \times r}$，从

$$Q^T \Sigma Q = Q^T ZZ^T Q = Q^T U D^2 U^T Q = R^T D^2 R$$

此外，如果我们令 $H := RR^T \in \mathbb{R}^{m \times m}$ 并将其 $(i, j)$ 元素记为 $h_{i,j}$，那么，正如我们将看到的，$h_{1,1} = \cdots = h_{r,r} = 1$ 且 $h_{r+1,r+1} = \cdots = h_{m,m} = 0$ 是最优解。

如果我们应用 (6.2)，那么我们有

$$\text{trace } H = \text{trace}(RR^T) = \text{trace}(R^T R) = r \,.$$

由 $h_{i,j} = \sum_{k=1}^r r_{i,k} r_{j,k}$，我们有 $h_{i,i} = \sum_{k=1}^r r_{i,k}^2 \geq 0$。此外，如果我们将其与通过向 $R \in \mathbb{R}^{m \times r}$ 添加 $m - r$ 列而得到的 $S \in \mathbb{R}^{m \times m}$（满足 $S^T S = SS^T = I_m$）进行比较，那么 $h_{i,i}$ 是 $R$ 沿第 $i$ 行的列平方和，并且不超过 1。因为 $R^T D^2 R$ 的 $(i, j)$ 元素是 $\sum_{k=1}^m r_{k,i} r_{k,j} d_k^2$，由 (6.2)，迹为

$$\text{trace}(R^T D^2 R) = \text{trace}(RR^T D^2) = \sum_{i=1}^m h_{i,i} d_i^2$$

由 $R^T R = I_r$，我们有 $\sum_{i=1}^m h_{i,i} = \sum_{i=1}^m \sum_{j=1}^r r_{i,j}^2 = r$。因此，$h_{1,1} = \cdots = h_{r,r} = 1$ 且 $h_{r+1,r+1} = \cdots = h_{m,m} = 0$ 是解。

那么，对于 $i = r + 1, \ldots, m$，$h_{i,i} = 0$ 意味着 $\sum_{j=1}^r r_{i,j}^2 = 0$，即 $r_{i,j} = 0$ ($j = 1, \ldots, r$)。因此，这个 $R$ 可以使用任意正交矩阵 $R_r \in \mathbb{R}^{r \times r}$ 写成 $R = \begin{bmatrix} R_r \ O \end{bmatrix} \in \mathbb{R}^{m \times r}$，其中 $O \in \mathbb{R}^{r \times (m-r)}$ 是零矩阵。

注意，通过将 $U$ 除前 $r$ 列外的所有列替换为零而得到的矩阵 $U_r$ 就是对应于解的 $Q$。事实上，对于 $U = [U_r \ U_{m-r}]$，$U_r \in \mathbb{R}^{m \times r}$，$U_{m-r} \in \mathbb{R}^{m \times (m-r)}$，以及 $Q \in \mathbb{R}^{m \times r}$，我们有 $\begin{bmatrix} R_r \ O \end{bmatrix} = \begin{bmatrix} U_r^T \ U_{m-r}^T \end{bmatrix} Q$ 且 $Q = [U_r \ U_{m-r}] \begin{bmatrix} R_r \ O \end{bmatrix} = U_r R_r$。

最后，我们有

$$M = QQ^T Z = U_r U_r^T Z = U_r U_r^T [U_r \ U_{m-r}] DV^T$$
$$= U_r [I \ O] DV^T = [U_r \ U_{m-r}] \begin{bmatrix} D_r & O \\ O & O \end{bmatrix} V^T = U D_r V^T \,,$$

这就完成了证明。$\square$

**命题 20** *对于矩阵 $Q, M \in \mathbb{R}^{m \times n}$，如果 $d_1(M), \ldots, d_n(M)$ 是 $M$ 的奇异值，那么我们有*

$$\langle Q, M \rangle \leq \|Q\|_* \sum_{i=1}^n d_i(M) \,,$$

其中等号成立当且仅当

$$d_1(Q) = \cdots = d_r(Q) \geq d_{r+1}(Q) = \cdots = d_n(Q)$$

并且对于每个 $i = 1, \dots, r$，要么 $u_i(Q) = u_i(M)$，$v_i(Q) = v_i(M)$，要么 $u_i(Q) = -u_i(M)$，$v_i(Q) = -v_i(M)$，其中我们将 $M$，$Q$ 奇异分解为 $M = \sum_{i=1}^n d_i(M) u_i(M) v_i(M)$ 和 $Q = \sum_{i=1}^n d_i(Q) u_i(Q) v_i(Q)$。

**证明** 使用 (6.2)，我们有

$$\langle Q, M \rangle = \text{trace}(Q^T U D V^T) = \text{trace}(V^T Q^T U D) = \langle U^T Q V, D \rangle$$
$$= \sum_{i=1}^n d_i(M) \cdot (U^T Q V)_{i,i} = \sum_{i=1}^n d_i(M) u_i(M)^T Q v_i(M)$$
$$= \sum_{i=1}^n d_i(M) u_i(M)^T u_i(Q) d_i(Q) v_i^T(Q) v_i(M)$$
$$\leq \sum_i d_i(M) d_1(Q) = \|M\|_* \|Q\|^*$$

等号成立当且仅当对于满足 $d_i \neq 0$ 的 $i$，

$$u_i(M)^T u_i(Q) d_i(Q) v_i^T(Q) v_i(M) = d_1(Q) \text{ ,}$$

即 $d_i(Q) = d_1(q)$ 并且对于 $i = 1, \dots, r$，

$$u_i(M)^T u_i(Q) \cdot v_i(Q)^T v_i(M) = 1 \qquad (6.14)$$

因为 $u_i(M)$，$u_i(Q)$，$v_i(M)$，$v_i(Q)$ 的长度都是 1。注意 (6.14) 意味着要么 $u_i(M) = u_i(Q)$，$v_i(Q) = v_i(M)$，要么 $u_i(M) = -u_i(Q)$，$v_i(Q) = -v_i(M)$，这就完成了证明。$\square$

## 练习 76–87

76. 对于奇异分解，回答以下问题。

- (a) 对于对称矩阵，奇异分解和特征值分解之间存在什么关系？对于非负定矩阵呢？
- (b) 假设 $m \leq n$。我们将 $Z \in \mathbb{R}^{m \times n}$ 的奇异分解定义为 $Z^T = \bar{U} D \bar{V}^T$ 的转置。在 $Z = U D V^T$ 中，$U$，$D$，$V$ 的尺寸是多少？

77. 证明以下内容：

- (a) $\|Z\|_F^2 = \text{trace}(Z^T Z)$，其中 $\|Z\|_F$ 是 $Z \in \mathbb{R}^{m \times n}$ 中 $mn$ 个元素的平方和的平方根（$Z$ 的 Frobenius 范数）。

提示 对于 $Z = (z_{i,j})$，$Z^T Z$ 的第 $i$ 个对角元素是 $\sum_{j=1}^n z_{i,j}^2$。

- (b) 设 $l, m, n \geq 1$。对于矩阵 $A \in \mathbb{R}^{l \times m}$，$B \in \mathbb{R}^{m \times n}$，$C \in \mathbb{R}^{n \times l}$，我们有 $\text{trace}(ABC) = \text{trace}(BCA)$。

78. 针对陈述“矩阵秩是凸函数”提出一个反例：对于任意 $A, B \in \mathbb{R}^{m \times n}$ 和 $0 < \alpha < 1$，我们有 $\text{rank}(\alpha A + (1 - \alpha)B) \leq \alpha \cdot \text{rank} A + (1 - \alpha) \text{rank} B$。

提示 找到 $A, B$ 使得 $m = n = 2$，$\text{rank} A = \text{rank} B = 1$。

79. 当 $Z \in \mathbb{R}^{m \times n}$ 的奇异分解可以写成 $Z = UDV^T$ 时，我们证明给定 $Z = UDV^T$，使 $\|Z - M\|_F$ 最小化且秩至多为 $r$ 的矩阵 $M$ 是 $UD_rV^T$（Eckart-Young 定理），其中 $D_r$ 是对角矩阵 $D$，满足 $d_{r+1} = \cdots = d_n = 0$。我们假设 $Z$ 的秩为 $m$。

- (a) 如果 $M$ 的秩为 $r$，使用矩阵 $Q \in \mathbb{R}^{m \times r}$（$Q^T Q = I_r$，$m \geq r$），我们可以将其写为 $M = QA$。事实上，如果秩为 $r$，我们可以取 $Q$ 的列 $Q_j$（$j = 1, \ldots, r$）作为基，这意味着 $M$ 的第 $j$ 列可以写成 $\sum_{i=1}^r Q_i a_{i,j}$。证明最优的 $A = (a_{i,j})$ 可以使用矩阵 $Q$ 写成 $Q^T Z$。

提示 如果我们对 $\frac{1}{2}\|Z - QA\|_F^2 = \frac{1}{2} \sum_i \sum_j (z_{ij} - \sum_k q_{ik} a_{kj})^2$ 关于 $A$ 的元素 $a_{p,q}$ 求导，我们得到 $-\sum_{i=1}^m (z_{i,q} - \sum_{k=1}^r q_{i,k} a_{k,q}) q_{i,p}$，这是 $-Q^T(Z - QA)$ 的 $(p, q)$ 元素。

- (b) 令 $\Sigma := ZZ^T$。证明 $\|Z - M\|_F^2 = \|Z^T(I - QQ^T)\|_F^2 = \text{trace} \Sigma - \text{trace}(Q^T \Sigma Q)$，这意味着最小化 $\|Z - M\|_F^2$ 简化为寻找使 $\text{trace}(Q^T \Sigma Q)$ 最大化的 $Q$。

提示 $\|Z^T(I - QQ^T)\|_F^2 = \text{trace}((I - QQ^T)\Sigma(I - QQ^T))$ 可以从练习 6.4(a) 推导出来，并根据练习 6.4(b) 变为 $\text{trace}((I - QQ^T)^2\Sigma)$。

1 如果 $m \geq n$，那么 $U \in \mathbb{R}^{m \times n}$，$D \in \mathbb{R}^{n \times n}$，$V \in \mathbb{R}^{n \times n}$；如果 $m \leq n$，那么 $U \in \mathbb{R}^{m \times m}$，$D \in \mathbb{R}^{m \times m}$，$V \in \mathbb{R}^{n \times m}$。

- (c) 证明 (b) 进一步简化为寻找使 $\text{trace}(R^T D^2 R)$ 最大化的正交矩阵 $R \in \mathbb{R}^{m \times r}$。
*提示* 证明 $Q^T \Sigma Q = Q^T U D^2 U^T Q$ 并且
$$Q \text{正交} \iff R := U^T Q \text{正交}$$

- (d) 令 $H = R R^T$，$h_{i,i}$（$i = 1, \dots, m$）为对角元素。通过证明以下陈述，证明 $h_{1,1} = \dots = h_{r,r} = 1$，$h_{r+1,r+1} = \dots = h_{m,m} = 0$ 是最优解。
    - i. $\sum_{i=1}^m h_{i,i} = r$
    - ii. $\text{trace } H = r$
    - iii. $0 \le h_{i,i} \le 1$
    - iv. $\text{trace}(R^T D^2 R) = \sum_{i=1}^m h_{i,i} d_i^2$
    *提示* 因为 $R$ 通过添加列变成方阵正交矩阵，对于方阵，行和列的平方和都是一。

- (e) 证明 (d) 的解可以使用任意正交矩阵 $R_r \in \mathbb{R}^{r \times r}$ 写成 $R = \begin{bmatrix} R_r \ O \end{bmatrix} \in \mathbb{R}^{m \times r}$，其中 $O \in \mathbb{R}^{r \times (m-r)}$ 是零矩阵。

- (f) 令 $U_+$ 是将 $U$ 除前 $r$ 列外的所有列替换为零的矩阵。证明 $U_+$ 是对应于 (e) 的 $Q$，并且 $M = Q Q^T Z = U_+ U_+^T Z = U D_r V^T$。
*提示* 对于 $U = [U_+ \ U_-]$，$U_+ \in \mathbb{R}^{m \times r}$，$U_- \in \mathbb{R}^{m \times (m-r)}$，$Q \in \mathbb{R}^{m \times r}$，我们有 $\begin{bmatrix} R_r \ O \end{bmatrix} = \begin{bmatrix} U_+^T \ U_-^T \end{bmatrix} Q$，由此我们推导出 $Q = U_+ R_r$。

80. 基于练习 6.4，我们构建一个函数 `svd_r` 来用秩 $r$ 近似矩阵 $z$。填空。
*提示* 在乘法前转置 `vh`。

```python
def svd_r(z, r):
    u, s, vh = np.linalg.svd(z)
    sigma = np.zeros((z.shape[0], z.shape[1]))
    for i in range(r):
        sigma[i, i] = s[i]
    tt = np.dot(np.dot(u, sigma), vh)
    return tt
```

对于下面的程序，通过改变 $p$ 和 $\lambda$ 的值，获得三张图像。

### 7.1 主成分分析 (1)：SCoTLASS

在下文中，我们假设矩阵 $X = (x_{i,j}) \in \mathbb{R}^{N \times p}$ 已经中心化：我们从每一列中减去算术平均值，使得每列的平均值为零 $\sum_{i=1}^N x_{i,j} = 0 \ (j = 1, \dots, p)$。
令 $v_1$ 为在 $\|v\| = 1$ 的条件下，使下式最大化的 $v \in \mathbb{R}^p$：
$$\|Xv\|^2 . \tag{7.1}$$
令 $v_2$ 为在 $\|v\| = 1$ 且与 $v_1$ 正交的条件下，使 (7.1) 最大化的 $v \in \mathbb{R}^p$，依此类推。通过这种方式，寻找标准正交系 $V = [v_1, \dots, v_p]$ 的过程被称为主成分分析（PCA）。我们稍后考虑 $v_1, \dots, v_p$ 正交的约束条件，首先在 $\|v\| = 1$ 的条件下寻找使 $\|Xv\|^2$ 最大化的 $v$。对于每个 $j = 1, \dots, p$，因为这个 $v_j$ 最大化了

```python
m = 100; n = 80; z = np.random.normal(size=m*n).reshape(m, -1)
F_norm = list()
for r in range(n):
    m = svd_r(z, r)
    F_norm.append(np.linalg.norm(z-m, ord="fro") ** 2)
print(np.array(F_norm).shape)
plt.plot(list(range(n)), F_norm)
plt.xlabel("rank")
plt.ylabel("Frobenius_Norm")
plt.show()
```

81. 以下代码是获取与 lion.jpg 具有相同低秩的另一个图像文件的过程。通常，在 *JPG* 格式中，每个像素具有 256 级灰度信息。它包含关于蓝、红、绿三种颜色的信息。例如，如果我们有 480 × 360 像素的垂直和水平尺寸，那么 480 × 360 × 3 的每个像素将持有 256 个值中的一个。在下面的代码中，秩 *r* = 2, 5, 10, 20, 50, 100。这次，我们对红、绿、蓝三色进行低秩近似（图 6.2）。需要预先在当前文件夹下创建一个名为 /compressed 的文件夹。

```python
from PIL import Image
image = np.array(Image.open("lion.jpg"))
rank_seq = [2, 5, 10, 20, 50, 100]
mat = np.zeros((image.shape[0], image.shape[1], 3))
fig = plt.figure(figsize=(40, 35)); k = 1
for j in rank_seq:
    for i in range(3): mat[:, :, i] = svd_r(image[:, :, i], j)
    Image.fromarray(np.uint8(mat)).save(
        "compressed/lion_compressed_mat_rank_%d.jpg" % j)
    Im = Image.open("compressed/lion_compressed_mat_rank_%d.jpg" % j)
    fig.add_subplot(3, 2, k)
    imshow(Im)
    k = k + 1
```

82. 假设我们仅观测到矩阵 $Z \in \mathbb{R}^{m \times n}$ 中 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 位置上的值。从 $z_{i,j}$ $((i, j) \in \Omega)$ 出发，我们寻找一个秩为 $r$ 的矩阵 $M$，使得矩阵 $M$ 和 $Z$ 之间差的 Frobenius 范数最小。在以下过程中，mask 是一个矩阵，在观测位置为 1，在未观测位置为 0（在 1 - mask 中，值 1 和 0 被反转）。在内层循环中，秩被近似为 $r$，并且未观测值被预测十次。在外层循环中，为了防止陷入局部解，初始值被改变并执行五次，以找到使差的 Frobenius 范数最小的解。填空并执行该过程。

```python
def mat_r(z, mask, r):
    min = np.inf
    m = z.shape[0]; n = z.shape[1]
    for j in range(5):
        guess = np.random.normal(size=m*n).reshape(m, -1)
        for i in range(10):
            guess = svd_r(mask * z + (1 - mask) * guess, r)
            value = np.linalg.norm(mask * (z - guess), ord="fro")
            if value < min: min_mat = ## Blank(1) ##; min = ## Blank(2) ##
    return min_mat
```

```python
1  image = np.array(Image.open("lion.jpg"))
2  m = image.shape[0]; n = image.shape[1]
3  mask = np.random.binomial(1, 0.5, size=m*n).reshape(m, -1)
4  rank_seq = [2, 5, 10, 20, 50, 100]
5  fig = plt.figure(figsize=(40, 35)); k = 1
6  mat = np.zeros((image.shape[0], image.shape[1], 3))
7  for j in rank_seq:
8      for i in range(3): mat[:, :, i] = mat_r(image[:, :, i], mask, j)
9          Image.fromarray(np.uint8(mat)).save(
10             "compressed/lion2_compressed_mat_rank_%d.jpg" % j)
11     Im = Image.open("compressed/lion2_compressed_mat_rank_%d.jpg" % j)
12     fig.add_subplot(3, 2, k)
13     imshow(Im)
14     k = k + 1
```

在下文中，当 $Z$ 的奇异值为 $d_1, \dots, d_n$ 时，我们将和 $\sum_{i=1}^n d_i(Z)$ 视为核范数，并记为 $\|Z\|_*$。此外，我们将最大值 $\max\{d_1, \dots, d_n\}$ 视为谱范数，并记为 $\|Z\|^*$。

83. 证明以下关于范数的命题。

(a) 矩阵范数是凸的。
(b) 对偶范数满足范数的定义。
(c) 核范数是谱范数的对偶。

84. 对于大小相同的矩阵 $A$ 和 $B$，证明 $\|A\|_* \|B\|^* \geq \langle A, B \rangle$，并推导出等式成立的条件。

85. 推导核范数 $\|\cdot\|_*$ 在矩阵 $M$ 处的次导数。

86. 对于 $Z \in \mathbb{R}^{m \times n}$，$\Omega \subseteq \{(i, j) \mid i = 1, \dots, m, \; j = 1, \dots, n\}$，$\lambda > 0$，我们希望找到使下式最小的 $M \in \mathbb{R}^{m \times n}$：

$$L := \frac{1}{2} \sum_{(i,j) \in \Omega} (z_{i,j} - m_{i,j})^2 + \lambda \|M\|_* \quad (\text{cf.}(6.11)). \quad (6.15)$$

假设我们仅在位置 $\Omega \subseteq \{1, \dots, m\} \times \{1, \dots, n\}$ 上有观测值 $Z \in \mathbb{R}^{m \times n}$，并且我们对 $M = (m_{i,j})$ 取 (6.11) 的次导数，得到以下方程：

$$[\Omega, M - Z, 0] + \lambda \left( \sum_{i=1}^r u_i v_i^T + \sum_{k=r+1}^n d_k \tilde{u}_k \tilde{v}_k^T \right) = 0. \quad (6.16)$$

Mazumder 等人 (2010)[19] 表明，从任意初始值 $M_0$ 开始，并通过下式更新 $M_t$：

$$M_{t+1} \leftarrow S_{\lambda}([\Omega, Z, M_t]) \quad (6.17)$$

直到收敛，(6.17) 中 $M$ 的两边会重合。证明这个矩阵 $M$ 满足 (6.16)，其中 $S_{\lambda}(W)$ 表示一个矩阵，其奇异值 $d_i$ ($i = 1, \dots, n$) 在 $d_i \geq \lambda$ 时被替换为 $d_i - \lambda$，否则为零。

提示 对 $[\Omega, Z, M]$ 进行奇异值分解，并从奇异值 $d_k$ 中减去 $\min\{\lambda, d_k\}$，使得得到的奇异值为非负。如果我们设 $M_{t+1} = M_t = M$，那么我们得到 (6.16)。

87. 我们构建函数 `soft_svd`，给定 $Z = U D V^T$，返回 $Z' = U D' V^T$，其中 $D$ 和 $D'$ 是对角矩阵，其对角线元素分别为 $d_k$ 和 $d'_k := \max\{d_k - \lambda, 0\}, k = 1, \dots n$。填空。

```python
def soft_svd(lambd, z):
    u, s, vh = np.linalg.svd(z)
    sigma = np.zeros((z.shape[0], z.shape[1]))
    for i in range(r):
        sigma[i, i] = s[i]
    return np.dot(np.dot(u, sigma), vh)
```

```python
def mat_lasso(lambd, z, mask):
    m = z.shape[0]; n = z.shape[1]
    guess = np.random.normal(size=m*n).reshape(m, -1)
    for i in range(20):
        guess = soft_svd(lambd, mask * z + (1-mask) * guess)
    return guess
```

```python
image = np.array(Image.open("lion.jpg"))
m = image[:, :, 1].shape[0]; n = image[:, :, 1].shape[1]
p = 0.5; lambd = 0.5
mat = np.zeros((m, n, 3))
mask = np.random.binomial(1, p, size=m*n).reshape(-1, n)
for i in range(3):
    mat[:, :, i] = mat_lasso(lambd, image[:, :, i], mask)
Image.fromarray(np.uint8(mat)).save("compressed/lion3_compressed_mat_soft.jpg")
i = Image.open("compressed/lion3_compressed_mat_soft.jpg")
imshow(i)
```

# 第 7 章
多元分析

在本章中，我们考虑多元分析问题中的稀疏估计，例如主成分分析和聚类。主成分分析有两种等价的定义：寻找最大化方差的正交向量，以及寻找在降维时最小化重构误差的向量。本章首先介绍主成分分析的稀疏估计方法，其中 SCoTLASS 和 SPCA 很受欢迎。在每种情况下，目的都是找到具有少量非零分量的主成分向量。另一方面，引入稀疏估计对于聚类中的变量选择至关重要。特别是，我们考虑 K-means 和凸聚类问题。后者的优势在于它成为一个凸优化问题，因此不会陷入局部最优解。

$\|Xv_j\|^2 - \mu(\|v_j\|^2 - 1)$，

若对 $v_j$ 求导，我们得到

$X^T X v_j - \mu_j v_j = 0$

更精确地说，使用基于 $X$ 的样本协方差 $\Sigma := \frac{1}{N} X^T X$ 和 $\lambda_j := \frac{\mu_j}{N}$，我们可以表示为

$\Sigma v_j = \lambda_j v_j$ . (7.2)

我们注意到，每一列 $V$ 都是特征空间 $\Sigma$ 的一个基。如果某些 $\lambda_1 \ge \cdots \ge \lambda_p$ 的值存在冲突，我们选择特征向量使其正交。因为 $\Sigma$ 是非负定的，具有不同特征值的特征向量是正交的。如果所有特征值都不同，即 $\lambda_1 > \cdots > \lambda_p$，那么 $v_1, \dots, v_p$ 是正交的。

实际上，我们只使用前 $m$ 个（$1 \le m \le p$）而不是全部的 $v_1, \dots, v_p$。如果我们将 $X$ 的每一行投影到 $V_m := [v_1, \dots, v_m] \in \mathbb{R}^{p \times m}$，我们得到 $Z := X V_m \in \mathbb{R}^{N \times m}$。我们将 $p$ 维信息投影到 $m$ 个主成分 $v_1, \dots, v_m$ 的空间，以用 $m$ 维的 $Z$ 近似 $p$ 维空间 $X$。PCA 就是用于这种压缩的线性映射。

尽管有几种用于 PCA 稀疏估计的方法，但我们首先考虑限制 PCA 中零元素的数量。

当我们寻找使 $\|Xv\|_2$ 最大化的 $v \in \mathbb{R}^p$（其中 $\|v\|_2 = 1$）时，如果我们限制 $v$ 中非零元素的数量 $\|v\|_0$，那么在 $\|v\|_0 \le t$ 和 $\|v\|_2 = 1$（对于某个整数 $t$）的约束下，最大化

$v^T X^T X v - \lambda \|v\|_0$

的公式不是凸的。另一方面，当我们希望添加约束 $\|v\|_1 \le t$（$t > 0$）时，在 $\|v\|_2 = 1$ 的约束下，最大化

$v^T X^T X v - \lambda \|v\|_1$ (7.3)

的公式也不是凸的。

对于 $u \in \mathbb{R}^N$，在 $\|u\|_2 = \|v\|_2 = 1$ 的约束下，最大化

$u^T X v - \lambda \|v\|_1$ (7.4)

的公式被提出（SCoTLASS）[15]（简化分量技术—Lasso）。在 (7.4) 中获得的最优 $v$ 也在 (7.3) 中被优化。事实上，对 $u$ 求导，由 $Xv - \mu u = 0$ 和 $\|u\| = 1$，我们得到 $u = \frac{Xv}{\|Xv\|_2}$。如果将其代入 (7.5)，我们得到

$$-\|Xv\|_2 + \lambda\|v\|_1 + \frac{\delta}{2}(v^T v - 1) .$$

尽管 (7.5) 在分别对 $u$ 和 $v$ 求两次导时取正值，但它关于 $(u, v)$ 不是凸的。

**示例 60** 当 $N = p = 1$，$X > \sqrt{\mu\delta}$ 时，它不是凸的。事实上，因为 $L$ 是 $u$ 和 $v$ 的二元函数，我们有

$$\nabla^2 L = \begin{bmatrix} \frac{\partial^2 L}{\partial u^2} & \frac{\partial^2 L}{\partial u \partial v} \\ \frac{\partial^2 L}{\partial u \partial v} & \frac{\partial^2 L}{\partial v^2} \end{bmatrix} = \begin{bmatrix} \mu & -X \\ -X & \delta \end{bmatrix} .$$

如果行列式 $\mu\delta - X^2$ 为负，则 $\nabla^2 L$ 包含一个负特征值。

因此，如果 $\alpha \mapsto f(\alpha, \beta)$ 和 $\beta \mapsto f(\alpha, \beta)$ 分别关于 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^n$ 是凸的，那么我们称 $f : \mathbb{R}^m \times \mathbb{R}^n \to \mathbb{R}$ 是双凸的。一般来说，凸性并不意味着双凸性。

我们转换 (7.4) 的原因是，我们可以有效地获得 (7.3) 的解：选择一个任意的 $v \in \mathbb{R}^p$，使得 $\|v\|_2 = 1$。重复更新 $u \in \mathbb{R}^N$ 和 $v \in \mathbb{R}^p$：

- 1. $u \leftarrow \frac{Xv}{\|Xv\|_2}$
- 2. $v \leftarrow \frac{S_{\lambda}(X^T u)}{\|S_{\lambda}(X^T u)\|_2}$

直到 $u$ 和 $v$ 的值收敛，其中 $S_{\lambda}(z)$ 是第 1 章中引入的函数 $S_{\lambda}(\cdot)$，它应用于 $z = [z_1, \cdots, z_p] \in \mathbb{R}^p$ 的每个元素，其中 $v = \frac{S_{\lambda}(X^T u)}{\|S_{\lambda}(X^T u)\|_2}$ 和 $u = \frac{Xv}{\|Xv\|_2}$ 是从 $\frac{\partial L}{\partial u} = \frac{\partial L}{\partial v} = 0$ 得到的。

事实上，如果我们取 $\|v\|_1$ 的次导数，对于 $j = 1, \dots, p$，当 $v_j > 0$、$v_j < 0$ 和 $v_j = 0$ 时，我们分别得到 $1$、$-1$ 和 $[-1, 1]$，这意味着

$$\begin{cases} (X^T u \text{ 的第 } j \text{ 列}) - \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) > \lambda \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda + \delta v_j = 0, & (X^T u \text{ 的第 } j \text{ 列}) < -\lambda \\ (X^T u \text{ 的第 } j \text{ 列}) + \lambda[-1, 1] \ni 0, & -\lambda \leq (X^T u \text{ 的第 } j \text{ 列}) \leq \lambda \end{cases}$$

即 $\delta v = -S_{\lambda}(X^T u)$。

一般来说，当 $\Psi : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}$ 满足

$$\begin{cases} f(\beta) \leq \Psi(\beta, \theta), & \theta \in \mathbb{R}^p \\ f(\beta) = \Psi(\beta, \beta) \end{cases}$$ (7.6)

对于 $f : \mathbb{R}^p \to \mathbb{R}$，我们称 $\Psi$ 在点 $\beta \in \mathbb{R}^p$ 处优控 $f$。

当 $\Psi$ 优控 $f$ 时，如果我们任意选择 $\beta^0 \in \mathbb{R}^p$ 并通过递推公式生成 $\beta^1, \beta^2, \dots$

$$\beta^{t+1} = \arg \min_{\beta \in \mathbb{R}^p} \Psi(\beta, \beta^t),$$

我们有

$$f(\beta^t) = \Psi(\beta^t, \beta^t) \geq \Psi(\beta^{t+1}, \beta^t) \geq f(\beta^{t+1}).$$

在 SCoTLASS 中，对于

$$f(v) := -\|Xv\|_2 + \lambda\|v\|_1$$

$$\Psi(v, v') := -\frac{(Xv)^T(Xv')}{\|Xv'\|_2} + \lambda\|v\|_1,$$

$\Psi$ 在 $v$ 处优控 $f$。事实上，我们通过 Schwartz 不等式验证 (7.6)。

在任意给出 $v^0$ 后，如果通过以下方式生成 $v^0, v^1, \dots$

$$v^{t+1} := \arg \max_{\|v\|_2=1} \Psi(v, v^t),$$

那么每个值表示当时的 $\frac{S_\lambda(X^Tu)}{\|S_\lambda(X^Tu)\|_2}$，并且它是单调递减的。

例如，我们可以如下构建 SCoTLASS 函数：

```python
import copy as c
```

```python
def soft_th(lambd, x):
    return np.sign(x) * np.maximum(np.abs(x) - lambd, 0)
```

```python
def SCoTLASS(lambd, X):
    p = X.shape[1]
    v = np.random.normal(size=p); v = v / np.linalg.norm(v, 2)
    for k in range(200):
        u = np.dot(X, v); u = u / np.linalg.norm(u, 2); v = np.dot(X.T, u)
        v = soft_th(lambd, v); size = np.linalg.norm(v, 2)
        if size > 0: v = v / size
        else: break
    if np.linalg.norm(v, 2) == 0: print("All the elements of v becomes zero.")
    return v
```

**示例 61** 由于非凸性，即使 $\lambda$ 增加，$\|Xv\|_2$ 也可能不是单调递减的，尽管 $v$ 中零的数量随着 $\lambda$ 的增加而减少。我们在图 7.1 中展示了下面代码的执行结果。

```python
# Data Generation
n = 100; p = 50
X = np.random.normal(size=n*p).reshape(n, -1); lambd_seq = np.arange(0, 11) / 10
m = 5; SS = np.zeros((m, 11)); TT = np.zeros((m, 11))
for j in range(m):
    S = list(); T = list()
    for lambd in lambd_seq:
        v = SCoTLASS(lambd, X)
        S.append(sum(np.sign(v**2))); T.append(np.linalg.norm(np.dot(X, v), 2))
    SS[j, :] = S; TT[j, :] = T
```

```python
# Graph
fig = plt.figure(figsize=(10, 5))
# # of Nonzero Vectors
plt.subplot(1, 2, 1)
plt.xticks(lambd_seq)
plt.xlabel(r"$\lambda$"); plt.ylabel("# Nonzero Vectors")
for j in range(m):
    plt.plot(lambd_seq, SS[j, :], color=cycle[j], linestyle="-", label="%d times" % (j+1))
plt.legend(loc="lower left")
# Variance Sum
plt.subplot(1, 2, 2)
plt.xticks(lambd_seq)
plt.xlabel(r"$\lambda$"); plt.ylabel("Variance Sum")
for j in range(m):
    plt.plot(lambd_seq, TT[j, :], color=cycle[j], linestyle="-", label="%d times" % (j+1))
plt.legend(loc="lower left")
plt.tight_layout()  # Avoid Overlap
```

为了处理不仅第一个主成分而且多个成分，SCoTLASS 中进行了以下公式化。我们公式化在

$\|v_k\|_2 \leq 1$, $\|v_k\|_1 \leq c$, $\|u_k\|_2 \leq 1$, $u_k^T u_j = 0$, $(j = 1, \dots, k-1)$

的约束下，对于 $k = 1, \dots, m$，给定 $c > 0$，最大化

$u_k^T X v_k$

。事实上，如果我们在上游特征向量设置中包含稀疏性，则无法保证它与下游特征向量正交。当 $v_k$ 固定时，$u_k$ 由下式给出

$u_k := \frac{P_{k-1}^{\perp} X v_k}{\|P_{k-1}^{\perp} X v_k\|_2}$

![](img/b3e5497dae0cef2e187245150cf9b652_226_0.png)

图 7.1 示例 61 的执行过程。随着 $\lambda$ 的变化，非零向量的数量和方差之和单调递减。如果改变初始值并执行，这些值每次都会不同。随着 $\lambda$ 值的增大，这种趋势变得更加显著。

对于 $P_{k-1}^{\perp} := I - \sum_{i=1}^{k-1} u_i u_i^T$，事实上，给定 $u_1, \dots, u_{k-1}$，我们有

$$u_j^T P_{k-1}^{\perp} X v_k = u_j^T (I - \sum_{i=1}^{k-1} u_i u_i^T) X v_k = 0 \quad (j = 1, \dots, k-1).$$

最大化 $L = u_k^T X v_k - \mu (u_k^T u_k - 1) - \lambda (\sum_{j=1}^{k-1} u_j u_j^T)^2$ 的 $u_k$ 由 (7.7) 给出。与 $m=1$ 的情况相比，从 (7.7) 可以看出，区别仅在于乘以了 $P_{k-1}^{\perp}$，其中当 $k=1$ 时，$P_{k-1}^{\perp}$ 是单位矩阵。

### 7.2 主成分分析 (2)：SPCA

如果 $m=p$，则 $V$ 是非奇异的，这意味着 $X$ 可以通过 $ZV^{-1} = ZV^T = X$ 从 $Z = XV$ 恢复。然而，一般来说，由于 $XV_m V_m^T \neq X$，$XV_m V_m^T$ 和 $X$ 并不重合。因为每个样本 $x_i \in \mathbb{R}^p$（$X$ 中的第 $i$ 个行向量）被转换为 $x_i V_m$，当我们恢复时得到 $x_i V_m V_m^T$，其差异为 $x_i (I - V_m V_m^T) \in \mathbb{R}^p$。我们定义重构误差为

$$\sum_{i=1}^N \|x_i (I - V_m V_m^T)\|^2 = \sum_{i=1}^N x_i (I - V_m V_m^T)^2 x_i^T = \sum_{i=1}^N x_i (I - V_m V_m^T) x_i^T. \quad (7.8)$$

那么，给定 $X$，当

$$\sum_{i=1}^{N} x_i V_m V_m^T x_i^T = \text{trace}(X V_m V_m^T X^T) = \text{trace}(V_m^T X^T X V_m)$$
$$= \sum_{j=1}^{m} v_j^T X^T X v_j = \sum_{j=1}^{m} \|X v_j\|^2 \quad (7.9)$$

被最大化时，(7.8) 被最小化。因此，PCA 可以被视为寻找最小化重构误差的 $v_1, \dots, v_m$。事实上，在 $\|v_1\|^2 = \dots = \|v_m\|^2 = 1$ 的约束下最大化 (7.9) 等价于最大化

$$\sum_{j=1}^{m} \|X v_j\|^2 - \sum_{j=1}^{m} \lambda_j (\|v_j\|^2 - 1).$$

如果我们对 $v_j$ 求导，就得到 (7.2)。

SPCA（稀疏主成分分析）[32] 是 PCA 的另一种表述，不同于上一节介绍的 SCoTLASS。注意，最小化

$$\min_{u, v \in \mathbb{R}^p, \|u\|_2=1} \left\{ \frac{1}{N} \sum_{i=1}^{N} \|x_i - x_i v u^T\|_2^2 + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2^2 \right\} \quad (7.10)$$

的问题对于 $u, v$ 是双凸的，其中 $x_i$ 是 $X$ 的第 $i$ 个行向量。事实上，如果我们考虑约束 $\|u\|_2 = 1$，我们可以将 (7.10) 表述为

$$L := \frac{1}{N} \sum_{i=1}^{N} x_i x_i^T - \frac{2}{N} \sum_{i=1}^{N} x_i v u^T x_i^T + \frac{1}{N} \sum_{i=1}^{N} x_i v v^T x_i^T + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2^2 + \mu (u^T u - 1).$$

我们观察到，如果我们对 $u_j$ 和 $v_k$ 求两次导，那么在排除 $\|v\|_1$ 项时，结果是非负的。

当我们在固定 $v$ 时对 $u$ 进行优化时，解为

$$u = \frac{X^T z}{\|X^T z\|_2}$$

其中 $z = (z_i)$ ($i = 1, \dots, N$)，$z_1 = x_1 v, \dots, z_N = x_N v$。事实上，如果我们对 $u_j$ 求 $L$ 的导数，对于 $j = 1, \dots, p$ 的导数值向量满足

$$-\frac{2}{N} \sum_{i=1}^{N} x_i v x_i^T + 2\mu u = 0.$$

当我们在固定 $u$ 时对 $v$ 进行优化时，可以应用弹性网的扩展算法。然而，该问题不是凸的（只是双凸的），我们需要多次执行，改变初始值以获得接近最优的解。

如果我们对 (7.10) 关于 $v_k$ 取次导数，并且 $u$ 固定，那么当缺少约束 $\|v\|^2 = 1$ 时，我们有

$$\begin{cases} -\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} u_j x_{i,k} (r_{i,j,k} - u_j x_{i,k} v_k) + \lambda_1, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j < -\lambda_1 \\ -\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} u_j x_{i,k} (r_{i,j,k} - u_j x_{i,k} v_k) - \lambda_1, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j > \lambda_1 \\ 0, & \frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{k-1} r_{i,j} x_{i,k} u_j < \lambda_1 \end{cases}$$

其中 $r_{i,j,k} = x_{i,j} - u_j \sum_{h \neq k} x_{i,h} v_h$。因此，$v_k$ 是满足 $\|v\|_2 = 1$ 的归一化约束，即

$$v_k = \frac{S_\lambda \left( \frac{1}{N} \sum_{i=1}^{N} x_{i,k} \sum_{j=1}^{k-1} r_{i,j,k} u_j \right)}{\sqrt{\sum_{h=1}^{p} S_\lambda \left( \frac{1}{N} \sum_{i=1}^{N} x_{i,h} \sum_{j=1}^{k-1} r_{i,j,h} u_j \right)^2}} \quad (k=1, \dots, p).$$

**示例 62** 我们在 Python 中构建 SPCA 过程。我们多次改变初始值并分别执行。由于非凸性，我们观察到当增加 $\lambda$ 值时，非零变量的集合并非单调增长。通过重复该过程，我们观察向量 $v$ 的每个元素如何随迭代次数变化（图 7.2）。

![](img/b3e5497dae0cef2e187245150cf9b652_228_0.png)

图 7.2 示例 62 的执行过程。我们观察了 $\lambda = 0.00001$（左）和 $\lambda = 0.001$（右）时 $v$ 的变化。

```python
# Data Generation
n = 100; p = 5; x = np.random.normal(size=n*p).reshape(-1, p)
lambd_seq = np.arange(0, 11) / 10
lambd = [0.00001, 0.001]; m = 100; g = np.zeros((m, p))
# Graph Display
g_max = np.max(g); g_min = np.min(g)
fig = plt.figure(figsize=(10, 5))
cycle = plt.rcParams["axes.prop_cycle"].by_key()["color"]
```

```python
# lambda = 0.00001
# Computation of u,v
for j in range(p): x[:, j] = x[:, j] - np.mean(x[:, j])
for j in range(p): x[:, j] = x[:, j] / np.sqrt(np.sum(np.square(x[:, j])))
r = [0] * n; v = np.random.normal(size=p)
for h in range(m):
    z = np.dot(x, v); u = np.dot(x.T, z)
    if np.sum(np.square(u)) > 0.00001: u = u / np.sqrt(np.sum(np.square(u)))
    for k in range(p):
        m1 = list(np.arange(k)); n1 = list(np.arange(k+1, p)); z = m1 + n1
        for i in range(n):
            r[i] = np.sum(u * x[i, :]) - np.sum(np.square(u)) * sum(x[i, z] * v[z])
        S = np.sum(np.dot(x[:, k], r)) / n
        v[k] = soft_th(lambd[0], S)
    if np.sum(np.square(v)) > 0.00001: v = v / np.sqrt(np.sum(np.square(v)))
    g[h, :] = v
# Making a graph
plt.subplot(1, 2, 1)
plt.title(r"$\lambda = 0.00001$")
plt.xlabel("# repetitions"); plt.ylabel("Elements of $v$")
for j in range(p):
    plt.plot(range(1, m+1), g[:, j], color=cycle[j])
```

```python
# lambda = 0.001
# Computation of u,v
for j in range(p): x[:, j] = x[:, j] - np.mean(x[:, j])
for j in range(p): x[:, j] = x[:, j] / np.sqrt(np.sum(np.square(x[:, j])))
r = [0] * n; v = np.random.normal(size=p)
for h in range(m):
    z = np.dot(x, v); u = np.dot(x.T, z)
    if np.sum(np.square(u)) > 0.00001: u = u / np.sqrt(np.sum(np.square(u)))
    for k in range(p):
        m1 = list(np.arange(k)); n1 = list(np.arange(k+1, p)); z = m1 + n1
        for i in range(n):
            r[i] = np.sum(u * x[i, :]) - np.sum(np.square(u)) * sum(x[i, z] * v[z])
        S = np.sum(np.dot(x[:, k], r)) / n
        v[k] = soft_th(lambd[1], S)
    if np.sum(np.square(v)) > 0.00001: v = v / np.sqrt(np.sum(np.square(v)))
    g[h, :] = v
# Making a graph
plt.subplot(1, 2, 2)
plt.title(r"$\lambda = 0.001$")
plt.xlabel("# repetitions"); plt.ylabel("Elements of $v$")
for j in range(p):
    plt.plot(range(1, m+1), g[:, j], color=cycle[j])
plt.tight_layout()  # Avoid Overlap
```

当我们考虑不仅对第一个元素，而且对直到第 $m$ 个元素的稀疏 PCA 时，我们最小化

$$L := \frac{1}{N} \sum_{i=1}^N \|x_i - x_i V_m U_m^T\|_2^2 + \lambda_1 \sum_{j=1}^m \|v_j\|_1 + \lambda_2 \sum_{j=1}^m \|v_j\|_2 + \mu \sum_{j=1}^m (u_j^T u_j - 1)$$

与 SCoTLASS 相比，不包含正交性条件 $u_j^T u_k = 0$ ($j = 1, \dots, k - 1$)。此外，该表述在最小化重构误差 (7.8) 时考虑了稀疏性。

然而，SCoTLASS 和 SPCA 的表述不是凸的，而仅仅是双凸的。SCoTLASS 声称目标函数随迭代次数减少，而 SPCA 声称其优点，并且弹性网算法可用于这两个更新公式中的任何一个。

### 7.3 $K$-均值聚类

我们考虑从数据 $x_1, \dots, x_N \in \mathbb{R}^p$ 和正整数 $K$ 中寻找 $\{1, \dots, N\}$ 的不相交子集 $C_1, \dots, C_K$ 以最小化

$$\sum_{k=1}^K \sum_{i \in C_k} \|x_i - \bar{x}_k\|_2^2$$

的问题，这被称为 $K$-均值聚类，其中 $\bar{x}_k$ 是 $C_k$ 中数据的算术平均值。Witten-Tibshirani (2010) 在约束 $\|w\|_2 \le 1$，$\|w\|_1 \le s$，$w \ge 0$（所有元素非负）下，对于 $s > 0$，将最大化 $p$ 个元素的加权和 $\sum_{j=1}^p w_j a_j$ 表述为

$$a_j(C_1, \dots, C_K) := \frac{1}{N} \sum_{i=1}^N \sum_{i'=1}^N (x_{i,j} - x_{i',j})^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2$$

该问题旨在通过为 $j = 1, \dots, p$ 加权来移除不必要的变量，并使聚类的解释更容易。为了解决这个问题，他们提出了重复以下更新步骤 [31]。

1.  固定 $w_1, \dots, w_p$，找到最大化 $\sum_{j=1}^p w_j a_j(C_1, \dots, C_K)$ 的 $C_1, \dots, C_K$
2.  固定 $C_1, \dots, C_K$，找到最大化 $\sum_{j=1}^p w_j a_j(C_1, \dots, C_K)$ 的 $w_1, \dots, w_p$

(7.11) 中的第一项是常数，第二项可以写成

$$\frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2 = 2 \sum_{i \in C_k} (x_i - \bar{x}_k)^2;$$

因此，为了在权重 $w_1, \dots, w_p$ 固定时获得最优的 $C_1, \dots, C_N$，我们可以执行以下步骤。¹

```python
def kmeans(X, K, w):
    n = X.shape[0]; p = X.shape[1]
    y = np.random.choice(range(1, K+1), n, replace=True);
    center = np.zeros((K, p))
    for h in range(10):
        for k in range(K):
            if np.sum(y == (k+1)) == 0: center[k, :] = np.inf
            else:
                for j in range(p): center[k, j] = np.mean(X[np.where(y == (k+1)), j])
        for i in range(n):
            S_min = np.inf
            for k in range(K):
                if center[k, 1] == np.inf: break
                S = np.sum(np.square(X[i, :] - center[k, :]) * w)
                if S < S_min: S_min = S; y[i] = k + 1
    return y
```

**示例 63** 人工生成数据（$N = 1000$, $p = 2$），并对权重 $1 : 1$ 和 $1 : 100$ 执行函数 `k_means`（图 7.3）。

```python
# 数据生成
K = 10; p = 2; n = 1000; X = np.random.normal(size=(n, p))
w = [1, 1]; y = kmeans(X, K, w)
# 输出
plt.scatter(X[:, 0], X[:, 1], c=y)
plt.xticks(range(-3, 4)); plt.yticks(range(-3, 4))
plt.xlabel("$x$"); plt.ylabel("$y$")
```

比较它们，如果我们使第二个元素较大，那么我们倾向于获得水平方向的聚类。

给定 $C_1, \dots, C_K$，为了获得使 (7.11) 最大化的 $w_1, \dots, w_p$ 和具有非负元素的 $a \in \mathbb{R}^p$，只需在 $\|w\|_2 = 1$、$\|w\|_1 \le s$、$w \ge 0$ 的约束下，找到使内积 $\sum_{h=1}^p w_h a_h$ 最大化的 $w$ 值。

**命题 23** 设 $s > 0$ 且 $a \in \mathbb{R}^p$ 具有非负元素。那么，满足 $\|w\|_2 = 1$ 且 $\|w\|_1 \le s$ 并使 $w^T a$ 最大化的 $w$ 可以写成

224

7 多元分析

(a) 权重 1 : 1

(b) 权重 1 : 100

![](img/b3e5497dae0cef2e187245150cf9b652_232_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_232_1.png)

图 7.3 我们对权重 1 : 1（左）和 1 : 100（右）执行函数 k_means。对于右侧第二个元素权重较大的情况，由于惩罚更大，生成的聚类在水平方向上更长

$$w = \frac{S_{\lambda}(a)}{\|S_{\lambda}(a)\|_2}$$ (7.12)

其中 $\lambda \geq 0$ 为某个值。

证明见附录。

更具体地说，我们可以构建以下步骤 [31]。在函数 w_a 中，我们通过二分搜索获得这样的 $\lambda$。开始时，我们设置 $\lambda = \max_i a_i / 2$ 和 $\delta = \lambda / 2$。每次我们将 $\delta$ 除以 2，如果 $\|w\|_1 > s$，则将 $\delta$ 加到 $\lambda$ 上以使 $\|w\|$ 变小；而如果 $\|w\|_1 < s$，则从 $\lambda$ 中减去 $\delta$ 以使 $\|w\|$ 变大。

```python
def w_a(a, s):
    p = len(a); w = [1] * p; a = a / np.sqrt(sum(np.square(a)))
    if sum(a) < s: return a
    lambd = max(a) / 2; delta = lambd / 2
    for h in range(10):
        for j in range(p): w[j] = soft_th(lambd, a[j])
        ww = np.sqrt(sum(np.array(w) ** 2))
        if ww == 0: w = 0
        else: w = w / ww
        if np.sum(w) > s: lambd = lambd + delta
        else: lambd = lambd - delta
        delta = delta / 2
    return w
```

```python
def comp_a(X, y):
    n = X.shape[0]; p = X.shape[1]; a = np.zeros(p)
    for j in range(p):
        a[j] = 0
        for i in range(n):
            for h in range(n): a[j] = a[j] + np.square(X[i, j] - X[h, j]) / n
        for k in range(K):
            S = 0
            index = np.where(y == k)
            if len(index[0]) == 0: break
            for i in index[0]:
                for h in index: S = S + np.square(X[i, j] - X[h, j])
            a[j] = a[j] - S / len(index[0])
    return a
```

```python
def sparse_kmeans(X, K, s):
    p = X.shape[1]; w = [1] * p
    for h in range(10):
        y = kmeans(X, K, w)
        a = comp_a(X, y)
        w = w_a(a, s)
    return {'w': w, 'y': y}
```

示例 64 生成数据并执行函数 `sparse_k_means`，我们观察哪些变量在聚类中起关键作用。

```python
p = 10; n = 100; X = np.random.normal(size=(n, p))
sparse_kmeans(X, 5, 1.5)
```

```python
{'w': array([0.75581581, 0.,        0.,        0.64859975, 0.08978215,
       0.,        0.,        0.,        0.,        0.       ]),
 'y': array([1, 2, 4, 2, 4, 5, 2, 3, 2, 3, 4, 2, 1, 4, 3, 1, 2, 1, 1, 4, 2, 4,
       3, 4, 1, 2, 5, 3, 3, 3, 5, 3, 5, 3, 1, 1, 5, 2, 5, 5, 5, 4, 1, 5, 3, 2,
       4, 5, 1, 5, 3, 5, 2, 5, 2, 2, 5, 2, 1, 5, 2, 2, 2, 4, 2, 4, 1, 2,
       4, 3, 3, 4, 2, 4, 5, 2, 1, 2, 1, 4, 4, 1, 2, 2, 1, 1, 1, 3, 3, 3,
       3, 3, 1, 4, 1, 2, 1, 2, 2, 2, 2, 4])}
```

由于 $K$-means 聚类不是凸的，我们不能指望通过重复函数 `k_means`、`a_comp` 和 `w_a` 来获得最优解。然而，我们可以找到与聚类相关的变量。

### 7.4 凸聚类

给定数据 $x_1, \dots, x_N \in \mathbb{R}^p$，我们寻找 $u_1, \dots, u_N \in \mathbb{R}^p$ 以最小化

$$\frac{1}{2} \sum_{i=1}^N \|x_i - u_i\|^2 + \gamma \sum_{i<j} w_{i,j} \|u_i - u_j\|_2$$

其中 $\gamma > 0$，$w_{i,j}$ 是由 $x_i, x_j$ 确定的常数，例如 $\exp(-\|x_i - x_j\|_2^2)$。我们将这种聚类方法称为凸聚类。如果 $u_i = u_j$，我们认为索引为 $i, j$ 的样本属于同一个聚类 [7]。

为了通过 ADMM 求解，对于 $U \in \mathbb{R}^{N \times p}$、$V \in \mathbb{R}^{N \times N \times p}$、$\Lambda \in \mathbb{R}^{N \times N \times p}$ 和 $\nu > 0$，我们将扩展拉格朗日函数定义为

$$L_{\nu}(U, V, \Lambda) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \gamma \sum_{(i,j) \in E} w_{i,j} \|v_{i,j}\| + \sum_{(i,j) \in E} \langle \lambda_{i,j}, v_{i,j} - u_i + u_j \rangle + \frac{\nu}{2} \sum_{(i,j) \in E} \|v_{i,j} - u_i + u_j\|_2^2, \quad (7.13)$$

其中 $u_i \in \mathbb{R}^p$ ($i \in V$)，$v_{i,j}, \lambda_{i,j} \in \mathbb{R}^p$ ($(i,j) \in E$)，当顶点 $i, j$ 相连且 $j < k$ 时，我们记为 $(j,k)$，$V := \{1, \dots, N\}$ 是顶点集，$E$ 是 $\{(i,j) \mid i, j \in V, i < j\}$ 的子集（$w_{j,i} = w_{i,j}, v_{j,i} = v_{i,j}, \lambda_{j,i} = \lambda_{i,j}$）。

**命题 24** 假设边集 $E$ 是 $\{(i,j) \mid i < j, i, j \in V\}$，即所有顶点都相连。如果我们固定 $V, \Lambda$ 并记

$$y_i := x_i + \sum_{j:(i,j) \in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j:(j,i) \in E} (\lambda_{j,i} + \nu v_{j,i}), \quad (7.14)$$

那么当

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu}. \quad (7.15)$$

时，(7.13) 被最小化。

证明见附录。

当我们固定 $U, \Lambda$ 时，(7.13) 关于 $V$ 的最小化等价于

$$\frac{1}{2} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - (u_i - u_j) \right\|_2^2 + \frac{\gamma}{\nu} w_{i,j} \|v_{i,j}\|$$

关于 $v_{i,j} \in \mathbb{R}^p$ 的最小化。因此，如果我们将使

$$\sigma \Omega(v) + \frac{1}{2} \|u - v\|_2^2$$

最小化的 $v \in \mathbb{R}^p$ 记为 $\text{prox}_{\sigma \Omega}(u)$，其中 $\Omega : \mathbb{R}^p \to \mathbb{R}$，那么当

$$v_{i,j} = \text{prox}_{\sigma \|\cdot\|} \left( u_i - u_j - \frac{1}{\nu} \lambda_{i,j} \right), \quad (7.16)$$

时，(7.13) 关于 $V$ 被最小化，其中 $\sigma := \frac{\gamma w_{i,j}}{\nu}$。

最后，拉格朗日系数的更新如下：

$$\lambda_{i,j} = \lambda_{i,j} + \nu(v_{i,j} - u_i + u_j) \quad (7.17)$$

基于 (7.15)–(7.17)，我们为扩展拉格朗日函数 (7.13) 构建 ADMM 过程，其中我们设置样本的权重，使得距离大于 dd 为零。

```python
# 计算权重
def ww(x, mu=1, dd=0):
    n = x.shape[0]; w = np.zeros((n, n))
    for i in range(n):
        for j in range(n): w[i, j] = np.exp(-mu * sum(np.square(x[i, :] - x[j, :])))
    if dd > 0:
        for i in range(n):
            dis = list()
            for j in range(n): dis.append(np.sqrt(np.square(sum(x[i, :] - x[j, :]))))
            index = np.where(np.array(dis) > dd)[0]
            w[i, index] = 0
    return w
```

```python
# L2 近端算子（Group Lasso）
def prox(x, tau):
    if sum(np.square(x)) == 0: return x
    else:
        return np.maximum(np.array([0]), 1 - tau / np.sqrt(sum(np.square(x)))) * x
```

```python
# 更新 u
def update_u(v, lambd):
    u = np.zeros((n, d))
    z = 0; m = c.deepcopy(x)
    for i in range(n): z = z + m[i, :]
    y = c.deepcopy(x)
    for i in range(n):
        if i < n - 1:
            for j in range(i + 1, n): y[i, :] = y[i, :] + lambd[i, j, :] + nu * v[i, j, :]
        if 0 < i:
            for j in range(i - 1): y[i, :] = y[i, :] - lambd[j, i, :] - nu * v[j, i, :]
        u[i, :] = (y[i, :] + nu * z) / (n * nu + 1)
    return u
```

```python
# 更新 v
def update_v(u, lambd):
    v = np.zeros((n, n, d))
    for i in range(n - 1):
        for j in range(i + 1, n):
            v[i, j, :] = prox(u[i, :] - u[j, :] - lambd[i, j, :] / nu,
                              gamma * w[i, j] / nu)
    return v
```

### 7.4 凸聚类

```python
# Update lambda
def update_lambda(u, v, lambd):
    for i in range(n-1):
        for j in range(i + 1, n):
            lambd[i, j, :] = lambd[i, j, :] + nu * (v[i, j, :] - u[i, :] + u[j, :])
    return lambd
```

```python
# Repeat the max_iter times updates of u,v,lambd
def convex_cluster():
    v = np.random.normal(size=(n, n, d))
    lambd = np.random.normal(size=(n, n, d))
    for iter in range(max_iter):
        u = update_u(v, lambd)
        v = update_v(u, lambd)
        lambd = update_lambda(u, v, lambd)
    return {"u": u, "v": v}
```

示例65生成数据并执行聚类。输出如图7.4所示。固定 $\nu = 1$，并将 $\gamma$ 和 $\mathrm{dd}$ 的值分别设置为 $(1, 0.5)$ 和 $(10, 0.5)$。与 $K$-means 聚类相比，该方法在决定是否连接一对顶点时，无需实现簇内样本的最小簇内分布和最大簇间分布。

```python
# Data Generation
n = 50; d = 2; x = np.random.normal(size=(n, d))
# Convex Clustering
w = ww(x, 1, dd=0.5); gamma = 1  # gamma = 10
nu = 1; max_iter = 1000; v = convex_cluster()["v"]
# Adj Matrix
a = np.zeros((n, n))
for i in range(n-1):
    for j in range(i + 1, n):
        if np.sqrt(sum(np.square(v[i, j, :]))) < 1 / 10 ** 4:
            a[i, j] = 1; a[j, i] = 1
# Making a graph
k = 0; y = [0] * n
for i in range(n):
    if y[i] == 0:
        k = k + 1; y[i] = k
        if i < n - 1:
            for j in range(i+1, n):
                if a[i, j] == 1: y[j] = k
print(y)
plt.scatter(x=x[:, 0], y=x[:, 1], c=y)
plt.xticks(range(-3, 4)); plt.yticks(range(-3, 4))
plt.title(r"$\gamma = 10$, $\mathrm{dd} = 0.5$")
plt.xlabel("First"); plt.ylabel("Second")
```

即使给定簇大小，聚类结果也不会唯一确定，但簇大小会产生偏差。因此，我们使用参数 $\mathrm{dd}$ 来限制特定簇的大小。因此，该方法保证了凸性和计算效率，但考虑到调整工作和聚类标准，它并不总是最佳方法。

![](img/b3e5497dae0cef2e187245150cf9b652_237_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_237_1.png)

图 7.4 示例65的执行结果。我们分别对左图和右图执行了 $\gamma$ 和 $\mathrm{dd}$ 为 (1, 0.5) 和 (10, 0.5) 的凸聚类。与 $K$-means 聚类相比，凸聚类通常会构建包含距离较远样本的簇（左图）。

此外，关于我们在7.3节中考虑的稀疏 $K$-means 聚类，对于本节的凸聚类，提出了在(7.13)中惩罚额外变量的稀疏凸聚类。我们考虑以下方法作为稀疏凸聚类[30]。目的是移除聚类中不必要的变量，使其解释更容易，并节省计算。

令 $x^{(j)}, u^{(j)} \in \mathbb{R}^N$ ($j = 1, \ldots, p$) 为 $X, U \in \mathbb{R}^{N \times p}$ 的列向量。我们使用列向量重写(7.13)的第一项，并为不必要的变量添加惩罚项 $\sum_{j=1}^p r_j \|u^{(j)}\|_2$。对于 $U \in \mathbb{R}^{N \times p}, V \in \mathbb{R}^{N \times N \times p}$ 和 $\Lambda \in \mathbb{R}^{N \times N \times p}$，我们定义ADMM的扩展拉格朗日函数为

$$
L_{\nu}(U, V, \Lambda) := \frac{1}{2} \sum_{j=1}^p \|x^{(j)} - u^{(j)}\|_2^2 + \gamma_1 \sum_{(i,k) \in E} w_{i,k} \|v_{i,k}\| + \gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2 + \sum_{(i,k) \in E} \langle \lambda_{i,k}, v_{i,k} - u_i + u_k \rangle + \frac{\nu}{2} \sum_{(i,k) \in E} \|v_{i,k} - u_i + u_k\|_2^2
$$

(7.18)

其中 $r_j$ 是惩罚的权重，$u_1, \ldots, u_N$ 和 $u^{(1)}, \ldots, u^{(p)}$ 分别是 $U \in \mathbb{R}^{N \times p}$ 的行向量和列向量。

当 $V, \Lambda$ 固定时，关于 $U$ 的优化如下：

**命题 25** 给定 $V, \Lambda$，最小化(7.18)的 $u^{(j)}$ ($j = 1, \ldots, p$) 由最小化下式的 $u^{(j)}$ 给出：

$$
\frac{1}{2} \|G^{-1}y^{(j)} - Gu^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2
$$

其中 $y^{(1)}, \dots, y^{(p)} \in \mathbb{R}^N$ 是(7.14)中 $y_1, \dots, y_N \in \mathbb{R}^p$ 的列向量，且

$$
G := \sqrt{1 + N\nu} I_N - \frac{\sqrt{1 + N\nu} - 1}{N} E_N
$$

其中 $E_N \in \mathbb{R}^{N \times N}$ 的所有元素均为1。

证明见附录。

注意 $G$ 的逆矩阵为

$$
G^{-1} = \frac{1}{\sqrt{1 + N\nu}} \left\{ I_N + \frac{\sqrt{1 + N\nu} - 1}{N} E_N \right\}.
$$

命题25建议通过group Lasso求解 $G, G^{-1}y^{(j)}, \gamma_2 r_j$。原始论文在ADMM的每次迭代中对 $u^{(j)}$ 进行中心化。

当固定 $U, \Lambda$ 时关于 $V$ 的优化，以及当固定 $U, V$ 时关于 $\Lambda$ 的优化，与原始凸聚类相同。

稀疏凸聚类的处理配置如下。除了设置 $\gamma_2, r_1, \dots, r_p$ 的值并定义 $G, G^{-1}$ 外，只有函数 `s_update_u` 的 `##` 行不同。特别是，应用了第3章中定义的group Lasso函数 `gr`。

```python
def s_update_u(G, G_inv, v, lambd):
    u = np.zeros((n, d)); y = c.deepcopy(x)
    for i in range(n):
        if i < n - 1:
            for j in range(i + 1, n): y[i, :] = y[i, :] + lambd[i, j, :] + nu * v[i, j, :]
        if 0 < i:
            for j in range(i-1): y[i, :] = y[i, :] - lambd[j, i, :] - nu * v[j, i, :]
    for j in range(d): u[:, j] = gr(G, np.dot(G_inv, y[:, j]), gamma_2 * r[j])  ##
    for j in range(d): u[:, j] = u[:, j] - np.mean(u[:, j])
    return u
```

```python
def s_convex_cluster():
    G = (np.sqrt(1 + n * nu) * np.diag(n*[1])
         - (np.sqrt(1 + n * nu) - 1) / n * np.ones((n, n)))
    G_inv = (1 / np.sqrt(1 + nu * n) * (np.diag(n*[1]) + np.sqrt(1 + n * nu) - 1)
             / n * np.ones((n, n)))
    v = np.random.normal(size=(n, n, d)); u = 0
    lambd = np.random.normal(size=(n, n, d))
    for iter in range(max_iter):
        u = s_update_u(G, G_inv, v, lambd)
        v = update_v(u, lambd)
        lambd = update_lambda(u, v, lambd)
    return u, v
```

![](img/b3e5497dae0cef2e187245150cf9b652_239_0.png)

![](img/b3e5497dae0cef2e187245150cf9b652_239_1.png)

图 7.5 固定 $\gamma_1 = 1$（左图）和 $\gamma_1 = 100$（右图），改变 $\gamma_2$ 的值，我们观察了特定样本（$i = 5$）的 $u_{i,j}$ 值的变化。对于 $\gamma = 10$，系数的绝对值比 $\gamma = 1$ 时减小了。

**示例 66** 使用示例65中的函数以及本次构建的函数 `s_update_u` 和 `s_convex_cluster`，我们研究了稀疏凸聚类的变量选择问题。由于我们应用了group Lasso，每个 $u^{(j)}$ 中包含的 $N$ 个值同时变为0。在图7.5中，$\gamma_2$ 的值显示了特定样本的值如何减小。在 $\gamma = 1$ 和 $\gamma = 10$ 时，每个 $u^{(i)}$ 由于 $\gamma_2$ 而没有变化。$\gamma_1$ 与 $u_i, u_j$ 有关系，似乎有影响。执行按照下面的代码进行。

```python
# Data Generation
n = 50; d = 10; x = np.random.normal(size=(n, d))
# Setting before Execution
w = ww(x, 1 / d, dd=np.sqrt(d))
gamma = 1; nu = 1; max_iter = 1000; r = np.array([1] * d)
# Change gamma_2, execute, and display the coefficients
gamma_2_seq = np.arange(1, 11, 1)
m = len(gamma_2_seq); z = np.zeros((m, d)); h = 0
for gamma_2 in gamma_2_seq:
    u, v = s_convex_cluster()
    for j in range(d): z[h, j] = u[4, j]
    h = h + 1
cycle = plt.rcParams["axes.prop_cycle"].by_key()["color"]
```

```python
plt.title(r"$\gamma = 10$")
plt.xlabel(r"$\gamma_2$"); plt.ylabel("Coefficients")
plt.xticks(range(1, 11)); plt.yticks(range(-2, 3))
for j in range(d):
    plt.plot(gamma_2_seq, z[:, j], color=cycle[j])
plt.show()
```

## 附录 命题证明

**命题 23** 设 $s > 0$ 且 $a \in \mathbb{R}^p$ 的元素非负。那么，对于满足 $\|w\|_2 = 1$ 且 $\|w\|_1 \leq s$ 的 $w$，使 $w^T a$ 最大化的 $w$ 可以写成

$$w = \frac{S_\lambda(a)}{\|S_\lambda(a)\|_2}$$

其中 $\lambda \geq 0$。

**证明** 为使 $w_1, \ldots, w_p$ 最小化拉格朗日函数

$$L := \sum_{j=1}^p -w_j a_j + \frac{\lambda_1}{2} (w^T w - 1) + \lambda_2 \left( \sum_{j=1}^p w_j - s \right) - \sum_{j=1}^p \mu_j w_j$$

等价于存在 $\lambda_1, \lambda_2, \mu_1, \ldots, \mu_p \geq 0$（KKT 条件）使得

$$-a_j + \lambda_1 w_j + \lambda_2 - \mu_j = 0 \quad (7.19)$$
$$\mu_j w_j = 0 \quad (7.20)$$
$$w_j \geq 0 \quad (7.21)$$

对于 $j = 1, \ldots, p$，以及

$$w^T w \leq 1 \quad (7.22)$$
$$\sum_{j=1}^p w_j \leq s \quad (7.23)$$
$$\lambda_1 (w^T w - 1) = 0 \quad (7.24)$$
$$\lambda_2 \left( \sum_{j=1}^p w_j - s \right) = 0. \quad (7.25)$$

因此，只需证明存在满足这些条件的 $\lambda_1, \lambda_2, \mu_1, \ldots, \mu_p$。首先，由于 $w_j \geq 0$，由 (7.19) 可得 $\lambda_1 w_j = a_j + \mu_j - \lambda_2 \geq 0$。当 $a_j - \lambda_2 \geq 0$ 时，若 $\mu_j > 0$，则 $\lambda_1 w_j > 0$，$\mu_j w_j > 0$，这与 (7.20) 矛盾；因此，我们有 $\mu_j = 0$。当 $a_j - \lambda_2 < 0$ 时，由 (7.20) 可得 $\mu_j = \lambda_2 - a_j$ 且 $w_j = 0$。因此，我们有 $\lambda_1 w = S_{\lambda_2}(a)$。由于 $w^T w = 1$，我们可以选择 $\lambda_1 \neq 0$，命题得证。$\square$

**命题 24** 假设边集 $E$ 为 $\{(i, j) \mid i < j, i, j \in V\}$，即所有顶点都相连。如果固定 $V$，$\Lambda$ 并记

$$y_i := x_i + \sum_{j:(i,j) \in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j:(j,i) \in E} (\lambda_{j,i} + \nu v_{j,i}), \quad (7.14)$$

那么当

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu}$$

时，(7.13) 被最小化。

**证明** 当 $V$，$\Lambda$ 固定时，关于 $U$ 的优化是最小化

$$f(U) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \frac{\nu}{2} \sum_{(i,j) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_i + u_j \right\|_2^2$$

注意 $f(U)$ 中依赖于 $u_i$ 的项可以写成

$$\frac{\nu}{2} \left\{ \sum_{j \in V: (i,j) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_i + u_j \right\|_2^2 + \sum_{j \in V: (j,i) \in E} \left\| \frac{1}{\nu} (\lambda_{i,j} + \nu v_{i,j}) - u_j + u_i \right\|_2^2 \right\}$$

如果我们将 $f(U)$ 对 $u_i$ 求导，得到

$$-(x_i - u_i) - \sum_{j \in V: (i,j) \in E} (\lambda_{i,j} + \nu v_{i,j} - \nu(u_i - u_j)) + \sum_{j \in V: (j,i) \in E} (\lambda_{i,j} + \nu v_{i,j} - \nu(u_j - u_i)) = 0$$

即

$$u_i - \nu \sum_{j \neq i} (u_j - u_i) = x_i + \sum_{j: (i,j) \in E} (\lambda_{i,j} + \nu v_{i,j}) - \sum_{j: (j,i) \in E} (\lambda_{i,j} + \nu v_{i,j})$$

因此，我们有

$$(N\nu + 1)u_i - \nu \sum_{j \in V} u_j = y_i$$

如果我们将 (7.27) 两边对 $i \in V$ 求和，

$$\sum_{i \in V} u_i = \sum_{i \in V} y_i$$

那么由 (7.27) 到 (7.28) 以及 $\sum_{j \in V} y_j = \sum_{j \in V} x_j$，

$$u_i = \frac{y_i + \nu \sum_{j \in V} x_j}{1 + N\nu}$$

即为最优解。

**命题 25** 给定 $V$，$\Lambda$，使 (7.18) 最小化的 $u^{(j)}$ ($j = 1, \dots, p$) 由使下式最小化的 $u^{(j)}$ 给出

$$\frac{1}{2} \|G^{-1} y^{(j)} - G u^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2$$

其中 $y^{(1)}, \dots, y^{(p)} \in \mathbb{R}^N$ 是 (7.14) 中 $y_1, \dots, y_N \in \mathbb{R}^p$ 的列向量，且

$$G := \sqrt{1 + N\nu} I_N - \frac{\sqrt{1 + N\nu} - 1}{N} E_N$$

其中 $E_N \in \mathbb{R}^{N \times N}$ 的所有元素均为 1。

**证明** 如果我们将 (7.18) 中除第三项外的所有项对 $u_i$ 的第 $j$ 个元素（即 $a_j$ 的第 $i$ 个元素）求导，那么由 (7.27) 可得

$$(N\nu + 1)u_{i,j} - \nu \sum_{k \in V} u_{k,j} - y_{i,j}, \quad (7.29)$$

其中

$$y_{i,j} := x_{i,j} + \sum_{k:(i,k) \in E} (\lambda_{i,k,j} + \nu v_{i,k,j}) - \sum_{k:(k,i) \in E} (\lambda_{k,i,j} + \nu v_{k,i,j}).$$

如果我们将 (7.29) 写成矩阵形式，得到

$$\{(N\nu + 1)I_N - \nu E_N\}[u^{(1)}, \dots, u^{(p)}] - y,$$

其中 $y$ 是行向量为 $y_1, \dots, y_N \in \mathbb{R}^p$ 的矩阵，$I_N \in \mathbb{R}^{N \times N}$ 是单位矩阵，$E_N \in \mathbb{R}^{N \times N}$ 是所有元素均为 1 的矩阵。注意由 $E_N^2 = N E_N$ 可知 $M := (N\nu + 1)I_N - \nu E_N \in \mathbb{R}^{N \times N}$ 可以写成对称矩阵 $G$ 的平方。事实上

$$G^2 = N \left( \frac{\sqrt{1 + N\nu} - 1}{N} \right)^2 E_N - 2 \frac{(\sqrt{1 + N\nu} - 1)}{N} \cdot \sqrt{1 + N\nu} E_N + (1 + N\nu) I_N$$
$$= (N\nu + 1)I_N - \nu E_N,$$

且 (7.29) 可以写成

$$GG[u^{(1)}, \dots, u^{(p)}] - [y^{(1)}, \dots, y^{(p)}].$$

因此，如果我们考虑 $\gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2$ 的次导数，我们发现优化问题简化为对每个 $j = 1, \dots, p$，寻找使下式最小化的 $u^{(j)}$ 的值

$$\frac{1}{2} \|G^{-1} y^{(j)} - G u^{(j)}\|_2^2 + \gamma_2 r_j \|u^{(j)}\|_2 \quad (7.30)$$

$\square$

## 练习 88–100

在以下内容中，假设 $X \in \mathbb{R}^{N \times p}$ 是中心化的，即 $X = (x_{i,j})$，$\sum_{i=1}^N x_{i,j} = 0$ ($j = 1, \dots, p$)，且 $x_i$ 表示一个行向量。

88. $V_1 \in \mathbb{R}^p$，其长度为 1 且最大化 $\|Xv\|$，被称为第一主成分向量。在一个与第一主成分向量到第 $i-1$ 个主成分向量正交且长度为 1 的向量中，最大化 $\|XV_i\|$ 的 $V_i \in \mathbb{R}^p$ 被称为第 $i$ 个主成分向量。我们希望为 $i = 1, \dots, m$ ($m \le p$) 找到它。

    (a) 证明第一主成分向量是 $\Sigma := X^T X / N$ 的特征向量。

    (b) 证明当特征值不同时，特征向量是正交的。此外，证明特征向量可以被正交化。如果特征值相同，我们应该怎么做？

    (c) 为了获得前 $m$ 个主成分向量，我们选择具有最大 $m$ 个特征值的向量并对其进行归一化。为什么我们可以忽略“与第一主成分向量到第 $i-1$ 个主成分向量正交”的条件？

89. 对于练习 7.4 中定义的主成分向量 $V_m := [v_1, \dots, v_m]$，证明 $(I - V_m V_m^T)^2 = I - V_m V_m^T$。此外，证明练习 7.4 中定义的 $V_m$ 与最小化重构误差 $\sum_{i=1}^N x_i (I - V_m V_m^T) x_i^T$ 的 $V_m \in \mathbb{R}^{N \times p}$ 一致。

90. 当我们为 $\|v\|_2 = 1$ 寻找最大化 $\|Xv\|_2$ 的 $v \in \mathbb{R}^p$ 时，我们可以限制 $v$ 中非零元素的数量：在 $\|v\|_0 \le t$ 和 $\|v\|_2 = 1$ 下最大化 $v^T X^T X v - \lambda \|v\|_0$。然而，这种修改失去了问题的凸性；因此，我们可以考虑替代方案：在约束 $\|v\|_1 \le t$ ($t > 0$) 下进行相同的最大化

    $$\max_{\|v\|_2=1} \{v^T X^T X v - \lambda \|v\|_1\} \quad (\text{cf. } (7.4)) \qquad (7.31)$$

    (SCoTLASS)。尽管如此，它仍然不是凸的。因此，我们考虑问题

    $$\max_{\|u\|_2=\|v\|_2=1} \{u^T X v - \lambda \|v\|_1\} \quad (\text{cf. } (7.4)) \qquad (7.32)$$

    其中 $u \in \mathbb{R}^N$。

    (a) 证明在 (7.32) 中获得的 $v$ 优化了 (7.31)。

    *提示* 如果我们对

    $$L := -u^T X v + \lambda \|v\|_1 + \frac{\mu}{2}(u^T u - 1) + \frac{\delta}{2}(v^T v - 1) \quad (\text{cf. } (7.5)) \qquad (7.33)$$

    关于 $u$ 求导，我们得到 $Xv - \mu u = 0, u = \frac{Xv}{\|Xv\|_2}$。将其代入 $u^T Xv$。

    (b) 我们转换 (7.4) 的原因是我们可以有效地获得 (7.3) 的解：选择任意 $v \in \mathbb{R}^p$ 使得 $\|v\|_2 = 1$。重复更新 $u \in \mathbb{R}^N, v \in \mathbb{R}^p$：

    -   i. $u \leftarrow \frac{Xv}{\|Xv\|_2}$
    -   ii. $v \leftarrow \frac{\mathcal{S}_\lambda(X^T u)}{\|\mathcal{S}_\lambda(X^T u)\|_2}$

    直到 $u, v$ 值收敛，其中 $\mathcal{S}_\lambda(z)$ 是第 1 章引入的函数 $\mathcal{S}_\lambda(\cdot)$，它应用于 $z = [z_1, \cdots, z_p] \in \mathbb{R}^p$ 的每个元素。由 $\frac{\partial L}{\partial u} = \frac{\partial L}{\partial v} = 0$，推导出 $v = \frac{\mathcal{S}_\lambda(X^T u)}{\|\mathcal{S}_\lambda(X^T u)\|_2}$ 和 $u = \frac{Xv}{\|Xv\|_2}$。

    *提示* 如果我们取 $\|v\|_1$ 的次导数，对于 $v > 0, v < -1, v = 0$，它分别是 $1, -1, [-1, 1]$，这意味着

    -   $\begin{cases} (\text{the } j\text{-th column of } X^T u) - \lambda + \delta v_j = 0, & (\text{the } j\text{-th column of } X^T u) > \lambda \\ (\text{the } j\text{-th column of } X^T u) + \lambda + \delta v_j = 0, & (\text{the } j\text{-th column of } X^T u) < -\lambda \\ (\text{the } j\text{-th column of } X^T u) + \lambda[-1, 1] \ni 0, & -\lambda \le (\text{the } j\text{-th column of } X^T u) \le \lambda \end{cases}$

    对于每个 $j = 1, \dots, p$，即 $\delta v = \mathcal{S}_\lambda(X^T u)$。

91. 如果 $\beta \mapsto f(\alpha, \beta)$ 和 $\alpha \mapsto f(\alpha, \beta)$ 分别关于 $\alpha \in \mathbb{R}^m$ 和 $\beta \in \mathbb{R}^n$ 是凸的，我们称二元函数 $f : \mathbb{R}^m \times \mathbb{R}^n \to \mathbb{R}$ 是双凸的。

    (a) 证明二元函数 (7.33) 关于 $u, v$ 是双凸的。

    *提示* 因为 $\|u\|_1$ 是凸的，用 $u_j$ 和 $v_k$ 对其求两次导数，并确定解是否非负。

    (b) 一般来说，双凸性并不意味着凸性。当 $N = p = 1, X > \sqrt{\mu \delta}$ 时，证明它不是凸的。

    *提示* 因为 $L$ 是 $u, v$ 的二元函数，我们有 $\nabla^2 L = \begin{bmatrix} \frac{\partial^2 L}{\partial u^2} & \frac{\partial^2 L}{\partial u \partial v} \\ \frac{\partial^2 L}{\partial u \partial v} & \frac{\partial^2 L}{\partial v^2} \end{bmatrix} = \begin{bmatrix} \mu & -X \\ -X & \delta \end{bmatrix}$。如果行列式 $\mu \delta - X^2$ 为负，则它包含一个负特征值。

92. 一般来说，如果 $\Psi : \mathbb{R}^p \times \mathbb{R}^p \to \mathbb{R}$，那么 $f : \mathbb{R}^p \to \mathbb{R}$ 满足

    -   $\begin{cases} f(\beta) \le \Psi(\beta, \theta), & \theta \in \mathbb{R}^p \\ f(\beta) = \Psi(\beta, \beta) \end{cases}$ , (cf. (7.6))

    我们称 $\Psi$ 在 $\beta \in \mathbb{R}^p$ 处控制 $f$。

    (a) 假设 $\Psi$ 控制 $f$。证明如果我们任意选择 $\beta^0 \in \mathbb{R}^p$ 并通过以下方式生成 $\beta^1, \beta^2, \dots$我们有以下不等式：

(b) 若定义 $f(v) := -\|Xv\|_2 + \lambda\|v\|_1$，$\Psi(v, v') := -\frac{(Xv)^T(Xv')}{\|Xv'\|_2} + \lambda\|v\|_1$，则利用施瓦茨不等式证明 $\Psi$ 在 $v$ 处对 $f$ 进行了优超。

(c) 假设我们任意选择 $v^0$，并通过 $v^{t+1} := \arg\max_{\|v'\|_2=1} \Psi(v, v')$ 生成序列 $v^0, v^1, \dots$。将右侧值表示为 $X, v, \lambda$ 的函数。同时证明该值与 $\frac{S_\lambda(X^Tu)}{\|S_\lambda(X^Tu)\|_2}$ 一致。

93. 对于以下过程（SCoTLASS），填写空白处，并对样本执行该过程。

```python
def SCoTLASS(lambd, X):
    p = X.shape[1]
    v = np.random.normal(size=p); v = v / np.linalg.norm(v, 2)
    for k in range(200):
        u = np.dot(X, v); u = u / np.linalg.norm(u, 2); v = ## 空白 ##
        v = soft_th(lambd, v); size = np.linalg.norm(v, 2)
        if size > 0: v = v / size
        else: break
    if np.linalg.norm(v, 2) == 0: print("$v$ 的所有元素已变为零")
    return v
```

```python
n = 100; p = 50
X = np.random.normal(size=n * p).reshape(n, -1)
lambda_seq = np.arange(0, 11) / 10
m = 5; SS = np.zeros((m, 11)); TT = np.zeros((m, 11))
for j in range(m):
    S = list(); T = list()
    for lambd in lambda_seq:
        v = SCoTLASS(lambd, X)
        S.append(sum(np.sign(v**2))); T.append(np.linalg.norm(np.dot(X, v), 2))
    SS[j, :] = S; TT[j, :] = T
```

94. 我们提出一个与 SCoTLASS 不同的稀疏 PCA 问题（SPCA，稀疏主成分分析）：

$$\min_{u,v \in \mathbb{R}^p, \|u\|_2=1} \left\{ \frac{1}{N} \sum_{i=1}^N \|x_i - x_i v u^T\|_2^2 + \lambda_1\|v\|_1 + \lambda_2\|v\|_2^2 \right\} \quad (\text{参见 } (7.8))$$

$$(7.34)$$

对于此方法，当我们固定 $u$ 并对 $v$ 进行优化时，可以应用弹性网过程。证明以下各项：

(a) 函数 (7.34) 关于 $u, v$ 是双凸的。
*提示* 当我们考虑约束 $\|u\|_2 = 1$ 时，(7.34) 可以写成
$$L := \frac{1}{N} \sum_{i=1}^N x_i x_i^T - \frac{2}{N} \sum_{i=1}^N u^T x_i^T x_i v + \frac{1}{N} \sum_{i=1}^N v^T x_i^T x_i v + \lambda_1 \|v\|_1 + \lambda_2 \|v\|_2 + \mu(u^T u - 1).$$
证明当对此方程关于 $u_j$ 求二阶导数时，其值为非负；并且当关于 $v_k$ 求二阶导数时（除 $\|v\|_1$ 外），其值仍为非负。

(b) 当我们固定 $v$ 并对 $u$ 进行优化时，最优解由下式给出
$$u = \frac{X^T z}{\|X^T z\|_2},$$
其中 $z_1 = v^T x_1, \dots, z_N = v^T x_N$。
*提示* 将 $L$ 关于 $u_j$ 求导，证明关于 $j = 1, \dots, p$ 的导数向量满足 $-\frac{2}{N} \sum_{i=1}^N x_i^T x_i v + 2\mu u = 0$。

95. 我们使用 R 语言构建 SPCA 过程。重复该过程以观察向量 $v$ 的每个元素如何随迭代次数变化。填写空白处，执行该过程，并将输出显示为图形。

```python
# 数据生成
n = 100; p = 5; x = np.random.normal(size=n*p).reshape(-1, p)
lambda_seq = np.arange(0, 11) / 10
# 计算 u,v
lambd = [0.001, 0.00001]; m = 100
g = np.zeros((m, p))
for j in range(p): x[:, j] = x[:, j] - np.mean(x[:, j])
for j in range(p): x[:, j] = x[:, j] / np.sqrt(np.sum(np.square(x[:, j])))
r = [0] * n; v = np.random.normal(size=p)
for h in range(m):
    z = np.dot(x, v); u = np.dot(x.T, z)
    if np.sum(np.square(u)) > 0.00001: u = u / np.sqrt(np.sum(np.square(u)))
    for k in range(p):
        m1 = list(np.arange(k)); n1 = list(np.arange(k+1, p)); z = m1 + n1
        for i in range(n):
            r[i] = (np.sum(u * x[i, :])
                    - np.sum(np.square(u)) * sum(x[i, z] * v[z]))
        S = np.sum(np.dot(x[:, k], r)) / n
        v[k] = ## 空白 (1) ##
    if np.sum(np.square(v)) > 0.00001: v = ## 空白 (2) ##
    g[h, :] = v
# 显示
g_max = np.max(g); g_min = np.min(g)
cycle = plt.rcParams["axes.prop_cycle"].by_key()["color"]
fig = plt.figure(figsize=(8, 5))
```

96. 对多个成分（而非第一主成分）执行稀疏 PCA 并非易事，SCoTLASS 需要以下条件：在 $\|v_k\|_2 \le 1, \|v_k\|_1 \le c, \|u_k\|_2 \le 1, u_k^T u_j = 0 (j = 1, \dots, k-1)$ 的约束下，最大化 $u_k^T X v_k$ 关于 $u_k, v_k$。

证明当固定 $v_k$ 时，$u_k$ 的值由下式给出

$u_k := \frac{P_{k-1}^\perp X v_k}{\|P_{k-1}^\perp X v_k\|_2}$, (参见 (7.7))

其中 $P_{k-1}^\perp := I - \sum_{i=1}^{k-1} u_i u_i^T$。

提示 当 $u_1, \dots, u_{k-1}$ 给定时，证明 $u_j P_{k-1}^\perp X v_k = u_j (I - \sum_{i=1}^{k-1} u_i u_i^T) X v_k = 0 (j = 1, \dots, k-1)$，并且最大化 $L = u_k^T X v_k - \mu (u_k^T u_k - 1) - \lambda (\sum_{j=1}^{k-1} u_j u_k^T)^2$ 的 $u_k$ 是 $u_k = X v_k / (u_k^T X v_k)$。

97. $K$-均值聚类是一个寻找 $\{1, \dots, N\}$ 的不相交子集 $C_1, \dots, C_K$ 的问题，这些子集最小化

$\sum_{k=1}^K \sum_{i \in C_k} \|x_i - \bar{x}_k\|_2^2$

其中 $x_1, \dots, x_N \in \mathbb{R}^p$ 和正整数 $K$ 给定，$\bar{x}_k$ 是索引在 $C_k$ 中的样本的算术平均值。Witten-Tibshirani (2010) 提出了最大化加权和的公式

$\sum_{h=1}^p w_h \left\{ \frac{1}{N} \sum_{i=1}^N \sum_{j=1}^N d_{i,j,h}^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i,j \in C_k} d_{i,j,h}^2 \right\}$ (7.35)

其中 $w_h \ge 0, h = 1, \dots, p$，且 $d_{i,j,h} := |x_{i,h} - x_{j,h}|$，约束条件为 $\|w\|_2 \le 1, \|w\|_1 \le s$，且 $w \ge 0$，$s > 0$，$N_k$ 是 $C_k$ 中的样本数量。

(a) 以下是通用的 $K$-均值聚类过程。填写空白处，并执行它。

```python
def kmeans(X, K, w):
    n = X.shape[0]; p = X.shape[1]
    y = np.random.choice(range(1, K+1), n, replace=True)
    center = np.zeros((K, p))
    for h in range(10):
        for k in range(K):
            if np.sum(y == (k+1)) == 0: center[k, :] = np.inf
            else:
                for j in range(p): center[k, j] = ## 空白(1) ##
                if center[k, 1] == np.inf: break
```

```python
11      S = np.sum(np.square(X[i, :] - center[k, :]) * w)
12      if S < S_min: S_min = S; ## 空白(2) ##
13      return y
```

```python
1  # 数据生成
2  K = 10; p = 2; n = 1000; X = np.random.normal(size=(n, p))
3  w = [1, 1]; y = kmeans(X, K, w)
4  # 输出
5  plt.scatter(X[:, 0], X[:, 1], c=y)
6  plt.xticks(range(-3, 4)); plt.yticks(range(-3, 4))
7  plt.xlabel("$x$"); plt.ylabel("$y$")
```

(b) 为了获得最大化 $\sum_{j=1}^p w_j a_j$ 的 $w_1, \dots, w_p$，其中

$a_j(C_1, \dots, C_K) := \frac{1}{N} \sum_{i=1}^N \sum_{i'=1}^N (x_{i,j} - x_{i',j})^2 - \sum_{k=1}^K \frac{1}{N_k} \sum_{i \in C_k} \sum_{i' \in C_k} (x_{i,j} - x_{i',j})^2$ (参见 (7.11))

给定 $C_1, \dots, C_K$，我们在 $\|w\|_2 = 1$，$\|w\|_1 \le s$，且 $w \ge 0$ 的约束下，找到最大化 $\sum_{h=1}^p w_h a_h$ 的 $w$ 值，其中 $a \in \mathbb{R}^p$ 具有非负元素。我们定义 $\lambda > 0$ 为零，并且对于 $\|w\|_1 < s$ 和 $\|w\|_1 = s$ 的情况，定义 $w$ 使得 $\|w\|_1 = s$。假设 $a \in \mathbb{R}^p$ 具有非负元素。基于以下事实

$w = \frac{S_\lambda(a)}{\|S_\lambda(a)\|_2}$ (参见 (7.12))

在具有非负元素的 $w \in \mathbb{R}^p$ 中最大化 $w^T a$，我们构建以下过程。填写空白处，并执行它。

```python
1  def w_a(a, s):
2      p = len(a); w = [1] * p; a = a / np.sqrt(sum(np.square(a)))
3      if sum(a) < s: return a
4      lambd = max(a) / 2; delta = lambd / 2
5      for h in range(10):
6          for j in range(p): w[j] = soft_th(lambd, ## 空白(1) ##)
7          ww = np.sqrt(sum(np.array(w) ** 2))
8          if ww == 0: w = 0
9          else: w = w / ww
10         if np.sum(w) > s: lambd = ## 空白(2) ##
11         else: lambd = lambd - delta
12         delta = delta / 2
13     return w
```

98. 以下是基于练习 7.4 的稀疏 $K$-均值过程，其中添加了以下函数。填写空白处，并执行它。

```python
def comp_a(X, y):
    n = X.shape[0]; p = X.shape[1]; a = np.zeros(p)
    for j in range(p):
        a[j] = 0
        for i in range(n):
            for h in range(n): a[j] = a[j] + np.square(X[i, j] - X[h, j]) / n
        for k in range(K):
            S = 0
            index = np.where(y == k)
            if len(index[0]) == 0: break
            for i in index[0]:
                for h in index: S = S + np.square(X[i, j] - X[h, j])
                a[j] = a[j] - S / len(index[0])
    return a
```

```python
def sparse_kmeans(X, K, s):
    p = X.shape[1]; w = [1] * p
    for h in range(10):
        y = kmeans(## 空白(1) ##)
        a = comp_a(## 空白(2) ##)
        w = w_a(## 空白(3) ##)
    return {'w': w, 'y': y}
```

```python
p = 10; n = 100; X = np.random.normal(size=(n, p))
sparse_kmeans(X, 5, 1.5)
```

99. 给定数据 $x_1, \dots, x_N \in \mathbb{R}^p$ 和参数 $\gamma > 0$，找到最小化以下目标的 $u_1, \dots, u_N \in \mathbb{R}^p$

$$\frac{1}{2} \sum_{i=1}^N \|x_i - u_i\|^2 + \gamma \sum_{i < j} w_{i,j} \|u_i - u_j\|_2,$$

其中 $w_{i,j}$ 由 $x_i, x_j$ 确定，例如 $\exp(-\|x_i - x_j\|_2^2)$。如果 $u_i = u_j$，我们认为它们属于同一个聚类。我们定义扩展拉格朗日函数

$$L_\nu(U, V, \Lambda) := \frac{1}{2} \sum_{i \in V} \|x_i - u_i\|_2^2 + \gamma \sum_{(i,j) \in E} w_{i,j} \|v_{i,j}\| + \sum_{(i,j) \in E} \langle \lambda_{i,j}, v_{i,j} - u_i + u_j \rangle$$
$$(\text{参见 }(7.13))$$
$$+ \frac{\nu}{2} \sum_{(i,j) \in E} \|v_{i,j} - u_i + u_j\|_2^2$$

其中 $U \in \mathbb{R}^{N \times p}$，$V \in \mathbb{R}^{N \times N \times p}$，且 $\Lambda \in \mathbb{R}^{N \times N \times p}$，通过 ADMM 获得聚类的解。填写空白处，并执行它。解释在固定 $V, \Lambda$ 时关于 $U$ 的优化过程、在固定 $\Lambda, U$ 时关于 $V$ 的优化过程，以及在固定 $U, V$ 时关于 $\Lambda$ 的优化过程。

def ww(x, mu=1, dd=0):
    n = x.shape[0]; w = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            w[i, j] = np.exp(-mu * sum(np.square(x[i, :] - x[j, :])))
    if dd > 0:
        for i in range(n):
            dis = list()
            for j in range(n):
                dis.append(np.sqrt(np.square(sum(x[i, :] - x[j, :]))))
            index = np.where(np.array(dis) > dd)[0]
            w[i, index] = 0
    return w

def prox(x, tau):
    if sum(np.square(x)) == 0: return x
    else:
        return np.maximum(
            np.array([0]), 1 - tau / np.sqrt(sum(np.square(x)))) * x

def update_u(v, lambd):
    u = np.zeros((n, d))
    z = 0; m = c.deepcopy(x)
    for i in range(n): z = z + m[i, :]
    y = c.deepcopy(x)
    for i in range(n):
        if i < n - 1:
            for j in range(i+1, n):
                y[i, :] = y[i, :] + lambd[i, j, :] + nu * v[i, j, :]
        if 0 < i:
            for j in range(i-1):
                y[i, :] = y[i, :] - lambd[j, i, :] - nu * v[j, i, :]
        u[i, :] = (y[i, :] + nu * z) / (n * nu + 1)
    return u

def update_v(u, lambd):
    v = np.zeros((n, n, d))
    for i in range(n - 1):
        for j in range(i + 1, n):
            v[i, j, :] = prox(u[i, :] - u[j, :] - lambd[i, j, :] / nu,
                              gamma * w[i, j] / nu)
    return v

def update_lambda(u, v, lambd):
    for i in range(n-1):
        for j in range(i + 1, n):
            lambd[i, j, :] = (lambd[i, j, :]
                              + nu * (v[i, j, :] - u[i, :] + u[j, :]))
    return lambd

def convex_cluster():
    v = np.random.normal(size=(n, n, d))
    lambd = np.random.normal(size=(n, n, d))
    for iter in range(max_iter):
        u = update_u(v, lambd)
        v = update_v(u, lambd)
        lambd = update_lambda(u, v, lambd)
    return {"u": u, "v": v}

100. 设 $x^{(j)}, u^{(j)} \in \mathbb{R}^N$ ($j = 1, \dots, p$) 为 $X, U \in \mathbb{R}^{N \times p}$ 的列向量。我们定义扩展拉格朗日函数为

$$L_{\nu}(U, V, \Lambda) := \frac{1}{2} \sum_{j=1}^p \|x^{(j)} - u^{(j)}\|_2^2 + \gamma_1 \sum_{(i,k) \in E} w_{i,k} \|v_{i,k}\| + \gamma_2 \sum_{j=1}^p r_j \|u^{(j)}\|_2$$
$$+ \sum_{(i,k) \in E} \langle \lambda_{i,k}, v_{i,k} - u_i + u_k \rangle + \frac{\nu}{2} \sum_{(i,k) \in E} \|v_{i,k} - u_i + u_k\|_2^2 \quad (\text{cf. (7.18)})$$

用于关于 $U \in \mathbb{R}^{N \times p}$, $V \in \mathbb{R}^{N \times N \times p}$, $\Lambda \in \mathbb{R}^{N \times N \times p}$ 的凸优化（稀疏凸聚类），其中 $r_j$ 是第 $j$ 个变量惩罚项的权重。以下是代码。与普通凸聚类相比，增加了参数 $\gamma_2, r_1, \dots, r_p$，并且修改了函数 `s_update_u` 和 `s_convex_cluster`。请解释为什么凸聚类和稀疏凸聚类之间需要这些差异。

def s_update_u(G, G_inv, v, lambd):
    u = np.zeros((n, d)); y = c.deepcopy(x)
    for i in range(n):
        if i < n - 1:
            for j in range(i + 1, n):
                y[i, :] = y[i, :] + lambd[i, j, :] + nu * v[i, j, :]
        if 0 < i:
            for j in range(i-1):
                y[i, :] = y[i, :] - lambd[j, i, :] - nu * v[j, i, :]
    for j in range(d): u[:, j] = gr(G, np.dot(G_inv, y[:, j]), gamma_2 * r[j])
    for j in range(d): u[:, j] = u[:, j] - np.mean(u[:, j])
    return u

def s_convex_cluster():
    G = (np.sqrt(1 + n*nu) * np.diag(n*[1])
         - (np.sqrt(1 + n*nu) - 1) / n * np.ones((n, n)))
    G_inv = (1 / np.sqrt(1 + nu*n) * (np.diag(n*[1]) + np.
             sqrt(1 + n*nu) - 1)
             / n * np.ones((n, n)))
    v = np.random.normal(size=(n, n, d)); u = 0
    lambd = np.random.normal(size=(n, n, d))
    for iter in range(max_iter):
        u = s_update_u(G, G_inv, v, lambd)
        v = update_v(u, lambd)
        lambd = update_lambda(u, v, lambd)
    return u, v

## 参考文献

1.  Alizadeh, A., M. Eisen, R.E. Davis, C. Ma, I. Lossos, A. Rosenwal, J. Boldrick, H. Sabet, T. Tran, X. Yu, J. Pwellm, G. Marti, T. Moore, J. Hudson, L. Lu, D. Lewis, R. Tibshirani, G. Sherlock, W. Chan, T. Greiner, D. Weisenburger, K. Armitage, R. Levy, W. Wilson, M. Greve, J. Byrd, D. Botstein, P. Brown, and L. Staudt. 2000. 通过基因表达谱分析鉴定弥漫性大B细胞淋巴瘤的分子和临床亚型。*Nature* 403: 503–511.
2.  Arnold, T., and R. Tibshirani, genlasso: 广义Lasso问题的路径算法，R包版本1.5。
3.  Beck, A., and M. Teboulle. 2009. 用于线性逆问题的快速迭代收缩阈值算法。*SIAM Journal on Imaging Sciences* 2: 183–202.
4.  Bertsekas, D. 2003. *凸分析与优化*. Athena Scientific, Nashua, NH U: S.A.
5.  Boyd, S., N. Parikh, E. Chu, B. Peleato, and J. Eckstein. 2011. 通过乘子交替方向法实现分布式优化与统计学习。*Foundations and Trends in Machine Learning* 3 (1): 1–124.
6.  Boyd, S., and L. Vandenberghe. 2004. *凸优化*. Cambridge, UK: Cambridge University Press.
7.  Chi, E.C., and K. Lange. 2014. 凸聚类的分裂方法。*Journal of Computational and Graphical Statistics* (在线访问).
8.  Danaher, P., and D. Witten. 2014. 用于跨多个类别逆协方差估计的联合图形Lasso。*J. R. Stat. Soc. Series. B* 76 (2): 373–397.
9.  Efron, B., T. Hastie, I. Johnstone, and B. Tibshirani. 2004. 最小角回归。*Ann. Statist.* 32 (2): 407–499.
10. Friedman, J., T. Hastie, H. Hoefling, and R. Tibshirani. 2007. 路径坐标优化。*Annals of Applied Statistics* 1 (2): 302–332.
11. Friedman, J., T. Hastie, N. Simon, and R. Tibshirani. 2015. glmnet: Lasso和弹性网正则化的广义线性模型。R包版本4.0.
12. Friedman, J., T. Hastie, and R. Tibshirani. 2008. 使用图形Lasso进行稀疏逆协方差估计。*Biostatistics* 9: 432–441.
13. Jacob, L., G. Obozinski, and J.-P. Vert. 2009. 具有重叠的组Lasso和图形Lasso。载于*第26届国际机器学习会议论文集*. Canada: Montreal.
14. Johnson, N. 2013. 用于融合Lasso和 *l*0-分割的动态规划算法。*Journal of Computational and Graphical Statistics* 22 (2): 246–260.
15. Jolliffe, I.T., N.T. Trendafilov, and M. Uddin. 2003. 基于Lasso的改进主成分技术。*Journal of Computational and Graphical Statistics* 12: 531–547.
16. Suzuki, Joe. 2020. *基于数学与R的统计学习*. Berlin: Springer.
17. Kawano, S., H. Matsui, and K. Hirose. 2018. 载于《稀疏估计的统计建模》. Kyoritsu-Shuppan (日文).
18. Lauritzen, S.L. 1996. *图模型*. Oxford: Oxford University Press.
19. Mazumder, R., T. Hastie, and R. Tibshirani. 2010. 用于学习大型不完整矩阵的谱正则化算法。*Journal of Machine Learning Research* 11: 2287–2322.
20. Meinshausen, N., and P. Bühlmann. 2006. 使用Lasso进行高维图和变量选择。*Annals of Statistics* 34: 14361462.
21. Mota, J., J. Xavier, P. Aguiar, and M. Püschel. 2011. 乘子交替方向法应用于多面体约束函数的收敛性证明。*Mathematics and Control*.
22. Nesterov, Y. 2007. 最小化复合目标函数的梯度方法，技术报告76，鲁汶天主教大学运筹学与计量经济学中心 (CORE).
23. Ravikumar, P., H. Liu, J. Lafferty, and L. Wasserman. 2009. 稀疏加性模型。*Journal of the Royal Statistical Society Series B.* 71 (5): 1009–1030.
24. Ravikumar, P., M.J. Wainwright, G. Raskutti, and B. Yu. 2011. 通过最小化1-惩罚对数行列式散度进行高维协方差估计。*Electronic Journal of Statistics* 5: 935–980.
25. Simon, N., J. Friedman, T. Hastie, and R. Tibshirani. 2011. 通过坐标下降法实现Cox比例风险模型的正则化路径。*Journal of Statistical Software* 39 (5): 1–13.
26. Simon, N., J. Friedman, T. Hastie, and R. Tibshirani. 2013. 稀疏组Lasso。*Journal of Computational and Graphical Statistics* 22 (2): 231–245.
27. Simon, N., J. Friedman, and T. Hastie. 2013. 用于组惩罚多响应和多项式回归的分块下降算法。*Mathematics and Computation*.
28. Tibshirani, R. 1996. 通过Lasso进行回归收缩和选择。*Journal of the Royal Statistical Society, Series B* 58: 267–288.
29. Tibshirani, R., and J. Taylor. 2011. 广义Lasso的解路径。*Annals of Statistics* 39 ((3)): 1335–1371.
30. Wang, B., Y. Zhang, W. Sun, and Y. Fang. 2018. 稀疏凸聚类。*Journal of Computational and Graphical Statistics* 27 (2): 393–403.
31. Witten, D., and R. Tibshirani. 2010. 聚类中特征选择的框架。*Journal of the American Statistical Association* 105 (490): 713–726.
32. Zou, H., T. Hastie, and R. Tibshirani. 2006. 稀疏主成分分析。*Journal of Computational and Graphical Statistics* 15 (2): 265–286.