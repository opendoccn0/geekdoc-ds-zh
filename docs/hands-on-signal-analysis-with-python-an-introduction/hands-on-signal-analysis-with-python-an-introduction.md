# Python 信号分析实用指南：入门指南




# 使用Python进行信号分析实践

导论


# 使用Python进行信号分析实践

导论


# 献词

献给我的妻子Jean
你是最棒的！

# 前言

“*数据是新的石油*”，数学家克莱夫·汉比说道，他与妻子通过帮助英国零售商乐购（Tesco）的会员卡系统赚取了1.4亿美元。正如原油刚从地下开采出来时用处不大，但经过正确加工后，可以提炼成肥料、汽油、塑料等令人惊叹的东西。许多信号也是如此：在未经处理的形式下，它们确实帮助不大。但当我们提取出正确的参数时，我们就能检测疾病、测量脑电波、预测股市或未来的健康问题等。

本书旨在为使用Python进行实际信号处理提供一个良好的起点。编程语言Python已经变得非常流行，并且有大量信息可以帮助入门。例如，http://scipy-lectures.org/ 是一个极好的免费起点，适用于Python的科学应用。此外，可以从优秀的入门书籍中获得关于Python科学使用的额外帮助，例如[Scopatz & Huff, 2015]。关于数字信号处理，也有优秀的技术文献，例如[Smith, 1997]、[Lyons, 2011]或[Rangayyan, 2002]。然而，要找到结合这两个领域的文献要困难得多。虽然[Unpingco, 2014]做到了这一点，但他更侧重于傅里叶变换和有限脉冲响应（FIR）滤波器的技术方面。

# 本书适用人群

本书适用于具有一些编程经验的人，他们现在——为了研究生学位或研究——希望使用Python进行信号处理。它试图弥合编程和信号处理之间的鸿沟，并提供一个工具箱，使读者能够解决实践中出现的大多数实际任务。为此，它包含了本书中使用的所有程序和示例，以及练习的解决方案。它绝不是对数字信号处理的全面覆盖。通过尝试对广泛的主题提供实用的入门介绍，本书默认必须避免深入探讨数学背景的详细内容。

假定读者具备基本的技术背景。例如，本书不介绍基础线性代数或如何编写for循环，技术信息仅提供到读者知道正在发生什么，并知道去哪里寻找技术细节的程度。¹ 这些细节不在本书中呈现，而是留给比我更有能力的作者，例如[Smith, 2007a]。

许多示例来自生命科学领域，但同样的原理也适用于其他应用。在许多情况下，期望的数据分析目标可以简单地表述如下：

- “我想在我的信号中找到重复的模式。”
- “我想构建一个用于检查数据的GUI（图形用户界面）。”
- “我想从我的测量信号中消除50/60赫兹的噪声。”
- “我想从ECG（心电图）中找到心率变异性。”

本书旨在提供实现这些目标的工具。具体来说，它将展示如何：

- 读入和写出数据
- 显示和可视化检查数据
- 平滑、滤波和积分数据
- 查找事件及其发生率
- 在数据中查找模式
- 比较组间差异，或与给定值比较
- 将直线、多项式和曲线拟合到数据
- 评估这些拟合的质量
- 解释傅里叶系数，并找到信号的功率谱
- 使用拉普拉斯变换求解运动方程

为了尽快实现所有这些目标，本书最后一章提供了关于如何高效开发正确且可运行代码的提示。这应该能让你达到快速完成任务的水平。此外，还对热门话题“机器学习”进行了非常简要的展望，以便感兴趣的读者知道如何开始，以及去哪里寻找更多信息。

# 致谢

我要感谢Chris Bockisch，他仔细阅读了前几章并提出了有益的评论，这确实改进了我的写作风格；感谢Robert Merwa，他对傅里叶变换的透彻理解使该部分更准确、更清晰；感谢我的妻子Jean，她在调试、统计章节以及GUI经验方面帮助了我。

奥地利，莱昂丁
Thomas Haslwanter

## 参考文献

Lyons, R. G. (2011). *Understanding Digital Signal Processing*. Pearson.
Rangayyan, R. M. (2002). *Biomedical Signal Analysis*. Piscataway, NJ: IEEE Press.
Scopatz, A. & Huff, K. (2015). *Effective computation in physics*. O'Reilly Media.
Smith, III, J. O. (2007a). *Introduction to Digital Filters: with Audio Applications*. W3K Publishing.
Smith, S. W. (1997). *The scientist and engineer's guide to digital signal processing*. California Technical Pub.
Unpingco, J. (2014). *Python for Signal Processing*. Springer.

¹ 从这里开始，我将用“她”来指代读者。

## 2.6 Python 替代方案

Python 替代方案指的是在 Python 生态系统中，可以替代某些库或工具的其他选择。这些替代方案通常在性能、功能或易用性方面各有优势，开发者可以根据具体需求进行选择。

在选择 Python 替代方案时，需要考虑多个因素，包括但不限于：性能要求、社区支持、文档质量、学习曲线以及与现有代码库的兼容性。例如，在数据处理领域，Pandas 是一个广泛使用的库，但 Polars 作为新兴的替代方案，在处理大规模数据时表现出更高的性能。同样，在 Web 开发框架中，Django 和 Flask 是主流选择，但 FastAPI 凭借其现代设计和自动 API 文档生成能力，也获得了越来越多的关注。

此外，在科学计算和机器学习领域，NumPy 和 SciPy 是基础库，但 JAX 提供了更灵活的数值计算和自动微分功能。对于异步编程，asyncio 是标准库的一部分，但 Trio 和 Curio 等库提供了更简洁的 API 和更好的错误处理机制。

选择合适的替代方案需要综合评估项目需求、团队技能和长期维护成本。建议在做出决定前，对候选方案进行充分的调研和测试，以确保其能够满足项目的特定要求。


# 第 1 章

## 引言

本章建立基础：它描述了信号处理中的典型工作流程、所使用的约定以及所需的基本数学工具，还有本书附带的配套软件。

### 1.1 信号处理

#### 1.1.1 典型工作流程

信号的分析远不止是实现一个计算机程序。事实上，我建议总是*不要*从计算机开始，而是从一支铅笔和一张纸开始！这样更容易专注于算法，而不是编程实现中不可避免出现的障碍。同时，应该记住，实现预期目标的第一个想法往往不是最有效和/或最终将被实施的解决方案。

一个典型的实际工作流程涉及以下步骤：

-   问题定义：人们可能会在数据分析和/或模拟上花费大量时间。但更重要的是提出正确的问题，并确保所识别的问题尚未被其他人解决。
-   确定感兴趣的数据：为此，通常需要进行一些初步实验，和/或对数据分析进行快速的首次尝试。关键因素通常只有在查看一组真实的代表性数据时才会变得明显。
-   数据收集
-   数据导入程序
-   数据质量评估：首先从可视化数据开始。此外，从一个你知道正确结果的范式中收集数据通常真的很有帮助。例如，如果你的实验是关于分析运动的，首先将你的传感器向前、向左和向上移动一个明确的量，并检查你的分析程序是否正确地重现了这些运动的大小和方向。
-   预处理：一般来说，尽可能少地操作你的数据。但如果你意识到数据存在某些问题（例如来自电气环境的 50/60 Hz 噪声），你应该在数据分析的主要部分之前消除这些问题。
-   创建人工数据，其中你绝对知道答案，以测试你的分析程序。
-   将数据分析应用于测量。
-   结果展示

### 1.2 约定与数学基础

将使用以下约定：

#### 1.2.1 符号表示

-   轴索引从 0 开始，(0, 1, 2) 分别对应 (x, y, z) 轴。
-   标量用普通字母表示（例如 a）。
-   列向量用粗体小写字母（例如 **r**）或圆括号书写，三维坐标系的分量标记为 (x, y, z)：

$$\mathbf{r} = \begin{pmatrix} r_x \\ r_y \\ r_z \end{pmatrix}$$

-   向量的长度或“范数”用相同名称但普通字体表示。

$$|\mathbf{r}| = \sqrt{\sum_i r_i^2} = r$$

-   矩阵用粗体大写字母（例如 **R**）或方括号书写。

$$\mathbf{R} = \begin{bmatrix} R_{xx} & R_{xy} & R_{xz} \\ R_{yx} & R_{yy} & R_{yz} \\ R_{zx} & R_{zy} & R_{zz} \end{bmatrix}$$

-   向量和矩阵元素用普通字体书写，索引用下标表示（例如 $r_x$；$R_{yz}$）。
-   与标量的乘法用 * 表示（例如 $\tan(\theta/2) * \mathbf{n}$）。
-   标量向量积和矩阵乘法用 · 表示（例如 $\mathbf{p} \cdot \mathbf{q}$）。
-   需要在计算机上输入的文本用 Courier 字体书写，例如 `plot(x, y)`。
-   命令行条目中的可选文本用 < ... > 表示，例如 `<InstallationDir>`。
-   指代计算机程序和应用程序的名称用斜体书写，例如 *Jupyter*。
-   首次引入新术语或表达时也会使用斜体。
-   需要绝对记住的非常重要的点如下所示：

> 这点很重要！

#### 1.2.2 数学基础

##### 标量积

两个向量 **a** 和 **b** 的标量积定义为

$$\begin{pmatrix} a_x \\ a_y \\ a_z \end{pmatrix} \cdot \begin{pmatrix} b_x \\ b_y \\ b_z \end{pmatrix} = a_x b_x + a_y b_y + a_z b_z = |\mathbf{a}| * |\mathbf{b}| * \cos(\theta) \quad (1.1)$$

标量积 **a**·**b** 对应于向量 **a** 的长度与向量 **b** 在 **a** 上的投影的乘积（图 1.1，左）。因此，如果两个向量垂直（$\theta = \pi/2$），则标量积为 0。

![](img/64690bba7f59195a9557466a1731119a_16_0.png)

##### 矩阵乘法

通常，两个矩阵 **A** 和 **B** 的乘法定义为

$$\mathbf{A} \cdot \mathbf{B} = \mathbf{C} \quad (1.2)$$

其中 $C_{ik} = \sum_j A_{ij} B_{jk}$。

为了便于记忆，可以想“行 * 列”（例如，$C_{12}$ 是“第 1 行乘以第 2 列”），或者记住必须对相邻的索引求和。

这个方程在 Python $\geq$3.5 中可以用运算符“@”表示，当向量被视为单列矩阵时，也可用于矩阵与向量的乘法。$^1$

矩阵乘法在 *numpy* 中实现，这是一个实现向量和数组计算的 Python 包（见图 2.2）。这不仅可以节省大量编码，还可以节省大量时间。例如，在 IPython（见第 2.3 节）中，可以将内部矩阵乘法与手写循环实现进行比较：

```
import numpy as np

A = np.random.randn(500,500)
B = np.random.randn(500,500)

# The IPython magic command "%timeit" measures execution times of commands
%timeit A@B

def calc_me(A, B):
    C = np.zeros(A.shape)
    for ii in range(500):
        for jj in range(500):
            for kk in range(500):
                C[ii,jj] += A[ii,kk]*B[kk,jj]
    return C

%timeit calc_me(A,B)
```

$^1$ 当处理三维或更多维矩阵时，必须小心：@ 运算符调用数组的 __matmul__ 方法，而不是 np.dot，并且这两种方法在维度大于 2 时行为不同！

在我的计算机上，使用“@”的 *numpy* 矩阵乘法比循环快 28,000 倍！

![](img/64690bba7f59195a9557466a1731119a_17_0.png)

图 1.2：基本三角学，虚线代表单位圆。

##### 基本三角学

三角学的基本元素如图 1.2 所示。

##### 复数与欧拉公式

复数有一个实部 $a$ 和一个虚部 $b$。
令 $j = \sqrt{-1}$ 为虚数单位，复数写为

$$c = a + j * b$$

*复共轭* $c^*$ 由下式给出

$$c^* = a - j * b$$

复数通常被可视化为 x/y 平面上的点，实部为 x 分量，虚部为 y 分量。使用这种表示，振荡可以用欧拉公式优雅地描述（图 1.3）：

$$e^{j\omega t} = \cos(\omega t) + j\sin(\omega t)$$

#### 1.2.3 离散信号

*离散信号*是在固定时间点采样的信号。*数字信号*是以有限精度存储的信号。（这可能导致数据分析中的伪影。）实际上，我们在信号分析中处理的所有信号都是离散的数字信号。

![](img/64690bba7f59195a9557466a1731119a_18_0.png)

从离散信号中可获得的信息受到*奈奎斯特定理*的限制：可分辨的最高频率是采样频率的一半。更高的频率可能表现为伪影（见图 1.4）。

### 1.3 配套材料

本书中展示的所有示例和解决方案均可在线获取。这包括代码示例和示例程序、包含额外或扩展信息的 Jupyter 笔记本，以及用于生成许多图形的数据和 Python 代码。它们可以从 github https://github.com/thomas-haslwanter/sapy 下载，并按如下方式组织：

- **data** 运行程序所需的原始数据
- **pictures** 此仓库中使用的图像
- **ipynbs** 包含与 Python 信号处理相关的额外或扩展信息的 Jupyter 笔记本。
- **src/exercise_solutions** 大多数章节末尾呈现的练习的解决方案
- **src/listings** 本书中明确列出的程序
- **src/figures** 用于生成 Python 图形的代码。除非另有说明，Python 图形的源代码可在源文件 F[chapter-#]_[figure-#]_xxx.py 中找到。例如，图 1.4 可以用 F1_4_nyquist.py 中的 Python 代码生成
- **src/code-quantlets** 额外的代码示例。由此类代码量子集生成的图形通过“CQ [quantlet 名称]”引用它们。例如，图 5.24 引用了“CQ bspline_demo.py”
- **tests** src 中代码的测试函数

请务必查看文件 Errata.pdf，该文件将随时更新，以纠正本书出版后发现的任何错误。如果您发现任何新错误，请在 https://github.com/thomas-haslwanter/sapy/issues 报告。

独立于文本中图形的代码示例标记如下：

![](img/64690bba7f59195a9557466a1731119a_18_1.png)

![](img/64690bba7f59195a9557466a1731119a_19_0.png)

图 1.4：**上图：** 当信号频率低于奈奎斯特频率时，重要的信号特征得以保留。**下图：** 当信号频率高于奈奎斯特频率时，记录的数据会发生混叠，重要的信号分量丢失，并引入伪影。

*github* 上的包称为*仓库*，可以轻松复制到您的计算机：当您的计算机上安装了 git 时，只需在命令终端中输入 `git clone https://github.com/thomas-haslwanter/sapy.git`（此处为上述信号处理的仓库名称），整个仓库——代码和数据——将被“克隆”到您的系统。（有关 *git*、*github* 和代码版本控制的更多信息，请参见第 12.2 节。）或者，您可以从那里下载 ZIP 存档到您的本地系统。

### 1.4 练习

1. **矩阵乘法**
   拿一张纸，尝试写下以下问题的解：
   (a) $(1 \quad 2) \cdot \begin{pmatrix} 3 \\ 4 \end{pmatrix}$
   (b) $\begin{pmatrix} 3 \\ 4 \end{pmatrix} \cdot (1 \quad 2)$
   (c) $(1 \quad 2) \cdot (3 \quad 4)$

   完成后，尝试在 Python 中执行它们并检查您的结果。

# 第 2 章

## Python

Python 是免费的，一致且完全面向对象，并且拥有大量（免费的）科学工具箱（例如 http://www.scipy.org/）。它被 Google、NASA 和许多其他公司使用。有关 Python 的信息可以在 http://www.python.org/ 找到。如果您想将 Python 用于科学应用，目前最好的入门方式是使用 Python 发行版，例如 WinPython 或 Continuum Analytics 的 Anaconda。这些发行版是免费的，并包含基于 Python 的完整科学和工程开发软件，用于数值计算、数据分析和数据可视化。它们还附带 Qt 图形用户界面和交互式科学/开发环境 Spyder。如果您已经有使用 Matlab 的经验，文章 NumPy for Matlab Users (https://numpy.org/devdocs/user/numpy-for-matlab-users.html) 提供了两种语言之间相似性和差异的概述。

![](img/64690bba7f59195a9557466a1731119a_20_0.png)

图 2.1：Python 标志。

Python 是一种非常高级的动态面向对象编程语言（图 2.1）。它旨在易于编程和易于阅读。它始于 1980 年，此后在从 Web 开发、系统管理到科学和工程等广泛领域获得了巨大的普及。Python 是开源的，并已成为最成功的编程语言之一。我从其他编程语言转向 Python 有三个原因：

1. 它是我所知道的最优雅的编程语言。
2. 它是免费的。
3. 它功能强大。

### 2.1 入门

#### 2.1.1 发行版和包

Python 核心发行版仅包含通用编程语言的基本功能。图 2.2 显示了本书中使用的最重要 Python 包的模块化结构。Python 本身是一种解释型编程语言，没有针对向量或矩阵操作或绘图进行优化。扩展 Python 能力的包必须显式加载。最重要的科学

## 2.1. 入门

常用的应用程序包括 *numpy*，它使得向量和矩阵运算快速高效；以及 *matplotlib*，这是最常用的图形输出包。*scipy* 包含重要的科学算法。而 *pandas* 已被广泛用于统计数据分析。它提供了 *DataFrames*，这是一种带标签的二维数据结构，使数据处理更加灵活和直观。

*IPython* 提供了交互式数据分析的工具，而 *Jupyter* 为 *IPython* 提供了不同的前端界面。*IPython* 让你可以快速显示图形、更改目录、探索工作空间、提供命令历史记录等。

为了方便使用 Python，所谓的 *Python 发行版* 收集了最重要软件包的匹配版本，我强烈（！）建议在入门时使用这些发行版之一。否则，很容易被海量的 Python 软件包所淹没。我最喜欢的 Python 发行版有：

- *WinPython*，推荐给 Windows 用户。撰写本文时，最新版本为 3.9.2
  https://winpython.github.io/
- *Anaconda*，由 Continuum 提供。适用于 Windows、Mac 和 Linux。撰写本文时，最新的 *Anaconda* 版本是 2020.11，使用 Python 3.8。
  https://www.anaconda.com/products/individual

我目前使用的是 *WinPython*，它是免费且可定制的。*Anaconda* 也可以在 Mac OS 和 Linux 下运行，并且对教育用途免费。
本书中的 Python 代码示例要求 Python 版本 ≥3.6。

![](img/64690bba7f59195a9557466a1731119a_21_0.png)

图 2.2：用于信号处理的最重要 Python 包的结构。

本书包含的程序已在 Windows (Python 3.8.8) 和 Linux (Python 3.7.4) 下测试过。测试过的程序版本号为：

- *Python 3.8.8* ... 基础 Python 安装，
- *ipython 7.21.0* ... 用于交互式工作。
- *numpy 1.20.1+mkl* ... 用于处理向量和数组。
- *scipy 1.6.1* ... 所有必要的科学算法
- *matplotlib 3.3.4* ... 用于绘图和可视化的事实标准模块。
- *pandas 1.2.3* ... 为 Python 添加了 *DataFrames*（想象一下功能强大的电子表格）。
- *Jupyter 1.0.0* ... 用于交互式工作环境，例如 *JupyterLab*、*Jupyter Notebook* 或 *Qt Console*

所有这些软件包都包含在 *WinPython* 和 *Anaconda* 发行版中。个别应用程序可能需要的额外软件包，可以使用 `pip` 或 `conda` 轻松安装。

##### PyPI—Python 软件包索引

Python 软件包索引 (*PyPI*) ([https://pypi.org/](https://pypi.org/)) 是一个 Python 编程语言的软件仓库，包含超过 300,000 个项目！

可以从 Windows 命令提示符 (`cmd`) 或 Linux `终端` 轻松安装来自 *PyPI* 的软件包：

```
pip install <package>
```

要更新软件包，请使用：

```
pip install <package> -U
```

要获取计算机上安装的所有 Python 软件包列表，请输入：

```
pip list
```

*Anaconda* 使用 `conda`，一个更强大的安装管理器。但 `pip` 也适用于 *Anaconda*。

#### 2.1.2 Python 的安装

虽然 Python 和所需的软件包可以手动安装，但通常从一个完整的 Python 发行版开始要容易得多。

##### 在 Windows 下

*WinPython* 和 *Anaconda* 的安装都不需要管理员权限。

**WinPython** 在下文中，我假设 `<WinPythonDir>` 是 *WinPython* 的安装目录。

> **提示：** 不要将 *WinPython* 安装到 Windows 程序目录（通常是 `C:\Program Files` 或 `C:\Program Files (x86)`），因为这可能导致在执行 *WinPython* 时出现权限问题。

- 从 [https://winpython.github.io/](https://winpython.github.io/) 下载 WinPython。
- 运行下载的 `.exe` 文件，并将 *WinPython* 安装到你选择的 `<WinPythonDir>` 中。（在我自己的系统上，我将所有不修改 Windows 注册表的程序，如 *WinPython*、`vim`、`ffmpeg` 等，都放在一个名为 `C:\Programs` 的文件夹中。）
- 安装后，对你的 *Windows 环境* 进行更改，方法是输入 `Win -> env -> Edit environment variables for your account`（注意这与系统环境不同！）：
- 将目录
  `<WinPythonDir>\python-3.8.1.amd64;`
  `<WinPythonDir>\python-3.8.1.amd64\Scripts\;`
  添加到你的 PATH 中。（这使得 Python 和 *IPython* 可以从标准的 *Windows* 命令行访问，通过输入 Win+cmd 可以快速打开。）
- 从 PATH 中移除默认的 `%USERPROFILE%\AppData\Local\Microsoft\Windows Apps`（因为它包含一个误导性的 python.exe 链接）。
- 如果你确实有管理员权限，你应该激活
  `<WinPythonDir>\WinPython Control Panel.exe -> Advanced -> Register Distribution.`
  （这会将 .py 文件与此 Python 发行版关联起来。）

##### Anaconda

- 从 https://www.anaconda.com/distribution/ 下载 *Anaconda*。
- 按照网页上的安装说明进行操作。在安装过程中，允许 *Anaconda* 对你的环境 PATH 进行建议的修改。
- 安装后：在 *Anaconda Launcher* 中，点击 *update*（在应用程序旁边），以确保你运行的是最新版本。

**安装额外的软件包** 当我遇到安装额外软件包的困难时，Christoph Gohlke 提供的预编译软件包多次拯救了我，可在 http://www.lfd.uci.edu/~gohlke/pythonlibs/ 获取：从那里你可以下载适用于你当前 Python 版本的 [xxx].whl 文件，然后只需使用 `pip install [xxx].whl` 即可安装。

##### 在 Linux 下

以下过程适用于 *Linux Mint 20.1*：

- 下载最新版本的 *Anaconda*。
- 打开终端，并导航到下载文件的位置。
- 使用 `bash Anaconda[xx]-y.y.y-Linux-x86.sh` 安装 *Anaconda*
- 使用 `sudo apt-get update` 更新你的 Linux 安装

##### 注意事项

- 如果你选择一个用户可写的安装位置，例如 ~/Anaconda，则不需要 root 权限来安装 *Anaconda*。
- 自解压完成后，你应该将 *Anaconda* 二进制目录添加到你的 PATH 环境变量中。
- 由于所有 *Anaconda* 都包含在一个目录中，卸载 *Anaconda* 很简单：你只需删除整个安装位置目录。
- 如果仍然存在任何问题，Mac 和 Unix 用户应该查阅 Johansson 的安装提示：https://github.com/jrjohansson/scientific-python-lectures。

##### 在 Mac OS X 下

- 访问 https://www.anaconda.com/distribution/
- 选择 Mac 安装程序（确保选择 *Mac OS X Python 3.x Graphical Installer*，并按照此按钮旁边列出的说明操作。
- 安装后：在 *Anaconda Launcher* 中，点击 *update*（在应用程序旁边），以确保你运行的是最新版本。

安装后，*Anaconda* 图标应出现在桌面上。不需要管理员密码。这个下载的 *Anaconda* 版本包括 *Jupyter notebook*、*Jupyter QtConsole* 和 IDE *Spyder*。

要查看你的安装中包含哪些软件包（例如 *numpy*、*scipy*、*matplotlib*、*pandas* 等），请查阅适用于你的 Python 版本的 *Anaconda Package List*。例如，Python 安装程序可能不包含 *seaborn*。要添加额外的软件包，例如 *seaborn*，请打开终端并输入 `pip install seaborn`。

#### 2.1.3 Python 资源

我最喜欢的 Python 科学应用入门书是 Scopatz 和 Huff [2015]。然而，那本书没有提供任何关于信号处理的信息。如果你有一些编程经验，你正在阅读的这本书可能就是你开始进行数据信号分析所需要的全部。如果需要，可以在网上找到非常好的补充信息，那里有教程和优秀的免费书籍。以下链接都是开始使用 Python 的推荐信息来源：

- *Python Scientific Lecture Notes* 如果你不读其他任何东西，请读这个！(http://scipy-lectures.org/)
- *NumPy for Matlab Users* 如果你有 Matlab 经验，请从这里开始。(https://numpy.org/doc/stable/user/numpy-for-matlab-users.html; 也请查看 http://mathesaurus.sourceforge.net/matlab-numpy.html)
- *Lectures on scientific computing with Python* 来自 JR Johansson 的优秀 *Jupyter notebooks*。(https://github.com/jrjohansson/scientific-python-lectures)
- *The Python tutorial* 官方介绍。(http://docs.python.org/3/tutorial)

在开发新代码时遇到问题，大多数时候我只是谷歌搜索；主要参考官方 Python 文档页面和 http://stackoverflow.com。此外，我发现 Python 用户群出奇地活跃和乐于助人！

#### 2.1.4 一个简单的 Python 程序

##### Hello World

**Python Shell** 启动 Python 最简单的方法是在命令行输入 `python`。（当我说 *命令行* 时，在 *Windows* 中指的是通过 `cmd` 启动的命令提示符，在 *Linux* 或 *Mac OS X* 中指的是终端。）然后你就可以开始执行 Python 命令了，例如将 "Hello World" 打印到屏幕的命令：`print('Hello World')`。在我的 Windows 计算机上，这会输出

### 2.2 科学Python编程的要素

#### 2.2.1 Python数据类型

Python提供了多种强大的数据结构，熟悉它们会大有裨益。最常见的有：

- 列表，用于组合相同类型的对象。
- Numpy数组，用于处理数值数据。（numpy也提供了`np.matrix`数据类型。但根据我的经验，`np.array`才是首选，因为许多数值和科学函数不接受矩阵格式的输入数据。）
- 元组，用于组合不同类型的对象。
- 字典，用于命名的、结构化的数据集。
- Pandas DataFrame，用于数据的简单导入导出以及统计数据分析。

对于简单程序，你主要会使用列表和数组。字典用于将相关信息分组在一起。元组则主要用于从函数返回多个参数。

**列表 [ ]** 列表通常用于收集相同类型的项目（数字、字符串等）。它们是“可变的”，即其元素可以被修改。
注意，“+”运算符用于连接列表。

```
In [4]: myList = ['abc', 'def', 'ghij']

In [5]: myList.append('klm')

In [6]: myList
Out[6]: ['abc', 'def', 'ghij', 'klm']

In [7]: myList2 = [1,2,3]

In [8]: myList3 = [4,5,6]

In [9]: myList2 + myList3
Out[9]: [1, 2, 3, 4, 5, 6]
```

**数组 [ ]** *向量*和*矩阵*，用于数值数据操作。在*numpy*中定义。注意，向量和一维数组是不同的：向量不能转置！对于数组，“+”运算符将对应元素相加；而数组方法`*.dot*`执行标量乘法。（从Python 3.5开始，标量乘法也可以使用运算符“@”执行。）

```
In [10]: myArray2 = np.array(myList2)

In [11]: myArray3 = np.array(myList3)

In [12]: myArray2 + myArray3
Out[12]: array([5, 7, 9])

In [13]: myArray2.dot(myArray3)
Out[13]: 32

In [14]: myArray2 @ myArray3
Out[14]: 32
```

**元组 ( )** 不同事物的集合。一旦创建，元组就不能被修改。（当我刚开始使用Python时，这确实让我很困扰。但由于我几乎只使用元组从函数返回参数，所以这实际上并没有成为真正的限制。）

```
In [1]: import numpy as np

In [2]: myTuple = ('abc', np.arange(0,3,0.2), 2.5)

In [3]: myTuple[2]
Out[3]: 2.5
```

**字典 { }** 字典是无序的（*键/值*）内容集合，其中内容通过`dict['key']`来访问。字典可以使用`dict`命令创建，也可以使用花括号`{...}`创建：

```
In [15]: myDict = dict(one=1, two=2, info='some information')

In [16]: myDict2 = {'ten':1, 'twenty':20,
    'info':'more information'}

In [17]: myDict['info']
Out[17]: 'some information'

In [18]: myDict.keys()
Out[18]: dict_keys(['one', 'info', 'two'])
```

**DataFrame** 为处理命名的、统计数据而优化的数据结构。在*pandas*中定义。（参见第2.2.4节。）

#### 2.2.2 索引和切片

Greg Hewgill在*stackoverflow*<sup>1</sup>上很好地总结了Python列表、元组或*numpy*数组中寻址单个元素的规则：

```
a[start:end] # 从start到end-1的项目
a[start:]    # 从start到数组末尾的项目
a[:end]      # 从开头到end-1的项目
a[:]         # 整个数组的副本
```

还有一个*步长*值，可以使用，例如上面的：

```
a[start:end:step] # 从start到不超过end，按步长
```

需要记住的关键点是索引从0开始，*而不是*从1开始；并且:end值表示*不在*所选切片中的第一个值。因此，差值end - start就是所选元素的数量（如果步长为1，这是默认值）。
start或end可以是负数。在这种情况下，计数从数组末尾开始，而不是从开头开始。所以：

```
a[-1]    # 数组中的最后一个项目
a[-2:]   # 数组中的最后两个项目
a[:-2]   # 除最后两个项目外的所有项目
```

因此，a[:5]给你前五个元素（图2.3中的*Hello*），而a[-5:]给你最后五个元素（*World*）。

#### 2.2.3 Numpy向量和数组

*numpy*是使数字处理变得高效的Python模块。通常这样导入：

```
import numpy as np
```

默认情况下，它生成向量。最常用于生成数字的命令是：

**np.zeros** 生成包含零的numpy数组。注意它只接受一个(!)输入。如果你想生成一个零矩阵，这个输入必须是一个元组或列表，包含行数/列数！

然而，大多数情况下，更推荐从第2.3节详细描述的IPython/Jupyter Qt控制台开始。Qt控制台是一个交互式编程环境，提供了许多优势。例如，当你在Qt控制台中输入`print(`时，你会立即看到关于`print`命令可能输入参数的信息。

**Python模块**是扩展名为.py的文件，用于将Python命令存储在文件中以供后续使用。让我们创建一个名为`helloWorld.py`的新文件，其中包含以下行：

```
print('Hello World')
```

现在可以通过在命令行输入`python helloWorld.py`来执行此文件。在Windows上，你实际上可以通过双击文件来运行它，或者如果扩展名.py与本地Python安装相关联，只需输入`helloWorld.py`。在Linux和Mac OS X上，过程稍微复杂一些。在那里，文件需要包含一个额外的第一行，指定Python安装的路径。

```
#!/usr/bin/python
print('Hello World')
```

在这两个系统上，你还需要通过输入以下命令使文件可执行：

```
chmod +x helloWorld.py
```

然后才能用`helloWorld.py`运行它。

# square_me

为了增加复杂性，让我们编写一个Python模块，其中包含一个函数定义，并打印出从零到五的数字的平方。我们将文件命名为`L2.1_square_me.py`，它包含以下行：

```
清单 2.1: square_me.py
1 # 此文件显示从0到5的数字的平方。
2 
3 def squared(x=10):
4     return x**2
5 
6 for ii in range(6):
7     print(ii, squared(ii))
8 
9 print( squared() )
```

让我逐行解释这个文件中发生的事情：

1. 第一行以“#”开头，表示注释行。
3–4 这两行定义了函数`squared`，它接受变量`x`作为输入，并返回该变量的平方（`x**2`）。如果函数在没有输入的情况下被调用，`x`默认设置为10。这种表示法使得定义函数输入的默认值非常简单。

**注意：** 函数的范围由缩进定义！这是许多Python程序员喜爱的一个特性，但新来者常常觉得有点困惑。这里最后缩进的行是第4行，它结束了函数定义。

6–7 这里程序循环遍历前6个数字。for循环的范围也是由代码的缩进定义的。
在第7行，每个数字及其对应的平方被打印到输出。

9 这个命令没有缩进，因此在for循环结束后执行。它测试使用“()”的函数调用（使用x的默认参数）是否也有效，并打印结果。

**注意：**

- 由于Python从0开始，第6行的循环包括从0到5的六个数字。
- 与某些其他语言不同，Python区分函数调用的语法和数组等元素寻址的语法：函数调用，如第7行所示，用圆括号（`(...)`）表示；而数组或向量的单个元素则用方括号`[...]`寻址。

#### 2.2.4 Pandas DataFrames

*pandas* (http://pandas.pydata.org/) 是一个广泛使用的 Python 包，它提供了适用于统计分析和数据操作的数据结构。它还增加了便于数据输入、数据组织和数据操作的功能。*pandas* 通常通过以下方式导入：

```python
import pandas as pd.
```

官方 pandas 文档包含一个非常好的“入门”部分：https://pandas.pydata.org/docs/getting_started/。

##### DataFrames 的基本语法

特别是在统计数据分析（可理解为“数据科学”）中，*面板数据结构*（→ “Pandas”）已被证明非常有用。为了在 Python 中处理这种带标签的数据，*pandas* 引入了所谓的 *DataFrame* 对象。DataFrame 是一个二维的带标签数据结构，其列可以包含不同类型的数据。你可以将其想象成电子表格或 SQL 表（见图 2.4）。DataFrame 是最常用的 *pandas* 对象。

![](img/64690bba7f59195a9557466a1731119a_31_0.png)

对于统计分析，当 *pandas* 与 *statsmodels* (https://www.statsmodels.org/) 包结合使用时，其功能会变得非常强大。

*Pandas* DataFrames 相比 *numpy* 数组具有一些明显的优势：

- numpy 数组要求数据是同质的。相比之下，pandas DataFrame 的每一列可以包含不同的数据类型（浮点数、整数、字符串、日期时间等）（图 2.5）。
- Pandas 内置了许多常见数据处理应用的功能：例如，简便的分组语法、简便的连接（在 pandas 中也非常高效）、滚动窗口等。
- DataFrame 允许通过列名来访问数据，这有助于你更好地跟踪数据。

此外，*pandas* 拥有出色的数据输入和输出工具。
让我从一个具体例子开始，创建一个包含三列的 DataFrame，列名分别为 “Time”、“x” 和 “y”：

```python
import numpy as np
import pandas as pd

t = np.arange(0, 10, 0.1)
x = np.sin(t)
y = np.cos(t)

df = pd.DataFrame({'Time':t, 'x':x, 'y':y})
```

在 Pandas 中，行通过索引访问，列通过列名访问。要仅访问第一列，你有两种选择：

![](img/64690bba7f59195a9557466a1731119a_32_0.png)

```python
df.Time
df['Time']
```

要同时提取两列，将变量名放入一个列表中。使用以下命令，将生成一个新的 DataFrame `data`，其中包含 Time 和 y 两列：

```python
data = df[['Time', 'y']]
```

读入数据后，检查数据是否正确读入是一个好习惯。可以使用以下命令显示前几行或后几行：

```python
data.head()
data.tail()
```

例如，以下语句显示第 5 到 10 行（注意这是 6 行）：

```python
data[4:10]
```

因为 10 − 4 = 6。（我知道，数组索引需要一些时间来适应。对我来说，将索引视为指向元素的指针，并且它们从 0 开始，这很有帮助。）
DataFrame 的处理方式与 numpy 数组的处理方式有些不同。例如，可以同时访问（编号的）行和（带标签的）列，如下所示：

```python
df[['Time', 'y']][4:10]
```

可以通过应用 `iloc` 方法使用标准的行/列表示法：

```python
df.iloc[4:10, [0,2]]
```

最后，有时我们希望直接访问数据，而不是 DataFrame。这可以通过以下方式实现：

```python
data.values
```

如果所有数据类型相同，它将返回一个 numpy 数组。

##### 注意：数据选择

虽然 pandas 的 DataFrames 与 numpy 数组相似，但它们的设计理念不同。numpy 语法源于 n 维矩阵的数学描述。相比之下，pandas 起源于面向列的数据库信息的数据分析。你应该注意两者之间的一些差异：

- numpy 首先处理“行”。例如，`data[0]` 是数组的第一行。
- pandas 从列开始。例如，`df['values'][0]` 是列 'values' 的第一个元素。
- 如果 DataFrame 有带标签的行，可以使用 `df.loc['row_label']` 提取例如行标签为 “row_label” 的行。如果想通过行号访问某一行，例如第 “15” 行，可以使用 `df.iloc[15]`。并且 `iloc` 可用于访问“行/列”，例如 `df.iloc[2:4,3]`。
- 行切片也有效，例如 `df[0:5]` 表示前 5（！）行。一个有时令人困惑的惯例是，如果你想切出单行，例如第 “5” 行，你必须使用 `df[5:6]`。`df[5]` 会引发错误！

代码：show_pandas.py（附录 A）演示了 pandas 处理缺失数据和“分组”数据项的一些强大功能。

---

In [1]: import numpy as np

In [2]: np.zeros(3) # 默认情况下，numpy 函数生成 1D 向量
Out[2]: array([ 0.,  0.,  0.])

In [3]: np.zeros( (2,3) )
Out[3]: array([[ 0.,  0.,  0.],
       [ 0.,  0.,  0.]])

**np.ones** 生成包含 1 的 numpy 数组。

**np.random.randn** 生成正态分布的数字，均值为 0，标准差为 1。要生成可重现的随机数，你必须指定随机数生成的起点，例如使用 `np.random.seed(...)`，并传入一个你选择的整数。

**np.arange** 生成一系列数字。参数可以是 `start`、`end`、`steppingInterval`。注意，结束值是不包含在内的！虽然这有时可能有点麻烦，但它有一个优点，即可以轻松生成连续序列，没有重叠，也不会遗漏任何数据点：

In [4]: np.arange(3)
Out[4]: array([0, 1, 2])

In [5]: xLow = np.arange(0, 3, 0.5)
In [6]: xHigh = np.arange(3, 5, 0.5)

In [7]: xLow
Out[7]: array([ 0.,  0.5,  1.,  1.5,  2.,  2.5])

In [8]: xHigh
Out[8]: array([ 3.,  3.5,  4.,  4.5])

**np.linspace** 生成线性间隔的数字。

In [9]: np.linspace(0, 10, 6)
Out[9]: array([  0.,   2.,   4.,   6.,   8.,  10.])

**np.array** 从给定的数值数据生成 numpy 数组，是输入小矩阵的便捷方式。

In [10]: np.array([[1,2], [3,4]])
Out[10]: array([[ 1,  2],
       [ 3,  4]])

有一些 Python 特有的要点值得注意：

**矩阵** 就是“列表的列表”。因此，矩阵的第一个元素给出第一行，第二个元素给出第二行，依此类推：

In [11]: Amat = np.array([ [1, 2],
                        [3, 4] ])

In [12]: Amat[0]
Out[12]: array([1, 2])

**警告：** 向量与一维矩阵不同！这是 Python 中少数不直观的特性之一（至少对我来说是这样），并且可能导致难以发现的错误。例如，向量不能转置，但矩阵可以。

In [13]: x = np.arange(3)

In [14]: Amat = np.array([ [1,2], [3,4] ])

In [15]: x.T == x
Out[15]: array([ True,  True,  True])
# 这表明向量仍然是向量，
# 使用 ".T" 进行转置对其形状没有影响

In [16]: Amat.T == Amat
Out[16]: array([[ True, False],
               [False,  True]])

**np.r_** 用于快速构建小行向量的有用命令。但我只用它来快速尝试。在我的程序中，我更喜欢更清晰但等效的 `np.array([...])`。

In [17]: np.r_[1,2,3]
Out[17]: array([1, 2, 3], dtype=int32)

**np.c_** 用于快速构建小列向量的有用命令。注意，列向量也可以使用 `np.newaxis` 命令生成：

In [18]: np.c_[[1.5,2,3]]  # 注意双括号！
Out[18]:
array([[1.5],
       [2. ],
       [3. ]])

In  [19]: x[:, np.newaxis]
Out [19]:
array([[0],
       [1],
       [2]])

**np.atleast_2d** 将向量（不能转置，见上文）转换为相应的二维数组（可以转置）：

In [20]: x = np.arange(5)

In [21]: x
Out[21]: array([0, 1, 2, 3, 4])

In [22]: x.T
Out[22]: array([0, 1, 2, 3, 4])  # 对 1D 向量无效

In [23]: x_2d = np.atleast_2d(x)

In [24]: x_2d.T
Out[24]:
array([[0],
       [1],
       [2],
       [3],
       [4]])

**np.column_stack** 一个生成列矩阵的优雅命令：

In [25]: x = np.arange(3)

In [26]: y = np.arange(3,6)

In [27]: np.column_stack( (x,y) )
Out[27]:
array([[0, 3],
       [1, 4],
       [2, 5]])

#### 2.2.5 Python 文档

你应该**始终**为你编写的代码编写文档——即使你只是编写一个小程序！我曾多次惊讶地发现，我不得不回头修改那些我以为“再也不需要”的代码。而且，如果没有包含注释，我常常很难理解自己的代码。关于 Python 推荐最佳实践的完整概述可以在 https://pep8.org/ 找到。这里在清单 2.2 中给出了一个简短的应用示例。请注意，在函数定义中使用了所谓的“类型提示”来指示输入和返回类型。这些是可选的，但能使代码更易于阅读和理解。

```
清单 2.2: python_module.py

1 """ Python 函数演示 """
2
3 # 作者:    Thomas Haslwanter
4 # 日期:      2020年6月
5
6 # 导入标准包
7 import numpy as np
8 from typing import Tuple
9
10
11 def income_and_expenses(data : np.ndarray) -> Tuple[float, float]:
12     """查找正数的总和以及负数的总和。
13
14     参数
15     ----------
16     data : numpy 数组 (:,n)
17             收入和支出的账户交易
18
19     返回值
20     -------
21     income : 收入交易的总和
22     expenses : 支出账户交易的总和
23     """
24
25     income = np.sum(data[data>0])
26     expenses = np.sum(data[data<0])
27
28     return (income, expenses)
29
30
31 if __name__=='__main__':
32     testData = np.array([-5, 12, 3, -6, -4, 8])
33
34     # 如果现实中的银行也这么好就好了 ;)
35     if testData[0] < 0:
36         print('您的第一笔交易是亏损，将被丢弃。')
37         testData = np.delete(testData, 0)
38     else:
39         print('恭喜：您的第一笔交易是盈利！')
40
41     (my_income, my_expenses) = income_and_expenses(testData)
42     print(f'您赚取了 {my_income:5.2f} 欧元，花费了 {-my_expenses:5.2f} 欧元。')
```

下面将详细描述这段代码中发生的事情。

#### 2.2.6 函数、模块和包

Python 有三个不同层次的模块化：

**函数**由关键字 `def` 定义，可以在 Python 中的任何位置定义。它返回 `return` 语句中的对象，通常位于函数末尾。

**模块**是扩展名为“.py”的文件。模块可以包含函数和变量定义，以及有效的 Python 语句。

**包**是包含多个 Python 模块的文件夹，并且必须包含一个名为 `__init__.py` 的文件。例如，*numpy* 就是一个 Python 包。由于包主要用于组织大量模块，本书将不对其进行讨论。

##### 函数

函数是一组接受输入、执行特定计算并产生输出的语句。其思想是将常用或重复执行的任务组合成一个函数，这样我们就不必为不同的输入一遍又一遍地编写相同的代码，而是可以调用该函数。在 Python 中，可以使用 `def` 命令在程序中的任何位置声明函数。
清单 2.2 中的示例展示了如何定义和使用函数。

- 1: 模块头。
- 3/4: 作者和日期信息（应与模块头分开）。²
- 6–8: 由于该模块需要 *numpy*，因此必须导入它。为了将书写量减至最少，通常将其称为 `np`。来自 `typing` 包的 `Tuple` 命令将用于后续函数的“类型提示”。类型提示提供了函数所使用对象类型及其返回值的提示。它们是可选的，但能提高代码的可读性。
- 9/10: 在函数定义前保留 2 个空行
- 11: 函数签名
- 12–23: 描述函数的注释。还应包括函数所接受参数的信息以及返回元素的信息。
- 25–28: 函数定义。请注意，在 Python 中，函数块是由缩进定义的，而不是由任何括号或 *end* 语句！这是让许多 Python 新手感到困惑的特性，但它确实有助于保持代码清晰和格式良好。重要提示：Python 区分制表符和等量的空格。这可能导致难以检测的错误，因此请使用能自动将制表符转换为空格的优秀 IDE！
- 25:
    - 求和命令来自 *numpy*，因此必须在其前面加上 `np`。
    - 在 Python 中，函数参数用圆括号 ( . . . ) 表示，而列表、元组、向量和数组的元素用方括号 [ . . . ] 表示。
    - 在 *numpy* 中，你可以使用索引（参见第 35 行）或布尔数组（第 25–26 行）来选择数组的元素。
- 28: Python 也使用圆括号来形成元素组，即所谓的 *元组*。而 `return` 语句执行显而易见的操作：从函数返回元素。

> ²在本书的其余部分，为了保持程序清单更紧凑，将省略“作者/日期”信息。

- 31: 这里引入了 Python 的许多新方面：
    - 与函数定义一样，`if` 循环或 `for` 循环使用缩进来定义其上下文。
    - 大多数 Python 程序员遵循的一个惯例是，为应被视为 Python 代码非公共部分的变量或方法添加下划线前缀，例如 `_geek` 或 `__name__`。
    - 这里我们检查名为 `__name__` 的变量，该变量由 Python 解释器自动生成，并指示模块评估的上下文。如果模块作为 Python 脚本运行，`__name__` 会自动设置为 `__main__`。但如果模块被导入（例如参见清单 2.3），它会被设置为导入模块的名称。这样就可以向函数添加仅在模块执行时使用，而当该模块的函数被其他模块导入时不使用的代码（见下文）。这是测试在同一模块中定义的函数的好方法。
- 32: 定义一个 `numpy` 数组。
- 41: 从函数 `income_and_expenses` 作为元组返回的两个元素可以立即赋值给两个不同的 Python 变量，这里是 `(my_income, my_expenses)`。
- 42: 虽然有多种方法可以生成格式化字符串，但 Python 3.6 引入的“f-strings”可能是最优雅的：花括号 `{}` 表示将要插入的值。冒号后的可选表达式包含格式化语句：这里 `:5.2f` 表示“将此数字表示为浮点数，共 5 位数字，其中 2 位在小数点后”。³ 然后将相应的值传递到 f-strings 中以进行格式化输出。

##### 模块

要从命令行执行模块 `L2_2_python_module.py`，请输入 `python L2_2_python_module.py`。在 Windows 中，如果扩展名“.py”与 Python 程序关联，只需双击模块，或在命令行输入 `python_module.py` 即可。在 *WinPython* 中，扩展名“.py”与 Python 函数的关联可以通过 *WinPython Control Panel.exe* 的菜单 *Advanced* 中的命令 *Register Distribution ...* 来设置。

要在 *IPython* 中运行模块，请使用魔术函数 `%run`

```
In [56]: %run L2_2_python_module
您的第一笔交易是亏损，将被丢弃。
您赚取了 23.00 欧元，花费了 10.00 欧元。
```

请注意，你必须位于定义该函数的目录中，或者必须提供完整的路径名。

如果你想使用在不同模块中定义的函数或变量，你必须导入该模块。这可以通过三种不同的方式完成。对于以下示例，假设另一个模块名为 `new_module.py`，我们想要的函数是 `new_function`。

- `import new_module`：然后可以通过 `new_module.new_function()` 访问该函数。

³https://pyformat.info/ 包含 Python 中格式化输出的所有详细信息。

### 2.3 IPython/Jupyter——交互式编程环境

#### 2.3.1 概述

##### IPython

良好的源代码开发工作流程对编码效率有着巨大影响。对我而言，编写新代码最高效的方式如下：先在纸上理清所有算法，然后在 *IPython* (http://ipython.org/) 中交互式地逐步实现各个步骤。*IPython* 提供了一个针对 Python 交互式计算优化的编程环境，类似于 Matlab 的命令行。它具备命令历史记录、交互式数据可视化、命令补全以及众多功能，使得尝试代码变得快速而便捷。

虽然 IPython 也可以在终端环境中运行，但其全部功能在 *Jupyter* 中才能得以充分发挥。

##### Jupyter

2013 年，*IPython Notebook*——一个基于浏览器的 Python 前端——在 Python 社区中成为分享研究成果和结果的流行方式。2015 年，该前端的开发成为独立项目，称为 *Project Jupyter* (https://jupyter.org/)。如今，*Jupyter* 不仅可用于 Python，还可用于 *Julia*、*R* 以及超过 100 种其他编程语言。

Jupyter 提供的最重要接口包括：

- Qt 控制台
- Jupyter Notebook
- JupyterLab

它们可以通过以下命令从终端启动：

```
jupyter [viewer]
```

其中 viewer 可以是 qtconsole、notebook 或 lab。

##### Qt 控制台

*Qt 控制台*（见图 2.6）是我首选的编码启动方式，尤其适合用于确定正确的命令语法。它能提供命令语法的即时反馈，并对命令、文件名和变量名提供良好的文本补全功能。

##### Jupyter Notebook

Jupyter Notebook 是一个基于浏览器的界面，特别适合教学、文档编写和协作。它允许你将结构化布局、流行的 LaTeX 格式公式和图像结合起来，并可以包含生成的图形、视频以及 Python 命令的输出（见图 2.7）。诸如 *plotly* (https://plot.ly/) 或 *bokeh* (https://bokeh.org/) 等包正是基于此类浏览器优势构建的，使得在 Jupyter Notebooks 中轻松构建交互式界面成为可能。

本书附带的代码示例也以 *Jupyter Notebooks* 形式提供，可从 https://github.com/thomas-haslwanter/sapy 下载。

##### JupyterLab

*Jupyterlab* 是 *Jupyter Notebook* 的后继者。如图 2.8 所示，它扩展了 *Notebook* 的功能，增加了非常实用的能力，如文件浏览器、便捷的命令和快捷方式访问、灵活的图像查看器等。文件格式与 *Notebook* 保持相同，两者均保存为 .ipynb 文件。

#### 2.3.2 Qt 控制台初体验

数据分析的一个重要方面是交互式地可视化检查数据。我个人更倾向于在 *Jupyter* Qt 控制台中开始数据分析。

我通过命令行使用命令 `jupyter qtconsole` 启动我的 *IPython* 会话。（在 *WinPython* 下：如果从 cmd 控制台启动 *Jupyter* 遇到问题，请改用 *WinPython Command Prompt*——它本质上是一个设置了环境变量的命令终端，以便 Python 能被轻松找到。）

为了开始使用 Python 和 *IPython*，让我逐步讲解图 2.9 中的 *IPython* 会话：

- *IPython* 启动时会列出所使用的 *IPython* 和 Python 版本。
- **In [1]:** 第一条命令导入所需的 Python 包。注意，通过按 CTRL+Enter 可以执行多行命令。（命令序列将在下一个空行后执行。）
- **In [2]:** 命令 `t = np.arange(0,10,0.1)` 生成一个从 0 到 10、步长为 0.1 的向量。`arange` 是 *numpy* 包中的一个命令。
- **In [3]:** 计算 omega。注意，pi 的值仅在 *numpy* 中定义，在 Python 中并不存在！
- **In [4]:** 由于 `t` 是一个向量，而 `sin` 是来自 `numpy` 的函数，因此会自动为 `t` 的每个值计算正弦值。
- **In [5]:** IPython 的“魔法”命令 `pwd` 代表“打印工作目录”，其功能正是如此。另一个“魔法”命令是 `cd`。在 Python 脚本中，更改当前文件夹必须使用 `os.chdir()`。然而，交互式计算中常见的任务，如更改目录（`%cd`）、为目录设置书签（`%bookmark`）、检查工作区（`%who` 和 `%whos`）等，都作为“IPython 魔法函数”实现。如果不存在同名的 Python 变量，则可以省略“%”符号，如此处所示。
- **In [7]:** *IPython* 在 *Jupyter* Qt 控制台中默认生成绘图，如图 2.9 所示。生成图形文件也非常简单：此处我生成了一个分辨率为 200 点每英寸的 PNG 文件“Sinewave.png”。

我前面提到过 `matplotlib` 处理图形输出。在 *Jupyter* 中，你可以使用 `%matplotlib inline` 和 `%matplotlib qt5` 在内联图形和输出到外部图形窗口之间切换（见图 2.10）。（根据你的 Python 版本，可能需要将 `%matplotlib qt5` 替换为 `%matplotlib` 或 `%matplotlib tk`。）外部图形窗口允许缩放和平移、获取光标位置（有助于发现异常值），以及使用命令 `plt.ginput` 进行交互式输入。`matplotlib` 的绘图命令紧密遵循 Matlab 的惯例。

**清单 2.3: python_import.py**

```python
""" Demonstration of importing a Python module """

# Import standard packages
import numpy as np

# additional packages: this imports the function defined above
import L2_2_python_module as py_func

# Generate test-data
testData = np.arange(-5, 10)

# Use a function from the imported module
out = py_func.income_and_expenses(testData)

# Show some results
print(f'You have earned {out[0]:5.2f} EUR, and spent {-out[1]:5.2f} EUR.')
```

- **7**: 模块 `L2_2_python_module`（我们刚刚在上面讨论过）被导入为 `py_func`。
- **13**: 要访问模块 `py_func` 中的函数 `income_and_expenses`，必须给出模块名和函数名：`py_func.income_and_expenses(...)`

如果你多次导入同一个模块，Python 会识别出该模块已知，并跳过后续的导入。

下一个示例展示了如何将一个模块中的函数导入到另一个模块中：

- `from new_module import new_function`：在这种情况下，函数可以直接调用 `new_function()`。
- `from new_module import *`：这会将 `new_module` 中的所有变量和函数导入到当前工作区；同样，函数可以直接用 `new_function()` 调用。但是，不建议使用这种语法！它会使当前工作区变得混乱，并且存在用导入的变量覆盖同名现有变量的风险。

#### 2.3.3 个性化 IPython/Jupyter

在处理新问题时，我总是从 *Qt-console*（见图 2.6）开始。一旦各个步骤都能正常工作，就可以使用 *IPython* 命令 `%history` 来获取已使用的命令。然后，可以使用复制/粘贴，或者直接将历史记录保存到文件中：

```
%history -f [fname]
```

接着，我会切换到 IDE（集成开发环境），在我的情况下是 *Wing*。
在下文中，`<mydir>` 需要替换为你的主目录（即在 Windows 中运行 cmd 或在 Linux 中运行终端时打开的目录）。而 `<myname>` 应替换为你的名字或用户 ID。
要在你选择的文件夹中启动 *IPython* 并使用个性化的启动脚本，请按以下步骤操作：

##### 在 Windows 中

- 按 Win+R，使用 `cmd` 启动命令 shell
- 在新创建的命令 shell 中，输入 `ipython profile create`。（这将创建目录 `<mydir>\.ipython`）。
- 将变量 `IPYTHONDIR` 添加到你的环境变量中（见上文），并将其设置为 `<mydir>\.ipython`。此目录包含你的 *ipython* 会话的启动命令。
- 在启动文件夹 `<mydir>\.ipython\profile_default\startup` 中放置一个文件，例如命名为 `00<myname>.py`，其中包含你希望每次启动 *IPython* 时执行的启动命令。我个人的启动文件包含以下几行：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os
from scipy import stats
os.chdir(r'<working-dir>')
```

这将导入 numpy、matplotlib.pyplot 和 pandas，然后切换到我选择的工作目录。
注意：由于 Windows 使用 `\` 分隔目录，但 `\` 也是字符串中的转义字符，因此使用简单反斜杠的目录路径必须在前面加上 "r"，表示 "原始字符串"。

- 在 `<mydir>` 中生成一个文件 "ipy.bat"，包含

```
jupyter qtconsole
```

- 要自定义 `jupyter qtconsole`，请输入 `jupyter notebook --generate-config`。
这将在你的 Jupyter 文件夹中创建文件 `jupyter_qtconsole_config.py`。Jupyter 文件夹位于主目录下的子文件夹 `.jupyter` 中。在此文件中，你可以找到多个选项来配置你的 Qt Console，例如命令之间的距离、使用的编辑器、程序启动时显示的标题等。
（同样的过程可用于自定义 `jupyter notebook`。）

例如，要查看本书附带的所有 *Jupyter notebooks*，请执行以下操作：

- 按 Win+R，使用 `cmd` 启动命令 shell
- 运行命令

```
cd <ipynb-dir>
jupyter lab
```

其中 `<ipynb-dir>` 是所有 Jupyter notebooks 存储的目录。
- 同样，如果你愿意，可以将此命令序列放入批处理文件中。

##### 在 Linux 中

- 使用命令 `terminal` 启动 Linux 终端
- 在新创建的命令 shell 中，执行以下命令

```
ipython
```

（这将生成一个文件夹 `.ipython`）
- 在子文件夹 `.ipython/profile_default/startup` 中，放置一个文件，例如命名为 `00<myname>.py`，包含以下几行

```python
import pandas as pd
import os
os.chdir(<mydir>)
```

- 在你的 `.bashrc` 文件（包含 shell 脚本的启动命令）中，输入以下几行

```
alias ipy='jupyter qtconsole'
IPYTHONDIR='~/.ipython'
```

- 要查看所有 *Jupyter notebooks*，请执行以下操作：
  - 转到 `<mydir>`
  - 创建文件 `ipynb.sh`，包含以下几行

```bash
#!/bin/bash
cd <ipynb-dir>
jupyter lab
```

  - 使用 `chmod 755 ipynb.sh` 使文件可执行

现在，你只需输入 `ipy` 即可启动“你的” *Qt Console*，输入 `ipynb.sh` 即可启动 *Jupyter Notebook*。

##### 在 Mac OS X 中

- 通过手动打开 *Spotlight* 或使用快捷键 CMD + SPACE 并输入 Terminal 来搜索“Terminal”，从而启动 *Terminal*。
- 在 *Terminal* 中，执行 ipython，这将在 <mydir>/.ipython 下生成一个文件夹。
- 在 *Terminal* 中输入命令 pwd。这将列出 <mydir>；复制此路径以备后用。
- 现在打开 *Anaconda* 并启动一个编辑器，例如 spyder-app 或 TextEdit。创建一个文件，其中包含你编写代码时经常使用的命令行（你随时可以打开并编辑此文件）。对于初学者，你可以创建一个包含以下命令行的文件：

```python
import pandas as pd
import os
os.chdir('<mydir>/.ipython/profile_<myname>')
```

- 接下来的步骤有些棘手。*Mac OS X* 默认隐藏以“.”开头的文件夹（可以通过 cmd-shift-. 显示它们）。因此，要访问 .ipython，请打开 File -> Save as...。现在打开一个 *Finder* 窗口，点击 *Go* 菜单，选择 Go to Folder 并输入 <mydir>/.ipython/profile_default/startup。这将打开一个标题为“startup”的 *Finder* 窗口。在此文本左侧应有一个蓝色文件夹图标。将该文件夹拖放到编辑器中打开的 *Save as*... 窗口中。IPython 有一个 *README* 文件解释命名约定。在我们的例子中，文件必须以 00- 开头，因此我们可以将其命名为 00-<myname>。
- 打开你的 .bash_profile（包含 shell 脚本的启动命令），并输入行 alias ipy='jupyter qtconsole'
- 要查看所有 IPython Notebooks，请执行以下操作：
  - 转到 <mydir>
  - 创建文件 ipynb.sh，包含以下几行

```bash
#!/bin/bash
cd <ipynb-dir>
jupyter lab
```

  - 使用 chmod 755 ipynb.sh 使文件可执行

### 2.4 Python 编程工作流程

#### 2.4.1 程序设计

开始一个程序的最佳方式是拿起纸和笔，明确写下要实现的算法！这有助于理清编程步骤，明确哪些参数必须显式提供，以及哪些参数必须在程序执行期间计算。
图 2.11 中的示例展示了生成正弦波程序的初始步骤。给所需参数加下划线有助于我看到哪些参数需要在程序开始时定义。而明确写出每个步骤，例如第 4 行生成时间向量，可以阐明在程序实现中会出现哪些额外参数。
这种方法可以加快程序的实现速度，是避免错误的重要第一步。

![](img/64690bba7f59195a9557466a1731119a_46_0.png)

图 2.11：仍然是成功开发新程序的最佳起点！

#### 2.4.2 将交互式命令转换为 Python 程序

*IPython* 在研究命令语法和顺序方面非常有帮助。下一步是将这些命令转换为带有注释的 Python 程序，以便从命令行运行。本节介绍一些 Python 约定和语法特性。
对我来说，将 *IPython* 命令转换为脚本的一种高效方法是：

- 首先使用命令 `%hist` 或 `%history` 获取命令历史记录。（使用选项 `-f` 可以直接将历史记录保存到所需的文件名。）
- 将历史记录复制到一个好的 IDE（集成开发环境）：我首选的 IDE 是 *Wing* (http://www.wingware.com/)，因为它提供了一个非常舒适且强大的工作环境，集成了代码版本控制、测试工具、帮助窗口等，并且拥有强大的调试器（图 2.12）。*spyder* 的最新版本也令人印象深刻（*spyder4*，https://www.spyder-ide.org/），它是一个免费的、面向科学的 IDE，随 *anaconda* 和 *WinPython* 一起安装。其他流行且强大的 IDE 有 *PyCharm* (https://www.jetbrains.com/pycharm/) 和 *Visual Studio Code* (https://code.visualstudio.com/)。
- 通过添加相关的包信息、将 IPython 魔术命令（如 `%cd`）替换为其 Python 等效命令，并添加更多文档，将其转换为可工作的 Python 程序。

将图 2.9 中交互式会话的命令转换为程序，我们得到：

## 第 2 章. PYTHON

```
清单 2.4: python_script.py

1 """ Python 脚本的简短演示。
2 在内容的简短单行描述之后，标题可以包含更多细节。
3 """
4
5 # 导入标准包
6 import numpy as np
7 import matplotlib.pyplot as plt
8
9 # 生成时间值
10 t = np.arange(0, 10, 0.1)
11
12 # 设置频率，并计算正弦值
13 freq = 0.5
14 omega = 2 * np.pi * freq
15 x = np.sin(omega * t)
16
17 # 绘制数据
18 plt.plot(t,x)
19
20 # 格式化绘图
21 plt.xlabel('Time[sec]')
22 plt.ylabel('Values')
23
24 # 生成图形，保存到上一级目录，并通知用户
25 out_file = '../Sinewave.jpg'
26 plt.savefig(out_file, dpi=200, quality=90)
27 print(f'Image has been saved to {out_file}')
28
29 # 在屏幕上显示
30 plt.show()
```

以下是从 *IPython* 历史记录中进行的修改：

- 命令被放入扩展名为 ".py" 的文件中，即所谓的 *Python 模块*。
- **1–4：** 在 Python 模块前添加标题块是常见风格。多行注释放在三引号 """ <xxxx> """ 之间。在描述模块的第一个注释块下方，应包含作者和日期信息。（Python 的优秀风格指南可在 [https://pep8.org/](https://pep8.org/) 找到。）
- **6：** 单行注释使用“# ”。
- **7–8：** 必须显式导入所需的 Python 包。通常将 *numpy* 导入为 *np*，将包含所有绘图命令的 *matplotlib* 模块 *matplotlib.pyplot* 导入为 *plt*。
- **11 等：** numpy 命令 *arange* 必须通过相应的包名来调用，即 *np.arange*。
- **19 等：** 所有绘图命令都在包 *plt* 中。
- **26：** 路径名中的斜杠需要注意：在 *Windows* 中，路径名中的目录通常用“\”分隔，而“\”在字符串中也用作转义字符。要按字面意思使用“\”，字符串必须以“r”（表示“原始”字符串）为前缀，例如 *r'C:\Users\Peter'* 而不是 *'C:\Users \Peter'*。
- **28：** f-strings 在 Python 3.6 中引入。对于早期版本，相应的语法是 *print('Image has been saved to {0}'.format(out_file))*。

## 2.4. Python 编程工作流程

虽然 IPython 会自动显示图形输出，但 Python 程序在显式调用 `plt.show()` 之前不会显示输出。这样做的目的是为了优化程序速度，仅在需要时才显示图形输出。输出结果与图 2.11 相同。

![](img/64690bba7f59195a9557466a1731119a_48_0.png)

### 2.5 编程技巧

#### 2.5.1 通用编程技巧

-   在开始编程之前，列出你需要执行的步骤，并将其写成注释。步骤列表可以如下所示：
    # 设置参数
    # 选择输入文件
    # 读取数据
    # 过滤数据
    # 显示结果
    # 将结果保存到输出文件
    # 向用户显示输出文件的位置
    这不仅有助于你组织代码，也为程序提供了初步的、基本的文档。
-   数据分析是一项交互式任务。利用 IPython/Jupyter 提供的强大交互式编程环境，首先在 Qt 控制台或 Jupyter notebook 中逐步开发你的分析。
-   一旦你完成了（针对单个代码块的）数据分析，使用 `history` 命令获取历史记录，并将其转换为一个函数。思考一下你想要/需要什么输入，以及输出应该是什么。
-   尽管我是在重复自己：在实现数学算法之前，请先在纸上写下来！这会使实现过程快得多，因为你必须明确地写出你想做什么。
-   利用包文档（`numpy`、`matplotlib` 和 `scipy`）以及 https://stackoverflow.com/ 提供的帮助。（第一步，请将你的搜索限制在这些资源内：网上有太多关于 Python 的参考资料和示例，很容易迷失其中！）
-   如果可能，使用一些简单的虚拟数据来测试你的程序。
-   使用清晰的变量名：这使代码更具可读性，从长远来看也更易于维护。
-   熟悉你的编辑器——你将经常使用它。尤其要熟悉键盘快捷键！
-   学习如何使用调试器。调试器对于追踪程序中的执行错误非常有用（参见第 12.1 节）。就个人而言，我总是使用 IDE 中的调试器，很少使用 `IPython` 内置的调试器 `pdb` 或 `ipdb`。
-   不要重复代码。如果你需要使用一段代码超过两次，那就写一个函数。Python 的理念在 *The Zen of Python* 中得到了很好的阐述，你可以在 Python 控制台中输入 `import this` 来查看。

#### 2.5.2 Python 技巧

1.  至少简要浏览一下官方的 Python 风格指南 (https://pep8.org/)，并遵守标准约定：
    -   每个函数都应该在函数定义的下一行有一个文档字符串（使用三引号 `"""`）。
    -   包应该使用其常用名称导入：
        ```python
        import numpy as np
        import matplotlib.pyplot as plt
        import scipy as sp
        import pandas as pd
        ```
2.  要获取当前目录，请使用 `os.path.abspath(os.curdir)`。在 Python 模块中，不能使用 `cd`（如在 `IPython` 中那样）来更改目录，而是需要使用命令 `os.chdir(...)`。
3.  Python 中的一切都是对象：要了解“obj”的信息，请使用 `type(obj)` 和 `dir(obj)`。
4.  使用函数来避免代码重复，并理解 `if __name__=='__main__':` 结构（参见第 23 页）。
5.  如果你有许多个人函数位于与当前工作目录不同的目录 `mydir` 中，你可以使用以下命令将该目录添加到你的 `PYTHONPATH` 中：
    ```python
    import sys
    sys.path.append('mydir')
    ```
6.  避免使用非 ASCII 字符，例如德语的“ö, ä, ü, ß”或法语的“é, è”。如果你决定使用它们，你必须让 Python 知道，方法是在你的 Python 模块的第一行或第二行添加 `# -*- coding: utf-8 -*-`。即使非 ASCII 字符只出现在注释中，也必须这样做！这个要求源于这样一个事实：如果没有给出其他编码提示，Python 将默认使用 ASCII 作为标准编码。
7.  确保你了解基本的 Python 语法，特别是数据结构。尽可能尝试使用矩阵乘法而不是循环：这使代码更优雅，程序运行更快。
8.  同样重要的是：注意许多命令使用 `axis` 参数，可以作用于行、列或所有数据：
    ```python
    In [1]: mat = [[1, 2],
       ...:         [3, 4]]

    In [2]: np.max(mat)
    Out[2]: 4

    In [3]: np.max(mat, axis=0)
    Out[3]: array([3, 4])

    In [4]: np.max(mat, axis=1)
    Out[4]: array([2, 4])
    ```

#### 2.5.3 IPython/Jupyter 技巧

1.  在 *Jupyter Qt Console* 或 *Jupyter Notebook* 中使用 *IPython*，并按照第 2.3.3 节所述自定义你的启动配置：从长远来看，这将为你节省时间！
2.  要获取例如 `plot` 的帮助，请使用 `help(plot)` 或 `plot?`。使用一个问号会显示帮助信息，使用两个问号（例如 `plot??`）还会显示源代码。也可以查看使用命令 `%quickref` 显示的帮助提示。
3.  使用 TAB 补全功能，用于文件和目录名、变量名以及 Python 命令。这可以加快编码速度，并有助于减少输入错误。
4.  要在内联图形和外部图形之间切换，请使用 `%matplotlib inline` 和 `%matplotlib`。
5.  你可以使用 `edit <fileName>` 来编辑本地目录中的文件，并使用 `%run <fileName>` 在当前工作区中执行 Python 脚本。
6.  命令 `%bookmark` 让你可以快速导航到常用目录。

### 2.6 Python 的替代方案

Matlab 是一个非常流行的数据分析程序。但除了 Simulink 之外，Python 可以替代 Matlab。虽然 Matlab 许可证非常昂贵，但 Python 是完全免费的，就像“免费啤酒”一样！两者之间一个相当公平的比较可以在 https://pyzo.org/python_vs_matlab.html 找到。

R 也是一种免费的语言，主要用于统计数据分析和建模 (https://cran.r-project.org/)。

### 2.7 练习

1.  **数据平移** 编写一个 Python 脚本，要求：
    -   指定两个点，$P_0 = (0/0)$ 和 $P_1 = (2/1)$。每个点应表示为一个 Python 列表 ([a,b])，
    -   将这两个点组合成一个 np.array，
    -   平移这些数据，将第一个坐标加 3，第二个坐标加 1，
    -   绘制一条从原始 $P_0$ 到原始 $P_1$ 的线，并在同一图上绘制一条连接平移后值的线。

    ![](img/64690bba7f59195a9557466a1731119a_51_0.png)

    关于数据显示的更多信息将在第 4 章中介绍。

2.  **向量旋转** 编写一个 Python 脚本，指定两个点，$P_0 = (0/0)$ 和 $P_1 = (2/1)$。然后编写一个 Python 函数，要求：
    -   接受一个向量和一个角度作为输入参数，
    -   将向量旋转 $25^\circ$，
    -   并返回旋转后的向量。

    **提示** 二维旋转矩阵定义为
    ```python
    R = np.array([[np.cos(alpha), -np.sin(alpha)],
                  [np.sin(alpha),  np.cos(alpha)]])
    ```
    如果你想尝试一下绘图，你可以尝试：
    -   绘制一条从 $P_0$ 到 $P_1$ 的绿色线，
    -   在此图上叠加一个坐标系，范围从 -2 到 +2，
    -   用红色叠加旋转后的线，并增加线宽。（你可以使用绘图参数“linewidth=”来修改线的宽度）。

    ![](img/64690bba7f59195a9557466a1731119a_52_0.png)

3.  **泰勒级数**
    -   编写一个函数，计算正弦和余弦的二阶近似。
    -   编写一个脚本，绘制精确值，并在 -50 度到 +50 度的范围内叠加近似值。（命令 `plt.xlim`）
    -   将生成的图像保存为 PNG 文件。

    **提示** 正弦和余弦的二阶近似由下式给出
    $$\sin(\alpha) \approx \alpha$$
    $$\cos(\alpha) \approx 1 - \frac{\alpha^2}{2}$$

    ![](img/64690bba7f59195a9557466a1731119a_52_1.png)

4.  **Pandas 初步**
    -   生成一个 *pandas* DataFrame，其中 x 列是时间戳，从 0 到 10 秒，频率为 10 Hz，y 列是数据值，为 1.5 Hz 的正弦波，z 列是相应的余弦值。将 x 列标记为“Time”，y 列标记为“YVals”，z 列标记为“ZVals”。
    -   显示此 DataFrame 的头部。
    -   从“Yvals”和“ZVals”中提取第 10-15 行的数据，并将它们写入文件“out.txt”。
    -   让用户知道数据被写入了哪里。

## 参考文献

Scopatz, A., & Huff, K. (2015). *Effective computation in physics*. Sebastopol: O’Reilly Media.

## 第三章

## 数据输入

本章展示如何将不同类型的数据读入Python。因此，它构成了Python章节与统计数据分析第一章之间的桥梁。可能令人惊讶的是，以正确的格式将数据读入系统并检查错误或缺失的条目，通常是数据分析中最耗时的部分之一。

数据输入可能因多种问题而变得复杂，例如数据条目之间使用不同的分隔符（如空格和/或制表符），或文件末尾存在空行。此外，数据可能以不同格式保存，例如 *MS Excel*、*HDF5*（也包含Matlab格式）或数据库中。本章概述了从何处以及如何开始数据输入。

### 3.1 文本

#### 3.1.1 目视检查

读取简单的ASCII文本听起来是件微不足道的事情。已经开发了许多用于数据输入的Python工具。但无论使用哪种工具，在尝试读取数据之前，你都应该始终检查以下内容：

- 数据是否有标题和/或页脚？
- 文件末尾是否有空行？
- 第一个数字之前或每行末尾是否有空白字符？（后者更难发现。）
- 数据是用制表符和/或空格分隔的吗？（提示：你应该使用能够可视化制表符、空格和行尾（EOL）字符的文本编辑器。*不要*使用 *MS Excel* 检查文本文件，因为Excel中数字的表示取决于计算机的“区域设置”！）
- 是否存在缺失值，且它们是否被一致地标记？
- 每个变量（列）中的数据类型是否一致？

数据读入后，检查：

- 第一行的数据是否被正确读取？
- 最后一行的数据是否被正确读取？
- 列数是否正确？

图3.1显示了文本文件中常见的一些变量方面。

![](img/64690bba7f59195a9557466a1731119a_54_0.png)

图3.1：ASCII文件有多种类型。**左图：** 方括号中的标签表示可选的数据文件元素，对应于阴影数据文件区域。**右图：** 导入文本数据可能会因众多棘手的数据特征而变得复杂。其中一些陷阱在右侧标出。

#### 3.1.2 读取ASCII数据

我强烈建议你通过在 *Jupyter* QtConsole或 *Jupyter* notebook中读取和检查数据来开始数据分析。它允许你更轻松地移动、尝试操作，并快速获得命令成功与否的反馈。当你找到读取数据的正确命令语法后，你可以使用 `%history` 获取命令历史记录，将其复制到你最喜欢的IDE中，并按照上一章的描述将其转换为程序。

虽然 *numpy* 命令 `np.loadtxt` 允许读取简单格式的文本数据，但大多数情况下使用 *pandas* 命令 `pd.read_csv` 更容易，因为它提供了功能更强大的数据输入选项。

典型的工作流程可能包含以下步骤：

- 切换到存储数据的文件夹。
- 列出该文件夹中的文件。
- 选择其中一个文件，并读取相应的数据。
- 检查数据是否已完全读取，且格式正确。

这些步骤可以在 *IPython* 中通过以下命令实现：

```
In [1]: import pandas as pd
In [2]: cd C:\Data\storage
In [3]: pwd     # 检查是否成功
In [4]: ls      # 列出该目录中的文件
In [5]: in_file = 'data.txt'
In [6]: df = pd.read_csv(in_file)
In [7]: df.head()   # 检查第一行是否正常
In [8]: df.tail()   # 检查最后一行
```

在“In [6]”之后，我经常需要调整 `pd.read_csv` 的选项以正确读取数据。请务必检查列标题的数量是否等于你预期的列数。可能会发生所有内容都被读入——但全部进入了一个大的单列中！

##### 简单文本文件

例如，一个包含以下内容的文件 data.txt

```
1, 1.3, 0.6
2, 2.1, 0.7
3, 4.8, 0.8
4, 3.3, 0.9
```

可以使用以下命令读取并显示：

```
In [9]: data = np.loadtxt('data.txt', delimiter=',')

In [10]: data
Out[10]:
    array([[ 1. ,  1.3,  0.6],
           [ 2. ,  2.1,  0.7],
           [ 3. ,  4.8,  0.8],
           [ 4. ,  3.3,  0.9]])
```

其中 `data` 是一个numpy数组。如果没有 `delimiter=','` 标志，函数 `np.loadtxt` 会崩溃。读取这些数据的另一种方式是：

```
In [11]: df = pd.read_csv('data.txt', header=None)

In [12]: df
Out[12]:
      0    1    2
0  1  1.3  0.6
1  2  2.1  0.7
2  3  4.8  0.8
3  4  3.3  0.9
```

其中 `df` 是一个pandas DataFrame。如果没有 `header=None` 标志，第一行的条目会被错误地解释为列标签，如下一步所示：

```
In [13]: df = pd.read_csv('data.txt')  # 警告：结果不正确！

In [14]: df
Out[14]:
      1    3    0.6
0  2  2.1  0.7
1  3  4.8  0.8
2  4  3.3  0.9
```

请注意，*pandas* 函数 `pd.read_csv` 已经将第一列识别为整数，而第二列和第三列被正确识别为浮点数。

##### 更复杂的文本文件

使用 *pandas* 进行数据输入的优势在处理更复杂的文件时变得明显。以输入文件“data2.txt”为例，它包含以下行（包括页脚）：

```
ID, Weight, Value
1, 1.3, 0.6
2, 2.1, 0.7
3, 4.8, 0.8
4, 3.3, 0.9

Those are dummy values, created by ThH.
May, 2020
```

`pd.read_csv` 的一个输入标志是 `skipfooter`，因此我们可以轻松地读取数据：

```
In [15]: df2 = pd.read_csv('data.txt',
           skipfooter=3,
           delimiter='[ ,]*')
```

最后一个选项 `delimiter='[ ,]*'` 是一个 *正则表达式*（见下文），指定“可以使用一个或多个空格和/或逗号来分隔条目值”。此外，当输入文件包含带有列名的标题行时，可以立即通过相应的列名访问数据，例如：

```
In [16]: df2
Out[16]:
   ID  Weight  Value
0   1     1.3    0.6
1   2     2.1    0.7
2   3     4.8    0.8
3   4     3.3    0.9

In [17]: df2.Value
Out[17]:
0    0.6
1    0.7
2    0.8
3    0.9
Name: Value, dtype: float64
```

> **提示：** 命令 `pd.read_csv` 的一个常用选项是 `delim_whitespace`。当此参数设置为 `True` 时，一个或多个空白字符（空格或制表符）被视为单个分隔符。

#### 3.1.3 正则表达式

处理文本数据通常需要使用简单的 *正则表达式*。正则表达式是查找和/或操作文本字符串的一种非常强大的方式，其语法独立于所使用的编程语言。大多数编程语言都直接支持它们。已经有很多关于它们的书籍，关于正则表达式的良好、简洁的信息可以在网上找到，例如：

- https://www.debuggex.com/cheatsheet/regex/python 提供了Python正则表达式的便捷备忘单。
- http://www.regular-expressions.info 对正则表达式进行了全面描述。

以下是两个 *pandas* 如何利用正则表达式的示例：

1. 从文件中读取数据，数据由逗号、分号或空白字符的组合分隔：

    ```python
    df = pd.read_csv(inFile, sep='[ ;,]*')
    ```

    方括号（"[...]"）表示括号内元素的 *组合*。星号（"*"）表示 *一个或多个* 前面的元素。

2. 从 *pandas* DataFrame中提取具有特定名称模式的列。在以下示例中，提取所有以Vel开头的列并组合：

    ```python
    In [18]: data = np.round(np.random.randn(100,7), 2)

    In [19]: df = pd.DataFrame(data, columns=['Time',
            'PosX', 'PosY', 'PosZ', 'VelX', 'VelY', 'VelZ'])

    In [20]: df.head()
    Out[20]:
           Time  PosX  PosY  PosZ  VelX  VelY  VelZ
    0  0.30 -0.13  1.42  0.45  0.42 -0.64 -0.86
    1  0.17  1.36 -0.92 -1.81 -0.45 -1.00 -0.19
    2 -3.03 -0.55  1.82  0.28  0.29  0.44  1.89
    3 -1.06 -0.94 -0.95  0.77 -0.10 -1.58  1.50
    4  0.74 -1.81  1.23  1.82  0.45 -0.16  0.12

    In [21]: vel = df.filter(regex='Vel*')

    In [22]: vel.head()
    Out[22]:
       VelX  VelY  VelZ
    0  0.42 -0.64 -0.86
    1 -0.45 -1.00 -0.19
    2  0.29  0.44  1.89
    3 -0.10 -1.58  1.50
    4  0.45 -0.16  0.12
    ```

### 3.2 Excel

在 *pandas* 中读取 *MS Excel* 文件有两种方法：函数 `read_excel` 和类 `ExcelFile`。

- `read_excel` 用于读取一个文件，并使用文件特定的参数（即所有工作表的数据格式相同）。
- `ExcelFile` 用于读取一个文件，并使用工作表特定的参数（即不同工作表的数据格式不同）。

### 3.3 Matlab

*Matlab* 文件的最佳输入解决方案取决于文件的复杂性。对于仅包含字符串、数字、向量和矩阵的 `.mat` 文件，最简单的解决方案是使用 `scipy.io.loadmat`。以下命令从名为 `data.mat` 的 Matlab 文件中返回一个字符串、一个数字、一个向量和一个矩阵变量。

```
from scipy.io import loadmat
data = loadmat(matlab_file, squeeze_me=True)

# Field names are the names of the Matlab variables
text = data['my_text']
number = data['float_number']
vector = data['my_vector']
matrix = data['my_matrix']
```

如果 `.mat` 文件还包含单元格和结构体，但没有更复杂的数据结构（例如，维度超过2的数组或包含复数、稀疏数组等），那么 `mat4py` 包是一个很好的选择。请注意，`mat4py` 通常不包含在常见的 Python 发行版中，因此需要手动安装（`pip install mat4py`）。它以简单的 Python 数据类型返回数据（具体来说，它将数组作为 `list` 而不是 `np.array` 返回）。

```
import mat4py

data = mat4py.loadmat(matlab_file)
array_data = np.array( data['my_matrix'] )
cell = data['my_cell']
```

python² `matlab_data.py` 展示了读取 `.mat` 文件数据的不同方法。

### 3.4 二进制数据

如果空间和/或带宽有限，可能需要将数据保存为二进制格式。在这种情况下需要更加小心，因为二进制表示提供了许多不同的选项。对于信号处理，两个有用的选项是 *numpy* 提供的 `.npz` 文件格式，或所谓的“结构化数组”。如果数据将再次由 Python 程序读取，前者很有用。如果数据需要由其他应用程序进一步处理，则后者更可取。

#### 3.4.1 NPZ 格式

第一个示例展示了如何将数据保存为 .npz 格式，这是一种以包含的变量命名的文件的压缩存档。该存档未压缩，存档中的每个文件都包含一个 .npy 格式的变量。

```
In [1]: import numpy as np
In [3]: t = np.arange(0, 10, 0.1) # Generate np arrays
In [4]: x = np.sin(t)
In [5]: data_dict = {'time': t, 'signal': x} # Group them in a dictionary
In [6]: out_file = 'binary'
In [7]: np.savez(out_file, **data_dict) # Save dictionary to '.npz'-file
In [8]: new_data = np.load(out_file + '.npz') # Load '.npz'-file
In [9]: plt.plot(new_data['time'], new_data['signal']) # Use loaded data
In [10]: new_dict = dict(new_data) # Convert them to dictionary
```

#### 3.4.2 结构化数组

关于在 Python 中处理二进制数据的一个很好的简明介绍是 https://www.devdungeon.com/content/working-binary-data-python#bytesio
以下命令展示了二进制数据表示和存储的示例：

```
In [11]: import struct
        import numpy as np
In [12]: one = struct.pack('hhf', 1, 2, np.pi)
In [13]: one

Out[13]: b'\x01\x00\x02\x00\xdb\x0fI@'

In [14]: two = struct.pack('hhf', 3, 4, 2*np.pi)
In [15]: two

Out[15]: b'\x03\x00\x04\x00\xdb\x0f\xc9@'

In [16]: data_file = 'data.raw'
In [17]: with open(data_file, 'wb') as fh:
            fh.write(one)
            fh.write(two)
In [18]: ls data.raw
        [...]
        22.05.2020  17:21        16 data.raw
        1 File(s)             16 bytes
        [...]

In [19]: dt = np.dtype([('i1', np.short), ('i2', np.short),
                       ('float_val', np.float32)])
In [20]: data = np.fromfile(data_file, dtype=dt)
In [21]: data

Out[21]: array([(1, 2, 3.1415927), (3, 4, 6.2831855)],
              dtype=[('i1', '<i2'), ('i2', '<i2'), ('float_val', '<f4')])
```

> 第12行 命令 `struct.pack` 返回一个字节对象，其中包含根据格式字符串 `'hhf'` 打包的值 1、2、pi。该字符串表示两个整数存储为 short（'h'），而值 `np.pi` 存储为 float（'f'）。

**第17行** `with` 语句是文件 I/O 的便捷快捷方式。它确保文件在块的开头正确打开，并在结尾关闭。

**第18行** 显示输出文件正好是 16 字节（$2*4$ 字节用于 short 整数，$1*8$ 字节用于 float）。

**第20行** `np.fromfile` 返回所谓的“结构化数组”，与标准的 *numpy* 数组不同，它可以包含不同的数据类型。

**第21行**：读入的数据对应于第2行和第4行定义的数据。输出中的第二行表示数据类型：例如，`'<i2'` 表示一个 2 字节整数（“i2”），以小端字节序（“i”）表示。

如果结构化数组中的所有二进制数据具有相同的格式，可以使用 `array_2d = np.array(structured_array.tolist())` 将其转换为二维数组。

### 3.5 图像

令人惊讶的是，读取图像文件通常比读取文本文件简单得多！可以使用 `plt.imread` 读取常见的图像文件。对于具有 $m$ 行和 $n$ 列的彩色图像，结果数据通常形成一个 $m \times n \times 3$ 矩阵，其中第三维包含 RGB（“R”ed，“G”reen，“B”lue）图像平面（另见图 5.27）。下面的脚本展示了如何读取图像、手动选择点并在图像上标记这些点（图 3.2）。

```
Listing 3.1: mark_planets.py
"""Show how to read in images, and mark selected locations"""

import numpy as np
import matplotlib.pyplot as plt

# Set the filenames
in_file = r'..\..\Data\Saturn.jpg'
out_file = 'Saturn_marked.jpg'

# Get the data
img = plt.imread(in_file)

# Select the planets
plt.imshow(img)

fig = plt.gcf()
fig.canvas.set_window_title('Please select the moons:')

sel_pts = plt.ginput(4)
#sel_pts = np.array(selection, dtype='uint16')

# Mark the planets
ax = plt.gca()
for ii in range(len(sel_pts)):
    ax.add_artist(plt.Circle(sel_pts[ii],
        radius=30,
        color='g',
        lw = 4,
        fill=False))

# Show the result
plt.pause(3)
```

![](img/64690bba7f59195a9557466a1731119a_61_0.png)

图 3.2：土星的彩色图像，手动选择并标记了四颗卫星（来自清单 3.1）。

```
# Save the resulting file
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

### 3.6 视频

处理视频时，*OpenCV* 是首选包（[https://opencv.org/](https://opencv.org/)）。由于 Python 封装紧密基于原始 C++ 实现，其语法不如其他包“Python 化”。图 3.3 包含了由以下程序播放的电影的几个截图

![](img/64690bba7f59195a9557466a1731119a_61_1.png)

图 3.3：OpenCV 是处理视频的理想工具（来自清单 3.2）。

```
Listing 3.2: openCV.py
""" Show how to work with video-data using OpenCV

Note that the package OpenCV has to be installed for this program to work.
"""

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Set the video file, and open it
video_file = r'..\Data\Pleasure.mp4'
cap = cv2.VideoCapture(video_file)

# Set the parameters
out_base =  r'..\Data\Pleasure_out'
dt = 25 # [msec]
counter = 0

# Show the movie
while(cap.isOpened()):
    ret, frame = cap.read()     # Get the next frame

    if ret == True:
        # Convert to gray
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

        # Show the frame for 'dt' msec, or until the user hits 'q'
        cv2.imshow('frame',gray)
        if cv2.waitKey(dt) & 0xFF == ord('q'):
            break

        # Save every 50-th frame
        if not np.remainder(counter, 50):
            out_file = out_base + str(counter) + '.jpg'
            plt.imshow(gray, cmap='gray')
            plt.savefig(out_file)
            plt.close()
            print(f'{out_file} saved')

        counter += 1

    else:
        # Return after the end of the movie
        break

# Clean things up
cap.release()
cv2.destroyAllWindows()
```

### 3.7 声音

由于经常使用多种声音格式，处理声音变得更具挑战性。对于 wav 文件，scipy 模块 `scipy.io.wavfile` 提供了读写声音的函数。处理其他格式时，最简单的方法是安装 ffmpeg，这是一个用于处理视频和声音的开源“瑞士军刀”软件。（ffmpeg 可从 http://ffmpeg.org 获取。）为了简化读取、写入和播放任意格式的声音文件，我编写了 `scikit-sound` 包。可以通过命令行安装

## 3.7. 声音

```
pip install scikit-sound
```

相关文档可在 http://work.thaslwanter.at/sksound/html/ 下获取。使用这两个应用，例如可以加载并播放尼尔·阿姆斯特朗首次踏上月球时的名言：

```
in_file = r'.\data\allstep.wav'
mySound = sounds.Sound(in_file)
mySound.play()
```

### 3.8 万维网上的压缩存档

Python 代码：readZip.py（附录 A）展示了如何直接从存储在网络压缩存档中的 Excel 文件读取数据。

### 3.9 其他格式

系统剪贴板中的剪贴板数据可以直接通过以下方式导入：

```
pd.read_clipboard()
```

其他文件格式：pandas 还支持 SQL 数据库和许多其他格式。访问它们最简单的方法是输入 `pd.read_` + `TAB`，这将显示所有当前可用的读取数据到 pandas DataFrame 的选项。

### 3.10 练习

+   1. 读取数据：将以下文件中的数据读取到你的工作区。（如果文件尚不可用，可以通过运行脚本 `S3_data_gen.py` 生成。）
    - `data.csv` 逗号分隔的数据文件
    - `data.tab.txt` 制表符分隔的数据文件
    - `data.modified.txt` 带表头的制表符分隔的数据文件
    - `data.xls` Excel 文件
    - `data.mat` Matlab 文件

+   2. 修改文本文件：虚数（困难）：文件 `.\data\imaginary.txt` 包含复数的实部和虚部，每列都有一个表头。编写一个 Python 脚本来读取这些数据，并将每个数据点的极坐标表示（半径/角度 [弧度]）添加到每一行，输出文件名为 `imaginary_out.txt`。
    提示
    - 对于生成的输出文件，用简单的制表符分隔表头标签和数字。

+   3. 混合输入
    - 文件（`.\data\data\swim100m.csv`）包含值和字符串。读取数据，并显示前 5 个和后 5 个数据点。
    - MS-Excel 文件（`.\data\data_others\Table 2.8 Waist loss.xls`）在文件下方包含一些数据。读取数据，并显示后 5 个数据点。

**困难：** 读取同一个文件，但这次从压缩存档 `https://work.thaslwanter.at/sapy/GLM.dobson.data.zip` 读取。

4. **二进制数据**：文件 `.\data\data.raw` 有一个 256 字节的头部，后面是三元组数据 `((t, x, y))`，以浮点数表示存储。读取这些数据，并绘制 x 和 y 相对于 t 的图。
提示：

![python](icon) **代码：** 如何以不同格式写入数据以及如何生成格式化文本字符串，在 `S3_data_gen.py`（第 B.3 节）中有展示。该脚本还生成了本章练习的输入文件。

# 第 4 章

## 数据展示

本章介绍 Python 中绘图的基本概念。它还提供了将 Python 图形转换为适合演示的精美图表的帮助。不同 2D 和 3D 图形类型的示例提供了对 *matplotlib*（主流绘图包）功能的初步了解。

我们将从一个粒子沿简单轨迹的运动开始，展示一个沿八字形路径（见图 4.1）运动的粒子的位置和速度随时间的变化。

![](img/64690bba7f59195a9557466a1731119a_65_0.png)

图 4.1：沿八字形运动的粒子的 x-y 轨迹。

基于这样一个粒子的位置和速度，下一节将解释在 Python 中生成图形的基本概念。它还提供了许多有用功能的代码示例，例如在计算机屏幕上定位图形，或查询图形的键盘输入。最后一节描述了如何将 Python 图形导出到一些常见的基于矢量的图形程序，以便为不同类型的演示格式准备图形。

![](img/64690bba7f59195a9557466a1731119a_66_0.png)

图 4.2：简单示例图（来自代码清单 4.1）。

### 4.1 入门示例

代码清单 4.1 中的代码生成了图 4.2 中的图形。

```
代码清单 4.1: simple_figure.py
""" 基本绘图命令，展示两条曲线的位置和速度 """

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
from datetime import date

# 生成数据
t = np.arange(0,10,0.1)

x = np.sin(t)      # 位置
y = np.sin(2*t)    # 速度

vx = np.cos(t)
vy = 2*np.cos(2*t)

# 将位置放在上方图中，速度放在下方图中
# 确保当你缩放其中一个时，另一个也会相应调整
fig, axs = plt.subplots(nrows=2, ncols=1, sharex=True)

# 这里在创建图形元素时修改了一个绘图参数。
# 参数 'linewidth=' 和 'lw=' 是等效的
axs[0].plot(t, np.column_stack([x,y]), linewidth=2)
axs[1].plot(t, np.column_stack([vx,vy]), lw=2)

# 添加坐标轴标签
axs[0].set_ylabel('位置 [m]')
axs[1].set_xlabel('时间 [sec]')
axs[1].set_ylabel('速度 [m/s]')

# 设置 x 轴限制（注意，由于 x 轴是共享的，我们只需设置一次！）
axs[0].set_xlim([0, 10])

# 也在图上添加日期
fig.text(0.8, 0.02, date.isoformat(date.today()))

# 图形元素的属性也可以在绘制后更改：
for ax in axs:
    lines = ax.get_lines()
    lines[0].set_linestyle('dashed')

# 为第一个坐标轴添加图例
axs[0].legend(['x', 'y'])

# 保存图形
out_file = 'simple_figure.jpg'
plt.savefig(out_file, dpi=200, quality=90)

# 始终告知用户计算机上生成或修改了任何文件
print(f'图像已保存到 {out_file}')

plt.show()
```

以下基本规则有助于优化图形：

-   插图应包含尽可能少的元素，但必要时应包含足够多（图 4.2）。
-   始终标注坐标轴，并在标签中包含坐标轴单位！！
-   尽量减少用户需要阅读的内容。例如
    -   如果两个坐标轴上下排列且具有相同的 x 轴刻度，则仅为下方坐标轴使用 x 轴刻度标签。
    -   如果两个坐标轴具有相同的线型和标签，则只使用一个图例。
-   考虑在图形上添加日期。这可能有助于你以后解释它们——尤其是在数据分析中修改某些参数时。
-   将图形元素的生成与格式化分开（见下一节）。这有助于澄清代码。
-   将图形保存到文件时，始终告知用户文件生成/修改的位置以及该文件的名称！

### 4.2 Python 中的绘图

数据分析的第一步始终应该是对原始数据进行目视检查（图 4.3）。人类皮层的主要任务是从视网膜上的活动模式中提取视觉信息。因此，我们的视觉系统非常擅长检测可视化数据集中的模式。结果，在通过数据分析进行定量证明之前，人们几乎总是可以*看到*正在发生什么。视觉数据展示也有助于发现极端数据值，这些值通常是由范式执行错误或数据采集错误引起的。

在实践中，数据的展示可能很棘手，因为有太多选项：图形输出可以显示为 HTML 页面中的图片或交互式图形窗口，图形可以要求用户关注（所谓的“阻塞图形”）或可以在几秒钟后自动关闭等。因此，本节将重点介绍绘图数据的一般方面；下一节将介绍不同类型的图形，例如直方图、误差线和 3D 图形。

Python 核心不包含任何生成图形的工具。此功能由其他包添加。迄今为止，最常用的绘图包是 *matplotlib*。如果你使用科学发行版（如 *WinPython* 或 *Anaconda*）安装了 Python，它将已经包含在内。*Matplotlib* 旨在模仿 Matlab 的风格。因此，用户可以以函数式风格（“Matlab 风格”）或传统的面向对象 Python 风格（见下文）生成图形。

*Matplotlib* (https://matplotlib.org/) 包含不同的模块和功能：

**matplotlib.pyplot** 这是通常用于生成图形的模块。它提供了对 *matplotlib* 中绘图库的接口，按照惯例在 Python 函数和模块中通过以下方式导入：

![](img/64690bba7f59195a9557466a1731119a_68_0.png)

图 4.3：*matplotlib* 中图形的基本元素。画布可以是图形窗口，但也可以是 PDF 文件或浏览器中的一个部分。它很少需要直接操作，例如将图形窗口定位在计算机屏幕上。

#### 4.2.1 函数式与面向对象方法

Python 绘图可以采用类似 Matlab 的函数式风格，也可以采用更 Pythonic 的面向对象方式。这些风格都是完全有效的，各有优缺点。唯一需要注意的是避免在自己的代码中混合使用这些编码风格。

首先，考虑常用的函数式 "pyplot" 风格：

```python
import matplotlib.pyplot as plt
```

`pyplot` 处理许多细节，例如为绘图创建图形和坐标轴，这样用户就可以专注于数据分析。

**Matplotlib.mlab** 包含许多在 Matlab 中常用的函数，例如 `find`、`griddata` 等。

**后端** *Matplotlib* 可以生成多种不同格式的输出，这些格式被称为 "后端"：

- 在 *Jupyter* notebook 或 *Jupyter* Qt 控制台中，命令 `%matplotlib inline` 将输出定向到当前浏览器窗口。
- 在相同环境中，`%matplotlib qt5` 将输出定向到单独的图形窗口（图 2.10）。这允许平移和缩放绘图，并允许用户使用命令 `plt.ginput` 在绘图上交互式地选择点。
- 使用 `plt.savefig` 可以轻松将输出定向到外部文件，例如 PDF、PNG 或 JPG 格式。

*pylab* 是一个便捷模块，它在单个命名空间中批量导入 *matplotlib.pyplot*（用于绘图）和 *numpy*（用于数学运算和数组操作）。尽管许多示例使用 *pylab*，但已不再推荐使用。

查找 *matplotlib* 提供的众多图像类型实现的最简单方法是浏览 *matplotlib* 图库 (https://matplotlib.org/gallery/)，并将相应的 Python 代码复制到你的程序中。

其他有趣的绘图包和资源包括：

- *pandas*（基于 *matplotlib* 构建）也提供了许多便捷的方式来可视化 DataFrame，因为坐标轴和线条标签已由列名定义。
  https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html
- *PyQtGraph* 是一个用于科学图形和图形用户界面（GUI）的强大库。该库由于大量利用 numpy 进行数值计算以及 Qt 的 GraphicsView 框架进行快速显示，因此速度非常快。（另见第 12.4.2 节。）
  http://pyqtgraph.org/
- *bokeh* 是一个 Python 交互式可视化库，其目标是在现代 Web 浏览器中进行展示。*bokeh* 允许创建交互式绘图、仪表板和数据应用程序（见图 4.4）。https://docs.bokeh.org/
- 来自 https://plotly.com 的 *Dash* 用于生成基于 Web 的分析应用程序。
- *ggplot* for Python。它模仿了 *R* 包 *ggplot*，该包深受许多 *R* 用户的喜爱。
  https://github.com/yhat/ggpy

## 第 4 章 数据展示

![图 4.4：Bokeh 使得生成交互式图形变得容易。这里显示了当前光标下元素的信息。](img/64690bba7f59195a9557466a1731119a_70_0.png)

```python
# Import the required packages, with their conventional names
import matplotlib.pyplot as plt
import numpy as np

# Generate the data
x = np.arange(0, 10, 0.2)
y = np.sin(x)

# Generate the plot
plt.plot(x, y)

# Display the plot on the screen
plt.show()
```

请注意，所需图形和坐标轴的创建是由 *pyplot* 自动完成的。其次，一种更 Pythonic 的面向对象风格，在处理多个图形和坐标轴时可能更清晰。与上面的示例相比，只有标题为 "# Generate the plot" 的部分发生了变化：

```python
# Generate the plot
fig = plt.figure()           # Generate the figure
ax = fig.add_subplot(111)    # Add an axis to that figure
ax.plot(x,y)                 # Add a plot to that axis
```

那么，为什么从纯 Matlab 风格转向其他风格时需要额外的输入呢？对于像本例这样非常简单的绘图，唯一的优点是学术性的：更冗长的风格更明确，更清楚地表明了内容的来源和正在发生的事情。对于更复杂的应用程序，这种明确性和清晰度变得越来越有价值，更丰富、更完整的面向对象接口可能会使程序更易于编写和维护。例如，以下几行代码生成一个包含两个上下排列的图形，并清楚地表明哪个绘图放入哪个坐标轴：

```python
# Import the required packages
import matplotlib.pyplot as plt
import numpy as np

# Generate the data
x = np.arange(0, 10, 0.2)
y = np.sin(x)
z = np.cos(x)

# Generate the figure and the axes
fig, axs = plt.subplots(nrows=2, ncols=1)

# On the first axis, plot the sine and label the ordinate
axs[0].plot(x,y)
axs[0].set_ylabel('Sine')

# On the second axis, plot the cosine
axs[1].plot(x,z)
axs[1].set_ylabel('Cosine')

# Display the resulting plot
plt.show()
```

代码²：“getting_started.py” 简要演示了用于科学数据分析的 Python。

#### 4.2.2 交互式绘图

Matplotlib 提供了多种与用户交互的方式。以下示例可能有助于快速创建用于交互式可视化数据检查的用户界面。它们展示了如何

- 在屏幕上定位图形
- 在两个绘图之间暂停，并在几秒钟后自动继续
- 在点击或按键后继续
- 评估键盘输入
- 交互式地显示关于单个数据点的信息，帮助查找和评估异常值。

代码：interactive_plots.py（附录 A）显示了相应的源代码。

### 4.3 保存图形

Matplotlib 提供了多种导出图形的选项。通常区分基于像素的选项（如 PNG 或 TIFF）、基于矢量的选项（如 SVG）或压缩格式（如 JPEG）。其中三种格式特别有用：

JPEG（"联合图像专家组"）是一种压缩格式，推荐用于将要打印或导入其他文档的图形。导出为 JPEG 时，请注意建议指定相对较高的质量等级，以避免压缩伪影。

SVG（"可缩放矢量图形"）在需要在外部应用程序中修改图形时非常有用。SVG 是一种矢量图形格式，允许你在外部应用程序中修改数据的不同方面（LineStyle、LineWidth 等），如下一节所示。

PNG（"便携式网络图形"）是一种压缩的光栅图形格式。它通常用于 Web。

```python
out_file = 'my_figure.jpg'
# specify a resolution of 200 dots-per-inch, and 90% quality
plt.savefig(out_file, dpi=200, quality=90)

print(f'The figure has been saved to {out_file}')
```

**提示：** 当程序生成新文件或修改现有文件时，应始终告知用户。

### 4.4 为演示准备图形

#### 4.4.1 一般考虑

Python 中的所有元素，因此也是 *图形用户界面*（GUI）的所有元素，都是对象（见图 4.3）。因此，图形元素的特性可以在三个阶段确定或修改：

1. 在创建原始图形元素时，
2. 在创建后通过修改元素的属性（例如，一条线有线宽、颜色等），
3. 或在外部图形程序中。

我强烈建议只在 Python 中进行基本的图形调整。然后将图形保存为 SVG 格式，这样你就可以在外部矢量图形程序中修改各个元素和所有细节，例如线宽和颜色、文本大小等。文本大小等属性可能会根据图形的使用方式而变化，通常在图形程序中修改这些属性比必须返回并重新计算图形要容易得多。（这要求数据分析程序仍在运行，输入数据仍然可用，并且它们也位于正确的位置等。）

##### 常用矢量图形程序

**Adobe Illustrator** 我曾经是 Adobe 的粉丝。但自从 Adobe 取消了购买软件的选项，只提供软件订阅后，我就不再使用它了。

**Affinity Designer** 新兴之秀，价格实惠，并且获得了非常好的评价。

**CorelDraw** 商业软件，比 Illustrator 便宜，但比 Inkscape 功能更强大。

**Inkscape** 一个开源的、免费的矢量绘图程序。

##### 图形类型

虽然具体步骤可能因所用程序而略有不同，但总体过程应该几乎相同。

- 在 Python 中创建的 SVG 文件必须导入到矢量图形程序中。
- 所有元素都必须取消分组。（注意，组内可能还有其他分组元素！）

#### 4.4.2 修改 SVG 图形

##### CorelDraw

以下描述了使用 *CorelDraw* 修改从 `sine.svg`（一个由 `matplotlib` 生成的简单正弦波）获取的图形的工作流程：

![](img/64690bba7f59195a9557466a1731119a_73_0.png)

- 文件 | 导入 → 选择 `sine.svg`（图 4.5，左）
- 指定要插入图形的区域
- 对象 | 组合 | 取消组合所有对象
- 选择并删除背景。（这可能需要执行两次，因为可能存在两个背景层。）请注意，背景通常是白色的，只有在插图的 *线框* 视图中才可见（图 4.5，中）
- 选择线条
- 更改元素的线条颜色（通过右键单击所需颜色）和填充颜色（左键单击）。（可以通过单击颜色 ⊠ 选择“无颜色”）
- 调整线宽和线型

对于调整文本元素和标签，我通常通过添加额外的“图层”，并将所有文本（轴标签、线条标签等）移动到该图层来操作。这样我就可以“锁定”图形，并在不用担心曲线的情况下调整标签（图 4.6）。

- 打开对象管理器（窗口 | 泊坞窗 | 对象管理器）
- 单击右上角的黑色箭头/三角形，或对象管理器左下角的“新建图层”符号，添加一个新图层
- 将原始图层命名为“图形”，新图层命名为“标签”
- 选择所有文本元素，并将它们从“图形”移动/拖动到“标签”
- 锁定“图形”
- 选择“标签”，并进行所有所需的文本调整。

![](img/64690bba7f59195a9557466a1731119a_74_0.png)

图 4.6：*CorelDraw* 中 *对象管理器* 的屏幕截图。右上角的黑色箭头允许你生成一个新图层。

##### Affinity Designer

- 文件 | 置入 → 选择 sine.svg
- 指定要插入图形的区域
- 双击图形
- 图层 | 取消组合所有
- 选择并删除背景。（这可能需要执行两次，因为可能存在两个背景层。）请注意，背景通常是白色的，只有在插图的“线框”视图中才可见（图 4.5，中）。
- 使用节点工具选择线条
- 使用快捷键 X 在 *填充* 颜色和 *线条* 颜色之间切换。将 *填充* 更改为 *空*（通过左键单击颜色 ⊠），并将 *颜色* 更改为所需颜色。
- 调整线宽和线型

以及在单独的图层中处理所有文本：

- 在图层面板中，选择添加图层
- 将原始图层命名为“图形”，新图层命名为“标签”
- 使用移动工具选择所有文本元素，使用 CTRL+G 将它们组合，并在图层面板中将该组命名为“文本”。
- 将此组从“图形”移动/拖动到“标签”
- 锁定“图形”
- 选择“标签”，并进行所有所需的文本调整。

##### Inkscape

在 Inkscape 中，该过程与其他程序类似。Inkscape 是免费且开源的，可以完成工作。但在我看来，它不如商业程序直观和方便。

- 文件 | 导入 → 选择 sine.svg
- 使用选择和移动工具选择图形，右键单击并取消组合
- 选择所选线条，然后键入 Ctrl+Shift+F 调整填充和描边属性
- 键入 Ctrl+Shift+L 进入图层，为文本添加一个新图层，并将其放置在图层 1 之上
- 要将现有标签从图层 1 移动到文本图层，请将所有标签组合在一起，选择它们，然后键入 Shift+PageUp。

### 4.5 显示数据集

下面列出了最重要的 *matplotlib* 图形类型的简短列表。

#### 4.5.1 单变量数据的绘图

以下示例都具有相同的格式。只有“绘图命令”行会更改。

```
# Import standard packages
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# Generate the data
x = np.random.randn(500)

# Plot-command start -----------------------
plt.plot(x, '.')
# Plot-command end -------------------------

# Show plot
plt.show()
```

##### 散点图

这是表示“单变量”数据（即具有单个变量的数据）的最简单方法：只需绘制每个单独的数据点。相应的绘图命令是

```
plt.plot(x, '.')
```

生成散点图时需要考虑的事项：

- 如果数据不是序列的一部分（例如，作为时间函数的数据），请 *不要* 用线连接数据点。
- 如果数据点很少，使用‘o’或‘*’代替‘.’作为绘图符号可能在美学上更令人愉悦，从而产生更大的点大小（图 4.7）。

![](img/64690bba7f59195a9557466a1731119a_76_0.png)

图 4.7：散点图（来自代码量词（“CQ”）show_plots.py）。

注意：在 x 轴上只有少量离散值的情况下（例如 Group1、Group2、Group3），稍微分散重叠的数据点（也称为“添加抖动”）可能有助于显示每个数据点。示例可在 http://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.stripplot.html 找到。

##### 直方图

直方图提供了数据分布的良好初步概览。箱宽是任意的，直方图的平滑度取决于所选的箱宽。直方图可以表示为频率直方图，只需计算每个箱中的样本数量即可。通过使用命令 plt.histogram 的选项 density=True，可以“归一化”直方图，这对应于将频率计数除以样本总数。在这种情况下，每个箱的值对应于在相应数据范围内找到数据值的概率，并且所有值的总和正好为 1（图 4.8）。

```
plt.hist(x, bins=25, density=True)
```

![](img/64690bba7f59195a9557466a1731119a_76_1.png)

图 4.8：密度直方图用条形表示在相应箱中找到单个数据样本的概率（来自 CQ show_plots.py）。

##### 误差线

误差线是比较测量值时显示平均值和变异性的常用方法。请注意，必须始终明确说明误差线是对应于数据的 *标准差* 还是 *标准误*。*标准误*（见第 7.2.2 节）使得容易辨别组间的统计差异：当两组的标准误的误差线重叠时，可以确定两个平均值之间的差异在统计上不显著（*p* > 0.05）。（然而，反之则不一定成立！）

以下命令还显示了如何用字符串替换 x 轴上的刻度标签（图 4.9）：

```
weight = {'USA':89, 'Austria':74}
weight_SD_male = 12
plt.errorbar([1,2], weight.values(), yerr=weight_SD_male * np.r_[1,1],
    capsize=5, linestyle='', marker='o')
plt.xlim([0.5, 2.5])
plt.xticks([1,2], weight.keys())
plt.ylabel('Weight [kg]')
plt.title('Adult male, mean +/- SD')
```

![](img/64690bba7f59195a9557466a1731119a_77_0.png)

##### 箱线图

箱线图在科学出版物中经常用于表示两个或更多组中的值。箱子的底部和顶部分别表示“第一四分位数”（即大于 25% 数据的值）和“第三四分位数”（即大于 75% 数据的值）。箱子内的线显示中位数（大于 50% 数据的值）。换句话说，箱子包含 50% 的数据样本（图 4.10）。（有关箱线图的更多信息可在第 7 章中找到。）

```
plt.boxplot(x, sym='*')
```

![](img/64690bba7f59195a9557466a1731119a_78_0.png)

图 4.10：箱线图（来自 CQ show_plots.py）。

##### 分组条形图

对于某些应用，*pandas* 的绘图功能可以方便地生成有用的图形，例如分组条形图（图 4.11）：

```
df = pd.DataFrame(np.random.rand(7, 3),
                  columns=['one', 'two', 'three'])
df.plot(kind='bar', grid=False)
```

![](img/64690bba7f59195a9557466a1731119a_78_1.png)

图 4.11：使用 *pandas* 生成的分组条形图（来自 CQ show_plots.py）。

##### 饼图

*饼图* 可以使用多种不同的选项生成。这里我使用统计可视化包 *seaborn* 的颜色映射，通常导入为 sns。除了许多统计可视化功能外，*seaborn* 还提供了一些实用的颜色映射（https://seaborn.pydata.org/tutorial/color_palettes.html）（图 4.12）。

```
import seaborn as sns
import matplotlib.pyplot as plt

txtLabels = 'Cats', 'Dogs', 'Frogs', 'Others'
fractions = [45, 30, 15, 10]
offsets =(0, 0.05, 0, 0)
```

## 程序：数据展示

代码³：`show_plots.py` 包含生成本节图表的 Python 代码。

#### 4.5.2 多变量数据的绘图

简洁性与信息密度之间总是存在权衡。应注意保持将更多信息放入单个图表中的绘图对读者来说是可理解的。

##### 散点图

二维数据（“双变量数据”）的散点图可以通过符号大小添加额外信息。这种类型的绘图仍然非常直观易懂。
为了使绘图可重现，我使用命令 `np.random.seed` 为随机数生成指定一个“种子”（图 4.13）：

```python
np.random.seed(12)
data = np.random.rand(50, 3)
plt.scatter(data[:,0], data[:,1], s=data[:,2]*300)
```

![](img/64690bba7f59195a9557466a1731119a_79_0.png)

图 4.12：“有时会下倾盆大雨”（来自 CQ `show_plots.py`）。

![](img/64690bba7f59195a9557466a1731119a_80_0.png)

图 4.13：带有缩放数据点的散点图（来自 CQ show_plots.py）。

##### 3D 绘图

三维或更多维度的数据有时被称为“多变量数据”。对于 3D 绘图，*matplotlib* 要求导入单独的模块，并且必须显式声明 3D 绘图的坐标轴。

**注意：** 请谨慎使用 3D 绘图，因为通常几乎不可能从 3D 绘图中估算定量关系。

一旦正确定义了 3D 绘图坐标轴，绘图就很简单了。这里有两个例子（图 4.14）：

```python
# imports specific to the plots in this example
import numpy as np
from matplotlib import cm
from mpl_toolkits.mplot3d.axes3d import get_test_data

# Twice as wide as it is tall.
fig = plt.figure(figsize=plt.figaspect(0.5))

#---- First subplot
# Note that the declaration "projection='3d'"
# is required for 3d plots!
ax = fig.add_subplot(1, 2, 1, projection='3d')

# Generate the grid
X = np.arange(-5, 5, 0.1)
Y = np.arange(-5, 5, 0.1)
X, Y = np.meshgrid(X, Y)

# Generate the surface data
R = np.sqrt(X**2 + Y**2)
Z = np.sin(R)

# Plot the surface
surf = ax.plot_surface(X, Y, Z, rstride=1, cstride=1,
                      cmap=cm.GnBu, linewidth=0, antialiased=False)
ax.set_zlim3d(-1.01, 1.01)

fig.colorbar(surf, shrink=0.5, aspect=10)

#---- Second subplot
ax = fig.add_subplot(1, 2, 2, projection='3d')
X, Y, Z = get_test_data(0.05)
ax.plot_wireframe(X, Y, Z, rstride=10, cstride=10)

outfile = '3dGraph.jpg'
plt.savefig(outfile, dpi=200)
print(f'Image saved to {outfile}')
plt.show()
```

![](img/64690bba7f59195a9557466a1731119a_81_0.png)

图 4.14：两种类型的 3D 图。**左：** 曲面图。**右：** 线框图（来自 CQ show_plots.py）。

### 4.6 练习

1.  **绘制数据** 从命令行创建两个周期的带噪声正弦波，具有以下属性：振幅 = 1，频率 = 0.3 Hz，采样率 = 100 Hz。向这些数据添加标准差为 0.5 的高斯随机噪声。

    *   绘制数据，标记 x 轴和 y 轴，并为绘图添加标题。

    *   当这可行时，获取你的命令历史记录，清理它，并创建一个 Python 函数，该函数

        *   接受周期数和频率作为输入
        *   将其余参数设置为如上所述
        *   显示生成的图形

    *   在函数中定义振幅之后的某个位置设置一个断点，并检查该点的工作区变量。将振幅修改为 2 并继续执行函数。

![](img/64690bba7f59195a9557466a1731119a_82_0.png)

2.  **修改图形** 从以下开始

    -   绘制一个正弦波，并
    -   在 $y=0.8$ 处添加一条水平线。
    -   然后找到 *matplotlib* 命令来注释绘图上的一个点，并注释水平线与正弦曲线的交点。这将给你原始的 *matplotlib* 图形（图 4.15，左）。
    -   将图形保存为 SVG 格式。使用矢量图形程序，修改绘图的线条属性，并修改注释的文本（图 4.15，中）。
    -   使图形看起来像手绘草图，如右侧面板所示。查看 *matplotlib* 文档中提供该功能的命令 `plt.xkcd()`。

![](img/64690bba7f59195a9557466a1731119a_82_1.png)

图 4.15：**左**：原始 *matplotlib* 图形，带有注释。**中**：SVG 图形，在矢量图形程序中修改。**右**：与左图相同，但使用了 `plt.xkcd()`。

# 第 5 章

## 数据滤波

通常，一维数据是以相等的增量采样的。例如，以 1 kHz 频率记录的位置数据。本章大部分内容集中于分析此类规则采样的数据。第一节建立了基本术语。第二节介绍了“线性时不变”滤波器以及非线性滤波器。第三节讨论了这些滤波器的脉冲响应、阶跃响应和频率响应，以及时延问题。第四章介绍了最常见滤波任务的不同解决方案：信号的平滑、微分和积分。一个高级展望介绍了常见但更复杂的数据平滑方法，这些方法也可以应用于不规则采样的数据。我们将简要讨论*局部回归平滑*（“LOESS 滤波”）、*B 样条*和*核密度估计*（“KDE 图”）。最后一节展示了 FIR 滤波器和形态学滤波器背后的基本概念如何也能应用于更高维度的数据，例如图像。

![](img/64690bba7f59195a9557466a1731119a_83_0.png)

数据分析的第一步通常涉及以下一项或多项任务：

-   平滑数据
-   微分
-   低通、高通或带通滤波
-   消除异常值（形态学滤波器）
-   积分。

例如，图 5.1（上）显示了一个一维（1D）数据信号。原始数据不仅包含信号（正弦波），还包含低频漂移和高频噪声。理想情况下，滤波器应消除所有不需要的成分。在其他情况下，我们可能希望使用滤波器从二维（2D）信号（例如图像）中提取轮廓（图 5.1，下）。

### 5.1 传递函数

要分析信号，你必须修改它们。如果输入数据称为 $x$，输出数据称为 $y$，这可以用图 5.2 中的图表示意性地表示。

![](img/64690bba7f59195a9557466a1731119a_84_0.png)

*传递函数*描述了输入信号到输出信号的映射。在图表中，它通常由一个带标签的方框表示，如图 5.2 所示。
对于纯放大的简单情况，通常使用三角形代替方框（图 5.3）：

$$y = g * x \tag{5.1}$$

振幅的变化 $g$ 称为传递函数的“增益”。

![](img/64690bba7f59195a9557466a1731119a_84_1.png)

对于离散值信号，这意味着输出仅取决于瞬时输入：

$$y(n) = g * x(n) \tag{5.2}$$

当系统的增益跨越多个数量级时，系统行为在对数尺度上更容易可视化。在这种情况下，振幅的相对变化通常以*分贝*（$dB$）表示：

$$attenuation = 20 * log_{10} \left( \frac{a_{out}}{a_{in}} \right) \text{dB}. \tag{5.3}$$

例如，振幅减少 2 倍对应于 6 dB 的衰减，减少 10 倍对应于 20 dB 的衰减。

### 5.2 滤波器类型

本节介绍了最常见的滤波器类型：*有限脉冲响应（FIR）*滤波器和*无限脉冲响应（IIR）*滤波器，两者都是*线性时不变（LTI）*滤波器，以及*形态学滤波器*，如中值滤波器。

#### 5.2.1 线性时不变（LTI）滤波器

在大多数情况下，线性滤波器是*线性时不变（LTI）*滤波器。线性的一个必要条件是“输入加倍，输出也加倍”。或者更正式地说：

**线性** 线性系统的决定性测试是：如果输入 $x_1(t)$ 产生输出 $y_1(t)$，$x_2(t)$ 产生 $y_2(t)$，那么输入 $a * x_1(t) + b * x_2(t)$ 必须产生输出 $a * y_1(t) + b * y_2(t)$。这些是线性系统的*叠加*和*缩放*特性。对于
$$x_k(t_i) \rightarrow y_k(t_i), k = 1, 2$$
我们得到
$$a_1 * x_1(t_i) + a_2 * x_2(t_i) \rightarrow a_1 * y_1(t_i) + a_2 * y_2(t_i) .$$

**时不变性** 这意味着系统系数在研究期间不会改变。

线性系统的一个例子是 $y(t_i) = 3 * x(t_i) + 2 * x(t_{i-1})$。一个明显的反例，即非线性系统，将是 $y(t_i) = x(t_i)^2$。一个不太明显的、*不*满足我们线性定义的系统例子是 $y(t_i) = x(t_i) + c$：虽然该系统在空间中描述了一条直线，但输入加倍并不会使输出加倍，除了平凡情况 $c = 0$。

#### 5.2.2 有限脉冲响应（FIR）滤波器

线性滤波器的叠加和缩放特性允许两种独立的方式来分析 LTI 滤波器：*输入视角*从给定的输入开始，研究该输入对后续输出的影响；相反，*输出视角*分析输入的哪些部分对给定的输出值有贡献。

我们从 FIR 滤波器的输出视角开始，由公式 (5.6) 表示。（相应的输入视角是*脉冲响应*，它评估单个输入样本的变化对输出的影响。脉冲响应在下面的第 5.3 节中描述。）

对于 $k$ 阶 FIR 滤波器，输出由最后 $k + 1$ 个输入的加权和决定，权重为 $w(k)$：
$$y(n) = \sum_{i=0}^{k} w_i * x(n - i) =$$
$$= w_0 * x(n) + w_1 * x(n - 1) + \cdots + w_k * x(n - k)$$

##### 示例：移动平均

![](img/64690bba7f59195a9557466a1731119a_86_0.png)

如果滤波器值选择为
$$w_i = \frac{1}{k+1}, \quad i = 0 : k \tag{5.7}$$
则该滤波器对最近的 k+1 个数据点进行平均。例如，$k=2$ 表示一个对最近三个数据点进行平均的滤波器。这通过权重向量来实现：
$$\mathbf{w} = \left[ \frac{1}{3} \quad \frac{1}{3} \quad \frac{1}{3} \right] \tag{5.8}$$
例如，对于第11个数据点（$n=10$，记住计数从0开始），其输出值为：
$$y(10) = w_0 * x(10) + w_1 * x(9) + w_2 * x(8) = \frac{x(10) + x(9) + x(8)}{3} \tag{5.9}$$

![](img/64690bba7f59195a9557466a1731119a_86_1.png)

我们可以在Python中使用`signal.lfilter`命令来实现公式 (5.6) 和 (5.8)，即使用平均滤波器进行平滑处理（图 5.5）：

```
import numpy as np
from scipy import signal
w = np.ones(3)/3
y = signal.lfilter(w, 1, x)
```

其中 $\mathbf{w}$ 是包含权重的向量，$\mathbf{x}$ 是包含输入的向量。命令 `signal.lfilter` 的参数“1”将在我们下面讨论更通用的IIR滤波器时进行解释。

公式 (5.6) 有时也称为信号 **x** 与 *卷积核* **w** 的 *卷积*，并写作：

$$y(n) = w(k) * x(n) \quad (5.10)$$

换句话说：

> 应用权重为 **w** 的FIR滤波器等价于信号与 **w** 进行卷积。

#### 5.2.3 无限脉冲响应（IIR）滤波器

虽然FIR滤波器的输出仅取决于输入信号（公式 (5.6)），但滤波器的通用输出也可能取决于输出信号最近的 $m$ 个值：

$$y(n) + a_1 * y(n-1) + \cdots + a_m * y(n-m) = b_0 * x(n) + b_1 * x(n-1) + \cdots + b_k * x(n-k) \quad (5.11)$$

或等价地

$$\sum_{j=0}^{m} a_j * y(n-j) = \sum_{i=0}^{k} b_i * x(n-i) \quad (5.12)$$

其中 $a_0 = 1$。系数 $a_i$ 和 $b_j$ 唯一地确定了这种类型的滤波器，通常被称为“无限脉冲响应”（IIR）滤波器（图 5.6 和 5.7）。滤波器的“阶数”定义为公式 (5.12) 中 $m$ 和 $k$ 的较大值。通过重新组织方程，可以更明显地看出这些滤波器的反馈特性：

$$y(n) = [b_0 x(n) + b_1 x(n-1) + \cdots + b_k x(n-k)] - [a_1 y(n-1) + \cdots + a_m y(n-m)] \quad (5.13)$$

![](img/64690bba7f59195a9557466a1731119a_87_0.png)

虽然为IIR滤波器找到所需的系数（$\mathbf{a}$, $\mathbf{b}$）比FIR滤波器更困难，但IIR滤波器的优势在于它们计算效率更高，并且能以更少的系数实现更好的频率选择性。

##### 示例：指数平均滤波器

**指数衰减** 当信号的变化与信号的幅度成正比时，信号呈指数变化：

$$y_n = \alpha * y_{n-1} \quad (5.14)$$

![](img/64690bba7f59195a9557466a1731119a_88_0.png)

当 α > 1 时，信号呈指数增长；当 α < 1 时，信号呈指数衰减。例如，当 α = 1/2 时，我们得到（图 5.8）：

$$y_i = y_0 * \left[1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \dots\right]$$

**与输入信号的组合** 当新的输出状态 $y(n)$ 是输入信号 $x(n)$ 和前一个输出状态 $y(n-1)$ 的反馈的加权组合时，所得滤波器可以写为：

$$y(n) = \alpha * x(n) + (1 - \alpha) * y(n-1) \quad (5.15)$$

该滤波器被称为“指数平均滤波器”或“泄漏积分器”。从公式 (5.12) 可以看出，将所有包含 $y$ 的项移到左边，我们得到反馈系数 $\mathbf{a} = [1, -(1 - \alpha)]$；将所有包含 $x$ 的项移到右边，我们得到前馈系数 $\mathbf{b} = [\alpha]$。还可以看出，指数衰减是指数平均滤波器的脉冲响应。

这个滤波器的优点在于它是一个具有单一参数的平滑滤波器：通过调整 $\alpha$，可以确定输出对输入噪声的敏感度。

**Python实现** IIR滤波器可以通过指定系数 $\mathbf{a}$ 和 $\mathbf{b}$（对于FIR滤波器：$a = 1$）使用 `signal.lfilter` 命令来实现：

```python
import numpy as np
from scipy import signal

# Dummy input_data and parameter
x = np.random.randn(1000)
alpha = 0.5

# IIR filter coefficients for exponential averaging filter
a = [1, -(1-alpha)]
b = [alpha]

# Apply the filter
y = signal.lfilter(b,a,x)
```

##### FIR与IIR滤波器的区别

FIR滤波器的优点是其简单性；IIR滤波器的优点是对于给定的滤波器阶数，可以实现更陡峭的频率响应。*有限脉冲响应滤波器* 和 *无限脉冲响应滤波器* 这两个名称源于每种滤波器对脉冲输入的不同行为。为了直观地展示这一点，我们可以实现每种滤波器类型的一个示例：

```python
# Listing 5.1: fir_vs_iir.py
""" Show the effect of an FIR- and an IIR-filter on an impulse """

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal

# Generate the impulse and the time-axis
xx = np.zeros(20)
xx[5] = 1
tt = np.arange(20)

# Put the results into a Python-dictionary
data = {}
data['before'] = xx
data['after_fir'] = signal.lfilter(np.ones(5)/5, 1, xx)
data['after_iir'] = signal.lfilter([1], [1, -0.5], xx)

# Show the results
plt.plot(tt, data['before'], 'o', label='input', lw=2)
plt.plot(tt, data['after_fir'], 'x-', label='FIR-filtered', lw=2)
plt.plot(tt, data['after_iir'], '.:', label='IIR-filtered', lw=2)

# Format the plot
plt.xlabel('Timesteps')
plt.ylabel('Signal')
plt.legend()
plt.xticks(np.arange(0, 20, 2))
plt.gca().margins(x=0, y=0.02)

# Save and show the image
out_file = 'FIRvsIIR.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

此代码生成图 5.8。在此图中，我们可以看到：

- FIR滤波器的时间延迟
- 脉冲对FIR滤波后数据的有限影响
- IIR滤波器的即时响应
- 脉冲对IIR滤波后数据的无限影响

![](img/64690bba7f59195a9557466a1731119a_90_0.png)

图 5.8：FIR和IIR滤波器行为的比较。实线显示了FIR滤波器（一个 *5点平均滤波器*）的脉冲响应，只有5个值不为零。相比之下，*指数平均滤波器*（一种IIR滤波器）的输出永远不会回到零（来自清单 5.1）。

#### 5.2.4 形态学滤波器

FIR滤波器和IIR滤波器都是 *线性滤波器*，因为滤波器系数仅线性地进入传递函数。虽然这种线性滤波器擅长消除具有高斯分布的噪声，但对于其他任务（例如去除极端异常值）则效果不佳。数据中的此类尖峰可能由故障传感器或实验装置中的松动连接引起。对于此类任务，所谓的“形态学滤波器”可能很有用。这些形态学滤波器不使用输入/输出的加权平均值，而是使用数据窗口内元素的以下数据特征：

- 最小值
- 最大值
- 中位数
- 范围

例如，为了去除极端异常值，*中值滤波器* 比线性滤波器提供更好的噪声抑制，如下例所示。在图 5.9 中，信号有两个异常值，一个在 $t=5$，一个在 $t=15$。平均滤波器已调整以补偿延迟，平均滤波器和中值滤波器的窗口大小均为3。

```python
# Listing 5.2: median_filter.py
""" Demonstration of linear and non-linear filters on data with extreme outliers """

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal

# Create the data
x = np.zeros(20)
x[10:] = 1

# Add some noise-spikes
x[[5,15]] = 3

# Median filter the signal
x_med = signal.medfilt(x, 3)

# Average filtered data
b = np.ones(3)/3
x_filt = signal.lfilter(b, 1, x)

# Plot the data
plt.plot(x, 'o', linestyle='dotted', label='rawdata')
plt.plot(x_filt[1:], label='average')
plt.plot(x_med, label='median')

plt.xlim([0, 19])
plt.xticks(np.arange(0,20,2))
plt.legend()

ax = plt.gca()
ax.margins(x=0, y=0.02)

# Save and show the image
out_file = 'MedianFilter.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

![](img/64690bba7f59195a9557466a1731119a_91_0.png)

图 5.9：具有极端异常值的数据（蓝色，虚线），平均滤波后（橙色，实线），以及中值滤波后（绿色，实线）（来自清单 5.2）。

### 5.3 滤波器特性

有三种常用方法来表征线性时不变滤波器对给定输入信号的影响：

-   冲激响应
-   阶跃响应
-   频率响应

这三种表示方式包含完全相同的信息。

#### 5.3.1 冲激响应与阶跃响应

*冲激*是一种输入，其中一个值为1，其余所有值均为零（图5.10）。

$x(i) = 1$ 当 $i = k$
$x(i) = 0$ 当 $i \neq k$

相比之下，*阶跃*从零跳变到一并保持不变。

> 冲激响应的输出（在点 $k$ 附近）恰好是FIR滤波器的权重系数 $\mathbf{w}$。

![](img/64690bba7f59195a9557466a1731119a_92_0.png)

图5.10：一个5点移动平均滤波器的冲激响应和阶跃响应。（来自F5_filter_characteristics.py，附录A。）

#### 5.3.2 频率响应

线性时不变传递函数的一个重要特性是，具有给定频率的正弦输入总是导致相同频率的正弦输出，只是相位和/或幅度发生了改变（见图5.11）。

![](img/64690bba7f59195a9557466a1731119a_93_0.png)

传递增益的幅度和相位可以方便地表示为一个复数：幅度对应于复数的长度，相位对应于角度（图5.12）。

![](img/64690bba7f59195a9557466a1731119a_93_1.png)

这可以用来表征滤波器的响应。例如，图5.13显示了一个5点平均滤波器的归一化频率响应，该响应由命令 `scipy.signal.freqz` 生成。注意，增益通常以对数刻度（dB）表示，如公式（5.3）所定义。

![](img/64690bba7f59195a9557466a1731119a_93_2.png)

图5.13的x轴包含*归一化频率*，其中1对应于*奈奎斯特频率*。根据*奈奎斯特-香农采样定理*，信号中的信息只能在以下频率范围内被忠实地再现：

$$f_{Nyquist} = \frac{rate}{2}$$

更高的信号频率会引入伪影，如图1.4所示。例如，对于1 kHz的采样率，奈奎斯特频率将是500 Hz。图5.14显示了在1 kHz采样率下，5点平均滤波器对105 Hz正弦输入的影响。图5.13中对应的增益和相位值用*标记。

![](img/64690bba7f59195a9557466a1731119a_94_0.png)

图5.14：在1 kHz采样率下，5点平均滤波器对105 Hz频率的影响。输入和输出的指示性第二极大值在附带的程序F5_filter_characteristics.py中用于数值估计增益和相位（来自F5_filter_characteristics，附录A）。

对于连续系统，频率响应也可以通过函数 `scipy.signal.bode` 获得（见第10.4节）。

#### 5.3.3 因果滤波器中的伪影，以及非因果滤波器

##### 因果滤波器

到目前为止讨论的所有滤波器都表现出一些“初始瞬态”，即由FIR和IIR滤波器的初始化值引起的伪影，并且仅出现在信号的开始处。此外，它们总是存在输出相对于输入的时间延迟（图5.15）。初始瞬态是由于当 $i < length_{Filter}$（在图5.15中为前四个点）时，滤波器窗口比已有的输入数据更长。按照惯例，相应的缺失输入值被设置为0，并且最好在数据分析中忽略这些瞬态。第二个一致的影响是输出数据的延迟，这对于实时数据分析尤其重要：实时滤波器只能作用于已有的数据，导致输出相对于输入存在恒定的延迟。

##### 非因果滤波器

**居中分析窗口** 对于离线分析，使用一个以当前位置为中心的窗口通常更方便（图5.16）。这消除了滤波输出信号 $y$ 相对于输入信号 $x$ 的时间延迟问题。在数字信号处理的语言中，这被称为*非因果滤波器*，因为在评估 $y_i$ 时包含了未来的点——这在数据的实时分析中是不可能的。

![](img/64690bba7f59195a9557466a1731119a_95_0.png)

图5.15：FIR滤波器的效果，这里是一个5点平均滤波器。虽然初始瞬态和时间延迟是因果滤波器的普遍特征，但对极值的低估是平均滤波器特有的，可以通过使用Savitzky-Golay滤波器（见下一节）来避免。

$$y_n = \sum_{m=-k}^{k} w_m x_{n+m}$$ (5.17)

![](img/64690bba7f59195a9557466a1731119a_95_1.png)

图5.16：使用居中窗口的滤波器（离线分析）。

**Filtfilt** 另一种非因果滤波器 `scipy.signal.filtfilt` 通过两次运行滤波器来避免这种延迟：一次从前往后，一次从后往前。然而，要小心，因为这种滤波器的双重应用也会改变滤波器的特性！

### 5.4 应用

本节讨论信号的*平滑*、*微分*和*积分*。由于所谓的“Savitzky–Golay滤波器”（一种FIR滤波器）可用于平滑和微分，我们首先介绍该滤波器。

带通滤波器，即仅传输有限频率范围内数据的滤波器，在此不作专门讨论。但应注意，下文介绍的巴特沃斯滤波器（第5.4.2节）不仅可用于平滑，还可用于高通和带通滤波。

#### 5.4.1 Savitzky–Golay滤波器

**定义**

上述移动平均滤波器快速且简单，但其输出不太准确。例如，它系统地低估了信号峰值附近的真实信号值（见图5.15）。这个问题可以通过另一种类型的FIR滤波器——*Savitzky–Golay滤波器*（Savitzky and Golay 1964; Madden 1978; 数值实现在Press et al. 2007中有很好的描述）来消除。为了平滑曲线，Savitzky–Golay滤波器将一个阶数为 *q* 的多项式拟合到周围的 *2m + 1* 个数据点，并使用其中心点的值作为该点的输出（图5.16）。为了计算输入信号的一阶导数，取拟合多项式在中心点的斜率；对于二阶导数，取曲率，等等。令人惊讶的是，这种多项式拟合可以通过一个简单的FIR滤波器实现。Savitzky–Golay滤波器的优点之一是，只需确定一次滤波器系数 **w**，因为它们不依赖于输入信号。

![](img/64690bba7f59195a9557466a1731119a_96_0.png)

图5.17：Savitzky–Golay滤波器的原理。

图5.17展示了Savitzky–Golay滤波器的原理：

1.  对于给定的x值…
2.  选择一个关于x对称的窗口，然后…
3.  计算这些数据的最佳多项式拟合，并且…
4.  对于平滑，取拟合曲线的中心点；
    对于一阶导数，取该点的切线；
    对于二阶导数，取曲率，等等。

因此，Savitzky–Golay滤波器需要以下参数：

-   *多项式拟合的阶数*（例如，二次拟合为“2”）
-   *数据窗口的大小*（必须是奇数，例如“9”）
-   *导数的阶数*（例如，平滑为“0”，一阶导数为“1”）
-   *采样率*（单位Hz，例如“100”；平滑时不需要）

`scipy` 中的两个命令实现了所有所需的功能：
对于平滑以及导数，可以使用 `scipy.signal` 包中的命令 `savgol_filter`。如果需要显式获取滤波器系数 **w**，可以使用命令 `savgol_coeffs` 来获取适用于一般多项式和窗口大小的系数。

##### 示例

**示例1** 使用最佳拟合的二阶多项式对数据进行平滑，该多项式拟合在五点窗口内的数据，可以通过具有以下系数的FIR滤波器实现：

```
from scipy import signal

w = signal.savgol_coeffs(window_length=5, polyorder=2, deriv=0)
#w = [-0.09, 0.34, 0.49, 0.34, -0.09]
filtered = signal.lfilter(w,1,in_data)
```

或等效地

```
filtered = signal.savgol_filter(in_data, window_length=5, polyorder=2, deriv=0)
```

**示例2** 下文介绍的“三次微分器”（公式5.21）等效于

```
signal.savgol_filter(in_data, window_length=5, polyorder=3, deriv=1)
```

##### 注释

**Savitzky–Golay滤波器的优点** 它们效率高；计算高阶导数非常方便；并且平滑和求导可以同时进行。

**Savitzky–Golay滤波器的缺点** 它们没有清晰的频率响应。换句话说，增益仅随着频率增加而逐渐降低。例如，如果只希望200 Hz以下的频率分量通过滤波器，则其他滤波技术更可取，例如巴特沃斯滤波器（见第5.4.2节）。此外，如果已知真实信号的理想信号特性，*维纳滤波器*虽然应用更复杂，但可能产生更好的结果（Wiener 1942）。

#### 5.4.2 规则采样数据的平滑

已经介绍了一些平滑滤波器：

-   移动平均滤波器（见第5.2.2节）
-   指数平均滤波器（见第5.2.3节）
-   中值滤波器（见第5.2.4节）
-   Savitzky–Golay滤波器（见第5.4.1节）

另一个重要的平滑滤波器是*巴特沃斯低通滤波器*：

##### 巴特沃斯低通滤波器

`scipy.signal` 命令 `butter` 可以提供与*巴特沃斯滤波器*对应的 IIR 滤波器的 $[b, a]$ 系数。巴特沃斯滤波器是一种信号处理滤波器，其设计目标是在通带内具有尽可能平坦的频率响应。因此，它也被称为“最大平坦幅度”滤波器。它可以用作低通、高通或带通滤波器。

例如，对于 1 kHz 的采样率（因此奈奎斯特频率为 500 Hz），一个 3 dB 截止频率为 40 Hz、滤波器阶数为 5 的巴特沃斯低通滤波器可以通过以下代码获得：

```
from scipy.signal import butter, lfilter

# Dummy input_data
x = np.random.randn(1000)

nyq = 500
cutoff = 40
filter_order = 5
b,a = butter(filter_order, cutoff/nyq)

filtered = lfilter(b, a, x)
```

**警告：** 对于低滤波频率和高阶（$n \ge 4$）的巴特沃斯滤波器要小心，因为 $[b, a]$ 语法可能由于舍入误差而导致数值问题。在这种情况下，应使用“SOS”（二阶节）语法（这是 IIR 滤波器的推荐形式）或“ZPK”（零点-极点-增益）语法。这些表示方法的描述可以在例如 (Smith 2007) 中找到。

##### 注意事项

-   根据应用需求，其他频率响应可能更可取。例如，*切比雪夫滤波器*比巴特沃斯滤波器提供更陡峭的频率响应，而*贝塞尔滤波器*的优势在于它们在时域中没有过冲。
-   对于将数据拟合到*参数模型*，使用原始数据几乎总是比使用预平滑数据更好，因为平滑已经丢弃了可用信息。

#### 5.4.3 微分

数据的微分是一项常见的任务。它可以用于根据给定的位置信号找到速度和加速度，寻找极值，确定曲线的切线，以及许多其他应用。在本节中，我们介绍三种数值确定导数的方法。

##### 一阶差分微分

输入信号的微分由下式给出（图 5.18，上）

$$y(n) = \frac{\Delta x}{\Delta t} = \frac{x(n) - x(n-1)}{\Delta t}$$

这给出了 FIR 滤波器的滤波器权重

$$\mathbf{w} = [1, -1] / \Delta t$$

![](img/64690bba7f59195a9557466a1731119a_99_0.png)

##### 中心差分微分器

对于离线分析，中心滤波器可能更可取（图 5.18，下）：

$$\mathbf{w} = [1, 0, -1] * \frac{1}{2 * \Delta t}$$

##### 三次微分器

我们也可以通过取每个点前后的两个样本，并取中心数据点的最佳三次拟合的斜率来对曲线进行微分。（注意，这是 Savitzky-Golay 滤波器的一个特例。）这可以通过以下权重向量实现：

$$\mathbf{w} = [1, -8, 0, 8, -1] * \frac{1}{12 * \Delta t}$$

##### 专用微分器

为了优化噪声和频率响应，已经开发了额外的微分算法，这里不作讨论：

-   Lanczos 微分器 (Lanczos 1961)
-   Parks-McClellan 微分器 (Parks and McClellan 1972)
-   ...

#### 5.4.4 积分

##### 解析积分

典型的运动学记录测量设备提供速度或加速度。例如，*惯性测量单元 (IMU)* 通常提供物体的线性加速度。为了从线性加速度和速度分别获得线性速度和位置，必须对这些数据进行积分：

$$\mathbf{vel}(t) = \mathbf{vel}(t_0) + \int_{t_0}^t \mathbf{acc}(t') \, dt' \quad (5.22)$$

$$\mathbf{x}(t) = \mathbf{x}(t_0) + \int_{t_0}^t \mathbf{vel}(t'') \, dt'' = \mathbf{x}(t_0) + \mathbf{vel}(t_0) * (t - t_0) + \int_{t_0}^t \int_{t_0}^{t''} \mathbf{acc}(t') \, dt' \, dt'' \quad (5.23)$$

如果 $t_0$ 时刻的传感器具有速度 $\mathbf{v}_0$，则位置的变化由下式给出

$$\Delta\mathbf{x}(t) = \mathbf{x}(t) - \mathbf{x}(t_0) = \mathbf{v}_0 * \Delta t + \int_{t_0}^t \int_{t_0}^{t''} \mathbf{acc}(t') \, dt' \, dt'' \quad (5.24)$$

**注意：** 公式 (5.22)–(5.24) 中的加速度是相对于空间的加速度。然而，在使用惯性传感器的测量中，加速度是相对于传感器获得的！补偿这种参考系变化所需的分析数学细节在 Haslwanter (2018) 中有解释。

##### 数值积分

处理离散数据时，积分只能近似确定。将 $t_0$ 和 $t$ 之间的时间分成 n 个宽度为 $\Delta t$ 的等长元素，得到

$$\mathbf{x}(t_n) = \mathbf{x}_0 + \Delta\mathbf{x}_1 + \Delta\mathbf{x}_2 + \cdots + \Delta\mathbf{x}_n \quad (5.25)$$

在离散时间 $t_i(i = 0, \dots, n)$ 测量加速度时，公式 (5.22) 和 (5.23) 必须替换为离散方程：

$$\mathbf{vel}(t_{i+1}) \approx \mathbf{vel}(t_i) + \mathbf{acc}(t_i) * \Delta t \quad (5.26)$$

$$\mathbf{x}(t_{i+1}) \approx \mathbf{x}(t_i) + \mathbf{vel}(t_i) * \Delta t + \frac{\mathbf{acc}(t_i)}{2} * \Delta t^2 \quad (5.27)$$

其中采样周期为 $\Delta t$。^1 使用公式 (5.27) 中的近似来求解公式 (5.25) 可以在 Python 中方便地实现。

直观上，曲线的积分由曲线下的面积给出。虽然积分可以作为 IIR 滤波器执行（参见练习 5.9.1），但使用函数 `np.cumsum` 和 `scipy.integrate.cumtrapz` 提供的一阶和二阶近似更容易（图 5.19）。

## 5.4. 应用

89

![](img/64690bba7f59195a9557466a1731119a_101_0.png)

图 5.19：演示如何数值积分位置数据以获得速度。**上图：** 由 cumsum 累加的面积。**中图：** 由 cumtrapz 累加的面积。**下图：** 来自 cumtrapz 的累积积分（来自清单 5.3）。

```
清单 5.3: integration_demo.py
""" 演示如何数值积分信号 """

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import patches
from scipy.integrate import cumtrapz

# 为图 5.19 生成速度数据
vel = np.hstack((np.arange(10)**2,
                 np.ones(4) * 9**2,
                 np.arange(9, 4, -1)**2,
                 np.ones(3) * 5**2,
                 np.arange(5, 0, -1)**2))
time = np.arange(len(vel))


## 绘制数据
fig, axs = plt.subplots(3, 1, sharex=True)

axs[0].plot(time, vel, '*-')
for ii in range(len(vel)-1):
    ## 对应的梯形角点
    x = [time[ii], time[ii], time[ii+1], time[ii+1]]
    y = [0, vel[ii], vel[ii], 0]
    data = np.column_stack((x,y))
    axs[0].add_patch(patches.Polygon(data, alpha=0.1))
    axs[0].add_patch(patches.Polygon(data, fill=False))
axs[0].set_ylabel('Velocity [m/s]')

axs[1].plot(time, vel, '*-')
for ii in range(len(vel)-1):
    ## 对应的梯形角点
    x = [time[ii], time[ii], time[ii+1], time[ii+1]]
    y = [0, vel[ii], vel[ii+1], 0]
    data = np.column_stack((x,y))
    axs[1].add_patch(patches.Polygon(data))
    axs[1].add_patch(patches.Polygon(data, fill=False))

axs[1].set_ylabel('Velocity [m/s]')


axs[2].plot(time, np.hstack([0, cumtrapz(vel)]))
axs[2].set_ylabel('Distance [m]')
axs[2].set_xlabel('Time [s]')
axs[2].set_xlim([0, len(vel)-1])

# 保存并显示图像
out_file = 'numericalIntegrationPy.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

### 5.5 不规则采样数据的平滑

曲线平滑是一个重要主题，根据需求有不同的解决方案。平滑选项取决于数据的采样方式。如果数据是等间隔采样的，可以使用 FIR 或 IIR 滤波器。但如果数据是以变化的时间延迟记录的，例如使用无线传感器并且偶尔丢失了样本，则需要其他方法。下面列出了一些替代方案。

#### 5.5.1 Lowess 和 Loess 平滑

平滑不规则间隔的一维数据的两种常见方法是“loess”滤波器（代表*局部回归*）和“lowess”滤波器（*局部加权散点图平滑*）。这两种相关的非参数回归方法将多个回归模型与所谓的“基于 k 近邻的元模型”相结合。Loess 是 lowess 的推广。

![](img/64690bba7f59195a9557466a1731119a_102_0.png)

简而言之，需要指定要包含的相邻数据的百分比。对于这些数据，应用加权线性回归。Lowess和Loess使用的传统权重函数是三次方权重函数，$w(x) = (1 - |x|^3)^3 \mathrm{I}_{[|x|<1]}$ (5.28)

$\mathrm{I}_{[...]}$ 是*指示函数*，表示函数参数为真的范围：在此范围内函数值为1，否则为0。

Lowess和Loess在回归所使用的模型上有所不同：lowess使用线性多项式，而loess使用二次多项式。图5.20展示了lowess和loess平滑的一个示例。

```
Listing 5.4: lowess.py
""" Lowess and Loess-Smoothing

Note that this script requires the installation of the packages 'loess' and
'statsmodels'!
"""

import numpy as np
import matplotlib.pyplot as plt
from statsmodels.nonparametric.smoothers_lowess import lowess
from loess.loess_1d import loess_1d

np.random.seed(1234)

# Generate some data
x = np.arange(0,10,0.1)
y = np.sin(x) + 0.2 * np.random.randn(len(x))

# Eliminate some, so that we don't have equal sampling distances
cur_ind = np.where( (x>5) & (x<6) )
x_space = np.delete(x, cur_ind)
y_space = np.delete(y, cur_ind)
plt.plot(x_space, y_space, '.', label='rawdata')

# Smooth the data with Lowess, from the package "statsmodels"
smoothed = lowess(y_space, x_space, frac=0.1)
index, data = smoothed.T
plt.plot(index, data, label='lowess')

# Smooth with Loess, from the package "loess"
x_out, y_out, weights = loess_1d(x_space, y_space, frac=0.1)
plt.plot(x_out, y_out, label='loess')
plt.legend()

# Save and show the image
out_file = 'loess.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

#### 5.5.2 样条

##### 定义

数据的*插值*根据定义总是包含其基于的数据（参见第6.4节）。但这并非总是必需的，所谓的*样条*提供了一种强大的替代方案。样条不仅可用于插值，还可用于数据平滑和微分。

样条的思想源于飞机和造船工业。例如，二战期间的英国飞机工业曾通过将薄木条（称为“样条”）穿过大型设计阁楼地板上布置的点来构建飞机模板，这一技术借鉴自船体设计（图5.21）。在20世纪50年代末和60年代，样条的计算用途被开发用于汽车车身建模。在计算机辅助设计和计算机图形学的计算机科学子领域中，样条因其构造简单、评估便捷且精确，以及通过曲线拟合和交互式曲线设计近似复杂形状的能力而广受欢迎。

*样条*函数如今被定义为变量$x$的次数$<k$的*分段多项式函数*。$k$称为“样条的次数”，$k+1$称为“样条的阶数”。（我知道，这有点令人困惑。）

![](img/64690bba7f59195a9557466a1731119a_104_0.png)

图5.21：一个木制样条（来自Pearson Scott Foresman档案馆，捐赠给维基媒体基金会）。

##### B样条

构建平滑的分段多项式二维和三维轨迹的一种特别简单且强大的选择是所谓的*B样条*。术语*B样条*代表“基样条”，因为任何给定次数的样条函数都可以表示为该次数B样条的线性组合。

对于给定的轨迹，*样条节点*将轨迹的分段多项式部分分隔开。如果节点是等距的，则该样条称为*基数B样条*，此时B样条的定义变得非常简单：对于次数为$p$（$p \in \mathbb{N}_0$）的B样条，卷积算子$*$，以及半开单位区间$[0, 1)$的指示函数$\mathbf{b}^0 = \mathbf{I}_{[0,1)}$，相应的基数B样条由下式给出

$$\mathbf{b}^P := \underbrace{\mathbf{I}_{[0,1)} * \cdots * \mathbf{I}_{[0,1)}}_{p+1-\text{times}}$$

请注意，B样条具有所谓的*最小支撑*：线性B样条仅在两个相邻节点上有效，二次B样条在三个节点上有效，依此类推（图5.22）。

```
python
"""Simple generation of B-splines"""

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt

dt = 0.01    # step interval for plotting
t = np.arange(0,1,dt)

# Generate the B-splines, through convolution
ones = np.ones(len(t))
Bsplines = [ones]
for ii in range(3):
    Bsplines.append(np.convolve(Bsplines[-1], ones))
    # Normalize the integral to "1"
    Bsplines[-1] /= np.sum(Bsplines[-1])*dt

# Plot the Bsplines
for spline in Bsplines:
    plt.plot(np.arange(len(spline))*dt, spline)

# Put on labels
plt.text(0.5, 1, '$b^0$', color='C0')
for ii in range(1,4):
    spline = Bsplines[ii]
    loc_max = np.argmax(spline)*dt
    val_max = np.max(spline)
    txt = '$b^' + str(ii) + '$'    # e.g. '$b^1$'
    color = 'C' + str(ii)          # e.g. 'C1'
    plt.text(loc_max, val_max, txt, color=color)

# Format the plot
plt.xlim(0, 4)
plt.xticks(np.arange(5))
plt.ylim(0, 1.1)

# Save and show the image
out_file = 'Bsplines.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

![](img/64690bba7f59195a9557466a1731119a_105_0.png)

图5.22：前四个B样条（来自清单5.5）。

一个次数为$p$、具有节点向量$\tau$和控制点$P_i$（$i = 0, \dots, n - p - 2$）（也称为De-Boor点）的B样条曲线$C(u)$，$u \in [\tau_p, \tau_{n-p-1}[$由下式给出

$$C(u) = \sum_{i=0}^{n-p-2} P_i B_{i,p}(u) \qquad (5.30)$$

其中$B_{i,p}$是图5.22中的$b^p$，平移到点$i$。在一维情况下，通过三个控制点构造线性样条可以很容易地可视化（图5.23）：

![](img/64690bba7f59195a9557466a1731119a_106_0.png)

图5.23：B样条曲线的解释。此示例显示了三个控制点和三个相应的线性B样条。将每个点与相应的（虚线）B样条相乘，并将结果求和，得到实线。请注意，每个点仅对整个曲线的有限区间有贡献。

DeBoor给出了一个不同的公式，该公式也适用于*非*等距节点。该公式涉及递归方程，并在`scipy.interpolate.Bspline`中实现。根据惯例，第一个样条，即图5.22中的$b^0$，被称为“1阶B样条”，因此“n阶B样条”包含次数为$n - 1$的多项式。

#### 5.5.3 核密度估计

在许多应用中，给出的是离散数据样本，但需要数据的平滑“密度分布”。例如，对于一维数据，事件的*频率*通常用直方图表示，对于二维数据则用散点图表示。为了从这些数据获得平滑的概率密度函数，可以使用*核密度估计（KDE）*技术。

图5.25给出了一个一维数据集的示例。对于一维数据的KDE，每个样本乘以高斯函数

$$g(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}. \tag{5.31}$$

然后将得到的曲线求和。`seaborn`包中的`distplot`函数提供了直方图、原始数据和相应KDE的组合。*Seaborn*提供了众多用于显示统计数据的工具和函数，包括一维和二维KDE。

## 5.5. 不规则采样数据的平滑

![](img/64690bba7f59195a9557466a1731119a_107_0.png)

图5.24：控制点和具有不同次数多项式的相应B样条（来自CQ bspline_demo.py，附录A）。

![](img/64690bba7f59195a9557466a1731119a_107_1.png)

图5.25：**左：** 直方图。**右：** 相应的*核密度估计（KDE）*。x轴上的刻度表示单个事件，细虚线表示相应的高斯函数。粗实线是细虚线的总和，并为事件率提供了连续的“密度估计”。

### 5.6 图像滤波（二维滤波器）

滤波同样适用于超过两个维度的情况。本节将描述二维图像的格式及其滤波方法。

#### 5.6.1 灰度图像的表示

最简单的图像类型是灰度图像：其中每个像素都被赋予一个与其亮度相对应的灰度值（图 5.26）
$$0 < gray\_level < g_{max}$$

![](img/64690bba7f59195a9557466a1731119a_108_0.png)

对于许多图像，8位灰度分辨率已经足够，提供 $2^8 = 256$ 个灰度级。请注意，只有当所使用的传感设备能够测量到更精细的差异时，更高的图像位深才有意义！同时请记住，Python 的 `float` 类型通常使用 64 位。由于这比无符号 8 位数据多占用 8 倍的内存，因此只应在确实需要时才将数据转换为 `float` 类型。

#### 5.6.2 彩色图像

彩色图像不过是三幅灰度图像的堆叠：一幅代表“红色”通道，一幅代表“绿色”通道，一幅代表“蓝色”通道。如果这三种颜色按此顺序堆叠，则该图像被称为 *RGB 图像*。例如，取自 scikit-image 的宇航员图像（图 5.27）：

```
import skimage as ski
img = ski.data.astronaut()
img.shape
>> (512, 512, 3)
```

该图像水平方向有 512 个像素，垂直方向有 512 个像素，并且有 3 个颜色层。

#### 5.6.3 图像透明度

有时彩色图像包含一个额外的第四层，称为“alpha 层”：该层指定图像的透明度。这种技术称为“alpha 混合”或“alpha 合成”。图 5.28 给出了一个示例。

![](img/64690bba7f59195a9557466a1731119a_109_0.png)

#### 5.6.4 二维滤波

类似于一维 FIR 的滤波也可以应用于二维信号，例如图像。我们现在拥有一个二维输入和一个权重 *矩阵*（图 5.29），而不是一维输入和权重 *向量*。影响滤波器输出的像素周围区域有时被称为“结构元素”（SE）（图 5.29）。它不一定是方形的，也可以是矩形、圆形或椭圆形。输出仍然是通过对加权输入求和得到的：

$$y(n, m) = \sum_{i=-k}^{k} \sum_{j=-l}^{l} w_{ij} * x(n+i, m+j)$$ (5.32)

移动窗口的解释仍然成立，只是现在
- 窗口和数据在两个维度上延伸，并且
- 核索引的顺序没有反转。因此，这更接近于二维互相关而不是二维卷积，将滤波核应用于图像的最简单方法是使用命令 `scipy.ndimage.correlate`。（另见第 6.2.6 节。）

例如，为了模糊图像、增强水平线或增强垂直线，可以使用以下代码行（图 5.30）：

```
Listing 5.6: filter_images.py
""" Demonstration on how to filter images """

# author: Thomas Haslwanter
# date:   Oct-2019

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt
import os

# For the image filtering
from scipy import ndimage
```

![](img/64690bba7f59195a9557466a1731119a_110_0.png)

图 5.28：图像被添加了一个透明层，使其从右上角向左下角逐渐淡出（来自 CQ fading_astronout.py，附录 A）。

```
# Import formatting commands
from utilities.my_style import set_fonts, show_data

# Get the data
import skimage as ski
img = ski.data.camera()
img_f = np.array(img, dtype=float)   # for the filtering, the data must not be uint

# Make the filters: one for averaging, and two for edge detection
Filters = []
Filters.append(np.ones((11,11))/121)
Filters.append(np.array([np.ones(11),np.zeros(11),-1*np.ones(11)]))
Filters.append(Filters[-1].T)

# Filter the images
filtered = []
for filt in Filters:
    filtered.append( ndimage.correlate(img_f, filt) )

# Make the plots
fig, axs = plt.subplots(3,2, figsize=(6,8))
plt.gray()

axs[0,0].imshow(img)
axs[0,1].imshow(filtered[0])
axs[1,0].imshow(filtered[1])
axs[1,1].imshow(filtered[2])
axs[2,0].imshow(filtered[1]>125)
axs[2,1].imshow(filtered[2]>125)

# Remove the ticks and labels
for axis in axs.ravel():
    axis.axes.get_xaxis().set_visible(False)
    axis.axes.get_yaxis().set_visible(False)

# Reduce the space between the plots
plt.tight_layout()

# Save and show the figure
out_file = 'filter_demo.jpg'
show_data(out_file)
```

![](img/64690bba7f59195a9557466a1731119a_111_0.png)

图 5.29：**左图：** $X_{ij}$ 表示第 $i$ 行第 $j$ 列像素处的灰度值。具有权重矩阵 $\mathbf{W}$ 的二维滤波器由权重值 $W_{kl}$ 表示。**右图：** *结构元素* 由权重矩阵的形状定义。请注意，结构元素不一定是方形的；它也可以是圆形、矩形等。像素 $M$ 处的输出值是通过将权重值与底层图像值相乘并求和得到的。

![](img/64690bba7f59195a9557466a1731119a_111_1.png)

图 5.30：**顶行：** 原始图像（左）和模糊版本（右）。**中行：** 增强的水平边缘（左）和垂直边缘（右）。**底行：** 与中行相同的数据，但转换为黑白图像，阈值为 125（来自清单 5.6）。

#### 5.6.5 二维数据的形态学滤波

##### 图像的腐蚀与膨胀

线性滤波器，如上文描述的一维和二维滤波器，是可交换的。换句话说，应用这些滤波器的顺序无关紧要。例如，如果数据先用平均滤波器平滑，然后用 Savitzky-Golay 滤波器计算一阶导数，那么颠倒两个滤波器的顺序结果是一样的。

相比之下，数据上的 *形态学* 操作（见第 5.2.4 节）是非线性操作，最终结果取决于操作顺序。以黑白图像为例，其像素值要么是 0 要么是 1（见图 5.31）：

$$x_{ij} = 0 \text{ or } 1, \forall i, j$$

为了定义形态学操作，我们必须设置一个 *结构元素* $SE$，它是点 $M$ 周围具有明确定义形状的区域。在图 5.31 中，我们使用一个 $3 \times 3$ 的方形矩阵作为 SE。

*腐蚀* $E$ 的操作定义为：

$$E(M) = \begin{cases} 0, & \text{if } \sum_{i=0}^{n} \sum_{j=0}^{m} se_{ij} < 9, \text{ with } se_{ij} \in SE(M) \\ 1, & \text{else} \end{cases}$$

其中 $n$ 和 $m$ 分别是结构元素的高度和宽度。

换句话说，如果结构元素 M 中的任何像素值为 0，则腐蚀操作将 M（SE 中的一个特定像素）的值设置为 0。否则 $E(M) = 1$。

对于 *膨胀* D，如果 SE 中的任何值为 1，则 M 的膨胀 $D(M)$ 被设置为 1。

$$D(M) = \begin{cases} 1, & \text{if } \sum_{i=0}^{n} \sum_{j=0}^{m} se_{ij} \geq 1, \text{ with } se_{ij} \in SE(M) \\ 0, & \text{else} \end{cases}$$

##### 图像的开运算与闭运算

根据操作顺序，膨胀和腐蚀可以组合成 *开运算* 或 *闭运算*。它们定义为：

$$\begin{aligned} opening &= dilation \circ erosion \\ closing &= erosion \circ dilation \end{aligned}$$

其中 $\circ$ 表示“之后”（即与矩阵乘法规则相同）。

![](img/64690bba7f59195a9557466a1731119a_113_0.png)

![](img/64690bba7f59195a9557466a1731119a_113_1.png)

![](img/64690bba7f59195a9557466a1731119a_113_2.png)

![](img/64690bba7f59195a9557466a1731119a_113_3.png)

![](img/64690bba7f59195a9557466a1731119a_113_4.png)

图 5.31：膨胀和腐蚀的组合：图像的开运算和闭运算。对图像进行“开运算”可以去除深色背景上的小白点（左下），而对图像进行“闭运算”可以去除白色背景上的黑点（右下）（来自 CQ morphology.py，附录 A）。

##### 实际示例

为了举例说明仅用几行图像处理代码能实现多少功能，下面的清单展示了如何从眼睛图像中提取瞳孔边缘（图 5.32）。

```
Listing 5.7: find_pupil.py
""" Find the pupil-edge in an image of the eye, using sckit-image """

# Import standard modules
import os
import numpy as np
import matplotlib.pyplot as plt
```

### 5.7 练习

1.  **与IIR滤波器的集成**
    -   展示如何将函数 `cumsum` 实现为IIR滤波器。
    -   展示如何将函数 `cumtrapz` 实现为IIR滤波器。
    -   将积分函数应用于
        (a) 向量 `1:5`，以及
        (b) 一个周期的正弦波。

2.  **噪声数据的平滑与微分**
    -   创建两个周期的噪声正弦波，振幅为1，频率为0.3 Hz，采样率为100 Hz，并添加标准差为0.5的高斯随机噪声。
    -   使用Savitzky-Golay滤波器平滑噪声数据，并将平滑后的数据叠加在原始数据上。
    -   使用Savitzky-Golay滤波器，使用2阶多项式计算一阶导数。尝试不同的窗口大小，并将结果与理想正弦波（即无噪声的正弦波）叠加在图中绘制。确保图的坐标轴标签正确。

3.  **分析EMG数据**

    肌电图（EMG）数据是运动分析中最常见的信号之一。但有时数据分析并非那么简单。例如，数据可能叠加了虚假的漂移。而EMG活动的短暂下降可能会掩盖长时间的肌肉收缩。
    `Shimmer3_EMG_Calibrated.csv` 中的数据取自 https://www.shimmersensing.com/support/sample-data/，其中详细介绍了实验范式和数据描述。
    编写一个函数，完成以下任务：
    -   从数据文件 `Shimmer3_EMG_Calibrated.csv` 导入EMG数据
    -   移除EMG记录的偏移和漂移
    -   对数据进行整流和平滑，以产生表示肌肉激活的信号粗略包络
    -   找到肌肉活动的起始点和结束点
    -   消除伪影
    -   显示滤波后的数据，以及检测到的肌肉收缩起始和结束时间
    -   计算并显示平均收缩时间。

4.  **带通滤波器**

    生成一个虚拟数据集，由三个正弦波的和组成，频率分别为 $[2, 30, 400]$ Hz，振幅分别为 $[0.5, 1, 0.1]$。信号的采样率应为 $5$ kHz，持续时间为 $2$ s。现在生成一个3阶 *巴特沃斯带通滤波器*，用于 $10$ 到 $100$ Hz 之间的频带。将该滤波器应用于你的数据：你应该得到一个纯 $30$ Hz 的正弦波。

5.  **指数平均滤波器**

    将 *指数平均滤波器* 应用于阶跃输入。绘制不同 $\alpha$ 值下的响应，以说明为什么该滤波器在某些研究领域被称为“泄漏积分器”。

## 参考文献

Haslwanter, T. (2018). *3D kinematics*. Berlin: Springer.

Lanczos, C. (1961). *Applied analysis*. Englewood Cliff, N.J.: Prentice Hall.

Madden, H. H. (1978). Comments on Savitzky-Golay convolution method for least-squares fit smoothing and differentiation of digital data. *Analytical Chemistry*, *50*, 1383–1386.

Parks, T. W., & McClellan, J. H. (1972). Chebyshev approximation for nonrecursive digital filters with linear phase. *IEEE Transactions on Circuit Theory*, *CT-19*(2), 189–194.

Press, W., Teukolsky, S., Vetterling, W., & Flannery, S. (2007). *Numerical recipes in C* (3rd ed.). Cambridge: Cambridge University Press.

Savitzky, A., & Golay, M. J. (1964). Smoothing and differentiation of data by simplified least squares procedures. *Analytical Chemistry*, *36*, 1627–1639.

Smith, III, J. O. (2007). *Introduction to digital filters: With audio applications*. Stanford: W3K Publishing.

Wiener, N. (1942). *The interpolation, extrapolation and smoothing of stationary time series*. NDRC report. New York, Cambridge: Wiley.

# 第6章

## 事件与特征查找

通常需要在数据流中找到特定位置。例如，可能想知道信号何时超过给定阈值（图6.1）。或者在分析运动信号时，可能想找出运动开始和结束的点。如果数据是时间序列，这些位置通常被称为 *事件*。

![](img/64690bba7f59195a9557466a1731119a_117_0.png)

图6.1：*事件* 可以是信号超过给定 *阈值* 的时刻。

### 6.1 查找简单特征

在Python中有两种方法可以访问单个事件：
-   逻辑索引
-   函数 `np.where` 和 `np.nonzero`

我们将用一个例子来说明这些方法。让我们取以下值

```python
time = np.arange(3, 9)
signal = time/10  # just to have some values
```

要检查 `time` 是否大于5，可以使用逻辑比较：

```python
is_late = time > 5
```

比较的结果现在存储在变量 `is_late` 中，是一个布尔向量

```
>> array([False, False, False, True, True, True])
```

布尔数组可以用 `~` 运算符取反：

```python
is_early = ~is_late
>> array([True, True, True, False, False, False])
```

要在 `signal` 中找到对应的“较晚”数据，最简单（通常也是最有效）的方法是

```python
signal[is_late]
```

或等效地

```python
signal[time>5]
```

这种从数组中选择元素的方法称为“逻辑索引”，因为使用一个与被索引数组大小相同的布尔数组来寻址True元素。
如果需要True事件的显式索引，则可以使用函数 `np.where`¹：

```python
late_indices = np.where(is_late)[0]
```

或等效地

```python
late_indices = np.where(time > 5)[0]
```

需要 `[0]` 是因为 `np.where` 返回的是列表。

#### 6.1.1 示例1：在一维数据中查找大信号值

```python
# 清单 6.1: events.py
""" 展示逻辑索引 """

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt

# 创建一个正弦波
dt = 0.1
duration = 20
time = np.arange(0,duration,dt)
data = np.sin(time)

# 设置阈值
threshold = 0.7

# 找到所有超过该阈值的数据的（二进制）索引
is_large = data > threshold

# 为了绘制“大”数据，将所有“非大”数据设置为“np.nan”
# 注意我显式复制了数据！
large_data = data.copy()
large_data[~is_large] = np.nan

# 绘制数据
fig, axs = plt.subplots(3,1)

axs[0].plot(time, data)
axs[0].plot(time, large_data, lw=3)
axs[1].plot(time[is_large], data[is_large], '*-')
axs[2].plot(data[is_large])

# 格式化图表
axs[0].set_ylabel('所有数据')
axs[0].axhline(threshold, ls='dotted')
axs[0].margins(x=0)
axs[0].set_xticklabels([])

axs[1].set_ylabel('大值数据')
axs[1].set_xlabel('时间 [s]')
axs[1].margins(x=0)
axs[1].set_xlim(0, duration)
axs[1].set_ylim(-1.05, 1.05)

axs[2].set_ylabel('仅大值数据')
axs[2].set_xlabel('仅数据点')

# 将顶部两个坐标轴分组，因为它们具有相同的x比例
axs[0].set_position([0.125, 0.75, 0.775, 0.227])
axs[1].set_position([0.125, 0.50, 0.775, 0.227])
axs[2].set_position([0.125, 0.09, 0.775, 0.227])

# 保存并显示图形
out_file = 'FindingEvents.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'图像已保存至 {out_file}')

plt.show()
```

此代码生成图6.2。此代码的某些部分值得注意：
-   **第21/22行和第28行：** 为了只绘制“大”数据，所有“非大”数据都被设置为 `np.nan`。这只能用于 `float` 数组，因为 `np.nan` 的大小是 `float`。此外，由于Python是按引用复制，而不是按值复制，因此在第21行显式复制数组非常重要！否则可能会发生以下情况：

    ```python
    x = [1, 2]
    y = x
    y[1] = 10
    print(x)
    >> [1, 10]
    ```

    这在 https://realpython.com/copying-python-objects/ 中有更详细的描述。（*Real Python* 通常是一个包含大量Python编程有价值信息的网站。）由于其他编程语言如Matlab是按值复制的，因此理解Python的这种行为对于避免难以发现的错误非常重要。

-   **第29行：** 为了在正确的位置绘制“大”数据，在此绘图命令中使用了相应的时间值 `time[is_large]`。注意，用实线连接这些点

¹这里更简单的函数 `np.nonzero` 也是等效的；但就个人而言，我更喜欢 `np.where` 的“发音”。

#### 6.1.2 示例 2：查找运动的起始与结束

实际测量数据总会包含噪声（通常比你期望的要多得多）。为了从分析中消除噪声的影响，将连续数据转换为二值的真/假表示通常很有帮助。

例如，要查找位置记录（如图 6.3 所示）中的运动时段，可以通过以下分析步骤实现：

1.  确定一个阈值（即信号值必须达到该值才能被视为“运动”数据集的一部分）。
2.  对于每个数据点，计算信号是否高于阈值（真/假）。至此，我们已将一个带噪声的实值信号转换为一个离散的二值信号。（提示：在大多数情况下，最好手动设置阈值，因为噪声水平可能因记录而异。）
3.  现在可以轻松找到我们特征的起始点：即 `np.diff(binary_signal*1)` 等于 1 的点。（将 `binary_signal` 乘以 1 是为了将二值的真/假信号转换为数值的 1/0 信号。）类似地，可以通过检查 `np.diff(binary_signal*1)` 等于 -1 的位置来找到特征的结束点。

事件查找的精髓在此示例（图 6.3）中得到了优雅的体现，该示例使用了真实的眼动位置记录。

```
代码清单 6.2：event_detection.py
""" 展示如何使用二值索引优雅地检测事件 """

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
import matplotlib as mpl
import os
from scipy import signal, io
from pprint import pprint

# 获取以 100 Hz 采样的眼动位置数据
data_dir = r'..\..\data'
file_name = 'HorPos.mat'
in_file = os.path.join(data_dir, file_name)

rate = 100
data = io.loadmat(in_file)
hor_pos = data['HorPos'][:,0]

# 绘图的总体布局
fig, axs = plt.subplots(3,2)
mpl.rc('lines', lw=0.8)

# 选择一个有趣的区间
my_domain = range(9000, 13500, 1)
axs[0,0].plot(hor_pos[my_domain])
axs[0,0].set_ylabel('位置')
axs[0,0].tick_params(labelbottom=False)
axs[0,0].margins(x=0)

# 绘制绝对眼动速度
eye_vel = signal.savgol_filter(hor_pos, window_length=71, polyorder=3,
                             deriv=1, delta=1/rate)
eye_vel_abs = np.abs(eye_vel)
axs[1,0].plot(eye_vel_abs[my_domain])

# 设置默认阈值，以防未交互式确定阈值
threshold = 6.3
axs[1,0].axhline(threshold, color='C1')
axs[1,0].tick_params(labelbottom=False)
axs[1,0].margins(x=0)
axs[1,0].set_ylabel('速度')

# 若要交互式确定阈值，请使用以下代码
# set(gcf, 'Name', 'Select the threshold:')
# selectedPoint = ginput(1);
# threshold = selectedPoint(2); % 我只想要 y 值
# set(gcf, 'Name', '');

# 图 3：显示绝对速度超过阈值的位置
is_fast = eye_vel_abs > threshold
axs[2,0].plot(is_fast[my_domain], 'o-', ms=2)
axs[2,0].set_ylabel('高于阈值')
axs[2,0].margins(x=0)

# 图 4：同图 3，但放大显示
close_domain = range(9900, 10600, 1)
axs[0,1].plot(is_fast[close_domain], 'o-', ms=2)
axs[0,1].set_ylabel('高于阈值')
axs[0,1].tick_params(labelbottom=False)
axs[0,1].margins(x=0)

# 图 5：查找每次运动的起始和结束
start_stop = np.diff(is_fast*1)     # "*1"：将布尔信号转换为数值信号
axs[1,1].plot(start_stop[close_domain])
axs[1,1].set_ylabel('开始 / 停止')
axs[1,1].margins(x=0)

axs[2,1].axis('off')
plt.tight_layout()

# 保存并显示图形
out_file = 'event_detection.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'图像已保存至 {out_file}')

plt.show()

# 查找所有运动的起始和结束时间（单位：秒）
movement = {}
movement['StartTimes'] = np.where(start_stop ==  1)[0]/rate
movement['EndTimes']   = np.where(start_stop == -1)[0]/rate
pprint(movement)
```

#### 6.1.3 示例 3：在灰度图像中查找亮像素

许多在一维信号中查找特征的方法也可以应用于二维信号，例如在图像处理领域。例如，要查找灰度图像中的亮像素，我们只需应用一个阈值即可（图 6.4）：

![](img/64690bba7f59195a9557466a1731119a_123_0.png)

图 6.3：运动起始与结束的检测（来自代码清单 6.2）。

```
import skimage as ski
img = ski.data.camera()

bright_threshold = 120
is_bright = img > bright_threshold

plt.imshow(is_bright)
```

![](img/64690bba7f59195a9557466a1731119a_123_1.png)

图 6.4：左：灰度图像，每个像素由一个 uint8 值表示。右：对应的二值图像，显示高于阈值的区域为白色，其余为黑色。

要获取亮像素的索引，我们可以再次使用 `np.where`，但这次需要两个输出变量：

```
rows, cols = np.where(is_bright)
```

对于更高级的图像处理，*scikit-image* 包提供了一套强大的图像处理工具集合（[https://scikit-image.org/](https://scikit-image.org/)）。*scikit-image* 基于 *scipy.ndimage* 构建，提供了 Python 中一套多功能的图像处理例程。如果速度很重要（例如用于视频信号的实时处理），*openCV* 是首选工具（[https://opencv.org/](https://opencv.org/)，另见代码清单 3.2 中的示例）。然而，*openCV* 的语法和约定可能与常见的 Python 风格不同。

### 6.2 互相关

在信号处理中，*互相关*是衡量两个序列相似性的一个度量，表示为一个序列相对于另一个序列的位移的函数。² 这也被称为*滑动点积*或*滑动内积*。它通常用于在长信号中搜索一个较短的、已知的特征。它在模式识别、单粒子分析、电子断层扫描、平均、密码分析和神经生理学中都有应用。

互相关的性质与两个函数的卷积相似。

#### 6.2.1 比较信号

让我们思考如何评估两个信号的相似性，这里我们称之为*信号*和*特征*（见图 6.5）。为了找到相似性，我们需要某种“相似性函数”，使得当特征与信号匹配时该函数取得最大值，并且随着*信号*和*特征*之间差异的增大而减小。

![](img/64690bba7f59195a9557466a1731119a_124_0.png)

> ²令人困惑的是，在时间序列分析和统计学中，“互相关”使用了一个略有不同的定义。在那里，每个信号的均值会被减去，并且信号会通过除以其标准差进行归一化（参见 C. Chatfield 和 H. Xing 所著的《时间序列分析》，CRC Press 2019）。

如果中间点*未*设置为 `np.nan`，则连线会导致图 6.2 中间坐标轴出现伪影。（正确的做法如第 21/22 行和第 28 行所示。）

- 如果只选择“大”值进行绘图，则所有其他值都会被丢弃（图 6.2 中的底部坐标轴）。
- **34：** 坐标轴方法 `axhline` / `axvline` 对于绘制坐标轴或延伸至整个坐标轴的类似线条非常方便。这些命令也可以从 `matplotlib.pyplot` (`plt`) 访问。
- **35：** 坐标轴方法 `margins(x=..., y=...)` 对于消除 *matplotlib* 图形中的默认绘图边距很有用。（使用此命令，顶部坐标轴中的 `xlim` 由 x 值的范围精确确定；相比之下，底部坐标轴使用了一个小的 x 边距。）
- **36：** 展示了如何消除刻度标签。
- **48–50：** 为了表明顶部两个坐标轴共享相同的 x 值，它们被手动紧密地放置在一起。底部坐标轴向下移动了一点。

![](img/64690bba7f59195a9557466a1731119a_120_0.png)

图 6.2：选择大的信号值（来自代码清单 6.1）。

## 组合两个逻辑条件

如果我们想消除前 10 秒内发生的所有大信号，可以添加以下代码：

```
#首先找到后段 ...
    time_threshold = 10
    is_late = time > time_threshold

# ... 并使用按位与运算符 '&' 将其与其他条件组合
is_late_and_large = is_late & is_large
signal_trimmed = np.delete(signal, np.where(is_late_and_large)[0])
```

## 6.2. 互相关

可以证明，点积满足这两个性质。因此，要将*信号*的一部分与*特征*进行比较，我们只需将*信号*的那部分与*特征*相乘即可！如果我们想找出*特征*需要移动多少才能与*信号*匹配，我们可以计算不同相对位移下的相似度，并选择相似度最大的位移。

接下来，我们将基于图6.5所示的*信号*和*特征*来演示互相关的原理。可以很容易地看出以下特点：

- 在图6.5所示的起始位置，*信号*和*特征*之间的点积为零。
- 将*特征*移动5步或12步会产生最大重叠。
- 在最大重叠时，*信号*和*特征*之间的点积为3。
- *特征*可以向左移动六个点，然后才会“超出范围”。

对于超出给定信号/特征范围的元素进行乘法运算（例如图6.6中的点20），通常用零来替代相应的缺失数据。

附带的程序`corr_vis.py`（见下方链接）允许交互式地探索滑动点积，以生成*信号*和*特征*的互相关。结果如图6.6所示。

为了演示互相关的原理，表6.1详细计算了信号`sig_1 = [2, 1, 4, 3]`和`sig_2 = [1, 3, 2]`的互相关：

使用`numpy`命令`np.correlate(sig_1, sig_2, mode='full')`可以得到相同的结果。（最后一个选项指定了如何处理开头和结尾的缺失值；在表6.1中，它们被设置为0。）

总而言之，互相关提供了两条信息：

- *信号*和*特征*有多*相似*（通过互相关的最大值）。
- 相似性*出现在哪里*（通过最大值的位置）。

表6.1：互相关的示例计算。*sig_1*开头和结尾的缺失元素在此处设为0

| 0 | 0 | **2** | **1** | **4** | **3** | 0 | 0 | |
|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 2 | | | | | | → 2*2 = 4 |
| | 1 | 3 | 2 | | | | | → 2*3 + 1*2 = 8 |
| | | 1 | 3 | 2 | | | | → 2*1 + 1*3 + 4*2 = 13 |
| | | | 1 | 3 | 2 | | | → 1*1 + 4*3 + 3*2 = 19 |
| | | | | 1 | 3 | 2 | | → 4*1 + 3*3 = 13 |
| | | | | | 1 | 3 | 2 | → 3*1 = 3 |

#### 6.2.2 自相关

如果被比较的两个信号是相同的，结果称为*自相关函数*。自然，自相关函数不用于寻找事件。相反，它可以用来检测信号中可能无法直接观察到的周期性。在考虑了平均偏移后，自相关也用于检测信号中的能量，因为谐波信号中的能量与振幅的平方成正比。

例如，命令

```
auto_corr = np.correlate(signal, signal, 'full')
plt.plot(auto_corr)
```

生成图6.5中信号的自相关函数。结果如图6.7所示。函数`np.correlate`的选项`full`返回每个重叠点的互相关，输出形状为$(n + m - 1,)$，其中$n$是第一个向量的长度，$m$是第二个向量的长度。注意，根据定义，自相关总是对称的，并且在零位移处具有最大值。

在自相关（即信号与其自身的互相关）中，在零滞后处总会有一个峰值，其大小就是信号的能量。³

图6.7：图6.5中*信号*的自相关（上图）。结果表明该信号具有七个点位移的周期性。

图6.8：一些简单函数的自相关函数示例。注意，恒定偏移会导致自相关中出现三角形（第一行）。

##### 简单信号的自相关函数

#### 6.2.3 归一化

有时，我们希望比较信号的形状，而不考虑其振幅。例如，肌电假肢使用肌电信号进行控制；在该应用中，我们希望假肢的行为是可重复的，与当前电极接触的质量无关。

为了评估信号的形状，而不考虑其总持续时间、振幅或偏移，我们必须对信号进行*归一化*。因此，归一化必须考虑信号的三个方面：

**偏移** 为了消除恒定偏移的影响，我们可以减去信号的平均值。这避免了由恒定偏移引起的三角形伪影（图6.8，第一行）。或者，我们可以减去信号的最小值，从而确保互相关的输出始终为正。

**持续时间** 为了确保两个信号具有相同的长度，我们可以将它们插值到固定数量的数据点（参见第6.4节）。

**振幅** 对信号振幅进行归一化以进行互相关的最常见方式是使*自相关函数的最大值* = 1。这可以通过以下公式实现：

$$sig_{normalized} = \frac{sig_{raw}}{\sqrt{\max(autocorr(sig_{raw}))}}$$ (6.1)

#### 6.2.4 数学实现

为了计算互相关，通常将较短的特征补零以获得与较长信号相同的长度$n$。按照这种约定，$x$和$y$的互相关函数可以通过以下公式获得：

$$R_{xy}(m) = \begin{cases} \sum_{i=0}^{n-m-1} x_{m+i}y_i^*, & 0 \le m < n-1 \\ R_{yx}^*(-m), & 1-n < m < 0 \end{cases}$$

其中$x$和$y$是长度为$n$（$n > 1$）的复向量，$y^*$是$y$的复共轭（参见公式(1.4)）。

互相关的概念可以推广到更高维度，例如二维，以在图像中查找已知对象。

注：

- 公式(6.2)中互相关$R_{xy}$的定义不是固定的，它可能因$x$和$y$的顺序以及输入值为复数时共轭元素的不同而有所变化。
- 为了优化速度，互相关通常不是直接使用公式(6.2)实现，而是通过快速傅里叶变换（FFT）实现。（参见第9.4节。）

#### 6.2.5 互相关函数的特性

##### 互相关函数的长度

如果信号的长度为$n$个点，模式的长度为$m$个点，那么互相关的长度为$n + m - 1$个点。例如，一个具有10个点的信号的自相关函数长度为19个点。注意，有时较短的向量会被补零到较长向量的长度，导致输出长度为$2 * n - 1$。

##### 互相关函数的最大值

如果信号乘以因子$a$，特征乘以因子$b$，那么互相关函数的最大值将增加$a * b$倍。因此，如果信号增加$a$倍，自相关函数的最大值将增加$a^2$倍。

#### 6.2.6 互相关与卷积

互相关、卷积和FIR滤波器之间存在密切关系。

- 正如第5.2.2节已经讨论的，信号$\mathbf{x}$与核$\mathbf{w}$的卷积等价于将权重为$\mathbf{w}$的FIR滤波器应用于信号$\mathbf{x}$。
- 除了索引上的一个简单移位外，命令`np.correlate(x,y,'full')`和`np.convolve(x, y[::-1])`产生相同的输出（参见图6.9）。

## 6.2. 互相关

117

图6.9：卷积、互相关和自相关的可视化比较。对于涉及函数f的操作，并假设f的高度为1.0，结果在5个不同点的值由每个点下方的阴影区域表示。此外，f的垂直对称性是本例中$f \star g$和$f \star g$相同的原因（来自维基百科；作者：Cmglee.）。

#### 6.2.7 示例

##### 眼动记录的视频分析

人眼不仅可以左右、上下转动，还可以绕视线旋转（图6.10左图中的虚线箭头）。虽然水平/垂直眼动可以很容易地从瞳孔位置确定，但这种“眼扭转”的测量则更为困难。一种确定方法是测量围绕瞳孔中心的圆弧上的虹膜图案（图6.10左图中的实心灰线）（Haslwanter and Moore 1995）。图6.10显示了直视前方和处于偏心眼位时的虹膜强度，此时采样位置未针对眼睛的三维几何形状进行调整。互相关可用于确定整个图案的确切位移量（根据最大值的位置），以及关于两个图案匹配程度的信息（根据最大值的大小）。

图6.10：模拟的虹膜图案，直视前方和处于偏心眼位时。图案相似，但位移了大约3.5°。

### 6.3 插值

在寻找曲线穿过给定阈值的点时，我们可能需要比数据本身更高的精度。为此，我们可以通过*插值*在已记录的采样点之间找到数据点。

我们在此讨论的是一种简单方法，即在固定数据点之间进行插值。在数字信号处理中，插值通常被视为低通滤波与*抽取*的组合。（以因子*n*进行抽取是指从信号中每隔*n*个取一个数据点。）这种方法允许指定精确的频率响应。例如，如果你要将CD音频信号降采样，并且希望精确控制数据处理方式对原始信号频率内容的影响，你应该查阅这些主题（例如 Smith 2010）。

插值的一个典型应用是对以不同采样率获取的两个信号进行联合分析。为了将两个数据集统一到相同的时间基准上，可以对两者以相同的频率进行插值。这也允许合并以不规则间隔采样的信号，例如当数据点因无线连接不良而丢失时。

#### 6.3.1 线性插值

最简单的插值形式是*线性插值*，其中采样点之间的点是通过相邻采样点之间的线性连接获得的（图6.11，蓝色虚线）。虽然这是一种计算快速的方法，但它有两个缺点：

- 它不够精确。
- 所得曲线的一阶导数在采样点位置不连续。

```python
# Listing 6.3: interpolation.py
""" Linear and Cubic interpolations """

# Import the standard packages
import numpy as np
from scipy.interpolate import CubicSpline
import matplotlib.pyplot as plt
from scipy import signal

# Generate the data
x = np.arange(7)
y = np.sin(x)

# Linear interpolation
xi = np.arange(0, 6, 0.01)
yi = np.interp(xi, x, y)

# Cubic interpolation
cs = CubicSpline(x, y)
yic = cs(xi)

# Plot polynomial interpolations
plt.plot(x, y, 'ro', label = 'original data')
plt.plot(xi, yi, ls='dashed', label='linear interpolation')
plt.plot(xi, yic, label='cubic spline')

# Format the plot
ax = plt.gca()
ax.set_yticks(np.linspace(-1, 1, 5))
ax.axhline(0, LineStyle='dotted')
```

![](img/64690bba7f59195a9557466a1731119a_131_0.png)

图6.11：三次样条插值（来自代码清单6.3）。

```python
plt.legend()

# Save and show the figure
out_file = 'interpolations.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

#### 6.3.2 三次样条插值

线性插值的缺点可以通过*三次样条插值*来克服（图6.11，橙色实线）。由此，采样点之间的数据点由三次多项式推导而来。术语*样条*表示多项式系数满足两个条件：

- 它们在采样点位置是连续的。
- 每个多项式末端的导数在一定阶数内是连续的。

使用`sp.interpolate.CubicSpline`时，选择的多项式使得一阶和二阶导数都是连续的。

> **注意：** *插值*样条与*B样条*有显著不同：前者总是*穿过*给定的数据点，而后者则是被数据*吸引*（参见第5.5.2节）。

### 6.4 练习

1.  **事件检测** 文件`S6_1_data.npz`包含`.npz`格式的数据（参见第3.4节），可以使用`np.load`加载到工作区。这些数据包含以下键：
    - `signal`：包含信号的*numpy*向量，
    - `step`：应在信号中检测的第一个特征，以及
    - `sine`：应在信号中检测的第二个特征。

    使用互相关，以及`step`和`sine`特征，找出这些模式在`signal`中出现的位置。

2.  **同步（更高级）** 在上下一段螺旋楼梯时，我同时使用两个靠近身体的传感器记录了线性加速度：一个是我的手机（`mobile_phone.txt`），另一个是商用传感器（`ngimu.txt`）。为了同步两个传感器，我拍了一下拿着两个传感器的手。
    尝试将两个加速度测量值同步到总加速度最大的点（=拍手）。然后尝试将两个信号的加速度数据重采样到100 Hz，并保存结果。

3.  **肌电图分析**
    肌电图数据是运动分析中最常见的信号之一。但有时数据分析并不那么简单。例如，数据可能叠加了虚假的漂移。而肌电活动的短暂中断可能会掩盖长时间的肌肉收缩。
    `Shimmer3_EMG_Calibrated.csv`中的数据取自 https://www.shimmersensing.com/support/sample-data/，该网站也提供了详细的数据描述。
    编写一个函数完成以下操作：
    - 从数据文件`Shimmer3_EMG_Calibrated.csv`导入肌电图数据。
    - 去除肌电记录的偏移。
    - 对数据进行整流和平滑，以产生信号的粗略包络。
    - 找出肌肉活动的起始点和结束点。
    - 消除伪影。
    - 计算并显示平均收缩时间。

4.  **心率变异性** 心率变异性（HRV）是指心跳间隔时间变化的生理现象。它通过逐搏间隔的变化来测量。在临床环境中，它用于预测一系列病理结果。
    存储心电图（ECG）数据的标准格式之一是`hea`格式，可以使用Python包`wfdb`读取。使用此包读取`rec_1.dat`，并计算HRV，此处定义为10个RR间期时间差的标准差，其中R是对应于ECG波QRS波群峰值的点。（QRS波群是典型ECG上看到的三个图形偏转的组合。⁴）在屏幕上显示此数据集中的最小和最大HRV。

    ⁴详情请参见 https://en.wikipedia.org/wiki/Electrocardiography。

## 参考文献

Haslwanter, T., & Moore, S.T. (1995). A theoretical analysis of three-dimensional eye position measurement using polar cross-correlation. *IEEE Transactions on Biomedical Engineering*, 42(11), 1053-1061. [https://doi.org/10.1109/10.250591](https://doi.org/10.1109/10.250591).

Smith, III, J. O. (2010). *Physical audio signal processing: For virtual musical instruments and digital audio effects*. Stanford: W3K Publishing.

# 第7章

## 统计学

本章简要介绍统计数据分析的原理。参数置信区间的解释（这在第8章也很重要）通过解释“均值的标准误差”来描述。此外，介绍了对正态分布信号均值的常用检验，即所谓的“T检验”。

### 7.1 统计基础

测量信号本质上是有噪声的。因此，在处理给定数据集时，我们总是需要回答这样的问题：“基于给定的数据集，我们知道什么？我们对这些知识有多确定？”统计学为我们提供了从给定数据中提取最大信息量的工具。本章介绍统计数据分析的基本原理。

数据分析的第一步应该是对数据进行目视检查。令人惊讶的是，大约一半的人类大脑皮层专门用于分析视觉信息。因此，我们非常擅长在数据中发现模式，即使这些模式可能难以用数学证明。

对于本章的示例，我们采用来自奥地利、中国和美国的普通成年男性的模拟体重和身体质量指数（BMI）。¹ BMI是一个简单的指数，通常用于对超重和肥胖进行分类。它计算为一个人的体重（公斤）除以身高（米）的平方：例如，身高1.75米、体重70公斤的人，其$BMI = \frac{70}{1.75^2} = 22.9$。$BMI > 25$表示超重。虽然它只是衡量肥胖程度的一个粗略指标，但它为该国普通成年人提供了一个良好的参考值。

基于对某个国家50名成年男性受试者的BMI模拟测量，我们能对该国成年男性人群的体重说些什么？它与其他国家相比如何？本章将展示如何回答此类问题。

#### 7.1.1 推断统计学原理

*推断统计学*的基本思想如图7.1所示：我们想了解整个群体中某个参数的情况。例如，我们想知道奥地利普通成年男性的BMI。（感兴趣的参数，在此例中是BMI，有时被称为*统计量*。）但我们无法测量所有奥地利人。我们能做的最好的事情是测量一个有代表性的*样本*。基于样本中的值（样本均值BMI、变异性、分布等），然后我们使用*推断*来找出我们能对群体中相应的参数说些什么，以及我们对这些知识有多确定。

¹数据取自WHO 2016 https://www.who.int/data/gho/data/indicators/indicator-details/GHO/mean-bmi-(kg-m-)-(age-standardized-estimate)。

我们想要了解这些……

……但我们只有那些有限的数据

随机选择

![](img/64690bba7f59195a9557466a1731119a_135_0.png)

总体

样本

![](img/64690bba7f59195a9557466a1731119a_135_1.png)

参数 $\mu$

推断

$\bar{x}$ 统计量

（总体均值）

（样本均值）

图 7.1：通过*统计推断*，利用*样本*中的信息来估计相应*总体*的*参数*。（引自 Haslwanter (2016)，经 Springer 出版社友好许可）。

#### 7.1.2 常见的统计参数

##### 均值与范围

在科学出版物中，数据通常用其均值和标准差来描述，样本范围常放在括号内。例如，“*我们受试者的年龄为 74 ± 8 岁（范围 66–85 岁）。*”

对于对称分布，如钟形曲线，*样本均值*是我们能从数据中获得的对典型总体值的最佳估计。它通常用变量名上方的横线表示

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$$

(7.1)

*范围*是数据的上下限。除了均值和标准差，它也常在出版物中被引用，以便读者能快速获得数据值的数值概览。

##### 中位数、四分位数和百分位数

对于非对称分布，可以通过按值排序数据并将其分成四部分来获得额外信息：

**上四分位数** 大于所有数据中 75% 的最小值。

**下四分位数** 大于所有数据中 25% 的最小值。

如果有足够的数据可用，排序后的数据可以分成 100 份。这就得到了所谓的“百分位数”。例如，$5^{th}$ *百分位数*是大于所有数据中 5% 的最小值。在 Python 中，可以用以下代码找到百分位数

```python
centile = np.percentile(data, percent_value)
```

当数据分布对称时，数据的均值和中位数大致重合。但对于非对称分布，可能存在显著差异。在这种情况下，中位数更能代表典型值，因为它对个别异常值具有鲁棒性。因此，运行中位数是消除异常值影响的有效方法（见图 5.9）。为了说明均值和中位数的区别，以一个常客众多的美国酒吧访客的平均收入为例：如果比尔·盖茨碰巧走进那家酒吧，访客的平均收入将急剧上升。相比之下，中位数收入将大致保持不变。

*箱线图*使用四分位数来描述非对称样本数据或具有明显异常值的样本数据（图 7.2）：

![](img/64690bba7f59195a9557466a1731119a_136_0.png)

图 7.2：**左：** 散点图 **右：** 对应的箱线图。上四分位数和下四分位数之间的差值称为*四分位距*（*IQR*）。误差线通常表示在上下四分位数之外 $1.5*IQR$ 范围内的最极端值。

必须注意须线，因为存在不同的约定。最常见的形式是下须线表示在下四分位数 1.5 * *四分位距*（IQR）范围内的最低值，上须线表示在上四分位数 1.5 * IQR 范围内的最高值。$^2$ 根据 Tukey 的建议，这些须线之外的数据样本被定义为“异常值”，并单独绘制（Tukey 1977）。

$^2$ 有时使用的另一种约定是让须线表示完整的数据范围。

##### 异常值

应始终仔细检查异常值的正确性，因为它们可能包含错误值。对于实验研究，可以通过查阅实验日志文件中的相应条目来检查，看看实验异常是否能解释这些异常值。在这种情况下，可以删除相应的数据点。在所有其他情况下，它们必须保留（！），并且通常提供有关潜在总体的重要信息。

##### 标准差与方差

*标准差*（SD）将我们带回总体：我们必须仔细区分“样本的标准差”和“总体的标准差”，因为两者通常*不*重合（见图 7.1）！通常的做法是使用希腊字母表示总体均值和标准差，$\mu$ 和 $\sigma$，而使用拉丁字母表示相应的样本参数（$m$ 或 $\bar{x}$，以及 $s$）。

基于我们的数据，我们能得到的对*总体*（！）预期标准差的最佳估计是

$$s = \sqrt{\frac{\sum (w_i - \bar{w})^2}{n - 1}}$$

这被称为*样本标准差*（因为它是基于样本数据的最佳猜测），在 Python 中通过以下代码获得

```python
sd = np.std(data, ddof=1)
```

注意公式 7.2 中的除数是 (n-1)，这反映在 Python 命令的参数 `ddof=1`（“自由度差”）中。这并不直观，其原因是真实的均值 $\mu$ 未知，而我们选择的*样本均值* $\bar{x}$（公式 7.1）使得样本标准差最小化。这导致对真实总体标准差的低估，可以通过除以 $n - 1$ 而不是 $n$ 来补偿。

*方差*就是标准差的平方。

#### 7.1.3 正态分布

##### 定义

出现最频繁的数据分布是*正态分布*，也称为*高斯分布*，具有其著名的钟形轮廓（图 7.3）：最可能的值是平均值，并且找到低值或高值的可能性相等。正态分布的数学定义是：

$$f_{\mu,\sigma}(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-(x-\mu)^2/2\sigma^2} , -\infty < x < \infty$$

$f_{\mu,\sigma}$ 被称为正态分布的*概率密度函数*（PDF）。如图 7.4 所示，PDF 在 $a$ 和 $b$ 之间的积分是下一个样本值落在该区间内的概率。

对于正态分布，*均值* $\mu$ 表示分布的位置，*标准差* $\sigma$ 表示其变异性或“尺度”。均值和标准差完全表征了正态分布。

## 7.1. 统计基础

![](img/64690bba7f59195a9557466a1731119a_138_0.png)

图 7.3：均值为 0、标准差为 1 的正态分布称为*标准正态分布*或 *z 分布*。

![](img/64690bba7f59195a9557466a1731119a_138_1.png)

图 7.4：*概率密度函数（PDF）*的解释：PDF 在 *a* 和 *b* 之间的积分是下一个样本值落在该区间内的概率。

```python
# 生成概率分布，例如这里用于成年奥地利男性的体重
from scipy import stats

mu = 75
sd = 12

# 在 Python 中，所有参数固定的分布被称为
# “冻结分布函数”
nd = stats.norm(mu, sd)

# 计算并绘制相应的 PDF 函数
x = np.arange(mu-3*sd, mu+3*sd)
pdf = nd.pdf(x)
plt.plot(x, pdf)
```

描述正态分布的 PDF 与数据样本的直方图密切相关。*频率直方图*（图 7.5，左）表示每个区间的计数。除以总计数得到右边的*概率直方图*。注意，根据定义，概率直方图中的面积恰好为 1。如果数据类似于正态分布，我们可以使用以下命令计算数据的最佳拟合正态分布

```python
mean_fit, std_fit = std.norm.fit(data)
```

这里的拟合效果相当好，数据现在可以用很少的参数来很好地表征——这里是正态分布的均值和标准差。因此，这样的分布被称为“参数化数据分布”。

### 7.2 置信区间

#### 7.2.1 数据的置信区间

分布的 *x% 置信区间*（*CI*）表示围绕均值的数据范围，该范围包含 x% 的所有数据。对于正态分布，双尾置信区间由下式给出（图 7.7）：

$$CI_{data} = \mu \pm \sigma * z_{1-\alpha/2}$$

其中 $z_{1-\alpha/2}$ 表示标准正态分布（“z 分布”）的百分位数函数，它接受一个百分比值作为输入，并返回分布的相应百分位数（见第 7.1.2 节）。（详情请参见例如 Haslwanter (2016)。）

对于正态分布，围绕均值的 $\pm 1 SD$ 包含 $2/3$ 的数据；$\pm 2 SD$ 大约包含 $95\%$；$\pm 3 SD$ 大约包含 $99.9\%$（图 7.6）。

#### 7.2.2 均值的标准误差

描述近似正态分布总体的最重要数值是均值。本节将描述如何量化该参数的不确定性，以及如何将其用于统计检验。我们将在下一章（第8章）看到，同样的原理可用于拟合参数的一般性检验（图7.8）。

我们测量的受试者越多，对总体均值的估计就越准确。剩余的不确定性通常被称为*均值的标准误差（SEM）*，简称*标准误差*，对于高斯分布，其计算公式为

$$SEM = \frac{\sigma}{\sqrt{n}}$$

*均值置信区间*的计算公式为

$$CI_{mean} = \mu \pm SEM * t_{n-1, 1-\alpha/2}$$

其中 $t_{n-1, 1-\alpha/2}$ 是所谓的“n个样本的T分布”，对应 $\alpha$% 的置信水平。这与公式7.4非常相似，但有两个重要区别：

1.  正态分布描述的是数据的分布，但令人惊讶的是，来自该分布的n个样本的均值并不遵循正态分布。相反，它遵循所谓的“T分布”（图7.9）。T分布与正态分布非常相似，但也考虑了基于n个受试者估计均值所引入的误差。因此，它具有“更宽的尾部”，即距离均值较远的值略高。$^3$
2.  标准差 $\sigma$ 描述的是数据的变异性，而标准误差 $SEM$ 描述的是估计均值的不确定性。

$^3$在极少数情况下，如果已知正态分布的真实 $\sigma$ 值，均值的分布也由正态分布描述。

## 7.2. 置信区间

计算标准误差最简单的方法是

```
from scipy import stats
sem = stats.sem(data)
```

标准T分布（均值为0，标准误差为1）需要一个参数，即自由度（DOF）。对于n个样本的平均值，自由度为 dof = n-1，因为一个参数（均值）已经确定。

公式7.6所需的t值可以通过ppf（百分位点函数）获得。例如，对于五个受试者且 α = 0.05 的情况，其值为：

```
td = stats.t(df=4)
alpha = 5/100
tval = td.ppf((1-alpha)/2) # 结果：tval = 2.78
# 或者一行代码，现在针对21个受试者
tval = stats.t(df=20).ppf((1-alpha)/2) # 结果：tval = 2.09
zval = stats.norm().ppf((1-alpha)/2) # 结果：zval = 1.9600
```

对于五个受试者，我们得到的值是2.78，对于21个受试者，值是2.09，这已经非常接近正态分布的对应值1.96。

由于置信区间的这种解释非常重要，我想再次明确阐述：

> 标准差描述的是数据的变异性；而数据对应的95%置信区间（CI）是围绕均值的区域，包含了95%的数据点。相比之下，均值的标准误差描述的是我们对均值的不确定性；而对应的95% CI是包含真实均值的概率为95%的区域。
如果一个值落在95% CI之外，我们说该值与x“显著不同”。如果它落在99.9% CI之外，我们称之为“高度显著不同”。

### 7.3 正态分布数据的比较检验

接下来，我们将讨论限制在正态分布数据的分析上。这种假设也需要进行检验——至少是目视检查！如果这些假设不成立，你必须使用不依赖这些假设的统计检验。关于统计数据分析的更一般性介绍，请参阅例如Haslwanter (2016)。

在评估一个或两个组的均值时，可以区分三种情况：

1.  一个组与固定值的比较（图7.10）
2.  两个独立组之间的比较（图7.12）。
3.  两个相关组之间的比较（例如，前后实验，图7.13）。

#### 7.3.1 将数据与固定值进行比较

继续我们的BMI示例，一个可能的问题是“中国男性应该吃更多还是更少？”为了回答这个问题，我们将测量的BMI值与25这个值进行比较，这是正常与超重之间的阈值。对我们——模拟的——数据进行目视检查（图7.10）显示，虽然有些中国人的BMI确实高于25，但大多数人都低于25。

```
python
t, p = stats.ttest_1samp(data, ref_value)
```

其中 $p = 0.008$。要解释 `ttest` 的返回参数，我们首先需要了解“假设检验”的概念。

#### 7.3.2 假设检验

我们可以将上面的问题“中国男性应该吃更多还是更少？”（图7.10）重新表述为“测量的中国BMI是否与阈值25不同？”但这到底意味着什么呢？我们显然会认为BMI为30明显高于25。但我们是否也会认为BMI为25.1更高呢？那25.00001呢？

为了解决这个困境，假设检验将逻辑反转过来。它们总是从一个*零假设*开始，即假设感兴趣的值与被检验组的值之间*没有*差异。如果统计分析表明，在零假设下获得如此检验数据集的概率非常小，那么我们说被检验数据与感兴趣的值“显著不同”。

这解释了上面示例中命令 `ttest_1samp` 的返回值（t, p）：t对应于数据集的“t统计量”，即与真实均值的差异，按均值的标准误差（SEM）缩放。并且

> p是在零假设成立的情况下，获得与观测值一样极端或更极端的值的概率。

这个p值通常在科学论文的结果部分被引用。
在上面的例子中，零假设将是：“我们假设（平均BMI—25）等于零。”由于这里的p值非常小（0.008），这个零假设必须被拒绝。
按照惯例，以下阈值通常用于解释p值：

-   如果 $p < 0.05$，则拒绝零假设，我们称之为*显著差异*。
-   如果 $p < 0.001$，则拒绝零假设，我们称之为*高度显著差异*。
-   否则，接受零假设，并声明*没有显著差异*。

**提示：** 除了报告*p值*之外，现在推荐的做法是同时报告被检验参数的置信区间。如果零假设是测量值为零，那么如果95%置信区间包含零，则必须接受该假设。否则，必须拒绝该假设。（这对于参数拟合很重要，参见第8.5.2节。）

#### 7.3.3 单侧与双侧比较

迄今为止，大多数统计问题都需要*双侧比较*，相应地，“双尾”或“双侧”置信区间（如图7.7所示）是合适的。然而，如果一个组的数据集只能大于（或只能小于）另一个组的数据集，则必须使用*单侧比较*。
举个例子，假设你买了一块昂贵的瑞士巧克力饼干，并怀疑它含有“太少”的巧克力。在这个例子中，你不想检查它是否与普通巧克力饼干“不同”（即巧克力太多或太少，这将由双侧置信区间表示）。但你想检查它是否处于最低

#### 7.3.4 比较两个独立组

我们要讨论的第二种情况是比较两个独立组。例如，我们测量了50名奥地利人和50名德国人的BMI，并提出问题：“德国人的BMI与奥地利人不同吗？”

两个独立组的比较使用*独立样本t检验*，即`ttest_ind`：

```
t, p = stats.ttest_ind(Austrians, Germans)
```

对于图7.12所示的数据，德国受试者的平均BMI（虚线）大于奥地利人的平均值（点划线）。对于这些数据，`ttest_ind`给出的p值为0.67，我们的结论必须是“根据我们的数据，奥地利人和德国人之间没有显著差异。”数据的变异性如此之大，以至于观察到的差异可能仅由偶然因素引起。

如果我们想检测两个独立组之间的微小差异，我们需要测试更大数量的受试者，因为标准误差会随着样本量的增加而减小（公式7.5）。

#### 7.3.5 前后比较

当比较两个组，且第一个组中的每个数据点直接对应于第二个组中的特定数据点时，分析必须有所不同。例如，假设我们德国组的所有受试者节食一周，然后再次称重。进一步假设节食效果相当好，大多数受试者体重有所下降——但只是非常少量。如果我们使用`ttest_ind`，这种微小的变化将完全被受试者之间的变异性所掩盖。但如果我们取前后的差异，我们将看到一致且显著的体重减轻。这就是所谓的*配对t检验*，当使用`ttest_rel`命令处理两个大小相同的组时会自动执行。因此，以下两个命令给出相同的结果（图7.13）：

```
t, p = stats.ttest_rel(preDiet, postDiet)
t, p = stats.ttest_1samp(preDiet-postDiet, 0)
```

换句话说，比较两个相关组与比较它们之间的配对差异是否为零，结果相同。由于其性质，`ttest_rel`可以检测到比`ttest_ind`更小的显著差异。

### 7.4 练习

1.  **分析数据** 假设200名随机抽取的15岁儿童的体重，随机分为两组，如下所示：（为确保获得可重现的数字，请使用`np.random.seed(12345)`初始化随机种子生成器）

```
group_1 = 7 * np.random.randn(100) + 60
group_2 = 10 * np.random.randn(100) + 55
```

然后，第二组的儿童进行“碳水化合物饮食”（仅摄入碳水化合物）。一个月后，这些儿童的体重为

```
group1_after = group1 - 1.5 + 1.0 * np.random.randn(len(group1))
```

-   计算第一组前10名儿童的平均值、中位数、标准差（SD）和标准误差。
-   计算第一组所有儿童的平均值、中位数、标准差（SD）和标准误差。
-   你如何解释这里的标准误差？

2.  **误差条图**

-   绘制第一组前10名儿童的平均值 +/- SD，以及平均值 +/- SE。
-   绘制第一组所有儿童的平均值 +/- SD，以及平均值 +/- SE。

3.  **箱线图**

-   为第一组和第二组的儿童制作箱线图，并将它们显示在同一坐标轴上。

4.  **比较组**

-   找出第一组儿童和第二组儿童之间的差异是否显著。
-   找出第一组儿童在碳水化合物饮食后的体重是否低于饮食前的体重。请注意，这些数据来自与饮食前相同的儿童，且顺序相同。

5.  **步态分析（更高级）**

`./data/gait.mat`中的记录包含：(i) 正常行走期间的膝关节角度（即大腿和小腿之间的角度），(ii) 记录时间，以及(iii) 包含“脚跟着地”时间点的向量，即每个“步态周期”中脚跟首次接触地面的时刻。该文件为Matlab格式。
编写一个脚本，计算一个步态周期内的平均膝关节角度，以及相应的95%置信区间（CI）。将步态周期标准化为“100%”（见图7.14）。请按以下步骤操作：

-   从Matlab文件中读取数据。
-   对于每个步态周期，将该周期内的膝关节角度标准化为101个点。
-   对于每个点，计算膝关节角度的平均值和95% CI。
-   将平均值和CI作为步态周期的百分比进行绘制（见图7.14）。
-   你能否用阴影区域表示CI？（提示：使用`matplotlib`命令`plt.fill_between`。）

对于平均值的置信区间，首先计算平均值的标准误差（SEM），然后利用95% CI大约为±2 SEM这一事实。

## 参考文献

Haslwanter, T. (2016). *Introduction to Statistics with Python*. Berlin: Springer.

Tukey, J. W. (1977). *Exploratory Data Analysis*. Reading: Addison-Wesley.

# 第8章

## 参数拟合

许多数据集可以用一个简单的模型很好地近似。如果是这种情况，它将极大地简化数据的描述：我们不再需要知道每一个数据点，而只需要知道定义数据点最佳拟合模型的系数。本章描述了如何获得简单线性模型的模型系数，我们对这些系数的了解有多精确，以及如何将此概念用于描述更复杂的模式，例如多项式、圆等。

### 8.1 相关性

两个参数之间的*相关性*描述了它们之间的任何统计关系。它回答了这样一个问题：“当我改变一个变量时，另一个变量变化的百分比中有多少是确定的，有多少是未知的？”

#### 8.1.1 相关系数

*相关系数* $r$ 是衡量两个变量 $x$ 和 $y$ 之间线性相关性（或依赖性）的指标，其值介于 $+1$ 和 $-1$ 之间。值为 $+1$ 表示完全正相关，$0$ 表示无相关，$-1$ 表示完全负相关。图8.1显示了具有不同相关系数的数据集示例（图8.1）。对于样本数据 $x_i$ 和 $y_i$，$r$ 由 $x$ 的变化乘以 $y$ 的变化给出，并通过 $x$ 和 $y$ 的相对离散度进行归一化：

```
$$r = \sum_{i=0}^{n-1} \left( \frac{x_i - \bar{x}}{\sqrt{\sum_{j=0}^{n-1} (x_j - \bar{x})^2}} * \frac{y_i - \bar{y}}{\sqrt{\sum_{k=1}^{n-1} (y_k - \bar{y})^2}} \right)$$
```

请注意——与线性回归拟合相反——相关系数在 $x$ 和 $y$ 中是对称的。

#### 8.1.2 决定系数

对于线性回归，相关系数的平方 $r^2$ 称为决定系数，它量化了拟合数据对原始数据的解释程度。它利用了以下事实：

$$SS_{tot} = SS_{model} + SS_{resid}$$ (8.2)

其中 $SS_{tot}$ 是总偏差的平方和（红色方框之和，图8.2，左），$SS_{model}$ 是模型拟合的平方和，$SS_{resid}$ 是残差的平方和（蓝色方框之和，图8.2，右）。这些值由以下公式给出：

$$SS_{tot} = \sum_i (y_i - \bar{y})^2$$ (8.3)
$$SS_{model} = \sum_i (\hat{y}_i - \bar{y})^2$$ (8.4)
$$SS_{resid} = \sum_i (y_i - \hat{y}_i)^2$$ (8.5)

其中 $\bar{y}$ 是平均值，$\hat{y}_i$ 是与给定 $x_i$ 值对应的拟合数据点的值。

决定系数定义为模型可解释的平方和的比例：

$$r^2 = \frac{SS_{model}}{SS_{tot}} = 1 - \frac{SS_{resid}}{SS_{tot}}$$

例如，$r^2 = 0.7$ 将表明响应中大约百分之七十的变异可以由直线拟合解释。

为了说明一系列不同的拟合，图8.3绘制了三个具有不同噪声量的数据集。所有三个数据集具有相同的最佳拟合线，但决定系数不同。

相关系数r，有时也称为皮尔逊相关系数，可以使用scipy.stats.pearsonr计算。关于线性回归的更完整信息可以通过scipy.stats.linregress获得。下面的代码生成相关系数约为 $r = 0.997$ 的数据。

## 8.1. 相关性

![](img/64690bba7f59195a9557466a1731119a_151_0.png)

图 8.2：与简单平均值（左）相比，线性回归（右）对数据的拟合越好，$r^2$ 的值就越接近 1。蓝色方块（右）的面积代表相对于线性回归的残差平方和，$SS_{resid}$。红色方块（左）的面积代表相对于平均值的残差平方和，$SS_{tot}$（来自维基百科）。

![](img/64690bba7f59195a9557466a1731119a_151_1.png)

图 8.3：具有不同噪声水平的数据。

```
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

x = np.arange(100)
y = 10 + 0.5*x + np.random.randn(len(x))
plt.plot(x,y,'.');

slope, intercept, r_value, p_value, std_err = stats.linregress(x, y)
```

### 8.2 直线

线性模型描述了一个*因*变量与若干个*自*变量之间的线性关系。在最简单的情况下，有一个因变量 $y$ 和一个自变量 $x$。此时，线性模型可以写成

$$y = mx + b \tag{8.6}$$

其中 $m$（“乘数”）和 $b$（“偏置”）是两个自由参数。这是一条在平面上具有*斜率* $m$ 和 *y 轴截距* $b$ 的直线（图 8.4）。如果给定两个与因变量和自变量相关的数据点，那么这两个自由参数就*完全确定*了（图 8.5）。例如，如果 $P_1 = (x_1/y_1)$ 且 $P_2 = (x_2/y_2)$，那么截距和斜率可以通过以下公式计算

$$m = \frac{\Delta y}{\Delta x} = \frac{y_2 - y_1}{x_2 - x_1}, \text{ 以及} \tag{8.7}$$
$$b = \frac{y_1 x_2 - x_1 y_2}{x_2 - x_1} \tag{8.8}$$

![](img/64690bba7f59195a9557466a1731119a_152_0.png)

图 8.4：为了获得对噪声数据的最佳拟合直线，我们希望找到定义我们数据模型 $y = m * x + b$ 的模型系数 $m$ 和 $b$。

![](img/64690bba7f59195a9557466a1731119a_152_1.png)

图 8.5：两个点定义一条直线。**n** 垂直于该直线。

在一般情况下，有一个因变量 $y$ 和 $p + 1$ 个自变量，通常用 $\beta_i$ 表示。线性模型变为

$$y = \beta_0 + \sum_{i=1}^p \beta_i x_i \quad (8.9)$$

其中 $\beta_0, \beta_1, ..., \beta_p$ 是 $p + 1$ 个自由参数。如果我们有 $p + 1$ 个不同的数据点，它们恰好位于一个 k 维超平面上，那么自由参数就完全确定了。

#### 8.2.1 直线方程的法线形式

一条直线可以用其斜率和 y 轴截距来表示，如公式 8.6 所示。或者，它也可以用直线上的一个点 $\mathbf{x}_1$ 和一个垂直于该直线的向量 $\mathbf{n}$ 来表征（见图 8.5）：

$$\mathbf{n} \cdot \mathbf{x} = \mathbf{n} \cdot \mathbf{x}_1 \quad (8.10)$$

或

$$ax + by = c, \text{ 其中 } \mathbf{n} = \begin{pmatrix} a \ b \end{pmatrix} \text{ 且 } c = \mathbf{n} \cdot \mathbf{x}_1 \quad (8.11)$$

公式 8.10 的优点在于，它不仅适用于二维平面中的一维直线，也适用于三维空间中的二维平面，等等。

![](img/64690bba7f59195a9557466a1731119a_153_0.png)

图 8.6：*残差*是数据值与模型值之间的差值，这里模型为 $y = m * x + b$。注意，x 轴上的值是固定的！

### 8.3 直线拟合

通常，我们的数据点多于自由参数。在这种情况下，模型被数据*超定*，因此不可能将模型精确地拟合到所有数据点。相反，我们试图找到一个*最佳拟合模型*，即具有最小拟合误差的模型。通常，拟合误差取为*最小二乘估计量*（见第 8.3.2 节）。

#### 8.3.1 残差

数据值与相应模型值之间的差值称为*残差*（图 8.6）。如果我们有一个数据点，其因变量值为 $y_k$，相应的自变量值为 $x_{ki}$，那么对于一般线性模型，残差 $e_k$ 为

$$e_k = y_k - \left( \beta_0 + \sum_{i=1}^p \beta_i x_{ki} \right) \qquad (8.12)$$

#### 8.3.2 最小二乘估计量

如果有 $n$ 个数据点，残差平方和为

$$E(\mathbf{x}, \mathbf{y}, \beta) = \sum_{k=0}^{n-1} e_k^2 = \sum_{k=0}^{n-1} \left( y_k - \left( \beta_0 + \sum_{i=1}^p \beta_i x_{ki} \right) \right)^2 \qquad (8.13)$$

*最小二乘估计量*是使 $E$ 最小化的值 $\hat{\beta}_i$。为了确定最小二乘估计量 $\hat{\beta}_i$ 的值，需要通过找到以下偏导数为零的位置来定位 $E$ 的最小值：

$$0 = \frac{\partial E}{\partial \beta_0} \bigg|_{\hat{\beta}} = -2 \sum_{k=0}^{n-1} \left( y_k - \left( \hat{\beta}_0 + \sum_{i=1}^p \hat{\beta}_i x_{ki} \right) \right)$$
$$0 = \frac{\partial E}{\partial \beta_i} \bigg|_{\hat{\beta}} = -2 \sum_{k=0}^{n-1} \left( y_k - \left( \hat{\beta}_0 + \sum_{i=1}^p \hat{\beta}_i x_{ki} \right) \right) * x_{ip} \quad \forall \ i = 1, .., p \qquad (8.14)$$

可以求解这个线性方程组来找到最小二乘估计量的值。幸运的是，我们不必手动完成，可以使用下一节描述的 Python 函数来完成。

##### 普通最小二乘法

普通最小二乘法可用于寻找超定系统的近似解。对于系统 $\mathbf{A} \cdot \mathbf{p} = \mathbf{y}$，最小二乘公式由以下问题导出

$$\min_{\mathbf{p}} \| \mathbf{A} \cdot \mathbf{p} - \mathbf{y} \|,$$

其解可以用正规方程表示，

$$\mathbf{p} = (\mathbf{A}^T \mathbf{A})^{-1} \mathbf{A}^T \cdot \mathbf{y}, \qquad (8.15)$$

其中 T 表示矩阵转置，前提是 $(\mathbf{A}^T \mathbf{A})^{-1}$ 存在（即 $\mathbf{A}$ 具有满列秩）（参见例如 https://en.wikipedia.org/wiki/Linear_regression）。使用这个公式，当不存在精确解时可以找到近似解，当存在精确解时则给出精确解。

### 8.4 使用 Python 进行线性拟合

#### 8.4.1 无截距项的线性模型

让我们从最简单的情况开始，即没有截距项（即 $\beta_0$ 为零）。那么模型是

$$y \approx \sum_{i=1}^{p} \beta_i x_i .$$

(8.16)

设 $\mathbf{X}$ 是一个由列向量 $\mathbf{x}_1, ..., \mathbf{x}_p$ 构成的 $n \times p$ 矩阵，$\beta$ 是一个包含自由参数 $\beta_1, ..., \beta_p$ 的 $p \times 1$ 列向量，$\mathbf{y}$ 是一个 $n \times 1$ 列向量，我们可以将模型重写为

$$\mathbf{y} \approx \mathbf{X} \cdot \beta$$

$\beta$ 的最小二乘估计量可以通过代数变换得到：

$$\hat{\beta} = \mathbf{X}^{-1} * \mathbf{y}$$

(8.17)

由于通常 $\mathbf{X}$ 的精确逆不存在，我们必须使用“伪逆”

```
m = np.linalg.pinv(X) @ y
```

或者，效果相同

```
m = np.linalg.lstsq(X, y)[0]
```

#### 8.4.2 带截距项的线性模型

带截距项的一般线性模型由下式给出

$$y_k \approx \left( \beta_0 + \sum_{i=1}^{p} \beta_i x_{ki} \right)$$

或以矩阵形式表示

$$\mathbf{y} \approx \mathbf{X} \cdot \beta$$

(8.18)

其中矩阵和向量定义如下：

$$\mathbf{X} = \begin{bmatrix} 1 & x_{11} & x_{12} & \cdots & x_{1p} \ 1 & x_{21} & x_{22} & \cdots & x_{2p} \ \vdots & \vdots & \vdots & & \vdots \ 1 & x_{n1} & x_{n2} & \cdots & x_{np} \end{bmatrix}, \beta = \begin{bmatrix} \beta_0 \ \beta_1 \ \vdots \ \beta_p \end{bmatrix}, \mathbf{y} = \begin{bmatrix} y_1 \ y_2 \ \vdots \ y_n \end{bmatrix}$$

(8.19)

矩阵 $\mathbf{X}$ 有时被称为*设计矩阵*，而可以写成 (8.18) 形式（其中参数仅以线性方式进入方程）的方程被称为*线性回归*。在 Python 中，我们可以用与之前相同的方式解决此类问题：

```
X = np.column_stack( [np.ones_like(x), x] )
p_estimator = np.linalg.pinv(X) @ y
```

这类模型最重要的特征是，我们正在寻找的参数 $\beta_i$ 仅以线性方式进入模型。

#### 8.4.3 直线拟合

对于直线拟合，公式 8.19 简化为

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ \vdots \end{bmatrix} = \begin{bmatrix} x_1 & 1 \\ x_2 & 1 \\ x_3 & 1 \\ \vdots & \vdots \end{bmatrix} \cdot \begin{bmatrix} m \\ b \end{bmatrix}$$

```python
# Generate a noisy line, with an slope of 0.5
# and a y-intercept of -30
x = np.arange(100)
y = -30 + 0.5*x + 2.5*np.random.randn(len(x))

# Plot the line
plt.plot(x, y, '.')
plt.axhline(0, LineStyle='--')

# Calculate the best-fit line
M = np.column_stack( [x, np.ones_like(x)] )
p_estimator = np.linalg.pinv(M) @ y

slope = p_estimator[0]        # "m"
y_intercept = p_estimator[1]  # "c"
```

请注意，设计矩阵中列的顺序决定了参数向量中参数的顺序。

另一种拟合直线的方法是将直线视为 $1^{st}$ 阶多项式，并使用函数 `np.polyfit`，该函数可用于拟合任意阶的多项式：

```python
p = np.polyfit(x,y,1)
y_fit = np.polyval(p, x)
```

如果我们“仅仅”对直线拟合感兴趣，可能最有用的函数是

```python
from scipy import stats
slope, intercept, r_value, p_value, std_err = stats.linregress(x, y)
```

因为它提供了关于直线拟合的额外有用信息（关于相关系数 `r_value`，请参见第 8.1.1 节）。

#### 8.4.4 多项式拟合

我们可以使用相同的方法将多项式曲线拟合到数据。例如，x 和 y 之间的二次关系由下式给出

$$y = a * x^2 + b * x + c \qquad (8.20)$$

写成矩阵形式，这给出

$$\begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ \vdots \end{bmatrix} = \begin{bmatrix} x_1^2 & x_1 & 1 \\ x_2^2 & x_2 & 1 \\ x_3^2 & x_3 & 1 \\ \vdots & \vdots & \vdots \end{bmatrix} \cdot \begin{bmatrix} a \\ b \\ c \end{bmatrix} \qquad (8.21)$$

我们可以使用线性模型来拟合二次（或更高阶）多项式，因为模型参数仅以线性方式进入方程。

#### 8.4.5 正弦拟合

对于频率 $\omega$ 已知，而振幅、相位延迟和偏移量需要确定的正弦振荡，其定义函数为

$$x = \text{offset} \cdot 1 + \text{amplitude} \cdot \sin(\omega t + \delta) \quad (8.22)$$

请注意，这里的 $\text{offset}$ 和 $\text{amplitude}$ 表现为线性参数——但相位 $\delta$ 则不是。这可以通过将 $\sin(\omega * t + \delta)$ 表示为正弦波和余弦波之和来改变为纯线性方程：

$$x = \text{offset} \cdot 1 + a \cdot \sin(\omega t) + b \cdot \cos(\omega t) \quad (8.23)$$

从这些参数中，我们可以找到振幅和相位：

$$\text{amplitude} = \sqrt{a^2 + b^2} \quad (8.24)$$
$$\delta = \tan^{-1}\left(\frac{b}{a}\right) \quad (8.25)$$

在 Python 中，公式 8.25 应使用 `np.arctan2` 实现，因为 `np.arctan2` 总是能正确选择象限（与 `np.arctan` 不同）：

```python
import numpy as np
np.rad2deg( np.arctan2(-0.1, -1) )
>>> -174.289

np.rad2deg( np.arctan(-0.1/-1) )
>>> 5.711
```

现在，关系式 8.23 中出现的所有参数都是线性的，设计矩阵 $\mathbf{X}$ 可以写成（图 8.7）：

$$\mathbf{X} = \begin{bmatrix} 1 & \sin(\omega \cdot t_1) & \cos(\omega \cdot t_1) \\ 1 & \sin(\omega \cdot t_2) & \cos(\omega \cdot t_2) \\ 1 & \sin(\omega \cdot t_3) & \cos(\omega \cdot t_3) \\ \vdots & \vdots & \vdots \end{bmatrix} \quad (8.26)$$

参数向量为 $\boldsymbol{\beta} = \begin{bmatrix} \text{offset} \\ a \\ b \end{bmatrix}$。

```python
# Listing 8.1: sine_fit.py
""" Demonstrate a fit to sinusoidal data """

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt

# Set the parameters for the sine-wave
freq = 0.5
offset = 3
delta = np.deg2rad(45)
amplitude = 2
rate = 10
duration = 3 * np.pi
omega = 2 * np.pi * freq

# Time
dt = 1/rate
t = np.arange(0,duration, dt)

# Simulate a noisy sine-wave
np.random.seed(123)           # to make the noise reproducible
y = offset + amplitude * np.sin(omega*t + delta) + np.random.randn(len(t))

# Show the data
plt.plot(t, y, '--', label='noisy data')
plt.autoscale(axis='x', tight=True)

# Fit the data
M = np.column_stack( (np.ones(len(t)), np.sin(omega*t), np.cos(omega*t)) )
p = np.linalg.pinv(M)@y

# Extract the coefficients from the fit
found = {}
found['offset'] = p[0]
found['amp'] = np.sqrt(p[1]**2 + p[2]**2)
found['delta'] = np.rad2deg(np.arctan2(p[2], p[1]))
found['y'] = found['offset'] \
            + found['amp'] * np.sin(omega*t + np.deg2rad(found['delta']))

# Superpose the fit over the data
plt.plot(t, found['y'], label='fit', lw=3)

plt.legend(loc='lower right')
plt.axhline(ls='dotted')
plt.xlabel('Time [sec]')
plt.ylabel('Signal')

# Save and show the figure
out_file = 'sine_fit.jpg'
plt.savefig(out_file, dpi=200, quality=90)
print(f'Image saved to {out_file}')

plt.show()
```

#### 8.4.6 圆拟合

令人惊讶的是，同样的概念可以扩展到寻找数据的最佳拟合圆。为此，圆的一般方程必须重新排列，以确保我们为设计矩阵得到一个线性方程：

$$(x - x_c)^2 + (y - y_c)^2 = r^2$$
$$x^2 - 2xx_c + x_c^2 + y^2 - 2yy_c + y_c^2 = r^2$$
$$2x \cdot x_c + 2y \cdot y_c + 1 \cdot (r^2 - x_c^2 - y_c^2) = x^2 + y^2$$

其中 $(x_c, y_c)$ 表示圆心。
这给出 $(x^2 + y^2) = \mathbf{X} \cdot \beta$，其中

$$\mathbf{X} = \begin{bmatrix} 1 & 2x_1 & 2y_1 \\ 1 & 2x_2 & 2y_2 \\ \vdots & \vdots & \vdots \end{bmatrix}$$

![](img/64690bba7f59195a9557466a1731119a_159_0.png)

图 8.7：正弦拟合（来自清单 8.1）。

在左边，$x^2 + y^2$ 是已知的；而在右边，我们再次得到了一个线性关系！由此我们得到

$$x_c = \beta_1$$
$$y_c = \beta_2$$
$$r = \sqrt{\beta_0 + x_c^2 + y_c^2}$$

### 8.5 置信区间

正如第 7.2.2 节所示，*均值的标准误差*表征了我们对均值的不确定性，而 $\alpha\%$ 置信区间（CIs）是包含真实均值且概率为 $\alpha\%$ 的范围。在本节中，我们将这一概念推广到线性拟合的最佳拟合估计量，并添加一些关于计算置信区间所依据的基本假设的更多信息。在上一节中，我们看到可以通过最小二乘估计量来描述线性趋势。然而，测量数据总是叠加了我们感兴趣的基本趋势之上的可变性和误差。这些误差导致了估计量的不确定性。

#### 8.5.1 寻找置信区间

为了量化最佳拟合估计量中的不确定性，我们必须对数据中的噪声做出假设。一些常见的假设是：

- 自变量 $x_1, ..., x_k$ 是精确已知的
- 残差大致呈正态分布
- 噪声仅存在于因变量 y 中
- 残差与 $x_1, ..., x_k$ 的值无关

如果这些假设中任何一个不成立，那么拟合就不包含数据所能提供的所有信息，可能不完全可靠。
这些假设不成立的情况的例子是 *安斯库姆四重奏*（图 8.8）。
为了计算最佳拟合参数的置信区间，最好借助 `statsmodels` 包，这是一个 Python 包，提供了用于估计许多不同统计模型和进行统计数据探索的类和函数，并利用 *pandas DataFrames*。Statsmodels 使用 Python 包 patsy 来描述统计模型，这允许将“y 是 x 的函数”简单地表述为“y ~ x”，其中偏移量默认隐式定义。

# 第 8 章. 参数拟合

![](img/64690bba7f59195a9557466a1731119a_160_0.png)

```python
# Listing 8.2: confidence_intervals.py
""" Calculation of confidence intervals for a line fit"""

# Import the required packages
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf
from pprint import pprint

# Generate the data
np.random.seed(123)
x = np.arange(100)
y = 30 + 0.4*x + 5*np.random.randn(len(x))

# Use a "DataFrame" to contain the data, and a "formula" to define the function
df = pd.DataFrame({'x':x, 'y':y})
formula = 'y~x'
results = smf.ols(formula, data=df).fit()

# Show the results, with the default 95% confidence intervals
print(results.summary2())

# Address some of the fit-parameters
fit = {}
fit['parameters'] = results.params
fit['standard_error'] = results.bse
fit['ci_95'] = results.conf_int() # 95% confidence intervals
fit['ci_999'] = results.conf_int(alpha=0.001) # 99.9% confidence intervals

for key in [key for key in fit.keys() if key.startswith('ci')]:
    print(f'{key}: {fit[key]}')
```

清单 8.2 使用 Python 包 *statsmodels* (https://www.statsmodels.org) 生成输出，其中不仅包含直线拟合的模型参数（即斜率和截距）及其对应的概率和置信区间（中间部分），还包含模型本身的信息（顶部部分）以及数值的正态分布信息（底部部分，直至“条件数”）。(关于各个参数的详细信息，请参阅 Haslwanter, 2016)。

```
Results: Ordinary least squares
==============================================================================
Dep. Variable:                      y   R-squared:                       0.808
Model:                            OLS   Adj. R-squared:                  0.806
Method:                 Least Squares   F-statistic:                     413.5
Date:                2020-05-17 11:41   Prob (F-statistic):           6.12e-37
Time:                        11:41:00   Log-Likelihood:                -314.90
No. Observations:                 100   AIC:                             633.8
Df Residuals:                      98   BIC:                             639.0
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     30.0654      1.131     26.579      0.000      27.821      32.310
x              0.4014      0.020     20.335      0.000       0.362       0.441
==============================================================================
Omnibus:                        2.753   Durbin-Watson:                   1.975
Prob(Omnibus):                  0.252   Jarque-Bera (JB):                1.746
Skew:                           0.035   Prob(JB):                        0.418
Kurtosis:                       2.356   Cond. No.                         114
==============================================================================

ci_95:          0          1
Intercept  27.820605  32.310147
x           0.362243   0.440592
ci_999:          0          1
Intercept  26.227781  33.902972
x           0.334446   0.468389
```

例如，上述代码为最佳拟合斜率生成的值为 0.4014，95% 置信区间为 [0.3622, 0.4406]。这意味着最佳拟合斜率（即 *m*）为 0.40，且真实斜率有 95% 的概率落在 0.3622 到 0.4406 之间。（另见图 8.9。）

程序的附加输出还表明，随着所需置信水平的提高，置信区间会变宽。例如，99.9% 的置信区间 ([0.33, 0.47]) 比 95% 的置信区间更宽。

#### 8.5.2 置信区间与假设检验

参数的置信区间可直接用于检验相应的原假设。对于回归模型参数的置信区间，原假设为：

> “该参数与零无显著差异。”

如果置信区间包含零，则无法在相应的置信水平下拒绝原假设。换言之，在这种情况下，没有统计证据表明该参数与零有显著差异。

#### 8.5.3 显著性

如果斜率的 95% 置信区间的上限*和*下限都大于 0，我们称数据呈现*显著增加*（例如图 8.9）。如果 99.9% 置信区间的两个限值也都大于 0，我们称之为*高度显著增加*。类似地，如果置信区间的两个限值都小于零，则数据呈现*显著*或*高度显著减少*。另一方面，如果置信区间与零重叠，即使斜率分别为正或负，我们也无法断言数据在增加或减少。函数 `scipy.stats.linregress` 的 p 值提供了真实斜率为零的概率。

### 8.6 拟合非线性函数

到目前为止，我们只考虑了数据与参数之间的线性关系。请注意，即使是拟合带有偏移和相位的正弦函数这样的任务，也可以用线性关系来表达（参见第 8.4.5 节）！然而，通常关系会明显是非线性的，无法用线性模型拟合。在这种情况下，有必要为数据选择一个*非线性模型*，然后尝试拟合该模型的参数。

例如，对于图 8.10 中的数据，曲线的下降部分可能反映了一个自然用指数衰减建模的物理过程。由于指数衰减完全由起始值和起始时间、渐近最小值以及半衰期定义，拟合此曲线的一种方法是独立估计这些参数。例如，*偏移量*大约是最后一个时间点，衰减时间大约是从 *maxVal* 衰减到 *offset* + (*maxVal* - *offset*) * $e^{-1}$ 所需的时间。

或者，可以使用更复杂的方法，尝试精确且同时地估计所有模型参数。例如 `scipy.optimize.least_squares` 提供了强大的非线性拟合功能。

**提示：**

- 当用户提供参数的良好估计作为起点时，非线性拟合会更高效、更准确。
- 选择一个可能很好地拟合数据的模型/函数，并且——如果可以选择的话——减少要估计的参数数量。

##### 示例：指数衰减至常数值

要拟合指数衰减，首先必须确定指数衰减的起点。如果数据噪声不太大，这可以通过例如找到第一个*明显*低于最大值的值来自动化。

例如，清单 8.3 自动将指数衰减拟合到一个偏移量（图 8.10）：

```
Listing 8.3: nonlinear_fit.py

""" Demonstration of a non-linear fit """

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import optimize

def find_start(t, x):
    """ Find where the exponential decay approximately starts """
    max_val = np.max(x)
    level = 0.6    # 40% below maximum
    threshold = max_val * level
    first_below = np.min(np.where(x<threshold)[0])
    return t[first_below]

def model(x, t):
    """ Returns the residuals of the expected function """
    return x[0] + x[1] * np.exp(-t/x[2])

def err_fun(x, t, y):
    """ Error-function that is minimized by the fit """
    return model(x,t) - y

if __name__ == '__main__':

    # Define the parameters
    offset, amp, tau = 3, 4, 5
    t0, noise_amp = 10, 0.5

    # Generate the delayed noisy exponential decay
    time = np.arange(0, 30, 0.01)
    values = offset + amp*np.exp(-(time-t0)/tau)
    values[time<t0] = offset + amp
    np.random.seed(123)
    values += noise_amp * np.random.randn(len(time))

    # Fit the model
    t_start = find_start(time, values)
    decay = time > t_start
    x0 = [0, 1, 1]  # initial values for the fit
    par = optimize.least_squares(err_fun, x0, args = (time[decay],
            values[decay]))
    print(f'Fitted parameters: {par.x}')

    plt.plot(time, values, '.', label='data')
    plt.plot(time[decay], model(par.x, time[decay]), label='fit')
    plt.legend()
    plt.xlabel('Time [s]')
    plt.show()
```

### 8.7 练习

1. 直线拟合
    - 取 .\data\co2_mm_mlo.txt 中的数据，绘制月度 CO2 水平与年份的关系图。（数据来自 NOAA 的*地球系统研究实验室*，记录于莫纳罗亚山。^1）
    - 使用 `polyfit` 对 CO2 水平与年份进行直线拟合。
    - 使用 `polyfit` 对相同数据进行二次曲线拟合。当你使用 `year-2000` 而不是 `year` 时会发生什么变化？这种行为变化的原因是什么？
    - 绘制原始数据、直线和二次曲线。

2. 置信区间
    使用与练习 1 相同的数据，但现在还要确定 95% 置信区间。回答以下 2 个问题：
    - 对于直线拟合，直线的斜率是否显著上升？
    - 对于二次曲线拟合，二次项贡献是否显著？
    - 添加三次项是否能提高拟合质量？

**注意：**

- 拟合多项式的阶数应尽可能低。
- 如果残差显示系统性模式（见下一个练习），则拟合阶数过低。
- 当最高拟合幂次的系数不显著时，阶数过高。

## 3. 残差

- 使用二次拟合计算残差。
- 将残差绘制为时间的函数。
- 选择一个近期的时间范围，其中每年的残差大致相似。
- 绘制该时间段内的残差。

4. **正弦拟合** 使用上一个练习中的“相似残差”，并编写一个函数，将偏移正弦波拟合到这些数据。
**提示：** 如何创建一个周期为12个点的正弦波？

## 第9章

## 频谱信号分析

数据分析中最强大的工具之一是积分变换，例如*傅里叶变换*或*拉普拉斯变换*。这些变换使我们能够以全新的方式审视数据。同时，它们呈现的多样形式以及复指数的频繁使用，不必要地吓倒了许多有抱负的学生。本章对傅里叶变换的介绍，以及下一章对拉普拉斯变换的介绍，旨在提供对这些变换背后原理的直观理解，并演示如何使用Python进行操作。它们远未涵盖这些变换的所有方面。关于傅里叶变换数学背景和应用的优秀入门读物是Julius O. Smith III的著作（例如Smith (2007)）。而傅里叶变换许多方面的Python实现则在Unpingco (2014)中有很好的演示。

### 9.1 数据变换

傅里叶变换可以将信号从时域转换到频域。将使用两个示例信号来演示傅里叶变换：一个模拟信号，具有三个明确的频率分量；以及一个真实的声音信号。

![](img/64690bba7f59195a9557466a1731119a_166_0.png)

第一个模拟信号如图9.1所示：从时间函数的角度看（左图），信号看起来相当随机。但从频率内容来看（右图），情况就很清楚了：只有极少数的频率分量对信号有贡献。

本章将使用的第二个数据样本是一个真实的声音信号：图9.2的左图显示了声波的气压随时间的变化。放大后（中间图），我们可以看到一些重复的模式，但仍然不清楚发生了什么。然而，从频率函数的角度观察相同的数据（图9.2，右图）则呈现出更简单的图景：信号作为频率函数的简单、规则结构表明，这可能是一种弦乐器发出的声音，其频率内容通常由基频的倍数组成。在这个例子中，我按下了钢琴的一个键，产生了一个440赫兹的音调。（这些频率倍数的相对强度，即所谓的“高次谐波”，取决于乐器的类型。）

![](img/64690bba7f59195a9557466a1731119a_167_0.png)

傅里叶变换提供了一种将一种视角（此处为数据作为时间的函数）转换为另一种视角（此处为数据作为频率的函数）的最简单方法。在实践中，傅里叶变换被用于任何使用正弦信号的物理科学领域，如工程学、物理学、应用数学和化学。

在本章中，我们将讨论傅里叶变换的基本思想、如何在Python中实现它，以及如何解释结果。一个非常好的广泛介绍可以在Smith (2007)的书中找到。关于傅里叶分析的一个优秀的简短概述是Harris (1998)的文章。

傅里叶变换的基本思想如图9.3所示：每个数字记录的信号都可以表示为纯振荡的加权和，其振幅和相位

![](img/64690bba7f59195a9557466a1731119a_168_0.png)

图9.3：通过适当调整每个振荡的振幅和相位，将函数构建为振荡之和。对于给定的信号，*傅里叶变换*提供了每个振荡的（振幅/相位）信息。

都经过适当调整¹。当正确的正弦波组合全部相加时，最终结果与感兴趣的函数完全相同。每个振荡所需的频率、振幅和相位可以通过*傅里叶变换*找到。在实践中，通常只需要少量的频率就足以表征原始信号的主要特征（见图9.4）。

### 9.2 傅里叶积分

#### 9.2.1 定义与解释

要将连续函数从时域转换到频域，使用*傅里叶积分*。一个常见的约定是用小写变量表示时间函数，用大写变量表示频率函数：

$$X(f) = \int_{-\infty}^{\infty} x(t)e^{-j2\pi ft}dt$$

其中$f$表示频率。逆变换由下式给出

$$x(t) = \int_{-\infty}^{\infty} X(k)e^{j2\pi ft}df$$

傅里叶变换$X(f)$是一个复数，具有直接、直观的解释：其幅度是对应频率$f$的振幅，其相位是对应频率的相移（见图5.12，并与图9.3顶部比较）。

**注意：** 一些作者选择用角频率$\omega = 2\pi f$来定义傅里叶变换（及其逆变换）。在这种情况下，需要一个总共为$\frac{1}{2\pi}$的比例因子。$\frac{1}{2\pi}$

¹此处省略了许多在研究非连续和/或无限信号时出现的细节。但由于这些细节不影响用于数字信号分析的有限离散信号，因此此处跳过所有这些细节。

![](img/64690bba7f59195a9557466a1731119a_169_0.png)

图9.4：傅里叶变换的一个重要性质：在实践中，相当少量的主导频率通常足以表征底层信号的主要特征。

可以缩放正向变换或逆变换，或者$\frac{1}{\sqrt{2\pi}}$可以同时缩放两者（*对称傅里叶变换*）。

#### 9.2.2 复指数表示法

振荡可以用三种不同但等效的方式表示：

1. $osc(t) = (r * e^{j\phi}) * e^{j2\pi ft}$
2. $osc(t) = r * \sin(2\pi ft + \phi)$
3. $osc(t) = a * \cos(2\pi ft) + b * \sin(2\pi ft)$

这三者之间的联系来自欧拉公式（公式1.5），该公式指出

$$e^{j2\pi ft} = \cos(2\pi ft) + j \sin(2\pi ft)$$

由此可知，正弦和余弦波可以用$e^{j2\pi ft}$和$e^{-j2\pi ft}$表示（另见图9.5）：

$$\cos(2\pi ft) = \frac{1}{2} \left( e^{j2\pi ft} + e^{-j2\pi ft} \right)$$
$$\sin(2\pi ft) = \frac{1}{2j} \left( e^{j2\pi ft} - e^{-j2\pi ft} \right)$$

由于

![](img/64690bba7f59195a9557466a1731119a_170_0.png)

图9.5：为了抵消指数振荡$e^{j\omega t}$的虚部，可以将这些值与负频率$e^{-j\omega t}$的相应值相加。

- 任何频率为k的正弦和余弦波的组合仍然是具有该频率的正弦波。振荡的振幅和相位取决于正弦和余弦分量的相对分量。

具体来说，

$$a * \cos(2\pi ft) + b * \sin(2\pi ft) = c * \sin(2\pi ft + \phi)$$

其中$c = \sqrt{a^2 + b^2}$，且$\phi = \tan^{-1}(b/a)$。

作为这些关系的结果，缩放和相移的正弦波因此可以写成

1. 或者一个复数乘以指数振荡函数，
2. 一个缩放、相移的正弦信号，
3. 或者正弦和余弦信号的和，

对应于本节开头的方程。这三种表示是完全等效的。由于最紧凑的形式是指数表示，我们将在下文中使用它。

#### 9.2.3 示例

为了演示傅里叶变换的两个应用，我们展示恒定偏移包含哪些频率分量，以及生成纯正弦或余弦波需要哪些频率。

##### 常数的傅里叶变换

公式 9.6 的傅里叶变换为

$$X(f) = \int_{-\infty}^{\infty} e^{-j2\pi ft} dt$$

该积分结果是中心位于 0 的 *狄拉克δ函数*<sup>2</sup>：

$$X(f) = \delta(0)$$

如果你对处理“无限窄”函数感到不适，只需将其视为 t=0 处的脉冲即可。这足以捕捉此处的重要特征。

##### 纯振荡的傅里叶变换

接下来，我们考虑一个频率为 $\nu$ 的简单余弦波：

$$x(t) = A * \cos(2\pi\nu t)$$

其傅里叶变换为

$$X(f) = \int_{-\infty}^{\infty} A * \cos(2\pi\nu t) e^{-j2\pi ft} dt$$

利用复指数表示，上式变为

$$X(f) = \int_{-\infty}^{\infty} A * \left( \frac{e^{j2\pi\nu t} + e^{-j2\pi\nu t}}{2} \right) e^{-j2\pi ft} dt$$
$$= \frac{A}{2} * \int_{-\infty}^{\infty} \left( e^{-j2\pi(f-\nu)t} + e^{-j2\pi(f+\nu)t} \right) dt$$

最终，我们可以用狄拉克δ函数来表示：

$$X_{cosine}(f) = \frac{A}{2} [\delta(f - \nu) + \delta(f + \nu)]$$

结果如图 9.5 所示：通过添加负频率振荡的相应值，可以消除指数振荡的虚部。

对正弦信号进行同样的处理可得

$$X_{sine}(f) = \frac{A}{2j} [\delta(f - \nu) - \delta(f + \nu)]$$

### 9.3 傅里叶级数

#### 9.3.1 定义

实际的测量信号永远不会是无限的。它们总有起点和终点。通过一点小技巧，只需将信号一遍又一遍地重复，就可以将此类信号转换为“周期性”的无限信号（见图 9.6）。

可以证明，任何周期函数都可以分解为一系列正弦波的和，这些正弦波的频率是基频的整数倍，这就是所谓的 *傅里叶级数*：

$$x(t) = a_0 + \sum_{n=1}^{\infty} [a_n * \cos(2\pi n f_p t) + b_n * \sin(2\pi n f_p t)]$$

基频 $f_p$ 由下式确定：

$$f_p = \frac{1}{T_P}$$

其中 $T_P$ 是数据集的持续时间，即一个“周期”的持续时间。同样，傅里叶级数可以用更简洁的复数形式表示

$$x(t) = \sum_{n=-\infty}^{\infty} X_n * e^{j2\pi n f_p t} = \sum_{n=-\infty}^{\infty} X_n * e^{j2\pi n \frac{t}{T_P}} \quad (9.10)$$

其中 $X_n$ 的值由下式给出

$$X_n = \frac{1}{T_P} \int_{\tau}^{\tau+T_P} x(t) * e^{-j2\pi n \frac{t}{T_P}} dt \quad (9.11)$$

#### 9.3.2 应用

这种对时间有限信号的周期性重复具有重要影响，尤其是对短时信号。以两个短信号为例，它们都包含一个从 0 到 1 的跳变。但第一个信号在信号中间跳变（图 9.7A，上），而第二个信号在信号结束前跳变（图 9.7A，下）。信号的重复在第一种情况下导致一个阶跃信号（图 9.7B，上），在第二种情况下导致一系列脉冲（图 9.7B，下）。（Harris (1998) 对如何处理这些效应给出了非常好的介绍。）

这个特性也可以用另一种方式表述：边缘效应对于短时信号尤为重要。

**方波：** 利用周期频率 $f$ 对时间 $t$ 进行傅里叶展开，我们可以将例如一个峰峰值为 2 的理想方波表示为如下形式的无穷级数

$$x_{\text{square}}(t) = \frac{4}{\pi} \sum_{k=1}^{\infty} \frac{\sin(2\pi(2k-1)ft)}{(2k-1)}$$
$$= \frac{4}{\pi} \left( \sin(2\pi ft) + \frac{1}{3} \sin(6\pi ft) + \frac{1}{5} \sin(10\pi ft) + \cdots \right)$$
(9.12)

这对应于图 9.4 所示的示例。

### 9.4 离散/快速傅里叶变换

##### 离散傅里叶变换 (DFT)

在实践中，当处理从连续变化信号中采样得到的数字表示数据时，数据集不仅是时间有限的，而且是离散的。对于此类数据集，只需要有限数量的正弦波来表示信号。具体来说，对于 $N$ 个离散数据点，只需要 $N$ 个正弦波就能构成信号（图 9.8）。

如果以恒定的采样频率对 $N$ 个数据点进行采样，那么傅里叶系数 $F_n$ 可以通过下式获得

$$X_n = \sum_{\tau=0}^{N-1} x_{\tau} * e^{-j2\pi \frac{n\tau}{N}} \quad \text{with } n = 0, \cdots, N-1.$$
(9.13)

逆傅里叶变换由下式给出

$$x_{\tau} = \frac{1}{N} \sum_{n=0}^{N-1} X_n * e^{j2\pi \frac{n\tau}{N}} \quad \text{with } \tau = 0, \cdots, N-1.$$
(9.14)

由于这些方程包含有限数量的离散数据点（公式 9.13）和有限数量的离散波（公式 9.14），这种变换被称为 *离散傅里叶变换 (DFT)*。

**约定** 定义 DFT 的方式有很多种，指数符号、归一化等各不相同。这里使用的 DFT 定义与 Smith (2007)（在维基百科中引用）以及 *numpy* 中实现的定义相同。然而，使用此定义时，傅里叶系数取决于采样频率。例如，使用此定义，一个纯正弦波一个周期的最大傅里叶系数对应于采样点数的一半

```python
import numpy as np
num_pts = 100
t = np.arange(0, 1, 1/num_pts)
x = np.sin(2*np.pi*t)
fft_coeffs = np.fft.fft(x)
print(np.max(np.abs(fft_coeffs)))
>>> 50
```

因此，一些作者倾向于将“1/N”放在公式 9.13 中而不是公式 9.14 中的约定。

| | 持续时间 | 采样 |
|---|---|---|
| 傅里叶积分 | .................... | / |
| 傅里叶级数 | |---|---|---| | / |
| DFT / FFT | |---| | ............ |

##### 快速傅里叶变换 (FFT)

DFT 已成为数值计算的支柱，部分原因是有一种非常快速的计算算法，称为“快速傅里叶变换 (FFT)”。该算法高斯 (1805) 已经知晓 (Heideman 1984)，并由 Cooley 和 Tukey (1965) 以当前形式公之于众。如果数据点数恰好是 $N = 2^n$，则所需的乘法次数可以减少许多个数量级，尤其是对于长信号。Press 等人 (2007) 对 FFT 及其应用提供了易于理解的介绍。

由于离散傅里叶变换将其输入分离为在离散频率上贡献的分量，因此它在数字信号处理中有大量应用，例如滤波。在此背景下，变换的离散输入通常被称为 *信号*，存在于时域中。输出称为 *频谱* 或 *变换*，存在于频域中。

为了利用 FFT 的速度优势，包含少于 $2^n$ 个数据点的信号通常会进行 *零填充*，即用 0 扩展，直到其长度与下一个 2 的幂匹配。在实践中，时域中的零填充也被广泛用于通过对零填充信号进行 DFT 来计算高度插值的频谱。

##### 实值信号

测量信号总是由实值数据组成，因此构成了傅里叶变换最常见的输入。对于此类信号，频谱的幅度表现出惊人的对称性（见图 9.9）：最后一个傅里叶系数是第二个系数的复共轭（见公式 1.4），倒数第二个是第三个系数的复共轭，依此类推。（参见第 168 页底部的示例）

其背后的原因是，对于实值信号，必须满足以下方程

$X(f) = X(-f)^*$

其中“*”表示复共轭。换句话说，对于实值信号，傅里叶变换需要包含相同幅度的正频率和负频率分量，以便两者的虚部贡献可以相互抵消。一个例子是公式 9.7 中纯余弦振荡的傅里叶变换（一个在 $k = \nu$ 处的 $\delta$ 函数，以及一个在 $k = -\nu$ 处的对应函数；另见图 9.5）。另一个是图 9.9 中的频谱，它也关于中心对称。

##### Python 实现：含噪声的正弦波

为了演示一个实际应用，我们生成一个模拟数据集，该数据集由三个带偏移量的正弦波叠加而成，并包含噪声（见图 9.1）：

```python
import numpy as np

# First set the parameters
rate = 100       # [Hz]
duration = 60    # [sec]
freqs = [3, 7, 20]
amps = [1, 2, 3]
offset = 1
np.random.seed(12345)

# Then calculate the data
t = np.arange(0, duration, 1/rate)

sig = np.zeros_like(t)
for (amp, freq) in zip(amps, freqs):
    omega = 2 * np.pi * freq
    sig += amp * np.sin(omega*t)

# Add some noise, and an offset
sig += np.random.randn(len(sig))*5 + offset
```

在 Python 中，数据集的 DFT 和 *功率谱*（定义为振幅的平方，见下文）可以通过 numpy 命令找到：

```python
from numpy import fft

fourier = fft.fft(sig)
Pxx = np.abs(fourier)**2    # calculate power spectrum by hand
```

逆变换则使用：

```python
sig_reconstructed = fft.ifft(fourier);
```

**注意：** 由 `fft.ifft` 生成的逆傅里叶变换产生的微小虚部是数值伪影。

##### 频率

新手经常忽略的一个细节是：“哪个频率对应于 $F_n$？” 如果有 $N$ 个数据点，采样周期为 $T_s$，则第 $n$ 个频率（单位为 [Hz]）由下式给出：

$$f_n = \frac{n}{N \cdot T_s}, \quad 0 \leq n \leq N - 1 \qquad (9.16)$$

或者用文字描述：

- 第一个傅里叶分量对应于 $e^{j0} = 1$，因此与信号的偏移量成正比。
- 最低的振荡频率是 $\frac{1}{N \cdot T_s}$ [Hz]，即 $\frac{1}{\text{信号持续时间}}$。
- 对于实数值数据，最高独立频率是采样频率的一半，即 $\frac{1}{2T_s}$（奈奎斯特-香农定理）。
- 对于实数值数据，上半部分的傅里叶系数必须是下半部分的复共轭。

计算对应频率最简单的方法是使用函数：

```python
freqs = fft.fftfreq(len(sig), 1/rate)
```

此函数也使用了一个数学“技巧”：由于 DFT（公式 9.14）中的指数在频率上是周期性的：

$$e^{2\pi j \frac{-n \cdot \tau}{N}} = e^{2\pi j \frac{-n \cdot \tau}{N}} * 1 = e^{2\pi j \frac{-n \cdot \tau}{N}} * e^{2\pi j \frac{N \cdot \tau}{N}} = e^{2\pi j \frac{(-n+N) \cdot \tau}{N}} \qquad (9.17)$$

高于奈奎斯特频率的频率可以被解释为负频率（图 9.10）。

##### 单边谱

由于对于实数值信号，负频率分量是相应正频率的复共轭（公式 9.15），因此可以省略这些分量，因为它们不包含额外信息。这称为 *单边谱*（例如图 9.2）。

在 Python 中，可以使用命令 `np.fft.rfft` 计算实输入的一维 DFT，使用 `np.fft.irfft` 进行逆变换。

##### 傅里叶系数的解释

图 9.1 的右侧面板显示了上述模拟含噪声正弦波（持续时间=1 分钟，采样率=100 Hz）的频谱（即傅里叶系数的幅度）。前三个傅里叶分量是：

```python
fourier[:3]
>>> [6027.0+0.j   -245.5-139.6j   34.4+56.3j]
```

我们从数据中知道什么？

- 由于 sig 包含 $60sec * 100Hz = 6000$ 个数据点，fourier 包含 6000 个复数。
- 由于 $e^0 = 1$，第一个值与偏移量成正比，即 $\frac{6027}{6000} \approx 1$。
- 第一个频率的振幅是 $\sqrt{245.5^2 + 139.6^2} = 282.4$。
- 第一个频率的相移是 theta = np.arctan2(-139.6, -245.5) $\rightarrow -2.62$ 弧度。（注意 np.arctan2 即使对于大于 90 度的角度也能给出正确的值。而 np.arctan 则*不是*这样！）
- 第一个频率由录音长度决定，此处为 $f_1 = 1/60$ Hz。
- 类似地，第二个分量的（振幅、相移、频率）分别为（$66.0, 1.02$ 弧度, $2/60$ Hz）。
- 由于输入值是实数，包含新信息的最高频率分量是 *奈奎斯特频率*，此处为 $100/2 = 50$ Hz。（注意，如果输入值是复数，这不再成立！）
- 由于输入值是实数，顶部两个傅里叶系数的值也是已知的：它们必须是最低两个振荡贡献的复共轭：

```python
fourier[:3]
>>> [6027.0+0.j    -245.5-139.6j   34.4+56.3j]
fourier[-2:]
>>> [34.4-56.3j    -245.5+139.6j]
```

### 9.5 谱密度估计

对于许多应用，傅里叶系数的相位并不重要，主要目标是获得信号谱密度的估计，也称为 *功率谱*。这种谱密度表征了信号的频率内容。

根据应用的不同，可以使用不同的方法来寻找功率谱。它们可以分为 *非参数* 和 *参数* 谱密度估计技术。最常见的非参数技术（我们将在下面讨论）是：

**周期图** 离散傅里叶变换的模平方，以及

**韦尔奇法** 使用时间平均的周期图的加窗版本。

参数技术包括 *自回归模型 (AR)*、*移动平均模型 (MA)* 和 *自回归移动平均 (ARMA)* 模型。有关这些模型的更详细描述，请参见例如 Fan 和 Yao (2003)。

#### 9.5.1 周期图

将 FFT 应用于时间相关信号会返回复数傅里叶系数 $X_n$。每个振荡贡献的信号“功率”与傅里叶系数的振幅平方成正比：

$P_n = F_n \cdot F_n^* = |F_n|^2$ (9.18)

这称为信号的 *周期图* 或 *功率谱*，或者因为它描述了功率（与振幅平方成正比）在构成该信号的各个频率分量上的分布。

计算周期图的一个方便方法是命令：

```python
f, Pxx = scipy.signal.periodogram(data, fs)
```

周期图中的谱密度通常以对数刻度显示，因为这通常能更好地观察较小但通常重要的频率贡献（见图 9.11）。

功率谱的峰值包含对信号的重要频率贡献。信号的噪声部分取决于数值差异以及在计算功率谱时使用的“加窗”产生的伪影（见第 9.7.1 节），并且对信号的形状没有显著贡献（见图 9.12）。

**注意：** 使用命令 `scipy.signal.periodogram` 计算的谱密度与直接使用公式 9.18 获得的值有两个差异：

- `signal.periodogram` 对整个信号应用一个“窗” win（见图 9.15），从而移除数据偏移量。
- 默认情况下，结果按 `scale = 1.0 / (fs * (win*win).sum())` 缩放，产生以 RMS（均方根）振幅每 Hz 表示的谱密度。

#### 9.5.2 韦尔奇周期图

为了减少功率谱中的噪声，可以采用一种称为 *韦尔奇周期图* 的方法。为此，将数据集分解为多个独立段，计算每段的功率谱，然后对得到的功率谱进行平均（图 9.13）。得到的功率信号被返回（*功率谱密度 - PSD*）。假设频率分布大致保持不变，这可以增强主要分量并减少随机噪声。代价是频率分辨率的降低（见图 9.14）。

![](img/64690bba7f59195a9557466a1731119a_180_0.png)

图 9.13：计算谱功率密度的 Welch 方法原理：对每个指示的区间计算功率谱密度（*power spectral density*），然后对所有功率谱密度取平均值。如果这些区间不重叠，该方法有时也称为 *Bartlett 方法*。

```
f_welch, P_welch = signal.welch(sig, fs)
```

Python 代码：F9_1_FFT_sines.py 展示了使用三种不同方法计算图 9.1 中模拟信号的谱密度。

### 9.6 傅里叶变换、卷积与互相关

#### 9.6.1 卷积

对于短信号，可以直接使用公式 5.6 高效地计算卷积。但对于较长的信号，通过傅里叶变换来计算则要高效得多。其理论基础是 *卷积定理*：

$$F\{f * g\} = \mathcal{F}\{f\} \cdot \mathcal{F}\{g\}$$ (9.19)

其中 $\mathcal{F}$ 表示傅里叶变换，$*$ 表示卷积，$\cdot$ 表示逐点相乘。应用逆傅里叶变换 $\mathcal{F}^{-1}$，我们可以写成：

$$f * g = \mathcal{F}^{-1}\{\mathcal{F}\{f\} \cdot \mathcal{F}\{g\}\}$$ (9.20)

这是一种计算卷积的非常高效的方法。例如，对于二维图像，当核尺寸大于 $8 \times 8 - 12 \times 12$ 时（具体取决于实现类型，线性卷积还是循环卷积），基于 FFT 的卷积实现是最高效的。同时请记住，应用滤波器系数为 $\mathbf{b}$ 的 FIR 滤波器等价于与信号 $\mathbf{b}$ 进行卷积（参见第 5.2.2 节）。

![](img/64690bba7f59195a9557466a1731119a_181_0.png)

图 9.14：存在不同的方法来降低功率谱中的噪声。（来自 F9_fft_sound.py）。

#### 9.6.2 互相关

由于卷积和互相关密切相关，因此存在与公式 9.19 对应的关系，即 *相关定理*：

$$Corr(g, h) \leftrightarrow G \cdot H^*$$ (9.21)

其中 $g, h$ 是时间函数，$G, H$ 是相应的傅里叶变换，$H^*$ 是 $H$ 的复共轭。如果 $h(t)$ 是实函数，则 $H(-f) = H^*(f)$。

**注意：** 公式 9.21 中哪个信号被取共轭取决于互相关的定义——而不同的定义都在使用！

![python](python_icon) **代码：** F9_FFT_sound.py 生成了本章的大部分图表。

### 9.7 时变傅里叶变换

#### 9.7.1 加窗

傅里叶变换计算的是整个信号的频率成分。但信号的特性通常会随时间变化。在这种情况下，我们也想知道功率谱如何随时间变化。最简单的方法是每次只取一小段数据，并计算相应的功率谱。这种方法称为 *短时傅里叶变换（STFT）*。

为了从傅里叶变换中获得时间选择性信息，可以对信号应用“加窗”。图 9.15 说明了这一原理。左上图显示了我们一直使用的音频信号。左下图显示了一个窗口，它选择了该音频信号的一个短片段。右图展示了加窗是如何执行的：将底层信号与窗口相乘，以获得该窗口中心附近短时间段内的信号。计算该时间段内的谱密度，即可得到该窗口时间内的功率谱。

![](img/64690bba7f59195a9557466a1731119a_182_0.png)

对于短信号，边缘效应会显著扭曲信号的功率谱，因为我们假设信号是周期性的。使用边缘逐渐减弱的窗口可以消除这种边缘伪影，也可以用来消除信号中的偏移。图 9.16 说明了截断一个纯周期信号如何在功率谱中引入伪影（图 9.16，上图和中图）。逐渐减弱的边缘可以最小化与硬边缘相关的高频振铃伪影，这也称为“频谱泄漏”。图 9.16 下图使用了 *汉宁窗*。虽然矩形窗提供更好的频率分辨率（图 9.16，中图），但汉宁窗表现出更少的伪影。

**注意：** 加窗和频谱泄漏对工程师来说是一个非常重要的话题，对数字化信号加窗可能会导致令人惊讶的效果。在专业书籍中有更详细的讨论，例如 Smith (2007) 或 Unpingco (2014)。

#### 9.7.2 示例：人类元音

短时傅里叶变换（STFT）的一个很好的应用示例是分析听觉信号。图 9.17 显示了一个人发出元音“a - e - i - o - u”时的 STFT（这是一位德语使用者，所以元音听起来像“Charlie - Echo - India - Oscar - Zulu”，或“hut - hat - hit - hot - put”）。在大约 3、6、9、12 和 16 秒处，可以清楚地看到声带规则振动的谐波，这是元音的特征。

更多关于声音处理的信息请参见 https://github.com/thomas-haslwanter/sapy。

![](img/64690bba7f59195a9557466a1731119a_183_0.png)

图 9.16：STFT 对完美余弦波的影响。左列显示信号随时间的变化。右列显示相应的功率谱。在底行中，信号已与汉宁窗相乘。

![](img/64690bba7f59195a9557466a1731119a_183_1.png)

图 9.17：来自音频文件 .\data\vowels.wav 的德语元音“a,e,i,o,u”的频谱图。这些元音大致对应于英语单词“hut - hat - hit - hot - put”中的元音。使用命令 plt.specgram(data, NFFT=NFFT, Fs=fs, noverlap=256, cmap=cm.jet) 计算得出。

### 9.8 练习

1.  功率谱

以下命令

```
# Get the required packages
import numpy as np
import matplotlib.pyplot as plt

# Generate the data
t = np.arange(0, 10, 0.1)
x = np.sin(t)
fft_data = np.fft.fft(x)
Pxx = np.abs(fft_data)**2

# Show a few values
print(fft_data[:3])

# Plot the signal
fig, axs = plt.subplots(1,2)
axs[0].plot(t,x)
axs[0].set_xlabel('Time (s)')
axs[0].set_ylabel('sin(t)')

axs[1].plot(Pxx, '-*')
axs[1].set_xlim([-0.2, 10.2])
axs[1].set_xlabel('Points')
axs[1].set_ylabel('Power()')

plt.tight_layout()
plt.show()
```

产生以下图表和输出：

```
>>> array([ 18.65 +0.j ,  30.64 +5.65j, -31.5 -11.8j ])
```

![](img/64690bba7f59195a9557466a1731119a_184_0.png)

回答以下问题：

-   为什么功率谱有多个频率分量，尽管数据来自一个完美的正弦波？
-   为了得到只有一个频率分量的功率谱，你需要做什么？
-   为什么输出的第一个值是“实数”（18.65）？
-   我们如何解释第二和第三个傅里叶系数（30.64 +5.65j, -31.5 -11.8j）？
-   右侧面板中各个“点”对应的频率是什么？给出第二和第三个傅里叶系数的明确值。

**提示：** 参见第 9.3 节中关于时限信号的讨论，并尝试思考这对本练习中信号的影响。

2.  手动编码的傅里叶变换

对于

```
t = np.arange(0, 10, 0.1)
x = np.sin(t) + 3*np.cos(3*t)
```

根据公式 9.14 手动计算 DFT，并将其与 np.fft.fft(x) 进行比较。

3.  你的声音

在你的计算机上安装开源程序 *audacity* (https://www.audacityteam.org)，并录制你依次发出所有元音的声音。生成数据的 *频谱图*（参见图 9.17）。使用 *audacity* 剪切出一个单独的元音，并查看其功率谱。你能将其格式化，以便看到你声带的前几个谐波吗？

## 参考文献

Cooley, J. W., & Tukey, J. W. (1965). An algorithm for the machine calculation of complex Fourier series. *Mathematics of Computation*, 19(90), 297–301.

Fan, J., & Yao, Q. (2003). *Nonlinear Time Series: Nonparametric and Parametric Methods*. New York, NY: Springer.

Harris, C. M. (1998). The Fourier analysis of biological transients. *Journal of Neuroscience Methods*, 83(1), 15–34.

Heideman, M., Johnson, D., & Burrus, C. (1984). Gauss and the history of the fast fourier transform. *IEEE ASSP Magazine*. 1558–1284(4), 14–21, https://doi.org/10.1109/MASSP.1984.1162257.

Press, W., Teukolsky, S., Vetterling, W., & Flannery, S. (2007). *Numerical Recipes in C* (3rd ed.). Cambridge: Cambridge University Press.

Smith, III, J. O. (2007). *Mathematics of the Discrete Fourier Transform (DFT): With Audio Applications*. W3K Publishing.

Unpingco, J. (2014). *Python for Signal Processing*. Berlin: Springer.

## 第10章

## 求解运动方程

傅里叶变换将时域信号表示为正弦波的和，因此非常适合频率成分恒定的系统。然而，对于时变信号，例如当电灯开关被拨动时产生的电流，它就不太适用了。这类信号可以用*拉普拉斯变换*更好地表示，它不仅包含恒定幅度的正弦波，还包括指数增长和衰减的信号。

指数增长和衰减的函数也经常出现在微分方程的解中。因此，拉普拉斯变换非常适合将通常用于在时域中描述系统元件的微分方程转换到频域。由于拉普拉斯变换具有将微分方程（在时域）转换为代数方程（在频域）这一非常便捷的特性，它对于求解由微分方程描述的问题具有极大的帮助。

本章仅对系统仿真和控制的一些基本原理进行初步介绍。关于*控制系统*及其基本原理和技术的更深入描述，请参阅例如 Aström 和 Murray (2016)。

### 10.1 传递函数

#### 10.1.1 对正弦输入的响应

在初步近似中，许多系统可以用一阶微分方程来描述。这类系统被称为*线性时不变系统*（*LTI*）。（LTI系统的精确定义已在第5.2.1节给出。）线性的一个重要推论是，正弦输入总是导致相同频率的正弦输出，仅改变振荡的*幅度*和*相位*（图10.1）。

![](img/64690bba7f59195a9557466a1731119a_186_0.png)

利用欧拉公式（公式1.5），正弦振荡可以用 $e^{j\omega t}$ 表示。请注意，使用复数的唯一目的是使数学尽可能简单。如果LTI系统的输入是 $x(t) = e^{j\omega t}$，输出必须具有以下形式

$$y(t) = r \cdot e^{j\delta} \cdot e^{j\omega t} = G(j\omega) \cdot e^{j\omega t} \quad (10.1)$$

*增益* $r$ 量化了幅度的变化，$\delta$ 是系统引入的*相移*。因此，一个复数 $G(j\omega)$ 完全表征了系统对该频率正弦输入的影响。$G(j\omega)$ 因此被称为系统的“*传递函数*”（另见图5.2）。

![](img/64690bba7f59195a9557466a1731119a_187_0.png)

#### 10.1.2 叠加原理

所有线性系统都遵循叠加原理。（另见第5.2.1节，其中讨论了离散系统的线性和时不变性。）线性系统是由线性方程描述的系统。$y = kx$ 是线性的（$k$ 是常数）。$y = \sin(x)$、$y = x^2$、$y = \log(x)$ 显然不是。即使是 $y = x + k$ 也不是线性的，叠加原理的一个推论是，输入（$x$）加倍应导致输出（$y$）加倍，而对于 $y = x + k$ 这并不成立。微分方程

$$a \frac{d^2x}{dt^2} + b \frac{dx}{dt} + cx = y$$

是线性的。

$$a \frac{d^2x}{dt^2} + b \frac{dx}{dt}x + cx^2 = y$$

不是线性的，原因有两点，我希望是显而易见的。

如果输入 $x(t)$ 可以分解为正弦波的和，那么线性系统的传递函数可以快速给出每个正弦波或*谐波*的增益和相位。这将给出所有的输出正弦波，我们所要做的就是将它们全部相加，“瞧！”我们就得到了所需的输出。

这在图10.2中进行了说明。输入 $x(t)$（方波仅用于说明）在左侧使用傅里叶变换分解为许多谐波的和，以找到它们的幅度。（对于离散的、时间有限的系统，得到的频率是 $\omega_0$ 的倍数。）每个谐波都通过 $G(j\omega)$。$G(j\omega)$ 具有依赖于频率的增益和相移。得到的正弦波 $G(jn\omega_0)e^{jn\omega_0t}$ 然后可以在右侧全部相加，产生右下角所示的最终期望输出。

图10.2说明了所有变换（包括拉普拉斯变换）的基本方法，因此理解这个概念（即使不是细节）很重要。换句话说，$x(t)$ 通过变换从时域进入频域。在那里，系统的传递函数作用于频率分量，产生仍在频域中的输出分量。逆变换将这些分量组合起来，并将结果转换回时域，这正是我们想要得到答案的地方。显然，没有线性和叠加原理，这是无法做到的。

### 10.2 拉普拉斯变换

在机械系统（或一般的微分方程）的仿真中，从时域到频域的转换通常使用*拉普拉斯变换*进行。

给定任何时间过程 x(t)，其拉普拉斯变换 X(s) 为

$$X(s) = \int_{0}^{\infty} x(t) \cdot e^{-st} dt \quad (10.2)$$

*拉普拉斯逆变换*由以下复积分给出，该积分有多种名称，如*Bromwich积分*或*Fourier-Mellin积分*：

$$x(t) = \frac{1}{2\pi j} \lim_{T \to \infty} \int_{\gamma - jT}^{\gamma + jT} e^{st} X(s) ds \quad (10.3)$$

其中 $\gamma$ 是一个实数，使得积分路径位于 $X(s)$ 的收敛域内。（这听起来有点令人生畏；但在实践中，你通常不必担心这些细节。）“s”有时被称为*复频率*。

$e^{st}$ 被限制为 $e^{j\omega t}$。但这并非必要，我们可以让 $s$ 完全复数化，即 $s = \sigma + j\omega$。这极大地扩展了 $e^{st}$ 可以表示的函数类型。

![](img/64690bba7f59195a9557466a1731119a_189_0.png)

图10.3是s平面的视图，包含其实轴（$\sigma$）和虚轴（$j\omega$）。它显示了 $e^{st}$ 所表示的各种波形。在点1，$\omega = 0$ 且 $-\sigma$ 为负，所以 $e^{st} = e^{-\sigma t}$，这是一个简单的衰减指数，如图所示。在点2和3（我们必须始终考虑复数点对，回想公式9.3，需要一个 $e^{j\omega t}$ 和一个 $e^{-j\omega t}$ 才能得到实数的 $\sin(\omega t)$ 或 $\cos(\omega t)$），我们有 $-\sigma < 0$ 且 $\omega \neq 0$，所以 $e^{-\sigma t}e^{j\omega t}$ 是一个阻尼正弦波，如图所示。在点4和5，$\sigma = 0$，所以我们回到简单的正弦波。在点6和7，$\sigma > 0$，所以指数是增长的振荡。在点8，$\sigma > 0$，$\omega = 0$，所以我们有一个简单的增长指数。

因此，公式10.3表明 $x(t)$ 是通过将图10.3所示形式的无限多个无穷小波形相加而构成的，而 $X(s)$ 告诉你在s平面上的每个点需要多少这样的波形。这个加权因子由变换（公式10.2）给出。就图10.2而言，$x(t)$ 被分解为图10.3所示的无限多个波形，每个波形由复数 $X(s)$ 加权。然后它们通过传递函数 $G$，现在 $G$ 不再是 $G(j\omega)$（仅对正弦波定义），而是对整个复平面定义的 $G(s)$。$X(s)G(s)$ 的结果告诉你输出中在s平面上每个点包含的 $e^{st}$ 的量。对 $X(s)G(s)$ 使用（10.3）将我们带回时域并给出输出。

拉普拉斯变换的一个非常重要的方面是

$$\frac{dx(t)}{dt} \xrightarrow{LaplaceTransform} s \cdot X(s) - x(0)$$

用数学符号表示：

$$\mathcal{L}\left[\frac{dx(t)}{dt}\right] = s\mathcal{L}[x(t)] - x(0)$$

频率），从而允许我们在频域中轻松求解微分方程。

#### 10.2.1 并联系统

作为一个例子，考虑肌肉产生的力与其神经支配的关系。这种系统的输入是相应运动神经对肌肉的神经支配，输出是肌肉力。这种系统在初步近似中可以表示为*粘弹性*元件。在这些系统中，我们关注的是力、位移及其变化率（速度）。

为了仿真这样的系统，让我们从弹性元件开始（图10.4）。

![](img/64690bba7f59195a9557466a1731119a_190_0.png)

*胡克定律*指出

$$f(t) = k * x(t)$$

其中 $f$ 是力，$k$ 是弹簧常数。

肌肉粘度引起的阻尼（类似于汽车悬架系统中的减震器，或皮下注射器中的摩擦力）取决于肌肉长度的变化率。这种元件有时被称为“阻尼器”（图10.5）。

![](img/64690bba7f59195a9557466a1731119a_190_1.png)

阻尼器的关系是

$$f(t) = r * \frac{dx}{dt} \xrightarrow{\mathcal{L}} r * s * X(s)$$

其中 $X(s)$ 表示 $x(t)$ 的拉普拉斯变换。也就是说，恒定的力导致元件以恒定的速度改变其长度。摩擦系数 $r$ 表征了粘度。

组合在一起，这种组合有时被称为*Voigt元件*、*低通滤波器*或*一阶滞后*，是肌肉模型的一个很好的初步近似（图10.6）。作用在质量上的力 $F$ 在两个元件之间分配，并且——由于两个元件是并联排列的——总力为 $F = F_k + F_r$，或

$$F(s) = (k + r * s) X(s)$$

#### 10.2.2 串联系统

如果两个传递函数 $G(s)$ 和 $H(s)$ 处于级联状态，组合后的传递函数就是它们的乘积

$$Y = H * G * X.$$

由于我们只处理线性系统，因此顺序可以颠倒：$G * H = H * G$。

对于图形表示，例如下面的波特图，绘制传递增益的对数可能更方便，因为组合函数的对数就是各个对数的和（图 10.8）：

![](img/64690bba7f59195a9557466a1731119a_192_0.png)

图 10.8：两个传递函数 G 和 H 的串联组合。

$\log(G * H) = \log(G) + \log(H)$ (10.13)

#### 10.2.3 反馈系统

通过描述各个元件的频率特性，拉普拉斯变换是模拟复杂系统的强大工具。此类模拟通常从指定所涉及的组件及其相互连接开始。

![](img/64690bba7f59195a9557466a1731119a_192_1.png)

图 10.9：**描述人类运动控制的系统** 虚线表示前馈控制路径，灰线表示反馈控制路径。同时构成两部分的元件以实心黑线显示。上面建模为阻尼振荡器的“肌肉骨骼系统”用阴影表示。

例如，对于人类运动控制，基本元件可以用图 10.9 中的方案来概括。如果运动代表例如眼球运动，则在皮层选择期望的目标位置（*计划运动*），并通过激活脑干中的动眼神经元来启动运动（*前馈控制器*）。从那里，眼外肌（肌肉骨骼系统）被激活，将眼睛（运动）移向目标。视觉系统（传感器）提供反馈（反馈控制器），指示是否已到达目标，或者肌肉的前馈控制是否需要调整（感觉信号）。

然后可以单独模拟该控制回路的各个元件，并且线性时不变系统通常构成一个良好的初步近似。例如，该控制回路中的肌肉可以初步近似建模为上述粘弹性元件。

为了展示如何使用 Python 模拟此类系统，我们展示了两个简单示例的 Python 实现。图 10.10 的上图是一个前馈系统的示例，相应的 Python 实现在下面的第 10.3.1 节中介绍。下图显示了一个负反馈系统，Python 实现在第 10.3.2 节中。

![](img/64690bba7f59195a9557466a1731119a_193_0.png)

图 10.10：**上图：前馈控制** 一个简单的一阶滞后，时间常数为 5 秒。s 是复频率。**下图：反馈控制** 反馈控制改变了控制系统的静态和动态特性。这里是一个增益为 k 的负反馈。

### 10.3 仿真实现

LTI 系统可以用不同的格式表示。这里我们只讨论*传递函数*。这种格式也受 `scipy.signal` 支持。然而，此类系统也可以用*状态空间*或*频率响应数据*形式表示。为了处理这些视图、进行不同视图之间的转换以及显著增强功能，可以使用 Python 包 `control`（[https://python-control.readthedocs.io](https://python-control.readthedocs.io)）。`control` 实现了反馈控制系统分析和设计的基本操作。

有关控制系统不同表示形式以及控制系统的一般信息，请参见 Aström 和 Murray (2016)。

#### 10.3.1 传递函数的仿真

对于 LTI 系统，输入和输出在频域中具有简单的关系：

$$Y(s) = G(s) * X(s)$$

其中传递函数 G(s) 可以用代数函数表示

$$G(s) = \frac{num(s)}{den(s)} = \frac{n_0 * s^0 + n_1 * s^1 + n_2 * s^2 + ...}{d_0 * s^0 + d_1 * s^1 + d_2 * s^2 + ...}$$

换句话说，指定包含分子和分母系数的向量 **n** 和 **d**，就唯一地表征了传递函数。这种表示法可以被计算工具用来模拟系统对给定输入的响应。

例如，时间常数为 5 秒的低通滤波器（图 10.10，上图）的响应具有以下传递函数

$$G(s) = \frac{1}{5 * s + 1}$$

并且可以用 `scipy.signal` 模拟响应：

```python
from scipy import signal

# Define the transfer function
num = [1]
den = [tau, 1]
my_system = signal.lti(num, den)

# Simulate the feed forward response
in_signal = ...
t_out, out_signal, x_out = signal.lsim(my_system, in_signal, time)
```

代码：`F12_19_feedback.py` 包含了模拟前馈和反馈系统（图 10.10）对力阶跃响应的完整代码。结果显示在图 10.11 中。

#### 10.3.2 反馈的仿真

反馈的实现可以使用 `control` 包来完成。但是，应注意语法与 `scipy.signal` 中使用的语法有些不同。

下面的代码示例展示了如何使用 `control` 来实现图 10.10 下图所示的负反馈回路。

```python
import control

# First, define the feed forward transfer function
sys = control.TransferFunction(num, den)

# Simulate the response of the feed forward system
t_ff, out_ff = control.forced_response(sys, T=time, U=in_signal)

# Then define a feedback-loop, with gain fb_gain
sys_total = control.feedback(sys, fb_gain)
print(sys_total)    # 1 / (tau*s + (1+fb_gain))

# Simulate the response of the feedback system
t_fb, out_fb = control.forced_response(sys_total, T=time, U=in_signal)
```

### 10.4 波特图

当我们绘制时间常数为 5 秒的一阶滞后传递函数以描述系统行为时，我们得到（图 10.12）。

在 1930 年代，Hendrik Wade Bode 决定在双对数图上绘制增益。这样做可以拉伸 $\omega$ 轴的低频部分，从而更清晰地观察系统的频率行为（图 10.13）。在 Python 中，这可以通过以下方式完成

```python
import matplotlib.pyplot as plt
from scipy import signal

tau = 5    # [s]
sys = signal.lti([1], [tau, 1])
w, mag, phase = signal.bode(sys)

fig, axs = plt.subplots(2, 1, sharex=True)
axs[0].semilogx(w, mag)    # Bode magnitude plot
axs[0].set_ylabel('Gain [dB]')

axs[1].semilogx(w, phase)  # Bode phase plot
axs[1].set_ylabel('Phase [deg]')
axs[1].set_xlabel('Freq [rad/s]')
axs[1].set_yticks([-90, -45, 0])
plt.grid(True)

plt.show()
```

# 第 10 章 求解运动方程

![](img/64690bba7f59195a9557466a1731119a_195_0.png)

图 10.11：图 10.10 上图所示的前馈系统，以及具有简单负反馈（增益 $k=2$）的相应系统（图 10.10 下图）的仿真结果。负反馈的效果是减少系统的动态响应时间（即系统反应更快），但它也降低了静态增益。

![](img/64690bba7f59195a9557466a1731119a_195_1.png)

图 10.12：随着频率 $\omega = 2\pi f$ 增加，增益下降，趋近于零，相位滞后增加到 90 度。（来自 F10\_bode.py）。

# 阻尼振荡器

下一个层次的现实性（或复杂性）是添加*质量 m*（图 10.7）。与 Voigt 元件相比，我们现在还必须包括惯性力 $f = m \frac{d^2x}{dt^2}$

![](img/64690bba7f59195a9557466a1731119a_191_1.png)

图 10.7：一个阻尼机械振荡器，受力 F 作用。

在这种情况下，描述质量运动的微分方程由下式给出

$$m * \frac{d^2x}{dt^2} + r * \frac{dx}{dt} + k * x = f(t)$$

应用拉普拉斯变换得到代数方程

$$m * s^2 * X(s) + r * s * X(s) + k * X(s) = F(s).$$

将输出除以输入，我们得到阻尼振荡器的传递函数

$$\frac{X}{F} = \frac{1}{m * s^2 + r * s + k}$$

如果我们将 F 视为输入，X 视为输出，则传递函数 $G$ 为

$$\frac{X(s)}{F(s)} = G(s) = \frac{1}{s * r + k} = \frac{1/k}{s * r/k + 1} = \frac{1/k}{s * \tau + 1}$$

其中 $\tau = r/k$ 是系统时间常数。

![](img/64690bba7f59195a9557466a1731119a_191_0.png)

图 10.6：弹簧和阻尼器的并联组合。

### 10.5 离散系统与连续系统

本节总结了离散线性系统最重要的方面。

#### 10.5.1 拉普拉斯变换与傅里叶变换

如公式 10.2 所述，信号 $f(t)$ 的拉普拉斯变换定义为

$$X(s) = \int_{0}^{\infty} x(t) \cdot e^{-st} dt \quad (10.14)$$

其中 $t$ 是实数，$s = \sigma + j\omega$ 是复数。

当沿 $\sigma = 0$ 求值时，即沿 $s = j\omega$ 轴，拉普拉斯变换简化为

$$X(j\omega) = \int_{0}^{\infty} x(t)e^{-j\omega t}dt.$$

除了变换的下限不同，这对应于傅里叶变换（见公式 9.1）。傅里叶变换通常定义为从 $-\infty$ 开始，但对于因果信号（即 $t \leq 0$ 时 $x(t) = 0$），两者没有区别。换句话说，傅里叶变换是通过在 s 平面的复轴（$j\omega$）上对拉普拉斯变换求值得到的。

#### 10.5.2 Z 变换

拉普拉斯变换用于连续系统，而 $z$ 变换用于离散系统：

$$X_d(z) = \sum_{n=0}^{\infty} x_d(nT)z^{-n}.$$

定义

$$z = e^{sT},$$

则 $z$ 变换与采样连续时间信号的拉普拉斯变换成正比：

$$X_d(e^{sT}) = \sum_{n=0}^{\infty} x_d(nT)e^{snT}.$$

##### 移位定理

时域中延迟 $\Delta$ 个采样点对应于频域中乘以 $z^{-\Delta}$：

$$x(n - \Delta) \leftrightarrow z^{-\Delta}X(z), \Delta \geq 0.$$

这解释了图 5.5 和 5.7 中 FIR 和 IIR 滤波器表示中使用 $z^{-1}$ 的原因。

##### 卷积定理

对于任意两个信号 $x$ 和 $y$，时域中的卷积对应于 $z$ 域中的乘法：

$$x(t_i) * y(t_i) \leftrightarrow X(z) \cdot Y(z)$$

#### 10.5.3 传递函数与脉冲响应

用 $h(n)$ 表示离散系统的脉冲响应，定义线性时不变系统的传递函数 $H(z)$ 等于脉冲响应 $h(n)$ 的 $z$ 变换：

$$H(z) = \frac{Y(z)}{X(z)}$$

##### 差分方程的 Z 变换

如公式 5.12 所述，IIR 滤波器的一般差分方程为

$$\sum_{j=0}^{m} a_j * y(n - j) = \sum_{i=0}^{k} b_i * x(n - i)$$

对两边取 $z$ 变换，并利用移位定理（见上文）可得

$$H(z) = \frac{Y(z)}{X(z)} = \frac{b_0 + b_1 z^{-1} + ... + b_M z^{-M}}{1 + a_1 z^{-1} + ... + a_N z^{-N}} \equiv \frac{B(z)}{A(z)}$$

### 10.6 练习

1.  **机械系统** 人体肌肉的力响应（作为神经支配的函数）可以用“伏伊特元件”建模，即一个弹簧和一个阻尼器并联排列（上图）。

    ![](img/64690bba7f59195a9557466a1731119a_198_0.png)

    - 当弹簧和阻尼器并联排列（伏伊特元件，上图）时，传递函数是什么？
    - 当弹簧和阻尼器串联排列（中图）时，传递函数是什么？
    - 当两个伏伊特元件串联连接（下图）时，传递函数是什么？
    - 使用 k = 1 N m⁻¹ 和 r = 2 N s m⁻¹ 的值，模拟这三种配置对 5 N 突然力阶跃的响应。

## 参考文献

Aström, K. J., & Murray, R. M. (2016). *反馈系统：科学家与工程师导论*（第 2 版）。普林斯顿：普林斯顿大学出版社。

Robinson, D. (1994). *生物医学工程反馈控制系统*。讲义。巴尔的摩：约翰霍普金斯大学。

# 第 11 章

## 机器学习

虽然本书旨在作为信号分析的入门，但若不在最后一章展示 Python 中*机器学习 (ML)* 的强大功能，本书就不算完整。使用 ML 进行信号分析与前面章节介绍的方法有本质不同。使用 ML 时，首先向分析程序提供数据（这些数据可能已被标记），然后程序尝试寻找这些数据中的模式。这被称为“训练”ML 程序。然后，这个“训练好”的程序用于预测新数据的类别归属或数值（“预测”）。许多软件包促进了 Python 中的 ML，例如 *scikit-learn*、*Theano*、*TensorFlow*、*Keras* 和 *PyTorch*。接下来，我将使用 *scikit-learn* (https://scikit-learn.org) 介绍两个小例子。*scikit-learn* 是最流行的经典 ML 算法库之一。它支持大多数监督和无监督学习算法。它也可用于数据挖掘和数据分析，这使其成为 ML 初学者的绝佳工具。

虽然 ML 为熟练用户提供了巨大的能力，但掌握它不应被低估。正确应用 ML 需要大量的知识和经验。Müller 和 Guido (2016) 对该领域提供了极好的入门介绍，更高级的信息可以在 Géron (2017) 中找到。

这里我想介绍两个*监督机器学习*的例子。在监督学习中，程序首先接收一些特征明确的数据点。从这些数据中，它试图找到表征数据的规则。对于*分类*，数据点包含每个项目的属性信息以及相应的*类别*。一旦程序经过训练，就可以将其应用于未知项目，并确定这些新项目属于哪个类别。在*回归*任务中，程序接收已知的输入值和相应的输出值。从这些数据中，它试图提取输入和输出数据之间的关系，然后可以将此关系应用于新的输入值。

### 11.1 示例 1：预测类别

一组 ML 应用涉及将对象分配给一组类别中的一个。一个例子是电子邮件的垃圾邮件过滤器，它将传入的邮件分类为“正常”或“垃圾邮件”。此类任务称为“分类任务”。另一个例子是根据测量的植物属性对花卉进行分类。一旦算法用已知样本训练完成，就可以使用新植物的测量值对该植物进行分类。或者另一个例子是运动记录：首先将多个标记的运动记录（例如，坐着、走路和跑步的运动）提供给计算机程序以训练算法。之后，该算法可用于分类新的、未标记的记录（图 11.1）。

清单 11.1 中的示例展示了一个常见的教科书示例，即根据测量的花瓣属性预测花卉物种。

```
清单 11.1: classification.py

""" 用于“鸢尾花”数据集的简单分类模型 """

# 导入标准包 ...
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# ... 以及从 scikit-learn 所需的数据和函数
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

# 加载数据
iris_dataset = load_iris()

# 显示杂项数据信息
print(f'iris_dataset 的键: {iris_dataset.keys()}')
print(iris_dataset['DESCR'])
print(f"目标名称: {iris_dataset['target_names']}")
print(f"特征名称: {iris_dataset['feature_names']}")
print(f"数据形状: {iris_dataset['data'].shape}")
print(f"数据的前 5 行:\n {iris_dataset['data'][:5]}")

# 将数据拆分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(iris_dataset['data'],
    iris_dataset['target'], random_state=0)

# 定义并训练网络
knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X_train, y_train)

# 显示其准确度
print(f'测试集得分: {knn.score(X_test, y_test):.2f}')

# 绘制数据 -------------------------------
# 首先将数据放入 pandas DataFrame，并按“物种”分组
plot_data = np.column_stack( (X_train, y_train) )
df = pd.DataFrame(data=plot_data,
                  columns=['属性_1', '属性_2', '属性_3', '属性_4', '物种'])
groups = df.groupby('物种')

# 绘制各组
fig, axs = plt.subplots(1,2)
for name, group in groups:
    axs[0].plot(group.属性_1, group.属性_2, 'o')
    axs[1].plot(group.属性_3, group.属性_4, 'o')

axs[0].set_xlabel('属性 1')
axs[0].set_ylabel('属性 2')
axs[1].set_xlabel('属性 3')
axs[1].set_ylabel('属性 4')

# 取一个任意的新样本，并绘制它
new_sample = np.array([[7, 3.5, 6, 2]])
axs[0].plot(*new_sample[0,:2], 'r+', ms=18)
axs[1].plot(*new_sample[0,-2:], 'r+', ms=18)

axs[1].legend( list(iris_dataset['target_names']) + ['预测'],
               loc='upper left')

# 对其进行分类，并显示结果
```

### 11.2 示例2：预测一个值

另一类机器学习任务处理的是不同参数之间关系的定量预测。这类任务被称为“回归任务”。回归任务中的输入参数有时被称为*外生变量*或*回归量*。基于这些，回归分析试图确定最可能的对应输出变量，有时也称为*预测变量*、*内生变量*或*回归子*。在此过程中，我们可以对轨迹的形状做出假设，例如，我们可以假设这种关系是线性的。在下面给出的例子中，我们*没有*将拟合限制为多项式或已知函数（如指数衰减），而是简单地假设回归量与预测变量之间存在平滑的关系（图11.2）。为了说明比较不同模型是多么容易，我们将一种称为“支持向量回归”的拟合技术与一种基于“核岭回归”的模型拟合进行比较。（如果你不理解这些模型*如何*工作，请不要担心，因为我们只想演示使用*scikit-learn*执行此类任务是多么容易。关于底层算法的详细信息，可以参考Müller和Guido（2016）以及Géron（2017）的著作。）

由于我们不知道这两种模型中每种的最佳参数是什么，我们更进一步，使用`GridSearchCV`命令在指定的参数值网格上进行参数搜索：

**第1-39行** 标题，以及导入所需包

**第41-50行** 生成一个带噪声的虚拟曲线，我们希望用平滑模型对其进行拟合

**第54-60行** 在这里，我们定义要测试*支持向量回归*（*SVR*）和*KernelRidge*模型，并为每种模型指定要搜索的参数网格。

**第62-63行** 同样，拟合每个模型只需要一行代码！

**第65-66行** 类似地，为新数据找到最可能的值也只需要一行代码。

**第68-88行** 绘制并保存结果。

```
代码清单 11.2: regression.py

1 """
2 ==========================================
3 核岭回归与SVR的比较
4 ==========================================
5
6 核岭回归（KRR）和SVR都通过运用核技巧来学习一个非线性函数，即，它们在由各自核诱导的空间中学习一个线性函数，该函数对应于原始空间中的一个非线性函数。它们在损失函数上有所不同（岭损失与epsilon-不敏感损失）。与SVR相比，拟合KRR可以通过闭式解完成，并且对于中等规模的数据集通常更快。另一方面，学习到的模型是非稀疏的，因此在预测时比SVR慢。
7
8 本示例在一个人工数据集上说明了这两种方法，该数据集由一个正弦目标函数和在每第五个数据点上添加的强噪声组成。第一幅图比较了当KRR和SVR的复杂度/正则化以及RBF核的带宽都通过网格搜索进行优化时，所学习到的模型。学习到的函数非常相似；然而，拟合KRR大约比拟合SVR快七倍（两者都使用网格搜索）。但是，预测100000个目标值时，SVR比KRR快了三倍多，因为它学习到了一个稀疏模型，仅使用了大约100个训练数据点中的1/3作为支持向量。
9
10 """
11
12 # 作者：原始代码由Jan Hendrik Metzen <jhm@informatik.uni-bremen.de>提供；
13 #          代码元素由Thomas Haslwanter提取
14 # 许可证：BSD 3条款
15
16 # 导入所需包
17 import numpy as np
18 import time
19
20 from sklearn.svm import SVR
21 from sklearn.model_selection import GridSearchCV
22 from sklearn.kernel_ridge import KernelRidge
23 import matplotlib.pyplot as plt
24
25 # ####################################################################################################
26 # 生成样本数据
27 rng = np.random.RandomState(0)
28 X = 5 * rng.rand(10000, 1)
29 y = (np.sin(2*X)**2/X).ravel()
30
31 # 向目标添加噪声
32 y[::5] += 3 * (0.5 - rng.rand(X.shape[0] // 5))
33
34 X_plot = np.linspace(0, 5, 100000)[:, None]
35
36 # #####################################################################
37 # 拟合回归模型
38 train_size = 100
39 svr = GridSearchCV(SVR(kernel='rbf', gamma=0.1), cv=5,
40                    param_grid={"C": [1e0, 1e1, 1e2, 1e3],
41                                "gamma": np.logspace(-2, 2, 5)})
42
43 kr = GridSearchCV(KernelRidge(kernel='rbf', gamma=0.1), cv=5,
44                   param_grid={"alpha": [1e0, 0.1, 1e-2, 1e-3],
45                               "gamma": np.logspace(-2, 2, 5)})
46
47 svr.fit(X[:train_size], y[:train_size])
48 kr.fit(X[:train_size], y[:train_size])
49
50 y_svr = svr.predict(X_plot)
51 y_kr = kr.predict(X_plot)
52
53 # #####################################################################
54 # 查看结果
55 sv_ind = svr.best_estimator_.support_
56 plt.scatter(X[:200], y[:200], c='C0', label='data', zorder=1)
57 plt.plot(X_plot, y_kr, c='C0', label='KRR')
58
59 plt.scatter(X[sv_ind], y[sv_ind], c='C1', s=50, label='SVR support vectors',
60             zorder=2 )
61 plt.plot(X_plot, y_svr, c='C1', label='SVR ')
62
63 plt.xlabel('Regressor')
64 plt.ylabel('Predicted Variable')
65 plt.title('SVR versus Kernel Ridge')
66 plt.legend()
67
68 # 使用我的默认格式保存到输出文件
69 out_file = 'fit_regression.jpg'
70 plt.savefig(out_file, dpi=200, quality=90)
71 print(f'Image saved to {out_file}')
72
73 plt.show()
```

**第3-22行** 导入所需包，加载数据，并显示一些数据特征。

**第25行** 有趣的部分从这里开始。我们想用可用的数据做两件事：i) 训练我们的模型，ii) 测试它的表现如何（否则，我们将不知道我们的方法是成功还是失败！）。由于我们必须为这两个任务使用独立的样本，因此使用`train_test_split`命令将可用数据随机分成两个相应的组。

**第28行** scikit-learn包含一系列用于数据分类的模型：*支持向量机*、*随机森林模型*、*最近邻模型*等。这里我们选择`KNeighborsClassifier`，并指定要考虑的邻居数量为`n_neighbors=3`。这意味着当需要对一个新点进行分类时，从训练数据集中选择3个最近的邻居，并*预测*新点与这些邻居中的大多数具有相同的类型。

**第29行** 训练模型只需要这一行代码！！！

**第32行** 为了测试模型的准确性，对所有测试数据进行分类，并将预测的类别与实际的类别进行比较。显示得到的`score`。

![](img/64690bba7f59195a9557466a1731119a_201_0.png)

图11.1：训练集（彩色点）的属性，以及新样本（红色十字）的分类（来自代码清单11.1）

scikit-learn的美妙之处在于它使用了非常一致的命名方案。因此，如果我们想测试不同的机器学习模型，我们只需要更改一行代码，即第28行！这使得评估和比较不同模型变得极其简单。定义模型的选项使得针对手头的任务对模型进行微调成为可能。

```
61 classified = knn.predict(new_sample)
62 plt.text(3, 0.1, f"Predicted: {iris_dataset['target_names'][classified]}")
63
64 plt.tight_layout()
65
66 # 使用我的默认格式保存到输出文件
67 out_file = 'ml_classified.jpg'
68 plt.savefig(out_file, dpi=200, quality=90)
69 print(f'Image saved to {out_file}')
70
71 plt.show()
```

![](img/64690bba7f59195a9557466a1731119a_203_0.png)

图11.2：使用两种不同类型的模型（支持向量回归和核岭回归）将平滑曲线拟合到一组未知的带噪声数据。（来自代码清单11.2）

## 参考文献

Géron, A. (2017). *Hands-On Machine Learning with Scikit-Learn and TensorFlow*. O’Reilly.

Müller, A., & Guido, S. (2016). *Introduction to Machine Learning with Python*. O’Reilly.

## 第12章

## 实用编程工具

为圆满结束本书，本章包含如何提升编程技能的信息。它将帮助你从投入编程的时间中获得最大价值，并确保你的程序能够被复用和后续调整。

### 12.1 调试器

*调试器*是一种工具，它允许你在程序中的选定位置或发生错误时中断程序执行。这对于查找错误和解决问题非常有帮助。但另一方面，为了*运行调试器*，需要加载额外的文件，而不仅仅是*执行代码*。请注意区分这两种模式，因为调试模式可能会显著变慢。

> **提示：** 花时间去了解你所使用的集成开发环境（IDE）中的调试器。这将在你后续开发程序时节省大量时间。

### 12.2 使用 *git* 进行代码版本控制

#### 12.2.1 概述

计算机程序很少在第一次尝试时就完美无缺。通常，它们是通过迭代开发，逐步消除已知错误来完成的。*版本控制*程序（如 *git*），也称为*修订控制*程序，允许仅跟踪修改，并存储开发中程序的先前版本。如果最新的更改导致了新问题，可以轻松地将其与早期版本进行比较，并将程序恢复到先前的状态。

如果你正在开发计算机软件，我强烈建议使用 *git*。它可以在本地使用，开销很小。它也可以用于维护和管理程序的远程备份副本。虽然 *git* 的真正威力在于其协作功能，但我个人对其用于数据和软件管理非常满意。*git* 的介绍超出了本书的范围，但可以在 [https://git-scm.com/](https://git-scm.com/) 找到非常好的指导。简短而简单的入门说明——有多种语言版本——可以在 [http://rogerdudler.github.io/git-guide/](http://rogerdudler.github.io/git-guide/) 找到。

一个可能引起混淆的地方是“git”和“github”的区别：

**git** 是一个版本控制程序，已很好地集成在大多数 Python IDE 中。

**github** 是一个网站（[https://github.com/](https://github.com/)），常用于共享代码，现在归微软所有。它是大多数开源 Python 包源代码托管的地方。虽然也可以从那里下载源代码，但使用 *git* 来完成此任务更高效。

在 Windows 下，*tortoisegit* (https://tortoisegit.org/) 为 *git* 提供了一个非常有用的 Windows 外壳界面。（注意 *git* 和 *tortoisegit* 需要分别安装！）对于其他操作系统，或者在 Windows 下需要更多功能时，*smartgit* 是一个不错的选择 (https://www.syntevo.com/smartgit/)。虽然它是一个商业产品，但对学术和非商业用途是免费的。

#### 12.2.2 安装与界面

*git* 可以从 https://git-scm.com/ 免费下载。那里也有非常好的文档，以及帮助你开始使用 *git* 的资源。安装后，可以通过不同方式运行：

- 可以从图形用户界面（GUI）运行。存在众多 GUI（参见 https://git-scm.com/downloads/guis）。请注意，*git* 必须与 GUI 界面分开安装。
- 可以从命令行运行。如果你使用标准命令行工具，首先需要确保 `git.exe` 是系统路径的一部分。
- *git for windows* https://gitforwindows.org/ 也附带一个 *git Bash*，它提供了一个 Bash 仿真环境，用于从命令行运行 *git*。Unix 和 Linux 用户应该会感到非常熟悉，因为 Bash 仿真环境的行为与 Linux 和 Unix 环境中的 *git* 命令完全一样。

#### 12.2.3 示例

##### TortoiseGit

要在 *tortoisegit* 中从 *github* 克隆一个仓库（例如 https://github.com/thomas-haslwanter/sapy.git）到你的计算机，你只需右键单击要安装仓库的文件夹，选择 `Git Clone...`，然后输入仓库名称——整个仓库就会被克隆到那里。完成！

##### 命令行

你可以 (i) 启动一个新的 git 仓库，(ii) 将文件 `test.txt` 添加到此仓库，以及 (iii) 使用以下命令序列提交此文件：

```
git init
git add test.txt
git commit -a -m "This is the first commit"
```

`git commit` 的选项指定了“提交所有已暂存的文件”（`-a`），并附带消息“This is the first commit”（`-m 'This is the first commit'`）。
克隆现有仓库甚至更简单：例如，要获取与本书配套的仓库副本，只需转到你想要放置它的目录并输入

```
git clone https://github.com/thomas-haslwanter/sapy.git
```

### 12.3 测试工具

测试可以说是专业编码中最被低估的方面。但对于生成可信赖的程序来说，测试是不可或缺的。可以使用不同的框架来测试源代码。一个常用的框架是*基于函数的单元测试*，简称“unittests”。基于函数的测试遵循 *xUnit* 测试哲学。单元测试的一个优点是它们已经包含在基础 Python 包中（[https://docs.python.org/3/library/unittest.html](https://docs.python.org/3/library/unittest.html)）。

另一个流行的框架是 *nose*（[https://nose.readthedocs.io/](https://nose.readthedocs.io/)），它扩展了单元测试。但也许在 Python 中开始测试最简单的方法是使用 *pytest*（[https://pytest.org](https://pytest.org)）。值得注意的是，*unittests* 和 *nose* 测试套件也可以由 *pytest* 运行。*pytest* 框架使得编写小型测试变得容易，同时也能扩展以支持应用程序和库的复杂功能测试。

为了展示测试背后的原理，让我在文件 test_sample.py 中给出一个非常简单的测试示例：

```
# content of test_sample.py
def inc(x):
    """The function to be tested. Increments inputs by 1."""
    return x + 1

def test_answer():
    """The test to check that the function 'inc' provides the correct result."""
    assert inc(4) == 5
```

包含函数和测试的代码也可以分成两个单独的文件。为了演示编码错误的影响，我生成第二个文件 functions.py，包含

```
def inc(x):
    """Increments inputs by 1. Is correct."""
    return x + 1

def dec(x):
    """Is supposed to decrement inputs by 1. Contains a mistake."""
    return x - 2
```

以及第三个名为 test_function.py 的文件，它测试 functions.py 中的函数，内容如下：

```
import functions as fcn

def test_inc():
    """The test to check that the function 'inc' provides the correct result."""
    assert fcn.inc(4)==5

def test_dec():
    """The test to check that the function 'dec' provides the correct result."""
    assert fcn.dec(4)==3
```

将这三个文件（test_sample.py, functions.py, test_functions.py）放在一个文件夹中，我们可以在命令行终端中打开该文件夹并简单地输入 pytest。在我的计算机上，这会产生以下结果：

```
============================= test session starts ==============================
platform win32 -- Python 3.7.6, pytest-5.3.2, py-1.8.0, pluggy-0.13.1
rootdir: D:\Users\thomas\Data\CloudStation\Books\sapy\testing
plugins: hypothesis-4.53.3
collected 3 items

test_functions.py .F                                                     [ 66%]
test_sample.py .                                                         [100%]

============================== FAILURES ========================================
________________________________ test_dec ______________________________________
def test_dec():
    """The test to check that the function 'dec' provides the correct result."""
    >       assert fcn.dec(4)==3
    E       assert 2 == 3
    E        +  where 2 = <function dec at 0x000001A2881E04C8>(4)
    E        +    where <function dec at 0x000001A2881E04C8> = fcn.dec

test_functions.py:13: AssertionError
===================== 1 failed, 2 passed in 0.06s =====================
```

pytest 会遍历文件夹中的所有文件，尝试根据文件名识别要测试的文件，并运行相应的测试。测试名称后输出中的“.”数量表示该模块中有多少测试成功运行（test_functions.py 中有一个成功的测试，test_sample.py 中有一个）。而“F”表示失败的测试（test_functions.py 中有一个）。最后的消息 1 failed, 2 passed 总结了测试结果。

### 12.4 图形用户界面（GUI）

许多应用程序如果提供 GUI，对用户来说会变得更容易访问。原因有两个：(1) 许多人害怕命令行，简单的原因是他们不知道 (a) 如何获取帮助，以及 (b) 接下来该输入什么。(2) GUI 减少了选择的数量，使用户更清楚接下来可以和/或应该做什么。

可以通过直接使用 GUI 框架（如 tkinter、Wx 或 Qt）来开始编写 GUI 程序。然而，这种方法应仅限于已经具有面向对象编程和用户界面设计经验的程序员。第二种选择是使用简化 GUI 使用的包。虽然 PySimpleGUI 是一个相当年轻的包，但它在易用性和功能之间提供了良好的平衡。

用户界面最常见的任务是：

- 选择现有文件进行数据输入，
- 选择新（或现有）文件进行数据输出，以及
- 选择目录。

以下部分展示了如何使用 PySimpleGUI 完成这些任务。对于其他应用，请查看 https://github.com/PySimpleGUI/PySimpleGUI。

#### 12.4.1 PySimpleGUI—示例

##### 选择现有文件

这可以通过以下方式完成：

```
import PySimpleGUI as sg

layout = [[sg.Text('Filename')],
          [sg.Input(), sg.FileBrowse()],
          [sg.OK(), sg.Cancel()]]

window = sg.Window('Get filename example', layout)

event, values = window.Read()
```

## 12.4.1 文件对话框

参数 `event` 为 `OK` 或 `Cancel`。而 `values` 是一个 Python 字典，包含在按下“OK”或“Cancel”按钮时所选的文件名以及文本窗口中的文件名（通常与所选文件相同）。

可以使用标准 Python 包 `pathlib` 来提取目录、文件名和扩展名：

```python
import pathlib
file_name = values[0]
path = pathlib.Path(file_name)

directory = path.parent    # e.g. WindowsPath('C:/Users/p20529/Data/Python')
full_file = path.name      # e.g. 'test.py'
extension = path.suffix    # e.g. '.py'
```

如果不想使用图 12.1 中的界面，而更喜欢使用文件浏览器来选择文件（见图 12.2），可以使用以下命令：

```python
import PySimpleGUI as sg
filename = sg.popup_get_file('', no_window=True)
```

图 12.1：来自 PySimpleGUI 的文件对话框。

图 12.2：用于文件选择的 PySimpleGUI 文件浏览器。

##### 选择输出文件

... 与上面选择输入文件的过程完全相同，只是将 `FileBrowse` 替换为 `FileSaveAs`。

##### 选择目录

... 同样与上面的过程完全相同，只是将 `FileBrowse` 替换为 `FolderBrowse`（并且为了用户友好，您可能还应该将 `Filename` 替换为 `Foldername`）。

##### 嵌入 Matplotlib

PySimpleGUI 的界面也可以包含 Matplotlib 图形（图 12.3）。（另见本章的相应练习。）

图 12.3：在 PySimpleGUI 中嵌入 Matplotlib。另见下面的练习 2。

#### 12.4.2 PyQtGraph

*PyQtGraph* (http://pyqtgraph.org/) 是一个基于 *PyQt5* / *PySide* 和 *numpy* 构建的纯 Python 图形和 GUI 库。它旨在用于数学、科学和工程应用。尽管完全用 Python 编写，但由于大量利用 *numpy* 进行数值计算和 *Qt 的图形视图框架* 进行快速显示，该库速度非常快。这使其非常适合实时显示信号。

以下命令可以快速介绍 *PyQtGraph* 的功能：

```python
from pyqtgraph import examples
examples.run()
```

例如，图 12.4 展示了 *PyQtGraph* 中可用的不同折线图和散点图。

#### 12.4.3 用户界面技巧

GUI 的开发应系统地进行：首先收集用户信息并思考需求；然后设计并实现 GUI；之后，在最终发布前让真实用户进行测试。

- 在开始之前，思考一下将使用该界面的人：他们真正需要什么，他们知道什么，以及他们将在哪些工作流程中使用它？
- 这个程序是每天使用，还是偶尔使用一次？
- 谁在使用这个程序？是您（或该领域的其他专家）？还是对该应用没有经验的人？
- 接下来，花一些时间使用简单、快速的工具进行设计。笔和纸，或者纸和剪刀，都是极好的起点！
  - 如果界面是为专家设计的，应使用键盘快捷键来加速常用任务；如果面向新手，则按钮更可取。
  - 如果界面是日常使用的，应针对效率进行优化，例如为常用任务实现键盘快捷键；如果只是偶尔使用，界面应尽可能直观易懂，按钮比键盘快捷键更可取。
  - 设计 GUI 时，特别重要的是要符合用户的期望，因此使其类似于人们已经熟悉的用户界面会有所帮助。
- 如果用户界面不是为自己设计的，通常让一个用户快速测试一下是值得的。我一次又一次地惊讶于可能会有他们不理解的词语或看不到的元素。

### 12.5 练习

1.  **使用调试器** 在您选择的编辑器/调试器中打开代码 quantlet `debug_demo.py`，并定位到第一个错误。在错误点，检查您在主程序中的位置，以及错误发生的位置和函数。检查错误点的局部和全局变量，并尝试在调试器中使用这些变量执行一些 Python 命令。
2.  **构建 GUI（困难）** 为此函数创建一个图形用户界面（GUI，见上一章），如图 12.3 所示。

# 附录 A

## Python 程序

此处列出的所有程序，以及一些额外的程序和运行它们所需的数据，都可以从 git 仓库 https://github.com/thomas-haslwanter/sapy 下载。该仓库还包含 Jupyter 笔记本，其中包含与信号处理相关但超出本书范围的额外主题（例如声音处理的细节等）。

```
清单 A.1: show_pandas.py
"""使用 Pandas 进行数据处理的简短演示

    第 76-85 行：     展示处理 nan 的不同选项
    第 96-100 行：    分组和汇总信息
    第 126 行：       两个组的单行箱线图
"""

# author:    Thomas Haslwanter
# date:      April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from scipy import stats


def generate_data():
    """生成虚拟数据，包含 100 名男性和 100 名女性的身高

    返回值是一个 Pandas DataFrame，如下所示：
    height  gender
    185     male
    166     female
    172     female
    177     male
    等等 ....

    """

    # 输入男性和女性的平均值和标准差
    height = pd.DataFrame({
        'gender': ['male', 'female'],
        'mean': [176.0, 162.6],
        'std': [7.1, 7.1]
        })

    # 将“gender”设为行索引的标签，并显示值
    height = height.set_index('gender')
    print('男性和女性身高的 Pandas DataFrame：')
    print(height)

def make_samples(mean=170, std=10):
    """从正态分布生成 100 个随机样本"""
    return stats.norm(mean, std).rvs(100)

# 为男性和女性生成包含身高和性别的 DataFrame
height_dict = height.transpose().to_dict()
print(f'仅女性的值：{height_dict["female"]}')

male   = pd.DataFrame({
    'height':make_samples(**height_dict['male']),
    'gender':'male'
    })
female = pd.DataFrame({
    'height':make_samples(**height_dict['female']),
    'gender':'female'
    })

# 合并两个 DataFrame，混合它们，并重新设置索引
data = male.append(female)
data = data.sample(n=200)
data = data.reset_index(drop=True)

return data
```

```
def handle_nans():
    """展示在 Pandas 中处理 nan 的一些选项"""

    print('--- 在 Pandas 中处理 nan ---')

    # 生成包含“nan”的数据：
    x = np.arange(7, dtype=float)
    y = x**2

    x[3] = np.nan
    y[ [2,5] ] = np.nan

    # 将它们放入 Pandas DataFrame
    df = pd.DataFrame({'x':x, 'y':y})
    print(df)

    # 在 DataFrame 中处理“nan”的不同方式：

    print('删除所有包含 nan 的行：')
    print(df.dropna())     # 删除所有包含 nan 的行

    print('用下一个较低的值替换：')
    print(df.fillna(method='pad'))  # 用下一个较低的值替换

    print('用插值替换：')
    print(df.interpolate())         # 用插值替换
```

```
def two_categories():
    """展示如何使用 Pandas 处理包含两个类别的数据"""

    print('--- 在 Pandas 中分组数据 ---')

    # 生成一些虚拟数据，格式为 Pandas DataFrame
    df = generate_data()

    # 按性别分组
    grouped = df.groupby('gender')

    # 基本统计信息
    print(grouped.describe())

    # 在左侧，将两个组显示为散点图，并添加标签
    fig, axs = plt.subplots(1,2)
    for name, group in grouped:
        axs[0].plot(group.height, 'o', label=name)

    axs[0].set_ylabel('身高 [cm]')
    axs[0].legend()

    # 如果您只需要每个组的身高值
    males   = grouped.get_group('male').height.values
    females = grouped.get_group('female').height.values
    df_mf = pd.DataFrame({'male': males,
                           'female': females})
    df_mf.boxplot(ax=axs[1])  # 在右侧面板显示此图

    # 使用我的默认格式保存到输出文件
    out_file = 'pandas.jpg'
    plt.savefig(out_file, dpi=200, quality=90)
    print(f'图像已保存到 {out_file}')

    plt.show()

    # 对于独立图形，两个组的箱线图也可以用单个命令生成：
    grouped.boxplot()
    plt.show()


if __name__ == '__main__':
    # 控制 pandas 输出的精度
    pd.options.display.float_format = '{:5.1f}'.format

    two_categories()
    handle_nans()
```

### 清单 A.2: F5_filter_characteristics.py

```python
""" 展示如何表征滤波器。 """

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
from typing import Tuple


def impulse_response(a, b, ax) -> None:
    """显示 IIR 滤波器的脉冲响应。

    参数
```

## 附录 A. Python 程序

```python
def impulse_response(a, b, ax) -> None:
    """显示 IIR 滤波器的脉冲响应。

    参数
    ----------
    a : array_like
        前馈系数（对于 FIR 滤波器为 '1'）
    b : array_like
        反馈系数
    ax : mpl-axis
        用于绘制脉冲响应的坐标轴
    """

    # 定义脉冲 ...
    xImpulse = np.zeros(20)
    xImpulse[5] = 1

    # ... 并求得脉冲响应
    yImpulse = signal.lfilter(b, a, xImpulse)

    # 绘制输入和响应
    ax.plot(xImpulse, '*-', label='Impulse')
    ax.plot(yImpulse, '*-', label='Response')
    ax.legend()
    ax.set_ylabel('Impulse Response')
    ax.set_xticks(np.arange(0, len(xImpulse), 5))
    ax.tick_params(axis='x', labelbottom=False)
```

```python
def step_response(a, b, ax) -> None:
    """显示 IIR 滤波器的阶跃响应。

    参数
    ----------
    a : array_like
        前馈系数（对于 FIR 滤波器为 '1'）
    b : array_like
        反馈系数
    ax : mpl-axis
        用于绘制阶跃响应的坐标轴
    """

    # 定义阶跃 ...
    xStep = np.zeros(20)
    xStep[5:] = 1

    # ... 并求得阶跃响应
    yStep = signal.lfilter(b, a, xStep)

    # 绘制阶跃和响应
    ax.plot(xStep, '*-', label='Step')
    ax.plot(yStep, '*-', label='Response')
    ax.legend(loc='lower right')
    ax.set_xticks(np.arange(0, len(xStep), 5))
    ax.set_xlabel('n * T')
    ax.set_ylabel('Step Response')
```

```python
def freq_response(a, b) -> Tuple[float, complex]:
    """显示 IIR 滤波器的频率响应。

    参数
    ----------
    a : array_like
        前馈系数（对于 FIR 滤波器为 '1'）
    b : array_like
        反馈系数

    返回值
    -------
    w : 选定的归一化角频率
    h : 对应 w 的复数增益
    """

    ## 频率响应
    w, h = signal.freqz(b, a, fs=2)   # 计算归一化值
    # 在新图形中绘制它们
    fig, axs = plt.subplots(2, 1, sharex=True)

    axs[0].plot(w, 20*np.log10(np.abs(h)))
    axs[0].set_ylim([-40, 0])
    axs[0].set_ylabel('Magnitude [dB]')
    axs[0].set_title('Frequency Response')

    axs[1].plot(w, np.rad2deg(np.arctan2(h.imag, h.real)))
    axs[1].set_ylabel('Phase [deg]')
    axs[1].set_xlabel('Normalized Frequency (x pi rad/sample)')
    axs[1].set_xlim([0, 1])

    selFreq_val = 0.22 # 在归一化响应中选择一个频率点
    selFreq_nr = np.argmin(np.abs(w-selFreq_val))
    selFreq_w = w[selFreq_nr]  # 图上的值

    # 找到所选频率的增益和相位
    selFreq_h = h[selFreq_nr]
    gain = np.abs(selFreq_h)
    phase = np.rad2deg(np.angle(selFreq_h))

    # 在图上显示它
    dB = 20*np.log10(gain)
    axs[0].plot(selFreq_w, 20*np.log10(np.abs(selFreq_h)), 'b*')
    axs[1].plot(selFreq_w,
                np.rad2deg(np.arctan2(selFreq_h.imag, selFreq_h.real)), 'b*')

    plt.show()

    return (selFreq_w, selFreq_h)


def show_filterEffect(w: float, h: complex) -> None:
    """演示滤波器对所选频率的影响。

    参数
    ----------
    w : 角频率
    h : 复数增益
    """

    # 将归一化频率转换为绝对频率
    rate = 1000

    nyq = rate/2
    dt = 1/rate
    freq = w * nyq    # 对于所选采样率，以 Hz 为单位的频率

    # 正确的增益和相位
    gain = np.abs(h)
    phase = np.rad2deg(np.arctan2(h.imag, h.real))

    # 计算 0.04 秒内的输入和输出正弦波
    t = np.arange(0, 0.04, dt)
    sin_in = np.sin(2*np.pi * freq * t)
    sin_out = signal.lfilter(b, a, sin_in)

    # 绘制它们
    plt.plot(t, sin_in, label='Input')
    plt.plot(t, sin_out, label='Output')

    plt.title(f'Input and Response for {freq:4.1f} Hz, sampled at {rate} Hz')
    plt.xlabel('Time [s]')
    plt.ylabel('Signal')

    # 根据第二个最大值的位置估算增益和相移
    # 首先找到两个最大值（输入和输出）
    secondCycle = np.where((t > 1/freq) & (t < (2/freq)))[0]

    secondMaxIn = np.max(sin_in[secondCycle])
    indexSecondMaxIn = np.argmax(sin_in[secondCycle])
    tMaxIn = t[secondCycle[indexSecondMaxIn]]

    secondMaxFiltered = np.max(sin_out[secondCycle])
    indexSecondMaxFiltered = np.argmax(sin_out[secondCycle])
    tMaxOut = t[secondCycle[indexSecondMaxFiltered]]

    # 根据它们估算增益和相移
    gain_est = secondMaxFiltered / secondMaxIn
    phase_est = (tMaxIn-tMaxOut)*360*freq

    # 绘制它们
    plt.plot(tMaxIn, secondMaxIn, 'b*')
    plt.plot(tMaxOut, secondMaxFiltered, 'r*')
    # legend('Input', 'Response', 'maxInput', 'maxResponse')
    plt.show()

    print(f'Correct gain and phase: {gain:4.2f}, and {phase:5.1f} deg')
    print(f'Numerical estimation: {gain_est:4.2f}, and {phase_est:5.1f} deg')

    # 如果你想定义图形格式，请添加以下内容：
    #fig = gcf
    #fig.PaperUnits = 'inches'
    #fig.PaperPosition = [0 0 6 3]
```

```python
if __name__ == '__main__':

    ## 为平均滤波器（FIR）生成系数
    len_filter = 5
    b = np.ones(len_filter)/len_filter
    a = 1

    fig, axs = plt.subplots(2, 1, sharex=True)

    impulse_response(a, b, axs[0])
    step_response(a, b, axs[1])
    plt.show()

    w, h = freq_response(a, b)

    show_filterEffect(w, h)
```

### 清单 A.3: morphology.py

```python
"""基本形态学操作的演示"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需的包
import numpy as np
import matplotlib.pyplot as plt
from skimage import morphology

# 确保一致样式和文件夹的便捷函数
from utilities.my_style import set_fonts, show_data


def show_modImage(image, function: str, ax, title: str) -> None:
    """对图像执行形态学操作并显示它。

    参数
    ----------
    image : 2D ndarray
            图像数据
    function : 要应用于数据的 skimage.morphology 模块中的函数名称
    ax : Matplotlib 坐标轴
         用于生成绘图
    title : 子图的标题
    """

    fcn = getattr(morphology, function)
    ax.imshow(fcn(image, selem=selem))
    ax.set_title(title)
    ax.get_xaxis().set_visible(False)
    ax.get_yaxis().set_visible(False)


if __name__ == '__main__':
    set_fonts(14)

    # 生成基础图像
    data = np.zeros((99, 99))
    data[34:66, 33:67] = 1
    data[85:87, 85:87] = 1
    data[49:51, 49:51] = 0

    # 显示原始图像
    fig, ax = plt.subplots()
    plt.gray()
    ax.imshow(data)
    ax.set_title('Original Image')
    ax.get_xaxis().set_visible(False)
    ax.get_yaxis().set_visible(False)

    out_file = 'Square.jpg'
    show_data(out_file)

    # 执行形态学操作
    selem = morphology.square(5)
    fig, axs = plt.subplots(2, 2, figsize=(8, 8))

    show_modImage(data, 'binary_erosion', axs[0][0], 'Eroded')
    show_modImage(data, 'binary_dilation', axs[0][1], 'Dilated')
    show_modImage(data, 'binary_opening', axs[1][0], 'Opened (Dilation after Erosion)')
    show_modImage(data, 'binary_closing', axs[1][1], 'Closed (Erosion after Dilation)')

    out_file = 'Square_Morphological.jpg'
    show_data(out_file, out_dir='.')
```

### 清单 A.4: bspline_demo.py

```python
"""B样条的演示。"""

# 作者:   stack-overflow 用户 Fnord，Thomas Haslwanter 注释
# 日期:     2021年4月

import numpy as np
import matplotlib.pyplot as plt
import scipy.interpolate as si

from utilities.my_style import set_fonts, show_data


def scipy_bspline(cv, n: int = 100, degree: int = 3, periodic: bool = False) -> np.ndarray:
    """计算 B 样条上的 n 个采样点

    参数
    ----------
    cv :  控制顶点数组
    n  :  要返回的采样点数
    degree :  曲线阶数
    periodic : True - 曲线是闭合的

    返回值
    -------
    spline_data : 样条曲线的 x/y 值
    """

    cv = np.asarray(cv)
    count = cv.shape[0]

    # 闭合曲线
    if periodic:
        kv = np.arange(-degree, count+degree+1)
        factor, fraction = divmod(count+degree+1, count)
        cv = np.roll(np.concatenate((cv,) * factor + (cv[:fraction],)), -1, axis=0)
        degree = np.clip(degree, 1, degree)

    # 开放曲线
    else:
        degree = np.clip(degree, 1, count-1)
        kv = np.clip(np.arange(count+degree+1)-degree, 0, count-degree)

    # 返回采样点
    max_param = count - (degree * (1-periodic))
    spl = si.BSpline(kv, cv, degree)
    spline_data = spl(np.linspace(0, max_param, n))

    return spline_data


if __name__ == '__main__':

    cv = np.array([[50., 25.],
                   [59., 12.],
                   [50., 10.],
                   [57., 2.],
                   [40., 4.],
                   [40., 14.]])
```

## 附录 A. Python 程序

```python
set_fonts(12)
plt.plot(cv[:,0],cv[:,1], 'o-', label='Control Points')

ax = plt.gca()
ax.set_prop_cycle(None)

# for degree in range(1,7):
for degree in [1, 2, 3]:
    p = scipy_bspline(cv, n=100, degree=degree, periodic=False)
    x,y = p.T
    plt.plot(x, y,  label='Degree %s'%degree)

# Format the plot
plt.legend()
plt.xlim(35, 70)
plt.ylim(0, 30)
plt.xlabel('X')
plt.ylabel('Y')
ax.set_aspect('equal', adjustable='box')

# Show and save the output
out_file = 'bsplines_example.jpg'
show_data(out_file)
```

### 清单 A.5: corr_vis.py

```python
""" 交叉相关的可视化。

该应用程序运行正常，但由于某些不明原因，它在关闭后会导致测试崩溃，错误信息为
_tkinter.TclError: can't invoke "update" command: application has been destroyed
"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

def corr_vis(x:np.ndarray, y:np.ndarray) -> None:
    """通过逐点计算两个信号的交叉相关来可视化相关性。显示对齐后的信号和生成的交叉相关值，并在用户按键或点击鼠标时前进。

    参数
    ----------
        X : 比较信号
        Y : 参考信号

    示例
    -------
    x = np.r_[0:2*pi:10j]
    y = sin(x)
    corr_vis(y,x)

    备注
    -----
    基于 dpwe@ee.columbia.edu 的想法
    """

    Nx = x.size
    Ny = y.size
    Nr = Nx + Ny -1

    xmin = -(Nx - 1)
    xmax = Ny + Nx -1

    # 生成图形和坐标轴
    if not 'fig' in locals():
        fig, axs = plt.subplots(3,1)

    # 第一个图：信号 1
    axs[0].plot(range(Ny), y, '-',  label='signal')
    ax = axs[0].axis()
    axs[0].axis([xmin, xmax, ax[2], ax[3]])
    axs[0].xaxis.grid(True)
    axs[0].set_xticklabels(())
    axs[0].set_ylabel('Y[n]')
    axs[0].legend()

    # 预先计算相关输出的限制
    axr = [xmin, xmax, np.correlate(x,y,'full').min(),
           np.correlate(x,y,'full').max()]

    # 创建一个填充到 X 完整范围的 y 版本
    padY = np.r_[np.zeros(Nx-1), y, np.zeros(Nx-1)]
    Npad = padY.size
    R = []

    # 逐步生成交叉相关
    for p in range(Nr):

        # 绘制对齐的 X
        axs[1].cla()
        axs[1].plot(np.arange(Nx)-Nx+p+1, x, '--', label='feature')

        ax = axs[1].axis()
        axs[1].axis([xmin, xmax, ax[2], ax[3]])
        axs[1].xaxis.grid(True)
        axs[1].set_ylabel('X[n-m]')
        axs[1].set_xticklabels(())
        axs[1].legend()

        # 计算相关性
        # 将 X 填充到适当位置
        padX = np.r_[np.zeros(p), x, np.zeros(Npad-Nx-p)]
        R = np.r_[R, np.sum(padX * padY)]

        # 第三个图：交叉相关值
        axs[2].cla()
        axs[2].plot(np.arange(len(R))-(Nx-1), R,
                    'o-', linewidth=2, color='C1',
                    label='cross-correlation')
        axs[2].axis(axr)
        axs[2].grid(True)
        axs[2].set_xlabel('Steps')
        axs[2].set_ylabel('$R_{xy}[m]$')
        axs[2].legend()

        # 更新绘图
        plt.draw()

        # 如果提前退出，命令 "waitforbuttonpress" 会崩溃，必须捕获。否则会产生错误信息
        # _tkinter.TclError: can't invoke "update" command: application has
        # been destroyed try:
        plt.waitforbuttonpress()
        except:
            print('you returned before it was over :(')
            return

    plt.show()

if __name__ == '__main__':
    sns.set_style('ticks')

    # 生成书中使用的数据
    signal = np.zeros(20)
    signal[7:10] = 1
    signal[14:17] = 1

    feature = np.zeros(7)
    feature[2:5] = 1

    corr_vis(feature, signal)
```

### 清单 A.6: read_zip.py

```python
"""从存储在 WWW 上的压缩 MS-Excel 文件中获取数据。"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入标准包
import pandas as pd

# 附加包
import io
import zipfile
from urllib.request import urlopen


def getDataDobson(url: str, inFile: str) -> pd.DataFrame:
    """从网络上的压缩存档中提取数据。"""

    # 获取 zip 存档
    GLM_archive = urlopen(url).read()

    # 将存档作为字节流提供
    zipdata = io.BytesIO()
    zipdata.write(GLM_archive)

    # 从存档中提取请求的文件，作为 pandas XLS 文件
    myzipfile = zipfile.ZipFile(zipdata)
    xlsfile = myzipfile.open(inFile)

    # 使用 Pandas 将 xls 文件读入 Python，并返回提取的数据
    xls = pd.ExcelFile(xlsfile)
    df  = xls.parse('Sheet1', skiprows=2)

    return df


if __name__ == '__main__':
    # 选择存档（在网络上）和存档中的文件
    url = 'https://work.thas1wanter.at/sapy/GLM.dobson.data.zip'
    inFile = r'Table 2.8 Waist loss.xls'

    df = getDataDobson(url, inFile)
    print(df)

    #input('All done!')
```

### 清单 A.7: fading_astronout.py

```python
"""为图像添加透明度层。"""

# 作者:   Thomas Haslwanter
# 日期:     2020年6月

# 导入所需库
import numpy as np
import matplotlib.pyplot as plt
from skimage import data

from utilities.my_style import set_fonts, show_data

# 获取彩色图像
img = data.astronaut()
nrows, ncols = img.shape[:2]

# 创建从 1 到 0 的向量，长度与图像匹配
alpha_row = np.linspace(1, 0,ncols)
alpha_col = np.linspace(1, 0, nrows)

# 创建坐标网格
X, Y = np.meshgrid(alpha_row, alpha_col)

# 将向量缩放到 0 到 255，并让图像从右上角淡出到左下角
X_Y = np.uint8(X*Y * 255)
X_Y = np.atleast_3d(X_Y)  # 确保维度与图像匹配

# 添加 alpha 层
img_alpha = np.concatenate( (img, X_Y), axis=2)

plt.imshow(img_alpha)

out_file = 'fading_astronout.png'
show_data(out_file)
```

### 清单 A.8: interactive_plots.py

```python
""" 使用 Matplotlib 图形进行交互工作的技巧和窍门。
Matplotlib 的交互式图形一直困扰着我。因此，我在这里收集了一些技巧，应该能使交互式使用绘图更简单。下面的函数展示了如何

    - 在屏幕上定位图形（例如，显示的左上半部分）
    - 暂停以显示绘图，并在几秒后自动继续
    - 点击或按键后继续
    - 评估键盘输入
    - 显示所选数据点的信息

基于 http://scipy-central.org/item/84/1/simple-interactive-matplotlib-plots
许可: Creative Commons Zero (几乎公共领域) http://scpyce.org/cc0
"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt

# 附加包
import tkinter as tk
import plotly.express as px
import pandas as pd
import io

t = np.arange(0,10,0.1)
c = np.cos(t)
s = np.sin(t)


def normalPlot() -> None:
    """仅显示一个绘图。程序停止，只有在关闭绘图后才继续，可以通过点击“窗口关闭”按钮或输入“ALT+F4”来关闭。"""

    plt.plot(t,s)
    plt.title('Normal plot: you have to close it to continue\n'
              +'by clicking the "Window Close" button, or by hitting "ALT+F4"')
    plt.show()


def positionOnScreen() -> None:
    """在屏幕上定位两个绘图。
    这使用了 Tickle 后端，我认为这是所有平台上的默认后端。
    """

    # 获取屏幕尺寸
    root = tk.Tk()
    (screen_w, screen_h) = (root.winfo_screenwidth(), root.winfo_screenheight())
    # 这在下一个命令上给了我一个 tkinter 警告。但我找不到其他方法来隐藏根窗口并在程序结束时继续。
    # 可能是 tkinter 的一个 bug。
    root.destroy()

    def positionFigure(figure, geometry):
        """在屏幕上的给定位置定位一个图形。
        这适用于 Tk 和 Qt5 后端，但在其他后端上可能会失败。"""
        mgr = figure.canvas.manager
        (pos_x, pos_y, width, height) = geometry
        try:
            # Tk 的定位命令
            position = '{0}x{1}+{2}+{3}'.format(width, height, pos_x, pos_y)
            mgr.window.geometry(position)
        except TypeError:
            # Qt5 的定位命令
            mgr.window.setGeometry(pos_x, pos_y, width, height)

    # 程序在第一个绘图后继续
    fig, ax = plt.subplots(1,1)
    ax.plot(t,c)
    ax.set_title('Top Left: Close this one last')

    # 将第一个图形定位在屏幕的左上半部分
    topLeft = (0, 0, screen_w//2, screen_h//2)
    positionFigure(fig, topLeft)

    # 将另一个图形放在右上半部分
    fig2 = plt.figure()
    ax2 = fig2.add_subplot(111)
    ax2.plot(t,s)
    # 我不完全理解为什么这个必须先关闭。
    # 否则程序会变得不稳定。
    ax2.set_title('Top Right: Close this one first (e.g. with ALT+F4)')

    topRight = (screen_w//2, 0, screen_w//2, screen_h//2)
    positionFigure(fig2, topRight)

    plt.show()


def showAndPause() -> None:
    """仅显示绘图 2 秒，然后自动继续。"""

    plt.plot(t,s)
    plt.title('Don't touch! I will proceed automatically.')

    plt.show(block=False)
    duration = 2    # [秒]
    plt.pause(duration)
    plt.close()


def waitForInput() -> None:
    """ 这次，点击或按任意键继续 """

    plt.plot(t,c)
    plt.title('Click in that window, or hit any key to continue')

    plt.waitforbuttonpress()
    plt.close()


def keySelection() -> None:
    """等待用户输入，并根据输入的键继续。
    这有点复杂。但我尝试过的没有键绑定的版本都不完全稳定。
    """

    fig, ax = plt.subplots()
```

## 附录 A. Python 程序

```python
fig.canvas.mpl_connect('key_press_event', on_key_event)

# Disable default Matplotlib shortcut keys:
keymaps = [param for param in plt.rcParams if param.find('keymap') >= 0]
for key in keymaps:
    plt.rcParams[key] = ''

ax.plot(t,c)
ax.set_title('First, enter a vowel:')
plt.show()
```

```python
def on_key_event(event) -> None:
    """Example for keyboard interaction"""

    #print('you pressed %s'%event.key)
    key = event.key

    # In Python 2.x, the key gets indicated as "alt+[key]"
    # Bypass this bug:
    if key.find('alt') == 0:
        key = key.split('+')[1]

    curAxis = plt.gca()
    if key in 'aeiou':
        curAxis.set_title('Well done!')
        plt.pause(1)
        plt.close()
    else:
        curAxis.set_title(key + ' is not a vowel: try again to find a vowel .... ')
        plt.draw()
```

```python
def plotly_demo() -> None:
    """Example for interactive display of information on data.
    To show the name, simply hover the cursor above the data point """

    # Get the data, from a string
    in_data = """name    size    weight
    Peter   175     80
    Paul    180     68
    Mary    165     65"""
    df = pd.read_csv(io.StringIO(in_data), delim_whitespace=True)

    # Plot them, indicating also the 'name' in the hover-display
    fig = px.scatter(df, x="weight", y="size", hover_data=['name'])
    fig.show()
```

```python
if __name__ == '__main__':
    normalPlot()
    positionOnScreen()
    showAndPause()
    waitForInput()
    keySelection()
    plotly_demo()
```

### 清单 A.9: F9_1_fft_sines.py

```python
""" Example of Fourier Transformation and Power-spectra.

If you want the output to use the LaTeX-formatting, please
    i) make sure that LaTeX is installed properly on your system, and then
    ii) manually set the flag 'latex_installed' in line 22 to 'True'

Also note that the generation of LaTeX-formatted figures is rather slow,
since LaTeX has to be launched in the background.
"""

# author:   Thomas Haslwanter
# date:     April-2021

# Import the standard packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
import pandas as pd
import os
from typing import Tuple

# For simplified presentation
from utilities.my_style import set_fonts, show_data

latex_installed = True

if latex_installed:
    import matplotlib
    matplotlib.rcParams['text.usetex'] = True


def generate_data() -> Tuple[np.ndarray, float, np.ndarray, np.ndarray]:
    """ Generate sample data for the FFT-demo
    Signal is a  superposition of three sine waves.

    Returns
    -------
    t : time vector [s]
    dt : sample interval [s]
    sig_with_noise : signal vector, with random noise added
    sig_without_noise : signal vector
    """

    # First set the parameters
    rate = 200     # [Hz]
    duration = 60  # [sec]
    freqs = [3, 7, 20]
    amps = [1, 2, 3]

    # Then calculate the data
    dt = 1/rate
    t = np.arange(0, duration, dt)

    # The clear way of doing it
    sig = np.zeros_like(t)
    for (amp, freq) in zip(amps, freqs):
        omega = 2 * np.pi * freq
        sig += amp * np.sin(omega*t)

    # Add some noise, and an offset
    np.random.seed(12345)
    offset = 1
    noise_amp = 5
    sig_without_noise = sig + offset
    sig_with_noise = sig_without_noise + noise_amp * np.random.randn(len(sig))

    # Note that the same could be achieved with a single line of code.
    # However, in my opinion that is much less clear
    #sig = np.ravel(np.atleast_2d(amps) @ np.sin(2*np.pi * np.c_[freqs]*t)) + \
    # 1 + np.random.randn(len(t))*5

    return (t, dt, sig_with_noise, sig_without_noise)
```

```python
def power_spectrum(t: np.ndarray, dt: float,
                  sig: np.ndarray,
                  sig_ideal: np.ndarray) -> None:
    """ Demonstrate three different ways to calculate the power-spectrum

    Parameters
    ----------
    t : time [sec]
    dt : sample period [sec]
    sig : sample signal to be analyzed
    sig_ideal : signal without noise
    """

    set_fonts(16)

    fig, axs = plt.subplots(1,2, figsize=(10, 5))

    if latex_installed:
        txt = '$\displaystyle signal=offset + \sum_{i=0}^{2} a_i*sin(\omega_i*t) + noise$'

        label = '$|FFT|\; ()$'
        label2 = '$|FFT|^2  ()$'
    else:
        txt = 'signal = offset + sum(i=0:2) a_i*sin(omega_i*t)'
        label = '|FFT| ()'
        label2 = '|FFT|^2 ()'

    # From a quick look we learn - nothing
    axs[0].plot(t, sig, lw=0.7, label='noisy')
    axs[0].plot(t, sig_ideal, ls='dashed', lw=2, label='ideal')
    axs[0].set_xlim(0, 0.4)
    axs[0].set_ylim(-15, 25)
    axs[0].set_xlabel('Time (s)')
    axs[0].set_ylabel('Signal ()')
    axs[0].legend()
    axs[0].text(0.2, 26, s=txt, fontsize=16)

    # Calculate the spectrum by hand
    fft = np.fft.fft(sig)
    print(fft[:3])
    fft_abs = np.abs(fft)

    # The easiest way to calculate the frequencies
    freq = np.fft.fftfreq(len(sig), dt)

    axs[1].plot(freq, fft_abs)
    axs[1].set_xlim(0, 35)
    axs[1].set_xlabel('Frequency (Hz)')
    axs[1].set_ylabel(label)

    axs[1].set_yticklabels([])
    #plt.show()
    show_data('FFT_sines.jpg')

    # Also show the double-sided spectrum
    fig, ax = plt.subplots(1,1)
    ax.plot(fft_abs)
    #ax.set_xlim(0, 35)
    ax.set_xlabel('Points')
    ax.set_ylabel(label)
    plt.tight_layout()
    show_data('FFT_doublesided.jpg')

    # With real input, the power spectrum is symmetrical and we only one half
    fft_abs = fft_abs[:int(len(fft_abs)/2)]
    freq = freq[:int(len(freq)/2)]

    # The power is the norm of the amplitude squared
    Pxx = fft_abs**2
    # Showing the same data on a linear and a log scale
    fig, axs = plt.subplots(2,1, sharex=True)
    axs[0].plot(freq, Pxx)
    axs[0].set_ylabel('Power (linear)')
    axs[1].semilogy(freq, Pxx)
    axs[1].set_xlabel('Frequency (Hz)')
    axs[1].set_ylabel('Power (dB)')
    show_data('FFT_sines_power_lin_log.jpg')

    # Periodogram and Welch-Periodogram
    f_pgram, P_pgram = signal.periodogram(sig, fs = 1/dt)
    f_welch, P_welch = signal.welch(sig, fs = 100, nperseg=2**8)

    fig, axs = plt.subplots(2, 1, sharex=True)

    axs[0].semilogy(f_pgram, P_pgram, label='periodogram')
    axs[1].semilogy(f_welch, P_welch, label='welch')

    axs[0].set_ylabel('Spectral Density (dB)')
    axs[0].legend()
    axs[0].set_ylim(1e-4, 1e3)
    axs[1].set_xlabel('Frequency (Hz)')
    axs[1].set_ylabel('Spectral Density (dB)')
    axs[1].legend()
    show_data('FFT_sines_periodogram.jpg')


if __name__ == '__main__':
    data = generate_data()

    power_spectrum(*data)
    # Equivalent to:
    #power_spectrum(data[0], data[1], data[2], data[3])
```

# 附录 B

## 解答

### B.1 引言部分的解答

练习 1.1 的答案是：

a) $(1\ 2) \cdot \begin{pmatrix} 3 \ 4 \end{pmatrix} = 11$

b) $\begin{pmatrix} 3 \ 4 \end{pmatrix} \cdot (1\ 2) = \begin{bmatrix} 3 & 6 \ 4 & 8 \end{bmatrix}$

c) $(1\ 2) \cdot (3\ 4) \rightarrow$ "Error using * . Incorrect dimensions for matrix multiplication."

### B.2 Python 部分的解答

#### 1. 平移

```python
""" Solution to Exercise 'Translation', Chapter 'Python' """

# author:    Thomas Haslwanter
# date:      April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt

# Define the original points
p_0 = [0,0]
p_1 = [2,1]

# Combine them to an array
array = np.array([p_0, p_1])
print(array)

# Translate the array
translated = array + [3,1]
print(translated)

# Plot the data
plt.plot(array[:,0], array[:,1], label='original')
plt.plot(translated[:,0], translated[:,1], label='translated')

# Format and show the plot
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()
plt.show()
```

#### 2. 旋转

```python
""" Solution to Exercise 'Rotation', Chapter 'Python' """

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt

def rotate_me(in_vector:np.ndarray, alpha:float) -> np.ndarray:
    """Function that rotates a vector in 2 dimensions

    Parameters
    ----------
    in_vector : vector (2,) or array (:,2)
                vector(s) to be rotated
    alpha : rotation angle [deg]

    Returns
    -------
    rotated_vector : vector (2,) or array (:,2)
                rotated vector

    Examples
    --------
    perpendicular = rotate_me([1,2], 90)

    """

    alpha_rad = np.deg2rad(alpha)
    R = np.array([[np.cos(alpha_rad), -np.sin(alpha_rad)],
                  [np.sin(alpha_rad), np.cos(alpha_rad)]])
    return R @ in_vector

if __name__ == '__main__':

    vector = [2,1]
    # Draw a green line from [0,0] to [2,1]
    plt.plot([0,vector[0]], [0, vector[1]], 'g', label='original')

    # Coordinate system
    plt.hlines(0, -2, 2, linestyles='dashed')
    plt.vlines(0, -2, 2, linestyles='dashed')

    # Make sure that the x/y dimensions are equally drawn
    cur_axis = plt.gca()
    cur_axis.set_aspect('equal')
```

#### 3. 泰勒展开

```
清单 B.3: S2_Taylor.py
""" 练习“泰勒展开”的解答，章节“Python” """

# 作者：Thomas Haslwanter
# 日期：2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
from typing import Tuple

def approximate(angle:np.ndarray) -> Tuple[np.ndarray, np.ndarray]:
    """计算正弦和余弦的二阶近似函数

    参数
    ----------
    angle : 角度 [度]

    返回值
    -------
    approx_sine :  近似正弦值
    approx_cosine :  近似余弦值

    示例
    --------
    alpha = 0.1
    sin_ax, cos_ax = approximate(alpha)

    注意
    -----
    输入也可以是单个浮点数

    """

    sin_approx = angle
    cos_approx = 1 - angle**2/2

    return (sin_approx, cos_approx)

if __name__ == '__main__':
    limit = 50          # [度]
    step_size = 0.1     # [度]

    # 计算数据
    theta_deg = np.arange(-limit, limit, step_size)
    theta = np.deg2rad(theta_deg)
    sin_approx, cos_approx = approximate(theta)

    # 绘制数据
    plt.plot(theta_deg, np.column_stack((np.sin(theta), np.cos(theta))), label='精确值')
    plt.plot(theta_deg, np.column_stack((sin_approx, cos_approx)),
             linestyle='dashed',
             label='近似值')
    plt.legend()
    plt.xlabel('角度 [度]')
    plt.title('正弦与余弦')
    out_file = 'approximations.png'
    plt.savefig(out_file, dpi=200)
    print(f'结果图像已保存至 {out_file}')

    plt.show()
```

#### 4. Pandas 入门

```
清单 B.4: S2_first_steps.py
""" 练习“Pandas 入门”的解答，章节“Python” """

# 作者：Thomas Haslwanter
# 日期：2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# 设置参数
rate = 10
start, stop = 0, 10
freq = 1.5
out_file = 'out.txt'

# 计算数据
dt = 1/rate
omega = 2*np.pi*freq

x = np.arange(start, stop, dt)
y = np.sin(omega*x)
z = np.cos(omega*x)

# 将数据放入 pandas DataFrame
df = pd.DataFrame({'Time': x, 'YVals': y, 'ZVals': z})

# 显示前几行
print(df.head())

# 提取第10-15行。注意最后一行！
data = df[ ['YVals', 'ZVals'] ][10:16]

# 将数据写入输出文件
data.to_csv(out_file)
print(f'数据已写入 {out_file}')
```

### B.3 数据输入解答

#### 1. 读取数据

```
清单 B.5: S3_data_gen.py
""" 为章节“数据输入”生成数据

它展示了如何生成：
- 格式化文本字符串
- CSV 文件                     -> 'data.csv'
- 其他格式的 TXT 文件          -> 'data_tab.txt', 'data_modified.txt'
- Excel 文件                   -> 'data.xls'
- Matlab 文件                  -> 'data.mat'
- 二进制数据                   -> 'data.raw'

运行此解答可能需要安装 "xlwt" 包。
"""

# 作者：Thomas Haslwanter
# 日期：2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

def save_txt(df: pd.DataFrame, out_file='data.csv') -> None:
    """ 将数据保存为 ASCII 格式

    参数
    ----------
    df : 输入数据
    out_file : 输出文件；同时会生成另外两个具有相同主文件名的 ASCII 文件
    """

    # 将数据保存为 CSV 格式，默认意味着：
    # - 以逗号分隔
    # - 包含列名
    # - 左侧有行索引
    df.to_csv(out_file)

    # 生成新文件时务必告知用户！！
    # 如果使用 Python >3.7，可以使用 "格式化字符串"
    print(f'数据已以 CSV 格式保存至 {out_file}')

    # 对于早期版本的 Python，需要使用
    # print('Data have been saved in CSV-format to {0}'.format(out_file))

    # 简单文件，制表符分隔，无表头，无索引
    simple_file = out_file.replace('.csv', '_tab.txt')
    df.to_csv(simple_file, sep='\t', header=False, index=False)
    print(f'数据已保存至 {simple_file}')

    # 展示如何向现有文本文件添加文件头
    with open(out_file, 'r') as original:
        text = original.read()

    modified_file = out_file.replace('.csv', '_modified.txt')
    with open(modified_file, 'w') as modified:
        modified.write('This file was generated on Sept 19\n')
        modified.write(f'Sampling rate: {rate} [Hz]\n')
        modified.write(text)
    print(f'已向 {out_file} 添加文件头，新文件保存为 {modified_file}')

def save_xls(df: pd.DataFrame, out_file='data.xls') -> None:
    """ 将数据保存为 MS Excel 格式

    参数
    ----------
    df : 输入数据
    out_file : 输出文件名
    """

    # 将数据保存为 Excel 格式
    df.to_excel(out_file, index=False)
    print(f'数据已以 MS-Excel 格式保存至 {out_file}')

def save_matlab(t: np.ndarray, data: np.ndarray, out_file='data.mat') -> None:
    """ 将数据保存为 Matlab 格式

    参数
    ----------
    t : 时间值 [秒]
    data : 正弦波
    out_file : 输出文件名
    """
    # 要将数据保存为 Matlab 格式，需要 "scipy.io" 包，...
    from scipy.io import savemat

    # ... 并且必须将数据放入 Python 字典中
    # 对于此示例，我添加了信息文本，并将数据格式化为矩阵
    data_mat = np.column_stack( (t, data) )
    data_dict = {'info':'These are demo-data, showing a sine-wave',
                 'data': data_mat}

    savemat(out_file, data_dict)
    print(f'数据已以 Matlab 格式保存至 {out_file}')

def generate_binary(out_file='data.raw') -> None:
    """生成二进制数据，包含一个 256 字节的 ASCII 头部和三列数据。

    参数
    ----------
    out_file : 输出文件名
    """

    # 为了生成更有趣的信号，我产生了一个“啁啾”信号
    from scipy.signal import chirp

    # 设置参数
    length_header = 256    # 字节

    # 生成一个虚拟头部文本
    txt = '''This is the header.
It has a length of 'length_header' byte. After the text,
it is padded with whitespaces.'''
    out_txt = txt + ' '*(length_header-len(txt))

    # 将其写入输出文件
    fh = open(out_file, 'wb')
    fh.write(out_txt.encode())

    # 生成一些数据
    t = np.arange(0,20, 0.1)
    x = np.sin(t)
    y = chirp(t, 3, np.max(t), 0.01)
    data = np.column_stack((t, np.sin(t), y*t))

    # 同样将它们写入文件
    fh.write(data.tobytes())
    fh.close()
    print(f'数据已以二进制形式写入 {out_file}')

if __name__ == '__main__':

    # 设置正弦波参数
    rate = 50
    freq = 2
    duration  = 4
    amp = 5
    noise_amp = 0.8

    # 计算正弦值
    delta = np.deg2rad(15)
    dt = 1/rate
    omega = 2*np.pi*freq

    t = np.arange(0, duration, dt)
    data = amp * np.sin(omega*t + delta) + noise_amp * np.random.randn(len(t))

    # 将它们放入 pandas DataFrame，以便于文本输出
    df = pd.DataFrame({'t':t, 'values':data})

    # 展示如何在 Python 中生成格式化字符串
    print(f'第一个时间采样点是 {t[0]:5.3f}，第一个数据值是 {data[0]:5.3f}\n')

    # 生成输出文件
    save_txt(df)
    save_xls(df)
    save_matlab(t, data)
    generate_binary()
```

#### 2. 修改文本文件：虚数

```
清单 B.6: S3_data_read.py
""" 练习“读取数据”的解答，章节“数据输入” """

# 作者：Thomas Haslwanter
# 日期：2021年4月

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# ------------- data.csv ----------------------------------------
# 名称 "df" 表示一个 Pandas DataFrame
in_file = 'data.csv'
df = pd.read_csv(in_file, index_col=0)
print(df.head())
print(df.tail())

# ------------- data_tab.txt ------------------------------------
in_file = 'data_tab.txt'
df = pd.read_csv(in_file, sep='\t', header=None)
print(df.head())
print(df.tail())

# ------------- data_modified.txt -------------------------------
in_file = 'data_modified.txt'
df = pd.read_csv(in_file, sep=',', header=2, index_col=0)
df.plot('t', 'values')
plt.show()

# ------------- data.xls ----------------------------------------
in_file = 'data.xls'
df = pd.read_excel(in_file)
print(df.head())

# ------------- data.mat ----------------------------------------
from scipy.io import loadmat
in_file = 'data.mat'
data_dict = loadmat(in_file)
print(data_dict['info'])
data = data_dict['data']
plt.plot(data[:,0], data[:,1])
plt.show()
```

#### 3. 混合输入

```
清单 B.7: S3_imaginary.py
""" 练习“修改文本文件”的解答，章节“数据输入” """

# 作者：Thomas Haslwanter
# 日期：2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os

# 设置所需参数
data_dir = '../../data'
file_name = 'imaginary.txt'
in_file = os.path.join(data_dir, file_name)
out_file = 'imaginary_out.txt'
```

#### 4. 二进制数据

```
清单 B.8: S3_read_binary.py
""" 练习“二进制数据”的解答，章节“数据输入”

读取二进制数据，包含一个256字节的ASCII头部。
"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import array


# 设置参数
data_file = 'data.raw'
length_header = 256     # 字节

# 方法 #1: -----------------------------

# 读取并显示文件头部
fh = open(data_file, 'rb')
txt = fh.read(length_header).decode()
print(txt)

# 读取所有二进制数据
bin_data = fh.read()

# 将其解释为'double'类型，并重塑为ndarray
double = 8  # 字节
num_cols = 3
num_data = int(len(bin_data)/(num_cols*double))    # 需要为整数
values = array.array('d', bin_data)
mat = np.reshape(values, (num_data,-1))

# 将三列赋值给变量 (t,x,y)
t,x,y = mat.T

# 绘制数据
fig, axs = plt.subplots(2,1)
axs[0].plot(t, x)
axs[1].plot(t, y)
axs[0].set_title('检索到的数据')
plt.show()
```

```
# 方法 #2: -----------------------------

# 定义结构化数组
dt = np.dtype([('t', 'd'), ('x', 'd'), ('y', 'd')])

# 将文件指针定位到头部之后
fh.seek(256)

# 将数据作为结构化数组读入
structured_array = np.fromfile(fh, dtype=dt)

# 将该数组转换为numpy-ndarray
mat = np.array(structured_array.tolist())

# 再次绘制数据
fig, axs = plt.subplots(2,1)
axs[0].plot(t, x)
axs[1].plot(t, y)
axs[0].set_title('检索到的数据，版本2')
plt.show()
```

### B.4 数据显示的解答

#### 1. 绘制数据

```
清单 B.9: S4_plot_data.py
""" 练习“绘制数据”的解答，章节“数据显示” """

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt

def plot_data(num_cycles:float=1, freq:float=1) -> None:
    """计算并绘制正弦波。

    参数
    ----------
    num_cycles: 周期数
    freq : 振荡频率 [Hz]

    示例
    --------
    plot_data(5, 0.3)
    """

    # 设置参数
    amp = 1
    rate = 100        # [Hz]
    noise_amp = 0.5

    # 计算数据
    dt = 1/rate
    omega = 2*np.pi*freq
    t_cycle = 1/freq

    t = np.arange(0, num_cycles*t_cycle, dt)
    x = amp * np.sin(omega*t) + noise_amp*np.random.randn(len(t))

    # 绘制数据
    plt.plot(t, x);
    plt.xlabel('时间 [s]');
    plt.ylabel('信号');
    plt.title('带噪声的正弦波');

    plt.show()

if __name__ == '__main__':
    plot_data(2, 0.3)
```

#### 2. 修改图形

```
清单 B.10: S4_modify_figures.py
""" 练习“修改图形”的解答，章节“数据显示” """

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt

# 设置图形元素的位置
yi = 0.8
xi = 2*np.pi + np.arcsin(yi)
dx = 3
dy = 0.5

out_file = 'drawing.jpg'

# 生成正弦波
t = np.arange(0, 10, 0.1)
x = np.sin(t)

# 绘制它
plt.plot(t,x)
plt.axhline(yi, ls='dotted')

# 添加注释
plt.annotate('这并不\n有趣！',
             xy = (xi,yi),
             xytext = (xi-dx, yi-dy),
             arrowprops=dict(facecolor='black', shrink=0.05) )

# 保存JPG文件
pil_kwargs = {'quality': 90}
plt.savefig(out_file, dpi=200, pil_kwargs=pil_kwargs)

# 以SVG格式保存同一文件
svg_file = out_file.replace('jpg', 'svg')
plt.savefig(svg_file)
print(f'已保存 {out_file} 和 {svg_file}')
plt.show()
plt.close()

# 现在以“有趣”的风格重新生成图形，并将文件保存为
# JPG文件名后添加"_funny"
with plt.xkcd():
    # 绘制它
    plt.plot(t,x)
    plt.axhline(yi, ls='dotted')

    # 添加注释
    plt.annotate('这很\n有趣！',
                 xy = (xi,yi),
                 xytext = (xi-dx, yi-dy),
                 arrowprops=dict(facecolor='black', shrink=0.05) )

funny_file = out_file.replace('.jpg', '_funny.jpg')
plt.savefig(funny_file, dpi=200, pil_kwargs=pil_kwargs)
print(f'... 并且也保存了 {funny_file} ;)')
plt.show()
```

### B.5 数据滤波的解答

#### 1. 积分作为IIR滤波器

将积分实现为IIR滤波器的一个必要条件是所有 $\Delta x_i$ 相等。

**cumsum**

考虑到这一点，将 `np.cumsum` 实现为IIR滤波器是直接了当的。cumsum的前几个值为

$y_0 = x_0$
$y_1 = x_0 + x_1 = y_0 + x_1$
$y_2 = x_0 + x_1 + x_2 = y_1 + x_2$
$\vdots$
$y_i = y_{i-1} + x_i$

将所有 $y$ 移到左边，所有 $x$ 移到右边（公式5.12），我们得到了命令 `scipy.signal.lfilter(b,a,x)` 的参数：

**a** = [1, -1]
**b** = [1]

**cumtrapz**

以同样的方式写下 `scipy.integrate.cumtrapz` 的值，得到

$y_0 = 0$
$y_1 = \frac{x_0 + x_1}{2}$
$y_2 = y_1 + \frac{x_1 + x_2}{2}$
$\dots$
$y_i = y_{i-1} + \frac{x_1}{2} + \frac{x_{i-1}}{2}$

这给出了 `lfilter` 的参数

**a** = [1, -1]
**b** = [0.5, 0.5]

```
清单 B.11: S5_integral_as_iir.py
""" 练习“积分作为IIR滤波器”的解答，章节“数据滤波” """

# 作者:    Thomas Haslwanter
# 日期:      2021年4月

# 导入基础包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

from scipy.signal import lfilter
from scipy import integrate
from collections import namedtuple

a = [1, -1]
b = {'cum_trapz': np.r_[0.5, 0.5],
     'cum_sum':  [1]}

Results = namedtuple('Results', ['calculated', 'filtered'])

# 首先用0:5展示效果
x = np.arange(6, dtype=float)

print('cum_sum: -----------')
cum_sum = Results(np.cumsum(x),
                  lfilter(b['cum_sum'], a, x))
print(cum_sum)

print('cum_trapz: -----------');
cum_trapz = Results(integrate.cumtrapz(x),
                    lfilter(b['cum_trapz'], a, x) )
print(cum_trapz)

# 对于二次拟合，使用正弦波
dt = 0.1    # [秒]
t = np.arange(0, 3*np.pi, dt)

# 计算并显示正弦波及其积分的精确值
si = np.sin(t)
co = np.cos(t)

plt.plot(t, si, label='sin')
plt.plot(t, 1-co, label='1-cos')

# 近似积分
integral = {}
integral['cum_sum'] = np.cumsum(si) * dt
integral['cum_trapz'] = integrate.cumtrapz(si) * dt

plt.plot(t, integral['cum_sum'], '-*', label='cum_sum')
plt.plot(t[1:], integral['cum_trapz'], '-o', label='cum_trapz')

plt.legend()
plt.show()

# 显示前十个数字
print('余弦（精确值） -----------')
print( 1-co[:10] )
print('正弦积分: cum_sum -----------')
print( integral['cum_sum'][0:10:2] )
print('正弦积分: cum_trapz -----------')
print( integral['cumtrapz'][0:10:2] )
```

#### 2. 噪声数据的微分

```
清单 B.12: S5_noisy_sine.py
""" 练习“噪声数据的平滑与微分”的解答，
    章节“数据滤波” """

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import savgol_filter

# 设置参数
amp = 1
freq = 0.3
num_cycles = 5
rate = 100
noise_amp = 0.5

# 计算带噪声的正弦波
dt = 1/rate
omega = 2*np.pi*freq
tCycle = 1/freq
t = np.arange(0, num_cycles*tCycle, dt)
x = amp * np.sin(omega*t) + noise_amp*np.random.randn(len(t))

# 平滑噪声数据，并通过视觉检查结果
filtered  = savgol_filter(x, 31, polyorder=2)
plt.plot(t, x, label='原始数据')
plt.plot(t, filtered, label='平滑后')
plt.xlabel('时间 (s)')
plt.ylabel('信号')
plt.legend()
plt.show()

# 计算并绘制带噪声正弦波的一阶导数
win_sizes = [31, 51, 101]
gray_levels = [0.85, 0.65, 0.2]

for (grayLevel, winSize) in zip(gray_levels, win_sizes):
    filtered = savgol_filter(x, winSize, 2, 1, dt)
    gray = grayLevel * np.ones(3)
    plt.plot(t, filtered, color=gray)

plt.title('微分后的信号')
plt.legend(( f'窗口大小: {win_sizes[0]}',
            f'窗口大小: {win_sizes[1]}',
            f'窗口大小: {win_sizes[2]}'))
plt.show()
```

#### 3. 带通滤波器

```
清单 B.13: S5_BandPass.py
""" 练习“带通滤波器”的解答，章节“数据滤波” """

# 作者:   Thomas Haslwanter
```

#### 4. 指数平均滤波器

```python
# Listing B.14: S5_exp_avg.py
""" Solution Ex. 'Exponential Averaging Filter', Chapter 'Data Filtering' """

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal

# Set the parameters
freqs = np.c_[[2, 30, 400]]
amps = np.r_[0.5, 1, 0.1]
rate = 5000
duration = 2

# Note that we want the "freq" as an numpy array, so we can normalize it
#     afterwards
bandpass = {'freq': np.r_[10, 100],
            'order': 3}

# Calculate the signal
dt = 1/rate
t = np.arange(0, duration, dt)
t = np.atleast_2d(t)
nyq = rate/2   # Nyquist frequency
x = amps @ np.sin(2*np.pi * freqs @ t)   #If you don't believe it, do it
                                          #explicitly

# Band-pass filter the data
[b,a] = signal.butter(bandpass['order'], bandpass['freq']/nyq, 'bandpass')
filtered = signal.lfilter(b,a,x)

# Show the data
fig, axs = plt.subplots(2,1, sharex=True)
# The "sharex" allows you to zoom in simultaneously on both axes

# The "flatten" turns a 2d-column array with one column into a plain vector
axs[0].plot(t.flatten(), x)
axs[0].set_ylabel('Rawdata')
axs[0].XTickLabels = []     # Only show the necessary information, no redundancy

axs[1].plot(t.flatten(), filtered)
axs[1].set_xlabel('Time [s]');
axs[1].set_ylabel('Filtered');

plt.show()
```

```python
def applyLeakyIntegrator(alpha:float, x:np.ndarray) -> np.ndarray:
    """
    Parameters
    ----------
        alpha : Decay rate of leaky integrator
        x : ndarry (N,)
            input data

    Return
    ------
    filtered : numpy vector (N,)
            Filtered data

    Example
    -------
    filtered = applyLeakyIntegrator(0.3, np.random.randn(200))
    """

    b = [alpha]
    a = [1, -(1-alpha)]
    filtered = signal.lfilter(b, a, x)

    return filtered

if __name__ == '__main__':
    # Prepare the input step, and the time-axis for plotting
    x = np.zeros(50)
    x[10:] = 1
    t = np.arange(len(x))

    # Plot the response, for different values of alpha
    alphas = [0.1, 0.2, 0.5, 0.9]
    colors = 'brgk'

    for (alpha, color) in zip(alphas, colors):
        plt.plot(t, applyLeakyIntegrator(alpha, x), color=color)

    plt.xlabel('Time')
    plt.ylabel('Step-responses')
    plt.legend(alphas)

    plt.show()
```

### B.6 事件与特征查找的解决方案

#### 1. 事件查找

```python
# Listing B.15: S6_events.py
""" Solution Exercise 'Event Finding', Chapter 'Events' """

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
import os

# Generate the data
in_dir = '../../data'
in_file = 'S6_1_data.npz'
full_in_file = os.path.join(in_dir, in_file)
data = np.load(full_in_file)

data_dict = dict(data)
sig = data_dict.pop('signal', None)  # Get the 'signal' key
features = data_dict                 # Assign the remaining dictionary to 'features'

# Find where the features occur in the signal
found_locations = dict()     # Empty dictionary
pattern_names = features.keys()

for pattern in pattern_names:
    # Calculate the cross correlation between signal and pattern
    r = signal.correlate(sig, features[pattern])
    lag = np.arange(len(r)) - len(features[pattern])

    # Find the maxima of that cross correlation, by ...
    # ... first finding the approximate matches ...
    threshold = 0.75 * np.max(r)
    approxLocations = (r > threshold)*1
    local_starts = np.where(np.diff(approxLocations) ==  1)[0]
    local_ends   = np.where(np.diff(approxLocations) == -1)[0]

    # ... and then the local maxima
    maxLocs = []
    for (start, end) in zip(local_starts, local_ends):
        locMax = r[start:end].argmax()
        # the "+1" is due to the fact that the "diff" (above) is one shorter
        # than the input
        maxLocs.append( lag[start+locMax] + 1)

    found_locations[pattern] = maxLocs

print('Found Locations:')
print(found_locations)
```

#### 2. 同步

```python
# Listing B.16: S6_synchronize.py
""" Solution Exercise 'Synchronization, Chapter 'Events'

Synchronize the acceleration measurements from two datasets
The information about the measurement units is taken from the column names
"""

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os

# Get the data
data_dir = '../../data'
in_mobile = 'mobile_phone.txt'
in_imu = 'ngimu.txt'
rate_sync = 100          # [Hz] for synchronized data

# ... mobile phone data
os.chdir(data_dir)
mobile = pd.read_csv(in_mobile,
                     sep='\t',
                     names=['time', 'acc_x', 'acc_y', 'acc_z', 'total'],
                     dtype='float',
                     skiprows=1,
                     decimal=',')

# ... imu data
# Make sure that the 'time' column and the 'acceleration' columns have the same
# name as the ones from the mobile phone, so they can be processed in a loop
imu = pd.read_csv(in_imu)
imu.columns = ['time',
               'w_x', 'w_y', 'w_z',
               'acc_x', 'acc_y', 'acc_z',
               'b_x', 'b_y', 'b_z',
               'p']
# For the imus, the acceleration is given in units of 'g'
imu.iloc[:, 4:7] *= 9.81

# Trigger on the 'total' acceleration. For the 'mobile', we already have it
imu_acc = imu.filter(regex='acc*')
imu['total'] = np.sqrt(np.sum(imu_acc**2, axis=1))

ip_ed = []      # store the interpolated data ...
for sensor in ['mobile', 'imu']:
    df = eval(sensor)
    df_new = pd.DataFrame()          # ... in a DataFrame
    start = np.argmax(df.total)       # Point of max acc
    t_int = np.arange(df.time[start], df.time.iloc[-1], 1/rate_sync)

    df_new['time']  = t_int-t_int[0]     # Set this point to '0'
    # For (x/y/z)
    df_acc = df.filter(regex='acc*')
    for col in df_acc.columns:
        df_new['_'.join([sensor, col])] = np.interp(t_int, df.time, df_acc[col])
    ip_ed.append(df_new)

# Chop off the longer one
t_max = np.max([ip_ed[0].time.iloc[-1], ip_ed[1].time.iloc[-1]])
for sensor in ip_ed:
    sensor = sensor.drop(sensor[sensor.time > t_max].index)

ip_ed[1] = ip_ed[1].drop(columns='time') # We only need one 'time' column

# Combine the interpolated values in one DataFrame
synced = pd.concat(ip_ed, axis=1)
out_file = 'synchronized.txt'
synced.to_csv(out_file)
print(f'Synchronized data saved to {out_file}' \n      + f', with a sample rate of {rate_sync} Hz.')
```

#### 3. 分析肌电图数据

```python
# Listing B.17: S6_emg.py
""" Solution Exercise 'EMG', Chapter 'Events' """

# author:   Thomas Haslwanter
# date:     April-2021

# Import the required packages
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os
from scipy import signal

# Set the parameters
in_dir = r'...\data'
file_name = 'Shimmer3_EMG_calibrated.csv'

# Get the data
in_file = os.path.join(in_dir, file_name)
df = pd.read_csv(in_file, skiprows=3, header=None, delim_whitespace=True)
df.columns = ['date', 'abs_time', 'cal', 'emg_1', 'emg_2']

# Either use a sample-rate of 512 Hz (from experimental protocol)
rate = 512

# or get the time from the time-stamps
df.abs_time = pd.to_datetime(df.abs_time)
df['time'] = df.abs_time - df.abs_time[0]
# convert from pandas format (nano-sec) into sec
df['t_sec'] = df.time.to_numpy(dtype=float)/1e9

# Show the original data
df.plot('t_sec', 'emg_1')
plt.ylabel('Signal (mV)')
plt.show()

# High-pass filter the data, to eliminate drifts
b, a = signal.butter(5, 1/(rate/2), 'high')
df['filtered'] = signal.lfilter(b, a, df.emg_1)

# Smooth the absolute value, to obtain the level of muscle activation
df['smoothed'] = signal.savgol_filter(np.abs(df.filtered), polyorder=3,
                                      window_length=101)
```

## 查找肌肉激活的起始点和结束点

```python
threshold = 0.05
activity = df.smoothed > threshold

onset = np.where(np.diff(activity*1)==1)[0]
offset = np.where(np.diff(activity*1)==-1)[0]

# 在最初的约4秒内，滤波数据中存在启动伪影
# 因此我们剔除这些事件
onset = onset[onset>2000]
offset = offset[offset>2000]

# 确保以起始点开始 ...
if onset[0] > offset[0]:
    offset = offset[1:]
# ... 并以结束点结束
if offset[-1] < onset[-1]:
    onset = onset[:-1]

assert(len(onset)==len(offset))

# 剔除短暂的收缩，因为它们可能是伪影
min_interval = 0.5
onsets = []
offsets = []
for (start, stop) in zip(onset, offset):
    dt = (stop-start)/rate
    if dt > min_interval:
        onsets.append(start)
        offsets.append(stop)

# 将起始点和结束点从列表转换为数组
onsets = np.array(onsets)
offsets = np.array(offsets)

# 显示数据
df.plot('t_sec', 'smoothed')
plt.plot(np.r_[onsets]/rate, np.zeros_like(onsets), 'ro')
plt.plot(np.r_[offsets]/rate, np.zeros_like(offsets), 'g*')
plt.show()

# 并显示平均收缩时间
print('平均收缩时间为' +
      f'{np.mean(offsets - onsets)/rate:5.2f} (秒)')
```

#### 4. 心率变异性

```python
""" “事件”章节“心率变异性”练习解答

心率变异性估计
要读取数据，你需要 'wfdb' 包
"""

# 作者：   Thomas Haslwanter
# 日期：   2020年6月

import numpy as np
import matplotlib.pyplot as plt
import os
import wfdb

# 设置参数
data_dir = '../../data'
in_file = 'rec_1'
rate = 500          # [Hz]
nn = 10             # 计算 nn 次心跳的 HRV

# 导入数据
os.chdir(data_dir)
sig, fields = wfdb.rdsamp(in_file)
ecg = sig[:,0]
plt.plot(ecg)

# 设置 R 波检测的阈值
#threshold = plt.ginput(1)
threshold = 0.4

# 查找信号超过阈值的位置
high = ecg>threshold
onset = np.where(np.diff(high*1.)==1)[0]

# 两次心跳之间的时间
dt = 1/rate
dts = np.diff(onset)*dt

# 计算 nn 次心跳的变异性
sds = []
for ii in range(len(dts)-nn):
    sds.append(np.std(dts[ii:ii+nn]))

# 打印最小和最大变异性
print(f'最小 HRV: {np.min(sds):6.3f}')
print(f'最大 HRV: {np.max(sds):6.3f}')
```

### B.7 统计学解答

#### 1. 练习 1-4

```python
""" “统计学”章节练习解答 """

# 作者：   Thomas Haslwanter
# 日期：   2020年6月

# 导入所需包
import numpy as np
from numpy import random
import matplotlib.pyplot as plt
from scipy import stats
from typing import Tuple

def generate_and_analyze() -> Tuple:
    """任务1：生成并分析数据，并返回它们"""

    # 生成数据 ...
    np.random.seed(12345)   # 确保可重复性
    num_data = 100
    group1, group2, group2_after = {},{},{}
    group1['data'] = 8 * random.randn(num_data) + 60
    group2['data'] = 10* random.randn(num_data) + 55
    group2_after['data'] = group2['data'] + 0.25 + 1*random.randn(num_data)

    # ... 并分析它们
    group1_10 = {'data':group1['data'][:10],
                 'mean':np.mean(group1['data'][:10]),
                 'std': np.std(group1['data'][:10], ddof=1),
                 'sem': stats.sem(group1['data'][:10]) }

    group1 = {'data':group1['data'],
              'mean':np.mean(group1['data']),
              'std': np.std(group1['data'], ddof=1),
              'sem': stats.sem(group1['data']) }

    group2 = {'data':group2['data'],
              'mean':np.mean(group2['data']),
              'std': np.std(group2['data'], ddof=1),
              'sem': stats.sem(group2['data']) }

    return (group1, group1_10, group2, group2_after)

def show(data: Tuple) -> None:
    """显示带有 SD 和 SEM 的误差图，以及数据的箱线图"""

    # 解包数据
    (group1, group1_10, group2, group2_after) = data

    fig, axs = plt.subplots(1,3)

    # 前两个图显示 SD 和 SEM ...
    ylims = [30, 90]
    for ii, param in enumerate(['std', 'sem']):
        axs[ii].errorbar([1,2], [group1['mean'], group2['mean']], yerr=[group1[param], group2[param]], fmt='o g')
        axs[ii].set_xlim([0.5, 2.5])
        axs[ii].set_ylim(ylims)
        axs[ii].set_xticks([1,2])
        axs[ii].set_xticklabels(['Group1', 'Group2'])
        axs[ii].set_title('误差图: '+param)

    axs[0].set_ylabel('体重 [kg]')
    axs[1].set_yticklabels([])

    # ... 然后是箱线图
    data = [group1['data'], group2['data']]
    axs[2].boxplot(data)
    axs[2].set_xticks([1,2])
    axs[2].set_xticklabels(['Group1', 'Group2'])
    axs[2].set_ylim(ylims)
    axs[2].set_yticklabels([])
    axs[2].set_title('箱线图')

    plt.show()

def compare(data: Tuple) -> None:
    """ 比较组别 """

    # 解包数据
    (group1, group1_10, group2, group2_after) = data

    _,p = stats.ttest_ind(group1['data'], group2['data'])
    if p < 0.05:
        print('组1和组2之间存在显著差异。')
    else:
        print('组1和组2之间无显著差异。')

    _,p = stats.ttest_rel(group2['data'], group2_after['data'])
    if p < 0.05:
        print('碳水化合物饮食导致体重发生显著变化。')
    else:
        print('碳水化合物饮食未导致体重发生显著变化。')


if __name__ == '__main__':

    data = generate_and_analyze()
    show(data)
    compare(data)
```

#### 2. 步态分析

```python
""" “统计学”章节“步态分析”练习解答 """

# 作者：   Thomas Haslwanter
# 日期：   2021年4月

# 导入所需包
import numpy as np
import os
import matplotlib.pyplot as plt
from scipy import io

# 设置参数
in_dir = r'..\..\data'
file_name = 'gait.mat'

# 获取数据
in_file = os.path.join(in_dir, file_name)
data = io.loadmat(in_file)

# 从 Matlab 格式中提取数据
time = data['Gaitdata']['time'][0][0].ravel()
gait = data['Gaitdata']['kneeAngle'][0][0].ravel()
heel_strike = data['Gaitdata']['heelStrike'][0][0].ravel()

# 显示原始数据
plt.plot(time, gait)
plt.xlabel('时间 (s)')
plt.ylabel('膝关节角度')
plt.show()

# 将足跟着地信息从时间 (s) 转换为整数索引
sample_rate = 1/(time[1] - time[0])
heel_strike_idx = np.int32(np.round(heel_strike * sample_rate))

# 使一个插值周期恰好为101个点，这样我们就可以将其解释为百分比（从0到100）。
# 注意，最后一个点被包含在内，因为足跟着地也包含第一个和最后一个点
n_interp = 101

steps = []
for ii, step_length in enumerate(np.diff(heel_strike_idx)):
    steps.append(np.interp(np.arange(n_interp),
                           np.linspace(0, n_interp, step_length+1),
                           gait[heel_strike_idx[ii]:(heel_strike_idx[ii+1]+1)] ))

# 从列表转换为数组，并计算均值和标准差
data = np.array(steps)
mean = np.mean(data, axis=0)
std = np.std(data, axis=0, ddof=1)

# 显示结果
plt.plot(mean, label='均值')
plt.plot(mean + 2*std, ls='dashed', label='95%-CI')
plt.plot(mean - 2*std, ls='dashed', color='C1')
plt.legend()
plt.xlabel('步态周期 (%)')
plt.ylabel('膝关节角度 (度)')
plt.gca().margins(x=0)
out_file = 'gait.jpg'
pil_kwargs = {'quality': 90}
plt.savefig(out_file, dpi=200, pil_kwargs=pil_kwargs)
print(f'结果已保存至 {out_file}')
plt.show()

# 相同的图，但用阴影区域表示置信区间
plt.plot(mean, label='均值')
#plt.plot(mean + 2*std, ls='dashed', label='95%-CI')
#plt.plot(mean - 2*std, ls='dashed', color='C1')
plt.fill_between(np.arange(len(mean)), mean-2*std, mean+2*std,
                 alpha=0.2, label='95%-CI')
plt.legend()
plt.xlabel('步态周期 (%)')
plt.ylabel('膝关节角度 (度)')
plt.gca().margins(x=0)
out_file = 'gait.jpg'
plt.savefig(out_file, dpi=200, pil_kwargs=pil_kwargs)
print(f'结果已保存至 {out_file}')
plt.show()
```

## B.8 参数拟合解答

```python
""" “参数拟合”章节练习解答 """

# 作者：   Thomas Haslwanter
# 日期：   2021年4月

# 导入标准包
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import os

# 用于拟合
import statsmodels.formula.api as smf


def get_data(in_file: str=None) -> pd.DataFrame:
    """从 NOAA 获取关于全球 CO2 水平的数据

    参数
    ----------
        in_file : 本地存储的数据文件名。如果 'in_file' 为 'None'，
            则从网络检索数据

    返回
    ------
        df : in_data，列名为
            ['Year', 'index', 'date', 'avg', 'co2', 'trend', 'nr_days']
    """

    if in_file is None:
        # 你也可以轻松地使用来自网络的最新数据：
        print('正在从网络获取数据')

        ftp_address = 'aftp.cmdl.noaa.gov'
        remote_dir = 'products/trends/co2'
        remote_file = 'co2_mm_mlo.txt'
        local_file = 'co2.txt'

        ftp = FTP(ftp_address)
        ftp.login(user='', passwd='')
        ftp.cwd(remote_dir)

        lf = open(local_file, 'wb')
        ftp.retrbinary('RETR ' + remote_file, lf.write, 1024)
        lf.close()
        ftp.quit()

        print(f'数据已本地保存为 {local_file}')
```

### B.8 参数拟合的解决方案

```python
else:
    if os.path.exists(in_file):
        local_file = in_file
        print('使用本地数据 ')
    else:
        raise IOError(f'{in_file} 不存在！')

df = pd.read_csv(local_file, header=None, skiprows=72,
                  delim_whitespace=True)
df.columns = ['Year', 'index', 'date', 'avg', 'co2', 'trend', 'nr_days']

return df
```

```python
def polynomial_fits(data: pd.DataFrame):
    """对数据进行线性、二次和三次拟合

    Parameters
    ----------
        data : 输入数据，来自 'get_data'
    """

    p_1 = np.polyfit(data.date, data.co2, 1)
    p_2 = np.polyfit(data.date, data.co2, 2)

    # 由于大x值存在数值问题，
    # 将它们以2000为中心进行调整
    data['year2000'] = data['date']-2000
    explanation = """在x轴上具有较大偏移量的多项式拟合可能导致数值不稳定。
    为了避免这个问题，我们减去2000年的主要偏差。
    这是“归一化”过程的一部分，该过程在机器学习等领域中常用，
    以优化数值结果。 """
    print(explanation)
    p_2_year2000 = np.polyfit(data.year2000, data.co2, 2)
    p_3_year2000 = np.polyfit(data.year2000, data.co2, 3)

    # 显示二次拟合值
    print(f'\n二次拟合: {p_2}')
    print(f'以2000为中心的二次拟合: {p_2_year2000}\n')

    # 拟合多项式
    fit_x = np.linspace(np.min(data.date), np.max(data.date), 100)
    fit_x_year2000 = fit_x - 2000

    fit_y_1 = np.polyval(p_1, fit_x)
    fit_y_2 = np.polyval(p_2_year2000, fit_x_year2000)
    fit_y_3 = np.polyval(p_3_year2000, fit_x_year2000)

    # 显示数据和拟合结果
    plt.plot('date', 'co2', data=data, label='测量值')
    plt.plot(fit_x, fit_y_1, label='线性拟合')
    plt.plot(fit_x, fit_y_2, label='二次拟合')
    plt.plot(fit_x, fit_y_3, label='三次拟合')

    plt.legend()
    plt.show()
```

```python
def CIs_and_residuals(data: pd.DataFrame) -> dict:
    """使用 'statsmodels' 查找置信区间，并绘制残差图

    Parameters
    ----------
        data : 输入数据，来自 'get_data'

    Returns
    -------
        residuals : 残差的 x/y 值
    """

    # 线性拟合
    mod = smf.ols(formula='co2 ~ year2000', data=data)
    res_1 = mod.fit()
    # print(res_1.summary())

    # 如果你只想要置信区间，可以通过以下方式获取
    ci = res_1.conf_int()
    ci.columns = ['Lower', 'Upper']
    print(f'线性拟合的置信区间为 {ci}')

    # 二次拟合
    mod = smf.ols(formula='co2 ~ year2000 + I(year2000**2)', data=data)
    res_2 = mod.fit()
    print('\n二次拟合 -------------------------\n')
    print(res_2.summary())

    # 三次拟合
    mod = smf.ols(formula='co2 ~ year2000 + I(year2000**2) + I(year2000**3)',
                  data=data)
    res_3 = mod.fit()
    #print(res_3.summary())

    # 哪些是显著的？
    print('\n我们需要哪个阶数的拟合？')
    for (res, order) in zip([res_1, res_2, res_3],
                            ['线性', '二次', '三次']):
        ci = res.conf_int()
        ci.columns = ['Lower', 'Upper']
        if ci.iloc[-1].prod() < 0:
            print(f'\n{order}拟合不显著。')

    # 对于二次拟合，显示残差
    plt.plot(data.year2000, res_2.resid, '.')
    plt.title('二次拟合的残差')
    plt.show()

    # 选择一个偏移量近似恒定的范围，大约在2010年左右
    good_years = (data.year2000>4) & (data.year2000<16)

    residuals = {}
    residuals['x'] = data.year2000[good_years]
    residuals['y'] = res_2.resid[good_years]

    return residuals


# 为正弦拟合准备数据
phi = np.deg2rad(np.arange(len(sim_x))*30)
data_sine = pd.DataFrame({'phi':phi, 'sine':np.sin(phi),
'cosine':np.cos(phi), 'resid':sim_y})
```

```python
# 进行正弦拟合
mod_sine = smf.ols(formula='resid ~ sine + cosine', data=data_sine)
res_sine = mod_sine.fit()

fit = res_sine.params
amp = np.sqrt(fit.sine**2 + fit.cosine**2)
delta = np.arctan2(fit.sine, fit.cosine)

print(f'\n年度CO2变化的振幅: {amp:5.3f}')
```

```python
def sinefit(data: pd.DataFrame):
    """进行正弦拟合

    Parameters
    ----------
        data : 残差，来自 'CIs_and_residuals'
    """

    # 为正弦拟合准备数据
    phi = np.deg2rad(np.arange(len(data['x']))*30)
    data_sine = pd.DataFrame({
        'phi':phi,
        'sine':np.sin(phi),
        'cosine':np.cos(phi),
        'resid':data['y'] })

    # 进行正弦拟合
    mod_sine = smf.ols(formula='resid ~ sine + cosine', data=data_sine)
    res_sine = mod_sine.fit()

    fit = res_sine.params
    amp = np.sqrt(fit.sine**2 + fit.cosine**2)
    delta = np.arctan2(fit.cosine, fit.sine)
    offset = fit.Intercept

    # 显示数值和拟合结果
    plt.plot(phi, data['y'], '.-', label='数值')
    plt.plot(phi, offset + amp * np.sin(phi + delta), label='拟合')
    plt.legend()
    plt.show()

    print(f'\n年度CO2变化的振幅: {amp:5.3f}')
```

```python
if __name__ == '__main__':
    data_dir = '../../data'
    file_name = 'co2_mm_mlo.txt'
    in_file = os.path.join(data_dir, file_name)

    data = get_data(in_file)
    polynomial_fits(data)
    res_val = CIs_and_residuals(data)
    sinefit(res_val)
```

### B.9 频谱信号分析的解决方案

#### 1. 功率谱

清单 B.22: S9_power

```python
""" '功率谱' 练习的解决方案，章节 '频谱分析' """

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
import numpy as np
from numpy import random
import matplotlib.pyplot as plt
from scipy import stats

# 生成原始数据
t = np.arange(0, 10, 0.1)
x = np.sin(t)
fft = np.fft.fft(x)
amps = np.abs(fft)

# - FFT有许多频率分量，因为正弦波的末尾与正弦波的开头不匹配。这是某种形式的
#   “频谱泄漏”
# - 为了得到只有一个分量的FFT，我必须输入例如

# 生成信号
duration = 2*np.pi
t = np.linspace(0, duration, 100)
x = np.sin(t)

# 计算信号的功率
fft_ideal = np.fft.fft(x)
amps_ideal = np.abs(fft_ideal)

# 显示结果
plt.plot(amps_ideal**2, '*-')
plt.show()

# - 第一个值是实数，因为它与偏移量成正比。
# - 第二个和第三个值是前两个频率分量的振幅和相位。
# - 频率单位是：
df = 1/duration

print('\n练习1的解决方案 -------------------------');
print(f'前三个分量是: {fft[:3]}')
print(f'偏移量是: {amps[0]/len(x)}')
print('前两个振荡分量的振幅是: ' +
      f'{amps[1:3]}')
print('前两个分量的相位是: ' +
      f'{np.angle(fft[1:3])} (rad)')
print(f'前两个频率是: [{df, 2*df}] (Hz)')
```

#### 2. 手动编码的傅里叶变换

清单 B.23: S9_fft_handcoded

```python
""" '手动编码FFT' 练习的解决方案，章节 '频谱分析' """

# 作者:   Thomas Haslwanter
# 日期:     2020年6月

# 导入所需包
import numpy as np
from numpy import random
import matplotlib.pyplot as plt
from scipy import stats

# 输入数据
dt = 0.1
N = 100
t = np.arange(N)*dt
x = np.sin(t) + 3*np.cos(3*t)

# 手动计算DFT
F = []
for ii in range(len(t)):
    F.append(0)
    for jj in range(len(t)):
        F[-1] += x[jj] * np.exp(-2*np.pi*1j*(ii)*(jj)/len(t))
F = np.array(F)
# 计算DFT的等效、优雅方式：

n = np.arange(N)
k = np.arange(N)
n = np.atleast_2d(n)
k = np.atleast_2d(k)
dft = x @ np.exp(-2j*np.pi/N)**(n.T@k)

# 使用fft函数进行计算：
myFFT = np.fft.fft(x)

# 显示前三个值

print('\n练习2的解决方案 -------------------------');
print('手动计算的前3个FFT分量（2种方法）：');
print(F[:3])
print(dft[:3])

print('使用函数 "fft" 计算的前3个FFT分量：');
print(myFFT[:3])
```

#### 3. 你的声音

清单 B.24: S9_voice.py

```python
""" '你的声音' 练习的解决方案，章节 '频谱分析'

这个例子应该用你自己的声音来完成。
为了展示如何进行，我使用 'vowels.wav' 中的声音。
"""

# 作者:   Thomas Haslwanter
# 日期:     2021年4月

# 导入所需包
```

import numpy as np
from numpy import random
import matplotlib.pyplot as plt
from matplotlib import cm
from scipy import signal
import os
import sksound

# 设置参数
in_dir = r'..\..\data'
file_name = 'vowels.wav'

# 获取数据
in_file = os.path.join(in_dir, file_name)

# 我倾向于使用 "scikit-sound"。但也可以直接使用 scipy.io 读取数据
sound = sksound.sounds.Sound(in_file)

# 显示频谱图
plt.specgram(sound.data, NFFT=512, Fs=sound.rate, noverlap=256,
 cmap=cm.jet)
plt.xlabel('频率 (Hz)')
plt.ylabel('功率谱 ()')
plt.show()

# 选择一个单独的元音
o_sound = sound.data[265000:285000]

# 计算功率谱
f, Pxx = signal.periodogram(o_sound, fs=sound.rate)

# 显示结果
plt.semilogy(f, Pxx)

# 格式化绘图
plt.ylim(1e-6, 1e2)
plt.xlim(0, 1000)
plt.title('ooooooooh')
plt.xlabel('频率 (Hz)')
plt.ylabel('功率谱 ()')

plt.show()

### B.10 运动方程的解

对于弹簧，力与位移的关系为 $f(t) = k * x(t)$。阻尼器的相应方程为 $f(t) = r * \frac{dx(t)}{dt}$。

应用拉普拉斯变换后，它们分别变为 $F(s) = k * X(s)$ 和 $F(s) = r * s * X(s)$。

在 Voigt 元件中，两个元件并联，且 $F_{total} = F_{spring} + F_{dashpot}$。以 $F$ 为输入，$X$ 为输出，传递函数为

$$\frac{X(s)}{F(s)} = \frac{1}{k + r * s}$$

对于弹簧和阻尼器的串联连接，两个传递函数必须相乘：

$$\frac{X(s)}{F(s)} = \frac{1}{kr * s}$$

当两个 Voigt 元件串联连接时，两个传递函数必须相乘：

$$\frac{X(s)}{F(s)} = \frac{1}{k + r * s} * \frac{1}{k + r * s} = \frac{1}{k^2 + 2kr * s + r^2 * s^2}$$

```python
""" 运动方程章节习题解答 """

# 作者：   Thomas Haslwanter
# 日期：   2020年6月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
import control
from collections import namedtuple

# 定义参数
r = 2
k = 1

# 生成弹簧和阻尼器的传递函数
sys_spring = control.TransferFunction([k], [1])
sys_damper = control.TransferFunction([r,0], [1])

# 适当组合它们
voigt = 1/(control.parallel(sys_spring, sys_damper))
serial = 1/(control.series(sys_spring, sys_damper))
voigt_serial = control.series(voigt, voigt)

# 显示传递函数
print(voigt)
print(serial)
print(voigt_serial)

# 为输出指定简单名称，并指定时间轴
Response = namedtuple('Response', ['t', 'x'])
t_out = np.arange(0,10,0.1)

# 模拟这三个系统的阶跃响应
r_voigt = Response(*control.step_response(voigt, t_out))
r_serial = Response(*control.step_response(serial, t_out))
r_voigt_serial = Response(*control.step_response(voigt_serial, t_out))

# 绘制解
plt.plot(r_voigt.t, r_voigt.x, label='Voigt')
plt.plot(r_serial.t, r_serial.x, label='串联')
plt.plot(r_voigt_serial.t, r_voigt_serial.x, label='Voigt-串联')

plt.legend()
plt.xlabel('时间 [秒]')
plt.ylabel('系统响应')
plt.show()
```

### B.11 实用编程工具的解

#### 清单 B.26: PySimpleGUI.py

```python
""" 编程工具章节习题解答

演示将 Matplotlib 图形嵌入 PySimpleGUI 窗口的一种方法。

基本步骤是：
 * 创建画布元素
 * 布局表单
 * 显示表单
 * 在画布上绘制图形

基于以下信息：
https://matplotlib.org/3.1.0/gallery/user_interfaces/embedding_in_tk_sgskip.html
"""

# 作者：   Thomas Haslwanter
# 日期：   2020年6月

# 导入所需包
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
import PySimpleGUI as sg


def make_sine(amp, freq, duration=2, dt=0.01):
    """生成一个带有正弦波的 Matplotlib 图形"""

    t = np.arange(0, duration, dt)
    omega = 2 * np.pi * freq
    x = amp * np.sin(omega * t)
    return t, x


def draw_figure(canvas, figure, loc=(0, 0)):
    """ Matplotlib 辅助代码 """

    graph = FigureCanvasTkAgg(figure, master=canvas)
    graph.draw()
    listbox = graph.get_tk_widget()
    listbox.pack(side='top', fill='both', expand=1)
    return graph

if __name__ == '__main__':
    # 制作第一个图
    t, x = make_sine(amp=1, freq=1)
    fig, ax = plt.subplots(1,1)
    ax.plot(t,x)

    ax.set_xlabel('时间 [秒]')
    ax.set_ylabel('正弦波')
    figure_x, figure_y, figure_w, figure_h = fig.bbox.bounds

    # 如果没有下面这行，我在我的 Linux 系统上会遇到那个不祥的错误
    # _tkinter.TclError: bad screen distance "640.0"
    # 由于我在 Google 上没有找到关于该错误的近期参考，
    # 我只是在这里覆盖了设置
    (figure_w, figure_h) = (600, 400)

    # 定义窗口布局
    layout = [[sg.Text('GUI 演示', font='Any 18')],
              [sg.Canvas(size=(figure_w, figure_h), key='canvas')],
              [sg.Text('振幅 '), sg.InputText('1')],
              [sg.Text('频率'), sg.InputText('1')],
              [sg.Button('确定'), sg.Button('取消')] ]

    # 创建表单并在没有绘图的情况下显示它
    window = sg.Window('演示应用 - 将 Matplotlib 嵌入 PySimpleGUI',
                       layout, finalize=True)

    # 将绘图添加到窗口
    graph = draw_figure(window['canvas'].TKCanvas, fig)

    event, values = window.read()
    while event == '确定':
        # 使用新参数更新图形，直到
        # 用户点击“取消”
        amp = np.float(values[0])
        freq = np.float(values[1])
        t_new, x_new = make_sine(amp, freq)

        ax.cla()
        ax.plot(t_new, x_new)
        graph.draw()

        event, values = window.read()
    else:
        window.close()
```

# 附录 C

## 缩写

- **1D** 一维
- **2D** 二维
- **ASCII** 美国信息交换标准代码
- **ARMA** 自回归移动平均（谱密度估计方法）
- **BMI** 身体质量指数
- **CDF** 累积分布函数
- **CI** 置信区间
- **CQ** 代码量化（源代码位于文件夹 `sapy/src/code_quantlets`）
- **dB** 分贝（对数增益因子）
- **DFT** 离散傅里叶变换
- **DSP** 数字信号处理
- **ECG** 心电图
- **EMG** 肌电图
- **FFT** 快速傅里叶变换
- **FIR** 有限脉冲响应
- **GUI** 图形用户界面
- **HTML** 超文本标记语言
- **Hz** 赫兹（频率单位）
- **IDE** 集成开发环境
- **IIR** 无限脉冲响应
- **IMU** 惯性测量单元
- **IO** 输入/输出
- **IQR** 四分位距
- **JPG/JPEG** 联合图像专家组
- **KDE** 核密度估计
- **ML** 机器学习
- **MS** 微软
- **LOESS** 局部回归
- **LOWESS** 局部加权散点图平滑
- **NAN** 非数字
- **PDF** 便携式文档格式或概率密度函数（应根据上下文明确是哪种含义）
- **PNG** 可移植网络图形
- **PPF** 百分位点函数
- **RGB** 红-绿-蓝（彩色图像中的堆叠顺序）
- **RMS** 均方根
- **SQL** 结构化查询语言
- **SD** 标准差
- **SE** 结构元素
- **SEM** 均值标准误差
- **SS** 平方和
- **STFT** 短时傅里叶变换
- **SVG** 可缩放矢量图形
- **SVR** 支持向量回归
- **TIFF** 标记图像文件格式
- **WAV** WAV 波形音频文件格式

# 附录 D

## 网络资源

- **anaconda** https://www.anaconda.com/products/individual
- **astroem 和 murray：反馈系统** http://www.cds.caltech.edu/~murray/amwiki 关于控制系统的免费在线书籍
- **bokeh** https://bokeh.org/
- **control** https://python-control.readthedocs.io/
- **ffmpeg** http://ffmpeg.org
- **git** https://git-scm.com/
- **github** https://github.com/
- **gohlke** http://www.lfd.uci.edu/~gohlke/pythonlibs/
- **ipython** http://ipython.org/
- **julius o smith III：DSP 书籍** https://ccrma.stanford.edu/~jos/ 关于 FFT 基础和应用的免费在线书籍
- **jupyter** https://jupyter.org/
- **matplotlib** https://matplotlib.org/
- **numpy** https://numpy.org/devdocs/
- **OpenCV** https://opencv.org/
- **pandas** https://pandas.pydata.org/docs/
- **plotly** https://plot.ly/
- **pycharm** https://www.jetbrains.com/pycharm/
- **pypi** https://pypi.org/
- **pyqtgraph** http://pyqtgraph.org/
- **pysimplegui** https://github.com/PySimpleGUI/PySimpleGUI
- **pytest** https://docs.pytest.org

python https://www.python.org/

python 教程 https://docs.python.org/3/tutorial/

python 风格指南 https://pep8.org/

real python https://realpython.com/

正则表达式 - 速查表 https://www.debuggex.com/cheatsheet/regex/python

正则表达式 http://www.regular-expressions.info/

scikit-image https://scikit-image.org/

scikit-learn https://scikit-learn.org/

scikit-sound http://work.thaslwante.at/sksound/html/

scipy https://www.scipy.org/

scipy 讲义 https://scipy-lectures.org/

spyder https://www.spyder-ide.org/

stackoverflow https://stackoverflow.com/

sapy https://github.com/thomas-haslwanter/sapy

tortoisegit https://github.com/TortoiseGit/TortoiseGit

visual studio code https://code.visualstudio.com/

wing http://www.wingware.com/

winpython https://winpython.github.io/

## 索引

- **A**
  - Alpha 混合, 96
  - Anaconda, 8
  - 数组, 14
  - 衰减, 72
  - 自相关, 114

- **B**
  - 后端, 57
  - 最佳拟合, 143
  - 双变量数据, 67
  - 波特图, 185
  - B样条, 92

- **C**
  - 百分位数, 124
  - 代码版本控制, 197
  - 编码标准, 21
  - 决定系数, 140
  - 复数, 4
  - 置信区间, 128
    - 线性回归参数, 149
  - 约定, 2
  - 卷积, 75, 116
  - 卷积定理, 171
  - 相关系数, 139
  - 互相关, 112

- **D**
  - 阻尼器, 181
  - 数据显示, 53
  - 数据框, 15
  - 数据输入, 41
  - 调试器, 197
  - 分贝, 72
  - 抽取, 117, 118
  - 设计矩阵, 145
  - 字典, 14
  - 微分, 86
    - 中心差分, 87
    - 三次, 87
    - 一阶差分, 86
    - Savitzky–Golay, 84

- **E**
  - 肌电图 (EMG), 103, 120
  - 欧拉公式, 4, 160
  - 事件检测, 105
  - 事件
    - 一维, 105
  - Excel, 45

- **F**
  - 滤波器
    - 巴特沃斯, 86
    - 直接形式 I, 76
    - 指数平均, 75
    - 有限脉冲响应 (FIR), 73
    - 无限脉冲响应 (IIR), 75
    - 线性, 78
    - 线性时不变 (LTI), 73
    - 中值, 78
    - 形态学, 78, 100
    - 移动平均, 74
    - 非因果, 82
    - Savitzky–Golay, 84
    - 二维, 96
  - 有限脉冲响应 (FIR), 73
  - 一阶滞后, 181
  - 拟合
    - 圆, 148
    - 直线, 146
    - 线性模型, 144
    - 非线性函数, 152
    - 参数, 139
    - 多项式, 146
    - 正弦, 147
  - 傅里叶变换
    - 卷积, 171
    - 互相关, 172
    - 离散傅里叶变换 (DFT), 164
    - 快速傅里叶变换 (FFT), 165
    - 傅里叶积分, 159
    - 傅里叶级数, 162
    - 短时傅里叶变换 (STFT), 172
    - 零填充, 165
  - 频率, 94
  - 频率响应, 80

- **G**
  - 增益, 72
  - 高斯分布, 126
  - Git, 197
  - Github, 197
  - 图形用户界面 (GUI), 200

- **H**
  - 高度显著差异, 129
  - 直方图, 94
  - 假设检验, 132, 151

- **I**
  - 图像
    - 闭运算, 100
    - 彩色, 96
    - 膨胀, 100
    - 腐蚀, 100
    - 滤波, 97
    - 灰度, 96
    - 开运算, 100
    - 红绿蓝 (RGB), 96
  - 脉冲, 80
  - 脉冲响应, 80
  - 索引, 15
  - 无限脉冲响应 (IIR), 75
  - 集成开发环境 (IDE), 30
  - 积分, 87
  - 截距, 144
  - 插值, 117, 118
    - 三次, 119
    - 线性, 118
    - 样条, 119
  - 四分位距 (IQR), 125
  - IPython, 24
    - 个性化, 30
    - 技巧, 37

- **J**
  - Jupyter
    - notebook, 26
    - Qt Console, 26

- **K**
  - 核密度估计, 94

- **L**
  - 拉普拉斯变换, 179
    - 离散, 187
  - 泄漏积分器, 76
  - 最小二乘估计, 144
  - 线性模型
    - 完全确定, 142
    - 过确定, 143
  - 线性回归, 145
  - 线性时不变 (LTI), 73, 177
  - 列表, 13
  - 局部索引, 106
  - Loess, 90
  - 逻辑索引, 105
  - Lowess, 90

- **M**
  - 机器学习, 191
    - 分类, 191
    - 回归, 194
  - 从 Matlab 输入数据, 46
  - Matplotlib, 56
  - 矩阵乘法, 3
  - 均值, 124
  - 中位数, 124
  - 肌肉建模, 181
  - 模块, 12
  - 形态学操作
    - 膨胀, 100
    - 腐蚀, 100
  - 多变量数据, 68

- **N**
  - 正态分布, 126
  - 信号归一化, 115
  - 零假设, 132
  - Numpy, 8
  - 奈奎斯特定理, 5, 82

- **O**
  - 普通最小二乘法 (OLS), 144
  - 振荡器
    - 阻尼, 182

- **P**
  - Pandas, 18
  - 皮尔逊相关系数, 140
  - 百分位数, 124
  - 周期图, 169
  - 图表
    - 箱线图, 65
    - 误差线, 65
    - 直方图, 64
    - 交互式, 59
    - 散点图, 63
    - 曲面图, 68
    - 三维, 68
    - 单变量数据, 63
    - 线框图, 68

- **功率**
  - 功率谱, 169
    - Bartlett 方法, 171
    - 单边, 167
  - 概率密度函数 (PDF), 126
  - Pylab, 57
  - Pyplot, 56
  - Pyqtgraph, 202
  - PySimpleGUI, 200
  - Python, 7
    - 替代方案, 38
    - 数据结构, 13
    - 分布, 7
    - 文档, 21
    - 安装, 9
    - 集成开发环境 (IDEs), 33
    - 绘图, 55
    - 资源, 11
    - 技巧, 36

- **Q**
  - Qt Console, 27
  - 四分位数, 124

- **R**
  - 范围, 124
  - 正则表达式, 44
  - 仓库, 6
  - 残差, 144
  - 版本控制, 197

- **S**
  - 样本标准差, 126
  - 标量积, 3
  - 缩放, 73
  - Scipy, 8
  - 短时傅里叶变换 (STFT), 172
  - 信号
    - 数字, 4
    - 离散, 4
  - 显著性, 151
  - 显著差异, 129, 131
  - 切片, 15
  - 平滑
    - loess, 90
    - lowess, 90
    - 移动平均, 74
    - Savitzky–Golay, 84
  - 频谱分析, 157
  - 频谱密度, 169
  - 频谱图, 173
  - 频谱, 165
  - 样条, 91, 118
  - 标准差, 126
    - 样本, 126
  - 标准误, 130
  - 标准正态分布, 127
  - 统计学, 123
  - 阶跃响应, 80
  - 结构元素, 97, 100
  - 结构化数组, 48
  - 叠加, 73

- **T**
  - 测试, 198
    - nose, 199
    - 单侧, 133
    - PyTest, 199
    - 双侧, 133
    - unittest, 199
  - 时不变性, 73
  - Tortoisegit, 198
  - 传递函数, 72
  - 变换
    - 傅里叶, 157
    - 拉普拉斯, 179
  - 三角学, 4
  - T检验
    - 独立样本, 134
  - 元组, 14

- **V**
  - 方差, 126
  - 向量, 14
  - 版本控制, 197
    - 代码版本控制, 197
  - Voigt单元, 181

- **W**
  - Welch 周期图, 170
  - Wing, 35
  - WinPython, 8

- **Z**
  - Z分布, 127
  - Z变换, 187