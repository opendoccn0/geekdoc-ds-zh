

Simula SpringerBriefs on Computing 15

Joakim Sundnes

## 在Python中求解常微分方程

# Simula SpringerBriefs on Computing

第15卷

**主编**
Joakim Sundnes，Simula Research Laboratory，挪威奥斯陆

**丛书编辑**
Shaukat Ali，Simula Research Laboratory，挪威奥斯陆
Evrim Acar Ataman，Simula Metropolitan Centre for Digital Engineering，挪威奥斯陆
Are Magnus Bruaset，Simula Research Laboratory，挪威奥斯陆
Xing Cai，Simula Research Laboratory & University，挪威奥斯陆
Kimberly Claffy，San Diego Supercomputer Center, CAIDA, University of California, San Diego，美国加利福尼亚州圣地亚哥
Andrew Edwards，Simula Research Laboratory，挪威奥斯陆
Arnaud Gotlieb，Simula Research Laboratory，挪威奥斯陆
Magne Jørgensen，Software Engineering, Simula Research Laboratory，挪威奥斯陆
Olav Lysne，Simula Research Laboratory，挪威奥斯陆
Kent-Andre Mardal，University of Oslo & Simula Research Lab，挪威奥斯陆
Kimberly McCabe，Simula Research Laboratory，挪威奥斯陆
Andrew McCulloch，Bioengineering 0412, University of California, San Diego，美国加利福尼亚州拉霍亚
Leon Moonen，Simula Research Laboratory，挪威奥斯陆
Michael Riegler，Simula Metropolitan Centre for Digital Engineering & UiT The Arctic University of Norway，挪威奥斯陆
Marie Rognes，Simula Research Laboratory & University，挪威奥斯陆
Fabian Theis，Institute of Computational Biology, Helmholtz Zentrum München，德国诺伊赫堡
Aslak Tveito，Simula Research Laboratory，挪威奥斯陆
Karen Willcox，Oden Institute for Computational Engineering & Science, The University of Texas at Austin，美国德克萨斯州奥斯汀
Tao Yue，Nanjing University of Aeronautics and Astronautics & Simula Research Laboratory，挪威奥斯陆
Andreas Zeller，Saarland University，德国萨尔布吕肯
Yan Zhang，University of Oslo & Simula Research Laboratory，挪威奥斯陆

2016年，Springer与Simula共同推出了丛书*Simula SpringerBriefs on Computing*，旨在为计算领域的选定研究主题提供入门介绍。该丛书为进入新领域的学生和研究人员提供简明的入门读物，对选定领域的最新技术进行简要的学科概述，并提出该领域的关键性问题和开放性挑战。所有*Simula SpringerBriefs on Computing*均由SpringerOpen出版，属于开放获取，从而实现知识的更快共享和更广泛传播。

Simula Research Laboratory是一家领先的挪威研究机构，专注于计算领域。未来，该丛书将提供关于Simula专长领域主要主题的入门卷，包括通信技术、软件工程和科学计算。

通过出版*Simula SpringerBriefs on Computing*，Simula Research Laboratory践行其强调研究教育的使命。本丛书中的书籍由丛书编辑邀请出版。有兴趣在本丛书出版的作者，鼓励联系编委会的任何成员。

Joakim Sundnes

## 在Python中求解常微分方程

Joakim Sundnes
Simula Research Laboratory AS
挪威奥斯陆

ISSN 2512-1677
ISSN 2512-1685（电子版）
Simula SpringerBriefs on Computing
ISBN 978-3-031-46767-7
ISBN 978-3-031-46768-4（电子书）
https://doi.org/10.1007/978-3-031-46768-4

数学学科分类：34-01, 34-04, 65-L05, 65-L04, 65-L06, 39-08

© 作者 2024。本书为开放获取出版物。

**开放获取** 本书根据知识共享署名4.0国际许可协议（http://creativecommons.org/licenses/by/4.0/）的条款进行许可，该协议允许在任何媒介或格式中使用、共享、改编、分发和复制，只要您对原作者和来源给予适当署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。

本书中的图像或其他第三方材料包含在本书的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本书的知识共享许可协议中，并且您的预期用途不被法定法规允许或超出了允许的使用范围，您需要直接从版权所有者处获得许可。

本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本Springer印记由注册公司Springer Nature Switzerland AG出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

本产品中的纸张可回收利用。

## 丛书前言

亲爱的读者，

科学研究日益跨学科，学生和经验丰富的研究人员常常面临学习新研究领域的基础知识、工具和方法的需求。这个过程可能相当费力，通常涉及广泛的文献搜索和阅读数十篇科学论文，其中符号和呈现风格差异很大。自2016年由创始主编Aslak Tveito建立本丛书以来，本丛书中的简报旨在通过介绍和解释一个相对狭窄领域的重要概念和理论，并概述开放的研究挑战，对该领域的基本问题提出批判性问题，从而简化这一过程。目标是提供必要的理解和背景知识，并激励进一步研究相关科学文献。本丛书中的一份典型简报应在100页左右，非常适合作为计算领域一个明确且有限的研究研讨会的材料。

我们在SpringerOpen框架下出版本丛书的所有项目，因为这允许作者使用该丛书出版其手稿的初始版本，该版本随后可以发展成一个更广泛主题的完整书籍。由于简报可在线免费获取，作者不会从销售中获得任何直接收入；但是，每份完成的手稿都会获得报酬。简报是根据编委会成员的邀请撰写的。非常欢迎对可能主题的建议，可以发送至sundnes@simula.no。

2023年3月

Joakim Sundnes 博士
主编
Simula Research Laboratory
sundnes@simula.no

Martin Peters 博士
执行编辑 数学
Springer Heidelberg, Germany
martin.peters@springer.com

## 本卷丛书编辑

Aslak Tveito，Simula Research Laboratory，挪威奥斯陆

## 前言

本书基于最初为Hans Petter Langtangen的著作*A Primer on Scientific Programming with Python* [14]编写的讲义，主要涵盖附录A、C和E的主题。为了更全面地概述常微分方程（ODE）的最新求解器，讲义已扩展了关于隐式求解器和自动时间步进方法的额外材料。这些讲义的主要目的是作为在Python中求解微分方程的简明而温和的入门，特别是针对奥斯陆大学的课程*Introduction to programming for scientific applications*（IN1900，10 ETCS学分）。这些讲义对于具有Python和NumPy基础知识的读者最为有用，例如参见[16]，并且对ODE有基本的理解也很有帮助。

人们可能会质疑学习如何在Python中编写自己的ODE求解器的实用性，因为已经有多种求解器可用，例如SciPy库中的那些。然而，没有单一的ODE求解器对所有ODE问题都是普遍最优和高效的，求解器的选择应始终基于手头问题的具体特征。为了做出正确的选择，理解不同求解器的优缺点极其有益，而获得这种知识的最佳方式是通过编程自己的ODE求解器集合。不同的ODE求解器可以方便地分组为族和层次结构，这为面向对象编程（OOP）如何最大化代码重用和最小化重复提供了一个极好的例子。

本书的呈现风格紧凑而务实，包含大量代码示例，以说明各种ODE求解器如何在实践中实现和应用。所有示例的完整源代码以及每章的Jupyter笔记本都在随附的在线资源中提供。程序和代码示例以简单而紧凑的Python风格编写，避免使用高级工具和特性。经验丰富的Python程序员可能会发现许多示例有更优雅和现代的解决方案，利用抽象基类、类型提示、数据类以及其他高级特性。然而，本书的主要目标是作为编程入门课程的一部分，介绍常微分方程求解器和面向对象编程的基础知识，我们相信通过专注于基础知识能最好地实现这一目标。

熟悉科学计算或数值软件的读者可能也会注意到，书中没有讨论计算性能。虽然性能在求解常微分方程时确实很重要，但优化基于Python的求解器的性能很容易变得相当技术化，并且需要即时编译器（例如Numba）或混合语言编程等特性。本书中的求解器使用了Python和NumPy相当基础的功能，牺牲了一些性能，以增强对求解器特性和实现的理解。¹

本书的结构如下：第1章介绍前向欧拉方法，作为理解后续所有方法原理的基础。它介绍了本书中用于标量常微分方程和常微分方程组的符号和数学公式，对于常微分方程和常微分方程求解器经验有限的读者来说是必读内容。此外，它还简要说明了如何使用SciPy库中的常微分方程求解器。已经熟悉前向欧拉方法及其实现基础的读者，可以考虑直接进入第2章，该章介绍显式龙格-库塔方法。本章介绍了这些方法的基本思想，但主要重点在于实现，以及如何将一组常微分方程求解器方便地实现为一个类层次结构。第3章介绍*刚性*常微分方程，介绍对龙格-库塔方法进行简单稳定性分析的技术，并介绍隐式龙格-库塔方法。本章的大部分内容致力于这些求解器的编程，它们比显式方法表现出更好的稳定性，因此更适合求解刚性常微分方程。第4章通过介绍自适应时间步长控制方法来结束常微分方程求解器的介绍，这是所有现代常微分方程软件的基本组成部分。第5章采用了与前面章节不同的方法，因为它专注于一类特定的常微分方程模型，而不是一组求解器。虽然前面章节讨论的较简单的常微分方程问题用于介绍和测试求解器，但探索更复杂的常微分方程模型以理解使用常微分方程建模的潜力和挑战是有价值的。作为例子，本章研究了流行病学中著名的Kermack-McKendrick SIR（易感-感染-康复）模型。这些经典模型开发于20世纪初（参见[12]），至今仍是预测和理解传染病传播的基础。我们描述了从一组基本假设推导模型的过程，并讨论了这些假设带来的影响和局限性。本章的主要重点随后放在修改和扩展模型以捕捉新现象上，并演示如何使用前面章节开发的求解器来实现和探索这些变化。

最后，虽然本书的主要重点是微分方程，但附录A专门讨论了相关的*差分方程*主题。差分方程本身具有重要的应用，并且可以作为理解和求解常微分方程的垫脚石，因为常微分方程的数值方法本质上涉及将微分方程转化为差分方程。数学教科书中常见的差分方程标准形式已经非常适合计算机实现，使用for循环和数组。一些学生发现差分方程比微分方程更容易掌握，这使得附录A成为一个有用的起点资源。然而，其他人可能更喜欢直接深入常微分方程，并在后续阶段探索附录A。

*2023年7月*

*Joakim Sundnes*

¹本书中所有求解器和示例的完整源代码可在此处找到：https://sundnes.github.io/solving_odes_in_python/

# 目录

## 1 编程实现一个简单的常微分方程求解器
- 1.1 创建一个通用常微分方程求解器
- 1.2 作为类实现的常微分方程求解器
- 1.3 常微分方程组
- 1.4 用于常微分方程组的ForwardEuler类
- 1.5 检查数值解中的误差
- 1.6 使用SciPy中的常微分方程求解器

## 2 提高精度
- 2.1 显式龙格-库塔方法
- 2.2 龙格-库塔方法的类层次结构
- 2.3 测试求解器

## 3 用于刚性常微分方程组的稳定求解器
- 3.1 刚性常微分方程组与稳定性
- 3.2 用于稳定性的隐式方法
- 3.3 实现隐式龙格-库塔方法
- 3.4 高阶隐式方法
  - 3.4.1 全隐式RK方法
  - 3.4.2 对角隐式RK方法
- 3.5 实现高阶IRK方法
  - 3.5.1 全隐式方法的基类
  - 3.5.2 SDIRK和ESDIRK方法的基类

## 4 自适应时间步长方法
- 4.1 一个启发性示例
- 4.2 基于局部误差选择时间步长
- 4.3 估计局部误差
  - 4.3.1 来自嵌入方法的误差估计
- 4.4 实现一个自适应求解器
- 4.5 更高级的嵌入RK方法

## 5 传染病建模
- 5.1 SIR模型的推导
- 5.2 扩展SIR模型
- 5.3 Covid-19大流行模型

## A 差分方程的编程
- A.1 序列与差分方程
- A.2 差分方程的更多示例
- A.3 差分方程组
- A.4 泰勒级数与近似

## 参考文献

## 索引

# 第1章
## 编程实现一个简单的常微分方程求解器

常微分方程（ODEs）在科学和工程中被广泛使用，特别是在建模动态过程时。虽然可以使用解析方法来求解简单的常微分方程，但非线性常微分方程通常需要数值方法来求解。在本章中，我们将演示如何编程实现能够处理任何常微分方程的通用数值求解器。最初，我们将专注于标量常微分方程，它由单个方程和单个未知数组成。随后，在第1.3节中，我们将把这些概念扩展到耦合常微分方程组。牢固掌握本章介绍的概念不仅将帮助你编程实现自己的常微分方程求解器，还将有助于使用Python或其他编程语言中各种现成的通用常微分方程求解器。

### 1.1 创建一个通用常微分方程求解器

在解析求解常微分方程时，通常考虑一个特定的常微分方程或一类常微分方程，并尝试推导出解的公式。然而，在本章中，我们的目标是实现可以应用于任何常微分方程的数值求解器，而不局限于单个例子或特定类型的方程。为此，我们需要一个用于任意常微分方程的通用抽象符号。我们将把常微分方程写成以下形式：

$$u'(t) = f(t, u(t)), \quad (1.1)$$

这意味着常微分方程完全由右侧函数 $f(t, u)$ 的定义所确定。这个函数的例子可能是：

$f(t, u) = \alpha u$，指数增长

$f(t, u) = \alpha u \left(1 - \frac{u}{R}\right)$，逻辑斯谛增长

$f(t, u) = -b|u|u + g$，流体中的下落物体

请注意，为了通用性，我们将所有常微分方程的右侧都写成 $t$ 和 $u$ 的函数，即使数学公式只涉及 $u$。这种通用形式在数学方程中并非严格必要，但当我们开始编程并希望将同一个求解器用于各种常微分方程模型时，它被证明是非常方便的。我们将在后面更详细地探讨这个话题。现在，我们的目标是编写接受函数 $f$ 作为输入并求解相应常微分方程以生成输出 $u$ 的函数和类。

为了确保 (1.1) 有唯一解，有必要指定 $u$ 的*初始条件*。这个初始条件对应于解在特定时间 $t = t_0$ 的值。由此产生的数学问题可以表示为

$u'(t) = f(t, u(t))$,
$u(t_0) = u_0$

通常被称为*初值问题*，或简称IVP。本书讨论的每个常微分方程问题都是一个初值问题。为了说明，让我们考虑一个非常简单的常微分方程

$u' = u$。

这个方程的通解由 $u(t) = Ce^t$ 给出，其中 $C$ 是任意常数，这意味着存在无限多个解。然而，通过指定初始条件 $u(t_0) = u_0$，我们得到 $C = u_0$ 和唯一解 $u(t) = u_0e^t$。在数值求解该方程时，有必要定义初始条件 $u_0$，以便启动我们的方法并计算出解。

#### 一个简单而通用的求解器：前向欧拉方法。

(1.1) 的一种数值方法可以通过对方程 $u' = f(t, u)$ 中的导数使用有限差分近似来推导。为了介绍这个想法，让我们假设我们已经在离散时间点 $t_0, t_1, \ldots, t_n$ 计算了 $u$。在时间 $t_n$，我们有常微分方程

$u'(t_n) = f(t_n, u(t_n))$

我们现在可以用前向有限差分来近似 $u'(t_n)$：

$u'(t_n) \approx \frac{u(t_{n+1}) - u(t_n)}{\Delta t}$。

通过将此近似代入 $t = t_n$ 时的常微分方程，我们得到以下方程

$$\frac{u(t_{n+1}) - u(t_n)}{\Delta t} = f(t_n, u(t_n)),$$

我们可以重新排列各项，得到 $u(t_{n+1})$ 的显式公式：$$u(t_{n+1}) = u(t_n) + \Delta t f(t_n, u(t_n)).$$

这种方法被称为*前向欧拉（FE）*方法或*显式欧拉方法*，是求解常微分方程最简单的数值方法。术语*前向*和*显式*指的是我们有一个关于 $u(t_{n+1})$ 的显式更新公式，该公式仅涉及 $t_n$ 时刻的已知量。相比之下，*隐式*常微分方程求解器的更新公式会包含像 $f(t_{n+1}, u(t_{n+1}))$ 这样的项，需要求解一个通常是非线性的方程来确定未知的 $u(t_{n+1})$。我们将在第2章探讨其他显式求解器，在第3章探讨隐式求解器。

为了简化公式，我们引入符号 $u_n = u(t_n)$，即让 $u_n$ 表示在 $t = t_n$ 时精确解 $u(t)$ 的数值近似。使用此符号，更新公式变为 $$u_{n+1} = u_n + \Delta t f(t_n, u_n), \quad (1.2)$$

如果我们知道 $t_0$ 时刻的 $u_0$，就可以将其反复应用于 $u_1, u_2, u_3$ 等。如果我们再次考虑由 $u' = u$（即 $f(t, u) = u$）给出的非常简单的常微分方程，我们有

$$u_1 = u_0 + \Delta t u_0,$$ $$u_2 = u_1 + \Delta t u_1,$$ $$u_3 = u_2 + \dots,$$

以及通用的更新公式 $$u_{n+1} = u_n + \Delta t u_n = (1 + \Delta t) u_n.$$

在Python程序中，重复应用同一公式可以方便地使用for循环实现，解可以存储在列表或NumPy数组中。如果你不熟悉NumPy数组及其用法，我们建议参考[16]，它介绍了NumPy数组和本书将广泛使用的工具。为了数值求解常微分方程，给定最终时间 $T$ 和时间步数 $N$，我们可以遵循以下步骤：

1. 创建长度为 $N + 1^{1}$ 的数组 $\mathbf{t}$ 和 $\mathbf{u}$
2. 设置初始条件：$\mathbf{u}[0] = u_0$，$\mathbf{t}[0] = 0$
3. 计算时间步长 $\Delta t$ dt = T/N
4. 对于 $n = 0, 1, 2, ..., N - 1$：
   - t[n + 1] = t[n] + dt
   - u[n + 1] = (1 + dt) * u[n]

$^{1}$对于 $N$ 个时间步，数组的长度需要是 $N + 1$，因为我们需要存储两个端点，即 $t_0, t_1, \dots, t_n$ 和 $u_0, u_1, \dots, u_n$。

该算法的完整Python实现可能如下所示

```python
import numpy as np
import matplotlib.pyplot as plt

N = 20
T = 4
dt = T/N
u0 = 1

t = np.zeros(N + 1)
u = np.zeros(N + 1)

u[0] = u0
for n in range(N):
    t[n + 1] = t[n] + dt
    u[n + 1] = (1 + dt) * u[n]

plt.plot(t, u)
plt.show()
```

请注意，以这种方式创建t时，无需设置t[0]= 0，但更新u[0]很重要。忘记这样做是常微分方程编程中的一个常见错误，因此值得注意u[0] = u0这一行。图1.1显示了两种不同时间步长 $\Delta t$ 选择下的解。如观察到的，随着 $\Delta t$ 减小，近似解得到改善，尽管两种解都偏离了精确解。然而，进一步减小时间步长很容易得到与精确解无法区分的解。

上述示例中的for循环也可以用不同的方式实现，例如

```python
for n in range(1, N+1):
    t[n] = t[n - 1] + dt
    u[n] = (1 + dt) * u[n - 1]
```

这里，索引n从1到N运行，循环内的所有索引都减一以达到相同的结果。在这个简单的情况下，很容易验证两种循环公式给出相同的结果。然而，混淆这两种公式很容易导致错误，例如循环超出数组边界（导致IndexError）或循环未计算t和u的最后一个元素。尽管这些错误可能看起来微不足道，但它们是使用for循环时的常见陷阱，良好的做法是始终检查循环公式以确保索引和边界的一致使用。

![](img/13b31252938b8cb8388cc42388dd3d65_16_0.png)

**图 1.1** $u' = u, u(0) = 1$ 在 $\Delta t = 0.4$ ($N = 10$) 和 $\Delta t = 0.2$ ($N = 20$) 下的解。

#### 将求解器扩展到一般常微分方程

如前所述，本章的目标是开发能够求解任何以 $u' = f(t, u)$ 形式表达的常微分方程的通用求解器。实现这一点只需要对上述算法进行轻微修改：

1. 创建长度为 $N + 1$ 的数组 $\mathbf{t}$ 和 $\mathbf{u}$
2. 设置初始条件：$u[0] = u_0$，$t[0]=0$
3. 对于 $n = 0, 1, 2, \ldots, N - 1$：
   - $t[n + 1] = t[n] + dt$
   - $u[n + 1] = u[n] + dt * f(t[n], u[n])$

修改后的算法版本仅需要在从 $u[n]$ 计算 $u[n+1]$ 的公式中进行微小更改。在之前的情况下，我们有 $f(t, u) = u$，为了创建一个通用的常微分方程求解器，我们只需将u[n]替换为更通用的f(t[n],u[n])。以下Python函数实现了此通用版本的FE方法：²

```python
import numpy as np

def forward_euler(f, u0, T, N):
    """Solve u'=f(t, u), u(0)=u0, with n steps until t=T."""
    t = np.zeros(N + 1)
    u = np.zeros(N + 1)  # u[n] is the solution at time t[n]

    u[0] = u0
    dt = T / N

    for n in range(N):
        t[n + 1] = t[n] + dt
        u[n + 1] = u[n] + dt * f(t[n], u[n])

    return t, u
```

这个简单的函数可以求解任何以 (1.1) 形式表达的常微分方程。右侧函数 $f(t,u)$ 必须实现为一个Python函数，然后将其作为参数传递给 `forward_euler`，连同初始条件u0、停止时间T和时间步数N。在函数内部，时间步长dt使用T和N计算。

为了说明 `forward_euler` 函数的用法，让我们将其应用于求解与之前相同的问题：$u' = u$，初始条件 $u(0) = 1$，$t \in [0,4]$。以下代码使用 `forward_euler` 函数求解此问题：

```python
def f(t, u):
    return u

u0 = 1
T = 4
N = 30
t, u = forward_euler(f, u0, T, N)
```

`forward_euler` 函数返回两个数组t和u，可以根据需要进一步处理或绘图。此代码中需要注意的一个重要方面是右侧函数 `f` 的定义。如前所述，该函数应始终编写为两个参数t和u，尽管在此情况下函数内部仅使用u。包含两个参数是必要的，因为我们希望我们的求解器适用于所有形式为 $u' = f(t,u)$ 的常微分方程。因此，在 `forward_euler` 函数内部，`f` 函数被调用为 `f(t[n], u[n])`。如果右侧函数被定义为仅关于u的函数，即使用 `def f(u):`，则在 `forward_euler` 内部调用该函数时会发生错误。为了避免此问题，我们只需编写 `def f(t,u)`：即使 `t` 在函数内部未被使用。³

仅凭15行代码，`forward_euler` 函数的能力就相当显著。使用此函数，我们可以求解任何类型的线性或非线性常微分方程，其中大多数使用解析技术是无法求解的。要使用此函数，请遵循以下一般步骤：

1. 识别你的常微分方程中的 $f(t,u)$
2. 确保你有一个初始条件 $u_0$
3. 在Python函数 `f(t, u)` 中实现 $f(t,u)$ 公式
4. 选择时间步数 `N`
5. 调用 `t, u = forward_euler(f, u0, T, N)`
6. 绘制解

需要注意的是，FE方法是所有常微分方程求解器中最简单的，许多人会认为它不是很好。这部分是正确的，存在其他方法在应用于具有挑战性的常微分方程时提供更高的精度和稳定性。正如我们稍后将看到的，使用FE方法获得的数值解可能不仅不准确，如图1.1所示，而且可能发散或表现出不稳定性。在第3章，我们将探讨通过提供改进的稳定性来解决此类问题的求解器。然而，FE方法非常适合求解各种有趣的常微分方程。如果我们对精度不满意，只需减小时间步长，在大多数情况下，这将以可忽略的计算时间增加提供所需的精度。

### 1.2 实现为类的常微分方程求解器

我们可以通过将 `forward_euler` 求解器函数实现为一个类来增加其灵活性。实现这样的类有很多方法，但一种可能的用法如下：

```python
method = ForwardEuler_v0(f)
method.set_initial_condition(u0)
t, u = method.solve(t_span=(0, 10), N=100)
plot(t, u)
```

使用类而不是函数的好处在此时可能不明显，但当我们稍后引入不同的常微分方程求解器时，它将变得清晰。现在，让我们看看如何实现这样的求解器类以支持指定的用例：

> ³这种定义右侧的方式是大多数可用的常微分方程求解器库（无论是在Python中还是在其他语言中）使用的标准。右侧函数总是接受两个参数 `t` 和 `u`，但令人烦恼的是，两个参数的顺序在不同的求解器库之间有所不同。有些期望 `t` 参数在前，而另一些则期望 `u` 在前。

## 1.2 作为类实现的ODE求解器

- 该类应有一个构造函数（`__init__`），它接受一个参数，即右侧函数 `f`，并将其存储为属性。
- 需要一个名为 `set_initial_condition` 的方法，它接受初始条件作为参数并将其存储。
- 该类应有一个 `solve` 方法，它接受时间区间 `t_span` 和时间步数 `N` 作为参数。此方法实现了求解ODE的for循环并返回解，类似于我们之前介绍的 `forward_euler` 函数。
- 时间步长 $\Delta t$ 和序列 $t_n$、$u_n$ 必须在其中一个方法中初始化，将它们存储为属性可能也很方便。由于时间区间和步数是 `solve` 方法的参数，在那里执行这些操作是自然的。

除了上述方法外，实现一个单独的方法（例如称为 `advance`）来将解推进一个时间步长可能会很方便。这种方法简化了新数值方法的实现，因为我们通常只需要修改 `advance` 方法。求解器类的第一个版本可以如下实现：

```python
import numpy as np
class ForwardEuler_v0:
    def __init__(self, f):
        self.f = f

    def set_initial_condition(self, u0):
        self.u0 = u0

    def solve(self, t_span, N):
        """Compute solution for t_span[0] <= t <= t_span[1],
        using N steps."""
        t0, T = t_span
        self.dt = T / N
        self.t = np.zeros(N + 1)  # N steps ~ N+1 time points
        self.u = np.zeros(N + 1)

        msg = "Please set initial condition before calling solve"
        assert hasattr(self, "u0"), msg

        self.t[0] = t0
        self.u[0] = self.u0

        for n in range(N):
            self.n = n
            self.t[n + 1] = self.t[n] + self.dt
            self.u[n + 1] = self.advance()
        return self.t, self.u

    def advance(self):
        """Advance the solution one time step."""
        # Create local variables to get rid of "self." in
        # the numerical formula
        u, dt, f, n, t = self.u, self.dt, self.f, self.n, self.t
        return u[n] + dt * f(t[n], u[n])
```

这个类执行与前面提到的 **forward_euler** 函数相同的任务，类实现的主要优势在于 **advance** 方法提供的增强灵活性。正如我们稍后将看到的，实现不同的数值方法通常只需要实现这个方法的新版本，而其余代码保持不变。类实现的另一个改进是在 **solve** 方法中包含了一个 **assert** 语句。此语句验证用户在调用 **solve** 之前是否调用了 **set_initial_condition**。忘记这样做是一个常见错误，**assert** 语句确保引发一个有用的错误消息，而不是一个信息量较少的 **AttributeError**。

我们也可以使用一个类来表示右侧函数 $f(t,u)$，这对于带参数的函数特别方便。例如，考虑逻辑斯谛增长模型：

$u'(t) = \alpha u(t) \left(1 - \frac{u(t)}{R}\right), \quad u(0) = u_0, \quad t \in [0,40]$

该模型通常用于模拟生物种群的自我限制增长，即受有限资源约束的增长。最初，增长遵循近似指数模式，增长率为 $\alpha$。当种群规模接近 *环境容纳量* $R$ 时，种群曲线趋于平缓，示例解见图1.2。右侧函数包含两个参数 $\alpha$ 和 $R$，但如果我们想使用FE函数或类来求解此模型，该函数必须实现为仅关于 $t$ 和 $u$ 的函数。在Python中有几种方法可以实现这一点，但一个方便的方法是将函数实现为一个带有 `__call__` 方法的类。$^4$ 然后我们可以在构造函数中将参数定义为属性，并在 `__call__` 方法中使用它们：

```python
class Logistic:
    def __init__(self, alpha, R):
        self.alpha, self.R = alpha, float(R)

    def __call__(self, t, u):
        return self.alpha * u * (1 - u / self.R)
```

求解逻辑斯谛增长问题的主程序现在可能如下所示：

```python
problem = Logistic(alpha=0.2, R=1.0)
solver = ForwardEuler_v0(problem)
u0 = 0.1
solver.set_initial_condition(u0)
t, u = solver.solve(t_span=(0, 40), N=400)
```

$^4$ 回想一下，如果我们为一个类配备一个名为 `__call__` 的特殊方法，该类的实例将是可调用的，并且行为类似于常规Python函数。有关 `__call__` 和其他特殊方法的简要介绍，请参见例如 [16] 的第8章。

![](img/13b31252938b8cb8388cc42388dd3d65_21_0.png)

图 1.2 逻辑斯谛增长模型的解。

### 1.3 ODE系统

到目前为止，我们的重点一直是求解具有单个解分量的ODE，通常称为标量ODE。然而，许多有趣的过程可以用ODE系统来描述，这些系统由多个ODE组成，其中一个方程的右侧依赖于其他方程的解。这样的方程组也被称为向量ODE。一个简单的例子是

$u' = v, \quad u(0) = 1$
$v' = -u, \quad v(0) = 0.$

这个特定系统的解是 $u = \cos t, v = \sin t$，这可以通过将解代入方程和初始条件轻松验证。对于更一般的情况，通常比标量ODE更难找到ODE系统的解析解，因此通常需要数值方法。在本节中，我们将扩展1.1-1.2节中介绍的求解器以处理ODE系统。我们将看到，这种扩展只需要对代码进行相对较小的修改。

我们的目标是开发能够求解任何向量ODE或标量ODE的通用软件。为此，引入一些通用的数学符号是有帮助的。我们有 $m$ 个未知数

$u^{(0)}(t), u^{(1)}(t), \dots, u^{(m-1)}(t)$

在一个包含 $m$ 个ODE的系统中：

$$\frac{d}{dt} u^{(0)} = f^{(0)}(t, u^{(0)}, u^{(1)}, \dots, u^{(m-1)}),$$
$$\frac{d}{dt} u^{(1)} = f^{(1)}(t, u^{(0)}, u^{(1)}, \dots, u^{(m-1)}),$$
$$\vdots$$
$$\frac{d}{dt} u^{(m-1)} = f^{(m-1)}(t, u^{(0)}, u^{(1)}, \dots, u^{(m-1)}).$$

为了简化符号（以及后续的实现），我们可以将解 $u^{(i)}(t)$ 和右侧函数 $f^{(i)}$ 都收集到向量中；

$u = (u^{(0)}, u^{(1)}, \dots, u^{(m-1)}),$

以及

$f = (f^{(0)}, f^{(1)}, \dots, f^{(m-1)}).$

注意，$f$ 现在是一个向量值函数。它接受 $m+1$ 个输入参数（$t$ 和 $u$ 的 $m$ 个分量）并返回一个包含 $m$ 个值的向量。使用这种符号，ODE系统可以写成

$u' = f(t, u), \quad u(t_0) = u_0,$

其中 $u$ 和 $f$ 现在是向量，$u_0$ 是初始条件向量。我们观察到，用于标量ODE的符号保持不变，我们求解的是标量ODE还是ODE系统取决于我们如何定义 $f$ 和初始条件 $u_0$。这种通用符号在ODE教科书中很常见，我们可以轻松地使Python实现同样通用。NumPy数组和向量化计算的使用极大地简化了泛化过程，并提高了ODE求解器的效率。

### 1.4 用于ODE系统的ForwardEuler类

上面的ForwardEuler_v0类是为标量ODE编写的，我们现在希望修改它以处理方程组：$u' = f, u(0) = u_0$，其中 $u$、$f$ 和 $u_0$ 是向量（数组）。为了确定代码需要如何更改，让我们首先回顾一下底层的数值方法。使用前面介绍的通用符号，当我们对ODE系统应用FE方法时，更新公式看起来与标量情况完全相同，但所有项都是向量：

$$u_{k+1} = u_k + \Delta t f(u_k, t_k).$$

我们也可以用各个分量来写这个公式，如

$$u_{k+1}^{(i)} = u_k^{(i)} + \Delta t f^{(i)}(t_k, u_k), \text{ for } i = 0, \ldots, m-1,$$

但紧凑的向量符号更具可读性。幸运的是，我们编写向量版本公式的方式也是NumPy数组在计算中使用的方式。因此，上述公式的Python代码可能看起来与标量ODE的版本相同：

```python
u[k + 1] = u[k] + dt * f(t[k], u[k])
```

关键的区别在于，u[k]、u[k+1] 和 f(t[k], u[k]) 现在都是数组。由于这些是数组，解 u 必须是一个二维数组，而 u[k]、u[k+1] 等是该数组的行。函数 f 期望其第二个参数是一个数组，并且必须返回一个一维数组，其中包含所有右侧值 $f^{(0)}, \ldots, f^{(n-1)}$。为了更好地理解这些数组的外观和使用方式，让我们比较一下保存标量ODE解和两个ODE系统解的数组。对于标量方程，t 和 u 都是一维NumPy数组，对 u 进行索引会给我们代表每个时间步解的数字。例如，在交互式Python会话中，我们可能有如下内容的数组 t 和 u：

```python
>>> t
array([0. , 0.4, 0.8, 1.2, ... ])
>>> u
array([1. , 1.4, 1.96, 2.744, ... ])
```

然后对 u 进行索引得到

```python
>>> u[0]
1.0
```

> 这种紧凑的符号要求解向量 u 由NumPy数组表示。原则上，我们可以使用列表来保存解分量，但由此产生的代码需要循环遍历分量，并且远不如前者优雅和可读。

在包含两个常微分方程（ODE）的系统中，数组 `t` 仍保持一维，但解数组 `u` 变为二维，每个解分量对应一列。我们可以按照之前描述的方式对其进行索引，结果是一个长度为二的一维数组，包含特定时间步长的两个解分量：

```
>>> u
array([[1.0, 0.8],
       [1.4, 1.1],
       [1.9, 2.7],
       ... ])

>>> u[0]
array([1.0, 0.8])
>>> u[1]
array([1.4, 1.1])
```

等价地，我们可以写成

```
>>> u[0,:]
array([1.0, 0.8])
>>> u[1,:]
array([1.4, 1.1])
```

以明确指出我们正在索引数组的哪个维度（或轴）。

向量ODE与标量ODE在通用数学符号上的相似性，以及NumPy数组便捷的代数运算，表明标量ODE和系统ODE的求解器实现可以非常相似。确实如此，前面介绍的 `ForwardEuler_v0` 类只需进行少量调整即可用于ODE系统：

- 确保 `f(t,u)` 始终返回一个数组。
- 检查初始条件 `u0`，以确定它是单个数字（标量）还是列表/数组/元组。据此，将数组 `u` 创建为一维或二维数组。

如果这两个方面得到正确处理和初始化，第1.2节中的其余代码无需任何修改即可工作。

扩展后的类实现可能如下所示：

```python
import numpy as np

class ForwardEuler:
    def __init__(self, f):
        self.f = lambda t, u: np.asarray(f(t, u), float)

    def set_initial_condition(self, u0):
        if np.isscalar(u0):          # 标量ODE
            self.neq = 1             # 方程数量
            u0 = float(u0)
        else:                        # ODE系统
            self.neq = u0.size       # 方程数量
            u0 = np.asarray(u0)
        self.u0 = u0

    def solve(self, t_span, N):
        """计算 t_span[0] <= t <= t_span[1] 区间内的解，
        使用 N 个步长。"""
        t0, T = t_span
        self.dt = (T - t0) / N
        self.t = np.zeros(N + 1)
        if self.neq == 1:
            self.u = np.zeros(N + 1)
        else:
            self.u = np.zeros((N + 1, self.neq))

        msg = "请在调用 solve 之前设置初始条件"
        assert hasattr(self, "u0"), msg

        self.t[0] = t0
        self.u[0] = self.u0

        for n in range(N):
            self.n = n
            self.t[n + 1] = self.t[n] + self.dt
            self.u[n + 1] = self.advance()
        return self.t, self.u

    def advance(self):
        """将解推进一个时间步长。"""
        u, dt, f, n, t = self.u, self.dt, self.f, self.n, self.t
        return u[n] + dt * f(t[n], u[n])
```

值得对这段代码的某些部分进行说明。首先，构造函数与标量情况几乎相同，但我们使用了lambda函数和便捷的 `np.asarray` 函数，将任何返回列表或元组的 `f` 转换为返回NumPy数组的函数。如果 `f` 已经返回数组，`np.asarray` 将简单地返回该数组而不做更改。此修改并非严格必要，因为我们可以假设用户实现的 `f` 返回数组。然而，它增强了类的健壮性和灵活性。我们还在 `set_initial_condition` 方法中使用了NumPy的 `isscalar` 函数，以检查 `u0` 是单个数字还是NumPy数组。这使我们能够确定方程数量 `self.neq`，并确保类能够处理标量ODE和系统ODE。最后的修改可以在 `solve` 方法中观察到，其中检查了 `self.neq` 属性。根据其值，`u` 被初始化为具有适当大小的一维或二维数组。实际的for循环和 **advance** 方法与类的先前版本相比保持不变。

**示例：单摆的ODE模型。** 作为一个例子，让我们考虑一个模拟简单单摆运动的ODE系统，如图1.3所示。这个非线性系统是一个经典的物理问题，尽管其简单，但无法找到精确的解析解。该系统由两个主要变量表述：角度 $\theta$ 和角速度 $\omega$，见图1.3。对于无摩擦的简单单摆，这些变量的动力学由以下方程控制：

$$\frac{d\theta}{dt} = \omega, \quad (1.3)$$
$$\frac{d\omega}{dt} = -\frac{g}{L}\sin(\theta), \quad (1.4)$$

其中 $L$ 表示摆长，$g$ 表示重力加速度。方程 (1.3) 直接源于角速度的定义，而 (1.4) 源于牛顿第二定律，其中 $d\omega/dt$ 是加速度，右边是作用在摆上的重力的切向分量除以其质量。为了求解该系统，我们需要为 $\theta$ 和 $\omega$ 定义初始条件，即我们需要知道摆的初始位置和速度。

由于 (1.3)-(1.4) 定义的右边包含参数 $L$ 和 $g$，将其实现为一个类是方便的，类似于前面讨论的逻辑增长模型。一个可能的实现如下所示：

```python
from math import sin

class Pendulum:
    def __init__(self, L, g=9.81):
        self.L = L
        self.g = g

    def __call__(self, t, u):
        theta, omega = u
        dtheta = omega
        domega = -self.g / self.L * sin(theta)
        return [dtheta, domega]
```

我们观察到该函数返回一个列表。然而，如上所述，这个列表将被求解器类的构造函数自动包装成一个返回数组的函数。主程序与前面介绍的示例非常相似，只是我们现在需要定义一个包含两个分量的初始条件。假设此类定义以及 `ForwardEuler` 存在于同一文件中，求解单摆问题的代码可以如下所示：

```python
import matplotlib.pyplot as plt

problem = Pendulum(L=1)
solver = ForwardEuler(problem)
solver.set_initial_condition([np.pi / 4, 0])
T = 10
N = 1000
t, u = solver.solve(t_span=(0, T), N=N)

plt.plot(t, u[:, 0], label=r'$\theta$')
plt.plot(t, u[:, 1], label=r'$\omega$')
plt.xlabel('t')
plt.ylabel(r'Angle ($\theta$) and angular velocity ($\omega$)')
plt.legend()
plt.show()
```

请注意，为了提取和绘制每个解分量，我们需要使用数组切片索引 `u` 的第二个维度。如果我们使用第一个索引，例如 `u[0]` 或 `u[0, :]`，它将返回一个长度为二的数组，包含第一个时间点的解分量。在这个特定示例中，像 `plt.plot(t, u)` 这样的调用也可以工作，并将绘制两个解分量。然而，在某些情况下，我们可能对绘制解的特定分量感兴趣，在这种情况下，数组切片变得必要。生成的图如图1.4所示。此外，值得一提的是Python原始字符串格式在标签中的使用，由字符串前的 `r` 表示。原始字符串将反斜杠（\）视为普通字符，在使用LaTeX编码数学符号时经常需要。此外，细心的读者可能会注意到，单摆运动的振幅似乎随时间增加，这显然在物理上不准确。实际上，对于由方程 (1.3)-(1.4) 定义的无阻尼单摆问题，能量是守恒的，振幅应保持恒定。振幅的增加是FE方法引入的数值伪影，可以通过减小时间步长或使用不同的数值方法来改进解。

图1.4 使用前向欧拉方法计算的简单单摆问题的解。

### 1.5 检查数值解中的误差

回顾第1.1节，我们通过使用有限差分公式近似导数推导了FE方法：

$$u'(t_n) \approx \frac{u(t_{n+1}) - u(t_n)}{\Delta t}$$

这种近似显然引入了误差，并且由于当 $\Delta t \to 0$ 时我们趋近于真实导数，因此直观上误差取决于 $\Delta t$ 的大小。我们在图1.1中直观地展示了这种关系，但拥有一种更精确量化误差如何依赖于时间步长的方法将是有价值的。分析数值方法中的误差是应用数学中的一个广泛领域，我们在此不详细讨论，感兴趣的读者可以参考，例如，[8]。然而，在实现数值方法时，了解其理论精度非常有用，特别是能够计算误差并验证该方法是否按预期执行。

泰勒展开式（在附录 A.4 中也有简要讨论）是估计常微分方程数值方法误差的基本工具。对于一个光滑函数 $\hat{u}(t)$，如果我们能计算出在时间 $t_n$ 的函数值及其导数，就可以用以下级数来近似 $t_n + \Delta t$ 时刻的值：

$$\hat{u}(t_n + \Delta t) = \hat{u}(t_n) + \Delta t \hat{u}'(t_n) + \frac{\Delta t^2}{2} \hat{u}''(t_n) + \frac{\Delta t^3}{6} \hat{u}'''(t_n) + O(\Delta t^4).$$

我们可以根据需要包含任意多项，由于 $\Delta t$ 很小，总有 $\Delta t^{(n+1)} \ll \Delta t^n$，因此近似误差主要由第一个被忽略的项决定。前向欧拉法的更新公式由 (1.5) 式导出，为：

$$u_{n+1} = u(t_n) + \Delta t u'(t_n),$$

我们可以将此公式识别为在一次项后截断的泰勒级数，并且我们预期误差 $|u_{n+1} - \hat{u}_{n+1}|$ 与 $\Delta x^2$ 成正比。由于这是单个时间步的误差，经过 $N \sim 1/\Delta t$ 步后的累积误差与 $\Delta t$ 成正比，因此前向欧拉法是一种*一阶*方法。正如我们将在第 2 章中看到的，可以通过推导使误差泰勒展开中更多项相消的更新公式来构建更精确的方法。对于低阶方法（例如二阶或三阶），这个过程相当直接，但对于高阶求解器，它很快就会变得复杂，详见 [8]。

了解 ODE 求解器的理论精度很重要，原因包括验证求解器的实现。如果我们能求解一个给定问题，并证明误差行为符合理论预测，我们就能对求解器的正确性获得信心。为了说明这个过程，让我们考虑前面引入的简单初值问题：

$$u' = u, \quad u(0) = 1.$$

如上所述，该问题的解析解是 $u = e^t$，我们可以用它来计算数值解的误差。但误差应如何定义？这个问题没有唯一的答案。对于实际应用，常见的误差度量包括均方根（RMS）或相对均方根（RRMS），它们分别定义为：

$$RMSE = \sqrt{\frac{1}{N} \sum_{n=0}^N (u_n - \hat{u}(t_n))^2},$$
$$RRMSE = \sqrt{\frac{1}{N} \sum_{n=0}^N \frac{(u_n - \hat{u}(t_n))^2}{\hat{u}(t_n)^2}},$$

其中，$u_n$ 是时间步 $n$ 的数值解，$\hat{u}(t_n)$ 是相应的精确解。在更偏数学的文本中，误差通常用*范数*来定义，例如离散 $l_1, l_2$ 和 $l_\infty$ 范数：

$$e_{l_1} = \sum_{i=0}^{N} (|u_i - \hat{u}(t_i)|),$$
$$e_{l_2} = \sum_{i=0}^{N} (u_i - \hat{u}(t_i))^2,$$
$$e_{l_\infty} = \max_{i=0}^{N} (\hat{u}_i - u(t_i)).$$

虽然误差范数的选择在某些情况下可能很重要，但对于实际应用通常并不关键，并且所有不同的误差度量通常都应符合理论预测。为简单起见，我们将在示例中使用一个更简单的误差度量，即计算最终时间 $T$ 的误差，由 $e = |u_N - \hat{u}(t_N)|$ 给出。使用上面介绍的 `ForwardEuler` 类，检查收敛性的完整代码可以写成如下形式：

```python
from forward_euler_class_v1 import ForwardEuler
import numpy as np

def rhs(t, u):
    return u

def exact(t):
    return np.exp(t)

solver = ForwardEuler(rhs)
solver.set_initial_condition(1.0)

T = 3.0
t_span = (0, T)
N = 30

print('Time step (dt)    Error (e)      e/dt')
for _ in range(10):
    t, u = solver.solve(t_span, N)
    dt = T / N
    e = abs(u[-1] - exact(T))
    print(f'{dt:<14.7f}  {e:<12.7f}  {e/dt:5.4f}')
    N = N * 2
```

代码中的大部分行与之前的程序相同。然而，我们将 `solve` 方法的调用放在了一个 for 循环中，并且最后一行确保了每次循环迭代时时间步数 $N` 都加倍。另外，请注意使用的 f-string 格式说明符，例如 `{dt:<14.7f}`，它指定输出应为一个左对齐的十进制数，保留七位小数，总共占用 14 个字符。这些格式说明符确保数字以垂直对齐的列显示，提高了可读性，这对于直观检查收敛性可能很重要。有关 f-string 和格式说明符的简要介绍，请参见 [16]。该程序将产生以下输出：

| 时间步 (dt) | 误差 (e) | e/dt |
|---|---|---|
| 0.1000000 | 2.6361347 | 26.3613 |
| 0.0500000 | 1.4063510 | 28.1270 |
| 0.0250000 | 0.7273871 | 29.0955 |
| 0.0125000 | 0.3700434 | 29.6035 |
| 0.0062500 | 0.1866483 | 29.8637 |
| 0.0031250 | 0.0937359 | 29.9955 |
| 0.0015625 | 0.0469715 | 30.0618 |
| 0.0007813 | 0.0235117 | 30.0950 |
| 0.0003906 | 0.0117624 | 30.1116 |
| 0.0001953 | 0.0058828 | 30.1200 |

在最右边一列，我们观察到误差与时间步的比值大致保持恒定。这一观察结果支持了误差与 $\Delta t$ 成正比的理论结果。在接下来的章节中，我们将对更高阶的方法进行类似的计算，以验证误差与 $\Delta t^r$ 成正比，其中 $r$ 是该方法的理论收敛阶。

为了计算数值解的误差，我们需要确定初值问题的真实解。对于上面的简单例子，这个任务很直接，因为我们知道方程的解析解。然而，对于更复杂的 ODE 问题，估计误差和收敛阶需要不同的方法。有几种替代方案，包括*制造解法*等方法，我们选择一个解函数 $u(t)$ 并解析计算其导数以确定 ODE 的右端项。一种更简单的方法通常能产生良好的结果，即使用高阶求解器和小时间步长计算一个高精度的数值解。然后，该解作为计算误差的参考。为了获得准确的误差估计，参考解必须比我们想要评估的数值解精确得多。生成参考解通常需要非常小的时间步长，并且可能需要一些计算时间，但在大多数情况下，参考解的计算时间不是一个重要问题。

### 1.6 使用 SciPy 中的 ODE 求解器

正如本书前言中提到的，有许多现成的 ODE 求解器可以直接使用，并且可以说没有必要自己实现求解器。虽然这有一定道理，但正如我们所强调的，理解这些求解器的内部工作原理是有益的，以便正确地应用和使用它们，而获得这种知识的最佳方式是自己实现求解器。然而，当我们有一个需要尽可能高效求解的特定 ODE 模型时，有几个现有的求解器可供选择。对于 Python 程序员来说，一个自然的选择可能是 *SciPy* 提供的求解器，它们已经发展成为一个健壮且相当高效的 ODE 求解器套件。SciPy 是一个全面的 Python 科学软件包，包含用于线性代数、优化、积分等各种任务的工具。⁷ 要求解初值问题，推荐的工具是 SciPy `integrate` 模块中的 `solve_ivp` 函数。以下代码演示了如何使用 `solve_ivp` 与上面介绍的 `Pendulum` 类来求解由 (1.3)-(1.4) 定义的单摆问题。我们这里假设 `Pendulum` 类存储在一个名为 `pendulum.py` 的单独文件中。

```python
from scipy.integrate import solve_ivp
import numpy as np
import matplotlib.pyplot as plt
from pendulum import Pendulum

problem = Pendulum(L = 1)
t_span = (0, 10.0)
u0 = (np.pi/4, 0)

solution = solve_ivp(problem, t_span, u0)

plt.plot(solution.t, solution.y[0,:])
plt.plot(solution.t, solution.y[1,:])
plt.legend([r'$\theta$',r'$\omega$'])
plt.show()
```

运行此代码将生成一个类似于图 1.5 的图表，我们观察到解似乎不如之前介绍的 `ForwardEuler` 求解器得到的解平滑。这种表面上的差异是由于 `solve_ivp` 求解器的性质造成的，它是一个*自适应*求解器，会自动选择时间步长以满足指定的误差容限。此容限的默认值相对较大，导致求解器使用非常少的时间步长，从而产生看起来参差不齐的解图。将图表与高精度数值解（由图 1.5 中的两条虚线曲线表示）进行比较，我们注意到在指定时间点 $t_n$ 的解相当准确。然而，这些时间点之间的线性插值影响了视觉外观。为了获得视觉上更吸引人的解，我们可以采取几种方法。例如，我们可以向函数传递一个额外的参数 `t_eval`，这是一个 NumPy 数组，包含用于评估解的所需时间点：

```python
t_eval = np.linspace(0, 10.0, 1001)
```

# 第2章
提高精度

如前所述，第1章推导的FE方法并非最精密的ODE求解器。尽管它对于本书涵盖的大多数应用提供了足够的精度，但存在其他可选方法，能提供更高的精度和稳定性，使其更适合求解具有挑战性的ODE系统。本章我们将专注于提高精度，因此主要探讨显式方法。隐式方法具有更优越的稳定性特性，更适合求解*刚性*ODE，将在第3章讨论。

在第1章中，我们证明了FE方法是一阶精度方法，这意味着数值解的误差与时间步长$\Delta t$的大小成正比。本章我们将推导更高阶的求解器，其中数值误差与$\Delta t$的更高次幂成正比。为了解释此类高阶ODE求解器的推导过程，我们将重新审视ODE系统的一般形式：

$$u' = f(t, u), \quad u(t_0) = u_0.$$

本章我们将采用一种与FE方法推导中简单地用有限差分近似导数略有不同的方法。假设我们已知时间$t_n$处的解$u_n$，我们可以通过对方程两边积分来找到时间$t_{n+1}$处的解。我们有

$$\int_{t_n}^{t_{n+1}} \frac{du}{dt} dt = \int_{t_n}^{t_{n+1}} f(t, u(t)) dt,$$

这给出了时间$t_{n+1}$处的精确解：

$$u(t_{n+1}) = u(t_n) + \int_{t_n}^{t_{n+1}} f(t, u(t)) dt. \qquad (2.1)$$

通常，无法解析计算方程(2.1)右侧的积分，因为函数$f$通常是非线性的，且函数$u(t)$是未知的。然而，我们可以使用各种数值积分技术来近似该积分。最简单的近似是设

$$f(t, u(t)) \approx f(t_n, u_n), \text{ 对于 } t_n < t < t_{n+1},$$

这意味着我们将被积函数在$t_n$到$t_n + \Delta t$的区间上近似为常数。将此选择代入(2.1)得到更新公式：

$$u_{n+1} = u_n + \Delta t f(t_n, u_n),$$

这正是第1章引入的FE方法。显然，在区间$t_n < t < t_{n+1}$上将函数$f(t_n, u_n)$近似为常数并非最精确的选择，我们将探索能导出更高阶ODE求解器的更精确近似方法。

近似一般非线性函数积分的经典方法是用多项式近似该函数，然后解析地积分该多项式。这项技术构成了数值积分中标准求积规则的基础，也已被用于推导精确的ODE求解器。构建$f(t, u)$的多项式近似已探索出两种主要思想，从而产生了两类重要的ODE求解器。第一种方法是用一个在之前时间点（如$f(t_{n-1}, u_{n-1}), f(t_{n-2}, u_{n-2}), \dots$）插值$f$的多项式来近似$f(t, u)$。这种方法产生了*多步*方法，广泛用于求解ODE。本书不涵盖多步方法，感兴趣的读者可参考文献[1,8]了解详情。第二种方法涉及在区间$t_n < t < t_{n+1}$上计算$f(t, u)$的若干中间近似值，并使用这些值来定义$f$的多项式近似。这种方法类似于数值积分中经典求积规则的推导，并导致一类称为Runge-Kutta方法的ODE求解器。这些方法有多种形式，表现出不同的精度和稳定性特性，将是第2-4章的主要焦点。

## 2.1 显式Runge-Kutta方法

如前所述，提高(2.1)中近似积分精度的一种直观方法是计算$t_n \le t_* \le t_{n+1}$范围内$f(t_*, u_*)$的几个中间近似值，并将积分计算为这些值的加权和。这种方法建立在标准数值积分技术之上，并产生了一类广泛使用的ODE求解器，称为*Runge-Kutta (RK) 方法*。RK方法最简单的例子实际上是前面讨论的FE方法，它是一个单级、一阶、显式RK方法。FE方法的另一种表述是

$k_1 = f(t_n, u_n)$,
$u_{n+1} = u_n + \Delta t k_1$.

可以看出，这与前面介绍的公式相同，将公式写成两行而非一行并没有真正的优势。然而，这种替代表述符合RK方法的典型表示，并有助于理解FE方法与更高级求解器之间的关系。中间值$k_1$在ODE文献中通常称为*级导数*。

为了将FE方法的精度提高到二阶，即误差与$\Delta t^2$成正比，我们可以采用(2.1)中积分的更精确近似。一种选择是保持$f(t, u(t))$在$t_n \le t_* \le t_{n+1}$上为常数的假设，但在区间中点而非左端点近似它。这种方法需要增加一个级：

$k_1 = f(t_n, u_n)$, (2.2)
$k_2 = f(t_n + \frac{\Delta t}{2}, u_n + \frac{\Delta t}{2} k_1)$, (2.3)
$u_{n+1} = u_n + \Delta t k_2$. (2.4)

这种方法称为显式中点法或改进的欧拉法。第一步与FE方法相同，但我们不是使用级导数$k_1$将解推进到下一步，而是用它来计算一个中间中点解

$u_{n+1/2} = u_n + \frac{\Delta t}{2} k_1$.

然后使用该解计算相应的级导数$k_2$，它作为时间$t_n + \Delta t/2$处$u$的导数的近似。最后，我们使用这个中点导数将解推进到$t_{n+1}$。

另一种二阶方法是Heun方法，也称为显式梯形法，可以通过使用梯形规则近似方程(2.1)中的积分来推导：

$k_1 = f(t_n, u_n)$, (2.5)
$k_2 = f(t_n + \Delta t, u_n + \Delta t k_1)$, (2.6)
$u_{n+1} = u_n + \frac{\Delta t}{2} (k_1 + k_2)$. (2.7)

该方法也计算两个级导数$k_1$和$k_2$。然而，请注意$k_2$的公式近似的是$t_{n+1}$处的导数，而不是中点$t_n + \Delta t/2$处的导数。然后使用$k_1$和$k_2$的平均值将解从$t_n$推进到$t_{n+1}$。

图1.5 使用SciPy `solve_ivp`函数和默认容差计算的单摆问题解。

```python
solution = solve_ivp(problem, t_span, u0, t_eval=t_eval)
```

或者，我们可以降低求解器的误差容限，例如，设置

```python
rtol = 1e-6
solution = solve_ivp(problem, t_span, u0, rtol=rtol)
```

后一种调用将相对容差`rtol`从其默认值1e-3 (0.001)降低。我们也可以使用参数`atol`调整绝对容差。此处我们不涵盖`solve_ivp`函数的所有可能参数和选项，但值得一提的是，我们也可以通过传递名为`method`的参数来更改函数使用的数值方法。例如，像这样的调用

```python
rtol = 1e-6
solution = solve_ivp(problem, t_span, u0, method='Radau')
```

将用隐式Radau ODE求解器替换默认求解器（称为`rk45`），我们将在第3章介绍该求解器。有关`solve_ivp`函数接受的参数的完整描述，我们建议参考SciPy网站上提供的在线文档。

**开放获取** 本章根据知识共享署名4.0国际许可协议（http://creativecommons.org/licenses/by/4.0/）的条款获得许可，该协议允许在任何媒介或格式中使用、共享、改编、分发和复制，只要您给予原作者和来源适当的署名，提供指向知识共享许可的链接，并注明是否进行了更改。

本章中的图像或其他第三方材料包含在本章的知识共享许可中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可中，并且您的预期用途不被法定法规允许或超出允许的使用范围，您需要直接从版权所有者获得许可。

所有RK方法都遵循与上述两种二阶方法相同的步骤：我们计算一个或多个中间值（即阶段导数），然后利用这些阶段导数的组合来推进解。方法的精度可以通过增加阶段数来提高。一个具有 $s$ 个阶段的通用RK方法可以写成

$$k_i = f(t_n + c_i \Delta t, u_n + \Delta t \sum_{j=1}^s a_{ij} k_j), \text{ for } i = 1, \dots, s \qquad (2.8)$$

$$u_{n+1} = u_n + \Delta t \sum_{i=1}^s b_i k_i. \qquad (2.9)$$

其中 $c_i, b_i, a_{ij}$（$i, j = 1, \dots, s$）是该方法特有的系数。每个RK方法都可以写成这种形式，一个方法由阶段数 $s$ 和系数的值唯一确定。

如前所述，存在多种多样的RK方法，其系数通常被选择以在给定阶段数下优化精度。虽然我们不会在此深入探讨方法的构建细节，但提及一些基本原则可能有所帮助。例如，可以证明 $b_i$ 系数必须满足 $\sum_{i=1}^s b_i = 1$ 以确保收敛性。这个条件自然地源于RK方法作为应用于方程(2.1)的数值积分器的动机。当将积分近似为加权和时，权重的总和必须等于一。另一个常见的系数约束是设置 $c_i = \sum_{j=1}^s a_{ij}$。虽然这不是严格必要的，但这个约束可以简化方法的推导，并且与我们将阶段导数 $k_i$ 解释为在时间 $t_n + c_i \Delta t$ 处对右端项 $f(t, u)$ 的近似相一致。在实现新的求解器时，很容易在系数值中引入错误，因此包含测试来验证系数是否满足最基本的条件可能是有用的。可以推导出系数必须满足的通用*阶条件*，以使方法达到给定的阶，详见[1,8]。在本章中，我们专门考虑显式Runge-Kutta（ERK）方法，这意味着对于 $j \ge i$，$a_{ij} = 0$。可以证明，一个具有 $s$ 个阶段的ERK方法的阶 $p$ 满足 $p \le s$，并且对于 $p \ge 5$，其上界为 $p \le s - 1$。然而，后一个上界是否严格仍然未知，对于非常高阶的方法，它可能更严格。例如，所有已知的 $p = 8$ 的方法至少有十一个阶段，并且尚不清楚是否存在具有九个或十个阶段的八阶方法。

在ODE文献中，方法系数通常以*Butcher表*的形式给出，它提供了任何RK方法的简洁表示。Butcher表只是所有方法系数的规范，对于一个通用的RK方法，它写作

## 2.1 显式Runge-Kutta方法

$$\begin{array}{c|cccc}
c_i & a_{11} & \cdots & a_{1s} \\
\vdots & \vdots & & \vdots \\
c_s & a_{s1} & \cdots & a_{ss} \\
\hline & b_1 & \cdots & b_s
\end{array}$$

上述讨论的三种方法（FE、显式中点法和Heun方法）的Butcher表分别为

$$\begin{array}{c|c}
0 & 0 \\
\hline & 1
\end{array}, \quad \begin{array}{c|cc}
0 & 0 & 0 \\
1/2 & 1/2 & 0 \\
\hline & 0 & 1
\end{array}, \quad \begin{array}{c|cc}
0 & 0 & 0 \\
1 & 1 & 0 \\
\hline & 1/2 & 1/2
\end{array},$$

为了掌握Butcher表的概念，最好练习将这三个表中的系数代入方程(2.8)-(2.9)，并验证是否得到了相应方法的正确公式。作为一个高阶方法的例子，我们可以考虑“原始”Runge-Kutta方法，这是一个四阶、四阶段的方法，定义为

$$\begin{array}{c|cccc}
0 & 0 & 0 & 0 & 0 \\
1/2 & 1/2 & 0 & 0 & 0 \\
1/2 & 0 & 1/2 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 \\
\hline & 1/6 & 1/3 & 1/3 & 1/6
\end{array},$$

它给出的公式为

$$k_1 = f(t_n, u_n), \tag{2.10}$$
$$k_2 = f\left(t_n + \frac{\Delta t}{2}, u_n + \frac{\Delta t}{2}k_1\right), \tag{2.11}$$
$$k_3 = f\left(t_n + \frac{\Delta t}{2}, u_n + \frac{\Delta t}{2}k_2\right), \tag{2.12}$$
$$k_4 = f(t_n + \Delta t, u_n + \Delta t k_3), \tag{2.13}$$
$$u_{n+1} = u_n + \frac{\Delta t}{6}(k_1 + 2k_2 + 2k_3 + k_4). \tag{2.14}$$

如前所述，本章讨论的所有方法都是显式方法，这意味着对于 $j \geq i$，$a_{ij} = 0$。仔细检查方程(2.10)-(2.14)或通用公式(2.8)，我们观察到这个条件意味着每个阶段导数 $k_i$ 仅依赖于先前计算的阶段导数。因此，所有 $k_i$ 都可以使用显式公式顺序计算。相比之下，对于隐式RK方法，对于某些 $j \geq i$，$a_{ij} \neq 0$。如方程(2.8)所示，计算 $k_i$ 的公式将在右端项中包含 $k_i$，作为函数 $f$ 的参数的一部分。因此，需要求解方程来计算阶段导数，并且由于 $f$ 通常是非线性的，我们需要使用迭代求解器（如牛顿法）来求解这些方程。这些步骤使得隐式RK方法的实现更复杂，并且每个时间步的计算成本更高，但它们也比显式方法更稳定，并且对于某些类别的ODE表现更好。我们将在第3章介绍隐式RK方法。

## 2.2 Runge-Kutta方法的类层次结构

我们现在希望将RK方法实现为类，类似于上面介绍的FE类。在检查 `ForwardEuler` 类时，我们可能会注意到大部分代码对所有ODE求解器都是通用的，并非FE方法所特有。例如，我们总是需要创建一个数组来存储解，并且使用for循环的通用求解方法对所有方法都是一样的。方法之间的唯一区别在于如何将解从一个时间步推进到下一个时间步。回想面向对象编程的思想，很明显，类层次结构是实现这样一组ODE求解器的合适结构。这种方法允许我们将公共代码合并到一个超类（基类）中，并使用继承来避免代码重复。超类可以处理ODE求解器的大部分管理步骤，例如

- 存储解 $u_n$ 和时间点 $t_n$，$k = 0, 1, 2, ..., n$
- 存储右端项函数 $f(t, u)$
- 存储并应用初始条件
- 运行所有时间步的循环

为了解决这些方面，我们可以引入一个名为 `ODESolver` 的超类，并在子类中实现特定于方法的细节。这正是我们为什么在 `advance` 方法中隔离执行单步的代码，因为它成为子类中唯一需要实现的方法。超类的实现可以与之前介绍的 `ForwardEuler` 类非常相似：

```python
import numpy as np

class ODESolver:
    def __init__(self, f):
        # Wrap user's f in a new function that always
        # converts list/tuple to array (or let array be array)
        self.model = f
        self.f = lambda t, u: np.asarray(f(t, u), float)

    def set_initial_condition(self, u0):
        if np.isscalar(u0):          # scalar ODE
            self.neq = 1             # no of equations
            u0 = float(u0)
        else:                        # system of ODEs
            u0 = np.asarray(u0)
            self.neq = u0.size          # no of equations
        self.u0 = u0

    def solve(self, t_span, N):
        """Compute solution for t_span[0] <= t <= t_span[1],
        using N steps."""
        t0, T = t_span
        self.dt = (T - t0) / N
        self.t = np.zeros(N + 1)  # N steps ~ N+1 time points
        if self.neq == 1:
            self.u = np.zeros(N + 1)
        else:
            self.u = np.zeros((N + 1, self.neq))

        msg = "Please set initial condition before calling solve"
        assert hasattr(self, "u0"), msg

        self.t[0] = t0
        self.u[0] = self.u0

        for n in range(N):
            self.n = n
            self.t[n + 1] = self.t[n] + self.dt
            self.u[n + 1] = self.advance()
        return self.t, self.u

    def advance(self):
        raise NotImplementedError(
            "Advance method is not implemented in the base class")
```

需要注意的是，`ODESolver` 被设计为一个纯超类，`advance` 方法的实现留给子类。为了清晰地传达这个类的抽象性质，我们包含了一个 `advance` 方法，当它被调用时会引发 `NotImplementedError`。如果尝试创建 `ODESolver` 的实例并将其用作独立的求解器，那么在 `self.u[n + 1] = self.advance()` 这一行会发生错误。完全省略 `advance` 的定义也会导致同一行的错误，但这种情况下错误信息会是不太有用的 `AttributeError`。通过引发 `NotImplementedError`，它明确地向任何阅读或使用代码的人表明这种行为是有意为之的，并且特定的功能旨在在子类中实现。值得一提的是，在Python中有其他方法可以明确 `ODESolver` 类的抽象性质，例如使用 `abc` 模块（代表“Abstract Base Class”）。然而，虽然这个解决方案可能被认为更现代，但我们决定在这里不使用它，以保持代码简单和紧凑。

有了超类，`ForwardEuler` 子类的实现就变得非常简单：

```python
class ForwardEuler(ODESolver):
    def advance(self):
```

类似地，显式中点法和四阶RK法可以作为子类，每个类实现一个单一的方法：

```python
class ExplicitMidpoint(ODESolver):
    def advance(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        dt2 = dt / 2.0
        k1 = f(t[n], u[n])
        k2 = f(t[n] + dt2, u[n] + dt2 * k1)
        return u[n] + dt * k2

class RungeKutta4(ODESolver):
    def advance(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        dt2 = dt / 2.0
        k1 = f(t[n], u[n])
        k2 = f(t[n] + dt2, u[n] + dt2 * k1)
        k3 = f(t[n] + dt2, u[n] + dt2 * k2)
        k4 = f(t[n] + dt, u[n] + dt * k3)
        return u[n] + (dt / 6.0) * (k1 + 2 * k2 + 2 * k3 + k4)
```

这些类的使用方式与第1.3节介绍的FE类几乎相同。考虑与上面相同的简单ODE：$u' = u$，$u(0) = 1$，$t \in [0,3]$，$\Delta t = 0.5$，代码如下：

```python
import numpy as np
import matplotlib.pyplot as plt
from ODESolver import ForwardEuler, ExplicitMidpoint, RungeKutta4

def f(t, u):
    return u

t_span = (0, 3)
N = 6

fe = ForwardEuler(f)
fe.set_initial_condition(u0=1)
t1, u1 = fe.solve(t_span, N)
plt.plot(t1, u1, label='Forward Euler')

em = ExplicitMidpoint(f)
em.set_initial_condition(u0=1)
t2, u2 = em.solve(t_span, N)
plt.plot(t2, u2, label='Explicit Midpoint')

rk4 = RungeKutta4(f)
rk4.set_initial_condition(u0=1)
t3, u3 = rk4.solve(t_span, N)
plt.plot(t3, u3, label='Runge-Kutta 4')

# plot the exact solution in the same plot
time_exact = np.linspace(0, 3, 301)
plt.plot(time_exact, np.exp(time_exact), label='Exact')
plt.title('RK solvers for exponential growth, $\Delta t = 0.5$')
plt.xlabel('$t$')
plt.ylabel('$u(t)$')
plt.legend()
plt.show()
```

这段代码将使用三种不同的方法求解同一个简单方程，并将解绘制在同一窗口中，如图2.1所示。为了强调方法之间精度的差异，我们设置了N = 6，导致时间步长非常大（$\Delta t = 0.5$）。

![](img/13b31252938b8cb8388cc42388dd3d65_42_0.png)

**图 2.1** 指数增长问题的数值解，分别使用**ForwardEuler**、**ImplicitMidpoint**和**RungeKutta4**计算。所有求解器均使用$\Delta t = 0.5$，以突出精度差异。

## 2.3 测试求解器

在第1章中，我们演示了如何计算数值解的误差，特别是如何验证误差是否符合理论收敛性预测。此类测试对于验证ODE求解器的正确实现极其有价值，并且可以轻松扩展到更高阶的求解器。例如，以下代码定义了一个包含三个不同求解器类及其理论阶数的字典，并使用所有三种求解器求解简单的指数ODE。

```python
from ODESolver import *
import numpy as np

def rhs(t, u):
    return u

def exact(t):
    return np.exp(t)

solver_classes = [(ForwardEuler,1), (Heun,2),
                  (ExplicitMidpoint,2), (RungeKutta4,4)]

for solver_class, order in solver_classes:
    solver = solver_class(rhs)
    solver.set_initial_condition(1.0)

    T = 3.0
    t_span = (0, T)
    N = 30
    print(f'{solver_class.__name__}, order = {order}')
    print(f'Time step (dt)   Error (e)    e/dt**{order}')
    for _ in range(10):
        t, u = solver.solve(t_span, N)
        dt = T / N
        e = abs(u[-1] - exact(T))
        if e < 1e-13:  # break if error is close to machine precision
            break
        print(f'{dt:<14.7f}  {e:<12.7f}  {e/dt**order:5.4f}')
        N = N * 2
```

这段代码与第1.5节中的FE收敛测试几乎相同，唯一的区别是我们遍历了一个包含四种方法类及其对应阶数的元组列表。输出也与之前的版本相似，但现在对所有四种求解器重复进行。内置类属性`__name__`用于提取并打印每个求解器的名称。显示三列，分别代表时间步长$\Delta t$、时间$t = 3.0$时的误差$e$，以及最后的$e/\Delta t^p$，其中$p$是方法的阶数。输出与前两种方法的预期值相符，因为最右列的数字近似恒定，证实误差确实与$\Delta t^p$成正比。然而，对于四阶RK方法的输出部分，看起来像这样：

```
RungeKutta4 order = 4
Time step (dt)    Error (e)    e/dt**4
0.10000000        0.0000462    0.4620
0.05000000        0.0000030    0.4817
0.02500000        0.0000002    0.4918
0.01250000        0.0000000    0.4969
0.00625000        0.0000000    0.4995
0.00312500        0.0000000    0.5006
0.00156250        0.0000000    0.5025
0.00078130        0.0000000    0.5436
0.00039060        0.0000000    5.1880
0.00019530        0.0000000    102.5391
```

我们看到$e/\Delta t^p$的值在一段时间内保持近似恒定，这与方法的收敛阶一致。然而，对于非常小的$\Delta t$值，这些值开始增加。这种行为在收敛测试中并不少见，尤其是对于高阶方法，这是由计算机上数字表示的有限精度引起的。当数值误差变小并接近机器精度（$\approx 10^{-16}$）时，舍入误差开始主导总误差，导致收敛性丧失。

检查ODE求解器实现的方法有很多。一种方法是考虑一个更简单的ODE，其中右端是常数，即$u'(t) = f(t, u) = C$。这个简单ODE的解由$u(t) = Ct + u_0$给出，其中$u_0$是初始条件。本书讨论的所有数值方法都将精确捕捉到这个解，我们可以编写一个通用的测试函数来利用这一点：

```python
def test_exact_numerical_solution():
    solver_classes = [ForwardEuler, Heun,
                      ExplicitMidpoint, RungeKutta4]
    a = 0.2
    b = 3

    def f(t, u):
        return a

    def u_exact(t):
        """Exact u(t) corresponding to f above."""
        return a * t + b

    u0 = u_exact(0)
    T = 8
    N = 10
    tol = 1E-14
    t_span = (0, T)
    for solver_class in solver_classes:
        solver = solver_class(f)
        solver.set_initial_condition(u0)
        t, u = solver.solve(t_span, N)
        u_e = u_exact(t)
        max_error = abs((u_e - u)).max()
        msg = f'{solver_class.__name__} failed, error={max_error}'
        assert max_error < tol, msg
```

与下面说明的收敛检查类似，这段代码将遍历所有求解器类，求解简单的ODE，并检查结果误差是否在指定的容差范围内。

这里展示的两种验证求解器实现的方法都有一定的局限性。最重要的是，它们都求解非常简单的ODE，代码中可能引入的错误只有在处理更复杂的问题时才会显现。然而，这里介绍的方法具有简单性和通用性的优点，可以应用于任何新实现的ODE求解器类。许多常见的实现错误，例如在RK方法中错误指定单个参数，在求解这些简单问题时通常也会变得明显。因此，这些方法可以提供实现是否正确的初步指示，如果需要，可以随后进行更广泛的测试。

**开放获取** 本章根据知识共享署名4.0国际许可协议（http://creativecommons.org/licenses/by/4.0/）的条款进行许可，该协议允许在任何媒体或格式中使用、共享、改编、分发和复制，只要您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。

本章中的图像或其他第三方材料包含在本章的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可协议中，并且您的预期用途不受法定法规允许或超出允许的使用范围，您需要直接从版权所有者获得许可。

![](img/13b31252938b8cb8388cc42388dd3d65_45_0.png)

## 第三章
刚性常微分方程组的稳定求解器

在上一章中，我们介绍了显式龙格-库塔（ERK）方法，并展示了如何将其作为Python类的层次结构来实现。对于大多数常微分方程组，用高阶ERK方法替代简单的前向欧拉方法，将显著减少达到指定精度所需的时间步数。此外，由于每个时间步的额外开销被减少的步数所抵消，这通常会缩短计算时间。然而，存在一类被称为*刚性*的常微分方程组，其中所有ERK方法都需要非常小的时间步长，任何增大的尝试都会导致虚假振荡和可能的解发散。刚性常微分方程组对显式方法构成了挑战，而隐式求解器（如隐式龙格-库塔（IRK）方法）能更好地处理这类问题。IRK方法非常适合刚性问题，在处理具有挑战性的问题时，可以大幅减少计算时间。

## 3.1 刚性常微分方程组与稳定性

一个著名的刚性常微分方程组例子是范德波尔方程，它可以写成如下形式的初值问题：

$$y'_1 = y_2, \quad y_1(0) = 1, \quad (3.1)$$
$$y'_2 = \mu(1 - y_1^2)y_2 - y_1, \quad y_2(0) = 0. \quad (3.2)$$

这里，参数 $\mu$ 是一个常数，决定了系统的性质，包括其“刚度”。当 $\mu = 0$ 时，该问题是一个简单的振荡器，具有解析解 $y_1 = \cos(t), y_2 = \sin(t)$。然而，对于非零的 $\mu$ 值，解表现出更为复杂的行为。以下代码实现了该系统，并使用 `ODESolver` 类层次结构中的 `ForwardEuler` 子类对其进行求解。

```python
from ODESolver import *
import numpy as np
import matplotlib.pyplot as plt

class VanderPol:
    def __init__(self, mu):
        self.mu = mu

    def __call__(self, t, u):
        du0 = u[1]
        du1 = self.mu * (1 - u[0]**2) * u[1] - u[0]
        return du0, du1

model = VanderPol(mu=1)

solver = ForwardEuler(model)
solver.set_initial_condition([1, 0])

t,u = solver.solve(t_span=(0, 20), N=1000)

plt.plot(t, u)
plt.show()
```

图3.1展示了 $\mu = 0, 1$ 和 5 时范德波尔方程的解。当参数 $\mu$ 设置得更高时，例如 $\mu = 50$，在给定的时间步长（$\Delta t = 0.02$）下，解会发散（变得不稳定）。虽然使用更精确的ERK方法代替FE方法可能会带来一些改善，但并不能显著解决问题。减小时间步长确实有帮助，但由此产生的计算时间可能相当可观。在这个问题中，时间步长是由稳定性要求而非期望精度决定的，选择一个比之前讨论的ERK方法更稳定的求解器可能会带来显著的好处。

在介绍更稳定的求解器之前，更详细地审视观察到的稳定性问题是很有用的。为什么范德波尔模型的解在 $\mu$ 值较大时会显著恶化？更一般地说，使常微分方程组具有刚性的性质是什么？为了解决这些问题，从一个比范德波尔模型更简单的问题入手是有益的。例如，考虑一个称为达尔奎斯特测试方程的简单初值问题：

$u' = \lambda u, \quad u(0) = 1, \qquad (3.3)$

其中 $\lambda$ 可以是复数。$^1$ 当 $\lambda = 1$ 时，它对应于我们之前讨论的简单指数增长问题。然而，在本章中

> $^1$注意，本书中求解器的实现不支持求解复数 $\lambda$ 的此常微分方程。然而，在稳定性分析中考虑复数值仍然很重要，因为对于常微分方程组，相关值是右端函数的*特征值*，这些特征值可能是复数。

![](img/13b31252938b8cb8388cc42388dd3d65_48_0.png)

我们主要关注实部为负的 $\lambda$ 值，即满足 $\Re(\lambda) < 0$ 的实数或复数 $\lambda$ 值。在这种情况下，方程 (3.3) 的解随时间衰减并保持稳定。然而，我们将发现数值解并不总是能保持这种稳定性。

根据文献 [1] 中的定义，如果 $\lambda$ 的实部满足

$$b\Re(\lambda) \ll -1,$$

则我们将问题 (3.3) 在区间 $[0, b]$ 上归类为刚性问题。

对于更一般的非线性问题，例如 (3.1)-(3.2) 中的范德波尔模型，系统的刚性由局部雅可比矩阵 $J$ 的特征值 $\lambda_i$ 决定，该矩阵是右端函数 $f$ 的偏导数矩阵。雅可比矩阵定义为

$$J_{ij} = \frac{\partial f_i(t, y)}{\partial y_j},$$

如果

$$b \min_i \Re(\lambda_i) \ll -1,$$

则该问题在区间 $[0, b]$ 上被认为是刚性的。

这些定义强调了问题的刚性不仅取决于常微分方程本身，还取决于解区间的长度 $(b)$，这可能看起来有些令人惊讶。为了理解为什么感兴趣的区间很重要，让我们考虑方程 (3.3)。如果 $\lambda$ 是一个很大的负数，我们需要选择一个小的 $\Delta t$ 来保持显式求解器的稳定性，我们将在后面更详细地讨论这一点。然而，如果我们的目标是在一个非常小的时间区间内求解方程，即 $b$ 很小，那么使用小的 $\Delta t$ 就不是问题，并且根据上述定义，该问题将不再被视为刚性问题。除了这些定义，常微分方程文献还提供了更实用的刚性定义。例如，如果保持显式方法稳定性所需的时间步长远小于精度要求所规定的时间步长，则该方程通常被归类为刚性方程 [1,2]。关于刚性常微分方程组的更全面讨论，请参考 [1,9]。

方程 (3.3) 是*线性稳定性分析*的基础，这是一种用于分析和理解常微分方程求解器稳定性的有价值的技术。该方程的解由 $u(t) = e^{\lambda t}$ 给出，如果 $\lambda$ 具有正实部，则该解会快速增长。因此，我们主要关注 $\Re(\lambda) < 0$ 的情况，此时解析解是稳定的，但我们的求解器选择可能会引入*数值不稳定性*。当FE方法应用于 (3.3) 时，我们得到更新公式

$$u_{n+1} = u_n + \Delta t \lambda u_n = u_n(1 + \Delta t \lambda),$$

对于第一步，初始条件为 $u(0) = 1$，我们有

$$u_1 = 1 + \Delta t \lambda. \tag{3.4}$$

当 $\Re(\lambda) < 0$ 时，解析解呈指数衰减，自然要指数值解单调递减。这导致要求 $|1 + \Delta t \lambda| \le 1$。当 $\lambda$ 是负实数时，时间步长必须满足 $\Delta t \le -2/\lambda$ 以确保稳定性。重要的是要注意，满足此稳定性标准并不一定保证高度精确的解；数值解可能表现出振荡，并与精确解有显著差异。然而，通过选择满足稳定性标准的 $\Delta t$，我们确保解（连同任何虚假振荡或其他数值伪影）随时间衰减。

我们观察到 (3.4) 的右端包含了关于FE方法稳定性的关键信息。该表达式通常被称为该方法的*稳定性函数*或*放大因子*，通常写作

$$R(z) = 1 + z.$$

为了使FE方法稳定，所有 $\lambda \Delta t$ 的值必须满足 $|R(\lambda \Delta t)| < 1$。复平面上满足此条件的 $\lambda \Delta t$ 值区域被称为该方法的*绝对稳定区域*或其*稳定区域*。FE方法的稳定区域如图3.2左图所示，呈圆形。

中心位于$(-1,1)$，半径为1。显然，如果$\lambda \ll 0$，要求$\lambda \Delta t$位于此圆内，对$\Delta t$的选择限制相当严格。

![](img/13b31252938b8cb8388cc42388dd3d65_50_0.png)

**图 3.2** 显式龙格-库塔方法的稳定性区域。从左至右：前向欧拉法、显式中点法以及由(2.10)-(2.14)给出的四阶方法。

我们可以轻松地将线性稳定性分析扩展到第2章介绍的其他显式RK方法。例如，将(2.2)-(2.4)给出的显式中点法的单步应用于(3.3)，得到

$$u(\Delta t) = 1 + \lambda \Delta t + \frac{(\Delta t \lambda)^2}{2},$$

我们确定该方法的稳定性函数为

$$R(z) = 1 + z + \frac{z^2}{2}.$$

相应的稳定性区域如图3.2中间面板所示。对于(2.10)-(2.14)定义的四阶RK方法，相同的步骤得到稳定性函数

$$R(z) = 1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \frac{z^4}{24},$$

其稳定性区域如图3.2右侧面板所示。我们观察到，这些高阶RK方法的稳定性区域略大于FE方法。然而，差异并不大，并且当同时考虑每个时间步的计算成本时，对于时间步长受稳定性控制的问题，FE方法通常更优。

可以证明，一个$s$阶段显式RK方法的稳定性函数总是次数$\le s$的多项式，并且很容易验证，由这样的多项式定义的稳定性区域永远不会很大。为了显著改善这种情况，我们需要用隐式RK方法替换迄今为止讨论的显式方法。

## 3.2 用于稳定性的隐式方法

鉴于方程(3.3)对于所有实部为负的$\lambda$值都是稳定的，自然地寻找具有相同稳定性的数值方法。这意味着该方法的稳定性域覆盖整个复平面的左半平面，或者换句话说，其稳定性函数$|R(z)| \le 1$，只要$\Re(z) \le 0$。这个性质被称为$A$-稳定性。如上所述，显式RK方法的稳定性函数总是一个多项式，没有多项式能满足对所有$z < 0$都有$|R(z)| < 1$。因此，不存在A-稳定的显式RK方法。一个更强的稳定性要求可以由以下事实激发：对于$\lambda \ll 0$，(3.3)的解衰减非常快。合理地期望数值解具有相同的行为，这导致要求当$z \to -\infty$时$|R(z)| \to 0$。这个性质被称为*刚性衰减*，表现出刚性衰减的A-稳定方法被称为$L$-稳定方法。更多细节，读者可以参考[1,9]。

最简单的隐式RK方法是后向欧拉（BE）方法，其推导方式与FE方法完全相同，即用简单的有限差分近似导数。与FE方法的唯一区别是右端项在步$n+1$而非步$n$处求值。对于一般的常微分方程（ODE），我们有

$$\frac{u_{n+1} - u_n}{\Delta t} = f(t_{n+1}, u_{n+1}),$$

如果我们重新排列各项，得到

$$u_{n+1} - \Delta t f(t_{n+1}, u_{n+1}) = u_n. \tag{3.5}$$

尽管推导过程与FE方法相似，但存在根本区别。在BE方法中，未知变量$u_{n+1}$作为右端函数$f(t, u)$的参数出现。因此，对于非线性$f$，(3.5)变成了一个非线性代数方程，必须求解该方程以确定$u_{n+1}$，而不是像FE方法那样有一个显式的更新公式。这个要求使得隐式方法比显式方法更难实现，并且它们往往需要更多的每时间步计算。然而，正如我们稍后将展示的，隐式求解器优越的稳定性特性仍然使它们更适合刚性问题。

我们将在下面的3.3节考虑隐式求解器的实现，但让我们首先使用前面介绍的线性稳定性分析来检查BE方法和其他隐式RK求解器的稳定性。将BE方法应用于(3.3)得到

$$u_{n+1}(1 - \Delta t \lambda) = u_n$$

对于第一步，$u(0) = 1$，我们得到

$$u_1 = \frac{1}{1 - \Delta t \lambda}$$

因此，BE方法的稳定性函数是$R(z) = 1/(1 - z)$，其相应的稳定性域如图3.3左侧面板所示。该方法对于所有位于复平面中以(1,0)为中心、半径为1的圆之外的$\lambda \Delta t$选择都是稳定的。这证实了BE方法是一种高度稳定的方法。它既是A-稳定的，因为其稳定性域覆盖整个复平面的左半平面；也是L-稳定的，因为稳定性函数满足当$\Re(z) \to -\infty$时$R(z) \to 0$。

BE方法符合第2章(2.8)-(2.9)定义的通用RK框架，具有单阶段（$s = 1$），且$a_{11} = b_1 = c_1 = 1$。类似于第2章讨论的FE方法，我们可以稍微重新表述该方法，引入阶段导数并强调其与RK族的联系：

$$k_1 = f(t_n + \Delta t, u_n + \Delta t k_1), \tag{3.6}$$
$$u_{n+1} = u_n + \Delta t k_1. \tag{3.7}$$

前面提到的显式中点法和梯形法也有其隐式对应方法。隐式中点法由下式给出

$$k_1 = f(t_n + \Delta t/2, u_n + k_1 \Delta t/2), \tag{3.8}$$
$$u_{n+1} = u_n + \Delta t k_1, \tag{3.9}$$

而隐式梯形法，或称Crank-Nicolson方法，由下式给出

$$k_1 = f(t_n, u_n), \tag{3.10}$$
$$k_2 = f(t_n + \Delta t, u_n + \Delta t k_2), \tag{3.11}$$
$$u_{n+1} = u_n + \frac{\Delta t}{2}(k_1 + k_2). \tag{3.12}$$

![](img/13b31252938b8cb8388cc42388dd3d65_53_0.png)

**图 3.3** 后向欧拉法（左）以及隐式中点法和梯形法（右）的稳定性区域。

请注意，Crank-Nicolson的这种表述并不常见，可以通过消除阶段导数并用$u_n$和$u_{n+1}$来定义该方法来简化。然而，(3.10)-(3.12)中给出的表述突出了其隐式RK特性。这些方法的隐式性质从公式中显而易见，因为其中一个阶段导数必须通过求解涉及非线性函数$f$的方程来找到，而不是使用显式更新公式。这三种方法的Butcher表分别为

$$\frac{1|1}{|1}, \quad \frac{1/2|1/2}{|1}, \quad \frac{0|}{1|0\quad 1}, \quad \frac{|1/2\quad 1/2}{} \qquad (3.13)$$

从左到右依次对应后向欧拉法、隐式中点法和隐式梯形法。

隐式中点法和隐式梯形法共享相同的稳定性函数，由$R(z) = (2+z)/(2-z)$给出。相应的稳定性域覆盖复平面的整个左半平面，如图3.3右侧面板所示。因此，隐式中点法和梯形法都是A-稳定方法。然而，由于当$z \to -\infty$时$R(z) \to 1$，这些方法缺乏刚性衰减，因此不是L-稳定的。一般来说，隐式RK方法的稳定性函数是有理函数，即由下式给出

$$R(z) = \frac{P(z)}{Q(z)},$$

其中$P, Q$是次数至多为$s$的多项式。这与显式方法的稳定性函数形成对比，后者总是次数至多为$s$的多项式，如上文3.1节所述。

上述隐式方法的精度可以使用泰勒级数展开轻松确定，如1.5节所述，以确认后向欧拉方法是一阶精度方法，而隐式中点法和梯形法都是二阶精度方法。值得注意的是，虽然具有$s$个阶段的显式龙格-库塔方法的精度阶数$p \le s$，但隐式方法在选择系数$a_{ij}$方面提供了更大的灵活性，可能在给定阶段数下实现更高的精度。事实上，隐式RK方法可达到的最大阶数是$p = 2s$，对于$s = 1$且$p = 2$的隐式中点法就是这种情况。更高级的隐式RK方法将在后面探讨，但首先，让我们检查迄今为止引入的方法的实现。

## 3.3 实现隐式龙格-库塔方法

在上一节中，我们强调了隐式方法优越的稳定性和通常更高的精度。在讨论之后，人们可能会质疑为什么IRK求解器不是所有ODE问题的默认选择。答案在于它们是隐式的，因此阶段导数是通过非线性方程而非显式公式定义的。这一事实使方法的实现变得复杂，并增加了每个时间步的计算成本。由于这种计算开销，显式求解器通常对非刚性问题更有效，而隐式求解器主要适用于刚性ODE。

对于标量ODE，使用牛顿法求解(3.5)或(3.8)等方程通常不会太困难。然而，当处理ODE系统时，任务变得更加复杂，因为我们需要求解耦合的非线性方程组。将牛顿法应用于方程组涉及在每次迭代中求解一个线性方程组，这为求解这些系统提供了多种可能的方法，以及其他可以调整以优化性能的求解器选择和参数。在本文中，我们的重点主要是理解IRK求解器的基本概念，我们将不深入探讨性能优化的细节。因此，我们的实现将基于SciPy的内置方程求解器。我们将从后向欧拉法是最简单的隐式方法，但我们将保持实现的通用性，以便轻松扩展到更高级的隐式方法。关于求解器优化和提升计算性能的选择，感兴趣的读者可以参考文献 [1,9]。

在考察第2章介绍的 ODESolver 类时，我们可以观察到，龙格-库塔方法中涉及的许多管理任务对于隐式和显式方法都是相同的。具体来说，解数组的初始化和推进解的 for 循环保持不变。然而，从一步推进到下一步的方式则有显著不同。因此，在现有的类层次结构中实现隐式求解器是方便的，并让 ODESolver 父类处理求解器初始化和主求解循环的任务。第2章介绍的不同显式方法是通过 advance 方法的不同实现来完成的。我们可以对隐式方法采用相同的方法，但由于隐式方法的每一步涉及更多操作，引入几个额外的方法是有用的。例如，后向欧拉法的一个简洁实现可能如下所示：

```python
from ODESolver import *
from scipy.optimize import root

class BackwardEuler(ODESolver):
    def stage_eq(self, k):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        return k - f(t[n] + dt, u[n] + dt * k)

    def solve_stage(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        k0 = f(t[n], u[n])
        sol = root(self.stage_eq, k0)
        return sol.x

    def advance(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        k1 = self.solve_stage()
        return u[n] + dt * k1
```

与第2章介绍的显式求解器相比，我们在 BackwardEuler 类中引入了两个额外的方法。第一个方法 `stage_eq(self, k)` 是公式 (3.6) 的 Python 实现，它定义了阶段导数的非线性方程。该方法以阶段导数 k 作为输入，并返回公式 (3.6) 的残差。这种表述使我们能够有效地使用 SciPy 的非线性方程求解器。阶段导数方程的实际求解在 `solve_stage` 方法中处理。该方法首先计算阶段导数的初始猜测值 k0，然后将此猜测值和函数 `stage_eq` 传递给 SciPy 的 `root` 函数来求解方程。`root` 函数是求解形如 $g(x) = 0$ 的非线性方程的通用工具，我们将其应用于求解阶段方程 $k_1 - f(t_n + \Delta t, u_n + \Delta t k_1) = 0$。该函数返回一个 `OptimizeResult` 类的对象，其中包含解作为属性 `x`，以及许多其他包含求解过程信息的属性。关于 `OptimizeResult` 和 `root` 函数的更多细节，我们参考 SciPy 文档。

![使用前向和后向欧拉法（$\Delta t = 0.04$）求解 $\mu = 10$ 的 Van der Pol 模型的解。](img/13b31252938b8cb8388cc42388dd3d65_56_0.png)

**图 3.4** 使用前向和后向欧拉法（$\Delta t = 0.04$）求解 $\mu = 10$ 的 Van der Pol 模型的解。

我们可以通过重新审视之前讨论的 Van der Pol 方程来展示 BE 方法的优越稳定性。例如，设置 $\mu = 10$，并使用 FE 和 BE 方法求解模型，得到如图 3.4 所示的图。顶部面板显示了使用 SciPy `solve_ivp` 求解器在非常低的容差（`rtol=1e-10`）下计算的参考解。中间面板显示了 FE 在 $\Delta t = 0.04$ 时产生的解，其中一个解分量显示出明显的振荡。尝试进一步增加该方法的时间步长会导致解发散。另一方面，底部面板展示了使用 BE 获得的解，它明显更稳定，但仍然偏离顶部面板中的参考解。使用 BE 方法，进一步增加时间步长仍然会产生稳定的解，尽管它会偏离精确解更远。这个简单的实验突显了在求解具有挑战性的常微分方程组时，同时考虑精度和稳定性的重要性。²

正如我们在第2章对显式方法所做的那样，可以重用 **BackwardEuler** 类的代码来实现其他求解器。为了便于在大量隐式求解器中广泛重用代码，需要对代码进行轻微修改，这将在下一节中讨论。然而，值得注意的是，像 Crank-Nicolson 方法这样的简单求解器可以通过对 **BackwardEuler** 类进行最小的修改来实现。该类实现可能类似于以下内容：

```python
class CrankNicolson(BackwardEuler):
    def advance(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        k1 = f(t[n], u[n])
        k2 = self.solve_stage()
        return u[n] + dt / 2 * (k1 + k2)
```

在这个实现中，我们利用了 Crank-Nicolson 中的阶段 $k_1$ 是显式的，不需要求解方程这一事实。另一方面，虽然 $k_2$ 的定义与后向欧拉法中的 $k_1$ 相同。因此，我们可以直接重用 **stage_eq** 和 **solve_stage** 方法，只需要重新实现 **advance** 方法。虽然这种 Crank-Nicolson 方法的紧凑实现允许代码重用，但可以说它违反了面向对象编程的一个常见原则。子类化和继承代表了一种“是一个”关系，这意味着 **Crank-Nicolson** 类的实例也是 **BackwardEuler** 类的实例。虽然这在程序中运行良好，并且便于代码重用，但它并不是这两种数值方法之间关系的正确表示。这两种方法都属于隐式龙格-库塔求解器的范畴，但 Crank-Nicolson 方法并不是 BackwardEuler 的特例。在接下来的几节中，我们将介绍另一种反映这种关系的类层次结构，并能够使用公式 (2.8)-(2.9) 中的通用形式紧凑地实现龙格-库塔方法。

## 3.4 高阶隐式方法

与第2章讨论的 ERK 方法类似，IRK 方法的精度可以通过增加阶段数来提高。然而，对于隐式方法，我们在选择参数 $a_{ij}$ 方面有更大的灵活性，这种选择会影响方法的精度和计算复杂度。在本节中，我们将探讨 IRK 方法的两个主要分支：*全隐式*方法和*对角隐式*方法。这两类方法都被广泛使用，各有其优点和缺点。

### 3.4.1 全隐式龙格-库塔方法

龙格-库塔方法最一般的形式被称为全隐式方法或 FIRK 方法。这些求解器由公式 (2.8)-(2.9) 定义，其中所有系数 $a_{ij}$（可能）非零。当一个方法有多个阶段时，这种表述意味着所有阶段导数都依赖于所有其他阶段导数，因此我们需要通过求解一个非线性方程组来一次性确定它们。这个操作相当昂贵，但回报是 FIRK 方法在给定阶段数下具有优越的稳定性和精度。一个具有 $s$ 个阶段的 FIRK 方法的阶数最高可达 $2s$，这在公式 (3.8)-(3.9) 的隐式中点法中就是这种情况。

许多流行的 FIRK 方法基于将标准数值积分求积方法与*配置*思想相结合。在这里，我们简要概述其推导过程，以说明许多重要方法共享的基础。要全面理解，我们建议参考文献 [9] 等。回顾第2章，所有龙格-库塔方法都可以看作是方程 (2.1) 的近似，其中积分通过加权和来近似。我们设

$$u(t_{n+1}) = u(t_n) + \int_{t_n}^{t_{n+1}} f(t, u(t)) \approx u(t_n) + \sum_{i=1}^s b_i k_i, \quad (3.14)$$

其中 $b_i$ 是权重，$k_i$ 是阶段导数，可以解释为在不同时间点 $t_n + \Delta t c_i$ 处对右端函数 $f(t, u)$ 的近似。

数值积分是数值分析中一个成熟的领域，根据具有已知性质的标准求积规则来选择公式 (3.14) 中的积分点 $c_i$ 和权重 $b_i$ 是很自然的。这种求积规则通常是通过用在不同点插值函数 $f$ 的多项式来近似被积函数，然后精确积分该多项式来推导的。类似的方法可以用于推导隐式龙格-库塔方法。我们使用一个次数不超过 $s$ 的多项式 $P(t)$ 来近似区间 $t_n < t \le t_{n+1}$ 上的解 $u$，并要求 $P(t)$ 在不同点 $t_n + c_i \Delta t$ 处精确满足常微分方程。这个要求表示为

$$P'(t_i) = f(t_i, P(t_i)), \quad t_i = t_n + c_i \Delta t, i = 1, \dots, s. \quad (3.15)$$

---
²注意，随附的源代码包含一个生成图 3.4 的脚本，以及书中许多其他图表的脚本。建议独立运行这些脚本，并尝试不同的时间步长和参数。这样做将有助于更好地理解求解器的工作原理。

被称为配点法，是数值分析中广泛使用的概念。可以证明，给定一组求积点 $c_i$，配点方程 (3.15) 唯一地确定了该方法的其余系数 $a_{ij}$ 和 $b_i$，详见 [1]。

推导 FIRK 方法的一种便捷途径是选择一组配点 $c_i$（通常从标准求积规则中选取），然后求解 (3.15) 以确定其余参数。这一策略催生了基于常见数值积分规则的 FIRK 方法族。例如，将 $c_i$ 选为高斯点便得到了高斯方法，这是给定级数下最精确的方法，可达到 $2s$ 阶精度。单级高斯方法对应于前面介绍的隐式中点法，而 $s = 2$ 的四阶高斯方法由如下布彻表定义：

$$
\begin{array}{c|cc}
\frac{3-\sqrt{3}}{6} & \frac{1}{4} & \frac{3-2\sqrt{3}}{12} \\
\frac{3+\sqrt{3}}{6} & \frac{3+2\sqrt{3}}{12} & \frac{1}{4} \\
\hline
& \frac{1}{2} & \frac{1}{2}
\end{array}
$$

高斯方法是 A-稳定的，但不是 L-稳定的。由于 FIRK 方法主要用于稳定性至关重要的困难刚性问题，因此另一类更常用的 FIRK 方法被称为 Radau IIA 方法。这些方法基于 Radau 求积点，这些点包含积分区间的右端点（即 $c_s = 1$）。单级 Radau IIA 方法是后向欧拉法，而两级和三级版本由下式给出：

$$
\begin{array}{c|cc}
1/3 & 5/12 & -1/12 \\
1 & 3/4 & 1/4 \\
\hline
& 3/4 & 1/4
\end{array}
, \quad
\begin{array}{c|ccc}
\frac{4-\sqrt{6}}{10} & \frac{88-7\sqrt{6}}{360} & \frac{296-169\sqrt{6}}{1800} & \frac{-2+3\sqrt{6}}{225} \\
\frac{4+\sqrt{6}}{10} & \frac{296+169\sqrt{6}}{1800} & \frac{88+7\sqrt{6}}{360} & \frac{-2-3\sqrt{6}}{225} \\
1 & \frac{16-\sqrt{6}}{36} & \frac{16+\sqrt{6}}{36} & \frac{1}{9} \\
\hline
& \frac{16-\sqrt{6}}{36} & \frac{16+\sqrt{6}}{36} & \frac{1}{9}
\end{array}
$$

Radau IIA 方法的阶数为 $2s - 1$，其稳定性函数是指数函数的 $(s - 1, s)$ Padé 逼近，如 [9] 所述。对于前面提到的两级和三级方法，其稳定性函数分别为

$$R(z) = \frac{1 + z/3}{1 - 2z/3 + z^2/6},$$
$$R(z) = \frac{1 + 2z/5 + z^2/20}{1 - 3z/5 + 3z^2/20 - z^2/60},$$

这些方法的稳定性域如图 3.5 所示。由于其 L-稳定性，Radau IIA 方法常用于求解刚性常微分方程组。然而，如上所述，所有 $a_{ij} \neq 0$ 的事实使得方法的实现变得复杂，并且每个时间步的计算成本很高。方程 (2.8) 的所有 $s$ 个方程都完全耦合，需要同时求解。对于包含 $m$ 个方程的常微分方程组，每个时间步我们必须求解一个包含 $ms$ 个未知数的非线性方程组。我们将在第 3.5 节回到 FIRK 方法的实现问题，但首先让我们介绍一类稍简单的隐式龙格-库塔求解器。

![](img/13b31252938b8cb8388cc42388dd3d65_60_0.png)

**图 3.5** 阴影区域表示两种 RadauIIA 方法的稳定性区域，分别为 $s=2$（左）和 $s=3$（右）。

### 3.4.2 对角隐式龙格-库塔方法

对角隐式龙格-库塔（DIRK）方法，也称为半显式方法，是隐式龙格-库塔方法的一个子类。对于 DIRK 方法，当 $j > i$ 时，我们有 $a_{ij} = 0$。（注意与显式方法的细微但重要的区别，显式方法中当 $j \geq i$ 时 $a_{ij} = 0$。）这种选择的结果是，单个级导数 $k_i$ 的方程不涉及级 $k_{i+1}, k_{i+2}$ 等，我们可以依次逐个求解级导数。我们仍然需要求解非线性方程来确定每个 $k_i$，但我们可以求解 $s$ 个 $m$ 维方程组，而不是求解一个大型方程组来同时计算所有级。这简化了实现并降低了每个时间步的计算成本。然而，对方法系数的限制也降低了精度和稳定性，与 FIRK 方法相比。一个具有 $s$ 级的一般 DIRK 方法的最大阶数为 $s+1$，而为稳定性优化的方法通常阶数更低。

值得注意的是，前面讨论的隐式中点法在技术上属于 DIRK 方法的范畴。然而，它也是一个完全隐式的高斯方法，通常不被称为 DIRK 方法。FIRK 和 DIRK 方法之间的区别仅在 $s > 1$ 时才有意义。由 (3.10)-(3.12) 给出的克兰克-尼科尔森（隐式梯形）方法是 DIRK 方法的另一个例子，这从 (3.13) 中最右边的布彻表可以明显看出。然而，这些方法只是 A-稳定的，可以推导出具有更好稳定性性质的 DIRK 方法。一个 L-稳定的、二阶的两级 DIRK 方法的例子由下式给出：

$$
\begin{array}{c|cc}
\gamma & \gamma & 0 \\
1 & 1-\gamma & \gamma \\
\hline
& 1-\gamma & \gamma
\end{array}
$$ (3.16)

其稳定性函数为

$$R(z) = \frac{1+z(1-2\gamma)}{(1-z\gamma)^2}.$$

当 $\gamma > 1/4$ 时，该方法是 A-稳定的；当 $\gamma = 1 \pm \sqrt{2}/2$ 时，该方法是 L-稳定的且具有二阶精度。注意，选择 $\gamma > 1$ 意味着我们在区间 $(t_n, t_{n+1})$ 之外估计级导数，并且对于最后一步超出了感兴趣的时间区间。虽然这不影响方法的稳定性或精度，但它可能并不适合所有常微分方程问题，因此最流行的选择是 $\gamma = 1 - \sqrt{2}/2 \approx 0.293$。还要注意，在此方法中，$a_{ij}$ 的两个对角元素是相同的，即 $a_{11} = a_{22} = \gamma$。这种选择在 DIRK 方法中非常常见，这类方法被称为*单对角隐式*龙格-库塔（SDIRK）方法。这种结构的主要好处是，每个级导数的非线性方程变得非常相似，这在使用拟牛顿方法求解方程时可以加以利用。对于本书中的例子，这种好处可能不太明显，因为我们依赖于 `scipy.optimize` 中的通用 `root` 函数来求解非线性方程。然而，如果我们想提高求解器的计算性能，一个自然的起点是实现一个自定义的拟牛顿求解器，利用非线性方程的特定结构。我们不会在此处详细介绍这种实现，但值得评论一些方面，以理解为什么 SDIRK 方法被如此广泛使用。

关键点在于，当应用牛顿法求解一般非线性系统 $g(u) = 0$ 时，每次迭代涉及求解形如 $J_g \Delta u = -g(u^k)$ 的线性系统，其中 $\Delta u$ 是解的增量，$u^k$ 是上一次迭代的解值，$J_g$ 是 $g$ 的雅可比矩阵，定义为

$$J_g = \frac{\partial g_i}{\partial u_j}.$$

对于一般的 DIRK 方法，计算级导数 $k_i$ 的非线性方程由下式给出

$$k_i = f(t_n + c_i \Delta t, u_n + \Delta t \sum_{j=1}^{i} a_{ij} k_j),$$

可以写成 $g(k_i) = 0$ 的形式，其中

$$g(k_i) = k_i - f\left(t_n + c_i \Delta t, u_n + \Delta t \left(\sum_{j=1}^{i-1} a_{ij} k_j + a_{ii} k_i\right)\right).$$

注意，我们已经将级导数的求和分开，强调在求解 $k_i$ 时，$j < i$ 的 $k_j$ 值是已知的。雅可比矩阵 $J_g$ 通过对 $g$ 关于 $k_i$ 求导得到，结果为

$$J_g = I - \Delta t a_{ii} J_f,$$

其中 $J_f$ 是右端函数 $f$ 的雅可比矩阵。如果对于所有级我们有 $a_{ii} = \gamma$，那么雅可比矩阵 $J_g$ 也将是相同的，这可以用来优化线性系统的求解。有关求解 SDIRK 方法中出现的非线性方程的更详细信息，请参阅 [9] 等参考文献。

尽管我们不打算全面介绍 RK 方法的所有子类别，但还有一类方法值得一提。这些是所谓的 ESDIRK（显式单对角隐式龙格-库塔）方法，它们只是第一级为显式的 SDIRK 方法。这些方法背后的动机是，隐式方法中涉及的非线性代数方程总是用迭代方法求解，需要解的初始猜测。对于 SDIRK 方法，使用前一级的导数作为下一级的初始猜测是方便的，这通常能提供一个良好的初始猜测。这种方法对于第一级显然是不可能的，但第一级的显式公式解决了这个问题。最简单的 ESDIRK 方法是上面介绍的隐式梯形（克兰克-尼科尔森）方法。该方法的一个流行扩展由以下布彻表给出：

## 3 求解刚性常微分方程组的三种稳定求解器

$$\begin{array}{c|ccc}
0 & 0 & & \\
2\gamma & \gamma & \gamma & 0 \\
1 & \beta & \beta & \gamma \\
\hline
& \beta & \beta & \gamma
\end{array}$$

(3.17)

其中 $\gamma = 1 - \sqrt{2}/2$，$\beta = \sqrt{2}/4$。每个时间步长的求解方程为

$$\begin{aligned}
k_1 &= f(t_n, u_n), \\
k_2 &= f(t_n + 2\gamma \Delta t, u_n + \Delta t(\gamma k_1 + \gamma k_2)), \\
k_3 &= f(t_n + \Delta t, u_n + \Delta t(\beta k_1 + \beta k_2 + \gamma k_3)), \\
u_{n+1} &= u_n + \Delta t(\beta k_1 + \beta k_2 + \gamma k_3).
\end{aligned}$$

该方法可理解为梯形法与一种流行的多步求解器（称为BDF2，即二阶*向后差分公式*）的顺序应用，通常被称为TR-BDF2方法。它与梯形法一样具有二阶精度，但同时具备L-稳定性，因此适用于刚性问题。

## 3.5 实现高阶IRK方法

在第3.3节中，我们通过相对较小的扩展`ODESolver`类层次结构，实现了两种最简单的隐式RK方法。我们可以轻松地将这一思路延续到更复杂的IRK方法，所有不同的方法都可以通过分别实现`solve_stage`、`stage_eq`和`advance`这三个方法来实现。然而，这三个方法本质上实现了(2.8)-(2.9)给出的方程，这些方程对所有RK求解器都是通用的。很自然地，我们会寻求一种允许各种方法之间进行更多代码重用的实现方式，我们将看到这种通用实现确实是可行的。不过，将全隐式方法和SDIRK方法分开处理仍然很有用，因为这两类方法的阶段计算存在根本性差异。

### 3.5.1 全隐式方法的基类

实现全隐式RK方法的一种途径是，以更通用的方式重写`BackwardEuler`类的`solve_stage`、`stage_eq`和`advance`方法，使其能够处理任意数量的阶段和方法参数 $a_{ij}$、$b_i$ 和 $c_i$。采用这种方法，可以通过指定阶段数量和定义参数值来轻松实现新方法。在我们目前讨论的方法中，方法系数通常被硬编码在数学表达式中，通常在`advance`方法内部。然而，采用通用方法时，更自然的做法是在构造函数中将这些系数定义为类属性。遵循这一通用方法，可以定义隐式RK方法的基类如下：

```python
from ODESolver import *
from scipy.optimize import root

class ImplicitRK(ODESolver):
    def solve_stages(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        s = self.stages
        k0 = f(t[n], u[n])
        k0 = np.tile(k0,s)

        sol = root(self.stage_eq, k0)

        return np.split(sol.x, s)

    def stage_eq(self, k_all):
        a, c = self.a, self.c
        s, neq = self.stages, self.neq

        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt

        res = np.zeros_like(k_all)
        k = np.split(k_all, s)
        for i in range(s):
            fi = f(t[n] + c[i] * dt, u[n] + dt *
                   sum([a[i, j] * k[j] for j in range(s)]))
            res[i * neq:(i + 1) * neq] = k[i] - fi

        return res

    def advance(self):
        b = self.b
        u, n, t = self.u, self.n, self.t
        dt = self.dt
        k = self.solve_stages()

        return u[n] + dt * sum(b_ * k_ for b_, k_ in zip(b, k))
```

请注意，我们假设方法参数存储在NumPy数组`self.a`、`self.b`、`self.c`中，这些需要在子类中定义。重要的是要注意，就像之前讨论的`ODESolver`类一样，`ImplicitRK`类旨在作为存放公共代码的纯基类。它并非设计为独立的求解器类。根据第2.2节描述的原则，我们可以使用`abc`模块使该类的抽象性质显式化，但在本文中，我们专注于求解器和类结构的基础知识，尽可能保持代码简单紧凑。

`ImplicitRK`类的三个方法是`BackwardEuler`类中相应方法的泛化。它们执行相同的任务，但处于更高的抽象层次，并且依赖于一些NumPy技巧：

- `solve_stages`方法是上述`solve_stage`方法的泛化。大部分行是相似的，应该是不言自明的。然而，重要的是要注意，我们现在实现的是一个具有 $s$ 个阶段的通用IRK方法。我们不是为单个阶段导数求解一个非线性方程组，而是求解一个更大的系统来一次性确定所有 $s$ 个阶段导数。该系统的解是一个长度为`self.stages * self.neq`的一维数组，包含所有阶段导数。行`k0 = np.tile(k0,s)`获取单个阶段的初始猜测`k0`，并使用NumPy的`tile`函数将其自身堆叠 $s$ 次，以创建所有阶段的初始猜测。
- `stage_eq`方法也是其`BackwardEuler`对应方法的纯泛化，并执行相同的任务。该方法的前几行是不言自明的，而`res = np.zeros_like(k_all)`创建一个适当长度的数组来存放方程的残差。为方便起见，行`k = np.split(k_all,s)`将数组`k_all`拆分为一个列表`k`，其中包含各个阶段导数。然后在接下来的四行中使用该列表进行后续的for循环。这个循环构成了方法的核心，实现了方程(2.8)，以Python代码表示，并为提高可读性而分成多行。该方法返回残差作为长度为`self.stages * self.neq`的单个数组，这符合SciPy `root`函数的期望。
- 最后，`advance`方法调用`solve_stages`来计算所有阶段导数，然后使用(2.9)的通用实现来推进解。

有了通用基类，通过编写定义方法系数的构造函数来实现新的求解器就变得简单直接了。以下代码实现了隐式中点法以及两阶段和三阶段Radau方法：

```python
class ImplicitMidpoint(ImplicitRK):
    def __init__(self, f):
        super().__init__(f)
        self.stages = 1
        self.a = np.array([[1 / 2]])
        self.c = np.array([1 / 2])
        self.b = np.array([1])

class Radau2(ImplicitRK):
    def __init__(self, f):
        super().__init__(f)
        self.stages = 2
        self.a = np.array([[5 / 12, -1 / 12], [3 / 4, 1 / 4]])
        self.c = np.array([1 / 3, 1])
        self.b = np.array([3 / 4, 1 / 4])

class Radau3(ImplicitRK):
    def __init__(self, f):
        super().__init__(f)
        self.stages = 3
        sq6 = np.sqrt(6)
        self.a = np.array([[(88 - 7 * sq6) / 360,
                           (296 - 169 * sq6) / 1800,
                           (-2 + 3 * sq6) / (225)],
                          [(296 + 169 * sq6) / 1800,
                           (88 + 7 * sq6) / 360,
                           (-2 - 3 * sq6) / (225)],
                          [(16 - sq6) / 36, (16 + sq6) / 36, 1 / 9]])
        self.c = np.array([(4 - sq6) / 10, (4 + sq6) / 10, 1])
        self.b = np.array([(16 - sq6) / 36, (16 + sq6) / 36, 1 / 9])
```

请注意，我们总是将方法系数定义为NumPy数组，即使对于隐式中点法，它们只包含一个数字。这种定义对于ImplicitRK类的通用方法正常工作是必要的。

### 3.5.2 SDIRK和ESDIRK方法的基类

原则上，我们可以像实现FIRK方法一样，通过在构造函数中定义方法系数并使用ImplicitRK基类的通用方法来实现SDIRK和ESDIRK方法。这些通用方法将处理 $a_{ij} = 0$（当 $j > i$ 时）的情况。然而，对角隐式方法背后的动机是避免求解大型非线性方程组，因此以这种方式实现它们没有太大意义。相反，我们应该利用方法系数的特定结构，顺序求解阶段变量。这需要重写基类中的`solve_stages`和`stage_eq`方法。然而，将解推进到下一步的`advance`方法可以保持不变，因为它对所有RK方法都是通用的。

首先考虑SDIRK方法，我们可以将它们实现为ImplicitRK类的子类，这允许一定程度的代码重用，并反映了SDIRK方法是隐式RK方法特例的事实。为了说明这种实现，让我们首先考虑由(3.16)定义的两阶段SDIRK方法，并写出阶段导数的方程，以便更好地了解所涉及的任务。将(3.16)中的系数代入(2.8)-(2.9)得到$k_1 = f(t_n + \gamma \Delta t, u_n + \gamma \Delta t k_1)$, (3.18)
$k_2 = f(t_n + \Delta t, u_n + \Delta t((1 - \gamma)k_1 + \gamma k_2))$, (3.19)
$u_{n+1} = u_n + \Delta t((1 - \gamma)k_1 + \gamma k_2)$. (3.20)

此处，(3.18) 与定义后向欧拉法阶段导数的方程几乎完全相同，唯一的区别是 $\Delta t$ 被替换为 $\gamma \Delta t$。类似地，(3.18) 与 (3.19) 之间唯一的区别是函数调用内部增加了 $\Delta t(1 - \gamma)k_1$ 项。通常，任何 DIRK 方法的阶段方程都可以写成

$k_i = f(t_n + c_i \Delta t, u_n + \Delta t(\sum_{j=0}^{i-1} a_{ij} k_j + \gamma k_i))$, (3.21)

其中函数调用内部的求和仅包含先前计算的阶段。

鉴于 (3.21) 与后向欧拉法阶段方程的相似性，很自然地将 SDIRK 阶段方程实现为 `BackwardEuler` 类中 `stage_eq` 方法的推广。为此，我们可以创建一个 SDIRK 基类，其中包含 `stage_eq` 和 `solve_stages` 方法的通用版本。这个基类随后可以作为派生特定 SDIRK 求解器类的基础。通过以这种通用形式编写阶段方程，推广循环遍历阶段并计算各个阶段导数的算法就变得简单直接。完整的基类实现可能如下所示。

```
class SDIRK(ImplicitRK):
    def stage_eq(self, k, c_i, k_sum):
        u, f, n, t = self.u, self.f, self.n, self.t
        dt = self.dt
        gamma = self.gamma

        return k - f(t[n] + c_i * dt, u[n] + dt * (k_sum + gamma * k))

    def solve_stages(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        a, c = self.a, self.c
        s = self.stages

        k = f(t[n], u[n])  # initial guess for first stage
        k_sum = np.zeros_like(k)
        k_all = []
        for i in range(s):
            k_sum = sum(a_ * k_ for a_, k_ in zip(a[i, :i], k_all))
            k = root(self.stage_eq, k, args=(c[i], k_sum)).x
            k_all.append(k)
        return k_all
```

修改后的 `stage_eq` 方法接受两个额外参数：对应于当前阶段的系数 `c_i`，以及保存求和 $\sum_{j=1}^{i-1} a_{ij} k_j$ 的数组 `k_sum`。这些参数需要为每个阶段正确初始化，并作为额外参数传递给 SciPy 的 `root` 函数。为方便起见，我们还假设方法参数 $\gamma$ 已作为单独的类属性存储。以这种通用方式实现 `stage_eq` 方法后，`solve_stages` 方法只需更新先前阶段的加权和 (`k_sum`)，并将此和正确的 $c$ 值作为额外参数传递给 SciPy 的 `root` 函数。该实现使用 for 循环按顺序计算阶段导数，并将它们作为列表 `k_all` 返回。

至于 FIRK 方法类，我们需要为每个求解器类专门实现的唯一方法是构造函数，我们在其中定义阶段数和方法系数。方程 (3.16) 的一个类实现可能如下所示。

```python
class SDIRK2(SDIRK):
    def __init__(self, f):
        super().__init__(f)
        self.stages = 2
        gamma = (2 - np.sqrt(2)) / 2
        self.gamma = gamma
        self.a = np.array([[gamma, 0],
                          [1 - gamma, gamma]])
        self.c = np.array([gamma, 1])
        self.b = np.array([1 - gamma, gamma])
```

将注意力转向 ESDIRK 方法，它们与 SDIRK 方法完全相同，除了第一阶段，并且代码重用的潜力是显而易见的。SDIRK 基类中的 `stage_eq` 方法可以直接在 ESDIRK 求解器类中重用，因为 SDIRK 和 ESDIRK 求解器每个阶段需要求解的方程是相同的。然而，`solve_stages` 方法需要修改，因为对于 k1 不需要求解非线性方程。尽管如此，所需的修改是最小的，因为所有阶段 $i > 1$ 都是相同的。ESDIRK 类的一个可能实现如下：

```python
class ESDIRK(SDIRK):
    def solve_stages(self):
        u, f, n, t = self.u, self.f, self.n, self.t
        a, c = self.a, self.c
        s = self.stages
        k = f(t[n], u[n])  # initial guess for first stage
        k_sum = np.zeros_like(k)
        k_all = [k]
        for i in range(1, s):
            k_sum = sum(a_ * k_ for a_, k_ in zip(a[i, :i], k_all))
            k = root(self.stage_eq, k, args=(c[i], k_sum)).x
            k_all.append(k)
        return k_all
```

![](img/13b31252938b8cb8388cc42388dd3d65_69_0.png)

![](img/13b31252938b8cb8388cc42388dd3d65_69_1.png)

![](img/13b31252938b8cb8388cc42388dd3d65_69_2.png)

![](img/13b31252938b8cb8388cc42388dd3d65_69_3.png)

![](img/13b31252938b8cb8388cc42388dd3d65_69_4.png)

![](img/13b31252938b8cb8388cc42388dd3d65_69_5.png)

**图 3.6** 使用不同精度的隐式 RK 求解器，对 $\mu = 10$ 和 $\Delta t = 0.1$ 的 Van der Pol 模型求解的结果。

与之前定义的 SDIRK 基类相比，`solve_stages` 方法的实现有两个小但重要的区别。首先，第一次函数求值的结果 `k = f(t[n], u[n])` 通过设置 `k_all = [k]` 直接用作第一阶段，而不仅仅是作为非线性方程求解器的初始猜测。其次，计算剩余阶段的 for 循环从 i=1 开始，而不是 i=0。

有了 ESDIRK 基类，可以通过定义构造函数轻松实现各个 ESDIRK 方法，例如：

```python
class TR_BDF2(ESDIRK):
    def __init__(self, f):
        super().__init__(f)
        self.stages = 3
        gamma = 1 - np.sqrt(2) / 2
        beta = np.sqrt(2) / 4
        self.gamma = gamma
        self.a = np.array([[0, 0, 0],
                          [gamma, gamma, 0],
                          [beta, beta, gamma]])
        self.c = np.array([0, 2 * gamma, 1])
        self.b = np.array([beta, beta, gamma])
```

应该注意的是，这些类实现存在一些潜在的弱点。一个是 SDIRK 和 ESDIRK 类中的 `solve_stages` 方法几乎相同，并且大部分代码是重复的。以类层次结构实现求解器的部分目的是避免代码重复，因此这显然不是最优的。然而，完全避免重复代码需要稍微重构类，将 `solve_stages` 中执行的任务拆分为几个方法。由于这些任务自然地属于一起，拆分它们可能会使代码可读性降低，并可能降低计算效率。在实现数值方法时，效率应该始终是一个考虑因素，尽管这不是本文的重点。在 ESDIRK 类中，另一个可能受到质疑的选择是保留 `self.a` 系数数组的维度，并将整个第一行设置为零。存储这些零是不必要的，我们可以省略它们并相应地调整 `solve_stages` 中的 for 循环。然而，保持维度不变有助于维持代码与 RK 方法数学公式之间的联系。

图 3.6 展示了几个 IRK 求解器之间的精度差异。所选的时间步长 $\Delta t = 0.1$ 对于后向欧拉法来说显然太大，解甚至与参考解相差甚远。其他求解器是二阶三阶段 SDIRK 方法、三阶两阶段 Radau 方法和五阶三阶段 Radau 方法。SDIRK 方法的更多示例将在第 4 章中介绍，届时我们将介绍具有自适应时间步长的 RK 方法。

**开放获取** 本章根据知识共享署名 4.0 国际许可协议 (http://creativecommons.org/licenses/by/4.0/) 的条款进行许可，该协议允许在任何媒体或格式中使用、共享、改编、分发和复制，只要您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。

本章中的图像或其他第三方材料包含在本章的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可协议中，并且您的预期用途不受法定法规允许或超出允许范围，您需要直接从版权所有者处获得许可。

![](img/13b31252938b8cb8388cc42388dd3d65_71_0.png)

## 第四章
自适应时间步长方法

在实际计算中，人们希望以最小的计算量达到所需的精度。对于给定的方法，这需要找到尽可能大的时间步长 $\Delta t$。在前面的章节中，我们在整个求解区间内保持步长不变，但这很少是最有效的方法，因为误差不仅取决于步长，还取决于解的特性。在平滑区域，可以使用较大的时间步长而不会引入显著误差，而在解变化剧烈的区域则需要较小的时间步长。本章将前面章节的龙格-库塔方法扩展到能够自动选择时间步长以控制解误差的方法。

## 4.1 一个启发性示例

许多动态系统的常微分方程模型的解在某些区间内表现出快速变化，而在其他区间内几乎保持不变。一个启发性的例子是描述可兴奋细胞*动作电位*的一类常微分方程模型，最初由 Hodgkin 和 Huxley [10] 提出。这些模型在研究细胞（包括神经元和不同类型的肌肉细胞）的电生理学中起着至关重要的作用。跨膜电位，即细胞内部与周围环境之间的电位差，通常是主要关注的变量。当可兴奋细胞（如神经元或肌肉细胞）受到电刺激时，它会触发细胞膜内的一系列过程，包括各种离子通道的开启和关闭。由此产生的离子流导致膜电位从其静息的负状态转变为大约零或略正，然后返回到其静息值。这种*去极化*后接着*复极化*的过程称为动作电位（见图 4.1）。有关 Hodgkin-Huxley 模型和动作电位模型的全面概述，请参考 [11]。

自适应时间步长方法的潜在价值在观察图 4.1 时变得显而易见。在动作电位期间，解变化迅速，而在静息期间，解在长时间间隔内保持相对恒定。在许多类型的常微分方程模型中也观察到类似的行为，这促使了能够调整时间步长以匹配解特性的方法的发展。这些方法通常称为自适应方法或具有自动时间步长控制的方法，是所有现代常微分方程软件的重要组成部分。

![](img/13b31252938b8cb8388cc42388dd3d65_73_0.png)

**图 4.1** Hodgkin-Huxley 模型的解。左图显示单个动作电位，右图显示以固定周期多次刺激细胞的结果。

在数值模拟中自动选择时间步长有许多可能的方法。一种直观的策略是根据解的动态特性估计时间步长，在快速变化期间选择较小的时间步长。这种方法通常应用于偏微分方程（PDE）的自适应求解器中，其中时间步长和空间步长都可以自适应选择。它在动作电位模型的专用求解器中也证明是有效的，如 [15] 中所讨论的，其中时间步长由跨膜电压的波动决定。然而，重要的是要注意，这种方法可能并不普遍适用，选择时间步长的标准必须根据手头问题的特性仔细选择。

## 4.2 基于局部误差选择时间步长

自适应时间步长方法旨在控制解的误差，因此基于某种形式的误差估计来选择步长是很自然的。在第 1.5 节中，我们计算了求解区间结束时的误差，并用它来确认方法的理论收敛性。原则上，这个全局误差也可以用于选择时间步长，因为如果误差太大，我们可以简单地用较小的时间步长重新计算。然而，对于没有解析解的有趣常微分方程问题，这种误差估计方法变得复杂。此外，自适应时间步长方法的目标是在解进行过程中动态选择时间步长，以确保最终解满足指定的误差容限。这个目标需要一种不同的方法，即基于估计每一步的局部误差，而不是依赖于全局误差。

假设我们可以估计给定步的局部误差 $e_n$，目标是选择时间步长 $\Delta t_n$，使得不等式

$$e_n < tol \qquad (4.1)$$

对所有步都成立。选择 $\Delta t_n$ 以确保满足 (4.1) 的过程包括两个基本部分。首先，我们总是在执行一步后检查不等式。如果满足，我们接受该步并像往常一样继续第 $n+1$ 步。如果不满足，我们拒绝该步并尝试使用较小的 $\Delta t_n$ 重新计算。该过程的第二部分涉及选择下一个时间步长 $\Delta t_{n+1}$（如果当前步被接受），或者如果被拒绝则对 $\Delta t_n$ 进行新的猜测。有趣的是，我们将发现从局部误差知识推导出的相同公式可以应用于这两种情况。

为简化符号，让我们假设第 $n$ 步被接受，时间步长为 $\Delta t_n$，局部误差估计为 $e_n < tol$。我们现在选择 $\Delta t_{n+1}$ 的目标是尽可能精确地满足 (4.1)，以避免不必要的计算。因此，我们选择 $\Delta t_{n+1}$ 使得 $e_{n+1} \approx tol$。回顾第 1.5 节，对于全局阶为 $p$ 的方法，局部误差的阶为 $p+1$，因此我们有

$$e_n \approx C(\Delta t_n)^{p+1} \qquad (4.2)$$
$$e_{n+1} \approx C(\Delta t_{n+1})^{p+1} \qquad (4.3)$$

其中我们假设误差常数 $C$ 从一步到下一步保持不变。使用 (4.2)，我们可以将 C 表示为

$$C = \frac{e_n}{(\Delta t_n)^{p+1}},$$

并将此表达式代入 (4.3)，我们得到

$$e_{n+1} \approx \frac{e_n}{(\Delta t_n)^{p+1}}(\Delta t_{n+1})^{p+1}.$$

为了实现 $e_{n+1} \approx tol$，我们设

$$tol = e_{n+1} = \frac{e_n}{\Delta t_n^{p+1}} \Delta t_{n+1}^{p+1}$$

并重新排列得到时间步长选择的标准公式

$$\Delta t_{n+1} = \left( \frac{tol}{e_n} \Delta t_n^{p+1} \right)^{1/(p+1)}.$$

我们看到，如果 $e_n \ll tol$，该公式将为下一步选择更大的步长，而如果 $e_n \approx tol$，我们得到 $\Delta t_{n+1} \approx \Delta t_n$。在实践中，该公式通常用一个安全因子进行修改，即我们设

$$\Delta t_{n+1} = \eta \left( \frac{tol}{e_n} \Delta t_n^{p+1} \right)^{1/(p+1)} \qquad (4.4)$$

其中 $\eta < 1$。如果前一步被拒绝（即 $e_n > tol$），相同的公式可用于选择新的步长 $\Delta t_n$。

尽管 (4.4) 提供了一个简单的步长公式，并且在我们的示例问题中效果良好，但已经推导出了更复杂的方法。选择时间步长以控制误差的任务是一个最优控制问题，并且已经基于控制理论推导出了成功的方法来控制误差，同时避免步长的突然变化。有关此类方法的详细信息和示例，请参考 [9]。

## 4.3 估计局部误差

不等式 (4.1) 和公式 (4.4) 提供了基于局部误差 $e_n$ 选择时间步长的必要工具，剩下的挑战是开发一种估计该误差的方法。由于解析解不可用，直接计算误差不可行，但可以通过比较两个不同精度的数值解来估计。一般思想是使用两种不同精度的方法将解从 $t_{n-1}$ 推进到 $t_n$，得到常规解 $u_n$ 和更精确的解 $\hat{u}_n$。然后，差值 $|\hat{u}_n - u_n|$ 可用于估计解 $u_n$ 的局部误差。更精确的解 $\hat{u}_n$ 可以通过两种方式计算：要么通过几个“内部”时间步长从 $t_n$ 推进到 $t_{n+1}$，要么使用更高精度的方法。前一种方法构成了称为*步长加倍*的技术的基础，其中解 $\hat{u}_{n+1}$ 使用与 $u_{n+1}$ 相同的方法计算，但使用两个长度为 $\Delta t/2$ 的步长而不是一个 $\Delta t$ 的步长。这自然提高了 $\hat{u}_{n+1}$ 相对于 $u_{n+1}$ 的精度，但差值 $|\hat{u}_{n+1} - u_{n+1}|$ 不够大，不能直接用作误差估计。然而，通过将此差值与已知的方法阶数相结合，可以推导出误差估计。有关更多细节，请参考 [1]。步长加倍方法该方法通常具有普适性，可为所有常微分方程求解器提供局部误差估计。然而其计算成本较高，现代常微分方程软件大多采用其他技术。第二种计算$\hat{u}_n$的方法是使用更高精度的阶数，这对龙格-库塔方法尤为有利。下一节我们将看到，可以构造*嵌入式方法*，以极小的额外计算量实现误差估计。

### 4.3.1 嵌入式方法的误差估计

对于$p$阶数值方法，可通过比较高阶方法（如$p+1$阶）计算的解与原始解来获得局部误差估计。由于$\Delta t$很小，满足$\Delta t^{p+1} \ll \Delta t^p$，可直接估计误差为$e_n = |u_n - \hat{u}_n|$。若用两种完全不同的方法计算这两个解将十分昂贵。更高效的方法是采用嵌入式方法——它们是给定龙格-库塔方法的变体，能实现不同精度阶数。嵌入式方法与原始方法使用相同的阶段计算，因此评估成本相对较低。

为在(2.8)-(2.9)定义的通用龙格-库塔方法中引入误差估计的嵌入式方法，我们定义一组独立的权重$\hat{b}_i$，使用与主方法相同的$k_i$推进解：

$$k_i = f(t_n + c_i \Delta t, y_n + \Delta t \sum_{j=1}^s a_{ij} k_j) \text{ for } i = 1, \dots, s \quad (4.5)$$

$$u_{n+1} = u_n + \Delta t \sum_{i=1}^s b_i k_i, \quad (4.6)$$

$$\hat{u}_{n+1} = u_n + \Delta t \sum_{i=1}^s \hat{b}_i k_i. \quad (4.7)$$

虽然核心思想是重用相同的阶段计算来同时求得$\hat{u}_{n+1}$和$u_{n+1}$，但有时也会在方法中引入一个额外阶段以获得误差估计。带有误差估计嵌入式方法的龙格-库塔方法通常称为$n(m)$阶龙格-库塔对，其中$n$是主方法的阶数，$m$是误差估计方法的阶数。龙格-库塔对的布彻表与之前写法相同，但需增加一行表示附加系数$\hat{b}$：

$$\begin{array}{c|c}
c_i & a_{11} \cdots a_{1s} \\
\vdots & \vdots \\
c_s & a_{s1} \cdots a_{ss} \\
\hline
& b_1 \cdots b_s \\
& \hat{b}_1 \cdots \hat{b}_s
\end{array}$$

以最简单的嵌入式龙格-库塔对为例，它由休恩方法与前向欧拉方法组合而成。该方法的布彻表定义为

$$\begin{array}{c|cc}
0 & 0 & \\
1 & 1 & \\
\hline
& 1 & 0 \\
& 1/2 & 1/2
\end{array}, \qquad (4.8)$$

对应推进两个解的公式为：

$$\begin{aligned}
k_1 &= f(t_n, u_n), \\
k_2 &= f(t_n + \Delta t, u_n + \Delta t k_1), \\
u_{n+1} &= u_n + \Delta t k_1, \\
\hat{u}_{n+1} &= u_n + \Delta t / 2 (k_1 + k_2).
\end{aligned}$$

下一节我们将探讨如何将此方法对实现为之前讨论的ODESolver层次结构的扩展，随后在第4.5节介绍更先进的嵌入式龙格-库塔方法。

## 4.4 自适应求解器的实现

前几章我们已成功将原始ODESolver基类的大部分内容复用于多种龙格-库塔方法。显式龙格-库塔方法只需在子类中重新实现advance方法，而隐式方法需要额外方法和类结构的微调。但包含主求解循环的solve方法可被所有子类复用。仔细观察该方法会发现，固定时间步数的假设是实现的基础，因为它依赖for循环和固定大小的NumPy数组。引入自适应步长后，步数不再固定，需要对solve方法进行重大修改。实际上，原始ODESolver类中唯一可直接复用的部分是set_initial_condition方法，收益有限。尽管如此，将自适应方法实现为ODESolver的子类仍有意义，既能利用这点代码复用，又能强调自适应求解器是通用ODE求解器的特例。由于自适应求解器所需的大部分附加功能适用于所有自适应方法，将其在通用基类中实现更为合理。需要进行以下更改和补充：

- 完全重写solve方法，用列表和while循环替代for循环和NumPy数组。虽然列表通常不适用于计算任务，但其灵活的尺寸使其适合自适应时间步长方法。此外，在solve函数中增加更多参数很自然，允许用户指定容差、最大步长和最小步长。
- advance方法应更新为同时返回更新后的解和误差估计。
- 必须将(4.4)中的步长选择公式实现为单独的方法。
- 自适应方法通常包含附加参数，如(4.4)中的安全因子$\eta$和阶数$p$。这些参数可在构造函数中方便地定义为属性。

自适应基类的实现可能如下所示：

```python
from ODESolver import *
from math import isnan, isinf

class AdaptiveODESolver(ODESolver):
    def __init__(self, f, eta=0.9):
        super().__init__(f)
        self.eta = eta

    def new_step_size(self, dt, loc_error):
        eta = self.eta
        tol = self.tol
        p = self.order
        if isnan(loc_error) or isinf(loc_error):
            return self.min_dt

        new_dt = eta * (tol / loc_error)**(1 / (p + 1)) * dt
        new_dt = max(new_dt, self.min_dt)
        return min(new_dt, self.max_dt)

    def solve(self, t_span, tol=1e-3, max_dt=np.inf, min_dt=1e-5):
        """Compute solution for t_span[0] <= t <= t_span[1],
        using N steps."""
        t0, T = t_span
        self.tol = tol
        self.min_dt = min_dt
        self.max_dt = max_dt
        self.t = [t0]

        if self.neq == 1:
            self.u = [np.asarray(self.u0).reshape(1)]
        else:
            self.u = [self.u0]

        self.n = 0
        self.dt = 0.1 / np.linalg.norm(self.f(t0, self.u0))

        loc_t = t0
        while loc_t < T:
            u_new, loc_error = self.advance()
            if loc_error < tol or self.dt < self.min_dt:
                loc_t += self.dt
                self.t.append(loc_t)
                self.u.append(u_new)
                self.dt = self.new_step_size(self.dt, loc_error)
                self.dt = min(self.dt, T - loc_t, max_dt)
                self.n += 1
            else:
                self.dt = self.new_step_size(self.dt, loc_error)
        return np.array(self.t), np.array(self.u)
```

构造函数应不言自明，但让我们对其他两个方法稍作说明。`new_step_size`方法本质上用Python实现了(4.4)，包括确保所选步长在用户定义范围内的测试。我们还添加了检查：若计算误差为无穷大或非数字（`inf`或`nan`），则自动将新步长设为最小步长。此测试对求解器的鲁棒性很重要，因为显式方法应用于刚性问题时常会发散并返回`inf`或`nan`值。通过检查这些值并在出现时设置小步长，可降低求解器完全失效的风险。虽然小步长可能导致计算效率降低，但优于意外失败。

与`ODESolver`版本相比，`solve`方法发生了显著变化。首先，参数列表扩展为包含容差、最大时间步长和最小时间步长。这些值存储为属性并在主循环中使用。最显著的变化始于`self.t`和`self.u`属性的初始化，它们现在是长度为1的列表而非固定大小的NumPy数组。注意`self.u`的初始化稍显繁琐，包含一个if测试来判断求解的是标量ODE还是方程组。此初始化确保对于标量方程，`self.u[0]`是长度为1的一维数组而非零维数组。这两个数据结构的实际内容相同（即单个数字），但某些NumPy工具会区别处理，确保`self.u[0]`、`self.u[1]`等具有相同维度很有用。然后使用[8]中概述算法的简化版本计算首个步长。for循环已被while循环替代，因为初始步数未知。调用`advance`方法提供更新后的解和估计的局部误差，随后我们检查局部误差是否低于容差。若是，则将新时间点和解被追加到相应的列表中，下一步时间步长则根据当前步长和局部误差来选择。最小和最大操作确保时间步长保持在选定的范围内，并且模拟在最终时间 T 结束。如果约束条件 `loc_error < tol` 未满足，我们只需计算一个新的时间步长并重试，而不更新时间和解的列表。

虽然 `AdaptiveODESolver` 类中的 `solve` 循环比早期版本无疑更复杂，但重要的是要注意，它仍然代表了自适应 ODE 求解器的一个简化版本。这里的目标是展示基本思想，并促进对这些求解器如何实现的普遍理解。因此，我们只包含了最基本的组件，并且应该承认某些局限性和简化之处：

- 公式 (4.4) 中的步长选择公式，在 `new_step_size` 方法中实现，可以用更复杂的算法替代。更多细节，请参考 [3,9] 等来源。
- 初始步长的选择公式相当基础，主要目的是防止极其糟糕的初始选择。已经开发了更先进的算法，如需更多信息，请查阅 [8,9] 等参考文献。
- 求解器循环内的初始 `if` 测试并非最稳健，因为即使误差过大，如果达到最小步长，它也会继续并向前推进。一个稳健的求解器应在无法达到请求的容差时向用户提供警告。

尽管存在这些以及其他局限性，自适应求解器类仍按预期工作，并捕捉了自适应 ODE 求解器的基本行为。

有了 `AdaptiveODESolver` 基类，可以通过创建定制版本的 `advance` 方法和构造函数来实现特定的求解器。该方法的阶数用于时间步长选择，因此需要定义为一个属性。例如，前面提到的 Euler-Heun 方法对的一个实现可能如下所示：

```python
class EulerHeun(AdaptiveODESolver):
    def __init__(self, f, eta=0.9):
        super().__init__(f, eta)
        self.order = 1

    def advance(self):
        u, f, t = self.u, self.f, self.t
        dt = self.dt
        k1 = f(t[-1], u[-1])
        k2 = f(t[-1] + dt, u[-1] + dt * k1)
        high = dt / 2 * (k1 + k2)
        low = dt * k1
        unew = u[-1] + low
        error = np.linalg.norm(high - low)
        return unew, error
```

在计算了两个阶段的导数 k1 和 k2 之后，该方法继续计算高阶和低阶解的更新。低阶解用于推进整体解，而高阶解和低阶解之间的差异用作误差估计。然后，该方法返回更新后的解和误差，这是前面描述的基类中实现的 `solve` 方法所需的。

由于我们有两种不同精度的方法，人们可能会想，使用更精确的方法而不是较不精确的方法来推进解是否更好。这种选择当然会减少局部误差，但缺点是，我们将不再对用于积分解的方法有一个适当的误差估计。我们可以使用更精确的解来估计较不精确解的误差，但反之则不行。尽管如此，这种方法，称为局部外推 [8]，仍然被许多流行的 RK 对所使用，我们将在下面的示例中看到。即使误差估计对于用于积分解的方法可能不精确，它仍然可以作为选择时间步长的良好工具。在上面的实现中，通过在为 `unew` 赋值时用 `high` 替换 `low`，可以很容易地尝试这种选择。通过这样做，我们可以观察对误差和时间步长数量的影响。

## 4.5 更高级的嵌入式 RK 方法

有许多高于 (4.8) 定义的 1(2) 对的显式 RK 对的示例。我们不会在这里提供详尽的列表，但会提到两种特别流行的方法，它们已在各种软件包中实现。第一种方法称为 Fehlberg 4(5) 或 RKF45 方法 [5]，由以下 Butcher 表定义：

$$
\begin{array}{c|cccccc}
0 & & & & & & \\
\frac{1}{4} & \frac{1}{4} & & & & & \\
\frac{3}{8} & \frac{3}{32} & \frac{9}{32} & & & & \\
\frac{12}{13} & \frac{1932}{2197} & -\frac{7200}{2197} & \frac{7296}{2197} & & & \\
1 & \frac{439}{216} & -8 & \frac{3680}{513} & -\frac{845}{4104} & & \\
\frac{1}{2} & -\frac{8}{27} & 2 & -\frac{3544}{2565} & \frac{1859}{4104} & -\frac{11}{40} & \\
\hline
 & \frac{25}{216} & 0 & \frac{1408}{2565} & \frac{2197}{4104} & -\frac{1}{5} & 0 \\
 & \frac{16}{135} & 0 & \frac{6656}{12825} & \frac{28561}{56430} & -\frac{9}{50} & \frac{2}{55}
\end{array}
\qquad (4.9)
$$

在这个表中，第一行的系数 ($b_i$) 对应于四阶方法，而最后一行的系数 ($\hat{b}_i$) 对应于五阶方法。RKF45 方法的实现类似于 Euler-Heun 对，但由于阶段数和系数的增加，`advance` 方法变得更加复杂：

```python
class RKF45(AdaptiveODESolver):
    def __init__(self, f, eta=0.9):
        super().__init__(f, eta)
        self.order = 4

    def advance(self):
        u, f, t = self.u, self.f, self.t
        dt = self.dt
        c2 = 1/4; a21 = 1/4;
        c3 = 3/8; a31 = 3/32; a32 = 9/32
        c4 = 12/13; a41 = 1932/2197; a42 = -7200/2197; a43 = 7296/2197
        c5 = 1; a51 = 439/216; a52 = -8; a53 = 3680/513;
        a54 = -845/4104
        c6 = 1/2; a61 = -8/27; a62 = 2; a63 = -3544/2565;
        a64 = 1859/4104; a65 = -11/40
        b1 = 25/216; b2 = 0; b3 = 1408/2565; b4 = 2197/4104;
        b5 = -1/5; b6 = 0
        bh1 = 16/135; bh2 = 0; bh3 = 6656/12825; bh4 = 28561/56430;
        bh5 = -9/50; bh6 = 2/55

        k1 = f(t[-1], u[-1])
        k2 = f(t[-1] + c2 * dt, u[-1] + dt * (a21 * k1))
        k3 = f(t[-1] + c3 * dt, u[-1] + dt * (a31 * k1 + a32 * k2))
        k4 = f(t[-1] + c4 * dt, u[-1] + dt *
              (a41 * k1 + a42 * k2 + a43 * k3))
        k5 = f(t[-1] + c5 * dt, u[-1] + dt *
              (a51 * k1 + a52 * k2 + a53 * k3 + a54 * k4))
        k6 = f(t[-1] + c6 * dt, u[-1] +
              dt * (a61 * k1 + a62 * k2 + a63 * k3
                    + a64 * k4 + a65 * k5))

        low = dt * (b1 * k1 + b3 * k3 + b4 * k4 + b5 * k5)
        high = dt * (bh1 * k1 + bh3 * k3 + bh4 * k4
                    + bh5 * k5 + bh6 * k6)
        unew = u[-1] + low
        error = np.linalg.norm(high - low)

        return unew, error
```

`advance` 方法可以写得更简洁，但我们选择保持前面介绍的显式 RK 方法的结构。

另一种众所周知且广泛使用的 ERK 方法对是 Dormand-Prince 方法 [4]，它是一个七阶段方法，具有以下系数：

| 0 | | | | | | |
|---|---|---|---|---|---|---|
| 1/5 | 1/5 | | | | | |
| 3/10 | 3/40 | 9/40 | | | | |
| 4/5 | 44/45 | -56/15 | 32/9 | | | |
| 8/9 | 19372/6561 | -25360/2187 | 64448/6561 | -212/729 | | |
| 1 | 9017/3168 | -355/33 | 46732/5247 | 49/176 | -5103/18656 | |
| 1 | 35/84 | 0 | 500/1113 | 125/192 | -2187/6784 | 11/84 |
| $y_n$ | 35/384 | 0 | 500/1113 | 125/192 | -2187/6784 | 11/84 | 0 |
| $\hat{y}_n$ | 5179/57600 | 0 | 7571/16695 | 393/640 | -92097/339200 | 187/2100 | 1/40 |

该方法针对上述局部外推方法进行了优化，其中高阶方法用于推进解，而较不精确的方法用于步长选择。其他方面与 RKF45 方法类似。Dormand-Prince 方法已在许多软件工具中实现，包括 Matlab 中流行的 ode45 函数（The Math Works, Inc. MATLAB. Version 2023a）。

隐式 RK 方法也可以包含嵌入式方法。其基本思想与显式方法相同，尽管对于刚性问题，步长选择往往更具挑战性。对于刚性问题的一个关键要求是，主方法和误差估计器都必须具有良好的稳定性。刚性问题对误差控制算法提出了挑战，简单的算法如 (4.4) 通常会在步长和局部误差上经历大的波动。关于这些挑战的详细讨论，请参考 [1,9]。

作为具有误差控制的隐式方法的一个例子，我们可以将 (3.17) 中的 TR-BDF2 方法扩展为包含一个用于误差估计的三阶方法。扩展的 Butcher 表为

| 0 | 0 | | | |
|---|---|---|---|---|
| $2\gamma$ | $\gamma$ | $\gamma$ | 0 | |
| 1 | $\beta$ | $\beta$ | $\gamma$ | |
| | $\beta$ | $\beta$ | $\gamma$ | |
| | $(1-\beta)/3$ | $(3\beta+1)/3$ | $\gamma/3$ | |

(4.10)

其中 $\gamma = 1 - \sqrt{2}/2$，$\beta = \sqrt{2}/4$，最后一行系数定义了三阶方法。这个三阶方法不是 L-稳定的，因此对于刚性问题，最好使用二阶方法推进解，而使用更精确的方法进行时间步长控制。对于嵌入式 RK 对的两种方法都实现 L-稳定性是理想的，但通常不可能，我们需要接受误差估计器稍弱的稳定性要求，如 [13] 中所讨论的。

在实现自适应 TR-BDF2 和其他隐式方法时，我们需要将前面提到的 `AdaptiveODESolver` 类的特性与第 3 章介绍的 `ImplicitRK` 层次结构中的工具结合起来。

第3章。具体而言，自适应隐式RK方法需要从**AdaptiveODESolver**中获取**solve**和**new_step_size**方法，而计算阶段导数的所有代码都可以直接从**ImplicitRK**类中复用。一种方便地复用两个不同类功能的方法是使用*多重继承*，即我们定义一个新类作为两个不同基类的子类。例如，一个自适应ESDIRK方法的基类可以如下实现：

```
class AdaptiveESDIRK(AdaptiveODESolver, ESDIRK):
```

这仅仅表明新类继承了**AdaptiveODESolver**类和**ImplicitRK**类的所有方法。前面提到的**ImplicitRK**类的通用设计是在构造函数中定义方法系数，并使用通用的**advance**方法，这使得将其用于自适应隐式方法非常方便。然而，**advance**方法需要在我们的**AdaptiveImplicitRK**基类中从**ImplicitRK**覆盖，因为我们需要该方法除了返回更新后的解之外，还要返回误差。所有其他方法都可以直接从**AdaptiveODESolver**或**ImplicitRK**复用。因此，新类的合适实现可能如下所示：

```
class AdaptiveESDIRK(AdaptiveODESolver, ESDIRK):
    def advance(self):
        b = self.b
        e = self.e
        u = self.u
        dt = self.dt
        k = self.solve_stages()
        u_step = dt * sum(b_ * k_ for b_, k_ in zip(b, k))
        error = dt * sum(e_ * k_ for e_, k_ in zip(e, k))

        u_new = u[-1] + u_step
        error_norm = np.linalg.norm(error)
        return u_new, error_norm
```

在此实现中，我们假设构造函数定义了前面使用的所有RK方法参数，以及一组参数**self.e**，由 $e_i = b_i - \hat{b}_i$ 定义，其中 $i = 1, \dots, n$，这些参数用于误差计算。除了计算误差的两行代码外，该方法与**ImplicitRK**类中所有先前子类使用的通用**advance**方法完全相同。因此，人们可能会想，这个方法是否应该放在隐式RK方法的通用基类中，例如**AdaptiveImplicitRK**，以便它可以在SDIRK、ESDIRK和Radau类的自适应版本中使用。然而，Radau方法的自适应版本使用了略有不同的误差计算，因为对于p阶的Radau方法，不可能构造一个p-1阶的嵌入方法。因此，对于自适应求解器，advance方法的通用性稍差，为ESDIRK方法单独实现它更为方便。关于Radau方法自适应版本的更多细节可以在[9]中找到。

尽管多重继承提供了一种方便的方式来复用我们现有类的功能，但它也带来了类层次结构可能变得复杂和混乱的风险。特别是，我们的**AdaptiveESDIRK**类继承自**AdaptiveODESolver**和**ESDIRK**，而它们都是**ODESolver**的子类，这一事实可能引发一个众所周知的歧义，称为*菱形问题*。如果，例如，我们在**ODESolver**中定义一个方法，在**AdaptiveODESolver**和**ESDIRK**中都用特殊版本覆盖它，然后从**AdaptiveESDIRK**的实例中调用它，就会出现这个问题。那么，我们调用的是**AdaptiveODESolver**中实现的版本还是**ESDIRK**中的版本？答案由Python所谓的*方法解析顺序*决定，它首先根据类层次结构中的“接近度”决定继承哪个方法，然后根据类定义中基类的顺序。在我们特定的例子中，**AdaptiveESDIRK**类与**AdaptiveODESolver**和**ESDIRK**的距离相等，因为它同时是两者的直接子类。因此，调用的方法将是**AdaptiveODESolver**中的版本，因为它在类定义中首先列出。在我们相对简单的类层次结构中，没有这样的歧义，即使我们使用多重继承，确定调用哪些方法也不应太困难，但这是一个值得注意的潜在混淆来源。

既然我们有了**AdaptiveESDIRK**基类，我们就可以如下实现TR-BDF2方法的自适应版本：

```
class TR_BDF2_Adaptive(AdaptiveESDIRK):
    def __init__(self, f, eta=0.9):
        super().__init__(f, eta)  # 调用 AdaptiveODESolver.__init__
        self.stages = 3
        self.order = 2
        gamma = 1 - np.sqrt(2) / 2
        beta = np.sqrt(2) / 4
        self.gamma = gamma
        self.a = np.array([[0, 0, 0],
                          [gamma, gamma, 0],
                          [beta, beta, gamma]])
        self.c = np.array([0, 2 * gamma, 1])
        self.b = np.array([beta, beta, gamma])
        bh = np.array([(1 - beta) / 3, (3 * beta + 1) / 3, gamma / 3])
        self.e = self.b - bh
```

为了说明这个求解器类的使用，我们可以回到本章前面介绍的Hodgkin-Huxley模型。假设该模型在文件`hodgkinhuxley.py`中实现为一个类，以下代码求解该模型并绘制跨膜电位：

```
from AdaptiveImplicitRK import TR_BDF2_Adaptive
from hodgkinhuxley import HodgkinHuxley
import matplotlib.pyplot as plt

model = HodgkinHuxley()
u0 = [-45, 0.31, 0.05, 0.59]
t_span = (0, 50)
tol = 0.01

solver = TR_BDF2_Adaptive(model)
solver.set_initial_condition(u0)

t, u = solver.solve(t_span, tol)

plt.plot(t, u[:, 0])
plt.show()
```

![](img/13b31252938b8cb8388cc42388dd3d65_86_0.png)

**图 4.2** Hodgkin-Huxley模型的解。实线是使用SciPy `solve_ivp`计算的参考解，而+-标记是自适应TR-BDF2求解器选择的时间步长。

解的图如图4.2所示，其中+-标记代表自适应TR-BDF2求解器选择的时间步长。显然，在静息区域使用了较大的时间步长，而在解变化迅速的区域使用了较小的步长。下表显示了三个不同求解器行为的更定量视图。每种方法在0到50ms的时间间隔内使用三个不同的容差值进行应用，最大和最小时间步长使用默认选择。“Error”列提供了全局误差的估计，该估计基于使用SciPy的`solve_ivp`函数获得的参考解计算得出。“Steps”列表示接受的时间步数，而“Rejected”表示拒绝的总步数。最后两列显示了计算过程中观察到的最小和最大时间步长。

| 求解器 | 容差 | 误差 | 步数 | 拒绝步数 | $\Delta t_{max}$ | $\Delta t_{min}$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TR-BDF2 | 1.000 | 0.0336961 | 24 | 9 | 10.533 | 0.00791 |
| TR-BDF2 | 0.100 | 0.0175664 | 43 | 14 | 9.705 | 0.00791 |
| TR-BDF2 | 0.010 | 0.0028838 | 83 | 22 | 5.328 | 0.00791 |
| RKF45 | 1.000 | 0.6702536 | 192 | 113 | 2.204 | $1.0 \cdot 10^{-5}$ |
| RKF45 | 0.100 | 0.0934201 | 118 | 58 | 1.093 | $1.0 \cdot 10^{-5}$ |
| RKF45 | 0.010 | 0.0054336 | 123 | 34 | 1.297 | 0.00791 |
| EulerHeun | 1.000 | 0.7790353 | 158 | 35 | 1.849 | 0.00791 |
| EulerHeun | 0.100 | 0.0016577 | 220 | 40 | 0.836 | 0.00791 |
| EulerHeun | 0.010 | 0.0014654 | 432 | 36 | 0.918 | 0.00251 |

此表中的数字说明了自适应ODE求解器的几个众所周知的特性和局限性。首先，我们观察到所选容差与产生的误差之间没有密切关系。当我们降低容差时，误差会变小，对于这个特定情况，误差总是小于指定的容差，但误差在不同方法之间差异很大。如前所述，时间步长的选择是为了控制*局部*误差，尽管我们期望随着容差的降低全局误差会减小，但我们不能保证全局误差会小于容差。其次，RKF45和Euler-Heun方法在容差降低时表现出相对较差的性能和不一致的行为。例如，当容差设置为最高值时，RKF45方法需要最多的步数，也拒绝了最多的步数。这种行为源于Hodgkin-Huxley模型的刚性特性，其中显式方法的时间步长主要由稳定性而非精度决定。最小时间步长 $\Delta t_{min}$ 为 $1.0 \cdot 10^{-5}$ 是发散问题的结果，这些问题会自动将时间步长设置为指定的下限。在大多数其他方法和容差的组合中，观察到的最小时间步长是第一个，由`solve`方法中的简单公式选择。还有空间为了改进这一领域，RKF45在处理刚性问题时的整体性能可以通过更精细的步长控制器来提升。然而，重要的是要指出，对于刚性问题，显式求解器永远无法达到与隐式求解器相同的性能水平。

本章介绍的思想和工具是所有具有误差控制和自动时间步长选择的RK方法的基础。这些思想相当简单，并且如图4.2所示，催生了能有效调整时间步长以控制误差的方法。然而，在实现这些方法时有许多实际的考量，我们只是触及了皮毛。例如，公式(4.4)中的时间步长控制公式可以使用从控制理论导出的更复杂的模型进行优化。[7] 初始时间步长的选择，如表中大多数求解器的最小步长$\Delta t_{min}$是第一个步长所示，也可以改进。此外，针对刚性系统提出了调整后的误差估计方法[9]。关于自动时间步长控制的全面讨论和详细探讨，我们建议参考文献[1]和[8,9]。

**开放获取** 本章根据知识共享署名4.0国际许可协议（http://creativecommons.org/licenses/by/4.0/）的条款进行许可，该协议允许在任何媒介或格式中使用、共享、改编、分发和复制，只要您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了修改。

本章中的图像或其他第三方材料包含在本章的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可协议中，并且您的预期用途不被法定法规允许或超出了允许的使用范围，您需要直接从版权所有者获得许可。

![](img/13b31252938b8cb8388cc42388dd3d65_88_0.png)

# 第5章
传染病建模

在本书中，我们完全专注于*求解*常微分方程，而没有深入探讨它们的起源或应用。在本章中，我们将注意力转向使用常微分方程进行*建模*，通过探索一类被广泛研究的、描述传染病传播的常微分方程模型。这组模型很好地展示了如何使用相对简单的常微分方程系统来建模复杂现象。我们将基于一组基本假设推导这些模型，并讨论这些假设带来的局限性。尽管我们只考虑了一个应用和一类模型，但建模过程的基本步骤适用于广泛的现实世界现象。

## 5.1 SIR模型的推导

我们的目标是建立一个模型，捕捉传染病在人群中的传播动态。这个课题具有重大的科学和社会意义，几个世纪以来一直被科学家研究，近年来由于显而易见的原因受到了更多关注。在20世纪初，Kermack和McKendrick [12]提出了预测流行病动态的经典模型，即SIR模型。"SIR"这个名字来源于它描述的三类人群：易感者（Susceptible）、感染者（Infected）和康复者（Recovered，或移除者Removed）。然而，重要的是要注意，疾病在人群中的传播是一个非常复杂的过程，为了构建一个基于常微分方程的模型，我们需要做出一些简化假设。最重要的假设是，我们不将个体视为离散实体，而只关注总人口以及上述三类人群之间的流动。我们假设一个完全混合的人群被限制在特定区域内，忽略疾病的空间传播，只关注其时间演变。我们将推导的第一个模型非常简单，但它可以很容易地扩展到涵盖全球卫生当局用于预测Covid-19、流感、埃博拉、艾滋病等疾病传播的模型。

在模型的第一个版本中，我们追踪上述三类人群：

- $S$：易感者 - 可能感染疾病的人
- $I$：感染者 - 已患病并能感染易感者的人
- $R$：康复者 - 已康复并获得免疫力的人

在数学上，我们将这些类别表示为函数$S(t)$、$I(t)$、$R(t)$，分别表示每个类别中的人数。我们的目标是推导出$S(t)$、$I(t)$、$R(t)$的一组方程，然后求解这些方程以预测疾病的传播。

为了推导模型方程，我们首先考虑一个时间间隔$\Delta t$内的动态，我们的目标是推导出在此时间间隔内三类人群之间转换人数的数学表达式。模型的关键在于描述个体如何从$S$转变为$I$，即易感个体如何被已感染者感染。由于传染病主要通过直接接触传播，我们需要建立易感个体和感染者之间接触次数的数学描述。我们做出以下假设：

- $S$类别的个体每天与大约恒定数量的人接触，因此在时间间隔$\Delta t$内的接触次数与$\Delta t$成正比。
- 这些接触中涉及感染者的概率与感染者占总人口的比例成正比，即与$I/N$成正比，其中$N = S + I + R$。

基于这些假设，单个易感者被感染的概率与$\Delta t I/N$成正比。总感染人数可以表示为$\beta S I/N$，其中$\beta$是一个常数，表示感染者遇到并感染易感者的概率。$\beta$的值取决于疾病的传染性和人群的行为，下文将进一步讨论。新个体的感染导致$S$减少，$I$相应增加，从而得到以下方程：

$$S(t + \Delta t) = S(t) - \Delta t \beta \frac{S(t)I(t)}{N},$$
$$I(t + \Delta t) = I(t) + \Delta t \beta \frac{S(t)I(t)}{N}.$$

这两个方程代表了本章涵盖的所有模型的关键组成部分。它们被表述为*差分方程*，并且可以很容易地转换为常微分方程。更高级的模型通常通过添加更多类别和它们之间更多的转换来推导，但单个转换与这里呈现的非常相似。

![](img/13b31252938b8cb8388cc42388dd3d65_91_0.png)

**图 5.1** 最简单的SIR模型的图形表示，其中人们从易感状态（$S$）转变为感染状态（$I$），然后进入康复状态（$R$），获得对疾病的免疫力。

我们还需要对从$I$类别到$R$类别的转换进行建模。同样考虑一个小的时间间隔$\Delta t$，可以合理地假设感染个体中有一部分$\Delta t \nu$康复并转移到$R$类别。这里$\nu$是一个描述疾病时间动态的常数。$R$的增加由下式给出：

$$R(t + \Delta t) = R(t) + \Delta t \nu I(t),$$

此外，我们需要在$I$的平衡方程中减去相同的项，因为个体从$I$移动到$R$。因此，我们有：

$$I(t + \Delta t) = I(t) + \Delta t \beta S(t)I(t) - \Delta t \nu I(t).$$

我们现在得到了关于$S$、$I$和$R$的三个方程：

$$S(t + \Delta t) = S(t) - \Delta t \beta \frac{S(t)I(t)}{N}, \tag{5.1}$$
$$I(t + \Delta t) = I(t) + \Delta t \beta \frac{S(t)I(t)}{N} - \Delta t \nu I(t), \tag{5.2}$$
$$R(t + \Delta t) = R(t) + \Delta t \nu I(t). \tag{5.3}$$

这些方程构成了一个差分方程组，附录A中有更详细的讨论。虽然我们可以使用附录A中的技术求解当前形式的方程，但将模型表述为常微分方程组并应用前面章节推导的常微分方程求解器更为方便。

为了将差分方程转换为常微分方程，我们首先将所有方程除以$\Delta t$并重新整理，得到

## 5.1 SIR 模型

$$\frac{S(t+\Delta t)-S(t)}{\Delta t} = -\beta \frac{S(t)I(t)}{N},$$
$$\frac{I(t+\Delta t)-I(t)}{\Delta t} = \beta \frac{S(t)I(t)}{N} - \nu I(t),$$
$$\frac{R(t+\Delta t)-R(t)}{\Delta t} = \nu I(t).$$

我们看到，令 $\Delta t \to 0$，左侧就变成了导数：

$$S'(t) = -\beta \frac{SI}{N},$$
$$I'(t) = \beta \frac{SI}{N} - \nu I,$$
$$R'(t) = \nu I,$$

其中，如上所述，$N = S + I + R$。^1 如果我们将三个方程相加，会发现 $N'(t) = S'(t) + I'(t) + R'(t) = 0$，这意味着总人口 $N$ 是常数。方程 (5.7)-(5.9) 构成了一个包含三个常微分方程的系统，我们将求解它以找到未知函数 $S(t)$、$I(t)$、$R(t)$。为了求解这些方程，我们需要指定初始条件 $S(0)$（多数）、$I(0)$（少数）和 $R(0)$（=0），以及参数 $\beta$ 和 $\nu$。

在模型的实际应用中，参数估计可能是一个主要挑战。我们可以根据 $1/\nu$ 是疾病的平均恢复时间这一事实来估计 $\nu$，这通常可以从早期病例中确定。然而，估计感染率 $\beta$ 更具挑战性，因为它将众多生物学和社会学因素浓缩为一个值。它取决于疾病的传染性和人群内的相互作用，对于一种新疾病来说，通常难以估计。在全球大流行中，人群的行为在不同国家之间存在差异，并且随时间变化。因此，$\beta$ 通常需要针对疾病爆发的不同地区和阶段进行调整。

流行病学家经常提到流行病的基本再生数 $R0$，它代表一个感染者平均感染的新个体数量。临界值是 $R0 = 1$，因为如果 $R0 < 1$，流行病将会减弱；如果 $R0 > 1$，它将呈指数增长。在我们这里考虑的简单模型中，$R0$ 和 $\beta$ 之间的关系由 $R0 = \beta/\nu$ 给出，因为 $\beta$ 衡量的是单位时间内的疾病传播次数，而 $1/\nu$ 是传染期的平均持续时间。请注意 SIR 模型中的 $R$ 类别（特别是其初始值 $R(0)$）与基本再生数 $R0$ 之间可能存在的混淆。$R0$ 和 $\beta$ 这两个量并非直接相关，这种表示法可能不是最优的。然而，我们在此使用它是因为它在流行病学领域已被广泛接受。

尽管方程组 (5.7)-(5.9) 看起来简单，但推导解析解并不容易。对于特定应用，通常可以进行简化以获得简单的解析解。例如，在研究流行病的早期阶段时，重点通常放在 $I$ 类别上。由于在此阶段感染病例数量相对于总人口较少，因此可以合理地假设 $S$ 近似恒定且等于 $N$。将 $S \approx N$ 代入 (5.8)，我们得到一个描述指数增长的简单方程，其解为

$$I(t) = I_0 e^{(\beta - \nu)t}. \tag{5.10}$$

这样的近似公式可能非常有用，特别是用于估计模型的参数。在流行病的早期阶段，感染人数通常遵循指数曲线，我们可以拟合模型的参数，使 (5.10) 符合观察到的动态。我们也可以将这个简单模型的行为与上面引入的基本再生数 $R0$ 联系起来。当 $R0 = \beta/\nu$ 时，$R0 > 1$ 会导致 (5.10) 中的指数为正，而 $R0 < 1$ 会导致指数为负，$I(t)$ 下降。然而，为了完全描述流行病的动态，我们需要求解完整的常微分方程组，这需要像前面章节中开发的数值求解器。

### 使用 ODESystem 类层次结构求解 SIR 模型

我们可以使用前面章节开发的求解器工具轻松求解给定 (5.7)-(5.9) 的 SIR 模型。对于典型的参数值，模型不是刚性的，显式 RK 求解器效果良好。例如，一个将 SIR 模型实现为函数并使用四阶 RK 方法求解的简单代码可能如下所示：

```python
from ODESolver import RungeKutta4
import numpy as np
import matplotlib.pyplot as plt

def SIR_model(t, u):
    beta = 0.001
    nu = 1 / 7.0
    S, I, R = u[0], u[1], u[2]
    dS = -beta * S * I
    dI = beta * S * I - nu * I
    dR = nu * I
    return [dS, dI, dR]

S0 = 1000
I0 = 1
R0 = 0

solver = RungeKutta4(SIR_model)
solver.set_initial_condition([S0, I0, R0])
t_span = (0, 100)
t, u = solver.solve(t_span, N=101)
S = u[:, 0]
I = u[:, 1]
R = u[:, 2]

plt.plot(t, S, t, I, t, R)
plt.show()
```

结果图如图 5.2 所示。

### SIR 模型的类实现

如上所述，估计模型中的参数通常具有挑战性。事实上，这类模型最重要的应用之一是预测新的未知疾病的动态，例如在全球 Covid-19 大流行期间。准确预测疾病病例数对于规划有效的疫情应对措施至关重要。然而，对于一种新疾病，大多数模型参数都是未知的，并且缺乏数据使得它们难以估计。有方法可以从早期疾病动态中估计参数，但估计值将包含很大的不确定性，而了解疾病动态的一个常见策略是针对多组参数运行模型，以探索不同的爆发情景。我们可以轻松地为多个 `beta` 和 `nu` 值运行上面的代码。然而，不便的是，两个参数都硬编码为 `SIR_model` 函数中的局部变量，因为这要求我们为每个想要使用的新参数值手动编辑代码。正如我们之前看到的，将这种参数化函数表示为类要好得多。在类中，参数可以在构造函数中设置，函数本身在 `__call__` 方法中实现。SIR 模型的类可能如下所示：

```python
class SIR:
    def __init__(self, beta, nu):
        self.beta = beta
        self.nu = nu

    def __call__(self, t, u):
        S, I, R = u[0], u[1], u[2]
        dS = -self.beta * S * I
        dI = self.beta * S * I - self.nu * I
        dR = self.nu * I
        return [dS, dI, dR]
```

与前面章节讨论的模型一样，该类的使用与上面的 `SIR_model` 函数非常相似。我们使用特定的 `beta` 和 `nu` 值创建类的实例，然后可以将此实例传递给 ODE 求解器，就像任何常规 Python 函数一样。

![图 5.2](img/13b31252938b8cb8388cc42388dd3d65_95_0.png)

图 5.2 最简单版本的 SIR 模型的解，显示了每个类别（$S$、$I$ 和 $R$）的人数随时间的变化。

## 5.2 扩展 SIR 模型

SIR 模型本身，以其最简单的形式，很少用于现实世界疾病的预测模拟。然而，该模型的各种扩展被广泛用于更好地捕捉不同传染病的动态。在本节中，我们将探讨一些基于简单 SIR 模型构建块的此类扩展。

### 无终身免疫的 SIR 模型

模型的一个修改是移除终身免疫的假设。原始模型 (5.7)-(5.9) 描述了向 $R$ 类别的单向流动，如果模型在足够长的时间区间上求解，整个人口最终都会过渡到 $R$。然而，这种情况对于许多疾病来说并不现实，因为免疫力往往会随时间减弱。在模型中，这种损失可以通过从 $R$ 类别泄漏回 $S$ 来描述。如果我们引入参数 $\gamma$ 来描述这种流动（$1/\gamma$ 是平均免疫时间），修改后的方程组如下：

$$S'(t) = -\beta SI/N + \gamma R,$$
$$I'(t) = \beta SI/N - \nu I,$$
$$R'(t) = \nu I - \gamma R.$$

与原始模型类似，$R$ 的减少伴随着 $S$ 的等量增加，从而保持总人口恒定。

^1 SIR 模型的一个更简单版本也常用，其中疾病传播项没有按 $N$ 缩放。方程 (5.8) 则变为 $S' = -\beta SI$，(5.8) 也类似地修改。由于 $N$ 是常数，两个模型是等价的，但 (5.7)-(5.9) 中的版本在现实世界应用中更常见，并且给出了 $\beta$ 与再生数等常见参数之间更紧密的关系。

$S + I + R$ 的总和。该模型可以通过对上述 SIR 类进行直接扩展来实现。我们只需在构造函数中添加一个额外参数，并在 dS 和 dR 方程中加入额外的项。通过选择不同的参数值，该模型可能展现出比最简单的 SIR 模型有趣得多的动力学行为。一个示例解如图 5.3 所示。这里，我们设置 $\beta = 0.001$，$\nu = 1/7.0$，$\gamma = 1.0/50$。这些值假设疾病的平均持续时间为七天，免疫力的平均持续时间为 50 天。

![](img/13b31252938b8cb8388cc42388dd3d65_96_0.png)

**用于捕捉潜伏期的 SEIR 模型。** SEIR 模型可用于解释许多重要传染病中观察到的潜伏期。在此期间，个体已被感染但自身尚未具有传染性。为了将这一方面纳入模型，我们可以添加一个额外的类别 E（代表暴露）。当人们被感染时，他们进入 E 类别，而不是直接过渡到感染（I）状态。然后他们逐渐过渡到感染状态，在那里他们也可以感染他人。易感人群如何被感染的模型与普通 SIR 模型相同。这样的 SEIR 模型如图 5.4 所示，其常微分方程可能如下所示：

$$S'(t) = -\beta SI/N + \gamma R,$$
$$E'(t) = \beta SI/N - \mu E,$$
$$I'(t) = \mu E - \nu I,$$
$$R'(t) = \nu I - \gamma R.$$

请注意，模型的整体结构保持不变。由于总人口是守恒的，所有项在模型中都以相反的符号出现两次，从而保持平衡。一个类别的减少总是与另一个类别的等量增加相匹配。了解模型中的这些基本性质总是有用的，因为它们可以在计算出的解中轻松验证，并可能揭示实现中的错误。

![](img/13b31252938b8cb8388cc42388dd3d65_97_0.png)

**图 5.4** SEIR 模型示意图，无终身免疫。

同样，模型的这一小扩展并不会使其求解变得困难得多。以下代码展示了如何将 SEIR 模型实现为一个类，并使用 ODESolver 层次结构进行求解的示例：

```python
from ODESolver import RungeKutta4
import numpy as np
import matplotlib.pyplot as plt

class SEIR:
    def __init__(self, beta, mu, nu, gamma):
        self.beta = beta
        self.mu = mu
        self.nu = nu
        self.gamma = gamma

    def __call__(self, t, u):
        S, E, I, R = u
        N = S + I + R + E
        dS = -self.beta * S * I / N + self.gamma * R
        dE = self.beta * S * I / N - self.mu * E
        dI = self.mu * E - self.nu * I
        dR = self.nu * I - self.gamma * R
        return [dS, dE, dI, dR]

S0 = 1000
E0 = 0
I0 = 1
R0 = 0
model = SEIR(beta=1.0, mu=1.0 / 5, nu=1.0 / 7, gamma=1.0 / 50)

solver = RungeKutta4(model)
solver.set_initial_condition([S0, E0, I0, R0])
t_span = (0, 100)
t, u = solver.solve(t_span, N=101)
S = u[:, 0]
E = u[:, 1]
I = u[:, 2]
R = u[:, 3]

plt.plot(t, S, t, E, t, I, t, R)
plt.show()
```

## 5.3 新冠肺炎大流行模型

前面提到的模型可以通过引入额外的人群类别以及这些类别之间可能更多的相互作用，来适应描述更复杂的疾病行为。现在，我们将探讨 SEIR 模型的一个扩展，该扩展被挪威卫生当局用于预测 2020 年和 2021 年新冠肺炎大流行的传播。在这种情况下，我们将推导出一个常微分方程组模型，类似于前面讨论的模型，而实际用于向卫生当局提供新冠肺炎预测的模型是一个随机模型。² 随机模型比确定性常微分方程版本提供更大的灵活性，因为它们考虑了疾病传播中固有的随机性和变异性。在随机 SIR 模型中，疾病传播被认为是一个随机过程，这意味着个体被感染的概率不是固定的，而是取决于随机事件和与感染个体的偶然相遇。随机模型不使用确定性方程来建模每个隔间中的个体数量和隔间之间的过渡，而是使用概率分布并将过渡建模为随机过程，而不是由常微分方程描述的连续通量。随机模型的一个优点是它们可以更容易地纳入感染后随时间变化的模型参数等动态特性。例如，传染性（β）通常遵循钟形曲线，在感染后逐渐增加，几天后达到峰值，然后下降。与这里考虑的假设 I 类别中所有个体的 β 恒定的确定性常微分方程模型相比，这种行为更容易在随机模型中纳入。然而，两种模型类型的整体结构和动力学是完全相同的，并且在

> ²参见 https://github.com/folkehelseinstituttet/spread

特定的模型参数选择下，随机模型和确定性模型变得等价。关于随机和确定性流行病学模型的讨论，请参阅 [6]。

新冠肺炎的一个重要特征是，人们可能被感染并能够感染他人，即使他们没有表现出任何症状。这一属性极大地影响了疾病的传播，因为被感染者没有意识到自己的状况，因此不会采取预防措施来防止传播。已经确定了两个不同的无症状但具有传染性的人群：

- 一定数量的人被感染，但从未出现任何症状，或者症状非常轻微，以至于被误认为是其他轻微的呼吸道感染。这些无症状者仍然可以感染他人，但传染性低于有症状组。因此，他们需要被视为一个单独的类别。
- 另一个群体，可能对疾病动力学更为重要，由那些被感染并将出现症状但症状尚未显现的人组成。然而，与简单 SEIR 模型中的*暴露*（$E$）类别个体不同，他们仍然能够感染他人。

为了对这两组人进行建模，我们在前面介绍的 SEIR 模型中引入了两个新的隔间。我们将暴露类别分为两个，$E_1$ 和 $E_2$，其中前者代表不具传染性的个体，后者代表能够感染他人的个体。类似地，我们将 $I$ 类别分为有症状的 $I$ 和无症状的 $I_a$ 组。从 $S$ 到 $E_1$ 的过渡遵循与 SEIR 模型中类似的模式。然而，从 $E_1$ 开始，人们可以遵循两种可能的轨迹之一：一些人移动到 $E_2$，然后到 $I$，最后到 $R$，而另一些人则直接过渡到 $I_a$，然后到 $R$。该模型如图 5.5 所示。由于有两个不同的 $E$ 类别和两个不同的 $I$ 类别，我们将该模型称为 SEEIIR 模型。

![](img/13b31252938b8cb8388cc42388dd3d65_99_0.png)

**图 5.5** 新冠肺炎流行病模型示意图，包含两种不同的疾病轨迹。

SEEIR 模型方程的推导类似于前面讨论的更简单的模型，但涉及更多的方程和更多的项。SEEIR 模型中最重要的扩展是包含了三类传染性人群：$E_2$、$I$ 和 $I_a$。这些类别中的每一个都与 $S$ 类别相互作用以产生新的感染，我们以与之前相同的方式对其进行建模。在时间间隔 $\Delta t$ 内，从 $S$ 到 $E_1$ 的通量由三部分组成：

- 被 $I$ 中的人感染：$\beta \Delta t S I / N$
- 被 $I_a$ 中的人感染：$r_{ia} \beta \Delta t S I_a / N$
- 被 $E_2$ 中的人感染：$r_{e2} \beta \Delta t S E_2 / N$

我们允许这三个类别具有不同的传染性水平，通过一个主要传染性参数 $\beta$ 和两个参数 $r_{ia}, r_{e2}$ 来缩放两个相应组的传染性。通过考虑所有三个贡献，并按照与之前相同的步骤构建差分方程，然后构建常微分方程，我们得到 $S$ 类别的以下方程：

$$S'(t) = -\beta \frac{SI}{N} - r_{ia} \beta \frac{SI_a}{N} - r_{e2} \beta \frac{SE_2}{N}. \tag{5.11}$$

当人们被感染时，他们从 $S$ 移动到 $E_1$。因此，相同的三个项必须以相反的符号出现在 $E_1$ 的方程中。此外，$E_1$ 中的人将移动到 $E_2$ 或 $I_a$。因此，我们有

$$E_1'(t) = \beta \frac{SI}{N} + r_{ia} \beta \frac{SI_a}{N} + r_{e2} \beta \frac{SE_2}{N} - \lambda_1(1-p_a)E_1 - \lambda_1 p_a E_1$$
$$= \beta \frac{SI}{N} + r_{ia} \beta \frac{SI_a}{N} + r_{e2} \beta \frac{SE_2}{N} - \lambda_1 E_1.$$

这里，$p_a$ 是一个参数，描述了从未出现症状的感染者比例，而 $1/\lambda_1$ 代表非传染性潜伏期的平均持续时间。项 $\lambda_1(1-p_a)E_1$ 代表移动到 $E_2$ 的人，$\lambda_1 p_a E_1$ 是移动到 $I_a$ 的人。在 $E_1$ 的方程中，我们可以将这两个通量合并为一个项，但在 $E_2$ 和 $I_a$ 的方程中必须分别考虑它们。

转到图 5.5 中的下一步，我们分别考虑两条轨迹。从出现症状的人群开始，$E_2$ 隔间接收来自 $E_1$ 的流入，并随着人们移动到感染 $I$ 类别而经历流出。同时，$I$ 类别接收来自 $E_2$ 的流入，并经历流向 $R$ 的流出。这两个类别的常微分方程变为

$$E_2'(t) = \lambda_1(1-p_a)E_1 - \lambda_2 E_2,$$
$$I'(t) = \lambda_2 E_2 - \mu I,$$

其中 $1/\lambda_2$ 和 $1/\mu$ 分别代表 $E_2$ 和 $I$ 阶段的平均持续时间。无症状疾病轨迹的模型稍微简单一些，$I_a$ 接收来自 $E_1$ 的流入，并直接失去人员流向 $R$。我们有

$$I_a'(t) = \lambda_1 p_a E_1 - \mu I_a,$$

其中我们假设 $I_a$ 期的持续时间与 $I$ 期相同，即 $1/\mu$。最后，康复类别的动态变化由以下方程描述：

$R'(t) = \mu I + \mu I_a$。

请注意，我们不考虑从 $R$ 类别流回 $S$ 类别的情况，因此我们实际上假设了终身免疫。这一假设对于 Covid-19 来说并不正确，但在疫情早期阶段，免疫持续时间在很大程度上是未知的，因此模型中未考虑免疫力的丧失。

总而言之，SEEIIR 模型的完整常微分方程组可以写为：

$S'(t) = -\beta \frac{SI}{N} - r_{ia}\beta \frac{SI_a}{N} - r_{e2}\beta \frac{SE_2}{N}$,

$E_1'(t) = \beta \frac{SI}{N} + r_{ia}\beta \frac{SI_a}{N} + r_{e2}\beta \frac{SE_2}{N} - \lambda_1 E_1$,

$E_2'(t) = \lambda_1 (1 - p_a) E_1 - \lambda_2 E_2$,

$I'(t) = \lambda_2 E_2 - \mu I$,

$I_a'(t) = \lambda_1 p_a E_1 - \mu I_a$,

$R'(t) = \mu (I + I_a)$。

该模型的默认参数可以如下选择：

| 参数 | 值 |
| :--- | :--- |
| $\beta$ | 0.33 |
| $r_{ia}$ | 0.1 |
| $r_{e2}$ | 1.25 |
| $\lambda_1$ | 0.33 |
| $\lambda_2$ | 0.5 |
| $p_a$ | 0.4 |
| $\mu$ | 0.2 |

这些参数与挪威卫生当局用于模拟 Covid-19 疫情早期阶段的参数相似。在此期间，疾病的行为在很大程度上是未知的，估计人群中的病例数量具有挑战性。因此，拟合参数值很困难，并且它们带有相当大的不确定性。如前所述，最难估计的参数是与传染性和疾病传播相关的参数，在本模型中即为 $\beta, r_{ia}$ 和 $r_{e2}$。在整个疫情期间，这些参数已多次更新，以反映关于疾病的新知识以及由于新突变或人群行为变化导致的实际疾病传播变化。

值得注意的是，我们设定了 $r_{e2} > 1$，这表明 $E_2$ 类别中的人比 $I$ 类别中的感染者更具传染性。这一假设反映了 $E_2$ 组是无症状的，因此该组的人可能更具流动性，并且可能比 $I$ 组的人感染更多人。另一方面，$I_a$ 组也是无症状的，因此可能有正常的社交互动，但假设这些人的病毒载量非常低。因此，他们的传染性低于出现症状的人，这体现在 $r_{ia}$ 的低值上。

参数 $\mu, \lambda_1$ 和 $\lambda_2$ 的单位是天$^{-1}$。因此，有症状疾病期的平均持续时间为五天（$1/\mu$），无传染性的潜伏期平均持续三天（$1/\lambda_1$），而传染性潜伏期（$E_2$）的平均持续时间为两天（$1/\lambda_2$）。在这个具有多个传染性类别的模型中，基本再生数计算如下：

$$R0 = r_{e2}\beta/\lambda_2 + r_{ia}\beta/\mu + \beta/\mu,$$

因为 $E_2$ 期的平均持续时间是 $1/\lambda_2$，而 $I$ 和 $Ia$ 的平均持续时间都是 $1/\mu$。上述参数选择得出 $R0 \approx 2.62$，这是公共卫生研究所（FHI）用于模拟 2020 年 2 月中旬至 3 月中旬挪威疫情早期阶段的值。

![](img/13b31252938b8cb8388cc42388dd3d65_102_0.png)

**图 5.6** 使用默认参数值求解 SEEIIR 模型的结果，这些参数值与挪威卫生当局在 Covid-19 大流行早期阶段使用的值相似。

尽管当前模型比之前的模型稍微复杂一些，但实现方式并没有太大不同。类实现可能如下所示：

```
class SEEIIR:
    def __init__(self, beta=0.33, r_ia=0.1,
                 r_e2=1.25, lmbda_1=0.33,
                 lmbda_2=0.5, p_a=0.4, mu=0.2):

        self.beta = beta
        self.r_ia = r_ia
        self.r_e2 = r_e2
        self.lmbda_1 = lmbda_1
        self.lmbda_2 = lmbda_2
        self.p_a = p_a
        self.mu = mu

    def __call__(self, t, u):
        beta = self.beta
        r_ia = self.r_ia
        r_e2 = self.r_e2
        lmbda_1 = self.lmbda_1
        lmbda_2 = self.lmbda_2
        p_a = self.p_a
        mu = self.mu

        S, E1, E2, I, Ia, R = u
        N = sum(u)
        dS = -beta * S * I / N - r_ia * beta * S * Ia / N \
             - r_e2 * beta * S * E2 / N
        dE1 = beta * S * I / N + r_ia * beta * S * Ia / N \
              + r_e2 * beta * S * E2 / N - lmbda_1 * E1
        dE2 = lmbda_1 * (1 - p_a) * E1 - lmbda_2 * E2
        dI = lmbda_2 * E2 - mu * I
        dIa = lmbda_1 * p_a * E1 - mu * Ia
        dR = mu * (I + Ia)
        return [dS, dE1, dE2, dI, dIa, dR]
```

该模型可以使用 ODESolver 层次结构中可用的任何方法求解，类似于前面讨论的更简单的模型。图 5.6 显示了使用默认参数值的示例解。需要注意的是，由于上述参数基于疫情初期没有实施任何限制措施的阶段，因此该解可以被解释为如果挪威没有实施政府限制措施，疫情可能的最坏情况。

虽然 $I$ 类别的图表乍一看可能不太引人注目，但仔细观察会发现峰值略高于 14 万人。考虑到当时可用的知识有限，特别是关于 Covid-19 的严重程度，14 万人同时感染的情景引起卫生当局的担忧也就不足为奇了。从曲线中另一个有趣的观察是，$S$ 类别在远低于总人口数的地方趋于平缓。这种行为体现了群体免疫的概念，即当足够多的人对疾病免疫时，即使许多人仍然易感，疾病也会停止传播。众所周知，2020 年初春，大多数国家实施了严格的限制措施，因此无法确定这种最坏情况是否曾经发生过。为了准确捕捉挪威疫情的实际动态，我们需要通过将 $\beta$ 参数设为时间的函数来纳入社会变化和传染性随时间变化的影响。例如，我们可以将其定义为分段常数函数，以匹配观察到的数据趋势。

**开放获取** 本章根据知识共享署名 4.0 国际许可协议（http://creativecommons.org/licenses/by/4.0/）的条款进行许可，该协议允许在任何媒体或格式中使用、共享、改编、分发和复制，只要您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。

本章中的图像或其他第三方材料包含在本章的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可协议中，并且您的预期用途不受法定法规允许或超出允许范围，您需要直接从版权所有者处获得许可。

![](img/13b31252938b8cb8388cc42388dd3d65_104_0.png)

# 附录 A
差分方程的编程

尽管这些笔记的主要重点是*微分方程*的求解器，但我们认为包含一章关于密切相关的问题类别——*差分方程*——是有用的。在关于常微分方程的书中包含这个主题的主要动机是强调这两类问题之间的相似性，特别是求解方法及其实现的相似性。实际上，数值求解常微分方程可以看作是一个两步过程。首先，应用数值方法将*微分方程*转化为*差分方程*，然后使用简单的 for 循环求解这些方程。差分方程的标准表述非常容易转化为计算机程序，一些读者可能会发现在学习常微分方程之前先学习这些方程更容易。在本章中，我们还将涉及著名的序列和级数，它们在常微分方程的数值求解和其他领域都有重要应用。

## A.1 序列与差分方程

序列是数学中的一个核心主题，在数值分析和科学计算中有重要应用。在最一般的意义上，序列只是一组数字的集合：

$x_0, x_1, x_2, \dots, x_n, \dots$

对于某些序列，我们可以推导出一个公式，将第 $n$ 个数 $x_n$ 表示为 $n$ 的函数。例如，考虑所有奇数的序列：

$1, 3, 5, 7, \dots$

对于这个序列，我们可以写出第 $n$ 项的简单公式：

$x_n = 2n + 1,$

我们可以用这个公式以紧凑的形式表示完整的序列：

$(x_n)_{n=0}^{\infty}, \quad x_n = 2n+1.$

序列的其他例子包括

$1, 4, 9, 16, 25, \dots \quad (x_n)_{n=0}^{\infty}, x_n = n^2,$

$1, \frac{1}{2}, \frac{1}{3}, \frac{1}{2}, \dots \quad (x_n)_{n=0}^{\infty}, x_n = \frac{1}{n+1},$

$1, 1, 2, 6, 24, \dots \quad (x_n)_{n=0}^{\infty}, x_n = n!,$

$1, 1+x, 1+x+\frac{1}{2}x^2, 1+x+\frac{1}{2}x^2+\frac{1}{6}x^3, \dots \quad (x_n)_{n=0}^{\infty}, x_n = \sum_{j=0}^{n} \frac{x^j}{j!}.$

这些例子都被表述为无穷序列，这在数学中很常见。然而，在实际应用中，序列通常是有限的：$(x_n)_{n=0}^{N}$。一些熟悉的例子包括贷款或投资的年度价值。

在许多情况下，不可能推导出整个序列的显式公式，$x_n$ 取而代之的是通过一个涉及 $x_{n-1}$ 以及可能更早项的关系来定义。这样的方程被称为*差分方程*，它们可能难以用解析方法求解，因为计算第 $n$ 项需要计算整个序列 $x_0, x_1, \dots, x_{n-1}$。手动或使用计算器执行这些计算可能很繁琐，但计算机可以使用 for 循环轻松地解出方程。将序列和差分方程与编程相结合，使我们能够考虑更有趣和更有用的情况。

### 用于计算利息的差分方程。

让我们首先考虑一个用于计算投资利息的差分方程的简单例子。在其最简单的形式中，我们在第 0 年将 $x_0$ 金额存入银行，年利率为 $p$ 百分比。$n$ 年后的价值是多少？如果 $p$ 是常数，这个问题的解由简单的公式给出

$x_n = x_0(1+p/100)^n,$

因此没有必要将问题表述为差分方程并求解。然而，简单的推广，例如非恒定利率，使得这个公式难以应用，而基于差分方程的表述仍然适用。

为了将问题表述为差分方程，我们观察到第 $n+1$ 年的金额 $x_{n+1}$ 是第 $n$ 年的金额加上第 $n$ 年的利息。这给出了 $x_{n+1}$ 和 $x_n$ 之间的以下关系：

$x_{n+1} = x_n + \frac{p}{100}x_n.$

## A.1 序列与差分方程

为了计算 $x_n$，我们可以从已知的 $x_0$ 开始，计算 $x_1, x_2, \dots, x_n$。这个过程涉及多次重复一个简单的计算，手动操作很繁琐，但非常适合计算机。解决这个差分方程的完整程序可能如下所示：

```python
import numpy as np
import matplotlib.pyplot as plt
x0 = 100                    # initial amount
p = 5                       # interest rate
N = 4                       # number of years
index_set = range(N + 1)
x = np.zeros(len(index_set))

x[0] = x0
for n in index_set[1:]:
    x[n] = x[n - 1] + (p / 100.0) * x[n - 1]

plt.plot(index_set, x, 'ro')
plt.xlabel('years')
plt.ylabel('amount')
plt.show()
```

以 `x[0] = x0` 开头的三行构成了程序的核心。在这里，我们用已知的 `x0` 初始化解数组的第一个元素，然后进入 for 循环计算其余部分。循环变量 `n` 从 1 运行到 $N(= 4)$，循环内的公式根据已知的 `x[n-1]` 计算 `x[n]`。

还要注意，我们向 `plt.plot` 传递了一个数组作为参数，而在本书的大多数示例中，我们传递两个数组，通常代表 $x$ 轴上的时间和 $y$ 轴上的解。当只向 `plot` 发送一个数字数组时，它们被自动解释为点的 $y$ 坐标，而 $x$ 坐标将是数组的索引，在本例中是从 0 到 $N$ 的数字。

### 不使用数组求解差分方程。

前面的程序将序列存储为数组，这便于编程求解器，并允许我们绘制整个序列。但是，如果我们只对单个点的解感兴趣，即 $x_n$，则无需存储整个序列。由于每个 $x_n$ 只依赖于前一个值 $x_{n-1}$，我们只需要在内存中存储最后两个值。一个完整的循环可以这样写：

```python
x_old = x0
for n in index_set[1:]:
    x_new = x_old + (p / 100.) * x_old
    x_old = x_new  # x_new becomes x_old at next step
print('Final amount: ', x_new)
```

对于这个简单的情况，我们实际上可以使代码更短，因为 `x_old` 只在一行中使用，我们可以简单地在旧值被使用后覆盖它：

```python
x = x0          #x is here a single number, not array
for n in index_set[1:]:
    x = x + (p / 100.) * x
print('Final amount: ', x)
```

我们可以观察到，这些代码只存储一个或两个数字，并且在循环的每次迭代中，我们只需更新并覆盖不再需要的值。虽然这种方法很直接，并且通过不存储完整的数组来节省内存，但使用数组 x[n] 编程通常更安全，而且我们通常对绘制整个序列感兴趣。因此，在后续示例中，我们将主要使用数组。

### 扩展求解器以处理资金增长。

假设我们想将利率模型更改为每天而非每年添加利息的模型。日利率为 $r = p/D$，其中 $p$ 是年利率，$D$ 是一年中的天数。商业中常见的模型应用 $D = 360$，但 $n$ 计算确切（所有）天数。将一天的金额与前一天的金额联系起来的差分方程保持不变：

$$x_n = x_{n-1} + \frac{r}{100}x_{n-1},$$

只是年利率被日利率（$r$）取代。如果我们想确定两个给定日期之间的资金增长，我们还需要找到这些日期之间的天数。这个计算可以手动完成，但 Python 提供了一个名为 datetime 的便捷模块来实现此目的。以下会话说明了如何使用它：

```python
>>> import datetime
>>> date1 = datetime.date(2017, 9, 29)  # Sep 29, 2017
>>> date2 = datetime.date(2018, 8, 4)  # Aug 4, 2018
>>> diff = date2 - date1
>>> print(diff.days)
309
```

将这些工具组合在一起，一个用于日利率的完整程序可能如下所示

```python
import numpy as np
import matplotlib.pyplot as plt
import datetime

x0 = 100                    # initial amount
p = 5                       # annual interest rate
r = p / 360.0               # daily interest rate

date1 = datetime.date(2017, 9, 29)
date2 = datetime.date(2018, 8, 4)
diff = date2 - date1
N = diff.days
index_set = range(N + 1)
x = np.zeros(len(index_set))
```

```python
x[0] = x0
for n in index_set[1:]:
    x[n] = x[n - 1] + (r / 100.0) * x[n - 1]

plt.plot(index_set, x)
plt.xlabel('days')
plt.ylabel('amount')
plt.show()
```

这个程序比第一个程序稍微复杂一些，但有人可能会争辩说，当我们可以简单地应用众所周知的公式 $x_n = x_0(1 + \frac{r}{100})^n$ 来计算任何我们想要的 $x_n$ 时，用差分方程解决这个问题是不必要的复杂。然而，我们知道利率变化相当频繁，而该公式仅对恒定的 $r$ 有效。另一方面，对于基于求解差分方程的程序，我们只需要进行微小的修改即可处理变化的利率。最简单的方法是让 $p$ 成为一个与天数长度相同的数组，并用每天的正确利率填充它。对前面程序的修改可能如下所示：

```python
p = np.zeros(len(index_set))
# fill p[n] with correct values

r = p / 360.0                # daily interest rate
x = np.zeros(len(index_set))

x[0] = x0
for n in index_set[1:]:
    x[n] = x[n-1] + (r[n-1] / 100.0) * x[n-1]
```

与前面示例的主要区别在于，我们将 $p$ 初始化为一个数组，然后 $r = p/360.0$ 成为一个相同长度的数组。在 for 循环内的公式中，我们在循环的每次迭代中查找正确的值 $r[n-1]$。用正确的值填充 $p$ 可能并非易事，但许多情况可以相当容易地处理。例如，如果利率是分段常数的，并且在给定日期从 4.0% 增加到 5.0%，那么用值填充数组的代码可能如下所示

```python
date0 = datetime.date(2017, 9, 29)
date1 = datetime.date(2018, 2, 6)
date2 = datetime.date(2018, 8, 4)
Np = (date1 - date0).days
N = (date2 - date0).days

p = np.zeros(len(index_set))
p[:Np] = 4.0
p[Np:] = 5.0
```

## A.2 差分方程的更多示例

如上所述，数列、级数和差分方程在数学、科学和工程领域有着无数的应用。这里我们列举一些著名的例子。

**斐波那契数列作为差分方程。** 由差分方程定义的数列

$x_n = x_{n-1} + x_{n-2}, \quad x_0 = 1, x_1 = 1,$

被称为斐波那契数列。最初为模拟老鼠种群而推导出的斐波那契数列，拥有一系列有趣的数学性质，吸引了数学家们的广泛关注。斐波那契数列的方程与之前的例子不同，因为 $x_n$ 依赖于前两个值（$n-1, n-2$），使其成为一个二阶差分方程。虽然这种分类对于数学求解技巧很重要，但在编程中，一阶和二阶方程的区别并不大。

求解该差分方程并生成斐波那契数列的完整代码可以写成

```
import sys
from numpy import zeros

N = int(sys.argv[1])
x = zeros(N+1, int)
x[0] = 1
x[1] = 1
for n in range(2, N+1):
    x[n] = x[n-1] + x[n-2]
    print(n, x[n])
```

在此代码中，我们使用了 `sys` 模块中的内置列表 `sys.argv`，以便通过命令行参数提供输入 N。例如，可参阅 [16] 了解相关解释。需要注意的是，在开始循环之前，我们需要同时初始化 `x[0]` 和 `x[1]`，因为更新公式涉及 `x[n-1]` 和 `x[n-2]`。这是此二阶方程与前面讨论的一阶方程程序的主要区别。斐波那契数增长迅速，对较大的 $N$ 运行此程序会导致溢出问题（例如尝试 $N = 100$）。NumPy 的 `int` 类型最大支持到 9223372036854775807，接近 $10^{19}$，因此在实际应用中溢出很少成为问题。有办法避免此问题，例如使用标准的 Python `int` 类型代替 NumPy 数组，但我们在此不深入探讨这些细节。

**逻辑斯谛增长。** 回到最初计算银行存款增长的问题，我们可以将经典解公式更简洁地写为

$x_n = x_0(1 + p/100)^n = x_0C^n \quad (= x_0e^{n\ln C})$,

其中 $C = (1 + p/100)$。由于 $n$ 代表年数，这体现了时间上的指数增长，遵循一般公式 $x = x_0e^{\lambda t}$。同样，当资源（如空间和食物）无限时，人类、动物和其他生物的种群也表现出相同类型的增长，指数增长模型在生物学中有许多应用。$^1$ 然而，大多数环境只能支持有限数量 $R$ 的个体，而指数增长模型中的种群却会无限增长。我们如何修改方程，以创建一个更现实的种群增长模型？

最初，当资源丰富时，我们希望增长是指数型的，即根据差分方程以每年 $r\%$ 的给定速率增长：

$$x_n = x_{n-1} + (r/100)x_{n-1}.$$

为了在 $x_n \to R$ 时强制执行增长限制，当 $x_n$ 接近 $R$ 时，$r$ 必须衰减到零。$r(n)$ 最简单的变体是线性的：

$$r(n) = \varrho\left(1 - \frac{x_n}{R}\right)$$

我们观察到，当 $n$ 较小且 $x_n \ll R$ 时，$r(n) \approx \varrho$；而当 $n$ 增大且 $x_n \to R$ 时，$r(n) \to 0$。这种增长率的表述导出了逻辑斯谛增长模型：

$$x_n = x_{n-1} + \frac{\varrho}{100}x_{n-1}\left(1 - \frac{x_{n-1}}{R}\right).$$

这是一个*非线性*差分方程，而之前考虑的所有例子都是线性的。线性与非线性方程的区别对于方程的数学分析至关重要，但在程序中求解方程时差别不大。要修改上面提到的利率程序以描述逻辑斯谛增长，我们只需将行

```
x[n] = x[n-1] + (p / 100.0) * x[n-1]
```

替换为

```
x[n] = x[n-1] + (rho / 100) * x[n-1] * (1 - x[n-1] / R)
```

一个完整的程序可能如下所示

```
import numpy as np
import matplotlib.pyplot as plt
x0 = 100                    # initial population
rho = 5                     # growth rate in %
R = 500                     # max population (carrying capacity)
N = 200                     # number of years

index_set = range(N+1)
x = np.zeros(len(index_set))

x[0] = x0
for n in index_set[1:]:
    x[n] = x[n-1] + (rho / 100) * x[n-1] * (1 - x[n-1] / R)

plt.plot(index_set, x)
plt.xlabel('years')
plt.ylabel('amount')
plt.show()
```

> $^1$如第1章所讨论的，公式 $x = x_0e^{\lambda t}$ 是微分方程 $dx/dt = \lambda x$ 的解，这说明了差分方程与微分方程之间的密切关系。

请注意，逻辑斯谛增长模型更常被表述为常微分方程（ODE），正如我们在第1章讨论的那样。对于某些数值方法和离散化参数的选择，求解该ODE的程序与这里讨论的差分方程程序是相同的。

![图 A.1 逻辑斯谛增长模型的解，其中 $x_0 = 100, \rho = 5.0, R = 500$。](img/13b31252938b8cb8388cc42388dd3d65_112_0.png)

**图 A.1** 逻辑斯谛增长模型的解，其中 $x_0 = 100, \rho = 5.0, R = 500$。

### 阶乘作为差分方程

阶乘 $n!$ 定义为

$$n! = n(n-1)(n-2)\cdots 1, \quad 0! = 1 \qquad (A.1)$$

以下差分方程以 $x_n = n!$ 为解，可用于计算阶乘：

$$x_n = n x_{n-1}, \quad x_0 = 1$$

类似于前面讨论的利率例子，人们可能会质疑这种差分方程的实用性，因为我们可以直接使用公式 (A.1) 来计算任何 $n$ 值的阶乘。然而，在许多应用中（其中一些将在下面讨论），我们需要计算从 $n = 0, \dots N$ 的整个阶乘序列 $x_n = n!$。尽管我们仍然可以应用 (A.1) 来单独计算每个因子，但这将涉及许多冗余计算，因为对于每个新的 $x_n$，我们都需要执行 $n$ 次乘法。另一方面，当求解差分方程时，每个新的 $x_n$ 只需要一次乘法，这可以显著加快程序在 $n$ 值较大时的运行速度。

### 牛顿法作为差分方程

牛顿法是求解形如

$$f(x) = 0$$

的非线性方程的常用方法。

从某个初始猜测 $x_0$ 开始，牛顿法通过迭代逐步改进近似值

$$x_n = x_{n-1} - \frac{f(x_{n-1})}{f'(x_{n-1})}.$$

我们可以将其识别为一个非线性一阶差分方程。当 $n \to \infty$ 时，我们希望 $x_n \to x_s$，其中 $x_s$ 是 $f(x_s) = 0$ 的解。在实践中，我们求解方程直到某个有限的 $N$，即 $n \le N$，就像之前考虑的差分方程一样。但我们如何选择 $N$，使得 $x_N$ 足够接近真实解 $x_s$ 呢？由于我们想求解 $f(x) = 0$，最好的方法是求解方程直到 $f(x) \le \epsilon$，其中 $\epsilon$ 是一个小的容差。在实践中，牛顿法通常收敛得相当快，或者根本不收敛，因此设置迭代次数的上限是一个好主意。牛顿法作为Python函数的一个简单实现可能如下所示

```
def Newton(f, dfdx, x, epsilon=1.0E-7, max_n=100):
    n = 0
    while abs(f(x)) > epsilon and n <= max_n:
        x = x - f(x) / dfdx(x)
        n += 1
    return x, n, f(x)
```

参数 f 和 dfdx 是实现了 $f(x)$ 及其导数的Python函数。这两个参数都在函数内部被调用，因此必须是可调用的。参数 x 是解 $x$ 的初始猜测值，末尾的两个可选参数分别是容差和最大迭代次数。尽管该方法是用while循环而非for循环实现的，但算法的主要结构与之前考虑的其他差分方程保持一致。

## A.3 差分方程组

到目前为止，我们考虑的所有例子都是标量差分方程，它们描述了单个量如何从一步变化到下一步。然而，在许多应用中，需要同时跟踪多个变量，并且这些变量的动力学可能是耦合的。这意味着一个变量在步骤 $n$ 的值取决于多个变量在步骤 $n-1$ 的值。作为一个例子，考虑我们之前讨论的利率模型的一个简单扩展。假设我们有一笔财富 $F$，以年利率 $p$ 进行投资，与之前一样，但现在我们还想每年消费金额 $c_n$。我们可以建立一个模型来计算我们在第 $n$ 年的财富 $x_n$，作为之前差分方程的一个小扩展。简单的推理告诉我们，第 $n$ 年的财富等于第 $n-1$ 年的财富加上利息减去我们在第 $n-1$ 年花费的金额。因此，我们有

$$x_n = x_{n-1} + \frac{p}{100}x_{n-1} - c_{n-1}.$$

在最简单的情况下，我们可以假设 $c_n$ 是常数，这将使该模型成为之前考虑的利率模型的一个平凡扩展。然而，更自然的做法是让 $c_n$ 因通货膨胀而增加。在这种情况下，我们得到一个描述 $x_n$ 和 $c_n$ 演化的差分方程组。例如，我们可能假设 $c_n$ 应以每年 $I$ 的速率增长，并且在第一年我们想消费所赚利息的 $q$ 百分比。那么，控制差分方程组变为

$$x_n = x_{n-1} + \frac{p}{100}x_{n-1} - c_{n-1},$$
$$c_n = c_{n-1} + \frac{I}{100}c_{n-1}.$$

初始条件是 $x_0 = F$ 和 $c_0 = (pF/100)(q/100) = \frac{pFq}{10000}$。这是一个由两个一阶差分方程组成的耦合系统，但涉及的编程并不比我们之前讨论的单个方程困难多少。我们只需创建两个数组 `x` 和 `c`，用给定的初始条件初始化 `x[0]` 和 `c[0]`，然后在循环内更新 `x[n]` 和 `c[n]`。完整的代码可能如下所示：

```python
import numpy as np
import matplotlib.pyplot as plt
F = 1e7                # initial amount
p = 5                  # interest rate
I = 3
q = 75
N = 40                 # number of years
index_set = range(N + 1)
x = np.zeros(len(index_set))
c = np.zeros_like(x)

x[0] = F
c[0] = q * p * F * 1e-4

for n in index_set[1:]:
    x[n] = x[n - 1] + (p / 100.0) * x[n - 1] - c[n - 1]
    c[n] = c[n - 1] + (I / 100.0) * c[n - 1]

plt.plot(index_set, x, 'ro', label='Fortune')
plt.plot(index_set, c, 'go', label='Yearly consume')
plt.xlabel('years')
plt.ylabel('amounts')
plt.legend()
plt.show()
```

差分方程组的另一个例子是我们之前讨论的逻辑斯谛增长模型的扩展。逻辑斯谛模型描述了在没有捕食者的情况下单个种群的增长，而著名的洛特卡-沃尔泰拉模型描述了同一生态系统中两个物种——捕食者和猎物——之间的相互作用。如果我们让 $x_n$ 表示第 $n$ 天的猎物数量，$y_n$ 表示捕食者数量，那么种群动力学模型可以写为

$x_n = x_{n-1} + ax_{n-1} - bx_{n-1}y_{n-1},$
$y_n = y_{n-1} + dbx_{n-1}y_{n-1} - cy_{n-1}$.

这里，$a$ 是猎物在没有捕食者时的自然增长率，$b$ 是每次猎物与捕食者相遇时猎物的死亡率，$c$ 是捕食者在没有食物（猎物）时的自然死亡率，$d$ 是将被捕食的猎物转化为捕食者的效率。这是一个由两个一阶差分方程组成的系统，类似于前面的例子，完整的求解代码可能如下所示。

```python
import numpy as np
import matplotlib.pyplot as plt

x0 = 100                # initial prey population
y0 = 8                  # initial predator pop.
a = 0.0015
b = 0.0003
c = 0.006
d = 0.5
N = 10000               # number of time units (days)
index_set = range(N + 1)
x = np.zeros(len(index_set))
y = np.zeros_like(x)

x[0] = x0
y[0] = y0

for n in index_set[1:]:
    x[n] = x[n - 1] + a * x[n - 1] - b * x[n - 1] * y[n - 1]
    y[n] = y[n - 1] + d * b * x[n - 1] * y[n - 1] - c * y[n - 1]

plt.plot(index_set, x, label='Prey')
plt.plot(index_set, y, label='Predator')
plt.xlabel('Time')
plt.ylabel('Population')
plt.legend()
plt.show()
```

## A.4 泰勒级数与近似

序列和级数对于函数近似极其有用。例如，像 $\sin x$、$\ln x$ 和 $e^x$ 这样常用的函数被定义为具有某些理想的数学性质，我们对它们的形态有直观的理解，但我们需要一种算法来计算函数值。一种方便的方法是使用多项式来近似这些函数，因为它们易于计算。多项式近似已被用于计算指数、三角函数等数百年。用于此类近似最著名且应用最广泛的级数是泰勒级数，发现于1715年，由下式给出

$$f(x) = \sum_{k=0}^{\infty} \frac{1}{k!} \left( \frac{d^k f(0)}{dx^k} \right) x^k. \tag{A.2}$$

这里，符号 $d^k f(0)/dx^k$ 表示 $f$ 在 $x = 0$ 处的 $k$ 阶导数。我们可以计算求和中的几项得到

$$f(x) = f(0) + f'(0)x + \frac{1}{2} f''(0)x^2 + \frac{1}{6} f'''(0)x^3 \ldots,$$

这清楚地表明 (A.2) 的右边实际上是 $x$ 的一个多项式。这意味着对于任何函数 $f(x)$，如果我们能计算 $x = 0$ 处的函数值及其导数，我们就可以通过计算一个多项式来近似任何 $x$ 处的函数值。在实践中，我们总是使用泰勒级数的截断版本：

$$f(x) \approx \sum_{k=0}^{N} \frac{1}{k!} \left( \frac{d^k f(0)}{dx^k} \right) x^k. \tag{A.3}$$

近似的精度随着 $N$ 的增加而提高。然而，最流行的选择是 $N = 1$，它在 $x = 0$ 附近提供了合理的近似，并且在物理学和技术的发展中至关重要。

我们也可以平移变量，使这些截断的泰勒级数在任意值 $x = a$ 附近精确：

$$f(x) \approx \sum_{k=0}^{N} \frac{1}{k!} \left( \frac{d^k f(a)}{dx^k} \right) (x - a)^k.$$

截断泰勒级数的众多应用之一是推导常微分方程的数值方法，并分析其精度，正如我们在第2章中简要介绍的那样。

作为一个例子，让我们考虑指数函数。由于我们知道对于所有 $k$，$d^k e^x / dx^k = e^x$，并且 $e^0 = 1$，我们可以将这些值代入 (A.3) 得到

$$e^x = \sum_{k=0}^{\infty} \frac{x^k}{k!} \approx \sum_{k=0}^{N} \frac{x^k}{k!}.$$

例如，选择 $N = 1$ 和 $N = 4$，我们得到近似

$$e^x \approx 1 + x,$$
$$e^x \approx 1 + x + \frac{1}{2}x^2 + \frac{1}{6}x^3.$$

这些近似对于大的 $x$ 不是很准确，但在 $x = 0$ 附近，对于许多应用来说它们足够准确。我们可以使用类似的论证为其他函数构造泰勒级数近似。例如，考虑 $\sin(x)$，其导数遵循重复模式 $\sin'(x) = \cos(x), \sin''(x) = -\sin(x), \sin'''(x) = -\cos(x), \ldots$ 我们还有 $\sin(0) = 0, \cos(0) = 1$。一般来说，我们有 $d^k \sin(0) / dx^k = (-1)^k \text{mod}(k, 2)$，其中 $\text{mod}(k, 2)$ 对于偶数 $k$ 为零，并且

$$\sin x = \sum_{k=0}^{\infty} (-1)^k \frac{x^{2k+1}}{(2k+1)!}.$$

### 表述为差分方程的泰勒级数

我们再次考虑 $e^x$ 在 $x = 0$ 附近的泰勒级数，由下式给出

$$e^x = \sum_{k=0}^{\infty} \frac{x^k}{k!}.$$

如果我们定义 $e_n$ 为具有 $n$ 项的近似，即对于 $k = 0, \ldots, n - 1$，我们可以写成

$$e_n = \sum_{k=0}^{n-1} \frac{x^k}{k!} = \sum_{k=0}^{n-2} \frac{x^k}{k!} + \frac{x^{n-1}}{(n-1)!},$$

我们可以将 $e_n$ 中的和表述为差分方程

$$e_n = e_{n-1} + \frac{x^{n-1}}{(n-1)!}, \quad e_0 = 0. \tag{A.4}$$

我们看到这个差分方程涉及 $(n-1)!$，这在每次迭代计算完整阶乘时会导致许多冗余乘法。然而，我们可以利用阶乘的差分方程思想来更高效地计算泰勒多项式。我们有

$$\frac{x^n}{n!} = \frac{x^{n-1}}{(n-1)!} \cdot \frac{x}{n},$$

如果我们令 $a_n = x^n/n!$，则可以通过求解以下方程高效地计算它

$$a_n = a_{n-1} \frac{x}{n}, \quad a_0 = 1.$$

现在我们可以为泰勒多项式建立一个由两个差分方程组成的系统，其中我们使用 $a_n$ 方程更新每一项，并通过 $e_n$ 方程对各项求和：

$$e_n = e_{n-1} + a_{n-1}, \quad e_0 = 0,$$
$$a_n = \frac{x}{n} a_{n-1}, \quad a_0 = 1.$$

尽管我们正在求解一个由两个差分方程组成的系统，但计算效率远高于直接求解 (A.4) 中的单个方程，因为我们避免了阶乘计算中涉及的重复乘法。

求解差分方程组并计算指数函数近似的完整 Python 代码可能如下所示

```python
import numpy as np

x = 0.5  # approximate exp(x) for x = 0.5
N = 5
index_set = range(N + 1)
a = np.zeros(len(index_set))
e = np.zeros(len(index_set))
a[0] = 1

print(f'Exact: exp({x}) = {np.exp(x)}')
for n in index_set[1:]:
    e[n] = e[n - 1] + a[n - 1]
    a[n] = x / n * a[n - 1]
    print(f'n = {n}, appr. = {e[n]}, e = {np.abs(e[n]-np.exp(x)):4.5f}')
```

这个小程序的输出如下：

```
Exact: exp(0.5) = 1.64872
n = 1, appr. = 1.00000, e = 0.64872
n = 2, appr. = 1.50000, e = 0.14872
n = 3, appr. = 1.62500, e = 0.02372
n = 4, appr. = 1.64583, e = 0.00289
n = 5, appr. = 1.64844, e = 0.00028
```

该程序首先打印出 $x = 0.5$ 时 $e^x$ 的精确值，然后打印出 $n = 1$ 到 $n = 5$ 的泰勒近似值及其相关误差。泰勒级数近似在 $x = 0$ 附近最为精确。因此，选择较大的 $x$ 值会导致更大的误差，我们需要同时增大 $n$ 才能使近似值足够精确。

## 参考文献

[1] U. M. Ascher and L. R. Petzold. *Computer Methods for Ordinary Differential Equations and Differential-Algebraic Equations*. SIAM, 1998.
[2] C. F. Curtiss and J. O. Hirschfelder. Integration of stiff equations. *Proc. Nat. Acad. Sci.*, 38:235–243, 1952.
[3] Peter Deuflhard and Folkmar Bornemann. *Scientific Computing With Ordinary Differential Equations*, volume 42. Springer, 2012.
[4] J. R. Dormand and P. J. Prince. A family of embedded runge-kutta formulae. *J. Comput. Appl. Math.*, 6:19–26, 1980.
[5] E. Fehlberg. Klassische runge-kutta-formeln vierter und niedrigerer ordnung mit schrittweiten-kontrolle und ihre anwendung auf wärmeleitungsprobleme. *Computing*, 6(1):61–71, 1970.
[6] Priscilla E. Greenwood and Luis F. Gordillo. Stochastic epidemic modeling. In Gerardo Chowell, James M. Hyman, Luis M. A. Bettencourt, and Carlos Castillo-Chavez, editors, *Mathematical and Statistical Estimation Approaches in Epidemiology*, pages 31–52. Springer, 2009.
[7] Kjell Gustafsson. Using control theory to improve stepsize selection in numerical integration of ODE. *IFAC Proceedings Volumes*, 23(8):405–410, 1990.
[8] E. Hairer, S. P. Nørsett, and G. Wanner. *Solving Ordinary Differential Equations I, Nonstiff Problems*. Springer, 1991.
[9] E. Hairer and G. Wanner. *Solving Ordinary Differential Equations II, Stiff and Differential Algebraic Problems*. Springer, 1991.
[10] A.L. Hodgkin and A. F. Huxley. A quantitative description of membrane current and its application to conduction and excitation in nerve. *J Physiol*, 117:500–544, 1952.
[11] J. Keener and J. Sneyd. *Mathematical Physiology*. Springer, 2009.
[12] WO Kermack and AG McKendrick. Contributions to the mathematical theory of epidemics-i. 1927. *Bulletin of mathematical biology*, 53(1-2), 1991.
[13] Anne Kværnø. Singly diagonally implicit runge-kutta methods with an explicit first stage. *BIT Numerical Mathematics*, 44:489–502, 2004.
[14] Hans Petter Langtangen and Hans Petter Langtangen. *A Primer on Scientific Programming With Python*, volume 6. Springer, 2012.
[15] S. Rush and H. Larsen. A practical algorithm for solving dynamic membrane equations. *IEEE Transactions on Biomedical Engineering*, 25(4):389–392, 1978.
[16] Joakim Sundnes. *Introduction to Scientific Programming With Python*. Springer, 2020.

## 索引

- A-稳定性, 40
- 动作电位, 61
- 自适应方法, 61
- **AdaptiveESDIRK** 类, 72
- **AdaptiveODESolver**, 66
- 放大因子, 38
- 后向欧拉法, 40
- Butcher表, 26
- 类
    - 层次结构, 28
    - 抽象基类, 29
    - 用于ODE求解器, 7
    - 用于右端项, 9
    - 超类/基类, 28
- 配点法, 47
- 收敛性, 17
- Covid-19, 88
- Crank-Nicolson法, 41
- Dahlquist测试方程, 36
- 差分方程, 95
- 差分方程
    - 实现, 96
    - SIR模型, 81
    - 系统, 104
- DIRK方法, 49
- Dormand-Prince方法, 71
- 特征值, 37
- 嵌入式方法, 65
- 流行病学, 79
- 误差分析, 17
- 误差估计, 64
- **ESDIRK** 类, 57
- ESDIRK方法, 51
- 欧拉法
    - 隐式, 40
- 欧拉法
    - 显式, 2
- Euler-Heun方法, 66
- Euler-Heun方法
    - 实现, 69
- 指数增长, 2
- Fehlberg方法, 70
- 斐波那契数, 100
- FIRK方法, 47
- 前向欧拉法, 2
- **ForwardEuler** 类, 7, 12
- Gauss方法, 48
- Heun方法, 25
- Hodgkin-Huxley模型, 61
- **ImplicitRK** 类, 52
- 潜伏期, 86
- 传染病, 79
- L-稳定性, 40
- 线性稳定性分析, 38
- 局部误差, 64
- 局部外推, 70
- 逻辑斯谛增长, 2
- 逻辑斯谛增长
    - 差分方程, 100
- 中点法
    - 显式, 25
    - 隐式, 41
- 多重继承, 72
- 多重继承
    - 菱形问题, 74
- 数值不稳定性, 38
- NumPy数组, 4
- **ODESolver** 类, 28
- 常微分方程, 1
- 常微分方程
    - 系统, 10
- 单摆问题, 15
- Radau方法, 48
- 绝对稳定区域, 38
- 再生数, 82
- RK对, 66
- RKF45, 70
- RKF45
    - 实现, 71
- Runge-Kutta方法
    - 对角隐式, 49
    - 嵌入式对, 65
    - 全隐式, 47
    - 显式, 24
    - 一般公式, 26
    - 隐式, 40
- SciPy, 20
- SDIRK类, 56
- SDIRK方法, 51
- SEEIIR模型
    - 类实现, 92
- SEEIR模型, 88
- SEEIR模型
    - ODE系统, 91
- SEIR模型, 86
- 序列, 95
- SIR模型, 79
- SIR模型
    - 类实现, 84
    - 免疫力, 85
    - 实现, 83
- **solve_ivp**, 20
- 稳定性函数, 38
- 稳定性区域, 38
- 阶导数, 25
- 阶（Runge-Kutta方法的）, 25
- 步长加倍, 64
- 刚性衰减, 40
- 刚性ODE, 35, 37
- ODE系统, 10
- 泰勒展开, 17
- 泰勒级数, 106
- 时间步长选择, 63
- TR-BDF2方法, 52
- TR-BDF2方法
    - 自适应, 74
- 梯形法
    - 隐式, 41
    - 显式, 25
- Van der Pol模型, 35

© 作者 2024
J. Sundnes, *Solving Ordinary Differential Equations in Python*,
Simula SpringerBriefs on Computing 15,
https://doi.org/10.1007/978-3-031-46768-4