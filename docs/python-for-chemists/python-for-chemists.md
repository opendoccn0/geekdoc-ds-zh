

# 面向化学家的Python

克里斯蒂安·希尔

这本易于理解且自成体系的指南，全面介绍了流行的编程语言Python，并重点聚焦于其在化学和化学物理领域的应用。本书非常适合正在学习使用Python解决研究问题的化学专业学生和研究人员。这本节奏明快的入门读物首先为读者打下坚实的编程语言基础，然后再深入探讨化学领域的高级概念和应用。书中确立了必要的语法和数据结构，并将其应用于计算求解问题。书中详细介绍了流行的数值计算包，包括NumPy、SciPy、Matplotlib、SymPy和pandas。全书各章末尾均附有问题，并提供详细解答。配套网站上提供了额外的资源、数据集和Jupyter笔记本，读者可以通过动手实践的方式巩固理解并增强应用知识的信心。

克里斯蒂安·希尔是一位物理学家和物理化学家，在原子与分子物理领域的科学编程、数据分析和数据库设计方面拥有超过25年的经验。他目前担任维也纳国际原子能机构原子与分子数据组负责人，此前曾在剑桥大学、牛津大学和伦敦大学学院任职。

国际原子能机构

英国剑桥沙夫茨伯里路CB2 8EA
美国纽约州纽约市自由广场一号20层，邮编10006
澳大利亚维多利亚州波特梅尔本威廉姆斯敦路477号，邮编3207
印度新德里110025，贾索拉区光辉论坛3号楼314-321室
新加坡238467，槟城路103号，Visioncrest商业中心05-06/07室

剑桥大学出版社是剑桥大学出版社与评估部的一部分，隶属于剑桥大学。

我们秉承大学的使命，通过追求最高国际水平的卓越教育、学习和研究，为社会做出贡献。

[www.cambridge.org](http://www.cambridge.org)
本书信息：[www.cambridge.org/9781009102049](http://www.cambridge.org/9781009102049)
DOI：[10.1017/9781009106696](https://doi.org/10.1017/9781009106696)
© 克里斯蒂安·希尔 2024

本出版物受版权保护。除法定例外情况和相关集体许可协议的规定外，未经剑桥大学出版社与评估部书面许可，不得复制任何部分。

2024年首次出版

*本出版物的目录记录可从大英图书馆获取*
*本书的在版编目数据记录可从美国国会图书馆获取*

ISBN 978-1-009-10204-9 平装本

剑桥大学出版社与评估部对本出版物中提及的外部或第三方互联网网站的URL的持续性或准确性不承担任何责任，并且不保证此类网站上的任何内容是或将继续保持准确或适当。

## 目录

致谢

第xi页

+   1 引言
1.1 关于本书
1.2 关于Python
1.3 安装Python
1.4 代码编辑器

+   2 Python基础用法
2.1 Python作为计算器
2.2 定义数字
2.3 变量
2.4 局限性与陷阱
2.5 示例
2.6 练习

+   3 字符串
3.1 定义字符串
3.2 字符串索引与切片
3.3 字符串方法
3.4 字符串格式化
3.5 示例
3.6 练习

+   4 列表与循环
4.1 定义、语法与用法
4.2 range与enumerate
4.3 创建列表
4.4 split与join 34
4.5 zip 35
4.6 示例 36

+   5 比较与流程控制 41
5.1 比较与逻辑 41
5.2 if ... elif ... else 43
5.3 while循环 44
5.4 更多流程控制：break、continue和pass 44
5.5 异常 45
5.6 示例 47
5.7 练习 53

+   6 函数 54
6.1 定义函数 54
6.2 关键字参数与默认参数 55
6.3 文档字符串 56
6.4 作用域 57
6.5 lambda（匿名）函数 59
6.6 示例 61

+   7 数据结构 64
7.1 列表 64
7.2 元组 67
7.3 集合 68
7.4 字典 70
7.5 示例 72
7.6 练习 75

+   8 文件输入/输出 76
8.1 写入文件 76
8.2 读取文件 77
8.3 字符编码 78
8.4 示例 79
8.5 练习 80

+   9 NumPy基础 82
9.1 创建NumPy数组 82
9.2 NumPy数组的索引与切片 87
9.3 NumPy数组聚合 89
9.4 NaN：非数字 91
9.5 布尔数组与索引 91
9.6 将数据文件读入NumPy数组 92
9.7 示例 95
9.8 练习 99

+   10 使用Matplotlib绘图 102
10.1 线图与散点图 102
10.2 示例 108
10.3 练习 113

+   11 稳态近似 114

+   12 液-气平衡 118

+   13 Jupyter Notebook 122
13.1 Jupyter Notebook基础 122
13.2 Jupyter Notebook中的Markdown单元格 125

+   14 LaTeX 134
14.1 使用LaTeX进行数学排版 134
14.2 化学方程式 143
14.3 示例 144

+   15 化学数据库与文件格式 147
15.1 格式 147
15.2 在线服务 154
15.3 示例 156
15.4 练习 162

+   16 更多NumPy与Matplotlib 163
16.1 NumPy 163
16.2 物理常数（SciPy） 172
16.3 更多Matplotlib 174
16.4 示例 181

+   17 热力学循环 184
17.1 内能与第一定律 184
17.2 示例 187
17.3 练习 189

+   18 向量、矩阵与线性代数 191
18.1 NumPy数组作为向量 191
18.2 NumPy数组作为矩阵 193
18.3 线性代数 197
18.4 示例 202
18.5 练习 211

+   19 线性最小二乘拟合 I 213
19.1 背景 213
19.2 拟合最佳拟合线 215
19.3 numpy.linalg.lstsq 216
19.4 示例 218
19.5 练习 227

+   20 线性最小二乘拟合 II 229
20.1 参数不确定性 229
20.2 示例 230
20.3 练习 233

+   21 数值积分 236
21.1 单变量积分 236
21.2 二元与三元积分 237
21.3 示例 240
21.4 练习 246

+   22 使用scipy.optimize进行优化 247
22.1 多变量最小化与最大化 247
22.2 单变量最小化与最大化 250
22.3 示例 252
22.4 练习 258

+   23 振动光谱 260
23.1 谐振子模型 260
23.2 示例 261
23.3 练习 266

+   24 莫尔斯振子 267
24.1 示例 268

+   25 求解常微分方程 272
25.1 一阶单变量常微分方程 272
25.2 耦合的一阶常微分方程组 275
25.3 二阶单变量常微分方程 277
25.4 示例 279

+   26 俄勒冈振子器 282
26.1 理论与分析 282
26.2 练习 289

+   27 使用scipy.optimize求根 291
27.1 求根算法 291
27.2 示例 295

+   28 转动光谱 300
28.1 双原子分子：刚性转子 300
28.2 离心畸变 305
28.3 多原子分子 308

+   29 寻峰 315
29.1 简单寻峰 315
29.2 scipy.signal.find_peaks 318
29.3 示例 322

+   30 拟合CO的振动光谱 325
30.1 分析转动-振动光谱 325
30.2 拟合光谱 329

+   31 pandas 333
31.1 Series 333
31.2 DataFrame 338
31.3 读写Series和DataFrame 346
31.4 示例 348
31.5 练习 358

+   32 模拟粉末衍射光谱 360

+   33 休克尔近似 367
33.1 理论 367
33.2 示例 369
33.3 练习 376

+   34 非线性拟合与约束优化 378
34.1 scipy.optimize.least_squares 378
34.2 scipy.optimize.curve_fit 379
34.3 带约束的scipy.optimize.minimize 379
34.4 示例 381
34.5 练习 395

+   35 SymPy 397
35.1 代数与数学函数 398
35.2 方程求解 403
35.3 微积分 407
35.4 示例 413
35.5 练习 418

+   36 H₂⁺的分子轨道理论 420

+   37 氦原子电子能量的近似 429
37.1 理论 429
37.2 尝试1：忽略电子-电子排斥 430
37.3 尝试2：单参数变分法 431
37.4 尝试3：最小基组的Hartree-Fock方法 433

+   38 使用Psi4和Python进行计算化学 442
38.1 安装Psi4 442
38.2 示例 442
38.3 练习 455

+   39 原子结构 457
39.1 单电子原子 457
39.2 多电子原子 468

+   40 解答 479

索引 541

# 致谢

献给艾玛、夏洛特和劳伦斯

在本书的筹备过程中，许多人以各种不同的方式提供了帮助。除了我的家人，特别感谢米洛·谢弗、艾莉森·惠特利、克里斯·皮卡德、海伦·雷诺兹、李安娜·石原和娜塔莉·海恩斯，他们在遵守截止日期方面比我做得好得多。

## 1 引言

### 1.1 关于本书

本书旨在为希望在工作中使用 Python 的化学专业学生、教师和研究人员提供资源。在过去的 10 年里，Python 编程语言已被科学家广泛采用，他们欣赏其富有表现力的语法、平缓的学习曲线以及众多有助于数值工作的包和库。

本书由相对简短的章节组成，每章都有特定的任务。这些任务大多属于两类之一：作为 Python 语言或其某个库特定部分的教程，或展示 Python 在化学特定概念中的应用。对于学生和教师，这些示例应用的选择超出了用铅笔、纸和计算器可以合理实现的范围：通常会简要概述化学概念，但不会对这些主题进行深入的教程讲解。相反，假设读者对该主题有一定的熟悉程度，并希望使用 Python 来解决比教科书中通常呈现的更大或更复杂的问题。例如，关于休克尔分子轨道理论（第 33 章）的章节概述了这种建模有机分子电子结构方法背后的假设，然后演示了使用 Python 确定苯的 π 分子轨道，这（使用非对称化基组）涉及一个 6 × 6 矩阵行列式：这不是一个可以手工解决的问题。

研究人员也越来越多地在工作中使用 Python 作为计算工具，来管理和转换数据、生成出版物质量的图表和可视化，甚至（使用 JupyterLab 包）作为实验室笔记本的替代品，以及传播数据和可重复的分析。事实上，Jupyter Notebook 在《*自然*》杂志的一篇文章中被列为改变了科学的十大计算机代码之一。¹

¹ J. M. Perkel, *Nature* **589**, 344–348 (2021).

创建高质量的报告需要一些关于 Markdown 和 LaTeX 的知识来编写方程式、表格和化学反应：这些在第 14 章中描述。还有更多章节涉及化学数据库和格式、峰值查找、线性和非线性最小二乘拟合以及使用 SymPy 进行符号计算。

示例以可下载的 Jupyter Notebook 形式在网站 https://scipython.com/chem/ 上提供（参见第 13 章），并辅以一些练习（答案在书后）。

### 1.2 关于 Python

Python 是一种强大的通用编程语言，非常适合科学计算的许多任务。它是一种“高级语言”，因为程序员不必管理数据类型声明、内存管理等基本操作。与 C 和 Fortran 等语言不同，用户必须将代码通过“编译器”生成可执行的机器代码才能运行，Python 程序由 Python 解释器自动编译成“字节码”（介于其源代码和处理器可执行的机器代码之间的一种中间表示）。这使得代码开发过程更快：代码执行只需一步，任何错误都会在返回的消息中报告，这些消息通常是有帮助且具体的。

Python 及其相关库是免费和开源的，与 Mathematica 和 MATLAB 等可比的商业语言形成对比。它可用于所有主要计算机操作系统，包括 Windows、Unix、Linux 和 macOS。它是一种高度模块化的语言：核心功能由 Python 发行版本身提供，但有大量额外的模块和包扩展其功能。在科学计算方面，最值得注意的如下：²

- NumPy：一个实现数学算法的包，用于快速数值计算，包括对向量、矩阵和多维数组的支持——参见第 9 章和第 18 章。
- SciPy：一个科学计算算法库，用于优化、求根、线性代数、积分、插值、信号处理和常微分方程的数值解——参见第 21 章、第 22 章和第 25 章。
- Matplotlib：一个用于可视化和绘制数据的包，能够生成高分辨率、出版物质量的图形和图表——参见第 10 章。

² 这些包有时统称为 Python 科学计算“栈”。

- pandas：一个提供高级数据结构以操作表格数据（DataFrames 和 Series）的库，深受数据科学家欢迎——参见第 31 章。
- SymPy：一个用于符号计算的库，支持算术、代数和微积分——参见第 35 章。
- Jupyter：一套应用程序，包括一个交互式计算平台，允许科学家以促进可重复性和协作的方式共享代码和数据分析——参见第 13 章。

然而，Python 程序通常不会像用编译语言编写的程序那样执行得快：对于繁重的数值工作，即使是使用 NumPy 和 SciPy 库（从 Python 调用预编译的 C 例程）的 Python 代码，也不会像用 C、C++ 或 Fortran 等语言编写的代码那样快。Python 程序的源代码也很难混淆：在某种程度上，开源哲学内置于 Python 生态系统中。

### 1.3 安装 Python

Python 的官方网站 [www.python.org](http://www.python.org) 包含完整且易于遵循的下载 Python 说明。但是，有几个完整的发行版包含 NumPy、SciPy 和 Matplotlib 库，可以省去您自己下载和安装这些库的麻烦：

- *Anaconda* 可从 [www.anaconda.com/distribution](http://www.anaconda.com/distribution) 免费获取（包括商业用途）。此发行版包含其自己的文档齐全的包管理器，可用于安装额外的包，可以使用专用应用程序或命令行 conda 命令。
- *Enthought Deployment Manager (EDM)* 是一个类似的发行版，有免费版本和各种付费版本，包括技术支持和开发软件。可以从 [https://assets.enthought.com/downloads/](https://assets.enthought.com/downloads/) 下载。

在大多数情况下，这些发行版之一应该就是您所需要的。下面有一些针对特定平台的说明。

NumPy、SciPy、Matplotlib、pandas、SymPy 和 Jupyter 包的源代码（以及某些平台的二进制文件）可分别在以下位置获取：

- NumPy：[https://github.com/numpy/numpy](https://github.com/numpy/numpy)
- SciPy：[https://github.com/scipy/scipy](https://github.com/scipy/scipy)
- Matplotlib：[https://matplotlib.org/users/installing.html](https://matplotlib.org/users/installing.html)
- pandas：[https://pandas.pydata.org/](https://pandas.pydata.org/)
- SymPy：[www.sympy.org/](http://www.sympy.org/)
- Jupyter Notebook 和 JupyterLab：[https://jupyter.org/](https://jupyter.org/)

#### 1.3.1 Windows

Windows 用户在安装 Python 及其库时还有几个进一步的选择：Python(x,y) (https://python-xy.github.io) 和 WinPython (https://winpython.github.io/)。两者都是免费的。

#### 1.3.2 macOS

macOS 基于 Unix，自带 Python，通常是较旧版本的 Python 3，可通过终端应用程序作为 python3 访问。您不得删除或修改此安装（操作系统需要它），但您可以按照上述说明获取包含更新版本 Python 3 的发行版。macOS 没有原生的包管理器（用于管理和安装软件的应用程序），但两个流行的第三方包管理器 Homebrew (https://brew.sh/) 和 MacPorts (www.macports.org) 都可以提供最新版本的 Python 3 及其包，如果您更喜欢这个选项。

#### 1.3.3 Linux

如今几乎所有的 Linux 发行版都自带 Python 3，但 Anaconda 和 Enthought 发行版都有适用于 Linux 的版本。大多数 Linux 发行版自带其软件包管理器（例如 Debian 中的 apt 和 RedHat 中的 rpm）。这些可用于安装更新版本的 Python 3 及其库，尽管找到必要的软件包仓库可能需要在互联网上进行一些研究。小心不要替换或修改您的系统安装，因为其他应用程序可能依赖它。

### 1.4 代码编辑器

虽然 Python 代码可以在任何文本编辑器中成功编写，但大多数程序员更喜欢具有语法高亮和定义宏以加速重复任务可能性的编辑器。流行的选择包括：

- Visual Studio Code，一个流行的、免费和开源的编辑器，由微软为 Windows、Linux 和 macOS 开发；
- Sublime Text，一个商业编辑器，按用户许可，有免费试用选项；
- Vim，一个广泛使用的、基于键盘的跨平台编辑器，学习曲线陡峭但功能强大；更基本的 vi 编辑器几乎安装在所有 Linux 和 Unix 操作系统上；

## 2 Python 基础用法

### 2.1 Python 作为计算器

Python 最简单的用途或许就是充当计算器：数字可以进行加、乘、减等运算。Python 中有三种核心的数字*类型*：整数（整数）由类型 `int` 表示，实数由类型 `float` 表示，¹ 复数（包含实部和虚部）由类型 `complex` 表示。在交互式 Python 会话（例如 Jupyter Notebook）中，这些类型的数字可以使用*运算符*组合成单个*表达式*，该表达式会被求值并将结果返回到输出提示符。例如：

```
In [x]: 1 + 2
Out[x]: 3

In [x]: 10 / 4
Out[x]: 2.5

In [x]: 911 * 2356
Out[x]: 2146316
```

为了使代码更易于理解，有时添加*注释*会很有帮助：在 `#` 字符之后的单行内容会被 Python 解释器忽略，因此可以用来编写人类可读的注释，为代码提供解释和上下文。例如，

```
In [x]: # 冰的摩尔熔化焓：从 kJ.mol-1 转换为 J.mol-1。
In [x]: 6.01 * 1000
Out[x]: 6010.0

In [x]: 6.518 / 1013.25 * 760  # 火星上的大气压，单位为 Torr
Out[x]: 4.888902047865778
```

¹ 名称 `float` 指的是*浮点数*，这是 Python（以及大多数其他现代计算机语言）用于近似表示实数的方式。

基本的代数运算符列于表 2.1。在使用它们时，注意它们的*优先级*很重要：即它们在表达式中被解释的顺序（见表 2.2）。例如：

```
In [x]: 1 + 3 * 4
Out[x]: 13
```

这里，3 * 4 首先被求值，因为乘法运算符 `*` 的优先级高于 `+` 和 `*`。然后，结果 12 与 1 相加。当运算符具有相同优先级时，表达式的各部分通常从左到右求值。² 可以使用括号（“圆括号”）来覆盖优先级：

```
In [x]: 6 / 3 ** 2    # 等同于 6 / 9
Out[x]: 0.6666666666666666

In [x]: (6 / 3) ** 2  # 等同于 2 ** 2
Out[x]: 4.0
```

请注意，即使我们操作的是整数，这些表达式的结果也是浮点数。这是因为除法运算符 `/` 总是返回一个*浮点数*，即使其结果是整数。还有一个单独的整数除法运算符 `//`，它返回除法的*商*（“第二个数能包含在第一个数中多少次”）；相关的*取模*运算符 `%` 返回*余数*：

```
In [x]: 7 / 3
Out[x]: 2.3333333333333335

In [x]: 7 // 3
Out[x]: 2

In [x]: 7 % 3
Out[x]: 1
```

表达式 7 / 3 发生了一些有趣的事情：精确值 2⅓ 无法用 Python 存储实数（浮点数）的方式表示，因为浮点数的精度是有限的（大约为 10¹⁶ 分之一）：返回的是能表示的最接近答案的*浮点数*值。

除了表 2.1 的基本代数运算符外，Python 的 *math* 库还提供了许多数学函数以及常数 π 和 *e*。这是一个内置的*模块*，随每个 Python 安装一起提供（使用它不需要安装额外的包），但必须使用以下命令导入：

```
import math
```

² 例外是幂运算，它是从右到左（“自上而下”）求值的。

表 2.1 Python 基本算术运算符

| 运算符 | 描述 |
| :--- | :--- |
| + | 加法 |
| - | 减法 |
| * | 乘法 |
| / | 浮点除法 |
| // | 整数除法 |
| % | 取模（余数） |
| ** | 幂运算 |

表 2.2 Python 算术运算符优先级

| 运算符 | 描述 |
| :--- | :--- |
| ** | （最高优先级） |
| *, /, //, % | |
| +, - | （最低优先级） |

然后可以通过在函数名前加上 `math.` 来使用这些函数，其中一些列于表 2.3。例如：

```
In [x]: import math
In [x]: math.sin(math.pi / 4)
Out[x]: 0.7071067811865475
```

这是一个*函数调用*的例子。<sup>3</sup> 函数 `math.sin` 在括号中接收一个*参数*（这里是数字 π/4），并返回其计算结果。NumPy 包（见第 9 章）不是 Python 内置的（需要单独安装），它提供了 `math` 的所有功能以及更多功能，因此我们将主要使用它而不是 `math`。通常使用别名 `np` 导入 NumPy，如以下示例所示：

```
In [x]: import numpy as np
In [x]: 1 / np.sqrt(2)
Out[x]: 0.7071067811865475
```

尽管 `math` 和 NumPy 中的三角函数使用弧度而不是度数，但有一些便捷方法可以在两者之间转换：

```
In [x]: np.degrees(np.pi / 2)
Out [x]: 90.0
```

```
In [x]: np.sin(np.radians(30))
Out [x]: 0.49999999999999994
```

<sup>3</sup> 本书将交替使用*函数*和*方法*这两个术语：方法是“属于”一个对象的函数，但在 Python 中，一切都是对象。

表 2.3 math 模块提供的一些函数和常数。*角度假定为弧度*

| math.pi | $\pi$ |
| math.e | $e$ |
| math.sqrt(x) | $\sqrt{x}$ |
| math.exp(x) | $e^x$ |
| math.log(x) | $\ln x$ |
| math.log10(x) | $\log_{10} x$ |
| math.sin(x) | $\sin(x)$ |
| math.cos(x) | $\cos(x)$ |
| math.tan(x) | $\tan(x)$ |
| math.asin(x) | $\arcsin(x)$ |
| math.acos(x) | $\arccos(x)$ |
| math.atan(x) | $\arctan(x)$ |
| math.hypot(x, y) | 欧几里得范数，$\sqrt{x^2 + y^2}$ |
| math.comb(n, r) | 二项式系数，$\binom{n}{r} \equiv {}^nC_r$ |
| math.degrees(x) | 将 $x$ 从弧度转换为度数 |
| math.radians(x) | 将 $x$ 从度数转换为弧度 |

（再次注意这里的有限精度：精确答案是 0.5。）
math.log 和 np.log 函数返回*自然*对数（以 e 为底）；有单独的 math.log10 和 np.log10 变体：

```
In [x]: np.log(10)
Out[x]: 2.302585092994046
```

```
In [x]: 1 / np.log10(np.e)
Out[x]: 2.302585092994046
```

有几个有用的*内置*函数（即不需要导入 math 或 NumPy 等包的函数）。abs 返回其参数的绝对值：

```
In [x]: abs(-4)
Out[x]: 4
```

round 将数字四舍五入到给定的十进制精度（如果未指定精度，则四舍五入到最接近的整数）：

```
In [x]: round(3.14159265, 4)
Out[x]: 3.1416

In [x]: round(3.14159265)
Out[x]: 3
```

### 2.2 定义数字

与某些语言不同，Python 不要求用户在使用数字之前*声明*其类型。在解释器看来像整数的数字将被视为 `int` 对象；看起来像实数的数字将成为 `float` 对象。然而，这些数据类型是无量纲的数字：如果它们表示物理量，程序员有责任跟踪任何单位。

Python 中的整数可以大到计算机内存允许的范围。为了定义非常大的整数，使用下划线字符 `_` 分隔数字组可能会很方便。

```
In [x]: # 阿伏伽德罗常数 (mol-1)：定义的精确值。
In [x]: 602_214_076_000_000_000_000_000
Out[x]: 602214076000000000000000
```

浮点数可以用小数点 `.` 书写，同样为了清晰起见，可以选择对数字进行分组：

```
In [x]: # 气体常数 (J.K-1.mol-1)：定义的精确值。
In [x]: 8.31_446_261_815_324
Out[x]: 8.31446261815324
```

或者用科学计数法书写，用字符 e（或 E）分隔尾数（有效数字）和指数：

```
In [x]: # 玻尔兹曼常数 (J.K-1)：定义的精确值。
In [x]: 1.380649e-23
Out[x]: 1.380649e-23
```

复数可以写成实部和虚部的和，后者用后缀 j 表示：

```
In [x]: 1 + 4j
Out[x]: (1+4j)
```

或者通过显式地将一对值传递给 `complex`：

```
In [x]: complex(-2, 3)
Out[x]: (-2+3j)
```

实部和虚部由浮点数表示，可以使用 `real` 和 `imag` 属性分别获取。内置函数 `abs` 返回复数的模：

```
In [x]: (3 + 4j).real
Out[x]: 3.0

In [x]: (3 + 4j).imag
Out[x]: 4.0
```

### 2.3 变量

在程序中，我们常常需要存储一个数字，以便重复使用并通过一个方便的名称来引用它：这就是*变量*的用途。在 Python 中，变量可以看作是附加在对象（此处为 *int* 或 *float* 类型数字）上的一个标签。关于变量命名有一些规则：

-   变量名只能包含字母、数字和下划线字符（通常用于表示下标）。
-   变量名不能以数字开头。
-   变量名不能与大约 30 个*保留关键字*中的任何一个相同（见表 2.4）。

大多数现代代码编辑器都使用语法高亮，会在使用保留关键字时进行提示。注意以下有效赋值

```
In [x]: # Avogadro constant (mol-1): exact value by definition.
In [x]: N_A = 602_214_076_000_000_000_000_000
```

与因无效变量名而失败的赋值之间的区别：

```
In [x]: import = 0
```

```
File "<ipython-input-84-eb07b9ecdbca>", line 1
    import = 0
          ^
SyntaxError: invalid syntax
```

尝试将 0 赋值给名为 `import` 的变量会失败（会“引发”一个 `SyntaxError`），因为 `import` 是一个保留关键字（它是 Python 语法的一部分，用于导入模块，正如我们所见）。实际上，保留关键字不太可能被用作变量名，但 `lambda` 除外（其含义见第 6.5 节），例如，它可能被用来表示波长；在这种情况下，可以考虑使用 `lam`。表 2.4 还包含三个特殊的、不可更改的关键字：`True` 和 `False`，它们代表相应的布尔概念（见第 5.1 节），以及 `None`，用于表示空值或缺失值。

## 2 基本 Python 用法

表 2.4 Python 3 保留关键字

| and | as | assert | async | await | break |
|---|---|---|---|---|---|
| class | continue | def | del | elif | else |
| except | finally | for | from | global | if |
| import | in | is | lambda | nonlocal | not |
| or | pass | raise | return | try | while |
| with | yield | False | True | None | |

精心选择的变量名可以使 Python 代码非常清晰且富有表现力：

```
In [x]: # Boltzmann constant (J.K-1): exact value by definition.
In [x]: k_B = 1.380649e-23

In [x]: R = N_A * k_B       # the gas constant (J.K-1.mol-1)
```

在最后一条语句中，等号右侧的表达式 `N_A * k_B` 首先被求值，然后变量名 `R` 被赋值（“绑定”）给这个计算的结果。

也可以修改与变量名关联的值：

```
In [x]: n = 1000
In [x]: n = n + 1
```

重要的是要认识到，语句 `n = n + 1` 并不代表某个（不可能的）需要求解数字 n 的数学方程，而是一条指令：取 n 的值，加一，然后将名称 n 重新赋值（“重新绑定”）给结果。原来的值 1000 就被“遗忘”了：用于存储它的计算机内存被释放，可以用于其他用途。像这样的表达式在编程中非常常见，因此 Python 提供了一种快捷方式（所谓的“增强赋值”）：

```
In [x]: n = 1000
In [x]: n += 1
```

可以达到相同的结果。其他运算符也有类似的语法：`-=`、`*=` 等。

另一个有用的快捷方式是使用逗号分隔的值（实际上是*元组*——见第 7.2 节）来同时为多个变量赋值，例如：

```
In [x]: a, b, c = 42, -1, 0.5
```

在本书中，我们将尝试为对象赋予有意义的变量名：这是使代码“自文档化”的好方法，并且可以最大限度地减少使用可能难以维护的解释性注释。话虽如此，通常理解变量 `i`、`j` 和 `k` 用作整数计数器或索引，而 `_`（下划线字符）在程序需要为对象分配变量名但该对象后续不再使用时使用。

### 2.4 局限性与陷阱

除以零在数学运算中始终是一个隐患。在这种情况下会“引发”一个异常（Python 错误），代码执行将停止（另见第 5.5 节）。产生的错误消息的确切形式可能因引发异常的计算而异：

```
In [x]: 1 / 0
---------------------------------------------------------------------------
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-112-bc757c3fda29> in <module>
----> 1 1 / 0

ZeroDivisionError: division by zero
```

NumPy 对除以零的容忍度稍高，只发出警告：

```
In [x]: x = 0
In [x]: y = np.sin(x) / x
<ipython-input-116-86b0517f1e0c>:2: RuntimeWarning: invalid value encountered in double_scalars
  y = np.sin(x) / x
```

```
In [x]: y
Out[x]: nan
```

在这种情况下，`y` 被赋值为一个特殊的浮点值 `nan`，代表“非数字”，表示计算结果未定义。用户如何处理这些信息取决于他们自己，但要注意，一旦得到 NaN，就无法挽回：对此值执行的任何操作都只会返回另一个 NaN，并且没有任何值等于 NaN（它甚至不等于自身）。

一些行为，主要是由浮点运算引起的，可能会让新用户感到惊讶：

```
In [x]: np.tan(np.pi/2)
Out[x]: 1.633123935319537e+16
```

tan π/2 的数学正确值是 +∞，但由于 `np.pi` 并不精确表示 π，返回的值只是非常大，而不是无穷大。

浮点数，因为它们存储在固定大小的内存中（所谓的*双精度浮点数*为 8 字节），确实有最大（和最小）量级。尝试计算一个产生过大而无法表示的数字（大约 $1.8 \times 10^{308}$）的表达式会导致“溢出”：

```
In [x]: np.exp(1000)
<ipython-input-120-47a6eab891c2>:1: RuntimeWarning: overflow encountered in exp
  np.exp(1000)

inf
```

这里，溢出条件返回了特殊值 `inf`，代表无穷大（即使 $e^{1000}$ 不是无穷大，只是非常大）。

当数字的绝对值太小，无法用双精度浮点形式表示时（小于约 $2.2 \times 10^{-308}$），也可能发生*下溢*：在这种情况下，通常不会收到警告：

```
In [x]: np.exp(-1000)
Out[x]: 0.0
```

### 2.5 示例

#### E2.1

##### 问题

一杯 250 mL 的水中有多少个水分子？
取密度 $\rho(\text{H}_2\text{O(l)}) = 1 \text{ g cm}^{-3}$ 和摩尔质量 $M(\text{H}_2\text{O}) = 18 \text{ g mol}^{-1}$。

##### 解答

1 mL 与 $1 \text{ cm}^3$ 体积相同，所以我们不妨保留这个单位。我们将首先定义一些变量：

```
# Avogadro constant, in mol-1 to 4 s.f.
N_A = 6.022e23

# The volume of the water being considered, in cm3.
V = 250
# The density of water, in g.cm-3.
rho = 1
# The molar mass of H2O, in g.mol-1.
M_H20 = 18
```

我们杯中的水质量为 $m = \rho V$，包含 $n = m/M(\text{H}_2\text{O})$ 摩尔的水。

```
# Mass of water, in g.
m = rho * V
```

```
# Amount of water, in mol.
n = m / M_H20
n
```

13.88888888888889

水分子的数量为 $N = nN_A$：

```
n * N_A
```

8.363888888888889e+24

即 $N = 8.364 \times 10^{24}$ 个分子。

#### E2.2

##### 问题

在摩尔质量为 $M$、温度为 $T$ 的气体中，声速为
$$c = \sqrt{\frac{\gamma RT}{M}},$$
其中 $R$ 是气体常数，对于空气，绝热指数 $\gamma = \frac{7}{5}$。
估算空气在 (a) $25\,^\circ\text{C}$ 和 (b) $-20\,^\circ\text{C}$ 时的声速。取 $M = 29\,\text{g}\,\text{mol}^{-1}$。

##### 解答

我们需要计算两个温度下的值，为了避免重复，首先定义一个因子 $f$：
$$c = f\sqrt{T}, \text{ 其中 } f = \sqrt{\frac{\gamma R}{M}}.$$
如果我们坚持使用国际单位制（注意这意味着将 $M$ 表示为 $\text{kg}\,\text{mol}^{-1}$），那么我们应该期望 $c$ 的单位是 $\text{m}\,\text{s}^{-1}$。明确地说：
$$[c] = \sqrt{\frac{[\cdot][\text{J}\,\text{K}^{-1}\,\text{mol}^{-1}][\text{K}]}{[\text{kg}\,\text{mol}^{-1}]}} = \sqrt{\frac{[\text{J}]}{[\text{kg}]}} = \sqrt{\frac{[\text{kg}\,\text{m}^2\,\text{s}^{-2}]}{[\text{kg}]}} = \text{ms}^{-1}.$$

```
import numpy as np
# The gas constant in J.K-1.mol-1 (4 s.f.).
R = 8.314

# Mean molar mass of air, in kg.mol-1.
```

## 2 基本 Python 用法

```python
M = 29 / 1000
# 双原子气体的热容比 C_p / C_V（绝热指数）。
gamma = 7 / 5

# 我们的因子 f，单位为 m.s-1.K-1/2。
f = np.sqrt(gamma * R / M)
```

```python
# 将第一个温度从摄氏度转换为开尔文。
T = 25 + 273
f * np.sqrt(T)
```

```
345.84234000181505
```

```python
# 将第二个温度从摄氏度转换为开尔文。
T = -20 + 273
f * np.sqrt(-20 + 273)
```

```
318.66200881509076
```

也就是说，在 25 °C 时，声速为 346 ms⁻¹，而在 −20 °C 时，声速为 319 ms⁻¹。

## E2.3

##### 问题

乙酸（CH₃CO₂H）是一种弱酸，其 pKₐ = 4.756。0.1 M 乙酸水溶液的 pH 是多少？

##### 解答

将乙酸表示为 HA，其解离平衡为：

HA ⇌ H⁺ + A⁻
$c - x$ $x$ $x$

即，在溶液中 $x$ mol 的酸发生解离，产生 $x$ mol 的氢离子、相同量的共轭碱 A⁻，并留下 $c - x$ mol 未解离的 HA。在平衡时，

$K_a = \frac{\{H^+\}\{A^-\}}{\{HA\}}$

其中 $\{X\}$ 是组分 X 的*活度*。对于这种弱解离酸，我们可以对所有物种近似 $\{X\} = [X]/c^\ominus$，其中 $c^\ominus = 1 \text{ mol dm}^{-3}$ 是为了确保 $K_a$ 无量纲而引入的。因此，

### 2.5 示例

$K_a \approx \frac{[\text{H}^+][\text{A}^-]}{[\text{HA}]c^\ominus} = \frac{x^2}{(c-x)c^\ominus}$

根据定义，$\text{p}K_a = -\log(K_a)$；对于像乙酸这样的弱酸，$K_a$ 很小：

```python
# 乙酸的 pKa，酸解离常数的 log10。
pKa = 4.756
Ka = 10**-4.756
Ka
```

```
1.7538805018417602e-05
```

即，$K_a = 1.75 \times 10^{-5}$，平衡位置有利于未解离的酸 HA。尽管如此，仍有一部分酸会解离，产生的氢离子浓度决定了溶液的 pH。由于 $c \gg x$，近似 $c - x \approx c$ 是合理的，这样可以避免求解二次方程。我们得到：

$K_a \approx \frac{x^2}{cc^\ominus} \Rightarrow x \approx \sqrt{K_a c c^\ominus}$

```python
import numpy as np
# “标准”量浓度，1 M = 1 mol.dm-3。
c_std = 1

# 酸的浓度。
c = 0.1

# 平衡时氢离子的浓度。
x = np.sqrt(Ka * c * c_std)
x
```

```
0.0013243415351946643
```

因此，$[\text{H}^+] = 1.3 \times 10^{-3}$ M。注意，取 $c \gg x$ 似乎是合理的（我们忽略了由水溶剂自电离产生的更小浓度的 $\text{H}^+$）。

```python
pH = -np.log10(x)
pH
```

```
2.878
```

因此，0.1 M 乙酸的 pH 约为 2.9。
如果我们觉得必须将方程作为二次方程求解 $x$，这也很容易完成。重新整理并为方便起见代入 $K_c = K_a c^\ominus$ 得到：

## 2 基本 Python 用法

$x^2 + K_c x - K_c c = 0,$

其唯一的正根为

$x_+ = -\frac{K_c}{2} + \frac{1}{2}\sqrt{K_c^2 + 4K_c c}$

```python
Kc = Ka * c_std
x = (-Kc + np.sqrt(Kc**2 + 4*Kc*c))/2
x
```

```
0.0013156011665771512
```

这意味着 $[H^+] = 1.3 \times 10^{-3}$ M，与之前相同。pH 的精确值为：

```python
pH = -np.log10(x)
pH
```

```
2.8808757500892046
```

这与近似值在三位有效数字内相同。

## E2.4

##### 问题

298 K 时气态氨的标准摩尔生成焓为 $\Delta_f H_m^\ominus = -45.92$ kJ mol$^{-1}$。

298 K 时 H$_2$(g)、N$_2$(g) 和 NH$_3$(g) 的标准摩尔熵如下：

$S_m^\ominus(\text{H}_2(\text{g})) = 130.68$ J K$^{-1}$ mol$^{-1}$
$S_m^\ominus(\text{N}_2(\text{g})) = 191.61$ J K$^{-1}$ mol$^{-1}$
$S_m^\ominus(\text{NH}_3(\text{g})) = 192.77$ J K$^{-1}$ mol$^{-1}$。

298 K 时，以下平衡的平衡常数 $K$ 是多少？

$\text{N}_2(\text{g}) + 3\text{H}_2(\text{g}) \rightleftharpoons 2\text{NH}_3(\text{g})$

##### 解答

首先，为必要的常数和提供的热力学量分配一些变量名：

```python
import numpy as np
# 气体常数，单位为 J.K-1.mol-1（4 位有效数字）。
R = 8.314
```

```python
# NH3(g) 的标准摩尔生成焓，单位为 kJ.mol-1。
DfH_NH3 = -45.92

# H2(g)、N2(g) 和 NH3(g) 的标准摩尔熵，单位为 J.K-1.mol-1。
Sm_H2 = 130.68
Sm_N2 = 191.61
Sm_NH3 = 192.77

# 考虑的平衡温度。
T = 298
```

接下来确定反应的标准焓和熵。左侧仅包含处于参考状态的元素（H2(g) 和 N2(g)），因此它们的生成焓为 0。因此，

$$\Delta_r H^\ominus = 2\Delta_f H_m^\ominus(\text{NH}_3(\text{g})).$$

熵是一个*状态函数*，因此 $\Delta_r S^\ominus$ 可以通过赫斯定律的扩展得到：

$$\Delta_r S^\ominus = \sum_{\text{products,P}} S^\ominus(\text{P}) - \sum_{\text{reactants,R}} S^\ominus(\text{R}) \quad (2.1)$$
$$= 2S_m^\ominus(\text{NH}_3(\text{g})) - 3S_m^\ominus(\text{H}_2(\text{g})) - S_m^\ominus(\text{N}_2(\text{g})) \quad (2.2)$$

```python
# 反应的标准焓，单位为 kJ.mol-1
DrH = 2 * DfH_NH3
# 反应的标准熵，单位为 J.K-1.mol-1
DrS = 2 * Sm_NH3 - 3 * Sm_H2 - Sm_N2
```

该反应是放热的（有利于产物），但伴随着系统熵的减少（有利于反应物）：

```python
DrH, DrS
```

```
(-91.84, -198.11)
```

平衡位置由反应的标准吉布斯自由能决定，

$$\Delta_r G^\ominus = \Delta_r H^\ominus - T\Delta_r S^\ominus.$$

在 298 K 时，我们有：

```python
DrG = DrH - T * DrS / 1000
```

注意，我们需要将 $\Delta_r S^\ominus$ 的单位转换为 $\text{kJ K}^{-1} \text{mol}^{-1}$，方法是除以 1,000。Python 没有单位的概念：就解释器而言，这些值是纯数字，如果我们想要得到有意义的结果，就必须自己跟踪单位。

```python
DrG
```

```
-32.803219999999996
```

发现 $\Delta_r G^\ominus$ 为 $-32.8 \text{ kJ K}^{-1} \text{mol}^{-1}$，这意味着总体上有利于产物。

最后，通过重新排列 $\Delta_r G^\ominus = -RT \ln K$ 得到 $K = e^{-\Delta_r G^\ominus / RT}$ 来获得平衡常数。

```python
# 注意，对于此计算，我们需要分子单位为 J.mol-1
K = np.exp(-DrG * 1000 / R / T)
```

此计算中有一个需要避免的陷阱：

```python
K = np.exp(-DrG * 1000 / R * T)    # 错误！
```

这将是错误的（除法先执行，然后将量 $\Delta_r G^\ominus / R$ 乘以 $T$。如果你喜欢括号，另一种正确的表达式是：

```python
K = np.exp(-DrG * 1000 / (R * T))
```

平衡常数为：

```python
K
```

```
562455.4959880211
```

正如预期，$K \gg 1$。

### 2.6 练习

**P2.1** 当温度从 $25^\circ\text{C}$ 升高到 $47^\circ\text{C}$ 时，$\text{H}_2$ 和 $\text{F}_2$ 反应生成 HF 的速率增加了 10 倍。反应的活化能是多少？假设阿伦尼乌斯方程适用。

**P2.2** 人体脂肪（甘油三酯）的平均化学式为 $\text{C}_{55}\text{H}_{104}\text{O}_6$。在没有其他机制（如酮症）的情况下，其代谢本质上是低温燃烧，生成二氧化碳和水。

计算“燃烧掉”1 kg 脂肪时产生的 CO₂ 和 H₂O 的质量。取摩尔质量为 M(C) = 12 g mol⁻¹，M(H) = 1 g mol⁻¹ 和 M(O) = 16 g mol⁻¹。

呼出的 CO₂ 占原始脂肪质量的百分比是多少？

**P2.3** 珠穆朗玛峰顶峰（8,849 m）的水的沸点是多少？假设环境空气压力 p 随海拔 z 的变化遵循 p = p₀ exp(−z/H)，其中 p₀ = 1 atm，标高 H 取 8 km。水的摩尔蒸发焓为 ΔvapHm = 44 kJ mol⁻¹。

克劳修斯-克拉佩龙方程为：

$$\frac{\mathrm{d} \ln p}{\mathrm{d} T} = \frac{\Delta_{\mathrm{vap}} H_{\mathrm{m}}}{R T^{2}}$$

## 3 字符串

### 3.1 定义字符串

Python 字符串（类型为 `str`）是字符的序列，通常表示一些文本数据；例如，可以在屏幕上打印的消息。字符串通过使用单引号或双引号定义，并可以像数字一样赋值给变量名：

```python
In [x]: 'sodium'
Out[x]: 'sodium'

In [x]: gas = "Carbon dioxide"
```

字符串可以使用 `+` 运算符连接，使用 `*` 运算符重复：

```python
In [x]: 'CH3' + 'CH2'*3 + 'CH3'
Out[x]: 'CH3CH2CH2CH2CH3'

In [x]: prefix = 'trans-'
In [x]: prefix + 'but-2-ene'
Out[x]: 'trans-but-2-ene'
```

引号之间的字符串称为字符串*字面量*；彼此相邻定义的字符串字面量会自动连接（不需要 `+`）。注意，连接的字符串中不会添加空格：

```python
In [x]: 'Na' 'Cl'
Out[x]: 'NaCl'
```

这在生成长字符串时很有用，只要整个表达式包含在括号中，就可以将其分成多行：

```python
In [x]: quote = ('For me chemistry represented an indefinite cloud of future'
                 ' potentialities which enveloped my life to come in black'
                 ' volutes torn by fiery flashes')
```

### 3.1 定义字符串

表 3.1 常用 Python 转义序列

| 转义序列 | 含义 |
|---|---|
| \' | 单引号 (') |
| " | 双引号 (") |
| \n | 换行符 (LF) |
| \r | 回车符 (CR) |
| \t | 水平制表符 |
| \ | 反斜杠字符本身 |
| \u, \U, \N{} | 通过其码点标识的 Unicode 字符 |

换行符不包含在字符串中：为了表示换行和其他特殊字符（如制表符），需要使用所谓的*转义字符*，其前缀为反斜杠（'\'，参见表 3.1）。然而，它们不会在 Python 交互式 shell 或 Jupyter 输出单元格回显的字符串字面量中被解析。相反，应将它们传递给 `print` 函数。例如：

```
In [x]: 'Li\tNa\tK\tRb\n3\t11\t19\t37'
Out[x]: 'Li\tNa\tK\tRb\n3\t11\t19\t37'

In [x]: print('Li\tNa\tK\tRb\n3\t11\t19\t37')
Li    Na    K    Rb
3     11    19   37
```

这里，转义字符 `\t` 被打印为制表符，`\n` 结束一行输出并开始新的一行。

有些情况下（例如，定义 LaTeX 源代码字符串，参见第 14 章），我们不希望反斜杠表示转义字符；在这种情况下，要么转义反斜杠本身（'\'），要么定义一个*原始字符串*（`r'...'`），如下所示：

```
In [x]: print('\tan(\pi)')
        an(\pi)          # 糟糕：我们不想让 \t 变成制表符

In [x]: print('\tan(\pi)')    # 转义反斜杠
\tan(\pi)

In [x]: print(r'\tan(\pi)')    # 原始字符串
\tan(\pi)
```

`print` 函数功能极其强大，可以接受一个以逗号分隔的对象序列（包括数字，它会将其转换为字符串）并输出它们。默认情况下，它用单个空格分隔它们，并在输出末尾提供一个换行符。

```
In [x]: print('Standard atomic weight of Na:', 22.99)
Standard atomic weight of Na: 22.99

In [x]: print('2 + 3 =', 2 + 3)
2 + 3 = 5
```

`\n` 和 `\r` 的区别在于，后者将打印“光标”返回到行首，但不创建新行，因此后续输出会覆盖之前的内容：

```
In [x]: print("Fluorine\rChl")
Chlorine
```

Unicode 字符可以通过其*码点*来标识：世界上几乎所有主要书写语言中的每个字符都被分配了一个 Unicode 标准内的整数，这个整数代码可以在 Python 字符串中使用 `\u` 转义码来表示：¹

```
In [x]: print("\u212b")   # 瑞典语 Å，用于表示埃
Å
```

一些常见字符有特定的名称，可以使用 N 转义字符来引用：

```
In [x]: print("\N{GREEK CAPITAL LETTER DELTA}")
Δ
```

### 3.2 字符串索引和切片

可以使用索引表示法 `s[i]` 来访问单个字符，其中索引 `i` 是字符在字符串中的位置，*从零开始*。例如，

```
In [x]: s = 'Plutonium'
In [x]: s[0]
Out[x]: 'P'

In [x]: s[4]
Out[x]: 'o'
```

如果索引 `i` 是负数，则被视为从字符串末尾开始倒数计数（最后一个字符位于“位置” -1）：

```
In [x]: s[-1]
Out[x]: 'm'
```

```
In [x]: s[-3]
Out[x]: 'i'
```

| 字符 | P | l | u | t | o | n | i | u | m |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| 索引 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

*子字符串*是通过使用表示法 `s[i:j]` 对字符串进行*切片*获得的，其中 *i* 是要使用的第一个字符的索引，*j* 是要取的最后一个字符的*下一个*位置。也就是说，子字符串包含起始字符但不包含结束字符：

```
In [x]: s[2:4]
Out[x]: 'ut'    # 子字符串是 s[2] + s[3]，即第三和第四个字符
```

这需要一点时间来适应，但它实际上非常有用：返回的字符串包含 *j - i* 个字符，并且连续的切片使用从前一个切片结束处开始的索引：

```
In [x]: s[0:4] + s[4:7] + s[7:9]
Out[x]: 'Plutonium'
```

字符串可以向后切片或使用第三个值进行不同步长的切片：`s[i:j:stride]`；如果省略了 `i`、`j`、`stride` 中的任何一个，则分别假定为字符串的开头（`i=0`）、字符串的结尾和步长=1（连续字符）：

```
In [x]: s[:5]          # 前五个字符
Out[x]: 'Pluto'

In [x]: s[1:6:2]       # s[1], s[3], s[5]
Out[x]: 'ltn'

In [x]: s[::-1]
Out[x]: 'muinotulP'    # 整个字符串，反转
```

Python 中的字符串是*不可变的*；它们不能被原地修改：

```
In [x]: s = 'alkane'
Out[x]: s[3] = 'e'
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-65-44f92721ca9f> in <module>
----> 1 s[3] = 'e'

TypeError: 'str' object does not support item assignment
```

相反，可以从旧字符串的切片创建一个新字符串：

```
In [x]: s[:3] + 'e' + s[4:]       # 'alk' + 'e' + 'ne'
Out[x]: 'alkene'
```

当然，新字符串可以赋值给一个变量名，包括同一个变量名，如果我们愿意的话：

```
In [x]: s = s[:3] + 'y' + s[4:]    # 'alk' + 'y' + 'ne'
In [x]: s
Out[x]: 'alkyne'
```

### 3.3 字符串方法

Python 附带了大量用于操作字符串的方法。完整列表在文档中给出，² 但这里演示了最有用的一些：

```
In [x]: f = 'CH3CH2CH2CH3'
In [x]: len(f)           # 序列长度，一个内置函数
Out[x]: 12

In [x]: f.count('CH2')   # 子字符串的数量
Out[x]: 2

In [x]: f.lower()        # 也有 f.upper()
Out[x]: 'ch3ch2ch2ch3'

In [x]: f.index('CH2')   # 子字符串的第一个索引
Out[x]: 3

In [x]: # 从 f 的两端移除字符 'C'、'H'、'3' 中的任意一个
In [x]: f.strip('CH3')
Out[x]: '2CH2'

In [x]: f.removeprefix('CH3')  # 也有 f.removesuffix()；仅限 Python 3.9+
Out[x]: 'CH2CH2CH3'

In [x]: f.replace('CH3', 'NH2')
Out[x]: 'NH2CH2CH2NH2'
```

同样，`f` 是不可变的，这些操作不会改变它：它们返回一个新的 Python 对象。这意味着它们可以链接在一起，例如：

```
In [x]: f.removeprefix('CH3').removesuffix('CH3').lower()
Out[x]: 'ch2ch2'
```

另请参阅第 4.4 节关于字符串方法 `split` 和 `join` 的信息。

### 3.4 字符串格式化

当一个数字被打印到屏幕时，Python 会将其转换为字符串，并尽力选择合适的表示形式：整数总是输出其所有数字；³ 对于非常大或非常小的浮点数，使用科学记数法：

```
In [x]: N_A = 602_214_076_000_000_000_000_000
In [x]: print(N_A)
602214076000000000000000

In [x]: print(float(N_A))
6.02214076e+23
```

数字的格式化方式可以使用字符串 `format` 方法来控制。在其最简单的用法中，值只是被插入到由花括号（'{}'）指示的位置的字符串模板中：

```
In [x]: c = 299792458
In [x]: units = 'm.s-1'
In [x]: 'The speed of light is c = {} {}'.format(c, units)
Out[x]: 'The speed of light is c = 299792458 m.s-1'
```

传递给 `format` 方法的参数也可以在花括号内通过名称或（从零开始的）索引来引用：

```
In [x]: '{0} = {1} {cgs_units}'.format('c', c * 100, cgs_units='cm.s-1')
Out[x]: 'c = 29979245800 cm.s-1'
```

有一种特殊的语法可以细化这些插值字符串的格式：字段宽度、填充小数位数等。从整数开始，为数字分配的空间宽度 $w$ 用 `:wd` 指定，如下所示：

```
In [x]: '{:6d}'.format(42)
Out[x]: '    42'
```

数字 42 被输出为六个字符的字符串，左侧用空格填充。浮点数可以指定精度 $p$ 以及宽度：`:w.pf` 和 `:w.pe` 分别用于定点表示法和科学记数法：

```
In [x]: k_B = 1.380649e-23
In [x]: '{:12.3e}'.format(k_B) # 12 个字符，3 位小数
Out[x]: '   1.381e-23'

In [x]: '{:.3e}'.format(k_B)    # 所需字符数，3 位小数
```

> ³ 在最近版本的 Python 中，由于一个被认为的安全漏洞，打印大整数实际上有一个默认的 4300 位数的限制：将一个巨大的整数转换为字符串可能会消耗大量的内存和处理器资源。

¹ 有关 Unicode 的更多信息，请参阅官方网站，https://unicode.org/。要搜索表示特定字符的码点，有一个有用的在线服务 https://codepoints.net/。

² https://docs.python.org/3/library/stdtypes.html#string-methods.

请注意，如果省略宽度，Python 会根据所需精度自动调整字符串长度。

还有其他几种有用的格式说明符：`:w.pg` 会根据数字的大小和请求的精度（根据一些相当复杂的规则）在定点表示法和科学计数法之间切换。使用 `:ws` 将字符串插值到其他字符串中（这有时对于对齐输出是必要的）。

自 Python 3.6 版本起，可以使用 *f-strings* 直接插值对象的值。对象的变量名放在冒号之前，字符串定义在引号内，并以字母 `f` 开头，如下所示：⁴

```
In [x]: f"Boltzmann's constant is approximately {k_B:.3e} J.K-1"
Out[x]: "Boltzmann's constant is approximately 1.381e-23 J.K-1"
```

甚至可以在插值花括号内进行计算：也就是说，插值的对象可以源自一个 *表达式*。为了保持代码清晰，最好不要在 f-string 中包含复杂的表达式，但通常会在必要时进行简单的单位转换：

```
In [x]: print(f'The speed of light is approximately {c/1000:.3f} km.s-1')
The speed of light is approximately 299792.458 km.s-1
```

### 3.5 示例

#### E3.1

##### 问题

给定 $n$，生成一个格式化的字符串，报告线性烷烃 $C_nH_{2n+2}$ 的质量。取 C 和 H 的摩尔质量分别为 $12.0107 \text{ g mol}^{-1}$ 和 $1.00784 \text{ g mol}^{-1}$。

##### 解答

```
# 碳、氢原子的摩尔质量 (g.mol-1)。
mC, mH = 12.0107, 1.00784
# 字符串格式化模板。
fmt = 'Mass of {:5s}: {:6.2f} g.mol-1'
```

```
n = 2
nH = 2 * n + 2
formula = 'C{}H{}'.format(n, nH)          # 或 f'C{n}H{nH}'
print(fmt.format(formula, n * mC + nH * mH))

n = 8
nH = 2 * n + 2
formula = 'C{}H{}'.format(n, nH)
print(fmt.format(formula, n * mC + nH * mH))
```

```
Mass of C2H6 :  30.07 g.mol-1
Mass of C8H18: 114.23 g.mol-1
```

#### E3.2

##### 问题

生成一个格式良好的列表，列出物理常数 $h$、$c$、$k_B$、$R$ 和 $N_A$ 的值，保留四位有效数字，并附上单位。

##### 解答

首先为物理常数的值和单位定义变量。

```
h, h_units = 6.62607015e-34, 'J.s'
c, c_units = 299792458, 'm.s-1'
kB, kB_units = 1.380649e-23, 'J.K-1'
R, R_units = 8.314462618, 'J.K.mol-1'
N_A, N_A_units = 6.02214076e+23, 'mol-1'
```

我们可以通过字符串连接在单个字符串中定义常数列表。可以将赋值拆分到多行输入中，但右侧必须用括号括起来，Python 才能将其解释为单个表达式。

```
s = (f'h   = {h:9.3e} {h_units}\n'
     f'c   = {c:9.3e} {c_units}\n'
     f'kB  = {kB:9.3e} {kB_units}\n'
     f'R   = {R:9.3f} {R_units}\n'
     f'N_A = {N_A:9.3e} {N_A_units}')
```

```
print(s)
```

```
h   = 6.626e-34 J.s
c   = 2.998e+08 m.s-1
kB  = 1.381e-23 J.K-1
R   = 8.314 J.K.mol-1
N_A = 6.022e+23 mol-1
```

### 3.6 练习

P3.1 以下变量定义了 CO₂ 和 H₂O 的一些热力学性质：

```
# CO2 的三相点 (K, Pa)。
T3_CO2, p3_CO2 = 216.58, 5.185e5
# CO2 的熔化焓 (kJ.mol-1)。
DfusH_CO2 = 9.019
# CO2 的熔化熵 (J.K-1.mol-1)。
DfusS_CO2 = 40
# CO2 的汽化焓 (kJ.mol-1)。
DvapH_CO2 = 15.326
# CO2 的汽化熵 (J.K-1.mol-1)。
DvapS_CO2 = 70.8

# H2O 的三相点 (K, Pa)。
T3_H2O, p3_H2O = 273.16, 611.73
# H2O 的熔化焓 (kJ.mol-1)。
DfusH_H2O = 6.01
# H2O 的熔化熵 (J.K-1.mol-1)。
DfusS_H2O = 22.0
# H2O 的汽化焓 (kJ.mol-1)。
DvapH_H2O = 40.68
# H2O 的汽化熵 (J.K-1.mol-1)。
DvapS_H2O = 118.89
```

使用一系列带有 f-string 的 print 语句生成以下格式化的表格：

| | CO2 | H2O |
|---|---|---|
| p3 /Pa | 518500 | 611.73 |
| T3 /K | 216.58 | 273.16 |
| DfusH /kJ.mol-1 | 9.019 | 6.010 |
| DfusS /J.K-1.mol-1 | 40.0 | 22.0 |
| DvapH /kJ.mol-1 | 15.326 | 40.680 |
| DvapS /J.K-1.mol-1 | 70.8 | 118.9 |

## 4 列表与循环

### 4.1 定义、语法和用法

字符串是 *序列* 的一个例子：一个对象（这里是字符）的集合，可以逐个取出（即迭代）。从序列中检索对象的语法是：

```
for object in sequence:
    # 对 object 进行一些操作
    ...
```

这是一个 **for** 循环：*缩进四个空格* 的代码块会对序列中的每个对象执行一次。例如，

```
In [x]: name = 'tin'
   ...: for letter in name:
   ...:     print(letter)
   ...:
t
i
n
```

另一个重要的 Python 序列是 **列表**：一个有序的对象集合，对象可以是任何类型。列表定义为方括号内用逗号分隔的对象序列：

```
In [x]: mylist = [4, 'Sn', 'sodium', 3.14159]
```

列表可以像字符串一样进行索引、切片和迭代：

```
In [x]: print(mylist[2])          # mylist 中的第三项
sodium

In [x]: print(mylist[2::])        # 从第三项开始的所有项
['sodium', 3.14159]

In [x]: for item in mylist:       # 遍历 mylist 中的所有项
....:     print(item)
....:
4
Sn
sodium
3.14159
```

与字符串不同，列表是 *可变的*：它们可以通过各种方式就地修改，例如通过直接赋值：

```
In [x]: mylist[2] = 'potassium'
In [x]: mylist
Out[x]: [4, 'Sn', 'potassium', 3.14159]
```

还有其他一些重要的列表操作方法：append 将一个项目添加到列表末尾（使其长度增加一）：

```
In [x]: mylist.append(-42)

In [x]: mylist
Out[x]: [4, 'Sn', 'sodium', 3.14159, -42]
```

**extend** 可用于连接两个列表：

```
In [x]: list1 = ['H', 'He', 'Li']

In [x]: list2 = ['Be', 'B', 'C']

In [x]: list1.extend(list2)

In [x]: list1
Out[x]: ['H', 'He', 'Li', 'Be', 'B', 'C']
```

可以通过将任何可迭代对象传递给 list() 构造函数来创建新列表：

```
In [x]: list('helium')
Out[x]: ['h', 'e', 'l', 'i', 'u', 'm']
```

单个数字是不可迭代的，所以 list(3.14159) 会失败：

```
In [x]: list(3.14159)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-32-8870af92a665> in <module>
----> 1 list(3.14159)

TypeError: 'float' object is not iterable
```

然而，str(3.14159)，即该数字的字符串表示 "3.14159"，是可迭代的，因此我们可以创建一个包含其字符的列表：

```
In [x]: list(str(3.14159))
Out[x]: ['3', '.', '1', '4', '1', '5', '9']
```

### 4.2 range 和 enumerate

要生成一个等间隔的整数序列（等差数列），有一个名为 range 的内置函数。使用单个参数时，range(n) 生成整数 0, 1, 2, ... n-1：

```
In [x]: for i in range(4):
   ...:     print(i, i**2, i**3)
   ...:
   ...:
0 0 0
1 1 1
2 4 8
3 9 27
```

请注意，此序列遵循从 0 开始并在 n-1 结束的一般规则。这意味着它适用于生成其他序列（如列表和字符串）的索引。
回顾遍历字符串中字符的示例：

```
In [x]: for letter in 'tin':
   ...:     print(letter)
   ...:
t
i
n
```

这里的示例展示了 Python 作为一门语言的表达能力。在其他语言中，需要跟踪序列的索引并使用它逐个检索项目，这可以通过 range 函数实现：

```
In [x]: name = 'tin'
In [x]: for i in range(len(name)):    # 即 i = 0, 1, 2, 3
   ...:     print(name[i])
   ...:
   ...:
t
i
n
```

在 Python 中不鼓励这种使用 range 的方式——更简单清晰的语法 `for letter in name:` 更易于理解和维护。如果出于某种原因，你确实需要每个项目的索引以及项目本身，还有另一个内置`enumerate` 函数：它同时返回索引和值，可以在循环中解包为两个变量：

```
In [x]: for i, letter in enumerate('zinc'):
    ...:     print(i, ':', letter)
    ...:
0 : z
1 : i
2 : n
3 : c
```

### 4.3 创建列表

由于列表可以在原地增长，创建列表的一种方法是简单地逐个追加其元素：

```
In [x]: my_list = []
In [x]: for i in range(5):
    ...:     my_list.append((i + 1)**2)

In [x]: my_list
Out[x]: [1, 4, 9, 16, 25]
```

然而，在这种情况下，有一种更简洁的语法被广泛使用：列表推导式：

```
In [x]: my_list = [(i + 1)**2 for i in range(5)]

In [x]: my_list
Out[x]: [1, 4, 9, 16, 25]
```

列表推导式中可以使用相当复杂的表达式，但最好确保代码仍然易于理解。幸运的是，Python 的表达能力足够强，可以链式调用多个函数而不失可读性。例如，计算一些角度 θ 的 sin θ：

```
In [x]: import math
In [x]: angles = [0, 30, 60, 90, 120, 150, 180]
In [x]: sines = [round(math.sin(math.radians(theta)), 3) for theta in angles]
In [x]: sines
Out[x]: [0.0, 0.5, 0.866, 1.0, 0.866, 0.5, 0.0]
```

### 4.4 split 和 join

这两个有用的方法作用于字符串。要根据给定的分隔符将字符串分割成子字符串列表，请调用 `split()`：

```
In [x]: 'a,b,c'.split(',')
Out[x]: ['a', 'b', 'c']

In [x]: 'a::b::c'.split(':')
Out[x]: ['a', '', 'b', '', 'c']

In [x]: 'a::b::c'.split('::')
Out[x]: ['a', 'b', 'c']
```

如果您希望根据*任意数量*的空白字符（空格、制表符）进行分割，则无需向 `split()` 提供参数：

```
In [x]: 'a  b    c'.split()
Out[x]: ['a', 'b', 'c']
```

`join` 方法执行相反的操作：它使用指定的分隔符连接字符串序列：

```
In [x]: '-'.join(['a', 'b', 'c'])
'a-b-c'
```

该序列不必是 `list`：字符串是字符序列（字符本身也是字符串），因此以下方式也有效：

```
In [x]: '-'.join('abc')
'a-b-c'
```

### 4.5 zip

有时需要同时迭代两个或多个序列。这可以通过直接索引来实现，例如：

```
In [x]: list1 = [1, 2, 3]
In [x]: list2 = ['a', 'b', 'c']
In [x]: for i in range(len(list1)):
   ...:     print(list1[i], list2[i])
   ...:
1 a
2 b
3 c
```

内置函数 `zip` 允许在没有显式索引的情况下进行迭代：当循环遍历时，它会依次发出每个序列中的匹配项：

```
In [x]: for number, letter in zip(list1, list2):
   ...:     print(number, letter)
   ...:
1 a
2 b
3 c
```

如果序列长度不同，`zip` 将返回匹配的元素，直到最短的序列耗尽：

```
In [x]: seq1 = 'abcdefghijk'
In [x]: seq2 = range(1000)
In [x]: seq3 = ['Be', 'Mg', 'Ca', 'Sr']
In [x]: for letter, number, symbol in zip(seq1, seq2, seq3):
    ...:     print(letter, number, symbol)
    ...:
a 0 Be
b 1 Mg
c 2 Ca
d 3 Sr
```

### 4.6 示例

#### E4.1

##### 问题

生成一个包含前10个元素符号及其对应原子序数 Z 的表格。

##### 解答

由于 Python 的索引从 0 开始，我们必须将元素符号有序列表的索引加 1 才能得到 Z：

```
symbols = ['H', 'He', 'Li', 'Be', 'B', 'C', 'N', 'O', 'F', 'Ne']
print('Element | Z')
print('------------')
for Z, symbol in enumerate(symbols):
    print('    {:2s} | {:2d}'.format(symbol, Z+1))
```

```
Element | Z
------------
    H |  1
   He |  2
   Li |  3
   Be |  4
    B |  5
    C |  6
    N |  7
    O |  8
    F |  9
   Ne | 10
```

或者，`enumerate` 接受一个可选参数 `start`，它设置要返回的第一个整数作为计数：

```
for Z, symbol in enumerate(symbols, start=1):
    print('    {:2s} | {:2d}'.format(symbol, Z))
```

```
H | 1
He | 2
Li | 3
Be | 4
B | 5
C | 6
N | 7
O | 8
F | 9
Ne | 10
```

#### E4.2

##### 问题

根据表 4.1 中列出的成分和质量，计算干空气的平均摩尔质量：

##### 解答

```
# 干空气的成分：分子式、体积百分比组成和摩尔质量（g.mol-1）。
molecule = ['N2', 'O2', 'Ar', 'CO2']
mass = [28.0134, 31.9898, 39.948, 44.0095]
composition = [78.084, 20.946, 0.9290, 0.041]
```

我们现在需要同时迭代两个列表来计算平均值：

$\bar{M}_{\text{air}} = \sum_{i} x_i M_i,$

其中 $x_i$ 是空气第 $i$ 个成分的体积分数，其摩尔质量为 $M_i$。

表 4.1 干空气的成分

| 分子 | 质量 /Da | 成分 /% |
| :--- | :--- | :--- |
| N2 | 28.0134 | 78.084 |
| O2 | 31.9898 | 20.946 |
| Ar | 39.948 | 0.9290 |
| CO2 | 44.0095 | 0.041 |

```
mean_air_mass = 0
for m, x_perc in zip(mass, composition):
    mean_air_mass += m * x_perc / 100

print('Mean mass of dry air: {:.2f} g.mol-1'.format(mean_air_mass))
```

```
Mean mass of dry air: 28.96 g.mol-1
```

#### E4.3

##### 问题

一个气球，未充气时质量为 0.8 克，在 1 个大气压的环境压力下充入氦气至体积为 2 升。在以下温度下，气球受到的净力是多少：−20、0、25、40°C？

取 $M(\text{He}) = 4 \text{ g mol}^{-1}$，空气的平均摩尔质量 $\bar{M}_{\text{air}} = 29 \text{ g mol}^{-1}$，重力加速度 $g = 9.8 \text{ kg m s}^{-2}$。

##### 解答

将氦气视为理想气体，其物质的量为 $n = pV/RT$，其中压力 $p$ 可以取为与环境压力相同（忽略充气气球表面曲率的影响）。

气球受到两个力：其重量 $F_{\text{g}} = -mg$，其中 $m = m_{\text{balloon}} + m_{\text{He}}$，以及由于排开空气产生的浮力 $F_{\text{b}} = m_{\text{air}}g$。净力为 $F = F_{\text{g}} + F_{\text{b}}$，其中 $F$ 为负值表示气球会下沉（力向下），正值表示会上升。

首先，为本问题中的常量和参数定义一些变量：

```
# 气体常数（J.K-1.mol-1）和重力加速度（kg.m.s-2）。
R = 8.314
g = 9.8
# 压力，Pa
p = 101325
# 充气体积，m3。
V = 2.e-3
# 未充气气球的质量（kg）。
m_balloon = 0.8 / 1000
# 氦气的摩尔质量和空气的平均摩尔质量（g.mol-1）。
M_He = 4
M_air = 29
```

现在可以在一个遍历不同温度的循环中进行净力的计算：

```
# 温度，摄氏度
temperatures = [-20, 0, 25, 40]
```

```
for T in temperatures:
    # 充气气球中氦气的物质的量（mol）和质量（kg）。
    n_He = p * V / R / (T + 273)
    m_He = M_He / 1000 * n_He
    # 排开相同物质的量的空气，但空气更重。
    m_air = M_air / 1000 * n_He
    # 净力。
    F = (m_air - m_He - m_balloon) * g
    print('{:3d} deg C   {:.4f} N'.format(T, F))
```

```
-20 deg C   0.0158 N
  0 deg C   0.0140 N
 25 deg C   0.0122 N
 40 deg C   0.0112 N
```

循环可以嵌套。例如，我们可以对氖气和氩气重复进行计算。

```
# 气体及其摩尔质量
gases = ['He', 'Ne', 'Ar']
gas_masses = [4, 20, 40]
# 温度，摄氏度
temperatures = [-20, 0, 25, 40]

for T in temperatures:
    # 充气气球中气体的物质的量（mol）和质量（kg）。
    n = p * V / R / (T + 273)
    # 排开空气的质量。
    m_air = M_air / 1000 * n
    for gas, M_gas in zip(gases, gas_masses):
        m_gas = M_gas / 1000 * n
        # 净力。
        F = (m_air - m_gas - m_balloon) * g
        print('{} at {:3d} deg C: Force = {:8.5f} N'.format(gas, T, F))
```

```
He at -20 deg C: Force =  0.01576 N
Ne at -20 deg C: Force =  0.00066 N
Ar at -20 deg C: Force = -0.01823 N
He at   0 deg C: Force =  0.01403 N
Ne at   0 deg C: Force =  0.00003 N
Ar at   0 deg C: Force = -0.01746 N
He at  25 deg C: Force =  0.01220 N
Ne at  25 deg C: Force = -0.00063 N
Ar at  25 deg C: Force = -0.01666 N
He at  40 deg C: Force =  0.01124 N
Ne at  40 deg C: Force = -0.00097 N
Ar at  40 deg C: Force = -0.01623 N
```

稍加思考，我们可以使用 `print` 生成一个结果表格。

```
print('Net force on balloon (in newtons; +ve is up)')
print('    T       He       Ne       Ar')
for T in temperatures:
```

## 4 列表与循环

```python
# 充气气球中气体的物质的量（mol）和质量（kg）。
n = p * V / R / (T + 273)
# 被排开空气的质量。
m_air = M_air / 1000 * n
print('{:3d} C'.format(T), end='')
for gas, M_gas in zip(gases, gas_masses):
    m_gas = M_gas / 1000 * n
    # 净力。
    F = (m_air - m_gas - m_balloon) * g
    print('{:10.5f}'.format(F), end='')
print()
```

气球所受净力（单位：牛顿；正值表示向上）

| T | He | Ne | Ar |
|---|---|---|---|
| -20 °C | 0.01576 | 0.00066 | -0.01823 |
| 0 °C | 0.01403 | 0.00003 | -0.01746 |
| 25 °C | 0.01220 | -0.00063 | -0.01666 |
| 40 °C | 0.01124 | -0.00097 | -0.01623 |

这里，我们使用了 `end=''` 来抑制 `print` 函数在输出末尾添加换行符的默认行为。单独的 `print()` 命令则仅输出一个换行符。

## 5 比较与流程控制

### 5.1 比较与逻辑

到目前为止，我们编写的代码都是按照预定顺序执行的，一条接一条地执行语句（或者在 **for** 循环的情况下，重复固定次数）。

然而，对于许多程序来说，能够*分支*执行非常重要：根据一个或多个条件执行不同的代码语句。在 Python 中，这是通过 **if ... elif ... else** 语法实现的，其中对象之间的比较结果为 True 或 False。表 5.1 列出了一些有用的比较运算符。请注意，要比较两个对象（例如数字）是否相等，运算符是 ==：两个等号，不要与用于赋值的单个等号 = 混淆。

```python
In [x]: a = 4

In [x]: a == 2 + 2
Out[x]: True

In [x]: a >= 5
Out[x]: False
```

比较可以与逻辑运算符关键字 **and**、**not** 和 **or** 结合使用：

```python
In [x]: a, b, c = 1, 2, 3

In [x]: a > b or c > b
Out[x]: True

In [x]: a > b and c > b
Out[x]: False

In [x]: not a > b
Out[x]: True
```

表 5.1 Python 比较运算符

| 运算符 | 描述 |
| :--- | :--- |
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |

需要考虑优先级问题。规则是算术运算（+、* 等）的优先级始终高于比较运算（==、< 等），而比较运算的优先级始终高于逻辑运算符。在逻辑运算符内部，优先级从高到低依次为 not、and、or。与算术运算一样，括号中的表达式具有最高的优先级。因此：

```python
In [x]: not a == 1 and b > c    # (not True) and False => False
Out[x]: False

In [x]: not (a == 1 and b > c)    # not (True and False) => (not False) => True
Out[x]: True
```

还有一些其他有用的“成员运算符”：in 和 not in 分别用于测试序列的成员资格和非成员资格：

```python
In [x]: metals = 'Sc Ti V Cr Mn Fe Co Ni Cu Zn'.split()

In [x]: metals
Out[x]: ['Sc', 'Ti', 'V', 'Cr', 'Mn', 'Fe', 'Co', 'Ni', 'Cu', 'Zn']

In [x]: 'Fe' in metals
Out[x]: True

In [x]: 'V' not in metals
Out[x]: False
```

还有两个内置函数对于涉及序列中所有项目的比较很有用：any 在序列中任何一项等价于 True 时返回 True；all 在序列中所有项都等价于 True 时返回 True：

```python
In [x]: all(['a', True, 2])
Out[x]: True

In [x]: any([0, [], '', False])
Out[x]: False
```

如下所述，空的容器对象和数字零被视为等价于 False；其他对象的值则等价于 True。

### 5.2 if ... elif ... else

if ... 代码块（缩进 4 个空格，与循环相同）中的代码仅在 if 关键字后的表达式求值为 True 时才执行：

```python
In [x]: a = 3.14159
In [x]: if a > 3:
    ...:     print('a is greater than 3')
    ...:
a is greater than 3

In [x]: if a > 4:
    ...:     print('a is greater than 4')
    ...:
    ...:
```

else 关键字允许在表达式不为 True 时执行替代路径：

```python
In [x]: if a < 3:
    ...:     print('a is less than 3')
    ...: else:
    ...:     print('a is greater than 3')
    ...:
a is greater than 3
```

最后，elif 允许检查多个条件：执行第一个为 True 的比较之后的代码块：

```python
In [x]: if a < 3:
    ...:     print('a is less than 3')
    ...: elif a < 4:
    ...:     print('a is between 3 and 4')
    ...: else:
    ...:     print('a is greater than 4')
    ...:
a is between 3 and 4
```

True 和 False 是 Python 内置的常量布尔值（类型为 bool）。它们不能被更改或用作变量名。为了进行比较，Python 还具有真值的概念：非布尔对象根据其值被视为 True 或 False。特别地，值为 0 的浮点数或整数等价于 False（所有其他值等价于 True）；空字符串（''）和空列表（[]）为 False（任何包含内容的字符串或列表等价于 True）。这允许如下语法：

```python
In [x]: b = 10

In [x]: if b % 2:
    ...:     print('b is odd')
    ...: else:
    ...:     print('b is even')
    ...:
b is even
```

这里，如果 b 是奇数，b % 2 为 1（即 *b* mod 2 = 1，*b*/2 的余数），它等于 True；如果 b 是偶数，则 b % 2 为 0，它等于 False。

### 5.3 while 循环

创建循环的另一种方式是使用 **while** 关键字：**for** 循环执行固定次数的迭代，而 **while** 循环仅在其条件成立时执行其代码块。例如：

```python
In [x]: i = 0

In [x]: while i < 3:
    ...:     i += 1
    ...:     print(i)
    ...:
1
2
3
```

计数器 i 初始化为 0，这当然小于 3，因此 **while** 循环的主体执行。首先 i 递增，然后将其值（1）打印到屏幕。然后执行返回到 **while** 循环测试。这重复进行，直到 i 达到值 3：此时打印该值，但现在 **while** 循环测试 i < 3 返回 **False**，代码执行在循环结束后继续。

### 5.4 更多流程控制：break、continue 和 pass

这三个关键字允许对循环的执行进行进一步控制。当遇到 **break** 语句时，循环立即结束：

```python
In [x]: for i in range(10):
    ...:     print(i)
    ...:     if i == 3:
    ...:         break
    ...:
0
1
```

range(10) 对象将生成数字 0、1、2、...、9 并依次传递给 i，但当 i 达到 3 时，循环终止。break 的一个常见用途是从无限循环中跳出：

```python
In [x]: n = 0
    ...: while True:
    ...:     n += 1
    ...:     if not (n % 12 or n % 42):
    ...:         break
    ...: print(n)
84
```

上述代码打印能被 12 和 42 整除的最小数字。
当遇到 continue 语句时，当前循环迭代被放弃，并开始下一次迭代（如果有的话）。与 break 类似，continue 关键字可以在 for 循环和 while 循环中使用：

```python
In [x]: for n in range(10):
    ...:     if n % 3:
    ...:         continue
    ...:     print(n)
0
3
6
9
```

这里，仅当 n % 3 为 0（等价于 False）时，即 3 能整除 n 时，才执行 print 语句。否则，n % 3 等价于 True，执行 continue 语句，立即将代码流返回到 for 循环的顶部，递增 n。

### 5.5 异常

Python 代码中遇到的错误条件被报告为异常，通常带有回溯报告，可以帮助追踪错误原因。例如，

```python
In [x]: print(float("2.3D-2"))
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
Input In [x], in <module>
----> 1 print(float("2.3D-2"))

ValueError: could not convert string to float: '2.3D-2'
```

## 5 比较与流程控制

表 5.2 常见的 Python 异常

| 异常 | 原因与描述 |
|---|---|
| IndexError | 使用超出范围的下标对序列（如列表或字符串）进行索引。 |
| KeyError | 使用字典中不存在的键对字典（见第 7.4 节）进行索引。 |
| NameError | 引用了一个未定义的变量名。 |
| TypeError | 试图将一个类型不合适的对象用作内置操作或函数的参数。 |
| ValueError | 试图将一个类型正确但值不兼容的对象用作内置操作或函数的参数。 |
| ZeroDivisionError | 试图除以零（无论是显式地（使用 "/" 或 "//"）还是作为取模运算 "%" 的一部分）。 |
| SyntaxError | 使用了不正确的 Python 语法，例如试图将保留关键字赋值给变量名、省略右括号或使用单等号 = 进行比较而不是 ==。 |

此处报告的异常是一个 ValueError：传递给 float 函数的对象是一个字符串 "2.3D-2"，其类型是正确的，但其值包含一个无效字符 ('D')，因此 float 无法将其转换为浮点数。

一些常见的异常列在表 5.2 中。

地道的 Python 遵循 EAFP 这个缩写所总结的哲学：*请求原谅比寻求许可更容易*：与其试图避免异常，通常的做法是直接运行代码，但将其放在一个 try 块中，后面跟一个 except 块来处理任何预期的错误。¹ 例如：

```
In [x]: x = 0

In [x]: try:
   ...:     print(4 / x)
   ...: except ZeroDivisionError:
   ...:     print("4 / 0 is not defined!")

4 / 0 is not defined!
```

无论打印的是 4/x 的值还是警告消息，代码执行都会在此 try ... except 块之后正常继续。

¹ *未预期*的错误预计会停止代码执行并向用户报告。

### 5.6 示例

#### E5.1

##### 问题

给定以下各种金属的标准熔点和沸点数据，确定它们在 500°C 时的状态（固态、液态或气态）。

```
metals = ['Fe', 'Al', 'Hg', 'Ti', 'Pb']
# Standard phase change temperatures for each metal, in K.
melting_points = [1811, 933, 234, 1941, 601]
boiling_points = [3134, 2743, 630, 3560, 2022]
```

##### 解答

首先将参考温度 T 转换为开尔文，然后同时遍历这三个列表。对于每种金属，将 T 与其沸点和熔点进行比较。

```
# Temperature (K)
T = 500 + 273
for metal, Tm, Tb in zip(metals, melting_points, boiling_points):
    if T > Tb:
        print(f'{metal} is a gas at {T} K')
    elif T > Tm:
        print(f'{metal} is a liquid at {T} K')
    else:
        print(f'{metal} is a solid at {T} K')
```

```
Fe is a solid at 773 K
Al is a solid at 773 K
Hg is a gas at 773 K
Ti is a solid at 773 K
Pb is a liquid at 773 K
```

要生成一个布尔值列表（True 或 False），表示 T 是否小于沸点，我们可以使用 append 方法：

```
is_gas = []
for Tb in boiling_points:
    if T > Tb:
        is_gas.append(True)
    else:
        is_gas.append(False)
is_gas
```

```
[False, False, True, False, False]
```

然而，我们可以完全省去 if ... else 块：由于我们追加的是比较 T < Tb 的结果（True 或 False），一种更好的方式是：

```
is_gas = []
for Tb in boiling_points:
    is_gas.append(T > Tb)
is_gas
```

```
[False, False, True, False, False]
```

更好的是，我们可以不使用 append 方法来创建这个列表：使用列表推导式（见第 4.3 节）来生成列表：

```
is_gas = [T > Tb for Tb in boiling_points]
is_gas
```

```
[False, False, True, False, False]
```

内置函数 any 和 all 可以分别用来确定在温度 T 下，是否有任何金属或所有金属是气态：

```
any(is_gas), all(is_gas)
```

```
(True, False)
```

#### E5.2

##### 迭代弱酸近似法

示例 E2.3 演示了弱酸 pH 值的计算，其中涉及根据酸解离常数计算氢离子浓度 $x = [H^+]$：

$$K_a \approx \frac{[H^+][A^-]}{[HA]c^\ominus} = \frac{x^2}{(c-x)c^\ominus}.$$

由于对于弱酸 $x \ll c$，可以通过在此方程中令 $c - x \approx c$ 来获得 $x$ 的估计值，从而得到 $x \approx \sqrt{K_a c c^\ominus}$。

*迭代弱酸*近似法通过以下迭代计算改进了这个估计值：

$$x^{(n+1)} = \sqrt{K_a c^\ominus (c - x^{(n)})}.$$

即使从 $x^{(0)} = 0$ 开始，这个过程也会迅速收敛到 $x$ 的正确值。

回到 0.1 M 乙酸（$K_a = 1.754 \times 10^{-5}$）：

```
import numpy as np

# The acid dissociation constant of acetic acid.
Ka = 1.754e-5

# "Standard" amount concentration, 1 M = 1 mol.dm-3.
c_std = 1

# The concentration of the acid.
c = 0.1

# Iterate until x changes by less than this amount.
TOL = 1.e-5

x_old = 0
while True:
    x_new = np.sqrt(Ka * c_std * (c - x_old))
    if abs(x_new - x_old) < TOL:
        break
    x_old = x_new
print(x_new)
print('pH = {:.3f}'.format(-np.log10(x_new)))
```

```
0.0013155874194253987
pH = 2.881
```

这个值（精确到 4 位有效数字）与示例 E2.3 中通过求解二次方程得到的值相同。

#### E5.3

##### 问题

确定在 $T = 25\ ^{\circ}\mathrm{C}$ 和 $p = 10\ \mathrm{kPa}$ 下己烷蒸气的摩尔体积 $V_{\mathrm{m}}$。使用范德华状态方程，参数为 $a = 2.471\ \mathrm{m}^6\ \mathrm{bar}\ \mathrm{mol}^{-2}$ 和 $b = 1.735 \times 10^{-4}\ \mathrm{m}^3\ \mathrm{mol}^{-1}$。

##### 解答

范德华状态方程为：

$$p = \frac{RT}{V_{\mathrm{m}} - b} - \frac{a}{V_{\mathrm{m}}^2}$$

我们的第一反应可能是重新排列这个方程以求解 $V_{\mathrm{m}}$：

$$pV_{\mathrm{m}}^3 - (bp + RT)V_{\mathrm{m}}^2 + aV_{\mathrm{m}} - ab = 0$$

不幸的是，这是关于 $V_{\mathrm{m}}$ 的一个三次方程，没有简单的方法可以直接找到（相关的）根（尽管有可用的公式，但它们很复杂，而且我们需要排除虚根）。

然而，有一种基于迭代的数值方法。另一种重新排列方式给出：

$$V_{\mathrm{m}} = b + \frac{RT}{p + \frac{a}{V_{\mathrm{m}}^2}}$$

其中分子间相互作用项 $\frac{a}{V_{\mathrm{m}}^2} \ll p$。如果我们从一个初始猜测值 $V_{\mathrm{m}}^{(0)}$ 开始，可以预期通过迭代过程逐步获得对真实 $V_{\mathrm{m}}$ 的更好近似：

$$V_{\mathrm{m}}^{(n+1)} = b + \frac{RT}{p + \frac{a}{V_{\mathrm{m}}^{(n)2}}}.$$

一个合理的初始猜测值是 $V_{\mathrm{m}}^{(0)} = \frac{RT}{p}$，即理想气体状态方程预测的摩尔体积。

首先，定义我们需要的常数和参数：

```
import math
# The gas constant, in J.K-1.mol-1.
R = 8.314
# Van der Waals parameters for hexane: m6.Pa.mol-2 and m3.mol-1, respectively.
a, b = 2.471, 1.735e-4
# The temperature (K) and pressure (Pa) for the problem.
T, p = 25 + 273.15, 10 * 1000
```

理想气体摩尔体积（单位为 $\mathrm{m}^3$）是：

```
Vm = R * T / p
Vm
```

```
0.0024788191
```

我们将迭代直到 $V_{\mathrm{m}}$ 的值变化小于某个小量 TOL。

```
TOL = 1.e-12
Vold = R * T / p
while True:
    Vm = b + R * T / (p + a / Vold**2)
    print(Vm)
    if abs(Vm - Vold) < TOL:
        break
    Vold = Vm
print()
print('Vm = {:.4f} L.mol-1'.format(Vm*1000))
```

```
0.00023364429019125273
0.00017404750299408598
0.0001738038466444478
0.00017380299660870434
0.00017380299364529655
0.00017380299363496549

Vm = 0.1738 L.mol-1
```

最后，我们应该通过将这个 $V_m$ 值代回范德华状态方程来检查此过程是否收敛到了正确答案：

```
R * T / (Vm - b) - a / Vm**2
```

```
9999.990276411176
```

这接近于预期值 $p = 10$ kPa。

#### E5.4

##### 问题

给定一个表示原子电子构型的字符串，形式为 '1s2.2s2.2p4'，编写一个程序来验证该构型是否有效。应进行以下测试：

- 1. 轨道必须存在（'1s2.2d3' 无效）；
- 2. 轨道不得重复（'1s2.2s1.2s1' 无效）；以及
- 3. 轨道中的电子数不得超过其允许的最大数量。

##### 解答

原子轨道构型写作 $nl^N$，其中 $n = 1, 2, 3, \dots$ 是主量子数，$l = 0, 1, \dots, n - 1$ 是轨道角动量量子数，写作字母（$s$, $p$, $d$ 等），$N$ 是轨道的占据数。轨道的空间简并度为 $2l + 1$（磁量子数 $m_l = -l, -l + 1, \dots, l - 1, l$ 的不同取值），每个电子的自旋投影量子数可以是 $m_s = \pm \frac{1}{2}$，因此 $N$ 的最大值为 $2(2l + 1)$。

我们将逐步构建代码，并用一个（非常）无效的构型字符串进行测试。占据的轨道由字符 '.' 分隔，因此可以使用字符串的 split 方法将其转换为列表：

```
# A deliberately bad atomic configuration.
s = '1p2.2s2.2p6.2s3.4d10'

s.split('.')
```

### 5.7 练习

**P5.1** 以下列表包含元素符号：

```python
element_symbols = [
    'H', 'He', 'Li', 'Be', 'B', 'C', 'N', 'O', 'F', 'Ne', 'Na', 'Mg', 'Al',
    'Si', 'P', 'S', 'Cl', 'Ar', 'K', 'Ca', 'Sc', 'Ti', 'V', 'Cr', 'Mn', 'Fe',
    'Co', 'Ni', 'Cu', 'Zn', 'Ga', 'Ge', 'As', 'Se', 'Br', 'Kr', 'Rb', 'Sr', 'Y',
    'Zr', 'Nb', 'Mo', 'Tc', 'Ru', 'Rh', 'Pd', 'Ag', 'Cd', 'In', 'Sn', 'Sb', 'Te',
    'I', 'Xe', 'Cs', 'Ba', 'La', 'Ce', 'Pr', 'Nd', 'Pm', 'Sm', 'Eu', 'Gd', 'Tb',
    'Dy', 'Ho', 'Er', 'Tm', 'Yb', 'Lu', 'Hf', 'Ta', 'W', 'Re', 'Os', 'Ir', 'Pt',
    'Au', 'Hg', 'Tl', 'Pb', 'Bi', 'Po', 'At', 'Rn', 'Fr', 'Ra', 'Ac', 'Th', 'Pa',
    'U', 'Np', 'Pu', 'Am', 'Cm', 'Bk', 'Cf', 'Es', 'Fm', 'Md', 'No', 'Lr', 'Rf',
    'Db', 'Sg', 'Bh', 'Hs', 'Mt', 'Ds', 'Rg', 'Cn', 'Nh', 'Fl', 'Mc', 'Lv', 'Ts',
    'Og'
]
```

确定字母表中每个字母在这些元素符号中出现的次数（不区分大小写）。哪些字母没有出现？

# 6
## 函数

到目前为止，我们编写的代码可重用性不高。将代码组织成可以命名并重复执行（可能使用不同参数）的代码块是很有帮助的。也就是说，我们想编写自己的*函数*。这不仅有助于提高可移植性和避免重复代码行：它还有助于将复杂任务分解为更简单的任务，从而产生更易于理解和维护的代码。

### 6.1 定义函数

函数通过 `def` 语句定义，该语句为函数指定一个名称，并在括号中指定它接受的任何参数，后跟冒号。函数体缩进4个空格。调用时，函数的语句被执行；如果在任何地方遇到 `return` 关键字，则将指定的值返回给调用者。例如：

```python
In [x]: def cube(x):
   ...:     x_cubed = x**3
   ...:     return x_cubed
   ...:

In [x]: cube(3)
Out[x]: 27

In [x]: cube(4)
Out[x]: 64
```

这里的函数 `cube` 接受一个参数 `x`（要立方的数字），并返回一个值。要从函数返回两个或多个值，请用逗号分隔它们。例如，下面的程序定义了一个函数来返回二次方程 $ax^2 + bx + c$ 的两个根（假设它*有*两个实根）。此函数接受的适当参数是定义多项式的系数 $a$、$b$ 和 $c$：

```python
In [x]: import math
    ...:
    ...: def roots(a, b, c):
    ...:     d = b**2 - 4*a*c
    ...:     r1 = (-b + math.sqrt(d)) / 2 / a
    ...:     r2 = (-b - math.sqrt(d)) / 2 / a
    ...:     return r1, r2
    ...:
In [x]: print(roots(1, 3, -10))
(2.0, -5.0)
```

### 6.2 关键字参数和默认参数

到目前为止，我们在调用函数时使用了*位置参数*：分配给每个函数参数的值由它们给出的顺序决定。因此，`roots(1, 3, -10)` 导致函数 `roots` 被调用，参数为 a=1, b=3 和 c=-10。也可以使用*关键字参数*以任意顺序向函数传递值：

```python
In [x]: roots(b=3, c=-10, a=1)
Out[x]: (2.0, -5.0)
```

位置参数和关键字参数可以在同一个函数调用中使用，但位置参数必须放在前面：

```python
In [x]: roots(1, c=-10, b=3)
Out[x]: (2.0, -5.0)

In [x]: roots(1, b=3, -10)
  File "<ipython-input-10-b31133d01219>", line 1
    roots(1, b=3, -10)
          ^
SyntaxError: positional argument follows keyword argument
```

有时使函数的参数成为可选的是有帮助的；也就是说，如果在调用函数时未提供该参数，函数代码将使用默认值。这可以在函数定义中完成：

```python
In [x]: def Vm_ideal(T=298.15, p=101325):
    ...:     R = 8.31446    # 气体常数，J.K-1.mol-1
    ...:     return R * T / p
    ...:
```

现在，函数 `Vm_ideal` 可以不带参数调用，也可以只提供 T 或 p，或者两者都提供：

```python
In [x]: Vm_ideal()
Out[x]: 0.024465395993091537

In [x]: Vm_ideal(273.15)
Out[x]: 0.02241396248704663

In [x]: Vm_ideal(p=1.e5)
Out[x]: 0.02478956249

In [x]: Vm_ideal(600, 1.e3)
Out[x]: 4.988676000000001
```

有时需要将 `list` 的内容作为参数传递给函数（而不是将 `list` 作为单个对象传递）；“星号语法”可以这样解包序列：

```python
In [x]: state = [298.15, 101325]
In [x]: Vm_ideal(*state)
Out[x]: 0.024465395993091537
```

### 6.3 文档字符串

即使是最基本的函数也应该用*文档字符串*来记录：这是一个放在函数签名之后的字符串字面量，描述函数的功能、返回的值以及接受的参数。如果字符串用三引号（"""...""" 或 '''...'''）编写，则可以包含换行符。

```python
In [x]: def Vm_ideal(T=298.15, p=101325):
    ...:     """返回理想气体的摩尔体积，单位为 m3。
    ...:
    ...:     可以提供温度 T（单位为 K）和压力 p（单位为 Pa）。
    ...:
    ...: """
    ...:
    ...:     R = 8.31446   # 气体常数，J.K-1.mol-1
    ...:     return R * T / p
```

要在交互式 Python 会话（例如 IPython 或 Jupyter notebook）中检查函数的文档字符串，请输入 `help(func)` 或 `func?`：

```python
In [x]: Vm_ideal?
Signature: Vm_ideal(T=298.15, p=101325)
Docstring:
返回理想气体的摩尔体积，单位为 m3。

可以提供温度 T（单位为 K）和压力 p（单位为 Pa）。
File:      ...
Type:      function
```

这也适用于内置函数和导入的函数：

```python
In [x]: math.asin?
Signature: math.asin(x, /)
Docstring:
返回 x 的反正弦（以弧度为单位）。

结果在 -pi/2 和 pi/2 之间。
Type:      builtin_function_or_method
```

### 6.4 作用域

术语*作用域*指的是 Python 程序中变量名的解析方式：即 Python 解释器如何知道它们引用哪个对象。这很重要，因为可以在函数内部和外部使用相同的变量名来引用不同的对象。例如：

```python
In [x]: x, y = 1, 3

In [x]: def add_y(z):
   ...:     x = y + z
   ...:     return x

In [x]: add_y(x)
Out[x]: 4

In [x]: x
Out[x]: 1
```

首先区分三种类型的作用域是有帮助的：局部作用域、全局作用域和内置作用域。¹ 上面的定义 `x, y = 1, 3` 在*全局作用域*中创建了两个变量名：顾名思义，这样的变量可以从代码中的任何地方访问。

函数定义 `add_y` 接受一个参数，该参数绑定到一个名为 `z` 的新变量。函数体可以访问此对象以及对象 `x` 和 `y`。但是，当进行赋值 `x = y + z` 时，更新的不是全局的 `x`；而是创建了一个新的变量名，也称为 `x`，它是该函数的局部变量：在此函数内部对 `x` 的更改不会影响全局的 `x`。因此，函数返回的值是 4，但在函数返回后检查 `x` 的值会得到（未更改的）全局 `x` 的值（1）。

这里发生了很多事情，因此值得更详细地描述一下。在函数 `add_y` 内部，有一个赋值语句 `x = y + z`。Python 中的赋值总是从右到左求值（解释器需要知道

¹ 还有另一种作用域，非局部或封闭作用域，与嵌套函数相关，但我们在此不作描述。

### 6.5 lambda（匿名）函数

有时，定义和使用一个简单函数会很有帮助，但无需将其包裹在 `def` 块中，也不必给它一个名字。在这种情况下，可以使用 `lambda` 函数。定义 `lambda` 函数的语法是：

```
lambda arguments: expression
```

其中 *arguments* 是一个以逗号分隔的参数序列，与常规函数一样，而 *expression* 是一个简单的 Python 表达式（不允许使用循环块或条件语句）。

例如，以下两种写法是等价的：

```
In [x]: def adder(a, b):
   ...:     return a + b
   ...:

In [x]: adder(5, 6)
Out[x]: 11

In [x]: adder = lambda a, b: a + b

In [x]: adder(5, 6)
Out[x]: 11
```

实际上，可以说 `lambda` 函数被过度使用了，通常如果一个 `lambda` 函数像这样被绑定到一个变量名上（因此它肯定不再是匿名的），那么更推荐使用常规的 `def` 函数。然而，在一次性使用的情况下，当函数对象本身被传递给另一个函数时，它们很有用。一个常见的例子是在对元组列表进行排序时。考虑以下包含三个元组的列表，每个元组存储一个元素符号及其质量数：

```
In [x]: masses = [('H', 1), ('Ar', 40), ('C', 12)]
```

使用 `sort` 方法对此列表进行排序，将得到一个按其第一个元素的字母顺序排列的元组列表：

```
In [x]: masses.sort()

In [x]: masses
Out[x]: [('Ar', 40), ('C', 12), ('H', 1)]
```

假设我们想按每个元组的*第二个*元素（质量数）对列表进行排序。`sort` 方法接受一个可选参数 `key`，它期望接收一个函数：该函数被传递给列表中的每个元素，列表根据该函数为每个元素返回的值进行排序。因此，要显式定义一个命名函数：

```
In [x]: def get_mass(e):
    ...:     return e[1]

In [x]: masses.sort(key=get_mass)

In [x]: masses
Out[x]: [('H', 1), ('C', 12), ('Ar', 40)]
```

注意语法：`key` 必须是一个函数：² 它的单个参数是列表中的一个元素（这里称为 `e`，但任何名称都可以）。这个名为 `get_mass` 的函数，其简单任务是返回传递给它的元组中的第二个元素。然而，由于这可能是该函数唯一被使用的地方，因此很容易使用一个匿名的 `lambda` 函数内联完成：

```
In [x]: masses = [('H', 1), ('Ar', 40), ('C', 12)]
In [x]: masses.sort(key=lambda e: e[1])

In [x]: masses
Out[x]: [('H', 1), ('C', 12), ('Ar', 40)]
```

类似地，通过在 `lambda` 函数中使用 `strip()`，可以实现忽略任何前导空格的字符串排序：

```
In [x]: sorted([' alpha', 'beta', '    gamma'])
Out[x]: ['    gamma', ' alpha', 'beta']  # 空格被包含在排序中

In [x]: # 按去除前导空格后的字符串排序。
In [x]: sorted([' alpha', 'beta', '    gamma'], key=lambda s: s.strip())
Out[x]: [' alpha', 'beta', '    gamma']
```

事实上，在这种情况下，我们不需要 `lambda` 函数，因为 `strip` 字符串方法可以直接从 `str` 类型对象获得：

```
In [x]: sorted([' alpha', 'beta', '    gamma'], key=str.strip)
Out[x]: [' alpha', 'beta', '    gamma']
```

² 函数是对象，就像 Python 中的其他一切一样；就像其他对象一样，它们可以被命名、重命名并传递给其他函数。

`lambda` 函数被广泛用于在 pandas DataFrame 中执行小型数据清理任务（参见第 31 章）。

### 6.6 示例

#### E6.1

##### 问题

晶体热容的爱因斯坦模型为

$$C_{V,m} = 3R \left(\frac{\Theta_E}{T}\right)^2 \frac{\exp\left(\frac{\Theta_E}{T}\right)}{\left[\exp\left(\frac{\Theta_E}{T}\right) - 1\right]^2}$$

其中*爱因斯坦温度* $\Theta_E$ 是给定材料的常数。

编写一个 Python 函数，计算在 300 K 时 (a) 钠（$\Theta_E = 192$ K）和 (b) 金刚石（$\Theta_E = 1450$ K）的 $C_{V,m}$。

##### 解答

函数 `CV_Einstein` 接受两个参数：`T`，计算热容的温度；以及 `ThetaE`，材料的特征爱因斯坦温度。

```
import numpy as np

def CV_Einstein(T, ThetaE):
    """Return the Einstein molar heat capacity of a material, C_Vm.

    T is the temperature (K) and ThetaE the Einstein temperature for the
    material being considered. C_Vm is returned in J.K-1.mol-1.

    """

    # Gas constant, J.K-1.mol-1
    R = 8.314462618

    x = ThetaE / T
    f = np.exp(x)
    return 3 * R * f * (x / (f - 1))**2
```

```
T = 300
ThetaE_Na, ThetaE_dia = 192, 1450
CV_Na, CV_dia = CV_Einstein(T, ThetaE_Na), CV_Einstein(T, ThetaE_dia)
print(f'Material    CVm({T} K)')
print('{:7s} {:8.2f} J.K-1.mol-1'.format('Na', CV_Na))
print('{:7s} {:8.2f} J.K-1.mol-1'.format('diamond', CV_dia))
```

| 材料 | CVm(300 K) |
| --- | --- |
| Na | 24.11 J.K-1.mol-1 |
| 金刚石 | 4.71 J.K-1.mol-1 |

#### E6.2

##### 问题

对于以下状态方程，定义 Python 函数，根据气体的体积 $V$、物质的量 $n$ 和温度 $T$ 返回其压力 $p$。
理想气体状态方程：
$$p = \frac{nRT}{V}$$
范德华状态方程：
$$p = \frac{nRT}{V - nb} - \frac{n^2a}{V^2}$$
迪特里希状态方程：
$$p = \frac{nRT \exp\left(-\frac{na}{RTV}\right)}{V - nb}.$$
比较在 $T = 273.15$ K 时，1 mol CO$_2$ 被限制在 20 L 体积中所预测的压力。取范德华参数 $a = 3.640$ L$^2$ bar mol$^{-2}$ 和 $b = 0.04267$ L mol$^{-1}$；以及迪特里希参数 $a = 4.692$ L$^2$ bar mol$^{-2}$ 和 $b = 0.04639$ L mol$^{-1}$。
对 0.01 mol 的量重复计算。

##### 解答

首先，为每个状态方程定义一个 Python 函数。

```
import numpy as np
# Gas constant, J.K-1.mol-1
R = 8.314462618

def p_ideal(n, T, V):
    """Ideal gas equation of state, SI units."""
    return n * R * T / V

def p_vdw(n, T, V, a, b):
    """Van der Waals equation of state, SI units."""
    return n * R * T / (V - n*b) - n**2 * a / V**2

def p_dieterici(n, T, V, a, b):
    """Dieterici equation of state, SI units."""
    return n * R * T * np.exp(-n * a / R / T / V) / (V - n * b)
```

### 6.6 示例

现在，使用适当的状态变量 $n$、$T$ 和 $V$ 以及参数 $a$ 和 $b$ 来调用这些函数。注意将所有量转换为国际单位制（SI）单位。

```python
# 气体的量（摩尔）、温度（开尔文）和体积（立方米）。
n, T, V = 1, 273.15, 20 * 1.e-3

print(f'n = {n} mol, T = {T} K, V = {V} m3')
# 理想气体状态方程。
print(f'Ideal:        p = {p_ideal(n, T, V):.3f} Pa')

# 范德华状态方程（a 的单位为 m6.Pa.mol-2，b 的单位为 m3.mol-1）。
a_vdw, b_vdw = 3.640 / 10, 0.04267 / 1.e3
print(f'Van der Waals: p = {p_vdw(n, T, V, a_vdw, b_vdw):.3f} Pa')

# 迪特里希状态方程（a 的单位为 m6.Pa.mol-2，b 的单位为 m3.mol-1）。
a_diet, b_diet = 4.692 / 10, 0.04639 / 1.e3
print(f'Dieterici:    p = {p_dieterici(n, T, V, a_diet, b_diet):.3f} Pa')
```

```
n = 1 mol, T = 273.15 K, V = 0.02 m3
Ideal:        p = 113554.773 Pa
Van der Waals: p = 112887.560 Pa
Dieterici:    p = 112649.100 Pa
```

现在，对 0.01 摩尔的情况重复计算：

```python
n = 0.01
print(f'n = {n} mol, T = {T} K, V = {V} m3')
print(f'Ideal:        p = {p_ideal(n, T, V):.3f} Pa')
print(f'Van der Waals: p = {p_vdw(n, T, V, a_vdw, b_vdw):.3f} Pa')
print(f'Dieterici:    p = {p_dieterici(n, T, V, a_diet, b_diet):.3f} Pa')
```

```
n = 0.01 mol, T = 273.15 K, V = 0.02 m3
Ideal:        p = 1135.548 Pa
Van der Waals: p = 1135.481 Pa
Dieterici:    p = 1135.457 Pa
```

在较低压力下（通过将更少的气体限制在与之前相同的体积和温度中实现），各状态方程之间的一致性更好。

## 7 数据结构

除了基本数据类型（如 `int`、`float`、`bool`、`str` 等）之外，Python 还提供了丰富的复合数据类型：用于将对象组合在一起的类型。第 4 章介绍的 `list` 可能是其中最简单的例子。本章将更详细地描述 `lists`，以及其他一些用于存储对象的有用数据结构，以及可变对象与不可变对象之间的重要区别。

### 7.1 列表

Python `lists` 的基本用法——创建、索引、切片、追加和扩展——已在第 4 章中描述。`list` 是一个有序的、可变的、包含任意类型对象的序列。它之所以有序，是因为其元素可以通过唯一的整数索引来引用，并且可以使用内置函数 `len` 获取其长度：

```python
In [x]: # 一个列表，其元素索引为 lst[0], lst[1], lst[2], lst[3]。
In [x]: lst = ['A', 2.0, 'C', 9]

In [x]: lst[2]  # 列表的第三个元素
Out[x]: 'C'

In [x]: len(lst)
Out[x]: 4
```

`lists` 是可变的，这意味着它们可以就地修改（不像字符串）：

```python
In [x]: lst[2] = -1

In [x]: lst
Out[x]: ['A', 2.0, -1, 9]
```

这是可以的：`lst[2]` 原本是对字符串对象 'C' 的引用，我们只是将其重新赋值给了新对象，即整数 -1。然而，字符串本身是不可变的：

```python
In [x]: my_str = "hello"

In [x]: my_str
Out[x]: 'hello'

In [x]: my_str[1] = "a"
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Input In [x], in <module>
----> 1 my_str[1] = "a"

TypeError: 'str' object does not support item assignment
```

在这种情况下，唯一的解决方案是定义一个全新的 `str` 对象，例如：

```python
In [x]: my_str = my_str[0] + "a" + my_str[2:]

In [x]: my_str
Out[x]: 'hallo'
```

不可变对象可能看起来不够灵活，但它们具有速度和安全性方面的优势，并且可以在不同的函数和其他对象之间传递，而无需担心它们将来会发生变化而需要复制。

可变对象在创建后可以更改这一事实，当同一个对象被赋值给多个变量名时，会产生一个重要后果。一个例子可以说明这一点：

```python
In [x]: lst1 = ['a', 'b', 'c']
In [x]: lst2 = lst1

In [x]: lst1.append('d')    # 追加到 lst1

In [x]: lst1
Out[x]: ['a', 'b', 'c', 'd']  # 如预期

In [x]: lst2
Out[x]: ['a', 'b', 'c', 'd']  # lst2 也改变了！
```

这里发生了什么？要理解这一点，最好将变量名（如 `lst1`）视为附加在底层 `list` 对象上的标签：它不是对象本身。在上面的代码中，`list` 对象 `['a', 'b', 'c']` 在内存中的某处创建，变量名 `lst1` 被赋值为引用该对象。然后赋值 `lst2 = lst1` 将名称 `lst2` 指向同一个对象：也就是说，`lst1` 和 `lst2` 是对同一个 `list` 的引用：使用任一名称访问列表都会对其进行修改。

不可变对象（如字符串和数字）当然也可以被赋予多个变量名，但由于它们根本无法更改，因此不会出现令人惊讶的行为。当然，任何给定的变量名都可以被赋予一个新对象——考虑以下情况：

```python
In [x]: n = 1

In [x]: m = n

In [x]: m = m + 1

In [x]: n
Out[x]: 1

In [x]: m
Out[x]: 2
```

在所有这些操作中，n 始终是对不可变对象 1 的引用。m 也被赋值给这个对象，但赋值 `m = m + 1` 创建了一个新对象 2，并将名称 m 重新赋值给它（它没有改变 n 所指向的 1）。Python 有一个内置方法 `id()` 来跟踪这一点：通常，此方法返回对象在计算机内存中的地址：

```python
In [x]: n = 1

In [x]: id(n)
Out[x]: 4400245040

In [x]: m = n

In [x]: id(m)
Out[x]: 4400245040        # 同一个对象，相同的 id

In [x]: m = m + 1

In [x]: id(m)              # 现在 m 是一个具有不同 id 的新 int 对象
Out[x]: 4400245072

In [x]: id(n)              # n 没有改变
Out[x]: 4400245040
```

如果你确实想要一个列表的独立副本，请调用其 `copy()` 方法：

```python
In [x]: lst1 = ['a', 'b', 'c']

In [x]: lst2 = lst1.copy()    # 或者，取一个完整的切片：lst1[:]

In [x]: lst1.append('d')

In [x]: lst1
Out[x]: ['a', 'b', 'c', 'd']

In [x]: lst2                  # lst2 没有改变 ...
Out[x]: ['a', 'b', 'c']

In [x]: id(lst1), id(lst2)    # ... 因为它是一个与 lst1 不同的对象
Out[x]: (4456958976, 4445977280)
```

要获取列表中某个元素的索引，请调用其 `index` 方法：

```python
In [x]: lst2.index('c')
Out[x]: 2
```

列表可以使用 `sort` 方法进行就地排序（该方法不返回任何内容）：

```python
In [x]: masses = [44, 28, 16, 32, 4]

In [x]: masses.sort()

In [x]: masses
Out[x]: [4, 16, 28, 32, 44]
```

或者，内置函数 `sorted` 返回一个新的列表对象，而原始列表保持不变：

```python
In [x]: masses = [44, 28, 16, 32, 4]

In [x]: sorted(masses)            # 返回一个新的、有序的列表
Out[x]: [4, 16, 28, 32, 44]

In [x]: masses                    # 未改变
Out[x]: [44, 28, 16, 32, 4]
```

如果列表的元素无法按其值进行合理排序，Python 会拒绝对其进行排序：

```python
In [x]: lst1 = [1, 0, "a"]

In [x]: lst1.sort()
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Input In [x], in <module>
----> 1 lst1.sort()

TypeError: '<' not supported between instances of 'str' and 'int'
```

由于没有合理的方法来比较字符串和整数对象的值，Python 会引发 `TypeError` 异常。

### 7.2 元组

元组是一个不可变的有序对象序列。与列表类似，它们可以包含不同类型的对象。元组通过在括号内提供元素序列或向 `tuple` 构造函数传递一个合适的（即可迭代的）对象来定义：

```python
In [x]: tpl1 = (0, 'a', 2.3)

In [x]: tpl1
Out[x]: (0, 'a', 2.3)

In [x]: tpl2 = tuple('abcdef')

In [x]: tpl2
Out[x]: ('a', 'b', 'c', 'd', 'e', 'f')
```

事实上，在许多情况下，括号不是必需的，一个逗号分隔的序列即可：

```python
In [x]: tpl1 = 0, 'a', 2.3

In [x]: tpl1
Out[x]: (0, 'a', 2.3)
```

要创建一个包含单个元素的元组，需要一个尾随逗号：

```python
In [x]: a = (3)        # 整数 3

In [x]: a
Out[x]: 3

In [x]: a = (3,)        # 一个长度为 1 的元组（一个“单元素元组”）

In [x]: a
Out[x]: (3,)
```

作为一种不可变的数据结构，不允许对元组进行赋值，也不支持追加和删除元素：

```python
In [x]: tpl2[0] = "z"
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Input In [x], in <module>
----> 1 tpl2[0] = "z"

TypeError: 'tuple' object does not support item assignment
```

### 7.3 集合

Python 集合是一个可变的、无序的对象集合，其中没有重复的元素：

### 7.3 集合

```python
In [x]: s = set([1, 1, 'a', 'b', 1, 2, 'a', 1.0])

In [x]:
Out[x]: {1, 2, 'a', 'b'}
```

请注意，尽管 `1` 和 `1.0` 是不同类型的对象（一个是整数，一个是浮点数），但它们被视为重复元素，因为它们的值相等。一个非空集合也可以通过在花括号内提供元素来定义：

```python
In [x]: s = {1, 1, 'a', 'b', 1, 2, 'a', 1.0}
```

（但是 `s = {}` 定义的是一个字典（见下文），而不是空集合）。
由于集合没有固有的顺序，因此不能通过索引来访问：

```python
In [x]: s[0]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Input In [x], in <module>
----> 1 s[0]

TypeError: 'set' object is not subscriptable
```

由于集合是可变对象，它提供了添加和删除元素的方法：

```python
In [x]: s.add(3)              # 添加单个元素

In [x]: s
Out[x]: {1, 2, 3, 'a', 'b'}

In [x]: s.update([2, 3, 4])   # 从一个集合中添加多个元素

In [x]: s
Out[x]: {1, 2, 3, 4, 'a', 'b'}

In [x]: s.remove(4)

In [x]: s                     # 删除一个特定元素
Out[x]: {1, 2, 3, 'a', 'b'}

In [x]: s.pop()               # 删除并返回一个任意元素
Out[x]: 1

In [x]: s
Out[x]: {2, 3, 'a', 'b'}
```

集合支持以下运算符：`-`：差集，`^`：对称差集，`&`：交集，`|`：并集：

```python
In [x]: s1 = {"A", "B", "C", "D"}

In [x]: s2 = {"C", "D", "X", "Y", "Z"}

In [x]: s1 - s2      # 在 s1 中但不在 s2 中的元素
Out[x]: {'A', 'B'}

In [x]: s2 - s1      # 在 s2 中但不在 s1 中的元素
Out[x]: {'X', 'Y', 'Z'}

In [x]: s1 ^ s2      # 对称差集：不在两个集合交集中的元素
Out[x]: {'A', 'B', 'X', 'Y', 'Z'}

In [x]: s1 & s2      # 交集：两个集合共有的元素
Out[x]: {'C', 'D'}

In [x]: s1 | s2      # 并集：两个集合中所有不重复的元素
Out[x]: {'A', 'B', 'C', 'D', 'X', 'Y', 'Z'}
```

### 7.4 字典

Python 字典是一种*关联数组*：它将*键*对象映射到*值*对象。每个值都与一个唯一的键（必须是不可变对象）相关联，而不是通过整数索引。定义字典最简单的方式是在花括号内提供以逗号分隔的键值对序列：

```python
In [x]: densities = {'Fe': 7.9, 'Al': 2.73, 'Pt': 21.4}    # 单位：g/cm3

In [x]: densities['Pt']
Out[x]: 21.4
```

尝试使用字典中不存在的键来检索值会引发 **KeyError** 异常：

```python
In [x]: densities["Ni"]
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
Input In [x], in <module>
----> 1 densities["Ni"]

KeyError: 'Ni'
```

`get` 方法允许在提供的键不在字典中时提供一个默认值：

```python
In [x]: print(densities.get("Ni"))    # 如果 Ni 不在 densities.keys() 中，则返回 None
None

In [x]: print(densities.get("Ni", "No data available"))
'No data available'
```

字典是可变的，因此可以更改现有值并插入额外的键值对：

```python
In [x]: densities['Fe'] = 7.85
In [x]: densities['Cu'] = 8.94
In [x]: densities.update({'Hg': 13.6, 'Au': 19.3})

In [x]: densities
Out[x]: {'Fe': 7.85, 'Al': 2.73, 'Pt': 21.4, 'Cu': 8.94, 'Hg': 13.6, 'Au': 19.3}
```

遍历字典会按其插入顺序返回其*键*：

```python
In [x]: for element in densities:
   ...:     print(element)
Fe
Al
Pt
Cu
Hg
Au
```

（也可以更明确地从 `densities.keys()` 获取字典的键。）
要仅访问值，请使用 `densities.values()`：

```python
In [x]: for density in densities.values():
   ...:     print(density)
7.85
2.73
21.4
8.94
13.6
19.3
```

然而，通常我们希望同时遍历键和值；这些可以通过 `densities.items()` 提供：

```python
In [x]: for element, density in densities.items():
   ...:     print(element, density)
Fe 7.85
Al 2.73
Pt 21.4
Cu 8.94
Hg 13.6
Au 19.3
```

最后，请注意，可以使用一对花括号创建一个空字典：

```python
In [x]: my_dict = {}
```

（这不是一个空集合！）

### 7.5 示例

#### E7.1

##### 字典作为简单数据库

字典的一个应用是作为简单的数据库：值可以与键关联存储，而不是分配给单个变量名。这更容易维护，并且其优点在于键可以是任意字符串（或其他不可变数据类型），而变量名则受 Python 语言语法的限制（参见第 2.3 节）。

例如，要存储元素 C、Si 和 Ge 的一些属性，可以按以下方式构建一个嵌套字典：

```python
element_properties = {
    'C': {'mass /u': 12.0, 'Tm /K': 3823, 'Tb /K': 5100,
          'rho /g.cm-3': 3.51, 'IE /eV': 11.26, 'atomic radius /pm': 77.2},
    'Si': {'mass /u': 28.1, 'Tm /K': 1683, 'Tb /K': 2628,
           'rho /g.cm-3': 2.33, 'IE /eV': 8.15, 'atomic radius /pm': 117},
    'Ge': {'mass /u': 72.6, 'Tm /K': 1211, 'Tb /K': 3103,
           'rho /g.cm-3': 5.32, 'IE /eV': 7.90, 'atomic radius /pm': 122.5}
}
```

```python
element_properties['C']
```

```
{'mass /u': 12.0,
 'Tm /K': 3823,
 'Tb /K': 5100,
 'rho /g.cm-3': 3.51,
 'IE /eV': 11.26,
 'atomic radius /pm': 77.2}
```

```python
IE = element_properties['Ge']['IE /eV']
print(f'The ionization energy of Ge is {IE} eV.')
```

```
The ionization energy of Ge is 7.9 eV.
```

```python
print('Densities of Group IV elements (g.cm-3)')
for symbol, properties in element_properties.items():
    density = properties['rho /g.cm-3']
    print(f'{symbol:>2s}: {density:5.2f}')
```

```
Densities of Group IV elements (g.cm-3)
C: 3.51
Si: 2.33
Ge: 5.32
```

作为可变数据结构，字典可以被更新。例如，为每个元素添加一个对应于摄氏度熔点的条目：

```python
for symbol, properties in element_properties.items():
    Tm_K = properties['Tm /K']
    element_properties[symbol]['Tm /degC'] = Tm_K - 273
```

```python
print(f"Melting point of silicon: {element_properties['Si']['Tm /degC']} degC")
```

```
Melting point of silicon: 1410 degC
```

两个字典可以使用 `|` 运算符合并（自 Python 3.9 起）：

```python
more_element_properties = {
    'Sn': {'mass /u': 118.7, 'Tm /K': 505, 'Tb /K': 2543,
            'rho /g.cm-3': 7.29, 'IE /eV': 7.34, 'atomic radius /pm': 140.5},
    'Pb': {'mass /u': 207.2, 'Tm /K': 601, 'Tb /K': 2013,
            'rho /g.cm-3': 11.3, 'IE /eV': 7.42, 'atomic radius /pm': 175}
}

# 将元素 Sn 和 Pb 的属性添加到字典中。
element_properties = element_properties | more_element_properties
```

```python
print(element_properties.keys())
```

```
dict_keys(['C', 'Si', 'Ge', 'Sn', 'Pb'])
```

请注意，在实践中，这类数据最好存储在 pandas DataFrame 中（参见第 31 章）。

#### E7.2

##### 问题

编写一个函数，将形如 'CH3CH2Cl' 的化学式解析为一个列表，列表中包含它所包含的元素符号，顺序与它们在化学式中出现的顺序一致（即，在此例中，列表为 ['C', 'H', 'C', 'H', 'Cl']）。使用 Python 内置的集合来确定唯一的元素符号（此处为 {'C', 'H', 'Cl'}），然后将该化学式分类为烃（仅含碳和氢）或非烃。

## 7 数据结构

##### 解答

以下函数确定公式字符串中的元素符号，并将它们作为列表返回。

```python
def get_element_symbols(formula):
    """Return all the element symbols in the string formula."""

    n = len(formula)
    i = 0
    symbols = []
    # 遍历字符串，注意大写字母，它们表示一个元素符号的开始。
    while i < n:
        if formula[i].isupper():
            # 一个新的元素符号
            symbols.append(formula[i])
        elif formula[i].islower():
            # 如果我们遇到一个小写字母，它是元素符号的第二个字符。
            symbols[-1] += formula[i]
        i += 1
    return symbols
```

```python
# 测试该函数。
formula = 'CH3CH2Cl'
symbols = get_element_symbols(formula)
print(formula, ':', symbols)
```

```
CH3CH2Cl : ['C', 'H', 'C', 'H', 'Cl']
```

要确定唯一的元素符号，可以从列表创建一个集合：

```python
set(symbols)
```

```
{'C', 'Cl', 'H'}
```

```python
# 另一个测试。
formula = 'CH3CBr2CO2H'
symbols = get_element_symbols(formula)
print(formula, ':', symbols)
print('Unique symbols:', set(symbols))
```

```
CH3CBr2CO2H : ['C', 'H', 'C', 'Br', 'C', 'O', 'H']
Unique symbols: {'C', 'O', 'Br', 'H'}
```

通过这种方法，我们可以定义一个函数来判断一个化学式是否代表烃：

def is_hydrocarbon(formula):
    symbol_set = set(get_element_symbols(formula))
    hydrocarbon_set = {'C', 'H'}
    return hydrocarbon_set == symbol_set

is_hydrocarbon('CH3CH2Cl')
False

is_hydrocarbon('CH3CH3')
True

### 7.6 练习

**P7.1** 第一过渡系金属元素的晶体结构如下所示。部分元素在不同温度和压力条件下具有不同的晶体结构。请使用Python集合对它们进行分组，并确定哪些金属(a)仅存在于面心立方(fcc)、体心立方(bcc)或六方密堆积(hcp)结构中；(b)存在于其中两种结构中；(c)不形成hcp结构。

是否存在同时存在于所有三种结构中的金属？

- fcc: Cu, Co, Fe, Mn, Ni, Sc
- bcc: Cr, Fe, Mn, Ti, V
- hcp: Co, Ni, Sc, Ti, Zn

**P7.2** 扩展示例E7.2的代码，以推导任意化学式的化学计量式。例如：

```
formula = 'CClH2CBr2COH'
print(get_stoichiometry(formula))
print(get_stoichiometric_formula(formula))
```

```
{'C': 3, 'Cl': 1, 'H': 3, 'Br': 2, 'O': 1}
C3ClH3Br2O
```

## 8 文件输入/输出

通常需要将数据读入Python程序，或将程序产生的数据写入文件。Python代码可以通过文件对象与外部数据文件进行交互，该对象通过内置函数`open`创建。

### 8.1 写入文件

要创建用于写入的文件对象，请向`open`函数提供文件名，并将模式设置为`'w'`。这里，我们将变量`f`赋值给返回的文件对象：

```
In [x]: f = open('output_file.txt', 'w')
```

原本会输出到屏幕的`print`输出，可以通过指定`file=f`重定向到这个打开的文件对象：

```
In [x]: print('a line of data', file=f)
```

在任意数量的输出之后，通过调用文件对象的`close`函数来关闭它：

```
In [x]: f.close()
```

如果你检查文本文件`output_file.txt`，应该会发现它包含一行内容：`a line of data`。
实际上，最好使用稍有不同的语法来进行文件的输入和输出：

```
In [x]: with open('output_file.txt', 'w') as f:
    ...:     print('a line of data', file=f)
    ...:     print('a second line of data', file=f)
    ...:
```

`with`关键字创建了一个*上下文*，文件对象`f`可以在其中使用。这个上下文确保在执行完其缩进的代码块后文件被关闭（无需调用`f.close()`），并优雅地处理文件写入过程中可能发生的任何错误，以最小化数据丢失的风险。

要仅将字符串的精确内容写入文件（不添加额外的换行符等），请调用`f.write`：

```
In [x]: with open("data.txt", "w") as f:
   ...:     f.write("text1")
   ...:     f.write("text2")
```

这将生成一个内容为`text1text2`的文本文件（没有换行符或空格）。

### 8.2 读取文件

要读取文本数据文件，请以`'r'`作为模式打开它。这是`open`函数的默认模式，因此无需显式指定。

有几种`file`对象方法可用于从打开的文件中读取：`f.read()`（读取整个文件）、`f.readline()`（从文件中读取单行）或`f.readlines()`（将所有行读入字符串列表）。

```
In [x]: with open('output_file.txt') as f:
   ...:     data = f.read()
   ...:

In [x]: data
Out[x]: 'a line of data\na second line of data\n'
```

注意转义的换行符`\n`。要在文本编辑器中查看`data`字符串的显示效果，请打印它：

```
In [x]: print(data)
a line of data
a second line of data
```

或者：

```
In [x]: with open('output_file.txt') as f:
   ...:     data = f.readlines()
   ...:

In [x]: data
Out[x]: ['a line of data\n', 'a second line of data\n']
```

这里，`data`是一个Python列表，包含文件中的两行（包括它们的换行符）。

8 文件输入/输出

78

表8.1 Python文件打开模式

| 字符 | 描述 |
| :--- | :--- |
| 'r' | 以读取模式打开（默认） |
| 'w' | 以写入模式打开，如果文件存在则覆盖 |
| 'x' | 以写入模式打开，如果文件已存在则失败 |
| 'a' | 以写入模式打开，如果文件存在则追加 |
| 't' | 读写文本数据（默认） |
| 'b' | 读写二进制数据 |
| '+' | 以更新模式打开（读写） |

Python也可以通过向模式参数传递额外的标志来读写二进制文件，以及追加到现有文件（见表8.1）。例如，`open('file.dat', 'xb')`打开一个名为`'file.dat'`的文件以写入二进制数据，但如果文件已存在则会失败。

### 8.3 字符编码

计算机将字符串中人类可读的字符表示为数字；将每个数字（码点）与特定字符相关联的映射称为字符编码。许多早期计算机使用ASCII（美国信息交换标准代码）编码，它将一组95个字符中的每一个表示为32到126之间的数字（例如，65 = “A”）。

不幸的是，直到最近，对于表示数百种不同人类语言中使用的众多字符所需的扩展编码，还没有广泛认可的标准；不同的操作系统和平台使用不同的编码。如果你曾经看到文本显示为“cafÃ©”或“cafÃ©”而不是“café”，原因很可能是字符串的假定编码与作者实际使用的编码不匹配。

Python在读写文本文件时使用的编码取决于平台，在同一平台上写入和读取的文件应该能无损往返。然而，如果文件来自其他地方，在打开文件时可能需要显式指定编码；这可以通过`encoding`参数完成。由于当今使用最广泛的字符编码是UTF-8，这是一个很好的起点：

```
In [x]: with open("data.txt", encoding="utf8") as f:
   ...:     print(f.read())
```

例外情况（当然是）微软Windows，它倾向于使用cp1252编码。字符编码之间存在一些重叠（例如，UTF8编码的前95个可打印字符与ASCII字符集中的相同），但如果读取文件因某种原因失败或产生无意义的结果，则需要推断（或猜测）编码方式。¹

### 8.4 示例

#### E8.1

##### 问题

编写一个文本文件`atomic_numbers.txt`，列出周期表中前十个元素的符号及其原子序数Z。

##### 解答

首先创建一个有序的元素符号列表。每个元素的原子序数因此是其在此列表中的索引加一（因为索引从零开始）。

```
elements = 'H He Be Li B C N O F Ne'
elements = elements.split()
elements
```

```
['H', 'He', 'Be', 'Li', 'B', 'C', 'N', 'O', 'F', 'Ne']
```

要写入文本文件，请以“写入”模式（`'w'`）创建一个文件对象`fo`，并遍历`elements`列表。我们可以使用`enumerate`来获取每次迭代的索引和元素符号：

```
with open('atomic_numbers.txt', 'w') as fo:
    for i, symbol in enumerate(elements):
        print(f'{i+1:2d} {symbol}', file=fo)
```

要读取文本文件，我们可以创建另一个文件对象，这次以“读取”模式（`'r'`）打开，并将其所有行读入字符串列表：

```
with open('atomic_numbers.txt', 'r') as fi:
    lines = fi.readlines()
lines
```

```
[' 1 H\n',
 ' 2 He\n',
 ' 3 Be\n',
 ' 4 Li\n',
 ' 5 B\n',
 ' 6 C\n',
 ' 7 N\n',
 ' 8 O\n',
 ' 9 F\n',
'10 Ne\n']
```

每行末尾都包含换行符`'\n'`。为了使输出更整洁，我们可以遍历此列表并单独解析其字段。每行有两个字段，由空白分隔：

```
with open('atomic_numbers.txt', 'r') as fi:
    for line in fi.readlines():
        fields = line.split()
        Z = int(fields[0])
        symbol = fields[1]
        print(f'Z({symbol:2s}) = {Z:2d}')
```

```
Z(H ) =  1
Z(He) =  2
Z(Be) =  3
Z(Li) =  4
Z(B ) =  5
Z(C ) =  6
Z(N ) =  7
Z(O ) =  8
Z(F ) =  9
Z(Ne) = 10
```

### 8.5 练习

**P8.1** 文件`thermo-data.csv`可在[https://scipython.com/chem/xfa/](https://scipython.com/chem/xfa/)获取，包含几种化合物在标准压力（$p = 1$ bar）和$T = 298$ K下的热力学数据，格式如下：

| 化学式 | DfHm /kJ.mol-1 | Sm /J.K-1.mol-1 |
| :--- | :--- | :--- |
| H20(g) | -241.83 | 188.84 |
| CO2(g) | -393.52 | 213.79 |
| LiOH(s) | -484.93 | 42.81 |
| Li2CO3(s) | -1216.04 | 90.31 |

将这些数据读入合适的字典，分别存储标准摩尔生成焓和摩尔熵，并使用它们计算以下反应的平衡常数，该反应是某些航天器乘员舱二氧化碳去除系统的基础。

$2\text{LiOH(s)} + \text{CO}_2\text{(g)} \rightarrow \text{Li}_2\text{CO}_3\text{(s)} + \text{H}_2\text{O(g)}$

¹ 可用编码列表及更多相关信息可在Python文档中找到：https://docs.python.org/3/library/codecs.html#standard-encodings。

**P8.2** 文本文件 `vap-data.txt`（可从 https://scipython.com/chem/xfb/ 下载）包含一些液体的沸点 $T_b$ 和汽化焓 $\Delta_{vap}H$ 数据：

| 化合物 | Tb /K | DvapH /kJ.mol-1 |
|---|---|---|
| CH3Cl | 247 | 21.5 |
| CH2CHCHCH2 | 268.6 | 22.47 |
| C2H5OH | 351.39 | 38.7 |
| H2O | 373.15 | 40.7 |
| CH4 | 111.7 | 8.17 |
| HCO2H | 373.9 | 22.69 |
| CH3OH | 337.8 | 35.21 |
| C8H18 | 398.7 | 34.41 |
| C6H5CH3 | 383.8 | 33.18 |

读取这些数据并计算每种物质的汽化熵 $\Delta_{vap}S$。评论任何偏离 *特鲁顿规则*（即对于许多液体，$\Delta_{vap}S \approx 85 \text{ J K}^{-1} \text{ mol}^{-1}$）的情况。将这些数据写入另一个文本文件，包括一列汽化熵。

## 9 NumPy 基础

### 9.1 创建 NumPy 数组

Python 的列表是项目的序列，可以进行索引、迭代、追加等操作：

```
In [x]: lst = [1, 'a', 'pi', -0.25]

In [x]: lst[2]
Out[x]: 'pi'

In [x]: lst.append(99.)

In [x]: for item in lst:
   ...:     print(item)
   ...:
1
a
pi
-0.25
99.0
```

列表便于存储相对少量的异构数据，但不太适合更大规模的数值计算：创建和迭代 Python 列表可能既慢又繁琐。例如，假设我们想计算函数 $y = \sin(x)$，其中 $x$ 是 0 到 $2\pi$（含）之间的 10 个均匀分布的值：

```
In [x]: import math
In [x]: xvals, yvals = [], []
In [x]: n = 10
In [x]: x = 0
In [x]: dx = 2 * math.pi / (n - 1)
In [x]: for i in range(n):
   ...:     x = i * dx
   ...:     xvals.append(x)
   ...:     yvals.append(math.sin(x))
```

```
...:
In [x]: xvals
Out[x]:
([0.0,
 0.6981317007977318,
 1.3962634015954636,
 2.0943951023931953,
 2.792526803190927,
 3.490658503988659,
 4.1887902047863905,
 4.886921905584122,
 5.585053606381854,
 6.283185307179586])

In [x]: yvals
Out[x]:
[0.0,
 0.6427876096865393,
 0.984807753012208,
 0.8660254037844388,
 0.3420201433256689,
 -0.34202014332566866,
 -0.8660254037844384,
 -0.9848077530122081,
 -0.6427876096865396,
 -2.4492935982947064e-16])
```

这工作量很大：我们必须计算 $x$ 值之间的间距，
$$\Delta x = \frac{2\pi}{n-1}$$
对于 $n$ 个点，并使用计数器 $i$（范围从 $0$ 到 $n-1$）缓慢迭代，以使用 `append` 构建列表 `xvals` 和 `yvals`。

NumPy 提供了一种无需显式循环即可实现相同功能的高效方法：

```
In [x]: import numpy as np
In [x]: x = np.linspace(0, 2*np.pi, 10)

In [x]: y = np.sin(x)

In [x]: x
Out[x]:
array([0.        , 0.6981317 , 1.3962634 , 2.0943951 , 2.7925268 ,
       3.4906585 , 4.1887902 , 4.88692191, 5.58505361, 6.28318531])

In [x]: y
Out[x]:
array([ 0.00000000e+00,  6.42787610e-01,  9.84807753e-01,  8.66025404e-01,
        3.42020143e-01, -3.42020143e-01, -8.66025404e-01, -9.84807753e-01,
       -6.42787610e-01, -2.44929360e-16])
```

NumPy 函数 `linspace` 的作用有点像内置函数 `range`，但它返回一个新对象，一个 NumPy `array`，其中包含指定数量的、在某个起点和终点之间均匀分布的值。默认情况下，这个终点值包含在序列中，这与 `range` 不同。其最基本的调用签名是：

`np.linspace(start, stop, num)`

例如：

```
In [x]: arr = np.linspace(1, 3, 5)

In [x]: arr
Out[x]: array([1. , 1.5, 2. , 2.5, 3. ])
```

当 NumPy 函数与数组一起使用时，该函数会自动应用于数组中的每个元素，无需显式循环。常规算术运算也是如此：

```
In [x]: arr * 2
Out[x]: array([2., 3., 4., 5., 6.])

In [x]: 1 / arr
Out[x]: array([1.        , 0.66666667, 0.5       , 0.4       , 0.33333333])

In [x]: np.log(arr)
Out[x]: array([0.        , 0.40546511, 0.69314718, 0.91629073, 1.09861229])
```

NumPy 数组的这个特性称为 *向量化*，并且由于执行计算的代码是 NumPy 库中预编译的 C 代码，因此它比在 Python 中使用例如 `for` 循环实现相同的循环要快得多。

数组也可以直接创建：

```
In [x]: b = np.array([0, -1.5, 2])

In [x]: b
Out[x]: array([ 0. , -1.5,  2. ])
```

但请注意，它们只有一种数据类型（我们将主要关注整数数组或浮点数数组）。矩阵（数学意义上的）最方便地用二维数组表示，可以从列表的列表创建：

```
In [x]: A = np.array( [[1, 2, 0], [1, 3, 4], [-2, 0.5, 1]] )

In [x]: A
Out[x]:
array([[ 1. ,  2. ,  0. ],
       [ 1. ,  3. ,  4. ],
       [-2. ,  0.5,  1. ]])
```

还有一些其他有用的数组创建方法：`np.ones` 创建一个给定形状、填充值为 1 的数组，`np.zeros` 则创建填充值为 0 的数组：

```
In [x]: X = np.zeros((2,3))     # 两行，三列

In [x]: X
Out[x]:
array([[0., 0., 0.],
       [0., 0., 0.]])

In [x]: Y = np.ones((3,2))      # 三行，两列

In [x]: Y
Out[x]:
array([[1., 1.],
       [1., 1.],
       [1., 1.]])

In [x]: Z = 4 * np.ones((2,2))

In [x]: Z
Out[x]:
array([[4., 4.],
       [4., 4.]])
```

如前所述，NumPy 数组具有单一数据类型（dtype），在目前考虑的数组中是双精度浮点数（64 位，与常规 Python `float` 相同）：

```
In [x]: Z.dtype
Out[x]: dtype('float64')
```

如果您想要不同的 dtype，可以在创建数组时设置：

```
In [x]: Z = 4 * np.ones((2,2), dtype=int)
In [x]: Z
Out[x]:
array([[4, 4],
       [4, 4]])

In [x]: Z.dtype
Out[x]: dtype('int64')
```

请注意，与可以容纳任意大小整数（只要它适合计算机内存）的 Python `int` 类型不同，默认情况下 NumPy 使用 64 位表示有符号整数（范围从 -9223372036854775808 到 +9223372036854775807）。如果计算超出此限制，不会发出警告或错误：

```
In [x]: arr = np.array([9223372036854775807])

In [x]: arr
Out[x]: array([9223372036854775807])
```

```
In [x]: arr + 1
Out[x]: array([-9223372036854775808])
```

由于整数的存储方式，加一无意中设置了表示负数的标志。

`np.empty` 创建一个指定形状的 NumPy 数组，但不为内容分配任何特定值：它们被初始化为创建时内存中恰好存在的值（当解释为数字时，可能是垃圾值）：

```
In [x]: E = np.empty((4, 2))

In [x]: E
Out[x]:
array([[1.49166815e-154, 1.49166815e-154],
       [6.37344683e-322, 0.00000000e+000],
       [0.00000000e+000, 0.00000000e+000],
       [0.00000000e+000, 0.00000000e+000]])
```

最后，方法 `np.arange` 比 `np.linspace` 更接近内置函数 `range`：给定 `start`、`stop` 和 `step` 的值，它返回从区间 [start, stop) 中以 `step` 为间隔均匀分布的值：即包含 `start` 但不包含 `stop`：

```
In [x]: x = np.arange(1, 10, 2)

In [x]: x
Out[x]: array([1, 3, 5, 7, 9])

In [x]: y = np.arange(0, 2, 0.2)

In [x]: y
Out[x]: array([0. , 0.2, 0.4, 0.6, 0.8, 1. , 1.2, 1.4, 1.6, 1.8])
```

可以使用 `reshape` 方便地重塑数组：

```
In [x]: z = y.reshape((5, 2))

In [x]: z

Out[x]:
array([[0. , 0.2],
       [0.4, 0.6],
       [0.8, 1. ],
       [1.2, 1.4],
       [1.6, 1.8]])
```

重要的是要理解 `reshape` 返回的是原始数组的所谓 *视图*：这里的 `z` 并不包含 `y` 中数据的独立副本。因此，更改 `z` 中的值也会影响 `y`：它们只是解释内存中相同底层数据的不同方式。例如：

```
In [x]: y[0] = 99

In [x]: y
Out[x]: array([99. ,  0.2,  0.4,  0.6,  0.8,  1. ,  1.2,  1.4,  1.6,  1.8])

In [x]: z    # z 也改变了（它是与 y 相同数据的视图）
Out[x]:
array([[99. ,  0.2],
       [ 0.4,  0.6],
       [ 0.8,  1. ],
       [ 1.2,  1.4],
       [ 1.6,  1.8]])
```

如果不需要中间对象，通常会将多个数组方法串联起来：

```
In [x]: np.arange(0, 24).reshape(2,3,4)    # 创建一个 2 x 3 x 4 的数组
Out[x]:
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7],
        [ 8,  9, 10, 11]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

### 9.2 NumPy 数组的索引和切片

对于一维数组，NumPy 数组的索引与其他序列相同：

```
In [x]: b[1]
Out[x]: -1.5
```

然而，嵌套列表必须使用方括号序列进行索引：

```
In [x]: lst = [[1, 2, 0], [1, 3, 4], [-2, 0.5, 1]]

In [x]: lst[1][2]
Out[x]: 4
```

索引多维 NumPy 数组的首选方式是使用逗号分隔的值：

```
In [x]: A = np.array(lst)
In [x]: A
Out[x]:
```

array([[ 1. ,  2. ,  0. ],
       [ 1. ,  3. ,  4. ],
       [-2. ,  0.5,  1. ]])

In [x]: A[1, 2]
Out[x]: 4.0

（注意，NumPy 也将原始的整数 4 转换成了浮点数：初始化语句中 0.5 的存在迫使整个数组变成了浮点数值类型：NumPy 数组始终只有一种数据类型。）

对 NumPy 数组进行切片操作的方式也类似：

In [x]: A[:2]           # 前两行和所有列
array([[1., 2., 0.],
       [1., 3., 4.]])

In [x]: A[:, :2]        # 所有行和前两列
Out[x]:
array([[ 1. ,  2. ],
       [ 1. ,  3. ],
       [-2. ,  0.5]])

In [x]: A[1, 1:]        # 第二行中第一个元素之后的所有元素
Out[x]: array([3., 4.])

In [x]: A[:-1, :-1]     # 除最后一行和最后一列之外的所有元素
Out[x]:
array([[1., 2.],
       [1., 3.]])

出于效率考虑，NumPy 数组的切片是原始数组的一个视图。因此，如果将切片赋值给一个变量，修改其中一个会同时改变另一个：

In [x]: A
Out[x]:
array([[ 1. ,  2. ,  0. ],
       [ 1. ,  3. ,  4. ],
       [-2. ,  0.5,  1. ]])

In [x]: b = A[:, 1]     # A 的第二列

In [x]: b
Out[x]: array([2. , 3. , 0.5])

In [x]: b[1] = -99

In [x]: b               # b 已经改变...
Out[x]: array([  2. , -99. ,   0.5])

In [x]: A            # ... A 也随之改变！
Out[x]:
array([[  1.,   2.,   0.],
       [  1., -99.,   4.],
       [ -2.,   0.5,  1. ]])

对 NumPy 数组进行步长索引的方式与常规 Python 序列相同：

In [x]: arr
Out[x]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10])

In [x]: arr[::2]    # 每隔一个数字
Out[x]: array([ 0,  2,  4,  6,  8, 10])

In [x]: arr[2:7:3]  # 从第二个元素开始，每隔三个输出一个；在 7 之前停止
Out[x]: array([2, 5])

这包括使用负步长进行反向切片：

In [x]: arr = np.arange(0, 12).reshape((3,4))

In [x]: arr
Out[x]:
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

In [x]: arr[:,::-1]  # 所有行，但列顺序反转
Out[x]:
array([[ 3,  2,  1,  0],
       [ 7,  6,  5,  4],
       [11, 10,  9,  8]])

### 9.3 NumPy 数组聚合

NumPy 提供了许多有用的函数，用于对数组中的值进行统计摘要，包括求和、最大值、最小值、均值、方差等。重要的函数列于表 9.1 中。例如：

In [x]: arr = np.array([0, 1.2, 2.3, 1.5, 0.6, 1.2, 1.9])

In [x]: np.sum(arr)
Out[x]: 8.7

In [x]: np.mean(arr)
Out[x]: 1.2428571428571427

In [x]: np.var(arr)
Out[x]: 0.5110204081632653

In [x]: np.std(arr)
Out[x]: 0.7148569144683888

## 9 基础 NumPy

表 9.1 重要的 NumPy 数据摘要方法

| 方法 | 描述 |
|---|---|
| min | 最小值 |
| argmin | 数组中最小值的索引 |
| max | 最大值 |
| argmax | 数组中最大值的索引 |
| sign | 每个元素的符号（返回 -1、0 或 +1） |
| sum | 数组元素的和 |
| prod | 数组元素的乘积 |
| mean | 算术平均值 |
| average | 加权平均值 |
| median | 中位数 |
| std | 标准差 |
| var | 方差 |

In [x]: np.min(arr)
Out[x]: 0.0

In [x]: np.max(arr)
Out[x]: 2.3

有时，知道最大值或最小值本身并不重要，重要的是知道最大值或最小值的*索引*：这正是 `np.argmax` 和 `np.argmin` 的作用：

In [x]: np.argmax(arr)
Out[x]: 2                # arr[2] (=2.3) 是最大元素

In [x]: np.argmin(arr)
Out[x]: 0                # arr[0] (=0.0) 是最小元素

这些统计量适用于整个数组。对于多维数组，要将它们应用于特定轴（例如，跨所有列），请使用 `axis` 参数。例如，一个二维数组有行（`axis=0`）和列（`axis=1`）：

In [x]: arr = np.array([[3, 0, -2, 1], [-2, -2, 4, 0], [-4, 1, 1, 1]])
In [x]: arr
Out[x]: array([[ 3,  0, -2,  1],
               [-2, -2,  4,  0],
               [-4,  1,  1,  1]])

我们可以用以下方式找到全局最小值：

In [x]: np.min(arr)
Out[x]: -4

要找到每列的最小值（即，沿行方向），使用 (`axis=0`)：

In [x]: np.min(arr, axis=0)
Out[x]: array([-4, -2, -2,  0])

要找到每行的最小值（即，沿列方向），使用 (axis=1)：

In [x]: np.min(arr, axis=1)
Out[x]: array([-2, -2, -4])

### 9.4 NaN：非数字

在标准的浮点数表示中，有一个特殊值“NaN”，代表“非数字”，表示未定义或无效的值。NumPy 中 NaN 的表示是 numpy.nan。例如：

In [x]: arr = np.arcsin([-0.5, 0, 0.5, np.sqrt(3)/2, 1, 1.5])
<ipython-input-48-4ddf>:1: RuntimeWarning: invalid value encountered in arcsin
  arr = np.arcsin([-0.5, 0, 0.5, np.sqrt(3)/2, 1, 1.5])

In [x]: arr
Out[x]:
array([-0.52359878,  0.        ,  0.52359878,  1.04719755,  1.57079633,
        nan])

不存在一个数 x 使得 sin(x) = 1.5 有定义，因此尝试求 1.5 的反正弦会得到 NaN（并伴随一个警告）。

处理数组中的 NaN 条目可能很麻烦，如果数组包含这样的值，上述函数也会返回 numpy.nan：

In [x]: np.max(arr)
Out[x]: nan

幸运的是，在适合简单忽略这些无效数组条目的情况下，有一系列相关的方法，如 nanmin、nanmax 等，可以做到这一点：

In [x]: np.nanmax(arr)           # 忽略 NaN 的最大有效值
Out[x]: 1.5707963267948966

In [x]: np.nanmean(arr)          # arr 中所有有效值的平均值
Out[x]: 0.5235987755982988

In [x]: np.nanargmax(arr)        # arr 中最大有效值的索引
Out[x]: 4

### 9.5 布尔数组与索引

对 NumPy 数组的比较操作是向量化的，并返回一个由 True 和 False 值组成的数组：

In [x]: arr = np.array([0, 1, 2, 4, 2, 1])

In [x]: arr > 1
Out[x]: array([False, False,  True,  True,  True, False])

In [x]: arr == 1
Out[x]: array([False,  True, False, False, False,  True])

In [x]: arr**2 > 10
Out[x]: array([False, False, False,  True, False, False])

布尔数组可以使用逻辑运算符组合，但必须使用对应的*按位*运算符 &、| 和 ~，而不是 and、or 和 not：

In [x]: (arr > 0) & (arr < 4)
Out[x]: array([False,  True,  True, False,  True,  True])

In [x]: (arr == 0) | (arr > 2)
Out[x]: array([ True, False, False,  True, False, False])

In [x]: ~(arr > 1)     # 等同于 (arr <= 1)
Out[x]: array([ True,  True, False, False, False,  True])

由于布尔量 True 和 False 分别等于整数值 1 和 0，这些布尔数组可以传递给 np.sum 以计算 True 值的数量：

In [x]: np.sum(arr > 1)   # 大于 1 的元素数量
Out[x]: 3

### 9.6 将数据文件读入 NumPy 数组

将文本文件读入 NumPy 数组的主要函数是 genfromtxt。`np.genfromtxt` 的调用签名（“方法原型”）相当广泛，但这里描述了最重要的参数及其默认值：

np.genfromtxt(fname, dtype=float, comments='#', delimiter=None,
             skip_header=0, skip_footer=0, converters=None,
             missing_values=None, filling_values=None, usecols=None,
             unpack=False, invalid_raise=True, max_rows=None)

参数如下：

- **fname**：唯一必需的参数 fname，可以是文件名或已打开的文件对象（参见第 8 章）。
- **dtype**：数组的数据类型默认为 float，但可以通过 dtype 参数显式设置。
- **comments**：文件中的注释通常以某些字符开头，例如 #（如 Python）或 %。要告诉 NumPy 忽略此字符之后任何行的内容，请使用 `comments` 参数——默认设置为 #。
- **delimiter**：用于分隔文件中数据列的字符串；默认为 None，表示任意数量的空白字符（空格、制表符）分隔数据。要读取逗号分隔（csv）文件，请设置 `delimiter=','`。
- **skip_header**：一个整数，指定在读取数据之前要跳过的文件开头行数（例如，跳过标题行）。默认值为 0（无标题）。
- **skip_footer**：一个整数，指定要跳过的文件末尾行数（例如，忽略数据表末尾给出的信息）。默认值为 0（无页脚）。
- **missing_values**：表示输入文件中缺失数据的字符串集合（通常是 '*' 或 '-'）。
- **filling_values**：在缺失数据情况下用作默认值的值集合。如果未指定，则使用 nan。
- **converters**：一个可选的字典，将列索引映射到一个函数，该函数将该列中的字符串值转换为数据（见下文）。
- **usecols**：一个列索引序列，确定要将文件的哪些列作为数据返回；默认为 None，表示所有列都将被解析并返回。
- **unpack**：默认情况下，数据表以单个二维数组的形式返回，其行和列反映了读入文件的结构。设置 `unpack=True` 将转置此数组，以便可以将各个列提取出来并作为一维数组分配给不同的变量（见下文）。
- **invalid_raise**：默认情况下，如果某行的列数与基于指定分隔符的预期列数不一致，则会引发异常。如果将 `invalid_raise` 参数设置为 False，则会发出警告并跳过这些行。
- **max_rows**：要读取的最大行数（对于探索大文件很有用）。此参数不能与 `skip_footer` 同时使用。

如果你想读取的文件仅由空白字符分隔的值组成，没有无效数据或标题行，那么你不需要大多数这些参数。例如，以下文本文件 H2-virial-coeffs-B.txt 给出了氢气在不同温度（单位：K）下的第二维里系数（单位：cm$^3$.mol$^{-1}$）：

```
25  -106.2
30  -80.7
40  -50.3
50  -33.4
```

### 9.7 示例

#### E9.1

*问题*

某聚合物聚异丁烯 (CH₂C(CH₃)₂)ₙ 的样品，其摩尔质量 Mᵢ 的分布如下表所示，其中 xᵢ 是总摩尔质量在指定范围内的聚合物的摩尔分数。

| Mᵢ /kg mol⁻¹ | xᵢ |
|---|---|
| 6–10 | 0.07 |
| 10–14 | 0.16 |
| 14–18 | 0.20 |
| 18–22 | 0.28 |
| 22–24 | 0.18 |
| 24–28 | 0.08 |
| 28–32 | 0.03 |

¹ 表中的数字可解释为通过操作表头指定的物理量得到的无量纲值，这一过程称为*量纲运算*（参见第 14.1.2 节）。例如，第三列的第一个条目可解析为 C/10⁻²cm⁶ mol⁻¹=14.0，即 C=14.0 × 10⁻²cm⁶ mol⁻¹。

对于该样品，估算数均摩尔质量，
$$\bar{M}_{\mathrm{n}} = \frac{\sum_i N_i M_i}{\sum_i N_i},$$
和质均摩尔质量，
$$\bar{M}_{\mathrm{w}} = \frac{\sum_i N_i M_i^2}{\sum_i N_i M_i},$$
其中 $N_i$ 是摩尔质量为 $M_i$ 的聚合物的数量。
同时计算分散度（衡量聚合物尺寸分布宽窄的指标），
$$\mathrm{Đ} = \frac{\bar{M}_{\mathrm{w}}}{\bar{M}_{\mathrm{n}}},$$
以及聚合度，
$$DP_n = \frac{\bar{M}_{\mathrm{n}}}{m}.$$
其中聚异丁烯的单体摩尔质量为 $m = 56 \mathrm{~g~mol}^{-1}$。

##### 解答

取每个范围的平均摩尔质量，并创建 NumPy 数组 $M$ 和 $x$。

```python
import numpy as np

M = np.array([8, 12, 16, 20, 24, 28, 32])
x = np.array([0.07, 0.16, 0.2, 0.28, 0.18, 0.08, 0.03])
```

我们已知的是摩尔分数 $x_i = N_i/N_{\text{tot}}$，其中 $N_{\text{tot}} = \sum_i N_i$，而非每个质量范围内聚合物的绝对数量，因此计算平均摩尔质量的相关公式为

$$\bar{M}_{\text{n}} = \sum_i x_i M_i, \quad \text{且} \quad \bar{M}_{\text{w}} = \frac{\sum_i x_i M_i^2}{\sum_i x_i M_i}.$$

```python
Mn = np.sum(x * M)
Mw = np.sum(x * M**2) / Mn
```

```python
print(f'Mn = {Mn:.1f} kg.mol-1')
print(f'Mw = {Mw:.1f} kg.mol-1')
```

```
Mn = 18.8 kg.mol-1
Mw = 20.6 kg.mol-1
```

顺便提一下，注意这些量也可以使用 numpy.average 作为加权平均值来计算：

```python
np.average(M, weights=x), np.average(M, weights=M*x)
```

```
(18.800000000000004, 20.62978723404255)
```

分散度和聚合度也可以计算：

```python
# 分散度, D = Mw / Mn
D = Mw / Mn
print(f'分散度, D = {D:.1f}')

# 单体摩尔质量, g.mol-1.
m = 56
# 计算聚合度, DPn = Mn / m.
DPn = Mn * 1000 / m
print(f'聚合度, DPn = {DPn:.0f}')
```

```
分散度, D = 1.1
聚合度, DPn = 336
```

聚合物尺寸的分布相当窄，平均每个聚合物大约有 330 个单体单元。

#### E9.2

##### 饮用水中铅含量的统计数据

位于 https://scipython.com/chem/ggc/ 的逗号分隔数据文件 Flint-Pb.csv，包含了一项公民科学运动收集的数据，用于测量美国密歇根州弗林特市饮用水中的铅浓度（单位为十亿分之一，ppb）。我们将确定这些数据的最大值、平均值、中位数和标准差。铅浓度的法定行动水平为 15 ppb；我们还将统计超过此水平的样本数量。

文件的前几行如下：

```
# Data from FlintWaterStudy.org (2015) "Lead Results from Tap Water Sampling
# in Flint, MI during the Flint Water Crisis"
# Lead concentration in parts per billion ("Bottle 1, first draw").
SampleID,Pb / ppb
1,0.344
2,8.133
4,1.111
5,8.007
6,1.951
7,7.2
8,40.63
9,1.1
12,10.6
13,6.2
14,-
15,4.358
16,24.37
17,6.609
18,4.062
19,2.484
...
```

有四行标题，缺失数据（例如样本 ID 14）用连字符表示。这些数据可以使用 numpy.genfromtxt 读取：

```python
import numpy as np

sampleID, Pb_ppb = np.genfromtxt('Flint-Pb.csv', skip_header=4,
                                unpack=True, delimiter=',')
```

我们可以查看前 20 个值，以确认缺失数据显示为 NaN 值：

```python
Pb_ppb[:20]
```

```
array([ 0.344,  8.133,  1.111,  8.007,  1.951,  7.2  , 40.63 ,  1.1  ,
       10.6  ,  6.2  ,    nan,  4.358, 24.37 ,  6.609,  4.062,  2.484,
        0.438,  1.29 ,  0.548,  3.131])
```

有两种方法可以获取必要的统计数据。最直接的方法是使用忽略 NaN 值的 NumPy 方法：

```python
maximum = np.nanmax(Pb_ppb)
mean = np.nanmean(Pb_ppb)
median = np.nanmedian(Pb_ppb)
std = np.nanstd(Pb_ppb)

print(f'[Pb] 最大值 = {maximum:.1f} ppb')
print(f'[Pb] 平均值 = {mean:.1f} ppb')
print(f'[Pb] 中位数 = {median:.1f} ppb')
print(f'[Pb] 标准差 = {std:.1f} ppb')
```

```
[Pb] 最大值 = 158.0 ppb
[Pb] 平均值 = 10.6 ppb
[Pb] 中位数 = 3.5 ppb
[Pb] 标准差 = 21.5 ppb
```

或者，我们可以从 Pb_ppb 数组中移除 NaN 值，然后使用常规的 NumPy 统计方法：

```python
Pb_ppb = Pb_ppb[~np.isnan(Pb_ppb)]    # "非 (是 NaN)" => 有效数据
```

```python
np.max(Pb_ppb), np.mean(Pb_ppb), np.median(Pb_ppb), np.std(Pb_ppb)
```

```
(158.0, 10.6459926199262, 3.521, 21.520960778768078)
```

如果我们将铅浓度的“行动水平”15 ppb 命名为一个合适的变量，我们的代码会更清晰：

```python
ACTION_LEVEL_Pb_ppb = 15
n_high_Pb = np.sum(Pb_ppb > ACTION_LEVEL_Pb_ppb)
print(f'超过“行动水平”的样本数量：{n_high_Pb}'
      f' / {len(Pb_ppb)}')
```

```
超过“行动水平”的样本数量：45 / 271
```

### 9.8 练习

**P9.1** 一个 $3 \times 4 \times 4$ 数组创建如下：

```python
import numpy as np
a = np.linspace(1,48,48).reshape(3,4,4)
a
```

```
array([[[ 1.,  2.,  3.,  4.],
        [ 5.,  6.,  7.,  8.],
        [ 9., 10., 11., 12.],
        [13., 14., 15., 16.]],

       [[17., 18., 19., 20.],
        [21., 22., 23., 24.],
```

## 9 NumPy 基础

```
[[25., 26., 27., 28.],
[29., 30., 31., 32.]],

[[33., 34., 35., 36.],
[37., 38., 39., 40.],
[41., 42., 43., 44.],
[45., 46., 47., 48.]]])
```

索引或切片此数组以获得以下结果：

(a)

```
20.0
```

(b)

```
[ 9. 10. 11. 12.]
```

(c) 4 × 4 数组：

```
[[ 33. 34. 35. 36.]
[ 37. 38. 39. 40.]
[ 41. 42. 43. 44.]
[ 45. 46. 47. 48.]]
```

(d) 3 × 2 数组：

```
[[ 5., 6.],
[ 21., 22.],
[ 37., 38.]]
```

(e) 4 × 2 数组：

```
[[ 36. 35.]
[ 40. 39.]
[ 44. 43.]
[ 48. 47.]]
```

(f) 3 × 4 数组：

```
[[ 13. 9. 5. 1.]
[ 29. 25. 21. 17.]
[ 45. 41. 37. 33.]]
```

**P9.2** 文件 KCl-yields.txt 可在 [https://scipython.com/chem/xga/](https://scipython.com/chem/xga/) 获取，其中包含一项实验的结果：30 名学生测量了 50 克氯酸钾 (KClO₃) 在二氧化锰催化剂存在下加热分解产生的氯化钾 (KCl) 的产率：

$$2 \text{KClO}_3 \xrightarrow{\Delta, \text{MnO}_2} 2 \text{KCl} + 3 \text{O}_2$$

使用 `numpy.genfromtxt` 读取这些数据，并识别缺失数据以及质量值等于零或与中位数相差超过三个标准差的数据。省略这些条目后，确定报告的最大和最小产率。同时计算样本有效条目的平均值和标准差。

创建一个新的 NumPy 数组，表示学生产率占理论最大产率的百分比，并将其作为排序列表输出。取 KClO₃ 和 KCl 的摩尔质量分别为 122.6 和 74.6 g mol⁻¹。

## 10 使用 Matplotlib 绘图

### 10.1 折线图和散点图

Matplotlib 是 Python 最流行的绘图库。它可用于快速可视化数据，也可以通过精心操作生成各种格式的高质量（即适合出版的）图表。本章将重点介绍 Matplotlib 的 `pyplot` 功能，该功能使用简单的程序化接口来创建和注释图形。`pyplot` 需要被导入，通常使用缩写别名 `plt`：

```
import matplotlib.pyplot as plt
```

一个简单的用法是使用两个数字列表或数组调用 `plt.plot` 来绘制和标记一些数据点，如下所示：

```
import numpy as np
import matplotlib.pyplot as plt

x = np.array([-2, -1.5, -1, -0.5, 0, 0.5, 1, 1.5, 2])
y = x**3
plt.plot(x, y)
```

在 Python 脚本或交互式 Python 会话中，直到调用 `plt.show()` 之前，屏幕上不会显示任何内容，因此在调用之前可以添加各种注释，例如坐标轴标签和标题（参见图 10.1）：

```
plt.xlabel('x')
plt.ylabel('y')
plt.title('y = x^3')
plt.show()
```

在 Jupyter Notebook 中，默认行为是执行包含 `plt.plot()` 语句的单元格后立即显示绘图，因此上述注释应与该语句位于同一单元格中。要从多个笔记本单元格向单个绘图添加内容，请先执行 `%matplotlib notebook` 命令。

![](img/7df614eef1330ce1d9472e5f5f680a70_115_0.png)

图 10.1 使用九个点绘制的 $y = x^3$ 的 Matplotlib 折线图。

![](img/7df614eef1330ce1d9472e5f5f680a70_115_1.png)

图 10.2 $[A] = [A]_0 e^{-kt}$ 的 Matplotlib 折线图。

可以通过使用标记以及通过其他参数指定线条颜色、粗细和样式来进一步自定义绘图，详见表 10.1–10.3。例如（图 10.2）：

```
A0, k = 10, 0.5
t = np.linspace(0, 10, 20)
A = A0 * np.exp(-k * t)
plt.plot(t, A, c='m', lw=1, ls=':', marker='o')
```

```
plt.xlabel('t /s')
plt.ylabel('[A] /mol.dm^-3')
plt.show()
```

表 10.1 Matplotlib 颜色代码字母：单字母代码相当明亮和饱和；默认颜色循环使用更吸引人的“Tableau 10”调色板

| 基本颜色代码 | Tableau 颜色 |
|---|---|
| b = blue | tab:blue |
| g = green | tab:orange |
| r = red | tab:green |
| c = cyan | tab:red |
| m = magenta | tab:purple |
| y = yellow | tab:brown |
| k = black | tab:pink |
| w = white | tab:gray |
| | tab:olive |
| | tab:cyan |

表 10.2 一些 Matplotlib 标记样式（单字符字符串代码）

| 代码 | 标记 | 描述 |
|---|---|---|
| . | . | 点 |
| o | o | 圆圈 |
| + | + | 加号 |
| x | x | 叉号 |
| D | ◇ | 菱形 |
| v | ▽ | 向下三角形 |
| ^ | △ | 向上三角形 |
| s | □ | 正方形 |
| * | ★ | 星形 |

使用不同数据重复调用 `plt.plot` 会向绘图中添加新线条。当有多条绘制的线条时，通过向 `label` 参数传递合适的字符串来区分它们会很有帮助；在这种情况下，必须在显示绘图之前调用 `plt.legend()`（图 10.3）：

```
A0 = 10
k = [0.2, 0.5, 1]
t = np.linspace(0, 10, 30)
rate_constants = [0.2, 0.5, 1]
for k in rate_constants:
```

```
A = A0 * np.exp(-k * t)
plt.plot(t, A, marker='o', label=f'k ={k:.1f} s-1'.format(k))
plt.xlabel('t /s')
plt.ylabel('[A] /mol.dm^-3')
plt.legend()
plt.show()
```

表 10.3 Matplotlib 线条和标记属性

| 参数 | 缩写 | 描述 |
| :--- | :--- | :--- |
| color | c | 线条颜色 |
| alpha | | 线条不透明度：0（完全透明）– 1（完全不透明） |
| linestyle | ls | 线条样式：'solid', 'dotted', 'dashed' 'dashdot'；或者 '-', ':', '--', '-.' |
| linewidth | lw | 线条宽度，单位为点，默认为 1.5 pt。 |
| markersize | ms | 标记大小，单位为点 |
| markevery | | 设置为正整数 N，表示每 N 个点打印一个标记；默认值 None 表示每个点都打印标记 |
| markerfacecolor | mfc | 标记的填充颜色 |
| markeredgecolor | mec | 标记的边缘颜色 |
| markeredgewidth | mew | 标记的边缘宽度，单位为点 |

![](img/7df614eef1330ce1d9472e5f5f680a70_117_0.png)

请注意，无需为每次调用 `plt.plot` 指定新颜色：Matplotlib 会循环使用预定义的颜色序列来区分绘制的线条。

默认情况下，Matplotlib 会选择 x 要和 y 轴的范围以显示所有绘制的数据。要手动设置这些范围，请使用 `plt.xlim` 和 `plt.ylim`。

例如，考虑绘制氩原子的 Lennard-Jones 原子间势能，

$$V(r) = 4\epsilon \left[ \left( \frac{\sigma}{r} \right)^{12} - \left( \frac{\sigma}{r} \right)^{6} \right],$$

其中 $r$ 是原子间距离，$\epsilon = 3.4 \text{ kJ mol}^{-1}$ 是势阱深度，$\sigma = 3.4 \text{ \AA}$ 是势能为零时的分离距离：$V(\sigma) = 0$。

简单地在 $r$ 值的网格上绘制 $V(r)$ 不会产生非常令人满意的图表（图 10.4）：

```
import numpy as np
import matplotlib.pyplot as plt

rmax = 10
r = np.linspace(0.1, rmax, 1000)
# Ar 的 Lennard-Jones 参数：势阱深度 (kJ/mol) 和两个原子间相互作用势能为零时的距离 (埃)。
E, sigma = 1, 3.4

def LJ(r, E, sigma):
    fac = (sigma / r)**6
    return 4 * E * (fac**2 - fac)

V = LJ(r, E, sigma)
plt.plot(r, V)
plt.xlabel('r / A')
plt.ylabel('V(r) / kJ.mol-1')
plt.title('Lennard-Jones Potential for Argon')
plt.show()
```

这里，势能中排斥项 ($r^{-12}$) 的主导地位导致在小 $r$ 时 $V(r)$ 值极大，因此吸引阱区域 ($V(r) < 0$) 不可见。解决方案是适当地设置绘图范围（图 10.5）：

```
# 将距离轴起点设为 2 埃。
plt.xlim(2, rmax)
# 将 y 范围限制在阱底和阱深幅度的一半之间。
plt.ylim(-E, 0.5*E)
```

Matplotlib 还提供了一些其他常见的图表类型，包括散点图：

![](img/7df614eef1330ce1d9472e5f5f680a70_119_0.png)

图 10.4 未设置绘图范围时，氩原子 Lennard-Jones 势能的简单绘图。

![](img/7df614eef1330ce1d9472e5f5f680a70_119_1.png)

图 10.5 适当地设置了绘图范围后，氩原子 Lennard-Jones 势能的绘图。

```
plt.scatter(x, y, s=None, c=None, marker=None)
```

绘制 (x, y) 数据的散点图，使用指定大小为 s（单位为点²）和颜色 c 的标记（如果未提供这些参数的值，则使用默认值）。如果 s 或 c 是序列，则可以为每个数据点设置标记的大小和颜色。

要在图表上添加文本注释，请调用 `plt.text`：

```
plt.text(x, y, s)
```

该命令将字符串 `s` 放置在数据坐标系中的 `(x, y)` 位置。其他参数 `ha`（或 `horizontalalignment`）和 `va`（或 `verticalalignment`）控制文本在此位置的锚定方式：有效值为 `ha = 'left'`、`'center'` 或 `'right'`，以及 `va = 'top'`、`'center'`、`'baseline'` 或 `'bottom'`。例如，要确保文本标签的中心位于 `(x, y)`，请设置 `ha='center'`, `va='center'`。

请参阅下方的示例 E10.3，了解这两个函数的使用演示。

### 10.2 示例

#### E10.1

##### 钾盐溶解度的温度依赖性

以下数据涉及三种钾盐（每100克水中盐的克数）的溶解度随温度的变化：

| T /°C | KCl | KBr | KI |
|---|---|---|---|
| 0 | 28.2 | 54.0 | 127.8 |
| 20 | 34.2 | 65.9 | 144.5 |
| 40 | 40.3 | 76.1 | 161.0 |
| 60 | 45.6 | 85.9 | 176.2 |
| 80 | 51.0 | 95.3 | 191.5 |
| 100 | 56.2 | 104.9 | 208.0 |

我们可以将这些数据绘制在一张带有标签和标题的图表上，并使用不同的线型和标记来区分数据点。

```
import numpy as np
import matplotlib.pyplot as plt
```

```
# 温度（摄氏度）和溶解度（克/100克水）。
T = np.arange(0, 101, 20)
S_KCl = np.array((28.2, 34.2, 40.3, 45.6, 51, 56.2))
S_KBr = np.array((54, 65.9, 76.1, 85.9, 95.3, 104.9))
S_KI = np.array((127.8, 144.5, 161, 176.2, 191.5, 208))
```

```
def plot_solubilities():
    """绘制卤化物溶解度随温度变化的函数图。"""
    plt.plot(T, S_KCl, c='k', ls='-', lw=2, marker='s', ms=8, label='KCl')
    plt.plot(T, S_KBr, c='k', ls='--', lw=2, marker='^', ms=8, label='KBr')
    plt.plot(T, S_KI, c='k', ls=':', lw=2, marker='o', ms=8, label='KI')
    plt.xlabel('T (degC)')
    plt.ylabel('S (g / 100 g H2O)')
    plt.legend()
    # 添加图表标题：为确保其完整显示，包含一个换行符（\n）。
    plt.title('Temperature dependence of the solubilities\n'
              'of some potassium salts')
    plot_solubilities()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_121_0.png)

#### E10.2

##### 可视化麦克斯韦-玻尔兹曼分布

麦克斯韦-玻尔兹曼分布是理想气体中粒子在温度 $T$ 下处于热力学平衡时速度 $v$ 的概率分布：

$$f(v) = \left( \frac{m}{2\pi k_B T} \right)^{3/2} 4\pi v^2 \exp \left( -\frac{mv^2}{2k_B T} \right),$$

其中 $m$ 是粒子质量。

编写和使用一个计算此分布的 Python 函数非常简单：

```
import numpy as np
import matplotlib.pyplot as plt
# 玻尔兹曼常数，单位 J.K-1，原子质量单位（kg）
kB, u = 1.381e-23, 1.661e-27
```

```
def fMB(v, T, m):
    """
    返回质量为 m（单位 kg）的分子在温度 T（单位 K）下，
    速度为 v（单位 m.s-1）时的麦克斯韦-玻尔兹曼分布值。

    """

    fac = m / 2 / kB / T
    return (fac / np.pi)**1.5 * 4 * np.pi * v**2 * np.exp(-fac * v**2)
```

```
# 一个从 0 到 vmax 的速度网格。
vmax = 2000
v = np.linspace(0, vmax, 1000)
# N2 分子的分子质量（单位 kg）。
mN2 = 2 * 14 * u

# 计算 N2 气体在两个不同温度（单位 K）下的麦克斯韦-玻尔兹曼分布。
T1, T2 = 300, 600
f_N2_T1 = fMB(v, T1, mN2)
f_N2_T2 = fMB(v, T2, mN2)
```

Matplotlib 函数 `fill_between` 可用于填充线条下方的区域：其基本参数是 `x`（要填充区域的 x 坐标）以及 `y1` 和 `y2`（y 坐标的边界）。如果未指定 `y2`，则默认为 0，这意味着将填充曲线 `y1(x)` 下方到 x 轴之间的区域。填充区域的颜色可以通过参数 `facecolor`（或 `fc`）设置；参见图 10.6。

![](img/7df614eef1330ce1d9472e5f5f680a70_122_0.png)

图 10.6 N2 在两个不同温度下的麦克斯韦-玻尔兹曼分布图。

```
def plot_MB():
    plt.plot(v, f_N2_T1)
    plt.plot(v, f_N2_T2, c='tab:red')
    plt.xlabel('v /m.s-1')
    plt.fill_between(v, f_N2_T1, alpha=0.2, label=f'{T1} K')
    plt.ylabel('f(v) /s.m-1')
    plt.fill_between(v, f_N2_T2, alpha=0.2, fc='tab:red', label=f'{T2} K')
    plt.title('Maxwell-Boltzmann speed distribution for N2 at two temperatures')
    plt.legend()
    plot_MB()
```

（参数 `alpha=0.2` 将填充不透明度设置为 20%。）

#### E10.3

##### 问题

文件 `elements_TmTb.csv`（可从 https://scipython.com/chem/ghc/ 下载）包含元素的熔点和沸点值。绘制这些数据的散点图，为金属和非金属使用不同颜色的标记。同时，注释图表以指示元素碳以及熔点和沸点差值最大的元素。

在本练习中，非金属元素可视为以下列表中给出的元素。

```
nonmetals = ['H', 'He', 'C', 'N', 'O', 'F', 'Ne', 'S', 'P',
            'Ar', 'Se', 'Cl', 'Kr', 'Br', 'Xe', 'I', 'Rn']
```

##### 解答

```
import numpy as np
import matplotlib.pyplot as plt
```

提供的文件包含以逗号分隔的列：元素符号、熔点和沸点：¹

```
!head elements_TmTb.csv
```

```
Element, Tm /K,  Tb /K
H,       14.0,   20.3
He,       1.8,    4.2
Li,      453.7, 1603.0
Be,     1560.0, 2742.0
B,      2349.0, 4200.0
```

¹ 命令 `!head` 至少在类 Unix 操作系统上打印文件的前 10 行。

C, 3800.0, 4300.0
N, 63.2, 77.4
O, 54.4, 90.2
F, 53.5, 85.0

问题在于第一列是字符串而非数字，而我们需要元素符号。可以使用 NumPy 的 `genfromtxt` 方法将这些列读入单独的数组，但我们需要指定 `dtype=None`（以强制 NumPy 推断数据类型，而不是假设第一列是浮点数），并指定字符串的编码（ASCII 或 UTF-8 均可）：

```
elements, Tm, Tb = np.genfromtxt('elements_TmTb.csv', delimiter=',',
                                skip_header=1, unpack=True, dtype=None,
                                encoding='utf8')
```

```
elements[:5], Tm[:5], Tb[:5]
```

```
(array(['H', 'He', 'Li', 'Be', 'B'], dtype='<U2'),
 array([1.400e+01, 1.800e+00, 4.537e+02, 1.560e+03, 2.349e+03]),
 array([ 20.3,    4.2, 1603. , 2742. , 4200. ]))
```

我们可以调用 `plt.scatter` 两次（一次用于金属，一次用于非金属），或者构建一个颜色列表来使用。如果采用后一种方法，最简单的方法是先将 `elements` 转换为常规的 Python 列表：

```
elements = list(elements)
n = len(elements)
# 金属将用蓝色圆圈表示。
c = ['b'] * n
for symbol in nonmetals:
    idx = elements.index(symbol)
    # 非金属将用红色圆圈表示。
    c[idx] = 'r'
```

哪个元素的熔点和沸点差值最大？

```
# 注意：对于没有已知 Tm 或 Tb 值的元素，存在 NaN 条目。
idx = np.nanargmax(Tb - Tm)
elements[idx]
```

```
'Np'
```

显然是镎。

```
plt.scatter(Tm, Tb, c=c)
plt.xlabel('Tm /K')
plt.ylabel('Tb /K')
```

```
def annotate_with_element_symbol(symbol):
    i = elements.index(symbol)
    plt.text(Tm[i], Tb[i], symbol)

annotate_with_element_symbol('C')
annotate_with_element_symbol('Np')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_125_0.png)

### 10.3 练习

**P10.1** 编写一个函数，绘制给定质量粒子在给定温度下的麦克斯韦-玻尔兹曼分子速度分布，并用垂直线标出最概然速度（$v_\star$）、平均速度（$\langle v \rangle$）和均方根速度（rms, $\langle v^2 \rangle^{1/2}$）。

对原子气体氩（$m = 40\,u$）和氙（$m = 131\,u$）在 300 K 时调用此函数。

*提示：* 最概然速度是概率分布的最大值，可通过 $df/dv$ 求得。平均速度和均方根速度可分别通过以下积分获得：

$$\langle v \rangle = \int_0^\infty v f(v) \, \mathrm{d}v \quad \text{和} \quad \langle v^2 \rangle = \int_0^\infty v^2 f(v) \, \mathrm{d}v.$$

## 11 稳态近似

稳态近似是一种常用的方法，用于简化复杂的化学反应体系。在这些体系中，中间物种的浓度在整个过程的大部分时间里保持相当恒定（即，在它们从零开始上升的初始诱导期之后）。

考虑一个多步反应的最简单情况，A → B → C，其中反应物A通过单分子过程转化为中间体B，然后B进一步转化为产物C：

$$\frac{d[A]}{dt} = -k_1[A],$$
$$\frac{d[B]}{dt} = k_1[A] - k_2[B],$$
$$\frac{d[C]}{dt} = k_2[B].$$

在这种情况下，动力学可以解析求解。对于 $k_1 \neq k_2$ 的情况，可以得到：

$$[A] = [A]_0 e^{-k_1 t}$$
$$[B] = \frac{k_1 [A]_0}{k_2 - k_1} \left( e^{-k_1 t} - e^{-k_2 t} \right)$$
$$[C] = [A]_0 - [A] - [B]$$

（最后一个方程源于质量守恒）。

举一个具体的例子，考虑 $k_1 = 1 \text{ s}^{-1}$ 和 $k_2 = 0.1 \text{ s}^{-1}$：

```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 40, 200)

def plot_kinetics(k1, k2, A0=1):
    """Plot [A], [B] and [C] from the analytical rate expression."""
    A = A0 * np.exp(-k1*t)
    B = k1 * A0 / (k2 - k1) * (np.exp(-k1*t) - np.exp(-k2*t))
    C = A0 - A - B
    plt.plot(t, A, label='[A]')
    plt.plot(t, B, label='[B]', c='tab:red')
    plt.plot(t, C, label='[C]', c='tab:green')

def annotate_plot():
    plt.legend()
    plt.xlabel('t /s')
    plt.ylabel('conc. / mol.dm^-3')

k1, k2 = 1, 0.1
plot_kinetics(k1, k2)
annotate_plot()
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_127_0.png)

显然，在这种情况下不能期望稳态近似成立，因为中间体B的浓度随时间变化显著。然而，如果 $k_2 \gg k_1$，即中间体反应的速率常数远大于其由A生成的速率常数，那么预测[B]会很小且随时间缓慢变化：

```python
k1, k2 = 0.1, 1
plot_kinetics(k1, k2)
annotate_plot()
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_128_0.png)

在这种情况下，稳态近似包含这样一个假设：在给定时刻：

$$\frac{d[B]}{dt} = k_1[A] - k_2[B] = 0$$

因此：

$$\frac{d[C]}{dt} = k_2[B] = k_1[A]$$

即，

$$[B]_{ss} = \frac{k_1}{k_2}[A]$$

以及

$$\int_0^{[C]} d[C] = \int_0^t k_1[A] dt = [A]_0 \int_0^t e^{-k_1 t} dt$$
$$\Rightarrow [C]_{ss} = [A]_0 (1 - e^{-k_1 t})$$

请注意，稳态的假设并不意味着[B]保持不变：其值按比例 $k_1/k_2$ 跟踪[A]的值，并且由于[A]在减少，诱导期过后[B]也随之减少。

```python
def plot_kinetics_ss(k1, k2, A0=1):
    """Plot [A], [B] and [C] from the steady-state rate expression."""
    A = A0 * np.exp(-k1*t)
    Bss = k1 / k2 * A
    Css = A0 - A - Bss
    plt.plot(t, Bss, label='[B]ss', ls=':', c='tab:red')
    plt.plot(t, Css, label='[C]ss', ls=':', c='tab:green')

plot_kinetics(k1, k2)
plot_kinetics_ss(k1, k2)
annotate_plot()
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_129_0.png)

诱导期持续约3秒，之后稳态近似（虚线）与解析解紧密吻合。可以使用函数 `plt.xlim` 和 `plt.ylim` 来放大这个诱导期：

```python
plot_kinetics(k1, k2)
plot_kinetics_ss(k1, k2)
annotate_plot()
plt.xlim(0, 5)
plt.ylim(0, 0.2)
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_129_1.png)

## 12 液-气平衡

两种液体（二元溶液）的理想溶液中各组分的分压通过以下关系与液体组成相关联：

$$p_1 = x_1 p_1^* \text{ 和 } p_2 = x_2 p_2^*,$$

其中 $p_i^*$ 是标记为 $i$ 的纯液体的蒸气压，液体组分的摩尔分数为 $x_i$。对于二元混合物，$x_1 + x_2 = 1$。因此，混合物的总蒸气压为

$$p = p_1 + p_2 = x_1 p_1^* + x_2 p_2^* = x_1 p_1^* + (1 - x_1) p_2^*,$$

因此分压为

$$y_1 = \frac{p_1}{p} = \frac{x_1 p_1^*}{x_1 p_1^* + (1 - x_1) p_2^*}$$
$$\text{和 } y_2 = \frac{p_2}{p} = \frac{x_2 p_2^*}{x_1 p_1^* + (1 - x_1) p_2^*}.$$

对于乙醇，$p_1^* = 44.5 \text{ mmHg}$，对于水，$p_2^* = 23.8 \text{ mmHg}$（均在298 K下）。假设理想溶液行为，上述方程可用于预测不同组成的乙醇和水二元混合物的气相组成。

```python
import numpy as np
import matplotlib.pyplot as plt

# vapor pressures of pure ethanol (1) and water (2) at 298 K in mmHg
p1_star, p2_star = 44.5, 23.8

x1 = np.linspace(0, 1, 100)
y1 = x1 * p1_star / (x1*p1_star + (1-x1)*p2_star)
plt.plot(x1, y1, c='tab:green', label='Raoult')
# Draw a line at y1 = x1 for reference
plt.plot(x1, x1, c='k')
plt.xlabel('x1')
plt.ylabel('y1')
plt.xlim(0, 1)
plt.ylim(0, 1)
plt.legend()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_131_0.png)

不同乙醇和水液体混合物的气相组成的*实验*值可在文件 ethanol-water-vle-mass.txt 中找到，该文件可在 https://scipython.com/chem/caj/ 获取。然而，这些数据由乙醇的*质量*百分比 $w_1$ 组成，即占总溶液（或蒸气）质量的比例。转换为摩尔分数的公式为

$$x_1 = \frac{w_1/M_1}{w_1/M_1 + (100 - w_1)/M_2},$$

其中 $M_1 = 46.07 \text{ g mol}^{-1}$ 和 $M_2 = 18.02 \text{ g mol}^{-1}$ 分别是乙醇和水的摩尔质量。

```python
wx, wy = np.genfromtxt('ethanol-water-vle-mass.txt', unpack=True, skip_header=4)

def get_mol_frac(w1, M1, M2):
    """Get the mole fraction of a component of a binary mixture.

    The provided w1 is the mass fraction as a percentage of solution mass;
    M1 and M2 are the molar masses of the component compounds.

    """
    return w1/M1 / (w1/M1 + (100-w1)/M2)

M1, M2 = 46.07, 18.02
x, y = get_mol_frac(wx, M1, M2), get_mol_frac(wy, M1, M2)
plt.plot(x, y, marker='.', lw=1, label='Experiment')
plt.fill_between(x, y, x, alpha=0.2)
# A reference line at y1 = x1.
plt.plot([0, 1],[0, 1], c='k', lw=1)
plt.plot(x1, y1, lw=1, label='Raoult')
plt.xlabel('x1')
plt.ylabel('y1')
plt.xlim(0, 1)
plt.ylim(0, 1)
plt.legend()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_132_0.png)

与拉乌尔定律存在相当大的偏差，事实上，在大约 $x_1 = 0.89$ ($w_1 = 95.5\%$) 时，混合物形成共沸物：此时，液相和气相的组成相等，通过常规方法进行分馏无法进一步浓缩乙醇，因为冷凝蒸气不会导致组成发生变化。

放大共沸组成附近的区域可以显示这一点：

```python
plt.plot(x, y, '-', marker='.', lw=1, label='Experiment')
plt.fill_between(x, y, x, alpha=0.2)
plt.plot([0, 1], [0, 1], lw=1, label='y1 = x1')
plt.plot(x1, y1, lw=1, label='Raoult')
plt.xlim(0.85, 1)
plt.ylim(0.85, 1)
plt.xlabel('x1')
plt.xlabel('y1')
plt.legend()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_133_0.png)

## 13 Jupyter Notebook

Jupyter Notebook 在网络浏览器中提供了一个用于 Python 编程的交互式环境。它能够将 Python 代码与文档（包括渲染的 LaTeX——参见第14章）、图像甚至嵌入式视频等富媒体相结合。Jupyter Notebooks 正越来越多地被科学家用来报告他们的研究，不仅传达对数据进行的计算，也传达这些计算的简单结果。这种格式使得研究人员之间的协作更加容易，并通过允许他人在相同数据上验证分析，促进了研究结果的重现。

### 13.1 Jupyter Notebook 基础

#### 13.1.1 启动 Jupyter Notebook 服务器

如果你安装了 Jupyter，可以从命令行启动其基于浏览器的界面服务器：

```bash
jupyter notebook
```

或者在基于图形界面的安装中打开相关应用程序。
这将打开一个网络浏览器窗口，访问本地 Jupyter Notebook 应用程序的 URL（默认为 http://localhost:8888）。
Jupyter Notebook 索引页（图13.1）包含当前启动笔记本服务器的目录中所有可用笔记本的列表。这也是笔记本默认保存的目录（扩展名为 .ipynb），因此最好在你正在处理的项目目录层次结构中方便的位置执行上述命令。
索引页包含三个选项卡：*Files* 列出当前工作目录中的所有文件，包括 Jupyter Notebooks 和子目录；*Running* 列出当前会话中处于活动状态的笔记本（即使它们没有

### 13.1 Jupyter Notebook 基础

![](img/7df614eef1330ce1d9472e5f5f680a70_135_0.png)

图 13.1 Jupyter Notebook 索引页面。

![](img/7df614eef1330ce1d9472e5f5f680a70_135_1.png)

图 13.2 带有新笔记本文档的 Jupyter 界面。

在浏览器窗口中打开）；*Clusters* 提供了对 Jupyter 并行计算引擎的接口，本书将不作介绍。

从索引页面，可以启动一个新的笔记本（通过点击“New > Python 3 (ipykernel)”）或打开一个现有的笔记本（通过点击其名称）。要将现有的笔记本导入索引页面，可以点击页面右上角的“Upload”，或者从操作系统的其他位置将笔记本文件拖入索引列表中。

要停止笔记本服务器，请在启动它的终端窗口中按 CTRL-C（并在提示符处确认）。

#### 13.1.2 编辑 Jupyter Notebook

要启动一个新的笔记本，请点击“New”按钮并选择一个笔记本内核（至少应该有一个名为“Python 3”的）。这将打开一个新的浏览器标签页，其中包含你将编写代码的界面，并将其连接到一个*内核*，即负责执行代码并与浏览器界面通信的计算引擎。

新的笔记本文档（图 13.2）由一个*标题栏*、一个*菜单栏*和一个*工具栏*组成，其下方是一个带编号的提示符，你将在其中以一系列*单元格*的形式输入代码和标记（例如，解释性文本和文档）。

在标题栏中，你打开的第一个笔记本的名称可能是“Untitled”；点击它将其重命名为更有意义的名称。菜单栏包含用于保存、复制和重新排列 Jupyter Notebook 文档的选项。工具栏由一系列图标组成，这些图标是常用操作的快捷方式，这些操作也可以通过菜单栏实现。

有三种类型的输入单元格，你可以在其中编写笔记本的内容：

- 代码单元格：默认的单元格类型，这种单元格包含可执行代码。就本书而言，你在这里编写的代码将是 Python，但 Jupyter 确实提供了一种执行其他语言编写的代码的机制。
- Markdown 单元格：这种单元格允许为你的代码提供丰富的文档形式（见下文）。执行时，Markdown 单元格的输入将被转换为 HTML，其中可以包含数学方程、字体效果、列表、表格、嵌入式图像和视频。
- 原始单元格：输入到这种单元格的内容不会被笔记本更改——其内容和格式将被完全保留。

#### 13.1.3 运行单元格

每个单元格可以包含多行输入，并且在你“运行”（即执行）单元格之前，它不会被解释。这可以通过从菜单栏中选择相应的选项（在“Cell”下拉子菜单下）、点击工具栏上的“Run cell”“播放”按钮，或通过以下键盘快捷键来实现：

- Shift-Enter：执行单元格，显示任何输出，然后将光标移动到下方的单元格。如果下方没有单元格，将创建一个新的空单元格。
- CTRL-Enter：就地执行单元格，但将光标保留在当前单元格中。
- Alt-Enter：执行单元格，显示任何输出，然后在其下方立即插入一个新的单元格并将光标移动到该新单元格。

菜单栏中的“Cell”下拉子菜单提供了多种运行笔记本单元格的方法：通常，你会希望单独运行当前单元格，或者运行它及其下方的所有单元格。如果出现问题，你的代码“挂起”（笔记本变得无响应）或单元格的执行顺序变得混乱不堪，请根据需要从“Kernel”下拉子菜单中中断或重启内核。

##### 代码单元格

你可以在代码单元格中输入任何可以在其他交互式 Python 会话中或在编辑器中编写 Python 程序时输入的内容。给定单元格中的代码可以访问在其他单元格中定义的对象（前提是它们已被运行）。例如，

In [ ]: n = 100

按 Shift-Enter 或点击 Run Cell 执行此语句（定义 n 但不产生输出），并在旧单元格下方打开一个新单元格：

In [1]: n = 100

In [ ]:

在此新提示符下输入以下语句：

```
In [ ]: triangular_number = n * (n+1) // 2
print(f'1 + 2 + ... + {n} = {triangular_number}')
```

并像之前一样执行，将产生输出并打开第三个空的输入单元格。整个笔记本文档现在看起来像：

In [1]: n = 100

```
In [2]: triangular_number = n * (n+1) // 2
print(f'1 + 2 + ... + {n} = {triangular_number}')
```

Out[2]: 1 + 2 + ... + 100 = 5050

In [ ]:

你可以编辑输入单元格 1 中 n 的值，并重新运行整个文档以更新输出。值得注意的是，也可以在单元格 2 的计算*之后*为 n 设置一个新值：

In [3]: n = 500

运行单元格 3，然后运行单元格 2，将使单元格 2 的输出变为：

Out[2]: 1 + 2 + ... + 500 = 125250

即使上面的单元格仍然将 n 定义为 100。也就是说，除非你从头开始运行整个文档，否则输出不一定反映按顺序执行代码单元格所对应的脚本的输出。

### 13.2 Jupyter Notebook 中的 Markdown 单元格

除了包含 Python 代码外，Jupyter 单元格还可以包含文本和图像，以描述和记录笔记本。此内容使用一种相当简单的语法进行格式化，称为 Markdown，它可以生成类似于网页的内容。实际上，Markdown 是超文本标记语言（HTML）的超集，HTML 是在 Web 浏览器中显示文档的标准标记语言。然而，Markdown 不必直接向单元格中插入 HTML 标签，它有一套简单的约定，可以解释这些约定以呈现最终的格式化文本。以下部分将描述此语法。

#### 13.2.1 段落和标题

文本段落仅由连续的文本行表示。各个段落由一个或多个空行分隔。
文档可以使用最多六级标题的标题结构化为层次结构。标题由相应数量的井号后跟一个空格和标题文本表示。例如，

```
# Section 1

## Section 1.1

This is the first paragraph of the section called
"Section 1.1" it consists of a few lines of text
and ends with a blank line.

This is the second paragraph of the section.
It is defined by four lines.
These will be merged into a single block of text because
they are not separated by blank lines.

## Section 1.2

And so on...
```

渲染如下：

![](img/7df614eef1330ce1d9472e5f5f680a70_138_0.png)

#### 13.2.2 字体样式

斜体、粗体和下划线字体样式分别通过在文本周围放置一个星号 *、两个星号 ** 和一个下划线字符 _ 来生成。要显示实际的星号或下划线，可能需要通过在其前面加上反斜杠 \ 来转义它，如以下示例所示：

```
In [x]: This is a paragraph of text with a variety of font styles, including *italic*, **bold** and _underlined_. If you want to surround some text with literal asterisks, you have to \*escape them\*.
```

这是一段包含多种字体样式的文本段落，包括 *斜体*、**粗体** 和 _下划线_。如果你想用字面星号包围某些文本，你必须 \*转义它们\*。

#### 13.2.3 项目符号列表和编号列表

项目符号（无序）列表（可以嵌套）用字符 *、- 或 + 中的任何一个表示项目符号。如果列表项由空行分隔并缩进以与同一项中的其他文本对齐，则列表项可以包含多个段落：

```
In [x]: An unordered list:

* Solids
    - Iron
    - Titanium

* Liquids
    - Bromine

        _Note_: Bromine is a reddish-brown liquid, with a melting point of -7.2 °C and a boiling point of 58.8 °C. Its vapor is noticeable even at room temperature.

    - Mercury

        _Note_: Mercury is the only only metallic element that is liquid at standard temperature and pressure.

* Gases
    - Hydrogen
    - Oxygen
    - Chlorine
```

一个无序列表：

- 固体
  - 铁
  - 钛
- 液体
  - 溴
    *注意：溴是一种红棕色液体，熔点为−7.2 °C，沸点为58.8 °C。即使在室温下，其蒸气也清晰可见。*
  - 汞
    *注意：汞是唯一在标准温度和压力下呈液态的金属元素。*
- 气体
  - 氢气
  - 氧气
  - 氯气

有序（编号）列表（也可以嵌套）的生成方式相同，但通过在项目标签后添加数字和句点来标记：

```
##### 操作步骤

1. 用铅笔在TLC板底部上方1.5厘米处画一条细线。
2. 在线上等距离点上样品点。
3. 将溶剂倒入TLC展开缸，深度为1厘米。
4. 将板放入展开缸中，使铅笔线刚好位于溶剂液面上方。
5. 留出足够的时间让TLC斑点展开。
```

##### 操作步骤

1. 用铅笔在TLC板底部上方1.5厘米处画一条细线。
2. 在线上等距离点上样品点。
3. 将溶剂倒入TLC展开缸，深度为1厘米。
4. 将板放入展开缸中，使铅笔线刚好位于溶剂液面上方。
5. 留出足够的时间让TLC斑点展开。

列表项的编号从第一个项目指定的数字开始，后续每个项目递增一；在这些后续项目的标记中可以给出任何数字，但它们不会被使用。

#### 13.2.4 链接

链接可以通过三种方式引入到Markdown单元格中：

##### 内联链接

内联链接在要转换为链接的文本后的圆括号中提供URL，该文本被方括号包围。在Notebook中渲染时，链接文本会带下划线并可点击以导航到该URL。

```
这是一个指向[Project Jupyter网站](https://jupyter.org/)的链接。
```

这是一个指向Project Jupyter网站的链接。

##### 引用链接

引用链接类似，但在要转换为链接的文本后给出一个方括号中的名称。此名称应与文档其他地方的URL关联，语法为 [name]: url。

```
一些免费化学数据资源包括[Wikipedia][wikipedia]、[ChemSpider][chemspider]和[Dortmund Data Bank][ddb]。

[wikipedia]: [https://wikipedia.org]
[chemspider]: [https://chemspider.com]
[ddb]: [http://www.ddbst.com/free-data.html]
```

一些免费化学数据资源包括Wikipedia、ChemSpider和Dortmund Data Bank。

##### 自动链接

如果可点击的文本与链接URL本身相同，只需将URL用尖括号包围即可创建自动链接：

```
我的网站是 <https://scipython.com>。
```

我的网站是 [https://scipython.com](https://scipython.com)。

##### 链接到本地文件

要链接到本地文件系统上的资源，请将文件路径作为URL给出，相对于Notebook目录，并以 `files/` 为前缀。点击链接会在新浏览器标签页中打开，或打开一个对话框提示下载。

```
这是[我的本地文件，data.txt](files/data.txt)
```

这是我的本地文件，data.txt。

##### 字面文本和代码示例

缩进四个空格的Markdown文本在Notebook中会以等宽字体渲染，表示字面文本：

```
这是一个字面文本的示例：

    id  x  y
    1  0  2
    2  1  4
    3  2  8
    4  4  16
```

产生：

这是一个字面文本的示例：

    id  x  y
    1  0  2
    2  1  4
    3  2  8
    4  4  16

通过将字面文本“围栏”在一对三个反引号 ` ``` ` ... ` ``` ` 之间，无需缩进也可以达到相同的效果；这适用于代码示例，其中可以在开头的反引号后指定代码语言；在这种情况下，Jupyter将提供语法高亮：

In [x]: 这是一个代码示例：

```python
# 一个代码示例
import numpy as np
y = np.sin(np.pi / 3)

def display_scaled_y(a):
    print(a * y)
```

这是一个代码示例：

```python
# 一个代码示例
import numpy as np
y = np.sin(np.pi / 3)

def display_scaled_y(a):
    print(a * y)
```

#### 13.2.5 表格

表格在Markdown中用管道字符 `|` 分隔列，行位于单独的行上。可以通过在表头行和表体之间用至少三个破折号的行分隔来表示表头行，如下例所示：

```
| 合金 | 熔点 | 成分 |
| ------ | -------------- | -------------- |
| 菲尔德合金 | 62 °C | Bi (32.5%) / Sn (16.5%) / In (51%) |
| 罗斯合金 | 98 °C | Bi (50%) / Pb (25%) / Sn (25%) |
| 伍德合金 | 70 °C | Bi (50%) / Pb (26.7%) / Sn (13.3%) / Cd (10%) |
| 塞罗安全合金 | 74 °C | Bi (42.5%) / Pb (37.7%) / Sn (11.3%) / Cd (8.5%) |
```

| 合金 | 熔点 | 成分 |
| :--- | :--- | :--- |
| 菲尔德合金 | 62 °C | Bi (32.5%) / Sn (16.5%) / In (51%) |
| 罗斯合金 | 98 °C | Bi (50%) / Pb (25%) / Sn (25%) |
| 伍德合金 | 70 °C | Bi (50%) / Pb (26.7%) / Sn (13.3%) / Cd (10%) |
| 塞罗安全合金 | 74 °C | Bi (42.5%) / Pb (37.7%) / Sn (11.3%) / Cd (8.5%) |

在原始Markdown中，列不必对齐，但每行必须有相同数量的列。可以在分隔表头和表体的行中使用冒号来将列文本左对齐（`|:-|`）、居中（`|:-:|`）或右对齐（`|-:|`）：

```
| 核素 | 质量 /Da | 核自旋 | 天然丰度 |
|:--------|:---------:|:------------:|:------------------|
|$^{46}$Ti | 45.953 | 0 | 0.0825 |
|$^{47}$Ti | 46.952 | 5/2 | 0.0744 |
|$^{48}$Ti | 47.948 | 0 | 0.7372 |
|$^{49}$Ti | 48.948 | 7/2 | 0.0541 |
|$^{50}$Ti | 49.945 | 0 | 0.0518 |
```

| 核素 | 质量 /Da | 核自旋 | 天然丰度 |
|:--------|:---------:|:------------:|:------------------|
| $^{46}$Ti | 45.953 | 0 | 0.0825 |
| $^{47}$Ti | 46.952 | 5/2 | 0.0744 |
| $^{48}$Ti | 47.948 | 0 | 0.7372 |
| $^{49}$Ti | 48.948 | 7/2 | 0.0541 |
| $^{50}$Ti | 49.945 | 0 | 0.0518 |

#### 13.2.6 图像和视频

指向图像和其他媒体文件的链接与普通链接的工作方式相同（可以是内联链接或引用链接），但前面要加一个感叹号 `!`。感叹号和链接URL之间的方括号中的文本充当*替代文本*：为屏幕阅读器软件提供的资源替代描述，允许视力障碍用户与资源交互。

```
![COVID-19病毒刺突受体结合域与中和抗体复合物的结构](files/spike-receptor.png)
图13.3：COVID-19病毒刺突受体结合域与中和抗体复合物的结构（全球蛋白质数据库条目7BZ5，作者Y. Wu, J. Qi and F. Gao）。
```

![](img/7df614eef1330ce1d9472e5f5f680a70_145_0.png)

图13.3 COVID-19病毒刺突受体结合域与中和抗体复合物的结构（全球蛋白质数据库条目7BZ5，作者Y. Wu, J. Qi and F. Gao）。

视频链接必须使用HTML5 `<video>` 标签，但请注意并非所有浏览器都支持所有视频格式。例如，

```html
<video controls style="width: 500px; margin: 0 auto; display: block;" src="files/reaction-animated.mp4" />
```

构成图像、视频和其他本地链接内容的数据并未*嵌入*到notebook文档本身中：分发notebook时必须提供这些文件。

## 14 LaTeX

### 14.1 使用LaTeX进行数学排版

LaTeX（有时写作LATEX）是一个用于准备科学和技术文档的免费软件系统，具有以清晰一致的方式排版数学的强大功能。

数学方程可以在Jupyter Markdown单元格中以LaTeX格式编写，并使用JavaScript库MathJax进行渲染。要与文本内联出现的方程用单个美元符号分隔；独立出现的“显示”方程用双美元符号表示：

```
In [x]: 内联方程出现在文本句子中，如函数定义 $f(\theta) = \sin(\theta)$；显示方程在文本行之间独占一行：
$$\sum_{i=1}^n i = \frac{n(n+1)}{2}.$$
```

> 内联方程出现在文本句子中，如函数定义 $f(\theta) = \sin(\theta)$；显示方程在文本行之间独占一行：
> $$\sum_{i=1}^n i = \frac{n(n+1)}{2}.$$

除了在Notebook单元格中表示数学公式外，本书还依赖LaTeX来适当地标注Matplotlib绘图和图表。

本节将广泛概述在Jupyter Notebook中使用LaTeX标记数学的方法；下一节（14.2）将详细介绍使用mhchem包渲染化学方程式和反应。

#### 14.1.1 基本语法

LaTeX 用于表示数学表达式的基本语法可以概括为几个原则。

##### 命令与符号

以下数学符号可以在标准的西方键盘上找到，可以直接输入到公式中。

+ - = < > / : [ ] ( ) ! ' |

希腊字母、符号和大多数常见的数学函数表示为命名命令，前面加一个反斜杠，例如，`\alpha`、`\cos` 和 `\sum`。更重要符号的命令在表 14.1 中给出，而表 14.2 和 14.3 列出了希腊字母命令，表 14.4 列出了一些常见的数学函数。

表 14.1 基本的 LaTeX 关系符和运算符

| \le, \leq | ≤ | \ge, \geq | ≥ |
| \neq | ≠ | \ll | ≪ |
| \gg | ≫ | \approx | ≈ |
| \propto | ∝ | \equiv | ≡ |
| \sim | ∼ | \simeq | ≃ |
| \pm | ± | \mp | ∓ |
| \times | × | \cdot | · |
| \oplus | ⊕ | \otimes | ⊗ |
| \ominus | ⊖ | \circ | ◦ |
| \hbar | ℏ | \ell | ℓ |
| \infty | ∞ | \dagger | † |
| \partial | ∂ | \nabla | ∇ |
| \Re | ℜ | \Im | ℑ |
| \parallel | ∥ | \perp | ⊥ |
| \forall | ∀ | \exists | ∃ |
| \rightarrow | → | \Rightarrow | ⇒ |
| \rightleftharpoons | ⇌ | \leftrightharpoons | ⇌ |

表 14.2 小写希腊字母

| α | \alpha | β | \beta | γ | \gamma | δ | \delta |
| ϵ | \epsilon | ε | \varepsilon | ζ | \zeta | η | \eta |
| θ | \theta | ϑ | \vartheta | ι | \iota | κ | \kappa |
| λ | \lambda | μ | \mu | ν | \nu | ξ | \xi |
| o | o | π | \pi | ϖ | \varpi | ρ | \rho |
| ϱ | \varrho | σ | \sigma | ς | \varsigma | τ | \tau |
| υ | \upsilon | ϕ | \phi | φ | \varphi | χ | \chi |
| ψ | \psi | ω | \omega | | | | |

表 14.3 大写希腊字母。本表中未列出的字母与其拉丁字母对应，例如，大写希腊字母 $\alpha$ 是 A

| Γ | \Gamma | Δ | \Delta | Θ | \Theta | Λ | \Lambda |
|---|---|---|---|---|---|---|---|
| Ξ | \Xi | Π | \Pi | Σ | \Sigma | Υ | \Upsilon |
| Φ | \Phi | Ψ | \Psi | Ω | \Omega | | |

表 14.4 一些常见的数学函数

| arccos | \arccos | arcsin | \arcsin | arctan | \arctan | cos | \cos |
|---|---|---|---|---|---|---|---|
| cosh | \cosh | cot | \cot | coth | \coth | csc | \csc |
| det | \det | dim | \dim | exp | \exp | inf | \inf |
| lim | \lim | ln | \ln | log | \log | max | \max |
| min | \min | sec | \sec | sin | \sin | sinh | \sinh |
| tan | \tan | tanh | \tanh | | | | |

如果您在本章中没有找到所需的符号，有许多有用的在线资源可以提供帮助。对于离线参考，官方且免费的“综合 LaTeX 符号列表”（PDF 格式）值得下载（从 http://tug.ctan.org/info/symbols/comprehensive/symbols-a4.pdf）。网站 https://detexify.kirelabs.org/classify.html 允许用户绘制所需符号的大致形状，并建议可能的匹配项。请注意，其中一些建议需要额外的 LaTeX 包，并且在 Jupyter Notebook 中可能默认不可用。

##### LaTeX 源代码中的空白

空白由 LaTeX 引擎本身处理，除了在需要分隔命令的地方外，在源代码中没有效果；例如，`$a+b$` 和 `$a + b$` 的排版结果相同，均为 `$a + b$`，但 `$\alpha + \beta$` 中 alpha 和 + 之间的空格是必需的。

##### 指数和下标

插入符号 `^` 表示后面的符号应上移：即设置为上标（例如，作为指数）。下划线符号 `_` 表示后面的符号应下移：即设置为下标（例如，作为变量的索引）。

当指数和下标组合时，它们会被智能地设置：`$a_i^2$` 显示为 `$a_i^2$`。

##### 花括号

构成数学表达式必要部分或需要一起排版的公式部分被分组在花括号内。例如，`y^2n` 产生 `$y^2n$`，而 `y^{2n}` 产生 `$y^{2n}$`。

##### 字体样式

直接输入的非数字文本默认以斜体字体显示，这是数学排版中的普遍做法。因此，最好使用适当的 LaTeX 命令来实现公式的正确渲染。例如，`$sin(x)$` 渲染为 `$sin(x)$`——这里，最好使用 `$\sin(x)$` 来获得结果 `$\sin(x)$`。

如果您需要一串字符以直立（罗马）字体输出，请使用 `\mathrm` 命令：`$\mathrm{lcm(4, 6)}$` 产生 `$\mathrm{lcm(4, 6)}$`。对于较长的直立文本序列，可以同样使用 `\text`：区别在于，`\mathrm` 命令内的空格会被忽略，而 `\text` 中的空格会被保留。比较：

```
$$
V(x) = 0 \mathrm{for all} x
$$
```

$V(x) = 0\mathrm{forall}x$

与：

```
$$
V(x) = 0 \text{ for all } x
$$
```

$V(x) = 0 \text{ for all } x$

##### 分数

`\frac` 命令生成分数，接受两个参数：分子和分母表达式。行内分数以稍小的字体渲染，以更好地匹配周围文本：`$\frac{x}{2}$` 产生 `$\frac{x}{2}$`，而

```
$$
\frac{x}{2}
$$
```

产生：

$\frac{x}{2}$

分数可以嵌套到任何合理的深度：

```
$$
H = \frac{2}{\frac{1}{x_1} + \frac{1}{x_2}}
$$
```

渲染为：

![](img/7df614eef1330ce1d9472e5f5f680a70_150_0.png)

##### 根号

“根号”表示法中的平方根由 `\sqrt` 命令生成：例如，`$$\frac{1}{\sqrt{x+1}}$$` 产生：

![](img/7df614eef1330ce1d9472e5f5f680a70_150_1.png)

对于不同指数的根，使用 `\sqrt[n]{x}` 表示法；例如，对于立方根：`$\sqrt[3]{8}$` 给出 `$\sqrt[3]{8}$`。这种使用方括号表示可选参数的用法在 LaTeX 中非常常见。

##### 求和、乘积和积分

求和、乘积和积分符号的命令分别是 `\sum`、`\prod` 和 `\int`。上下限是可选的，使用上标和下标表示。例如，`$$\int_0^2 x^2 dx = \frac{8}{3}$$` 得到：

![](img/7df614eef1330ce1d9472e5f5f680a70_150_2.png)

##### 括号

常规括号（方括号或圆括号）可以直接插入到 LaTeX 源代码中，但它们不会自动调整大小以匹配所包围的表达式：`$$(\frac{1}{x})$$` 给出

![](img/7df614eef1330ce1d9472e5f5f680a70_150_3.png)

要强制括号以匹配的大小渲染，请使用 `\left( ... \right)` 语法：`$$\left( \frac{1}{x} \right)$$`：

![](img/7df614eef1330ce1d9472e5f5f680a70_150_4.png)

表 14.5 用于各种矩阵表达式的 LaTeX 环境

| 无括号 | \begin{matrix} -1 & 0 & 2 \\ z & y & z \end{matrix} | $\begin{matrix} -1 & 0 & 2 \\ z & y & z \end{matrix}$ |
| 圆括号 | \begin{pmatrix} -1 & 0 & 2 \\ z & y & z \end{pmatrix} | $\begin{pmatrix} -1 & 0 & 2 \\ z & y & z \end{pmatrix}$ |
| 方括号 | \begin{bmatrix} -1 & 0 & 2 \\ z & y & z \end{bmatrix} | $\begin{bmatrix} -1 & 0 & 2 \\ z & y & z \end{bmatrix}$ |
| 竖线，例如行列式 | \begin{vmatrix} -1 & 0 & 2 \\ z & y & z \end{vmatrix} | $\begin{vmatrix} -1 & 0 & 2 \\ z & y & z \end{vmatrix}$ |

其他括号和模符号可以同样使用，例如，`\left[ ... \right]` 和 `\left| ... \right|`，但花括号（大括号）必须转义：`\left\{ ... \right\}`。

##### 向量

向量量可以用 `\vec` 命令在符号上方加箭头书写，用 `\boldsymbol` 加粗，或用 `\underline` 加下划线。例如，`$$\vec{r}, \boldsymbol{r}, \underline{r}$$`：

$\vec{r}, \boldsymbol{r}, \underline{r}$

##### 矩阵

标记矩阵最简单的方法是根据所需的括号类型使用矩阵环境 `\matrix`、`\pmatrix`、`\bmatrix` 或 `\vmatrix`，如表 14.5 所示。矩阵的行用双反斜杠 `\\` 分隔，列用与号 `&` 分隔。

##### 微调

LaTeX 处理器通常能很好地将元素放置在需要的位置，以清晰、美观的方式排版格式化的数学内容。然而，有时需要通过调整间距或自定义字体大小来帮助它。

水平间距可以用表 14.6 中给出的命令控制，以 *quad*（当前字体中大写字母 M 的宽度）的分数表示。

表 14.6 LaTeX 间距命令：一个 quad 是大写字母 M 的宽度

| 命令 | 间距 |
|---|---|
| \! | $-\frac{3}{18}$ 个 quad |
| \, | $\frac{3}{18}$ 个 quad |
| \: | $\frac{4}{18}$ 个 quad |
| \; | $\frac{5}{18}$ 个 quad |
| \quad | 1 个 quad |
| \qquad | 2 个 quads |

字体大小命令 `\displaystyle` 和 `\textstyle` 可用于强制将字体大小设置为显示公式或行内公式所使用的大小。这些命令不接受任何参数：它们会一直应用，直到遇到另一个大小命令。一个常见的用途是当显示分数太大时。作为这些微调技术的示例，比较这些显示公式：

```
$$
\frac{1}{2}\int\int_D x^2 + y^2 \mathrm{d}x\mathrm{d}y
$$
```

$$\frac{1}{2} \int \int_D x^2 + y^2 \mathrm{d}x\mathrm{d}y$$

与

```
$$
\textstyle \frac{1}{2} \displaystyle \int\!\!\!\int_D x^2 + y^2 \, \mathrm{d}x\,\mathrm{d}y
$$
```

$$\frac{1}{2} \iint_D x^2 + y^2 \, \mathrm{d}x \, \mathrm{d}y$$

这里，积分通过负间距被拉近，微分通过额外的薄空格稍微分开。分数 `$\frac{1}{2}$` 通过 `\textstyle` 降低到行内字体大小，这使其看起来稍好一些。

#### 14.1.2 单位

本书遵循国际纯粹与应用化学联合会（IUPAC）标准文件《物理化学中的量、单位和符号》（即“绿皮书”）¹ 中的建议。一个*物理量*，$Q$，被视为一个*数值*，$Q$，与一组*单位*，$[Q]$ 的乘积：

$Q = Q [Q]$。 (14.1)

除极少数例外，表示物理量的符号采用斜体文本（在 LaTeX 数学环境中，这本来就是默认设置），而单位应使用罗马（直立）字体。例如，

$p = 101.325 \text{ kPa}$

然而，那些本身不是物理量或数字（例如，索引）而是标签的下标和上标，则以罗马文本打印。即，

$p_{\text{atm}} = 101.325 \text{ kPa}$

但

$C_V = 15.26 \text{ J K}^{-1} \text{ mol}^{-1}$

以及

$p_i = 0.521 \text{ bar}$。

用于物理量的名称或符号并不意味着任何特定的单位使用：单位必须始终明确指定。

单位本身在本书中大部分使用指数表示法表示。即，kJ mol$^{-1}$ 而不是 kJ/mol。这种惯例消除了多个倒数单位可能带来的任何歧义（例如，我们使用 J K$^{-1}$ mol$^{-1}$ 而不是有歧义的 J/K/mol 或难看的 J/(K.mol)）。单位与数值之间用单个空格分隔（在 LaTeX 中必须明确指定为 \;），单位的各部分之间用 \, 空格分隔：

```
$$
E = 10 \; \mathrm{kJ\,mol^{-1}}
$$
```

产生：

$E = 10 \text{ kJ mol}^{-1}$

在提供物理量的值时，特别是在数值表中，使用称为*量纲演算*的方法很有帮助：这将方程 14.1 视为一个真正的代数方程，可以为了方便而重新排列。在此惯例下，以下表达式是等价的：

$p_{\text{atm}} = 101.325 \text{ kPa}$
$p_{\text{atm}}/\text{kPa} = 101.325$

在表格和图表坐标轴中，有时会提取出 10 的幂次并包含在标签中。例如，表 14.8 中的值是无量纲数，需要使用表头来解释为物理量。例如，此表第二列的第一个值 1.667 等于 $10^3$ K/$T$：即，量 $1/T = 1.667 \times 10^{-3}$ K$^{-1}$。这种方法还有一个优点，就是能很好地处理对数：$\ln(k/\text{cm}^3 \text{ mol}^{-1} \text{ s}^{-1}) = -2.005$ 清楚地表明，物理量 $k$ 除以其声明的单位后得到的数值，其自然对数为 $-2.005$。即，$k = e^{-2.005} \text{ cm}^3 \text{ mol}^{-1} \text{ s}^{-1} = 0.1347 \text{ cm}^3 \text{ mol}^{-1} \text{ s}^{-1}$。

表 14.8 阿伦尼乌斯图数据示例

| T /K | 10³ K/T | k /cm³ mol⁻¹ s⁻¹ | ln(k/cm³ mol⁻¹ s⁻¹) |
|---|---|---|---|
| 600 | 1.667 | 0.1347 | −2.005 |
| 650 | 1.538 | 0.1572 | −1.850 |
| 750 | 1.333 | 0.2012 | −1.604 |

### 14.2 化学方程式

上面介绍的 LaTeX 命令和环境可用于标记化学式和方程式，但确保元素符号为罗马字体并将下标和上标用花括号括起来可能很繁琐。例如，铬酸根离子 CrO₄²⁻(aq) 需要以下源代码：

```
$$
\mathrm{CrO_4^{2-}(aq)}
$$
```

可以使用 mhchem 宏包来简化此操作。然而，在 Jupyter Notebook 中，必须首先通过运行包含以下内容的 Markdown 单元格将其包含在文档中：

```
$$\require{mhchem}$$
```

这告诉渲染 Notebook Markdown 内容的软件，必须使用 mhchem 宏包来解释 \ce{...} 命令中的指令。有了这个设置，公式可以在很大程度上无需额外的花括号和显式调用 \mathrm 来指定：

```
$$
\ce{CrO4^2-(aq)}
$$
```

请注意，\ce{...} 仅在数学环境中有效，即由 $（内联内容）或 $$（块内容）分隔。
整个化学反应可以设置在单个 \ce{...} 命令中，使用 -> 和 <=> 分别表示反应箭头和平衡符号：

```
$$
\ce{W^74+ + e- -> W^73+}
$$
```

产生：

W⁷⁴⁺ + e⁻ → W⁷³⁺

表 14.9 使用 mhchem 标记化学反应的示例

| 标记源 | 结果 |
|---|---|
| \ce{^209_83Bi} | $^{209}_{83}\text{Bi}$ |
| \ce{CuSO4 .5H2O} | $\text{CuSO}_4 \cdot 5\text{H}_2\text{O}$ |
| \ce{Ph-OH} | $\text{Ph-OH}$ |
| \ce{H2C=O} | $\text{H}_2\text{C=O}$ |
| \ce{HC#CH} | $\text{HC}\equiv\text{CH}$ |
| \ce{CO(g) + H2O(g) <=> CO2(g) + H2(g)} | $\text{CO(g)} + \text{H}_2\text{O(g)} \rightleftharpoons \text{CO}_2\text{(g)} + \text{H}_2\text{(g)}$ |
| \ce{2O3(g) <=>> 3O2(g)} | $2\text{O}_3\text{(g)} \rightleftharpoons 3\text{O}_2\text{(g)}$ |
| \ce{N2(g) + O2(g) <=>> 2NO(g)} | $\text{N}_2\text{(g)} + \text{O}_2\text{(g)} \rightleftharpoons 2\text{NO(g)}$ |
| \ce{AgNO3 + KCl -> AgCl v + KNO3} | $\text{AgNO}_3 + \text{KCl} \longrightarrow \text{AgCl} \downarrow + \text{KNO}_3$ |
| \ce{2Al + 2NaOH + 2H2O -> 2NaAlO2 + 3H2 ^} | $2\text{Al} + 2\text{NaOH} + 2\text{H}_2\text{O} \longrightarrow 2\text{NaAlO}_2 + 3\text{H}_2 \uparrow$ |
| \ce{Alcohol ->[\ce{KMnO4}] Acid} | $\text{Alcohol} \xrightarrow{\text{KMnO}_4} \text{Acid}$ |
| \ce{2KClO3(s) ->[][\Delta] 3O2(g) + 2KCl(s)} | $2\text{KClO}_3\text{(s)} \xrightarrow{\Delta} 3\text{O}_2\text{(g)} + 2\text{KCl(s)}$ |
| \ce{$n$C2H4 -> (CH2CH2)_{$n$}} | $n\text{C}_2\text{H}_4 \longrightarrow (\text{CH}_2\text{CH}_2)_n$ |
| \ce{A <=>[\alpha][\beta] B} | $\text{A} \underset{\beta}{\overset{\alpha}{\rightleftharpoons}} \text{B}$ |

```
$$
\ce{ Cr207^2- + 14H+ + 6e- -> 2Cr^3+ + 7H2O }
$$
```

得到

$$\text{Cr}_2\text{O}_7^{2-} + 14\text{H}^+ + 6\text{e}^- \longrightarrow 2\text{Cr}^{3+} + 7\text{H}_2\text{O}$$

mhchem 宏包的更多使用示例见表 14.9。

### 14.3 示例

#### E14.1

##### 问题

在 298 K 碱性条件下，$\text{ClO}_4^-$ (aq) 还原为 $\text{ClO}_3^-$ (aq) 的标准电极电势为 0.37 V。在酸性条件下，为 1.20 V。利用此信息推导水的自电离常数 $K_{\text{w}}$ 及其十进制负对数 $\text{p}K_{\text{w}}$ 的值。

##### 解答

```
$\require{mhchem}$
```

```
$$
\ce{ClO4^{\-}(aq) + H2O(l) + 2e- -> ClO3^{\-}(aq) + 2OH^{\-}(aq)}
$$
```

$\ce{ClO4^{-}(aq) + H2O(l) + 2e^{-} -> ClO3^{-}(aq) + 2OH^{-}(aq)}$

在酸性条件下（$E^{\ominus} = 1.20$ V）：

```
$$
\ce{ClO4^{\-}(aq) + 2H^{\+}(aq) + 2e- -> ClO3^{\-}(aq) + H2O(l)}
$$
```

$\ce{ClO4^{-}(aq) + 2H^{+}(aq) + 2e^{-} -> ClO3^{-}(aq) + H2O(l)}$

一个由第一个半电池置于右侧、第二个半电池置于左侧构成的电池，其常规电池反应为：

```
$$
\ce{2H2O(l) -> 2OH^{\-}(aq) + 2H^{\+}(aq)}
$$
```

$2\ce{H2O(l) -> 2OH^{-}(aq) + 2H^{+}(aq)}$

该电池的标准电动势为：

```
Estd = 0.37 - 1.20
Estd
```

```
-0.83
```

即，$E^{\ominus} = -0.83$ V。相应的标准摩尔吉布斯自由能变化为：

```
import numpy as np

# 法拉第常数 (C.mol-1) 和气体常数 (J.K-1.mol-1)
F, R = 96485, 8.314
# 温度，K
T = 298
DrG_std = -F * Estd
DrG_std
```

```
80082.55
```

即，$\Delta_{\mathrm{r}} G_{\mathrm{m}}^{\ominus}=80.08 \mathrm{~kJ} \mathrm{~mol}^{-1}$。水的自电离常数（离子积）是上述电池反应的平衡常数，写作：

$$K_{\mathrm{w}}=\left[\mathrm{OH}^{-}\right]\left[\mathrm{H}^{+}\right]$$

由于浓度非常小，它们可以很好地近似离子活度。这与$\Delta_{\mathrm{r}} G_{\mathrm{m}}^{\ominus}$的关系如下：

$$\Delta_{\mathrm{r}} G_{\mathrm{m}}^{\ominus}=-R T \ln K_{\mathrm{w}}.$$

因此，

```
Kw = np.exp(-DrG_std / R / T)
Kw
```

```
9.168560848141593e-15
```

这个值通常表示为十进制对数的负数（十进制余对数），$pK_{\mathrm{w}}$：

```
pKw = -np.log10(Kw)
pKw
```

```
14.03769882842608
```

即，在298 K时，纯水的$pK_{\mathrm{w}}=14$。

## 15 化学数据库与文件格式

自计算机和互联网在研究和教育中广泛应用以来，人们提出了许多不同的格式来存储和传输化学信息。其中一些格式特定于特定领域，例如蛋白质化学或分子动力学模拟；一些格式在不同程度上编码分子结构；而另一些则仅仅是标识符（指向数据库中记录的引用，该记录可能是公开的，也可能不是）。有些格式仅机器可读；其他格式则（至少部分）人类可读。

本章将总结一些更流行的文件和标识符格式，以及一些可用于搜索和转换它们的在线服务和软件包。

### 15.1 格式

#### 15.1.1 SMILES

简化分子线性输入规范（SMILES）将化学物种表示为简短的纯文本（ASCII）字符串。

-   原子通过其标准元素符号标识，这些符号放在方括号内，例如，[Pt]（对于有机化学中常见的元素的正常使用，方括号是可选的）。
-   在大多数情况下，氢原子无需明确说明：假定它们被添加以满足分子中每个原子的价键要求。例如，C代表甲烷，CH4。自由基和离子有时需要在方括号内提供与原子相连的氢：例如，[CH3]代表甲基自由基，CH3·，[NH4+]代表铵离子，NH4+。
-   键由字符-（单键）、=（双键）和#（三键）表示。如果省略，则假定为单键：例如，CC和C-C都是乙烷CH3CH3的有效表示。
-   化学物种中未共价键合的部分可以用句点（.）表示。例如，氯化钠，[Na+].[Cl-]。

![](img/7df614eef1330ce1d9472e5f5f680a70_160_0.png)

图15.1 乳酸对映体的结构和SMILES表示。

-   环结构通过选择一个原子来断开环，用数字标记它，然后通过使用相同的数字将其“重新连接”到另一个原子来实现。例如，环己烷是C1CCCCC1。吡啶的凯库勒结构可以写成C1=CC=NC=C1或C1=CN=CC=C1。
-   芳香键通过使用:分隔符或将组成原子写成小写来表示。例如，苯可以写成C1:C:C:C:C:C1或c1ccccc1。
-   分支通过在分支基团（或非氢原子）周围使用括号来表示：例如，乙酸可以写成CC(O)=O或CC(=O)O；叔丁醇，(CH3)3COH，写成CC(C)(C)O。
-   双键周围的立体构型可以使用字符\和/可选地指定。例如，Br/C=C\Br和Br/C=C/Br分别是顺式和反式-1,2-二溴乙烯。
-   四面体手性中心的立体化学可以使用符号@和@@来指定，以区分连接到手性中心的第一个键之后的原子或基团的逆时针和顺时针顺序。例如，C[C@H](O)C(=O)O是L-(+)-乳酸：沿着CH3 – C键观察，取代基H、OH和COOH呈逆时针排列；相反，C[C@@H](O)C(=O)O是D-(–)-乳酸（见图15.1）。请注意，在这种情况下，手性碳上的氢必须明确指定，并且取代基的顺序有其他等效的选择。

SMILES字符串中未编码有关原子坐标的信息，尽管这通常可以在许多在线数据库之一中查找（见第15.2节）。更多示例见表15.1。

#### 15.1.2 XYZ

XYZ文件格式（扩展名.xyz）是一个简单且定义宽松的标准，用于指定分子或原子集合（例如，分子动力学模拟中的液体或固体）的几何结构。基本格式包括：

1.  给出原子数*n*的标题行；
2.  另一个标题行（可以是空的），包含标题、文件名或注释；
3.  *n*行，每行至少四列，给出每个原子的位置，包括元素符号和三维原子坐标，单位为Å。使用的坐标系原点未指定，但通常是分子质心。

未给出关于原子连接性的明确信息（尽管通过各种软件包进行额外处理可能能够推断出来）。文件可能包含额外的列，具体取决于其创建方式和用途。对于分子动力学模拟，将不同时间的许多XYZ记录连接到一个（有时非常大的）文件中并不罕见，然后可以将其转换为动画。

表示水的XYZ文件可能采用以下形式：

```
3
Water, H2O
O        0.0000        0.0000        0.1178
H        0.0000        0.7555       -0.4712
H        0.0000       -0.7555       -0.4712
```

这个水分子位于yz平面内，原点在分子质心。

#### 15.1.3 Molfile

广泛使用的MDL Molfile格式（扩展名.mol）由MDL Information Systems创建，用于描述分子中原子的键、连接性和坐标。与SMILES格式一样，如果未明确列出，可以假定氢原子。它是一种纯文本格式，由编码分子属性的数据块组成，如表15.2所述。

例如，这是一个表示水结构的Molfile：

```
Water, H2O
Marvin  01211112152D

  3  2  0  0  0  0            999 V2000
   -0.4125    0.7145    0.0000 H   0  0  0  0  0  0  0  0  0  0  0  0
    0.0000    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
   -0.4125   -0.7145    0.0000 H   0  0  0  0  0  0  0  0  0  0  0  0
  2  1  1  0
  2  3  1  0
M  END
```

**表15.1 一些化学物种的SMILES标识符示例**

| SMILES | 结构 | 名称 |
|---|---|---|
| N#N | N₂ | 分子氮 |
| C(=O)=O | CO₂ | 二氧化碳 |
| CC(C)O | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1e/Isopropanol-2D-skeletal.svg/120px-Isopropanol-2D-skeletal.svg.png" alt="isopropanol" width="50"> | 异丙醇 |
| CC(=O)C | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Acetone-2D-skeletal.svg/120px-Acetone-2D-skeletal.svg.png" alt="acetone" width="50"> | 丙酮 |
| [Ca+2].[F-].[F-] | CaF₂ | 氟化钙 |
| [K+].[O-].[Mn](=O)(=O)=O | KMnO₄ | 高锰酸钾 |
| c1cc2ccccc2cc1 | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0e/Naphthalene-2D-skeletal.svg/120px-Naphthalene-2D-skeletal.svg.png" alt="naphthalene" width="50"> | 萘 |
| C1CC[C@H]([C@@H](C1)Cl)Cl | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5e/Trans-1%2C2-dichlorocyclohexane.svg/120px-Trans-1%2C2-dichlorocyclohexane.svg.png" alt="trans-1,2-dichlorocyclohexane" width="50"> | *反式*-1,2-二氯环己烷 |
| N[C@@H](C)C(=O)O | <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/L-Alanine.svg/120px-L-Alanine.svg.png" alt="L-alanine" width="50"> | L-丙氨酸 |

**表15.2 Molfile格式概述**

| 头部块 | 标题行、文件源名称、时间戳等、注释行 |
|---|---|
| 计数行 | 原子和键的数量；其他信息 |
| 原子块 | x, y, z坐标（单位Å）；元素符号；可选的附加信息 |
| 键块 | 第一个原子的索引，第二个原子的索引；键类型（1、2、3、4分别代表单键、双键、三键和芳香键）；立体化学信息 |
| 属性块 | 附加分子属性：每行一个，作为字符M之后的值和编码属性的字符串 |
| 记录结束 | M END |

头部块包含三行：一个标题、一些相当晦涩的元数据（表明该结构是从某个版本的 Marvin 化学编辑器导出的），以及一个空白的注释行。接下来是“计数行”：11个字段，每个字段长度为三个字符，后面跟着一个长度为六个字符的字段，给出了所使用的 Molfile 格式版本（本例中为 V2000）；只有第一个、第二个和第五个字段值得关注：它们分别给出了原子数（3）、键数（2）以及分子是否具有手性（1 表示是，0 表示否）。

原子块中有三个条目：每行给出了原子坐标（x, y, z）和元素符号。在此示例中，后续字段均为 0，但在某些情况下，这些字段用于表示电荷、同位素、价态等。

键块包含两行：每行对应一个 O – H 键。第一行中，2 1 1 表示原子 2（氧原子）通过单键与原子 1（氢原子）相连。第二行，2 3 1 将氧原子与第二个氢原子（索引 3）连接，同样通过单键。此处的剩余字段为零，但在某些分子中用于表示立体化学（1 表示“楔形”键，6 表示“虚线”键）。

最后，没有用于附加属性的块，M END 表示记录的结束。

作为另一个示例，以下是 L-(+)-乳酸的 Molfile：

```
6  5  0  0  1  0  0  0  0  0999 V2000
    1.2386    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    0.0000   -1.9069    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    3.4989   -1.3961    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    1.1931   -1.3296    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
    2.3338   -2.0259    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
    2.3618   -3.3589    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
  1  4  2  0
  2  4  1  0
  5  3  1  1
  4  5  1  0
  5  6  1  0
M  END
```

在此文件中，头部块完全为空，氢原子被隐式处理。该分子具有手性（由计数行中的标志 1 表示），列出的第三个键（原子 5 和 3 之间的单键）被描述为“楔形”。D-(-)-乳酸在此条目中应为 5 3 1 6。

#### 15.1.4 化学标记语言

化学标记语言是一种基于可扩展标记语言的自描述格式，既可被机器读取，也可被人读取。它具有可移植性，可被多种软件工具读取和生成，并且作为一种开放标准，旨在鼓励互操作性和数据重用。然而，基于 XML 的格式因其不灵活、冗余、冗长甚至不安全而受到批评，并且在过去几年中，其流行度有所下降，转而青睐被认为更“敏捷”的格式。CML 的使用不如 Molfile 广泛，围绕其支持和开发的社区已沉寂近十年。CML 文档由一组嵌套元素（或“标签”）组成，标签和附加数据通过称为属性的键值对关联。单个元素（例如，表示单个原子的元素）可以被赋予一个唯一的 id 属性，该属性可用于在文档的其他地方（例如，在键中）引用它。例如，D-(-)-乳酸的 CML 表示如下：

```xml
<?xml version="1.0"?>
<molecule xmlns="www.xml-cml.org/schema">
  <atomArray>
    <atom id="a1" elementType="O" hydrogenCount="0" x2="1.1503" y2="0.0000"/>
    <atom id="a2" elementType="O" hydrogenCount="1" x2="0.0000" y2="-1.9967"/>
    <atom id="a3" elementType="O" hydrogenCount="1" x2="3.4545" y2="-1.3334"/>
    <atom id="a4" elementType="C" hydrogenCount="0" x2="1.1503" y2="-1.3334"/>
    <atom id="a5" elementType="C" hydrogenCount="1" x2="2.3041" y2="-1.9932">
      <atomParity atomRefs4="a5 a3 a6 a4">1</atomParity>
    </atom>
    <atom id="a6" elementType="C" hydrogenCount="3" x2="2.3041" y2="-3.3267"/>
  </atomArray>
  <bondArray>
    <bond atomRefs2="a1 a4" order="2"/>
    <bond atomRefs2="a2 a4" order="1"/>
    <bond atomRefs2="a5 a3" order="1"/>
    <bond atomRefs2="a4 a5" order="1"/>
    <bond atomRefs2="a5 a6" order="1"/>
  </bondArray>
</molecule>
```

`<atomArray>` 和 `<bondArray>` 元素分别包含有关原子坐标和成键的信息；手性通过使用 `<atomParity>` 元素来支持。¹ 在此示例中，仅给出了二维坐标 x2 和 y2，用于在印刷图形和在线图像中描绘分子；另一种表示法使用属性 x3、y3 和 z3 来给出三维坐标。

#### 15.1.5 InChI 和 InChIKey 标识符

国际化学标识符是一种开放的、基于文本的标准，用于识别和编码有关分子的信息。它最初由国际纯粹与应用化学联合会和美国国家标准与技术研究院开发。原子、它们的连接性、立体化学、同位素组成和电荷在“层”中描述：可解析的字符串，由正斜杠字符 / 分隔，并由前缀字符标识。原则上，InChI 字符串可以由人解释，但对于除最简单分子之外的所有分子，都需要由几种可用软件工具之一进行解析。标准 InChI 字符串以 InChI=1S/ 开头；可以跟随的更重要的层和子层包括：

- 主层
  - 化学式（必需；无前缀）：分子的化学计量组成；
  - 连接（前缀 c）：由它们在化学式中的位置标识的原子之间的键（氢原子除外）；
  - 氢原子（前缀 h）：连接到每个其他原子的氢原子数；
- 电荷层（前缀 q 或某些氢化物的 p）：物种电荷；
- 立体化学层（前缀 b 和 t）：有关双键和四面体立体化学的信息（也支持其他更罕见的立体化学类型）；
- 同位素层（前缀 i）：结构中特定原子的特定同位素（如果相关）。

例如，乙醇的 InChI 字符串是

```
InChI=1S/C2H6O/c1-2-3/h3H,2H2,1H3
```

化学式为 C2H6O，非氢原子被标记为 1 (C)、2 (C) 和 3 (O)。它们之间的连接由层 /c1-2-3 给出。最后，氢层 /h3H, 2H2, 1H3 将三个氢原子连接到原子 1（甲基碳），两个连接到原子 2（另一个碳），一个连接到原子 3（氧）。

异丙醇，CH₃CH(OH)CH₃ 是

```
InChI=1S/C3H8O/c1-3(2)4/h3-4H,1-2H3
```

原子 3（中心碳）与原子 1（一个甲基碳）、原子 2（另一个甲基碳）和原子 4（氧）成键。分支通过在连接层中将原子标识符放在括号中来描述。氢层中允许使用原子标识符范围：/h3-4H, 1-2H3 将一个氢原子连接到原子 3 和 4（氧和中心碳），将三个氢原子连接到原子 1 和 2（甲基碳）。

InChI 标准相当全面，具有许多需要高级知识才能解释的特性，并且对于除最简单的有机分子之外的所有分子，手动生成 InChI 字符串是不切实际的。幸运的是，有许多服务和数据库可以根据需要生成这些字符串。

InChIKey 是完整 InChI 字符串的 27 字符哈希版本，旨在作为化合物的唯一标识符，而不编码有关其组成或结构的任何明确信息。在许多情况下，完整的 InChI 字符串太长，无法轻松用于在线搜索。以图像形式表示的化学结构（例如 PNG 或 GIF 文件）不能用作有用的搜索词，因此开发了 InChIKey 作为在数据库中引用化学物种的实用方法。InChIKey 有三个部分，形式为 XXXXXXXXXXXXXX-YYYYYYYYFV-P：前 14 个字符是主层和 /q（电荷）子层的哈希值，标识化学计量和分子结构；第二部分由八个字符组成，源自其余层的哈希值，后跟一些标识 InChI 版本的字符。最后一个字符表示母体结构的质子化（对某些物种很重要）。通过这种方式，可以从 InChIKey 识别同一分子的不同同位素异构体。

例如，考虑分子 HCl 和 DCl 的 InChIKey：

| 分子 | InChI | InChIKey |
| :--- | :--- | :--- |
| HCl | InChI=1S/ClH/h1H | VEXZGXHMUGYJMC-UHFFFAOYSA-N |
| DCl | InChI=1S/ClH/h1H/i/hD | VEXZGXHMUGYJMC-DYCDLGHISA-N |

通过这种方式，可以从 InChIKey 的第一部分识别分子的所有同位素异构体。

InChIKey 存储在许多在线数据库中，并且存在可以将 InChI 字符串转换为 InChIKey 以及查找 InChIKey 以检索上述其他格式的分子结构的软件工具。

### 15.2 在线服务

有几个免费的在线服务和数据库可以搜索有关化合物的信息，并以多种不同格式返回分子结构。本节总结了其中一些。

#### 15.2.1 维基百科

免费的在线百科全书维基百科包含有关常见化学物质的信息和数据，由志愿者提供和整理。大多数对常见俗名的搜索都会解析到分子的单个页面，侧边栏列出了重要的标识符和化学性质。例如，搜索 CH3COOH、CH3CO2H 和 ethanoic acid 都会解析到标题为 *Acetic acid* 的页面；搜索 C2H4O2 会得到一个页面列出了具有该化学计量式的分子页面链接，包括乙酸。

许多维基百科的化学物质页面除了包含指向外部数据库条目的链接外，还包含SMILES、InChI和InChIKey标识符。通常，诸如摩尔质量、密度、熔点、沸点、pKₐ、热容、标准摩尔生成焓等性质也可获取。

一些数量有限（且有些兼收并蓄）的物质拥有专门且更全面的数据页面（参见[https://en.wikipedia.org/wiki/Category:Chemical_data_pages](https://en.wikipedia.org/wiki/Category:Chemical_data_pages)获取列表）。

#### 15.2.2 ChemSpider

ChemSpider ([www.chemspider.com](http://www.chemspider.com)) 是由英国皇家化学学会拥有和维护的分子在线数据库。在撰写本文时，它包含超过1亿个结构，其中许多是通过众包贡献从其他数据库获取的。可以按名称（包括系统名称、同义词、商品名和替代的、俗名）、化学式、SMILES字符串、InChI字符串和InChIKey搜索物种。返回的数据包括质量、结构图像（静态二维形式和可交互、可旋转的三维表示）、替代名称（包括多种语言的名称）、化学和物理性质，在某些情况下还包括红外光谱、紫外/可见光谱和质子核磁共振谱。

保存结构会生成一个MDL Molfile（参见第15.1.3节），通常附带结构数据文件（SDF）格式的补充数据（一个附加了一些额外信息的Molfile）。

ChemSpider拥有一个应用程序编程接口（API），允许从代码执行搜索，而无需在网页浏览器中手动查询和下载数据库。ChemSpiPy是一个用于访问ChemSpider API的流行Python库；这是本章末尾示例E15.1的主题。

#### 15.2.3 PubChem

PubChem ([https://pubchem.ncbi.nlm.nih.gov/](https://pubchem.ncbi.nlm.nih.gov/)) 是由美国国立卫生研究院（NIH）维护的大型物质数据库，包括化学化合物。除了标识符和性质外，还可以多种格式下载结构信息，包括Molfile / SDF和JSON。请注意，提供的XML格式基于PubChem自己的XML模式，与CML完全不同。

#### 15.2.4 NIST

美国国家标准与技术研究院（NIST）在线化学手册，位于[https://webbook.nist.gov/chemistry/](https://webbook.nist.gov/chemistry/)，包含多种化合物的热力学、光谱学和其他性质的数据。搜索界面允许按化学式、名称、InChI、InChIKey甚至通过上传Molfile进行查询。

数据通常来自多个来源，通常包含不确定度，但没有API，并且应注意阅读每个条目附带的注释，因为在许多情况下，同一物理量会呈现多个值（有时在不同温度下）。热化学数据分为*气相*和*凝聚相*数据，还应注意为给定应用选择正确的数据集。

### 15.3 示例

#### E15.1

##### ChemSpiPy与ChemSpider API

ChemSpiPy是一个Python库，允许访问ChemSpider应用程序编程接口（API）。Python脚本可以使用它通过互联网查询ChemSpider服务来检索有关化学物种的信息，并自动导入数据，而无需访问ChemSpider网站本身。

在撰写本文时，访问ChemSpider API每月最多1000次查询是免费的。需要在英国皇家化学学会开发者网站注册一个账户并拥有一个有效的API密钥。

首先，在https://developer.rsc.org/accounts/create注册并激活一个账户。登录后，下拉您的电子邮件地址并选择“Apps”：从这个页面，您可以创建一个新的App（随意命名），然后点击标有“ADD KEY”的按钮。要添加的密钥，在撰写本文时，名为“Compounds v1 (Trial)”：这将授予您一个API密钥，其形式是一串32个看似随机的字母和数字。这充当一个令牌，用于向ChemSpider服务标识您。

本示例使用一个名为ChemSpiPy的Python库，可以使用包管理器（如Anaconda附带的）或从命令行使用pip安装：

```
pip install chemspipy
```

要使用它，首先导入ChemSpiPy库：

```
from chemspipy import ChemSpider
```

使用密钥创建一个ChemSpider对象并连接到API：

```
cs = ChemSpider('<INSERT YOUR 32-CHARACTER KEY HERE>')
```

ChemSpider中的每种物质都有其唯一的ID，知道这个ID后，可以检索相应的Compound对象：

```
c = cs.get_compound(171)  # 171是乙酸
```

```
c
```

![](img/7df614eef1330ce1d9472e5f5f680a70_169_0.png)

c对象包含该化合物的许多有用数据和标识符：

```
common_name = c.common_name
formula = c.molecular_formula
M = c.molecular_weight
inchi = c.inchi
inchikey = c.inchikey
smiles = c.smiles

print('Common name:', common_name)
print('Molecular formula:', formula)
print(f'Molecular weight: {M} g.mol-1')
print('InChI:', c.inchi)
print('InChIKey:', c.inchikey)
print('SMILES:', c.smiles)
```

```
Common name: Acetic acid
Molecular formula: C_{2}H_{4}O_{2}
Molecular weight: 60.052 g.mol-1
InChI: InChI=1S/C2H4O2/c1-2(3)4/h1H3,(H,3,4)
InChIKey: QTBSBXVTEAMEQO-UHFFFAOYSA-N
SMILES: CC(=O)O
```

该分子结构的2D和3D Molfile均可获取：

```
mol_2d = c.mol_2d
print(mol_2d)
```

```
ACD/Labs04281710402D

  4  3  0  0  0  0  0  0  0  0  1 V2000
    1.1482    0.0000    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    0.0000   -1.9973    0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
    1.1482   -1.3300    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
    2.3010   -1.9973    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
1  3  2  0  0  0  0
2  3  1  0  0  0  0
3  4  1  0  0  0  0
M  END
```

```
mol_3d = c.mol_3d
print(mol_3d)
```

```
176

Marvin  12300703363D

8  7  0  0  0  0  0  0  0  0  999 V2000
    1.3733    0.7283   -0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
   -0.4454    1.7645   -0.0000 O   0  0  0  0  0  0  0  0  0  0  0  0
   -0.5806   -0.5463   -0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
    0.1495    0.6974   -0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
   -1.2111   -0.6068    0.8883 H   0  0  0  0  0  0  0  0  0  0  0  0
   -1.2111   -0.6068   -0.8883 H   0  0  0  0  0  0  0  0  0  0  0  0
    0.0879   -1.4100    0.0000 H   0  0  0  0  0  0  0  0  0  0  0  0
    1.8376   -0.0203   -0.0000 H   0  0  0  0  0  0  0  0  0  0  0  0
1  4  1  0  0  0  0
1  8  1  0  0  0  0
2  4  2  0  0  0  0
3  4  1  0  0  0  0
3  5  1  0  0  0  0
3  6  1  0  0  0  0
3  7  1  0  0  0  0
M  END
$$$$
```

当然，很可能您不知道ChemSpider ID。在这种情况下，可以像在网站上一样按化合物名称搜索数据库。搜索是异步执行的，这意味着它在后台进行，而您的其余Python代码继续运行。这就是为什么查询的直接结果将报告为Results(Created)：搜索对象已创建但尚未处理，也没有返回任何结果。

```
res = cs.search('tryptophan')
res
```

```
Results(Created)
```

搜索通常不会花费很长时间（在大多数情况下大约一秒钟），其状态可以直接检查：

```
res.status
```

```
'Complete'
```

可能的状态有Created、Failed、Unknown、Suspended和Complete。搜索结果在search.Results容器对象中返回：

```
res
```

```
Results([Compound(1116), Compound(6066), Compound(8707)])
```

找到了三个匹配的化合物，ID分别为1116、6066和8707。Results对象可以迭代和索引：

```
for c in res:
    print(f'{c.csid}: {c.common_name}, {c.molecular_formula}')

res[1]
```

```
1116: DL-Tryptophan, C_{11}H_{12}N_{2}O_{2}
6066: L-Tryptophan, C_{11}H_{12}N_{2}O_{2}
8707: D-(+)-tryptophan, C_{11}H_{12}N_{2}O_{2}
```

![](img/7df614eef1330ce1d9472e5f5f680a70_171_0.png)

这三个化合物是氨基酸色氨酸，分别被视为外消旋混合物（1116）和其两种光学异构体的纯形式（6066和8707）。

也可以按化学式、SMILES字符串、InChI字符串和InChIKey进行搜索。在撰写本文时，其语法略有不同，且过程不如按化合物名称搜索直接。函数filter_formula、filter_smiles、filter_inchi和filter_inchikey返回一个查询ID，一个代表搜索的令牌，随后可以传递给进一步的函数filter_status和filter_results，如下所示：

```
qid = cs.filter_formula('C6H14')
qid
```

```
'dba38d65-f690-4649-915a-16c3ee006968'
```

## 15 化学数据库与文件格式

```python
cs.filter_status(qid)
```

```python
{'count': 6, 'message': '', 'status': 'Complete'}
```

`filter_status` 返回了一个字典，表明搜索已完成，并且有六个化合物与搜索的分子式匹配。

```python
res = cs.filter_results(qid)
res
```

```python
[6163, 6340, 7010, 7604, 7767, 4956268]
```

这是一个与搜索匹配的化合物对应的 ChemSpider ID 列表。要检索化合物对象本身，请按如下方式调用 `get_compounds`：

```python
# cs.get_compounds 接受一个 ChemSpider ID 列表，并检索每个 ID 对应的
# Compound 对象。
compounds = cs.get_compounds(res)
compounds
```

```python
[Compound(6163),
Compound(6340),
Compound(7010),
Compound(7604),
Compound(7767),
Compound(4956268)]
```

```python
for c in compounds:
    print(f'{c.common_name:>32}: {c.smiles}')
```

```python
2,2-Dimethylbutane: CCC(C)(C)C
Diisopropyl: CC(C)C(C)C
3-Methylpentane: CCC(C)CC
isohexane: CCCC(C)C
Hexane: CCCCCC
Ethylene - isobutane (1:1): CC(C)C.C=C
```

```python
# 我们也可以通过索引访问化合物列表：
c = compounds[2]    # 3-Methylpentane
c
```

![](img/7df614eef1330ce1d9472e5f5f680a70_172_0.png)

### 15.3 示例

解析 SMILES 字符串、InChI 字符串和 InChIKeys 是类似的。通常，它们只代表单一物种，因此 Results 序列的长度为 1：

```python
qid = cs.filter_smiles('clccoc1')
res = cs.filter_results(qid)
res
```

```python
[7738]
```

```python
c = cs.get_compound(res[0])
print(f'{c.common_name}, {c.molecular_formula}: {c.molecular_weight} g.mol-1')
c
```

```python
qid = cs.filter_inchikey('CZMRCDWAGMRECN-UGDNZRGBSA-N')
res = cs.filter_results(qid)
res
```

```python
c = cs.get_compound(res[0])
print(f'{c.common_name}:, {c.molecular_formula}, {c.molecular_weight} g.mol-1')
c
```

```python
Sucrose:, C_{12}H_{22}O_{11}, 342.2965 g.mol-1
```

![](img/7df614eef1330ce1d9472e5f5f680a70_173_0.png)

结果中可能仍然存在歧义或需要解析的结构变体，例如

```python
qid = cs.filter_inchi('InChI=1S/6FH.U/h6*1H;/q;;;;;;+6/p-6')
res = cs.filter_results(qid)
res
```

```python
[22966, 23253295]
```

```python
compounds = cs.get_compounds(res)
for c in compounds:
    print(f'{c.common_name:>32}: {c.common_name}')
```

```python
Uranium hexafluoride: Uranium hexafluoride
Uranium(6+) hexafluoride: Uranium(6+) hexafluoride
```

```python
compounds[0]
```

![](img/7df614eef1330ce1d9472e5f5f680a70_174_0.png)

```python
compounds[1]
```

U⁶⁺ F⁻ F⁻ F⁻ F⁻ F⁻ F⁻

将六氟化铀表示为共价键分子的传统表示是其中的第一种。

### 15.4 练习

**P15.1** 写出以下分子的 SMILES 字符串：

1.  甲苯，Ph – CH₃
2.  反式脂肪酸， vaccenic acid（异油酸）：
    ![Vaccenic Acid Structure](image_2.png)
3.  甘氨酸，H₂NCH₂COOH
4.  D-柠檬烯：
    ![D-Limonene Structure](image_3.png)
5.  氢化茚（双环[4.3.0]壬烷）：
    ![Hydrindane Structure](image_4.png)

**P15.2** 根据以下分子的 InChI 字符串推断其结构：

1.  InChI=1S/C6H6O/c7-6-4-2-1-3-5-6/h1-5,7H
2.  InChI=1S/C5H12O/c1-3-5(2)4-6/h5-6H,3-4H2,1-2H3
3.  InChI=1S/C6H10/c1-6-4-2-3-5-6/h4H,2-3,5H2,1H3
4.  InChI=1S/C5H9NO2/c7-5(8)4-2-1-3-6-4/h4,6H,1-3H2,(H,7,8)

*提示：* 符号 (H,7,8) 表示一个氢原子由原子 7 和 8 共享。

## 16 更多 NumPy 和 Matplotlib

本章是对 NumPy 和 Matplotlib 一些尚未涵盖的有用功能的简要概述和参考。这两个包都非常庞大，在本书的篇幅内不可能进行完整描述，但这里演示了常用的功能。

### 16.1 NumPy

#### 16.1.1 NumPy 数组操作

本节描述 NumPy 中更重要的数组操作函数，并附有一些示例。当一个函数返回原始数组的 *视图* 时，这意味着返回的数组与其原始数组共享数据：更改其中一个会更改另一个。¹ 例如：

```python
In [x]: arr1 = np.arange(0, 12)

In [x]: arr1
Out[x]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

In [x]: arr2 = arr.reshape((2, 2, 3))

In [x]: arr2
Out[x]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7,  8],
        [ 9, 10, 11]]])

In [x]: arr2[1, 0, 2] = -99
```

¹ 注意，由于某些复杂数组的数据存储方式，可能无法返回视图，在这种情况下，数据将被复制，两个对象将是独立的。

```python
In [x]: arr2
Out[x]:
array([[[ 0,  1,  2],
        [ 3,  4,  5]],

       [[ 6,  7, -99],
        [ 9, 10, 11]]])

In [x]: arr1       # arr1 与 arr2 共享数据，因此它也发生了变化：
Out[x]: array([ 0,  1,  2,  3,  4,  5,  6,  7, -99,  9, 10, 11])
```

下面的一些函数是从 NumPy 库调用的（通常导入为 `np`），另一些是属于 NumPy 数组对象本身的方法（正式名称是 `ndarray` 对象）。

##### ndarray.shape

以元组形式返回数组的形状（其各维度的长度），例如：

```python
In [x]: arr = np.array([[1, 2, 3], [4, 5, 6]])

In [x]: arr
Out[x]:
array([[1, 2, 3],
       [4, 5, 6]])

In [x]: arr.shape
Out[x]: (2, 3)          # 两行，三列
```

##### ndarray.reshape(newshape)

将数组重塑为由元组 *newshape* 给出的形状。通常，返回原始数组的视图（共享其数据）：

```python
In [x]: arr = np.array([1, 2, 3, 4, 5, 6])  # 一维数组，形状 (6,)

In [x]: arr.reshape((3, 2))                  # 重塑为三行，两列
Out[x]:
array([[1, 2],
       [3, 4],
       [5, 6]])
```

##### ndarray.ravel()

返回一个扁平化的数组，通常是原始数组的视图，共享其数据：

```python
In [x]: arr = np.array([[1, 2, 3], [4, 5, 6]])

In [x]: arr
Out[x]:
array([[1, 2, 3],
       [4, 5, 6]])

In [x]: arr.ravel()
Out[x]: array([1, 2, 3, 4, 5, 6])
```

##### ndarray.transpose(), ndarray.T

返回数组的转置（反转其轴）；通常返回原始数组的视图，共享其数据：

```python
In [x]: arr = np.array([[1, 2], [3, 4]])

In [x]: arr
Out[x]:
array([[1, 2],
       [3, 4]])

In [x]: arr.T    # 也等同于 arr.transpose()
Out[x]:
array([[1, 3],
       [2, 4]])
```

##### numpy.atleast_1d(), numpy.atleast_2d(), numpy.atleast_3d()

这一系列方法返回给定数组的视图，该视图至少具有指定数量的维度：根据需要添加维度。例如，

```python
In [x]: arr = np.array([1, 2, 3, 4])

In [x]: arr.shape    # arr 是 1D 的，有四个元素
Out[x]: (4,)

In [x]: arr2 = np.atleast_2d(arr)

In [x]: arr2
Out[x]: array([[1, 2, 3, 4]])

In [x]: arr2.shape    # 添加了一个额外的轴，使 arr2 成为 2D
Out[x]: (1, 4)
```

##### numpy.concatenate()

连接一个由两个或多个数组组成的序列，以元组形式提供：

```python
In [x]: arr1 = np.array([1, 2, 3])
In [x]: arr2 = np.array([4, 5, 6, 7])
In [x]: arr3 = np.array([8])
In [x]: np.concatenate((arr1, arr2, arr3))
Out[x]: array([1, 2, 3, 4, 5, 6, 7, 8])
```

##### numpy.stack()

沿新轴（默认为第一个维度，axis=0）连接两个或多个数组的序列：

```python
In [x]: arr1 = np.array([1, 2, 3])

In [x]: arr2 = np.array([4, 5, 6])

In [x]: np.stack((arr1, arr2))
Out[x]:
array([[1, 2, 3],
       [4, 5, 6]])

In [x]: np.stack((arr1, arr2), axis=1)    # 按列堆叠
Out[x]:
array([[1, 4],
       [2, 5],
       [3, 6]])
```

##### numpy.hstack()

按列方向（“水平”）堆叠数组序列。对于一维数组，这与 `numpy.concatenate` 相同：

```python
In [x]: arr1 = np.array([1, 2, 3])

In [x]: arr2 = np.array([4, 5, 6])

In [x]: np.hstack((arr1, arr2))
Out[x]: array([1, 2, 3, 4, 5, 6])

In [x]: arr1 = np.array([[1], [2], [3]])    # 3x1 “列”向量

In [x]: arr2 = np.array([[4], [5], [6]])

In [x]: np.hstack((arr1, arr2))
Out[x]:
array([[1, 4],
       [2, 5],
       [3, 6]])
```

##### numpy.vstack()

按行方向（“垂直”）堆叠数组序列。

```python
In [x]: arr1
Out[x]: array([1, 2, 3])

In [x]: arr2
Out[x]: array([4, 5, 6])

In [x]: np.vstack((arr1, arr2))
```

##### numpy.tile(A, reps)

通过重复数组 *A* 来构建一个新数组，重复次数由 *reps* 给出，*reps* 可以是一个元组：

```
In [x]: arr = np.array([1, 2, 3])

In [x]: np.tile(arr, 4)
Out[x]: array([1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3])

In [x]: np.tile(arr, (4, 3))
Out[x]:
array([[1, 2, 3, 1, 2, 3, 1, 2, 3],
       [1, 2, 3, 1, 2, 3, 1, 2, 3],
       [1, 2, 3, 1, 2, 3, 1, 2, 3],
       [1, 2, 3, 1, 2, 3, 1, 2, 3]])
```

##### numpy.meshgrid(x, y)

从一维数组 *x* 和 *y* 创建一个矩形网格，这对于创建坐标矩阵很有用：

```
In [x]: x = np.linspace(0, 4, 5)

In [x]: y = np.linspace(0, 3, 4)

In [x]: X, Y = np.meshgrid(x, y)

In [x]: X
Out[x]:
array([[0., 1., 2., 3., 4.],
       [0., 1., 2., 3., 4.],
       [0., 1., 2., 3., 4.],
       [0., 1., 2., 3., 4.]])

In [x]: Y
Out[x]:
array([[0., 0., 0., 0., 0.],
       [1., 1., 1., 1., 1.],
       [2., 2., 2., 2., 2.],
       [3., 3., 3., 3., 3.]])
```

数组 *X* 和 *Y* *各自*都可以通过索引 (i, j) 进行索引：*x* 数组作为行在 *X* 中向下重复，而 *y* 数组作为列在 *Y* 中横向重复。因此，一个双变量函数可以简单地在网格上计算为 f(X, Y)——参见示例 E16.1。

#### 16.1.2 NumPy 多项式

NumPy 提供了多个子包来表示和操作不同类型的多项式函数：除了幂级数外，还有用于各种其他常见多项式基函数的类：切比雪夫、勒让德、拉盖尔级数等。² 本节将描述普通的幂级数，它表示为 `numpy.polynomial.Polynomial` 类的一个实例。将这个类的名称别名为一个简短的名称（如 `P`）会很有帮助：

```
In [x]: from numpy.polynomial import Polynomial as P
```

要创建一个多项式 P(x)，可以按 x 的升幂顺序传递其系数序列，或者，如果你知道它的根，可以使用 `P.fromroots`：

```
In [x]: p = P((-6, -7, 0, 1))          # p(x) = x^3 - 7x - 6
In [x]: p = P.fromroots([-2, -1, 3])    # p(x) = (x+2)(x+1)(x-3)
```

实际上，它们是同一个多项式：

```
In [x]: p
Out[x]: Polynomial([-6., -7., 0., 1.], domain=[-1, 1], window=[-1, 1])
```

（`domain` 和 `window` 属性对于多项式拟合很重要。）

要计算一个 `Polynomial` 的值，可以调用它：

```
In [x]: p(2)
Out[x]: -12.0                       # 2^3 - 7*2 - 6 = -12
```

`Polynomial` 对象可以相加 (+)、相减 (-)、相乘 (*)、整除 (//) 以及相互代入：

```
In [x]: p + P([0, 0, 0, 2])            # p(x) + x^3
Out[x]: Polynomial([-6., -7., 0., 3.])  # = 3x^3 - 7x - 6

In [x]: p * P([0, 1])                   # 将 p(x) 乘以 x
Out[x]: Polynomial([ 0., -6., -7., 0., 1.]) # x^4 - 7x^2 - 6x

In [x]: p // P([0, 2, 1])               # 将 p(x) 除以 x^2 + 2x
Out[x]: Polynomial([-2., 1.])

In [x]: q = P([1, 1])                   # q(x) = x + 1
In [x]: p(q)                            # p(x+1) = x^3 + 3x^2 - 4x - 12
Out[x]: Polynomial([-12., -4., 3., 1.])
```

如果多项式的根未知，可以通过 `Polynomial.roots()` 方法返回：

² 包文档 https://numpy.org/doc/stable/reference/routines.polynomials.package.html 提供了完整细节。

```
In [x]: p.roots()
Out[x]: array([-2., -1.,  3.])
```

`Polynomial` 的微分和积分由 `deriv` 和 `integ` 方法支持：

```
In [x]: p.deriv()
Out[x]: Polynomial([-7.,  0.,  3.])

In [x]: # 要取 m 阶导数，请将 m 作为参数传递给 deriv：
In [x]: p.deriv(m=2)
Out[x]: Polynomial([0., 6.])

In [x]: p.integ()
Out[x]: Polynomial([ 0. , -6. , -3.5,  0. ,  0.25])

In [x]: p.integ(k=4)
Out[x]: Polynomial([ 4. , -6. , -3.5,  0. ,  0.25])
```

将一个 $n$ 阶多项式 $P_n(x) = a_0 + a_1x + a_2x^2 + \dots + a_nx^n$ 拟合到一组数据点 $(x_i, y_i)$，涉及找到系数 $a_j$，使得在某种意义上最小化 $P_n(x_i)$ 和 $y_i$ 之间的平均差（另见第 19 章）。然而，由于单项基函数 $1, x, x^2, x^3$ 在 $x$ 的高次幂下，在“窗口” $-1 \le x \le 1$ 之外会变得非常大，通常最好将数据的“定义域”（自变量 $x_i$ 的实际值范围）映射到这个窗口。

例如，假设你希望用一个四次多项式拟合 Xe$_2$ 的 Lennard-Jones 势能：

$$V(r) = 4\epsilon \left[ \left( \frac{\sigma}{r} \right)^{12} - \left( \frac{\sigma}{r} \right)^6 \right] = \frac{A}{r^{12}} - \frac{B}{r^6},$$

其中 $\epsilon = 1.77$ kJ mol$^{-1}$，$\sigma = 4.1$ Å。这个函数的感兴趣区域在 $4.2 \le r \le 5.5$ Å 左右：

```
In [x]: E, sigma = 1.77, 4.1
In [x]: A, B = 4 * E * sigma**12, 4 * E * sigma**6

In [x]: def V(r):
   ...:     return A / r**12 - B / r**6
   ...:

In [x]: r = np.linspace(4.2, 5.5, 1000)
In [x]: pfit = P.fit(r, V(r), 4)
In [x]: pfit
Out[x]: Polynomial([-1.6393034 ,  0.6043512 ,  0.31373957, -0.67033907,
       0.40469482], domain=[4.2, 5.5], window=[-1.,  1.])
```

## 16 更多 NumPy 和 Matplotlib

![](img/7df614eef1330ce1d9472e5f5f680a70_182_0.png)

图 16.1 Lennard-Jones 势能及其使用四次多项式的拟合（见正文）。

NumPy 已自动将拟合多项式的定义域设置为核间距变量 $r$ 的范围，并且系数的量级相似。但请注意，尽管我们可以调用 `pfit` 函数来生成拟合多项式的值，但系数本身是在从定义域到窗口的线性变换*之后*应用的。也就是说，最佳拟合多项式不是 $p_{\text{fit}} = a_0 + a_1x + a_2x^2 + a_3x^3 + a_4x^4$（其中 $a_0 = -1.639304$ 等），而是 $p_{\text{fit}} = a_0 + a_1x' + a_2x'^2 + a_3x'^3 + a_4x'^4$，其中 $x'$ 通过从定义域到窗口的线性映射与 $x$ 相关（$x' = \mu x + \chi$）。要返回可以直接使用的多项式系数，请使用 `convert()` 函数：

```
In [x]: pfit.convert()
Out[x]:
Polynomial([ 1543.92526335, -1212.86206256,   356.15664798,   -46.41324243,
            2.26661429]), domain=[-1.,  1.], window=[-1.,  1.])
```

Lennard-Jones 势能和四次拟合在图 16.1 中进行了比较。

```
In [x]: plt.plot(r, V(r), label='Lennard-Jones potential')
In [x]: plt.plot(r, pfit(r), label='quartic fit')
In [x]: plt.xlabel(r'$r\;/\mathrm{\AA}$')
In [x]: plt.ylabel(r'$V(r)\;/\mathrm{kJ\,mol^{-1}}$')
In [x]: plt.legend()
In [x]: plt.show()
```

有一个遗留函数 `numpy.polyfit`，它直接执行拟合，没有从定义域到窗口的映射，但通常数值稳定性较差，不再推荐使用：

```
In [x]: np.polyfit(r, V(r), 4)
Out[x]:
array([  2.26661429,  -46.41324243,   356.15664798, -1212.86206256,
        1543.92526334])
```

（注意，它输出的多项式系数顺序与 `Polynomial` 类相反，即按 x 的*降幂*排列。）

#### 16.1.3 NumPy 比较

第 9.5 节介绍了一些基本的 NumPy 比较运算符，例如：

```
In [x]: arr1 = np.array([1, 2, 3, 4, 5])

In [x]: arr2 = np.array([5, 4, 3, 2, 1])

In [x]: arr1 == arr2
Out[x]: array([False, False,  True, False, False])
```

然而，由于浮点运算的有限精度，当期望相等时，这可能会给出意外的结果：

```
In [x]: 0.1**2 == 0.01
Out[x]: False
```

造成这种情况的原因是 0.1 无法精确表示，而使用的近似数的平方不等于计算机对 0.01 的表示：

```
In [x]: 0.1**2
Out[x]: 0.010000000000000002
```

NumPy 提供了一个方法 `isclose` 来确定两个值是否在某个容差范围内相等。文档³ 提供了更多细节，但该方法的默认用法在大多数情况下效果良好：

```
In [x]: np.isclose(0.1**2, 0.01)
Out[x]: True
```

请注意，在大多数接口中，NumPy 会截断输出，因此其数字的精度不足并不总是显而易见的。但可以按如下方式自定义：

```
In [x]: # 设置输出中的精度位数。
In [x]: np.set_printoptions(precision=17)
```

³ https://numpy.org/doc/stable/reference/generated/numpy.isclose.html.

### 16.2 物理常数（SciPy）

`scipy.constants`<sup>4</sup> 包提供了物理学和化学中许多常用常数的数值。更常用的常数（采用国际单位制）可以直接导入（见表 16.1）。例如：

```python
In [x]: from scipy.constants import e, h

In [x]: e                  # 基本电荷，单位：库仑
Out[x]: 1.602176634e-19

In [x]: h                  # 普朗克常数，单位：焦耳·秒
Out[x]: 6.62607015e-34
```

这些物理常数在撰写本文时的值，是 CODATA 2018 年国际推荐值。<sup>5</sup>

通过导入 `scipy.constants` 包，可以访问一个更完整的物理常数数据库，其中包含不确定度和明确定义单位的字符串。这提供了一个字典 `scipy.constants.physical_constants`，其格式为元组：(值, 单位, 不确定度)，并以标识字符串为键。例如：

```python
In [x]: import scipy.constants as pc

In [x]: pc.physical_constants["proton mass"]
Out[x]: (1.67262192369e-27, 'kg', 5.1e-37)    # 值，单位，不确定度
```

```python
In [x]: pc.physical_constants["Planck constant"]
Out[x]: (6.62607015e-34, 'J Hz^-1', 0.0)
```

表 16.1 可以从 scipy.constants 直接导入的国际单位制物理常数

| 符号 | 值 | 描述 |
|---|---|---|
| c | 299792458.0 | 真空中的光速，单位：米/秒 |
| epsilon_0 | 8.8541878128e-12 | 真空介电常数，ε₀，单位：法拉/米 |
| h | 6.62607015e-34 | 普朗克常数，h，单位：焦耳·秒 |
| hbar | 1.0545718176461565e-34 | ℏ = h/(2π)，单位：焦耳·秒 |
| e | 1.602176634e-19 | 基本电荷，单位：库仑 |
| R | 8.314462618 | 摩尔气体常数，单位：焦耳/(开尔文·摩尔) |
| N_A | 6.02214076e+23 | 阿伏伽德罗常数，单位：每摩尔 |
| k | 1.380649e-23 | 玻尔兹曼常数，单位：焦耳/开尔文 |
| Rydberg | 10973731.56816 | 里德伯常数，单位：每米 |
| m_e | 9.1093837015e-31 | 电子质量，单位：千克 |
| m_p | 1.67262192369e-27 | 质子质量，单位：千克 |
| m_n | 1.67492749804e-27 | 中子质量，单位：千克 |

（注意，h 的值在 2018 年被定义固定为此值，因此其不确定度为零。）

有一个简单的常数名称搜索功能：

```python
In [x]: pc.find("permittivity")
Out[x]: ['atomic unit of permittivity', 'vacuum electric permittivity']
```

有两个匹配的键；第二个是通常用符号 ε₀ 表示的量：

```python
In [x]: pc.physical_constants["vacuum electric permittivity"]
Out[x]: (8.8541878128e-12, 'F m^-1', 1.3e-21)
```

`scipy.constants` 包还定义了国际单位制前缀（千、兆等）的值，以及常用替代单位到国际单位制的转换因子：

```python
In [x]: pc.nano          # 国际单位制纳前缀 (10^-9)
Out[x]: 1e-09

In [x]: pc.kilo         # 国际单位制千前缀 (10^3)
Out[x]: 1000.0

In [x]: pc.atm          # 1 标准大气压，单位：帕斯卡；另见 pc.bar, pc.torr, pc.mmHg
Out[x]: 101325.0

In [x]: pc.zero_Celsius  # 0 摄氏度，单位：开尔文
Out[x]: 273.15

In [x]: pc.eV           # 1 电子伏特，单位：焦耳
Out[x]: 1.602176634e-19
```

### 16.3 更多 Matplotlib

#### 16.3.1 误差线

科学数据通常与不确定度相关，只要可能，这些不确定度都应在图表和图形上标出。Matplotlib 提供了一个专门的方法 `errorbar` 来实现这一点。它的调用签名包含许多可选参数，但其中最有用的是：

```
errorbar(x, y, yerr, xerr, fmt, ecolor, elinewidth, capsize, capthick)
```

这里，`x` 和 `y` 是要绘制的 $N$ 个数据点的数组。`yerr` 和 `xerr`（如果给出）决定了误差线的大小。如果设置为单个标量值，则沿该轴的所有误差线将具有相同的幅度。如果设置为长度为 $N$ 的一维向量，则可以为每个点单独设置对称误差；如果设置为形状为 $2, N$ 的数组，则每个点的下限和上限可以不同（非对称误差线）。其他参数自定义绘图如下：

- `fmt`：格式，例如，绘制点的标记样式，与 `plt.plot` 相同；
- `ecolor`：误差线的颜色；如果未设置，默认与绘制的线相同；
- `elinewidth`：误差线的宽度；
- `capsize`：误差线帽的长度，单位为点（默认为 0：无误差线帽）；
- `capthick`：误差线帽的粗细。

例如（另见示例 E20.1）：

```python
import numpy as np
import matplotlib.pyplot as plt

# 数据为 y = exp(-x/2)
x = np.array([1, 2, 3, 4, 5])
y = np.exp(-x / 2)

# x 变量有 10% 的误差：绝对误差随 x 增加而增加。
xerr = x * 0.1
# y 变量有恒定的绝对误差 0.05
yerr = 0.05

plt.errorbar(x, y, yerr, xerr, fmt='o', capsize=4)
```

此代码生成图 16.2。

![](img/7df614eef1330ce1d9472e5f5f680a70_187_0.png)

图 16.2 一个误差线图示例，x 轴和 y 轴均标出了不确定度。

#### 16.3.2 等高线图和曲面图

可视化二元函数 $f(x, y)$ 的两种流行方式是等高线图和“三维”曲面图。本节将简要介绍创建这些类型图表的 Matplotlib 功能，并参考一些原子轨道波函数。

我们将重点关注 2s 和 2p 轨道。在极坐标中：

$$\psi_{2s} = N(2 - r)e^{-r/2},$$
$$\psi_{2p} = N' r e^{-r/2} \cos \theta.$$

这些波函数与方位角 $\phi$ 无关：两个轨道都关于 $z$ 轴具有圆柱对称性，因此任何包含该轴的平面看起来都是一样的。实际上，我们计算极角在 $-\pi \le \theta \le \pi$ 范围内的波函数，以覆盖整个平面。

为了创建函数的坐标数组，`np.meshgrid` 函数很有用（参见第 16.1.1 节）。

```python
In [x]: import numpy as np
In [x]: import matplotlib.pyplot as plt

In [x]: r = np.linspace(0, 12, 100)
In [x]: theta = np.linspace(-np.pi, np.pi, 100)
In [x]: R, Theta = np.meshgrid(r, theta)
```

未归一化的波函数本身很容易编码：

```python
def psi_2s(r, theta):
    """返回 2s 轨道波函数的值。

    该轨道是球对称的，因此不依赖于角坐标 theta 或 phi。
    返回的波函数未归一化。

    """

    return (2 - r) * np.exp(-r/2)

def psi_2pz(r, theta):
    """返回 2pz 轨道波函数的值。

    该轨道是圆柱对称的，因此不依赖于角坐标 phi。
    返回的波函数未归一化。

    """

    return r * np.exp(-r/2) * np.cos(theta)
```

为了绘制径向分布函数 $r^2|\psi|^2$ 的等高线图，我们可以使用 **plt.contour**，它接受二维数组 X 和 Y，并绘制由第三个二维数组 Z 提供的高度值的等高线。因此，我们需要先从极坐标转换回笛卡尔坐标：

```python
In [x]: X, Y = R * np.cos(Theta), R * np.sin(Theta)
In [x]: Z_2s = R**2 * psi_2s(R, Theta)**2
```

在绘制等高线之前，还有一点需要注意：Matplotlib 不一定会将纵横比（$x$ 和 $y$ 轴的相对比例）设置为 1，这意味着圆在图上不一定显示为圆形。我们可以通过调用 `plt.axis('square')` 来强制设置，并通过 `plt.axis('off')` 完全关闭坐标轴框架和标签：

```python
In [x]: plt.contour(X, Y, Z_2s, colors='k')
In [x]: plt.axis('square')
In [x]: plt.axis('off')
```

结果如图 16.3 所示。默认情况下，等高线会应用*颜色映射*；要覆盖此设置，请将 colors 参数显式设置为 Matplotlib 颜色说明符。

### 16.3 更多 Matplotlib

![](img/7df614eef1330ce1d9472e5f5f680a70_189_0.png)

图 16.3 包含原子核的平面上原子 2s 轨道的等高线图。

类似地，等高线可以通过 `linestyles`、`linewidths` 等参数进行自定义。⁷

一个相关的函数 `plt.contourf` 可以创建根据指定颜色映射填充的等高线图。默认的颜色映射是 "viridis"，这是一个从蓝色到黄色的色阶，它适应大多数形式的色盲，是感知均匀的（没有像彩虹或历史上流行的 "jet" 颜色映射那样，在中间值处出现高亮度颜色的干扰条带），并且在灰度打印时效果良好。还有其他颜色映射可用——详情请参阅在线文档⁸和无数真诚的博客文章。

`plt.contour` 和 `plt.contourf` 可以一起使用，在背景颜色刻度上绘制等高线（图 16.4）：

```python
In [x]: Z_2pz = R**2 * psi_2pz(R, Theta)**2
In [x]: plt.contour(X, Y, Z_2pz, colors='k')
In [x]: plt.contourf(X, Y, Z_2pz)
In [x]: plt.axis('square')
In [x]: plt.axis('off')
```

三维曲面图可以使用 `plot_surface` 制作，但与常规的二维绘图有一些语法差异。首先，必须按如下方式导入 `Axes3D`：

```python
In [x]: from mpl_toolkits.mplot3d import Axes3D
```

⁷ 更多详情，包括如何通过传递给 `levels` 参数的列表来设置等高线出现的值，请参阅文档 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contour.html。

⁸ https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.contourf.html。

![](img/7df614eef1330ce1d9472e5f5f680a70_190_0.png)

其次，必须创建一个 Axes 对象作为 Matplotlib Figure 上的子图，并将 `projection` 参数设置为 '3d'（我们目前使用的程序化 pyplot 接口将不起作用）：

```python
In [x]: fig = plt.figure()
In [x]: ax = fig.add_subplot(projection='3d')
```

有了这个设置，就可以直接将曲面图添加到 Axes 中。例如，图 16.5 绘制了以下二维高斯函数：

$$f(x, y) = \exp \left[ -\frac{(x - x_0)^2}{a^2} - \frac{(y - y_0)^2}{b^2} \right]$$

```python
In [x]: x = y = np.linspace(0, 1, 40)
In [x]: X, Y = np.meshgrid(x, y)
In [x]: x0 = y0 = 0.5
In [x]: a, b = 0.2, 0.4
In [x]: f = np.exp(-(X-x0)**2 / a**2 - (Y-y0)**2 / b**2)
In [x]: ax.plot_surface(X, Y, f)
```

#### 16.3.3 多个坐标轴

一个 Matplotlib Figure 可以有多个坐标轴；在最简单的情况下，它们可以排列成行和列的网格，如下所示：

```python
In [x]: fig = plt.figure()
In [x]: axes = fig.add_subplot(nrows=3, ncols=2)
In [x]: # 或者：fig, axes = plt.subplots(nrows=3, ncols=2)
```

![](img/7df614eef1330ce1d9472e5f5f680a70_191_0.png)

图 16.5 二维高斯函数的曲面图。

在这个例子中，`axes` 是一个维度为 3 × 2 的 Axes 对象数组，每个对象都可以独立地进行绘图。

例如，为了说明在方波和锯齿波函数的傅里叶级数展开中增加项数的效果，频率为 ν：

$$f_{\text{sq}}(t) = \frac{4}{\pi} \sum_{k=1}^{\infty} \frac{1}{2k-1} \sin[2\pi(2k-1)\nu t]$$

$$f_{\text{saw}}(t) = \frac{1}{2} - \frac{1}{\pi} \sum_{k=1}^{\infty} \frac{(-1)^k}{k} \sin[2\pi k \nu t].$$

```python
# 时间采样点数。
n = 2048
# 周期，秒。
T = 1
# 频率，秒⁻¹。
nu = 1 / T
# 采样时长，秒。
duration = 2
t = np.arange(0, duration, duration/n)

# 方波，_|-|_|-|
f_sq = np.ones(n)
f_sq[(t >= T/2) & (t < T)] = -1
f_sq[t >= T] = f[t < T]

# 锯齿波，/|/|/|
f_saw = (t+0.5) % 1

def fourier_expansion_square(nterms):
    fourier_square = np.zeros(n)
    for k in range(1, nterms+1):
        fac = 2 * k - 1
        fourier_square += np.sin(2 * np.pi * fac * nu * t)/ fac
    return 4 / np.pi * fourier_square

def fourier_expansion_sawtooth(nterms):
    fourier_sawtooth = np.zeros(n)
    for k in range(1, nterms+1):
        fourier_sawtooth += (-1)**k * np.sin(2 * np.pi * k * nu * t) / k
    return 0.5 - 1/np.pi * fourier_sawtooth
```

![](img/7df614eef1330ce1d9472e5f5f680a70_192_0.png)

图 16.6 方波（左）和锯齿波（右）周期函数的傅里叶级数展开，分别使用 3、6 和 9 项（顶行、中行和底行）。

左列将放置方波图；右列放置锯齿波图（如图 16.6 所示）：

```python
fig, axes = plt.subplots(nrows=3, ncols=2)
for irow in range(3):
    axes[irow, 0].plot(t, f_sq)
    nterms = (irow+1) * 3    # 展开中的 3、6 和 9 项
    axes[irow, 0].plot(t, fourier_expansion_square(nterms))

    axes[irow, 1].plot(t, f_saw)
    axes[irow, 1].plot(t, fourier_expansion_sawtooth(nterms))
plt.tight_layout()
```

### 16.4 示例

#### E16.1

在二维势阱中运动的粒子的波函数，势阱定义为 $V(x, y) = 0$（当 $0 \leq x \leq L_x$ 且 $0 \leq y \leq L_y$ 时），其他地方为无穷大，其表达式为：

$$\psi_{n_x,n_y}(x, y) = \frac{2}{\sqrt{L_x L_y}} \sin\left(\frac{n_x \pi x}{L_x}\right) \sin\left(\frac{n_y \pi y}{L_y}\right),$$

其中状态由量子数 $n_x = 1, 2, \ldots$ 和 $n_y = 1, 2, \ldots$ 定义。
这些函数可以可视化为等高线图或曲面图，如下所示（图 16.7 和 16.8）。

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
```

```python
# 选择使用方阱并定义坐标点的网格。
Lx = Ly = 1
npts = 101
x = np.linspace(0, Lx, npts)
y = np.linspace(0, Ly, npts)
X, Y = np.meshgrid(x, y)
```

```python
def psi_nxny(x, y, nx, ny):
    """状态 nx, ny 的二维箱中粒子波函数。

    x, y 可以是单个点或兼容的点数组。

    """
    N = 2 / np.sqrt(Lx * Ly)
    return N * np.sin(nx * np.pi * x / Lx) * np.sin(ny * np.pi * y / Ly)
```

```python
def contour_plot(ax, nx, ny):
    """
    在提供的 Axes 对象 ax 上绘制由 (nx, ny) 定义的波函数的等高线图。

    """

    ax.contourf(X, Y, psi_nxny(X, Y, nx, ny))
    # 确保 x 轴和 y 轴以相同的纵横比显示：即正方形看起来是正方形。
    ax.axis('square')

def surface_plot(ax, nx, ny):
    """
    在提供的 Axes 对象 ax 上绘制由 (nx, ny) 定义的波函数的曲面图。
    必须从 mpl_toolkits.mplot3d 导入 Axes3D 才能使其工作！

    """

    # 以 "3D" 方式绘制波函数，根据 "hot" 颜色映射按值为曲面着色。
    ax.plot_surface(X, Y, psi_nxny(X, Y, nx, ny), cmap='hot')
```

```python
# 一个 2x2 的 Axes 网格。
fig, axes = plt.subplots(nrows=2, ncols=2)
contour_plot(axes[0, 0], 1, 1)
contour_plot(axes[1, 0], 2, 1)
contour_plot(axes[0, 1], 1, 2)
contour_plot(axes[1, 1], 2, 2)
# 为防止轴标签重叠，有时需要调用 tight_layout() 为子图 Axes 添加一些内边距：
plt.tight_layout()
```

```python
# 创建一个 3D 图形，并将波函数绘制为曲面。
fig = plt.figure()
ax = fig.add_subplot(projection='3d')
nx, ny = 2, 4
surface_plot(ax, nx, ny)
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_195_0.png)

图 16.7 二维方盒中粒子前四个状态的等高线图。

![](img/7df614eef1330ce1d9472e5f5f680a70_195_1.png)

图 16.8 二维方盒中粒子 $n_x = 2, n_y = 4$ 状态的曲面图。

## 17 热力学循环

### 17.1 内能与第一定律

热力学系统的内能 $U$ 是其内部包含的总能量，包括势能和动能。它不包括系统相对于某个外部参考系的整体动能，也不包括由外部力场引起的势能：一个静止在海平面实验室工作台上的系统，其内能与将其放置在以 1,000 公里/小时速度巡航、位于海平面以上 10 公里的客机上时是相同的，只要其内部*状态*相同。对于处于平衡态的系统，其内部状态可以认为完全由系统的温度 $T$、体积 $V$、压力 $p$ 和组成 $N_i$ 定义。回顾内能的一些性质可能有所帮助：

- 内能是一个*状态函数*：它仅取决于系统的状态，而不取决于系统为达到该状态可能经历的状态历史。
- 内能是系统的一个*广延*性质：它取决于系统的大小（物质的量），就像质量、体积等其他广延性质一样；相关的*强度*性质是*比内能* $u = U/m$（单位 J kg$^{-1}$）和*摩尔内能* $U_m = U/n$（单位 J mol$^{-1}$）。
- 对于一个*孤立系统*（一个与外界不交换物质或能量的系统），内能是*守恒*的：在微观层面，其组成粒子可能在相互作用和碰撞过程中以变化的动能和势能快速运动，但这些能量的总和是一个常数 $U$。
- 内能仅定义到一个加性常数：我们可以约定在所有 $U$ 的测量值上加上同一个任意常数，这不会改变我们对系统性质的任何预测。
- 热力学关注的是状态之间 $U$（以及其他函数）的变化：$\Delta U = U_2 - U_1$；由于 $U$ 是一个状态函数，这些状态之间的路径不影响 $\Delta U$ 的值：我们可以（并且将会）选择最容易计算 $\Delta U$ 的路径，因为知道这个量对于所有路径都是相同的。

理想气体的组成粒子之间没有相互作用，因此没有势能：其内能仅仅是粒子动能的总和。

$$U = \frac{1}{2}m \sum_{i} v_{i}^{2}.$$

在平衡状态下，粒子并非都以相同的速度运动，而是具有由麦克斯韦-玻尔兹曼分布给出的速度：

$$f(v) = \left( \frac{m}{2\pi k_{\text{B}}T} \right)^{3/2} \exp \left( -\frac{mv^{2}}{2k_{\text{B}}T} \right)$$

对于一摩尔理想气体，粒子数量如此之多，以至于上述求和可以用对该分布的积分来代替，结果为

$$U_{\text{m}} = N_{\text{A}} \int_{0}^{\infty} v^{2} f(v) \, \mathrm{d}v = \frac{3}{2}RT.$$

也就是说，理想气体的温度是其内能的直接度量。

热力学第一定律表达了系统内能通过与周围环境相互作用而改变的方式：

$$\Delta U = q + w. \tag{17.1}$$

此时需要一些定义和澄清。方程 17.1 适用于*封闭*系统：即可以与周围环境交换能量但不能交换物质的系统。如果所考虑的系统正在进行释放气态产物的化学反应，那么该气体必须被视为系统的一部分，即使在这种情况下，系统与周围环境之间的边界可能难以定义。

方程 17.1 指出，封闭系统的内能可以通过两种方式改变：

1.  它可以被加热：如果系统与其周围环境处于热接触中，当两者温度不同时，净能量将在它们之间流动。在感兴趣的此过程中，以这种方式传递的总能量称为*热量*，$q$。如果 $q = 0$（例如，系统与其周围环境绝热），则该过程称为*绝热*过程。
2.  它可以做功：系统可以做多种形式的功（膨胀功、电功等），但它们都涉及系统在力的作用下发生位移或形变。$w$ 定义为*对*系统做的功：正的 $w$ 将来自周围环境压缩系统，通常会导致其内能增加（想想压入自行车打气筒）；如果系统在大气压力的作用下膨胀（例如，当液体蒸发时），它必须做功来推开大气，此时 $w < 0$。

方程 17.1 通常以微分形式表示：

$$dU = dq + dw$$

因为在过程中，系统的状态通常会持续变化。

我们将考虑两个具体过程：

1.  系统的恒容（“等容”）加热：系统与其温度更高的周围环境处于热接触中，但以一种无法膨胀的方式进行。在这种情况下，它不能做功，因此 $dU = dq$。一个实验事实是，对于通过这种方式加热提供的固定能量，不同材料经历的温升是不同的：将此温升与内能增加联系起来的系数是（恒容）*热容*：

    $$C_V = \left(\frac{\partial U}{\partial T}\right)_V \quad (17.2)$$

    也就是说，具有大热容的系统（例如，一块铁）可以吸收相对大量的热量而其温度不会升高很多；具有小热容的系统（例如，气体）在相同的热量输入下将达到更高的温度。

2.  恒温（“等温”）膨胀。首先，考虑理想气体在外部施加的压力 $p_{ex}$ 下膨胀。如果这个外部压力是恒定的，则*对*气体做的瞬时功为 $dw = -p_{ex}dV$，总功为

    $$w = -\int_{V_1}^{V_2} p_{ex} \, dV = -p_{ex}(V_2 - V_1). \quad (17.3)$$

    注意，如果 $V_2 < V_1$（气体被压缩），则 $w > 0$（功是*对*气体做的）。如果气体膨胀进入真空（$p_{ex} = 0$），则它不做功。

我们刚刚考虑的状态变化有时被称为*不可逆*膨胀：想象将气体限制在一个带有活塞的圆筒中，活塞被一块砖压住；只要砖块还在原位，气体的压力就会被大气压力和砖块重量产生的重力共同抵消。如果移除砖块，那么气体会自发且立即地倾向于推开活塞，膨胀以恢复机械平衡，此时压力较低。

现在，考虑如果不用砖块，而是用相同重量的沙子压住活塞会发生什么。如果沙粒被缓慢地、一粒一粒地移除，膨胀过程将在相同的初始和最终体积之间进行（只是需要很长时间）。在过程的每个阶段，由于内外压力的微小差异，气体会膨胀一小部分。随着沙粒的重量被认为趋近于零，每一步都可以被认为是一个*无穷小*的变化，整体膨胀趋近于所谓的*可逆*过程的理想化。由于在膨胀的每个阶段，外部压力都与气体压力匹配（即仅相差无穷小），$p_{\text{ex}} = p$，所做的功为

$$w = -\int_{V_1}^{V_2} p \, \mathrm{d}V = -\int_{V_1}^{V_2} \frac{nRT}{V} \, \mathrm{d}V.$$

在恒温（*等温*膨胀）的情况下，可以计算这个积分，得到

$$w = -nRT \ln \frac{V_2}{V_1}. \tag{17.4}$$

对于给定的 $V_1$ 和 $V_2$ 值，可逆膨胀显然能从系统中获得最大的功：如果外部压力更高，它根本不会膨胀。

由于温度恒定，在理想气体的等温膨胀中内能不变：$\Delta U = 0$。这是可能的，因为当气体做功时，它从周围环境获得的热量能量与之相同：根据第一定律，$q = w$。

### 17.2 示例

#### E17.1

##### 斯特林发动机

*斯特林发动机*是一种潜在的高效热机，可以用*理想化的斯特林循环*来表示。该循环有四个步骤，从压缩的理想气体开始。参考下图（由下面的代码生成），步骤如下：

-   A $\rightarrow$ B：*可逆、等温膨胀*。气体膨胀，做功 $w_1 < 0$；为了保持温度恒定，能量必须从周围环境流入系统（$q_1 > 0$）。
-   B $\rightarrow$ C：*等容冷却*。系统与较冷的热库处于热接触；随着其温度在恒定体积下下降到热库的温度，能量流出（$q_2 < 0$）。在此步骤中系统不做功，$w_2 = 0$。
-   C $\rightarrow$ D：*可逆、等温压缩*。气体被压缩回其原始体积（$w_3 > 0$），温度恒定；因此，能量必须流出系统（$q_3 < 0$）。
-   D $\rightarrow$ A：*等容加热*。系统与较热的热库处于热接触；随着它被加热到热库的更高温度，能量流入（$q_4 > 0$）。由于这是一个恒容步骤，不做功（$w_4 = 0$）。

斯特林循环可以用热库和冷库的温度 $T_{\text{hot}}$ 和 $T_{\text{cold}}$，以及压缩和膨胀的体积 $V_1$ 和 $V_2$ 来参数化。为了说明目的，我们将使用 1 摩尔理想气体作为工作流体。

```python
import numpy as np
from scipy.constants import R
import matplotlib.pyplot as plt

def get_p(V, T):
    """Return the pressure of 1 mol of an ideal gas at (V, T)."""
    return R * T / V
```

```python
def stirling_cycle(V1, Tcold, V2, Thot):
    """Plot a p-V diagram for a Stirling cycle defined by V1, Tcold, V2, Thot."""

    # Define variables for the state of the gas at each stage of the cycle.
    VA, TA, pA = V1, Thot, get_p(V1, Thot)
    VB, TB, pB = V2, Thot, get_p(V2, Thot)
    VC, TC, pC = V2, Tcold, get_p(V2, Tcold)
    VD, TD, pD = V1, Tcold, get_p(V1, Tcold)

    # A -> B: isothermal expansion at Thot.
    Vhot = np.linspace(VA, VB, 1000)
    phot = get_p(Vhot, Thot)
```

plt.plot(Vhot, phot, c='r', label='{} K'.format(Thot))

# B -> C：从Thot到Tcold的等容冷却
plt.plot([VB, VC], [pB, pC], c='k')

# C -> D：在Tcold下的等温压缩
Vcold = np.linspace(VC, VD, 1000)
pcold = get_p(Vcold, Tcold)
plt.plot(Vcold, pcold, c='b', label='{} K'.format(Tcold))

# D -> A：从Tcold到Thot的等容加热
plt.plot([VD, VA], [pD, pA], c='k')

# 填充等温曲线之间的区域。
plt.fill_between(Vcold[:-1], pcold[:-1], phot, color='gray')

# 标注四个状态A、B、C和D。
plt.text(VA, pA, 'A')
plt.text(VB, pB, 'B')
plt.text(VC, pC, 'C')
plt.text(VD, pD, 'D')

plt.xlabel('$V\;\mathrm{m^3}$')
plt.ylabel('$p\;\mathrm{Pa}$')
plt.legend()

V1, Tcold = 0.2, 100
V2, Thot = 0.8, 400
stirling_cycle(V1, Tcold, V2, Thot)

### 17.3 练习

**P17.1** 气体膨胀的另一种重要方式是通过绝热过程：如果气缸被隔热，使其与周围环境热隔离，则 $q = 0$，并且当它做膨胀功时，其内能必然减少，$\Delta U = w < 0$，其温度下降。相反的过程，绝热压缩，在给自行车轮胎充气时很常见：当泵中的空气被压缩（速度足够快，几乎没有时间向周围环境传热）时，其温度升高。

在绝热膨胀中，$dU = dw$，因此根据热容 $C_V$ 的定义（公式17.2），有 $C_V dT = -pdV$。如果系统是理想气体，

$$\frac{C_V}{nR} \frac{dT}{T} = -\frac{dV}{V}, \quad (17.5)$$

这可以在状态 $(V_1, T_1)$ 和 $(V_2, T_2)$ 之间的可逆膨胀过程中积分，得到

$$\frac{C_V}{nR} \ln \frac{T_2}{T_1} = -\ln \frac{V_2}{V_1}. \quad (17.6)$$

这个表达式通常以等价形式 $T_1 V_1^c = T_2 V_2^c$ 呈现，其中 $c = \frac{C_V}{nR}$。压力和体积之间的相应关系可以从理想气体的事实得出

$$\frac{T_2}{T_1} = \frac{p_2 V_2}{p_1 V_1}, \quad (17.7)$$

这导致

$$p_1 V_1^\gamma = p_2 V_2^\gamma \quad \text{其中 } \gamma = \frac{c+1}{c} = \frac{5}{3}. \quad (17.8)$$

对于（单原子）理想气体。也就是说，$pV^\gamma$ 沿绝热线是常数。

另一个重要的热力学循环，卡诺循环，基于四个状态A、B、C和D之间的一系列可逆等温和绝热过程：

A $\rightarrow$ B：*可逆、等温膨胀*，从状态 $(p_A, V_A)$ 到 $(p_B, V_B)$，在恒定温度 $T_{\text{hot}}$ 下进行。在此步骤中，热量必须从外部储热库流入系统。

B $\rightarrow$ C：*可逆、绝热膨胀*，从状态 $(p_B, V_B)$ 到 $(p_C, V_C)$。在此步骤中，系统以某种方式与周围环境隔热，因此 $q = 0$；其温度因此降至 $T_{\text{cold}}$。

C $\rightarrow$ D：*可逆、等温压缩*，从状态 $(p_C, V_C)$ 到 $(p_D, V_D)$，在恒定温度 $T_{\text{cold}}$ 下进行。这次系统与一个接收热量的储热库进行热接触。

D $\rightarrow$ A：*可逆、绝热压缩*，从状态 $(p_D, V_D)$ 回到 $(p_A, V_A)$。同样，系统被隔热，因此没有热量可以流动，其温度返回到 $T_{\text{hot}}$。

改编前一个示例中的代码，在一个标注了状态A、B、C和D的图上说明卡诺循环，这些状态由以下参数确定：

- $V_1 = 0.2 \text{ m}^3$；
- $T_{\text{hot}} = 800 \text{ K}$；
- 等温压缩比，$r_i = V_B/V_A = 2$；
- 绝热压缩比，$r_a = V_C/V_B = 2$。

证明效率，定义为 $\eta = w/q_{\text{hot}}$，其中 $w$ 是所做的功，$q_{\text{hot}}$ 是在步骤A $\rightarrow$ B中输入系统的热量，由下式给出

$$\eta = 1 - \frac{T_{\text{cold}}}{T_{\text{hot}}}.$$

## 18 向量、矩阵和线性代数

### 18.1 NumPy数组作为向量

#### 18.1.1 向量和向量运算

一维数组可用于存储向量的分量，向量的每个分量是数组中的一个数字。向量加法、减法和标量乘法使用通常的运算符 +、- 和 *：

```
In [x]: a = np.array([1, 0, -0.5])

In [x]: b = np.array([2.5, 1, 2])

In [x]: a + b
Out[x]: array([3.5, 1. , 1.5])

In [x]: a - b
Out[x]: array([-1.5, -1. , -2.5])

In [x]: a * 4       # 或 4 * a
Out[x]: array([ 4.,  0., -2.])
```

然而，向量点积（标量积）是使用 `.dot()` 方法或 `@` 中缀运算符实现的：

```
In [x]: a @ b
Out[x]: 1.5

In [x]: a.dot(b)       # 或 np.dot(a, b)
Out[x]: 1.5
```

使用 `*` 运算符将两个数组相乘会得到逐元素乘积：

```
In [x]: a * b
Out[x]: array([ 2.5,  0. , -1. ])
```

向量（叉）积需要 `np.cross` 函数：

```
In [x]: np.cross(a, b)
Out[x]: array([ 0.5 , -3.25,  1.  ])
```

#### 18.1.2 列向量

在数学术语中，列向量是行向量的转置，其条目排列在单列的行中，而不是一行的列中。然而，NumPy数组的转置是通过反转其轴的顺序形成的。由于上面的向量是用一维数组表示的，这种转置没有效果：

```
In [x]: v = np.array([1, 2, 3])
In [x]: v.T        # 或 v.transpose() 或 np.transpose(v)
Out[x]: array([1, 2, 3])
```

也就是说，`v` 是一个形状为 `(3,)` 的数组，`v.T` 具有相同的形状。
NumPy中的列向量由一个 $n \times 1$ 的二维数组表示。

```
In [x]: c = np.array([[1], [2], [3]])
In [x]: c
Out[x]:
array([[1],
       [2],
       [3]])
```

这里，`c` 被定义为具有形状 `(3, 1)`：一列中的三行。
因此，要创建一个列向量，需要添加另一个轴，这可以通过使用 `np.newaxis` 来实现：

```
In [x]: v
Out[x]: array([1, 2, 3])

In [x]: c = v[:, np.newaxis]   # 在“列”位置插入一个轴。
In [x]: c
Out[x]:
array([[1],
       [2],
       [3]])
```

实际上，`np.newaxis` 只是 `None` 特殊值，因此 `v[:, None]` 在这里也可以工作。
这个列向量（形状为 `(3, 1)` 的数组）的转置是表示行向量的一种方式：

```
In [x]: r = c.T
In [x]: r
Out[x]: array([[1, 2, 3]])
```

也就是说，一个形状为 (1, 3) 的数组。

对于仅涉及向量的代数运算，表示为一维数组的行向量可以正常工作。然而，对于涉及向量和矩阵的操作，可以使用列向量和行向量，如下一节所示。

### 18.2 NumPy数组作为矩阵

#### 18.2.1 定义矩阵

二维NumPy数组的一个明显用途是表示矩阵，并且有几种函数可用于以这种方式操作数组。首先，正如我们所看到的，矩阵可以从列表或元组的嵌套序列简单地定义：

```
In [x]: M = np.array([[0, 2, 3],
                  [4, 1, 9],
                  [5, 8, 6]
                 ])
```

一维数组可以重塑为二维矩阵：

```
In [x]: M = np.array([1, 2, 3, 10, 20, 30]).reshape((2, 3))
In [x]: M
Out[x]:
array([[ 1,  2,  3],
       [10, 20, 30]])
```

请注意，NumPy以*行优先*顺序存储数组：重塑时，行的连续元素取自原始一维数组中的相邻位置。Fortran用户可能更习惯于他们的数组以*列优先*顺序存储，这可以通过参数 `order='F'` 来强制执行：

```
In [x]: M = np.array([1, 2, 3, 10, 20, 30]).reshape((2, 3), order='F')
In [x]: M
Out[x]:
array([[ 1,  3, 20],
       [ 2, 10, 30]])
```

这与数组*转置*不同，转置交换轴本身的顺序：

```
In [x]: A = np.array([1, 2, 3, 4, 5, 6]).reshape((2,3))

In [x]: A
Out[x]:
array([[1, 2, 3],
       [4, 5, 6]])

In [x]: A.T
Out[x]:
array([[1, 4],
       [2, 5],
       [3, 6]])
```

给定大小的*单位矩阵*由 `np.eye` 函数返回：

```
In [x]: np.eye(3)
Out[x]:
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])
```

#### 18.2.2 矩阵乘法

矩阵乘法通过 `@` 中缀运算符或 `np.dot` 实现：

```
In [x]: A = np.arange(4).reshape((2,2)) + 1

In [x]: A
Out[x]:
array([[1, 2],
       [3, 4]])

In [x]: B = np.array([[0, 1], [1, 0]])
Out[x]:
array([[0, 1],
       [1, 0]])

In [x]: A @ B    # 或 A.dot(B)
Out[x]:
array([[2, 1],
       [4, 3]])

In [x]: B @ A    # 或 B.dot(A)
Out[x]:
array([[3, 4],
       [1, 2]])
```

同样，`*` 运算符以逐元素方式乘以矩阵：

```
In [x]: A * B
Out[x]:
array([[0, 2],
       [3, 0]])
```

#### 18.2.3 矩阵和向量乘法

矩阵可以在左侧或右侧乘以列向量或行向量，前提是其维度兼容。在实际意义上，这意味着一个形状为 (n, m) 的数组，表示一个 n × m 矩阵，可以乘以（在

#### 18.2.4 广播

*广播*描述了 NumPy 在两个数组形状不同时执行操作所遵循的规则。操作只能在*兼容*维度的数组之间进行，其中（从最后一个维度开始向前检查）两个维度兼容的条件是它们*相等*或*其中一个为 1*。例如，可以将两个 $3 \times 2$ 数组相加，因为两个维度都相同（元素按其在数组中的位置对应）：

```
In [x]: a = np.array(((0, 4), (1, 4), (-2, 7)))

In [x]: a
Out[x]:
array([[ 0,  4],
       [ 1,  4],
       [-2,  7]])

In [x]: b = np.array(((-1, -1), (0, 2), (-2, 3)))
In [x]: b
Out[x]:
array([[-1, -1],
       [ 0,  2],
       [-2,  3]])

In [x]: a + b       # 没问题：两个数组都是 3x2
Out[x]:
array([[-1,  3],
       [ 1,  6],
       [-4, 10]])
```

也可以将一个 $3 \times 2$ 数组与一个长度为 2 的一维数组相加：在这种情况下，操作会*对每一行*的两列执行：它沿着剩余维度进行广播：

```
In [x]: c = np.array((5, 4))
In [x]: a + c       # 没问题：(3,2) 与 (2,) 兼容
Out[x]:
array([[ 5,  8],
       [ 6,  8],
       [ 3, 11]])
```

然而，一个长度为 3 的一维数组与一个 $3 \times 2$ 数组不兼容，因为它们的最后一个维度不同，因此无法进行广播：

```
In [x]: d = np.array((0, 6, -2))
In [x]: a + d       # 不行：(3,2) 与 (3,) 不兼容
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
Input In [x], in <module>
----> 1 a + d

ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```

要将此操作广播到各列，我们需要通过引入另一个维度为 1 的轴来使 d 的最后一个维度兼容：

```
In [x]: d[:, np.newaxis].shape
Out[x]: (3, 1)

In [x]: a + d[:, np.newaxis]    # 可以：(3,2) 与 (3,1) 兼容
Out[x]:
array([[ 0,  4],
       [ 7, 10],
       [-4,  5]])
```

这样，数组 d 的三个元素就被添加到了 3 × 2 数组 a 的每一列中。

### 18.3 线性代数

NumPy 的 `linalg` 子模块提供了许多有用的线性代数函数。当导入 NumPy 时，该子模块已经导入；例如，如果使用 `import numpy as np` 导入 NumPy，则该子模块的函数具有前缀 `np.linalg`。

例如，由 NumPy 数组表示的向量的大小由 `np.linalg.norm` 函数返回：

```
In [x]: a = np.array((3, 4))    # 例如向量 3i + 4j
In [x]: np.linalg.norm(a)      # sqrt(3^2 + 4^2)
Out[x]: 5.0
```

#### 18.3.1 矩阵幂、行列式和逆矩阵

##### 矩阵幂

Python 的指数运算符 `**` 对 NumPy 数组进行*逐元素*运算：

```
In [x]: A = np.array([[1, 2], [3, 4]])

In [x]: A
Out[x]:
array([[1, 2],
       [3, 4]])

In [x]: A**3
Out[x]:
array([[ 1,  8],
       [27, 64]])
```

要将一个（方）矩阵提升到某个整数幂 *n*（即重复矩阵乘法运算 *n* 次），请使用 `np.linalg.matrix_power`：

```
In [x]: np.linalg.matrix_power(A, 3)    # 即 A @ A @ A
Out[x]:
array([[ 37,  54],
       [ 81, 118]])
```

如果 $n$ 为负数，则计算数组的逆矩阵并将其提升到 $|n|$ 次幂。这确保了，例如，$\mathbf{A}^{-n}\mathbf{A}^n = \mathbf{I}$，即单位矩阵：

```
In [x]: np.linalg.matrix_power(A, -3) @ np.linalg.matrix_power(A, 3)
Out[x]:
array([[ 1.00000000e+00, -6.92779167e-14],
       [ 4.52970994e-14,  1.00000000e+00]])
```

（这是单位矩阵，在数值舍入误差范围内）。
如果提供的矩阵不是方阵（或者在 $n$ 为负数的情况下不可逆），则会引发 `LinAlgError` 异常。

##### 行列式和逆矩阵

方阵的行列式由函数 `np.linalg.det` 返回：

```
In [x]: A = np.array([[ 2,  0, -1],
                     [-2,  0,  2],
                     [ 1, -1,  0]])

In [x]: np.linalg.det(A)
Out[x]: 2.0000000000000004
```

方阵 $\mathbf{A}$ 的逆矩阵 $\mathbf{A}^{-1}$ 是满足 $\mathbf{A}^{-1}\mathbf{A} = \mathbf{A}\mathbf{A}^{-1} = \mathbf{I}$（单位矩阵）的矩阵。如果存在，逆矩阵由函数 `np.linalg.inv` 返回：

```
In [x]: Ainv = np.linalg.inv(A)

In [x]: Ainv
Out[x]:
array([[ 1. ,  0.5,  0. ],
       [ 1. ,  0.5, -1. ],
       [ 1. ,  1. ,  0. ]])

In [x]: Ainv @ A          # 同样 A @ Ainv
Out[x]:
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])
```

奇异矩阵（没有逆矩阵）将引发 `LinAlgError` 异常：

```
In [x]: B = np.array([[1, 2,  3],
    ...:               [2, 4,  6],
    ...:             [0, 7, -1]
    ...:             ])

In [x]: np.linalg.inv(B)
---------------------------------------------------------------------------
LinAlgError                               Traceback (most recent call last)
...
LinAlgError: Singular matrix

In [x]: np.linalg.det(B)
Out[x]: 0.0
```

这里，矩阵 B 有两行线性相关（第二行是第一行的两倍），因此其行列式为零，不存在逆矩阵。

通常，计算逆矩阵可能数值不稳定且速度较慢。结合浮点数固有的有限精度，几乎总是最好寻找其他方法来解决似乎需要逆矩阵的问题。求解一组联立方程的常见情况在下面的第 18.3.3 节中介绍。超定问题的最小二乘解（“最佳拟合”）在第 19 章中介绍。

#### 18.3.2 特征值和特征向量

矩阵的特征值和特征向量在化学中有许多应用，包括分析复杂反应、确定分子的正则振动模式，当然还有量子力学。

在 NumPy 中，方阵的特征值和（右）特征向量由函数 `np.linalg.eig` 返回。特征值没有按任何特定顺序返回，但特征值 v[i] 对应于特征向量 P[:, i]：即，特征向量排列在二维数组的列中，对应于特征值的顺序。如果由于某种原因特征值计算未收敛，则会引发 `LinAlgError`。

例如，

```
In [x]: A = np.array([[1, 2],
                     [3, 0]])

In [x]: v, P = np.linalg.eig(A)

In [x]: v                    # 首先是特征值
Out[x]: array([ 3., -2.])

In [x]: P                    # 从 P 的列中读取特征向量
Out[x]:
array([[ 0.70710678, -0.5547002 ],
       [ 0.70710678,  0.83205029]])
```

在这种情况下，两个特征值都是实数。第一个 $\lambda_1 = 3$ 与归一化特征向量 $(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ 相关联，第二个是 $\lambda_2 = -2$，其特征向量实际上是 $(-\frac{2}{\sqrt{13}}, \frac{3}{\sqrt{13}})$。

由 $\mathbf{A}$ 的特征向量组成的矩阵 $\mathbf{P}$ 通过相似变换 $\mathbf{D} = \mathbf{P}^{-1}\mathbf{A}\mathbf{P}$ 将 $\mathbf{A}$ 对角化，其中 $\mathbf{D}$ 是对角线上为 $\mathbf{A}$ 的特征值的矩阵：

```
In [x]: Pinv = np.linalg.inv(P)

In [x]: Pinv @ A @ P            # 这个矩阵应该是对角矩阵
Out[x]:
array([[ 3.00000000e+00, -6.66133815e-16],
       [ 0.00000000e+00, -2.00000000e+00]])
```

同样 $\mathbf{A} = \mathbf{P}\mathbf{D}\mathbf{P}^{-1}$：矩阵 $\mathbf{A}$ 可以从其特征值和特征向量重构：

```
In [x]: D = np.eye(2) * v       # 直接从特征值生成 D

In [x]: P @ D @ Pinv            # 这个矩阵应该等于 A
Out[x]:
array([[1.00000000e+00, 2.00000000e+00],
       [3.00000000e+00, 2.15735746e-16]])
```

函数 `np.linalg.eigvals` 仅返回特征值而不返回特征向量，在某些情况下可能更快且使用更少的存储空间。

如果你的矩阵恰好是*厄米矩阵*（等于其自身的共轭转置，$\mathbf{A} = \mathbf{A}^{T*}$，因此其元素满足 $a_{ij} = a_{ji}^*$，这对于实对称矩阵总是成立），那么可以使用函数 `np.linalg.eigh` 和 `np.linalg.eigvalsh`，这样计算会更快，因为只需要矩阵的上三角或下三角部分。使用哪一部分由参数 UPLO 决定，其取值为 'L'（默认）或 'U'。厄米矩阵具有实特征值。

例如，以下矩阵是厄米矩阵：

$$\begin{pmatrix} -1 & i & 2-i \\ -i & 0 & -1+i \\ 2+j & -1-j & 4 \end{pmatrix}$$

可以从完整矩阵中使用 `np.linalg.eigvals` 找到特征值：

```
In [x]: A = np.array([[-1    ,  1j,  2-1j],
       ...:              [ -1j,   0 , -1+1j],
       ...:              [ 2+1j, -1-1j,  4]  
       ...:             ])

In [x]: np.linalg.eigvals(A)
Out[x]:
```

array([ 5.17102979-4.35518074e-16j, -2.48261292+8.05588614e-18j,
       0.31158313+2.05417583e-16j])

（极小的复数部分是由数值舍入误差引起的。）
在这种情况下，使用函数 `np.linalg.eigvalsh` 会更快且更准确，它只需要矩阵的上三角或下三角部分：

```
In [x]: A = np.array([[-1,    1j,  2-1j],
   ...:                 [ 0,    0  , -1+1j],
   ...:                 [ 0,    0  ,  4]
   ...:                ])

In [x]: v = np.linalg.eigvalsh(A, UPLO='U')
In [x]: v
Out[x]: array([-2.48261292,  0.31158313,  5.17102979])
```

矩阵的*迹*（即其对角线元素之和）可以用 `np.trace` 计算，并且等于其特征值之和：

```
In [x]: np.sum(v)
Out[x]: 2.9999999999999996

In [x]: np.trace(A)
Out[x]: (3+0j)
```

#### 18.3.3 求解线性方程组

线性方程组是一组可以写成以下形式的方程：

$$
\begin{aligned}
a_{11}x_1 + a_{12}x_2 + \cdots a_{1n}x_n &= b_1 \\
a_{21}x_1 + a_{22}x_2 + \cdots a_{2n}x_n &= b_2 \\
&\vdots \\
a_{m1}x_1 + a_{m2}x_2 + \cdots a_{mn}x_n &= b_m,
\end{aligned}
$$

其中 $x_j$ 是 $n$ 个未知变量，$a_{ij}$ 是它们在 $m$ 个方程中的系数，$b_i$ 是常数。这个方程组可以紧凑地写成矩阵形式 $\mathbf{Ax} = \mathbf{b}$：

$$
\begin{pmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
a_{21} & a_{22} & \cdots & a_{2n} \\
\vdots & & \ddots & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{pmatrix}
\begin{pmatrix}
x_1 \\
x_2 \\
\vdots \\
x_n
\end{pmatrix}
=
\begin{pmatrix}
b_1 \\
b_2 \\
\vdots \\
b_m
\end{pmatrix}.
$$

如果 $n = m$，则矩阵 $\mathbf{A}$ 是方阵，方程的数量与未知数的数量相同。如果方程组有解，则可以使用 `np.linalg.solve` 找到未知变量 $x_j$（这比将矩阵方程乘以 $\mathbf{A}^{-1}$ 更可靠）。

例如，

$$4x - y + 2z = 33$$
$$2y + 3z = 4$$
$$-2x + 3y - z = -19$$

可以写成矩阵形式：

$$\begin{pmatrix} 4 & -1 & 2 \\ 0 & 2 & 3 \\ -2 & 3 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 33 \\ 4 \\ -19 \end{pmatrix}.$$

解可以如下找到：

```
In [x]: A = np.array([[ 4, -1, 2],
       ...:                [ 0, 2, 3],
       ...:                [-2, 3, -1]])

In [x]: b = np.array([33, 4, -19])

In [x]: np.linalg.solve(A, b)
Out[x]: array([ 7., -1.,  2.])
```

即 $x = 7$, $y = -1$ 和 $z = 2$。

如果数组 $\mathbf{A}$ 不是方阵或奇异（意味着两行或多行线性相关，因此系统中没有足够的信息来确定唯一解），则会引发 `LinAlgError`。在方程多于未知数（$m > n$）的常见情况下，方程组被称为*超定*的，并且（几乎总是）没有解（满足所有方程的 $x_j$ 值）；在这种情况下，可以使用最小二乘法找到近似解（参见第 19 章）。

### 18.4 示例

#### E18.1

##### 配平燃烧反应

以配平化学反应为例，以辛烷 $\text{C}_8\text{H}_{18}$ 的燃烧为例。我们希望找到以下方程中系数 $a$, $b$, $c$ 和 $d$ 的值：

$$a\text{C}_8\text{H}_{18} + b\text{O}_2 \longrightarrow c\text{CO}_2 + d\text{H}_2\text{O}.$$

化学计量约束可以写成三个方程，分别对应原子 C、H 和 O：

$$8a - c = 0$$
$$18a - 2d = 0$$
$$2b - 2c - d = 0$$

用矩阵形式表示，这些方程的形式为 $\mathbf{Mc} = \mathbf{0}$：

$$\begin{pmatrix} 8 & 0 & -1 & 0 \\ 18 & 0 & 0 & -2 \\ 0 & 2 & -2 & -1 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \\ d \end{pmatrix} = 0,$$

其中 $\mathbf{M}$ 是化学组成矩阵。

这个系统是欠定的（有四个系数需要求解，但只有三个方程）。然而，由于我们可以清楚地将每个系数乘以相同的常数并保持方程平衡，我们可以选择将其中一个系数固定为我们选择的值，例如 $a = 1$。那么待求解的系统可以写成 $\mathbf{Ac} = \mathbf{x}$：

$$\begin{pmatrix} 8 & 0 & -1 & 0 \\ 18 & 0 & 0 & -2 \\ 0 & 2 & -2 & -1 \\ 1 & 0 & 0 & 0 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \\ d \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 0 \\ 1 \end{pmatrix},$$

其中 $\mathbf{M}$ 通过添加对应于约束 $a = 1$ 的最后一行被增广以形成 $\mathbf{A}$。这个方程组可以唯一求解如下。

```
import numpy as np
A = np.array([[ 8, 0, -1, 0],    # C
              [18, 0, 0, -2],    # H
              [ 0, 2, -2, -1],   # O
              [ 1, 0, 0, 0]])    # constraint: a = 1

x = np.array([0, 0, 0, 1])
```

```
coeffs = np.linalg.solve(A, x)
print('a = {}, b = {}, c = {}, d = {}'.format(*coeffs))
```

```
a = 1.0, b = 12.5, c = 8.0, d = 9.0
```

即，

$$\mathrm{C_8H_{18}} + \frac{25}{2}\mathrm{O_2} \longrightarrow 8\mathrm{CO_2} + 9\mathrm{H_2O}.$$

或者等价地，

$$2\text{C}_8\text{H}_{18} + 25\text{O}_2 \longrightarrow 16\text{CO}_2 + 18\text{H}_2\text{O}.$$

##### 配平氧化还原反应

亚铁离子在酸性条件下被过氧化氢氧化为铁离子。因此，参与此氧化还原反应的物种是 $\text{Fe}^{2+}$, $\text{H}_2\text{O}_2$, $\text{H}^+$, $\text{Fe}^{3+}$ 和 $\text{H}_2\text{O}$：

$$a\text{Fe}^{2+} + b\text{H}_2\text{O}_2 + c\text{H}^+ \longrightarrow d\text{Fe}^{3+} + e\text{H}_2\text{O}.$$

除了平衡原子化学计量外，我们还必须守恒电荷，这导致以下四个方程：

$$\begin{aligned} \text{Fe}: \quad & a = d \\ \text{H}: \quad & 2b + c = 2e \\ \text{O}: \quad & 2b = e \\ \text{charge}: \quad & 2a + c = 3d. \end{aligned}$$

同样，问题是欠定的，但我们可以设置约束 $a = 1$，因为我们知道我们可以按相同的比例缩放所有系数并保持反应平衡。因此，用矩阵形式表示：

$$\begin{pmatrix} -1 & 0 & 0 & 1 & 0 \\ 0 & -2 & -1 & 0 & 2 \\ 0 & -2 & 0 & 0 & 1 \\ -2 & 0 & -1 & 3 & 0 \\ 1 & 0 & 0 & 0 & 0 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \\ d \\ e \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 0 \\ 0 \\ 1 \end{pmatrix}$$

```
A = np.array([[-1,  0,  0, 1, 0],  # Fe
             [ 0, -2, -1, 0, 2],  # H
             [ 0, -2,  0, 0, 1],  # O
             [-2,  0, -1, 3, 0],  # charge
             [ 1,  0,  0, 0, 0]]) # constraint: a = 1

x = np.array([0, 0, 0, 0, 1])
coeffs = np.linalg.solve(A, x)
print('a, b, c, d, e =', coeffs)
```

```
a, b, c, d, e = [1.  0.5 1.  1.  1. ]
```

> 请注意，如果我们希望求解的系数 $a, b$ 等都具有相同的符号，我们可以在设置矩阵时使反应物和产物的化学计量数具有相反的符号。在这个矩阵中，反应物的条目是负数而产物的条目是正数，或者反之亦然，这并不重要：配平算法没有反应方向的概念。

用整数系数配平方程得到：

$$2\text{Fe}^{2+} + \text{H}_2\text{O}_2 + 2\text{H}^+ \longrightarrow 2\text{Fe}^{3+} + 2\text{H}_2\text{O}.$$

**注意：** 有些反应无法配平。一个反应也可能以多种方式配平；如果是这种情况，那么配平反应的方式有无限多种，因为两个有效配平方程的任何线性组合也是配平的。

要确定一个反应方程是否可以唯一配平，可以检查化学组成矩阵的*零度*。矩阵的零度是其所谓*零空间*的维数：在这种情况下，是化学物种（列）的数量 $n$ 与化学组成矩阵的秩（线性无关列的数量）$r$ 之差。矩阵的秩由方法 `np.linalg.matrix_rank` 返回。因此，在上面的燃烧反应中：

```
M = np.array([[ 8, 0, -1, 0],
              [18, 0, 0, -2],
              [ 0, 2, -2, -1]])
n = M.shape[1]           # Number of columns of M
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')
```

```
n = 4, r = 3, nullity = 1
```

我们可以预期唯一地配平该反应（在全局缩放因子内，如上所述）。然而，考虑以下反应：

$$(\text{NH}_4)_2\text{SO}_4 \longrightarrow \text{NH}_4\text{OH} + \text{SO}_2 \quad [\text{unbalanced}].$$

```
M = np.array([[-2, 1, 0], [-8, 5, 0], [-1, 0, 1], [-4, 1, 2]])
n = M.shape[1]
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')
```

```
n = 3, r = 3, nullity = 0
```

结论是，定义化学平衡的联立方程组无解。

相反，反应

$$\text{CO} + \text{CO}_2 + \text{H}_2 \longrightarrow \text{CH}_4 + \text{H}_2\text{O}$$

具有以下化学组成矩阵：

$$\begin{pmatrix} -1 & -1 & 0 & 1 & 0 \\ -1 & -2 & 0 & 0 & 1 \\ 0 & 0 & -2 & 4 & 2 \end{pmatrix}$$

M = np.array([[-1, -1, 0, 1, 0], [-1, -2, 0, 0, 1], [0, 0, -2, 4, 2]])
n = M.shape[1]
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')

```
n = 5, r = 3, nullity = 2
```

在这种情况下，平衡方程没有唯一的方法：即使固定了一个特定的化学计量系数，比如CO的系数，该问题仍然是欠定的。特别是，反应

$$\text{CO}_2 + \text{H}_2 \longrightarrow \text{CO} + \text{H}_2\text{O}$$

和

$$\text{CO}_2 + \text{CH}_4 \longrightarrow 2\text{CO} + 2\text{H}_2$$

共同涉及了所有存在的化学物种，它们是线性无关的，并且各自都是平衡的。因此，它们的任何线性组合也是一个平衡的化学反应，例如，第一个方程的3倍减去第二个方程的2倍：

$$\text{CO} + \text{CO}_2 + 7\text{H}_2 \longrightarrow 2\text{CH}_4 + 3\text{H}_2\text{O}.$$

或者，第一个方程的4倍减去第二个方程的3倍，得到一个完全不同的平衡（即，不是简单地通过将前一个反应的化学计量数乘以一个常数得到的）：

$$2\text{CO} + \text{CO}_2 + 10\text{H}_2 \longrightarrow 3\text{CH}_4 + 4\text{H}_2\text{O}.$$

存在无限多种这样的平衡，选择相关的平衡需要了解所涉及的机理。

#### E18.2

##### 分子的转动惯量

分子被视为点质量 $m_i$ 的刚性集合，其转动惯量可以用张量表示：

$$\mathbf{I} = \begin{pmatrix} I_{xx} & I_{xy} & I_{xz} \\ I_{xy} & I_{yy} & I_{yz} \\ I_{xz} & I_{yz} & I_{zz} \end{pmatrix},$$

其中

$$I_{xx} = \sum_i m_i(y_i^2 + z_i^2), \quad I_{yy} = \sum_i m_i(x_i^2 + z_i^2), \quad I_{zz} = \sum_i m_i(x_i^2 + y_i^2),$$

$I_{xy} = -\sum_i m_i x_i y_i, \quad I_{yz} = -\sum_i m_i y_i z_i, \quad I_{xz} = -\sum_i m_i x_i z_i.$

原子位置 $(x_i, y_i, z_i)$ 是在任意坐标系中相对于分子质心测量的。

存在一个坐标系的变换，使得该矩阵对角化：这个变换后坐标系的轴称为*主轴*，对角化的转动惯量矩阵元素 $I_a \le I_b \le I_c$ 称为*主转动惯量*。分子的转动惯量通常是相对于这些轴报告的。

分子可以根据 $I_a$、$I_b$ 和 $I_c$ 的相对值分类如下：

- $I_a = I_b = I_c$：球形陀螺；
- $I_a = I_b < I_c$：扁球对称陀螺；
- $I_a < I_b = I_c$：长球对称陀螺；
- $I_a < I_b < I_c$：不对称陀螺。

此外，在光谱学中，通常定义*转动常数*，

$A = \frac{h}{8\pi^2 c I_a}, B = \frac{h}{8\pi^2 c I_b}, C = \frac{h}{8\pi^2 c I_c}$，

其单位为波数（$\text{cm}^{-1}$）。

##### 问题

文件 CHC13.dat 包含了分子 CHCl$_3$ 的原子位置，格式为 XYZ。

```
# CHC13
# Columns are: atom mass (atomic units), x, y, z (Angstroms)
12          0.0000      0.0000      0.4563      # C
1.0079      0.0000      0.0000      1.5353      # H
34.9689     0.0000      1.6845     -0.0838      # Cl
34.9689     1.4588     -0.8423     -0.0838      # Cl
34.9689    -1.4588     -0.8423     -0.0838      # Cl
```

确定该分子的转动常数，并将其分类为球形、扁球、长球或不对称陀螺。

使用文件 H202.dat 对过氧化氢重复此练习：

```
# H202
# Columns are: atom mass (atomic units), x, y, z (Angstroms)
15.9994     0.0000      0.7375     -0.0528      # O
15.9994     0.0000     -0.7375     -0.0528      # O
1.0079      0.8190      0.8170      0.4220      # H
1.0079     -0.8190     -0.8170      0.4220      # H
```

## 18 向量、矩阵与线性代数

##### 解答

提供的数据文件的四列分别是质量（单位：Da）和 (x, y, z) 坐标（单位：Å）。

```python
import numpy as np
from scipy.constants import u, h, c
m, x, y, z = np.genfromtxt('CHCl3.dat', unpack=True)
```

为确保原子坐标存储为相对于分子质心的位置，我们必须将它们的原点平移到该位置。在提供的坐标中，质心位于

$$\mathbf{r}_{\mathrm{CM}} = \frac{1}{M} \sum_{i} m_{i} \mathbf{r}_{i}, \quad \text{其中 } M = \sum_{i} m_{i}.$$

```python
def translate_to_cofm(m, x, y, z):
    """将原子位置平移到相对于质心的位置。"""

    # 分子总质量。
    M = np.sum(m)
    # 质心在原始坐标系中的位置。
    xCM = np.sum(m * x) / M
    yCM = np.sum(m * y) / M
    zCM = np.sum(m * z) / M
    # 转换到质心坐标系并返回。
    return x - xCM, y - yCM, z - zCM
```

下面的代码中使用此函数来构建和对角化转动惯量矩阵。

```python
def get_inertia_matrix(m, x, y, z):
    """返回转动惯量张量。"""

    x, y, z = translate_to_cofm(m, x, y, z)
    Ixx = np.sum(m * (y**2 + z**2))
    Iyy = np.sum(m * (x**2 + z**2))
    Izz = np.sum(m * (x**2 + y**2))
    Ixy = -np.sum(m * x * y)
    Iyz = -np.sum(m * y * z)
    Ixz = -np.sum(m * x * z)
    I = np.array([[Ixx, Ixy, Ixz],
                  [Ixy, Iyy, Iyz],
                  [Ixz, Iyz, Izz]])
    return I

def get_principal_moi(I):
    """确定主转动惯量。"""

    # 主转动惯量是转动惯量张量的特征值。
    Ip = np.linalg.eigvals(I)
    # 排序并在返回前将主转动惯量转换为 kg.m2。
    Ip.sort()
    return Ip * u / 1.e20

def get_rotational_constants(filename):
    """返回分子的转动常数 A, B 和 C（单位：cm-1）。

    原子坐标从 filename 中检索，该文件应包含四列数据：
    质量（单位：Da）和 x, y, z 坐标（单位：Å）。

    """

    m, x, y, z = np.genfromtxt(filename, unpack=True)
    I = get_inertia_matrix(m, x, y, z)
    Ip = get_principal_moi(I)
    A, B, C = h / 8 / np.pi**2 / c / 100 / Ip
    return A, B, C
```

```python
A, B, C = get_rotational_constants('CHCl3.dat')
print(f'CHCl3: A = {A:.3f} cm-1, B = {B:.3f} cm-1, C = {C:.3f} cm-1.')
```

```
CHCl3: A = 0.109 cm-1, B = 0.109 cm-1, C = 0.057 cm-1.
```

由于 $A = B > C$，必然有 $I_a = I_b < I_c$，因此 CHCl$_3$ 是一个*扁球*对称陀螺。

对于过氧化氢：

```python
A, B, C = get_rotational_constants('H2O2.dat')
print(f'H2O2: A = {A:.3f} cm-1, B = {B:.3f} cm-1, C = {C:.3f} cm-1.')
```

```
H2O2: A = 10.060 cm-1, B = 0.874 cm-1, C = 0.839 cm-1.
```

对于该物种，$A > B > C$，所以 $I_a < I_b < I_c$，H$_2$O$_2$ 是一个*不对称*陀螺。然而，$B \approx C$，因此它接近于一个*长球*对称陀螺。

#### E18.3

##### 构建置换群的凯莱表

三个对象 $[1, 2, 3]$ 的不同重排可以用六个不同的置换来描述，用轮换记号表示为

$e, (12), (13), (23), (123), (132)$。

这里，$e$ 代表恒等置换（保持对象不变），例如，$(12)$ 交换对象1和2；$(123)$ 是循环置换 $(1 \to 2, 2 \to 3, 3 \to 1)$。

如果对象在列数组中如上标记，

$$\begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix},$$

那么这些置换可以表示为 $3 \times 3$ 矩阵，例如：

$$\begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix} \cdot \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix} = \begin{pmatrix} 2 \\ 3 \\ 1 \end{pmatrix}$$

```python
import numpy as np
s = [None] * 6
names = ['e', '(12)', '(13)', '(23)', '(123)', '(132)']
s[0] = np.eye(3, dtype=int)  # e
s[1] = np.array([[0, 1, 0], [1, 0, 0], [0, 0, 1]], dtype=int) # (12)
s[2] = np.array([[0, 0, 1], [0, 1, 0], [1, 0, 0]], dtype=int) # (13)
s[3] = np.array([[1, 0, 0], [0, 0, 1], [0, 1, 0]], dtype=int) # (23)
s[4] = np.array([[0, 1, 0], [0, 0, 1], [1, 0, 0]], dtype=int) # (123)
s[5] = np.array([[0, 0, 1], [1, 0, 0], [0, 1, 0]], dtype=int) # (132)
```

下面演示了 $3! = 6$ 个置换中每一个的效果：

```python
A = np.array([[1, 2, 3]]).T
n = len(s)
for i in range(n):
    print(f'{names[i]:>5s} . {A.T} = {(s[i] @ A).T}')
```

```
    e . [[1 2 3]] = [[1 2 3]]
 (12) . [[1 2 3]] = [[2 1 3]]
 (13) . [[1 2 3]] = [[3 2 1]]
 (23) . [[1 2 3]] = [[1 3 2]]
(123) . [[1 2 3]] = [[2 3 1]]
(132) . [[1 2 3]] = [[3 1 2]]
```

我们将在下面通过考虑所有可能的乘积来证明置换矩阵在乘法下构成一个*群*，并将其展示在凯莱表中。

这需要我们为每一对矩阵 $a, b$ 计算矩阵 $m = a \cdot b$，并在列表 $s$ 中找到 $m$ 的索引 $k$。

```python
def locate_matrix(m):
    """返回矩阵 m 在列表 s 中的索引。"""
    for k, p in enumerate(s):
        if np.all(p==m):
            return k
    # 注意：如果我们想更聪明一点，可以直接使用
    # return np.where((m==s).all(axis=(1,2)))[0][0]

# 为对称群 S3 制作一个凯莱表。
print('    S3   |' + ('{:^7s}'*n).format(*[names[j] for j in range(n)]))
```

### 18.5 练习

**P18.1**

**(a) 配平氧化还原反应**

配平碱性溶液中高锰酸根与碘离子反应的方程式：

$$\text{MnO}_4^- (\text{aq}) + \text{I}^- (\text{aq}) \longrightarrow \text{MnO}_2 (\text{s}) + \text{I}_2 (\text{aq}) \quad [\text{未配平}]$$

提示：你需要在反应中加入化学计量数待定的OH⁻离子和H₂O分子。

**(b) 配平复杂反应**

配平以下方程式 [R. J. Stout, *J. Chem. Educ.* **72**, 1125 (1995)]：

Cr₇N₆₆H₉₆C₄₂O₂₄ + MnO₄⁻ + H⁺ ⟶ Cr₂O₇²⁻ + Mn²⁺ + CO₂ + NO₃⁻ + H₂O
[未配平]

**(c) 铜与硝酸的反应**

金属铜与硝酸的反应可表示为：

aCu(s) + bHNO₃(aq) ⟶ cCu(NO₃)₂(aq) + dNO(g) + eNO₂(g) + fH₂O(l)

证明该反应无法唯一配平。
现在，当反应在浓硝酸中进行时，主要气态产物是二氧化氮而非一氧化氮（d = 0）；反之，在稀硝酸中，主要产物是一氧化氮而非NO₂（e = 0）。写出这两种情况下的配平方程式。

**P18.2** 参考示例E18.3：

- (a) 证明每个3 × 3置换矩阵的逆矩阵是其转置矩阵（即置换矩阵是*正交*的）。
- (b) 证明每个置换矩阵的某个幂次是单位矩阵。
- (c) 置换的*奇偶性*为−1或+1，取决于其可分解为不同对换的数目是奇数还是偶数。证明每个置换的奇偶性等于其对应置换矩阵的行列式。

## 19 线性最小二乘拟合 I

### 19.1 背景

在科学研究中，通常使用一组参数的线性模型函数来分析数据。最简单的情况是，通过数据拟合一条“最佳拟合线”。即，找到线性模型 $y = a + bx$ 的截距 $a$ 和斜率 $b$，其中 $x$ 是自变量（例如时间或温度），$y$ 是与测量值进行比较的模型输出。该模型实验测试的目标是测量不同 $x_i$ 值下的 $y_i$ 值，以确定参数 $a$ 和 $b$（它们可能具有某种物理意义）。例如，考虑化学动力学中的阿伦尼乌斯方程：

$$k = A \exp\left(-\frac{E_{\text{a}}}{RT}\right), \quad (19.1)$$

我们可以进行实验以确定不同温度 $T$ 下的速率常数 $k$，并希望提取具有物理意义的参数 $A$ 和 $E_{\text{a}}$ 的值。如果实验是完美的，没有测量误差或不确定性，并且阿伦尼乌斯方程严格成立，那么我们只需在两个不同的 $T$ 值下测量 $k$，并写出一对联立方程：

$$k_1 = A \exp\left(-\frac{E_{\text{a}}}{RT_1}\right) \quad \text{和} \quad k_2 = A \exp\left(-\frac{E_{\text{a}}}{RT_2}\right).$$

解这对方程将直接给出 $A$ 和 $E_{\text{a}}$ 的唯一精确值：

$$E_{\text{a}} = \frac{R \ln(k_1/k_2)}{\frac{1}{T_2} - \frac{1}{T_1}},$$
$$A = k_2 \exp\left(\frac{T_2}{T_2 - T_1}\right).$$

然而，在现实生活中，$k_i$ 的测量（以及获得它们的温度 $T_i$ 的测量）存在有限的实验误差，我们期望通过在一系列不同温度下对 $k_i$ 进行多次测量，能够得到参数 $A$ 和 $E_a$ 的更好估计。此外，阿伦尼乌斯方程基于一个物理模型，该模型在某些情况下（例如量子力学隧穿效应显著时）会失效。$^1$

现在我们面临的问题是确定哪些参数值最能拟合数据；通常，在存在噪声和误差的情况下，不存在能与所有测量值（$T_i$，$k_i$）一致的 $A$ 和 $E_a$ 的选择：这是一个*超定*系统。相反，我们寻求这些参数的值，使得模型预测的 $k$ 值在平均意义上“尽可能接近”相应温度下的测量值。

在实践中，通常对模型进行代数变换，直到数据可以绘制在图表上，并通过该图表绘制一条最佳拟合直线。通常（在本科化学课程中几乎是普遍做法），这是用纸笔完成的，最佳拟合线通过目视判断。以反应速率系数的温度依赖性的阿伦尼乌斯模型为例，方程19.1被重排为：

$$\ln k = \ln A - \frac{E_a}{RT},$$

数据点 $y_i = \ln k_i$ 对 $x_i = \frac{1}{T_i}$ 作图；如果模型成立，这些点将大致落在一条直线上（有一些散点）；参数 $\ln A$ 和 $-E_a/R$ 可以分别作为该直线的截距和斜率读出。

确定最能拟合线性参数模型的参数的问题，通过称为*线性回归*的统计技术进行更正式的处理。这也比通过一些数据拟合一条直线的问题更通用：模型本身不必是线性的，只需待确定的模型参数是线性的。例如，线性回归可用于将任何多项式拟合到一组数据点：模型函数 $y = ax^2 + bx + c$ 对其参数（$a$、$b$ 和 $c$）是线性的，尽管它显然不是 $x$ 的线性函数（另见第16.1.2节）。然而，函数 $y = a \sin(bx + c)$ 不能使用线性回归进行拟合，因为它无法重排为其参数的线性函数。

目前，我们坚持确定直线模型函数 $y = a + bx$ 的“最佳”参数 $a$ 和 $b$ 的问题，这里的“最佳”是什么意思？一个在实践中非常有效且常见的定义是，最佳参数是使*残差*（测量数据与模型数据之间的差异）平方和最小的值：

$^1$ 我们也将 $A$ 视为与温度无关，但由于它与碰撞频率相关，实际上并非如此。

## 19.1 最佳拟合线

图19.1 展示了一条最小化残差平方和的最佳拟合线。每个残差（测量值 $y_i$ 与线性拟合值 $a + bx_i$ 之间的差值）都以数值形式标出。

$$\chi^2 = \sum_i [y_i - (a + bx_i)]^2, \quad (19.2)$$

对于一组实验测量值 $(x_i, y_i)$，该公式表示计算每个测量值 $y_i$ 与模型在对应 $x_i$ 处预测的 $y$ 值之间的差值，将其平方，然后对所有测量值求和。残差及其与拟合线的关系如图19.1所示。

为了找到 $\chi^2$ 的最小值，从而得到使模型函数最佳拟合数据的参数，需要求解所谓的*正规方程*，其推导过程可在本书的在线资源中找到：[https://scipython.com/chem/normal-equations/](https://scipython.com/chem/normal-equations/)。

### 19.2 拟合最佳拟合线

对于用直线拟合 $n$ 个数据点 $(x_i, y_i)$ 的情况，我们得到 $n$ 个关于两个未知系数（$a$ 和 $b$）的线性方程：

$$\begin{aligned} y_1 &= a + bx_1, \\ y_2 &= a + bx_2, \\ &\vdots \\ y_n &= a + bx_n. \end{aligned}$$

用矩阵形式表示为：

$$\mathbf{y} = \mathbf{X}\boldsymbol{\beta},$$

其中

$$\mathbf{y} = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, \quad \mathbf{X} = \begin{pmatrix} 1 & x_1 \\ 1 & x_2 \\ \vdots & \vdots \\ 1 & x_n \end{pmatrix}, \quad \boldsymbol{\beta} = \begin{pmatrix} a \\ b \end{pmatrix}, \qquad (19.3)$$

如前所述，这些方程（通常）没有解，但使 $\mathbf{y}$ 和 $\mathbf{X}\boldsymbol{\beta}$ 之间平方差之和最小的特定系数向量 $\hat{\boldsymbol{\beta}}$ 由正规方程给出：

$$(\mathbf{X}^T\mathbf{X})\hat{\boldsymbol{\beta}} = \mathbf{X}^T\mathbf{y}.$$

即，

$$\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}. \qquad (19.4)$$

“最佳拟合参数”包含在向量 $\hat{\boldsymbol{\beta}}$ 中。

### 19.3 numpy.linalg.lstsq

执行线性最小二乘拟合的NumPy函数是 `numpy.linalg.lstsq`。它接受表示 $\mathbf{X}$ 和 $\mathbf{y}$ 的数组，并返回以下对象：

- 一个表示系数向量 $\hat{\boldsymbol{\beta}}$ 的NumPy数组，它给出了正规方程的最小二乘解；
- 残差平方和 $\chi^2$，可用作拟合优度的度量；
- 矩阵 $\mathbf{X}$ 的秩；
- $\mathbf{X}$ 的奇异值。

如果 $\hat{\boldsymbol{\beta}}$ 的计算不收敛（由于数值精度有限，或由于 $\mathbf{X}$ 和 $\mathbf{y}$ 的性质导致不存在唯一的最小二乘解），则会引发 `LinAlgError` 异常。

例如，考虑图19.1中绘制的六个数据点：

```
In [x]: x = np.array([0.7, 2, 3.5, 6, 7.5, 9])
In [x]: y = np.array([3.62, 6.36, 8.07, 17.13, 19.53, 24.91])
```

矩阵 $\mathbf{X}$ 可以通过将一列1堆叠在数组 $\mathbf{x}$ 上方并转置来构建，如下所示：

```
In [x]: X = np.vstack([np.ones(len(x)), x]).T
In [x]: X

Out[x]:
array([[1. , 0.7],
       [1. , 2. ],
       [1. , 3.5],
       [1. , 6. ],
       [1. , 7.5],
       [1. , 9. ]])
```

最小二乘解由下式给出：

```
In [x]: np.linalg.lstsq(X, y, rcond=None)
Out[x]:
(array([0.91924427, 2.58203953]),
 array([6.08473075]),
 2,
 array([13.94140915,  1.27558262]))
```

首先给出系数 $a = 0.9192$ 和 $b = 2.5820$，然后是残差平方和；$\mathbf{X}$ 的矩阵秩为2，表明其列彼此线性无关；$\mathbf{X}$ 的奇异值具有“合理”的量级（即，在计算所用的浮点精度内，不接近于零）。$^2$

相反，考虑尝试将函数 $y = ax + b + c(x + 2)$ 拟合到数据。显然，这应该会产生问题，因为基函数 $x$、$1$ 和 $x + 2$ 不是线性无关的，并且有无限多种方式选择系数 $a$、$b$ 和 $c$，它们都能同样好地拟合数据。这可以从 `numpy.linalg.lstsq` 返回的值中看出：

```
In [x]: X = np.vstack([np.ones(len(x)), x, x + 2]).T
In [x]: np.linalg.lstsq(X, y, rcond=None)

Out[x]:
(array([-0.55426509,  1.84528485,  0.73675468]),
 array([], dtype=float64),
 2,
 array([2.28284677e+01, 1.90815712e+00, 7.67869424e-16]))
```

这应该被看作一个警告：矩阵 $\mathbf{X}$ 有三列但秩为2，且第三个奇异值接近于零：最好调整基函数以消除这种退化（例如，删除 $\mathbf{X}$ 的第三列以拟合明确的直线，或用 $x^2$ 代替它以拟合二次函数）。

$^2$ 参数 `rcond=None` 抑制了关于NumPy包1.14.0版本中引入的、识别矩阵 $\mathbf{X}$ 零奇异值方式变更的警告。

### 19.4 示例

#### E19.1

##### 问题

环丙烷异构化为丙烯的速率系数在五个温度下测量，数据如下表所示。确定阿伦尼乌斯系数和活化能，并评论其数值。

| T /K | k /s⁻¹ |
|---|---|
| 700 | 1.5 × 10⁻⁵ |
| 750 | 4.9 × 10⁻⁴ |
| 800 | 5.9 × 10⁻³ |
| 850 | 4.7 × 10⁻² |
| 900 | 5.5 × 10⁻¹ |

##### 解答

如果动力学遵循阿伦尼乌斯行为，则应能将 $y \equiv \ln k$ 对 $x \equiv 1/T$ 的图拟合为一条直线，公式为

$$\ln k = \ln A - \frac{E_a}{RT}$$

该函数在参数 $a = \ln A$ 和 $b = -E_a/R$ 中是线性的，可以使用NumPy的线性最小二乘拟合函数 `np.linalg.lstsq` 进行拟合。

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.constants import R

# 实验数据：速率常数 k (s-1) 作为温度 T (K) 的函数。
T = np.array([700, 750, 800, 850, 900])
k = np.array([1.5e-5, 4.9e-4, 5.9e-3, 4.7e-2, 5.5e-1])
```

```
y = np.log(k)
X = np.vstack((np.ones(len(T)), 1/T)).T
ret = np.linalg.lstsq(X, y, rcond=None)
print('Fit parameters: {}\nSquared residuals: {}\n'
      'Rank of X: {}\nSingular values of X:{}'.format(*ret))
```

```
Fit parameters: [  35.23538457 -32334.97480231]
Squared residuals: [0.16337359]
Rank of X: 2
Singular values of X:[2.23606975e+00 2.51075716e-04]
```

```
# 获取直线截距和斜率；转换为 A 和 Ea
a, b = ret[0]
A, Ea = np.exp(a), -b * R / 1000
print(f'A = {A:.2e} s-1')
print(f'Ea = {Ea:.0f} kJ.mol-1')
```

```
A = 2.01e+15 s-1
Ea = 269 kJ.mol-1
```

这个活化能相当大，因为需要断裂一个碳-碳键来打开环丙烷环。预指数阿伦尼乌斯因子的数量级与振动频率相当，正如单分子反应所预期的那样。

为了绘制最佳拟合线，我们可以创建一个函数 `get_lnk`，它使用拟合得到的 $A$ 和 $E_a$ 值返回 $\ln k$，并在两个温度下使用它。下面将其与实验数据进行比较，显示出足够好的拟合。

```
plt.plot(1/T, np.log(k), 'x')
T1, T2 = 650, 950
def get_lnk(T):
    return np.log(A) - Ea * 1000 / R / T

plt.plot([1/T1, 1/T2], [get_lnk(T1), get_lnk(T2)])
plt.xlabel('$1/T\;/\mathrm{K^{-1}}$')
plt.ylabel('$\ln (k/\mathrm{s^{-1}})$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_231_0.png)

#### E19.2

##### 问题

气体的维里状态方程和范德华状态方程分别由下式给出：

$$p_{\text{virial}} = \frac{RT}{V_{\text{m}}} \left( 1 + \frac{B}{V_{\text{m}}} + \frac{C}{V_{\text{m}}^2} + \cdots \right),$$
$$p_{\text{vdw}} = \frac{RT}{V_{\text{m}} - b} - \frac{a}{V_{\text{m}}^2}.$$

证明第二和第三维里系数 $B$ 和 $C$ 与范德华常数 $a$ 和 $b$ 通过以下关系相关联：

$$B = b - \frac{a}{RT} \quad \text{and} \quad C = b^2.$$

文件 Ar-virial.txt（可在 https://scipython.com/chem/goc/ 获取）包含了氩气的第二维里系数作为温度 $B(T)$ 函数的测量值。将这些数据拟合到上述方程以获得 $a$ 和 $b$ 的值。与文献值 $a = 1.355 \text{ L}^2 \text{ bar mol}^{-2}$ 和 $b = 0.03201 \text{ L mol}^{-1}$ 进行比较。

##### 解答

将范德华状态方程重排为

$$p_{\text{vdw}} = \frac{RT}{V_{\text{m}}} \left( \frac{1}{1 - \frac{b}{V_{\text{m}}}} - \frac{a}{RTV_{\text{m}}} \right),$$

其中 $b/V_{\text{m}} \ll 1$，并对 $x = b/V_{\text{m}}$ 使用泰勒级数展开 $(1 - x)^{-1} = 1 + x + x^2 + \cdots$，得到

$$p_{\text{vdw}} = \frac{RT}{V_{\text{m}}} \left( 1 + \frac{b}{V_{\text{m}}} + \frac{b^2}{V_{\text{m}}^2} + \cdots - \frac{a}{RTV_{\text{m}}} \right).$$

比较维里状态方程中 $1/V_{\text{m}}$ 不同幂次的项，

$$p_{\text{virial}} = \frac{RT}{V_{\text{m}}} \left( 1 + \frac{B}{V_{\text{m}}} + \frac{C}{V_{\text{m}}^2} + \cdots \right),$$

得到

$$B = b - \frac{a}{RT} \quad \text{and} \quad C = b^2.$$

提供的数据可以使用 Matplotlib 进行绘图：

```python
import numpy as np
from scipy.constants import R
import matplotlib.pyplot as plt
```

```python
T, B = np.loadtxt('Ar-virial.txt', skiprows=3, unpack=True)
```

```python
plt.plot(T, B, 'x')
plt.xlabel('$T/\mathrm{K}$')
plt.ylabel('$B/\mathrm{cm^3\,mol^{-1}}$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_233_0.png)

将 $B(T)$ 与 $a$ 和 $b$ 联系起来的方程在范德华参数中是线性的，因此可以使用普通的线性最小二乘法进行拟合（相当于在 $B$ 对 $1/T$ 的图中找到最佳拟合直线）。
矩阵 $\mathbf{X}$ 为：

$$\mathbf{X} = \begin{pmatrix} 1 & 1/T_1 \\ 1 & 1/T_2 \\ \vdots & \vdots \\ 1 & 1/T_n \end{pmatrix},$$

给定 $B(T)$ 的测量值，

$$\mathbf{B} = \begin{pmatrix} B(T_1) \\ B(T_2) \\ \vdots \\ B(T_n) \end{pmatrix},$$

我们寻求参数向量 $\hat{\beta}$，它能最好地求解超定方程组 $B = X\beta$。$\hat{\beta}$ 的元素随后通过以下关系与范德华常数相关联：

$$\hat{\beta} = \begin{pmatrix} b \\ -\frac{a}{R} \end{pmatrix}.$$

可以像之前一样使用 `np.linalg.lstsq` 来执行拟合：

```python
X = np.vstack((np.ones(len(B)), 1/T)).T
res = np.linalg.lstsq(X, B, rcond=None)
res
```

```
(array([    36.65180953, -15156.14919878]),
 array([2.32226311]),
 2,
 array([3.46410756e+00, 2.38668255e-03]))
```

这个拟合看起来表现良好（$X$ 的秩为 2，与待拟合参数的数量相同）。为了将拟合结果与数据进行比较，只需计算 $B_{\text{fit}} = X \cdot \hat{\beta}$ 即可：

```python
plt.plot(T, B, 'x', label='observed')
beta_fit = res[0]
Bfit = X @ beta_fit
plt.plot(T, Bfit, label='van der Waals fit')
plt.xlabel('$T/\mathrm{K}$')
plt.ylabel('$B/\mathrm{cm^3\,mol^{-1}}$')
plt.legend()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_234_0.png)

为了将拟合得到的 $a$ 和 $b$ 值与提供的文献值进行比较，首先将拟合参数 $b$ 和 $-a/R$ 转换为国际单位制（例如，从 $\text{cm}^3 \text{mol}^{-1}$ 转换为 $\text{m}^3 \text{mol}^{-1}$）会比较方便。

然后，$b$ 可以很容易地转换为常用的单位 $\text{L mol}^{-1}$。将第二个拟合参数乘以 $-R$ 可以得到 $a$ 的国际单位制值：$\text{J m}^3 \text{mol}^{-2} \equiv (\text{N m}) \text{m}^3 \text{mol}^{-2} \equiv \text{Pa m}^6 \text{mol}^{-2}$，这可以使用换算因子 $1 \text{ bar} = 10^5 \text{ Pa}$ 和 $1 \text{ L}^2 = 10^6 \text{ m}^6$ 转换为 $\text{L}^2 \text{bar mol}^{-2}$。

```python
# 从拟合系数中提取范德华常数并转换为国际单位制（a 的单位为 J.m3.mol-2，b 的单位为 m3.mol-1）。
b, a = beta_fit[0] / 1.e6, -R * beta_fit[1] / 1.e6
# 现在转换为常用单位，a 的单位为 L2.bar.mol-2，b 的单位为 L.mol-1
b = b * 1000
a = a * 1.e6 / 1.e5
print(f'a = {a:2f} L2.bar.mol-2')
print(f'b = {b:4f} L.mol-1')
```

```
a = 1.260152 L2.bar.mol-2
b = 0.036652 L.mol-1
```

这些值与文献值 $a = 1.355 \text{ L}^2 \text{ bar mol}^{-2}$ 和 $b = 0.03201 \text{ L mol}^{-1}$ 相当吻合。

#### E19.3

##### 问题

文件 `VE_H2O-EtOH.txt`（可在 https://scipython.com/chem/gob/ 获取）给出了水-乙醇混合物（在 298 K 下）的超额摩尔体积随乙醇（EtOH）摩尔分数 $x_1$ 的变化关系：

```
# 水-乙醇混合物的超额摩尔体积。
# 数据来自 Grolier and Wilhelm, Fluid Phase Equilib. 6, 283 (1981)。
# x1 = 乙醇的摩尔分数，x2 = 1 - x1 = 水的摩尔分数。
x1     VmE /cm3.mol-1
0.0128 -0.0500
0.0213 -0.0880
0.0341 -0.1510
...
0.9373 -0.2220
```

数据可以按如下方式读取并绘图（图 19.2）：

```python
import numpy as np
import matplotlib.pyplot as plt
x1, VE = np.genfromtxt('VE_H2O-EtOH.txt', unpack=True, skip_header=4)
```

## 19 线性最小二乘拟合 I

![](img/7df614eef1330ce1d9472e5f5f680a70_236_0.png)

图 19.2 水-乙醇混合物的超额摩尔体积随乙醇摩尔分数的变化图。

```python
plt.plot(x1, VE, 'x')
plt.xlabel('$x_{\mathrm{EtOH}}$')
plt.ylabel('$V_{\mathrm{m}}^{\mathrm{E}} \; / \mathrm{cm}^3\mathrm{mol}^{-1}$')
```

将这些数据拟合到 Redlich–Kister 方程：

$$V_{\mathrm{m}}^{\mathrm{E}} = x_1 x_2 \sum_{k=0}^{k_{\max}} a_k (2x_2 - 1)^k$$

使用 $k_{\max} = 6$，并确定 1 L 纯水与 1 L 纯乙醇混合后的总体积。取摩尔质量 $M(\mathrm{H_2O}) = 18 \mathrm{~g~mol}^{-1}$ 和 $M(\mathrm{EtOH}) = 46 \mathrm{~g~mol}^{-1}$，以及密度 $\rho(\mathrm{H_2O}) = 1 \mathrm{~g~cm}^{-3}$ 和 $\rho(\mathrm{EtOH}) = 0.79 \mathrm{~g~cm}^{-3}$。

##### 解答

数据对该函数的最佳拟合可以使用普通的线性最小二乘法求解，因为拟合函数在参数 $a_k$ 中是线性的。用矩阵形式表示为 $\mathbf{V}_{\mathrm{m}}^{\mathrm{E}} = \mathbf{X}\beta$，其中 $\mathbf{V}_{\mathrm{m}}^{\mathrm{E}}$ 是测量的超额体积的列向量，$\beta$ 是待确定的系数的列向量：

$$\mathbf{V}_{\mathrm{m}}^{\mathrm{E}} = \begin{pmatrix} V_{\mathrm{m},1}^{\mathrm{E}} \\ V_{\mathrm{m},2}^{\mathrm{E}} \\ \vdots \\ V_{\mathrm{m},n}^{\mathrm{E}} \end{pmatrix} = \begin{pmatrix} -0.0500 \\ -0.0880 \\ \vdots \\ -0.2220 \end{pmatrix}, \quad \beta = \begin{pmatrix} a_0 \\ a_1 \\ \vdots \\ a_{k_{\max}} \end{pmatrix}.$$

矩阵 X，有时称为*设计矩阵*，为

$$\begin{pmatrix} x_{1,1}x_{2,1} & x_{1,1}x_{2,1}(2x_{2,1}-1) & x_{1,1}x_{2,1}(2x_{2,1}-1)^2 & \cdots & x_{1,1}x_{2,1}(2x_{2,1}-1)^{k_{\max}} \\ x_{1,2}x_{2,2} & x_{1,2}x_{2,2}(2x_{2,2}-1) & x_{1,2}x_{2,2}(2x_{2,2}-1)^2 & \cdots & x_{1,2}x_{2,2}(2x_{2,2}-1)^{k_{\max}} \\ \vdots & \vdots & \vdots & \cdots & \vdots \\ x_{1,n}x_{2,n} & x_{1,n}x_{2,n}(2x_{2,n}-1) & x_{1,n}x_{2,n}(2x_{2,n}-1)^2 & \cdots & x_{1,n}x_{2,n}(2x_{2,n}-1)^{k_{\max}} \end{pmatrix}$$

该矩阵有 $k_{\max} + 1$ 列，对应于 Redlich–Kister 方程中的项，有 $n$ 行，每一行对应于一对测量的摩尔分数 $(x_1, x_2)$；对于 $n$ 个数据点，乙醇的摩尔分数标记为 $x_{1,1}, x_{1,2}, \cdots, x_{1,n}$，水的摩尔分数标记为 $x_{2,1}, x_{2,2}, \cdots, x_{2,n}$。

$x_2$ 可以从 $x_1$ 计算得出，因为这是一个二元混合物且 $x_1 + x_2 = 1$。定义一个函数来创建设计矩阵是合理的：

```python
def get_design_matrix(kmax, x1):
    x2 = 1 - x1
    X = np.empty((len(x1), kmax+1))
    for k in range(0, kmax+1):
        X[:, k] = x1 * x2 * (2 * x2 - 1)**k
    return X

kmax = 6
X = get_design_matrix(kmax, x1)
```

使用 `np.linalg.lstsq` 可以轻松实现线性最小二乘拟合：

```python
res = np.linalg.lstsq(X, VE, rcond=None)
res
```

```
(array([-4.22206349, -0.93662852, -0.63128236, -1.86290358, -4.18863044,
        2.54097835,  5.9447701 ]),
 array([0.00014473]),
 7,
 array([0.6974695 , 0.30050993, 0.16334442, 0.06713332, 0.03285552,
        0.01020795, 0.0036322 ]))
```

这是一个合理的拟合，可以通过绘制数据点和拟合函数来观察（图 19.3）：

```python
# 从拟合结果中获取拟合参数 a_k。
a = res[0]
# 创建一个从 0 到 1 的精细水摩尔分数网格。
x1_grid = np.linspace(0, 1, 100)
# 获取该网格的矩阵 X 并检索相应的拟合超额体积。
X = get_design_matrix(kmax, x1_grid)

VE_fit = np.sum(a * X, axis=1)
```

## 19 线性最小二乘拟合 I

![](img/7df614eef1330ce1d9472e5f5f680a70_238_0.png)

图 19.3 水-乙醇混合物的超额摩尔体积随乙醇摩尔分数的变化，并拟合到 Redlich–Kister 方程。

```python
plt.plot(x1, VE, 'x')
plt.plot(x1_grid, VE_fit)
plt.xlabel('$x_{\mathrm{EtOH}}$')
plt.ylabel('$V_{\mathrm{m}}^{\mathrm{E}}$')
```

为了使用拟合系数，定义一个函数可能更方便，该函数接受单个乙醇摩尔分数或摩尔分数值数组，并返回相应的超额体积：

```python
def get_VE_fit(x1):
    x1 = np.atleast_1d(x1)
    X = get_design_matrix(kmax, x1)
    VE_fit = np.sum(a * X, axis=1)
    if len(x1) == 1:
        return VE_fit[0]
    return VE_fit
```

例如，当 1 L 水与 1 L 纯乙醇混合时：

```python
# 水和乙醇的摩尔质量（g.mol-1）和密度（g.cm-3）。
M_H2O, M_EtOH = 18, 46
rho_H2O, rho_EtOH = 1, 0.79

# 纯液体的体积（cm3）
V_H2O, V_EtOH = 1e3, 1e3
# 水和乙醇的摩尔数。
n_H2O = rho_H2O * V_H2O / M_H2O
n_EtOH = rho_EtOH * V_EtOH / M_EtOH
# 乙醇的摩尔分数。
x_EtOH = n_EtOH / (n_H2O + n_EtOH)
```

VE = (n_H2O + n_EtOH) * get_VE_fit(x_EtOH)
print('VmE(1 L water + 1 L ethanol) = {:.2f} cm3'.format(VE))
Vtot = V_H2O + V_EtOH + VE
print('Total volume of mixture = {:.2f} cm3'.format(Vtot))

```
VmE(1 L water + 1 L ethanol) = -68.98 cm3
Total volume of mixture = 1931.02 cm3
```

预测结果表明，当等体积的纯水和乙醇混合时，总体积会减少。

### 19.5 练习

**P19.1** *米氏方程*可用于描述酶催化反应的速率 *v*。在此模型中，酶 E 与底物 S 结合形成复合物 ES，该复合物要么释放产物 P（并再生 E），要么不发生反应而再次解离：

$$E + S \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}} ES \overset{k_2}{\longrightarrow} P + E$$

对于许多此类催化反应，发现

$$v = \frac{d[P]}{dt} = v_{\text{max}} \frac{[S]}{K_M + [S]},$$

其中 $v_{\text{max}} = k_2[E]_0 = k_2([E] + [ES])$ 是可达到的最大速率，米氏常数 $K_M = (k_{-1} + k_2)/k_1$。

胃蛋白酶是哺乳动物消化系统中的主要酶之一，它有助于将蛋白质分解成可被小肠吸收的小肽。在一项研究胃蛋白酶与蛋白质牛血清白蛋白（S）的酶动力学的实验中，反应速率 *v* 被测量为底物浓度 [S] 的函数；这些数据记录在文件 pepsin-rates.txt 中：

```
# Reaction rates, v (in mM.s-1), for enzymatic kinetics of pepsin with
# bovine serum albumin (S, in mM).
S /mM  v /mM.s-1
0.1 0.00339
0.2 0.00549
0.5 0.00875
1.0 0.01090
5.0 0.01358
10.0 0.01401
20.0 0.01423
```

实验在 35°C 和 pH 2 的条件下进行，胃蛋白酶的总浓度为 $[E]_0 = 0.028$ mM。

使用 *林-贝* 法，可以通过绘制 $1/v$ 对 $1/[S]$ 的图将米氏方程转换为线性形式。使用 `np.linalg.lstsq` 拟合数据，以获得 $K_M$、$v_{\max}$ 和 $k_2$ 的值。

**P19.2** 证明方程 19.4 在对 $n$ 个点使用模型函数 $y = a + bx$ 进行直线回归（“简单线性回归”）的情况下，可以写成如下形式：

$$\hat{\beta} = \begin{pmatrix} a \ b \end{pmatrix} \text{ 其中 } a = \frac{S_y S_{xx} - S_{xy} S_x}{n S_{xx} - S_x^2} \text{ 且 } b = \frac{n S_{xy} - S_y S_x}{n S_{xx} - S_x^2},$$

汇总统计量定义为：

$$S_x = \sum_{i=1}^n x_i, \quad S_y = \sum_{i=1}^n y_i, \quad S_{xx} = \sum_{i=1}^n x_i^2, \quad S_{xy} = \sum_{i=1}^n x_i y_i.$$

## 20 线性最小二乘拟合 II

### 20.1 参数不确定性

能够估计拟合到模型函数的参数的不确定性通常很有用。一般来说，这种估计很困难，甚至在定义上存在争议，但在常见的模型函数 $y = a + bx$ 的直线最佳拟合情况下，且仅在因变量 $y$ 中存在独立误差时，这（相对）是直接的。不幸的是，NumPy 的 `linalg.lstsq` 方法不提供此信息，我们必须回到法方程的显式解（参见问题 P19.2）：

$$a = \frac{S_y S_{xx} - S_{xy} S_x}{n S_{xx} - S_x^2},$$
$$b = \frac{n S_{xy} - S_y S_x}{n S_{xx} - S_x^2},$$

其中

$$S_x = \sum_{i=1}^n x_i, \quad S_y = \sum_{i=1}^n y_i, \quad S_{xx} = \sum_{i=1}^n x_i^2, \quad S_{xy} = \sum_{i=1}^n x_i y_i.$$

可以证明：

$$\sigma_a = \sigma_y \sqrt{\frac{S_{xx}}{n S_{xx} - S_x^2}} \quad \text{且} \quad \sigma_b = \sigma_y \sqrt{\frac{n}{n S_{xx} - S_x^2}},$$

其中 $\sigma_y$ 是 $y_i$ 值的不确定性。在实际实验中，我们可能只能估计 $\sigma_y$，例如，根据测量 $y_i$ 所用的方法和仪器的知识。在最简单的情况下，如果 $y$ 是直接测量的，可能可以不太费力地提供 $\sigma_y$ 的值。例如，如果 $y$ 是测量的长度，使用尺子时分配 $\sigma_y = 1$ mm 的值可能是合理的；对于用秒表测量的时间，$\sigma_y = 0.5$ s 大约是合适的。

然而，通常 $y$ 是由测量量的组合形成的，其不确定性可能较难确定。如果测量量 $p, q, r, \dots$ 的不确定性（随机误差）可以假设为*不相关*，一种常见的方法是使用以下公式将其不确定性传播到函数 $y = y(p, q, r, \dots)$ 的不确定性中：

$$\sigma_y = \sqrt{\left(\frac{\partial y}{\partial p}\right)^2 \sigma_p^2 + \left(\frac{\partial y}{\partial q}\right)^2 \sigma_q^2 + \left(\frac{\partial y}{\partial r}\right)^2 \sigma_r^2 + \dots} \qquad (20.1)$$

这实际上是方差 $\sigma_i^2$ 的多变量泰勒级数展开中的第一个非零项，因此只是近似的：对于高度非线性的函数 $y$，可能会给出有缺陷的结果。

在缺乏此信息的情况下，最好的做法可能是从 $y_i$ 的测量值本身估计 $\sigma_y$，而我们唯一可以与之比较的是模型函数：

$$\sigma_a \approx \sqrt{\frac{1}{n} \sum_{i=1}^n (y_i - a - bx_i)^2}.$$

不幸的是，我们不知道模型参数 $a$ 和 $b$ 的真实值；我们只有从拟合中得到的估计值。在实践中，这减少了问题的自由度（毕竟，一条直线总是可以精确地拟合两个点），上述方程应修改如下：

$$\sigma_a \approx \sqrt{\frac{1}{n-2} \sum_{i=1}^n (y_i - a - bx_i)^2}.$$

### 20.2 示例

#### E20.1

##### 问题

$n_g$ 摩尔气体在恒定体积 $V$ 下的摄氏温度 $\theta$ 作为其压力 $p$ 的函数，可能遵循理想气体定律：

$$pV = n_gRT = n_gR(\theta - \theta_0) \quad \Rightarrow \quad \theta = \frac{V}{n_gR}p + \theta_0,$$

其中 $\theta_0$ 是摄氏度下绝对零度的值。

| p /bar | θ /°C |
|---|---|
| 0.85 | −16 |
| 0.90 | 3 |
| 0.95 | 19.5 |
| 1.00 | 35 |
| 1.05 | 52.5 |
| 1.10 | 63 |

使用线性最小二乘回归估计 $\theta_0$ 的值，并估计其不确定性。

##### 解答

模型函数的形式为 $y = a + bx$，其中 $x \equiv p$，$y \equiv \theta$，$a \equiv \theta_0$，$b \equiv V/(n_gR)$。参数 $a$ 和 $b$ 的最佳拟合值可以通过线性回归找到：

$$a = \frac{S_y S_{xx} - S_{xy} S_x}{\Delta},$$
$$b = \frac{n S_{xy} - S_y S_x}{\Delta},$$

其中 $\Delta = n S_{xx} - S_x^2$，并使用以下简写表达式：

$$S_x = \sum_{i=1}^n x_i, \quad S_y = \sum_{i=1}^n y_i, \quad S_{xx} = \sum_{i=1}^n x_i^2, \quad S_{xy} = \sum_{i=1}^n x_i y_i.$$

```python
import numpy as np
import matplotlib.pyplot as plt
```

```python
x = np.array([0.85, 0.90, 0.95, 1.00, 1.05, 1.10])
y = np.array([-15.5, 3, 20, 35, 52.5, 63])
```

```python
n = len(x)
Sx, Sy, Sxx, Sxy = np.sum(x), np.sum(y), np.sum(x*x), np.sum(x*y)
Delta = n * Sxx - Sx**2
```

```python
a = (Sy * Sxx - Sxy * Sx) / Delta
b = (n*Sxy - Sy * Sx) / Delta
a, b
```

```
(-283.4380952380927, 317.7142857142826)
```

因此，我们对绝对零度的估计是 $\theta_0 = a = -283.4$ K。参数 $a$ 的不确定性为

$$\sigma_a = \sigma_y \sqrt{\frac{S_{xx}}{\Delta}},$$

但我们不知道测量温度的不确定性 $\sigma_y$ 是多少。我们能做的最好的事情是假设每次测量的 $\sigma_y$ 相同，从拟合中估计 $\sigma_y$：

$$\sigma_y \approx \sqrt{\frac{1}{n-2} \sum_{i=1}^n (y_i - a - bx_i)^2}.$$

```python
sigy = np.sqrt(np.sum((y - a - b*x)**2) / (n-2))
siga = sigy * np.sqrt(Sxx / Delta)
sigy, siga
```

```
(2.3772232701600573, 11.123585797652261)
```

我们可以将推导出的绝对零度值报告为 $-280 \pm 11^\circ$C。请注意，参数 $a$ 的不确定性远大于温度 $y_i \equiv \theta_i$ 的不确定性，因为这些值必须外推很长一段距离才能到达截距，因此对拟合的斜率 $b$ 很敏感。

另一方面，$\sigma_\theta = 2.4^\circ$C 比我们可能预期的用普通温度计测量温度的不确定性要大得多，这表明要么实验进行得不够仔细，要么理想气体近似在该气体的实验压力下不成立。

```python
# 创建一个包含两个并排子图的图形。
WIDTH, HEIGHT, DPI = 800, 400, 100
fig_kw = dict(figsize=(WIDTH/DPI, HEIGHT/DPI), dpi=DPI)
fig, ax = plt.subplots(nrows=1, ncols=2, **fig_kw)

# 左图：带有推断误差条的拟合数据。
ax[0].errorbar(x, y, sigy, fmt='x', c='k', capsize=4)
xfit = np.array([x[0], x[-1]])
ax[0].plot(xfit, a + b*xfit, 'k')
ax[0].set_xlabel(r'$p/\mathrm{bar}$')
ax[0].set_ylabel(r'$\theta/\mathrm{^{\circ}C}$')

# 右图：外推回绝对零度。
ax[1].plot(x, y, 'x', c='k')
xfit = np.array([0, x[-1]])
ax[1].plot(xfit, a + b*xfit, 'k--')
ax[1].set_xlabel(r'$p/\mathrm{bar}$')
ax[1].set_ylabel(r'$\theta/\mathrm{^{\circ}C}$')
ax[1].set_xlim(0)
plt.tight_layout()
```

### 20.3 练习

**P20.1** 使用公式 20.1 证明，参数 $p$、$q$ 和 $x$ 中不相关的随机不确定度 $\sigma_p$、$\sigma_q$ 和 $\sigma_x$ 会按以下方式传播到 $y$ 的以下函数的不确定度中（量 $a$、$b$ 和 $c$ 可视为精确已知）：

1.  $y = ap \pm bq \implies \sigma_y = \sqrt{a^2\sigma_p^2 + b^2\sigma_q^2}$
2.  $y = cpq \implies \sigma_y = |y|\sqrt{\left(\frac{\sigma_p}{p}\right)^2 + \left(\frac{\sigma_q}{q}\right)^2}$
3.  $y = a\ln(bx) \implies \sigma_y = \left|\frac{a}{x}\right|\sigma_x$
4.  $y = ae^{bx} \implies \sigma_y = |by|\sigma_x$

**P20.2** 一种测量重力加速度 $g$ 的新颖方法涉及间接测量一个倒置浸没的试管内的压力，该试管内含有少量水。Quiroga 等人$^1$ 提出的实验装置如下图 20.1 所示。

设环境压力为 $p_0$，试管的长度和横截面积分别为 $l_0$ 和 $A$，因此其体积为 $V_0 = Al_0$。将其中的 $n$ 摩尔空气视为温度为 $T$ 的理想气体，我们有 $p_0V_0 = nRT$。

当试管浸没到深度 $h$ 时，水在其中上升，内部空气被压缩至压力 $p_1$ 和体积 $V_1$，如果温度恒定，则 $p_1V_1 = p_0V_0$。新的压力为 $p_1 = p_0 + \rho gl_1$，其中 $\rho = 1\text{ g cm}^{-1}$ 是水的密度，$g$ 是重力加速度（待确定），$l_1$ 是从大水面到试管内水面顶部的测量距离。

> $^1$ Quiroga et al., *Phys. Teach.* **48**, 386 (2010).

图 20.1 用于测量重力加速度 g 的“潜水钟”装置示意图。

从上图可以清楚地看出，$V_1 = A[l_0 - (h - l_1)]$，因此

$$p_1 = \frac{l_0}{l_0 - (h - l_1)} p_0.$$

因此，

$$\left[ \frac{l_0}{l_0 - (h - l_1)} - 1 \right] p_0 = \rho g l_1.$$

也就是说，如果对不同的浸没深度 $h$ 进行 $l_1$ 的测量，那么将此方程的左侧对 $l_1$ 作图，应得到一条斜率为 $\rho g$ 的直线，由此可以推导出 $g$。

假设 $\sigma_h$ 和 $\sigma_{l_1}$（分别是 $h$ 和 $l_1$ 测量的不确定度）占主导地位且不相关，证明量

$$y = p_1 - p_0 = \left[ \frac{l_0}{l_0 - (h - l_1)} - 1 \right] p_0 = \rho g l_1$$

的不确定度为

$$\sigma_y = \frac{l_0 p_0}{[l_0 - (h - l_1)]^2} \sqrt{\sigma_h^2 + \sigma_{l_1}^2}.$$

使用以下数据，通过线性最小二乘拟合估算 $g$ 及其估算的不确定度。取 $\sigma_y$ 的平均值，使用上述公式计算。

这些数据是在环境气压为 $p_0 = 1037$ mbar 的一天收集的，使用长度为 20 cm 的试管。取 $\sigma_h = \sigma_{l_0} = 1$ mm。

```
# Measured distances, h and L1, in cm.
h = [29.9, 35., 39.9, 45.1, 50., 55., 59.9, 65., 70.1, 74.9, 80.1,
     85.1, 90.1, 95.]
L1 = [29.3, 34.3, 39.2, 44.5, 49.1, 54., 58.7, 64., 68.9, 73.5, 78.6,
      83.7, 88.6, 93.4]
```

## 21 数值积分

`scipy.integrate` 包包含用于计算定积分的方法。它可以处理正常积分（有限积分限）和反常积分（一个或多个无限积分限）。这些方法使用数值算法（自适应求积法）——有关符号积分，请参见 SymPy 包（第 35 章）。

### 21.1 单变量积分

`scipy.integrate.quad` 方法接受一个函数 `func`，以及上限和下限 `a` 和 `b`，并返回 `func` 关于其第一个变量在这些积分限之间的积分。例如，计算：

$$\int_{0}^{2} x^2 \, dx = \frac{8}{3}$$

```
In [x]: from scipy.integrate import quad

In [x]: def func(x):
   ...:     return x**2

In [x]: quad(func, 0, 2)
Out[x]: (2.666666666666667, 2.960594732333751e-14)
```

`quad` 返回一个包含两个值的元组：积分值和绝对误差的估计值。对于简单函数，通常使用匿名（`lambda`）函数：

```
In [x]: quad(lambda x: x**2, 0, 2)
Out[x]: (2.666666666666667, 2.960594732333751e-14)
```

具有奇点或不连续性的函数可能导致数值积分出现问题。考虑积分：

$$\int_{-1}^{1} \frac{\mathrm{d} x}{\sqrt{|1-4 x^{2}|}}$$

```
In [x]: f = lambda x: 1 / np.sqrt(np.abs(1 - 4*x**2))
In [x]: quad(f, -1, 1)
<ipython-input-59-8c58327d07ca>:1: RuntimeWarning: divide by zero encountered in double_scalars
  f = lambda x: 1 / np.sqrt(np.abs(1 - 4*x**2))
Out[x]: (inf, inf)
```

当发生这种情况时，可以指定一系列*断点*作为参数点。在这种情况下，问题出在 $x = \pm \frac{1}{2}$ 处的奇点，因此积分可以如下计算：

```
In [x]: quad(f, -1, 1, points=[-0.5, 0.5])
Out[x]: (2.8877542237184186, 3.632489864457966e-10)
```

要指定无限积分限，请使用 `np.inf`：$$\int_{-\infty}^{\infty} e^{-x^{2}} \mathrm{~d} x=\sqrt{\pi} \approx 1.772$$

```
In [x]: quad(lambda x: np.exp(-(x**2)), -np.inf, np.inf)
Out[x]: (1.7724538509055159, 1.4202636780944923e-08)
```

更复杂的函数可能需要额外的参数：这些参数应作为要积分的变量之后的参数，并在传递给 `quad` 的元组 `args` 中指定。例如，计算参数为 $a = \frac{5}{2}$ 和 $k = \frac{\pi}{8}$ 的积分 $$\int_{0}^{\infty} e^{-a t} \cos k t \mathrm{~d} t=\frac{a}{a^{2}+k^{2}}$$：

```
In [x]: def func(t, a, k):
   ...:     return np.exp(-a * t) * np.cos(k * t)

In [x]: a, k = 2.5, np.pi / 8

In [x]: quad(func, 0, np.inf, args=(a, k))
Out[x]: (0.39036805433229327, 7.550213632675355e-11)
```

### 21.2 二重和三重积分

`scipy.integrate` 的方法 `dblquad` 和 `tplquad` 分别计算二重和三重积分：

$$\int_a^b \int_{g(x)}^{h(x)} f(x, y) \, dy \, dx,$$
$$\int_a^b \int_{g(x)}^{h(x)} \int_{q(x,y)}^{r(x,y)} f(x, y, z) \, dz \, dy \, dx.$$

请注意，除了最外层积分外，所有积分的积分限都必须作为可调用对象（例如，Python 函数）提供，因为它们可能依赖于其他变量。例如，计算函数 $f(x, y) = xy^3$ 在由直线 $y = x$ 和抛物线 $y = x^2$ 所围成区域上的积分。直线和曲线在 $x = 0$ 和 $x = 1$ 处相交，并且由于在 $0 < x < 1$ 时 $y = x^2$ 位于 $y = x$ 下方，因此积分为

$$I = \int_0^1 \int_{x^2}^x xy^3 \, dy \, dx.$$

该区域如图 21.1 所示，可以使用 Matplotlib 生成：

```
python
x = np.linspace(0, 1.2, 1000)
h = x**2
g, h = x**2, x

plt.plot(x, h, c="k")
plt.plot(x, g, c="k")
plt.fill_between(x[x <= 1], g[x <= 1], h[x <= 1])
plt.xlabel('$x$')
plt.ylabel('$y$')
plt.show()
```

图 21.1 由直线 $y = x$ 和曲线 $y = x^2$ 所围成的区域。

这个特定的积分可以解析计算：

$$I = \int_0^1 \left[ \frac{1}{4}xy^4 \right]_{y=x^2}^{y=x} \mathrm{d}x = \int_0^1 \frac{1}{4}x^5 - \frac{1}{4}x^9 \mathrm{d}x$$
$$= \left[ \frac{1}{24}x^6 - \frac{1}{40}x^{10} \right]_0^1 = \frac{1}{60}.$$

数值上，使用 `dblquad`，函数必须定义为最内层变量（y）作为第一个参数，其积分限本身定义为最外层变量（x）的函数：

```
In [x]: from scipy.integrate import dblquad

In [x]: def func(y, x):
   ...:     return x * y**3

In [x]: g = lambda x: x**2     # lower limit of y-integral

In [x]: h = lambda x: x        # upper limit of y-integral

In [x]: a, b = 0, 1            # limits of the x-integral

In [x]: dblquad(func, a, b, g, h)
Out[x]: (0.016666666666666666, 5.826435989325954e-16)
```

在数值误差范围内，结果为 $\frac{1}{60}$。

要计算该区域的面积，只需对函数 $f(x, y) = 1$ 进行积分：

```
In [x]: dblquad(lambda y, x: 1, 0, 1, g, h)
Out[x]: (0.16666666666666666, 2.7755575615628914e-15)
```

并且，确实：

$$\int_0^1 \int_{x^2}^x \mathrm{d}y \mathrm{d}x = \int_0^1 x - x^2 \mathrm{d}x = \frac{1}{2} - \frac{1}{3} = \frac{1}{6}.$$

类似的方法可以用于三重积分，例如在三维空间上的积分。单位球的体积在笛卡尔坐标系中可以表示为正八分之一区域积分的八倍：

$$8 \int_0^1 \int_0^{\sqrt{1-x^2}} \int_0^{\sqrt{1-x^2-y^2}} \mathrm{d}z \mathrm{d}y \mathrm{d}x,$$

使用 `tplquad`，内层积分限再次表示为匿名函数：

```
In [x]: A, _ = tplquad(lambda z, y, x: 1,
              0, 1,
              lambda x: 0, lambda x: np.sqrt(1 - x**2),
```

## 21 数值积分

```python
lambda x, y: 0, lambda x, y: np.sqrt(1 - x**2 - y**2))
```

```python
In [x]: 8*A
Out[x]: 4.188790204786391
```

在数值误差范围内，这等于 $4\pi/3$。
用球坐标表示的相同体积为

$$\int_0^{2\pi} \int_0^{\pi} \int_0^1 r^2 \sin \theta \, dr d\theta d\phi.$$

```python
In [x]: from scipy.integrate import tplquad
In [x]: tplquad(lambda phi, theta, r: r**2 * np.sin(theta),
               0, 1,
               lambda theta: 0, lambda theta: np.pi,
               lambda theta, phi: 0, lambda theta, phi: 2*np.pi)
Out[x]: (4.18879020478639, 4.650491330678174e-14)
```

### 21.3 示例

#### E21.1

*量子力学中的一些积分*

```python
import numpy as np
from scipy.integrate import quad, dblquad, tplquad
```

(a) 一维谐振子基态波函数为

$$\psi_0(q) = Ne^{-q^2/2}$$

其中，相对于平衡位置的位移 $x$ 已被缩放为无量纲量 $q = (\mu k/\hbar^2)^{1/4}x$，$\mu$ 是振子质量，$k$ 是力常数。使用这种位移缩放，经典振子的转折点为 $q_{\pm} = \pm 1$，因此隧穿概率（即振子被发现在经典极限之外的概率）为

$$P(q > q_+) + P(q < q_-) = 2P(q > q_+) = 2 \int_{q_+}^{\infty} |\psi_0(q)|^2 \, dq.$$

这个积分只能通过数值方法计算。首先，根据以下要求确定归一化常数：

$$\langle \psi_0 | \psi_0 \rangle = 1 \quad \Rightarrow N^2 \int_{-\infty}^{\infty} |\psi_0(q)|^2 \, dq = 1$$

```python
def func(q):
    return np.exp(-q**2)
```

```python
I, err = quad(func, -np.inf, np.inf)
N = 1 / np.sqrt(I)
N
```

```
0.7511255444649425
```

事实上，这个积分可以解析求解，其值为 $I = \sqrt{\pi}$，因此 $N = \pi^{-1/4}$：

```python
np.pi**-0.25
```

```
0.7511255444649425
```

隧穿概率为：

```python
I, err = quad(func, 1, np.inf)
Ptunnelling = 2 * N**2 * I
Ptunnelling
```

```
0.1572992070502851
```

约为 16%。

(b) 矩形箱中的二维粒子波函数为：

$$\psi_{n,m}(x, y) = N \sin\left(\frac{n\pi x}{L_x}\right) \sin\left(\frac{m\pi y}{L_y}\right),$$

其中粒子被限制在 $0 < x < L_x$ 和 $0 < y < L_y$ 的零势能区域内；$n = 1, 2, 3, \ldots$ 和 $m = 1, 2, 3, \ldots$ 是量子数。归一化常数 $N$ 确保 $\langle \psi_{n,m} | \psi_{n,m} \rangle = 1$。为了求出它，计算以下表达式中的积分并重新整理得到 $N$：

$$N^2 \int_0^{L_y} \int_0^{L_x} \sin^2\left(\frac{n\pi x}{L_x}\right) \sin^2\left(\frac{m\pi y}{L_y}\right) \, \mathrm{d}x \, \mathrm{d}y = 1$$

虽然这个积分不难解析求解，结果为 $N = 2/\sqrt{L_x L_y}$，但我们也可以使用 `dblquad`：

```python
def func(x, y, n, m, Lx, Ly):
    """Return the square of the 2D particle-in-a-box wavefunction."""
    return (np.sin(n * np.pi * x / Lx) * np.sin(m * np.pi * y / Ly))**2

# Example parameters: box dimensions (length units) and quantum numbers.
Lx, Ly = 1.5, 2.5
n, m = 2, 1
# Evaluate the integral of the square of the unnormalized wavefunction.
```

```python
I, unc = dblquad(func, 0, Ly, lambda y: 0, lambda y: Lx, args=(n, m, Lx, Ly))
# The normalization constant is the reciprocal of the square root of this integral.
N = 1 / np.sqrt(I)
N
```

```
1.0327955589886444
```

（单位是长度的倒数）。这与解析结果相同：

```python
2 / np.sqrt(Lx*Ly)
```

```
1.0327955589886444
```

(c) 以下电子-电子排斥积分出现在氦原子波函数的近似处理中：

$$I = \langle 11|11 \rangle = \langle \varphi_1(\mathbf{r}_1)\varphi_1(\mathbf{r}_2)|\frac{1}{r_{12}}|\varphi_1(\mathbf{r}_1)\varphi_1(\mathbf{r}_2)\rangle,$$

其中

$$\varphi_1(\mathbf{r}_i) = \sqrt{\frac{Z^3}{\pi}} e^{-Zr_i}$$

是电子 $i$ 占据的类氢 1s 轨道，电子间距离 $r_{12} = \sqrt{r_1^2 - 2r_1r_2\cos\theta + r_2^2}$，$\theta$ 是位置矢量 $\mathbf{r}_1$ 和 $\mathbf{r}_2$ 之间的角分离。

这个积分可以解析求解，其值为 $5Z/8$，但这里展示一种数值方法。

首先注意，积分是在六个坐标上进行的：在球坐标中，$r_1, \theta_1, \phi_1, r_2, \theta_2, \phi_2$：

$$I = \left(\frac{Z^3}{\pi}\right)^2 \int_0^{2\pi} \int_0^{\pi} \int_0^{\infty} \int_0^{2\pi} \int_0^{\pi} \int_0^{\infty} \frac{e^{-2Zr_1}e^{-2Zr_2}}{r_{12}} r_1^2 \sin\theta_1 r_2^2 \sin\theta_2 \, dr_1 \, d\theta_1 \, d\phi_1 \, dr_2 \, d\theta_2 \, d\phi_2$$

对称性允许我们对 $\phi_1$ 和 $\phi_2$ 进行积分，也可以对 $\theta_2$ 积分（令 $\theta = \theta_1$：我们需要电子的角分离，因此可以固定一个电子并改变另一个以获得所有需要的 $\theta$ 值）。这引入了 $2\pi \cdot 2\pi \cdot 2 = 8\pi^2$ 的因子，并将积分简化为三个坐标上的积分：

$$I = \left(\frac{Z^3}{\pi}\right)^2 8\pi^2 \int_0^{\infty} \int_0^{\infty} \int_0^{\pi} \frac{e^{-2Zr_1}e^{-2Zr_2}}{r_{12}} r_1^2 r_2^2 \sin\theta_1 \, d\theta_1 \, dr_1 \, dr_2$$

```python
def psi1(r, Z=1):
    return np.sqrt(Z**3 / np.pi) * np.exp(-Z * r)
```

```python
def func(theta1, r2, r1, Z=1):
    return ( (psi1(r1, Z) * psi1(r2, Z) * r1 * r2)**2 * np.sin(theta1)
             / np.sqrt(r1**2 + r2**2 - 2*r1*r2*np.cos(theta1))
             )
```

```python
Z = 1
I, unc = tplquad(func, 0, np.inf,
                lambda r1: 0, lambda r1: np.inf,
                lambda r1, theta1: 0, lambda r1, theta1: np.pi,
                args=(Z,))
I *= 8 * np.pi**2
I, unc
```

```
(0.6250000692531371, 1.489297783794502e-08)
```

在数值误差范围内，这等于 5/8。

#### E21.2

##### 问题

将初始压力为 1 atm 的气态氮气在 298 K 下等温压缩至 200 bar 并装入 15 L 的潜水气瓶中，需要做多少功？假设 N$_2$ 遵循范德华状态方程，

$$p = \frac{nRT}{V - nb} - \frac{n^2a}{V^2}$$

参数为 $a = 1.370 \text{ L}^2 \text{ bar mol}^{-2}$ 和 $b = 0.0387 \text{ L mol}^{-1}$。

求出 $V_1$，然后使用以下功的表达式：

$$w = -\int_{V_1}^{V_2} p \, dV,$$

比较通过解析积分和使用 `scipy.integrate.quad` 数值积分得到的 $w$ 值。同时，将结果与假设 N$_2$ 表现为理想气体时进行的相同分析进行比较。

##### 解答

如果过程是等温的，则温度 $T = 298 \text{ K}$ 恒定。设初始压力为 $p_1 = 101325 \text{ Pa}$，体积为 $V_1$（待确定）。最终压力和体积为 $p_2 = 2 \times 10^7 \text{ Pa}$ 和 $V_2 = 15 \text{ L} = 1.5 \times 10^{-2} \text{ m}^3$。

在国际单位制中，范德华参数为 $a = 0.137 \text{ m}^6 \text{ Pa mol}^{-2}$ 和 $b = 3.87 \times 10^{-5} \text{ m}^3 \text{ mol}^{-1}$。

```python
import numpy as np
from numpy.polynomial import Polynomial
from scipy.integrate import quad

# Define some quantities
R = 8.314                # Gas constant, J.K-1.mol-1
T = 298                  # Temperature (K)
p1 = 101325              # Initial pressure (Pa)
p2, V2 = 2.e7, 1.5e-2    # Final pressure (Pa) and volume (m3)
a, b = 0.137, 3.87e-5    # van der Waals parameters (m6.Pa.mol-2 and m3.mol-1)
```

首先，我们需要知道被压缩气体的物质的量 $n$，从而得到气体的初始体积 $V_1$。重新整理范德华方程得到：

$$pV^2(V - nb) = nRTV^2 - n^2a(V - nb)$$
$$\Rightarrow abn^3 - aVn^2 + V^2(bp + RT)n - pV^3 = 0.$$

这是一个关于 $n$ 的三次方程，可以解析求解，但数值处理更容易：

```python
# A NumPy Polynomial representing the cubic equation in n.
poly = Polynomial([-p2 * V2**3, V2**2 * (b*p2 + R*T), -a * V2, a * b])
roots = poly.roots()
roots
```

```
array([133.6509615 +296.59957559j, 133.6509615 -296.59957559j,
       120.29497623  +0.j        ])
```

在三个根中，只有一个实数根，因此我们仍然处于范德华方程有效的相空间区域。提取这个值并显式地去掉其（零）虚部，得到 $n$：

```python
np.isreal(roots)
```

```
array([False, False,  True])
```

```python
n = roots[np.isreal(roots)][0].real
n
```

```
120.29497623236388
```

将其与假设理想气体行为得到的值进行比较，可以看出存在微小差异：nideal = p2 * V2 / R / T
nideal

121.08628931873625

然而，对于1 atm压力下的这部分氮气体积，理想气体定律可以很好地近似：

V1 = n * R * T / p1
V1

2.9414208226397256

对于范德华气体，功积分可以解析求解：

$$w = -\int_{V_1}^{V_2} p \, dV = -\int_{V_1}^{V_2} \left( \frac{nRT}{V - nb} - \frac{n^2 a}{V^2} \right) dV$$
$$= -nRT \ln\left( \frac{V_2 - nb}{V_1 - nb} \right) - n^2 a \left( \frac{1}{V_2} - \frac{1}{V_1} \right).$$

term1 = -n * R * T * np.log((V2 - n*b) / (V1 - n * b))
term2 = -n**2 * a * (1/V2 - 1/V1)
work = term1 + term2
print(work)

1552012.608838411

这大约是1.55 MJ。为完整起见，与假设气体为理想气体所需的功进行比较：

work_ideal = -n * R * T * np.log(V2 / V1)
work_ideal

1573230.4681104904

或1.57 MJ：略大一些，因为理想气体分子间没有吸引力。

采用数值方法：

def p(V, n, R, T, a, b):
    return n * R * T / (V - n * b) - n**2 * a / V**2

wp, err = quad(p, V1, V2, args=(n, R, T, a, b))
print(-wp, err)

1552012.6088384124 0.004105310628183645

不出所料，这与上面找到的解析值很接近。

### 21.4 练习

**P21.1** 计算在298 K下将H$_2$压缩至200 bar所需的功（每千克）。这对应于燃烧焓的多大比例？取$m(\text{H}_2) = 2 \text{ g mol}^{-1}$，并将氢气视为范德华气体，参数为$a = 0.2476 \text{ L}^2 \text{ bar mol}^{-2}$，$b = 0.02661 \text{ L mol}^{-1}$。摩尔燃烧焓为$\Delta_c H_m^\ominus(\text{H}_2) = -286 \text{ kJ mol}^{-1}$。

对甲烷重复此练习，使用数值$m(\text{CH}_4) = 16 \text{ g mol}^{-1}$，$a = 2.300 \text{ L}^2 \text{ bar mol}^{-2}$，$b = 0.04301 \text{ L mol}^{-1}$，$\Delta_c H_m^\ominus(\text{CH}_4) = -891 \text{ kJ mol}^{-1}$。评论两种气体之间的差异。

## 22 使用scipy.optimize进行优化

### 22.1 多变量最小化和最大化

一个常见的数值任务是找到函数的最大值或最小值。这实际上是同一个问题，因为$f(x)$的最小值就是$-f(x)$的最大值，因此本章我们将只讨论最小化。

`scipy.optimize`包包含有用的`minimize`例程，它实现了几种不同的最小化算法。下面将对此进行描述，但你应该意识到，对于任意函数，不能保证特定算法会找到所需的最小值（在某些情况下，甚至找不到任何最小值）。通常，`scipy.optimize.minimize`调用的输出会提供有用的信息来帮助分析任何问题。

一些最小化算法只需要函数本身（可能是多个变量的函数），$f(x_1, x_2, \dots)$，实现为Python函数`fun`，以及使该函数最小化的参数的初始猜测，$\mathbf{x}_0 = (x_1^{(0)}, x_2^{(0)}, \dots)$，作为适当长度的元组`x0`提供：

scipy.optimize.minimize(fun, x0, ...)

以一个简单的一维例子为例，考虑函数$f(x) = x^2 - 4x + 8$。这个二次函数在$x = 2$处有一个最小值，这可以通过微分轻松验证。默认的最小化算法几乎可以使用任何初始猜测找到这个点：

In [x]: def fun(x):
   ...:     return x**2 - 4 * x + 8

In [x]: minimize(fun, (0,))     # 初始猜测，x0 = 0
Out[x]:
      fun: 4.0
 hess_inv: array([[0.5]])
      jac: array([5.96046448e-08])
message: 'Optimization terminated successfully.'
    nfev: 6
    nit: 2
    njev: 3
  status: 0
 success: True
     x: array([2.00000002])

返回的对象总结了算法的进行过程。此对象中最重要的信息如下：

- fun: 4.0 – 函数在最小值处的值为4；
- success: True 和 message: 'Optimization terminated successfully.' – 优化成功；
- nfev: 6 – 进行了六次函数评估；
- nit: 2 – 算法进行了两次迭代；
- x: array([2.00000002]) – 使$f(x)$最小化的参数的收敛值确实是2。

返回对象中的其他条目与函数的一阶和二阶导数（*雅可比矩阵*和*海森矩阵*）有关，此处不作描述。

这是一个可能出错的例子：考虑函数$f(\theta) = \cos \theta$。

In [x]: def f(theta):
   ...:     return np.cos(theta)

In [x]: minimize(f, (0,))        # 初始猜测，theta0 = 0
Out[x]:
      fun: 1.0
 hess_inv: array([[1]])
      jac: array([-7.4505806e-09])
 message: 'Optimization terminated successfully.'
    nfev: 2
     nit: 0
    njev: 1
   status: 0
 success: True
     x: array([0.])

这里，我们以一个恰好落在函数最大值上的猜测（$\theta^{(0)} = 0$）开始最小化，而默认算法未能从那里找到下坡的路径。注意，在这种情况下没有报告警告或错误：用户需要检查返回的最小值是否合理。

这个问题的一个解决方案是使用更好的猜测开始，例如$\theta^{(0)} = 1$（你对函数了解得越多越好）：

In [x]: minimize(f, (1,))
Out[x]:
fun: -0.9999999999887697
hess_inv: array([[1.00540073]])
jac: array([4.74601984e-06])
message: 'Optimization terminated successfully.'
nfev: 14
nit: 3
njev: 7
status: 0
success: True
x: array([3.14159739])

现在，$\cos \theta$有无限多个最小值，返回哪一个将取决于初始猜测：这里，从$\theta^{(0)} = 1$开始导致了最近的最小值，在$\theta = \pi$处。如果我们从$\theta^{(0)} = 10$这样的猜测开始，返回的最小值将是$\theta = 3\pi$处的那个。

或者，可以选择不同的最小化算法，使用`method`参数。¹ 直接搜索的Nelder-Meld方法（不需要函数导数，因此如果初始化在函数的驻点上，不太可能出错）将是一个不错的选择：

In [x]: minimize(f, (0,), method="Nelder-Mead")   # 初始猜测，theta0 = 0
Out[x]:
final_simplex: (array([[3.1415625],
       [3.141625 ]]), array([-1., -1.]))
      fun: -0.9999999995453805
 message: 'Optimization terminated successfully.'
     nfev: 56
      nit: 28
    status: 0
   success: True
         x: array([3.1415625])

对于多变量示例，考虑二维函数

$$f(x, y) = x^2 - ax - xy + by + 4y^2,$$

其中$a$和$b$是常数。

In [x]: def f(X, a, b):
   ...:     x, y = X
   ...:     return x**2 - a*x - x*y + b*y + 4*y**2

注意，Python函数应该接收要进行最小化的变量（$x$和$y$）作为一个*序列*（列表、元组、NumPy数组等）。这个序列在这里被命名为X，其内容被解包到变量x和y中以供使用。任何额外的参数（常数$a$和$b$）跟在这个对象后面，并通过`args`参数传递给`minimize`方法。例如，使用$a=4, b=10$：

In [x]: X0 = (0, 0)    # x和y的初始猜测

In [x]: minimize(f, X0, args=(4, 10))    # 使用常数 a=4, b=10
Out[x]:
    fun: -8.2666666666662827
    hess_inv: array([[0.54192027, 0.06855076],
           [0.06855076, 0.13374671]])
    jac: array([3.57627869e-06, 1.43051147e-06])
    message: 'Optimization terminated successfully.'
    nfev: 21
    nit: 6
    njev: 7
    status: 0
    success: True
    x: array([ 1.46666866, -1.06666624])

也就是说，最小值位于$(x, y) = \left(\frac{44}{30}, -\frac{16}{15}\right)$。

### 22.2 单变量最小化和最大化

`scipy.optimize.minimize_scalar`方法提供了一种更方便的方式来最小化单变量函数。在其最简单的用法中，不需要初始猜测：

In [x]: def f(x):
    ...:     return x**2 - 4 * x + 8

In [x]: minimize_scalar(f)
Out[x]:
    fun: 4.0
    message: '\nOptimization terminated successfully;\nThe returned value satisfies the termination criteria\n(using xtol = 1.48e-08 )'
    nfev: 9
    nit: 4
    success: True
    x: 2.0

然而，如果能够*框定*所需的最小值，可能会更快、更有效，特别是对于具有多个最小值的函数。例如，函数

$$f(x) = \left(\frac{x}{10}\right)^2 + \sin x$$

如图22.1所示。对于连续标量函数$f(x)$，如果$a < b < c$，且$f(b) <$，则点$(a, f(a))$、$(b, f(b))$和$(c, f(c))$被称为框定了一个最小值。

## 22.2 单变量最小化与最大化

![](img/7df614eef1330ce1d9472e5f5f680a70_263_0.png)

图 22.1 一个标量函数 $f(x) = (\frac{x}{10})^2 + \sin x$，具有多个极小值；靠近 $x = 0$ 的极小值被点 $a$、$b$ 和 $c$ 所界定。

$f(a)$ 和 $f(b) < f(c)$。粗略地说，如果 $f(b)$ 小于 $f(a)$ 和 $f(c)$，并且函数是连续的，那么在 $a$ 和 $c$ 之间必然存在一个极小值。

```
In [x]: def f(x):
   ...:     return (x/10)**2 + np.sin(x)

In [x]: minimize_scalar(f, bracket=(-4, 0, 1))
Out[x]:
    fun: -0.9758098306412542
    message: '\nOptimization terminated successfully;\nThe returned value satisfies the termination criteria\n(using xtol = 1.48e-08 )'
    nfev: 13
    nit: 9
    success: True
    x: -1.5399916226762196
```

选择不同的区间会导致不同的极小值：

```
In [x]: minimize_scalar(f, bracket=(15, 16, 19))
Out[x]:
    fun: 1.9264465683873035
    message: '\nOptimization terminated successfully;\nThe returned value satisfies the termination criteria\n(using xtol = 1.48e-08 )'
    nfev: 14
    nit: 10
    success: True
    x: 16.933261653884006
```

### 22.3 示例

#### E22.1

##### 变分原理应用于箱中粒子

一维箱中粒子系统是量子力学中最简单的系统之一，可以精确求解。一个质量为 $M$ 的粒子被限制在某个势能为零的有限区域内（即该区域外的势垒为无穷大）。因此，薛定谔方程为

$$\hat{H}\psi = -\frac{\hbar^2}{2M}\frac{d^2\psi}{dx^2} + V(x) = E\psi,$$

其中，这里我们将箱子中心置于原点：

$$V(x) = \begin{cases} 0 & -\frac{L}{2} \le x \le \frac{L}{2} \\ \infty & x < -\frac{L}{2} \text{ and } x > \frac{L}{2} \end{cases}$$

该方程的解是一个标准练习，给出以下波函数和能量：

$$\psi(x) = \begin{cases} \sqrt{\frac{2}{L}} \sin\left(\frac{\pi n x}{L}\right) & n \text{ even} \\ \sqrt{\frac{2}{L}} \cos\left(\frac{\pi n x}{L}\right) & n \text{ odd} \end{cases}$$

以及 $$E_n = \frac{n^2 \hbar^2 \pi^2}{2ML^2} = \frac{n^2 h^2}{8ML^2},$$

其中量子数 $n = 1, 2, 3, \dots$

变分原理意味着，一个近似波函数 $\phi(x)$ 的期望能量将大于或等于基态能量 $E_1$。

$$\langle E \rangle = \frac{\langle \phi | \hat{H} | \phi \rangle}{\langle \phi | \phi \rangle} \ge E_1.$$

在确定系统波函数和能量的变分方法中，会构建一个依赖于某些参数 $a_1, a_2, \dots, a_m$ 的近似波函数，并使其能量期望值相对于这些参数最小化。本例将使用箱中粒子系统来演示该方法，因为我们可以将近似值与已知的精确值进行比较。

所选的近似波函数将是 $x$ 的多项式。为方便起见，我们将使用哈特里原子单位制，其中 $\hbar = 1$，并取 $M = 1$ 和 $L = 2$，这样“箱子”位于 $-1 \le x \le 1$ 之间。这相当于一个电子处于长度为 $2a_0$ 的箱子中的情况，其中 $a_0 = 52.9$ pm 是玻尔半径。那么基态能量为 $\pi^2/8 = 1.2337$ $E_h$，单位为哈特里，$E_h = 4.3597 \times 10^{-18}$ J。

```
import numpy as np
from numpy.polynomial import Polynomial
import matplotlib.pyplot as plt
```

```
# 粒子质量，箱子长度。
mass, L = 1, 2
# x轴上的点网格，用于绘图。
x = np.linspace(-1, 1, 1000)

def psi(n):
    """返回量子数为 n 的精确箱中粒子波函数。"""
    if n % 2:
        return np.cos(np.pi * n * x / L)
    return np.sin(np.pi * n * x / L)

def E(n):
    return (n * np.pi)**2/ 2 / mass / L**2
```

```
def plot_wavefunction(n):
    plt.plot(x, psi(n))
    plt.xlabel(r'$x\;/a_0$')
    plt.ylabel(r'$\psi(x)\;/a_0^{-1/2}$')

# 我们关注基态，n=1。
n = 1
plot_wavefunction(n)
```

![](img/7df614eef1330ce1d9472e5f5f680a70_265_0.png)

为了构建一个近似此基态的多项式波函数，注意 $\psi_1$ 是一个*偶*函数：$\psi_1(-x) = \psi(x)$，因此我们只需要包含 $x$ 的偶次幂。此外，一阶近似是四次多项式，因为二次多项式的系数受到 $\phi(-1) = \phi(1) = 0$ 和归一化条件的约束。具体来说，这个二次多项式可以写成

$\phi_0 = N(x^2 + b)$,

其中 $\phi_0(1) = 0$ 意味着 $b = -1$。归一化条件 $\langle\phi_0|\phi_0\rangle = 1$ 则约束了常数 $N = \pm\sqrt{15/16}$。$\pm\phi_0(x)$ 都是具有相同能量的有效近似：由于我们之前选择 $\psi(x)$ 为正，选择

$\phi_0 = \sqrt{15/16}(1 - x^2)$

提供了直接的比较。该状态的能量期望值为

$\langle\phi_0|\hat{H}|\phi_0\rangle = -\frac{\hbar^2}{2M} \int_{-1}^{1} \phi_0 \frac{d^2\phi_0}{dx^2} dx = -\frac{1}{2} \cdot \frac{15}{16} \int_{-1}^{1} (1 - x^2)(-2) dx = \frac{15}{16} \left[x - \frac{x^3}{3}\right]_{-1}^{1} = \frac{15}{8} \cdot \frac{2}{3} = \frac{5}{4}.$

这个能量 $1.25E_h$ 确实大于真实的基态能量 $1.2337E_h$（并且考虑到我们实际上还没有优化任何东西，已经相当接近了）。

现在考虑偶数阶 $2m \ge 4$ 的多项式的一般情况。与之前相同的两个约束条件适用，我们可以将未归一化的试探波函数写为：

$\phi_m = -(1 + \sum_{k=1}^{m} a_k) + \sum_{k=1}^{m-1} a_k x^{2k} + x^{2m}$,

其构造满足条件 $\phi_m(-1) = \phi_m(1) = 0$。

我们需要函数来根据系数参数 $a_k$ 设置多项式，并计算归一化积分和瑞利-里兹比 $\langle E \rangle = \langle \phi | \hat{H} | \phi \rangle / \langle \phi | \phi \rangle$：

```
def phi_t(a):
    """
    返回未归一化的试探波函数，近似为多项式，
    系数 a[k]（按 x 的幂次从小到大排序）。
    """
    ncoeffs = len(a) * 2 + 3
    coeffs = np.zeros(ncoeffs)
    coeffs[0] = -(1 + sum(a))
    coeffs[2:ncoeffs-1:2] = a
    coeffs[-1] = 1
    return Polynomial(coeffs)
```

```
def get_N2(phi):
    """返回归一化常数的平方，<phi|phi>。"""
    den = (phi * phi).integ()
    return den(1) - den(-1)

def rayleigh_ritz(a):
    """返回瑞利-里兹比，<phi|H|phi> / <phi|phi>。"""
    phi = phi_t(a)
    phipp = phi.deriv(2)
    num = -(phi * phipp).integ() / 2

    N2 = get_N2(phi)
    return (num(1) - num(-1)) / N2
```

接下来，我们可以编写一个函数，使用 scipy.optimize.minimize 来最小化给定近似级别下相对于 $a_k$ 的 $\langle E \rangle$：

```
from scipy.optimize import minimize

def get_approx(m):
    """通过最小化 <phi|H|phi> / <phi|phi> 来获取最优参数 a_k。"""

    # 参数的初始猜测：全部设为1。
    a0 = [1] * m
    res = minimize(rayleigh_ritz, a0)
    return res
```

效果如何？

```
E1 = E(1)
mmax = 7
Eapprox = [None] * (mmax+1)
Eapprox[1] = 5 / 4
a = {}

for m in range(2, 7):
    res = get_approx(m)
    Eapprox[m] = res['fun']
    a[m] = res['x']

print('m       <E>/Eh   error')
error_ppm = [None] * (mmax+1)
for m in range(1, 7):
    # 近似误差，单位为百万分之一。
    error_ppm[m] = (Eapprox[m] - E1) / E1 * 1.e6
    print(f'{m:.7f} {Eapprox[m]:.7f} {error_ppm[m]:>9.3f} ppm')
```

```
m       <E>/Eh   error
1.0000000 1.2500000 13211.836 ppm
2.0000000 1.2337224    17.676 ppm
3.0000000 1.2337066     4.888 ppm
4.0000000 1.2337043     3.015 ppm
5.0000000 1.2337025     1.559 ppm
6.0000000 1.2337013     0.577 ppm
```

## 22 使用 scipy.optimize 进行优化

![](img/7df614eef1330ce1d9472e5f5f680a70_268_0.png)

图 22.2 使用项数递增的多项式函数，箱中粒子系统基态能量近似误差的改进。

即使只有一个变分项也能显著改善近似（从 13,221 ppm = 0.13% 改善到 18 ppm），这可以从上面的输出和下面代码生成的图（图 22.2）中看出。

```
plt.plot(range(1, mmax+1), error_ppm[1:], 'o-')
plt.ylim(0, 30)
plt.xlabel(r'$m$')
plt.ylabel(r'Eigenvalue approximation error /ppm')
```

```
# 精确的基态波函数。
plt.plot(x, psi(n), label=r'$\psi$')

def get_phi_approx(m):
    """返回归一化的近似波函数 phi_1，阶数为 m。"""
    if m == 1:
        return np.sqrt(15/16) * (1 - x**2)
    phi = phi_t(a[m])
    if phi(0) < 0:
        phi = - phi
    return phi(x) / np.sqrt(get_N2(phi))

for m in range(1, mmax):
    plt.plot(x, get_phi_approx(m), label=f'$\phi_{m}$')
plt.xlabel(r'$x/a_0$')
plt.ylabel(r'$\psi(x)/a_0^{-1/2}$')
plt.legend()
```

### 22.4 练习

**P22.1** 普朗克分布描述了*黑体*发射的能量密度随波长的依赖关系：

$$u(\lambda, T) = \frac{8\pi^2hc}{\lambda^5} \frac{1}{e^{hc/\lambda k_B T} - 1},$$

请确定在温度为 300 K（室温）、1,800 K（铁的熔点）、5800 K（太阳表面温度）和 11,000 K（蓝超巨星参宿七的温度）时，该分布最大值对应的波长。

*维恩位移定律*预测，最大发射波长与 $1/T$ 成正比：

$$\lambda_{\max}T = b,$$

其中 $b$ 是一个常数，称为*维恩位移常数*。

利用上述计算确定 $b$ 的值，并将其与 *scipy.constants* 模块中提供的“精确”值进行比较。

**P22.2** 一维四次谐振子的特征是其势能与位移的四次方成正比。取量子力学四次谐振子的哈密顿量为

$$\hat{H} = -\frac{\hbar^2}{2\mu} \frac{\mathrm{d}^2}{\mathrm{d}x^2} + \frac{1}{2}kx^4,$$

请通过以下方式，使试探波函数 $\psi = \exp(-\alpha x^2/2)$ 的期望能量 $\langle E \rangle$ 关于其参数 $\alpha$ 最小化：(a) 使用 `scipy.optimize.minimize` 或 `scipy.optimize.minimize_scalar` 进行数值求解；(b) 通过对 $\langle E \rangle$ 关于 $\alpha$ 求导进行解析求解。

提示：首先定义无量纲量 $q = (k\mu/\hbar^2)^{1/6}x$。这将简化薛定谔方程为

$$-\frac{1}{2} \frac{\mathrm{d}^2\psi}{\mathrm{d}q^2} + \frac{1}{2}q^4\psi = E'\psi,$$

其中能量 $E'$ 以 $(k\hbar^4/\mu^2)^{1/3}$ 为单位。

对于解析解，定义

$$I_n = \int_{-\infty}^{\infty} q^{2n} \mathrm{e}^{-\alpha q^2} \, \mathrm{d}q,$$

通过分部积分推导递推关系

$$I_n = \frac{2n-1}{2\alpha} I_{n-1},$$

并注意 $I_0 = \sqrt{\pi/\alpha}$。

## 23 振动光谱

### 23.1 谐振子模型

双原子分子振动的最简单模型是一维谐振子，其势能与原子沿核间轴偏离平衡位置 $x$ 的位移平方成正比：$V(x) = \frac{1}{2}kx^2$，其中 $x = r - r_e$，$r$ 是瞬时原子间距，$r_e$ 是平衡键长。键的*力常数* $k$ 是衡量键“刚度”的指标：更强的键（$k$ 值更高）需要更大的力来拉伸，并且在给定的平衡位移下储存更多的势能。因此，谐振子的哈密顿量为

$$\hat{H} = -\frac{\hbar^2}{2\mu} \frac{\mathrm{d}^2}{\mathrm{d}x^2} + \frac{1}{2}kx^2,$$

其中 $\mu = m_1m_2/(m_1 + m_2)$ 是两个原子的约化质量。

谐振子之所以重要，是因为它可以用来近似任何真实势能在其平衡点附近的行为，并且其对应的薛定谔方程 $\hat{H}\psi = E\psi$ 可以精确求解。求解该方程的第一步，

$$-\frac{\hbar^2}{2\mu} \frac{\mathrm{d}^2\psi}{\mathrm{d}x^2} + \frac{1}{2}kx^2\psi = E\psi$$

是进行变量代换，引入无量纲量 $q = (\mu k/\hbar^2)^{1/4}x$：

$$-\frac{1}{2} \frac{\mathrm{d}^2\psi}{\mathrm{d}q^2} + \frac{1}{2}q^2\psi = \frac{E}{\hbar\omega}\psi, \qquad (23.1)$$

其中 $\omega = \sqrt{k/\mu}$ 是经典振子频率。方程 23.1 的解是一维谐振子波函数和能量，由振动量子数 $v = 0, 1, 2, \dots$ 定义：

$$\psi_v(q) = N_v H_v(q) \exp(-q^2/2) \quad \text{且} \quad E_v = \hbar\omega(v + \frac{1}{2}),$$

其中 $N_v = (\sqrt{\pi} 2^v v!)^{-1/2}$ 是归一化常数，$H_v(q)$ 是 $v$ 阶厄米多项式，定义为

$$H_v(q) = (-1)^v e^{q^2} \frac{d^v}{dq^v} \left(e^{-q^2}\right).$$

前几个厄米多项式如下所列：

$$H_0(q) = 1$$
$$H_1(q) = 2q$$
$$H_2(q) = 4q^2 - 2$$
$$H_3(q) = 8q^3 - 12q$$
$$H_4(q) = 16q^4 - 48q^2 + 12$$

厄米多项式遵循一个有用的递推关系：

$$H_{v+1}(q) = 2q H_v(q) - 2v H_{v-1}(q),$$

因此，给定前两个多项式 $H_0 = 1$ 和 $H_1 = 2q$，就可以计算出所有其他多项式。

### 23.2 示例 E23.1

scipy.special 包包含函数 hermite，它返回一个厄米多项式对象。例如：

```python
from scipy.special import hermite

H2 = hermite(2)    # H_2(q) = 4q^2 - 2
print(H2(3))       # 4.3^2 - 2
```

```
34.00000000000001
```

因此，可以使用 NumPy 和 Matplotlib 计算并绘制任何振动量子数 $v$ 的谐振子波函数。

```python
import numpy as np

def psi_v(q, v):
    """Return the harmonic oscillator wavefunction, psi_v, at q."""
    Nv = 1 / np.sqrt( np.sqrt(np.pi) * 2**v * np.math.factorial(v))
    Hv = hermite(v)
    return Nv * Hv(q) * np.exp(-q**2 / 2)
```

```python
import matplotlib.pyplot as plt

q = np.linspace(-4, 4, 500)
def plot_psi(q, v):
    psi = psi_v(q, v)
    plt.plot(q, psi, label=f'$v={v}$')
    plt.xlabel(r'$q$')
    plt.ylabel(r'$\psi_v$')
plot_psi(q, 0)
plot_psi(q, 1)
plt.legend()
```

我们可以通过积分相应的概率分布来验证波函数是归一化的：

> $$\int_{-\infty}^{\infty} |\psi_v(q)|^2 dq = 1$$

使用 scipy.integrate.quad：

```python
from scipy.integrate import quad

def P_v(q, v):
    """Return the probability distribution function for psi_v."""
    return psi_v(q, v)**2

v = 0
area, abserr = quad(P_v, -np.inf, np.inf, args=(v,))
print('area =', area)
```

```
area = 1.0
```

谐振子概率分布的一个重要特征是，振子在其经典转折点之外被发现的概率是有限的，这种现象被称为*量子力学隧穿*（另见示例 E21.1）。

转折点出现在经典振子的动能为零且其总能量为势能时。在我们的无量纲单位中，

$$\frac{E}{\hbar\omega} = \frac{1}{2}q_{\pm}^2 \Rightarrow \nu + \frac{1}{2} = \frac{1}{2}q_{\pm}^2,$$

因此

$$q_{\pm} = \pm\sqrt{2\nu + 1}$$

这可以在谐振子概率密度函数的图上标出，并且可以通过积分 $|\psi_{\nu}|^2$ 在 $q > q_+$ 和 $q < q_-$ 区域的值来计算隧穿概率。

```python
def get_A(v):
    """Return the classical oscillator amplitude for state v."""
    return np.sqrt(2*v + 1)

def plot_tunnelling(v):
    """Plot the |psi_v(q)|^2 and illustrate the tunnelling effect."""

    P = P_v(q, v)

    # Plot the probability density distribution and store the line colour.
    line, = plt.plot(q, P, label=f'$\nu={v}$')
    c = line.get_color()

    # Get the classical oscillator amplitude; q_+ = A, q_- = -A.
    A = get_A(v)
    # The probability of tunnelling is the area outside -A < q < +A.
    P_tunnel = 2 * quad(P_v, A, np.infty, args=(v,))[0]
    print(f'v={v} tunnelling probability = {P_tunnel:.4f} ({P_tunnel*100:.2f}%)')

    # Indicate the tunnelling as a shaded region.
    plt.vlines([-A, A], 0, P_v(A, v), color=c)
    plt.fill_between(q[q < -A], P[q < -A], fc=c, alpha=0.2)
    plt.fill_between(q[q > +A], P[q > +A], fc=c, alpha=0.2)

    # Some tidying: remove the top and right frame borders
    ax = plt.gca()
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
    # Label the axes and ensure the plot y-axis starts at 0.
    plt.xlabel(r'$q$')
    plt.ylabel(r'$|\psi_{\nu}(q)|^2$')
    plt.ylim(0)

plot_tunnelling(0)
plot_tunnelling(4)
plt.legend()
```

## 23 振动光谱

将量子力学概率分布与经典概率分布进行比较也很有帮助。为了推导后者，我们考虑势能 $V(x) = \frac{1}{2}kx^2$ 的（经典）运动方程：

$$F = -\frac{\mathrm{d}V}{\mathrm{d}x} = ma \Rightarrow -kx = \mu \frac{\mathrm{d}^2x}{\mathrm{d}t^2} \Rightarrow \frac{\mathrm{d}^2x}{\mathrm{d}t^2} = -\omega^2x,$$

其中 $\omega = \sqrt{k/\mu}$。求解这个微分方程得到经典轨迹：

$$x(t) = A \sin(\omega t + \phi),$$

其中 $\phi$ 是由初始条件决定的相位因子，振幅由 $V(A) = E$ 决定（在转折点处，所有能量都是势能），因此 $A = \sqrt{2E/k}$。运动是周期性的，周期为 $T = 2\pi/\omega$。

经典概率密度分布 $P_{\mathrm{cl}} \, \mathrm{d}x$ 可以认为正比于振子在其运动的每个无穷小区域 $\mathrm{d}x$ 内所花费的时间 $\mathrm{d}t$：

$$P_{\mathrm{cl}} \, \mathrm{d}x = \frac{\mathrm{d}t}{T}$$

因此，

$$P_{\mathrm{cl}} = \frac{N}{T} \frac{\mathrm{d}t}{\mathrm{d}x}, \quad \text{其中} \quad \frac{\mathrm{d}t}{\mathrm{d}x} = \left( \frac{\mathrm{d}x}{\mathrm{d}t} \right)^{-1} = [A\omega \cos(\omega t + \phi)]^{-1}$$

$$P_{\mathrm{cl}} = \frac{N}{2\pi} \frac{1}{A \cos(\omega t + \phi)} = \frac{N}{2\pi} \frac{1}{\sqrt{A^2 - x^2}},$$

其中归一化常数 $N$ 必须满足

$$\int_{-A}^{A} P_{\mathrm{cl}} \, \mathrm{d}x = 1,$$

由此得到 $N = 2$。因此，归一化的经典概率密度函数为

$$P_{\text{cl}} = \frac{1}{\pi} \frac{1}{\sqrt{A^2 - x^2}}.$$

注意，这个函数在转折点 $\pm A$ 处趋于无穷大（尽管 $P_{\text{cl}}$ 下的面积是有限的）。它在 $x = 0$ 处取得最小值：在平衡点，振子运动最快（此时其所有能量都是动能）。

```python
def P_cl(q, A):
    return 1/np.pi / np.sqrt(A**2 - q**2)

def plot_QM_and_classical_probabilities(q, v):
    P_qm_v = P_v(q, v)
    A = get_A(v)
    P_cl_v = P_cl(q, A)

    plt.plot(q, P_cl_v, label='classical')
    plt.plot(q, P_qm_v, label=f'quantum, $v={v}$')
    ymax = 1
    # As an alternative to pyplot.plot, pyplot.vlines([x1, x2, ...], y1, y2)
    # plots vertical lines between y-coordinates y1 and y2 at x = x1, x2, ...
    plt.vlines([-A, A], 0, ymax, ls='--')
    plt.ylim(0, ymax)
    plt.xlabel('$q$')
    plt.ylabel('$P(q)$')
    plt.legend()
```

量子谐振子的基态（$v = 0$）概率密度函数与其经典对应物截然不同：

```python
q = np.linspace(-3, 3, 1000)
plot_QM_and_classical_probabilities(q, 0)
```

然而，随着能量增加，量子模型和经典模型之间的一致性会更好（这种现象称为*对应原理*）。

```python
q = np.linspace(-8, 8, 1000)
P_plot_QM_and_classical_probabilities(q, 20)
```

只要在不太小的空间区间 $a \leq q \leq b$ 内寻找振子，量子概率分布在该区域的平均值就接近经典分布。

### 23.3 练习

**P23.1** 通过在一系列宽度合适的常数区间上对 $|\psi_v(q)|^2$ 取平均以平滑其峰值，比较谐振子 $v=20$ 激发振动态的经典和量子力学概率密度分布。

## 24 莫尔斯振子

谐振近似不能很好地模拟真实双原子分子在较高振动态下的行为。真实的原子间势能不是抛物线：真实分子在高激发下会解离。此外，真实分子的振动态随着振动量子数 $v$ 的增加而收敛，而谐振近似预测的是由 $E_v = \hbar\omega(v + \frac{1}{2})$（其中 $\omega$ 是振子角频率）给出的无限等间距能级阶梯。$^1\text{H}^{35}\text{Cl}$ 的势能和能级如图 24.1 所示，并与谐振近似进行了比较。

一个更好的真实分子模型是*莫尔斯振子*：

$$V(x) = D_e \left[1 - e^{-ax}\right]^2,$$

其中 $D_e$ 是分子的解离能（从势能底部测量），参数 $a = \sqrt{k_e/2D_e}$，$k_e = (d^2V/dx^2)_e$ 是势阱底部的键力常数。

莫尔斯振子的薛定谔方程可以精确求解，相应的能量通常（以波数单位）写为

$$G(v) = \omega_e(v + \frac{1}{2}) - \omega_e x_e(v + \frac{1}{2})^2,$$

其中

$$\omega_e = \frac{a}{2\pi c} \sqrt{\frac{2D_e}{\mu}} \quad \text{和} \quad \omega_e x_e = \frac{\omega_e^2}{4D_e}$$

分别是平衡谐振频率和非谐性常数。对于大多数双原子分子，$v = 0$ 基态和 $v = 1$ 第一激发态之间的能隙 $G(1) - G(0)$ 约为 $1000 \text{ cm}^{-1}$。这些状态的布居数之比为

$$\frac{n_1}{n_0} = \exp\left(-\frac{\Delta E}{k_{\text{B}}T}\right) = \exp\left(-\frac{[G(1) - G(0)]hc}{k_{\text{B}}T}\right),$$

在室温下计算结果小于 1%：几乎所有分子都处于 $v=0$ 基态。

对应于跃迁 $v=0 \rightarrow 1$ 的基频振动带，出现在波数

$$\tilde{\nu}_{0\rightarrow 1} = G(1) - G(0) = \omega_{\text{e}} - 2\omega_{\text{e}}x_{\text{e}}$$

*倍频带*（$\Delta v > 1$）预计出现在波数

$$\tilde{\nu}_{0\rightarrow v} = G(v) - G(0) = \omega_{\text{e}}v - \omega_{\text{e}}x_{\text{e}}v(v+1).$$

### 24.1 示例

#### E24.1

*从振动光谱推断莫尔斯参数*

CO 分子的振动光谱显示基频带在 $2143 \text{ cm}^{-1}$，第一倍频带在 $4260 \text{ cm}^{-1}$。

这些信息可用于估算莫尔斯参数 $D_{\text{e}}$ 和 $a$，从而估算键强度和最大振动能级。

观测到的带可用于估算参数 $\omega_e$ 和 $\omega_e x_e$：

$$\tilde{\nu}_{0\rightarrow 1} = \omega_e - 2\omega_e x_e = 2143 \text{ cm}^{-1},$$
$$\tilde{\nu}_{0\rightarrow 2} = 2\omega_e - 6\omega_e x_e = 4260 \text{ cm}^{-1}.$$

因此，

$$\omega_e x_e = \frac{1}{2}(2\tilde{\nu}_{0\rightarrow 1} - \tilde{\nu}_{0\rightarrow 2}),$$
$$\omega_e = \tilde{\nu}_{0\rightarrow 1} + 2\omega_e x_e.$$

```python
nu_0_1, nu_0_2 = 2143, 4260
wexe = (2*nu_0_1 - nu_0_2)/2
we = nu_0_1 + 2*wexe
print(f'we = {we} cm-1, wexe = {wexe} cm-1.')
```

we = 2169.0 cm-1, wexe = 13.0 cm-1.

根据莫尔斯振子模型，

$$D_e = \frac{\omega_e^2}{4\omega_e x_e} \text{ 和}$$
$$a = 2\pi c \omega_e \sqrt{\frac{\mu}{2D_e}},$$

其中 $\mu$ 是分子的约化质量。

```python
import numpy as np
from scipy.constants import h, c, N_A, u
import matplotlib.pyplot as plt

# Dissociation energy (measured from the potential minimum, cm-1).
De = we**2 / 4 / wexe
# Reduced mass of (12C)(16O) (kg).
mu = 12 * 16 / (12 + 16) * u
# Convert everything to SI units in calculating a: De /J = hc.De /cm-1
a = 2 * np.pi * (c * 100) * we * np.sqrt(mu / 2 / (De * h * (c * 100)))
# Convert a from m-1 to A-1.
a *= 1.e-10
print(f'De = {De:.0f} cm-1, a = {a:.1f} A-1')
```

De = 90472 cm-1, a = 2.3 A-1

莫尔斯参数 $D_e$ 是从势能底部测量的解离能。键强度是将分子从其基态（$v=0$，能量为 $G(0) = \frac{1}{2}\omega_e - \frac{1}{4}\omega_e x_e$）解离所需的能量。

```python
E0 = we / 2 - wexe / 4
D0 = De - E0
# Convert dissociation energy, D0, to kJ.mol-1.
```

## 24 莫尔斯振子

```python
bond_strength = D0 * h * (c * 100) * N_A / 1000
print(f'CO bond strength = {bond_strength:.0f} kJ.mol-1')
```

CO bond strength = 1069 kJ.mol-1

振动能级随着量子数 $v$ 的增加而收敛；最高能级 $v_{\text{max}}$ 由以下条件给出：

$$\frac{\mathrm{d}G(v)}{\mathrm{d}v} = 0$$
$$\Rightarrow \omega_{\text{e}} - 2\omega_{\text{e}}x_{\text{e}}(v_{\text{max}} + \frac{1}{2}) = 0$$
$$\Rightarrow v_{\text{max}} = \frac{\omega_{\text{e}}}{2\omega_{\text{e}}x_{\text{e}}} - \frac{1}{2}$$

```python
vmax = int(we / 2 / wexe - 0.5)
print(f'vmax = {vmax}')
```

vmax = 82

为了绘制势能曲线和能级，需要创建一个键位移数组 $x = r - r_{\text{e}}$，并使用莫尔斯振子的 $V(x)$ 公式：

```python
# 键位移值网格，x = r - re，单位为埃。
x = np.linspace(-0.6, 2, 1000)
# 莫尔斯振子势能。
V = De * (1 - np.exp(-a*x))**2
```

我们将把能级绘制为位于经典转折点之间的水平线，这些转折点位于势能曲线上。将上述 $V(x)$ 公式对任意能级 $E_v$ 进行整理，可发现这些转折点位于：

$$x_{\pm} = -\frac{1}{a} \ln \left( 1 \mp \sqrt{\frac{E_v}{D_{\text{e}}}} \right).$$

```python
# 绘制莫尔斯振子势能。
plt.plot(x, V)
plt.xlabel(r'$(r - r_{\mathrm{e}})/\mathrm{\AA}$')
plt.ylabel(r'$D_{\mathrm{e}}/\mathrm{cm}^{-1}$')
plt.ylim(0, De)

# 振动量子数和相应能量的数组。
v = np.arange(0, vmax+1, 1, dtype=int)
Ev = np.array([we * (v+0.5) - wexe * (v+0.5)**2])
# 经典转折点。
xm = - np.log(1 + np.sqrt(Ev / De)) / a
xp = - np.log(1 - np.sqrt(Ev / De)) / a
# 在 xm 和 xp 之间，以 Ev 为高度绘制能级水平线。
plt.hlines(Ev, xm, xp)
```

### 24.1 示例

![](img/7df614eef1330ce1d9472e5f5f680a70_283_0.png)

## 25 求解常微分方程

常微分方程（ODEs）可以使用 `scipy.integrate.solve_ivp`（“求解初值问题”）进行数值求解。此方法求解*一阶*微分方程；要解高阶方程，必须将其分解为一阶方程组，如下所述。

### 25.1 单个一阶常微分方程

一阶常微分方程的一般形式为：

$$\frac{dy}{dt} = f(t, y),$$

其中 $f(t, y)$ 是自变量（例如时间 $t$）和 $y$ 本身的某个函数；所求的解 $y(t)$ 通常以某种由*初始条件*决定的方式随时间变化：即在某个特定时间（例如 $t = 0$）$y$ 的已知值。具体来说，考虑一个一级反应 A $\rightarrow$ P 的动力学，其速率常数为 $k$。自变量是时间 $t$；我们寻找的解是 $y(t) = [A](t)$，即反应物浓度随时间变化的函数；这个解取决于初始浓度 $y(0) = [A]_0$，这是已知的。一级动力学由以下微分方程概括：

$$\frac{d[A]}{dt} = -k[A],$$

或者，将反应物浓度表示为 $y$，方程为 $dy/dt = -ky$：在这种情况下，右侧函数 $f(t, y) = -ky$ 不依赖于 $t$（尽管我们当然期望 $y$ 依赖于 $t$）。

这个微分方程的解析解很容易得到：

$$[A](t) = [A]_0 e^{-kt},$$

但 `solve_ivp` 也可以用来给出数值解。我们需要提供：

- 一个 Python 函数，给定 $t$ 和 $y$，返回 $dy/dt$ 作为 $f(t, y)$；
- 所需解的时间起始值和结束值，作为一个元组 ($t_0$, $t_f$)；以及
- 初始条件 $y_0$。

```python
def dydt(t, y):
    return -k * y

soln = solve_ivp(dydt, (t0, tf), [y0])
```

（注意，即使只有一个初始条件（如此处所示），也必须以 `list`（或类似序列）的形式提供。返回的对象 `soln` 包含有关解的信息，如下一个示例所述。）

#### 示例：$N_2O_5$ 的分解

$N_2O_5$ 的分解是一级反应，速率常数 $k = 5 \times 10^{-4} \text{ s}^{-1}$。给定初始浓度 $[N_2O_5] = 0.02 \text{ mol dm}^{-3}$，2 小时后 $N_2O_5$ 的浓度是多少？

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# 一级反应速率常数，单位 s-1。
k = 5.0e-4
# N2O5 的初始浓度，单位 mol.dm-3。
y0 = 0.02
# 积分的起始和结束时间点（单位 s）。
t0, tf = 0, 2 * 60 * 60

def dydt(t, y):
    """在时间 t 返回 dy/dt = f(t, y)。"""
    return -k * y

# 对微分方程进行积分。
soln = solve_ivp(dydt, (t0, tf), [y0])
print(soln)
```

返回的对象打印如下：

```
message: 'The solver successfully reached the end of the integration interval.'
 nfev: 50
 njev: 0
  nlu: 0
  sol: None
status: 0
success: True
t: array([0.00000000e+00, 4.61789293e-01, 5.07968222e+00, 5.12586115e+01,
       5.13047904e+02, 2.37586665e+03, 4.14917646e+03, 5.96008698e+03,
       7.20000000e+03])
t_events: None
y: array([[0.02       , 0.01999538, 0.01994927, 0.01949393, 0.01547473,
       0.00610149, 0.0025153 , 0.00101769, 0.00054751]])
y_events: None
```

该解在 50 次函数评估后成功获得，并报告了 t 和 y 的初始、中间和最终值。2 小时（7,200 秒）后 N₂O₅ 的浓度为 5.48 × 10⁻⁴ mol dm⁻³，这与解析解一致：

```python
In [x]: y0 * np.exp(-k * tf)
Out[x]: 0.0005464744489458512    # mol.dm-3
```

用于确定 y(t_f) 值的九个时间点（作为返回解中的数组 t 给出）是由 ODE 求解器算法选择的。为了以更高的分辨率跟踪反应物浓度随时间的变化，可以提供一个合适的时间点序列作为参数 `t_eval`：

```python
In [x]: # 对微分方程进行积分，在 21 个时间点报告。
In [x]: t_eval = np.linspace(t0, tf, 21)
   ...: soln = solve_ivp(dydt, (t0, tf), [y0], t_eval=t_eval)

In [x]: t, y = soln.t, soln.y[0]

In [x]: t
Out[x]:
array([    0.,   360.,   720.,  1080.,  1440.,  1800.,  2160.,  2520.,
       2880.,  3240.,  3600.,  3960.,  4320.,  4680.,  5040.,  5400.,
       5760.,  6120.,  6480.,  6840.,  7200.])

In [x]: y
Out[x]:
array([0.02       , 0.0167054 , 0.01395191, 0.0116484 , 0.00972759,
       0.00812852, 0.00679511, 0.00567696, 0.0047402 , 0.00395862,
       0.00330752, 0.00276439, 0.00230921, 0.00192808, 0.00161016,
       0.00134539, 0.00112455, 0.00093947, 0.00078467, 0.00065544,
       0.00054751])
```

更好的是，将 `dense_output` 参数设置为 `True` 会定义一个名为 `sol` 的 `OdeSolution` 对象作为返回对象之一。可以调用它来生成任意中间时间点的插值解：

```python
# 求解 ODE
soln = solve_ivp(dydt, (t0, tf), [y0], dense_output=True)
# 在 41 个时间点评估解 y(t)。
t = np.linspace(t0, tf, 41)
y = soln.sol(t)[0]
```

![](img/7df614eef1330ce1d9472e5f5f680a70_287_0.png)

图 25.1 控制 [N₂O₅] 分解的常微分方程的数值解和解析解。

```python
# 绘制并比较数值解和精确解。
plt.plot(t, y, 'o', color='k', label=r'solve_ivp')
plt.plot(t, y0 * np.exp(-k*t), color='gray', label='Exact')
plt.xlabel('t /s')
plt.ylabel('[N_2O_5](t) /mol.dm-3')
plt.legend()
plt.show()
```

图 25.1 所示的结果图表明，在这种情况下，数值算法能够准确地跟踪真实解。

### 25.2 耦合的一阶常微分方程组

给定一组包含多个因变量 $y_1(t), y_2(t), \ldots, y_n(t)$ 的耦合一阶常微分方程：

$$\frac{dy_1}{dt} = f_1(y_1, y_2, \ldots, y_n; t),$$
$$\frac{dy_2}{dt} = f_2(y_1, y_2, \ldots, y_n; t),$$
$$\ldots$$
$$\frac{dy_n}{dt} = f_n(y_1, y_2, \ldots, y_n; t).$$

可以使用 `solve_ivp` 获得每个方程的数值解。在这种情况下，提供的函数必须接收 $y_i$ 的瞬时值作为一个序列例如一个列表，并返回其导数的另一个序列，顺序相同。因此，该函数的形式如下：

```python
def deriv(t, y):
    # y = [y1, y2, y3, ...] is a sequence of dependent variables.
    dy1dt = f1(y, t)    # calculate dy1/dt as f1(y1, y2, ..., yn; t)
    dy2dt = f2(y, t)    # calculate dy2/dt as f2(y1, y2, ..., yn; t)
    # ... etc
    # Return the derivatives in a sequence such as a tuple:
    return dy1dt, dy2dt, ..., dyndt
```

作为一个简单的例子，考虑以下一级反应序列：

A → B

## 25 求解常微分方程

```python
t0, tf = 0, 40

def deriv(t, y, k1, k2):
    """Return dy_i/dt for each y_i at time t."""
    y1, y2 = y
    dy1dt = -k1 * y1
    dy2dt = k1 * y1 - k2 * y2
    return dy1dt, dy2dt

# Integrate the differential equation.
soln = solve_ivp(deriv, (t0, tf), y0, dense_output=True, args=(k1, k2))
print(soln.message)

t = np.linspace(t0, tf, 200)
A, B = soln.sol(t)
# The concentration, [P], is determined by conservation.
P = A0 - A - B

plt.plot(t, A, label=r'$\mathrm{[A]}$')
plt.plot(t, B, label=r'$\mathrm{[B]}$')
plt.plot(t, P, label=r'$\mathrm{[P]}$')
plt.xlabel(r'$t\;/\mathrm{s}$')
plt.ylabel(r'$\mathrm{conc.\;/mol\,.dm^{-3}}$')
plt.legend()
plt.show()
```

所得解（如图25.2所示）与第11章的解析解吻合良好。

`solve_ivp`使用的默认算法是'RK45'，一种显式龙格-库塔方法，对于许多问题来说，这是一种很好的通用方法。然而，有一类常见的微分方程，包括化学动力学中出现的许多方程，被称为*刚性*方程。如果一个数值方法在积分区间内需要采取的步长相对于精确解的平滑性而言过小，则该问题被称为刚性问题。当常微分方程中的项代表以非常不同的时间尺度变化的变量时（例如，当化学反应机理涉及具有非常不同速率常数的反应步骤时），刚性问题经常出现。如果你怀疑你的常微分方程是刚性的，可以尝试'Radau'、'BDF'和'LSODA'方法。通过在`solve_ivp`调用中向`method`参数传递一个字符串来指定方法，如本章末尾的示例E25.1所示。

### 25.3 单个二阶常微分方程

一个具有单个因变量的$n$阶微分方程可以写成$n$个因变量的$n$个一阶微分方程组；采用这种形式，可以使用`solve_ivp`来求解二阶及更高阶的常微分方程，如下例所示。

![](img/7df614eef1330ce1d9472e5f5f680a70_290_0.png)

图25.2 描述反应序列 A → B → P 的常微分方程的数值解，速率常数为 $k_1 = 1 \text{ s}^{-1}$ 和 $k_2 = 0.1 \text{ s}^{-1}$，初始浓度 $[A]_0 = 1 \text{ mol dm}^{-3}$，$[B]_0 = [P]_0 = 0$。

考虑一个由质量 $m$ 和弹簧（力）常数 $k$ 表征的谐振子的运动方程：当位移平衡位置距离为 $x$ 时，恢复力为 $-kx$，因此

$$F = m \frac{d^2x}{dt^2} \Rightarrow \frac{d^2x}{dt^2} = -\omega^2 x,$$

其中 $\omega = \sqrt{k/m}$。该方程可以分解为以下两个一阶方程：

$$\frac{dx_1}{dt} = x_2,$$
$$\frac{dx_2}{dt} = -\omega^2 x_1,$$

其中 $x_1$ 对应于 $x$，$x_2$ 对应于 $dx/dt$。

同样，这个微分方程有一个众所周知的解析解，因此与数值方法的比较很简单（图25.3）：

```python
# Mass (kg), force constant (N.m-1)
m, k = 1, 2
omega = np.sqrt(k / m)

# Oscillator initial conditions (position, m, and velocity, m.s-1).
x0 = 0.01, 0
# Initial and final time points for the integration (s).
t0, tf = 0, 10
```

![](img/7df614eef1330ce1d9472e5f5f680a70_291_0.png)

图25.3 谐振子常微分方程的数值解和精确解，质量 $m = 1$ kg，力常数 $k = 2$ N m$^{-1}$，初始条件 $x(0) = 1$ cm，$v(0) = 0$。

```python
def deriv(t, x, omega):
    """Return dx_1/dt and dx_2/dt = dx_1^2/dt^2 time t."""
    x1, x2 = x
    dx1dt = x2
    dx2dt = -omega**2 * x1
    return dx1dt, dx2dt

# Integrate the differential equation.
soln = solve_ivp(deriv, (t0, tf), x0, dense_output=True, args=(omega,))
print(soln.message)

t = np.linspace(t0, tf, 200)
x, v = soln.sol(t)

plt.plot(t, x, label=r'$x$')
plt.plot(t, v, label=r'$v$')
plt.xlabel(r'$t\;\mathrm{s}$')
plt.ylabel(r'$x\;\mathrm{m}$, $v\;\mathrm{m\,s^{-1}}$')
plt.legend()
plt.show()
```

### 25.4 示例

#### E25.1

平流层中臭氧形成的一个简单机理包括以下四个反应（称为*查普曼循环*）：

$$\begin{aligned} \text{O}_2 + h\nu &\rightarrow 2\text{O} & k_1 &= 3 \times 10^{-12} \text{ s}^{-1} \\ \text{O}_2 + \text{O} + \text{M} &\rightarrow \text{O}_3 + \text{M} & k_2 &= 1.2 \times 10^{-33} \text{ cm}^6 \text{ molec}^{-2} \text{ s}^{-1} \\ \text{O}_3 + h\nu' &\rightarrow \text{O} + \text{O}_2 & k_3 &= 5.5 \times 10^{-4} \text{ s}^{-1} \\ \text{O} + \text{O}_3 &\rightarrow 2\text{O}_2 & k_4 &= 6.9 \times 10^{-16} \text{ cm}^3 \text{ molec}^{-1} \text{ s}^{-1} \end{aligned}$$

其中 M 是一个非反应性的第三体，其浓度取为所考虑高度处的总空气分子浓度。这些反应导致 [O]、[O$_3$] 和 [O$_2$] 的以下速率方程：

$$\begin{aligned} \frac{\text{d}[\text{O}_2]}{\text{d}t} &= -k_1[\text{O}_2] - k_2[\text{O}_2][\text{O}][\text{M}] + k_3[\text{O}_3] + 2k_4[\text{O}][\text{O}_3], \\ \frac{\text{d}[\text{O}]}{\text{d}t} &= 2k_1[\text{O}_2] - k_2[\text{O}_2][\text{O}][\text{M}] + k_3[\text{O}_3] - k_4[\text{O}][\text{O}_3], \\ \frac{\text{d}[\text{O}_3]}{\text{d}t} &= k_2[\text{O}_2][\text{O}][\text{M}] - k_3[\text{O}_3] - k_4[\text{O}][\text{O}_3]. \end{aligned}$$

速率常数适用于25公里的高度，其中 [M] = $9 \times 10^{17}$ molec cm$^{-3}$。

这个机理可以使用数值微分方程求解器建模，尽管更合理的是采用稳态近似，它预测的臭氧和原子氧的平衡浓度由下式给出：

$$[\text{O}_3] = \sqrt{\frac{k_1 k_2}{k_3 k_4}} [\text{O}_2][\text{M}]^{\frac{1}{2}}, \quad \frac{[\text{O}]}{[\text{O}_3]} = \frac{k_3}{k_2[\text{O}_2][\text{M}]}.$$

以下代码使用 scipy.integrate.solve_ivp 对上述常微分方程进行数值积分，并将结果与上述稳态值进行比较。

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# Reaction rate constants.
k1 = 3.e-12      # O2 + hv -> 2O      (s-1)
k2 = 1.2e-33     # O2 + O + M -> O3 + M (cm6.molec-2.s-1)
k3 = 5.5e-4      # O3 + hv' -> O + O2   (s-1)
k4 = 6.9e-16     # O + O3 -> 2O2       (cm3.molec-1.s-1)

def deriv(t, c, M):
    """ Return the d[X]/dt for each species."""
    O2, O, O3 = c
    dO2dt = -k1*O2 - k2*M*O*O2 + k3*O3 + 2*k4*O*O3
    dOdt = 2*k1*O2 - k2*M*O*O2 + k3*O3 - k4*O*O3
    dO3dt = k2*M*O*O2 - k3*O3 - k4*O*O3
    return dO2dt, dOdt, dO3dt

# Total molecule concentration, M, and O2 concentration, cO2.
M = 9.e17
cO2 = 0.21*M
```

```python
# Initial conditions for [O2], [O], [O3]
c0 = [cO2, 0, 0]
# Integrate the differential equations over a suitable time grid (s).
ti, tf = 0, 5.e7
# NB We need a solver that is robust to stiff ODEs.
soln = solve_ivp(deriv, (ti, tf), c0, args=(M,), method='LSODA')
t, c = soln.t, soln.y

# Steady-state approximation solution for comparison.
cO3ss = np.sqrt(k1 * k2 / k3 / k4 * M) * cO2
cOss = k3 * cO3ss / k2 / cO2 / M
print('Numerical values:\n[O] = {:g} molec/cm3, [O3] = {:g} molec/cm3'
      .format(*c[1:,-1]))
print('Steady-state values:\n[O]ss = {:g} molec/cm3, [O3]ss = {:g} molec/cm3'
      .format(cOss, cO3ss))

# Plot the evolution of [O3] and [O] with time
plt.plot(t,c[2], label=r'$\mathrm{[O_3]}$')
plt.plot(t,c[1], label=r'$\mathrm{[O]}$')
plt.yscale('log')
plt.ylim(1.e5, 1.e14)
plt.xlabel(r'$t\;/\mathrm{s}$')
plt.ylabel(r'$[\cdot\,]\;/\mathrm{molec\,cm^{-3}}$')
plt.legend()
plt.show()
```

```
Numerical values:
[O] = 4.69124e+07 molec/cm3, [O3] = 1.7407e+13 molec/cm3
Steady-state values:
[O]ss = 4.7055e+07 molec/cm3, [O3]ss = 1.74634e+13 molec/cm3
```

显然，稳态近似对于这个系统效果很好（图25.4）。

![](img/7df614eef1330ce1d9472e5f5f680a70_293_0.png)

## 26 俄勒冈振荡器

### 26.1 理论与分析

别洛索夫-扎博廷斯基（BZ）反应是化学振荡器的一个著名例子：一个复杂的机理，其中一种组分物种的浓度发生周期性变化。存在不同的变体，但常用的组成是溴酸钾（KBrO$_3$）、硫酸铈(IV)（Ce(SO$_4$)$_2$）和丙二酸（CH$_2$(CO$_2$H)$_2$）在稀硫酸中的混合物。

Ce$^{3+}$和Ce$^{4+}$的振荡浓度表现为颜色变化，这取决于两个主要过程中的哪一个占主导地位。在高溴离子浓度下，溴酸盐被还原：

$$2\text{Br}^- + \text{BrO}_3^- + 3\text{H}^+ + 3\text{CH}_2(\text{CO}_2\text{H})_2 \rightarrow 3\text{BrCH}(\text{CO}_2\text{H})_2 + 3\text{H}_2\text{O}$$

Br$^-$被此反应消耗，在某个时刻其浓度变得足够低，以至于第二个过程占据主导：在涉及亚溴酸（HBrO$_2$）的自催化步骤中Ce$^{3+}$的氧化：

$$2\text{Ce}^{3+} + \text{BrO}_3^- + \text{HBrO}_2 + 3\text{H}^+ \rightarrow 2\text{Ce}^{4+} + \text{H}_2\text{O} + 2\text{HBrO}_2$$

然而，在某个时刻，溴离子浓度将通过Ce$^{4+}$的还原再次开始上升：

$$4\text{Ce}^{4+} + \text{BrCH}(\text{CO}_2\text{H})_2 + 2\text{H}_2\text{O} \rightarrow 4\text{Ce}^{3+} + \text{HCO}_2\text{H} + 2\text{CO}_2 + 5\text{H}^+ + \text{Br}^-$$

以及随后消耗HBrO$_2$的反应。然后第一个过程再次占据主导地位。

BZ反应具有复杂的机理，包含许多中间步骤，但其化学动力学的基本特征可以用以下简单的五步模型来表示：

## 26 俄勒冈振荡器

### 26.1 理论与分析

$k_1$: A + Y → X + P
$k_2$: X + Y → 2P
$k_3$: A + X → 2X + 2Z
$k_4$: 2X → A + P
$k_5$: B + Z → $\frac{1}{2}f$Y

此处，X 对应 HBrO$_2$，Y 对应 Br$^-$，Z 对应 Ce$^{4+}$。反应物 A = BrO$_3^-$，B = CH$_2$(CO$_2$H)$_2$，P 代表产物物种 BrCH(CO$_2$H)$_2$ 和 HOBr。假设这些产物的浓度远高于 [X]、[Y] 和 [Z]，因此在分析这些中间体的振荡时，其浓度可视为有效恒定。$f$ 是模型中的一个可调参数，在一定程度上使其更具普适性（本质上是通过控制 Ce$^{4+}$ 的浓度）。

该模型被称为 *俄勒冈振荡器*，由俄勒冈大学的 Field 和 Noyes 于 1970 年代创建。$^1$ 根据该论文的致谢部分，俄勒冈振荡器的存在、形式和意义是其中一位作者“在一次极其枯燥的布道期间”想到的。

中间体物种的速率方程可写为：

$\frac{d[X]}{dt} = k_1[A][Y] - k_2[X][Y] + k_3[A][X] - 2k_4[X]^2$,
$\frac{d[Y]}{dt} = -k_1[A][Y] - k_2[X][Y] + \frac{1}{2}fk_5[B][Z]$,
$\frac{d[Z]}{dt} = 2k_3[A][X] - k_5[B][Z]$

其中可调参数 $f$ 的取值范围为 0–3。虽然我们可以直接对这些方程进行数值积分，但对其进行缩放以使其无量纲化并减少常数数量会很有帮助：

$\alpha \frac{dx}{d\tau} = \gamma y - xy + x(1 - x)$
$\beta \frac{dy}{d\tau} = -\gamma y - xy + fz$
$\frac{dz}{d\tau} = x - z$

其中

$x = \frac{2k_4[X]}{k_3[A]}$, $y = \frac{k_2[Y]}{k_3[A]}$, $z = \frac{k_4k_5[B][Z]}{(k_3[A])^2}$; 以及
$\alpha = \frac{k_5[B]}{k_3[A]}$, $\beta = \frac{2k_4k_5[B]}{k_2k_3[A]}$, $\gamma = \frac{2k_1k_4}{k_2k_3}$

如本章末尾所推导。

$^1$ R. J. Field, E. Koros, R. M. Noyes, J. Am. Chem. Soc. **94**, 8649 (1972).

上述模型中使用的速率常数 $k_i$ 与完整机理中特定反应步骤的速率相关，并通过以下方式依赖于溶液 pH：

$k_1 = (2.1 \text{ M}^{-3} \text{ s}^{-1})[\text{H}^+]^2$
$k_2 = (3 \times 10^6 \text{ M}^{-2} \text{ s}^{-1})[\text{H}^+]$
$k_3 = (42 \text{ M}^{-2} \text{ s}^{-1})[\text{H}^+]$
$k_4 = (3000 \text{ M}^{-2} \text{ s}^{-1})[\text{H}^+]$

$k_5$ 的值可取为 $1 \text{ M}^{-1} \text{ s}^{-1}$，化学计量因子 $^2 f = 1$。

给定一组初始条件（此处我们取 $x(0) = y(0) = z(0) = 1$），可以使用 SciPy 的 `solve_ivp` 函数对俄勒冈振荡器模型的微分方程进行积分。反应物浓度（我们假设在研究的几个反应周期内保持恒定）取为 $[\text{A}] = 0.06 \text{ M}$ 和 $[\text{B}] = 0.02 \text{ M}$。

```python
import numpy as np
from scipy.integrate import solve_ivp
from matplotlib import pyplot as plt
```

```python
def deriv(tau, X, alpha, beta, gamma, f):
    """Return the derivatives dx/dtau, dy/dtau and dz/dtau."""

    x, y, z = X
    dxdtau = (gamma*y - x*y + x*(1-x)) / alpha
    dydtau = (-gamma*y - x*y + f*z) / beta
    dzdtau = x - z
    return dxdtau, dydtau, dzdtau
```

```python
def solve_oregonator(Hp=0.8, f=1, A=0.06, B=0.02):
    """Integrate the Oregonator differential equations.

    Hp is the H+ concentration in M, f the stoichiometric parameter and
    A and B the constant reactant concentrations.

    """

    kp1, kp2, kp3, kp4 = 2.1, 3e6, 42, 3e3
    k1, k2, k3, k4 = kp1 * Hp**2, kp2 * Hp, kp3 * Hp, kp4 * Hp
    k5 = 1
    alpha = k5 * B / k3 / A
    beta = 2 * k4 * k5 * B / k2 / k3 / A
    gamma = 2 * k1 * k4 / k2 / k3

    # Initial and final (scaled) times for the integration.
    tau_i, tau_f = 0, 40
    # Initial conditions, x(0), y(0), z(0).
    X0 = (1, 1, 1)
    # Solve the differential equations, using the Radau method (an
    # implicit Runge-Kutta algorithm suited to stiff ODEs.
    soln = solve_ivp(deriv, (tau_i, tau_f), X0, dense_output=True,
                     args=(alpha, beta, gamma, f), method='Radau')

    # Interpolate the solution onto a suitable grid of (scaled) times.
    tau = np.linspace(tau_i, tau_f, 10000)
    x, y, z = soln.sol(tau)
    return tau, x, y, z
```

$^2$ R. J. Field, "Oregonator". *Scholarpedia*, 2(5):1386 (2007).

```python
def plot_oregonator(tau, x, y, z):
    """Plot the scaled concentrations, x(tau), y(tau) and z(tau)."""

    fig, axes = plt.subplots(nrows=3, ncols=1)
    axes[0].plot(tau, np.log10(x))
    axes[1].plot(tau, np.log10(y))
    axes[2].plot(tau, np.log10(z))
    axes[0].set_xticklabels([])
    axes[1].set_xticklabels([])
    axes[0].set_ylabel(r'$\log_{10}(x)\;(\mathrm{HBrO_2})$')
    axes[1].set_ylabel(r'$\log_{10}(y)\;(\mathrm{Br^-})$')
    axes[2].set_ylabel(r'$\log_{10}(z)\;(\mathrm{Ce^{4+}})$')
    axes[2].set_xlabel(r'scaled time, $\tau$')
```

```python
tau, x, y, z = solve_oregonator(Hp=0.8, f=1)
plot_oregonator(tau, x, y, z)
```

结果如图 26.1 所示。

反应组成的周期性也可以通过其 *极限环* 图来展示：即浓度 $x$、$y$ 和 $z$ 在初始诱导期后的闭合轨迹。例如，以下代码生成图 26.2：

```python
def plot_limit_cycle(x, y, z):
    """Plot the limit cycle as a pair of plots (x-z and y-z)."""

    fig, axes = plt.subplots(nrows=1, ncols=2)
    axes[0].plot(np.log10(x), np.log10(z))
    axes[0].set_xlabel(r'$\log_{10}(x)\;(\mathrm{HBrO_2})$')
    axes[0].set_ylabel(r'$\log_{10}(z)\;(\mathrm{Ce^{4+}})$')

    axes[1].plot(np.log10(y), np.log10(z))
    axes[1].set_xlabel(r'$\log_{10}(y)\;(\mathrm{Br^-})$')
    axes[1].set_ylabel(r'$\log_{10}(z)\;(\mathrm{Ce^{4+}})$')
    plt.tight_layout()

plot_limit_cycle(x, y, z)
```

相比之下，当 $f$ 值大于约 2.4 时，在此模型中未观察到振荡，如下图所示（图 26.3 和 26.4）：

![](img/7df614eef1330ce1d9472e5f5f680a70_298_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_298_1.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_299_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_299_1.png)

```python
tau, x, y, z = solve_oregonator(Hp=0.8, f=2.42)
plot_oregonator(tau, x, y, z)
```

```python
fig, axes = plt.subplots(nrows=1, ncols=2)
axes[0].plot(np.log10(x), np.log10(z))
axes[0].set_xlabel(r'$\log_{10}(x)$; (\mathrm{HBrO_2})$')
axes[0].set_ylabel(r'$\log_{10}(z)$; (\mathrm{Ce^{4+}})$')
axes[0].set_xlim(-4, -3.5)
axes[0].set_ylim(-3.8, -3.6)

axes[1].plot(np.log10(y), np.log10(z))
axes[1].set_xlabel(r'$\log_{10}(y)$; (\mathrm{Br^-})$')
axes[1].set_ylabel(r'$\log_{10}(z)$; (\mathrm{Ce^{4+}})$')
axes[1].set_xlim(0, 0.5)
axes[1].set_ylim(-3.8, -3.6)

plt.tight_layout()
```

**无量纲速率方程的推导** 俄勒冈振荡器机理中控制中间体物种浓度的速率方程为：

$$\frac{d[X]}{dt} = k_1[A][Y] - k_2[X][Y] + k_3[A][X] - 2k_4[X]^2,$$
$$\frac{d[Y]}{dt} = -k_1[A][Y] - k_2[X][Y] + \frac{1}{2}fk_5[B][Z],$$
$$\frac{d[Z]}{dt} = 2k_3[A][X] - k_5[B][Z].$$

我们的目标是缩放 [X]、[Y]、[Z] 和 $t$，使这些方程无量纲化。选择缩放因子 $p$、$q$、$r$ 和 $s$ 来定义新的无量纲变量：$x = p[X]$，$y = q[Y]$，$z = r[Z]$ 和 $\tau = st$。则，

$$\frac{s}{p} \frac{dx}{d\tau} = \frac{k_1[A]}{q}y - \frac{k_2}{pq}xy + \frac{k_3[A]}{p}x - \frac{2k_4}{p^2}x^2,$$
$$\frac{s}{q} \frac{dy}{d\tau} = -\frac{k_1[A]}{q}y - \frac{k_2}{pq}xy + \frac{fk_5[B]}{2r}z,$$
$$\frac{s}{r} \frac{dz}{d\tau} = \frac{2k_3[A]}{p}x - \frac{k_5[B]}{r}z.$$

缩放参数的选择并非唯一，但一个合理的起点是设 $s = k_5[B]$，因为这样 $\tau = k_5[B]t$ 相当简单，并且最后一个方程变为

$$\frac{dz}{d\tau} = \frac{2k_3[A]r}{k_5[B]p}x - z.$$

我们还可以选择关系 $r = k_5[B]p/(2k_3[A])$ 以进一步简化为

### 26.2 练习

**P26.1** *布鲁塞尔振荡器*是一个自催化化学机制模型，在某些条件下可以表现出振荡行为。它包含以下四个反应，其中反应物 A 和 B 被假定为过量，因此浓度保持恒定。

$$
\begin{aligned}
&\mathrm{A} \rightarrow \mathrm{X} & & k_{1} \\
&2 \mathrm{X}+\mathrm{Y} \rightarrow 3 \mathrm{X} & & k_{2} \\
&\mathrm{B}+\mathrm{X} \rightarrow \mathrm{Y}+\mathrm{D} & & k_{3} \\
&\mathrm{X} \rightarrow \mathrm{E} & & k_{4}
\end{aligned}
$$

产物 D 和 E 被假定为无活性，一旦形成便不再参与机制，化学动力学的分析集中在中间物种 X 和 Y 上。

求出常数 $p$、$q$ 和 $r$ 的表达式，这些常数将时间变量和中间体浓度缩放为无量纲形式：$x = p[\text{X}]$，$y = q[\text{Y}]$ 和 $\tau = rt$，从而得到以下耦合常微分方程组：

$$
\frac{dx}{d\tau} = 1 + ax^2y - (b + 1)x,
$$

$$
\frac{dy}{d\tau} = -ax^2y + bx,
$$

其中 $a = k_1^2 k_2 [\text{A}]^2 / k_4^3$ 且 $b = k_3 [\text{B}] / k_4$。

该系统有一个*不动点*：即在这些微分方程下随时间保持不变的一对值 $(x_*, y_*)$。证明 $x_* = 1$ 且 $y_* = b/a$。

通过求解上述微分方程组，使用初始条件 $(x_0, y_0) = (0, 0)$ 表示反应物浓度，绘制 $x$ 和 $y$ 作为 $\tau$ 函数的图像，分别对应 (a) $(a, b) = (1, 0.7)$，(b) $(a, b) = (1, 1.8)$ 和 (c) $(a, b) = (1, 2.05)$。对于每个解，同时绘制相空间图（$y$ 对 $x$ 的曲线）。

## 27 使用 scipy.optimize 进行求根

### 27.1 求根算法

scipy.optimize 包除了包含第 22 章描述的最小化程序外，还实现了寻找任意单变量和多变量函数根的算法。本章将简要介绍如何使用 `scipy.optimize.root_scalar` 来寻找单变量（标量）函数 f(x) 的根。原则上，这个函数可以是其单变量 x 的任何连续函数，包括由某些算法生成的函数（而不是，例如，可以用代数形式写出的函数）。在这里，我们将演示三种常用的求根方法，以确定 4s 原子轨道（n = 4, l = 0, m_l = 0）中径向节点的位置，该轨道可以写为：

$$
\psi_{400}(r, \theta, \phi) = R_{40}(r)Y_{00}(\theta, \phi) = N(24 - 36\rho + 12\rho^2 - \rho^3)e^{-\rho/2},
$$

其中 $\rho = 2Zr/n = Zr/2$ 且 $N = (Z^3/\pi)^{1/2}/192$ 结合了球谐函数 $Y_{00}$ 和一个归一化常数。Z 是以电子电荷 e 为单位的核电荷数，r 的单位是玻尔，$a_0 \approx 52.9$ pm；为简单起见，我们假设原子核质量无限大。

当然，在这种情况下，径向节点（$\psi = 0$ 时的 r 值）就是指数前多项式的根，可以通过其他方法找到。本章末尾的实例给出了 `root_scalar` 的一个更实际的应用。

首先，绘制波函数的径向部分以大致定位节点（图 27.1）。

```python
import numpy as np
import matplotlib.pyplot as plt

# A grid of distance from the nucleus, in atomic units (bohr).
r = np.linspace(0, 60, 1000)
# Nuclear charge.
Z = 1
```

![](img/7df614eef1330ce1d9472e5f5f680a70_304_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_304_1.png)

图 27.1 4s 轨道波函数的径向部分及其在两种尺度上的概率分布。

```python
# This factor applies to the 4s orbital only.
N = np.sqrt(Z**1.5 / np.pi) / 192

rho = Z * r / 2
def psi(rho):
    return N * (24 - 36*rho + 12*rho**2 - rho**3) * np.exp(-rho / 2)

def make_plot(ax):
    ax.plot(rho, psi(rho), label=r'$\psi_{4s}(r)$')
    ax.axhline(0, c='k', lw=1)
    ax.set_yticks([])
    ax.set_xlabel(r'$\rho$')
    ax.plot(rho, 4 * np.pi * psi(rho)**2 * rho**2, label=r'$P_{4s}(r)$')
    ax.legend()

fig, axes = plt.subplots(nrows=2, ncols=1)
make_plot(axes[0])
axes[0].set_ylim(-0.01, 0.02)

make_plot(axes[1])
axes[1].set_xlim(0, 20)
axes[1].set_ylim(-0.02, 0.02)
```

`root_scalar` 方法需要一个可调用函数 `f`（要求根的那个函数）、它可能需要的任何额外参数 `args`，以及可选的算法指定 `method`。一些方法需要额外的信息（如下所述），例如，计算函数一阶导数的方法或用于定位特定根的括号区间。

```python
from scipy.optimize import root_scalar
```

#### 二分法

二分法需要一个括号区间：$x = a$ 和 $x = b$ 的值，使得已知所需根位于 $a$ 和 $b$ 之间。这意味着 $f(a)$ 和 $f(b)$ 的符号必须不同。它通过在 $a$ 和 $b$ 的中点 $x = c$ 处计算函数值来推进，将括号区间一分为二。如果 $f(a)$ 和 $f(c)$ 的符号不同，则新的括号是 $(a, c)$；相反，如果 $f(c)$ 和 $f(b)$ 符号不同，则新的括号是 $(c, b)$。然后算法重复，直到括号小于某个容差。

例如，从图中可以看出，其中一个节点位于 $\rho = 6$ 和 $\rho = 8$ 之间：

```python
root_scalar(psi, method='bisect', bracket=(6, 8))
```

```
converged: True
    flag: 'converged'
function_calls: 42
    iterations: 40
        root: 7.758770483143962
```

返回的对象有一个标志 `converged`，表示算法成功，以及一些关于算法进行情况的统计信息和根的值：这里是 $\rho = 7.759$。

二分法可能较慢（这里需要 42 次函数调用），但它的优点是对于表现良好的函数，它不会失败。

#### Brent 算法

Brent 算法是另一个可靠的选择，通常比二分法更快。不详细说明，它也需要所需根的括号。基本版本使用 `method='brentq'` 指定：

```python
root_scalar(psi, method='brentq', bracket=(6, 8))
```

```
converged: True
    flag: 'converged'
function_calls: 7
    iterations: 6
        root: 7.758770483143634
```

这仅用七次函数调用就返回了相同的根。

#### 牛顿-拉弗森法

牛顿-拉弗森法不是对根进行括号，而是从一个初始猜测 x0 开始，通过迭代评估来近似根的位置：

$$
x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)}
$$

其中 $f'(x)$ 是函数的一阶导数。也就是说，在每次迭代中，根被近似为 $x_{i+1}$，即曲线在 $f(x_i)$ 处切线的 x 轴截距。

在这种情况下，很容易编写一个函数来返回一阶导数。事实上，由于 $e^{-\rho/2}$ 在节点处不为零，我们可以将 $\psi$ 除以这个因子，并找到其多项式指数前函数的根。

```python
def func(rho):
    """4s orbital wavefunction: pre-exponential function."""
    return 24 - 36*rho + 12*rho**2 - rho**3

def funcp(rho):
    """First derivative of 4s pre-exponential function."""
    return -36 + 24*rho - 3*rho**2
```

为了确定感兴趣的根，一个好的初始猜测可能是 $\rho = 10$：

```python
root_scalar(func, method='newton', fprime=funcp, x0=10)
```

```
converged: True
    flag: 'converged'
function_calls: 12
    iterations: 6
        root: 7.758770483143631
```

重要的是要意识到牛顿-拉弗森法可能无法找到其根的情况。考虑初始猜测 $\rho = 6$：

```python
root_scalar(func, method='newton', fprime=funcp, x0=6)
```

```
/Users/christian/.../site-packages/scipy/optimize/_zeros_py.py:302:
RuntimeWarning: Derivative was zero.
  warnings.warn(msg, RuntimeWarning)
```

### 27.2 示例

#### E27.1

##### 四次谐振子：数值解

在练习 P22.2 中，我们使用变分法找到了四次谐振子基态的近似波函数，所用的试探函数具有谐振子基态的形式：$\psi_{\text{approx}}(q) = \exp(-\alpha q^2/2)$。

这里，我们将使用*打靶法*数值求解四次谐振子的薛定谔方程。该方法将微分方程

$$-\frac{1}{2} \frac{d^2\psi}{dq^2} + \frac{1}{2} q^4 \psi = E\psi$$

视为一个初值问题：对一个猜测的 $E$ 值积分此方程，并调整该参数，直到满足问题的边界条件。

具体来说，已知波函数在 $q \to \pm\infty$ 时必须平滑地衰减到零，我们可以从 $q = -q_{\text{max}}$（$q_{\text{max}}$ 是一个足够大的有限值，代表无穷大）开始积分，此处 $\psi$ 可取某个固定值（$\psi(-q_{\text{max}})$ 取任何常数值都可以，因为我们之后可以对波函数进行归一化），且其梯度为零。目标是针对不同的 $E$ 值，将 $\psi$ 作为 $q$ 的函数进行积分，寻找使得边界条件 $\psi(q_{\text{max}}) = 0$ 得到满足的 $E$ 值。

首先，我们需要将二阶微分方程改写为一阶微分方程组，令

$$\psi = y_1 \quad \text{且} \quad \frac{d\psi}{dq} = y_2,$$

于是

$$\frac{d^2\psi}{dq^2} = \frac{dy_2}{dq} = (q^4 - 2E)y.$$

为了说明这个过程，我们从近似的变分解 $E = 0.541$ 开始（参见练习 P22.2）。

```python
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

def diffSE(q, Y, E):
    """Return the derivatives dy1/dq and dy2/dq."""
    y, dydq = Y
    d2ydq2 = (q**4 - 2*E) * y
    return dydq, d2ydq2
```

![](img/7df614eef1330ce1d9472e5f5f680a70_308_0.png)

```python
# Integrate from q=-qmax to q=qmax.
qmax = 4

Eapprox = 0.541
# At q=-qmax, take psi = 1, dpsi/dq = 0.
y0 = (1, 0)
q_span = (-qmax, qmax)
ret = solve_ivp(diffSE, q_span, y0, args=(Eapprox,))
# Plot the integrated wavefunction as a function of q
plt.plot(ret.t, ret.y[0])
plt.xlabel(r'$q$')
plt.ylabel(r'$\psi(q)$')
```

我们知道这个能量大于真实的基态能量，在这种情况下，$\psi(q_{\text{max}})$ 的预测值是一个很大的负数。尝试一个过小的 $E$ 值，则会在另一个方向上超出我们 $\psi(q_{\text{max}}) = 0$ 的目标：

```python
Eapprox = 0.5
ret = solve_ivp(diffSE, q_span, y0, args=(Eapprox,))
# Plot the integrated wavefunction as a function of q
plt.plot(ret.t, ret.y[0])
plt.xlabel(r'$q$')
plt.ylabel(r'$\psi(q)$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_309_0.png)

我们可以将 $\psi(q_{\text{max}})$ 的预测值视为 $E$ 的函数，并寻找其根，我们现在知道这个根位于 0.5 和 0.541 之间。

```python
import numpy as np
from scipy.integrate import quad
from scipy.optimize import root_scalar

def func(E):
    res = solve_ivp(diffSE, q_span, y0, args=(E,))
    # Return the last data point of the wavefunction array.
    return res.y[0][-1]

ret = root_scalar(func, method='brentq', bracket=(0.5, 0.541))
ret
```

```
converged: True
    flag: 'converged'
function_calls: 8
    iterations: 7
        root: 0.5301075503022544
```

薛定谔方程的数值解预测的能量¹为 0.530，正如预期，它低于变分能量 0.541。我们可以在同一张图上绘制两个波函数进行比较（图 27.2）。

![](img/7df614eef1330ce1d9472e5f5f680a70_310_0.png)

图 27.2 通过数值积分薛定谔方程和应用变分近似计算得到的四次谐振子基态波函数的比较。

```python
E = ret.root
# Repeat the solution with the accurate energy and dense_output=True so
# we can evaluate the wavefunction at different q.
soln = solve_ivp(diffSE, q_span, y0, args=(E,), dense_output=True)
qgrid, dq = np.linspace(-qmax, qmax, 1000, retstep=True)
psi_num = soln.sol(qgrid)[0]
# Normalize the numerical wavefunction.
N, _ = quad(lambda q: soln.sol(q)[0]**2, -qmax, qmax)
psi_num /= np.sqrt(N)
```

¹ 能量单位为 (kℏ⁴/μ²)¹/³；参见练习 P22.2。

```python
plt.plot(qgrid, psi_num, label='Numerical integration')

alpha = 3**(1/3)
psi_var = (np.pi / alpha)**-0.25 * np.exp(-alpha / 2 * qgrid**2)
plt.plot(qgrid, psi_var, label='Variational approximation')
plt.xlabel(r'$q$')
plt.ylabel(r'$\psi(q)$')
plt.legend()
```

## 28 转动光谱

### 28.1 双原子分子：刚性转子

#### 28.1.1 刚性转子的能级

表示双原子分子转动的最简单模型将其视为两个点质量（$m_1$ 和 $m_2$，即原子核），它们之间由恒定距离（固定的键长 $r$）隔开。相应的薛定谔方程 $\hat{H}\psi = E\psi$ 可以写成哈密顿算符的形式

$$\hat{H} = -\frac{\hbar^2}{2\mu}\nabla^2 = -\frac{\hbar^2}{2I} \left[ \frac{1}{\sin\theta} \frac{\partial}{\partial\theta} \left( \sin\theta \frac{\partial}{\partial\theta} \right) + \frac{1}{\sin^2\theta} \frac{\partial^2}{\partial\phi^2} \right],$$

其中 $I = \mu r^2$ 是分子的转动惯量，$\mu = m_1m_2/(m_1 + m_2)$ 是其约化质量。这在形式上与氢原子哈密顿量的角度部分完全相同，相应的波函数是球谐函数。在原子物理学中，这些函数通常写作 $Y_l^m(\theta, \phi)$，其中 $l$ 和 $m$ 分别是轨道角动量量子数和磁量子数。对于转动分子，这些量子数被标记为 $J$ 和 $M_J$，分别代表转动角动量及其沿（空间固定的）$z$ 轴的投影。

因此，刚性转子的能级为

$$E(J) = \frac{\hbar^2}{2I}J(J+1)$$

并且是 $2J + 1$ 重简并的，对应于 $M_J = -J, -J + 1, \ldots, J - 1, J$ 的值。

光谱学家通常使用波数（$\text{cm}^{-1}$）作为能量单位，其中当光速 $c$ 以 $\text{cm s}^{-1}$ 为单位时，$1\text{ cm}^{-1} = hc\text{ J}$。能量随后以所谓的*项值*报告，

$$F(J) = \frac{E(J)}{hc} = BJ(J+1) \quad \text{其中} \quad B = \frac{\hbar^2}{2Ihc} = \frac{h}{8\pi^2cI}$$

是分子的*转动常数*（单位也是 cm⁻¹）。

![](img/7df614eef1330ce1d9472e5f5f680a70_313_0.png)

图 28.1 N₂ 在三个温度下转动态的分数布居。一个包含交互式绘图的 Jupyter notebook 可在 [https://scipython.com/chem/cal/](https://scipython.com/chem/cal/) 获取。

第 *J* 个转动能级的分数布居由统计力学给出：

$$\frac{n_J}{N} = \frac{(2J+1) \exp\left(-\frac{hcBJ(J+1)}{k_BT}\right)}{q_{\text{rot}}}$$

其中 $q_{\text{rot}}$ 是转动配分函数。典型的双原子分子，如 N₂，其转动常数约为 2 cm⁻¹；在室温下，可用的热能 $k_BT$ 对应于约 200 cm⁻¹，因此我们可以预期在大多数情况下有大量转动能级是可及的（例外情况可能是非常轻的（$I$ 很小）双原子分子，如低温下的 H₂）——参见图 28.1。

#### 28.1.2 刚性转子跃迁

转动分子在不同能级之间跃迁时，可以吸收或发射一个光子。决定哪些跃迁是允许的*选择定则*可以从跃迁矩积分推导出来，

## 28 转动光谱

$$\mu_{\mathrm{T}}=\int_{\tau} \psi_{\mathrm{f}}^{*} \hat{\mu} \psi_{\mathrm{i}} \mathrm{~d} \tau,$$

其中 $\hat{\mu}$ 是电偶极矩算符，积分在所有相关坐标的整个空间上进行。在 $(J'', M_J'')$ 和 $(J', M_J')$ 态之间发生转动跃迁的背景下，

$$\mu_{\mathrm{T}}=\int_{\tau} Y_{J' M_J'}^{*} \hat{\mu} Y_{J'' M_J''} \sin \theta \mathrm{~d} \theta \mathrm{~d} \phi.$$

球谐函数的性质已被广泛研究，其对称性使得该积分为零，除非 $\Delta J = J' - J''$ 和 $\Delta M_J = M_J' - M_J''$ 满足以下条件：

$$\Delta J = \pm 1 \quad \text{且} \quad \Delta M_J = 0, \pm 1.$$

这些就是（电偶极）选择定则。$^1$ 跃迁强度与跃迁偶极矩的平方 $|\mu_{\mathrm{T}}|^2$ 成正比。对于闭壳层双原子分子，在吸收 $(J+1 \leftarrow J)$ 过程中，可以发现：

$$|\mu_{\mathrm{T}}|^2 = \mu_0 \frac{J+1}{2J+1},$$

其中 $\mu_0$ 是分子的永久电偶极矩。非极性分子，如同核双原子分子 $\mathrm{N}_2$，不显示纯转动光谱。

#### 28.1.3 一氧化碳与刚性转子近似

##### E28.1

一氧化碳是一种闭壳层双原子分子，其平衡转动常数为 $B_{\mathrm{e}} = 1.931 \mathrm{~cm}^{-1}$。它的纯转动（微波）光谱相对容易测量，跃迁波数和强度已知具有很高的精度。

我们将使用上述 $B_{\mathrm{e}}$ 值，将刚性转子近似预测的光谱与在 300 K 和 1,500 K 温度下的实验吸收光谱进行比较。闭壳层双原子分子的纯转动吸收跃迁强度为：

$$S \propto \tilde{\nu} \frac{(J+1)}{q_{\mathrm{rot}}} \exp \left(-\frac{E''}{k_{\mathrm{B}} T}\right)\left[1-\exp \left(-\frac{\tilde{\nu} h c}{k_{\mathrm{B}} T}\right)\right],$$

其中 $E''$ 是下能级的能量，$\tilde{\nu}$ 是跃迁波数。

实验数据可在文件 CO-rot-300.txt 和 CO-rot-1500.txt 中找到，可从 https://scipython.com/chem/cal/ 下载。

$^1$ 由于磁偶极和电四极相互作用也可能观察到跃迁，但它们要弱得多。

首先，进行一些导入和定义：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.constants import k as kB, h, c
# For this section we will work with the speed of light, c in cm.s-1.
c *= 100
```

转动常数会随振动态变化，即使在振动基态，$B_0$ 也略小于 $B_e$；在没有关于此效应的任何信息的情况下，我们将取 $B = B_e$。

为了推导光谱强度如何随温度变化，我们需要转动能级能量（单位为 J），

$$E(J) = hcBJ(J+1)$$

以及跃迁波数，

$$\tilde{\nu} = \frac{\Delta E}{hc} \quad \text{其中} \quad \Delta E = E(J+1) - E(J) = 2B(J+1).$$

转动配分函数 $q_{\text{rot}}$ 是对 $J$ 的*求和*，因此对于固定温度下的相对跃迁强度，它是一个常数，我们不需要显式计算它。

```python
# Rotational constant of CO, cm-1.
B = 1.93128087
def get_energy(J, B):
    """Return the energy, in J, of the rotational state J."""
    return h * c * B * J * (J+1)

# Set up a suitable grid of values for the rotational constant, J.
J = np.linspace(0, 80, 81, dtype=int)
```

由刚性转子近似建模的光谱可以使用上述公式计算。

```python
def get_rigid_rotor_spectrum(T, J, B):
    """Return the line positions and intensities for a diatomic molecule.

    The molecule is treated as a rigid rotor with rotational constant, B (in cm-1).
    J is a one-dimensional array of values of the rotational quantum number, J.
    T is the temperature (in K).

    The intensities are normalized so that the strongest has intensity 1.

    """

    E_lower = get_energy(J, B)
    E_upper = get_energy(J+1, B)
    nu_rr = E_upper - E_lower
    S_rr = (2 * B * (J+1))**2 * np.exp(-E_lower / kB / T)
    * (1 - np.exp(-nu_rr / kB / T)) )
    S_rr /= max(S_rr)

    return nu_rr / h / c, S_rr
```

```python
def plot_spectra_comparison(T):
    """Plot a comparison of the modelled and experimental rotational spectra."""
    # Rigid rotor spectrum.
    nu_rr, S_rr = get_rigid_rotor_spectrum(T, J, B)
    # Read in and normalize the experimental spectrum.
    nu_expt, S_expt = np.genfromtxt(f'CO-rot-{T}.txt', usecols=(0,1),
                                    skip_header=1, unpack=True)
    S_expt /= max(S_expt)

    plt.stem(nu_expt, S_expt, linefmt='b-', markerfmt='none', basefmt='k',
             label='Experiment')
    plt.stem(nu_rr, S_rr, linefmt='g-', markerfmt='none', basefmt='k',
             label='Rigid rotor')
    plt.legend()
    plt.xlabel(r'$\tilde{\nu}\;/\;\mathrm{cm}^{-1}$')
    plt.ylabel(r'$S\;/\;\mathrm{arb.\;units}$')
```

```python
T = 300
plot_spectra_comparison(T)
plt.xlim(0, 150)
```

在该温度下，无论是谱线位置还是强度，吻合度（图 28.2）都相当好。

![图 28.2 CO 在 300 K 下的实验与理论（刚性转子）转动光谱比较。](img/7df614eef1330ce1d9472e5f5f680a70_316_0.png)

```python
T = 1500
plot_spectra_comparison(T)
plt.xlim(0, 250)
```

在 1,500 K 时，在高 $J$ 处存在明显的差异（图 28.3），这主要是由于忽略了离心畸变。

![图 28.3 CO 在 1500 K 下的实验与理论（刚性转子）转动光谱比较。](img/7df614eef1330ce1d9472e5f5f680a70_317_0.png)

### 28.2 离心畸变

当真实分子旋转时，其原子核受到离心力的作用，该力试图将它们推离旋转轴。由于真实的化学键不是刚性的，这会导致分子的转动惯量增加，其有效转动常数 $B$ 减小。该效应的大小与原子质量、键长和键力常数 $k$ 有关（较弱的键更容易被拉伸，从而导致更大的离心畸变）。实际上，可以通过考虑转动能级能量表达式中的一个附加项来解释该效应：

$$F(J) = BJ(J + 1) - D[J(J + 1)]^2,$$

其中 $D$ 是一个（相对于 $B$）很小的正常数：

$$D = \frac{h^3}{32\pi^4\mu^2kcr^6},$$

对于延伸到大 $J$ 的高精度光谱，还可以引入涉及 $[J(J+1)]^3$ 等的更小的附加项。

因此，跃迁波数的一个更精确的模型是

$$\tilde{\nu} = F(J+1) - F(J) = 2B(J+1) - 4D(J+1)^3.$$

#### 28.2.1 碘化氢中的离心畸变

##### E28.2

在 298 K 下，对 $^1\text{H}^{127}\text{I}$ 分子观察到以下波数处的连续跃迁。我们将从这些数据中推导出转动常数 $B_0$ 和第一离心畸变常数 $D_0$；并估算键长 $r$ 和力常数 $k$。

| 跃迁波数, $\tilde{\nu} /\text{cm}^{-1}$ | | |
|---|---|---|
| 76.98849425 | 89.74487244 | 102.35117559 |
| 115.10755378 | 127.71385693 | 140.32016008 |
| 152.77638819 | 165.23261631 | 177.68884442 |

相关原子质量为 $m(^1\text{H}) = 1.0078u$ 和 $m(^{127}\text{I}) = 126.9044u$。

忽略离心畸变，纯转动光谱中的跃迁波数为 $\tilde{\nu} \approx 2B_0(J+1)$，因此间距大约为 $2B_0$。显然，第一个跃迁不是 $J = 1 \leftarrow 0$。

```python
import numpy as np
import matplotlib.pyplot as plt

nu = np.array([76.98849425,  89.74487244, 102.35117559,
               115.10755378, 127.71385693, 140.32016008,
               152.77638819, 165.23261631, 177.68884442])
```

从前两条谱线的间距估算 $2B_0$，我们可以使用跃迁波数公式来获得第一个跃迁的 $(J+1)$：

```python
nu[0] / (nu[1] - nu[0])
```

```
6.035294117444165
```

$(J+1)$ 约为 6，因此第一个跃迁是 $J = 6 \leftarrow 5$。其他跃迁是 $7 \leftarrow 6$，$8 \leftarrow 7$，等等。跃迁以其下能级 $J$ 值标记，因此建立一个包含这些 $J$ 值的 NumPy 数组是合理的：

```python
nJ = len(nu)
Jmin = 5
```

### 28.3 多原子分子

线性多原子分子（即包含两个以上原子的分子），例如 HCN 和 C$_2$H$_2$，在其振动可以忽略的情况下，其转动运动可以用与上述相同的公式处理：它具有单一的转动常数 $B$，用转动惯量表示为：

$$I = \sum_i m_i r_i^2,$$

其中 $r_i$ 是原子 $i$ 到质心的距离，$m_i$ 是原子质量。对于线性分子和双原子分子，只有一个转动轴需要考虑：我们可以选择任何垂直于核间轴并通过质心的轴。²

对于更一般的非线性多原子分子，我们可以确定三个与主转动惯量相关的主转动轴，按照惯例标记为 $I_a \leq I_b \leq I_c$，它们通过以下关系对应三个转动常数 $A$、$B$ 和 $C$：

$$A = \frac{h}{8\pi^2 c I_a}, \quad B = \frac{h}{8\pi^2 c I_b}, \quad C = \frac{h}{8\pi^2 c I_c}.$$

在某些情况下，分子的对称性可能使这些主转动轴显而易见；通常，需要通过对角化惯性矩阵来找到它们，如示例 E18.2 所示。

根据 $I_a$、$I_b$ 和 $I_c$ 的相对值对多原子分子进行分类是有帮助的：

- $I_a = I_b = I_c$：球陀螺（例如 CH₄、SF₆）；
- $I_a = I_b < I_c$：扁球陀螺（例如 BF₃、NH₃、C₆H₆）；
- $I_a < I_b = I_c$：长球陀螺（例如 CH₃Cl、CH₃CN）；
- $I_a < I_b < I_c$：不对称陀螺（例如 H₂O、C₆H₅OH）。

（从这个角度看，线性分子是长球陀螺的一个极端情况，其 $I_a = 0$ 沿核间轴。）

#### 28.3.1 对称陀螺

对称陀螺是具有对称性的分子，使得它们恰好有两个相等的转动惯量；对于点群具有 $C_n$ 转动轴（$n > 2$）的分子就是这种情况：其中一个主惯性轴沿此轴（例如，与 CH₃Cl 中的 C–Cl 键共线），另外两个相等且垂直于此轴。

非线性多原子分子转动能量的哈密顿算符为：

$$\hat{H}_{\text{rot}} = \frac{\hat{J}_a^2}{2I_a} + \frac{\hat{J}_b^2}{2I_b} + \frac{\hat{J}_c^2}{2I_c}$$

其中总转动角动量算符 $\hat{J}^2 = \hat{J}_a^2 + \hat{J}_b^2 + \hat{J}_c^2$。对于对称陀螺，$I_a$、$I_b$ 和 $I_c$ 中有两个相等，因此可以将哈密顿量重写为：

$\hat{H}_{\text{rot}} = \frac{\hat{J}^2}{2I_b} + \hat{J}_a^2 \left( \frac{1}{2I_a} - \frac{1}{2I_b} \right)$（长球陀螺），(28.1)

$\hat{H}_{\text{rot}} = \frac{\hat{J}^2}{2I_b} + \hat{J}_c^2 \left( \frac{1}{2I_c} - \frac{1}{2I_b} \right)$（扁球陀螺）。(28.2)

考虑 $\hat{J}_a$ 算符（长球陀螺）或 $\hat{J}_c$ 算符（扁球陀螺）表示分子绕其 $z$ 轴（对称轴）的转动，相应的能级因此为：

$F(J, K) = BJ(J + 1) + (A - B)K^2$（长球陀螺），(28.3)

$F(J, K) = BJ(J + 1) + (C - B)K^2$（扁球陀螺），(28.4)

其中 $K = -J, -J + 1, \ldots, J - 1, J$ 是一个量子数，定义了分子总转动角动量沿对称轴的分量：如果 $K = 0$，分子在翻滚；如果 $K = J$，它几乎完全绕此轴旋转。对于刚性分子，能级是二重简并的（除了 $K = 0$ 的情况）：无论分子绕其对称轴顺时针还是逆时针旋转，能量都是相同的。

对称陀螺绕其（“分子固定”）对称轴 $z$ 的角动量量子化不应与其空间量子化混淆：每个状态 $J, K$ 也是 $2J + 1$ 重简并的，对应于总转动角动量在空间固定 $Z$ 轴上的投影：还有一个量子数 $M_J = -J, -J + 1, \ldots, J - 1, J$ 描述这个投影。

$K$ 的选择定则是 $\Delta K = 0$：绕分子对称轴的转动不会引起电偶极矩的变化，因此不能通过与光的相互作用诱导出关于此轴的转动状态变化。因此，对于刚性分子，

$\tilde{\nu} = F(J + 1, K) - F(J, K) = 2B(J + 1)$，

与线性分子和双原子分子相同。

#### 28.3.2 磷化氢的转动光谱

##### E28.3

磷化氢分子 $\text{PH}_3$ 是一个扁球陀螺，转动常数为 $A = B = 4.524 \text{ cm}^{-1}$ 和 $C = 3.919 \text{ cm}^{-1}$。

文件 PH3-spec.txt（可在 https://scipython.com/chem/cal/ 获取）提供了磷化氢在 $\tilde{\nu} = 0 - 200 \text{ cm}^{-1}$ 区域的低压、高分辨率光谱。以下代码将此光谱绘制为图 28.5。

```python
import numpy as np
from scipy.constants import c
import matplotlib.pyplot as plt
c *= 100

# Read in the high-resolution spectrum.
nu, spec = np.genfromtxt('PH3-spec.txt', unpack=True, skip_header=2)

def plot_spec():
    plt.plot(nu, spec)
    plt.xlabel(r'$\tilde{\nu}\;/\mathrm{cm}^{-1}$')
    plt.ylabel(r'absorption /arb. units')
plot_spec()
```

如方程 28.3.1 所预测，光谱类似于双原子分子的光谱，谱线间距约为 $2B \approx 9 \mathrm{cm}^{-1}$。然而，在较大的 $J$ 值处，出现了一些更明显的结构（图 28.6）：

```python
plot_spec()
# Zoom in on the region between 140 and 160 cm-1.
plt.xlim(140, 160)
plt.ylim(0, 0.2)
# Label the groups of lines by their J+1 <- J.
plt.text(140.2, 0.16, '$J=16\leftarrow 15$')
plt.text(148, 0.1, '$J=17\leftarrow 16$')
plt.text(156, 0.08, '$J=18\leftarrow 17$')
```

这种结构是由于离心畸变造成的。对于对称陀螺，存在（一阶）三种离心畸变，对应于转动哈密顿算符中的以下项：

² 由于原子核可以被视为质点，而电子轻得多，因此绕核间轴本身的转动惯量可以视为零，绕此轴的转动无需考虑。

### 28.3 多原子分子

![](img/7df614eef1330ce1d9472e5f5f680a70_324_0.png)

图 28.6 PH₃ 在 140 – 160 cm⁻¹ 区域的转动光谱，显示了由离心畸变引起的结构。

$$\hat{H}_{\text{rot}} = B\hat{J}^2 + (C - B)\hat{J}_z^2 - D_J\hat{J}^4 - D_{JK}\hat{J}^2\hat{J}_z^2 - D_K\hat{J}_z^4$$

$$F(J, K) = BJ(J + 1) + (C - B)K^2 - D_J[J(J + 1)]^2 - D_{JK}J(J + 1)K^2 - D_KK^4$$

对于观测到的跃迁，$\Delta J = +1$，$\Delta K = 0$，因此预期在以下波数处出现吸收线：

$$\tilde{\nu} = 2B(J + 1) - 4D_J(J + 1)^3 - 2D_{JK}K^2(J + 1)$$

前两项与线性分子相同，对应于绕最大转动惯量轴的转动以及绕该轴的离心畸变；第三项对应于随着分子绕其对称轴转动时转动惯量变化所观测到的位移。注意，在此近似水平下，无法推导出轴向参数 $C - B$ 和 $D_K$。

以 $J = 17 \leftarrow 16$ 跃迁为例，有 $2J + 1 = 33$ 个 $K$ 值，但 $\pm K$ 的跃迁发生在相同的波数（因为 $K$ 量子数在上述公式中以平方形式出现：无论分子绕其对称轴顺时针还是逆时针旋转，能量都是相同的）。因此，我们预期该跃迁的多重峰中有 17 条线（$K = 0, \pm 1, \pm 2, \cdots \pm 16$）（图 28.7）。

![](img/7df614eef1330ce1d9472e5f5f680a70_325_0.png)

图 28.7 $\text{PH}_3$ 转动光谱中的 $J = 17 \leftarrow 16$ 跃迁。

```python
plot_spec()
plt.xlim(148.5, 150.5)
plt.ylim(0, 0.1)
```

确实有 17 条线，并且它们的间距随着波数的增加而增大，因此 $D_{JK}$ 必须为负值。强度的交替是由于核自旋效应，此处不予讨论。

上述 $\tilde{\nu}$ 的表达式可用于拟合观测到的跃迁波数，这些波数可以从文件 PH3-lines.txt 中读取。

```python
# Read in observed line positions and intensities, with lower-state
# J and K assignments
nu0, S, J, K = np.genfromtxt('PH3-lines.txt', unpack=True)
```

```python
# Linear, least-squares fit to B, DJ and DJK.
x = np.stack((2*(J+1), -4*(J+1)**3, -2*(J+1)*K**2)).T
xx = np.linalg.lstsq(x, nu0, rcond=None)
B, DJ, DJK = xx[0]
# The fitted line positions.
nu_fit = 2*B*(J+1) - 4*DJ*(J+1)**3 - 2*DJK*(J+1)*K**2
rms = np.sqrt(np.sum((nu_fit-nu0)**2)/len(nu0))

print('Fitted parameters')
print(f'B   = {B:< 13.6f} cm-1')
print(f'DJ  = {DJ:13.6e} cm-1')
print(f'DJK = {DJK:13.6e} cm-1')
print(f'Root-mean-square error, rms = {rms:3f} cm-1')
```

Fitted parameters
B = 4.451309 cm-1
DJ = 1.236133e-04 cm-1
DJK = -1.562578e-04 cm-1
Root-mean-square error, rms = 0.014080 cm-1

这并非一个特别好的拟合，可以通过考虑其他效应来改进，包括更高阶的离心畸变项。文献值$^3$是典型的微波光谱学中通过拟合总共约 20 个参数所能达到的高精度：

$B = 4.5452417819 \text{ cm}^{-1}$
$D_J = 1.313039 \times 10^{-4} \text{ cm}^{-1}$
$D_{JK} = -1.724038 \times 10^{-4} \text{ cm}^{-1}$

$^3$ H. S. P. Müller, *J. Quant. Spectrosc. Radiat. Transf.* **130**, 335 (2013).

## 29 峰值查找

许多化学研究活动产生的数据形式是信号随时间或其他自变量变化的记录，这些数据必须分析其特性，通常是在存在噪声的情况下进行。例如，获取光谱中吸收特征的频率，定位核磁共振或质谱中的峰位置，以及获取可逆反应循环伏安图中的阴极和阳极峰值电流。

因此，在数据系列中定位信号位置通常是一项峰值查找（定位和表征局部最大值）的任务。这个过程有时很简单，但更常见的是由于噪声、基线效应、宽而重叠的峰以及异常值的存在而变得复杂。

### 29.1 简单峰值查找

在最简单（但最罕见）的情况下，光谱可能仅由信号峰组成，背景恒定且无噪声。例如，考虑图 29.1 所示的丙烷质谱。

在这种情况下，一种方法是简单地找到强度数组中任何非零元素的索引。例如，考虑以下文本输入文件：

```
# (m/z) /u  Intensity /arb. units
    0    0.00
    1    0.00
    2    0.00
    ...
   23    0.00
   24    0.10
   25    0.50
   26    9.11
   27   41.94
    ...
   50    0.00
```

![](img/7df614eef1330ce1d9472e5f5f680a70_328_0.png)

该文件可在 https://scipython.com/chem/car/ 获取为 propane-mass-spec.txt。两列数据，质荷比 M/z 和强度，可以使用以下方式读入 NumPy 数组：

```python
In [x]: moz, intensity = np.genfromtxt('propane-mass-spec.txt',
            skip_header=1, unpack=True)
```

NumPy 函数 np.nonzeros 返回一个数组元组，每个维度一个数组，包含非零元素的索引。例如：

```python
In [x]: arr = np.array(((1, 0, 2),(0, 1, 0)))
In [x]: arr
Out[x]:
array([[1, 0, 2],
       [0, 1, 0]])

In [x]: np.nonzero(arr)
Out[x]: (array([0, 0, 1]), array([0, 2, 1]))
```

表明 arr 的非零元素索引在 (0, 0)、(0, 2) 和 (1, 1)。当然，对于像 intensity 这样的一维数组，元组中只有一个索引数组，可以通过以下方式检索：

```python
In [x]: idx = np.nonzero(intensity)[0]
```

或者，可以使用便捷函数 np.flatnonzero 直接获取这个单一数组：

```python
In [x]: idx = np.flatnonzero(intensity)
In [x]: idx
Out[x]:
array([12, 13, 14, 15, 16, 19, 20, 21, 24, 25, 26, 27, 28, 29, 30, 36, 37,
       38, 39, 40, 41, 42, 43, 44, 45])
```

峰值在以下位置被识别：

```python
In [x]: print('Peaks detected at:')
   ...: print('(m/z) /u   Relative Intensity')
   ...: for i in idx:
   ...:     print(f'{moz[i]:7.0f} {intensity[i]:9.2f}')
   ...:
   ...:
Peaks detected at:
(m/z) /u   Relative Intensity
     12           0.30
     13           0.60
     14           2.20
     15           7.21
     16           0.40
    ...
     43          23.12
     44          27.42
     45           0.90
```

在存在噪声的情况下，只需减去高于最大噪声值的某个阈值（将任何负值减小到零），然后以相同的方式进行（当然，任何强度低于阈值的信号对此过程不可见）。例如，参考图 29.2：

```python
In [x]: moz, intensity = np.genfromtxt('propane-mass-spec-noisy.txt',
   ...:                                 skip_header=1, unpack=True)

In [x]: threshold = 6    # obtain the threshold by inspecting the data plot.

In [x]: intensity -= threshold

In [x]: intensity = intensity.clip(0)    # ensure negative values go to 0.

In [x]: idx = np.nonzero(intensity)[0]    # everything left is a peak.
In [x]: print('Peaks detected at:')
In [x]: print('(m/z) /u   Relative Intensity')
In [x]: for i in idx:
   ...:     # NB add back on the threshold we subtracted from the signal.
   ...:     print(f'{moz[i]:7.0f} {intensity[i]+threshold:9.2f}')
   ...:
Peaks detected at:
(m/z) /u   Relative Intensity
     15           7.13
     26           8.02
     27          40.34
     28          58.70
```

![](img/7df614eef1330ce1d9472e5f5f680a70_330_0.png)

图 29.2 丙烷 C₃H₈ 的含噪质谱。虚线表示用于识别峰的阈值强度。

| m/z /u | 相对强度 |
|--------|-------------------|
| 29     | 100.00            |
| 38     | 8.94              |
| 39     | 23.73             |
| 41     | 16.66             |
| 42     | 7.86              |
| 43     | 27.12             |
| 44     | 27.45             |

### 29.2 scipy.signal.find_peaks

识别展宽的峰，尤其是在存在噪声的情况下，是一项更复杂的任务。scipy.signal 包包含一个有用的函数 find_peaks，可以通过各种参数进行自定义，如表 29.1 所述。find_peaks 返回一个对应于最大值的索引数组，以及一个包含请求自定义的峰属性的字典（例如，峰高）。

在没有噪声或基线效应的情况下，当需要所有峰时，该函数可以仅以数据数组 arr 作为其唯一参数使用。例如，图 29.3 显示了由于单色光通过两个窄缝衍射而在屏幕上测量到的强度。

```python
In [x]: from scipy.signal import find_peaks
In [x]: y, I = np.genfromtxt('double-slit-data.txt', unpack=True)
In [x]: idx, props = find_peaks(I)
In [x]: print('          y          Imax')
   ...: print(np.vstack((y[idx], I[idx])).T)
```

### 29.2 scipy.signal.find_peaks

```
          y          Imax
[[-4.84746187e+00  2.80454179e-03]
 [-4.60240060e+00  9.24051034e-03]
 [-4.35233808e+00  1.52306505e-02]
 ...
 [ 4.35233808e+00  1.52306505e-02]
 [ 4.60240060e+00  9.24051034e-03]
 [ 4.84746187e+00  2.80454179e-03]]

In [x]: print(f'{len(idx)} peaks found.')
43 peaks found.
```

表 29.1 scipy.signal.find_peaks 的可选参数

| height | 峰值的最小高度（如果给定为单个值），或峰值高度范围（如果给定为包含两个元素的序列） |
| threshold | 峰值的最小阈值（到其相邻采样点的垂直距离），或阈值范围（如果给定为包含两个元素的序列） |
| distance | 峰值之间的最小水平距离，以采样点数为单位 |
| prominence | 峰值之间的最小突出度（如果给定为单个值），或突出度范围（如果给定为包含两个元素的序列） |
| width | 最小宽度，以采样点数为单位，或宽度范围（如果给定为包含两个元素的序列） |

![](img/7df614eef1330ce1d9472e5f5f680a70_331_0.png)

## 29 峰值查找

![](img/7df614eef1330ce1d9472e5f5f680a70_332_0.png)

图 29.4 在双缝衍射实验中，由 scipy.signal.find_peaks 检测到的所有强度大于 0.05 的峰值。

当然，人们可能不需要数据中每一个微小波纹的位置：可以使用 **height** 参数来选择所有高于特定高度的极大值。这对于消除噪声基线或仅选择最强信号特别有用（见图 29.4）：

```
In [x]: # Only look for maximum values > 0.05. The data are normalized such that
In [x]: # the strongest peak has intensity 1, so this is a 5% threshold.
In [x]: idx, props = find_peaks(I, height=0.05)

In [x]: print('          y          Imax')
In [x]: print(np.vstack((y[idx], I[idx])).T)
In [x]: print(f'{len(idx)} peaks found.')

          y          Imax
[[-1.26406602e+00  9.40957272e-02]
 [-1.01400350e+00  2.58770527e-01]
 [-7.61440360e-01  4.91502176e-01]
 [-5.08877219e-01  7.38759743e-01]
 [-2.53813453e-01  9.28873405e-01]
 [-1.25031258e-03  1.00000000e+00]
 [ 2.53813453e-01  9.28873405e-01]
 [ 5.08877219e-01  7.38759743e-01]
 [ 7.61440360e-01  4.91502176e-01]
 [ 1.01400350e+00  2.58770527e-01]
 [ 1.26406602e+00  9.40957272e-02]]
11 peaks found.
```

如果基线是倾斜的，这种方法效果就不太好。相反，可以使用 **prominence** 参数来指定候选峰值与任何更高峰值之间的最小高度下降（图 29.5）。

### 29.2 scipy.signal.find_peaks

![](img/7df614eef1330ce1d9472e5f5f680a70_333_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_333_1.png)

图 29.5 在存在倾斜基线的情况下，使用 scipy.signal.find_peaks 并设置参数 height=0.05（上图）和 prominence=0.05（下图）解析出的双缝实验衍射光谱中的峰值。

```
In [x]: y, I = np.genfromtxt('double-slit-sloping.txt', unpack=True)
In [x]: idx, props = find_peaks(I, prominence=0.05)

In [x]: print('      y       Imax')
In [x]: print(np.vstack((y[idx], I[idx])).T)
In [x]: print(f'{len(idx)} peaks found.')
```

```
      y       Imax
[[-1.26406602e+00  6.88126861e-02]
 [-1.01400350e+00  2.38484494e-01]
 [-7.61440360e-01  4.76261460e-01]
 [-5.08877219e-01  7.28563980e-01]
 [-2.53813453e-01  9.23774036e-01]
 [ 1.25031258e-03  1.00000000e+00]
 [ 2.53813453e-01  9.33926320e-01]
 [ 5.08877219e-01  7.48918560e-01]
 [ 7.61440360e-01  5.06718312e-01]
 [ 1.01400350e+00  2.79043620e-01]
 [ 1.26406602e+00  1.19374062e-01]]
11 peaks found.
```

最后，当数据中存在噪声时，distance 参数会非常有用：它设置了相邻峰值之间的最小数据点数。因此，表现为信号峰值之间较小尖峰的噪声（希望）会被消除，如下例所示。

### 29.3 示例

#### E29.1

在一个特定的双缝实验中，波长为 $\lambda = 512$ nm 的单色光照射到两个宽度为 $a$、间距为 $d$ 的狭缝上。产生的衍射图样显示在距离狭缝 $D = 10$ cm 的屏幕上。

文件 double-slit-noisy.txt（可从 https://scipython.com/chem/ard 下载）包含在屏幕上测量到的光信号强度，该强度是垂直于原始光束的距离 $y$ 的函数（图 29.6）。

```
import numpy as np
from scipy.signal import find_peaks
import matplotlib.pyplot as plt

y, I = np.genfromtxt('double-slit-data-noisy.txt', unpack=True)
idx, props = find_peaks(I, distance=40, prominence=0.05)
```

```
plt.plot(y, I)
plt.scatter(y[idx], I[idx])
plt.xlabel(r'$y\, /\mathrm{mm}$')
plt.ylabel('Intensity /arb. units')
```

idx 包含峰值的索引。位置（在屏幕的 $y$ 轴上）由 y[idx] 给出，峰值之间的间距可以使用 numpy.diff 函数计算：

### 29.3 示例

![](img/7df614eef1330ce1d9472e5f5f680a70_335_0.png)

图 29.6 双缝衍射实验测量的强度图样，显示了噪声和基线伪影。

```
peak_spacing = np.diff(y[idx])
peak_spacing
```

```
array([1.57539385, 0.24006002, 0.27006752, 0.24006002, 0.79019755,
       0.26756689, 0.24006002, 0.24756189, 0.27006752, 0.24256064,
       0.25006252, 0.26006502, 0.25756439, 0.24506127, 0.22755689,
       1.07776944, 0.25506377, 0.22005501, 1.56789197])
```

我们只对每个衍射级次内峰值之间的间距感兴趣，这似乎在 0.25 mm 左右：

```
peak_spacing = peak_spacing[peak_spacing < 0.3]
peak_spacing
```

```
array([0.24006002, 0.27006752, 0.24006002, 0.26756689, 0.24006002,
       0.24756189, 0.27006752, 0.24256064, 0.25006252, 0.26006502,
       0.25756439, 0.24506127, 0.22755689, 0.25506377, 0.22005501])
```

衍射公式给出了极大值（干涉条纹）的角位置，从狭缝中点测量：

$$n\lambda = d \sin \theta_n \approx \frac{dy_n}{D}, \quad n = 0, 1, 2, \ldots$$

因此，相邻极大值的间距大约为

$$\Delta y \approx \frac{D\lambda}{d}.$$

取平均间距值，我们可以估算出狭缝之间的距离 $d$：

```
sep = np.mean(peak_spacing)
# Light wavelength (mm)
lam = 512 * 1.e-6
# Distance of screen from the slits (mm)
D = 100
d = D * lam / sep
print(f'd = {d:.2f} mm')
```

```
d = 0.21 mm
```

## 30 拟合 CO 的振动光谱

### 30.1 分析转动-振动光谱

典型的双原子分子的高分辨率红外吸收光谱将显示由于其能级之间的转动-振动跃迁而产生的信号。真实分子是非谐振子，在足够灵敏度下，可以观察到对应于振动量子数变化 $\Delta v = 0, 1, 2, \dots$ 的谱带，尽管基频带 $v = 0 \rightarrow v = 1$ 预计将是迄今为止最强的。每个谱带由涉及转动量子数变化 $\Delta J = \pm 1$（对于闭壳层双原子分子）的单个跃迁线组成。$\Delta J = -1$ 的线集称为 P 支；$\Delta J = +1$ 的线集形成 R 支。

文件 CO-v01.txt 和 CO-v02.txt（可从 https://scipython.com/chem/cas/ 下载）分别包含一氧化碳主要同位素体 $^{12}\text{C}^{16}\text{O}$ 在基频带和第一泛频带（$v = 0 \rightarrow v = 2$）区域测量的红外吸收光谱。

利用这些数据，可以获得对应于包含非谐性和离心畸变的分子模型的光谱常数。也就是说，采用以下转动-振动能级公式：

$$E(v, J) = \omega_e(v + \frac{1}{2}) - \omega_e x_e(v + \frac{1}{2})^2 + [B_e - \alpha_e(v + \frac{1}{2})]J(J + 1) - D_e[J(J + 1)]^2.$$

前两项是熟悉的莫尔斯振子振动能量表达式（见第 24 章），而第三和第四项定义了转动能量，考虑了转动常数的振动依赖性（$B_v = B_e - \alpha_e(v + \frac{1}{2})$）和离心畸变（在此特定模型中省略了更高阶项）。

对于能级 $(v'', J'') \rightarrow (v', J')$ 之间的一般跃迁，预测吸收线将出现在波数：

## 30 拟合CO的振动光谱

![](img/7df614eef1330ce1d9472e5f5f680a70_338_0.png)

图 30.1 $^{12}\text{C}^{16}\text{O}$ 红外光谱中的基频带。P支和R支中的各个振转跃迁已清晰分辨。

$$\tilde{\nu} = E(v', J') - E(v'', J'')$$
$$= \omega_{\text{e}}[(v' + \frac{1}{2}) - (v'' + \frac{1}{2})]$$
$$+ \omega_{\text{e}}x_{\text{e}}[(v'' + \frac{1}{2})^2 - (v' + \frac{1}{2})^2]$$
$$+ B_{\text{e}}[J'(J' + 1) - J''(J'' + 1)]$$
$$+ \alpha_{\text{e}}[(v'' + \frac{1}{2})J''(J'' + 1) - (v' + \frac{1}{2})J'(J' + 1)]$$
$$+ D_{\text{e}}\{[J''(J'' + 1)]^2 - [J'(J' + 1)]^2\}.$$

该模型函数对于五个光谱参数 $\omega_{\text{e}}$、$\omega_{\text{e}}x_{\text{e}}$、$B_{\text{e}}$、$\alpha_{\text{e}}$ 和 $D_{\text{e}}$ 是线性的，而我们有望观测到远多于五条的独立吸收线，因此采用线性最小二乘拟合方法是合理的。

在导入一些库之后，我们将绘制 $^{12}\text{C}^{16}\text{O}$ 的基频红外吸收带（图 30.1）。

```python
import numpy as np
from scipy.signal import find_peaks
import matplotlib.pyplot as plt
```

```python
# Load the 0-1 spectrum as a function of wavenumber.
nu_v01, Iabs_v01 = np.genfromtxt('CO-v01.txt', unpack=True)
```

```python
plt.plot(nu_v01, Iabs_v01, lw=1)
plt.xlabel(r'$\tilde{\nu}/\mathrm{cm}^{-1}$')
plt.ylabel('$I_{\mathrm{abs}}/\mathrm{arb.\;units}$')
```

## 30.1 分析振转光谱

![](img/7df614eef1330ce1d9472e5f5f680a70_339_0.png)

我们可以使用 `scipy.signal.find_peaks`（参见第 29 章）来识别跃迁波数，即光谱中每个峰的中心。由于光谱是以吸收模式测量的，峰表现为局部极小值，因此我们需要在光谱数组的负值 `-Iabs_v01` 中寻找极大值。存在一些噪声，但通过一些试错，我们可以找到合适的参数 `prominence` 和 `width` 传递给 `scipy.signal.find_peaks`，以捕获大部分信号（图 30.2）：

```python
idx, _ = find_peaks(-Iabs_v01, prominence=0.04, width=5)
nu_peaks_v01, I_peaks_v01 = nu_v01[idx], Iabs_v01[idx]
```

```python
plt.plot(nu_v01, Iabs_v01, lw=1)
plt.xlim(2000, 2250)
plt.scatter(nu_peaks_v01, I_peaks_v01)
```

这些吸收线通常用下态转动量子数标记：$P(J'')$ 和 $R(J'')$。我们可以手动分配峰，但 $P(1)$ 和 $R(0)$ 线之间存在一个间隙（对于此类分子，对应于 $\Delta J = 0$ 跃迁的 Q 支缺失），这表明可以采用自动化方法：找到峰之间的最大间距：波数较低的线是 $P(1), P(2), P(3) \dots$；波数较高的线是 $R(0), R(1), R(2) \dots$

```python
def assign_J(nu_peaks):
    """
    Return arrays Jpp and Jp: rotational quantum numbers for the lower and upper
    states respectively for the vibrational transitions located at the
    wavenumbers nu_peaks.
    """
    npeaks = len(nu_peaks)
    print(npeaks, 'peaks provided to assign')

    # The spacing between consecutive elements in nu_peaks:
    dnu = np.diff(nu_peaks)
    # Find the index of the maximum spacing, corresponding to the band center.
    idx = dnu.argmax()

    # We will store the rotational quantum numbers in these arrays.
    Jpp = np.empty(npeaks, dtype=int)
    Jp = np.empty(npeaks, dtype=int)

    # P-branch lines: everything up to (and including) idx,
    # decreasing with increasing index (and hence wavenumber).
    Jpp[:idx+1] = np.arange(idx+1, 0, -1, dtype=int)
    Jp[:idx+1] = Jpp[:idx+1] - 1    # P-branch: J' = J"-1
    # R-branch lines: everything from idx to the end of the array,
    # increasing with increasing index (and hence wavenumber).
    n = npeaks - idx - 1
    Jpp[idx+1:] = np.arange(0, n, 1)
    Jp[idx+1:] = Jpp[idx+1:] + 1    # R-branch: J' = J"+1

    return Jpp, Jp
```

```python
Jpp_v01, Jp_v01 = assign_J(nu_peaks_v01)
print('Jpp:', Jpp_v01)
print('Jp :', Jp_v01)
```

```
51 peaks provided to assign
Jpp: [25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2
  1  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
 23 24 25]
Jp : [24 23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1
  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
 24 25 26]
```

为了验证我们是否走在正确的轨道上，让我们生成一个靠近带中心的区域的标记光谱（图 30.3）。

```python
plt.plot(nu_v01, Iabs_v01)
xmin, xmax = 2120, 2165
plt.xlim(xmin, xmax)
plt.scatter(nu_peaks_v01, I_peaks_v01)
# Get the indexes of the peaks within the wavenumber range of interest.
idx = np.where((xmin < nu_peaks_v01) & (nu_peaks_v01 < xmax))[0]
for i in idx:
    branch = 'P' if Jpp_v01[i] > Jp_v01[i] else 'R'
    # Label the peak with P(J") or R(J") with a line between the label
    # and the peak minimum. shrinkB backs off the line by 10 pts so it doesn't
    # actually connect with the peak: this looks better.
    plt.annotate(f'{branch}({Jpp_v01[i]})', xytext=(nu_peaks_v01[i], -0.1),
                 xy=(nu_peaks_v01[i], I_peaks_v01[i]), ha='center',
                 arrowprops={'arrowstyle': '-', 'shrinkB': 10})

plt.ylim(-0.2,1.2)
plt.xlabel(r'$\tilde{\nu}/\mathrm{cm}^{-1}$')
plt.ylabel('$I_\mathrm{abs}/\mathrm{arb.\;units}$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_341_0.png)

图 30.3 $^{12}\text{C}^{16}\text{O}$ 红外光谱中基频带中心附近已标记的谱线。

我们可以对第一泛频带遵循相同的过程，使用文件 CO-v02.txt 中的数据：

```python
nu_v02, Iabs_v02 = np.genfromtxt('CO-v02.txt', unpack=True)
idx, _ = find_peaks(-Iabs_v02, prominence=0.003, width=5)
nu_peaks_v02, I_peaks_v02 = nu_v02[idx], Iabs_v02[idx]

Jpp_v02, Jp_v02 = assign_J(nu_peaks_v02)
print('Jpp:', Jpp_v02)
print('Jp :', Jp_v02)
```

```
40 peaks provided to assign
Jpp: [19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0  1  2  3  4
  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20]
Jp : [18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0  1  2  3  4  5
  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21]
```

### 30.2 拟合光谱

首先，我们需要合并峰位置和量子数分配的数组：

```python
# All the transitions in a single array.
nu_peaks = np.hstack((nu_peaks_v01, nu_peaks_v02))
# All the lower and upper state rotational quantum numbers.
Jpp = np.hstack((Jpp_v01, Jpp_v02))
Jp = np.hstack((Jp_v01, Jp_v02))
# All the lower and upper state vibrational quantum numbers.
# The bands are 0-1 and 0-2 so the lower state is always v=0.
vpp = np.hstack((np.zeros(Jpp_v01.shape), np.zeros(Jpp_v02.shape)))
# The upper state is v=1 or v=2 for the two bands.
vp = np.hstack((np.ones(Jpp_v01.shape), 2 * np.ones(Jpp_v02.shape)))
```

使用这些数组，我们可以根据上述跃迁波数表达式构建设计矩阵 X（参见第 19 章）：

```python
def make_X(vpp, Jpp, vp, Jp):
    return np.vstack(((vp+0.5) - (vpp+0.5),
                      (vpp+0.5)**2 - (vp+0.5)**2,
                      Jp*(Jp+1) - Jpp*(Jpp+1),
                      (vpp+0.5)*Jpp*(Jpp+1) - (vp+0.5)*Jp*(Jp+1),
                      (Jpp*(Jpp+1))**2 - (Jp*(Jp+1))**2)).T

X = make_X(vpp, Jpp, vp, Jp)
```

拟合本身进行得很顺利：

```python
res = np.linalg.lstsq(X, nu_peaks, rcond=None)
prm_vals = res[0]
sq_resid = res[1]
rank = res[2]
sing_vals = res[3]
print(f'Squared residuals: {sq_resid} cm-1, rms error: {np.sqrt(sq_resid)} cm-1\n'
      f'Rank of X: {rank} (should be = {X.shape[1]})\n'
      f'Singular values of X:{sing_vals}')
```

```
Squared residuals: [0.00457467] cm-1, rms error: [0.06763629] cm-1
Rank of X: 5 (should be = 5)
Singular values of X:[2.10195973e+05 3.23559535e+03 1.16404896e+02 3.04587234e+01
 1.95244413e+00]
```

注意残差相对较小：均方根误差是衡量拟合优度的一个合理指标。矩阵 X 的秩与待拟合参数的数量相同，这意味着模型不包含线性相关的项。

```python
prm_names = ('we', 'wexe', 'Be', 'alphae', 'De')
print(f'The fit parameters (cm-1):')
for prm_name, prm_val in zip(prm_names, prm_vals):
    print(f'{prm_name} = {prm_val:.6g}')
```

```
The fit parameters (cm-1):
we = 2169.75
```

### 30.2 拟合光谱

```
wexe = 13.2396
Be = 1.93137
alphae = 0.0175024
De = 6.20704e-06
```

这些值与文献值相当吻合，文献值基于更完整的模型函数进行了更广泛的拟合：

$\omega_e = 2169.81358 \text{ cm}^{-1}$
$\omega_e x_e = 13.28831 \text{ cm}^{-1}$
$B_e = 1.93128087 \text{ cm}^{-1}$
$\alpha_e = 0.01750441 \text{ cm}^{-1}$
$D_e = 6.12147 \times 10^{-6} \text{ cm}^{-1}$

拟合得到的参数可用于预测在测量光谱中未观测到的谱线位置。例如：

```
def predict(vpp, Jpp, vp, Jp):
    """Predict the wavenumber of the transition(s) (vpp, Jpp) -> (vp, Jp)."""
    X = make_X(vpp, Jpp, vp, Jp)
    nu_pred = X @ prm_vals
    return nu_pred

# Predict the position of the (0,0) -> (3, 1) line (R(1) of the second overtone):
print(f'nu(0,0 -> 3,1) = {predict(0, 0, 3, 1)} cm-1')
```

```
nu(0,0 -> 3,1) = [6354.10656502] cm-1
```

使用此函数，可以将所有拟合谱线的残差绘制在散点图上（图 30.4）。

![](img/7df614eef1330ce1d9472e5f5f680a70_343_0.png)

## 30 拟合 CO 的振动光谱

```
resid = nu_peaks - predict(vpp, Jpp, vp, Jp)

fig, (ax_v01, ax_v02) = plt.subplots(nrows=1, ncols=2)
ax_v01.scatter(nu_peaks[vp==1], resid[vp==1], marker='+')
ax_v01.set_xlim(2000, 2250)
ax_v01.set_ylim(-0.02, 0.02)
ax_v01.set_xlabel(r'$\tilde{\nu}/\mathrm{cm^{-1}}$')
ax_v01.set_ylabel(r'$\mathrm{(obs - calc)\;/cm^{-1}}$')
ax_v01.axhline(0, c='k', lw=1)
ax_v01.set_title(r'$v = 0 \rightarrow 1$')
ax_v02.scatter(nu_peaks[vp==2], resid[vp==2], marker='+')
ax_v02.set_ylim(-0.02, 0.02)
ax_v02.set_xlabel(r'$\tilde{\nu}/\mathrm{cm^{-1}}$')
ax_v02.set_yticks([])
ax_v02.axhline(0, c='k', lw=1)
ax_v02.set_title(r'$v = 0 \rightarrow 2$')
```

## 31 pandas

pandas 是一个免费的开源库，用于操作和分析表格数据。与 NumPy 的数组不同，pandas 的基本类数组数据结构 DataFrame 可以包含异构数据类型（浮点数、整数、字符串、日期等）；pandas 数据可以以层次结构存在，并通过大量用于转换和聚合的向量化函数进行访问。

pandas 主页 [https://pandas.pydata.org/](https://pandas.pydata.org/) 包含最新版本的详细信息以及如何下载和安装 pandas。在本章中，我们遵循将库导入为别名 `pd` 的常见约定：

```
python
import pandas as pd
```

pandas 的关键数据结构是 **Series** 和 **DataFrame**，分别表示一维值序列和数据表。本章将描述它们的基本属性和用法，重点介绍数据的读取、清理和绘图。

### 31.1 Series

最简单的形式下，**Series** 的创建方式与一维 NumPy 数组类似：

```
python
In [x]: DcH = pd.Series([-890, -1560, -2220, -2878, -3537])
In [x]: DcH
Out[x]:
0    -890
1   -1560
2   -2220
3   -2878
4   -3537
dtype: int64
```

Series 可以指定名称和数据类型：

```
In [x]: DcH = pd.Series(
    ...:     [-890, -1560, -2220, -2878, -3537],
    ...:     name="Enthalpy of Combustion /kJ.mol-1",
    ...:     dtype=float,
    ...: )

In [x]: DcH
Out[x]:
0    -890.0
1   -1560.0
2   -2220.0
3   -2878.0
4   -3537.0
Name: Enthalpy of Combustion /kJ.mol-1, dtype: float64
```

然而，与 NumPy 数组不同，pandas Series 中的每个元素都与一个 *索引* 相关联。由于我们没有显式设置索引，因此使用默认的整数序列（从 0 开始）作为索引：

```
In [x]: DcH.index
Out[x]: RangeIndex(start=0, stop=5, step=1)
```

**RangeIndex** 是一个 pandas 对象，它以内存高效的方式工作，类似于 Python 的内置 **range**，提供一个单调的整数序列。然而，通常使用除整数索引之外的其他标签来引用 **Series** 的行会很有用。可以通过传递一个序列作为 **index** 参数，或者从字典创建 **Series** 来实现条目的显式索引：

```
In [x]: DcH = pd.Series(
    ...:     [-890, -1560, -2220, -2878, -3537],
    ...:     name="Enthalpy of Combustion /kJ.mol-1",
    ...:     index=["CH4", "C2H6", "C3H8", "C4H10", "C5H12"],
    ...: )
```

或者：

```
In [x]: DcH = pd.Series(
    ...:     {"CH4": -890,
    ...:      "C2H6": -1560,
    ...:      "C3H8": -2220,
    ...:      "C4H10": -2878,
    ...:      "C5H12": -3537
    ...:      },
    ...:     name="Enthalpy of Combustion /kJ.mol-1",
    ...: )

In [x]: DcH
Out[x]:
CH4     -890
C2H6   -1560
C3H8   -2220
C4H10   -2878
C5H12   -3537
Name: Enthalpy of Combustion /kJ.mol-1, dtype: int64
```

这允许使用索引标签而不是整数来引用 Series 条目，这是一种很好的表达方式，可以单独引用：

```
In [x]: DcH["C2H6"]
Out[x]: -1560
```

而不是 DcH[1]（索引 Series 的第二个元素）。也可以使用索引标签列表：

```
In [x]: DcH[["CH4", "C3H8", "C5H12"]]
Out[x]:
CH4     -890
C3H8   -2220
C5H12  -3537
Name: Enthalpy of Combustion /kJ.mol-1, dtype: int64
```

（尽管 DcH[[0, 2, 4]] 也会给出相同的结果）。Python 风格的切片也可以按预期工作：

```
In [x]: DcH[2::-1]
Out[x]:
C3H8   -2220
C2H6   -1560
CH4     -890
Name: Enthalpy of Combustion /kJ.mol-1, dtype: int64
```

甚至可以使用类似切片的符号来表示索引标签，但请注意，在这种情况下，端点是 *包含* 的：

```
In [x]: DcH["C3H8":"CH4":-1]   # backwards, from propane to methane, inclusive
Out[x]:
C3H8   -2220
C2H6   -1560
CH4     -890
Name: Enthalpy of Combustion /kJ.mol-1, dtype: int64
```

如果索引标签是有效的 Python 标识符，也可以将行作为 Series 的 *属性* 来引用：

```
In [x]: DcH.C2H6
Out[x]: -1560
```

当然，可以像对 NumPy 数组一样，以向量化的方式对 Series 数据进行数值运算：

```
In [x]: DcH /= [16, 30, 44, 58, 72]   # divide by the hydrocarbon molar masses
In [x]: DcH.name = "Enthalpy of Combustion /kJ.g-1"
In [x]: DcH
Out[x]:
CH4     -55.625000
C2H6    -52.000000
C3H8    -50.454545
C4H10   -49.620690
C5H12   -49.125000
Name: Enthalpy of Combustion /kJ.g-1, dtype: float64
```

在上面，我们还更新了 Series 的 name 属性。请注意，数据类型也已从 int64 适当地更改为 float64，以适应新值。

比较操作和使用布尔操作过滤 Series 会创建一个新的 Series（可用于索引原始 Series）：

```
In [x]: abs(DcH) > 50
Out[x]:
CH4      True
C2H6     True
C3H8     True
C4H10    False
C5H12    False
Name: Enthalpy of Combustion /kJ.g-1, dtype: bool

In [x]: DcH[abs(DcH) > 50]
Out[x]:
CH4     -55.625000
C2H6    -52.000000
C3H8    -50.454545
Name: Enthalpy of Combustion /kJ.g-1, dtype: float64
```

测试 Series 的 *成员资格* 检查的是 *索引*，而不是 *值*：

```
In [x]: "C2H6" in DcH
Out[x]: True
```

Series 可以按其索引或值进行 *排序*，分别使用 Series.sort_index 和 Series.sort_values。默认情况下，这些方法返回一个新的 Series，但也可以使用参数 inplace=True 来更新原始 Series。另一个参数 ascending 可以是 True（默认值）或 False 以设置排序顺序。例如：

```
In [x]: Tm = pd.Series(
   ...:     {"Sc": 1541, "Ti": 1670, "V": 1910, "Cr": 1907, "Mn": 1246},
   ...:     name="Melting point, degC",
   ...:     dtype=float,
   ...: )

In [x]: Tm
Out[x]:
Sc    1541.0
Ti    1670.0
V     1910.0
Cr    1907.0
Mn    1246.0
Name: Melting point, degC, dtype: float64

In [x]: Tm.sort_values(ascending=False)    # Returns a new Series
Out[x]:
V     1910.0
Cr    1907.0
Ti    1670.0
Sc    1541.0
Mn    1246.0
Name: Melting point, degC, dtype: float64

In [x]: Tm.sort_values(inplace=True)       # Sorts in-place, returns None

In [x]: Tm
Out[x]:
Mn    1246.0
Sc    1541.0
Ti    1670.0
Cr    1907.0
V     1910.0
Name: Melting point, degC, dtype: float64

In [x]: Tm.sort_index()    # sort rows by index (alphabetically) instead of value
Out[x]:
Cr    1907.0
Mn    1246.0
Sc    1541.0
Ti    1670.0
V     1910.0
Name: Melting point, degC, dtype: float64
```

当两个 Series 组合时，它们会按索引标签对齐。

```
In [x]: DfusH = pd.Series(
    ...:     {"Sc": 14.1, "V": 21.5, "Mn": 12.9, "Fe": 13.8},
    ...:     name="Enthalpy of fusion /kJ.mol-1"
    ...: )

In [x]: DfusH
Out[x]:
Sc    14.1
V     21.5
Mn    12.9
Fe    13.8
Name: Enthalpy of fusion /kJ.mol-1, dtype: float64

In [x]: DfusS = DfusH / (Tm + 273.15) * 1000

In [x]: DfusS.name = "Entropy of fusion /J.K-1.mol-1"

In [x]: DfusS
```

输出[x]：
Cr          NaN
Fe          NaN
Mn    8.491591
Sc    7.772235
Ti          NaN
V     9.848155
Name: 熔化熵 /J.K-1.mol-1, dtype: float64

请注意，当索引之间无法建立对应关系时（一个Series中的索引标签在另一个中缺失），结果将是“非数字”（NaN）。`isnull`和`notnull`方法可用于检测这种情况：

输入[x]：DfusS.notnull()
输出[x]：
Cr    False
Fe    False
Mn     True
Sc     True
Ti    False
V      True
dtype: bool

在这个Series中，Mn、Sc和V具有有效的数据值。
实用的`dropna`方法返回一个仅包含非空值的Series：

输入[x]：DfusS.dropna()    # 或使用索引 DfusS[DfusS.notnull()]
输出[x]：
Mn    8.491591
Sc    7.772235
V     9.848155
dtype: float64

最后，要返回Series中数据的NumPy数组，请使用`values`属性：

输入[x]：DfusS.values
输出[x]：
array([       nan,        nan,  8.49159069,  7.77223493,        nan,
       9.84815519])

### 31.2 DataFrame

#### 31.2.1 定义DataFrame

DataFrame是一个二维数据表，可以看作是一组具有相同索引的、有序的Series列。要从字典创建一个简单的DataFrame，请将列名作为键，将序列（如列表）作为值，分配键值对：

输入[x]：lanthanides = pd.DataFrame(
    ...:     index=["La", "Ce", "Pr", "Nd", "Pm"],
    ...:     data={
    ...:         "atomic number": [57, 58, 59, 60, 61],
    ...:         "atomic radius /pm": [188, 182, 183, 182, 181],
    ...:         "melting point /degC": [920, 795, 935, 1024, None],
    ...:     },
    ...: )

输入[x]：lanthanides
输出[x]：
   atomic number  atomic radius /pm  melting point /degC
La             57                188                920.0
Ce             58                182                795.0
Pr             59                183                935.0
Nd             60                182               1024.0
Pm             61                181                  NaN

与Series一样，索引标记DataFrame的行，在本例中，每行有三列数据。数据中的`None`值在DataFrame中被赋值为NaN。

要重命名列或行，请调用`rename`，声明哪个轴（'index' [与'rows'相同，且为默认值] 或 'columns'¹）包含要重命名的标签，并传递一个将每个原始标签映射到其替换值的字典。请记住，如果您想修改原始DataFrame而不是返回一个新的副本，请设置`inplace=True`。例如：

输入[x]：lanthanides.rename({"atomic number": "Z"}, axis="columns", inplace=True)

输入[x]：lanthanides
输出[x]：
    Z  atomic radius /pm  melting point /degC
La  57                188                920.0
Ce  58                182                795.0
Pr  59                183                935.0
Nd  60                182               1024.0
Pm  61                181                  NaN

#### 31.2.2 访问行、列和单元格

直接用名称索引DataFrame会访问相应*列*中的所有行：

输入[x]：lanthanides["Z"]           # 或 lanthanides.Z
输出[x]：
La    57
Ce  58
Pr  59
Nd  60
Pm  61
Name: Z, dtype: int64

由于此列只是一个pandas Series，可以通过位置或引用索引标签来检索单个值：

输入[x]：lanthanides["Z"]["Nd"]    # 或 lanthanides.Z.Nd
输出[x]：60

这是“链式索引”（`[..][..]`）的一个例子，虽然它对于*访问*数据没有问题，但应避免用于*赋值*给DataFrame：根据数据在内存中的存储方式，索引表达式可能产生数据的*副本*而不是视图。赋值给此副本将使原始DataFrame保持不变，这大概不是想要的结果。因此，pandas会发出警告：

输入[x]：# 将Pm的未知熔点设置为估计值
输入[x]：lanthanides["melting point /degC"]["Pm"] = 1042
<ipython-input-95-019333525c8c>:1: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame

See the caveats in the documentation: https://pandas.pydata.org/...
lanthanides["melting point /degC"]["Pm"] = 1042

输入[x]：lanthanides
输出[x]：
    Z  atomic radius /pm  melting point /degC
La  57               188               920.0
Ce  58               182               795.0
Pr  59               183               935.0
Nd  60               182              1024.0
Pm  61               181              1042.0

在这种情况下，尽管有警告，赋值还是成功了；然而，为了避免不确定性，可靠地访问和赋值列、行和单元格的最佳方式是使用DataFrame的两个方法：`loc`和`iloc`。`loc`按行和列的*标签*进行选择。第一个索引通过索引名称或名称列表标识一个或多个行：

输入[x]：lanthanides.loc["La"]
输出[x]：
Z                       57.0
atomic radius /pm     188.0
melting point /degC   920.0
Name: La, dtype: float64

输入[x]：lanthanides.loc[["La", "Ce", "Pr"]]
输出[x]：
    Z  atomic radius /pm  melting point /degC
La 57 188 920.0
Ce 58 182 795.0
Pr 59 183 935.0

第二个索引标识列：

输入[x]：lanthanides.loc["Ce", "atomic radius /pm"]
输出[x]：182

输入[x]：lanthanides.loc["Ce", ["Z", "atomic radius /pm"]]
输出[x]：
Z 58.0
atomic radius /pm 182.0
Name: Ce, dtype: float64

`loc`支持切片、“花式”索引和布尔索引：

输入[x]：# 所有镧系元素，直到Pr；列从atomic radius到Z（反向）
输入[x]：lanthanides.loc[lanthanides.Z <= 59, "atomic radius /pm":"Z":-1]
输出[x]：
atomic radius /pm Z
La 188 57
Ce 182 58
Pr 183 59

第二种方法`iloc`通过数值索引位置检索数据：

输入[x]：lanthanides.iloc[1] # 第二个镧系元素的数据
输出[x]：
Z 58.0
atomic radius /pm 182.0
melting point /degC 795.0
Name: Ce, dtype: float64

输入[x]：lanthanides.iloc[:, [1, 2]] # 所有行，第二和第三列
输出[x]：
atomic radius /pm melting point /degC
La 188 920.0
Ce 182 795.0
Pr 183 935.0
Nd 182 1024.0
Pm 181 1042.0

输入[x]：lanthanides.iloc[-1, 0] # 最后一行，第一列（Pm的Z）
输出[x]：61

要删除行，请使用`drop`方法（如果希望操作在DataFrame本身上执行而不是返回一个新的DataFrame，请使用`inplace=True`）：

输入[x]：lanthanides.drop("Pm", inplace=True)

输入[x]：lanthanides
输出[x]：
Z atomic radius /pm melting point /degC
La 57 188 920.0
Ce 58 182 795.0
Pr 59 183 935.0
Nd 60 182 1024.0

要删除列，请使用`del`关键字或`drop`方法，并设置`axis='columns'`或`axis=1`：

输入[x]：# 可以使用 del lanthanides["atomic radius /pm"] 或：
输入[x]：lanthanides.drop("atomic radius /pm", axis="columns", inplace=True)

输入[x]：lanthanides
输出[x]：
    Z  melting point /degC
La  57              920.0
Ce  58              795.0
Pr  59              935.0
Nd  60             1024.0

可以通过提供正确长度的列表（数组、元组等）或字典来向DataFrame添加列：

输入[x]：lanthanides["boiling point /degC"] = [3469, 3468, 3127, 3027]

输入[x]：lanthanides
输出[x]：
    Z  melting point /degC  boiling point /degC
La  57              920.0                3469
Ce  58              795.0                3468
Pr  59              935.0                3127
Nd  60             1024.0                3027

或者，可以将pandas Series赋值给DataFrame：

输入[x]：I = pd.Series({"La": 538, "Pr": 523, "Nd": 529})
输入[x]：lanthanides["ionization energy /kJ.mol-1"] = I

输入[x]：lanthanides
输出[x]：
    Z  melting point /degC  boiling point /degC  ionization energy /kJ.mol-1
La  57              920.0                3469                       538.0
Ce  58              795.0                3468                         NaN
Pr  59              935.0                3127                       523.0
Nd  60             1024.0                3027                       529.0

请注意，Series的索引不必与DataFrame的索引匹配：Series中不在DataFrame中的行会被（静默地）丢弃；DataFrame中不在Series中的行会被赋值为NaN：

输入[x]：I = pd.Series({"La": 538, "Pr": 523, "Nd": 529, "Pm": 536})
输入[x]：lanthanides["ionization energy /kJ.mol-1"] = I

输入[x]：lanthanides

### 31.2 DataFrame

```
Out[x]:
   Z  melting point /degC  boiling point /degC  ionization energy /kJ.mol-1
La  57               920.0               3469                       538.0
Ce  58               795.0               3468                         NaN
Pr  59               935.0               3127                       523.0
Nd  60              1024.0               3027                       529.0
```

表 31.1 重要的 pandas 数据汇总方法。应用于 DataFrame 时，参数 `axis` 默认为 0（'行'）；若要计算沿列方向的相同统计量，请设置 `axis=1`（或 'columns'）。

| 方法 | 描述 |
|---|---|
| min | 最小值 |
| argmin | Series 中最小值的索引位置 |
| idxmin | DataFrame 中每列或每行最小值的索引标签（或列名） |
| max | 最大值 |
| argmax | Series 中最大值的索引（或列）位置 |
| idxmax | DataFrame 中每列或每行最大值的索引标签（或列名） |
| sum | 每列或每行的总和 |
| prod | 每列或每行的乘积 |
| mean | 沿每列或每行的平均值 |
| median | 沿每列或每行的中位数 |
| std | 沿每列或每行的标准差 |
| var | 沿每列或每行的方差 |

更复杂的 DataFrame 连接方法，例如 `join` 和 `merge`（它们模拟了关系数据库的行为）也可用——详情请参阅文档。²

#### 31.2.3 排序与统计

pandas 提供了许多方法来描述 DataFrame 中包含的数据；其中更重要的方法列于表 31.1，并在本节中通过示例进行演示。

我们将首先使用以下 DataFrame 中关于卤素性质的数据。

```
In [x]: df = pd.DataFrame()
In [x]: df.index = "F Cl Br I At".split()
In [x]: df["Z"] = [9, 17, 35, 53, 85]
In [x]: df["X-X bond strength /kJ.mol-1"] = [159, 243, 193, 151, None]
In [x]: df["melting point /K"] = [53.5, 171.6, 265.8, 386.9, 575]
In [x]: df
```

² https://pandas.pydata.org/docs/reference/frame.html.

```
Out[x]:
      Z  X-X bond strength /kJ.mol-1  melting point /K
F     9                         159.0             53.5
Cl   17                         243.0            171.6
Br   35                         193.0            265.8
I    53                         151.0            386.9
At   85                          NaN             575.0
```

默认情况下，`min` 和 `max` 方法返回每列的最小值和最大值，忽略 NaN 值，这对于此 DataFrame 是合适的：

```
In [x]: df.min()
Out[x]:
Z                                    9.0
X-X bond strength /kJ.mol-1       151.0
melting point /K                   53.5
dtype: float64
```

请注意，这些数据是一个包含每列最小值的 Series，它们并不对应于单行中的数据。Series 的 `dtype` 已被设置为 `float64` 以容纳必要的值，这就是为什么原子序数显示为实数 9.0。

要返回每列最小值或最大值对应的索引标签，请使用 `idxmin` 和 `idxmax`。例如，

```
In [x]: df.idxmax()
Out[x]:
Z                                    At
X-X bond strength /kJ.mol-1         Cl
melting point /K                     At
dtype: object
```

也就是说，包含 Z 最大值的行是索引标签为 'At' 的行，形成最强同核键的是 'Cl'，等等。可以通过选择此索引标签来检索 DataFrame 中对应于某一列最大值的整行数据：

```
In [x]: idx = df["X-X bond strength /kJ.mol-1"].idxmax()

In [x]: idx
Out[x]: 'Cl'

In [x]: df.loc[idx]
Out[x]:
Z                                    17.0
X-X bond strength /kJ.mol-1       243.0
melting point /K                   171.6
Name: Cl, dtype: float64
```

`argmin` 和 `argmax` 类似，但仅适用于 Series（即 DataFrame 的单列或单行）。

```
In [x]: df["X-X bond strength /kJ.mol-1"].argmin()
Out[x]: 3
```

（索引为 3 的行，对应标签 'I'，形成最弱的同核键）。

平均值和其他统计聚合操作遵循类似的语法。考虑以下包含三个水样 pH 测量值的 DataFrame：

```
In [x]: pH = pd.DataFrame(
...:     {
...:         "Sample 1": [8.6, 8.5, 9.0, 8.8, None, 8.3, 9.1, 8.5],
...:         "Sample 2": [8.6, 9.0, 9.1, 9.0, 8.9, 8.4, None, 8.3],
...:         "Sample 3": [8.5, 9.1, 8.8, 9.2, 9.0, 8.6, 9.0, 8.5],
...:     },
...:     index="A B C D E F G H".split(),
...: )
In [x]: pH.index.name = "Measurement"
...:
In [x]: pH
Out[x]:
              Sample 1  Sample 2  Sample 3
Measurement                                
A                  8.6       8.6       8.5
B                  8.5       9.0       9.1
C                  9.0       9.1       8.8
D                  8.8       9.0       9.2
E                  NaN       8.9       9.0
F                  8.3       8.4       8.6
G                  9.1       NaN       9.0
H                  8.5       8.3       8.5
```

`mean` 函数可以应用于行（默认）或列：

```
In [x]: pH.mean()
Out[x]:
Sample 1    8.685714
Sample 2    8.757143
Sample 3    8.837500
dtype: float64

In [x]: pH.mean(axis=1)
Out[x]:
Measurement
A    8.566667
B    8.866667
C    8.966667
D    9.000000
E    8.950000
F    8.433333
G    9.050000
H    8.433333
dtype: float64
```

函数 `median`、`std`（标准差）和 `var`（方差）的工作方式类似：

```
In [x]: pH.std()
Out[x]:
Sample 1    0.291139
Sample 2    0.320713
Sample 3    0.277424
dtype: float64
```

最后，有一个便捷的方法 `describe`，用于汇总 DataFrame 的内容，包括上述统计量以及百分位数信息：

```
In [x]: pH.describe()
Out[x]:
        Sample 1  Sample 2  Sample 3
count   7.000000  7.000000  8.000000
mean    8.685714  8.757143  8.837500
std     0.291139  0.320713  0.277424
min     8.300000  8.300000  8.500000
25%     8.500000  8.500000  8.575000
50%     8.600000  8.900000  8.900000
75%     8.900000  9.000000  9.025000
max     9.100000  9.100000  9.200000
```

### 31.3 读写 Series 和 DataFrame

#### 31.3.1 读取文本文件

将文本数据文件读入 DataFrame 的核心方法是 `pd.read_csv`。它的工作方式与 NumPy 的 `genfromtxt` 方法非常相似，但增加了命名列和设置 DataFrame 索引的额外功能。它接受不少于 52 个可能的参数，但最重要的是以下这些：³

- `filepath_or_buffer`（必需）：要读取的文件路径：可以是本地文件或用于从互联网获取数据的 URL。
- `sep`：列分隔符；默认为 `','`，但对于空格分隔的列使用 `'\s+'`，对于制表符分隔的列使用 `'\t'`，或设置为 `None` 以强制 pandas 尝试推断分隔符。另请参阅 `delim_whitespace`。
- `delimiter`：`sep` 的别名。
- `header`：用作列名的行号（索引）。默认为 `header=0`：使用第一行作为列名。注意：如果文件没有标题行，请指定 `header=None` 并使用 `names` 参数设置列名。
- `names`：要使用的唯一列名序列。如果文件没有标题行，除了设置 `names` 外，还需设置 `header=None`。
- `index_col`：用作 DataFrame 行标签的列。
- `usecols`：列索引序列（类似于 NumPy 的 `genfromtxt` 方法）或列名，用于标识要读入 DataFrame 的列。
- `squeeze`：如果所需数据仅包含一列，则 `squeeze=True` 将返回一个 Series 而不是默认的 DataFrame。
- `converters`：一个函数字典，用于将输入文件中指定列的值转换为 DataFrame 的数据值。字典键可以是列索引或列名。
- `skiprows`：一个整数，指定在读取数据之前要跳过的文件开头的行数，或一个序列，指定要跳过的行的索引。
- `skipfooter`：要跳过的文件底部的行数（默认为 0）。
- `nrows`：要读取的文件行数：这对于从非常大的文件中读取子集行以进行测试或探索其数据很有用。
- `na_values`：一个字符串或字符串序列，除了默认值（包括 'NaN'、'NA'、'NULL' 和 '#N/A'）外，这些值也将被视为 NaN（完整列表请参阅文档）。
- `parse_dates`：设置为 True 以将索引列解析为日期时间对象序列；此参数还有其他选项（请参阅在线文档）。
- `comment`：指定一个字符，例如 '#'，当在行首找到时，表示整行将被忽略。
- `skip_blank_lines`：默认为 True，跳过输入文件中的空行；设置为 False 则将这些行解释为一行 NaN 值。
- `delim_whitespace`：可以设置为 True 而不是指定 `sep='\s+'`，以表示数据列由空格分隔。

³ 完整描述请参阅文档 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html。

#### 31.3.2 写入文本文件

DataFrame 方法 `to_csv` 将其数据输出到文本文件，格式根据下面总结的参数设置。⁴

- `path_or_buf`：要输出到的文件路径或文件对象；如果为 None，则 DataFrame 将作为字符串返回。
- `sep`：单字符字段分隔符（默认为 ','）。
- `na_rep`：用于表示缺失数据的字符串（默认为空字符串 ''）。

⁴ 完整文档可在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_csv.html 获取。

- **float_format**：浮点数的C语言风格格式说明符。
- **columns**：标识要输出的列的序列。
- **header**：默认为True，表示应输出列名；也可设置为False或列名列表。
- **index**：默认为True，表示应输出行名。
- **compression**：可选值为 'infer'、'gzip'、'bz2'、'zip'、'xz' 或 None，用于指定是否以及如何压缩输出文件。默认值为 'infer'：pandas根据文件扩展名推断压缩方法。

### 31.4 示例

#### E31.1

*元素的熔点和沸点*

文件 `element-data.csv` 可从 [https://scipython.com/chem/egia/](https://scipython.com/chem/egia/) 获取，其中包含以逗号分隔的、关于元素性质的表格数据。缺失数据用连字符 '-' 表示。

```python
import pandas as pd
df = pd.read_csv('element-data.csv', index_col=0, na_values='-')
# 显示DataFrame的前5行。
df.head()
```

| Symbol | name | Z | ... | abundance | melting point /K | boiling point /K |
|---|---|---|---|---|---|---|
| H | Hydrogen | 1 | ... | 1.40e-03 | 13.99 | 20.271 |
| He | Helium | 2 | ... | 8.00e-09 | 1.80 | 4.222 |
| Li | Lithium | 3 | ... | 2.00e-05 | 453.70 | 1603.000 |
| Be | Beryllium | 4 | ... | 2.80e-06 | 1560.00 | 2742.000 |
| B | Boron | 5 | ... | 1.00e-05 | 2349.00 | 4200.000 |

[5 行 x 8 列]

丰度是元素在地壳中的分数值；在本例中，我们可能更倾向于用百万分率（ppm）来表示：

```python
df['abundance'] *= 1.e6
# 同时重命名列以包含“单位”。
df.rename(columns={'abundance': 'abundance /ppm'}, inplace=True)
```

标准的类NumPy操作也可以在pandas DataFrame上执行。例如，要确定哪些元素在室温下（并隐含标准压力下）是液体：

```python
Troom = 298
# 液体是那些熔点低于室温但沸点高于室温的元素。
df[(df['melting point /K'] < Troom) & (df['boiling point /K'] > Troom)]
```

| Symbol | name | Z | ... | melting point /K | boiling point /K |
|---|---|---|---|---|---|
| Br | Bromine | 35 | ... | 265.8 | 332.00 |
| Hg | Mercury | 80 | ... | 234.3 | 629.88 |
| Fr | Francium | 87 | ... | 281.0 | 890.00 |

[3 行 x 8 列]

我们也可以用类似的方式确定密度最大和密度最小的固体元素：

```python
symbol = df['density /kg.m-3'].idxmax()
rho_max = df.loc[symbol]['density /kg.m-3']
print(f'Element with the greatest density: {symbol} ({rho_max} kg.m-3)')

# 首先从DataFrame中提取所有固体元素。
solids_df = df[df['melting point /K'] > Troom]
symbol = solids_df['density /kg.m-3'].idxmin()
rho_min = df.loc[symbol]['density /kg.m-3']
print(f'Solid element with the lowest density: {symbol} ({rho_min} kg.m-3)')
```

Element with the greatest density: Os (22590.0 kg.m-3)
Solid element with the lowest density: Li (534.0 kg.m-3)

丰度可以绘制为折线图；在这种情况下，对y轴使用对数刻度最为有用（图31.1）。

```python
import numpy as np
import matplotlib.pyplot as plt
```

![](img/7df614eef1330ce1d9472e5f5f680a70_361_0.png)

```python
fig, ax = plt.subplots()
# 由于我们将对丰度取对数，因此将零替换为NaN。
ax.plot(df['Z'], df['abundance /ppm'].replace(0, np.nan))
ax.set_yscale('log')
ax.set_ylim(1e-12, 1e7)

# 为一些重要元素添加标签和标记。
symbols = ['O', 'Si', 'Ca', 'Fe', 'Ag', 'Sn', 'Au', 'Pb']
for symbol in symbols:
    x, y = df.loc[symbol, ['Z', 'abundance /ppm']]
    ax.text(x, y, symbol, ha='center', va='bottom')
ax.scatter(*df.loc[symbols, ['Z', 'abundance /ppm']].T.values)
ax.set_xlabel(r'$Z$')
ax.set_ylabel(r'abundance /ppm')
```

#### E31.2

反应吉布斯自由能与平衡常数

文件 `thermo-data.csv` 可从 https://scipython.com/chem/gic 获取，其中包含几种化合物的气相热力学数据。以逗号分隔的列包括：化学式、InChIKey、标准摩尔生成焓（$\Delta_f H_m^\ominus$，单位为 kJ mol$^{-1}$，温度为298 K）、标准摩尔熵（$S_m^\ominus$，单位为 J K$^{-1}$ mol$^{-1}$，温度为298 K），以及根据以下Shomate方程，用于表示 $\Delta_f H_m^\ominus$、$S_m^\ominus$ 和标准摩尔热容 $C_{p,m}^\ominus$ 随温度变化的系数 $A - H$：

$$C_{p,m}^\ominus = A + Bt + Ct^2 + Dt^3 + \frac{E}{t^2},$$

$$\Delta_f H_m^\ominus = \Delta_f H_m^\ominus(298 \text{ K}) + At + \frac{Bt^2}{2} + \frac{Ct^3}{3} + \frac{Dt^4}{4} - \frac{E}{t} + F - H,$$

$$S_m^\ominus = A \ln t + Bt + \frac{Ct^2}{2} + \frac{Dt^3}{3} - \frac{E}{2t^2} + G,$$

其中 $t = (T / \text{K})/1,000$。

我们将使用pandas的read_csv方法读取数据文件。注释由 '#' 字符表示，我们希望按化学式（第0列）为行建立索引：

```python
import numpy as np
from scipy.constants import R   # 气体常数，J.K-1.mol-1
import pandas as pd
```

```python
df = pd.read_csv('thermo-data.csv', comment='#', index_col=0)
```

```python
df
```

| formula | InChIKey | DfHo_298 | So_298 | A | ... | H |
|---|---|---|---|---|---|---|
| CH4 | VNWKT...SA-N | -74.87 | 188.660 | -0.703029 | ... | -74.8731 |
| CO | UGFAI...SA-N | -110.53 | 197.660 | 25.567590 | ... | -110.5271 |
| ... | ... | ... | ... | ... | ... | ... |
| O2 | MYMOF...SA-N | 0.00 | 205.152 | 30.032350 | ... | 0.0000 |

列标题取自文件的第一行（非注释行），但该行中逗号后的空格进入了列名：

```python
df.columns
```

```
Index([' InChIKey', ' DfHo_298', ' So_298', ' A', ' B', ' C', ' D', ' E', ' F',
       ' G', ' H'],
      dtype='object')
```

有一个简单的方法可以去除这些多余的空格：对它们调用 **str.strip** 方法：

```python
df.columns = df.columns.str.strip()
```

```python
df.columns
```

```
Index(['InChIKey', 'DfHo_298', 'So_298', 'A', 'B', 'C', 'D', 'E', 'F', 'G',
       'H'],
      dtype='object')
```

现在可以使用常规的pandas语法访问数据：

```python
df.loc['CO']    # 与CO相关的热力学数据
```

```
InChIKey    UGFAIRIUMAVXCW-UHFFFAOYSA-N
DfHo_298              -110.53
So_298                197.66
A                   25.56759
B                   6.09613
C                   4.054656
D                  -2.671301
E                   0.131021
F                 -118.0089
G                  227.3665
H                 -110.5271
Name: CO, dtype: object
```

定义几个函数来计算指定化学式的气相化合物在任意温度 $T$ 下的 $\Delta_f H_m^\ominus$ 和 $S_m^\ominus$ 将会很有帮助，使用上述Shomate方程：

```python
def get_DfH(formula, T):
    """返回化学式在T K时的标准摩尔生成焓。"""
    s = df.loc[formula]
    t = T / 1000
    return (s.DfHo_298 + s.A * t + s.B * t**2 / 2 + s.C * t**3 / 3
            + s.D * t**4 / 4 - s.E / t + s.F - s.H)

def get_S(formula, T):
    """返回化学式在T K时的标准摩尔熵。"""
    s = df.loc[formula]
    t = T / 1000
    return (s.A * np.log(t) + s.B * t + s.C * t**2 / 2 + s.D * t**3 / 3
            - s.E / 2 / t**2 + s.G)
```

这些公式可用于计算标准反应吉布斯自由能变化 $\Delta_r G_m^\ominus$，进而得到不同温度下反应的平衡常数。例如，考虑可用于生产氢气的*水煤气变换反应*：

$$\text{CO(g)} + \text{H}_2\text{O(g)} \rightleftharpoons \text{H}_2\text{(g)} + \text{CO}_2\text{(g)}$$

$$\Delta_r H_m^\ominus = \Delta_f H_m^\ominus(\text{H}_2\text{(g)}) + \Delta_f H_m^\ominus(\text{CO}_2\text{(g)}) - \Delta_f H_m^\ominus(\text{CO(g)}) - \Delta_f H_m^\ominus(\text{H}_2\text{O(g)}),$$
$$\Delta_r S_m^\ominus = S_m^\ominus(\text{H}_2\text{(g)}) + S_m^\ominus(\text{CO}_2\text{(g)}) - S_m^\ominus(\text{CO(g)}) - S_m^\ominus(\text{H}_2\text{O(g)}),$$
$$\Delta_r G_m^\ominus = \Delta_r H_m^\ominus - T\Delta_r S_m^\ominus,$$
$$K = \exp\left(-\frac{\Delta_r G_m^\ominus}{RT}\right),$$

其中相关量在所关注的温度下计算。
使用上述函数，可以在 $T = 850$ K时计算反应物和产物的摩尔生成焓和标准摩尔熵：

```python
# 温度，K
T = 850
# 获取生成焓和熵
DfH, S = {}, {}
species = ('CO', 'H2O', 'H2', 'CO2')
for formula in species:
    DfH[formula] = get_DfH(formula, T)
    S[formula] = get_S(formula, T)
```

由此可以计算标准反应焓变、熵变和吉布斯自由能变化：

```python
# 标准反应焓变和熵变：
DrH = DfH['H2'] + DfH['CO2'] - DfH['CO'] - DfH['H2O']
DrS = S['H2'] + S['CO2'] - S['CO'] - S['H2O']
# 标准吉布斯自由能；注意将DrS转换为kJ.K-1.mol-1：
DrG = DrH - T * DrS / 1000
```

print(f'DrH({T} K) = {DrH:.1f} kJ.mol-1')
print(f'DrS({T} K) = {DrS:.1f} J.K-1.mol-1')
print(f'DrG({T} K) = {DrG:.1f} kJ.mol-1')

DrH(850 K) = -36.3 kJ.mol-1
DrS(850 K) = -33.4 J.K-1.mol-1
DrG(850 K) = -7.9 kJ.mol-1

最后，平衡常数为：

K = np.exp(-DrG * 1000 / R / T)
print(f'K = {K:.2f}')

K = 3.05

上述代码可以很容易地推广到任何反应：

def get_K(species, T):
    """
    给定一组化学计量数 (a, b, c, ...) 和物种化学式 (A, B, C, ...)，
    指定一个气相反应：aA + bB + ... <-> cC + dD + ...
    其中反应物的化学计量数为负，产物为正，
    返回该反应在温度 T（单位：K）下的平衡常数。
    例如，对于 CO + H2O <-> H2 + CO2，
    species = [(-1, 'CO'), (-1, 'H2O'), (1, 'H2'), (1, 'CO2')]
    """

    DrH = sum(n * get_DfH(formula, T) for n, formula in species)
    DrS = sum(n * get_S(formula, T) for n, formula in species)
    DrG = DrH - T * DrS / 1000
    K = np.exp(-DrG * 1000 / R / T)
    return DrH, DrS, DrG, K

DrH, DrS, DrG, K = get_K([(-1, 'CO'), (-1, 'H2O'), (1, 'H2'), (1, 'CO2')], 850)
print(K)

3.0532234828745612

对于一个平衡位置远在右侧（产物）的反应，考虑甲烷的燃烧：

CH₄(g) + 2O₂(g) ⟶ CO₂(g) + 2H₂O(g)

DrH, DrS, DrG, K = get_K([(-1, 'CH4'), (-2, 'O2'), (1, 'CO2'), (2, 'H2O')], 850)
print(f'DrH({T} K) = {DrH:.1f} kJ.mol-1')
print(f'DrS({T} K) = {DrS:.1f} J.K-1.mol-1')
print(f'DrG({T} K) = {DrG:.1f} kJ.mol-1')
print(f'K = {K:.2e}')

DrH(850 K) = -799.9 kJ.mol-1
DrS(850 K) = 0.7 J.K-1.mol-1
DrG(850 K) = -800.5 kJ.mol-1
K = 1.56e+49

正如预期的那样，对于一个高度放热且系统熵增加的反应，平衡常数 K 非常大，该反应会进行到底。

#### E31.3

##### 双原子分子的模拟转振光谱

文件 diatomic-data.tab（可从 https://scipython.com/chem/egib 获取）包含以 cm⁻¹ 为单位的参数，描述了选定双原子分子的能级。这些能量可以写成以下形式：

$S(v, J) = G(v) + F(v, J)$，

其中非谐振动能参数化为：

$G(v) = \omega_e \left(v + \frac{1}{2}\right) - \omega_e x_e \left(v + \frac{1}{2}\right)^2 + \omega_e y_e \left(v + \frac{1}{2}\right)^3$

转动能包括离心畸变和振动-转动相互作用项：

$F(v, J) = B_v J(J + 1) - D_v [J(J + 1)]^2$
$B_v = B_e - \alpha_e \left(v + \frac{1}{2}\right) + \gamma_e \left(v + \frac{1}{2}\right)^2$
$D_v = D_e - \beta_e \left(v + \frac{1}{2}\right)$。

在本例中，我们将使用这些数据绘制 $^1\text{H}^{35}\text{Cl}$ 基频带（$v = 1 \leftarrow 0$）的转振（红外）光谱。

一些定义、库导入以及来自 SciPy 的 physical_constants 模块的一些有用的物理常数：

import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

from scipy.constants import physical_constants
# 第二辐射常数，c2 = hc/kB，单位：cm.K
c2 = physical_constants['second radiation constant'][0] * 100
# 光速 (m.s-1)，原子质量常数 (kg) 和玻尔兹曼常数 (J.K-1)
c = physical_constants['speed of light in vacuum'][0]
u = physical_constants['atomic mass constant'][0]
kB = physical_constants['Boltzmann constant'][0]

### 31.4 示例

数据位于固定宽度字段中，由空格分隔，星号字符用作缺失值的占位符。

df = pd.read_csv('diatomic-data.tab', sep='\s+', index_col=0, na_values='*')
df

| parameter | (12C)(16O) | (1H)(35Cl) | ... | (1H)(81Br) | (16O)2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| we | 2169.813600 | 2990.946300 | ... | 2648.975000 | 1580.193000 |
| wexe | 13.288310 | 52.818600 | ... | 45.217500 | 11.981000 |
| weye | NaN | 0.224370 | ... | -0.002900 | 0.047470 |
| Be | 1.931281 | 10.593416 | ... | 8.464884 | 1.437677 |
| alpha_e | 0.017504 | 0.307181 | ... | 0.233280 | 0.015930 |

[5 rows x 6 columns]

首先，我们需要一个函数，使用上述 $S(v, J)$ 公式计算转振态（单位：cm$^{-1}$）的能量。

def get_E(v, J, molecule):
    """返回分子在状态 (v, J) 的能量，单位：cm-1。"""

    # 获取参数，将 NaN 值替换为 0
    prms = df[molecule].fillna(0)
    vfac, Jfac = v + 0.5, J * (J+1)
    Bv = prms['Be'] - prms['alpha_e'] * vfac + prms['gamma_e'] * vfac**2
    Dv = prms['De'] - prms['beta_e'] * vfac
    F = Bv * Jfac - Dv * Jfac**2
    G = prms['we'] * vfac - prms['wexe'] * vfac**2 + prms['weye'] * vfac**3
    return G + F

接下来，通过 prms DataFrame 的列标题识别分子，并决定要计算多少个能级；这里对于每个振动态 $v=0, 1, 2$，计算到 $J=50$。这些能级及其简并度（$2J+1$）存储在一个名为 states 的新 DataFrame 中，该 DataFrame 具有多级索引：每一行由元组 (v, J) 标识。

T = 296
molecule = '(1H)(35Cl)'
states_vmax, states_Jmax = 2, 50
index = pd.MultiIndex.from_tuples(
    ((v, J) for v in range(states_vmax+1) for J in range(states_Jmax+1)),
    names=['v', 'J'])
states = pd.DataFrame(index=index, columns=('E', 'g'), dtype=float)
for v, J in index:
    # 设置能量和简并度列。
    states.loc[(v, J), 'E'] = get_E(v, J, molecule)
    states.loc[(v, J), 'g'] = 2 * J + 1
# 将简并度列的数据类型转换为 int。
states = states.convert_dtypes()
states

| v | J | E | g |
|---|---|---|---|
| 0 | 0 | 1482.296546 | 1 |
| | 1 | 1503.174069 | 3 |
| | 2 | 1544.916349 | 5 |
| | 3 | 1607.497853 | 7 |
| | 4 | 1690.88028 | 9 |
| ... | ... | ... | ... |
| 2 | 46 | 25906.990015 | 93 |
| | 47 | 26609.673157 | 95 |
| | 48 | 27317.604419 | 97 |
| | 49 | 28030.171006 | 99 |
| | 50 | 28746.747356 | 101 |

[153 rows x 2 columns]

根据计算出的态能量和简并度计算配分和 $q$：

$$q = \sum_i g_i \exp \left( -\frac{hc(E_i - E_0)}{k_B T} \right)$$

E, g = states['E'], states['g']
E0 = get_E(0, 0, molecule)
# 在配分和中，能量从零点能级开始测量。
q = np.sum(g * np.exp(-c2 * (E - E0) / T))

在计算跃迁时，不必使用上述所有态（因为在此温度下，较高 $J$ 的能级几乎不会被占据，相应的谱线强度也很小）：为计算光谱设置一个新的转动量子数最大值，并构建一个新的 DataFrame 来存储跃迁数据。对于闭壳层双原子分子，转振光谱有两个分支，$P(J'')$ 和 $R(J'')$，分别对应 $\Delta J = J' - J'' = -1$ 和 $+1$。该 DataFrame 的索引将是对应于此指定的字符串。

trans_Jmax = 20
Jpp_P = np.arange(trans_Jmax, 0, -1)
Jpp_R = np.arange(0, trans_Jmax)
Pbranch = [f'P({Jpp})' for Jpp in Jpp_P]
Rbranch = [f'R({Jpp})' for Jpp in Jpp_R]
trans = pd.DataFrame(index=np.concatenate((Pbranch, Rbranch)))
trans['Jpp'] = np.concatenate((Jpp_P, Jpp_R))
trans['Jp'] = np.concatenate((Jpp_P-1, Jpp_R+1))
vp, vpp = 1, 0

现在，遍历 $J''$ 和 $J'$ 的值，根据 states 表中的能量计算跃迁波数和相对谱线强度。谱线强度由下式给出：

### 31.4 示例

$$S \propto \tilde{\nu}_0 \frac{H(J'')}{q} \exp \left( -\frac{c_2 E''}{T} \right) \left[ 1 - \exp \left( -\frac{c_2 \tilde{\nu}_0}{T} \right) \right],$$

其中 $H(J'')$ 是 Hönl-London 因子，对于 R 支谱线等于 $J'' + 1$，对于 P 支谱线等于 $J''$。

for br, (Jpp, Jp) in trans[['Jpp', 'Jp']].iterrows():
    # 在 trans 表中存储跃迁的上态和下态能量，
    # 从零点能级开始测量。
    Epp = states.loc[(vpp, Jpp), 'E'] - E0
    Ep = states.loc[(vp, Jp), 'E'] - E0
    nu = Ep - Epp
    # 同时计算相对强度，包括 Honl-London 因子，
    # P 支：H(J") = J"，R 支：H(J") = J"+1
    HLfac = Jpp
    if Jp - Jpp == 1:
        HLfac = Jpp + 1
    rS = nu * HLfac / q * np.exp(-c2 * Epp / T) * (1 - np.exp(-c2 * nu / T))
    trans.loc[br, ['Epp', 'Ep', 'nu0', 'rS']] = Epp, Ep, nu, rS

trans.head()

| | Jpp | Jp | Epp | Ep | nu0 | rS |
|---|---|---|---|---|---|---|
| P(20) | 20 | 19 | 4290.892494 | 6659.631076 | 2368.738583 | 0.000002 |
| P(19) | 19 | 18 | 3890.321554 | 6289.184891 | 2398.863337 | 0.000014 |
| P(18) | 18 | 17 | 3508.202491 | 5936.818786 | 2428.616295 | 0.000086 |
| P(17) | 17 | 16 | 3144.777869 | 5602.762558 | 2457.984688 | 0.000478 |
| P(16) | 16 | 15 | 2800.277487 | 5287.233239 | 2486.955751 | 0.002430 |

要计算光谱，首先建立一个覆盖跃迁频率范围的波数网格（并留出一点余量）。

# 最大和最小跃迁波数。
numin, numax = trans['nu0'].min(), trans['nu0'].max()
# 在波数网格的两端各填充 5 cm-1
numin, numax = round(numin) - 5, round(numax) + 5
nu = np.arange(numin, numax, 0.001)

同时定义一些归一化的线型函数：高斯轮廓 $f_G$（用于多普勒展宽）和洛伦兹轮廓 $f_L$（用于压力展宽主导的情况），分别用它们的半高半宽（HWHM）$\alpha_D$ 和 $\gamma_L$ 表示：

$$f_G(\tilde{\nu}; \tilde{\nu}_0, \alpha_D) = \sqrt{\frac{\ln 2}{\alpha_D^2 \pi}} \exp \left[ -\ln 2 \frac{(\tilde{\nu} - \tilde{\nu}_0)^2}{\alpha_D^2} \right],$$

$$f_L(\tilde{\nu}; \tilde{\nu}_0, \gamma_L) = \frac{\gamma_L / \pi}{(\tilde{\nu} - \tilde{\nu}_0)^2 + \gamma_L^2}.$$

def fG(nu, nu0, alphaD):
    """以 nu0 为中心，半高半宽为 alphaD 的归一化高斯函数。"""

### 31.5 练习

**P31.1** 在同一坐标轴上绘制上一个示例中模拟的 $^1\text{H}^{35}\text{Cl}$ 光谱，以及使用实验推导的谱线参数（在文件 HITRAN_1H-35Cl_1-0.csv 中提供，可从 https://scipython.com/chem/exia/ 获取）在两个温度（100 K 和 600 K）下产生的光谱。该文件中的相关字段在标题行中标识为 nu（跃迁波数，$\tilde{\nu}_0$，单位 cm$^{-1}$）、sw（谱线强度，$S(T_{\text{ref}})$，单位 cm molec$^{-1}$）和 elower（下能级能量，$E''$，单位 cm$^{-1}$）。谱线强度是针对参考温度 $T_{\text{ref}} = 296$ K 给出的，但可以根据以下公式进行缩放：

$$S(T) = S(T_{\text{ref}}) \frac{q(T)}{q(T_{\text{ref}})} \frac{\exp\left(-\frac{c_2 E''}{T}\right) \left[1 - \exp\left(-\frac{c_2 \tilde{\nu}_0}{T}\right)\right]}{\exp\left(-\frac{c_2 E''}{T_{\text{ref}}}\right) \left[1 - \exp\left(-\frac{c_2 \tilde{\nu}_0}{T_{\text{ref}}}\right)\right]},$$

其中 $c_2 = hc/k_{\text{B}}$ 是第二辐射常数。使用洛伦兹线型，$\gamma_{\text{L}} = 2$ cm$^{-1}$。

## 32 模拟粉末衍射光谱

X射线粉末衍射是一种通过测量X射线辐射被原子平面散射的角度来确定材料晶体结构的方法。当一组间距为 $d$ 的晶面以入射角 $\theta$ 被入射时，当光程差 $2d \sin \theta$ 是波长 $\lambda$ 的整数倍时，散射的X射线发生相长干涉。也就是说，对于满足 $2d \sin \theta = n\lambda$（布拉格定律）的角度 $\theta$，衍射图样中会出现亮斑。使用X射线是因为其波长与原子的晶格间距相当。

单晶衍射是各向异性的：只有一组标记为 $\{hkl\}$ 的晶面能被入射辐射探测到。粉末衍射（也称为多晶衍射）是各向同性的：假设样品由所有可能的晶体取向组成，随机排列在细磨的粉末中。

粉末晶体样品对X射线的 $hkl$ 反射的相对积分强度作为角度 $\theta$ 的函数，可以写为：

$$I(\theta) \propto \frac{p}{V^2} \left[ \frac{1 + \cos^2 2\theta}{\sin^2 \theta \cos \theta} \right] |F_{hkl}|^2 \exp \left( -\frac{2B \sin^2 \theta}{\lambda^2} \right),$$

其中：

- $\theta$ 是X射线波长 $\lambda$ 和 $hkl$ 晶面间距 $d$ 对应的布拉格角；
- $|F_{hkl}|$ 是结构因子的模，如下所述；
- $p$ 是 $hkl$ 反射的多重性因子，也如下所述；
- $V$ 是晶胞体积；
- $B$ 是各向同性温度因子；
- *洛伦兹-偏振因子* $\left[ \frac{1+\cos^2 2\theta}{\sin^2 \theta \cos \theta} \right]$ 考虑了散射强度的进一步角度依赖效应。

各向同性温度因子 $B$ 考虑了原子热运动对散射强度的影响，这超出了本示例的范围：此处，我们将取 $B = 0$。

晶体晶胞的体积可以从晶格参数 $a, b, c, \alpha, \beta$ 和 $\gamma$ 计算得出：

$$V = abc\sqrt{1 - \cos^2 \alpha - \cos^2 \beta - \cos^2 \gamma + 2 \cos \alpha \cos \beta \cos \gamma}.$$

编写一个函数来计算晶胞体积是直接的：

```python
def calc_V(a, b, c, alpha, beta, gamma):
    """Calculate and return the unit cell volume.

    a, b, c are the cell edge dimensions
    alpha, beta, gamma are the cell angles in radians.

    """

    ca, cb, cg = np.cos(alpha), np.cos(beta), np.cos(gamma)
    return a*b*c * np.sqrt(1 - ca**2 - cb**2 - cg**2 + 2*ca*cb*cg)
```

*结构因子* $F_{hkl}$ 将衍射束的振幅和相位与晶面的 $(hkl)$ 指数联系起来，计算如下：

$$F_{hkl} = \sum_{j=1}^{N} f_j \exp[-2\pi i(hx_j + ky_j + lz_j)]$$

其中 $N$ 是晶胞中的原子数，$(x_j, y_j, z_j)$ 是原子 $j$ 的位置，$f_j$ 是原子 $j$ 的*原子形式因子*（取决于原子类型和散射矢量 $q$ 的大小）。

原子形式因子由经验公式描述：

$$f_j(q) = \sum_{k=1}^{4} a_k \exp\left[-b_k \left(\frac{q}{4\pi}\right)^2\right] + c,$$

其中 $a_k$、$b_k$ 和 $c$ 是系数，列在逗号分隔的文件 form-factors.csv 中，可从 https://scipython.com/chem/cat/ 获取，适用于 211 种原子和离子，散射矢量 $q$ 的大小单位为 nm$^{-1}$。

*散射矢量* $\mathbf{q}$ 的大小为：

$$q = \frac{4\pi \sin \theta}{\lambda} = \frac{2\pi}{d}$$

其中晶面间距（*d-间距*）由下式给出：

$$\frac{1}{d^2} = \frac{1}{V^2}(S_{11}h^2 + S_{22}k^2 + S_{33}l^2 + 2S_{12}hk + 2S_{23}kl + 2S_{13}hl).$$

在此方程中，

$$S_{11} = b^2 c^2 \sin^2 \alpha, \quad (32.1)$$
$$S_{22} = a^2 c^2 \sin^2 \beta, \quad (32.2)$$
$$S_{33} = a^2 b^2 \sin^2 \gamma, \quad (32.3)$$
$$S_{12} = abc^2 (\cos \alpha \cos \beta - \cos \gamma), \quad (32.4)$$
$$S_{23} = a^2 bc (\cos \beta \cos \gamma - \cos \alpha), \quad (32.5)$$
$$S_{13} = ab^2 c (\cos \gamma \cos \alpha - \cos \beta) \quad (32.6)$$

首先，我们需要为给定的反射计算 $q$：

```python
def calc_q(h, k, l):
    """Calculate and return the magnitude of the scattering vector, q.

    |q| is calculated for the reflection indexed at (h,k,l).
    The cell parameters: a, b, c, alpha, beta, gamma are to be
    resolved in the containing scope.

    """

    S11 = (b * c * np.sin(alpha))**2
    S22 = (a * c * np.sin(beta))**2
    S33 = (a * b * np.sin(gamma))**2
    ca, cb, cg = np.cos(alpha), np.cos(beta), np.cos(gamma)
    S12 = a * b * c**2 * (ca*cb - cg)
    S23 = a**2 * b * c * (cb*cg - ca)
    S13 = a * b**2 * c * (cg*ca - cb)
    V = calc_V(a, b, c, alpha, beta, gamma)
    d = V / np.sqrt(S11 * h**2 + S22 * k**2 + S33 * l**2 + 
                    2 * (S12*h*k + S23*k*l + S13*h*l))
    q = 2 * np.pi / d
    return q
```

为了完成结构因子的计算，我们需要从提供的 CSV 文件中读取形式因子。我们可以使用 pandas 来完成此操作，并提取对应于离子 Na$^+$ 和 Cl$^-$ 的相关行。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

ff_coeffs = pd.read_csv('form-factors.csv', index_col=0)
# Strip stray spaces from the column names.
ff_coeffs.columns = ff_coeffs.columns.str.strip()

# For example the form factor coefficients for Na+ and Cl-:
ff_coeffs.loc[['Na+', 'Cl-']]
```

## 32 模拟粉末衍射谱图

| 原子 | a1 | b1 | a2 | ... | c |
|---|---|---|---|---|---|
| Na+ | 3.2565 | 2.6671 | 3.9362 | ... | 0.404 |
| Cl- | 18.2915 | 0.0066 | 7.2084 | ... | -16.378 |

原子散射因子可由这些系数轻松计算得出：

```python
def calc_f(atom, q):
    qfac = (q / 4 / np.pi)**2
    coeffs = ff_coeffs.loc[atom]
    f = 0
    for j in range(1,5):
        aj, bj = coeffs[f'a{j}'], coeffs[f'b{j}']
        f += aj * np.exp(-bj * qfac)
    f += coeffs['c']
    return f
```

要计算结构因子，我们需要知道晶体单胞中原子的位置。对于本例中的NaCl，我们将使用以下字典，它对应于离子位置（以晶格尺寸 $a, b, c$ 的分数坐标给出）：

$\text{Na}^+ : (0, 0, 0), (\frac{1}{2}, \frac{1}{2}, 0), (\frac{1}{2}, 0, \frac{1}{2}), (0, \frac{1}{2}, \frac{1}{2})$
$\text{Cl}^- : (0, \frac{1}{2}, 0), (\frac{1}{2}, 0, 0), (0, 0, \frac{1}{2}), (\frac{1}{2}, \frac{1}{2}, \frac{1}{2})$

```python
atoms = {'Na+': [(0, 0, 0), (0.5, 0.5, 0), (0.5, 0, 0.5), (0, 0.5, 0.5)],
         'Cl-': [(0, 0.5, 0), (0.5, 0, 0), (0, 0, 0.5), (0.5, 0.5, 0.5)]
        }
```

对于像这样的面心立方晶体，结构因子 $F_{hkl}$ 具有简单的形式，但我们仍将显式计算它：

```python
def calc_absF(hkl, atoms, q=None):
    """Return the magnitude of the structure factor for the hkl reflection.

    hkl is a NumPy array of (h, k, l)
    atoms is a list of (atom_symbol, atom_position) tuples where atom_symbol
    identifies the atom or ion and atom_position is its fractional coordinates
    in the unit cell.
    q is the magnitude of the scattering vector for the hkl reflection: if it
    is not provided, it will be calculated.

    """

    if q is None:
        q = calc_q(*hkl)

    F = 0
    for atom, positions in atoms.items():
        f = calc_f(atom, q)
        F += f * np.sum(np.exp(-1j * 2*np.pi * np.sum(hkl * positions, axis=1)))
    return np.abs(F)
```

还有一个更复杂的情况，即在粉末衍射图中，由于所有对称等效反射相关的晶面（因为所有晶体取向出现的概率相等），信号是在单一角度测量的。因此，使用晶面族 {hkl} 并考虑峰强度与*多重性* *p* 成正比会很方便，*p* 等于以这种方式相关的晶面数量。例如，在立方晶体中，{100} 晶面的多重性为 *p* = 6，因为以下所有晶面都是等效的：

(100), (010), (001), (\bar{1}00), (0\bar{1}0), (00\bar{1})

对于立方晶体，

$$p = 3! \frac{2^{3-m}}{n!}$$

其中 *n* 是重复指数的数量，*m* 是零的数量（零指数会降低多重性，因为 $\bar{0} = 0$）。

```python
def calc_p(h, k, l):
    """Return the multiplicity of the hkl reflection in a cubic crystal"""
    # 0!, 1!, 2! and 3!
    nfactorial = {0: 1, 1: 1, 2: 2, 3: 6}
    miller = h, k, ell
    # The number if zeros out of h, k, l.
    m = sum((h==0, k==0, ell==0))
    # The number of repeated indexes (including zeros).
    n = len(miller) - len(set(miller)) + 1

    p = 6 * 2**(3-m) / nfactorial[n]
    return p
```

由于对于立方晶体，只有在 *h*、*k* 和 *l* 具有相同奇偶性的反射处才会出现衍射信号，因此我们只需考虑这种情况。并且由于由这些米勒指数排列产生的反射都属于同一个晶面族，我们不妨将它们标记为 {hkl}，其中 $h \ge k \ge l$。因此，可以检查 $h < 5$ 时的多重性：

```python
hmax = 4
reflections = []
# All values of h = 1, 2, ..., hmax
for h in range(1, hmax+1):
    # All values of k = 1, 3, ..., h or k = 0, 2, 4, ..., h
    for k in range(h%2, h+1, 2):
        # All values of l = 1, 3, ..., h or k = 0, 2, 4, ..., h
        for ell in range(h%2, k+1, 2):
            reflections.append((h, k, ell))
            print(h, k, ell, ':', calc_p(h, k, ell))
reflections = np.array(reflections)
```

```
1 1 1 : 8.0
2 0 0 : 6.0
2 2 0 : 12.0
2 2 2 : 8.0
3 1 1 : 24.0
3 3 1 : 24.0
3 3 3 : 8.0
4 0 0 : 6.0
4 2 0 : 24.0
4 2 2 : 24.0
4 4 0 : 12.0
4 4 2 : 24.0
4 4 4 : 8.0
```

最后，我们可以将所有这些整合到一个函数中，用于计算给定粉末衍射信号的强度：

```python
def calc_I(hkl, B=0, lam=0.154):
    """Return the Bragg angle and integrated intensity of reflection hkl.

    hkl is a NumPy array of (h, k, l)
    B is the Isotropic temperature factor in nm2.
    lam is the X-ray wavelength in nm.

    Returns:
    thetaB: the Bragg angle for the reflection hkl.
    I: the relative integrated intensity of reflection hkl.

    """

    # Magnitude of the scattering vector, nm-1.
    q = calc_q(*hkl)
    # Bragg angle, rad.
    thetaB = np.arcsin(lam * q / 4 / np.pi)
    # Unit cell volume, nm3.
    V = calc_V(a, b, c, alpha, beta, gamma)
    # Magnitude of the structure factor.
    F = calc_absF(hkl, atoms, q)
    # Multiplicity of the {hkl} family of reflections.
    p = calc_p(*hkl)
    # Lorentz-Polarization factor.
    LP = (1 + np.cos(2*thetaB)**2) / np.sin(thetaB)**2 / np.cos(thetaB)
    # Scattered intensity.
    I = p / V**2 * LP * np.exp(-2*B*(q/4/np.pi)**2) * F**2

    return thetaB, I
```

以NaCl为例，其晶格参数为：

```python
# Unit cell dimensions (nm) and angles (rad).
a = b = c = 0.5639
alpha = beta = gamma = np.radians(90)
```

{hkl} 反射的散射强度可以如下计算并归一化：

```python
thetaB, I = np.array([(calc_I(hkl)) for hkl in reflections]).T
I *= 100 / np.nanmax(I)
I
```

```
array([1.07093794e+01, 1.00000000e+02, 2.14035504e+01, 6.79879647e+00,
       4.54358969e-01, 1.49165332e-01, 1.15864871e+00, 1.11356744e+00,
       6.01633088e-01, 6.63315265e-02, 1.02695404e-01, 3.08640114e-01,
       2.77355324e+00])
```

最后，粉末衍射谱图可以用条形图表示（图 32.1）。

```python
angles = np.degrees(2*thetaB)
plt.bar(angles, I)
plt.xlabel(r'$2\theta\;/\mathrm{deg}$')
plt.ylabel(r'Normalized intensity')

# Label the strong reflections.
for x, y, hkl in zip(angles, I, reflections):
    if y > 1:
        label = '{' + '{}{}{}'.format(*hkl) + '}'
        plt.text(x, y, s=label)
```

## 33 休克尔近似

### 33.1 理论

平面不饱和烃分子的共轭 $\pi$ 电子体系的分子轨道能量和波函数可以使用休克尔方法进行近似。在这种方法中，$\pi$ 分子轨道波函数 $\psi_i$ 被表示为对应于原子 $j = 1, 2, \dots, n$ 的 2p 原子轨道 $\phi_j$ 的线性组合：

$$\psi = \sum_{j=1}^n c_j \phi_j$$

系数 $c_j$ 最好地近似真实的分子轨道波函数，是那些根据变分原理使其期望能量最小化的系数。应用此条件会得到 $n$ 个所谓的*久期方程*：

$$\sum_{j=1}^n (H_{jk} - E S_{jk}) c_j = 0,$$

其中 $H_{jk} = \langle \phi_j | \hat{H} | \phi_k \rangle$，重叠积分 $S_{jk} = \langle \phi_j | \phi_k \rangle$。休克尔近似进一步简化这些方程如下：

- 重叠积分设为零：如果 $j \neq k$，则 $S_{jk} = 0$。这是合理的，因为所讨论的 2p 原子轨道垂直于分子平面。由于原子轨道基函数是归一化的，所以 $S_{jj} = 1$；
- 所有库仑积分都设为相同的量，$H_{jj} = \alpha$；
- 共振积分 $H_{jk}$（$j \neq k$）设为：

$$H_{jk} = \begin{cases} \beta & \text{if atom } j \text{ is bonded to atom } k, \\ 0 & \text{otherwise.} \end{cases}$$

因此，在休克尔理论中，$\pi$ 轨道能量和波函数由 $\sigma$ 键合分子骨架的连接性决定，而该骨架被假定为已知。

例如，1,3-丁二烯 $\text{CH}_2 = \text{CH} - \text{CH} = \text{CH}_2$ 的久期方程（矩阵形式）从：

$$\begin{pmatrix} H_{11} - ES_{11} & H_{12} - ES_{12} & H_{13} - ES_{13} & H_{14} - ES_{14} \\ H_{21} - ES_{21} & H_{22} - ES_{22} & H_{23} - ES_{23} & H_{24} - ES_{24} \\ H_{31} - ES_{31} & H_{32} - ES_{32} & H_{33} - ES_{33} & H_{34} - ES_{34} \\ H_{41} - ES_{41} & H_{42} - ES_{42} & H_{43} - ES_{43} & H_{44} - ES_{44} \end{pmatrix} \begin{pmatrix} c_1 \\ c_2 \\ c_3 \\ c_4 \end{pmatrix} = 0$$

简化为：

$$\begin{pmatrix} \alpha - E & \beta & 0 & 0 \\ \beta & \alpha - E & \beta & 0 \\ 0 & \beta & \alpha - E & \beta \\ 0 & 0 & \beta & \alpha - E \end{pmatrix} \begin{pmatrix} c_1 \\ c_2 \\ c_3 \\ c_4 \end{pmatrix} = 0$$

为了有非平凡解，*久期行列式*必须为零，在本例中为：

$$\begin{vmatrix} \alpha - E & \beta & 0 & 0 \\ \beta & \alpha - E & \beta & 0 \\ 0 & \beta & \alpha - E & \beta \\ 0 & 0 & \beta & \alpha - E \end{vmatrix} = 0.$$

然后问题就变成了求解这个关于 $E$ 的方程（即找到它展开后的特征多项式方程的根），然后对于每个 $E$，将其代回久期方程以求解系数 $c_j$。这是本科物理化学课程的基本内容，但只能对相对较小的系统手工完成（尽管通过采用一些对称性匹配的原子轨道线性组合作为基，可能可以降低复杂性）。

然而，由于上述方程只是 $(\mathbf{A} - E\mathbf{I})\mathbf{c} = 0$，能量 $E_i$ 和系数 $c_{ij}$ 可以直接计算为矩阵的特征值和特征向量：

$$\mathbf{A} = \begin{pmatrix} \alpha & \beta & 0 & 0 \\ \beta & \alpha & \beta & 0 \\ 0 & \beta & \alpha & \beta \\ 0 & 0 & \beta & \alpha \end{pmatrix}.$$

此外，如果我们只关心分子轨道能量*相对于* C 2p 原子轨道能量的值，我们可以设 $\alpha = 0$；那么矩阵变为

### 33.2 示例

$$\beta \begin{pmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}.$$

对于任何合理规模的系统，都可以使用 NumPy 的 linalg 模块轻松计算此类矩阵的特征值和特征向量，如下例所示。

#### E33.1

1,3-丁二烯

我们将从分子的一端开始，将原子标记为 $j = 0, 1, 2, 3$。久期方程为

$$\begin{pmatrix} \alpha - E & \beta & 0 & 0 \\ \beta & \alpha - E & \beta & 0 \\ 0 & \beta & \alpha - E & \beta \\ 0 & 0 & \beta & \alpha - E \end{pmatrix} \begin{pmatrix} c_1 \\ c_2 \\ c_3 \\ c_4 \end{pmatrix} = 0.$$

如前所述，求解分子轨道能量 $E_j$（以 $\beta$ 为单位，相对于碳 2p 能量 $\alpha$）和系数 $c_{ij}$，就相当于求解矩阵的特征值和特征向量

$$\begin{pmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}.$$

```python
import numpy as np
import matplotlib.pyplot as plt
```

定义问题的矩阵由分子的连接性决定。它是对称的，所以我们只需要设置一半，例如上三角部分：

```python
M = np.zeros((4, 4))
# C0 与 C1 相连，C1 与 C2 相连，C2 与 C3 相连。
M[0,1] = M[1,2] = M[2,3] = 1
```

```python
# 计算特征值（能量）和特征向量。
# 设置 UPLO='U' 使用矩阵 M 的上三角部分。
E, eigvecs = np.linalg.eigh(M, UPLO='U')
E, eigvecs
```

```
(array([-1.61803399, -0.61803399,  0.61803399,  1.61803399]),
 array([[ 0.37174803, -0.60150096, -0.60150096,  0.37174803],
        [-0.60150096,  0.37174803, -0.37174803,  0.60150096],
        [ 0.60150096,  0.37174803,  0.37174803,  0.60150096],
        [-0.37174803, -0.60150096,  0.60150096,  0.37174803]]))
```

因此，分子轨道能量分别为 $\alpha - 1.618\beta$、$\alpha - 0.618\beta$、$\alpha + 0.618\beta$ 和 $\alpha + 1.618\beta$。定义分子轨道的系数由相应的特征向量（eigvecs 的列）给出。

有四个 2p 电子，在基态下，它们占据能量最低的成键分子轨道，其能量为 $\alpha + 1.618\beta$ 和 $\alpha + 0.618\beta$（回想一下，共振积分 $\beta$ 是负值）。因此，总 $\pi$ 电子能量为：

```python
Epi = 2*E[3] + 2*E[2]
print(Epi)
```

```
4.472135954999579
```

即 $E_{\pi} = 4\alpha + 4.472\beta$。两个孤立的双键能量为 $4\alpha + 4\beta$，因此共振稳定化能为 $0.472\beta$。

可以通过绘制面积与系数大小成比例的圆圈来可视化分子轨道（图 33.1）。

```python
# 原子位置为 (x, y) 坐标，单位为埃。
# Hückel 理论无法告诉我们这些：我们需要从其他地方知道它们。
pos = np.array([[-1.3707, 1.1829], [-0.6771, 0.0376],
                [0.6771, -0.0376], [1.3707, -1.1829], ])
```

Matplotlib 提供了一组函数，用于将形状绘制为 *补丁* 并将其添加到绘图中。这里，我们将使用 plt.Circle 来绘制代表原子轨道的圆圈。

```python
# 按此量缩放 AO 圆圈以防止它们重叠。
scale = 0.8
# 负系数为红色，正系数为蓝色。
colours = {-1: 'tab:red', 1: 'tab:blue'}
fig, axes = plt.subplots(nrows=4, ncols=1, figsize=(2,8))

for i, coeffs in enumerate(eigvecs.T):
    # 分子骨架。
    axes[i].plot(*pos.T, c='k', lw=2)
    for j, coeff in enumerate(coeffs):
        radius = scale * np.sqrt(np.abs(coeffs[j]))
        colour = colours[np.sign(coeffs[j])]
        axes[i].add_patch(plt.Circle(pos[j], radius=radius, fc=colour))
        # 用分子轨道能量标记图表
        axes[i].text(2, 0, r'$\alpha ' + f'{E[i]:+.3f}' + r'\beta$', fontsize=18)
    axes[i].axis('square')
    axes[i].axis('off')
```

$\pi$ 键级也可以从轨道系数计算得出：

$$P_{ik} = \sum_j n_j^{\text{occ}} c_{ij} c_{kj},$$

其中 $n_j^{\text{occ}}$ 是占据标记为 $i$ 的分子轨道的电子数。在这种情况下：

```python
nocc = np.array([0, 0, 2, 2])
P01 = np.abs(np.sum(nocc * eigvecs[:,0] * eigvecs[:,1]))
P12 = np.abs(np.sum(nocc * eigvecs[:,1] * eigvecs[:,2]))
P23 = np.abs(np.sum(nocc * eigvecs[:,2] * eigvecs[:,3]))
print(f'P01 = {P01:.3f}')
print(f'P12 = {P12:.3f}')
print(f'P23 = {P23:.3f}')
```

```
P01 = 0.894
P12 = 0.447
P23 = 0.894
```

![](img/7df614eef1330ce1d9472e5f5f680a70_383_0.png)

图 33.1 由 Hückel 理论估算的 1,3-丁二烯中 $\pi$ 键合的 2p 碳原子的轨道系数。

末端碳-碳键的 $\pi$ 成键特征比中心键更强。

最后，每个原子 $i$ 上的 $\pi$ 电子电荷由下式给出：

$$Q_i = \sum_j n_j^{\text{occ}} |c_{ij}|^2$$

```python
for i in range(4):
    Qi = np.sum(nocc * eigvecs[i,:]**2)
    print(f'Q{i} = {Qi:.1f}')
```

```
Q0 = 1.0
Q1 = 1.0
Q2 = 1.0
Q3 = 1.0
```

即，π 电子均匀分布在 1,3-丁二烯的四个碳原子上。

#### E33.2

苯

苯的六个碳原子沿环依次标记为 j = 0, 1, . . . , 5。描述此结构的久期矩阵为

$$\mathbf{A} = \begin{pmatrix} \alpha - E & \beta & 0 & 0 & 0 & \beta \\ \beta & \alpha - E & \beta & 0 & 0 & 0 \\ 0 & \beta & \alpha - E & \beta & 0 & 0 \\ 0 & 0 & \beta & \alpha - E & \beta & 0 \\ 0 & 0 & 0 & \beta & \alpha - E & \beta \\ \beta & 0 & 0 & 0 & \beta & \alpha - E \end{pmatrix} \Rightarrow \mathbf{M} = \begin{pmatrix} 0 & 1 & 0 & 0 & 0 & 1 \\ 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 0 & 1 \\ 1 & 0 & 0 & 0 & 1 & 0 \end{pmatrix}$$

```python
M = np.zeros((6, 6))
# 我们只需要定义矩阵 M 的上三角部分，因为它是对称的。
M[0,1] = M[1,2] = M[2,3] = M[3,4] = M[4,5] = M[0,5] = 1
```

```python
E, eigvecs = np.linalg.eigh(M, UPLO='U')
E, eigvecs
```

```
(array([-2., -1., -1.,  1.,  1.,  2.]),
 array([[ 4.08248290e-01,  4.89264905e-01, -3.06517840e-01,
         -5.00000000e-01,  2.88675135e-01,  4.08248290e-01],
        [-4.08248290e-01, -5.10084688e-01, -2.70456917e-01,
         -5.00000000e-01, -2.88675135e-01,  4.08248290e-01],
        [ 4.08248290e-01,  2.08197832e-02,  5.76974757e-01,
          4.93432455e-17, -5.77350269e-01,  4.08248290e-01],
        [-4.08248290e-01,  4.89264905e-01, -3.06517840e-01,
          5.00000000e-01, -2.88675135e-01,  4.08248290e-01],
        [ 4.08248290e-01, -5.10084688e-01, -2.70456917e-01,
          5.00000000e-01,  2.88675135e-01,  4.08248290e-01],
        [-4.08248290e-01,  2.08197832e-02,  5.76974757e-01,
         -6.16790569e-18,  5.77350269e-01,  4.08248290e-01]]))
```

```python
colours = {-1: 'tab:red', 1: 'tab:blue'}
# 将原子等间距地排列在一个圆上以形成六边形。
# 第一个点在末尾再次添加，以在绘图中闭合环。
theta = np.radians(np.arange(0, 420, 60))
pos = np.array((np.sin(theta), np.cos(theta)))

def plot_MOs(i, ax, pos, eigvecs):
    # 绘制分子骨架。
    ax.plot(*pos, c='k', lw=2)
    for j, coeff in enumerate(eigvecs[:,i]):
        ax.add_patch(plt.Circle(pos.T[j], radius=coeff,
                                fc=colours[np.sign(coeff)]))
    ax.axis('square')
    ax.axis('off')

# 在 2x3 的坐标轴网格上绘制分子轨道波函数。
fig, axes = plt.subplots(nrows=2, ncols=3)
for i in range(6):
    plot_MOs(i, axes[i // 3, i % 3], pos, eigvecs)
```

![](img/7df614eef1330ce1d9472e5f5f680a70_385_0.png)

#### E33.3

巴克明斯特富勒烯

巴克明斯特富勒烯（C60）是一种著名的稠环笼状分子，形状像足球。它的 $\pi$ 电子分子轨道和能量可以用 Hückel 理论建模，尽管只是近似，因为这个简单理论没有考虑原子的三维几何结构，只考虑了它们的连接性。

为了构建久期矩阵，我们需要知道哪些原子与哪些原子相连。每个碳原子与另外三个碳原子相连，将它们从 1 – 60 编号，它们的连接性总结在下面的字典中。例如，条目 1: [60, 59, 58] 表示编号为 1 的碳原子直接与标记为 60、59 和 58 的原子相连。

为了避免任何印刷和输入错误，邻接字典经过检查，以确保如果指定原子 i 与原子 j 相连，那么原子 j 也与原子 i 相连。

## 33 休克尔近似

```python
# C60的邻接矩阵，修正自Trinajstic等人，Croatica Chemica
# Acta 68 (1), 241 (1995)。
adjacency = {1: [60, 59, 58],  2: [60, 57, 56],  3: [59, 57, 55],  4: [60, 54, 53],
             5: [58, 54, 52],  6: [59, 51, 50],  7: [55, 51, 49],  8: [57, 48, 47],
             9: [56, 48, 46], 10: [54, 45, 44], 11: [53, 45, 43], 12: [52, 42, 41],
            13: [51, 40, 39], 14: [42, 40, 38], 15: [39, 38, 37], 16: [49, 36, 35],
            17: [48, 34, 33], 18: [36, 34, 32], 19: [33, 32, 31], 20: [43, 31, 30],
            21: [44, 29, 28], 22: [38, 27, 26], 23: [32, 27, 25], 24: [29, 26, 25],
            25: [31, 24, 23], 26: [28, 24, 22], 27: [37, 23, 22], 28: [42, 26, 21],
            29: [30, 24, 21], 30: [45, 29, 20], 31: [25, 20, 19], 32: [23, 19, 18],
            33: [46, 19, 17], 34: [35, 18, 17], 35: [47, 34, 16], 36: [37, 18, 16],
            37: [36, 27, 15], 38: [22, 15, 14], 39: [49, 15, 13], 40: [41, 14, 13],
            41: [50, 40, 12], 42: [28, 14, 12], 43: [46, 20, 11], 44: [52, 21, 10],
            45: [30, 11, 10], 46: [43, 33,  9], 47: [55, 35,  8], 48: [17,  9,  8],
            49: [39, 16,  7], 50: [58, 41,  6], 51: [13,  7,  6], 52: [44, 12,  5],
            53: [56, 11,  4], 54: [10,  5,  4], 55: [47,  7,  3], 56: [53,  9,  2],
            57: [ 8,  3,  2], 58: [50,  5,  1], 59: [ 6,  3,  1], 60: [ 4,  2,  1]}

# 检查邻接矩阵的完整性。
for i, js in adjacency.items():
    for j in js:
        if i not in adjacency[j]:
            print(f'Error at atom {i}')
```

矩阵本身很容易从这个邻接字典构建，但有一个小问题：我们必须将原子标签减去一，因为NumPy数组的索引从零开始：

```python
M = np.zeros((60, 60))
for i, js in adjacency.items():
    for j in js:
        M[i-1, j-1] = 1
```

与之前一样，能量和分子轨道系数由该矩阵的特征值和特征向量给出。

```python
E, eigvecs = np.linalg.eigh(M)
```

能量存在相当多的简并度，因此将特征值收集到一个字典`level_degeneracies`中，并计算每个值的出现次数：

```python
this_E = 0
level_degeneracies = {}
# 反向迭代，因为最低能量在最后。
for Elevel in E[::-1]:
    if not np.isclose(Elevel, this_E):
        # 一个新的能级 => 字典中的一个新条目。
        this_E = Elevel
        level_degeneracies[this_E] = 1
    else:
        # 另一个与之前能量相同的状态。
        level_degeneracies[this_E] += 1

# 总结能级及其简并度。
print('E / |beta|  |  g')
print('-'*18)
for Elevel, g in level_degeneracies.items():
    print(f'{-Elevel:>9.3f}  | {g:3d}')
```

```
E / |beta|  |  g
------------------
   -3.000  |  1
   -2.757  |  3
   -2.303  |  5
   -1.820  |  3
   -1.562  |  4
   -1.000  |  9
   -0.618  |  5
    0.139  |  3
    0.382  |  3
    1.303  |  5
    1.438  |  3
    1.618  |  5
    2.000  |  4
    2.562  |  4
    2.618  |  3
```

我们可以使用Matplotlib绘制一个简单的能级图，如下所示。每个状态将是一条水平线，其y坐标等于其能量。每个能级有g个状态；这些状态将被绘制为线，其中心位于x坐标−(g − 1), −(g − 3), . . . , g − 3, g − 1，并且最低的30个能级用成对的红色线标注，表示其电子占据情况。

```python
fig, ax = plt.subplots(figsize=(6,8))
nelec = 60
for Elevel, g in level_degeneracies.items():
    for x in range(-(g-1), g, 2):
        # 为此状态绘制一条线。
        ax.plot([x-0.75, x+0.75], [-Elevel, -Elevel], c='k', lw=2)
        if nelec:
            # 如果我们还有电子要添加到图中，就在这里做。
            ax.plot([x-0.15, x-0.15], [-Elevel-0.08, -Elevel+0.08], c='r', lw=1)
            ax.plot([x+0.15, x+0.15], [-Elevel-0.08, -Elevel+0.08], c='r', lw=1)
            nelec -= 2

ax.set_xticks([])
ax.set_ylabel(r'Energy /$|\beta|$')
plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_388_0.png)

### 33.3 练习

**P33.1** 在休克尔近似下，计算萘的π电子分子轨道波函数和能量，并确定键级和原子电荷。结构和建议的碳原子标记如图33.2所示。

![](img/7df614eef1330ce1d9472e5f5f680a70_388_1.png)

图33.2 萘（C10H8）的结构和碳原子标记。

**P33.2** 杂共轭系统也可以用休克尔近似来研究，但需要修改α和β的值。假设C的α = 0，N的α = 0.5，C – C键的|β| = 1，C – N键的|β| = 0.8，预测吡啶分子（图33.3）的分子轨道能量和波函数。

![](img/7df614eef1330ce1d9472e5f5f680a70_389_0.png)

图33.3 吡啶（C5H5N）的结构和碳原子标记。

## 34 非线性拟合与约束优化

第19章和第20章描述了线性最小二乘拟合，用于待拟合的模型函数是其参数的线性函数的情况（例如，在将系数拟合到二次函数$f(x; a, b, c) = ax^2 + bx + c$时）。通常，这个问题是定义良好的，可以通过求解所谓的正规方程（找到残差平方和的最小值）来使用线性代数获得唯一解。

然而，如果模型函数对其参数是*非线性*的，则必须采取不同的方法，并且通常拟合过程更为复杂：通常需要参数的初始猜测，并且残差函数（它可能不是参数的凹函数）通常有多个最小值，因此无法保证迭代优化算法会收敛到全局最小值（如果它能收敛的话）。

`scipy.optimize`包中有两个重要的例程用于执行非线性最小二乘拟合：`least_squares`和`curve_fit`。

### 34.1 scipy.optimize.least_squares

在其最基本的用法中，`least_squares`接受一个函数`fun`、其最佳拟合参数的初始猜测`x0`以及函数所需的任何额外参数`args`：

```python
scipy.optimize.least_squares(fun, x0, args=())
```

`fun`*应返回*待建模数据与拟合函数输出之间的残差；然后算法将尝试最小化残差相对于参数的值。例如，如果要拟合的函数是：

$$f(x; N, c, \Gamma) = \frac{N}{(x - c)^2 + \Gamma^2}$$

函数`fun`的定义可能是：

```python
def fun(X, x, y):
    N, c, Gamma = X
    return N / ((x-c)**2 + Gamma**2) - y
```

待拟合的参数保存在对象`X`中，并为方便起见解包为单独的变量名。然后`fun`返回我们的函数在点`x`处的计算值与测量值`y`之间的残差。这些可以如下传递给`least_squares`：

```python
X0 = (9, 5, 1.5)                    # 参数的初始猜测
ret = least_squares(fun, X0, args=(x, y))
```

返回的对象`ret`包含有关优化算法运行情况的信息，包括一个布尔标志`ret.success`，指示它是否认为成功，以及`ret.x`，即优化后的参数：

```python
if ret.success:
    N, c, Gamma = ret.x
else:
    print(f'Failure in least_squares: ret = {ret}')
```

可以向`least_squares`传递一个额外的参数`bounds`，以将参数约束在某个值范围内。例如，如果一个参数要求是非负的，其边界可以设置为元组`(0, np.inf)`。`bounds`接收一个这样的元组序列，每个参数一个：参见示例E34.2。

### 34.2 scipy.optimize.curve_fit

`curve_fit`例程提供了一个更简单的接口，用于直接将函数拟合到某些数据。其基本调用签名为：

```python
curve_fit(f, xdata, ydata, p0=None)
```

其中`f`是要拟合的模型函数，要拟合的观测值是（`xdata`, `ydata`），`p0`是拟合参数的初始猜测（如果未提供`p0`，则每个参数都设置为1）。函数`f`将自变量（`x`）作为其第一个参数，将待拟合的参数作为其余参数。

调用时，`curve_fit`返回最佳拟合参数`popt`和估计的协方差矩阵`pcov`。该矩阵的对角线值是参数拟合标准差的平方，如示例E34.3所示。

### 34.3 带约束的scipy.optimize.minimize

第22章中使用的优化算法允许目标函数要最小化的参数取任何实数值。在应用于科学问题时，物理情境通常会对函数模型的参数施加约束。约束参数也有助于避免无意义或平凡的解（例如所有参数均为零）。约束条件允许在最小化算法 'COBYLA' 和 'SLSQP' 中使用；对于这些方法，每个约束条件以列表中的字典形式提供；每个字典应至少定义两个键：'type' 定义约束类型（'eq' 和 'ineq' 分别表示等式约束和不等式约束），以及 'fun'，这是一个接受参数并返回值的函数，对于等式约束，该值在满足时为零，对于不等式约束则为非负数。

例如，要确定一个边长为 $a$、$b$ 和 $c$ 的长方体的最小表面积 $S$，使其总体积为 $V_0 = 300 \text{ cm}^3$：

```python
from scipy.optimize import minimize

def get_S(P):
    """Return the total surface area of the box."""
    a, b, c = P
    return 2 * (a*b + b*c + a*c)

def get_V(P):
    """Return the total volume of the box."""
    a, b, c = P
    return a * b * c

# The fixed, target volume.
V0 = 300
# Initial guesses for the parameters
a0 = b0 = c0 = 1
constraints = [
    {'type': 'eq', 'fun': (lambda P: get_V(P) - V0)}
]
minimize(get_S, (a0, b0, c0), method="SLSQP", constraints=constraints)
```

这里，体积约束被表示为一个匿名函数，当给定参数集 $P = (a, b, c)$ 计算出的体积等于目标体积 $V_0$ 时，该函数返回 0：

```python
lambda P: get_V(P) - V0
```

输出结果为：

```
fun: 268.88428473172553
jac: array([26.77735138, 26.77737427, 26.77722549])
message: 'Optimization terminated successfully'
nfev: 41
nit: 10
njev: 10
status: 0
success: True
x: array([6.69431263, 6.69430066, 6.69437521])
```

也就是说，一个边长为 $a = b = c = 6.69$ cm 的立方体使 $S$ 最小化。

要添加一个不等式约束，假设我们想确保 $ab \geq 50$ cm$^2$。这可以表示为另一个匿名函数，返回 P[0]*P[1] 与 50 的差值：拟合将被约束以保持该量非负。

```python
constraints = [
    {'type': 'eq', 'fun': (lambda P: get_V(P) - V0)},
    {'type': 'ineq', 'fun': (lambda P: P[0]*P[1] - 50)}
]
minimize(get_S, (x0, y0, z0), constraints=constraints)
```

产生：

```
fun: 269.7056274847193
jac: array([26.14213562, 26.14213562, 28.28427124])
message: 'Optimization terminated successfully'
nfev: 21
nit: 5
njev: 5
status: 0
success: True
x: array([7.07106781, 7.07106781, 6.        ])
```

边长 $a$ 和 $b$ 增加到 7.07 cm 以满足这个附加条件，而 $c = 6$ cm 则减小以满足所需的体积约束。

下面的示例 E34.1 和第 37.4 节使用约束最小化来解决与化学相关的问题。

### 34.4 示例

#### E34.1

示例 E31.2 演示了如何根据反应物和产物的热力学数据计算反应的平衡常数。对于单个过程，只需计算反应的标准吉布斯自由能变化 $\Delta_r G^\ominus$，即可通过表达式 $\Delta_r G^\ominus = -RT \ln K$ 获得平衡常数 $K$。

该方程的推导通常在本科化学课程中引入（使用了许多符号技巧），作为反应混合物在平衡时达到其吉布斯自由能最小值的结果。

考虑一般反应：

$|\nu_A| [A] + |\nu_B| [B] + \cdots \rightarrow \nu_P [P] + \nu_Q [Q] + \cdots$

其中化学计量数 $\nu_{\mathrm{A}}$、$\nu_{\mathrm{B}}$ 等约定为反应物为负，产物为正。如果反应进行一个无穷小量 $\mathrm{d}\xi$（在恒定温度和压力下），使得各种物质的量变化为 $\mathrm{d}n_{\mathrm{J}} = \nu_{\mathrm{J}}\,\mathrm{d}\xi$，则总吉布斯自由能变化为

$$\mathrm{d}G = \sum_{\mathrm{J}} \mu_{\mathrm{J}}\mathrm{d}n_{\mathrm{J}} = \sum_{\mathrm{J}} \mu_{\mathrm{J}}\nu_{\mathrm{J}}\,\mathrm{d}\xi \quad \Rightarrow \quad \left(\frac{\partial G}{\partial \xi}\right)_{p,T} = \sum_{\mathrm{J}} \nu_{\mathrm{J}}\mu_{\mathrm{J}},$$

其中 $\mu_{\mathrm{J}}$ 是物质 J 的化学势，它根据其活度 $a_{\mathrm{J}}$ 随组成变化：

$$\mu_{\mathrm{J}} = \mu_{\mathrm{J}}^{\ominus} + RT \ln a_{\mathrm{J}}.$$

因此，在 $G$ 的最小值处，

$$\left(\frac{\partial G}{\partial \xi}\right)_{p,T} = \sum_{\mathrm{J}} \nu_{\mathrm{J}}\mu_{\mathrm{J}} = 0 \quad \Rightarrow \quad \sum_{\mathrm{J}} \nu_{\mathrm{J}}\mu_{\mathrm{J}}^{\ominus} + RT \sum_{\mathrm{J}} \ln \nu_{\mathrm{J}}a_{\mathrm{J}} = 0.$$

根据化学势的定义和对数的性质，可以得出：

$$\Delta_{\mathrm{r}}G^{\ominus} + RT \ln \prod_{\mathrm{J}} a_{\mathrm{J}}^{\nu_{\mathrm{J}}} = \Delta_{\mathrm{r}}G^{\ominus} + RT \ln K = 0$$

因此 $\Delta_{\mathrm{r}}G^{\ominus} = -RT \ln K$。

另一种视角是通过直接最小化反应的吉布斯自由能来获得，该自由能可以针对任意组成进行计算。我们回到水煤气变换反应，

$$\mathrm{CO(g)} + \mathrm{H_2O(g)} \longrightarrow \mathrm{H_2(g)} + \mathrm{CO_2(g)}$$

其在 850 K 时的平衡常数 $K = 3.05$ 在示例 E31.2 中已计算。

平衡条件可以被认为是使系统总吉布斯自由能 $nG$ 最小的组成（反应物和产物的摩尔量：$n_{\mathrm{CO}}$、$n_{\mathrm{H_2O}}$、$n_{\mathrm{H_2}}$、$n_{\mathrm{CO_2}}$）：

$$nG = \sum_{\mathrm{J}} n_{\mathrm{J}}G_{\mathrm{J}}^{\ominus} + RT \sum_{\mathrm{J}} n_{\mathrm{J}} \ln a_{\mathrm{J}}$$
$$= \sum_{\mathrm{J}} n_{\mathrm{J}}\Delta_{\mathrm{f}}G_{\mathrm{J}}^{\ominus} + RT \sum_{\mathrm{J}} n_{\mathrm{J}} \ln \left(x_{\mathrm{J}}\frac{p_{\text{tot}}}{p^{\ominus}}\right),$$

其中 $x_{\mathrm{J}}$ 是组分 J 的摩尔分数，在最后一行中我们假设反应物为理想气体，并且组分化合物的标准吉布斯自由能是相对于其标准状态下的元素测量的，因此 $G_{\mathrm{J}}^{\ominus} = \Delta_{\mathrm{f}}G_{\mathrm{J}}^{\ominus}$。

### 34.4 示例

因此，确定平衡组成的数值方法涉及最小化这个关于 $n_{\text{CO}}$、$n_{\text{H}_2\text{O}}$、$n_{\text{H}_2}$、$n_{\text{CO_2}}$ 的 $nG$ 表达式，*受约束于*碳、氧和氢原子的总数守恒（并且任何物质的量都不能为负）。

下面的代码实现了这一点，旨在重现示例 E31.2 的结果。生成吉布斯自由能取自该示例。

```python
import numpy as np
import pandas as pd
from scipy.constants import R

# Standard pressure, Pa
pstd = 1.e5

# Standard Gibbs free energy of formation of the reaction species at 850 K.
DfGo = {
 'CO': -288.59,
 'H2O': -414.14,
 'H2': -120.96,
 'CO2': -589.65
}
```

假设初始组成为 $n_{\text{init}} = n_{\text{CO}} = n_{\text{H}_2\text{O}} = 1$，$n_{\text{H}_2} = n_{\text{CO}_2} = 0$，总压为 1 atm = 101,325 Pa，温度 $T = 850$ K。

```python
ninit = 1
# Temperature (K) and total pressure (Pa)
T, ptot = 850, 101325
species = ('CO', 'H2O', 'H2', 'CO2')
def nG(narr):
    ntot = sum(narr)
    ret = 0
    for i, n in enumerate(narr):
        formula = species[i]
        x = n / ntot
        ret += n * (DfGo[formula] * 1000 + R * T * np.log(x * ptot/pstd))
    return ret
```

```python
from scipy.optimize import minimize

# n[0]   n[1]    n[2]    n[3]
# CO   + H2O  -> H2    + CO2
# We start with this number of moles of carbon, oxygen and hydrogen atoms
# and must keep them constant:
nC = ninit
nO = 2*ninit
nH = 2*ninit

# The constraints for the fit: conserve the number of moles of each
# atom and ensure that the amount of each compound is positive.
cons = [{'type': 'eq',  'fun': lambda n: n[0] + n[1] + 2*n[3] - nO}, # O atoms
        {'type': 'eq',  'fun': lambda n: n[0] + n[3] - nC},         # C atoms
```

#### E34.2

##### 拟合 STO-NG 基组

在计算化学中，*斯莱特型轨道*（STOs）是用于在原子轨道线性组合（LCAO）分子轨道方法中表示原子轨道的函数，该方法用于近似分子的波函数。归一化的 STO 族定义为

$$\phi_n^S(r, \zeta) = (2\zeta)^n \sqrt{\frac{2\zeta}{(2n)!}} r^{n-1} e^{-\zeta r}, \quad n = 1, 2, 3, \ldots,$$

其中 $\zeta$ 是一个与电子所受有效核电荷相关的常数参数。此处的量以哈特里原子单位表示，因此距离以玻尔半径 $a_0 = 5.292 \times 10^{-11}$ m 为单位。

STO 捕获了类氢原子轨道波函数的一些特征（例如，当 $r \to \infty$ 时呈指数衰减，尽管它们没有径向节点）。

不幸的是，从计算的角度来看，它们并不十分方便：LCAO 方法中使用的积分计算成本很高，因此在计算化学的早期历史中，使用高斯型轨道（GTOs）变得普遍。最简单的 s 型 GTO 是

$$\phi_1^G(r, \alpha) = \left(\frac{2\alpha}{\pi}\right)^{\frac{3}{4}} e^{-\alpha r^2}.$$

GTOs 具有一个很好的性质：两个位于不同位置的 GTO 的乘积等于位于它们之间连线上的 GTO 之和。然而，正如我们将看到的，简单地用单个“最接近”的 GTO 替换 STO 并不能为构建分子轨道提供一个非常好的基函数，因此有必要使用高斯基组，其中每个基函数由上述形式的“原始” GTO 的线性组合形成。这就是 STO-NG 基组，其中 $N$ 表示线性组合中原始 GTO 的数量：

$$\psi^{NG} = \sum_{k=1}^N c_k \phi_1^G(r, \alpha_k)$$

$\psi^{NG}$ 被称为*收缩*高斯函数。在本例中，我们将确定 STO-1G、STO-2G 和 STO-3G 基组表示 1s 轨道的最佳参数 $c_k$ 和 $\alpha_k$。

```python
import numpy as np
from scipy.optimize import least_squares, minimize
from scipy.integrate import quad
import matplotlib.pyplot as plt
```

```python
def STO1(r, zeta=1):
    """The normalized 1s Slater-type orbital."""
    return np.sqrt(zeta**3 / np.pi) * np.exp(-zeta * r)

def pGTO(r, alpha):
    """
    The normalized primitive Gaussian-type orbital with exponent parameter alpha.
    """
    return (2 * alpha / np.pi)**0.75 * np.exp(-alpha * r**2)
```

从最简单的情况开始，对于 STO-1G 函数，我们只是试图找到参数 $\alpha$，使得函数 $\phi_1^G(r, \alpha)$ 最接近 $\phi_1^S(r, 1)$。在此上下文中定义“最接近”有不同的方式，但一个流行的选择是选择与目标 STO 函数重叠最大的 GTO：

$$I_1 = \int_0^\infty \phi_1^G(r, \alpha) \phi_1^S(r, 1) 4\pi r^2 dr.$$

体积元 $4\pi r^2 dr$ 由轨道的球对称性决定。

```python
def overlap1(prms):
    """Return the negative of the overlap integral between pGTO and STO1."""

    # In this case, there is only one parameter.
    alpha = prms[0]

    # The function to integrate: the product of pGTO and STO1. The volume
    # element in spherical polars is 4.pi.r^2, but there's no need to include
    # the 4.pi factor if we just want to find the maximum overlap.
    f = lambda r: pGTO(r, alpha) * STO1(r) * r**2
    res = quad(f, 0, np.inf)
    return -res[0]
```

为了最大化 $I_1$，我们可以最小化其负值。使用 SciPy 的 minimize 函数，初始猜测为 $\alpha = 0.1$，应该会相当快地收敛：

```python
minimize(overlap1, [0.1])
```

```
fun: -0.07785894757934787
hess_inv: array([[3.84982329]])
jac: array([7.63777643e-06])
message: 'Optimization terminated successfully.'
nfev: 8
nit: 3
njac: 4
status: 0
success: True
x: array([0.27097914])
```

即，确定的最佳值为 $\alpha = 0.2710\ a_0^{-2}$。这些近似波函数的比较可以在如下图中进行：

```python
alpha_11 = 0.27097914
def plot_STO1_GTO1G():
    r = np.linspace(0, 5, 1000)
    plt.plot(r, STO1(r), label=r'STO: $\phi_1^{\mathrm{S}}(r, 1)$')
    plt.plot(r, pGTO(r, 0.27097914),
             label=r'STO-1G: $\phi^{\mathrm{G}}_n(r, \alpha)$')
    plt.xlabel(r'$r\,/a_0$')
    plt.ylabel(r'$\phi_1(r)\,/a_0^{-3/2}$')
    plt.legend()

plot_STO1_GTO1G()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_399_0.png)

显然，单个高斯函数不能很好地近似 1s 斯莱特型轨道，因此需要原始 GTOs（pGTOs）的线性展开：

$$\psi^{NG} = \sum_{k=1}^{N} c_k \phi_1^{\mathrm{G}}(r, \alpha_k).$$

我们将寻求展开系数 $c_k$ 和指数系数 $\alpha_k$，以最大化 $\psi^{NG}$ 与 $\phi_1^{\mathrm{S}}(r, 1)$ 的重叠。

```python
def GTO(r, prms):
    """
    Return the Gaussian-type orbital psi_NG as a linear expansion
    of primitive Gaussians. The coefficients are packed into prms as
    [c1, alpha1, c2, alpha2, ..., cN, alphaN].
    """
    N = len(prms) // 2
    psi = 0
    for k in range(N):
        c_k, alpha_k = prms[2*k:2*k+2]
        psi += c_k * pGTO(r, alpha_k)
    return psi
```

有一个小复杂之处：由于 $\psi^{NG}$ 必须归一化，我们只能拟合 $N - 1$ 个 $c_k$ 系数，剩下的一个由归一化要求固定：

$$\langle \psi^{NG} | \psi^{NG} \rangle = \int_0^\infty |\psi^{NG}|^2 4\pi r^2 dr = 1.$$

我们将拟合参数 $c_2, c_3, \dots, c_N$，而 $c_1$ 由上述条件固定。因此，有一个方法来确定使 $\psi^{NG}$ 归一化的 $c_1$ 值将很有帮助。这是一个非线性拟合问题：

```python
def get_c1(red_prms):
    """
    Determine the value of c1 that normalizes the STO-NG function described
    by the coefficients red_prms = [alpha1, c2, alpha2, ..., cN, alphaN].

    """

    def resid(c1):
        """Return the difference between <Psi_NG|Psi_NG> and unity."""
        prms = np.concatenate((c1, red_prms))
        I = quad(lambda r: GTO(r, prms)**2 * r**2, 0, np.inf)[0] * 4 * np.pi
        return I - 1

    c1guess = 0.1
    fit = least_squares(resid, [c1guess])
    return fit.x[0]
```

使用这种方法，我们必须修改计算我们的 STO-NG 波函数与 $\phi_1^S(r, 1)$ 之间重叠积分的函数。此函数接收要拟合的参数，推导出剩余的系数 $c_1$，然后返回重叠积分的负值。

```python
def overlap(fit_prms):
    c1 = get_c1(fit_prms)
    prms = np.concatenate(([c1], fit_prms))
    f = lambda r: GTO(r, prms) * STO1(r) * r**2
    res = quad(f, 0, np.inf)
    return -res[0]
```

### 34.4 示例

$$\psi^{2G} = 0.6790\phi_1^G(r, 0.1516) + 0.4301\phi_1^G(r, 0.8520)$$

类似地，对于 STO-3NG 函数：

$$\psi^{3G} = 0.4454\phi_1^G(r, 0.1100) + 0.5349\phi_1^G(r, 0.4067) + 0.1540\phi_1^G(r, 2.2338)$$

拟合的改进可以通过绘制这些 STO-1G、STO-2G 和 STO-3G 轨道与目标波函数 $\phi_1^S(r, 1)$ 的比较图来观察：

```python
def plot_STO_comparison():
    r = np.linspace(0, 5, 1000)
    plt.plot(r, STO1(r), label=r'$\phi_1^{\mathrm{S}}(r, 1)$')

    plt.plot(r, pGTO(r, 0.27097914), label='STO-1G')
    plt.plot(r, GTO(r, prms2), label='STO-2G')
    plt.plot(r, GTO(r, prms3), label='STO-3G')

    plt.xlabel(r'$r\,/a_0$')
    plt.ylabel(r'$\psi(r)\,/a_0^{-3/2}$')
    plt.legend()

plot_STO_comparison()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_402_0.png)

从另一个角度审视这些基函数，可以通过比较它们表示氢原子的好坏来实现，因为它们所近似的 STO 正是单电子原子薛定谔方程的精确解：

$$\hat{H}\phi_1^S(r, 1) = \left(\frac{1}{2}\nabla^2 - \frac{1}{r}\right)\phi_1^S(r, 1) = E\phi_1^S(r, 1),$$

其本征值为 $E = -\frac{1}{2}$。

我们将计算 $\langle E \rangle = \langle \psi^{NG} | \hat{H} | \psi^{NG} \rangle$，即函数 $\psi^{NG}$ 的能量本征值的期望值。

$$\langle \psi^{NG} | \hat{H} | \psi^{NG} \rangle = \int_0^\infty \psi^{NG} \sum_{k=1}^N c_k \left( \hat{H} \phi_1^G(r, \alpha_k) \right) 4\pi r^2 dr.$$

对于 1s 轨道，我们只需考虑哈密顿量的径向部分，并且可以很容易地证明，对于原始高斯函数 $\phi_1^G = \phi_1^G(r; \alpha_k)$：

$$\hat{H}\phi_1^G = \left(-\frac{1}{2}\nabla^2 - \frac{1}{r}\right)\phi_1^G = 3\alpha_k\phi_1^G - 2\alpha_k^2 r^2 \phi_1^G - \frac{\phi_1^G}{r}.$$

```python
def func(r, prms):
    """
    返回由 prms = [c1, alpha1, c2, alpha2, ..., cN, alphaN] 定义的 STO-NG 函数
    能量期望值 <phi_NG | H | phi_NG> 的被积函数，作为电子-原子核距离 r 的函数。
    """

    phi_NG = GTO(r, prms)
    N = len(prms) // 2
    rhs = 0
    for k in range(N):
        ck, alphak = prms[2*k:2*k+2]
        rhs += ck * (3 * alphak - 2 * (alphak * r)**2 - 1/r) * pGTO(r, alphak)
    return phi_NG * rhs * 4 * np.pi * r**2

def get_E(prms):
    E = quad(func, 0, np.inf, args=(prms,))[0]
    return E

Eexact = -0.5
energies = {1: get_E([1, alpha_11]), 2: get_E(prms2), 3: get_E(prms3)}
for N, E in energies.items():
    error = abs((E - Eexact) / Eexact) * 100
    print(f'STO-{N}G: {E:.4f} Eh, error = {error:.2f}%')
```

STO-1G: -0.4242 Eh, error = 15.16%
STO-2G: -0.4812 Eh, error = 3.77%
STO-3G: -0.4949 Eh, error = 1.02%

在此分析中，STO-3G 函数重现 1s 轨道的能量误差约为 1%，在实践中，这被认为是最简单的有用基函数。

#### E34.3

##### 拟合高斯函数

谱线的多普勒展宽是由其相对于吸收或发射光子的速度分布引起的，在没有其他展宽机制（压力展宽、寿命展宽、仪器分辨率效应等）的情况下，会导致高斯线型：

$$f_G(\nu; \nu_0, \alpha_D) = \sqrt{\frac{\ln 2}{\alpha_D^2 \pi}} \exp \left[ -(\ln 2) \frac{(\nu - \nu_0)^2}{\alpha_D^2} \right],$$

其中 $\nu_0$ 是跃迁频率（谱线的中心频率），半高宽为：

$$\alpha_D = \sqrt{\frac{2 k_B T \ln 2}{m c^2}} \nu_0$$

适用于质量为 $m$、温度为 $T$ 的吸收物质。

因此，如果孤立的谱线可以拟合为高斯函数，那么低密度气体的高分辨率光谱就可以用作温度计。反之，在其值被定义固定之前，对已知温度下拍摄的光谱进行此类拟合是测量玻尔兹曼常数 $k_B$ 的方法之一。

文件 NH3-line.csv（可从 https://scipython.com/chem/eghc/ 获取）包含了氨（$^{14}$N$^1$H$_3$）主要同位素体的 $\nu_2$ saQ(6, 3) 振转谱线的高分辨率光谱，该谱线与其他吸收谱线分离良好。我们可以分析此光谱以确定气体的温度。

```python
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt
```

```python
def fG(nu, nu0, alphaD):
    """以 nu0 为中心、半高宽为 alphaD 的归一化高斯函数。"""
    N = np.sqrt(np.log(2) / np.pi) / alphaD
    return N * np.exp(-np.log(2) * ((nu - nu0) / alphaD)**2)
```

```python
# 读入数据文件
nu, spec = np.genfromtxt('NH3-line.csv', delimiter=',', unpack=True, skip_header=1)
```

在这个阶段，绘制实验数据是有意义的，这样我们可以对要拟合的参数值做出有根据的猜测（图 34.1）：

```python
plt.plot(nu, spec, 'x')
plt.xlabel(r'$\nu$\;\mathrm{MHz}$')
plt.ylabel(r'Optical Depth')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_405_0.png)

图 34.1 氨的 $\nu_2$ saQ(6, 3) 振转谱线的实验光谱。

实际要拟合的函数是 $f(\nu) = Af_G(\nu)$，因为光程长度、吸收体密度、谱线强度和线型函数的乘积决定了光程深度。我们将其他因子吸收到参数 $A$ 中：

```python
def f(nu, A, nu0, alphaD):
    return A * fG(nu, nu0, alphaD)
```

存在一些噪声，但我们可以通过检查光谱来获得参数值的良好估计：

```python
# 光谱最大信号。
A_guess = 1.2
# 光谱最大值的频率 (MHz)。
nu0_guess = nu[np.argmax(spec)]
# 谱线半高宽的猜测值 (MHz)。
alphaD_guess = 40
popt, pcov = curve_fit(f, nu, spec, p0=(A_guess, nu0_guess, alphaD_guess))
A, nu0, alphaD = popt
A, nu0, alphaD
```

```
(100.33655618951202, 28953694.49912839, 41.66608989340652)
```

这些参数的 $1\sigma$ 标准差由协方差矩阵对角线元素的平方根给出：

## 34 非线性拟合与约束优化

```python
pstd = np.sqrt(np.diag(pcov))
sigma_A, sigma_nu0, sigma_alphaD = pstd
sigma_A, sigma_nu0, sigma_alphaD
```

```
(0.5656240531671611, 0.23034846010693605, 0.27120953083941735)
```

因此，拟合参数为：

$$A = 100.34(57)$$
$$\nu_0 = 28953694.50(23) \text{ MHz}$$
$$\alpha_D = 41.67(27) \text{ MHz}$$

现在可以从 $\alpha_D$ 的定义中检索温度。

```python
from scipy.constants import c, k as kB, u

# 同位素质量，(14N)(1H)3 的质量，单位 kg。
mH, mN = 1.007825031898 * u, 14.003074004 * u
m = mN + 3*mH

b = m * c**2 / 2 / kB / np.log(2)
T = b * (alphaD / nu0)**2
T
```

```
274.93872647125903
```

如果我们忽略拟合参数之间的相关性，可以通过传播拟合不确定性来计算检索温度的不确定性：

```python
sigma_T = 2 * T * np.sqrt(
    (sigma_alphaD / alphaD)**2 + (sigma_nu0 / nu0)**2)
sigma_T
```

```
3.5792176902931563
```

因此，我们可以报告温度为 $T = 274.9 \pm 3.6 \text{ K}$。
拟合的线型可以与数据一起绘制如下（图 34.2）：

```python
plt.plot(nu, spec, '+', label='Experiment')
plt.plot(nu, f(nu, *popt), label='Fitted line')
plt.xlabel(r'$\nu\;/\mathrm{MHz}$')
plt.ylabel(r'Optical Depth')
plt.legend()
plt.plot()
```

### 34.5 练习

**P34.1** 在示例 E34.2 中，STO-3G 收缩高斯函数

$$\psi^{3G} = \sum_{k=1}^{N=3} c_k \phi_k^G(r, \alpha_k)$$

通过最大化它们之间的重叠积分，被拟合到 1s 斯莱特型轨道 $\phi_1^S(r, 1)$。

(a) 不再以该重叠函数为目标，而是将 $\psi^{3G}$ 直接拟合到一组离散的 STO 函数值 $\phi_1^S(r_i, 1)$，其中 $r_i$ 是在 0 到 $5a_0$ 之间均匀分布的 500 个值：

```python
import numpy as np

def STO1(r, zeta=1):
    """The normalized 1s Slater-type orbital."""
    return np.sqrt(zeta**3 / np.pi) * np.exp(-zeta * r)

r = np.linspace(0, 5, 500)
phi_S = STO1(r)
```

确定拟合函数的能量期望值 $\langle E \rangle = \langle \psi^{3G} | \hat{H} | \psi^{3G} \rangle$ 与精确值 $E = \frac{1}{2} E_h$ 相比的百分比误差。

(b) 现在，改为寻找拟合系数 $c_k$ 和 $\alpha_k$，使 $\langle E \rangle$ 直接最小化。同样，确定 $\langle E \rangle$ 与 $E = \frac{1}{2}E_{\mathrm{h}}$ 相比的百分比误差。

**P34.2** 示例 E34.1 考虑了水煤气变换反应作为 CO(g)、H$_2$O(g)、H$_2$(g) 和 CO$_2$(g) 之间的平衡：

$$\mathrm{CO(g)} + \mathrm{H_2O(g)} \rightleftharpoons \mathrm{H_2(g)} + \mathrm{CO_2(g)}$$

在甲烷存在下，会发生一个额外的过程：

$$\mathrm{CH_4(g)} + \mathrm{H_2O(g)} \rightleftharpoons \mathrm{CO(g)} + 3\mathrm{H_2(g)}$$

使用示例 E31.2 中文件 `thermo-data.csv` 里的 Shomate 方程和系数，确定在 1,000 K 和总压 4 bar 下，初始组成为 1.5 mol H$_2$O 和 2 mol CH$_4$ 的混合物的平衡组成。

## 35 SymPy

SymPy 是一个用于执行计算机代数（也称为符号计算）的免费开源库：也就是说，它能够通过表示符号之间的关系来操作、简化和转换数学公式，而不是通过直接的数值计算。数学表达式以符号形式保留，随后可以对其进行求值或进一步操作。

例如，NumPy 库和 math 模块在计算 $\sin \frac{\pi}{3}$ 时给出一个数值近似：

```python
In [x]: import numpy as np
In [x]: np.sin(np.pi / 3)
Out[x]: 0.8660254037844386
```

这大约是 $\sqrt{3}/2$ 的 16 位小数近似值。相比之下，SymPy 能够报告精确的根式表示：

```python
In [x]: import sympy
In [x]: sympy.sin(sympy.pi / 3)
Out[x]: sqrt(3)/2
```

SymPy 包含的一些功能包括：

- 基本算术，包括非交换运算；表达式的简化、代换、展开；
- 对数、指数、三角函数、双曲函数和各种“特殊”函数（狄拉克 delta 函数、gamma 函数、beta 函数和贝塞尔函数、球谐函数等）；
- 多项式操作；
- 矩阵代数：算术、特征值、行列式和求逆；
- 微积分：微分、积分、极限和泰勒级数；
- 线性方程组的解；
- 经典力学；
- 量子力学，特别是对易子、反对易子和角动量耦合常数；
- 函数绘图。

这里简要介绍了 SymPy 的主要功能；更详细的信息，请参阅 SymPy 网站 [www.sympy.org/en/index.html](http://www.sympy.org/en/index.html) 上的优秀文档和综合教程。SymPy 也可以通过其在线接口 SymPy Live 使用：参见 [https://live.sympy.org/](https://live.sympy.org/)。

本章将假设 SymPy 以别名 sp 导入：

```python
In [x]: import sympy as sp
```

### 35.1 代数与数学函数

#### 35.1.1 符号与表达式

SymPy 使用它称为 Symbol 的对象来构建数学表达式的表示。一个 Symbol 被分配给一个变量名，但也被赋予一个显示名称，在某些界面中可以使用 LaTeX 渲染。可以通过将显示名称传递给 `sp.Symbol` 来创建一个 Symbol；或者通过向 `sp.symbols` 函数提供一个由空格或逗号分隔的名称字符串来定义一个或多个 Symbol：

```python
In [x]: a = sp.Symbol('a')
In [x]: a, b, c, x, y, z = sp.symbols('a, b, c, x, y, z')
In [x]: theta, phi = sp.symbols(r'theta phi')
```

可以通过各种布尔参数（包括 integer、real、complex、nonzero、odd、even、finite、negative、nonnegative、positive、nonpositive）来定义具有某些性质假设的 Symbol。默认情况下，Symbol 被认为是复数且可交换的。例如：

```python
In [x]: x * y == y * x            # By default, Symbols commute
Out[x]: True

In [x]: A, B = sp.symbols('A B', commutative=False)
In [x]: A * B == B * A
Out[x]: False
```

SymPy Symbol 使用通常的 Python 算术运算符 +、-、* 和 / 与彼此以及数字组合成代数表达式：

```python
In [x]: expr1 = a * x**2 + b * x + c
In [x]: expr1
Out[x]: a*x**2 + b*x + c
```

表达式支持指数、对数、三角函数和双曲函数，但必须使用它们的 SymPy 实现：

```python
In [x]: expr2 = sp.cos(sp.pi * x / 3)
In [x]: expr3 = sp.exp(-a * x**2)
```

表达式可以进一步操作以创建新的表达式：

```python
In [x]: ((x+1) / expr2)**2
Out[x]: (x + 1)**2/cos(pi*x/3)**2
```

代换（将数字或表达式代入 Symbol）通过 `subs` 方法实现：

```python
In [x]: expr3.subs(x, z)   # substitute z for x in expr3
Out[x]: exp(-a*z**2)

In [x]: expr2.subs(x, 1)   # set x=1 in expr2: cos(pi / 3)
Out[x]: 1/2
```

原始表达式保持不变（表达式是不可变对象）：要存储结果表达式，必须将其分配给一个新变量。这也意味着，如果最初分配给其 Symbol 的变量被重新分配给其他内容，表达式不会改变：

```python
In [x]: x = sp.symbols("x")
In [x]: expr = x + 5
In [x]: x = 2          # reassign x to an integer
In [x]: expr
Out[x]: x + 5
```

这里，`expr` 仍然引用最初显示名称为 x 的原始 Symbol，即使最初引用该 Symbol 的变量已被重新分配给整数 2。也就是说，变量名 x 和表达式 `expr` 中的 Symbol x 不再有任何关系。

可以通过向 `subs` 传递一系列 (旧, 新) 对来一次执行多个代换：

```python
In [x]: expr1
Out[x]: a*x**2 + b*x + c

In [x]: expr4 = expr1.subs([(a, 1), (b, 0), (c, -1)])
In [x]: expr4
Out[x]: x**2 - 1
```

或者，可以使用字典：

```python
In [x]: expr1.subs({'a': 0, 'b': 2})
Out[x]: c + 2*x
```

在 IPython 会话或终端中，SymPy 默认使用类似 Python 的语法显示表达式：

```python
In [x]: expr = x**2 + 1 / x
In [x]: expr
Out[x]: x**2 + 1/x
```

调用 SymPy 的 `init_printing()` 函数会将输出显示配置为当前环境的最佳可用方式（“漂亮打印”）。例如：

```python
In [x]: sp.init_printing()
In [x]: expr
Out[x]:
 2    1
x  + ─
      x
```

在 Jupyter Notebook 中，SymPy 输出通常看起来好得多，因为它会使用 LaTeX 和 MathJax 来渲染出版质量的方程式。

要*求值*一个 SymPy 表达式以给出数值结果，请按如下方式调用 `evalf`，可选地将有效数字位数作为参数 `n` 传递：

```python
In [x]: expr = sp.pi * x

In [x]: expr
Out[x]: pi*x

In [x]: expr.evalf(subs={x:2})          # return 2.pi to the default 15 s.f.
Out[x]: 6.28318530717959

In [x]: expr.evalf(subs={x:2}, n=50)    # return 2.pi to 50 s.f.
Out[x]: 6.2831853071795864769252867665590057683943387987502
```

#### 35.1.2 简化表达式

SymPy 有许多简化数学表达式的方法。最通用的方法是 `sp.simplify`，它通常做得很好，尽管可能较慢。例如，要确认以下恒等式：

$$\sin^2 x + \cos^2 x = 1$$
$$\sec^2 x - 1 = \tan^2 x$$
$$\frac{x^3 - 3x^2 + x - 3}{x^2 + 1} = x - 3$$

将相应的 SciPy 表达式传递给 `sp.simplify`：

### 35.1 代数与数学函数

```python
In [x]: sp.simplify(sp.cos(x)**2 + sp.sin(x)**2)
Out[x]: 1

In [x]: sp.simplify(sp.sec(x)**2 - 1)
Out[x]: tan(x)**2

In [x]: sp.simplify((x**3 - 3*x**2 + x - 3) / (x**2 + 1))
Out[x]: x - 3
```

也可以对表达式调用 `simplify` 方法：

```python
In [x]: expr = sp.sec(x) ** 2 - 1
In [x]: expr.simplify()
Out[x]: tan(x)**2
```

如果你特别想展开或因式分解一个表达式，可以使用相应的方法：

```python
In [x]: sp.expand((x+1) * (x-2) * (3*x + 1))
Out[x]: 3*x**3 - 2*x**2 - 7*x - 2

In [x]: sp.factor(x**2 + 2*x + 1)
Out[x]: (x + 1)**2

In [x]: sp.factor(6*x**5 - 5*x**4 - 6*x**3 + 3*x**2 + 2*x)
Out[x]: x*(x - 1)**2*(2*x + 1)*(3*x + 2)
```

其他相关的 SymPy 方法还有 `cancel` 和 `collect`，它们通过专门消去有理函数中的公因子和收集表达式中具有相同幂次的项来简化表达式：

```python
In [x]: sp.cancel((9*x**2 + 6*x) / (3 * x**3))
Out[x]: (3*x + 2)/x**2

In [x]: expr = 4*x**2 + x + 1 + 3*x + 5
In [x]: sp.collect(expr, x)
Out[x]: 4*x**2 + 4*x + 6
```

还有一个很好的函数 `apart`，它对有理函数执行部分分式分解，例如：

![](img/7df614eef1330ce1d9472e5f5f680a70_413_0.png)

```python
In [x]: expr = (x**2 - x + 2) / (x * (x+2)**2)
In [x]: sp.apart(expr)
Out[x]: 1/(2*(x + 2)) - 4/(x + 2)**2 + 1/(2*x)
```

402 35 SymPy

表 35.1 SymPy 中的简化方法

| 方法 | 变换 |
| :--- | :--- |
| `powsimp` | $x^a x^b \rightarrow x^{a+b}$ |
| `expand_power_exp` | $x^{a+b} \rightarrow x^a x^b$ |
| `expand_power_base` | $(xy)^a \rightarrow x^a y^a$ |
| `powdenest` | $(x^a)^b \rightarrow x^{ab}$ |
| `expand_log` | $\log(xy) \rightarrow \log x + \log y$; $\log(x^2) \rightarrow 2 \log x$, 等等。 |
| `logcombine` | $\log x + \log y \rightarrow \log(xy)$, 等等。 |

对于简化和展开三角函数及双曲函数，有几个方法可能更快，即 `trigsimp` 和 `expand_trig`：$\cos\left(\theta - \frac{\pi}{2}\right) = \sin\theta$ $\frac{\sin\theta}{1 - \sin^2\theta} = \frac{\sin\theta}{\cos^2\theta}$ $\cos(\theta - \phi) = \sin\theta \sin\phi + \cos\theta \cos\phi$

```python
In [x]: sp.trigsimp(sp.cos(theta - sp.pi/2))
Out[x]: sin(theta)

In [x]: sp.trigsimp(sp.sin(theta) / (1 - sp.sin(theta)**2))
Out[x]: sin(theta)/cos(theta)**2

In [x]: sp.expand_trig(sp.cos(theta - phi))
Out[x]: sin(phi)*sin(theta) + cos(phi)*cos(theta)
```

表 35.1 提供了 SymPy 简化方法的更完整列表。其中一些方法会拒绝简化那些简化后的表达式通常不等于原始表达式的表达式。例如：

```python
In [x]: sp.powsimp(x**a * y**a)
Out[x]: x**a*y**a
```

因为通常 $x^a y^a = (xy)^a$ 并不成立（例如，考虑 $x = y = -1$ 且 $a = \frac{1}{2}$），所以不会执行简化。要强制 SymPy 以可能预期的方式简化此表达式，可以传递参数 `force=True` 或更严格地定义符号假设：

```python
In [x]: sp.powsimp(x**a * y**a, force=True)
Out[x]: (x*y)**a

In [x]: x, y = sp.symbols('x y', nonnegative=True)
In [x]: a = sp.Symbol('a', real=True)
In [x]: sp.powsimp(x**a * y**a)
Out[x]: (x*y)**a
```

#### 35.1.3 表达式相等性

SymPy 表达式只有在具有相同结构时才被视为相等——换句话说，除了数学上相等外，它们在消去或简化之前必须展开为相同的项（顺序任意）。例如：

```python
In [x]: x + 1 == 1 + x
Out[x]: True

In [x]: x**2 - 1 == x**2 - 1
Out[x]: True

In [x]: x**2 - 1 == -1 + x**2
Out[x]: True

In [x]: x**2 - 1 == (x + 1) * (x - 1)
Out[x]: False
```

要测试表达式相等性，一种通常有效的方法是简化两个表达式之间的差，看看结果是否为零：

```python
In [x]: expr1 = x**2 - 1
In [x]: expr2 = (x + 1) * (x - 1)
In [x]: sp.simplify(expr1 - expr2) == 0
Out[x]: True
```

或者，有一个方法 `equals`，它通过为参数的随机值求值来测试两个表达式是否相等：

```python
In [x]: expr1.equals(expr2)
Out[x]: True
```

### 35.2 方程求解

#### 35.2.1 单个方程

SymPy 中的数学方程使用 `sp.Eq` 表示，它接受方程的左右两边表达式作为其参数。例如，方程 $2x + 6 = 1$ 可以由以下代码创建的 `Equality` 对象表示：

```python
In [x]: eqn = sp.Eq(2*x + 6, 1)
In [x]: eqn
Out[x]: Eq(2*x + 6, 1)
```

重要的是要记住，SymPy 不会改变 Python 的任何语法：如果 `x` 是一个 `Symbol`，写 $2x + 6 = 1$ 不会产生符号方程：它是将值 1 *赋值* 给无效的左侧目标对象 $2x + 6$ 的（尝试）；这是无法完成的，因此会引发 `SyntaxError`。

Eq 对象有一个左侧 (lhs) 和一个右侧 (rhs)：

```python
In [x]: eqn.lhs
Out[x]: 2*x + 6

In [x]: eqn.rhs
Out[x]: 1
```

然而，正如我们将看到的，在许多情况下，可以避免显式创建 Equality 对象：如果方程可以被操作使得右侧为零，则左侧表达式可以代替 Equality 对象使用。例如，使用 SymPy 的 solve 方法求解上述方程中的 x：

```python
In [x]: sp.solve(sp.Eq(2*x + 6, 1), x)
Out[x]: [-5/2]
```

可以通过将方程重排为 $2x + 5 = 0$ 来缩短：

```python
In [x]: sp.solve(2*x + 5, x)
Out[x]: [-5/2]
```

然而，求解代数方程的推荐函数是 sp.solveset。这是一个相当复杂的求解器，但其基本用法是使用语法：

sp.solveset(equation, variable, domain)

域默认为 sp.Complexes；如果你想将解（如果有）限制在实数范围内，请设置 domain=sp.Reals。例如，求解方程 $x^3 = -x$，首先将其重写为等于零的表达式：

$x^3 + x = 0$

在复数域中有三个解，作为 FiniteSet 对象返回，其中一个是实数：

```python
In [x]: sp.solveset(x**3 + x, x)
Out[x]: FiniteSet(0, I, -I)    # 所有解：x = 0, i, -i

In [x]: sp.solveset(x**3 + x, x, sp.Reals)
Out[x]: FiniteSet(0)           # 一个实数解：x = 0
```

如果没有解，则返回 EmptySet：

```python
In [x]: sp.solveset(x**2 + 1, x, sp.Reals)
Out[224]: EmptySet
```

（没有实数 x 满足 $x^2 + 1 = 0$）。SymPy 在找到多个解时也做得很好，例如方程 $\sin x = 1$：

```python
In [x]: sp.solveset(sp.sin(x) - 1, x)
Out[x]: ImageSet(Lambda(_n, 2*_n*pi + pi/2), Integers)
```

不深入细节，这是 SymPy 返回解集的方式
$$\{2n\pi + \frac{\pi}{2} | n \in \mathbb{Z}\}.$$
即 $x = 2n\pi + \frac{\pi}{2}$，其中 $n = 0, \pm 1, \pm 2, \dots$，与 $x = \dots, \frac{-7\pi}{2}, \frac{-3\pi}{2}, \frac{\pi}{2}, \frac{5\pi}{2}, \frac{9\pi}{2}, \dots$ 相同。

#### 35.2.2 线性与非线性方程组

线性方程组（一组变量之间的关系同时成立，其中每一项涉及单个变量或常数）可以使用 `sp.linsolve` 方法求解（如果解存在）。例如，以下关于变量 $x$ 和 $y$ 的简单线性方程组：
$$4x - 3y = -7$$
$$6x - y = 0$$
可以通过将它们的表示（使用 Eq 表示或作为等于零的简单表达式）与要解的符号序列一起传递给 `sp.linsolve` 来求解：

```python
In [x]: sp.linsolve((4*x - 3*y + 7, 6*x - y), (x, y))
Out[x]: FiniteSet((1/2, 3))
```

结果的顺序与传递给 `sp.linsolve` 的符号顺序匹配（这里是 `(x, y)`；即 $x = \frac{1}{2}, y = 3$）。这里的解不是数值解，而是以符号形式代数推导出来的。例如，如果其他符号出现在方程组中，解将以这些符号表示。例如，如果 $a$ 和 $b$ 是常数，联立方程组：
$$ax - 3y = -7$$
$$6x - y = b$$
的解为
$$x = \frac{3b + 7}{18 - a}, \quad y = \frac{ab + 42}{18 - a}.$$
欠定方程组会产生关于指定符号的参数解。例如，考虑以下方程组

```python
In [x]: sp.linsolve((a*x - 3*y + 7, 6*x - y - b), (x, y))
Out[x]: FiniteSet((-(3*b + 7)/(a - 18), -(a*b + 42)/(a - 18)))
```

## 35 SymPy

$$7x + y - z = 0$$
$$2x + z = 4.$$

两个方程中有三个未知变量，因此没有唯一解，但 $x$ 和 $y$ 可以用第三个变量 $z$ 来表示：

$$x = 2 - \frac{z}{2}, \quad y = \frac{9z}{2} - 14.$$

```
In [x]: sp.linsolve((7*x + y - z, 2*x + z - 4), (x, y, z))
Out[x]: FiniteSet((2 - z/2, 9*z/2 - 14, z))
```

方程组也可以用矩阵形式 $Ax = b$ 表示：

$$\begin{pmatrix} 7 & 1 & -1 \\ 2 & 0 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 0 \\ 4 \end{pmatrix}$$

```
In [x]: A = sp.Matrix(((7, 1, -1), (2, 0, 1)))
In [x]: b = sp.Matrix(((0,), (4,)))       # 注意行向量也可以。
In [x]: sp.linsolve((A, b), (x, y, z))
Out[x]: FiniteSet((2 - z/2, 9*z/2 - 14, z))
```

在某些情况下，对于变量中一个或多个为非线性的方程组，可以使用 `sp.nonlinsolve` 求解。例如，要确定以原点为中心的单位圆与另一个以 $(a, 0)$ 为中心的圆的交点坐标，必须求解以下关于 $x$ 和 $y$ 的二次方程：

$$x^2 + y^2 = 1$$
$$(x - a)^2 + y^2 = 1$$

得到

$$x = \frac{a}{2}, \quad y = \pm \frac{\sqrt{4 - a^2}}{2}.$$

还有一个专门用于确定多项式根的函数 `sp.roots`：

```
In [x]: x, y, a = sp.symbols('x y a', real=True)
In [x]: sp.nonlinsolve((x**2 + y**2 - 1, (x-a)**2 + y**2 - 1), (x,y))
In [x]: FiniteSet((a/2, -sqrt(4 - a**2)/2), (a/2, sqrt(4 - a**2)/2))
```

```
In [x]: quintic = x**5 - 9*x**3 + 4*x**2 + 12*x
In [x]: sp.roots(quintic, x)
Out[x]: {0: 1, 2: 2, -1: 1, -3: 1}
```

返回的字典在键中标识根，在对应的值中标识其重数：在本例中，五次多项式因式分解为

```
In [x]: sp.factor(quintic)
Out[x]: x * (x - 2)**2 * (x + 1) * (x + 3)
```

### 35.3 微积分

#### 35.3.1 微分

要对表达式求导，可以直接在表达式上调用 `sp.diff` 函数：

```
In [x]: sp.diff(sp.sin(a * x), x)    # 对 sin(ax) 关于 x 求导
Out[x]: a*cos(a*x)
```

或者创建一个 `Derivative` 对象并调用其 `doit` 方法：

```
In [x]: deriv = sp.Derivative(sp.sin(a * x), x)
In [x]: deriv.doit()
Out[x]: a*cos(a*x)
```

可以通过在表达式后重复变量（次数等于所需导数阶数）或在变量后传递一个数字来计算高阶导数：

```
In [x]: sp.diff(sp.exp(-a*x), x, x, x)    # exp(-ax) 的三阶导数
Out[x]: -a**3*exp(-a*x)

In [x]: sp.diff(sp.exp(-a*x), x, 3)        # exp(-ax) 的三阶导数
Out[x]: -a**3*exp(-a*x)
```

类似的语法也适用于偏微分：

```
In [x]: f = x*y**2 + y * x**2    # f(x,y) = xy^2 + yx^2

In [x]: sp.diff(f, x, x)        # d2f/dx2
Out[x]: 2*y

In [x]: sp.diff(f, x, y)        # d2f/dxdy
Out[x]: 2*(x + y)

In [x]: sp.diff(f, y, x)        # d2f/dydx
Out[x]: 2*(x + y)

In [x]: sp.diff(f, y, y)        # d2f/dy2
Out[x]: 2*x
```

#### 35.3.2 积分

SymPy 中用于积分的基本函数是 `sp.integrate`。它支持定积分和不定积分。对于定积分，积分变量及其上下限在元组中指定：

```
In [x]: sp.integrate(x**2, x)    # x^2 关于 x 的不定积分
Out[x]: x**3/3
In [x]: sp.integrate(x**2, (x, 1, 3))    # 1 到 3 之间的定积分
Out[x]: 26/3
```

请注意，不定积分的解中没有添加积分常数。
SymPy 中无穷大由量 `sp.oo` 表示：

```
In [x]: a = sp.Symbol('a', real=True, positive=True)
In [x]: sp.integrate(sp.exp(-x * a**2), (x, -sp.oo, sp.oo))
Out[x]: sqrt(pi)/sqrt(a)
```

当（至少作为化学家）我们写

$$\int_{-\infty}^{\infty} \exp(-ax^2) \, dx = \sqrt{\frac{\pi}{a}}$$

我们隐含地假设 $a$ 是一个正实数。SymPy 并不这样假设，因此我们必须相应地约束符号。否则，它会耐心地将复数 $a$ 的定义域划分为上述公式成立的区域（$\text{Re}(a) \geq 0$）和其他所有地方（在这些地方它会放弃并返回未改变的积分表达式）：

```
In [x]: a = sp.Symbol('a')    # 注意 a 是一个复数
In [x]: sp.integrate(sp.exp(-(a * x**2)), (x, -sp.oo, sp.oo))
Out[x]: Piecewise((sqrt(pi)/sqrt(a), Abs(arg(a)) <= pi/2),    # 即 Re(a) >= 0
                   (Integral(exp(-a*x**2), (x, -oo, oo)), True))
```

或者，可以设置参数 `conds='none'` 来按（可能）预期的方式计算积分：

```
In [x]: sp.integrate(sp.exp(-(a * x**2)), (x, -sp.oo, sp.oo), conds='none')
Out[x]: sqrt(pi)/sqrt(a)
```

也支持多重积分：

$$\int_{0}^{b} \int_{0}^{a} \sin^2\left(\frac{\pi x}{a}\right) \sin^2\left(\frac{\pi y}{b}\right) \, dx \, dy = \frac{ab}{4}$$
$$\int_{0}^{2\pi} \int_{0}^{\pi} \int_{0}^{a} r^2 \sin \theta \, dr \, d\theta \, d\phi = \frac{4}{3}\pi a^3$$

```
In [x]: expr = (sp.sin(sp.pi*x/a) * sp.sin(sp.pi*y/b))**2
In [x]: sp.integrate(expr, (x, 0, a), (y, 0, b))
Out[x]: a*b/4

In [x]: r, theta, phi = sp.symbols('r theta phi', real=True)
In [x]: sp.integrate(r**2 * sp.sin(theta),
                     (r, 0, a), (theta, 0, sp.pi), (phi, 0, 2*sp.pi))
Out[x]: 4*pi*a**3/3
```

与导数类似，可以创建 `Integral` 对象，稍后使用 `doit` 进行计算：

```
In [x]: n = sp.Symbol('n', integer=True, positive=True)
In [x]: L = sp.Symbol('L', real=True)
In [x]: norm_integral = sp.Integral(sp.sin(sp.pi * n * x / L)**2, (x, 0, L))
In [x]: N = 1/sp.sqrt(norm_integral.doit())
Out[x]: sqrt(2)/sqrt(L)
```

#### 35.3.3 求和

要计算用某个变量表示的有限项或无限项之和，可以使用 `sympy.summation` 或创建一个 `sympy.Sum` 对象并调用 `doit()`。求和符号及其上下限以与积分相同的方式表示为元组：

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}, \quad \sum_{i=1}^{n} i^2 = \frac{n(2n^2 + 3n + 1)}{6}$$

```
In [x]: i, n = sp.symbols("i n", integer=True)

In [x]: sp.summation(i, (i, 1, n)).simplify()
Out[x]: n*(n + 1)/2

In [x]: sp.Sum(i**2, (i, 1, n)).doit().simplify()
Out[x]: n*(2*n**2 + 3*n + 1)/6
```

#### 35.3.4 级数展开

要计算函数 $f$ 在点 $x_0$ 附近展开到 $x^n$ 阶的泰勒级数，请使用 `f.series(x, x0, n)`。如果未指定，`x0` 和 `n` 的默认值分别为 `x0=0` 和 `n=6`；例如：

$$\ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \frac{x^5}{5} + O(x)$$

```
In [x]: sp.log(1 + x).series(x)
Out[x]: x - x**2/2 + x**3/3 - x**4/4 + x**5/5 + O(x**6)

In [x]: sp.cos(x).series(x, sp.pi, 4)    # cos(x) 在 pi 附近的展开
Out[x]: -1 + (x - pi)**2/2 + O((x - pi)**4, (x, pi))
```

兰道阶符号 $O(x^6)$ 表示展开式中省略了所有幂次大于 $x^6$ 的项。可以使用 `removeO()` 移除它：

```
In [x]: sp.log(1 + x).series(x).removeO()
Out[x]: x**5/5 - x**4/4 + x**3/3 - x**2/2 + x
```

#### 35.3.5 微分方程

SymPy 也可以求解多种类型的微分方程。首先，创建一个符号来表示函数（无需定义函数是什么）：

```
In [x]: f = sp.Function('f')       # 或 f = sp.symbols('f', cls=sp.Function)
```

微分方程只是一个涉及函数及其导数的普通 `Eq` 对象。例如，要表示常微分方程：

$$\frac{df}{dx} = -kx$$

写成如下形式：

```
In [x]: k = sp.Symbol('k', real=True)
In [x]: diffeq = sp.Eq(f(x).diff(x), -k*f(x))
```

（或者，表达式 `f(x).diff(x) + k * f(x)` 也可以用作 `diffeq`）。SymPy 方法 `dsolve` 使用提供的函数和变量返回解：

```
In [x]: sp.dsolve(diffeq, f(x))
Out[x]: Eq(f(x), C1*exp(-k*x))
```

即 $f(x) = C_1 e^{-kx}$，其中 $C_1$ 是某个待定常数。

对于更复杂的微分方程，有时需要注意参数，以确保它们保持在物理相关的定义域内（实数、非负数等）。例如，描述阻尼谐振子运动的常微分方程可以写为

$$\frac{d^2z}{dt^2} + 2\gamma\omega_0\frac{dz}{dt} + \omega_0^2z = 0,$$

其中 $z(t)$ 是振子在时间 $t$ 的位置，$\omega_0$ 是无阻尼（角）频率，$\gamma$ 是*阻尼比*：对于 $\gamma > 1$，振子被描述为*过阻尼*，通过指数衰减回到稳态；对于 $\gamma < 1$，系统振荡但振幅呈指数衰减。

时间坐标 $t$ 以及决定振子行为的参数 $\omega_0$ 和 $\gamma$ 是非负实数。SymPy 可以求解此微分方程得到位移函数 $z(t)$：

```
In [x]: z = sp.Function('z')
In [x]: t = sp.symbols('t', positive=True)
In [x]: w0 = sp.symbols('w0', positive=True)
In [x]: gamma = sp.symbols('gamma', positive=True)

In [x]: diffeq = z(t).diff(t,t) + 2*gamma*w0 * z(t).diff(t) + w0**2 * z(t) # =0
In [x]: soln = sp.dsolve(diffeq, z(t))
```

### 35.3 微积分

```python
In [x]: soln
Out[x]: Eq(z(t), C1*exp(t*w0*(-gamma - sqrt(gamma - 1)*sqrt(gamma + 1)))
        + C2*exp(t*w0*(-gamma + sqrt(gamma - 1)*sqrt(gamma + 1))))
```

这个通解等价于

$$z(t) = C_1 \exp\left(\omega_0 t \left(-\gamma - \sqrt{\gamma^2 - 1}\right)\right) + C_2 \exp\left(\omega_0 t \left(-\gamma + \sqrt{\gamma^2 - 1}\right)\right).$$

当 $\gamma < 1$ 时，系统表现出振荡行为，此时指数函数的参数为复数。系统的行为不仅取决于参数 $\omega_0$ 和 $\gamma$，还取决于初始条件：振荡器在 $t = 0$ 时的位移和速度。这些条件决定了上述通解中的常数 $C_1$ 和 $C_2$。这里，我们将取 $z(0) = 1$ 和 $dz/dt(0) = 0$，并通过求解将这两个条件代入通解方程后得到的线性方程组来获得这些常数：

```python
In [x]: eqn1 = sp.Eq(sln.rhs.subs(t, 0), 1)          # z(0) = 1
In [x]: eqn2 = sp.Eq(sln.rhs.diff(t).subs(t, 0), 0)  # dz/dt(0) = 0
In [x]: consts, = sp.linsolve((eqn1, eqn2), ('C1', 'C2'))
In [x]: print(consts)
(-gamma/(2*sqrt(gamma**2 - 1)) + 1/2, gamma/(2*sqrt(gamma**2 - 1)) + 1/2)
```

常数以元组形式返回，其中按顺序包含 $C_1$ 和 $C_2$。要将这些对应于我们初始条件的值代入通解，我们可以向 `subs` 传递一个字典：

```python
In [x]: C1, C2 = consts
In [x]: z_t_soln = soln.subs({'C1': C1, 'C2': C2})
In [x]: z_t_soln
Out[x]: Eq(z(t), (-gamma/(2*sqrt(gamma**2 - 1)) + 1/2)
        *exp(t*w0*(-gamma - sqrt(gamma - 1)*sqrt(gamma + 1)))
        + (gamma/(2*sqrt(gamma**2 - 1)) + 1/2)
        *exp(t*w0*(-gamma + sqrt(gamma - 1)*sqrt(gamma + 1))))
```

即，

$$z(t) = \frac{1}{2} \left[ 1 - \frac{\gamma}{\sqrt{\gamma^2 - 1}} \right] \exp\left[ -\omega_0 t \left( \gamma - \sqrt{\gamma^2 - 1} \right) \right] + \frac{1}{2} \left[ 1 + \frac{\gamma}{\sqrt{\gamma^2 - 1}} \right] \exp\left[ -\omega_0 t \left( \gamma + \sqrt{\gamma^2 - 1} \right) \right].$$

容易证明，当 $\gamma = 0$ 时，该表达式简化为无阻尼谐振子的解 $z(t) = \cos(\omega_0 t)$。

我们现在可以将不同的 $\omega_0$ 和 $\gamma$ 值代入该方程的右侧，以获得特定振荡器配置的完整解。例如，$\omega_0 = 2\pi$，$\gamma = 0.1$：

![](img/7df614eef1330ce1d9472e5f5f680a70_424_0.png)

图 35.1 具有不同阻尼比 $\gamma$ 的阻尼振荡器的运动。

```python
In [x]: z_t_soln.rhs.subs({w0:2*np.pi, gamma:0.1})
Out[x]: (1/2 + 0.05025189*I) * exp(6.283185*t*(-0.1 - 0.994987*I))
        + (1/2 - 0.05025189*I) * exp(6.283185*t*(-0.1 + 0.994987*I))
```

（正如预期，当 $\gamma < 1$ 时函数是复数：系统将会振荡）。
如果我们想在时间点网格上绘制此解，我们需要将其从 SymPy 符号方程转换为一个可调用的函数，该函数返回数值。这就是 `sp.lambdify` 方法的作用。在这种情况下，我们希望可调用函数使用 NumPy 方法，因此当在 NumPy 数组上调用时，它将是快速且向量化的：

```python
tt = np.linspace(0, 5, 1000)
z_t = sp.lambdify(t, z_t_sol.rhs.subs({w0:2*np.pi, gamma:0.1}), modules='numpy')
```

该函数与 $\gamma$ 的其他一些值一起绘制在图 35.1 中，该图由以下代码生成：

```python
tt = np.linspace(0, 5, 1000)
for g in (0, 0.1, 0.6, 1.2, 6):
    z_t = sp.lambdify(t, z_t_sol.rhs.subs({w0:2*np.pi, gamma:g}), 'numpy')
    plt.plot(tt, z_t(tt).real, label=f'$\gamma = {g:.1f}$')
plt.xlabel('$t$')
plt.ylabel('$z$')
plt.show()
```

当 $\gamma = 1$ 时，振荡器被称为临界阻尼：它以最快的速度返回稳态，而不发生振荡。由于解方程在 $\gamma = 1$ 时是奇异的，我们不能直接将此值代入解中：

```python
In [x]: z_t_soln.rhs.subs(gamma, 1)
Out[x]: nan
```

然而，SymPy 确实允许我们取 $\gamma \rightarrow 1$ 的极限：

```python
In [x]: z_t_soln.rhs.limit(gamma, 1)
Out[x]: (t*w0 + 1)*exp(-t*w0)
```

即，对于临界阻尼，$z(t) = e^{-t\omega_0}(1 + \omega_0 t)$。

### 35.4 示例

#### E35.1

##### 近似谐振子波函数

如第 23.1 节所述，一维谐振子薛定谔方程：

$$\hat{H}\psi = -\frac{1}{2}\frac{d^2\psi}{dq^2} - \frac{1}{2}q\psi = E\psi$$

有一个精确的解析解。在原子单位下，基态波函数和能量为

$$\psi_0(q) = \pi^{-1/4}e^{-q^2/2}, \quad E_0 = \frac{1}{2}.$$

然而，假设我们采用以下具有相似形状的变分波函数：

$$\psi = \frac{1}{a^2 + q^2},$$

并调整其参数 $a$，以最小化能量的期望值，

$$\langle E \rangle = \frac{\langle \psi | \hat{H} | \psi \rangle}{\langle \psi | \psi \rangle}$$

$a$ 的最佳值是多少？

这个问题可以手工解决，但微积分过程有点繁琐。SymPy 可以为我们处理细节：

```python
import sympy as sp

# Define the principal symbols to use and the trial wavefunction.
q = sp.symbols('q', real=True)
a = sp.symbols('a', real=True, positive=True)
psi = 1 / (q**2 + a**2)
```

```python
# Define the denominator in the energy expression, the normalization integral.
den = sp.integrate(psi**2, (q, -sp.oo, sp.oo))
den
```

$$\frac{\pi}{2a^3}$$

```python
# Second derivative of the wavefunction.
d2psi_dq2 = sp.diff(psi, q, 2)
d2psi_dq2
```

$$\frac{2\left(\frac{4q^2}{a^2+q^2}-1\right)}{(a^2+q^2)^2}$$

```python
# The function obtained by acting on psi with the Hamiltonian.
Hpsi = -d2psi_dq2 / 2 + q**2 * psi / 2
Hpsi
```

$$\frac{q^2}{2(a^2+q^2)} - \frac{\frac{4q^2}{a^2+q^2}-1}{(a^2+q^2)^2}$$

```python
# The numerator, <psi | H | psi>.
num = sp.integrate(psi * Hpsi, (q, -sp.oo, sp.oo))
```

```python
# The energy expectation.
E = num / den
E
```

$$\frac{2a^4+1}{4a^2}$$

为了确定 E 的最小值，求解 d⟨E⟩/da = 0。

```python
# First find the derivative with respect to a.
dEda = sp.diff(E, a)
dEda
```

$$2a - \frac{2a^4+1}{2a^3}$$

```python
# Next, solve for dE/da = 0
soln = sp.solve(dEda, a)
soln
```

```
[2**(3/4) / 2]
```

因此，变分参数的最佳值（适当简化后）为 $a = 2^{-1/4}$。

```python
E.subs(a, 2**(-1/4))
```

```
0.707106781186547
```

因此，使用此波函数的变分最优能量为 $1/\sqrt{2} \approx 0.707$，而真实的基态能量为 $E_0 = 0.5$。

#### E35.2

##### 球坐标系中的拉普拉斯算子

拉普拉斯算子，

$$\nabla^2 = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$$

在量子力学中经常出现。它在笛卡尔坐标系 $(x, y, z)$ 中具有上述简单形式，但对于具有球对称性的问题（例如，确定原子轨道），用球坐标系 $(r, \theta, \phi)$ 表示更为有用。

坐标变换是微积分中一个相当标准但冗长的练习。两个坐标系通过以下关系相互关联：

$$x = r \sin \theta \cos \phi, \quad (35.1)$$
$$y = r \sin \theta \sin \phi, \quad (35.2)$$
$$z = r \cos \theta, \quad (35.3)$$

其中 $r$ 是到原点的径向距离，$\theta$ 是极角（从 $z$ 轴开始），$\phi$ 是方位角（位置矢量在 $xy$ 平面上的正交投影与 $x$ 轴的夹角）。

我们从偏导数 $\partial/\partial x$、$\partial/\partial y$ 和 $\partial/\partial z$ 开始。根据链式法则，这两个坐标系中这些单个偏导数之间的关系由下式给出：

$$\frac{\partial f}{\partial x} = \frac{\partial r}{\partial x} \frac{\partial f}{\partial r} + \frac{\partial \theta}{\partial x} \frac{\partial f}{\partial \theta} + \frac{\partial \phi}{\partial x} \frac{\partial f}{\partial \phi},$$
$$\frac{\partial f}{\partial y} = \frac{\partial r}{\partial y} \frac{\partial f}{\partial r} + \frac{\partial \theta}{\partial y} \frac{\partial f}{\partial \theta} + \frac{\partial \phi}{\partial y} \frac{\partial f}{\partial \phi},$$
$$\frac{\partial f}{\partial z} = \frac{\partial r}{\partial z} \frac{\partial f}{\partial r} + \frac{\partial \theta}{\partial z} \frac{\partial f}{\partial \theta} + \frac{\partial \phi}{\partial z} \frac{\partial f}{\partial \phi},$$

因此，我们需要九个导数 $\partial r/\partial x$、$\partial \theta/\partial x$、... $\partial \phi/\partial z$。

执行此类坐标变换的导数矩阵称为 *雅可比矩阵*，$J$。从上述关系（方程 35.1–35.3）相对容易看出：

$$J = \begin{pmatrix} \frac{\partial x}{\partial r} & \frac{\partial x}{\partial \theta} & \frac{\partial x}{\partial \phi} \\ \frac{\partial y}{\partial r} & \frac{\partial y}{\partial \theta} & \frac{\partial y}{\partial \phi} \\ \frac{\partial z}{\partial r} & \frac{\partial z}{\partial \theta} & \frac{\partial z}{\partial \phi} \end{pmatrix} = \begin{pmatrix} \sin \theta \cos \phi & r \cos \theta \cos \phi & -r \sin \theta \sin \phi \\ \sin \phi \sin \theta & r \cos \theta \sin \phi & r \sin \theta \cos \phi \\ \cos \theta & -r \sin \theta & 0 \end{pmatrix}.$$

SymPy 可以从一组函数计算雅可比矩阵：

```python
import sympy as sp

r, theta, phi = sp.symbols('r theta phi', negative=False, real=True)
x = r * sp.sin(theta) * sp.cos(phi)
y = r * sp.sin(theta) * sp.sin(phi)
z = r * sp.cos(theta)
```

```python
J = sp.Matrix([x, y, z]).jacobian([r, theta, phi])
J
```

$$\begin{bmatrix} \sin(\theta) \cos(\phi) & r \cos(\phi) \cos(\theta) & -r \sin(\phi) \sin(\theta) \\ \sin(\phi) \sin(\theta) & r \sin(\phi) \cos(\theta) & r \sin(\theta) \cos(\phi) \\ \cos(\theta) & -r \sin(\theta) & 0 \end{bmatrix}$$

顺便提一下，该雅可比矩阵的行列式出现在球坐标系的体积元中，$dV = r^2 \sin \theta \, dr \, d\theta \, d\phi$：

```python
sp.simplify(J.det())
```

$$r^2 \sin(\theta)$$

然而，我们想要的是逆关系（球坐标对笛卡尔坐标的导数），它由矩阵的逆给出：

```python
J_inv = sp.simplify(J.inv())
J_inv
```

### 35.4 示例

$$\begin{bmatrix} \sin(\theta) \cos(\phi) & \sin(\phi) \sin(\theta) & \cos(\theta) \\ \frac{\cos(\phi) \cos(\theta)}{r} & \frac{\sin(\phi) \cos(\theta)}{r} & -\frac{\sin(\theta)}{r} \\ -\frac{\sin(\phi)}{r \sin(\theta)} & \frac{\cos(\phi)}{r \sin(\theta)} & 0 \end{bmatrix}$$

即，

$$J^{-1} = \begin{pmatrix} \frac{\partial r}{\partial x} & \frac{\partial r}{\partial y} & \frac{\partial r}{\partial z} \\ \frac{\partial \theta}{\partial x} & \frac{\partial \theta}{\partial y} & \frac{\partial \theta}{\partial z} \\ \frac{\partial \phi}{\partial x} & \frac{\partial \phi}{\partial y} & \frac{\partial \phi}{\partial z} \end{pmatrix} = \begin{pmatrix} \sin \theta \cos \phi & \sin \theta \sin \phi & \cos \theta \\ \frac{\cos \theta \cos \phi}{r} & \frac{\cos \theta \sin \phi}{r} & -\frac{\sin \theta}{r} \\ -\frac{\sin \phi}{r \sin \theta} & \frac{\cos \phi}{r \sin \theta} & 0 \end{pmatrix}$$

这使我们能够将上述链式法则表达式写成矩阵形式：

$$\begin{pmatrix} \frac{\partial f}{\partial x} \\ \frac{\partial f}{\partial y} \\ \frac{\partial f}{\partial z} \end{pmatrix} = (J^{-1})^T \begin{pmatrix} \frac{\partial f}{\partial r} \\ \frac{\partial f}{\partial \theta} \\ \frac{\partial f}{\partial \phi} \end{pmatrix}$$

```python
f = sp.Function('f')(r, theta, phi)
df_sphpol = sp.Matrix((f.diff(r), f.diff(theta), f.diff(phi)))
df_car = J_inv.T @ df_sphpol
df_car
```

$$\begin{bmatrix} \sin(\theta) \cos(\phi) \frac{\partial f(r, \theta, \phi)}{\partial r} - \frac{\sin(\phi) \frac{\partial f(r, \theta, \phi)}{\partial \phi}}{r \sin(\theta)} + \frac{\cos(\phi) \cos(\theta) \frac{\partial f(r, \theta, \phi)}{\partial \theta}}{r} \\ \sin(\phi) \sin(\theta) \frac{\partial f(r, \theta, \phi)}{\partial r} + \frac{\sin(\phi) \cos(\theta) \frac{\partial f(r, \theta, \phi)}{\partial \theta}}{r} + \frac{\cos(\phi) \frac{\partial f(r, \theta, \phi)}{\partial \phi}}{r \sin(\theta)} \\ \cos(\theta) \frac{\partial f(r, \theta, \phi)}{\partial r} - \frac{\sin(\theta) \frac{\partial f(r, \theta, \phi)}{\partial \theta}}{r} \end{bmatrix}$$

拉普拉斯算子作用于 $f$ 所生成的函数，是 $f$ 对笛卡尔坐标的二阶导数之和。因此，我们可以重复上述过程，使用 $df_{car}$ 代替 $f$：

$$\frac{\partial^2 f}{\partial x^2} = \frac{\partial r}{\partial x} \left[ \frac{\partial}{\partial r} \frac{\partial f}{\partial x} \right] + \frac{\partial \theta}{\partial x} \left[ \frac{\partial}{\partial \theta} \frac{\partial f}{\partial x} \right] + \frac{\partial \phi}{\partial x} \left[ \frac{\partial}{\partial \phi} \frac{\partial f}{\partial x} \right],$$

$$\frac{\partial^2 f}{\partial y^2} = \frac{\partial r}{\partial y} \left[ \frac{\partial}{\partial r} \frac{\partial f}{\partial y} \right] + \frac{\partial \theta}{\partial y} \left[ \frac{\partial}{\partial \theta} \frac{\partial f}{\partial y} \right] + \frac{\partial \phi}{\partial y} \left[ \frac{\partial}{\partial \phi} \frac{\partial f}{\partial y} \right],$$

$$\frac{\partial^2 f}{\partial z^2} = \frac{\partial r}{\partial z} \left[ \frac{\partial}{\partial r} \frac{\partial f}{\partial z} \right] + \frac{\partial \theta}{\partial z} \left[ \frac{\partial}{\partial \theta} \frac{\partial f}{\partial z} \right] + \frac{\partial \phi}{\partial z} \left[ \frac{\partial}{\partial \phi} \frac{\partial f}{\partial z} \right].$$

```python
# 3 x 3 matrix of the derivatives in square brackets above.
d2f = sp.Matrix((df_car.diff(r).T, df_car.diff(theta).T, df_car.diff(phi).T,))
del2f = 0
for i in range(3):
    for j in range(3):
        del2f += J_inv[i, j] * d2f_car[i, j]
del2 = sp.simplify(del2f)
del2
```

$$\frac{r^2 \frac{\partial^2}{\partial r^2} f(r, \theta, \phi) + 2r \frac{\partial}{\partial r} f(r, \theta, \phi) + \frac{\partial^2}{\partial \theta^2} f(r, \theta, \phi) + \frac{\frac{\partial}{\partial \theta} f(r, \theta, \phi)}{\tan(\theta)} + \frac{\frac{\partial^2}{\partial \phi^2} f(r, \theta, \phi)}{\sin^2(\theta)}}{r^2}$$

因此，球坐标系中的拉普拉斯算子为

$$\nabla^2 = \frac{\partial^2}{\partial r^2} + \frac{2}{r} \frac{\partial}{\partial r} + \frac{1}{r^2} \frac{\partial^2}{\partial \theta^2} + \frac{1}{r^2 \tan \theta} \frac{\partial}{\partial \theta} + \frac{1}{r^2 \sin^2 \theta} \frac{\partial^2}{\partial \phi^2}.$$

### 35.5 练习

**P35.1**

(a) 求表达式的部分分式分解

$$\frac{x^3 - 1}{x^2(x - 2)^3}$$

(b) 求表达式的部分分式分解（在不使用复数的情况下尽可能分解）

$$\frac{x^3 + 14}{x^3 - 3x^2 + 8x}$$

(c) 计算定积分

$$\int_{-\infty}^2 \frac{1}{(4 - x)^2} \, dx$$

(d) 计算积分（并化简结果）

$$\int_{-\infty}^{\infty} e^{-ax^2} e^{-b(x-c)^2} \, dx$$

(e) 确定级数的值

$$\sum_{n=1}^{\infty} \frac{1}{n^2}$$

**P35.2** 确定一维势阱中粒子波函数的归一化常数 $N$，该势阱在 $0 < x < L$ 时为 0，其他位置为 $\infty$，

$$\psi(x) = N \sin\left(\frac{n\pi x}{L}\right),$$

其中量子数 $n = 1, 2, 3, \dots$

根据对称性，粒子的位置和动量的期望值分别为 $\langle x \rangle = \frac{L}{2}$ 和 $\langle p_x \rangle = 0$。确定 $\langle x^2 \rangle$ 和 $\langle p_x^2 \rangle$ 的表达式，并验证波函数满足海森堡不确定性原理 $\Delta x \Delta p_x \geq \frac{\hbar}{2}$。

*提示：* 位置和线性动量算符分别为 $\hat{x} = x$ 和 $\hat{p}_x = -i\hbar \frac{\mathrm{d}}{\mathrm{d}x}$；可观测量 $A$ 的标准差为 $\Delta A = \sqrt{\langle A^2 \rangle - \langle A \rangle^2}$。

## 36 H$_2^+$ 的分子轨道理论

分子离子 H$_2^+$ 是最简单的分子系统之一，但作为一个三体问题（两个原子核，一个电子），对其进行解析建模仍然具有挑战性。一种标准的近似方法是将分子波函数写成氢原子 1s 原子轨道的线性组合：

$$\Psi = c_a\psi_a + c_b\psi_b.$$

该波函数的期望能量 $\langle E \rangle$ 可以通过变分法进行优化（选择系数 $c_a$ 和 $c_b$ 以最小化 $\langle E \rangle$），其中键长 $R$ 固定（玻恩-奥本海默近似）。一旦知道 $\langle E \rangle_{\text{min}}$ 作为 $R$ 的函数，就可以估计平衡键长为使 $\langle E \rangle_{\text{min}}(R)$ 最小化的值。

氢原子是相同的，因此我们将寻找满足 $|c_a| = |c_b|$ 的解，即：

$$\Psi_{\pm} = c_{\pm} (\psi_a \pm \psi_b)$$

其中归一化的氢 1s 轨道波函数为

$$\psi_a = \frac{1}{\sqrt{\pi}}e^{-r_a}, \quad \psi_b = \frac{1}{\sqrt{\pi}}e^{-r_b}$$

（我们将使用哈特里原子单位）。如果分子波函数 $\Psi_{\pm}$ 本身要归一化，则必须有：

$$\langle \Psi_{\pm} | \Psi_{\pm} \rangle = |c_{\pm}|^2 [\langle \psi_a | \psi_a \rangle + \langle \psi_b | \psi_b \rangle \pm \langle \psi_a | \psi_b \rangle \pm \langle \psi_b | \psi_a \rangle] = 1.$$

现在，由于 1s 轨道是归一化的，所以 $\langle \psi_a | \psi_a \rangle = \langle \psi_b | \psi_b \rangle = 1$；并且由于它们是实函数，所以 $S = \langle \psi_a | \psi_b \rangle = \langle \psi_b | \psi_a \rangle$。$S$ 称为重叠积分，取决于原子中心的间距（即键长）。因此，

$$|c_{\pm}|^2 [2 \pm 2S] = 1 \quad \Rightarrow \quad c_{\pm} = \frac{1}{\sqrt{2(1 \pm S)}}.$$

在更简单的处理中，$S$ 被近似为零，两个分子轨道写为 $\frac{1}{\sqrt{2}}(\psi_a \pm \psi_b)$。然而，在本章中，我们将在 SymPy 的帮助下计算这个积分（以及其他类似的积分）。

对于归一化的波函数，能量的期望值为

$$E_{\pm} = \langle \Psi_{\pm} | \hat{H} | \Psi_{\pm} \rangle,$$

其中，在原子单位下，分子离子的哈密顿算符为

$$\hat{H} = -\frac{1}{2}\nabla^2 - \frac{1}{r_a} - \frac{1}{r_b} + \frac{1}{R}.$$

这里第一项代表电子的动能，第二项和第三项代表其与原子核 $a$ 和 $b$ 的吸引相互作用产生的势能，最后一项源于原子核之间的排斥（它们被键长 $R$ 分隔）。将此算符代入上述表达式得到

$$\frac{1}{|c_{\pm}|^2} E_{\pm} = \langle \psi_a | -\frac{1}{2}\nabla^2 - \frac{1}{r_a} - \frac{1}{r_b} + \frac{1}{R} | \psi_a \rangle$$

$$+ \langle \psi_b | -\frac{1}{2}\nabla^2 - \frac{1}{r_a} - \frac{1}{r_b} + \frac{1}{R} | \psi_b \rangle$$

$$\pm \langle \psi_a | -\frac{1}{2}\nabla^2 - \frac{1}{r_a} - \frac{1}{r_b} + \frac{1}{R} | \psi_b \rangle$$

$$\pm \langle \psi_b | -\frac{1}{2}\nabla^2 - \frac{1}{r_a} - \frac{1}{r_b} + \frac{1}{R} | \psi_a \rangle$$

现在，

$$\left(-\frac{1}{2}\nabla^2 - \frac{1}{r_a}\right) \psi_a = E_{1s} \psi_a,$$

（对于 $\psi_b$ 类似），其中 $E_{1s}$ 是孤立氢原子的能量。同时，

$$\langle \psi_a | \frac{1}{R} | \psi_a \rangle = \langle \psi_b | \frac{1}{R} | \psi_b \rangle = \frac{1}{R}$$

以及

$$\langle \psi_a | \frac{1}{R} | \psi_b \rangle = \langle \psi_b | \frac{1}{R} | \psi_a \rangle = \frac{S}{R}.$$

还有另外两种类型的积分，

$$\langle \psi_a | \frac{1}{r_b} | \psi_a \rangle = \langle \psi_b | \frac{1}{r_a} | \psi_b \rangle$$

以及

$$\langle \psi_a | \frac{1}{r_b} | \psi_b \rangle = \langle \psi_b | \frac{1}{r_a} | \psi_a \rangle.$$

我们将定义两个量：*库仑积分*，

$$J = -\langle \psi_a | \frac{1}{r_b} | \psi_a \rangle + \frac{1}{R}$$

以及*交换积分*，

$$K = -\langle \psi_a | \frac{1}{r_b} | \psi_b \rangle + \frac{S}{R}$$

有了这些定义，能量表达式为

$$\frac{1}{|c_{\pm}|^2} E_{\pm} = 2E_{1s} \pm 2SE_{1s} + 2J \pm 2K$$

因此（使用上述 $c_{\pm}$ 的定义）

$$E_{\pm} = E_{1s} + \frac{J \pm K}{1 \pm S}.$$

我们现在将考察积分 $S$、$J$ 和 $K$。它们无法在笛卡尔坐标或球极坐标中计算（距离 $r_a$ 和 $r_b$ 是从不同的中心测量的）。相反，该问题可以转换为双中心*椭圆坐标*：

双中心椭圆坐标为

$$\lambda = \frac{r_a + r_b}{R}, \quad \mu = \frac{r_a - r_b}{R}, \quad \text{and} \quad \phi$$

其中 $1 \le \lambda \le \infty$，$-1 \le \mu \le 1$，$\phi$ 是绕核间轴的方位角，$0 \le \phi \le 2\pi$。$\text{H}_2^+$ 离子具有圆柱对称性，因此 $\phi$ 不会显式出现在波函数中。逆变换为

$$r_a = \frac{R}{2}(\lambda + \mu), \quad r_b = \frac{R}{2}(\lambda - \mu)$$

在此坐标系中，体积元为

$$\mathrm{d}\tau = \frac{R^3}{8} (\lambda^2 - \mu^2) \, \mathrm{d}\lambda \, \mathrm{d}\mu \, \mathrm{d}\phi$$

原子轨道波函数为

$$\psi_a = \frac{1}{\sqrt{\pi}} \exp \left[ -\frac{R}{2} (\lambda + \mu) \right] \quad \text{and} \quad \psi_b = \frac{1}{\sqrt{\pi}} \exp \left[ -\frac{R}{2} (\lambda - \mu) \right]$$

这些坐标中的重叠积分为

$$S = \langle \psi_a | \psi_b \rangle = \int_{\tau} \psi_a \psi_b \, d\tau$$
$$= \frac{1}{\pi} \int_{0}^{2\pi} \int_{-1}^{1} \int_{1}^{\infty} \exp \left[ -\frac{R}{2} (\lambda + \mu) \right] \exp \left[ -\frac{R}{2} (\lambda - \mu) \right] \frac{R^3}{8} (\lambda^2 - \mu^2) \, d\lambda \, d\mu \, d\phi$$
$$= \frac{R^3}{4} \int_{-1}^{1} \int_{1}^{\infty} e^{-R\lambda} (\lambda^2 - \mu^2) \, d\lambda \, d\mu.$$

这可以使用标准技术（包括分部积分）来计算，但这是一个繁琐的练习，且几乎无法提供物理洞见。因此，我们将使用 SymPy。

```python
import sympy as sp

# Internuclear separation (atomic units).
R = sp.symbols('R', real=True, positive=True, nonzero=True)
# Two-centre elliptical coordinates lambda and mu
lam = sp.symbols('lambda', real=True, negative=False)
mu = sp.symbols('mu', real=True)

S = R**3 / 4 * sp.integrate(sp.exp(-R*lam) * (lam**2 - mu**2),
                            (lam, 1, sp.oo), (mu, -1, 1))
S = sp.simplify(S)
S
```

$$\left( \frac{R^2}{3} + R + 1 \right) e^{-R}$$

类似地，库仑积分为

$$J = -\frac{1}{\pi} \int_{0}^{2\pi} \int_{-1}^{1} \int_{1}^{\infty} \frac{\exp \left[ -R (\lambda + \mu) \right]}{\frac{R}{2} (\lambda - \mu)} \frac{R^3}{8} (\lambda^2 - \mu^2) \, d\lambda \, d\mu \, d\phi + \frac{1}{R}$$
$$= -\frac{R^2}{2} \int_{-1}^{1} \int_{1}^{\infty} \exp \left[ -R (\lambda + \mu) \right] (\lambda + \mu) \, d\lambda \, d\mu + \frac{1}{R}.$$

```python
J = -R**2 / 2 * sp.integrate(sp.exp(-R*(lam+mu)) / (lam - mu) * (lam**2 - mu**2),
                            (lam, 1, sp.oo), (mu, -1, 1)) + 1/R
J = sp.simplify(J)
J
```

$$\frac{(R + 1) e^{-2R}}{R}$$

以及交换积分为

$$K = -\frac{1}{\pi} \int_{0}^{2\pi} \int_{-1}^{1} \int_{1}^{\infty} \frac{\exp\left[-\frac{R}{2}(\lambda + \mu)\right] \exp\left[-\frac{R}{2}(\lambda - \mu)\right]}{\frac{R}{2}(\lambda - \mu)} \times \frac{R^3}{8} (\lambda^2 - \mu^2) \, d\lambda \, d\mu \, d\phi + \frac{S}{R}$$
$$= -\frac{R^2}{2} \int_{-1}^{1} \int_{1}^{\infty} e^{-R\lambda} (\lambda + \mu) \, d\lambda \, d\mu + \frac{S}{R}$$

```python
Kp = -R**2 / 2 * sp.integrate(sp.exp(-R*lam) * (lam + mu),
    (lam, 1, sp.oo), (mu, -1, 1))
Kp = sp.simplify(Kp)
K = Kp + S/R
K
```

$$-(R+1)e^{-R} + \frac{\left(\frac{R^2}{3} + R + 1\right)e^{-R}}{R}$$

因此，这三个积分为

$$S = \left(1 + R + \frac{R^2}{3}\right)e^{-R},$$
$$J = \left(1 + \frac{1}{R}\right)e^{-2R},$$
$$K = \frac{S}{R} - (1+R)e^{-R}.$$

然后，这些表达式可用于绘制 $\mathrm{H}_2^+$ 的成键态和反键态的势能曲线（图 36.1），其中孤立氢原子的能量取为 $E_{1s} = 0$。

```python
Ep, Em = (J + K) / (1 + S), (J - K) / (1 - S)
```

```python
import numpy as np
import matplotlib.pyplot as plt
Rgrid = np.linspace(1, 8, 1000)
Ep_lam = sp.lambdify(R, Ep, modules='numpy')
Em_lam = sp.lambdify(R, Em, modules='numpy')
Epgrid = Ep_lam(Rgrid)
```

```python
plt.plot(Rgrid, Epgrid)
plt.plot(Rgrid, Em_lam(Rgrid))
plt.ylim(-0.075, 0.1)
plt.xlabel(r'$R / a_0$')
plt.ylabel(r'$E / \mathrm{h}$')
```

## 36 $H_2^+$ 的分子轨道理论

425

![](img/7df614eef1330ce1d9472e5f5f680a70_437_0.png)

图 36.1 通过 LCAO-MO 方法近似的 $H_2^+$ 成键态（黑色）和反键态（灰色）的势能曲线。

我们可以使用 SciPy 的 minimize 函数，通过成键势阱的最小值来估算平衡键长：

```python
from scipy.optimize import minimize
ret = minimize(Ep_lam, 2)           # Initial guess, bond length, R = 2 a_0
ret
```

```
fun: -0.06483099190652034
hess_inv: array([[15.3215901]])
    jac: array([-7.63777643e-06])
message: 'Optimization terminated successfully.'
   nfev: 14
    nit: 6
   njev: 7
  status: 0
 success: True
      x: array([2.49270885])
```

```python
# The bond length is currently in atomic units.
bond_length = ret['x'][0]

# Convert to SI units by multiplying by the Bohr radius, a0.
import scipy.constants
a0 = scipy.constants.value('Bohr radius')
bond_length_pm = bond_length * a0 * 1.e12

print(f'Estimated H2+ bond length: {bond_length_pm:.0f} pm')
```

Estimated H2+ bond length: 132 pm

这与实验值 106 pm 相当吻合。

```python
# For the dissociation energy, we would like to convert from Hartree (Eh) to eV.
from scipy.constants import hbar, c, alpha, e
Eh_in_eV = hbar * c * alpha / a0 / e

De = -Ep_lam(bond_length)
De *= Eh_in_eV
print(f'Estimated H2+ dissociation energy: {De:.1f} eV')
```

Estimated H2+ dissociation energy: 1.8 eV

这与实验值 2.8 eV 相比，吻合度较差。
为了绘制分子波函数，我们需要将 SymPy 表达式转换为在合适的空间坐标网格上的 NumPy 数组。采用以原子核 a 为原点、z 轴沿核间轴的笛卡尔坐标系，电子在 y = 0 平面内到两个原子的距离为

$r_a = \sqrt{x^2 + z^2}, \quad r_b = \sqrt{r_a^2 + R^2 - 2Rz}$

下面的代码将成键（图 36.2）和反键（图 36.3）分子轨道绘制为 Matplotlib 曲面图。

```python
# We would like a convenient variable name for the numerical value
# of the internuclear distance, but don't want to replace the SymPy
# symbol, R, so use R_.
R_ = bond_length
# Create a grid of points in the xz plane.
x = np.linspace(-4, 4, 80)
z = np.linspace(-2.5, 5, 80)
X, Z = np.meshgrid(x, z)
# Calculate the corresponding distances from the origin (at atom a).
r_a = np.sqrt(X**2 + Z**2)
r_b = np.sqrt(r_a**2 + R_**2 - 2*R_*Z)
```

```python
# The coefficients in the LCAO-MO expressions, Psi_+ and Psi_-.
c_p, c_m = 1 / sp.sqrt(2 * (1 + S)), 1 / sp.sqrt(2 * (1 - S))
# SymPy expressions for the basis AOs and the LCAO-MOs.
ra, rb = sp.symbols('r_a r_b', real=True, positive=True)
psia = 1/sp.sqrt(sp.pi) * sp.exp(-ra)
psib = 1/sp.sqrt(sp.pi) * sp.exp(-rb)
Psi_p, Psi_m = c_p * (psia + psib), c_m * (psia - psib)
```

```python
# Turn the SymPy expressions into functions.
Psi_p_lam = sp.lambdify((R, ra, rb), Psi_p)
Psi_m_lam = sp.lambdify((R, ra, rb), Psi_m)
# Calculate the wavefunctions on our grid of electron distances.
```

![](img/7df614eef1330ce1d9472e5f5f680a70_439_0.png)

图 36.2 通过 LCAO-MO 方法近似的 H₂⁺ 成键分子轨道波函数。

![](img/7df614eef1330ce1d9472e5f5f680a70_439_1.png)

图 36.3 通过 LCAO-MO 方法近似的 H₂⁺ 反键分子轨道波函数。

```python
Psi_p_ = Psi_p_lam(R_, r_a, r_b)
Psi_m_ = Psi_m_lam(R_, r_a, r_b)
```

```python
# Plot the bonding MO as a 3D surface.
from mpl_toolkits.mplot3d import Axes3D
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Z, Psi_p_)
# Fix the view (elevation, azimuth) to a suitable orientation.
ax.view_init(20, -20)
```

## 36 $H_2^+$ 的分子轨道理论

```python
# Plot the anti-bonding MO as a 3D surface.
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Z, Psi_m_)
ax.view_init(20, -20)
```

## 37 氦原子电子能量的近似计算

### 37.1 理论

在哈特里原子单位制中，类氦原子能量的哈密顿算符为：

$$\hat{H} = -\frac{1}{2}\nabla_1^2 - \frac{1}{2}\nabla_2^2 - \frac{Z}{r_1} - \frac{Z}{r_2} + \frac{1}{r_{12}},$$

其中五项分别代表：电子1的动能、电子2的动能、电子1与原子核之间的势能（对于He，$Z = 2$）、电子2与原子核之间的势能以及电子-电子排斥能。

即使假设原子核质量无穷大（如我们此处所做），得到的薛定谔方程 $\hat{H}\Psi = E\Psi$ 仍然是一个关于六个空间坐标（两个电子在三维空间中的位置）的二阶微分方程。

由于电子排斥项的存在，该方程没有精确的解析解。该项涉及两个电子的位置，阻碍了波函数的任何良好因式分解，而这种因式分解本可能使微分方程可分离：

$$r_{12} = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2 + (z_1 - z_2)^2}.$$

即使在球极坐标中，

$$r_{12} = \sqrt{r_1^2 + r_2^2 - 2r_1r_2\cos\theta},$$

其中 $\theta$ 是电子位置矢量 $\boldsymbol{r}_1$ 和 $\boldsymbol{r}_2$ 之间的夹角，该问题仍然无法处理，必须使用近似方法。

实验测得He的电子能量为 $E_0 = -2.90372$ 哈特里，因此至少我们有了一个目标值。

### 37.2 尝试1：忽略电子-电子排斥

作为解决此问题的首次尝试，我们可能会想到直接忽略棘手的电子排斥项：

$$\hat{H}' = -\frac{1}{2}\nabla_1^2 - \frac{1}{2}\nabla_2^2 - \frac{Z}{r_1} - \frac{Z}{r_2}.$$

在这种情况下，薛定谔方程是完全可分离的，因为我们可以将波函数因式分解：

$$\Psi'(\mathbf{r}_1, \mathbf{r}_2) = \psi_1(\mathbf{r}_1)\psi_2(\mathbf{r}_2)$$

（假设该空间波函数可以与一个反对称的自旋波函数耦合），并得到两个独立的类氢体系：

$$-\frac{1}{2}\nabla_1^2\psi_1 - \frac{Z}{r_1}\psi_1 = E\psi_1 \text{ and } -\frac{1}{2}\nabla_2^2\psi_2 - \frac{Z}{r_2}\psi_2 = E\psi_2.$$

这个体系*可以*精确求解，得到的函数就是熟悉的类氢原子轨道。因此，基态可以通过将每个电子分配到一个1s轨道来给出，$\psi_{1s}(\mathbf{r}) = (Z^3/\pi)^{1/2}e^{-Zr}$：

$$\Psi'(\mathbf{r}_1, \mathbf{r}_2) = \frac{Z^3}{\pi}e^{-Zr_1}e^{-Zr_2} = \frac{Z^3}{\pi}e^{-Z(r_1+r_2)}.$$

每个1s轨道的能量为 $-Z^2/2$，因此忽略电子排斥时，He的总电子能量预测为：

```python
Z = 2
2 * (-Z**2 / 2)
```

```
-4.0
```

即 $-4$ 哈特里，这与实验值 $-2.90372$ 哈特里相比并不理想：显然，忽略电子排斥引入了很大的误差。

```python
E0, Ebad = -2.90372, -4
print(f'Error in estimate for non-interacting electrons: '
      f'{(E0 - Ebad)/E0 * 100:.2f} %')
```

```
Error in estimate for non-interacting electrons: -37.75 %
```

### 37.3 尝试2：单参数变分法

变分定理向我们保证，我们猜测的任何波函数的能量期望值 $\tilde{E} = \langle E \rangle$ 都不会低于真实的基态能量 $E_0$，一个合理的初始猜测波函数可以是如下形式：

$$\tilde{\Psi}(\mathbf{r}_1, \mathbf{r}_2; \alpha) = \frac{\alpha^3}{\pi} e^{-\alpha(r_1+r_2)} = \tilde{\psi}(\mathbf{r}_1)\tilde{\psi}(\mathbf{r}_2),$$

其中 $\tilde{\psi}(\mathbf{r}_i) = \sqrt{\alpha^3/\pi} e^{-\alpha r_i}$，$\alpha$ 是一个可调参数，我们将通过最小化 $\langle E \rangle = \langle \tilde{\Psi} | \hat{H} | \tilde{\Psi} \rangle$ 来寻找其最优值。为了得到 $\langle E \rangle$ 的表达式，需要计算三个不同的积分：

$$\langle -\frac{1}{2}\nabla_1^2 \rangle = \langle -\frac{1}{2}\nabla_2^2 \rangle,$$
$$\langle -Z/r_1 \rangle = \langle -Z/r_2 \rangle,$$
以及 $\langle 1/r_{12} \rangle$。

前两个积分相对直接。第一个，

$$\langle -\frac{1}{2}\nabla_1^2 \rangle = -\frac{1}{2} \int_{\tau} \tilde{\Psi}^* \nabla_1^2 \tilde{\Psi} \, \mathrm{d}\tau$$
$$= -\frac{1}{2} \left( \int_{\tau_2} \tilde{\psi}(\mathbf{r}_2)^* \tilde{\psi}(\mathbf{r}_2) \, \mathrm{d}\tau_2 \right) \int_{\tau_1} \tilde{\psi}(\mathbf{r}_1)^* \nabla_1^2 \tilde{\psi}(\mathbf{r}_1) \, \mathrm{d}\tau_1$$
$$= -\frac{1}{2} \int_{\tau_1} \tilde{\psi}(\mathbf{r}_1)^* \nabla_1^2 \tilde{\psi}(\mathbf{r}_1) \, \mathrm{d}\tau_1$$
$$= -\frac{1}{2} \int_0^{\infty} \tilde{\psi}(\mathbf{r}_1)^* \nabla_1^2 \tilde{\psi}(\mathbf{r}_1) 4\pi r_1^2 \, \mathrm{d}r_1$$

其中我们在第二行使用了 $\nabla_1$ 算符仅作用于坐标 $\mathbf{r}_1$ 的事实，在第三行使用了 $\tilde{\psi}(\mathbf{r}_2)$ 已归一化的事实。最后，由于 $\tilde{\psi}(\mathbf{r}_1)$ 是球对称的，因此 $\mathrm{d}\tau_1 = 4\pi r_1^2 \, \mathrm{d}r_1$，对电子三维空间坐标的积分简化为对 $r_1$ 的单积分。我们需要

$$\nabla_1^2 \tilde{\psi}(\mathbf{r}_1) = \left[ \frac{\partial^2}{\partial r_1^2} + \frac{2}{r_1} \frac{\partial}{\partial r_1} \right] \tilde{\psi}(\mathbf{r}_1).$$

这里的微积分并不难，但SymPy可以为我们完成：

```python
import sympy as sp
r1 = sp.symbols('r1', positive=True)
Z, alpha = sp.symbols('Z alpha', positive=True, nonzero=True)

psi1 = sp.sqrt(alpha**3 / sp.pi) * sp.exp(-alpha*r1)

# Check the wavefunction is normalized.
4 * sp.pi * sp.integrate(psi1 * psi1 * r1**2, (r1, 0, sp.oo))
```

```python
D2_psi1 = psi1.diff(r1, r1) + 2/r1 * psi1.diff(r1)
```

```python
4 * sp.pi * sp.integrate(-psi1 / 2 * D2_psi1 * r1**2, (r1, 0, sp.oo))
```

$$\frac{\alpha^2}{2}$$

第二个必要的积分在中心势的球对称性下也简化为一维：

$$\langle -Z/r_1 \rangle = \int_0^\infty \tilde{\psi}(r_1)^* \left( -\frac{Z}{r_1} \right) \tilde{\psi}(r_1) 4\pi r_1^2 \, dr_1$$

```python
4 * sp.pi * sp.integrate(psi1 * psi1 * -Z / r1 * r1**2, (r1, 0, sp.oo))
```

$$-Z\alpha$$

不幸的是，我们的运气到此为止。如果能对剩余的电子排斥积分在三个坐标（$r_1$、$r_2$ 和 $\theta$）上进行符号计算就好了：

```python
r2 = sp.symbols('r2', positive=True)
theta = sp.symbols('theta', positive=True)
psi2 = sp.sqrt(alpha**3 / sp.pi) * sp.exp(-alpha*r2)
Psi = (psi1 * psi2).simplify()
8 * sp.pi**2 * sp.integrate(
    Psi * Psi / sp.sqrt(r1**2 + r2**2 - 2*r1*r2*sp.cos(theta)),
    (r1, 0, sp.oo), (r2, 0, sp.oo), (theta, 0, sp.pi)
)
```

$$8\alpha^6 \int_0^\pi \int_0^\infty \int_0^\infty \frac{e^{-2\alpha r_1} e^{-2\alpha r_2}}{\sqrt{r_1^2 - 2r_1 r_2 \cos(\theta) + r_2^2}} \, dr_1 \, dr_2 \, d\theta$$

SymPy返回了一个未计算积分的修改版本，表明它无法取得任何进展。

尽管如此，该积分确实有一个解析解：¹

$$\langle 1/r_{12} \rangle = \frac{5}{8}\alpha$$

> ¹ 该解的推导可在本书配套网站上找到。有关此积分数值计算的详细信息，请参见E21.1(c)。

将这些积分相加得到

$$\tilde{E} = \langle E \rangle = \alpha^2 - 2Z\alpha + \frac{5}{8}\alpha$$

通过求解

$$\frac{d\tilde{E}}{d\alpha} = 2\alpha - \left(2Z - \frac{5}{8}\right) = 0,$$

即 $\alpha = Z - \frac{5}{16}$，可以得到使 $\tilde{E}$ 最小的 $\alpha$ 值。如果将 $\alpha$ 解释为有效核电荷，该表达式表明每个电子对另一个电子的屏蔽量等于 $\frac{5}{16}$ 个电子电荷。

通过将此 $\alpha$ 值代入上述 $\tilde{E}$ 的表达式，可以得到估计能量本身：

```python
def calc_variational_E():
    """Calculate the best variational estimate of the He energy."""
    Z = 2
    alpha = Z - 5/16
    Ebest = alpha**2 - (2*Z*alpha - 5 * alpha / 8)
    return Ebest
Ebest_var = calc_variational_E()
print(Ebest_var)
```

```
-2.84765625
```

这个近似能量 $\tilde{E} = -2.84766$ 哈特里，比真实值 $-2.90372$ 哈特里更接近。

```python
E0 = -2.90372
print(f'Error in variational estimate: {(E0 - Ebest_var)/E0 * 100:.2f} %')
```

```
Error in variational estimate: 1.93 %
```

### 37.4 尝试3：使用最小基组的Hartree–Fock方法

在Hartree–Fock方法中，近似波函数被描述为单电子波函数的适当反对称化乘积，通常被认为是由斯莱特行列式构建的，其中这些波函数的空间部分是某些基函数的线性组合。

对于氦基态的情况，我们可以从一个简单的双电子波函数开始分析：

$$\Psi = \psi(\mathbf{r}_1)\psi(\mathbf{r}_2)\frac{1}{\sqrt{2}}(\alpha_1\beta_2 - \beta_1\alpha_2),$$其中 $\frac{1}{\sqrt{2}}(\alpha_1\beta_2 - \beta_1\alpha_2)$ 是（反对称的）单重态自旋函数。

$\psi(\mathbf{r}_i)$ 最简单的展开级数为：

$$\psi(\mathbf{r}_i) = c_1\phi_1(\mathbf{r}_i) + c_2\phi_2(\mathbf{r}_i),$$

其中基函数是类氢的 1s 和 2s 轨道：

$$\phi_1(\mathbf{r}_i) = \sqrt{\frac{Z^3}{\pi}} \exp(-Zr_i)$$

$$\phi_2(\mathbf{r}_i) = \sqrt{\frac{Z^3}{8\pi}} \left(1 - \frac{Zr_i}{2}\right) \exp(-Zr_i/2)$$

它们的能量分别为 $\epsilon_1 = -Z^2/2$ 和 $\epsilon_2 = -Z^2/8$。

我们需要使用至少两个基函数，因为当改变 $c_1$ 和 $c_2$ 时，$\Psi$ 必须保持归一化：这个最小基组实际上只给了我们一个自由度，我们将通过它来最小化能量的期望值 $\langle E \rangle = \langle \Psi | H | \Psi \rangle$。

为了进行这个简化的 Hartree–Fock 方法，我们需要 $\langle \Psi | H | \Psi \rangle$ 的表达式。首先，我们将哈密顿算符的各项整理如下：

$$\hat{H} = \hat{h}_1 + \hat{h}_2 + \frac{1}{r_{12}}, \quad \text{其中 } \hat{h}_i = -\frac{1}{2}\nabla_i^2 - \frac{Z}{r_i}.$$

单电子部分很简单，因为 $\Psi$ 是相关算符的本征函数，且基函数是正交归一的：

$$\langle \Psi | \hat{h}_1 | \Psi \rangle = 2c_1^2\epsilon_1 = 2c_1^2 \left(-\frac{Z^2}{2}\right)$$

$$\langle \Psi | \hat{h}_2 | \Psi \rangle = 2c_2^2\epsilon_2 = 2c_2^2 \left(-\frac{Z^2}{8}\right)$$

电子排斥部分更复杂，可以预期它由展开表达式两边各项产生的 16 项组成：

$$\langle \psi(\mathbf{r}_1)\psi(\mathbf{r}_2) | \frac{1}{r_{12}} | \psi(\mathbf{r}_1)\psi(\mathbf{r}_2) \rangle = \langle [c_1\phi_1(\mathbf{r}_1) + c_2\phi_2(\mathbf{r}_1)][c_1\phi_1(\mathbf{r}_2) + c_2\phi_2(\mathbf{r}_2)] | \frac{1}{r_{12}} | [c_1\phi_1(\mathbf{r}_1) + c_2\phi_2(\mathbf{r}_1)][c_1\phi_1(\mathbf{r}_2) + c_2\phi_2(\mathbf{r}_2)] \rangle.$$

有一种方便的记法来表示由此公式导出的项。我们写作：

$$\langle pq | rs \rangle = \langle \phi_p(\mathbf{r}_1)\phi_q(\mathbf{r}_2) | \frac{1}{r_{12}} | \phi_r(\mathbf{r}_1)\phi_s(\mathbf{r}_2) \rangle$$

## 37.4 尝试 3：使用最小基组的 Hartree–Fock

这种记法的版本是*物理学家的惯例*：电子由它们在表达式两边的顺序来标识（电子 1 与 $\phi_p$ 和 $\phi_r$ 相关联，电子 2 与 $\phi_q$ 和 $\phi_s$ 相关联，$1/r_{12}$ 算符被隐含但未明确写出）。

有了这个，可以写出：

$$\langle \psi(\mathbf{r}_1)\psi(\mathbf{r}_2)|\frac{1}{r_{12}}|\psi(\mathbf{r}_1)\psi(\mathbf{r}_2)\rangle = c_1^4\langle 11|11\rangle + 4c_1^3c_2\langle 11|12\rangle + 4c_1^2c_2^2\langle 11|22\rangle + 2c_1^2c_2^2\langle 12|12\rangle + 4c_1c_2^3\langle 12|22\rangle + c_2^4\langle 22|22\rangle.$$

对于 $p, q, r, s$ 各自独立等于 1 或 2，有 16 个可能的 $\langle pq|rs\rangle$ 形式的积分。然而，其中几个彼此相等：电子是全同的，因此可以置换电子索引而不改变积分值（例如，$\langle 12|11\rangle = \langle 21|11\rangle$）。此外，由于基函数是实的，左右两边可以交换：$\langle 12|11\rangle = \langle 11|12\rangle$，等等。

积分本身有些棘手，但只需要计算一次。它们的值在下面的代码中给出。

```python
# Define expressions for the 1s and 2s orbital energies.
epsilon1, epsilon2 = -Z**2 / 2, -Z**2 / 8
# Define dictionary of the necessary electron repulsion integrals.
I = {
    '<11|11>': 5 * Z / 8,
    '<11|12>': 4096 * sp.sqrt(2) * Z / 64827,
    '<11|22>': 16 * Z / 729,
    '<12|12>': 17 * Z / 81,
    '<12|22>': 512 * sp.sqrt(2) * Z / 84375,
    '<22|22>': 77 * Z / 512
}
```

```python
# Create a SymPy expression for the energy expectation value, <Psi|H|Psi>.
c1, c2 = sp.symbols('c1 c2', real=True)
Eexpr = (2 * epsilon1 * c1**2 + 2 * epsilon2 * c2**2
         + c1**4 * I['<11|11>'] + 4*c1**3*c2 * I['<11|12>']
         + 2 * (c1*c2)**2 * (2 * I['<11|22>'] + I['<12|12>'])
         + 4 * c1*c2**3 * I['<12|22>'] + c2**4 * I['<22|22>'])

# Turn it into a function that can be used to produce numerical results with NumPy.
E = sp.lambdify((c1, c2), Eexpr.evalf(subs={Z: 2}), 'numpy')
```

有了计算 $\tilde{E} = \langle \Psi|H|\Psi\rangle$ 的函数，就可以将其可视化为展开系数 $c_1$ 和 $c_2$ 的函数。作为这两个坐标的函数，$\tilde{E}$ 可以被视为一个曲面。然而，如前所述，由于波函数必须归一化，我们只对这个曲面上同时位于圆 $c_1^2 + c_2^2 = 1$ 上的点感兴趣。

# 37 氦原子电子能量的近似

```python
import numpy as np
import matplotlib.pyplot as plt

# Create a mesh of (c1, c2) points, each coordinate between cmin and cmax.
cmin, cmax = -1.2, 1.2
c1, c2 = np.linspace(cmin, cmax, 30), np.linspace(cmin, cmax, 30)
C1, C2 = np.meshgrid(c1, c2)

# Calculate the value of <E> for every point on this mesh.
Elandscape = E(C1, C2)
```

```python
# Create a Matplotlib Figure with a 3D projection.
fig = plt.figure()
ax = fig.add_subplot(projection='3d')
# Plot the energy landscape, <E>(c1, c2) as a wireframe surface.
ax.plot_wireframe(C1, C2, Elandscape, color='k', lw=1)

# Also plot a red circle indicating the values of <E> we are interested
# in searching for the minimum amongst.
alpha = np.linspace(0, 2*np.pi, 100)
c1, c2 = np.cos(alpha), np.sin(alpha)
ax.plot(c1, c2, E(c1, c2), c='r', lw=2)
ax.set_xlabel(r'$c_1$')
ax.set_ylabel(r'$c_2$')
ax.set_zlabel(r'$E\,/\mathrm{hartree}$')
ax.view_init(45, 130)
```

![](img/7df614eef1330ce1d9472e5f5f680a70_448_0.png)

SciPy 的 minimize 方法可用于找到所需的最小值。如第 34.3 节所述，该方法有一个参数 constraints，允许用户指定拟合参数必须满足的条件。在这种情况下，约束本身 $c_1^2 + c_2^2 = 1$ 可以表示为一个函数，当满足该等式时返回 0：$f_{con}(c_1, c_2) = c_1^2 + c_2^2 - 1$。它将接收参数作为一个元组，我们称之为 p。

```python
from scipy.optimize import minimize

def con(p):
    c1, c2 = p
    return c1**2 + c2**2 - 1

# The constraint itself must be packed into a dictionary that defines its
# type (equality) and the function that evaluates it.
cons = {'type':'eq', 'fun': con}

# The function, E, expects the parameters to be passed to it as separate
# arguments, so unpack the tuple p with the *p notation; the initial
# guess for the parameters c1 and c0 is (1,0).
res = minimize((lambda p: E(*p)), (1,0), constraints=cons)
res
```

```
fun: -2.823635223051534
jac: array([-3.45336533,  0.68267366])
message: 'Optimization terminated successfully'
nfev: 23
nit: 7
njev: 7
status: 0
success: True
x: array([ 0.98101524, -0.19393065])
```

```python
(c1_best, c2_best), Ebest_HF2 = res['x'], res['fun']
print(f'Optimum parameters: c1 = {c1_best:.3f}, c2 = {c2_best:.3f}')
print(f'Optimized Hartree-Fock energy, E = {Ebest_HF2:.5f} hartree')
print(f'Error in Hartree-Fock estimate: {(E0 - Ebest_HF2)/E0 * 100:.2f} %')
```

```
Optimum parameters: c1 = 0.981, c2 = -0.194
Optimized Hartree-Fock energy, E = -2.82364 hartree
Error in Hartree-Fock estimate: 2.76 %
```

不幸的是，这个最小的 Hartree–Fock 近似比尝试 2 中采用的单参数变分方法略差。

归一化约束也可以通过将参数 $c_1$ 和 $c_2$ 用角度 $\alpha$ 表示来表达：

$(c_1, c_2) = (\cos \alpha, \sin \alpha)$,

（因为 $\cos^2 \alpha + \sin^2 \alpha = 1$），从而将问题简化为一维问题。

```python
def E_1d(alpha):
    c1, c2 = np.cos(alpha), np.sin(alpha)
    return E(c1, c2)
```

## 37 氦原子电子能量的近似

```python
fig = plt.figure()
ax = fig.add_subplot()
alpha = np.linspace(-np.pi/2, np.pi/2, 100)
Ecurve = E_1d(alpha)
ax.plot(alpha, Ecurve)
ax.set_xlabel(r'$\alpha$')
ax.set_ylabel(r'$E\,\mathrm{hartree}$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_450_0.png)

```python
res = minimize(E_1d, 0)
res
```

```
fun: -2.8236352230143815
hess_inv: array([[0.23542635]])
jac: array([3.57627869e-07])
message: 'Optimization terminated successfully.'
nfev: 12
nit: 4
njac: 6
status: 0
success: True
x: array([-0.19516717])
```

这以更少的函数求值得到了相同的结果，并导出了相同的参数：

```python
alpha_best = res['x'][0]
Ebest_HF2 = res['fun']
c1_best, c2_best = np.cos(alpha_best), np.sin(alpha_best)
print(f'Optimum parameters: c1 = {c1_best:.3f}, c2 = {c2_best:.3f}')
print(f'Optimized Hartree-Fock energy, E = {Ebest_HF2:.5f} hartree')
```

Optimum parameters: c1 = 0.981, c2 = -0.194
Optimized Hartree-Fock energy, E = -2.82364 hartree

一种更正式且通用的 Hartree–Fock 方法（即一种可以更轻松地用于更大基组展开的方法）始于 *拉格朗日乘子法*：在同时要求某个函数 $g(c_i)$ 为常数的条件下，最小化一组方程 $f(c_i)$ 关于 $n$ 个参数 $c_i$ 的任务，等同于求解以下方程：

$$\frac{\partial}{\partial c_i} [f(c_i) + \lambda g(c_i)] = 0,$$

其中 $\lambda$ 是一个常数拉格朗日乘子。

事实证明，对于 $f(c_i) = \langle \Psi | H | \Psi \rangle$ 和 $g(c_i) = \langle \psi | \psi \rangle = 1$，这些方程总可以写成矩阵形式，即 *Hartree–Fock 方程*：

$$F(c)c = \epsilon c,$$

其中 $\epsilon$ 是与 $\lambda$ 相关的常数，列向量 $c$ 包含参数 $c_i$，而 *Fock 矩阵* $F(c)$ 的元素取决于 $f(c_i)$ 对 $c_i$ 的导数。例如，在我们一直考虑的双参数情况下，Fock 矩阵的元素为：

$$F_{11}(c) = \epsilon_1 + \langle 11|11 \rangle c_1^2 + 2\langle 11|12 \rangle c_1 c_2 + \langle 12|12 \rangle c_2^2$$
$$F_{12}(c) = \langle 11|12 \rangle c_1^2 + 2\langle 11|22 \rangle c_1 c_2 + \langle 12|22 \rangle c_2^2$$
$$F_{12}(c) = F_{21}(c)$$
$$F_{22}(c) = \epsilon_2 + \langle 12|12 \rangle c_1^2 + 2\langle 12|22 \rangle c_1 c_2 + \langle 22|22 \rangle c_2^2$$

由于 Fock 矩阵依赖于解向量 $c$ 本身，Hartree–Fock 方程不能简单地求逆以得到系数：这是一个非线性问题，通常通过迭代方法求解，如下所示。

首先，对解特征向量进行初始猜测（如上述最小化算法），假设 $c^{(0)} = (1, 0)$。用它来计算 Fock 矩阵的元素 $F^{(1)} = F(c^{(0)})$，并构成方程：

$$F^{(1)}c^{(1)} = \epsilon^{(1)}c^{(1)},$$

这可以用线性代数的常规方法求解：目标是找到 $F^{(1)}$ 的特征向量和特征值，选择最小的特征值，并使用其对应的特征向量作为 $c^{(1)}$；然后我们用 $F^{(2)} = F(c^{(1)})$ 重复此过程，依此类推，希望该过程会收敛到求解非线性 Hartree–Fock 方程的最优系数 $c$。

```python
# From now on, we will deal with numerical values instead of SymPy Symbols.
eps1 = float(epsilon1.evalf(subs={Z: 2}))
eps2 = float(epsilon2.evalf(subs={Z: 2}))
Irep = dict((k, float(v.evalf(subs={Z: 2}))) for k, v in I.items())
```

```python
def Fock(c):
    """Calculate the Fock matrix with coefficient vector, c."""
    c1, c2 = c
    F11 = (eps1 + Irep['<11|11>']*c1**2 + 2* Irep['<11|12>']*c1*c2
            + Irep['<12|12>']*c2**2)
    F12 = Irep['<11|12>']*c1**2 + 2*Irep['<11|22>']*c1*c2 + Irep['<12|22>']*c2**2
    F22 = (eps2 + Irep['<12|12>']*c1**2 + 2*Irep['<12|22>']*c1*c2
            + Irep['<22|22>']*c2**2)
    return np.array(((F11, F12), (F12, F22)))
```

```python
def solve_HF(maxit=20, tol=1.e-5):
    """Solve the Hartree-Fock equation iteratively.

    Returns the optimum energy, coefficients, convergence flag and number
    of iterations performed. If the procedure does not converge to a tolerance
    of tol within maxit iterations, the first two of these will be None.

    """

    # Initial guess of coefficient array.
    c = np.array((1,0))
    converged, nit, epsilon_last = False, 0, None
    while not converged and nit < maxit:
        # Set up the Fock matrix and find its eigenvalues and eigenvectors.
        F = Fock(c)
        vals, vecs = np.linalg.eigh(F)
        # Get the coefficient vector, c, corresponding to the smallest eigenvalue.
        i = np.argmin(vals)
        epsilon, c = vals[i], vecs[:,i]
        # Have we converged on a value for epsilon?
        if nit and abs((epsilon - epsilon_last)/epsilon_last) < tol:
            converged = True
        epsilon_last = epsilon
        nit +=1

    if converged:
        return E(*c), c, True, nit

    # No convergence.
    return None, None, False, nit

Ebest_HF2, c, converged, nit = solve_HF()
if converged:
    print(f'Convergence achieved in {nit} iterations.')
    print(f'Optimum parameters: c1 = {c1_best:.3f}, c2 = {c2_best:.3f}')
    print(f'Optimized Hartree-Fock energy, E = {Ebest_HF2:.5f} hartree')
    print(f'Error in Hartree-Fock estimate: {(E0 - Ebest_HF2)/E0 * 100:.2f} %')
else:
    print(f'Failure to converge after {nit} iterations.')
```

## 37.4 尝试 3：使用最小基组的 Hartree–Fock

Convergence achieved in 10 iterations.
Optimum parameters: c1 = 0.981, c2 = -0.194
Optimized Hartree-Fock energy, E = -2.82364 hartree
Error in Hartree-Fock estimate: 2.76 %

对于包含 $N$ 个函数的基组，Hartree–Fock 方法涉及计算更大一组的积分 $\langle pq|rs\rangle$。然而，这些积分只需计算一次，并可存储起来用于在每次迭代中构建相应的 Fock 矩阵。

## 38 使用 Psi4 和 Python 进行计算化学

Psi4 是一个免费且开源的计算化学软件包，用于计算分子系统的能量、几何结构、振动频率和其他性质。它用 C++ 编写，但附带一个 Python API，使得这些计算可以使用 Python 脚本或 Jupyter Notebook 来执行。
计算化学领域非常广阔，Psi4 是一个成熟的应用程序，具有大量功能；本章将展示一些在简单系统上使用它的例子，以演示 Python 应用程序编程接口（API）——更多细节请读者参阅在线手册。¹

### 38.1 安装 Psi4

项目网站（https://www.psicode.org/）上有关于在不同平台上安装 Psi4 的指南。它也可以作为 Anaconda 软件包的一部分安装（参见 https://anaconda.org/psi4/psi4）。完整安装包括各种数值库，可能占用相当大的磁盘空间。然而，对于本章考虑的简单分子系统，不需要太大的计算能力。

### 38.2 示例

#### E38.1

*优化氨的能量和几何结构*
现代计算机在执行相当精确的简单系统（例如由轻原子（如第一行原子）组成的小分子）的结构和能量计算方面没有问题。本例将考虑氨分子，NH₃。

¹ https://psicode.org/psi4manual/master/index.html.

Python Psi4 API 像任何其他模块一样被导入到工作环境中。这里，我们还将导入 NumPy 和 Matplotlib 以供后续使用。

```python
import psi4
import numpy as np
import matplotlib.pyplot as plt
```

要指定分子，可以提供其原子位置的初始猜测，可以是笛卡尔坐标（.xyz 格式——参见第 15.1.2 节）或作为键和角的“Z-矩阵”。这里，我们使用前者，并选择将氮原子放置在原点。默认情况下，距离以埃为单位。

假设我们对氨的可能结构了解一点（但不多），我们将把三个氢原子分别放置在 x、y 和 z 轴上各 1 Å 处。

```python
# Cartesian (xyz) format for the atom locations.
NH3 = psi4.geometry("""
N 0 0 0
H 1 0 0
H 0 1 0
H 0 0 1
""")
```

或者，几何结构可以用 Z-矩阵表示法指定，它通过距离和角度来定位原子。对于我们猜测的氨结构，一种可能的形式如下所示的四行字符串：

```python
# An alternative is to use a Z-matrix notation:
NH3_Z = psi4.geometry("""
N
H 1 1.0
H 1 1.0 2 90
H 1 1.0 2 90 3 90
""")
```

此字符串的每一行对应一个原子的位置：

- 首先，放置一个氮原子（原子 1）；
- 定位一个氢原子（原子 2），距离它 1.0 Å；
- 原子 3 是另一个氢原子，距离原子 1（N）也是 1.0 Å，并且与初始 N–H 方向成 90 度角；
- 最后，原子 4 也是一个氢原子，与初始 N–H 方向也成 90 度角，并指定二面角为 90 度：由原子 2-1-4 的位置定义的平面与由原子 2-1-3 的位置定义的平面相交成 90 度。

如果我们的目标是在某些进一步的计算中使用氨的结构而不是优化它，我们可以直接从 PubChem 在线数据库读取几何结构。

## 38 使用 Psi4 和 Python 进行计算化学

```python
NH3_pubchem = psi4.geometry('pubchem:ammonia')
```

```
Searching PubChem database for ammonia (single best match returned)
Found 1 result(s)
```

（我们稍后将用此来评估我们自己的几何优化效果如何。）
利用我们对氨分子结构的初始猜测，我们可以检查其几何构型。

```python
# NH3.geometry() 返回一个 Psi4 Matrix 对象：将其转换为常规的 NumPy 数组。
arr = NH3.geometry().to_array()
arr
```

```
array([[-0.15818758,  0.11185551,  0.        ],
       [ 1.17805058,  0.11185551, -1.33623816],
       [ 1.17805058,  0.11185551,  1.33623816],
       [-0.15818758, -1.77787062,  0.        ]])
```

Psi4 执行了一些变换，将我们的氨分子置于其认为的标准取向，并将距离转换为原子单位，但在此阶段，初始猜测的键长保持不变。验证这一点的一种方法是计算成键原子之间的距离。将原子位置数组 `arr` 的每一行视为一个向量，这可以通过计算位置向量对之间的差值，并使用 `linalg.norm` 确定其大小来实现。我们需要在此处设置参数 `axis=1`，以返回差异矩阵每一行的大小：

```python
# 距离的原子单位是玻尔，约等于 0.53 Å：
bohr2angstroms = 0.52917720859

def get_bond_lengths(arr):
    """返回三个 N-H 键的长度（单位：埃）。"""
    # 将键长计算为氮原子 (arr[0]) 与氢原子 (arr[1:]) 之间的距离。
    return np.linalg.norm(arr[1:] - arr[0], axis=1) * bohr2angstroms

get_bond_lengths(arr)
```

```
array([1., 1., 1.])    # 所有键长均为 1 埃，如前所定义
```

要计算分子的能量（在此几何构型下，我们理解其偏离了平衡态），我们需要选择一种方法和一个基组。Psi4 提供了广泛的计算方法和基组；这里，我们将使用其中几种。
首先，使用最小的 STO-3G 基组（参见示例 E34.2）进行基本的 Hartree–Fock 自洽场（HF-SCF）计算，调用 `psi4.energy` 将产生大量输出，包括我们感兴趣的部分：

```python
E = psi4.energy('scf/STO-3g', molecule=NH3)
```

```
...
@DF-RHF Final Energy:   -55.42943171301930

    => Energetics <=

    Nuclear Repulsion Energy =        12.2352758064124174
    One-Electron Energy =            -99.3203090257318024
    Two-Electron Energy =             31.6556015063000871
    Total Energy =                    -55.4294317130192979

Computation Completed
...
```

现在，我们将使用相同的方法和基组来优化几何构型。调用 `psi4.optimize` 的函数再次产生大量信息性输出；最重要的部分如下所示。

```python
E = psi4.optimize('scf/STO-3g', molecule=NH3)
```

```
...
Writing optimization data to binary file.
    Final energy is    -55.4555640683953
    Final (previous) structure:
    Cartesian Geometry (in Angstrom)
        N   -0.0617550981    0.0436674486    0.0000000000
        H    0.5575118462    0.1817099879   -0.8144885754
        H    0.5575118462    0.1817099879    0.8144885754
        H   -0.2569767292   -0.9701508019    0.0000000000

-55.45556406839534

    Saving final (previous) structure.
    Cleaning optimization helper files.
    ------------------------------
    OPTKING Finished Execution
    ------------------------------

    Final optimized geometry and variables:
    Molecular point group: cs
    Full point group: C3v

    Geometry (in Angstrom), charge = 0, multiplicity = 1:

    N        -0.061755098302    0.043667448780    0.000000000000
    H         0.557511848378    0.181709988575   -0.814488578604
    H         0.557511848378    0.181709988575    0.814488578604
    H        -0.256976730255   -0.970150805711    0.000000000000
```

通过调整原子的相对位置，优化将能量从 −55.429 降低到 −55.456 哈特里：

```python
arr_opt = NH3.geometry().to_array()
arr_opt
```

```
array([[-0.11670022,  0.08251952,  0.        ],
       [ 1.05354471,  0.34338211, -1.53916035],
       [ 1.05354471,  0.34338211,  1.53916035],
       [-0.48561564, -1.83331932,  0.        ]])
```

```python
# 打印优化几何构型中的三个键长。
get_bond_lengths(arr_opt)
```

```
array([1.03244319, 1.03244319, 1.03244319])
```

将其与之前从 PubChem 检索到的参考结构进行比较会很有帮助：

```python
arr_pubchem = NH3_pubchem.geometry().to_array()
get_bond_lengths(arr_pubchem)
```

```
array([1.01900071, 1.01902404, 1.01900415])
```

这表明 scf/STO-3g 优化的键长有点过长（1.032 Å 对比 1.019 Å），但考虑到基组的简单性，我们的结果还不算太差。我们还可以比较 H–N–H 键角：

```python
def get_bond_angle(arr):
    """返回 H-N-H 键角（单位：度）。"""
    NH1 = arr[1] - arr[0]
    NH2 = arr[2] - arr[0]
    rNH1 = np.linalg.norm(NH1)
    rNH2 = np.linalg.norm(NH2)
    # 根据 a.b = |a||b|cos(theta) 计算向量 a 和 b 之间的夹角
    return np.degrees(np.arccos(NH1 @ NH2 / rNH1 / rNH2))

print(f'Initialised H-N-H bond angle: {get_bond_angle(arr):.2f} deg')
print(f'scf/STO-3g H-N-H bond angle: {get_bond_angle(arr_opt):.2f} deg')
print(f'Reference H-N-H bond angle: {get_bond_angle(arr_pubchem):.2f} deg')
```

```
Initialised H-N-H bond angle: 90.00 deg
scf/STO-3g H-N-H bond angle: 104.16 deg
Reference H-N-H bond angle: 106.00 deg
```

键长、键角和转动常数是如此常用的量，以至于有专门的方法来输出它们：

### 38.2 示例

```python
NH3.print_bond_angles()
```

```
Removing binary optimization data file.
Cleaning optimization helper files.
Bond Angles (degrees)

Angle 2-1-3: 104.165
Angle 2-1-4: 104.165
Angle 3-1-4: 104.165
Angle 1-2-3: 37.918
Angle 1-2-4: 37.918
Angle 3-2-4: 60.000
Angle 1-3-2: 37.918
Angle 1-3-4: 37.918
Angle 2-3-4: 60.000
Angle 1-4-2: 37.918
Angle 1-4-3: 37.918
Angle 2-4-3: 60.000
```

```python
NH3.print_distances()
```

```
Interatomic Distances (Angstroms)

Distance 1 to 2 1.032
Distance 1 to 3 1.032
Distance 1 to 4 1.032
Distance 2 to 3 1.629
Distance 2 to 4 1.629
Distance 3 to 4 1.629
```

```python
NH3.print_rotational_constants()
```

```
Removing binary optimization data file.
Cleaning optimization helper files.
Rotational constants: A = 9.42676 B = 9.42676 C = 6.30349 [cm^-1]
Rotational constants: A = 282607.23955 B = 282607.23954 C = 188974.00596 [MHz]
```

最后，在本例中，我们将比较使用不同基组计算的能量。² 对于每次优化，通过在调用 `psi4.optimize` 时设置参数 `return_wfn=True`，可以返回计算出的波函数以及能量。此波函数对象存储了所用基组的引用以及该基组中的函数数量，可以通过调用 `wfn.basisset().nbf()` 来获取。

² 计算化学中使用的各种基组的描述超出了本书的范围。

![](img/7df614eef1330ce1d9472e5f5f680a70_460_0.png)

图 38.1 不同基组大小下氨的优化能量。

```python
basis_sets = ['STO-3g', '3-21G', '6-31G', '6-31G(d)', '6-311g(d)',
             'cc-pvdz', '6-311++G(d,p)']
```

```python
# 每个基组计算的能量和使用的基函数数量。
E, nbf = {}, {}
# N-H 键长和 H-N-H 键角。
r, theta = {}, {}
for basis in basis_sets:
    # 原子位置的笛卡尔 (xyz) 格式。
    NH3 = psi4.geometry("""
    N 0 0 0
    H 1.1 0 0
    H 0 1.1 0
    H 0 0 1.1
    """)
    E[basis], wfn = psi4.optimize(f'scf/{basis}', molecule=NH3, return_wfn=True)
    arr = NH3.geometry().to_array()
    r[basis] = get_bond_lengths(arr)[0]
    theta[basis] = get_bond_angle(arr)
    nbf[basis] = wfn.basisset().nbf()
```

```python
plt.scatter(nbf.values(), E.values())
plt.ylabel(r'$E /E_\mathrm{h}$')
plt.xlabel(r'Number of basis set functions')
for label, x, y in zip(basis_sets, nbf.values(), E.values()):
    plt.annotate(label, (x, y), ha='center', va='bottom')
```

结果图如图 38.1 所示。

#### E38.2

##### 乙炔的振动模式

在本示例中，我们将使用 Psi4 分析乙炔分子（C₂H₂）的振动。首先，导入一些库：

```python
import psi4
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

现在，使用合适的方法和基组，猜测并优化该分子的几何结构。

```python
# 初始猜测原子位置的笛卡尔（xyz）格式。
C2H2 = psi4.geometry("""
C -0.6 0 0
C  0.6 0 0
H -1.5 0 0
H  1.5 0 0
""")

# 优化几何结构。
E = psi4.optimize('scf/cc-pvdz', molecule=C2H2)
```

```python
print(f'Energy = {E} Eh')
print(f'Point group:', C2H2.get_full_point_group())
C2H2.print_distances()
C2H2.print_bond_angles()
C2H2.print_rotational_constants()
```

```
Energy = -76.82593102771146 Eh
Point group: D_inf_h

Interatomic Distances (Angstroms)

Distance 1 to 2 1.192
Distance 1 to 3 1.064
Distance 1 to 4 2.255
Distance 2 to 3 2.255
Distance 2 to 4 1.064
Distance 3 to 4 3.319

Bond Angles (degrees)

Angle 2-1-3:  180.000
Angle 2-1-4:    0.000
Angle 3-1-4:  180.000
Angle 1-2-3:    0.000
Angle 1-2-4:  180.000
Angle 3-2-4:  180.000
Angle 1-3-2:    0.000
Angle 1-3-4: 0.000
Angle 2-3-4: 0.000
Angle 1-4-2: 0.000
Angle 1-4-3: 0.000
Angle 2-4-3: 0.000

Rotational constants: A = *********  B = 1.19785  C = 1.19785 [cm^-1]
Rotational constants: A = *********  B = 35910.57745  C = 35910.57745 [MHz]
```

这看起来是正确的：有用的 NIST 计算化学比较与基准数据库给出的值为 $r_{CC} = 1.203$ Å 和 $r_{CH} = 1.063$ Å。$C_2H_2$ 是线性的，因此旋转常数 $A$ 未定义，且 $B = C$。

函数 `psi4.frequencies` 计算谐振振动频率（以及其他分子性质）。会输出大量信息，计算完成后可以通过检查波函数字典 `wfn.frequency_analysis` 来获取。为了可视化简正模式，我们还可以指示 Psi4 写入一个 MOLDEN 格式的文件，以便稍后读取并生成交互式图像。

```python
# 我们希望稍后可视化简正模式，因此将 normal_modes_write
# 标志设置为 True 以写入 MOLDEN 格式的文件。
psi4.set_options({"normal_modes_write": True})
# 文件将具有后缀扩展名 .molden_normal_modes；此处设置文件名
# 前缀。
psi4.set_options({"writer_file_label":"C2H2"})

E, wfn = psi4.frequencies('scf/cc-pvdz', molecule=C2H2, return_wfn=True)
```

```python
vibinfo = wfn.frequency_analysis
```

返回的 `vibinfo` 字典包含有关频率分析的大量信息，包括以下内容，通过字符串键标识：

- 'TRV'：运动类型：'TR' 表示平动和转动，'V' 表示振动；
- 'gamma'：定义振动对称性的不可约表示（"irrep"）；
- 'omega'：以波数（$cm^{-1}$）表示的振动频率；
- 'IR_intensity'：振动的红外强度，单位为 $km\ mol^{-1}$；
- 'degeneracy'：运动的简并度。

例如：

```python
vibinfo['TRV'], vibinfo['gamma'], vibinfo['omega']
```

```
(Datum(numeric=False, label='translation/rotation/vibration', units='',
       data=['TR', 'TR', 'TR', 'TR', 'TR', 'V', 'V', 'V', 'V', 'V', 'V', 'V'],
       comment='', doi=None, glossary=''),
Datum(numeric=False, label='irreducible representation', units='',
    data=[None, None, None, None, None, 'B2g', 'B1g', 'B1u', 'B2u', 'Ag',
          'B3u', 'Ag'], comment='', doi=None, glossary=''),
Datum(numeric=True, label='frequency', units='cm^-1',
    data=array([0.00000000e+00+4.02168548e-05j, 0.00000000e+00+2.40321176e-05j,
               5.66713514e-06+0.00000000e+00j, 1.09034203e-05+0.00000000e+00j,
               1.15021755e-05+0.00000000e+00j, 7.81951585e+02+0.00000000e+00j,
               7.81951586e+02+0.00000000e+00j, 8.65090961e+02+0.00000000e+00j,
               8.65090961e+02+0.00000000e+00j, 2.22468544e+03+0.00000000e+00j,
               3.57868554e+03+0.00000000e+00j, 3.69109164e+03+0.00000000e+00j]),
    comment='', doi=None, glossary=''))
```

这里有几点需要注意。首先，返回的不可约表示是 D2h 点群的，而不是 D∞h 的：事实证明，这是进行计算以避免与“缺失”的转动自由度（绕核间轴）相关的动能算符中数值问题的最佳方式。我们稍后可以将它们与正确的 D∞h 不可约表示关联起来（见表 38.2）。

其次，频率波数以复数形式返回：然而，由于我们接近平衡几何结构，虚部很小或为零，因此我们将这些转换为实数值。（相比之下，原子在反应过渡态的构型将对应于势能面上的鞍点，并通过有效负的力常数导致频率出现虚部分量：它们不是被拉回平衡结构，而是被推向产物分子中的新构型。）

最后，正如对线性分子所预期的那样，有五个平动和转动运动；由于我们对这些不太感兴趣，可以使用名为 psi4.driver.qcdb.vib.filter_nonvib 的方法将它们过滤掉：

```python
vibonly = psi4.driver.qcdb.vib.filter_nonvib(vibinfo)
```

将相关的字典数据打包到 pandas DataFrame 中会很方便：

```python
import pandas as pd
d = {k: vibonly[k].data for k in ('gamma', 'degeneracy', 'omega', 'IR_intensity')}
vibs_df = pd.DataFrame(d)
# 将频率转换为实数数据类型。
vibs_df['omega'] = vibs_df['omega'].values.real
vibs_df
```

| gamma | degeneracy | omega | IR_intensity |
|---|---|---|---|
| B2g | 2 | 781.951585 | 1.621856e-15 |
| B1g | 2 | 781.951586 | 1.053937e-15 |
| B1u | 2 | 865.090961 | 9.504694e+01 |
| B2u | 2 | 865.090961 | 9.504694e+01 |
| Ag | 1 | 2224.685440 | 2.388628e-17 |
| B3u | 1 | 3578.685545 | 1.042737e+02 |
| Ag | 1 | 3691.091645 | 8.240972e-17 |

表 38.1 乙炔（C₂H₂）简正模式振动频率的计算值和基准值

| 对称性 | 计算值 /cm⁻¹ | 基准值 /cm⁻¹ |
| :--- | :--- | :--- |
| Π_g | 782 | 612 |
| Π_u | 865 | 730 |
| Σ_g⁺ | 2,225 | 1,974 |
| Σ_u⁺ | 3,579 | 3,289 |
| Σ_g⁺ | 3,691 | 3,374 |

2: 简正模式 (782.0 cm^-1)

![](img/7df614eef1330ce1d9472e5f5f680a70_464_0.png)

选择：1: 简正模式 (782.0 cm^-1)
2: 简正模式 (782.0 cm^-1)
3: 简正模式 (865.1 cm^-1)
4: 简正模式 (865.1 cm^-1)
5: 简正模式 (2224.7 cm^-1)

图 38.2 由 fortecubeview 提供的用于可视化分子简正模式的交互式小部件。

红外非活性模式（具有中心对称性）的强度非常低，正如预期的那样。在像乙炔这样的中心对称分子中，这些模式将是拉曼活性的。D2h 不可约表示与 D∞h 的对应关系如下表所示（针对我们计算中使用的轴方向），该表将我们的频率与基准值进行了比较（表 38.1）。

fortecubeview 包可用于通过读取之前创建的 .molden_normal_modes 文件来可视化简正模式。此文件将包含一些标识数字，因此请检查 Notebook 目录以了解其名称。在 Jupyter Notebook 中，会出现一个下拉菜单，从中可以选择感兴趣的模式（图 38.2）。

```python
import fortecubeview
# 检查目录，这是我们的 MOLDEN 简正模式文件的文件名。
fortecubeview.vib('C2H2.40259.molden_normal_modes')
```

#### E38.3

##### 可视化水分子的分子轨道和能量

Psi4 可以计算分子轨道能量和波函数，这些可以使用合适的查看器进行可视化。在本示例中，我们将优化水分子的几何结构，输出其轨道能量，并使用 `fortecubeview` 库可视化 HOMO 和 LUMO。

```python
import psi4
import numpy as np
import matplotlib.pyplot as plt
import fortecubeview
```

```python
# 初始猜测原子位置的 Z-矩阵格式。
H2O = psi4.geometry("""
O
H 1 1.0
H 1 1.0 2 100
""")

# 优化几何结构。
E, wfn = psi4.optimize('scf/cc-pvdz', molecule=H2O, return_wfn=True)
```

```
...

Final optimized geometry and variables:
    Molecular point group: c2v
    Full point group: C2v

    Geometry (in Angstrom), charge = 0, multiplicity = 1:

    O
    H        1   0.946220
    H        1   0.946220   2   104.629204
```

`fortecubeview` 可用于查看分子的几何结构（图 38.3）

```python
fortecubeview.geom(molecule=H2O)
```

```python
# 打印计算出的能量（单位为 hartree）。
wfn.print_energies()
```

```python
# 打印有关分子轨道的信息。
wfn.print_orbitals()
```

H₂O 有 10 个电子，因此最低的五个分子轨道是双占据的。轨道通过其对称性不可约表示进行标记，前面是每个不可约表示的连续索引号。

## 38 使用 Psi4 和 Python 进行计算化学

![](img/7df614eef1330ce1d9472e5f5f680a70_466_0.png)

图 38.3 水分子的优化几何结构。

![](img/7df614eef1330ce1d9472e5f5f680a70_466_1.png)

图 38.4 水分子的最高占据分子轨道（HOMO）。

为了可视化轨道，我们需要输出一组立方体文件，这些文件描述了电子密度和波函数值随三维空间的变化。在这里，我们将指示 Psi4 将它们保存到名为 `H2O-cubes` 的目录中（该目录必须存在！）。我们并不特别想计算*所有*轨道的这些文件，因此下面使用选项 `'CUBEPROP_ORBITALS'` 来指定它们。

```
psi4.set_options({"writer_file_label":"H2O"})
psi4.set_options({
    'CUBEPROP_TASKS': ['ORBITALS', 'DENSITY'],
    'CUBEPROP_ORBITALS': [5, 6],       # HOMO, LUMO
    'CUBEPROP_FILEPATH': 'H2O-cubes'
})
psi4.cubeprop(wfn)
```

`fortecubeview.plot` 函数可用于渲染描绘分子轨道波函数和电子密度的三维图像。它将检查提供的文件路径中的立方体文件，并在提供的相对阈值级别（`sumlevel`，默认为 0.85）处绘制等值面。这里，我们对最高占据和最低未占据分子轨道（图 38.4 和 38.5）执行此操作。

MO 6a (4-A1)

![](img/7df614eef1330ce1d9472e5f5f680a70_467_0.png)

图 38.5 水分子的最低未占据分子轨道（LUMO）。

```
# Possible color schemes are 'emory', 'national', 'bright', 'electron', 'wow'.
# Set the opacity to some value less than 1 to "see through" the isolevel contours.
fortecubeview.plot(path='H2O-cubes', width=500, height=500, colorscheme='emory',
                   sumlevel=0.7, opacity=0.7)
```

### 38.3 练习

**P38.1** 使用 Psi4 优化 N2 和 F2 分子的键长。将创建的波函数对象存储为 `wfn`，并使用它绘制分子轨道能级图。能级顺序是否符合预期？使用 `fortecubeview` 可视化轨道。

*提示：* 对于此练习，`'b3lyp/cc-pvdz'` 方法和基组将是一个不错的选择。计算得到的能级的对称性标签可以通过以下方式获得：

```
molecule.irrep_labels()
```

表 38.2 $D_{\infty h}$ 点群某些不可约表示向 $D_{2h}$ 的对称性降低

| $D_{\infty h}$ | $D_{2h}$ |
| :--- | :--- |
| $\sigma_g$ | $A_g$ |
| $\sigma_u$ | $B_{1u}$ |
| $\pi_g$ | $B_{2g} + B_{3g}$ |
| $\pi_u$ | $B_{2u} + B_{3u}$ |

这些将是 $D_{2h}$ 点群的标签，但可以使用表 38.2 与正确的 $D_{\infty h}$ 群的标签对应起来（其他对称性不重要）（表 38.2）。

这些分子是闭壳层的，因此我们可以检查 `wfn` 以获取，例如，仅 $\alpha$ 电子的能级列表：

```
wfn.epsilon_a().to_array()
```

这将返回一个数组元组，每个数组按相同顺序对应于 `molecule.irrep_labels()` 返回的每个不可约表示。

## 39 原子结构

### 39.1 单电子原子

一个核电荷为 Z 的单电子（类氢）原子可以用哈密顿算符描述

$$\hat{H} = -\frac{\hbar^2}{2\mu}\nabla^2 - \frac{Ze^2}{4\pi\epsilon_0 r}$$

其中 $r$ 是电子-核距离，而

$$\mu = \frac{m_N m_e}{m_N + m_e}$$

是核-电子对的*约化质量*。注意 $\mu \approx m_e$，因为质量为 $m_N$ 的原子核比电子（质量 $m_e$）重得多。以这种方式书写哈密顿量，我们将原子作为一个整体的运动与其内部结构（原子核和电子围绕其共同质心的相对位置）分离开来。拉普拉斯算符 $\nabla^2$ 最好用球极坐标 $r$、$\theta$ 和 $\phi$ 表示：

$$\nabla^2 = \frac{1}{r}\frac{\partial^2}{\partial r^2}r + \frac{1}{r^2 \sin \theta}\frac{\partial}{\partial \theta}\left(\sin \theta \frac{\partial}{\partial \theta}\right) + \frac{1}{r^2 \sin^2 \theta}\frac{\partial^2}{\partial \phi^2}$$

#### 39.1.1 求解薛定谔方程

由方程 39.1 得到的薛定谔方程 $\hat{H}\psi = E\psi$ 可以通过将波函数 $\psi(r, \theta, \phi)$ 分解为径向部分 $R(r)$ 和角度部分 $Y(\theta, \phi)$ 来进一步分离变量：

$$-\frac{\hbar^2}{2\mu r}\frac{\partial^2}{\partial r^2}rR - \frac{Ze^2}{4\pi\epsilon_0 r}R + \frac{l(l+1)\hbar^2}{2\mu r^2}R = ER$$
$$\frac{1}{\sin \theta}\frac{\partial}{\partial \theta}\left(\sin \theta \frac{\partial Y}{\partial \theta}\right) + \frac{1}{\sin^2 \theta}\frac{\partial^2 Y}{\partial \phi^2} = -l(l+1)Y$$

这些方程可以精确求解，得到的波函数 $\psi = R(r)Y(\theta, \phi)$ 就是单电子*原子轨道*。角度波函数 $Y_{l,m_l}$ 是*球谐函数*，用量子数 $l$ 和 $m_l$ 描述。前几个如下所示：

$$Y_{0,0} = \frac{1}{2\sqrt{\pi}}$$
$$Y_{1,0} = \frac{1}{2}\sqrt{\frac{3}{\pi}} \cos \theta$$
$$Y_{1,\pm 1} = \mp \frac{1}{2}\sqrt{\frac{3}{2\pi}} \sin \theta e^{\pm i\phi}$$
$$Y_{2,0} = \frac{1}{4}\sqrt{\frac{5}{\pi}} (3 \cos^2 \theta - 1)$$
$$Y_{2,\pm 1} = \mp \frac{1}{2}\sqrt{\frac{15}{2\pi}} \sin \theta \cos \theta e^{\pm i\phi}$$
$$Y_{2,\pm 2} = \frac{1}{4}\sqrt{\frac{15}{2\pi}} \sin^2 \theta e^{\pm 2i\phi}$$

径向波函数用量子数 $n$ 和 $l$ 定义，最好通过取以下无量纲形式来表示：

$$\rho = \frac{2Z}{na}r, \quad \text{其中 } a = \frac{m_e}{\mu}a_0 \text{ 且 } a_0 = \frac{4\pi \epsilon_0 \hbar^2}{m_e e^2} \approx 52.9 \text{ pm}$$

是*玻尔半径*。使用此坐标，径向波函数的形式为：

$$R(\rho) = N_{n,l} \rho^l L_{n-l-1}^{(2l+1)}(\rho) e^{-\rho/2},$$

其中 $L_{n-l-1}^{(2l+1)}(\rho)$ 是 $n-l-1$ 次 $2l+1$ 阶的*连带拉盖尔多项式*，而

$$N_{n,l} = \sqrt{\left(\frac{2Z}{na}\right)^3 \frac{(n-l-1)!}{2n(n+l)!}}$$

是一个归一化常数，其选择使得

$$\int_0^\infty |R_{n,l}(r)|^2 r^2 \, dr = 1.$$

前几个径向波函数是：

$$R_{1,0} = N_{1,0} e^{-\rho/2},$$
$$R_{2,0} = N_{2,0} (2 - \rho) e^{-\rho/2},$$
$$R_{2,1} = N_{2,1} \rho e^{-\rho/2}.$$

与 $\psi$ 相关的能量是：

$$E_n = -\frac{\mu Z^2 e^4}{32\pi^2 \epsilon_0^2 \hbar^2 n^2} = R_\infty hc \left(\frac{Z}{n}\right)^2 \left(\frac{\mu}{m_e}\right),$$

其中里德伯常数（以波数表示），

$$R_\infty = \frac{m_e e^4}{8 \epsilon_0^2 h^3 c} \approx 109\,737.316 \text{ cm}^{-1}.$$

#### 39.1.2 径向波函数和分布函数

SciPy 提供了一个函数 `assoc_laguerre`，用于计算连带拉盖尔函数，可以直接用于计算径向波函数，进而计算类氢原子的径向分布函数（rdfs），即 $r^2|R(r)|^2$。

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.constants import m_e, m_p, epsilon_0, hbar, e
from scipy.special import assoc_laguerre
factorial = np.math.factorial
# The Bohr radius, m
a_0 = 4 * np.pi * epsilon_0 * hbar**2 / m_e / e**2
```

在这些导入和定义之后，我们将定义一个函数来计算原子的径向波函数 $R_{n,l}(r)$。$r$ 可以是单个核-电子距离，也可以是此类距离值的数组。

```
def get_R(r, n, el, Z, mu):
    """Return the radial part of the hydrogenic wavefunction at r.

    The wavefunction is that defined by principal quantum number n and
    azimuthal quantum number el for an atom with charge number Z and reduced
    mass mu = m_e.m_N/(m_e + m_N).

    """
    a = m_e / mu * a_0
    f = 2 * Z / n / a
    rho = f * r
    # Normalization constant.
    N = np.sqrt(f**3 * factorial(n - el - 1) / 2 / n /factorial(n + el))
    # The appropriate associated Laguerre polynomial function.
    L = assoc_laguerre(rho, n - el - 1, 2 * el + 1)
    return N * rho**el * L * np.exp(-rho/2)
```

径向分布函数的编码很直接：

```
def get_rdf(r, R):
    """Return the radial distribution function for R(r) at r."""
    return (r * R)**2
```

可能还需要一个函数，根据给定的 $n$ 和 $l$ 返回常规的原子轨道标签：

```python
def get_orbital_label(n, el):
    """
    Return the label (1s, 2s, ...) for an atomic orbital given by n, el.
    """
    return '{:}{:1s}'.format(n, 'spdfg'[el])
```

为了比较不同原子状态的波函数，我们将定义一个函数，为一系列 $n$ 和 $l$ 值预先计算它们：

```python
def get_R_and_P(r, Z, mu, nmax=3):
    """
    Return a dictionary of radial wavefunctions, R, and radial distribution
    functions, P, for all valid values of quantum numbers l and n <= nmax.
    r is the nucleus-electron distance or array of distances, Z the charge
    nucleus charge number and mu the electron-nucleus reduced mass.

    The returned dictionaries are keyed by atomic orbital label: 1s, 2s, ...

    """

    R, P = {}, {}
    for n in range(1, nmax+1):
        for el in range(0, n):
            orbital_label = get_orbital_label(n, el)
            R[orbital_label] = get_R(r, n, el, Z, mu)
            P[orbital_label] = get_rdf(r, R[orbital_label])
    return R, P
```

首先，我们将绘制 1s、2s 和 3s 轨道波函数及其径向分布函数的比较图（图 39.1）。

```python
def compare_s_orbitals():
    """Plot the wavefunctions and rdfs for 1s, 2s and 3s orbitals."""

    fig, ax = plt.subplots(nrows=2, ncols=1)
    ax_psi, ax_rdf = ax
    for ao in ('1s', '2s', '3s'):
        ax_psi.plot(r, R[ao], label=ao)
        ax_rdf.plot(r, P[ao], label=ao)

    # A thin (1 pt) black line at y=0, separating positive and negative values.
    ax_psi.axhline(lw=1, c='k')
    ax_psi.set_xlim(0, rmax)
    ax_psi.set_yticks([])
    ax_psi.set_title('Wavefunctions')
    ax_psi.set_xlabel(r'$r$ /m')
    ax_psi.legend()

    ax_rdf.set_xlim(0, rmax)
    ax_rdf.set_ylim(0)
    ax_rdf.set_yticks([])
    ax_rdf.set_xlabel(r'$r$ /m')
    ax_rdf.set_title('Radial Distribution Functions')
    ax_rdf.legend()

    plt.show()
```

### 39.1 单电子原子

##### 波函数

![](img/7df614eef1330ce1d9472e5f5f680a70_473_0.png)

##### 径向分布函数

![](img/7df614eef1330ce1d9472e5f5f680a70_473_1.png)

图 39.1 1s、2s 和 3s 轨道的比较。

```python
# Maximum distance from nucleus to consider, in m
rmax = 1.4e-9
r = np.linspace(0, rmax, 1000)
Z, mu = 1, m_e * m_p / (m_e + m_p)
R, P = get_R_and_P(r, Z, mu)

compare_s_orbitals()
```

类似地，可以比较三个 $n = 3$ 轨道（图 39.2）：

```python
def compare_3el_orbitals():
    fig, ax = plt.subplots(nrows=2, ncols=1)
    ax_psi, ax_rdf = ax
    for ao in ('3s', '3p', '3d'):
        ax_psi.plot(r, R[ao], label=ao)
        ax_rdf.plot(r, P[ao], label=ao)

    # A thin (1 pt) black line at y=0.
    ax_psi.axhline(lw=1, c='k')
    ax_psi.set_xlim(0, rmax)
    ax_psi.set_xlabel(r'$r$ /m')
    ax_psi.set_yticks([])
    ax_psi.set_title('Wavefunctions')
    ax_psi.legend()

    ax_rdf.set_xlim(0, rmax)
    ax_rdf.set_xlabel(r'$r$ /m')
    ax_rdf.set_ylim(0)
    ax_rdf.set_yticks([])
    ax_rdf.set_title('Radial Distribution Functions')
    ax_rdf.legend()

    plt.show()

compare_3el_orbitals()
```

## 39 原子结构

##### 波函数

![](img/7df614eef1330ce1d9472e5f5f680a70_474_0.png)

##### 径向分布函数

![](img/7df614eef1330ce1d9472e5f5f680a70_474_1.png)

图 39.2 3s、3p 和 3d 轨道的比较。

最后，比较氢原子和 He$^+$ 离子的径向波函数和分布函数（图 39.3）：

```python
def compare_H_and_Heplus():
    fig, ax = plt.subplots(nrows=2, ncols=1)
    ax_psi, ax_rdf = ax

    ax_psi.plot(r, R_H['1s'], label='H (1s)')
    ax_psi.plot(r, R_He['1s'], label=r'He$^+$ (1s)')
    ax_psi.set_xlim(0, rmax)
    ax_psi.set_xlabel(r'$r$ /m')
    ax_psi.set_yticks([])
    ax_psi.set_title('Wavefunctions')
    ax_psi.legend()

    ax_rdf.plot(r, P_H['1s'], label='H (1s)')
    ax_rdf.plot(r, P_He['1s'], label=r'He$^+$ (1s)')
    ax_rdf.set_xlim(0, rmax)
    ax_rdf.set_xlabel(r'$r$ /m')
    ax_rdf.set_yticks([])
    ax_rdf.set_title('Radial Distribution Functions')
    ax_rdf.legend()

    plt.tight_layout()
    plt.show()
```

```python
rmax = 0.2e-9
r = np.linspace(0, rmax, 1000)

Z, mu = 1, m_e * m_p / (m_e + m_p)
R_H, P_H = get_R_and_P(r, Z, mu)

m_4He = 6.64424e-27
Z, mu = 2, m_e * m_4He / (m_e + m_4He)
R_He, P_He = get_R_and_P(r, Z, mu)

compare_H_and_Heplus()
```

#### 39.1.3 角向波函数

SciPy 的函数 `sph_harm` 计算阶数为 $m$、度数为 $n$ 的球谐函数 $Y_n^m$ 在角度坐标 $\theta$ 和 $\phi$ 处的值。我们可以计算 $Y_n^m$ 在此类角度网格上的值，然后将其坐标映射到笛卡尔坐标系，使用 Matplotlib 的 3D 绘图例程 `plot_surface` 进行绘图。

首先，导入：

```python
import numpy as np
import matplotlib.pyplot as plt
# The following import configures Matplotlib for 3D plotting.
from mpl_toolkits.mplot3d import Axes3D
from scipy.special import sph_harm
```

角度值数组通过 `meshgrid` 实现：一对二维数组：一个数组的列是递增的 $\theta$ 值，在行中重复；另一个数组的行是递增的 $\phi$ 值。然后使用常规变换将这些角度转换为单位球上的笛卡尔坐标：

$$x = \sin \theta \sin \phi$$

$$y = \sin \theta \cos \phi$$

$$z = \cos \phi$$

```python
# Grids of azimuthal and polar angles
theta = np.linspace(0, np.pi, 100)
phi = np.linspace(0, 2*np.pi, 100)
# Create a 2-D meshgrid of (theta, phi) angles.
theta, phi = np.meshgrid(theta, phi)
# Calculate the Cartesian coordinates of each point in the mesh.
xyz = np.array([np.sin(theta) * np.sin(phi),
                np.sin(theta) * np.cos(phi),
                np.cos(theta)])
```

要绘制球谐函数，我们计算其在角度坐标网格上的值，然后取其实部，并转换为笛卡尔坐标。`plot_surface` 函数接受这些笛卡尔坐标，并以正确的方向绘制三维曲面（见图 39.4）。为了描述函数的符号，选择了一个颜色映射，将函数值映射为两种颜色：蓝色表示负值，红色表示正值。

```python
def show_Y(el, mel):
    """Plot the spherical harmonic of degree el and order mel."""

    # NB In SciPy's sph_harm function the azimuthal coordinate, theta,
    # comes before the polar coordinate, phi.
    Y = sph_harm(mel, el, phi, theta)

    # Colour the plotted surface according to the sign of Y.
    cmap = plt.cm.ScalarMappable(cmap=plt.get_cmap('bwr'))
    cmap.set_clim(-0.5, 0.5)

    fig = plt.figure(figsize=plt.figaspect(1.))
    ax = fig.add_subplot(projection='3d')
    # We choose to plot the real part of Y: retrieve its x, y and z components
    Yx, Yy, Yz = np.abs(Y.real) * xyz
    ax.plot_surface(Yx, Yy, Yz,
                    facecolors=cmap.to_rgba(Y.real),
                    rstride=2, cstride=2)
    ax.axis('off')
    plt.show()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_477_0.png)

图 39.4 $l=3, m_l=1$ 的 f 轨道。

```python
el, mel = 3, 1      # One of the f-orbitals
show_Y(el, mel)
```

#### 39.1.4 原子光谱

里德伯常数 $R_\infty$ 可在 scipy.constants 包中找到。我们可以用它来计算氢原子的能级（在固定核近似下，以波数单位 cm$^{-1}$ 表示），公式为 $E_n = -R_\infty/n^2$，我们将其存储在以 $n$ 为键的字典中。

```python
from scipy.constants import Rydberg as R
# Convert the Rydberg constant from m-1 to cm-1
R /= 100

nmax = 20
ngrid = np.arange(1, nmax+1, 1, dtype=int)
energy_level = dict((n, -R/n**2) for n in ngrid)
```

## 39 原子结构

氢原子的发射光谱通常从*光谱系*的角度来考虑；每个光谱系由终止于共同低能级 $n_f$ 的跃迁组成。一个光谱系内的跃迁波数由下式给出：

$$\tilde{\nu}_{i \rightarrow f} = R_{\infty} \left( \frac{1}{n_f^2} - \frac{1}{n_i^2} \right).$$

当 $n_f = 1, 2, 3, 4, 5$ 时，对应的跃迁集合分别被称为莱曼系、巴耳末系、帕邢系、布拉开系和普丰德系。

以下函数在能级图和光谱图上描绘了氢原子的跃迁（图 39.5）。

```python
def show_series(wavelengths=False):
    """Plot a diagram indicating the transitions within a hydrogenic atom.

    Set wavelengths=True to show the spectrum as a function of wavelength
    in nm; otherwise wavenumbers (cm-1) will be used.

    """

    # Factor for the conversion cm to nm.
    FAC = 1.e7
```

### 39.1 单电子原子

```python
    # Ensure the figure is large enough to resolve its important features.
    xsize = ysize = 800    # figure dimensions in pixels
    DPI = 200              # figure resolution (dots per inch)
    fig = plt.figure(figsize=(xsize // DPI, ysize // DPI), dpi=DPI)
    plt.rcParams.update({'font.size': 6})

    # The top Axes object will be the energy level diagram, the bottom will be
    # the spectrum. sharex is True so that zooming one also zooms the other.
    ax_E, ax_spec = fig.subplots(nrows=2, ncols=1, sharex=True)
    ax_spec.set_facecolor('k')

    for n in ngrid:
        E = energy_level[n]
        # Draw a horizontal line for the energy level E.
        ax_E.axhline(E, c='k', lw=0.5)
        # Add labels for the lowest 3 energy levels.
        if n < 4:
            ax_E.text(0, E, f'n={n} ', va='center', ha='right')

    def plot_transition_series(nf):
        """Plot the spectral series terminating on the level n = nf."""

        # Series will be plotted in different colours according to this scheme.
        colour = [None, 'm', 'b', 'g', 'y', 'r']

        for ni in range(nf+1, 10):
            # The transition wavenumber, freq, is the difference in energy levels.
            dy = freq = energy_level[ni] - energy_level[nf]
            if wavelengths:
                dy = FAC / freq
            # Annotate the energy level diagram with an arrow between the levels.
            ax_E.annotate('', xy=(dy, energy_level[nf]),
                          xytext=(dy, energy_level[ni]),
                          arrowprops=dict(arrowstyle='-|>', fc=colour[nf],
                                          ec=colour[nf], shrinkA=0, shrinkB=0,
                                          mutation_scale=4, lw=0.8)
                          )
            # Add a vertical line to the spectrum plot.
            ax_spec.axvline(dy, c=colour[nf], lw=0.8)

    # Plot the series n->1, n->2, ..., n->5.
    for nf in range(1, 6):
        plot_transition_series(nf)

    # Tidy the plot Axes a little.
    ax_E.axis('off')
    ax_spec.yaxis.set_visible(False)

    if wavelengths:
        # Plot the wavelength spectrum on a log plot.
        ax_spec.set_xscale('log')
        ax_spec.set_xlabel(r'$\lambda\,\mathrm{nm}$')
        ax_E.set_xlim(10000, FAC / R)
    else:
        ax_spec.set_xlabel(r'$\tilde{\nu}$\,/$\mathrm{cm}^{-1}$')
        ax_E.set_xlim(0, R)
    plt.tight_layout()

show_series(wavelengths=False)
```

### 39.2 多电子原子

#### 39.2.1 有效核电荷

在含有多个电子的原子中，可以认为电子占据的原子轨道与之前考虑的类氢单电子波函数形式相似。在多电子原子中，每个电子都受到原子核的库仑吸引，但也受到其他电子的排斥。

在最简单的近似中，通过为每个轨道分配一个*有效核电荷* $Z_{\mathrm{eff}}$ 来捕捉这些效应的平衡，该电荷考虑了其他电子对完整核电荷的*屏蔽*，以及由于较低角动量轨道的波瓣出现在内层轨道极大值之内（更靠近原子核）而可能产生的*穿透*效应。

化学家常用的有效核电荷是 Clementi 等人$^1$ 计算的值。这些值是针对“Slater 型”轨道（见示例 E34.2）而非类氢轨道$^2$ 计算的，但尽管如此，它们仍可用于进行一些定性预测。

本节将使用之前定义的相同导入以及函数 `get_R` 和 `get_rdf`。Clementi 有效核电荷在 URL https://scipython.com/chem/egjd/ 的 Python 文件 `Zeff.py` 中以字典形式提供，可以导入如下：

```python
from Zeff import Zeff
# Output some examples.
print('Zeff for lithium orbitals:', Zeff['Li'])
print('Zeff for fluorine orbitals:', Zeff['F'])
```

```
Zeff for lithium orbitals: {'1s': 2.691, '2s': 1.279}
Zeff for fluorine orbitals: {'1s': 8.65, '2s': 5.128, '2p': 5.1}
```

定义一个函数来从轨道标签（例如，3d 意味着 $n=3$, $l=2$）返回量子数 $n$ 和 $l$，以及另一个函数来使用 `Zeff` 字典检索原子中所有轨道的径向分布函数，这将很有帮助。

$^1$ E. Clementi, D. L. Raimondi, “Atomic Screening Constants from SCF Functions”, *J. Chem. Phys.* **38**(11): 2686–2689 (1963); E. Clementi, D. L. Raimondi, W. P. Reinhardt, “Atomic Screening Constants from SCF Functions. II. Atoms with 37 to 86 Electrons”, *J. Chem. Phys.* **47**, 1300–1307 (1967).

$^2$ Slater 型轨道省略了相关的拉盖尔函数因子，并且彼此不正交，因此从中导出的 $Z_{\mathrm{eff}}$ 不能独立地用于每个波函数。

```python
def get_n_el(orbital_label):
    """Return the quantum numbers n and l for a given atomic orbital."""
    n = int(orbital_label[0])
    el = 'spdf'.index(orbital_label[1])
    return n, el

def get_orbital_rdfs(atom_symbol, r):
    """Return all atomic orbital radial distribution functions for an atom.

    The atom is identified by its element symbol, and a dictionary of rdfs,
    keyed by orbital label ('1s', '2s', '2p', ...) is returned.

    """

    P = {}
    for orbital in Zeff[atom_symbol]:
        n, el = get_n_el(orbital)
        R = get_R(r, n, el, Zeff[atom_symbol][orbital], m_e)
        P[orbital] = get_rdf(r, R)
    return P
```

首先，我们将绘制稀有气体原子氖和氙的价层轨道，分别是 2p 和 5p（图 39.6）。原子大小的（非常粗略的）估计可以从其价层径向分布函数极大值的位置确定。

```python
def compare_Ne_Xe_valence_orbitals():
    # A grid of distances from the nucleus, in m.
    rmax = 3.e-10
    r = np.linspace(0, rmax, 5000)

    P_Ne = get_orbital_rdfs('Ne', r)
    P_Xe = get_orbital_rdfs('Xe', r)

    # np.argmax returns the index of the maximum value in an array: use this index
    # to find the corresponding distance from the nucleus in the r array.
    rmax_Ne = r[np.argmax(P_Ne['2p'])]
    rmax_Xe = r[np.argmax(P_Xe['5p'])]
    print('Estimated atomic radius of Ne: {:.0f} pm'.format(rmax_Ne * 1.e12))
    print('Estimated atomic radius of Xe: {:.0f} pm'.format(rmax_Xe * 1.e12))

    fig, ax = plt.subplots()
    ax.plot(r, P_Ne['2p'], label='Ne 2p')
    ax.plot(r, P_Xe['5p'], label='Xe 5p')
    ax.set_xlabel(r'$r$ /m')
    ax.set_ylabel(r'$P(r)$ /m$^{-3}$')
    ax.legend()

compare_Ne_Xe_valence_orbitals()
```

我们可能预期较重原子的较高核电荷会将内层电子（那些在最内层轨道，如 1s、2s 等中的电子）拉得比轻原子更靠近原子核，事实也确实如此（图 39.7）：

```python
def compare_1s_orbitals():
    # A grid of distances from the nucleus, in m.
    rmax = 3.e-11
    r = np.linspace(0, rmax, 5000)

    P_F = get_orbital_rdfs('F', r)
```

#### 39.2.2 电离能与极化率

本节将使用 pandas 库读取并绘制来自逗号分隔值文件 `atomic_data.csv` 的原子数据，该文件可从 https://scipython.com/chem/egje/ 获取。

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

```python
# 将数据读入 DataFrame 并检查前几行。
atomic_data = pd.read_csv('atomic_data.csv', index_col=0)
atomic_data.head()
```

| 原子 | 电离能 /eV | 极化率 /au | 原子半径 /pm | 熔点 /K |
|---|---|---|---|---|
| H | 13.598434 | 4.50711 | 53.0 | 14.01 |
| He | 24.587389 | 1.38375 | 31.0 | NaN |
| Li | 5.391715 | 164.11250 | 167.0 | 453.69 |
| Be | 9.322699 | 37.74000 | 112.0 | 1560.00 |
| B | 8.298019 | 20.50000 | 87.0 | 2349.00 |

原子的极化率 $\alpha$ 可以理解为衡量其电子云被扭曲难易程度的指标。更精确地说，当电场 $\mathbf{E}$ 作用于原子，导致负电荷的平均中心位置偏离原子核时，原子中感应出的电偶极矩 $\mu$ 为 $\mu = \alpha \mathbf{E}$。可以预期，与原子核结合较松散的电子比结合较紧密的电子更容易被推动，而拥有更多此类电子的较大原子也应具有更强的极化性。这一点在下面的散点图（图 39.9）中得到了展示。

```python
def plot_alpha_ip():
    """绘制极化率对电离能的散点图。"""
    fig, ax = plt.subplots()
    # 注意，标记点的大小以平方点（面积）为单位指定，因此我们需要
    # 原子半径的平方（并进行适当缩放）。
    ax.scatter(atomic_data['Ionization energy /eV'],
               atomic_data['Polarizability /au'], alpha=0.3)
    # 在对数-对数坐标轴上绘制数据并添加标签。
    ax.set_yscale('log')
    ax.set_xscale('log')
    ax.set_xlabel('Ionization energy /eV')
    ax.set_ylabel('Polarizability /au')

plot_alpha_ip()
```

参数 `alpha=0.3` 将散点图标记的透明度设置为 30%，以便在它们重叠时仍能一定程度地分辨。

我们还可以挑选特定的元素组进行更详细的考察，并用文本注释标记元素符号。散点图标记的大小可以按原子大小的比例设置（图 39.10）。

```python
# 我们感兴趣的元素周期表中的四个族。
groups = {'Alkali metals': ['Li', 'Na', 'K', 'Rb', 'Cs'],
          'Noble gases': ['He', 'Ne', 'Ar', 'Kr', 'Xe', 'Rn'],
          'Halogens': ['F', 'Cl', 'Br', 'I', 'At'],
          'Alkaline earth metals': ['Be', 'Mg', 'Ca', 'Sr', 'Ba', 'Ra']
          }

def plot_grouped_elements():
    fig, ax = plt.subplots()
    for group_name in groups:
        # 为每个元素组添加散点图。
        ax.scatter(atomic_data.loc[groups[group_name]]['Ionization energy /eV'],
                   atomic_data.loc[groups[group_name]]['Polarizability /au'],
                   atomic_data.loc[groups[group_name]]['Atomic radius /pm']**2/100,
                   alpha=0.3, label=group_name)
        # 在每个标记的中心添加元素符号的文本标签。
        for symbol, row_data in atomic_data.loc[groups[group_name]].iterrows():
            ax.text(row_data['Ionization energy /eV'],
                    row_data['Polarizability /au'],
                    symbol, va='center', ha='center')
    ax.set_yscale('log')
    ax.set_xscale('log')
    ax.set_ylim(1, 1000)
    ax.set_xlabel('Ionization energy /eV')
    ax.set_ylabel('Polarizability /au')
    legend = ax.legend()
    # 我们必须手动设置图例标记的大小，否则它们最终会大小不一。
    for handle in legend.legendHandles:
        handle.set_sizes([32])

plot_grouped_elements()
```

最后，我们可能会预期，对于在足够低温度下以分子固体形式存在的元素，其极化率与熔点之间存在关系，因为将这些固体结合在一起的内聚力是*色散*（范德华）力，这种力源于瞬时偶极-感应偶极相互作用。以下代码演示了卤素族和惰性气体族之间的这种关系（图 39.11）。

```python
def plot_alpha_melting_point():
    fig, ax = plt.subplots()
    for group_name in ['Halogens', 'Noble gases']:
        ax.scatter(atomic_data.loc[groups[group_name]]['Melting point /K'],
                   atomic_data.loc[groups[group_name]]['Polarizability /au'],
                   atomic_data.loc[groups[group_name]]['Atomic radius /pm']**2/10,
                   alpha=0.3, label=group_name)
        # 在每个标记的中心添加元素符号的文本标签。
        for symbol, row_data in atomic_data.loc[groups[group_name]].iterrows():
            ax.text(row_data['Melting point /K'], row_data['Polarizability /au'],
                    symbol, va='center', ha='center')
    ax.set_yscale('log')
    ax.set_xscale('log')
    ax.set_xlim(10, 1000)
    ax.set_ylim(1, 100)
    ax.set_xlabel('Melting point /K')
    ax.set_ylabel('Polarizability /au')
    legend = ax.legend(loc='upper left')
    # 我们必须手动设置图例标记的大小，否则它们最终会大小不一。
    for handle in legend.legendHandles:
        handle.set_sizes([32])

plot_alpha_melting_point()
```

#### 39.2.3 格罗特里安图

```python
import numpy as np
import matplotlib.pyplot as plt
```

文件 `Na-trans.txt`（可从 https://scipython.com/chem/egjf4 获取）包含钠原子中一些较强跃迁的能级和爱因斯坦 A 因子，按列排列：下态组态、下态能量（cm$^{-1}$）、上态组态、上态能量（cm$^{-1}$）和 A 因子（s$^{-1}$）。该文件的前几行可以通过操作系统的 `head` 命令查看：

```bash
!head 'Na-trans.txt'
```

```
2p6.3s     0.000000 2p6.5p 35042.850000 5.31e+05
2p6.3s     0.000000 2p6.4p 30272.580000 2.73e+06
2p6.3p 16956.170250 2p6.5d 37036.772000 4.88e+06
2p6.3p 16956.170250 2p6.6s 36372.618000 2.27e+06
2p6.3p 16956.170250 2p6.4d 34548.764000 1.21e+07
2p6.3s     0.000000 2p6.3p 16956.170250 6.14e+07
2p6.3p 16956.170250 2p6.5s 33200.673000 4.98e+06
2p6.3p 16956.170250 2p6.3d 29172.887000 5.14e+07
2p6.4s 25739.999000 2p6.5p 35042.850000 7.24e+05
2p6.3p 16956.170250 2p6.4s 25739.999000 1.76e+07
```

我们将把跃迁数据读入一个能级字典（以组态字符串为键）和一个 A 因子字典（以（上态，下态）字符串元组为键）：

```python
filename = 'Na-trans.txt'
Elevels, transA = {}, {}
with open(filename) as fi:
    for line in fi:
        fields = line.split()
        confi, Ei, confk, Ek, A = fields
        Elevels[confi] = float(Ei)
        Elevels[confk] = float(Ek)
        transA[(confi, confk)] = float(A)
```

*格罗特里安图*表示原子允许的能级间跃迁。能级按不同的轨道角动量量子数 $l$ 分列绘制。选择定则 $\Delta l = \pm 1$ 预测只有相邻列能级之间的跃迁才是强的。以下代码绘制了图 39.12，即使用上述文件中的能级绘制的钠原子格罗特里安图，并根据其历史分组（*锐线系*、*主线系*、*漫线系*和*基线系*）对跃迁进行着色。

```python
def plot_grotrian():
    fig, ax = plt.subplots()
    # 根据角动量水平定位能级。
    xpos = {'s': 0.2, 'p': 0.4, 'd': 0.6, 'f': 0.8}
    # 每个能级用这么长的线表示。
    levlen = 0.1
    # 将属于不同系的线着色如下。
```

### 39.2 多电子原子

##### 钠的格罗特里安图

![](img/7df614eef1330ce1d9472e5f5f680a70_489_0.png)

图 39.12 钠的格罗特里安图。

```python
colours = {('p', '3s'): 'tab:blue',    # Sharp
           ('s', '3p'): 'tab:orange',  # Principal
           ('d', '3p'): 'tab:green',   # Diffuse
           ('f', '3d'): 'tab:red'}     # Fundamental

# Add the levels and label them by the valence electron's atomic orbital.
for conf, E in Elevels.items():
    el = conf[-1]
    ax.hlines(E, xpos[el]-levlen/2, xpos[el]+levlen/2)
    ax.text(xpos[el]-levlen/2-0.03, E, conf[-2:], va='center')

# Add lines for the transitions, colour-coded by series.
for states, A in transA.items():
    confi, confk = states
    eli, elk = confi[-1], confk[-1]
    colour = colours.get((elk, confi[-2:]), 'gray')
    ax.plot([xpos[eli], xpos[elk]], [Elevels[confi], Elevels[confk]],
            c=colour, lw=1)

# Label the total orbital electronic angular momentum on the x-axis.
ax.set_xticks(list(xpos.values()))
ax.set_xticklabels([e.upper() for e in xpos.keys()])
ax.set_ylabel(r'Energy /cm$^{-1}$')
ax.set_title('Grotrian diagram for Na')

# We have to add the legend manually to avoid duplicates:
# Create (but don't plot) some fake lines and label them.
legend_lines = [plt.Line2D([0], [0], color=c, lw=1) for c in colours.values()]
legend_labels = ['Sharp', 'Principal', 'Diffuse', 'Fundamental']
ax.legend(legend_lines, legend_labels)

plot_grotrian()
```

著名的钠“D线”是“锐线系”中在约589 nm（16,980 cm$^{-1}$）处的一组强双线跃迁，对应 $3p \rightarrow 3s$，其上能级因自旋-轨道耦合分裂为 $^2P_{1/2}$ 和 $^2P_{3/2}$ 能级。在此图中未分辨出这一分裂。

## 40 溶液

### P2.1

假设遵循阿伦尼乌斯行为，反应速率系数的温度依赖性为

$$k = A \exp \left( -\frac{E_{\mathrm{a}}}{RT} \right) \quad \Rightarrow \ln k = \ln A - \frac{E_{\mathrm{a}}}{RT}.$$

假设 $A$ 近似为常数，将温度从 $T_1$ 改变到 $T_2$ 会导致 $k$ 从 $k_1$ 变为 $k_2$，其关系为

$$\ln \left( \frac{k_2}{k_1} \right) = -\frac{E_{\mathrm{a}}}{R} \left( \frac{1}{T_2} - \frac{1}{T_1} \right)$$

因此，要将速率从 $k_1$ 提高到 $10k_1$，需要将温度从 $T_1$ 提高到 $T_2$，满足

$$\ln 10 = \frac{E_{\mathrm{a}}}{R} \left( \frac{1}{T_1} - \frac{1}{T_2} \right),$$

由此可轻松重排得到活化能 $E_{\mathrm{a}}$。

```python
import numpy as np
# The gas constant in J.K-1.mol-1 (4 s.f.).
R = 8.314
# The two temperatures, in K.
T1, T2 = 25 + 273.15, 47 + 273.15
```

```python
# Calculate the activation energy, in J.mol-1.
Ea = R * np.log(10) / (1/T1 - 1/T2)
```

```python
Ea
```

```
83059.88928684713
```

因此，活化能约为 83 kJ mol$^{-1}$。

### P2.2

1 kg 脂肪中 C$_{55}$H$_{104}$O$_6$ 的物质的量为：

```python
M_H, M_C, M_O = 1, 12, 16
# Molar mass of average fat molecule, in g.mol-1.
M_fat = 55 * M_C + 104 * M_H + 6 * M_O
# Number of moles of fat molecules in 1 kg.
n_fat = 1000 / M_fat
n_fat
```

```
1.1627906976744187
```

每摩尔脂肪的完全燃烧将通过总反应进行

C$_{55}$H$_{104}$O$_6$ + 78O$_2$ $\rightarrow$ 52H$_2$O + 55CO$_2$,

产生 55 mol 的 CO$_2$。因此：

```python
n_CO2 = n_fat * 55
n_H20 = n_fat * 52
print(f'Amount of CO2 produced when 1 kg of fat is metabolized: {n_CO2:.2f} mol')
print(f'Amount of H20 produced when 1 kg of fat is metabolized: {n_H20:.2f} mol')
```

```
Amount of CO2 produced when 1 kg of fat is metabolized: 63.95 mol
Amount of H20 produced when 1 kg of fat is metabolized: 60.47 mol
```

因此，产生的 CO$_2$ 和 H$_2$O 的相应质量为：

```python
M_CO2, M_H20 = M_C + 2 * M_O, 2 * M_H + M_O
m_CO2 = n_CO2 * M_CO2
m_H20 = n_H20 * M_H20
print(f'Mass of CO2 produced: {m_CO2:.0f} g')
print(f'Mass of H20 produced: {m_H20:.0f} g')
```

```
Mass of CO2 produced: 2814 g
Mass of H20 produced: 1088 g
```

产物质量的大约三分之二来自代谢中使用的氧气，而非脂肪本身。

要计算最终成为每种产物的 C$_{55}$H$_{104}$O$_6$ 的百分比，请考虑所有的碳和三分之二的氧原子最终进入 CO$_2$，而所有的氢和三分之一的氧原子产生 H$_2$O（这两种分子中的氧原子在体内会快速交换）。

```python
perc_CO2 = (55 * M_C + 2/3 * 6 * M_O) / M_fat * 100
perc_H2O = (104 * M_H + 1/3 * 6 * M_O) / M_fat * 100
print(f'Proportion of fat converted to CO2: {perc_CO2:.0f}%')
print(f'Proportion of fat converted to H2O: {perc_H2O:.0f}%')
```

```
Proportion of fat converted to CO2: 84%
Proportion of fat converted to H2O: 16%
```

也就是说，当脂肪被代谢时，其绝大部分以二氧化碳的形式被呼出。¹

### P2.3

```python
import numpy as np

# The gas constant in J.K-1.mol-1 (4 s.f.).
R = 8.314
# Molar enthalpy of vaporization of water, kJ.mol-1.
DvapH = 44
# Normal boiling point of water at sea level, K.
T0 = 100 + 273.15

# Atmosphere scale height, H, in m.
H = 8000
# Height of Everest, m.
z = 8849
# Atmospheric pressure at sea level, atm.
p0 = 1
```

```python
# Atmospheric pressure at the summit of Everest, atm.
p1 = p0 * np.exp(-z/H)
p1
```

```
0.3308384795152694
```

山顶的气压约为海平面的三分之一。
积分克劳修斯-克拉佩龙方程得到
$$\ln\left(\frac{p_1}{p_0}\right) = -\frac{\Delta_{\text{vap}}H_{\text{m}}}{R} \left(\frac{1}{T_0} - \frac{1}{T_1}\right),$$
我们需要将其重排为以沸点 $T_1$ 表示的形式，其中 $p_1$ 为气压：
$$T_1 = \left[\frac{1}{T_0} - \frac{R}{\Delta_{\text{vap}}H_{\text{m}}} \ln\left(\frac{p_1}{p_0}\right)\right]^{-1}$$

```python
# NB Convert DvapH from kJ.mol-1 to K.mol-1.
T1 = 1 / (1 / T0 - R / 1000 / DvapH * np.log(p1 / p0))
T1
```

```
346.1531389115387
```

这大约是 73°C。实际上，有效标高 H 并非恒定，它本身也取决于温度，因此大约 70°C 的数值会更接近实际。

### P3.1

以下是其中一种解决方案：

```python
# Triple point of CO2 (K, Pa).
T3_CO2, p3_CO2 = 216.58, 5.185e5
# Enthalpy of fusion of CO2 (kJ.mol-1).
DfusH_CO2 = 9.019
# Entropy of fusion of CO2 (J.K-1.mol-1).
DfusS_CO2 = 40
# Enthalpy of vaporization of CO2 (kJ.mol-1).
DvapH_CO2 = 15.326
# Entropy of vaporization of CO2 (J.K-1.mol-1).
DvapS_CO2 = 70.8

# Triple point of H2O (K, Pa).
T3_H2O, p3_H2O = 273.16, 611.73
# Enthalpy of fusion of H2O (kJ.mol-1).
DfusH_H2O = 6.01
# Entropy of fusion of H2O (J.K-1.mol-1).
DfusS_H2O = 22.0
# Enthalpy of vaporization of H2O (kJ.mol-1).
DvapH_H2O = 40.68
# Entropy of vaporization of H2O (J.K-1.mol-1).
DvapS_H2O = 118.89
```

```python
print(' '*22 + 'CO2' + ' '*8 + 'H2O')
print('-'*40)
print('p3    /Pa      ', f'{p3_CO2:6.0f}      {p3_H2O:10.2f}')
print('T3    /K       ', f'{T3_CO2:9.2f}      {T3_H2O:9.2f}')
print('DfusH /kJ.mol-1', f'{DfusH_CO2:10.3f}    {DfusH_H2O:10.3f}')
print('DfusS /J.K-1.mol-1', f'{DfusS_CO2:8.1f}    {DfusS_H2O:8.1f}')
print('DvapH /kJ.mol-1', f'{DvapH_CO2:10.3f}    {DvapH_H2O:10.3f}')
print('DvapS /J.K-1.mol-1', f'{DvapS_CO2:8.1f}    {DvapS_H2O:8.1f}')
```

| | CO2 | H2O |
|---|---|---|
| p3 /Pa | 518500 | 611.73 |
| T3 /K | 216.58 | 273.16 |
| DfusH /kJ.mol-1 | 9.019 | 6.010 |
| DfusS /J.K-1.mol-1 | 40.0 | 22.0 |
| DvapH /kJ.mol-1 | 15.326 | 40.680 |
| DvapS /J.K-1.mol-1 | 70.8 | 118.9 |

### P5.1

首先，简单地连接元素符号并全部转换为相同大小写：

```python
element_symbols = [
    'H', 'He', 'Li', 'Be', 'B', 'C', 'N', 'O', 'F', 'Ne', 'Na', 'Mg', 'Al',
    'Si', 'P', 'S', 'Cl', 'Ar', 'K', 'Ca', 'Sc', 'Ti', 'V', 'Cr', 'Mn', 'Fe',
    'Co', 'Ni', 'Cu', 'Zn', 'Ga', 'Ge', 'As', 'Se', 'Br', 'Kr', 'Rb', 'Sr', 'Y',
    'Zr', 'Nb', 'Mo', 'Tc', 'Ru', 'Rh', 'Pd', 'Ag', 'Cd', 'In', 'Sn', 'Sb', 'Te',
    'I', 'Xe', 'Cs', 'Ba', 'La', 'Ce', 'Pr', 'Nd', 'Pm', 'Sm', 'Eu', 'Gd', 'Tb',
    'Dy', 'Ho', 'Er', 'Tm', 'Yb', 'Lu', 'Hf', 'Ta', 'W', 'Re', 'Os', 'Ir', 'Pt',
    'Au', 'Hg', 'Tl', 'Pb', 'Bi', 'Po', 'At', 'Rn', 'Fr', 'Ra', 'Ac', 'Th', 'Pa',
    'U', 'Np', 'Pu', 'Am', 'Cm', 'Bk', 'Cf', 'Es', 'Fm', 'Md', 'No', 'Lr', 'Rf',
    'Db', 'Sg', 'Bh', 'Hs', 'Mt', 'Ds', 'Rg', 'Cn', 'Nh', 'Fl', 'Mc', 'Lv', 'Ts',
    'Og'
]

all_element_letters = ''.join(element_symbols).lower()
all_element_letters
```

```
'hhelibecnofnenamgalsipsclarkcasctivcrmnfeconicuzngageassebrkrrbsryzrnmotcrurhpdagcdinsnsbteixcsbalaceprndpmsmeugdtbdyhoertmybluhftawreosirptauhgtlpbbipoatrnfrraacthppaunppuamcmbkcfesfmmdnolrrfdbsgbhhsmtdsrgcnnhflmclvtsog'
```

然后遍历字母表并计数：

```python
for letter in 'abcdefghijklmnopqrstuvwxyz':
    print(letter, ':', all_element_letters.count(letter))
```

```
a : 16
b : 14
c : 16
d : 8
e : 13
f : 8
g : 9
h : 10
i : 8
j : 0
k : 3
l : 9
m : 12
n : 15
o : 8
p : 10
q : 0
```

¹ R. Meerman and A. J. Brown, *BMJ* **349**, g7257 (2014); https://doi.org/10.1136/bmj.g7782; N. Lifson *et al.*, *J. Biol. Chem.* **180**, 803 (1949).

'r' 是最常见的字母，其次是 'a'、'c' 和 's'。字母 'j' 和 'q' 完全没有出现。

### P7.1

首先为每种晶体结构创建集合：

```
fcc = set(['Cu', 'Co', 'Fe', 'Mn', 'Ni', 'Sc'])
bcc = set(['Cr', 'Fe', 'Mn', 'Ti', 'V'])
hcp = set(['Co', 'Ni', 'Sc', 'Ti', 'Zn'])
```

(a) 要找出哪些金属只存在于单一结构中，可以对集合进行差集运算：

```
print('fcc only:', fcc - bcc - hcp)
print('bcc only:', bcc - fcc - hcp)
print('hcp only:', hcp - fcc - bcc)
```

```
fcc only: {'Cu'}
bcc only: {'V', 'Cr'}
hcp only: {'Zn'}
```

(b) 金属存在于两种结构中有三种情况。（注意集合交集运算符是 &）：

```
print('fcc and bcc:', fcc & bcc - hcp)
print('fcc and hcp:', fcc & hcp - bcc)
print('bcc and hcp:', bcc & hcp - fcc)
```

```
fcc and bcc: {'Mn', 'Fe'}
fcc and hcp: {'Sc', 'Co', 'Ni'}
bcc and hcp: {'Ti'}
```

(c) 要找出不形成 hcp 结构的金属，可以先取 fcc 和 bcc 金属的并集，然后与 hcp 集合进行差集运算。并集运算符 `|` 的优先级低于差集运算符 `-`，因此需要使用括号：

```
print('No hcp:', (fcc | bcc) - hcp)
```

```
No hcp: {'Fe', 'Cr', 'Cu', 'Mn', 'V'}
```

这些金属中是否有存在于所有三种结构中的？

```
print('fcc and bcc and hcp:', fcc & bcc & hcp)
```

```
fcc and bcc and hcp: set()
```

没有——三个集合的交集是空集。

### P7.2

这是一个解决方案：

```
def get_stoichiometry(formula):
    """Return all the element symbols in the string formula."""

    n = len(formula)

    # First get all of the "subformulas": each element symbol
    # and its stoichiometry as given in the formula.
    i = 0
    subformulas = []
    for j in range(1, n):
        # The sentinel for a new element symbol is a capital letter.
        if formula[j].isupper():
            subformulas.append(formula[i:j])
            i = j
    # The last one needs special treatment because it has no other
    # one following it.
    subformulas.append(formula[i:])

    # Now build a dictionary of element symbol: stoichiometry pairs.
    stoichiometry = {}
    for s in subformulas:
        # Get the element symbol
        symbol = s[0]
        if len(s) > 1:
            if s[1].islower():
                symbol = s[:2]

        # What's left after the symbol?
        s_n = s[len(symbol):]
        if not s_n:
            # Nothing? Then the stoichiometry is 1
            n = 1
        else:
            # Convert the stoichiometry string into an int.
            n = int(s_n)
        # Add to the stoichiometry dictionary.
        if symbol not in stoichiometry:
            # This is the first time we've encountered this symbol.
            stoichiometry[symbol] = n
        else:
            # Add to an existing stoichiometry entry.
            stoichiometry[symbol] += n
    return stoichiometry
```

```
def get_stoichiometric_formula(formula):
    """Parse a chemical formula and return its stoichiometric formula."""

    stoichiometry = get_stoichiometry(formula)
    # Build the stoichiometric formula string.
    stoichiometric_formula = ''
    for symbol, stoich in stoichiometry.items():
        stoichiometric_formula += symbol
        # Only add the stoichiometry number if it is different from 1.
        if stoich > 1:
            stoichiometric_formula += str(stoich)
    return stoichiometric_formula
```

一些示例：

```
formula = 'CClH2CBr2COH'
print(get_stoichiometry(formula))
print(get_stoichiometric_formula(formula))
```

```
{'C': 3, 'Cl': 1, 'H': 3, 'Br': 2, 'O': 1}
C3ClH3Br2O
```

```
get_stoichiometric_formula('CH3CH2OH')
```

```
'C2H6O'
```

```
get_stoichiometric_formula('C6H5CH3')
```

```
'C7H8'
```

```
get_stoichiometric_formula('HOCH2CH2OH')
```

```
'H6O2C2'
```

### P8.1

文件 `thermo-data.csv` 中提供的数据如下：

| 公式 | DfHm /kJ.mol-1 | Sm /J.K-1.mol-1 |
| :--- | :--- | :--- |
| H2O(g) | -241.83 | 188.84 |
| CO2(g) | -393.52 | 213.79 |
| LiOH(s) | -484.93 | 42.81 |
| Li2CO3(s) | -1216.04 | 90.31 |

可以使用一个简单的函数读取此文件：

```
import math

def read_data(filename):
    DfHm, Sm = {}, {}
    with open(filename) as fi:
        fi.readline()
        for line in fi.readlines():
            fields = line.split(',')
            compound = fields[0].strip()
            DfHm[compound] = float(fields[1])
            Sm[compound] = float(fields[2])
    return DfHm, Sm

filename = 'thermo-data.csv'
DfHm, Sm = read_data(filename)
print('Enthalpies of formation:', DfHm)
print('Molar entropies:', Sm)
```

```
Enthalpies of formation: {'H2O(g)': -241.83, 'CO2(g)': -393.52,
                        'LiOH(s)': -484.93, 'Li2CO3(s)': -1216.04}
Molar entropies: {'H2O(g)': 188.84, 'CO2(g)': 213.79,
                  'LiOH(s)': 42.81, 'Li2CO3(s)': 90.31}
```

对于反应

$$2\text{LiOH(s)} + \text{CO}_2\text{(g)} \rightarrow \text{Li}_2\text{CO}_3\text{(s)} + \text{H}_2\text{O(g)}$$

相关的反应焓和熵为：

```
DrH = DfHm['Li2CO3(s)'] + DfHm['H2O(g)'] - 2 * DfHm['LiOH(s)'] - DfHm['CO2(g)']
DrS = Sm['Li2CO3(s)'] + Sm['H2O(g)'] - 2 * Sm['LiOH(s)'] - Sm['CO2(g)']
print(f'DrH = {DrH:.2f} kJ.mol-1')
print(f'DrS = {DrS:.2f} J.K-1.mol-1')
```

```
DrH = -94.49 kJ.mol-1
DrS = -20.26 J.K-1.mol-1
```

标准吉布斯自由能变和平衡常数为：

$$\Delta_r G^\ominus = \Delta_r H^\ominus - T\Delta_r S^\ominus, \quad K = \exp\left(-\frac{\Delta_r G^\ominus}{RT}\right).$$

```
R = 8.314       # Gas constant, J.K-1.mol-1
T = 298         # Temperature, K

DrG = DrH - T * DrS / 1000
K = math.exp(-DrG * 1000/ R / T)

print(f'DrG = {DrG:.2f} kJ.mol-1')
print(f'K = {K:.1e}')
```

```
DrG = -88.45 kJ.mol-1
K = 3.2e+15
```

平衡常数很大，在室温标准条件下强烈有利于生成产物。

### P8.2

数据文件由空格分隔的列组成，因此每行可以使用 `split()` 分割成字段。有一行包含列名的标题行可以跳过。
汽化熵计算如下：

$$\Delta_{\text{vap}}S = \frac{\Delta_{\text{vap}}H}{T_{\text{b}}},$$

并转换为单位 J K$^{-1}$ mol$^{-1}$。

```
filename = 'vap-data.txt'

data = {}
with open(filename) as fi:
    # Skip header line.
    fi.readline()
    for line in fi.readlines():
        fields = line.split()
        compound, Tb, DvapH = fields[0], float(fields[1]), float(fields[2])
        DvapS = DvapH * 1000 / Tb
        # Data for each compound is stored in this dictionary.
        data[compound] = {'Tb': Tb, 'DvapH': DvapH, 'DvapS': DvapS}
        print(f'{compound:>12s}: DvapS = {DvapS:5.1f} J.K-1.mol-1')
```

```
    CH3Cl: DvapS =  87.0 J.K-1.mol-1
CH2CHCHCH2: DvapS =  83.7 J.K-1.mol-1
    C2H5OH: DvapS = 110.1 J.K-1.mol-1
        H2O: DvapS = 109.1 J.K-1.mol-1
        CH4: DvapS =  73.1 J.K-1.mol-1
      HCO2H: DvapS =  60.7 J.K-1.mol-1
      CH3OH: DvapS = 104.2 J.K-1.mol-1
      C8H18: DvapS =  86.3 J.K-1.mol-1
    C6H5CH3: DvapS =  86.5 J.K-1.mol-1
```

其中一些化合物显示出与特鲁顿规则的显著偏差。$\Delta_{\text{vap}}S$ 值较高的化合物在液体中具有广泛的氢键（因此在该相中具有比正常情况更大的有序性）。

甲酸 (HCO₂H) 在气相中形成二聚体，因此其无序度低于特鲁顿规则所假设的理想气体，所以 ΔvapS < 85 J K⁻¹ mol⁻¹。

甲烷 (CH₄) 的沸点相当低：已知特鲁顿规则对于沸点 Tb < 150 K 的物质会失效，这些物质在液相中具有非常弱的分子间相互作用（因此无序度更大）；此外，在考虑接近其沸点的甲烷气相的熵时，必须考虑量子力学效应：其广泛间隔的转动能级不会按照经典理论预测的方式被占据。

要写入新文件，请使用模式 'w' 打开一个文件：

```
with open('vap-data2.txt', 'w') as fo:
    print('Compound     Tb /K     DvapH /kJ.mol-1'
          'DvapS /J.K-1.mol-1', file=fo)
    for compound, vap_data in data.items():
        print('{:10s}  {:6.1f}  {:12.1f}  {:12.1f}'
              .format(compound,
                      vap_data['Tb'],
                      vap_data['DvapH'],
                      vap_data['DvapS']
                      ),
              file=fo)
```

### P9.1

```
import numpy as np
a = np.linspace(1,48,48).reshape(3,4,4)
a
```

```
array([[[ 1.,  2.,  3.,  4.],
        [ 5.,  6.,  7.,  8.],
        [ 9., 10., 11., 12.],
        [13., 14., 15., 16.]],

       [[17., 18., 19., 20.],
        [21., 22., 23., 24.],
        [25., 26., 27., 28.],
        [29., 30., 31., 32.]],

       [[33., 34., 35., 36.],
        [37., 38., 39., 40.],
        [41., 42., 43., 44.],
        [45., 46., 47., 48.]]])
```

(a) 20.0 位于第二个块的第一行最后一列：

```
a[1,0,3]    # or a[1,0,-1]
```

```
20.0
```

### P9.2

包含学生产率数据的文件开头如下：

学号  KCl产率 (g)

1 25.0
2 23.5
3 261.2
4 16.4
5 19.0
6 *
7 18.7
8 18.5

缺失数据显然用星号表示，并且有两行表头。对于本次分析，我们实际上不需要学号列，因此可以使用`genfromtxt`仅读取第二列：

```python
import numpy as np
masses = np.genfromtxt('KCl-yields.txt', skip_header=2, missing_values='*',
                      usecols=1)
masses
```

```
array([ 25. ,  23.5, 261.2,  16.4,  19. ,   nan,  18.7,  18.5,  28.6,
       21.4,  19.3,  29.7,   nan,  21.2,  18.4,  23.7,  24.9,  15.6,
       22.9,   0. ,  18.8,  20.8,   nan,  23.9,  16.8,  24.6,  23.8,
       27.4,  17.9,  27.5])
```

计算原始数据的中位数和标准差（同时忽略缺失数据点）：

```python
median, std = np.nanmedian(masses), np.nanstd(masses)
median, std
```

```
(21.4, 45.688600061536036)
```

我们可以使用布尔索引识别无效数据，并将这些条目设置为NaN：

```python
masses[(abs(masses) > median+3*std) | (masses == 0)] = np.nan
masses
```

```
array([25. , 23.5,  nan, 16.4, 19. ,  nan, 18.7, 18.5, 28.6, 21.4, 19.3,
       29.7,  nan, 21.2, 18.4, 23.7, 24.9, 15.6, 22.9,  nan, 18.8, 20.8,
       nan, 23.9, 16.8, 24.6, 23.8, 27.4, 17.9, 27.5])
```

处理后数据的报告如下：

```python
print(f'Minimum yield: {np.nanmin(masses):.1f} g')
print(f'Maximum yield: {np.nanmax(masses):.1f} g')
print(f'Mean yield: {np.nanmean(masses):.1f} g')
print(f'Median yield: {np.nanmedian(masses):.1f} g')
print(f'Yield standard deviation: {np.nanstd(masses):.1f} g')
```

```
Minimum yield: 15.6 g
Maximum yield: 29.7 g
Mean yield: 21.9 g
Median yield: 21.4 g
Yield standard deviation: 3.9 g
```

```python
# KClO3和KCl的摩尔质量，单位为g.mol-1。
M_KClO3, M_KCl = 122.6, 74.6
```

```python
# KClO3的初始质量（g）和物质的量（mol）。
m_KClO3 = 50
n_KClO3 = m_KClO3 / M_KClO3
# KCl的最终物质的量（mol）和质量（g），假设KClO3完全分解。
n_KCl = n_KClO3
m_KCl = M_KCl * n_KCl
print(f'Maximum theoretical yield of KCl: {m_KCl:.1f} g')
```

```
Maximum theoretical yield of KCl: 30.4 g
```

```python
percentage_yields = masses / m_KCl * 100
print('Reported percentage yields of KCl')
for percentage_yield in sorted(percentage_yields[~np.isnan(percentage_yields)]):
    if not np.isnan(percentage_yield):
        print(f'{percentage_yield:.1f}%')
```

```
Reported percentage yields of KCl
51.3%
53.9%
55.2%
58.8%
60.5%
60.8%
61.5%
61.8%
62.5%
63.4%
68.4%
69.7%
70.3%
75.3%
77.2%
77.9%
78.2%
78.6%
80.9%
81.8%
82.2%
90.1%
90.4%
94.0%
97.6%
```

### P10.1

可以推导出不同类型的平均速度的表达式：

$v_* = \sqrt{\frac{2k_B T}{m}}$（最概然速率），

$\langle v \rangle = \sqrt{\frac{8k_B T}{\pi m}}$（平均速率），

$\langle v^2 \rangle^{1/2} = \sqrt{\frac{3k_B T}{m}}$（方均根速率）。

```python
import numpy as np
import matplotlib.pyplot as plt
# 玻尔兹曼常数，单位J.K-1，原子质量单位（kg）
kB, u = 1.381e-23, 1.661e-27
```

```python
# 气体粒子质量，单位kg。
m_Ar, m_Xe = 40 * u, 131 * u
# 温度，单位K。
T = 300
```

```python
def fMB(v, T, m):
    """
    返回质量为m（单位kg）的分子在温度T（单位K）下，速度为v（单位m.s-1）时的麦克斯韦-玻尔兹曼分布值。
    """
    fac = m / 2 / kB / T
    return (fac / np.pi)**1.5 * 4 * np.pi * v**2 * np.exp(-fac * v**2)

def MB_averages(T, m):
    """
    返回质量为m的粒子气体在温度T下的麦克斯韦-玻尔兹曼分布的最概然速率、平均速率和方均根速率。
    """
    fac = kB * T / m
    mode = np.sqrt(2 * fac)
    mean = np.sqrt(8 * fac / np.pi)
    rms = np.sqrt(3 * fac)
    return mode, mean, rms

def plot_MB(T, m, label, ls='-'):
    """
    绘制质量为m（单位kg）的粒子理想气体在温度T（单位K）下的麦克斯韦-玻尔兹曼速率分布图。在图上标出最概然速率、平均速率和方均根速率。label是分配给绘制曲线的标签，ls是使用的线型。
    """

    # 0到vmax之间的速率网格。
    vmax = 1000
    v = np.linspace(0, vmax, 1000)
    # 计算并绘制麦克斯韦-玻尔兹曼分布。
    f = fMB(v, T, m)
    plt.plot(v, f, c='k', ls=ls, label=label)

    # 计算各种平均值。
    mode, mean, rms = MB_averages(T, m)
    # 分布最大值将很有用。
    fmax = np.max(f)
    # 为每个平均值绘制从0到分布曲线上对应点的直线。
    plt.plot([mode, mode], [0, fmax], c='gray')
    plt.plot([mean, mean], [0, fMB(mean, T, m)], c='gray')
    plt.plot([rms, rms], [0, fMB(rms, T, m)], c='gray')

    # 添加标签：通过一些试错来获得正确的放置位置。
    plt.text(mode, fmax*1.05, 'mode', ha='center')
    plt.text(mean, fmax, 'mean')
    plt.text(rms, fmax*0.95, 'rms')
    # 设置y轴范围从0到分布最大值的110%。
    plt.ylim(0, fmax*1.1)
    plt.legend()
```

```python
plot_MB(T, m_Ar, 'Ar')
plot_MB(T, m_Xe, 'Xe', '--')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_506_0.png)

### P15.1

1. Cc1ccccc1
2. CCCCCC/C=C/CCCCCCCCCC(O)=O
3. C(C(=O)O)N
4. CC1=CC[C@@H](CC1)C(=C)C
5. C1CCC2CCCC2C1

### P15.2

1. 苯酚，Ph–OH
2. 2-甲基-1-丁醇，CH3CH2CH(CH3)CH2OH
3. 1-甲基-环戊烯，
4. 脯氨酸，

![](img/7df614eef1330ce1d9472e5f5f680a70_507_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_507_1.png)

### P17.1

下面的代码绘制了卡诺循环的$p - V$图。

```python
import numpy as np
from scipy.constants import R
import matplotlib.pyplot as plt

def get_p(V, T):
    """返回1摩尔理想气体在(V, T)下的压强。"""
    return R * T / V
```

```python
def plot_isotherm(Vmin, Vmax, T, c='k'):
    """绘制温度T在Vmin和Vmax之间的单条等温线。

    返回定义等温线的V, p值数组。

    """
    V = np.linspace(Vmin, Vmax, 1000)
    p = get_p(V, T)
    plt.plot(V, p, c=c, label=f'{T:.1f} K', lw=1)
    return V, p
```

```python
def plot_adiabat(Vmin, Vmax, p0, V0, c='k'):
    """绘制Vmin和Vmax之间的单条绝热线。

    p0, V0是绝热线上的一个固定点；该函数返回定义绝热线的V, p值数组。

    """
    V = np.linspace(Vmin, Vmax, 1000)
    p = p0 * (V/V0)**(-5/3)
    plt.plot(V, p, c=c, lw=1)
    return V, p
```

```python
def carnot_cycle(V1, Thot, r_i, r_a):
    """
    绘制理想气体卡诺循环的p-V图，该循环从由等温压缩比r_i = V2/V1和绝热压缩比r_a = V3/V2定义的压缩状态(V1, Thot)开始。

    """

    # 定容热容，"gamma"参数（Cp/Cv）。
    C_V, gamma = 3/2 * R, 5/3
    # 计算循环每个阶段的状态变量。
    V2 = V1 * r_i
    V3 = V2 * r_a
    V4 = V3 * V1 / V2
    p1, p2 = get_p(V1, Thot), get_p(V2, Thot)
    Tcold = Thot * (V2 / V3) ** (gamma - 1)
    p3, p4 = get_p(V3, Tcold), get_p(V4, Tcold)

    # 绘制循环的等温线和绝热线。
    VA, pA = plot_isotherm(V1, V2, Thot, c='r')
    VB, pB = plot_adiabat(V2, V3, p2, V2)
    VC, pC = plot_isotherm(V4, V3, Tcold, c='b')
    VD, pD = plot_adiabat(V1, V4, p1, V1)
    plt.xlabel('$V\;\mathrm{m^3}$')
    plt.ylabel('$p\;\mathrm{Pa}$')

    # 步骤1：等温膨胀，V1 -> V2，在Thot下。
    w1 = - n * R * Thot * np.log(V2 / V1)
    q1 = -w1
    # 步骤2：绝热膨胀，(V2, Thot) -> (V3, Tcold)。
    w2 = n * C_V * (Tcold - Thot)
    q2 = 0
    # 步骤3：等温压缩，V3 -> V4，在Tcold下。
    w3 = - n * R * Tcold * np.log(V4 / V3)
    q3 = -w3
    # 步骤4：绝热压缩，(V4, Tcold -> V1, Thot)。
```

w4 = n * C_V * (Thot - Tcold)
q4 = 0

# 标记状态。
states = [(p1, V1), (p2, V2), (p3, V3), (p4, V4)]
for i, (p, V) in enumerate(states):
    plt.text(V, p, 'ABCD'[i])
plt.legend()

# 通过加热输入的总能量：
q = q1
# 对气体做的总功：
w = w1 + w2 + w3 + w4
# 效率。
eta = -w / q
print('Efficiency = {:.1f} %'.format(eta * 100))

Efficiency = 37.0 %

n = 1
V1, Thot = 0.2, 800
r_i, r_a = 2, 2
carnot_cycle(V1, Thot, r_i, r_a)

![](img/7df614eef1330ce1d9472e5f5f680a70_509_0.png)

上面报告的效率，确实被发现由 $\eta = 1 - \frac{T_{\text{cold}}}{T_{\text{hot}}}$ 给出：

(1 - 504 / 800) * 100

37.0

### P18.1

#### (a) 配平氧化还原反应

提供的反应在碱性溶液中，需要添加氢氧根离子和水分子才能配平：

$a\text{MnO}_4^- (\text{aq}) + b\text{I}^- (\text{aq}) + c\text{H}_2\text{O}(\text{l}) \longrightarrow d\text{MnO}_2(\text{s}) + e\text{I}_2(\text{aq}) + f\text{OH}^- (\text{aq})$

控制反应配平的方程可以写为

Mn: $a + d = 0$
O: $4a + c + 2d + f = 0$
I: $b + 2e = 0$
H: $2c + f = 0$
电荷: $a + b + f = 0$

（如果存在唯一解，那么系数 $d$, $e$ 和 $f$ 的符号将与系数 $a$, $b$, 和 $c$ 相反）。像之前一样，我们将固定 $a = 1$：

import numpy as np
M = np.array([[1, 0, 0, 1, 0, 0],
              [4, 0, 1, 2, 0, 1],
              [0, 1, 0, 0, 2, 0],
              [0, 0, 2, 0, 0, 1],
              [1, 1, 0, 0, 0, 1]])
A = np.vstack((M, [1, 0, 0, 0, 0, 0]))
x = np.array([0, 0, 0, 0, 0, 1])
coeffs = np.linalg.solve(A, x)
coeffs

array([ 1. ,  3. ,  2. , -1. , -1.5, -4. ])

因此，配平后的方程为：

$2\text{MnO}_4^- (\text{aq}) + 6\text{I}^- (\text{aq}) + 4\text{H}_2\text{O}(\text{l}) \longrightarrow 2\text{MnO}_2(\text{s}) + 3\text{I}_2(\text{aq}) + 8\text{OH}^- (\text{aq})$

#### (b) 配平复杂反应

这个反应可以用同样的方法配平。

$a\text{Cr}_7\text{N}_{66}\text{H}_{96}\text{C}_{42}\text{O}_{24} + b\text{MnO}_4^- + c\text{H}^+ \longrightarrow d\text{Cr}_2\text{O}_7^{2-} + e\text{Mn}^{2+} + f\text{CO}_2 + g\text{NO}_3^- + h\text{H}_2\text{O}$

import numpy as np
M = np.array([[ 7, 0, 0, 2, 0, 0, 0, 0],
              [66, 0, 0, 0, 0, 0, 1, 0],
              [96, 0, 1, 0, 0, 0, 0, 2],
              [42, 0, 0, 0, 0, 1, 0, 0],
              [24, 4, 0, 7, 0, 2, 3, 1],
              [ 0, 1, 0, 0, 1, 0, 0, 0],
              [ 0, -1, 1, -2, 2, 0, -1, 0]])
Mrank = np.linalg.matrix_rank(M)
print(f'rank of M = {Mrank}; full rank? {Mrank==M.shape[0]}')
A = np.vstack((M, [0, 0, 0, 0, 0, 0, 0, 1]))
x = np.array([0, 0, 0, 0, 0, 0, 0, 1])
coeffs = np.linalg.solve(A, x)
coeffs

rank of M = 7; full rank? True

array([-0.00532198, -0.62586482, -1.48908994,  0.01862693,  0.62586482,
       0.22352315,  0.35125067,  1.        ])

这看起来不太理想，但如果我们除以最小值，就可以算出整数系数：

coeffs /= np.min(np.abs(coeffs))
coeffs

array([ -1. , -117.6, -279.8,   3.5, 117.6,  42. ,  66. , 187.9])

因此，配平后的反应为：

10 Cr₇N₆₆H₉₆C₄₂O₂₄ + 1176 MnO₄⁻ + 2798 H⁺ ⟶ 35 Cr₂O₇²⁻ + 1176 Mn²⁺ + 420 CO₂ + 660 NO₃⁻ + 1879 H₂O

#### (c) 铜与硝酸的反应

对于反应：

aCu(s) + bHNO₃(aq) ⟶ cCu(NO₃)₂(aq) + dNO(g) + eNO₂(g) + fH₂O(l)

化学组成矩阵为：

M = \begin{pmatrix} -1 & 0 & 1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 & 0 & 2 \\ 0 & -1 & 2 & 1 & 1 & 0 \\ 0 & -3 & 6 & 1 & 2 & 1 \end{pmatrix}

M = np.array([[-1,  0, 1, 0, 0, 0],
              [ 0, -1, 0, 0, 0, 2],
              [ 0, -1, 2, 1, 1, 0],
              [ 0, -3, 6, 1, 2, 1]])
n = M.shape[1]
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')

n = 6, r = 4, nullity = 2

**M** 的零度为 2，因此没有唯一的方法来配平所写的反应。然而，如果有关于在浓和稀硝酸溶液中气态产物的额外信息，就可以配平反应。对于浓 HNO₃，我们可以消除对应于 NO 的列，因为观察到 NO₂ 是产物：

M = np.array([[-1, 0, 1, 0, 0],
              [ 0, -1, 0, 0, 2],
              [ 0, -1, 2, 1, 0],
              [ 0, -3, 6, 2, 1]])
n = M.shape[1]
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')
A = np.vstack((M, [1, 0, 0, 0, 0]))
x = np.array([0, 0, 0, 0, 1])
coeffs = np.linalg.solve(A, x)
coeffs

n = 5, r = 4, nullity = 1

array([1., 4., 1., 2., 2.])

因此，这种情况下的配平反应为：

Cu(s) + 4 HNO₃(aq, conc) ——> Cu(NO₃)₂(aq) + 2 NO₂(g) + 2 H₂O(l)

在稀硝酸中，我们可以消除对应于 NO₂ 的列：

M = np.array([[-1, 0, 1, 0, 0],
              [ 0, -1, 0, 0, 2],
              [ 0, -1, 2, 1, 0],
              [ 0, -3, 6, 1, 1]])
n = M.shape[1]
r = np.linalg.matrix_rank(M)
print(f'n = {n}, r = {r}, nullity = {n-r}')
A = np.vstack((M, [1, 0, 0, 0, 0]))
x = np.array([0, 0, 0, 0, 1])
coeffs = np.linalg.solve(A, x)
coeffs

n = 5, r = 4, nullity = 1

array([1.        , 2.66666667, 1.        , 0.66666667, 1.33333333])

为了得到整数系数，乘以 3：

coeffs * 3

array([3., 8., 3., 2., 4.])

这种情况下的配平反应为

3 Cu(s) + 8 HNO₃(aq, dil) → 3 Cu(NO₃)₂(aq) + 2 NO(g) + 4 H₂O(l)

### P18.2

import numpy as np
s = [None] * 6
names = ['e', '(12)', '(13)', '(23)', '(123)', '(132)']
s[0] = np.eye(3, dtype=int)  # e
s[1] = np.array([[0, 1, 0], [1, 0, 0], [0, 0, 1]], dtype=int) # (12)
s[2] = np.array([[0, 0, 1], [0, 1, 0], [1, 0, 0]], dtype=int) # (13)
s[3] = np.array([[1, 0, 0], [0, 0, 1], [0, 1, 0]], dtype=int) # (23)
s[4] = np.array([[0, 1, 0], [0, 0, 1], [1, 0, 0]], dtype=int) # (123)
s[5] = np.array([[0, 0, 1], [1, 0, 0], [0, 1, 0]], dtype=int) # (132)

(a) 首先证明置换矩阵是正交的：

for i, m in enumerate(s):
    minv = np.linalg.inv(m)
    if np.allclose(minv, m.T):
        print(f's[{i}] is orthogonal')

s[0] is orthogonal
s[1] is orthogonal
s[2] is orthogonal
s[3] is orthogonal
s[4] is orthogonal
s[5] is orthogonal

(b) 证明每个 s 的某个幂等于单位矩阵 s[0]：

for i, m in enumerate(s):
    n = 1
    while not np.allclose(np.linalg.matrix_power(m, n), s[0]):
        n += 1
    print(f's[{i}]^{n} = e')

s[0]^1 = e
s[1]^2 = e
s[2]^2 = e
s[3]^2 = e
s[4]^3 = e
s[5]^3 = e

(c) 根据 S₃ 群的 Cayley 表，置换的奇偶性如下：

parities = [1, -1, -1, -1, 1, 1]
for name, parity in zip(names, parities):
    print(f'{name:>5s}: {parity:2d}')

e:  1
(12): -1
(13): -1
(23): -1
(123):  1
(132):  1

这些奇偶性与矩阵行列式之间的关系可以验证如下：

for i, m in enumerate(s):
    det = np.linalg.det(m)
    print(f'{names[i]:>5s}: {parities[i]:2d} == {det:4.1f}')

e:  1 ==  1.0
(12): -1 == -1.0
(13): -1 == -1.0
(23): -1 == -1.0
(123):  1 ==  1.0
(132):  1 ==  1.0

### P19.1

提供的数据文件为：

# 反应速率 v（单位 mM.s⁻¹），用于胃蛋白酶与牛血清白蛋白（S，单位 mM）的酶动力学
S /mM  v /mM.s-1
0.1 0.00339
0.2 0.00549
0.5 0.00875
1.0 0.01090
5.0 0.01358
10.0 0.01401
20.0 0.01423

可以使用 np.genfromtxt 读取：

import numpy as np
import matplotlib.pyplot as plt

E0 = 0.028
S, v = np.genfromtxt('pepsin-rates.txt', skip_header=3, unpack=True)
S, v

(array([ 0.1,  0.2,  0.5,  1. ,  5. , 10. , 20. ]),
 array([0.00339, 0.00549, 0.00875, 0.0109 , 0.01358, 0.01401, 0.01423]))

Lineweaver–Burk 方法涉及对 Michaelis–Menten 方程取倒数：

$$\frac{1}{v} = \frac{1}{v_{\text{max}}} + \frac{K_M}{v_{\text{max}}} \frac{1}{[\text{S}]}$$

最佳拟合参数可以通过对 $1/v$ 与 $1/[\text{S}]$ 进行线性最小二乘回归找到。

X = np.vstack((np.ones(len(S)), 1/S)).T
res = np.linalg.lstsq(X, 1/v, rcond=None)
print('Fit parameters: {}\nSquared residuals: {}\n'
      'Rank of X: {}\nSingular values of X:{}'.format(*res))

Fit parameters: [69.13781054 22.58790909]
Squared residuals: [0.00799023]
Rank of X: 2
Singular values of X:[11.52087785  2.07891166]

coeffs = res[0]
vmax_fit = 1/coeffs[0]
KM_fit = coeffs[1] * vmax_fit
v_fit = 1 / (KM_fit / vmax_fit / S + 1 / vmax_fit)
k2_fit = vmax_fit / E0
print(f'Fitted KM = {KM_fit:.3f} mM')
print(f'Fitted vmax = {vmax_fit:.4f} s-1')
print(f'Fitted k2 = {k2_fit:.2f} s-1')
plt.plot(1/S, 1/v, 'x')
plt.plot(1/S, 1 / v_fit)
plt.xlabel('$1/\mathrm{[S]}\;\mathrm{mM^{-1}}$')
plt.ylabel('$1/v\;\mathrm{s\,mM^{-1}}$')

Fitted KM = 0.327 mM
Fitted vmax = 0.0145 s-1
Fitted k2 = 0.52 s-1

![](img/7df614eef1330ce1d9472e5f5f680a70_515_0.png)

### P19.2

对于使用直线模型 $y = a + bx$ 对 $n$ 个点进行的“简单”线性回归，公式 19.4

$$\hat{\beta} = \begin{pmatrix} a \\ b \end{pmatrix} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y},$$

定义了最佳拟合系数 $a$ 和 $b$，其中矩阵 $\mathbf{y}$ 和 $\mathbf{X}$ 为

$$\mathbf{y} = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, \quad \text{且} \quad \mathbf{X} = \begin{pmatrix} 1 & x_1 \\ 1 & x_2 \\ \vdots & \vdots \\ 1 & x_n \end{pmatrix}. \tag{40.1}$$

我们有

$$\mathbf{X}^T\mathbf{X} = \begin{pmatrix} 1 & 1 & 1 & \cdots & 1 \\ x_1 & x_2 & x_3 & \cdots & x_n \end{pmatrix} \begin{pmatrix} 1 & x_1 \\ 1 & x_2 \\ 1 & x_3 \\ \vdots & \vdots \\ 1 & x_n \end{pmatrix} = \begin{pmatrix} n & \sum x_i \\ \sum x_i & \sum x_i^2 \end{pmatrix}. \tag{40.2}$$

取逆矩阵，

$$(\mathbf{X}^T\mathbf{X})^{-1} = \frac{1}{\Delta} \begin{pmatrix} \sum x_i^2 & -\sum x_i \\ -\sum x_i & n \end{pmatrix}, \tag{40.3}$$

其中行列式为

$$\Delta = n \sum x_i^2 - \left(\sum x_i\right)^2 = nS_{xx} - S_x^2.$$

接下来，

$$(\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T = \frac{1}{\Delta} \begin{pmatrix} \sum x_i^2 & -\sum x_i \\ -\sum x_i & n \end{pmatrix} \begin{pmatrix} 1 & 1 & 1 & \cdots & 1 \\ x_1 & x_2 & x_3 & \cdots & x_n \end{pmatrix}$$
$$= \frac{1}{\Delta} \begin{pmatrix} \sum x_i^2 - x_1 \sum x_i & \sum x_i^2 - x_2 \sum x_i & \cdots & \sum x_i^2 - x_n \sum x_i \\ -\sum x_i + nx_1 & -\sum x_i + nx_2 & \cdots & -\sum x_i + nx_n \end{pmatrix}.$$

最后，

$\hat{\beta} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y}$

$= \frac{1}{\Delta} \begin{pmatrix} \sum x_i^2 - x_1 \sum x_i & \sum x_i^2 - x_2 \sum x_i & \cdots & \sum x_i^2 - x_n \sum x_i \\ -\sum x_i + nx_1 & -\sum x_i + nx_2 & \cdots & -\sum x_i + nx_n \end{pmatrix} \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix} = \begin{pmatrix} a \\ b \end{pmatrix},$

其中

$a = \frac{1}{\Delta} \left[ y_1 \left( \sum x_i^2 - x_1 \sum x_i \right) + y_2 \left( \sum x_i^2 - x_2 \sum x_i \right) + \cdots + y_n \left( \sum x_i^2 - x_n \sum x_i \right) \right]$
$= \frac{1}{\Delta} \left[ \left( \sum y_i \right) \left( \sum x_i^2 \right) - \left( \sum x_i y_i \right) \left( \sum x_i \right) \right]$
$= \frac{S_y S_{xx} - S_{xy} S_x}{n S_{xx} - S_x^2}$

以及

$b = \frac{1}{\Delta} \left[ y_1 \left( nx_1 - \sum x_i \right) + y_2 \left( nx_2 - \sum x_i \right) + \cdots + y_n \left( nx_n - \sum x_i \right) \right]$
$= \frac{1}{\Delta} \left[ n \left( \sum x_i y_i \right) - \left( \sum y_i \right) \left( \sum x_i \right) \right]$
$= \frac{n S_{xy} - S_x S_y}{n S_{xx} - S_x^2}.$

### P20.1

1.  对于 $y = ap \pm bq$，使用

$\frac{\partial y}{\partial p} = a, \quad \frac{\partial y}{\partial q} = \pm b,$

$\sigma_y = \sqrt{\left( \frac{\partial y}{\partial p} \right)^2 \sigma_p^2 + \left( \frac{\partial y}{\partial q} \right)^2 \sigma_q^2} = \sqrt{a^2 \sigma_p^2 + b^2 \sigma_q^2}.$

2.  对于 $y = cpq$，

$\frac{\partial y}{\partial p} = cq, \quad \frac{\partial y}{\partial q} = cp,$

且

$$\sigma_y = \sqrt{c^2 q^2 \sigma_p^2 + c^2 p^2 \sigma_q^2} = c \sqrt{p^2 q^2 \left(\frac{\sigma_p}{p}\right)^2 + p^2 q^2 \left(\frac{\sigma_q}{q}\right)^2} = |y| \sqrt{\left(\frac{\sigma_p}{p}\right)^2 + \left(\frac{\sigma_q}{q}\right)^2}.$$

3.  对于 $y = a \ln(bx)$，

$$\frac{\partial y}{\partial x} = \frac{a}{x}$$

且

$$\sigma_y = \sqrt{\left(\frac{\partial y}{\partial x}\right)^2 \sigma_x^2} = \sqrt{\left(\frac{a}{x}\right)^2 \sigma_x^2} = \left|\frac{a}{x}\right| \sigma_x$$

4.  对于 $y = ae^{bx}$，

$$\frac{\partial y}{\partial x} = abe^{bx} = by$$

且

$$\sigma_y = \sqrt{b^2 y^2 \sigma_x^2} = |yb| \sigma_x.$$

### P20.2

如题中所给，

$$y = p_1 - p_0 = \left[ \frac{l_0}{l_0 - (h - l_1)} - 1 \right] p_0 = \rho g l_1$$

假设只有 $h$ 和 $l_1$ 测量值的不确定度是显著的，

$$\sigma_y = \sqrt{\left(\frac{\partial y}{\partial h}\right)^2 \sigma_h^2 + \left(\frac{\partial y}{\partial l_1}\right)^2 \sigma_{l_1}^2},$$

其中

$$\frac{\partial y}{\partial h} = \frac{l_0 p_0}{[l_0 - (h - l_1)]^2}$$
$$\frac{\partial y}{\partial l_1} = -\frac{l_0 p_0}{[l_0 - (h - l_1)]^2}$$

因此，

$$\sigma_y = \sqrt{\frac{l_0^2 p_0^2}{[l_0 - (h - l_1)]^4} (\sigma_h^2 + \sigma_{l_1}^2)}$$
$$= \frac{l_0 p_0}{[l_0 - (h - l_1)]^2} \sqrt{\sigma_h^2 + \sigma_{l_1}^2}$$

```python
import numpy as np
import matplotlib.pyplot as plt
```

```python
# 测量的距离 h 和 l1，单位为 cm。
h = [29.9, 35., 39.9, 45.1, 50., 55., 59.9, 65., 70.1, 74.9, 80.1,
     85.1, 90.1, 95.]
L1 = [29.3, 34.3, 39.2, 44.5, 49.1, 54., 58.7, 64., 68.9, 73.5, 78.6,
      83.7, 88.6, 93.4]
n = len(h)

# 创建 NumPy 数组并将单位转换为 m。
h = np.array(h) / 100
L1 = np.array(L1) / 100
```

```python
# 定义实验参数。
# 大气压，单位 Pa。
p0 = 1037 * 100
# 水的密度，单位 kg.m-3。
rho = 1000
# 潜水钟试管的长度，单位 m。
L0 = 0.2
# 测量不确定度，单位 m。
sig_L1 = sig_h = 1e-3
```

```python
z = L0 - (h - L1)
x = L1
y = p1_minus_p0 = (L0 / z - 1) * p0

sigma_y = p0 * L0 / z**2 * np.sqrt(sig_L1**2 + sig_h**2)
```

```python
def plot_data():
    plt.errorbar(L1, p1_minus_p0, yerr=sigma_y, xerr=sig_L1, marker='o',
                 ls='', capsize=4)
```

```python
plt.xlabel('$l_1\\;\\mathrm{m}$')
plt.ylabel('$p_1 - p_0\\;\\mathrm{Pa}$')
plot_data()
```

![](img/7df614eef1330ce1d9472e5f5f680a70_520_0.png)

通过这些数据的直线拟合 $y = a + bx$ 提供了 $g$ 的估计值：

```python
Sx, Sy, Sxx, Sxy = np.sum(x), np.sum(y), np.sum(x*x), np.sum(x*y)
Delta = n * Sxx - Sx**2
a = (Sy * Sxx - Sxy * Sx) / Delta
b = (n*Sxy - Sy * Sx) / Delta
print('a, b =', a, b)
g_est = b / rho
print('g-estimated =', g_est)
```

```
a, b = 113.64118138687233 9633.702167054678
g-estimated = 9.633702167054679
```

拟合参数 $b$ 的不确定度为

$$\sigma_b = \sigma_y \sqrt{\frac{n}{nS_{xx} - S_x^2}},$$

因此我们可以估计 $g$ 的不确定度为

```python
sigma_g = np.mean(sigma_y) * np.sqrt(n / Delta) / rho
sigma_g
```

```
1.1051296914381148
```

因此，本实验的结果为 $g = 9.6 \pm 1.1 \mathrm{m.s}^{-2}$。

### P21.1

为给定的量定义一些变量会很有帮助。

```python
import numpy as np
from numpy.polynomial import Polynomial as P
from scipy.integrate import quad

# 气体常数，单位 J.K-1.mol-1
R = 8.314

# H2 和 CH4 的摩尔质量，单位 g.mol-1。
M_H2, M_CH4 = 2, 16
# 1 kg 每种气体中 H2 和 CH4 的摩尔数。
nH2, nCH4 = 1000 / M_H2, 1000 / M_CH4

# 摩尔燃烧焓，单位 J.mol-1
DcHm_H2, DcHm_CH4 = -286e3, -891e3
# 比燃烧焓，单位 J.kg-1
DcHs_H2, DcHs_CH4 = DcHm_H2 * nH2, DcHm_CH4 * nCH4

# 温度，单位 K
T = 298
# 初始和最终压力，单位 Pa
p1, p2 = 1e5, 2e7

# 范德华参数 a 和 b（单位分别为 m6.Pa.mol-2 和 m3.mol-1）。
aH2, bH2 = 2.476e-2, 2.661e-5
aCH4, bCH4 = 0.2300, 4.301e-5
```

在这种情况下，我们知道气体的量以及最终的压力和温度，但不知道体积。范德华方程可以重新整理成关于 $V$ 的以下三次方程，如果已知 $p_2$、$n$ 和 $T$（以及范德华参数 $a$ 和 $b$），就可以求解其真实根。

$$pV^3 - n(pb + RT)V^2 + n^2aV - n^3ab = 0.$$

有了这些信息，功积分可以像以前一样通过解析或数值方法计算：

$$w = -\int_{V_1}^{V_2} p \, dV = -\int_{V_1}^{V_2} \left( \frac{nRT}{V - nb} - \frac{n^2a}{V^2} \right) dV.$$

```python
def get_V(n, p, T, a, b):
    """反解范德华方程，从 n, p, T 返回 V。"""
    poly = Polynomial([-n**3 * a * b, n**2 * a, -n*(p*b + R*T), p])
    roots = poly.roots()

    # 如果我们没有恰好一个实根，说明出了问题（例如，
    # 范德华方程对于这个 n, p, T 给出了非物理的结果）。
    assert sum(np.isreal(roots)) == 1

    return roots[np.isreal(roots)][0].real
```

```python
def get_w_per_kg(n, p2, T, a, b):
    """返回将气体压缩到 p2 所需的功。"""

    # 理想气体方程对于初始体积是适用的。
    V1 = n * R * T / p1
    # 从范德华方程获取最终的压缩体积。
    V2 = get_V(n, p2, T, a, b)

    # 范德华状态方程。
    def p(V, n, R, T, a, b):
        return n * R * T / (V - n * b) - n**2 * a / V**2

    # 对 p 关于 V 进行数值积分。
    wp, err = quad(p, V1, V2, args=(n, R, T, a, b))
    return -wp

wH2 = get_w_per_kg(nH2, p2, T, aH2, bH2)
print(f'将 H2 压缩到 200 bar 所需的功: {wH2/1.e6:.1f} MJ/kg')
print(f'({wH2 / -DcHs_H2 * 100:.1f}% 的燃烧释放焓)')

wCH4 = get_w_per_kg(nCH4, p2, T, aCH4, bCH4)
print(f'将 CH4 压缩到 200 bar 所需的功: {wCH4/1.e6:.1f} MJ/kg')
print(f'({wCH4 / -DcHs_CH4 * 100:.1f}% 的燃烧释放焓)')
```

将 H2 压缩到 200 bar 所需的功: 6.5 MJ/kg
(4.6% 的燃烧释放焓)
将 CH4 压缩到 200 bar 所需的功: 0.8 MJ/kg
(1.4% 的燃烧释放焓)

请注意，压缩氢气所需的能量是压缩甲烷的八倍多（因为 1 kg 中 H2 分子的数量是 CH4 分子的八倍）。

### P22.1

首先定义一个函数来计算普朗克分布作为波长的函数：

$u(\lambda, T) = \frac{8\pi^2hc}{\lambda^5} \frac{1}{e^{hc/\lambda k_B T} - 1}$

```python
import numpy as np
from scipy.constants import h, c, k as kB
from scipy.optimize import minimize_scalar
import matplotlib.pyplot as plt
```

```python
def planck(lam, T):
    """
```

### P22.2

对于这两种方法，我们都需要波函数的二阶导数：

$$\psi = \exp\left(-\alpha q^2/2\right)$$
$$\Rightarrow \frac{\mathrm{d}\psi}{\mathrm{d}q} = -\alpha q \psi$$
$$\Rightarrow \frac{\mathrm{d}^2\psi}{\mathrm{d}q^2} = -\alpha \psi + \alpha^2 q^2 \psi = \alpha(\alpha q^2 - 1)\psi.$$

(a) 对于数值解，定义一个函数来计算瑞利-里兹比，

$$\langle E' \rangle = \frac{\langle \psi | \hat{H} | \psi \rangle}{\langle \psi | \psi \rangle},$$

其中

$$\langle \psi | \hat{H} | \psi \rangle = \int_{-\infty}^{\infty} \psi \left( -\frac{1}{2} \frac{\mathrm{d}^2\psi}{\mathrm{d}q^2} + \frac{1}{2} q^4 \psi \right) \mathrm{d}q$$
$$= \frac{1}{2} \int_{-\infty}^{\infty} (q^4 - \alpha^2 q^2 + \alpha) \psi^2 \mathrm{d}q.$$

```python
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

def psi(q, alpha):
    """Return the unnormalized trial wavefunction."""
    return np.exp(-alpha * q**2 / 2)

def psi2(q, alpha):
    """Return the square of the unnormalized trial wavefunction."""
    return psi(q, alpha)**2

def rayleigh_ritz(alpha):
    """Return the Rayleigh-Ritz ratio, <psi|H|psi> / <psi|psi>."""

    def func(q, alpha):
        return 0.5 * (q**4 - (alpha * q)**2 + alpha) * psi2(q, alpha)

    num, _ = quad(func, -np.inf, np.inf, args=(alpha,))
    det, _ = quad(psi2, -np.inf, np.inf, args=(alpha,))
    return num / det
```

我们可以通过绘制这个 $\langle E' \rangle$ 作为 $\alpha$ 的函数来了解更多：

```python
alpha_grid = np.linspace(0.5, 2.5, 25)
Eexp_grid = [rayleigh_ritz(alpha) for alpha in alpha_grid]
plt.plot(alpha_grid, Eexp_grid)
plt.xlabel(r'$q$')
plt.ylabel(r'$\langle E' \rangle$')
```

![](img/7df614eef1330ce1d9472e5f5f680a70_526_0.png)

显然，我们可以使用值 $\alpha_a = 1.0$、$\alpha_b = 1.5$ 和 $\alpha_c = 2.0$ 来界定 $\langle E' \rangle(\alpha)$ 的最小值，因为 $\langle E' \rangle(\alpha_a) > \langle E' \rangle(\alpha_b)$ 且 $\langle E' \rangle(\alpha_c) > \langle E' \rangle(\alpha_b)$。

```python
minimize_scalar(rayleigh_ritz, bracket=(1, 1.5, 2))
```

```
fun: 0.5408435888652784
message: '\nOptimization terminated successfully;\nThe returned value satisfies the termination criteria\n(using xtol = 1.48e-08 )'
nfev: 14
nit: 10
success: True
x: 1.4422495872533527
```

$\alpha$ 的最佳值为 1.442，给出的能量为 $\langle E' \rangle = 0.541$，单位为 $(k\hbar^4/\mu^2)^{1/3}$。

(b) 为了确认数值结果，我们需要解析地计算积分。考虑以下积分族：

$$I_n = \int_{-\infty}^{\infty} q^{2n} e^{-\alpha q^2} \, \mathrm{d}q = \int_{-\infty}^{\infty} q^{2n-1} q e^{-\alpha q^2} \, \mathrm{d}q$$
$$= \left[ q^{2n-1} \left( -\frac{1}{2\alpha} \right) e^{-\alpha q^2} \right]_{-\infty}^{\infty} - \int_{-\infty}^{\infty} (2n-1) q^{2n-2} \left( -\frac{1}{2\alpha} \right) e^{-\alpha q^2} \, \mathrm{d}q$$
$$= 0 + \frac{2n-1}{2\alpha} I_{n-1}.$$

因此，我们需要的积分是 $I_0 = \sqrt{\pi/\alpha}$（已知）和

$$I_1 = \frac{1}{2\alpha} I_0$$
$$I_2 = \frac{3}{2\alpha} I_1 = \frac{3}{4\alpha^2} I_0.$$

因此，瑞利-里兹比为（见上文）：

$$\langle E' \rangle = \frac{\langle \psi | \hat{H} | \psi \rangle}{\langle \psi | \psi \rangle} = \frac{1}{2I_0} \int_{-\infty}^{\infty} (q^4 - \alpha^2 q^2 + \alpha) \psi^2 \, \mathrm{d}q$$
$$= \frac{1}{2I_0} \left[ I_2 - \alpha^2 I_1 + \alpha I_0 \right] = \frac{1}{2I_0} \left[ \frac{3}{4\alpha^2} I_0 - \alpha^2 \frac{1}{2\alpha} I_0 + \alpha I_0 \right]$$
$$= \frac{3}{8\alpha^2} + \frac{\alpha}{4}$$

该函数在以下位置取得最小值：

$$\frac{\mathrm{d}\langle E' \rangle}{\mathrm{d}\alpha} = -\frac{3}{4\alpha^3} + \frac{1}{4} = 0 \Rightarrow \alpha = 3^{1/3}$$

因此：

```python
alpha = 3**(1/3)
print(f'alpha = {alpha:.3f}')
print(f"optimum <E'> = {rayleigh_ritz(alpha):.3f}")
```

```
alpha = 1.442
optimum <E'> = 0.541
```

这些值与 (a) 中数值确定的值相同。

### P23.1

首先，像以前一样导入和定义一些函数：

```python
import numpy as np
from scipy.special import hermite
from scipy.integrate import quad
import matplotlib.pyplot as plt

def psi_v(q, v):
    """Return the harmonic oscillator wavefunction, psi_v, at q."""
    Nv = 1 / np.sqrt( np.sqrt(np.pi) * 2**v * np.math.factorial(v))
    Hv = hermite(v)
    return Nv * Hv(q) * np.exp(-q**2 / 2)

def P_v(q, v):
    """Return the probability distribution function for psi_v."""
    return psi_v(q, v)**2

def get_A(v):
    """Return the classical oscillator amplitude for state v."""
    return np.sqrt(2*v + 1)

def P_cl(q, A):
    return 1/np.pi / np.sqrt(A**2 - q**2)
```

对于 $v = 20$，将有 21 个峰：一个合适的平均区域数量大约是这个数字的一半，以便平滑这些振荡。

```python
v = 20
nregions = v // 2
A = get_A(v)
Dq = 2 * A / nregions
P_qm = np.zeros(nregions)
q = np.zeros(nregions)
for i in range(nregions):
    # Integrate the square of the wavefunction over the ith region
    # between -A + Dq.i and -A + Dq.(i+1)
    a = -A + i*Dq
    P_qm[i] = quad(P_v, a, a + Dq, args=(v,))[0] / Dq
    q[i] = a + Dq / 2
```

![](img/7df614eef1330ce1d9472e5f5f680a70_528_0.png)

##### 区域的经典概率
```python
P_cl_v = P_cl(q, A)
plt.plot(q, P_qm, c='k', label='Quantum')
plt.plot(q, P_cl_v, c='#777777', label='Classical')
plt.xlabel(r'$q$')
plt.ylabel(r'$P(q)$')
```

### P26.1

从布鲁塞尔振荡器机制出发，

$$
\begin{aligned}
A &\rightarrow X & k_1 \\
2X + Y &\rightarrow 3X & k_2 \\
B + X &\rightarrow Y + D & k_3 \\
X &\rightarrow E & k_4
\end{aligned}
$$

写出中间体浓度 $[X]$ 和 $[Y]$ 的变化率表达式：

$$
\begin{aligned}
\frac{d[X]}{dt} &= k_1[A] + k_2[X]^2[Y] - k_3[B][X] - k_4[X], \\
\frac{d[Y]}{dt} &= -k_2[X]^2[Y] + k_3[B][X].
\end{aligned}
$$

令 $x = p[X]$，$y = q[Y]$ 和 $\tau = rt$：

$$
\begin{aligned}
\frac{r}{p} \frac{dx}{d\tau} &= k_1[A] + \frac{k_2}{p^2q} x^2 y - \frac{k_3[B]}{p} x - \frac{k_4}{p} x, \\
\frac{r}{q} \frac{dy}{d\tau} &= -\frac{k_2}{p^2q} x^2 y + \frac{k_3[B]}{p} x.
\end{aligned}
$$

整理得，

$$
\begin{aligned}
\frac{dx}{d\tau} &= \frac{pk_1[A]}{r} + \frac{k_2}{pq r} x^2 y - \frac{1}{r} (k_3[B] + k_4) x, \\
\frac{dy}{d\tau} &= -\frac{k_2}{p^2 r} x^2 y + \frac{k_3[B]q}{pr} x.
\end{aligned}
$$

选择 $k_4/r = 1$ 和 $pk_1[A]/r = 1$ 可固定 $r = k_4$ 和 $p = k_4/(k_1[A])$。如果涉及 $[B]$ 的系数也相同就更好了。我们可以定义

$$
b = \frac{k_3[B]}{r} = \frac{k_3[B]q}{pr} \implies q = p = \frac{k_4}{k_1[A]},
$$

从而得到

$$
a = \frac{k_2}{p^2 r} = \frac{k_2}{p q r} = \frac{k_1^2 k_2 [A]^2}{k_4^3}.
$$

因此，

$$
\frac{dx}{d\tau} = 1 + ax^2 y - (b+1)x,
$$
$$
\frac{dy}{d\tau} = -ax^2 y + bx.
$$

如果 $x$ 和 $y$ 的值在不动点 $(x_*, y_*)$ 处不随时间变化，则必须满足：

$$
\frac{dx}{d\tau} = 0 = 1 + ax_*^2 y_* - (b+1)x_*, \text{ 且}
$$
$$
\frac{dy}{d\tau} = 0 = -ax_*^2 y_* + bx_*.
$$

这对方程很容易求解，得到 $x_* = 1$，$y_* = b/a$。

```python
import numpy as np
from scipy.integrate import solve_ivp
from matplotlib import pyplot as plt
```

```python
def deriv(t, X, a, b):
    """Return the derivatives dx/dtau and dy/dtau."""
    x, y = X
    dxdtau = 1 + a * x**2 * y - (b+1)*x
    dydtau = - a * x**2 * y + b * x
    return dxdtau, dydtau
```

```python
def plot_brusselator(a, b, irow, axes):
    """
    Integrate the Brusselator equations for reactant concentrations a, b
    and plot on the row indexed at irow of the figure axes.

    """

    # Initial and final (scaled) time points.
    taui, tauf = 0, 100
    # Initial (scaled) concentrations of the intermediates.
    x0, y0 = 0, 0
    soln = solve_ivp(deriv, (taui, tauf), (x0, y0),
                     dense_output=True, args=(a, b))

    tau = np.linspace(taui, tauf, 1000)
    x, y = soln.sol(tau)
    axes[irow][0].plot(tau, x, lw=1)
    axes[irow][0].plot(tau, y, lw=1)
    axes[irow][0].legend((r'$x$', r'$y$'), loc='upper right')
    axes[irow][0].set_xlabel(r'$\tau$')
    text_hpos = (tauf - taui) / 2
    axes[irow][0].text(text_hpos, 0.1, f'$a={a}, b={b}$', ha='center')
    axes[irow][1].plot(x, y, lw=1)
    axes[irow][1].set_xlabel(r'$x$')
    axes[irow][1].set_ylabel(r'$y$')
```

```python
fig, axes = plt.subplots(nrows=3, ncols=2, figsize=(6, 8))
# Plot the Brusselator solutions for different reactant concentrations, a and b.
plot_brusselator(1, 0.7, 0, axes)
plot_brusselator(1, 1.8, 1, axes)
plot_brusselator(1, 2.05, 2, axes)

fig.tight_layout()
plt.show()
```

结果图如图 40.1 所示。
事实证明，对于 $(a, b) = (1, 0.7)$ 和 $(1, 1.8)$，布鲁塞尔振荡器是稳定的，中间体浓度收敛于不动点 $(x_*, y_*) = (1, b/a)$。对于 $(a, b) = (1, 2.05)$，中间体浓度进入一个*极限环*。

### P31.1

下面的代码生成了 $^1\text{H}^{35}\text{Cl}$ 在两个温度（100 K 和 600 K）下的模拟光谱。

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

from scipy.constants import physical_constants
# The second radiation constants, c2 = hc/kB, in cm.K
c2 = physical_constants['second radiation constant'][0] * 100
# Speed of light (m.s-1), atomic mass constant (kg) and Boltzmann constant (J.K-1)
c = physical_constants['speed of light in vacuum'][0]
u = physical_constants['atomic mass constant'][0]
kB = physical_constants['Boltzmann constant'][0]
```

```python
df = pd.read_csv('diatomic-data.tab', sep='\s+', index_col=0, na_values='*')

def get_E(v, J, molecule):
    """Return the energy, in cm-1, of the state (v, J) for a molecule."""

    # Get the parameters, replacing NaN values with 0
    prms = df[molecule].fillna(0)
    vfac, Jfac = v + 0.5, J * (J+1)
    Bv = prms['Be'] - prms['alpha_e'] * vfac + prms['gamma_e'] * vfac**2
    Dv = prms['De'] - prms['beta_e'] * vfac
    F = Bv * Jfac - Dv * Jfac**2
    G = prms['we'] * vfac - prms['wexe'] * vfac**2 + prms['weye'] * vfac**3
    return G + F
```

## 40 解答

![](img/7df614eef1330ce1d9472e5f5f680a70_532_0.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_532_1.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_532_2.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_532_3.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_532_4.png)

![](img/7df614eef1330ce1d9472e5f5f680a70_532_5.png)

图 40.1 不同初始（标度化）反应物浓度 a 和 b 下布鲁塞尔振荡器动力学系统的图。左侧绘制了（标度化）中间体浓度的时间依赖性，右侧是相应的相空间图。

```python
def get_states(molecule, states_vmax=2, states_Jmax=50):
    index = pd.MultiIndex.from_tuples(
        ((v, J) for v in range(states_vmax+1) for J in range(states_Jmax+1)),
        names=['v', 'J'])
    states = pd.DataFrame(index=index, columns=('E', 'g'), dtype=float)
    for v, J in index:
        # Set the energy and the degeneracy columns.
        states.loc[(v, J), 'E'] = get_E(v, J, molecule)
        states.loc[(v, J), 'g'] = 2 * J + 1
    # Convert the dtype of the degeneracy column to int.
    return states.convert_dtypes()
```

```python
def get_partition_sum(E0, T):
    E, g = states['E'], states['g']
    # In the partition sum, measure energies from the zero-point level.
    return np.sum(g * np.exp(-c2 * (E-E0) / T))
```

```python
def get_trans(E0, q, T, trans_Jmax=20):
    Jpp_P = np.arange(trans_Jmax, 0, -1)
    Jpp_R = np.arange(0, trans_Jmax)
    Pbranch = [f'P({Jpp})' for Jpp in Jpp_P]
    Rbranch = [f'R({Jpp})' for Jpp in Jpp_R]
    trans = pd.DataFrame(index=np.concatenate((Pbranch, Rbranch)))
    trans['Jpp'] = np.concatenate((Jpp_P, Jpp_R))
    trans['Jp'] = np.concatenate((Jpp_P-1, Jpp_R+1))
    vp, vpp = 1, 0
    for br, (Jpp, Jp) in trans[['Jpp', 'Jp']].iterrows():
        # Store the transition's upper and lower state energies in the trans table,
        # measured from the zero-point level.
        Epp = states.loc[(vpp, Jpp), 'E'] - E0
        Ep = states.loc[(vp, Jp), 'E'] - E0
        nu = Ep - Epp
        # Also calculate the relative intensity, including a Honl-London factor,
        HLfac = Jpp
        if Jp - Jpp == 1:
            HLfac = Jpp + 1
        rS = nu * HLfac / q * np.exp(-c2 * Epp / T) * (1 - np.exp(-c2 * nu / T))
        trans.loc[br, ['Epp', 'Ep', 'nu0', 'rS']] = Epp, Ep, nu, rS
    return trans
```

```python
def fG(nu, nu0, alphaD):
    """Normalized Gaussian function with HWHM alphaD, centered on nu0."""
    N = np.sqrt(np.log(2) / np.pi) / alphaD
    return N * np.exp(-np.log(2) * ((nu - nu0) / alphaD)**2)
```

```python
def fL(nu, nu0, gammaL):
    """Normalized Lorentzian function with HWHM gammaL, centered on nu0."""
    N = 1 / np.pi
    return N * gammaL / ((nu - nu0)**2 + gammaL**2)
```

```python
def get_spec(trans, HWHM, flineshape=fG):
    """Return the spectrum and a suitable wavenumber grid."""
    # Maximum and minimum transition wavenumbers.
    numin, numax = trans['nu0'].min(), trans['nu0'].max()
    # Pad the wavenumber grid by 5 cm-1 at each end
    numin, numax = round(numin) - 5, round(numax) + 5
    nu = np.arange(numin, numax, 0.001)

    spec = np.zeros_like(nu)
    for br, row in trans.iterrows():
        spec += row['rS'] * flineshape(nu, row['nu0'], HWHM)
    spec /= spec.max()
    return nu, spec
```

```python
def calc_spec(T, HWHM, flineshape=fG):
    """Calculate and return the 1-0 rovibrational spectrum at temperature T."""
    E0 = get_E(0, 0, molecule)
    q = get_partition_sum(E0, T)
    trans = get_trans(E0, q, T)
    nu, spec = get_spec(trans, HWHM, flineshape)
    return nu, spec
```

```python
# Process the data for the molecule of interest, (1H)(35Cl).
molecule = '(1H)(35Cl)'
gammaL = 2
states = get_states(molecule)
```

```python
# Read in the experimental transition parameters.
expt_df = pd.read_csv('HITRAN_1H-35Cl_1-0.csv')

def calc_expt_spec(nu, T, HWHM, flineshape=fG):
    """Calculate the experimental spectrum at temperature T."""
    Tref = 296
    E0 = get_E(0, 0, molecule)
    qref = get_partition_sum(E0, Tref)
    q = get_partition_sum(E0, T)
    expt_spec = np.zeros_like(nu)
    for br, row in expt_df.iterrows():
        nu0, Epp = row['nu'], row['elower']
        sw = (row['sw'] * qref / q *
              np.exp(-c2 * Epp / T) / np.exp(-c2 * Epp / Tref) *
              (1 - np.exp(-c2 * nu0 / T)) / (1 - np.exp(-c2 * nu0 / Tref))
              )
        expt_spec += sw * flineshape(nu, nu0, HWHM)
    expt_spec /= expt_spec.max()
    return expt_spec
```

```python
def plot_spectra(nu, spec, expt_spec, T):
    """Plot spec and expt_spec on the same Axes and label."""
    plt.plot(nu, spec, lw=1, label='theory')
    plt.plot(nu, expt_spec, lw=1, label='experiment')
    plt.xlabel(r'$\tilde{\nu}$\;/\mathrm{cm^{-1}}$')
    plt.ylabel(r'$\sigma$ (arb. units)')
    plt.title(f'{T} K')
    plt.legend()
```

## 40 解答

523

## 100 K

![](img/7df614eef1330ce1d9472e5f5f680a70_535_0.png)

图 40.2 100 K 下 $^1\text{H}^{35}\text{Cl}$ 的理论光谱与实验光谱对比。

## 600 K

![](img/7df614eef1330ce1d9472e5f5f680a70_535_1.png)

图 40.3 600 K 下 $^1\text{H}^{35}\text{Cl}$ 的理论光谱与实验光谱对比。

```python
# Temperature, K.
T = 100
# Calculate the spectrum using the calculated line list.
nu, spec = calc_spec(T, gammaL, fL)
# Calculate the spectrum using the experimental line list
expt_spec = calc_expt_spec(nu, T, gammaL, fL)

plot_spectra(nu, spec, expt_spec, T)
```

```python
# Temperature, K.
T = 600
# Calculate the spectrum using the calculated line list.
nu, spec = calc_spec(T, gammaL, fL)
# Calculate the spectrum using the experimental line list
expt_spec = calc_expt_spec(nu, T, gammaL, fL)

plot_spectra(nu, spec, expt_spec, T)
```

100 K 和 600 K 下的光谱分别绘制在图 40.2 和图 40.3 中。总体上吻合良好，但在较高温度下差异更大。

### P33.1

可以根据提供的原子标记，通过矩阵的连接性来构建久期矩阵：

```python
import numpy as np
import matplotlib.pyplot as plt
```

```python
M = np.zeros((10, 10))
M[0,1] = M[1,2] = M[2,3] = M[3,4] = M[4,5] = M[0,5] = 1
M[5,6] = M[6,7] = M[7,8] = M[8,9] = M[0,9] = 1
```

```python
# Calculate the eigenvalues and eigenvectors as before.
E, eigvecs = np.linalg.eigh(M, UPLO='U')
```

```python
# A quick-and-dirty way to calculate the atom positions.
c = np.sqrt(3) / 2
theta = np.radians(np.arange(-60, 300, 60))
pos = np.empty((2, 10))
pos[:, :6] = np.array((np.sin(theta) + c, np.cos(theta)))
theta = np.radians(np.arange(180, 420, 60))
pos[:, 6:] = np.array((np.sin(theta[:4]) - c, np.cos(theta[:4])))

def plot_structure(ax):
    idx = list(range(10)) + [0, 5]
    for i in range(len(idx)-1):
        p1x, p1y = pos.T[idx[i]]
        p2x, p2y = pos.T[idx[i+1]]
        ax.plot([p1x, p2x], [p1y, p2y], lw=2, c='k')

def plot_MOs(i, ax, pos, eigvecs):
    # Plot the molecular framework.
    ax.plot(*pos, c='k', lw=2)
    for j, coeff in enumerate(eigvecs[:,i]):
        ax.add_patch(plt.Circle(pos.T[j], radius=coeff,
                               fc=colors[np.sign(coeff)]))
    # Ensure the circles are circular and turn off axis spines and labels
    ax.axis('square')
    ax.axis('off')

colors = {-1: 'tab:red', 1: 'tab:blue'}
fig, axes = plt.subplots(nrows=5, ncols=2, figsize=(6, 8))
for i in range(10):
    ax = axes[i // 2, i % 2]
    plot_structure(ax)
    plot_MOs(i, ax, pos, eigvecs)
plt.show()
```

结果图如图 40.4 所示。

```python
# Output the energy levels.
print('E / |beta|')
print('-'*18)
for Elevel in E:
    print(f'{-Elevel:>9.3f}')
```

```
E / |beta|
------------------
    2.303
    1.618
    1.303
    1.000
    0.618
   -0.618
   -1.000
   -1.303
   -1.618
   -2.303
```

```python
# Calculate the pi-bond orders.
nocc = [0]*5 + [2]*5
idx = np.where(M == 1)
P = np.sum(nocc * eigvecs[idx,:][0] * eigvecs[idx,:][1], axis=1)
for j, (i, k) in enumerate(zip(*idx)):
    print(f'P{i}{k} = {P[j]:.3f}')
```

```
P01 = 0.555
P05 = 0.518
P09 = 0.555
P12 = 0.725
P23 = 0.603
P34 = 0.725
P45 = 0.555
P56 = 0.555
P67 = 0.725
P78 = 0.603
P89 = 0.725
```

![](img/7df614eef1330ce1d9472e5f5f680a70_538_0.png)

```python
Q = np.sum(nocc * eigvecs**2, axis=1)
Q
```

```
array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

π 电子电荷均匀分布在各个原子上。

### P33.2

```python
import numpy as np
import matplotlib.pyplot as plt
```

根据建议的原子编号，为吡啶结构设置久期矩阵：

```python
M = np.zeros((6, 6))
M[0,0] = 0.5
M[0,1] = M[0,5] = 0.8
M[1,2] = M[2,3] = M[3,4] = M[4,5] = 1
```

```python
# Calculate the eigenvalues and eigenvectors as before.
E, eigvecs = np.linalg.eigh(M, UPLO='U')
```

```python
print('E / |beta| | ', ('  c{:1s}  '*6).format(*'N12345'))
for Elevel, coeffs in zip(E, eigvecs.T):
    print(f'{-Elevel:>9.3f}  | ', ('{: 7.3f}'*6).format(*coeffs))
```

```
E / |beta| | cN c1 c2 c3 c4 c5
    1.849  |  -0.243  0.357 -0.465  0.503 -0.465  0.357
    1.000  |  -0.000  0.500 -0.500 -0.000  0.500 -0.500
    0.667  |   0.564 -0.412 -0.177  0.530 -0.177 -0.412
   -1.000  |   0.000  0.500  0.500 -0.000 -0.500 -0.500
   -1.062  |   0.665  0.234 -0.284 -0.535 -0.284  0.234
   -1.954  |   0.424  0.386  0.414  0.424  0.414  0.386
```

最后，绘制分子轨道图（图 40.5）：

```python
colors = {-1: 'tab:red', 1: 'tab:blue'}
# Arrange the atoms equally around a circle to make a hexagon.
# The first point is included at the end as well to close the ring.
theta = np.radians(np.arange(0, 420, 60))
pos = np.array((np.sin(theta), np.cos(theta)))

def plot_MOs(i, ax, pos, eigvecs):
    # Plot the molecular framework.
    ax.plot(*pos, c='k', lw=2)
    for j, coeff in enumerate(eigvecs[:,i]):
        ax.add_patch(plt.Circle(pos.T[j], radius=coeff,
                               fc=colors[np.sign(coeff)]))
    # Ensure the circles are circular and turn off axis spines and labels
    ax.axis('square')
    ax.axis('off')

# Plot the MO wavefunctions on a 2x3 grid of Axes.
fig, axes = plt.subplots(nrows=2, ncols=3)
for i in range(6):
    plot_MOs(i, axes[i // 3, i % 3], pos, eigvecs)
```

![](img/7df614eef1330ce1d9472e5f5f680a70_540_0.png)

图 40.5 由休克尔理论计算的吡啶 π 分子轨道。

### P34.1

(a) 首先，导入必要的库并定义所使用的函数：

```python
import numpy as np
from scipy.optimize import least_squares, minimize
from scipy.integrate import quad
import matplotlib.pyplot as plt
```

```python
def STO1(r, zeta=1):
    """The normalized 1s Slater-type orbital."""
    return np.sqrt(zeta**3 / np.pi) * np.exp(-zeta * r)

def pGTO(r, alpha):
    """
    The normalized, s-type primitive Gaussian-type orbital with exponent
    parameter alpha.

    """
    return (2 * alpha / np.pi)**0.75 * np.exp(-alpha * r**2)

def GTO(r, prms):
    """
    Return the Gaussian-type orbital psi_NG as a linear expansion
    of primitive Gaussians. The coefficients are packed into prms as
    [c1, alpha1, c2, alpha2, ..., cN, alphaN].

    """
    n = len(prms) // 2
    psi = 0
    for k in range(n):
        c_k, alpha_k = prms[2*k:2*k+2]
        psi += c_k * pGTO(r, alpha_k)
    return psi
```

```python
def get_c1(red_prms):
    """
    Determine the value of c1 that normalizes the STO-NG function described
    by the coefficients red_prms = [alpha1, c2, alpha2, ..., cN, alphaN].

    """

    def resid(c1):
        """Return the difference between <Psi_NG|Psi_NG> and unity."""
        prms = np.concatenate((c1, red_prms))
        I = quad(lambda r: GTO(r, prms)**2 * r**2, 0, np.inf)[0] * 4 * np.pi
        return I - 1

    c1guess = 0.1
    fit = least_squares(resid, [c1guess])
    return fit.x[0]
```

要拟合离散化的 STO，可以使用 SciPy 的 curve_fit 方法，或者定义一个函数来返回 $\psi^{3G}$ 的值与 $\phi_1^S(r_i, 1)$ 的值之间的均方根差：

```python
r = np.linspace(0, 5, 500)
phi_S = STO1(r)

def STO_NG_resid(fit_prms):
    c1 = get_c1(fit_prms)
    prms = np.concatenate(([c1], fit_prms))
    psi_NG = GTO(r, prms)
    return psi_NG - phi_S

def rms_resid(fit_prms):
    resid = STO_NG_resid(fit_prms)
    return np.sqrt(np.mean(resid**2))
```

拟合倾向于偏离到参数的不合理值，因此从那些为最大化重叠（示例 E34.2）而拟合的 $c_k$ 和 $\alpha_k$ 值开始，并将参数值约束在区间 [0, 15] 内：

```python
# Initial guesses for alpha1, c2, alpha2, c3, alpha3.
x0 = [0.1099509 , 0.53494108, 0.40671275, 0.15398082, 2.23376247]
fit = least_squares(STO_NG_resid, x0, bounds=(0, 15))
#fit = minimize(rms_resid, x0, bounds=[(0, 15)] * len(x0))
```

现在，像之前一样，通过找到使 $\psi^{3G}$ 归一化的 $c_1$ 来完成参数集：

```python
c1 = get_c1(fit.x)
prms3 = np.concatenate(([c1], fit.x))
prms3
```

```
array([ 0.78430464,  0.18827274,  0.30768249,  1.15546627,  0.02577338,
       14.36592071])
```

并计算能量的期望值：

```python
def func(r, prms):
    """
    Return the integrand for the expectation value of the energy of the STO-NG
    function defined by prms = [c1, alpha1, c2, alpha2, ..., cN, alphaN],
    <phi_NG | H | phi_NG> as a function of the electron-nucleus distance, r.
    """

    phi_NG = GTO(r, prms)
    N = len(prms) // 2
    rhs = 0
    for k in range(N):
        ck, alphak = prms[2*k:2*k+2]
        rhs += ck * (3 * alphak - 2 * (alphak * r)**2 - 1/r) * pGTO(r, alphak)
    return phi_NG * rhs * 4 * np.pi * r**2

def get_E(prms):
    E = quad(func, 0, np.inf, args=(prms,))[0]
    return E

Eexact = -0.5
E = get_E(prms3)
error = abs((E - Eexact) / Eexact) * 100
print(f'STO-{N}G: {E:.4f} Eh, error = {error:.2f}%')
```

```
STO-3G: -0.4935 Eh, error = 1.30%
```

这显然比最大化重叠的方法（误差为1.02%）稍差。

(b) 为了最小化 <E>，我们现在几乎具备了所有需要的条件。定义一个函数，根据一组拟合参数返回能量，并使用与之前相同的初始猜测值：

```python
def fit_E(fit_prms):
    c1 = get_c1(fit_prms)
    prms = np.concatenate(([c1], fit_prms))
    return get_E(prms)

x0 = [0.1099509 , 0.53494108, 0.40671275, 0.15398082, 2.23376247]
fit3 = minimize(fit_E, x0)
```

```
fit3
```

```
fun: -0.4969792526930734
hess_inv: array([[ 6.30944422e-01, -1.72680979e+00,  3.33980741e+00,
       -4.24532064e-01,  2.39658646e+01],
       [-1.72680979e+00,  6.27166742e+00, -1.07781939e+01,
        1.22715725e+00, -6.48771540e+01],
       [ 3.33980741e+00, -1.07781939e+01,  2.69793989e+01,
       -4.02071355e+00,  2.27087973e+02],
       [-4.24532064e-01,  1.22715725e+00, -4.02071355e+00,
        8.56241240e-01, -4.59201975e+01],
       [ 2.39658646e+01, -6.48771540e+01,  2.27087973e+02,
       -4.59201975e+01,  3.03750558e+03]])
jac: array([5.59538603e-06, 4.42564487e-06, 2.30595469e-06, 4.26545739e-06,
       4.43309546e-07])
message: 'Optimization terminated successfully.'
nfev: 186
nit: 28
njev: 31
status: 0
success: True
x: array([0.15137657, 0.40788764, 0.68128952, 0.07047645, 4.50030797])
```

这次我们可以直接从 `fit3` 对象中读取 $\langle E \rangle$：

```python
E = fit3.fun
error = abs((E - Eexact) / Eexact) * 100
print(f'STO-{N}G: {E:.4f} Eh, error = {error:.2f}%')
```

```
STO-3G: -0.4970 Eh, error = 0.60%
```

这次能量的误差更小了，这大概是使用 STO-3G 收缩高斯函数所能达到的最佳结果。

### P34.2

首先，计算以下过程中涉及物种的标准摩尔生成吉布斯自由能

$$\text{CO(g)} + \text{H}_2\text{O(g)} \rightleftharpoons \text{H}_2\text{(g)} + \text{CO}_2\text{(g)}$$

$$\text{CH}_4\text{(g)} + \text{H}_2\text{O(g)} \rightleftharpoons \text{CO(g)} + 3\text{H}_2\text{(g)}$$

使用从 `thermo-data.csv` 读取的热力学数据以及示例 E31.2 中给出的 Shomate 方程。

```python
import numpy as np
from scipy.constants import R   # Gas constant, J.K-1.mol-1
import pandas as pd
from scipy.optimize import minimize

# Standard pressure, Pa.
pstd = 1.e5

# Read in the thermodynamic data, strip stray spaces from the column names.
df = pd.read_csv('thermo-data.csv', comment='#', index_col=0)
df.columns = df.columns.str.strip()

def get_DfH(formula, T):
    """Return the standard molar enthalpy of formation of formula at T K."""
    s = df.loc[formula]
    t = T / 1000
    return (s.DfHo_298 + s.A * t + s.B * t**2 / 2 + s.C * t**3 / 3
            + s.D * t**4 / 4 - s.E / t + s.F - s.H)

def get_S(formula, T):
    """Return the standard molar entropy of formula at T K."""
    s = df.loc[formula]
    t = T / 1000
    return (s.A * np.log(t) + s.B * t + s.C * t**2 / 2 + s.D * t**3 / 3
            - s.E / 2 / t**2 + s.G)

def get_DfG(formula, T):
    DfHo = get_DfH(formula, T)
    So = get_S(formula, T)
    DfGo = DfHo - T * So / 1000
    return DfGo
```

```python
# The conditions of the reaction mixture.
T = 1000      # K
ptot = 4.e5   # Pa
species = ('CO', 'H2O', 'H2', 'CO2', 'CH4')

# Calculate the standard Gibbs free energy of formation at temperature T.
DfGo = {}
for formula in species:
    DfGo[formula] = get_DfG(formula, T)
```

需要最小化的函数是反应混合物的总吉布斯自由能，

$$nG = \sum_J n_J \Delta_f G_J^\ominus + RT \sum_J n_J \ln \left( x_J \frac{p_{\text{tot}}}{p^\ominus} \right).$$

```python
def nG(narr):
    """Return the total Gibbs free energy of the reaction mixture."""
    ntot = sum(narr)
    ret = 0
    for i, n in enumerate(narr):
        formula = species[i]
        x = n / ntot
        ret += n * (DfGo[formula] * 1000 + R * T * np.log(x * ptot/pstd))
    return ret
```

现在进行拟合，并对每种原子的量（必须保持不变）和物种的量（必须非负）施加适当的约束。

```python
# Initial amounts
n0 = {'CO': 0, 'H2O': 1.5, 'H2': 0, 'CO2': 0, 'CH4': 2}
# We start with this number of carbon, oxygen and hydrogen atoms
# and must keep them constant.
nC = n0['CO'] + n0['CO2'] + n0['CH4']
nO = n0['CO'] + n0['H2O'] + 2*n0['CO2']
nH = 2*n0['H2O'] + 2*n0['H2'] + 4*n0['CH4']

# The constraints for the fit: conserve the number of moles of each
# atom and ensure that the amounts of each compound is positive.
# n[0]   n[1]   n[2]   n[3]   n[4]
# CO     H2O    H2     CO2    CH4
cons = [{'type': 'eq', 'fun': lambda n: n[0] + n[1] + 2*n[3] - nO},    # O atoms
        {'type': 'eq', 'fun': lambda n: n[0] + n[3] + n[4] - nC},      # C atoms
        {'type': 'eq', 'fun': lambda n: 2*n[1] + 2*n[2] + 4*n[4] - nH},# H atoms
        {'type': 'ineq', 'fun': lambda n: n[0]},                        # nCO  > 0
        {'type': 'ineq', 'fun': lambda n: n[1]},                        # nH2O > 0
        {'type': 'ineq', 'fun': lambda n: n[2]},                        # nH2  > 0
        {'type': 'ineq', 'fun': lambda n: n[3]},                        # nCO2 > 0
        {'type': 'ineq', 'fun': lambda n: n[4]},                        # nCH4 > 0
       ]

# Use the Sequential Least Squares Programming (SLSQP) algorithm, which allows
# constraints to be specified.
# The initial guess composition is somewhat arbitrary, but should be
# consistent with the constraints.
ret = minimize(nG, (0.5, 0.25, 1, 0.375, 1.125), method="SLSQP",
               constraints=cons)
ret
```

```
fun: -1260147.0829021323
jac: array([-327859.5625  , -458495.46875 , -138946.      , -647409.296875,
       -286201.78125 ])
message: 'Optimization terminated successfully'
nfev: 70
nit: 11
njac: 11
status: 0
success: True
x: array([0.7840544 , 0.40727639, 2.96950161, 0.15433461, 1.061611  ])
```

```python
print(f'T = {T} K, ptot = {ptot/1.e5} bar')
print('Equilibrium composition (mol)')
for i, formula in enumerate(species):
    print(f'{formula:>3s}: {ret.x[i]:.3f}')
```

```
T = 1000 K, ptot = 4.0 bar
Equilibrium composition (mol)
CO: 0.784
H2O: 0.407
H2: 2.970
CO2: 0.154
CH4: 1.062
```

### P35.1

SymPy 可以直接处理这些代数和微积分问题。

```python
import sympy as sp
x = sp.Symbol('x', real=True)
```

(a)

```python
expr = (x**3 - 1) / x**2 / (x - 2)**3
expr
```

$$\frac{x^3 - 1}{x^2 (x - 2)^3}$$

```python
sp.apart(expr)
```

$$-\frac{3}{16(x-2)} + \frac{5}{4(x-2)^2} + \frac{7}{4(x-2)^3} + \frac{3}{16x} + \frac{1}{8x^2}$$

(b)

```python
expr = (x**3 + 14) / (x**3 - 3*x**2 + 8*x)
expr
```

$$\frac{x^3 + 14}{x^3 - 3x^2 + 8x}$$

```python
sp.apart(expr)
```

$$\frac{5x - 11}{4(x^2 - 3x + 8)} + 1 + \frac{7}{4x}$$

(c)

```python
expr = 1 / (4 - x)**2
expr
```

$$\frac{1}{(4 - x)^2}$$

```python
sp.integrate(expr, (x, -sp.oo, 2))
```

$$\frac{1}{2}$$

(d) 在该积分的通常应用中，$a$ 和 $b$ 被假定为实数且为正，$c$ 被假定为实数：

```python
a, b = sp.symbols('a b', real=True, positive=True)
c = sp.symbols('c', real=True)
sp.integrate(sp.exp(-a * x**2) * sp.exp(-b * (x-c)**2),
             (x, -sp.oo, sp.oo)).simplify()
```

$$\frac{\sqrt{\pi} e^{-\frac{abc^2}{a+b}}}{\sqrt{a+b}}$$

注意，由于两个高斯函数（位于不同中心）的乘积可以写成另一个高斯函数，因此该积分与

$$\int_{-\infty}^{\infty} e^{-(a+b)x^2} \, dx$$

成正比。

(e)

```python
n = sp.Symbol('n', integer=True)
sp.summation(1/n**2, (n, 1, sp.oo))
```

$$\frac{\pi^2}{6}$$

### P35.2

首先，导入 SymPy 并定义一些符号：

```python
import sympy as sp
x = sp.Symbol('x', real=True)
n = sp.symbols('n', integer=True, positive=True)
L = sp.symbols('L', real=True, positive=True)
```

```python
psi = sp.sin(n * sp.pi * x / L)
I = sp.integrate(psi**2, (x, 0, L)).simplify()
N = sp.sqrt(1/I)
N
```

$$\frac{\sqrt{2}}{\sqrt{L}}$$

```
psi = N * psi
psi
```

$$\frac{\sqrt{2} \sin\left(\frac{\pi n x}{L}\right)}{\sqrt{L}}$$

$\langle x \rangle$ 和 $\langle p_x \rangle$ 的值如下：

```
Ex, Ep = L/2, 0
```

$\langle x^2 \rangle$ 的值可以通过直接积分求得：

$$\langle x^2 \rangle = \int_0^L \psi^*(x) x^2 \psi(x) \, dx$$

```
Ex, Ep = L/2, 0
Ex2 = sp.integrate(x**2 * psi**2, (x, 0, L))
Ex2.simplify()
```

$$\frac{L^2}{3} - \frac{L^2}{2\pi^2 n^2}$$

算符 $\hat{p}_x^2 = -\hbar^2 \frac{d^2}{dx^2}$，因此

$$\langle \hat{p}_x^2 \rangle = -\hbar^2 \int_0^L \psi^*(x) \frac{d^2 \psi(x)}{dx^2} \, dx$$

```
hbar = sp.Symbol('hbar', real=True, positive=True)
Ep2 = -hbar**2 * sp.integrate(psi * sp.diff(psi, x, 2), (x, 0, L))
Ep2
```

$$\frac{\pi^2 \hbar^2 n^2}{L^2}$$

$x$ 和 $p_x$ 的标准差不确定度为：

```
Delta_x = sp.sqrt(Ex2 - Ex**2).simplify()
Delta_p = sp.sqrt(Ep2 - Ep**2).simplify()
print(Delta_x.simplify())
print(Delta_p.simplify())
```

```
L*sqrt(3*pi**2*n**2 - 18)/(6*pi*n)
pi*hbar*n/L
```

```
unc_prod = (Delta_x * Delta_p).simplify()
print(unc_prod)
```

```
hbar*sqrt(3*pi**2*n**2 - 18)/6
```

这是不确定度的乘积 $\Delta x \Delta p_x$。其值随 $n$ 单调递增，并在 $n = 1$ 时取得最小值：

```
unc_prod.subs(n, 1)
```

$$\frac{\hbar\sqrt{-18 + 3\pi^2}}{6}$$

由于 $\pi$ 略大于 3，这显然大于 $\hbar/2$，但为了验证，将其除以 $\hbar/2$ 并计算（预期值大于 1）：

```
(unc_prod.subs(n, 1) * 2 / hbar).evalf()
```

1.13572361677322

因此，海森堡不确定性原理得到满足。

### P38.1

本练习所需的导入如下：

```
import psi4
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import fortecubeview
```

定义一个函数来返回由两个原子符号标识的双原子分子的波函数和轨道能量将很有帮助：

```
def get_wfn(atom1, atom2):
    # Initial-guess atom locations with the bond length 1 A.
    molecule = psi4.geometry(
        f"""
        {atom1} 0 0 -0.5
        {atom2} 0 0  0.5
        """)
    # Optimize the geometry.
    E, wfn = psi4.optimize('b3lyp/cc-pvdz', molecule=molecule, return_wfn=True)
    return molecule, wfn

def get_wfn_and_energies(atom1, atom2):
    """
    Calculate the wavefunction and list of orbitals for the diatomic
    molecule with atoms atom1 and atom2.
    """

    molecule, wfn = get_wfn(atom1, atom2)

    irrep_map = {'Ag': 'sigma_g', 'B1u': 'sigma_u', 'B3u': 'pi_u',
                 'B2u': 'pi_u', 'B3g': 'pi_g', 'B2g': 'pi_g'}
    # Get the irreducible representations and arrays of orbital
    # energies corresponding to each of them.
    irreps = molecule.irrep_labels()
    MO_energies = wfn.epsilon_a().to_array()
    # Build a list of (irrep, energy) tuples.
    energy_list = []
    for irrep, Earray in zip(irreps, MO_energies):
        # Relabel the irrep from the D2h to Dinfh point group.
        Dinfh_irrep = irrep_map.get(irrep)
        if Dinfh_irrep:
            # LaTeX format for orbital symmetry label, preceeded by running index.
            energy_list.extend([[f'{i+1}\{Dinfh_irrep}', E]
                                for i,E in enumerate(Earray)])
    # Sort the list into ascending order of energy.
    energy_list.sort(key=lambda t: t[1])
    return molecule, wfn, energy_list
```

```
# Perform the calculation for N2.
N2, N2wfn, N2energies = get_wfn_and_energies('N', 'N')
```

```
# Perform the calculation for F2.
F2, F2wfn, F2energies = get_wfn_and_energies('F', 'F')
```

```
def plot_MO_energies(ax, wfn, MO_energies):
    """Plot an MO diagram on Axes ax."""

    # total number of electrons (alphas and betas).
    nelec = int(sum(nocc.sum() for nocc in wfn.occupation_a().to_array())
               + sum(nocc.sum() for nocc in wfn.occupation_b().to_array()))

    LHlflag = True
    LHeflag = True
    electron_scatter = np.zeros((nelec, 2))
    i = 0
    for irrep, E in MO_energies:
        label = False
        if 'sigma' in irrep:
            # sigma orbital levels are centred and labeled.
            cx = 0.5
            label = True
        elif LHlflag:
            # Lefthand pi orbital level isn't labeled.
            cx = -0.1
            LHlflag = False
        else:
            # Righthand pi orbital level is labeled.
            cx = 1.1
            LHlflag = True
            label = True
        # The level is plotted as a short black line.
        ax.plot([cx-0.5, cx+0.5], [E, E], c='k')

        if label:
            # Annotate with the numbered irrep label, to the right of the level.
            ax.annotate(f'${irrep}$', xy=(cx+0.7, E), va='center')

        # Add electrons to the scatter plot array as long as there are some
        # left to occupy the current orbital under consideration.
        nocc = 0
        while nelec and nocc<2:
            dx = 0.15 - nocc*0.3
            electron_scatter[i] = cx + dx, E
            LHefflag = not LHefflag
            nelec -= 1
            nocc +=1
            i += 1
    ax.scatter(*electron_scatter.T, fc='r')
```

```
ax.set_xlim(-4, 4)
ax.set_ylim(-1.5, 0.5)
ax.set_xticks([])

fig, axes = plt.subplots(nrows=1, ncols=2)
plot_MO_energies(axes[0], N2wfn, N2energies)
axes[0].set_ylabel('$E /E_h$')
plot_MO_energies(axes[1], F2wfn, F2energies)
axes[1].set_yticks([])
```

上述代码生成的分子轨道图如图 40.6 所示。

可以使用 `fortecubeview` 可视化分子轨道。首先，创建目录 `N2-cubes/`，然后运行下面的代码单元格，为 $N_2$ 的电子密度和前九个轨道生成 cube 文件。

```
psi4.set_options({"writer_file_label":"N2"})
psi4.set_options({
    'CUBEPROP_TASKS': ['ORBITALS', 'DENSITY'],
    'CUBEPROP_ORBITALS': list(range(9)),
    'CUBEPROP_FILEPATH': 'N2-cubes'
})
psi4.cubeprop(N2wfn)
```

```
fortecubeview.plot(path='N2-cubes', width=500, height=500, sumlevel=0.7,
                  opacity=0.7)
```

最低未占据分子轨道的 `fortecubeview` 小部件可视化示例如图 40.7 所示。

## 索引

- @ 运算符, 191, 194
- abs (内置函数), 9, 10
- 乙酸, 16
- 酸解离, 17
- add (集合方法), 69
- 绝热过程, 185, 189
- all (内置函数), 42, 48
- 氨, 18
- Anaconda (Python 发行版), 3, 156, 442
- and (逻辑运算符), 41
- any (内置函数), 42, 48
- append, 32, 34
- 应用程序编程接口 (API), 155, 442
- 阿伦尼乌斯方程, 20, 213, 218
- ASCII (字符编码), 78, 112
- 关联拉盖尔多项式, 458
- 关联数组 参见 dict 70
- 原子构型, 51
- 原子形状因子, 361
- 原子轨道, 175, 291, 458
- 原子光谱学, 466
- 增强赋值, 12
- 轴 (NumPy 数组的), 90
- 共沸物, 120
- 配平化学反应, 202
- 别洛索夫-扎博廷斯基反应, 282
- 苯, 372
- 最佳拟合线, 215
- 二分法 (求根算法), 293
- 黑体, 258
- 沸点, 47
- 布尔索引 (NumPy 数组的), 91
- bool (Python 类型), 43
- 玻恩-奥本海默近似, 420
- 括号法 (连续函数的极小值), 250
- 括号法 (连续函数的根), 293
- break 语句, 44
- 布伦特算法 (求根方法), 293
- 广播 (NumPy 数组操作), 196
- 巴克敏斯特富勒烯, 373
- 内置函数, 9, 58
- 凯莱表, 209
- 质心, 208
- 离心畸变, 305, 311, 325
- 链式索引 (pandas), 340
- 查普曼循环, 279
- 字符编码, 78
- 化学文件格式, 147
- 化学势, 382
- Chemistry WebBook (NIST 数据库), 156
- ChemSpider, 155
- 克劳修斯-克拉佩龙方程, 21
- close (文件对象方法), 76
- CML (化学文件格式), 151
- 代码单元格 (Jupyter), 124
- 码点, 78
- 注释 (Python 语法), 6
- 交换性, 398
- 比较运算符, 41
- 复数, 10
- 复数, 6, 10
- 计算化学, 442
- 计算机代数, 397
- 约束最小二乘拟合, 379
- 上下文管理器, 77
- continue 语句, 45
- 等高线图, 176
- copy (列表方法), 66
- 对应原理, 266
- 库仑积分, 422
- count 方法, 26, 483
- cp1252 (字符编码), 78
- 晶格, 75
- 阻尼谐振子, 410
- 数据结构, 64

541

## 索引

def, 54
默认参数, 55
dict, 70
字典 *参见* dict 70
微分方程, 272, 410
衍射, 318, 360
（聚合物的）分散性, 96
解离能, 267
除以零, 13
文档字符串, 56
饮用水, 98
（NumPy 数组的）dtype, 85, 112
dtype (pandas), 333

有效核电荷, 468
本征值, 199, 369
本征向量, 199, 369
爱因斯坦温度, 61
电化学, 144
椭圆坐标（双中心）, 422
生成焓, 18
Enthought 部署管理器, 3
enumerate 内置函数, 34, 37
酶动力学, 227
（SymPy 表达式的）相等性, 403
equals (SymPy 方法), 403
平衡常数, 18, 350, 352, 381
误差棒, 174
误差传播, 230, 233
转义字符, 23, 77
异常（Python 错误）, 13, 45
交换积分, 422
extend, 32
广延性质, 184

f-string, 28
False, 41, 43, 91
（Markdown 中字面文本的）围栏, 130
文件对象, 76
热力学第一定律, 185
拟合, 169, 213, 229, 326, 330
（多项式）拟合, 169, 214
密歇根州弗林特市, 98
浮点数, 6
浮点数, 6, 7, 10, 13, 27, 46, 85, 171, 199
Fock 矩阵, 439
力常数, 260, 308
for 循环, 31
fortecubeview, 452, 453
傅里叶级数, 179
函数, 8, 54
函数参数, 54

高斯函数（二维）, 178
高斯线型, 357, 392
get (dict 方法), 70
吉布斯自由能, 19, 381
全局作用域, 57

格罗特里安图, 475, 476
H2+, 420
休克尔理论（分子轨道）, 367
谐振子, 240, 260, 278, 413
哈特里原子单位, 252, 385, 420, 429
哈特里-福克方法, 433, 444
热量, 185
热容, 61, 186
氦原子, 242
厄米多项式, 261
厄米矩阵, 200
海森矩阵, 248
烃, 73

id (内置函数), 66
理想气体, 185
if ... elif ... else 语法, 41
（某些 Python 对象的）不可变性, 25, 66
import, 7
InChI 和 InChIKey（化学标识符）, 152
IndexError 异常, 46
（序列的）索引, 24, 87
index (列表方法), 67, 112
index (序列方法), 26
if ... elif ... else 语法, 43
inf (浮点数), 14
无限循环, 45
in (成员运算符), 42
安装 Python, 3
int, 6
整数除法, 7
集成开发环境 (IDE), 5
强度性质, 184
内能, 184
电离能, 473
同位素异构体, 154
items (字典方法), 71
迭代弱酸近似, 48

雅可比矩阵, 248, 416
join (字符串方法), 35
Jupyter Notebook, 102, 122

KeyError 异常, 46, 70
keys (字典方法), 71
关键字参数, 55
动力学, 114, 213, 272

拉格朗日乘子, 439
lambda (匿名) 函数, 59, 236
拉普拉斯算子, 415, 457
用于化学方程式的 LaTeX, 143
用于数学的 LaTeX, 134
len (内置函数), 26, 58, 64
伦纳德-琼斯势, 106, 169
极限环, 285
LinAlgError 异常, 198, 199, 202, 216
线图 (Matplotlib), 102
线性代数, 191, 197

线性方程组（求解）, 201
线性最小二乘拟合, 213, 229, 326, 330
线性回归, 214, 307
Lineweaver–Burk 图, 228
列表, 31, 64, 82
列表推导式, 34, 48
局部作用域, 57
逻辑运算符, 41, 92
洛伦兹线型, 357
lower (字符串方法), 26, 483

Markdown, 125
Markdown 单元格 (Jupyter), 124, 134
Markdown 字体样式, 127
Markdown 图片, 132
Markdown 链接, 129
Markdown 列表, 127
Markdown 表格, 131
Markdown 视频, 132
质谱, 315
math 模块, 7, 397
Matplotlib, 102
Matplotlib 颜色, 104
Matplotlib 线型, 105
Matplotlib 标记属性, 105
Matplotlib 标记样式, 104
矩阵, 139, 191, 193
矩阵行列式, 198
矩阵逆, 198
矩阵幂, 197
矩阵的迹, 201
最大化 *参见* 最小化 247
麦克斯韦-玻尔兹曼分布, 109, 185
熔点, 47, 474
米氏方程, 227
最小化, 247
取模运算符, 7
Molfile (化学文件格式), 150
转动惯量, 206, 300, 308
莫尔斯振子, 267, 325
（某些 Python 对象的）可变性, 32, 64, 71

NameError 异常, 46
ndarray.ravel, 164
ndarray.reshape, 164, 193
ndarray.shape, 164
ndarray.T, *参见* ndarray.transpose 165
ndarray.transpose, 165, 192
牛顿-拉弗森方法（求根算法）, 294
噪声, 317
非线性拟合, 378
正规方程, 215, 216, 229
非数字, NaN, 13, 91, 98
not in (成员运算符), 42
not (逻辑运算符), 41
（矩阵的）零度, 205
数值积分, 236
NumPy, 82

NumPy 数组, 84
numpy.set_printoptions, 171
numpy.allclose, 172
numpy.arange, 86
numpy.argmax, 90, 469
numpy.argmin, 90
numpy.array, 84
numpy.atleast_1d, 165
numpy.atleast_2d, 165
numpy.atleast_3d, 165
numpy.average, 97
numpy.clip, 317
numpy.concatenate, 165
numpy.cross, 192
numpy.dot, 191, 194
numpy.empty, 86
numpy.eye, 194
numpy.flatnonzero, 316
numpy.genfromtxt, 92, 98
numpy.hstack, 166
numpy.isclose, 171, 374
numpy.linalg, 197, 369
numpy.linalg.det, 198
numpy.linalg.eig, 199
numpy.linalg.eigh, 200, 369, 372, 374
numpy.linalg.eigvals, 200
numpy.linalg.eigvalsh, 200
numpy.linalg.inv, 198
numpy.linalg.lstsq, 216, 330
numpy.linalg.matrix_power, 197
numpy.linalg.matrix_rank, 205
numpy.linalg.norm, 197, 444
numpy.linalg.solve, 201
numpy.linspace, 84
numpy.max, 89
numpy.mean, 89
numpy.meshgrid, 167, 426, 436, 464
numpy.min, 89
numpy.nanargmax, 112
numpy.nanmax, 91, 98, 366
numpy.nanmean, 91, 98
numpy.nanmedian, 98
numpy.nanmin, 91
numpy.nanstd, 98
numpy.newaxis, 192
numpy.nonzero, 316
numpy.ones, 85
numpy.polyfit, 171
numpy.polynomial, 168, 244, 252
numpy.stack, 166
numpy.std, 89
numpy.sum, 89, 92
numpy.tile, 167
numpy.trace, 201
numpy.var, 89
numpy.vstack, 166
numpy.zeros, 85

open 内置函数, 76
运算符优先级, 7
常微分方程, 272
俄勒冈振荡器, 282
or (逻辑运算符), 41
超定方程组, 214
溢出, 14
重叠积分, 367
臭氧, 279
pandas, 333
pandas.DataFrame, 338, 451
pandas.DataFrame.argmax, 344
pandas.DataFrame.argmin, 344
pandas.DataFrame.describe, 346
pandas.DataFrame.drop, 341
pandas.DataFrame.idxmax, 344
pandas.DataFrame.idxmin, 344
pandas.DataFrame.iloc, 341
pandas.DataFrame.iterrows, 357
pandas.DataFrame.loc, 340
pandas.DataFrame.max, 344
pandas.DataFrame.mean, 345
pandas.DataFrame.median, 346
pandas.DataFrame.min, 344
pandas.DataFrame.rename, 339
pandas.DataFrame.std, 346
pandas.DataFrame.to_csv, 347
pandas.DataFrame.var, 346
pandas.MultiIndex, 355
pandas.RangeIndex, 334
pandas.read_csv, 346, 350
pandas.Series, 333
pandas.Series.dropna, 338
pandas.Series.isnull, 338
pandas.Series.notnull, 338
pandas.Series.sort_index, 336
pandas.Series.sort_values, 336
pandas.Series.values, 338
箱中粒子, 252
配分函数, 301, 356
寻峰, 315
置换群, 209
物理常数, 172
普朗克分布, 258
极化率, 472
聚合物, 95
Polynomial.convert, 170
Polynomial.deriv, 169
Polynomial.fromroots, 168
Polynomial.integ, 169
Polynomial.roots, 168
pop (集合方法), 69
位置参数, 55
粉末衍射, 360
优先级, 42
主转动惯量, 207, 309
print (内置函数), 23

Psi4, 442
psi4.geometry, 443
psi4.optimize, 445
PubChem, 155, 443
pyplot, 102
pyplot.annotate, 328
pyplot.Circle, 370
pyplot.contour, 176
pyplot.contourf, 177
pyplot.errorbar, 174
pyplot.fill_between, 110
pyplot.hlines, 270
pyplot.legend, 104
pyplot.plot, 102
pyplot.scatter, 106
pyplot.show, 102
pyplot.text, 108, 466
pyplot.title, 102
pyplot.vlines, 265
pyplot.xlabel, 102
pyplot.xlim, 106, 117
pyplot.ylabel, 102
pyplot.ylim, 106, 117
Python(x,y), 4
求积 *参见* 数值积分 236
量纲分析, 95, 142
四次振子, 258, 295
range (内置函数), 33, 334
拉乌尔定律, 118
原始单元格 (Jupyter), 124
原始字符串, 23
read (文件方法), 77
readline (文件方法), 77
readlines (文件方法), 77
Redlich-Kister 方程, 224
约化质量, 260, 300
removeprefix (字符串方法), 26
remove (集合方法), 69
removesuffix (字符串方法), 26
replace (字符串方法), 26
保留关键字, 12
reshape (NumPy 数组方法), 86
共振稳定化, 370
return, 54
参宿七（恒星）, 258
刚性转子模型, 300
求根, 291, 406
转动常数, 207, 301, 309
转动光谱学, 300
round (内置函数), 9
里德伯常数, 465
标量（点）积, 191
scipy.constants, 172, 258
scipy.integrate.dblquad, 237
scipy.integrate.quad, 236, 386
scipy.integrate.solve_ivp, 272

## 索引

scipy.integrate.tplquad, 237
scipy.optimize, 247, 291
scipy.optimize.curve_fit, 379, 393
scipy.optimize.least_squares, 378
scipy.optimize.minimize, 247, 386
scipy.optimize.minimize_scalar, 250
scipy.optimization.root_scalar, 291
scipy.signal.find_peaks, 318, 327
scipy.special.assoc_laguerre, 459
scipy.special.sph_harm, 464
作用域, 57, 276
久期行列式, 368
久期方程（休克尔理论中）, 367
选择定则, 301
序列（Python对象类型）, 31
级数展开, 409
级数（SymPy表达式方法）, 409
集合, 68
屏蔽, 468
Shomate方程, 350
打靶法（微分方程求解）, 295
斯莱特型轨道, 385, 468
切片（序列的）, 25
SMILES（化学文件格式）, 147
溶解度, 108
sorted（内置函数）, 67
sort（列表方法）, 60, 67
声速, 15
球谐函数, 300, 458, 464
split（字符串方法）, 35
状态函数, 184
统计（NumPy数组方法）, 89
稳态近似, 114
刚性常微分方程, 277
斯特林循环, 187
str, 22
步长（序列的）, 25
字符串, 22
字符串格式化, 27
字符串字面量, 22, 56
strip（字符串方法）, 26, 60
结构因子（晶体衍射）, 361
subs（SymPy表达式方法）, 399
求和, 409
曲面图, 177, 426, 464
符号计算 见 计算机代数 397
符号微分, 407
符号积分, 407
对称陀螺, 309
SymPy, 397, 421
SymPy方程求解, 403
sympy.apart（部分分式分解）, 401
sympy.cancel, 401
sympy.collect, 401
sympy.diff, 407
sympy.Eq, 403
sympy.expand, 401
sympy.expand_trig, 402
sympy.factor, 401
sympy.init_printing(), 400
sympy.integrate, 407
sympy.lambdify, 412, 426, 435
sympy.linsolve, 405, 411
sympy.Matrix, 406
sympy.nonlinsolve, 406
sympy.roots, 406
sympy.simplify, 400
sympy.solve, 404
sympy.solveset, 404
sympy.Symbol, 398
sympy.symbols, 398
sympy.trigsimp, 402
SyntaxError异常, 11, 46, 403
泰勒级数, 230, 409
热力学循环, 184
热力学, 184
回溯, 45
转置, 165, 192, 193
特鲁顿规则, 81
True, 41, 43, 91
真值性, 43
try...except语法, 46
隧穿（量子力学）, 240, 263
元组, 12, 59, 67
类型（Python对象的）, 6, 10
TypeError异常, 46, 67
不确定度, 229
欠定（方程组）, 203, 405
下溢, 14
Unicode, 24
单位, 141
update（字典方法）, 71
update（集合方法）, 69
upper（字符串方法）, 26
UTF-8（字符编码）, 78, 112
ValueError, 46
ValueError异常, 46
values（字典方法）, 71
范德华状态方程, 49, 220
范德华力, 474
变量, 11
变分原理, 252, 413
向量, 191
向量（叉）积, 192
向量点积, 191
向量化, 84
振动倍频带, 268
振动光谱, 260, 325, 354
视图（NumPy数组的）, 86, 88
视图（pandas DataFrame的）, 340
维里系数, 93
维里状态方程, 220
水煤气变换反应, 352, 382, 396
弱酸, 16
while循环, 44
维恩位移定律, 258
维基百科, 154
WinPython, 4
with关键字, 77
功（热力学）, 185
write（文件方法）, 77
XML, 151
XYZ（化学文件格式）, 148, 207
ZeroDivisionError异常, 13, 46, 511
zip内置函数, 35
Z-矩阵, 443, 453