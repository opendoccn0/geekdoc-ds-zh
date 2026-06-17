

## Python 探索大学数学


# 前言

## 动机

Python如今可以说是世界上最受欢迎的编程语言，这得益于其平缓的学习曲线、清晰的语法、丰富的开源库以及活跃的在线支持社区。在过去的十年里，Python编程已成为雇主们高度渴求的技能，不仅在STEM和ICT领域，而且在任何涉及数据的行业都是如此。因此，Python如今已被整合到世界各地的学校和大学课程中，也就不足为奇了。

典型的大学数学课程会包含一些编程元素，通常是在一个独立的模块中。然而，根据我在几所英国大学的教学经验，学生们常常将编程视为与典型的“纸笔”模块截然不同的另一个模块。

在我看来，这是一种极其不健康的观点，因为与纯粹的纸笔方法相比，编程通常能帮助我们更扎实地理解数学。诚然，大学数学的大部分内容是由定理和证明驱动的，Python确实不能证明定理。然而，Python赋予我们力量和自由去窥探未知，引导我们形成那些原本难以构想的深刻猜想。

因此，我受到启发，想要编写一本与Python深度融合的数学教材，而不是另一本附带一些数学示例的Python教科书。本书的精神是数学探索与研究。我希望向学生展示，Python可以通过以下方式极大地丰富我们对数学的理解：

- *计算*：即时执行复杂的计算和数值模拟；
- *可视化*：通过图形、交互式绘图和动画来演示关键定理；
- *拓展*：将数值发现作为灵感，提出更深入、更普遍的猜想。

## 本书适合谁？

我为所有数学学习者编写了这本书，主要读者是那些好奇Python如何能增强他们对大学核心材料理解的数学本科生。我选择的主题代表了学生在大学一、二年级通常学习内容的数学之旅。因此，本书也可以作为高中生了解大学数学样貌的预览。

此外，我希望这本书也能让那些希望将编程融入课程的数学讲师和教师受益。我希望能说服教育工作者，编程可以成为任何数学模块中有意义的一部分。

## 结构

本书涵盖的主题大致包括*分析、代数、微积分、微分方程、概率与统计*。每章以该主题的简要概述和必要的背景知识开始，随后是一系列问题，借助简洁注释的Python程序来探讨关键概念和重要定理。所有代码均可在线下载。

在每节的末尾，我提供了一个*讨论*部分，深入探讨该主题。每章末尾还有若干练习题（大多数涉及编码）。

## 预备知识

在编程知识方面，本书不要求你是Python的高级用户。另一方面，Python的完全初学者可能难以理解给出的代码。我建议读者应具备最基本的编程知识（例如，知道*for*循环的作用）。

为完整起见，我包含了一个名为*Python 101*（附录A）的部分，其中提供了安装Python的说明，并指明了可以帮助任何人快速上手Python的参考资料。

在数学知识方面，我不假设任何大学水平的数学知识。熟悉标准A-Level数学（或同等水平）内容的学生应该能够理解本书中的数学讨论。

## 致谢

我非常感谢早期审稿人提供的大量意见，他们中的许多人是我所在部门——华威数学研究所的学生。他们是：

- Maleeha Ahmad
- Michael Cavaliere
- Carl Beinuo Guo
- Rachel Haddad
- Trinity Jinglan Hu
- Rachel Siyi Hong
- Kornel Ipacs
- Kit Liu
- William Mau
- Ben Middlemass
- Kush Patel
- Payal Patel
- Safeeyah Rashid
- Danny Robson
- Zac Ruane
- Reduan Soroar
- Kyle Thompson
- Ben Wadsworth
- Jiewei Xiong

我还要感谢Springer团队的支持。特别感谢Richard Kruel对我的想法的信任和他坚定不移的鼓励。

Siri Chongchitnan
考文垂，英国

# 代码

## a) 下载和使用代码

所有代码可从以下地址下载

https://github.com/siriwarwick/book

我们将使用**Python 3**（最好是3.9或更高版本）进行编码。要查看你拥有的版本，请参见下面的代码框。如果你没有安装Python，请参见附录A。

运行Python程序的方法有很多，但默认情况下，我假设你使用的是**JupyterLab**（或**Jupyter Notebook**）。你将处理扩展名为.ipynb的文件。有关Jupyter IDE（集成开发环境）的更多信息，请参见https://jupyter.org。

Jupyter有替代的IDE，例如：

- IDLE（随Python发行版标准提供）；
- Spyder (https://www.spyder-ide.org)；
- PyCharm (https://www.jetbrains.com/pycharm)；
- Replit (https://replit.com)。

如果你更喜欢这些IDE，你将处理扩展名为.py的文件。

代码和注释将以如下所示的灰色框给出。代码在右侧，解释在左侧。

```
filename.ipynb (用于检查Python版本)

让我们检查你的Python版本 | from platform import python_version
| python_version()
```

## b) 关于%matplotlib

我们经常会使用这行代码

```
%matplotlib
```

使任何绘图变为交互式（而不是通常的静态“内联”绘图）。GUI窗口中的缩放和平移按钮将特别有用。要返回静态绘图，请使用命令：

```
%matplotlib inline
```

%matplotlib是所谓的“魔法”命令¹之一，它只在Jupyter环境中有效，而在标准Python中无效。

如果你在只使用%matplotlib时遇到困难，请尝试在一个空单元格中运行这行代码

```
%matplotlib -l
```

（破折号后面是一个小写字母L）。这应该会列出你机器上所有可用的图形后端。选择一个适合你的。例如，如果qt在列表中，请将%matplotlib替换为

```
%matplotlib qt
```

> ¹ 有关魔法命令的更多信息，请参见https://ipython.readthedocs.io/en/stable/interactive/magics.html

## c) 编码风格

每个人都有自己的编码风格。我在本书中展示的代码只是解决问题的众多方法之一。考虑到本书的目的和读者群体，我尽量减少了特殊包和巧妙单行代码的使用，而是更注重代码的可读性。特别是，我没有使用 `if __name__ == "__main__"`: 这种惯用写法。我在本书中的目标是展示，掌握Python的基础知识能极大地帮助我们深入探索数学领域。

简而言之，*书中展示的每一段代码都可以在某些方面进行改进*。

需要注意的是：随着本书出版后Python新版本的发布，某些代码可能会产生警告甚至错误。如果你觉得代码有些不对劲，请查看本书的GitHub页面以获取可能的更新。

## d) 联系方式

评论、勘误和改进建议可以发布在本书GitHub的讨论区：

https://github.com/siriwarwick/book/discussions

或通过电子邮件发送至 siri.chongchitnan@warwick.ac.uk。无论哪种方式，我都很乐意收到您的来信。

# 所有代码及简要说明

所有代码（.ipynb 和 .py 文件）均可从 https://github.com/siriwarwick/book 下载。

| 章节 | 文件名 | 代码功能 |
|---|---|---|
| 1. 分析 | 1.3 | sequence-convergence.ipynb | 绘制序列各项的图像 |
| | 1.4 | series-convergence.ipynb | 绘制级数部分和的图像 |
| | 1.5 | harmonic.ipynb | 演示调和数 $H_n$ 近似等于 $\ln n + \gamma$ |
| | 1.6 | fibonacci.ipynb | 演示斐波那契数列 $F_n$ 的增长速度与 $\phi^n$（其中 $\phi$ 是黄金比例）相似 |
| | 1.7 | continuity.ipynb | 使用 ipywidgets 滑块（仅限 Jupyter）探索连续性的 $\epsilon$-$\delta$ 定义 |
| | | continuityslider.ipynb | - Matplotlib 滑块 |
| | 1.8 | thomae.ipynb | 绘制 Thomae 函数的图像 |
| | 1.9 | bisection.ipynb | 执行二分法求根 |
| | 1.10 | differentiation.ipynb | 执行数值微分（前向欧拉法） |
| | 1.12 | counterexample.ipynb | 展示函数 $f(x) = x + 2x^2 \sin(1/x)$ 一个反直觉的性质，显示其在原点附近的行为 |
| 2. 微积分 | 2.2 | Eh.ipynb | 绘制数值微分（前向差分）的误差 $E(h)$ 随步长 $h$ 变化的图像 |
| | 2.3 | taylor.ipynb | 绘制一个函数及其不同阶数的泰勒级数 |
| | 2.4 | taylorthm.ipynb | 绘制泰勒级数近似的误差 $R_N$ 随阶数 $N$ 变化的图像 |
| | 2.5 | weierstrass.ipynb | 绘制魏尔斯特拉斯函数的图像 |
| | 2.6 | trapezium.ipynb | 绘制数值积分（梯形法则）的误差 $E(h)$ 随步长 $h$ 变化的图像 |
| | 2.7 | simpson.ipynb | 绘制数值积分（辛普森法则）的误差 $E(h)$ 随步长 $h$ 变化的图像 |
| | 2.8 | improper.ipynb | 绘制反常积分数值积分的误差图像 |
| | 2.9 | fourier.ipynb | 绘制给定函数的傅里叶级数（至 $n$ 项） |
| 3. 向量微积分 | 3.2 | cycloid.ipynb | 从滚动的轮子生成摆线 |
| | 3.3 | ellipse.ipynb | 计算椭圆的周长并与拉马努金近似公式进行比较 |
| | 3.4 | curvature.ipynb | 绘制 $\mathbb{R}^2$ 中的参数曲线及其曲率 $\kappa$ |
| | 3.5 | torsion.ipynb | 绘制 $\mathbb{R}^3$ 中的参数曲线及其挠率 $\tau$ |
| | 3.6 | quadrics.ipynb | 可视化一族二次曲面 |
| | 3.7 | surfacearea.ipynb | 计算椭球面（部分）的面积 |
| | 3.8 | grad.ipynb | 绘制三维曲面及其等高线 |
| | 3.9 | div.ipynb | 演示散度定理 |
| | 3.10 | curl.ipynb | 演示斯托克斯定理（针对一族曲面） |
| 4. 微分方程 | 4.3 | odesolver.ipynb | 数值求解一阶常微分方程并绘制结果 |
| | 4.4 | pendulum.ipynb | 通过求解二阶常微分方程来制作单摆动画 |
| | 4.5 | doublependulum.ipynb | 通过求解常微分方程组来制作（混沌的）双摆动画 |
| | 4.6 | lorenz.ipynb | 制作洛伦兹系统动画，展示奇异吸引子 |
| | 4.7 | logistic.ipynb | 绘制逻辑斯蒂映射的分岔图 |
| | 4.8 | mandelbrot.ipynb | 绘制曼德博集合 |
| | 4.8 | mandelbrot3D.ipynb | 可视化曼德博集合与逻辑斯蒂映射之间的联系 |
| | 4.9 | heat.ipynb | 制作一维热传导方程解的动画 |
| | 4.10 | wave.ipynb | 制作二维波动方程解的动画 |
| 5. 线性代数 | 5.3 | planes.ipynb | 将线性方程组可视化为 $\mathbb{R}^3$ 中的平面 |
| | 5.4 | solvetimes.ipynb | 绘制求解线性系统所需时间随矩阵维度变化的图像 |
| | 5.5 | transformation.ipynb | 将 $2 \times 2$ 矩阵可视化为几何变换 |
| | 5.6 | eigshow.ipynb | 通过一个游戏可视化 $2 \times 2$ 矩阵的特征向量和特征值 |
| | 5.7 | diagonalise.ipynb | 将矩阵对角化可视化为一系列 3 个变换 |
| | 5.8 | svd.ipynb | 对图像执行奇异值分解 |
| | 5.9 | ranknullity.ipynb | 可视化秩-零化度定理 |
| | 5.10 | gramschmidt.ipynb | 绘制通过格拉姆-施密特过程得到的勒让德多项式 |
| 6. 群论 | 6.3 | cayley.ipynb | 生成群的凯莱表 |
| | 6.4 | dihedral.ipynb | 将二面体群可视化为多边形的旋转和反射 |
| | 6.5 | permutation.ipynb | 生成置换群的凯莱表 |
| | 6.6 | quaternion.ipynb | 使用四元数绕 $\mathbb{R}^3$ 中的轴旋转一个点 |
| | 6.7 | inversewheel.ipynb | 使用模 $n$ 的乘法逆元对在圆内生成一个有趣的图案 |
| | 6.8 | crt.ipynb | 可视化一对同余方程的解 |
| | 6.9 | legendre.ipynb | 可视化二次互反律 |
| | 6.10 | pnt.ipynb | 可视化素数定理 |
| | 6.12 | zetaanim.ipynb | 制作临界线 $\text{Re}(s) = \frac{1}{2}$ 在黎曼 zeta 函数下的像的动画 |
| 7. 概率论 | 7.4 | pascal.ipynb | 生成模 2 的帕斯卡三角 |
| | 7.5 | coin1.ipynb | 模拟多次抛硬币，并绘制观察到的正面次数分布 |
| | | coin2.ipynb | 绘制多次抛硬币中特定序列首次出现的分布 |
| | 7.6 | birthday.ipynb | 模拟生日问题 |
| | 7.7 | montyhall.ipynb | 模拟蒙提霍尔问题 |
| | 7.8 | normal.ipynb | 模拟高尔顿板（可视化正态分布） |
| | 7.9 | poisson.ipynb | 模拟在网格中随机散点，并绘制每个方格内点数的分布 |
| | 7.10 | montecarlo.ipynb | 绘制蒙特卡洛积分的相对误差随使用的随机点数变化的图像 |
| | 7.11 | buffon.ipynb | 模拟布丰投针问题 |
| 8. 统计学 | 8.3 | CLT.ipynb | 通过从给定分布中抽样来演示中心极限定理 |
| | 8.4 | ttest.ipynb | 绘制小样本中总体均值的分布，并执行单样本 t 检验 |
| | 8.5 | chi2test.ipynb | 绘制分类数据的观测频率和期望频率，并执行 χ² 检验 |
| | 8.6 | regression.ipynb | 绘制通过数据点的回归线，并演示辛普森悖论 |
| | 8.7 | bivariate.ipynb | 绘制二元正态分布及其等高线椭圆 |
| | 8.8 | randomwalk.ipynb | 生成一维随机游走，并绘制平均行进距离随时间步长变化的图像 |
| | 8.9 | bayesian.ipynb | 绘制贝叶斯推断的先验分布和后验分布 |
| | 8.10 | clustering.ipynb | 执行 k-means 聚类 |
| | | classification.ipynb | 执行 k-近邻 (kNN) 分类 |

# 可视化配方

| 配方 | 章节 | 代码 |
|---|---|---|
| **绘图** | | |
| 使用不同线型绘图 | 1.3 | sequence-convergence.ipynb |
| 绘制大量曲线，并实现颜色渐变 | 2.3 | taylor.ipynb |
| $\mathbb{R}^2$ 中的双面板图 | 1.5 | harmonic.ipynb |
| 绘制 $\mathbb{R}^2$ 和 $\mathbb{R}^3$ 中的参数曲线和曲面 | 3.1 | 见正文 |
| 绘制极坐标曲线 | 3.1 | 见正文 |
| 使用 *Plotly* 在 $\mathbb{R}^3$ 中绘图 | 5.3 | planes.ipynb |
| $\mathbb{R}^3$ 中的三面板图 | 5.9 | ranknullity.ipynb |
| 将 $\mathbb{R}^2$ 中的一个面板与 $\mathbb{R}^3$ 中的一个面板并排绘制 | 3.8 | grad.ipynb |
| 绘制三维曲面及其等高线 | 3.8 | grad.ipynb |
| 为曲线下方区域着色 | 8.4 | ttest.ipynb |
| 绘制填充多边形 | 6.4 | dihedral.ipynb |
| **滑块** | | |
| 控制 $\mathbb{R}^2$ 中绘图的滑块 | 1.7 | continuityslider.ipynb |
| 控制 $\mathbb{R}^3$ 中绘图的滑块 | 3.6 | quadrics.ipynb |
| 一个滑块控制两个 $\mathbb{R}^2$ 中的绘图 | 3.4 | curvature.ipynb |
| 一个滑块控制两个绘图，一个在 $\mathbb{R}^2$ 中，一个在 $\mathbb{R}^3$ 中 | 3.5 | torsion.ipynb |
| | 8.7 | bivariate.ipynb |
| 两个滑块控制一个 $\mathbb{R}^2$ 中的绘图 | 2.5 | weierstrass.ipynb |
| **热图** | | |
| 热图 + 矢量场 + 滑块（在 $\mathbb{R}^2$ 中） | 3.9 | div.ipynb |
| 热图 + 滑块（极坐标） | 3.10 | curl.ipynb |
| **动画** | | |
| $\mathbb{R}^2$ 中的动画 | 4.4 | pendulum.ipynb |
| | 4.9 | heat.ipynb |
| 带有两个 $\mathbb{R}^2$ 面板的动画 | 6.12 | zetaanim.ipynb |
| $\mathbb{R}^3$ 中的动画 | 4.6 | lorenz.ipynb |
| | 4.10 | wave.ipynb |
| **矩阵可视化** | | |
| 显示带有颜色编码元素的矩阵 | 6.3 | cayley.ipynb |
| | 4.8 | mandelbrot.ipynb |
| 读取图像文件 | 5.8 | svd.ipynb |
| **数据可视化** | | |
| 使用 *Matplotlib* 绘制直方图 | 7.5 | coin1.ipynb |
| 使用 *Seaborn* 绘制直方图 | 8.3 | CLT.ipynb |
| 在散点图中拟合一条直线 | 7.10 | montecarlo.ipynb |
| 从文件读取数据并存储为 *Pandas* 数据框 | 8.6 | regression.ipynb |
| 将数据写入文件 | 8.7 | 见正文 |
| 使用 *Scikit-learn* 根据分类为二维区域着色 | 8.10 | classification.ipynb |

## 第一章

## 分析

*实分析*是研究实数及其之间映射（*即*函数）的学科。分析为微积分奠定了坚实基础，而微积分又推动了数学其他分支的发展。分析的主要特点是其*严谨性*，这意味着分析中的每个概念都通过逻辑陈述精确定义，无需依赖图形。

分析这门学科让许多大学新生感到与中学数学的教学方式大相径庭。其以证明为核心的特性可能会让一些学生感到难以适应。在本章中，我们将探讨如何利用Python来帮助我们可视化和理解分析中的关键概念。

除了实数，分析中的主要研究对象还包括序列、级数和函数。我们将首先介绍如何在Python中表示和操作这些对象。接着，我们将概述分析中的一些关键定理，并展示Python如何帮助我们更深入地理解这些定理。我们将侧重于理解和可视化定理本身，而非其证明过程。本章所讨论定理的证明过程可以在优秀的分析教材中找到，我们推荐[10, 20, 91, 143, 189]。

### 1.1 NumPy与Matplotlib基础

NumPy是数学计算中不可或缺的Python库。你所熟悉的大多数数学对象和运算都是NumPy的一部分。同样不可或缺的是Matplotlib库，它是使用图形和动画进行数学可视化的关键。标准做法是在代码开头使用以下两行同时导入NumPy和Matplotlib。

```
import numpy as np
import matplotlib.pyplot as plt
```

### 1.2 分析的基本概念

#### 序列

序列 $(a_n)$ 就是一系列数字，其中下标 $n = 1, 2, 3 \dots$ 标记了每一项出现的顺序。例如，序列 $(a_n) = \left(\frac{1}{n^2}\right)$ 包含项 $a_1 = 1$, $a_2 = \frac{1}{4}$, $a_3 = \frac{1}{9}$ 等等。括号表示法 $(a_n)$ 表示整个序列，而 $a_n$ 表示序列中的单个项。

序列可以是有限的，例如，$(a_n)_{n=1}^5 = 1, \frac{1}{4}, \frac{1}{9}, \frac{1}{16}, \frac{1}{25}$。然而，在分析中，我们主要关注的是无限序列 $(a_n)_{n=1}^\infty$ 的行为。

序列很容易表示为NumPy数组，这是Python中最有用的对象之一（另一种方法是使用列表，我们稍后会讨论）。当然，我们无法在Python中存储无限长的数组。但只要数组足够长，通常就足以揭示无限序列的某些行为特征。

通常需要创建两个给定数字之间等间距的数字序列（换句话说，一个等差数列）。这样的序列可以使用NumPy的`linspace`命令轻松创建：

```
np.linspace(第一个元素, 最后一个元素, 元素个数)
```

第三个参数是可选的。如果未提供，默认值为50个元素，在第一个和最后一个元素之间等间距分布。值得注意的是这里的术语：序列中的每一项都可以对应NumPy数组中的一个元素。`linspace`对于绘制图形特别有用，因为我们通常希望沿x轴取等间距的点。

同样的序列也可以使用`arange`命令创建，其形式为：

```
np.arange(第一个元素, >最后一个元素, 步长)
```

其中 $>最后一个元素$ 表示任何大于最后一个元素的数，但不超过 $最后一个元素 + 步长$。这是因为，按照惯例，`arange`的第二个参数不包含在`arange`数组中。实际上，只需选择一个略大于所需最终元素的数字即可。第三个参数是可选的，默认值 = 1。

如果你想通过手动指定每个元素来创建一个短序列，请使用以下语法：

```
np.array([元素1, 元素2, ..., 最后一个元素])
```

以下是一些如何在Python中创建序列以及使用数组操作获得新序列的示例。

| 将序列创建为数组 | |
| --- | --- |
| 标准头（用于本页所有代码） | import numpy as np |
| 从0到5的100个等间距值 | np.linspace(0, 5, 100) |
| $(a_n) = 3, 4, 5, \dots, 99$ | a_n = np.arange(3, 100) |
| $(b_n) = 3, 5, 7, \dots, 99$ | b_n = np.arange(3, 99.1, 2) |
| $(c_n) = \frac{1}{3}, \sqrt{2}, \pi$ | c_n = np.array([1/3, np.sqrt(2), np.pi]) |
| $(d_n) = 100$ 项，全为0。 | d_n = np.zeros(100) |
| $(e_n) = 100$ 项，全为0.7。 | e_n = np.full(100, 0.7) |

| 数组操作 | |
| --- | --- |
| 加法和标量乘法 | |
| $(x_n) = (2a_n - 5)$ | x_n = 2*a_n - 5 |
| $(y_n) = (a_n + x_n)$ | y_n = a_n + x_n |
| 乘法和除法 | |
| $(x_n y_n)$ | x_n*y_n |
| $(2/x_n)$ | 2/x_n |
| $(x_n/y_n)$ | x_n/y_n |
| 幂运算 | |
| $(x_n^3)$ | x_n**3 |
| $(3^{x_n})$ | 3**x_n |

| 其他有用的数组命令 | |
| --- | --- |
| 数组 $x_n$ 中的元素数量 | len(x_n) |
| 数组的形状 | x_n.shape |
| 通过索引调用 $(x_n)$ 的元素 | |
| 第一个元素 | x_n[0] |
| 第五个元素 | x_n[4] |
| 最后一个元素 | x_n[-1] |
| 前9个元素（切片） | x_n[0:9] |
| $(z_n) =$ 零数组，与 $x_n$ 形状相同 | z_n = np.zeros_like(x_n) |
| $(w_n) =$ 0.7数组，与 $x_n$ 形状相同 | w_n = np.full_like(x_n, 0.7) |

以下是一些有助于避免错误的Python技巧。

- **初始索引** 在Python中，每个数组的索引从0开始，而不是1。
- **\*\* 表示幂运算** 在一些编程语言（例如MATLAB）中，$x^2$ 被编码为x^2。然而，在Python中，操作a^b是*按位异或*（即a和b被转换为二进制并按位异或）。这在数学问题中我们很少需要，所以要小心！
- **列表 vs 数组** 除了NumPy数组，也可以使用Python *列表*。这两种数据类型之间存在细微差别。对于大多数数值计算目的，我们将使用数组，尽管在某些情况下我们也会使用列表，或混合使用这两种数据类型。我们在附录A.3中详细比较了数组和列表。

#### 级数

*级数*是序列中各项的和。如果序列是无限长的，那么各项之和就是一个*无穷级数*，记为 $\sum_{n=1}^{\infty} x_n$。例如，序列 $\left(\frac{1}{n^2}\right)_{n=1}^{\infty}$ 产生了级数

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \dots$$

当然，Python无法处理无穷多项，但我们仍然可以计算*部分和*

$$S_N = \sum_{n=1}^{N} x_n = x_1 + x_2 + \dots + x_N.$$

对于较大的 $N$ 值。这些部分和应该能让我们很好地了解该级数是*收敛*到一个有限数，还是*发散*（例如，和变得任意大，或波动而不稳定到一个值）。我们将在§1.4中研究一些有趣级数的收敛性。

一个用于计算级数的有用命令是 `sum(一个数组)`。Python 3中另一个有用的运算符是 `@` 运算符，它等价于两个数组的*点积*，*即*

$$\text{x@y} = \text{np.dot(x, y)} = \text{sum(x*y)}$$

当然，也可以选择使用 `for` 循环。如果你需要绘制部分和，这是最合适的方法。以下是使用不同方法计算级数的两个示例。

| 级数计算 | |
| :--- | :--- |
| $\sum_{n=1}^{100} n$ | `import numpy as np`
`x= np.arange(1,101)`
`sum(x)`
`# 或`
`S = 0`
`for n in np.arange(1,101):`
`    S += n` |
| $\sum_{n=1}^{100} n(n+3)$ | `x@(x+3)           # 或`
`sum(x*(x+3))      # 或`
`np.dot(x, x+3)    # 或`
`S = 0`
`for n in np.arange(1,101):`
`    S += n*(n+3)` |

#### 函数

函数 $f$ 是一个映射，它将输入对象 $x \in A$（其中 $A$ 称为*定义域*）映射为输出 $f(x) \in B$（其中 $B$ 称为*陪域*）。我们用符号 $f : A \to B$ 表示这样的映射。

### 1.3 序列收敛的 $arepsilon, N$ 定义

> 一个实数序列 $(x_n)$ 被称为*收敛*到 $x \in \mathbb{R}$（我们写作 $\lim_{n \to \infty} x_n = x$），如果：
>
> 对于任意 $\varepsilon > 0$，存在一个整数 $N \in \mathbb{N}$，使得对于所有 $n > N$，都有 $|x_n - x| < \varepsilon$。

考虑由以下各项表达式定义的序列。

a) $x_n = 1 - \frac{1}{n}$ &nbsp;&nbsp;&nbsp;&nbsp; b) $y_n = \frac{\sin n}{n}$ &nbsp;&nbsp;&nbsp;&nbsp; c) $z_n = \frac{\ln n}{n}$ &nbsp;&nbsp;&nbsp;&nbsp; d) $E_n = \left(1 + \frac{1}{n}\right)^n$。

对于每个序列，求当 $n \to \infty$ 时的极限。探究 $\varepsilon$ 与 $N$ 之间的关系。

这是分析学中最重要的定义之一。它提供了一种严谨的方式来精确表达当 $n \to \infty$ 时收敛的直观概念。让我们首先尝试解读这个定义。

我们将 $|x_n - x|$ 称为*误差*（即序列的第 $n$ 项与极限 $x$ 之间的绝对差）。上述定义简单地说：*在序列的尾部，误差会变得任意小*。

如果有人给我们一个 $\varepsilon$（通常是一个很小的正数），我们需要找出必须深入尾部多远，误差才会小于 $\varepsilon$。我们需要深入尾部越远，$N$ 就变得越大。换句话说，$N$ 依赖于 $\varepsilon$。

现在让我们考虑第一个序列 $x_n = 1 - \frac{1}{n}$。第一步是猜测当 $n \to \infty$ 时的极限。显然，$\frac{1}{n}$ 项变得可以忽略不计，我们猜测极限是 1。现在需要*正式证明*这个猜想。我们回到定义：对于任何给定的 $\varepsilon > 0$，误差由下式给出

$$|x_n - 1| = \frac{1}{n} < \frac{1}{N} < \varepsilon,$$

其中，如果我们取 $N$ 为任何大于 $1/\varepsilon$ 的整数，则最后一个不等式成立。例如，如果有人给我们 $\varepsilon = 3/10$，那么任何整数 $N \ge 10/3$ 都可以（例如 $N = 4$）。我们已经证明，选择这样的 $N$ 意味着定义成立，因此我们证明了 $\lim_{n \to \infty} x_n = 1$。

定义成立的条件是存在一个这样的整数 $N$，因此在上面的证明中，$N + 1$ 或 $3N^2 + 5$ 同样是很好的候选值（只是深入序列尾部更远）。然而，思考使收敛定义成立的最小 $N$（我们称之为 $N_{\min}$）仍然很有趣。我们可以为序列 $x_n$ 列出一些 $N_{\min}$ 的值。

| $\varepsilon$ | 0.3 | 0.2 | 0.1 | 0.05 | 0.03 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $N_{\min}$ | 4 | 5 | 10 | 20 | 34 |

我们可以通过误差 $|x_n - 1|$ 对 $n$ 的图（图 1.2 中的实线）轻松验证这些计算。

接下来，让我们考虑序列 $y_n$。它收敛到什么？由于对于所有 $n \in \mathbb{N}$，$\sin n$ 被限制在 $-1$ 和 $1$ 之间，而 $n$ 可以任意大，我们猜测 $y_n$ 收敛到 0。证明可以像之前一样构建。对于任何 $\varepsilon > 0$，我们找到误差：

$$|y_n - 0| = \frac{|\sin n|}{n} \leq \frac{1}{n} < \frac{1}{N} < \varepsilon, \quad (1.1)$$

其中，如果我们取 $N$ 为任何大于 $1/\varepsilon$ 的整数，则最后一个不等式成立。然而，后者可能不是 $N_{\min}$，因为我们引入了额外的估计 $|\sin n| \leq 1$。

似乎 $N_{\min}$ 无法轻易通过手工获得，误差图（图 1.2 中的虚线）也暗示了这一点。例如，我们发现当 $\varepsilon = 0.1$ 时，$N_{\min} = 8$，而不是我们可能从公式 1.1 预期的 10。

对于剩余的序列 $z_n$ 和 $E_n$，可以进行类似的 $\varepsilon$ 与 $N$ 关系分析。序列 $z_n$ 收敛到 0，因为直观上，当 $n$ 很大时，$\ln n$ 与 $n$ 相比可以忽略不计（我们将在讨论部分讨论如何更严格地证明这一点）。

最后，著名的序列 $E_n$ 可以被视为欧拉数 $e$ 的定义

$$e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.$$

所有这些序列的误差都趋近于零，如下图 1.2 所示。Matplotlib 的 plot 函数将误差渲染为连续线，但请记住，误差构成的序列仅在整数 $n$ 处定义，这些线仅用于可视化目的。

![](img/3b19ef036102b26c72fe818c2c2f6c91_24_0.png)

图 1.2：误差，即序列 $x_n, y_n, z_n, E_n$ 与其各自极限之间的绝对差。

代码 sequence-convergence.ipynb 绘制了图 1.2。请记住，本书中的所有代码都可以从序言中给出的 GitHub 页面下载。

```python
# sequence-convergence.ipynb (for plotting fig. 1.2)
import numpy as np
import matplotlib.pyplot as plt

# Consider up to $n = 40$
n = np.arange(1,41)

# Define $x_n$
# Error = $|x_n - x|$ where $x = \lim_{n \to \infty} x_n = 0$
recp = 1/n
xn = 1-recp
err_xn = recp

# $\lim_{n \to \infty} y_n = 0$
yn = np.sin(n)/n
err_yn = abs(yn)

# $\lim_{n \to \infty} z_n = 0$
zn = np.log(n)/n
err_zn = abs(zn)

# $\lim_{n \to \infty} E_n = e$
En = (1+recp)**n
err_En = abs(En-np.e)

# Plotting with dots (markersize = 3) joined by various line styles
plt.plot(n, err_xn, 'o-' , ms=3)
plt.plot(n, err_yn, 'o--', ms=3)
plt.plot(n, err_zn, 'o-.', ms=3)
plt.plot(n, err_En, 'o:' , ms=3)

plt.xlim(0, 40)
plt.ylim(0, 0.4)

# r allows typesetting in LaTeX
plt.xlabel(r'$n$')
plt.ylabel('|Error|')
plt.legend([r'$|x_n-1|$', r'$|y_n|$',
            r'$|z_n|$', r'$|E_n-e|$'])
plt.grid('on')
plt.show()
```

假设在某个点，误差单调递减（*即*它不像 $y_n$ 的误差那样波动），我们可以使用下面的代码为给定的 epsilon 值搜索 $N_{\min}$。以 $E_n$ 为例。

```python
# Finding $N$ given $\varepsilon$
# For any given $\varepsilon$, say, $10^{-5}$
epsilon = 1e-5
n = 1
err = np.e - (1 + 1/n)**n

# Continue searching until the error $< \varepsilon$
# Increasing $n$ by 1 per iteration
while err >= epsilon:
    n += 1
    err = np.e - (1 + 1/n)**n

# Report $N_{\min}$
print("N_min = ", n-1)
```

在这种情况下，我们发现要使误差满足 $|E_n - e| < 10^{-5}$，我们需要 $n > N_{\min} = 135912$。

#### 讨论

- **向下取整与向上取整。** 与其说“$N$ 是大于或等于 $x$ 的最小整数”，我们可以写成
$$N = \lceil x \rceil,$$
读作“$x$ 的*向上取整*”。例如，在我们证明序列 $x_n = 1 - 1/n$ 收敛时，给定任何 $\varepsilon > 0$，我们可以取 $N = \lceil \varepsilon^{-1} \rceil$。
类似地，可以定义 $\lfloor x \rfloor$（$x$ 的*向下取整*）为小于或等于 $x$ 的最小整数。

- **夹逼定理。** 考虑 $y_n = \sin n/n$。分子被限制在 $-1$ 和 $1$ 之间，所以我们看到
$$\frac{-1}{n} \leq y_n \leq \frac{1}{n}.$$
当 $n$ 变大时，$y_n$ 被*夹*在两个符号相反的小数之间。因此，我们有充分的理由相信 $y_n$ 也收敛到 $0$。这个想法由以下重要定理形式化。

> **定理 1.1** *(夹逼定理)* 设 $a_n, b_n, c_n$ 是序列，使得对于所有 $n \in N$，都有 $a_n \leq b_n \leq c_n$。如果 $\lim_{n \to \infty} a_n = \lim_{n \to \infty} c_n$，那么 $\lim_{n \to \infty} a_n = \lim_{n \to \infty} b_n = \lim_{n \to \infty} c_n$。

夹逼定理也可用于证明 $z_n = \ln n/n \to 0$。利用不等式 $\ln x < x$（对于 $x > 0$），观察到
$$0 \leq \frac{\ln n}{n} = \frac{2 \ln \sqrt{n}}{n} < \frac{2 \sqrt{n}}{n} = \frac{2}{\sqrt{n}}.$$
现在取 $n \to \infty$ 的极限，得到 $\lim_{n \to \infty} \ln n/n = 0$。

- **单调收敛。** 为什么序列 $E_n = (1 + \frac{1}{n})^n$ 是收敛的？首先，我们将证明 $E_n < 3$。二项式展开给出：
$$E_n = \left(1 + \frac{1}{n}\right)^n = 1 + 1 + \sum_{k=2}^{n} \binom{n}{k} \frac{1}{n^k}$$

观察到：
$$\binom{n}{k} \frac{1}{n^k} = \frac{1}{k!} \frac{n(n-1)(n-2) \dots (n-(k-1))}{n \cdot n \cdot n \dots n}$$
$$= \frac{1}{k!} \cdot 1 \cdot \left(1 - \frac{1}{n}\right) \left(1 - \frac{2}{n}\right) \dots \left(1 - \frac{k-1}{n}\right)$$
$$< \frac{1}{k!}$$
$$= \frac{1}{1 \cdot 2 \cdot 3 \dots k}$$
$$\leq \frac{1}{1 \cdot 2 \cdot 2 \dots 2}$$
$$= \frac{1}{2^{k-1}}.$$

因此，该序列的上界由一个几何级数的和给出。

$$E_n < 2 + \sum_{k=2}^{n} \frac{1}{2^{k-1}} < 2 + \sum_{k=2}^{\infty} \frac{1}{2^{k-1}} = 3$$

此外，序列 $E_n$ 的图像（图 1.3）表明该序列是严格递增的（即 $E_n < E_{n+1}$）。其证明是关于不等式的一个练习（参见 [20]）。这些事实意味着 $E_n$ 收敛，这是基于以下关于*单调*（即递增或递减）序列的定理。

**定理 1.2**（*单调收敛定理*）一个单调序列收敛当且仅当它是有界的。

### 1.4 级数的收敛性

通过绘制部分和，推测以下每个级数是收敛还是发散。
a) $\sum_{k=1}^{\infty} \frac{1}{k^2}$，b) $\sum_{k=1}^{\infty} \frac{(-1)^{k+1}}{k}$，c) $\sum_{k=1}^{\infty} \frac{1}{\sqrt{k}}$，d) $\sum_{k=1}^{\infty} \frac{1}{1 + \ln k}$。

让我们看看一种绘制 (a) 部分和的方法，其中 $S_n = \sum_{k=1}^n \frac{1}{k^2}$。

```python
# series-convergence.ipynb (for plotting the blue solid curve in fig. 1.4)
import numpy as np
import matplotlib.pyplot as plt

# Calculate partial sums up to $S_{10}$
x = np.arange(1,11)

# Initialise S to be an array with 10 zeros.
# We will use S to collect the partial sums
S = np.zeros(len(x))

# Define each term as a function
def afunc(k):
    return 1/k**2

# The first partial sum
S[0] = afunc(1)

# $S_i = S_{i-1} + (ith term)$
for i in range(1, len(x)):
    S[i] = S[i-1] + afunc(x[i])

# Plot the partial sum with dots joined by solid line
plt.plot(x, S, 'o-')
plt.xlim(1, 10)
plt.xlabel('Number of terms')
plt.ylabel('Partial sum')
plt.legend(['a'])
plt.grid('on')
plt.show()
```

(b)、(c) 和 (d) 的图像可以通过扩展上述代码类似地获得。图 1.4 展示了结果。我们由此推测级数 (a) 和 (b) 收敛，而 (c) 和 (d) 发散。

#### 讨论

- **p-级数。** 尽管这些推测是正确的，但图像并不构成*证明*。在分析中，我们通常依赖一系列*收敛性判别法*来确定一个级数是收敛还是发散。这些判别法得出了分析中一个非常有用的结果：

**定理 1.3** *p-级数* $\sum \frac{1}{n^p}$ 在 $p > 1$ 时收敛，在 $p \leq 1$ 时发散。

其中这里的简写 $\sum$ 表示对某个整数 $n_0$ 的 $\sum_{n=n_0}^{\infty}$。这个定理解释了为什么级数 (a) 收敛而 (c) 发散。

- **欧拉级数。** 级数 (a) 的和的精确表达式由欧拉在 1734 年发现。这个著名的结果

$$\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}, \tag{1.2}$$

（有时被称为*巴塞尔问题*）在数学中占有特殊地位，因为它与数论等领域有着广泛的联系。
欧拉级数 (1.2) 通常被解释为*黎曼ζ函数*的一个特定值（$\zeta(2) = \pi^2/6 \approx 1.6449$）。关于这个结果的多种易于理解的证明，可参见参考文献 [4]。一个使用傅里叶级数的证明将在后面的 §2.9 中讨论。我们将在 §6.11 中更仔细地研究ζ函数。

- **泰勒级数。** 级数 (b) 的值可以从著名的泰勒（麦克劳林）级数推导出来

$$\ln(1 + x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} \dots$$

该级数在 $x \in (-1, 1]$ 上成立。代入 $x = 1$ 表明级数 (b) 收敛于 $\ln 2 \approx 0.6931$。我们将在 §2.4 中讨论为什么它在区间 $(-1, 1]$ 上成立。

- **比较判别法。** 最后，我们可以通过观察来理解为什么级数 (d) 发散：因为对于所有 $n \in \mathbb{N}$，$n > \ln n$，所以我们有

$$\frac{1}{1 + \ln n} > \frac{1}{1 + n}.$$

因此，级数 (d) 大于 $\sum \frac{1}{n}$，而后者是发散的（因为它是一个 $p=1$ 的 $p$-级数）。这种通过考虑一个级数相对于另一个级数（通常是 $p$-级数）的大小来推断其收敛或发散性的技术，可以形式化地表达如下。

> **定理 1.4（比较判别法）** *设 $x_n$ 和 $y_n$ 是实数序列，使得（最终）$0 \le x_n \le y_n$。那么 a) 如果 $\sum y_n$ 收敛，则 $\sum x_n$ 收敛；b) 如果 $\sum x_n$ 发散，则 $\sum y_n$ 发散。*

### 1.5 调和级数

> 调和级数由下式给出

$$\sum_{n=1}^{\infty} \frac{1}{n} = 1 + \frac{1}{2} + \frac{1}{3} + \dots$$

证明该级数的部分和呈对数增长（即以与对数函数相同的速率增长）。

我们希望计算调和级数的部分和，其中 $N$ 项的部分和由下式给出

$$\sum_{n=1}^{N} \frac{1}{n}.$$

与上一节类似，要在 Python 中计算 $N + 1$ 项的部分和，我们只需在 $N$ 项的部分和上加上一个额外的项。

另一件需要注意的事情是，由于和增长非常缓慢，如果我们使用对数刻度绘制 $x$ 轴，同时保持 $y$ 轴线性，我们将得到一个信息更丰富的图像。这可以通过命令 `semilogx` 实现。

问题提示我们可能希望将部分和与（自然）对数曲线进行比较。我们将把两条曲线绘制在同一组坐标轴上。事实上，如果 $N$ 项的部分和像 $\ln N$ 一样增长，那么绘制两者之间的差值可能也很有趣。

代码 `harmonic.ipynb` 生成两个图像，一个叠在另一个上面。上面的面板显示了调和级数与对数的增长对比。差值显示在下面的面板中。计算本身相当简短，但与本书中的许多程序一样，使绘图信息丰富且视觉上令人愉悦需要多花一点功夫。

生成的图像（如图 1.5 所示）展示了一个非常有趣的现象：上面的图像显示部分和增长非常缓慢，就像对数一样，但偏移了一个常数。当我们绘制两条曲线之间的差值时，我们看到差值在 0.57 到 0.58 之间。

这些图像引导我们推测存在一个常数 $\gamma$，使得

$$\gamma = \lim_{N \to \infty} \left( \sum_{n=1}^{N} \frac{1}{n} - \ln N \right). \tag{1.3}$$

将其表示为近似值是有用的：

对于大的 $N$，$$\sum_{n=1}^{N} \frac{1}{n} \approx \ln N + \gamma. \tag{1.4}$$

```python
# harmonic.ipynb (for plotting fig. 1.5)

import numpy as np
import matplotlib.pyplot as plt

# How many terms in the sum?
# n = 1, 2, ... Nmax
# Initialise hplot, using it to collect the
# partial sums. harmo is the running total

# Collecting the partial sums

# hplot[N] = $\sum_{n=1}^{N+1} 1/n$

# Create 2 stacked plots, specifying
# the dimension in inches
# The upper plot (log scale on the x-axis)
# showing the Harmonic Series and ln $n$

# Adjust legend location

# The lower plot in red (log x-axis)
# showing Harmonic Series - ln $n$
```

#### 讨论

- **欧拉-马斯刻若尼常数。** 常数 $\gamma$ 被称为*欧拉-马斯刻若尼*常数（不要与欧拉数 $e$ 混淆），其中

$$\gamma = \text{np.euler\_gamma} = 0.5772\dots$$

这与我们的发现一致。可以通过证明差值是单调递减的（如图 1.5 下方面板所示）且有下界来证明其收敛性。因此，根据单调收敛定理，极限存在。关于 $\gamma$ 的历史和数学意义的全面论述可以在 [121] 中找到。

- **调和级数是发散的。** 从图像中得到的另一个观察是，调和级数发散到 $\infty$，就像对数一样。事实上，我们可以通过以下反证法推导出其发散性。假设调和级数收敛于 $S$，那么，将项两两分组，我们发现

$$S = \left(1 + \frac{1}{2}\right) + \left(\frac{1}{3} + \frac{1}{4}\right) + \left(\frac{1}{5} + \frac{1}{6}\right) + \dots$$

$$> \left(\frac{1}{2} + \frac{1}{2}\right) + \left(\frac{1}{4} + \frac{1}{4}\right) + \left(\frac{1}{6} + \frac{1}{6}\right) + \dots$$

$$= S.$$

其他几种易于理解的证明可以在 [113] 中找到。

### 1.6 斐波那契数列

> 斐波那契数列由递归关系定义：

$$F_1 = 1, \quad F_2 = 1, \quad F_n = F_{n-1} + F_{n-2}.$$

研究以下量的增长情况：a) $F_n$ b) $R_n := F_n/F_{n-1}$。

意大利数学家*斐波那契*（1170–1250）在其1202年出版的《*Liber Abaci*》（《计算之书》）中提到了这个数列，尽管该数列早在公元前200年左右就已为古印度数学家所知。这个数列在自然界中无处不在，并与艺术和建筑有着惊人的联系。关于斐波那契数列的可读性介绍，请参阅[169]。

快速计算几项可得

$$F_n = (1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, \dots),$$

而 $R_n$ 是相邻项的比值。$F_n$ 和 $R_n$ 的增长情况如图 1.6 所示。该图由代码 `fibonacci.ipynb` 生成。

让我们考虑 $F_n$ 的增长。图 1.6 中的半对数图近似为一条直线。这表明，至少对于大的 $n$，我们有如下形式的方程

$$\ln F_n \approx \alpha n + \beta \implies F_n \approx A \phi^n,$$

其中 $\alpha$ 和 $\beta$ 是线性图的斜率和 y 轴截距，常数 $A = e^\beta$ 和 $\phi = e^\alpha$。我们只关心大的 $n$ 时的增长，所以现在让我们专注于常数 $\phi$。

直线的斜率 $\alpha$ 可以使用 $n$ 和 $n-1$ 处的两个连续点来计算。连接这些点得到一条斜率为

$$\alpha = \frac{\ln F_n - \ln F_{n-1}}{1} = \ln \frac{F_n}{F_{n-1}} = \ln R_n.$$
$$\implies \phi = e^\alpha = R_n.$$

因此我们得出结论，对于大的 $n$，$F_n$ 的增长类似于 $\phi^n$，其中 $\phi = \lim_{n \to \infty} R_n$，根据图 1.6 中的另一个图，该值似乎略低于 1.62。事实上，Python 告诉我们 $R_{25} \approx 1.618034$。

最后，我们根据表达式估计 y 轴截距

$$\beta = \ln F_n - n \ln R_n.$$

使用 $n = 25$，Python 告诉我们 $A = e^\beta \approx 0.4472136$。

#### 讨论

- **黄金比例。** $\phi$ 实际上对应于*黄金比例*

$$\phi = \frac{1 + \sqrt{5}}{2}.$$

事实上，我们的估计值 $R_{25}$ 精确到小数点后 9 位，非常准确。$R_n$ 和 $\phi$ 之间的联系可以通过观察递归关系看出，我们发现

$$\frac{F_n}{F_{n-1}} = 1 + \frac{F_{n-2}}{F_{n-1}} \implies R_n = 1 + \frac{1}{R_{n-1}}. \tag{1.5}$$

因此，如果 $\lim_{n \to \infty} R_n$ 存在且等于 $\phi$，那么它满足方程

$$\phi = 1 + \frac{1}{\phi},$$

这定义了黄金比例。

- **比内公式。** Python 让我们发现了 $F_n$ 的一个闭式表达式的一部分，称为比内公式

$$F_n = \frac{\phi^n - (1 - \phi)^n}{\sqrt{5}}.$$

我们将在 §5.7 研究矩阵对角化时推导这个公式。对于大的 $n$，我们看到 $F_n \approx \frac{1}{\sqrt{5}} \phi^n$。更准确地说，对于任何正整数 $n$，斐波那契数 $F_n$ 是最接近数 $\frac{1}{\sqrt{5}} \phi^n$ 的整数。这源于比内公式中第二项很小的事实。为了看清这一点，令 $r = 1 - \phi$，并注意对于所有 $n$，$|r|^n = (0.618 \ldots)^n < 1$。因此，

$$\frac{1}{\sqrt{5}} (1 - \phi)^n < \frac{1}{\sqrt{5}} < \frac{1}{\sqrt{4}} = \frac{1}{2}.$$

这表明 $F_n$ 是最接近 $\frac{1}{\sqrt{5}} \phi^n$ 的整数。

- **压缩序列。** 仍然需要解释为什么 $R_n$ 的极限存在。这是以下定理的结果（参见 [20]）。

**定理 1.5** *如果一个序列 $x_n$ 最终满足关系*

$$|x_{n+1} - x_n| \leq C |x_n - x_{n-1}|$$

*其中常数 $C \in [0, 1)$，那么 $x_n$ 是收敛的。*

这样的序列被称为*压缩序列*。我们如下证明序列 $R_n$ 是压缩的。从方程 1.5 可以清楚地看出，对于 $n \in \mathbb{N}$，$R_n \in [1, 2]$，这意味着 $R_{n+1} = 1 + \frac{1}{R_n} \geq \frac{3}{2}$。再次使用 (1.5)，我们发现对于 $n \geq 4$，

$$|R_{n+1} - R_n| = \left| \frac{1}{R_n} - \frac{1}{R_{n-1}} \right| = \frac{|R_n - R_{n-1}|}{|R_n R_{n-1}|} \leq \frac{2}{3} \cdot \frac{2}{3} |R_n - R_{n-1}| = \frac{4}{9} |R_n - R_{n-1}|.$$

## 1.7 连续性的 $\varepsilon$, $\delta$ 定义

学校里教导学生，连续函数是其图像可以不抬笔画出的函数。然而，在大学里，数学的重点从图形、描述和直觉转向了纯粹基于逻辑的数学。本着这种精神，我们希望能够逻辑地（即使用符号、方程、不等式……）定义连续性，而不依赖于图形。

> 一个函数 $f : A \to \mathbb{R}$ 在点 $x_0 \in A$ 处被称为*连续的*，如果对于所有 $\varepsilon > 0$，存在 $\delta > 0$ 使得对于所有 $x \in A$，我们有

$$|x - x_0| < \delta \implies |f(x) - f(x_0)| < \varepsilon.$$

对于以下函数，研究在 $x = x_0$ 处 $\varepsilon$ 和 $\delta$ 之间的关系。

a) $f(x) = \frac{2}{x} \quad (x_0 = 1)$,

b) $g(x) = \ln(x + 1) \quad (x_0 = 1)$, \quad c) $h(x) = \begin{cases} \frac{\sin x}{x} & x \neq 0, \ 1 & x = 0. \end{cases} \quad (x_0 = 0)$。

上面给出的 $\varepsilon$-$\delta$ 定义最早由波西米亚数学家和哲学家*伯纳德·波尔查诺*（1781–1848）于 1817 年发表。它纯粹用不等式精确地表达了函数在一点连续意味着什么。这是实分析中最重要的定义之一，也是许多本科新生难以理解的定义之一。让我们首先尝试解读这个定义的含义。

如果 $f$ 在 $x_0$ 处连续，那么要求我们总能找到一些 $y$ 值*任意接近*（或等于）$y_0 = f(x_0)$ 是合理的。符号化地，“所有任意接近 $y_0$ 的 $y$ 值”的集合可以表示如下。

**定义** 令 $\varepsilon > 0$ 且 $y_0 \in \mathbb{R}$。$y_0$ 的 *$\varepsilon$-邻域*是所有满足 $|y - y_0| < \varepsilon$ 的 $y \in \mathbb{R}$ 的集合。

现在，我们希望 $y_0$ 的 $\varepsilon$-邻域内的 $y$ 值“来自”某些 $x$ 值。换句话说，应该存在一些 $x$ 值使得 $y = f(x)$。自然地要求这些 $x$ 值也应该在 $x_0$ 的某个邻域内。只要在定义域 $A$ 中“*存在这样一个邻域*”，我们就满意了。这个陈述可以符号化地写为：

$\exists \delta > 0$ 使得 $\forall x \in A, |x - x_0| < \delta \dots$

符号 $\exists$ 读作“*存在*”，$\forall$ 读作“*对于所有*”。

结合我们目前讨论的内容，我们说函数 $f$ 在 $x_0$ 处连续，如果存在 $x_0$ 的一个邻域，该邻域通过 $f$ 映射到 $y_0 = f(x_0)$ 的一个任意小的邻域内。符号化地：

$\forall \varepsilon > 0, \exists \delta > 0$ 使得 $\forall x \in A, |x - x_0| < \delta \implies |f(x) - f(x_0)| < \varepsilon$。

这解释了定义背后的直觉。可以将其视为一个游戏，其中我们被给定一个 $\varepsilon$ 值，而我们的任务是找到一个合适的 $\delta$ 值。

事实上，如果我们能找到一个有效的 $\delta$ 值，那么任何满足 $0 < \delta' < \delta$ 的其他值 $\delta'$ 也将有效。通常我们可能会发现，对于每个 $\varepsilon$ 的选择，存在一个最大的有效值 $\delta_{\max}$。

现在让我们看看 Python 如何帮助我们可视化函数 a) $f(x) = 2/x$ 在 $x_0 = 1$ 处的 ε-δ 游戏。代码 `continuity.ipynb` 会生成一个图形用户界面（GUI），如图 1.7 所示。警告：此代码仅在 Jupyter 环境¹中有效。

```python
import matplotlib.pyplot as plt
import numpy as np
from ipywidgets import interactive

def f(x):
    return 2/x

def finverse(x):
    return 2/x

x = np.linspace(0.5, 2)
x0 = 1
y = f(x)
y0 = f(x0)

def plot(eps):
    y0p = y0+eps
    y0m = y0-eps
    x0p = finverse(y0p)
    x0m = finverse(y0m)
    vertical = [x0, x0p, x0m]
    horizontal = [y0, y0p, y0m]
    plt.plot(x, y, 'r')
    for Y in horizontal:
        plt.axhline(y = Y, color = 'k', linestyle = ':')
    for X in vertical:
        plt.axvline(x = X, color = 'c', linestyle = ':')
    plt.show()
    delta= min(abs(x0-x0p), abs(x0-x0m))
    print(f'Given \u03B5 = {eps:.2}')
    print(f'Found \u03B4 = {delta:.4}')

interactive(plot, eps=(0.01, 0.4, 0.01))
```

在代码中，我们使用 `ipywidgets`² 库为 ε 的值创建了一个滑块。拖动蓝色滑块可以改变水平虚线的间距，这些虚线对应于 $f(x_0)$ 的 ε-邻域。

![](img/3b19ef036102b26c72fe818c2c2f6c91_38_0.png)

图 1.7：说明连续性 ε-δ 定义的交互式图表。这里我们研究由 f(x) = 2/x（上图）和 g(x) = ln(x + 1)（下图）定义的函数在 x₀ = 1 处的连续性。在每个图中，你可以使用滑块调整 ε 的值，并显示一个可行的 δ 值。

给定这个 ε，可以通过取垂直虚线之间的最小间距来找到 x₀ 的最大 δ-邻域。在这个例子中，我们可以写成

$$\delta_{\max} = \min \left\{ \left| f^{-1}(y_0 + \epsilon) - x_0 \right|, \left| f^{-1}(y_0 - \epsilon) - x_0 \right| \right\}.$$

方便的是，f 是递减的，因此 f⁻¹(x) 可以很容易地计算出来（实际上 f = f⁻¹）。因此，也可以精确计算 δ_max 的值。如图 1.7 上方面板所示，给定 ε = 1/4，我们的公式给出

$$\delta_{\max} = \min \left\{ \left| f^{-1}(9/4) - 1 \right|, \left| f^{-1}(7/4) - 1 \right| \right\}$$
$$= \min \{1/9, 1/7\}$$
$$= 1/9.$$

这与 GUI 底部代码显示的 δ 值一致。

我们可以轻松修改代码来说明 $g(x) = \ln(x + 1)$ 在 $x_0 = 1$ 处的连续性，如图 1.7 下方面板所示。我们将其作为练习留给你，以证明所示的 $\delta$ 的精确表达式为

$$\delta_{\max} = 2(1 - e^{-0.13}) \approx 0.2438.$$

之前的代码依赖于函数是严格递减或递增的，并且反函数的表达式可以显式求出。如果这些条件不满足，垂直线的位置可能就不那么容易获得了。图 1.8 中所示的函数 $h$ 就是这种情况，其中

$$h(x) = \begin{cases} \frac{\sin x}{x} & x \neq 0, \\ 1 & x = 0. \end{cases}$$

解决这个问题的一种方法是让 GUI 读出水平线与曲线 $y = h(x)$ 相交处的坐标。在图 1.8 中，当 $\varepsilon = 0.1$ 时，我们发现 $|h(x) - h(0)| = \varepsilon$ 在 $x \approx \pm 0.79$ 处成立，因此取任何小于该值的 $\delta$ 都会使 ε-δ 定义成立。确实，$h(x)$ 在 $x = 0$ 处是连续的。

代码 `continuityslider.ipynb` 生成了图 1.8 所示的交互式 GUI。我们使用 Matplotlib 自身的 Slider 小部件创建了一个交互式图表（你可以平移和缩放以获得更精确的 $\delta$ 值）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_39_0.png)

图 1.8：一个交互式 GUI，显示了 $h(x) = \sin x/x$ 在 $x = 0$ 附近的图形（其中 $h(0) := 1$）。虚线显示了 $y = 1$ 和 $1 \pm \varepsilon$，其中 $\varepsilon$ 的值可以使用滑块调整。光标坐标显示在底部。读数显示，对于 $\varepsilon = 0.1$，我们需要 $\delta \approx 0.79$。

## continuityslider.ipynb（用于绘制图 1.6）

参见前言“b) 关于 %matplotlib”

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

该函数接受一个数组

```python
def f(xarray):
    y = np.zeros_like(xarray)
    for ind, x in enumerate(xarray):
        if x==0:
            y[ind] = 1
        else:
            y[ind] = np.sin(x)/x
    return y
```

enumerate 给出成对的数字：
数组中的索引（ind）和元素（x）
该函数将 0 映射到 1...
并将非零 x 映射到 $\frac{\sin x}{x}$

选择要绘制的定义域

```python
xarray = np.linspace(-2, 2,200)
y = f(xarray)
x0 = 0
y0 = f([x0])
eps = 0.1
```

$\varepsilon$ 的初始值

在 $y_0$ 和 $y_0 \pm \varepsilon$ 处的 3 条水平线的 y 数组

```python
harray0 = np.full_like(xarray, y0)
harrayP = np.full_like(xarray, y0+eps)
harrayM = np.full_like(xarray, y0-eps)
```

在底部留出空间放置滑块

```python
fig,ax = plt.subplots()
plt.subplots_adjust(bottom = 0.2)
```

用粗线绘制函数

```python
plt.ylim(0.5,1.15)
plt.plot(xarray, f(xarray) , lw=2)
```

绘制 3 条水平虚线：
$y = y_0$ 为蓝色，$y = y_0 \pm \varepsilon$ 为红色
使用逗号解包列表 - 参见讨论

```python
h0, = plt.plot(xarray, harray0, 'b:')
hP, = plt.plot(xarray, harrayP, 'r:')
hM, = plt.plot(xarray, harrayM, 'r:')
```

滑块的尺寸和位置
创建一个滑块
指定值的范围、步长以及...
$\varepsilon$ 的初始值

```python
axeps = plt.axes([0.15, 0.1, 0.7, 0.02])
eps_slide = Slider(axeps, '\u03B5',
                   0, 0.15, valstep = 0.001,
                   valinit = eps)
```

如果滑块改变则更新图表
获取 $\varepsilon$ 的新值
水平线 $y_0 \pm \varepsilon$ 的位置被更新

```python
def update(val):
    eps = eps_slide.val
    hP.set_ydata(y0 + eps)
    hM.set_ydata(y0 - eps)
    fig.canvas.draw_idle()
```

重绘图形

```python
eps_slide.on_changed(update)

plt.show()
```

#### 讨论

- **连续性的证明。** 本节所示的图表并未*证明*连续性。它们只是让我们能够可视化 ε-δ 游戏。编写一个严格的 ε-δ 证明是一个重要主题，这将在你大学的分析课程中让你非常忙碌。为了让你感受一下其中涉及的内容，这里有一个严格的证明，证明 $f(x) = 2/x$ 在 $x = 1$ 处是连续的。

**证明：** 对于所有 $\varepsilon > 0$，取 $\delta = \min\{1/2, \varepsilon/4\}$，那么对于所有 $\forall x \in \mathbb{R} \setminus \{0\}$，

$$|x - 1| < \delta \implies |f(x) - f(1)| = \left| \frac{2}{x} - 2 \right| = \frac{2|x - 1|}{|x|} \qquad (*)$$

由于 $|x - 1| < 1/2$，反向三角不等式给出

$$-1/2 < |x| - 1 < 1/2 \implies 2/3 < \frac{1}{|x|} < 2.$$

将其代入 $(*)$，我们得到

$$|f(x) - f(1)| < 4\delta \leq \varepsilon. \qquad \square$$

- **极限。** 与连续性密切相关的一个概念是连续*极限*。给定一个函数 $f : (a, b) \to \mathbb{R}$，以及一个点 $c \in (a, b)$。我们写作

$$\lim_{x \to c} f(x) = L,$$

如果对于所有 $\forall \varepsilon > 0$，存在 $\exists \delta > 0$ 使得对于所有 $\forall x \in (a, b)$，我们有

$$0 < |x - c| < \delta \implies |f(x) - L| < \varepsilon.$$

这个定义与连续性定义的唯一区别在于，对于极限，没有提及在 $x = c$ 处发生了什么，而只关注在 $c$ 附近发生了什么。使用这个定义，可以证明以下重要定理成立。

**定理 1.6** *设 $A \subseteq \mathbb{R}$ 并定义 $f : A \to \mathbb{R}$。$f$ 在 $c \in A$ 处连续当且仅当 $\lim_{x \to c} f(x) = f(c)$。*

这个连续极限的严格定义为微分和积分奠定了坚实的基础，正如我们稍后将看到的，两者都可以表示为连续极限。

- **sinc 函数。** 用极限的语言来说，我们对 $h(x)$ 的绘图表明

$$\lim_{x \to 0} \frac{\sin x}{x} = 1. \qquad (1.6)$$

这个极限的证明基于夹逼定理（针对连续极限），可以在 [20] 中找到。函数 $h(x)$ 有时写作 $\text{sinc}(x)$。它在现实世界中有许多应用，特别是在信号处理中。

• **为什么用逗号？** 在代码中，你可能想知道为什么我们在赋值语句的左侧使用了逗号

```
hP, = plt.plot(xarray, harrayP, 'r:')
```

而不是

```
hP = plt.plot(xarray, harrayP, 'r:')
```

确实，如果我们去掉逗号，当滑块移动时，Python 会报错。那么这里发生了什么呢？好吧，让我们问问 Python 对象 `hP` 的类型是什么。使用逗号时，命令 `type(hP)` 告诉我们 `hP` 是一个 Line2d 对象。这个对象有许多属性，包括线条的 x 和 y 坐标（称为 xdata 和 ydata）以及可选的颜色和线宽属性（输入 `dir(hP)` 可查看完整的属性列表）。确实，当滑块移动时，更新函数会更新虚线的 y 坐标。

然而，如果没有逗号，我们会发现 `hP` 是一个*列表*。此外，`len(hP)=1`，这意味着对象 `plt.plot(...)` 实际上是一个包含一个元素（即 Line2d 对象）的列表。当我们移动滑块时，y 坐标（ydata）不是这个列表的属性，而是列表*内部*对象的属性。这就解释了为什么 Python 会报错。

换句话说，我们想要改变盒子*内部*三明治的馅料，而不是把新的馅料放到盒子本身上。

总之，逗号告诉 Python *解包*这个列表（即取出三明治），这样我们就可以更新它的内容。

### 1.8 Thomae 函数

> Thomae 函数 $f : (0, 1) \to \mathbb{R}$ 定义为

$$f(x) = \begin{cases} \frac{1}{q} & \text{如果 } x \in \mathbb{Q} \text{ 且 } x = \frac{p}{q} \text{ 为最简形式，其中 } p, q \in \mathbb{N}, \\ 0 & \text{其他情况。} \end{cases}$$

绘制这个函数。对于多少个值 $x \in (0, 1)$，有 $f(x) > \frac{1}{10}$？或者 $\frac{1}{100}$？
推断 Thomae 函数在无理数 $x$ 处连续，在有理数 $x$ 处不连续。

这个函数以德国数学家 *Carl Johannes Thomae*（1840–1921）的名字命名，它经典地说明了大学数学与中学数学的不同之处。很少有中学生见过以如此奇特方式定义的函数。

让我们试着理解这个函数，例如，首先寻找映射到值 $1/8$ 的 $x$ 值。一个小实验揭示了有 4 个这样的值：

$$\frac{1}{8}, \frac{3}{8}, \frac{5}{8}, \frac{7}{8}.$$

注意 $f(2/8) = f(6/8) = 1/4$ 且 $f(4/8) = 1/2$。

很明显，如果 $f(x) = 1/8$，那么 $x$ 必须是形如 $p/8$ 的有理数，其中 $p$ 和 $8$ 除了 $1$ 之外没有公因子。另一种说法是 $p$ 必须与 $8$ *互质*。还有一种说法是 $p$ 和 $8$ 的*最大公约数*（gcd）是 $1$，*即*

$$\gcd(p, 8) = 1.$$

（关于最大公约数的更多内容，我们将在第 6 章讨论数论时介绍。）

![图 1.9：Thomae 函数](img/3b19ef036102b26c72fe818c2c2f6c91_43_0.png)

Thomae 函数的图像如图 1.9 所示。为了绘制这个图像，我们可以方便地使用 NumPy 的 gcd 函数，如代码 thomae.ipynb 所示。该代码还计算了有多少个 x 值满足 f(x) > 1/10。

```
thomae.ipynb (用于绘制图 1.9)
import numpy as np
import matplotlib.pyplot as plt

# 将 x 和 y 初始化为空列表
xlist = []
ylist = []

# 搜索分母从 2 到 199 的分数
# 如果 p 和 q 互质... 将 x 和 y 坐标追加到列表中
for q in range(2, 200):
    for p in range(1, q):
        if np.gcd(p, q) == 1:
            xlist.append(p/q)
            ylist.append(1/q)

# 用大红点绘制这些点
plt.plot(xlist, ylist, 'or', ms=3)
plt.xlabel('x')
plt.ylabel('y')
plt.xlim(0, 1)
plt.grid('on')
plt.show()

# 计算有多少个点在 0.1 以上
# 使用列表推导式来完成并报告
lim = 0.1
num = sum(y > lim for y in ylist)
print(f'Found {num} points above y={lim}')
```

在代码中，我们使用 for 循环将值追加到空列表中。这创建了两个不断增长的 x 和 y 坐标列表。除了列表，也可以使用 NumPy 数组（使用 np.empty 和 np.append）。

运行代码告诉我们有 27 个值。作为练习，试着把它们都写下来。至于 f(x) > 1/100 的情况，代码给出了 3003 个值。

这些结果意味着什么？嗯，它们意味着给定任何数 ε > 0，只有有限个 x 满足 f(x) > ε。这意味着在任何 x₀ ∈ (0, 1) 处，我们可以找到一个足够小的 x₀ 的邻域，使得它不包含任何满足 f(x) > ε 的 x 值。换句话说，对于所有足够接近 x₀ 的 x，有 |f(x)| < ε。

现在令 x₀ 为 (0, 1) 中的任意无理数。由于 f(x₀) = 0，上一段给出了以下结果：

> ∀ε > 0, ∃δ > 0 使得，∀x ∈ (0, 1), |x - x₀| < δ ⟹ |f(x) - f(x₀)| < ε。

这正是 Thomae 函数在任意无理数 x₀ ∈ (0, 1) 处连续的 ε-δ 定义。

#### 讨论

- **阿基米德性质**。在推导出只有有限个 x 满足 f(x) > ε 这一事实时，我们隐式地使用了实数的以下性质。

> 定理 1.7（阿基米德性质）对于任何 ε > 0，存在一个整数 n ∈ ℕ 使得 ε > 1/n。

阿基米德性质可以从其他*公理*或实数的性质推导出来，这些性质是通过规定满足的。这些公理包括通常的加法和乘法规则，加上一些关于不等式的公理，使我们能够比较实数的大小。此外，我们还需要：

**完备性公理。** 每个有界的非空实数集都有一个最小上界。

例如，实数 $x \in (0, 1)$ 的最小上界是 1。构建 $\mathbb{R}$ 的公理化方法是大学入门实分析中一个极其重要的主题。

- **序列判别法**。连续性的 $\varepsilon$-$\delta$ 定义等价于以下内容。

**定理 1.8** *（连续性的序列判别法）* 函数 $f : A \to \mathbb{R}$ 在 $x_0 \in A$ 处连续，当且仅当，对于每个收敛到 $x_0$ 的序列 $x_n \in A$，我们有 $f(x_n) \to f(x_0)$。

这个定理可以用来证明 Thomae 函数在任何有理数 $x_0 \in (0, 1)$ 处不连续。考虑序列

$$x_n = x_0 - \frac{\sqrt{2}}{n},$$

它必然是一个无理数序列（这里我们使用了 $\sqrt{2}$ 是无理数的著名结果）。该序列显然收敛到 $x_0 \in \mathbb{Q}$。因此，我们找到了一个序列 $x_n \to x_0$，使得 $f(x_n) = 0 \neq f(x_0)$。这证明了 $f$ 不可能在 $x_0 \in \mathbb{Q} \cap (0, 1)$ 处连续。

### 1.9 介值定理与求根

> 求解方程 $e^{-x} - x = 0$。

介值定理（IVT）是关于在闭区间 $[a, b]$ 上连续函数的一个重要结果。在区间上的连续性简单来说就是 $\varepsilon$-$\delta$ 定义适用于区间内的所有点。这样的函数具有特殊的性质，例如以下“介值”性质。

**定理 1.9（介值定理）** 设 $f$ 是在 $[a, b]$ 上连续的函数。如果 $v$ 是严格介于 $f(a)$ 和 $f(b)$ 之间的值，那么存在 $c \in (a, b)$ 使得 $f(c) = v$。

换句话说，$[a, b]$ 上的连续函数 $f$ 会取到 $f(a)$ 和 $f(b)$ 之间的*所有可能值*。

现在考虑函数 $f(x) = e^{-x} - x$，它由指数函数和线性函数组成。这两个函数（以及它们的差）都可以用 $\varepsilon$-$\delta$ 定义证明在每个 $x \in \mathbb{R}$ 处连续。特别地，我们注意到 $f$ 在区间 $[0, 1]$ 上连续，并且 $f$ 在该区间的端点处取相反的符号，*即*

$$f(0) = 1, \quad f(1) = 1/e - 1 < 0.$$

因此，介值定理告诉我们 $\exists c \in (0, 1)$ 使得 $f(c) = 0$。下面的图说明了 $f(x) = 0$ 的根确实位于这个区间内。

![f(x) = e^{-x} - x 的图像](img/3b19ef036102b26c72fe818c2c2f6c91_46_0.png)

一种方法是考虑 $f(x)$ 在中点 $x = 0.5$ 处的符号。我们发现

$$f(0.5) = 1/\sqrt{e} - 0.5 > 0.$$

由于 $f(x)$ 在“二分”区间 $(0.5, 1)$ 的端点处符号相反，介值定理再次表明 $f$ 在 $(0.5, 1)$ 中有一个根。我们可以继续对这个区间进行二分，并研究中点处 $f(x)$ 的符号，重复此过程，直到在足够小的区间内找到一个满足所需精度的根 $c$。

下面的代码展示了如何迭代执行此过程（称为求根的*二分法*），以达到所需的精度 acc。代码的核心是一个 `while` 循环，它会重复迭代，直到二分区间的大小缩小到小于 acc。

```
bisection.ipynb (for performing root-finding using the bisection method)

import numpy as np
import matplotlib.pyplot as plt

def f(x):
    return np.exp(-x)-x

acc = 0.5e-5
a, b = 0, 1

fa, fb = f(a), f(b)

if fa*fb>=0:
    raise ValueError('Root is not bracketed.')

n=0
while (b-a)/2 > acc:
    x = (a+b)/2
    fx = f(x)
    if fx == 0:
        break
    if fx*fa < 0:
        b = x
    else:
        a = x
    print(f'Iteration number {n}, x={x}')
    n += 1

x = (a+b)/2
print(f'Final iteration number {n}, x= {x}')
```

使用 acc = $0.5 \times 10^{-5}$（以确保5位小数的精度）运行上述代码，结果显示：

Final iteration number 17, x= 0.5671424865722656

因此，我们可以报告方程 $e^{-x} - x = 0$ 的根近似为 0.56714（5位小数）。

#### 讨论

- **牛顿-拉弗森法。** 对于大多数实际应用，二分法是一种相对较慢但可靠的求根方法。练习11中讨论了一种更快的求根方法，称为*牛顿-拉弗森法*。虽然牛顿-拉弗森法更快，但它需要额外的信息，即导数 $f'(x)$ 的表达式，这在实际应用中并非总是可用。
- **区间套。** 为了启动二分算法，我们首先需要*套住*根，*即*找到一个区间 $[a, b]$，使得 $f(a)$ 和 $f(b)$ 符号相反。然而，这可能无法实现，例如对于 $f(x) = x^2$。在这种情况下，必须使用其他求根方法。关于Python中的其他求根算法，请参阅 [131, 132]。
- **抛出异常。** Python命令 `raise` 对于在发生错误时标记代码很有用。这种做法也称为*抛出*错误。最简单的用法是：

```
if (some conditions are satisfied):
    raise ValueError('Your error message')
```

在错误消息中具体说明到底出了什么问题，是一个良好的实践。

- **数值分析**是研究数值算法的精度、收敛性和效率的学科。这一研究领域对于理解计算机解决数学问题的局限性至关重要。我们将在本书中探讨数值分析的某些方面，特别是在下一章。关于数值分析的进一步阅读，请参阅例如 [40, 170, 182]。

### 1.10 微分

> 对于以下每个函数，绘制其在区间 $[-1, 1]$ 上的图像及其导数。

a) $f(x) = \sin \pi x$, b) $g(x) = \sqrt{|x|}$, c) $H(x) = \begin{cases} x^2 \sin(1/x^2) & x \neq 0, \\ 0 & x = 0. \end{cases}$

哪些函数在 $x = 0$ 处可微？

设 $f : (a, b) \to \mathbb{R}$ 且 $c \in (a, b)$。$f$ 在 $x = c$ 处的**导数**，记为 $f'(c)$，定义为：

$$f'(c) = \lim_{h \to 0} \frac{f(c+h) - f(c)}{h}. \tag{1.7}$$

如果上述极限是有限的，则称函数在 $x = c$ 处是**可微的**。

在学校数学中，导数通常被定义为函数的*变化率*，或 $y = f(x)$ 在 $x = c$ 处切线的斜率。然而，在大学*分析*中，图形化的定义不仅是不必要的，而且必须避免，转而采用基于逻辑的严格定义。极限 (1.7) 在 $\varepsilon$-$\delta$ 方面有精确的定义（见 §1.7）。

首先让我们考虑 $f(x) = \sin \pi x$ 的导数。你可能在学校已经学过如何对这类函数求导。但让我们看看如何利用上述定义从*第一性原理*推导出来。回顾三角恒等式：

$$\sin \alpha - \sin \beta = 2 \cos \left( \frac{\alpha + \beta}{2} \right) \sin \left( \frac{\alpha - \beta}{2} \right).$$

在极限中使用这个恒等式，我们有：

$$\begin{aligned} f'(c) &= \lim_{h \to 0} \frac{\sin \pi(c+h) - \sin \pi c}{h} \\ &= \lim_{h \to 0} \frac{2 \cos \pi(c + \frac{h}{2}) \sin \frac{\pi h}{2}}{h} \\ &= \lim_{h \to 0} \cos \pi(c + \frac{h}{2}) \cdot \lim_{h \to 0} \pi \frac{\sin \frac{\pi h}{2}}{\frac{\pi h}{2}}. \tag{1.8} \end{aligned}$$

其中我们将极限分解为两个极限的乘积。(1.8) 中的第一个极限就是 $\cos \pi c$（技术说明：这一步需要 $\cos$ 的连续性）。第二个极限可以使用 §1.7 中公式 1.6 的结果来计算，得到 $\pi$。因此，我们有

$$f'(c) = \pi \cos \pi c,$$

正如你可能预期的那样。注意 $f'$ 在所有 $c \in \mathbb{R}$ 处都有定义。换句话说，$f$ 在 $\mathbb{R}$ 上可微。特别地，它在 $x = 0$ 处当然是可微的，且 $f'(0) = \pi$。

下一个函数 $g$ 可以写成分段形式（使用模的定义）：

$$g(x) = \begin{cases} \sqrt{x} & x \geq 0, \\ \sqrt{-x} & x < 0. \end{cases}$$

对于 $x \neq 0$，可以按常规方式求导，得到

$$g'(x) = \begin{cases} \frac{1}{2\sqrt{x}} & x > 0, \\ -\frac{1}{2\sqrt{-x}} & x < 0. \end{cases}$$

但在 $x = 0$ 处，极限定义给出

$$g'(0) = \lim_{h \to 0} \frac{\sqrt{|h|}}{h},$$

当 $h$ 接近 0 时，该极限会变得任意大，因此极限不存在。所以，$g$ 在 $x = 0$ 处不可微。

在考虑 $H(x)$ 之前，让我们暂停一下，思考如何在计算机上计算导数。当然，可以简单地手动对函数求导，然后直接编写结果代码。然而，在实际应用中，我们可能对要微分的函数信息有限。有时函数本身的表达式不容易写出来。这意味着依赖导数的显式表达式通常是不切实际的。

相反，我们可以使用极限定义 (1.7) 的数值近似。例如，我们可以说：

$$f'(x) \approx \frac{f(x+h) - f(x)}{h}, \quad (1.9)$$

其中 $h$ 是一个很小的值。这称为导数的*前向差分*或*前向欧拉*估计。'前向'一词源于 $x$ 处的斜率被近似为连接曲线上 $x$ 和 $x + h$ 两点的直线的斜率，即从 $x$ 稍微'向前'一点。

图 1.11 显示了 $f$、$g$（蓝色虚线）及其使用前向差分近似 (1.9) 计算的近似导数（橙色实线）的图像，其中 $h = 10^{-6}$。特别注意，下图显示 $g$ 的导数在 $x = 0$ 附近趋于无穷大，而 $y = g(x)$ 在该点有一个尖点（类似于 $y = |x|$ 的图像）。该图确实证实了 $g$ 在 $x = 0$ 处不可微。

![](img/3b19ef036102b26c72fe818c2c2f6c91_51_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_51_1.png)

图 1.11：函数 $f(x) = \sin \pi x$（上）和 $g(x) = \sqrt{|x|}$（下）的图像——蓝色虚线——以及使用前向差分近似 (1.9) 计算的导数（橙色实线），其中 $h = 10^{-6}$。

代码 `differentiation.ipynb` 绘制了 $g$ 和 $g'$ 的图像。注意我们分别处理正负 $x$ 值，因为否则 Matplotlib 会连接 $x = 0$ 附近的点，从而对 $g'(x)$ 在 0 附近的值产生错误的视觉印象。

```
differentiation.ipynb (for plotting the bottom panel of fig. 1.11)

import numpy as np
import matplotlib.pyplot as plt

def g(x):
    return np.sqrt(np.abs(x))

h=1e-6
xp= np.linspace(0,1)
xn= np.linspace(-1,-h)
gxp = g(xp)
gxn = g(xn)
dgp = (g(xp+h) - gxp)/h
dgn = (g(xn+h) - gxn)/h

plt.plot(xp, gxp, 'b--',
         xp, dgp, 'orange',
         xn, gxn, 'b--',
         xn, dgn, 'orange')
plt.legend(["y=g(x)" ,"y=g'(x)"])
plt.grid('on')
plt.xlim([-1,1])
plt.ylim([-2,2])
plt.show()
```

现在让我们回到 $H(x)$。通过对代码进行简单修改，我们可以绘制 $H$ 和 $H'$，如图 1.12 所示。导数在 $x = 0$ 附近剧烈波动。人们甚至可能从图中得出结论，认为 $H$ 在 $x = 0$ 处不可微。

![](img/3b19ef036102b26c72fe818c2c2f6c91_52_0.png)

图 1.12：函数 $H(x)$（蓝色虚线）及其使用近似 (1.9) 计算的导数（橙色实线）的图像，其中 $h = 10^{-6}$。

但图像可能会产生误导！事实上，$H$ 在 $x = 0$ 处是可微的，我们现在使用极限定义来证明：$$H'(0) = \lim_{h \to 0} \frac{H(h) - H(0)}{h} = \lim_{h \to 0} h \sin(1/h^2).$$

注意，我们用 $h \neq 0$ 时的表达式替换了 $H(h)$。这是因为 $h \to 0$ 时的极限定义并不要求我们知道 $h = 0$ 时的情况。接着观察，对于任意 $h \in \mathbb{R}$，我们有

$$-|h| \leq h \sin(1/h^2) \leq |h|,$$

因为 $-1 \leq \sin(1/h^2) \leq 1$。令 $h \to 0$ 取极限，根据夹逼定理，我们得出 $H'(0) = 0$。

#### 讨论

- **$h$ 应该多小？** 在前向差分近似 1.9 中，似乎 $h$ 越小，导数的估计就越精确。令人惊讶的是，事实并非如此！你可以自己尝试一下，将代码中的 $h$ 从 $10^{-6}$ 改为，比如 $10^{-20}$。你观察到了什么？
事实上，存在一个最优的 $h$ 值，能给出最精确的导数值。更大或更小的 $h$ 值给出的答案精确度都会降低。我们将在第 2 章中探讨这一点，届时我们还将看到许多比前向差分公式更精确的导数近似方法（但它们需要更多的计算资源）。
- **可微意味着连续。** 以下有用的定理建立了连续性与可微性之间的联系。
**定理 1.10** 如果 $f : (a, b) \to \mathbb{R}$ 在点 $c \in (a, b)$ 处可微，则 $f$ 在 $c$ 处连续。
- **计算机真的能做数学吗？** 值得提醒的是，虽然计算机可以帮助我们更深入地理解数学，但它们不能*进行*数学思考。检查和解释 Python 告诉我们的结果是我们的工作。通常我们得到的答案并非我们所期望的（例如，当步长 $h$ 太小时）。有时答案完全是错误的（例如 $H'(0)$）。因此，永远不应将计算机视为一个无所不知、总能给出正确答案的黑匣子。

### 1.11 中值定理

> 证明函数 $f(x) = (x - 1) \sin x$ 在区间 $(0, 1)$ 内有一个转折点。求出该转折点的 $x$ 坐标。

**方法 1**
学生很自然地将“转折点”与 $f'(x) = 0$ 的地方联系起来。这意味着我们需要解方程

$$\sin x + (x - 1) \cos x = 0. \tag{1.10}$$

假设 $\cos x = 0$，则方程 1.10 给出 $\sin x = 0$，但这是不可能的，因为 $\sin x$ 和 $\cos x$ 不可能同时为零，所以我们得出结论 $\cos x \neq 0$。然后我们可以安全地将方程 1.10 除以 $\cos x$，得到

$$\tan x = 1 - x. \tag{1.11}$$

快速草图显示有无穷多个解，但在 $(0, 1)$ 内只有一个，如图 1.13 所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_54_0.png)

图 1.13：曲线 $y = \tan x$ 和 $y = 1 - x$ 在 $\mathbb{R}$ 上有无穷多个交点，但在 $(0, 1)$ 上只有一个。

定位这个根的一种方法是使用 §1.9 中的代码，在 $(0, 1)$ 内对 (1.11) 的解进行二分搜索。虽然这种方法会给出转折点的 $x$ 坐标，但我们需要刚刚找到的导数 $f'(x)$ 的显式表达式。然而，如前所述，这样的表达式可能并不总是可用的。

**方法 2**
让我们重新审视这个问题。这次，假设我们*不知道*如何对函数 $f(x) = (x - 1) \sin x$ 求导，也不知道它的图像。我们还能推断出在区间 $(0, 1)$ 内存在一个转折点吗？可以，根据以下定理：

#### 定理 1.11（中值定理）
如果 $f: [a, b] \to \mathbb{R}$ 在 $[a, b]$ 上连续且在 $(a, b)$ 上可微，则存在 $c \in (a, b)$ 使得

$$f'(c) = \frac{f(b) - f(a)}{b - a}.$$

取 $(a, b) = (0, 1)$，我们发现 $f(0) = f(1) = 0$，因此根据中值定理，$\exists c \in (0, 1)$ 使得 $f'(c) = 0$，即在 $(0, 1)$ 内存在一个转折点。

中值定理（MVT）是分析学中一个非常强大的定理。“中值”一词指的是在 $c$ 处，梯度恰好是区间 $(a, b)$ 上的平均趋势，即连接曲线两个端点的直线的斜率。

为了在不手动求导的情况下找到转折点的位置，我们可以使用前向差分估计 (1.9)

$$f'_{\text{est}}(x) = \frac{f(x+h) - f(x)}{h}, \quad (1.12)$$

其中 $h$ 是一个小值（比如 $10^{-6}$）。然后只需使用，比如 §1.9 中的二分法代码，数值求解 $f'_{\text{est}}(x) = 0$ 即可。

两种方法在经过 17 次二分后，都给出了转折点 $x$ 坐标的以下答案

$$x = 0.47973 \quad (5 \text{ 位小数}).$$

总之，转折点的存在性由中值定理保证，其位置可以在不知道导数显式表达式的情况下进行估计。下面的图（$f$ 及其精确导数）与我们对转折点的数值答案一致。

![](img/3b19ef036102b26c72fe818c2c2f6c91_55_0.png)

#### 讨论

- **罗尔定理。** 证明中值定理是以下定理的一个推论是一个有用的练习。

**定理 1.12** *（罗尔定理）* 如果 $f : [a, b] \to \mathbb{R}$ 在 $[a, b]$ 上连续且在 $(a, b)$ 上可微，并且 $f(a) = f(b)$，则存在 $c \in (a, b)$ 使得 $f'(c) = 0$。

作为一致性检查，在中值定理中令 $f(a) = f(b)$ 即得罗尔定理，所以我们看到中值定理是一个更一般的结果。

米歇尔·罗尔（1652–1719）是一位法国自学成才的数学家。除了罗尔定理，他还因引入 $\sqrt[n]{x}$ 表示 $x$ 的 $n$ 次方根而受到赞誉。

- **柯西中值定理。** 中值定理的一个推广版本如下。

**定理 1.13** *（柯西中值定理）* 设 $f$ 和 $g$ 是在 $[a, b]$ 上连续且在 $(a, b)$ 上可微的函数。假设对于所有 $x \in (a, b)$，$g'(x) \neq 0$。则存在 $c \in (a, b)$ 使得

$$\frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)}.$$

作为一致性检查，令 $g(x) = x$ 即得中值定理，所以我们看到柯西中值定理是一个更一般的结果。

### 1.12 分析学中的一个反例

在数学中，反例是一个具体的例子，它证明一个命题是*错误的*。例如，要证明“每个素数都是奇数”这个命题，只需提供一个反例：“2 是一个偶素数。”

在分析学中，反例通常用于证明那些*直观上似乎正确*的命题是错误的。这样的反例非常有启发性。它们警告我们，不能总是依赖直觉，函数比我们在学校学习数学时可能认为的要微妙得多。

我们将在本节中借助 Python 的可视化来研究这样一个反例。

> 以下命题是真还是假？
设 $f$ 在 $c \in \mathbb{R}$ 处可微，且 $f'(c) > 0$。那么存在 $c$ 的一个邻域，在该邻域内 $f$ 是严格递增的。

如果对于区间 $I$ 内的任意 $x_1, x_2$，只要 $x_1 < x_2$，就有 $f(x_1) < f(x_2)$，则称 $f$ 在区间 $I$ 上是*严格递增*的。如果对于区间 $I$ 内的任意 $x_1, x_2$，只要 $x_1 \le x_2$，就有 $f(x_1) \le f(x_2)$，则称 $f$ 在区间 $I$ 上是*递增*的。

性质 $f'(c) > 0$ 告诉我们曲线 $y = f(x)$ 在 $c$ 处的梯度是正的。因此，直观上认为在非常接近 $x = c$ 的点，曲线也应该具有正的梯度，并且与 $f'(c)$ 没有显著差异，这暗示 $f$ 在 $x = c$ 附近是递增的。此外，由于 $f$ 在 $c$ 处可微，它在该点也是连续的（这是定理 1.10）。所以，我们不应该在 $x = c$ 附近有任何剧烈的跳跃，从而破坏 $c$ 处的连续性，这是合理的。

然而，这个命题是*错误的*。考虑以下反例。

$$f(x) = \begin{cases} x + 2x^2 \sin\left(\frac{1}{x}\right) & x \neq 0, \\ 0 & x = 0. \end{cases} \tag{1.13}$$

我们将证明 $f'(0) > 0$，但在 0 的任何邻域内都不存在 $f$ 严格递增的邻域。

首先，为了证明 $f'(0) > 0$，我们使用极限定义 (1.7)。

$$f'(0) = \lim_{h \to 0} \frac{f(0+h) - f(0)}{h} = 1 + \lim_{h \to 0} 2h \sin\left(\frac{1}{h}\right) = 1,$$

其中最后一步如前所述，由夹逼定理得出（尝试通过遵循 §1.10 末尾的计算来证明这一点）。

我们现在证明 $f$ 在 $x = 0$ 附近*不是*递增的。只需证明在 0 的任何邻域内，我们都能找到一个梯度为负的点。用符号表示，我们想证明 $\forall \delta > 0$，$\exists c \in (-\delta, \delta)$ 使得 $f'(c) < 0$（我们将在讨论部分详细说明这一点）。

通过应用通常的微分技术，我们发现对于 $x \neq 0$，$$f'(x) = 4x \sin \left(\frac{1}{x}\right) - 2 \cos \left(\frac{1}{x}\right) + 1.$$

对于任意 $\delta > 0$，存在整数 $n \in \mathbb{N}$ 使得 $0 < \frac{1}{n} < 2\pi\delta$。这源于 §1.8 中讨论的阿基米德性质。注意点 $x = \frac{1}{2\pi n}$ 位于邻域 $(-\delta, \delta)$ 内。然而，

$$f'\left(\frac{1}{2\pi n}\right) = -1.$$

因此，我们已成功利用反例证伪了给定命题。

让我们用 Python 来可视化曲线 $y = f(x)$。以下代码生成图 1.15，该图绘制了曲线在 0 的两个邻域内的图像（右侧面板的邻域比左侧小 10 倍）。我们在两个图中都看到了正弦行为。尝试通过微调代码或使用 `%matplotlib` 并利用图形用户界面的缩放按钮（参见 §1.7）来增加缩放级别。无论如何，无论你放大多少倍（当然你需要相应地提高代码中的绘图分辨率），都应该能看到正弦行为。该图表明，在 0 的任何 $\delta$ 邻域内，我们都能找到 $f'(x)$ 为正、为负或为零的点！

理解这一结果的一种方式是看到函数 $f$ 的图像在靠近原点时变得越来越曲折，同时被限制在抛物线 $y = x + 2x^2$ 和 $y = x - 2x^2$（其中 $\sin\left(\frac{1}{x}\right) = \pm 1$）之间摆动。这些抛物线边界在 0 处相交，从而迫使 $f'(0) = 1$。尝试将这些抛物线添加到图 1.15 的图中。

![](img/3b19ef036102b26c72fe818c2c2f6c91_58_0.png)

```python
import numpy as np
import matplotlib.pyplot as plt

def f(xarray):
    y=np.zeros_like(xarray)
    for i, x in enumerate(xarray):
        if x==0:
            y[i] = 0
        else:
            y[i] = x*(1+2*x*np.sin(1/x))
    return y

fig, (ax1, ax2) = plt.subplots(1,2,
                               figsize=(10,6))
x1 = np.linspace(-0.4, 0.4, 100)
x2 = np.linspace(-0.04, 0.04, 100)

ax1.plot(x1, f(x1))
ax1.set_ylim(-0.4, 0.4)
ax1.title.set_text('y=f(x)')
ax1.grid('on')

ax2.plot(x2, f(x2))
ax2.set_ylim(-0.04,0.04)
ax2.title.set_text('Zoomed')
ax2.grid('on')

plt.show()
```

#### 讨论

- **单调函数的导数。** 导数的符号与 $f$ 的单调性之间存在微妙的联系。可以利用中值定理证明，在区间 $I$ 上，

  $$f'(x) \geq 0 \text{ 在 } I \text{ 上} \iff f \text{ 在 } I \text{ 上单调递增},$$
  $$f'(x) > 0 \text{ 在 } I \text{ 上} \implies f \text{ 在 } I \text{ 上严格单调递增}.$$

  第二个命题的逆命题不成立。你能想到一个简单的反例吗？一个戏剧性的反例在习题 14 中给出。

- **一个具有历史重要性的反例。** 分析学中最臭名昭著的反例或许是一个处处连续但*处处不可微*的函数。卡尔·魏尔斯特拉斯在 1872 年发现的这种函数在数学界引起了轩然大波，推动了分析学的改革和发展，使其成为我们今天所知的严谨学科。我们将在下一章遇到这个函数。

- **更多反例** 已由格尔鲍姆和奥姆斯特德 [72] 编纂，这是一本非常值得推荐的书，充满了令人惊讶和富有启发性的反例。

### 1.13 习题

1.  *（书籍堆叠问题）* 这是一个有趣的物理情境，其中出现了调和级数。该问题由保罗·约翰逊于 1955 年发表 [101]。代码 `harmonic.ipynb` 可能对本题有帮助。

    我希望使用多本相同的书来建造一座倾斜的书塔。使用 $n$ 本书垂直于桌边排列成塔，我将最上面的书尽可能向外推，然后对下面的书做同样的操作，一直操作到塔底。当 $n = 4$ 时，请参见下图。我们可以假设书和桌子足够刚性，没有垂直移动。

    ![](img/3b19ef036102b26c72fe818c2c2f6c91_60_0.png)

    a. 证明使用 $n$ 本书时，悬挑（以书的长度为单位）可以写成调和级数
    $$\frac{1}{2}\left(1 + \frac{1}{2} + \frac{1}{3} \dots + \frac{1}{n}\right).$$
    推导出使用 4 本书时，悬挑超过一本书的长度。

    b. 绘制悬挑（以书的长度为单位）与建造书塔所用书籍数量的关系图。考虑最多 1000 本书。建议：在水平轴上使用对数刻度。

    c. 在同一图上，绘制使用公式 1.4（调和级数的对数近似）计算悬挑的结果。

    d. 使用对数近似：
    i. 估计使用 $10^6$ 本书建造书塔时的悬挑。（答案：大约 7 本书长的悬挑。）
    ii. 估计建造一个具有 10 本书长悬挑的倾斜书塔所需的书籍数量。（你的答案可能大于世界上估计存在的实体书籍数量。）

2.  *（$\pi$ 的著名近似）* 以下是三个历史上重要的 $\pi$ 近似值。

    - *马德哈瓦级数*（14 世纪），有时称为 *格雷戈里-莱布尼茨近似*（1671–1673）
    $$\pi = 4\left(1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right)$$

    - *沃利斯乘积*（1656）
    $$\pi = 2\left(\frac{2}{1} \cdot \frac{2}{3}\right) \cdot \left(\frac{4}{3} \cdot \frac{4}{5}\right) \cdot \left(\frac{6}{5} \cdot \frac{6}{7}\right) \cdots$$

    - *韦达公式*（1593）
    $$\pi = 2 \cdot \frac{2}{\sqrt{2}} \cdot \frac{2}{\sqrt{2+\sqrt{2}}} \cdot \frac{2}{\sqrt{2+\sqrt{2+\sqrt{2}}}} \cdots$$

    设 $n$ 表示每个近似方案中的迭代次数。例如，第零次迭代（$n = 0$）分别给出三个近似值 4、2 和 2。

    a. 在同一组坐标轴上，绘制三个近似值与迭代次数（最多 $n = 10$）的关系图。
    b. 在一组对数坐标轴上，绘制三个近似值（最多 $n = 100$）的绝对分数误差
    $$\left| \frac{\text{第 } n \text{ 次迭代后的估计值} - \pi}{\pi} \right|$$
    这让我们了解近似值收敛到 $\pi$ 的速度。
    你应该会发现韦达公式的误差似乎不会小于大约 $10^{-16}$ 的最小极限。其原因是*机器精度*，这将在 §2.2 中讨论。
    c. 回想一下，$\pi$ 的估计值 $x$ 精确到 $p$ 位小数，如果 $|x - \pi| < 0.5 \times 10^{-p}$。
    对于 $\pi$ 的三个近似值中的每一个，计算需要多少次迭代才能获得精确到 5 位小数的 $\pi$。
    （答案：200000、157080 和 9。）

3.  *（拉马努金 $\pi$ 公式）* 1910 年，拉马努金给出了以下 $\pi$ 公式。

    $$\pi = \left[ \frac{2\sqrt{2}}{9801} \sum_{n=0}^{\infty} \frac{(4n)!(1103 + 26390n)}{(n!)^4 396^{4n}} \right]^{-1}.$$
    （著名的是，他只是“写下”了许多这样的公式。）计算该近似的前 3 次迭代。每次近似精确到多少位小数？
    尝试编写一个计算级数到 $n$ 项的代码。你的代码能否准确计算结果，例如当 $n = 10$ 时？如果不能，请解释原因。
    建议：在 Python 中，我们可以使用以下语法计算阶乘，例如 15!：

    ```python
    import math
    math.factorial(15)
    ```

    拉马努金公式中的阶乘会产生巨大的数字。想想可能会出什么问题。

4.  *（斐波那契数的倒数）* 以 `fibonacci.ipynb` 为起点。
    斐波那契倒数常数由下式给出
    $$\psi = \sum_{n=1}^{\infty} \frac{1}{F_n} = 3.35988566624317755\ldots$$

    a. 计算前 20 项的和。
    建议：尝试使用数组以向量化方式完成此操作，而不是使用循环。
    b. 计算需要多少项才能使 $\psi$ 精确到 10 位小数。（答案：49。）

5.  *（广义斐波那契数列）* 以 `fibonacci.ipynb` 为起点。

    a. 假设我们使用不同的初始值 $F_0$ 和 $F_1$。使用 Python 研究比值 $R_n := F_n/F_{n-1}$ 的行为。证明 $R_n$ 总是收敛到黄金比例。
    （如果你喜欢挑战，你可以使用滑块来演示这种行为。）

    b. *（卢卡斯数列）* 设 $P$ 和 $Q$ 为固定整数（不全为零）。定义卢卡斯数列 $U_n(P, Q)$，遵循以下规则：
    $$U_0 = 0, \quad U_1 = 1, \quad U_n = P U_{n-1} - Q U_{n-2}.$$
    注意斐波那契数列对应于 $U_n(1, -1)$。
    编写一个代码，绘制以下 $P$ 和 $Q$ 值下相邻项比值 $R_n := U_{n+1}/U_n$ 在大 $n$ 时的行为。
    i. $(P, Q) = (3, 1)$
    ii. $(P, Q) = (2, 1)$
    iii. $(P, Q) = (1, 1)$
    对 $P$ 的取值范围做出猜想，使得 $R_n$ 是一个收敛序列。
    （答案：参见 https://mathworld.wolfram.com/LucasSequence.html）

6.  *（收敛阶）* 给定一个收敛序列，很自然地会问：*序列收敛得有多快？* 在本题中，我们探讨如何量化收敛速度。
    假设序列 $(x_n)$ 收敛到 $x$。定义*绝对误差* $E_n$ 为序列
    $$E_n = |x_n - x|.$$
    收敛速度可以通过两个正常数来量化：*收敛率*（$C$）和*收敛阶*（$q$），通过以下方程定义
    $$\lim_{n \to \infty} \frac{E_{n+1}}{(E_n)^q} = C > 0.$$

    a. 手动验证序列 $\left(\frac{1}{n}\right)$ 以 $q = C = 1$ 收敛。
    b. 对于大多数应用，只有收敛阶是重要的，因为它是序列收敛速度的更好指标。可以证明，我们可以使用以下公式估计 $q$
    $$q \approx \frac{\ln(E_{n+1}/E_n)}{\ln(E_n/E_{n-1})},$$
    其中 $n$ 应该足够大以使 $q$ 稳定，但又不能太大以至于公式中的分母为零。
    i. 使用此近似，验证（使用 Python）相邻斐波那契数的比值 $R_n = F_{n+1}/F_n$ 以阶 1 收敛。
    建议：绘制 $q$ 作为 $n$ 的函数的图可能会有所帮助。你应该会发现图形在 $n$ 太大导致未定义之前稳定在 $q = 1$。
    ii. 考虑习题 2 中的马德哈瓦 $\pi$ 级数。证明 $q < 1$。
    从技术上讲，我们说该级数的收敛是*次线性*的（即非常缓慢）。
    iii. 猜想一个*超线性*（$q > 1$）收敛的序列，并通过图形演示这一性质。

## 7

在 `continuityslider.ipynb`（§1.7）中，在图形用户界面中添加一个滑块，以便可以更改 $x_0$ 的值。

## 8

（*欧几里得果园*）Thomae 函数（§1.8）与以下问题有着有趣的联系，该问题有时被称为 *欧几里得果园* 或 *可见点* 问题。考虑具有正整数坐标的网格点 $(m, n)$。如果从 $(0,0)$ 到 $P$ 的直线不经过任何其他网格点，则称网格点 $P$ 从 $(0,0)$ 是 *可见的*。例如，如下图所示，点 $(1, 2)$ 从 $(0,0)$ 是可见的，但 $(2, 4)$ 不是。

![](img/3b19ef036102b26c72fe818c2c2f6c91_63_0.png)

你应该首先尝试在网格纸上进行实验，以提出关于哪些点从 $(0, 0)$ 可见的猜想。

- a. 编写一个代码，生成一个网格，并用红点标记每个从 $(0,0)$ 可见的点（你需要设定一个合理的截断值）。
- b. 对于每个可见点 $(m, n)$，绘制其在映射下的像
$$F(m, n) = \left( \frac{m}{m+n}, \frac{1}{m+n} \right).$$
你看到了什么？你能解释这个映射是如何工作的吗？
（答案：你看到了 Thomae 函数！）

## 9

（*求根*）使用二分法代码解决以下问题。将答案保留到小数点后 4 位。

- a. 求解方程 $x^3 - x^2 - x - 1 = 0$。
建议：从绘图开始。
- b. 求解 $\frac{\sin x}{x} = 0.9$（从而验证图 1.8 中看到的交点）
- c. 仅使用四则运算 $+ - \times \div$ 求 $\sqrt{3}$ 的数值。
建议：从定义 $f(x) = x^2 - 3$ 开始。

## 10

（*广义黄金分割比*）假设我们将黄金分割比推广到 $\phi_n$，定义为以下 $n$ 次多项式的正根
$$x^n - x^{n-1} - x^{n-2} \cdots - 1 = 0.$$
例如，$\phi_1 = 1$ 且 $\phi_2 \approx 1.618$。
编写一个代码来绘制序列 $\phi_n$（通过二分法获得）。对 $\lim_{n \to \infty} \phi_n$ 的值提出猜想。

## 11

（*牛顿-拉弗森方法*）设 $f$ 是 $\mathbb{R}$ 上的可微函数。求方程 $f(x) = 0$ 的根的 *牛顿-拉弗森方法* 包括以下步骤。

- 从一个初始猜测 $x_0$ 开始。
- 计算
$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)},$$
其中 $f'(x)$ 的表达式必须是明确已知的。
- 只要 $|x_{n+1} - x_n| < \varepsilon$，就重复上述迭代，其中 $\varepsilon$ 是用户指定的固定容差（例如，对于 $p$ 位小数精度，取 $0.5 \times 10^p$）。此步骤确保我们仅在前 $p$ 位小数稳定时才停止。

- a. 为此方法编写一个 Python 代码，并用它来解决第 9 题中的问题。
- b. 设 $x_n$ 是使用牛顿-拉弗森方法迭代 $n$ 次后对 $f(x) = x^2 - 3$ 的解的估计。
计算绝对误差 $E_n = |x_n - \sqrt{3}|$，并验证牛顿-拉弗森方法是 2 阶的。通过计算第 6 题中定义的 $q$ 来完成此操作。

## 12

（*创建漂亮的绘图*）绘制 sinc 函数 $f : [0, 2\pi] \to \mathbb{R}$ 的图像，该函数定义为
$$f(x) = \begin{cases} \frac{\sin x}{x} & \text{if } x \neq 0, \\ 1 & \text{if } x = 0. \end{cases}$$

在同一组坐标轴上，绘制其一阶和二阶导数，使用前向欧拉方法进行估计（即，在本题中不要手动对任何东西进行微分）。尝试在绘图中使用不同类型的线条（考虑色盲读者）。这是一个示例输出。

![](img/3b19ef036102b26c72fe818c2c2f6c91_64_0.png)

图 1.16：sinc 函数及其一阶和二阶导数的漂亮绘图。

## 13

（*中值定理*）考虑上一题中定义的 sinc 函数 $f$。让我们将中值定理（定理 1.11）应用于 $f$ 在区间 $[0, \pi]$ 上。特别是，让我们确定定理陈述中的 $c$ 值。换句话说，我们希望找到 $c \in [0, \pi]$ 使得

$$f'(c) = \frac{f(\pi) - f(0)}{\pi}.$$

- a. 证明（手动）一个解是 $c = \pi$。
- b. 使用求根算法找到另一个解，精确到小数点后 4 位。你的答案应与上图 1.16 中的虚线一致。

## 14

（*另一个反例*）这是分析中另一个有趣的反直觉例子。使用 `counterexample.ipynb` 作为模板。考虑函数 $f : [0, 1] \to \mathbb{R}$ 定义为

$$f(x) = \begin{cases} x(2 - \cos \ln x - \sin \ln x) & \text{if } x \in (0, 1], \\ 0 & \text{if } x = 0. \end{cases}$$

可以证明 $f$ 是严格递增的，然而在 $(0, 1]$ 中有 *无限多* 个点使得 $f'(x) = 0$。

- a. 使用 Python 绘制该函数的图像。你的图像应展示当我们向原点放大时的自相似结构。
- b. 证明（手动）在 $x = e^{-2n\pi}$ 处存在拐点，其中 $n \in \mathbb{N}$。在你的图上标出它们。

# 第二章

# 微积分

微积分广泛涵盖了 *微分* 和 *积分* 的研究。在学校里，这些科目通常以相当算法化的方式教授，重点是使用现成的公式和技巧来运用各种微分和积分技术。这种方法只是触及了表面，而微积分无疑是最深刻的数学发明之一，它帮助我们理解物理世界和自然规律。

在大学里，微积分的重点从 *如何* 对函数进行微分或积分急剧转向 *为什么* 可以这样做，微积分成为一门更加严谨的学科，并与分析学紧密相连。例如，[161, 189] 对这些联系进行了很好的回顾。

![](img/3b19ef036102b26c72fe818c2c2f6c91_66_0.png)

图 2.1：（左-右）*艾萨克·牛顿爵士*（1642–1726）和 *戈特弗里德·莱布尼茨*（1646–1716）独立地创立了微积分，尽管谁先创立的问题是 17 世纪末一场极具争议的学术争端。（图片来源：[137]。）

我们如何使用 Python 来帮助我们理解微积分？由于 Python 主要是一个数值工具，我们将对导数和积分的数值感兴趣，而不是它们的代数表达式。例如，我们 \underline{不} 对以下问题感兴趣

如果 $f(x) = e^{-x^2}$，求 $f'(x)$ 或 求 $\int \sin x \, \mathrm{d}x$

这些问题本质上是符号性的，因此必须由专门的软件包来解决，这些软件包被教授了微积分的 *规则*（例如 *SymPy* 库）。相反，我们对需要数值答案的问题感兴趣，例如

如果 $f(x) = e^{-x^2}$，求 $f'(2)$ 或 求 $\int_0^\pi \sin x \, dx$，
这些问题可以在任何计算机上使用基本的二进制运算来解决。

计算机上的微积分是一个出人意料的微妙话题。由于 Python 甚至不知道最基本的微分和积分规则，我们需要使用切线的梯度来近似导数，使用图形下的面积来近似积分。这里的惊喜在于，正如我们将看到的，这些数值答案的准确性是有限的，这源于计算机在浮点二进制数系统上运行这一不可避免的事实（这将在 §2.2 中探讨）。

我们还将探讨微积分的一些应用，包括应用泰勒定理来量化将函数近似为多项式时的误差（§2.4），以及将函数近似为由各种频率的正弦和余弦波组成的傅里叶级数（§2.9）。

### 2.1 使用 SciPy 进行基本微积分

另一个对数学家有用的 Python 库是 *SciPy* (https://www.scipy.org)，它包含用于高等数学的现成函数和常数。我们将在本书中经常使用 SciPy。
你需要至少 1.10 版本的 SciPy。要检查这一点，请运行以下代码行：

```python
import scipy
scipy.__version__
```

如果你有一个旧版本的 SciPy，请使用 pip 更新它。参见附录 A。
在本章中，我们需要 SciPy 模块 `scipy.integrate`，它包含几个积分例程，如梯形法则和辛普森法则。在 Python 中计算积分的主力函数是 `quad`（代表 *quadrature*，数值积分的传统术语）。`quad` 函数本身不是单一的方法，而是一组协同工作以高效获得准确答案的例程。`quad` 背后的算法最初是在 Fortran 中构思的，包含在一个名为 *QUADPACK* 的软件包中，[165] 对其进行了详细描述。
以下是 `quad` 函数的基本语法。

| 使用 SciPy 进行积分 | import numpy as np
import matplotlib.pyplot as plt
import scipy.integrate as integrate |
| --- | --- |
| 使用 SciPy 进行积分 | |
| 定义 $f(x) = e^{-x^2}$ | f = lambda x: np.exp(-x**2) |
| $\int_0^\infty e^{-x^2} \, dx$ | integral, error = integrate.quad(f, 0, np.inf) |

`(integral, error)` 的输出是
$$(0.8862269254527579, 7.101318390472462e-09)$$
注意 `quad` 返回一对数字（称为长度为 2 的 *元组*）。第一个数字是定积分的值，第二个是绝对误差的估计值（（为了得到可靠的答案，$h$ 应该很小）。在这种情况下，精确答案是 $\sqrt{\pi}/2$，这与 SciPy 的答案在小数点后 16 位都一致。

像 SciPy 的 `integrate` 这样的函数是如何工作的数学细节，通常被隐藏在用户很少窥探的“绿野仙踪”幕布之后。这与本书强调数学而非命令的精神相悖。因此，在本章中，我们将只偶尔使用 SciPy 的 `integrate` 函数，并且仅用于确认我们可以通过其他更透明的方法所能做到的事情。

至于微分，SciPy 有一个 `derivative` 例程，但它现在已经过时了。在下一节中，我们将讨论如何对函数进行数值微分。

### 2.2 微分公式的比较

> 考虑以下 3 个用于近似函数 $f$ 在点 $x$ 处导数的公式。

设 $h > 0$ 是一个很小的数（我们称之为*步长*）。

*前向差分*公式：$f'(x) \approx \frac{f(x+h) - f(x)}{h}$。

*后向差分*公式：$f'(x) \approx \frac{f(x) - f(x-h)}{h}$。

*对称差分*公式：$f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}$。

设 $f(x) = x^3$。对于一系列步长 $h$，将导数 $f'(1)$ 的实际值与上述近似值进行比较。通过绘制每个公式的绝对误差 $E(h)$ 来完成此操作，其中

$E(h) = |\text{导数的实际值} - \text{使用步长 } h \text{ 的数值近似}|$。

前向、后向和对称差分公式在步长 $h \to 0$ 时都趋近于曲线 $y = f(x)$ 在点 $x$ 处切线的斜率，因此有理由期望 $h$ 越小，表达式就越精确。然而，我们在本节中将展示，在计算机上，情况并非如此。这可能会让许多初学者感到惊讶。非常重要的是要意识到，在编写导数代码时，如果 $h$ 太大或太小，可能会导致结果极不准确。

让我们研究在固定值 $x = 1$ 处这些近似的精度，并在改变 $h$ 时计算 $f'(1)$ 与近似值之间的绝对差值。下面的代码生成了 $E(h)$ 的图形，在这种情况下是

$E(h) = |3 - \text{近似值}|$

其中 $h$ 的范围是 $[10^{-20}, 1]$。

```python
import numpy as np
import matplotlib.pyplot as plt

# Range of h from 10^-20 to 10^0 (log scale)
h = np.logspace(-20, 0, 300)

# Point of interest
x = 1

# Define the function
f = lambda x: x**3

# Actual expression for f'(x)
actual = 3*x**2

fx = f(x)
fxp = f(x+h)
xm = f(x-h)

# Forward difference
est1 = (fxp-fx)/h

# Symmetric difference
est2 = (fxp-fxm)/(2*h)

# E(h)
err1 = abs(actual-est1)
err2 = abs(actual-est2)

# Plot the errors on log axes
plt.loglog(h,err2, 'k', lw=2)
plt.loglog(h,err1, 'r', lw=1)
plt.legend(['Symmetric difference', 'Forward difference'])
plt.xlabel(r'$h$')
plt.ylabel(r'Absolute error $E$')
plt.xlim([1e-20, 1])
plt.grid('on')
plt.show()
```

图 2.2 显示了两种近似（前向差分和对称差分）的对数坐标图。这些图显示了一些独特且令人惊讶的特征：

![](img/3b19ef036102b26c72fe818c2c2f6c91_69_0.png)

图 2.2：定义为 $|f'(1) - \text{近似值}|$ 的 $E(h)$ 被绘制出来，其中前向差分近似（细红线）和对称差分近似（粗黑线）。

### 2.2 微分公式的比较

57

- 对于每种近似，似乎都存在一个使误差最小化的最优 $h$ 值，即：
$$h_{\text{opt}} \sim \begin{cases} 10^{-8} & (\text{前向差分}) \\ 10^{-6} & (\text{对称差分}) \end{cases}$$
符号 $\sim$ 在此上下文中表示粗略的数量级估计。

- 最小误差（忽略小规模波动）大致为：
$$E(h_{\text{opt}}) \sim \begin{cases} 10^{-8} & (\text{前向差分}) \\ 10^{-11} & (\text{对称差分}) \end{cases}$$

- 对于 $h \gtrsim h_{\text{opt}}$，我们看到两种情况都呈现线性行为。由于这是一个对数-对数图，斜率为 $m$ 的直线实际上对应于幂律关系 $E(h) \sim h^m$。从图中我们看到
$$E(h \gtrsim h_{\text{opt}}) \sim \begin{cases} h & (\text{前向差分}) \\ h^2 & (\text{对称差分}) \end{cases}$$

- 对于 $10^{-16} \lesssim h \lesssim h_{\text{opt}}$，我们看到快速波动，但两种近似的总体趋势是
$$E(10^{-16} \lesssim h \lesssim h_{\text{opt}}) \sim h^{-1}.$$

- 对于 $h \lesssim 10^{-16}$，两种近似都给出相同的常数。

你应该尝试改变函数和计算导数的点 $x$。你应该看到，上述总结的任何观察结果都不受影响。你还应该验证后向差分近似给出的图形与前向差分图形基本相同（波动会略有不同）。

这里的关键要点是，数值导数的行为并不像我们可能预期的那样：更小的 $h$ 并不会产生更精确的估计。在编写导数代码时，始终使用 $h \approx h_{\text{opt}}$。

#### 讨论

- **机器精度。** 我们看到的 $E(h)$ 行为背后的原因是计算机使用二进制数这一事实。计算机使用 64 位二进制数字将任何实数表示为*浮点数*（或简称*浮点数*）。可以证明，这种精度是由一个称为*机器精度* $\varepsilon_{\text{mach}}$ 的数字决定的，它定义为 1 与下一个大于 1 的浮点数之间的距离。对于双精度浮点数（当今大多数计算机默认使用），我们有
$$\varepsilon_{\text{mach}} = 2^{-52} \approx 2.2 \times 10^{-16}.$$
关于 $\varepsilon_{\text{mach}}$ 如何计算的解释，请参见 [182]。机器精度是数值结果有时与理论预期大相径庭的主要原因之一。

例如，$\varepsilon_{\text{mach}}$ 是我们在图 2.2 中看到非常小的 $h$ 时出现平坦平台的原因。如果 $h \lesssim \varepsilon_{\text{mach}}$，$1+h$ 的浮点表示就是 1，并且近似公式给出零，因为 $f(x+h) = f(x-h) = f(x)$。因此，如果 $h$ 太小，$E(h) = 3$，如图中所示。

- **截断误差和舍入误差** 图形的 V 形是由于两种数值效应共同作用的结果。一种效应是*舍入误差* $E_R$，当一个数以浮点形式表示并根据一组约定向上或向下舍入时就会发生。可以证明

$$E_R \sim h^{-1},$$

因此 $E_R$ 在小 $h$ 时占主导地位。微小的波动是由于在不同的实数上应用了不同的舍入规则。

此外，还有*截断误差* $E_T$，它与近似公式的精度有关。事实上，*泰勒定理*（见 §2.4）告诉我们，前向和对称差分公式中的误差可以表示如下。

$$\text{前向差分： } f'(x) = \frac{f(x+h) - f(x)}{h} - \frac{h}{2} f''(\xi_1), \quad (2.1)$$

$$\text{对称差分： } f'(x) = \frac{f(x+h) - f(x-h)}{2h} - \frac{h^2}{6} f'''(\xi_2), \quad (2.2)$$

其中 $\xi_1, \xi_2 \in (x, x+h)$。截断误差就是上述每个误差项，源于对 $f$ 的无穷泰勒级数的截断。注意，这些余项中 $h$ 的幂次正是我们在 $E(h)$ 图中观察到的。在练习 2 中，你将探索一个更奇特的导数公式的 $E(h)$ 图。

- **大 O 表示法** 表达近似 (2.1)-(2.2) 精度的另一种方式是使用 $O(h^n)$ 表示法，其中 $n$ 由误差项的缩放决定。我们说前向差分公式是 $O(h)$ 近似，对称差分公式是 $O(h^2)$。指数 $n$ 越高，误差缩小得越快，因此不必使用极小的 $h$ 就能获得良好的精度。

### 2.3 泰勒级数

> 计算并绘制以下函数泰勒级数的部分和：
> a) $\sin x$, b) $\ln(1+x)$, c) $1/(1+x)$。
> 在每种情况下，泰勒级数在哪些 $x$ 值处收敛？

回顾一下，一个光滑函数 $f$ 在 $x=0$ 处展开的泰勒级数（也称为麦克劳林级数）由下式给出：

$$f(x) = f(0) + f'(0)x + \frac{f''(0)}{2!}x^2 + \frac{f'''(0)}{3!}x^3 + \dots = \sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n. \tag{2.3}$$

对于给定的函数，我们得到

$$\sin x = \sum_{n=1}^{\infty} \frac{(-1)^{n+1}}{(2n-1)!}x^{2n-1}, \tag{2.4}$$

$$\ln(1+x) = \sum_{n=1}^{\infty} \frac{(-1)^{n+1}}{n}x^n, \tag{2.5}$$

$$\frac{1}{1+x} = \sum_{n=0}^{\infty} (-x)^n. \tag{2.6}$$

代码 `taylor.ipynb` 绘制了函数 $y = \ln(1+x)$ 的图像，以及其泰勒级数直到 $x^{40}$ 项的部分和（图 2.3）。由于线条众多，或许可以只从第 5 个部分和开始绘制。前几个部分和除了表明它们是糟糕的近似之外，没有提供更多信息。

系统地为不同曲线着色也可能有所帮助。在我们的绘图中，我们逐渐调整 $(r,g,b)$ 值，使得随着项数增加，曲线变得更“蓝”（即通过将 $b$ 值从 0 增加到 1，并保持 $r=g=0$）。

从图中（以及进一步实验部分和中的项数），我们可以得出以下观察结果。

- $\sin x$ – 泰勒级数似乎对所有 $x \in \mathbb{R}$ 都收敛于 $\sin x$。
- $\ln(1+x)$ – 泰勒级数似乎对 $x \in (-1, 1)$ 收敛于 $\ln(1+x)$，可能在 $x=1$ 处也收敛。对于 $x > 1$，大 $n$ 的图像显示出发散（即 $y$ 值在 $x=1$ 的右侧邻域内变得任意大）。
- $\frac{1}{1+x}$ – 泰勒级数似乎也对 $x \in (-1, 1)$ 收敛于 $\frac{1}{1+x}$，与 $\ln(1+x)$ 类似。在 $x=1$ 处，泰勒级数给出交替值 $\pm 1$，因此显然不收敛于函数值 $\frac{1}{2}$。对于 $|x| > 1$，泰勒级数发散。

![](img/3b19ef036102b26c72fe818c2c2f6c91_73_0.png)

图 2.3：$y = \sin x$、$\ln(1 + x)$ 和 $\frac{1}{1+x}$（粗黑线）及其泰勒级数的图像。上图显示了级数中最多 7 项（直到 $x^{13}$ 项）。下图显示了级数中直到 $x^{40}$ 项的部分和，其中更蓝的线条表示项数更多。

```
taylor.ipynb (用于绘制图 2.3 中的中间图)

import numpy as np
import matplotlib.pyplot as plt

def nth_term(x,n):
    return -(-1)**n*x**n/n

n_max = 40
x = np.linspace(-0.99, 2, 100)
S = np.zeros_like(x)

for n in np.arange(1,n_max+1):
    S = S + nth_term(x,n)
    b=n/n_max
    if (n>=5):
        plt.plot(x,S,label='_nolegend_',
                 color = (0,0,b), lw=1)

plt.plot(x, np.log(1+x),lw=2,color='k')
plt.legend([r'$y=ln(1+x)$'], loc='upper left')
plt.xlim([-0.99, 2])
plt.ylim([-2,2])
plt.grid('on')
plt.show()
```

#### 讨论

- **收敛半径** 幂级数的收敛半径 $R$ 是一个实数，使得级数 $\sum a_n x^n$ 在 $|x| < R$ 时收敛，在 $|x| > R$ 时发散。区间 $(-R, R)$ 称为该级数的*收敛区间*。
  例如，级数 (2.6) 可以看作公比为 $x$ 的几何级数。我们知道，当 $|x| < 1$ 时，几何级数收敛于无穷级数和 $\frac{1}{1+x}$，而当 $|x| > 1$ 时发散，如图 2.3 所示。我们说该级数的收敛半径为 1。

- **比值判别法** 我们在上一章讨论了比较判别法。另一个有用的收敛判别法是以下称为*达朗贝尔比值判别法*的结果：

  **定理 2.1（比值判别法）** 设 $T_n$ 是一个序列，使得最终 $T_n \neq 0$。令
  $$L = \lim_{n \to \infty} \left| \frac{T_{n+1}}{T_n} \right|.$$
  如果 $L < 1$，则级数 $\sum T_n$ 收敛。如果 $L > 1$，则级数 $\sum T_n$ 发散。

  将比值判别法应用于级数 (2.4) 得到
  $$L = \lim_{n \to \infty} \frac{x^2}{2n(2n+1)} = 0, \text{ 对所有 } x \in \mathbb{R}.$$
  这证明了我们的猜想，即泰勒级数对所有 $x$ 都收敛。
  然而，我们尚未证明该级数收敛于 $\sin x$（我们只证明了它收敛于某个函数）。我们将在下一节中回到这个问题。

- **幂级数的微分与积分** $\frac{1}{1+x}$ 和 $\ln(1+x)$ 的泰勒级数之间存在关系。以下是分析学中一个非常有用的定理：

  > **定理 2.2** *级数 $\sum a_n x^n$ 在其收敛区间内可以逐项微分和积分。所得的幂级数具有相同的收敛半径。*

  利用这个结果，只要 $|x| < 1$，我们就可以对等式 2.6 的两边关于 $x$ 进行积分，从而精确地得到等式 2.5。这证明了我们的猜想，即这两个级数共享相同的收敛区间。
  然而，我们尚未确定在端点 $x = \pm 1$ 处的收敛性。我们将在下一节中讨论这一点。

### 2.4 泰勒定理与余项

假设我们用以下多项式（通过截断其泰勒级数 $P(x)$ 得到）来近似 $\sin x$ 和 $\ln(1+x)$：

$$\sin x \approx P_{2N-1}(x) := x - \frac{x^3}{3!} + \frac{x^5}{5!} \dots + (-1)^{N+1} \frac{x^{2N-1}}{(2N-1)!} = \sum_{n=1}^{N} \frac{(-1)^{n+1}}{(2n-1)!} x^{2n-1}, \quad (2.7)$$

$$\ln(1+x) \approx P_N(x) := x - \frac{x^2}{2} + \frac{x^3}{3} \dots (-1)^{N+1} \frac{x^N}{N} = \sum_{n=1}^{N} \frac{(-1)^{n+1}}{n} x^n. \quad (2.8)$$

通过研究函数与其 $k$ 阶多项式近似之间的差来量化这些近似的准确性：

$$R_k(x) = f(x) - P_k(x).$$

你可能已经熟悉通过截断泰勒级数的有限项来将函数 $f(x)$ 近似为 $k$ 阶多项式 $P_k(x)$。在大学里，我们不仅关心级数本身，还关心展开中的误差项（“余项”），由 $R_k(x)$ 定义。以下定理给出了余项的一个有用表达式。

**定理 2.3（泰勒定理）** 设 $I = [a, b]$ 且 $N = 0, 1, 2 \dots$。假设 $f$ 及其导数 $f', f'', \dots f^{(N)}$ 在 $I$ 上连续，且 $f^{(N+1)}$ 在 $(a, b)$ 上存在。如果 $x_0 \in I$，那么，对于 $\forall x \in I \setminus \{x_0\}$，$\exists \xi$ 在 $x$ 和 $x_0$ 之间，使得

$$f(x) = f(x_0) + f'(x_0)(x - x_0) + \dots + \frac{f^{(N)}(x_0)}{N!} (x - x_0)^N + R_N(x)$$

$$\text{其中} \quad R_N(x) = \frac{f^{(N+1)}(\xi)}{(N+1)!} (x - x_0)^{N+1}$$

注意，当 $x = x_0$ 时，等式是平凡的。

尽管该定理以研究函数多项式展开的英国数学家*布鲁克·泰勒*（1685–1731）的名字命名，但提供余项表达式的是*约瑟夫-路易·拉格朗日*（1736–1813）。$R_n$ 通常被称为余项的*拉格朗日形式*。

在这种形式中，由于未知数 $\xi$ 的出现，余项并未完全确定。然而，在实践中，这个表达式足以让我们对 $R$ 设定一个界限，从而让我们了解误差的量级。

将泰勒定理应用于 $f(x) = \ln(1+x)$，发现余项 $R_N$ 为

$$R_N(x) = \frac{(-1)^N}{N+1} \left( \frac{x}{1+\xi} \right)^{N+1}, \quad \text{对于某个 } \xi \in (0, x). \quad (2.9)$$

在定义域 $0 < x \leq 1$（泰勒级数收敛的地方），我们发现 $|R_N(x)|$ 的界限为：

$$\frac{1}{N+1} \left( \frac{x}{1+x} \right)^{N+1} < |R_N(x)| < \frac{1}{N+1} x^{N+1}. \quad (2.10)$$

随着多项式阶数 $N$ 的增加，我们期望近似的质量会提高，因此 $R_N(x)$ 应该趋近于 0。确实，当 $N \to \infty$ 时，(2.10) 的右边趋于零。这意味着对于所有 $x \in (0, 1]$，$f$ 的泰勒级数收敛于 $f(x)$（而不是其他任何函数）$^1$。

有趣的是，这也解释了为什么我们可以在 $x = 1$ 处计算泰勒级数，得到我们在 §1.4 中见过的熟悉的 $\ln 2$ 级数。

代码 `taylorthm.ipynb` 计算固定 $x \in (0, 1]$ 处的 $R_N(x)$，并将其绘制为 $N$ 的函数。图 2.4 显示了当 $\ln(1+x)$ 由 $N$ 阶泰勒多项式近似时，$R_N(x = 0.4)$ 的图像（实红线）。$|R_N|$ 的上下界（等式 2.10）以虚线显示。该图表明泰勒定理成立，并且常数 $\xi$ 必须接近 0。

现在让我们转向函数 $f(x) = \sin x$。由于 $x$ 的偶次幂系数为零，$2N$ 阶近似与 $(2N - 1)$ 阶近似相同。换句话说，$R_{2N}(x) = R_{2N-1}(x)$。使用泰勒定理计算余项，我们发现

$$R_{2N-1}(x) = R_{2N}(x) = \frac{(-1)^N \cos \xi}{(2N+1)!} x^{2N+1}, \quad \text{对于某个 } \xi \in (0, x).$$

注意余弦在区间 $(0, 0.4)$ 上是正的且递减。因此，我们得到 $|R_N|$ 的上下界：

$$\frac{\cos x}{(2N+1)!} x^{2N+1} < |R_{2N-1}(x)| = |R_{2N}(x)| < \frac{1}{(2N+1)!} x^{2N+1}. \quad (2.11)$$

在图 2.4 中，我们可以看到余项及其界限几乎无法区分，直到大约 $N = 12$ 时，$|R_N|$ 在缩小到小于 $\varepsilon_{\text{mach}} \approx 10^{-16}$ 的小数量级时违反了界限。这是由于两个几乎相等的数（即 $f(x)$ 和 $P_N(x)$）相减而产生的额外误差。

在这两种情况下，我们的结论是泰勒定理得到了验证。此外，我们还看到 $\sin x$ 的泰勒级数比 $\ln(1+x)$ 的收敛速度快得多。当我们达到 12 阶多项式时，$\sin x$ 的近似非常好，误差小于 $\varepsilon_{\text{mach}}$。

$^1$ 眼尖的读者可能还记得图 2.3，$\ln(1+x)$ 的泰勒级数在 $-1 < x < 0$ 时也收敛于 $\ln(1+x)$。然而，我们的证明在这种情况下不适用，因为从等式 2.9 不再能得出 $R_N(x) \to 0$。在这种情况下需要不同的技术（例如，对另一个泰勒级数进行积分）。

#### 2.4 余项

![](img/3b19ef036102b26c72fe818c2c2f6c91_78_0.png)

图 2.4：函数 $\ln(1 + x)$（上图）和 $\sin x$（下图）的余项绝对值 $|R_N(x)|$，在 $x = 0.4$ 处求值，并作为 $N$（逼近多项式的阶数）的函数绘制。随着 $N$ 增大，余项趋近于零。$|R_N|$ 的界用虚线绘制。

#### 讨论

-   **比值引理。** 我们在上一节中证明了 $\sin x$ 的泰勒级数收敛，但仍需证明它收敛到 $\sin x$。下面是一个非常有用的结果，将帮助我们证明这一点。

**定理 2.4（比值引理）** 设 $a_n$ 是一个序列，满足 $a_n > 0$。假设 $L$ 是一个常数，满足 $0 < L < 1$，且最终有 $a_{n+1}/a_n \le L$。那么，$a_n$ 收敛到 0。

令 $a_N$ 为出现在式 2.11 右侧的序列 $|x|^{2N+1}/(2N + 1)!$（其中 $x \neq 0$）。那么比值 $a_{N+1}/a_N = \frac{x^2}{(2N+3)(2N+2)} \to 0$，无论 $x$ 取何值。比值引理表明 $a_N \to 0$，因此余项 $R_N \to 0$。这证明了 $\sin x$ 的泰勒级数对所有 $x \in \mathbb{R}$ 都收敛到 $\sin x$。

-   **一个病态函数。** 你可能想知道，一个函数的泰勒级数是否可能收敛到一个不同的函数。答案是肯定的！这里有一个经典的反例。定义 $f : \mathbb{R} \to \mathbb{R}$ 为

$$f(x) = \begin{cases} e^{-1/x^2} & \text{if } x \neq 0, \\ 0 & \text{if } x = 0. \end{cases}$$

可以证明，对于所有 $n \in \mathbb{N}$，$f^{(n)}(0) = 0$（计算细节参见例如 [91]）。因此，$f$ 的泰勒级数处处收敛到 0，但仅在 $x = 0$ 这一个点上与 $f$ 重合。

```python
import numpy as np
import matplotlib.pyplot as plt

def Nth_term(x,N):
    return -(-1)**N*x**N/N

x = 0.4
N_max = 15
Nlist = np.arange(1,N_max+1)
P = 0
PNlist = []
lowlist = []
hilist = []

for N in Nlist:
    P = P + Nth_term(x,N)
    PNlist.append(P)
    Np = N+1
    low = (x/(1+x))**Np/Np
    lowlist.append(low)
    hi = x**Np/Np
    hilist.append(hi)

RN = abs(PNlist-np.log(1+x))

plt.semilogy(Nlist, RN, lw=2,
             color = 'r')
plt.semilogy(Nlist,lowlist,'r:',
             Nlist,hilist, 'r:')
plt.legend([r'$|R_N(x=0.4)|$'])
plt.xticks(Nlist)
plt.xlim([1,N_max])
plt.xlabel('Polynomial order N')
plt.ylim([1e-10,0.1])
plt.grid('on')
plt.show()
```

### 2.5 一个连续但处处不可微的函数

> 1872年，卡尔·魏尔斯特拉斯宣布发现了一个在 $\mathbb{R}$ 上连续但处处不可微的函数。*魏尔斯特拉斯函数* $f : \mathbb{R} \to \mathbb{R}$ 由下式给出

$$f(x) = \sum_{n=0}^{\infty} a^n \cos(b^n \pi x),$$

其中 $a \in (0, 1)$，$b$ 是一个奇数整数，且 $ab > 1 + \frac{3\pi}{2}$。

绘制一些 $a$ 和 $b$ 选择下的魏尔斯特拉斯函数。

一个函数在可微的地方是连续的。然而，19世纪末的数学界惊讶地发现，其逆命题并不成立。魏尔斯特拉斯函数可以说是数学中最著名的反例，它推动了分析学严格基础的发展。尽管魏尔斯特拉斯的反例是第一个被发表的，也无疑是最具影响力的，但早在1830年，波尔查诺就发现了这样的病态函数。现在已知有许多这样的函数例子。

该函数的精确图像不得不等到计算机的出现（这几十年来无疑让数学家们感到沮丧）。幸运的是，我们可以使用 Python 来可视化魏尔斯特拉斯的原始函数。下面的代码生成一个交互式图形用户界面，带有两个滑块用于调整 $a$ 和 $b$ 的值（图 2.5）。代码看起来很长，但它只是我们在 §1.7 中使用的单滑块代码的简单扩展。

使用这个图形用户界面，我们看到参数 $a$ 调整小尺度波动的幅度（当 $a \to 0$ 时，$f$ 简化为一个规则的余弦曲线）。参数 $b$ 调整小尺度波动的密度（更高的 $b$ 给出更多具有高频振荡的子结构）。

图形用户界面还允许我们放大曲线，揭示自相似（或类分形）的振荡结构。这种自相似性是曲线不可微的关键直观原因：放大总是揭示相同的振荡，这意味着曲线上没有光滑的线段，尽管该函数在 $\mathbb{R}$ 上是连续的。

虽然这些性质可能很容易直观理解，但魏尔斯特拉斯的原始证明相当技术性。我们建议感兴趣的读者参阅 [161] 以获得可读的证明过程。应该提到的是，条件 $ab > 1 + 3\pi/2$ 和 $b$ 为奇数整数都是魏尔斯特拉斯自己工作中的特定条件。哈代证明了唯一需要的条件是 $ab > 1$ 和 $b > 1$（$b$ 不一定是整数）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_81_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_81_1.png)

图 2.5：魏尔斯特拉斯函数在两个非常不同的尺度上，显示其自相似结构。

#### 讨论

-   **其他“怪物”。** 庞加莱曾将魏尔斯特拉斯函数描述为“怪物”。这里还有两个著名的“怪物”。这两个函数都将在练习中探讨。
    -   *布朗冈函数*。对于 $m = 0, 1, 2 \dots$，令 $f_m : \mathbb{R} \to \mathbb{R}$ 定义为
        $$f_0(x) = \min\{|x - k|, k \in \mathbb{Z}\}, \quad f_m(x) = \frac{1}{2^m} f_0(2^m x).$$
        布朗冈函数 $g : \mathbb{R} \to \mathbb{R}$ 定义为 $g(x) = \sum_0^\infty f_m(x)$。它在 $\mathbb{R}$ 上连续但处处不可微。
    -   *黎曼函数* $R : \mathbb{R} \to \mathbb{R}$ 定义为
        $$R(x) = \sum_{k=1}^\infty \frac{\sin(k^2 x)}{k^2}. \tag{2.12}$$
        黎曼推测 $R$ 处处不可微，魏尔斯特拉斯在构造他的反例时从这个函数中汲取了灵感。然而，现在已知 $R$ 仅在形如 $\pi a/b$ 的点上可微，其中 $a, b$ 是互质的奇数整数。

延伸阅读。关于连续、处处不可微函数的历史叙述和易懂材料，参见 [118, 202]。更全面的处理可以在 [98] 中找到。

```python
# weierstrass.ipynb (for plotting fig. 2.5)

import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib

# Create an interactive GUI

# Initial values of a and b
# Maximum number of term in the series
# x values (need high resolution)

a, b = 0.5, 13
m_max = 25
x = np.linspace(-2, 2, 2500)

# Each term in the series. Pass a and b as arguments so they can be updated with the slider

def fn(x, n, a, b):
    return a**n*np.cos(np.pi*x*b**n)

# The Weierstrass function
# Sum the terms from n = 0 to m_max

def g(x, a, b):
    S = np.zeros_like(x)
    for i in np.arange(0,m_max+1):
        S = S + fn(x,i,a,b)
    return S

# Leave a space at the bottom for sliders

fig,ax = plt.subplots()
plt.subplots_adjust(bottom=0.2)

# Plot Weierstrass function (thin black line)

Wfunc, = plt.plot(x, g(x,a,b),'k', lw=0.5)
plt.xlim([-2,2])
plt.ylim([-2,2])
plt.grid('on')
plt.title('The Weierstrass Function')

# Create a slider for a ∈ (0, 1)

axa = plt.axes([0.15, 0.05, 0.7, 0.02])
a_slide = Slider(axa, 'a', 0, 1,
                 valstep=0.01, valinit=a)

# Create a slider for b

axb = plt.axes([0.15, 0.1, 0.7, 0.02])
b_slide = Slider(axb, 'b', 1, 25,
                 valstep=0.01, valinit=b)

# Update the plot if slider is changed
# Take a and b from sliders

def update(val):
    a = a_slide.val
    b = b_slide.val
    Wfunc.set_ydata(g(x,a,b))
    fig.canvas.draw_idle()

# Redraw

a_slide.on_changed(update)
b_slide.on_changed(update)

plt.show()
```

### 2.6 使用梯形法则进行积分

> 将区间 $[a, b]$ 划分为 $n$ 个等长的子区间 $[x_0, x_1], [x_1, x_2] \dots [x_{n-1}, x_n]$（其中 $x_0 = a$ 且 $x_n = b$）。令 $h = (b - a)/n$。*梯形法则*（或梯形公式）指出，积分 $\int_a^b f(x) \, \mathrm{d}x$ 可以近似为：

$$\int_a^b f(x) \, \mathrm{d}x \approx \frac{h}{2} \left[ y_0 + y_1 + 2 \sum_{i=1}^{n-1} y_i \right], \tag{2.13}$$

其中 $y_i = f(x_i)$。我们说等式右边是使用 $n$ 个条带的梯形法则对积分的近似。

使用梯形法则近似积分 $\int_1^2 \ln x \, \mathrm{d}x$。
答案的精度如何随每个条带的宽度 $h$ 变化？

梯形法则将曲线 $y = f(x)$ 下的面积近似为 $n$ 个等距梯形的面积之和。图 2.6 的左图展示了 $f(x) = \ln x$ 使用 10 个梯形或*条带*的这一思想。曲线的凹性表明梯形法则的估计值将小于实际答案。

类似于 §2.2 中导数的误差分析，我们可以通过定义 $E(h)$ 为梯形法则估计值与实际答案之间的绝对差来研究数值积分中的误差。后者可以通过分部积分得到，即 $\int_1^2 \ln x \, \mathrm{d}x = [x \ln x - x]_1^2 = 2 \ln 2 - 1$。因此，我们发现

$$E(h) = (2 \ln 2 - 1 - \text{梯形法则估计值}) > 0.$$

$E(h)$ 的图像（由代码 `trapezium.ipynb` 生成）显示在图 2.6 的右侧。由于 $E(h)$ 在对数图上看起来是一条直线，我们可以将这种行为近似为 $E \propto h^k$，其中 $k$ 是直线的斜率。Python 告诉我们

$$\text{直线的斜率} = 1.99999.$$

因此，我们推测梯形法则是一个 $O(h^2)$ 近似。

![](img/3b19ef036102b26c72fe818c2c2f6c91_83_0.png)

### 2.6 使用梯形法则进行积分

#### 讨论

- **误差项。** 可以证明（例如 [182]），梯形法则中的误差项可以写成

$$\int_a^b f(x) \, \mathrm{d}x = \frac{h}{2} \left[ y_0 + y_1 + 2 \sum_{i=1}^{n-1} y_i \right] - \frac{(b-a)h^2}{12} f''(\xi), \quad (2.14)$$

其中 $\xi \in (a, b)$。误差项中 $h$ 的指数证实了我们的发现，即梯形法则是一个 $O(h^2)$ 近似。从公式中注意，如果 $f$ 是线性函数，误差会消失。这与几何图像一致——直线下的面积*恰好*是一个梯形。

- **numpy.trapz** NumPy 实际上内置了梯形法则。查阅 NumPy 文档中的 `trapz` 命令，并验证它是否给出了与我们自己代码相同的结果。

```
trapezium.ipynb (用于绘制图 2.6)

import numpy as np
import matplotlib.pyplot as plt

a, b = 1, 2
N = np.round(np.logspace(2,5))
actual= 2*np.log(2)-1
hlist = (b-a)/N
error = []

def trapz(y,h):
    return h*(sum(y)-(y[0]+y[-1]))/2

for n in N:
    x = np.linspace(a,b,int(n+1))
    y = np.log(x)
    h = (b-a)/n
    estim = trapz(y,h)
    error.append(actual-estim)

plt.loglog(hlist, np.abs(error))
plt.xlim([1e-5, 1e-2])
plt.xlabel('h')
plt.ylabel('E(h)')
plt.grid('on')
plt.show()

k=(np.log(error[0])-np.log(error[-1]))/\
   (np.log(hlist[0])-np.log(hlist[-1]))
print(f'Gradient of line = {k:.5f}.')
```

### 2.7 使用辛普森法则进行积分

> 将区间 $[a, b]$ 划分为 $2n$ 个相等的子区间 $[x_0, x_1], [x_1, x_2] \dots [x_{2n-1}, x_{2n}]$（其中 $x_0 = a$ 且 $x_{2n} = b$）。令 $h = (b - a)/2n$。

辛普森法则指出，积分 $\int_a^b f(x) \, \mathrm{d}x$ 可以近似为：

$$\int_a^b f(x) \, \mathrm{d}x \approx \frac{h}{3} \left[ y_0 + y_{2n} + 4 \sum_{i=1}^{n} y_{2i-1} + 2 \sum_{i=1}^{n-1} y_{2i} \right], \quad (2.15)$$

其中 $y_i = f(x_i)$。

使用辛普森法则近似积分 $\int_1^2 \ln x \, \mathrm{d}x$。

答案的精度如何随每个条带的宽度变化？

托马斯·辛普森（1710–1761）是一位英国自学成才的数学家，如今因其积分法则而闻名（尽管，正如他自己所承认的，牛顿和一些先前的数学家已经知道了这个结果）。

在辛普森法则中，曲线 $y = f(x)$ 使用在每个子区间 $[x_i, x_{i+2}]$ 上绘制的抛物线来近似。每条抛物线经过三个点，即 $(x_i, y_i)$、$(x_{i+1}, y_{i+1})$ 和 $(x_{i+2}, y_{i+2})$。为了便于与梯形法则比较，我们说公式 (2.15) 使用 $n$ 个条带，每个条带宽度为 $H \equiv 2h$，其中 $h$ 是每个子条带的宽度。这意味着每个条带绘制一条抛物线。图 2.7（左图）展示了使用 10 个条带的方案：粗红色垂直虚线显示了 $x_0, x_2, \dots x_{20}$ 处的条带边界。细蓝色虚线是 $x_1, x_3, \dots x_{19}$ 处的条带中心。

像之前一样，我们将近似中的绝对误差定义为

$$E(H) = |2 \ln 2 - 1 - \text{辛普森法则估计值}|.$$

$E(H)$ 的图形如图 2.7 右图所示。为了便于与梯形法则的结果比较，我们在与图 2.6 相同的定义域上绘制此图。我们可以从该图中得出一些有趣的观察。

![](img/3b19ef036102b26c72fe818c2c2f6c91_85_0.png)

图 2.7：辛普森法则。*左图*：使用 10 个条带（20 个子条带）对 $\int_1^2 \ln x \, \mathrm{d}x$ 进行积分的方案。*右图*：误差 $E(H)$ 绘制在对数尺度上。定义域与图 2.6 相同，以便于比较。

- 在相同条带数量下，误差值比使用梯形法则的误差小几个数量级。例如，使用条带宽度 $10^{-2}$ 时，辛普森法则给出了一个惊人准确的答案，$E \sim 10^{-11}$，但对于梯形法则，我们发现一个大得多的 $E \sim 10^{-5}$。

- 曲线似乎有两个不同的区域。直线部分在 $H \gtrsim 10^{-3}$ 时，以及较小 $H$ 时的振荡部分。Python 告诉我们直线部分的梯度值为

Gradient of line = 3.99997。

因此，我们推测辛普森法则是一个 $O(h^4)$ 近似。结合前一点，我们得出结论：辛普森法则在精度方面是一种优越得多的方法（代价是计算量增加）。

- 曲线的振荡部分出现在 $E(H) \sim 10^{-15}$ 附近。这个量级与 $\varepsilon_{\text{mach}}$ 相当。实际上，我们只是在计算 $E(H)$ 时减去两个几乎相等的数字时看到了数值伪影。

以下是绘制 $E(H)$ 和计算直线部分梯度的代码。

```
simpson.ipynb (用于绘制图 2.7)

import numpy as np
import matplotlib.pyplot as plt

a, b = 1, 2
N = np.round(np.logspace(2,5,300))
actual= 2*np.log(2)-1
Hlist = (b-a)/N
error = []

def simp(y,h):
    return (h/3)*(y[0]+y[-1]+\
    4*sum(y[1:-1:2])+2*sum(y[2:-1:2]))

for n in N:
    n2 = 2*n
    x = np.linspace(a,b,int(n2+1))
    y = np.log(x)
    h = (b-a)/n2
    estim = simp(y,h)
    error.append(actual-estim)

plt.loglog(Hlist , np.abs(error))
plt.xlim([1e-5,1e-2])
plt.xlabel('H')
plt.ylabel('E(H)')
plt.grid('on')
plt.show()

k=(np.log(error[0])-np.log(error[50]))/\
   (np.log(Hlist[0])-np.log(Hlist[50]))
print(f'Gradient of line = {k:.5f}.')
```

#### 讨论

- **更小的 $h$ 并不总是更好。** 正如我们在数值微分中看到的，数值积分中也存在类似的现象：更小的 $h$ 并不总是保证更准确的答案。图 2.7 显示，最小条带宽度（低于此值舍入误差占主导）出现在 $10^{-3}$ 左右。

- **误差项。** 可以证明（例如 [182]），辛普森法则中的误差项可以写成

$$\int_a^b f(x) \, \mathrm{d}x = \frac{h}{3} \left[ y_0 + y_{2n} + 4 \sum_{i=1}^n y_{2i-1} + 2 \sum_{i=1}^{n-1} y_{2i} \right] - \frac{(b-a)h^4}{180} f^{(4)}(\xi),$$

其中 $\xi \in (a, b)$。误差项的推导出人意料地比梯形法则困难得多。
误差项中 $h$ 的指数证实了我们的推测，即辛普森法则是一个 $O(h^4)$ 近似。
从公式中注意，如果 $f$ 是三次函数，误差会消失。考虑到辛普森法则是基于抛物线的，这也令人惊讶。如果我们考虑 $[x_0, x_2]$ 上单个条带的最简单情况，该公式表明，给定此区间上的三次曲线，我们可以绘制一条抛物线，该抛物线在 3 个点（$x = x_0, x_1, x_2$）与三次曲线相交，使得三次曲线和抛物线下的面积完全相同！参见练习 9。
另一个有趣的观察是，误差项允许我们通过将误差项的大小设置为大约 $\varepsilon_{\text{mach}}$ 来估计最小条带宽度。我们发现

$$H_{\min} = 2h_{\min} \sim 2 \left( \frac{180}{(b-a)f^{(4)}(\xi)} \varepsilon_{\text{mach}} \right)^{1/4}.$$

对于 $[1, 2]$ 上的 $f(x) = \ln x$ 且 $|f^{(4)}(\xi)| \geqslant \frac{3}{8}$，我们得到一个保守估计 $H_{\min} \lesssim 1.1 \times 10^{-3}$。这与我们在图 2.7 中看到的情况非常吻合。梯形法则的类似 $h_{\min}$ 计算留作练习。

- **龙贝格积分。** 事实上，梯形法则和辛普森法则之间存在一种美妙的联系。每种方法都在一个条带上使用 $n$ 次多项式（分别为 $n=1$ 和 2）来近似函数 $y = f(x)$。显然，可以通过在每个条带上使用更高阶的多项式来扩展这种近似。这种迭代构造在称为*龙贝格积分*的技术中被形式化，该技术在数值应用中经常使用，因为它具有易于使用迭代方案实现的优点。
梯形法则是最低阶（$O(h^2)$）的龙贝格积分，辛普森法则是下一阶（$O(h^4)$）的龙贝格积分。下一阶（$O(h^6)$）的龙贝格积分基于将每个条带划分为 4 个子条带，并使用 4 阶多项式在条带上近似 $f(x)$。这种近似称为*布尔斯法则*，将在练习 11 中探讨。
*维尔纳·龙贝格*（1909–2003）是一位德国数学家，他逃离了纳粹德国并在挪威定居。他的积分方法基于麦克劳林和惠更斯先前的工作。*乔治·布尔*（1815–1864）是一位英国数学家和符号逻辑的发明者，我们现在称之为*布尔代数*。

### 2.8 广义积分

对以下积分进行数值计算。
$I_1 = \int_0^\infty e^{-x^2} \, \mathrm{d}x, \quad I_2 = \int_0^\infty x^2 e^{-x^2} \, \mathrm{d}x, \quad I_3 = \int_0^\infty \frac{\sin x}{x} \, \mathrm{d}x.$

*广义积分*是指积分限包含 $\infty$，或者被积函数在某个积分限处未定义（例如 $I_3$ 的被积函数在 $x = 0$ 处未定义）的积分。

在进行数值积分时，首先绘制被积函数的图像以观察其在积分域上的行为总是有用的。这能为我们提供关于预期答案类型的线索。任何不连续性或发散性都会在这一步显现，然后我们就可以断定积分发散，或者有策略地规划如何处理这些不连续点。$I_1$ 到 $I_3$ 的被积函数图像如图 2.8 所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_88_0.png)

图 2.8：$I_1$ 到 $I_3$ 的被积函数图像（从上到下）。

我们看到，所有被积函数在 $x \to \infty$ 时似乎都收敛于 $y = 0$。然而，仅凭这种渐近行为并不能保证积分收敛（毕竟，$\int_1^\infty \frac{1}{x} \, \mathrm{d}x$ 是发散的）。但我们的图形分析并未揭示任何明显发散的积分。

你可能还会注意到，对于 $I_3$，被积函数在 $x \to 0$ 时并不发散，而是趋近于 1（这是由于极限 $\lim_{x \to 0} (\sin x / x) = 1$，参见公式 1.6）。为避免除以零，从数值计算的角度，将 $I_3$ 的被积函数定义为如下形式可能很有用：

$$f(x) = \begin{cases} \frac{\sin x}{x} & x \neq 0, \\ 1 & x = 0. \end{cases}$$

这使得 $f$ 在 $\mathbb{R}$ 上连续。

现在让我们看看如何在 Python 中计算这些广义积分。

#### 第一种解法：quad

处理广义积分最快捷的方法是使用 `scipy.integrate.quad`，它接受参数中的 $\infty$（`np.inf`）。计算 $I_1$ 的代码已在本章开头（§2.1）展示。使用 quad，我们得到以下积分值及其误差估计。

```
I1, err1 = (0.8862269254527579, 7.101318390472462e-09)
I2, err2 = (0.4431134627263801, 8.053142703522972e-09)
I3, err3 = (2.247867963468921, 3.2903230524472544)
```

$I_1$ 和 $I_2$ 的误差估计看起来小得令人放心，但 $I_3$ 的误差估计却大得惊人（甚至比答案本身还大！）。Python 还给出警告信息：“积分可能发散，或收敛缓慢”。需要进一步研究。

quad 方法确实非常简单，但它让我们对数学上发生的事情知之甚少。当编码变成一个不透明的黑箱时，数学与计算之间的互动就变得不那么有意义，问题本身也失去了数学上的启发性。

#### 第二种解法：变量替换

让我们来看一种更透明的方法，这次不使用 quad。
所有积分都涉及无穷限。但*无穷大*不是一个二进制数，因此要进行数值计算，我们必须用一个有限的极限来替换无穷大。但简单地用一个很大的数替换无穷大并不总是有效。毕竟，这个“很大的数”应该有多大并不明确。

这里有一个更精妙的策略。为了计算 $I = \int_0^\infty f(x) \, dx$，我们首先将其拆分为两个积分：

$$I = \int_0^\alpha f(x) \, dx + \int_\alpha^\infty f(x) \, dx,$$

其中分界点 $\alpha$ 是一个待定的正数。对于第二个积分，使用变量替换将极限 $\infty$ 转换为一个有限数。让我们尝试 $u = 1/x$（根据被积函数的行为，不同的替换可能效果更好）。这得到

$$I = \int_0^\alpha f(x) \, dx + \int_0^{1/\alpha} \frac{f(1/u)}{u^2} \, du. \qquad (2.16)$$

当 $\alpha = 1$ 时，两项也可以合并为一个积分（将哑变量 $u$ 重命名为 $x$）

$$I = \int_0^1 \left[ f(x) + \frac{f(1/x)}{x^2} \right] \, dx. \qquad (2.17)$$

让我们尝试使用公式 (2.16) 并用辛普森法则来计算每个积分，以处理 $I_1$。你可以使用我们自己的辛普森法则代码，或者等效地使用 `scipy.integrate.simpson`。
假设精确答案为

$$I_1 = \frac{\sqrt{\pi}}{2}.$$

（我们将在讨论部分解释这一点。）让我们改变分界点 $\alpha$ 的值，观察误差如何变化。在辛普森法则中使用 $h = 10^{-3}$，代码 `improper.ipynb` 生成了图 2.9。

![](img/3b19ef036102b26c72fe818c2c2f6c91_90_0.png)

图 2.9：通过将 $I_1 = \int_0^\infty e^{-x^2} \, dx$ 拆分为两个积分（公式 2.16）并使用 $h = 10^{-3}$ 的辛普森法则进行计算时的精度。该图显示了绝对误差随分界点 $\alpha$ 变化的情况。当 $\alpha \gtrsim 5$ 时，绝对误差最小。

图 2.9 显示，当 $\alpha$ 在 5 左右时，精度最佳（此时绝对误差受机器精度限制）。尽管如此，对于任何 $\alpha$，最差的精度仍然是可观的 13 位小数。取 $\alpha = 5$，Python 给出了以下精确到 15 位小数的优秀估计：

```
integ = 0.886226925452758
exact = 0.8862269254527579
```

代码中的几个要点：

- 在计算公式 2.16 中的第二个积分时，我们选择了一个很小的截断值作为下限（代码中为 $10^{-8}$）来代替零，因为零会导致除零错误。检查积分结果对该微小截断值的选择不敏感总是一个好主意。实际上，将截断值改变几个数量级并不会改变图形的形状。
- 辛普森法则要求偶数个条带，*即* `np.linspace(a, b, N)` 中的点数 N 为奇数。我们使用函数确保 N 为奇数

    `makeodd(N) = N + 1 - (N%2)`。

    语法 `N%2` 给出 N 除以 2 的余数。因此，当 N 为奇数时，该函数返回 N；当 N 为偶数时，返回 N+1。
- 然而，SciPy 的 `integrate.simpson` 即使没有我们的 `makeodd` 函数也能工作，但应该注意该程序如何处理奇数个半条带。根据你的 SciPy 版本，结果可能不同。更多细节，请查阅 SciPy 的文档²。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import simpson

alpha = np.linspace(0.05, 7, 500)
error = []
f = lambda x: np.exp(-x**2)
g = lambda x: np.exp(-1/x**2)/x**2

exact = 0.5*np.sqrt(np.pi)
h = 1e-3

def makeodd(N):
    return N + 1 - (N%2)

for a in alpha:
    N1 = int(a/h)
    N2 = int(1/(a*h))
    x1 = np.linspace(0, a, makeodd(N1))
    x2 = np.linspace(1e-8, 1/a, makeodd(N2))
    integ = simpson(f(x1),x1)+simpson(g(x2),x2)
    err = abs(exact-integ)
    error.append(err)

plt.semilogy(alpha,error,'g')
plt.xlim([0,max(alpha)])
plt.xlabel(r'$\alpha$')
plt.ylabel('Absolute error')
plt.grid('on')
plt.show()
```

将同样的拆分技巧应用于积分 $I_2$，你应该会发现绝对误差有类似的行为。为了求出精确答案，可以进行分部积分，并利用之前得到的精确结果推导出

$$I_2 = \frac{\sqrt{\pi}}{4}.$$

取 $\alpha = 5$，Python 给出了精确到 15 位小数的优秀估计。

```
integ = 0.44311346272637947
exact = 0.44311346272637897
```

最后，对于积分 $I_3$，我们的技巧得到

$$I_3 = \int_0^\alpha \frac{\sin x}{x} \, \mathrm{d}x + \int_0^{1/\alpha} \frac{\sin(1/x)}{x} \, \mathrm{d}x.$$

对于小的 $x$，$\sin(1/x)$ 项波动非常快。数值积分这一项所产生的误差是巨大的（可以试试看！）。

我们可以尝试忽略第二个麻烦的积分，只计算第一个积分到一个很大的有限数 $\alpha = A$，即我们做如下近似

$$I_3 \approx \int_0^A \frac{\sin x}{x} \, \mathrm{d}x.$$

如图 2.10 所示，该积分收敛非常缓慢。此处我们使用了梯形法则，条带宽度 $h = 10^{-3}$，并假设精确答案为

$$I_3 = \frac{\pi}{2}.$$

（这将在讨论部分解释）。从图 2.10 可以清楚地看出，我们需要积分到相当大的数值才能达到高精度。更准确地说，随着 $A$ 的增加，误差波动越来越大，但存在一个包络线 $A \propto (\text{error})^{-1}$，它保证了可达到的最小精度。例如，我们可以推断，要达到精确到 $p$ 位小数的答案（即误差必须至多为 $0.5 \times 10^{-P}$），当 $A \approx 2 \times 10^P$ 时可以实现（受舍入误差限制）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_92_0.png)

尽管我们已经使用多种不同的数值方法处理了这些积分，但也可以使用 Python 的符号数学库 *SymPy* 来计算这些积分。我们将在第 5 章探讨 SymPy，但如果你等不及，可以直接跳到该章最后一个练习中的代码框。

最后，一种基于概率的、相当不同的数值积分方法是 *蒙特卡洛积分*，这将在 §7.10 中讨论。

#### 讨论

- **数值积分成功的关键。** 这里的主要收获是，没有神奇的 Python 函数能够精确处理每一个积分。成功的关键在于结合我们的数学理解（例如，引入合适的变换）来使用 Python。始终研究被积函数的行为，并尽可能避免黑箱方法（即你将所有事情都交给 Python 而不知道它做了什么）。数值积分是一门需要经验来掌握的艺术，所以要有耐心！

- **高斯积分与一个技巧。** 这里有一个巧妙的积分技巧来证明 $I_1 = \sqrt{\pi}/2$。令 $I = \int_{-\infty}^{\infty} e^{-x^2} \, \mathrm{d}x$。注意由对称性，$I = 2I_1$。由于我们也可以写成 $I = \int_{-\infty}^{\infty} e^{-y^2} \, \mathrm{d}y$，我们可以将 $I$ 的两个表达式相乘，并假设我们可以移动项，得到

$$I^2 = \int_{-\infty}^{\infty} e^{-x^2} \, \mathrm{d}x \int_{-\infty}^{\infty} e^{-y^2} \, \mathrm{d}y = \iint_{\mathbb{R}^2} e^{-(x^2+y^2)} \, \mathrm{d}x \, \mathrm{d}y.$$

这里我们需要一些多元微积分的知识。如果你不熟悉二重积分，可以在学习下一章后回来重新审视这一点。注意最终积分中的定义域是整个 $\mathbb{R}^2$。我们可以在极坐标 $(r, \theta)$ 下计算这个积分。我们有 $x^2 + y^2 = r^2$，面积元素 $\mathrm{d}x \, \mathrm{d}y = r \, \mathrm{d}r \, \mathrm{d}\theta$。因此，

$$I^2 = \int_{\theta=0}^{2\pi} \int_{r=0}^{\infty} r e^{-r^2} \, \mathrm{d}r \, \mathrm{d}\theta = \pi.$$

因此 $I = \sqrt{\pi}$ 且 $I_1 = \sqrt{\pi}/2$。
这种积分被称为 *高斯积分*，在大学数学中经常出现，尤其是在概率论和统计学中（你可能认出被积函数是正态分布）。但如果我们把积分限改为 $\int_a^b e^{-x^2} \, \mathrm{d}x$，其中 $a, b$ 是任意实数，那么答案就没有初等表达式。这就是为什么我们能够精确地进行这种数值积分如此重要。

- **正弦积分与另一个技巧。** 积分 $I_3$ 由于其收敛缓慢，我们在数值处理时发现很棘手，它实际上是以下称为 *正弦积分* 的函数的一个特殊值：

$$\mathrm{Si}(x) = \int_0^x \frac{\sin t}{t} \, \mathrm{d}t.$$

这个函数在物理和工程应用中经常出现。计算它的最快方法是使用以下 SciPy 命令：

```python
scipy.special.sici(x)[0]
```

注意 `sici(x)` 的第一个元素才是正弦积分。第二个元素是 *余弦积分*，这将在练习 **13** 中探讨。
一般来说，这个积分没有初等表达式，除了在 $x = 0$（显然 $\mathrm{Si}(0) = 0$）和 $x \to \infty$ 时，积分变为 $I_3 = \int_0^{\infty} \frac{\sin x}{x} \, \mathrm{d}x = \pi/2$，正如我们之前所见。在大学里，你将学习许多不同的方法来帮助你精确计算 $I_3$。一种技术是使用 *围道积分*（在一个称为 *复分析* 的主题中）。另一种技术是 *拉普拉斯变换*，这是一种具有广泛工程应用的数学工具。

即使没有这些高级技巧，也有一个聪明的技巧可以帮助我们计算积分。这同样依赖于一些多元微积分的基础知识。这个技巧基于以下简单的观察：

$$\int_0^\infty e^{-xy} \sin x \, dy = \frac{\sin x}{x},$$

（其中 $x$ 在积分中保持不变）。因此，我们可以将原始积分写为

$$I_3 = \int_0^\infty \left( \int_0^\infty e^{-xy} \sin x \, dx \right) dy,$$

其中我们假设积分顺序可以交换（这得益于分析学中的一个结果，称为 *富比尼定理*）。你很可能在分部积分练习中遇到过内层积分，使用了 *约化公式*（通过两次分部积分后原始积分出现）。你应该验证：

$$\int_0^\infty e^{-xy} \sin x \, dx = \frac{1}{1 + y^2}.$$

回到原始积分，我们得到：

$$I_3 = \int_0^\infty \frac{dy}{1 + y^2} = [\tan^{-1} y]_0^\infty = \frac{\pi}{2}.$$

### 2.9 傅里叶级数

> 设 $f : \mathbb{R} \to \mathbb{R}$ 是一个 $2\pi$-周期函数，定义为：

$$f(x) = \begin{cases} 1 & x \in [0, \pi) \\ 0 & x \in [\pi, 2\pi) \end{cases}$$

并在 $[0, 2\pi)$ 之外以相同方式延拓，使得 $y = f(x)$ 的图像看起来像一个 *方波*。
证明 $f$ 可以写成 $\sin nx$ 的级数形式：

$$f(x) = \frac{1}{2} + \frac{2}{\pi} \left( \sin x + \frac{1}{3} \sin 3x + \frac{1}{5} \sin 5x \dots \right).$$

绘制该级数的部分和。

*傅里叶级数* 的主题是大学数学的重要组成部分。我们在此简要总结一下。目标是将一个 $2\pi$-周期函数 $f$（定义在 $\mathbb{R}$ 上）写成不同频率和振幅的正弦和余弦之和。换句话说，我们希望将 $f(x)$ 表示为

$$f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty} (a_n \cos nx + b_n \sin nx), \tag{2.18}$$

（常数项 $a_0$ 传统上单独写出，以使 $a_n$ 和 $b_n$ 的公式更容易记忆）。法国数学家 *约瑟夫·傅里叶* (1768–1830) 提出了这样的级数来研究热传导问题，并证明了级数的系数由下式给出：

$$a_n = \frac{1}{\pi} \int_{-\pi}^{\pi} f(x) \cos nx \, \mathrm{d}x, \quad b_n = \frac{1}{\pi} \int_{-\pi}^{\pi} f(x) \sin nx \, \mathrm{d}x. \tag{2.19}$$

我们可以将方程 2.18 视为将函数分解为不同的分辨率。大的 $n$ 是高频正弦波，因此它们捕捉 $f$ 在精细细节上的小尺度波动。类似地，小的 $n$ 正弦波将捕捉 $f$ 的低频、粗略的行为。

事实上，这种组合可以推广到连续的频率 $n$ 范围，在这种情况下，分解被称为 *傅里叶变换*。傅里叶级数和傅里叶变换构成了一个称为 *傅里叶分析* 的主题，它是信号和图像处理、地球科学、经济学等许多领域不可或缺的工具。有关傅里叶分析的一些优秀书籍，请参见 [65, 94, 190]。

回到方波函数。执行方程 2.19 中的积分，我们得到：

$$a_0 = 1, \quad a_n = 0,$$
$$b_n = \frac{1}{n\pi} [1 - (-1)^n] = \begin{cases} \frac{2}{n\pi} & \text{当 } n \text{ 为奇数} \\ 0 & \text{当 } n \text{ 为偶数} \end{cases}$$

$$f(x) = \frac{1}{2} + \frac{2}{\pi} \sum_{n \text{ odd} \ge 1}^{\infty} \frac{\sin nx}{n}.$$
(2.20)

下面的代码生成一个带有滑块的交互式图表，该滑块可以改变截断傅里叶级数（$n = 0, 1, 2, \dots n_{\max}$）中的项数。图 2.11 展示了不同 $n_{\max}$ 值下的一些快照。
从图 2.11 中可以观察到一些有趣的现象。

-   我们使用的项越多，结果就越接近方波。然而，即使有无穷多项，该级数也永远不会与方波完全相同。例如，在方波函数的不连续点处，傅里叶级数等于 $\frac{1}{2}$（只需在 (2.20) 中令 $x = k\pi$），但方波从不取这个值。这意味着等式 2.20 中的等号需要谨慎看待。有些人用 $\sim$ 代替 $=$ 来强调这种差异。
-   在每个不连续点附近，似乎会出现超过 1 的过冲（以及低于 0 的欠冲）。尝试放大一个过冲区域并读取最大值（选择一个较大的 $n_{\max}$ 值）。你会发现傅里叶级数超过方波的幅度略低于 9%。低于 0 的欠冲幅度也相同。

#### 讨论

-   **跳跃不连续点。** 确实可以证明，如果函数 $f$ 在 $x = a$ 处存在跳跃不连续点，那么它的傅里叶级数收敛于左右极限的平均值，*即*
$$\frac{1}{2} \left( \lim_{x \to a^-} f(x) + \lim_{x \to a^+} f(x) \right).$$
(2.21)
-   **吉布斯现象。** 当使用截断的傅里叶级数来近似一个不连续函数时，总是会出现过冲（和欠冲）。对于较大的 $n_{\max}$，过冲会更接近不连续点，但不会消失。事实上，可以证明过冲幅度约为跳跃幅度的 9%。更精确地说，过冲的分数部分可以表示为
$$\frac{1}{\pi} \int_0^\pi \frac{\sin x}{x} \, dx - \frac{1}{2} \approx 0.0894898722 \text{ (10 位小数)}$$
(2.22)
注意正弦积分的出现！
傅里叶级数在不连续点附近的过冲和欠冲被称为*吉布斯现象*，以美国数学家*乔赛亚·吉布斯*（1839–1903）的名字命名，他对过冲幅度进行了仔细分析。然而，最早发现这一现象的是英国数学家*亨利·威尔布拉汉姆*（1825–1883）。
-   **帕塞瓦尔定理与 $\zeta(2)$。** 函数 $f$ 与其傅里叶系数 $a_n$ 和 $b_n$（不含正弦和余弦）之间存在一个优雅的关系。
*帕塞瓦尔定理*，以法国数学家*马克-安托万·帕塞瓦尔*（1755–1836）的名字命名，指出

# 傅里叶级数

![](img/3b19ef036102b26c72fe818c2c2f6c91_97_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_97_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_97_2.png)

图 2.11：方波函数（红色所示）的傅里叶级数 (2.20) 的部分和（细蓝线），其中 $n_{\text{max}} = 5, 35$ 和 $95$。

$$\frac{1}{2\pi} \int_{-\pi}^{\pi} |f(x)|^2 \, \mathrm{d}x = \left(\frac{a_0}{2}\right)^2 + \frac{1}{2} \sum_{1}^{\infty} a_n^2 + \frac{1}{2} \sum_{1}^{\infty} b_n^2. \tag{2.23}$$

下面简要解释一下为什么这个等式成立。左边是 $|f(x)|^2$ 在一个周期上的平均值。右边的各项是傅里叶展开式平方后各项的平均值。我们剩下的是 $(a_0/2)^2$、$(a_n \cos nx)^2$ 和 $(b_n \sin nx)^2$ 的平均值（交叉项的平均值为零）。

将帕塞瓦尔恒等式应用于方波函数，等式 2.23 变为：

$$\frac{1}{2} = \frac{1}{4} + \frac{2}{\pi^2} \left(1 + \frac{1}{3^2} + \frac{1}{5^2} + \dots \right).$$

表达这个有趣结果的另一种方式是：

$$\sum_{k=1}^{\infty} \frac{1}{(2k-1)^2} = \frac{\pi^2}{8}. \tag{2.24}$$

我们以 $\zeta(2) = \sum_{n=1}^{\infty} \frac{1}{n^2}$ 的计算来结束本章，该计算由等式 2.24 得出。令 $S = \zeta(2)$。观察：

$$\begin{aligned} S &= \sum_{n=1}^{\infty} \frac{1}{n^2} \\ &= \sum_{\text{n odd}} \frac{1}{n^2} + \sum_{\text{n even}} \frac{1}{n^2} \\ &= \sum_{k=1}^{\infty} \frac{1}{(2k-1)^2} + \sum_{k=1}^{\infty} \frac{1}{(2k)^2} \\ &= \frac{\pi^2}{8} + \frac{S}{4} \\ \implies S &= \frac{4}{3} \cdot \frac{\pi^2}{8} = \frac{\pi^2}{6}. \end{aligned}$$

这个美妙的结果$^3$也验证了我们在 §1.4 中对 $\zeta(2)$ 的数值计算。

$^3$ 一个微妙之处：在上述推导的第二行中，我们假设了级数项的重排不会改变和 $S$。虽然在这里这样做是安全的，但对于像交错调和级数这样的级数，重排可能会改变其和。请查阅*黎曼重排定理*。

# fourier.ipynb（用于生成图 3.1）

创建一个交互式 GUI

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

$n_{\text{max}}$ 的初始值（一个奇数）
调用 $\pi$ 的更简短方式
高分辨率的定义域 $[-2\pi, 2\pi]$

```
nmax = 5
pi = np.pi
x = np.linspace(-2*pi, 2*pi, 1001)
```

方波函数
用 0 预填充输出

```
def f(xarray):
    y = np.zeros_like(xarray)
    for ind, x in enumerate(xarray):
        xmod = x%(2*pi)
        if xmod<pi:
            y[ind] = 1
        if x%pi==0:
            y[ind]= np.nan
    return y
```

如果 $x$ 对 $2\pi$ 取模是...
在正确的定义域内...
将输出从 0 改为 1
在 $\pi$ 的倍数处插入不连续点

傅里叶级数
$\sum_1^{n_{\text{max}}} \frac{\sin n x}{n}$，其中 $n$ 为奇数

```
def Fourier(x, nmax):
    S = np.zeros_like(x)
    for n in np.arange(1,nmax+1,2):
        S += np.sin(n*x)/n
    return 0.5+ 2*S/pi
```

在底部留出空间放置滑块

```
fig,ax = plt.subplots()
plt.subplots_adjust(bottom=0.15)
```

用红色绘制方波
用细蓝线绘制傅里叶级数

```
plt.plot(x, f(x),'r',lw=1.5)
Ffunc,= plt.plot(x, Fourier(x,nmax),'b',
                  lw=0.5)
plt.xlim([-2*pi, 2*pi])
plt.ylim([-0.2, 1.2])
plt.grid('on')
plt.title(r'Fourier series')
```

创建一个 $n_{\text{max}}$ 从 1 到 101 的滑块
通过将步长设置为 2 来保持 $n_{\text{max}}$ 为奇数

```
axn = plt.axes([0.15, 0.05, 0.7, 0.03])
n_slide = Slider(axn, 'n', 1, 101,
                valstep = 2, valinit = nmax)
```

从滑块获取 $n_{\text{max}}$
重新计算傅里叶级数

```
def update(val):
    nmax = n_slide.val
    Ffunc.set_ydata(Fourier(x,nmax))
    fig.canvas.draw_idle()
```

如果滑块改变则更新图表

```
n_slide.on_changed(update)

plt.show()
```

### 2.10 练习

1   对我们用于计算 $f(x) = x^3$ 在 $x = 1$ 处导数的代码 Eh.ipynb（§2.2）进行以下修改。

-   改变计算导数的点 $x$。
-   将函数 $f(x)$ 改为任意可微函数。
-   将近似改为向后差分近似。

验证这些修改不会改变 $E(h)$ 的定性行为。

2   （五点模板）使用 Eh.ipynb 来帮助你解决这个问题。
除了 §2.2 中讨论的向前、向后和对称差分导数公式外，还有无限多种其他类似的微分公式。那些涉及更多点的公式通常（在相同步长 $h$ 下）能产生更精确的答案，但代价是计算时间增加。
这里有一个奇特的公式，称为五点模板公式：

$$f'(x) \approx \frac{1}{12h}(-f(x+2h) + 8f(x+h) - 8f(x-h) + f(x-2h)).$$

a. 绘制 $f(x) = \cos x$ 在 $x = 1$ 处导数的绝对误差 $E(h)$ 的图像。你应该会看到一个类似于图 2.2 的 V 形。
b. 在同一坐标轴上，绘制对称差分公式的图像。这两个图像如何比较？
c. 如果五点模板公式是一个 $O(h^k)$ 近似，使用你的图像来证明 $k = 4$。

> 注意：此类公式在称为有限差分方法的主题中研究，我们将在 §4.9 中探讨。

3   （泰勒级数与收敛性）考虑以下泰勒级数。

$$\sinh x = \sum_{n=0}^{\infty} \frac{x^{2n+1}}{(2n+1)!},$$
$$\tan^{-1} x = \sum_{n=0}^{\infty} (-1)^n \frac{x^{2n+1}}{(2n+1)},$$
$$\sqrt{1+x} = \sum_{n=0}^{\infty} \frac{(-1)^{n+1}(2n)!}{4^n(n!)^2(2n-1)} x^n.$$

a. 修改代码 taylor.ipynb（§2.3）以生成上述每个函数及其泰勒级数的图像，类似于图 2.3。
尝试不同的绘图定义域，并推测每个泰勒级数的收敛半径。
（例如，你应该会发现对于 $\sqrt{1+x}$，收敛半径是 1。）
b. 选择一个 $x$ 值，使得所有三个泰勒级数都收敛到各自的函数（例如，$x = 0.3$）。
绘制绝对误差

$$|R_N| = |f(x) - \text{Taylor series of order } N|$$

## 4 泰勒定理
考虑函数 $f(x) = \ln(1+x)$。我们利用泰勒定理（定理 2.3）证明了余项 $R_N$ 由公式 2.9 给出。

- a. 固定 $x = 0.4$。使用一阶泰勒多项式，证明常数 $\xi$ 约等于 0.1222（保留四位小数）。
- b. 绘制 $\xi$ 关于 $N$ 的函数图像。你应该得到一个递减函数。验证 $\xi$ 始终位于区间 $(0, 0.4)$ 内，这与泰勒定理一致。

## 5 布朗凯函数
对于 $m = 0, 1, 2 \dots$，定义函数 $f_m : \mathbb{R} \to \mathbb{R}$ 如下：

$$f_0(x) = \min\{|x-k|, k \in \mathbb{Z}\}, \quad f_m(x) = \frac{1}{2^m} f_0(2^m x).$$

- a. 对几个不同的 $m$ 值，绘制函数 $f_m(x)$ 的图像。证明这些图像由直线段组成，并具有类似 $y = -|x|$ 的尖锐（不可微）点。
- b. 绘制由下式定义的*布朗凯函数*：

$$g(x) = \sum_{m=0}^{\infty} f_m(x).$$

在定义域 $[0, 1]$ 上，你应该得到图 2.12 所示的图像（它看起来像同名的甜点）。显然，你需要设定某个截断值来近似这个无穷级数。

- c. 通过重新定义 $f_m(x)$ 来推广布朗凯函数：

$$f_{m,K}(x) = \frac{1}{K^m} f_0(K^m x).$$

在同一坐标系中，绘制 $K = 2, 3, 4 \dots 20$ 时的广义布朗凯函数 $g_K(x) = \sum_{m=0}^{\infty} f_{m,K}(x)$。
（更好的做法是，使用滑块改变 $K$ 值来动态绘图。可以参考 `weierstrass.ipynb` 作为模板）。
推测当 $K \to \infty$ 时函数的形状。你能证明吗？

- d. 对于 $K = 2$，创建一个图形来展示图像的自相似结构（参照图 1.15 的风格）。同时注意该图像在 $\mathbb{R}$ 上是周期性的。
推测哪些 $K \in \mathbb{R}$ 值会使图像表现出 i) 周期性，或 ii) 自相似性。

关于布朗凯函数及其性质的通俗介绍，请参阅 [200]。

![布朗凯函数（$K = 2$）。它在 $\mathbb{R}$ 上连续，但处处不可微。](img/3b19ef036102b26c72fe818c2c2f6c91_102_0.png)

图 2.12：布朗凯函数（$K = 2$）。它在 $\mathbb{R}$ 上连续，但处处不可微。

## 6 黎曼函数
考虑黎曼的不可微函数 $R(x)$，定义为

$$R(x) = \sum_{k=1}^{\infty} \frac{\sin(k^2 x)}{k^2}.$$

- a. 绘制图像 $y = R(x)$。这个函数的周期是多少？（请证明。）
- b. 函数 $R$ 在 $\mathbb{R}$ 上连续，但仅在某些点可微，包括形如 $x = a\pi/b$ 的点，其中 $a$ 和 $b$ 是互质的奇数。已知在这些点上的导数值相同。让我们用 Python 来探究这个值是多少。
    - i. 使用对称差分公式（见 §2.2），取 $h = 10^{-6}$，计算 $R$ 在 $x_0 = 3\pi/5$ 处的数值导数。为此，你需要用 $N_{\max}$ 项的部分和来近似无穷级数：
    $$R(x_0) \approx \sum_{k=1}^{N_{\max}} \frac{\sin(k^2 x_0)}{k^2}. \quad (*)$$
    - ii. 绘制导数近似值 $(*)$ 关于截断值 $N_{\max}$ 的图像。你应该选择 $N_{\max}$ 的值，使得收敛行为显现出来。由此推测 $x_0 = 3\pi/5$ 处的导数值。
    - iii. 改变 $x_0$ 的值，看看你的推测是否仍然成立。
    （答案：参见 [73]。）

## 7 误差函数
*误差函数* $\text{erf}: \mathbb{R} \to \mathbb{R}$ 由以下积分定义：

$$\text{erf}\, x = \frac{2}{\sqrt{\pi}} \int_0^x e^{-t^2} \, \text{d}t.$$

我们经常在概率、统计以及简单的扩散模型中遇到这个函数。

- a. 绘制误差函数的图像。建议：使用 `scipy.special.erf`。
- b. 误差函数可以表示为幂级数

$$\mathrm{erf}\,x = \frac{2}{\sqrt{\pi}} \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n+1}}{(2n+1)n!}.$$

假设我们想用 $x$ 的幂级数来近似 $\mathrm{erf}(x)$，其中 $|x| < 2$，要求精确到小数点后 4 位。
证明我们需要部分和中的 15 项。
建议：绘制 $x \in [0, 2]$ 上的绝对误差（半对数坐标）。增加部分和中的项数，直到误差低于 $0.5 \times 10^{-4}$。

## 8 梯形法则
以 `trapezium.ipynb` 作为本题的起点。
考虑计算积分 $\int_1^2 \ln x \, \mathrm{d}x$。

- a. 使用梯形法则计算该积分，将 $E(h)$ 的图像（图 2.6）扩展到更小的 $h$ 值。注意，当 $h$ 变得足够小时，$E(h)$ 的图像中开始出现快速波动。这是舍入误差开始占主导地位的地方。
记下波动发生时 $h$ 的大致值。（我们可以将这个 $h$ 值视为数值积分的最优条带宽度。）
你的图像与图 2.7（右图）相比如何？

- b. 使用公式 2.14 中的误差项表达式，通过手工计算，将误差项设为 $\varepsilon_{\mathrm{mach}}$，来估计舍入误差开始占主导地位的 $h$ 值。你应该发现这个值与 (a) 部分的图像大致吻合。

## 9 辛普森法则
以 `simpson.ipynb` 作为本题的起点。
回顾辛普森法则使用抛物线来近似图像下的面积。在本题中，我们将展示一个（有些令人惊讶的）观察结果：当对*三次*多项式进行积分时，辛普森法则给出精确答案。（其原因在 §2.7 末尾讨论过。）
考虑由 $f(x) = (2x - 1)^3$ 定义的三次多项式。

- a. 验证 $\int_0^4 f(x) \, \mathrm{d}x = 300$。
- b. 使用辛普森法则（1 个条带，即 2 个子条带）计算积分 $\int_0^4 f(x) \, \mathrm{d}x$。
你也应该得到 300。
- c. 考虑抛物线 $P(x) = 36x^2 - 58x - 1$。验证该抛物线在 $x = 0, 2$ 和 $4$ 处与三次多项式一致。
- d. 验证 $\int_0^4 P(x) \, \mathrm{d}x = 300$。
- e. 在定义域 $[0, 4]$ 上，将三次多项式和抛物线绘制在同一坐标系中。该图展示了应用辛普森法则时所绘制的抛物线。
（显然，三次多项式和抛物线图像下的有符号面积应该看起来相同。）

## 10 中点法则
使用 `trapezium.ipynb` 来帮助你解答本题。
*中点法则是*除梯形法则和辛普森法则之外的另一种有用的积分方案。
我们像之前一样，首先将积分区间划分为 $n$ 个相等的子区间 $[x_0, x_1], [x_1, x_2] \dots [x_{n-1}, x_n]$。令 $h = (b - a)/n$。中点法则指出，积分 $\int_a^b f(x) \, \mathrm{d}x$ 可以近似为：

$$\int_a^b f(x) \, \mathrm{d}x \approx h \sum_{i=0}^{n-1} f(m_i), \quad \text{其中 } m_i = \frac{x_i + x_{i+1}}{2} \qquad (2.25)$$

换句话说，在每个条带的中点 $m_i$ 处，我们绘制一个高度为 $f(m_i)$ 的矩形，并将这些矩形的面积相加来近似积分。下图展示了 $n = 5$ 时的中点法则。

![中点法则，$n = 5$。](img/3b19ef036102b26c72fe818c2c2f6c91_104_0.png)

- a. 编写代码，使用中点法则（取 $h = 10^{-5}$）计算积分 $\int_1^2 \ln x \, \mathrm{d}x$。
- b. 在对数坐标下绘制绝对误差 $E(h)$ 的图像。在同一坐标系中，绘制梯形法则的 $E(h)$。你应该看到两条平行线。验证中点法则是 $O(h^2)$ 近似。
- c. 绘制误差比值的图像：
$$\frac{E_{\text{Midpoint}}(h)}{E_{\text{Trapezium}}(h)}.$$
你应该发现这个比值在很大的 $h$ 范围内近似为常数。由此，对中点法则误差项的精确形式做出推测。
- d. 使用中点法则验证结果
$$\int_0^1 \frac{\ln x}{x - 1} = \frac{\pi^2}{6}.$$
*注意：* 中点法则使我们能够避免端点处的奇点。这使得它成为计算被积函数在其中一个或两个端点处定义不良的积分的有用方法。巧妙的变量替换与中点法则的结合是处理广义积分的强大工具（相关技术细节请参阅 [170]）。

## 11 (布尔法则) 使用 simpson.ipynb 来帮助你解答此题。

另一种有趣的高阶积分方案称为布尔法则。将积分区间划分为 $4n$ 个相等的子区间 $[x_0, x_1], [x_1, x_2] \dots [x_{4n-1}, x_{4n}]$。令 $h = (b-a)/4n$（即每个条带再细分为4个子条带）。布尔法则指出，积分 $\int_a^b f(x) \, dx$ 可以近似为：

$$\int_a^b f(x) \, dx \approx \frac{2h}{45} \left[ 7(y_0 + y_{4n}) + 32 \sum_{i=1,3,5\dots}^{4n-1} y_i + 12 \sum_{i=2,6,10\dots}^{4n-2} y_i + 14 \sum_{i=4,8,12\dots}^{4n-4} y_i \right].$$

a. 编写代码，使用布尔法则在 $h = 10^{-2}$ 时计算积分 $\int_1^2 \ln x \, dx$。
b. 在对数坐标系上绘制绝对误差 $E(h)$ 的图像。由此验证布尔法则是一种 $O(h^6)$ 近似。

## 12 (数值积分挑战) 使用本章学习的数值积分技术来验证以下结果。记住，始终先绘制被积函数图像，并规划如何处理任何奇点。

a) $\int_0^1 \frac{1}{\sqrt{-\ln x}} \, dx = \sqrt{\pi}$
b) $\int_0^\infty \left( \frac{\sin x}{x} \right)^2 \, dx = \frac{\pi}{2}$
c) $\int_0^\infty \frac{dx}{(1+x^\phi)^\phi} = 1$（其中 $\phi$ 是黄金比例）。

更多可用于测试你数值积分技巧的有趣积分，请参阅经典的百科全书式参考文献 [78]，以及 [153, 208]，它们对许多迷人（且令人惊叹）的积分提供了深刻的数学见解。

## 13 (正弦与余弦积分) 正弦积分和余弦积分定义为

$$\text{Si}(x) = \int_0^x \frac{\sin t}{t} \, dt, \quad \text{Ci}(x) = \gamma + \ln x + \int_0^x \frac{\cos t - 1}{t} \, dt,$$

其中 $\gamma$ 是欧拉-马斯刻若尼常数（见 §1.5）。在区间 $[0, 4\pi]$ 上绘制 Si(x) 和 Ci(x) 的图像，进行数值积分。（建议：使用 quad。）使用 scipy.special.sici 检查你的结果。推测当 $x \to \infty$ 时 Si(x) 和 Ci(x) 的渐近值。

## 14 (傅里叶级数回顾) 使用 fourier.ipynb 来帮助你解答此题。考虑 $2\pi$-周期函数 $f : \mathbb{R} \to \mathbb{R}$，定义为

$$f(x) = (x + \pi)^2, \quad x \in [-\pi, \pi).$$

其傅里叶级数（你可能想手动验证）为

$$f(x) = \frac{4\pi^2}{3} + \sum_{n=1}^\infty 4(-1)^n \left( \frac{1}{n^2} \cos nx - \frac{\pi}{n} \sin nx \right).$$

a. 代入 $x = 0$ 并证明 $\zeta(2) = \pi^2/6$。
b. 代入 $x = \pi$ 并验证在跳跃间断点处的收敛性质（公式 2.21）。
c. 应用帕塞瓦尔定理（公式 2.23）证明 $\zeta(4) = \pi^4/90$。
d. 修改 fourier.ipynb 以绘制该函数及其傅里叶级数的部分和。你的输出应类似于下面所示的图 2.14。
e. 数值验证吉布斯现象的幅度（公式 2.22）。建议：你需要在部分和中使用大量的项。

![](img/3b19ef036102b26c72fe818c2c2f6c91_106_0.png)

图 2.14：定义在 $[-\pi, \pi]$ 上的函数 $y = (x + \pi)^2$ 的傅里叶级数（细蓝线）（在区间外周期性延拓）。

## 15 (*周期为 L 的傅里叶级数*) 傅里叶级数可用于近似具有任意周期 $L > 0$（不一定是 $2\pi$）的函数 $f : \mathbb{R} \to \mathbb{R}$。在这种情况下，我们有傅里叶级数：

$$f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left( a_n \cos \left( \frac{2n\pi x}{L} \right) + b_n \sin \left( \frac{2n\pi x}{L} \right) \right), \quad \text{其中}$$
$$a_n = \frac{2}{L} \int_{-L}^{L} f(x) \cos \left( \frac{2n\pi x}{L} \right) \, \mathrm{d}x, \qquad b_n = \frac{2}{L} \int_{-L}^{L} f(x) \sin \left( \frac{2n\pi x}{L} \right) \, \mathrm{d}x.$$

考虑函数 $f : \mathbb{R} \to \mathbb{R}$，周期 $L = 2$，定义为
$$f(x) = \cosh x, \qquad x \in [-1, 1).$$

你可能想验证其傅里叶系数为：
$$a_n = \frac{2(-1)^n \sinh 1}{n^2\pi^2 + 1}, \qquad b_n = 0.$$

a. 修改代码 `fourier.ipynb` 以绘制该函数及其傅里叶级数的部分和。
b. 通过在傅里叶级数中代入合适的 $x$ 值，求出以下级数的闭式表达式
$$\sum_{n=0}^{\infty} \frac{1}{n^2\pi^2 + 1}.$$
数值验证你的答案。

# 第三章

# 向量微积分与几何

向量微积分是将微积分概念（*即* 微分和积分）从 $\mathbb{R}$ 推广到 $\mathbb{R}^n$。有时称为 *多元微积分* 或 *微分几何*，这是任何数学课程的核心主题之一。

![](img/3b19ef036102b26c72fe818c2c2f6c91_108_0.png)

图 3.1：*卡尔·弗里德里希·高斯*（1777–1855）在数学和物理学的众多领域发现了深刻的结果。他的遗产是一位知识巨人的遗产，他的工作极大地革新了数学。本章的许多结果都归功于他。（图片来源：[137]。）

向量微积分最有用的应用之一是研究 $\mathbb{R}^3$ 中的曲线和曲面。Python 的 *Matplotlib* 在帮助我们可视化三维曲线和曲面方面特别有用。二重积分和三重积分（对于表现良好的函数）也可以快速完成，我们将在下面演示。我们将使用这些可视化工具创建交互式图形，以帮助我们理解 $\mathbb{R}^3$ 中曲线的长度、曲率和挠率，以及曲面所围成的表面积和体积。本章以向量微积分中的两个重要结果结束：散度定理和斯托克斯定理。

关于向量微积分的优秀综述可以在 [28, 93, 174, 189, 192] 中找到。关于曲线和曲面微分几何的良好参考文献，请参阅 [37, 171, 201]。我们将在过程中介绍更多参考文献。

我们现在对向量微积分中的一些基本概念进行快速回顾，并在适当的地方附上代码片段。完整的数学解释和更多示例，请参阅上面推荐的向量微积分教科书。

### 3.1 向量微积分的基本概念

§3.1 中的所有代码片段都需要以下头部。

```
import numpy as np
import matplotlib.pyplot as plt
[code snippet]
```

#### 参数曲线

参数曲线 $\mathbf{r} : (a, b) \to \mathbb{R}^n$ 定义为

$$\mathbf{r}(t) = (f_1(t), f_2(t), \dots f_n(t)),$$

其中我们假设每个分量 $f_i$ 是 $t$ 的光滑函数（即在 $(a, b) \subseteq \mathbb{R}$ 上无限次可微）。在本章中，我们只会遇到 $\mathbb{R}^2$ 或 $\mathbb{R}^3$ 中的曲线。

以下是用于绘制 $\mathbb{R}^2$ 和 $\mathbb{R}^3$ 中曲线的 Python 命令。我们给出了几种可用于绘制 $\mathbb{R}^3$ 中参数曲线的命令变体中的两种。它们需要关键字参数 `projection='3d'`。

| 在 $\mathbb{R}^2$ 和 $\mathbb{R}^3$ 中绘制参数曲线 | |
| :--- | :--- |
| $t \in [0, 2\pi]$ | `t = np.linspace(0, 2*np.pi)` |
| 绘制 $\mathbf{r}(t) = (\cos t, \sin t)$（一个圆）<br>这可以防止圆看起来被拉伸 | `plt.plot(np.cos(t), np.sin(t))`<br>`plt.axis('equal')`<br>`plt.show()` |
| 绘制 $\mathbf{r}(t) = (\cos t, \sin t, t)$<br>（一个螺旋线） | `ax = plt.axes(projection='3d')`<br>`ax.plot(np.cos(t), np.sin(t), t)`<br>`plt.show()` |
| | `# 或者`<br>`fig = plt.figure()`<br>`ax = fig.add_subplot(projection='3d')`<br>`ax.plot(np.cos(t), np.sin(t), t)`<br>`plt.show()` |

#### 极坐标

极坐标 $(r, \theta)$ 与笛卡尔坐标 $(x, y)$ 的关系为

$$x = r \cos \theta, \qquad y = r \sin \theta.$$

要绘制形如 $r = f(\theta)$ 的极坐标曲线，请使用以下任一方法。

| 在极坐标中绘制曲线 | |
| :--- | :--- |
| $\theta \in [0, 2\pi]$<br>示例：绘制 $r = 2\cos 3\theta$<br><br>方法 I：转换为笛卡尔坐标<br>并使用 $\theta$ 作为参数<br>防止形状失真<br><br>方法 II：在极坐标轴上绘制 | t = np.linspace(0, 2*np.pi, 100)<br>r = 2*np.cos(3*t)<br><br># 方法 I<br>plt.plot(r*np.cos(t), r*np.sin(t))<br>plt.axis('equal')<br>plt.show()<br><br># 方法 II<br>ax = plt.axes(projection='polar')<br>ax.plot(t, r)<br>plt.show() |

两种方法都允许 $r < 0$ 的可能性，但是当 $r < 0$ 时，方法 II 以非常规方式显示曲线。尝试一下，并注意绘图的中心如何不对应于 $r = 0$。

如果你想在使用方法 I 时排除 $r < 0$ 的部分，请在绘图前插入以下命令。

```
r = r.clip(min=0)
```

#### 参数曲面

参数曲面 $\mathbf{S} : A \to \mathbb{R}^3$ 定义为

$$\mathbf{S}(u, v) = (f_1(u, v), f_2(u, v), f_3(u, v)),$$

其中 $(u, v) \in A \subseteq \mathbb{R}^2$。我们假设每个分量 $f_i$ 在 $u$ 和 $v$ 上无限次可微。

参数曲线有一个参数 $t$，而参数曲面有两个（$u$ 和 $v$）。在下面的代码中，我们使用 `meshgrid` 命令创建所有可能的 $u$ 和 $v$ 的有序对。曲面使用 `plot_surface` 命令创建。

| 绘制参数曲面 | |
| :--- | :--- |
| $u \in [-1, 1]$<br>$v \in [0, 2]$<br>创建 $50 \times 50$ 坐标网格<br><br>绘制 $\mathbf{S}(u, v) = (u, 2v, 1 - u - v)$<br>（一个平面） | u = np.linspace(-1,1)<br>v = np.linspace(0,2)<br>U, V = np.meshgrid(u,v)<br><br>ax = plt.axes(projection='3d')<br>ax.plot_surface(U, 2*V, 1-U-V)<br>plt.show() |

或者，前三行可以等效地使用 `mgrid` 命令编写如下。

```
U, V = np.mgrid[-1:1:50j, 0:2:50j]
```

其中 `50j` 指定我们想要 50 个等间距的值。

#### 柱坐标与球坐标

一个曲面可以用多种坐标系来表示，但选择一种能利用曲面对称性的坐标系可以大大简化计算。

柱坐标适用于描述关于z轴具有旋转对称性的曲面。本质上，柱坐标就是极坐标加上z坐标作为第三维度。柱坐标 $(r, \theta, z)$ 与笛卡尔坐标 $(x, y, z)$ 之间的关系是：

$$x = r \cos \theta, \quad y = r \sin \theta, \quad z = z,$$

其中 $r \ge 0$, $\theta \in [0, 2\pi]$ 且 $z \in \mathbb{R}$。

球坐标适用于描述关于原点具有旋转对称性的曲面。球坐标 $(r, \theta, \phi)$ 与笛卡尔坐标 $(x, y, z)$ 之间的关系是：

$$x = r \cos \theta \sin \phi, \quad y = r \sin \theta \sin \phi, \quad z = r \cos \phi,$$

其中 $r \ge 0$, $\theta \in [0, 2\pi]$ 且 $\phi \in [0, \pi]$。

就 *Matplotlib* 而言，没有特殊的命令可以直接在这些坐标系中绘制曲面（不像极坐标那样）。只需使用笛卡尔坐标，并将它们视为上述的参数化曲面。下面是一个绘制单位球体的示例。

| 绘制球体 | |
| :--- | :--- |
| $u \in [0, 2\pi]$ (即 $\theta$)<br>$v \in [0, \pi]$ (即 $\phi$)<br>创建 $50 \times 50$ 网格 | `u = np.linspace(0, 2*np.pi)`<br>`v = np.linspace(0, np.pi)`<br>`U, V = np.meshgrid(u, v)` |
| 绘制单位球体<br>(将球坐标转换为笛卡尔坐标) | `x = np.cos(U)*np.sin(V)`<br>`y = np.sin(U)*np.sin(V)`<br>`z = np.cos(V)` |
| 防止形状失真 | `ax = plt.axes(projection='3d')`<br>`ax.plot_surface(x, y, z)`<br>`ax.set_box_aspect((1, 1, 1))`<br>`plt.show()` |

#### 偏导数

假设我们对多元函数 $f(x, y, z)$ 关于其中一个变量（例如 $x$）求导，同时将 $y$ 和 $z$ 视为常数。结果称为 $f$ 关于 $x$ 的 *偏导数*，记作

$$\frac{\partial f}{\partial x} \quad \text{或} \quad f_x$$

这与通常的（全）导数 $\frac{df}{dx}$ 不同，后者在此情况下没有意义。

对于大多数向量微积分应用，函数 $f(x, y, z)$ 在 $\mathbb{R}^3$ 的给定定义域内对所有3个变量都是无限可微的。存在3个可能的一阶偏导数：$\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}, \frac{\partial f}{\partial z}$。存在6个可能的二阶偏导数：

$$\frac{\partial^2 f}{\partial x^2}, \frac{\partial^2 f}{\partial y^2}, \frac{\partial^2 f}{\partial z^2}, \frac{\partial^2 f}{\partial x \partial y}, \frac{\partial^2 f}{\partial y \partial z}, \frac{\partial^2 f}{\partial x \partial z}.$$

最后三个是混合阶偏导数，可以按任意顺序进行（例如 $\frac{\partial^2 f}{\partial x \partial y} = \frac{\partial^2 f}{\partial y \partial x}$）。但请注意，存在不满足此规则的病态反例（参见 [72]）。

在本章中，我们将不进行数值偏导数计算。应尽可能尝试手动求导，以避免第2.2节中讨论的截断和舍入误差。然而，如果需要数值微分，其过程与第2.2节描述的完全相同。例如，使用前向差分公式，我们有

$$\frac{\partial f}{\partial x} \approx \frac{f(x+h, y, z) - f(x, y, z)}{h}.$$

#### 重积分

一个多元函数可以对多个变量进行积分。例如，我们可以对二元函数 $f(x, y)$ 在矩形 $R = [0, 1] \times [0, 2]$ 上积分。这可以表示为以下任意一个二重积分。

$$\iint_R f(x, y) \, dx \, dy = \int_0^1 \int_0^2 f(x, y) \, dy \, dx = \int_0^2 \int_0^1 f(x, y) \, dx \, dy.$$

注意，我们先计算最内层的积分，然后向外进行。这意味着

$$\int_0^2 \int_0^1 f(x, y) \, dx \, dy = \int_0^2 \left( \int_0^1 f(x, y) \, dx \right) \, dy$$

尽管通常省略括号。

类似地，我们可以对三元函数 $f(x, y, z)$ 在长方体 $C = [0, 1] \times [0, 2] \times [-1, 1]$ 上积分。这可以表示为以下任意一个三重积分。

$$\iiint_C f(x, y, z) \, dx \, dy \, dz = \int_0^1 \int_0^2 \int_{-1}^1 f(x, y, z) \, dz \, dy \, dx$$
$$= \int_{-1}^1 \int_0^2 \int_0^1 f(x, y, z) \, dx \, dy \, dz$$
$$= \int_{-1}^1 \int_0^1 \int_0^2 f(x, y, z) \, dy \, dx \, dz.$$

还有3种其他可能的积分顺序。尝试将它们写出来。

要在Python中进行二重和三重积分，可以一次对一个变量进行积分，例如使用第2.6-2.7节描述的梯形法则或辛普森法则。或者，对于“表现良好”的函数（如果函数表现不佳，Python很可能会警告你），你可以使用SciPy的 `dblquad` 和 `tplquad`，它们是第2.1节描述的 `quad` 函数的多元推广。下面给出两个例子。

#### 二重和三重积分

$$I = \int_{0}^{2} \int_{x^2}^{2x} dy\,dx$$
输出：I[0] = 1.3333333333333333
（精确答案：$I = 4/3$。）

```
from scipy.integrate import dblquad, tplquad

I = dblquad(lambda y, x: 1,
            0, 2,
            lambda x: x**2, lambda x: 2*x)
print("I = ", I[0])
```

$$J = \int_{0}^{1} \int_{0}^{\sqrt{x}} \int_{0}^{1+x+y} xy\,dz\,dy\,dx$$
输出：J[0] = 0.38690476190095546
（精确答案：$J = 65/168$。）

```
J = tplquad(lambda z,y,x: x*y,
            0, 1,
            0, lambda x: x**(1/2),
            0, lambda x,y: 1+x+y)
print("J = ", J[0])
```

使用 `dblquad` 和 `tplquad` 时，需要记住一些特殊规则：

- 被积函数必须定义为一个函数（即使是1）。定义此函数时，**变量必须按积分顺序列出**（即从内到外）。注意在给定的示例中，我们使用了lambda（匿名）函数来定义积分限。
- 积分限必须全部定义为 *函数*，除非它们是常数。关于 `tplquad` 有一个特殊之处：对于最内层的限，函数中的变量必须按 **积分顺序的反序** 列出。
- 与 `quad` 一样，`dblquad` 和 `tplquad` 的输出是一个元组（一对数字）：即积分值和绝对误差的估计值。

最后，值得记住二重积分在极坐标下的公式：

$$\iint dx\,dy = \iint r\,dr\,d\theta$$ (极坐标)

以及柱坐标和球坐标下的三重积分。

$$\iiint dx\,dy\,dz = \iiint r\,dr\,d\theta\,dz$$ (柱坐标)
$$= \iiint r^2 \sin \phi\,dr\,d\theta\,d\phi$$ (球坐标)

### 3.2 摆线

> 点 $P$ 位于 $x$-$y$ 平面上一个单位圆的圆周上。当圆水平滚动而不滑动时，$P$ 描绘出一条曲线。研究这条曲线的方程和形状。

这条著名的参数曲线被伽利略命名为 *摆线*（参见 [138] 了解引人入胜的历史记载）。让我们尝试推导其参数方程。

在图 3.2(a) 中，$O$ 是原点，$\mathbf{p}$ 是轮子上一个固定参考点 $P$ 的位置向量。向量 $\mathbf{a}$ 是圆心的位置向量，$\mathbf{b}$ 是从圆心指向 $P$ 的向量。

![](img/3b19ef036102b26c72fe818c2c2f6c91_114_0.png)

让我们用 $t$ 来参数化描绘出的曲线，其中 $t$ 等于圆心的 $x$ 坐标（即轮子行进的距离）。从图中可以看出，在任何 $t$ 值下，上述三个向量始终满足关系

$$\mathbf{p}(t) = \mathbf{a}(t) + \mathbf{b}(t).$$

我们寻求 $\mathbf{p}(t)$ 的更明确表达式。

由于圆的半径为1，我们有 $\mathbf{a}(t) = (t, 1)$。

回顾弧度的定义：在单位圆上，长度为 $t$ 的弧所对的圆心角为 $t$ 弧度。轮子的 *滚动* 意味着轮子行进的水平距离等于在 $x$ 轴上滚过的弧长。因此，我们推断轮子扫过的角度也等于 $t$。

然后，我们可以从图 3.2(b) 中获得向量 $\mathbf{b}(t)$ 的分量，该图显示了轮子在其中心固定在原点的参考系中的情况。将 $\mathbf{b}$ 分解为水平和垂直分量，我们发现 $\mathbf{b}(t) = (-\sin t, -\cos t)$。

总之，我们已经证明摆线的参数方程是

$$\mathbf{p}(t) = (t - \sin t, 1 - \cos t). \tag{3.1}$$

下一页的代码生成了一个交互式图形，其快照如图 3.3 所示。用户通过滑块控制轮子中心的 $x$ 位置，而点 $P$ 描绘出图中红色的摆线。

### 3.2 摆线

#### 讨论

- **尖点。** 当 $t$ 是 $\pi$ 的偶数倍时，摆线具有特征性的尖点（尖锐点）。在每个尖点处，切向量为零。我们可以通过验证 $\mathbf{p}'(0) = (0, 0)$ 来检查这一点。
- **正则曲线。** 曲线 $\mathbf{r}(t)$ 的*正则参数化*是指在整个曲线上 $|\mathbf{r}'(t)| \neq 0$ 的参数化。因此，陈述前一点的另一种方式是参数化 (3.1) 不是正则的。*正则曲线*是指存在正则参数化的曲线。正则曲线很重要，因为它允许在不改变曲线性质的情况下进行参数变换（*重新参数化*）。正则曲线也有定义良好的曲率，我们将在 §3.4 中看到。
- **旋轮线。** 当曲线 $C_1$ 在另一条曲线 $C_2$ 上无滑动地滚动时，$C_1$ 上一个参考点 $P$ 的轨迹称为*旋轮线*。一些读者（或他们的父母）可能熟悉*万花尺*，这是一种产生旋轮线的复古玩具。摆线是一种旋轮线，其中 $C_1$ 是圆，$C_2$ 是直线。你将在练习 2 中探索一个圆在另一个圆上滚动的情况。

也可以用不同的方式来表述旋轮线问题：假设 $P$ 描绘出一条直线，我们可能有哪些曲线对 $C_1$ 和 $C_2$？这个问题通常被描述为一个形状为 $C_1$ 的轮子在形状为 $C_2$ 的道路上行驶。当然，在平坦道路上行驶的自行车圆形轮子的中心会描绘出一条直线。一个著名的、离奇的轮子-道路组合是装有*方形*轮子的自行车，它可以在由精确放置的*悬链线*段组成的道路上平稳行驶！令人难以置信的是，明尼苏达州的马卡莱斯特学院为游客提供了这种精确的装置以供尝试。关于其他有趣的道路-轮子组合，请参见 [87, 119]。

### 3.3 椭圆的弧长

> 半长轴为 1、半短轴为 $b$（其中 $0 < b \le 1$）的椭圆 $E$ 的参数方程由下式给出

$$\mathbf{r}(t) = (\cos t, b \sin t), \quad t \in [0, 2\pi).$$

计算椭圆的周长作为 $b$ 的函数。
1914 年，拉马努金给出了半长轴为 $a$、半短轴为 $b$ 的椭圆周长的以下近似值：

$$\pi \left( 3(a + b) - \sqrt{(a + 3b)(3a + b)} \right). \tag{3.2}$$

研究此近似值对于椭圆 $E$ 的准确性。

参数曲线 $\mathbf{r}(t)$（其中 $t \in [t_0, t_1]$）的弧长 $s$ 由下式给出

$$s = \int_{t_0}^{t_1} |\mathbf{r}'(t)| \, \mathrm{d}t.$$

对于椭圆 $E$ 的总弧长，积分变为

$$s = 4 \int_0^{\pi/2} \sqrt{\sin^2 t + b^2 \cos^2 t} \, \mathrm{d}t$$
$$= 4 \int_0^{\pi/2} \sqrt{1 - (1 - b^2) \cos^2 t} \, \mathrm{d}t$$

其中我们利用了椭圆的对称性。现在使用代换 $x = \frac{\pi}{2} - t$。我们得到：

$$s = 4 \int_0^{\pi/2} \sqrt{1 - (1 - b^2) \sin^2 x} \, \mathrm{d}x. \tag{3.3}$$

如果你以前没有思考过这个问题，你可能会惊讶地发现，除非 $b = 1$（此时椭圆变为周长为 $s = 2\pi$ 的单位圆），否则这个积分没有解析表达式。椭圆周长只有近似值这一事实至少从 1609 年起就已为人所知，当时德国天文学家*约翰内斯·开普勒*（1571–1630）在发现行星轨道是椭圆后，提出了第一个近似值。几个世纪以来，许多伟大的数学头脑提出了许多近似值（全面综述请参见 [199]）。
近似值 (3.2) 归功于传奇数学家*斯里尼瓦瑟·拉马努金*（1887–1920）。拉马努金来自印度南部一个贫困的家庭，凭借天生的才华、勤奋和足智多谋在英国获得了数学界的声望。如今已有大量关于拉马努金鼓舞人心但悲剧性短暂一生的书籍，甚至还有几部电影。关于拉马努金生平和工作的详尽而富有启发性的记述，请参见 [25]。

![](img/3b19ef036102b26c72fe818c2c2f6c91_118_0.png)

图 3.4：*左*：椭圆 $\mathbf{r}(t) = (\cos t, b \sin t)$ 的周长作为 $b$ 的函数，使用数值积分 (quad) 计算。*右*：拉马努金近似值 (3.2) 的分数误差。

回到椭圆的周长。积分的数值近似和拉马努金近似值的分数误差绘制在图 3.4 中，该图使用代码 `ellipse.ipynb` 生成。图的左面板使用 quad 函数进行数值积分。它显示了当 $b \to 0$（一个极其扁平的椭圆）和 $b \to 1$（一个单位圆）时的正确极限。在此图中绘制拉马努金的周长近似值得到一条本质上相同的曲线。

右侧的图显示了拉马努金近似值的*分数误差*，绘制在对数尺度上，以便我们可以更仔细地检查椭圆更扁平（更*偏心*）的小 $b$ 区域。这是大多数近似值表现不佳的区域。尽管如此，我们看到拉马努金的公式在这里表现得非常出色，最差的精度大约为 0.4%。

#### 讨论

- **处理元组。** 在代码中使用 quad 时，要非常小心不要对结果元组进行数学运算。这是初学者非常常见的陷阱。

*你不能对元组中的值进行数学运算*，因为元组中的值不能更改（用极客的话说，我们说元组是*不可变的*）。在上面代码的最后一行，尝试加 1 或乘以 4。结果可能不是你预期的。例如，将元组乘以整数 $n$ 只是产生 $n$ 个元组的副本，连接在一起。

你能预测如果我们把参数编码为 `s=4*integrate.quad(f, 0, np.pi/2)` 会发生什么灾难吗？（试试看！）更多关于此的内容在附录 (A.3) 中。

另外，请记住 `s[1]`（元组 `s` 的第二个元素）是与数值积分相关的误差估计。你应该始终检查这个数字是否很小。

- **离心率。** 对于半长轴为 $a$、半短轴为 $b$ 的椭圆，其形状可以通过其*离心率*来量化，定义为

$$e = \sqrt{1 - \frac{b^2}{a^2}}.$$

字母 $e$ 不要与欧拉常数混淆。我们看到离心率是一个介于 0（圆）和 1（极其扁平的椭圆）之间的数。周长的积分表达式可以用离心率表示为

$$s = 4a \int_0^{\pi/2} \sqrt{1 - e^2 \cos^2 t} \, dt. \tag{3.4}$$

- **弧长参数化。** 正则曲线 $\mathbf{r}(t)$ 可以使用弧长参数进行参数化

$$s(t) = \int_{t_0}^t |\mathbf{r}'(u)| \, du. \tag{3.5}$$

得到的参数化 $\mathbf{r}(s)$ 称为*弧长参数化*（或*单位速度参数化*，因为 $|d\mathbf{r}/ds| = 1$）。两种参数化描述同一条曲线，但弧长参数化简化了向量微积分中许多原本复杂的公式和证明（正如我们稍后将看到的）。大多数时候，我们不需要知道弧长参数化的显式形式。仅仅知道它存在就足够了。

一个典型的例子是椭圆 $\mathbf{r}(t) = (a \cos t, b \sin t)$。我们不知道 $s(t)$ 的显式表达式。然而，$\mathbf{r}'(t) \neq \mathbf{0}$（$\sin t$ 和 $\cos t$ 不可能同时为零），所以椭圆具有正则参数化，因此具有弧长参数化 $\mathbf{r}(s)$，其中 $|\mathbf{r}'(s)| = 1$。

- **椭圆积分。** 积分

$$E(\phi, k) = \int_0^\phi \sqrt{1 - k^2 \sin^2 x} \, dx, \tag{3.6}$$

称为*第二类椭圆积分*。对于*第一类椭圆积分*，取上述被积函数的倒数：

$$F(\phi, k) = \int_0^\phi \frac{1}{\sqrt{1 - k^2 \sin^2 x}} \, dx. \tag{3.7}$$

这些函数具有与三角函数类似的行为，并出现在涉及椭圆几何的物理问题中。例如，离心率为 $e$ 的椭圆周长（公式 3.4）可以表示为 $4a E(\frac{\pi}{2}, e)$。

### 3.3 椭圆的弧长

107

```python
# ellipse.ipynb (用于生成图 3.4)

import numpy as np
import matplotlib.pyplot as plt
import scipy.integrate as integrate
%matplotlib
```

为周长图线性采样 $b$
但为误差图对数采样
用于存储周长值的数组
用于存储拉马努金近似分数误差的数组
公式 3.3 中的被积函数

```python
b_lin = np.linspace(0,1,100)
b_log = np.logspace(-3,0,100)
perim = np.zeros(100)
error = np.zeros(100)

def integrand(x,b):
    return np.sqrt(1-(1-b**2)*np.sin(x)**2)
```

拉马努金近似 (3.2)，其中 $a = 1$

```python
def Ramanujan(b):
    return np.pi*(3*(1+b) - np.sqrt((1+3*b)*(3+b)))
```

为第一个图填充数组
quad 返回一个元组（参见讨论部分）
存储周长值

```python
for i, b in enumerate(b_lin):
    f = lambda x: integrand(x,b)
    s = integrate.quad(f, 0, np.pi/2)
    perim[i] = 4*s[0]
```

为第二个图填充数组
存储分数误差值

```python
for i, b in enumerate(b_log):
    f = lambda x: integrand(x,b)
    s = integrate.quad(f, 0, np.pi/2)
    error[i]=1- Ramanujan(b)/(4*s[0])
```

并排绘制两个图

```python
fig, (ax1, ax2) = plt.subplots(1,2,
                        figsize=(10,4))

ax1.plot(b_lin,perim, 'blue')
ax1.set_xlim([0, 1])
ax1.set_ylim([4, 6.5])
ax1.set(xlabel = 'b')
ax1.set(title ='椭圆的周长')
ax1.grid('on')

ax2.loglog(b_log, error, 'red')
ax2.set_xlim([1e-3, 1])
ax2.set_ylim([1e-8, 1e-2])
ax2.set(xlabel = 'b')
ax2.set(title = "拉马努金近似的误差")
ax2.grid('on')

plt.show()
```

### 3.4 曲率

> *伯努利双纽线*由参数方程给出
> $$\mathbf{r}(t) = \left( \frac{\cos t}{1 + \sin^2 t}, \frac{\cos t \sin t}{1 + \sin^2 t} \right), \quad t \in [0, 2\pi].$$
> 求双纽线曲率的表达式。找出双纽线上曲率取最大值和最小值的点。

双纽线（意为丝带）以*雅各布·伯努利*（1655–1705）的名字命名，他证明了这是满足到两个给定点的*距离之积*为常数的点的可能轨迹之一。这类似于椭圆，椭圆是满足到两个给定点（称为*焦点*）的*距离之和*为常数的点的轨迹。

伯努利家族是一个有影响力的瑞士知识分子家族，成员杰出（且偶尔相互竞争）。特别是雅各布、他的兄弟约翰以及后者的儿子丹尼尔，在数学和物理的许多领域做出了重大贡献。在大学里，你会遇到许多以他们名字命名的结果。

对于 $\mathbb{R}^2$ 中的曲线，一个有趣的问题是：*一条曲线弯曲的程度有多大？* 一个巨大的圆看起来比一个小圆弯曲得少（奥林匹克跑道的外道大部分是直的）。衡量这一概念的量是曲率，$\kappa$。对于单位速率曲线 $\mathbf{r}(s)$，其定义为

$$\kappa(s) = |\ddot{\mathbf{r}}(s)|. \tag{3.8}$$

我们可以通过将其应用于参数化为 $\mathbf{r}_{\text{circle}}(s) = \left( R \cos \frac{s}{R}, R \sin \frac{s}{R} \right)$，$s \in [0, 2\pi R)$ 的半径为 $R$ 的圆来理解这个定义为何合理。你可以验证这是一个单位速率参数化，并且曲率为

$$\kappa_{\text{circle}}(s) = \frac{1}{R}.$$
确实，圆越大，曲率越小。

从定义 (3.8) 可以证明，对于任何正则曲线 $\mathbf{r}(t)$（不一定是单位速率），相同的公式会变得极其复杂，即：

$$\kappa(t) = \frac{|\mathbf{r}'(t) \times \mathbf{r}''(t)|}{|\mathbf{r}'(t)|^3}. \tag{3.9}$$

（参见推荐的微分几何教材。）你可能想知道如何对 $\mathbb{R}^2$ 中的向量进行叉积。我们只需附加一个零 $z$ 分量，使得 $(x, y)$ 在叉积中变为 $(x, y, 0)$。公式 (3.8)-(3.9) 也适用于 $\mathbb{R}^3$ 中的正则参数曲线。注意从公式中我们需要参数化是正则的——你能看出为什么吗？

对于我们的双纽线，代入导数并简化（这有点繁琐）得到以下曲率表达式：

$$\kappa(t) = \frac{3|\cos t|}{\sqrt{1 + \sin^2 t}}. \tag{3.10}$$

3.4 曲率

109

![](img/3b19ef036102b26c72fe818c2c2f6c91_122_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_122_1.png)

t

11.32

图 3.5：*左图*：伯努利双纽线。滑块控制两个图上 $t$ 的值。*右图*：双纽线上对应点的曲率 $\kappa(t)$。

让我们使用 Python 来可视化双纽线及其上每一点的曲率。下面的代码生成两个图，一个是双纽线，另一个是其曲率，如图 3.5 所示。

我们观察到以下几点。

- 双纽线确实看起来像一条丝带。当 $t$ 从 0 变化到 $2\pi$ 时，八字形环被描绘一次。
- 目视观察，双纽线弯曲最小的部分看起来像丝带的中心（曲线看起来最“直”的地方）。确实，曲率图告诉我们最小值 $\kappa(t) = 0$ 出现在 $t$ = $\pi/2$ 的奇数倍处。
- 最大曲率 $\kappa(t) = 3$ 出现在丝带的最左端和最右端点（$t$ = $\pi$ 的倍数处）。这在视觉上可能更难判断一些。

#### 讨论

- **有符号曲率。** 你可能已经注意到曲率图在 $\kappa = 0$ 处有尖点（尖锐点）。要理解这一点，请注意，根据定义 (3.8)，$\kappa \geq 0$。然而，在双纽线的中心，二阶导数 $\ddot{\mathbf{r}}(s)$ 会改变符号。作为一个类比，尝试绘制 $f(x) = x^3$ 在拐点 $x = 0$ 附近的二阶导数。你会看到 $y = |f''(x)|$ 有一个类似的尖点。
事实上，对于 $\mathbb{R}^2$ 中的曲线，可以通过为每一点的曲率赋予一个符号来更精确地表述曲率的概念。这个量称为*有符号曲率*，$\kappa_s$。它的大小 $|\kappa_s|$ 恰好是 $\kappa$。曲线上特定点处 $\kappa_s$ 的符号由该点切向量的旋转方向决定：逆时针旋转意味着 $\kappa_s > 0$，顺时针旋转意味着 $\kappa_s < 0$。例如，在双纽线上，丝带的右半部分 $\kappa_s > 0$，左半部分 $\kappa_s < 0$。
请注意，令人困惑的是，一些作者将有符号曲率称为“曲率”。

- **平面曲线基本定理。** 有符号曲率在几何学研究中特别重要，因为事实证明，对于任何光滑函数 $f$，都存在一条单位速率曲线，其有符号曲率 $\kappa_s(s)$ 等于 $f(s)$。此外，这条曲线在平面内平移和旋转的意义下是唯一的。从这个意义上说，有符号曲率完全刻画了 $\mathbb{R}^2$ 中的一条曲线。
这个结果被称为*平面曲线基本定理*。证明参见 [171]。

- **双纽线的弧长。** 是否可以使用双纽线的弧长参数化？使用公式 3.5，我们发现

$$s = \int_0^t \frac{1}{\sqrt{1 + \sin^2 x}} \, \mathrm{d}x. \qquad (3.11)$$

这可以表示为我们在 §3.3 中见过的椭圆积分 $F(k, i)$。在这种情况下，弧长参数显然过于复杂而无法实际使用，但看到双纽线及其曲率都可以作为 $s$ 的函数绘制出来仍然具有启发性。参见练习 5。

### 3.4 曲率

111

```python
# curvature.ipynb (用于生成图 15)

import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

创建交互式 GUI

r(t) 的 x 分量

```python
def rx(t):
    return np.cos(t)/(1+np.sin(t)**2)
```

r(t) 的 y 分量

```python
def ry(t):
    return np.sin(t)*np.cos(t)/(1+np.sin(t)**2)
```

曲率 κ(t)

```python
def kappa(t):
    return 3*np.abs(np.cos(t))/(1+np.sin(t)**2)
```

设置初始 t

```python
t = 0
```

并排绘制两个图

```python
fig,(ax1, ax2) = plt.subplots(1,2,
                        figsize=(10,6))
```

为滑块留出空间

```python
plt.subplots_adjust(bottom=0.2)
```

设置相等的纵横比

```python
ax1.set_aspect('equal')
ax1.set_ylim(-0.5,0.5)
ax1.set_xlim(-1.2,1.2)
ax1.title.set_text('参数曲线')
ax1.grid('on')
```

用蓝色绘制参数曲线

```python
r, = ax1.plot(rx(t), ry(t),
              'b', markersize=3)
```

带有一个由滑块控制的移动红点

```python
Pnt1, = ax1.plot(rx(t), ry(t),
                 'ro', markersize=6)
```

第二个图的类似设置

```python
ax2.set_aspect('equal')
ax2.set_ylim(-1,4)
ax2.set_xlim(0,4*np.pi)
ax2.title.set_text('曲率')
ax2.grid('on'
```

用红色绘制曲率值

```python
kap, = ax2.plot(t, kappa(t),
               'r', markersize=3)
```

带有一个由滑块控制的移动蓝点

```python
Pnt2, = ax2.plot(t, kappa(t),
                 'bo', markersize=6)
```

调整滑块的位置

```python
axt = plt.axes([0.25, 0.32, 0.5, 0.02])
```

设置 t 滑块的范围和分辨率，从 t = 0 到 4π

```python
t_slide = Slider(axt, 't',
                0, 4*np.pi, valstep=0.001,
                valinit=t)
```

从滑块获取 t 值

```python
def update(val):
    t = t_slide.val
    T = np.linspace(0,t,200)
    r.set_data(rx(T),ry(T))
    Pnt1.set_data(rx(t),ry(t))
    kap.set_data(T, kappa(T))
    Pnt2.set_data(t,kappa(t))
    fig.canvas.draw_idle()
```

绘制从 0 到 t 的参数曲线

仅在时间 t 处标记点

对曲率图执行相同操作

当滑块改变时重绘图形

```python
t_slide.on_changed(update)
plt.show()
```

### 3.5 挠率

绘制曲线

$$\mathbf{r}(t) = \left(\cos t, \sin t, \frac{t^2}{20}\right), \quad t \in [0, 6\pi]. \tag{3.12}$$

求曲线的*挠率* $\tau$ 的表达式。挠率的公式由下式给出

$$\tau = \frac{\mathbf{r}' \times \mathbf{r}'' \cdot \mathbf{r}'''}{|\mathbf{r}' \times \mathbf{r}''|^2}. \tag{3.13}$$

挠率量化了曲线“逃离”二维平面的程度，即一条曲线包含在一个平面内当且仅当其整个曲线上 $\tau = 0$。让我们回顾 $\tau$ 的定义，并理解它在 $\mathbb{R}^3$ 中参数曲线研究中是如何自然出现的。

设 $\mathbf{r}(s)$ 是 $\mathbb{R}^3$ 中一条曲线的单位速率参数化。我们在上一节中看到，二阶导数 $\ddot{\mathbf{r}}$ 的大小告诉我们曲率 $\kappa$ 的信息。让我们将向量 $\ddot{\mathbf{r}}$ 写为

$$\ddot{\mathbf{r}} = \kappa \mathbf{n}, \tag{3.14}$$

其中 $\mathbf{n}$ 是一个称为*主法向量*的单位向量。

设 $\mathbf{t}$ 是通常方式定义的单位切向量，即 $\mathbf{t} = \dot{\mathbf{r}}$。定义*副法向量* $\mathbf{b}$ 为

$$\mathbf{b} = \mathbf{t} \times \mathbf{n}. \tag{3.15}$$

那么，关于向量 $\{\mathbf{t}, \mathbf{n}, \mathbf{b}\}$ 的以下事实就很容易证明（记住它们都是参数 $s$ 的函数）。

1.  向量 $\mathbf{t}(s)$、$\mathbf{n}(s)$、$\mathbf{b}(s)$ 在曲线上所有 $s$ 值处彼此垂直。
2.  三者都是单位向量。
3.  给定曲线上一个 $s$ 值，任何向量 $\mathbf{v} \in \mathbb{R}^3$ 都可以写成如下形式

    $$\mathbf{v} = c_1 \mathbf{t} + c_2 \mathbf{n} + c_3 \mathbf{b},$$

    其中 $c_1, c_2, c_3$ 是一些实常数。

表达上述要点的另一种方式是说 $\{\mathbf{t}, \mathbf{n}, \mathbf{b}\}$ 是 $\mathbb{R}^3$ 的一个*标准正交基*（类似于标准基 $\{\mathbf{i}, \mathbf{j}, \mathbf{k}\}$）。如果你以前没有接触过标准正交基的概念，别担心，当你开始学习一门叫做*线性代数*的学科时，一切都会变得清晰，我们也会在第5章从 Python 的角度来介绍它。

集合 $\{\mathbf{t}, \mathbf{n}, \mathbf{b}\}$ 被称为*弗雷内标架*或*弗雷内-塞雷标架*。让·弗雷德里克·弗雷内（1816–1900）和约瑟夫·阿尔弗雷德·塞雷（1819–1885）是法国数学家，他们独立地以这种形式研究了空间曲线。事实上，他们证明了在单位速率曲线 $\mathbf{r}(s)$ 上，当 $\kappa \neq 0$ 时，向量 $\{\mathbf{t}, \mathbf{n}, \mathbf{b}\}$ 满足三个微分方程，这些方程可以写成一个优雅的矩阵形式，称为*弗雷内-塞雷方程*：

$$\begin{bmatrix} \dot{\mathbf{t}} \\ \dot{\mathbf{n}} \\ \dot{\mathbf{b}} \end{bmatrix} = \begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix} \begin{bmatrix} \mathbf{t} \\ \mathbf{n} \\ \mathbf{b} \end{bmatrix}.$$

注意每个粗体分量本身就是一个向量。出现在这个方程中的变量 $\tau(s)$ 称为曲线的*挠率*。

一个说明 $\tau$ 含义的有用例子是图 3.6 所示的*螺旋线*。该螺旋线具有单位速率参数化：

$$\mathbf{r}(s) = \left( \cos \frac{s}{\sqrt{2}}, \sin \frac{s}{\sqrt{2}}, \frac{s}{\sqrt{2}} \right), \quad s > 0.$$

螺旋线围绕单位圆柱体（因为 $x^2 + y^2 = 1$）缠绕，随着 $s$ 的增加，沿 $z$ 轴逆时针方向上升。图中也显示了螺旋线上某点的弗雷内标架向量。

![图 3.6：螺旋线 $\mathbf{r}(s) = \left( \cos \frac{s}{\sqrt{2}}, \sin \frac{s}{\sqrt{2}}, \frac{s}{\sqrt{2}} \right)$ ($s > 0$)。图中还显示了螺旋线上灰点处的弗雷内标架向量 $\mathbf{t}, \mathbf{n}, \mathbf{b}$。此图使用 GeoGebra 创建。](img/3b19ef036102b26c72fe818c2c2f6c91_126_0.png)

你可以快速验证这个参数化确实是单位速率的。根据弗雷内-塞雷方程，我们发现 $\kappa = \frac{1}{2}$，且挠率为

$$\tau = -\mathbf{b} \cdot \mathbf{n} = \frac{1}{2}.$$

直观地说，我们可以将 $\tau = \text{常数}$ 视为螺旋线以“恒定速率”逃离二维平面的结果。

在上一节中，我们看到对于非单位速率的正则曲线 $\mathbf{r}(t)$，$\kappa(t)$ 的表达式 3.9 要复杂得多。类似地，$\tau(t)$ 的表达式也变得比 (3.18) 复杂得多。相反，我们现在有上面给出的公式 3.13。

既然我们更清楚地理解了 $\tau$ 的含义，让我们尝试为给定的曲线 (3.12) 计算它。$x$ 和 $y$ 分量满足 $x^2 + y^2 = 1$，表明曲线像螺旋线一样围绕单位圆柱体缠绕。然而，与螺旋线不同，$z$ 分量表明它并非以恒定速率逃离二维平面。因此，我们预期 $\tau$ 是 $t$ 的一个非平凡函数。

将方程 3.12 代入公式 3.13 并化简，我们得到挠率的表达式：

$$\tau(t) = \frac{10t}{t^2 + 101}. \qquad (3.19)$$

通过对这个函数求导，我们发现 $\tau(t)$ 在 $t = \sqrt{101} \approx 10.05$ 处取得最大值。

让我们用 Python 可视化这条曲线及其挠率。在图 3.7 中，左侧面板显示了曲线 $\mathbf{r}(t)$ (3.12)，右侧面板显示了挠率 $\tau(t)$。一个滑块同时控制两个图上点的位置。生成这些图的代码是 `torsion.ipynb`。

![图 3.7：*左*：参数曲线 $\mathbf{r}(t) = \left(\cos t, \sin t, \frac{t^2}{20}\right)$，其中 $t \in [0, 6\pi]$。滑块控制 $t$ 的值。注意使用 *Matplotlib* 生成的 3D 图形可以用鼠标旋转。*右*：曲线上对应点的挠率 $\tau(t)$。](img/3b19ef036102b26c72fe818c2c2f6c91_127_0.png)

将 3D 和 2D 图与滑块混合在一起是一件稍微复杂的事情，因此语法与我们在上一节绘制曲率图时使用的方法有些不同。特别要注意的是，要在 $\mathbb{R}^3$ 中绘制一条曲线旁边绘制 $\mathbb{R}^2$ 中的曲线，我们使用 `add_subplot` 命令来指定 3D 图的投影。将此与我们迄今为止用于绘制多个同类图形的 `subplots` 命令进行对比。

#### 讨论

-   **为什么是反对称的？** 你可能想知道为什么弗雷内-塞雷方程 3.16 中出现了一个反对称矩阵。

    $$\begin{pmatrix} 0 & \kappa & 0 \\ -\kappa & 0 & \tau \\ 0 & -\tau & 0 \end{pmatrix}$$

    这肯定与曲线本身的几何形状无关，因为该方程描述了 $\mathbb{R}^3$ 中*任何*正则曲线的几何形状。一个解释如下，它依赖于一些线性代数知识。如果你愿意，可以跳过这一点，在学完第5章后再回顾。

    考虑一个 $3 \times 3$ 矩阵 $P$，其行是弗雷内标架向量 $\mathbf{t}$、$\mathbf{n}$ 和 $\mathbf{b}$。我们可以像之前一样将其写成“向量的向量”形式。

    $$P = \begin{pmatrix} \mathbf{t} \\ \mathbf{n} \\ \mathbf{b} \end{pmatrix}.$$

    弗雷内标架的标准正交性可以表示为矩阵方程

    $$PP^T = I.$$

    对上述方程关于 $s$ 求导，我们得到

    $$P'P^T + P(P^T)' = 0. \tag{3.20}$$

    在上式右边乘以 $P$，并利用 $P^T P = I$ 的事实，我们得到一个类似于弗雷内-塞雷方程的矩阵方程：

    $$P' = AP, \quad \text{其中 } A := -P(P^T)'$$

    最后，很容易证明 $A^T = -A$（使用方程 3.20 以及转置和求导可以以任何顺序进行的事实）。这证明了 $A$ 的反对称性并非巧合：它源于向量的标准正交性，以及揭示了额外结构的求导过程。

-   **空间曲线基本定理。** 类似于平面曲线基本定理，我们有以下定理：设 $f$ 和 $g$ 是光滑函数，使得对所有 $s \geq 0$ 有 $f(s) > 0$。那么，在 $\mathbb{R}^3$ 中存在一条单位速率曲线，其曲率为 $\kappa(s) = f(s)$，挠率为 $\tau(s) = g(s)$。该曲线在 $\mathbb{R}^3$ 中的旋转和平移意义下是唯一的。

## torsion.ipynb（用于生成图 3.3）

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib

rx = lambda t: np.sin(t)
ry = lambda t: np.cos(t)
rz = lambda t: t**2/20
tau = lambda t: 10*t/(t**2+101)

t = 0
fig = plt.figure(figsize=(10,6))
ax = fig.add_subplot(121, projection='3d')
r, = ax.plot(rx(t), ry(t), rz(t),
             'b', markersize=3)
Pnt1, = ax.plot(rx(t), ry(t), rz(t),
                'ro', markersize=6)
ax.set_title('参数曲线')
ax.set_xlim(-1, 1)
ax.set_ylim(-1, 1)
ax.set_zlim(0, 20)

ax = fig.add_subplot(122)
ax.set_aspect(8)
ax.set_title('挠率')
ax.set_xlim(0,6*np.pi)
ax.set_xlabel('t')
ax.set_ylim(0,0.6)
ax.grid('on')
torsion, = ax.plot(t, tau(t),
                   'r', markersize=3)
Pnt2, = ax.plot(t, tau(t),
                'bo', markersize=6)

axt = plt.axes([0.2, 0.1, 0.5, 0.02])
t_slide = Slider(axt, 't',
                 0, 6*np.pi, valstep=0.001,
                 valinit=t)

def update(val):
    t = t_slide.val
    T = np.linspace(0,t,200)
    P = T[-1:]
    r.set_data_3d(rx(T),ry(T),rz(T))
    Pnt1.set_data_3d(rx(P),ry(P),rz(P))
    torsion.set_data(T, tau(T))
    Pnt2.set_data(P, tau(P))
    fig.canvas.draw_idle()

t_slide.on_changed(update)
plt.show()
```

### 3.6 二次曲面

> 绘制由方程
> $$x^2 + y^2 + az^2 = 1, \tag{3.21}$$
> 给出的 $\mathbb{R}^3$ 中的曲面族，其中 $-2 \le a \le 2$。

二次曲面是二次方程 $ax^2 + bx + c = 0$ 在 $\mathbb{R}^3$ 中的推广。二次曲面是形如
$$a_1x^2 + a_2y^2 + a_3z^2 + a_4xy + a_5yz + a_6xz + a_7x + a_8y + a_9z + a_{10} = 0, \tag{3.22}$$
的方程，其中 $a_i \in \mathbb{R}$。本题要求我们绘制一个具有简单表达式的二次曲面族的图形。

在开始编码之前，让我们先思考一下我们能从这些曲面中推导出什么。首先，项 $x^2 + y^2$ 表明这个曲面族将具有关于 $z$ 轴的旋转对称性。因此，可以考虑使用柱坐标 $(r, \theta, z)$。$r$ 的具体取值范围将取决于常数 $a$。这里有 3 种情况需要考虑。

-   $a = 0$。曲面方程 3.21 简化为 $x^2 + y^2 = 1$。这不仅仅是一个单位圆。该方程表明，无论 $z$ 取何值，我们都看到单位圆。这表明该曲面是一个半径为 1 的*圆柱体*。它在正负 $z$ 方向上无限延伸。该圆柱体如图 3.8 的中间面板所示。
-   $a > 0$。用柱坐标表示，方程 3.21 变为
    $$z = \pm \sqrt{\frac{1 - r^2}{a}}. \tag{3.23}$$
    为了使平方根内的项非负，我们需要 $0 \le r \le 1$。为了弄清楚 $\mathbb{R}^3$ 中曲面的形状，通常考虑其在 $x-y$、$y-z$ 和 $x-z$ 平面上的投影（分别在曲面方程中令 $z$、$x$ 或 $y$ 为 0）会有所帮助。
    -   在 $x-y$ 平面上，我们看到 $x^2 + y^2 = 1$，即单位圆。
    -   在 $y-z$ 平面上，我们看到 $y^2 + az^2 = 1$，即一个椭圆。
    -   在 $x-z$ 平面上，我们看到 $x^2 + az^2 = 1$，即一个椭圆。
    这些观察表明该曲面是一个*椭球体*。例如，$a = 1.2$ 时的椭球面如图 3.8 的第三个面板所示。
-   $a < 0$。方程 3.23 现在表明 $r \ge 1$。对于投影，在 $y-z$ 和 $x-z$ 平面上，我们看到的不是椭圆，而是双曲线对。在 $x-y$ 平面上，我们仍然看到单位圆。此外，在任何 $z = $ 常数的切片上的投影都是一个半径为 $\sqrt{1 + |a|z^2}$ 的圆。随着 $|z|$ 的增大，圆变得更大。
    这些观察表明该曲面是一个*单叶双曲面*，如图 3.8 的第一个面板所示，该面板显示了 $a = -1$ 时的曲面。

总之，当 $a$ 从负值增加到零再到正值时，二次曲面从双曲面变为圆柱体，再变为椭球体。

图 3.8 由代码 `quadrics.ipynb` 生成，该代码使用滑块控制 3D 图形。与 3D 曲线不同，曲面不能使用我们迄今为止使用的方法（即在更新函数中使用 `set_data` 命令来更新绘图）进行更新。我们使用的解决方法是，每当滑块移动时，简单地清除曲面绘图并重新绘制所有内容。

![图 3.8：由方程 $x^2 + y^2 + az^2 = 1$ 给出的曲面，其中（从左到右）$a = -1, 0$ 和 $1.2$。滑块调整 $a$ 的值。$z \ge 0$ 和 $z < 0$ 的曲面部分分别以蓝色和橙色显示。](img/3b19ef036102b26c72fe818c2c2f6c91_131_0.png)

#### 讨论

-   **$\mathbb{R}^3$ 中的其他二次曲面。** 一系列的平移和旋转将方程 3.22 转化为若干标准二次曲面之一 [171]。这有时被称为*主轴定理*。我们已经遇到了椭球体、单叶双曲面和圆柱体。其他二次曲面将在练习 10 中探讨。
-   **$\mathbb{R}^2$ 中的二次曲面。** 二维中的二次曲面称为*圆锥曲线*。它们包括椭圆、抛物线和双曲线。圆锥曲线的性质早在古希腊时期就已被研究，特别是由*梅内克缪斯*（公元前 380–320 年）研究，他被认为是圆锥曲线的发现者。
-   **$\mathbb{R}^n$ 中的二次曲面。** 我们可以将二次曲面的一般方程（方程 3.22）表示为更紧凑的形式
    $$\mathbf{x}^T A \mathbf{x} + \mathbf{b} \cdot \mathbf{x} + c = 0,$$
    其中 $\mathbf{x} = (x\ y\ z)^T$，$A$ 是一个对称的 $3 \times 3$ 矩阵，$\mathbf{b} \in \mathbb{R}^3$，$c \in \mathbb{R}$。这样，我们就可以看到，只需相应地改变向量和矩阵 $A$ 的维度，二次曲面就可以推广到 $\mathbb{R}^n$。超过 3 维的广义二次曲面不易可视化，因此图表和图形无法让我们完全理解这些对象的几何形状。

一般来说，给定一个像广义二次曲面这样的代数表达式，可以使用抽象代数（例如群和环）的工具来理解相应对象的几何形状。这个主题被称为*代数几何*，这是一个庞大的主题，学生通常在本科高年级才会接触到。对于热切的读者，可以浏览 [24, 173, 185]，这些是代数几何的经典入门教材。

### 3.6 二次曲面

119

### quadrics.ipynb（用于绘制图 3.8）

创建交互式 GUI

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

z 坐标（方程 3.23 的正根）

```python
def zfunc(r,a):
    return np.sqrt((1-r**2)/a)
```

对于给定的 a 值，生成曲面上采样点的 (x, y, z) 坐标

**情况 I：** a = 0（圆柱体）
所有 (z, θ) 组合
对于所有 z 值，r = 1（单位圆）

**情况 II：** a > 0（椭球体）
r ∈ [0, 1]
所有 (r, θ) 组合
这些点的 z 坐标

**情况 III：** a < 0（单叶双曲面）
（类似）

所有采样点的 x 和 y 坐标
（将柱坐标转换为笛卡尔坐标）

```python
def data(a):
    theta = np.linspace(0,2*np.pi)
    if (a==0):
        z = np.linspace(0,5)
        Z, tc = np.meshgrid(z,theta)
        rc = 1
    elif (a>0):
        r = np.linspace(0,1)
        rc, tc = np.meshgrid(r, theta)
        Z = zfunc(rc,a)
    else:
        r = np.linspace(1,2)
        rc, tc = np.meshgrid(r, theta)
        Z = zfunc(rc,a)
    X = rc*np.cos(tc)
    Y = rc*np.sin(tc)
    return X, Y, Z
```

在底部为滑块留出空间

```python
fig = plt.figure()
plt.subplots_adjust(bottom=0.15)
```

相等的纵横比（使球体看起来不失真）
绘制给定 a 的二次曲面
获取点的坐标
清除画布
绘制上半部分（正平方根）.. 以及下半部分（负平方根）
（alpha 调整透明度）

```python
ax = fig.add_subplot(projection='3d')
ax.set_box_aspect((1,1,1))

def plotfig(a):
    X, Y, Z = data(a)
    ax.clear()
    P1=ax.plot_surface(X,Y, Z, alpha=0.5)
    P2=ax.plot_surface(X,Y,-Z, alpha=0.5)
    ax.set_xlim(-2,2)
    ax.set_ylim(-2,2)
    ax.set_zlim(-2,2)
    return P1, P2
```

要绘制的 a 的初始值

```python
a = 0
```

设置 a 滑块的位置和大小
设置滑块的范围和分辨率

```python
axa = plt.axes([0.3, 0.05, 0.45, 0.02])
a_slide = Slider(axa, 'a', -2, 2,
                 valstep = 0.05, valimit = a)
```

绘制初始 a 的二次曲面

```python
plotfig(a)
```

从滑块获取 a 值... 并重新绘制

```python
def update(val):
    a = a_slide.val
    plotfig(a)
```

当滑块改变时重绘图形

```python
a_slide.on_changed(update)
plt.show()
```

### 3.7 曲面面积

> 考虑以下曲面。
> i) 单位球面 $x^2 + y^2 + z^2 = 1$，
> ii) 椭球面 $x^2 + y^2/4 + z^2 = 1$。
> 对于每个曲面，计算由平面 $z = 0$ 和 $z = h$（其中 $|h| \leq 1$）所围成的曲面部分的面积。

我们在上一节简要提到了代数几何。大学里研究几何的另一种方式是*微分几何*，它使用微积分工具（即微分和积分）来分析曲线和曲面的性质。在这个例子中，我们需要用到微分几何中关于如何计算曲面面积的一个重要结果（证明请参阅推荐的微分几何教材）。

**定理 3.1** *由参数化 $\mathbf{S}(u, v)$ 给出的曲面，其对应于区域 $R \subseteq \mathbb{R}^2$ 的部分面积由下式给出：*
$$Area = \iint_R \left| \frac{\partial \mathbf{S}}{\partial u} \times \frac{\partial \mathbf{S}}{\partial v} \right| du \, dv. \tag{3.24}$$

*等价地，面积也可以表示为*
$$Area = \iint_R \sqrt{EG - F^2} \, du \, dv, \tag{3.25}$$
$$\text{其中 } E = \frac{\partial \mathbf{S}}{\partial u} \cdot \frac{\partial \mathbf{S}}{\partial u}, \quad F = \frac{\partial \mathbf{S}}{\partial u} \cdot \frac{\partial \mathbf{S}}{\partial v}, \quad G = \frac{\partial \mathbf{S}}{\partial v} \cdot \frac{\partial \mathbf{S}}{\partial v}.$$

让我们将定理 3.1 应用于给定的两个曲面。值得注意的是，两个曲面都关于 $x$-$y$ 平面对称，因此只需考虑每个曲面的上半部分（其中 $z \geq 0$）即可。图 3.9 显示了曲面以及由 $z = 0$ 和 $z = 0.5$ 围成的区域。

从单位球面开始，让我们使用球坐标将曲面参数化为
$$\mathbf{S}(u, v) = (\cos u \sin v, \sin u \sin v, \cos v), \tag{3.26}$$
其中 $u \in [0, 2\pi]$，$v \in [v_0, \pi/2]$。角度 $v$ 从 $v_0 = \cos^{-1} h$ 开始。

使用定理 3.1 计算面积，我们得到
$$\frac{\partial \mathbf{S}}{\partial u} = (-\sin u \sin v, \cos u \sin v, 0), \quad \frac{\partial \mathbf{S}}{\partial v} = (\cos u \cos v, \sin u \cos v, -\sin v),$$
$$E = \sin^2 v, \quad F = 0, \quad G = 1 \implies Area = \int_{u=0}^{2\pi} \int_{v=v_0}^{\pi/2} \sin v \, dv \, du = 2\pi h.$$

因此，我们得出了一个非常简单的结论：该条带的面积随 $h$ 线性增加。

接下来，对于椭球面，可以对上述球坐标参数化进行轻微修改。或者，让我们尝试一种改进的柱坐标参数化：

![](img/3b19ef036102b26c72fe818c2c2f6c91_134_0.png)

$\mathbf{S}(u, v) = \left(\sqrt{1 - u^2} \cos v, 2\sqrt{1 - u^2} \sin v, u\right)$, (3.27)

其中 $u \in [0, h]$，$v \in [0, 2\pi)$。使用定理 3.1 计算面积，你应该会发现我们得到了一个更复杂的二重积分：

$\text{Area} = \int_{v=0}^{2\pi} \int_{u=0}^{h} \sqrt{4 - 3(1 - u^2) \sin^2 v} \, du \, dv$. (3.28)

这是一个引入 Python 来帮助我们计算这个二重积分的好时机。代码 `surfacearea.ipynb` 计算了 $h$ 从 0 到 1 时的积分值，并绘制了条带面积随 $h$ 变化的函数图。

![](img/3b19ef036102b26c72fe818c2c2f6c91_134_1.png)

我们看到曲面面积随 $h$ 的变化几乎是线性的。Python 告诉我们半椭球面的面积为：

半椭球面的表面积 $\approx 10.7392$（保留 4 位小数）。

`dblquad` 报告的误差是一个数量级为 $10^{-7}$ 的微小数字，这让我们对上述答案的准确性充满信心。

#### 讨论

- **阿基米德的墓碑与制图学。** 你是否注意到球面的面积等于恰好包含它的圆柱体的侧面积？

![](img/3b19ef036102b26c72fe818c2c2f6c91_135_0.png)

这个结果是由传奇的希腊数学家*阿基米德*（约公元前 287–212 年）在公元前 250 年左右使用初级的几何论证发现的（记住这是在微积分发明之前很久）。据说阿基米德的墓碑（现已遗失）上刻有类似左图所示的图形。

你可能也从我们的计算中注意到，球面上高度为 $h$ 的条带的表面积（计算结果为 $2\pi h$）恰好等于高度为 $h$ 的单位圆柱体的侧面积。

事实上，类似的计算表明，我们可以选择球面上的任何区域 $R$，并将其水平投影到包裹圆柱体上的区域 $\tilde{R}$。$R$ 和 $\tilde{R}$ 将具有相同的面积。

这种投影可用于制图（地图制作）。由此产生的地球地图被称为地球的*兰伯特圆柱投影*。它不会扭曲陆地的面积（不像更流行的*墨卡托投影*）。然而，兰伯特投影会扭曲长度和角度。

- **第一基本形式。** 定理 3.1 中的系数 $E$、$F$ 和 $G$ 被称为曲面*第一基本形式*的系数。事实证明，这些系数告诉我们关于曲面*内在*性质的一切。所谓内在，我们指的是可以由曲面上的居民测量的性质。这些性质包括曲线的长度、两条线之间的角度、曲面部分的面积，甚至是曲面上某点的*曲率*。如果你对这个结果感兴趣，请查阅高斯的*绝妙定理*。

- **椭球面的表面积。** 在 §3.3 中，我们看到椭圆的弧长不能用初等函数表示，而只能用椭圆积分表示。椭球面的表面积也遭遇了类似的不幸。没有显式的公式来表示其表面积，但可以用椭圆积分来表示。

然而，有一个有趣的近似公式，是丹麦科学家克努德·汤姆森在 2004 年最近才发现的，并通过电子邮件发送给了 *Numericana* 网站 [146]。汤姆森对椭球面 $(x/a)^2 + (y/b)^2 + (z/c)^2 = 1$ 的表面积的近似公式为

$$S \approx 4\pi \left( \frac{(ab)^p + (ac)^p + (bc)^p}{3} \right)^{1/p}, \quad p = 1.6075. \qquad (3.29)$$

将此公式用于我们的半椭球面，其中 $a = c = 1, b = 2$，我们得到

半椭球面的表面积 $\approx 10.7328$（保留 4 位小数）。

这与 Python 计算出的值相差在 0.06% 以内——确实是一个非常好的近似。

```
surfacearea.ipynb (用于生成图 3.18)

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import dblquad

def integrand(u,v):
    return np.sqrt(4-3*(1-u**2)*np.sin(v)**2)

Alist = [0]
hlist = [0]
A, h = 0, 0
dh = 1e-2

while (h<1):
    dA = dblquad(integrand,
                 0, np.pi/2,
                 h, h+dh)
    A += 4*dA[0]
    h += dh
    Alist.append(A)
    hlist.append(h)

Area = Alist[-1]

plt.plot(hlist, Alist, 'r')
plt.plot([0,1],[0, Area], ':b')
plt.xlim(0,1)
plt.xlabel('Height $h$')
plt.xticks(np.arange(0,1.1,0.1))
plt.ylim(0,11)
plt.ylabel('Surface area of ellipsoidal strip')
plt.yticks(np.arange(0,11,1))
plt.legend(['Surface area', f'{Area:.4f}$h$'])
plt.grid('on')
plt.show()
```

### 3.8 曲面的法线与梯度算子

> 考虑由方程给出的曲面
> $$z = F(x, y) = x + 2 \sin(x + y).$$
> a) 绘制该曲面及其投影到 $x$-$y$ 平面上的等高线。
> b) 求该曲面在原点处的单位法向量。

假设 $F$ 和 $G$ 是函数，使得 $F : \mathbb{R}^2 \to \mathbb{R}$ 且 $G : \mathbb{R}^3 \to \mathbb{R}$。这些函数被称为*标量场*。它们中的每一个都将一个数与空间中的每个点相关联，*例如*房间中不同点的温度或压力。

函数 $F : \mathbb{R}^2 \to \mathbb{R}$ 的*梯度*在笛卡尔坐标系中定义为

$$\nabla F(x, y) = \left( \frac{\partial F}{\partial x}, \frac{\partial F}{\partial y} \right).$$

类似地，如果 $G : \mathbb{R}^3 \to \mathbb{R}$，那么

$$\nabla G(x, y, z) = \left( \frac{\partial G}{\partial x}, \frac{\partial G}{\partial y}, \frac{\partial G}{\partial z} \right).$$

符号 $\nabla F$ 读作“grad $F$”；实际上 $\nabla F$ 有时也写作 $\text{grad } F$。

我们可以将 $\nabla$ 视为一个*算子*，并写作

$$\nabla := \left( \frac{\partial}{\partial x}, \frac{\partial}{\partial y}, \frac{\partial}{\partial z} \right). \tag{3.30}$$

$\nabla$ 算子可以被视为多变量函数导数的推广。*梯度算子接受一个标量并给出一个向量。*（注意，在向量微积分的背景下，标量指的是任何一维对象，比如函数 $f(x, y, z)$。）

尽管*梯度*这个名字可能暗示与曲线或曲面的*切线*有关，但 $\nabla F$ 实际上给出一个与曲面 $F = \text{constant}$ *垂直*的向量。让我们更精确地陈述这一点。

**定理 3.2** *考虑函数 $F : \mathbb{R}^2 \to \mathbb{R}$ 和 $G : \mathbb{R}^3 \to \mathbb{R}$。设 $P$ 是坐标为 $(x_0, y_0, z_0)$ 的点。那么，在 $P$ 点，*
a) 向量 $\nabla F(x_0, y_0)$ 垂直于曲线 $F = \text{constant}$。
b) 向量 $\nabla G(x_0, y_0, z_0)$ 垂直于曲面 $G = \text{constant}$。

这个定理在向量微积分中如此重要，值得在下面讨论其证明。

首先考虑陈述 a)。点 $P(x_0, y_0)$ 显然位于曲线 $F(x, y) = F(x_0, y_0)$ 上。假设我们使用变量 $t$ 来参数化这条曲线，使得

$$F(x(t), y(t)) = F(x_0, y_0).$$

我们还假设在 $x(0) = x_0$ 和 $y(0) = y_0$ 处。对上述方程关于 $t$ 求导并使用链式法则，我们得到

$$\frac{\partial F}{\partial x} x'(t) + \frac{\partial F}{\partial y} y'(t) = 0 \tag{3.31}$$

现在让我们在点 $P$ 处计算表达式 (3.31)。回想一下，向量 $\mathbf{t} = (x'(0), y'(0))$ 在点 $P$ 处与曲线相切。那么，方程 3.31 可以表示为点积：

$$\nabla F(x_0, y_0) \cdot \mathbf{t} = 0. \qquad (3.32)$$

换句话说，$\nabla F$ 在点 $P$ 处垂直于曲线 $F = \text{常数}$ 的切线。这就证明了 (a) 部分。

让我们用给定的例子 $F(x, y) = x + 2 \sin(x + y)$ 和点 $P$（原点）来演示这一点。通过点 $P$ 的曲线是 $F(x, y) = 0$，我们可以解出 $y$，得到

$$y = -x - \sin^{-1} \frac{x}{2}.$$

尝试手动绘制这个图形并非极其困难，但值得注意的是，在原点附近（其中 $\sin^{-1} x \approx x$），我们预期通过原点的曲线大致是直线 $y = -3x/2$。

图 3.11 的右侧面板证实了这种行为，其中颜色编码的等高线是对应于 $F(x, y) = \text{常数}$ 的曲线（这些等高线也称为*等值线*）。当常数为零时，等高线大致是直线，并通过原点（显示为红点）。

此外，原点处等高线的法线可以通过计算 $\nabla F$ 来求得：

$$\nabla F(x, y) = (1 + 2 \cos(x + y), 2 \cos(x + y)) \implies \nabla F(0, 0) = (3, 2).$$

这与图中的红色箭头平行，该箭头显示了向量

$$\mathbf{n} = (-3/\sqrt{14}, -2/\sqrt{14}).$$

我们选择绘制这个向量（而不是 $(3, 2)$）的原因是，$\mathbf{n}$ 是图中左侧面板红色向量的投影。因此，Python 在视觉上证明了定理 3.2 的 (a) 部分。

现在让我们考虑定理 3.2 的 (b) 部分。考虑函数 $G : \mathbb{R}^3 \to \mathbb{R}$，定义为

$$G(x, y, z) = z - F(x, y) = z - x - 2 \sin(x + y).$$

方程 $G(x, y, z) = \text{常数}$ 表示一个恒温面（有时称为*等值面*），它只是我们上面看到的等高线的三维推广。

原点位于曲面 $G(x, y, z) = 0$ 上。该曲面特别显示在图 3.11 的左侧面板中。通过与之前相同的证明，我们得到

$$\nabla G(0, 0, 0) \cdot \mathbf{t} = 0,$$

其中 $\mathbf{t}$ 是通过原点的*任何*曲线的切向量。换句话说，$\nabla G(0, 0, 0)$ 垂直于通过原点的曲面上每条曲线的切向量。我们得出结论，在原点处，$\nabla G$ 垂直于曲面 $G = 0$，这正是定理的陈述。

通常的做法是将答案表示为单位向量 $\hat{\mathbf{n}}$（因为只有法线方向是重要的）。

$$\hat{\mathbf{n}} = \left( -\frac{3}{\sqrt{14}}, -\frac{2}{\sqrt{14}}, \frac{1}{\sqrt{14}} \right). \tag{3.33}$$

单位法向量 $\hat{\mathbf{n}}$ 显示为图 3.11 左侧面板中的红色箭头。当投影到 $x$-$y$ 平面时，我们只需忽略 $z$ 分量，因此我们在右侧面板上看到二维向量 $\mathbf{n}$。

生成图 3.11 的代码在 `grad.ipynb` 中给出。左侧面板是交互式的。尝试用鼠标旋转图形，以便你看到与右侧面板相同的投影。你还可以从图中看到，$\hat{\mathbf{n}}$ 确实是原点处曲面的法线（记住，只有在绘图代码中将纵横比设置为所有方向相等时，才能看到正交性）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_139_0.png)

图 3.11：*左：* 曲面 $z = x + 2\sin(x + y)$。曲面中间的点是原点。该向量是 $\hat{\mathbf{n}}$（方程 3.33），即原点处曲面的单位法向量。*右：* $x$-$y$ 平面上的等高线。原点和单位法向量的投影也以红色显示。投影法向量 $\mathbf{n}$ 垂直于通过原点的等高线，这与定理 3.2 的预期一致。

#### 讨论

- **方向导数。** 假设 $G(x, y, z)$ 表示房间中坐标为 $(x, y, z)$ 的点的温度。有人可能会问：如果沿给定方向移动，某点 $(x_0, y_0, z_0)$ 的温度变化有多快？

  例如，从 $(x_0, y_0, z_0)$ 出发，如果我们沿曲面 $G = \text{常数}$ 的切平面方向移动，那么温度的变化率为零。

  如果我们用单位向量 $\hat{\mathbf{u}} = (a, b, c)$ 指定移动方向，那么定义沿方向 $\hat{\mathbf{u}}$ 移动的变化率是有意义的，即极限：

  $D_{\hat{\mathbf{u}}}G(x_0, y_0, z_0) := \lim_{h \to 0} \frac{G(x_0 + ha, y_0 + hb, z_0 + hc) - G(x_0, y_0, z_0)}{h}$。

  这个量称为 $G$ 在方向 $\hat{\mathbf{u}}$ 上的*方向导数*。事实证明，梯度算子也可用于计算方向导数。上述极限可以证明等于标量积：

  $D_{\hat{\mathbf{u}}}G(x_0, y_0, z_0) = \nabla G(x_0, y_0, z_0) \cdot \hat{\mathbf{u}}$。

- **最速下降。** 一旦我们知道如何计算给定方向上的温度变化率，我们就可以问，哪个方向的温度变化最快？从前面的方程，利用点积的定义，我们有

  $D_{\hat{\mathbf{u}}}G = |\nabla G| \cos \theta$，

  其中 $\theta \in [0, \pi]$ 是 $\nabla G$ 和 $\hat{\mathbf{u}}$ 之间的夹角。从这个简单的观察，我们可以推断出

  - 当 $\theta = 0$ 时，方向导数最大化，因此当我们沿方向 $\hat{\mathbf{u}} = \nabla G / |\nabla G|$（垂直于曲面 $G = \text{常数}$）行走时，温度上升最快。这称为*最速上升*方向。
  - 类似地，方向 $\hat{\mathbf{u}} = -\nabla G / |\nabla G|$ 使温度下降最快。这称为*最速下降*方向。
  - 当 $\theta = \pi/2$ 时，变化率为零，即沿曲面 $G = \text{常数}$ 的切线方向，这与前面的要点一致。

  最速下降方向对于帮助我们找到多元函数的最小值特别重要，这是物理、工程和数据科学中常见的优化问题。有关如何在 Python 中实现最速下降和其他优化算法的详细信息，请参见 [74, 100]。

- **法向量与计算机图形学。** 光线以由曲面上法向量决定的角度从物体反射。因此，法向量在计算机游戏和电影动画中渲染逼真的 3D 图形方面起着关键作用。在此类应用中，光线路径在场景中的相机和光源之间被追踪，在中间表面反射，其中法线 $\nabla F$ 通过数值确定。这是对高度复杂的*光线追踪*技术的粗略描述。曾经被认为计算成本高昂且耗时的光线追踪，现在可以在家用计算机和游戏机上实时完成。要一窥计算机图形学和游戏背后的迷人数学，请参见 [127, 207]。

## grad.ipynb（用于生成图 3.11）

gridspec 允许我们控制子图的相对大小

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec
%matplotlib
```

定义曲面 $z = F(x, y)$ 的 $F(x, y)$

```python
def F(x, y):
    return x + 2*np.sin(x+y)
```

```python
x = np.linspace(-2,2)
y = np.linspace(-2,2)
X, Y = np.meshgrid(x, y)
Z = F(X, Y)
```

创建一个 $50 \times 50$ 点的方形网格
网格上每个点的 $z$ 坐标

曲面的单位法向量 $\hat{\mathbf{n}}$

```python
N = np.array([-3,-2,1])/np.sqrt(14)
```

```python
fig = plt.figure()
gs = gridspec.GridSpec(1, 2,
    width_ratios=[1.5,1])
```

创建两个并排的图形
左侧图形比默认尺寸更宽

左侧面板（3D 绘图）

```python
ax1 = fig.add_subplot(gs[0],
    projection='3d')
```

相等的纵横比以查看正交性
绘制曲面
调整曲面上的密度或网格线
以黑色显示曲面上的网格线
选择你最喜欢的颜色映射
原点 = 一个红点
以红色绘制单位法向量
（或输入 *N 将 N 解包为 3 个分量）

```python
ax1.set_box_aspect((1,1,1))
ax1.plot_surface(X,Y, Z, alpha=0.7,
    rstride=5, cstride=5,
    edgecolor='k',
    cmap='viridis')
ax1.plot(0,0,0, 'or')
ax1.quiver(0,0,0,N[0],N[1],N[2],
    length=1, color='r')
ax1.set_xlim(-2,2)
ax1.set_ylim(-2,2)
ax1.set_zlim(-2,2)
```

右侧面板
绘制最多 20 条等高线
图例显示为条形（缩小尺寸）
原点 = 一个红点
以红色绘制投影法向量
严格按照指定的尺寸
相等的纵横比以查看正交性

```python
ax2 = fig.add_subplot(gs[1])
p = ax2.contour(X, Y, Z, 20)
fig.colorbar(p, shrink = 0.4)
ax2.plot(0,0, 'or')
ax2.quiver(0,0, N[0],N[1], color='r',
    scale_units='xy', scale=1)
ax2.set_aspect('equal')
ax2.set_title('Projection onto z=0')
```

```python
fig.tight_layout()
plt.show()
```

### 3.9 散度定理与散度算子

考虑立方体：
$$V = \{(x, y, z) \in \mathbb{R}^3 : -1 \le x \le 1, -1 \le y \le 1, -1 \le z \le 1\}.$$
流体从该立方体流出，其通量由向量场
$$\mathbf{F}(x, y, z) = \left(2xz, z + 2\cos y, 2z^3\right)$$
给出，其中 $(x, y, z) \in V$。计算净向外通量。

*向量场*为空间中的每个点分配一个向量。例如，某点的风向或电场可以用向量场来描述。每个点不仅被赋予一个大小（如标量场中那样），还被赋予一个方向。

在这个例子中，我们将研究*散度定理*——向量微积分中最重要的结果之一。它在物理学中有广泛的应用，特别是在流体力学和电磁学中，向量场无处不在。我们下面只给出该定理的概要。一个易于理解的证明，请参见[192]。另见[28]以获得对该定理的良好直观解释。

从一个体积为 $V$ 的封闭容器开始，其中包含流体，流体通过其表面 $S$ 向外流动。在表面上的每个点 $P(x, y, z)$，假设流体速度为 $\mathbf{v}(x, y, z)$，单位为 $\text{m s}^{-1}$，$P$ 点的密度为 $\rho(x, y, z)$，单位为 $\text{kg m}^{-3}$。注意向量 $\mathbf{F} = \rho\mathbf{v}$ 的单位是 $\text{kg m}^{-2} \text{s}^{-1}$，这意味着它量化了流体通过包含点 $P$ 的小面积元的速率。

向量 $\mathbf{F}$ 被称为*通量*。此外，我们可以通过在整个表面 $S$ 上对通量进行积分来计算单位时间内从 $V$ 排出的流体总质量，*即*

$$\text{穿过 } S \text{ 的通量} = \iint_S \mathbf{F} \cdot \hat{\mathbf{n}} \, \mathrm{d}S, \tag{3.34}$$

其中 $\hat{\mathbf{n}}$ 是 $S$ 上每一点的向外单位法向量。

另一方面，考虑 $V$ 内的一个体积元 $\mathrm{d}V = \mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z$。让我们将通量向量写为 $\mathbf{F} = (F_1, F_2, F_3)$。可以证明，流体从该体积元流出的速率由下式给出

$$\left(\frac{\partial F_1}{\partial x} + \frac{\partial F_2}{\partial y} + \frac{\partial F_3}{\partial z}\right) \mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z = \begin{pmatrix} \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \end{pmatrix} \cdot \begin{pmatrix} F_1 \\ F_2 \\ F_3 \end{pmatrix} \mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z = \nabla \cdot \mathbf{F} \, \mathrm{d}V,$$

其中 $\nabla$ 是公式 3.30 中定义的微分算子。因此，单位时间内从整个体积排出的流体总质量可以通过对整个体积进行积分得到：

$$\iiint_V \nabla \cdot \mathbf{F} \, \mathrm{d}V. \tag{3.35}$$

公式 3.34 和 3.35 是用两种方式计算的同一量。因此，我们有以下结论。

**定理 3.3**（散度定理）设 $\mathbf{F}: \mathbb{R}^3 \to \mathbb{R}^3$ 是一个可微向量场。设 $V$ 是 $\mathbb{R}^3$ 中的一个体积，$S$ 是其边界曲面。则

$$\iiint_V \nabla \cdot \mathbf{F} \, dV = \iint_S \mathbf{F} \cdot \hat{\mathbf{n}} \, dS,$$

其中 $\hat{\mathbf{n}}$ 是曲面 $S$ 的向外单位法向量。

该定理的名称指的是*散度算子*（即 'div'），定义为：

$$\text{div } \mathbf{F} := \nabla \cdot \mathbf{F}.$$

注意，散度算子接受一个向量，并给出一个数值，该数值量化了单位体积的局部外流速率。

散度定理由拉格朗日于 1764 年发现，几十年后由高斯以及俄罗斯数学家*米哈伊尔·瓦西里耶维奇·奥斯特罗格拉茨基*（1801–1862）证明。在一些文献中，散度定理被称为高斯定理或高斯-奥斯特罗格拉茨基定理。

现在我们准备解决给定的问题。图 3.12 显示了在立方体 $V$ 中定义的给定向量场的示意图，使用 `quiver` 命令绘制。箭头越长，通量的大小越大（即流速越快）。箭头的尾部位于立方体内的 250 个采样点（使用 `meshgrid` 命令采样）。生成此交互式图形的代码如下。

![](img/3b19ef036102b26c72fe818c2c2f6c91_143_0.png)

图 3.12：向量场 $\mathbf{F}(x, y, z) = (2xz, z + 2\cos y, 2z^3)$ 的示意图。

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib

fig = plt.figure()
ax = plt.axes(projection='3d')

x, y, z = np.meshgrid(np.linspace(-1, 1, 5),
                       np.linspace(-1, 1, 5),
                       np.linspace(-1, 1, 10))

u = 2*x*z
v = z + 2*np.cos(y)
w = 2*z**3

ax.quiver(x, y, z, u, v, w, length=0.2)

plt.show()
```

让我们用两种方法计算净通量（即散度定理的每一侧）。首先，计算左边的三重积分。被积函数是散度

$\nabla \cdot \mathbf{F} = 2z - 2 \sin y + 6z^2$。

立方体内的每个点都有一个散度值（例如，原点的散度为零）。通过观察，我们看到立方体中的最大散度出现在表面 $z = 1$ 沿边缘 $y = -1$ 处，$(\nabla \cdot \mathbf{F})_{\text{max}} = 4 + \sin 1 \approx 9.68$。类似地，最小散度出现在切片 $z = 0$（当平方项消失时）和 $y = 1$ 处，得到 $(\nabla \cdot \mathbf{F})_{\text{min}} = -2 \sin 1 \approx -1.68$。

我们可以使用 Python 来可视化每个 $z = \text{常数}$ 切片上的散度。图 3.13 显示了在 $z = -1, 0, 0.5$ 和 $1$ 处 $\mathbf{F}$ 的散度对应的热图，使用图下方的滑块进行变化。箭头是向量场 $\mathbf{F}$ 投影到每个 $z = \text{常数}$ 平面上的俯视图（这次我们每个切片采样 400 个点以获得良好的流动方向视图）。代码 `div.ipynb` 用于生成此图。

净通量是所有此类切片上散度的总和。我们可以通过执行三重积分来数值计算：

$$\iiint_V \nabla \cdot \mathbf{F} \, dV = \iiint_V (2z - 2 \sin y + 6z^2) \, dx \, dy \, dz$$
$$= \int_{-1}^1 \int_{-1}^1 \int_{-1}^1 (2z - 2 \sin y + 6z^2) \, dz \, dy \, dx$$
$$= 2 \int_{-1}^1 \int_{-1}^1 (2z - 2 \sin y + 6z^2) \, dz \, dy$$
$$= 8 \int_{-1}^1 (z + 3z^2) \, dz$$
$$= 16.$$

接下来计算散度定理右边的面积分。对于我们的例子，$S$ 由立方体的 6 个面组成，其中 $x, y, z = \pm 1$。

让我们从计算穿过面 $z = 1$ 的通量开始。这里的向外法向量是 $\hat{\mathbf{n}} = (0, 0, 1)$，且 $dS = dx \, dy$。因此，穿过该面的通量是

![](img/3b19ef036102b26c72fe818c2c2f6c91_145_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_145_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_145_2.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_145_3.png)

图 3.13：在 $z = -1, 0, 0.5$ 和 $1$ 处 $\mathbf{F}(x, y, z) = (2xz, z + 2\cos y, 2z^3)$ 的散度对应的热图（使用滑块变化）。箭头是向量场 $\mathbf{F}$ 投影到每个 $z = \text{常数}$ 平面上的俯视图。

$$\iint_S \begin{pmatrix} 2xz \\ z + 2\cos y \\ 2z^3 \end{pmatrix} \cdot \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} \, \mathrm{d}S = \int_{-1}^1 \int_{-1}^1 2 \, \mathrm{d}x \, \mathrm{d}y = 8.$$

接下来，对于面 $z = -1$，向外法向量是 $\hat{\mathbf{n}} = (0, 0, -1)$，且 $\mathrm{d}S = \mathrm{d}x \, \mathrm{d}y$。穿过该面的通量也等于 8。

你应该检查立方体剩余的 4 个面，通量积分都得到 0。因此，

$$\begin{aligned} \text{净通量} &= (\text{穿过面 } x = -1 \text{ 的通量}) + (\text{面 } x = 1) \\ &\quad + (\text{面 } y = -1) + (\text{面 } y = 1) \\ &\quad + (\text{面 } z = -1) + (\text{面 } z = 1) \\ &= 16. \end{aligned}$$

因此，散度定理得到验证。

通过检查矢量图（图 3.12）来验证这些通量计算是否有意义是有用的。通过旋转图形来查看是否有箭头穿过 6 个面中的每一个。你应该看到大量向上的箭头穿过 $z = 1$，类似地，许多向下的箭头穿过 $z = -1$。这些是对净通量有贡献的面。在其余每个面上，你应该看到每个箭头都有一个“反向箭头”，它将穿过该面的总通量抵消为零。

#### 讨论

- **微积分基本定理。** 散度定理描述了体积 $V$ 内的某种性质如何等价于其边界曲面 $S$ 上的相关性质。在最简单的情况下，这个思想可以通过一个非常简单的微积分方程来展示：

$$\int_{a}^{b} f'(x) \, \mathrm{d}x = f(b) - f(a).$$

等式左边对区间 $[a, b]$ 内所有点的贡献求和，而右边则包含了两个边界点 $x = a$ 和 $b$ 的贡献。这个方程是*微积分基本定理*的一种形式。这种维度约化现象的另一个例子是*斯托克斯定理*，我们将在下一节讨论。

- **物理学中的散度定理。** 以下是散度定理在物理定律中的一些重要体现。

  - 电磁学理论中的*高斯定律*：

    $$\Phi_E = \frac{Q}{\varepsilon_0},$$

    其中 $\Phi_E$ 是通过曲面 $S$ 的电通量，$Q$ 是体积 $V$ 内包含的总电荷，$\varepsilon_0$ 是真空介电常数（一个常数）。

  - 引力理论中的*泊松方程*：

    $$\nabla^2 \phi = 4\pi G \rho.$$

    其中 $\phi$ 是引力势，$\rho$ 是体积 $V$ 内的密度，$G$ 是牛顿常数。算子 $\nabla^2 = \nabla \cdot \nabla$（梯度的散度）也称为*拉普拉斯算子*（有时写作 $\Delta$）。

  - 流体力学中的*连续性方程*：

    $$\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{v}) = 0,$$

    其中 $\rho$ 是流体密度，$\mathbf{v}$ 是流速，$t$ 是时间。

关于这些重要方程及其与散度定理联系的更多内容，可以在优秀的本科物理教材中找到，例如 [184,220]。

## div.ipynb（用于绘制图 3.11）

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

交互式绘图

```python
x, y = np.meshgrid(np.linspace(-1, 1, 20),
                   np.linspace(-1, 1, 20))
```

在每个恒定 z 切片上创建 400 个网格点
初始切片

```python
z = 0.5
```

u, v 是 F 的 x, y 分量
我们将使用 (u, v) 在每个切片上绘制箭头
散度 F
散度 F 的最大值和最小值的粗略估计
（以便图例显示合理的范围）

```python
u = lambda x, y, z: 2*x*z
v = lambda x, y, z: z + 2*np.cos(y)
div = lambda x, y, z: 2*z - 2*np.sin(y) + 6*z**2
dmax = 10
dmin = -2
```

初始化绘图
为滑块留出空间

```python
fig, ax = plt.subplots()
plt.subplots_adjust(bottom=0.15)
ax.axis([x.min(), x.max(), y.min(), y.max()])
```

此函数在给定 z 处绘制热图

```python
def plotdiv(z):
    D = div(x, y, z)
    U = u(x, y, z)
    V = v(x, y, z)
    ax.clear()
    ax.set_title('Divergence heatmap')
    heat = ax.pcolormesh(x, y, D,
                         vmin=dmin, vmax=dmax,
                         shading='gouraud', cmap='RdBu')
    arrow = ax.quiver(x, y, U, V,
                      units='xy', scale=5)
    return arrow, heat
```

清除画布
散度 F 的热图
gouraud 平滑热图
绘制箭头（F 投影到每个二维切片上）
使用 scale 调整箭头大小

从初始 z 切片的热图开始
在侧面添加图例

```python
arrow, heat = plotdiv(z)
fig.colorbar(heat, ax=ax)
```

z 滑块的尺寸和位置
滑块的范围和分辨率

```python
axz = plt.axes([0.15, 0.05, 0.6, 0.02])
z_slide = Slider(axz, 'z slice', -1, 1,
                 valstep=0.02, valinit=z)
```

如果滑块移动则更新绘图
从滑块获取新的 z 值
重新绘图

```python
def update(val):
    z = z_slide.val
    plotdiv(z)

z_slide.on_changed(update)
plt.show()
```

### 3.10 斯托克斯定理与旋度算子

> 考虑向量场

$$\mathbf{F}(x, y, z) = (xz, yz, xy).$$

计算 $\mathbf{F}$ 在半椭球体表面上的净环量

$$x^2 + y^2 + \left(\frac{z}{a}\right)^2 = 1 \text{ 且 } z \geq 0,$$

其中 $a$ 是一个正常数。

给定一个向量场 $\mathbf{F}(x, y, z)$，曲面 $S$ 上一点 $P(x, y, z)$ 处的*环量*由以下公式给出

$$\text{点环量} = \nabla \times \mathbf{F} \cdot \hat{\mathbf{n}}, \tag{3.36}$$

其中 $\hat{\mathbf{n}}$ 是曲面在点 $P$ 处的单位法向量。算子 $\nabla \times$ 称为向量场的*旋度*，有时写作 $\text{curl}\,\mathbf{F}$。它将一个向量映射为另一个向量。设 $\mathbf{F}(x, y, z) = (F_1, F_2, F_3)$（其中每个分量都是 $x, y, z$ 的函数），则$^1$

$$\nabla \times \mathbf{F} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ F_1 & F_2 & F_3 \end{vmatrix} \tag{3.37}$$

$$= \left( \frac{\partial F_3}{\partial y} - \frac{\partial F_2}{\partial z}, \frac{\partial F_1}{\partial z} - \frac{\partial F_3}{\partial x}, \frac{\partial F_2}{\partial x} - \frac{\partial F_1}{\partial y} \right).$$

点环量在概念上可以这样理解：将 $\mathbf{F}$ 视为流体的速度场。我们希望量化流体在 $P$ 点的旋转。这种“点”旋转可以通过 2 个特性来表征：旋转速度和旋转平面的方向。事实证明，向量 $\nabla \times \mathbf{F}$ 完全捕捉了这些特征。它的长度与旋转速度成正比，其方向垂直于旋转平面。关于这些陈述的数学证明，请参见例如 [174, 189, 192]。

如果 $P$ 也位于一个法向量为 $\hat{\mathbf{n}}$ 的曲面 $S$ 上，我们可以问，流体围绕 $\hat{\mathbf{n}}$ 循环了多少？这个量正是点环量 (3.38)：即 $\text{curl}\,\mathbf{F}$ 在 $\hat{\mathbf{n}}$ 方向上的投影。这个数的符号告诉我们流体在局部围绕 $\hat{\mathbf{n}}$ 旋转的方向。

用右手做一个竖起大拇指的手势，并将拇指对准 $\hat{\mathbf{n}}$ 的方向。如果 $\text{curl}\,\mathbf{F} \cdot \hat{\mathbf{n}}$ 为正，那么流体局部围绕 $\hat{\mathbf{n}}$ 旋转的方向就是你其他手指弯曲的方向。这有时被称为*右手定则*。这也意味着选择 $\hat{\mathbf{n}}$ 的两个可能方向中的哪一个并不重要：局部环流的方向与任一选择都保持一致。

$^1$ 方程 3.37 中矩阵周围的长竖线表示矩阵的*行列式*。如果你此时不熟悉矩阵或行列式，请不要担心。我们将在第 5 章详细讨论矩阵。

现在让我们研究示例中向量场 $\mathbf{F}(x, y, z)$ 的环量。该向量场如图 3.14 所示。流动看起来相当复杂，但尝试绘制这个向量场（上一节给出了模板）并旋转它以查看在 $x$-$y$ 平面上的投影。你会看到向量场径向向外远离 $z$ 轴。还要注意，流动在第一和第三象限向上，在其他象限向下。

![](img/3b19ef036102b26c72fe818c2c2f6c91_149_0.png)

对于这个向量场，我们求旋度：

$$\nabla \times \mathbf{F} = (x - y, x - y, 0).$$

现在，为了找到椭球体的法向量 $\mathbf{\hat{n}}$，让我们利用对称性并转换到柱坐标 $(r, \theta, z)$。半椭球体可以参数化为：

$$\mathbf{S}(r, \theta) = \left(r \cos \theta, r \sin \theta, a\sqrt{1 - r^2}\right),$$

其中 $r \in [0, 1]$ 且 $\theta \in [0, 2\pi]$。

$r$ 和 $\theta$ 方向的切向量族为

$$\frac{\partial \mathbf{S}}{\partial r} = \left(\cos \theta, \sin \theta, -ar/\sqrt{1 - r^2}\right), \quad \frac{\partial \mathbf{S}}{\partial \theta} = (-r \sin \theta, r \cos \theta, 0).$$

叉积给出了椭球体的法向量 $\mathbf{n}$

$$\mathbf{n} = \frac{\partial \mathbf{S}}{\partial r} \times \frac{\partial \mathbf{S}}{\partial \theta} = \left(\frac{ar^2 \cos \theta}{\sqrt{1 - r^2}}, \frac{ar^2 \sin \theta}{\sqrt{1 - r^2}}, r\right).$$

从向量分量可以看出，法向量是向外（且向上）指的。

将 **n** 归一化即得向外的单位法向量 **n̂**。

$$\hat{\mathbf{n}} = \frac{1}{\sqrt{1 + r^2(a^2 - 1)}} \left( ar \cos \theta, \ ar^2 \sin \theta, \ \sqrt{1 - r^2} \right).$$

因此，逐点环量为

$$\nabla \times \mathbf{F} \cdot \hat{\mathbf{n}} = \frac{ar^2 \cos 2\theta}{\sqrt{1 + r^2(a^2 - 1)}}. \tag{3.38}$$

在图 3.15 中，我们绘制了不同 $a$ 值下，投影到 $x$-$y$ 平面上的逐点环量，对应以下曲面：

- $a = 0$ – $x$-$y$ 平面上的单位圆盘
- $a = 0.5$ – 一个*扁*（平）椭球
- $a = 1$ – 单位球
- $a = 2$ – 一个*长*（高）椭球

生成这些圆形热力图（带有 $a$ 的滑块）的代码见 `curl.ipynb`。

![](img/3b19ef036102b26c72fe818c2c2f6c91_150_0.png)

现在让我们对曲面上的所有逐点环量求和。曲面上的*净环量*由下式给出

$$\text{Net circulation} = \iint_S \nabla \times \mathbf{F} \cdot \hat{\mathbf{n}} \ \mathrm{d}S. \tag{3.39}$$

回顾公式 3.24，曲面 $\mathbf{S}(u, v)$ 上的面积元为

$$\mathrm{d}S = \left| \frac{\partial \mathbf{S}}{\partial r} \times \frac{\partial \mathbf{S}}{\partial \theta} \right| \mathrm{d}r \, \mathrm{d}\theta = |\mathbf{n}| \, \mathrm{d}r \, \mathrm{d}\theta.$$

因此，$\hat{\mathbf{n}} \, \mathrm{d}S = \mathbf{n} \, \mathrm{d}r \, \mathrm{d}\theta$。于是，完全用 $r$ 和 $\theta$ 表示的净环量为

$$\iint_S \nabla \times \mathbf{F} \cdot \hat{\mathbf{n}} \, \mathrm{d}S = \int_0^{2\pi} \int_0^1 \frac{ar^3}{\sqrt{1-r^2}} \cos 2\theta \, \mathrm{d}r \, \mathrm{d}\theta = 0. \tag{3.40}$$

曲面上的净环量为零。你可能已经从热力图的角向分布中发现了这一点：我们看到每个具有正逐点环量（红色）的点，都有一个具有相等但负环量（蓝色）的伙伴点。你可以通过沿对角线 $\theta = 45^\circ$ 折叠每个圆形热力图来找到这些伙伴点。

同样有趣的是，当 $a$ 很大时，热力图对 $a$ 变得不敏感。随着椭球变得非常高（$a \to \infty$），热力图模式收敛到 $r \cos 2\theta$。

曲面上的净环量与曲面形状无关这一事实，实际上指向了一个更深层的结果。以下是向量微积分中一个非常重要的结果。

**定理 3.4**（斯托克斯定理）设 $\mathbf{F}(x, y, z)$ 是一个向量场。设 $S$ 是一个具有单位法向量 $\hat{\mathbf{n}}$ 和边界曲线 $C$ 的曲面，其方向由右手定则确定。则，

$$\int_C \mathbf{F} \cdot \mathrm{d}\mathbf{r} = \iint_S \nabla \times \mathbf{F} \cdot \hat{\mathbf{n}} \, \mathrm{d}S. \tag{3.41}$$

与散度定理类似，斯托克斯定理降低了积分的维数，在这种情况下，右边（净环量）的二维积分被简化为左边的一维积分。斯托克斯定理的奇妙之处在于，它对所有具有边界 $C$ 的光滑曲面都成立。如果我们把 $C$ 想象成一个蝴蝶网的网口，那么无论网的形状如何，斯托克斯定理都成立。

形如

$$\int_C \mathbf{F} \cdot \mathrm{d}\mathbf{r}, \tag{3.42}$$

的积分称为*线积分*。如果 $\mathbf{F}$ 表示移动一个物体所受的力，那么线积分表示沿曲线 $C$ 移动物体所消耗的能量（在物理学中，这称为对物体做的*功*）。曲线 $C$ 的遍历方向由右手定则确定。这通常被概括为“$C$ 是正向的”。

要计算线积分，首先用参数 $t$ 对曲线 $C$ 进行参数化，并将积分改写为这个单一变量的积分。假设 $C$ 可以用 $\mathbf{r}(t)$ 参数化，其中 $t \in [a, b]$，则

$$\int_C \mathbf{F} \cdot \mathrm{d}\mathbf{r} = \int_a^b \mathbf{F}(t) \cdot \mathbf{r}'(t) \, \mathrm{d}t. \tag{3.43}$$

注意，由于 $\mathbf{r}'(t)$ 是沿 $C$ 的切向量，线积分数量化了向量场 $\mathbf{F}$ 与 $C$ 方向一致的趋势。

在我们的例子中，我们将单位圆 $C$ 参数化为 $\mathbf{r}(t) = (\cos t, \sin t, 0)$，$t \in [0, 2\pi)$。随着 $t$ 增加，$C$ 被逆时针遍历，这与右手定则一致（法向量都指向上方）。将 $x, y, z$ 替换为 $\mathbf{r}(t)$ 的相应函数，我们得到

$$\int_C \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} \begin{pmatrix} 0 \\ 0 \\ \cos \theta \sin \theta \end{pmatrix} \cdot \begin{pmatrix} -\sin t \\ \cos t \\ 0 \end{pmatrix} \, dt = 0. \qquad (3.44)$$

因此，斯托克斯定理得到验证。

*乔治·斯托克斯*（1819–1903）是一位爱尔兰数学家和物理学家，尤其在流体动力学方面做出了深远贡献。然而，斯托克斯定理并非斯托克斯本人的发现，但由于他习惯于在剑桥大学将其作为考试题目，他的名字因此流传下来。该定理很可能是由*乔治·格林*（1793–1841）首先发现的。

格林是一位杰出的英国数学家，他在30多岁时在诺丁汉的一家图书馆自学数学，近40岁时进入剑桥大学攻读本科。他的名字至今仍广为人知，最著名的是*格林定理*（我们稍后将讨论）和*格林函数*，后者是求解偏微分方程不可或缺的工具。关于格林定理、散度定理和斯托克斯定理的深入历史记述，请参阅 [108]。

**讨论**

- **平面格林定理。** 将斯托克斯定理应用于向量场 $\mathbf{F} = (f(x, y), g(x, y), 0)$，其中 $C$ 是 $x-y$ 平面上的一条正向曲线（因此 $\hat{\mathbf{n}} = (0, 0, 1)$）。这给出

$$\int_C (f \, dx + g \, dy) = \iint_R \left( \frac{\partial g}{\partial x} - \frac{\partial f}{\partial y} \right) \, dx \, dy, \qquad (3.45)$$

其中区域 $R$ 由 $C$ 围成。这个方程称为*平面格林定理*。这里有一个巧妙的应用：选择任何 $f$ 和 $g$，使得右边的被积函数为 1。那么 $R$ 的面积将由二重积分给出，因此可以通过格林定理用一维线积分来计算。这就是*求积仪*背后的原理，当用于描绘一个区域的边界时，它能告诉我们其面积。

- **物理学中的斯托克斯定理。** 以下是斯托克斯定理在物理学中的一些体现。

    - *保守力。* 在力学中，如果一个力 $\mathbf{F}$ 在移动物体从一点到另一点时所做的功与连接两个端点的路径无关，则称该力是*保守的*。如果 $\mathbf{F}$ 是保守的，那么

    $$\nabla \times \mathbf{F} = 0.$$

    - 电磁学中的*法拉第定律*：

    $$\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t},$$

    其中 $\mathbf{E}$ 是由变化的磁场 $\mathbf{B}$ 感应出的电场。

    - 电磁学中的*安培定律*：

    $$\nabla \times \mathbf{B} = \mu_0 \mathbf{J},$$

    其中 $\mu_0$ 是真空磁导率，$\mathbf{J}$ 是产生磁场的电流密度。

    法拉第定律和安培定律是电磁学中*麦克斯韦方程组*的一部分。关于电磁学的优秀入门介绍，请参阅 [83]；关于本科物理学的综述，请参阅 [184, 220]。

- **统一格林定理、斯托克斯定理和散度定理。** 在你的本科高年级课程（或研究生初级课程）的微分几何中，你会惊喜地发现，格林定理、散度定理和斯托克斯定理实际上可以优雅地统一成一个方程。在这个统一的版本中，称为*广义斯托克斯定理*，我们有方程

$$\int_{\Omega} \mathrm{d}\omega = \int_{\partial\Omega} \omega,$$

其中 $\omega$ 是一个*微分形式*，$\mathrm{d}$ 是*外微分*，$\Omega$ 是一个*流形*，$\partial\Omega$ 是其边界。这些术语只是向量微积分概念（如偏导数、曲线和曲面）在高维的推广。要一窥这些高维对象，请参阅关于*流形上的微分几何*的教科书，例如 [42, 67, 148]。

## curl.ipynb（用于生成图 3.15）

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

创建一个 50 × 50 的 (r, θ) 网格点对

```python
r, theta = np.meshgrid(np.linspace(0, 1),
                       np.linspace(0, 2*np.pi))
```

逐点环量 (3.38)
这可以防止当 a = 0 时出现除以零的情况
返回具有正确维度的零值

```python
def circulation(a):
    if (a==0): return 0*r
    else: return a*r**2*np.cos(2*theta)/
               np.sqrt(1+r**2*(a**2-1))
```

我们将并排绘制两个图形
左图 = 3D 曲面
右图 = 圆形热力图

```python
fig = plt.figure(figsize=(6,4))
ax1 = fig.add_subplot(121, projection='3d')
ax2 = fig.add_subplot(122, projection='polar')
```

在曲面上生成样本点
用 (r, θ) 参数化曲面

```python
def data(a):
    Theta = np.linspace(0,2*np.pi)
    R = np.linspace(0, 1)
    rc, tc = np.meshgrid(R, Theta)
    X = rc*np.cos(tc)
    Y = rc*np.sin(tc)
    Z = a*np.sqrt(1-rc**2)
    return X, Y, Z
```

柱坐标

**左图：** 给定 a 的 3D 曲面

```python
def plotsurf(a):
    ax1.clear()
    ax1.set_title('Surface')
    ax1.set_xlim(-1,1)
    ax1.set_ylim(-1,1)
    ax1.set_zlim(0,2)
    X, Y, Z = data(a)
    P1 = ax1.plot_surface(X,Y,Z, cmap ='bone')
    return P1
```

获取坐标
3D 绘图

**右图：** 圆形热力图

```python
def plotcirc(a):
    ax2.clear()
    ax2.set_title('Circulation (projected)')
    ax2.set_xticklabels([])
    ax2.set_yticklabels([])
    C = circulation(a)
    heat = ax2.pcolormesh(theta, r, C,
                          shading = 'gouraud')
    ctf = ax2.contourf(theta, r, C,
                       levels= 50, cmap ='coolwarm',
                       vmin = -1, vmax = 1)
    return heat, ctf
```

创建热力图
创建 ±1 之间的 50 个填充等高线级别。使用此颜色映射，正值=红色，负值=蓝色。

滑块空间
滑块尺寸和位置
滑块范围和分辨率

```python
plt.subplots_adjust(bottom=0.15)
axa = plt.axes([0.16, 0.15, 0.7, 0.02])
a_slide = Slider(axa, 'a', 0, 2,
                 valstep = 0.01, valinit = 0)
```

绘制初始曲面和热力图

```python
plotsurf(0); plotcirc(0)
```

如果滑块移动则更新绘图
从滑块获取新的 a 值
重新绘制

```python
def update(val):
    a = a_slide.val
    plotsurf(a); plotcirc(a)
a_slide.on_changed(update)
plt.show()
```

### 3.11 练习

1.  **（摆线再探）** 推导当点 $P$ 距离单位圆圆心为 $h$ 时摆线的方程。证明其参数方程为

    $$x(t) = t - h \sin t,$$
    $$y(t) = 1 - h \cos t.$$

    通过修改 `cycloid.ipynb`，绘制 $h = 0.8$ 和 $1.2$ 时的摆线。使用初始条件 $(x(0), y(0)) = (0, 1 - h)$。如果 $h \neq 1$，摆线上是否存在尖点？

2.  **（内摆线）** 一个半径 $r < 1$ 的圆在半径为 1、圆心在原点 $O$ 的圆内滚动。小圆的圆心 $C$ 初始位于 $(1 - r, 0)$。设 $\theta$ 为直线 $OC$ 相对于正 $x$ 轴所张的角度。点 $P$ 初始位于 $(1, 0)$，当小圆在单位圆内滚动时，它描绘出一条曲线。设置如图 3.16 所示。

    ![](img/3b19ef036102b26c72fe818c2c2f6c91_155_0.png)

    $P$ 描绘出的曲线具有参数方程：

    $$x(\theta) = (1 - r) \cos \theta + r \cos \left( \frac{1 - r}{r} \theta \right),$$
    $$y(\theta) = (1 - r) \sin \theta - r \sin \left( \frac{1 - r}{r} \theta \right).$$

    这条曲线称为*内摆线*。

    a.  绘制 $r = \frac{1}{2}, \frac{1}{4}, \frac{2}{3}$ 和 $\frac{1}{\sqrt{2}}$ 时的内摆线，并使用滑块控制 $\theta \in [0, 10\pi]$，以显示滚动动作。使用 `cycloid.ipynb`（§3.2）作为模板。
    b.  猜测任意 $r \in \mathbb{R}$ 时内摆线的外观。（也尝试 $r > 0$ 和 $r < 0$。）

3.  **（椭圆周长）** 研究以下半长轴 $a = 1$、半短轴 $b$ 的椭圆周长近似公式的相对误差。使用 `ellipse.ipynb`（§3.3）作为模板。注意相对误差可能为负。

    a.  欧拉近似 (1773)

        $$\pi\sqrt{2(a^2+b^2)}.$$

    b.  拉马努金第二近似 (1914)

        $$\pi(a+b)\left(1+\frac{3h}{10+\sqrt{4-3h}}\right), \text{ 其中 } h=\left(\frac{a-b}{a+b}\right)^2.$$

    c.  帕德近似（有理函数形式的众多变体之一）

        $$\pi(a+b)\left(\frac{64-3h^2}{64-16h}\right).$$

4.  **（阿涅西女巫线）** 考虑由下式给出的*阿涅西女巫线*曲线

    $$y=\frac{1}{1+x^2}.$$

    “女巫”一词是意大利数学家*玛丽亚·盖塔纳·阿涅西*（1718–1799）著作的英文误译结果，她被认为是大学里第一位女性数学教授。

    a.  将曲线参数化为 $\mathbf{r}(t)$ 的形式，其中 $t \in \mathbb{R}$。
    b.  计算其曲率 $\kappa(t)$。
    c.  在定义域 $x \in [-2, 2]$ 上绘制曲线及其曲率。使用 `curvature.ipynb`（§3.4）作为模板。

5.  **（伯努利双纽线）** 本题涉及伯努利双纽线的弧长和曲率——参见 §3.4。

    a.  使用公式 3.11，绘制双纽线弧长函数 $s(t)$ 的图像。
    b.  通过修改 `curvature.ipynb`，绘制双纽线曲率 $\kappa$ 作为弧长 $s$ 的函数的图像。

6.  计算由公式 3.12 给出的曲线的曲率 $\kappa(t)$。将其图像添加到图 3.7。你能想到另一条参数曲线 $\mathbf{r}(t)$，它与这条曲线具有相同的曲率 $\kappa(t)$ 和挠率 $\tau(t)$ 吗？

7.  **（尼尔森螺线）** 考虑由方程 $\mathbf{r}(t) = (\text{Ci}(t), \text{Si}(t))$ 定义的参数曲线，其中 $\text{Ci}(t)$ 和 $\text{Si}(t)$ 是由下式给出的余弦积分和正弦积分

    $$\text{Si}(x) = \int_0^x \frac{\sin t}{t} \, \text{d}t, \quad \text{Ci}(x) = \gamma + \ln x + \int_0^x \frac{\cos t - 1}{t} \, \text{d}t,$$

    （$\gamma$ 是欧拉-马斯刻若尼常数）。
    该曲线被称为*尼尔森螺线*。在 $t \in [0, 100]$ 上绘制它。
    建议：使用 `scipy.special.sici` 计算积分。
    验证（使用公式 3.9）曲率 $\kappa$ 随 $t$ 线性增长。这与你在图中看到的一致吗？

8.  **（维维亚尼曲线）** 考虑球体 $x^2 + y^2 + z^2 = 4$ 与圆柱体 $(x - 1)^2 + y^2 = 1$ 的交线。这条曲线称为*维维亚尼曲线*，以意大利数学家和工程师*文森佐·维维亚尼*（1622–1703）命名，他也是伽利略的学生。维维亚尼曲线可以表示为

    $$\mathbf{r}(t) = \left(1 + \cos t, \sin t, 2 \sin \frac{t}{2}\right), \quad t \in [0, 4\pi].$$

    a.  将其弧长表示为一个积分表达式并进行数值计算。
        建议：将弧长表示为第二类椭圆积分（公式 3.6）并使用 SciPy 的 `special.ellipeinc`。答案 $\approx 15.28$。

    b.  曲线的曲率和挠率为

        $$\kappa(t) = \frac{\sqrt{13 + 3 \cos t}}{(3 + \cos t)^{3/2}}, \quad \tau(t) = \frac{6 \cos \frac{t}{2}}{13 + 3 \cos t}.$$
        你可能想使用公式 3.9 和 3.13 来验证这些结果。
        创建一个交互式绘图，显示曲线、其曲率和挠率。使用滑块同时控制三个图上 $t \in [0, 4\pi]$ 的值，如 `curvature.ipynb` 中所示。

9.  **（密切圆）** 考虑曲线 $\mathbf{r}(t) = (f(t), g(t)) \in \mathbb{R}^2$。在曲线上的点 $P$ 处，$P$ 点的*密切圆*是一个在 $P$ 点与曲线相切的圆，该圆与曲线共享同一条切线。它可以被认为是曲线在 $P$ 点附近的“最佳逼近圆”。
    可以证明密切圆的圆心和半径由下式给出

    $$\text{半径} = \frac{1}{\kappa(t)},$$
    $$\text{圆心} = (x_c(t), y_c(t)),$$
    $$\text{其中 } x_c(t) = f - \frac{((f')^2 + (g')^2)g'}{f'g'' - f''g'}, \quad y_c(t) = g + \frac{((f')^2 + (g')^2)f'}{f'g'' - f''g'}.$$
    设 $\mathbf{r}(t) = (t, t^3 - t)$（一条三次曲线），其中 $t \in [-2, 2]$。创建一个交互式绘图，绘制曲线以及一个可以通过滑块控制的点处的密切圆。[建议：确保在 $\kappa = 0$ 时防止除以零。]

10. **（二次曲面族）** 让我们探索更多的二次曲面。使用 `quadrics.py`（§3.6）作为以下任务的模板。

    a.  考虑由方程给出的曲面族

        $$x^2 + y^2 - z^2 = a,$$
        其中 $-2 \le a \le 2$。分析曲面在各个坐标平面上的投影，并手工绘制 $a = 0$、$a > 0$ 和 $a < 0$ 时的曲面草图。
        修改 `quadrics.py` 以创建一个交互式绘图，其中包含一个控制 $a$ 值的滑块。
        当 $a$ 从负值增加到零再到正值时，你应该看到二次曲面从*双叶双曲面*变为*双锥面*，再变为*单叶双曲面*。

b. 对于由方程
$$z = x^2 + ay^2,$$
给出的曲面族，其中 $-2 \le a \le 2$，重复第 (a) 部分。随着 $a$ 的增大，你应该会看到以下二次曲面：*鞍面*（也称为*双曲抛物面*）、*抛物柱面*和*抛物面*。

11 (*旋转曲面*) 考虑由 $\mathbf{r}(u) = (f(u), 0, g(u))$ 参数化的曲线，其中对于所有参数值 $u$，$f(u) \ge 0$。该曲线位于 $x$-$z$ 平面上。如果该曲线随后绕 $z$ 轴逆时针旋转，可以证明所得曲面可由以下参数化表示：
$$\mathbf{r}(u, v) = (f(u) \cos v, f(u) \sin v, g(u)),$$
其中 $v \in [0, 2\pi]$。该曲面称为*旋转曲面*。

a. 编写一个代码，绘制母线为 $\mathbf{r}(u) = (\cosh u, 0, u)$ 的旋转曲面，其中 $u \in [0, 1]$。在曲面上包含等高线，用两种不同的颜色显示 $u$ 和 $v$ 为常数的曲线。（该曲面称为*悬链面*。）

b. 使用你的代码绘制一些作为旋转曲面的二次曲面。例如，圆锥面、抛物面、单叶和双叶双曲面。

c. 通过将摆线 $\mathbf{r}(u) = (1 - \cos u, 0, u - \sin u)$ 的一个拱（其中 $u \in [0, 2\pi]$）绕 $z$ 轴旋转来绘制旋转曲面（参见 §3.2）。建议：使用 `ax.set_box_aspect((_,_,_))` 来调整纵横比。使用定理 3.1 证明该旋转曲面的面积等于 $64\pi/3$。

12 (*莫比乌斯带*) 著名的*莫比乌斯带*是通过取一条长纸条，将其扭转半圈，然后将其首尾相连形成一个环而制成的。它可以参数化为曲面
$$\mathbf{S}(u, v) = \left(\left(1 - u \sin \frac{v}{2}\right) \cos v, \left(1 - u \sin \frac{v}{2}\right) \sin v, u \cos \frac{v}{2}\right),$$
其中 $u \in [-1/2, 1/2]$ 且 $v \in [0, 2\pi)$。

a. 绘制莫比乌斯带。

b. 解释为什么单位圆 $\mathbf{C}(v) = (\cos v, \sin v, 0)$ 位于带的中心。将单位圆叠加到你的图上。

c. 曲面上点 $P$ 处的*标准单位法向量*定义为向量
$$\hat{\mathbf{n}} = \frac{\mathbf{S}_u \times \mathbf{S}_v}{|\mathbf{S}_u \times \mathbf{S}_v|},$$
在 $P$ 点处计算（其中每个下标表示偏导数）。

i. 证明（手工计算）沿带中心的单位法向量 $\hat{\mathbf{n}}$ 由下式给出：
$$\hat{\mathbf{n}} = \left(\cos \frac{v}{2} \cos v, \cos \frac{v}{2} \sin v, \sin \frac{v}{2}\right).$$
建议：尽快代入 $u = 0$。

ii. 创建一个交互式绘图，使用滑块控制 $v \in [0, 2\pi]$，该滑块控制法向量 $\hat{\mathbf{n}}$ 沿单位圆 $\mathbf{C}$ 的位置。注意法向量在遍历莫比乌斯带时的行为。特别地，你应该会发现当 $v \to 0^+$ 和 $v \to 2\pi^-$ 时，法向量指向相反的方向。

建议：使用 `quiver` 创建表示 $\hat{\mathbf{n}}$ 的箭头。

注意：由于一个指向“外部”的法向量最终可能指向“内部”，因此莫比乌斯带没有明确定义的内部和外部概念——它只有一个面！这样的曲面称为*不可定向*曲面。

13 *(曲面的切平面与法向量)* 使用 `grad.ipynb` (§3.8) 来帮助你回答以下问题。
考虑由方程给出的曲面
$$x^3 + y^2 + z = 1.$$

a. 绘制该曲面及其投影到 $x$-$y$ 平面上的等高线。
b. 使用定理 3.2 证明在点 $P(1, 0, 0)$ 处指向上的单位法向量为 $\hat{\mathbf{n}} = \frac{1}{\sqrt{10}}(3, 0, 1)$。在你的图上显示这个法向量。
c. 证明该曲面在点 $P$ 处的切平面由 $3x + z = 3$ 给出。将切平面与曲面绘制在同一坐标系中。

14 *(环面)* 设 $\mathbf{F}(x, y, z) = (x, 0, 0)$，$S$ 是*环面*的曲面，其参数化为：
$$\mathbf{S}(u, v) = ((2 + \cos u) \cos v, (2 + \cos u) \sin v, \sin u), \quad \text{其中 } u, v \in [0, 2\pi].$$

a. 使用 Python 绘制环面，确保所有方向的纵横比相等。
b. 在你的图上叠加一些 $u$ 和 $v$ 为常数的线。$u$ 和 $v$ 分别度量什么？
c. 环面的体积可以用柱坐标表示为
$$4\pi \int_1^3 r \sqrt{1 - (r - 2)^2} \, \mathrm{d}r.$$
使用 SciPy 的 `quad` 计算这个积分。
d. 使用散度定理（定理 3.3）证明环面的体积与 (c) 部分的结果一致。

15 *(斯托克斯定理)* 使用 `curl.ipynb` 来帮助你解决这个问题。
考虑向量场 $\mathbf{F}(x, y, z) = (y^2, x^2, z)$ 和由以下参数化的曲面 $S$
$$\mathbf{S}(r, \theta) = (r \cos \theta, r \sin \theta, 2 - r \sin \theta),$$
其中 $r \in [0, 1]$ 且 $\theta \in [0, 2\pi]$。我们可以将曲面 $S$ 视为平面 $y + z = 2$ 与单位圆柱 $x^2 + y^2 = 1$ 的交集。

a. 使用 Python 绘制该曲面。
b. 证明斯托克斯定理（定理 3.4）的两边都等于零。
c. 证明曲面上的局部环量为
$$\nabla \times F \cdot \hat{\mathbf{n}} = \sqrt{2} r (\cos \theta - \sin \theta).$$
绘制投影到 $x$-$y$ 平面上单位圆上的逐点环量热图。该模式是否与 (b) 部分的结果一致？

# 第四章

# 微分方程与动力系统

![](img/3b19ef036102b26c72fe818c2c2f6c91_160_0.png)

图 4.1：*莱昂哈德·欧拉* (1707–1783)，这位瑞士数学家被许多人认为是有史以来最伟大的数学家之一。到 1771 年，他已完全失明，但仍继续创作了大量革命性的数学著作。本章将讨论用于数值求解微分方程的*欧拉方法*（图片来源：[137]）。

现实世界现象的数学建模通常需要理解一个系统如何随时间演变。如果变化随时间连续发生，则可以使用*微分方程*来建模该系统。如果变化发生在离散的时间步长中，则可以使用*递推关系*来建模该系统。本章展示了如何使用 Python 求解微分方程和递推关系，并帮助我们可视化它们的解。

在此过程中，我们将展示如何将一个物理系统更抽象地建模为*动力系统*。在这种方法中，系统的演化被表示为抽象*相空间*中的一条轨迹，其坐标是系统的可能状态。更多关于此的内容在 §4.6。要了解更多关于动力系统的知识，包括*混沌*和*分形*的概念（我们将在本章中涉及），请参阅 [6, 96, 197]，它们为这个迷人的主题提供了优秀的数学入门。另请参阅 [135]，它提供了一个非常易读的、以 Python 为主导的动力系统之旅。

让我们概述一下本章将要研究的主题。

### 4.1 基本概念：常微分方程、偏微分方程和递推关系

#### 常微分方程

常微分方程 (ODE) 是包含导数的方程。常微分方程出现在应用数学的几乎所有领域。在学校里，一些学生可能学过如何求解简单的常微分方程，例如

$$\frac{dy}{dt} = t + \frac{2y}{t+1} \quad (4.1)$$
$$\frac{d^2y}{dt^2} = \sin t \quad (4.2)$$

方程 4.1 称为一阶常微分方程，而方程 4.2 是二阶常微分方程（阶数是方程中的最高阶导数）。各种数值求解这些方程的方法将在 §4.3 和 4.4 中讨论。

重要的是要注意，实际应用中的常微分方程通常带有一些给定的初始条件。例如，对于常微分方程 (4.1)，可以规定当 $t=0$ 时 $y=0$。这样的初始条件对于数值求解常微分方程是必需的。这就是为什么从技术上讲，更准确的说法是我们在寻找*初值问题* (IVP) 的解，而不是“常微分方程的解”。值得记住的是，不同的初始条件可能导致非常不同的解（或者根本没有解）。

现实世界系统中出现的初值问题通常无法手工求解（或者手工求解过于繁琐），我们别无选择，只能用数值方法来处理它们。因此，我们必须知道 Python 如何帮助我们求解初值问题。

顺便说一句，在大学里，重点并不总是获得初值问题的解，而是证明解是否存在，如果存在，是否唯一。更多关于此的内容在 §4.3。

希望更深入地研究常微分方程数学的读者可能想看看入门教材，例如 [97, 175]。更高级的常微分方程分析可以在 [45, 96] 中找到。关于常微分方程如何在现实世界建模中使用的概述，请参阅 [1]。关于数值求解常微分方程的强烈关注，请参阅 [13, 36]。最后，关于常微分方程及其解的经典汇编，请参阅 [168]。

#### 偏微分方程

偏微分方程 (PDE) 是包含偏导数的方程。

这是一个偏微分方程的例子。设 $y(x, t)$ 是 $x$ 和 $t$ 的函数，其中 $x$ 定义在域 $[0, 1]$ 上，$t \ge 0$。$x$ 和 $t$ 都是自变量。偏微分方程：
$$\frac{\partial y}{\partial t} = \frac{\partial^2 y}{\partial x^2} \quad (4.3)$$
称为一维*热方程*（或*扩散方程*）。

另一个例子。设 $u(x, y, t)$ 是 $x$、$y$ 和 $t$ 的函数，其中 $x, y \in [0, 1]$ 且 $t \ge 0$。偏微分方程：

## 4.1 基本概念：常微分方程、偏微分方程与递推关系

$$\frac{\partial^2 u}{\partial t^2} = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}$$

(4.4)

被称为二维*波动方程*。这两个偏微分方程将在§4.9和4.10中进行数值求解。

正如常微分方程需要初始条件才能进行数值求解一样，偏微分方程也需要额外的数据。例如，在热传导方程(4.3)中，求解$y(x, t)$所需的数据可能是

$$y(x, 0) = f(x),$$

其中$f$是某个函数。这就是*初始条件*。此外，我们可能还已知

$$y(0, t) = 0, \quad y(1, t) = 1.$$

这些被称为*边界条件*，因为它们规定了在所有时刻，解在定义域$[0, 1]$边界上的值。因此，当我们说“求解一个偏微分方程”时，我们实际上是指在给定某些初始条件和边界条件的情况下，寻找该偏微分方程的解。

与常微分方程一样，偏微分方程也广泛存在于应用数学的许多领域。在现实世界的应用中，能够手工求解偏微分方程的情况非常罕见（例如，最简单的天气预报模型就使用了5-7个耦合的偏微分方程）。因此，数值方法在求解它们时是不可或缺的。

在大学里，偏微分方程通常只在本科高年级（或研究生初期）作为一个独立的主题进行学习。然而，对于本科低年级学生来说，完全有可能掌握手工求解（使用“分离变量”技巧）和数值求解（使用“有限差分”方法）偏微分方程的能力。这些方法是§4.9和4.10的重点。

若想更深入地了解偏微分方程的世界，请参阅[60, 196]等经典入门教材。关于偏微分方程数值解的优秀入门介绍，请参阅[124]。

#### 递推关系

*递推关系*（有时也称为*差分方程*）是一个方程，它用序列的前几项来表示第$n$项。例如，方程

$$x_{n+1} = x_n + x_{n-1},$$

就是一个递推关系，它告诉我们如何根据两个初始项$x_n$和$x_{n-1}$生成一个新项$x_{n+1}$。假设初始项$x_0 = x_1 = 1$，这个递推关系就生成了著名的*斐波那契数列*。

另一个著名的递推关系是关于复数序列$z_n$的：

$$z_{n+1} = z_n^2 + c, \quad z_0 = 0,$$

其中$c \in \mathbb{C}$。这个序列产生了著名的*曼德博集合*，我们将在§4.8中看到。

递推关系可用于模拟广泛的离散时间系统，从生物学和经济学中的现实世界应用，到数论和组合数学中的理论应用。关于递推关系及其应用的优秀入门介绍，请参阅[58, 147, 180]。

### 4.2 Matplotlib动画基础

在Python可视化方面，本章我们将不再使用滑块，而是介绍使用Matplotlib的动画函数来可视化时间相关系统的“实时”演化。结果是一个视频动画，可以保存为mpeg文件或其他合适的格式。

Matplotlib通过将大量图表拼接在一起并逐帧回放来实现这一点。不耐烦的读者可以跳到§4.4中的第一个动画，我们在那里详细解释了如何制作一个简单的摆动摆动画。本章最后以一个更高级的振动膜3D动画（§4.10）结束。

### 4.3 常微分方程 I – 一阶常微分方程

> 在定义域$[0, 3]$上绘制$y(t)$，已知$y$满足以下每个微分方程。
> a) $\frac{dy}{dt} = -y, \quad y(0) = 2,$
> b) $\frac{dy}{dt} - \left(\frac{2}{t+1}\right)y = t, \quad y(0) = 0,$
> c) $\frac{dy}{dt} = y(1-y), \quad y(0) = 1/2.$

让我们从求解一阶常微分方程开始，即在给定初值问题（IVP）的情况下求解$y$作为$t$的函数：

$$\frac{dy}{dt} = f(t, y(t)), \quad y(t_0) = y_0. \tag{4.5}$$

其中$t$在某个指定的区间$[a, b]$内。高阶常微分方程可以转化为一阶常微分方程组，我们将在下一节中展示。

本例中的所有3个常微分方程都可以用许多学生在学校可能学过的简单技巧精确求解，但无论如何，让我们一起回顾这些技巧。

a) $\frac{dy}{dt} = -y$。这可以通过将常微分方程“颠倒”过来并对$y$积分来求解。

$$\frac{dt}{dy} = -\frac{1}{y} \implies t = -\ln y + C.$$

利用初始条件$t=0$时$y=2$，我们求得$C = \ln 2$，得到精确解

$$y = 2e^{-t}. \tag{4.6}$$

b) $\frac{dy}{dt} - \left(\frac{2}{t+1}\right)y = t$。这可以通过一种称为积分因子的技术来求解，我们在此总结一下。设$F$和$y$是$t$的函数。乘积法则给出$(yF)' = Fy' + F'y$。现在令

$$F(t) = e^{\int P(t) \, \mathrm{d}t}, \tag{4.7}$$

其中我们写积分时不带上下限，表示结果是$t$的函数（忽略积分常数）。注意

$$F'(t) = P(t)F(t).$$

这意味着，如果我们遇到一个形如

$$y' + P(t)y = Q(t), \tag{4.8}$$

的常微分方程，那么将方程乘以公式4.7中定义的函数$F(t)$，我们看到左边可以写成乘积法则的形式：

$$(yF)' = QF.$$

然后可以对$t$积分，并求出$y$的解。公式(4.7)中定义的函数$F(t)$被称为*积分因子*。

本例中的常微分方程属于(4.8)的形式，所以让我们计算积分因子。

$$F(t) = e^{-\int \frac{2}{t+1} \, \mathrm{d}t} = (t+1)^{-2}.$$

将常微分方程乘以这个因子，我们得到

$$\left( \frac{y}{(t+1)^2} \right)' = \frac{t}{(t+1)^2}.$$

现在我们可以对两边关于$t$积分。将右边的分子写成$(t+1)-1$并拆分成两项会有所帮助。然后，积分得到

$$\frac{y}{(t+1)^2} = \ln(t+1) + \frac{1}{t+1} + C.$$

现在利用初始条件$t=0$时$y=0$，求得$C=-1$。因此，我们得到精确解

$$y = (t+1)\left[(t+1)\ln(t+1) - t\right]. \tag{4.9}$$

c) $\frac{\mathrm{d}y}{\mathrm{d}t} = y(1-y)$。这里我们可以重复(a)部分的“颠倒”技巧，或者采用一种非常有用的技术，称为*分离变量法*。这对于求解形如

$$\frac{\mathrm{d}y}{\mathrm{d}t} = Y(y)T(t). \tag{4.10}$$

的常微分方程很有用。我们可以将这个常微分方程改写为

$$\frac{\mathrm{d}y}{Y(y)} = \frac{\mathrm{d}t}{T(t)},$$

（假设$Y$和$T$非零）。在这种形式下，左边只包含$y$，右边只包含$t$（因此称为“分离变量”）。然后我们可以对两边积分：

$$\int \frac{\mathrm{d}y}{Y(y)} = \int \frac{\mathrm{d}t}{T(t)},$$

得到一个关于$y$和$t$的表达式。

本例中的常微分方程属于(4.10)的形式，其中$Y = y(1-y)$，$T = 1$。使用分离变量法，我们得到

$$\int \frac{\mathrm{d}y}{y(1-y)} = \int \mathrm{d}t,$$

我们假设$y \neq 0$且$y \neq 1$（我们将在讨论部分重新讨论这一点）。然后，左边可以用部分分式处理：

$$\mathrm{LHS} = \int \left( \frac{1}{y} + \frac{1}{1-y} \right) \mathrm{d}y = \ln \frac{y}{1-y}.$$

因此我们有

$$\frac{y}{1-y} = Ce^t.$$

利用初始条件$y(0) = 1/2$，我们求得$C = 1$。最后，我们解出$y$得到精确解

$$y = \frac{1}{1+e^{-t}}. \tag{4.11}$$

既然我们已经得到了精确解(4.6)、(4.9)和(4.11)，让我们研究3种数值求解常微分方程的方法，即1) *前向欧拉法*，2) *休恩法*和3) *龙格-库塔法*。

#### 前向欧拉（FE）法

前向欧拉法（有时简称为*欧拉法*）通常被认为是求解常微分方程最简单的数值方法。它基于$y(t+h)$的泰勒展开，其中$h$是一个小参数，展开到线性项。

$$\begin{aligned} y(t+h) &\approx y(t) + hy'(t) \\ &= y(t) + hf(t, y(t)), \tag{4.12} \end{aligned}$$

其中$f(t, y(t))$表示常微分方程(4.5)的右边。参数$h$被称为*步长*。它在确定数值解的精度方面起着关键作用，类似于它在第2章数值微分中的作用。选择$h$太大会导致解不准确，但如果$h$太小，代码可能运行时间过长。非常小的$h$甚至可能由于舍入误差而产生极不准确的解，正如我们在§2.2中看到的那样。

常微分方程的数值解通常用步数$i$来表示。例如，前向欧拉法可以写成

$$y_{i+1} = y_i + hf(t_i, y_i), \tag{4.13}$$

其中我们使用简写$y_i$表示$y(t_i)$。这个公式表示：“*第$i+1$步的解由第$i$步的数据决定*。”因此，我们看到常微分方程的数值解是*逐步*计算的，这意味着每一步的不准确度会累积并随着每一步而增长。

#### 休恩法

前向欧拉公式（4.13）与导数的前向差分公式（公式1.9）一样，具有不对称性。就像前向差分公式一样，前向欧拉方法通常不是一般实际应用的首选方法，因为小误差会随着每一步迅速增长。

一种减少不对称效应并提高前向欧拉方法稳定性的方法被称为*改进欧拉法*，或*休恩法*，以德国数学家*卡尔·休恩*（1859–1929）命名。其思想基于对图4.2中红色线段斜率更精确的估计。观察以下几点：

- 解曲线在 $t_i$ 处的斜率为 $f(t_i, y_i)$。
- 根据前向欧拉方法，解曲线在 $t_{i+1}$ 处的斜率为 $f(t_{i+1}, y_{i+1}^{\text{FE}})$，其中
  $$y_{i+1}^{\text{FE}} = y_i + h f(t_i, y_i).$$
- 休恩法指出，图4.2中红色线段的斜率近似等于上述*两个斜率的平均值*，*即*

$$\frac{y_{i+1} - y_i}{h} = \frac{1}{2} \left( f(t_i, y_i) + f(t_{i+1}, y_{i+1}^{\text{FE}}) \right)$$
$$\implies y_{i+1} = y_i + \frac{h}{2} \left( f(t_i, y_i) + f(t_{i+1}, y_{i+1}^{\text{FE}}) \right). \tag{4.14}$$

可以证明，这个简单的改进使收敛性提高了一个数量级（证明见[182]）。换句话说，休恩法的误差满足：

休恩法：$E(h) \sim h^2$。

你将在练习2中验证这一点。

图4.4展示了使用休恩法求解常微分方程（b）的结果。为了说明问题，我们特意选择了一个相当不切实际的步长 $h = 0.1$ 来求解该方程，结果表明，即使在这个步长下，数值解在该定义域内（至少在视觉上）仍然与精确解吻合良好。

要在Python中实现休恩法，只需将代码 `odesolver.ipynb` 中标注为 [*** 前向欧拉方法] 的那一行替换为图4.4所示的代码片段。

![](img/3b19ef036102b26c72fe818c2c2f6c91_169_0.png)

图4.4：使用休恩法（4.14）求解 $y' - 2y/(t + 1) = t$，初始条件 $y(0) = 0$ 的结果。即使使用 $h = 0.1$，数值解（实线）和精确解（虚线）在该定义域内也显示出良好的一致性。右侧的代码片段替换了 `odesolver.ipynb` 中标注为 [*** 前向欧拉方法] 的那一行。

#### 四阶龙格-库塔（RK4）法

求解常微分方程最广泛使用的方法之一是四阶*龙格-库塔法*（RK4），以两位德国科学家命名：数学物理学家*卡尔·龙格*（1856–1927）和数学家*马丁·库塔*（1867–1944）。以下是求解 $y' = f(x, y)$ 的RK4公式：

$$y_{n+1} = y_n + \frac{h}{6}(s_1 + 2s_2 + 2s_3 + s_4) \quad (4.15)$$
其中
$$s_1 = f(x_n, y_n)$$
$$s_2 = f\left(x_n + \frac{h}{2}, y_n + \frac{h}{2}s_1\right)$$
$$s_3 = f\left(x_n + \frac{h}{2}, y_n + \frac{h}{2}s_2\right)$$
$$s_4 = f(x_n + h, y_n + hs_3).$$

上述公式是通过对图4.2中红色直线的梯度进行更精确的估计推导出来的，该估计是四个类似前向欧拉的斜率 $s_1, s_2, s_3, s_4$ 的加权平均，这些斜率分别对应于在 $t = t_i, t_{i+1}$ 和中点 $t_i + h/2$ 处绘制的直线。有关易于理解的推导过程，请参阅[13, 36]。RK4方法的误差 $E(h)$ 满足

龙格-库塔法：$E(h) \sim h^4$。

四阶的缩放特性是RK4通常被视为在无需过多编码工作量的情况下精确求解常微分方程的首选数值方法的原因。

图4.5展示了使用RK4方法求解常微分方程（c）的结果。我们再次选择了一个不切实际的大步长 $h = 0.1$，但我们可以看到，数值解和精确解在该定义域内几乎在视觉上无法区分。

要在Python中实现RK4方法，只需将代码 `odesolver.ipynb` 中标注为 [*** 前向欧拉方法] 的那一行替换为图4.5所示的代码片段。

![](img/3b19ef036102b26c72fe818c2c2f6c91_170_0.png)

```python
# RK4 method
s1 = f(t[i], y[i])
s2 = f(t[i]+h/2, y[i]+h*s1/2)
s3 = f(t[i]+h/2, y[i]+h*s2/2)
s4 = f(t[i]+h, y[i]+h*s3)
y[i+1]= y[i]+h/6*(
    s1+2*(s2+s3)+s4)
```

图4.5：使用RK4方法（4.15）求解 $y' = y(1 - y)$，初始条件 $y(0) = 1/2$ 的结果，步长 $h = 0.1$。数值解（实线）和精确解（虚线）在该定义域内显示出极好的一致性。右侧的代码片段替换了 `odesolver.ipynb` 中标注为 [*** 前向欧拉方法] 的那一行。

#### 讨论

- **解的存在性与唯一性。** 在数值求解初值问题之前，更合乎逻辑的做法是首先问：解是否存在？如果存在，解是否唯一？还是我们期望求解器给出众多解中的一个？下面是一个定理，它列出了初值问题存在唯一解的条件。

**定理 4.1** *考虑初值问题*
$$y' = f(t, y(t)), \quad y(t_0) = y_0 \tag{4.16}$$
*其中 $f : [t_0, t_1] \times \mathbb{R} \to \mathbb{R}$。如果 $f$ 关于 $t$ 连续，并且满足*
$$|f(t, y_1) - f(t, y_2)| \leq A|y_1 - y_2|, \tag{4.17}$$
*其中 $A > 0$ 是一个固定常数，且对于定义域内所有点对 $(t, y_1), (t, y_2)$ 都成立，则该初值问题有唯一解。*

有关证明（实际上依赖于下一个要点中的观察），请参阅[36, 45]。上述是常微分方程理论中一个称为*皮卡-林德勒夫定理*的基本定理的一种变体，以法国数学家*埃米尔·皮卡*命名。(1856–1941) 和芬兰数学家 *恩斯特·林德勒夫* (1870–1946)，他们都在广泛的数学领域做出了贡献。

-   **初值问题作为积分方程。** 微积分基本定理给出了初值问题与积分方程之间的以下等价关系：

$$y'(t) = f(t, y(t)), \quad y(t_0) = y_0 \iff y(t) = y(t_0) + \int_{t_0}^t f(s, y(s)) \, \mathrm{d}s.$$

这种等价性表明，求解常微分方程的数值方法与数值积分之间也存在联系。实际上，我们可以将 $y(t)$ 视为曲线 $f(t, y(t))$ 下的面积，因此 $y(t) - y(t_0)$ 就是曲线 $f$ 在区间 $[t_0, t]$ 下的面积。从这个意义上说，本节介绍的数值格式可以看作是以下形式：

$$y_{i+1} = y_i + \text{曲线 } f \text{ 在条带 } [t_i, t_{i+1}] \text{ 下的面积}.$$

例如，在前向欧拉公式 (4.13) 中，条带的面积是 $hf(t_i, y_i)$，我们将其识别为宽度为 $h$、高度由左端点 $t = t_i$ 处的函数值给出的矩形面积。换句话说，前向欧拉方法等价于将曲线下的面积估计为矩形条带之和。类似地，我们可以从 (4.14) 推断出，休恩公式等价于使用梯形条带来估计曲线下的面积。

-   **$n$ 阶龙格-库塔法。** RK4 方法是无穷多个龙格-库塔方法家族中的一员，这些方法可以通过迭代细化以实现任意高阶收敛（代价是计算量增加）。事实证明，前向欧拉和休恩方法可以归入 RK 家族（它们分别是 RK1 和 RK2）。这类似于迭代龙贝格积分法包含了梯形法则和辛普森法则，如 §2.7 所述。

-   **SciPy 的 solve_ivp。** SciPy 有一个内置的常微分方程求解器 `scipy.integrate.solve_ivp`。例如，以下简短代码求解了常微分方程 (c) 并在区间 $[0, 3]$ 上绘制了结果。为清晰起见，`solve_ivp` 例程的参数名称已明确显示。

```python
#### 使用 SciPy 求解初值问题
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def f(t, y):
    return y*(1-y)

T = np.linspace(0,3)
sol = solve_ivp(f, t_span = [0, 3], y0 = [0.5], t_eval = T)

plt.plot(sol.t, sol.y[0])
plt.show()
```

请注意代码中的以下几点：

-   参数 `t_eval` 指定了应计算数值解的点。如果没有此参数，求解器只会选择少数几个点进行计算。
-   定义函数 `f` 时，求解器 `solve_ivp` 要求参数的顺序必须是 `f(t, y)`。
-   默认情况下，求解器使用一种五阶龙格-库塔方法的变体（称为 ‘RK45’）。有关此方法和其他可用方法的详细信息，请参阅 SciPy 关于 `solve_ivp` 的文档¹

¹ https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html

### 4.4 常微分方程 II – 单摆

> 单摆由一个质量为 $m$ 的摆锤组成，摆锤连接在长度为 $\ell$ 的绷紧绳子的末端。单摆围绕支点 $(0, 0)$ 在 $(x, y)$ 平面内无摩擦地摆动，在时间 $t$ 与竖直方向成 $\theta(t)$ 角。$\theta$ 的运动方程为

$$\theta'' = -\frac{g}{\ell} \sin \theta, \quad (4.18)$$

其中 $g$ 是重力加速度 ($9.8 \text{ m/s}^2$)。
假设单摆从静止开始，$\theta(0) = \pi/4$，且 $\ell = 1\text{m}$。绘制从 $t = 0$ 到 $10\text{s}$ 的 $\theta(t)$ 图。

这是一个经典应用，展示了如何使用简单的常微分方程来描述物理系统。常微分方程 (4.18) 可以从牛顿著名的第二定律 $F = ma$ 推导出来（推导过程参见例如 [17]）。
不幸的是，即使在这种相对简单的形式下，该常微分方程的精确解也涉及椭圆积分（参见 [23]）。然而，如果单摆摆动的角度足够小，使得 $\sin \theta \approx \theta$，那么该常微分方程可以近似为：

$$\theta'' = -\omega^2 \theta, \quad \text{其中 } \omega = \sqrt{g/\ell}. \quad (4.19)$$

这个二阶常微分方程可以使用 *辅助方程* 法手工求解，我们将在下面简要总结。证明过程参见 [97, 175]。
考虑二阶常微分方程

$$ay''(t) + by'(t) + cy(t) = 0,$$

其中 $a, b, c$ 是常数系数，且 $a \neq 0$。我们将其与一个二次方程（辅助方程）联系起来：

$$am^2 + bm + c = 0.$$

求解这个二次方程得到两个解

$$m_1, m_2 = \frac{-b \pm \sqrt{\Delta}}{2a}, \quad \Delta = b^2 - 4ac.$$

那么常微分方程的解由下式给出

$$y(t) = \begin{cases} Ae^{m_1 t} + Be^{m_2 t}, & \text{如果 } m_1, m_2 \text{ 是实数且不相等}, \\ e^{m_1 t}(A + Bt), & \text{如果 } m_1 = m_2, \\ e^{\alpha t}(A \cos \beta t + B \sin \beta t), & \text{如果 } m_1, m_2 = \alpha \pm i\beta \ (\beta \neq 0). \end{cases}$$

注意解中有两个常数 ($A, B$)，它们可以由两个初始条件确定。上述等价于以下另一种形式。

$$y(t) = \begin{cases} e^{-bt/2a} \left(A \cosh(t\sqrt{\Delta}/2a) + B \sinh(t\sqrt{\Delta}/2a)\right), & \text{如果 } \Delta > 0, \\ e^{-bt/2a}(A + Bt), & \text{如果 } \Delta = 0, \\ e^{-bt/2a} \left(A \cos(t\sqrt{|\Delta|}/2a) + B \sin(t\sqrt{|\Delta|}/2a)\right), & \text{如果 } \Delta < 0. \end{cases}$$

回到常微分方程 (4.19)，辅助方程是 $m^2 = -\omega^2$，其中 $\Delta = -4\omega^2$，对应于第三种情况。因此，$\theta(t) = A \cos \omega t + B \sin \omega t$。最后，代入初始条件得到 $A = \pi/4$ 和 $B = 0$。于是我们得到近似解：

$$\theta(t) = \frac{\pi}{4} \cos \omega t. \tag{4.20}$$

由此产生的周期运动是 *简谐运动* (SHM) 的一个例子，当恢复力的大小与物体的位移成正比时，就会发生简谐运动。

回想一下，我们的近似是基于小角度近似 $\sin \theta \approx \theta$。但我们也知道，给定的单摆摆动角度可达 $\theta = \pi/4 \approx 0.785$，而 $\sin \theta = 1/\sqrt{2} = 0.707$。因此，我们应该记住，我们的小角度解不会是真实解的极好近似。另一方面，它也不会与真实解偏离得太远。我们接下来研究这一点。

#### 数值解：求解一阶常微分方程组

为了数值求解原始的二阶常微分方程 (4.18)，我们首先将其转换为两个一阶常微分方程组成的系统。令 $Y_0 = \theta$ 和 $Y_1 = \theta' = Y_0'$。我们看到 (4.18) 等价于 $Y_1' = -\omega^2 Y_0$。换句话说，我们将一个二阶常微分方程转换成了两个一阶常微分方程组成的系统：

$$\begin{aligned} Y_0' &= Y_1, \\ Y_1' &= -\omega^2 Y_0, \end{aligned} \tag{4.21}$$
初始条件为 $Y_0(0) = \pi/4$ 和 $Y_1(0) = 0$。

令 $\mathbf{Y} = \begin{pmatrix} Y_0 \\ Y_1 \end{pmatrix}$。我们可以将上述系统写成矩阵形式：

$$\mathbf{Y}' = \begin{pmatrix} 0 & 1 \\ -\omega^2 & 0 \end{pmatrix} \mathbf{Y}, \quad \text{其中} \quad \mathbf{Y}(0) = \begin{pmatrix} \pi/4 \\ 0 \end{pmatrix}. \tag{4.22}$$

由于上述形式是初值问题，因此可以用上一节描述的方法求解。唯一的区别是在 `for` 循环的每一步中，需要更新两个数组。该初值问题也可以使用 SciPy 的 `solve_ivp` 求解，语法与之前展示的相同，只是导数现在返回一个包含 2 个元素的数组。代码 `pendulum.ipynb` 展示了如何实现这一点（更多关于此代码的内容见下文）。

你可以看到，如果给定一个 $N$ 阶常微分方程，我们同样可以将其转换为 $N$ 个一阶常微分方程组成的系统，并将其重新表述为一个初值问题，其中变量是一个包含 $N$ 个元素的数组。

#### 单摆动画

让我们将数值解 $\theta(t)$ 可视化为单摆的动画。这在代码 `pendulum.ipynb` 中使用 `matplotlib.animation` 完成。动画代码的思路如下。

1.  我们求解一次初值问题（使用 `solve_ivp`），并存储 $t = 0$ 到 $10\text{s}$ 之间大量时间步的解。
2.  对于每个解，我们绘制一条与竖直方向成 $\theta$ 角的直线段（代表绷紧的绳子），两端各有一个点。原点处的点代表支点，另一个点代表摆动的摆锤。
3.  使用 `FuncAnimation` 将这些图（*帧*）拼接起来，生成视频动画。

代码注释详细解释了如何实现这一点。图 4.6 显示了动画的截图。

![](img/3b19ef036102b26c72fe818c2c2f6c91_175_0.png)

### 4.4 常微分方程 II – 单摆

```python
# pendulum.ipynb (用于绘制图 4.9)

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from matplotlib.animation import FuncAnimation
%matplotlib

# 增大字体大小
plt.rcParams.update({'font.size': 22})

# 重力加速度 (m/s²)
g = 9.8
# 摆长 (m)
l = 1.0
# (与质量无关)
# 导数 (常微分方程 (4.22) 的右端项)
def derivs(t, Y):
    dYdt = np.zeros_like(Y)
    dYdt[0] = Y[1]
    dYdt[1] = -g/l*np.sin(Y[0])
    return dYdt

# 步长 (s)
h = 0.025
# 演化结束时间 (s)
Tmax = 10
# 绘制摆的时间点
T = np.arange(0, Tmax+h, h)

# 初始条件数组 [θ(0), θ'(0)]
Yinit = [np.pi/4, 0]

#### 使用 SciPy 求解初值问题
sol = solve_ivp(derivs, t_span = [0, Tmax],
                y0= Yinit, t_eval=T)

# θ(t)
theta = sol.y[0]
# 摆锤的 (x, y) 坐标
xbob = l*np.sin(theta)
ybob = -l*np.cos(theta)

fig = plt.figure()
ax = fig.add_subplot(111, xlim=(-1.2, 1.2),
                     ylim=(-1.2, 1.2))
ax.grid('on')

# 输出 1：单摆 (连接两个点的红线)
line, = ax.plot([], [], 'ro-', lw=3)
# 显示时间 (保留 1 位小数)
text = 'time = %.1fs'
# 输出 2：显示已过时间 (秒) 的文本
time = ax.text(-1.1, 0.9, '')

# 第 i 帧的动画
# 支点和摆锤的 x 坐标
def animate_frame(i):
    x_i = [0, xbob[i]]
    # 支点和摆锤的 y 坐标
    y_i = [0, ybob[i]]
    # 更新输出 1
    line.set_data(x_i, y_i)
    # 更新输出 2
    time.set_text(text % (i*h))
    return line, time

# 动画化单摆
ani = FuncAnimation(fig, animate_frame,
                    # 总帧数？
                    frames = len(T),
                    # 帧间延迟 (秒)
                    interval = 10)

plt.show()
```

最后，将数值解与小角度（简谐运动）近似解 (4.4) 进行比较是很有趣的。图 4.7 显示了角度 $\theta$ 随时间的变化。我们看到，振荡周期（完成一次完整振荡所需的时间）实际上随时间略有增加，而小角度振荡周期是一个常数，由下式给出

$$T = \frac{2\pi}{\omega} \approx 2.007\text{s}.$$

你应该尝试改变初始条件，例如使 $\theta(0)$ 更大或更小，或者给它一个初始的踢力 $\theta'(0) < 0$。你应该会看到，$\theta$ 变得越大，数值解与简谐运动近似解之间的偏差就越大。你还应该尝试重现图 4.7（练习 4）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_177_0.png)

图 4.7：常微分方程 (4.18) 的数值解与近似解 (4.4)（简谐运动）的比较。

#### 讨论

- **单摆的变体。** 单摆及其使用常微分方程建模有无穷无尽的变体。例如，一个更现实的单摆可能涉及空气阻力（练习 6）。绳子也可以被弹簧或刚性杆取代。更引人注目的是，可以在一个摆的摆锤上再连接另一个摆，形成双摆，我们将在下一节中研究它。关于单摆及其变体的精彩书籍，请参见 [17]。
- **将动画保存为视频文件。** 要将 `pendulum.ipynb` 中生成的动画保存为视频文件（例如 mp4），请在代码末尾添加以下几行

```python
ani.save('pendulum.mp4')
```

其中 `ani` 是 `FuncAnimation` 类型的对象。你首先需要安装 FFmpeg 软件$^2$。

$^2$ 安装说明请参见 https://www.ffmpeg.org。

### 4.5 常微分方程 III – 双摆

*双摆*由一个摆连接在另一个摆的末端组成，如下图所示。双摆围绕支点 $(0, 0)$ 在 $(x, y)$ 平面内摆动。设 $\ell_1$ 和 $\ell_2$ 分别为上摆和下摆的长度，$\theta_1(t)$ 和 $\theta_2(t)$ 为它们在时间 $t$ 相对于竖直方向的角位移。设 $m_1$ 和 $m_2$ 分别为摆锤的质量。$\theta_1$ 和 $\theta_2$ 的运动方程为

$$\theta_1'' = \frac{1}{\ell_1 F} \left[ g(\sin \theta_2 \cos \Theta - \mu \sin \theta_1) - \left( (\theta_2')^2 \ell_2 + (\theta_1')^2 \ell_1 \cos \Theta \right) \sin \Theta \right], \tag{4.23}$$

$$\theta_2'' = \frac{1}{\ell_2 F} \left[ g\mu(\sin \theta_1 \cos \Theta - \sin \theta_2) + \left( \mu(\theta_1')^2 \ell_1 + (\theta_2')^2 \ell_2 \cos \Theta \right) \sin \Theta \right], \tag{4.24}$$

其中 $\Theta := \theta_1 - \theta_2$, $\mu := 1 + \frac{m_1}{m_2}$, $F := \mu - \cos^2 \Theta$。

其中 $g$ 是重力加速度。假设 $m_1 = m_2 = \ell_1 = \ell_2 = 1$，且双摆从静止开始，初始条件为 $\theta_1(0) = \theta_2(0) = \pi/2$。绘制 $t = 0$ 到 $30\text{s}$ 的 $\theta_1(t)$ 和 $\theta_2(t)$。

![](img/3b19ef036102b26c72fe818c2c2f6c91_178_0.png)

这种修改赋予了单摆惊人的数学丰富性。首先，运动方程显然要复杂得多。可以通过分解力并应用牛顿定律来推导它们，但这会变得相当混乱。相反，更常见的是使用*拉格朗日力学*来推导运动方程，其中能量考虑可以导出运动方程，而无需绘制受力图。拉格朗日力学的入门可以在 [88] 以及优秀的经典力学教科书中找到（例如，[76, 112] 是经典参考文献）。双摆运动方程的完整推导请参见 [17]。

在处理非常复杂的方程时，看看它们是否能简化为更简单设置下的已知结果总是一个好主意。在这种情况下，令 $\theta_1 = \theta_2$ 且 $m_1 = 0$，我们得到单摆的运动方程 (4.18)，这让我们确信这些方程的有效性。

请注意双摆和单摆之间的一个关键概念差异：虽然单摆的运动与摆锤质量无关，但双摆的运动取决于质量比 $m_1/m_2$。

#### 数值解

为了数值求解常微分方程，我们使用与上一节相同的技术：将常微分方程转化为一阶常微分方程组，然后用 `solve_ivp` 求解。在这种情况下，两个二阶常微分方程变成了四个一阶常微分方程。令 $\mathbf{Y}(t) = \begin{pmatrix} Y_0 \\ Y_1 \\ Y_2 \\ Y_3 \end{pmatrix} = \begin{pmatrix} \theta_1 \\ \theta'_1 \\ \theta_2 \\ \theta'_2 \end{pmatrix}$。

运动方程变为：

$$Y'_0 = Y_1,$$
$$Y'_1 = \frac{1}{\ell_1 F} \left[ g(\sin Y_2 \cos \Theta - \mu \sin Y_0) - \left( Y_3^2 \ell_2 + Y_1^2 \ell_1 \cos \Theta \right) \sin \Theta \right],$$
$$Y'_2 = Y_3,$$
$$Y'_3 = \frac{1}{\ell_2 F} \left[ g\mu(\sin Y_0 \cos \Theta - \sin Y_2) + \left( \mu Y_1^2 \ell_1 + Y_3^2 \ell_2 \cos \Theta \right) \sin \Theta \right],$$
其中 $\Theta := Y_0 - Y_2$, $\mu := 1 + \frac{m_1}{m_2}$, $F := \mu - \cos^2 \Theta$，
初始条件为 $\mathbf{Y}(0) = (\pi/2, 0, \pi/2, 0)$。

#### 双摆动画

我们可以遵循单摆动画中概述的步骤，通过修改导数并添加一个位于位置
$$(x, y)_{\text{lower bob}} = (x, y)_{\text{upper bob}} + (\ell_2 \sin \theta_2, -\ell_2 \cos \theta_2)$$
的下摆锤来调整代码。

然而，我们现在为可视化添加另一个特性。显示下摆锤摆动时的轨迹会很有趣。我们将这个轨迹称为下摆锤的*轨迹*。在第 $i$ 帧中，我们希望绘制从第一帧到第 $i$ 帧的运动历史曲线。因此，在每一帧中，有 3 个输出需要显示，即：

- **输出 1：** 双摆（由连接三个点的两条线段表示）。
- **输出 2：** 下摆锤迄今为止的轨迹。
- **输出 3：** 已过时间。

代码 `doublependulum.ipynb` 如下所示。动画的快照如图 4.8 所示。

我们用来动画化轨迹的技术是向动画函数 `animate_frame` 传递两个函数参数，即 1) 下摆锤预先计算好的 $(x, y)$ 坐标（`xbob2`, `ybob2`），以及 2) 轨迹，它在每一帧都会变长。绘制迄今为止轨迹的关键是这一行

```python
trace.set_data(xbob2[:i], ybob2[:i])
```

它使用数组切片在每个新帧中扩展轨迹数据。

你应该尝试修改代码进行实验，以研究改变 $m_1, m_2, \ell_1, \ell_2$ 以及初始条件的效果。同样，值得先验证一下，当初始角度 $\theta_1(0)$ 和 $\theta_2(0)$ 很小且 $\mu$ 很大时，摆的行为确实类似于单摆。这让我们对数值解的有效性有了信心。

一旦你确信代码是有效的，就可以尽情探索各种初始角度和速度如何导致难以预测的、令人着迷的运动。

#### 混沌行为

对于单摆，两个非常微小不同的初始条件会导致后续运动也非常微小地不同。然而，双摆的情况并非如此。初始条件的微小差异可能导致后续演化产生巨大的差异。

这一点在图 4.9 中得到了展示，该图显示了双摆在 3 组非常微小不同的初始条件下的快照，即，

$$(\theta_1, \theta'_1, \theta_2, \theta'_2) = (2 + \varepsilon, 0, 1, 0.1),$$

其中 $\varepsilon = 0$、$10^{-3}$ 和 $10^{-5}$（从左到右）。我们看到，30 秒后最终的摆构型都大不相同，轨迹也是如此。

这种对初始条件的敏感性（所谓的“蝴蝶效应”）是*混沌*的一个标志，我们将在后续章节中进一步探讨。

为了更戏剧性地展示对初始条件的敏感性，我们可以在 $(\theta_1, \theta_2)$ 相空间中绘制双摆的动力学（练习 8）。

**讨论**

- **构建双摆。** 构建一个真实的双摆并研究其动力学是一个理想的本科生研究项目，特别是考虑到高速运动捕捉现在已广泛应用于从游戏到运动科学的各个领域（例如图 4.10）。参见 [187] 了解使用真实实验装置的研究。
- **三摆。** 有一个可爱的动画，展示了 41 个同时释放的三摆，以最丰富多彩和戏剧性的方式展示了对初始条件的极端敏感性$^3$，但要注意三摆的运动方程极其冗长，正如你可能预料的那样。关于具有 $N$ 个摆锤的摆的运动方程的系统研究见 [219]。
- **李雅普诺夫指数。** 我们说过双摆表现出混沌行为，但令人惊讶的是，对于混沌的构成并没有一个普遍接受的定义。我们笼统地说，混沌系统表现出对初始条件的敏感性。为了衡量这种敏感性，我们可以，比如说，取两个具有几乎相同初始条件的系统，比如 $\mathbf{Y}(0)$ 和 $\mathbf{Y}(0) + \Delta(0)$（其中 $|\Delta(0)|$ 很小）。如果差异呈指数增长，*即* $|\Delta(t)| \approx e^{\lambda t}|\Delta(0)|$，其中 $\lambda > 0$，那么该系统被称为混沌的$^4$。例如，对于在 [187] 中构建的物理双摆，测得 $\lambda \approx 7.5$，这与双摆可以表现出混沌行为的预期一致。

$^3$ https://jakevdp.github.io/blog/2017/03/08/triple-pendulum-chaos/

$^4$ 我们对这个定义有点不严谨。实际上，在一个 $n$ 维动力系统中有 $n$ 个 $\lambda$ 值。这里我们指的是最大的 $\lambda$。

指数 $\lambda$ 被称为*李雅普诺夫指数*，以俄罗斯数学家*亚历山大·米哈伊洛维奇·李雅普诺夫*（1857–1918）的名字命名，他今天最令人铭记的是他对动力系统和概率研究的贡献。

![](img/3b19ef036102b26c72fe818c2c2f6c91_181_0.png)

图 4.8：双摆动画在 $t = 0, 2, 10$ 和 $30$s 时的快照，初始条件为 $(\theta_1, \theta'_1, \theta_2, \theta'_2) = (\pi/2, 0, \pi/2, 0)$。

![](img/3b19ef036102b26c72fe818c2c2f6c91_181_1.png)

图 4.9：双摆动画在演化 30s 后的快照，起始条件非常微小地不同，$(\theta_1, \theta'_1, \theta_2, \theta'_2) = (2 + \varepsilon, 0, 1, 0.1)$，其中 $\varepsilon = 0$（左）、$10^{-3}$（中）和 $10^{-5}$（右）。这表明双摆对初始条件敏感，即它表现出*混沌*行为。

## doublependulum.ipynb（用于绘制图 4.9）

代码中有很多这样的内容

```python
import numpy as np
import matplotlib.pyplot as plt
from numpy import sin, cos, pi
from scipy.integrate import solve_ivp
from matplotlib.animation import FuncAnimation
%matplotlib
```

重力加速度 (m/s²)
摆长 $\ell_1, \ell_2$ (m)，质量 $m_1, m_2$ (kg)，以及 $\mu$。

```python
g = 9.8
l1, l2, m1, m2 = 1, 1, 1, 1
mu = 1 + m1/m2
```

导数（常微分方程 (4.25) 的右端项）

```python
def derivs(t, Y):
    dYdt = np.zeros_like(Y)
    Theta = Y[0]-Y[2]
    F = mu - cos(Theta)**2
    C, S = cos(Theta), sin(Theta)
    dYdt[0]= Y[1]
    dYdt[1]= (g*(sin(Y[2])*C-mu*sin(Y[0]))
             -(l2*Y[3]**2+l1*Y[1]**2*C)*S)/(l1*F)
    dYdt[2]= Y[3]
    dYdt[3]= (g*mu*(sin(Y[0])*C-sin(Y[2]))
             +(mu*l1*Y[1]**2+l2*Y[3]**2*C)*S)/(l2*F)
    return dYdt
```

方程 4.23

方程 4.24

步长 (s)
演化结束时间 (s)
绘制摆的时间点
初始条件 $[\theta_1(0), \theta_1'(0), \theta_2(0), \theta_2'(0)]$

```python
h = 0.02
Tmax = 30
T = np.arange(0, Tmax+h, h)
Yinit = [pi/2, 0, pi/2, 0]
```

使用 SciPy 求解初值问题

```python
sol = solve_ivp(derivs, t_span = [0, Tmax],
                y0= Yinit, t_eval=T)
```

$\theta_1(t)$
上摆锤的 (x, y) 坐标

```python
theta1 = sol.y[0]
xbob1 = l1*sin(theta1)
ybob1 = -l1*cos(theta1)
```

$\theta_2(t)$
下摆锤的 (x, y) 坐标
（我们将绘制下摆锤的轨迹）

```python
theta2 = sol.y[2]
xbob2 = xbob1+l2*sin(theta2)
ybob2 = ybob1-l2*cos(theta2)
```

如有必要，调整绘图窗口

```python
fig = plt.figure()
ax = fig.add_subplot(111, xlim=(-2.2, 2.2),
                     ylim=(-2.2, 2.2))
ax.grid('on')
```

**输出 1：** 双摆（红色）
**输出 2：** 下摆锤的轨迹（蓝色）
显示时间，单位为秒（保留 1 位小数）
**输出 3：** 已用时间（秒）
（指定文本位置）

```python
line, = ax.plot([], [], 'ro-', lw = 3)
trace,= ax.plot([], [], 'b-', lw = 1)
text = 'time = %.1fs'
time = ax.text(-2.1, 1.9, '')
```

## 代码在下一页继续

```python
doublependulum.ipynb（续）

第 i 帧中的动画
支点和 2 个摆锤的坐标
更新 **输出 1**
更新 **输出 2**（见文本）
更新 **输出 3**

使摆动画化
传递两个函数参数
总帧数？
帧间延迟（毫秒）

def animate_frame(i, xbob2, ybob2, trace):
    x_i = [0, xbob1[i], xbob2[i]]
    y_i = [0, ybob1[i], ybob2[i]]
    line.set_data(x_i, y_i)
    trace.set_data(xbob2[:i], ybob2[:i])
    time.set_text(text % (i*h))
    return line, trace, time

ani = FuncAnimation(fig, animate_frame,
                    fargs=(xbob2, ybob2, trace),
                    frames = len(T),
                    interval = 10)
plt.show()
```

![](img/3b19ef036102b26c72fe818c2c2f6c91_183_0.png)

图 4.10：赫尔大学（2019 年）一个可工作的双摆。作为本科生研究项目的一部分，使用运动科学实验室的高速运动捕捉相机进行了角度测量。（图片来源：Mark Anguige。）

### 4.6 常微分方程 IV — 洛伦兹方程

> 设 $x, y, z$ 是 $t$ 的函数，其中 $\sigma, r, b$ 是正常数。*洛伦兹方程*是 3 个耦合的常微分方程，由下式给出

$$x' = \sigma(y - x)$$
$$y' = x(r - z) - y$$
$$z' = xy - bz$$

研究在 $\sigma = 10$、$b = 8/3$、$r = 28$ 且初始条件为 $(x, y, z)(0) = (1, 1, 1)$ 时，系统在 $(x, y, z)$ 空间中的轨迹。

*爱德华·洛伦兹*（1917–2008）是一位美国数学家和气象学家，他偶然发现上述方程组（模拟了流体对流）对初始条件具有极端的敏感性。在这个模型中，$x, y, z$ 是流体的随时间变化的属性（关于这些物理属性的详细信息，请参见 [6]）。我们感兴趣的是系统在 $(x, y, z)$ 空间中的轨迹，这是动力系统*相空间*的一个例子。

#### 不动点

虽然在求解这个系统时难以取得解析进展，但我们可以在相空间中寻找*不动点*。

设 $\mathbf{x}(t) = (x(t), y(t), z(t))$。动力系统的不动点是所有导数 $\mathbf{x}'(t)$ 都为零的点。（这与驻点的概念类似。）

不动点告诉我们系统的长期行为。一个不动点可能是一个*吸引子*，系统会向其收敛；也可能是一个*排斥子*，系统倾向于远离它；或者是一个*鞍点*，其行为像吸引子还是排斥子取决于系统的状态。我们在第 5 章讨论特征值时会对此进行更多讨论。引言中提到的所有关于动力系统的教科书都对动力系统的不动点给出了更完整的讨论。

现在，让我们找出洛伦兹系统的不动点在哪里。令 $x' = y' = z' = 0$ 并求解关于 $(x, y, z)$ 的 3 个联立方程，我们得到以下不动点（你应该验证一下）。

- 原点
- （如果 $r > 1$）一对不动点

$$\mathbf{x}^{\pm} = \left( \pm \sqrt{b(r - 1)}, \pm \sqrt{b(r - 1)}, r - 1 \right).$$

特别地，对于给定的参数值 $(\sigma, b, r) = (10, 8/3, 28)$，我们发现不动点位于

$$\mathbf{x}^{\pm} \approx (\pm 8.5, \pm 8.5, 27).$$

洛伦兹本人 [133] 证明了在这种情况下，$\mathbf{x}^{\pm}$ 是轨迹在其中无休止地来回弹跳的点。

#### 三维动画

让我们通过动画展示洛伦兹方程在 $(x, y, z)$ 空间中的轨迹动态。此处提供的代码 `lorenz.ipynb` 生成了一个轨迹动画，起始点为 $(x, y, z) = (1, 1, 1)$，时间范围为 $0 \le t \le 60$。

绘制轨迹的技术值得探讨。这与绘制双摆轨迹类似，但有一个关键区别：我们使用命令

```
traj.set_data_3d(data[0:3, :i])
```

来更新迄今为止轨迹的 $x, y, z$ 坐标（快速提醒：数组切片 `0:3` 不包括索引 3，因此给出 3 行数据）。

动画显示，轨迹确实围绕两个不动点 $\mathbf{x}^\pm$ 之一盘旋，但以看似随机的方式在它们之间切换。长时间后，轨迹描绘出一个类似蝴蝶翅膀的三维结构。这种结构被称为*奇异吸引子*。奇异吸引子的几何结构将在讨论部分进一步阐述。

#### 混沌行为

与双摆类似，洛伦兹方程也表现出混沌行为，*即*对初始条件的敏感性。在图 4.12 中，我们绘制了两条初始条件相差十亿分之一的轨迹的 $x$ 坐标，即

轨迹 A（红色实线）：$(x, y, z) = (1, 1, 1)$，
轨迹 B（蓝色虚线）：$(x, y, z) = (1 + 10^{-9}, 1, 1)$。

我们看到，两条轨迹在 $t \approx 37$ 之前几乎完全相同地演化，之后明显分离成非周期轨道。已知此情况下的李雅普诺夫指数为 $\lambda \approx 0.9$。正如 §4.5 末尾所讨论的，正的 $\lambda$ 表示混沌。

有趣的是，虽然这对 $r = 28$ 成立，但改变 $r$ 的值会揭示一系列迷人的行为，有些是混沌的，有些不是，有些只是暂时混沌。你将在练习 6 中研究这些行为。

> 讨论

- **奇异吸引子的几何结构。** 洛伦兹方程中的奇异吸引子由（来自不同初始条件的）轨迹组成，这些轨迹描绘出两个“蝴蝶翅膀”。描绘奇异吸引子的不同轨迹不能相交（由于 §4.3 中讨论的唯一性定理）。从这个简单的观察可以推断，两个翅膀并不合并（尽管它们看起来如此），因此奇异吸引子不可能是一个单一的曲面，而是洛伦兹本人所说的“一个无限复杂的曲面复合体”[133]。
这种具有无限复杂性的结构被称为*分形*，我们将在 §4.8 中进一步探讨。

- **庞加莱-本迪克松定理。** 能否用 2 个微分方程而不是 3 个来构造奇异吸引子？答案是否定的，这要归功于一个强大的结果，即*庞加莱-本迪克松定理*，它大致指出，二维动力系统中的轨迹要么收敛到不动点，要么收敛到周期轨道。因此，在少于 3 个微分方程的系统中找不到混沌解。该定理更精确的陈述及其证明可在 [6, 96, 197] 中找到。

![](img/3b19ef036102b26c72fe818c2c2f6c91_186_0.png)

图 4.11：洛伦兹方程解在 $(x, y, z)$ 平面中的轨迹快照，时间分别为 $t = 10, 20, 40$ 和 $60$，初始条件为 $(x, y, z)(0) = (1, 1, 1)$，参数值为 $\sigma = 10$, $b = 8/3$, $r = 28$。每个面板中的红点表示轨迹的瞬时坐标。

![](img/3b19ef036102b26c72fe818c2c2f6c91_187_0.png)

图 4.12：两条轨迹的比较，初始条件分别为 $(x, y, z) = (1, 1, 1)$（红色实线）和 $(1 + 10^{-9}, 1, 1)$（蓝色虚线）。仅显示轨迹的 $x$ 坐标。参数选择与图 4.11 相同。在 $t \approx 37$ 时，两条轨迹明显分离成两个不同的非周期轨道。

## lorenz.ipynb（用于绘制图 4.11）

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from matplotlib.animation import FuncAnimation
%matplotlib
```

洛伦兹方程的参数选择

```
sigma = 10
b = 8/3
r = 28
```

导数（洛伦兹系统 (4.26) 的右端项）

```
def derivs(t, X):
    x,y,z = X
    dXdt = np.zeros_like(X)
    dXdt[0] = sigma *(y - x)
    dXdt[1] = x*(r-z) - y
    dXdt[2] = x*y - b*z
    return dXdt
```

步长
演化结束时间
绘制轨迹的时间点
初始条件 [x(0), y(0), z(0)]

```
h = 0.01
Tmax = 60
T = np.arange(0, Tmax+h, h)
Xinit = [1, 1, 1]
```

使用 SciPy 求解初值问题

```
sol = solve_ivp(derivs, t_span=[0, Tmax],
                y0=Xinit, t_eval=T)
```

解 x(t), y(t), z(t)
创建数据数组 - 每列是时间 t 时的 (x, y, z)^T

```
x, y, z = sol.y[0], sol.y[1], sol.y[2]
data = np.array([x, y, z])
```

创建三维图形

```
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d',
    xlim=(-20,20), ylim=(-30,30), zlim=(0,50))
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('z')
```

输出 1：蓝色轨迹
输出 2：当前状态为红点
显示 t 到小数点后 1 位
输出 3：显示当前 t 值的文本

```
traj,= ax.plot([],[],[],'b', lw=0.6)
pnt, = ax.plot([],[],[],'ro', markersize=3)
text = 't = %.1f'
time = ax.text(15,30,60, '')
```

第 i 帧的动画
更新输出 1 的 x, y, z 值
更新输出 2 的 x, y, z 值
更新输出 3（时间）

```
def animate_frame(i, data, traj):
    traj.set_data_3d(data[0:3, :i])
    pnt.set_data_3d(data[0:3, i:i+1])
    time.set_text(text % (i*h))
    return traj, pnt, time
```

动画轨迹演化
传递 2 个函数参数
总帧数？
帧间延迟（毫秒）

```
ani = FuncAnimation(fig, animate_frame,
    fargs=(data, traj),
    frames= len(T),
    interval = 1)

plt.show()
```

### 4.7 逻辑斯谛映射

> *逻辑斯谛映射*由以下关系给出

$$x_{n+1} = f(x_n)$$

其中 $$f(x_n) := r x_n (1 - x_n),$$ (4.28)

这里 $$n \in \mathbb{N}, 0 \le x_n \le 1$$ 且 $$r > 0$$。
研究对于不同的 $$x_0$$ 和 $$r$$ 选择，$$x_n$$ 的长期行为。

我们迄今为止研究的动力系统是随时间 $$t$$ *连续*演化的微分方程。然而，这个例子是一个具有离散时间步的动力系统，时间步由 $$n = 1, 2, 3 \ldots$$ 标记。像 (4.28) 这样的方程被称为*递推关系*或*差分方程*。

这里有一个可以用逻辑斯谛映射建模的物理系统示例：设 $$N$$ 为某个湖泊中每月平均的鱼的数量。设 $$N(n)$$ 为第 $$n$$ 个月（由整数值标记，从 $$n = 0$$ 开始）的鱼的数量。鱼自然繁殖，但由于湖泊资源有限，湖泊能维持的鱼的最大绝对数量为 $$N_{\text{max}}$$，*即*如果任何时候 $$N = N_{\text{max}}$$，食物将完全耗尽，种群因饥饿而减少。

设 $$x_n = N(n)/N_{\text{max}}$$（*即*相对于最大容量的分数种群）。因此 $$x_n$$ 介于 0 和 1 之间。此外，$$x_{n+1}$$（下个月的分数种群）以自然的方式依赖于 $$x_n$$：$$x_{n+1}$$ 随着 $$x_n$$ 的增加而增加（由于繁殖），但当 $$x_n$$ 太接近最大限制时则减少。

![](img/3b19ef036102b26c72fe818c2c2f6c91_189_0.png)

逻辑斯谛映射将这种行为建模为一个单参数二次关系

$$x_{n+1} = r x_n (1 - x_n),$$

其中 $$r$$ 可以被视为种群的增长率。注意限制 $$x_n \in [0, 1]$$ 将 $$r$$ 限制在 0 到 4 之间。左侧的图显示了当 $$r = 1, 2, 3, 4$$（从下到上）时，$$x_{n+1}$$ 作为 $$x_n$$ 的函数。

逻辑斯谛映射最初由澳大利亚生态学家*罗伯特·梅*（1936–2020）在其 1976 年极具影响力的论文 [140] 中研究，该论文揭示了如此简单的方程竟具有惊人复杂的动力学。

#### 不动点与周期

我们寻找不动点的方法与上一节相同。这些不动点蕴含着系统长期行为的线索。令 $f(x) = x$（为清晰起见，我们省略下标 $n$），我们发现不同的 $r$ 值对应不同的不动点。

- 对于所有 $r$，0 都是一个不动点。
- 如果 $r > 1$，则 $x^* = (r - 1)/r$ 是一个不动点。

这些 $r$ 值使得 $x$ 从一个月到下一个月保持不变。此外，可能存在某些 $x$ 值，它们每 2 个月或 3 个月等会返回到原始值。我们说 $x$ 是一个具有 *周期* $k$ 的不动点，如果 $k$ 是满足以下条件的最小正整数：

$$f^k(x) = x. \tag{4.29}$$

这里 $f^k$ 表示函数复合 $f \circ f \circ f \dots f$（$k$ 次）。

例如，为了找到周期为 2 的不动点，我们令

$$f^2(x) = x \implies x \left(x - \frac{r - 1}{r}\right) \left(r^3 x^2 - (r^2 + r^3)x + r^2 + r\right) = 0. \tag{4.30}$$

这个四次方程有四个解：其中两个是上面找到的不动点（周期为 1）。另外两个是周期为 2 的不动点，它们存在于 $r > 3$ 时，即：

$$x^{\pm} = \frac{r + 1 \pm \sqrt{(r - 3)(r + 1)}}{2r}.$$

例如，当 $r = 3.3$ 时，我们发现周期为 2 的不动点位于 $x^{\pm} \approx 0.479$ 和 $0.823$。换一种说法，$x^{\pm}$ 构成一个周期为 2 的 *轨道*，$x$ 在两个值之间交替跳跃。另一方面，如果 $r = 3$，我们在 $x = 2/3$ 处有重根，这恰好是周期为 1 的不动点 $x^*$，因此在这种情况下系统没有周期为 2 的轨道。图 4.13 的前两个面板显示了 $r = 3$ 时的周期 1 轨道和 $r = 3.3$ 时的周期 2 轨道（假设某个随机初始条件 $x_0 \in [0, 1]$）。

可以证明，总能找到使轨道周期为 3、4、5 等的 $r$ 值。其中一些轨道如图 4.13 所示。

#### 稳定性

设 $p_1, p_2, \dots p_k$ 是一个周期为 $k$ 的轨道。如果 $|(f^k)'(p_1)| < 1$，则称该轨道是 *稳定的*；如果 $|(f^k)'(p_1)| > 1$，则称其是 *不稳定的*。

例如，$|f'(0)| = |r|$，所以当 $r < 1$ 时 0 是稳定的。对于不动点 $x^* = \frac{r-1}{r}$，我们发现 $|f'(x^*)| = |2 - r|$，这意味着当 $1 < r < 3$ 时 $x^*$ 是稳定的。当 $r$ 增加到 3 以上时，$x^*$ 失去其稳定性，但出现了一个稳定的周期 2 轨道（$x^{\pm}$）。当 $r$ 增加到 $1 + \sqrt{6} \approx 3.449$ 以上时，这些点本身也失去了稳定性（你应该验证这一点），并出现了一个稳定的周期 4 轨道（如图 4.13 的第四个面板所示）。这种现象产生了所有周期为 2 的幂次的轨道，被称为 *倍周期分岔级联*。

![](img/3b19ef036102b26c72fe818c2c2f6c91_191_0.png)

图 4.13：逻辑斯蒂映射 (4.28) 在 $n$ 最大为 $10^4$（水平对数刻度）时的值，参数（从左上开始）分别为 $r = 3$（周期 1）、$r = 3.3$（周期 2）、$r = 3.8284$（周期 3）、$r = 3.5$（周期 4）、$r = 3.845$（周期 6）和 $r = 3.99$（混沌）。

#### 绘制分岔图

随着 $r$ 值的调高，我们预期会出现更多周期为 $k$ 的不动点，但具体出现在哪里呢？我们可以使用 Python，通过以下策略来定位这些点。

1. 固定一个 $r \in [0, 4]$ 的值。
2. 选择一个随机初始条件 $x_0 \in [0, 1]$。
3. 执行大量迭代，例如得到 $x_{500}$。这应该能将轨迹锁定到一个稳态。
4. 记录从 $x_{500}$ 到，例如 $x_{550}$ 的值。绘制这些值将揭示轨道的周期性（或缺乏周期性）。

代码 `logistic.ipynb` 执行上述策略，并生成 $x_n$ 对 $r$ 的图（图 4.14）。此图被称为 *分岔图*，我们可以从中观察到以下现象。

![](img/3b19ef036102b26c72fe818c2c2f6c91_192_0.png)

图 4.14：逻辑斯蒂映射在定义域 $r \in [0, 4]$（左）和 $[3.5, 4]$（右）上的分岔图。

- 新的稳定周期 $k$ 点的产生发生在 $r = 1, 3$ 和 $1 + \sqrt{6} \approx 3.449$ 处，这与我们的稳定性分析一致。
- 倍周期现象持续到 $r \approx 3.57$，此时轨道似乎爆裂成一系列（看似随机的）值。这意味着非常微小的初始值 $x_0$ 差异可能导致非常不同的 $x_n$。因此，我们说逻辑斯蒂映射产生了混沌。
- 混沌行为偶尔会被中断，当在某些 $r$ 值时，系统会稳定到一个周期为 $k$ 的轨道（例如，在 $r \approx 3.8284$ 处的周期 3 轨道，见图 4.13 的第三个面板）。
- 随着 $r$ 进一步增加一点，吸引子再次变得混沌，最显著的是在 $r$ 接近 4 时，此时 $x_n$ 基本上可以取 0 到 1 之间的任何值（见图 4.13 的最后一个面板）。
- 上面观察到的吸引子行为似乎不依赖于初始条件 $x_0$ 的值。

如此简单的方程竟能产生如此丰富的动力学谱系，这确实令人惊叹。

**讨论**

- **费根鲍姆常数。** 设 $b_i$ 是第 $i$ 次倍周期分岔发生时的 $r$ 值。我们的分析表明 $b_1 = 3$，$b_2 \approx 3.449$，$b_3 \approx 3.544$，$b_4 \approx 3.564$ *等等*。我们可以使用变量 $\delta$ 来量化 $b_i$ 出现的速率，其定义为
$$\delta := \lim_{n \to \infty} \frac{b_{n-1} - b_{n-2}}{b_n - b_{n-1}}.$$
可以证明 $\delta \approx 4.669$。这个常数被称为 *费根鲍姆常数*，以美国数学物理学家 *米切尔·费根鲍姆* (1944–2019) 的名字命名。值得注意的是，这种行为适用于所有具有单个二次极大值的一维映射，这意味着它们都以相同的普遍速率分岔。参见练习 10d。

- **李-约克定理和沙可夫斯基定理。** *李天岩* 和 *詹姆斯·约克* 在他们 1975 年的传奇论文“周期 3 意味着混沌”[129] 中证明，如果一个映射 $f : [a, b] \rightarrow [a, b]$ 具有周期为 3 的轨道（如逻辑斯蒂映射），那么它对于任何正整数 $n$ 都具有周期为 $n$ 的轨道以及混沌轨道。
后来发现，李-约克定理实际上是乌克兰数学家 *奥列克桑德·米科拉约维奇·沙可夫斯基* (1936–2022) 在 1962 年发现的一个更早结果的特例。

- **分形。** 放大分岔图会揭示出如图 4.15 所示的自相似结构。从左到右，每个面板分别在尺度 $\Delta r \sim 10^{-1}, 10^{-2}, 10^{-4}$ 上放大分岔图。这种被称为 *分形* 的自相似结构将在下一节进一步探讨。

![](img/3b19ef036102b26c72fe818c2c2f6c91_193_0.png)

图 4.15：逻辑斯蒂映射分岔图的分形结构。从左到右，每个面板分别在尺度 $\Delta r \sim 10^{-1}, 10^{-2}, 10^{-4}$ 上放大分岔图。

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib

R = np.linspace(0, 4, 4000)
rng = np.random.default_rng()
xlist = []
rlist = []

def f(x, r):
    return r*x*(1-x)

for r in R:
    x = rng.random()
    for j in range(500):
        x = f(x, r)
    for k in range(50):
        x = f(x, r)
        xlist.append(x)
        rlist.append(r)

plt.plot(rlist, xlist, 'b.', markersize=0.05)
plt.xlabel('r')
plt.ylabel('x')
plt.xlim([0,4])
plt.ylim([0,1])
plt.grid('on')
plt.show()
```

### 4.8 曼德博集合

> 考虑复数序列
$$z_{n+1} = f_c(z_n)$$
其中 $f_c(z_n) = z_n^2 + c$，$z_0 = 0$，(4.31)，
这里 $c \in \mathbb{C}$。在复平面上定位 $c$ 的值，使得集合
$$\{z_n : n = 0, 1, 2, 3 \dots\}$$
是有界的。

（本节需要一些复数的基础知识。关于复数的入门介绍，请参见 [9, 115]。）

这个问题要求我们找出 $c \in \mathbb{C}$ 的值，使得复数序列
$$0 \to f_c(0) \to f_c(f_c(0)) \to f_c(f_c(f_c(0))) \dots$$
或者等价地，
$$0 \to c \to c^2 + c \to (c^2 + c)^2 + c \dots$$ (4.32)
即使序列无限继续下去，也保持在复平面的一个有界区域内。

我们将这个有界序列称为给定 $c$ 下 0 的 *轨道*。*曼德博集合*，$\mathcal{M}$，被定义为所有产生有界轨道的此类允许 $c$ 值的集合。

曼德博集合以波兰出生的数学家 *本华·曼德博* (1924–2010) 的名字命名，他创造了 *分形* 一词，并率先使用计算机来可视化复杂几何。

#### 分析复平面上的轨道

让我们计算下表中列出的一些 $c$ 值对应的 0 的轨道。对这些值反复应用 $f_0$，我们得到以下轨道。

| $c$ | 轨道 |
|---|---|
| $0$ | $0 \to 0 \to 0 \dots$ |
| $-i$ | $0 \to -i \to (-1 - i) \to i \to (-1 - i) \to i \dots$ |
| $1$ | $0 \to 1 \to 2 \to 5 \to 26 \to 677 \to 458330 \to 210066388901 \dots$ |
| $-2$ | $0 \to -2 \to 2 \to 2 \dots$ |

很明显，$0$、$-i$ 和 $-2$ 在 $\mathcal{M}$ 中，因为相应的序列是有界的，但 $1$ 可能不在 $\mathcal{M}$ 中，尽管我们目前还没有对后者的确切证明。

下面的代码片段可用于帮助计算轨道。注意，在 Python 中虚数 $i$ 的语法是 `1j`。

```python
# 计算映射 $f_c(z) = z^2 + c$ 下 0 的轨道
# 一个 $c = -i$ 的例子
c = -1j
z = c
# 迭代计算 $n = 2$ 到 9 的 $f^n(c)$
for n in range(2, 9):
    z = z**2 + c
    print(f"f^{n}(z) = {z}")
```

到目前为止，我们的计算在 $\mathcal{M}$ 中得到了三个点，但目标是确定*所有*满足条件的 $c \in \mathcal{M}$。此时，可以使用 Python 通过对复平面上大量点进行轨道计算来进行穷举搜索，但一些解析性质可以帮助我们缩短搜索时间。

**引理 1** $\mathcal{M}$ *关于实轴对称。*

换句话说，如果 $c \in \mathcal{M}$，那么它的复共轭 $\bar{c}$ 也属于 $\mathcal{M}$。可以通过考察轨道 4.32 来推导这一点：序列中的第 $n$ 项显然是一个具有实系数的多项式，记为 $P_n(c)$。对 $P_n(c)$ 取复共轭表明 $\bar{c}$ 满足相同的多项式，即 $\overline{P_n(c)} = P_n(\bar{c})$。由于共轭不改变复数的模，因此 $P_n(c)$ 和 $P_n(\bar{c})$ 要么都是有界轨道，要么都是无界轨道。因此引理得证。

引理 1 意味着只需分析 $y \ge 0$ 的 $c = x + iy$ 值即可，从而将我们的工作量减半。

**引理 2** *所有包含 $c \in \mathcal{M}$ 的轨道都保持在以原点为中心、半径为 2 的圆内。*

证明需要对复数不等式进行一些简单的操作，可以在 [162] 中找到（此处不再复述）。这个引理意味着，如果一个轨道曾经逃逸到圆 $|z| = 2$ 之外，那么 $c \notin \mathcal{M}$。我们将在代码中使用这一观察结果作为判断 $c \in \mathcal{M}$ 的标准。这个标准有时被称为*逃逸判据*。

#### 绘制曼德博集合

我们绘制曼德博集合的第一次尝试可能是：在复平面上选取一个点 $c$，并使用逃逸判据来判断它是否位于 $\mathcal{M}$ 中。在这种情况下，引理 1-2 意味着只需对上半圆 $\{c \in \mathbb{C} : |c| \le 2 \text{ 且 } \text{Im}(c) \ge 0.\}$ 内部及边界上的点进行此成员测试即可。

然而，这种是/否测试得到的图像并不理想。除非我们使用足够高的分辨率（并花费大量计算时间），否则我们将看到一个由有时与主要球状结构分离的点组成的图像（我们稍后在绘制图 4.18 时会尝试这种方法）。事实上，关于曼德博集合的一个著名结果是，它是一个没有间隙的单一*连通*区域 [55]。

你可能更熟悉像图 4.16 那样的曼德博集合图片，带有发光的球体和根状的子结构。你会注意到图片包含的不仅仅是黑白像素。确实，我们添加了额外的信息来产生深浅不同的色调，以帮助勾勒出 $\mathcal{M}$ 作为一个连通结构。这个额外信息是：*轨道需要多少次迭代才能逃逸出半径为 2 的圆？*。所需迭代次数越少，颜色越浅。如果一个点在固定的最大迭代次数内从未逃逸，则将其着为最深的颜色。

以下是算法的总结，该算法在 `mandelbrot.ipynb` 中编码。

1.  在实轴上方的矩形网格中选取 $c = x + iy$。例如，$x \in [-2, 0.5]$ 且 $y \in [0, 1.2]$。
2.  通过迭代函数 $f_c$ $k$ 次来计算 0 的轨道。
3.  如果在某个时刻结果满足 $|z_k| > 2$（或者，为了避免开平方，$|z_k|^2 = z_k \bar{z}_k > 4$），我们记录 $k$（逃逸所需的迭代次数）。
4.  如果即使在 $k_{\text{max}}$ 次迭代（比如 100 次）后轨道仍未逃逸，那么我们记录 $k_{\text{max}}$ 并得出结论 $c \in \mathcal{M}$。
5.  收集网格中每个点相关的 $k$ 值并形成一个矩阵。根据 $k$ 值显示每个点周围的颜色（$k$ 值越大，单元格颜色越深）。

最终图像是上述算法及其关于 $x$ 轴反射的结果。

![曼德博集合。](img/3b19ef036102b26c72fe818c2c2f6c91_196_0.png)

图 4.16：曼德博集合。

曼德博集合当然是*分形*概念的典范，即在无限递减尺度上的自相似性。使用我们的代码，交互模式下生成的绘图允许放大到 $\mathcal{M}$ 的不同部分，揭示其分形结构。

在图 4.17 中，我们展示了三个不同尺度上的相似结构（类似于逻辑斯蒂映射的图 4.15）。我们通过反复放大主球体左侧紧邻的小球体来获得这些图片。（你可能需要减小代码中的 eps 以看到更小尺度的结构并减少颜色溢出。）

![曼德博集合的分形结构。当我们放大到越来越小的尺度时，可以看到相同的结节状结构。](img/3b19ef036102b26c72fe818c2c2f6c91_197_0.png)

图 4.17：曼德博集合的分形结构。当我们放大到越来越小的尺度时，可以看到相同的结节状结构。

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib

# 网格分辨率（eps 越小 = 越精细）
# x 的范围（其中 c = x + iy）
# y 的范围是 [0, ymax)
eps = 3e-3
xmin, xmax = -2, 0.5
ymax = 1.2
X = np.arange(xmin, xmax, eps)
Y = np.arange(0, ymax, eps)

# 最大迭代次数
# x 和 y 值各有多少个？
kmax = 100
nx, ny = len(X), len(Y)

# 初始化一个 ny 乘 nx 的矩阵
kmatrix = np.zeros((ny, nx))

# 函数 g(z) = |z|^2 = z*conj(z)
modsq= lambda z: z*np.conj(z)

# 遍历网格中所有 c = x + iy
for row in np.arange(ny):
    for col in np.arange(nx):
        c = X[col] + Y[row]*1j
        k = 0
        z = 0
        while (modsq(z)<=4)and(k<=kmax):
            z = z**2 + c
            k = k+1
        kmatrix[row,col]=k-1

# 引理 1 => 将 kmatrix 上下翻转以获得
# y < 0 的图像。
kflip = np.flipud(kmatrix)
# 将两个矩阵拼接在一起形成 K（避免
# 重复记录对称轴）
K = np.concatenate((kflip, kmatrix[1:]))

# 显示 K 的颜色编码元素
fig, ax= plt.subplots()
ax.imshow(K, cmap = "magma_r",
          origin = 'lower',
          extent = [xmin,xmax,-ymax,ymax])

# 重新标记坐标轴上的刻度
ax.set_xlabel("Re c")
ax.set_ylabel("Im c")
plt.show()
```

#### 三维视图与逻辑斯蒂映射的联系

让我们探索曼德博集合与逻辑斯蒂映射之间一个令人惊讶的联系。
回顾一下，曼德博集合 $\mathcal{M}$ 是由映射生成的

$$z_{n+1} = z_n^2 + c, \tag{4.33}$$

其中我们研究了不同 $c \in \mathbb{C}$ 值下 $z_0 = 0$ 的轨道。
为了将 $\mathcal{M}$ 与逻辑斯蒂映射联系起来，设 $r$ 是一个实数，满足 $0 < r < 4$，并设 $x_n \in [0, 1]$。让我们进行如下替换

$$z_n = r\left(\frac{1}{2} - x_n\right) \quad \text{且} \quad c = \frac{r}{2}\left(1 - \frac{r}{2}\right) \tag{4.34}$$

换句话说，我们将自己限制在实轨道 $z_n$ 和实数 $c$ 上，但分别由 $x_n$ 和 $r$ 参数化。
容易验证 $x_n \in [0, 1] \implies z_n \in [-2, 2]$，这与引理 2 一致。我们还可以验证 $r \in (0, 4] \implies c \in [-2, \frac{1}{4}]$。你可以在 $\mathcal{M}$ 的图中验证这一点：它与实轴的交集确实是区间 $[-2, \frac{1}{4}]$。
用 $x_n$ 和 $r$ 表示，方程 4.33 变为：

$$r\left(\frac{1}{2} - x_{n+1}\right) = r^2\left(\frac{1}{2} - x_n\right)^2 + \frac{r}{2}\left(1 - \frac{r}{2}\right)$$

将 $x_{n+1}$ 作为主项，我们得到

$$x_{n+1} = r x_n (1 - x_n), \tag{4.35}$$

这正是逻辑斯蒂映射！
让我们进一步看看是否能在曼德博集合的某个地方找到分岔图（图 4.14）。回顾一下，对于分岔图，对于每个固定的 $r \in [0, 4]$，我们从一个随机的初始 $x_0 \in [0, 1]$ 开始序列。这意味着，如果对于每个固定的 $c \in [-2, \frac{1}{4}]$，我们从一个随机的初始 $z_0 \in [-2, 2]$ 开始轨道，我们应该会看到相同的分岔。

交给 Python。首先，为了清晰起见，让我们使用之前讨论的二元（是/否）标准来隔离 $\mathcal{M}$ 中的点，即对于每个 $c \in \mathbb{C}$，我们使用逃逸判据测试其是否属于 $\mathcal{M}$，如果 $c \in \mathcal{M}$，则将其绘制为一个点。
对于每个代表 $c \in \mathcal{M}$ 的点，让我们再添加一个第三维度：每个轨道在 100 次迭代后收敛到的复数 $z$ 的实部。
在 ($\text{Re}(c)$, $\text{Im}(c)$, $\text{Re}(z)$) 平面中的最终三维图如图 4.18 所示。这里我们只关注 $\text{Im}(c) > 0$ 的区域（得益于引理 1 中讨论的对称性）。我们看到（一个点状版本的）曼德博集合呈现蓝色阴影，但请注意主球体*分岔*成两个次级节点（对应于 $\text{Re}(z)$ 的两个可能值），依此类推。
如果我们将上面的三维曼德博集合沿着平面 $\text{Im}(c) = 0$ 切开（如果我们只对实数值的 $c$ 感兴趣），我们确实看到了逻辑斯蒂映射的分岔图（以红色显示）。由于替换 (4.34) 中的负号，它与图 4.14 相比是倒置的。

最后，图4.19展示了曼德博集合中的各个节点如何对应于同一分岔图（以红色显示）中的特征。周期-1点（沿主分支）恰好是最大圆盘横截面上的点。周期-2点是次级圆盘上的点，依此类推。这也意味着费根鲍姆常数也出现在曼德博集合中（参见§4.7中的讨论部分）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_199_0.png)

图4.18：沿其对称轴切片三维曼德博集合（使用随机的$z_0$）揭示了一个令人惊讶的横截面，即逻辑斯蒂映射的分岔图（以红色显示）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_200_0.png)

图4.19：*上图：* 曼德博集合的上半部分。*下图：* 在Re(c)-Re(z)平面上显示的Im(c)=0的点子集。这些点恰好是逻辑斯蒂映射的分岔图。注意周期-*n*点与曼德博集合子结构之间的对应关系。

#### 讨论

- **心脏线。** 主圆盘的边界可能看起来像一条熟悉的极坐标曲线。为了进一步研究，我们回顾§4.7中关于轨道稳定性的一个结果：周期为*k*的不动点*p*是稳定的，如果|(*f*^k)'(*p*)| < 1。我们将其作为一个练习来证明，对于曼德博集合，周期为1的不动点（即*f*<sub>*c*</sub>(*z*) = *z*的解）是*z*<sub>±</sub> = (1 ± √(1 − 4*c*))/2。为了寻找稳定与不稳定之间的边界，我们求解|*f* '(*z*<sub>±</sub>)| = 1，其中*c* = *x* + *iy*。这给出了*心脏线*的参数极坐标方程：

$$x = \frac{1}{2} \cos \theta (1 - \cos \theta) + \frac{1}{4}, \quad y = \frac{1}{2} \sin \theta (1 - \cos \theta). \tag{4.36}$$

类似地，次级圆盘（主圆盘左侧）的边界由周期为2的不动点形成。同样的技术表明，该边界是一个以*c* = −1为中心、半径为1/4的圆。计算细节参见[135]。

- **数学艺术。** 如果一幅画胜过千言万语，那么曼德博集合则描绘了数学艺术的无限篇章。自20世纪80年代计算机生成艺术普及以来，如今我们可以在YouTube上找到许多超高分辨率的曼德博集合缩放图像⁵。它们揭示了一个充满隐藏结构和迷幻分形的完整宇宙，所有这些都源于一个简单的二次方程。

- **曼德博集合的普适性。** 你可能想知道曼德博集合的丰富结构是否是函数$f_c(z) = z^2 + c$所独有的。尝试通过更改为其他多项式来推广函数$f_c$。其他推广在练习12中探讨。此外，曼德博集合的特征形状似乎出现在与广泛复函数相关的分形图案中。就像费根鲍姆常数一样，曼德博集合似乎是一个与分形相关的普适现象。该现象的深入研究参见[54, 144]。一个特别引人入胜的出现是在*牛顿分形*中，它源于通过牛顿-拉弗森求根方法（第1章，练习11）获得的解。这种联系在这个视频$^6$中得到了清晰的可视化和解释。

$^6$ https://www.youtube.com/watch?v=LqbZpur38nw

### 4.8 曼德博集合

189

```
mandelbrot3D.ipynb (用于绘制图4.10)
```

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib
```

收集$c \in \mathcal{M}$的实部和虚部...

```
creallist = []
cimaglist = []
zreallist = []
```

以及$z = \lim z_n$的实部
当$c$为实数时，收集上述3个量的子集（我们将它们标记为红色）

```
crealred = []
cimagred = []
zrealred = []
```

初始化随机数生成器
最大迭代次数

```
rng = np.random.default_rng()
kmax = 100
```

网格分辨率（eps越小，网格越精细）

```
eps = 3e-3
```

在定义域$x \in [-2, 0.4]$上，遍历
半径为2的上半圆内及边界上的所有点$(x, y)$
$c = x + iy$
从随机的$z_0 \in [-2, 2]$开始轨道
初始化$\mathcal{M}$成员资格的布尔值
迭代应用$f_c$最多kmax次
$f_c(z)$
计算$|z|^2 = z\bar{z}$
逃逸判据
如果轨道逃逸，则停止应用$f_c$
否则，$c \in \mathcal{M}$
我们记录这3个量

```
for x in np.arange(-2, 0.4, eps):
    ymax = np.sqrt(4-x*x)
    for y in np.arange(0, ymax+eps, eps):
        c = x + y*1j
        z = 4*rng.random() - 2
        test = True
        for k in range(1,kmax+1):
            z = z**2 + c
            modsq = z*np.conj(z)
            test = (modsq<=4)
            if (not test):
                break
        if (test):
            creallist.append(c.real)
            cimaglist.append(c.imag)
            zreallist.append(z.real)
            if (np.abs(c.imag)<1e-16):
                crealred.append(c.real)
                cimagred.append(c.imag)
                zrealred.append(z.real)
```

如果$\text{Im}(c) = 0$（注意机器精度）
将它们记录为特殊的红色点

将列表转换为数组以便于处理

```
creal =  np.array(creallist)
cimag =  np.array(cimaglist)
zreal =  np.array(zreallist)
crealR =  np.array(crealred)
cimagR =  np.array(cimagred)
zrealR =  np.array(zrealred)
```

3D绘图

```
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.set_xlabel('Re c')
ax.set_ylabel('Im c')
ax.set_zlabel('Re z')
ax.set_xlim(-2,0.5)
ax.set_ylim(0,1)
ax.set_zlim(-2,2)
```

将$c \in \mathcal{M}$绘制为蓝色点，大小0.4
并根据$\text{Re}(z)$的大小着色
将上述点中$c$为实数的子集
绘制为更大的红色点

```
ax.scatter(creal, cimag, zreal,
           s=0.4, c=zreal, cmap="Blues")
ax.scatter(crealR, cimagR, zrealR,
           s=1, color='r')
plt.show()
```

### 4.9 偏微分方程 I – 热传导方程

> 设$u(x,t)$表示一根单位长度的绝热杆在位置$x$（其中$x \in [0, 1]$）和时间$t$（以秒为单位）的温度（单位为$^\circ C$）。该杆被加热，使其初始温度分布为$u(x,0) = \sin(5\pi x/2)$。

加热突然停止。随后，在$x = 0$处，杆的温度保持在$0^\circ C$，而在$x = 1$处，杆的温度保持在$1^\circ C$。$t > 0$时的后续温度分布由*热传导方程*控制

$$\frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial x^2}, \quad (4.37)$$

初始条件为$u(x,0) = \sin(5\pi x/2), \quad (4.38)$

边界条件为$u(0,t) = 0, \quad u(1,t) = 1. \quad (4.39)$

确定温度分布$u(x,t)$。当$t \to \infty$时会发生什么？

热传导方程（也称为*扩散方程*）由*约瑟夫·傅里叶*（我们在第2章中已见过）在1822年左右发现并研究。热传导方程的推导（以及求解方法）可以在经典的偏微分方程教科书中找到，例如[60, 196]。

#### 有限差分法

这里介绍一种称为*有限差分法*的方法，它展示了数值求解偏微分方程的一般原理。重要的是要记住，求解偏微分方程不仅需要微分方程本身，还需要边界条件和初始条件。例如，改变边界条件可能会导致完全不同的解（或者根本没有解）。

该方法首先对杆进行离散化，*即*将其划分为$N$个相等的子区间$[x_i, x_{i+1}]$，其中$i = 0, 1, 2 \dots N$。注意有$N + 1$个网格点$x_i$，其中

$$x_i = \frac{i}{N}.$$

令$\Delta x := x_{i+1} - x_i = \frac{1}{N}$为每个子区间的长度。我们将在热传导方程右端项的偏导数$\frac{\partial^2 u}{\partial x^2}$的近似中使用$\Delta x$，因此我们需要保持$\Delta x$很小。

为此，我们将函数$f(x \pm \Delta x)$表示为关于小量$\Delta x$的泰勒级数。

$$f(x + \Delta x) = f(x) + f'(x)\Delta x + \frac{f''(x)}{2}(\Delta x)^2 + \frac{f'''(x)}{3!}(\Delta x)^3 + O\left((\Delta x)^4\right),$$

$$f(x - \Delta x) = f(x) - f'(x)\Delta x + \frac{f''(x)}{2}(\Delta x)^2 - \frac{f'''(x)}{3!}(\Delta x)^3 + O\left((\Delta x)^4\right),$$

（其中$O$表示级数尾部的下一个主导阶项）。将上述方程相加并整理得到$f''(x)$的表达式

### 4.9 偏微分方程 I – 热传导方程

$$f''(x) = \frac{f(x+\Delta x) - 2f(x) + f(x-\Delta x)}{(\Delta x)^2} + O((\Delta x)^2). \quad (4.40)$$

换句话说，我们得到了二阶导数的*对称差分*近似。这意味着热传导方程中的二阶导数项可以用网格点上的 $u$ 值表示为

$$\frac{\partial^2 u(x_i, t)}{\partial x^2} \approx \frac{u(x_{i+1}, t) - 2u(x_i, t) + u(x_{i-1}, t)}{(\Delta x)^2}. \quad (4.41)$$

这对所有内部网格点（$i = 1, 2, \dots N-1$）都成立。我们排除了边界网格点，因为我们已经知道在所有时刻 $u(x_0, t) = 0$ 且 $u(x_N, t) = 1$。

总之，一个偏微分方程 (4.37) 被转换成了一个包含 ($N-1$) 个常微分方程的系统。将 $u(x_i, t)$ 写为 $u_i(t)$，我们有

> 对于 $i = 1, 2, \dots N-1$，$$\frac{du_i(t)}{dt} = \frac{u_{i+1}(t) - 2u_i(t) + u_{i-1}(t)}{(\Delta x)^2}, \quad (4.42)$$ 初始条件为 $$u_i(0) = \sin(5\pi x_i / 2), \quad (4.43)$$ 边界条件为 $$u_0(t) = 0, \quad u_N(t) = 1. \quad (4.44)$$

然后我们可以使用 §4.3 中讨论的方法之一来求解这 ($N-1$) 个变量 $u_i$ 关于 $t$ 的常微分方程。下面的代码 `heat.ipynb` 使用 SciPy 的 `solve_ivp` 来求解该常微分方程。然后我们使用 *Matplotlib* 创建从 $t=0$ 到 $0.5$s 的温度演变动画。动画的快照如图 4.20 所示。

我们看到，随着时间的推移，温度分布趋于平坦，最终趋向于线性变化 $u(x, t) = x$。这是合理的，因为杆是绝热的，并且两端保持恒定温度，所以从长远来看，温度将沿杆线性变化。

## 4 微分方程与动力系统

![](img/3b19ef036102b26c72fe818c2c2f6c91_205_0.png)

图 4.20：温度 $u(x, t)$ 在 $t = 0, 0.02, 0.1$ 和 $0.5$s 时的动画快照。$x$ 轴显示沿杆的位置。

## heat.ipynb (用于绘制图 4.29)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from matplotlib.animation import FuncAnimation
%matplotlib
```

将杆分成 $N$ 个子区间
沿杆的网格点
每个子区间的长度 $\Delta x$

```python
N = 40
x = np.linspace(0,1,N+1)
dx = x[1]-x[0]
```

导数（常微分方程 (4.42) 的右端项）
(4.42) 的向量化形式

```python
def derivs(t, U):
    dUdt = np.zeros_like(U)
    dUdt[1:-1]=(U[2:]-2*U[1:-1]+U[:-2])/dx**2
    return dUdt
```

步长（时间）
演化结束时间（秒）
记录温度快照的时间点
初始温度分布 (4.43)

```python
h = 5e-4
Tmax = 0.5
T = np.arange(0, Tmax+h, h)
Uinit = np.sin(np.pi*5*x/2)
```

使用 SciPy 求解 $u_i(t)$ 的初值问题

```python
sol = solve_ivp(derivs, t_span=[0, Tmax],
                y0=Uinit, t_eval=T)
```

创建一个二维数组 U。每一行 = 每个时间步的温度。每一列 = 杆上固定点的温度。
用 solve_ivp 的解填充各列

```python
U = np.zeros((len(T),len(x)))
for i in np.arange(1,N):
    U[:,i] = sol.y[i]
```

最后一列是边界条件 $u_N(t) = 1$ (4.44)。

```python
U[:,-1] = np.ones(len(T))
```

```python
fig = plt.figure()
ax = fig.add_subplot(111, xlim=(0, 1),
                    ylim=(-1, 1))
ax.grid('on')
ax.set_xlabel('x')
ax.set_ylabel('u(x,t)')
```

绘制每一帧的模板
显示时间 $t$
时间显示的位置

```python
line, = ax.plot([], [], 'r', lw=2)
text = 't = %.3fs'
time = ax.text(0.03, 0.8, '')
```

为每一帧制作动画
在每一帧中绘制 U 的每一行
更新时间显示

```python
def animate_frame(i):
    line.set_data(x, U[i,:])
    time.set_text(text % (i*h))
    return line, time
```

设置帧之间的延迟

```python
ani = FuncAnimation(fig, animate_frame,
                    frames = len(T),
                    interval = 20)

plt.show()
```

#### 分离变量法

让我们尝试手动求解热传导方程，看看解是否与我们的数值解一致。

这里有一个非常有用的方法，可以帮助我们精确求解某些类型的偏微分方程。这就是所谓的*分离变量法*，我们将在下面逐步概述（你可能需要补充细节）。这是一个多步骤的过程，每一步都有细微之处。虽然涉及的计算在初次阅读时可能令人望而生畏，但你的偏微分方程入门课程将提供大量练习。对于那些想提前阅读的人，请参阅 [33] 获取大量已解决的问题。

1.  **简化系统** 由于数值研究表明 $u(x, t)$ 最终会趋近于 $x$，让我们定义
    $$v(x, t) := u(x, t) - x,$$
    并求解 $v(x, t)$ 而不是 $u(x, t)$。快速计算表明 $v$ 满足相同的偏微分方程，而边界条件变得更简单（初始条件则多了一项）。
    $$\frac{\partial v}{\partial t} = \frac{\partial^2 v}{\partial x^2}, \quad (4.45)$$
    初始条件为 $v(x, 0) = \sin(5\pi x/2) - x, \quad (4.46)$
    边界条件为 $v(0, t) = 0, \quad v(1, t) = 0. \quad (4.47)$
    边界条件在两端都为零这一事实是该方法成功的关键。

2.  **分离变量** 让我们尝试寻找如下形式的解
    $$v(x, t) = X(x)T(t), \quad (4.48)$$
    其中 $X$ 是仅关于 $x$ 的函数，$T$ 是仅关于 $t$ 的函数。将其代入热传导方程 (4.45) 并除以 $XT$，我们得到
    $$\frac{T'}{T} = \frac{X''}{X}. \quad (4.49)$$
    （这就是*分离变量*。）注意 (4.49) 的左边是仅关于 $t$ 的函数，而右边是仅关于 $x$ 的函数。什么函数既是仅关于 $t$ 的函数又是仅关于 $x$ 的函数？答案当然是一个常数，比如 $k$，即
    $$\frac{T'}{T} = \frac{X''}{X} = k. \quad (4.50)$$

3.  **求解 $X(x)$** 我们现在将证明常数 $k$ 必须严格为负。为此，我们将排除 $k = 0$ 和 $k > 0$ 的情况。
    *   $k = 0$ 可能吗？如果是这种情况，方程 4.50 告诉我们：
        $$\frac{X''}{X} = 0 \implies X = \alpha x + \beta,$$
        其中常数 $\alpha$ 和 $\beta$ 由边界条件确定。由于我们要求 $X(0) = X(1) = 0$，唯一的解是 $X(x) \equiv 0$，这是无效的，因为这意味着温度在所有时刻都为 0。所以 $k \neq 0$。
    *   $k > 0$ 可能吗？令 $k = \lambda^2$，其中 $\lambda \neq 0$。如果是这种情况，我们有
        $$\frac{X''}{X} = \lambda^2 \implies X = \alpha \cosh x + \beta \sinh x.$$
        再次使用 $X(0) = X(1) = 0$ 会得到 $X(x) \equiv 0$，我们排除这种情况。
    *   最后，让我们尝试 $k < 0$。令 $k = -\lambda^2$（$\lambda \neq 0$）。在这种情况下，$X'' = 0$ 在边界条件 $X(0) = X(1) = 0$ 下的解是非平凡的：
        $$X(x) = \alpha \sin \lambda x, \quad \text{其中} \quad \lambda = n\pi \quad (n = 1, 2, 3 \dots). \tag{4.51}$$
        这些 $\lambda$ 的值称为边值问题的*特征值*。

4.  **求解 $T(t)$** 将 (4.50) 的左边等于 $-\lambda^2$ 并求解常微分方程得到
    $$\frac{T'}{T} = -\lambda^2 \implies T = \beta e^{-n^2\pi^2 t}.$$
    将其与 $X(x)$ (4.51) 结合，我们目前找到的解的形式为
    $$v_n(x, t) = b e^{-n^2\pi^2 t} \sin n\pi x, \quad (n \in \mathbb{N}),$$
    其中 $b$ 是一个常数。

5.  **叠加** 一个重要的观察是，如果 $v_1$ 和 $v_2$ 是偏微分方程的解，那么 $v_1 + v_2$ 也是另一个解。这个性质（称为*叠加原理*）直接源于偏导数的线性性质。这意味着以下无穷级数（如果收敛）也是一个解：
    $$v(x, t) = \sum_{n=1}^{\infty} b_n e^{-n^2\pi^2 t} \sin n\pi x.$$

6.  **求傅里叶级数** 剩下的就是使用初始条件 (4.46)，它要求
    $$\sin (5\pi x/2) - x = \sum_{n=1}^{\infty} b_n \sin n\pi x,$$
    其中 $x \in [0, 1]$，即我们想将左边写成正弦波的线性组合。回想一下我们在 §2.9 中早先遇到的傅里叶级数，我们看到了一个函数如何可以表示为正弦和余弦的和。也可以仅使用正弦项来表示函数。为此，我们将杆（定义在 $[0, 1]$ 上）扩展到 $[-1, 0]$，使得 $v(x, t)$ 成为定义在区间 $[-1, 1]$ 上的*奇函数*。当我们计算这个奇延拓函数的傅里叶级数时，我们发现只需要正弦项，并且系数 $b_n$ 由下式给出
    $$b_n = 2 \int_0^1 (\sin (5\pi x/2) - x) \sin n\pi x \, \mathrm{d}x$$
    $$= \frac{2(-1)^n}{\pi} \left( \frac{4n}{25 - 4n^2} + \frac{1}{n} \right). \tag{4.52}$$

上述积分过程虽然繁琐，但绝对值得一试！
总之，我们已经找到了温度的精确解

$$u(x, t) = x + \sum_{n=1}^{\infty} b_n e^{-n^2 \pi^2 t} \sin n\pi x, \quad (4.53)$$

其中 $b_n$ 由公式 4.52 给出。

现在，我们可以从精确解 (4.53) 中轻松看出解的渐近行为。当 $t$ 较大时，正弦项呈指数衰减，最终剩下 $u(x, t) \approx x$。
在练习 13c 中，你将研究精确解与数值解的比较。

#### 讨论

-   **唯一性。** 在寻找精确解时，我们首先假设解具有可分离形式 4.48。是否存在其他解？答案是否定的。解的唯一性可以通过一种称为*能量法*的巧妙技巧来证明。详情可参见例如 [196]。
    唯一性同样适用于波动方程的解，我们将在下一节中学习。
-   **$\mathbb{R}^3$ 中的热传导方程。** 假设热量可以在 $\mathbb{R}^3$ 中向所有方向移动。那么热传导方程变为
    $$\frac{1}{\alpha} \frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2} = \nabla^2 u,$$
    其中 $\nabla^2 = \nabla \cdot \nabla$（称为 *Laplacian 算子*）。我们还引入了常数 $\alpha$，即热量传导介质的*热扩散率*。导热性越好的材料，其 $\alpha$ 值越高。例如，$\alpha_{\text{silver}} \approx 166 \text{ mm}^2/\text{s}$，而 $\alpha_{\text{rubber}} \approx 0.1 \text{ mm}^2/\text{s}$。
-   **稳定性** 时间步长 $\Delta t$ 和网格尺寸 $\Delta x$ 需要仔细选择，以确保数值解是*稳定的*，即数值误差不会增长并主导解。对于热传导方程，给定 $\Delta x$，如果满足以下条件，则稳定性得到保证
    $$\Delta t \leq C \frac{(\Delta x)^2}{\alpha}, \quad (4.54)$$
    其中 $\alpha$ 是扩散率，$C$ 是一个取决于求解微分方程 (4.42) 所用数值方法的常数。例如，如果使用前向欧拉法，则 $C = 0.5$。
    然而，有可能避免因稳定性准则而必须选择小的 $\Delta t$。一种称为 *Crank-Nicolson 方法* 的著名技巧，通过对离散化方案 (4.42) 进行微小修改，来保证对*任何* $\Delta t$ 和 $\Delta x$ 的稳定性。
    关于数值稳定性分析以及 Crank-Nicolson 方法的更多细节，可以在 [59, 124, 170] 中找到。特别是开放获取的参考文献 [124] 包含了关于有限差分法及其 Python 实现的优秀阐述。

### 4.10 PDE II – 波动方程

> 一张薄而有弹性的膜被拉伸在一个方形框架 $\mathcal{S} = \{(x, y) \in (0, 1) \times (0, 1)\} \subset \mathbb{R}^2$ 上。膜的边缘固定在框架上，但膜本身可以在框架内自由地垂直振动。设 $u(x, y, t)$ 为位置 $(x, y)$ 在时间 $t$ 的振动幅度。已知 $u$ 满足二维*波动方程*

$$\frac{\partial^2 u}{\partial t^2} = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}, \quad (x, y) \in \mathcal{S}, \quad (4.55)$$

初始条件为

$$u(x, y, 0) = \sin(2\pi x) \sin(2\pi y), \quad (\text{IC1})$$

$$\frac{\partial u}{\partial t}(x, y, 0) = 0, \quad (\text{IC2})$$

边界条件为

$$u(x, y, t) = 0, \quad (x, y) \in \partial \mathcal{S}, \quad (\text{BC})$$

其中 $\partial \mathcal{S}$ 表示 $\mathcal{S}$ 的边界。确定 $t > 0$ 时的后续振幅 $u(x, y, t)$。

由于我们将讨论各种偏导数，让我们使用符号 $\partial_{xx} u$ 来表示 $\frac{\partial^2 u}{\partial x^2}$。在这种符号下，二维波动方程写作

$$\partial_{tt} u = \partial_{xx} u + \partial_{yy} u.$$

你大概可以猜到，一维波动方程简单地写作 $\partial_{tt} u = \partial_{xx} u$。你将在练习 14a 中求解它。三维波动方程的推广同样显而易见。
一维波动方程是由法国数学家 *Jean d'Alembert*（1717–1783）于 1747 年发现并求解的，他对力学做出了重要贡献。你可能还记得 §2.3 中的比值判别法也是以 d'Alembert 的名字命名的。

#### 有限差分法

首先，让我们看看如何离散化这个问题，并应用与热传导方程类似的有限差分法。
让我们将单位正方形划分为 $N \times N$ 个正方形单元，网格点为

$$(x_i, y_j) = \left(\frac{i}{N}, \frac{j}{N}\right), \quad i, j = 0, 1, 2 \dots N.$$

当然，也可以将正方形划分为 $N_x \times N_y$ 个矩形单元，其中 $N_x$ 和 $N_y$ 不一定相等。令 $\Delta x := x_{i+1} - x_i$ 和 $\Delta y := y_{j+1} - y_j$ 为每个单元的宽度和高度。
波动方程 4.55 的右端项可以使用公式 4.41 进行离散化。令 $u_{i,j}$ 表示在网格点 $(x_i, y_j)$ 处计算的 $u$ 值。二阶偏导数变为：

$$(\partial_{xx}u)_{i,j} \approx \frac{u_{i+1,j} - 2u_{i,j} + u_{i-1,j}}{(\Delta x)^2},$$

$$(\partial_{yy}u)_{i,j} \approx \frac{u_{i,j+1} - 2u_{i,j} + u_{i,j-1}}{(\Delta y)^2}.$$

这对于所有内部网格点 $(i, j = 1, 2, \ldots N - 1)$ 在所有时间都成立。我们排除了边界网格点，因为根据公式 BC，我们已经知道当 $i$ 或 $j$ 等于 0 或 $N$ 时，$u_{i,j}(t) = 0$ 在所有时间都成立。

到目前为止的离散化已将 PDE 简化为关于 $t$ 的二阶 ODE，即

$$\left(\frac{d^2u}{dt^2}\right)_{i,j} = (4.56) + (4.57).$$

求解此 ODE 的一种数值方法是将其转化为两个一阶 ODE 的系统（如我们在 §4.4 中所做的那样），然后使用 SciPy 的 `solve_ivp` 来求解 $u(x_i, y_j, t)$。然而，这种方法的困难在于 `solve_ivp` 只能处理向量（一维数组），因此我们关于二维平面的数据必须首先重塑为一维数组，然后 `solve_ivp` 的输出必须再次重塑为二维数组以进行绘图。虽然这种方法可行，但需要跟踪大量繁琐的索引和数组重塑。你可以想象，如果我们处理的是三维问题，这种重塑会变得更加复杂。

另一种方法是放弃 `solve_ivp`，转而也对*时间*导数进行离散化（使用公式 4.41）。令每个时间步长为 $h$，第 $n$ 个时间步为

$$t_n = nh, \quad n = 0, 1, 2 \ldots$$

然后我们发现，对于时间步 $t_n$（$n \geq 1$）的所有内部网格点 $(x_i, y_j)$，我们有

$$u_{i,j}(t_{n+1}) = -u_{i,j}(t_{n-1}) + 2u_{i,j}(t_n) + h^2 (\partial_{xx}u)_{i,j}(t_n) + h^2 (\partial_{yy}u)_{i,j}(t_n)$$

这告诉我们如何使用先前时间步的数据将 $u$ 推进到下一个时间步。

然而，我们还不能使用公式 4.59 从 $t_0$ 推进到 $t_1$，因为我们不知道 $t_{-1}$ 处的数据。为此，请注意时间步 $t_0 = 0$ 处的时间导数 $\frac{\partial}{\partial t}$ 的对称差分公式为

$$(\partial_t u)_{i,j}(t_0) = \frac{u_{i,j}(t_1) - u_{i,j}(t_{-1})}{2h} \implies u_{i,j}(t_{-1}) = u_{i,j}(t_1) - 2h (\partial_t u)_{i,j}(t_0).$$

将上述代入 (4.59)（其中 $n = 0$）并重新整理得到

$$u_{i,j}(t_1) = u_{i,j}(t_0) + h (\partial_t u)_{i,j}(t_0) + \frac{h^2}{2} (\partial_{xx}u)_{i,j}(t_0) + \frac{h^2}{2} (\partial_{yy}u)_{i,j}(t_0).$$

总之，我们使用 (4.60) 从 $t_0$ 推进到 $t_1$，然后对后续时间步使用 (4.59)。这给出了所有内部网格点在所有时间的振幅 $u(x_i, y_j, t_n)$。

代码 `wave.ipynb` 实现了上述算法，并为 $t \geq 0$ 创建了动画。图 4.21 显示了动画中的一些快照。

代码中的一些要点。

-   函数 `first_step` 和 `next_step` 中进行了大量的向量化操作。确保你理解为什么它们等价于公式 4.60 和 4.59。
-   在将初始条件 (IC2) 定义为 lambda 函数时，我们写 `0*x` 以使输出为二维数组。你认为如果我们让函数返回 `0` 而不是 `0*x` 会发生什么？（我们在 §3.10 的代码 `curl.ipynb` 中使用了相同的技术）。
-   为了在每一帧更新三维曲面，我们清除画布并从头开始重新绘制曲面（使用 `ax.clear()`）。这与我们在 `lorenz.ipynb`（§4.6）中更新三维曲线的方式形成对比，后者我们保留了坐标轴，只更新了数据。在撰写本文时，如果不使用一些笨拙的变通方法，无法对三维曲面进行这种数据更新。

#### 分离变量法

让我们研究是否可以通过遵循上一节概述的步骤来精确求解 $u(x, y, t)$。我们首先寻找形式为

$u(x, y, t) = X(x)Y(y)T(t)$ 的可分离解。

使用边界条件和叠加原理，我们得到

$u(x, y, t) = \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} \sin(m\pi x) \sin(n\pi y) (a_{mn} \cos \lambda t + b_{mn} \sin \lambda t)$, (4.61)

其中特征值 $\lambda = \pi \sqrt{m^2 + n^2}$，$a_{mn}, b_{mn}$ 是待确定的 $m$ 和 $n$ 的函数。

接下来，使用初始条件 (IC1)，我们可以如下确定 $a_{mn}$。

$\sin(2\pi x) \sin(2\pi y) = \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} a_{mn} \sin(m\pi x) \sin(n\pi y) \implies a_{mn} = \begin{cases} 1 & \text{if } (m, n) = (2, 2), \\ 0 & \text{otherwise}. \end{cases}$

使用 (IC2)，我们如下确定 $b_{mn}$。

$0 = \sum_{n=1}^{\infty} \sum_{m=1}^{\infty} \lambda b_{mn} \sin(m\pi x) \sin(n\pi y) \implies b_{mn} = 0$。

将所有内容放在一起，我们找到解

$u(x, y, t) = \sin(2\pi x) \sin(2\pi y) \cos(2\sqrt{2}\pi t)$。 (4.62)

这可用于验证数值解的有效性——参见练习 14d。作为粗略检查，我们从 (4.62) 中看到，余弦项首次在时间 $t = \sqrt{2}/8 \approx 0.177$ s 时消失，此时膜的振幅也应为零。图 4.21 的中间面板证实了这一计算。

#### 讨论

- **正则模态。** 我们非常幸运，问题的初始条件和边界条件允许我们手动精确求解波动方程。相对简单的解 (4.62) 被称为系统的*正则模态*，意味着膜上的所有点都以相同的频率振荡。这在动画中很明显，该动画显示解的行为类似于“驻波”。

  通常，不同的初始和边界条件会产生更复杂的解，如方程 4.61 所示，它可以分解为正则模态的组合（这正是傅里叶级数背后的思想）。

- **$\mathbb{R}^3$ 中的波动方程。** 假设波可以在 $\mathbb{R}^3$ 中向所有方向传播，那么振幅 $u(x, y, z, t)$ 满足三维波动方程
  $$\frac{1}{c^2} \frac{\partial^2 u}{\partial t^2} = \nabla^2 u,$$
  其中常数 $c$ 是波在介质中的速度。上式也可以写成
  $$\square u = 0,$$
  其中 *d'Alembert 算子*（或 *box 算子*）是 $\square := \frac{1}{c^2} \frac{\partial^2}{\partial t^2} - \nabla^2$。

- **物理学中的波动方程。** 以下是一些例子。
  - 真空中的*电场* $\mathbf{E}$ 遵循波动方程
    $$\square \mathbf{E} = 0.$$
    上述方程实际上是用矢量符号写的 3 个方程（即 $\mathbf{E}$ 的每个分量都满足相同的偏微分方程）。磁场 $\mathbf{B}$ 遵循相同的方程。波速 $c$ 是光速。
  - *引力波*，由爱因斯坦在 1916 年预言并于 2016 年首次探测到，可以用一个*张量* $\tilde{h}_{\mu\nu}$ 来描述，在这种情况下，它可以被视为一个 $4 \times 4$ 矩阵，$\mu, \nu = 0, 1, 2, 3$ 是其行和列的索引。振幅 $|\tilde{h}_{\mu\nu}|$ 可以被视为在时空（3 个空间维度 + 时间）中传播的涟漪的大小。广义相对论预测，在真空中，$\tilde{h}_{\mu\nu}$ 满足波动方程
    $$\square \tilde{h}_{\mu\nu} = 0.$$
    这意味着引力波以光速传播。
  - 在量子力学中，粒子由一个*波函数* $\psi(\mathbf{x}, t)$ 描述，该函数以概率的方式描述粒子的物理状态。如果一个粒子具有质量 $m$，它遵循方程
    $$\square \psi = -\frac{mc^2}{\hbar} \psi,$$
    其中 $c$ 是光速，$\hbar$ 是普朗克常数。这可以被视为一个在右边有*源项*的波动方程。

  这些例子告诉我们，波动现象在所有物理尺度上无处不在，从量子到宇宙学。

## 4.10 偏微分方程 II – 波动方程

![图 4.21：波幅 $u(x, y, t)$ 在 $t = 0, 0.17, 0.35$s 时的动画快照。](img/3b19ef036102b26c72fe818c2c2f6c91_214_0.png)

![图 4.21：波幅 $u(x, y, t)$ 在 $t = 0, 0.17, 0.35$s 时的动画快照。](img/3b19ef036102b26c72fe818c2c2f6c91_214_1.png)

![图 4.21：波幅 $u(x, y, t)$ 在 $t = 0, 0.17, 0.35$s 时的动画快照。](img/3b19ef036102b26c72fe818c2c2f6c91_214_2.png)

## wave.ipynb（用于创建波动动画（图 4.31））

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
%matplotlib
```

将区域划分为 $N_y \times N_x$ 个单元

```python
Nx, Ny = 40, 40
```

网格点的 $x$ 和 $y$ 坐标

```python
x = np.linspace(0,1,Nx+1)
y = np.linspace(0,1,Ny+1)
```

单元尺寸 $\Delta x$, $\Delta y$

```python
dx, dy  = x[1]-x[0], y[1]-y[0]
```

步长（时间）

```python
h = 1e-3
```

演化结束时间

```python
Tmax = 3
```

记录快照的时间

```python
T = np.arange(0, Tmax+h, h)
```

常数 $(h/\Delta x)^2$ 和 $(h/\Delta y)^2$

```python
Cx2, Cy2 = (h/dx)**2, (h/dy)**2
```

初始条件 (IC1)

```python
IC1 = lambda x, y : np.sin(2*np.pi*x)*\
                    np.sin(2*np.pi*y)
```

初始条件 (IC2)

```python
IC2 = lambda x, y: 0*x
```

网格点 $(x_i, y_j)$（二维数组）

```python
X, Y = np.meshgrid(x, y)
```

在网格点初始化 (IC1) 和 (IC2)

```python
U = IC1(X, Y)
V = IC2(X, Y)
```

$u_{i,j}(t_{n-1})$

```python
Unm1 = np.zeros((len(x),len(y)))
```

在快照时间 T 的 $u_{i,j}$

```python
Usnap = np.zeros((len(x),len(y),len(T)))
```

方程 4.60 – 从 $t_0$ 到 $t_1$

```python
def first_step(U):
    Ustep = np.zeros((len(x),len(y)))
    Uxx=U[:-2, 1:-1]-2*U[1:-1,1:-1]+U[2:,1:-1]
    Uyy=U[1:-1,:-2] -2*U[1:-1,1:-1]+U[1:-1,2:]
    Ustep[1:-1,1:-1]= U[1:-1,1:-1] + \
        h*V[1:-1,1:-1]+ 0.5*(Cx2*Uxx + Cy2*Uyy)
    return Ustep
```

设置边界条件 (BC)

(4.56) 的分子

(4.57) 的分子

设置内部网格点的 $u_{i,j}$

方程 4.59 – 用于后续时间步

```python
def next_step(U, Unm1):
    Ustep = np.zeros((len(x),len(y)))
    Uxx=U[:-2, 1:-1]-2*U[1:-1,1:-1]+U[2:,1:-1]
    Uyy=U[1:-1,:-2] -2*U[1:-1,1:-1]+U[1:-1,2:]
    Ustep[1:-1,1:-1]=-Unm1[1:-1, 1:-1]+\
        2*U[1:-1,1:-1]+ Cx2*Uxx + Cy2*Uyy
    return Ustep
```

记录 $u_{i,j}(t_0)$

```python
Usnap[:,:,0] = U
```

记录 $u_{i,j}(t_1)$

```python
Usnap[:,:,1] = first_step(U)
```

记录 $n \geq 2$ 时的 $u_{i,j}(t_n)$

```python
for i in np.arange(2, len(T)):
    Usnap[:,:,i] = next_step(Usnap[:,:,i-1],
                             Usnap[:,:,i-2])
```

在每帧中显示每第 10 个时间步

```python
fskip = 10
```

为了速度（减小 fskip 以获得更平滑的动画）

```python
frames = Usnap[:,:, 0::fskip]

# 代码在下一页继续
```

## wave.ipynb（续）

| 第 i 帧的绘图命令 | def plot_ith_frame(i):
    ax.set_xlim([0,1])
    ax.set_ylim([0,1])
    ax.set_zlim([-1,1])
    ax.set_xlabel('x')
    ax.set_ylabel('y')
    ax.set_zlabel('z')
    surf = (ax.plot_surface(X,Y,frames[:,:,i],
        cmap='Spectral', vmax = 1, vmin = -1))
    ax.text(0,0,1.6, f't= {i*fskip*h:.3f} s')
    return surf |
| --- | --- |
| 绘制第 i 帧中的 3D 曲面 | |
| 在图上显示 t 值 | |
| 绘制 t = 0 时的曲面 | fig = plt.figure()
ax = fig.add_subplot(111, projection = '3d')
surf = plot_ith_frame(0)
fig.colorbar(surf, pad=0.1) |
| 在右侧添加颜色条 | |
| 为每帧制作动画 | def animate(i):
    ax.clear()
    surf = plot_ith_frame(i)
    return surf |
| 有多少帧？ | ani = FuncAnimation(fig, animate,
    frames = frames.shape[2])
plt.show() |

### 4.11 练习

1. （数值求解常微分方程）

   a. 使用分离变量法证明初值问题
      $$y'(t) = \frac{y}{t(t+1)}, \quad y(1) = 2, \tag{4.63}$$
      的精确解为 $y = 4t/(t+1)$。
      现在使用前向欧拉法、Heun 法和 RK4 法，以 $h = 0.01$ 数值求解该初值问题。在 $t = 2$ 处获得绝对误差 $|y_{\text{exact}} - y_{\text{numerical}}|$ 的值。哪种方法给出的答案最准确？

   b. 使用积分因子法证明初值问题
      $$w'(t) = w \tan t - \sec t, \quad w(0) = 1,$$
      的精确解为 $w = (1-t) \sec t$。
      使用 (a) 部分中的 3 种方法，以 $h = 0.01$ 数值求解该初值问题。在 $t = 1.57$ 处获得解的绝对误差。你会发现数值解的精度远低于 (a) 部分。为什么？

2. （$E(h)$ 的缩放）考虑初值问题
   $$y'(t) = -y, \quad \text{其中 } y(0) = 2$$
   （参见 §4.3a）。

   a. 使用前向欧拉法、Heun 法和 RK4 法，以步长 $h = 0.01$ 数值求解该初值问题，以获得 $t = 3$ 处的解 $y$。
   b. 改变 $h$ 并绘制绝对误差
      $$E(h) = |y_{\text{exact}}(3) - y_{\text{numerical}}(3)|.$$
      你应该得到类似于图 4.22 的结果。
      计算直线的斜率，从而验证对于这三种方法，$E(h)$ 分别按 $h$、$h^2$ 和 $h^4$ 缩放。
      建议：结合 Eh.ipynb（§2.2）和 odesolver.ipynb（§4.3）。改变 $[0, 3]$ 中的子区间数 $N$，然后计算相应的步长。
      为什么使用 RK4 方法时，我们在图中看到波浪线？

3. （三阶常微分方程）考虑以下初值问题
   $$y''' + y'' - y' - y = 0, \quad \text{其中 } y(0) = 7, \; y'(0) = -3, \; y''(0) = C.$$
   使用 SciPy 的 solve_ivp 求解该初值问题（参见 §4.3 末尾的代码）。然后，在同一组坐标轴上，为几个不同的 $C$ 值绘制 $t \in [0, 5]$ 时的 $y(t)$ 图。
   建议：首先将三阶常微分方程写成三个一阶常微分方程组。
   找到 $C$ 使得当 $t \to \infty$ 时 $y(t) \to 0$。
   （注意：这个问题也可以使用辅助方程法解析求解。）

## 4 复现图4.7。
建议：使用命令 `bbox_to_anchor(x,y)` 通过调整 $x$ 和 $y$ 将图例放置在绘图区域外。

## 5 （卫星轨道）
设 $(x(t), y(t))$ 描述一颗绕行星运行的卫星的二维轨迹。假设行星静止在原点 $(0,0)$。牛顿力学告诉我们，如果卫星的质量与行星的质量相比可以忽略不计，则其轨道满足以下耦合的二阶常微分方程组：

$$\frac{d^2x}{dt^2} = -\frac{Mgx}{(x^2 + y^2)^{3/2}},$$
$$\frac{d^2y}{dt^2} = -\frac{Mgy}{(x^2 + y^2)^{3/2}},$$

其中 $M$ 是行星的质量，$g$ 是其引力加速度。注意，卫星的质量并未出现在这些方程中。

- a. 设 $Mg = 3$，初始条件为 $(x, x', y, y') = (2, 0, 0, -1)$。使用步长 $h = 0.1$ 的RK4方法求解上述常微分方程组，生成直到 $t = 100$ 的轨道动画。
- b. 根据牛顿万有引力理论，可以证明所有可能的卫星轨道都是*圆锥曲线*（即椭圆、双曲线或直线）。你在(a)部分得到的轨道是哪种形状？尝试改变初始条件以生成其他类型的轨道。
- c. 使用前向欧拉法和Heun方法，以 $h = 0.1$ 重新计算(a)部分的轨道。得到的轨道在物理上是否可行？

## 6 （阻尼摆）
按照§4.4的方式设置一个摆，并增加摩擦力（例如，由于空气阻力）。假设摩擦力与摆的角速度成正比，则角位移 $\theta(t)$ 的常微分方程为

$$\theta'' + \frac{b}{m}\theta' + \frac{g}{\ell}\sin\theta = 0, \quad (4.64)$$

其中 $m$ 是摆锤的质量（单位：kg），常数 $b$ 是*阻尼系数*。

- a. 令 $\Omega := \sqrt{\left|\frac{b^2}{4m^2} - \frac{g}{\ell}\right|}$。
利用小角度近似（$\sin\theta \approx \theta$）和辅助方程法，证明近似解由下式给出

$$\theta_{\text{approx}}(t) = \begin{cases} e^{-bt/2m} (A \cosh \Omega t + B \sinh \Omega t), & \text{若 } \Omega^2 > 0, \\ e^{-bt/2m} (A + Bt), & \text{若 } \Omega^2 = 0, \\ e^{-bt/2m} (A \cos \Omega t + B \sin \Omega t), & \text{若 } \Omega^2 < 0. \end{cases}$$

其中 $A$ 和 $B$ 是待定常数。

- b. 假设 $\theta(0) = 0$ rad，$\theta'(0) = 2$ rad/s，且 $\ell = 1$m。
以代码 `pendulum.ipynb` 为起点，假设

$$\frac{b}{m} = 0.5\sqrt{g}, \quad 2\sqrt{g} \text{ 和 } 3\sqrt{g}.$$

绘制从 $t = 0$ 到 $5$ s 的 $\theta(t)$ 曲线。将这3条曲线绘制在同一坐标系中。

- c. 对于(b)部分给定的初始条件，通过证明 $A = 0$ 以及

$$B = \begin{cases} \theta'(0) & \text{若 } \Omega = 0, \\ \theta'(0)/\Omega, & \text{其他情况}. \end{cases}$$

来获得 $\theta_{\text{approx}}(t)$。

- d. 对于(b)部分中 $b/m$ 的每个值，将近似解和数值解绘制在同一坐标系中。近似解看起来准确吗？（你可能希望量化其准确性。）
验证随着初始角速度 $\theta'(0)$ 的增加，小角度近似的准确性会降低。

- e. (b)部分中 $b/m$ 的三个值分别对应*欠阻尼*、*过阻尼*或*临界阻尼*摆。解释哪种情况对应哪种阻尼，并说明它们为何被如此命名。

## 7 （倒立摆）
以代码 `pendulum.ipynb` 作为以下问题的起点。
观看此视频$^7$。
视频展示了一个由长度为 $\ell$ 的杆制成的摆，连接到一个上下移动的支点。设 $\theta$ 为杆与竖直方向的夹角（即当杆指向下方时 $\theta = 0$）。本题的目标是研究倒立（“倒置”）摆变得稳定的情况。
假设在时间 $t$，支点的位置为

$$y_{\text{pivot}} = A \cos(\omega t),$$

其中 $A$ 和 $\omega$ 是决定支点振荡幅度和频率的常数。直观上，很明显，如果 $A = 0$（支点不移动），则向下摆 $\theta = 0$ 是稳定平衡，而倒立摆 $\theta = \pi$ 是不稳定平衡。

当支点开始上下移动时，可以证明 $\theta(t)$ 满足以下常微分方程：

$$\theta'' + \left(\frac{g}{\ell} - \frac{\omega^2 A}{\ell} \cos \omega t\right) \sin \theta = 0.$$

在本题中，设 $\ell = 0.5$ m，$g = 9.8$ m/s$^2$。使用初始条件 $\theta(0) = 3.1$。

- a. 生成倒立摆的动画。
- b. 设 $A = 0$ 以确保摆的行为符合预期。
- c. 调整 $A$、$\omega$ 和 $\theta'(0)$，使摆稳定在倒立位置。

## 8 （进一步探索双摆）
以代码 `doublependulum.ipynb` 作为每个问题的起点。

- a. 将双摆设置为初始时完全倒立，即设 $\theta_1(0) = \theta_2(0) = \pi$ 且 $\theta_1'(0) = \theta_2'(0) = 0$（假设摆锤由无质量杆连接）。这是一个不稳定平衡。然而，理论上我们应该预期完全没有运动。动画是否支持这一预测？如果不支持，请解释原因。
- b. 通过生成两个双摆（在同一坐标系中）的动画，使用几乎相同的初始条件，直观地展示双摆对初始条件的敏感性。动画应显示摆的运动在某个时间点之前几乎完全相同，之后突然变得截然不同。
- c. 这是另一种可视化双摆对初始条件敏感性的方法。使用初始条件 $(\theta_1, \theta_1', \theta_2, \theta_2') = (2 + \varepsilon, 0, 1, 0.1)$，其中 $\varepsilon = 0$，$10^{-3}$ 和 $10^{-5}$（如图4.9所示），绘制从 $t = 0$ 到 30s 在 $(\theta_1, \theta_2)$ 相空间中的轨迹。$\varepsilon = 10^{-3}$ 的图如图4.23所示。你的其他图应该看起来非常不同。这些图中由于 $\varepsilon$ 的微小变化而产生的剧烈变化，展示了双摆的混沌特性。
- d. 我们如何使双摆*更具混沌性*？例如，增加比值 $m_1/m_2$ 如何影响双摆的行为？它会变得“更”混沌还是“更不”混沌？提出一个猜想并通过动画验证。（实际上可以使用李雅普诺夫指数 $\lambda$ 来衡量系统的混沌程度，但本题不要求你计算 $\lambda$。）
- e. 研究双摆演化对步长 $h$ 选择的敏感性。你可能希望绘制不同 $h$ 值下在 $(\theta_1, \theta_2)$ 平面上的轨迹。

## 9 （进一步探索洛伦兹方程）
以代码 `lorenz.ipynb` 作为每个问题的起点。

- a. 使用动画验证下表中列出的 $r$ 值下轨迹的行为，保持 $\sigma = 10$ 和 $b = 8/3$。（表格改编自[6]。）使用动画解释“瞬态混沌”这一短语的含义。

| $r$ 范围 | 行为 |
| :--- | :--- |
| $0 < r < 1$ | 原点是吸引子。 |
| $1 < r < 13.93$ | $\mathbf{x}^{\pm}$ 是吸引子。 |
| $13.93 < r < 24.06$ | “瞬态混沌”。 |
| $r > 24.06$ | 出现奇异吸引子。 |
| $r > 313$ | 存在周期轨道。 |

- b. 绘制图4.12，该图显示了两个具有几乎相同初始条件的轨迹的 $x(t)$。
- c. 创建一个3D动画，展示图4.12中的两个轨迹在同一组 $(x, y, z)$ 坐标轴上同时演化。
- d. 求解洛伦兹方程所使用的数值方法是否重要？
尝试使用 `scipy.solve_ivp` 中的两种不同方法（例如，RK45 和 DOP853——输入 `help(solve_ivp)` 查看其他方法）求解洛伦兹方程。将这些方法得到的 $x(t)$（例如）绘制在同一图表上。

## 10 （进一步探索逻辑斯谛映射）
以代码 `logistic.ipynb` 作为每个问题的起点。

- a. 绘制图4.13的右下角面板。验证无论初始值 $x_0 \in [0, 1]$ 如何，都会出现混沌行为。
- b. 生成一个飞行动画，放大逻辑斯谛方程的分岔图，展示其分形结构。
建议：从窗口 $[3.84, 3.855] \times [0.45, 0.54]$ 开始，到窗口 $[3.85213, 3.85219] \times [0.4646, 0.4664]$ 结束。对端点进行线性插值，并在每一帧中绘制分岔图。开始时使用较少的帧数，当你确信代码有效时再增加帧数。将动画保存为 `.mp4` 文件。
- c. 通过检查分岔图或其他方法，估计产生周期-5轨道的 $r$ 值。

d. 考虑映射 $x_{n+1} = r - x_n^2$，其中 $x_0$ 从 $[-2, 2]$ 中随机选取，$r \in [0, 2]$（这是逻辑斯蒂映射的一个变体）。
绘制分岔图并定位前4个分岔点 $b_i$。计算比值
$$\frac{b_{n-1} - b_{n-2}}{b_n - b_{n-1}}.$$
（你应该会得到一个接近费根鲍姆常数的数值。）

## 11（流行病学中的SIR模型）

疾病在人群中的传播可以使用著名的 *SIR* 模型来建模，其中 $S$、$I$ 和 $R$ 都是时间 $t$（以天为单位）的函数，取值范围在 $[0, 1]$ 内。

- $S(t)$ 是人群中对疾病 *易感*（但尚未感染）的比例，
- $I(t)$ 是人群中对他人具有 *传染性* 的比例，
- $R(t)$ 是人群中已 *康复* 并对疾病具有免疫力的比例。

SIR模型的常微分方程为：

$$\frac{\mathrm{d}S}{\mathrm{d}t} = -\beta SI,$$
$$\frac{\mathrm{d}I}{\mathrm{d}t} = \beta SI - \gamma I,$$
$$\frac{\mathrm{d}R}{\mathrm{d}t} = \gamma I,$$

其中常数 $\beta$ 称为 *接触率*（从易感到传染的转变率），$\gamma$ 是 *康复率*（从传染到康复的转变率）。
下图简要总结了该模型。

![](img/3b19ef036102b26c72fe818c2c2f6c91_222_0.png)

将这些常微分方程相加可知 $(S + I + R)' = 0$，这意味着 $S + I + R$ 在所有时间都是常数。我们将设定 $S + I + R = 1$。我们说人群被 *划分* 为这三类。
在本题中，设 $\gamma = 0.1$，$I(0) = 10^{-3}$，$R(0) = 0$。目前我们取 $\beta = 0.2$，但将在第(c)部分改变它。

a. 使用 `solve_ivp` 求解该系统。然后，在同一坐标轴上，绘制 $S$、$I$、$R$ 作为 $t \in [0, 100]$ 的函数的图像。
b. 绘制轨迹图，展示系统在 $(I, S)$ 相空间中的演化。换句话说，绘制 $S$ 关于 $I$ 的图像。此外，
    i. 判断在此图中轨迹是向上还是向下移动。
    ii. 从图中，写出轨迹具有垂直切线时的 $S$ 值。解释为什么这个值对应于 $\gamma/\beta$。
c. 在第(a)部分中为 $\beta$（范围从0到1）添加一个滑块。然后，回答以下问题。
    i. 描述当接触率非常高（$\approx 1$）或非常低（$\approx 0$）时，$S$、$I$ 和 $R$ 的长期行为。这些行为是否反映了现实世界中可能发生的情况？
    ii. 当 $\beta = 1$ 时，在疾病爆发高峰期，有多少比例的人口被感染？这个高峰期发生在何时？（答案：67%，发生在第10天。）

关于数学流行病学的进一步阅读，请参见 [32] 和 [120]（后者是关于COVID-19传播数学建模的入门读物）。

## 12（进一步探索分形）

a. 使用代码 `mandelbrot.ipynb` 作为本题的起点。
将方程4.31中的映射 $f_c(z)$ 替换为以下映射，并绘制生成的分形。你可以假设逃逸准则（引理2）仍然适用。

    i. （“燃烧船” [145]）
    $$f_c(z) = (|\text{Re}(z)| + i|\text{Im}(z)|)^2 + c, \quad z_0 = 0.$$
    ii. （三叉戟与多叉戟 [51]）：
    $$f_c(z) = \bar{z}^k + c, \quad z_0 = 0,$$
    其中 $k = 2, 3, 4 \dots$
    iii. （“多布罗特”集）
    $$f_c(z) = z^k + c \quad z_0 = 0,$$
    其中 $k = 3, 4, 5 \dots$

在每种情况下，放大图像并探索其分形结构。
建议：你可能需要做的不仅仅是更改代码中的迭代映射。特别是，其中一些分形可能不具有与曼德博集相同的对称性。此外，为了加快研究速度，请从相对较低的分辨率开始，以确定最佳的绘图窗口。

b. 通过修改 `mandelbrot3D.ipynb`，绘制图4.19。
建议：使用下面的代码片段将两个图形上下堆叠，中间不留空隙。

```python
fig = plt.figure()
ax1 = fig.add_subplot(211)
...
ax2 = fig.add_subplot(212)
...
plt.subplots_adjust(hspace=0)
plt.setp(ax1.get_xticklabels(), visible=False)
yticks = ax2.yaxis.get_major_ticks()
yticks[-1].label1.set_visible(False)
```

c. *（朱利亚集）* 在复映射 $f_c$（方程4.31）中，让我们采取另一种视角：不是固定 $z_0$ 而改变 $c$，而是固定 $c$ 而改变 $z_0$。
更准确地说，我们想要研究 $z_0 \in \mathbb{C}$ 在迭代映射 $f_c(z)$ 下的轨道。
一个轨道要么逃逸到无穷远，要么保持有界。这两种行为之间的边界称为 $f_c$ 的 *朱利亚集*。*加斯顿·朱利亚*（1893–1978）与他的法国数学家同行 *皮埃尔·法图*（1878–1929）被认为是动力系统领域的先驱。

![](img/3b19ef036102b26c72fe818c2c2f6c91_224_0.png)

图4.24：*杜阿迪的兔子*。明暗区域之间的边界是 $f_c(z) = z^2 + c$ 在 $c = -0.17 + 0.78i$ 时的朱利亚集。

$c = -0.17 + 0.78i$ 的朱利亚集如图4.24所示。

    i. 重现此图并研究其他 $c$ 值的朱利亚集。
    要绘制朱利亚集，你只需要对 `mendelbrot.ipynb` 进行很少的修改。以下是一些要点。
    - 在代码开始时固定 $c$。
    - 对于每个 $z_0$，迭代映射 $f_c$，同时检查 $|z_n|^2 < 1000$（例如）。
    - 利用映射 $f_c$ 下 $z \to -z$ 的对称性。你只需要检查区域 $\text{Im } z \ge 0$ 中的点。要获得 $\text{Im } z \le 0$ 的图像，只需将图像左右翻转并上下颠倒即可。

    ii. 生成其他 $c$ 值的朱利亚集。关于 $c \in \mathcal{M}$ 和 $c \notin \mathcal{M}$ 的朱利亚集，你能得出什么结论？（提示：从 *连通性* 的角度思考。）

## 13（进一步探索热方程）

使用代码 `heat.ipynb` 作为每个问题的起点。

a. 使用初始条件 $u(x,0) = \sin(5\pi x/2)$ 和以下边界条件求解一维热方程4.3。生成 $u(x,t)$ 的动画，其中 $t \in [0, 0.5]$，$x \in [0, 1]$。

    i. *（可变左端点）* $u(0,t) = \sin(20t)$，$u(1,t) = 1$。
    ii. *（可变端点）* $u(0,t) = \sin(20t)$，$u(1,t) = \cos(10t)$。
    iii. *（诺伊曼边界条件）* $\frac{\partial u}{\partial x}(0,t) = \frac{\partial u}{\partial x}(1,t) = 0$。

建议：只需对 `heat.ipynb` 中的 `derivs` 函数进行少量修改即可包含端点数据。对称差分公式不能应用于端点的 $x$ 导数，因此请改用前向或后向差分公式。你的 $u(x,t)$ 动画不应包含任何扭结或不连续点。

b. *（带源项的热方程）* 如果在 $t > 0$ 时，整根杆继续被加热（或冷却），热方程变为

$$\frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial x^2} + q(x),$$

其中 $q(x)$ 称为 *源项*，$q > 0$ 对应加热，$q < 0$ 对应冷却。假设对于 $x \in [0, 1]$，源项由下式给出：

$$q(x) = x(1-x).$$

使用初始条件 $u(x,0) = \sin(5\pi x/2)$ 和边界条件 $u(0,t) = 0$ 与 $u(1,t) = 1$，生成 $u(x,t)$ 直到 $t = 1$ 的动画。
通过求解偏微分方程并忽略时间导数，获得稳态温度分布的表达式。在你的动画中绘制代表稳态温度的曲线。你应该会看到时间相关的解趋近于这条曲线。

c. 对于§4.9中提出的原始热方程问题，在某个固定时间（例如 $t = 0.1$）比较级数（精确）解4.53与数值解。将它们绘制在同一坐标轴上，并注意级数解需要多少项才能与数值解相似。显然，这取决于你选择的 $\Delta x$ 和 $h$。
通过绘制分数差来量化数值解的准确性。

d. 再次求解离散化的热方程（4.42）-（4.44），但这次不使用 `solve_ivp`，而是使用前向差分方法。
探索不同的 $\Delta x$ 和 $\Delta t$ 选择。当稳定性条件（4.54）不满足时会发生什么？

### 4.11 练习

14 *（进一步探索波动方程）* 以代码 `wave.ipynb` 作为以下每个问题的起点。

a. 降低代码 `wave.ipynb` 的维度，使其求解以下一维波动方程：

$$\frac{\partial^2 u}{\partial t^2} = \frac{\partial^2 u}{\partial x^2}, \quad x \in (0, 1),$$
初始条件为 $$u(x, 0) = \sin(2\pi x),$$
$$\frac{\partial u}{\partial t}(x, 0) = 0,$$
边界条件为 $$u(1, t) = u(0, t) = 0.$$

这需要通读代码并删除 $y$ 维度。正确完成后，你的代码应生成一个弦以简正模式振动的二维动画。
使用初始三角波形
$$u(x, 0) = 1 - |2x - 1|$$
重复该动画。

b. *（非平凡边界条件）* 假设由二维波动方程 (4.55) 建模的振动膜在一边受到迫动，使得边界条件 (BC) 变为：
$$u(x, y, t) = \begin{cases} \sin(2t) \sin(2\pi x) & \text{if } y = 0, \\ 0 & \text{if } y \neq 0 \text{ and } (x, y) \in \partial S. \end{cases}$$
生成 $t \in [0, 3]$ 时振动膜的动画。建议：这涉及对代码中 `next_step` 函数的微小修改。

c. 修改动画，生成一个演变的热图（参见 §3.9）而不是振动的三维曲面。

d. 对于 §4.10 中提出的原始波动方程问题，将波动方程的数值解与可分离解 (4.62) 进行比较。通过绘制它们之间的差异并观察最大值来实现。（这取决于你对 $\Delta x$、$\Delta y$ 和 $h$ 的选择——注意潜在的不稳定性。）

# 第五章

# 线性代数

![](img/3b19ef036102b26c72fe818c2c2f6c91_228_0.png)

图 5.1：*关孝和*（约1640–1708），一位日本学者，他的许多数学发现早于西方世界。他是第一个研究矩阵行列式并用其求解线性方程组的人，比莱布尼茨做出相同发现早了十年。（图片来源：[214]。）

线性代数向学生介绍与向量和矩阵相关的抽象概念。一些学生可能在学校已经接触过矩阵（有些人甚至知道如何计算 3 × 3 行列式），但只有在大学里，矩阵才被视为 *向量空间* 中的对象。学生将发现，矩阵不仅仅是一个数字网格，还与 *行空间*、*列空间* 和 *零空间* 等结构相关联。每个矩阵也可以被视为 *线性变换* 的一种表示，这种变换具有几何解释（例如旋转、放大、剪切或变换的组合）。在本章中，我们将看到如何借助 Python 来理解和可视化这些抽象结构和变换。

线性代数已被研究了数千年，主要是在求解具有多个未知数的线性方程组的背景下（最早的矩阵早在公元前200年就出现在中国——见图5.2）。该学科在伯克霍夫和麦克莱恩的开创性著作 [26]（及其后续版本 [27]）中得到了现代综合。如今，线性代数在机器学习和数据科学的发展中发挥着关键作用——参见 [2, 195]。本章将探讨一个应用于图像缩减的例子（§5.8）。

有许多优秀的线性代数入门教材。一些著名的现代参考文献是 [14, 104, 125]，特别是 [194]。

![](img/3b19ef036102b26c72fe818c2c2f6c91_229_0.png)

图 5.2：《九章算术》重印本的一页，这是一部匿名的中国文本，起源于公元前200-100年。这一页描述了一个涉及3个未知数的谷物生产问题。翻译和解决方案将在本章中讨论——见公式 5.2。（图片来源：[221]）

### 5.1 *SymPy 基础*

我们将在本章中使用的主要工具之一是 *SymPy*，一个用于符号计算的 Python 库。它可以帮助我们解决繁琐的代数方程并简化复杂的表达式，尽管正如我们稍后将看到的，用户在解释 SymPy 的结果时必须保持警惕。SymPy 网站有一个优秀的入门指南¹，包括常见错误和陷阱（所有新用户的必读材料）。SymPy 有大量线性代数函数，其中一些将在本章中需要符号结果或精确表达式时使用。

另一个用于计算线性代数的工具是 SciPy 的 `linalg` 库（`scipy.linalg`）。当需要数值（而非符号）答案时（特别是当绘图需要 numpy 数组时），我们将使用它。NumPy 也有一个 `linalg` 库（`numpy.linalg`）。然而，`scipy.linalg` 包含了 `numpy.linalg` 的所有功能，因此建议你始终使用 `scipy.linalg`。

值得一提的是其他可以免费使用的流行数值线性代数替代方案。（它们的用途不仅限于线性代数。）

¹ https://docs.sympy.org/latest/tutorials/intro-tutorial/index.html

- Julia (https://julialang.org)
- Sage (https://www.sagemath.org)
- GNU Octave (https://octave.org)

在下一节中，我们将快速总结基本的线性代数知识，并展示如何使用数值方法（使用 NumPy 和 SciPy）和符号方法（使用 SymPy）来演示这些概念。

### 5.2 线性代数的基本概念

本节中的所有代码片段都应以以下几行开始：

```
import numpy as np
import scipy.linalg as LA
import sympy as sp
```

#### 矩阵

| 矩阵与基本运算 | |
| :--- | :--- |
| **定义矩阵** | |
| 数值：$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ | `A = np.array([[1,2], [3,4]])` |
| 符号：$B = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ | `a,b,c,d = sp.symbols("a,b,c,d")`<br>`B = sp.Matrix([[a,b], [c,d]])` |
| **单位矩阵和零矩阵** | |
| $I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ 和 $Z = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}$ | |
| 数值 | `I = np.eye(2)`<br>`Z = np.zeros((2,3))` |
| 符号 | `I = sp.eye(2)`<br>`Z = sp.zeros(2,3)` |
| **矩阵乘法** | |
| 数值：$A^2$（小心！$A*A$ 和 $A**2$ 都表示逐元素平方） | `A@A` |
| 符号：$B^2$ | `B*B   # 或 B**2 或 B@B` |
| **转置** | |
| 数值：$A^T$ | `A.T   # 或 np.transpose(A)` |
| 符号：$B^T$ | `B.T` |
| **求行列式** | |
| 数值：$\det A = -2$ | `LA.det(A)` |
| 符号：$\det B = ad - bc$ | `B.det()` |
| **求逆** | |
| 数值：$A^{-1}$ | `LA.inv(A)` |
| 符号：$B^{-1}$ | `B**-1` |

以下是关于上述概念的一些重要提示。

- **矩阵乘法**是结合的，这意味着

$$(AB)C = A(BC).$$

但矩阵乘法不是交换的，*即* $AB$ 并不总是等于 $BA$。

- $A$ 的 **转置**（记为 $A^T$）是一个矩阵，其中 $A$ 的行/列变成了 $A^T$ 的列/行（即行和列互换）。$AB$ 的转置不是 $A^T B^T$。实际上，顺序是相反的：

$$(AB)^T = B^T A^T.$$

- $2 \times 2$ 矩阵的 **行列式** 定义为

$$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc.$$

这源于平行四边形面积的表达式——参见 §5.5 中的讨论。
$3 \times 3$ 矩阵的行列式是

$$\begin{vmatrix} a & b & c \\ d & e & f \\ g & h & i \end{vmatrix} = a \begin{vmatrix} e & f \\ h & i \end{vmatrix} - b \begin{vmatrix} d & f \\ g & i \end{vmatrix} + c \begin{vmatrix} d & e \\ g & h \end{vmatrix}$$
$$= a(ei - fh) - b(di - fg) + c(dh - eg)$$

这是按第一行展开的结果，尽管也可以使用任何行或列。
矩阵 $A$ 的行列式可以写为 $|A|$ 或 $\det A$。

- $A$ 的 **逆** 是矩阵 $A^{-1}$，使得 $AA^{-1} = A^{-1}A = I$。要找到 $AB$ 的逆，与转置相同的反序规则适用：

$$(AB)^{-1} = B^{-1}A^{-1}.$$

矩阵的逆存在当且仅当其行列式非零，此时矩阵被称为 *可逆的*。对于大多数数值目的，通常避免求矩阵逆的显式表达式。我们将在 §5.4 中解释如何以及为何这样做。

#### 行化简与 RREF

给定一个矩阵，可以执行行操作将其化简为更简单的形式。这些行操作（也称为 *高斯消元法*，尽管其使用早于高斯）是：

- 将第 $i$ 行乘以常数 $c$（记为 $R_i : cR_i$）
- 交换第 $i$ 行与第 $j$ 行（记为 $R_i \leftrightarrow R_j$）
- 将第 $i$ 行的 $c$ 倍加到第 $j$ 行（记为 $R_j : R_j + cR_i$）

这些操作通常用于将矩阵化简为 *行阶梯形*（REF），这意味着：

##### 行阶梯形

1.  全为零的行位于矩阵的最后。
2.  每一行的首非零元（即第一个非零元素）位于上一行首非零元的右侧。

此外，如果所有首非零元都是1，并且每个首1是其所在列中唯一的非零元素，则称该矩阵为*简化行阶梯形（RREF）*。

以下示例展示了如何将一个 $3 \times 3$ 矩阵 $A$ 化简为行阶梯形。

$$A = \begin{pmatrix} 1 & 2 & -1 \\ 2 & 1 & -2 \\ -3 & 1 & 1 \end{pmatrix} \xrightarrow[R_3: R_3 + 3R_1]{R_2: R_2 - 2R_1} \begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 7 & -2 \end{pmatrix} \xrightarrow{R_3: R_3 + \frac{7}{3}R_2} \begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix}.$$

可以进一步将其化简为简化行阶梯形

$$\begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix} \xrightarrow[R_3: -\frac{1}{2}R_3]{R_2: -\frac{1}{3}R_2} \begin{pmatrix} 1 & 2 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} \xrightarrow[R_1: R_1 + R_3]{R_1: R_1 - 2R_2} \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$$

我们看到，原矩阵的简化行阶梯形就是 $3 \times 3$ 单位矩阵。（事实上，任何可逆矩阵的简化行阶梯形都是单位矩阵。）

要在Python中获得上述矩阵的简化行阶梯形，我们使用SymPy。

```python
A = sp.Matrix([[1, 2, -1], [2, 1, 2], [-3, 1, 1]])
A.rref()[0]
```

函数 `rref` 给出两个输出：第一个是矩阵的简化行阶梯形，第二个是一个元组，包含首非零元所在列的索引。

将矩阵化简为其行阶梯形（REF）或简化行阶梯形（RREF）可以表示为对 $A$ 进行一系列矩阵乘法。例如，交换 $3 \times 3$ 矩阵 $A$ 的前两行可以写成 $L_1A$，其中

$$L_1 = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

类似地，对 $A$ 执行行操作 $R_3 : R_3 - 7R_2$ 可以表示为 $L_2A$，其中

$$L_2 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & -7 & 1 \end{pmatrix}.$$

我们将在第5.4节讨论LU分解时看到这些矩阵为何重要。

##### 求解线性方程组

这里 $A$ 是一个 $m \times n$ 矩阵，$\mathbf{x} = (x_1, x_2, \dots x_n)^T$，且 $\mathbf{b} \in \mathbb{R}^n$。方程5.1表示一个包含 $m$ 个线性方程和 $n$ 个未知数的方程组。我们希望理解该方程组何时有唯一解、多个解（有多少个？）或无解。这将在第5.3节讨论。

第5.4节将讨论四种（手工）求解 $A\mathbf{x} = \mathbf{b}$ 的方法。现在，让我们看看Python如何帮助我们求解一个出现在中国古代典籍《九章算术》（*jiǔ zhāng suàn shù*，约公元前200-100年匿名撰写）中的线性方程组。以下是第八章的第一个问题。译文改编自[122]。

> “今有上禾三秉，中禾二秉，下禾一秉，实三十九斗；
>
> 上禾二秉，中禾三秉，下禾一秉，实三十四斗；
>
> 上禾一秉，中禾二秉，下禾三秉，实二十六斗。
>
> 问上、中、下禾实一秉各几何？”

（*一秉*约合10升。）

设 $x, y, z$ 分别为上、中、下禾一秉的谷物斗数。则问题转化为方程组：

$$\begin{aligned} 3x + 2y + z &= 39 \\ 2x + 3y + z &= 34 \\ x + 2y + 3z &= 26 \end{aligned} \implies \begin{pmatrix} 3 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 2 & 3 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 39 \\ 34 \\ 26 \end{pmatrix}. \tag{5.2}$$

| 求解线性方程组 (5.2) | |
| :--- | :--- |
| 数值解：$(9.25, 4.25, 2.75)$ | `A = np.array([[3,2,1],[2,3,1],[1,2,3]])`<br>`b = np.array([39, 34, 26])`<br>`LA.solve(A,b)` |
| 符号解：$\left(\frac{37}{4}, \frac{17}{4}, \frac{11}{4}\right)$ | `x,y,z = sp.symbols("x,y,z")`<br>`A = sp.Matrix([[3,2,1],[2,3,1],[1,2,3]])`<br>`b = sp.Matrix([39, 34, 26])`<br>`sp.linsolve((A, b), x, y, z)` |

在《九章算术》中，该问题的解法本质上是通过行化简（尽管使用的是列）得到的。人们普遍认为，这是最早明确使用矩阵来解决数学问题的实例。

##### 更高级的概念与定义

这里我们收集了在入门线性代数中有用的非详尽定义列表。

###### 向量空间的定义

一个**向量空间** $V$ 是一个包含对象（称为*向量*）的集合，这些对象可以相加或与实数相乘。取任意 $\mathbf{u}, \mathbf{v}, \mathbf{w} \in V$ 和 $a, b \in \mathbb{R}$。以下公理必须满足。

- （加法和标量乘法的封闭性）$\mathbf{u} + \mathbf{v} \in V$ 且 $a\mathbf{u} \in V$。
- （加法的交换律）$\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$。
- （加法的结合律）$(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$。
- （标量乘法的结合律）$a(b\mathbf{u}) = (ab)\mathbf{u}$。
- （单位元的存在性）$\exists \mathbf{0} \in V$ 使得 $\forall \mathbf{u} \in V, \mathbf{u} + \mathbf{0} = \mathbf{u}$。
- （加法逆元的存在性）$\forall \mathbf{u} \in V, \exists (-\mathbf{u}) \in V$ 使得 $\mathbf{u} + (-\mathbf{u}) = \mathbf{0}$。
- （对标量加法的分配律）$a(\mathbf{u} + \mathbf{v}) = a\mathbf{u} + a\mathbf{v}$。
- （对标量加法的分配律）$(a + b)\mathbf{u} = a\mathbf{u} + b\mathbf{u}$。
- （标量单位元）$1\mathbf{u} = \mathbf{u}$。

从最广泛的意义上说，线性代数可以被视为对向量空间的研究。你现在应该熟悉 $\mathbb{R}^n$ 中的向量，它是一个包含 $n$ 元组向量 $\mathbf{x} = (x_1, x_2, \dots x_n)$ 的向量空间。还有一些不太明显的向量空间例子，例如 $\mathcal{P}_n$——所有次数不超过 $n$ 的多项式的集合——我们将在第5.10节（格拉姆-施密特正交化过程）中学习它。

###### 与向量和向量空间相关的定义

- **线性无关** 如果方程
$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_n\mathbf{v}_n = \mathbf{0}$$
只有平凡解 $c_1 = c_2 = \dots = c_n = 0$，则称向量组 $\{\mathbf{v}_1, \mathbf{v}_2, \dots \mathbf{v}_n\}$ 是线性无关的。
- **线性组合** 向量 $\mathbf{v}_1, \mathbf{v}_2, \dots \mathbf{v}_n$ 的一个线性组合是向量
$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_n\mathbf{v}_n$$
其中 $c_1, c_2, \dots c_n$ 是给定的常数。
- **张成空间** 一组向量 $\{\mathbf{v}_1, \mathbf{v}_2, \dots \mathbf{v}_n\}$ 的张成空间是所有可能的 $\mathbf{v}_i$ 的线性组合的集合。
- **基** 向量空间 $V$ 的一个基是一个线性无关的向量组 $\{\mathbf{e}_i\}_{i=1}^n$，其张成空间是 $V$。
- **维数** 向量空间 $V$ 的维数是其基中向量的个数。例如，如果 $V$ 有基 $\{\mathbf{e}_i\}_{i=1}^n$，则 $V$ 的维数是 $n$。我们记作 $\dim V = n$。

###### 与矩阵相关的定义

设 $A$ 是一个 $m \times n$ 矩阵。将其行记为 $\mathbf{r}_1, \mathbf{r}_2, \dots \mathbf{r}_m$。将其列记为 $\mathbf{c}_1, \mathbf{c}_2, \dots \mathbf{c}_n$。

- **行空间与列空间** $A$ 的行空间是 $\operatorname{span}(\mathbf{r}_1, \mathbf{r}_2, \dots \mathbf{r}_m)$。列空间是 $\operatorname{span}(\mathbf{c}_1, \mathbf{c}_2, \dots \mathbf{c}_n)$。
- **秩** $A$ 的秩是其行空间的维数（或者等价地，其列空间的维数）。
- **零空间** $A$ 的零空间（有时写作 *null space*）是方程 $A\mathbf{x} = \mathbf{0}$ 的所有解 $\mathbf{x}$ 的集合。
- **零度** $A$ 的零度是其零空间的维数。

###### 与线性变换相关的定义

设 $T : V \to W$ 是从 $V$ 到 $W$ 的映射（两者都是向量空间）。假设对于所有 $\mathbf{u}, \mathbf{v} \in V$ 和所有 $\alpha \in \mathbb{R}$，我们有

$$T(\mathbf{u} + \alpha\mathbf{v}) = T(\mathbf{u}) + \alpha T(\mathbf{v}). \tag{5.3}$$

那么，$T$ 被称为一个*线性变换*。

- **像** $T$ 的像定义为

$$\text{im } T = \{T(\mathbf{v}) : \mathbf{v} \in V\}.$$

- **核** $T$ 的核定义为

$$\text{ker } T = \{\mathbf{v} : T(\mathbf{v}) = \mathbf{0}\}.$$

在 $V = \mathbb{R}^n$ 且 $W = \mathbb{R}^m$ 的情况下，线性变换 $T$ 可以用一个 $m \times n$ 矩阵 $A$ 表示。在第5.5节，我们将可视化与矩阵相关联的线性变换的几何作用。

特别地，$\text{im } T$ 正是 $A$ 的列空间，而 $\text{ker } T$ 是 $A$ 的零空间。这些关系将在第5.9节（秩-零度定理）中讨论。

###### Python中的一些高级线性代数概念

| 设 $A = \begin{pmatrix} 1 & -1 & -1 \\ 0 & 0 & 1 \\ 0 & 0 & 1 \end{pmatrix}$ | $A=\text{sp.Matrix}([[1,-1,-1],[0,0,1],[0,0,1]])$ |
| :--- | :--- |
| **秩** | $A.\text{rank}()$ |
| **行空间与列空间**<br>结果是行/列空间的基向量 | $A.\text{rowspace}()$<br>$A.\text{columnspace}()$ |
| **使用SymPy的零空间与零度**<br>零空间<br>零度 | $\text{NullSpace}=A.\text{nullspace}()$<br>$\text{len}(\text{NullSpace})$ |
| **使用scipy.linalg的零空间与零度**<br>零空间<br>零度 | $A=\text{np.array}([[1,-1,-1],[0,0,1],[0,0,1]])$<br>$\text{NullSpace} = \text{LA.null\_space}(A)$<br>$\text{NullSpace.shape}[1]$ |

SymPy 的 `nullspace` 命令或 SciPy 的 `null_space` 命令的输出是零空间的基向量集合。

$$\text{SymPy} : \begin{pmatrix} 1 & 1 & 0 \end{pmatrix} \quad \text{scipy.linalg} : \begin{pmatrix} -7.07106781 \times 10^{-1} & -7.07106781 \times 10^{-1} & 8.86511593 \times 10^{-17} \end{pmatrix}.$$

在第二个向量中，最后一个元素是一个小于机器精度的量（参见 §2.2）。因此，这两个答案是一致的。同时请注意，$-7.07106781 \times 10^{-1}$ 旨在表示 $-\frac{1}{\sqrt{2}}$。这源于 SciPy 方法总是给出归一化的基向量。

#### 可逆矩阵定理

入门线性代数的大部分内容可以由以下一系列结果来总结，这些结果将本节引入的许多概念和定义联系了起来。

**定理 5.1**（可逆矩阵定理）设 $A$ 是一个 $n \times n$ 矩阵。设 $T : \mathbb{R}^n \to \mathbb{R}^n$ 是由 $A$ 表示的线性变换。以下条件是等价的：

- $A$ 是可逆的
- $\det A \neq 0$
- $A$ 的行最简形是 $I$
- $A$ 的列向量线性无关
- $A$ 的列空间是 $\mathbb{R}^n$
- $A$ 的行向量线性无关
- $A$ 的行空间是 $\mathbb{R}^n$
- $\text{rank}(A) = n$
- $A$ 的零空间是 $\{\mathbf{0}\}$
- $A$ 的零度是 $0$
- $\ker T = \{\mathbf{0}\}$
- $\text{im} T = \mathbb{R}^n$
- $A$ 的特征值非零
- $A$ 有 $n$ 个正奇异值

特征值和特征向量将在 §5.6 中讨论。奇异值将在 §5.8 中讨论。

## 5.3 $\mathbb{R}^3$ 中的线性方程组

> 考虑方程组
$$
\begin{aligned}
x - 2z &= 1 \\
x - y + z &= 1 \\
2x + \alpha y - z &= \beta
\end{aligned}
$$
其中 $\alpha$ 和 $\beta$ 是实常数。研究对于不同的 $\alpha$ 和 $\beta$ 值，解的数量。

#### 代数解法

让我们手动求解这个方程组。我们首先将其写成矩阵形式：

$$
\begin{pmatrix}
1 & 0 & -2 \\
1 & -1 & 1 \\
2 & \alpha & -1
\end{pmatrix}
\begin{pmatrix}
x \\
y \\
z
\end{pmatrix}
=
\begin{pmatrix}
1 \\
1 \\
\beta
\end{pmatrix}.
$$

接下来，我们对*增广矩阵*进行行化简以求得行最简形：

$$
\begin{pmatrix}
1 & 0 & -2 & \vline & 1 \\
1 & -1 & 1 & \vline & 1 \\
2 & \alpha & -1 & \vline & \beta
\end{pmatrix}
\xrightarrow{\text{RREF } (\alpha \neq -1)}
\begin{pmatrix}
1 & 0 & 0 & \vline & (3\alpha + 2\beta - 1)/(3\alpha + 3) \\
0 & 1 & 0 & \vline & (\beta - 2)/(\alpha + 1) \\
0 & 0 & 1 & \vline & (\beta - 2)/(3\alpha + 3)
\end{pmatrix},
$$

其中我们假设了 $\alpha \neq -1$。如果 $\alpha = -1$，我们则有

$$
\begin{pmatrix}
1 & 0 & -2 & \vline & 1 \\
1 & -1 & 1 & \vline & 1 \\
2 & -1 & -1 & \vline & \beta
\end{pmatrix}
\xrightarrow{\text{RREF}}
\begin{pmatrix}
1 & 0 & -2 & \vline & 1 \\
0 & 1 & -3 & \vline & 0 \\
0 & 0 & 0 & \vline & \beta - 2
\end{pmatrix}.
$$

请务必尝试手动求出这些行最简形，并且，如果你愿意，可以使用 SymPy 来验证你的结果（在讨论部分会详细介绍）。现在让我们来研究各种可能性。

**情况 1** $\alpha \neq -1$。从方程 **5.6** 中读取，我们得到 $(x, y, z)$ 的唯一解：

$$
x = \frac{3\alpha + 2\beta - 1}{3\alpha + 3}, \quad y = \frac{\beta - 2}{\alpha + 1}, \quad z = \frac{\beta - 2}{3\alpha + 3}.
$$

**情况 2** $\alpha = -1, \beta \neq 2$。方程 **5.7** 中行最简形矩阵的最后一行是

$$
0 = \beta - 2.
$$

因此，如果 $\beta \neq 2$，上述方程的右边是非零的。该方程组无解，被称为*不相容*的。

**情况 3** $\alpha = -1, \beta = 2$。方程 **5.7** 中行最简形矩阵的最后一行是 $0 = 0$，这总是成立的。该方程组有无穷多个解，被称为*欠定*的。（*超定*方程组将在练习 1 中探讨。）

假设我们将 $z$ 视为自由变量。令 $z = t$，则方程 5.7 给出用自由变量 $t$ 表示的解 $(x, y, z)$：

$$\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 + 2t \\ 3t \\ t \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} + t \begin{pmatrix} 2 \\ 3 \\ 1 \end{pmatrix}, \quad t \in \mathbb{R}. \tag{5.9}$$

#### 几何解释

这 3 个线性方程 (5.4) 代表 $\mathbb{R}^3$ 中的 3 个平面。$\alpha$ 和 $\beta$ 的不同值将决定这些平面的构型，它们可能相交于一个点、一条线、一个平面，或者根本不相交。

**情况 1** $\alpha \neq -1$。3 个平面相交于一点，对应于唯一解 (5.8)。图 5.3 的上图展示了这种情况的可视化，其中 $\alpha = 1$，$\beta = 0$。将这些值代入方程 5.8，得到交点的坐标。

$$(x, y, z) = \left(\frac{1}{3}, -\frac{2}{3}, -\frac{1}{3}\right).$$

**情况 2** $\alpha = -1, \beta \neq 2$。3 个平面没有公共交点。可能其中两个平面是平行的，或者这 3 个平面构成一个三棱柱的三个侧面。后一种情况如图 5.3 的中图所示，其中 $\alpha = -1$，$\beta = 0$。

**情况 3** $\alpha = -1, \beta = 2$。解 (5.9) 表示一条通过点 $(1, 0, 0)$ 且平行于向量 $(2, 3, 1)$ 的直线。方程组的所有解都位于这条直线上。这种构型如图 5.3 的下图所示，其中 3 个平面沿直线 (5.9) 相交。

#### Plotly

代码 `planes.ipynb` 生成了图 5.3。这段代码看起来与我们之前的程序大不相同。我们没有使用 Matplotlib，而是使用 Plotly$^2$ 包来绘制平面。虽然 Matplotlib 当然可以在同一组坐标轴上绘制 3 个平面，但不幸的是，它看起来*很糟糕*。为了省去你尝试的麻烦，图 5.4 展示了 Matplotlib 的绘图。你可以看到 Matplotlib 在渲染平面交线方面效果很差，这个令人困惑的图形让我们几乎无法感知这些平面之间的相对位置。

由 Plotly 生成的图 5.3 是一个 3D 交互式图形，在立方体绘图窗口 $(x, y, z) \in [-5, 5]^3$ 中显示了 3 个平面。这些平面颜色不同，并添加了一个用于 $\alpha$ 值的滑块（例如，$\alpha \in [-2, 2]$，步长为 0.25）。当我们移动滑块时，相应的平面会相应地重新绘制。为了保持相对简单，只使用一个滑块，我们在代码中手动指定了 $\beta$ 的值。

$^2$ 安装说明，请参见 https://plotly.com/python/getting-started/

![](img/3b19ef036102b26c72fe818c2c2f6c91_239_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_239_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_239_2.png)

图 5.3：表示方程组 (5.4) 的三个平面，使用 Plotly 绘制。*上图：* $\alpha = 1, \beta = 0$（唯一解）。*中图：* $\alpha = -1, \beta = 0$（无解）。*下图：* $\alpha = -1, \beta = 2$（无穷多解）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_240_0.png)

图 5.4：Matplotlib 生成了一个令人困惑的图形。

在 Plotly 中创建带有滑块的 3D 图形的语法相当复杂，但这里有一些要点。

- 这 3 个平面分别称为 plane1、plane2 和 plane3。只有第三个平面会根据滑块确定的 $\alpha$ 值而改变。
- 标记为 Loop 1 的 for 循环绘制了所有 $\alpha$ 值下 plane3 的所有可能位置。然而，我们暂时让它们都不可见。
- 标记为 Loop 2 的 for 循环根据滑块的位置切换平面的可见性。
- $\alpha$ 有 17 个可能的值。对于每个 $\alpha$，有 3 个平面需要显示。总共有 $17 \times 3 = 51$ 个对象需要控制其可见性。这 51 个对象存储在 `fig.data` 中。（尝试检查 `len(fig.data)`。）
- plane1 存储为对象编号 0, 3, 6 . . . 48，plane2 存储为对象编号 1, 4, 7 . . . 49，plane3 存储为对象编号 2, 5, 8 . . . 50。
- Loop 2 首先使 `fig.data` 中的所有内容都不可见。如果 $\alpha$ 取滑块上的第 $i$ 个值（$\alpha = -2 + i/4$，$i = 0, 1, \dots, 16$），那么 Loop 2 会打开对象 $3i$、$3i + 1$ 和 $3i + 2$ 的可见性。

在整个代码中，每个帧中对象的属性都存储在一个字典中。字典是一个包含有序属性列表的 Python 对象。更多细节请参见附录 A。

在练习 1 中，你将使用该代码来探索滑块同时改变两个平面的场景。

#### 讨论

- SymPy 的天真。使用 SymPy 求方程 5.7 中的行最简形时，你会看到增广矩阵

$$\begin{pmatrix} 1 & 0 & -2 & 0 \\ 0 & 1 & -3 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}$$

你应该对这个答案有所怀疑：不知何故 $\beta$ 从矩阵中消失了！这个增广矩阵实际上有两个错误，源于 SymPy 在进行代数简化时的天真。由于行最简形有主元 1，SymPy 简单地执行了除法 $(\beta-2)/(\beta-2)$ 来得到右下角的 1，而没有考虑除以零的可能性。它接着用这个 1 来创建右上角的 0。这两个数字都是错误的（正确答案在方程 5.7 的右边）。

简单来说，如果 x 是一个 SymPy 符号，那么 x/x = 1。你必须单独处理 x = 0 的可能性。
将所有繁琐的代数运算都委托给计算机代数系统实在太容易了，但这里的教训是，你也必须对结果保持警惕，并始终自问计算机的答案是否合理。SymPy 文档³中还有许多其他值得阅读的陷阱和注意事项。

- **行列式与秩。** 下面的定理允许我们用矩阵 A 的秩或行列式来重新表述 Ax = b 解的唯一性。

**定理 5.2** *考虑线性系统 Ax = b，其中 A 是一个 n × n 矩阵，x = (x₁, x₂, . . . xₙ)，b 是 ℝⁿ 中的一个常向量。以下条件是等价的：*

1.  系统有唯一解
2.  rank A = n（我们称 A 是“满秩”的）
3.  det A ≠ 0（即 A 可逆）

回到问题中的矩阵，令 A = $\begin{pmatrix} 1 & 0 & -2 \\ 1 & -1 & 1 \\ 2 & \alpha & -1 \end{pmatrix}$。如果 $\alpha \neq -1$，我们从式 5.6 可以看出，A 的行最简形是秩为 3 的单位矩阵。

你可能想用 SymPy 检查秩，但要小心。SymPy 会（错误地）告诉你 rank A = 3，无论 $\alpha$ 取何值。前面的要点解释了为什么这不是真的。更有帮助的是，SymPy 给出的行列式表达式是 det A = $-3\alpha - 3$，这是正确的。显然，行列式非零当且仅当 $\alpha \neq -1$，从而给出唯一解 x = A⁻¹b。

## 5.3 $\mathbb{R}^3$ 中的线性系统

229

```
planes.ipynb (用于绘制图 5.5)
```

```
import plotly.graph_objects as go
import numpy as np
```

根据式 5.5，定义矩阵 $A$ 和向量 $\mathbf{b}$，其中 $A\mathbf{x} = \mathbf{b}$

```
A = np.array([[1,0,-2], [1,-1,1], [2,1,-1]])
b = np.array([1,1,0])
```

用于绘制平面的 $(x, y)$ 定义域

```
x = np.linspace(-5,5)
y = np.linspace(-5,5)
X,Y= np.meshgrid(x,y)
```

创建 $50 \times 50$ 个网格点
用 $x$ 和 $y$ 表示 $z$...
对于前两个平面

```
Z1 = (A[0,0]*X + A[0,1]*Y - b[0])/-A[0,2]
Z2 = (A[1,0]*X + A[1,1]*Y - b[1])/-A[1,2]
```

```
fig = go.Figure()
```

绘制第一个平面
隐藏 $z$ 值的图例
绘制第二个平面

```
plane1 = go.Surface(x=x, y=y, z=Z1,
                    showscale=False)
plane2 = go.Surface(x=x, y=y, z=Z2,
                    showscale=False,
                    colorscale='viridis')
```

如果未指定，默认为 'electric'

**循环 1：** 为所有 $\alpha$ 准备绘图

```
alpha = np.arange(-2, 2.1, 0.25)
for a in alpha:
    Z3= (A[2,0]*X + a*Y - b[2])/-A[2,2]
    plane3 = go.Surface(x=x, y=y, z=Z3,
                        showscale=False,
                        colorscale='blues',
                        opacity = 0.9,
                        visible=False)
    fig.add_traces([plane1,plane2,plane3])
```

绘制第三个平面的所有可能位置
将它们都设为半透明的蓝色平面
目前将它们都设为不可见
将 3 个平面添加到数据中

最初使第三个平面可见

```
fig.data[2].visible = True
```

这将包含 51 个绘图

```
steps = []
```

**循环 2：** 选择性地显示绘图

```
for i, a in enumerate(alpha):
    step = dict(
        method="restyle",
        args=[{"visible":[False]*len(fig.data)}],
        label=str(a))
    step["args"][0]["visible"][3*i] = True
    step["args"][0]["visible"][3*i+1] = True
    step["args"][0]["visible"][3*i+2] = True
    steps.append(step)
```

使所有内容不可见
在滑块上显示当前的 $\alpha$ 值
打开 3 个平面的可见性

添加一个滑块
滑块上显示的内容

```
sliders = [dict(steps=steps,
               currentvalue={"prefix": 'alpha='},
               font=dict(size=20))]
```

当滑块改变时更新绘图
使绘图区域更大
指定绘图中的 $z$ 范围
设置宽高比为相等

```
fig.update_layout(sliders=sliders, width=700,
                  margin=dict(r=20, l=10, b=5, t=5),
                  scene = dict(zaxis = dict(range=[-5,5])),
                  scene_aspectmode='cube',
                  font=dict(size=18))
```

在新的浏览器标签页中显示

```
fig.show(renderer='browser')
```

## 5.4 求解 $A\mathbf{x} = \mathbf{b}$ 的四种方法

> 求解以下系统

$$
\begin{aligned}
x_1 + 2x_2 - x_3 &= 3 \\
2x_1 + x_2 - 2x_3 &= 3 \\
-3x_1 + x_2 + x_3 &= -6
\end{aligned}
\tag{5.10}
$$

使用以下每种方法。
1) 行化简与回代
2) LU 分解
3) 逆矩阵
4) 克莱默法则
哪种方法最快？

我们希望求解 $A\mathbf{x} = \mathbf{b}$，其中 $\mathbf{x} = \begin{pmatrix} x_1 & x_2 & x_3 \end{pmatrix}^T$，且

$$A = \begin{pmatrix} 1 & 2 & -1 \\ 2 & 1 & -2 \\ -3 & 1 & 1 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} 3 \\ 3 \\ -6 \end{pmatrix}.$$

#### 方法 1：行化简与回代

让我们获得增广矩阵 $(A|\mathbf{b})$ 的行阶梯形，同时记录行操作（这对下一种方法很重要）。

$$\left(\begin{array}{ccc|c} 1 & 2 & -1 & 3 \\ 2 & 1 & -2 & 3 \\ -3 & 1 & 1 & -6 \end{array}\right) \xrightarrow[R_3: R_3+3R_1]{R_2: R_2-2R_1} \left(\begin{array}{ccc|c} 1 & 2 & -1 & 3 \\ 0 & -3 & 0 & -3 \\ 0 & 7 & -2 & 3 \end{array}\right) \xrightarrow{R_3: R_3 - \frac{7}{3}R_2} \left(\begin{array}{ccc|c} 1 & 2 & -1 & 3 \\ 0 & -3 & 0 & -3 \\ 0 & 0 & -2 & -4 \end{array}\right) \tag{5.11}$$

接下来求解 $\mathbf{x}$，我们执行*回代*，这意味着我们从最后一行开始，解出 $x_3$，然后逐行向上求解。

$$\begin{aligned} \text{由 } R_3: & \quad -2x_3 = -4 \implies x_3 = 2, \\ \text{由 } R_2: & \quad -3x_2 = -3 \implies x_2 = 1, \\ \text{由 } R_1: & \quad x_1 + 2x_2 - x_3 = 3 \implies x_1 = 3. \end{aligned}$$

#### 方法 2：LU 分解

上一种方法中的行操作，按顺序是

$$R_2 : R_2 - 2R_1, \quad R_3 : R_3 + 3R_1, \quad R_3 : R_3 - \frac{7}{3}R_2.$$

这些操作可以表示为左乘以下*初等矩阵*：

$$L_1 = \begin{pmatrix} 1 & 0 & 0 \\ -2 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \quad L_2 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 3 & 0 & 1 \end{pmatrix}, \quad L_3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & \frac{7}{3} & 1 \end{pmatrix}.$$

它们的逆矩阵很容易写出来（想想如何撤销行操作）。

$$L_1^{-1} = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \quad L_2^{-1} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -3 & 0 & 1 \end{pmatrix}, \quad L_3^{-1} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & -\frac{7}{3} & 1 \end{pmatrix}.$$

因此，我们得到 $A$ 与其行阶梯形之间的以下关系。

$$L_3 L_2 L_1 A = \begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix} \implies A = L_1^{-1} L_2^{-1} L_3^{-1} \begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix} = \underbrace{\begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & -\frac{7}{3} & 1 \end{pmatrix}}_{L} \underbrace{\begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix}}_{U}$$

总之，我们将 $A$ 分解为两个矩阵，$L$（一个下三角矩阵）和 $U$（一个上三角矩阵）。如果对于所有 $i < j$，$L_{ij} = 0$，则矩阵 $L$ 被称为*下三角*矩阵。如果对于所有 $i > j$，$U_{ij} = 0$，则矩阵 $U$ 被称为*上三角*矩阵。

分解 $A = LU$ 被称为 *LU 分解*（或 *LU 因式分解*）。这如何帮助我们求解 $A\mathbf{x} = \mathbf{b}$？嗯，既然我们有 $LU\mathbf{x} = \mathbf{b}$，令 $\mathbf{y} = U\mathbf{x}$ 并记 $\mathbf{y} = (y_1 \ y_2 \ y_3)$。让我们先求解 $L\mathbf{y} = \mathbf{b}$。$L$ 的三角结构允许我们通过从顶行开始的代入轻松获得 $\mathbf{y}$。

$$\begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & -\frac{7}{3} & 1 \end{pmatrix} \begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix} = \begin{pmatrix} 3 \\ 3 \\ -6 \end{pmatrix} \implies \begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix} = \begin{pmatrix} 3 \\ -3 \\ -4 \end{pmatrix}.$$

最后，我们求解 $U\mathbf{x} = \mathbf{y}$。这也很容易——只需进行回代（从底行向上）。

$$\begin{pmatrix} 1 & 2 & -1 \\ 0 & -3 & 0 \\ 0 & 0 & -2 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 3 \\ -3 \\ -4 \end{pmatrix} \implies \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 3 \\ 1 \\ 2 \end{pmatrix}.$$

当然，这与前一种方法的解一致。

但*为什么要用 LU*？与行化简相比，*LU* 分解*感觉*上我们做了额外的工作。我们为什么要费这个劲？

首先，*LU* 分解记录了行操作，即使 $\mathbf{b}$ 改变，这些操作也保持不变。在 *LU* 分解完成之前，无需处理 $\mathbf{b}$。另一方面，使用行化简时，改变 $\mathbf{b}$ 意味着增广矩阵改变，因此行化简必须重做。

其次，与行化简相比，实际上没有额外的计算工作。*LU* 分解感觉有额外的步骤，是因为我们只在最后阶段单独处理了 $\mathbf{b}$，而在行化简中，我们从一开始就将 $\mathbf{b}$ 纳入增广矩阵的计算中。

大约为 $\frac{2}{3}n^3$，即复杂度为 $O(n^3)$。另一方面，通过回代法求解 $LU\mathbf{x} = \mathbf{b}$ 时，仅需 $O(n^2)$ 次运算。（详见 [182]。）

在 Python 中，语法

```
scipy.linalg.solve(A, b)
```

（本质上）对 $A$ 执行 $LU$ 分解，然后使用回代法求得解。实际使用的分解算法稍复杂一些（称为 $PA = LU$ 分解，其中矩阵 $P$ 编码了为最小化数值误差而对 $A$ 执行的额外行交换）。

#### 方法 3：逆矩阵法

本方法将计算 $A^{-1}$ 并得到解 $\mathbf{x} = A^{-1}\mathbf{b}$。求 $A^{-1}$ 的一种方式是使用公式

$$A^{-1} = \frac{\text{adj } A}{\det A},$$

其中 $\text{adj } A$ 是 $A$ 的*伴随矩阵*。逻辑上应先计算 $\det A$——若其为零，则矩阵不可逆，此方法无效。对于题目中的矩阵，我们发现行列式非零，$\det A = 6$。现在尝试使用伴随矩阵公式。

求 $3 \times 3$ 矩阵 $A$ 的伴随矩阵的步骤如下。首先，创建以下骨架，其中符号交替出现。

$$\begin{pmatrix} \square & -\square & \square \\ -\square & \square & -\square \\ \square & -\square & \square \end{pmatrix}^T$$

要计算第 $i$ 行第 $j$ 列方框中的数，请转到矩阵 $A$，删除第 $i$ 行和第 $j$ 列。剩余部分构成一个 $2 \times 2$ 矩阵。求该矩阵的行列式，即为方框中的数。（更多细节和示例请参阅任何线性代数入门教材。）

遵循此步骤（别忘了最后进行转置），我们得到：

$$\text{adj } A = \begin{pmatrix} 3 & -3 & -3 \\ 4 & -2 & 0 \\ 5 & -7 & -3 \end{pmatrix}.$$

将其除以行列式得：

$$A^{-1} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} \\ \frac{2}{3} & -\frac{1}{3} & 0 \\ \frac{5}{6} & -\frac{7}{6} & -\frac{1}{2} \end{pmatrix}.$$

因此解 $\mathbf{x}$ 为

$$\mathbf{x} = A^{-1}\mathbf{b} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} \\ \frac{2}{3} & -\frac{1}{3} & 0 \\ \frac{5}{6} & -\frac{7}{6} & -\frac{1}{2} \end{pmatrix} \begin{pmatrix} 3 \\ 3 \\ -6 \end{pmatrix} = \begin{pmatrix} 3 \\ 1 \\ 2 \end{pmatrix}.$$

5.4 求解 $A\mathbf{x} = \mathbf{b}$ 的四种方法

233

值得注意的是，在 Python 中，命令 `scipy.linalg.inv(A)` 并不使用伴随矩阵公式计算 $A^{-1}$，因为行列式计算代价高昂。相反，它对 $A$ 执行 $LU$ 分解，并利用结果求解三个方程组：

$$A\mathbf{c}_1 = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \quad A\mathbf{c}_2 = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \quad A\mathbf{c}_3 = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}.$$

这些解构成逆矩阵 $A^{-1} = (\mathbf{c}_1 \ \mathbf{c}_2 \ \mathbf{c}_3)$ 的列，然后右乘 $\mathbf{b}$ 得到解 $\mathbf{x}$。

与前一种方法相比，我们看到需要额外执行两组回代，再加上最后的矩阵乘法 $A^{-1}\mathbf{b}$。若 $A$ 是 $n \times n$ 矩阵，方法 2 和 3 的复杂度仍由 $LU$ 分解主导，耗时 $O(n^3)$。然而，当 $n$ 较大（$\gtrsim 1000$）时，方法 3 的额外计算会产生影响。

代码 `solvetimes.ipynb` 生成了图 5.5 的上图。警告：此代码可能需要运行几分钟。如果您的计算机运行缓慢，请尝试考虑较小的矩阵或在图中使用更少的点。

该图显示了求解方程组 $A\mathbf{x} = \mathbf{b}$ 所需的时间（秒），其中 $A$ 是一个填充了 0 到 1 之间随机数的大矩阵，$\mathbf{b} = (1, 1, 1, \dots 1)^T$。图表绘制了时间随矩阵 $A$ 尺寸增大的变化。SciPy 的 `linalg.solve(A,b)` 方法与 `linalg.inv(A)*b` 方法的比较证实了我们在上一段的观察。当 $n \approx 5000$ 时，在此特定运行中，逆矩阵法耗时约多出 50%。

节省几分之一秒的计算似乎并不令人印象深刻。然而，请记住，计算量越大，数值误差也越大，因此减少运算次数不仅意味着代码运行更快，而且输出结果也可能更准确。

这里的主要信息是，当使用 Python 进行线性代数运算时，除非明确需要 $A^{-1}$（这种情况很少），否则应*避免求逆矩阵*。无论如何，绝不应通过逆矩阵法求解 $A\mathbf{x} = \mathbf{b}$。

#### 方法 4：克拉默法则

*克拉默法则*是一种仅使用行列式求解 $A\mathbf{x} = \mathbf{b}$ 的方法。该法则以*加布里埃尔·克拉默*（1704–1752）命名，他是一位出生于前日内瓦共和国的数学家。他的“法则”附在其关于代数曲线的书的附录中（关于克拉默法则的有趣历史，参见 [116]）。

克拉默法则指出，未知数 $x_i$ 的解由下式给出

$$x_i = \frac{\det B_i}{\det A},$$

其中 $B_i$ 是将矩阵 $A$ 的第 $i$ 列替换为向量 $\mathbf{b}$ 后得到的矩阵（证明见 [194]）。

在我们的例子中，$\det A = 6$，因此根据克拉默法则，解为

$$x_1 = \frac{1}{\det A} \begin{vmatrix} 3 & 2 & -1 \\ 3 & 1 & -2 \\ -6 & 1 & 1 \end{vmatrix} = 3, \quad x_2 = \frac{1}{\det A} \begin{vmatrix} 1 & 3 & -1 \\ 2 & 3 & -2 \\ -3 & -6 & 1 \end{vmatrix} = 1, \quad x_3 = \frac{1}{\det A} \begin{vmatrix} 1 & 2 & 3 \\ 2 & 1 & 3 \\ -3 & 1 & -6 \end{vmatrix} = 2.$$

![](img/3b19ef036102b26c72fe818c2c2f6c91_247_0.png)

图 5.5：使用三种不同方法求解方程组 $Ax = \mathbf{b}$ 所需的时间，绘制为矩阵 $A$ 尺寸的函数。我们取 $A$ 为一个 $n \times n$ 的随机小数矩阵（数值在 0 到 1 之间），$\mathbf{b} = (1, 1, 1 \dots 1)^T$。上图（由 `solvetimes.ipynb` 生成）显示 SciPy 的 `linalg.solve` 最快，其次是矩阵求逆法（$\mathbf{x} = A^{-1}\mathbf{b}$）。克拉默法则（下图）则慢得多。我们在下图中仅考虑了 $n$ 最大为 1000 的情况。

克拉默法则的一个有用之处在于，它允许我们求解未知数的一个特殊子集（例如，如果你只想从 200 个未知数 $x_1, x_2, \dots x_{200}$ 中求出 $x_{17}$）。否则，由于需要计算大量行列式，这是一种计算效率低下的求解线性方程组的方法。

在 SciPy 中，命令 `linalg.det(A)` 首先执行 $LU$ 分解，然后通过乘以 $U$ 的对角线元素来计算 $\det A$（您可以通过检查公式 5.12 中 $U$ 的对角线元素来验证此性质）。求解 $n$ 个未知数需要 $(n + 1)$ 次 $LU$ 分解，每次耗时约 $n^3$ 次运算。这意味着 Python 中克拉默法则的复杂度为 $O(n^4)$，比前两种方法高出一个数量级。不言而喻，在数值求解线性方程组时，不应使用克拉默法则。

为了说明这一点，让我们重复与前一种方法相同的大矩阵分析。结果如图 5.5 下图所示，该图是针对最大 $n = 1000$ 的随机矩阵计算的（此时我的可怜计算机花了将近 10 分钟才解出——而前几种方法只需几分之一秒）。

#### 讨论

- **其他矩阵分解。** 除了本节讨论的 $LU$ 分解（我们得到 $A = LU$）之外，对于给定矩阵 $A$，还有其他著名的分解。
    - *特征分解* $A = PDP^{-1}$，其中 $D$ 是对角矩阵。我们将在 §5.6 中讨论。
    - *QR 分解* $A = QR$，其中 $R$ 是上三角矩阵，$Q$ 满足 $Q^T Q = I$（$Q$ 称为*正交矩阵*）。
    - *Cholesky 分解* $A = R^T R$，其中 $R$ 是上三角矩阵。（这可以看作是对 $A$ 求平方根。）
    - *奇异值分解 (SVD)* $A = U\Sigma V^T$，其中 $U$ 和 $V$ 是正交矩阵，$\Sigma$ 是由非负实数构成的对角矩阵。我们将在 §5.8 中讨论。

矩阵分解通常用于通过降低问题的复杂度来加速计算。某些分解仅在矩阵 $A$ 满足特定性质时才适用。例如，Cholesky 分解可以帮助我们以比 $LU$ 分解快一倍的速度求解 $Ax = \mathbf{b}$，但只能在 $A$ 对称（$A = A^T$）且正定（对所有非零向量 $\mathbf{x}$，$\mathbf{x} \cdot A\mathbf{x} > 0$）时进行。QR 分解有助于求解*最小二乘*问题（即当没有精确解时，找到 $Ax = \mathbf{b}$ 的最佳解）。SVD 更为通用，可应用于任何矩阵。它在数据分析中经常使用，尤其是在处理大数据时，我们稍后会看到。

这些矩阵分解通常在线性代数（或数值分析）的第二门课程中讲授。更高级的线性代数书籍（如 [103, 134, 195]）中可以找到数学细节。

### 5.5 矩阵作为线性变换

> 设 $\mathcal{S}$ 为单位正方形 $[0, 1] \times [0, 1]$。考虑由 $T(\mathbf{x}) = M_t \mathbf{x}$ 定义的线性变换 $T : \mathcal{S} \to \mathbb{R}^2$，其中

a) $M_1 = \begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$

b) $M_2 = \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$

c) $M_3 = \begin{pmatrix} t & 0 \\ 0 & 1 \end{pmatrix}$。

求 $\mathcal{S}$ 在每个变换下的像。从几何上描述每个变换。

回顾线性变换 $T : V \to W$ 的定义。它满足

$$T(\mathbf{x}_1 + \alpha \mathbf{x}_2) = T(\mathbf{x}_1) + \alpha T(\mathbf{x}_2), \tag{5.13}$$

对于所有 $\mathbf{x}_1, \mathbf{x}_2 \in V$ 和 $\alpha \in \mathbb{R}$。该等式表明一个线性表达式被映射到另一个线性表达式。特别地，如果 $V$ 和 $W$ 是 $\mathbb{R}^2$ 或 $\mathbb{R}^3$，那么 $V$ 中的直线将被映射到 $W$ 中的直线。还要注意，线性变换将零向量映射到自身（只需令 $\mathbf{x}_1 = \mathbf{x}_2$ 且 $\alpha = -1$）。

很容易验证变换 $T(\mathbf{x}) = M\mathbf{x}$ 满足线性条件（因为矩阵乘法对向量加法满足分配律）。反过来，任何线性变换 $T : \mathbb{R}^n \to \mathbb{R}^m$ 都可以表示为矩阵乘法 $T(\mathbf{x}) = M\mathbf{x}$。

让我们看看为什么在 $\mathbb{R}^2$ 中成立。将 $\mathbf{x}$ 写为 $\mathbf{x} = x\mathbf{e}_1 + y\mathbf{e}_2$，其中 $\mathbf{e}_1 = \mathbf{i} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$，$\mathbf{e}_2 = \mathbf{j} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ 是标准基向量。$T$ 的线性意味着

$$T(x\mathbf{e}_1 + y\mathbf{e}_2) = xT(\mathbf{e}_1) + yT(\mathbf{e}_2) = \underbrace{(T(\mathbf{e}_1) \mid T(\mathbf{e}_2))}_{M} \begin{pmatrix} x \\ y \end{pmatrix}. \tag{5.14}$$

这表明变换 $T(\mathbf{x})$ 可以由矩阵乘法 $M\mathbf{x}$ 表示，其中 $M$ 的第一列是 $T(\mathbf{e}_1)$，第二列是 $T(\mathbf{e}_2)$。换句话说，$T$ 对基向量的作用告诉我们它对*任何*向量的作用。

区分这两个概念很有帮助：变换是一种作用（独立于坐标选择），而矩阵是其在特定坐标选择下的表示。了解了这个细微差别，你就应该明白，不应该说“*变换 $M_1$*”，而应该说“*由矩阵 $M_1$ 表示的变换*”。

以下是 $\mathbb{R}^2$ 中线性变换的一些例子。

#### 旋转

在 $\mathbb{R}^2$ 中，考虑绕原点旋转角度 $t$。显然，直线被映射到直线，且原点保持不动，所以我们推测这是一个可以用矩阵表示的线性变换。这样的矩阵会是什么样子？正如我们之前发现的，我们只需要找到 $\mathbf{e}_1$ 和 $\mathbf{e}_2$ 的像就能得到矩阵。

下图告诉我们

$$T(\mathbf{e}_1) = \cos t \mathbf{e}_1 + \sin t \mathbf{e}_2, \quad T(\mathbf{e}_2) = -\sin t \mathbf{e}_1 + \cos t \mathbf{e}_2.$$

将它们作为列放入，我们得到矩阵

$$M_1 = \begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}.$$

![](img/3b19ef036102b26c72fe818c2c2f6c91_251_0.png)

正方形 $S$ 在此矩阵下的像可以用 Python 可视化，如图 5.6 所示，由代码 `transformation.ipynb` 创建。该代码通过矩阵乘法找到正方形 3 个顶点（角）的像，然后再次连接像点以找到变换后的正方形（由于线性，原点处的顶点保持不动）。我们为变量 $t \in [-2\pi, 2\pi]$ 包含了一个滑块。原始正方形以降低的透明度 `alpha=0.4` 绘制。红色和绿色边分别是 $\mathbf{e}_1$ 和 $\mathbf{e}_2$ 的像。确实，像是一个旋转的正方形。

![](img/3b19ef036102b26c72fe818c2c2f6c91_251_1.png)

图 5.6：由 $M_1 \begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$ 表示的变换是绕原点逆时针旋转角度 $t$（可使用滑块调整）。在图中，$M_1$ 将单位正方形旋转了角度 $t \approx 3\pi/4$。

#### 剪切

该代码允许我们找到正方形在任何 $2 \times 2$ 矩阵下的像。正方形在 $M_2 = \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ 下的像如图 5.7 的顶部面板所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_252_0.png)

在图中，我们可以看到向量 $\mathbf{e}_1$ 在此变换下保持不动，这由 $M_2$ 的第一列证实，它告诉我们 $T(\mathbf{e}_1) = \mathbf{e}_1$。然而，$T(\mathbf{e}_2) = \begin{pmatrix} t \\ 1 \end{pmatrix}$。如果 $t > 0$，正方形的绿色边被推动，或*剪切*，向右，同时保持相同的高度。一个点经历的剪切量与其 $y$ 坐标成正比。如果 $t < 0$，绿色边被剪切向左，如图所示（$t = -1.5$）。

我们得出结论，由 $M_2$ 表示的变换将正方形 $\mathcal{S}$ 映射到一个高度相同但向左或向右剪切的平行四边形。这种变换被称为水平剪切，$t$ 称为剪切因子。值得注意的是，剪切后的直线仍然是另一条直线，且原点保持不变，正如预期的那样。

#### 缩放与反射

重复相同的分析，我们得出结论 $M_3 = \begin{pmatrix} t & 0 \\ 0 & 1 \end{pmatrix}$ 表示沿 $x$ 方向的*缩放*（即拉伸）。如果 $t > 0$，正方形向右拉伸，将其映射到一个矩形。如果 $t < 0$，拉伸向左（如图 5.7 中 $t = -1.5$ 所示）。特别地，当 $t = -1$ 时，变换是沿 $y$ 轴的*反射*。

**讨论**

- **正交矩阵。** 设 $R(t)$ 为旋转矩阵 $\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$。注意逆矩阵恰好是其转置，即

$$R^{-1}(t) = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix} = R^T(t).$$

满足条件 $R^T = R^{-1}$ 的矩阵称为*正交矩阵*。这些矩阵在数学和物理中频繁出现，并具有丰富的数学结构。

对于我们的旋转矩阵 $R(t)$，注意以下几点：

- $R(0)$ 是单位矩阵 $I$。
- $R^{-1}(t) = R(-t)$，这意味着旋转矩阵的逆是另一个旋转矩阵（它执行相反方向的旋转）。
- 将两个旋转矩阵相乘（并使用三角恒等式简化结果），我们有：

$$R(s)R(t) = \begin{pmatrix} \cos s & \sin s \\ -\sin s & \cos s \end{pmatrix} \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix} = \begin{pmatrix} \cos(s+t) & \sin(s+t) \\ -\sin(s+t) & \cos(s+t) \end{pmatrix} = R(s+t).$$

因此，将两个旋转矩阵相乘得到另一个旋转矩阵。

上述性质表明旋转矩阵在乘法下形成一个封闭的结构。这种结构在二维中被称为*特殊正交群*，记为 $SO(2)$。关于群的更多内容将在下一章介绍。

- **行列式作为面积。** 你注意到 $M_1$、$M_2$ 和 $M_3$ 的行列式有什么特点吗？

$$\det M_1 = 1, \quad \det M_2 = 1, \quad \det M_3 = t.$$

这些行列式恰好是变换后单位正方形的面积（旋转和剪切不改变面积，但缩放会改变）。让我们看看为什么行列式告诉我们面积。

考虑由矩阵表示的一般线性变换 $T$

$$M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}.$$

可以很容易地证明，单位正方形 $\mathcal{S} = [0, 1] \times [0, 1]$ 的四个顶点被映射到一个顶点为 $(0, 0)$、$(a, c)$、$(a + b, c + d)$ 和 $(b, d)$ 的平行四边形上。该平行四边形如下图所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_254_0.png)

从上图中，我们推导出：

平行四边形的面积
$$
\begin{aligned}
&= (a + b)(c + d) - bd - ac - 2bc \\
&= ad - bc.
\end{aligned}
$$

因此，我们看到 $\det M$ 正是该平行四边形的有向面积（“有向”意味着行列式可以是负数）。

-   **平移**。你可能想知道平移（即，例如将单位正方形向右平移 $\alpha$ 个单位，向上平移 $\beta$ 个单位）是否可以用矩阵表示。显然，平移不是线性变换，因为原点没有被保持，并且不存在矩阵 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ 使得
$$
\forall(x, y) \in \mathbb{R}^2, \quad \begin{pmatrix} x + \alpha \\ y + \beta \end{pmatrix} = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix}.
$$

然而，一个巧妙的解决方案是引入一个额外的坐标，并注意到
$$
\begin{pmatrix} x + \alpha \\ y + \beta \\ 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 & \alpha \\ 0 & 1 & \beta \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ 1 \end{pmatrix}. \tag{5.15}
$$

旋转和错切矩阵也可以附加这个额外的坐标，从而允许它们相乘。这种技术称为*齐次坐标*，在计算机图形学中很重要——例如，在 OpenGL$^4$ 中（另见 [127, 207]）。

242

5 线性代数

```
transformation.ipynb (for plotting fig. 5.6)
```

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

单位正方形 $S$ 的顶点

```
O = np.array([0,0])
A = np.array([1,0])
B = np.array([1,1])
C = np.array([0,1])
```

为滑块留出空间
设置相等的纵横比（以看到一个正方形）

```
fig,ax = plt.subplots()
plt.subplots_adjust(bottom=0.15)
plt.axis('square')
```

用于绘制连接两个给定点的彩色线
* 运算符解包数组
alpha 是一个可选参数
将箭头设置为坐标网格大小，并移除箭头

```
def vecplot(start, end, colour, alpha=1):
    vec = end-start
    ax.quiver(*start, *vec, color=colour,
             alpha = alpha, angles='xy',
             scale_units='xy', scale=1,
             headaxislength=0, headwidth=0,
             headlength=0)
    return
```

用于在给定 $t$ 的情况下绘制 $S$ 和 $T(S)$
清除画布
绘制原始正方形，alpha= 0.4...每条边使用不同的颜色

```
def transform(t):
    ax.clear()
    vecplot(O,A,'r',0.4)
    vecplot(A,B,'b',0.4)
    vecplot(B,C,'k',0.4)
    vecplot(C,O,'g',0.4)
```

**在此处指定变换矩阵**

```
s, c = np.sin(t), np.cos(t)
M = np.array([[c,-s],[s,c]])
```

矩阵作用于每个顶点
（原点保持不变）

```
At = M@A
Bt = M@B
Ct = M@C
```

绘制变换后图形 $T(S)$ 的每条边

```
vecplot(O ,At,'r')
vecplot(At,Bt,'b')
vecplot(Bt,Ct,'k')
vecplot(Ct,O ,'g')
```

指定绘图窗口

```
ax.axis([-1.5,1.5,-1.5,1.5])
ax.grid('on')
return
```

绘制初始正方形（$t = 0$）
指定滑块的尺寸
设置 $t$ 的范围和步长

```
transform(0)
axt = plt.axes([0.23, 0.05, 0.55, 0.02])
t_slide = Slider(axt, 't', -2*np.pi, 2*np.pi,
                 valstep = 0.02, valinit = 0)
```

如果滑块移动则更新绘图
从滑块获取新的 $t$ 值
重新绘制

```
def update(val):
    t = t_slide.val
    transform(t)

t_slide.on_changed(update)
plt.show()
```

### 5.6 特征值和特征向量

对于给定的矩阵 $A$，假设我们有一个向量 $\mathbf{x}$（其中 $\mathbf{x} \neq \mathbf{0}$）和一个常数 $\lambda \in \mathbb{C}$，使得

$$A\mathbf{x} = \lambda\mathbf{x}. \tag{5.16}$$

那么，$\mathbf{x}$ 被称为 $A$ 的一个*特征向量*，对应的*特征值*为 $\lambda$。

> 求以下矩阵的特征值和特征向量。

a) $\begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix}$

b) $\begin{pmatrix} 1 & 1 \\ 1/2 & 1/2 \end{pmatrix}$

c) $\begin{pmatrix} 1 & 1 \\ -3/2 & 1/2 \end{pmatrix}$。

#### 求解特征值问题

以下是手工求解方程 5.16 的标准方法。首先，我们将所有项移到左边，得到

$$(A - \lambda I)\mathbf{x} = \mathbf{0}, \tag{5.17}$$

其中 $I$ 是与 $A$ 大小相同的单位矩阵。如果矩阵 $(A - \lambda I)$ 是可逆的，那么我们将有 $\mathbf{x} = (A - \lambda I)^{-1}\mathbf{0} = \mathbf{0}$。但我们要求特征向量是非零的。因此，矩阵 $(A - \lambda I)$ 不能是可逆的，*即*

$$\det(A - \lambda I) = 0. \tag{5.18}$$

方程 5.18 被称为矩阵 $A$ 的*特征多项式*。如果 $A$ 是一个 $n \times n$ 矩阵，那么 $\det(A - \lambda I)$ 是一个关于 $\lambda$ 的 $n$ 次多项式。求解这个多项式的零点就给出了特征值。

让我们将这个方法应用于第一个矩阵 $A = \begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix}$。我们找到特征多项式：

$$\begin{vmatrix} 1 - \lambda & 1 \\ 3/2 & 1/2 - \lambda \end{vmatrix} = 0 \implies 2\lambda^2 - 3\lambda - 2 = 0 \implies \lambda = 2 \text{ 或 } -\frac{1}{2}.$$

现在让我们求解特征向量。将 $\lambda = 2$ 代入 (5.16) 并将特征向量 $\mathbf{x}$ 写为 $\begin{pmatrix} x \\ y \end{pmatrix}$，我们得到

$$\begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 2x \\ 2y \end{pmatrix}.$$

上述方程的两个分量告诉我们相同的信息，即 $y = x$（一条直线的方程）。这意味着特征向量可以用 $x$ 表示为 $x \begin{pmatrix} 1 \\ 1 \end{pmatrix}$，其中 $x \in \mathbb{R}$。有无穷多个特征向量并不奇怪——毕竟，我们在方程 5.16 中可以看到，如果 $\mathbf{x}$ 是一个特征向量，那么 $\mathbf{x}$ 的任何倍数也是。因此，我们可以说：

$A$ 有一个特征向量 $\begin{pmatrix} 1 \\ 1 \end{pmatrix}$，对应的特征值为 $2$。

同样的技巧告诉我们，特征值 $-\frac{1}{2}$ 对应的特征向量满足 $y = -\frac{3}{2}x$，即

$A$ 有另一个特征向量 $\begin{pmatrix} 2 \\ -3 \end{pmatrix}$，对应的特征值为 $-\frac{1}{2}$。

#### 几何解释

特征值方程 $A\mathbf{x} = \lambda\mathbf{x}$ 的左边可以看作是一个线性变换作用于向量 $\mathbf{x}$。对于某些特殊的 $\mathbf{x}$，得到的向量 $A\mathbf{x}$ 恰好与 $\mathbf{x}$ 本身平行，但缩放了一个因子 $\lambda$。在不知道如何求解特征值方程的情况下，可以通过数值方法搜索这样的特殊向量 $\mathbf{x}$。

代码$^5$ `eigshow.ipynb` 创建了一个小游戏，用户需要找到两个向量平行的方向。更准确地说：

-   首先，用户选择一个特征向量 $\mathbf{x}$ 的候选。由于只有 $\mathbf{x}$ 的方向重要，因此只需让 $\mathbf{x}$ 沿单位圆变化就足够了

$$\mathbf{x} = \begin{pmatrix} \cos \theta \\ \sin \theta \end{pmatrix}, \quad \theta \in [0, 2\pi].$$

使用一个滑块来改变极角 $\theta$ 的值。
-   对于每个 $\mathbf{x}$，变换后的向量 $A\mathbf{x}$ 也会同时绘制出来。
-   目标是改变 $\theta$ 直到向量 $\mathbf{x}$ 和 $A\mathbf{x}$ 平行。当这种情况发生时，我们就找到了特征向量 $\mathbf{x}$。此外，向量 $A\mathbf{x}$ 的长度就是特征值的大小。如果 $\mathbf{x}$ 和 $A\mathbf{x}$ 指向相同的方向，则 $\lambda > 0$。如果它们指向相反的方向，则 $\lambda < 0$。

这个“使向量平行”游戏的快照如图 5.8 所示，滑块位于 $\theta$ 的三个值处。蓝色虚线圆是向量 $\mathbf{x}$ 的轨迹，我们通过滑块改变它。红色虚线椭圆是变换后的向量 $A\mathbf{x}$ 的轨迹。

图 5.8 的下两个面板显示了这个游戏的两个解。左下面板显示了第一次对齐，此时 $\theta = \pi/4 \approx 0.785$。这与我们找到的特征向量 $(1\ 1)^T$ 一致。我们还看到向量指向相同的方向，红色向量的长度是蓝色向量的两倍。这与我们手工计算得到的特征值 $2$ 一致。（你可以通过将鼠标悬停在点上查看坐标读数，或者让 Python 计算蓝色和红色线的比率来验证这个因子 $2$。参见练习 6a。）

类似地，右下面板显示了另一次对齐，此时 $\theta \approx 2.16$，向量指向相反的方向。这与我们的计算一致，因为直线 $y = -\frac{3}{2}x$ 与正 $x$ 轴的夹角为 $\pi - \tan^{-1} \frac{3}{2} \approx 2.159$。两个向量的长度可以类似地验证。

事实上，代码还显示了两个特征方向（用细绿线表示）。确实，我们发现两个向量沿着绿线对齐。

$^5$ 这个可视化是对优雅但已弃用的 MATLAB 演示 `eigshow` 的致敬。

![](img/3b19ef036102b26c72fe818c2c2f6c91_258_0.png)

图 5.8：游戏的目标是使蓝色和红色向量（$\mathbf{x}$ 和 $A\mathbf{x}$）平行，其中 $A = \begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix}$。滑块改变蓝色向量 $\mathbf{x} = (\cos \theta, \sin \theta)^T$ 的极角 $\theta$。下方的面板显示了达到平行配置的时刻——恰好是当向量都与特征向量（细绿线）对齐时。在每个这样的位置，红色向量的长度就是特征值的模。

你可能想知道红色椭圆的方程是什么。要推导这个，注意变换的结果

$$\begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix} \begin{pmatrix} \cos \theta \\ \sin \theta \end{pmatrix} = \begin{pmatrix} \cos \theta + \sin \theta \\ \frac{3}{2} \cos \theta + \frac{1}{2} \sin \theta \end{pmatrix}.$$

这是 $\mathbb{R}^2$ 中一条曲线的参数方程。如果你更喜欢笛卡尔形式，令 $x = \cos \theta + \sin \theta$ 和 $y = \frac{3}{2} \cos \theta + \frac{1}{2} \sin \theta$。求解这些关于 $\cos \theta$ 和 $\sin \theta$ 的联立方程，并利用 $\cos^2 \theta + \sin^2 \theta = 1$，我们得到椭圆的笛卡尔方程：

$$\frac{5}{2}x^2 - 4xy + 2y^2 = 1.$$

这个方程是*二次*形式，我们之前在 §3.6 中见过。

你还会从图 5.8 中注意到，椭圆到原点的最大和最小距离看起来是沿着绿色特征向量方向的，如果情况确实如此，那么最大和最小距离将由特征值的模给出。这个观察确实是正确的。我们将在下一节讨论*基变换*时解释为什么会这样。

#### 零、虚和重特征值

如果一个 $2 \times 2$ 矩阵的两个特征值是实数且非零，其几何图像本质上与图 5.8 相同。变换将蓝色圆变成红色椭圆。特征值决定了椭圆的大小，特征向量决定了其方向。

然后你可以想象，如果其中一个特征值为零（另一个非零），红色椭圆会坍缩（或*退化*）成一条线。这种情况显示在图 5.9 的左面板中，通过将代码中的矩阵替换为问题中的第二个矩阵得到，即

$$\begin{pmatrix} 1 & 1 \\ 1/2 & 1/2 \end{pmatrix}.$$

快速计算表明该矩阵具有以下特征值和特征向量

$$\lambda_1 = \frac{3}{2}, \quad \mathbf{e}_1 = \begin{pmatrix} 2 \\ 1 \end{pmatrix}, \qquad \lambda_2 = 0, \quad \mathbf{e}_2 = \begin{pmatrix} -1 \\ 1 \end{pmatrix}.$$

确实，我们在图中看到红色线的方向是 $\mathbf{e}_1$。方向 $\mathbf{e}_2$ 由绿线显示，尽管从这个快照中我们无法看到蓝色和红色向量实际上沿着 $\mathbf{e}_2$ 对齐。值得注意的是，当其中一个特征值为零时，矩阵的行列式也为零，因此不可逆。

![](img/3b19ef036102b26c72fe818c2c2f6c91_259_0.png)

图 5.9 的右面板显示了问题中最后一个矩阵的几何图像：

$$\begin{pmatrix} 1 & 1 \\ -3/2 & 1/2 \end{pmatrix}.$$

然而，这次不可能使红色和蓝色向量平行——移动滑块只会让向量在圆周上互相追逐。这是因为矩阵具有复特征值和特征向量，即

$$\lambda_1 = \frac{3 + \sqrt{23}i}{4}, \quad \mathbf{e}_1 = \begin{pmatrix} -1 - \sqrt{23}i \\ 6 \end{pmatrix}, \qquad \lambda_2 = \frac{3 - \sqrt{23}i}{4}, \quad \mathbf{e}_2 = \begin{pmatrix} -1 + \sqrt{23}i \\ 6 \end{pmatrix}.$$

我们可以想象，如果我们为图表增加两个额外维度来处理 $\mathbf{x}$ 的每个分量是复数这一事实，向量将会对齐。

用 SymPy 确认上述计算很有用。

```python
import sympy as sp
A = sp.Matrix([[1,1],[-sp.S(3)/2,sp.S.Half]])
A.eigenvects()
```

'Sympify' 操作符 S 将 Python 对象转换为 SymPy 对象。在上面，S(3)/2 被防止转换为浮点数 1.5（你应该尝试不使用 Sympify）。然后 Python 在右侧给出以下输出（左侧为解释）。

| | |
|---|---|
| $\lambda_1$ | [(3/4 - sqrt(23)*I/4, |
| Its multiplicity | 1, |
| $\mathbf{e}_1$ | [Matrix([[-1/6 + sqrt(23)*I/6], [1]]))], |
| $\lambda_2$ | (3/4 + sqrt(23)*I/4, |
| Its multiplicity | 1, |
| $\mathbf{e}_2$ | [Matrix([[-1/6 - sqrt(23)*I/6], [1]]))]] |

特征值 $\lambda_i$ 的*重数*意味着它在代数上作为*特征多项式* $\det(A - \lambda I) = 0$ 的根被计算的次数。一个具有重复实特征值的矩阵的例子是

$$\begin{pmatrix} 1 & 1/2 \\ 0 & 1 \end{pmatrix}.$$

以通常的方式求解特征多项式，你会发现二次方程具有重复的实根 $\lambda_1 = \lambda_2 = 1$（即特征值的重数为 2），对应的特征向量为 $\mathbf{e}_1 = \mathbf{e}_2 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$。一个 $n \times n$ 矩阵如果少于 $n$ 个线性无关的特征向量，则称为*亏损矩阵*。你能预测在这种情况下向量对齐游戏会是什么样子吗？（见练习 6c）。

最后，这是如何使用 `scipy.linalg` 进行相同的特征值/特征向量计算。这比 SymPy 快得多，除非需要符号计算，否则它应该是你的默认方法。我们在 `eigshow.ipynb` 中使用此方法以绿色绘制特征方向。

```python
import numpy as np
import scipy.linalg as LA
A = np.array([[1, 1],[-1.5, 0.5]])
lam, w = LA.eig(A)
```

lam 现在是一个特征值数组，w 是一个二维数组，其列是 A 的归一化特征向量。
与 SymPy 方法不同，scipy.linalg.eig 可以相当快地处理大型矩阵（见练习 4）。另外注意 SymPy 方法不会归一化特征向量，但 SciPy 会。

#### 讨论

- **动力系统再探。** 在第 4 章中，我们简要讨论了动力系统相空间中不动点的稳定性。事实上，不动点的稳定性可以由矩阵的特征值决定。特别是，如果我们围绕不动点*线性化*动力系统 x' = F(x)，并考虑线性化系统 x' = Ax。那么，A 的特征值的实部的符号决定了不动点的稳定性。关于线性化稳定性的更多细节，请参见 [75]。
关键结果如下：如果 A 的所有特征值都具有*负实部*，则不动点是稳定的（即它是一个局部吸引子）。如果所有特征值都具有正实部，则不动点是不稳定的（一个局部排斥子）。如果特征值的实部具有不同的符号，那么它是一个鞍点（它在某些方向上是稳定的，但在其他方向上是不稳定的）。
具体来说，让我们重新审视 §4.6 中的洛伦兹系统，我们发现原点是其中一个不动点。让我们确定原点是稳定的还是不稳定的。围绕原点线性化系统（即忽略二次项）并使用标准参数值 σ = 10, b = 8/3, r = 28，我们得到线性化系统：

x' = Ax, 其中 A = \begin{pmatrix} -10 & 10 & 0 \\ 28 & -1 & 0 \\ 0 & 0 & -8/3 \end{pmatrix}.

你应该验证 A 的特征值是

-\frac{8}{3}, -\frac{11 \pm \sqrt{1201}}{2}.

有两个负特征值和一个正特征值。因此，原点不是一个稳定的不动点，而是一个鞍点。这与我们在动画中看到的轨迹行为一致：一条轨迹飞向原点然后远离它，形成蝴蝶翅膀。

- **凯莱-哈密顿定理。** 下面的定理给出了方阵 A 及其特征多项式 det(A - λI) = 0 之间一个令人惊讶的关系。

**定理 5.3** *(凯莱-哈密顿定理)* 每个方阵都满足其自身的特征多项式。

例如，我们发现矩阵 $A = \begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix}$ 的特征多项式为 $2\lambda^2 - 3\lambda - 2 = 0$。可以很容易地验证

$$2A^2 - 3A - 2I = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.$$

关于一般性证明，请参见 [14]。应用示例见练习 5。
该定理以英国数学家 *Arthur Cayley* (1821–1895) 和爱尔兰数学家 *Sir William Rowan Hamilton* (1805–1865) 的名字命名。两人都是多产的数学家，从年轻时就做出了重大贡献：Cayley 在 25 岁前至少发表了 28 篇论文；Hamilton 在 22 岁时，还在读本科，就成为了爱尔兰的天文学教授和皇家天文学家。

## eigshow.ipynb (用于绘制图 5.3)

```python
import numpy as np
from scipy import linalg as LA
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

在此输入矩阵
找出其特征向量 (w)

```python
A = np.array([[1,1],[1.5,0.5]])
lam, w = LA.eig(A)
```

为滑块留出空间
保持纵横比相等
设置绘图窗口

```python
fig, ax = plt.subplots()
plt.subplots_adjust(bottom=0.2)
ax.set_aspect('equal')
ax.set_title('Make the vectors parallel!')
ax.axis([-2,2,-2,2])
ax.grid('on')
```

绘制蓝色向量 x = (1, 0)ᵀ
绘制 Ax 为红色向量
添加图例

```python
Vec1, = ax.plot([0,1], [0,0],'bo-')
Vec2, = ax.plot([0,A[0,0]], [0,A[1,0]],'ro-')
plt.legend(['x', 'Ax'], loc='lower right')
```

x 的轨迹（蓝色虚线圆）
Ax 的轨迹（红色虚线椭圆）
绘制两个特征向量的方向
用细绿线表示

```python
Curve1,=ax.plot(1, 0,'b:')
Curve2,=ax.plot(A[0,0], A[1,0],'r--')
ax.plot([-w[0,0],w[0,0]],
        [-w[1,0],w[1,0]],'g', lw=0.5)
ax.plot([-w[0,1],w[0,1]],
        [-w[1,1],w[1,1]],'g', lw=0.5)
```

θ 滑块的尺寸和位置
用 LaTeX θ 标记滑块
其中 θ ∈ [0, 2π]

```python
axt = plt.axes([0.25, 0.1, 0.5, 0.02])
t_slide = Slider(axt, r'$\theta$',
                 0, 2*np.pi, valstep=0.001,
                 valinit=0)
```

从滑块获取 θ 值
使用 100 个值来绘制每条轨迹

```python
def update(val):
    t = t_slide.val
    T = np.linspace(0,t,100)
```

cos 和 sin 值的数组用于
绘制 x 的轨迹（蓝色圆）
将 x 重塑为 (2 × 100) 矩阵
计算 Ax（红色椭圆）
现在我们更新 4 个东西：
- 蓝色向量
- 红色向量
- 蓝色圆
- 红色椭圆

```python
    cT = np.cos(T)
    sT = np.sin(T)
    xT=np.array([[cT],[sT]]).reshape(2,len(T))
    AxT= A@xT

    Vec1.set_data([0,cT[-1]], [0,sT[-1]])
    Vec2.set_data([0,AxT[0,-1]],[0,AxT[1,-1]])
    Curve1.set_data(cT, sT)
    Curve2.set_data(AxT[0,:], AxT[1,:])

    fig.canvas.draw_idle()
```

当滑块改变时重新绘制

```python
t_slide.on_changed(update)

plt.show()
```

### 5.7 对角化：斐波那契数列再探

> 使用矩阵对角化来找到由下式定义的斐波那契数列第 $n$ 项的表达式
$$F_{n+2} = F_{n+1} + F_n, \quad F_0 = 0, \quad F_1 = 1. \tag{5.19}$$

你可能会惊讶地发现，尽管向量和矩阵在问题中没有明确出现，但这个问题可以用向量和矩阵优雅地解决。有几个想法结合在一起帮助我们做到这一点。

**想法 1** – 像 (5.19) 这样的线性递推关系*可以*用矩阵形式表示。
**想法 2** – 序列的第 $n$ 项可以通过求矩阵的 $n$ 次幂来获得。
**想法 3** – 矩阵的 $n$ 次幂可以使用矩阵*对角化*（下文解释）轻松（手动）计算。
目标是利用这些想法，用 $n$ 表示 $F_n$。让我们开始吧。

**想法 1：** 让我们找到一个矩阵 $A$，使得
$$\begin{pmatrix} F_{n+2} \\ F_{n+1} \end{pmatrix} = A \begin{pmatrix} F_{n+1} \\ F_n \end{pmatrix}. \tag{5.20}$$
换句话说，用 $A$ 乘以向量会使序列向前移动，揭示下一项。使用递推关系 (5.19)，我们可以将 (5.20) 的左边重写为
$$\begin{pmatrix} F_{n+2} \\ F_{n+1} \end{pmatrix} = \begin{pmatrix} F_{n+1} + F_n \\ F_{n+1} \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} F_{n+1} \\ F_n \end{pmatrix}$$
$$\implies A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}.$$

**想法 2：** 观察下面的等式链，通过反复用 $A$ 乘以 $\begin{pmatrix} F_1 \\ F_0 \end{pmatrix}$，我们将得到 $F_n$ 关于 $n$ 的显式表达式（只需读取下方分量即可）。
$$A^n \begin{pmatrix} F_1 \\ F_0 \end{pmatrix} = A^{n-1} \begin{pmatrix} F_2 \\ F_1 \end{pmatrix} = A^{n-2} \begin{pmatrix} F_3 \\ F_2 \end{pmatrix} = \dots = \begin{pmatrix} F_{n+1} \\ F_n \end{pmatrix}.$$

**想法 3：** 有一种比暴力矩阵乘法更聪明的方法来计算 $A^n$。这里是线性代数入门中一个非常重要的定理。

**定理 5.4** (*矩阵对角化*) 假设 $A$ 是一个 $k \times k$ 矩阵，具有 $k$ 个线性无关的特征向量 $\mathbf{e}_1, \mathbf{e}_2, \dots \mathbf{e}_k$，对应的特征值为 $\lambda_1, \lambda_2, \dots \lambda_k$。令 $P$ 是一个矩阵，其第 $i$ 列是 $\mathbf{e}_i$。那么，
$$A = PDP^{-1}, \quad \text{其中 } D = \begin{pmatrix} \lambda_1 & 0 & \cdots & 0 \\ 0 & \lambda_2 & \cdots & 0 \\ & & \ddots & \\ 0 & 0 & \cdots & \lambda_k \end{pmatrix}. \tag{5.21}$$
该定理直接源于观察 $AP = (\lambda_1 \mathbf{e}_1 \dots \lambda_n \mathbf{e}_n) = PD$。我们说 $A$ 被 $P$ *对角化*。

对角化的一个非常有用的应用是计算矩阵的整数次幂。首先，注意恒等式

$$A^2 = (PDP^{-1})(PDP^{-1}) = PD(P^{-1}P)DP^{-1} = PD^2P^{-1}$$

这源于矩阵乘法的结合律。通过归纳，对于所有正整数 $n$，我们有

$$A^n = PD^nP^{-1} = P \begin{pmatrix} \lambda_1^n & 0 & \cdots & 0 \\ 0 & \lambda_2^n & \cdots & 0 \\ & & \ddots & \\ 0 & 0 & \cdots & \lambda_k^n \end{pmatrix} P^{-1}$$

这只需要乘以 3 个矩阵，而不是 $n$ 个，这要归功于对角矩阵的 $n$ 次幂可以通过将每个对角元素提升到 $n$ 次幂来轻松计算。

使用我们的矩阵 $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ 并应用上一节概述的计算方法，我们得到特征多项式

$$\lambda^2 - \lambda - 1 = 0 \tag{5.22}$$

以及以下特征值和特征向量。

$$\lambda_1 = \frac{1 + \sqrt{5}}{2}, \quad \mathbf{e}_1 = \begin{pmatrix} \lambda_1 \\ 1 \end{pmatrix}, \qquad \lambda_2 = \frac{1 - \sqrt{5}}{2}, \quad \mathbf{e}_2 = \begin{pmatrix} \lambda_2 \\ 1 \end{pmatrix}.$$

然后我们使用特征向量作为 $P$ 的列。

$$P = \begin{pmatrix} \lambda_1 & \lambda_2 \\ 1 & 1 \end{pmatrix}, \qquad D = \begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}, \qquad P^{-1} = \frac{1}{\sqrt{5}} \begin{pmatrix} 1 & -\lambda_2 \\ -1 & \lambda_1 \end{pmatrix}. \tag{5.23}$$

现在我们可以轻松地将 $A$ 提升到 $n$ 次幂。

$$\begin{pmatrix} F_{n+1} \\ F_n \end{pmatrix} = A^n \begin{pmatrix} F_1 \\ F_0 \end{pmatrix} = PD^nP^{-1} \begin{pmatrix} 1 \\ 0 \end{pmatrix} = \frac{1}{\sqrt{5}} \begin{pmatrix} \lambda_1^{n+1} - \lambda_2^{n+1} \\ \lambda_1^n - \lambda_2^n \end{pmatrix}.$$

最后，请注意 $\lambda_1 = \phi \approx 1.618$（黄金比例 – 见 §1.6）且 $\lambda_2 = 1 - \phi$。读取上述方程的下方分量，我们得到 $F_n$ 关于 $n$ 的表达式（这就是所谓的 *Binet 公式*）。

$$F_n = \frac{\phi^n - (1 - \phi)^n}{\sqrt{5}}. \tag{5.24}$$

练习 7 挑战你将此方法应用于一个 4 项递推关系。

#### 可视化对角化

如果 $A$ 代表一个线性变换，那么对角化 $A = PDP^{-1}$ 可以看作是将 $A$ 分解为一系列 3 个变换。让我们用 Python 来帮助我们可视化这些变换。

但在我们开始看代码之前，重新审视公式 5.23 中的矩阵 $P$ 会很有用。回想一下，如果 $\mathbf{e}_1$ 是 $A$ 的一个特征向量，那么 $\mathbf{e}_1$ 的任何非零常数倍也是。特别是，我们可以用*归一化*的特征向量 $\hat{\mathbf{e}}_1$ 和 $\hat{\mathbf{e}}_2$ 来填充 $P$ 的列：

$$\hat{\mathbf{e}}_1 = \frac{1}{\sqrt{\phi+2}} \begin{pmatrix} \phi \\ 1 \end{pmatrix} \quad \hat{\mathbf{e}}_2 = \frac{1}{\sqrt{3-\phi}} \begin{pmatrix} 1-\phi \\ 1 \end{pmatrix} = \frac{1}{\sqrt{\phi+2}} \begin{pmatrix} -1 \\ \phi \end{pmatrix} \qquad (5.25)$$

（其中我们使用了方程 $\phi^2 - \phi - 1 = 0$ 将 $\phi$ 的高次幂转化为 $\phi$ 的线性函数）。在这种形式下，很容易看出

$$\hat{\mathbf{e}}_1 \cdot \hat{\mathbf{e}}_1 = \hat{\mathbf{e}}_2 \cdot \hat{\mathbf{e}}_2 = 1, \quad \hat{\mathbf{e}}_1 \cdot \hat{\mathbf{e}}_2 = 0.$$

当满足这些性质时，我们称集合 $\{\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2\}$ 是 $\mathbb{R}^2$ 的一个*标准正交基*。

现在令 $P = \left(\hat{\mathbf{e}}_1 \quad \hat{\mathbf{e}}_2\right)$。让我们解释 $P$、$D$ 和 $P^{-1}$ 所代表的变换。

- $P$ 可以表示为 $\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$，其中 $\theta = \sin^{-1}\left(\frac{1}{\sqrt{\phi+2}}\right)$。换句话说，$P$ 代表一个逆时针旋转 $\theta \approx 31.7^\circ$。
- 因此，$P^{-1}$ 代表顺时针旋转相同的角度。
- $D = \begin{pmatrix} \phi & 0 \\ 0 & 1-\phi \end{pmatrix} \approx \begin{pmatrix} 1.618 & 0 \\ 0 & -0.618 \end{pmatrix}$ 代表在 $x$ 方向上缩放因子 $\approx 1.618$（放大），在 $y$ 方向上缩放因子 $\approx -0.618$（缩小并关于 $x$ 轴反射）。

图 5.10 总结了对左上角面板所示形状（一个单位圆，有一条线连接原点到 $(1, 0)$）执行的变换序列 $PDP^{-1}$。这些图片是代码 `diagonalise.ipynb` 的输出，该代码生成一个交互式绘图，带有一个滑块，从 $P^{-1}$ 开始逐步变换圆。最终变换后的形状是右上角面板所示的倾斜椭圆。

根据我们在上一节的研究以及本节的代码输出，人们可能会做出以下猜想：倾斜椭圆的半长轴和半短轴平行于特征向量 $\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2$，长度比为 $\lambda_1 : \lambda_2$。下图总结了这一猜想。

![](img/3b19ef036102b26c72fe818c2c2f6c91_266_0.png)

#### 讨论

- **基变换。** 让我们探讨为何椭圆的大小和方向由矩阵 $A = PDP^{-1}$ 的特征值和特征向量决定。设向量 $\mathbf{x}$ 有两种表示方式：1) 使用标准基表示为 $\mathbf{x} = x\mathbf{i} + y\mathbf{j}$；2) 使用特征基表示为 $\mathbf{x} = \tilde{x}\hat{\mathbf{e}}_1 + \tilde{y}\hat{\mathbf{e}}_2$。令这两个表达式相等，我们得到

$$\underbrace{(\mathbf{i}\ \mathbf{j})}_{I} \begin{pmatrix} x \\ y \end{pmatrix} = \underbrace{(\hat{\mathbf{e}}_1\ \hat{\mathbf{e}}_2)}_{P} \begin{pmatrix} \tilde{x} \\ \tilde{y} \end{pmatrix} \implies \begin{pmatrix} \tilde{x} \\ \tilde{y} \end{pmatrix} = P^{-1}\mathbf{x}.$$

换句话说，我们可以将 $P^{-1}$ 视为*基变换矩阵*，它给出了 $\mathbf{x}$ 在特征基下的坐标。在新坐标系中，椭圆具有简单的方程

$$\left(\frac{\bar{x}}{\lambda_1}\right)^2 + \left(\frac{\bar{y}}{\lambda_2}\right)^2 = 1. \qquad (5.26)$$

这种基变换也解释了为什么图 5.8 中的椭圆沿特征向量方向排列，其大小由特征值决定。

- **谱定理。** 在上一节中，我们找到了矩阵 $\begin{pmatrix} 1 & 1 \\ 3/2 & 1/2 \end{pmatrix}$ 的特征向量（图 5.8 中的绿线）。这些特征向量并不正交。另一方面，在本节中，我们发现 $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ 的特征向量是正交的（因此，经过归一化后，是标准正交的）。是否有办法判断一个矩阵是否具有正交特征向量？这里是线性代数中一个非常重要的定理。

> **定理 5.5** *（谱定理）* 每个实对称矩阵都有实特征值和正交特征向量。

证明参见 [194]。谱定理解释了为什么矩阵 $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ 产生了一个标准正交特征基（因为它是对称的）。特征向量的标准正交性等价于表达式 $P^T P = I$（其中 $P$ 的列是 $A$ 的特征向量）。换句话说，$P^{-1} = P^T$，我们可以将矩阵对角化为 $A = PDP^T$。

- **特征值法。** 我们已经展示了如何使用矩阵对角化来求解斐波那契递推关系。实际上，有一种更简洁的方法称为*特征值法*，它跳过了写出矩阵的步骤，将方法浓缩到其最本质的部分。方法如下。求解 $F_{n+2} - F_{n-1} - F_n = 0$，初始条件为 $(F_0, F_1) = (0, 1)$：

1. 写出*特征多项式*
   $$m^2 - m - 1 = 0.$$
2. 求解得到两个根：
   $$m_{\pm} = \frac{1 \pm \sqrt{5}}{2}.$$
3. $F_n$ 的解为
   $$F_n = C_1(m_+)^n + C_2(m_-)^n,$$
   其中 $C_1$ 和 $C_2$ 是待定常数。
4. 代入“初始条件” $(F_0, F_1) = (0, 1)$ 求得：
   $$\left. \begin{aligned} C_1 + C_2 &= 0 \\ m_+ C_1 + m_- C_2 &= 1 \end{aligned} \right\} \implies C_1 = \frac{1}{\sqrt{5}}, \quad C_2 = -\frac{1}{\sqrt{5}}.$$

这正如预期地得到了比内公式 (5.24)。关于为什么这种方法与对角化方法产生相同结果的详细说明，请参见 [104]。

## diagonalise.ipynb（用于绘制图 4.13 的每个面板）

```python
import numpy as np
from scipy import linalg as LA
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

在此处输入矩阵

```python
A= np.array([[1,1],[1,0]])
```

特征值和矩阵 $P$
我们还需要 $P^{-1}$...
以及对角矩阵 $D$

```python
lam, P = LA.eig(A)
Pinv = LA.inv(P)
D = np.array([[lam[0],0],[0,lam[1]]])
```

为滑块留出空间
保持纵横比相等
设置绘图窗口

```python
fig, ax = plt.subplots()
plt.subplots_adjust(bottom=0.2)
ax.set_aspect('equal')
ax.axis([-2,2,-1.5,1.5])
ax.grid('on')
```

极角 $\in [0, 2\pi]$
待变换的单位圆 $\mathbf{x}$
将 $\mathbf{x}$ 重塑为 $(2 \times 100)$ 矩阵
$P^{-1}\mathbf{x}$
$DP^{-1}\mathbf{x}$
$PDP^{-1}\mathbf{x}$

```python
T = np.linspace(0,2*np.pi,100)
X = np.array([[np.cos(T)],[np.sin(T)]])\
    .reshape(2,len(T))
PinvX= Pinv@X
DPinvX= D@PinvX
PDPinvX= P@DPinvX
```

原始形状（带线段的圆）用蓝色虚线表示
变换后的形状用红色实线表示

```python
Vec1,  = ax.plot([0,X[0,0]], [0,X[1,0]],'bo:')
Curve1,= ax.plot(X[0,:], X[1,:],'b:')
Vec2,  = ax.plot([0,X[0,0]], [0,X[1,0]],'ro-')
Curve2,= ax.plot(X[0,:], X[1,:],'r-')
```

滑块尺寸和位置
将对角化分为 3 个步骤
步骤之间平滑过渡
隐藏滑块值（$t \in [0, 3]$）
为滑块添加自定义标签
在 $t$ 值 1、2、3 处
分别设置标签为 $P^{-1}$、$D$、$P$

```python
axt = plt.axes([0.25, 0.1, 0.5, 0.02])
t_slide = Slider(axt, '',0, 3, valstep=0.001,
                valinit=0)
t_slide.valtext.set_visible(False)
axt.add_artist(axt.xaxis)
slider_ticks = [1,2,3]
slider_label = [r'$P^{-1}$', r'$D$', r'$P$']
axt.set_xticks(slider_ticks, slider_label)
```

在给定的 $t$ 值生成数据
在以下状态之间进行平滑线性插值：
a) $t = 0$ 时的原始状态（$\mathbf{x}$）
b) $t = 1$ 时的变换状态（$P^{-1}\mathbf{x}$）
接下来两个状态之间的插值：
a) $t = 1$ 时的原始状态（$P^{-1}\mathbf{x}$）
b) $t = 2$ 时的变换状态（$DP^{-1}\mathbf{x}$）
以及最后两个状态：
a) $t = 2$ 时的原始状态（$DP^{-1}\mathbf{x}$）
b) $t = 3$ 时的变换状态（$PDP^{-1}\mathbf{x}$）

```python
def Frame(t):
    if t<1:
        Xt=X
        Ft=t*PinvX+(1-t)*Xt
    elif 1<=t and t<2:
        Xt=PinvX
        Ft=(t-1)*DPinvX+(2-t)*Xt
    else:
        Xt=DPinvX
        Ft=(t-2)*PDPinvX+(3-t)*Xt
    return Xt, Ft
```

## diagonalise.ipynb（续）

```python
def update(val):
    t = t_slide.val
    Xt, Ft = Frame(t)
    Curve1.set_data(Xt[0,:], Xt[1,:])
    Vec1.set_data([0,Xt[0,-1]], [0,Xt[1,-1]])
    Curve2.set_data(Ft[0,:], Ft[1,:])
    Vec2.set_data([0,Ft[0,-1]], [0,Ft[1,-1]])
    fig.canvas.draw_idle()

t_slide.on_changed(update)
plt.show()
```

从滑块获取 *t* 值

原始/变换形状的数据

更新原始（蓝色）形状

更新变换后的（红色）形状

滑块改变时重新绘图

### 5.8 奇异值分解

> a) 对矩阵进行奇异值分解（SVD）

$$A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix},$$

并获得其秩-1 近似。

b) 使用 SVD 对你选择的图像进行图像降维。

在上一节中，我们看到了如何将一个方阵 $A$（满足某些条件）分解为 $A = PDP^{-1}$，其中 $D$ 是包含 $A$ 特征值的对角矩阵（定理 5.4）。在本节中，我们将把该定理推广到*任意*矩阵。

一些观察。

- (a) 给定任意矩阵 $A$，矩阵 $AA^T$ 和 $A^T A$ 都是对称矩阵。（这由性质 $(AB)^T = B^T A^T$ 得出。令 $B = A^T$。）
- (b) 根据谱定理（定理 5.5），$AA^T$ 的特征向量 $\mathbf{u}_i$ 可以选择为标准正交集。（$A^T A$ 的特征向量 $\mathbf{v}_i$ 同理。）
- (c) 矩阵 $AA^T$ 和 $A^T A$ 具有相同的特征值。
- (d) $AA^T$ 和 $A^T A$ 的特征值是非负的。

以下是 (c) 的简要证明。假设 $AA^T$ 的特征值为 $\lambda_i$，那么，将特征值关系式乘以 $A^T$，我们有：

$$AA^T \mathbf{u}_i = \lambda_i \mathbf{u}_i \implies A^T A(A^T \mathbf{u}_i) = \lambda_i (A^T \mathbf{u}_i). \qquad (5.27)$$

换句话说，$A^T A$ 具有特征值 $\lambda_i$，对应的特征向量为 $\mathbf{v}_i = A^T \mathbf{u}_i$。

对于 (d)，由于 $AA^T$ 的特征向量 $\{\mathbf{u}_i\}$ 是标准正交的，我们有（为清晰起见省略下标）：

$$1 = \mathbf{u} \cdot \mathbf{u} = \mathbf{u}^T \mathbf{u} \implies \lambda = \mathbf{u}^T (\lambda \mathbf{u}) = \mathbf{u}^T (AA^T \mathbf{u}) = (A^T \mathbf{u})^T (A^T \mathbf{u}) = |A^T \mathbf{u}|^2 \geq 0.$$

所有这些性质表明，即使 $A$ 可能是一个形状奇特、没有明显特殊性质或对称性的矩阵，我们也可以转而研究 $AA^T$ 和 $A^T A$，它们是方阵、对称矩阵，并研究它们的“特征性质”。这将有助于揭示 $A$ 本身的信息内容。

以下定理利用了上述性质。它是现代线性代数应用中最重要的定理之一。证明参见 [103, 194]。

**定理 5.6** *（奇异值分解）* 设 $A$ 是一个秩为 $r$ 的 $m \times n$ 矩阵。那么，我们可以写成

$$A = U \Sigma V^T,$$

其中

- $U$ 是一个 $m \times m$ 正交矩阵，其列是 $AA^T$ 的归一化特征向量（这些称为“左奇异向量”）
- $V$ 是一个 $n \times n$ 正交矩阵，其列是 $A^T A$ 的归一化特征向量（“右奇异向量”）

#### 手动进行SVD

让我们对矩阵 $A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ 进行SVD。请遵循以下步骤。

**步骤1：** 求 $AA^T$ 或 $A^T A$（选择更容易计算的那个）的特征值和特征向量。我们计算得到

$$AA^T = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}, \quad A^T A = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

显然，处理 $AA^T$ 更容易。特征值可以直接从对角线上读出，而（归一化的）特征向量也很容易写出。它们是：

$$\lambda_1 = 2, \quad \mathbf{u}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \qquad \lambda_2 = 1, \quad \mathbf{u}_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$$

这给出了第一个正交矩阵

$$U = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}.$$

我们还有奇异值 $\sigma_i = \sqrt{\lambda_i}$。因此，

$$\Sigma = \begin{pmatrix} \sqrt{2} & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$$

确保特征值按降序排列，并且矩阵 $\Sigma$ 用零填充以使其具有正确的维度。

**步骤2：** 求 $A^T A$ 的特征向量。我们不一定需要通过求解特征多项式来完成。相反，我们可以利用公式5.27中的知识，即 $\mathbf{v}_i = A^T \mathbf{u}_i$。我们可以直接得到两个特征向量（记得对它们进行归一化）。

$$A^T \mathbf{u}_1 = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 \\ 0 \end{pmatrix} \implies \mathbf{v}_1 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}.$$

$A^T \mathbf{u}_2 = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 \\ 1 \end{pmatrix} \implies \mathbf{v}_2 = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$.

然而，我们期望有3个相互正交的特征向量 $\{\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3\}$。在这种情况下，我们可以通过观察直接写出第三个基向量应该是什么（也许可以通过思考 $\{\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3\}$ 在 $\mathbb{R}^3$ 中的配置）。一个选择是

$\mathbf{v}_3 = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 \\ -1 \\ 0 \end{pmatrix}$,

（或者你也可以选择它的负向量）。如果通过观察找出缺失的向量太困难，可以使用行化简来帮助确定应该添加哪些其他线性无关向量到基中。然后应用*格拉姆-施密特正交化过程*（在§5.10中讨论）来获得一个标准正交基。

无论如何，我们现在得到了另一个正交矩阵 $V$。

$V = \begin{pmatrix} 1/\sqrt{2} & 0 & 1/\sqrt{2} \\ 1/\sqrt{2} & 0 & -1/\sqrt{2} \\ 0 & 1 & 0 \end{pmatrix}$.

**步骤3：** 完成分解 $A = U\Sigma V^T$。

$A = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} \sqrt{2} & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} \begin{pmatrix} 1/\sqrt{2} & 1/\sqrt{2} & 0 \\ 0 & 0 & 1 \\ 1/\sqrt{2} & -1/\sqrt{2} & 0 \end{pmatrix}$.

#### 低秩近似

由于有两个奇异值，$A$ 的秩为2。从其SVD中，我们也可以用特征向量 $\mathbf{u}_i, \mathbf{v}_i$ 和它的2个奇异值来表示 $A$：

$A = \sigma_1 \mathbf{u}_1 (\mathbf{v}_1)^T + \sigma_2 \mathbf{u}_2 (\mathbf{v}_2)^T$
$= \sqrt{2} \begin{pmatrix} 1 \\ 0 \end{pmatrix} \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \end{pmatrix} + \begin{pmatrix} 0 \\ 1 \end{pmatrix} \begin{pmatrix} 0 & 0 & 1 \end{pmatrix}$
$= \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 0 \end{pmatrix} + \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$.

在最后一行中，第一部分被认为比第二部分包含更多信息，因为它与一个更大的奇异值相关联。因此，我们说 $A$ 的秩-1近似是 $\begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 0 \end{pmatrix}$（这似乎是一个显而易见的答案）。

#### 使用Python进行SVD

在实践中，SVD通常用于寻找大得多的矩阵的低秩近似。我们来看一个SVD可用于压缩图像的例子。

灰度图像可以用一个 $m \times n$ 矩阵表示，其中每个数字代表一个像素的亮度，范围从0（黑色）到255（白色）。图5.12展示了一个例子。*昙花*（其花朵只开放一个晚上）的照片由一个 $921 \times 1464$ 矩阵表示。代码 `svd.ipynb` 对这张照片应用SVD，并允许用户调整用于秩-$N$近似的奇异值数量 $N$。

请注意，奇异值按降序排列，对于这张照片，$\sigma_i$ 的大小急剧下降（注意对数刻度）。该图表明，对于 $i \geq 100$，项 $\sigma_i \mathbf{u}_i (\mathbf{v}_i)^T$ 所包含的信息远不如 $i < 100$ 的那些项关键。这解释了为什么当 $N$ 从100增加到921时，视觉上的增益并不大，正如我们从图中看到的那样。

有人可能会问：使用秩-$N$近似而不是完整图像能节省多少存储空间？嗯，SVD需要存储 $N$ 个特征向量 $\mathbf{u}_i$（每个包含 $m$ 个数字），$N$ 个特征向量 $\mathbf{v}_i$（每个包含 $n$ 个数字），当然还有 $N$ 个奇异值本身。总共需要的数据量是 $Nm + Nn + N = N(m + n + 1)$，而完整数据是 $nm$。在图5.12的图像压缩中，$(m, n) = (921, 1464)$，因此使用100个奇异值，我们只保留了完整数据的大约18%，但重建的图像质量令人满意。

最后，关于代码 `svd.ipynb` 的几点观察。

- SVD操作的关键是SciPy的 `linalg.svd` 函数：
  ```python
  U, s, VT = svd(A)
  ```
  请注意，输出 $s$ 是一个一维的奇异值数组（而不是一个 $m \times n$ 数组）。
- 使用 $N$ 个奇异值的压缩步骤（调整大小）是
  $$A = \sum_{i=1}^{N} \sigma_i \mathbf{u}_i (\mathbf{v}_i)^T. \tag{5.28}$$
  这个秩-$N$近似是由代码中的 `resize_image` 函数完成的。
- 滑块已被转换为对数刻度，其位置与奇异值图的对数 $x$ 轴相匹配。我们还覆盖了滑块上的显示，使其显示 $N$ 的值而不是 $\log_{10} N$。
- 你可以使用任何jpeg图像——只需将其放在与代码相同的文件夹中。我们建议使用Pillow (PIL)包$^6$将图像读入矩阵并将其转换为灰度。这是通过以下代码行实现的：
  ```python
  A = Image.open('flowers.jpeg').convert('L')
  ```
  代码也可以修改为对彩色图像执行SVD。练习9c中给出了一个演练。

262

5 线性代数

![](img/3b19ef036102b26c72fe818c2c2f6c91_275_0.png)

图5.12：在泰国北部发现的*昙花*（“夜之女王”）花朵的照片。该图像使用奇异值分解进行缩减。左上角面板显示了按降序排列的奇异值大小（注意对数刻度）。滑块调整保留的奇异值数量 $N$。显示了不同 $N$ 值下的重建图像。

讨论

- SVD的可视化总结。

![](img/3b19ef036102b26c72fe818c2c2f6c91_275_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_275_2.png)

- **SVD的现实世界应用**在于需要从大型二维数据中提取关键信息的情况。除了图像/数据压缩，SVD还用于机器学习任务，例如：

- 异常值检测和数据集去噪；
- 线性回归（*即*寻找系统 $A\mathbf{x} = \mathbf{b}$ 的最佳近似解）；
- 视频/购物/社交媒体平台上的推荐系统；
- 人脸识别 [150]。

关于SVD在这些应用中的作用，更多信息请参见 [2, 34, 195]。

## svd.ipynb（用于绘制图5.17的顶部两个面板）

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
from PIL import Image
from scipy.linalg import svd
%matplotlib
```

PIL = Python图像库

使用你自己的jpeg图像（我们将其转换为灰度图）

```python
A = Image.open('flowers.jpeg').convert('L')
```

执行SVD

```python
U, s, VT = svd(A)
```

$N$ = 奇异值的数量
秩-$N$近似（公式5.28）

```python
def resize_image(N):
    return U[:,:N] @ np.diag(s[:N]) @ VT[:N,:]
```

并排绘制两个图形

```python
fig,(ax1, ax2) = plt.subplots(1,2,
    figsize=(10,4))
```

滑块的空间
设置$\sigma_i$的索引$i$的范围

```python
plt.subplots_adjust(bottom=0.2)
ax1.set_xlim(1,len(s))
ax1.title.set_text('Singular values')
ax1.grid('on')
```

在对数尺度上绘制$\sigma_i$关于$i$的图（红色）

```python
ax1.loglog(s,'ro-', markersize=3)
```

$N$的初始选择
进行秩-$N$近似
显示调整大小后的图像

```python
N = 10
image = resize_image(N)
ax2.imshow(image, cmap='gray')
```

将滑块定位在x轴下方

```python
axt = plt.axes([0.125, 0.1, 0.355, 0.05])
```

对滑块应用$\log_{10}$

```python
N_slide = Slider(axt, 'N',
    0, np.log10(len(s)),
    valstep=0.05, valinit=1)
```

滑块上$N$的正确值

```python
N_slide.valtext.set_text(N)
```

从滑块获取$N$（撤销对数）
显示$N$的正确值
进行秩-$N$近似并显示

```python
def update(val):
    N = round(10**N_slide.val)
    N_slide.valtext.set_text(N)
    image = resize_image(N)
    ax2.imshow(image, cmap='gray')
    fig.canvas.draw_idle()
```

当滑块改变时，重新显示右侧的照片

```python
N_slide.on_changed(update)

plt.show()
```

### 5.9 秩-零化度定理

> *秩-零化度定理*指出，对于一个$m \times n$矩阵$A$，

$$\text{rank}(A) + \text{nullity}(A) = n. \tag{5.29}$$

验证以下矩阵的定理。

$$A = \begin{pmatrix} 1 & -1 & -1 \\ 1 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix} \quad B = \begin{pmatrix} 1 & -1 & -1 \\ 0 & 0 & 1 \\ 0 & 0 & 1 \end{pmatrix} \quad C = \begin{pmatrix} 1 & -1 & -1 \\ 2 & -2 & -2 \\ 3 & -3 & -3 \end{pmatrix} \quad D = (3 \times 3) \text{ 零矩阵}.$$

秩-零化度定理是大学水平线性代数中最重要的定理之一。简而言之，它源于这样一个观察：如果一个$m \times n$矩阵的（行最简形）有$r$个主元1，那么方程$A\mathbf{x} = \mathbf{0}$的解需要$n - r$个自由变量。关于该定理的证明，请参阅本章引言中推荐的任何教科书。

秩-零化度定理的等价重述如下：对于一个$m \times n$矩阵$A$，

$$\dim(\text{列空间}) + \dim(\text{零空间}) = n.$$

该定理也可以用线性变换术语来表达。回想一下，矩阵$A$表示一个线性变换$T : V \to W$。用$T$的术语来说，秩-零化度定理指出：

$$\dim(\text{im } T) + \dim(\text{ker } T) = \dim V.$$

在用Python演示该定理之前，我们先做一些计算。取题目中的矩阵$A$。进行行化简，我们发现

$$A = \begin{pmatrix} 1 & -1 & -1 \\ 1 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix} \xrightarrow{\text{RREF}} \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

因此，$A$的秩为3。列空间是整个$\mathbb{R}^3$。

为了找到零化度，我们求解$A\mathbf{x} = \mathbf{0}$并计算自由变量的数量。在这种情况下，由于$A$是满秩的，它是可逆的，因此我们有唯一解$\mathbf{x} = A^{-1}\mathbf{0} = \mathbf{0}$（即没有自由变量）。零空间仅包含一个向量$\mathbf{0}$，因此零化度为0。

我们得出结论，秩-零化度定理得到满足，因为3（秩）+ 0（零化度）= 3（列数）。

对于矩阵$B$，我们通过观察可以判断其秩为2（最后一行是冗余的）。更精确地说，列空间是

$$\text{span} \left\{ \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} -1 \\ 1 \\ 1 \end{pmatrix} \right\}.$$

从几何上看，这是平面$y - z = 0$。你可以通过计算两个向量的叉积来验证这一点。

为了找到零化度，求解$B\mathbf{x} = \mathbf{0}$，我们得到解

$$\mathbf{x} = c \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}, \quad c \in \mathbb{R}.$$

因此零化度为1（一条直线）。这再次与秩-零化度定理一致（$2 + 1 = 3$）。

对于矩阵$C$，各行只是彼此的倍数，因此秩为1。列空间就是向量$(1\ 2\ 3)^T$方向上的直线。

对于零化度，求解$C\mathbf{x} = \mathbf{0}$得到解

$$\mathbf{x} = c_1 \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} + c_2 \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix}, \quad c_1, c_2 \in \mathbb{R}.$$

因此零化度为2。这与秩-零化度定理一致（$1 + 2 = 3$）。

$C$的零空间是由两个向量张成的平面。要找到平面的方程，你*可以*计算两个基向量的叉积来得到方程

$$x - y - z = 0.$$

或者，法向量$(1\ -1\ -1)^T$也平行于$C$的行（*任何*行），因此你可以直接通过检查$C$的行来读出二维零空间的方程。这个性质源于思考方程$A\mathbf{x} = \mathbf{0}$中的乘法，并注意到$A$的行必须垂直于零空间中的列向量$\mathbf{x}$。这个性质有时表述为以下定理。

**定理5.7** *设$A$是一个$m \times n$矩阵。$A$的行空间和零空间是$\mathbb{R}^n$中的正交补。*

最后，零矩阵$D$的情况是平凡的：列空间是零向量，而零空间是整个$\mathbb{R}^3$。秩-零化度定理再次得到满足（$0 + 3 = 3$）。

#### 可视化秩-零化度定理

为了可视化，将每个矩阵与一个线性变换$T$关联起来会有所帮助。设$\mathbf{x}$是单位球$x^2 + y^2 + z^2 = 1$内部和表面上的点的位置向量。我们将$T$的定义域取为该球体。然后，我们将应用矩阵来找到球体在$T$下的像。最后，我们将通过考虑实心球体的哪一部分被$T$映射到零向量来可视化$T$的核。

这些空间的可视化如图5.14所示。每一行图形对应于给定的4个矩阵之一。这里的关键观察是，每一行中像和核的维数之和总是等于3。

重要的是要记住，此图中的球体（和椭球体）都旨在表示三维实体（而不仅仅是外壳）。例如，请注意，核是定义域的子集，因此第二行中的绿色线段和第三行中的圆盘都包含在球形定义域内。

零向量也作为黑点添加到所有图形中。它显然是定义域的一部分（球体的中心）。此外，由于我们总有$T(\mathbf{0}) = \mathbf{0}$，零向量也同时属于$\text{im}(T)$和$\text{ker}(T)$。

#### 代码亮点（出现四元数）

代码`ranknullity.ipynb`生成图5.14的每一行。这是一段相当长的代码，因为我们同时生成3个图形。每个子图都是交互式的，意味着你可以旋转它们并放大/缩小。

为了可视化核，代码使用`scipy.linalg.null_space`来生成零空间的（归一化）基。然后，通过计算基中有多少个向量来获得零化度。这样，如果零化度为0、1和3，就很容易绘制点、线和球体。

当零化度等于2时，可视化核是代码中最复杂的部分。函数`kernel2D`绘制对应于ker(T)的球体切片。更准确地说，核是一个包含两个从原点出发的给定单位向量的单位圆盘。

为此，我们创建单位圆盘$\{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 \le 1, z = 0\}$并将其旋转以匹配核。我们选择的过程很有趣，因为它是一种在计算机游戏中常用的旋转技术，即使用*四元数*。以下是函数`kernel2D`所做工作的总结。

- 创建$x$-$y$平面中的单位圆盘（使用极坐标）。注意其单位法向量为$\mathbf{k} = (0, 0, 1)$。
- 核的法向量就是给定矩阵的任意一行（感谢定理5.7）。将其归一化得到向量$\hat{\mathbf{N}}$。
- 所需的旋转是将$\mathbf{k}$映射到$\hat{\mathbf{N}}$的旋转。旋转角度为$\theta = \cos^{-1} \mathbf{k} \cdot \hat{\mathbf{N}}$。旋转轴为$\mathbf{k} \times \hat{\mathbf{N}}$。将此轴归一化得到单位向量$\mathbf{I}$。
- 执行此旋转的四元数可以写成所谓的极坐标形式

$$\mathbf{q} = \cos \frac{\theta}{2} + \mathbf{I} \sin \frac{\theta}{2}.$$

如果你目前不熟悉四元数也没关系（我们将在§6.6中详细讨论它们）。这里的关键是，要执行绕任意轴$\mathbf{I}$旋转角度$\theta$的空间旋转，使用四元数的过程提供了最简单的解决方案。四元数有一个等效的$3 \times 3$矩阵形式，我们在代码中也使用它来乘以向量，以通常的方式旋转它们。

- 然后可以绘制旋转后的单位圆盘以及ker(T)的两个基向量。

该代码应该适用于你抛给它的任何$3 \times 3$矩阵。

秩-零化度定理也适用于非方阵，尽管代码需要稍作修改。你将在练习10中探索非方阵的可视化。

#### 讨论

- **四个基本子空间。** 在吉尔伯特·斯特朗的著名著作《线性代数导论》[194]中，你可以找到关于行空间和列空间关键结论的精美图示总结，包括秩-零化度定理和定理5.7。下图展示了该图的一个版本。

![](img/3b19ef036102b26c72fe818c2c2f6c91_281_0.png)

图 5.13：斯特朗的 $m \times n$ 矩阵 $A$ 的四个基本子空间。

### 5.9 秩-零化度定理

![](img/3b19ef036102b26c72fe818c2c2f6c91_282_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_282_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_282_2.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_282_3.png)

图 5.14：秩-零化度定理可视化：dim(像) + dim(核) = 3。

## ranknullity.ipynb (用于绘制图3.13的每一行)

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy.linalg as LA
from scipy.spatial.transform import Rotation
%matplotlib
```

三维旋转函数

在此输入矩阵

```python
A= np.array([[1,-1,-1],[1,1,1],[0,0,1]])
```

创建 $\theta$ 和 $\phi$ 值的网格（球坐标）($\theta, \phi$) 是单位球面上的一个点

```python
Theta= np.linspace(0, 2*np.pi, 25)
Phi = np.linspace(0, np.pi, 25)
theta, phi = np.meshgrid(Theta, Phi)
```

单位球面上点的笛卡尔坐标

```python
X = np.cos(theta)*np.sin(phi)
Y = np.sin(theta)*np.sin(phi)
Z = np.cos(phi)
```

我们将并排绘制3个图形

```python
fig = plt.figure()
```

第一个图 = 单位球

```python
##### 第一个图：定义域
ax = fig.add_subplot(131, projection='3d')
```

用于绘图美化的函数，等比例坐标轴

```python
def plot_axes(name):
    ax.set_box_aspect((1,1,1))
    ax.set_xlim(-1,1)
    ax.set_ylim(-1,1)
    ax.set_zlim(-1,1)
    ax.set_xlabel('x')
    ax.set_ylabel('y')
    ax.set_zlabel('z')
    ax.set_title(name)
    ax.plot(0,0,0,'k.')
```

将显示名称作为绘图标题，在原点添加一个黑点

用于绘制曲面的函数，设置透明度，添加黑色轮廓线

```python
def plot_3D(X, Y, Z):
    ax.plot_surface(X, Y, Z, alpha=0.2,
                    edgecolor='k', cmap='rainbow')
```

准备第一个标题为“定义域”的图，绘制球体

```python
plot_axes('Domain')
plot_3D(X, Y, Z)
```

第二个图 = 球体在 $A$ 下的像

```python
##### 第二个图：像
ax = fig.add_subplot(132, projection='3d')
```

第三个图显示（实心）球体的哪一部分被映射到0

```python
##### 第三个图：核
ax = fig.add_subplot(133, projection='3d')
```

让SciPy找到零空间的基
基中有多少个向量？

```python
NS = LA.null_space(A)
nullity = NS.shape[1]
```

用于绘制二维核的函数
在x-y平面创建一个单位圆盘
使用极坐标 (r, θ)
圆盘将被旋转并映射到核
单位圆盘的网格数据格式

```python
def kernel2D():
    r = np.linspace(0, 1, 20)
    theta = np.linspace(0, 2*np.pi, 20)
    R, Theta = np.meshgrid(r, theta)
    xx = R*np.cos(Theta)
    yy = R*np.sin(Theta)
    zz = 0*xx
```

A的每一行都与核正交（见定理5.7）
如果法向量与k平行，那么…
核就是未变换的圆盘

```python
normal = A[0,:]
if normal[0]==0 and normal[1]==0 and\n    normal[2]!=0:
    RX = xx
    RY = yy
    RZ = zz
```

否则，
计算核的单位法向量
将圆盘映射到核的旋转轴
归一化旋转轴
k与法向量之间的夹角 θ

```python
else:
    N = normal/LA.norm(normal)
    V = np.cross([0,0,1], N)
    axis = V/LA.norm(V)
    th = np.arccos(N[2])
    cos2, sin2 = np.cos(th/2), np.sin(th/2)
    Isin2 = sin2*axis
    Quat = np.append(Isin2, cos2)
    rot = Rotation.from_quat(Quat)
    RX, RY, RZ= transform(rot.as_matrix(),
                          xx, yy, zz)
```

四元数 cos(θ/2) + I sin(θ/2)
SciPy使用四元数进行旋转
使用四元数的矩阵形式变换单位圆盘

添加零空间的(±)基向量（绿色）

```python
ax.plot([-NS[0,0], NS[0,0]],
        [-NS[1,0],NS[1,0]],[-NS[2,0],NS[2,0]],'g-')
ax.plot([-NS[0,1], NS[0,1]],
        [-NS[1,1],NS[1,1]],[-NS[2,1],NS[2,1]],'g-')
```

将核绘制为旋转的圆盘

```python
plot_3D(RX, RY, RZ)
```

一维核 = 平行于基向量的直线
二维核 = 旋转的单位圆盘
三维核 = （实心）单位球

```python
if nullity == 1:
    ax.plot([-NS[0,0], NS[0,0]],
            [-NS[1,0],NS[1,0]],[-NS[2,0],NS[2,0]],'g-')
if nullity == 2:
    kernel2D()
if nullity == 3:
    plot_3D(X, Y, Z)
```

准备第三个图

```python
plot_axes('Kernel')
plt.tight_layout()
plt.show()
```

### 5.10 格拉姆-施密特正交化过程与正交多项式

> 给定多项式
> $$1, x, x^2, x^3, x^4, x^5.$$
> 使用格拉姆-施密特过程获得 $\mathcal{P}_5$ 的一个标准正交基，即定义在 $[-1, 1]$ 上、次数至多为5的多项式构成的向量空间，其内积定义为
> $$\langle f, g \rangle = \int_{-1}^{1} f(x)g(x) \, \mathrm{d}x. \qquad (5.30)$$

*格拉姆-施密特过程* 是一种从给定的线性无关基 $\{\mathbf{v}_1, \mathbf{v}_2, \dots \mathbf{v}_n\}$ 出发，为向量空间 $V$ 获得标准正交基 $\{\mathbf{e}_1, \mathbf{e}_2, \dots \mathbf{e}_n\}$ 的过程。该过程如下（证明见 [14, 103]）。

1. 从 $\mathbf{v}_1$ 开始，将其归一化得到 $\mathbf{e}_1$。
   $$\mathbf{e}_1 = \frac{\mathbf{v}_1}{|\mathbf{v}_1|}.$$
2. 将 $\mathbf{v}_2$ 写为 $\mathbf{v}_2 = \mathbf{v}_2^{\parallel} + \mathbf{v}_2^{\perp}$，其中 $\mathbf{v}_2^{\parallel}$ 和 $\mathbf{v}_2^{\perp}$ 分别是 $\mathbf{v}_2$ 平行和垂直于 $\mathbf{e}_1$ 的分量。注意 $\mathbf{v}_2^{\parallel}$ 是 $\mathbf{v}_2$ 沿 $\mathbf{e}_1$ 方向的投影，即
   $$\mathbf{v}_2^{\parallel} = (\mathbf{v}_2 \cdot \mathbf{e}_1)\mathbf{e}_1.$$
3. 如下获得分量 $\mathbf{v}_2^{\perp}$ 和 $\mathbf{e}_2$。
   $$\mathbf{v}_2^{\perp} = \mathbf{v}_2 - (\mathbf{v}_2 \cdot \mathbf{e}_1)\mathbf{e}_1 \implies \mathbf{e}_2 = \frac{\mathbf{v}_2^{\perp}}{|\mathbf{v}_2^{\perp}|}.$$
4. 通过减去 $\mathbf{v}_i$ 沿 $\mathbf{e}_1, \mathbf{e}_2 \dots \mathbf{e}_{i-1}$ 方向的投影继续此过程。
   $$\mathbf{v}_i^{\perp} = \mathbf{v}_i - (\mathbf{v}_i \cdot \mathbf{e}_1)\mathbf{e}_1 - (\mathbf{v}_i \cdot \mathbf{e}_2)\mathbf{e}_2 \dots - (\mathbf{v}_i \cdot \mathbf{e}_{i-1})\mathbf{e}_{i-1} \implies \mathbf{e}_i = \frac{\mathbf{v}_i^{\perp}}{|\mathbf{v}_i^{\perp}|}. \qquad (5.31)$$

继续直到获得 $\mathbf{e}_n$。

两个向量的过程如下图5.15所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_286_0.png)

格拉姆-施密特过程以丹麦数学家 *约尔根·格拉姆* (1850–1916) 和德国数学家 *埃哈德·施密特* (1876–1959) 的名字命名，尽管该过程在拉普拉斯1812年的出版物中已被使用（格拉姆于1883年发表了他的结果）。关于格拉姆-施密特过程的历史和应用的有趣概述，请参见 [128]。

格拉姆-施密特过程可以应用于抽象向量空间中的向量。到目前为止，我们只讨论了向量空间 $\mathbb{R}^3$ 中的向量，其中点积以通常的方式定义。然而，在这个问题中，我们在向量空间 $\mathcal{P}_5$ 中工作，其中的“向量”是次数至多为5的多项式。两个多项式 $f$ 和 $g$ 之间的“点积”或*内积*也定义不同，是乘积 $fg$ 在 $[-1, 1]$ 上的积分。这个内积自然地给出了向量 $f$ 的“长度”或*范数*为

$$|f| = \langle f, f \rangle^{1/2} = \left( \int_{-1}^{1} [f(x)]^2 \, \mathrm{d}x \right)^{1/2}.$$

让我们按照格拉姆-施密特的步骤，给定多项式

$$\mathbf{v}_0 = 1, \quad \mathbf{v}_1 = x, \quad \mathbf{v}_2 = x^2, \quad \mathbf{v}_3 = x^3, \quad \mathbf{v}_4 = x^4, \quad \mathbf{v}_5 = x^5.$$

（注意 $\mathcal{P}_n$ 的维数是 $n + 1$。）我们重新标记了索引，使每个下标与多项式的次数匹配。

1. 归一化 $\mathbf{v}_0$ 得到
   $$\mathbf{e}_0 = \left( \int_{-1}^{1} \, \mathrm{d}x \right)^{-1/2} = \frac{1}{\sqrt{2}}.$$
2. $\mathbf{v}_1$ 平行于 $\mathbf{e}_0$ 的分量是
   $$\mathbf{v}_1^{\parallel} = \langle \mathbf{v}_1, \mathbf{e}_0 \rangle \mathbf{e}_0 = \left( \int_{-1}^{1} \frac{x}{\sqrt{2}} \right) \left( \frac{1}{\sqrt{2}} \right) = 0.$$
3. 减去投影，我们得到
   $$\mathbf{v}_1^{\perp} = \mathbf{v}_1 - 0 \implies \mathbf{e}_1 = x \left( \int_{-1}^{1} x^2 \, \mathrm{d}x \right)^{-1/2} = \sqrt{\frac{3}{2}} x.$$

### 5.10 格拉姆-施密特正交化过程与正交多项式

4.  继续该过程，我们得到标准正交基中的其余多项式：

$$\mathbf{e}_2 = \frac{1}{2} \sqrt{\frac{5}{2}} (3x^2 - 1),$$
$$\mathbf{e}_3 = \frac{1}{2} \sqrt{\frac{7}{2}} (5x^3 - 3x),$$
$$\mathbf{e}_4 = \frac{1}{8} \sqrt{\frac{9}{2}} (35x^4 - 30x^2 + 3),$$
$$\mathbf{e}_5 = \frac{1}{8} \sqrt{\frac{11}{2}} (63x^5 - 70x^3 + 15x).$$

注意，函数 $\mathbf{e}_i$ 是交替的奇函数和偶函数。
任何次数至多为 5 的多项式都可以写成这些多项式的线性组合。例如，取 $f(x) = x^3 + 1$，则容易证明

$$x^3 + 1 = \frac{2}{5} \sqrt{\frac{2}{7}} \mathbf{e}_3 + \frac{3}{5} \sqrt{\frac{2}{3}} \mathbf{e}_1 + \sqrt{2} \mathbf{e}_0.$$

#### 代码实现

在代码 `gramschmidt.ipynb` 中，我们使用 SymPy 来自动化格拉姆-施密特过程，打印出标准正交函数 $\{\mathbf{e}_i\}$，并将它们绘制在同一组坐标轴上，如图 5.16 所示。我们注意到 SymPy 计算出的 $\mathbf{e}_i$ 结果与我们的计算一致。该代码可以轻松扩展，以找到任意 $n$ 的 $\mathcal{P}_n$ 的标准正交基。
该代码也可以修改，以在具有不同内积的其他向量空间上执行格拉姆-施密特过程。参见练习 11。

> 讨论

- **勒让德多项式。** 在 $[-1, 1]$ 上次数至多为 $n$ 的多项式的基函数（假设内积为 (5.30)）被称为*勒让德多项式*，记为 $P_i(x)$（$i = 0, 1, 2, \dots n$）。与基函数 $\mathbf{e}_i$ 一样，它们满足正交条件
$$\int_{-1}^1 P_i(x)P_j(x) \, \mathrm{d}x = 0 \text{ if } i \neq j.$$
然而，勒让德多项式不满足单位长度要求，而是满足*标准化条件*
$$P_i(1) = 1,$$
对于所有不超过 $n$ 的整数 $i$（注意从图 5.16 的图中可以看出，标准正交函数 $\mathbf{e}_i$ 不满足此条件）。前 6 个勒让德多项式是

$$P_0 = 1, \quad P_1 = x, \quad P_2 = \frac{1}{2} (3x^2 - 1), \quad P_3 = \frac{1}{2} (5x^3 - 3x),$$
$$P_4 = \frac{1}{8} (35x^4 - 30x^2 + 3), \quad P_5 = \frac{1}{8} (63x^5 - 70x^3 + 15x).$$

在大学里，当你学习与球对称相关的物理问题时，你会遇到勒让德多项式。特别是，它们出现在*球谐函数* $Y_l^m(\theta, \phi)$ 中，这是定义在单位球上的函数的基函数。关于勒让德多项式和球谐函数在量子力学中如何出现的详细信息，请参见 [84]。

*阿德里安-马里·勒让德* (1752–1833) 是一位法国数学家，他对数学物理做出了重大贡献。似乎只有一幅他幸存的肖像，是一幅不讨喜的漫画$^7$。

- **正交多项式。** 勒让德多项式是数学中出现的许多经典*正交多项式*中的一族。这些多项式通常满足以下性质。
    - 它们关于某个内积是正交的。
    - 它们满足一个三项递推关系。例如，勒让德多项式满足
        $$(n + 1)P_{n+1}(x) = (2n + 1)xP_n - nP_{n-1}.$$
    - 它们满足一个二阶微分方程。例如，$P_n$ 满足勒让德微分方程
        $$(1 - x^2)P_n''(x) - 2xP_n'(x) + n(n + 1)P_n(x) = 0.$$
    - 它们满足一个 $n$ 次微分表达式，称为*罗德里格斯公式*。对于勒让德多项式，我们有
        $$P_n(x) = \frac{1}{2^n n!} \frac{\mathrm{d}^n}{\mathrm{d}x^n} \left(x^2 - 1\right)^n.$$
关于正交多项式及其性质的介绍，请参见 [41]。另见练习 11c，其中探讨了*埃尔米特多项式*。

### $\mathcal{P}_5$ 的标准正交基

![](img/3b19ef036102b26c72fe818c2c2f6c91_289_0.png)

```
e[0] = sqrt(2)/2
e[1] = sqrt(6)*x/2
e[2] = 3*sqrt(10)*(x**2 - 1/3)/4
e[3] = 5*sqrt(14)*(x**3 - 3*x/5)/4
e[4] = 105*sqrt(2)*(x**4 - 6*x**2/7 + 3/35)/16
e[5] = 63*sqrt(22)*(x**5 - 10*x**3/9 + 5*x/21)/16
```

图 5.16：使用格拉姆-施密特过程获得的 $\mathcal{P}_5$ 的标准正交基，以及由代码 gramschmidt.ipynb 生成的打印输出。

```
gramschmidt.ipynb (用于绘制图 5.10)
```

```
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt
%matplotlib

x = sp.Symbol('x')
v = sp.Matrix([[1,x,x**2,x**3,x**4,x**5]])
e = sp.zeros(1,len(v))

def Dot(f,g):
    return sp.integrate(f*g, (x,-1,1))

def norm(f):
    return sp.sqrt(Dot(f,f))

e[0] = v[0]/norm(v[0])
print(f'e[0] = {e[0]}')

xarray = np.linspace(-1,1,100)
yarray = e[0]*np.ones_like(xarray)
plt.plot(xarray,yarray)

for i in range(1,len(v)):
    vperp = v[i]
    for j in range(1,i+1):
        vperp -= Dot(v[i], e[j-1])*e[j-1]
    e[i] = vperp/norm(vperp)
    print(f'e[{i}] = {e[i]}')
    f = sp.lambdify(x,e[i])
    yarray = f(xarray)
    plt.plot(xarray,yarray)

plt.xlim((-1, 1))
plt.ylim((-2, 2))
plt.legend([r'$e_0$',r'$e_1$',r'$e_2$',
            r'$e_3$',r'$e_4$',r'$e_5$'],\n           ncol=len(v),loc='lower right')
plt.title(r'Orthonormal basis of $P_5$')
plt.grid('on')
plt.show()
```

给定的线性无关向量 $v_i$
初始化 $e_i$（将使用格拉姆-施密特过程计算）
定义内积 $\langle f, g \rangle$

定义范数 $|f|$

开始格拉姆-施密特：得到 $e_0$
显示结果

用于绘图的 $x$ 值
$v_0$（常数函数）
绘制它

计算剩余的 $e_i$
$v_i^\perp$
主要的格拉姆-施密特算法
公式 5.31

显示表达式
将 SymPy 表达式转换为 lambda 函数
$v_i$
绘制格拉姆-施密特的结果

在图中插入图例（LaTeX 格式）...
位于图的底部，水平样式

### 5.11 练习

1 *（可视化线性系统）* 使用代码 `planes.ipynb` 来帮助你回答这些问题。

a. 在代码中，当 $\alpha = -1$ 时，在 3 个平面的交点处添加一个点。
建议：要使用 Plotly 添加一个坐标为 $(1, 2, 3)$ 的单点，请使用
`dot = go.Scatter3d(x=[1],y=[2],z=[3])`

b. 探索线性系统

$$\begin{pmatrix} 2 & 1 & 1 \\ 0 & \alpha & 1 \\ \alpha & -2 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ 1 - \alpha \\ 3 + 2\alpha \end{pmatrix}$$

对于不同 $\alpha$ 值的解的数量。使用 Plotly 可视化结果并给出数学解释。
建议：首先解析地分析该系统，以找出关键的 $\alpha$ 值。在代码中，两个平面应随 $\alpha$ 滑块变化。

c. 我们在 §5.3 中看到了一个欠定方程组（它的未知数多于方程数）。另一方面，一个*超定*系统具有比未知数更多的方程。
在每种情况下，给出一个包含 4 个方程和 3 个未知数的系统的例子，使得

- 存在唯一解，
- 存在无穷多解，
- 无解。

在 Plotly 中将这些不同的场景可视化为 4 个平面。

2 *（计时线性求解器）* 使用代码 `solvetimes.ipynb` 作为这些问题的起点。

a. 矩阵 $A$ 的选择重要吗？尝试将随机矩阵更改为，例如，SciPy 的特殊矩阵之一，如 `toeplitz`、`circulant` 或 `hankel`，或 Numpy 的 `vander`（范德蒙德矩阵）。结论是否仍然成立？

b. 重复时间比较练习，但这次是在 SciPy 的 `solve` 和 SymPy 的 `linsolve` 之间进行。不要对矩阵大小 $n$ 报太大期望（除非你打算让代码运行并去看电影）。为什么它需要这么长时间？

c. 绘制图 5.5 的下半部分（克莱默法则的运行时间）。这可能需要一段时间。你真的不需要达到 $n = 1000$ 才能看清情况。为什么它需要这么长时间？

3 *（可视化线性变换）* 使用代码 `transformation.ipynb` 作为这些问题的起点。

d. 将代码中的矩阵 $M$ 替换为以下每个矩阵。
i) $\begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix}$, ii) $\begin{pmatrix} 2t & 0 \\ 0 & t \end{pmatrix}$ iii) $\begin{pmatrix} |t| \cos t & -|t| \sin t \\ |t| \sin t & |t| \cos t \end{pmatrix}$
预测这些变换代表什么。用代码验证你的答案。

e. 使用齐次坐标（参见公式 5.15），写出表示平移 $(x, y) \to (x + t, y)$ 的 $3 \times 3$ 矩阵。将其应用于代码中的单位正方形（其中 $t$ 可以使用滑块调整）。（不要忘记变换原点。）

4 *（维格纳半圆定律）*

a. 编写一个代码，生成一个大小为 $2000 \times 2000$ 的对称矩阵 $M$，其元素是 0 到 1 之间的随机数（参见 solvetimes.ipynb 了解初始化此类矩阵的方法）。
b. 使用 SciPy 找到 $M$ 的特征值。最大的特征值 $\lambda_{\max}$ 是多少？验证所有特征值都是实数（这是谱定理）。
c. 从特征值数组中移除 $\lambda_{\max}$。绘制该数组中特征值的直方图。
建议：使用 Matplotlib 的 hist 函数，例如，设置 50 个分箱。
你可能会惊讶地发现直方图（大致）是一个半圆。这种现象是随机矩阵理论中一个更一般定理的结果，称为维格纳半圆定律。

5 *（凯莱-哈密顿定理）* 设 $A = \begin{pmatrix} -1 & -1 & 1 & 2 \\ 2 & -1 & -1 & 1 \\ 1 & 2 & -1 & -1 \\ -1 & 1 & 2 & -1 \end{pmatrix}$。

使用 SymPy，证明其特征多项式为
$$\lambda^4 + 4\lambda^3 + 12\lambda^2 - 4\lambda - 13 = 0.$$
使用凯莱-哈密顿定理，将 $A^{-1}$ 表示为 $A$ 的三次多项式，并由此计算 $A^{-1}$。
验证你的答案是否与 SymPy 命令 A**-1 一致。

6 *（探索 eigshow 游戏）* 使用 eigshow.ipynb 来帮助你回答这些问题。

a. 在图上添加一个显示，当滑块移动时显示红色向量的长度。
建议：使用 ax.text。参见 §6.6 中的代码。
b. 写出一个矩阵 $A$，它将单位圆映射到椭圆 $x^2 + 16y^2 = 4$。
用代码验证你的答案。（有多个答案。）
c. （亏损矩阵）证明（手动）矩阵 $\begin{pmatrix} 1 & 1/2 \\ 0 & 1 \end{pmatrix}$ 有一个重数为 2 的特征值。找到它的特征向量。
在代码中使用此矩阵并玩向量对齐游戏。检查你看到的内容是否与你的计算一致。
找到红色椭圆的笛卡尔方程。

7 *（求解递推关系）* 使用矩阵对角化来求解 $a_n$ 关于 $n$ 的表达式，其中 $a_n$ 满足递推关系

$$a_{n+3} = -a_{n+2} + 4a_{n+1} + 4a_n, \quad a_0 = 2, \quad a_1 = 3, \quad a_2 = 11.$$

通过迭代计算各项，绘制序列 $(a_n)$ 直至 $n = 20$。验证你的第 $n$ 项表达式与迭代得到的值是否一致。
使用特征线法（参见 §5.7 中的讨论）再次求解该递推关系。可以使用 SymPy 来辅助繁琐的计算。

8 *(矩阵对角化)* 使用 `diagonalise.ipynb` 来帮助你回答以下问题。
考虑以下矩阵
$$A = \begin{pmatrix} 1 & -1/2 \\ -1/2 & 1 \end{pmatrix} \quad B = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \quad C = \begin{pmatrix} 1 & -1/2 \\ 1 & 1 \end{pmatrix} \quad M = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}.$$

a. 手动对矩阵 $A, B, C$ 进行对角化。使用以下命令在 SymPy 中验证你的答案：

```python
import sympy as sp
A = sp.Matrix([[1, -sp.S.Half], [-sp.S.Half,1]])
P, D = A.diagonalize()
```

解释为什么矩阵 $M$ 不可对角化。
b. 将每个矩阵输入代码，并将对角化过程描述为一系列 3 个变换。
尽可能精确。例如，如果变换是旋转，请计算旋转角度。
c. 对于矩阵 $C$，解释为什么代码生成的可视化结果不充分。
d. 对于矩阵 $M$，解释为什么即使矩阵不可对角化，代码仍然显示了一系列（奇怪的）变换。

9 *(奇异值分解)* 使用 `svd.ipynb` 作为以下问题的起点。

a. SVD 过程通过一个秩为 $N$ 的矩阵来近似一个 $m \times n$ 矩阵。在代码生成的压缩照片上方，设置照片标题以显示秩 $N$ 近似中保留数据的估计百分比。使用公式
$$\frac{N(m+n+1)}{mn} \times 100\%$$
如文中所讨论。
当 $N$ 足够大时，这个数字可能高于 $100\%$，这合理吗？

b. *(Marchenko-Pastur 分布)* 对一个 $2000 \times 5000$ 的矩阵 $A$ 进行 SVD，其元素是 0 到 1 之间的随机数（初始化此类矩阵的方法参见 `solvetimes.ipynb`）。
令 $s$ 为奇异值数组。从 $s$ 中移除最大的特征值（参见问题 4）。然后，将剩余奇异值的分布绘制为直方图。
尝试使用不同维度的（大）随机矩阵。注意分布的形状保持相似。这被称为 *Marchenko-Pastur 分布*。
这一观察对于从数据中过滤噪声非常重要（小奇异值与噪声相关）。

c. *(压缩彩色图像)* 存储彩色图像的一种方法是将每个像素与一个称为 RGB（红-绿-蓝）值的元组 $(r, g, b)$ 相关联。每个颜色值是一个 8 位无符号整数（`uint8`），范围从 0 到 255。让我们修改代码，使其对彩色图像执行 SVD。以下是在 PIL 中处理彩色图像的一些提示和有用命令。

- 将你的彩色图像（例如 `tree.jpg`）放在与代码相同的文件夹中（为了更流畅地滑动，使用较小的照片）。使用以下命令打开它

```python
A = Image.open('tree.jpg').convert('RGB')
```

- 使用命令 `Ar, Ag, Ab = A.split()` 获取表示每个通道的 3 个矩阵
- 对每个矩阵执行 SVD。我们将结果称为 `Imr`, `Img`, `Imb`。这些是浮点数数组，你可以使用命令 `Imr.dtype` 来验证。
- 使用命令 `Imr = Imr.astype('uint8')` 将结果转换回无符号整数数组。
- 使用 `R=Image.fromarray(Imr)` 将数组转换为 PIL 的 Image 类型。类似地，获取图像 G 和 B
- 最后，使用以下命令合并 3 个压缩图像

```python
Image.merge('RGB', (R, G, B))
```

对于左侧图表，在同一图表上绘制所有 3 个通道的奇异值。

10 *(秩-零化度定理)* 使用 `ranknullity.ipynb` 作为这些问题的起点。

a. 回忆问题中的矩阵 $B$ 和 $C$，即：

$$B = \begin{pmatrix} 1 & -1 & -1 \\ 0 & 0 & 1 \\ 0 & 0 & 1 \end{pmatrix} \quad C = \begin{pmatrix} 1 & -1 & -1 \\ 2 & -2 & -2 \\ 3 & -3 & -3 \end{pmatrix}.$$

直观地演示定理 5.7。换句话说，对于每个矩阵，绘制其行空间和核以演示正交性。

b. 修改代码以可视化 $3 \times 2$ 矩阵的秩-零化度定理，例如

$$\begin{pmatrix} 1 & 1 \\ 2 & -1 \\ 1 & 0 \end{pmatrix}.$$

生成一组类似于图 5.14 的图形。

c. 对 $2 \times 3$ 矩阵重复上述练习

$$\begin{pmatrix} 1 & 1 & 0 \\ 2 & -1 & 1 \end{pmatrix}.$$

11 (Gram-Schmidt 过程) 使用 gramschmidt.ipynb 来帮助你回答以下问题。

a. 从向量开始
$$\mathbf{v}_1 = (1\ 0\ 1\ 0)^T, \quad \mathbf{v}_2 = (1\ 2\ 0\ -1)^T,$$
添加两个向量 $\mathbf{v}_3$ 和 $\mathbf{v}_4$，使得集合 $\{\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3, \mathbf{v}_4\}$ 线性无关。
然后，使用 Gram-Schmidt 过程构造 $\mathbb{R}^4$ 的一个标准正交基 $\{\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3, \mathbf{e}_4\}$。
建议：你可以使用 SymPy 自己的 Gram-Schmidt 函数来检查你的答案。查阅 sympy.matrices.GramSchmidt。
因此，将向量 $(1\ 2\ 3\ 4)^T$ 表示为标准正交基 $\{\mathbf{e}_i\}$ 的线性组合。

b. 编写一个 Python 代码来自动化和可视化 $\mathbb{R}^3$ 中向量的 Gram-Schmidt 过程。特别是，给定一组 3 个向量 $\{\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3\}$，你的代码应该：
- 测试该集合是否线性无关。如果不是，使用 raise 命令抛出错误。
- 执行 Gram-Schmidt 过程并生成标准正交基 $\{\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3\}$。打印结果。
- 在同一组轴上绘制 $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ 和 $\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$，以可视化 Gram-Schmidt 前后的基。
建议：使用 SymPy 处理精确表达式，直到打印阶段。

c. (Hermite 多项式) 给定多项式
$$1, x, x^2, x^3, x^4, x^5.$$
使用 Gram-Schmidt 过程获得 $\mathcal{P}_5$ 的一个标准正交基，即定义在 $\mathbb{R}$ 上的次数至多为 5 的多项式向量空间，配备由
$$\langle f, g \rangle = \int_{-\infty}^{\infty} f(x)g(x) e^{-x^2} \, dx.$$
定义的内积。
使用 SymPy 显示标准正交多项式，并在同一组轴上绘制它们（以图 5.16 的风格）。
注意：如果多项式不受归一化约束，而是受 $x^n$ 最高次幂系数为 $2^n$ 的条件约束，则得到的多项式称为 Hermite 多项式，在物理学和概率论中有应用。参见 [157] 以获取综述。
建议：以下是如何在 SymPy 中计算 $\int_{-\infty}^{\infty} e^{-x^2} \, dx$。

```python
import sympy as sp
x = sp.Symbol('x')
sp.integrate(sp.exp(-x**2), (x, -sp.oo, sp.oo))
```

## 第六章

## 抽象代数与数论

![*穆罕默德·伊本·穆萨·花拉子米*（约781–850）纪念碑，这位波斯学者被许多人认为是代数之父。随着他的著作在12世纪的欧洲传播，他的拉丁化名字催生了 *算法* 一词（图片来源：[213]）。](img/3b19ef036102b26c72fe818c2c2f6c91_296_0.png)

图 6.1：*穆罕默德·伊本·穆萨·花拉子米*（约781–850）纪念碑，这位波斯学者被许多人认为是代数之父。随着他的著作在12世纪的欧洲传播，他的拉丁化名字催生了 *算法* 一词（图片来源：[213]）。

### 6.1 *抽象代数的基本概念*

*代数* 一词的含义与在学校中的用法大不相同。代数远不止是符号操作规则以及展开或分解 *x* 和 *y* 的表达式。在大学里，代数是一门纯数学学科，涉及 *群*、*环* 和 *域* 等抽象结构，以及它们的性质和它们之间的映射。抽象代数允许从鸟瞰视角将整数、矩阵、实数和复数视为特定类型的抽象结构（例如 ℝ 是一种域）。代数家经常将他们的学科描述为优雅而美丽。一个好的代数证明就像俳句一样简洁而精炼。

可视化抽象概念可能听起来有些矛盾——当然，典型的抽象代数教材包含的图形远少于，例如，向量微积分的书籍（[38]除外）。但某些可视化是可能的（并且有用的），在本章中，我们将尝试借助Python来可视化抽象代数的某些方面。我们将聚焦于群论，并生成可视化，以帮助我们理解群论中你将遇到的一些最重要的群。

以下是一些优秀的抽象代数入门书籍：[12, 19, 68, 70, 149]。学生指南[5]尤其可读性强。参考文献[81]是对抽象代数历史的有趣概述。

#### 群

群是抽象代数中众多结构类型之一。但它们之所以特殊，是因为尽管仅由以下4个性质定义，却蕴含着无限的数学丰富性。群不仅在数学中大量存在，也出现在其他科学领域，这得益于它们与*对称性*的紧密联系。例如，化学家使用群来描述分子和晶体的结构[111]。在物理学中，群对于研究基本力和基本粒子至关重要[106]。

一个*群*是一个集合 $G$ 连同一个二元运算 $*$，满足以下要求（称为群公理）。

- *（封闭性）* 对于所有 $a, b \in G$，$a * b \in G$。
- *（结合律）* 对于所有 $a, b, c \in G$，$(a * b) * c = a * (b * c)$。
- *（单位元存在性）* $\exists e \in G$ 使得对于所有 $a \in G$，$a * e = e * a = a$。我们称 $e$ 为 $G$ 的单位元。
- *（逆元存在性）* $\forall a \in G$，$\exists a^{-1} \in G$ 使得 $a * a^{-1} = a^{-1} * a = e$。我们称 $a^{-1}$ 为 $a$ 的逆元。

我们说“$(G, *)$ 是一个群”，或“$G$ 在 $*$ 下是一个群”，或者如果从上下文可以清楚二元运算是什么，就简单地说“$G$ 是一个群”。

例子：$G = \{-1, 1\}$ 在乘法下是一个群。封闭性可以快速验证。结合律源于实数乘法的结合律。单位元是1，每个元素都是其自身的逆元。

通常二元运算的符号不显示，*即* $ab$ 表示 $a * b$，$a^2$ 表示 $a * a$。注意，当运算是加法时，这种表示法可能会引起混淆。

以下是一些我们将在本章中需要的重要群论术语。

- **有限群** 元素个数有限的群。
- **群的阶** 群中元素的个数。$G$ 的阶记为 $|G|$。
- **元素的阶** 设 $g \in G$。$g$ 的阶是使得 $g^n = e$ 的最小自然数 $n \in \mathbb{N}$。

例子：$G = \{-1, 1\}$ 在乘法下是一个有2个元素的有限群，所以 $|G| = 2$。单位元的阶（总是）为1。$-1$ 的阶是2，因为 $(-1)^2 = 1$。

在§6.3-6.6中，我们将探索重要的群，包括循环群 $C_n$、二面体群 $D_n$、对称群 $S_n$、交错群 $A_n$ 和四元数群 $Q$。

#### Python中的群论

与其他专业的代数软件包相比，SymPy的群论功能有限¹，尽管我们只需要有限数量的群论函数。特别是，我们将只使用SymPy来用*置换*表示群元素。我们将在§6.5中正式介绍置换，并学习如何在SymPy中使用它们。

鼓励你探索以下更专注于代数计算的免费专业计算机软件包。

- Magma
  http://magma.maths.usyd.edu.au/magma/
- GAP（群、算法、编程）。
  https://www.gap-system.org
- Sage
  https://www.sagemath.org

### 6.2 数论的基本概念

*数论*，从最广泛的意义上说，是研究整数的学科。一方面，它可以被视为抽象代数的一个子集（例如，ℤ在加法下可以被视为一个群）。然而，数论的技术也涉及其他数学领域的方面，如组合数学、分析和微积分，因此数论是一个丰富的领域，通常被视为一门独立的学科。

数论内部有几个分支，本章将涉及其中两个。首先，*初等数论*向学生介绍数论的基本概念（例如，最大公约数、整除性、模运算）和工具（例如，欧几里得算法、中国剩余定理、二次互反律）。

关于初等数论有许多优秀的书籍，包括[35, 57, 105]。另一方面，*解析数论*使用分析（实分析、复分析和数值分析）技术来理解整数，特别是素数。解析数论通常在本科高年级引入，但对于本科低年级学生来说，了解积分和幂级数等概念如何帮助我们理解素数是有用的。最令人兴奋的是，在本章中，我们将讨论*素数定理*和*Riemann zeta函数*，并且只假设具备高中微积分和复数的基本知识。

对于那些想要更深入探索的人，[11, 167]是解析数论方面特别好的书籍。

以下是一些我们将在本章中需要的基本数论术语。

- **除数** 整数 *N* 的一个除数 *d*（也称为因子）是一个正整数，使得 *N/d* 是一个整数。
  在这种情况下，我们说“*N* 能被 *d* 整除”或“*d* 整除 *N*”，并写作 *d* | *N*。如果 *d* 不整除 *N*，我们写作 *d* ∤ *N*。
  例子：2 | 4 但 2 ∤ 5
- **最大公约数** 两个整数 *a*、*b* 的最大公约数，记为 gcd(*a*, *b*)，是最大的整数 *d*，使得 *d* | *a* 且 *d* | *b*。这可以扩展到超过2个整数。

¹ https://docs.sympy.org/latest/modules/combinatorics/named_groups.html

例子：gcd(2, 4) = gcd(2, 4, 6) = 2。

- **素数** 素数是只能被1和自身整除的正整数。最小的素数是2。
- 大于2且不是素数的正数称为**合数**。
- **互质** 如果两个整数除了1之外没有其他公因数，则它们是互质的（或互素的）。等价地，$a$ 和 $b$ 互质当且仅当 $\gcd(a, b) = 1$。
- 一组3个整数 $\{a, b, c\}$ 如果 $\gcd(a, b, c) = 1$，则被称为*（整体）互质*。
- 一组3个整数 $\{a, b, c\}$ 如果 $\gcd(a, b) = \gcd(b, c) = \gcd(a, c) = 1$，则被称为*两两互质*。
- 整体互质和两两互质可以扩展到更多整数。
- 例子：2, 3 互质。4, 5, 6 互质，但不是两两互质，因为 $\gcd(4, 6) = 2$。

我们还需要数论中的一个基本结果。

> **定理 6.1** *（算术基本定理）* 每个整数 $N \ge 2$ 都可以写成素数幂的乘积：
> $$N = p_1^{k_1} p_2^{k_2} \cdots p_m^{k_m}$$
> 其中 $k_i \in \mathbb{N}$。这个素因数分解在素数 $p_i$ 的顺序上是唯一的。

例子：$223344 = 2^4 \cdot 3^3 \cdot 11 \cdot 47$。

#### 模运算

模运算将研究所有整数的任务简化为研究一个有限整数集的更简单任务。模运算实际上是你已经熟悉的东西：12小时制时钟在“模12”下运行，*即* 13点 = 1点。我们写作 $13 \equiv 1 \pmod{12}$。余数在模运算中起着关键作用。初等数论的大部分内容是关于在模世界中研究整数，从而揭示关于整数的深刻而美丽的结果，其中一些将在§6.7-6.9中探讨。

设 $a, b \in \mathbb{Z}$ 且 $n \in \mathbb{N}$。我们说“$a$ 模 $n$ 同余于 $b$”当且仅当 $(a - b)$ 能被 $n$ 整除。用符号表示，我们写作
$$a \equiv b \pmod{n}.$$
（有些书使用符号 $\equiv$ 代替 $=$。）上述称为*同余式*而非方程。

以下定理表明，许多通常的算术规则在模 $n$ 下仍然成立。

> **定理 6.2** *（模运算规则）* 设 $n \in \mathbb{N}$ 且 $a, b, c, d \in \mathbb{Z}$。以下性质成立。

- *（两边加乘）* $a \equiv b \pmod{n} \implies a + c \equiv b + c \pmod{n}$ 且 $ac \equiv bc \pmod{n}$。
- *（同余式加乘）* $a \equiv b \pmod{n}$ 且 $c \equiv d \pmod{n} \implies a + c \equiv b + d \pmod{n}$ 且 $ac \equiv bd \pmod{n}$。
- *（两边取幂）* $a \equiv b \pmod{n} \implies a^k \equiv b^k \pmod{n}$ 对于所有 $k \in \mathbb{N}$。
- *（消去律）* $ka \equiv kb \pmod{n}$ 且 $\gcd(k, n) = 1 \implies a \equiv b \pmod{n}$。

解释消去律性质的另一种方式是使用以下概念：给定一个整数 $k \in \mathbb{N}$，其*乘法逆元*（模 $n$）是一个整数 $k^{-1}$，满足 $k^{-1}k = 1$。

将同余式 $ka = kb \pmod{n}$ 两边乘以 $k^{-1}$，可得 $a = b \pmod{n}$。

$k$ 的乘法逆元存在当且仅当 $\gcd(k, n) = 1$（我们将在 §6.7 中解释原因）。

示例：

- $3 = 0 \pmod{3} \implies 4 = 1 \pmod{3}$（两边加 1），且 $6 = 0 \pmod{3}$（两边乘以 2）。
- $4 = 1 \pmod{3}$ 且 $2 = -1 \pmod{3} \implies 6 = 0 \pmod{3}$（两个同余式相加）且 $8 = -1 \pmod{3}$（两个同余式相乘）。
- $2 = -1 \pmod{3} \implies 4 = 1 \pmod{3}$（两边平方）
- $8 = 2 \pmod{3}$ 且 $\gcd(2, 3) = 1 \implies 4 = 1 \pmod{3}$（消去因子 2）。另一方面，$6 = 3 \pmod{3}$，但不能从两边消去因子 3，因为 $\gcd(3, 3) \neq 1$。
- 不使用消去律，注意 $2 \cdot 2 = 1 \pmod{3}$，因此乘法逆元 $2^{-1} = 2$。将同余式 $8 = 2 \pmod{3}$ 两边乘以 $2^{-1}$，可得 $4 = 1 \pmod{3}$。

#### 生成素数

在我们探索数论的过程中，生成一个不超过给定整数 $N$ 的素数列表至关重要。一种古老的方法是*埃拉托斯特尼筛法*，我们现在来讨论它。

**埃拉托斯特尼筛法** *以下算法生成一个不超过给定整数 $N$ 的素数列表*

1. *写下从 2 到 $N$（含）的所有整数列表*
2. *保留列表中的最小数（2）。然后划掉该数的所有倍数。*
3. *保留列表中的下一个最小数（3）。然后划掉该数的所有倍数。*
4. *重复，直到列表中的最小数都 $\leq \sqrt{N}$*
5. *列表中未被划掉的数字就是所有不超过 $N$ 的素数*

该方法以*埃拉托斯特尼*（约公元前 276–194 年）命名，他是一位希腊全才学者，在数学、天文学、地理学、戏剧和文学方面都做出了重要贡献。

让我们看看筛法的实际操作。假设我们想要一个不超过 50 的素数列表。

从 2 到 50 的整数列表开始。首先我们保留 2 并划掉它的所有倍数。

2 3 ~~4~~ 5 ~~6~~ 7 ~~8~~ 9 ~~10~~
11 ~~12~~ 13 ~~14~~ 15 ~~16~~ 17 ~~18~~ 19 ~~20~~
21 ~~22~~ 23 ~~24~~ 25 ~~26~~ 27 ~~28~~ 29 ~~30~~
31 ~~32~~ 33 ~~34~~ 35 ~~36~~ 37 ~~38~~ 39 ~~40~~
41 ~~42~~ 43 ~~44~~ 45 ~~46~~ 47 ~~48~~ 49 ~~50~~

接下来我们保留 3 并划掉它的所有倍数。

2 3 4 5 6 7 8 9 10
11 12 13 14 15 16 17 18 19 20
21 22 23 24 25 26 27 28 29 30
31 32 33 34 35 36 37 38 39 40
41 42 43 44 45 46 47 48 49 50

接下来我们保留 5 并划掉它的所有倍数。

2 3 4 5 6 7 8 9 10
11 12 13 14 15 16 17 18 19 20
21 22 23 24 25 26 27 28 29 30
31 32 33 34 35 36 37 38 39 40
41 42 43 44 45 46 47 48 49 50

接下来我们保留 7 并划掉它的所有倍数。这是最后一步，因为 $\sqrt{50} \approx 7.07$。所有未被划掉的数字都是素数（我们将这些数字圈起来），筛法完成。

2 3 4 5 6 7 8 9 10
11 12 13 14 15 16 17 18 19 20
21 22 23 24 25 26 27 28 29 30
31 32 33 34 35 36 37 38 39 40
41 42 43 44 45 46 47 48 49 50

我们可以在达到 $\sqrt{N}$ 后停止筛法的原因如下。如果此时列表中还有一个合数 $K > \sqrt{N}$，那么令 $K = ab$，我们注意到 $a$ 和 $b$ 都必须大于 $\sqrt{N}$（否则 $K$ 会被筛掉）。但这使得 $ab > \sqrt{N} \cdot \sqrt{N} = N$，这与列表中最大的数是 $N$ 相矛盾。

#### Python 中的数论

| 模运算 | |
| :--- | :--- |
| 100 (mod 11)<br>输出 = 1 | 100 % 11 |
| $2^5$ (mod 11)<br>输出 = 10 | pow(2, 5, 11) |
| $2^{-1}$ (mod 11)（乘法逆元）<br>输出 = 6 | pow(2, -1, 11) |
| **使用 SymPy 生成素数** | |
| 所有素数 $p < 19$ 的列表<br>输出 = [2, 3, 5, 7, 11, 13, 17] | from sympy import sieve, prime<br>list(sieve.primerange(19)) |
| 素数 $6 \le p < 23$ 的列表<br>输出 = [7, 11, 13, 17, 19] | list(sieve.primerange(6, 23)) |
| 前 9 个素数的列表<br>输出 = [2, 3, 5, 7, 11, 13, 17, 19, 23] | list(sieve.primerange(prime(9) + 1)) |

SymPy 还附带了许多对数论有用的函数²。更高级的函数将在文中介绍。
Magma、GAP 和 Sage 也有比 SymPy 更全面的数论库，鼓励你探索它们。

### 6.3 群 I – 循环群

> 为以下每个群生成凯莱表。
a) (ℤ₁₀, +)（模 10 加法下的整数）
b) (ℤ₁₁, ×)（与 11 互质的整数在模 11 乘法下的群）
这些群是 i) 阿贝尔群吗？ ii) 循环群吗？ iii) 同构吗？

群 (ℤ₁₀, +) 由整数 {0, 1, 2, 3... , 9} 在模 10 加法下组成，这简单地给出了结果的最后一位数字。很容易验证所有群公理都得到满足，其中 0 是单位元。我们可以将二元运算 *a + b* 的结果制表，称为*凯莱表*（以我们在第 5 章遇到的 Arthur Cayley 命名）。以下简短代码在 Python 中生成所需的表格。

```
n=10
for row in range(0, n):
    print(*f"{(row + col)%n :3}" for col in range(0, n))
```

关键语法是 `%` 运算符，它对结果应用模 *n*。更精确地说，`a%b` 给出 *a* 除以 *b* 的余数。它也适用于非整数。
数字 3 调整每列的宽度，运算符 `*` 解包每行生成的数字以便打印。此代码的输出如下图左侧所示。

0 1 2 3 4 5 6 7 8 9
1 2 3 4 5 6 7 8 9 0
2 3 4 5 6 7 8 9 0 1
3 4 5 6 7 8 9 0 1 2
4 5 6 7 8 9 0 1 2 3
5 6 7 8 9 0 1 2 3 4
6 7 8 9 0 1 2 3 4 5
7 8 9 0 1 2 3 4 5 6
8 9 0 1 2 3 4 5 6 7
9 0 1 2 3 4 5 6 7 8

+ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
1 | 1+1 | 1+2 | 1+3 | 1+4 | 1+5 | 1+6 | 1+7 | 1+8 | 1+9
2 | 2+1 | 2+2 | 2+3 | 2+4 | 2+5 | 2+6 | 2+7 | 2+8 | 2+9
3 | 3+1 | 3+2 | 3+3 | 3+4 | 3+5 | 3+6 | 3+7 | 3+8 | 3+9
4 | 4+1 | 4+2 | 4+3 | 4+4 | 4+5 | 4+6 | 4+7 | 4+8 | 4+9
5 | 5+1 | 5+2 | 5+3 | 5+4 | 5+5 | 5+6 | 5+7 | 5+8 | 5+9
6 | 6+1 | 6+2 | 6+3 | 6+4 | 6+5 | 6+6 | 6+7 | 6+8 | 6+9
7 | 7+1 | 7+2 | 7+3 | 7+4 | 7+5 | 7+6 | 7+7 | 7+8 | 7+9
8 | 8+1 | 8+2 | 8+3 | 8+4 | 8+5 | 8+6 | 8+7 | 8+8 | 8+9
9 | 9+1 | 9+2 | 9+3 | 9+4 | 9+5 | 9+6 | 9+7 | 9+8 | 9+9

表格的解释如右图所示。令 *aᵢⱼ* 为第 *i* 行第 *j* 列的条目。凯莱表显示了结果 *aᵢ₁ + a₁ⱼ = aᵢⱼ*。顺序很重要。这里我们省略了平凡的结果 0 + *a* = *a*（这只是群公理）。
同一表格的更复杂版本如图 6.2（右下）所示，其中数字用颜色编码。代码 `cayley.ipynb` 生成此图。

相同的代码可用于生成群 $(\mathbb{Z}_{11}^*, \times)$ 的凯莱表。这里的星号表示我们只关心与 11 互质的 $\mathbb{Z}_{11}$ 的元素。如果 $p$ 是素数，那么

$$\mathbb{Z}_p^* = \{1, 2, 3, \dots, p-1\}$$

![](img/3b19ef036102b26c72fe818c2c2f6c91_303_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_303_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_303_2.png)

图 6.2：$(\mathbb{Z}_{11}^*, \times)$ 的凯莱表（上）和重新排序的表（左下）。对角线结构表明该群是循环群，并且与群 $(\mathbb{Z}_{10}, +)$ 同构（右下）。将右下表中的每个元素作为 2 的幂（模 11）得到左下表。

#### 阿贝尔群

如果对于所有 $a, b \in G$，$a \cdot b = b \cdot a$，则群 $(G, \cdot)$ 被称为*阿贝尔群*。这意味着阿贝尔群的凯莱表将沿从左上到右下的对角线对称（即与对称矩阵相同的对称性）。当然，我们知道整数加法和乘法都是交换的，因此 $(\mathbb{Z}_{10}, +)$ 和 $(\mathbb{Z}_{11}^*, \times)$ 都是阿贝尔群。我们也可以从图 6.2 中所有表格的对称性看出这一点。

“阿贝尔”一词来自 *Niels Henrik Abel*（1802–1829）的姓氏。Abel 是一位挪威数学家，尽管年仅 27 岁就死于肺结核，但他在分析和代数方面做出了深远贡献，特别是在证明一般五次多项式方程不能用代数方法求解方面。

#### 循环群

如果存在一个元素 $g \in G$，使得 $G$ 的每个元素都具有 $g^n$ 的形式（其中 $n \in \mathbb{Z}$），则群 $(G, \cdot)$ 被称为*循环群*。$g$ 被称为群 $G$ 的生成元，我们写作 $G = \langle g \rangle$。

群 $(\mathbb{Z}_{10}, +)$ 是循环群，因为每个整数 $n \in \mathbb{Z}_{10}$ 都可以表示为 $1+1+\cdots+1$（$n$ 次）。因此，1 生成该群。

事实上，对于所有 $N \in \mathbb{N}$，$(\mathbb{Z}_N, +)$ 是一个以 1 为生成元的循环群。群 $(\mathbb{Z}_N, +)$ 的凯莱表将具有与 $(\mathbb{Z}_{10}, +)$ 相同的对角线条纹结构，如图 6.2 所示。

群 $(\mathbb{Z}_{11}^*, \times)$ 的表（上图）似乎没有相同的对角线结构，但如果我们重新排序 $\mathbb{Z}_{11}^*$ 的元素为 $(1, 2, 4, 8, 5, 10, 9, 7, 3, 6)$，对角线条纹就出现了（图中的左下表）。这个群可能是循环群吗？

确实是。重新排序的元素只是序列

$(2^n \pmod{11})$

对于 $n = 0, 1, 2, \ldots, 9$。你应该验证这一点。这意味着 $\mathbb{Z}_{11}^*$ 中的所有元素都可以表示为 $2^n$。两个元素相乘得到 $2^n 2^m = 2^{n+m}$。指数的加法解释了为什么会出现与 $\mathbb{Z}_{10}$ 相同的对角线结构。事实上，如果我们对 $\mathbb{Z}_{10}$ 表中的每个元素取 2 的幂，我们就得到了 $\mathbb{Z}_{11}^*$ 的重新排序表。因此，后者是一个由 2 生成的循环群。

#### 群同构

令 $G = (\mathbb{Z}_{10}, +)$ 和 $H = (\mathbb{Z}_{11}^*, \times)$。我们看到，当 $G$ 的元素通过函数 $\phi : G \to H$（其中 $\phi(g) = 2^g \pmod{11}$）“重新标记”时，它们具有相同的凯莱表。让我们明确地列出这个重新标记函数。

| $g \in G$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $\phi(g) \in H$ | 1 | 2 | 4 | 8 | 5 | 10 | 9 | 7 | 3 | 6 |

重标记函数 $\phi$ 具有以下特殊性质。

- **$\phi$ 是一个同态**
  设 $(G, \cdot)$ 和 $(H, *)$ 是两个群。一个函数 $\phi : G \to H$ 被称为 *同态*，如果
  $$\phi(g_1 \cdot g_2) = \phi(g_1) * \phi(g_2).$$
  在我们的例子中，设 $g_1, g_2 \in (\mathbb{Z}_{10}, +)$。我们观察到
  $$\begin{aligned} \phi(g_1 + g_2) &= 2^{g_1+g_2} \pmod{11} \\ &= 2^{g_1} \times 2^{g_2} \pmod{11} \\ &= \phi(g_1) \times \phi(g_2). \end{aligned}$$
  因此，重标记函数 $\phi$ 是一个同态。

- **$\phi$ 是单射**
  一个函数 $\phi : G \to H$ 被称为 *单射*（或 *一对一*），如果
  $$\phi(g_1) = \phi(g_2) \implies g_1 = g_2.$$
  等价地，上述命题的逆否命题是：如果 $g_1 \neq g_2$，那么 $\phi(g_1) \neq \phi(g_2)$。
  换句话说，如果 $\phi$ 是单射，那么 $G$ 中不同的元素被映射到 $H$ 中不同的元素。
  从对应表中可以很容易地验证，重标记函数 $\phi$ 满足此性质。

- **$\phi$ 是满射**
  一个函数 $\phi : G \to H$ 被称为 *满射*（或 *映上*），如果对于所有 $h \in H$，存在 $g \in G$ 使得 $h = \phi(g)$。
  换句话说，$H$ 中的每个元素都是 $G$ 中某个元素的像。同样，从对应表中可以很容易地验证这一点。

一个既是单射又是满射的函数被称为 *双射*。
如果存在一个双射同态 $\phi : G \to H$，则两个群 $(G, \cdot)$ 和 $(H, *)$ 被称为 *同构*。如果成立，我们写作 $(G, \cdot) \cong (H, *)$，或简写为 $G \cong H$。
我们已经证明了 $(\mathbb{Z}_{10}, +)$ 与 $(\mathbb{Z}_{11}^*, \times)$ 同构。顾名思义，两个同构的群具有相同的结构。它们具有相同数量的元素，并且当通过同态 $\phi$ 重新标记时，它们的凯莱表是相同的。
这里有一个更一般的结果，你可能已经自己推测出来了。

**猜想：** 如果 $p$ 是素数，那么 $(\mathbb{Z}_p^*, \times) \cong (\mathbb{Z}_{p-1}, +)$。

我们已经证明了 $p = 11$ 时的同构。图 6.3 展示了 $p = 79$ 时这种同构的一个更引人注目的可视化。你将在练习 3 中被要求生成这些图。思考一下如何使用 Python 来找到循环群 $\mathbb{Z}_{79}$ 的一个生成元。

### 6.3 群 I – 循环群

![](img/3b19ef036102b26c72fe818c2c2f6c91_306_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_306_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_306_2.png)

图 6.3：*左上*：$(\mathbb{Z}_{79}^*, \times)$ 的凯莱表。*右上*：显示循环结构的重排序表。*下方*：$(\mathbb{Z}_{78}, +)$ 的凯莱表。

#### 讨论

- **关于循环群的更多信息。** 以下是关于循环群的一些有趣结果。证明可以在大多数群论入门教材中找到。
    - 所有循环群都是阿贝尔群。
    - 任何两个阶为 $n$（即包含 $n$ 个元素）的循环群都是同构的。我们使用符号 $C_n$ 表示一个通用的阶为 $n$ 的循环群。
    - 设 $n \in \mathbb{N}$。群 $(\mathbb{Z}_n^*, \times)$ 是循环群当且仅当 $n = 1, 2, 4, p^k$ 或 $2p^k$，其中 $p > 2$ 是素数且 $k \in \mathbb{N}$。
    - 设 $n \in \mathbb{N}$。循环群 $(\mathbb{Z}_n, +)$ 有 $\phi(n)$ 个生成元，其中 $\phi$ 是 *欧拉函数*，它计算与 $n$ 互质的正整数的个数。

练习 2 探讨了如何使用 Python 来找到循环群的生成元。

- **循环群作为旋转和单位根。** 由 $a$ 生成的阶为 $n$ 的循环群可以写成
$$C_n = \{e, a, a^2, a^3, \dots, a^{n-1}\},$$
其中 $a^n = e$（单位元）。可以将 $a$ 视为二维平面上绕中心旋转 $2\pi/n$ 角度（记为 $R_{2\pi/n}$），这样 $a^n$ 就对应于一个完整的 $2\pi$ 旋转，这当然是恒等变换。我们可以写作 $C_n \cong \langle R_{2\pi/n} \rangle$。二元运算是旋转的复合。
我们也可以使用单位根（即 $z^n = 1$ 的复数解）来表示同一个循环群。我们写作 $C_n \cong \langle e^{2\pi i/n} \rangle$。这里的二元运算是复数的乘法。

```python
# cayley.ipynb (for plotting fig. 6.2)

import numpy as np
import matplotlib.pyplot as plt

N = np.arange(0,10)
Nmod = 10
labels = True

f = lambda i, j : (i+j) % Nmod

array=np.fromfunction(lambda i,j:f(N[i],N[j]), (len(N),len(N)), dtype=int)

plt.imshow(array, cmap='hsv', vmin = N[0], vmax = len(N))

if labels:
    for ind, X in np.ndenumerate(array):
        plt.text(s = str(X),
                 x = ind[1], y = ind[0],
                 va='center', ha='center')

plt.title(r'($\mathbb{Z}_{10}, +)$')
plt.axis('off')
plt.show()
```

### 6.4 群 II – 二面体群

> 考虑一个正六边形。设 $r$ 是绕其中心逆时针旋转角度 $\pi/3$ 的变换。设 $s$ 是关于一条固定对称轴的反射。证明 $r$ 和 $s$ 构成一个群（称之为 $D_6$）。
$D_6$ 的子群是什么？

让我们将六边形的顶点编号为 1 到 6，并如下图所示给六边形的扇区着色。

从左上角的六边形开始，该图显示了一系列变换，包括旋转 $r$ 和关于通过其中心的水平线的反射 $s$，我们将这条水平线作为固定的对称轴。$D_6$ 的元素，称为 *6阶二面体群*，是 $r$ 和 $s$ 的复合变换，加上恒等变换 $e$（什么都不做）。群的二元运算是变换的复合。

![](img/3b19ef036102b26c72fe818c2c2f6c91_308_0.png)

这些变换显然满足

$$r^6 = s^2 = e.$$

图中的序列还表明

$$srsr = e \implies sr = (sr)^{-1} = r^{-1}s^{-1} = r^5s.$$

因此，利用 (6.1) 和 (6.2)，$r$ 和 $s$ 的任何组合都可以表示为 $r^i s^j$（或等价地 $s^j r^i$）的形式，其中 $i = 0, 1, 2, 3, 4, 5$ 且 $j = 0, 1$。这意味着 $D_6$ 有 12 个元素（*即* 它的阶为 12）。请注意，有些作者将这个群记为 $D_{12}$。

$D_6$ 的凯莱表如表 6.1 所示。记住顺序：要计算 $a \times b$，从最左列查找 $a$，从最顶行查找 $b$。（我们将在下一节讨论如何在 Python 中生成这个凯莱表。）

| | $e$ | $r$ | $r^2$ | $r^3$ | $r^4$ | $r^5$ | $s$ | $rs$ | $r^2s$ | $r^3s$ | $r^4s$ | $r^5s$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $e$ | $e$ | $r$ | $r^2$ | $r^3$ | $r^4$ | $r^5$ | $s$ | $rs$ | $r^2s$ | $r^3s$ | $r^4s$ | $r^5s$ |
| $r$ | $r$ | $r^2$ | $r^3$ | $r^4$ | $r^5$ | $e$ | $rs$ | $r^2s$ | $r^3s$ | $r^4s$ | $r^5s$ | $s$ |
| $r^2$ | $r^2$ | $r^3$ | $r^4$ | $r^5$ | $e$ | $r$ | $r^2s$ | $r^3s$ | $r^4s$ | $r^5s$ | $s$ | $rs$ |
| $r^3$ | $r^3$ | $r^4$ | $r^5$ | $e$ | $r$ | $r^2$ | $r^3s$ | $r^4s$ | $r^5s$ | $s$ | $rs$ | $r^2s$ |
| $r^4$ | $r^4$ | $r^5$ | $e$ | $r$ | $r^2$ | $r^3$ | $r^4s$ | $r^5s$ | $s$ | $rs$ | $r^2s$ | $r^3s$ |
| $r^5$ | $r^5$ | $e$ | $r$ | $r^2$ | $r^3$ | $r^4$ | $r^5s$ | $s$ | $rs$ | $r^2s$ | $r^3s$ | $r^4s$ |
| $s$ | $s$ | $r^5s$ | $r^4s$ | $r^3s$ | $r^2s$ | $rs$ | $e$ | $r^5$ | $r^4$ | $r^3$ | $r^2$ | $r$ |
| $rs$ | $rs$ | $s$ | $r^5s$ | $r^4s$ | $r^3s$ | $r^2s$ | $r$ | $e$ | $r^5$ | $r^4$ | $r^3$ | $r^2$ |
| $r^2s$ | $r^2s$ | $rs$ | $s$ | $r^5s$ | $r^4s$ | $r^3s$ | $r^2$ | $r$ | $e$ | $r^5$ | $r^4$ | $r^3$ |
| $r^3s$ | $r^3s$ | $r^2s$ | $rs$ | $s$ | $r^5s$ | $r^4s$ | $r^3$ | $r^2$ | $r$ | $e$ | $r^5$ | $r^4$ |
| $r^4s$ | $r^4s$ | $r^3s$ | $r^2s$ | $rs$ | $s$ | $r^5s$ | $r^4$ | $r^3$ | $r^2$ | $r$ | $e$ | $r^5$ |
| $r^5s$ | $r^5s$ | $r^4s$ | $r^3s$ | $r^2s$ | $rs$ | $s$ | $r^5$ | $r^4$ | $r^3$ | $r^2$ | $r$ | $e$ |

表 6.1：群 $D_6$ 的凯莱表。

如你所见，当群变大时，从凯莱表理解其结构可能令人望而生畏。有一种更简洁且视觉上更清晰的方式来表示这个群。

#### 凯莱图

图 6.4 展示了群 $D_6$ 的 *凯莱图*。本质上，该图是一对大型同心六边形回路，以蛛网状连接。顶点显示了正六边形的可能配置。边是变换 $r$ 和 $s$。每个蓝色箭头代表旋转 $r$，而（双头）红色箭头代表反射 $s$。

凯莱图为我们提供了一种更几何化的方式来理解该群。例如，我们观察到：

- 恒等式 $r^6 = e$ 可以从围绕内（或外）六边形的闭合回路中看出。
- 恒等式 $s^2 = e$ 可以从在任何双头红色箭头上正向和反向遍历中看出。
- 恒等式 $srsr = e$ 可以从外六边形和内六边形之间形成的任何 4 边回路中看出。
- 逆着蓝色箭头意味着应用 $r^{-1}$（或等价地 $r^5$）。

因此，凯莱表中的每个条目都对应于凯莱图上的一条路径。

#### 编码技术

如图6.4所示的复杂图表，其主要组成部分是经过特定变换的六边形。这里我们讨论用于生成这些六边形的编码技术。

如果我们将六边形的中心置于$x$-$y$平面的原点，那么$D_6$中的变换可以用以下$2 \times 2$矩阵表示（参见§5.5）。

$$r = \begin{pmatrix} \cos \frac{\pi}{3} & -\sin \frac{\pi}{3} \\ \sin \frac{\pi}{3} & \cos \frac{\pi}{3} \end{pmatrix}, \quad s = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \quad e = I.$$

一旦$D_6$的元素被表示为矩阵，我们就可以轻松地对它们进行编码，并将它们乘到正六边形的顶点上。这正是代码`dihedral.ipynb`所做的，用于可视化给定变换对六边形的影响。

代码中的一些要点：

- 尽管我们只需要二维数组，但我们使用三维数组，因为$z$坐标可以用来存储每个顶点的标签。这使我们能够在六边形旋转和翻转时跟踪其方向。
- 我们使用Matplotlib的`fill`函数来创建彩色的三角形片段。
- 你只需更改标注为`*** Specify the transformation here`的那行代码，就能看到$r^i s^j$对六边形的影响。在代码中，`rot` $= r$，`ref` $= s$。
- 同样的代码只需更改$n$的值，就可以用于研究任何$n$边形的对称性。（参见练习4。）

```
dihedral.ipynb (用于绘制图6.4中的每个六边形)

import numpy as np
import matplotlib.pyplot as plt
%matplotlib

# Specify n (number of sides of n-gon)
n = 6
# Rotation angle θ
theta = 2*np.pi/n
C, S = np.cos(theta), np.sin(theta)

# 2D rotation matrix. Use z coord to store label
rot = np.array([[C,-S,0],[S, C,0],[0,0,1]])
# Reflection matrix (about the x-axis)
ref = np.array([[1, 0,0],[0,-1,0],[0,0,1]])
# For changing the z-coord (label)
k = np.array([0,0,1])
# Specify one vertex at (1, 0). Label it '1'
V = np.array([1,0,1])
U = V

# Find the remaining vertices
# Next vertex = rotate previous vertex & adjust label. Then, append the coords+label of each new vertex found
for i in range(n-1):
    U = rot@U + k
    V = np.vstack((V, U))

# Complete the circuit
V = np.vstack((V,np.array([1,0,1]))).T

# *** Specify the transformation here
# (For example, this applies r³ to the n-gon)
V = np.linalg.matrix_power(rot,3)@V

# Separate out the x, y, z coords of the transformed n-gon
# (remember that z is just the label)
poly_x = V[0,:]
poly_y = V[1,:]
poly_z = V[2,:]

# Outline the n-gon with black line
plt.plot(poly_x, poly_y, 'ko-')

# Add labels to the vertices
# Place the label slightly away from the point (s = label)
for i, X in enumerate(poly_x):
    plt.text(x = 1.1*X, y = 1.1*poly_y[i],
             s = int(poly_z[i]), fontsize=14,
             ha = 'center', va = 'center')

# Let's divide n-gon into triangles
# x and y coords of each triangle
for i in range(n):
    Tx = np.array([0, poly_x[i], poly_x[i+1]])
    Ty = np.array([0, poly_y[i], poly_y[i+1]])
    # Use fill function for colouring
    plt.fill(Tx, Ty)

# This prevents shape distortion
plt.axis('square')
plt.axis('off')
plt.show()
```

#### 子群

你可能已经从凯莱图中注意到，内部的六边形回路（由纯旋转组成）代表一个群。更准确地说，它是一个6阶循环群，即$C_6 = \langle r \rangle$。同样，你可能在凯莱表中也注意到了同样的事情（左上象限包含所有不含$s$的项）。

如果群$G$的子集$H$本身（在$G$的二元运算下）也是一个群，则称$H$是$G$的*子群*。

每个群$G$都有平凡子群$\{e\}$和$G$本身作为子群。如果$H$是$G$的子群且$H \neq G$，则称$H$是$G$的真子群。符号上，我们写作$H < G$。

我们已经看到$C_6 < D_6$。$D_6$的子群如图6.5所示。对于每个子群，我们列出了子群的元素，并显示了凯莱图中对应的子集。

一些观察：

- 二面体子群$D_d$的元素还有其他可能的选择。例如，$D_1$可以由以下6种可能性中的任意一种构成

$$D_1 = \{e, r^i s\}, \text{ 其中 } i = 0, 1, 2, 3, 4, 5.$$

你可以验证元素$r^i s$的阶为2（或者检查凯莱表的对角线）。同样，我们也可以用$sr^i$代替$r^i s$。
尝试用$r$和$s$写出$D_2$和$D_3$元素的可能选择，并画出它们的凯莱图。

- $D_6$的所有子群都是$C_d$或$D_d$的形式，其中$d$是6的约数。

- $D_6$的子群的阶为1, 2, 3, 4, 6和12（群本身）。这些数都是12（$D_6$的阶）的约数。这是巧合吗？

> 讨论

- **拉格朗日定理。** 以下重要结果解释了为什么$D_6$的所有子群的阶都是12的约数。

**定理 6.3** *（拉格朗日定理）* 设$H$是有限群$G$的一个子群。那么$|H|$整除$|G|$。

其逆命题通常不成立：如果$d$是$|G|$的约数，可能不存在阶为$d$的子群。

- **$\mathbf{D_n}$的子群。** 这是另一个你可能已经推测出的普遍结果。

**引理：** $D_n$的所有子群都是$C_d$和$D_d$，其中$d|n$。

证明参见[19]。

- **克莱因四元群。** 二面体群$D_2 = \{e, r, s, rs\}$（其中$r^2 = s^2 = (rs)^2$）也被称为*克莱因四元群*，以德国数学家*菲利克斯·克莱因*（1849–1925）命名（他也设计了著名的*克莱因瓶*）。克莱因四元群有时用符号$V$或$K_4$表示。它在群论中占有特殊地位，因为它是最小的非循环群。

| 子群 | 元素 | 凯莱图 |
| :--- | :--- | :--- |
| $C_1$ (平凡) | $\{e\}$ | ![C1的凯莱图](image1) |
| $C_2 \cong D_1$ | $\{e, r^3\}$ | ![C2的凯莱图](image2) |
| | $\{e, s\}$ | ![D1的凯莱图](image3) |
| $C_3$ | $\{e, r^2, r^4\}$ | ![C3的凯莱图](image4) |
| $D_2$ | $\{e, r^3, s, r^3s\}$ | ![D2的凯莱图](image5) |
| $D_3$ | $\{e, r^2, r^4, s, r^2s, r^4s\}$ | ![D3的凯莱图](image6) |
| $C_6$ | $\{e, r, r^2, r^3, r^4, r^5\}$ | ![C6的凯莱图](image7) |

图6.5：$D_6$的真子群。每个子群的元素可能有不止一种表示方式。

## 6.4 群论 II – 二面体群

### 6.5 群论 III – 对称群与交错群

> 列出4个对象的对称群$S_4$的元素。
以下哪些是$S_4$的正规子群？
a) $S_3$, b) 交错群$A_4$, c) $D_3$, d) $D_2$。
描述商群$S_4/A_4$。

对称群和交错群的元素是*置换*，我们将在此连同主要结果一起介绍。详细内容可以在任何推荐的代数教材中找到。

假设我们有4个标记为0到3的对象按此顺序排列。置换是重新排列这些对象的函数。例如，以下是两个置换$f$和$g$，根据它们的重新排列作用定义。

$f(0\ 1\ 2\ 3) = (2\ 0\ 3\ 1)$, $g(0\ 1\ 2\ 3) = (1\ 2\ 0\ 3)$。

表示置换的另一种方式是使用双层记法：

$f = \begin{pmatrix} 0 & 1 & 2 & 3 \\ 1 & 3 & 0 & 2 \end{pmatrix}$, $g = \begin{pmatrix} 0 & 1 & 2 & 3 \\ 2 & 0 & 1 & 3 \end{pmatrix}$。

顶行列出原始位置，底行列出正上方每个元素的新位置。

另一种更广泛使用（也是我们将使用的）记法是以下“循环”记法。

$f = (0\ 1\ 3\ 2)$, $g = (0\ 2\ 1)(3)$。

每对括号称为一个循环，其中原始位于位置$n$的对象移动到下一个条目中的位置。例如，$(0\ 1\ 3\ 2)$表示，原始位于位置0的对象移动到位置1，原始位于位置1的对象移动到位置3，原始位于位置3的对象移动到位置2，原始位于位置2的对象移动到位置0的对象。

在循环记法中，$(0\ 1\ 3\ 2)$与$(2\ 0\ 1\ 3)$、$(3\ 2\ 0\ 1)$和$(1\ 3\ 2\ 0)$是相同的置换。

$g$的循环记法也可以写成$(0\ 2\ 1)$，省略$(3)$，因为3在置换下保持不变。然而，我们将看到在使用SymPy时，有时需要包含像$(3)$这样的单元素循环（1-循环）。

#### 对称群

每个置换都有一个逆置换，用于撤销该置换。例如，

$$f^{-1} = (0\ 2\ 3\ 1), \quad g^{-1} = (0\ 1\ 2),$$

（只需将循环反向书写）。你应该验证

$$ff^{-1} = f^{-1}f = gg^{-1} = g^{-1}g = e,$$

其中 $e$ 是恒等置换（即不做任何操作）。为了遵循 SymPy 的约定，我们也可以将集合 $\{0, 1, 2, 3, \dots, n\}$ 上的恒等置换表示为 $(n)$。在我们的例子中，$ff^{-1} = gg^{-1} = (3)$。

$n$ 个对象上的所有置换构成一个群，称为*对称群*，记作 $S_n$。该群有 $n!$ 个元素。

#### 奇置换/偶置换与交错群

每个循环都可以写成长度为 2 的循环的乘积（这些称为*对换*）。下面是一种将 $f$ 和 $g$ 分解为对换的方法。研究以下模式：

$$f = (0\ 1\ 3\ 2) = (0\ 1)(1\ 3)(3\ 2) \quad g = (0\ 2\ 1) = (0\ 2)(2\ 1).$$

另一种方法使用以下模式：

$$(0\ 1\ 3\ 2) = (0\ 2)(0\ 3)(0\ 1) \quad (0\ 2\ 1) = (0\ 1)(0\ 2).$$

这两种方法都将一个 $n$-循环分解为 $(n-1)$ 个对换。还有其他方法可以做到这一点。

*奇置换*是指可以表示为奇数个对换的乘积的置换。

*偶置换*可以表示为偶数个对换的乘积。奇偶性称为置换的*奇偶性*。

循环表示法使得很容易识别一个置换是奇置换还是偶置换——奇数长度的循环是偶置换，偶数长度的循环是奇置换。注意，恒等置换是偶置换。

$S_n$ 的所有偶置换构成*交错群*，记作 $A_n$，有 $n!/2$ 个元素。交错群 $A_n$ 显然是 $S_n$ 的子群。

#### SymPy 中的置换

关于在 SymPy 中处理置换的详细文档可以在 SymPy 的网站³上找到。我们在此重点介绍一些重要的语法。参见方框*在 SymPy 中处理置换*中的附带代码片段。

- 复合置换 $fg$ 表示先计算 $g$，再计算 $f$。然而，**在 SymPy 中，顺序是相反的！** $fg$ 应编码为 `g*f`。
- 在 SymPy 中，$(0\ 2\ 1)(3)$ 与 $(0\ 2\ 1)$ 不同。SymPy 将后者解释为仅对 3 个对象 $\{0, 1, 2\}$ 的置换。你可以使用命令 `g.size` 来检查这一点，其中 $g$ 是 $(0\ 2\ 1)$ 或 $(3)(0\ 2\ 1)$。文档建议“*最好从单元素循环开始*”。
- SymPy 自带 $S_n$、$A_n$、$C_n$（循环群）和 $D_n$（二面体群）的元素现成列表。元素表示为置换（参见讨论）。

例如，表 6.2 显示了使用 SymPy 生成的 $S_4$ 的 $4! = 24$ 个元素。代码 `permutation.ipynb` 生成了如图 6.6 所示的 $S_4$ 的凯莱表。稍作修改，就可以获得 $A_4$ 的表格，同时保持与 $S_4$ 表格相同的索引（练习 5(a)i）。从凯莱表中的一些观察：

- $A_4$ 是 $S_4$ 的子群。它的大小恰好是 $S_4$ 的一半。
- $S_3$（3 个对象的置换群）出现在 $S_4$ 表格的左上角（$6 \times 6$）块中。这是因为我们可以保持元素 0 不变，对 $\{1, 2, 3\}$ 进行置换。类似地，$S_2$ 占据左上角的 $2 \times 2$ 块，因为我们可以同时保持 0 和 1 不变，对 $\{2, 3\}$ 进行置换。简而言之，$S_2 < S_3 < S_4$。
- 在 $S_4$ 表格的左边缘似乎还有 3 个不同的 $6 \times 6$ 子块。每个子块是封闭的（*即*它们不包含块外的元素）。
- 类似地，在 $A_4$ 表格的左边缘似乎有四个不同的 $3 \times 3$ 子块。

| 索引 | 元素 | 奇偶性 | 索引 | 元素 | 奇偶性 |
|-------|---------|--------|-------|---------|--------|
| 0 | $e$ | E | 12 | $(0\ 2\ 1)$ | E |
| 1 | $(2\ 3)$ | O | 13 | $(0\ 2\ 3\ 1)$ | O |
| 2 | $(1\ 2)$ | O | 14 | $(0\ 2)$ | O |
| 3 | $(1\ 2\ 3)$ | E | 15 | $(0\ 2\ 3)$ | E |
| 4 | $(1\ 3\ 2)$ | E | 16 | $(0\ 2)(1\ 3)$ | E |
| 5 | $(1\ 3)$ | O | 17 | $(0\ 2\ 1\ 3)$ | O |
| 6 | $(0\ 1)$ | O | 18 | $(0\ 3\ 2\ 1)$ | O |
| 7 | $(0\ 1)(2\ 3)$ | E | 19 | $(0\ 3\ 1)$ | E |
| 8 | $(0\ 1\ 2)$ | E | 20 | $(0\ 3\ 2)$ | E |
| 9 | $(0\ 1\ 2\ 3)$ | O | 21 | $(0\ 3)$ | O |
| 10 | $(0\ 1\ 3\ 2)$ | O | 22 | $(0\ 3\ 1\ 2)$ | O |
| 11 | $(0\ 1\ 3)$ | E | 23 | $(0\ 3)(1\ 2)$ | E |

表 6.2：$S_4$ 的元素及其在 Python 列表中的索引（0-23）。偶奇偶性元素构成群 $A_4$。

#### $S_4$

![](img/3b19ef036102b26c72fe818c2c2f6c91_318_0.png)

#### $A_4$

![](img/3b19ef036102b26c72fe818c2c2f6c91_318_1.png)

图 6.6：$S_4$ 和 $A_4$ 的凯莱表。

#### 在 SymPy 中处理置换

**在 SymPy 中定义置换**
$f = (0\ 1\ 3\ 2)$
$g = (0\ 2\ 1)(3)$

```python
from sympy.combinatorics import Permutation as P
f = P(0,1,3,2)
g = P(3)(0,2,1)
# 注意：P(0,2,1)(3) 会报错！
```

**复合**
在 SymPy 中，$f*g$ 被计算为“先 $f$ 后 $g$”！！！
输出：$f*g = (1\ 3)$，$g*f = (2\ 3)$
（与数学符号 (6.3) 相反）

```python
f*g
g*f
```

**逆**
输出：$g**-1 = (0\ 1\ 2)(3)$

```python
g**-1
```

**阶**
输出：4（尝试 $f**4$）

```python
f.order()
```

**奇偶性**
输出：$f$ 为 1
$g$ 为 0

```python
f.parity()
g.parity()
```

**分解为对换**
输出：$(0\ 2)(0\ 3)(0\ 1)$

```python
f.transpositions()
```

**两个置换是否相等？**
输出：True

```python
P(0,1)(0,2) == P(0,2)(2,1)
```

**对称群和交错群**
在 SymPy 中生成这些群
（也可生成二面体群和循环群）
使输出美观

```python
from sympy.combinatorics.generators import symmetric, alternating
from sympy import init_printing as IP
IP(perm_cyclic=True, pretty_print=True)
```

$S_4$ 的所有元素作为列表
$A_4$ 的所有元素作为列表

```python
list(symmetric(4))
list(alternating(4))
```

## permutation.ipynb（用于绘制图 6.6）

生成 $S_4$

```python
import numpy as np
import matplotlib.pyplot as plt
from sympy.combinatorics.generators import symmetric
%matplotlib
```

将 $S_4$ 的元素放入列表
为每个元素索引（表 6.2）
（对于大表选择 False）
复合置换并找出结果是 $S_4$ 的哪个元素
使用函数 $f(i,j)$ 创建二维方阵

```python
G = list(symmetric(4))
labels = True
f = lambda i,j : G.index(G[j]*G[i])
array = np.fromfunction(np.vectorize(f),
    (len(G),len(G)), dtype=int)
```

显示矩阵（索引决定颜色）。指定颜色映射范围

```python
plt.imshow(array, cmap='hsv',
    vmin = 0, vmax = len(G))
```

显示索引（而不仅仅是颜色）
$x, y$ = 列号，行号
标签居中对齐

```python
if labels:
    for ind, X in np.ndenumerate(array):
        plt.text(s = str(X),
            x = ind[1], y = ind[0],
            va='center', ha='center', fontsize=9)
```

在标题中使用 LaTeX

```python
plt.title(r'$S_4$', fontsize=12)
plt.axis('off')
plt.show()
```

凯莱表表明 $S_4$ 的群结构中存在子结构。帮助我们理解这些子结构的概念是*陪集*、*正规子群*和*商群*。让我们逐一讨论这些概念。

#### 陪集

设 $H$ 是 $G$ 的子群，并取一个固定元素 $g \in G$。$H$ 在 $G$ 中的*左陪集*是集合
$$gH := \{gh : h \in H\}.$$
符号 $gH$ 表示我们将 $H$ 的所有元素左乘一个固定元素 $g$ 并收集结果。注意，如果 $g \in H$，那么由于 $H$ 的封闭性，$gH = H$。
类似地，$H$ 在 $G$ 中的*右陪集*是集合
$$Hg := \{hg : h \in H\}.$$
让我们考察 $S_3$ 在 $S_4$ 中的可能左陪集。结果取决于固定元素 $g \in S_4$。

- 情况 **A** – 如果 $g \in S_3$，那么 $gS_3 = S_3 = \{\text{表 6.2 中索引为 } 0 - 5 \text{ 的元素}\}$。
- 情况 **B** – 如果 $g = (0, 1)$，那么 $gS_3 = \{\text{索引为 } 6 - 11 \text{ 的元素}\}$。
- 情况 **C** – 如果 $g = (0, 2, 1)$，那么 $gS_3 = \{\text{索引为 } 12 - 17 \text{ 的元素}\}$。
- 情况 **D** – 如果 $g = (0, 3, 2, 1)$，那么 $gS_3 = \{\text{索引为 } 18 - 23 \text{ 的元素}\}$。

你可以验证对于所有 $g \in S_4$，任何左陪集都是上述类型之一。我们可以使用 SymPy 来帮助我们快速计算 $S_3$ 的陪集中元素的索引。

```python
from sympy.combinatorics.generators import symmetric
from sympy.combinatorics import Permutation as P

# S_4
G = list(symmetric(4))
# S_3
H = G[0:6]
# 左陪集 (0 1)S_3
coset = [h*P(3)(0,1) for h in H]
# 注意 SymPy 的逆序
# 生成索引集合（忽略重复项）
set([G.index(x) for x in coset])
```

上述计算表明，$S_4$ 的 24 个元素似乎组织成 4 个子结构（左陪集）——每个包含 6 个元素。这解释了 $S_4$ 凯莱表左边缘的 4 个子块：它们就是 $S_4$ 的左陪集。我们说*陪集划分一个群*，即群的每个元素恰好属于一个陪集。图 6.7 的上图显示了通过子群 $S_3$ 的左陪集划分 $S_4$ 的结果。有 4 个陪集，每个包含 6 个元素。同样的过程可以用 $S_3$ 的右陪集完成。在图中，我们还展示了使用其他子群（如 $A_4$、$D_3$ 和 $D_2$）进行的划分。（练习 5b 要求你用 SymPy 获得这些划分。）类似地，在 $A_4$ 的凯莱表中，左上角的 $3 \times 3$ 子块是子群 $C_3$，其下方的 3 个子块是它的左陪集。

#### 通过不同子群的陪集对 $S_4$ 进行划分

![](img/3b19ef036102b26c72fe818c2c2f6c91_321_0.png)

#### $S_4$（重新排序）

![](img/3b19ef036102b26c72fe818c2c2f6c91_321_1.png)

#### 正规子群

如果对于所有 $g \in G$，子群 $H$ 的左陪集和右陪集都相等，即
$$gH = Hg,$$
则称子群 $H$ 是 $G$ 的一个*正规*子群（记作 $H \triangleleft G$）。
这个条件也可以表示为 $gHg^{-1} = H$。

从图 6.7 中，我们看到 $A_4$ 和 $D_2$ 是 $S_4$ 的正规子群，而 $S_3$ 和 $D_3$ 不是 $S_4$ 的正规子群。

#### 商群

子群 $H < G$ 的陪集将群划分为子结构。如果 $H$ 也是一个正规子群，那么这些子结构本身就像群元素一样运作。这使得一个大群可以被简化为一个更简单、更小的群。

设 $H \triangleleft G$。陪集集合 $\{gH : g \in G\}$ 构成一个群，称为*商群*，记作 $(G/H, *)$，其中“陪集乘法” $*$ 定义为
$$(g_1H) * (g_2H) = (g_1g_2)H.$$
例如，取正规子群 $A_4 \triangleleft S_4$。我们已经确定存在两个陪集
$$(\text{偶})A_4 \quad \text{和} \quad (\text{奇})A_4,$$
其中 (偶) 和 (奇) 是 $S_4$ 中的任意偶置换或奇置换。商群 $S_4/A_4$ 有 2 个元素，即这两个陪集。陪集乘法的结果如下：

| * | (偶)$A_4$ | (奇)$A_4$ | + (mod 2) | 0 | 1 |
|---|---|---|---|---|---|
| (偶)$A_4$ | (偶)$A_4$ | (奇)$A_4$ | 0 | 0 | 1 |
| (奇)$A_4$ | (奇)$A_4$ | (偶)$A_4$ | 1 | 1 | 0 |

表 6.3：$(S_4/A_4, *)$（左）和 $(\mathbb{Z}_2, +)$（右）的凯莱表。

我们看到商群的凯莱表看起来像 $(\mathbb{Z}_2, +)$（模 2 加法）的凯莱表。我们得出结论，这两个群是同构的。
$$S_4/A_4 \cong \mathbb{Z}_2.$$
让我们在 SymPy 中可视化这个同构。在图 6.8 中，我们生成了 $S_4$ 的凯莱表，但元素被重新排列，使得前 12 个是偶置换，后 12 个是奇置换。这产生了一个 4 块结构，当你缩小视图时，看起来像 $\mathbb{Z}_2$ 的凯莱表。这是我们理解商群的一种方式：从一个群的凯莱表缩小视图，我们看到其商群的另一个凯莱表。

在练习 5b 中，你将执行类似的重新排序来研究商群 $S_4/D_2$。

#### 讨论

- **凯莱定理。** 循环群 $C_n$ 和二面体群 $D_n$ 都可以表示为置换群。只需画出带有编号顶点的相应多边形，就可以看到一个变换像置换一样将一个数字映射到另一个数字。例如，二面体群 $D_3$（等边三角形的对称群）可以看作是 $S_3$，即 3 个符号的置换。注意两者都有 6 个元素。事实上，我们有同构 $D_3 \cong S_3$（再看一下图 6.7，看看你是否能发现这个同构）。以下结果更进一步。

**定理 6.4** *（凯莱定理）* 每一个有限阶为 $n$ 的群都同构于 $S_n$ 的一个子群。

换句话说，我们可以用置换来描述每一个有限群！

### 6.6 四元数

> 设 $P$ 为点 $(2, 0, 3)$，$\mathbf{v} = \mathbf{i} + \mathbf{j} + \mathbf{k}$。点 $P$ 绕轴 $\mathbf{v}$ 旋转 6 弧度。求旋转后点 $P'$ 的坐标。

在典型的本科一年级数学课程中，四元数通常不常见，但如果 19 世纪末的历史发展有所不同，学生们可能学习的是四元数而不是向量。在本节中，我们将总结四元数的数学知识，并用它们来执行 $\mathbb{R}^3$ 中的旋转。

我们用字母 $i$ 表示虚数单位，也用 $\mathbf{i}$ 表示单位向量 $(1, 0, 0)$。正如我们将看到的，这两个概念在四元数的世界中结合在一起。

我们可以将四元数视为虚数 $i$ 到三维的推广。设 $\mathbf{i}, \mathbf{j}, \mathbf{k}$ 是数学对象，并通过以下公式定义它们的乘法
$$\mathbf{i}^2 = \mathbf{j}^2 = \mathbf{k}^2 = \mathbf{ijk} = -1. \qquad (6.4)$$
这些对象还满足非交换乘法规则，让人联想到向量的叉积。
$$\mathbf{ij} = -\mathbf{ji} = \mathbf{k}, \qquad \mathbf{jk} = -\mathbf{kj} = \mathbf{i}, \qquad \mathbf{ki} = -\mathbf{ik} = \mathbf{j}. \qquad (6.5)$$

四元数的构想故事如今已成为传奇。威廉·罗恩·汉密尔顿爵士在 1843 年 10 月于都柏林散步时灵光一现，并在布鲁姆桥上刻下了它们的代数公式（公式 6.4）。然而，法国数学家 *Olinde Rodrigues*（1795–1851）在几年前就首先发现了四元数旋转的公式（回想一下我们在 §5.10 中遇到的 Rodrigues 和他著名的“公式”）。

*四元数群* $Q$ 由 8 个元素 $\{\pm 1, \pm \mathbf{i}, \pm \mathbf{j}, \pm \mathbf{k}\}$ 组成，具有以下乘法规则。

| | 1 | -1 | i | -i | j | -j | k | -k |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | -1 | i | -i | j | -j | k | -k |
| -1 | -1 | 1 | -i | i | -j | j | -k | k |
| i | i | -i | -1 | 1 | k | -k | -j | j |
| -i | -i | i | 1 | -1 | -k | k | j | -j |
| j | j | -j | -k | k | -1 | 1 | i | -i |
| -j | -j | j | k | -k | 1 | -1 | -i | i |
| k | k | -k | j | -j | -i | i | -1 | 1 |
| -k | -k | k | -j | j | i | -i | 1 | -1 |

表 6.4：四元数群 $Q$ 的凯莱表。

一般来说，一个四元数 $\mathbf{q}$ 可以表示为 $1, \mathbf{i}, \mathbf{j}$ 和 $\mathbf{k}$ 的线性组合。
$$\mathbf{q} = s + x\mathbf{i} + y\mathbf{j} + z\mathbf{k}, \qquad s, x, y, z \in \mathbb{R}.$$
我们称 $s$ 为 $\mathbf{q}$ 的*实部*，$\mathbf{v} := x\mathbf{i} + y\mathbf{j} + z\mathbf{k}$ 为*向量部分*。如果 $s = 0$，我们称 $\mathbf{q}$ 为*纯四元数*。

设 $\mathbf{q}_1 = s_1 + x_1\mathbf{i} + y_1\mathbf{j} + z_1\mathbf{k}$ 和 $\mathbf{q}_2 = s_2 + x_2\mathbf{i} + y_2\mathbf{j} + z_2\mathbf{k}$。我们可以按分量相加两个四元数。
$$\mathbf{q}_1 + \mathbf{q}_2 = (s_1 + s_2) + (x_1 + x_2)\mathbf{i} + (y_1 + y_2)\mathbf{j} + (z_1 + z_2)\mathbf{k}.$$
我们也可以使用乘法规则 (6.4)-(6.5) 相乘两个四元数。结果有点复杂。
$$\begin{aligned} \mathbf{q}_1\mathbf{q}_2 &= (s_1 + x_1\mathbf{i} + y_1\mathbf{j} + z_1\mathbf{k}) (s_2 + x_2\mathbf{i} + y_2\mathbf{j} + z_2\mathbf{k}) \\ &= (s_1s_2 - x_1x_2 - y_1y_2 - z_1z_2) + (s_1x_2 + s_2x_1 + y_1z_2 - y_2z_1)\mathbf{i} + \\ &\quad (s_1y_2 + s_2y_1 - x_1z_2 + x_2z_1)\mathbf{j} + (s_1z_2 + s_2z_1 + x_1y_2 - x_2y_1)\mathbf{k}. \end{aligned}$$
谢天谢地，有一种不那么痛苦的方法来使用叉积表达上述结果。记 $\mathbf{q}_1 = s_1 + \mathbf{v}_1$ 和 $\mathbf{q}_2 = s_2 + \mathbf{v}_2$（其中 $\mathbf{v}_1$ 和 $\mathbf{v}_2$ 是向量部分）。乘法规则可以更紧凑地写为
$$\mathbf{q}_1\mathbf{q}_2 = (s_1s_2 - \mathbf{v}_1 \cdot \mathbf{v}_2) + (s_1\mathbf{v}_2 + s_2\mathbf{v}_1 + \mathbf{v}_1 \times \mathbf{v}_2).$$

#### 共轭、模和逆

- 四元数 $\mathbf{q} = s + \mathbf{v}$ 的*共轭*定义为 $\overline{\mathbf{q}} = s - \mathbf{v}$。
- $\mathbf{q} = s + \mathbf{v}$ 的*模*定义为 $|\mathbf{q}| = (\mathbf{q}\overline{\mathbf{q}})^{1/2} = (s^2 + |\mathbf{v}|^2)^{1/2}$。（使用公式 6.7 验证这一点。）
- 四元数 $\mathbf{q}$ 的*逆*定义为 $\mathbf{q}^{-1} = \frac{\overline{\mathbf{q}}}{|\mathbf{q}|^2}$。
  每个非零四元数都有一个逆，满足 $\mathbf{q}\mathbf{q}^{-1} = 1$。
- 如果 $|\mathbf{q}| = 1$，我们称 $\mathbf{q}$ 是一个*单位四元数*。它的逆是它的共轭：$\mathbf{q}^{-1} = \overline{\mathbf{q}}$。

#### 极坐标形式

我们可以通过以下定理将四元数与一个角度联系起来。

**定理 6.5** *（四元数的极坐标形式）* 任何单位四元数 $\mathbf{q}$ 都可以表示为
$$\mathbf{q} = \cos(\theta) + \sin(\theta)\mathbf{I},$$
其中 $\theta$ 是某个角度，$\mathbf{I}$ 是某个单位向量。这称为 $\mathbf{q}$ 的*极坐标形式*。

如果 $\mathbf{q}$ 不是单位四元数，我们可以将上述定理应用于 $\mathbf{q}/|\mathbf{q}|$。因此 $\mathbf{q}$ 的极坐标形式就是 $\mathbf{q} = |\mathbf{q}| (\cos(\theta) + \sin(\theta)\mathbf{I})$。

## 使用四元数在 $\mathbb{R}^3$ 中旋转

以下重要定理指出，$\mathbb{R}^3$ 中绕通过原点的轴的旋转可以用一个单位四元数表示。

### 6.6 四元数

**定理 6.6**（$\mathbb{R}^3$ 中的旋转）设 $\mathbf{q} = \cos(\theta/2) + \sin(\theta/2)\mathbf{I}$ 是一个（单位）四元数，$\mathbf{p} = 0 + \mathbf{v}$ 是一个纯四元数。当位置向量为 $\mathbf{v}$ 的点 $P$ 绕轴 $\mathbb{I}$（一个过原点的单位向量）旋转角度 $\theta$ 时，其像由下式的向量部分给出：

$$\mathbf{p}' = \mathbf{q}\mathbf{p}\mathbf{q}^{-1}.$$

(6.9)

这是四元数在计算机图形学中如此有用的关键定理。请注意：四元数 $\mathbf{q}$ 中的角度是旋转角度的*一半*。

你可能会想，既然同样的旋转完全可以通过一个 $3 \times 3$ 矩阵来实现，我们为什么还要费心使用四元数呢？确实，当一个位置向量为 $\mathbf{v}$ 的点绕轴 $(\alpha, \beta, \gamma)$（一个单位向量）旋转角度 $\theta$ 时，结果是 $R_\theta \mathbf{v}$，其中

$$R_\theta = \begin{pmatrix} \alpha^2(1-c)+c & \alpha\beta(1-c)+\gamma s & \alpha\gamma(1-c)-\beta s \\ \alpha\beta(1-c)-\gamma s & \beta^2(1-c)+c & \beta\gamma(1-c)+\alpha s \\ \alpha\gamma(1-c)+\beta s & \beta\gamma(1-c)-\alpha s & \gamma^2(1-c)+c \end{pmatrix}.$$

(6.10)

这里 $c \equiv \cos \theta$，$s \equiv \sin \theta$。然而，你可以看到这需要处理矩阵中的 9 个元素。四元数需要的运算更少，因此在计算机应用中非常有用，因为可能同时有大量元素需要进行旋转。四元数也用于物体需要能够非常自由地旋转的场合（例如在飞行模拟器中或确定手机方向时），因为四元数不像矩阵那样会受到*万向节锁*<sup>4</sup>的影响，这种自由度的丧失可能导致行为异常。

#### Python 实现

代码 `quaternion.ipynb` 将一个给定的位置向量为 $\mathbf{v}$ 的点 $P$ 绕给定的轴 $\mathbb{I}$（一个单位向量）旋转角度 $\theta$。该代码生成一个交互式显示，其中包含一个用于调整角度 $\theta$ 的滑块，如图 6.9 所示。在代码中，我们遵循以下步骤。

1.  写出 $\mathbf{q} = \cos(\theta/2) + \sin(\theta/2)\mathbf{I}$。
2.  求其逆 $\mathbf{q}^{-1} = \bar{\mathbf{q}}$。
3.  写出 $\mathbf{p} = 0 + \mathbf{v}$ 并计算“三明治”积 $\mathbf{p}' = \mathbf{q}\mathbf{p}\mathbf{q}^{-1}$。（公式 6.7 将其简化为两次叉积。）
4.  像就是 $\mathbf{p}'$ 的向量部分。

例如，当点 $(2, 0, 3)$ 绕轴 $(1, 1, 1)$ 旋转 $\theta = 6$ 弧度时，我们找到的像点（保留 3 位有效数字）为

$$(1.503, 0.228, 3.270).$$

(6.11)

我们可以用 SciPy 自身的四元数旋转来验证我们的结果（我们之前在 §5.9 的代码 `ranknullity.ipynb` 中使用过这种方法）。以下代码片段使用了代码 `quaternion.ipynb` 中的变量，因此应在其之后运行。

<sup>4</sup> 参见 GuerrillaCG 的视频 https://www.youtube.com/watch?v=zc8b2Jo7mno 以获得清晰的解释。

```python
# 使用 SciPy 进行 3D 旋转（在运行 quaternion.ipynb 后使用）
from scipy.spatial.transform import Rotation
t = 6
c, s = np.cos(t/2), np.sin(t/2)
Is = s*Axnorm
Q = np.append(Is, c)
rot = Rotation.from_quat(Q)
rot.as_matrix()@v
```

你应该会发现上述代码片段的输出与我们的答案 (6.11) 一致。

![](img/3b19ef036102b26c72fe818c2c2f6c91_327_0.png)

图 6.9：使用代码 quaternion.ipynb 实现的 $\mathbb{R}^3$ 中的旋转。红点绕黑色向量旋转角度 $\theta$（使用滑块调整）。

关于四元数的进一步阅读，请参见 [50]（以及 [7]）了解四元数的历史（及数学导论），包括本节讨论的定理的证明。参考文献 [29] 概述了向量与四元数的争论，而 [206] 则介绍了四元数在计算机图形学中的现代应用。

#### 讨论

- **泡利矩阵。** 单位四元数 1、**i**、**j**、**k** 可以用以下 2 × 2 矩阵有趣地表示

$$1 \mapsto I, \quad \mathbf{i} \mapsto -i\sigma_1, \quad \mathbf{j} \mapsto -i\sigma_2, \quad \mathbf{k} \mapsto -i\sigma_3,$$
$$\text{其中} \quad \sigma_1 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad \sigma_2 = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad \sigma_3 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$$

矩阵 $\sigma_1, \sigma_2, \sigma_3$ 被称为*泡利矩阵*，以奥地利物理学家*沃尔夫冈·泡利*（1900–1958）的名字命名，他用这些矩阵研究量子力学中粒子的自旋。我们还没有证明为什么四元数乘法是结合的。这可以用 SymPy 来验证，例如（练习 6b），但泡利矩阵表示的一个很好的推论是，结合性可以从矩阵乘法的结合性自动得出。

- **环与域。** 除了群，你还会遇到其他重要的代数结构，例如环和域。

*环*是群的概念的扩展，包含了加法和乘法（但不包括除法）。

更精确地说，环是一个非空集合 $R$，带有两个二元运算 $+$ 和 $\times$，满足以下环公理。（我们将 $a \times b$ 写作 $ab$。）

1.  $R$ 在 $+$ 下是一个阿贝尔群。
2.  $\times$ 是结合的。
3.  $\exists 1 \in R$ 使得，$\forall a \in R$，$a1 = 1a = a$。
4.  $\times$ 对 $+$ 是分配的，即 $\forall a, b, c \in R$，$a(b+c) = ab+ac$ 且 $(a+b)c = ac+bc$。

*除环*满足一个额外的公理。

5.  $\forall a \neq 0$，$\exists a^{-1} \in R$ 使得 $aa^{-1} = a^{-1}a = 1$。

所有四元数的集合在运算 $+$ 和 $\times$ 下构成一个除环，并用符号 $\mathbb{H}$ 表示。

$$\mathbb{H} = \{s + x\mathbf{i} + y\mathbf{j} + z\mathbf{k} : s, x, y, z \in \mathbb{R}\}.$$

最后，*域*是一个乘法可交换的除环。
在大学里，你第一年（或第二年）的大部分时间将用于学习为什么实数 $\mathbb{R}$ 被称为*完备有序域*。详情请参见任何实分析教科书。

## quaternion.ipynb（用于绘制图 6.3）

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
%matplotlib
```

**输入 1：** 待旋转点的坐标
**输入 2：** 旋转轴
归一化轴
四元数 **p** = 0 + **v**

```python
v = np.array((2,0,3))
Ax = np.array((1,1,1))
L= np.sqrt(Ax@Ax)
Axnorm = Ax/L
P = np.append(0,v)
```

四元数乘法函数
标量部分
向量部分
公式 6.7

```python
def qmult(q1, q2):
    s1, s2 = q1[0], q2[0]
    v1 = q1[1:]
    v2 = q2[1:]
    S = s1*s2 - v1@v2
    V = s1*v2 + s2*v1 + np.cross(v1,v2)
    return np.append(S,V)
```

四元数旋转（定理 6.6）
**q** = cos(θ/2) + sin(θ/2)**I**
**q**⁻¹ = **q̄**
公式 6.9 – 只需要向量部分

```python
def qrotate(t):
    c, s = np.cos(t/2), np.sin(t/2)
    sI = s*Axnorm
    Q = np.append(c, sI)
    Qinv = np.append(c, -sI)
    return qmult(Q, qmult(P, Qinv))[1:]
```

θ 滑块的分辨率
执行旋转的所有 θ 值
用于填充旋转点坐标的空列表

```python
tstep = 0.001
T = np.arange(0,2*np.pi, tstep)
X, Y, Z = ([] for i in range(3))
```

对所有 θ ∈ [0, 2π] 执行旋转
收集结果

```python
for i, t in enumerate(T):
    x,y,z = qrotate(t)
    X.append(x)
    Y.append(y)
    Z.append(z)
```

设置绘图窗口
等比例显示

```python
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d',
    xlabel = 'x', ylabel = 'y', zlabel = 'z',
    xlim = (0,4), ylim = (0,4), zlim= (0,4))
ax.set_box_aspect((1,1,1))
```

绘制旋转轴（黑色箭头）
（减小箭头头部大小）
用蓝色绘制旋转弧
用红色绘制旋转后的点
显示红点的坐标
保留 3 位有效数字。

```python
vec =ax.quiver(0,0,0, *Ax, color = 'k',
    length=2*L, arrow_length_ratio=0.05)
Cir, =ax.plot(X[0],Y[0],Z[2],'b',markersize=3)
Pnt, =ax.plot(*v, 'ro', markersize=6)
Coord=ax.text(0,1,5,'Initial point at '\n    f'({X[0]:.3f}, {Y[0]:.3f}, {Z[0]:.3f})')
```

θ 滑块的位置和大小

```python
axt = plt.axes([0.26, 0.02, 0.5, 0.02])
t_slide = Slider(axt, r'$\theta$', 0, 2*np.pi,
    valstep=tstep, valinit=0)

# 代码在下一页继续
```

### 6.6 四元数

| quaternion.ipynb（续） | |
| :--- | :--- |
| 从滑块获取 θ | def update(val):<br>    t = t_slide.val<br>    i = int(t/tstep)<br>    x,y,z = qrotate(t)<br>    Cir.set_data_3d(X[0:i], Y[0:i], Z[0:i])<br>    Pnt.set_data_3d(X[i:i+1],Y[i:i+1],Z[i:i+1])<br>    Coord.set_text('Rotated point at '<br>                   f'({x:.3f}, {y:.3f}, {z:.3f})')<br>    fig.canvas.draw_idle() |
| 重新计算红点的坐标 | |
| 更新蓝色弧线 | |
| 更新红点 | |
| 更新坐标显示 | |
| 滑块移动时更新绘图 | t_slide.on_changed(update)<br>plt.show() |

### 6.7 初等数论 I：模 $n$ 的乘法逆元

> 求解 $x$，使得
$$13x = 1 \pmod{n},$$
其中 $n = 88, 130, 168, 263, 303$。

让我们先手动处理 $n = 88$ 的情况。首先，我们应用*欧几里得算法*来求 $\gcd(13, 88)$。该算法如下进行

```
$$88 = 13(6) + 10$$
$$13 = 10(1) + 3$$
$$10 = 3(3) + 1$$
```

该算法的关键部分是每行除法中的余数（加粗显示）。算法停止是因为下一步将不产生余数。该算法表明
$$\gcd(13, 88) = 1.$$
现在我们通过一系列回代来反转步骤，从最后一行开始。

```
$$1 = 10 - 3(3)$$
$$= 10(1) - [13 - 10(1)](3) \quad (\text{using } 6.13)$$
$$= 13(-3) + 10(4)$$
$$= 13(-3) + [88 - 13(6)](4) \quad (\text{using } 6.12)$$
$$= 13(-27) + 88(4).$$
```

从最后一行可知
$$13(-27) = 1 \pmod{88} \implies 13^{-1} = -27 = 61 \pmod{88}.$$
你可以看到，如果 $\gcd(13, n) \neq 1$，那么回代过程就无法从 $1 = \dots$ 开始。事实上，我们有：

> **定理 6.7** 设 $n \in \mathbb{N}$ 且 $a \in \mathbb{Z}$。那么 $a$ 在模 $n$ 下有乘法逆元当且仅当 $\gcd(a, n) = 1$。

该定理意味着 $13x = 1 \pmod{130}$ 无解。
值得庆幸的是，$\gcd(13, 168) = \gcd(13, 263) = \gcd(13, 303) = 1$，并且欧几里得算法得出：
$$13^{-1} = 13 \pmod{168}, \quad 13^{-1} = 81 \pmod{263}, \quad 13^{-1} = 70 \pmod{303}.$$
在 Python 中求 $a \bmod n$ 的乘法逆元只需要一个命令：`pow(a, -1, n)`。然而，我们可以进行一个有趣的可视化。让我们将模 $n$ 的非零整数（$1, 2, \dots, n-1$）排列成一个圆圈，并连接成对的乘法逆元。

代码 `inversewheel.ipynb` 生成了这样一个圆圈<sup>5</sup>（图 6.10）。此绘图的关键是将模 $n$ 的整数均匀分布在单位圆上，但只显示那些与 $n$ 互质的数。标记为 $k$ 的点的笛卡尔坐标为

$$(\cos \theta, \sin \theta), \quad \text{其中 } \theta = 2k\pi/n.$$

当 $n$ 很大时，例如 263 和 303 的情况，我们省略标签，因为它们变得小得难以辨认。
圆圈中的图案令人着迷，并且它们表现出对称性。

![](img/3b19ef036102b26c72fe818c2c2f6c91_332_0.png)

图 6.10：每条线连接模（上排）88、168，（下排）263、303 的乘法逆元。没有连接线的点是其自身的逆元。图案中的对称性在文中讨论。

从图 6.10 中看到的图案可以做出两个观察：

- 所有 4 个圆圈都有一条水平对称线
- $n = 88$ 和 $168$ 的图案还有一条垂直对称线。

关于水平线的对称性对所有 $n$ 都成立。这源于一个简单的观察：如果 $ab = 1 \pmod{n}$，那么

$$(n - a)(n - b) = n^2 - na - nb + ab = 1 \pmod{n}.$$

特别地，如果 $n = 4k$，那么还存在关于垂直线的另一种对称性。这源于观察

$$(2k - a)(2k - b) = 4k^2 - 2k(a + b) + ab = 1 \pmod{4k},$$

其中我们使用了 $a$ 和 $b$ 必然是奇数（因为它们与偶数互质）这一事实。因此，$a + b$ 是偶数，所以项 $2k(a + b)$ 可被 $4k$ 整除。

这些对称性意味着可以通过省略不必要的计算来稍微改进代码。练习 7c 要求你实现这样的改进。

#### 讨论

- **欧几里得算法**是数论中的一个基本工具，值得掌握。该算法在《几何原本》（约公元前 300 年）中有描述，这是由希腊数学家*欧几里得*（约公元前 325–265 年）撰写的传奇性的 13 卷系列丛书。然而，该算法的起源可能早于欧几里得。
- **贝祖等式**是与欧几里得算法相关的一个有用结果。它指出，如果 $\gcd(a, b) = d$，那么存在整数 $x, y$ 使得

$$ax + by = d.$$

我们已经看到 $\gcd(13, 88) = 1$，并通过回代发现 $13(-27) + 88(4) = 1$。

法国数学家*艾蒂安·贝祖*（1730–1783）证明了该结果不仅对整数成立，而且在某些类型的环中也成立。贝祖等式是证明下一个结果的关键。

## 6.7 初等数论 I：模 n 的乘法逆元

```
inverswheel.ipynb（用于绘制图 6.10）
```

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib
```

对哪个整数取模？
圆圈周围的数字？
（如果 n 很大，设为 False）

```
n = 88
label = True
```

用蓝色绘制单位圆

```
t = np.linspace(0,2*np.pi)
plt.plot(np.cos(t), np.sin(t), 'b')
```

与 n 互质的整数列表
它们的乘法逆元列表

```
A= [a for a in range(1,n+1) if np.gcd(a,n)==1]
B= [pow(a,-1,n) for a in A]
```

a 和 a⁻¹ 的角位置
a 在圆圈上的 (x, y) 坐标
a⁻¹ 的 (x, y) 坐标
用红线连接 a 和 a⁻¹

```
for i, a in enumerate(A):
    tA, tB = 2*np.pi*a/n, 2*np.pi*B[i]/n
    xA, yA = np.cos(tA), np.sin(tA)
    xB, yB = np.cos(tB), np.sin(tB)
    plt.plot([xA, xB], [yA, yB], 'ro-')
    if label:
        plt.text(x= 1.1*xA, y= 1.1*yA, s = a,
                 fontsize=10, ha='center', va='center')
```

标记 a（轻微偏移）
文本大小和对齐方式

相等的纵横比以看到圆形

```
plt.axis('square')
plt.axis('off')
plt.show()
```

### 6.8 初等数论 II：中国剩余定理

> 求 $x$，使得

$$x = 3 \pmod{m},$$
$$x = 5 \pmod{n},$$

其中 $(m, n)$ 等于：i) $(7, 8)$ ii) $(6, 8)$ iii) $(4, 8)$。

让我们先手动求解 $(m, n) = (7, 8)$ 的情况。

$$x = 3 \pmod{7} \implies x = 3 + 7n \ (n \in \mathbb{Z}). \tag{6.15}$$

然后我们将其代入另一个方程，得到

$$3 + 7n = 5 \pmod{8} \implies -n = 2 \pmod{8} \implies n = -2 + 8m \ (m \in \mathbb{Z}).$$

（我们使用了 $7 = -1 \pmod{8}$。）将其代回 (6.15)，我们得到解

$$x = -11 + 56m \ (m \in \mathbb{Z}).$$

有无穷多个整数解，但在范围 $0 \le x < 56$ 内只有一个，即

$$x = 45.$$

让我们将问题稍微推广到以下情况。求 $x$，使得

$$x = a \pmod{7},$$
$$x = b \pmod{8}, \tag{6.16}$$

其中 $a = 0, 1, 2, \ldots, 6$ 且 $b = 0, 1, 2, \ldots, 7$。让我们使用 Python 来帮助我们找到所有 56 个方程组的解。

要使用 SymPy 求解同余方程组 (6.16)，我们使用以下语法

```
from sympy.ntheory.modular import solve_congruence
solve_congruence((a, 7), (b, 8))
```

代码 `crt.ipynb` 生成了图 6.11（上表）中的网格，其中方程组 (6.16) 的解位于第 $(a + 1)$ 行和第 $(b + 1)$ 列。注意原始问题中 $(a, b) = (3, 5)$ 的解 $x = 45$ 位于位置（行，列）= $(4, 6)$。编码技术与第 6.3 节中生成凯莱表的技术类似。

你会注意到从 0 到（但不包括）$56 = 7 \times 8$ 的所有整数都出现在表格的某个位置。这意味着对于所有 $(a, b)$ 的选择，方程组 (6.16) 都有解。

然而，当为 $(m, n) = (6, 8)$ 和 $(4, 8)$ 生成类似的表格时（图 6.11 中的下表），我们看到对于某些 $(a, b)$ 的值，没有解。例如，方程组

$$x = 3 \pmod{6},$$
$$x = 5 \pmod{8}, \tag{6.17}$$

有解 $x = 21 \pmod{48}$，但方程组

$$x = 3 \pmod{7},$$
$$x = 5 \pmod{8},$$
(6.18)

无解（表格中的条目显示为黑色方块）。
同样有趣的是，从图 6.11 可以看出

$$\gcd(7, 8) = 1 \implies 56 = 7 \times 8 \text{ 个可解情况},$$
$$\gcd(6, 8) = 2 \implies 24 = 6 \times 8/2 \text{ 个可解情况},$$
$$\gcd(4, 8) = 4 \implies 8 = 4 \times 8/4 \text{ 个可解情况}.$$

根据这些观察，也许我们可以推测以下内容：

**猜想 1** 设 $\gcd(a, b) = 1$。那么同余方程组

$$x = a \pmod{m},$$
$$x = b \pmod{n},$$
(6.19)

在模 $mn$ 下有唯一解。

**猜想 2** 如果 $\gcd(m, n) = 1$，那么以下两者之间存在一一对应关系

- 整数对 $(a, b)$，其中 $a = 0, 1, 2, \ldots, m - 1$ 且 $b = 0, 1, 2, \ldots, n - 1$，
以及
- 整数集合 $\{0, 1, 2, \ldots, mn - 1\}$。

**猜想 3** 考虑方程组 (6.19)。如果 $\gcd(m, n) = d$，那么存在 $\frac{mn}{d}$ 种整数对 $(a, b)$ 的选择使得方程组可解，其中 $0 \le a < m$ 且 $0 \le b < n$。

#### 讨论

- **中国剩余定理。** 猜想 1 是以下定理的一个特例

**定理 6.8**（*中国剩余定理*）设 $n_1, n_2, \ldots, n_i$ 是两两互质的整数。同余方程组

$$x = a_1 \pmod{n_1},$$
$$x = a_2 \pmod{n_2},$$
$$\vdots$$
$$x = a_k \pmod{n_k},$$

在模 $n_1 n_2 \cdots n_k$ 下有唯一解。

该定理确实起源于中国：一个同余方程组出现在古代文献《孙子算经》（约公元前 3 世纪）中。孙子（“孙大师”）的身份至今仍不清楚，但也许明确地将一个定理标记为“中国”现在是一种过时的异国情调（毕竟没有标记为英国或德国的定理）。无论如何，这个名字保留了下来。

x=(#row-1) (mod 7) 且 x = (#col-1) (mod 8)

| 0 | 49 | 42 | 35 | 28 | 21 | 14 | 7 |
|---|---|---|---|---|---|---|---|
| 8 | 1 | 50 | 43 | 36 | 29 | 22 | 15 |
| 16 | 9 | 2 | 51 | 44 | 37 | 30 | 23 |
| 24 | 17 | 10 | 3 | 52 | 45 | 38 | 31 |
| 32 | 25 | 18 | 11 | 4 | 53 | 46 | 39 |
| 40 | 33 | 26 | 19 | 12 | 5 | 54 | 47 |
| 48 | 41 | 34 | 27 | 20 | 13 | 6 | 55 |

x=(#row-1) (mod 6) 且 x = (#col-1) (mod 8)

| 0 | | 18 | | 12 | | 6 | |
|---|---|---|---|---|---|---|---|
| | 1 | | 19 | | 13 | | 7 |
| 8 | | 2 | | 20 | | 14 | |
| | 9 | | 3 | | 21 | | 15 |
| 16 | | 10 | | 4 | | 22 | |
| | 17 | | 11 | | 5 | | 23 |

x=(#row-1) (mod 4) 且 x = (#col-1) (mod 8)

| 0 | | | | 4 | | | |
|---|---|---|---|---|---|---|---|
| | 1 | | | | 5 | | |
| | | 2 | | | | 6 | |
| | | | 3 | | | | 7 |

图 6.11：同余方程组 $x = a \pmod{m}$ 和 $x = b \pmod{n}$ 的解，其中 $(a, b)$ 由每个表格中的行号和列号确定。*上图：* $(m, n) = (7, 8)$。*中图：* $(m, n) = (6, 8)$。*下图：* $(m, n) = (4, 8)$。黑色方块表示无解。

• **鸽巢原理。** 猜想 2 是以下结论的推论。

> **定理 6.9** *（鸽巢原理）* 设 $n \in \mathbb{N}$。如果 $n + 1$ 只鸽子栖息在 $n$ 个鸽巢中，那么必定有一个鸽巢包含不止一只鸽子。

这个简单、近乎平凡的观察在数学中至关重要。例如，可以在 [82] 中找到其广泛应用的概述。对于手头的同余方程组，鸽子是 $mn$ 个整数 $\{0, 1, 2, \dots, mn - 1\}$（这些是 $x$ 的可能取值）。鸽巢是像图 6.11 上图那样的 $m \times n$ 网格。如果 $\gcd(m, n) = 1$，中国剩余定理保证没有两只鸽子共享同一个鸽巢。鸽巢原理则蕴含了猜想 2。

• **同余方程组何时可解？** 猜想 3 是以下结果的推论，这是中国剩余定理在 $n_1, n_2, \dots, n_k$ 不一定互质情况下的推广。

> **定理 6.10** *（可解性判据）* 同余方程组
> $$
> \begin{aligned}
> x &= a_1 \pmod{n_1}, \\
> x &= a_2 \pmod{n_2}, \\
> &\vdots \\
> x &= a_k \pmod{n_k},
> \end{aligned}
> $$
> 可解当且仅当 $a_i - a_j$ 能被 $\gcd(n_i, n_j)$ 整除（$i \neq j$）。

例如，方程组
$$
\begin{aligned}
x &= a \pmod{6}, \\
x &= b \pmod{8},
\end{aligned}
$$
在 $a - b$ 能被 2 整除时可解。用图 6.11 中的表格来说，$a = \#\text{row}-1$ 且 $b = \#\text{col}-1$。因此，该方程组可解当且仅当 $\#\text{row}$ 和 $\#\text{col}$ 具有相同的奇偶性。这解释了中图中的棋盘格图案。尝试使用可解性判据解释图 6.11 下图中的图案，事实上，该判据预测了所有 $(m, n)$ 情况下表格中的对角线图案。判据的证明见 [105]。

```
crt.ipynb (用于绘制图 6.10)
```

使用 SymPy 的数论模块

```
import numpy as np
import matplotlib.pyplot as plt
from sympy.ntheory.modular import
    solve_congruence
%matplotlib
```

我们想求解
x = i (mod m0)
x = j (mod m1)
对于所有 0 ≤ i < m0, 0 ≤ j < m1
如果不可解，一个大的负数会产生黑色方块
对于表格中的每个条目
求解方程组
如果不可解

```
m0 = 7
m1 = 8
neg = -100
```

```
def f(i,j):
    u = solve_congruence((i, m0), (j, m1))
    if u==None:
        return neg
    else:
        return int(u[0])
```

如果可解
返回解 0 ≤ x < m0 · m1

使用 f 填充数组
数组大小 = m0×m1

```
array=np.fromfunction(np.vectorize(f),
                      (m0,m1), dtype=int)
```

显示数组
neg 将显示为黑色

```
plt.imshow(array, cmap='magma',
           vmin = neg, vmax = m0*m1)
```

标注
（如果可解）
显示解
文本对齐和大小

```
for ind, x in np.ndenumerate(array):
    if x!=neg:
        plt.text(s = str(x),
                 x = ind[1], y = ind[0],
                 va='center', ha='center', fontsize=12)

plt.title(f'x=(#row-1) (mod {m0}) and '
          f'x = (#col-1) (mod {m1})',
          fontsize=12)
plt.axis('off')
plt.show()
```

### 6.9 初等数论 III：二次剩余与互反律

> 设 $p \in \mathbb{N}$ 且 $a \neq 0 \pmod{p}$。如果存在某个 $b$ 使得 $a = b^2 \pmod{p}$，则称 $a$ 是 $p$ 的*二次剩余*，否则称为二次非剩余。
> *勒让德符号* $\left(\frac{a}{p}\right)$ 表示 $a$ 是二次剩余还是非剩余。
> 其定义如下。
> $$\left(\frac{a}{p}\right) = \begin{cases} 0 & \text{如果 } a = 0 \pmod{p}, \\ 1 & \text{如果 } a \text{ 是 } p \text{ 的二次剩余}, \\ -1 & \text{如果 } a \text{ 是 } p \text{ 的二次非剩余}. \end{cases}$$
> 求所有素数 $p$ 使得 a) $\left(\frac{p}{3}\right) = 1$, b) $\left(\frac{3}{p}\right) = 1$。

第一个问题问的是哪个素数 $p$ 是模 3 的平方。由于模 3 下唯一可能的平方是
$$1^2 = 2^2 = 1 \pmod{3},$$
我们得出结论：所有满足 $p = 1 \pmod{3}$ 的素数都是 3 的二次剩余，而满足 $p = 2 \pmod{3}$ 的素数则是二次非剩余。

图 6.12（上表）显示了勒让德符号 $\left(\frac{p}{q}\right)$ 对于一系列奇素数 $p$ 和 $q$ 的值。该表可以使用代码 `legendre.ipynb` 生成。勒让德符号的关键计算使用 SymPy 完成。例如，计算 $\left(\frac{83}{3}\right)$：

```
from sympy.ntheory import legendre_symbol
legendre_symbol(83, 3)
```

我们可以将关于 $\left(\frac{p}{3}\right)$ 的发现与表格的最左列进行核对。确实，我们看到
$$\left(\frac{p}{3}\right) = \begin{cases} 1 & \text{如果 } p = 1 \pmod{3}, \\ -1 & \text{如果 } p = 2 \pmod{3}. \end{cases} \tag{6.20}$$

如果我们交换 3 和 $p$ 的角色，问题就变得困难得多，因为在模 $p$ 下，可能存在许多可能的平方。例如，当 $p = 17$ 时，所有可能的平方是
$$1^2 = 1 \pmod{17} \quad 2^2 = 4 \pmod{17} \quad 3^2 = 9 \pmod{17} \quad 4^2 = 16 \pmod{17}$$
$$5^2 = 8 \pmod{17} \quad 6^2 = 2 \pmod{17} \quad 7^2 = 15 \pmod{17} \quad 8^2 = 13 \pmod{17}$$
$$9^2 = 13 \pmod{17} \quad 10^2 = 15 \pmod{17} \quad 11^2 = 2 \pmod{17} \quad 12^2 = 8 \pmod{17}$$
$$13^2 = 16 \pmod{17} \quad 14^2 = 9 \pmod{17} \quad 15^2 = 4 \pmod{17} \quad 16^2 = 1 \pmod{17}$$
这给出了一个包含 16 个二次剩余（其中 8 个是唯一的）的列表，即
$$1, 4, 9, 16, 8, 2, 15, 13, 13, 15, 2, 8, 16, 9, 4, 1. \tag{6.21}$$

由于 3 不在此列表中，$\left(\frac{3}{17}\right) = -1$。
有趣的是（正如欧拉在 1751 年指出的），集合 $\{1, 2, 3, \ldots, 16\}$ 中只有一半的整数是二次剩余，另一半是非剩余。剩余列表似乎也关于列表的中点对称排列。（我们将在讨论部分重新审视这一点。）

如果 $\left(\frac{3}{17}\right)$ 的计算能像 $\left(\frac{17}{3}\right)$ 那样简单就好了。嗯，高斯证明了确实如此！

![](img/3b19ef036102b26c72fe818c2c2f6c91_341_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_341_1.png)

图 6.12：勒让德符号 $\left(\frac{p}{q}\right)$ 的值（$p$ 对 $q$ 列表），其中 $p, q$ 为所有 $\leq 83$ 的奇素数（上表）。下表显示了形如 $4k + 3$ 的素数的勒让德符号。下表关于绿色对角线（从左下到右上）是反对称的，这与二次互反律一致。

#### 二次互反律

图 6.12 中的上表看起来*几乎*关于绿色对角线对称。如果我们分离出那些满足 $\left(\frac{p}{q}\right) \neq \left(\frac{q}{p}\right)$ 的条目，就得到了下表。这些是破坏对称性的条目。

但我们注意到，这些条目本身形成了一个关于绿色对角线完全反对称的表格（意味着在此表中 $\left(\frac{p}{q}\right) = -\left(\frac{q}{p}\right)$）。此外，它们总是出现在 $p \equiv q \equiv 3 \pmod{4}$ 的情况下。

我们观察到的现象是以下结论的推论。

**二次互反律** *如果 $p$ 和 $q$ 是不同的奇素数，那么*

$$\left(\frac{q}{p}\right) = \begin{cases} -\left(\frac{p}{q}\right) & \text{如果 } p \equiv q \equiv 3 \pmod{4}, \\ \left(\frac{p}{q}\right) & \text{其他情况}. \end{cases}$$

二次互反律是数论中最基本的结果之一。令你惊讶的是，它也可能是数学中“被证明次数最多”的结果。1801 年，高斯发表了两个证明，后来又给出了 6 个证明。证明数量的统计保存在 F. Lemmermeyer 的网站$^6$上。在撰写本文时，已列出超过 300 个证明，尽管其中许多是彼此的变体。二次互反律的历史发展和推广可以在 [126] 中找到。

理解互反律的任何证明都需要一些努力。参考文献 [4, 57, 105] 详细讨论了一个基于计算矩形中格点数的特别易懂的证明。这个证明可能是本科生最容易理解的。该证明依赖于*高斯引理*，这在练习 11 中讨论。

现在让我们将互反律应用于我们的问题。

$$\left(\frac{3}{p}\right) = \begin{cases} \left(\frac{p}{3}\right) & \text{如果 } p \equiv 1 \pmod{4} \\ -\left(\frac{p}{3}\right) & \text{如果 } p \equiv 3 \pmod{4} \end{cases} \quad \text{（使用二次互反律）}$$

$$= \begin{cases} 1 & \text{如果 } p \equiv 1 \pmod{3} \text{ 且 } p \equiv 1 \pmod{4} \\ -1 & \text{如果 } p \equiv 2 \pmod{3} \text{ 且 } p \equiv 1 \pmod{4} \\ -1 & \text{如果 } p \equiv 1 \pmod{3} \text{ 且 } p \equiv 3 \pmod{4} \\ 1 & \text{如果 } p \equiv 2 \pmod{3} \text{ 且 } p \equiv 3 \pmod{4} \end{cases} \quad \text{（使用公式 6.20）}$$

$$= \begin{cases} 1 & \text{如果 } p \equiv 1 \pmod{12} \\ -1 & \text{如果 } p \equiv 5 \pmod{12} \\ -1 & \text{如果 } p \equiv 7 \pmod{12} \\ 1 & \text{如果 } p \equiv 11 \pmod{12} \end{cases} \quad \text{（使用中国剩余定理）}$$

$$= \begin{cases} 1 & \text{如果 } p \equiv 1 \text{ 或 } p \equiv 11 \pmod{12} \\ -1 & \text{如果 } p \equiv 5 \text{ 或 } p \equiv 7 \pmod{12}. \end{cases}$$

你应该将这个结果与图 6.12 上表的最后一行进行核对。

#### 讨论

- 让我们来证明之前提到的这个观察结果。

**引理：** 设 $p$ 为一个奇素数。那么列表
$$1, 2, \dots, p-1$$
中的数字有一半是 $p$ 的二次剩余。

*证明：* 注意对于所有 $a \in \mathbb{Z}$，我们有恒等式
$$(p-a)^2 = a^2 \pmod{p}. \tag{6.22}$$

令 $a = 1, 2, \dots, (p-1)/2$，我们得到 $(p-1)/2$ 个 $a^2$ 的值。接下来需要证明这些 $a^2$ 的值在模 $p$ 意义下互不相同。
从集合 $S = \{1, 2, \dots, (p-1)/2\}$ 中取 $a_1$ 和 $a_2$。假设 $a_1^2 = a_2^2 \pmod{p}$ 但 $a_1 \neq a_2 \pmod{p}$。那么 $(a_1-a_2)(a_1+a_2) = 0 \pmod{p}$，由此我们得出 $a_1 + a_2 = 0 \pmod{p}$。换句话说，$a_1 + a_2$ 是 $p$ 的倍数。但这是不可能的，因为 $0 < a_i < p/2$，因此 $0 < a_1 + a_2 < p$。
因此，当 $S$ 的所有元素被平方时，结果是 $(p-1)/2$ 个不同的模 $p$ 整数。于是，我们有 $(p-1)/2$ 个二次剩余。
这解释了为什么我们得到了 17 的 8 个二次剩余（在公式 6.20 下方）。事实上，恒等式 6.22 也解释了为什么二次剩余关于列表 (6.21) 的中点对称排列。

- **欧拉判别法。** 上面的引理只告诉我们 $p$ 有 $(p-1)/2$ 个二次剩余，但没有告诉我们*哪些*整数是二次剩余。下面的结果给了我们更多线索。

**定理 6.11（欧拉判别法）** 设 $p$ 为一个奇素数且 $a \neq 0 \pmod{p}$。那么，
$$\left(\frac{a}{p}\right) = a^{\frac{p-1}{2}} \pmod{p}.$$
因此，如果 $a^{\frac{p-1}{2}} = 1 \pmod{p}$，则 $a$ 是一个二次剩余。尝试使用图 6.12 表格中的任何条目来验证这个结果。

### 6.9 初等数论 III：二次剩余与互反律

```python
# legendre.ipynb (用于绘制图 6.12)

import numpy as np
import matplotlib.pyplot as plt
from sympy import sieve
from sympy.ntheory import legendre_symbol
%matplotlib
```

```python
# 用于生成素数
# 用于计算勒让德符号

# 用户指定此数字
# L = 从 3 到 Pmax 的所有素数列表

Pmax = 85
L = list(sieve.primerange(3, Pmax))
```

```python
# 计算每个条目的勒让德符号

f = lambda i, j: legendre_symbol(L[i], L[j])
```

```python
# 生成符号数组 (p/q)

array = np.fromfunction(np.vectorize(f),
                       (len(L), len(L)), dtype=int)
```

```python
# 这 3 行将 L 的额外一行和一列附加到数组上，
# 作为 x 和 y 轴上的标签。数字 2
# 充当原点，稍后将被替换。

array = np.vstack((L, array))
u = [2] + L
array = np.column_stack((u, array))
```

```python
# 将数组显示为彩色表格。
# terrain 色图是成功的关键。

plt.imshow(array, cmap='terrain',
           vmin=-1, vmax=2, origin='lower')
```

```python
# 标记表格中的每个条目
# 原点

for ind, x in np.ndenumerate(array):
    if x == 2:
        plt.text(s='p/q', x=0, y=0,
                 va='center', ha='center', fontsize=7)
    else:
        plt.text(s=str(x),
                 x=ind[1], y=ind[0],
                 va='center', ha='center', fontsize=7)
```

```python
# 表格中的其他位置

plt.title('Legendre symbols', fontsize=10)
plt.axis('off')
plt.show()
```

### 6.10 解析数论 I：素数定理

> 定义*素数计数函数* $\pi(x)$ 为小于或等于 $x$ 的素数个数。
对于大的 $x$，已证明 $\pi(x)$ 具有以下渐近形式。

a) $\pi(x) \sim \frac{x}{\ln x}$,

b) $\pi(x) \sim \text{Li}(x) := \int_2^x \frac{dt}{\ln t}$.

（其中 $f(x) \sim g(x)$ 表示 $f$ 和 $g$ 渐近相等，*即* $\lim_{x \to \infty} f(x)/g(x) = 1$）。
研究这些表达式的准确性。

这些结果统称为*素数定理*（PNT）。素数定理于 1896 年由 *Jacques Hadamard*（1865–1963）和 *Charles Jean de la Vallée Poussin*（1866–1962）独立证明，尽管高斯在大约一个世纪前就已经知道了这个结果。

素数计数函数 $\pi(x)$ 是解析数论中众多重要的数论函数之一。这是 $x$ 最大到 100 时 $\pi(x)$ 的图。例如，我们可以看到小于 100 的素数有 25 个。

![](img/3b19ef036102b26c72fe818c2c2f6c91_345_0.png)

在 SymPy 中，我们可以使用下面的语法计算，例如 $\pi(100)$。

```python
from sympy import primepi
primepi(100)
```

素数定理预测了当 $x$ 很大时 $\pi(x)$ 的行为，像图 6.13 这样的线性图不会非常有用。在图 6.14（上图）中，我们在对数尺度上绘制了 $x$ 最大到 $10^8$ 的 $\pi(x)$，以及素数定理的估计值 (a) 和 (b)。在这个定义域上，它们似乎都吻合得很好。进一步增加 $x$，你会开始注意到 SymPy 计算 $\pi(x)$ 所需时间呈指数级增长。$\pi(x)$ 的最新计算进展可以在 OEIS 网站$^7$上找到。

让我们研究一下比值的图：

$$\frac{\pi(x)}{x/\ln x} \quad \text{和} \quad \frac{\pi(x)}{\text{Li}(x)}.$$
（图 6.14 的中图）。当 $x \to \infty$ 时，两个比值似乎都趋近于 1（这正是素数定理所预测的），但 $\pi(x)/\text{Li}(x)$ 似乎更快地收敛到 1。

从这个中图，我们还可以推断出
$$\pi(x) > \frac{x}{\ln x}, \quad x \in (10, 10^8). \tag{6.23}$$

事实上，这个不等式对所有 $x > 10$ 都成立。关于这个以及其他相关估计（包括素数定理）的证明，请参见 [63]。我们还可以看到
$$\pi(x) < \text{Li}(x), \quad x \in (10, 10^8).$$

然而，这并不总是成立。大量的计算表明，当 $x$ *非常*大时（数量级为 $10^{316}$ [22, 39]），$\pi(x)$ 可能超过 $\text{Li}(x)$。有趣的是，已经证明$^8$ $\text{Li}(x) - \pi(x)$ 会无限多次改变符号！

最后，让我们看看两个估计值的差：
$$\pi(x) - \frac{x}{\ln x} \quad \text{和} \quad \text{Li}(x) - \pi(x).$$

（图 6.14 的下图）。一个常见的误解是说如果 $f(x)/g(x) \to 1$，那么 $f(x) - g(x) \to 0$。你可以看到对于我们的函数来说并非如此。（你能想到一个更简单的反例吗？）你可以看到差值在增长，但如上所述，对于无限多个非常大的 $x$ 值，图形 $\text{Li}(x) - \pi(x)$ 会下降到 $x$ 轴以下（然后又上升到其上方）。

总之，素数定理给出了素数分布与对数之间一个迷人且或许出乎意料的联系。从素数定理中得出的一个特别有用的结论是，当 $n$ 很大时，第 $n$ 个素数的大小大约是
$$p_n \approx n \ln n.$$
（素数定理的另一种形式在练习 12 中讨论。）

$^7$ https://oeis.org/A006880
$^8$ 见 J. E. Littlewood 1914 年的论文 *Sur la distribution des nombres premiers*，该论文在线原始期刊的第 1868 页：https://archive.org/details/comptesrendusheb158acad

![](img/3b19ef036102b26c72fe818c2c2f6c91_347_0.png)

图 6.14：素数定理的图解说明。*上图*：$\pi(x)$、$x/\ln x$ 和 $\mathrm{Li}(x) = \int_2^x \mathrm{d}t/t$ 对 $x$ 进行对数绘图。*中图*：比值 $\pi(x)/(x/\ln x)$ 和 $\pi(x)/\mathrm{Li}(x)$ 在 $x$ 很大时都趋近于 1。*下图*：差值 $\pi(x) - x/\ln x$ 和 $\mathrm{Li}(x) - \pi(x)$ 以不同的速率增长。

### 6.10 解析数论 I：素数定理

#### 讨论

- **素数的无限性。** 不等式 $\pi(x) > x/\ln x$（对 $x > 10$ 成立）意味着有无限多个素数（因为 $\lim_{x\to\infty} \frac{x}{\ln x} = \infty$）。素数有无限多个这一事实早在公元前 300 年左右就由欧几里得证明了。关于素数无限性的各种有趣证明可以在 [4] 的第一章中找到——这是一本非常值得一读的书。
- **计算机与素数。** 计算机已成为理解素数不可或缺的一部分。例如，最大的素数继续由计算机发现$^9$，而像“$\pi(x)$ 何时超过 $\text{Li}(x)$？”这样的问题当然需要密集的计算和巧妙算法的使用。关于这个被称为*计算数论*的研究领域的优秀入门介绍，请参见 [49]。
数论中的重大问题继续用计算机进行探索，其中可能包括最大的那个——*黎曼猜想*，我们稍后会提到。

```python
# pnt.ipynb (用于绘制图 6.14 的中图)

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad
from sympy import primepi
%matplotlib

Nmin, Nmax = 1e1, 1e8

Nlist = np.logspace(np.log10(Nmin),
                    np.log10(Nmax), 300)

P = [primepi(n) for n in Nlist]

def li(x):
    X, err = quad(lambda t: 1/np.log(t), 2, x)
    return X

Li = np.vectorize(li)

PNT1 = Nlist/(np.log(Nlist))

PNT2 = Li(Nlist)

err1 = P/PNT1
err2 = P/PNT2

plt.semilogx(Nlist, err1,
             Nlist, err2,
             Nlist, np.ones_like(Nlist), 'k--')
plt.xlim(Nmin, Nmax)
plt.grid('on')
plt.xlabel('x')
plt.legend([r'$\pi(x)/(x/\ln x)$',
            r'$\pi(x)/\text{Li}(x)$'])
plt.show()
```

$^9$ 你也可以在 https://www.mersenne.org 加入搜索。

### 6.11 解析数论 II：黎曼ζ函数

> 绘制实数 $s \in \mathbb{R}$ 上的黎曼ζ函数 $\zeta(s)$ 图像。

伯恩哈德·黎曼（1826–1866）是一位德国数学家，在分析学、微分几何和数论领域做出了开创性的工作。作为高斯的学生，黎曼也为爱因斯坦的广义相对论奠定了数学基础。他去世时年仅39岁。

黎曼最著名的数学成果之一是将*ζ函数*

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}, \quad \text{Re}(s) > 1, \qquad (6.24)$$

（此前欧拉已研究过）推广到复数域。本节我们将重点讨论 $s$ 为实数的情况。复数 $s$ 的情况将在下一节讨论。

#### 区域 $s > 1$

级数 (6.24) 在 $s > 1$ 时收敛（这是 §1.4 中讨论的 $p$-级数）。该区域上 $\zeta(s)$ 的图像绘制在图 6.15（顶部面板）中。面板 A 放大了区域 $[2, 6]$，面板 B 显示了 $s = 1$ 附近的对数坐标图。

为了绘制这些图像，我们使用 SciPy 来计算 $\zeta(s)$。SymPy 也可以给出 $\zeta(s)$ 的精确表达式（如果已知的话）。

| 使用 SciPy 和 SymPy 计算ζ函数 |
| :--- |
| 使用 SciPy<br>输出：[1.0173430619844492, 1.2020569031595942] | from scipy.special import zeta<br>[zeta(6), zeta(3)] |
| 使用 SymPy<br>输出：$\left[\frac{\pi^6}{945}, \zeta(3)\right]$ | from sympy import zeta<br>[zeta(6), zeta(3)] |

让我们记录下对图 (A) 的一些观察。我们将在讨论过程中阐述并证明其中一些观察结果。

**A1** 对于 $s > 1$，$\zeta$ 是一个递减函数。你甚至可以从图 (A) 中推测出

$$\lim_{s \to \infty} \zeta(s) = 1.$$

这是合理的，因为对于较大的 $s$，级数 (6.24) 看起来像 $1 + (\text{小的贡献项})$。

![](img/3b19ef036102b26c72fe818c2c2f6c91_350_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_350_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_350_2.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_350_3.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_350_4.png)

图 6.15：实数轴上的黎曼ζ函数 ζ。面板 (A)–(D) 放大了顶部图像的不同部分。文中讨论了每张图像的关键观察结果。

**A2** 我们证明了（使用第2章的傅里叶级数和帕塞瓦尔定理）$\zeta(2) = \pi^2/6$（§2.9）和 $\zeta(4) = \pi^4/90$（练习14）。类似的技术表明 $\zeta(6) = \pi^6/945$。我们可以继续使用这种技术来获得任何正偶数处的 $\zeta$ 值。事实上，欧拉证明了

$$\zeta(2n) = (-1)^{n+1} \frac{(2\pi)^{2n}}{2(2n)!} B_{2n}, \tag{6.25}$$

其中 $B_{2n}$ 是*伯努利数*，可以从级数展开式计算得出

$$\frac{x}{e^x - 1} = \sum_{k=0}^{\infty} \frac{B_k}{k!} x^k.$$

我们可以让 SymPy 进行展开，然后手动提取伯努利数。

```
使用 SymPy 进行幂级数展开
import sympy as sp
x = sp.symbols('x')
f = x/(sp.exp(x)-1)
sp.series(f, x, n=10)

输出：$1 - \frac{x}{2} + \frac{x^2}{12} - \frac{x^4}{720} + \frac{x^6}{30240} - \frac{x^8}{1209600} + O(x^{10})$
```

或者，SymPy 可以直接给出伯努利数。

```
[sp.bernoulli(n) for n in range(10)]

输出：$[1, -1/2, 1/6, 0, -1/30, 0, 1/42, 0, -1/30, 0]$
```

注意 $B_{\text{奇数} \ge 3} = 0$。

**A3** $\zeta(3) \approx 1.202057$
与 $\zeta(2n)$（它们都是 $\pi^{2n}$ 的有理倍数）不同，对于给定的正奇数，$\zeta$ 值是有理数还是无理数仍然未知，$\zeta(3)$ 是一个例外。法国数学家*罗杰·阿佩里*（1916–1994）证明了 $\zeta(3)$ 是无理数。

#### 区域 $s = 1$ 附近

**B1** 在 $\zeta$ 的图像中（图 6.15 的顶部面板），我们看到在 $s = 1$ 处有一条垂直渐近线，它看起来非常像 $f(s) = \frac{1}{s-1}$ 在 $s = 1$ 处的渐近线。
如果 $\zeta$ 在 $s = 1$ 处的渐近线行为确实类似于 $\frac{1}{s-1}$，那么将 $\zeta$ 乘以 $(s - 1)$ 将消除奇点，*即* $y = (s - 1)\zeta(s)$ 的图像将没有渐近线。事实上，图 6.16 中的图像表明情况确实如此。

![](img/3b19ef036102b26c72fe818c2c2f6c91_352_0.png)

图 6.16：函数 $y = (s - 1)\zeta(s)$ 的图像，表明 $s = 1$ 处的奇点已被消除。

当然，Python 并没有精确计算 $s = 1$ 处的 $y = (s - 1)\zeta(s)$（这会产生 NaN），但在 1 附近计算 $y(s)$ 表明 $\lim_{s=1} y(s) = 1$。此外，$y = (s - 1)\zeta(s)$ 的图像在 $\mathbb{R}$ 上处处看起来光滑（可微）。这表明 $y$ 可以在 $s = 1$ 附近表示为幂级数。

$$y(s) := (s - 1)\zeta(s) = a_0 + a_1(s - 1) + a_2(s - 1)^2 + a_3(s - 1)^3 + \cdots$$

由于 $\lim_{s \to 1} y(s) = 1$，我们有 $a_0 = 1$，我们可以将 $s = 1$ 附近的ζ函数写为幂级数

$$\zeta(s) = \frac{1}{s - 1} + a_1 + a_2(s - 1) + a_3(s - 1)^2 + \cdots$$

用复分析的语言来说，我们说ζ函数在 $s = 1$ 处有一个*简单极点*。在 $s = 1$ 附近（$s$ 甚至可以是复数），可以证明（在复分析课程中）ζ函数可以表示为

$$\zeta(s) = \frac{1}{s - 1} + \sum_{n=0}^{\infty} \frac{\gamma_n}{n!} (1 - s)^n, \qquad (6.26)$$

其中系数 $\gamma_n$ 称为*斯蒂尔切斯常数*（其中 $\gamma_0 = \gamma$，即欧拉-马斯刻若尼常数）。像 (6.26) 这样的级数称为*洛朗级数*（泰勒级数在复数域上的推广，包含负次数项）。

**B2** 图 6.15 (B) 显示了 $\zeta$ 在渐近线右侧附近的行为（绘制在对数坐标上）。在 $s - 1$ 较小的区域上可以看到一条直线。这条直线非常整齐地穿过所有网格点，因此我们可以推断出关系

$$\zeta(10^{-k} + 1) \approx 10^k, \quad k \in \mathbb{N}$$

我们现在可以理解，这仅仅是洛朗展开式 (6.26) 在 $s = 10^{-k} + 1$ 时的直接结果。当我们接近 $s = 1$ 时，右边的第一项占主导地位。思考一下在渐近线的另一侧你会看到什么，*即*如果在对数坐标上绘制 $\zeta(s)$ 对 $1 - s$ 的图像（练习13b）。

## 区域 $0 \leq s < 1$

区域 $0 \leq s < 1$ 对于ζ函数来说是一个重要的区域：它是复平面中*临界带* $\{s + it, s \in [0, 1], t \in \mathbb{R}\}$ 的一个子集。临界带在下一节讨论的黎曼猜想中起着关键作用。现在，让我们探索实数段 $s \in [0, 1)$ 上的 $\zeta$。

以下是对图 6.15 (C) 的一些观察：

**C1** 函数 $\zeta$ 在区间 $[0, 1)$ 上是递减的。

但是等等——如果幂级数 (6.24) 只对 $s > 1$ 有效，那么如何在区域 $[0, 1)$ 上计算 $\zeta(s)$ 呢？思路是推导出一个完全不同的、在此区域上有效的表达式。

首先，考虑恒等式 $1 + (-1)^n = 2$（如果 $n$ 是偶数，否则为 0）。将每一项除以 $n^s$ 并对 $n$ 求和，我们得到

$$\sum_{n=1}^{\infty} \frac{1}{n^s} + \sum_{n=1}^{\infty} \frac{(-1)^n}{n^s} = \sum_{n=1}^{\infty} \frac{2}{(2n)^s}$$
$$\implies \zeta(s) + \sum_{n=1}^{\infty} \frac{(-1)^n}{n^s} = 2^{1-s} \zeta(s)$$
$$\implies \zeta(s) = \frac{1}{1 - 2^{1-s}} \sum_{n=1}^{\infty} \frac{(-1)^{n+1}}{n^s}, \quad s > 0. \tag{6.27}$$

右边的交错级数（称为*狄利克雷η函数*）对于 $s > 0$ 收敛（这可以使用*交错级数判别法*验证）。

在复分析中，这种函数定义域的扩展称为*解析延拓*。

技术说明：虽然理论上级数 (6.27) 对 $s > 0$ 成立，但收敛速度非常慢，特别是在 $s = 0$ 附近。在实践中，通常使用其他形式的解析延拓（练习15）。

**C2** $\zeta(0) = -\frac{1}{2}$。注意！

**不要写：** $1 + 1 + 1 + \cdots = -\frac{1}{2}$，

因为幂级数表达式 (6.24) 在这里不适用（(6.27) 也不适用）。我们接下来将看到为什么 $\zeta(0) = -\frac{1}{2}$。

#### 区域 $s < 0$

解析延拓到区域 $s < 0$ 表明

$$\zeta(s) = 2^s \pi^{s-1} \sin \frac{\pi s}{2} \Gamma(1-s) \zeta(1-s), \quad s < 0, \tag{6.28}$$

这是黎曼证明的，但欧拉在一个世纪前就猜想出来了（参见 [15] 了解欧拉的论证思路）。方程 6.28 称为ζ函数的*函数方程*。

在 (6.28) 中，$\Gamma$ 是由以下定义的*伽马函数*

### 6.11 解析数论 II：黎曼ζ函数

$$\Gamma(s) = \int_0^\infty t^{s-1} e^{-t} \, dt, \quad s > 0, \tag{6.29}$$

并通过其自身的函数方程解析延拓到 $s < 0$：

$$\Gamma(1-s)\Gamma(s) = \frac{\pi}{\sin \pi s}, \quad s \notin \mathbb{Z}. \tag{6.30}$$

伽马函数满足 $\Gamma(n) = (n-1)!$，其中 $n \in \mathbb{N}$ 为整数。因此，伽马函数被称为将阶乘从整数扩展到实数。

以下是如何在 SciPy 和 SymPy 中计算伽马函数。更多关于伽马函数的内容见练习 14。

| 使用 SciPy 和 SymPy 计算伽马函数 |
| :--- |
| 使用 SciPy<br>输出：[6.0, 0.8862269254527579] | from scipy.special import gamma<br>[gamma(4), gamma(3/2)] |
| 使用 SymPy<br>输出：$\left[6, \frac{\sqrt{\pi}}{2}\right]$ | from sympy import gamma, S<br>[gamma(4), gamma(S(3)/2)] |

尽管 $\zeta$ 的函数方程 (6.28) 在 $s = 0$ 处不成立，但我们可以研究 $s \to 0$ 时的极限。等式右边包含项 $\zeta(1-s)$，在 $s = 0$ 附近可以用洛朗级数 (6.26) 替换：

$$\zeta(1-s) = -\frac{1}{s} + O(1).$$

利用函数方程，我们有

$$\begin{aligned}
\lim_{s \to 0} \zeta(s) &= \frac{1}{\pi} \lim_{s \to 0} \sin\left(\frac{\pi s}{2}\right) \Gamma(1-s) \left(-\frac{1}{s} + O(1)\right) \\
&= -\frac{1}{2} \lim_{s \to 0} \frac{\sin(\pi s/2)}{\pi s/2} \\
&= -\frac{1}{2}
\end{aligned}$$

其中我们使用了 $\Gamma(1) = 1$ 和恒等式 $\lim_{x \to 0} \sin x/x = 1$。这证明了观察 C2。

最后，让我们对图 6.15 (D) 进行一些观察，该图显示了定义域 $[-10, -1]$ 上的ζ函数。

**D1** $\zeta(-1) = -\frac{1}{12}$。

这可以通过将 $s = -1$ 代入函数方程得到：

$$\zeta(-1) = -\frac{1}{2\pi^2} \Gamma(2)\zeta(2) = -\frac{1}{12}.$$

你可能在网上某处见过下面这个引人注目的等式。但要小心！

**不要写：** $1 + 2 + 3 + \cdots = -\frac{1}{12}$。

这种“等式”是无意义的，因为ζ函数在此定义域上不采用幂级数形式 (6.24)。你可能见过的任何“推导”通常都是基于对发散级数的随意处理。

**D2** 对于所有 $n \in \mathbb{N}$，$\zeta(-2n) = 0$。

将 $s = -2n$ 代入函数方程即可立即得到。这些被称为ζ函数的*平凡零点*。在临界带中还有其他（非平凡）零点，我们将在下一节中探讨。

**D3** 当 $s < 0$ 的绝对值增大时，$\zeta$ 的振荡幅度也随之增大。当 $s \to -\infty$ 时，它发散。

这也可以用函数方程来解释。利用结果 $\lim_{s \to \infty} \zeta(s) = 1$，可以得出当 $s \to -\infty$ 时，$\zeta$ 具有以下渐近形式（忽略常数）：

$$\zeta(s) \sim \frac{\Gamma(1-s)}{(2\pi)^{-s}} \sin \frac{\pi s}{2}.$$

$\Gamma(1-s)$ 的增长速度比 $(2\pi)^{-s}$ 快（前者增长如阶乘），因此正弦项的系数随着 $s \to -\infty$ 而无界增长。这导致当 $s \to -\infty$ 时振荡被放大。

**讨论**

-   **复分析。** 尽管我们在本节中没有处理复数，但我们确实触及了一些复分析特有的主题，即极点、可去奇点、洛朗级数和解析延拓。一门复分析课程（通常在二年级或三年级）将揭示复函数的迷人世界。对于那些迫不及待的人，有很多优秀的复分析入门教材。这里推荐几本：[3, 16, 172, 191]。

-   **素数与ζ函数** 通过 *欧拉乘积* 相关联：

$$\zeta(s) = \prod_{p \text{ prime}} (1 - p^{-s})^{-1}, \quad s > 1. \tag{6.31}$$

以下是一个启发式论证，说明为什么这个等式成立。右边乘积中的每一项都是一个几何级数的无穷和：

$$\frac{1}{1 - p^{-s}} = 1 + \frac{1}{p^s} + \frac{1}{p^{2s}} + \frac{1}{p^{3s}} + \cdots$$

对所有素数 $p = 2, 3, 5, \ldots$ 取右边的乘积，我们得到：

$$\left(1 + \frac{1}{2^s} + \frac{1}{2^{2s}} + \cdots\right) \left(1 + \frac{1}{3^s} + \frac{1}{3^{2s}} + \cdots\right) \left(1 + \frac{1}{5^s} + \frac{1}{5^{2s}} + \cdots\right).$$

如果我们展开这些乘法中的所有括号，我们将得到：

$$1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{2^{2s}} + \frac{1}{5^s} + \frac{1}{2^s 3^s} + \cdots = \sum_{n=1}^{\infty} \frac{1}{n^s},$$

其中我们使用了算术基本定理。

作为额外收获，从 $\zeta(s) \to \infty$ 当 $s \to 1$ 这一事实，我们可以推断出素数有无穷多个。

关于欧拉在ζ函数方面的工作，一篇非常易读且易于理解的概述可以在 [15] 中找到。

在下一节中，我们将继续探索ζ函数，并揭示其与素数的更多联系。

### 6.12 解析数论 III：黎曼猜想

> 定位黎曼ζ函数的前10个非平凡零点。

本节需要复数的基本知识。
让我们将ζ函数视为一个从二维定义域（复平面 $\mathbb{C}$ 的子集）到二维值域 $\mathbb{C}$ 的映射 $\zeta$。
复数 $s$ 的ζ函数 $\zeta(s)$ 在不同的定义域上具有不同的解析延拓（就像上一节讨论的实数 $s$ 版本一样）。

-   幂级数形式
$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}, \quad \text{Re}(s) > 1. \tag{6.32}$$
-   交错级数（狄利克雷η函数）形式
$$\zeta(s) = \frac{1}{1 - 2^{1-s}} \sum_{n=1}^{\infty} \frac{(-1)^{n+1}}{n^s}, \quad \text{Re}(s) > 0. \tag{6.33}$$
-   通过函数方程解析延拓到 $\text{Re}(s) < 0$
$$\zeta(s) = 2^s \pi^{s-1} \sin \frac{\pi s}{2} \Gamma(1-s) \zeta(1-s), \quad \text{Re}(s) < 0. \tag{6.34}$$

就 Python 而言，SciPy 的 `zeta`（在撰写本文时）无法处理复数参数。然而，SymPy 的 `zeta` 可以。以下是如何计算 $\zeta(\pm i)$。

```python
from sympy import zeta
print(f'zeta(i) ={complex(zeta(1j))}')
print(f'zeta(-i)={complex(zeta(-1j))}')
```

这将给出以下输出。

```
zeta(i) =(0.0033002236853241027-0.4181554491413217j)
zeta(-i)=(0.0033002236853241027+0.4181554491413217j)
```

你可能会怀疑
$$\zeta(\bar{s}) = \overline{\zeta(s)} \tag{6.35}$$

即复共轭可以“从参数中提出来”。确实，这是正确的，尽管证明需要一些高等复分析$^{10}$。关键在于，我们只需要研究 $\zeta$ 如何映射复平面的上半部分 $\text{Im}(s) \ge 0$。定义域 $\text{Im}(s) < 0$ 的映射则完全由方程 6.35 决定。

一个有趣的问题是，映射 $\zeta$ 的零点在哪里？换句话说，我们想找到所有满足 $\zeta(s) = 0$ 的 $s \in \mathbb{C}$。我们在上一节中已经找到了平凡零点 $s = -2n, n \in \mathbb{N}$。还有其他零点吗？

一种粗略定位零点位置的方法是在复平面上绘制 $s$ 的振幅 $|\zeta(s)|$。可以将其绘制为热图，如图 6.17 所示（练习 16 讨论了如何生成此图）。我们在平凡零点 $z = -2$ 附近看到一个暗区。此外，我们看到一些可疑的暗点，其振幅接近于零。在这个绘图窗口（$0 \le \text{Im}(s) < 50$）中，我们看到 10 个潜在的非平凡零点。放大图形可以发现，这些暗点都出现在 $\text{Re}(s)$ 大约为 $1/2$ 的地方。

![](img/3b19ef036102b26c72fe818c2c2f6c91_357_0.png)

图 6.17：$|\zeta(s)|$ 的热图。10 条深色水平条纹对应于区域 $0 < \text{Im}(s) < 50$ 中 $\zeta(s)$ 的 10 个非平凡零点。在平凡零点 $z = -2$ 周围也有一个暗区。

所有非平凡零点都位于临界带 $0 \le \text{Re}(s) \le 1$ 内（这由欧拉乘积公式 6.31 和函数方程 6.34 得出）。黎曼更进一步，提出了以下猜想。

> **黎曼猜想：** *$\zeta(s)$ 的所有非平凡零点都位于直线 $\text{Re}(s) = 1/2$ 上。*

黎曼猜想是数学中最引人入胜的未解决问题之一，它既出现在大卫·希尔伯特著名的 23 个问题列表$^{11}$中，也出现在克莱数学研究所的千禧年大奖难题列表$^{12}$中。我们稍后将讨论其一些深远的影响。

既然我们大致知道非平凡零点的位置，让我们以更高的分辨率来定位它们。假设我们接受黎曼猜想，我们可以问，直线 $\text{Re}(s) = 1/2$ 在ζ函数映射下的像是什么？和以前一样，我们只需要考虑 $\text{Im}(s) \ge 0$ 的那部分直线，因为从方程 6.35 可以看出，如果 $s$ 是 $\zeta$ 的零点，那么其共轭 $\bar{s}$ 也是。

与其简单地绘制直线 $\text{Re}(s) = 1/2$ 的像（正如你将看到的，它最终是一个复杂的圆形漩涡），不如创建一个动画，展示当我们沿着直线 $\frac{1}{2} + it$ 向上移动时（其中 $t$ 从 0 增加到 50）的实时映射。

代码 `zetaanim.ipynb` 生成此动画，图 6.18 显示了动画中的三帧。每对图形显示了定义域（左）和在ζ. 动画显示，当 Im(s) ∈ [0, 50] 时，ζ(s) 经过零点 10 次（请边看边数！），这对应于热图（图 6.17）中的 10 个暗点。该动画为我们提供了 10 个非平凡零点，精确到若干位小数（取决于动画的分辨率）。你可以验证它们都与表 6.5¹³ 中显示的已知结果一致。

| 零点序号 | 虚部（4位小数） |
| :--- | :--- |
| 1 | 14.1347 |
| 2 | 21.0220 |
| 3 | 25.0109 |
| 4 | 30.4249 |
| 5 | 32.9351 |
| 6 | 37.5862 |
| 7 | 40.9187 |
| 8 | 43.3271 |
| 9 | 48.0052 |
| 10 | 49.7738 |

表 6.5：ζ(s) 的前 10 个非平凡零点，其中 s = 1/2 + it。第二列给出了 t 的值，精确到 4 位小数。

#### 讨论

- **黎曼猜想与素数。** 黎曼猜想的一个关键推论是，素数定理（§6.10）可以更精确地表述为

$$|\pi(x) - \text{Li}(x)| = O(\sqrt{x} \ln x).$$

这已由瑞典数学家 Helge von Koch（1870–1924）（以科赫雪花闻名）证明。更精确地说，在黎曼猜想假设下，素数定理也可以表述为

$$|\pi(x) - \text{Li}(x)| < \sqrt{x} \ln x, \quad x \geq 2.01,$$

（详见 [49]）。黎曼猜想的另一个推论是，两个连续素数 $p_n$ 和 $p_{n+1}$ 之间的间隔满足 [48]

$$p_{n+1} - p_n = O(\sqrt{p_n} \ln p_n).$$

简而言之，黎曼猜想让我们对素数的分布以及素数之间的间隔有了很好的理解。参考文献 [47, 142] 是关于黎曼猜想及其与素数联系的优秀入门综述¹⁴。

- **黎曼猜想的计算机验证。** 迄今为止，已验证了数十亿个 ζ(s) 的零点都位于直线 Re(s) = 1/2 上（例如 [166]）。用于计算零点的数值技术（例如广泛使用的 Odlyzko-Schönhage 算法和 Riemann-Siegel 算法）本身就很有趣。关于与黎曼猜想相关的计算技术的综述可以在 [30, 95] 中找到。

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_2.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_3.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_4.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_359_5.png)

图 6.18：由 zetaanim.ipynb 生成的动画中的三帧。每对图显示了黎曼-泽塔函数 $z \mapsto \zeta(z)$ 在复平面上的定义域（左）和像（右）。定义域是直线 $\frac{1}{2} + it$，其中 $t$ 从 0 增加到 50。在此动画中，像曲线经过零点 10 次。

### 6.12 解析数论 III：黎曼猜想

347

```
zetaanim.ipynb (用于生成图 6.18 所示的动画)
```

使用 SymPy 计算 ζ(z)

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
from sympy import zeta
%matplotlib
```

ζ 的定义域 = ℂ 中的线段
从 z = ½ 到 ½ + 50i
定义域的实部列表
和定义域的虚部列表
ζ 下像的实部列表
和像的虚部列表

```
Tmax = 50
T = np.linspace(0, Tmax, 1000)
Z = [0.5 + t*1j for t in T]
Dom_r = np.real(Z)
Dom_i = np.imag(Z)
Img_r = []
Img_i = []
```

应用复映射 ζ
将结果存储在 2 个列表中

```
for z in Z:
    fz = complex(zeta(z))
    Img_r.append(np.real(fz))
    Img_i.append(np.imag(fz))
```

我们将并排绘制 2 个图形
稍微增大字体大小
左图（定义域）的模板：
1) 轨迹（线段）为蓝色
2) 当前点 z（红点）
3) 当前 z 值（一个复数）
4) 文本显示的位置

```
fig,(ax1,ax2)=plt.subplots(1,2,figsize=(12,4))
plt.rcParams.update({'font.size': 16})

curve1, = ax1.plot([],[], 'b', markersize=3)
dot1, = ax1.plot([],[],'ro', markersize=6)
text1 = 'z=%.1f +(% .4f)i'
tit1 = ax1.text(0.27, 1.03*Tmax,'')
ax1.set_ylim(-0.5, 0.5+Tmax)
ax1.set_xlim(0, 1)
ax1.grid('on')
```

右图（像）的类似模板
如果更改 Tmax 或定义域，可能需要调整这些值

```
curve2, = ax2.plot([],[], 'b', markersize=3)
dot2, = ax2.plot([],[],'ro', markersize=6)
text2 = 'zeta(z)=%.4f +(% .4f)i'
tit2 = ax2.text(-1.2, 3.1,'')
ax2.set_ylim(-3, 3)
ax2.set_xlim(-2, 4)
ax2.grid('on')
```

在第 i 帧中，绘制这些：
ℂ 中定义域的轨迹
ℂ 中像的轨迹
z 作为一个点
ζ(z) 作为一个点
显示 z 值
显示 ζ(z) 值

```
def animate_frame(i, Dom_r,Dom_i,Img_r,Img_i):
    curve1.set_data(Dom_r[:i], Dom_i[:i])
    curve2.set_data(Img_r[:i], Img_i[:i])
    dot1.set_data(Dom_r[i], Dom_i[i])
    dot2.set_data(Img_r[i], Img_i[i])
    tit1.set_text(text1 % (Dom_r[i],Dom_i[i]))
    tit2.set_text(text2 % (Img_r[i],Img_i[i]))
    return curve1,curve2, dot1,dot2, tit1,tit2
```

动画化定义域及其像
多少帧？
帧与帧之间的微秒数？

```
ani = FuncAnimation(fig, animate_frame,
    fargs=(Dom_r, Dom_i, Img_r, Img_i),
    frames = len(T),
    interval = 20)

plt.show()
```

### 6.13 练习

1. （埃拉托斯特尼筛法）SymPy 生成从 2 到 $N$ 的素数列表需要多长时间？将所需时间（以秒为单位）与 $N$（最高到 $10^8$）作图（对数坐标）。你应该发现所需时间呈指数增长。
建议：SymPy 的筛法会存储之前的结果。要重置筛法，请使用 `sieve._reset()`。
要计时代码，请参阅 §5.4 中的 `solvetimes.ipynb`。

2. （原根）
    a. 给定一个整数 $n \geq 2$，生成一个与 $n$ 互质的整数列表。尝试使用列表推导式来完成此操作。
    b. 设 $n \geq 2$ 为整数。设 $a$ 与 $n$ 互质。
        编写一个代码来确定 $a$ 是否是循环群 $(\mathbb{Z}_n^*, \times)$ 的生成元。
        建议：将集合 $\langle a \rangle$ 生成为一个 Python 集合对象。然后测试该集合是否等于 $G$。
    c. 编写一个代码来找到循环群 $(\mathbb{Z}_n^*, \times)$ 的所有生成元。
        这些生成元被称为模 $n$ 的 *原根*。
        例如，你应该发现模 17 有 8 个原根。

3. （凯莱表）以 `cayley.ipynb` 作为起点。
    a. 生成图 6.3 中的三个图。
        建议：要重新排列元素，首先证明 3 是循环群 $(\mathbb{Z}_{79}^*, \times)$ 的生成元。也许先做上一个问题。
    b. 生成 $(\mathbb{Z}_{24}^*, \times)$ 的凯莱表。应该有 8 个元素。推断该群不是循环群。

4. （凯莱图）考虑二面体群 $D_4$ 和 $D_7$。
对于每个二面体群，使用 `dihedral.ipynb` 生成彩色多边形，并将它们组装成图 6.4 风格的凯莱图。
列出它们所有的真子群，并识别凯莱图中代表每个子群的相应子集。
建议：除非你需要生成大量的凯莱图，否则编写一个将所有多边形组装成凯莱图的代码可能太耗时。相反，可以手动组装多边形，并使用 Keynote 或 Powerpoint 等工具在它们之间插入箭头。

5. （置换群）以 `permutation.ipynb` 作为这些问题的起点。
    a. i. 生成如图 6.6 所示的 $A_4$ 的凯莱表。
        重新排列 $A_4$ 的元素，使得克莱因四元群
        $\{(e), (0\ 1)(2\ 3), (0\ 2)(1\ 3), (0\ 3)(1\ 2)\}$
        的元素出现在凯莱表的左上角。
    ii. 将 $D_4$ 的每个元素表示为一个置换（先手动完成）并用 SymPy 检查。
        使用 Python 创建图 6.6 风格的凯莱表。确保排列元素，以便你精确地得到表 6.1。检查该表，从而推断出
        $D_4/C_4 \cong \mathbb{Z}_2$。
    b. 使用 SymPy 验证使用克莱因四元群 $D_2$ 对 $S_4$ 的划分（如图 6.7 所示）。
通过重新排列 $S_4$ 的元素，生成如图 6.8 所示的 $S_4$ 的凯莱表（但 $D_2$ 的表在左上角）。从而推断出同构

$$S_4/D_2 \cong S_3.$$

建议：Python 命令 `sorted` 将一个集合转换为递增整数的列表。

6. （四元数）
    a. 修改 `quat.ipynb`，使代码能够绕给定轴旋转连接两点的线段。
    b. 编写一个代码来验证对于四元数集合 $\{\pm 1, \pm \mathbf{i}, \pm \mathbf{j}, \pm \mathbf{k}\}$，乘法满足结合律。
建议：使用 SymPy 初始化四元数——参见 https://docs.sympy.org/latest/modules/algebras.html。
    c. （先做第 5b 题）从表 6.4 中，找出 $Q$ 的正规子群。从而生成一个凯莱表来可视化同构

$$Q/\mathbb{Z}_2 \cong D_2.$$

7. （乘法逆元产生的图案）以 `inverswheel.ipynb` 作为这些问题的起点。
    a. 研究其他 $n$ 值下的模 $n$ 圆（图 6.10）的图案。为什么某些 $n$ 值会导致比其他值更复杂的图案？（例如 203 与 204）。
    b. 修改代码，使其报告每个圆中的线条数量。例如，当 $n = 203$ 时，代码应报告有 82 条线。当 $n$ 是素数时，对线条数量做一个猜想。（注意：这个观察引出了 *威尔逊定理*——参见任何推荐的初等数论教科书）。
    c. 在代码中，连接 $a$ 和 $a^{-1}$ 的每条线被绘制了两次（一次从 $a$ 开始，一次从 $a^{-1}$ 开始）。修改代码以避免这种冗余。你应该使用我们在 §6.7 中发现的对称性。

8. （中国剩余定理）使用 `crt.ipynb` 来帮助你解决这个问题。
考虑以下来自中国古代文献《孙子算经》（约公元前 3 世纪）的问题。
*"今有物不知其数，三三数之剩二，五五数之剩三，七七数之剩二。问物几何？"*
    a. 手动解决这个问题。
    b. 使用 SymPy 解决这个问题（只需一行代码）。
    c. 将问题推广，使得被三、五、七除时的余数分别为 $a$、$b$ 和 $c$。对于所有整数 $(a, b, c)$，该系统是否总是可解的？
    d. 通过将所有可能的解显示为三维数组的切片（例如，显示 $5 \times 7$ 数组的 3 个切片），来展示解与鸽巢原理之间的联系。

## 9（勒让德符号与二次互反律）

- a. 使用 SymPy 验证第 1000 个素数是 7919。
手动计算 $\left(\frac{5}{7919}\right)$ 并用 SymPy 验证你的答案。
建议：使用互反律以及性质：若 $a = b \pmod p$，则 $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$。或者，按照 §6.9 中讨论的 $\left(\frac{3}{p}\right)$ 的步骤，推导 $\left(\frac{5}{p}\right)$ 的通式。

- b. 以 legendre.ipynb 为起点。
    i. 将满足 $\left(\frac{p}{q}\right) \neq \left(\frac{q}{p}\right)$ 的平方数渲染为相同颜色，并移除标签。解释所得表格的对称性。
    ii. 生成图 6.12 中的下表（即反对称表）。

## 10（切比雪夫偏差）绘制比值

$$\frac{\text{满足 } \left(\frac{3}{p}\right) = 1 \text{ 的素数 } p < N \text{ 的总数}}{\text{小于 } N \text{ 的素数总数}}$$

关于 $N$ 在 $10$ 到 $10^6$ 范围内的图像。
你会发现该比值趋近于略低于 50% 的一个数，但令人惊讶的是，它不会超过该值。
你刚刚验证了被称为切比雪夫偏差的现象。详见 [80]。
这种偏差是否也出现在，例如 $\left(\frac{5}{p}\right)$ 中？$\left(\frac{4}{p}\right)$ 呢？进行实验并提出一个猜想。

## 11（高斯引理）许多互反律的证明依赖于以下引理（由高斯在其互反律的第三篇证明中发表）。该引理帮助我们判断一个数是否是二次剩余。

> **高斯引理** 设 $p$ 为奇素数且 $a \neq 0 \pmod p$。考虑数列
$$a, 2a, 3a, \ldots, \frac{p-1}{2}a.$$
将这些数对 $p$ 取模。如果有 $n$ 个数大于 $(p-1)/2$，则
$$\left(\frac{a}{p}\right) = (-1)^n.$$

编写一个代码来验证高斯引理，并在给定，例如 $a = 83, p = 19$ 时，产生以下输出。

```
List = [7 14 2 9 16 4 11 18 6]
There are 4 numbers in the list > 9.
Thus (83/19) = (-1)^4 = 1.
```

（关于高斯引理的证明，请参阅任何推荐的初等数论教材。）

## 12（关于素数定理的更多内容）

- a. 通过修改 pnt.ipynb，绘制图 6.14 中的上下两幅图。
- b. 素数定理等价于以下陈述：
$$\pi(x) \sim \frac{x}{\ln x - a}, \tag{6.36}$$
其中 $a$ 为某个常数。
让我们使用不同的 $a$ 值（对于大的 $x$）来研究上述近似的准确性。

    i. 1808 年，勒让德通过经验发现 $a = 1.08366$。你同意吗？尝试绘制等式 6.36 两边之差在 $x$ 达到 $10^8$ 时的图像。
    ii. 在此 $x$ 范围内，使用 SciPy 的 `curve_fit` 函数$^{15}$ 找到常数 $a$ 的最优值。
    iii. 证明当 $x$ 的范围扩展到 $10^9$ 然后 $10^{10}$ 时，$a$ 的最优值会减小。
    （事实上，切比雪夫证明了当 $x \to \infty$ 时，该常数趋近于 1。）

## 13（实数 s 的 ζ 函数）享受这些简单的小练习！

- a. 使用等式 6.25，用 $\pi$ 表示 $\zeta(10)$ 的展开式。用 SymPy 检查你的答案。
- b. 在对数坐标下绘制 $|\zeta(s)|$ 关于 $1-s$ 的图像（类似于图 6.15，但在奇点 $s=1$ 的另一侧）。
在同一图中，插入洛朗级数 (6.26)，保留到 $\gamma_0$ 项。你应该会发现两条曲线非常吻合。
- c. 绘制 $\zeta(4)$ 与欧拉乘积
$$\prod_{p \text{ prime}} (1-p^{-4})^{-1}$$
的绝对差值，作为乘积中素数个数（例如，最多 30 个素数）的函数。
需要多少个素数才能达到 6 位小数的精度？（回忆一下，当绝对差值 $< 0.5 \times 10^{-p}$ 时，达到 $n$ 位小数的精度。）

## 14（伽玛函数）

- a. 使用 $\Gamma$ 的函数方程（等式 6.30）求出 $\Gamma(1/2)$、$\Gamma(3/2)$ 和 $\Gamma(-1/2)$ 的精确表达式。
检查你的结果是否与 SymPy 的符号输出一致。
- b. 在定义域 $[-5, 5]$ 上绘制 $y = \Gamma(x)$。证明当 $x \in \mathbb{N}$ 时，它与 $(x-1)!$ 一致。
- c. 当 $x$ 是一个大的正数时，伽玛函数具有以下渐近形式
$$\Gamma(x) \approx \sqrt{2\pi} x^{x-\frac{1}{2}} e^{-x}. \qquad (6.37)$$
这个近似被称为*斯特林近似*，以苏格兰数学家*詹姆斯·斯特林*（1692–1770）命名。这个公式实际上是由棣莫弗发现的，但数值因子等于 $\sqrt{2\pi}$ 则归功于斯特林。
    i. 在 $x$ 介于 1 和 4 之间时，在同一组坐标轴上绘制 $\Gamma(x)$ 和斯特林近似。你应该会发现两条曲线非常吻合。
    ii. 绘制使用斯特林近似来近似 $\Gamma(x)$ 时的相对误差。对 $x$ 达到 100 进行此操作，并使用 `semilogy`。你会发现绝对相对误差下降得非常缓慢。
    计算使用斯特林近似计算 $100!$ 时的相对误差（答案：$-8.25 \times 10^{-4}$）。

## 15（高效计算 ζ 函数）

- a. 使用等式 6.27（涉及狄利克雷 η 函数）绘制实数 $s \in (0, 0.5)$ 的 ζ 函数 $\zeta(s)$ 的解析延拓。使用 $10^5$ 项。将解析延拓的图像与 SciPy 的 zeta 函数进行比较。你会看到 η 函数表达式在 $s = 0$ 附近明显偏离 $\zeta(s)$。尝试增加项数。

- b. 有几种用于计算目的的 ζ 函数解析延拓的替代公式。概述见 [30]。其中一种公式如下：

$$\zeta(s) = \frac{1}{\Gamma(s/2)} \left( \frac{\pi^{s/2}}{s(s-1)} + S_1 + S_2 \right), \quad (6.38)$$
$$S_1 := \sum_{n=1}^{\infty} n^{-s} \Gamma\left(s/2, \pi n^2\right),$$
$$S_2 := \pi^{s-\frac{1}{2}} \sum_{n=1}^{\infty} n^{s-1} \Gamma\left((1-s)/2, \pi n^2\right),$$
其中 $\Gamma(a, z)$ 是*不完全伽玛函数*
$$\Gamma(a, z) = \int_z^{\infty} t^{a-1} e^{-t} \, \mathrm{d}t.$$
上述积分表达式对 $\mathrm{Re}(s) > 0$ 有效，但可以通过解析延拓扩展到其他 $s$ 值（尽管在本题中你不需要显式使用扩展表达式）。

使用解析延拓 6.38，在求和中使用 $10^5$ 项来计算 $\zeta(0.5)$。你应该会发现它给出的结果与 SciPy 的 $\zeta(0.5)$ 基本相同。在双对数坐标下，绘制绝对误差
$$|\text{等式 } 6.27 - \zeta(0.5)| \quad \text{和} \quad |\text{等式 } 6.38 - \zeta(0.5)|$$
关于所用项数（从 1 到 $10^5$）的图像。你应该会看到公式 (6.38) 的收敛速度比 (6.27) *快得多*。事实上，只需少数几项即可达到机器精度级别的准确性。

建议：在 SciPy 中完成所有操作。SciPy 有一个内置函数 `gammaincc`$^{16}$，但要小心——它与上面定义的不完全伽玛函数的归一化不同。

### 6.13 练习

16（定位 ζ 的非平凡零点）重现图 6.17（或类似的图，显示 ζ 在复平面中的非平凡零点的位置）。
建议：使用 meshgrid 填充 (x, y) 坐标网格，然后定义 z = |ζ(x + iy)|（使用 SymPy 的 zeta）。使用 pcolormesh 绘制热图。对 z 值使用对数颜色映射。以下是一种方法。

```
fig, ax = plt.subplots()
ax.pcolormesh(x, y, z, norm=colors.LogNorm(vmin=z.min(), vmax=z.max()),
              shading='gouraud', cmap='hot')
```

17（将 ζ 可视化为复映射）使用 zetaanim.ipynb 来帮助回答以下问题。

- a. 修改代码以同时显示 Re(s) = 0.5 和 Re(s) = 0.8 的线的像。你应该会看到轨迹同步演化，有时非常接近。
- b. 绘制圆 |z| = R 在 ζ 映射下的像。尝试不同的 R 值。注意避免 z = 1 处的奇点。你会发现一系列有趣的图像，从圆到心形线状的环。
- c. 绘制顶点在 z = ±R ± iR 的正方形在 ζ 映射下的像（其中 R ≠ 1）。尝试不同的 R 值。你应该会看到直角被映射为直角。注意：保持角度不变的复函数称为共形映射。
- d. 考虑定义为

$$f(z) = \frac{az + b}{cz + d}, \quad a, b, c, d \in \mathbb{C}.$$
的莫比乌斯变换。
我们希望找到单位圆盘 |z| ≤ 1 在某些参数 a, b, c, d 选择下的莫比乌斯变换像。
使用以下 (a, b, c, d) 值，绘制所有圆 |z| = R 的像，其中 R 取 0 到 1 之间的几个值。

    - (1, -i/2, i/2, 1)
    - (0, 1, 1, 0)
    - (1, i, 1, -i)

（答案：单位圆盘；单位圆盘的补集；一个半平面。）
你应该注意到所有圆都被映射为圆或直线。关于莫比乌斯变换及其应用，更多信息请参阅 [154] 和此视频¹⁷。

## 第七章

## 概率

![](img/3b19ef036102b26c72fe818c2c2f6c91_368_0.png)

图 7.1：*布莱士·帕斯卡*（1623–1662）肖像，法国数学家、物理学家和哲学家，为概率论奠定了数学基础。图片来自 [210]

概率研究源于理解（并可能在其中占据上风）机会游戏和赌博的渴望。如今，概率已深深渗透到我们的日常生活中，并与数学中令人惊讶的领域建立了联系。例如，概率数论和概率群论是活跃的研究领域，在现代密码学中有应用。概率的数学基础依赖于实分析，特别是测度论。在科学的其他领域，概率对于理解量子力学、分子动力学、基因突变和计量经济学至关重要。

概率的核心是*随机性*的概念，这很难用纸笔复制。令人沮丧的是，许多学生，也许是在学校初次接触概率时，只看到诸如“*从瓮中随机抽取一个球*”、“*将一对公平的骰子投掷20次*”或“*从100名学生中随机选出5名组成委员会*”之类的短语。这些短语通常出现在练习中，然后进行一些计算，但*随机性*从未被真正看到。

值得庆幸的是，Python 允许我们即时调用和可视化随机性。涉及抛硬币、掷骰子、玩纸牌和随机选择物体的数百万次模拟可以轻松完成。通过模拟和可视化来理解概率是本章的精髓。

我们将使用 Python 的随机化能力执行大量（通常是数百万次）模拟，并渲染结果的可视化。这种方法让我们获得了用旧的纸笔方法难以获得的对概率的洞察。在此过程中，我们将遇到一些真正迷人且常常违反直觉的概率结果。

当然，有许多优秀的概率教科书适合本科低年级学生。这些包括 [8, 52, 179]，以及费勒的经典系列 [62]。专注于数值模拟的概率好书包括 [109, 156, 205] 和纳欣的书 [151, 152]，后者特别易于理解且有趣。对于基于问题的方法，强烈推荐 [77, 86]。

### 7.1 组合数学的基本概念

*组合数学*，简单来说，就是研究某事发生的不同方式的计数。组合数学中两个有用的概念是*排列*和*组合*。

*排列*是对象的重新排列，其中顺序很重要。例如，给定 $n$ 个字母可以组成一个单词的方式数量（我们假设单词不必有意义）。例如，3个字母 $A, B, C$ 有6种排列，不允许字母重复。

$ABC, ACB, BCA, BAC, CAB, CBA$。

另一方面，*组合*是一种将对象分组的方式，其中顺序无关紧要。例如，从字母集合 $\{A, B, C, D\}$ 中形成一个包含两个对象的子集有6种方式。

$\{A, B\}, \{A, C\}, \{A, D\}, \{B, C\}, \{B, D\}, \{C, D\}$

以下是基础组合数学中的一些关键结果。

**命题 7.1**（*基础组合数学的关键结果*）

1. 给定 $n$ 个不同的字母，使用这些字母可以形成 $n!$ 个唯一的单词（不允许字母重复）。
2. 给定 $n$ 个字母，其中 $k_1$ 个相同，$k_2$ 个相同... $k_r$ 个相同，那么可以使用这些字母形成
$$\frac{n!}{k_1! k_2! \dots k_r!}$$
个唯一的单词，不允许重复。
3. 给定 $n$ 个不同的字母，可以形成不重复的唯一 $r$ 个字母的单词（其中 $0 \le r \le n$）的数量是
$$^n P_r := \frac{n!}{(n-r)!}$$

这里 $P$ 代表排列。

4. 给定 $n$ 个不同的对象，具有 $r$ 个对象的不同子集的数量（其中 $0 \le r \le n$）是 $^nC_r$，也写作 $\binom{n}{r}$，定义为

$$\binom{n}{r} := \frac{n!}{r!(n-r)!}. \tag{7.1}$$

这里 $C$ 代表组合。符号 $\binom{n}{r}$ 称为二项式系数。

要使用 Python 计算 $\binom{n}{r}$，我们可以使用 SciPy 的内置命令 `binom(n, r)`。当我们讨论 §7.4 中的帕斯卡三角形时，这将很重要。

### 7.2 概率的基本概念

#### 概率公理

考虑一个实验，其中所有可能结果的集合记为 $\Omega$（称为*样本空间*）。结果 $A \subseteq \Omega$ 发生的*概率*，记为 $\Pr(A)$，满足以下3条公理。

1. $0 \le \Pr(A) \le 1$。
2. $\Pr(\Omega) = 1$。
3. 设 $A, B, C, \dots$（可数多个，可能无限）是互斥的结果，意味着没有两个结果可以同时发生。那么，
$$\Pr(A \cup B \cup C \cup \dots) = \Pr(A) + \Pr(B) + \Pr(C) + \cdots$$

这些被称为*柯尔莫哥洛夫公理*，以俄罗斯数学家安德烈·尼古拉耶维奇·柯尔莫哥洛夫（1903-1987）命名。这些公理产生了以下基本结果。

**命题 7.2** 设 $\Omega$ 为样本空间，设 $A, B \subseteq \Omega$。

1. $A$ 不发生的概率，记为 $\Pr(A^c)$，等于 $1 - \Pr(A)$。
2. 如果 $A \subset B$，那么 $\Pr(A) \le \Pr(B)$。
3. $\Pr(A \cup B) = \Pr(A) + \Pr(B) - \Pr(A \cap B)$。

#### 条件概率

设 $\Pr(B) > 0$。在给定 $B$ 已经发生的条件下 $A$ 发生的*条件概率*记为 $\Pr(A|B)$。它可以表示为

$$\Pr(A|B) = \frac{\Pr(A \cap B)}{\Pr(B)}. \tag{7.2}$$

如果 $\Pr(A|B) = \Pr(A)$，或者换句话说，如果

$$\Pr(A \cap B) = \Pr(A) \Pr(B), \tag{7.3}$$

那么 $A$ 和 $B$ 被称为*独立*事件。例如，在伦敦投掷一个公平骰子显示6，和在新加坡投掷一个公平骰子显示6，是独立事件。

以下是与条件概率相关的另一个有用结果。

**命题 7.3**（*全概率公式*）

$$\begin{aligned} \Pr(A) &= \Pr(A \cap B) + \Pr(A \cap B^c) \\ &= \Pr(A|B) \Pr(B) + \Pr(A|B^c) \Pr(B^c). \end{aligned}$$

这由公式 7.2 和概率公理得出。我们将在研究著名的蒙提霍尔问题（§7.7）时计算条件概率。

#### 随机变量

*随机变量* $X$ 是定义在样本空间 $\Omega$ 上的函数。例如，设 $\Omega$ 为连续投掷一个公平骰子3次的所有可能结果。设 $X$ 为3次投掷的总和。那么 $X$ 是一个随机变量，满足 $3 \le X \le 18$。$X$ 的每个可能值都与一个概率值相关联。

随机变量可以是离散的或连续的。

#### 离散随机变量

*离散随机变量* $X$ 取可数个可能值 $x_1, x_2, x_3, \ldots$（可能有无限多个）。例子包括抛硬币和掷骰子的结果、纸牌游戏，以及满足某些条件的人或物的普遍计数。

对于离散随机变量 $X$，概率 $\Pr(X = x_i)$ 可以使用直方图以图形方式表示，如图 7.6、7.9、7.12 和 7.13 所示。

函数

$$f(x_i) = \Pr(X = x_i)$$

被称为*概率质量函数*（pmf）或*概率分布函数*（或简称分布）。

因此，概率分布函数满足归一化条件

$$\sum_{i=1}^{\infty} f(x_i) = 1.$$

在本章中，我们将遇到许多离散概率分布，包括伯努利分布、二项分布和泊松分布。为了可视化这些分布，我们将使用 Matplotlib 的 `hist` 函数$^1$ 来生成直方图。另一种方法是使用 *Seaborn* 库——这将在第8章中解释。

$^1$ https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html

#### 连续随机变量

一个*连续随机变量* $X$ 可以取不可数个可能的值。例子包括与物理可观测量（时间、长度、质量、温度……）相关的结果，以及可以在某个区间 $[a, b] \subseteq \mathbb{R}$ 上取任意值的一般量。

考虑区间 $[a, b] \subseteq \mathbb{R}$。$X \in [a, b]$ 的概率可以表示为

$$\Pr(a \leq X \leq b) = \int_a^b f(x) \, \mathrm{d}x,$$

其中 $f$ 被称为*概率密度函数*（pdf）。

概率密度函数可以表示为图形 $y = f(x)$。图 7.12 中展示了一个例子，其中的红色曲线表示一种称为*正态分布*的连续概率分布。

需要注意的是，$f(x)$ 的单个值并不对应一个概率。我们只能从概率密度函数的积分中推导出概率值。换句话说，概率密度函数 $y = f(x)$ 在 $x \in [a, b]$ 之间的图形下的*面积*告诉我们概率 $\Pr(a \leq X \leq b)$。

类似于离散情况，连续随机变量的概率密度函数满足归一化条件

$$\int_{-\infty}^{\infty} f(x) \, \mathrm{d}x = 1.$$

在本章中，我们将遇到许多连续概率分布，包括均匀分布、正态分布和指数分布。

#### 累积分布函数

随机变量 $X$ 的*累积分布函数*（cdf），其概率分布函数为 $f$，定义为

$$F(x) := \Pr(X \leq x) = \begin{cases} \sum_{x_i \leq x} f(x_i), & \text{if } X \text{ is discrete}, \\ \int_{-\infty}^x f(t) \, \mathrm{d}t, & \text{if } X \text{ is continuous}. \end{cases}$$

累积分布函数的图形是从 $F(x) = 0$ 到 1 的递增函数。它满足极限

$$\lim_{x \to -\infty} F(x) = 0, \qquad \lim_{x \to \infty} F(x) = 1.$$

累积分布函数的一个例子可以在图 7.9（下图）中看到。

按照惯例，使用小写字母表示概率质量函数或密度函数，使用大写字母表示累积分布函数。

#### 期望（均值）

随机变量 $X$ 的*期望值*，其概率分布函数为 $f$，定义为

$$E[X] := \begin{cases} \sum_{i=1}^{\infty} x_i f(x_i), & \text{if } X \text{ is discrete}, \\ \int_{-\infty}^{\infty} x f(x) \, \mathrm{d}x, & \text{if } X \text{ is continuous}. \end{cases} \quad (7.5)$$

（假设求和或积分收敛）。期望值 $E[X]$ 有时写作 $\langle X \rangle$。$X$ 的期望值也称为 $X$ 的*均值*，记为 $\mu$。

随机变量 $X$ 的函数 $g$ 的期望值本身可以被视为一个随机变量 $g(X)$。因此，我们有：

$$E[g(X)] = \begin{cases} \sum_{i=1}^{\infty} g(x_i) f(x_i), & \text{if } X \text{ is discrete}, \\ \int_{-\infty}^{\infty} g(x) f(x) \, \mathrm{d}x, & \text{if } X \text{ is continuous}. \end{cases} \quad (7.6)$$

设 $a$ 和 $b$ 为常数。可以很容易地证明 $E$ 是一个线性算子，这意味着对于两个随机变量 $X$ 和 $Y$，

$$E[aX + bY] = aE[X] + bE[Y]. \quad (7.7)$$

#### 方差

随机变量 $X$ 的*方差*，记为 $\mathrm{Var}(X)$，定义为

$$\mathrm{Var}(X) := E\left[(X - \mu)^2\right] \quad (7.8)$$

其中 $\mu = E[X]$。直观地说，方差衡量了 $X$ 的值围绕均值的分散程度。

稍加简化，我们得到一个有用的方差替代公式。

$$\mathrm{Var}(X) = E[X^2] - \mu^2. \quad (7.9)$$

$X$ 的方差记为 $\sigma^2$。它的平方根 $\sigma = \sqrt{\mathrm{Var}(X)}$ 称为*标准差*。它用于量化某些重复实验测量或模拟中的误差或不确定性。

这里有一个有用的性质，在我们研究蒙特卡洛模拟（§7.10）时会派上用场。设 $a$ 和 $b$ 为常数。那么，

$$\mathrm{Var}(aX + b) = a^2 \mathrm{Var}(X). \quad (7.10)$$

这直接由方差的定义得出。这表明 $\mathrm{Var}$ 不是一个线性算子。事实上，对于两个随机变量 $X$ 和 $Y$，我们有

$$\mathrm{Var}(aX + bY) = a^2 \mathrm{Var}(X) + b^2 \mathrm{Var}(Y) + 2ab \, \mathrm{Cov}(X, Y), \quad (7.11)$$

其中 $\mathrm{Cov}(X, Y) = E[XY] - E[X]E[Y]$。

关于*协方差* $\mathrm{Cov}(X, Y)$ 的更多内容在 §8.7 中。

#### 示例：均匀分布

一个重要的概率分布是*均匀分布*。让我们讨论 $X$ 是一个连续随机变量的情况，其概率密度函数为

$$f(x) = \begin{cases} \frac{1}{b-a} & \text{if } a \le x \le b, \\ 0 & \text{otherwise}, \end{cases}$$

其中 $a, b$ 是满足 $a < b$ 的常数。我们说 $X$ 在 $a$ 和 $b$ 之间均匀分布，并写作

$$X \sim U(a, b).$$

波浪号可以解释为“服从分布”这个短语。很容易验证

$$\int_{-\infty}^{\infty} f(x) \, dx = 1, \quad E[X] = \frac{a+b}{2}, \quad \text{Var}(X) = \frac{1}{12}(b-a)^2,$$

并且累积分布函数由下式给出

$$F(x) = \begin{cases} 0 & \text{if } x < a, \\ \frac{x-a}{b-a} & \text{if } a \le x \le b, \\ 1 & \text{if } x > b. \end{cases}$$

均匀分布对于计算机模拟尤其重要。特别是，我们通常使用 Python 的默认随机数生成器，它生成服从 $U(0, 1)$ 分布的小随机数。

### 7.3 Python 中随机数的基础

这是一个关于如何使用 NumPy 或 Python 方法在 Python 中生成随机数的快速指南。请注意每种方法中不同的端点和输出类型。

| | NumPy 方法 | Python 方法 |
|---|---|---|
| 在 [0,1) 中选取一个随机数 | rng = np.random.default_rng()<br>rng.random() | import random<br>random.random() |
| 在 [0,1) 中选取 N 个随机数 | rng.random(N)<br># 一个数组 | [random.random() for i in range(N)]<br># 一个列表 |
| 一个随机数矩阵 | rng.random((M,N))<br># 一个 MxN 数组 | |
| 从均匀分布 $U(a, b)$ 中选取一个随机数 | # 结果在 [a,b)<br>a + (b-a)*rng.random()<br># 或者<br>rng.uniform(a,b) | # 结果在 [a,b]<br>random.uniform(a,b) |
| 在 m 和 n 之间选取一个随机整数 | # 结果在 [m,n)<br>rng.integers(m,n) | # 结果在 [m,n)<br>random.randrange(m,n)<br># 或者，结果在 [m,n]<br>random.randint(m,n) |

### 7.4 帕斯卡三角

> 研究模 2 的帕斯卡三角的结构。

帕斯卡三角显示在图 7.2 的左图中。从三角形的顶部开始（称之为第 0 行），第 $n$ 行的条目是 $\binom{n}{0}, \binom{n}{1}, \binom{n}{2}, \dots, \binom{n}{n}$。这些行堆叠形成一个三角形图案。

根据二项式定理，第 $n$ 行包含 $(1 + x)^n$ 展开式中的系数，因为

$(1 + x)^n = \binom{n}{0} + \binom{n}{1}x + \binom{n}{2}x^2 + \cdots + \binom{n}{n}x^n$。 (7.12)

尽管这个三角形以帕斯卡的名字命名（他在 1654 年研究过它），但它很可能为印度诗人-数学家平伽拉（约公元前 300-200 年）以及后来的波斯和中国数学家所知。

![](img/3b19ef036102b26c72fe818c2c2f6c91_376_0.png)

以下是帕斯卡三角的一些著名性质。

1.  **递归性** 同一行中的两个相邻条目之和等于它们下方一行中对应位置的条目。

$\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$。 (7.13)

这可以通过代数简化左边很容易证明。

2.  **对称性** 三角形关于穿过三角形中心的垂直线对称。

$$\binom{n}{k} = \binom{n}{n-k}.$$

这由定义 (7.1) 得出。

3.  **第 $n$ 行的和** 是 $2^n$。这由在等式 7.12 中令 $x = 1$ 得出。

一个有趣的观察：在等式 7.12 中令 $x = 10$，我们推断出帕斯卡三角的前 5 行就是 $11^0, 11^1, 11^2, 11^3, 11^4$ 的各位数字。

4.  **三角形数** 第 3 条对角线读作
$$1, 3, 6, 10, 15, 21, 28, \dots$$
这些是*三角形数*，$t_n = 1 + 2 + 3 + \dots + n = n(n+1)/2$。

![](img/3b19ef036102b26c72fe818c2c2f6c91_377_0.png)

下一条对角线包含*四面体数*，$T_n = t_1 + t_2 + \dots + t_n = n(n+1)(n+2)/6$，依此类推。

5.  **斐波那契数** 将三角形左对齐。然后，每条对角线的和产生一个斐波那契数（见练习 1c）。

三角形内还有许多其他奇特的图案$^2$。

#### 用 Python 计算 $inom{n}{k}$

SciPy 有一个内置命令 `binom`。例如，要计算 $\binom{9}{4}$，我们可以使用以下语法。

```python
from scipy.special import binom
binom(9,4)
```

这也适用于非整数（SciPy 用 $\Gamma(n-1)$ 替换 $n!$ - 参见等式 6.29）。

然而，尝试自己编写能够准确计算 $\binom{n}{k}$ 的代码是有启发性的。（自制的）函数 `binom(n, k)`（在 `pascal.ipynb` 的顶部）展示了如何递归地计算 $\binom{n}{k}$。其思想是计算下面表达式右边的每个括号项

$$\binom{n}{k} = \binom{n}{1} \binom{n-1}{2} \binom{n-2}{3} \dots \binom{n-(k-1)}{k}$$

并从左到右递归地将它们相乘。‘整除’运算符 `//` 确保除法的结果是整数（否则在生成例如图 7.2 中的帕斯卡三角时，我们会看到很多不必要的 .0）。

$^2$ 参见 https://tinyurl.com/y396zt8k (cut-the-knot.org)

#### 谢尔宾斯基三角形

代码 `pascal.ipynb` 生成一个模 2 的大型帕斯卡三角形（*即* 我们只保留条目的奇偶性）。结果如图 7.4 的上图所示。白色方格代表 0，黑色方格代表 1。代码将这些符号打印为 Unicode 字符。关于 Python 中 Unicode 的入门指南可以在这里找到³。

一个有趣的三角形图案出现了……

在同一图的右侧，我们展示了*谢尔宾斯基三角形*，这是一种分形，其中白色三角形通过以下图形规则在黑色空间中迭代生成（显示了 5 次迭代）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_378_0.png)

图 7.3：构建谢尔宾斯基三角形。*瓦茨瓦夫·谢尔宾斯基*（1882–1969）是一位多产的波兰数学家，他对集合论和数论做出了重要贡献。有几种分形以他的名字命名。

当然，二进制帕斯卡三角形并非真正意义上的分形，因为无法无限放大以看到自相似结构。然而，*缩小*三角形确实揭示了无限的自相似结构。你可能会惊讶于帕斯卡三角形中出现了自相似结构。证明有点繁琐，但本科生可以理解——例如参见 [18,218]。

无需深入证明细节，我们可以感受一下为什么会出现自重复模式。从图 7.4 的上图中，我们看到时不时会出现一行，其中大部分是 0（白色方格），两端是 1（黑色方格），*即*

1 0 0 0 . . . 0 0 0 1

在图中稍作计数，你会确信这类行出现在 $\binom{n}{k}$ 行，其中 $n = 2^1, 2^2, 2^3, 2^4, \dots$ 这一观察等价于以下陈述。

> **引理：** 如果 $n = 2^m$（其中 $m \in \mathbb{N}$），则 $(1 + x)^n = 1 + x^n$ (mod 2)。

这个结果通过归纳法很容易证明。这意味着当我们沿着帕斯卡三角形向下看时，每当 $n = 2^m$，我们就会看到一行对应于倒三角形的一边。

这样一行的出现完全决定了下面的行（由于二项式系数的递归性质）。在两个相同颜色的方格下方，必须是一个白色方格，因为 $1 + 1 = 0 + 0 = 0$ (mod 2)。在两个不同颜色的方格下方，我们得到一个黑色方格。这些规则然后生成重复模式，导致大尺度上的自相似性。

总之，模 2 的帕斯卡三角形结构类似于谢尔宾斯基三角形，但有一个关键区别：帕斯卡三角形在缩小时显示自相似性，而谢尔宾斯基三角形在放大时显示自相似性。

```
pascal.ipynb (用于绘制图 7.6 的上图)

生成 n + 1 行帕斯卡三角形
模什么整数？

n = 30
mod = 2

递归计算二项式系数

def binom(n,k):
    a = 1
    for i in range(k):
        a = a*(n-i)//(i+1)
    return a

// 表示整除

将数字转换为符号

def symb(u):
    if u==0:
        return "\u25A1"
    else:
        return "\u25A0"

\u25A1 是空方格 (0)
\u25A0 是黑色方格 (1)

打印 n + 1 行
前置空格以居中对齐
计算模 n 的二项式系数
将结果转换为符号
打印该行

for i in range(n+1):
    for j in range(0, n-i+1):
        print(' ', end='')
    for j in range(i+1):
        u = binom(i,j) % mod
        s = symb(u)
        print(' ', s, sep='', end='')
    print()
```

## 7.4 帕斯卡三角形

367

![](img/3b19ef036102b26c72fe818c2c2f6c91_380_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_380_1.png)

图 7.4：*上图*：模 2 的帕斯卡三角形，显示 64 行，使用 `pascal.ipynb` 生成。填充（黑色）方格为 1，空（白色）方格为 0。*下图*：谢尔宾斯基三角形（5 次迭代后）。

#### 讨论

- **元胞自动机。** 帕斯卡三角形的递归性质允许一行决定下一行。这种递归性质是*元胞自动机*的典型特征。在最简单的一维版本中，一组规则决定了一行方格（可以是黑色或白色）如何演化到下面的下一行。例如，所谓的*规则 90*规定了以下演化。

![](img/3b19ef036102b26c72fe818c2c2f6c91_381_0.png)

图 7.5：Wolfram 基本元胞自动机分类中的*规则 90*。从单个黑色单元格开始（网格的顶行），出现了二进制帕斯卡（谢尔宾斯基）三角形。图改编自 http://atlas.wolfram.com/01/01/90/01_01_1_90.html。

从包含单个黑色方格的行开始，规则 90 生成二进制帕斯卡（谢尔宾斯基）三角形。我们可以看到为什么这成立：给黑色方格赋值 1，白色方格赋值 0。给定三个相邻方格，其值为 $p, q, r$，规则 90 简单地说，$q$ 下方方格的值是 $(p + r) \pmod{2}$。

元胞自动机在 1980 年代被 Stephen Wolfram 广泛研究 [217]。

一个使用元胞自动机的著名游戏是*生命游戏*，由 John Conway$^4$ 发明。

- **海龟。** 一个流行的用于绘制线条和形状的 Python 包是 *Turtle*，它被用于生成图 7.4 中的谢尔宾斯基三角形。有关 Turtle 的介绍，请参见 https://docs.python.org/3/library/turtle.html。

### 7.5 抛硬币

> 我抛一枚公平的硬币 10 次。每次抛掷，硬币显示正面（H）或反面（T）。
> a) 我看到至少 5 次正面的概率是多少？
> b) 我看到序列 HH 的概率是多少？
> c) 我看到序列 TH 的概率是多少？

部分 (b) 和 (c) 似乎应该有相同的答案。毕竟，H 和 T 以相等的概率出现。然而，我们将看到这种直觉是错误的……

#### 模拟抛硬币

在 Python 中有几种方法可以模拟抛硬币。我们在下面给出 3 种方法。

模拟 10 次抛硬币并计算正面次数的三种方法

| 方法 | 描述 | 代码 |
| :--- | :--- | :--- |
| **方法 1：Python 的 random 模块** | 在 0（正面）或 1（反面）之间选择<br>如果出现正面，则计数加 1 | python
import random
heads= 0
for trial in range(10):
    roll = random.randint(0, 1)
    if roll == 1: heads += 1
heads
 |
| **方法 2：NumPy 的 RNG** | 从二项分布中采样<br>其中 n = 10, p = 0.5 | python
import numpy as np
rng = np.random.default_rng()
rng.binomial(10, 0.5)
 |
| **方法 3：SciPy 的 stats 模块** | 成功概率 Pr(success) = 0.5 的伯努利试验<br>有放回地抽取 10 个“随机变量”<br>计算发生了多少次成功 | python
from scipy.stats import bernoulli
import numpy as np
dist = bernoulli(0.5)
rolls = dist.rvs(10)
np.count_nonzero(rolls==1)
 |

*伯努利试验*是独立事件，每个事件要么以概率 *p* 成功，要么以概率 1 - *p* 失败。例如，在抛掷公平硬币时获得正面是一个概率 *p* = 0.5 的伯努利试验。

伯努利试验以 Jacob Bernoulli（我们在 §3.4 中研究了他的双纽线）命名。

伯努利试验两种可能结果的概率分布称为*伯努利分布*。让 1 和 0 分别对应成功和失败。然后我们可以将伯努利分布的概率质量函数表示为

$$f(k) = \begin{cases} p & \text{if } k = 1, \ 1 - p & \text{if } k = 0. \end{cases}$$

#### 二项分布

部分 (a) 询问我们在 10 次伯努利试验中至少有 5 次成功（正面）的概率。

让我们首先考虑获得*恰好* 5 次正面的概率，这些正面不一定连续出现。例如，我们可能有以下任何序列

```
HHHHHTTTTT
THTHTHTHTH
TTHHTHHHTT
```

有多少这样的序列？嗯，这只是一个选择 5 个位置（从 10 个可能性中）让正面出现的问题。因此答案是 $\binom{10}{5} = 252$ 种可能性。

在这些可能性中的每一种中，正面出现 5 次的概率为 $\frac{1}{2^5}$，反面出现 5 次的概率也为 $\frac{1}{2^5}$。因此，在 10 次抛掷中恰好出现 5 次正面的概率是

$$\Pr(5 \text{ heads}) = \binom{10}{5} \cdot \frac{1}{2^5} \cdot \frac{1}{2^5} = \frac{63}{256} \approx 0.2461 \quad (4 \text{ dec. pl.}).$$

我们可以将上述观察推广如下：在 $n$ 次伯努利试验中观察到 $k$ 次成功的概率，其中每次成功的概率为 $p$，由下式给出

$$\Pr(k \text{ successes observed}) = \binom{n}{k} p^k (1-p)^{n-k}. \qquad (7.16)$$

右边是*二项分布*的概率质量函数，记为 $B(n, p)$，其概率质量函数为

$$f(k) = \binom{n}{k} p^k (1-p)^{n-k}.$$

注意，当 $n = 1$ 时，二项分布简化为伯努利分布 (7.15)。

在我们抛掷公平硬币 10 次的场景中，恰好获得 5 次正面的概率遵循二项分布，其中 $n = 10$, $k = 5$ 和 $p = 0.5$。然后我们可以重复计算恰好获得 6、7、8、9、10 次正面的概率。

因此，要回答部分 (a)，获得至少 5 次正面的概率由下式给出

$$\Pr(\geq 5 \text{ heads}) = \left( \binom{10}{5} + \binom{10}{6} + \binom{10}{7} + \binom{10}{8} + \binom{10}{9} + \binom{10}{10} \right) \frac{1}{2^{10}}$$
$$= \frac{319}{512}$$
$$\approx 0.6230 \quad (4 \text{ dec. pl.}).$$

（或者，我们可以计算 $1 - \Pr(< 5 \text{ heads})$。）

让我们看看这个结果是否与模拟一致。代码 `coin1.ipynb` 生成 $10^5$ 次 10 次抛硬币的模拟（使用**方法 1**），并计算每次 10 次抛掷模拟中的正面次数。显示计数的直方图如图 7.6 所示。条形的高度被归一化，使得蓝色区域为 1。换句话说，该直方图可以解释为概率质量函数。

我们进行的投掷次数越多，分布就越接近二项分布

$$\Pr(k \text{ heads}) = \binom{10}{k} \frac{1}{2^{10}}. \tag{7.17}$$

在这个使用 $10^5$ 次投掷的特定模拟中，我们得到了以下输出。

```
Pr(5 heads)= 0.24625
Pr(at least 5 heads)= 0.62296
```

这些值与我们的计算结果非常吻合。

![](img/3b19ef036102b26c72fe818c2c2f6c91_384_0.png)

图 7.6：10 次投掷中出现正面总次数的概率质量函数。我们使用代码 `coin1.ipynb` 模拟了 $10^5$ 次十投掷实验。结果与二项分布 (7.17) 一致。

```python
import numpy as np
import matplotlib.pyplot as plt
import random
%matplotlib

Number of 10-throw experiments to simulate
exprmt = int(1e5)
throws = 10
This will be filled with heads counts
Htally = []

Throw the coin lots of times
for i in range(exprmt):
    heads= 0
    for trial in range(throws):
        roll = random.randint(0, 1)
        if roll == 0: heads += 1
    Htally.append(heads)

Plot 11 bars (centred on integers)
Plot histogram (prob=bar height)
density=True normalises the distribution
bins = np.arange(throws+2)-0.5
prob, b1, b2 = plt.hist(Htally, bins= bins, density = True)
plt.xticks(range(11))
plt.xlabel('No. of heads in 10 throws')
plt.ylabel('Probability')
plt.grid('on')
plt.show()

Obtain probabilities from histogram
print(f'Pr(5 heads)= {prob[5]}')
print(f'Pr(at least 5 heads)= {sum(prob[5:])}')
```

#### 一个惊喜（斐波那契数列出现了）

现在我们来处理 (b) 和 (c) 部分，即在 10 次投掷中看到 HH 或 TH 的概率。首先，我们从解析角度来审视这个问题。

设 $f(n)$ 为投掷一枚硬币 $n$ 次，且 HH *不* 出现的方式数量。换句话说，$f(n)$ 是长度为 $n$、由 H 和 T 组成且 HH 不出现的序列数量。

在像这样的组合问题中，树状图可以帮助我们理解 $f(n)$ 可以递归计算。注意，当出现 T 时，下一次投掷的结果总是允许序列的一部分。但当出现 H 时，只有 T 是下一个允许的结果。

![](img/3b19ef036102b26c72fe818c2c2f6c91_385_0.png)

图 7.7：投掷一枚硬币 $n$ 次且 HH 不出现，用树状图表示。

由于总共有 $f(n)$ 个序列，且图中的路径是互斥的，我们推断出
$$f(n) = f(n-1) + f(n-2),$$
这当然是斐波那契递归。前两项是 $f(1) = 2$（即 H,T）和 $f(2) = 3$（TT, TH, HT）。这意味着 $f(n) = F_{n+2}$，即第 $(n+2)$ 个斐波那契数（回想一下 $F_1 = F_2 = 1$）。特别注意，$f(10) = F_{12} = 144$（$F_n$ 的计算见 §1.6）。

我们现在可以计算在 10 次投掷中看到序列 HH 的概率如下。
$$\begin{aligned}
\text{Pr(HH)} &= 1 - \text{Pr(no HH)} \\
&= 1 - \frac{144}{2^{10}} \\
&= \frac{55}{64} \\
&= 0.859375.
\end{aligned}$$

现在让我们对序列 TH 重复我们的分析。设 $g(n)$ 为在 $n$ 次投掷中 TH *不* 出现的概率。遵循相同的方法，我们推断出
$$g(n) = 1 + g(n-1),$$
初始项为 $g(1) = 2$ 和 $g(2) = 3$。由此得出 $g(n) = n + 1$，特别地 $g(10) = 11$。因此，
$$\begin{aligned}
\text{Pr(TH)} &= 1 - \text{Pr(no TH)} \\
&= \frac{1013}{1024} \\
&= 0.9892578125.
\end{aligned}$$

树状图分析帮助我们理解这个答案的反直觉之处：观察到 TH 比 HH 更有可能，原因很简单，即没有 HH 的序列比没有 TH 的序列多得多，即 $f(n) > g(n)$。
让我们转向模拟。代码 `coin2.ipynb` 证实了我们递归分析的结果。在一次特定的 $10^5$ 次十投掷模拟中，我们发现

```
Pr(HH seen)= 0.85923
Pr(TH seen)= 0.98916
```

在代码中，我们使用 **方法 3** 生成十投掷序列，并将它们转换为二进制字符串。在每个字符串中，我们搜索 HH (11) 或 TH (01) 的出现（如果有的话）。
模拟的一个额外好处是，我们可以绘制 HH 或 TH 首次出现所需投掷次数的分布，并进行定量比较。图 7.8 显示了这些（未归一化的）分布。例如，在十投掷序列

TTTHTHTHHH

中，我们说 HH 出现在位置 8，TH 出现在位置 3。如果 HH 或 TH 在序列中未出现，我们将其位置指定为 0。

![](img/3b19ef036102b26c72fe818c2c2f6c91_387_0.png)

图 7.8：在 $10^5$ 次模拟中，HH（上）和 TH（下）首次出现（在十投掷序列中）的分布。位置 0 表示该序列在模拟中未出现。

有趣的是，我们从模拟中看到，HH 和 TH 在位置 1 出现的可能性相同（概率为 1/4，因为前两次投掷只有 4 种可能的组合）。然而，在位置 2，我们观察到 TH 的可能性远大于 HH。相反，在位置 9，观察到 HH 的可能性远大于 TH。尝试手动计算这些概率。

我们得出结论，尽管我们有发生概率相等的随机事件，但这些事件的*序列*不一定以相等的概率发生。练习 2 进一步探讨了这个有些反直觉的概念。

### 7.5 抛硬币

375

```
coin2.ipynb 用于绘制图 7.5 并计算看到 HH 或 TH 的概率
```

用于执行伯努利试验

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import bernoulli
%matplotlib
```

使用 **方法 3** 模拟投掷

```python
dist = bernoulli(0.5)
```

实验次数

```python
exprmt = int(1e5)
```

每次实验投掷多少次？

```python
throws = 10
```

HH 和 TH 出现次数的运行计数

```python
HHfound, THfound = 0, 0
```

用于存储出现位置的列表

```python
PHH = []
PTH = []
```

一次性执行所有投掷！

```python
for i in range(exprmt):
    rolls = dist.rvs(throws)
```

将结果转换为二进制字符串

```python
    seq = ''.join(str(r) for r in rolls)
```

HH 或 TH 首次出现的位置

```python
    posHH = seq.find('11')
    posTH = seq.find('01')
```

存储位置
（从 1 开始计数）

```python
    PHH.append(posHH + 1)
    PTH.append(posTH + 1)
```

seq.find = -1 ⟹ 未找到序列

```python
    if posHH !=-1:
        HHfound += 1
```

如果找到，添加到计数中

```python
    if posTH !=-1:
        THfound += 1
```

Pr(HH seen)

```python
HHprob = HHfound/exprmt
```

Pr(TH seen)

```python
THprob = THfound/exprmt
```

```python
print(f'Pr(HH seen)= {HHprob}')
print(f'Pr(TH seen)= {THprob}')
```

绘制两个堆叠的图形

```python
fig,(ax1, ax2) = plt.subplots(2,1)
```

调整分箱以使条形居中对齐

```python
bins = np.arange(0, throws+1) - 0.5
ax1.set_title('Distributions of HH (top) and'
              ' TH (bottom) occurrences')
```

绘制两个直方图

```python
HHtally, b1, b2 = ax1.hist(PHH, bins= bins,
                            color = 'b')
```

HHtally 和 THtally 是频率

```python
THtally, c1, c2 = ax2.hist(PTH, bins= bins,
                            color = 'r')
```

两个直方图的通用设置

```python
for X in [ax1,ax2]:
    X.set_xticks(range(0,throws))
    X.set_xlim(-0.5, throws-0.5)
    X.set_ylabel('No. of simulations')
    X.grid('on')
ax2.set_xlabel('First-occurrence position')
fig.show()
```

#### 讨论

-   **彭尼游戏。** 我们可以稍微修改一下场景，将抛硬币变成一个双人游戏。玩家 A 选择一个长度为 3 的序列（例如 HHT），玩家 B 选择一个不同的序列。其序列首先出现的玩家获胜。可以证明，玩家 B 总是能赢。练习 2 探讨了一种制胜策略。
这个游戏被称为*彭尼游戏*（或彭尼赌注），以沃尔特·彭尼的名字命名，他于 1969 年在一本休闲数学杂志上描述了它。更深入的分析请参见 [71,155]。

-   **随机数生成器 (RNG)。** 概率模拟的核心是一个允许产生随机数的 RNG。然而，当前基于二进制的计算机是确定性的，因此我们永远无法真正产生真正的随机数，最多只能产生*伪*随机数。伪 RNG 也是周期性的——尽管周期可能非常长。
理解 RNG 和衡量伪随机数的随机性是计算、数值分析和密码学中的重要主题。深入了解随机数世界请参见 [102]。网站 https://www.random.org 使用大气噪声提供*真正的*随机数。

-   **均值和方差。** 值得说明成功概率为 $p$ 的伯努利分布和二项分布的均值和方差。设 $q = 1 - p$。

| | $\mu$ | $\sigma^2$ |
|---|---|---|
| Bernoulli($p$) | $p$ | $pq$ |
| Binomial($n, p$) | $np$ | $npq$ |

这些结果与当 $n = 1$ 时二项分布简化为伯努利分布的事实一致。

### 7.6 生日问题

> 找出一个群体中最小的人数，使得其中至少有两人生日相同的概率不低于0.5。
为简化问题，假设一年有365天，且出生日期在一年中的任何一天都是等可能的。

这是一个经典的概率问题，对大多数人来说，其答案与直觉相悖。
让我们首先看看如何从解析角度解决这个问题。正如概率问题中常见的情况，计算互补事件的概率有时更容易，*即* 一组 *n* 个人生日全不相同的概率。
对于两个人A和B，

$$\text{Pr}(2 \text{ distinct birthdays}) = \frac{364}{365},$$

因为固定了A的生日后，B的生日有364种可能。对于 *n* 个人，依此类推，

$$\text{Pr}(n \text{ distinct birthdays}) = \frac{364}{365} \frac{363}{365} \cdots \frac{365 - (n - 1)}{365} \quad (7.18)$$
$$\implies \text{Pr}(\text{at least 2 people share a birthday}) = 1 - \frac{364}{365} \frac{363}{365} \cdots \frac{365 - (n - 1)}{365}. \quad (7.19)$$

接下来需要求解当上述概率超过0.5时的 *n* 值。这可以通过Python进行数值计算（练习3）。或者，利用当 *x* 较小时的线性近似 $e^{-x} \approx 1 - x$，我们得到：

$$\text{Pr}(\text{at least 2 people share a birthday})$$
$$= 1 - \left(\frac{365 - 1}{365}\right) \left(\frac{365 - 2}{365}\right) \cdots \left(\frac{365 - (n - 1)}{365}\right)$$
$$= 1 - \left(1 - \frac{1}{365}\right) \left(1 - \frac{2}{365}\right) \cdots \left(1 - \frac{n - 1}{365}\right)$$
$$\approx 1 - \exp\left(-\frac{1}{365} (1 + 2 + \cdots + (n - 1))\right)$$
$$= 1 - \exp\left(-\frac{n(n - 1)}{730}\right). \quad (7.20)$$

如果上述表达式超过0.5，则有

$$n^2 - n - 730 \ln 2 > 0 \implies n > \frac{1 + \sqrt{1 + 2920 \ln 2}}{2} \approx 22.999943 \ldots$$

因此，假设线性近似足够精确，我们得出结论：在一个23人的群体中，至少有两人生日相同的概率超过0.5。
可以将问题推广，将概率0.5替换为其他值，如表7.1所示。

| Pr(2 people share a birthday) | Min group size |
|---|---|
| 0.33 | 18 |
| 0.5 | 23 |
| 0.9 | 41 |
| 0.99 | 57 |

表7.1：两人生日相同的概率与最小群体规模。

#### 模拟

让我们用Python模拟一个场景：人们一个接一个地进入房间，每位新进入者都将其生日与房间内其他人进行比较。有时会出现幸运的模拟，即只有少数人进入房间就出现了匹配。其他时候，我们可能需要，比如说，50人进入房间后才出现匹配。Python可以帮助我们重复这个场景数千次。然后我们可以构建一个直方图，显示每次成功模拟中房间内的人数。这正是代码 `birthday.ipynb` 所做的。

图7.9显示了进行 $10^5$ 次模拟后得到的直方图。我们通过将频率除以 $10^5$ 来归一化直方图，从而得到一个概率分布。有趣的是，确实存在罕见的模拟，其中仅需2人进入房间就出现了生日匹配。在另一个极端，也存在罕见的模拟，需要接近100人才出现生日匹配。

下方的图是通过累加连续柱状图的高度得到的累积概率分布。这给出了随着群体规模增加，出现生日匹配的概率。代码报告了概率超过0.5时的群体规模。答案确实是23。

重新运行模拟会产生略有不同的分布，但生日问题的答案仍然是23（除非模拟次数太少）。令人欣慰的是，尽管我们在代码中没有使用任何预先计算的概率公式，但通过大量的集合模拟，模拟结果与我们的计算一致。

最后，我们注意到概率分布的峰值（众数）在20左右。这可以解释为：当人们一个接一个地进入房间时，第20个人最有可能是第一个与房间内某人生日相同的人。获取众数的手算方法见练习3。

> 讨论

- **仅需23人？** “23人”这个答案可能远低于大多数人最初的猜测。原因是许多人将问题误解为需要多少人才能有人与自己生日相同。在这种情况下，如果你进入一个有22人的房间，需要进行22次生日比较。概率可以计算为

$$\text{Pr(Same birthday as yours)} = 1 - \left(\frac{364}{365}\right)^{22} = 0.059 \quad (3 \text{ dec. pl.})$$

正如预期，这个概率相当小。快速解一个不等式表明，我们需要与253人比较生日，才能使找到与自己生日相同的人的概率超过0.5。

![](img/3b19ef036102b26c72fe818c2c2f6c91_392_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_392_1.png)

图7.9：生日问题 $10^5$ 次模拟的结果。*上图*：显示两人生日相同时群体规模分布的直方图。柱状图的高度经过归一化，使得曲线下面积为1。*下图*：累积分布，显示在23人的群体中，两人生日相同的概率超过0.5。

然而，这并非生日问题的本意。在一个23人的群体中，存在更多的生日比较，即 $\binom{23}{2} = 253$ 次，其中任何一次都可能匹配。陷阱在于“生日相同”并不意味着“与你的生日相同”。

- **推广。** 生日问题有许多有趣的推广。例如，一个群体的平均人数是多少，才能使其生日覆盖一年中的所有365天？
这被称为 *优惠券收集者问题*，可以重新表述如下：假设有一些神秘盒子，每个盒子包含一种随机类型的优惠券。平均需要打开多少个盒子才能找到所有 $n$ 种类型的优惠券？
答案是 $nH_n$，其中 $H_n = \sum_{k=1}^n \frac{1}{k}$ 是第 $n$ 个调和数（另见§1.5）。对于 $n = 365$，平均需要一个2364人的群体才能填满一整年的生日日历。计算细节参见例如 [179]。
生日问题的这个和其他推广将在练习3中研究。

## birthday.ipynb (用于绘制图7.9)

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib
```

要执行的模拟次数
初始化随机数生成器
每次模拟的最小群体规模

```python
sims = int(1e5)
rng = np.random.default_rng()
grpsize = []
```

#### 模拟

从一个空房间开始

```python
for i in range(sims):
    BD = []
    sameBD = 0
    while sameBD == 0:
        newBD = rng.integers(1, 366)
        BD.append(newBD)
        uniq = set(BD)
        sameBD = len(BD)-len(uniq)
    grpsize.append(len(BD))
```

添加一个人（随机生日）
将其生日添加到列表中
列表中目前所有生日都是唯一的
重复直到出现共享的生日
记录房间内的人数

```python
Max = max(grpsize)+1
```

让我们绘制两个堆叠的直方图

```python
fig,(ax1, ax2) = plt.subplots(2,1)
bins = np.arange(0, Max)-0.5
prob, a1, a2 = ax1.hist(grpsize, bins,
                        density=True, color='purple')
ax1.set_ylabel('Probability distribution')
ax1.set_title('Distribution of group size for'
              ' same birthday to occur')
```

#### 绘制群体规模分布

归一化柱高以获得概率

```python
plt.subplots_adjust(hspace=0.1)
plt.setp(ax1.get_xticklabels(), visible=False)
```

移除上方直方图的x轴标签

#### 绘制累积分布

```python
cprob, b1, b2 = ax2.hist(grpsize, bins,
                        density=True, cumulative=True,
                        histtype='step', color = 'b')
ax2.set_ylabel('Cumulative distribution')
ax2.set_yticks(np.arange(0, 1.01, 0.1))
ax2.set_ylim([0,1])
ax2.set_xlabel('Group size')
```

显示未填充的柱状图（以便看到“阶梯”）

```python
ax2.axhline(y=0.5, color='r', linestyle=':')
ans = np.searchsorted(cprob, 0.5)
ax2.text(41, 0.52, 'Pr(>0.5) when group size'
         r'$\geq$' f'{ans}')
```

添加一条红色水平虚线
读取概率 > 0.5 的位置
将读数添加到图中

两个图的通用设置

```python
for X in [ax1, ax2]:
    X.set_xticks(range(0, Max, 5))
    X.set_xlim(0, Max-2)
    X.grid('on')

plt.show()
```

### 7.7 蒙提霍尔问题

> 蒙提·霍尔主持一档电视游戏节目，参赛者从三扇关闭的门中选择一扇，赢得门后奖品。一扇门后是汽车，另外两扇门后各有一只山羊。参赛者选定一扇门后，蒙提不打开它，而是打开另一扇门，露出一只山羊。然后蒙提让参赛者选择坚持最初的选择，还是换到另一扇未打开的门。参赛者应该坚持还是换门，以最大化赢得汽车的机会？

这个著名问题由美国统计学家史蒂夫·塞尔文于1975年提出[183]，他还描述了其著名的反直觉解法。蒙提·霍尔是一位真实的电视名人，他主持过一档名为《让我们做交易》的游戏节目，其中包含塞尔文描述的场景元素（但并非完全一致）。

大多数人凭直觉会认为，在露出山羊后赢得汽车的概率是50%，因此换门与否没有区别。

但想象一下，如果将问题规模扩大，比如有100扇门，蒙提露出98只山羊。你会非常确定汽车在剩下的那扇未打开的门后，而不是你最初选择的那扇（除非你运气极好）。因此，通过换门，我们利用了蒙提提供的额外信息，从而获得了赢得汽车的优势。我们希望量化这个优势。

有一些隐含规则（即假设）决定了参赛者选择一扇门后，蒙提可以打开哪扇门。

-   蒙提知道哪扇门后有汽车，但不会打开它。
-   蒙提不会打开参赛者最初选择的门。
-   蒙提总是提供换门的机会。
-   如果有多扇“山羊”门可以打开，蒙提会随机选择一扇。

在进行模拟之前，让我们看看如何用概率论来解决这个问题。

#### 贝叶斯定理

我们希望计算在已知另一扇门后露出山羊的条件下，汽车在所选门后的概率。考虑条件概率似乎是合理的。

首先，注意根据条件概率的定义（7.2），我们有

$$\Pr(A|B) = \frac{\Pr(A \cap B)}{\Pr(B)}, \quad \Pr(B|A) = \frac{\Pr(B \cap A)}{\Pr(A)}.$$

令 $\Pr(A \cap B) = \Pr(B \cap A)$，我们得到

**定理 7.1**（*贝叶斯定理*）

$$\Pr(A|B) = \frac{\Pr(B|A) \Pr(A)}{\Pr(B)}.$$

*托马斯·贝叶斯牧师*（1702–1761）是一位英国牧师，他为贝叶斯统计学奠定了基础，这门学科是现代数据分析和机器学习的核心。我们将在§8.9中讨论贝叶斯统计学。

现在假设参赛者选择了一扇门（称为门1），蒙提在另一扇门后露出一只山羊（称为门2）。令 $C_n$ 表示汽车在门 $n$ 后的事件。令 $G_n$ 表示蒙提在门 $n$ 后露出山羊的事件。

利用贝叶斯定理，我们得到参赛者换到门3时赢得汽车的概率表达式如下。

$$\begin{aligned}
\Pr(C_3|G_2) &= \frac{\Pr(G_2|C_3) \Pr(C_3)}{\Pr(G_2)} \\
&= \frac{\Pr(G_2|C_3) \Pr(C_3)}{\Pr(G_2|C_1) \Pr(C_1) + \Pr(G_2|C_2) \Pr(C_2) + \Pr(G_2|C_3) \Pr(C_3)} \\
&= \frac{1 \times \frac{1}{3}}{\frac{1}{2} \times \frac{1}{3} + 0 \times \frac{1}{3} + 1 \times \frac{1}{3}} = \frac{2}{3}.
\end{aligned}$$

第二行使用了全概率公式（命题7.3）。第三行使用了游戏的规则和假设。例如，$\Pr(G_2|C_3) = 1$，因为参赛者选择了门1，而汽车在门3后，所以蒙提被迫露出门2后的山羊。然而，$\Pr(G_2|C_1) = \frac{1}{2}$，因为汽车在门1后，蒙提可以露出门2或门3后的山羊。

不换门赢得汽车的概率是汽车数量除以门的数量，等于 $\frac{1}{3}$。用贝叶斯定理确认这一点很有启发性，如下所示。

$$\begin{aligned}
\Pr(C_1|G_2) &= \frac{\Pr(G_2|C_1) \Pr(C_1)}{\Pr(G_2)} \\
&= \frac{\Pr(G_2|C_1) \Pr(C_1)}{\Pr(G_2|C_1) \Pr(C_1) + \Pr(G_2|C_2) \Pr(C_2) + \Pr(G_2|C_3) \Pr(C_3)} \\
&= \frac{\frac{1}{2} \times \frac{1}{3}}{\frac{1}{2} \times \frac{1}{3} + 0 \times \frac{1}{3} + 1 \times \frac{1}{3}} = \frac{1}{3}.
\end{aligned}$$

因此，换门通过*加倍*赢得汽车的概率给我们带来了优势。

#### **$n$扇门的推广**

假设有 $n$ 扇门，蒙提露出 $g$ 只山羊。其中一扇门后是汽车。

类似的计算表明，换到一扇未打开的门时赢得汽车的概率为

$$\frac{n-1}{n(n-g-1)}. \tag{7.21}$$

由于不换门的获胜概率是 $\frac{1}{n}$，我们看到换门将获胜概率提高了 $\frac{n-1}{n-g-1} > 1$ 倍。

例如，如果只露出一只山羊（$g = 1$），获胜概率为 $\frac{n-1}{n(n-2)}$。对于较大的 $n$，这个概率与不换门的概率 $\frac{1}{n}$ 相当。这很直观：门这么多，换不换区别不大。另一方面，如果露出除一只外的所有山羊（$g = n - 2$），获胜概率简化为 $1 - \frac{1}{n}$。对于较大的 $n$，这个概率趋近于1，这与我们之前关于100扇门的讨论一致。换门基本上保证了获胜。

![img/3b19ef036102b26c72fe818c2c2f6c91_396_0.png](img/3b19ef036102b26c72fe818c2c2f6c91_396_0.png)

图 7.10：3扇门蒙提霍尔问题 $10^5$ 次模拟的结果。长期行为与我们使用贝叶斯定理的计算结果（2/3 和 1/3）一致。

![img/3b19ef036102b26c72fe818c2c2f6c91_396_1.png](img/3b19ef036102b26c72fe818c2c2f6c91_396_1.png)

图 7.11：$n$ 扇门（最多 $n = 20$）蒙提霍尔问题 $10^5$ 次模拟的结果。曲线表示以下情况赢得汽车的概率：a) 当蒙提露出除一只外的所有山羊时换门（蓝色实线），b) 当露出1只山羊时换门（黑色虚线），c) 不换门（红色点划线）。

#### 模拟

代码 `montyhall.ipynb` 模拟了大量游戏，并跟踪了换门和不换门时的获胜概率。结果显示在图7.10中，表明换门和不换门的概率分别接近 $\frac{2}{3}$ 和 $\frac{1}{3}$（大约在1000次游戏后）。如果你自己运行这段代码，你会得到一个略有不同的图表，但长期行为是相同的。

值得注意的是代码中的关键语法：函数 `random.choice` 用于从列表中随机选择一个元素（*即*选择一扇门）。

该代码很容易修改以模拟多扇门的情况。图7.11显示了当门数（$n$）变化时的长期行为。蓝色实线显示了当露出除一只外的所有山羊时的获胜概率，表明概率如预期般趋近于1。黑色虚线显示了只露出一只山羊的情况，表明获胜概率趋近于 $1/n$，*即*趋近于红色（点划线）所示的不换门场景。

在练习4中，你将进行模拟以研究蒙提霍尔问题的其他推广。要了解更离奇的变体，请参见[176]。

> 讨论

-   **现实世界中的贝叶斯定理。** 贝叶斯定理可以帮助我们在面对证据时理解日常概率。这在基于经验证据做出医疗决策时尤为重要。一个经典例子是理解，比如，新冠检测试剂盒的可靠性。假设在某个时间点，1%的人口实际感染了新冠。如果你使用一个声称“99%准确”的家用检测试剂盒检测出新冠阳性，那么你实际感染新冠的概率是多少？大多数人会本能地说你*几乎肯定*感染了新冠。但让我们看看贝叶斯定理怎么说。令 $\Pr(\text{Covid})$ 表示你实际感染新冠的概率，$\Pr(\text{No Covid}) = 1 - \Pr(\text{Covid})$。令 $\Pr(+)$ 表示检测试剂盒显示阳性结果（表明你可能感染了新冠）的概率，类似地令 $\Pr(-) = 1 - \Pr(+)$（我们忽略不确定的结果）。由于检测准确率为99%，我们有

$$\Pr(+|\text{Covid}) = 0.99 \quad \text{and} \quad \Pr(-|\text{No Covid}) = 0.99$$
$$\implies \Pr(\text{Covid}|+) = \frac{\Pr(+|\text{Covid}) \Pr(\text{Covid})}{\Pr(+)} \quad (\text{贝叶斯定理})$$
$$= \frac{\Pr(+|\text{Covid}) \Pr(\text{Covid})}{\Pr(+|\text{Covid}) \Pr(\text{Covid}) + \Pr(+|\text{No Covid}) \Pr(\text{No Covid})}$$
$$= \frac{0.99 \times 0.01}{0.99 \times 0.01 + 0.01 \times 0.99} = 0.5.$$

这个答案似乎低得惊人，但这与蒙提霍尔问题中出现的数学反直觉是同一种类型。另一个惊喜：猜猜 $\Pr(\text{No Covid}|-)$ 的答案，然后用贝叶斯定理计算它。

### 7.7 蒙提霍尔问题

```python
import matplotlib.pyplot as plt
from random import choice
%matplotlib
```

指定模拟次数和门的数量

```python
sims = 1e5
Ndoors = 3
```

```python
listsims = range(int(sims))
round1 = range(Ndoors)
```

每种策略的记分板
跟踪获胜概率如何随模拟次数演变

```python
staywin, switchwin = 0, 0
Pstay = []
Pswitch = []
```

让我们开始交易吧！
藏有汽车的获胜门
我们的初始选择

```python
for i in listsims:
    car = choice(round1)
    pick1 = choice(round1)
```

蒙提可以选择的门

```python
monty = [n for n in round1
         if n!= car and n!= pick1]
```

蒙提打开的山羊门

```python
goat = choice(monty)
```

可以切换到的门

```python
round2 = [n for n in round1
          if n!= pick1 and n!=goat]
```

我们最终切换到的门

```python
pick2 = choice(round2)
```

将胜利（如果有）添加到记分板

```python
if pick1==car: staywin += 1
if pick2==car: switchwin +=1
```

每种策略的获胜概率

```python
p1 = staywin/(i+1)
p2 = switchwin/(i+1)
Pstay.append(p1)
Pswitch.append(p2)
```

绘制演变概率图

```python
plt.semilogx(listsims, Pstay, 'r',
             listsims, Pswitch, 'b')
```

显示概率极限（保留3位小数）

```python
plt.text(5e3, 0.36, f'Pr(win if stay)={p1:.3}')
plt.text(5e3, 0.7,f'Pr(win if switch)={p2:.3}')
plt.xlim([10, sims])
plt.ylim([0,1])
plt.xlabel('Number of simulations')
plt.ylabel('Probability of winning')
plt.title('Monty Hall sims. with 3 doors')
plt.grid('on')
plt.show()
```

### 7.8 正态分布

下图显示了一个垂直板，板上有多排钉子，微小的金属球穿过钉子下落，最终在底部被收集到垂直的列中。证明当钉子和球的数量很大时，列的高度服从正态分布。

![](img/3b19ef036102b26c72fe818c2c2f6c91_399_0.png)

这个装置是由英国博学家*弗朗西斯·高尔顿*（1822–1911）发明的。他异常广泛的学术贡献包括生物学、人类学、数学和统计学等领域。遗憾的是，他的遗产因其强烈倡导优生学（他本人创造了这个术语）而蒙上阴影。

高尔顿的装置可以简化建模如下：当一个球撞击一个钉子时，它以相等的概率向左或向右移动固定的距离Δx，然后垂直下落撞击下一个钉子。我们假设每个球在落入底部的收集列之一之前会遇到*N*个钉子。所有弹跳均被忽略。

在每次遇到钉子时，向左或向右移动的概率是一个伯努利试验（即抛硬币），其中*p* = ½。让我们将结果0定义为“向左”，“1”定义为“向右”。在§7.5中，我们看到*N*个伯努利试验的和服从二项分布（7.16）。因此，一个球在下落过程中向右移动*k*次的概率为

Pr(*k* 次向右移动) = $\binom{N}{k} \left(\frac{1}{2}\right)^k \left(\frac{1}{2}\right)^{N-k} = \frac{N!}{(N-k)!k!} \left(\frac{1}{2}\right)^N$。

设*x* = 0对应于板的中心。如果一个球向右移动*k*次，那么它必须向左移动*N* – *k*次（假设没有球被卡住）。因此，它最终落在板底部的距离为*x* = *k*Δx – (*N* – *k*)Δx = (2*k* – *N*)Δx。我们希望知道当我们从顶部释放更多球时*x*的分布。

#### 模拟

代码*normal.ipynb*模拟了具有$N$排钉子和$N_{\text{balls}}$个球的板。图7.12显示了在$N_{\text{balls}} = 20000$和$\Delta x = 1$的情况下，假设$N = 10, 50, 100$和$500$时，最终着陆距离$x$的分布。

（归一化的）直方图服从二项分布，这当然是一个离散分布。但随着$N$的增加，该分布可以用图中红色所示的钟形连续曲线很好地近似。

![](img/3b19ef036102b26c72fe818c2c2f6c91_400_0.png)

图7.12：直方图显示了使用20000个球模拟具有$N = 10, 50, 100, 500$排钉子的板的结果。最终着陆距离$x$的分布是二项分布。每个面板中的红色曲线显示了正态分布$N(0, N)$的近似。

#### 正态分布近似

图7.12中的红色曲线显示了*正态分布*的概率密度函数（pdf），记为$N(\mu, \sigma^2)$。正态分布，也称为*高斯分布*，是一种连续概率分布，其pdf为

$$f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{\frac{-(x-\mu)^2}{2\sigma^2}},$$

其中$\mu$是均值，$\sigma^2$是分布的方差。该分布是一条钟形曲线，关于$x = \mu$（其峰值所在）对称。当$x \to \pm\infty$时，pdf趋近于0。

正态分布是二项分布在大$N$下的良好近似，这归因于以下定理（证明见[62]）。

**定理7.2（棣莫弗-拉普拉斯）** *当$N$很大且$k$在$Np$附近时，我们有近似*

$$\binom{N}{k} p^k q^{N-k} \sim \frac{1}{\sqrt{2\pi\sigma^2}} e^{\frac{-(k-\mu)^2}{2\sigma^2}},$$

其中$\mu = Np$且$\sigma^2 = Npq$。

*换句话说，对于大量的试验$N$，二项分布$B(N, p)$趋近于具有与$B(N, p)$相同均值和方差的正态分布$\mathcal{N}(\mu, \sigma^2)$。*

这个定理的一个特例是由*亚伯拉罕·棣莫弗*（1667–1754）发现的，他是一位法国数学家，因逃避法国的宗教迫害而流亡英国。他是牛顿的密友，因其对概率和复数发展的贡献而被铭记。棣莫弗关于大$N$极限的初步结果后来被*皮埃尔-西蒙·拉普拉斯侯爵*（1749–1827）推广，他是一位多产的法国科学家，对概率、力学和天文学做出了深远贡献。练习5研究了棣莫弗-拉普拉斯近似在$N$和$k$变化时的准确性。

该定理告诉我们$k$（向右移动的次数）的渐近分布。然而，我们感兴趣的是着陆距离$x$的分布，因此需要进行一些转换。早些时候，我们发现

$$x = (2k - N)\Delta x.$$

假设$p = q = \frac{1}{2}$，根据定理7.2，向右移动的期望次数$\mu := E[k] = \frac{N}{2}$。取公式7.23的均值，我们有$\mu_x = (2\mu - N)\Delta x = 0$。这并不奇怪，因为总体上我们预期向右移动的次数与向左移动的次数一样多，导致均值$\mu_x = 0$。

接下来，为了找到方差$\sigma_x^2$，定理7.2给出$\sigma^2 = N/4$，所以$E[k^2] = (E[k])^2 + \sigma^2 = \frac{N^2+N}{4}$。使用公式7.23，我们发现

$$\sigma_x^2 = E[x^2] - (E[x])^2 = (4E[k^2] - 4NE[k] + N^2)(\Delta x)^2 = N(\Delta x)^2.$$

总之，图7.12中的红色曲线是正态分布$\mathcal{N}(0, N(\Delta x)^2)$的pdf，当$N$很大时，它为二项分布提供了良好的近似。

让我们快速测试一下这个近似的准确性。例如，当$\Delta x = 1$且$N = 50$个钉子时，一个球落在板中心（即需要$k = 25$次向右移动）的概率为

$$\Pr(k = 25) = \binom{50}{25} \left(\frac{1}{2}\right)^{50} \approx 0.1123.$$

另一方面，使用定理7.2，其中$\mu = 25$且$\sigma^2 = 25/2$，我们发现

$$\Pr(k=25) \approx \frac{1}{5\sqrt{\pi}} \approx 0.1128,$$

这看起来相当准确。这个近似表明，中心直方图条的高度大致等于正态分布峰值的高度。

或者，我们可以将中心直方图条（以$x=0$为中心）的面积近似为正态分布$\mathcal{N}(0, 50)$的pdf从$x=-1$到$x=1$的积分面积。这给出

$$\Pr(-1 < x < 1) = \frac{1}{\sqrt{100\pi}} \int_{-1}^{1} e^{-\frac{x^2}{100}} \, \mathrm{d}x \approx 0.1125,$$

这是一个更好的近似。这是*连续性修正*的一个例子，它广义上指用于提高使用连续分布近似离散分布时准确性的措施。

**讨论**

- **中心极限定理。** 定理7.2指出，$N$个独立伯努利随机变量的和收敛于正态分布。事实上，在§8.3中，我们将证明来自*任何*概率分布的$N$个独立随机变量的和也收敛于正态分布。这就是*中心极限定理*，是概率和统计学中最基本的结果之一。即使独立随机变量来自不同的分布（满足某些条件），该定理也成立。
- **现实世界中的正态分布。** 现实世界中的许多可观测量是来自不同概率分布的各种因素的净结果。得益于中心极限定理，正态分布似乎是许多现实世界现象的基础。例如：
    - 新生儿体重分布（见[215]）；
    - 成年人平均身高[177]；
    - 全球温度异常[90]。

## normal.ipynb（用于绘制图 7.13）

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import bernoulli
%matplotlib
```

小球数量
钉子行数

```python
Nballs = 25000
Nrows = 500
```

每次小球与钉子的碰撞都是一次伯努利试验
小球向左或向右移动距离 dx
用于存储每个小球的最终位置

```python
Ber = bernoulli(0.5)
dx = 1
X = []
```

每个小球的左/右（0/1）移动
向右移动的次数
每个小球的最终位置（公式 7.23）
存储它

```python
for i in range(Nballs):
    D = Ber.rvs(Nrows)
    rights = sum(D)
    x = (2*rights - Nrows)*dx
    X.append(x)
```

注意极端距离

```python
Max = max(X) + 4*dx
Min = min(X) - 4*dx
```

$\sigma^2$
正态分布拟合 $N(0, N(\Delta x)^2)$

```python
xN = np.linspace(Min, Max, 100)
sig2 = Nrows*dx**2
yN = np.exp(-0.5*xN**2/sig2)/np.sqrt(2*np.pi*sig2)
```

将柱状图中心置于 dx 的整数倍处
绘制柱高直方图

```python
fig, ax = plt.subplots(1,1)
bins = np.arange(Min, Max, 2*dx)-dx
ax.hist(X, bins, density=True, color='teal')
ax.set_xlabel('x')
ax.set_ylabel('Probability distribution')
ax.set_title(
    f'{Nballs} balls, {Nrows} rows of pegs')
ax.set_xlim([-round(Max),round(Max)])
```

叠加正态分布拟合曲线

```python
ax.plot(xN, yN, 'r', linewidth=2)
plt.grid('on')
plt.show()
```

### 7.9 泊松分布

> 在一个 $10 \times 10$ 的方格网格中随机放置 $N$ 个点。统计每个方格中落入的点数。
求一个方格中点数的概率分布。

![](img/3b19ef036102b26c72fe818c2c2f6c91_404_0.png)

我们关注的是事件在某个空间单位内发生的概率。我们假设这些事件的发生是随机的且相互独立。让我们从模拟这个问题开始。

#### 模拟

在代码 `poisson.ipynb` 中，通过选择 `Ndots` 对实数 $(x, y)$，将点随机分布在 $10 \times 10$ 的方格网格中。取 $(x, y)$ 的整数部分，即可得到每个点落入的方格的左下角坐标。每次模拟都会生成一个点数网格，从而得到一个显示每个方格点数分布的直方图。我们重复模拟 500 次。

图 7.13 显示了当 `Ndots` = 100、250、500、1000 时，归一化后的每个方格点数的直方图。归一化是通过将实际点数除以总点数得到的，因此柱子的高度可以解释为在一个方格中找到 `Ndots` 个点的概率。

结果显示分布始终是偏斜的（不对称的）。更具体地说，分布是*正偏*的，意味着它向左倾斜并带有一个长尾。计数更集中在较低的值上。

#### 泊松分布

考虑随机、独立且互斥（*即*两个事件不能同时发生）的事件。在固定的时间或空间间隔内发生 $k$ 个此类事件的概率（如我们在图 7.13 中看到的）由以下分布给出

$$\text{Pr}(k \text{ events occur}) = \frac{\lambda^k}{k!} e^{-\lambda}, \quad (7.24)$$

其中参数 $\lambda > 0$。我们称此分布为*泊松分布*，以法国数学家*西莫恩·德尼·泊松*（1781–1840）命名。关于泊松分布历史的有趣记述，请参见 [89]。泊松因其在概率论、复分析和数学物理多个领域的贡献而被后人铭记（回想一下我们在 §3.9 中遇到的泊松方程）。

泊松分布是离散的，由单个参数 $\lambda$ 确定。计算均值 $\mu$ 和方差 $\sigma^2$，我们发现

$$\mu = \sigma^2 = \lambda.$$

这意味着 $\lambda$ 就是在一个时间或空间间隔内发生的事件的平均数量。

在我们的模拟中，每个方格的平均点数为 $\mu = \text{Ndots}/100$。将其等同于 $\lambda$，并在图 7.13 的直方图上绘制泊松分布（黑线），我们观察到与数据拟合得非常好。

请注意，为了便于与直方图进行视觉比较，我们将点连接了起来——但要记住泊松分布当然是离散的。

![](img/3b19ef036102b26c72fe818c2c2f6c91_405_0.png)

#### 讨论

**现实世界中的泊松分布。** 泊松分布可用于建模在时间或空间间隔内发生罕见事件的概率。现实世界的应用包括：

- 二战期间伦敦被投下的炸弹数量（每平方公里）（参见 [44]）；
- 某地区每周心脏病发作的次数 [188]；
- 每平方度天空中观测到的遥远类星体的数量 [198]。

**泊松分布与二项分布的关系。** 对于罕见事件，二项分布可以用泊松分布很好地近似。更准确地说，如果 $n \rightarrow \infty$ 且 $p \rightarrow 0$，同时 $np = \lambda$（常数），那么对于 $k = 0, 1, 2, \dots$

$$\binom{n}{k} p^k (1-p)^{n-k} \rightarrow \frac{\lambda^k}{k!} e^{-\lambda}. \quad (7.25)$$

在实践中，当 $p$ 较小、$n$ 较大且 $np$ 适中时，这种近似很有用。

**泊松分布与正态分布的关系。** 我们在图 7.13 中观察到，随着点数的增加（例如当 Ndots = 1000 时），分布的不对称性变得不那么明显，分布开始类似于正态分布。这是由于以下极限：当 $\lambda$ 很大时，我们有

$$\frac{\lambda^k}{k!} e^{-\lambda} \approx \frac{1}{\sqrt{2\pi\lambda}} e^{-\frac{(x-\lambda)^2}{2\lambda}}, \quad (7.26)$$

其中右边是正态分布 $N(\lambda, \lambda)$ 的概率密度函数。结合这一观察结果和 (7.25)，我们推断出正态分布是二项分布在大 $N$ 时的一个很好的近似，这当然就是棣莫弗-拉普拉斯定理（定理 7.2）。

在练习 6 中，你将探讨近似式 (7.25) 和 (7.26) 的准确性。

**指数分布。** 如果在时间或空间间隔内发生的罕见事件数量服从泊松分布，那么两次连续发生之间的间隔服从*指数分布*

$$\text{Pr}(\text{interval length } = x) = \begin{cases} \frac{1}{\beta} e^{-x/\beta} & x > 0 \\ 0 & x \le 0, \end{cases} \quad (7.27)$$

其中参数 $\beta > 0$。在练习 7 中，你将探讨事件在时间间隔内发生的概率，并证明到达间隔时间服从指数分布。

## poisson.ipynb（用于绘制图 7.10）

```python
import numpy as np
import matplotlib.pyplot as plt
from math import factorial
%matplotlib
```

模拟次数

```python
sims = 500
```

每次模拟的点数
有 grid×grid 个方格
初始化随机数生成器
方格中点数的列表

```python
Ndots = 100
grid = 10
rng = np.random.default_rng()
Tally = []
```

在每次模拟中
初始化点数网格
随机散布点，存储它们的
(x, y) 坐标

```python
for sim in range(sims):
    Count = np.zeros((grid,grid))
    dotx = rng.uniform(0, grid, Ndots)
    doty = rng.uniform(0, grid, Ndots)
```

在每个散布的点处...
获取方格的左下角坐标
添加到网格中的点数计数中
将网格展平为一个长的一维数组
存储每次模拟的结果

```python
for x,y in zip(dotx,doty):
    n, m = int(x), int(y)
    Count[m,n] += 1
C = Count.flatten()
Tally = np.concatenate((Tally,C))
```

最高点数
将柱状图中心置于整数值处
绘制归一化计数的直方图

```python
Max = max(Tally)
xbins = np.arange(Max+2)
bins = xbins-0.5
prob = plt.hist(Tally, bins=bins,
                density=True, color='deeppink')
```

每个方格的平均点数
泊松分布拟合

```python
mean = Ndots/(grid**2)
Poisson = [mean**x*np.exp(-mean)/factorial(int(x)) for x in xbins]
```

绘制泊松分布（用黑线连接
离散点）

```python
plt.title(f'Dot count in a {grid}x{grid} grid'
          f' with {Ndots} dots')
plt.plot(xbins, Poisson, 'k')
plt.xticks(xbins)
plt.xlim([-0.5, Max+0.5])
plt.grid('on')
plt.show()
```

### 7.10 蒙特卡洛积分

> 计算下列积分。
a) $\int_0^1 \sqrt{1-x^2} \, \mathrm{d}x$, b) $\int_0^1 \frac{\tan^{-1} x}{x} \, \mathrm{d}x$, c) $\int_0^\infty e^{-x} \ln x \, \mathrm{d}x$,
d) $\int_0^1 \int_0^1 \int_0^1 \left\{ \frac{x}{y} \right\} \left\{ \frac{y}{z} \right\} \left\{ \frac{z}{x} \right\} \, \mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z$，其中 $\{x\}$ 表示 $x$ 的小数部分。

*蒙特卡洛方法*（以著名的赌场命名）利用随机数及其分布来解决那些原本过于困难或耗时的问题。在这里，我们将探讨随机数如何帮助我们进行数值积分。

$(a)$ 积分 $\int_0^1 \sqrt{1-x^2} \, \mathrm{d}x$ 表示半径为1的四分之一圆的面积，因此我们知道精确答案是 $\pi/4 = 0.785398\ldots$。评估这个面积的一种方法是在单位正方形 $[0, 1]^2$ 中选取许多随机点，并计算落在圆形扇形内的点的比例。换句话说，我们向单位正方形随机投掷飞镖，并计算比率

$$\frac{\text{落在 } y = \sqrt{1-x^2} \text{ 下方的飞镖数}}{\text{飞镖总数}}.$$

图 7.14 显示了当我们在单位正方形上投掷 $N = 10^3$, $10^4$ 和 $10^5$ 支飞镖时的结果。在练习8中，你将量化这种近似的误差，并证明它以 $N^{-1/2}$ 的速度缩小。

![](img/3b19ef036102b26c72fe818c2c2f6c91_408_0.png)

$(b)$ 飞镖法需要对每支使用的飞镖进行不等式测试。这里有一个更高效的蒙特卡洛方法，它不需要显式的不等式测试。

考虑积分

$$\int_a^b f(x) \, \mathrm{d}x.$$

假设在 $(a, b)$ 上，$f(x)$ 的平均值为 $\langle f(x) \rangle$。该积分所表示的面积可以表示为底为 $(b - a)$、高为 $\langle f(x) \rangle$ 的矩形的面积。

$$\int_a^b f(x) \, \mathrm{d}x = (b - a)\langle f(x) \rangle.$$

我们可以通过对 $N$ 个 $x_i$ 值进行采样（其中 $N$ 很大）来找到平均值 $\langle f(x) \rangle$ 的数值估计：

$$\langle f(x) \rangle \approx \frac{1}{N} \sum_{i=1}^N f(x_i).$$

因此，我们得到了一维蒙特卡洛积分的基本方程。

$$\int_a^b f(x) \, \mathrm{d}x = (b - a)\langle f(x) \rangle \approx \frac{b - a}{N} \sum_{i=1}^N f(x_i). \quad (7.28)$$

让我们将此方法应用于积分 $\int_0^1 (\tan^{-1} x)/x \, \mathrm{d}x$，从均匀分布 $U(0, 1)$ 中抽取 $N = 10^7$ 个 $x_i$ 值。以下是代码。

```python
import numpy as np
rng = np.random.default_rng()

f = lambda x: np.arctan(x)/x
xi = rng.random(int(1e7))
np.mean(f(xi))
```

输出：0.9159685092587398

当然，每次运行都会给出略有不同的答案。但这个答案有多精确？回想一下几何级数

$$\frac{1}{1 + x^2} = 1 - x^2 + x^4 - x^6 + \cdots$$

对于 $|x| < 1$ 成立。对两边从0到 $x$ 积分得到

$$\tan^{-1} x = x - \frac{x^3}{3} + \frac{x^5}{5} - \frac{x^7}{7} + \cdots$$

除以 $x$ 并再次从0到1积分得到

$$\int_0^1 \frac{\tan^{-1} x}{x} \, \mathrm{d}x = \int_0^1 \left( 1 - \frac{x^2}{3} + \frac{x^4}{5} - \frac{x^6}{7} \right) + \cdots$$
$$= 1 - \frac{1}{3^2} + \frac{1}{5^2} - \frac{1}{7^2} + \cdots$$
$$= G,$$

其中卡特兰常数 $G = 0.91596559 \ldots$。欧仁·查尔斯·卡特兰（1814–1894）是一位比利时数学家，我们现在除了常数G之外，还将他的名字与组合数学中的*卡特兰数*以及数论中现已证明的*卡特兰猜想*联系在一起。

知道积分的精确值使我们能够绘制蒙特卡洛积分中分数误差的大小作为 $N$（采样的随机点数）的函数。在图7.15中，每个蓝点是积分的一个蒙特卡洛估计值。

我们还绘制了通过这些对数数据点（logx, logy）的最佳拟合线（红色）。在Python中，我们可以通过以下语法找到最佳拟合多项式来实现这一点。

```python
from numpy.polynomial import Polynomial as P
poly = P.fit(logx, logy, 1).convert()
```

这里 poly 是一个1阶多项式对象（一条直线），使用最小二乘法计算（数学细节见§8.6）。该多项式可以作为函数调用，并且有一个属性 poly.coef——一个数组，其第 $i$ 个元素是 $x^i$ 的系数。

代码报告该直线的斜率约为 $-0.5$。这告诉我们误差以 $N^{-1/2}$ 的速度缩小。

![](img/3b19ef036102b26c72fe818c2c2f6c91_410_0.png)

图 7.15：使用蒙特卡洛积分（公式7.28）估计 $\int_0^1 (\tan^{-1} x)/x \, dx$ 的分数误差大小，作为采样点数 $N$ 的函数绘制。注意对数坐标轴。最佳拟合线的斜率告诉我们误差以 $N^{-1/2}$ 的速度缩小。

分数误差的大小距离机器精度还很远，这与第2章讨论的数值积分方法不同。例如，回想一下，使用 $N$ 个点，辛普森法则以 $N^{-4}$ 的速度缩小，这比 $N^{-1/2}$ 快得多。

虽然那些数值积分方法收敛更快，但它们确实要求采样点的数量随问题的维度而缩放。例如，要使用quad计算三重积分，需要一个 $N^3$ 点的3D网格来保持高精度。然而，使用 $N$ 个点的蒙特卡洛积分的精度始终约为 $N^{-1/2}$，与维度无关。用数学术语来说，我们说蒙特卡洛积分不受*维度灾难*的影响。

(c) 蒙特卡洛积分也可以适用于计算反常积分。让我们看看两种计算 $I := \int_0^\infty e^{-x} \ln x \, dx$ 的方法。

**方法1 - 新变量：** 我们可以变换积分，使定义域 $[0, \infty)$ 映射到，比如 $[0, 1]$。我们在§2.8中讨论过的一种方法是将区间 $[0, \infty) = [0, 1] \cup [1, \infty)$ 分开，并使用变量 $u = 1/x$ 将 $[1, \infty)$ 映射到 $[0, 1]$。这种变换的结果在公式2.17中给出，在这种情况下，它写作

$$I = \int_0^1 \left( e^{-x} - \frac{e^{-1/x}}{x^2} \right) \ln x \, dx. \qquad (7.29)$$

然后可以使用与(b)部分相同的蒙特卡洛代码进行计算。

**方法2 - 新概率分布：** 回想一下，如果 $x_i$ 是从概率分布 $p(x)$ 中抽取的，那么对于给定的函数 $f$，$f(x)$ 的平均值是

$$\langle f(x) \rangle = \int f(x) p(x) \, dx,$$

将此与手头的积分进行比较，我们看到 $\int_0^\infty e^{-x} \ln x \, dx$ 可以被视为 $\ln x$ 的平均值，其中 $x$ 是从 $p(x) = e^{-x}$ 中抽取的，$x \in (0, \infty)$。幸运的是，我们恰好见过这样的概率分布：它是指数分布（7.27），其中 $\beta = 1$。

方便的是，NumPy有一个现成的指数分布，我们可以轻松地从中采样随机数。在下面的代码中，使用从 $\beta = 1$ 的指数分布中抽取的 $10^7$ 个数字来计算积分。

```python
import numpy as np
rng = np.random.default_rng()
xi = rng.exponential(1, int(1e7))
np.mean(np.log(xi))
```

输出：-0.577228988705456

眼尖的读者可能会认出这非常接近 $-\gamma$，其中 $\gamma = 0.57721566 \ldots$，即我们在讨论调和级数（§1.5）时遇到的欧拉-马斯刻若尼常数。事实上，精确答案是 $-\gamma$。证明使用了巧妙的积分技巧，可以在[153]（公式5.4.3）中找到。

方法I和II的精度都是 $O(N^{-1/2})$，你将在练习9中验证这一点。在讨论部分，我们将解释 $N^{-1/2}$ 的来源。

(d) 在实践中，蒙特卡洛积分通常用于计算多重积分，因为传统的求积法会受到维度灾难的影响。相同的基本方程适用于任何维度：

$$\int_\Omega f(\mathbf{x}) \, d\mathbf{x} \approx \frac{\text{Vol}(\Omega)}{N} \sum_{i=1}^N f(\mathbf{x}_i) + O(N^{-1/2}), \qquad (7.30)$$

即使 $f$ 是一个不连续函数，比如本题中的被积函数。

以下是使用 $10^7$ 个采样点计算 $\int_0^1 \int_0^1 \int_0^1 \{x/y\} \{y/z\} \{z/x\} \, dx \, dy \, dz$ 的代码。注意取模运算符 `%` 如何用于求取一个数的小数部分。

```python
import numpy as np
rng = np.random.default_rng()

f = lambda x,y,z: (x/y %1)*(y/z %1)*(z/x %1)
N = int(1e7)
xi = rng.random(N)
yi = rng.random(N)
zi = rng.random(N)
np.mean(f(xi, yi, zi))
```

输出：0.09585272990649539

令人相当震惊的是，在文献 [208]（问题 49）中，对于一个更一般的问题，精确解被求得为 $1 - \frac{3}{4}\zeta(2) + \frac{1}{6}\zeta(3)\zeta(2) \approx 0.09585017 \dots$，其中 $\zeta$ 是黎曼 zeta 函数。其推导过程仅需本科数学知识，是一项优美的积分技巧。

最后，思考函数 $f(x, y, z) = \{x/y\} \{y/z\} \{z/x\}$ *看起来*如何似乎令人生畏，但或许我们可以通过绘制 $z = \{x/y\}$（见练习 9 中的图 7.20）来感知其不连续性。

#### 讨论

- **为什么误差按 $O(N^{-1/2})$ 缩减？** 我们现在讨论为什么蒙特卡洛积分的误差按 $N^{-1/2}$ 缩减。

  考虑同分布的随机变量 $X_i$（$i = 1, 2, \dots, N$），其中 $X_i = f(x_i)$（即给定函数在随机点 $x_i$ 处的值）。由公式 7.28 可知，积分 $\int_a^b f(x) \, dx$ 在 $N$ 很大时是随机变量

  $$Y := \frac{b-a}{N} \sum_{i=1}^N X_i$$

  均值的良好近似。

  蒙特卡洛积分的误差由 $Y$ 的方差（的平方根）决定。利用方差的基本性质（包括公式 7.10），我们得到

  $$\text{Var}(Y) = \frac{(b-a)^2}{N^2} \sum_{i=1}^N \text{Var}(X_i) = \frac{(b-a)^2}{N^2} \cdot N\sigma^2 = \frac{(b-a)^2\sigma^2}{N},$$

  其中 $\sigma^2$ 是每个 $X_i$ 的方差。对上述方程取平方根，得到误差的量级，它按 $N^{-1/2}$ 缩减（这也量化了图 7.15 中蓝点的分散程度）。对于更高维度的证明是相同的——只需将 $(b-a)$ 替换为积分域的体积即可。

- **图形渲染中的蒙特卡洛积分。** 蒙特卡洛积分是动画和游戏中实现逼真渲染的重要工具。特别是在求解*渲染方程* [107] 的近似解时，它是计算机图形学中的一个基本方程。渲染方程是一个积分方程，它通过追踪到达每个像素的光线路径来表达该像素的辐射度。关于蒙特卡洛积分在光线追踪和路径追踪渲染技术中作用的详细信息，请参阅 [46, 164]。

## montecarlo.ipynb（用于绘制图 7.15）

```python
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import Polynomial as P
from sympy import S
%matplotlib
```

用于绘制最佳拟合线

```python
f = lambda x: np.arctan(x)/x
```

待积分的函数 $f$

```python
Nlist = np.round(np.logspace(1,7,200))
```

要采样的点数列表（整数）（最高达 $10^7$）

```python
rng = np.random.default_rng()
```

初始化随机数生成器

```python
Err = []
```

用于存储相对误差

```python
G = S.Catalan
```

卡特兰常数（来自 SymPy）

```python
for N in Nlist:
    xi = rng.random(int(N))
    est = np.mean(f(xi))
    Err.append(float(abs(est/G -1)))
```

采样 $N$ 个随机点 $x_i \in [0, 1)$
$\langle f(x_i) \rangle$
存储 |相对误差|

```python
logx = np.log10(Nlist)
logy = np.log10(Err)
poly = P.fit(logx, logy, 1).convert()
yfit = 10**(poly(logx))
```

最佳拟合多项式（1次，对数数据）
最佳拟合线的 y 坐标

```python
plt.loglog(Nlist, Err, 'b.',
           Nlist, yfit, 'r')
plt.xlim(10, 1e7)
plt.xlabel(r'$N$ (number of points)')
plt.ylabel('|Fractional error|')
plt.title(f'Gradient = {poly.coef[1]:.3}')
plt.grid('on')
plt.show()
```

将相对误差绘制为蓝点
叠加红色最佳拟合线
显示斜率（$x$ 的系数）保留 3 位小数

### 7.11 布丰投针问题

> 一根长度为 $\ell$ 的针被投掷到一张画有平行水平线的大纸上，线间距为 $d$。求针与一条线相交的概率。

法国科学家和自然历史学家乔治-路易·勒克莱尔，布丰伯爵（1707–1788）于 1777 年提出了这个问题。让我们首先用蒙特卡洛模拟来研究这个场景，然后通过概率计算来讨论其解。

#### 模拟

我们首先固定针长 $\ell = 0.05$ 和线间距 $d = 0.1$。显然，这两个参数可以同时按比例缩放而不影响概率（即只有比值 $\ell/d$ 重要）。让我们将针投掷到一张“纸”上，这张纸是一个单位正方形 $[0, 1] \times [0, 1]$。在模拟中使用大量针，相交的概率可以估计为

$$\text{Pr(相交)} \approx \frac{\text{与线相交的针的数量}}{\text{针的总数}}. \tag{7.31}$$

这种模拟的可视化如图 7.16 的上图所示，其中使用了 100 根针。注意每根针有 11 条可能的线可以相交（如果一根针与线相交，则显示为红色）。

要“投掷”一根针，可以首先随机放置针的“头部”于点 $(x_{\text{head}}, y_{\text{head}})$，其中 $x_{\text{head}}$ 和 $y_{\text{head}}$ 是独立的随机数，每个都从 $U(0, 1)$ 中抽取。然后，我们从 $U(0, 2\pi)$ 中采样针与水平方向所成的角度 $\theta$。针的“尾部”则位于

$$(x_{\text{tail}}, y_{\text{tail}}) = (x + \ell \cos \theta, y + \ell \sin \theta).$$

检测针线相交的一种方法是检查 $y_{\text{head}}$ 和 $y_{\text{tail}}$ 是否满足条件

$$\lfloor y_{\text{head}}/d \rfloor \neq \lfloor y_{\text{tail}}/d \rfloor. \tag{7.32}$$

其中 $\lfloor \cdot \rfloor$ 表示向下取整函数（参见 §1.3 的讨论）。这个条件表明，当且仅当针的两端位于不同的水平线上方时，才存在相交。

在代码 `buffon.ipynb` 中，我们一次投掷 $10^6$ 根针到网格上，同时跟踪分数 (7.31) 的演变过程。结果（$\ell/d = 0.5$）如图 7.16 的下图所示。在针的数量达到一个不切实际的大数目之前，该分数波动相当剧烈，之后收敛到大约 0.318（这应该会阻止所有老师在课堂上尝试这个活动）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_415_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_415_1.png)

图 7.16：*上图*：使用 100 根针、$\ell/d = 0.5$ 的模拟，其中 32 根针与线相交（显示为红色）。*下图*：随着针的数量增加到 $10^6$，与线相交的针的比例（公式 7.31）的演变过程。

#### 使用联合概率分布进行分析

让我们尝试利用联合概率分布的概念来对这个问题进行解析处理。

设 $X$ 和 $Y$ 是从一个称为*联合概率分布* $f(X, Y)$（也称为*二元*分布）的单一概率分布中抽取的连续随机变量。概率 $x_1 < X < x_2$ 且 $y_1 < Y < y_2$ 通过积分联合分布得到，类似于一维情况，但这里需要一个二重积分。

$$\Pr(x_1 < X < x_2 \text{ 且 } y_1 < Y < y_2) = \int_{y_1}^{y_2} \int_{x_1}^{x_2} f(x, y) \, \mathrm{d}x \, \mathrm{d}y.$$

我们假设 $f$ 已归一化，使得 $\iint_{\mathbb{R}^2} f(x, y) \, \mathrm{d}x \, \mathrm{d}y = 1$。

两个随机变量 $X$ 和 $Y$ 是独立的，当且仅当存在一元概率分布 $g$ 和 $h$ 使得

$$f(X, Y) = g(X)h(Y). \tag{7.33}$$

证明见 [179]。让我们在布丰投针问题中找出两个独立的随机变量。

首先，设 $X$ 为针与水平方向所成的锐角大小（这里我们不需要区分针的头部和尾部）。那么，

$$X \sim g(X) := U(0, \pi/2).$$

设 $Y$ 为针的中点到最近水平线的距离。那么，

$$Y \sim h(Y) := U(0, d/2).$$

$X$ 和 $Y$ 是独立的，这是合理的。因此，联合概率分布变为

$$f(X, Y) = g(X)h(Y) = \begin{cases} \frac{4}{\pi d} & \text{如果 } 0 \le X \le \pi/2 \text{ 且 } 0 \le Y \le d/2, \\ 0 & \text{其他情况}. \end{cases}$$

左图显示了一个针与水平网格线（蓝色）成角度 $X$ 的例子，其中点到最近线的距离为 $Y$。我们推断，当且仅当

![](img/3b19ef036102b26c72fe818c2c2f6c91_416_0.png)

$$Y < \min\left(\frac{\ell}{2} \sin X, \frac{d}{2}\right).$$

时，针与一条水平线相交。

函数 $y = \min\left(\frac{\ell}{2} \sin x, \frac{d}{2}\right)$ 的行为取决于针是短针（$\ell < d$）还是长针（$\ell > d$）。该函数的图像如图 7.17 所示，其中 $\ell$ 跨越了短针和长针的边界。图像下的面积是积分 $\iint f(x, y) \, dx \, dy$ 中的积分域。

![](img/3b19ef036102b26c72fe818c2c2f6c91_416_1.png)

图 7.17：$y = \min\left(\frac{\ell}{2} \sin x, \frac{d}{2}\right)$ 在三种情况下的图像：$\ell < d$、$\ell = d$ 和 $\ell > d$（从左到右）。图像下的面积是 $\iint f(x, y) \, dx \, dy$ 的积分域。

如果针的长度较短（$\ell \le d$），那么我们自然有 $Y \le \frac{d}{2}$。在这种情况下，相交的概率很容易计算。

$$\begin{aligned} \Pr(\text{intersection if } \ell \le d) &= \int_0^{\pi/2} \int_0^{\frac{\ell}{2} \sin x} f(x, y) \, \mathrm{d}y \, \mathrm{d}x \\ &= \frac{2\ell}{\pi d} \int_0^{\pi/2} \sin x \, \mathrm{d}x \\ &= \frac{2\ell}{\pi d}. \end{aligned}$$

另一方面，如果针的长度较长，我们得到图 7.17 最右侧面板所示的情况。将积分区域分成两个区域，我们有：

$$\begin{aligned} \Pr(\text{intersection if } \ell > d) &= \int_0^{\sin^{-1}(d/\ell)} \int_0^{\frac{\ell}{2} \sin x} f(x, y) \, \mathrm{d}y \, \mathrm{d}x + \int_{\sin^{-1}(d/\ell)}^{\pi/2} \int_0^{d/2} f(x, y) \, \mathrm{d}y \, \mathrm{d}x \\ &= \frac{2\ell}{\pi d} \left( 1 - \sqrt{1 - \left(\frac{d}{\ell}\right)^2} \right) + 1 - \frac{2}{\pi} \sin^{-1} \frac{d}{\ell} \\ &= \frac{2}{\pi} \left( \frac{\ell}{d} - \sqrt{\left(\frac{\ell}{d}\right)^2 - 1} + \cos^{-1} \frac{d}{\ell} \right), \end{aligned}$$

其中我们使用了简单的三角恒等式简化了答案。最后，我们可以合并短针和长针的结果，并用比率变量 $r := \ell/d$ 来表示相交概率。

$$\Pr(\text{intersection if } \ell/d = r) = \begin{cases} \frac{2}{\pi} r, & \text{if } r \le 1, \\ \frac{2}{\pi} \left( r - \sqrt{r^2 - 1} + \cos^{-1}(1/r) \right), & \text{if } r > 1. \end{cases} \qquad (7.34)$$

这就是布丰投针问题的解。该函数的图像如图 7.18 所示。

请注意，当 $r = 0.5$ 时，我们得到概率 $1/\pi \approx 0.31831$，这与图 7.16 中的模拟结果一致。此外，在 $r$ 很大的极限情况下（当针的长度相对于线间距极长时），相交几乎是必然的，因为 $\lim_{r \to \infty} \Pr(r) = 1$。

#### 讨论

-   **几何概率** 关注的是在存在无限多种可能结果时，使用长度、面积或体积来度量概率。布丰投针问题是几何概率中最早的问题之一。另一个著名的几何概率问题是贝特朗弦问题（练习 11），因其悖论性地拥有无限多个解而臭名昭著。
-   **布丰的“面条”**。1860 年，数学家 J.-É. Barbier 在不使用积分的情况下，给出了布丰投针问题的一个优雅解。他的证明（在 [4, 77] 中讨论）还确立了一个显著的事实：平均穿线次数为 $2\ell/(\pi d)$，*与针的形状无关*（因此称为“面条”）。我们将在练习 10 中验证这个结果的一个特例。
-   **协方差矩阵。** 如果随机变量 $X$ 和 $Y$ 是从联合概率分布 $f(X, Y)$ 中采样的，我们可以使用由下式给出的*协方差*来量化 $X$ 和 $Y$ 之间的相关程度

$$\text{Cov}(X, Y) = E[XY] - E[X]E[Y].$$

请注意 $\text{Cov}(X, X) = \text{Var}(X)$。协方差通常表示为矩阵 $\Sigma_{ij} = \text{Cov}(X_i, X_j)$，它是方阵且对称。协方差矩阵在数据分析中起着关键作用，因为它量化了变量对之间的相互关系。更多内容见 §8.7。

![图 7.18：布丰投针问题的解。此图上有两条曲线，显示了相交概率作为 $r = \ell/d$ 的函数。红色曲线显示了使用每个 $r$ 值 $10^6$ 根针来估计相交概率所获得的模拟结果。蓝色虚线是精确解 (7.34)，与模拟结果几乎无法区分。](img/3b19ef036102b26c72fe818c2c2f6c91_418_0.png)

```python
# buffon.ipynb (用于绘制图 7.18 的下面板)

import numpy as np
import matplotlib.pyplot as plt
%matplotlib

# 总共要投掷多少根针？
# 指定 $d$ 和 $\ell$
# 初始化随机数生成器

Nmax = int(1e6)
d, ell = 0.1, 0.05
rng = np.random.default_rng()

Nlist = range(1, Nmax+1)
Prob =[]
count = 0

# 相交计数的滚动统计

# 一次投掷一根针到网格上
# 针“头部”的 y 坐标
# 针的方向
# 针“尾部”的 y 坐标

for N in Nlist:
    yhead = 10*d*rng.random()
    theta = 2*np.pi*rng.random()
    ytail = yhead + ell*np.sin(theta)

    # 检查相交条件 (7.32)
    # (使用整数除法) 并加到计数中

    if yhead//d != ytail//d:
        count += 1

    # 跟踪不断变化的相交针比例

    prob = count/N
    Prob.append(prob)

# 从 100 根针开始绘制结果

plt.semilogx(Nlist[100:], Prob[100:], 'b')
plt.xlabel('Number of needles')
plt.ylabel('Probability of intersection')
plt.xlim(1e2, Nmax)

# 显示最终估计值，保留 5 位小数

plt.title(f'Final probability = {prob:5}')
plt.grid('on')
plt.show()
```

### 7.12 练习

1.  使用 pascal.ipynb 作为这些练习的起点。

    a. 在 pascal.ipynb 中，一名学生建议将行

        a = a*(n-i)//(i+1)

        改为

        a *= (n-i)//(i+1)

        （这似乎是一件无害的事情）。为什么这会给出错误的答案？

    b. 生成如图 7.2 左侧面板所示的帕斯卡三角形。
        建议：要在宽度为 4 个字符的空间中打印居中对齐的字符串 s，请使用语法 `print('{:^4}'.format(s), end='')`
        然后，修改代码，使函数 binom 不被使用。相反，使用递归关系 (7.13)。这提高了效率并减少了冗余计算。

    c. （帕斯卡三角形中的斐波那契数列）生成帕斯卡三角形的左对齐版本。然后，生成并打印沿 45° 对角线的元素和。它们应该读作：

        1
        1
        1, 1
        1, 2
        1, 3, 1
        1, 4, 3

        等等。计算每一行的和，并观察斐波那契数列是如何得到的。
        初等证明见 [85]。

    d. （模 4 的帕斯卡三角形）使用 4 种不同的符号（或颜色）绘制模 4 的帕斯卡三角形图。对出现的模式做出猜想。
        建议。要更改 Unicode 符号的颜色，请查找“ANSI 颜色代码”。
        答案可在 [79] 中找到。

2.  （期望等待时间）使用 coin2.ipynb 作为以下练习的起点。

    a. 将每个序列中的投掷次数从 10 增加到 100。直方图有什么变化？什么保持不变？
        在以下问题中，将每个序列中的投掷次数保持为 100。

    b. 验证（使用 np.mean）HH 的期望（平均）位置是 5（忽略 HH 未出现的序列）。类似地，证明 TH 的期望位置是 3。
        期望等待时间是产生所需序列所需的平均投掷次数。因此，HH 和 TH 的期望等待时间分别为 6 和 4。
        证明 TH 出现在 HH 之前的概率约为 0.75。换句话说，TH 比 HH 更可能先出现，而不是相反。

    c. 找到序列 HTHH 出现的期望等待时间。对 TTHH 重复此操作。
        证明 TTHH 出现在 HTHH 之前的概率约为 0.64。
        你会发现 TTHH 的等待时间更长，但 TTHH 比 HTHH 更可能先出现！

    d. 在长度为 3 的 8 个序列中（例如 TTT, THT, ...），猜想哪一个具有最长的等待时间。哪一个具有最短的等待时间？用 Python 验证你的猜想。这个分析应该能让你在玩彭尼游戏时占据优势。详见 [155]。

3.  （生日问题 - 进一步探索）使用 birthday.ipynb 帮助你回答这些问题。

    a. 在我们的研究中，我们有精确解（公式 7.19）、线性近似（公式 7.20）和模拟结果（图 7.9）。让我们看看它们彼此之间的比较。

        i. 绘制 $n$ 人小组中至少有两人生日相同的精确概率（公式 7.19）作为 $n$ 的函数。读出概率超过 0.5 的位置。将此曲线插入图 7.9 的累积图中。它们是否吻合良好？
        ii. 绘制 $n \leq 100$ 时线性近似（公式 7.20）的分数误差。对于 $n = 23$，线性近似的精度（以小数位数计）如何？证明近似的最大误差出现在 $n = 26$。在该点近似是否仍然可用？
        iii. 通过对公式 7.20 求导，获得图 7.9 顶部所示概率分布的近似表达式。将此曲线绘制在直方图上。使用该表达式证明分布的峰值（众数）出现在 $n = \sqrt{365} + \frac{1}{2} \approx 20$。

    b. （推广生日问题）参考文献 [77] 对这些问题进行了很好的分析。

        建议：这些练习需要对代码 birthday.ipynb 进行非平凡的修改。或者，你可能希望采用全新的方法来解决问题，而不是基于 birthday.ipynb。例如，你可以通过从一个小的区间 $[\alpha, \beta]$ 中猜测 $n$ 来提高效率。对于每个 $n$，你可以快速模拟他们的生日并计算所需的概率。

        i. （超过 2 人共享生日）设 $P(n, k)$ 为 $n$ 人小组中至少有 $k$ 人共享同一生日的概率。对于给定的 $k$，我们希望找到最小的 $n$，使得 $P(n, k) > 0.5$。原始的生日问题对应于 $k = 2$ 的情况。修改 birthday.ipynb 以显示当 $k = 3$ 时，答案是 $n = 88$。列出 $k \leq 5$ 时的 $k$ 和 $n$ 表格。[有用的工具：np.histogram]
        ii. （多个共享生日）设 $P(n, k)$ 为在 $n$ 人中至少有 $k$ 个唯一共享生日的概率。对于给定的 $k$，我们希望找到最小的 $n$，使得 $P(n, k) > 0.5$。原始的生日问题对应于 $k = 1$ 的情况。修改 birthday.ipynb 以显示当 $k = 2$ 时，答案是 $n = 36$。列出 $k \leq 5$ 时的 $k$ 和 $n$ 表格。
        iii. （近似生日）设 $P(n, k)$ 为在 $n$ 人小组中，至少有 2 人的生日在彼此相邻的 $k$ 天内的概率。对于给定的 $k$，我们希望找到最小的 $n$，使得 $P(n, k) > 0.5$。原始的生日问题对应于 $k = 0$ 的情况。

## 4 *（蒙提霍尔问题 - 推广）* 让我们探讨蒙提霍尔问题的推广。理论讨论可参见 [176]。代码 `montyhall.ipynb` 可作为解决这些问题的起点。

a. *（多门情况）* 模拟有 $n$ 扇门、其中隐藏 1 辆车的蒙提霍尔问题，并假设在初始选择后，蒙提霍尔会揭示 $g$ 只山羊（其中 $0 \le g \le n - 2$）。重现图 7.11。检查模拟结果是否与精确解（公式 7.21）一致。
建议：使用 `random.sample()` 从列表中随机选择多个元素。

b. *（多车情况）* 模拟有 $n$ 扇门、其中隐藏 $c$ 辆车的蒙提霍尔问题，并假设在初始选择后，蒙提霍尔会揭示 $g$ 只山羊。在这种情况下，可以证明换门后获胜的概率变为
$$\frac{c(n-1)}{n(n-g-1)}$$
这是单车概率（公式 7.21）的 $c$ 倍。验证这对几个 $c$ 值成立。

c. *（多次换门）* 假设有 4 扇门，门后有 3 只山羊和 1 辆车。
假设蒙提霍尔会揭示 2 只山羊，而我们有权换门 2 次。换句话说，我们有以下事件序列：
选择一扇门 $\rightarrow$ 蒙提霍尔揭示一只山羊 $\rightarrow$ 换门/不换 $\rightarrow$ 蒙提霍尔揭示另一只山羊 $\rightarrow$ 换门/不换 $\rightarrow$ 揭示车辆
模拟此场景。证明换门两次的获胜概率为 0.625。证明存在更好的策略。

5 以 `normal.ipynb` 作为这些问题的起点。

a. 不对 $N$ 个伯努利试验求和，而是使用 `scipy.stats.binom` 来获得图 7.12 中的直方图。

b. 研究向左偏置的影响。例如，假设在每个球-钉相遇处，球向左移动的概率为 0.6（可能是由于板左侧放置了磁铁）。绘制所得分布。正态近似是否仍然有效？

c. 本练习探讨使用正态分布近似二项分布（定理 7.2）时的准确性。
假设 $p = 0.5$，在 $k$-$N$ 平面上绘制分数误差绝对值的热图。你应该得到类似这样的结果。

![](img/3b19ef036102b26c72fe818c2c2f6c91_423_0.png)

图 7.19：使用正态分布近似二项分布（$p = 0.5$）时的误差。最暗的区域要么无效（$k > N$），要么过大（分数误差 >1）。像素越亮，精度越高。

建议：可以使用 `imshow` 将绝对误差的 $\log_{10}$ 作为大矩阵的元素显示。条目越负，近似效果越好。如果误差太大（>1）或 $k > N$，则将元素设为 1。
有趣的是，在 $k \approx Np$ 附近有 4 条（亮黄色）线，在这些线上近似效果异常好。你认为近似在哪个区域是合理准确的？（这有点主观。）用不等式描述该区域。
对 $p = 0.1$ 和 $p = 0.9$ 重复此分析。

d. *（挑战性）* 研究从高尔顿板中移除一个钉子对分布的影响。

## 6 *（泊松近似的准确性）*

a. 让我们探讨使用泊松分布近似二项分布（公式 7.25）的准确性。
通过在 $p$-$N$ 平面（固定 $k$）上绘制分数误差绝对值的热图来实现，类似于上一练习中的图 7.19。现在增加 $k$。如果你有冒险精神，可以加入一个 $k$ 从 0 到 $N$ 的滑块。
有一个经验法则说，如果 $n > 20$ 且 $p < 0.05$，则近似 7.25 是合理的。根据你的结果评论这一说法。

b. 量化使用泊松分布近似正态分布（公式 7.26）的准确性。首先固定 $k$，然后绘制*绝对误差*作为 $\lambda$ 函数的图。
另一个经验法则是，近似 7.26 在 $\lambda > 20$ 时是合理的。
根据你的结果评论这一说法。

## 7 *（用泊松分布表征放射性）* 以 `poisson.ipynb` 作为本题的起点。

a. 一块放射性元素以恒定的平均速率 $\lambda$ 粒子/分钟发射 $\alpha$ 粒子（假设该元素具有非常长的半衰期）。在实验室中，发现 100 分钟内总共发射了 $N$ 个粒子。在多少个 1 分钟间隔内，我们可以期望检测到 $k$ 个发射粒子？（其中 $k = 0, 1, 2, \dots$）
这个问题可以看作是 §7.9 中讨论的点散射问题的一维版本。让我们模拟这种情况。
首先在（时间）域 $[0, 100]$ 上随机选择 $N$ 个实数。这些是粒子被检测到的时间。
通过修改 `poisson.ipynb`，生成每个单位长度（1 分钟）间隔内粒子计数的直方图。对 $N = 50, 100, 200$ 等进行此操作。证明计数分布可以用 $\lambda = N/100$ 的泊松分布很好地描述。

b. 当 $N = 50$ 时，绘制粒子到达间隔时间（即两次连续检测之间的时间）的直方图，单位为分钟。证明该分布大致遵循指数分布（7.27），其中 $\beta =$ 平均到达间隔时间。

## 8 *（蒙特卡洛积分 - 飞镖法）*

a. 编写一个代码，生成图 7.14 中所示的每个散点图。
b. 绘制分数误差作为所用点数的函数。以图形方式证明误差按 $N^{-1/2}$ 缩放。
c. 绘制正方形 $S = \{(x, y) \in [-2, 2] \times [-2, 2]\}$ 中满足不等式
$$(x - 2y)^2 \geq (x - y + 1)^2 \cos(x + y)$$
的区域。
估计该面积。

## 9 *（更多蒙特卡洛积分）* 以 `montecarlo.ipynb` 作为这些问题的起点。

a. 以图形方式证明积分 (c) 和 (d) 的评估精度为 $\mathcal{O}(N^{-1/2})$（即蒙特卡洛积分不受维度灾难的影响）。你的图应都类似于图 7.15。

b. 使用蒙特卡洛积分计算以下积分。
i) $\int_0^\infty \frac{\cos x}{1 + x^2} \, \mathrm{d}x$
ii) $\int_{-\infty}^\infty \cos x e^{-x^2/2} \, \mathrm{d}x$
iii) $\int_0^1 \int_0^1 \left\{ \frac{x}{y} \right\} \, \mathrm{d}x \, \mathrm{d}y$
iv) $\int_0^\pi \int_0^\pi \int_0^\pi \frac{\mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z}{3 - \cos x - \cos y - \cos z}$。

答案：i) $\frac{\pi}{2e}$（来自 [208] 问题 51）。
ii) $\sqrt{\frac{2\pi}{e}}$（来自 [153] 公式 3.1.5）。尝试通过从正态分布中采样 $x$ 来完成此操作。
iv) 查阅 *Watson 三重积分* [209]。
iii) $\frac{3}{4} - \frac{\gamma}{2}$。一个有趣的练习是在正方形 $[0, 1]^2$ 上绘制函数 $z = \left\{ \frac{x}{y} \right\}$ 的热图。一种方法是修改代码 `mandelbrot.ipynb`（§4.8）。你应该得到类似图 7.20 的结果，这可能会启发一种手工解决问题的方法。

![](img/3b19ef036102b26c72fe818c2c2f6c91_425_0.png)

图 7.20：函数 $z = \left\{ \frac{x}{y} \right\}$。

## 10 *（布丰投针的更多乐趣）* 使用 `buffon.ipynb` 来帮助你解决这些问题。

a. 绘制图 7.16 的顶部面板。建议：要仅显示水平网格线，请使用 `plt.grid(axis='y')`。
b. 固定 $r = 0.5$。绘制从模拟中获得的相交概率与精确答案（7.34）之间的（绝对）分数误差。获得误差与 $N$ 的关系图，并推测误差项如何随 $n$ 缩小。
c. 尝试实验一种场景，其中一些针长，一些针短。通过从均匀分布 $U(0, 2d)$ 中抽取 $\ell$ 来实现。数值计算相交概率。
d. 针应该多长才能保证相交概率至少为 0.9？你可以通过图形方式求解，或使用 §1.9 中讨论的求根方法。
e. 如果我们添加垂直网格线会怎样？（这样纸张就是 $d \times d$ 的方格网）。绘制概率作为 $r = \ell/d$ 函数的图。在短针情况下（$\ell < d$），你应该得到答案 $\ell(4d - \ell)/\pi d^2$。查阅 *布丰-拉普拉斯问题*。

f. 在原始的布丰投针问题中，验证无论针是长是短，平均交点数均为 $2\ell/\pi d$。

g. 不用针，改用周长为 $\ell$ 的*圆*投掷到网格上。证明平均交点数保持不变。
绘制图表以展示交点概率如何依赖于 $\ell$。

11（*伯特兰悖论*）一个等边三角形内接于一个圆。假设*随机*选择一条弦（弦是连接圆周上两点的直线）。求该弦长大于三角形一边长的概率。
法国数学家*约瑟夫·伯特兰*（1822–1900）在1889年提出了这个问题，并给出了三个看似正确但彼此不同的解。这后来被称为*伯特兰悖论*。让我们用Python来模拟它们。
假设圆的半径为1，因此内接等边三角形的边长为 $\sqrt{3}$。将原点 $O$ 置于圆心。

- a. 在圆周上随机选取两点 $P = (\cos \theta_1, \sin \theta_1)$ 和 $Q = (\cos \theta_2, \sin \theta_2)$，其中 $\theta_1, \theta_2$ 从 $[0, 2\pi)$ 中随机选取（使用均匀分布）。计算距离 $PQ$。
证明对于大量弦，解为 1/3。
- b. 以随机角度 $\theta \in [0, 2\pi)$ 画一条半径。在半径上随机选取一点 $P$，并构造一条通过 $P$ 且垂直于该半径的弦。注意 $|OP| \in [0, 1]$。测量弦的长度。
证明对于大量弦，解为 1/2。
- c. 在圆内随机选取一点 $(r \cos \theta, r \sin \theta)$，其中 $r \in [0, 1]$ 且 $\theta \in [0, 2\pi)$。
令此点为弦的中点。测量弦的长度。
证明对于大量弦，解为 1/4。

所有三个解都可以通过解析方法得到（例如，参见 [77]）。实际上，存在无穷多个解，这取决于弦是如何*随机*选取的。更多讨论请参见 [31,99]。

附加问题：在每种方法中，绘制圆内所有弦。这些弦是否看起来均匀地覆盖了圆？

## 第八章

## 统计学

![](img/3b19ef036102b26c72fe818c2c2f6c91_428_0.png)

图 8.1：许多人知道*弗洛伦斯·南丁格尔*（1820–1910）是现代护理学的先驱，但她也对统计学做出了重大贡献，尤其是在数据可视化方面。她是英国皇家统计学会的第一位女性会士。图片来自 [212]

统计学指的是数据的收集、分析和解释的科学。我们将使用概率论来帮助我们从数学上描述数据，并根据数据对总体进行推断。

入门统计学有时在学校（以及许多在线教程中）被当作一门算法学科来教授，要求学生遵循分步指南来获得，例如，*z*分数、*p*值或置信区间（我们很快将讨论所有这些概念）。在此过程中，学生学习如何快速查阅冗长的统计表，并使用高级计算器上的统计函数。

在本章中，我们将看到Python如何将我们从上述古老的方法中解放出来。具体来说，

- Python允许数据被可视化（如直方图、散点图、等高线图*等*），从而便于解释。
- 统计推断通过可视化自然得出，无需依赖神奇的公式和指南。
- 涉及复杂概率分布的计算可以轻松完成，无需统计表。

本章内容包括传统大学预科和大学一年级统计学课程的一些重点，包括中心极限定理、假设检验和线性回归。然而，我们的讨论将侧重于可视化和数值实验。

在本章末尾，我们还将讨论两个更高级的主题，即贝叶斯统计和机器学习。这些主题通常不是大学数学学位标准课程的一部分（除非你修读以统计为重点的课程），但它们在当今数据驱动的世界中如此重要，以至于不在此处包含它们是不可想象的。它们成为每个大学数学科学学位核心部分只是时间问题。

我们不假设你已经学习过一些统计学。虽然我们力求尽可能自成体系，但有时你可能希望参考其他能更清晰、更透彻地解释统计概念的参考文献。

有许多优秀的统计学入门教科书，提供由现实世界应用引导的现代阐述。其中，我们推荐 [160, 179, 216]。关于以Python为主导的统计学教科书，请参见 [92, 110, 205]。其他参考文献将在过程中推荐。

### 8.1 统计学基本概念

我们将需要第7.2节涵盖的概率基本概念，包括随机变量、概率密度函数（pdf）、累积分布函数（cdf）、均值和方差。在继续之前，学习第7章可能会对你有所帮助。

#### 概率分布

你需要熟悉最常见的概率分布，如均匀分布、正态分布和二项分布。我们还将遇到以下分布（按在本章中出现的顺序）。

- 柯西分布
- 反正弦分布
- 贝茨分布
- 三角分布
- 学生 $t$ 分布
- 卡方（$\chi^2$）分布
- 卡（$\chi$）分布
- 伽马分布
- 贝塔分布

关于统计分布的百科全书式研究，请参见 [66]。

在Python方面，我们将使用 `scipy.stats` 从不同分布中抽取样本（或*随机变量*）。样本存储为数组。以下是一些示例：

| 从概率分布中抽样 | |
| :--- | :--- |
| i) 从均匀分布 $U(0, 1)$ 中抽取5个数字 $x \in [0, 1]$ | `from scipy.stats import uniform, norm, binom`<br>`X = uniform.rvs(size=5)` |
| ii) 从（标准）正态分布 $\mathcal{N}(0, 1)$ 中抽取4个数字 $y \in \mathbb{R}$ | `Y = norm.rvs(size=4)` |
| iii) 从二项分布 $B(9, k)$ 中抽取3个整数 $(0 \le k \le 9)$，其中 $p = 0.5$ | `K = binom.rvs(9, 0.5, size=3)` |
| iv) 与 (iii) 相同，但输出是可复现的（为 `random_state` 选择你最喜欢的非负整数） | `K = binom.rvs(9, 0.5, size=3, random_state=74)`<br>输出 = [3, 6, 6] |

#### 标准概率分布

我们在第7.8节研究了正态分布 $\mathcal{N}(\mu, \sigma^2)$。当 $\mu = 0$ 且 $\sigma = 1$ 时，$\mathcal{N}(0, 1)$ 的概率密度函数 $\phi$ 和累积分布函数 $\Phi$ 由下式给出

$$\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}, \quad (8.1)$$
$$\Phi(x) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^x e^{-t^2/2} \, \mathrm{d}t. \quad (8.2)$$

这些被称为*标准正态分布*的pdf和cdf，它在统计学中扮演着非常重要的角色。

如果 $(\mu, \sigma^2) \neq (0, 1)$，我们可以通过代换 $z = \frac{x-\mu}{\sigma}$（称为*z分数*）来*标准化*该分布。更精确地说，随机变量 $X$ 服从 $\mathcal{N}(\mu, \sigma^2)$ 当且仅当标准化变量

$$Z = \frac{X - \mu}{\sigma} \quad (8.3)$$

服从 $\mathcal{N}(0, 1)$。

更一般地，我们可以通过将变换 (8.3) 几何地视为将图形 $y = f(x)$ 按因子 $\sigma$ 缩放（放大），然后向右平移 $\mu$ 个单位，来标准化任何概率密度函数 $f(x)$。

在Python中，我们可以通过指定可选参数 `scale` 和 `loc` 来从非标准概率分布中抽样，这些参数执行标准pdf的缩放和平移。以下是一些示例：

| 从缩放/平移的概率分布中抽样 | |
| :--- | :--- |
| i) 从均匀分布 $U(1, 3)$ 中抽取一个数字 $x \in [1, 3]$<br>注意：$x \in [\text{loc}, \text{loc} + \text{scale}]$ | from scipy.stats import uniform, norm<br>x = uniform.rvs(scale = 2, loc = 1) |
| ii) 从正态分布 $\mathcal{N}(\mu = -1, \sigma^2 = 4)$ 中抽取一个数字 $y \in \mathbb{R}$<br>注意：$\mu = \text{loc}, \sigma = \text{scale}$ | y = norm.rvs(scale = 2, loc = -1) |

#### 独立同分布随机变量

我们将讨论多个随机变量组合的统计性质。例如，如果 $X_1 \sim \mathcal{N}(0, 1)$ 且 $X_2 \sim \mathcal{N}(1, 2)$，我们可能会问和 $X_1 + X_2$ 服从什么分布。

如果 $X_1$ 和 $X_2$ 具有相同的概率分布，则称它们为*同分布*随机变量。更精确地说，令 $F_1$ 和 $F_2$ 分别为 $X_1$ 和 $X_2$ 的累积分布函数。那么 $X_1$ 和 $X_2$ 是*同分布*的，如果对于所有 $x \in \mathbb{R}$，$F_1(x) = F_2(x)$。

如果

> $\Pr(X_1 \in A \text{ and } X_2 \in B) = \Pr(X_1 \in A) \Pr(X_2 \in B)$，

则称 $X_1$ 和 $X_2$ 是*独立*随机变量（我们在公式7.3中讨论过这个条件）。

当 $X_1$ 和 $X_2$ 是*独立同分布*随机变量时，我们通常将其缩写为“$X_1$ 和 $X_2$ 是独立同分布随机变量”。

#### 样本统计量

在统计学中，我们经常面对一个小样本，并从中推断关于总体的信息。我们使用不同的符号来区分样本的均值和方差与总体的均值和方差：

| | 总体 | 样本 |
| :--- | :---: | :---: |
| 均值 | $\mu$ | $\bar{x}$ |
| 方差 | $\sigma^2$ | $s^2$ |

给定从总体中抽取的 $n$ 个数字 $x_1, x_2, \ldots, x_n$，我们可以计算*样本均值* $\bar{x}$，如下：

> $$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i. \qquad (8.4)$$

假设我们重复抽取 $n$ 个样本并多次计算样本均值。考虑随机变量 $\bar{X}$，它可以取样本均值的所有可能值：

### 8.1 统计学基本概念

$$\bar{X} = \frac{1}{n} \sum_{i=1}^{n} X_i, \quad (8.5)$$

其中 $X_i$ 是独立同分布的随机变量，满足 $E[X_i] = \mu$ 且 $\text{Var}(X_i) = \sigma^2$。

$\bar{X}$ 能告诉我们关于总体均值 $\mu$ 的什么信息呢？自然地，我们会期望随着重复抽取 $n$ 个样本多次，$\bar{X}$ 的期望值会趋近于 $\mu$。事实确实如此，因为：

$$E[\bar{X}] = E\left[\frac{1}{n} \sum_{i=1}^{n} X_i\right] = \frac{1}{n} \sum_{i=1}^{n} E[X_i] = \frac{1}{n} n\mu = \mu, \quad (8.6)$$

这里我们使用了算子 $E$ 的线性性质（参见公式 7.7）。

当一个样本统计量 $T$ 的期望值与总体参数 $\theta$ 重合时，我们称 $T$ 是 $\theta$ 的*无偏*估计量。在我们的例子中，我们刚刚证明了 $\bar{X}$ 是 $\mu$ 的无偏估计量。

同样值得注意的是

$$\text{Var}(\bar{X}) = \text{Var}\left(\frac{1}{n} \sum_{i=1}^{n} X_i\right) = \frac{1}{n^2} \sum_{i=1}^{n} \text{Var}(X_i) = \frac{1}{n^2} n\sigma^2 = \frac{1}{n} \sigma^2, \quad (8.7)$$

这里我们使用了 Var 算子的性质 (7.11) 以及 $X_i$ 是独立变量的事实。

$\sigma^2$ 的无偏估计量是什么样子的？有人可能会猜测随机变量

$$\hat{S}^2 = \frac{1}{n} \sum_{i=1}^{n} (X_i - \bar{X})^2$$

是总体方差的一个良好估计（因为这反映了总体方差的定义 (7.8)）。然而，下面的推导表明 $\hat{S}^2$ 不是 $\sigma^2$ 的无偏估计量。首先，注意简化过程

$$\hat{S}^2 = \frac{1}{n} \sum_{i=1}^{n} (X_i^2 - 2X_i\bar{X} + \bar{X}^2)$$
$$= \frac{1}{n} \sum_{i=1}^{n} X_i^2 - 2\bar{X} \left(\frac{1}{n} \sum_{i=1}^{n} X_i\right) + \frac{\bar{X}^2}{n} \sum_{i=1}^{n} 1$$
$$= \frac{1}{n} \sum_{i=1}^{n} X_i^2 - 2\bar{X}^2 + \bar{X}^2$$
$$= \frac{1}{n} \sum_{i=1}^{n} X_i^2 - \bar{X}^2.$$

取期望值并使用公式 8.6-8.7，我们得到

$$E[\hat{S}^2] = \sigma^2 + \mu^2 - E[\bar{X}^2]$$
$$= \sigma^2 + \mu^2 - (\text{Var}(\bar{X}) + \mu^2)$$
$$= \frac{n-1}{n} \sigma^2.$$

由于期望值不等于 $\sigma^2$，我们说 $\hat{S}^2$ 是一个*有偏估计量*。这也意味着 $\sigma^2$ 的无偏估计量 $S^2$ 可以通过一个简单的调整得到。

$$S^2 := \frac{n}{n-1}\hat{S}^2 \implies E[S^2] = \sigma^2. \quad (8.8)$$

这意味着，给定一个包含 $n$ 个数字 $x_1, x_2, \dots, x_n$ 的样本，我们应该使用以下公式计算*调整后的样本方差*

$$s^2 = \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar{x})^2. \quad (8.9)$$

我们将始终把“样本方差”一词理解为调整后的方差。然而，对于较大的 $n$，这种调整的影响微乎其微。

这里还有两个有用的样本统计量：*中位数*和*众数*。
给定一个包含 $n$ 个数字的样本 $x_1, x_2, \dots, x_n$，我们将它们按升序排列，并将有序列表重新标记为 $y_1, y_2, \dots, y_n$。*中位数*定义为

$$\text{Median} = \begin{cases} y_{(n+1)/2} & \text{if } n \text{ is odd}, \\ \frac{1}{2} (y_{n/2} + y_{(n/2)+1}) & \text{if } n \text{ is even}. \end{cases}$$

其直观含义是中位数将有序样本分成相等的两半。
最后，*众数*是样本中出现频率最高的值。

以下是一些用于计算样本统计量的有用 Python 函数。在使用 Python 验证之前，请尝试手动计算它们。

| 计算样本统计量 | |
| :--- | :--- |
| 我们的样本 | `import numpy as np`<br>`from scipy import stats`<br>`A = [3, 1, 4, 1, 5, 9]` |
| 均值 | `np.mean(A)` |
| 中位数 | `np.median(A)` |
| 众数 | `stats.mode(A, keepdims=False)` |
| 样本方差 (公式 8.9) | `np.var(A, ddof=1)` |
| 未调整方差 | `np.var(A)` |

参数 `ddof` 代表“自由度减少量”。让我们澄清这个术语。
我们的样本包含 6 个观测值（$x_i, i = 1, 2, \dots, 6$）。计算样本方差 $s^2$ 的要素是：$x_1$ 到 $x_6$，加上样本均值 $\bar{x}$。但知道 $\bar{x}$ 意味着并非所有 6 个数字都是独立的：我们可以从知道 5 个数字和样本均值推算出第 6 个数字。在这种情况下，我们说只有 5 个自由度。这对应于调整后方差公式中的系数 $\frac{1}{5}$。
Scipy 的 `ddof` 计算由于额外已知参数导致的自由度减少量。我们将在 §8.4 中再次讨论自由度。

### 8.2 统计软件包基础

在本章中，我们将使用 3 个流行的统计库，即 *Pandas*、*Seaborn* 和 *Scikit-learn*。这与前面章节有很大不同，我们之前尽量减少使用专业库。然而，由于它们在数据科学中的流行，我们在此包含了它们。

#### Pandas

Pandas<sup>1</sup> 是一个用于轻松处理和分析数据的 Python 库。在 Pandas 中，数据不是存储为 NumPy 数组，而是存储为*序列*（用于一维数据）或*数据框*（二维）。使用数据框类似于使用 Excel 电子表格，但具有更多的数学逻辑，而且我们敢说，更少的挫败感。
Pandas 传统上使用以下行导入：

```python
import pandas as pd
```

在 §8.6（关于线性回归和辛普森悖论）中，我们将使用 Pandas 处理数据文件。这是实际数据分析中的一项重要技能，因为数据通常存储在多个大型文件中，可能需要合并或修剪。

#### Seaborn

Seaborn<sup>2</sup> 是由 Michael Waskom 在 2012 年创建的数据可视化库。Seaborn 简化了创建美观数据可视化的过程，否则仅使用 Matplotlib 制作这些可视化将会很困难且耗时。
Seaborn 传统上使用以下行导入：

```python
import seaborn as sns
```

在 §8.3（关于中心极限定理）中，我们将使用 Seaborn 绘制直方图（比我们在 §7.5 中使用 Matplotlib 绘制直方图要容易得多）。更多 Seaborn 功能将在练习中探索。

#### Scikit-learn

本章最后一节将使用 *scikit-learn*<sup>3</sup>（通常缩写为 *sklearn*）探索机器学习主题。
Sklearn 是一个 Python 库，最初由 David Cournapeau 编写，自 2013 年起公开可用。你需要 sklearn 版本 1.2.2 或更高版本。要检查你可能已有的版本，请运行以下两行：

```python
import sklearn
sklearn.__version__
```

最后：尽管我们将使用 Python 探索统计学，但统计学家首选的编程语言不是 Python，而是 $R^4$。有关 R 的良好介绍，请参见 [193]。

<sup>1</sup> https://pandas.pydata.org
<sup>2</sup> https://seaborn.pydata.org
<sup>3</sup> https://scikit-learn.org
<sup>4</sup> https://www.r-project.org

### 8.3 中心极限定理

> 考虑从均匀分布 $U(0, 1)$ 中随机抽取的 $n$ 个数字 $x_1, x_2, \dots, x_n$。令 $\bar{x} := \frac{1}{n} \sum_{i=1}^n x_i$ 为样本均值。当 $n = 100$ 时，求 $\bar{x} > 0.55$ 的概率。

我们感兴趣的是样本均值的概率分布，其中样本是从某个底层分布（例如本例中的 $U(0, 1)$）中抽取的。令随机变量 $\bar{X}$ 表示 $n$ 个样本所有可能的均值。

让我们用一些 $n$ 值进行实验。当 $n = 1$ 时，样本均值就是样本本身，因此 $\bar{X}$ 的分布就是 $U(0, 1)$。

当 $n = 2$ 时，从 $U(0, 1)$ 中抽取一对数字 $x_1$ 和 $x_2$，然后取平均值。我们注意到，与平均值为，比如 0.99 或 0.01 的数字对相比，平均值为 0.5 的数字对要多得多。因此，我们预期 $\bar{X}$ 的概率分布将在 0.5 处达到峰值，并在 $\bar{X} = 0$ 和 $\bar{X} = 1$ 处下降到 0。

使用 Python 模拟更多 $n$ 值的问题，我们得到图 8.2。这里，从 $U(0, 1)$ 中抽取 $n$ 个样本（$n = 1, 2, 3, 10$），并重复 $10^4$ 次。所示的直方图（使用 Seaborn 绘制）是在区间 $(0, 1)$ 上使用 25 个分箱绘制的归一化频率。这些是 $\bar{X}$ 概率分布的良好近似。

随着 $n$ 的增加，$\bar{X}$ 的分布趋近于一个熟悉的形状，即正态分布。进一步观察，当 $n = 100$ 时，$\bar{X}$ 的分布（如图 8.3 顶部面板所示）实际上可以用 $\mathcal{N}(\mu_{\bar{X}}, \sigma_{\bar{X}})$（概率密度函数显示为红色曲线）来近似，其中

$$\mu_{\bar{X}} \approx 0.5, \quad \sigma_{\bar{X}} \approx 0.029. \tag{8.10}$$

在代码 CLT.ipynb 中，我们直接从模拟的 $\bar{x}$ 值列表中近似 $\mu_{\bar{X}}$ 和 $\sigma_{\bar{X}}$。请记住，此时正态近似只是一个猜想——我们很快将证明这一点。

现在让我们解决这个问题：$\bar{x} > 0.55$ 的概率是多少？在一次模拟运行中，在 $10^4$ 个样本均值中，代码报告有 420 个数字大于 0.55。因此，我们可以说

$$\Pr(\bar{X} > 0.55) \approx 420/10^4 \approx 0.042. \tag{8.11}$$

或者，我们可以使用正态近似 $\mathcal{N}(0.5, 0.029)$，并通过使用 SciPy 的 quad 对概率密度函数进行积分来计算概率。我们也可以将积分转换为标准正态分布，如下所示。

$$\begin{aligned} \Pr(\bar{X} > 0.55) &= \frac{1}{\sigma_{\bar{X}} \sqrt{2\pi}} \int_{0.55}^{\infty} e^{-\frac{1}{2} \left( \frac{\bar{X} - \mu_{\bar{X}}}{\sigma_{\bar{X}}} \right)^2} \mathrm{d}\bar{X} \\ &= \frac{1}{\sqrt{2\pi}} \int_{z=1.724}^{\infty} e^{-z^2/2} \mathrm{d}z \quad \left( \text{let } z = \frac{\bar{X} - \mu_{\bar{X}}}{\sigma_{\bar{X}}} \right) \\ &= 1 - \Phi(1.724) \\ &\approx 0.04235 \quad (4 \text{ S.F.}) \tag{8.12} \end{aligned}$$

这与模拟结果 (8.11) 一致。（要计算 $\Phi(1.724)$，请使用 `stats.norm.cdf`。）

![](img/3b19ef036102b26c72fe818c2c2f6c91_437_0.png)

图 8.2：当从均匀分布 $U(0, 1)$ 中抽取 $n$ 个数时，样本均值 $\bar{X}$ 在 $n = 1, 2, 3$ 和 $10$ 时的分布，重复 $10^4$ 次。该分布趋近于正态分布。

#### 中心极限定理

样本均值 $\bar{X}$ 的分布趋近于正态分布这一事实，源于以下概率统计的基本定理：

**定理 8.1** *（中心极限定理）* 设 $X_1, X_2, \ldots, X_n$ 是从均值为 $\mu$、方差为 $\sigma^2$（其中 $0 < \sigma^2 < \infty$）的分布中独立同分布抽取的随机变量。那么，对于每个固定的 $x$，样本均值 $\bar{X}$ 满足

$$\lim_{n \to \infty} \Pr\left(\frac{\bar{X} - \mu}{\sigma / \sqrt{n}} \leq x\right) = \Phi(x),$$

其中 $\Phi$ 是标准正态分布 (8.2) 的累积分布函数。

等价地，中心极限定理（CLT）指出，对于大的 $n$，样本均值的概率密度函数趋近于 $\mathcal{N}(\mu_{\bar{X}}, \sigma_{\bar{X}})$，其中

$$\mu_{\bar{X}} = \mu, \quad \sigma_{\bar{X}} = \frac{\sigma}{\sqrt{n}},$$

这里 $\mu$ 和 $\sigma^2$ 是样本所来自的基础分布的均值和方差。

我们现在可以理解为什么公式 8.10 中给出的 $\mu_{\bar{X}}, \sigma_{\bar{X}}$ 的正态近似是成立的。对于 $U(0, 1)$，我们有 $\mu = \frac{1}{2}$ 和 $\sigma^2 = \frac{1}{12}$。因此，根据 CLT，我们有

$$\mu_{\bar{X}} = 0.5, \quad \sigma_{\bar{X}} = \frac{\sigma}{\sqrt{n}} = \frac{1}{20\sqrt{3}} = 0.0288675\ldots$$

这与公式 8.10 中找到的值一致。

令人惊奇的是，CLT 适用于任何具有有限非零方差的离散或连续基础分布。图 8.3 显示了当基础分布为以下情况时样本均值的分布：

- 均匀分布 $U(0, 1)$
- 参数为 $n = 12$ 和 $p = 0.3$ 的二项分布（见公式 7.16）
- 参数为 $\beta = 2$ 的指数分布（见公式 7.27）
- 概率密度函数为

$$f(x) = \frac{1}{\pi\sqrt{x(1-x)}}, \quad (8.13)$$

的反正弦分布（因其累积分布函数 $F(x) = \frac{2}{\pi} \sin^{-1} \sqrt{x}$ 而得名）。

在每种情况下，正态分布（以红色显示）都是样本均值分布的良好拟合。

我们以 CLT 的一小段历史作为结束，其证明跨越了几个世纪。我们已经在 §7.8 中提到，de Moivre 在 1733 年发现了二项分布的 CLT 特例，后来 Laplace 在约 1810 年将其推广。A. Lyapunov 在 1900 年发表了针对任意分布的确定性证明，J. Lindeberg 在 1920 年和 P. Lévy 在 1935 年进一步完善，最终形成了我们今天所知的定理版本。参考文献 [64] 对 CLT 的历史发展进行了全面的讨论。

**讨论**

- **贝茨分布。** 图 8.2 中看到的概率分布可以精确计算：从 $U(0, 1)$ 中抽取的 $n$ 个随机变量的均值遵循 *贝茨分布*，其概率密度函数为

$$f_n(x) = \frac{n}{2(n-1)!} \sum_{k=0}^{n} (-1)^k \binom{n}{k} (nx - k)^{n-1} \text{sign}(nx - k), \quad (8.14)$$

其中 $\text{sign}(t)$ 在 $t$ 为正、零或负时分别等于 $1, 0, -1$。你应该验证当 $n = 1$ 时，我们恢复 $U(0, 1)$；当 $n = 2$ 时，我们得到连接 $(0, 0)$、$(0.5, 2)$ 和 $(1, 0)$ 的两条直线段（一个 *三角分布*）。

Grace Bates (1914–1996) 是一位美国数学家，研究代数和概率。

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_2.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_3.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_4.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_5.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_6.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_439_7.png)

图 8.3：针对左侧所示的四种基础概率分布演示中心极限定理。从每个分布中抽取 100 个数并计算样本均值。重复此过程 $10^4$ 次，我们得到右侧所示的样本均值概率分布。这些分布与正态分布（以红色曲线显示）一致。

- **柯西分布。** CLT 仅在 $0 < \sigma < \infty$ 时适用。一个违反此条件的病态分布例子是（标准）*柯西分布*

$$f(x) = \frac{1}{\pi(1 + x^2)}.$$

可以很容易地证明其均值和方差是未定义的。在练习 1 中，你将证明当样本来自此分布时，CLT 失效。

- **广义 CLT。** $n$ 个独立变量（不必同分布）的样本均值在满足某些一般条件时，对于大的 $n$ 也趋近于正态分布——详见 [163]。

下图显示了由图 8.3 所示的四个分布中各抽取 25 个数（共 100 个数）的样本均值 $\bar{X}$ 的分布。正态近似以红色曲线显示，从而验证了广义 CLT。

![](img/3b19ef036102b26c72fe818c2c2f6c91_440_0.png)

图 8.4：广义 CLT 的演示：当从图 8.3 所示的 4 个不同分布中各抽取 25 个样本时，样本均值 $\bar{X}$ 的分布仍然是近似正态的。

## CLT.ipynb（用于绘制图 4.3 中的第一对图形）

对于均匀分布和正态分布

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import uniform, norm
import seaborn as sns
%matplotlib
```

样本均值列表
需要多少个样本均值？

```
Means = []
Musize = int(1e4)
```

计算每个均值 $\bar{X}$ 的批量大小

```
size = 100
```

通过以下方式收集大量样本均值
1. 生成一批均匀随机变量
2. 计算样本均值
3. 存储它

```
for i in range(Musize):
    samples = uniform.rvs(size=size)
    mu = np.mean(samples)
    Means.append(mu)
```

并排的两个图

```
fig,(ax1, ax2)=plt.subplots(1,2,figsize=(7,3))
```

第一个图 = 均匀概率密度函数

```
x1 = np.linspace(0,1)
pdf = uniform.pdf(x1)
ax1.plot(x1, pdf)
ax1.set_title(f'Uniform on [0,1]')
ax1.grid('on')
```

第二个图 = 样本均值的 seaborn 直方图（归一化频率）

```
sns.histplot(Means, bins=25,
             stat = 'density', ax=ax2)
ax2.set_title(f'Distribution of sample mean')
x2 = np.linspace(min(Means), max(Means))
ax2.set_ylabel('')
```

$\mu_{\bar{X}}$
$\sigma_{\bar{X}}$
正态近似（由于 CLT）
在直方图上添加红色正态曲线

```
MU = np.mean(Means)
SIG = np.sqrt(np.var(Means, ddof=1))
y2 = norm.pdf(x2, MU, SIG)
ax2.plot(x2,y2, 'r')
ax2.grid('on')
```

```
plt.show()
```

样本 > 0.55 的计数

```
Mcount = sum(i > 0.55 for i in Means)
Ans = Mcount/Musize
print(f'{Mcount} samples were >0.55. '
      f'P(X>0.55)={Ans}')
```

### 8.4 学生 t 分布与假设检验

a) 从标准正态分布 $\mathcal{N}(0, 1)$ 中抽取 $n$ 个随机数。设 $\bar{x}$ 为样本均值，$s^2$ 为样本方差。计算 $t = \frac{\bar{x}}{s/\sqrt{n}}$。

设随机变量 $T$ 表示 $t$ 的值。绘制 $T$ 的分布并研究当 $n \to \infty$ 时的极限。

b) 以下 5 个数字是从一个均值 $\mu$ 和方差 $\sigma^2$ 未知的正态概率分布中抽取的。

$$0.6517 \quad -0.5602 \quad 0.8649 \quad 1.8570 \quad 1.9028$$

估计总体均值 $\mu$。

c) 一名学生认为，(b) 部分中数字所来自的总体具有均值 $\mu_0 = 1.5$。数据是否支持这一说法？

本节讨论可以从小型数据集中提取的统计信息。特别是，我们将看到从小样本的均值中，我们能了解关于无限总体均值的哪些信息。我们将遇到 *学生 t 分布*，并学习 *假设检验*、*p 值* 和 *置信区间*。

a) 让我们直接使用 Python 从 $\mathcal{N}(0, 1)$ 中抽取 $n$ 个随机变量，并找到样本均值 $\bar{x}$ 和样本方差 $s^2$。重复此过程多次（比如 $10^4$ 次），我们得到一个直方图，显示变量 $t = \frac{\bar{x}}{s/\sqrt{n}}$ 的归一化频率。代码与上一节的 CLT.ipynb 类似。结果如图 8.5 所示，对应 $n = 3, 5, 8$ 和 10。

每个直方图大致对应一个对称分布，其形状类似于正态分布。然而，绘制在每个直方图上的红色曲线 *不是* 正态分布，而是 *学生 t 分布*，原因如下定理。

**定理 8.2** *设 $X_1, X_2, \ldots, X_n$ 是从标准正态分布 $\mathcal{N}(0, 1)$ 中抽取的 $n$ 个独立同分布随机变量。设随机变量 $\bar{X}$ 和 $S^2$ 分别为样本均值和样本方差。那么，随机变量 $T = \frac{\bar{X}}{S/\sqrt{n}}$ 服从自由度为 $\nu = n - 1 > 0$ 的学生 t 分布，其概率密度函数为*

$$f(t) = \frac{1}{\sqrt{\pi \nu}} \frac{\Gamma\left(\frac{\nu+1}{2}\right)}{\Gamma\left(\frac{\nu}{2}\right)} \left(1 + \frac{t^2}{\nu}\right)^{-\frac{\nu+1}{2}}, \quad t \in \mathbb{R}, \tag{8.16}$$

其中 $\Gamma$ 是伽马函数，参数 $\nu = n - 1 > 0$。

（伽马函数的定义见公式 6.29。）这个结果是由 *Student*（威廉·西利·戈塞特 (1876–1937) 的笔名）发现的，他是一位英国统计学家，在爱尔兰吉尼斯啤酒厂工作期间研究小样本统计。

![](img/3b19ef036102b26c72fe818c2c2f6c91_443_0.png)

图 8.5：直方图显示了变量 $T = \sqrt{n}\bar{X}/S$ 在 $n = 3, 5, 8$ 和 10 时的分布。红色曲线表示自由度 $\nu = n - 1$ 的学生 $t$ 分布 (8.16)。

参数 $\nu$ 被称为*自由度*。对于 $n$ 个样本，我们说样本均值 $\bar{X}$ 的分布有 $n - 1$ 个自由度。这是因为，对于给定的 $n$ 个数的均值 $\bar{x}$，我们只能自由选择 $n - 1$ 个数 $x_1, x_2, \dots, x_{n-1}$，因为最后一个数由关系式 $x_n = n\bar{x} - x_1 - x_2 - \dots - x_{n-1}$ 固定。尽管这个解释表明自由度 $\nu$ 应该是整数，但概率密度函数允许 $\nu$ 取任何正实数值。

图 8.6 显示了 $\nu$ 从 0.5 到 10、步长为 0.5 的一族 $t$ 分布。通常，$t$ 分布的概率密度函数比正态分布 $\mathcal{N}(0, 1)$ 的峰值更低、尾部更厚。当 $\nu$ 变大时，其极限趋近于 $\mathcal{N}(0, 1)$。证明需要用到极限 $\lim_{n \to \infty} (1 + \frac{x}{n})^n = e^x$ 和斯特林近似 (6.37)。

有趣的是，当 $\nu = 1$ 时，$t$ 分布退化为柯西分布 (公式 8.15)。

![](img/3b19ef036102b26c72fe818c2c2f6c91_444_0.png)

图 8.6：学生 $t$ 分布 (8.16) 的概率密度函数，其中自由度参数 $v$ 从 0.5 到 10（实线从蓝色到红色）以 0.5 为步长变化。红色虚线是标准正态分布 $N(0, 1)$ 的概率密度函数。

## 由小样本估计 $\mu$ 的置信区间

**b)** 我们得到一个包含 5 个数字的小样本，其样本均值和样本方差为

$\bar{x} = 0.9732, \quad s^2 = 1.0268 \quad (4 \text{ 位小数})$。

我们知道总体是正态分布，均值为 $\mu$，方差为 $\sigma^2$（两者均未知）。我们希望利用小样本中看似有限的信息来估计 $\mu$。

随机变量 $\bar{X}$ 的均值和方差由下式给出

$$\mu_{\bar{X}} = E\left[\frac{X_1 + X_2 + \cdots + X_n}{n}\right] = \frac{1}{n} \sum_{i=1}^n E[X_i] = \mu \qquad (8.17)$$

$$\sigma_{\bar{X}}^2 = \text{Var}\left(\frac{X_1 + X_2 + \cdots + X_n}{n}\right) = \frac{1}{n^2} \sum_{i=1}^n \text{Var}(X_i) = \frac{\sigma^2}{n}. \qquad (8.18)$$

因此，$\bar{X}$ 的标准化变量（$z$ 分数）为 $\frac{\bar{X}-\mu}{\sigma/\sqrt{n}}$。由于我们不知道 $\sigma$，可以用样本方差 $S$ 替代它，从而精确地得到 $T$ 随机变量

$$T = \frac{\bar{X} - \mu}{S/\sqrt{n}}, \qquad (8.19)$$

根据定理 8.2，它服从 $t$ 分布 (8.16)。

解释公式 8.19 的另一种方式是反转 $\bar{X}$ 和 $\mu$ 的角色，并得出结论：未知的总体均值 $\mu$ 服从 $t$ 分布，该分布经过了缩放变换 $\mu \rightarrow \mu/(S/\sqrt{n})$，然后平移使其峰值位于 $\mu = \bar{X}$。图 8.9 的上图显示了这个概率分布（由代码 `ttest.ipynb` 生成）。

紫红色阴影区域（关于峰值对称）等于 0.95，覆盖区间

$$-0.3149 < \mu < 2.2014$$

我们称之为 $\mu$ 估计值的 95% *置信区间*。

#### 假设检验

c) 在统计学的背景下，*假设*是关于总体（我们拥有其数据）的一个陈述。假设通常用总体参数（例如其均值、方差或分布类型）来表述，反映了观察者的信念。

本题的第 (c) 部分用假设的形式来表述参数 $\mu$ 的估计（在本例中，即 $\mu = 1.5$）。根据数据（从总体中抽取的 5 个数字），我们有多大把握认为这个假设成立？这就是统计*假设检验*的艺术。

假设检验是统计学中的一个关键概念，有许多变体和专业术语，对初学者来说可能令人生畏。其核心概念通过图形比通过算法更容易理解。当然，人们可以简单地遵循一个假设检验的步骤来得到正确答案（不幸的是，许多学生就是这样被教导的）。然而，如果不理解每一步背后的原因，整个过程就会变成一个不透明的、机械化的流程，无法揭示其背后的数学原理。

让我们一步步地进行本题中的假设检验。在此过程中，将介绍关键术语以及相关的图形解释。

- **步骤 1：陈述假设**
  基本的假设检验涉及两个陈述：*原假设* $H_0$；和*备择假设* $H_1$。
  通常，原假设代表关于总体的预期、现状或无趣的观点。备择假设是与原假设相矛盾的陈述。
  在假设检验过程中，我们最初假设 $H_0$ 为真。目标很简单：给定数据，我们能否拒绝 $H_0$？如果可以，那么我们得出结论 $H_1$ 为真。如果我们未能拒绝 $H_0$，那么它继续成立。
  原假设通常包含符号 $=, \le, \ge$ 之一。备择假设包含 $\ne, >, <$。
  因此，在我们的例子中，我们有
  $$H_0: \mu = 1.5$$
  $$H_1: \mu \ne 1.5$$

- **步骤 2：确定拒绝域**
  考虑图 8.9 的上图，它显示了总体均值的分布及其 95% 置信区间。我们可以说，如果假设值 $\mu_0$ 位于此区域内（确实如此），那么我们不拒绝 $H_0$。如果 $\mu_0$ 落在阴影区域之外，则称其位于*拒绝域*——意味着应拒绝 $H_0$。（拒绝域也称为*临界域*。）
  我们本可以选择 90% 或 99%，而不是 95%。这完全取决于我们拒绝 $H_0$ 所需的置信水平。在本题中，我们选择 95%。

另一种说法是，我们选择承担 5% 的风险，即 $H_0$ 可能被错误拒绝。用统计术语来说，我们称*显著性水平* $\alpha = 0.05$。另请注意，在我们的例子中，拒绝域分布在概率密度函数的两个尾部。这是因为我们的备择假设 $H_1 : \mu \neq 1.5$ 允许 $\mu$ 位于概率密度函数的任一尾部。用技术术语来说，我们称我们的检验是*双尾*检验。
如果我们选择 $H_1 : \mu < 1.5$，那么拒绝域仅位于概率密度函数的左尾，我们称该检验是*单尾*检验（见练习 2）。

- **步骤 3a：计算检验统计量**
  考虑图 8.9 的中间图，它显示了自由度 $\nu = 4$ 的标准 $t$ 分布 $f(t)$。总面积为 0.05（对应于 $\alpha$ 值）的拒绝域可以转换为该分布上的相应区域，如下所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_446_0.png)

图 8.7：自由度 $\nu = 4$ 的标准 $t$ 分布，显示了面积为 $\alpha = 0.05$ 的阴影拒绝域。临界值位于 $t_{\text{crit}} \approx \pm 2.7764$。

该图上拒绝域的边界计算得出为 $t_{\text{crit}} \approx \pm 2.7764$（这些称为*临界值*）。我们可以使用以下语法通过 SciPy 进行验证。

```python
from scipy import stats
rv = stats.t(4)
A, B = rv.ppf(0.025), rv.ppf(0.975)
print(f'({A:.4f}, {B:.4f})')
```

输出：(-2.7764, 2.7764)
这里 *ppf*（百分点函数）就是累积分布函数的逆函数。
*检验统计量* $t$ 是（标准）分布上的一个值，它决定了是否拒绝 $H_0$，取决于它是否落在拒绝域内。在我们的例子中，根据 $H_0$，$\mu = \mu_0 = 1.5$。因此，使用公式 8.19，检验统计量为

$$t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} = -1.2286 \text{ (4 位小数)}$$

由于 $|t| < t_{\text{crit}}$，检验统计量落在拒绝域之外，这意味着未能拒绝 $H_0$。
注意 $t$ 的符号。负的 $t$ 意味着假设值 $\mu_0$ 大于样本平均值。

#### 步骤 3b：计算 *p* 值

检验假设的另一种方法是使用 *p* 值。为此，请考虑图 8.9 中间面板所示的阴影（黄色）区域。这个区域被称为 *p* 值，它代表了决定是否拒绝 $H_0$ 的显著性临界水平。换句话说，我们有以下标准：

$p \leq \alpha \implies \text{拒绝 } H_0, \quad p > \alpha \implies \text{不拒绝 } H_0.$

有些学生这样记住这个条件：“如果 *p* 值很小（a wee value），就拒绝原假设”。

*p* 值的概率解释可以从其面积解释推导出来：在原假设成立的前提下，*p* 值代表了观察到我们的样本（或一组更极端、具有更大 $|t|$ 的样本）的概率。

要计算 *p* 值，我们需要在积分限中找到以检验统计量 $t$ 为界的概率密度函数（pdf）下的面积。利用其对称性，我们有

$p = 2 \int_{-\infty}^{t} f(x) \, \mathrm{d}x$
$= 2F(t) \quad (\text{其中 } F \text{ 是累积分布函数（cdf）})$
$= 0.2866 \text{（保留 4 位小数）}$

由于 *p* 值*不是*一个小值（0.05 或更小），我们得出结论：数据与 $H_0$ 一致，因此不能拒绝 $H_0$。

我们现在可以揭示，这 5 个数字的样本实际上是从 $\mathcal{N}(1, 1)$ 中抽取的。
尽管实际上 $\mu = 1$，但我们的数据不允许我们排除 $\mu = 1.5$ 的说法。

#### 使用 SciPy 进行 *t* 检验

我们讨论的这种特定类型的假设检验在专业领域被称为*单样本 t 检验*。
方便的是，SciPy 可以帮助我们计算该检验的检验统计量 $t$ 和相关的 *p* 值，以及 $\mu$ 的置信区间。语法在代码 `ttest.ipynb` 中展示。关键语法是这一行

```
res = stats.ttest_1samp(samples, mu0)
```

然后我们使用 `res.statistic` 报告 *t* 值，使用 `res.pvalue` 报告 *p* 值。
如图 8.9 底部所示的代码输出所示，SciPy 的值与我们之前的计算结果一致。语法 `res.confidence_interval(0.95)` 给出 95% 置信区间。

#### 讨论

- **统计表**。在不允许使用计算机和计算器的考试情况下，学生通常会获得统计表。这些表也出现在大多数统计学教科书的附录中。
这里是一个给定 $\alpha$ 的学生 *t* 分布的临界 *t* 值表示例（来自 [56]）。还有各种分布的 *p* 值表。然而，既然手头有 Python，就无需查阅任何表格。
也许这些表格在不久的将来会被淘汰，就像对数表和三角函数表在几十年前消失一样。

| 自由度 | 双尾检验：10%<br>单尾检验：5% | 5%<br>2.5% | 2%<br>1% | 1%<br>0.5% | 0.2%<br>0.1% | 0.1%<br>0.05% |
|---|---|---|---|---|---|---|
| 1 | 6.314 | 12.706 | 31.821 | 63.657 | 318.309 | 636.619 |
| 2 | 2.920 | 4.303 | 6.965 | 9.925 | 22.327 | 31.599 |
| 3 | 2.353 | 3.182 | 4.541 | 5.841 | 10.215 | 12.924 |
| 4 | 2.132 | 2.776 | 3.747 | 4.604 | 7.173 | 8.610 |
| 5 | 2.015 | 2.571 | 3.365 | 4.032 | 5.893 | 6.869 |

图 8.8：统计表摘录 [56]。注意我们之前使用 Python 找到的临界 *t* 值（已高亮显示）。

- **第一类和第二类错误。** 我们之前讨论过，显著性水平 $\alpha = 0.05$ 意味着当原假设 $H_0$ 实际上为真时，有 5% 的小概率会拒绝它。这被称为*第一类错误*，与医学测试中的假阳性，或被告无辜时的有罪判决相关。另一方面，*第二类错误*是当原假设实际上为假时未能拒绝它的概率 $\beta$。这与医学测试中的假阴性，或被告有罪时的无罪判决相关。通常，$\alpha$ 和 $\beta$ 被（有些武断地）设定在 0.05 到 0.2 之间。在我们的例子中，样本是从 $\mu = 1$ 的正态分布中抽取的，然而我们无法拒绝 $\mu = 1.5$ 的假设。看来发生了第二类错误。如果样本量更大，这或许可以避免——练习 **2e** 量化了随着样本量增加 $\beta$ 减少的程度。

![](img/3b19ef036102b26c72fe818c2c2f6c91_449_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_449_1.png)

```
代码输出
μ_X̄ = 0.9432, σ_X̄ = 0.4532
μ₀ = 1.5
t statistic= -1.2286
SciPy:t statistic=-1.2286
p value = 0.2866
SciPy:p value = 0.2866

95% C.I. for μ
(-0.3149, 2.2014)
```

图 8.9：*上图*：由给定的 5 个数字得到的总体均值 μ 估计值的概率密度函数（pdf）。该 pdf 是一个自由度为 ν = 4 的 t 分布，按 σ_X̄ 缩放并以 μ_X̄ 为中心。阴影区域的定义域是 μ 的 95% 置信区间。虚线显示了假设值 μ₀ = 1.5。*中图*：具有检验统计量 t（公式 8.19）的标准 t 分布。阴影区域的面积等于 p 值。*下图*：代码 ttest.ipynb 显示的统计信息。

### 8.4 学生 t 分布与假设检验

437

```
ttest.ipynb（用于绘制图 8.9 的上面板并显示与 t 检验相关的结果）

import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
from IPython.display import Math, Latex
%matplotlib

samples =[0.6517,-0.5602,0.8649,1.8570,1.9028]
N = len(samples)
Smean = np.mean(samples)
Svar = np.var(samples, ddof=1)
scale = np.sqrt(Svar/N)

display(Math(r'\mu_\bar{X} = ' f"{Smean:.4f}", \n             r'\sigma_{\bar{X}} = ' f"{scale:.4f}"))

fig, ax = plt.subplots(1,1, figsize=(6,3))
rv = stats.t(N-1, loc = Smean, scale = scale)
xmin, xmax = -2, 4
x2 = np.linspace(xmin, xmax, 150)
y2 = rv.pdf(x2)
ax.plot(x2, y2, 'r')
ax.set_xlim((xmin,xmax))
ax.set_ylim((0,0.9))
ax.set_ylabel('Pdf')
ax.set_title('Estimate of the population' \n             ' mean (95% C.I. shaded)')

mu0 = 1.5
display(Math(r'\mu_0 = ' f"{mu0}"))
ax.axvline(mu0, c='k', ls='--', lw=1)
ax.text(mu0, -0.05 , r'$\mu_0$')

res = stats.ttest_1samp(samples, mu0)

t = (Smean-mu0)/scale
print(f't statistic= {t:.4f}')
print(f'SciPy:t statistic={res.statistic:.4f}')

p = 2*(1-rv.cdf(mu0))
print(f'p-value = {p:.4f}')
print(f'SciPy:p-value = {res.pvalue:.4f}')
print('')
ax.text(1.1*mu0,0.7, f'p = {p:.4}')

display(Latex('95% C.I. for $\mu$'))
CL = res.confidence_interval(0.95)
print(f'({CL.low:.4f},{CL.high:.4f})')

Xcl = np.linspace(CL.low, CL.high)
ax.fill_between(Xcl, 0, rv.pdf(Xcl), \n                color='plum', alpha=0.7)
plt.grid('on')
plt.show()
```

## 8.5 $\chi^2$ 分布与拟合优度

> a) 设 $X_1, X_2, \dots, X_n$ 是从标准正态分布 $\mathcal{N}(0, 1)$ 中抽取的 $n$ 个独立同分布（iid）随机变量。
绘制随机变量 $\sum_{i=1}^n X_i^2$ 的分布。研究当 $n \to \infty$ 时的极限情况。
b) 我同时抛掷四枚硬币。设 $N$ 为每次抛掷显示的正面数量。我重复此操作 100 次。得到以下正面数量的数据。

| $N$ | 0 | 1 | 2 | 3 | 4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 观测频数 | 12 | 33 | 36 | 16 | 3 |

这些硬币是公平的吗？

在 8.4 节中，我们检验了关于已知分布参数的假设（建议您先学习上一节以理解假设检验的框架）。在本节中，我们将检验关于分布本身性质的假设。具体来说，我们想检验某些给定数据是否来自某个特定分布。我们将看到，*拟合优度*可以通过一个称为 $\chi^2$（卡方）的量来衡量。

a) 我们使用 Python 生成 $n$ 个从 $\mathcal{N}(0, 1)$ 中抽取的随机变量，并计算它们的平方和。当我们重复此过程多次（例如 $10^4$ 次）时，就得到了随机变量 $X = \sum_{i=1}^n X_i^2$ 的分布。图 8.10 显示了 $n = 1, 2, 3$ 和 5 时归一化频率的直方图。
以下定理给出了绘制在每个直方图上的红色曲线的恒等式。

**定理 8.3** 设 $X_1, X_2, \dots, X_n$ 是从标准正态分布 $\mathcal{N}(0, 1)$ 中抽取的 $n$ 个独立同分布（iid）随机变量。那么，随机变量 $X = \sum_{i=1}^n X_i^2$ 服从 $\chi^2$ 分布，其概率密度函数（pdf）为

```
$$f(x) = \begin{cases} \frac{1}{2^{n/2}\Gamma(n/2)} x^{\frac{n}{2}-1} e^{-x/2}, & x > 0, \ 0, & x \le 0, \end{cases}$$
```

其中 $\Gamma$ 是伽马函数，自由度参数 $n$ 为正数。
（证明见 [52]。）注意，从 $x$ 的幂次可以看出，当且仅当 $n > 2$ 时，$f$ 在 0 处连续。
观察图 8.10，我们可能会猜测，随着 $n$ 的增加，分布看起来越来越像正态分布，峰值向更大的 $x$ 值移动。事实上，这可以从中心极限定理推导出来。

b) 让我们以假设检验的形式重新表述“硬币是公平的吗？”这个问题。如果硬币是公平的，那么每次抛掷 4 枚硬币时的正面数量 $k$ 将服从二项分布 $B(4, k)$，其中 $p_{\text{成功}} = 0.5$（我们保留符号 $p$ 用于稍后计算的 *p* 值）。以下是原假设和备择假设：

$H_0$：正面数量服从 $p_{\text{成功}} = 0.5$ 的二项分布
$H_1$：正面数量不服从 $p_{\text{成功}} = 0.5$ 的二项分布。

特别地，$H_1$ 将表明这些硬币并非公平（假设没有其他因素系统性地影响结果）。

我们将通过首先在给定表格中创建另一行“期望频数”来进行*拟合优度检验*。假设 $H_0$ 成立，我们预期在100次投掷中，出现 $k$ 次正面的次数等于

$$100\binom{4}{k} (0.5)^k (0.5)^{4-k} = \frac{25}{4}\binom{4}{k}.$$

| $N$ | 0 | 1 | 2 | 3 | 4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 观测频数 | 12 | 33 | 36 | 16 | 3 |
| 期望频数 | 6.25 | 25 | 37.5 | 25 | 6.25 |

图 8.12 显示了正面次数的观测频数和期望（归一化）频数。该图由代码 `chi2test.ipynb` 生成。两个分布之间存在显著差异，这可能会让你怀疑应该拒绝 $H_0$。让我们看看如何使用拟合优度检验来完成这一点。

该过程与上一节的 $t$ 检验类似。我们将使用显著性水平 $\alpha = 0.05$（即95%置信度）来计算检验统计量和 $p$ 值。

首先计算由下式给出的检验统计量

$$\chi^2 = \sum_{1}^{c} \frac{(\text{观测值} - \text{期望值})^2}{\text{期望值}}, \quad (8.21)$$

其中 $c$ 是数据中的类别数（在我们的例子中 $c = 5$）。其思想很简单：如果 $\chi^2$ 很大，那么观测频数和期望频数就非常不同，这意味着假设的分布不好。我们拒绝 $H_0$。

在我们的例子中，我们发现

$$\chi^2 = \frac{(12 - 6.25)^2}{6.25} + \frac{(33 - 25)^2}{25} + \frac{(36 - 37.5)^2}{37.5} + \frac{(16 - 25)^2}{25} + \frac{(3 - 6.25)^2}{6.25} = 12.84.$$

我们之所以对检验统计量 (8.21) 和概率分布 (8.20) 使用相同的符号 $\chi^2$，是由于以下定理。

**定理 8.4（收敛到 $\chi^2$）** *考虑从总体中抽取的大小为 $n$ 的随机样本。令 $O_i$ 和 $E_i$ 分别为属于类别 $i$（其中 $i = 1, 2, \dots, c$）的样本的观测数和期望数。当 $n \to \infty$ 时，统计量*

$$\sum_{i=1}^{c} \frac{(O_i - E_i)^2}{E_i}$$

*的分布收敛到自由度为 $c - 1$ 的 $\chi^2$ 分布 (8.20)。*

这个定理归功于 *卡尔·皮尔逊*（Karl Pearson，1857–1936），一位英国博学家和有影响力的统计学家，他的工作塑造了统计学在现代研究中的应用方式。遗憾的是，像他的导师弗朗西斯·高尔顿一样，皮尔逊在优生学中看到了科学依据，并热切地致力于推广它。

但回到我们的问题。有了100个样本，我们可以使用定理 8.4 来确定检验统计量 $\chi^2$ 需要多大才能在显著性 $\alpha = 0.05$ 下拒绝 $H_0$。我们只需确定 $\chi^2$ 的临界值，使得分布（具有4个自由度）从 $\chi^2$ 到 $\infty$ 的面积等于0.05。这个拒绝域如下所示。

![](img/3b19ef036102b26c72fe818c2c2f6c91_453_0.png)

图 8.11：具有4个自由度的 $\chi^2$ 分布。阴影拒绝域（具有无限尾部）的面积为 $\alpha = 0.05$，临界值为 $\chi^2_{\text{crit}} \approx 9.4877$。

临界值位于 $\chi^2_{\text{crit}} \approx 9.4877$。我们可以用 SciPy 如下验证：

```python
from scipy import stats
rv = stats.chi2(4)
crit = rv.ppf(0.95)
print(f'{crit:.4f}')
```

输出：9.4877

由于我们的检验统计量 $\chi^2 > \chi^2_{\text{crit}}$，它落在拒绝域内，因此在95%置信度下拒绝 $H_0$。

注意图 8.7（$t$ 检验）和图 8.11（$\chi^2$ 检验）中拒绝域的区别。前者是双尾检验，而后者是单尾检验。

最后，我们可能希望计算与原假设相关的 $p$ 值。$p$ 值等于由检验统计量 $\chi^2$ 界定的 pdf 尾部面积：

$$p = \int_{\chi^2}^{\infty} f(x) \, dx$$
$$= F(\chi^2) \quad (\text{其中 } F \text{ 是累积分布函数})$$
$$= 0.0121 \quad (\text{保留4位小数})$$

由于 $p$ 值很小（$p < 0.05$），我们拒绝 $H_0$。$p$ 值告诉我们，在原假设下，观测到我们的数据（或一个具有更大 $\chi^2$ 的更极端数据集）的概率仅为1.21%。我们得出结论，在95%置信度下，这些硬币并非全部公平。

![](img/3b19ef036102b26c72fe818c2c2f6c91_454_0.png)

图 8.12：比较观测频数和期望（归一化）频数的直方图，假设二项分布参数为 $n = 4$ 且 $\text{Pr(正面)} = 0.5$。该图由 chi2test.ipynb 生成。

## SciPy 中的 $\chi^2$ 检验

SciPy 可以帮助我们使用代码 chi2test.ipynb 中所示的语法快速计算检验统计量 $\chi^2$ 和 $p$ 值。关键语法是这一行

```python
res = stats.chisquare(f_obs, f_exp)
```

其中 f_obs 和 f_exp 是观测频数和期望频数。然后我们使用 res.statistic 报告 $\chi^2$ 值，使用 res.pvalue 报告 $p$ 值。注意区分 SciPy 的语法 chi2（分布）和 chisquare（检验）。下面显示的代码输出表明 SciPy 的结果与我们的计算一致。

#### 代码输出

```
chi2 statistic = 12.8400
SciPy: chi2 statistic = 12.8400

p-value = 0.0121
SciPy:p-value = 0.0121
```

#### 讨论

- **实用建议与品茶实验。** 由于定理 8.4 仅在大样本极限下成立，许多作者建议如果样本量小于50，则不要使用 $\chi^2$ 检验。此外，如果期望频数太小（< 5），建议将不同类别中的数据合并以增加频数。
  关于可以处理小样本的检验，请参见 *费舍尔精确检验*，由著名的英国统计学家 *罗纳德·费舍尔爵士*（Sir Ronald Fisher，1890–1962）设计（不幸的是，他也从事过优生学研究）。费舍尔的动机是统计检验穆里尔·布里斯托尔博士是否真的能尝出茶或牛奶是先加入杯中的。有关该实验的可读历史回顾，请参见 [181]，或有关该实验的更数学化的描述，请参见 [77]。
- **伽马分布。** $\chi^2$ 分布是 *伽马分布* 的一个特例，其概率密度函数为
  $$f(x) = \frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\beta x}, \quad x > 0,$$
  且对于 $x \leq 0$，$f(x) = 0$。伽马分布有两个参数 $\alpha, \beta > 0$。当 $(\alpha, \beta) = (n/2, 1/2)$ 时，我们得到 $\chi^2$ 分布。伽马分布是一个庞大的分布族，在从生物学（例如，建模细胞中蛋白质浓度的分布 [69]）到天文学（建模星系的光度分布 [61]）的各个领域都有应用。

## chi2test.ipynb（用于绘制图 8.12 并报告与 $\chi^2$ 检验相关的结果）

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
%matplotlib
```

观测频数

```python
f_obs = np.array([12, 33, 36, 16, 3])
```

类别数
样本量（投掷次数）

```python
C = len(f_obs)
Nsmpl = sum(f_obs)
```

期望频数

```python
X = np.arange(C)
f_exp = Nsmpl*stats.binom.pmf(X, C-1, 0.5)
```

检验统计量 $\chi^2$（手动计算）
SciPy 的拟合优度检验

```python
chisq = sum((f_obs - f_exp)**2/f_exp)
res = stats.chisquare(f_obs, f_exp)
```

报告检验统计量
报告 SciPy 的检验统计量

```python
print(f'chi2 stat. = {chisq:.4f}')
print(f'SciPy: chi2 stat.={res.statistic:.4f}')
print('')
```

$\chi^2$ 分布
从累积分布函数读取 $p$ 值

```python
rv = stats.chi2(df = C-1)
p = 1 - rv.cdf(chisq)
```

报告 $p$ 值
报告 SciPy 的 $p$ 值

```python
print(f'p-value = {p:.4f}')
print(f'SciPy:p-value = {res.pvalue:.4f}')
```

让我们并排绘制条形图对

```python
fig, ax = plt.subplots(1,1, figsize=(6,4))
```

每个直方图条的宽度
归一化的观测频数
（蓝色条，向左偏移）
归一化的期望频数
（橙色条，向右偏移）

```python
width = 0.3
ax.bar(X - width/2, f_obs/Nsmpl,
       width = width, color = 'skyblue')
ax.bar(X + width/2, f_exp/Nsmpl,
       width = width, color = 'coral')
ax.set_title('Observed vs expected '
             f'frequencies, p = {p:.4f}')
ax.set_xlabel('No. of heads')
ax.set_ylabel('Normalised frequency')

plt.legend(['Observed', 'Expected'])
plt.grid('on')
plt.show()
```

### 8.6 线性回归与辛普森悖论

> 从本书网站<sup>a</sup>下载文件 datasetA.csv 和 datasetB.csv。
每个数据文件包含 500 行，每行是两个以逗号分隔的数字 $x$ 和 $y$。以下是每个文件中的前几条数据。

| datasetA.csv | datasetB.csv |
| :--- | :--- |
| 3.0468, 0.8157 | −0.2851, 5.0319 |
| 4.6406, −2.0899 | −4.0064, 1.1191 |
| 2.8146, −1.5743 | 3.1098, 4.9286 |
| 2.7879, −2.8717 | −1.4257, 1.8992 |
| ⋮ | ⋮ |

为以下每个数据集求出回归直线 $y = \alpha x + \beta$ 的方程。
a) 数据集 $A$，b) 数据集 $B$，c) 合并后的数据集。

<sup>a</sup> https://github.com/siriwarwick/book/tree/main/Chapter8

*线性回归*涉及通过散点拟合一条曲线，以理解数据中的趋势。例如，假设我们有 $\mathbb{R}^2$ 中的数据点 $(x_i, y_i)$。我们可能会尝试通过数据“最佳”地拟合一条直线 $y = \alpha x + \beta$（例如，通过最小化某个衡量数据与模型之间不匹配的函数）。

线性回归中的*线性*部分指的是该模型可以被视为参数（对于直线而言是 $\alpha, \beta$）的线性组合。从这个意义上说，将多项式 $y = \sum \alpha_k x^k$ 拟合到数据也被视为线性回归。

*回归*部分指的是*向均值回归*的现象（由高尔顿提出）。这将在后面的讨论部分进行解释。

在本节中，我们将尝试使用 Pandas 处理文件中的数据，并对数据集执行线性回归。我们还将讨论辛普森悖论，即当数据集合并时，各个数据集中看到的明显趋势会消失或反转。

#### 最小二乘法

让我们考虑*最小二乘法*，它将为我们提供回归直线的方程。假设直线
$$y = \alpha x + \beta$$
穿过 $N$ 个数据点 $(x_i, y_i)$，其中 $1 \le i \le N$。在理想情况下，如果直线穿过所有数据点，我们将能够*精确*地求解以下线性方程组以得到 $(\alpha, \beta)$

$$\alpha x_1 + \beta = y_1$$
$$\alpha x_2 + \beta = y_2$$
$$\vdots$$
$$\alpha x_n + \beta = y_n$$

然而，在大多数情况下，数据和直线不会完全匹配。令 $\varepsilon_i := (\alpha x_i + \beta - y_i)$ 为第 $i$ 个数据点的 $y$ 坐标与直线之间的差值——见图 8.13。

我们将回归直线定义为使*残差平方和* $SS_{\text{res}}$ 最小化的直线，其定义为：

$$\text{最小化 } SS_{\text{res}} := \sum_{i=1}^n \varepsilon_i^2 = \sum_{i=1}^n (\alpha x_i + \beta - y_i)^2. \qquad (8.22)$$

![](img/3b19ef036102b26c72fe818c2c2f6c91_458_0.png)

公式 8.22 可以用矩阵形式表示为

$$\text{最小化 } SS_{\text{res}} := |A\mathbf{x} - \mathbf{b}|^2, \qquad (8.23)$$
$$\text{其中 } A = \begin{pmatrix} x_1 & 1 \\ x_2 & 1 \\ \vdots & \vdots \\ x_n & 1 \end{pmatrix}, \quad \mathbf{x} = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}.$$

尽管我们面临线性系统 $A\mathbf{x} = \mathbf{b}$ 无法精确求解的情况，我们仍然可以找到使 $|A\mathbf{x} - \mathbf{b}|^2$ 最小化的最佳近似解 $\hat{\mathbf{x}}$（最小二乘解）。

线性代数为我们提供了一个优雅的解法（证明见 [194]）。

**定理 8.5** *（最小二乘解）* 假设我们有一个系统 $A\mathbf{x} = \mathbf{b}$，其中 $A$ 是一个 $m \times n$ 矩阵，满足 $m \geq n$ 且 $\text{rank } A = n$。最小二乘解 $\hat{\mathbf{x}}$ 是唯一的，并且满足
$$A^T A \hat{\mathbf{x}} = A^T \mathbf{b}. \qquad (8.24)$$

条件 rank $A = n$ 确保了矩阵 $A^T A$ 是可逆的。注意，如果 $A$ 是可逆的，那么 $A^T$ 也是可逆的，最小二乘解就是精确解 $A^{-1}\mathbf{b}$。
通过数据点拟合更高次多项式可以使用完全相同的方法（练习 4）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_459_0.png)

最小二乘解 $\hat{\mathbf{x}}$ 在线性代数的语言中有一个很好的几何解释。如果向量 $\mathbf{b}$ 不在 $A$ 的列空间中，近似解 $\hat{\mathbf{x}}$ 代表 $\mathbf{b}$ 在列空间上的投影。左边的图在 3D 中表示了这种情况。最小二乘解 $\hat{\mathbf{x}}$ 是从 $O$ 到平面上最接近点 $B$ 的点的向量，最小误差（$\min SS_{\text{res}}$）是相应的最短距离。

下面的代码从文件中读取数据并将其存储为数据框。然后通过使用 SciPy 的 `linalg.solve` 求解线性系统 (8.24) 来计算最小二乘解。关于求解线性系统的早期讨论，请参见 §5.4。
重要提示：确保 csv 文件与读取它的 ipynb 文件位于同一文件夹中。

```python
import numpy as np
from scipy import linalg as LA
import pandas as pd

# Read in data in csv file as a dataframe
df = pd.read_csv('datasetA.csv', sep=',', header=None)

# x and y coords of the data points
x = df.values[:,0]
y = df.values[:,1]
ones = np.ones_like(x)

# Construct matrix A
A = np.column_stack((x , ones))

# Solve eq. 8.24
alpha, beta = LA.solve(A.T@A, A.T@y)

# Display result to 5 dec. pl.
print(f'alpha={alpha:.5f}, beta={beta:.5f}')
```

以下是数据集 $A$、数据集 $B$ 和合并后数据集的最小二乘系数值的代码输出。

对于数据集 $A$ : $\quad$ alpha = 0.64874, beta = -4.90148
对于数据集 $B$ : $\quad$ alpha = 0.59491, beta = 3.88723
对于合并后的数据集 : $\quad$ alpha = -0.28755, beta = 0.84805

#### 辛普森悖论

代码 `regression.ipynb` 生成了图 8.14，该图显示了 $x$-$y$ 平面中的数据集以及回归直线。后者方便地使用了 NumPy 多项式库中的 `fit` 函数绘制，我们之前在 §7.10 中使用过它。你应该验证 NumPy 的 $\alpha$ 和 $\beta$ 值与我们使用矩阵得到的解一致。

红色和蓝色的点簇都显示出 $y$ 随 $x$ 增加而增加的趋势（即 $x$ 和 $y$ 正相关）。然而，当数据集合并时，数据显示出负相关。这就是*辛普森悖论*，以英国统计学家*爱德华·休·辛普森*（1922–2019）命名。这里的“悖论”在于，在几个数据集中看到的趋势在数据集合并时可能会消失或反转。

这种现象导致了数据的误解和误用。例如，由于接种新冠疫苗，各个年龄段的死亡率降低，在总人口数据中可能会反转$^5$。辛普森悖论告诫我们，在忽略隐藏变量的大型数据集中推断信息时要保持警惕。

在练习 5 中，我们将把辛普森悖论表述为一个涉及不等式的数学陈述。

![](img/3b19ef036102b26c72fe818c2c2f6c91_460_0.png)

最后，你可能有兴趣知道，这些数据点是通过从具有不同协方差矩阵的*二元正态分布*中采样 500 对数字生成的。这将在下一节中进行研究。

$^5$ https://covidactuaries.org/2021/11/22/simpsons-paradox-and-vaccines/

#### 讨论

- **相关系数** $r$。注意，在图 8.14 中，合并后的数据集具有更大的分散度，并且显示出比单个数据集中“更弱”的线性趋势。数据集对线性趋势的符合强度可以通过*相关系数* $r$（有时称为*皮尔逊相关系数*）来衡量，其定义为

$$r := \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_i (x_i - \bar{x})^2 \sum_i (y_i - \bar{y})^2}}, \quad (8.25)$$

其中 $\bar{x}$ 和 $\bar{y}$ 是 $x_i$ 和 $y_i$ 的样本均值。$r$ 的符号告诉我们 $x$ 和 $y$ 是正相关还是负相关，其大小衡量了线性关系的强度。可以证明 $-1 \le r \le 1$，如果数据点完美地排成一条直线，则 $r = \pm 1$。通过一些代数运算可以表明，回归直线的斜率 $\alpha$ 和截距 $\beta$ 与 $r$ 的关系为

$$\alpha = r \frac{s_y}{s_x}, \quad \beta = \bar{y} - \alpha \bar{x}, \quad (8.26)$$

其中 $s_x$ 和 $s_y$ 是样本标准差。但请记住，$r$ 可以在不通过数据点绘制任何直线的情况下计算出来。

- **向均值回归。** 将公式 8.26 代入回归直线方程，我们得到

$$\frac{y - \bar{y}}{s_y} = r \left( \frac{x - \bar{x}}{s_x} \right).$$

假设 $x$ 距离均值一个标准差（$x = \bar{x} + s_x$）。回归直线方程告诉我们，$y$ 将距离 $\bar{y}$ $r$ 个标准差。除非数据点完美地排成一条直线，否则 $r$ 将是一个很小的数。因此，这个观察表明，$y$ 的预测值（以标准差为单位）比 $x$ 到 $\bar{x}$ 的距离更接近均值 $\bar{y}$。这种*向均值回归*（如高尔顿所观察到的）解释了“回归”一词的起源。

- **决定系数** $R^2$。一旦我们有了穿过数据点的直线，我们可能想要衡量这条直线对数据的拟合程度。更准确地说，我们问：引入 $x$ 和 $y$ 之间的线性关系是否有助于解释数据中 $y$ 值的变化？如果我们没有引入 $x$ 和 $y$ 之间的线性关系，我们可能会通过围绕 $n$ 个 $y$ 坐标 $y_i$ 的样本均值 $\bar{y}$ 的*总平方和*来衡量 $y$ 的变化。

$$SS_{\text{tot}} := \sum_{i=1}^n (y_i - \bar{y})^2.$$

然而，有了线性关系 $\hat{y} = mx + c$，$y$ 关于直线的变化可以通过残差平方和来衡量。

$$SS_{\text{res}} := \sum_{i=1}^n (y_i - \hat{y})^2.$$

*决定系数* $R^2$ 是由于引入线性关系而导致的 $y$ 变化的分数差异。

$$R^2 := \frac{SS_{\text{tot}} - SS_{\text{res}}}{SS_{\text{tot}}} = 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}}.$$

请注意，$R^2$ 可以通过任何穿过数据的直线来衡量，而不仅仅是回归线。完美拟合给出 $R^2 = 1$。在 $y = \bar{y}$ 处画一条水平线给出 $R^2 = 0$。事实上，对于特别糟糕的数据拟合（例如，当一条具有负梯度的线穿过数据集 A 时），$R^2$ 可能为负。

练习 6 和 7 要求你测量图 8.14 所示数据中的 $r$ 和 $R^2$。

- **安斯库姆四重奏。** 给定一个数据集，回归线的方程以及诸如 $\mu$、$\sigma$、$r$ 和 $R^2$ 等附加度量，通常仍然只能让我们对数据有不完整的理解。*可视化*是数据分析中不可或缺的一部分，正如著名的*安斯库姆四重奏*所展示的那样，它由 4 个具有相同统计度量但非常不同的数据集组成。你可以使用 Seaborn$^6$ 自己探索这些有趣的数据集。

## regression.ipynb（用于绘制图 8.14）

```python
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import Polynomial as P
import pandas as pd
%matplotlib
```

绘制回归线

创建两个并排的图

```python
fig,(ax1,ax2) = plt.subplots(1,2,figsize=(8,4))
```

将 csv 文件读入数据框

```python
df1 = pd.read_csv('datasetA.csv', sep=',',
                    header=None)
```

数据集 A 的 x 和 y 坐标

```python
x1 = df1.values[:,0]
y1 = df1.values[:,1]
```

左侧面板：散点图（红点）

```python
ax1.plot(x1,y1,'.r')
```

对数据集 B 重复上述操作

```python
df2 = pd.read_csv('datasetB.csv', sep=',',
                    header=None)
x2 = df2.values[:,0]
y2 = df2.values[:,1]
```

绘制为蓝点

```python
ax1.plot(x2,y2,'.b')
```

插入图例

```python
ax1.legend(['datasetA','datasetB'],
           loc='lower right')
```

直线的梯度和 y 截距

```python
poly1 = P.fit(x1, y1, 1).convert()
xfit1 = np.linspace(min(x1),max(x1))
yfit1 = poly1(xfit1)
```

用黑色叠加回归线

```python
ax1.plot(xfit1, yfit1, 'k')
```

对数据集 B 重复上述操作

```python
poly2 = P.fit(x2, y2, 1).convert()
xfit2 = np.linspace(min(x2),max(x2))
yfit2 = poly2(xfit2)
ax1.plot(xfit2, yfit2, 'k')

ax1.set_xlabel('x')
ax1.set_ylabel('y')
ax1.grid('on')
```

合并数据集的 x 和 y 坐标

```python
X = np.concatenate((x1,x2))
Y = np.concatenate((y1,y2))
```

右侧面板：绘制为灰点

```python
ax2.plot(X,Y,'.', c='gray')
```

插入图例

```python
ax2.legend(['combined'], loc='lower right')

Poly = P.fit(X, Y, 1).convert()
Xfit = np.linspace(min(X),max(X))
Yfit = Poly(Xfit)
```

绘制合并数据集的回归线

```python
ax2.plot(Xfit, Yfit, 'k')

ax2.set_xlabel('x')
ax2.grid('on')

plt.show()
```

### 8.7 二元正态分布

设 $X_i$（$i = 1, 2, \dots, n$）为零均值的随机变量。如果随机变量 $X_i$ 的联合概率密度函数由下式给出，则称它们服从*多元正态分布*：

$$f(\mathbf{X}) = \frac{1}{\sqrt{(2\pi)^n \det \Sigma}} \exp\left(-\frac{1}{2} \mathbf{X}^T \Sigma^{-1} \mathbf{X}\right), \quad (8.28)$$

其中 $\mathbf{X} = (X_1 \ X_2 \dots X_n)^T$。协方差矩阵 $\Sigma$ 定义为

$$\Sigma_{ij} = \text{Cov}(X_i, X_j) := E[(X_i - \mu_{X_i})(X_j - \mu_{X_j})].$$

由于变量具有零均值，$\Sigma_{ij} = E[X_i X_j]$。

在二维（$n = 2$）情况下，$f$ 被称为*二元正态分布*的概率密度函数。

设 $\mathbf{X} = (X \ Y)$。协方差矩阵可以表示为

$$\Sigma = \begin{pmatrix} \sigma_X^2 & \rho \sigma_X \sigma_Y \\ \rho \sigma_X \sigma_Y & \sigma_Y^2 \end{pmatrix},$$

其中 $\sigma_X^2$ 和 $\sigma_Y^2$ 是 $X$ 和 $Y$ 的方差。*相关系数* $\rho$ 由下式给出

$$\rho := \frac{\text{Cov}(X, Y)}{\sqrt{\text{Var}(X) \text{Var}(Y)}}$$

并满足 $-1 < \rho < 1$。

a) 如果 $\sigma_X = \sigma_Y = 1$，研究 $\rho$ 对概率密度函数形状的影响。

b) 已知文件 `datasetA.csv` 是从二元正态分布中抽取的随机数。估计 $\mu_X$、$\mu_Y$ 和 $\Sigma$。

如果存在一个非负函数 $f : \mathbb{R}^2 \to \mathbb{R}$，使得 $(X, Y) \in A \subseteq \mathbb{R}^2$ 的概率由下式给出，则称两个随机变量 $X$ 和 $Y$ 是*联合连续*的：

$$\text{Pr}\left((X, Y) \in A\right) = \iint_A f(x, y) \, dx \, dy.$$

$f$ 被称为*联合*或*二元概率分布*。

二元正态分布 (8.28) 适用于 $X$ 和 $Y$ 具有零均值的情况。如果 $X$ 和 $Y$ 具有非零均值 $\mu_X$ 和 $\mu_Y$，我们只需对概率密度函数 (8.28) 应用平移 $X \mapsto X - \mu_X$ 和 $Y \mapsto Y - \mu_Y$。得到的概率密度函数可以明确地写为

$$f(X, Y) = \frac{1}{2\pi \sigma_X \sigma_Y \sqrt{1 - \rho^2}} \exp\left(-\frac{1}{2(1 - \rho^2)} \left[Z_X^2 - 2\rho Z_X Z_Y + Z_Y^2\right]\right) \quad (8.29)$$

其中 $Z_X = \frac{X - \mu_X}{\sigma_X}$，$Z_Y = \frac{Y - \mu_Y}{\sigma_Y}$。

将其与一元正态概率密度函数进行比较：

$$g(X) = \frac{1}{\sigma \sqrt{2\pi}} \exp\left(-\frac{1}{2} Z^2\right), \quad \text{其中} \quad Z = \frac{x - \mu}{\sigma}. \quad (8.30)$$

我们看到，当 $X$ 和 $Y$ *不相关*（$\rho = 0$）时，二元正态概率密度函数由 $f(X, Y) = g(X)g(Y)$ 给出。这也意味着 $X$ 和 $Y$ 是独立$^7$ 的随机变量（我们在公式 7.33 中定义了这一点）。

以下是一元和二元正态概率密度函数的比较：

| | 一元正态 | 二元正态 |
|---|---|---|
| 峰值位置 | $\mu$ | $(\mu_X, \mu_Y)$ |
| '形状'参数 | $\sigma$ | $\sigma_X, \sigma_Y, \rho$ |
| 归一化 | $\int_{\mathbb{R}} f(x) \, \mathrm{d}x = 1$ | $\iint_{\mathbb{R}^2} f(x, y) \, \mathrm{d}x \, \mathrm{d}y = 1$ |

二元正态分布是数据分析中一个非常有用的工具。例如，如果 $X$ 和 $Y$ 是英国 40 岁女性的身高和体重，每个变量很可能都遵循具有自身均值和方差的正态分布。然而，将它们联合建模为二元正态分布可以为我们提供关于身高和体重相关程度的额外信息。这些信息由相关系数 $\rho$ 捕获。

你可能已经注意到，相关系数 $\rho$ 的定义看起来与两组样本 $x$ 和 $y$ 的相关系数 $r$（公式 8.25）非常相似。实际上，它们是同一个概念：我们使用 $\rho$ 来衡量两个总体之间的相关性，而使用 $r$ 来衡量两组样本之间的相关性。

a) 设 $\mu_X = \mu_Y = 0$ 且 $\sigma_X = \sigma_Y = 1$。使用代码 `bivariate.ipynb` 探索 $\rho$ 对二元概率密度函数形状的影响。通过使用滑块将 $\rho$ 从 $-1$ 变化到 $1$，我们看到图 8.15 中所示的概率密度函数的变化。在图中，我们还显示了概率密度函数在 $x$-$y$ 平面上的等高线。

从图中观察到的一些现象：

- 当 $\rho = 0$ 时，概率密度函数关于 $z$ 轴具有旋转对称性。这是因为当 $\rho = 0$ 时，我们有 $z = f(X, Y) \propto \exp(X^2 + Y^2)$，可以使用柱坐标 $(r, \theta, z)$ 转换为 $z \propto \exp(r^2)$。没有 $\theta$ 依赖性，这意味着概率密度函数在所有方向上看起来都一样。因此，等高线（恒定 $z$ 的曲线）是同心圆 $X^2 + Y^2 = \text{常数}$。
- 当 $\rho > 0$ 时，概率密度函数在 $y = x$ 方向上被拉伸，在 $y = -x$ 方向上被压缩。等高线是主轴沿 $y = \pm x$ 方向的椭圆。更高的 $\rho$ 值会进一步拉伸/压缩椭圆。
- 当 $\rho < 0$ 时，拉伸和压缩效应被反转。概率密度函数和等高线椭圆在 $y = -x$ 方向上被拉长。

以下是一个有用的结果，帮助我们理解为什么拉伸和压缩会发生在这些方向。

> **引理**（*椭圆的二次型*）设 $M$ 是一个实对称 $2 \times 2$ 矩阵，其特征值为 $\lambda_1, \lambda_2$，对应的特征向量为 $\mathbf{e}_1, \mathbf{e}_2$。设 $\mathbf{x} = \begin{pmatrix} x \\ y \end{pmatrix}$。那么，方程 $\mathbf{x}^T M \mathbf{x} = \text{常数}$ 描述了一个以原点为中心、主轴沿 $\mathbf{e}_1, \mathbf{e}_2$ 方向的椭圆。此外，主轴之比为 $1/\sqrt{\lambda_1} : 1/\sqrt{\lambda_2}$。

$^7$ 然而，一般来说，两个随机变量可以不相关但不独立。例如，$X = \mathcal{N}(0, 1)$ 且 $Y = X^2$。

表达式 $\mathbf{x}^T M \mathbf{x}$ 被称为*二次型*。我们在讨论中给出了上述引理的证明。

请注意，二元正态概率密度函数的等高线为 $z = \text{常数}$，即 $\exp\left(-\frac{1}{2}\mathbf{x}^T \Sigma^{-1} \mathbf{x}\right) = \text{常数}$，这意味着 $\mathbf{x}^T \Sigma^{-1} \mathbf{x} = \text{常数}$。

假设 $\sigma_X = \sigma_Y = 1$，协方差矩阵 $\Sigma$ 为

$$\Sigma = \begin{pmatrix} 1 & \rho \\ \rho & 1 \end{pmatrix} \implies \Sigma^{-1} = \frac{1}{1-\rho^2} \begin{pmatrix} 1 & -\rho \\ -\rho & 1 \end{pmatrix}.$$

请注意 $\Sigma^{-1}$ 是一个实对称矩阵。其特征值和特征向量为

$$\lambda_1 = \frac{1}{1+\rho}, \quad \mathbf{e}_1 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}, \qquad \lambda_2 = \frac{1}{1-\rho}, \quad \mathbf{e}_2 = \begin{pmatrix} -1 \\ 1 \end{pmatrix}.$$

根据引理，$\mathbf{x}^T \Sigma^{-1} \mathbf{x} = \text{常数}$ 描述了一个以 $\mathbf{e}_1$ 和 $\mathbf{e}_2$（即 $y = \pm x$）为主轴的椭圆。此外，主轴之比为 $\sqrt{1+\rho} : \sqrt{1-\rho}$。

例如，当 $\rho = 0.5$ 时，等高线是轴比为 $\sqrt{3} : 1$ 的椭圆。当 $\rho = -0.8$ 时，轴比为 $1 : 3$。

**b)** 从 datasetA.csv 中，我们得到以下样本统计量。

$$\bar{x} = 2.9994 \qquad s_x^2 = 5.2191$$
$$\bar{y} = -2.9557 \qquad s_y^2 = 4.5409$$
$$r = 0.6955$$

然后我们将这些值代入协方差矩阵 $\Sigma$ 的估计量 $S$ 中。

$$S := \begin{pmatrix} s_x^2 & r s_x s_y \\ r s_x s_y & s_y^2 \end{pmatrix} = \begin{pmatrix} 5.2191 & 3.3859 \\ 3.3859 & 4.5409 \end{pmatrix}.$$

或者，我们也可以使用 `scipy.stats.Covariance` 或 `numpy.cov` 来获得矩阵 $S$。

图 8.16 显示了来自 datasetA.csv 的数据以及 1、2 和 $3\sigma$ 等高线。对于每个椭圆，半长轴/半短轴的长度分别为 $n/\sqrt{\lambda_1}$ 和 $n/\sqrt{\lambda_2}$，并沿相应特征向量 $\mathbf{e}_1$ 和 $\mathbf{e}_2$ 的方向对齐。与单变量正态分布不同，1、2、$3\sigma$ 等高线并不对应 68-95-99.7% 的置信水平。在练习 8 中，你将计算二元正态分布对应的百分比。

![](img/3b19ef036102b26c72fe818c2c2f6c91_467_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_467_1.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_467_2.png)

图 8.15：$\rho = 0, 0.5$ 和 $-0.8$（从上到下）且 $\sigma_x^2 = \sigma_y^2 = 1$ 的二元正态分布。每对图形（带有 $\rho$ 滑块）由代码 `bivariate.ipynb` 生成。左侧显示概率密度函数，右侧显示其在 x-y 平面上的投影。

![](img/3b19ef036102b26c72fe818c2c2f6c91_468_0.png)

图 8.16：来自 datasetA.csv 的数据，带有 1、2 和 3σ 置信椭圆。

我们现在可以揭示，用于生成 datasetA.csv（并将数据写入文件）的代码如下所示。

```python
import pandas as pd
from scipy import stats

mean  = [3,-3]
Sigma = [[5,3],[3,4]]
rv  = stats.multivariate_normal(mean, Sigma)
S = rv.rvs(500)
pd.DataFrame(S).to_csv("filename.csv", index=False,
                       header=None, float_format='%.4f')
# (choose your own filename)
```

本节的主要信息是，对于二元数据，协方差矩阵 Σ 编码了数据的“形状”。有关多元正态分布更完整的数学处理，请参见 [203]。

#### 讨论

- **二次型的对角化。** 设 $M$ 是一个具有非零特征值 $\lambda_1, \lambda_2$ 的实对称 $2 \times 2$ 矩阵，并设 $\mathbf{x} = \begin{pmatrix} x \\ y \end{pmatrix}$。以下是 $\mathbf{x}^T M \mathbf{x} = 1$ 是一个轴比为 $1/\sqrt{\lambda_1} : 1/\sqrt{\lambda_2}$ 的椭圆的证明。

由于 $M$ 是一个实对称矩阵，谱定理（§5.7 中的定理 5.5）告诉我们 $M = PDP^T$，其中 $P$ 的列是 $M$ 的特征向量，且 $D = \begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}$。

关键观察是，使用特征向量作为基，二次型没有交叉项。

$$\mathbf{x}^T M \mathbf{x} = 1 \xrightarrow{\mathbf{u}=P^T\mathbf{x}} \mathbf{u}^T D \mathbf{u} = 1 \iff \lambda_1 u_1^2 + \lambda_2 u_2^2 = 1.$$

因此，在特征基中，我们看到一个主轴之比为 $1/\sqrt{\lambda_1} : 1/\sqrt{\lambda_2}$ 的椭圆。

- **边缘分布。** 假设随机变量 $X, Y$ 服从二元分布 $f(X, Y)$。当从联合概率密度函数中积分掉一个变量时，就得到了*边缘分布*。例如，$X$ 的边缘分布的概率密度函数是通过积分掉 $y$ 变量得到的，*即*

$$f_X(x) = \int_{\mathbb{R}} f(x, y) \, \mathrm{d}y.$$

（我们说 $Y$ 被*边缘化*了。）可以证明，如果 $X, Y$ 服从 $\mu_X = \mu_Y = 0$ 且 $\Sigma = \begin{pmatrix} \sigma_X^2 & \rho \sigma_X \sigma_Y \\ \rho \sigma_X \sigma_Y & \sigma_Y^2 \end{pmatrix}$ 的二元正态分布，那么 $X$ 和 $Y$ 的边缘分布是单变量正态分布，即分别为 $\mathcal{N}(0, \sigma_X^2)$ 和 $\mathcal{N}(0, \sigma_Y^2)$（相关性信息丢失了）。

- **相关性与因果关系。** 现在已经讨论了很多关于两个变量之间的相关性，但值得记住的是那句老话：相关性并不意味着因果关系。两个变量可能纯粹是巧合而正相关，或者相关性可能是由一个隐藏的“混淆”变量引起的。参考文献 [159] 对统计上建立因果关系进行了深入而易懂的讨论。请参见此链接$^8$ 了解一个轻松的观点。

## bivariate.ipynb (用于绘制图 8.15)

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider
from scipy.stats import multivariate_normal
%matplotlib
```

指定相关系数 $\rho$... 以及方差 $\sigma_X^2$, $\sigma_Y^2$

```python
rho = 0.5
S1, S2 = 1, 1
```

$\sigma_X \sigma_Y$

```python
S12 = np.sqrt(S1*S2)
```

我们将并排绘制 2 个图形
底部留一点空间用于滑块

```python
fig = plt.figure(figsize=(10,6))
plt.subplots_adjust(bottom=0.15)
```

左侧图：概率密度函数的 3D 曲面
右侧图：x-y 平面上的等高线
右侧图使用相等的纵横比

```python
ax1 = fig.add_subplot(121, projection='3d')
ax2 = fig.add_subplot(122)
ax2.set_box_aspect(1)
ax2.set_title('2D projection')
ax2.yaxis.tick_right();
ax2.yaxis.set_label_position('right')
ax2.set_xlabel('x'); ax2.set_ylabel('y')
```

设置 3D 图的定义域

```python
xplot = np.linspace(-2,2)
yplot = np.linspace(-2,2)
X, Y = np.meshgrid(xplot,yplot)
```

给定 $\rho$ 绘制 2 个图形
协方差矩阵 $\Sigma$

```python
def plots(rho):
    Cov = [(S1, rho*S12), (rho*S12, S2)]
    rv = multivariate_normal(cov = Cov)
    Z = rv.pdf(np.dstack([X,Y]))
    cmap = 'rainbow'
    plot1 = ax1.plot_surface(X, Y, Z,
                            alpha=0.9, cmap=cmap)
    ax1.set_zlim(0, 0.3)
    ax1.set_xlabel('x')
    ax1.set_ylabel('y')
```

给定 $(X, Y)$ 的二元正态概率密度函数
为两个图指定颜色映射
绘制曲面

设置等高线数量
绘制等高线椭圆

```python
levels = np.linspace(0,np.max(Z),15)
plot2 = ax2.contourf(X, Y, Z,
                    levels = levels, cmap=cmap)
return plot1, plot2
```

滑块尺寸和位置
创建 $\rho$ 滑块
$-1 < \rho < 1$

```python
axt = plt.axes([0.34, 0.1, 0.4, 0.03])
rho_slide = Slider(axt, r'$\rho$',
                   -1, 1, valstep=0.01, valinit=0)
axt.add_artist(axt.xaxis)
axt.set_xticks([-1,0,1])
```

手动为滑块添加刻度

在 $\rho = 0$ 时初始化图形

```python
plots(0)
```

如果滑块移动则更新图形

```python
def update(val):
    ax1.clear()
    rho = rho_slide.val
    plots(rho)
```

从滑块获取新的 $\rho$ 值
重新绘制

```python
rho_slide.on_changed(update)
plt.show()
```

### 8.8 随机游走

> 一个粒子初始位于 $x_0 = 0$。在每个时间步，它以相等的概率向左或向右移动1单位距离。求 $N$ 步后距离原点的期望值。
> 将问题推广到二维。

*随机游走*是一个序列 $(X_N)$，其中 $X_N = \sum_{i=1}^N \varepsilon_i$，且 $\{\varepsilon_i\}$ 是独立同分布的变量。随机游走是一种在日常生活中出现的随机过程——从流体扩散到股票价格波动。关于随机过程的入门介绍，请参阅 [21,158,178]。

在本例中，我们将研究一种称为*对称随机游走*的简单随机过程，其定义为

$$X_N = \sum_{i=1}^N \varepsilon_i, \quad \text{其中 } \varepsilon_i = \pm 1 \text{ 的概率相等。}$$

换句话说，$\{\varepsilon_i\}$ 是从伯努利分布中抽取的独立同分布随机变量，其中 $\Pr(\varepsilon_i = 1) = \Pr(\varepsilon_i = -1) = 0.5$（即抛硬币）。我们可以将 $X_N$ 视为粒子在第 $N$ 步相对于原点的位移。

这种设置可能会让你想起高尔顿板（§7.8），其中 $X_n$ 表示小球在遇到 $n$ 个钉子后的水平位移。这里我们将问题简化为一维，这使得可视化和统计分析更加清晰。我们还将看到这种方法如何将问题推广到任意维度。

首先，与高尔顿板设置类似，我们可以对 $\varepsilon_i$ 应用中心极限定理（§8.3），并推断出随机变量 $X_N/\sqrt{N}$ 在大 $N$ 极限下服从标准正态分布 $\mathcal{N}(0, 1)$。等价地，在大 $N$ 极限下，$X_N \sim \mathcal{N}(0, \sqrt{N})$。

然而，问题要求的是距离 $|X_N|$ 的分布，而不是位移的分布。这个分布是什么并不立即清楚。让我们看看 Python 能告诉我们什么。

#### 模拟随机游走

代码 `randomwalk.ipynb` 模拟了一维随机游走问题，并生成了图 8.17 所示的轨迹和平均距离图。代码中的关键语法是函数 `np.cumsum`，它给出了从 $\{1, -1\}$ 中选择的伯努利随机变量的累积和。这为我们提供了粒子在第 $N$ 步位移的数组 $X_N$。

图 8.17 左侧面板显示了 $10^3$ 条轨迹，演化了 500 步。它们似乎形成了一个具有抛物线形状的簇。为了理解原因，让我们计算 $X_N$ 的均值和方差。

$$E[X_N] = \sum_{i=1}^N E[\varepsilon_i] = 0.$$
$$\text{Var}(X_N) = \sum_{i=1}^N \text{Var}(\varepsilon_i) = \sum_{i=1}^N E[\varepsilon^2] = \sum_{i=1}^N 1 = N.$$

我们预期大多数轨迹会保持在 $3\sigma$ 边界内，即抛物线 $f(N) = \pm 3\sqrt{N}$，如虚线所示。对代码稍作修改表明，轨迹在 $3\sigma$ 边界内停留的时间约为 $\sim 99.7\%$（练习 9）。

右侧面板中锯齿状的蓝色曲线显示了 $10^3$ 条轨迹的 $|X_N|$ 的平均值。该曲线可以用函数 $\sqrt{2N/\pi}$ 很好地近似。我们稍后会看到这个结果的来源。有趣的是，如此简单、可预测的平均值竟然会从一堆看似随机的轨迹中产生。

### $\chi$ 分布

以下定理告诉我们随机游走第 $N$ 步平均距离的分布。

**定理 8.6**（$\chi$ 分布）设 $Z_1, Z_2, \dots, Z_k$ 是从 $N(0, 1)$ 中抽取的独立同分布随机变量。那么，随机变量 $S_k = \sqrt{Z_1^2 + Z_2^2 + \dots + Z_k^2}$ 服从自由度为 $k$ 的 $\chi$（卡）分布。其概率密度函数由下式给出

$$f(x) = \frac{x^{k-1} e^{-x^2/2}}{2^{(k/2)-1} \Gamma(k/2)}, \quad (x \ge 0) \qquad (8.31)$$

且对于 $x < 0$，$f(x) = 0$。

一些代数运算表明，变量 $S_k$ 的均值和方差为

$$E[S_k] = \sqrt{2} \frac{\Gamma((k+1)/2)}{\Gamma(k/2)}, \quad \text{Var}(S_k) = k - (E[S_k])^2. \qquad (8.32)$$

注意，当自由度为 1 时，$E[S_1] = E[|Z_1|] = \sqrt{2}/\Gamma(1/2) = \sqrt{2/\pi}$。

利用这一观察，我们推断出变量 $S_1 = |X_N|/\sqrt{N}$ 的均值在大 $N$ 极限下趋近于 $\sqrt{2/\pi}$；即 $E[|X_N|] \approx \sqrt{2N/\pi}$。这证明了图 8.17 右侧所观察到的行为。

另一个有趣的分布出现在我们考虑粒子在区域 $x > 0$ 中花费的时间时。这引出了在练习 9 中探讨的惊人的*反正弦定律*。

#### 二维随机游走

让我们将问题推广到二维。从原点 $(0, 0)$ 出发，粒子在 $x$ 和 $y$ 方向上都从 $\{\pm 1\}$ 中随机选择位移。这意味着在下一步，粒子将位于 $(1, 1)$、$(-1, 1)$、$(1, -1)$ 或 $(-1, -1)$ 中的一个。这些轨迹如图 8.18 所示，其中我们模拟了 $10^3$ 条轨迹，演化了 $N = 500$ 步。

设 $X_N = Y_N = \sum_{i=1}^N \epsilon_i$。因此，第 $N$ 步距离原点的距离 $D$ 由 $D = \sqrt{X_N^2 + Y_N^2}$ 给出。

定理 8.6 告诉我们，变量 $S_2 = \sqrt{(X_N^2 + Y_N^2)/N} = D/\sqrt{N}$ 的均值趋近于自由度为 2 的 $\chi$ 分布的均值，即 $E[S_2] = \sqrt{2}\Gamma(3/2) = \sqrt{\pi/2}$。

换句话说，$E[D] \approx \sqrt{\pi N/2}$。这得到了 Python 的证实：图 8.18 右侧的平均距离图与我们的理论估计非常吻合。

此外，根据公式 8.32，$S_2$ 的方差由下式给出

$$\text{Var}(S_2) = 2 - \frac{\pi}{4}.$$

这意味着距离 $D$ 的标准差为 $\sigma \approx 1.1\sqrt{N}$。我们在图 8.18 左侧的轨迹簇周围绘制了 $3\sigma$ 圆。正如预期的那样，这几乎包含了整个轨迹簇。事实上，Python 告诉我们，轨迹在 $3\sigma$ 边界内停留的时间约为 $\sim 99\%$（练习 9）。

从所有这些关于随机游走的观察中，一个很好的收获是，尽管轨迹看起来是随机的，但统计学向我们揭示了隐藏的秩序和可预测性。

#### 讨论

- **一只醉酒的鸟。** 随机游走返回原点的概率是多少？事实证明，一维和二维随机游走是*常返的*，这意味着它们以概率 1 返回原点。然而，在三维及更高维度中，随机游走是*暂态的*，这意味着返回原点的概率严格小于 1。这启发了数学家角谷静夫（Shizuo Kakutani）的妙语：“*醉汉会找到回家的路，但醉鸟可能会永远迷路*”。
- **维纳过程。** 我们在本节中研究的随机游走在时间和空间上是离散的。在连续极限下，这种现象被称为*布朗运动*，或*维纳过程*，$W(t)$，由以下性质定义：
  1. $W(0) = 0$；
  2. $W$ 以概率 1 在 $t$ 上连续；
  3. 对于任意 $t \ge 0$ 和 $s > 0$，$W(t+s) - W(t) \sim \mathcal{N}(0, s)$。

维纳过程在物理学 [141] 和数学金融 [43] 中扮演着重要角色。

*诺伯特·维纳*（1894–1964）是一位美国数学家，他在随机过程和分析方面发表了开创性的工作。他的工作部分受到苏格兰植物学家*罗伯特·布朗*（1773–1858）对水中花粉运动观察的启发。

8.8 随机游走

461

![](img/3b19ef036102b26c72fe818c2c2f6c91_474_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_474_1.png)

### randomwalk.ipynb (用于绘制图 8.7)

```python
import numpy as np
import matplotlib.pyplot as plt
import random
%matplotlib
```

轨迹数量
每条轨迹的时间步数

```python
Nsims = int(1e3)
Nsteps = 500
```

初始化每一步的平均距离

```python
Sims = np.arange(Nsims)
Steps= np.arange(Nsteps+1)
SumDist = np.zeros_like(Steps)
```

并排绘制两个图
**左图：** 彩色随机游走

```python
fig,(ax1, ax2)=plt.subplots(1,2,figsize=(10,5))
ax1.set_xlim(0, Nsteps)
ax1.set_ylim(-3.5*np.sqrt(Nsteps),
            3.5*np.sqrt(Nsteps))
ax1.set_xlabel('Number of steps $N$')
ax1.set_ylabel('Displacement from the origin')
ax1.grid('on')
```

为轨迹分配不同颜色

```python
color=plt.cm.prism_r(np.linspace(0, 1, Nsims))
```

对于每条轨迹，
选择 Nsteps 个随机整数（0 或 1）
将它们重新缩放为 -1 和 1
累积求和
在前面添加第 0 步
绘制多彩轨迹
记录每一步的距离

```python
for i in Sims:
    R = [random.randint(0,1) for
         i in range(1,Nsteps+1)]
    moves = 2*np.array(R)-1
    traj = np.cumsum(moves)
    traj = np.insert(traj, 0, 0)
    ax1.plot(Steps, traj, '-',
             lw = 0.5, c = color[i])
    SumDist += np.abs(traj)
```

3σ 边界

```python
bound = 3*np.sqrt(Steps)
```

绘制边界（黑色虚线）

```python
ax1.plot(Steps, bound, 'k--',
         Steps, -bound, 'k--')
```

每一步的平均距离

```python
AveDist = SumDist/Nsims
```

**右图：** 蓝色表示平均距离
红色表示理论预测

```python
ax2.plot(Steps, AveDist, 'bo-', ms=1)
ax2.plot(Steps,np.sqrt(2*Steps/np.pi),'r',lw=1)
ax2.set_xlim(0, Nsteps)
ax2.set_ylim(0, np.ceil(np.max(AveDist)))
ax2.set_xlabel(r'Number of steps $N$')
ax2.set_ylabel('Mean distance from the origin')
ax2.legend(['Simulation', r'$\sqrt{2N/\pi}$'])
ax2.grid('on')
```

```python
plt.show()
```

### 8.9 贝叶斯推断

一些学生向某大学的数学系建议，他们希望在教学楼内安装一个新的饮水机（用于提供饮用水）供学生使用。系里决定进行一项调查，询问部分学生如果安装新饮水机，他们是否会使用。在受访的20名学生中，有9名表示会使用。那么，系里是否应该安装新饮水机呢？

乍一看，这似乎不是一个定义明确的数学问题。然而，这正是许多现实世界问题的典型特征，这些问题需要通过数学建模来做出明智的决策。

最简单的方法是直接说，由于受访的20人中只有9人（45%）会使用饮水机，那么推及更广泛的人群，我们可能预期数学系只有45%的人会使用新饮水机。也许系里的管理者希望至少有60%的人会使用新饮水机。因此，他们可能会决定不值得安装新饮水机。问题解决了——但真的解决了吗？

在本节中，我们将展示如何通过在假设、建模和决策过程中引入概率，以更复杂的方式来建模这个问题。我们将研究的过程称为*贝叶斯推断*，它在数据科学和复杂决策（例如机器学习）中扮演着关键角色。

以下是我们可以在建模中引入概率的两种方式。

-   让我们假设，随机选择的一名学生，如果安装了饮水机，他们表示会使用的概率是一个固定的值 $p$。如果我们把 $p$ 看作伯努利试验中的成功概率，那么对新饮水机做出积极回应的学生人数就服从二项分布（见 §7.5）。
-   我们并不确切知道 $p$ 的值，但我们可能对其可能取值的范围有一些先验信念。例如，系里已经有一些饮水机，或者如果调查是在新冠疫情爆发后不久进行的，那么 $p$ 可能会较低（很可能 < 0.5）。另一方面，如果系里周围没有饮水点，或者调查是在炎热的夏季进行的，那么 $p$ 可能会较高。这种信念可以用概率分布来数学建模，以指导我们的决策。

目前，假设我们对系里的学生了解不多，因此我们的先验信念可能是 $p$ 在0到1之间取任何值的概率都相等，*即* $p$ 来自均匀分布 $U(0, 1)$。这被称为*无信息先验*。

我们的目标是利用数据（结合我们的信念）来推断 $p$ 值的统计约束。答案将以 $p$ 的概率分布形式呈现。这个过程称为*贝叶斯推断*。

#### 先验、似然、后验

贝叶斯推断的目标是利用数据获得对模型参数 $\theta$（可能是一个包含多个参数的向量）的统计约束。贝叶斯推断的核心是 §7.7 中的贝叶斯定理。

$$\Pr(\theta|\text{data}) = \frac{\Pr(\text{data}|\theta)\Pr(\theta)}{\Pr(\text{data})} \tag{8.33}$$

值得学习上述方程中每一项的专业名称。

-   右边的 $\Pr(\theta)$ 称为*先验*。它反映了我们对模型参数值的初始信念。在我们的场景中，我们将从先验为 $U(0, 1)$ 开始，此时 $\Pr(\theta)$ 是常数。
-   $\Pr(\text{data}|\theta)$ 称为*似然*。它是在底层生成模型取参数 $\theta$ 并产生观测数据的概率。生成模型取决于具体情境。在饮水机场景中， $\theta = p$ ，生成模型是从二项分布 $B(20, p)$ 中抽取的随机变量。似然就是抽到的数字等于9（与观测数据匹配）的概率，*即*
    $$\Pr(\text{data}|\theta) = \Pr(X = 9|n = 20, p) = \binom{20}{9}p^9(1-p)^{11}.$$
-   $\Pr(\text{data})$ 称为*证据*。它可以简单地视为归一化因子，使方程 8.33 的右边成为一个概率分布。（在更高级的应用中，证据可用于比较不同模型的预测能力。）
-   左边的 $\Pr(\theta|\text{data})$ 称为*后验*概率分布（或简称后验）。这代表了我们在看到数据后对 $\theta$ 的更新信念。

简而言之，贝叶斯推断过程可以总结如下：从一个初始信念（先验$^9$）开始，我们使用数据和一个概率模型（似然）来更新我们的信念（后验）。

#### 编码

代码 bayesian.ipynb 通过以下步骤执行贝叶斯推断流程：

-   **步骤1：先验** – 从先验分布中抽取大量（例如 $10^5$ 个）$p$ 值。
-   **步骤2：似然** – 对于每个 $p$ 值，从 $B(20, p)$ 中抽取一个数字。
-   **步骤3：后验** – 如果步骤2的结果产生数字9，则存储该 $p$ 值，否则拒绝。对这个 $p$ 的分布进行归一化，就得到了后验。

$^9$ Tversky 和 Kahneman 的经典心理学论文 [204] 描述了先验如何导致明显有偏决策的有趣例子。

要理解为什么步骤3对应于贝叶斯定理 (8.33) 的右边，请将这个过滤过程视为先验与似然的乘积。一个 $p$ 值要成为可行的，它必须是从先验分布中抽取的*并且*，此外，从 $B(20, p)$ 中抽取得到9。后验就是这两个事件同时发生的概率。

图 8.19（上图）显示了使用均匀先验时的先验和后验概率。我们将这些概率表示为直方图，因此需要将数据分箱（这里我们在 $p$ 值上使用了20个箱，但你可以在代码中更改）。为了将给定数组中的数字放入箱中，我们使用 NumPy 函数 `np.histogram`，它对数据进行分箱但不生成直方图。然后我们归一化条形的高度，以在 $y$ 轴上显示概率值（而不是概率质量函数的值）。

我们看到后验是一个分布，其峰值出现在 $p$ 大约为 0.4–0.5 时，并且有显著的分散。事实上，代码还报告了后验的一些统计特性：

```
Posterior mean = 0.455
Mode at p = 0.475
90% credible interval from p = 0.275 to 0.625
```

参数值 $p$ 落在 90% *可信区间*内的概率是 90%。注意贝叶斯可信区间与频率派置信区间在哲学上的区别。一个 90% 的置信区间会在 90% 的情况下捕获参数的真实值。

计算可信区间的策略是考虑累积概率分布，并确定概率等于 0.05 或 0.95 的箱体位置。同样的策略在生日问题 §7.6 中用于确定概率超过 0.5 的位置。

#### Beta 分布

让我们研究一下后验对先验选择的敏感性。

先验常用的一族概率分布是 *beta 分布* $\beta(a, b)$，其中 $a, b > 0$ 是分布的形状参数。其概率密度函数由下式给出：

$$f(x) = \frac{\Gamma(a + b)}{\Gamma(a)\Gamma(b)}x^{a-1}(1 - x)^{b-1}. \qquad (8.34)$$

概率密度函数在 (0, 1) 上是连续的（如果 $a, b \ge 1$，则在 [0, 1] 上连续）。Beta 分布捕捉了 [0, 1] 上的广泛趋势，并包含了许多熟悉的分布。练习 12 探讨了当 $a$ 和 $b$ 变化时概率密度函数形状的范围。

我们注意到，当 $a = b = 1$ 时，概率密度函数简化为 $f(x) = 1$。因此，$\beta(1, 1) = U(0, 1)$，这就是图 8.19 上图中看到的先验。

在中图中，我们使用先验 $\beta(1, 3)$，它简化为一个二次函数 $\propto (x - 1)^2$。可以想象，如果我们相信大多数学生不会使用新饮水机（也许已经有很多饮水机了），就可以使用这个先验。

在下图中，我们使用先验 $\beta(4, 2)$，它给出了一个在 $p = 0.75$ 附近达到峰值的偏态分布。你能想到一个这种先验可能反映我们初始信念的情景吗？

尽管先验存在显著差异，但后验的形状是相似的。以下是三种先验产生的后验分布的比较。

### 8.9 贝叶斯推断

| 先验分布 | 后验均值 | 众数 | 90% 可信区间 |
| :--- | :--- | :--- | :--- |
| $\beta(1, 1)$ | 0.455 | 0.475 | [0.275, 0.625] |
| $\beta(1, 3)$ | 0.416 | 0.425 | [0.275, 0.575] |
| $\beta(4, 2)$ | 0.500 | 0.525 | [0.325, 0.675] |

表 8.1：三种不同先验分布的后验分析

（请注意，你自己运行代码时可能会得到略有不同的结果。）我们看到，后验分布主要受数据影响，而先验分布的影响要小得多。事实上，*随着数据量的增加，先验分布的影响会越来越小*。

分析后验分布将为系里是否应该安装另一个饮水机提供决策依据。例如，如果系里有100名学生，并且只有当至少有60名学生可能使用时，系里才会安装新的饮水机。那么，在先验分布 $\beta(1, 1)$ 或 $\beta(4, 2)$ 下，可信区间支持安装计划。

总之，这个仅包含两个数字（20次中有9次）的问题背后隐藏着大量的数学知识。现实世界的建模是一个充满假设、信念和不确定性的复杂过程。贝叶斯统计帮助我们阐明其中的一些不确定性，并利用它们做出有数学依据的决策。

贝叶斯统计是一个庞大的主题，这个小节无法全面涵盖。关于该主题的优秀入门介绍，请参阅 [123] 和 [139]。

#### 讨论

- **频率学派 vs. 贝叶斯学派。** 你迄今为止学习的所有概率和统计知识很可能都基于概率的*频率学派*解释。以下是频率学派和贝叶斯学派解释之间的一些关键概念差异。

| 频率学派解释 | 贝叶斯学派解释 |
| :--- | :--- |
| 数据来自某个概率分布。 | 数据是固定的。 |
| 模型参数是固定的。 | 模型参数遵循某个概率分布。 |
| 信念无关紧要。 | 初始信念（先验）是基本要素。 |
| 置信区间在 $x\%$ 的时间内包含真实参数值。 | 可信区间以 $x\%$ 的概率包含真实参数值。 |

- **马尔可夫链蒙特卡洛（MCMC）方法。** 在我们的代码中，我们通过测试从 $B(20, p)$ 中抽样是否得到9，来手动接受或拒绝从先验分布中抽取的值 $p$。现在想象一下，我们要约束 $n$ 个参数 $\theta = (\theta_1, \theta_2, \dots, \theta_n)$。在 $n$ 维参数空间中手动搜索可接受的 $\theta$ 值很快就会变得计算上不可行——这就是维度灾难。探索参数空间的一种更有效的方法是在参数空间中执行一种特殊类型的随机游走，称为*马尔可夫链蒙特卡洛*（MCMC）采样。这将在练习 **14** 中详细探讨。MCMC算法是实际数据分析中贝叶斯推断的重要组成部分。

- **PyMC** 是一个流行的用于执行贝叶斯推断的 Python 库。使用 PyMC，分析我们问题的代码（使用一系列复杂的 MCMC 采样器）可以缩减到寥寥几行。参见 [https://www.pymc.io](https://www.pymc.io)。

### 8.9 贝叶斯推断

469

```
bayesian.ipynb (用于绘制图 8.19)

import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import binom, beta
%matplotlib

数据
实现次数
直方图中的分箱数
我们将收集后验分布的 θ 值

Nsample, Nsuccess = 20, 9
Nsim = int(1e5)
Nbins = 20
post = []

先验分布 β(a, b) 的参数

a, b = 1, 1

从先验分布中抽样

pri = beta.rvs(a, b, size=Nsim)

对于每个参数值
输入到似然函数中
过滤：仅接受产生所需数据的参数值

for p in pri:
    like = binom.rvs(Nsample, p)
    if like == Nsuccess:
        post.append(p)

用于绘图的分箱边缘

bins = np.linspace(0, 1, Nbins+1)

先验分布（分箱后），_ = 冗余输出
先验分布（归一化）

pri_b, _ = np.histogram(pri, bins= bins)
pri_prob = pri_b/sum(pri_b)

后验分布（分箱后）
后验分布（归一化）

post_b, _ = np.histogram(post, bins= bins)
post_prob = post_b/sum(post_b)

并排绘制两个图形

fig,(ax1, ax2)=plt.subplots(1,2,figsize=(11,4))

每个直方图条的宽度
分箱的中心点

width = 1/Nbins
X = np.arange(0, 1 ,width) + width/2

将先验分布绘制为直方图

ax1.bar(X, pri_prob, width = width,
        color='coral', edgecolor='k')
ax1.set_title(f'Prior Beta({a},{b})')
ax1.set_xlabel(r'$\theta$')
ax1.set_ylabel(r'Pr($\theta$)')
ax1.set_xlim(0,1)

将后验分布绘制为直方图

ax2.bar(X, post_prob, width = width,
        color='royalblue', edgecolor='k')
ax2.set_title('Posterior')
ax2.set_xlabel(r'$\theta$')
ax2.set_ylabel((r'Pr($\theta|$data)'))
ax2.set_xlim(0,1)

plt.show()

# 代码在下一页继续
```

## bayesian.ipynb（续）

| 报告后验均值 | post_mean = sum(X*post_b)/sum(post_b)
print(f'Posterior mean = {post_mean:.3}') |
| 报告众数 | post_mode = np.argmax(post_prob)
print(f'Mode at p = {X[post_mode]:.3}') |
| 累积概率分布
找到第5和第95百分位数 | C = np.cumsum(post_b)/np.sum(post_b)
p05 = np.searchsorted(C, 0.05)
p95 = np.searchsorted(C, 0.95) |
| 报告90%可信区间 | print('90% credible interval from '
      f'p = {X[p05]:.3} to {X[p95]:.3}') |

### 8.10 机器学习：聚类与分类

> 参见 §8.6 中的数据集 A 和 B。
a) 如果我们将它们合并成一个数据集（甚至可能打乱行顺序），我们如何再次将它们分开？
b) 一个（之前被忽略的）数据点读数为 (0, 0)。它属于哪个数据集？

在统计学中，我们使用数学工具分析数据，以帮助我们进行推断和决策。*机器学习*借鉴了统计学（以及概率论、微积分、线性代数*等*）的思想，并利用这些思想基于某些数据和（如果适用）训练来做出决策和预测。统计学和机器学习的共同点在于对*数据*的使用。

机器学习的两个主要分支是*监督*学习和*无监督*学习¹⁰。

在监督学习中，算法使用训练数据集来学习各种特征如何决定数据中对象的标签。具有某些共同特征的对象共享相同的标签。一旦训练完成，算法就会接收新的未标记数据，并根据训练结果确定标签。如果标签是离散的（例如猫或狗，1或0），我们称此任务为*分类*。（如果标签是连续的，则任务是*回归*。）

在无监督学习中，我们不知道数据中对象的“真实”标签，也没有训练数据集。一个可能的任务是找到相似（相对于某种度量）的对象子群，并为每个子群分配一个标签。这就是*聚类*任务。

在本节中，我们将研究如何在 Python 中执行简单的分类和聚类算法。

#### k-均值聚类

让我们首先考虑一个聚类任务。从 §8.6 中合并的数据集 A 和 B 开始，如图 8.20 左图所示。假设我们不知道哪个数据点来自哪个文件。目标是将它们分成两个簇。由于目标是为未标记的数据集分配标签，这是一个无监督的机器学习任务。

*k-均值算法*是一种简单的聚类算法，包含以下步骤。

1. 指定 *k*，即数据中的簇数¹¹。
2. 随机分配 *k* 个数据点作为簇中心 **c**ᵢ（也称为*质心*），其中 *i* = 1, 2, . . . , *k*。
3. 对于每个数据点 **x**ᵢ，计算其到质心的距离 |**x**ᵢ − **c**ⱼ|。
   如果 **c**ⱼ 是离 **x**ᵢ 最近的质心，我们将 **x**ᵢ 分配给簇 *j*。换句话说，如果¹²
   *j* 使得 *D*(*n*) = |**x**ᵢ − **c**ₙ| 最小化，其中 *n* = 1, 2, . . . , *k*，则 **x**ᵢ 属于簇 *j*。

¹⁰ 还有*强化学习*——人工智能的重要组成部分。
¹¹ 我们凭肉眼判断合并后的数据集包含两个簇，但有时数据中的簇数可能不那么明显。*k*-均值算法可以被修改，以便从数据中确定最合适的 *k* 值。这在业界被称为“肘部法则”。
¹² 如果一个点到多个簇的距离相等，可以随机选择一个。

## 4. 将质心更新为每个聚类数据的均值。换句话说，令 $\mathbf{x}_i$ 为上一步中聚类 $j$ 中的所有数据点。那么，新的质心就是均值 $\langle \mathbf{x}_i \rangle$。
5. 重复步骤 3 和 4，直到质心不再发生变化。

算法的结果是：1) 每个数据点的一个标签（聚类 ID），2) $k$ 个质心的坐标。

在实践中，距离度量 $|\cdot|$ 不必是物理距离。例如，给定一张彩色图像，可能希望将颜色相似的像素聚类在一起，此时两点之间的距离就是它们 RGB 值的差异。通过这种方式，只保留 $k$ 种颜色，$k$-均值聚类可用于图像压缩和分割（练习 16）。

a) 让我们应用 $k$-均值聚类，为合并数据集中的每个点添加一个标签（0 或 1）。我们将把聚类 0 中的所有点着为红色，聚类 1 中的所有点着为蓝色。由于标签已被移除，我们无法分辨哪种颜色属于哪个数据集。我们唯一的目标是将它们分成两个聚类。

代码 `clustering.ipynb` 展示了如何使用 `sklearn` 执行 $k$-均值聚类。该代码生成了图 8.20 的右侧面板，显示了两个不同颜色的聚类及其质心（黑色十字）。代码报告的这些质心坐标为：

```
After 3 iterations, the centroids are at
[ 3.00014779 -2.97393273] and
[-0.09937072  3.81232351]
```

事实上，这些数据是从两个双变量正态分布中采样生成的，其均值分别位于 $(3, -3)$ 和 $(0, 4)$。$k$-均值质心与聚类的实际均值一致。

b) 我们可以让 `sklearn` 预测数据点 $(0, 0)$ 属于哪个聚类。

```
point = [0, 0]
kmeans.predict([point])[0]
```

输出为 1，意味着它属于蓝色聚类。

![](img/3b19ef036102b26c72fe818c2c2f6c91_485_0.png)

图 8.20：$k$-均值聚类前（左）和后（右）的数据。黑色十字是聚类的质心。

```
clustering.ipynb (for plotting the right panel of fig. 8.23)

import pandas as pd
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
%matplotlib

Use sklearn to perform k-means clustering

Import data from two csv files (make sure they are in the same directory as this ipynb file)
data0 = pd.read_csv('datasetA.csv', sep=',', header=None)
data1 = pd.read_csv('datasetB.csv', sep=',', header=None)

Combine (concatenate) the datasets
X = pd.concat([data0, data1])

Perform k-means clustering with k = 2
random_state allows reproducibility
Fetch the centroids
kmeans = KMeans(n_clusters=2, random_state=4, n_init='auto').fit(X)
centr = kmeans.cluster_centers_

fig, ax = plt.subplots(1,1)

Plot the datapoints, using the labels (0 or 1) as dot colours (red or blue)
ax.scatter(X.values[:,0], X.values[:,1], c=kmeans.labels_, cmap='bwr_r', s=10, alpha=0.5)

Mark the centroids with big black crosses
ax.scatter(centr[:,0], centr[:,1], c='k', s=80, marker='x')
ax.set_title('k-means clustered data')
ax.set_xlabel('x')
ax.set_ylabel('y')
plt.grid('on')
plt.show()

Report number of iterations and centroid coordinates
print(f'After {kmeans.n_iter_} iterations, the centroids are at')
print(f'{centr[0,:]} and \n{centr[1,:]}')
```

#### k-近邻 (kNN) 分类

在聚类中，我们从无标签数据开始，并为每个数据点分配一个标签。如果我们从*一些*有标签的数据开始，并用它们来推断无标签数据点的标签呢？这就是*分类*的目标。

让我们研究一种称为 *k-近邻 (kNN)* 算法的分类方法。请遵循以下步骤。

1. 创建训练数据集 $X^t = \{\mathbf{x}^t_i, \ell_i\}$，其中每个 $\mathbf{x}^t_i$ 是一个无标签数据点，$\ell_i$ 是其标签。
2. 令 $\mathbf{x}$ 为一个我们希望分配标签的无标签数据点。计算 $\mathbf{x}$ 到训练数据中所有点的距离，*即*对于所有 $\mathbf{x}^t_i$，计算
$$|\mathbf{x} - \mathbf{x}^t_i|.$$
3. 选择一个整数 $k \in \mathbb{N}$，并根据距离 $|\cdot|$ 选择 $\mathbf{x}$ 在训练集中的 $k$ 个最近邻。令集合 $L$ 为 $\mathbf{x}$ 的 $k$ 个最近邻的标签。
4. $\mathbf{x}$ 的标签由 $L$ 的众数决定，*即* $\mathbf{x}$ 被分配为其 $k$ 个最近邻中最常见的标签。

下面的示意图说明了 *k* = 4 的 *k*NN 分类。所示训练集的标签为 *apple*、*pear* 或 *avocado*。根据 *k*NN 分类算法，标记为 ? 的无标签点将被标记为 *apple*。

![](img/3b19ef036102b26c72fe818c2c2f6c91_487_0.png)

图 8.21：4-近邻分类算法将为无标签点 ? 分配 *apple* 标签。

如果出现平局，可以不分配标签，或者从众数值中随机选择一个，或者（如 *sklearn* 中所做的）选择在有序训练数据中首先出现的那个众数标签。

与聚类一样，距离度量 | · | 不一定必须是物理距离，但可以根据目的进行定义。这使得分类技术可用于图像处理，例如，识别图像中显示的对象，或填充缺失的细节（*图像修复*）。

现在让我们使用数据集 A 和 B 进行分类实验。

代码 *classification.ipynb* 将演示使用 *sklearn* 进行*训练*、*测试*和*分类*。我们现在讨论代码中的关键概念和要点。

**1. 训练** 首先，我们为合并数据集中的每个点创建一个正确标签的列表。

然后，我们随机选取合并数据（及其正确标签）的 10% 用作训练集 $X^t$。这通过 *sklearn* 函数完成：

```
train_test_split(X, label, train_size=0.1, random_state=4)
```

参数 *random_state* 允许在每次运行中重现相同的结果。

训练集如图 8.22 所示，其中训练数据点用十字标记。三个面板显示了使用 $k = 1, 2, 3$ 个最近邻的分类结果。阴影区域根据分类结果着为蓝色或红色——红色区域中的点将被标记为 0，蓝色区域中的点将被标记为 1。分类的关键语法（如果 $k = 3$）是：

```
clf = KNeighborsClassifier(n_neighbors = 3)
```

阴影是使用函数 *DecisionBoundaryDisplay* 生成的。

注意图 8.22 中不同 $k$ 值下红色和蓝色区域之间的不同边界。对于 $k = 1$，边界（白色锯齿线）由其最近邻是边界两侧不同颜色的两个训练点中的任意一个的点组成。这意味着沿着这条边界，1NN 分类会导致平局，尽管在实践中，由于边界是一条无限细的线，处理这种模糊性的可能性极低。

对于 $k = 2$，（现在更大的）白色区域中的任何点都有两个不同颜色的最近邻。着色算法不会尝试打破平局，而是将此区域保留为白色。

最后，对于 $k = 3$，我们看到浅蓝色和浅红色区域跨越 $k = 1$ 线。对于浅蓝色区域中的一个点，其 3 个最近邻是 2 个蓝色和 1 个红色训练点（浅红色区域中的点类似）。

我们推断，最好选择 $k$ 为奇数，以尽可能避免平局。

![](img/3b19ef036102b26c72fe818c2c2f6c91_488_0.png)

#### 2. 测试

让我们看看在仅使用 10% 的数据进行训练的情况下，$k$NN 的表现如何。剩余的数据（无标签）使用以下语法输入到 $k$NN 算法中：

```
clf.predict(X_test)
```

然后将得到的分类预测与实际分类进行比较。分类测试阶段的准确性度量通常以*混淆矩阵*的形式呈现，其对角线是正确分类的计数，非对角线条目是错误分类的计数。在我们的情况下，有两个类别 {0, 1}，混淆矩阵是定义如下的 $2 \times 2$ 矩阵：

$$\text{Confusion matrix} = \begin{pmatrix} \text{Predicted} = 0, \text{true} = 0 & \text{Predicted} = 0, \text{true} = 1 \\ \text{Predicted} = 1, \text{true} = 0 & \text{Predicted} = 1, \text{true} = 1 \end{pmatrix}.$$

代码 classification.ipynb 报告了测试阶段的以下输出。

```
Confusion matrix =
[[444   1]
 [  1 454]]
Accuracy = 0.998
(-0.8404,0.1561) is classified as 1 but should be 0
(2.2737,1.5929) is classified as 0 but should be 1
```

准确率分数就是正确分类的比例。尽管只使用了 10% 的数据进行测试，但分数确实非常高。这是由于数据被清晰地分为 2 个类别，只有少数模糊点位于界面附近。

图 8.23 总结了测试阶段。比较左侧（真实分类）和右侧（测试结果），我们看到分类结果非常出色！事实上，你可以用眼睛找出两个错误分类的点在哪里。这让我们高度确信该分类器可用于预测未见数据的分类。

![](img/3b19ef036102b26c72fe818c2c2f6c91_489_0.png)

图 8.23：测试 $k$NN 分类。左侧显示真实分类数据，右侧显示 3-近邻分类的结果，其中 10% 的数据用于训练（显示为十字）。用于测试的数据显示为圆圈。分类中有 2 个错误（你能发现它们吗？），准确率为 99.8%

#### 3. 分类

最后，我们使用 $k$NN 分类器来预测数据点 (0,0) 的标签，如下所示。

```python
point = [0,0]
clf.predict([point])[0]
```

输出为 0，意味着它属于红色簇。这表明该数据点来自数据集 A。请注意，使用不同的训练数据集可能会导致不同的预测结果。

scikit-learn 中内置了许多其他聚类$^{13}$和分类$^{14}$算法。其中一些算法将在练习 17 中进行探讨。

#### 讨论

- **关于机器学习的更多内容。** 当然，不可能在本书的简短章节中涵盖这个广阔且快速发展的领域。以下是一些关于该主题的优秀入门参考文献。关于机器学习的全面入门介绍可参见 [117]。温和的数学入门介绍可参见 [53]。参考文献 [136, 186] 提供了非常易读的介绍，并附有 Python 代码，涵盖了神经网络和深度学习等关键主题。

## classification.ipynb（用于绘制图 8.23 的右侧面板）

```python
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import train_test_split
from sklearn.inspection import DecisionBoundaryDisplay
from sklearn.metrics import confusion_matrix
%matplotlib
```

kNN 分类器

用于将数据分割为训练集和测试集

用于为分类区域着色并绘制边界

用于在测试期间生成混淆矩阵

```python
data0 = pd.read_csv('datasetA.csv',
                    sep=',', header=None)
data1 = pd.read_csv('datasetB.csv',
                    sep=',', header=None)
```

从与本 ipynb 文件相同目录的 csv 文件中导入数据

```python
X = pd.concat([data0, data1])
label = len(data0)*[0] + len(data1)*[1]
```

合并（连接）数据集
创建正确标签的列表

```python
X_train, X_test, y_train, y_test = train_test_split(X, label,
                     train_size=0.1, random_state=4)
```

**训练：** 保留 10% 的数据用于训练，其余用于测试
random_state 允许结果可复现

```python
clf = KNeighborsClassifier(n_neighbors = 3)
```

初始化 kNN 分类器

```python
clf.fit(X_train, y_train)
```

在训练集上执行 kNN

```python
fig, ax = plt.subplots(1,1)
cm = 'bwr_r'
```

此颜色映射将 0 映射为红色，1 映射为蓝色

```python
DecisionBoundaryDisplay.from_estimator(
    clf, X, cmap=cm, alpha=0.8, ax=ax)
```

为红色/蓝色区域着色
（使用完整数据）

```python
predi = clf.predict(X_test)
score = clf.score(X_test, y_test)
print('Confusion matrix = ')
print(confusion_matrix(predi, y_test))
print(f'Accuracy = {score:.3}')
```

**测试：** 在测试集上尝试 kNN
计算并报告准确率分数和混淆矩阵

```python
for i,(c1,c2) in enumerate(zip(y_test,predi)):
    if c1 != c2:
        x = X_test.iloc[i, 0]
        y = X_test.iloc[i, 1]
        print(f'({x},{y}) is classified as '
              f'{c2} but should be {c1}')
```

报告错误分类
（iloc 定位数据框的组件）

```python
ax.scatter(X_train.iloc[:,0],X_train.iloc[:,1],
           c=y_train, cmap=cm, marker ='x')
ax.scatter(X_test.iloc[:,0], X_test.iloc[:,1],
           c=predi, cmap=cm, edgecolors="k",
           alpha=0.5,)

ax.set_title(r'kNN classification')
ax.set_xlabel('x')
ax.set_ylabel('y')
plt.show()
```

将训练集绘制为正确颜色的叉号
将测试集绘制为正确颜色的黑色边缘圆圈

### 8.11 练习

1. *（中心极限定理）* 使用 `CLT.ipynb` 来帮助你回答这些问题。

    a. 使用代码重现图 8.3 的每一行。
    现在考虑最后一行（反正弦分布 8.13）。验证 Python 对于红色曲线的均值和方差的计算结果是否接近中心极限定理所建议的值。
    建议：首先，手动证明对于反正弦分布 8.13，我们有
    $$\mu = \frac{1}{2}, \quad \sigma^2 = \frac{1}{8}.$$

    b. *（Bates 分布）* 重现图 8.2 的每个面板。此外，将 Bates 分布 (8.14) 叠加在直方图上。

    c. 当底层分布是反正弦分布时，重现图 8.2 的每个面板。你认为 $n$ 需要多大才能使正态近似准确？（这有点主观。）

    d. *（柯西分布）* 验证当随机变量从柯西分布 (8.15) 中抽取时，样本均值遵循相同的柯西分布（而不是正态分布）。这是中心极限定理不适用的一个例子。
    建议：在区间 $[-5, 5]$ 上绘制所有内容，并使用参数 `binrange = [-5, 5]` 告诉 Seaborn 将直方图限制在此范围内。

    e. *（广义中心极限定理）* 重现图 8.4（即当随机变量从 4 个不同的分布中抽取时）。使用你最喜欢的 pdf 进行进一步实验。
    查找 Lindeberg 条件，并尝试打破广义中心极限定理所预测的收敛性。

2. *（假设检验）* 使用 `ttest.ipynb` 作为这些问题的起点。

    a. 重现图 8.5（$t$-分布的直方图）。建议：使用 Seaborn 并调整 bin 的数量。

    b. 绘制图 8.6（不同自由度 $\nu$ 下的学生 $t$ 分布的 pdf）。除了在 $\nu$ 增加时改变曲线的颜色外，尝试同时增加曲线的透明度（alpha 值）。

    c. 绘制图 8.9 的中间面板（显示代表 $p$-值的阴影区域）。

    d. *（单尾 $t$-检验）* 假设检验！t-test 修改代码以使用与 §8.4 中描述的相同样本执行以下单尾假设检验。
    $$(A) \quad H_0: \mu = 1.5 \quad H_1: \mu < 1.5$$
    $$(B) \quad H_0: \mu = 1.5 \quad H_1: \mu > 1.5$$
    代码应报告每种情况下的 $p$-值，包括使用和不使用 SciPy 的 `ttest_1samp` 的情况，并生成 $\mu$ 估计值的 pdf 图（类似于图 8.9 的顶部面板）。95% 置信区间应被阴影覆盖。
    提示：在 `ttest_1samp` 中使用 `alternative` 参数。参见 SciPy 文档。
    [答案：对于 (A) $p = 0.1433$。在 95% 置信度下 $\mu < 1.9093$。]

    e. *（第二类错误）* 使用与 §8.4 中描述的相同原假设和备择假设（$H_0 : \mu = 1.5$ 和 $H_1 : \mu \neq 1.5$），使用从 $\mathcal{N}(1, 1)$ 中抽取的另一组 $n = 5$ 个数字再次执行 *t*-检验。重复 1000 次。跟踪执行了多少次测试以及有多少次未能拒绝原假设。从而计算 $\beta$（犯第二类错误的概率）的值。
    [答案：$\beta$ 等于 $p$-值，这个值高得令人不安。我们确实希望它是一个小数字。]
    重复此练习，这次将样本量增加到 $n = 10$。证明 $\beta$ 大幅降低到仅 1% 左右。

3. *（$\chi^2$ 分布）* 使用 `chi2test.ipynb` 来帮助回答以下问题。

    a. 下表取自 [56]。

    | 自由度 | 5% | 1% | ? |
    | :--- | :--- | :--- | :--- |
    | 1 | 3.841 | 6.635 | 10.828 |
    | 2 | ? | 9.210 | 13.816 |
    | 3 | 7.815 | 11.345 | 16.266 |
    | 4 | 9.488 | ? | 18.467 |

    使用 Python 填写表中缺失的 3 个条目。

    b. 重现图 8.10 的每个面板。建议：使用 Seaborn。

    c. *（最小 $\chi^2$ 参数估计）* 使用 §8.5 中的数据集，我们证明了当 $p_{\text{success}} = 0.5$ 时，检验统计量 $\chi^2 \approx 12.84$
    现在计算 $p_{\text{success}}$ 在 $(0.1, 0.9)$ 范围内的一系列值的检验统计量 $\chi^2$。从而绘制 $\chi^2$ 对 $p_{\text{success}}$ 的图。建议：使用对数 $y$ 轴以获得显著效果。
    估计使 $\chi^2$ 最小化的 $p_{\text{success}}$ 值（精确到小数点后两位）。
    解释使 $\chi^2$ 最小化的这个 $p_{\text{success}}$ 值的含义。

    d. *（自由度）* 使用 §8.5 中的数据集，我们可以使用简单公式估计 $p_{\text{success}}$
    $$\hat{p} = \frac{\text{观察到的正面总数}}{\text{抛掷硬币总数}}.$$
    证明 $\hat{p} = 0.4125$。
    现在考虑以下原假设和备择假设。
    $$H_0 : \text{正面次数服从二项分布}$$
    $$H_1 : \text{正面次数不服从二项分布}$$
    使用 $\chi^2$ 检验统计量和 $\alpha = 0.05$ 进行假设检验。
    建议：自由度 $= C - N_{\text{param}} - 1$，其中 $C$ 是数据中的类别数，$N_{\text{param}}$ 是 pdf 中的参数数量。在此上下文中，二项分布有一个参数 $p_{\text{success}}$。因此，你需要将自由度设置为 $C - 2$。

### 8.11 练习

4 (回归) 使用 `regression.ipynb` 来帮助你解答这些问题。

- a. 修改代码，使回归线使用 Seaborn 的 `regplot` 函数绘制，而不是 NumPy 的多项式库。

- b. 以下是一些简单的最小二乘问题：
    i. 考虑 50 个均匀分布在 $x \in [0, 1]$ 上的值。从正态分布 $\mathcal{N}(x, 1)$ 中随机选择 $y$。生成 $(x, y)$ 的散点图并找到回归线的方程。将此线添加到你的图中。
    建议：使用 §8.6 中讨论的矩阵方法来获得回归线。然后检查它是否与 NumPy 或 Seaborn 的答案匹配。
    ii. 修改第 (i) 部分的代码，使 $y$ 改为从正态分布 $\mathcal{N}(x^2, 1)$ 中抽取。生成 $(x, y)$ 的散点图并找到最小二乘抛物线的方程。将此抛物线添加到你的图中。（建议同上）。
    iii. 考虑 $[0, 1] \times [0, 1]$ 上的 100 个均匀分布的网格点，令 $z = 1 - \rho$，其中 $\rho$ 从正态分布 $\mathcal{N}(0, 1)$ 中抽取。生成 $(x, y, z)$ 的散点图并找到最小二乘平面的方程。将此平面添加到你的图中。
    建议：使用矩阵方法（公式 8.24）。有用的命令：`np.meshgrid` 和 `flatten()`。

5 (量化辛普森悖论) 考虑以下数据，该数据给出了学生和教职员工被要求参加某项测试时的成功和失败次数。

| 大学 A | 通过 | 失败 | 总计 |
| :--- | :--- | :--- | :--- |
| 学生 | $a$ | $b - a$ | $b$ |
| 教职员工 | $A$ | $B - A$ | $B$ |
| 大学 B | 通过 | 失败 | 总计 |
| 学生 | $c$ | $d - c$ | $d$ |
| 教职员工 | $C$ | $D - C$ | $D$ |

- a. 推导出如果满足以下条件，则会发生辛普森悖论：
    $$\frac{a}{b} < \frac{A}{B} \text{ 且 } \frac{c}{d} < \frac{C}{D}, \quad \text{但是} \quad \frac{a+c}{b+d} > \frac{A+C}{B+D}.$$
    这意味着在每个大学中，学生通过测试的可能性都低于教职员工。然而，对于合并的人口，学生通过测试的可能性似乎高于教职员工。

- b. 给出一个非负整数 $(a, b, c, d)$ 和 $(A, B, C, D)$ 的例子，使得辛普森悖论发生。确保 $a < b$, $A < B$, $c < d$ 且 $C < D$。

- c. 从 $U(1, 100)$ 中采样整数 $b, B, d, D$，并分别从 $U(0, b)$, $U(0, B)$, $U(0, d)$ 和 $U(0, D)$ 中采样整数 $a, A, c, C$。
    找出辛普森悖论发生的概率。（答案：$\approx 1\%$。）

6 (相关系数) 使用公式 8.26，证明图 8.14 所示数据集的相关系数 $r$ 为：

- 数据集 A：$r = 0.6955$
- 数据集 B：$r = 0.6652$
- 合并数据：$r = -0.1981$

我们得出结论，数据集 A 和 B 显示 $x$ 和 $y$ 之间存在中等程度的正相关。合并后的数据显示出较弱的负相关。
建议：在 Python 中计算 $r$ 有多种方法，例如：

- SciPy 的 `stats.pearsonr`
- SciPy 的 `stats.linregress`
- NumPy 的 `corrcoef`
- Pandas 的 `print(df.corr())`

最后两种方法打印一个对称矩阵，显示所有列对之间的 $r$ 值。

7 (决定系数) 使用公式 8.27 证明在数据集 A 中，决定系数 $R^2 \approx 0.48$。注意这仅仅是相关系数的平方。
现在，通过数据绘制另一条线（拟合可以尽可能差）。计算 $R^2$，你会发现它总是低于回归线的 $R^2$。
现在是一个挑战。假设我们使用直线 $y = mx + c$ 来拟合数据集 A。绘制 $R^2$ 的值作为热图，其中 $(m, c)$ 在最小二乘参数 $(\alpha, \beta)$ 附近变化，你应该用一个点来定位它们。
建议：调整 `pcolormesh` 中的 `vmin` 和 `vmax`，直到你看到一个以 $(\alpha, \beta)$ 为中心的椭圆轮廓。

8 (二元正态分布) 使用代码 `bivariate.ipynb` 作为这些问题的起点。

- a. 文件 `datasetB.csv` 中的随机数对 $(x, y)$ 来自二元正态分布。估计 $\mu_x, \mu_y, \sigma_x, \sigma_y$ 和 $\rho$。

- b. 假设 $\mu_X = \mu_Y = 0$，协方差矩阵为 $\Sigma = \begin{pmatrix} 5 & 2 \\ 2 & 4 \end{pmatrix}$。
    计算（手动）二元正态概率密度函数的轮廓椭圆的尺寸和方向。验证你的答案与代码输出一致。

- c. 重现图 8.16（数据集 A 的置信椭圆）。有关说明，请参见 https://matplotlib.org/stable/gallery/statistics/confidence_ellipse.html。

- d. (二元正态的 68-95-99.7 法则) 考虑标准二元正态分布（$\mu_x = \mu_y = 0$ 且 $\sigma_x = \sigma_y = 1$）。证明（例如通过蒙特卡洛模拟）当 $\rho = 0$ 时，随机选择的数对 $(x, y) \in \mathbb{R}^2$ 位于 $1\sigma$ 椭圆内的概率约为 39%。
    （将其与一元正态分布的 68% 进行比较。）
    （建议：执行此操作的代码非常简短。如果 $\rho = 0$，且 $X$ 和 $Y$ 从 $\mathcal{N}(0, 1)$ 中抽取。因此它们的和服从自由度为 2 的 $\chi^2$ 分布。$1\sigma$ 椭圆是所有满足 $X^2 + Y^2 \le 1$ 的点。）
    因此，通过数值方法证明标准一元正态分布的 68-95-99.7 法则对于标准二元正态分布变为 39-86-99。
    研究改变 $\rho$ 如何影响这些数字。

- e. (*边缘分布*) 使用 Seaborn 的 `jointpoint` 函数来可视化 `datasetA.csv` 中 $X$ 和 $Y$ 的边缘概率密度函数。

9 (*随机游走*) 使用 `randomwalk.ipynb` 作为这些问题的起点。

- a. 在一维随机游走模型中，绘制直方图显示以下分布：
    (i) $X_{1000}$，即 1000 步后距离原点的位移，
    (ii) $|X_{1000}|$，即 1000 步后距离原点的距离。
    在每种情况下，叠加一条合适的曲线来近似该分布。
    建议：根据文本中的讨论，(i) 近似正态分布，(ii) 近似 $\chi$ 分布 (8.31)。

- b. 验证一维随机游走停留在图 8.17 所示 $3\sigma$ 边界内的时间百分比为 99.7%。预测 $1\sigma$ 和 $2\sigma$ 边界的结果并验证你的答案。
    对二维随机游走重复此操作。

- c. 重现图 8.18 的二维随机游走。
    现在修改代码，使粒子在每一步只能进行以下移动之一：上、下、左或右，概率相等。证明平均距离可以近似为 $E\left[\sqrt{X_N^2 + Y_N^2}\right] = \sqrt{\pi N}/2$。
    相应地修改 $3\sigma$ 圆。通过数值验证轨迹在 $\sim 99\%$ 的时间内停留在 $3\sigma$ 圆内。

- d. 在同一张图上绘制自由度为 $N$ 的 $\chi$ 分布，其中 $N = 1$ 到 10。以合理的方式改变曲线的颜色。

10 (*赌徒破产*) 想象一个场景，一个赌徒开始时有 £10，每局游戏以概率 $p$ 赢得 £1，或以概率 $1 - p$ 输掉 £1。

- a. 首先考虑 $p = 0.5$ 的情况。这可能是一个通过抛掷公平硬币来决定赌徒输赢的游戏。当以下任一场景发生时，赌徒停止游戏。
    A) 赌徒有 £20，B) 赌徒有 £0。
    模拟此场景。绘制所玩游戏数量的分布并找到平均值。
    （答案：100 局游戏）

- b. 用 $p = 0.4$ 重复实验。建议：使用 `scipy.stats` 从伯努利分布中抽取随机变量。
    （答案：48 局游戏）
    关于解析解、进一步参考文献以及此问题（可追溯至帕斯卡）的历史意义，请参见 [77] 的第 5 章。

11 (*反正弦定律*) 考虑从 $X_0 = 0$ 开始的一维对称随机游走。令 $N_+$ 为随机游走在区域 $X > 0$ 中花费的总步数。
模拟大量随机游走，每个游走有 $N_{\text{steps}}$ 个时间步。
绘制 $N_+ / N_{\text{steps}}$ 的分布（该比率量化了轨迹在区域 $X > 0$ 中花费的时间）。证明该分布可以很好地用反正弦分布近似，其概率密度函数为：

$$f(x) = \frac{1}{\pi\sqrt{x(1-x)}}$$

（参见公式 8.13）。你应该会得到与下图类似的结果（红色曲线是反正弦分布）。

![](img/3b19ef036102b26c72fe818c2c2f6c91_497_0.png)

这个结果被称为 *列维第一反正弦定律*。更多细节以及对此结果的反直觉解释，请参见 [77] 的第 29 章。

## 12 （*贝塔分布*）
贝塔分布的概率密度函数为

$$f(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)}x^{a-1}(1-x)^{b-1}, \quad (8.35)$$

其中 $a, b > 0$。在定义域 $[0, 1]$ 上，绘制以下图形：

- a. 对于不同的 $a > 0$ 值，绘制 $\beta(a, a)$
- b. 对于不同的 $a$ 值，绘制 $\beta(a, 2)$
- c. 对于不同的 $b$ 值，绘制 $\beta(1, b)$

在每种情况下，描述改变自由参数的影响。

## 13
使用代码 `bayesian.ipynb` 来帮助你回答这些问题。

- a. 尝试不同的贝塔先验分布，观察后验分布的响应。一个建议是尝试先验 $\beta(0.5, 0.5)$。这个函数看起来熟悉吗？（参见上一个问题）。你能想到在什么情况下有人可能认为这个先验是合适的吗？
- b. （*共轭先验*）假设先验是 $\beta(a, b)$，似然是二项分布。那么，给定 $N$ 次观测中有 $k$ 次成功的数据，可以证明后验是另一个贝塔分布：

$$\beta(a+k, b+N-k).$$

通过在图 8.19 的每个面板中，将合适的贝塔分布图叠加在后验图上，来验证这一观察结果。对于给定的似然函数，如果先验和后验属于同一分布族，我们称该先验是该似然的 *共轭先验*。更多细节和证明请参见 [123] 的第 9 章。

## 14 （*使用 Metropolis-Hastings 算法的 MCMC 采样*）
让我们重新审视喷泉问题，尝试以下 *Metropolis-Hastings* 算法。请遵循以下步骤。

- **步骤 1：** 选择任意初始参数值 $\theta_i$
- **步骤 2：** 从正态分布 $\mathcal{N}(\theta_i, 0.1)$ 中抽取一个样本 $\theta_{i+1}$（这被称为 *提议分布*）。
- **步骤 3：** 计算 *接受比率* $\alpha$，其定义为
$$\alpha := \frac{\Pr(\theta_{i+1}|\text{data})}{\Pr(\theta_i|\text{data})} = \frac{\text{Likelihood pmf}(\theta_{i+1}) \times \text{Prior pdf}(\theta_{i+1})}{\text{Likelihood pmf}(\theta_i) \times \text{Prior pdf}(\theta_i)}.$$
在喷泉问题中，似然是二项分布 $B(20, 9)$。使用先验 $\beta(1, 1)$。
- **步骤 4：** 决定是否接受 $\theta_{i+1}$。为此：
    - 从 $U[0, 1]$ 中抽取一个随机数 $u$
    - 如果 $u \le \alpha$，则接受 $\theta_{i+1}$。将其存储，并令 $\theta_i = \theta_{i+1}$。转到步骤 2。
    - 如果 $u > \alpha$，则拒绝 $\theta_{i+1}$。重新执行步骤 2。

- a. 编写算法代码，循环执行，比如 $10^5$ 次。然后你应该会得到一系列被接受的参数值 $\theta$。你会发现接受率大约是 72%，从而得到大约 72000 个 $\theta$ 值的序列。
- b. 绘制被接受的 $\theta$ 值序列。你应该会看到一个围绕均值（你应发现其约为 0.455）集中的 1D 随机游走。这被称为 *轨迹图*。
- c. 从随机游走序列生成一个直方图。这就是后验分布。你应该会得到一个与下图类似的图形（你的数据可能略有不同）。注意所得后验与图 8.19 顶部图形的相似性。

注意：一种从提议分布中采样参数值 $\theta$ 并根据概率接受/拒绝它们的算法，通常被称为 *马尔可夫链蒙特卡洛* (MCMC) 算法。如上所述的精确的接受/拒绝规则被称为 *Metropolis-Hastings* 算法，它通过执行一种特殊的随机游走来探索参数空间。MCMC 方法在贝叶斯推断中的真正优势在参数空间是多维时变得显而易见。关于 MCMC 方法和 Metropolis-Hastings 算法的详细处理，请参见 [123]。

![](img/3b19ef036102b26c72fe818c2c2f6c91_499_0.png)

图 8.24：*上图*：显示 Metropolis-Hastings 算法产生的随机游走的轨迹图。*下图*：使用随机游走数据绘制的后验概率分布。

## 15 （*聚类*）
预测如果你要求 *sklearn* 将组合数据集（如图 8.20 左侧所示）分成 3、4 或 5 个簇会发生什么。你期望每次得到相同的结果吗？
修改代码 `clustering.ipynb`，允许将数据分成 *k* 个簇，其中 *k* 是任意大于 1 的整数。代码还应报告它们的质心。
建议：选择一个不以白色显示点的颜色映射。移除 `random_state` 以查看结果是概率性的。

## 16 （*使用 k-means 聚类进行图像分割*）
图像分割是将图像分解为简单组成部分的过程。
使用 *k*-means 聚类将灰度图像 *flowers.jpg*（或你自己的图像）减少到 *k* 种色调。图 8.25 显示了 *k* = 3 时的分割图像。

![](img/3b19ef036102b26c72fe818c2c2f6c91_500_0.png)

![](img/3b19ef036102b26c72fe818c2c2f6c91_500_1.png)

图 8.25：使用 *k*-means 聚类进行图像分割。右侧的图像包含 3 种色调。

建议：

- 参见 §5.8 了解如何从文件加载图像。使用 `np.array` 将图像转换为矩阵。
- 将矩阵重塑为一个包含灰度值（*即* 0（黑色）到 255（白色）之间的整数）的 (*n* × 1) 数组 *X*。
- 使用 *sklearn* 对 *X* 执行 *k*-means 聚类（参见 `clustering.ipynb`）。注意聚类质心，它们是 *k* 个组成部分的灰度值。
- 将聚类后的数组重塑为原始形状，并使用 `imshow` 显示矩阵。

## 17 （*进一步探索 Scikit-learn*）

- a. 使用 *sklearn* 库中包含的适当玩具数据集<sup>15</sup>执行 *k*-means 聚类和 *k*NN 分类。
- b. 研究以下流行算法。
    - 聚类：i) *均值漂移* ii) *高斯混合模型*
    - 分类：i) *支持向量机 (SVM)* ii) *神经网络（多层感知机）*
    使用这些算法重新审视 (a) 部分中的聚类和分类任务。

<sup>15</sup> https://scikit-learn.org/stable/datasets/toy_dataset.html

# 附录 A：Python 入门

![](img/3b19ef036102b26c72fe818c2c2f6c91_502_0.png)

图 A.1：*吉多·范罗苏姆*（生于 1956 年），Python 的创造者。（图片来源：Michael Cavotta CC BY-NC-ND 4.0）

自荷兰计算机科学家 *吉多·范罗苏姆* 于 1989 年创立 Python 以来，Python 如今已发展成为（截至 2023 年）可以说是世界上最流行的编程语言。Python 易于学习且直观，并有强大的社区支持。因此，它非常适合几乎没有计算机背景的学习者，目前在全球各地的学校中都有教授。

## A.1 安装

如果你是 Python 的完全新手，建议采用以下安装方法。

- **Anaconda 和 JupyterLab。** 我们建议从以下地址在你的计算机上安装 *Anaconda*

    https://www.anaconda.com

    Anaconda 是一个流行的软件套件，包含多种应用程序，其中包括我们推荐与本书一起使用的 *JupyterLab*。使用 JupyterLab 的完整指南可以在以下地址找到

    https://jupyterlab.readthedocs.io

- **Pip** 是安装和更新不属于标准发行版的 Python 库的基本工具。

Pip 使用命令行。这意味着你需要打开一个 *终端*（这适用于 Windows 和 Mac）。
检查你的机器上是否已有 pip。在终端中，输入

```
pip --version
```

如果 pip 尚未安装，请按照以下地址的说明操作

https://pip.pypa.io

## A.2 学习 Python

初学者的学习资源非常丰富。以下是一些你可能觉得有用的免费初学者资源（截至 2023 年）。我选择了专注于科学计算的资源。
当然，Python 一直在发展，因此你可能想从搜索最新的资源开始。
你不需要完成整个 Python 课程就可以开始使用本书。你可以通过修改本书中给出的代码来逐步学习。

- **在线资源**
    - 芬兰的阿尔托大学制作了一门精彩的免费课程，专注于科学计算。有大量的视频和易于遵循的教程。参见：
        https://aaltoscicomp.github.io/python-for-scicomp/
    - 科学 Python 讲座（Gaël Varoquax 等）是一套全面的教程，指导初学者从 NumPy、SciPy、SymPy 等一直到机器学习。
        https://lectures.scientific-python.org
- **书籍**
    - Linge 和 Langtangen，《面向计算的编程——Python》，Springer (2020) [131]
    - Kong、Siauw 和 Bayen，《Python 编程与数值方法——工程师和科学家指南》，Academic Press (2020) [114]
    - Lin、Aizenman、Espinel、Gunnerson 和 Liu，《面向科学家和工程师的 Python 编程导论》，Cambridge University Press (2022) [130]
    - Lynch，《面向科学计算和人工智能的 Python》，CRC Press (2023) [136]

## A.3 Python 数据类型

本节总结 Python 中数据类型的关键事实。

### 基本数据类型

本书使用的基本数据类型包括：

- **整数** 例如 0, 1, -99
- **浮点数** 例如 1.0, 2/3
- **字符串** 例如 'Hello', '2'
- **布尔值** 即 True, False
- **复数** 例如 1j, 5-2j

### 复合数据类型

复合数据类型及其属性见下表 (A.1)。

| 数据类型 | 有序？ | 可变？ | 允许重复元素？ |
| :--- | :--- | :--- | :--- |
| **列表** 和 **NumPy 数组** | 有序 | 可变 | 允许重复元素 |
| **元组** | 有序 | 不可变 | 允许重复元素 |
| **集合** | 无序 | 不可变 | 不允许重复元素 |
| **字典** | 有序 | 可变 | 不允许重复元素 |

表 A.1：Python 3.9+ 中复合数据类型的属性

示例：

- **列表** 和 **数组** 在本书的大多数程序中使用。
- **元组**：ellipse.ipynb 中的 s (§3.3)。
- **集合**：birthday.ipynb 中的 uniq (§7.6)
- **字典**：planes.ipynb 中的 step (§5.3)

现在我们来讨论表 A.1 标题中的三个属性。

- **有序。** 如果一个复合数据类型的元素按照固定的、明确的顺序排列，则称其为*有序*的。这意味着可以精确定位数据类型中的第一个或第二个对象。例如，假设我们定义一个列表 L：

```
L = ['goat', 999, True]
```

那么，第一个元素 L[0] 被报告为字符串 'goat'。类似地，定义一个元组为

```
T = ('goat', 999, True)
```

那么，T[0] 被报告为字符串 'goat'。
相反，假设我们定义一个集合 S：

```
S = {'goat', 999, True}
```

那么，调用 S[0] 会引发错误。
最后，字典是有序的（自版本 3.7 起），但 Python 不对其元素（即*键*）进行索引。

- **可变。** 如果一个复合数据类型的元素在定义后可以更改，则称其为*可变*的。例如，使用上面的列表 L，命令

    L[1] = L[1] + 1

将 L 更改为 ['goat', 1000, True]。这是因为列表是可变的。然而，命令

    T[1] = T[1] + 1

会产生错误，因为 T 的元素无法更改。

- **重复元素。** 列表

    L1 = ['goat', 999, True, True]

与 L 不同（它们具有不同数量的元素）。然而，集合
S1 = {'goat', 999, True, True} 等于集合 S（你可以通过执行相等性测试 S==S1 来验证这一点）。
虽然集合会忽略重复元素，但字典会覆盖先前的重复元素。例如，如果我们定义一个包含 2 个重复键的动物类型字典：

    D = {'animal': 'goat', 'animal': 'pig', 'animal': 'bear'}

那么 D 只是一个包含一个键的字典，即 D = {'animal': 'bear'}。

### 列表与数组

| | **Python 列表** | **Numpy 数组** |
|---|---|---|
| 混合数据类型？ | 允许 | 不允许 |
| + 的含义 | 连接 | 逐元素相加 |
| * 的含义 | 重复 | 逐元素相乘 |
| 存储 | 效率较低 | 效率较高 |
| 计算速度 | 较慢 | 较快（由于向量化） |

表 A.2：比较 Python 列表和 NumPy 数组的属性。

现在我们逐行讨论表 A.2。

- **混合数据类型。** 列表可以容纳混合数据类型。例如，列表：

Lmixed = [1 , 2.3 , 4+5j]

包含一个整数、一个浮点数和一个复数。
现在让我们使用命令 A=np.array(Lmixed) 将列表转换为数组。我们现在发现数组 A 为

array([1. +0.j, 2.3+0.j, 4. +5.j])

这表明列表已被转换为单一数据类型（即复数）的数组。这是因为 NumPy 数组是*同质的*，意味着数组中的每个元素都是相同的数据类型。NumPy 会将列表中的元素转换为最能满足所有相关列表元素的数据类型。

- **+ 运算符。** 将两个 NumPy 数组逐元素相加是我们作为数学家经常需要做的事情（例如，将向量和矩阵相加）。但请注意，对于两个列表 L1 和 L2，操作 L1+L2 通过合并（也称为连接）两个列表来创建一个新列表。
在本书讨论的数学任务中，我们有时会发现自己需要将一个数字数组添加到一个数字列表中，在这种情况下，运算符 + 会像逐元素加法一样工作。
简而言之，运算符 + 的行为取决于所涉及的数据类型。用技术术语来说，这称为*运算符重载*。
运行以下代码，演示运算符 + 的重载。

```
import numpy as np
A = np.array([7, 8, 5])
X = [0, -1, 2]
L = ['goat', 999, True]
Sum1 = A + A
Sum2 = A + X
Sum3 = X + L
#Sum4 = A + L   #This line will produce an error
print('A+A =', Sum1, type(Sum1),
      '\nA+X =', Sum2, type(Sum2),
      '\nX+L =', Sum3, type(Sum3))
```

输出：

A+A = [14 16 10] <class 'numpy.ndarray'>
A+X = [7 7 7] <class 'numpy.ndarray'>
X+L = [0, -1, 2, 'goat', 999, True] <class 'list'>

- **\* 运算符。** 设 L 为一个列表，A 为一个数组。设 c 为一个常数。考虑涉及运算符 * 的以下“乘法”。由于重载，结果并不总是你可能预期的。

    1. 如果 c 是一个正整数，则 c*L 是一个由 c 个连接的列表 L 副本组成的列表。换句话说，c*L= L + L + ... + L (c 个副本)。
       如果 c 是一个负整数或零，则 c*L 是一个空列表。
       如果 c 不是整数，c*L 会产生错误。
    2. c*A 是一个数组，其元素是 A 的元素乘以 c。
    3. L*A 是一个数组，其第 i 个元素是 L 的第 i 个元素与 A 的第 i 个元素的乘积。
    4. A*A 是一个数组，其第 *i* 个元素是 A 的第 *i* 个元素的平方。这等同于 A**2。

以下代码演示了上述要点。

```
import numpy as np
L = [0, -1, 2]
A = np.array([7, 8, 5])
Prod1 = 3*L; Prod2 = 3*A
Prod3 = L*A; Prod4 = A*A
print('3*L =', Prod1, type(Prod1),
      '\n3*A =', Prod2, type(Prod2),
      '\nL*A =', Prod3, type(Prod3),
      '\nA*A =', Prod4, type(Prod4))
```

输出：

```
3*L = [0, -1, 2, 0, -1, 2, 0, -1, 2] <class 'list'>
3*A = [21 24 15] <class 'numpy.ndarray'>
L*A = [ 0 -8 10] <class 'numpy.ndarray'>
A*A = [49 64 25] <class 'numpy.ndarray'>
```

这里是另一个例子：在代码 `classification.ipynb` (§8.10) 中，我们找到以下行：

```
label = len(data0)*[0] + len(data1)*[1]
```

此行使用 `*` 运算符重复单例列表 `[0]` 和 `[1]`，并使用 `+` 运算符连接它们。

- **存储。** 广义上讲，一个大型数组比相同长度的列表占用更少的存储空间（以字节为单位）。让我们量化这个陈述。

在代码 `ratio-size.ipynb` 中，我们以两种方式存储序列

$S = (0, 1, 2, \ldots, n - 1)$ (A.1)

：作为列表和作为数组。然后我们找出存储每种表示形式需要多少字节，并计算比率

$\frac{\text{以列表形式存储 } S \text{ 所用的字节数}}{\text{以数组形式存储 } S \text{ 所用的字节数}}$

该比率在图 A.2 中绘制，序列长度 $n$ 最高为 $10^6$。我们看到，对于长序列（$n \gtrsim 10^3$），将其存储为列表可能比数组多占用多达 10% 的空间。另一方面，对于短序列（$n \lesssim 100$），没有真正的节省空间优势。

![](img/3b19ef036102b26c72fe818c2c2f6c91_508_0.png)

图 A.2：将序列 (0, 1, 2, . . . , n − 1) 存储为列表与存储为数组所需字节数的比率。对于长序列（n ≳ 10³），将其存储为列表可能比数组多占用多达 10% 的空间。此图由 ratio-size.ipynb 生成。

```python
import numpy as np
import matplotlib.pyplot as plt
from sys import getsizeof

# Sequence lengths (up to 10^6)
# For storing list sizes...
# and array sizes
N = np.round(np.logspace(1,6,1000))
sizeL = []
sizeA = []

# For the sequence (0, 1, 2, ..., n-1)
# Create the corresponding list...
# and the corresponding array
# Store their sizes
for n in N:
    L = [x for x in range(int(n))]
    A = np.arange(n)
    sizeL.append(getsizeof(L))
    sizeA.append(getsizeof(A))

# Size ratio
ratio = np.array(sizeL)/np.array(sizeA)

plt.semilogx(N, ratio, 'b')
plt.xlabel('Length')
plt.ylabel('Ratio of sizes (List:Array)')
plt.xlim(10, max(N))
plt.grid('on')
plt.show()
```

• **计算速度。** 广义上说，使用数组的计算比使用列表的计算更快。这是因为许多数组操作可以*向量化*，这意味着操作由 CPU 并行执行。这比，比如说，使用 *for* 循环逐个处理列表中的每个元素要快得多。让我们量化一下这种速度提升。

在代码 `ratio-time.ipynb` 中，我们测量了将序列 $S$（公式 A.1）的列表和数组表示中的每个元素加一所需的时间。使用列表 L 时，我们计时执行列表推导式

```
[l+1 for l in L]
```

需要多长时间。

相比之下，使用数组 A 时，操作 $A + 1$ 是向量化的，其中 1 被 NumPy 理解为与 $A$ 大小相同的数组 $(1, 1, \dots, 1)$（这种形状匹配称为*广播*¹）。

图 A.3 显示了列表和数组计算运行时间的比率。我们看到列表计算通常更慢。在我的计算机上，最坏的情况发生在序列长度 $\approx 3 \times 10^4$ 时，此时列表计算比数组计算慢多达 70 倍。

你的图表会略有不同，具体取决于你的硬件和 Python 发行版。但你的图表应该支持基于列表的计算通常比使用数组的计算更慢这一结论。

![](img/3b19ef036102b26c72fe818c2c2f6c91_509_0.png)

图 A.3：使用列表与使用数组将 1 加到序列 $(0, 1, 2, \dots, n-1)$ 所需运行时间的比率。在最坏情况下（当 $n \approx 3 \times 10^4$ 时），列表计算比数组计算慢约 70 倍。此图由 `ratio-time.ipynb` 生成。你的图表会略有不同。

> ¹ https://numpy.org/doc/stable/user/basics.broadcasting.html

```
ratio-time.ipynb (用于绘制图 A.3)

import numpy as np
import matplotlib.pyplot as plt
from time import perf_counter as timer

N = np.around(np.logspace(1,6,1000))
timeL = []
timeA = []

for n in N:
    L = [x for x in range(int(n))]
    A = np.arange(n)

    tic = timer()
    [l+1 for l in L]
    toc = timer()
    timeL.append(toc-tic)

    tic = timer()
    A+1
    toc = timer()
    timeA.append(toc-tic)

ratio = np.array(timeL)/np.array(timeA)

plt.semilogx(N, ratio, 'r')
plt.xlabel('Length')
plt.ylabel('Ratio of runtimes (List:Array)')
plt.xlim(10, max(N))
plt.grid('on')
plt.show()
```

## A.4 随想

### 免费的可视化工具

在本书中，我们使用了 *Matplotlib*、*Pandas*、*Plotly* 和 *Seaborn* 在 Python 中创建可视化。以下是一些其他有用（且免费）的可视化工具。

- **可视化曲线和曲面。** Desmos$^2$ 是一个强大的可视化工具，用于绘制曲线和探索二维几何。其最佳功能之一是能即时且直观地为你创建滑块。对于三维几何，*math3d*$^3$ 提供了一个易于使用的、类似 Desmos 的界面，用于创建三维曲面和向量场。*GeoGebra*$^4$ 提供了高级功能，是我创建如图 3.9 所示的精美三维图形的首选应用。

$^2$ https://www.desmos.com
$^3$ https://www.math3d.org
$^4$ https://www.geogebra.org

- **数据可视化。** *R* 是统计学界使用的一种强大的编程语言。*R* 库 *htmlwidgets*<sup>5</sup> 使得即使只具备基本的 *R* 知识，也能轻松创建交互式数据可视化。

### 并行化

我们遇到过可以并行完成的任务，*例如*执行多个蒙特卡洛模拟、求解具有不同初始条件的常微分方程以及机器学习任务。你的计算机很可能包含多个计算核心，我们可以通过手动将任务分配到多个核心来加速代码。要查看你的计算机有多少个计算核心，请运行以下代码行：

```
import multiprocessing
multiprocessing.cpu_count()
```

如果你以前没有尝试过并行编程，一个好的起点是 *multiprocessing* 模块的文档<sup>6</sup>。

### Python 的陷阱和怪癖

总的来说，Python 对初学者来说很容易上手。但也有一些陷阱可能会绊倒许多初学者。
我们已经提到过，使用列表时，+ 和 * 运算符实际上不是加法和乘法。
以下是 Python 学习者应该注意的更多陷阱和一些怪癖。

1.  **最后一个元素。** 初学者最常见的错误之一是忘记 *range* 和 *np.arange* 不包括最后一个元素，但 *np.linspace* 包括。这也适用于数组和列表的切片。例如，*A[-1]* 是数组 *A* 的最后一个元素，但 *A[0:-1]* 是*排除*最后一个元素的数组 *A*。
2.  **转置一维数组。** 有时你可能想转置一个一维数组（*例如*将行向量变成列向量）。例如：

```
u = np.array([0,1,2])
v = u.T
```

然而，你会发现 *v* 仍然精确地等于 *u*。转置一维数组时什么也不会发生！
如果你确实需要显式转置，尝试添加另一对括号并转置 *v=np.array([[0,1,2]])*。在实践中，通常可以完全避免这种转置。
3.  **修改复制的列表/数组** 可能是危险的。考虑以下代码行：

```
A = [1,1,1]
B = A
B[0] = 9
```

显然 B=[9,1,1]。但你可能会惊讶地发现 A 也是 [9,1,1]！原始列表可能被无意中修改了。
要在修改 B 的同时保留原始列表，请使用 B=A.copy() 而不是 B=A。
或者，如果使用数组，请使用 B=np.copy(A)。
此警告适用于 Python 中所有可变对象。简而言之，复制可变对象时要小心⁷。
4.  **迭代器只能使用一次。** 你认为运行这段代码会看到什么？

```
A = [1,2]
B = [5,9]
Z = zip(A,B)
for i,j in Z:
    print(i,j)
for i,j in Z:
    print('Can you see this?')
```

你会发现字符串 'Can you see this?' 永远不会被打印，因为 zip 是一个*迭代器*，每个迭代器只能使用一次。当进行到第二个 for 循环时，Z 现在是空的。
为了避免这个陷阱，我们应该将 for 循环中的每个 Z 替换为 zip(A,B)。
5.  **可变默认参数。** 可能是所有 Python 陷阱中最臭名昭著的一个，体现在以下函数中

```
def F(x=[]):
    x.append(9)
    return x
print(F(), F())
```

函数 F 接受一个参数 x，如果未提供，则默认设置为空列表。因此，调用 F() 得到 [9]。所以我们可能期望代码的输出是 [9], [9]。然而，你可能会惊讶地看到输出

[9, 9] [9, 9]

请参阅此讨论帖⁸以获取解释。通常推荐的解决方法是在参数中使用（不可变的）关键字 x=None。

```
def F(x=None):
    if x==None:
        x=[]
    x.append(9)
    return x
```

## 结语

数学和编程对我来说都是终身的追求。主要区别在于，虽然数学是一个永远不会改变的普遍真理体系，但编程却在不断变化。即使在撰写本书的近两年时间里，Python 也在不断演进，以前能用的东西现在会产生警告或错误。

这自然意味着本书的保质期不会无限长，但至少我希望我已经展示了数学和编程如何能够协同工作（在非牵强的意义上）。我希望本书中展示的技术能给读者带来足够的启发，让他们自己更深入地探索数学。我期待在未来的更新中分享更多关于使用 Python 探索大学数学的想法。

# 参考文献

1.  Agarwal, R.P., Hodis, S., O'Regan, D.: 500 examples and problems of applied differential equations. Springer, Cham (2019)
2.  Aggarwal, C.: Linear algebra and optimization for machine learning. Springer, Cham (2020)
3.  Ahlfors, L.V.: Complex analysis, third edn. McGraw-Hill, New York (1979)
4.  Aigner, M., Ziegler, G.M.: Proofs from THE BOOK, 6th edn. Springer, Berlin (2018)
5.  Alcock, L.: How to think about abstract algebra. Oxford University Press, Oxford (2021)
6.  Alligood, K.T., Sauer, T.D., Yorke, J.A.: Chaos: an introduction to dynamical systems. Springer, New York (1997)
7.  Altmann, S.L.: Hamilton, rodrigues, and the quaternion scandal. Mathematics Magazine 62(5), 291 (1989)
8.  Anderson, D.F., Seppäläinen, T., Valkó, B.: Introduction to Probability. Cambridge University Press, Cambridge (2017)
9.  Andreescu, T., Andrica, D.: Complex numbers from A to –Z, 2nd edn. Birkhäuser, New York (2014)
10. Apostol, T.M.: Mathematical analysis, 2nd edn. Addison-Wesley, London (1974)
11. Apostol, T.M.: Introduction to analytic number theory. Springer, New York (2010)
12. Armstrong, M.A.: Groups and Symmetry. Springer, New York (1988)
13. Atkinson, K.E., Han, W., Stewart, D.: Numerical solution of ordinary differential equations. Wiley, New Jersey (2009)
14. Axler, S.: Linear algebra done right, 3rd edn. Springer (2015)
15. Ayoub, R.: Euler and the zeta function. The American Mathematical Monthly 81(10), 1067 (1974)
16. Bak, J., Newman, D.J.: Complex analysis, 3rd edn. Springer, New York (2010)
17. Baker, G.L., Blackburn, J.A.: The pendulum : a case study in physics. Oxford University Press, Oxford (2006)
18. Bannink, T., Buhrman, H.: Quantum Pascal's Triangle and Sierpinski's carpet. arXiv e-prints arXiv:1708.07429 (2017)
19. Barnard, T., Neill, H.: Discovering group theory: a transition to advanced mathematics. CRC Press, Boca Raton (2017)
20. Bartle, R.G., R., S.D.: Introduction to Real Analysis, 4th edn. Wiley, New Jersey (2011)
21. Bas, E.: Basics of probability and stochastic processes. Springer, Cham (2019)
22. Bays, C., Hudson, R.H.: A new bound for the smallest x with π(x) > li(x). Mathematics of Computation 69(231), 1285 (1999)
23. Beléndez, A., Pascual, C., Méndez, D.I., Beléndez, T., Neipp, C.: Exact solution for the nonlinear pendulum. Revista Brasileira de Ensino de Física 29(4), 645 (2007)
24. Beltrametti, M.C., Carletti, E., Gallarati, D., Bragadin, G.M.: Lectures on curves, surfaces and projective varieties. European Mathematical Society, Zürich (2009)
25. Berndt, B.C., Robert, A.R.: Ramanujan: Letters and Commentary. American Mathematical Society, Providence (1995)
26. Birkhoff, G., Mac Lane, S.: A survey of modern algebra. Macmillan, New York (1941)
27. Birkhoff, G., Mac Lane, S.: A survey of modern algebra, 4th edn. Macmillan, London; New York; (1977)
28. Boas, M.L.: Mathematical Methods in the Physical Sciences, 3rd edn. Wiley (2005)
29. Bork, A.M.: “vectors versus quaternions”—the letters in nature. American Journal of Physics 34(3), 202 (1966)
30. Borwein, J.M., Bradley, D.M., Crandall, R.E.: Computational strategies for the riemann zeta function. Journal of Computational and Applied Mathematics 121(1), 247 (2000)

# 参考文献

31. Bower, O.K.: 关于几何概率中两个问题的注记。《美国数学月刊》**41**(8), 506 (1934)
32. Brauer, F., Castillo-Chavez, C., Feng, Z.: 流行病学中的数学模型。Springer, New York (2019)
33. Bronson, R., Costa, G.B.: Schaum's微分方程纲要，第5版。McGraw Hill (2021)
34. Brunton, S.L., Kutz, J.N.: 数据驱动的科学与工程：机器学习、动力系统与控制，第2版。Cambridge University Press, Cambridge (2022)
35. Burton, D.M.: 初等数论，第7版。McGraw Hill, New York (2011)
36. Butcher, J.C.: 常微分方程的数值方法，第3版。Wiley, Chichester (2016)
37. do Carmo, M.P.: 曲线与曲面的微分几何。Prentice Hall (1976)
38. Carter, N.C.: 可视化群论。Mathematical Association of America, Washington, D.C. (2009)
39. Chao, K.F., Plymen, R.: 关于最小满足 $\pi(x) > \text{li}(x)$ 的 $x$ 的一个新界 (2005)。URL https://arxiv.org/abs/math/0509312
40. Cheney, W., Kincaid, D.: 数值数学与计算，第7版。Cengage (2012)
41. Chihara, T.S.: 正交多项式导论。Dover, New York (2011)
42. Choquet-Bruhat, Y., de Witt-Morette, C., Dillard-Bleick, M.: 分析、流形与物理。North Holland, Amsterdam (1982)
43. Chung, K.L., AitSahlia, F.: 初等概率论：含随机过程及数学金融导论，第4版。Springer, New York (2003)
44. Clarke, R.D.: 泊松分布的一个应用。《精算师学会杂志》**72**(3), 481 (1946)
45. Collins, P.J.: 微分方程与积分方程。Oxford University Press, Oxford (2006)
46. Comninos, P.: 计算机图形学的数学与计算机编程技术。Springer, London (2006)
47. Conrey, J.B.: 黎曼猜想。《美国数学会通告》**50**(3), 341 (2003)
48. Cramér, H.: 关于连续素数之差的量级。《算术学报》**2**(1), 23 (1936)
49. Crandall, R., Pomerance, C.: 素数：计算视角，第2版。Springer, New York (2005)
50. Crowe, M.J.: 向量分析史：向量体系思想的演变。University of Notre Dame Press, London; Notre Dame (Illinois) (1967)
51. Crowe, W.D., Hasson, R., Rippon, P.J., Strain-Clark, P.E.D.: 关于Mandelbar集的结构。《非线性》**2**(4), 541 (1989)
52. DeGroot, M.H., Schervish, M.J.: 概率与统计，第4版。Pearson Education, London (2012)
53. Deisenroth, M.P., Faisal, A.A., Ong, C.S.: 机器学习数学。Cambridge University Press, Cambridge (2020)
54. Dolotin, V., Morozov, A.: 通用Mandelbrot集：故事的开端。World Scientific, Singapore (2006)
55. Douady, A., Hubbard, J.H.: 复多项式的动力学研究。《奥赛数学出版物》**84** (1984)
56. Dougherty, C.: 计量经济学导论，第五版。Oxford University Press, Oxford (2016)
57. Dudley, U.: 初等数论，第2版。W. H. Freeman, San Francisco (1978)
58. Elaydi, S.: 差分方程导论，第3版。Springer, New York (2005)
59. Evans, G., Blackledge, J., Yardley, P.: 偏微分方程的数值方法。Springer-Verlag, London (2000)
60. Farlow, S.J.: 面向科学家和工程师的偏微分方程。Dover, New York (1982)
61. Feigelson, E.D., Babu, G.J.: 现代天文学统计方法：含R应用。Cambridge University Press, Cambridge (2012)
62. Feller, W.: 概率论及其应用导论，卷I，第3版。Wiley, London (1968)
63. Fine, B., Rosenberger, G.: 数论：通过素数密度导论，第2版。Birkhäuser, Cham (2016)
64. Fischer, H.: 中心极限定理史。Springer, New York (2011)
65. Folland, G.B.: 傅里叶分析及其应用。American Mathematical Society, Providence (2009)
66. Forbes, C.S., Evans, M.: 统计分布，第4版。Wiley-Blackwell, Oxford (2010)
67. Fortney, J.P.: 微分形式与流形上微积分的可视化导论。Birkhäuser, Cham (2018)
68. Fraleigh, J.B., Brand, N.E.: 抽象代数第一课，第8版。Pearson (2020)
69. Friedman, N., Cai, L., Xie, X.S.: 将随机动力学与种群分布联系起来：基因表达的分析框架。《物理评论快报》**97**, 168302 (2006)
70. Gallian, J.A.: 当代抽象代数，第10版。Chapman and Hall /CRC, Boca Raton (2020)
71. Gardner, M.: 数学游戏。《科学美国人》**231**(4), 120 (1974)
72. Gelbaum, B.R., Olmsted, J.M.H.: 分析中的反例。Dover, New York (1964)
73. Gerver, J.: 黎曼函数在π的某些有理倍数处的可微性。《美国国家科学院院刊》**62**(3), 668–670 (1969)。URL http://www.jstor.org/stable/59156
74. Gezerlis, A.: 使用Python的物理学数值方法。Cambridge University Press, Cambridge (2020)
75. Glendinning, P.: 稳定性、不稳定性与混沌：非线性微分方程理论导论。Cambridge University Press, Cambridge (1994)
76. Goldstein, H., Poole, C., Safko, J.: 经典力学，第3版。Addison Wesley, San Francisco (2002)
77. Gorroochurn, P.: 经典概率问题。John Wiley, Hoboken (2012)
78. Gradshteyn, I.S., Ryzhik, I.M.: 积分、级数与乘积表，第8版。Academic Press, Amsterdam (2014)
79. Granville, A.: Zaphod Beeblebrox的大脑与帕斯卡三角的第五十九行。《美国数学月刊》**99**(4), 318 (1992)
80. Granville, A., Martin, G.: 素数竞赛。《美国数学月刊》**113**(1), 1 (2006)
81. Gray, J.: 抽象代数史。Springer, Cham (2018)
82. Grieser, D.: 探索数学。Springer, Cham (2018)
83. Griffiths, D.J.: 电动力学导论，第4版。Cambridge University Press, Cambridge (2017)
84. Griffiths, D.J., Schroeter, D.F.: 量子力学导论，第3版。Cambridge University Press, Cambridge (2018)
85. Griffiths, M., Brown, C., Penrose, J.: 通过抛硬币场景从帕斯卡到斐波那契。《学校数学》**43**(2), 25–27 (2014)
86. Grimmett, G., Stirzaker, D.: 一千道概率练习题，第3版。Oxford University Press, Oxford (2020)
87. Hall, L., Wagon, S.: 道路与轮子。《数学杂志》**65**(5), 283–301 (1992)
88. Hamill, P.: 拉格朗日与哈密顿量学生指南。Cambridge University Press, Cambridge (2014)
89. Hanley, J.A., Bhatnagar, S.: “泊松”分布：历史、重现与改编。《美国统计学家》**76**(4), 363 (2022)
90. Hansen, J., Sato, M.: 区域气候变化与国家责任。《环境研究快报》**11**(3), 034009 (2016)
91. Hart, M.: 分析指南，第2版。Palgrave, Basingstoke (2001)
92. Haslwanter, T.: 使用Python的统计学导论：含生命科学应用。Springer, Switzerland (2016)
93. Hass, J., Heil, C., Weir, M.: 托马斯微积分，第14版。Pearson (2019)
94. Herman, R.L.: 傅里叶分析导论。Chapman and Hall /CRC, New York (2016)
95. Hiary, G.A.: 计算黎曼ζ函数的快速方法 (2007)。URL https://arxiv.org/abs/0711.5005
96. Hirsch, M.W., Smale, S., Devaney, R.L.: 微分方程、动力系统与混沌导论，第3版。Academic Press, Amsterdam (2013)
97. Howell, K.B.: 常微分方程：基础导论，第2版。Chapman and Hall /CRC, Abingdon (2020)
98. Jarnicki, M., Pflug, P.: 连续无处可微函数：分析中的怪物。Springer, Cham (2015)
99. Jaynes, E.T.: 适定问题。《物理学基础》**3**(4), 477 (1973)
100. Johansson, R.: 数值Python。Apress, Berkeley (2019)
101. Johnson, P.B.: 砖块斜塔。《美国物理杂志》**23**(4), 240 (1955)
102. Johnston, D.: 随机数生成器——原理与实践。De Gruyter Press, Berlin (2018)
103. Johnston, N.: 高级线性与矩阵代数。Springer, Cham (2021)
104. Johnston, N.: 线性与矩阵代数导论。Springer, Cham (2021)
105. Jones, G.A., Jones, J.M.: 初等数论。Springer, London (1998)
106. Jones, H.F.: 群、表示与物理，第2版。Taylor & Francis, New York (1988)
107. Kajiya, J.T.: 渲染方程。SIGGRAPH Comput. Graph. **20**(4), 143–150 (1986)

# 参考文献

108. Katz, V.J.: 斯托克斯定理的历史。《数学杂志》**52**(3), 146 (1979)
109. Kay, S.M.: 使用MATLAB的直观概率与随机过程。Springer, New York (2006)
110. Kenett, R., Zacks, S., Gedeck, P.: 现代统计学：基于计算机的Python方法。Birkhäuser, Cham (2022)
111. Kettle, S.F.A.: 对称性与结构：面向化学家的可读群论，第3版。John Wiley, Chichester (2007)
112. Kibble, T.W.B., Berkshire, F.H.: 经典力学，第5版。Imperial College Press, London (2004)
113. Kifowit, S.J., Stamps, T.A.: 调和级数再次发散。《美国数学教师委员会评论》**27**(2), 31–43 (2006)
114. Kong, Q., Siauw, T., Bayen, A.: Python编程与数值方法——工程师与科学家指南。Academic Press (2020)
115. Kortemeyer, J.: 复数：一年级学生导论。Springer, Wiesbaden (2021)
116. Kosinski, A.A.: 克拉默法则应归功于克拉默。《数学杂志》**74**(4), 310–312 (2001)
117. Kubat, M.: 机器学习导论，第三版。Springer, Cham (2021)
118. Kucharski, A.: 数学的美丽怪物；一个破坏性想法如何为现代数学铺平道路。《鹦鹉螺》Q(11) (2014)
119. Kuczmarski, F.: 道路与车轮，旋轮线与摆线。《美国数学月刊》**118**(6), 479–496 (2011)
120. Kuhl, E.: 计算流行病学：COVID-19的数据驱动建模。Springer, Cham (2021)
121. Lagarias, J.C.: 欧拉常数：欧拉的工作与现代发展。《美国数学学会通报》**50**(4), 527–628 (2013)
122. Lam, L.Y.: 《九章算术》概述。《精确科学史档案》**47**(1), 1 (1994)
123. Lambert, B.: 贝叶斯统计学生指南。SAGE Publications, London (2018)
124. Langtangen, H.P., Linge, S.: 偏微分方程的有限差分计算。Springer, Cham (2017). URL https://link.springer.com/book/10.1007/978-3-319-55456-3
125. Lay, D.C., Lay, S.R., McDonald, J.: 线性代数及其应用，第5版。Pearson, Boston (2016)
126. Lemmermeyer, F.: 互反律。Springer, Berlin (2000)
127. Lengyel, E.: 3D游戏编程与计算机图形学数学。Cengage (2011)
128. Leon, S.J., Björck, A., Gander, W.: 格拉姆-施密特正交化：百年历程与更多。《数值线性代数及其应用》**20**(3), 492 (2013)
129. Li, T.Y., Yorke, J.A.: 周期三意味着混沌。《美国数学月刊》**82**(10), 985 (1975)
130. Lin, J.W., Aizenman, H., Espinel, E.M.C., Gunnerson, K.N., Liu, J.: 面向科学家与工程师的Python编程导论。Cambridge University Press, Cambridge (2022)
131. Linge, S., Langtangen, H.P.: 计算编程——Python，第2版。Springer (2020)
132. Liu, Y.: Python数值分析第一学期 (2020). URL http://digital.auraria.edu/IR00000195/00001
133. Lorenz, E.N.: 确定性非周期流。《大气科学杂志》**20**(2), 130 (1963)
134. Lyche, T.: 数值线性代数与矩阵分解。Springer, Cham (2020)
135. Lynch, S.: 使用Python的应用动力系统。Birkhäuser, Cham (2018)
136. Lynch, S.: 面向科学计算与人工智能的Python。CRC Press (2023)
137. MacTutor数学史档案：URL https://mathshistory.st-andrews.ac.uk/
138. MacTutor数学史档案：URL https://mathshistory.st-andrews.ac.uk/Curves/Cycloid/
139. Matsura, K.: 使用Stan、R和Python的贝叶斯统计建模。Springer, Singapore (2022)
140. May, R.M.: 具有非常复杂动力学的简单数学模型。《自然》**261**(5560), 459 (1976)
141. Mazo, R.M.: 布朗运动：涨落、动力学与应用，第112卷。Clarendon Press, Oxford (2002)
142. Mazur, B., Stein, W.A.: 素数与黎曼猜想。Cambridge University Press, Cambridge (2016)
143. McCluskey, A., B., M.: 本科分析。Oxford University Press, Oxford (2018)
144. McMullen, C.T.: 曼德博集合是普适的。载于《曼德博集合：主题与变奏》，第1页。Cambridge University Press, Cambridge (2007)
145. Michelitsch, M., Rössler, O.E.: “燃烧的船”及其准朱利亚集。《计算机与图形学》**16**(4), 435 (1992)
146. Michon, G.P.: 椭球体表面积 (2004). URL http://www.numericana.com/answer/ellipsoid.htm
147. Mickens, R.E.: 差分方程：理论、应用与高级主题，第3版。Chapman and Hall /CRC (2015)
148. Misner, C.W., Thorne, K.S., A., W.J.: 引力。W. H. Freeman, San Francisco (1973)
149. Mullen, G.L., Sellers, J.A.: 抽象代数：温和导论。Chapman and Hall /CRC, Boca Raton (2017)
150. Muller, N., Magaia, L., Herbst, B.M.: 奇异值分解、特征脸与三维重建。《SIAM评论》**46**(3), 518 (2004)
151. Nahin, P.J.: 决斗的傻瓜与其他概率谜题。Princeton University Press, Princeton (2012)
152. Nahin, P.J.: 数字骰子：实际概率问题的计算解法。Princeton University Press, New Jersey (2013)
153. Nahin, P.J.: 有趣的积分内部。Springer-Verlag, New York (2015)
154. Needham, T.: 可视复分析。Clarendon, Oxford (1997)
155. Nickerson, R.: 彭尼赌局：抛硬币中的反直觉概率。《UMAP杂志》**27**(4), 503 (2007)
156. Paolella, M.S.: 基础概率：计算方法。John Wiley, Chichester, England (2006)
157. Patarroyo, K.Y.: 关于埃尔米特多项式的题外话 (2019). URL [https://arxiv.org/abs/1901.01648](https://arxiv.org/abs/1901.01648)
158. Paul, W., Baschnagel, J.: 随机过程：从物理到金融，第2版。Springer, New York (2013)
159. Pearl, J., Glymour, M., Jewell N, P.: 统计学中的因果推断：入门。John Wiley and Sons, Newark (2016)
160. Peck, R., Short, T.: 统计学：从数据中学习，第2版。Cengage, Australia (2019)
161. Pedersen, S.: 从微积分到分析。Springer, Cham (2015)
162. Peitgen, H.O., Jürgens, H., Saupe, D.: 混沌与分形：科学新前沿，第2版。Springer (2004)
163. Petrov, V.V.: 概率论极限定理：独立随机变量序列。Clarendon, Oxford (1995)
164. Pharr, M., Humphreys, G.: 基于物理的渲染：从理论到实现，第2版。Morgan Kaufmann, San Francisco (2010)
165. Piessens, R., Doncker-Kapenga, E., Überhuber, C., Kahaner, D.: QUADPACK：自动积分子程序包。Springer-Verlag, Berlin (1983)
166. Platt, D., Trudgian, T.: 黎曼猜想在3 · 10^12以内成立。《伦敦数学学会通报》**53**(3), 792 (2021)
167. Pollack, P., Roy A.S.: 迈入解析数论：基于问题的导论。Springer, Cham (2021)
168. Polyamin, A.D., Zaitsev V.F.: 常微分方程手册，第3版。Chapman and Hall /CRC, New York (2017)
169. Posamentier, A.S., Lehmann, I.: （奇妙的）斐波那契数。Prometheus Books, New York (2007)
170. Press, W.H., Teukolsky, S.A., Vetterling, W.T., Flannery, B.P.: 数值食谱：科学计算的艺术，第3版。Cambridge University Press, Cambridge (2007)
171. Pressley, A.N.: 初等微分几何。Springer-Verlag, London (2010)
172. Priestley, H.A.: 复分析导论，第二版。Oxford University Press, Oxford (2005)
173. Reid, M.: 本科代数几何。Cambridge University Press, Cambridge (1988)
174. Riley, K.F., Hobson, M.P., Bence, S.J.: 物理与工程数学方法，第3版。Cambridge University Press (2006)
175. Robinson, J.C.: 常微分方程导论。Cambridge University Press, Cambridge (2004)
176. Rosenhouse, J.: 蒙提霍尔问题。Oxford University Press, Oxford (2009)
177. Roser, M., Appel, C., Ritchie, H.: 人类身高。《我们的数据世界》(2013). URL [https://ourworldindata.org/human-height](https://ourworldindata.org/human-height)
178. Ross, S.M.: 随机过程，第2版。Wiley, Chichester (1996)
179. Ross, S.M.: 概率论第一课程，第10版。Pearson, Harlow (2020)
180. Salinelli, E., Tomarelli, F.: 离散动力模型，第76卷。Springer, Wien (2014)
181. Salsburg, D.: 品茶的女士：统计学如何在二十世纪革新科学。Holt Paperbacks (2002)
182. Sauer, T.: 数值分析，第2版。Pearson, Boston (2012)
183. Selvin, S.: 致编辑的信。《美国统计学家》**29**(1), 67 (1975)

# 参考文献

184. Serway, R.A., Jewett, J.W.: 科学家与工程师的物理学，第10版。Cengage (2011)
185. Shafarevich, I.R.: 基础代数几何 I，第3版。Springer, Berlin (2013)
186. Shah, C.: 机器学习实践入门。Cambridge University Press (2022)
187. Shinbrot, T., Grebogi, C., Wisdom, J., Yorke, J.: 双摆中的混沌。American Journal of Physics 60(6), 491–499 (1992)
188. Skegvolv, E., Lindqvist, B.H.: 将心脏骤停的发生建模为泊松过程。Annals of emergency medicine 33(4), 409 (1999)
189. Spivak, M.: 微积分，第3版。Cambridge University Press, Cambridge (2006)
190. Stein, E.M.: 傅里叶分析：导论。Princeton University Press, Princeton (2003)
191. Stewart, I., Tall, D.: 复分析：平面漫游指南，第二版。Cambridge University Press, Cambridge (2018)
192. Stewart, J., Watson, S., Clegg, D.: 多变量微积分，第9版。Cengage (2020)
193. Stinerock, R.: R语言统计：初学者指南。SAGE Publishing, 1 (2018)
194. Strang, G.: 线性代数导论，第5版。Wellesley-Cambridge Press (2016)
195. Strang, G.: 线性代数与数据学习。Wellesley-Cambridge Press (2019)
196. Strauss, W.A.: 偏微分方程：导论，第2版。Wiley, New Jersey (2008)
197. Strogatz, S.H.: 非线性动力学与混沌，及其在物理学、生物学、化学和工程中的应用，第2版。Westview Press (2015)
198. Sutton, E.C.: 观测天文学：技术与仪器。Cambridge University Press (2011)
199. Sýkora, S.: 椭圆周长与完全椭圆积分的近似 (2005)。URL http://dx.doi.org/10.3247/SL1Math05.004
200. Tall, D.: 处处连续但处处不可微的 blancmange 函数。The Mathematical Gazette 66(435), 11–22 (1982)
201. Tapp, K.: 曲线与曲面的微分几何。Springer (2016)
202. Thim, J.: 连续处处不可微函数。硕士论文，Luleå University of Technology (2003)
203. Tong, Y.L.: 多元正态分布。Springer New York, New York (1990)
204. Tversky, A., Kahneman, D.: 不确定性下的判断：启发式与偏差。Science 185(4157), 1124 (1974)
205. Unpingco, J.: 概率、统计与机器学习的Python，第2版。Springer International Publishing, Cham (2019)
206. Vince, J.: 计算机图形学中的四元数，第2版。Springer, London (2021)
207. Vince, J.: 计算机图形学数学，第6版。Springer, London (2022)
208. Vălean, C.I.: （几乎）不可能的积分、求和与级数。Springer, Cham (2019)
209. Watson, G.N.: 三个三重积分。The Quarterly Journal of Mathematics os-10(1), 266 (1939)
210. Wikimedia: URL https://commons.wikimedia.org/wiki/File:Blaise_Pascal_Versailles.JPG
211. Wikimedia: URL https://en.wikipedia.org/wiki/Jia_Xian#/media/File:Yanghui_triangle.gif
212. Wikimedia: URL https://en.wikipedia.org/wiki/Florence_Nightingale#/media/File:Florence_Nightingale_(H_Hering_NPG_x82368).jpg
213. Wikimedia / Mario Biondi: URL https://commons.wikimedia.org/wiki/File:Al_Khwarizmi%27s_Monument_in_Khiva.png
214. Wikimedia: URL https://en.wikipedia.org/wiki/Seki_Takakazu
215. Wilcox, A.J.: 论出生体重的重要性——及其不重要性。International Journal of Epidemiology 30(6), 1233 (2001)
216. Witte, R.S., Witte, J.S.: 统计学，第4版。Wiley, Hoboken (2021)
217. Wolfram, S.: 元胞自动机的统计力学。Rev. Mod. Phys. 55, 601 (1983)
218. Wolfram, S.: 二项式系数的几何。The American Mathematical Monthly 91(9), 566 (1984)
219. Yesilyurt, B.: 包含N个质点的摆的运动方程表述。arXiv e-prints arXiv:1910.12610
220. Young, H.D., Freedman, R.A.: 大学物理学（含现代物理），第15版。Pearson (2020)
221. Yuan, Y.: 九章算术与线性方程组的高斯算法。Documenta Mathematica (Extra volume: optimization stories) p. 9 (2012)

# 索引

## A

- 代数 283
- Anaconda 489
- 分析
    - 复分析 342
    - 实分析 5
- 动画 (Matplotlib) 150
- 安斯库姆四重奏 449
- 阿佩里常数 ζ(3) 338
- arange (语法) 6
- 弧长 104
- 阿基米德性质 31
- 反正弦定律（随机游走） 483
- 数组 (NumPy) 6
    - 推广 408
- 二分法 34
- blancmange 函数 88
- 广播 (Python 概念) 496
- 蒲丰投针问题 401
- 蒲丰面条问题 404
- 贝祖恒等式 320

## B

- 贝叶斯定理 381
- 贝叶斯统计
    - 共轭先验 484
    - 可信区间 465
    - 证据 464
    - 推断 463
    - 似然 464
    - 后验 464
    - 先验 464
    - 与频率统计的对比 468
- 伯努利数 338
- 伯努利试验 369
- 贝特朗悖论 413
- 分岔 179
- 大O表示法 58
- 比内公式 22
- 二项式系数 364
- 生日问题 377

## C

- 心脏线 187
- 地图投影 122
- 卡塔兰常数 396
- 凯莱定理 310
- 凯莱-哈密顿定理 248, 279
- 上取整 13
- 元胞自动机 368
- 中心极限定理 424
    - 推广 427
- 混沌 167, 172
- 中国剩余定理 323
- 环量 135
- 分类 471
    - k近邻算法 473
- 聚类 471
    - k均值算法 471
- 决定系数 R² 448, 482
- 抛硬币（模拟技术） 369
- 组合 356
- 逗号 (Python 运算符) 29
- 比较判别法 16
- 完备性公理 32
- 置信区间 432
- 圆锥曲线 118
- 连续性（ε-δ 定义） 23
- 压缩序列 22
- 相关系数 r 448, 482
- 反例 44
- 赠券收集者问题 379, 409
- 协方差 405, 482
- 克拉默法则 233
- 维数灾难 398
- 曲率 108
    - 有符号曲率 109
- 摆线 101
- 柱坐标 98

## D

- 达朗贝尔算子 □ 200
- 数据类型 (Python) 491
- 棣莫弗-拉普拉斯定理 388
- 自由度（统计学） 430, 480
- 可微性 36
- 微分 36
    - 向后差分 55
    - 五点模板 87
    - 向前差分 37, 55
    - 幂级数的微分 62
    - 中心差分 55
- 方向导数 126
- 狄利克雷η函数 340
- 分布（概率）
    - χ 459
    - χ² 438
    - 反正弦分布 425
    - 贝茨分布 425
    - 伯努利分布 369
    - 贝塔分布 465, 484
    - 二项分布 370
    - 二元（联合）分布 402
    - 二元正态分布 451, 482
    - 柯西分布 427
    - 指数分布 393
    - 伽马分布 442
    - 马尔钦科-帕斯图尔分布 280
    - 边际分布 456
    - 正态（高斯）分布 387
    - 泊松分布 391, 410
    - 学生t分布 429
    - 三角分布 425
    - 均匀分布 361
- 散度（散度算子 ∇·） 130
- 散度定理 129
- 除环 315
- 道迪兔子 211

## E

- 离心率 106
- 特征值与特征向量 243
    - 重数（特征值的） 247
- 椭球 117
    - 表面积 122
- 椭圆积分 106
- 令箭荷花 262
- 误差函数 (erf) 89
- 欧几里得果园 50
- 欧几里得算法 318
- 欧拉判别准则 330
- 欧拉乘积 342
- 欧拉-马斯切罗尼常数 18
- 期望值 360

## F

- 阶乘（语法） 48
- 费根鲍姆常数 179
- 斐波那契数列 20, 251
    - 由抛硬币产生 373
    - 推广 49
    - 在帕斯卡三角中 407
- 域 315
- 第一基本形式 122
- （动力系统的）不动点 171
    - 周期 177
    - 稳定性 177, 248
- 下取整 13
- 通量 129
- 傅里叶级数 82
- 分形 180, 210
- 弗雷内-塞雷公式 112
- 函数 8
    - 双射 292
    - 同态 292
    - 单射 292
    - Python 语法 9
    - 满射 292
- 算术基本定理 286
- 微积分基本定理 133
- 平面曲线基本定理 109
- 空间曲线基本定理 115

## G

- 高尔顿板 386
- 赌徒破产 483
- 伽马函数 340
- 高斯引理 350
- 高斯积分 80
- 吉布斯现象 83
- 万向节锁 313
- 黄金比例 22
    - 推广 50
- 梯度（梯度算子 ∇） 124
- 格拉姆-施密特正交化 272
- 最大公约数 (gcd) 30, 285
- 格林定理 139
- 群 284
    - 阿贝尔群 291
    - 交错群 303
    - 凯莱图 296
    - 凯莱表 289
    - 陪集 307
    - 循环群 291
    - 二面体群 295
    - 同构 291
    - 克莱因四元群 299
    - 正规子群 309
    - 置换群 302
    - 四元数群 311
    - 商群 309
    - 特殊正交群 240
    - 子群 299
    - 对称群 302

## H

- 调和数 379
- 调和级数 17
- 热方程（扩散方程） 190
- 螺旋线 113
- 埃尔米特多项式 282
- 双曲抛物面（马鞍面） 145

## I

- 图像压缩
    - SVD（彩色） 281
    - SVD（灰度） 262
- 图像分割 486
- 广义积分 75
- 不完全伽马函数 352
- 初值问题 148
- 积分因子 150
- 积分
    - dblquad 和 tplquad（语法） 100
    - 二重与三重积分 99
    - 幂级数的积分 62
    - 龙贝格积分 74
    - 梯形法则 70
    - 布尔法则 92
    - 中点法则 90
    - 辛普森法则 72, 90
    - 梯形法则 90
- 介值定理 33
- 可逆矩阵定理 223
- ipywidgets（库） 24

## J

- 朱利亚集 211
- JupyterLab 489

## L

- 拉格朗日定理 299
- 拉普拉斯算子 ∇² 133
- 洛朗级数 339
- 勒让德多项式 274
- 勒让德符号 327
- 伯努利双纽线 108, 143

# M

- 麦克劳林级数 60
- 曼德博集合 211
- 矩阵
    - 伴随矩阵 231
    - 行列式 228
    - 对角化 243
    - 逆矩阵 223
    - 乘法 218
    - 秩 226
    - 奇异值分解 (SVD) 260
    - 迹 228
- 中值定理 37
- 测度论 358
- 中位数 431
- 中点法则 90
- 闵可夫斯基和 143
- 蒙特卡洛方法 398
- 多项式系数 366
- 重数（特征值的） 247

# N

- 牛顿法 35
- 范数（向量的） 215
- 正态分布（高斯分布） 387
- 数论 283
- NumPy 6

# O

- 优势比 470
- 正交补 270
- 正交投影 269
- 奥斯古德曲线 143

# P

- p值 434
- 抛物线 118
- 平行轴定理 137
- 帕塞瓦尔定理 84
- 帕斯卡三角 364, 407
- 路径积分 141
- 泡利矩阵 312
- 皮尔逊相关系数 448
- 摆
    - 双摆 172
    - 单摆 148
- 置换 302
- 相空间 170
- 圆周率 (π) 18
- 鸽巢原理 321
- 庞加莱截面 170
- 泊松分布 391
- 泊松过程 410
- 极坐标 96
- 多项式插值 52
- 总体方差 430
- 幂级数 60
- 素数定理 288
- 主成分分析 (PCA) 278
- 概率密度函数 (pdf) 361
- 概率质量函数 (pmf) 361
- 勾股定理 104

# Q

- 二次剩余 327
- 四元数 311

# R

- 弧度 13
- 随机变量 360
- 随机游走 483
- （函数的）值域 292
- （矩阵的）秩 226
- 比值判别法 16
- 实分析 5
- 回归
    - 线性回归 446
    - 多元回归 482
    - 多项式回归 450
- 留数定理 336
- 黎曼积分 75
- 黎曼ζ函数 342
- 龙贝格积分 74
- 根轨迹 179
- 旋转矩阵 240
- 鲁歇定理 337

# S

- 鞍点 145
- 样本方差 430
- SVD（奇异值分解） 260
- 辛普森法则 72, 90
- 正弦定理与余弦定理 105
- 奇异值分解 (SVD) 260
- 索伯列夫空间 208
- 平方根（复数） 332
- 标准差 430
- 标准正态分布 387
- 驻点 126
- 斯托克斯定理 140
- 子群 299
- 子空间 266
- 表面积 122
- 曲面积分 138
- 满射函数 292
- 对称群 302

## T

- t检验 434
- 泰勒级数 60
- 品茶问题 442
- 检验统计量 (χ²) 440
- 检验统计量 (t) 433
- 拓扑学 208
- 梯形法则 70, 90
- 树形图 355
- 三角不等式 215
- 三角函数 14
- 标量三重积 217
- 第一类错误与第二类错误 435

# U

- 均匀分布 361
- 单位圆 14
- 单位向量 215

# V

- 方差 360, 430
- 向量空间 264
- 体积分 136

# W

- 魏尔斯特拉斯函数 88
- 威尔科克森符号秩检验 443

# Z

- Z分数 387
- 芝诺悖论 17
- 零向量 264
- ζ函数 342

© 作者，根据 Springer Nature Switzerland AG 2023 的独家许可
S. Chongchitnan, 用Python探索大学数学,
https://doi.org/10.1007/978-3-031-46270-2

# 索引

线性无关 221
线性回归 444
最小二乘法 444
线性方程组 219, 224
线性变换 222
像 222
核 222
矩阵表示 237
旋转 237
缩放与反射 240
剪切 239
平移 241
linspace（语法） 6
逻辑斯谛映射 176
洛伦兹方程 171, 207
卢卡斯序列 49
李雅普诺夫指数 167

LU分解 230
QR分解 235
奇异值分解（SVD） 258
MCMC算法 468, 485
均值 360
中值定理 41
柯西中值定理 43
中位数 420
梅特罗波利斯-黑斯廷斯算法 485
最小卡方 480
众数 420
模运算 286
单调收敛定理 14
蒙特卡洛积分 395, 411
误差 399
图形渲染 399
蒙提霍尔问题 381
推广 409
莫比乌斯带 145
莫比乌斯变换 353

# M

机器精度（ε_mach） 57
机器学习 471
监督学习 471
训练 475
无监督学习 471
马德哈瓦级数 47
魔法命令（包括 %matplotlib） ix
曼德博集合 181
与逻辑斯谛映射的联系 185
Matplotlib 6
矩阵 217
基变换 254
特征多项式 247
亏损矩阵 279
行列式 218, 240
基本子空间 268
逆矩阵 218, 232
零空间与零度 222
正交矩阵 240
泡利矩阵 315
秩 221
行空间与列空间 221
行化简 218
行阶梯形 218
简化行阶梯形 219
矩阵分解
Cholesky分解 235
对角化（特征分解） 251

# N

邻域 23
牛顿-拉弗森方法 34, 51
尼尔森螺线 143
九章算术 216, 220
正则模态 200
曲面的法线 124
数论 285
Python语法 288
NumPy 6

# O

收敛阶（序列） 49
常微分方程 148
解的存在性与唯一性 157
前向欧拉法 152
休恩法 155
龙格-库塔（RK4）法 156
分离变量法 151
solve_ivp（语法） 158
正交多项式 275
密切圆 144
重载（Python概念） 493

# P

p-级数 15
Pandas（库） 421
抛物面 145
参数曲线 96
弧长参数化 106
正则参数化 103
参数曲面 97
帕塞瓦尔定理 83
偏导数 98
偏微分方程 148
克兰克-尼科尔森法 196
有限差分法（一维） 190
有限差分法（二维） 197
分离变量法 194, 199
解的唯一性 196
帕斯卡三角 363
摆 160
阻尼摆 206
双摆 165, 207
简谐运动 161
倒立摆 206
排列（组合数学） 356
鸽巢原理 325
PIL（库） 261
Pip（Python安装工具） 489
Plotly（库） 225
庞加莱-本迪克松定理 173
素数定理 332
素数 286
切比雪夫偏差 350
计算机搜索 335
无穷性 335
素数计数函数 π 332
原根 348
概率 355
条件概率 357
累积分布函数（cdf） 359
概率密度函数（pdf） 359
柯尔莫哥洛夫公理 357
全概率定律 358
概率质量函数（pmf） 358
百分点函数（ppf） 433
PyMC（库） 468

# Q

quad（语法） 76
二次型 453
对角化 455
二次互反律 329
二次剩余 327
二次曲面 117
四元数 311
ℝ³中的旋转 267, 312

# R

收敛半径 61
拉马努金 104
π近似 48
椭圆周长近似 104, 143
随机数生成器（RNG） 376
随机数（Python） 362
随机变量
连续型 359
离散型 358
独立同分布（iid） 418
独立 403
不相关 452
随机变体（抽样） 416
随机游走 458
二维随机游走 459
常返 460
对称随机游走 458
暂态 460
秩-零度定理 265
比值引理 65
比值判别法 61
光线追踪 127, 399
倒数斐波那契数 48
递推关系 149
使用矩阵求解 251
使用特征线法求解 255
均值回归 448
拒绝域（临界域） 432
黎曼猜想 344
计算机验证 345
素数与黎曼猜想 345
黎曼不可微函数 89
黎曼ζ函数 ζ 336
解析延拓 340
临界带 340
高效计算 352
函数方程 340
广义黎曼ζ函数 140
非平凡零点 343
奇异吸引子 172
素数与黎曼ζ函数 342
叠加原理 195
平凡零点 342
旋转曲面 145
环 315
Sympify（SymPy运算符） 247
罗尔定理 43
SymPy（库） 216
旋轮线 103
舍入误差 58

# S

泰勒级数 59
样本均值 418
余项 63
样本方差 420
泰勒定理 63
卫星轨道 205
绝妙定理 122
标量场 124
托马函数 30
Scikit-learn（库） 421
抛掷（Python） 35
SciPy（库） 54
挠率 112
Seaborn（库） 421
环面 146
序列 6
欧拉函数 φ 293
收敛 10
三角数 364
序列判别法 32
截断误差 58
级数 8
Turtle（库） 368
沙可夫斯基定理 180

# U

谢尔宾斯基三角形 365
埃拉托斯特尼筛法 287
无偏估计量 419
单极点 339
辛普森悖论 447, 481

# V

sinc（函数） 28
正弦与余弦积分（Si 和 Ci） 80, 92
方差 360
奇异值分解（SVD） 258
向量场 129
SIR模型（流行病学） 209
向量空间 221
滑块（Python中） 26
基 221
张成 221
维数 221
谱定理 255
韦达公式 47
球坐标 98
维维亚尼曲线 144
球谐函数 275

# W

夹逼定理 13
标准差 360
沃利斯乘积 47
统计学 415
波动方程 197
表格 434, 480
魏尔斯特拉斯函数 67
最速下降法 127
维纳过程 460
斯蒂尔杰斯常数 339
维格纳半圆定律 279
斯特林近似 351
阿涅西的女巫 143
斯托克斯定理 138

# Z

Z分数 417

# 人物索引

阿贝尔，尼尔斯·亨里克，291
阿涅西，玛丽亚·盖塔纳，143
花拉子米，穆罕默德·伊本·穆萨，283
阿佩里，罗杰，338
阿基米德，122

贝茨，格蕾丝，425
贝叶斯，托马斯，382
伯努利，雅各布，108
贝特朗，约瑟夫，413
波尔查诺，伯纳德，23
布尔，乔治，74
布朗，罗伯特，460
布丰，乔治-路易·勒克莱尔，401
贝祖，艾蒂安，320

卡塔兰，欧仁·夏尔，396
柯西，奥古斯丁-路易，5
凯莱，阿瑟，249
克莱姆，加布里埃尔，233

达朗贝尔，让，197
德·拉·瓦莱·普桑，夏尔·让，332
棣莫弗，亚伯拉罕，388

埃拉托斯特尼，287
欧几里得，320
欧拉，莱昂哈德，147

法图，皮埃尔，211
费根鲍姆，米切尔，179
斐波那契，20
费希尔，罗纳德，442
傅里叶，约瑟夫，82
弗勒内，让·弗雷德里克，112

高尔顿，弗朗西斯，386
高斯，卡尔·弗里德里希，95
吉布斯，乔赛亚，83
戈塞特，威廉·西利（“学生”），429
格拉姆，约尔根，273
格林，乔治，139

阿达马，雅克，332
哈密顿，威廉·罗恩，249
休恩，卡尔，155

贾宪，363
朱利亚，加斯东，211

开普勒，约翰内斯，104
克莱因，费利克斯，299
库塔，马丁，156

拉格朗日，约瑟夫-路易，63
拉普拉斯，皮埃尔-西蒙，388

勒让德，阿德里安-马里，275

莱布尼茨，戈特弗里德，53
林德勒夫，恩斯特，158
洛伦兹，爱德华，171
李雅普诺夫，亚历山大·米哈伊洛维奇，168

曼德博，本华，181
梅，罗伯特，176
梅纳克马斯，118

牛顿，艾萨克，53
南丁格尔，弗洛伦斯，415

奥斯特罗格拉茨基，米哈伊尔·瓦西里耶维奇，130

帕塞瓦尔，马克-安托万，83

帕斯卡，布莱兹，355
泡利，沃尔夫冈，315
皮尔逊，卡尔，440
皮卡，埃米尔，158
平伽拉，363
泊松，西莫恩-德尼，392

拉马努金，斯里尼瓦萨，104

黎曼，伯恩哈德，336
罗德里格斯，奥林德，311
罗尔，米歇尔，43
龙贝格，维尔纳，74
龙格，卡尔，156

施密特，埃哈德，273
塞雷，约瑟夫·阿尔弗雷德，112

沙可夫斯基，奥列克桑德·米科拉约维奇，180
谢尔宾斯基，瓦茨瓦夫，365
辛普森，爱德华·休，447
辛普森，托马斯，72
斯特林，詹姆斯，351

斯托克斯，乔治，139
孙子，323
关孝和，215
泰勒，布鲁克，63
托马，卡尔·约翰内斯，30

范·罗瑟姆，吉多，489
维维亚尼，文森佐，144
冯·科赫，赫尔格，345
维纳，诺伯特，460
威尔布拉汉姆，亨利，83