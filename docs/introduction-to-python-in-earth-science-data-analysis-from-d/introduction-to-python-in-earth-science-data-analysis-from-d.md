# 地球科学数据分析 Python 入门指南：从描述性统计到机器学习（斯普林格地球科学、地理与环境教材）


## Springer 地球科学、地理与环境教科书系列

Springer 教科书系列出版了涵盖地球科学、地理与环境科学的广泛教科书。Springer 教科书既提供了全面的入门介绍，也包含了供深入研究的专门知识。清晰、友好的版面设计以及章末总结、实例分析、练习和术语表等特色内容，帮助读者更好地掌握主题。Springer 教科书是学生、研究人员和应用科学家的必备读物。

关于本系列的更多信息，请访问 http://www.springer.com/series/15201


献给我的女儿们阿加塔、安娜和卡特琳娜，我的妻子阿里安娜，以及完善我们家庭的阿托莫

## 前言

2015 年，我在佩鲁贾大学物理与地质系开始教授一门名为“地球科学数据分析与解释”的课程时，萌生了撰写本书的想法。从课程开始，我就发现许多学生对使用 Python 进行数据管理、可视化和建模非常感兴趣。同时我也意识到，当时没有一本合适的参考书来教授地质学家使用 Python。尽管市面上有许多面向从初学者到专家各个水平程序员的 Python 书籍，但它们大多**只专注于编程技术，没有讨论实际应用**，尤其是在地质学领域。换句话说，一本专为地球科学家编写的书籍缺失了。随着 2018 年 12 月在布达佩斯的厄特沃什大学（匈牙利）和 2020 年 2 月在汉诺威的莱布尼茨大学（德国）教授地球科学家 Python 基础知识，这个项目不断发展壮大并结构化。遗憾的是，到 2020 年 3 月初，COVID-19 大流行已急剧蔓延至意大利所有地区，3 月 4 日，意大利政府关闭了全国所有学校和大学，迫使我和大多数意大利人一样待在家里。在我生命中最困惑和不安的时刻之一，我决定开始撰写这本书。《Python 在地球科学数据分析中的应用》献给地球科学家，无论学生、学者还是专业人士，只要他们希望利用 Python 的力量来可视化、分析和建模地质数据。使用本书不需要任何编程经验。如果您从事地球科学工作，是一名编程新手，并希望在项目中利用 Python 的力量，那么本书正是为您准备的。

意大利阿西西
2021 年 3 月

毛里齐奥·佩特雷利

## 致谢

我想感谢所有在我开始规划这个项目时鼓励我的人，以及所有在写作过程中支持我的人。首先是迭戈·佩鲁吉尼，他通过 Chronos 项目让我在 2014 年重返学术界，结束了三年的休整。我还要感谢 Erasmus Plus (E+) 项目，它支持了我在匈牙利和德国的海外教学之旅，包括罗伯托·雷托里和萨布丽娜·纳扎雷尼，他们负责我所在系的 E+ 项目，以及佩鲁贾大学（索尼娅·特里纳里和弗朗西斯卡·布科）和 Tiber Umbria Comett 教育项目（玛丽亚·格拉齐娅·瓦洛基亚）的当地 E+ 办事员。也要感谢弗朗索瓦·霍尔茨教授（汉诺威莱布尼茨大学）和萨博尔奇·哈兰吉教授（布达佩斯厄特沃什大学），感谢他们允许我在他们的机构开设“地球科学中的 Python”课程。佩鲁贾大学物理与地质系通过 Engage FRB2019 项目支持了本书，对此我也表示感谢。我还要衷心感谢我的家人，他们在我写作期间忍受了我。最后，我诚挚地感谢阿维娃·洛（Academic Language Experts）、朱塞佩·拉斯皮娜、埃莱奥诺拉·卡罗奇和迭贡·冈萨雷斯-加西亚提出的宝贵建议，这些建议极大地改进了本书。

就在我开始写这些致谢之前，我的智能手机收到了一条信息，通知我第二天（2021 年 3 月 3 日）预约接种 COVID-19 疫苗，这恰好是意大利最初封锁一年的同一天。我将这个通知解读为一个信念的讯息。我希望全球已经开展的疫苗接种活动将标志着我们生活中挚爱的“正常”新时代的开始，也意味着抗击 COVID-19 的韧性时期即将结束。现在应该是同理心、合作与重生的时刻。

## 概述

### 请允许我自我介绍

大家好，欢迎。我的名字是毛里齐奥·佩特雷利，目前就职于佩鲁贾大学物理与地质系。我的研究重点是火山的岩石学特征，尤其关注喷发前事件的动力学和时间尺度。为此，我结合了传统和非传统技术。自 2002 年以来，我一直在实验室密集工作，主要致力于建设佩鲁贾大学的激光剥蚀电感耦合等离子体质谱（LA-ICP-MS）设施。2006 年 2 月，我获得了博士学位，论文题为“岩浆相互作用过程中的非动力学及其对岩浆混合作用的启示”。目前，我正在佩鲁贾大学物理与地质系建立一个新的研究方向，将机器学习技术应用于地质学。最后，我还管理佩鲁贾大学的 LA-ICP-MS 实验室。

### 本书结构

本书分为五个部分加上三个附录。第一部分“地质学家的 Python：入门”重点介绍 Python 编程的最基本内容，从设置科学计算环境到使用 Python 解决您的第一个地质问题。第二部分“描述地质数据”解释了如何开始可视化（即制作图表）和生成描述性统计，包括单变量和双变量统计。第三部分“地质学中的积分与微分方程”讨论了积分和微分方程，同时强调了它们在地质学中的各种应用。第四部分讨论应用于地球科学数据评估和建模的“概率密度函数与误差分析”。最后，第五部分“稳健统计与机器学习”分析了偏离正态分布（从统计学角度）的数据集，以及机器学习技术在地球科学数据建模中的应用。



## 格式约定

我在全书中使用了特定的约定来标识不同类型的信息。例如，正文中的 Python 语句、命令和变量都用斜体表示。

> 请看以下引用的文本作为示例：“在 matplotlib 中创建多个子图有多种方法。在我看来，最简单的方法是先创建一个空的图形 [即 *fig = plt.figure()*]，然后使用 *fig.add_subplot(nrows, ncols, index)* 方法添加多个坐标轴（即子图）。参数 *nrows*、*ncols* 和 *index* 分别表示行数和列数 (*ncols*) 以及位置索引。具体来说，*index* 从左上角的 1 开始，向右递增。为了更好地理解，请参考代码清单 4.4。”

Python 代码块高亮显示如下：

```python
1 import pandas as pd
2 
3 #Example 4
4 my_dataset1 = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
5                             sheet_name='Supp_traces')
```

**清单 1** Python 代码清单示例

## 共享代码

本书中呈现的所有代码均在 Anaconda Individual Edition 2021.5 版（Python 3.8.8）上进行了测试，可在我的 GitHub 仓库 (GH Petrelli-m) 中获取：

- [http://bit.ly/python_earth_science](http://bit.ly/python_earth_science)

## 参与和协作

我一直对全球范围内的新合作持开放态度。请随时通过邮件与我联系，讨论新想法或提出合作建议。你也可以通过我的个人网站或 Twitter 联系我。我喜欢在各地的短期课程中分享本书的内容。如果你有兴趣，请联系我，以便安排到你的机构访问。

个人联系方式：

- [maurizio.petrelli@unipg.it](mailto:maurizio.petrelli@unipg.it)
- [@mauripetre](https://twitter.com/mauripetre)
- [https://www.mauriziopetrelli.info](https://www.mauriziopetrelli.info)

## 第一部分
### 面向地质学家的Python：轻松起步

## 第一章
### 轻松设置你的Python环境

## 1.1 Python编程语言

Python是一种高级、模块化的解释型编程语言。<sup>1</sup> 这是什么意思？高级编程语言的特点是具有很强的抽象性，它隐藏了计算机的底层细节，使代码易于被人理解。Python是模块化的，这意味着它支持模块和包，从而允许程序具有灵活性和代码复用性。具体来说，Python由一个处理所有基本操作的“核心”以及一个由众多专用包组成的广泛生态系统构成，这些包用于执行特定任务。明确地说，一个Python包或库是一段可重用的代码，它是一个函数和模块（即一组函数）的集合，允许用户完成诸如读取Excel文件或绘制出版级图表等专业任务。

Python是一种解释型语言（类似于MATLAB、Mathematica、Maple和R）。相反，C或FORTRAN是编译型语言。编译型和解释型语言之间有什么区别？粗略地说，对于编译型语言，一个编译器会将每份源代码编译成一个可执行文件。一旦编译完成，任何目标机器都可以直接运行该可执行文件。解释型语言则是在每次执行时实时编译代码。对于初学者程序员来说，主要区别在于解释型代码通常比编译型可执行代码运行得更慢。然而，在大多数日常操作中，性能并不是一个问题。性能在计算密集型任务中变得重要起来，例如复杂的流体动力学模拟或三维（3D）图形应用。如果需要，借助于特定的包（例如可以编译Python代码的Numba）的支持，Python的性能可以得到显著提升。在这种情况下，Python代码的速度可以接近C和FORTRAN。

作为一种解释型语言，Python便于跨不同平台进行代码交换（即跨平台代码交换），支持快速原型开发，并具有极高的灵活性。

<sup>1</sup> https://www.python.org。

地球科学家开始学习Python的一些令人信服的理由是：（1）其语法易于学习；（2）具有高度灵活性；（3）拥有庞大的用户和开发者社区支持；（4）免费且开源；以及（5）它将提升你的技能和熟练度。

## 1.2 编程范式

编程范式是编写代码的一种风格或通用方法 [7, 18, 19]。作为一阶近似，两种典型的范式主导着编程：命令式和声明式。命令式编程主要关注“如何”解决问题，而声明式编程则关注解决“什么”问题。从这两种原型出发，程序员们发展出了许多派生范式，例如过程式、面向对象、函数式、逻辑式或面向方面等等。选择哪种特定的编程范式来开发你的代码，取决于项目的整体性质和工作的最终范围。对于并行计算，函数式方法提供了一个完善的框架。然而，鉴于对编程范式的详尽介绍超出了本书的范围，我将只阐述Python所支持的那些范式。

Python编程语言主要为面向对象编程而设计，尽管它有时也支持纯粹的命令式、过程式和函数式范式 [7, 18, 19]：

**命令式**。命令式方法是最古老和最简单的编程范式；只需向计算机提供一个明确定义的指令序列即可。

**过程式**。过程式方法是命令式编程的一个子集。它不是简单地提供一系列指令，而是将代码段存储在一个或多个过程（即子程序或函数）中。任何给定的过程都可以在程序执行期间的任何时间点被调用，从而允许代码的组织和重用。

**面向对象**。与过程式风格类似，面向对象方法是命令式编程的一个子集（即一种进化）。对象是面向对象编程的关键元素。这种方法的主要好处之一是它与现实世界实体（例如网站上的购物车、所见即所得环境）保持着密切的联系。

**函数式**。函数式方法是一种声明式编程类型。纯函数式范式将计算建立在对数学函数的求值之上，非常适合高负载、并行计算应用。

在这本入门书中，我们将利用Python的灵活性，而不必过于关注特定的代码风格或特定的范式。具体来说，对于最简单的任务，我们的代码主要保持命令式；但对于更高级的建模，则变得更具过程式。同时，我们也得益于为Python开发的众多面向对象的库（例如pandas和matplotlib）。

## 1.3 用于科学计算的本地Python环境

在你的个人计算机上创建适合科学计算的Python环境，有两种主要策略：（1）单独安装Python核心并添加所有所需的科学包；或（2）安装一个“开箱即用”的Python环境，该环境专门为科学目的而开发。你可以尝试这两种选项，但我建议从选项（2）开始，因为它几乎不需要编程技能，你将能够立即且无障碍地开始你的Python之旅。

一个“开箱即用”的科学Python环境的例子是Anaconda Python发行版。<sup>2</sup> Anaconda公司（前身为Continuum Analytics）开发并维护着Anaconda Python发行版，提供不同的解决方案，包括一个免费版本和两个付费版本。个人版是免费选项（也是我们的选择）；它易于安装并提供社区驱动的支持。**要安装Anaconda Python发行版的个人版，我建议按照官方文档中的指示操作。<sup>3</sup>** 首先，为你对应的操作系统（即Windows、Mac OS或Linux）下载并运行最新的稳定安装程序。对于Windows和Mac OS，有图形化安装程序可用。安装过程与任何其他软件应用程序相同。Anaconda安装程序会自动安装Python核心、Anaconda Navigator，以及大约250个定义了完整科学可视化、分析和建模环境的包。根据需要，你可以通过“conda”<sup>4</sup>包管理系统从Anaconda仓库单独安装超过7500个额外的包。

Anaconda Navigator是一个桌面图形用户界面（GUI），这意味着它是一个程序，允许你无需使用命令行指令即可启动应用程序、安装包和管理环境（图1.1）。

从Anaconda Navigator，我们可以启动我们将用来编写代码、运行建模和可视化结果的两个主要应用程序。它们是Spyder应用程序和JupyterLab。

Spyder<sup>5</sup>是一个集成开发环境（IDE），即一个为软件开发和科学编程提供一套全面设施的软件应用程序。它结合了编写代码的文本编辑器、用于调试的检查工具，以及一个用于执行代码的交互式Python控制台。我们将把大部分时间用于使用Spyder。图1.2显示了Spyder IDE的截图。

JupyterLab是一个基于Web的开发环境，用于管理Jupyter Notebooks，后者是一种Web应用程序，允许你创建和共享包含实时代码、方程、可视化和叙述性文本的文档。图1.3显示了Jupyter Notebook的截图。

<sup>2</sup> https://www.anaconda.com.
<sup>3</sup> https://www.anaconda.com/products/individual/.
<sup>4</sup> https://docs.conda.io/.
<sup>5</sup> https://www.spyder-ide.org.



## 1 轻松设置你的Python环境

![](img/b73c199e01551d756634b3f21e677f87_17_0.png)

图 1.1 Anaconda Navigator截图

![](img/b73c199e01551d756634b3f21e677f87_17_1.png)

图 1.2 Spyder IDE截图。编写代码的文本编辑器在左侧。右下角面板是IPython交互式控制台，右上角面板是变量浏览器

![](img/b73c199e01551d756634b3f21e677f87_18_0.png)

图 1.3 Jupyter Notebook截图，结合了叙述文本、代码和可视化

Spyder和JupyterLab都允许你编写代码、执行计算和报告结果。两者并无绝对的优劣之分。我个人的选择是在研究和教学中分别使用Spyder和Jupyter Lab。

### 1.4 远程Python环境

远程Python环境是指运行在可通过在线访问的计算机系统或虚拟机上的环境。例如，Python环境可以安装在由你的学术机构（大多数大学都提供计算中心，提供此类机会）或商业提供商（通常提供基础免费套餐）托管的远程机器上。上述安装本地Python环境的概念和步骤对于远程机器同样适用。然而，使用远程机器需要额外的技能来进行在线访问和操作（例如，了解Linux和Windows机器的Secure Shell或远程桌面协议）。因此，为了保持简单，我再次建议从本地安装Anaconda Python发行版开始。

另一种无需安装本地环境即可在线开始使用Python的可能性是使用远程IDE。例如，Repl.it<sup>6</sup>和PythonAnywhere<sup>7</sup>等商业提供商提供免费且完整的Python IDE，允许用户先开始编码，然后再逐步开发更高级的应用程序。然而，这种方法的一个缺点是，这两个IDE都不是专门为科学计算设计的。因此，运行本书中的代码将需要安装核心发行版中默认未包含的额外库。所以，为了轻松复制本书中的代码和示例，我再次建议在你的计算机上本地安装最新版本的Anaconda Python发行版。

### 1.5 用于科学应用的Python包

Python的一个关键特性是其模块化。本节列出了我们将在本书中广泛使用的几个通用科学包。对于每个库，我提供了来自官方文档的简要描述、官方网站链接，并在可能时提供进一步阅读的参考文献。

**NumPy** 是一个Python库，它提供了一个多维数组对象以及一系列用于快速数组操作的例程，包括数学、逻辑、形状操作、排序、选择、输入输出、离散傅里叶变换、基础线性代数、基础统计操作、随机模拟和其他功能 [3]。<sup>8</sup>

**Pandas** 是一个开源库，为Python编程语言提供高性能、易于使用的数据结构和数据分析工具 [4]。<sup>9</sup>

**SciPy** 是建立在Python的NumPy扩展之上的数学算法和函数集合。它通过为用户提供高级命令和类来操作和可视化数据，极大地增强了交互式Python会话的功能。有了SciPy，交互式Python会话就变成了一个可以与MATLAB、IDL、Octave、R和SciLab等系统相媲美的数据处理和系统原型设计环境 [3]。<sup>10</sup>

**Matplotlib** 是一个用于创建静态、动画和交互式数据可视化的Python库 [2]。<sup>11</sup>

**SymPy** 是一个用于符号数学的Python库。符号计算涉及数学对象的符号计算。这意味着数学对象被精确地表示，而不是近似的，并且带有未求值变量的数学表达式保持符号形式 [12]。<sup>12</sup>

**Scikit-learn** 是一个开源机器学习库，支持监督学习和无监督学习。它还提供了各种工具用于模型拟合、数据预处理、模型选择和评估以及许多其他实用程序 [13]。<sup>13</sup>

### 1.6 专门为地质学家开发的Python包

已经开发了许多Python包来解决地质问题。它们形成了一个广泛、多样且有用的生态系统，使我们能够完成特定的地质任务。例如Devito、ObsPy和Pyrolyte等。这些包中的大多数都可以使用Conda包管理系统轻松安装。其他一些则需要额外的步骤和技能。本书不涵盖这些特定包的使用，因为它们通常是为了解决非常具体的地质问题而开发的。然而，Python新手将受益于本书中报告的概念，并且可能需要这些概念才能使用这些包。附录A和本书的在线代码库<sup>14</sup>提供了用于解决地质任务的资源和Python包的综合列表。

<sup>6</sup> https://repl.it.
<sup>7</sup> https://www.pythonanywhere.com.
<sup>8</sup> https://numpy.org.
<sup>9</sup> https://pandas.pydata.org.
<sup>10</sup> https://scipy.org.
<sup>11</sup> https://matplotlib.org.
<sup>12</sup> https://www.sympy.org.
<sup>13</sup> https://scikit-learn.org.
<sup>14</sup> https://github.com/petrelli-m/python_earth_science_book.

## 第2章 地质学家的Python基础

### 2.1 开始使用IPython控制台

IPython控制台（图 2.1）允许我们执行单条指令、多行代码和脚本，所有这些都可能从Python获得输出 [15]。

要开始使用IPython控制台，请参考图 2.2，其中前两条指令是 $A = 1$ 和 $B = 2.5$。这两条命令的含义很直接：它们只是将值1和2.5分别赋给变量 $A$ 和 $B$。第三条指令是 $A + B$，它将两个变量 $A$ 和 $B$ 相加，得到结果3.5。

图 2.2还提供了Python中变量类型的信息（图 2.3）。对于数字，Python支持整数、浮点数和复数。整数和浮点数的区别在于是否有小数。在我们的例子中，$A$ 是整数，$B$ 是浮点数。复数有实部和虚部，本书不讨论复数。像加法或减法这样的操作，如果其中一个操作数（在我们的例子中是 $B$）是浮点数，则会自动将整数转换为浮点数。*type()* 函数返回变量的类型。本书相关的其他数据类型包括：(a) 布尔型（即True或False），(b) 序列，和 (c) 字典。

在Python中，序列类型是元素的有序集合。序列的例子有字符串、列表和元组。字符串是字符序列，列表是有序的数据集合，元组类似于列表，但它们在创建后不能被修改。图 2.4展示了如何定义和访问字符串、列表和元组。

序列的元素可以通过索引访问。在Python中，序列的第一个索引始终为0（零）。例如，指令 *my_string[0]* 返回图 2.4中定义的 *my_string* 的第一个元素（即"M"）。类似地，*my_touple[2]* 返回 *my_touple* 的第三个元素（即"Maurizio"）。图 2.5报告了关于如何访问序列的更多示例。使用负数（例如 *my_string[-1]*），序列的索引从最后一个元素开始并反向进行。两个由冒号分隔的数字（例如 [3:7]）定义一个索引范围，从下界到上界（不包括上界）对序列进行采样。对于语句 *my_string[3 : 7]*，解释器采样

![](img/b73c199e01551d756634b3f21e677f87_22_0.png)

图 2.1 IPython 控制台

![](img/b73c199e01551d756634b3f21e677f87_22_1.png)

图 2.2 开始使用 IPython 控制台

![](img/b73c199e01551d756634b3f21e677f87_22_2.png)

图 2.3 Python 中的变量数据类型

![](img/b73c199e01551d756634b3f21e677f87_23_0.png)

图 2.4 定义和使用序列

`my_string` 从第三个到第七个索引（即“name”）。最后，像 `my_string[: 2]` 和 `my_string[11 :]` 这样的命令分别从开头到索引2（不包括）以及从索引11到最后一个元素来取样 `my_string`。

字典是由键值对集合组成的数据类型。可以通过将逗号分隔的键值对列表包含在花括号中来定义字典，每个键和其关联的值用冒号分隔（图 2.6）。在字典中，通过在方括号中指定相应的键来检索值（图 2.6）。

## 2.2 命名和风格约定

在编程中使用约定的主要目的是提高代码的可读性并促进不同程序员之间的协作。在 Python 中，“PEP 8 —— Python 代码风格指南”给出了 Python 的编码约定。¹

编写可读代码的原因有很多，其中最主要的是让他人能够轻松理解你的代码。这在协作项目中至关重要。通过分享最佳实践，编程团队将编写出一致且优雅的代码。

在本书中，我试图遵循 PEP 8 —— Python 代码风格指南中定义的主要规则。初学者应该记住这些准则的存在并开始

¹ https://www.python.org/dev/peps/pep-0008/.

![](img/b73c199e01551d756634b3f21e677f87_24_0.png)

图 2.5 访问序列

![](img/b73c199e01551d756634b3f21e677f87_24_1.png)

图 2.6 定义和访问字典

遵循最重要的那些，为方便起见列于表 2.1。然而，我建议初学者更多地关注他们的结果（即，实现目标）而不是代码的形式。

## 2.3 使用 Python 脚本

**脚本是一系列用于自动化流程的代码指令**（例如，制作图表或地质模型），否则这些流程需要逐步执行（例如，在 IPython 控制台中）。具体来说，Python 脚本是通常以 .py 扩展名结尾并包含一系列 Python 指令的文本文件。编写和修改 Python 脚本只需要一个文本编辑器即可。Spyder 集成了一个具有高级功能（如代码补全和语法检查）的文本编辑器。在 Spyder 中，文本编辑器通常位于屏幕左侧的面板中。要执行 Python 脚本，解释器从第一行开始按顺序读取每条指令。要在 Spyder 的活动 IPython 控制台中执行 Python 脚本，我们点击播放按钮，如图 2.7 所示，或使用 F5 键盘快捷键。键盘快捷键帮助我们更熟练；表 2.2 列出了一些额外的键盘快捷键。

代码清单 2.1 给出了图 2.7 的 Python 脚本，并在第 5 至 10 行，在 IPython 控制台中运行脚本后获得的输出。

代码清单 2.1 中的第 5 行和第 10 行的三个单引号（即 "'''") 打开和关闭一个多行注释，这只是被解释器忽略的代码行或文本。符号 # 表示同一行上的剩余文本是注释。注释是 Python 代码的基本组成部分，因为它们帮助你和未来的用户阐明代码工作流程。请记住，你可能花一整天时间开发一个非常熟练的脚本，第二天早上醒来却不记得脚本是如何工作的！在这些情况下，注释是天赐之物。

事实上，你不一定需要 Spyder 来编写 .py 脚本。如上所述，可以使用任何文本编辑器编写 Python 脚本。*python* 指令将在命令行或终端应用程序中运行你的脚本（见图 2.8）。

# 2 地质学家的 Python 基础知识

![](img/b73c199e01551d756634b3f21e677f87_26_0.png)

表 2.1 Python 中的风格和命名约定

| 类型 | 风格或命名约定 | 示例 |
| :--- | :--- | :--- |
| 函数 | 函数名应为小写，必要时用下划线分隔单词以提高可读性（参见第 2.4 节） | Function, my_function |
| 变量 | 变量名遵循与函数名相同的约定 | x, my_dataset |
| 常量 | 常量通常用全大写字母书写，单词之间用下划线分隔 | A, GREEK_P |
| 类 | 每个单词以大写字母开头（CapWords 约定）。不要使用下划线分隔后续单词（参见附录 B） | Circle, MyClass |
| 方法 | 使用函数命名规则：小写，必要时用下划线分隔单词以提高可读性（参见附录 B） | Method, my_method |
| 应避免的名称 | 永远不要使用字符 'l'（小写字母 el）、'O'（大写字母 oh）或 'I'（大写字母 eye）作为单字符变量名 | – |
| 缩进 | PEP 8 建议每个缩进级别使用四个空格（参见第 2.4 节） | – |

表 2.2 精选的 Spyder 键盘快捷键

| Windows 操作系统 | Mac 操作系统 | 动作 |
|---|---|---|
| F5 | F5 | 运行文件（完整脚本） |
| F9 | F9 | 运行选区（或当前行） |
| Ctrl + T | Cmd + T | 打开一个 IPython 控制台 |
| Ctrl + space | Ctrl + space | 代码补全 |
| Tab | Tab | 缩进选中的行 |
| Shift + Tab | Shift + Tab | 取消缩进选中的行 |
| Ctrl + Q | Cmd + Q | 退出 Spyder |

## 2.4 条件语句、缩进、循环和函数

### 条件语句

在 Python 中，*if* 语句表示**根据表达式的值有条件地执行单条或多条指令**。

```
1 my_var = 2
2
3 if my_var > 2:
4     print('my_var is greater than 2')
5 elif my_var == 2:
6     print('my_var is equal to 2')
7     # more instructions could be added
8     # using the same indentation
9 else:
10    print('MyVar is less than 2')
11
12 '''
13 Output:
14 my_var is equal to 2
15 '''
```

**代码清单 2.2** If, elif, else 语句

为了理解，考虑脚本代码清单 2.2。在第 1 行，我们定义变量 *my_var* 并为其赋值 2。在第 3 行，if 语句评估 *my_var*，并且仅当 *my_var* 大于 2 时才执行第 4 行的指令。鉴于在此情况下并非如此，解释器跳转到第 5 行并评估 *my_var* 是否等于 2。注意“=”将值赋给变量，而“==”比较两个量，如果相等则返回“True”，如果不同则返回“False”。鉴于 *my_var* 等于 2，解释器执行第 6 行到第 8 行的指令。最后，在所有其他情况下（即，当 my_var 小于 2 时）执行第 10 行的指令。

### 缩进和代码块

术语“缩进”指的是在指令前添加一个或多个空格。在 Python 脚本中，缩进到相同级别的连续指令（例如，脚本代码清单 2.2 中的第 6 至 8 行）被视为同一代码块的一部分。代码块被解释器视为单个实体，这允许我们构建 Python 脚本结构。例如，脚本代码清单 2.2 中 if、elif 和 else 语句之后的代码块分别根据第 3、5 和 9 行给出的条件执行。

为了更好地理解 Python 中缩进的工作原理，请考虑代码清单 2.3。从第 1 行到第 3 行以及第 12 行的指令每次运行脚本时都会执行。解释器执行第 5、9、10 和 11 行的指令，当且仅当变量 a 等于 1。最后，解释器执行第 7 和第 8 行，当且仅当 a 和 b 分别等于 1 和 3。

请注意，缩进是 Python 中的一个基本概念，它允许我们定义简单的操作，如条件语句、循环和函数，以及更复杂的结构，如模块和包。

```
1 # this instruction is always executed
2 # this instruction is always executed
3 # this instruction is always executed
4 if a == 1:
5     # this instruction is executed if a = 1
6     if b == 3:
7         # this instruction is executed if a = 1 and b = 3
8         # this instruction is executed if a = 1 and b = 3
9     # this instruction is executed if a = 1
10    # this instruction is executed if a = 1
11    # this instruction is executed if a = 1
12 # this instruction is always executed
```

**代码清单 2.3** Python 使用缩进来定义代码块

### For 循环

Python 中的 for 循环遍历一个序列（即，列表、元组和字符串）或其他可迭代对象。例如，代码清单 2.4 遍历名为 rocks 的列表。在第 1 行我们定义一个列表（即，rocks），在第 3 行我们实现迭代，在第 4 行我们将每次迭代的结果（即，序列的每个元素）打印到屏幕上。

通常，我们使用 range() 执行迭代。命令 range() 是一个返回整数序列的 Python 函数。

range 语法是 range(start, stop, step)，其中参数 start、stop 和 step 分别是序列的起始值、结束值和步长值。请注意，上限（即，stop）不包含在序列中。如果我们只向 range 函数传递一个参数 [例如，range(6)]，则将其解释为 stop 参数，



## 第三章
使用Python解决地质学问题：
导论

从0开始的序列。代码清单2.5展示了一些使用`range()`函数生成的数字序列进行迭代的示例。

```python
rocks = ['sedimentary', 'igneous intrusive', 'igneous effusive', 'metamorphic']

for rock in rocks:
    print(rock)

'''
Output:
sedimentary
igneous intrusive
igneous effusive
metamorphic
'''
```

**清单2.4** 遍历列表

```python
print('a sequence from 0 to 2')
for i in range(3):
    print(i)

print('----------------------')
print('a sequence from 2 to 4')
for i in range(2, 5):
    print(i)

print('----------------------')
print('a sequence from 2 to 8 with a step of 2')
for i in range(2, 9, 2):
    print(i)

'''
Output:
a sequence from 0 to 2
0
1
2
----------------------
a sequence from 2 to 4
2
3
4
----------------------
a sequence from 2 to 8 with a step of 2
2
4
6
8
'''
```

**清单2.5** 遍历使用*range()*生成的数字序列

## While 循环

*while* 循环首先检查一个测试条件，并且仅在测试条件为真时才开始。在循环指令的每次迭代之后，都会再次检查测试条件，并且循环持续进行，直到测试条件变为假。为了更好地理解，请考虑代码清单2.6。在第1行，我们定义对象 *my_var* 并将其赋值为0。在第3行，我们评估测试条件 *my_var < 5*。鉴于 *my_var* 等于0，测试条件为真，解释器进入循环。在第4行，它打印 *my_var*（即0），在第5行，*my_var* 被赋值为1。然后循环返回到第3行，再次评估测试条件，并只要测试条件保持为真（即只要 *my_var < 5*）就继续执行。因此，解释器重复执行第4行和第5行的指令（即测试条件后具有相同缩进的代码块），直到 *my_var* 被赋值为5。

```python
my_var = 0

while my_var < 5:
    print(my_var)
    my_var = my_var + 1

'''
Output:
0
1
2
3
4
'''
```

清单2.6 While 循环

## 函数

函数是为了完成特定任务而开发的可重用代码块。函数块以关键字 `def` 开头，后跟函数名，然后是括号（参见代码清单2.7）。输入参数或实参应放在这些括号内。函数的代码块在冒号（`:`）之后开始，并且必须缩进。通过使用可选的 `return` 语句，我们可以向调用者返回一个或多个答案，例如在函数内计算的一些变量。代码清单2.7展示了如何定义和使用一个简单的函数。在第1行，我们定义了一个名为 `sum` 的函数，它接受两个参数 `a` 和 `b`。在第2行，函数将 `a` 和 `b` 的和赋给变量 `c`。最后，函数在第3行结束，将 `c` 返回给调用者。在第5行，我们通过调用函数 `sum` 并传递参数 `a=2` 和 `b=3` 来定义变量 `res`。在第6行，我们打印一个包含 `res` 值的字符串 [注意 `str()` 函数将数字转换为字符串]。

```python
def sum(a, b):
    c = a + b
    return c

res = sum(a=2, b=3)
print('the result is ' + str(res))

'''
Output:
the result is 5
'''
```

**清单2.7** 定义函数

### 2.5 导入外部库

Anaconda Python发行版包含了数据科学中最常用操作所需的几乎所有包，例如 NumPy、SciPy、pandas、matplotlib、seaborn 和 scikit-learn，这些在第1.5节中已简要介绍。`import` 和 `from` 语句允许我们将**整个模块、包或单个函数导入到我们的脚本中**。代码清单2.8给出了使用 `import` 和 `from` 语句的示例。请注意，在代码清单2.8的第1行，整个pandas包被导入到名为 *pd* 的对象中。在第2行，我们将matplotlib的pyplot包导入到对象 *plt* 中。在第3行，从NumPy包导入了 `random()` 函数。最后，在第4行，我们使用通配符“*”导入了SymPy包中的所有函数（注意，**目前不鼓励使用通配符“*”进行导入，因为它没有指定导入了哪些项目，可能会导致问题，尤其是在大型项目中**）。

```python
import pandas as pd
import matplotlib.pyplot as plt
from numpy import random
from sympy import * # To note: import * should be avoided
```

**清单2.8** 使用 *import* 和 *from* 语句

### 2.6 基本操作和数学函数

基本的数学运算符，如加法或乘法，在Python中始终可用，列于表2.3中。通过导入 `math` 和 NumPy 库，可以获得额外的三角函数和算术函数，这些库还包含相关的常量，如 π（阿基米德常数）和 *e*（欧拉数）。`math` 库和 NumPy 库的主要区别在于前者旨在处理标量，而后者旨在处理数组。然而，NumPy 也能很好地处理标量。鉴于 NumPy 比 `math` 更灵活，本书中的示例完全使用 NumPy 库。

表2.3 Python中的基本数学运算

| 运算符 | 描述 | 示例 | 运算符 | 描述 | 示例 |
| --- | --- | --- | --- | --- | --- |
| + | 加法 | 3 + 2 = 5 | – | 减法 | 3 – 2 = 1 |
| * | 乘法 | 3 * 2 = 6 | / | 除法 | 6 / 2 = 3 |
| ** | 幂运算 | 3 ** 2 = 9 | % | 取模 | 2 % 2 = 0 |

```python
import numpy as np # import numpy

# relevant constants
GREEK_P = np.pi
EULER_NUMBER = np.e

# print greek_p and euler_number on the screen
print("Archimedes' constant is " + str(GREEK_P))
print("Euler's number is " + str(EULER_NUMBER))

# trigonometric functions
x = np.sin(GREEK_P / 2) # x = 1 expected

# print the result on the screen
print("The sine of a quarter of radiant is " + str(x))


# defining a 1D array in numpy
my_array = np.array([4, 8, 27])
# print myArray on the screen
print("myArray is equal to " + str(my_array))

log10_my_array = np.log10(my_array)

# print the result on the screen
print("The base-10 logarithms of the elements in myArray are")
print(log10_my_array)

'''
Output:
Archimedes' constant is 3.141592653589793
Euler's number is 2.718281828459045
The sine of a quarter of radiant is 1.0
myArray is equal to [ 4  8 27]
The base-10 logarithms of the elements in myArray are
[0.60205999 0.90308999 1.43136376]
'''
```

**清单2.9** 我们首次接触NumPy

表2.4和表2.5分别列出了一些相关的NumPy常量和函数。此外，代码清单2.9提供了一些入门示例，说明了如何使用NumPy常量和数学函数。我们现在准备好开始学习如何使用Python来解决地质学问题。

表2.4 NumPy中的相关常量

| NumPy | 描述 | 值 | NumPy | 描述 | 值 |
| --- | --- | --- | --- | --- | --- |
| e | 欧拉数 (e) | 2.718... | pi | 阿基米德常数 (π) | 3.141... |
| euler_gamma | 欧拉常数 (γ) | 0.577... | inf | 正无穷大 | ∞ |

表2.5 NumPy中的指数、对数和三角函数简介

| NumPy | 描述 | NumPy | 描述 | NumPy | 描述 |
| --- | --- | --- | --- | --- | --- |
| sin() | 正弦 | cos() | 余弦 | tan() | 正切 |
| arcsin() | 反正弦 | arccos() | 反余弦 | arctan() | 反正切 |
| exp() | 指数函数 | log() | 自然对数 | log10() | 以10为底的对数 |
| log2() | 以2为底的对数 | sqrt() | 平方根 | abs() | 绝对值 |

## 第三章
使用Python解决地质学问题：
导论

### 3.1 我的第一个二元图使用Python

为了开始学习Python，我们将通过应用两个基本操作来分析地质数据：使用pandas库导入数据集，并在二元图中表示它们。如第1.5节所述，pandas是一个Python库（即一个工具），旨在简化结构化数据的处理。实际上，它提供了大量现成的函数来处理科学数据。例如，使用一行代码，我们就可以使用pandas导入存储在Excel电子表格或文本文件中的数据集。为了理解这是如何实现的，请考虑代码清单3.1。

```python
import pandas as pd

# Example 1
my_dataset1 = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
                            sheet_name='Supp_traces')
```

清单3.1 将数据从Excel文件导入Python

在第1行，我们将pandas库导入到名为 *pd* 的对象中，我们用它来存储pandas的所有功能。在第4行，我们定义了一个pandas DataFrame（即 *my_dataset1*），我们从中读取名为“Smith_glass_post_NYT_data.xlsx”的Excel文件中的数据。此外，由于Excel文件可能包含多个电子表格，我们指定了电子表格“Supp_traces”。导入的数据集包含[16]发表的火山碎屑岩微量元素的化学浓度，它将作为地质数据集的代理。详细来说，它包含Campi Flegrei火山口（意大利，图3.1）最近活动期（过去15,000年）碎屑岩样品的主要元素（Supp_majors）和微量元素（Supp_traces）分析。指令 `pd.read_excel()` 接受许多参数，这使其具有很大的灵活性。其中最重要的两个是一个有效的*字符串路径*和

在我们这里，字符串路径是Excel文件的名称（即“Smith_glass_post_NYT_data.xlsx”）。如果我们在字符串路径中只提供文件名，那么Excel文件必须与Python脚本在同一文件夹中。字符串路径的其他允许值包括本地文件地址（例如，“/Users/maurizio/Documents/file.xlsx”）或有效的URL方案，包括http、ftp和s3。`sheet_name`参数可以是字符串、整数、列表或`None`。默认值为0，这意味着`pd.read_excel()`打开Excel文件的第一个工作表。具体来说，整数和字符串分别表示从0开始的工作表位置和工作表名称。最后，字符串或整数的列表用于请求多个工作表。

现在回到代码清单3.1的第4行，我们在这里定义了一个DataFrame。什么是DataFrame？它是“一个可能包含不同数据类型列的二维带标签数据结构”¹，这意味着我们可以将DataFrame想象成一个Python完全掌控的简单数据表。

为了开始绘图，我们引入一个名为matplotlib的额外库，它是“一个在Python中创建静态、动画和交互式可视化的综合库。它是一个Python二维（2D）绘图库，能在多种硬拷贝格式和跨平台的交互式环境中生成出版物质量的图形。”²只需几行代码，它就能生成绘图、直方图、功率谱、柱状图、散点图等。Matplotlib允许两种不同的编码风格：pyplot和面向对象的应用程序编程接口（API）。在matplotlib.pyplot（即pyplot风格）中，每个函数都会改变活动图形。实际上，每个命令都会对你的图表产生影响，使其能够在命令式编程范式中轻松组织和管理（即最基本、最简单的编程范式；参见第1.2节）。缺点是，matplotlib.pyplot不如matplotlib面向对象接口（即OO风格）灵活和强大，而后者学习起来并不比pyplot更难。因此，我建议直接通过简单的例子开始熟悉OO风格，然后进行更深入的了解（参见附录C）。

## 3.1 使用Python绘制我的第一个二元图

例如，代码清单3.2展示了如何使用OO风格的API制作一个简单的二元图。具体来说，代码清单3.2展示了如何在散点图中绘制Th元素与Zr元素的关系。工作流程很简单：第1行和第2行分别导入pandas库和matplotlib.pyplot模块。如上所述，第4行将Excel文件“Smith_glass_post_NYT_data.xlsx”导入到一个名为*my_dataset1*的DataFrame中。第6行和第7行，我们通过分别从*my_dataset1*中选择Zr和Th列来定义两个数据序列。第9行，我们生成一个只包含一个“坐标轴”（ax）的“图形”（即对象fig）。注意，在matplotlib中，图形对象代表整个图表，而“坐标轴”是你通常使用“绘图”一词时所想到的部分（参见附录C）。一个给定的图形可以包含单个坐标轴（即一个简单图表）或多个坐标轴（即包含两个或更多子图的图形）。

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset1 = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
                            sheet_name='Supp_traces')
x = my_dataset1.Zr
y = my_dataset1.Th

fig, ax = plt.subplots()  # 创建一个包含一个坐标轴的图形
ax.scatter(x, y)
```

**清单 3.2** 我们第一次尝试用Python制作二元图

尽管图3.2中所示的图表对于初学者来说是一个良好的开端，但它缺少重要的必填信息（例如，坐标轴标签）。为了给图表添加功能，我们使用`ax.set_title()`、`ax.set_xlabel()`和`ax.set_ylabel()`分别为图表添加标题以及x轴和y轴的标签（代码清单3.3）。图3.3显示了图3.2带有新标题和坐标轴标签的图表。

**图 3.2** 我们第一次尝试用Python制作二元图的结果（代码清单3.2）

**图 3.3** 我们第二次尝试制作Python二元图的结果；现在它包含了标题和坐标轴标签（代码清单3.3）

## 我的第二个图表

为了提高我们使用Python可视化科学数据的技能，请看代码清单3.4，它展示了如何切片数据集。具体来说，第2行和第3行将原始数据集（即*my_dataset1*）分为两个子数据集（即*my_sub_dataset1*和*my_sub_dataset2*），分别以Zr含量高于（即“>”，第2行）和低于（即“<”，第3行）450 ppm为特征。注意，如果你想将Zr = 450 ppm包含到其中一个子数据集中，你应该分别使用运算符“>=”和“<=”。

**图 3.4** 代码清单3.4中给出的代码的结果

```python
fig, ax = plt.subplots()
ax.scatter(x, y)
ax.set_title("My First Diagram")
ax.set_xlabel("Zr [ppm]")
ax.set_ylabel("Th [ppm]")
```

**清单 3.3** 我们第二次尝试用Python制作包含标题和坐标轴标签的二元图

子数据集*my_sub_dataset1*和*my_sub_dataset2*随后分别在第11行和第16行绘制。注意，在`plt.subplots()`命令之后发生的所有绘图实例（即第11行和第16行）都会在同一个图形中显示结果。图3.4显示了代码清单3.4的结果。

```python
# 分别定义 Zr>450 和 Zr<450 的两个子数据集
my_sub_dataset1 = my_dataset1[my_dataset1.Zr > 450]
my_sub_dataset2 = my_dataset1[my_dataset1.Zr < 450]

#生成一个新图形
fig, ax = plt.subplots()
# 生成 Zr > 450 的 Zr 对 Th 的散点图
# 蓝色，并将图例标题定义为 "Zr > 450 [ppm]"
x1 = my_sub_dataset1.Zr
y1 = my_sub_dataset1.Th
ax.scatter(x1, y1, color='blue', label="Zr > 450 [ppm]")
# 生成 Zr < 450 的 Zr 对 Th 的散点图
# 红色，并将图例标题定义为 "Zr < 450 [ppm]"
x2 = my_sub_dataset2.Zr
y2 = my_sub_dataset2.Th
ax.scatter(x2, y2, color='red', label="Zr < 450 [ppm]")

ax.set_title("My Second Diagram")
ax.set_xlabel("Zr [ppm]")
ax.set_ylabel("Th [ppm]")
# 生成图例
ax.legend()
```

**清单 3.4** 对原始数据集进行子采样（即Zr > 450 和 Zr < 450 ppb）来制作二元图

```python
fig, ax = plt.subplots()

my_data1 = my_dataset1[(my_dataset1.Epoch == 'one')]
ax.scatter(my_data1.Zr, my_data1.Th, label='Epoch 1')

my_data2 = my_dataset1[(my_dataset1.Epoch == 'two')]
ax.scatter(my_data2.Zr, my_data2.Th, label='Epoch 2')

my_data3 = my_dataset1[(my_dataset1.Epoch == 'three')]
ax.scatter(my_data3.Zr, my_data3.Th, label='Epoch 3')

my_data4 = my_dataset1[(my_dataset1.Epoch == 'three-b')]
ax.scatter(my_data4.Zr, my_data4.Th, label='Epoch 3b')

ax.set_title("My Third Diagram")
ax.set_xlabel("Zr [ppm]")
ax.set_ylabel("Th [ppm]")
ax.legend()
```

**清单 3.5** 对原始数据集进行子采样（即使用Epoch列的标签）的二元图

```python
epochs = ['one','two','three','three-b']

fig, ax = plt.subplots()
for epoch in epochs:
    my_data = my_dataset1[(my_dataset1.Epoch == epoch)]
    ax.scatter(my_data.Zr, my_data.Th, label="Epoch " + epoch)

ax.set_title("My Third Diagram again")
ax.set_xlabel("Zr [ppm]")
ax.set_ylabel("Th [ppm]")
ax.legend()
```

**清单 3.6** 使用*for*循环重写清单3.5的代码

我们现在继续另一个DataFrame切片的示例。具体来说，代码清单3.5展示了如何使用“Epoch”列中给出的标签来过滤原始数据集。这些标签将喷发分为四个不同时期（即one、two、three和three-b）。切片后（第3、6、9和12行），属于不同Epoch的样本使用唯一的标签进行绘制（分别在第4、7、10和13行；图3.5）。

^1 https://pandas.pydata.org/pandas-docs/stable/user_guide/dsintro.html.
^2 https://matplotlib.org.



已经熟悉Python的读者可能会提出一种通过使用循环来使这段代码更简洁、更优雅的方法（参见代码清单3.6和图3.6）。如第2.4节所述，`for`循环在Python中用于遍历一个序列。尽管你应该熟练掌握循环、条件语句和函数的使用（参见第2.4节），但许多日常操作和任务即使不深入了解Python语言的语法和“核心语义”也能完成。为了说明这一点，让我们来解决第一个地质学问题。

## 3.2 在地球科学中建立我们的第一个模型

开发一个简单的地球科学模型可以提供关于Python语法、工作流程和理念的有用信息。本节将展示如何开发一个简单的函数（第2.4节），用于描述微量元素在岩浆系统中的演化。具体来说，方程（3.1）描述了在热力学平衡结晶过程中，岩浆系统液相中微量元素浓度（$C$）的演化 [14]：

$$C = \frac{C_0}{D(1 - F) + F}. \tag{3.1}$$

其中，$C_0$、$D$和$F$分别是初始浓度、微量元素在熔体和晶体之间的总体分配系数，以及系统中熔体的相对含量。代码清单3.7展示了如何创建一个函数来求解方程（3.1）中的浓度$C$。

在代码清单3.7中，我们在第1行定义了一个名为`ec()`的函数，它接受$F$、$D$和$C_0$作为参数。注意，第2行的代码是缩进的（回想一下，“缩进”指的是出现在一行代码开头的空格；参见第2.4节）。函数中所有后续的行必须至少具有与该函数第一行代码相同的缩进。因此，在当前情况下，第2行和第3行具有相同的缩进，因此它们都属于函数`ec()`的一部分。

```
1  def ec(f, d, c0):
2      c1 = c0/(d * (1-f) + f)
3      return c1
4  
5  my_c = ec(f=0.5, d=0.1, c0=100)
6  
7  print('RESULT: ' + str(int(my_c)) + '  ppm')
8  
9  '''
10 Output:
11 RESULT: 181 ppm
12 '''
```

代码清单3.7 在Python中定义一个函数来建模方程（3.1）

![](img/b73c199e01551d756634b3f21e677f87_42_0.png)

计算在第2行完成，结果在第3行返回。在第5行，我们调用函数$ec()$，它计算一个系统中熔体相中微量元素的浓度，该系统的特征是$F$、$D$和$C_0$分别等于0.5、0.1和100 ppm。第7行打印结果，结果出现在第11行（181 ppm）。代码清单3.7的第7行需要进一步解释。语句$print()$将括号中的内容打印到屏幕，而函数$str()$将数字转换为字符串，函数$int()$将十进制数字截断为整数。

代码清单3.8展示了对方程（3.1）在$F$从1.0变化到0.3时的更深入研究。对于不熟悉方程（3.1）的读者，图3.7展示了不相容元素（$D < 1$，即那些不容易进入系统中正在生长的晶体但倾向于保留在熔体相中的元素）在完全熔融系统（即$F = 1$）到相对熔体含量约为$F = 0.3$的岩浆糊状体中的行为。

代码清单3.8的第1行现在很清楚：它将`matplotlib.pyplot`的功能导入到对象$plt$中，以在我们的脚本中使用。在第2行，我们导入NumPy库。如第1.5节所讨论的，NumPy是一个用于科学计算的包，可以处理$N$维数组、线性代数、傅里叶变换、随机数和其他数学功能。第4–6行的含义也很明确：它们定义了$ec()`函数，正如在代码清单3.7中所做的那样。

NumPy的使用从第8行开始，语句$np.linspace(0.3, 1, 8)$生成一个由八个元素组成的一维（1D）数组，起始于0.3，结束于1.0。代码清单3.9的第7行显示了将$my\_f$打印到屏幕上的结果。

![](img/b73c199e01551d756634b3f21e677f87_43_0.png)

**图3.8** 代码清单3.11和3.12中给出的代码的结果

回到代码清单3.8，我们在第10行调用$ec()$函数，参数为$my\_f$（即一个由八个元素组成的一维数组）、0.1和100 ppm，分别对应$F$、$D$和$C_0$。结果存储在$my\_c$中，是一个由八个元素组成的一维数组，每个元素对应数组$my\_f$的一个元素。在第13行，我们使用$ax.plot()$绘制$my\_f$与$my\_c$的结果。默认情况下，它绘制一个二元图，用线连接连续的点。图3.7展示了代码清单3.8的结果。

```
1   import matplotlib.pyplot as plt
2   import numpy as np
3   
4   def ec(f, d, c0):
5       cl = c0/(d * (1-f) + f)
6       return cl
7   
8   my_f = np.linspace(0.3, 1, 8)
9   
10  my_c = ec(f=my_f, d=0.1, c0=100)
11  
12  fig, ax = plt.subplots()
13  ax.plot(my_f, my_c, label="Eq cryst. D = 0.1")
14  
15  ax.set_xlabel('F')
16  ax.set_ylabel('C [ppm]')
17  ax.legend()
```

**清单3.8** 求解方程（3.1），其中$F$从0.3变化到1并绘制结果

3.2 在地球科学中建立我们的第一个模型 35

```
1 my_f = np.linspace(0.3, 1, 8)
2 
3 print(my_f)
4 
5 ''''
6 Output:
7 [0.3 0.4 0.5 0.6 0.7 0.8 0.9 1. ]
8 ''''
```

# 清单3.9 np.linspace()语句

```
1 my_f = np.arange(0, 10, 1)
2 
3 print(my_f)
4 
5 ''''
6 Output:
7 [0 1 2 3 4 5 6 7 8 9]
8 ''''
```

# 清单3.10 np.arange()语句

```
1 import matplotlib.pyplot as plt
2 import numpy as np
3 
4 def ec(f, d, c0):
5     cl = c0/(d * (1-f) + f)
6     return cl
7 
8 my_f = np.linspace(0.3,1, 8)
9 
10 my_c1 = ec(f=my_f, d =0.1, c0=100)
11 my_c2 = ec(f=my_f, d=1, c0=100)
12 my_c3 = ec(f=my_f, d=2, c0=100)
13 
14 fig, ax = plt.subplots()
15 ax.plot(my_f, my_c1, label="Eq cryst. D = 0.1")
16 ax.plot(my_f, my_c2, label="Eq cryst. D = 1")
17 ax.plot(my_f, my_c3, label="Eq cryst. D = 2")
18 
19 ax.set_xlabel('F')
20 ax.set_ylabel('C [ppm]')
21 ax.legend()
```

# 清单3.11 探索不同$D$值下的方程（3.1）

```
1 import matplotlib.pyplot as plt
2 import numpy as np
3 
4 def ec(f, d, c0):
5     cl = c0/(d * (1-f) + f)
6     return cl
7 
8 my_f = np.linspace(0.3,1, 8)
9 
10 d = [0.1, 1, 2]
11
```

```
fig, ax = plt.subplots()

for my_d in d:
    my_c = ec(f=my_f, d=my_d, c0=100)
    ax.plot(my_f, my_c, label='Eq cryst. D = ' + str(my_d))

ax.set_xlabel('F')
ax.set_ylabel('C [ppm]')
ax.legend()
```

**清单3.12** 使用循环探索不同$D$值下的方程（3.1）

NumPy还提供了许多其他定义一维数组的方法。例如，*np.arange(start, stop, step)*函数提供了一种类似的方法来获取一维数组（参见代码清单3.10）。

为了研究不同$D$值下的方程（3.1），我们可以像代码清单3.11那样进行，其中我们为不同的$D$值定义了三个模型（第10–12行）。然后，我们在第14行生成的单个图表中绘制结果（第15–17行）。

不幸的是，代码清单3.11虽然对新手来说容易理解，但既不优雅也不高效。代码清单3.12展示了如何使用循环而不是分别定义每个模型来获得相同的结果。

## 3.3 空间数据表示简介

可视化空间数据是地质学的一项基本任务，并在许多领域有应用，例如地貌学、水文学、火山学和地球化学等，仅举几例。

本节概述一个简单的任务，以使我们熟悉空间数据。具体来说，我们将导入一个存储在.csv文件中的数字高程模型（DEM），并使用与高程值成比例的颜色显示每个点。.csv文件是一个文本文件，包含由分隔符（如逗号、制表符或分号）分隔的数据。首先，我们评估存储在文件DEM.csv中的数据集（参见图3.9），该数据集由四列组成：唯一索引、高程、*x*坐标和*y*坐标。该数据集来自意大利的翁布里亚地区。

现在考虑代码清单3.13。第1行和第2行导入了pandas库和matplotlib.pyplot子包，它们是用于管理和绘制科学数据的函数和方法的集合。第5行的命令*pd.read_csv()*导入了.csv文件“DEM.csv”，创建了一个名为*my_data*的新数据框（即一个表格）。*my_data*现在包含四列，分别名为*POINTID*、*ELEVATION*、*X_LOC*和*Y_LOC*。*POINTID*列包含唯一标识符，*ELEVATION*列包含高程，*X_LOC*和*Y_LOC*列包含（*x*, *y*）坐标。第6行的命令*plt.subplots()*生成一个包含单个坐标轴的图形。最后，第7行的命令*ax.scatter()*创建了一个散点图，填充



## 3.3 空间数据表示简介 37

![](img/b73c199e01551d756634b3f21e677f87_46_0.png)

图 3.9 DEM.csv 逗号分隔文件的内容 (http://www.umbriageo.regione.umbria.it)

图 3.10 代码清单 3.13 中代码的运行结果

![](img/b73c199e01551d756634b3f21e677f87_46_1.png)

每个点由 X_LOC 和 Y_LOC 定义，其颜色与 ELEVATION 成比例（见图 3.10）。代码清单 3.13 第 7 行的 `ax.scatter()` 函数的参数 `cmap='hot'` 将颜色条设置为“hot”。在这种情况下，颜色条的最低值和最高值分别对应于黑色和白色。中间颜色则反映了黑体温度逐渐升高时光辐射的顺序（图 3.10）。第 13-15 行提供了绘制颜色条（第 13 行）、设置颜色条标签（第 14 行）以及设置颜色条边缘颜色（第 15 行）的指令。图 3.11 展示了当 `cmap` 等于“plasma”时，代码清单 3.13 的结果。图 3.12 展示了 matplotlib 中可用的颜色映射范围。

![](img/b73c199e01551d756634b3f21e677f87_47_0.png)

图 3.11 与图 3.10 相同，但使用 cmap='plasma'

![](img/b73c199e01551d756634b3f21e677f87_47_1.png)

图 3.12 matplotlib 中可用的颜色映射示例

```
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import cm

my_data = pd.read_csv('DEM.csv')
fig, ax = plt.subplots()
ax.scatter(x = my_data.X_LOC.values,
           y = my_data.Y_LOC.values,
           c=my_data.ELEVATION.values,
           s=2, cmap='hot', linewidth=0, marker='o')
ax.axis('equal')
ax.axis('off')
colorbar = fig.colorbar(cm.ScalarMappable(cmap='hot'), extend='max', ax=ax)
colorbar.set_label('Elevation [m]', rotation=270, labelpad=20)
colorbar.outline.set_edgecolor('Grey')
```

**清单 3.13** 导入存储在 .csv 文件中的数字高程模型（DEM）数据，并将数据显示为散点图

## # 第二部分
### 描述地质数据

## # 第四章
### 地质数据集的图形可视化

#### 4.1 数据集的统计描述：关键概念

Ross [35] 指出，“统计学是从数据中学习的艺术。它涉及数据的收集、后续的描述以及分析，而分析常常会导致结论的得出。”本节为有效描述地质数据集提供了一些基本定义。数据可视化对于理解数据至关重要 [37]，因此数据可视化应始终优先于任何高级统计建模 [24, 37]。

**总体 (Population)**：总体是感兴趣的所有元素的集合。例如，假设我们收集一个选定区域（例如，层面、面理面、褶皱轴面、断层面和节理）内面状构造的走向和倾向。走向的总体就是所有走向的集合（例如，针对某一特定构造）。通常，整个总体无法被完全测量，因此我们必须分析总体的一个有限样本 [35]。

**样本 (Sample)**：需要详细研究的总体的一个子组被称为样本 [35]。例如，一系列走向测量值、泉水流量，或在火山地区选定地点的 CO₂ 流量测量数据。在地质学中，一块待分析的岩石也被称为样本，因为它源自特定岩层（即总体）的采样。

**离散数据和连续数据 (Discrete and continuous data)**：离散数据只能取特定的值。离散数据的一个例子是特定区域内泉水的数量。当数据可以在一个范围内取任意值时，则称为连续数据。全岩分析的结果和泉水流量测量值就是连续数据的例子 [35]。

**样本的频率分布 (Frequency distribution of a sample)**：样本的频率分布是一种表示形式，它呈现给定区间内的观测次数。它可以采用表格或图形形式 [35]。

## 4.2 单变量样本分布的可视化

### 直方图

直方图是一种条形图，包含相互邻接的平行条形，其高度代表感兴趣的量。它提供了对单变量样本分布的定性描述。直方图的纵轴可以表示绝对类别频率、相对类别频率或概率密度。区间（即组距）是连续的，通常大小相等，尽管这不是必须的。

对直方图的目视检查可以提供重要信息，包括：(1) 分布的对称程度；(2) 其离散程度；(3) 一个或多个高频类别区间的存在；(4) 间隙的出现；以及 (5) 异常值的存在。

Python 语句 `matplotlib.axes.Axes.hist()` 提供了一种灵活的方式来生成和绘制直方图。例如，考虑代码清单 4.1：第 1 行和第 2 行分别导入 pandas 库和 matplotlib.pyplot 模块。第 4 行通过导入“Smith_glass_post_NYT_data.xlsx”文件中的“Supp_traces”工作表来定义一个 DataFrame（即 `my_dataset`）。第 7 行生成一个包含单个 Axes 的新 Figure。第 8 行绘制 `my_dataset` 中 Zr 列的直方图。

参数 `bins` 定义 (1) 组距的数量（一个整数）和 (2) 组距的边界（一个序列）。在我们的具体案例中，`bins = 'auto'` 使用 matplotlib 的内部方法来估计最佳组距数量（图 4.1）。¹

```
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel(
    'Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

fig, ax = plt.subplots()
ax.hist(my_dataset.Zr, bins='auto', edgecolor='black', color='tab:blue', alpha=0.8)
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Counts')
```

**清单 4.1** 在 Python 中使用绝对频率绘制直方图分布

参数 `color` 和 `edgecolor` 分别定义条形填充的颜色和条形边缘的颜色。最后，参数 `alpha` 定义透明度。关于如何在 matplotlib 中自定义直方图的更多细节，请参阅官方文档。²

45

![](img/b73c199e01551d756634b3f21e677f87_52_0.png)

图 4.1 代码清单 4.1 的结果

```
1 import pandas as pd
2 import matplotlib.pyplot as plt
3
4 my_dataset = pd.read_excel(
5     'Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
6
7 fig, ax = plt.subplots()
8 ax.hist(my_dataset.Zr, bins='auto', edgecolor='black', color='tab:blue', alpha=0.8, density=True)
9 ax.set_xlabel('Zr [ppm]')
10 ax.set_ylabel('Probability Density')
```

**清单 4.2** 在 Python 中将直方图分布绘制为概率密度

代码清单 4.2 执行与代码清单 4.1 相同的操作，但在第 8 行添加了指令 $density = True$。当 $density = True$ 时，$y$ 轴报告的是概率密度（图 4.2）。在这种情况下，整个直方图下的面积（即积分）之和将等于 1。这是通过将绝对频率除以组距宽度来实现的。使用概率密度对应于近似概率分布的初步尝试，这将在第 9 章中描述。

![](img/b73c199e01551d756634b3f21e677f87_53_0.png)

**图 4.2** 代码清单 4.2 的结果

### 累积分布图

一个分布的累积分布函数（也称为累积密度函数）在值 $x$ 处的值，给出了获得小于或等于 $x$ 的值的概率。代码清单 4.3 展示了如何使用 *hist*() 绘制累积分布。它包括向 *hist*() 指令添加参数 *cumulative = 1* 或 *cumulative = True*。参数 *histtype='step'* 防止累积分布下方的区域被填充。最后，参数 *linewidth* 和 *color* 分别定义线宽和颜色（图 4.3）。

```
fig, ax = plt.subplots()
ax.hist(my_dataset.Zr, bins='auto', density=True, histtype='step', linewidth=2, cumulative=1, color='tab:blue')
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Likelihood of occurrence')
```

**清单 4.3** 在 Python 中绘制累积分布



## 4.3 准备出版级二值图

![](img/b73c199e01551d756634b3f21e677f87_54_0.png)

**图 4.3** 代码清单 4.3 的运行结果

### 子图

在 matplotlib 中，有多种方法可以创建多个子图。最简单的方法之一是先创建一个空的图形（即 *fig = plt.figure()*），然后使用 *fig.add_subplot(nrows, ncols, index)* 方法添加多个坐标轴（即子图）。参数 *(nrows)*、*(ncols)* 和 *index* 分别指定行数和列数 *(ncols)* 以及位置索引。*index* 从左上角的 1 开始，向右移动时递增。

为了更好地理解，请参考代码清单 4.4：第 1 行导入了 matplotlib.pyplot 模块，第 3 行生成了一个新的空图形（即 fig）。从第 5 行开始，我们使用 *fig.add_subplot()*（即第 5、9、13、17、21 和 25 行）创建并绘制了一个图表网格（即三列两行）。在每个图表的中间，我们使用命令 *text()* 插入文本，给出 *nrows*、*ncols* 和 *index*。最后，命令 *tight_layout()* 自动调整子图参数，使子图适合图形区域（图 4.4）。如果不使用 *tight_layout()*，图表的某些元素可能会重叠。

如前所述，代码清单 4.4 虽然对 Python 新手来说易于理解，但既不优雅也不高效。使用 for 循环可以获得相同的结果，如代码清单 4.5 所示。

```python
import matplotlib.pyplot as plt

fig = plt.figure()

for i in range(1, 7):
    ax = fig.add_subplot(2, 3, i)
    plt.text(0.5, 0.5, str((2, 3, i)), fontsize=18, ha='center')

plt.tight_layout()
```

**代码清单 4.5** 使用 *for* 循环创建的子图

### 标记

散点图或其他图表中的 *markers* 选项决定了用于标识图中样本的符号形状。代码清单 4.6 和图 4.5 展示了如何使用 *marker* 参数。表 4.1 列出了 Python 中可用的标记列表。

![](img/b73c199e01551d756634b3f21e677f87_56_0.png)

**图 4.5** 代码清单 4.6 的运行结果。更改标记的代码见表 4.1

```python
fig = plt.figure()

ax1 = fig.add_subplot(2, 2, 1)
ax1.scatter(my_dataset.Zr, my_dataset.Th, marker='x', label="cross")
ax1.set_xlabel("Zr [ppm]")
ax1.set_ylabel("Th [ppm]")
ax1.set_xlim([100, 1000])
ax1.set_ylim([0, 100])
ax1.legend()

ax2 = fig.add_subplot(2, 2, 2)
ax2.scatter(my_dataset.Zr, my_dataset.Th, marker='o', label="circle")
ax2.set_xlabel("Zr [ppm]")
ax2.set_ylabel("Th [ppm]")
ax2.set_xlim([100, 1000])
ax2.set_ylim([0, 100])
ax2.legend()

ax3 = fig.add_subplot(2, 2, 3)
ax3.scatter(my_dataset.Zr, my_dataset.Th, marker='^', label="triangle")
ax3.set_xlabel("Zr [ppm]")
ax3.set_ylabel("Th [ppm]")
ax3.set_xlim([100, 1000])
ax3.set_ylim([0, 100])
ax3.legend()

ax4 = fig.add_subplot(2, 2, 4)
ax4.scatter(my_dataset.Zr, my_dataset.Th, marker='d', label="diamond")
ax4.set_xlabel("Zr [ppm]")
ax4.set_ylabel("Th [ppm]")
ax4.set_xlim([100, 1000])
ax4.set_ylim([0, 100])
ax4.legend()

fig.tight_layout()
```

**代码清单 4.6** 在散点图中设置标记

**表 4.1** matplotlib 散点图和折线图的标记代码

| 标记 | 符号 | 标记 | 符号 | 标记 | 符号 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| . | ● | o | ● | v | ▼ |
| ^ | ▲ | < | ◀ | > | ▶ |
| 1 | ⦽ | 2 | ⦽ | 4 | ⦽ |
| 4 | ⦽ | 8 | ● | s | ■ |
| p | ⬡ | h | ⬡ | H | ● |
| + | + | x | ✕ | D | ◆ |
| d | ◆ | l | | |

### 标记尺寸

在散点图中，标记大小可以由选项 *s* 指定。代码清单 4.7 和图 4.6 展示了如何设置标记大小。

```python
fig = plt.figure()

ax1 = fig.add_subplot(2, 2, 1)
plt.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=10, label="size 10")
ax1.set_xlabel("Zr [ppm]")
ax1.set_ylabel("Th [ppm]")
ax1.set_xlim([100, 1000])
ax1.set_ylim([0, 100])
ax1.legend()

ax2 = fig.add_subplot(2, 2, 2)
ax2.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=50, label="size 50")
ax2.set_xlabel("Zr [ppm]")
ax2.set_ylabel("Th [ppm]")
ax2.set_xlim([100, 1000])
ax2.set_ylim([0, 100])
ax2.legend()

ax3 = fig.add_subplot(2, 2, 3)
ax3.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=100, label="size 100")
ax3.set_xlabel("Zr [ppm]")
ax3.set_ylabel("Th [ppm]")
ax3.set_xlim([100, 1000])
ax3.set_ylim([0, 100])
ax3.legend()

ax4 = fig.add_subplot(2, 2, 4)
ax4.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=200, label="size 200")
ax4.set_xlabel("Zr [ppm]")
ax4.set_ylabel("Th [ppm]")
ax4.set_xlim([100, 1000])
ax4.set_ylim([0, 100])
ax4.legend()

fig.tight_layout()
```

**代码清单 4.7** 在散点图中设置标记尺寸

### 标记颜色

在散点图中，可以通过选项 *edgecolor* 和 *c* 分别定义标记边框和主体的颜色（参见代码清单 4.8 和图 4.9）。选项 *c* 和 *edgecolor* 可以是一个颜色序列（例如，为图中的每个符号指定一种颜色）或一个单一值。在后一种情况下，图中所有符号使用相同的颜色。颜色值可以通过多种方式指定。示例包括十六进制 RGB 值（例如，“#8B0000”）、字母或名称（参见图 4.7，取自 matplotlib 官方文档<sup>3</sup>），以及灰度级别（即 0 到 1 之间的值，其中 0 是黑色，1 是白色）。

> <sup>3</sup> https://matplotlib.org/examples/color/named_colors.html.

![](img/b73c199e01551d756634b3f21e677f87_59_0.png)

**图 4.6** 代码清单 4.7 的运行结果

![](img/b73c199e01551d756634b3f21e677f87_59_1.png)

**图 4.7** 命名颜色，取自 matplotlib 官方文档

## 4 地质数据集的图形可视化

![](img/b73c199e01551d756634b3f21e677f87_60_0.png)

使用十六进制 RGB 值（也称为 HEX 代码）可以获得最大的颜色灵活性。HEX 代码由符号“#”后跟六位数字组成，这六位数字是三个十六进制值的序列，范围从 00 到 FF（即十进制的 0 到 255）。第一个、第二个和第三个十六进制值分别代表颜色的红色、绿色和蓝色分量。乍一看，HEX 表示法可能显得难以使用；然而，你只需要使用“颜色选择器”来选择你想要的颜色并获取相应的 HEX 代码。图 4.8 展示了 Google 提供的颜色选择器。

```python
fig = plt.figure()

ax1 = fig.add_subplot(2, 2, 1)
ax1.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=60, c='#8B0000'
            , edgecolor='#000000', label="example using hex RGB colors")
ax1.set_xlabel("Zr [ppm]")
ax1.set_ylabel("Th [ppm]")
ax1.set_xlim([100, 1000])
ax1.set_ylim([0, 100])
ax1.legend()

ax2 = fig.add_subplot(2, 2, 2)
ax2.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=60,  c='r',
            edgecolor='k', label="example using color letters")
ax2.set_xlabel("Zr [ppm]")
ax2.set_ylabel("Th [ppm]")
ax2.set_xlim([100, 1000])
ax2.set_ylim([0, 100])
ax2.legend()

ax3 = fig.add_subplot(2, 2, 3)
ax3.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=60, c='blue',
            edgecolor='black', label="example using color names")
ax3.set_xlabel("Zr [ppm]")
ax3.set_ylabel("Th [ppm]")
ax3.set_xlim([100, 1000])
ax3.set_ylim([0, 100])
ax3.legend()

ax4 = fig.add_subplot(2, 2, 4)
ax4.scatter(my_dataset.Zr, my_dataset.Th, marker='o', s=60, c='0.4',
    edgecolor='0', label="example using color gray levels")
ax4.set_xlabel("Zr [ppm]")
ax4.set_ylabel("Th [ppm]")
ax4.set_xlim([100, 1000])
ax4.set_ylim([0, 100])
ax4.legend()

fig.tight_layout()
```

**代码清单 4.8** 设置标记边框和主体的颜色

### 管理图例

图例是图表的一个基本元素，通常提供解读图中信息所需的关键符号。我们已经在第 3 章开头看到如何使用 `ax.legend()` 命令为绘图添加图例。请记住，`ax.legend()` 会自动为图中每个带标签的元素创建一个图例条目。

我们现在通过设置图例的位置和添加标题来自定义图例。`loc` 参数设置图例在图表中的位置。`loc` 的允许值包括 'best'、'upper right'、'upper left'、'lower left'、'lower right'、'center left'、'center'

![](img/b73c199e01551d756634b3f21e677f87_61_0.png)

**图 4.9** 代码清单 4.8 的运行结果



## 4.3 准备可发布的二进制图表

`loc` 参数可以包含图例左下角的坐标，如代码清单 4.9 所示，结果显示在图 4.10 中。如果指定，`loc` 参数默认为 'best' 选项，这意味着它会搜索与其他图形元素重叠最小的位置。`loc` 的常见值包括 'upper right'、'lower center'、'upper center' 和 'center'。

`title` 参数为图例添加标题，`title_fontsize` 定义其字体大小。

此外，`frameon`（True 或 False）、`ncol`（整数）和 `framealpha`（0 到 1 之间）分别定义边框、其透明度以及列数（参见代码清单 4.10 和图 4.11）。

```python
import pandas as pd
import matplotlib.pyplot as plt

myDataset1 = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

x = myDataset1.Zr
y = myDataset1.Th

loc_parameters = ['upper right', 'upper left', 'lower left', 'lower right', 'center', 'center left']
fig = plt.figure(figsize=(8, 4))
for i in range(len(loc_parameters)):
    ax = fig.add_subplot(2, 3, i + 1)
    ax.scatter(x, y, marker='s', color='#c7ddf4', edgecolor='#000000', label='loc = ' + loc_parameters[i])
    ax.set_xlabel("Zr [ppm]")
    ax.set_ylabel("Th [ppm]")
    ax.legend(loc=loc_parameters[i])
fig.tight_layout()
```

**代码清单 4.9** 使用 `loc` 参数自定义图例位置

![](img/b73c199e01551d756634b3f21e677f87_62_0.png)

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

my_dataset1 = my_dataset[my_dataset.Epoch == 'one']
my_dataset2 = my_dataset[my_dataset.Epoch == 'two']

fig = plt.figure()
ax1 = fig.add_subplot(2, 1, 1)
ax1.scatter(my_dataset1.Zr, my_dataset1.Th, marker='s', color='#c7ddf4',
            edgecolor='#000000', label='First Epoch')
ax1.scatter(my_dataset2.Zr, my_dataset2.Th, marker='o', color='#ff464a',
            edgecolor='#000000', label='Second Epoch')
ax1.set_xlabel('Zr [ppm]')
ax1.set_ylabel('Th [ppm]')
ax1.legend(loc='upper left', framealpha=1, frameon=True, title='Age < 15 ky', title_fontsize=10)

ax2 = fig.add_subplot(2, 1, 2)
ax2.scatter(my_dataset1.Zr, my_dataset1.Th, marker='s', color='#c7ddf4',
            edgecolor='#000000', label='First Epoch')
ax2.scatter(my_dataset2.Zr, my_dataset2.Th, marker='o', color='#ff464a',
            edgecolor='#000000', label='Second Epoch')
ax2.set_xlabel('Zr [ppm]')
ax2.set_ylabel('Th [ppm]')
ax2.legend(frameon=False, loc='lower right', ncol=2, title='Age < 15 ky', title_fontsize=10)

fig.tight_layout()
```

**代码清单 4.10** 自定义图例参数

### 四舍五入小数、文本格式化、符号与特殊字符

在图表中报告数据（例如在图例或注释中）通常需要对数字进行四舍五入或对字符串进行格式化。在这种情况下，`.format()` 方法是一个灵活且有用的工具：它允许在字符串中进行变量（即数字或字符串）的位置注入和值格式化。要将变量插入字符串，它使用占位符（即 `{}`）。此外，它还允许你格式化日期、时间和数字，并对小数进行四舍五入。为了更好地理解，请参考代码清单 4.11，其中展示了使用 `.format()` 的实际示例。在第 5 行和第 7 行，`.format()` 用于在文本的特定位置插入两个变量 `name` 和 `surname`。同样，第 12-15 行展示了如何插入一个值（即阿基米德常数）并将其四舍五入到特定位数。此外，代码清单 4.12 提供了关于在 `.format()` 中使用加号和减号（第 5 行和第 6 行）、将数字报告为百分比（第 12 行）以及科学计数法（第 18 行和第 19 行）的额外示例。

```python
# Introductory examples
name = 'Maurizio'
surname = 'Petrelli'
print('----------------------------------------')
print('My name is {}'.format(name))
print('----------------------------------------')
print('My name is {} and my surname is {}'.format(name, surname))
print('----------------------------------------')

# Decimal Number formatting
PI = 3.14159265358979323846
print('------------------------------------------------------------')
print("The 2 digit Archimedes' constant is equal to {:.2f}".format(PI))
print("The 3 digit Archimedes' constant is equal to {:.3f}".format(PI))
print("The 4 digit Archimedes' constant is equal to {:.4f}".format(PI))
print("The 5 digit Archimedes' constant is equal to {:.5f}".format(PI))
print('------------------------------------------------------------')
```

**代码清单 4.11** 熟悉 .format()

![](img/b73c199e01551d756634b3f21e677f87_64_0.png)

![](img/b73c199e01551d756634b3f21e677f87_64_1.png)

此外，转义字符 “\” 用于在字符串中插入非法字符（例如，当它们定义字符串时，`"` 或 `"`）或执行特定操作（例如，换行）。表 4.2 和代码清单 4.13 提供了一些有用的示例。

```python
# Explicit positive and negative reporting
a = +5.34352
b = -6.3421245
print('---------------------------------------------------')
print("The plus symbol is not reported: {:.2f} | {:.2f}".format(+5.34352, -6.3421245))
print("The plus symbol is reported: {:+.2f} | {:+.2f}".format(a, b))
print('---------------------------------------------------')

# Reporting as percent
c = 0.1558
print('---------------------------------------------------')
print("Reporting as percent: {:.1%}".format(c))
print('---------------------------------------------------')

# Scientific notation
d = 6580000000000
print('---------------------------------------------------')
print("Scientific notation using e: {:.1e}".format(d))
print("Scientific notation using E: {:.1E}".format(d))
print('---------------------------------------------------')

'''Results
---------------------------------------------------
The plus symbol is not reported: 5.34 | -6.34
The plus symbol is reported: +5.34 | -6.34
---------------------------------------------------
---------------------------------------------------
Reporting as percent: 15.6%
---------------------------------------------------
---------------------------------------------------
Scientific notation using e: 6.6e+12
Scientific notation using E: 6.6E+12
---------------------------------------------------
'''
```

**代码清单 4.12** 使用 .format() 报告数字的更多示例

我们的下一个挑战是在图表中插入符号和方程式。在我看来，在 matplotlib 中应用文本格式化（例如上标和下标）、插入符号（例如 μ 或 η）或引入特殊字符（例如 ±）的最简单和最直接的方法是使用 T<sub>E</sub>X 标记。简而言之，T<sub>E</sub>X 为 L<sup>A</sup>T<sub>E</sub>X 奠定了基础，L<sup>A</sup>T<sub>E</sub>X 是一种高质量的排版系统。实际上，L<sup>A</sup>T<sub>E</sub>X 是科学文档通信和出版的*事实标准*。⁴

⁴ https://www.latex-project.org.

**表 4.2** 使用转义字符 \ 在字符串中插入特殊字符或执行特定操作

| 命令 | 结果 | 命令 | 结果 | 命令 | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| \ n | 新行 | \ ' | 单引号 | \ " | 双引号 |
| \textbackslash | \ | \ ooo | 八进制值 | \ xhh | 十六进制值 |

```python
# Go to new line using \n
print('--------------------------------------------------')
print("My name is\nMaurizio Petrelli")

# Inserting characters using octal values
print('--------------------------------------------------')
print("\100 \136 \137 \077 \176")

# Inserting characters using hex values
print('--------------------------------------------------')
print("\x23 \x24 \x25 \x26 \x2A")
print('--------------------------------------------------')

'''Output:
--------------------------------------------------
My name is
Maurizio Petrelli
--------------------------------------------------
@ ^ _ ? ~
--------------------------------------------------
# $ % & *
--------------------------------------------------
'''
```

**代码清单 4.13** 如何使用转义字符 \ 的示例

由于教授 $\mathrm{TE}\mathrm{X}$ 和 $\mathrm{L}\mathrm{T}_{\mathrm{E}}\mathrm{X}$ 远超本书范围，读者可参阅相关专业书籍 [27, 28, 30]。话虽如此，了解一些特定的规则和符号将大大提高我们图表的质量。

请注意，matplotlib 中的任何文本元素都可以使用高级格式化、数学元素和符号。要在 matplotlib 中使用 $\mathrm{TE}\mathrm{X}$，我们在定义字符串的引号前加上 $r$（即 $r\text{'this is my string'}$），并在美元符号之间包含数学内容（即 $a+b=c\$)$ 。代码清单 4.14 展示了如何使用 $\mathrm{TE}\mathrm{X}$ 符号提高图表质量的示例（图 4.12）。

表 4.3 提供了一些常见的 $\mathrm{TE}\mathrm{X}$ 指令，例如如何应用上标和下标，插入希腊字母如 $\mu$、$\eta$ 和 $\pi$ 以及特殊字符如 $\pm$ 和 $\infty$，或数学表达式如 $\int_{a}^{b}$。



## 表 4.3 在 matplotlib 中引入 TeX 标记法。示例：r'$x ^ {2}$' → $x^2$

| TeX | 结果 | TeX | 结果 | TeX | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| x^{2} | $x^2$ | x_{2} | $x_2$ | \ pm | $\pm$ |
| \ alpha | $\alpha$ | \ beta | $\beta$ | \ gamma | $\gamma$ |
| \ rho | $\rho$ | \ sigma | $\sigma$ | \ delta | $\delta$ |
| \ pi | $\pi$ | \ eta | $\eta$ | \ mu | $\mu$ |
| \ int | $\int$ | \ sum | $\sum$ | \ prod | $\Pi$ |
| \ leftarrow | $\leftarrow$ | \ rightarrow | $\rightarrow$ | \ uparrow | $\uparrow$ |
| \ Leftarrow | $\Leftarrow$ | \ Rightarrow | $\Rightarrow$ | \ Uparrow | $\Uparrow$ |
| \ infty | $\infty$ | \ nabla | $\nabla$ | \ partial | $\partial$ |
| \ neq | $\neq$ | \ simeq | $\simeq$ | \ approx | $\approx$ |

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

def my_line(x, m, q):
    y = m * x + q
    return y

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_majors', engine='openpyxl')

my_dataset1 = my_dataset[my_dataset.Epoch == 'one']
my_dataset2 = my_dataset[my_dataset.Epoch == 'two']

x = np.linspace(52.5, 62, 100)
y = my_line(x, m=0.3, q=-10.3)

fig, ax = plt.subplots()

ax.scatter(my_dataset1.SiO2, my_dataset1.K2O, marker='s', color='#c7ddf4', edgecolor='#000000', label=r'$1^{st}$ Epoch')
ax.scatter(my_dataset2.SiO2, my_dataset2.K2O, marker='s', color='#ff464a', edgecolor='#000000', label=r'$2^{nd}$ Epoch')
ax.plot(x, y, color='#342a77')

ax.annotate(r'What is the l$\sigma$ for this point?', xy=(47.6, 6.6), xytext=(47, 8.8), arrowprops=dict(arrowstyle="->", connectionstyle="arc3"))
ax.text(52.4, 5.6, r'$ Na_2O = 0.3 \cdot SiO_2 -10.3$', dict(size=10, rotation=33))

ax.text(53.5, 5.1, r'$ \mu_{SiO_2} = \frac{a_{(1)}+a_{(2)}+\dots +a_{(n)}}{n}$ = ' + '{:.1f} [wt.%]'.format(57.721), dict(size=11.5))

ax.set_xlabel(r'SiO$_2$ [wt%]')
ax.set_ylabel(r'K$_2$O [wt%]')

ax.legend()
```

## 代码清单 4.14 在 matplotlib 中使用 TeX 标记法

![](img/b73c199e01551d756634b3f21e677f87_68_0.png)

这种方案的一个缺点是在字符串前添加 `r` 会禁止使用 `.format()` 和 `\` 作为转义字符。为了解决这个问题，你可以将字符串分割成子字符串，然后使用 `+` 符号将它们连接起来，正如代码清单 4.14 第 28 行所示。

### 二元图：plot() 与 scatter()

在前面的章节中，我们介绍了两种在二元图中可视化地质数据的不同方法：matplotlib 子包 pyplot 中实现的 `plot()` 和 `scatter()` 函数。这两种方法共享许多功能，并且通常可以互换使用。例如，考虑代码清单 4.15，它展示了如何绘制带有方形标记的二元图（图 4.13）。

当然，`plot()` 和 `scatter()` 在某些方面有所不同（见代码清单 4.16）；例如，`plot()` 只是用线连接由一系列 (x, y) 坐标定义的点（见图 4.14）。表 4.4 显示了可用于个性化 `plt.plot()` 图的主要参数。然而，`plot()` 函数在标记大小和颜色方面不如 `scatter()` 灵活。对于每个 `plot()` 声明，所有符号必须具有相同的大小和颜色。相反，`scatter()` 允许你为每个标记使用不同的颜色和大小。例如，图 4.14 显示了大小与 F 参数成正比且颜色由颜色序列定义的符号（见代码清单 4.16）。

偶尔，你可能需要结合使用 `plot()` 和 `scatter()`。例如，如果你想绘制并连接一系列具有不同颜色和尺寸的样本，你可以使用 `scatter()` 来绘制符号，使用 `plot()` 来绘制连接线。`zorder` 参数是一个整数，用于定义图中不同层的层序。在代码清单 4.16（第 33 和 34 行）中，`zorder` 将符号置于线条之上（图 4.14）。

## 表 4.4 用于个性化 *plot()* 图的参数

| 参数 | 值 | 描述 |
| :--- | :--- | :--- |
| alpha | [0,1] | 设置透明度 |
| color, c | 颜色值（例如，图 4.7 和 4.8） | 设置线条颜色 |
| fillstyle | {'full', 'left', 'right', 'bottom', 'top', 'none'} | 设置标记填充样式 |
| linestyle, ls | {'-', '--', '-.', ':', '', (offset, on-off-seq), ...} | 设置线条样式 |
| linewidth, lw | 浮点数 | 以点为单位设置线条宽度 |
| marker | 标记样式（例如，表 4.1） | 设置标记样式 |
| markeredgecolor, mec | 颜色值 | 设置标记边缘颜色 |
| markeredgewidth, mew | 浮点数 | 设置标记边缘宽度 |
| markerfacecolor, mfc | 颜色值 | 设置标记填充颜色 |
| markersize, ms | 浮点数 | 以点为单位设置标记大小 |

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset1 = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
    sheet_name='Supp_traces')

x = my_dataset1.Zr
y = my_dataset1.Th

fig = plt.figure()
ax1 = fig.add_subplot(1, 2, 1)
ax1.scatter(x, y, marker='s', color='#ff464a', edgecolor='#000000')
ax1.set_title("using scatter()")
ax1.set_xlabel("Zr [ppm]")
ax1.set_ylabel("Th [ppm]")
ax2 = fig.add_subplot(1, 2, 2)
ax2.plot(x, y, marker='s', linestyle='', color='#ff464a',
    markeredgecolor='#000000')
ax2.set_title("using plot()")
ax2.set_xlabel("Zr [ppm]")
ax2.set_ylabel("Th [ppm]")
fig.tight_layout()
```

**代码清单 4.15** 通常，*plot()* 和 *scatter()* 可以用于解决相同的任务。

## 4.3 准备用于出版的二元图

![](img/b73c199e01551d756634b3f21e677f87_70_0.png)

![](img/b73c199e01551d756634b3f21e677f87_70_1.png)

图 4.13 代码清单 4.15 的结果

```python
import matplotlib.pyplot as plt
import numpy as np

def ec(f, d, c0):
    cl = c0 / (d * (1-f) + f)
    return cl

my_f = np.linspace(0.1, 1, 10)

my_cl = ec(f=my_f, d=0.1, c0=100)

colors = ['#ff9494', '#cbeaa2', '#d1a396', '#828fc3', '#95b2e5', '#e9b8f4', '#f4b8e5', '#b8f4f2', '#c5f4b8', '#f9ca78']

fig = plt.figure()
ax1 = fig.add_subplot(2, 2, 1)
ax1.plot(my_f, my_cl, marker='o', linestyle='-', markersize=5)
ax1.set_xlabel('F')
ax1.set_ylabel('C [ppm]')

ax2 = fig.add_subplot(2, 2, 2)
ax2.scatter(my_f, my_cl, marker='o', s=my_f*150)
ax2.set_xlabel('F')
ax2.set_ylabel('C [ppm]')

ax3 = fig.add_subplot(2, 2, 3)
ax3.scatter(my_f, my_cl, marker='o', c=colors, s=my_f*150)
ax3.set_xlabel('F')
ax3.set_ylabel('C [ppm]')

ax4 = fig.add_subplot(2, 2, 4)
ax4.plot(my_f, my_cl, marker='', linestyle='-', zorder=0)
ax4.scatter(my_f, my_cl, marker='o', c=colors, s=my_f*150, zorder=1)
ax4.set_xlabel('F')
ax4.set_ylabel('C [ppm]')

fig.tight_layout()
```

代码清单 4.16 *plot()* 和 *scatter()* 之间的主要区别

![](img/b73c199e01551d756634b3f21e677f87_71_0.png)

图 4.14 代码清单 4.16 的结果

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel(
    'Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces'
)

epochs = ['one', 'two', 'three', 'three-b']
colors = ['#c8b4ba', '#f3ddb3', '#c1cd97', '#e18d96']
markers = ['o', 's', 'd', 'v']

fig, ax = plt.subplots()
for (epoch, color, marker) in zip(epochs, colors, markers):
    my_data = my_dataset[(my_dataset.Epoch == epoch)]
    ax.scatter(my_data.Zr, my_data.Th, marker=marker, s=50, c=color,
               edgecolor='0', label="Epoch " + epoch)

ax.set_xlabel("Zr [ppm]")
ax.set_ylabel("Th [ppm]")
ax.legend(title="Phlegraean Fields \n Age < 15 ky")
```

代码清单 4.17 在 Python 中创建用于出版的图表

## 4.3 准备用于出版的二元图

![](img/b73c199e01551d756634b3f21e677f87_72_0.png)

用于出版的图表示例

作为最后一个任务，我们准备一个用于出版的图表（见代码清单 4.17）。第 1 行和第 2 行分别导入 pandas 库和 matplotlib.pyplot 模块。第 4 行将 Excel 文件导入名为 *my_dataset* 的数据框中。第 7-9 行定义了三个序列，分别命名为 epochs、colors 和 markers。在第 11 行，我们生成一个新的空图，然后第 12 行实现了一个循环，使用 *zip()* 函数遍历 epochs、colors 和 markers 序列。这使我们能够同时遍历两个或多个列表。接下来，第 13 行通过使用 Epoch 列中的标签筛选 *my_dataset*，定义了一个新的数据框 *my_data*。在第 14 行，我们将结果 *my_data* 的 Zr 对 Th 散点图添加到第 11 行生成的图中。最后，我们添加了轴标签（第 16 和 17 行）和一个带标题的图例（第 18 行）。请注意，`\ n` 仅在图例标题中定义换行（图 4.15）。

```python
import pandas as pd
import seaborn as sns

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

my_dataset1 = my_dataset[['Ba', 'Zr', 'Th']]
sns.pairplot(my_dataset1)
```

代码清单 4.18 使用 *sns.pairplot()* 可视化多变量数据的初步尝试



## 4.4 多元数据的初步可视化

函数 *seaborn.pairplot()* 用于绘制数据集中变量之间的成对关系图。默认情况下，该函数会创建一个图表网格，其中数据集中的每个变量在单行中共享 $y$ 轴，在单列中共享 $x$ 轴。在对角线图表中，*pairplot()* 函数会绘制显示该列变量单变量分布的图表。⁵ 代码清单 4.18 展示了如何使用 Ba、Zr 和 Th 生成 *pairplot()* 图表。第 1 行和第 2 行分别导入 pandas 和 seaborn 库，第 4 行将一个 Excel 文件导入到名为 *my_dataset* 的 DataFrame 中。第 6 行通过筛选 *my_dataset* 中的 Ba、Zr 和 Th 列，生成了一个新的 DataFrame（即 *my_dataset1*）。关于 DataFrame 的筛选和切片的更多细节请参阅附录 D。最后，第 7 行使用代码清单 4.18 生成了一个成对关系图，如图 4.16 所示。

![](img/b73c199e01551d756634b3f21e677f87_73_0.png)

**图 4.16** 代码清单 4.18 的运行结果

> ⁵ https://seaborn.pydata.org/generated/seaborn.pairplot.html.

# 第 5 章

## 描述性统计 1：单变量分析

![](img/b73c199e01551d756634b3f21e677f87_74_0.png)

## 5.1 描述性统计基础

描述性统计涉及可用于汇总数据集的指标、工具和策略。这些指标从数据中提取，提供关于（1）数据集的位置（有时称为集中趋势）；（2）数据变化的程度（即离散程度）；（3）对称程度（即偏度）的信息。数据集位置的指标包括算术平均数、几何平均数和调和平均数。单峰分布的中位数和众数也是数据集位置的度量。数据集的总范围是离散程度的粗略估计。更精确的离散程度估计量是方差、标准差和四分位距。数据集的偏度可以通过诸如皮尔逊第一偏度系数或费舍尔-皮尔逊偏度系数等量来衡量。

## 5.2 位置

在描述性统计中，用一个单一的值来表示整个数据集的位置或位置是有用的。这个单一的值被定义为集中趋势。平均数、中位数和众数都属于这一类。

### 平均数

算术平均数 $\mu_A$ 是数据集中所有数字的平均值，定义为

$$\mu_A = \bar{z} = \frac{1}{n} \sum_{i=1}^{n} z_i = \frac{z_1 + z_2 + \cdots + z_n}{n}. \qquad (5.1)$$

几何平均数 $\mu_G$ 是一种平均数，它通过使用数据值的乘积来指示数据集的位置：

$$\mu_G = (z_1 z_2 \cdots z_n)^{\frac{1}{n}}. \qquad (5.2)$$

最后，调和平均数 $\mu_H$ 是

$$\mu_H = \frac{n}{\frac{1}{z_1} + \frac{1}{z_2} + \cdots + \frac{1}{z_n}}. \qquad (5.3)$$

下文中，除非特别说明，符号 $\mu$ 应理解为算术平均数。代码清单 5.1 和图 5.1 展示了在导入的数据集中获取特定特征（在我们的例子中是化学元素如锆，Zr 的浓度）的不同平均数的一种方法。

```
1  import pandas as pd
2  from scipy.stats.mstats import gmean, hmean
3  import matplotlib.pyplot as plt
4  
5  my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
6  
7  a_mean = my_dataset.Zr.mean()
8  g_mean = gmean(my_dataset['Zr'])
9  h_mean = hmean(my_dataset['Zr'])
10 
11 print ('---------')
12 print ('arithmetic mean')
13 print ("{0:.1f} [ppm]".format(a_mean))
14 print ('---------')
15 
16 print ('geometric mean')
17 print ("{0:.1f} [ppm]".format(g_mean))
18 print ('---------')
19 
20 print ('harmonic mean')
21 print ("{0:.1f} [ppm]".format(h_mean))
22 print ('---------')
23 
24 fig, ax = plt.subplots()
25 ax.hist(my_dataset.Zr, bins='auto', density=True, edgecolor='k', label='Measurements Hist', alpha=0.8)
26 ax.axvline(a_mean, color='purple', label='Arithmetic mean', linewidth=2)
27 ax.axvline(g_mean, color='orange', label='Geometric mean', linewidth=2)
28 ax.axvline(h_mean, color='green', label='Harmonic mean', linewidth=2)
29 ax.set_xlabel('Zr [ppm]')
30 ax.set_ylabel('Probability density')
31 ax.legend()
32 
33 
34 '''
35 Output:
36 ------
37 arithmetic mean
38 365.4 [ppm]
39 ------
40 geometric mean
41 348.6 [ppm]
42 ------
43 harmonic mean
44 333.8 [ppm]
45 ------
46 '''
```

**清单 5.1** 测量和绘制数据集的平均值

![](img/b73c199e01551d756634b3f21e677f87_76_0.png)

**图 5.1** 代码清单 5.1 的运行结果

### 中位数

中位数 $Me$ 是将数据集从最低值排序到最高值后位于中间的数字（参见代码清单 5.2 和图 5.2）。因此，要获得数据集的中位数，必须将数据从最小到最大排序。如果数据值的个数是奇数，则样本中位数是有序列表中的中间值；如果是偶数，则样本中位数是两个中间值的平均数 [35]。

```
1  import pandas as pd
2  import matplotlib.pyplot as plt
3  
4  my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
5  
6  median = my_dataset.Zr.median()
7  
8  print ('-------')
9  print ('median')
10 print("{0:.1f} [ppm]".format(median))
11 print ('--------')
12 
13 fig, ax = plt.subplots()
14 ax.hist(my_dataset.Zr, bins=20, density=True, edgecolor='k', label="Measurements Hist", alpha=0.8)
15 ax.axvline(median, color='orange', label='Median', linewidth=2)
16 ax.set_xlabel('Zr [ppm]')
17 ax.set_ylabel('Probability density')
18 ax.legend()
19 
20 '''
21 Output:
22 -------
23 median
24 339.4 [ppm]
25 --------
26 '''
```

**清单 5.2** 测量和绘制数据集的中位数

### 众数

数据集的众数 $Mo$ 是数据集中出现最频繁的值 [35]。在 Python 中，众数可以如代码清单 5.3 所示获得（图 5.3）。

![](img/b73c199e01551d756634b3f21e677f87_78_0.png)

**图 5.2** 代码清单 5.2 的运行结果

```
1	import pandas as pd
2	import numpy as np
3	import matplotlib.pyplot as plt
4
5	my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
6
7	hist, bin_edges = np.histogram(my_dataset['Zr'], bins=20, density=True)
8	modal_value = (bin_edges[hist.argmax()] + bin_edges[hist.argmax()+1])/2
9
10	print ('modal value: {0:.0f} [ppm]'.format(modal_value))
11
12	fig, ax = plt.subplots()
13	ax.hist(my_dataset.Zr, bins=20, density=True, edgecolor='k', label="Measurements Hist", alpha=0.8)
14	ax.axvline(modal_value, color="orange", label="Modal value", linewidth=2)
15	ax.set_xlabel('Zr [ppm]')
16	ax.set_ylabel('Probability density')
17	ax.legend()
18
19	'''
20	Output: modal value: 277 [ppm]
21	'''
```

**清单 5.3** 测量和绘制数据集的众数

![](img/b73c199e01551d756634b3f21e677f87_79_0.png)

**图 5.3** 代码清单 5.3 的运行结果

## 5.3 离散程度或尺度

在介绍了数据集集中趋势的几个估计量之后，我们现在考虑其变异性的度量。极差、方差和标准差都是数据集离散程度（即变异性）的估计量。

### 极差

数据集变异性的第一个粗略估计量是其极差 $R$，即数据集中最高值和最低值之差（参见代码清单 5.4 和图 5.4）：

$R = z_{\text{max}} - z_{\text{min}}.$

```
1 import pandas as pd
2 import matplotlib.pyplot as plt
3
4 my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
5
6 my_range = my_dataset['Zr'].max() - my_dataset['Zr'].min()
7
8 print ('--------')
9 print ('Range')
10 print("{:0:.0f}".format(my_range))
11 print ('--------')
12
13 fig, ax = plt.subplots()
14 ax.hist(my_dataset.Zr, bins=20, density=True, edgecolor='k', label='Measurements Hist')
15 ax.axvline(my_dataset['Zr'].max(), color='purple', label='Max value', linewidth=2)
16 ax.axvline(my_dataset['Zr'].min(), color='green', label='Min value', linewidth=2)
17 ax.axvspan(my_dataset['Zr'].min(), my_dataset['Zr'].max(), alpha=0.1, color='orange', label='Range = ' + "{0:.0f}".format(my_range) + ' ppm')
18 ax.set_xlabel('Zr [ppm]')
19 ax.set_ylabel('Probability density')
20 ax.legend()
```

**清单 5.4** 测量和绘制数据集的极差

![](img/b73c199e01551d756634b3f21e677f87_80_0.png)

**图 5.4** 代码清单 5.4 的运行结果

### 方差和标准差

总体分布 ($\sigma_p^2$) 和样本分布 ($\sigma_s^2$) 的方差定义为

$$\sigma_p^2 = \frac{\sum_{i=1}^n(z_i - \mu)^2}{n}, \quad (5.5)$$

$$\sigma_s^2 = \frac{\sum_{i=1}^n(z_i - \mu)^2}{n-1}. \quad (5.6)$$



## 5.3 离散度或尺度

标准差 $\sigma$ 是方差的平方根：

$$\sigma_{\mathrm{p}}=\sqrt{\sigma_{\mathrm{p}}^{2}}=\sqrt{\frac{\sum_{i=1}^{n}\left(z_{i}-\mu\right)^{2}}{n}}$$

$$\sigma_{\mathrm{s}}=\sqrt{\sigma_{\mathrm{s}}^{2}}=\sqrt{\frac{\sum_{i=1}^{n}\left(z_{i}-\mu\right)^{2}}{n-1}}.$$

样本分布的方差 $\sigma_{\mathrm{p}}^{2}$ 和标准差 $\sigma_{\mathrm{s}}$ 可以在 pandas 中估算，如代码清单 5.5 所示。

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

variance = my_dataset['Zr'].var()
stddev = my_dataset['Zr'].std()

print ('-------')
print ('Variance')
print("{0:.0f} [square ppm]".format(variance))
print ('-------')
print ('Standard Deviation')
print("{0:.0f} [ppm]".format(stddev))
print ('-------')

fig, ax = plt.subplots()
ax.hist(my_dataset.Zr, bins= 20, density = True, edgecolor='k', label='Measurements Hist')
ax.axvline(my_dataset['Zr'].mean()-stddev, color='purple', label=r'mean - 1$\sigma$', linewidth=2)
ax.axvline(my_dataset['Zr'].mean()+stddev, color='green', label=r'mean + 1$\sigma$', linewidth=2)
ax.axvspan(my_dataset['Zr'].mean()-stddev, my_dataset['Zr'].mean()+stddev, alpha=0.1, color='orange', label=r'mean $\pm$ 1$\sigma$')
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Probability density')
ax.legend()

'''
Output:
-------
Variance
14021 [square ppm]
-------
Standard Deviation
118 [ppm]
-------
'''
```

**代码清单 5.5** 测量并绘制数据集的方差和标准差

在 pandas 中，要估算整个总体的方差和标准差，你需要改变自由度 (ddof)。默认情况下，pandas 命令 `.var()` 和 `.std()` 使用 `ddof = 1`，即用 `n - 1` 来标准化测量值。设置 `.var(ddof = 0)` 和 `.std(ddof = 0)` 则会让 pandas 分别计算 $\sigma^2_p$ 和 $\sigma_p$。方差和标准差也可以作为 NumPy 数组的估计值，使用相同的 `.var()` 和 `.std()` 命令。与 pandas 不同，NumPy 的 `.var()` 和 `.std()` 实现默认使用 `ddof = 0`，分别计算总体方差 $\sigma^2_p$ 和总体标准差 $\sigma_p$。

### 四分位距

在描述性统计中，四分位距是第 75 百分位数和第 25 百分位数之间的差值，或者说是上四分位数和下四分位数之间的差值（参见代码清单 5.6 和图 5.6）。关于参数 `interpolation` 的含义，请参考官方文档。¹

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

q1 = np.percentile(my_dataset.Zr, 25, interpolation = 'midpoint')
q3 = np.percentile(my_dataset.Zr, 75, interpolation = 'midpoint')
iqr = q3 - q1 # Interquartile range (IQR)

print ('---------')
print ('Interquartile range (IQR): {0:.0f} [ppm]'.format(iqr))
print ('---------')

fig, ax = plt.subplots()
ax.hist(my_dataset.Zr, bins='auto', density=True, edgecolor='k', label='Measurements Hist')
ax.axvline(q1, color='purple', label='Q1', linewidth=2)
ax.axvline(q3, color='green', label='Q3', linewidth=2)
ax.axvspan(q1, q3, alpha=0.1, color='orange', label='Interquartile range (IQR)')
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Probability density')
ax.legend()
'''
Output:
--------
Interquartile range (IQR): 164 [ppm]
--------
'''
```

**代码清单 5.6** 测量并绘制数据集的四分位距

![](img/b73c199e01551d756634b3f21e677f87_83_0.png)

**图 5.6** 代码清单 5.6 的结果

## 5.4 偏度

在介绍了提供数据集集中趋势和变异性信息的各种参数之后，我们现在可以开始分析偏度，它反映了分布的形状。

偏度是一个统计参数，它提供了关于值分布对称性的信息。在对称分布的情况下，均值、中位数和众数是相同的：$Mo = Me = \mu_A$。但请注意，尽管这三个值的重合是对称分布的必要条件，但并不能保证分布的对称性。反之，这三个参数的不重合则表明分布是偏态的。特别是，当 $Mo < Me < \mu_A$ 和 $\mu_A < Me < Mo$ 时，分布的特征分别是右侧和左侧有尾部。

在 Zr 浓度分布的特定情况下，$Mo < Me < \mu_A$，如预期的那样，右侧出现了一个尾部（参见代码清单 5.7 和图 5.7）。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

a_mean = my_dataset.Zr.mean()
median = my_dataset.Zr.median()
hist, bin_edges = np.histogram(my_dataset['Zr'], bins=20, density=True)
modal_value = (bin_edges[hist.argmax()] + bin_edges[hist.argmax()+1])/2

fig, ax = plt.subplots()
ax.hist(my_dataset.Zr, bins=20, density=True, edgecolor='k', label="Measurements Hist")
ax.axvline(modal_value, color='orange', label='Modal Value', linewidth=2)
ax.axvline(median, color='purple', label='Median Value', linewidth=2)
ax.axvline(a_mean, color='green', label='Arithmetic mean ', linewidth=2)
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Probability density')
ax.legend()
```

**代码清单 5.7** 数据集偏度的定性测试

另一个提供样本分布偏度信息的参数是皮尔逊第一偏度系数，其公式为

![](img/b73c199e01551d756634b3f21e677f87_85_0.png)

**图 5.7** 代码清单 5.7 的结果

$$ \alpha_1 = \frac{(\mu - Mo)}{\sigma_s}. $$ (5.9)

第二个参数是皮尔逊第二偏度系数，

$$ \alpha_2 = \frac{3 (\mu - Me)}{\sigma_s}. $$ (5.10)

另一个提供样本偏度信息的参数是 Fisher-Pearson 偏度系数，

$$ g_1 = \frac{m_3}{m_2^{3/2}}, $$ (5.11)

其中

$$ m_i = \frac{1}{N} \sum_{n=1}^{N} (x[n] - \mu)^i. $$ (5.12)

在 Python 中，参数 $\alpha_1$、$\alpha_2$ 和 $g_1$ 可以按照代码清单 5.8 所示的方法来确定。

```python
import numpy as np
from scipy.stats import skew

a_mean = my_dataset.Zr.mean()
median = my_dataset.Zr.median()
hist, bin_edges = np.histogram(my_dataset['Zr'], bins=20,
                                density=True)
modal_value = (bin_edges[hist.argmax()] + bin_edges[hist.
                                argmax()+1])/2
standard_deviation = my_dataset['Zr'].std()

a1 = (a_mean - modal_value) / standard_deviation
a2 = 3 * (a_mean - median) / standard_deviation
g1 = skew(my_dataset['Zr'])

print ('-------')
print ("Pearson's first coefficient of skewness: {:.2f}".
                                 format(a1))
print ("Pearson's 2nd moment of skewness: {:.2f}".format(
                                  a2))
print ("Fisher-Pearson's coefficient of skewness: {:.2f}".
                                  format(g1))
print ('-------')

'''
Output:
-------
Pearson's first coefficient of skewness: 0.74
Pearson's 2nd moment of skewness: 0.66
Fisher-Pearson's coefficient of skewness: 1.26
-------
'''
```

**代码清单 5.8** 测量数据集的偏度

## 5.5 Pandas 中的描述性统计

根据 pandas 官方文档，命令 `describe()` “生成描述性统计数据，用于总结数据集分布的集中趋势、离散程度和形状，不包括 NaN（即非数字）值”（参见代码清单 5.9）。

```python
import pandas as pd

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

statistics = my_dataset[['Ba','Sr','Zr','La']].describe()

print(statistics)

'''
Output:
             Ba          Sr          Zr          La
count  370.000000  369.000000  370.000000  370.000000
mean   789.733259  516.422115  365.377397   74.861088
std    523.974960  241.922439  118.409962   18.256772
'''
```



## 5.9 在pandas中计算描述性统计

## 5.6 箱线图

箱线图（或箱形图）使用四分位距来描述数值数据组。此外，从箱体延伸出的线条（即“须线”）表示上下四分位数之外的变异性。异常值有时会以单独的符号绘制。具体来说，箱体的底部和顶部分别总是代表第一和第三四分位数。箱体内部总会画一条线来表示第二四分位数（即中位数）。使用matplotlib时，默认的须线长度是四分位距的1.5倍。任何未包含在须线之间的数据都被视为异常值。使用matplotlib库，可以如代码清单5.10和图5.8所示定义一个箱线图。请注意，`dict()`定义了一个字典（参见第2章）。此外，代码清单5.11和图5.9展示了如何使用seaborn库制作箱线图。

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
        sheet_name='Supp_traces')

fig, ax = plt.subplots()
my_flierprops = dict(markerfacecolor='#f8e9a1',
        markeredgecolor='#24305e', marker='o')
my_medianprops = dict(color='#f76c6c', linewidth = 2)
my_boxprops = dict(facecolor='#a8d0e6', edgecolor='#24305e')
ax.boxplot(my_dataset.Zr, patch_artist = True, notch=True,
        flierprops=my_flierprops, medianprops=my_medianprops,
        boxprops=my_boxprops)
ax.set_ylabel('Zr [ppm]')
ax.set_xticks([1])
ax.set_xticklabels(['all Epochs'])
plt.show()
```

**代码清单 5.10** 使用matplotlib制作箱线图

![](img/b73c199e01551d756634b3f21e677f87_88_0.png)

**图 5.8** 代码清单 5.10 的结果

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

fig, ax = plt.subplots()
ax = sns.boxplot(x="Epoch", y="Zr", data=my_dataset, palette="Set3")
```

**代码清单 5.11** 使用seaborn制作箱线图

![](img/b73c199e01551d756634b3f21e677f87_89_0.png)

**图 5.9** 代码清单 5.11 的结果

## 第6章
描述性统计 2：双变量分析

## 6.1 协方差与相关性

本章探讨如何捕捉两个变量之间的关系，这是双变量统计学的领域。首先，考虑图6.1，它由代码清单6.1生成。如图6.1所示，两个图表是不同的。根据上一章，我们知道如何使用位置指标（例如，算术平均值）、离散度指标（例如，标准差）和形状指标（例如，偏度）来描述图6.1中出现的每个变量（即La、Ce、Sc和U）。

然而，这些指标虽然对描述单个变量很有用，但无法捕捉变量之间的关系。例如，La与Ce的图表清楚地显示，随着La的增加，Ce也增加，反之亦然。数学家使用协方差和相关性的概念来描述这一点。相反，Sc和U之间无法定义任何简单的关系。

**定义** 来自两个随机变量$X$和$Y$的两组单变量样本$x$和$y$的协方差$Cov_{xy}$是它们联合变异性或相关程度的度量[23, 31]：

$$Cov_{xy} = \frac{\sum_{i=1}^n (y_i - \bar{y})(x_i - \bar{x})}{n-1}.$$

$Cov_{xy} > 0$表示$Y$和$X$之间存在正相关关系。相反，如果$Cov_{xy} < 0$，则关系为负相关[23, 31]。如果$X$和$Y$在统计上是独立的，那么$Cov_{xy} = 0$。请注意，虽然统计上独立的变量总是不相关的，但反之则不一定成立。

![](img/b73c199e01551d756634b3f21e677f87_91_0.png)

![](img/b73c199e01551d756634b3f21e677f87_91_1.png)

**图 6.1** 代码清单 6.1 的结果

```python
import pandas as pd
import matplotlib.pyplot as plt

my_dataset = pd.read_excel(
    'Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

fig = plt.figure()
ax1 = fig.add_subplot(2,1,1)
ax1.scatter(my_dataset.La, my_dataset.Ce, marker='o',
            edgecolor='k', color='#c7ddf4', label='CFC recent Activity')
ax1.set_xlabel('La [ppm]')
ax1.set_ylabel('Ce [ppm]')
ax1.legend()

ax2 = fig.add_subplot(2,1,2)
ax2.scatter(my_dataset.Sc, my_dataset.U, marker='o',
            edgecolor='k', color='#c7ddf4', label='CFC recent Activity')
ax2.set_xlabel('Sc [ppm]')
ax2.set_ylabel('U [ppm]')
ax2.legend()
```

**代码清单 6.1** 两个变量之间的线性关系

请注意，协方差取决于所检查的两个变量的量级。因此，它不能告诉我们这种关系的强度[23, 31]。协方差的归一化版本（即相关系数）使我们能够克服这一限制。相关系数的范围从-1到1，其大小表示线性关系的强度。

公式（6.2）定义了两个联合单变量数据集$X$和$Y$的相关系数$r_{xy}$，其特征是协方差$Cov_{xy}$和标准差$\sigma_{xx}$与$\sigma_{sy}$[23, 31]：

> \( r_{xy} = \frac{Cov_{xy}}{\sigma_{xx}\sigma_{sy}} = \frac{\sum_{i=1}^{n}(y_i - \bar{y})(x_i - \bar{x})}{\sqrt{\sum_{i=1}^{n}(y_i - \bar{y})^2 \sum_{i=1}^{n}(x_i - \bar{x})^2}} \tag{6.2} \)

根据定义，$r_{xy}$是尺度不变的，这意味着它不依赖于所考虑的值的量级。此外，$r_{xy}$满足以下关系[23, 31]：

> \( -1 \le r_{xy} \le 1 \tag{6.3} \)

对于pandas DataFrame，可以使用`cov()`和`corr()`函数轻松计算协方差和相关性。这些函数分别计算DataFrame的协方差矩阵和相关矩阵。协方差矩阵是一个显示DataFrame中变量之间协方差$Cov_{xy}$的表格。表格中的每个单元格显示两个变量之间的协方差。相关矩阵遵循与协方差表相同的逻辑，但给出的是相关系数。在后者中，对角线单元格都包含1，这对应于自相关系数。

代码清单6.2和图6.2报告了图6.1中报告的元素（即Ce、La、U和Sc）的协方差和相关矩阵的计算及后续表示。

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

my_dataset = pd.read_excel(
    'Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

my_sub_dataset = my_dataset[['Ce','La','U','Sc']]

cov = my_sub_dataset.cov()
cor = my_sub_dataset.corr()

fig = plt.figure(figsize=(11,5))

ax1 = fig.add_subplot(1,2,1)
ax1.set_title('Covariance Matrix')
sns.heatmap(cov, annot=True, cmap='cividis', ax=ax1)

ax2 = fig.add_subplot(1,2,2)
ax2.set_title('Correlation Matrix')
sns.heatmap(cor, annot=True, vmin=-1, vmax=1,
          cmap='coolwarm', ax=ax2)

fig.tight_layout()
```

**代码清单 6.2** 估计协方差和相关矩阵

请注意，$r_{xy}$的值接近零仅意味着$X$和$Y$不是线性相关的，并不排除其他关系[23, 31]。

要评估非线性关系，应使用其他参数。例如，斯皮尔曼等级相关系数是衡量两个数据集之间关系单调性的非参数度量。与皮尔逊相关系数一样，斯皮尔曼等级相关系数的范围是从$-1$到$+1$，其中0表示没有相关性。$-1$或$+1$的相关性意味着存在精确的单调关系。正相关意味着$Y$随着$X$的增加而增加。相反，负相关意味着$Y$随着$X$的增加而减少。在Python中，函数`scipy.stats.spearmanr()`计算斯皮尔曼相关系数以及相关的置信度（即$p$值）。



## 6.2 简单线性回归

考虑一个响应变量 $Y$ 和一个预测变量 $X$，我们可以使用 [23, 31] 定义一个线性模型：
$$Y = \beta_0 + \beta_1X + \epsilon, \tag{6.4}$$
其中 $\beta_0$ 和 $\beta_1$ 是系数，分别称为截距（即 $X=0$ 时 $Y$ 的预测值）和斜率（即 $X$ 每单位变化引起的 $Y$ 的变化）。量 $\epsilon$ 是残差误差 [23, 31]。使用最小二乘法（即使每个点到公式 (6.4) 的垂直距离的平方和最小化），$\beta_1$ 和 $\beta_0$ 分别使用公式 (6.5) 和 (6.6) 进行估计：
$$\beta_1 = \frac{\sum_{i=1}^n(y_i - \bar{y})(x_i - \bar{x})}{\sum_{i=1}^n(x_i - \bar{x})^2} = \frac{Cov_{xy}}{\sigma_{sx}^2} = r_{xy} \frac{\sigma_{sy}}{\sigma_{sx}}, \tag{6.5}$$
$$\beta_0 = \bar{y} - \beta_1 \bar{x}. \tag{6.6}$$
相关系数的平方 $r_{xy}^2$（其中 $0 \leq r_{xy}^2 \leq 1$）通常用于初步评估给定回归模型的质量。对模型进行更全面的评估需要对误差进行详细分析（即误差分析），这将在第 10 章讨论。Python 包含许多用于一阶线性回归的最小二乘法实现。例如，Scipy 统计模块中的 `linregress()` 函数（代码清单 6.3 和图 6.3）以及 statsmodels 中的线性回归模块。^1

^1 https://www.statsmodels.org.

```python
import pandas as pd
import scipy.stats as st
import numpy as np
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

fig = plt.figure()
ax1 = fig.add_subplot(2,1,1)
ax1.scatter(my_dataset.La, my_dataset.Ce, marker='o', edgecolor='k', color='#c7ddf4', label='CFC recent Activity')
b1, b0, rho_value, p_value, std_err = st.linregress(my_dataset.La, my_dataset.Ce)
x = np.linspace(my_dataset.La.min(), my_dataset.La.max())
y = b0 + b1*x
ax1.plot(x, y, linewidth=1, color='#ff464a', linestyle='--', label=r"fit param.: $\beta_0$ = " + '{:.1f}'.format(b0) + r" - $\beta_1$ = " + '{:.1f}'.format(b1) + r" - $r_{xy}^{2}$ = " + '{:.2f}'.format(rho_value**2))
ax1.set_xlabel('La [ppm]')
ax1.set_ylabel('Ce [ppm]')
ax1.legend(loc='upper left')

ax2 = fig.add_subplot(2,1,2)
ax2.scatter(my_dataset.Sc, my_dataset.U, marker='o', edgecolor='k', color='#c7ddf4', label='CFC recent Activity')
b1, b0, rho_value, p_value, std_err = st.linregress(my_dataset.Sc, my_dataset.U)
x = np.linspace(my_dataset.Sc.min(), my_dataset.Sc.max())
y = b0 + b1*x
ax2.plot(x, y, linewidth=1, color='#ff464a', linestyle='--', label=r"fit param.: $\beta_0$ = " + '{:.1f}'.format(b0) + r" - $\beta_1$ = " + '{:.1f}'.format(b1) + r" - $r_{xy}^{2}$ = " + '{:.2f}'.format(rho_value**2))
ax2.set_xlabel('Sc [ppm]')
ax2.set_ylabel('U [ppm]')
ax2.legend(loc='upper left')
```

**清单 6.3** 应用于图 6.1 数据的最小二乘线性回归

## 6.3 多项式回归

公式 (6.4) 中定义的线性模型可以很容易地推广到 $n$ 次多项式：

> $Y = \beta_0 + \beta_1 X + \beta_2 X^2 + \beta_3 X^3 + \cdots + \beta_n X^n + \epsilon.$  (6.7)

如果 $n > 1$，函数 $Y(X)$ 是非线性的，但回归模型仍然是线性的，因为回归参数 $\beta_0, \beta_1, \beta_2, \ldots, \beta_n$ 以线性项的形式进入公式 (6.7) [23, 31]。

例如，假设你在选定的时间间隔收集了一个地质量（例如，泉水流量），并且你希望用二阶、三阶和四阶多项式模型来拟合你的数据。代码清单 6.4 展示了如何使用 `numpy.polyfit()` 函数在 Python 中实现这一点（参见代码清单 6.4 和图 6.4）。

```python
1 import numpy as np
2 import matplotlib.pyplot as plt
3 
4 x = np.arange(1,6)
5 y = np.array([0,1,2,9,9])
6 
7 fig, ax = plt.subplots()
8 ax.scatter(x, y, marker = 'o', s = 100, color = '#c7ddf4', edgecolor = 'k')
9 orders = np.array([2,3,4])
10 colors = ['#ff464a','#342a77','#4881e9']
11 linestyles = ['-','--','-.']
12 
13 for order, color, linestyle in zip(orders, colors, linestyles):
14     betas = np.polyfit(x, y, order)
15     func = np.poly1d(betas)
16     x1 = np.linspace(0.5,5.5, 1000)
17     y1 = func(x1)
18     ax.plot(x1, y1, color=color, linestyle=linestyle, label="Linear model of order " + str(order))
19 ax.legend()
20 ax.set_xlabel('A quantity relevant in geology\n(e.g., time)')
21 ax.set_ylabel('A quantity relevant in geology\n(e.g., spring flow rate)')
22 fig.tight_layout()
```

**清单 6.4** $n$ 阶多项式回归

## 6.4 非线性回归

在回归分析中，线性和非线性项并不描述 $Y$ 与 $X$ 之间的关系，而是指以线性或非线性方式进入方程的回归参数 [23, 31]。例如，公式 (6.4) 和 (6.7) 的回归模型都是线性的。此外，公式 (6.8) 的回归模型也是线性的。详细来说，公式 (6.7) 和 (6.8) 都可以转换为线性形式 [23] [即公式 (6.9) 和 (6.10)]。

$$Y = \beta_0 + \beta_1 \log(X) + \epsilon.$$

例如，我们可以在公式 (6.7) 中设 $X^2 = X_2, X^3 = X_3, \ldots, X^n = X_n$，在公式 (6.8) 中设 $X_1 = \log(X)$。得到的两个方程都是线性的：

$$Y = \beta_0 + \beta_1 X + \beta_2 X_2 + \beta_3 X_3 + \cdots + \beta_n X_n + \epsilon,$$
$$Y = \beta_0 + \beta_1 X_1 + \epsilon.$$

通常，在线性模型中，所有回归参数都以线性方式进入方程，可能需要对数据进行变换 [23]。相比之下，在非线性模型中，$Y$ 与某些预测变量之间的关系是非线性的，或者某些参数以非线性方式出现，但无法进行任何变换使参数线性出现 [23]。表 6.1 提供了一份检查清单（修改自 [33]），用于确定线性回归是否适合你的数据集。

### 表 6.1 线性回归是否适合你的地质数据集？修改自 [33]

| 问题 | 讨论 |
|---|---|
| $X$ 和 $Y$ 是否通过一条直线相关？ | 对于许多地质应用，$X$ 和 $Y$ 之间的关系是非线性的，使得线性回归不适用。你应该要么变换数据，要么进行非线性曲线拟合 |
| 数据点围绕该直线的散点是否呈正态分布？ | 线性回归分析假设散点是高斯分布的 |
| 变异性在各处是否相同？ | 线性回归假设围绕最佳拟合线的散点在整条曲线上具有相同的标准差。如果 $X$ 值较高或较低的点往往离最佳拟合线更远（即存在异方差性），则此假设被违反 |
| $X$ 值是否已精确知道？ | 最小二乘线性回归模型假设 $X$ 值是完全正确的，这意味着 $X$ 相对于 $Y$ 的变异性非常小，并且实验误差或地质变异性仅影响 $Y$ 值 |
| 数据点是否独立？ | 一个点在线的上方还是下方是偶然的，不会影响另一个点在线的上方还是下方 |
| $X$ 和 $Y$ 值是否相互交织？ | 如果使用 $X$ 来计算 $Y$（反之亦然），则线性回归计算无效 |

岩石学中非线性回归的一个例子是应用晶体晶格应变模型 [20] 来解释实验数据。详细来说，该模型为量化岩浆系统中的分配系数 $D_i$ [20, 29] 提供了一个概念框架，其中 $D_i$ 由下式给出

> $$D_i = D_0 \exp \left\{ \frac{-4\pi E N_A \left[ \frac{r_0}{2}(r_i - r_0)^2 + \frac{1}{3}(r_i - r_0)^3 \right]}{RT} \right\}, \quad (6.11)$$

其中 $T$ 是温度，$r_i$ 是属于等价元素集合的微量元素 $i$ 的半径，$r_0$ 是使晶体晶格应变最小的理想元素的半径（即以最大的 $D_i$ 为特征），$D_0$ 是以半径 $r_0$ 为特征的理想元素的分配系数，$E$ 是该位点的表观杨氏模量，$N_A$ 和 $R$ 分别是阿伏伽德罗常数和通用气体常数 [20, 29]。如果你绘制 $\log_{10}(D_i)$ 与 $r_i$ 的关系图，公式 (6.11) 呈现近抛物线形状 [21]。

通常，$r_0$、$D_0$ 和 $E$ 是通过将公式 (6.11) 与实验测定的 $D_i$ 进行非线性回归拟合来估计的。



## 6.4 非线性回归

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

def func(r, r0, D0, E):
    R=8.314462618
    scale = 1e-21 # r的单位为埃（r^3对应10^-30米），E的单位为吉帕（10^9帕）
    T = 800 + 273.15
    Na=6.02e23
    return D0*np.exp((-4*np.pi*E*Na*((r0/2)*(r-r0)**2+(1/3)*(r-r0)**3)*scale)/(R*T))

def add_elements(ax):
    # 在图表上标注元素名称
    names = ['La', 'Ce', 'Nd', 'Sm', 'Eu', 'Gd', 'Dy', 'Er', 'Yb', 'Lu', 'Y', 'Sc']
    annotate_xs = np.array([1.172 + 0.01, 1.15 + 0.01, 1.123 + 0.01, 1.098 - 0.031, 1.087 - 0.028, 1.078 - 0.04, 1.052 + 0.005, 1.03 + 0.02, 1.008 + 0.01, 1.001 - 0.015, 1.04 -0.02, 0.885 - 0.03])
    annotate_ys = np.array([0.468 + 0.1, 1.050 + 0.2, 10.305 + 3, 31.283 - 13, 45.634 -17, 74.633- 30, 229.279 + 80, 485.500, 583.828 +200, 460.404 -220, 172.844 -70, 141.630])

    for name, annotate_x, annotate_y in zip(names, annotate_xs, annotate_ys):
        ax.annotate(name, (annotate_x, annotate_y))

Di = np.array([0.468, 1.050, 10.305, 31.283, 45.634, 74.633, 229.279, 485.500, 583.828, 460.404, 172.844, 141.630])
I_r = np.array([1.172, 1.15, 1.123, 1.098, 1.087, 1.078, 1.052, 1.03, 1.008, 1.001, 1.04, 0.885])

fig = plt.figure(figsize=(9,5))

# 置信域反射算法
ax1 = fig.add_subplot(1,2,1)
ax1.set_title("置信域反射算法")
ax1.scatter(I_r, Di, s=80, color='#c7ddf4', edgecolors='k', label='4 GPa - 1073 K, Kessel et al., 2005')

popt1, pcov1 = curve_fit(func, I_r, Di, method='trf', bounds=([0.8,0,0],[1.3,1000,1000]))

x1 = np.linspace(0.85,1.2,1000)
y1 = func(x1,popt1[0],popt1[1], popt1[2])
ax1.plot(x1,y1, color='#ff464a', linewidth=2,
    linestyle ='--', label=r'$r_0$ = ' + '{:.3f}'.
    format(popt1[0]) + r', $D_0$ = ' + '{:.0f}'.
    format(popt1[1]) + ', E = ' + '{:.0f}'.format(
    popt1[2]))
add_elements(ax = ax1)
ax1.set_yscale('log')
ax1.set_xlabel(r'离子半径 ($\AA$)')
ax1.set_ylabel(r'$D_i$')
ax1.set_ylim(0.005,3000)
ax1.legend()

# Levenberg-Marquardt算法
ax2 = fig.add_subplot(1,2,2)
ax2.set_title("Levenberg-Marquardt算法")
ax2.scatter(I_r, Di, s=80, color='#c7ddf4',
    edgecolors='k', label='4 GPa - 1073 K, Kessel
    et al., 2005')
popt2, pcov2 = curve_fit(func, I_r, Di, method='lm'
    , p0=(1.1,100,100))
x2 = np.linspace(0.85,1.2,1000)
y2 = func(x2,popt2[0],popt2[1], popt2[2])
ax2.plot(x2,y2, color='#4881e9', linewidth=2,
    linestyle ='--', label=r'$r_0$ = ' + '{:.3f}'.
    format(popt2[0]) + r', $D_0$ = ' + '{:.0f}'.
    format(popt2[1]) + ', E = ' + '{:.0f}'.format(
    popt2[2]))
add_elements(ax = ax2)
ax2.set_yscale('log')
ax2.set_xlabel(r'离子半径 ($\AA$)')
ax2.set_ylabel(r'$D_i$')
ax2.set_ylim(0.005,3000)
ax2.legend()

fig.tight_layout()
```

**代码清单 6.5**  在晶体应变模型框架内，从一组实验 $D_i$ 数据中提取 $r_0$、$D_0$ 和 $E$ 的最小二乘非线性回归 [20]

在Python中，函数 `scipy.optimize.curve_fit()` 应用非线性最小二乘法来拟合数据，并可用于从 $D_i$ 的实验结果中提取 $r_0$、$D_0$ 和 $E$。具体来说，`curve_fit()` 基于三种算法：置信域反射算法 [22]、矩形置信域的狗腿算法 [38] 和 Levenberg-Marquardt 算法 [32]。关于控制非线性回归的算法的详细描述超出了本书的范围，但可以在更专业的书籍中找到（例如，参见 [36]）。作为示例，代码清单 6.5 重现了文献 [29] 中图 2 所报告的结果。

图 6.5 显示了使用置信域反射算法 [22] 并对 $r_0$、$D_0$ 和 $E$ 设置边界（代码清单 6.5 第 31 行）以及使用 Levenberg-Marquardt 算法 [32] 并设定 $r_0$、$D_0$ 和 $E$ 的初始猜测值（见 p0，代码清单 6.5 第 48 行）对公式 (6.11) 的最佳拟合结果。两种算法返回了相同的最佳拟合参数（图 6.5）。

# 第三部分
## 地质学中的积分与微分方程

# 第7章
## 数值积分

### 7.1 定积分

从运算角度看，积分主要涉及两类不同的问题 [57]。第一类问题是不定积分，涉及根据给定的导数来找出函数 [57]。第二类问题是定积分，它通过对大量极小量进行求和来求面积、体积、重心等 [57]。

对于大多数地质应用，涉及积分的问题都可以简化为定积分。

**非正式定义：** 给定一个实变量 $x$ 的函数 $f$，函数 $f(x)$ 在实数区间 $[a, b]$ 上的定积分（$S$）是由 $f(x)$、$x$ 轴以及垂直线 $x = a$ 和 $x = b$ 所围成的面积（图 7.1）。

注意，$x$ 轴上方和下方的区域在求和中分别带有正号和负号（图 7.2）。

### 7.2 积分的基本性质

定积分具有一些有趣的性质，这些性质通过将复杂问题简化为更简单的问题，通常对解决复杂问题很有用。下面列出了三个这样的性质：

可加性：

$$
\int_{a}^{b} f(x)dx + \int_{b}^{c} f(x)dx = \int_{a}^{c} f(x)dx, \quad \text{(7.1)}
$$

$$
\int_{a}^{a} f(x)dx = 0, \quad \text{(7.2)}
$$

$$
\int_{a}^{b} f(x)dx = -\int_{b}^{a} f(x)dx. \quad \text{(7.3)}
$$

常数缩放：

$$
\int_{a}^{b} cf(x)dx = c \int_{a}^{b} f(x)dx. \quad \text{(7.4)}
$$

和的积分：

$$
\int_{a}^{b} [f(x) + g(x)]dx = \int_{a}^{b} f(x)dx + \int_{a}^{b} g(x)dx. \quad \text{(7.5)}
$$

### 7.3 定积分的解析解与数值解

通常，解析方法给出精确解，但有时无法获得这样的解。相比之下，数值方法给出具有可接受公差的近似解（即，误差由已知的置信限表征）。此外，当函数仅在离散点上进行经验估计时（如大多数地质取样情况，例如火山地区的挥发分通量），数值方法是我们唯一的选择。

定积分解析解的详细描述超出了本书的范围，因此下文我将不加证明地给出微积分基本定理的定义，并基于Python的符号方法给出几个简单的例子。然而，数值方法将被详细讨论，主要关注即使在 $f(x)$ 未数学定义的情况下（即我们只知道 $f(x)$ 的有限数量固定值时）也能求解定积分的算法，正如许多地质领域的采样情况。

### 7.4 微积分基本定理与解析解

微积分基本定理

微积分基本定理阐述了微分与积分之间的解析联系。该定理由两部分组成，第一部分建立了微分与积分之间的关系 [57, 59]。

**第一部分。** 如果 $F(x)$ 在区间 $[a, b]$ 上连续，且函数 $F(x)$ 定义为

$$F(x) = \int_{a}^{x} f(t)dt, \quad (7.6)$$

那么在 $[a, b]$ 上 $F'(x) = f(x)$，我们将 $F(x)$ 定义为 $f(x)$ 的“原函数”。该定理的第二部分确认，如果我们能确定被积函数的一个原函数，那么我们可以通过在区间端点处计算原函数并相减来求定积分的值。

**第二部分。** 如果 $f(x)$ 在区间 $[a, b]$ 上连续，且 $F(x)$ 是 $f(x)$ 的原函数，那么

$$\int_{a}^{b} f(x)dx = F(b) - F(a). \quad (7.7)$$



## 解析解：Python中的符号方法

符号计算以符号方式操作和求解数学表达式[12]。在符号计算中，数学对象被精确表示，而非像数值解那样近似表示[12]。同样，含有未计算变量的数学表达式保持符号形式[12]。在Python中，SymPy包使用符号方法来简化表达式、计算导数、积分和极限、求解方程、处理矩阵等[12]。一个简单的例子是图7.3，它展示了如何使用SymPy分析地求解以下两个定积分：

$$\int_{1}^{6} 12x^3 - 9x^2 + 2 \, dx = [3x^4 - 3x^3 + 2x]_{1}^{6} = (3252 - 2) = 3250, \quad (7.8)$$
$$\int_{0}^{1} \sin(x) \, dx = [-\cos(x)]_{0}^{1} = 1 - \cos(1) \simeq 0.46. \quad (7.9)$$

### 7.5 定积分的数值解

### 矩形法

数值近似定积分解的最简单方法是将感兴趣的区域划分为许多宽度相等但高度可变的矩形，然后将每个矩形的面积相加以获得曲线下的面积（即定积分；参见图7.4）：

$$ \int_a^b f(x)dx \approx h \sum_{i=0}^{n-1} f(x_i), \quad (7.10) $$

其中 $n$ 是矩形的数量，$x_0 = a$，$x_n = b$，并且

$$ h = \frac{b-a}{n}. \quad (7.11) $$

公式(7.10)和图7.4中描述的程序是所谓的“左矩形”近似法。其他选择包括“右矩形”[公式(7.12)]和“中点矩形”[公式(7.13)]近似法（图7.5）：

$$ \int_a^b f(x)dx \approx h \sum_{i=1}^{n} f(x_i), \quad (7.12) $$
$$ \int_a^b f(x)dx \approx h \sum_{i=0}^{n-1} \frac{f(x_i) + f(x_{i+1})}{2}. \quad (7.13) $$

用矩形填充 $f(x)$ 大致近似了感兴趣的区域。然而，在边界 $a$ 和 $b$ 之间插入的矩形越多，近似就越准确，因为未覆盖的区域变得更小。我们可以在Python中编写一个简单的函数来实现矩形法（代码清单7.1）。

```python
import numpy as np

def integrate_rec(f, a, b, n):
    # Implementation of the rectangle method
    h = (b-a)/n
    x = np.linspace(a, b, n+1)
    i=0
    area=0
    while i<n:
        sup_rect =  f(x[i])*h
        area += sup_rect
        i += 1
    return area
'''
We test the Rectangle method on the sine function
where the definite integral in the interval [0,
π/2] is equal to 1.
'''

sup_5 = integrate_rec(np.sin, 0, np.pi/2, 5)
sup_10 = integrate_rec(np.sin, 0, np.pi/2, 10)
sup_100 = integrate_rec(np.sin, 0, np.pi/2, 100)

print('Using n=5, the rectangle method returns a
value of {:.2f}'.format(sup_5))
print('Using n=10, the rectangle method returns a
value of {:.2f}'.format(sup_10))
print('Using n=100, the rectangle method returns
a value of {:.2f}'.format(sup_100))

'''
Output:
Using n=5, the rectangle method returns a value
of 0.83
Using n=10, the rectangle method returns a value
of 0.92
Using n=100, the rectangle method returns a value
of 0.99
'''
```

**清单 7.1** 求解定积分的矩形法则

### 梯形法

梯形法是类似于矩形法的一种技术的基础。梯形法使用梯形（而非矩形）来填充 f(x) 下的面积（图7.6）。公式(7.14)和代码清单7.2分别给出了梯形法的数学公式及其Python实现：

$$S = \int_{a}^{b} f(x)dx \approx h \left[ \frac{f(x_0) + f(x_n)}{2} + \sum_{i=1}^{n-1} f(x_i) \right]. \quad (7.14)$$

```python
import numpy as np

def integrate_trap(f, a, b, n):
    # Implementation of the trapezoidal rule
    h = (b-a)/n
    x = np.linspace(a, b, n+1)
    i=1
    area = h*(f(x[0]) + f(x[n]))/2
    while i<n:
        sup_rect = f(x[i])*h
        area += sup_rect
        i += 1
    return area

'''
We test the trapezoidal rule on the known sine
function where the
definite integral in the interval [0, π/2] is
equal to 1.
'''

sup_5 = integrate_trap(np.sin, 0, np.pi/2, 5)
sup_10 = integrate_trap(np.sin, 0, np.pi/2, 10)

print('Using n=5, the trapezoidal rule returns a
value of {:.2f}'.format(sup_5))
print('Using n=10, the trapezoidal rule returns a
value of {:.2f}'.format(sup_10))
```

**清单 7.2** 求解定积分的梯形法则

### 使用scipy的梯形法和复合辛普森法则

`scipy.integrate`子包实现了许多求解定积分的技术，包括上一段提到的梯形法和复合辛普森法则。

复合辛普森法则是一种使用二次函数在每对连续子区间上近似积分的技术（图7.7）。计算定积分的最终公式为

$$S = \int_{a}^{b} f(x) dx \approx \frac{h}{3} \sum_{i=1}^{n/2} [f(x_{2i-2}) + 4f(x_{2i-1}) + f(x_{2i})], \quad (7.15)$$

其中 $n$ 是偶数，表示 $[a, b]$ 的子区间数量，其设定方式与矩形法和梯形法类似。

代码清单7.3使用 `scipy.integrate` 子包将梯形法和复合辛普森法则应用于方程 $y = x^2$（图7.8）。

```python
import numpy as np
from scipy import integrate

x = np.linspace(0, 9, 3) # 3 divisions [x0,x1,x2], n=2
y = x**2

sup_trapz = integrate.trapz(y, x)
sup_simps = integrate.simps(y, x)

print('Using n=2, the trapezoidal rule returns a
    value of {:.0f}'.format(sup_trapz))
print('Using n=2, the composite Simpson rule
    returns a value of {:.0f}'.format(sup_simps))
'''
Output:
Using n=2, the trapezoidal rule returns a value
    of 273
Using n=2, the composite Simpson rule returns a
    value of 243
'''
```

**清单 7.3** 将梯形法和复合辛普森法则应用于方程 y = x^2

## 7.6 计算地质构造的体积

定积分在地质学中的一个应用是估计无法用简单几何形状近似的构造体积。例如，体积估算是油气勘探和生产中最基本和最广泛应用的任务之一[58]。

从定性角度看，为了近似一个固体的体积，我们想象将其切成许多部分。然后，我们使用可量化的几何形状（例如梯形棱柱）估算每个部分的体积。最后，我们将所有体积相加得出我们的估计值[58, 59]。

从定量角度看，如果两个连续切片平面之间的距离是无穷小的，我们可以用定积分来数学表达这个过程：

$$V = \int_{a}^{b} A(x)dx$$

其中 $V$ 是从 $x=a$ 延伸到 $x=b$ 的固体体积，$A(x)$ 是该体积与平行于 $y-z$ 平面并通过点 $(x, 0, 0)$ 的平面的交面积（图7.9）。

代码清单7.4展示了如何将公式(7.16)应用于图7.9所示的构造。

```python
import numpy as np
from scipy import integrate

conturs_areas = np.array([194135, 136366, 79745,
    38335, 18450, 9635, 3895])
x = np.array([0, 25, 50, 75, 100, 125, 150])

vol_traps = integrate.trapz(conturs_areas, x)
vol_simps = integrate.simps(conturs_areas, x)

print('The trapezoidal rule returns a volume of {:.0f} cubic meters'.format(vol_traps))
print('The composite Simpson rule returns a volume of {:.0f} cubic meters'.format(vol_simps))
```

**清单 7.4** 将公式(7.16)应用于估算图7.9所示地质构造的体积



## 7.7 计算岩石静压力

我们将岩石静压力定义为特定深度处，由上覆岩石重量引起的垂直压力。在重力加速度下，静止岩体（假设为绝热压缩、流体静力平衡和球对称）所施加的压力[56]与岩石密度的关系为

> $$p(z) = p_0 + \int_{z_1=0}^{z} \rho(z_1)g(z_1)dz_1, \quad (7.17)$$

其中 $p(z)$ 是深度 $z$ 处的压力，$p_0$ 是地表压力，$\rho(z_1)$ 是岩体体积密度随深度变化的函数，$g(z_1)$ 是重力加速度。

作为零阶近似，我们假设 $p_0 = 0$，且 $\rho(z)$ 和 $g(z)$ 均为常数，此时式 (7.17) 简化为

> $$p(z) = \rho g z. \quad (7.18)$$

代码清单 7.5 展示了式 (7.18) 的 Python 实现。

```python
def simple_lithopress(z,ro=2900, g=9.8):
    pressure = z*g*ro/1e6 # 返回 MPa 单位的压力
    return pressure

my_pressure = simple_lithopress(z=2000)
print('The pressure at 2000 meters is {0:.0f} MPa'.format(my_pressure))

'''
Output: The pressure at 2000 meters is 57 MPa
'''
```

**清单 7.5** 展示式 (7.18) Python 实现的简单代码清单

我们现在着手实现完整的式 (7.17)。利用来自[40, 46]的数据，并假设 $\rho$ 在每个层壳（即地壳、上地幔、下地幔、外核和内核）的上下限之间线性变化，我们创建了一个数组，作为 $\rho(z)$ 的一阶近似（表 7.1、代码清单 7.6 和图 7.10）。

表 7.1 地球圈层与相对密度

| 圈层 | 起始半径 r (km) | 终止半径 r (km) | 厚度 (km) | 底部密度 (kg/m$^3$) | 顶部密度 (kg/m$^3$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 内核 | 1 | 1220 | 1220 | 13100 | 12800 |
| 外核 | 1221 | 3479 | 2259 | 12200 | 9900 |
| 下地幔 | 3480 | 5650 | 2171 | 5600 | 4400 |
| 上地幔 | 5651 | 6370 | 720 | 4130 | 3400 |
| 地壳 | 6371 | 6400 | 30 | 3100 | 2700 |

```python
import numpy as np
from scipy.integrate import trapz
import matplotlib.pyplot as plt

r = np.linspace(1,6400,6400)

def density():
    ro_inner_core = np.linspace(13100, 12800,
                               1220)
    ro_outer_core = np.linspace(12200,  9900,
                               2259)
    ro_lower_mantle = np.linspace(5600,4400,2171)
    ro_upper_mantle = np.linspace(4130,3400,720)
    ro_crust = np.linspace(3100,2700,30)

    ro_final = np.concatenate((ro_inner_core,
                               ro_outer_core,  ro_lower_mantle,
                               ro_upper_mantle,  ro_crust))

    return ro_final

ro = density()

fig, ax = plt.subplots()
ax.plot(r,ro, label="Densities on the Earth's Interior")
ax.set_ylabel(r"Density [Kg/m$^3$]")
ax.set_xlabel("Distance from the Earth center r [km]")
ax.legend()
ax.grid()
```

清单 7.6 定义地球内部的密度

**图 7.11** 代码清单 7.7 的结果

为简化数据呈现，我们定义了一个新变量 $r$（距地心的径向距离）为 $r = R - z$，其中 $R \approx 6400$ km 是地球半径，地球被近似为一个球体。

距地心 $r$ 处的重力加速度 $g(r)$ [56] 通过以下公式估算

$$g(r) = \frac{4\pi G}{r^2} \int_{r_1=0}^{r} \rho(r_1)r_1^2dr_1, \quad (7.19)$$

其中 $G = (6.67408 \pm 0.0031) \times 10^{-11}$ m$^3$ kg$^{-1}$ s$^{-2}$ 是“万有引力常数”（见代码清单 7.7 和图 7.11）。最后，代码清单 7.8 和图 7.12 报告了式 (7.17) 的完整实现，范围从地球表面（$z=0$ km）到地心（$z \approx 6400$ km）。

```python
def gravity(r):
    g = np.zeros(len(r))
    Gr = 6.67408e-11
    r = r * 1000 # 从公里转换为米
    for i in range(1,len(r)):
        r1 = r[0:i]
        ro1 = ro[0:i]
        r2 = r1[i-1]
        y = ro1*r1**2
        y_int = trapz(y,r1)
        g1 = ((4 * np.pi*Gr)/(r2**2)) * y_int
        g[i] = g1
    return g

g = gravity(r)

fig, ax = plt.subplots()
ax.plot(r,g)
ax.grid()
ax.set_ylabel(r'g [m/s$^2$]')
ax.set_xlabel('Distance from the Earth center r [km]')
```

**清单 7.7** 计算地球内部的重力加速度

```python
def pressure(r, ro, g):
    p = np.zeros(len(r))
    r = r *1000
    for i in range(0,len(r)):
        r1 = r[i:len(r)]
        ro1 = ro[i:len(r)]
        g1 = g[i:len(r)]
        y = ro1*g1
        p1 = trapz(y,r1)
        p[i] = p1
    return p

p = pressure(r,ro,g)/1e9 # 以 GPa 为单位
z = np.linspace(6400, 1, 6400)

fig, ax = plt.subplots()
ax.plot(z,p)
ax.grid()
ax.set_ylabel('P [GPa]')
ax.set_xlabel('Depth z from the Earth Surface [km]')
```

**清单 7.8** 计算地球内部的压力

**图 7.12** 代码清单 7.8 的结果

## 第 8 章
## 微分方程

### 8.1 引言

**定义** 微分方程是关联一个或多个函数及其导数的方程[60]。

从定性角度看，微分方程描述了一个变量相对于另一个变量的变化速率。例子包括放射性物质原子数随时间的变化率，或岩浆冷却过程中温度的变化率[42]。如果一个方程仅包含常微分导数，则称为常微分方程（ODE）[60]。换句话说，ODE 依赖于单个自变量。为了澄清这个概念，ODE 具有一个自变量（例如，$t$），一个因变量[例如，$y = N(t)$]，以及因变量关于自变量的导数（例如，$dN/dt$）。除了自变量、因变量及其导数之外的其他一切都是常数[49]。放射性衰变定律（即放射性物质单位时间内的变化）就是一个 ODE 的例子：

$$\frac{dN}{dt} = -\lambda N(t), \quad \text{(8.1)}$$

其中 $N(t)$ 是时间 $t$ 时的放射性原子核数量，$\lambda$ 是每个原子核单位时间内的衰变概率。

相比之下，偏微分方程（PDE）包含偏导数。因此，PDE 是一种因变量依赖于两个或多个自变量的微分方程[49]。菲克第二扩散定律就是 PDE 的一个例子：

$$\frac{\partial C}{\partial t} = D\frac{\partial^2 C}{\partial x^2}, \quad \text{(8.2)}$$

其中 $C$ 是所研究化学元素的浓度，$D$ 是一个正常数，称为“扩散系数”。

要解一个微分方程，我们需要找到一个关于自变量[即式 (8.1) 中的 $t$]的因变量[即式 (8.1) 中的 $N(t)$]的表达式，使其满足该微分方程。根据定义，微分方程包含导数，因此求解需要进行积分。ODE 的通解是满足所有初始条件的解。它是函数与一个或多个常数的组合。ODE 的特解是通过给任意常数赋予特定值而从通解中得到的解。ODE 和 PDE 都可以使用解析方法和数值方法求解。尽管本章重点是使用 Python 找到微分方程的数值解，但你应该记住，只要可能，就应该探索解析解[42]。

### 8.2 常微分方程

如上所述，ODE 仅包含常微分导数。ODE 的阶数是方程中出现的最高阶导数的阶数。一个 n 阶 ODE 的显式形式可以写为[39]

$$\frac{d^ny}{dx^n} = y^{(n)} = f(x, y, y', y'', \dots, y^{(n-1)}), \qquad (8.3)$$

其中 $f$ 是一个已知函数。

如果未知函数在方程中线性出现，则 ODE 是线性的，否则它是非线性的[39, 42, 49, 60]。

**一阶 ODE 的方向场**

方向场提供了一阶 ODE 解的概览，而无需实际求解方程。回顾一下，一阶 ODE 是那些可以写成以下形式的方程[39]

$$y' = f(x, y). \qquad (8.4)$$

方向场是一系列通过不同（通常是网格状）点的短线段，这些线段的斜率在给定点处满足所研究的微分方程。

据我所知，Python 没有直接绘制简单方向场的方法。然而，我们可以轻松开发一个函数来实现这个目的（代码清单 8.1）。图 8.1 展示了将代码清单 8.1 应用于以下 ODE 的结果

$$y' = \frac{x^2}{1 - x^2 - y^2}. \qquad (8.5)$$



```python
import numpy as np
from matplotlib import pyplot as plt

# 方向场
def direction_field(x_min, x_max, y_min, y_max, n_step, length, fun, ax):
    # 这是为了避免 RuntimeWarning: divide by zero
    np.seterr(divide='ignore', invalid='ignore')
    x = np.linspace(x_min, x_max, n_step)
    y = np.linspace(y_min, y_max, n_step)
    X, Y = np.meshgrid(x, y)
    slope = fun(X, Y)
    slope = np.where(slope == np.inf, 10**3, slope)
    slope = np.where(slope == -np.inf, -10**3, slope)
    delta = length * np.cos(np.arctan(slope))
    X1 = X - delta
    X2 = X + delta
    Y1 = slope * (X1 - X) + Y
    Y2 = slope * (X2 - X) + Y
    ax.plot([X1.ravel(), X2.ravel()], [Y1.ravel(), Y2.ravel()], 'k-', linewidth=1)

## 微分方程
def my_ode(x, y):
    dy_dx = x**2 / (1 - x**2 - y**2)
    return dy_dx

# 创建图表
fig, ax1 = plt.subplots()
direction_field(x_min=-2, x_max=2, y_min=-2, y_max=2, n_step=30, length=0.05, fun=my_ode, ax=ax1)
ax1.set_xlabel('x')
ax1.set_ylabel('y')
ax1.axis('square')
ax1.set_title(r"$ y' = \frac{x^2}{(1 - x^2 - y^2)} $")
```

### 清单 8.1 定义创建方向场的函数

此时，你应该已经理解代码清单 8.1 中大部分指令的含义了。例外之处是第 8 行和第 12 行的语句。第 8 行的命令仅仅是为了避免在第 13 行函数求值过程中，因除以零而显示警告。当你除以零时，返回的值可能是 inf、−inf 或 NaN（即非数字）。在前两种情况下，斜率在第 14 行和第 15 行被“调整”为一个“很大”的数字（即分别为 1000 和 −1000），以便在方向场中绘制垂直线段。在 NaN 的情况下，网格的相应节点上不会绘制任何内容。

在第 12 行，命令 `np.meshgrid(x,y)` 从两个坐标向量返回两个坐标矩阵。更具体地说，它创建了两个矩形数组：一个用于 $x$ 值，一个用于 $y$ 值。将生成的矩阵组合起来，我们得到一个矩形坐标网格。在处理空间数据时，这种方法特别有用。

matplotlib 的 `quiver()` 方法提供了一种研究一阶常微分方程行为的替代方法。具体来说，它使用公式

图 8.1 代码清单 8.1 的结果

![](img/b73c199e01551d756634b3f21e677f87_124_0.png)

$$ \frac{dx}{dt} = B(x, y), $$
$$ \frac{dy}{dt} = A(x, y). $$

(8.6)

公式 (8.6) 的优点在于，`quiver()` 函数可以直接用于显示 [x, y] 空间中的速度向量。类似地，`streamplot()` 函数将常微分方程的解可视化为流线。例如，代码清单 8.2 实现了以下速度场的方向场和流线

$$ \frac{dx}{dt} = x + 2y, \quad \frac{dy}{dt} = -2x. $$

(8.7)

图 8.2 分别在左图和右图中显示了 `quiver()` 和 `streamplot()` 函数的结果。

`quiver()` 和 `streamplot()` 函数也可用于研究标准形式为 y' = f(x, y) 的一阶常微分方程。这是因为 A(x, y) 和 B(x, y) 可以通过变换得到

$$ \frac{dy}{dx} = \frac{A(x, y)}{B(x, y)}. $$

(8.8)

![](img/b73c199e01551d756634b3f21e677f87_125_0.png)

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-3, 3, 10)
y = x
X, Y = np.meshgrid(x, y)

dx_dt = X + 2*Y
dy_dt = - 2*X

fig = plt.figure()
ax1 = fig.add_subplot(1, 2, 1)
ax1.quiver(X, Y, dx_dt, dy_dt)
ax1.set_title('使用 quiver()')
ax1.set_xlabel('x')
ax1.set_ylabel('y')
ax1.axis('square')

ax2 = fig.add_subplot(1, 2, 2)
ax2.streamplot(X, Y, dx_dt, dy_dt)
ax2.set_title('使用 streamplot()')
ax2.set_xlabel('x')
ax2.set_ylabel('y')
ax2.axis('square')

fig.tight_layout()
```

**清单 8.2** 将 `quiver()` 和 `streamplot()` 方法用于一阶常微分方程

因此，如果我们假设 $A(x, y) = f(x, y)$ 且 $B(x, y) = 1$，那么公式 (8.8) 就简化为 $y' = f(x, y)$ 的形式。例如，代码清单 8.3（图 8.3）展示了将 `quiver()` 和 `streamplot()` 函数应用于以下方程

$$\frac{dy}{dx} = -y - 2x^2. \qquad (8.9)$$

## 8.3 一阶常微分方程的数值解

描述放射性衰变的方程 (8.1) 具有如下形式的解析解

$N(t) = N_0e^{-\lambda t} = N_0e^{-\frac{t}{\tau}}$

其中 $N(t)$、$N_0$、$\lambda$ 和 $\tau$ 分别是时间 $t$ 时的数量 $N$、时间 $t = 0$ 时的数量 $N$、指数衰变常数和平均寿命。放射性衰变是一个合适的例子，可以用来说明一些用于求解常微分方程和偏微分方程的数值技术。

### 欧拉法

欧拉法是一种通过在参数 $t$ 上取小的有限步长 $\Delta t$，并用函数 $N(t)$ 泰勒展开的前两项来近似该函数，从而对微分方程进行数值求解的有限差分近似方法：

$$\frac{dN}{dt} \approx \frac{N(t + \Delta t) - N(t)}{\Delta t}. \quad (8.11)$$

这种方法得到

$$N(t + \Delta t) \approx \frac{dN}{dt} \Delta t + N(t) = -\lambda N(t) \Delta t + N(t) = N(t)(1 - \lambda \Delta t). \quad (8.12)$$

假设衰变常数 $\lambda = 1.54 \times 10^{-1}$ 每十亿年（即每年 $1.54 \times 10^{-10}$），如 $^{238}\text{U}$ 到 $^{206}\text{Pb}$ 的铀系列的情况，我们可以编写一个 Python 脚本来求解方程 (8.1)（代码清单 8.4），并将解析解与数值解进行比较（图 8.4）。欧拉法与预期值的偏差（即误差）是 $\Delta t$ 的函数。

此外，欧拉法受到一个内在问题的影响，可能导致误差的逐渐放大，因为它仅在所研究区间的开始处（即 $\Delta t$）求导数值。如果步长开始处的导数系统性地不正确，无论是过高还是过低，那么数值解将遭受同样的系统误差（图 8.4）。

![](img/b73c199e01551d756634b3f21e677f87_127_0.png)

**图 8.4** 代码清单 8.4 的结果

请注意，在此特定情况下，我们使用了相当大的 Δt 值，以突出欧拉法的局限性。减小 Δt 可以显著提高精度。然而，对于一般情况，提高精度需要在所研究区间内多于一个点处估计导数。

```python
import matplotlib.pyplot as plt
import numpy as np

### 欧拉法
def euler_method(n0, decay_const, t_final, n_t_steps):
    iterations = n_t_steps
    delta_t = t_final / n_t_steps
    t1 = np.linspace(0, iterations * delta_t, iterations)
    n1 = np.zeros(t1.shape, float)
    n1[0] = n0
    for i in range(0, len(t1) - 1):
        n1[i + 1] = n1[i] * (1 - decay_const * delta_t)
    n1r = n1 / n0
    return n1, n1r, t1

ne, ner, te = euler_method(n0=10000, decay_const=1.54e-1, t_final=20, n_t_steps=10)

# 解析解 ...在与欧拉法相同的点上
def analytical_solution(n0, decay_const, t_final, n_t_steps):
    intermediate_points = n_t_steps
    delta_t = t_final / n_t_steps
    t2 = np.linspace(0, intermediate_points * delta_t, intermediate_points)
    n2 = n0 * np.exp(-decay_const * t2)
    n2r = n2 / n0
    return n2, n2r, t2

na, nar, ta = analytical_solution(n0=10000, decay_const=1.54e-1, t_final=20, n_t_steps=10)

euler_rel_error = 100 * (ne - na) / na

fig = plt.figure()
ax1 = fig.add_subplot(1, 2, 1)
ax1.plot(te, ner, linestyle="-", linewidth=2, label='欧拉法')
ax1.plot(ta, nar, linestyle="--", linewidth=2, label='解析解')
ax1.set_ylabel('$^{238}$U 原子的相对数量')
ax1.set_xlabel('时间（十亿年）')
ax1.legend()

ax2 = fig.add_subplot(1, 2, 2)
ax2.plot(te, euler_rel_error, linestyle="-", linewidth=2, label='与预期值的偏差')
ax2.set_ylabel('相对误差，以 % 表示')
ax2.set_xlabel('时间（十亿年）')
ax2.legend()
```

**清单 8.4** 在 Python 中实现欧拉法

### scipy.integrate.ode 类

`scipy.integrate.ode` 类是一个用于常微分方程数值解的通用接口类。可用的积分器包括



## 8.3 一阶常微分方程的数值解

1.  一个实值变系数ODE求解器（即 *vode*）；
2.  一个采用固定领先系数实现的复值变系数ODE求解器（即 *zvode*）；
3.  一个采用固定领先系数实现的实值变系数ODE求解器（即 *lsoda*）；
4.  一个(4)5阶显式龙格-库塔方法（即 *dopri5*）；
5.  一个8(5, 3)阶显式龙格-库塔方法（即 *dopri853*）。

关于这些方法的详细描述，请参考更专业的书籍 [41, 48, 50]。

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy.integrate import ode

# using scipy.integrate.ode
def ode_sol(n0, decay_const, t_final, n_t_steps):
    intermediate_points = n_t_steps
    t3 = np.linspace(0, t_final, intermediate_points)
    n3 = np.zeros(t3.shape, float)
    def f(t, y, decay_const):
        return - decay_const * y
    solver = ode(f).set_integrator('dopri5') # runge-kutta of order (4)5
    y0 = n0
    t0 = 0
    solver.set_initial_value(y0, t0)
    solver.set_f_params(decay_const)
    k=1
    n3[0] = n0
    while solver.successful() and solver.t < t_final:
        n3[k] = solver.integrate(t3[k])[0]
        k += 1  # k = k + 1
    n3r = n3 / n0
    return n3, n3r, t3

# Analytical solution
na, nar, ta = analytical_solution(n0=10000, decay_const=1.54e-1, t_final=20, n_t_steps=10)
# Euler method
ne, ner, te = euler_method(n0=10000, decay_const=1.54e-1, t_final=20, n_t_steps=10)
euler_rel_error = 100*(ne-na)/na
# runge-kutta of order (4)5
n_ode, n_oder, tode = ode_sol(n0=10000, decay_const=1.54e-1, t_final=20, n_t_steps=10)
ode_rel_error = 100*(n_ode - na) / na

# Make the plot
fig = plt.figure(figsize=(8,5))
ax1 = fig.add_subplot(1, 2, 1)
ax1.plot(ta, nar, linestyle="-", linewidth=2, label='Analytical Solution', c='#ff464a')
ax1.plot(te, ner, linestyle="--", linewidth=2, label='Euler method', c='#4881e9')
ax1.plot(tode, n_oder, linestyle="--", linewidth=2, label='Runge-Kutta of order (4)5', c='#342a77')
ax1.set_ylabel('Relative Number of $^{238}$U atoms')
ax1.set_xlabel('Time in bilion years')
ax1.legend()

ax2 = fig.add_subplot(1, 2, 2)
ax2.plot(te, euler_rel_error, linestyle="-", linewidth=2, c='#4881e9', label='Euler method')
ax2.plot(tode, ode_rel_error, linestyle="-", linewidth=2, c='#342a77', label='Runge-Kutta of order (4)5')
ax2.set_ylabel('Relative Error, in %')
ax2.set_xlabel('Time in billion years')
ax2.legend()

fig.tight_layout()
```

图 8.5 代码清单 8.5 的结果

**清单 8.5** 欧拉方法与(4)5阶龙格-库塔方法对比

现在我将展示如何将 `scipy.integrate.ode` 类应用于放射性衰变的实际案例。代码清单 8.5（图 8.5）涉及将 (4)5 阶显式龙格-库塔方法应用于所研究的方程，并将结果与欧拉方法的结果进行比较。

## 8.4 菲克扩散定律——一个广泛应用的偏微分方程

正如最初报道的 [47]，通过单位面积扩散的物质的转移速率与垂直于该面积的浓度梯度成正比：

$$F = -D \frac{\partial C}{\partial x}, \quad (8.13)$$

其中 $F$ 是单位面积的转移速率，$C$ 是扩散物质的浓度，$x$ 是垂直于该面积的空间坐标，$D$ 是扩散系数。在某些情况下，例如稀溶液中的扩散，$D$ 可以合理地视为常数，而在其他情况下，例如高聚合物中的扩散，它强烈依赖于浓度 [45]。方程 (8.13) 通常被称为菲克第一定律或扩散第一定律 [45]。$C$, $F$, $x$, 和 $D$ 的单位分别为浓度（例如，mol · m⁻³）、单位时间的浓度变化（例如，mol · m⁻³ · s⁻¹）、长度（例如，m）以及长度的平方除以时间（例如，m² · s⁻¹）[55]。在一维且 $D$ 为常数的特征过程中，方程 (8.13) 可以写成一维菲克第二定律或扩散第二定律 [45]：

> $$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$  (8.14)

对于常数 $D$ 和特定几何形状，方程 (8.2) 可以解析求解 [45]。在所有其他情况下，问题需要数值解。

### 解析解

如果扩散系数是常数，对于各种初始条件和边界条件，都可以得到扩散方程的解析解 [45]。例如，对于最初局限于有限区域内的扩散物质，

> $$C = C_0, \quad x < 0, \quad C = 0, \quad x \geq 0, \quad t = 0,$$  (8.15)

其解可以写成形式 [45]

> $$C(x, t) = \frac{1}{2} C_0 \text{erfc} \left( \frac{x}{2\sqrt{Dt}} \right),$$  (8.16)

其中 `erfc()` 是互补误差函数，定义为 $1 - \text{erf}()$：

> $$\text{erfc}(x) = 1 - \text{erf}(x) = \frac{2}{\sqrt{\pi}} \int_x^{\infty} e^{-t^2} dt.$$  (8.17)

关于误差函数的更多细节在第 9.2 节中给出。代码清单 8.6（图 8.6）在 Python 中实现了方程 (8.16)。

```python
import numpy as np
from scipy import special
import matplotlib.pyplot as plt

def plane_diff_1d(t, D, x0=0, xmin=-1, xmax=1, c_left=1, c_right=0,
                  num_points=200):
    
    n = num_points
    x = np.linspace(xmin, xmax, n)
    delta_c = c_left - c_right
    
    c0 = np.piecewise(x, [x < x0, x >= x0], [c_left, c_right])
    c = 0.5 * delta_c * (special.erfc((x - x0)/(2 * np.sqrt(D * t))))
    
    return x, c, c0

D = 0.01 # Diffusion coefficient

fig, ax = plt.subplots()

for t in range(1, 14, 3):
    x, c, c0 = plane_diff_1d(t=t, D=D)
    if t==1:
        leg = "t = " + str(t)
        plt.plot(x, c0, label="t = 0")
    leg = "t = " + str(t)
    ax.plot(x, c, label=leg)

ax.grid()
ax.set_xlabel('x')
ax.set_ylabel('C')
ax.legend()
```

图 8.6 代码清单 8.6 的结果

**清单 8.6** 平面扩散的解析解

### 常数 *D* 的数值解

离散化方程 (8.2) 最简单的方法是使用有限差分法 [51]：

$$\frac{C_j^{n+1} - C_j^n}{\Delta t} = D \left[ \frac{C_{j+1}^n - 2C_j^n + C_{j-1}^n}{(\Delta x)^2} \right]$$

其中 *n* 和 *j* 分别代表时间和空间域。这种称为“时间前向-空间中心”(FTCS) 的格式，分别使用欧拉方法和中心差分格式来近似时间和空间导数。关于求解偏微分方程数值格式背后的理论更多细节，请参考更专业的书籍 [51, 52, 54]。

在 Python 中，方程 (8.18) 可以通过代码清单 8.7 轻松实现。方程 (8.18) 给出的有限差分格式在以下条件下是稳定的

$$\frac{2D\Delta t}{(\Delta x^2)} \le 1.$$ (8.19)

图 8.7 比较了解析解和数值解。
FTCS 格式（即代码清单 8.7 的第 1-16 行）的实现可以通过更充分地利用 numpy 来改进 [51]。特别是，第 4-6 行的循环可以被一行使用向量符号的代码替换（代码清单 8.8 的第 4 行 [51]）。

```python
def ftcs(u, D, h, dt):

    d2u_dx2 = np.zeros(u.shape, float)
    for i in range(1,len(u)-1):
        # Central difference scheme in space
        d2u_dx2[i] = (u[i+1] - 2*u[i] + u[i-1]) / h**2

    # Neuman boundary conditions at i=0 and i=len(u)-1
    i=0
    d2u_dx2[i] = (u[i+1] - 2 * u[i] + u[i]) / h**2
    i=len(u)-1
    d2u_dx2[i] = (u[i] - 2 * u[i] + u[i-1]) / h**2

    # Euler method for the time domain
    u1 = u + dt * D * d2u_dx2
    return u1

dt = 0.001  #step size of time
tf = 3

def compute_d_const(u, D, h, dt, tf):

    nsteps = tf/dt
    u1 = u
    for i in range(int(nsteps)):
        u1 =  ftcs(u1, D, h, dt)
    return u1

x, c, c0 = plane_diff_1d(t=tf, D=D)

h = x[1] - x[0] #step size of the 1D space
u = c0 # intial conditions
c1 = compute_d_const(u, D, h, dt, tf)

fig, ax = plt.subplots()
ax.plot(x,c0, label='initial conditions')
ax.plot(x,c,'y', label='analytical solution')
ax.plot(x,c1,'r--', label='numerical solution')
ax.set_xlabel('x')
ax.set_ylabel('C')
ax.legend()
```

**清单 8.7** 有限差分法求解平面扩散



## 8 微分方程

### 8.4 菲克扩散定律——一个应用广泛的偏微分方程

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# Model parameters
T = 1200.0 # Temperature in Celsius
dx = 4.12 # average distance in micron among the analyses
dt = 0.9 * 1e4
RT = 8.3144 * (T + 273.15)
R = dt / dx ** 2

# Initial Conditions
my_dataset = pd.read_excel('Moore_Phd.xlsx')
my_distance = my_dataset.Distance.values
Mg_C = my_dataset.MgO.values
An = my_dataset.An_mol_percent.values
An = An / 100
An_unsmoothed = An
An_smoothed = np.full(len(An),0.)

# Smoothing the An profile to avoid numerical artifacts
D_smoot = np.full(len(An),0.0005)
for i in range(2):
    An_smoothed[1:-1] = An_unsmoothed[1:-1] + R * D_smoot[1:-1] * (An_unsmoothed[2:] - 2 * An_unsmoothed[1:-1] + An_unsmoothed[:-2])
    An_smoothed[0] = An[0]
    An_smoothed[len(An)-1] = An[len(An)-1]
    an_unsmoothed = An_smoothed

D_Mg = 2.92 * 10**(-4.1 * An_smoothed - 3.1)*np.exp(-266 * 1e3/RT) *1e12  # Eq. 8 in Costa et al., 2003

fig, ax = plt.subplots(figsize=(7,5))

# Initial and Equilibrium Profiles
A = - 21882
B = - 26352
K = np.exp((A*An_smoothed+B)/RT) # Eq. 8 in Moore et al., 2014
c_eq = 8.4 * K
c_init = 7.8 * K
ax.plot(my_distance, c_eq, linewidth=2, color='#ff464a', label = 'Equilibrium Profile')
ax.plot(my_distance, c_init,linewidth=2,  color='#342a77', label='Initial Profile')

# The numerical solution start here
colors = ['#4881e9','#e99648','#e9486e']
t_final_weeks = np.array([4,10,21])

for t_w, color in zip(t_final_weeks,colors):

    C_Mg_new = np.full(len(c_eq),0.)
    d2An = np.full(len(c_eq),0.)
    d2C_Mg = np.full(len(c_eq),0.)
    dD_Mg = np.full(len(c_eq),0.)
    dC_Mg = np.full(len(c_eq),0.)
    dAn = np.full(len(c_eq),0.)

    C_Mg = c_init
    t_final = int(604800 * t_w/dt)
    for i in range(t_final):
        # boundary conditions: Rims are at equilibrium with melt
        C_Mg_new[0] = c_eq[0]
        C_Mg_new[len(c_eq)-1] = c_eq[len(c_eq)-1]

        # Finite difference sol. of Eq. 7 in Costa et al., 2003
        d2An[1:-1] = (An_smoothed[2:] - 2 * An_smoothed[1:-1] + An_smoothed[:-2])
        d2C_Mg[1:-1] = C_Mg[2:] - 2 * C_Mg[1:-1] + C_Mg[:-2]
        dD_Mg[1:-1] = (D_Mg[2:]-D_Mg[:-2])/2
        dC_Mg[1:-1] = (C_Mg[2:]-C_Mg[:-2])/2
        dAn[1:-1] = (An_smoothed[2:]-An_smoothed[:-2])/2

        C_Mg_new[1:-1] = C_Mg[1:-1] + R * ( (D_Mg[1:-1] * d2C_Mg
        [1:-1] + dD_Mg[1:-1] * dC_Mg[1:-1]) - (A/RT) * (D_Mg[1:-1] *
        dC_Mg[1:-1] * dAn[1:-1] + C_Mg[1:-1] * dD_Mg[1:-1] * dAn
        [1:-1] + D_Mg[1:-1] * C_Mg[1:-1] * d2An[1:-1]) )
        C_Mg = C_Mg_new
    ax.plot(my_distance, C_Mg_new, linestyle='--', linewidth=1,
        label= str(t_w) + ' weeks at 1200 Celsius deg.')

ax.scatter(my_distance, Mg_C, marker='o', c='#c7ddf4', edgecolors=
    'k', s=50, label='Analytical Determinations', zorder=100, alpha
    =0.7)
ax.set_ylim(0.19,0.27)

time_sec = t_final * dt
time_weeks = time_sec / 604800
ax.legend(title=r'$\bf{(4202\_1-Pl1)}$ (Moore et al., 2014)', ncol=2,
    loc='lower center')
ax.set_xlabel(r'Distance [$\mu m$]')
ax.set_ylabel('MgO [wt %]')
fig.tight_layout()
```

**代码清单 8.9** 公式 (8.22) 的 Python 实现。数据来源于 [53]

![图 8.8 代码清单 8.9 的运行结果](img/b73c199e01551d756634b3f21e677f87_138_0.png)

**图 8.8** 代码清单 8.9 的运行结果

# 第四部分
## 概率密度函数与误差分析

# 第 9 章
## 概率密度函数及其在地质学中的应用

### 9.1 概率分布与密度函数

Everitt [65] 将离散随机变量的概率分布定义为一个数学公式，该公式给出了变量取任何给定值的概率。对于连续随机变量，该函数返回结果的可能性，并在 $(x, y)$ 平面上由一条曲线进行图形化描述。对于特定区间 $[x_1, x_2]$，曲线下的面积（即定积分）提供了所研究变量落在 $[x_1, x_2]$ 区间内的概率 [65]。“概率密度”一词也指代概率分布 [65]。

定义：概率密度函数 (PDF) 是与连续随机变量相关联的一个函数，其在样本空间（即随机变量可能取值的集合）中任何一点的值，都是该特定值发生可能性的估计。所有概率密度函数都具有以下共同的性质与指数 [68]：
- 当 $\int_{-\infty}^{\infty} \text{PDF}(x)dx = 1$ 时，该 PDF 是归一化的；
- $x$ 介于 $x_1 \leqslant x_2$ 之间的概率为 $P(x) = \int_{x_1}^{x_2} \text{PDF}(x)dx$；
- 均值 $\mu$ 为 $\int_{-\infty}^{\infty} x\text{PDF}(x)dx$；
- 中位数 $M_e$ 由 $\int_{-\infty}^{M_e} \text{PDF}(x)dx = \frac{1}{2}$ 给出；
- 方差 $\sigma^2$ 为 $\int_{-\infty}^{\infty} (x - \mu)^2\text{PDF}(x)dx$；
- 偏度 $\mu_3$ 为 $\int_{-\infty}^{\infty} (x - \mu)^3\text{PDF}(x)dx$。

第二点告诉我们，对于一个描述地质过程且具有已知 PDF 的变量 $x$，通过求解其在区间 $[x_1, x_2]$ 上的定积分，我们可以定义该过程发生在 $x_1$ 与 $x_2$ 之间的概率。本章稍后将给出一个具体示例。遗憾的是，概率密度函数很少是先验已知的。



在特定条件下，我们的测量结果可能遵循已知的概率密度函数。例如，中心极限定理的不同表述告诉我们，在何种情况下样本均值的估计会收敛于正态分布（见第9.6节）。

## 9.2 正态分布

正态概率密度函数

正态分布是一种钟形概率密度函数，自然地出现在许多情境中。例如，它常用于校准分析设备、误差传播（见第10章），以及广义上讲，用于解释野外地质调查得到的数据集（例如，作为中心极限定理的结果；见第9.6节）。正态概率密度函数（$\text{PDF}_N$）定义如下：

$$\text{PDF}_N(x, \mu, \sigma) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}},$$

其中 $\mu$ 和 $\sigma$ 分别是均值和标准差。以下列表给出了正态分布的主要特征：

-   正态分布呈钟形，拐点位于 $\mu \pm \sigma$ 处。
-   均值、众数和中位数均相同。
-   曲线关于其中心（即均值 $\mu$ 附近）对称。
-   所有正态曲线对所有 $x$ 值均为非负。
-   正好一半的值位于中心左侧，另一半位于右侧。
-   当 $x$ 趋于正无穷或负无穷时，$\text{PDF}_N(x, \mu, \sigma)$ 的极限为零。
-   任何正态曲线的高度在 $x = \mu$ 处达到最大值。
-   曲线下的总面积等于1。
-   任何正态曲线的形状取决于其均值 $\mu$ 和标准差 $\sigma$（参见代码清单9.1和图9.1）。
-   标准正态PDF的标准差为1，均值为0。

SciPy库通过函数 `scipy.stats.norm.pdf()` 提供正态（或高斯）分布的PDF，但我们也能够使用 `def` 语句定义它（即定义我们自己的函数；参见代码清单9.1和图9.1）。

```python
from scipy.stats import norm
import matplotlib.pyplot as plt
import numpy as np

# 我将定义我的正态概率密度函数...
def normal_pdf(x, mean, std):
    return 1/(np.sqrt(2*np.pi*std**2))*np.exp(-0.5*((x - mean)
    **2)/(std**2))

x = np.arange(-12, 12, .001)

pdf1 = normal_pdf(x, mean=0, std=2)

#scipy.stats中的内置正态分布PDF
pdf2 = norm.pdf(x, loc=0, scale=2)

fig = plt.figure(figsize=(7,9))
ax1 = fig.add_subplot(3, 1, 1)
ax1.plot(x,pdf1, color='#84b4e8', linestyle="-", linewidth=6,
    label="我的正态分布PDF")
ax1.plot(x,pdf2, color='#ff464a', linestyle="--", label="scipy.stats中的norm.pdf()")
ax1.set_xlabel("x")
ax1.set_ylabel("PDF(x)")
ax1.legend(title = r"$\mu$=0和$\sigma$=2的正态分布PDF")

ax2 = fig.add_subplot(3, 1, 2)
for i in [1, 2, 3]:
    y = normal_pdf(x,0,i)
    ax2.plot(x, y, label=r"$\mu$ = 0, $\sigma$ = " + str(i))
ax2.set_xlabel("x")
ax2.set_ylabel("PDF(x)")
ax2.legend()

ax3 = fig.add_subplot(3, 1, 3)
for i in [-3, 0, 3]:
    y = normal_pdf(x, i, 1)
    ax3.plot(x, y, label=r"$\mu$ = " + str(i) + ", $\sigma$ = 1")
ax3.set_xlabel("x")
ax3.set_ylabel("PDF(x)")
ax3.legend()

fig.tight_layout()
```

**代码清单 9.1** 正态分布PDF

要获得服从正态分布的实体 $x$ 在 $x_1$ 和 $x_2$ 之间出现的概率，我们必须求解定积分

$$P(x_1 \le x \le x_2) = \int_{x_1}^{x_2} \mathrm{PDF}_{\mathrm{N}}(x, \mu, \sigma)dx = \frac{1}{\sqrt{2\pi\sigma^2}} \int_{x_1}^{x_2} e^{-\frac{(x-\mu)^2}{2\sigma^2}} dx.$$

![img/b73c199e01551d756634b3f21e677f87_143_0.png](img/b73c199e01551d756634b3f21e677f87_143_0.png)

图 9.1 代码清单9.1的结果

公式9.2没有解析解，但鉴于其重要性，数学家们开发了一个特定的函数来求解它：误差函数。
误差函数 $\text{erf}(x)$ 定义为

$$\text{erf}(x) = \frac{2}{\sqrt{\pi}} \int_0^x e^{-t^2} dt.$$ (9.3)

因此，公式（9.2）中定积分（即区间 $[x_1, x_2]$ 上、其中 $x_1 \leq x_2$ 的正态PDF）的解具有以下形式

$$P(x_1 \leq x \leq x_2) = \frac{1}{\sqrt{2\pi\sigma^2}} \left[ \text{erf}\left( \frac{x_2 - \mu}{\sqrt{2\pi\sigma^2}} \right) - \text{erf}\left( \frac{x_1 - \mu}{\sqrt{2\pi\sigma^2}} \right) \right].$$ (9.4)

此外，公式（9.2）也可以使用第7章中给出的数值技术进行求解。代码清单9.2展示了使用公式（9.4）以及scipy.integrate中可用的数值方法`trapz()` [公式（7.14）] 和 `simps()` [公式（7.15）] 来求解公式（9.2）的结果。

```python
from scipy.stats import norm
import numpy as np
from scipy import special
from scipy import integrate

def integrate_normal(x1, x2, mu, sigma):
    sup = 0.5*((special.erf((x2-mu)/(sigma*np.sqrt(2))))-(
        special.erf((x1-mu)/(sigma*np.sqrt(2)))))
    return sup

my_mu = 0
my_sigma = 1

my_x1 = 0
my_x2 = my_sigma

# 期望值等于0.3413...
my_sup = integrate_normal(x1= my_x1, x2= my_x2, mu = my_mu, sigma = my_sigma)

x = np.arange(my_x1, my_x2, 0.0001)
y = norm.pdf(x, loc=my_mu, scale= my_sigma) # normal_pdf(x, mean = my_mu, std = my_sigma)

sup_trapz = integrate.trapz(y,x)
sup_simps = integrate.simps(y,x)

print("使用误差函数求解: {:.9f}".format(my_sup))
print("使用梯形法则 trapz: {:.10f}".format(sup_trapz))
print("使用复合辛普森法则 simps: {:.10f}".format(sup_simps))

'''
输出：
使用误差函数求解: 0.341344746
使用梯形法则 trapz: 0.3413205476
使用复合辛普森法则 simps: 0.3413205478
'''
```

**代码清单 9.2** 使用公式（9.4）和数值方法求解公式（9.2）

## 生成正态样本分布

函数 `numpy.random.normal(loc=0.0, scale=1.0, size=None)` 从正态分布中生成随机样本（代码清单9.3）。生成具有特定分布的随机样本有许多应用。本章利用它来演示各种分布的性质。随机样本也可用于地球科学中的建模。例如，随机采样是蒙特卡洛方法（见第10.4节）中误差传播的基础。

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt

mu = 0 # 均值
sigma = 1 # 标准差
normal_sample = np.random.normal(mu, sigma, 15000)

# 绘制样本分布的直方图
fig, ax = plt.subplots()
ax.hist(normal_sample, bins='auto', density=True, color='#c7ddf4', edgecolor='#000000', label='具有正态分布的随机样本')

# 概率密度函数
x = np.arange(-5,5, 0.01)
normal_pdf = norm.pdf(x, loc= mu, scale = sigma)
ax.plot(x, normal_pdf, color='#ff464a', linewidth=1.5, linestyle='--', label=r'$\mu=0$ 和 $\sigma=1$ 的正态分布PDF')
ax.legend(title='正态分布')
ax.set_xlabel('x')
ax.set_ylabel('概率密度')
ax.set_xlim(-5,5)
ax.set_ylim(0,0.6)

# 描述性统计
arithmetic_mean = normal_sample.mean()
standard_deviation = normal_sample.std()

print('样本均值等于 {:.4f}'.format(arithmetic_mean))
print('样本标准差等于 {:.4f}'.format(standard_deviation))

'''
输出：（您的结果可能会略有不同，因为分布具有伪随机性）
样本均值等于 -0.0014
样本标准差等于 1.0014
'''
```

**代码清单 9.3** 生成一个具有正态分布（$\mu = 0$ 且 $\sigma = 1$）的随机样本，以及一个与该随机样本具有相同 $\mu$ 和 $\sigma$ 的正态分布PDF。

请注意，蒙特卡洛模拟构成了许多地质研究的基础，这些研究涉及矿物勘探填图[83]、边坡稳定性[80]和地下水水文学[63]领域的不确定性估计。
代码清单9.3展示了如何生成一个由15000个元素组成的、以 $\mu = 0$ 和 $\sigma = 1$ 为特征的随机样本。同时，代码清单9.3生成了一个与该随机样本具有相同 $\mu$ 和 $\sigma$ 的正态分布PDF（图9.2）。

## 9.3 对数正态分布

对数正态（或对数正态）分布是一种连续概率分布，其随机变量的对数服从正态分布。对数正态分布常被引用为地质学中的基本规律[62]。尽管存在其局限性，它至今仍被地质学家广泛使用[73]。对数正态分布的PDF由下式给出



## 9.3 对数正态分布

![](img/b73c199e01551d756634b3f21e677f87_146_0.png)

**图 9.2** 代码清单 9.3 的运行结果

$$\log\text{PDF}_\mathrm{N}(x, \mu_n, \sigma_n) = \frac{1}{x} \frac{1}{\sqrt{2\pi\sigma_n^2}} \exp\left\{ - \frac{[\log(x) - \mu_n]^2}{2\sigma_n^2} \right\}, \tag{9.5}$$

其中 $\mu_n$ 和 $\sigma_n$ 是正态分布的均值和标准差，它们是通过对随机变量取自然对数计算得到的。

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy.stats import norm, lognorm

colors = ['#342a77', '#ff464a', '#4881e9']
normal_mu = [0, 0.5, 1]
normal_sigma = [0.5, 0.4, 0.3]
x = np.arange(0.001, 7, .001) # for the log-normal PDF
x1 = np.arange(-2.5, 2.5, .001) # for the normal PDF

fig, (ax1, ax2) = plt.subplots(nrows=2, ncols=1, figsize=(8, 9))

for mu_n, sigma_n, color in zip(normal_mu, normal_sigma, colors):
    lognorm_pdf = lognorm.pdf(x, s=sigma_n, scale=np.exp(mu_n))
    r = lognorm.rvs(s=sigma_n, scale=np.exp(mu_n), size=15000)
    ax1.plot(x, lognorm_pdf, color=color, label=r"$\mu_n$ = " + str(mu_n) + r" - $\sigma_n$ = " + str(sigma_n))
    ax1.hist(r, bins='auto', density=True, color=color, edgecolor='#000000', alpha=0.5)
    logr = np.log(r)
    normal_pdf = norm.pdf(x1, loc=mu_n, scale=sigma_n)
    ax2.plot(x1, normal_pdf, color=color, label=r"$\mu_n$ = " + str(mu_n) + r" - $\sigma_n$ = " + str(sigma_n))
    ax2.hist(logr, bins='auto', density=True, color=color, edgecolor='#000000', alpha=0.5)
    my_mu = logr.mean()
    ax2.axvline(x=my_mu, color=color, linestyle="--", label=r"calculated $\mu_n$ = " + str(round(my_mu, 3)))
    my_sigma = logr.std()
    print("Expected mean: " + str(mu_n) + " - Calculated mean: " + str(round(my_mu, 3)))
    print("Expected std.dev.: " + str(sigma_n) + " - Calculated std.dev.: " + str(round(my_sigma, 3)))

ax1.legend(title="log-normal distributions")
ax1.set_xlabel('x')
ax1.set_ylabel('Probability Density')
ax2.legend(title="normal distributions")
ax2.set_xlabel('ln(x)')
ax2.set_ylabel('Probability Density')

fig.tight_layout()
```

代码清单 9.4 使用对数正态分布生成随机样本

请注意，我分别使用 `log` 和 `log10` 表示自然对数和以 10 为底的对数。这与我们在 Python 中看到的符号相同。我们可以使用 *scipy.stats.lognorm()* 方法来生成对数正态分布。除其他参数外，它接受 *s* 作为形状参数。此外，*scale* 和 *loc* 允许你对分布进行平移和缩放。¹ 要生成式 (9.5) 定义的对数正态分布，必须将 *s* 和 *scale* 分别设置为 $\sigma_n$ 和 $e^{\mu_n}$（参见代码清单 9.4 和图 9.3）。

## 9.4 地质应用中其他有用的概率密度函数

*scipy.stats* 模块允许管理多种在地质应用中有用的概率分布。例如，包括泊松分布、帕累托分布和学生 t 分布，这些分布应用于地球化学测定 [82]、金属勘探 [61] 和地球物理调查 [81] 等领域。表 9.1 列出了 *scipy.stats* 模块中的一些概率分布。

## 9.5 密度估计

密度估计包括根据观测数据重建概率密度函数 [66, 77]。我将描述实现此目标的两种主要方法：第一种方法是参数化的，包括使用已知的概率密度函数来拟合观测数据 [66, 77]。例如，要使用正态概率密度函数拟合钟形分布，我们首先估计其均值 $\mu$ 和标准差 $\sigma$。然后，使用得到的 $\mu$ 和 $\sigma$ 来重建一个正态概率密度函数并拟合观测分布。代码清单 9.3 和 9.4 中描述的拟合过程都是参数化密度估计的例子。

¹ https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.lognorm.html.

![](img/b73c199e01551d756634b3f21e677f87_148_0.png)

尽管参数化方法因其简单性而引人入胜，但它并非总是最佳选择 [66, 77]。例如，流行的概率密度函数大多是单峰的，但地质学中的许多实际例子涉及多峰分布。此外，在处理实际地质应用时，选择一个特定的已知概率密度函数并不总是直截了当的。因此，所谓的非参数化方法通常是最佳选择 [66, 77]：它直接从数据中估计密度，而不对潜在分布做任何参数假设 [66, 77]。

密度直方图是最简单的非参数化密度估计形式 [66, 77]。我们在本书第 4.2 节中早先遇到过密度直方图。构建密度直方图相当容易：它包括将样本空间划分为称为箱的区间 [66, 77]，然后使用以下公式估计每个箱的密度 [66, 77]

$$\hat{f}(x_i - h/2 \leq x < x_i + h/2) = \frac{k_i}{nh}, \quad (9.6)$$

其中 $x_i$ 是每个箱中心的 $x$ 值（即区间 $[x_i - h/2, x_i + h/2]$），$k_i$ 是区间 $x_i - h/2 \leq x_i < x_i + h/2$ 中的观测数量，$n$ 是箱的数量，$h$ 是箱宽（即 $h = x_i - x_{i+1} = (x_{\text{max}} - x_{\text{min}})/n$）。注意符号 $\hat{f}$ 指的是概率密度函数的经验估计值。

146

9 地质学中的概率密度函数及其应用

表 9.1  scipy.stats 模块中的部分统计函数

| 函数 | 分布 | 函数 | 分布 |
| --- | --- | --- | --- |
| alpha() | Alpha 连续随机变量 | arcsine() | 反正弦连续随机变量 |
| beta() | Beta 连续随机变量 | bradford() | 布拉德福德连续随机变量 |
| cauchy() | 柯西连续随机变量 | chi() | 卡连续随机变量 |
| chi2() | 卡方连续随机变量 | cosine() | 余弦连续随机变量 |
| dgamma() | 双伽马连续随机变量 | dweibull() | 双威布尔连续随机变量 |
| erlang() | 爱尔朗连续随机变量 | expon() | 指数连续随机变量 |
| halfcauchy() | 半柯西连续随机变量 | halfnorm() | 半正态连续随机变量 |
| laplace() | 拉普拉斯连续随机变量 | levy() | 列维连续随机变量 |
| logistic() | 逻辑连续随机变量 | loggamma() | 对数伽马连续随机变量 |
| loglaplace() | 对数拉普拉斯连续随机变量 | loguniform() | 对数均匀连续随机变量 |
| maxwell() | 麦克斯韦连续随机变量 | pareto() | 帕累托连续随机变量 |
| pearson3() | 皮尔逊 III 型连续随机变量 | powerlaw() | 幂律连续随机变量 |
| rayleigh() | 瑞利连续随机变量 | skewnorm() | 偏态正态连续随机变量 |
| t() | 学生 t 连续随机变量 | uniform() | 均匀连续随机变量 |
| bernoulli() | 伯努利离散随机变量 | binom() | 二项离散随机变量 |
| boltzmann() | 玻尔兹曼离散随机变量 | dlaplace() | 拉普拉斯离散随机变量 |
| geom() | 几何离散随机变量 | poisson() | 泊松离散随机变量 |
| gamma() | 伽马连续随机变量 | pareto() | 帕累托连续随机变量 |

```python
from statsmodels.nonparametric.kde import KDEUnivariate
import matplotlib.pyplot as plt
import numpy as np

kernels = ['gau', 'epa', 'uni', 'tri', 'biw', 'triw']
kernels_names = ['Gaussian', 'Epanechnikov', 'Uniform',
                 'Triangular', 'Biweight', 'Triweight']
positions = np.arange(1, 9, 1)

fig, ax = plt.subplots()

for kernel, kernel_name, pos in zip(kernels, kernels_names, positions):

    # kernels
    kde = KDEUnivariate([0])
    kde.fit(kernel=kernel, bw=1, fft=False, gridsize=2**10)
    ax.plot(kde.support, kde.density, label=kernel_name,
            linewidth=1.5, alpha=0.8)

ax.set_xlim(-2, 2)
ax.grid()
ax.legend(title='kernel functions')
```

代码清单 9.5 KDEUnivariate() 中可用的核函数

为了从实验数据估计概率密度函数，一种比密度直方图更高级的方法是核密度估计 (KDE)。KDE 是一种非参数化的方法，用于估计随机变量的概率密度函数。为了理解，让我们考虑一个单变量、独立且同分布的样本 $(x_1, x_2, x_i, \dots, x_n)$（即所有 $x_i$ 具有相同的概率分布），它属于一个具有未知概率密度函数的分布。我们感兴趣的是估计该概率密度函数的形状 $\hat{f}$。定义 KDE 的方程是

$\hat{f}(x) = \frac{1}{nh} \sum_{i=1}^{n} K\left(\frac{x - x(i)}{h}\right),$

(9.7)



## 9.5 密度估计

其中 $K$ 是核函数，一个非负的且积分为1的函数 [即 $\int_{-\infty}^{\infty} K(x)dx = 1$]，而 $h > 0$ 是一个称为带宽的平滑参数。常用的核函数有多种：正态、均匀、三角、双权重、三权重、埃帕涅奇尼科夫等（代码清单 9.5 和图 9.4）。

Python 为开发 KDE 提供了许多不同的实现（表 9.2）。

表 9.2 Python 中的核密度估计器选择

| 包 | 函数 | 描述 |
| --- | --- | --- |
| Scipy | gaussian_kde() | 使用高斯核的核密度估计 |
| Statsmodels | KDEUnivariate() | 单变量核密度估计器 |
| Statsmodels | KDEMultivariate() | 多变量核密度估计器 |
| Scikit-Learn | KernelDensity() | 多变量核密度估计器 |
| Seaborn | kdeplot() | 使用核密度估计绘制单变量或双变量分布图 |

```python
1   from statsmodels.nonparametric.kde import KDEUnivariate
2   import pandas as pd
3   import numpy as np
4   import matplotlib.pyplot as plt
5   
6   my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')
7   
8   x = my_dataset.Zr
9   x_eval = np.arange(0, 1100, 1)
10  
11  fig = plt.figure()
12  
13  ax1 = fig.add_subplot(2, 1, 1)
14  # Density Histogram
15  ax1.hist(x, bins='auto', density=True, label='Density Histogram', color='#c7ddf4', edgecolor='#000000')
16  kde = KDEUnivariate(x)
17  kde.fit()
18  my_kde = kde.evaluate(x_eval)
19  ax1.plot(x_eval, my_kde, linewidth=1.5, color='#ff464a', label='gaussian KDE - auto bandwidth selection')
20  ax1.set_xlabel('Zr [ppm]')
21  ax1.set_ylabel('Probability density')
22  ax1.legend()
23  
24  ax2 = fig.add_subplot(2, 1, 2)
25  # Density Histogram
26  ax2.hist(x, bins= "auto", density = True, label='Density Histogram', color='#c7ddf4', edgecolor='#000000')
27  
28  # KDE
29  # Effect of bandwidth
30  for my_bw in [10,50,100]:
31  
32      kde = KDEUnivariate(x)
33      kde.fit(bw = my_bw)
34  
35      my_kde = kde.evaluate(x_eval)
36      ax2.plot(x_eval, my_kde, linewidth = 1.5, label='gaussian KDE - bw: ' + str(my_bw))
37  
38  ax2.set_xlabel('Zr [ppm]')
39  ax2.set_ylabel('Probability density')
40  ax2.legend()
41  
42  fig.tight_layout()
```

**清单 9.6** KDE 在地质学中的应用示例：带宽的影响

```python
1 import pandas as pd
2 import matplotlib.pyplot as plt
3 import numpy as np
4 from statsmodels.nonparametric.kde import KDEUnivariate
5 
6 # import Zircon data from Puetz (2010)
7 my_data = pd.read_excel('1-s2.0-S1674987117302141-mmc1.xlsx',
8     sheet_name='Data')
9 my_data = my_data[(my_data.age206Pb_238U>0)&(my_data.
10     age206Pb_238U<1500)]
11 my_sample = my_data.age206Pb_238U
12 
13 # Plot the Density Histogram
14 fig, ax = plt.subplots(figsize=(8,5))
15 bins = np.arange(0,1500,20)
16 ax.hist(my_sample, bins, color='#c7ddf4', edgecolor='k',
17     density=True, label='Density Histogram - bins = 20 My')
18 
19 # Compute and plot the KDE
20 age_eval = np.arange(0,1500,10)
21 kde = KDEUnivariate(my_sample)
22 kde.fit(bw=20)
23 pdf = kde.evaluate(age_eval)
24 ax.plot(age_eval, pdf, label ='Gaussian KDE - bw = 20 Ma',
25     linewidth=2, alpha=0.7, color='#ff464a')
26 
27 # Adjust diagram parameters
28 ax.set_ylim(0,0.0018)
29 ax.set_xlabel('Age (My)')
30 ax.set_ylabel('Probability Density')
31 ax.legend()
32 ax.grid(axis='y')
33 
34 # Plot mass extinction annotations
35 mass_extinction_age = [444, 359, 252, 66, 0]
36 pdf_mass_extinction_age = kde.evaluate(mass_extinction_age)
37 mass_extinction_name = ["Ordovician-Silurian", "Late Devonian",
38     "Permian-Triassic", "Cretaceous-Paleogene", "Triggered by
39     Men?"]
40 y_offsets = [0.0001, 0.0001, 0.0002, 0.0002, 0.0004]
41 y_texts = [30, 105, 15, 62, 160]
42 x_texts = [30, 30, 30, 30, 30]
43 
44 for x, y, name, x_text, y_text, y_offset in zip(
45     mass_extinction_age, pdf_mass_extinction_age,
46     mass_extinction_name, x_texts, y_texts, y_offsets):
47     ax.annotate(name, xy=(x, y + y_offset), xycoords='data',
48     xytext=(x_text, y_text), textcoords='offset points',
49     arrowprops=dict(arrowstyle="->",
50     connectionstyle="angle, angleA=0, angleB=90, rad=10"))
51 
52 fig.tight_layout()
```

**清单 9.7** KDE 在地质学中的应用示例

代码清单 9.6 和图 9.5 展示了 *KDEUnivariate()* 函数在地球化学数据中的应用，以及带宽如何影响最终的 KDE 估计结果。作为密度直方图和 KDE 在解开地质应用中 PDF 方面的一个示例应用，代码清单 9.7 和图 9.6 展示了过去 1500 百万年（My）中 $^{238}$U/$^{206}$Pb 锆石年龄的重建。数据来源于 [72]。由于最近将岩浆活动与大灭绝联系起来的研究重新兴起 [70, 79]，因此也报道了最大的灭绝事件。

## 9.6 中心极限定理与正态分布的均值

中心极限定理可以用不同的方式表述，其中最简单的是 [68] 给出的：“大量独立随机变量之和，每个变量具有有限的均值和方差，将趋向于正态分布，而与随机变量的分布函数无关。”

为了熟悉中心极限定理，代码清单 9.8 和图 9.7 重现了 Hughes 和 Hase [68] 在图 3.7 中报告的实验。

```python
1 import numpy as np
2 import scipy.stats as stats
3 import matplotlib.pyplot as plt
4
5 fig = plt.figure(figsize=(8,6))
6
7 dists = [stats.uniform(loc=0.5, scale=2), stats.norm(loc=1.5,
8         scale=0.5), stats.laplace(loc=1.5, scale=0.6)]
9 names = ['Uniform', 'Normal', 'Laplace']
10 x = np.linspace(0,3,1000)
11
12 for i, (dist, name) in enumerate(zip(dists, names)):
13
14         # Probability Density Function (pdf)
15         pdf = dist.pdf(x)
16         ax1 = fig.add_subplot(3, 3, 3*i+1)
17         ax1.plot(x, pdf, color='#4881e9', label= name + ' PDF')
18         ax1.set_xlim(0,3)
19         ax1.set_ylim(0,1.5)
20         ax1.set_xlabel('Variable, x')
21         ax1.set_ylabel('Prob. Dens.')
22         ax1.legend()
23
24         #Distribution (rnd) of the Random Variable based on the
25         #selected pdf
26         rnd = dist.rvs(size=5000)
27         ax2 = fig.add_subplot(3, 3, 3*i+2)
28         ax2.hist(rnd, bins='auto', color='#84b4e8', edgecolor=
29         '#000000')
30         ax2.set_xlim(0,3)
31         ax2.set_ylim(0,400)
32         ax2.set_xlabel('Variable, x')
33         ax2.set_ylabel('Occurrences')
34
35         ax3 = fig.add_subplot(3, 3, 3*i+3)
36         mean_dist = []
37         for _ in range(1000):
38                 mean_dist.append(dist.rvs(size=3).mean())
39         mean_dist = np.array(mean_dist)
40         ax3.hist(mean_dist, density=True, bins='auto',  color='#84
41         b4e8', edgecolor='#000000')
42         normal = stats.norm(loc= mean_dist.mean(), scale= mean_dist
43         .std())
44         ax3.plot(x, normal.pdf(x), color='#ff464a')
45         ax3.set_xlim(0,3)
46         ax3.set_ylim(0,1.5)
47         ax3.set_xlabel('Mean')
48         ax3.set_ylabel('Prob. Dens.')
49
50 fig.tight_layout()
```

**清单 9.8** 中心极限定理 [68]

具体而言，代码清单 9.8 从随机变量的三种不同分布（即均匀分布、正态分布和拉普拉斯分布；参见表 9.1）开始，创建：(1) 相对 PDF（图 9.7 的第一列），(2) 1000 个随机生成的随机变量出现值（图 9.7 的第二列），以及 (3) 均值的估计。

在基于1000次尝试、每次随机选取随机变量的三个出现实例（图9.7第三列）得到的分布。

根据中心极限定理，估计均值的直方图呈正态分布（图9.7第三列），其峰值均值为1.5。此外，均值分布（图9.7第三列）比原始分布（图9.7第二列）窄了一个因子$\sqrt{N}$。中心极限定理的更多细节及其在地质学中的意义将在第10章中介绍和讨论。

## 第10章
### 误差分析

## 10.1 处理地质测量中的误差

如Hughes和Hase [68]所报告，误差分析的目标是量化并记录一组测量中不可避免的离散性所带来的误差。这对于地质学估计也同样适用。以下定义取自Hughes和Hase的著作《测量及其不确定性》[68]。两个基本术语描述了与一组测量相关的不确定性：精密度和准确度。准确的测量是指实验结果与公认值一致。精确的结果是指测量值的离散性相对于平均结果或绝对量级而言“很小”。本章还讨论了标准误差（即均值估计的不确定性），以及如何使用线性方法或蒙特卡洛方法来传递不确定性。

##### 精密度与准确度

为介绍精密度和准确度的概念，我使用一个实际例子：估计用于化学表征地质样品的仪器的性能指标。分析设备精密度和准确度的定义通常通过使用参考材料获得，例如将成分已知（最好是有认证的）的均匀化学样品作为未知样品进行分析。以下结果是在约五年时间里，于佩鲁贾大学的LA-ICP-MS设施对USGS BCR2G参考材料进行重复分析时获得的。这些结果是在非常舒适的操作条件下获得的，使用了大光束直径（80 μm）、10 Hz的频率和≈3.5 J/cm²的激光通量。这里报告的化学元素是镧（La），其浓度为25.6 ± 0.5 ppm (Rocholl [74])。数据存储在USGS_BCR2G.xls文件中。

```python
import pandas as pd
import scipy.stats as stats
import matplotlib.pyplot as plt
import numpy as np

my_dataset = pd.read_excel('USGS_BCR2G.xls', sheet_name='Sheet1')

fig, ax = plt.subplots()
ax.hist(my_dataset.La, bins='auto', density=True, edgecolor='#000000', color='#c7ddf4', label='USGS BCR2G')
ax.set_xlabel("La [ppm]")
ax.set_ylabel("Probability Density")

x = np.linspace(23,27.5,500)
pdf = stats.norm(loc=my_dataset.La.mean(), scale=my_dataset.La.std()).pdf(x)

ax.plot(x, pdf, linewidth=2, color='#ff464a', label='Normal Distribution')

ax.legend()
```

**代码清单 10.1** USGS BCR2G参考材料中La的LA-ICP-MS测定结果

具体来说，准确度衡量了我们的估计值与真实值的一致性。通常，分析设备（本例中为LA-ICP-MS）的准确度是通过评估估计值与参考材料公认值之间的一致性来估计的。测量均值$\mu$与公认值$R$的偏差是对准确度的估计：

![](img/b73c199e01551d756634b3f21e677f87_159_0.png)

准确度 [%] = $\frac{\mu - R}{R} \times 100$。 (10.1)

一组测量的精密度是测量值分布的离散程度，可以使用离散指数（第5章）来估计。通常，标准差用作离散度的指标，并常以百分比表示：

精密度 [%] = $\frac{\sigma}{R} \times 100$。 (10.2)

```python
my_mean = my_dataset.La.mean()
R = 25.6
accuracy = 100 * (my_mean - R) / R
my_std = my_dataset.La.std()
precision = 100 * my_std / R

fig, ax = plt.subplots(figsize=(6,5))
ax.hist(my_dataset.La, bins = 'auto', density = True, edgecolor = '#000000', color = '#c7ddf4', label = 'USGS BCR2G')
ax.set_xlabel('La [ppm]')
ax.set_ylabel('Probability Density')
ax.axvline(x=my_dataset.La.mean(), color='#ff464a', linewidth=3, label='Mean of the Measurements:' + str(round(my_mean, 1)) + ' [ppm]')
ax.axvline(x = R, color='#342a77', linewidth=3, label='Accepted Value')
ax.axvline(x = my_mean - my_std, color = '#4881e9', linewidth = 1)
ax.axvline(x = my_mean + my_std, color = '#4881e9', linewidth = 1)
ax.axvspan(my_mean - my_std, my_mean + my_std, alpha = 0.2, color = '#342a77', label = r'$1\sigma$')
ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15),
          fancybox=False, shadow=False, ncol=2, title = 'Accuracy = {:.1f} % - Precision = {:.1f} %'.format(accuracy, precision))
fig.tight_layout()
```

**代码清单 10.2** 准确度与精密度

##### 置信区间

作为中心极限定理的结果，由于存在许多（小的）随机不确定性来源（图10.1；详见第9.6节），对同一目标进行足够多次的测量将趋近于正态分布（图10.2）。

因此，通过将图10.1中的直方图拟合到正态分布，我们可以突出显示La测量值落在平均值周围一个标准差（68.27%）、两个标准差（95.45%）或三个标准差（99.27%）范围内的概率（公式(9.4)，代码清单10.3和图10.3）。注意，图10.3简单地展示了使用均值$\mu_x$和置信区间[68, 78]为量$x$提供估计的基本原理：

![](img/b73c199e01551d756634b3f21e677f87_161_0.png)

准确度 = -1.5 % - 精密度 = 1.9 %
- 测量平均值: 25.2 [ppm] (红线)
- USGS BCR2G (蓝色柱状图)
- 公认值 (蓝线)
- 1σ (浅紫色区域)

图 10.2 代码清单 10.2 的结果

$\mu \pm n\sigma_x$, (10.3)
其中 $n = 1, 2, 3, \dots$ 分别对应68.27%、95.45%、99.73%、$\dots$的置信区间。

```python
import numpy as np
import matplotlib.pyplot as plt

def normal_pdf(x, mu, sigma):
    pdf = 1/(sigma*np.sqrt(2*np.pi)) * np.exp(-(x-mu)**2 / (2*sigma**2))
    return pdf

sigma_levels = [1, 2, 3]
confidences = [68.27, 95.45, 99.73]

fig = plt.figure(figsize=(7,8))

my_mean = my_dataset.La.mean()
my_std = my_dataset.La.std()

x_pdf = np.linspace(my_mean - 4 * my_std, my_mean + 4 * my_std, 1000)
my_pdf = normal_pdf(x_pdf, my_mean, my_std)

for sigma_level, confidence in zip(sigma_levels, confidences):
    ax = fig.add_subplot(3, 1, sigma_level)
    ax.hist(my_dataset.La, bins='auto', density=True, edgecolor='#000000', color='#c7ddf4', label='USGS BCR2G', zorder=0)
    x_confidence = np.linspace(my_mean - sigma_level * my_std,
        my_mean + sigma_level * my_std, 1000)
    ax.plot(x_pdf, my_pdf, linewidth=2, color='#ff464a', label='Normal Distribution', zorder=1)
    ax.fill_between(x_confidence, normal_pdf(x_confidence, my_mean,
        my_std), y2=0, color='#ff464a', alpha=0.2, label='prob. = {:.1f} %'.format(confidence), zorder=1)
    ax.legend(ncol=3, loc='upper center', title=r'$\mu~ \pm ~' +
        str(sigma_level) + r'$ ~ \sigma ~ = ' + '{:.1f}'.format(
        my_mean) + r'$~ \pm ~' + '{:.1f}'.format(sigma_level * my_std)
        ))
    ax.set_ylim(0,1.6)
    ax.set_xlabel('La [ppm]')
    ax.set_ylabel('prob. dens.')

fig.tight_layout()
```

**代码清单 10.3** 置信区间

![](img/b73c199e01551d756634b3f21e677f87_162_0.png)

图 10.3 代码清单 10.3 的结果

##### 均值估计的不确定性：标准误差

均值的标准差，即标准误差$SE$，是衡量一组测量均值位置不确定性的指标[68]：

$$SE = \frac{\sigma_s}{\sqrt{n}}.$$ (10.4)

因此，均值估计$\mu_s$应报告为[68, 78]

$$\mu_s \pm SE = \mu_s \pm \frac{\sigma_s}{\sqrt{n}}.$$ (10.5)

公式(10.4)的意义可以根据中心极限定理来评估。假设你正在对一个均质材料（例如像USGS BCR2G这样的地质参考材料）进行取样，该材料具有完全已知的目标值1.5（此处单位不重要），并使用一个校准良好的分析设备（即没有准确度偏差）。

```python
import numpy as np
import scipy.stats as stats
import matplotlib.pyplot as plt

mean_value = 1.5
std_dev = 0.5
dist = stats.norm(loc=mean_value, scale=std_dev)
x = np.linspace(0, 3, 1000)
fig = plt.figure(figsize=(6,8))

# Distribution of the Random Variable based on the normal PDF
pdf = dist.pdf(x)
ax1 = fig.add_subplot(3, 1, 1)
ax1.plot(x, pdf, color='#84b4e8', label=r'$\mu_p$ = 1.5 - 1$\sigma_p$ = 0.5')
ax1.set_xlim(0,3)
ax1.set_ylim(0,1)
ax1.set_xlabel('Variable, x')
ax1.set_ylabel('Prob. Dens.')
ax1.legend(title = 'Parent Distribution')

# Dependence of the SE on the Central Limit Theorem
ax2 = fig.add_subplot(3, 1, 2)
std_of_the_mean = []
ns = [2, 10, 100, 500]

for n in ns:
    # Mean Estimation Based on 1000 attempts using N values
    mean_dist = []
    for _ in range(1000):
        mean_dist.append(dist.rvs(size=n).mean())
    mean_dist = np.array(mean_dist)
    std_of_the_mean.append(mean_dist.std())
    normal = stats.norm(loc=mean_dist.mean(), scale=mean_dist.std())
    ax2.plot(x, normal.pdf(x), label='N = ' + str(n))
ax2.set_xlim(0, 3)
```



## 10.1 处理地质测量中的误差

考虑到与分析设备相关的众多随机不确定性，目标群体（即所有可能测量的集合）将呈现正态分布，这与中心极限定理一致（见图10.4上方面板）。为了进行分析，我们开始对目标群体进行抽样。基于$n$次估计的均值估计的不确定性是多少？标准误差（SE）是对这种不确定性的度量，可通过公式（10.4）或通过重复多次（在代码清单10.4的情况下为1000次）均值估计（每次使用$N$次测量）并估计所获得均值集合的标准偏差来测量（见图10.4中方面板）。作为地质学家，我们只相信证据，因此图10.4的下方面板将使用公式（10.4）获得的$SE$与上述实验中获得的均值标准偏差分布进行了比较。代码清单10.4展示了揭示$SE$含义并创建图10.4的流程。

那么$SE$提供了什么信息？为了回答这个问题，请考虑代码清单10.4和图10.4，其中我们对图10.4的同一正态群体进行抽样（例如，分析未知地质材料，或抽样一个地质量，如倾角或层面走向），该群体的均值和标准差分别为1.5和0.5。仅进行三次估计给出的均值和标准差估计分别为1.56和0.51。在这种情况下，$SE = 0.23$，因此我们应该写为$\mu_{s} = 1.56 \pm 0.23$和$\sigma_{s} = 0.51$。请注意，需要三个参数来定义我们的测量。随着$n$的增加，$SE$逐渐减小，$\mu_{s}$成为母体分布均值的更稳健估计（图10.4）。

始终记住，标准偏差是抽样分布离散程度的度量。它突出了均值代表抽样分布的准确程度。相比之下，标准误差衡量的是测量的样本均值$\mu_{s}$可能偏离真实总体均值$\mu_{p}$的程度。最后，请注意$SE$总是小于$\sigma_{s}$。

## 10.2 在二元图中报告不确定性

经验估计（例如，地质采样和分析测定）中总是存在误差。因此，在数据可视化和建模中应始终考虑不确定性。假设我们的估计呈正态分布（参见第9.6节描述的中心极限定理），我们可以使用1σ、2σ和3σ分别设置68%、95%和99.7%的置信水平。

**代码清单10.5** 在二元图中报告误差

**图10.5** 代码清单10.5的结果

**代码清单10.6** 在二元图中报告误差

**图10.6** 代码清单10.6的结果

在二元图中，可以使用matplotlib.pyplot子包的*errorbar()*函数轻松报告误差（代码清单10.5和图10.5）。*errorbar()*函数接受*plot()*的所有参数，以及*xerr*、*yerr*和相关参数。*xerr*和*yerr*分别指*x*轴和*y*轴上的误差。它们可以是一维或二维数组。使用一维数组（例如，图10.5）时，为每个点定义对称误差（即*x* ± *xerr*）。最后，通过将*xerr*和*yerr*报告为二维数组，我们可以报告非对称误差（见代码清单10.6和图10.6）。最后，为了提供可发表的图表，误差报告可以通过许多不同的方式进行个性化设置（例如，图10.7和10.8）。

**代码清单10.7** 在二元图中报告误差

**图10.7** 代码清单10.7的结果。

**代码清单10.8** 在二元图中报告误差

**图10.8** 代码清单10.8的结果。



## 10.3 误差传播的线性化方法

在使用线性近似（即一阶泰勒级数展开）并假设变量不相关且统计独立（即自变量与所有其他参数的大小和误差均不相关）的情况下，误差传播的一般公式具有以下形式 [68, 78]）：

$$\sigma_z = \sqrt{\left(\frac{\partial z}{\partial a}\right)^2 (\sigma_a)^2 + \left(\frac{\partial z}{\partial b}\right)^2 (\sigma_b)^2 + \left(\frac{\partial z}{\partial c}\right)^2 (\sigma_c)^2 + \cdots}$$ (10.6)

其中，\(z\) 是一个依赖于测量变量 \(a \pm \sigma_a, b \pm \sigma_b, c \pm \sigma_c\) 等的多变量函数 \(z = f(a, b, c, \dots)\)。表 10.1 展示了将公式 (10.6) 应用于一些常用且有助于解决地质问题的简单方程的结果。如果所涉变量之间的相关性不可忽略（即它们不是独立的），则应添加额外项。例如，给定函数 \(z = f(x, y)\)，它依赖于测量量 \(x \pm \sigma_x\) 和 \(y \pm \sigma_y\)，且 \(x\) 和 \(y\) 之间的协方差为 \(\sigma_{xy}\)，则 \(z\) 的不确定度为：

$$\sigma_z = \sqrt{\left(\frac{\partial z}{\partial x}\right)^2 (\sigma_x)^2 + \left(\frac{\partial z}{\partial y}\right)^2 (\sigma_y)^2 + 2\frac{\partial z}{\partial x} \frac{\partial z}{\partial y} \sigma_{xy}}$$ (10.7)

请记住，所介绍的基于一阶泰勒级数展开的线性化方法，假设误差的幅度很小 [68, 78]。因此，它仅在所涉不确定度足够小（例如，小于约 10% 以提供粗略估计 [68, 78]）时有效。

在最简单的情况下，你可以开发并运行 Python 函数来传播误差。代码清单 10.9 展示了两个基于表 10.1 所列规则的实用示例（即求和与除法）。

**表 10.1** 常用方程的误差传播，这些方程通常有助于解决地质问题。改编自 Hughes 和 Hase [68]

| 函数 \(z\) | 误差 | 函数 \(z\) | 误差 |
| :--- | :--- | :--- | :--- |
| \(z = 1/a\) | \(\sigma_z = z^2\sigma_a\) | \(z = \exp(a)\) | \(\sigma_z = z\sigma_a\) |
| \(z = \ln(a)\) | \(\sigma_z = \sigma_a / a\) | \(z = 10^a\) | \(\sigma_z = \sigma_a / [a \ln(10)]\) |
| \(z = a^n\) | \(\sigma_z = |na^{n-1}|\sigma_a\) | \(z = \log_{10}(a)\) | \(\sigma_z = 10^a \ln(10)\sigma_a\) |
| \(z = \sin(a)\) | \(\sigma_z = |\cos(a)|\sigma_a\) | \(z = \cos(a)\) | \(\sigma_z = |\sin(a)|\sigma_a\) |
| \(z = a + b\) | \(\sigma_z = \sqrt{(\sigma_a)^2 + (\sigma_b)^2}\) | \(z = a - b\) | \(\sigma_z = \sqrt{(\sigma_a)^2 + (\sigma_b)^2}\) |
| \(z = ab\) | \(\sigma_z = z\sqrt{\left(\frac{\sigma_a}{a}\right)^2 + \left(\frac{\sigma_b}{b}\right)^2}\) | \(z = a/b\) | \(\sigma_z = z\sqrt{\left(\frac{\sigma_a}{a}\right)^2 + \left(\frac{\sigma_b}{b}\right)^2}\) |

```python
import numpy as np

def sum_ab(a, b, sigma_a, sigma_b):
    z = a + b
    sigma_z = np.sqrt(sigma_a**2 + sigma_b**2)
    return z, sigma_z

def division_ab(a, b, sigma_a, sigma_b):
    z = a / b
    sigma_z = z * np.sqrt((sigma_a/a)**2 + (sigma_b/b)**2)
    return z, sigma_z
```

**清单 10.9** 应用表 10.1 所列规则进行求和和除法的示例

此外，你可以使用符号方法来求解公式 (10.6) 或 (10.7)。例如，代码清单 10.10 使用 SymPy 通过公式 (10.6) 来传播误差。

```python
import sympy as sym

a, b, sigma_a, sigma_b = sym.symbols("a b sigma_a sigma_b")

def symbolic_error_prop(func, val_a, val_sigma_a, val_b=0, val_sigma_b=0):

    z = sym.lambdify([a,b],func, 'numpy')
    sigma_z = sym.lambdify([a, b, sigma_a, sigma_b], sym.sqrt((sym.diff(func, a)**2 * sigma_a**2)+(sym.diff(func, b)**2 * sigma_b**2)), 'numpy')
    val_z = z(a=val_a, b=val_b)
    val_sigma_z = sigma_z(a=val_a, b=val_b, sigma_a=val_sigma_a, sigma_b=val_sigma_b)

    return val_z, val_sigma_z
```

**清单 10.10** 使用符号方法求解公式 (10.6) 的示例应用

```python
my_a = np.array([2, 3, 5, 7, 10])
my_sigma_a = np.array([0.2, 0.3, 0.4, 0.7, 0.9])
my_b = np.array([2, 3, 6, 4, 8])
my_sigma_b = np.array([0.3, 0.3, 0.5, 0.5, 0.5])

# 使用自定义函数传播误差
my_sum_ab_l, my_sigma_sum_ab_l = sum_ab(a=my_a, b=my_b, sigma_a=my_sigma_a, sigma_b=my_sigma_b)
my_division_ab_l, my_sigma_division_ab_l = division_ab(a=my_a, b=my_b, sigma_a=my_sigma_a, sigma_b=my_sigma_b)

# 使用符号方法传播误差
my_sum_ab_s, my_sigma_sum_ab_s = symbolic_error_prop(func=a+b, val_a=my_a, val_sigma_a=my_sigma_a, val_b=my_b, val_sigma_b=my_sigma_b)
my_division_ab_s, my_sigma_division_ab_s = symbolic_error_prop(
    func=a/b, val_a=my_a, val_sigma_a=my_sigma_a, val_b=my_b, 
    val_sigma_b=my_sigma_b)

fig = plt.figure(figsize=(8, 8))
ax1 = fig.add_subplot(2, 2, 1)
ax1.errorbar(x=my_a, y=my_sum_ab_l, xerr=my_sigma_a, yerr=my_sigma_sum_ab_l, linestyle='', marker='o', ecolor='k', elinewidth=0.5, capsize=1, label='通过自定义函数传播的误差')
ax1.set_xlabel('a')
ax1.set_ylabel('a + b')
ax1.legend()
ax2 = fig.add_subplot(2, 2, 2)
ax2.errorbar(x=my_a, y=my_sum_ab_s, xerr=my_sigma_a, yerr=my_sigma_sum_ab_s, linestyle='', marker='o', ecolor='k', elinewidth=0.5, capsize=1, label='通过符号方法传播的误差')
ax2.set_xlabel('a')
ax2.set_ylabel('a + b')
ax2.legend()
ax3 = fig.add_subplot(2, 2, 3)
ax3.errorbar(x=my_a, y=my_division_ab_l, xerr=my_sigma_a, yerr=my_sigma_division_ab_l, linestyle='', marker='o', ecolor='k', elinewidth=0.5, capsize=1, label='通过自定义函数传播的误差')
ax3.set_xlabel('a')
ax3.set_ylabel('a / b')
ax3.legend()
ax4 = fig.add_subplot(2,2,4)
ax4.errorbar(x=my_a, y=my_division_ab_s, xerr=my_sigma_a, yerr=my_sigma_division_ab_s, linestyle='', marker ='o', ecolor='k', elinewidth=0.5, capsize=1, label='通过符号方法传播的误差')
ax4.set_xlabel('a')
ax4.set_ylabel('a / b')
ax4.legend()
fig.tight_layout()
```

**清单 10.11** 通过代码清单 10.9 中的自定义函数和通过符号方法（代码清单 10.10）求解公式 (10.6) 进行误差传播的结果

最后，代码清单 10.11 和图 10.9 比较了通过基于表 10.1 所列规则的自定义函数和通过符号方法传播误差所获得的结果。正如预期，图 10.9 中报告的结果是相同的。为了提供一个地质学示例，考虑使用误差传播的线性化方法（代码清单 10.12 和图 10.10）绘制坎皮佛莱格瑞破火山口近期火山活动火山灰中 Rb/Th 比值与 La 的关系图。

![](img/b73c199e01551d756634b3f21e677f87_174_0.png)

**图 10.9** 代码清单 10.11 的结果

```python
import pandas as pd
import matplotlib.pyplot as plt
import sympy as sym

a, b, sigma_a, sigma_b = sym.symbols("a b sigma_a sigma_b")

def symbolic_error_prop(func, val_a, val_sigma_a, val_b=0,
                        val_sigma_b=0):
    z = sym.lambdify([a, b], func, 'numpy')
    sigma_z = sym.lambdify([a, b, sigma_a, sigma_b], sym.sqrt((sym.diff(func, a)**2 * sigma_a**2)+(sym.diff(func,b)**2 * sigma_b**2)), 'numpy')
    val_z = z(a=val_a, b=val_b)
    val_sigma_z = sigma_z(a=val_a, b=val_b, sigma_a=val_sigma_a,
                          sigma_b=val_sigma_b)

    return val_z, val_sigma_z

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
                           sheet_name='Supp_traces')

ratio_y, sigma_ratio_y = symbolic_error_prop(a/b, val_a=my_dataset.Rb,
val_sigma_a=my_dataset.Rb*0.1, val_b=my_dataset.Th,
val_sigma_b=my_dataset.Th*0.1)

my_dataset['Rb_Th'] = ratio_y
my_dataset['Rb_Th_1s'] = sigma_ratio_y

epochs = ['one', 'two', 'three', 'three-b']
colors = ['#afbbb5', '#f10e4a', '#27449c', '#f9a20e']

fig, ax = plt.subplots()
for epoch, color in zip(epochs, colors):
    my_data = my_dataset[(my_dataset.Epoch == epoch)]
    ax.errorbar(x=my_data.La, y=my_data.Rb_Th, xerr=my_data.La *0.1, yerr=my_data.Rb_Th_1s, linestyle='', markerfacecolor=
color, markersize=6, marker='o', markeredgecolor='k', ecolor=
color, elinewidth=0.5, capsize=0, label="Epoch " + epoch)

ax.legend(title='CFC Recent Activity')
ax.set_ylabel('Rb/Th')
ax.set_xlabel('La [ppm]')
```

**清单 10.12** 属于坎皮佛莱格瑞破火山口近期火山活动的火山灰的 Rb/Th 比值与 La 的关系图。误差使用线性化方法传播

![](img/b73c199e01551d756634b3f21e677f87_175_0.png)

## 10.4 误差传播的蒙特卡洛方法

蒙特卡洛 (MC) 数值建模以摩纳哥公国的赌场命名，使用简单随机事件模拟复杂的概率事件 [64]。MC 方法依赖于真随机数生成器 (TRNG) 或伪随机数生成器 (PRNG) 来生成模拟目标概率密度函数 (PDF) 的样本分布 [64, 69]。



10.4 误差传播的蒙特卡洛方法

真随机数生成器（TRNG）和伪随机数生成器（PRNG）之间有什么区别？TRNG通常是基于硬件的设备，能产生真实（即非确定性）的随机数[69]。相反，PRNG是确定性算法，能生成“看起来随机”的数字序列[69]。然而，如果给定相同的起始条件（即相同的种子），PRNG将返回相同的数字序列[69]。

在NumPy 1.21中，用于对多种分布（例如均匀分布、正态分布等）进行随机采样的默认PRNG是PCG64¹。它是O'Neill的置换同余生成器[71]的一个128位实现。

```python
import numpy as np
import matplotlib.pyplot as plt

def normal_pdf(x, mu, sigma):
    pdf = 1/(sigma * np.sqrt(2*np.pi)) * np.exp(-(x-mu)**2 / (2*sigma**2))
    return pdf

def uniform_pdf(x, a, b):
    pdf = np.piecewise(x, [(x>=a) & (x<=b), (x<a) & (x>b)], [1/(b-a), 0])
    return pdf

# Random sampling of a normal distribution
my_mu, my_sigma = 0, 0.1 # mean and standard deviation
sn = np.random.default_rng().normal(loc=my_mu, scale=my_sigma, size=10000)
fig = plt.figure()
ax1 = fig.add_subplot(2, 1, 1)
ax1.hist(sn, density=True, bins='auto', edgecolor='k', color='#c7ddf4', label='Random Sampling of the Normal Distribution')
my_xn = np.linspace(my_mu - 4 * my_sigma, my_mu + 4 * my_sigma, 1000)
my_yn = normal_pdf(x=my_xn, mu=my_mu, sigma=my_sigma)
ax1.plot(my_xn, my_yn, linewidth=2, linestyle='--', color='#ff464a', label='Target Normal Probability Density Function')
ax1.set_ylim(0.0, 7.0)
ax1.set_xlabel('x')
ax1.set_ylabel('Prob. Density')
ax1.legend()

# Random sampling of a uniform distribution
my_a, my_b = -1, 1 # lower and upper bound of the uniform distribution
su = np.random.default_rng().uniform(low=my_a, high=my_b, size=10000)
ax2 = fig.add_subplot(2, 1, 2)
ax2.hist(su, density=True, bins='auto', edgecolor='k', color='#c7ddf4', label='Random Sampling of the Uniform Distribution')
my_xu = np.linspace(-2, 2, 1000)
my_yu = uniform_pdf(x=my_xu, a=my_a, b=my_b)
ax2.plot(my_xu, my_yu, linewidth=2, linestyle='--', color='#ff464a', label='Target Uniform Probability Density Function')
ax2.set_ylim(0, 1)
ax2.set_xlabel('x')
ax2.set_ylabel('Prob. Density')
ax2.legend()

fig.tight_layout()
```

**清单 10.13** 正态和均匀分布的随机采样

PCG-64的周期为2^{128}，并支持前进任意步数以及2^{127}个流。

代码清单10.13提供了一个示例，展示了如何通过生成模拟正态和均匀概率密度函数（图10.11）的随机数字序列（即随机样本分布）来对特定PDF进行随机采样。代码清单10.13使用了*np.random.default_rng()*语句（第14行），该语句基于PCG64 PRNG[71]。

NumPy中当前可用的其他PRNG列于表10.2。

代码清单10.14展示了如何使用除PCG64之外的PRNG，来获得与图10.11中相同的正态分布，该分布的特征是平均值*mu*和标准差*sigma*分别为0和0.1。图10.12显示了代码清单10.14的结果。

![](img/b73c199e01551d756634b3f21e677f87_177_0.png)

² https://numpy.org/doc/stable/reference/random/bit_generators/.

## 表 10.2 NumPy 1.19版中可用的伪随机数生成器（PRNG）

| PRNG | 参考文献 | 描述 |
| --- | --- | --- |
| PCG64 | O'Neill [71] | O'Neill的置换同余生成器的128位实现 |
| MT19937 | Haramoto等 [67] | 梅森旋转伪随机数生成器 |
| Philox | Salmon等 [75] | 基于64位计数器的PRNG，使用较弱（且更快）的密码学函数版本 |
| SFC64 | http://pracrand.sourceforge.net | Chris Doty-Humphrey的SFC PRNG的实现 |

```python
import numpy as np
import matplotlib.pyplot as plt

def normal_pdf(x, mu, sigma):
    pdf = 1/(sigma * np.sqrt(2 * np.pi)) * np.exp( - (x - mu)**2 / (2 * sigma**2))
    return pdf

fig = plt.figure(figsize=(6,9))

# Random sampling of a normal distribution
my_mu, my_sigma = 0, 0.1 # mean and standard deviation

bit_generators = [np.random.MT19937(), np.random.Philox(), np.random.SFC64()]
names = ['Mersenne Twister PRNG (MT19937)', 'Philox (4x64) PRNG (Philox)', 'Chris Doty-Humphrey\'s SFC PRNG (SFC64)']
indexes = [1,2,3]

for bit_generator, name, index in zip(bit_generators, names, indexes):
    sn = np.random.Generator(bit_generator).normal(loc = my_mu,
    scale = my_sigma, size = 10000)
    ax = fig.add_subplot(3, 1, index)
    ax.hist(sn, density=True, bins='auto', edgecolor='k', color='#c7ddf4', label=name)
    my_xn = np.linspace(my_mu - 4 * my_sigma, my_mu + 4 * my_sigma,
    1000)
    my_yn = normal_pdf(x=my_xn, mu=my_mu, sigma=my_sigma)
    ax.plot(my_xn, my_yn, linewidth=2, linestyle='--', color='#ff464a', label ='Target Normal PDF')
    ax.set_ylim(0.0, 7.0)
    ax.set_xlim(my_mu - 6 * my_sigma, my_mu + 6 * my_sigma)
    ax.set_xlabel('x')
    ax.set_ylabel('Probability Density')
    ax.legend()

fig.tight_layout()
```

**清单 10.14** 由不同PRNG创建的正态分布的随机采样

![](img/b73c199e01551d756634b3f21e677f87_179_0.png)

对于地质建模中的大多数基本任务（例如基本的误差传播），表10.2中列出的所有PRNG都能令人满意地工作，因此我建议为使用简便而使用默认生成器。

在误差传播中，当公式(10.6)或其修正形式（例如公式10.7）不方便使用时，蒙特卡洛方法是一种值得考虑的有效技术[76]。

```python
import numpy as np
import matplotlib.pyplot as plt

def gaussian(x, mean, std):
    return 1/(np.sqrt(2*np.pi*std**2))*np.exp(-0.5*(((x - mean)
    **2)/(std**2)))

my_a, my_sigma_a = 40, 8
my_b, my_sigma_b = 20, 2

n = 10000
a_normal = np.random.default_rng().normal(my_a, my_sigma_a, n)
b_normal = np.random.default_rng().normal(my_b, my_sigma_b, n)

# Linearized Method
my_sum_ab_l, my_sigma_sum_ab_l = sum_ab(a=my_a, b=my_b, sigma_a=my_sigma_a, sigma_b=my_sigma_b)
my_x = np.linspace(20, 100, 1000)
my_sum_ab_PDF = gaussian(x=my_x, mean=my_sum_ab_l, std=my_sigma_sum_ab_l)

# Monte Carlo estimation
my_sum_ab_mc = a_normal + b_normal
my_sum_ab_mc_mean = my_sum_ab_mc.mean()
my_sigma_sum_ab_mc_std = my_sum_ab_mc.std()

fig, ax = plt.subplots()
ax.hist(my_sum_ab_mc, bins='auto', color='#c7ddf4', edgecolor='k', density=True, label=r'a+b sample distribution by MC ($\mu_{(a+b)} = \$ ' + '{:.0f}'.format(my_sum_ab_mc_mean) + r'  - 1\$\sigma_{(a+b)} = \$ ' + '{:.0f}'.format(my_sigma_sum_ab_mc_std) + ' )')
ax.plot(my_x, my_sum_ab_PDF, color='#ff464a', linestyle='--', label=r'a+b PDF by linearized error propagation ($\mu_{(a+b)} = \$ ' + '{:.0f}'.format(my_sum_ab_l) + r'  - 1\$\sigma_{(a+b)} = \$ ' + '{:.0f}'.format(my_sigma_sum_ab_l) + ' )')
ax.set_xlabel('a + b')
ax.set_ylabel('Probability Density')
ax.legend(title='Error Propagation')
ax.set_ylim(0, 0.07)

fig.tight_layout()
```

**清单 10.15** 基于蒙特卡洛的误差传播

回想一下，公式(10.6)的应用基于以下强假设[76]：(a) 涉及的误差在统计上不相关，(b) 涉及的变量是独立的，(c) 误差相对于相应的均值必须足够小。当公式(10.6)或公式(10.7)中的导数项难以求解甚至无法求解时，就会出现更困难的问题[76]。然而，这个问题可以通过数值方法（如蒙特卡洛误差传播）来解决[76]。详细描述蒙特卡洛方法超出了本入门文本的范围。在此，我仅讨论一个非常简单的例子：两个受误差影响的变量之和，且误差服从正态分布（代码清单10.15和图10.13）。这个例子突出了蒙特卡洛方法用于误差传播的强大功能和简单性。代码清单10.15显示，在为每个参数定义了样本分布（第11行和第12行）之后，仅用一行代码（第20行）即可完成蒙特卡洛误差传播，而无需使用任何额外的方程，除了我们所关注的求和方程。



## 第五部分
**稳健统计与机器学习**

## 第11章
**稳健统计学导论**

### 11.1 统计学的经典与稳健方法

所有统计方法和技术都显式或隐式地基于假设 [101, 107]。一个被广泛采用的假设是，观测（即抽样）数据服从正态（高斯）分布 [101, 107]。这一假设是回归分析、方差分析和多元分析中大多数经典方法的基础。然而，正如许多地质学案例所示，尽管一个数据样本可能*大部分*服从正态分布，但样本中的一些数据可能服从非正态分布。

这类非典型数据被称为离群值。单个离群值就可能严重扭曲基于正态分布假设的统计方法（例如，线性回归中的“金刚”效应）。此外，如果数据被假设为正态分布，但其实际分布与正态性存在偏差，那么经典检验可能会返回不可靠的结果 [101, 107]。

**定义：** “统计建模和数据分析的稳健方法旨在推导出能产生可靠参数估计、相关检验和置信区间的方法，这不仅在数据完全遵循给定分布时成立，在仅近似遵循所描述的分布时也成立” [107]。一个“稳健”模型在经典方法背后的假设（例如，正态分布）得到满足时，应能收敛到经典方法的结果。对稳健统计的全面论述超出了本文的范围，因此感兴趣的读者可能需要查阅更专业的资料。在下文中，我将重点关注：

- 1. 如何检验样本是否服从正态分布（即正态性检验）；
- 2. 稳健描述统计；
- 3. 稳健线性回归；
- 4. 稳健统计在地球化学中的应用。

### 11.2 正态性检验

目前尚无标准程序来确定一个样本是否服从正态分布。然而，一个合理的程序包括：(1) 对直方图进行拟合正态概率密度函数的初步定性检查（见第 9.5 节），(2) 检查分位数-分位数图，以及 (3) 应用选定的正态性统计检验 [127]。注意，需要有足够大的观测数量才能检测到对正态性的偏离 [101, 107]。

**直方图与参数拟合**

如第 9.5 节所述，绘制概率密度直方图是定性确定样本分布形状的一种简便方法。对于正态分布，我们期望直方图形成一条对称的钟形曲线。

```python
import pandas as pd
import matplotlib.pyplot as plt
from scipy.stats import norm
import numpy as np

my_dataset_majors = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
                                sheet_name='Supp_majors')
my_dataset_traces = pd.read_excel('Smith_glass_post_NYT_data.xlsx',
                                 sheet_name='Supp_traces')

fig = plt.figure()

# MnO
MnO = my_dataset_majors.MnO

ax1 = fig.add_subplot(2, 1, 1)
ax1.hist(MnO, bins='auto', density=True, color='#4881e9', edgecolor='k',
         label='MnO', alpha=0.8)
a_mean = MnO.mean()
std_dev = MnO.std()
x = np.linspace(a_mean-4*std_dev, a_mean+4*std_dev, 1000)
pdf = norm.pdf(x, loc=a_mean, scale=std_dev)
ax1.plot(x, pdf, linewidth=1.5, color='#ff464a', label='Normal PDF')
ax1.set_xlabel('MnO [wt %]')
ax1.set_ylabel('Probability density')
ax1.legend()

# Pb
Pb = my_dataset_traces.Pb
Pb = Pb.dropna(how='any')
ax2 = fig.add_subplot(2, 1, 2)
ax2.hist(Pb, bins='auto', density=True, color='#4881e9', edgecolor='k',
         label='Pb', alpha=0.8)
a_mean = Pb.mean()
std_dev = Pb.std()
x = np.linspace(a_mean-4*std_dev, a_mean+4*std_dev, 1000)
pdf = norm.pdf(x, loc=a_mean, scale=std_dev)
ax2.plot(x, pdf, linewidth=1.5, color='#ff464a', label='Normal PDF')
ax2.set_xlabel('Pb [ppm]')
ax2.set_ylabel('Probability density')
ax2.legend()

fig.align_ylabels()
fig.tight_layout()
```

**代码清单 11.1** 带有参数拟合的分布直方图，用于评估样本分布的正态性

![](img/b73c199e01551d756634b3f21e677f87_181_0.png)

**图 10.13** 代码清单 10.15 的结果

![](img/b73c199e01551d756634b3f21e677f87_185_0.png)

**图 11.1** 代码清单 11.1 的结果

通过参数拟合正态概率密度函数，我们可以更好地评估所研究样本与具有相同均值和标准差的正态分布之间的相似性和差异性。

例如，考虑 Smith 等人 [16] 报道的 MnO 和 Pb 数据集的分布，其中 Pb 的分布明显偏离正态分布：注意向右延伸的尾部，这产生了正偏度，以及在 790 ppm 附近有一个明显的离群值（代码清单 11.1 和图 11.1）。相反，MnO 的概率密度直方图几乎是对称的，除了在 0.39 wt % 附近有一个数据点外，没有其他离群值。

使用高斯概率密度函数对这两个分布进行参数拟合（代码清单 11.1 和图 11.1）证实了 Pb 强烈偏离正态性，而 MnO 则近似服从正态分布。

鉴于这是一种定性分析，密度直方图的绘制和对正态分布的参数拟合只能检测到对正态分布的显著偏离。因此，虽然我们可以肯定地说 Pb 样本不服从正态分布，但对 MnO 分布则无法下此结论 [127]。

**分位数-分位数图**

研究样本分布正态性的下一步是绘制分位数-分位数（Q-Q）图 [115]。Q-Q 图是一种图形表示，用于判断两个数据集是否来自具有相同分布的总体。当用于检验样本分布的正态性时，其中一个数据集作为被研究的样本，另一个则来自正态概率密度函数。

具体来说，我们绘制一个二元图，将被研究数据集的分位数与正态分布的分位数进行对比。

```python
import statsmodels.api as sm

fig = plt.figure()

ax1 = fig.add_subplot(1, 2, 1)
sm.qqplot(data=MnO, fit=True, line="45", ax=ax1, markerfacecolor='#4881e9', markeredgewidth='0.5', markeredgecolor='k', label='MnO')
ax1.set_aspect('equal', 'box')
ax1.legend(loc='lower right')

ax2 = fig.add_subplot(1, 2, 2)
sm.qqplot(data=Pb, fit=True, line="45", ax=ax2, markerfacecolor='#4881e9', markeredgewidth='0.5', markeredgecolor='k', label='Pb')
ax2.set_aspect('equal', 'box')
ax2.legend(loc='lower right')

fig.tight_layout()
```

**代码清单 11.2** MnO 和 Pb 的 Q-Q 图

如果被研究的数据集来自一个正态分布的总体，那么标准化分位数（即减去均值并除以标准差后得到的分位数）应大致落在一条 1:1 的参考线上。

偏离这条参考线的程度越大，表明被研究数据集来自非正态总体的证据越强。例如，图 11.2（代码清单 11.2）展示了 MnO 和 Pb 样本的 Q-Q 图。正如预期，Pb 的 Q-Q 图强烈偏离参考线，进一步证明了该样本的非正态性。而 MnO 的 Q-Q 图显示样本分位数与理论分位数基本一致。然而，在 Q-Q 图中，至少有一个观测值（即图 11.1 极右侧位于 0.39 wt % 的离群值）偏离了线性。我们能否假设 MnO 服从正态分布？回答这个问题需要进一步的统计检验。

![](img/b73c199e01551d756634b3f21e677f87_186_0.png)

**图 11.2** 代码清单 11.2 的结果

**统计检验**

通常，正态性统计检验最初假设样本来自一个正态（高斯）总体 [127]。这个初始假设就是所谓的原假设 $H_0$。然后检验会处理数据并返回一个或多个统计参数以及一个或多个阈值，以确定我们是否可以接受 $H_0$ [127]。

夏皮罗-威尔克（S-W）检验是一种检验样本数据集正态性的统计程序 [124]。具体来说，S-W 检验依赖于 $W$ 统计量，该统计量由样本顺序统计量的适当线性组合的平方除以通常的对称方差估计量得到 [124]。$W$ 的最大值为 1，对应于正态分布。因此，$W$ 越接近 1，样本就越接近正态分布。$W$ 值小则表明样本不服从正态分布。在实践中，如果 $W$ 小于某个阈值，你可以拒绝原假设。

达戈斯蒂诺-皮尔逊（DA-P）检验评估两个描述性统计量——偏度和峰度——来检验正态性 [91, 92]。具体来说，该检验估计 $p$ 值，结合这两个指标来量化对高斯分布的偏离 [91, 92]。与 S-W 检验类似，如果 $p$ 值小于某个阈值，你可以拒绝你的总体服从正态分布的原假设。

安德森-达林（A-D）检验是柯尔莫哥洛夫-斯米尔诺夫（K-S）检验的一种改进 [126]。A-D 检验不像 DA-P 检验那样返回单个 $p$ 值，而是返回统计量（即一系列计算值和临界值列表）。如果返回的统计量超过了参考临界值，那么在给定的显著性水平下，可以拒绝数据来自所选分布（在我们这里是正态分布）的原假设 [126]。

代码清单 11.3 展示了如何在 Python 中为地质数据集实现 S-W、DA-P 和 A-D 检验。

```python
def returns_normal_tests(my_data):

    from scipy.stats import shapiro, anderson, normaltest

    print('--------------------------------------------')
    print('')
    stat, p = shapiro(my_data)
    alpha = 0.05
    if p > alpha:
        print('Shapiro test fails to reject H0: looks normal ')
    else:
        print('Shapiro test rejects H0: not normal ')
    print('')
    stat, p = normaltest(my_data)
    alpha = 0.05
    if p > alpha:
        print("D'Agostino and Pearson's test fails to reject H0: looks normal")
    else:
        print("D'Agostino and Pearson's test rejects H0: not normal")
    print('')
    result = anderson(my_data)
    print('Anderson-Darling test:')
    for sl, cv in zip(result.significance_level, result.critical_values):
```



## 11.3 位置和尺度的稳健估计量

```python
if result.statistic < cv:
    print('%.3f: fails to reject H0: Sample looks normal' % (sl))
else:
    print('%.3f: rejects H0: Sample does not look normal' % (sl))
print('-----------------------------------------------')
print('')

# 原始 MnO 样本
print('Original MnO sample')
returns_normal_tests(MnO)

# 移除大于 0.27 wt % 的异常值
print('MnO sample without observations above 0.27 wt %')
MnO_no_outliers = MnO[MnO < 0.27]
returns_normal_tests(MnO_no_outliers)
```

**结果：**
原始 MnO 样本
-----------------------------------------------

Shapiro 检验拒绝 H0：非正态分布

D'Agostino 和 Pearson 检验拒绝 H0：非正态分布

Anderson-Darling 检验：
15.000: 拒绝 H0：样本看起来不正常
10.000: 拒绝 H0：样本看起来不正常
5.000: 拒绝 H0：样本看起来不正常
2.500: 拒绝 H0：样本看起来不正常
1.000: 拒绝 H0：样本看起来不正常
-----------------------------------------------

移除大于 0.27 wt % 观测值的 MnO 样本
-----------------------------------------------

Shapiro 检验未能拒绝 H0：看起来正常

D'Agostino 和 Pearson 检验未能拒绝 H0：看起来正常

Anderson-Darling 检验：
15.000: 未能拒绝 H0：样本看起来正常
10.000: 未能拒绝 H0：样本看起来正常
5.000: 未能拒绝 H0：样本看起来正常
2.500: 未能拒绝 H0：样本看起来正常
1.000: 未能拒绝 H0：样本看起来正常
-----------------------------------------------

**代码清单 11.3** 对 MnO 样本进行正态性统计检验

第 5 章回顾了样本分布位置和尺度（或离散度）的经典估计量，它们是描述性统计的基石。例子包括分别用作位置和尺度估计量的样本均值和标准差。然而，异常值可能导致这些估计量失效。在这种情况下，稳健估计量是更好的选择 [101, 107]。以下简要介绍了单变量样本分布位置和尺度的稳健估计量及其在 Python 中的实现。感兴趣的读者可以参考更专业的书籍以获得更深入的论述 [101, 107]。

### 位置的稳健和弱估计量

在经典的位置估计量中，算术平均数是使用最广泛、最广为人知的（参见第 5 章）。然而，算术平均数受异常值影响很大 [101, 107]。例如，考虑 Smith 等人 [16] 报告的数据集中的 Pb 分布，我们发现一个正尾和一个位于 790 ppm 的强异常值（图 11.3）。Pb 的算术平均数为 81 ppm；这大于大多数观测值（范围从 50 到 80 ppm，图 11.3）。这一结果是由于正异常值对算术平均数的强烈影响。因此，在存在异常值的情况下，算术平均数被认为是位置的弱估计量。

相比之下，中位数为 67 ppm（图 11.3），它位于包含大多数观测值（即 50–80 ppm）的区间的中心，并且对应于图 11.3 中的众数区间。这是因为中位数受异常值的影响小于算术平均数，使得中位数在存在异常值时成为位置的稳健估计量。

另一种获得样本分布位置稳健估计的方法是通过截尾均值 [101, 107]，它包括定义一个标准来丢弃最大和最小值的一部分，如下：令 $\alpha \in [0, 1/2]$ 且 $m = [n\alpha]$，其中 $[\cdot]$ 返回整数部分，$n$ 是观测总数。我们将 $\alpha$-截尾均值定义为 [101, 107]

$$\mu_\alpha = \bar{z}_\alpha = \frac{1}{n-2m} \sum_{i=m+1}^{n-m} z_{(i)} \qquad (11.1)$$

其中 $z_{(i)}$ 表示有序观测值。极限情况 $\alpha = 0$ 和 $\alpha \rightarrow 0.5$ 分别对应于样本均值和中位数。

$\alpha$-Winsor 均值 $\mu_{\text{Wins}}$ 类似于 $\alpha$-截尾均值，但它不是像截尾均值那样删除极端值，而是将它们向数据的主体部分移动 [公式 (11.2)]：

```python
import pandas as pd
import numpy as np
from scipy.stats.mstats import winsorize
from scipy.stats import trim_mean
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name=1)

el = 'Pb'
my_sub_dataset = my_dataset[my_dataset.Epoch == 'three-b']
my_sub_dataset = my_sub_dataset.dropna(subset=[el])

fig, ax = plt.subplots()
a_mean = my_sub_dataset[el].mean()
median = my_sub_dataset[el].median()
trimmed_mean = trim_mean(my_sub_dataset[el], proportiontocut=0.1)
winsorized_mean = np.mean(winsorize(my_sub_dataset[el], limits=0.1))

delta = 100 * (a_mean-median) / median

bins = np.arange(50,240,5)
ax.hist(my_sub_dataset[el], density=True, edgecolor='k', color='#4881e9', bins=bins, label = 'Lead (Pb), Epoch Three')
ax.axvline(a_mean, color='#ff464a', linewidth=2, label='Arithmetic Mean: {:.0f} [ppm]'.format(a_mean))
ax.axvline(median, color='#ebb60d', linewidth=2, label='Median: {:.0f} [ppm]'.format(median))
ax.axvline(trimmed_mean, color='#8f10b3', linewidth=2, label=r'Trimmed Mean ($\alpha = 0.1$):' + '({:.0f} [ppm]'.format(trimmed_mean))
ax.axvline(winsorized_mean, color='#07851e', linewidth=2, label=r'Winsorized Mean ($\alpha = 0.1$):' + '({:.0f} [ppm]'.format(winsorized_mean))

ax.set_xlabel(el + " [ppm]")
ax.set_ylabel('probability density')
ax.legend()
ax.annotate('Large outlier at about 800 ppm', (240, 0.02), (220, 0.02), ha='right', va='center', size=9, arrowprops=dict(arrowstyle='fancy'))
ax.annotate('Deviation of the arithmetic\nmean from the median: {:.1f} %'.format(delta), (a_mean + 3, 0.03), (a_mean + 25, 0.03), ha='left', va='center', size=9, arrowprops=dict(arrowstyle='fancy'))
```

**代码清单 11.4** 位置的弱和稳健估计量

![图 11.3 代码清单 11.4 的结果](img/b73c199e01551d756634b3f21e677f87_190_0.png)

$$\mu_{\mathrm{Wins}} = \frac{1}{n} \left( m z_{(m)} + m z_{(n-m+1)} + \sum_{i=m+1}^{n-m} z_{(i)} \right), \quad (11.2)$$

其中 $m$ 和 $z_{(i)}$ 的定义与截尾均值相同 [公式 (11.1)]。在 Python 中，可以轻松使用 `scipy.stats` 和 `scipy.stats.mstats` 中的 `trim_mean()` 和 `winsorize()` 方法分别估计截尾均值和 Winsor 均值（代码清单 11.4 和图 11.3）。

### 尺度的稳健和弱估计量

第 5 章还回顾了分布尺度的主要估计量。较弱的尺度估计量之一是范围（图 11.4）。此外，标准差受异常值存在的影响很大（图 11.4）。第 5 章讨论的另一个尺度估计量是四分位距（IQR；图 11.4）。在这里，我介绍一个额外的稳健尺度估计量，称为“中位数绝对偏差”（MAD），其定义为

$$\mathrm{MAD}(\mathbf{z}) = \mathrm{MAD}(z_1, z_2, \dots, z_n) = \mathrm{Me} \{ |\mathbf{z} - \mathrm{Me}(\mathbf{z})| \}. \quad (11.3)$$

```python
import pandas as pd
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt

my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name =1)
el = 'Pb'
my_sub_dataset = my_dataset[my_dataset.Epoch == 'three-b']
my_sub_dataset = my_sub_dataset.dropna(subset=[el])
a_mean = my_sub_dataset[el].mean()
median = my_sub_dataset[el].median()
range_values = [my_sub_dataset[el].min(), my_sub_dataset[el].max()]
std_dev_values = [a_mean - my_sub_dataset[el].std(), a_mean + my_sub_dataset[el].std()]
IQR_values = [np.percentile(my_sub_dataset[el], 25, interpolation = 'midpoint'), np.percentile(my_sub_dataset[el], 75, interpolation = 'midpoint')]
MADn_values = [median - stats.median_abs_deviation(my_sub_dataset[el], scale='normal'), median + stats.median_abs_deviation(my_sub_dataset[el], scale='normal')]

scales_values = [range_values, std_dev_values, IQR_values, MADn_values]
scale_labels = ['Range', 'Standard Deviation', 'Inter Quartile Range', 'Median Absolute Deviation']
locations = [a_mean, a_mean, median, median]
location_labels = ['Arithmetic Mean', 'Arithmetic Mean', 'Median', 'Median']
binnings = ['auto', np.arange(0,300,5),np.arange(50,150,5),np.arange(50,150,5)]
indexes = [1,2,3,4]

fig = plt.figure(figsize=(8,6))
```



### 11.3 位置与尺度的稳健估计量 191

做出此选择的基本原理在于，数值0.6745是标准正态随机变量的MAD，因此变量 \(N(\mu, \sigma)\) 的 MAD\(_n = \sigma\)。在Python中，使用 `scipy.stats.median_abs_deviation()` 函数可以轻松计算MAD。要计算公式(11.4)定义的MAD\(_n\)，我们需要在调用 *median_abs_deviation()* 函数时，将 *scale* 参数显式设置为'normal'。

## 11.3 位置与尺度的稳健估计量

MAD两次使用了样本中位数，首先用于估计数据集的位置[即 Me(z)]，然后用于计算来自估计位置的绝对残差的样本中位数[即 (|z − Me(z)|)]。为了使MAD与σ具有可比性，定义了归一化MAD (MADn) 为

MADn(z) = MAD(z) / 0.6745 (11.4)

**图11.4** 代码清单11.5的结果

### 位置与尺度的M估计量

Huber (1966) 提出的位置与尺度联合稳健估计量（即“Huber的建议2”）包含求解一个具有两个未知参数 \(\hat{\mu}\) 和 \(\hat{\sigma}\) 的位置-离散模型：

$$\sum_{i=1}^{n} \psi\left(\frac{x_{1}-\hat{\mu}}{\hat{\sigma}}\right)=0,$$

$$\sum_{i=1}^{n} \psi^{2}\left(\frac{x_{1}-\hat{\mu}}{\hat{\sigma}}\right)=(n-1) \beta, \quad(11.5)$$

其中 \(\hat{\mu}\) 和 \(\hat{\sigma}\) 分别是 \(\mu\) 和 \(\sigma\) 的最大似然估计量。在Python中，`statsmodels.robust.scale.Huber()` 函数实现了Huber的建议2。默认情况下，它使用Huber's \(T\) 作为 \(\psi\)，但也可以选择其他的 \(\psi\)（例如，Hampel 17A，Ramsay's Ea等）（参见代码清单11.6和图11.5）。

### 代码清单11.5 尺度的弱估计与稳健估计

```python
25 for scale_values, location, scale_label, location_label, bins, index in
      zip(scales_values, locations, scale_labels, location_labels,
      binnings, indexes):
26     ax = fig.add_subplot(2, 2, index)
27     ax.hist(my_sub_dataset[el], density=True, edgecolor='k', color='#4881
      e9', bins=bins)
28     ax.axvline(location, color='#ff464a', linewidth=1, label=
      location_label)
29     ax.axvline(scale_values[0], color='#ebb60d')
30     ax.axvline(scale_values[1], color='#ebb60d')
31     ax.axvspan(scale_values[0], scale_values[1], alpha=0.1, color='orange
      ', label=scale_label)
32     ax.set_xlabel(el + ' [ppm]')
33     ax.set_ylabel('probability density')
34     ax.set_ylim(0, 0.1)
35     ax.legend(loc = 'upper right')
36 fig.tight_layout()
```

### 代码清单11.6 位置与尺度的M估计量：“Huber的建议2”

```python
1 import pandas as pd
2 import numpy as np
3 import statsmodels.api as st
4 import matplotlib.pyplot as plt
5
6 my_dataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name=1)
7 el = 'Pb'
8
9 my_sub_dataset = my_dataset[my_dataset.Epoch == 'three-b']
10 my_sub_dataset = my_sub_dataset.dropna(subset=[el])
11
12 norms = [st.robust.norms.HuberT(t=1.345), st.robust.norms.Hampel(a=2.0, b=4.0, c=8.0)]
13 loc_labels = [r"Huber's T function", r"Hampel function"]
14 indexes = [1,2]
15
16 fig = plt.figure(figsize=(6,6))
17
18 for norm, loc_label, index in zip(norms, loc_labels, indexes):
19
20     huber_proposal_2 = st.robust.Huber(c= 1.5, norm = norm)
21     h_loc, h_scale = huber_proposal_2(my_sub_dataset[el])
22     ax = fig.add_subplot(2, 1, index)
23     bins = np.arange(50,250,5)
24     ax.hist(my_sub_dataset[el], density = True, edgecolor='k', color='#4881e9', bins=bins)
25     ax.axvline(h_loc, color = '#ff464a', linewidth = 2, label= loc_label + " as $\psi$: location at {:.1f} [ppm]".format(h_loc))
26     ax.axvline(h_loc + h_scale, color = '#ebb60d')
27     ax.axvline(h_loc - h_scale, color = '#ebb60d')
28     ax.axvspan(h_loc + h_scale, h_loc - h_scale, alpha=0.1, color='orange', label="Huber's estimation for the scale: {:.1f} [ppm]".format(h_scale))
29     ax.set_xlabel(el + " [ppm]")
30     ax.set_ylabel('probability density')
31     ax.set_ylim(0, 0.1)
32     ax.legend(loc = 'upper right')
33     ax.annotate('Large outlier at about 800 ppm', (253, 0.04), (230,0.04), ha='right', va='center', size=9, arrowprops=dict(arrowstyle='fancy'))
34 fig.tight_layout()
```

**图11.5** 代码清单11.6的结果

## 11.4 稳健统计在地球化学中的应用

本节回顾了文献[73]关于稳健统计在地球化学中应用的主要结论。例如，Reimann和Filzmoser [73] 声称

> 在区域地球化学和环境调查的大型数据集中，大多数变量既不服从正态分布，也不服从对数正态分布。

即使经过旨在产生正态分布数据集的变换，其中许多数据集仍未接近高斯分布[73]。通常，Reimann和Filzmoser [73] 研究的分布是偏态的，并且包含离群值。Reimann和Filzmoser [73] 总结道，在处理区域地球化学或环境数据时，正态或对数正态分布是例外而非普遍规律。Reimann和Filzmoser [73] 报告的结论对地球化学和环境数据的进一步统计处理具有重大影响，通常需要稳健的方法。

为什么地球化学和环境数据不服从正态分布？Reimann和Filzmoser [73] 认为，地球化学和环境数据具有空间依赖性，而具有空间依赖性的数据通常不服从正态分布。此外，接近检测限的微量元素数据经常被截断，这意味着相当数量的观测值并非由真实的测量值表征[73]。而且，随着元素浓度的降低，分析测定的精度会下降，因此在接近检测限时，数值的精确度会降低[73]。最后，这些数据集经常包含离群值，这可能是由于分析问题，或者由于存在与数据主体不同的其他群体[73]。

**表11.1** 稳健统计在地球化学中的应用。改编自Reimann和Filzmoser [73] 的表3

| 位置 | 建议 | 此处 |
| :--- | :--- | :--- |
| 算术平均值 | 只能在特殊情况下使用 | 是 |
| 几何平均值 | 可以使用，但在某些情况下可能有问题 | 是 |
| 中位数 | 应作为位置估计量的首选 | 是 |
| Hampel 或 Huber 均值 | 可以使用 | 是 |
| **离散度** | **建议** | **此处** |
| 标准差 | 如果数据存在离群值，则不应使用 | 是 |
| Mad (medmed) | 可以使用 | 是 |
| Hinge spread | 可以使用 | 否 |
| Robust spread | 可以使用 | 是 |
| **均值和方差检验** | **建议** | **此处** |
| *t*-检验 | 不应使用 | 否 |
| *F*-检验 | 不应使用 | 否 |
| 箱线图中的凹口 | 可以使用，非常简便快捷 | 是 |
| 非参数检验 | 可以使用 | 是 |
| 稳健检验 | 可以使用 | 否 |
| **多元方法** | **建议** | **此处** |
| 相关分析 | 不应用于原始（未变换）数据 | 是 |
| 回归分析 | 不应用于原始（未变换）数据 | 是 |
| 稳健回归分析 | 可以使用，最好对对数变换后的数据进行 | 否 |
| 非参数回归 | 可以使用，最好对对数变换后的数据进行 | 是 |
| PCA | 对离群观测非常敏感，不应使用 | 否 |
| 稳健PCA | 可以使用，最好对对数变换后的数据进行 | 否 |

表11.1是对Reimann和Filzmoser [73] 表3的修改，列出了常用的统计参数、检验和多元方法，以及它们对于既不服从正态分布也不服从对数正态分布的区域地球化学和环境数据的适用性。

# 第12章
## 机器学习

## 12.1 地质学中的机器学习导论

机器学习（ML）是人工智能（AI）的一个子领域，涉及使用算法和方法来检测大型数据集中的模式，并利用这些模式来预测未来趋势、进行分类或做出其他类型的战略决策[110]。

在过去二十年中，ML领域发展显著，从一种“小众方法”演变为具有广泛科学和商业用途的稳健技术[103]。例如，ML现在被用于语音识别、计算机视觉、机器人控制和自然语言处理等多个领域[103]。原则上，任何由足够大量的输入样本和特征描述的复杂问题都可以通过ML来处理[103]。在过去的十年中，众多研究人员开始研究ML方法在地球科学中的应用[84, 90, 96, 100, 109, 117–120, 129]。本节介绍了Python中ML的基础知识，并重点介绍了一个地球科学领域的案例研究。

ML应用的一个共同特点是，它们不是为了处理先验定义的概念模型而开发的，而是试图通过所谓的学习过程来揭示大型数据集的复杂性[86, 123]。该过程的目标是将经验转化为“专业知识”或“知识”[123]。请注意，这类似于人类如何从过去的经验中学习。

例如，儿童通过观察周围世界开始学习字母表，他们在那里发现声音、书写字母、单词或短语。然后，在学校，他们学习字母表的意义以及如何组合不同的字母。类似地，ML算法的经验就是训练数据，输出则是学习到的专业知识，例如可以执行特定任务的模型[123]。

广义上说，ML中的学习过程可分为两个主要领域：(a) 无监督学习和(b) 监督学习。在无监督学习中，训练数据集由若干个输入向量或数组组成，没有对应的



![](img/b73c199e01551d756634b3f21e677f87_198_0.png)

**图 12.1** 机器学习技术在岩石学和矿物学中应用的工作流程[改编自 [119]]

目标值。相反，在监督学习中，训练数据集是带标签的，这意味着算法通过示例进行学习 [86]。

图 **12.1** 展示了一个流程图（改编自 Petrelli 和 Perugini [119]），描述了机器学习的主要领域（分类、聚类、回归和降维）以及它们在解决典型矿物学和岩石学问题中的可能应用。如图 **12.1** 所示，使用机器学习需要大量的数据（理想情况下超过 50¹）。图 **12.1** 的主要目的是确定哪个机器学习领域最适合处理该问题（分类、聚类、回归或降维）。这个过程涉及对所研究问题性质的一系列选择。

¹ https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html.

## 12.1 机器学习在地质学中的导论

如果问题涉及类别，第一步是在有标签和无标签数据之间进行选择。如果学习数据集是带标签的，那么训练过程是监督的，并将涉及一个“分类”问题 [104]。岩石学中一个分类问题的例子是使用地球化学数据进行岩石构造识别 [119]。如果训练数据集是无标签的，那么问题就是关于“聚类”的 [102]。自 20 世纪 80 年代以来，聚类领域已在岩石学中得到研究 [105]。例如，Le Maitre [105] 讨论了岩石学中聚类的基础。如果不涉及分类，下一步就是确定是否需要预测某个量。如果是，那么我们就处于“回归”领域 [125]。Petrelli 等人 [118] 提供了机器学习回归在岩石学中应用的一个例子。最后，如果我们不预测某个量，那么我们就处于“降维”领域 [106]。降维在例如高维地质数据的可视化背景下特别有用。

## 12.2 Python 中的机器学习

为了介绍机器学习技术在地球科学中的应用，我将使用 Scikit-learn。² Scikit-learn 是一个 Python 库，包含一系列先进的机器学习算法 [116]。该包专注于通过像 Python 这样的通用高级语言将机器学习带给非专业人士 [116]。

Scikit-learn 是一个强大的框架，可用于解决地球科学中聚类、回归、降维和分类领域的问题（图 12.1）。用于开发机器学习应用的其他 Python 库示例包括 TensorFlow、³ Keras⁴ 和 PyTorch。⁵

² https://scikit-learn.org.
³ https://www.tensorflow.org.
⁴ https://keras.io.
⁵ https://pytorch.org.

## 12.3 机器学习在地质学中的案例研究

### 辉石温压计

确定火山管道系统中的喷发前温度和储存深度是岩石学和火山学中的一个基本问题 [93, 121, 122]。迄今为止，地质温度计和压力计的开发基于岩浆系统的热力学表征，这提供了一个稳健的框架，被广泛应用于估计喷发前岩浆温度和储存深度 [108, 112–114, 121, 122]。如 Petrelli 等人 [118] 所述，单斜辉石温度计和压力计的传统校准程序包括五个主要步骤：

1.  识别与熵和体积显著变化相关的化学平衡 [121]；
2.  获取具有已知 $T$ 和 $P$ 的统计上稳健的实验数据集（例如，LEPR 数据集 [98]）；
3.  根据化学分析确定单斜辉石组分；
4.  定义回归程序；
5.  验证模型 [121]。

2020 年，Petrelli 等人 [118] 提出了一种新的机器学习方法，用于根据熔体-单斜辉石和仅单斜辉石的化学成分来获取岩浆温度和储存深度。Petrelli 等人 [118] 提出的机器学习方法基于与经典方法相同的基础，但不依赖于先验定义的模型，从而允许算法识别参与熵和体积变化的元素。但经典方法和机器学习方法之间的主要区别是什么？简而言之，经典方法基于一个简化的热力学框架，该框架提供方程来拟合实验数据（通常使用线性回归）。相反，机器学习方法基于统计关系，这些关系将单斜辉石（或单斜辉石-熔体对）的化学成分变化与目标变量（即 $P$ 和 $T$）联系起来，而不必提供热力学框架。与图 12.1 中报告的工作流程一致，Petrelli 等人 [118] 的研究属于机器学习中的回归领域。

### 用于训练的实验数据集

Petrelli 等人 [118] 用于训练模型的实验数据集由 1403 个实验产生的单斜辉石组成，这些单斜辉石与广泛范围的硅酸盐熔体成分在 0.001–40 kbar 的压力和 952–1883 K 的温度下处于平衡状态。作为输入参数，Petrelli 等人 [118] 使用了熔体（SiO$_2$, TiO$_2$, Al$_2$O$_3$, FeO$_t$, MnO, MgO, CaO, Na$_2$O, K$_2$O, Cr$_2$O$_3$, P$_2$O$_5$, H$_2$O）和单斜辉石（SiO$_2$, TiO$_2$, Al$_2$O$_3$, FeO$_t$, MnO, MgO, CaO, Na$_2$O, K$_2$O, Cr$_2$O$_3$）相的主要元素成分。我们现在使用代码清单 12.1 以及图 12.2 和 12.3 来导入和可视化 Petrelli 等人 [118] 共享的数据集。

```python
1 import numpy as np
2 import pandas as pd
3 import matplotlib.pyplot as plt
4 import seaborn as sns
5 from sklearn.preprocessing import StandardScaler
6 from sklearn.ensemble import ExtraTreesRegressor
7 from sklearn.metrics import mean_squared_error
8 from sklearn.metrics import r2_score
9 
10 # Import The Training Data Set
11 my_training_dataset = pd.read_excel('GlobalDataset_Final_rev9_TrainValidation.xlsx', 
12                                   usecols = "A:M,O:X,Z:AA", skiprows=1, engine='openpyxl')
12 my_training_dataset.columns = [c.replace('.1', 'cpx') for c in my_training_dataset.columns]
13 my_training_dataset = my_training_dataset.fillna(0)
14 
15 train_labels = np.array([my_training_dataset.Sample_ID]).T
16 X0_train = my_training_dataset.iloc[:, 1:23]
17 Y_train = np.array([my_training_dataset.T_K]).T
18 
19 fig = plt.figure(figsize=(8,8))
20 x_labels_melt = [r'SiO$_2$', r'TiO$_2$', r'Al$_2$O$_3$', r'FeO$_t$', r'MnO', r'MgO', r'CaO', r'Na$_2$O', r'K$_2$O', r'Cr$_2$O$_3$', r'P$_2$O$_5$', r'H$_2$O']
21 for i in range(0,12):
22     ax1 = fig.add_subplot(4, 3, i+1)
23     sns.kdeplot(X0_train.iloc[:, i],fill=True, color='k', facecolor='#c7ddf4', ax = ax1)
24     ax1.set_xlabel(x_labels_melt[i] + ' [wt. %] the melt')
25 fig.align_ylabels()
26 fig.tight_layout()
27 
28 fig1 = plt.figure(figsize=(6,8))
29 x_labels_cpx = [r'SiO$_2$', r'TiO$_2$', r'Al$_2$O$_3$', r'FeO$_t$', r'MnO', r'MgO', r'CaO', r'Na$_2$O', r'K$_2$O', r'Cr$_2$O$_3$']
30 for i in range(0,10):
31     ax2 = fig1.add_subplot(5, 2, i+1)
32     sns.kdeplot(X0_train.iloc[:, i+12],fill=True, color='k', facecolor='#c7ddf4', ax = ax2)
33     ax2.set_xlabel(x_labels_cpx[i] + ' [wt. %] in cpx')
34 fig1.align_ylabels()
35 fig1.tight_layout()
```

**代码清单 12.1** 导入并可视化来自 Petrelli 等人 [118] 的训练数据集

### 标准化

标准化的数据集是许多机器学习估计器的共同要求。例如，许多机器学习算法假设所有特征都以零为中心，并且它们的方差处于同一数量级。如果某个特征的方差比其他特征大几个数量级，它可能会发挥主导作用，并阻碍算法正确学习其他特征。

标准化数据集的最简单方法是减去均值并缩放到单位方差（公式 12.1）：

$$ \tilde{x}_e^i = \frac{x_e^i - \mu^e}{\sigma_p^e}, $$ (12.1)



其中 $\tilde{x}_e^i$ 和 $x_e^i$ 分别是变换后和原始的分量，它们属于元素 $e$（即 $SiO_2$、$TiO_2$ 等）化学分析的样本分布，其特征是均值 $\mu^e$ 和标准差 $\sigma_p^e$。

Scikit-learn 在 *sklearn.preprocessing.StandardScaler()* 类中实现了公式 (12.1)，该类提供了一组用于缩放训练数据集和未知样本的方法（即函数）。

此外，scikit-learn 还实现了其他缩放器和转换器。在 scikit-learn 中，缩放器和转换器分别执行线性和非线性变换。例如，*MinMaxScaler()* 将数据集中的所有特征缩放到 0 和 1 之间。表 12.1 总结了 scikit-learn 中可用的主要缩放器和转换器。

*QuantileTransformer()* 提供非线性变换，可以缩小边缘异常值与正常值之间的距离。最后，*PowerTransformer()* 提供非线性变换，将数据映射到正态分布以稳定方差并最小化偏度。

Petrelli 等人 [118] 使用 *StandardScaler()* 处理了数据集。为了更好地理解，请参阅代码清单 12.2 的第 1 行和第 2 行，它展示了如何将 *StandardScaler()* 应用于图 12.2 和图 12.3 中显示的数据。

此外，图 12.4 和图 12.5 分别显示了代码清单 12.2 中实现的 *StandardScaler()* 对熔体和单斜辉石数据处理的结果。所有特征（即每种化学元素的氧化物）都具有零均值和单位方差。请注意，下一节描述并在本节中用作地质学中机器学习代理的基于树的方法并不要求严格标准化。但是，标准化有助于数据可视化，并且在将不同方法应用于同一问题以与对尺度敏感的算法（如支持向量机 [97]）比较性能时非常有用。一般来说，依赖于预测变量之间距离度量的算法需要标准化。

# 12 机器学习

## 12.3 地质学中的机器学习案例研究

```
1 scaler = StandardScaler().fit(X0_train)
2 X_train = scaler.transform(X0_train)
3 
4 fig2 = plt.figure(figsize=(8,8))
5 for i in range(0,12):
6     ax3 = fig2.add_subplot(4, 3, i+1)
7     sns.kdeplot(X_train[:, i], fill=True, color='k',
8                facecolor='#ffdfab', ax = ax3)
9     ax3.set_xlabel('scaled ' + x_labels_melt[i] + ' the melt')
10 fig2.align_ylabels()
11 fig2.tight_layout()
12
13 fig3 = plt.figure(figsize=(6,8))
14 for i in range(0,10):
15     ax4 = fig3.add_subplot(5, 2, i+1)
16     sns.kdeplot(X_train[:, i+12], fill=True, color='k',
17                facecolor='#ffdfab', ax = ax4)
18     ax4.set_xlabel('scaled ' + x_labels_cpx[i] + ' in cpx')
19 fig3.align_ylabels()
20 fig3.tight_layout()
```

**清单 12.2** 将 *StandardScaler()* 应用于图 12.2 和图 12.3 中报告的数据

**表 12.1** Scikit-learn 中的缩放器和转换器。描述摘自 Scikit-learn 的官方文档

| 缩放器 | 描述 |
| --- | --- |
| sklearn.preprocessing.StandardScaler() | 通过移除均值并缩放到单位方差来标准化特征（公式 12.1） |
| sklearn.preprocessing.MinMaxScaler() | 通过缩放每个特征到给定范围来转换特征。默认范围是 [0, 1] |
| sklearn.preprocessing.RobustScaler() | 使用对异常值具有鲁棒性的统计量来缩放特征。此缩放器移除中位数，并根据分位数范围缩放数据。默认分位数范围是四分位距 |
| **转换器** | **描述** |
| sklearn.preprocessing.PowerTransformer() | 按特征应用幂变换，使数据更符合高斯分布。幂变换是一族参数化、单调的变换，使数据更符合高斯分布。在撰写本书时，PowerTransformer 支持 Box-Cox 变换和 Yeo-Johnson 变换 |
| sklearn.preprocessing.QuantileTransformer() | 使用分位数信息转换特征。此方法将特征转换为遵循均匀分布或正态分布。因此，对于给定特征，此变换倾向于分散最频繁的值。它还减少了（边缘）异常值的影响，使其成为一种鲁棒的预处理方案 |

# 训练和测试模型

类似于人类从经验中学习的方式，机器学习算法从数据中学习。缩放后的训练数据集的作用是为机器学习算法提供学习经验。

Petrelli 等人 [118] 评估了多种机器学习方法，以找到研究问题的最佳回归器。根据他们的结果，最佳回归器是单一决策树 [89]、随机森林 [88]、随机梯度提升 [94]、极端随机树 [95] 和 *k* 近邻 [85]。这些回归器是如何工作的？

*单一决策树。* 单一决策树模型 [89] 将特征空间划分为一组区域，然后在每个区域拟合一个简单模型 [128]。要理解决策树模型如何解决回归问题，请考虑 Zhang 和 Haghani [128] 提供的例子，它有一个连续响应变量 *Y* 和两个独立变量 *X*<sub>1</sub> 和 *X*<sub>2</sub>。回归的第一步是将 *X*<sub>1</sub> 和 *X*<sub>2</sub> 定义的空间分成两个区域，并在每个区域中单独建模响应 *Y*（*Y* 的均值）。接下来，过程继续，将每个区域分成两部分，直到满足预定的停止规则。在每次分区期间，通过选择变量和分割点来实现最佳拟合 [128]。单一树算法构成了随机森林、梯度提升回归和极端随机树方法的基础。有关单一决策树模型的更多细节，请参阅 [89]。

*随机森林。* 随机森林算法 [88] 结合了两个成熟的机器学习原理 [128]：Breiman 的“装袋”预测器 [87] 和特征的随机选择 [99]。装袋是一种生成预测器的多个版本并使用这些版本获得聚合预测器的方法 [87]。这些版本是通过对学习集进行自助复制并将其用作新的学习集来创建的 [87]。在随机森林算法中，装袋预测器为基于模型的训练生成多样化的数据子集 [128]。对于样本量为 *n* 的给定训练数据集，装袋通过从原始训练数据集中均匀采样（有放回）生成 *k* 个新的训练集，每个训练集的样本量为 *n* [128]。通过有放回抽样（即自助法），一些观测在生成的样本中出现多次，而其他观测则被排除在样本之外 [128]。

接下来，使用这 $k$ 个新创建的训练集训练 $k$ 个基础模型，并通过平均（用于回归）或多数投票（用于分类）进行组合 [128]。随机森林算法的详细描述可在文献 [88, 111, 128] 中找到。

*梯度提升。* 与装袋预测器不同，提升方法按顺序创建基础模型 [94, 128]。在梯度提升算法中，通过顺序开发多个模型并专注于难以估计的训练案例，预测能力得到逐步提高 [128]。提升过程的一个关键特征是，使用先前基础模型难以估计的示例在训练数据中比正确估计的示例出现得更频繁 [94, 128]。因此，每个后续基础模型都试图减少先前模型产生的错误 [128]。梯度提升算法的详细描述可在 [94, 128] 中找到。

*极端随机树。* 极端随机树算法使用 Geurts 等人 [95] 提出的自顶向下过程构建回归树的集成。与其他基于树的集成方法相比，其两个主要区别是 (1) 它通过选择完全随机的分割点来分割节点，以及 (2) 它使用整个学习样本而不是自助副本来生长树 [95]。它有两个主要参数：在每个节点随机选择的属性数量，以及分割节点的最小样本量 [95]。它使用（完整的）原始学习样本多次运行以生成集成模型 [95]。树的预测结果被聚合以产生最终预测——在分类问题中通过多数投票，在回归问题中通过算术平均 [95]。极端随机树算法的完整描述在 [95] 中给出。

*$k$ 近邻。* $k$ 近邻是一种简单的算法，它收集所有可用案例，并基于相似性估计（如距离函数）预测数值目标 [85]。具体来说，它通常使用 $k$ 个近邻的逆距离加权平均 [85]。每个训练实例的权重可以是均匀的，也可以使用核函数计算，该核函数可能取决于它与测试实例之间的距离（而不是相似性）。请注意，使用单个近邻进行预测只是最近邻的目标值 [85]。欧几里得距离度量通常用于测量两个实例之间的距离。$k$ 近邻算法的详细描述可在 [85] 中找到。

表 12.2 列出了单一决策树 [89]、随机森林 [88]、随机梯度提升 [94]、极端随机树 [95] 和 $k$ 近邻 [85] 的 scikit-learn 实现。

训练和测试过程可以使用 scikit-learn 轻松完成，如代码清单 12.3 所示，其步骤如下：

- 1. 定义并训练算法（在我们的例子中，是极端随机树方法，参见第 2 行和第 5 行）；
- 2. 导入测试数据集，并根据用于训练数据集的规则进行缩放（第 8-17 行）；
- 3. 预测测试数据集（第 20 行）；



## 附录 A
地质学家的 Python 包与资源

Python 是一门广泛使用的编程语言，地球科学领域的开发者们已创建了众多库和包来解决地质学问题。例如，在 Awesome Open Geoscience 代码库$^{1}$以及美国地球物理学会水文学分会学生分会 (AGU-H3S) 的一篇博客文章$^{2}$中，他们列出了许多 Python 项目，并按应用领域进行了分类。此外，题为《Pythonic Geodynamics》（Morra, 2018）的书中也列举了多个将 Python 编程应用于地球动力学建模的实例。最后，您应该关注 Pangeo,$^{3}$ 这是一个由研究人员组成的社区，他们共同致力于开发一个大数据地球科学平台。

### A.1  地质学家的 Python 库
我在本书的代码库$^{4}$中列出了一些为地球科学家开发的 Python 库。

### A.2  地质学家的 Python 学习资源
通过浏览万维网，地质学家可以找到许多优秀的资源来提升他们的 Python 编程知识和能力。例如，科罗拉多大学（博尔德分校）的 Earth Lab$^{5}$ 提供了许多关于将 Python 方法和技术应用于地球科学问题的教程和课程。许多其他大学（例如墨尔本大学$^{6}$、卑尔根大学$^{7}$、马克斯·普朗克气象研究所$^{8}$、澳大利亚国立大学$^{9}$和佩鲁贾大学$^{10}$，仅举几例）也开设了活跃的课程（2021年5月），教授如何将 Python 编程应用于地球科学领域。此外，众多活跃的研究者持续传播优秀材料，以促进地质学家更好地应用高级统计和计算技术。我在本书代码库中提供了一些示例。

Morra, G. (2018). *Pythonic Geodynamics: Implementations for Fast Computing*. Springer International Publishing, ISBN 978-3-319-55682-6.

$^{1}$ https://github.com/softwareunderground/awesome-open-geoscience.
$^{2}$ https://agu-h3s.org/2021/03/29/resources-for-programming-in-hydrology/.
$^{3}$ https://pangeo.io/.
$^{4}$ https://github.com/petrelli-m/python_earth_science_book.
$^{5}$ https://earthlab.colorado.edu.
$^{6}$ https://handbook.unimelb.edu.au/2017/subjects/erth90051.
$^{7}$ https://www.uib.no/en/course/GEOV302.
$^{8}$ https://bit.ly/3xeLAAQ.
$^{9}$ https://programsandcourses.anu.edu.au/2019/course/emsc8033.
$^{10}$ https://www.unipg.it/personale/maurizio.petrelli/en/teaching.

© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021
M. Petrelli, *Introduction to Python in Earth Science Data Analysis*, Springer Textbooks in Earth Sciences, Geography and Environment, https://doi.org/10.1007/978-3-030-78055-5

## 附录 B
面向对象编程简介

### B.1 面向对象编程

**定义：**“面向对象编程 (OOP) 是一种基于对象概念的编程范式，对象可以包含数据和代码。数据以字段（通常称为属性或特性）的形式存在，而代码以过程（通常称为方法）的形式存在。”$^{11}$

OOP 的主要构建块是类和对象。通常，类代表广泛的类别，例如在线商店的商品或共享相似属性的物理对象。从特定类创建的所有对象都共享相同的属性（例如颜色、大小等）。实际上，类是蓝图，而对象包含真实数据，并从类构建而成。从类创建新对象的过程称为“实例化”对象。

例如，我们可以定义一个用于在线商店商品的类，包含以下属性：颜色、大小、描述和价格。然后我们可以实例化多个对象，每个对象都具有特定的颜色、大小、描述和价格。当我们在 Python 中定义一个 DataFrame 或一个 Figure 时，我们就是在使用 *pandas.DataFrame()* 和 *matplotlib.figure.Figure()* 类来创建对象。

类还包含函数，在 OOP 中称为方法。方法在类内部定义，并使用给定对象中包含的数据执行操作或计算。例如，.var() 和 .mean() 是属于 *pandas.DataFrame()* 类的对象可用的方法。

$^{11}$ https://en.wikipedia.org/wiki/Object-oriented_programming.

### B.2 在 Python 中定义类、属性和方法

后跟唯一类名和冒号的 class 语句用于定义一个类。按照惯例，Python 类名以大写单词书写（例如 MyClass）。例如，代码清单 B.1 在导入 NumPy 库（后续类开发中需要）后，定义了一个名为 Circle 的类。

```python
import numpy as np

class Circle:
    # 属性和方法在这里定义
```

**清单 B.1** 在 Python 中定义一个新类

类的属性在名为 \_\_init\_\_() 的方法中定义，该方法可以包含多个参数。然而，第一个参数始终是一个名为“self”的变量。例如，在代码清单 B.2 中，我们为 Circle 类定义了 radius 属性。

```python
import numpy as np

class Circle:

    def __init__(self, radius):
        self.radius = radius
```

**清单 B.2** 为类添加属性

```python
import numpy as np

class Circle:

    def __init__(self, radius):
        self.radius = radius

    # 我的第一个实例方法
    def description(self):
        return "circle with radius equal to {:.2f}".format(self.radius)

    # 我的第二个实例方法
    def area(self):
        return np.pi * self.radius ** 2

    # 我的第三个实例方法
    def circumference(self):
        return 2 * np.pi * self.radius

    # 我的第四个实例方法
    def diameter(self):
        return 2 * self.radius
```

**清单 B.3** 为类添加方法

| 算法 | scikit-learn |
|---|---|
| 单决策树 | class sklearn.tree.DecisionTreeRegressor() |
| 随机森林 | class sklearn.ensemble.RandomForestRegressor() |
| 梯度提升 | class sklearn.ensemble.GradientBoostingRegressor() |
| 极端随机树 | class sklearn.ensemble.ExtraTreesRegressor() |
| $k$-近邻 | class sklearn.neighbors.KNeighborsRegressor() |

4. 选择一个或多个指标来评估结果（第 23 和 24 行）；
5. 评估结果（第 27–33 行），如图 12.6 所示。

```python
# 定义回归器，在我们的例子中是极端随机树回归器
regr = ExtraTreesRegressor(n_estimators=550,
    criterion='mse', max_features=22, random_state=280)  # 固定 random_state 以确保可重复性

# 训练模型
regr.fit(X_train, Y_train.ravel())

# 导入测试数据集
my_test_dataset = pd.read_excel('GlobalDataset_Final_rev9_Test.xlsx', usecols="A:M,O:X,Z:AA", skiprows=1, engine='openpyxl')
my_test_dataset.columns = [c.replace('.1', 'cpx') for c in my_test_dataset.columns]
my_test_dataset = my_test_dataset.fillna(0)

X0_test = my_test_dataset.iloc[:, 1:23]
Y_test = np.array([my_test_dataset.T_K]).T
labels_test = np.array([my_test_dataset.Sample_ID]).T

# 缩放测试数据集
X_test_scaled = scaler.transform(X0_test)

# 对测试数据集进行预测
predicted = regr.predict(X_test_scaled)

# 使用 R2 和 RMSE 评估结果
r2 = r2_score(Y_test, predicted)
rmse = np.sqrt(mean_squared_error(predicted, Y_test))

# 绘制数据
fig, ax = plt.subplots(figsize=(6,6))
ax.plot([1050,1850],[1050,1850], c='#000000', linestyle='--')
ax.scatter(Y_test, predicted, color='#ad1010', edgecolor='#000000', label=r"ExtraTreesRegressor - R$^2$=" + "{:.2f}".format(r2) + " - RMSE=" + "{:.0f}".format(rmse) + " K")
ax.legend()
ax.axis('scaled')
ax.set_xlabel('Expected Temperature values [K]')
ax.set_ylabel('Predicted Temperature values [K]')
```

**清单 12.3** 训练和测试 *ExtraTreesRegressor()* 算法以预测温度

**图 12.6** 代码清单 12.3 的结果



最后，方法是在类内部定义的函数，只能从属于该特定类的对象调用。代码清单 B.3 实现了 *description()*、*area()*、*circumference()* 和 *diameter()* 方法。

代码清单 B.4 展示了如何创建（即实例化）一个名为 *my_Circle* 的新 Circle 对象，打印其描述并计算其面积。

```python
import numpy as np

class Circle:

    def __init__(self, radius):
        self.radius = radius

    # my first Instance method
    def description(self):
        return "circle with radius equal to {:.2f}".format(self.radius)

    # my second instance method
    def area(self):
        return np.pi * self.radius ** 2

    # my second instance method
    def circumference(self):
        return 2 * np.pi * self.radius

    # my third instance method
    def diameter(self):
        return 2 * np.pi


my_Circle = Circle(radius=2)

# Description
print(my_Circle.description())

# Calculate and report the area
my_Area = my_Circle.area()

# Reporting the area of my_Circle
print("The area of a {} is equal to {:.2f}".format(my_Circle.description(), my_Area))
```

**清单 B.4** 实例化 Circle 类的对象并使用其方法（即函数）

## 附录 C
### Matplotlib 面向对象 API

### C.1 Matplotlib 应用程序编程接口

如第 3.1 节所述，使用 Matplotlib 有两种主要的应用程序编程接口（API）：

**面向对象风格：** 使用面向对象风格，你明确定义控制图表内容和美学样式的对象（即图形和坐标轴），并在其上调用方法来创建你的图表。

**pyplot 风格：** 这是 matplotlib 中最简单的绘图方式。使用 pyplot 风格，你依赖 pyplot 自动创建和管理控制图表的对象。你也使用 pyplot 函数进行绘图。

关于使用哪种特定风格，matplotlib 的官方文档指出（2021 年 2 月）：“Matplotlib 的文档和示例同时使用了面向对象和 pyplot 方法（两者同样强大），你可以随意使用其中任何一种（然而，最好选择其中一种并坚持使用，而不是混合使用）。通常，我们建议将 pyplot 限制用于交互式绘图（例如，在 Jupyter notebook 中），而对于非交互式绘图（在旨在作为大型项目一部分重复使用的函数和脚本中），则更推荐使用面向对象风格。”<sup>12</sup>

### C.2 Matplotlib 面向对象 API

如第 1.2 节和附录 B 中所述，当使用面向对象编程范式时，一切都是从类实例化的对象。以下描述摘录并改编自 matplotlib 官方文档<sup>13</sup>：

matplotlib 中控制图表的主要类如下所列。

**Figure（图形）。** Figure 对象嵌入整个图表，并跟踪所有子坐标轴、图形元素（例如，标题、图例等）以及画布。一个 Figure 可以包含任意数量的 Axes，但通常至少包含一个。

**Axes（坐标轴）。** Axes 是你通常在“绘图”时想到的。它是 Figure 中绘制数据的区域。一个给定的 Figure 可以容纳多个 Axes，但一个特定的 Axes 对象只能位于单个 Figure 中。

**Axis（坐标轴）：** Axis 负责设置图形限制、生成刻度（即轴上的标记）和刻度标签（即标记刻度的字符串）。刻度的位置由称为 Locator 的对象决定，刻度标签字符串则由 Formatter 格式化。调整 Locator 和 Formatter 可以非常精细地控制刻度位置和标签。数据限制也可以通过 Axes 的 *Axes.set_xlim()* 和 *axes.Axes.set_ylim()* 方法来控制。每个 Axes 都有一个标题（通过 *set_title()* 设置），一个通过 *set_xlabel()* 设置的 *x* 标签，以及一个通过 *set_ylabel()* 设置的 *y* 标签。请注意，Axes 和 Axis 在 matplotlib 中是两种不同类型的对象。

**Artists（图形元素）：** Artist 是 Figure 中你可以看到的任何对象。Artists 包括 Text 对象、Line2D 对象、集合对象等。当 Figure 被渲染时，所有 Artists 都会被绘制在画布上。

### C.3 使用面向对象风格微调地质图表

使用面向对象风格，我们可以访问 matplotlib 中的任何类。这些类提供了众多属性和方法来微调地质图表。

例如，代码清单 C.1 通过引用官方文档，突出显示了如何进一步个性化我们在本书中开发的地质图表（图 4.2）。进一步微调此图表可提高我们图表的质量。图 C.1 展示了代码清单 C.1 的结果。

```python
import matplotlib.pyplot as plt
import matplotlib as mpl
from matplotlib.ticker import MultipleLocator, FormatStrFormatter, AutoMinorLocator
import pandas as pd
import numpy as np

myDataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx', sheet_name='Supp_traces')

fig, ax = plt.subplots()
# Figure management
# https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.html

# Axes management: https://matplotlib.org/stable/api/axes_api.html

# select your style
# https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html
mpl.style.use('ggplot')

# Make the plot
ax.hist(myDataset.Zr, density=True, bins='auto', color='Tab:blue',
        edgecolor='k', alpha=0.8, label='CFC recent activity')

# Commonly used personalizations
ax.set_xlabel('Zr [ppm]')
ax.set_ylabel('Probability density')
ax.set_title('Zr sample distribution')
ax.set_xlim(-100, 1100)
ax.set_ylim(0, 0.0055)
ax.set_xlabel(r'Zr [$\mu \cdot g^(-1)$]')
ax.set_ylabel('Probability density')
ax.set_xticks(np.arange(0, 1100 + 1, 250))  # adjust the x tick
ax.set_yticks(np.arange(0, 0.0051, .001))  # adjust the y tick

# Major and minor ticks
# https://matplotlib.org/stable/gallery/ticks_and_spines/major_minor_demo.html

ax.xaxis.set_minor_locator(AutoMinorLocator())
ax.tick_params(which='both', width=1)
ax.tick_params(which='major', length=7)
ax.tick_params(which='minor', length=4)

ax.yaxis.set_minor_locator(MultipleLocator(0.0005))
ax.tick_params(which='both', width=1)
ax.tick_params(which='major', length=7)
ax.tick_params(which='minor', length=4)

# Spine management
# https://matplotlib.org/stable/api/spines_api.html

ax.spines["top"].set_color("#363636")
ax.spines["right"].set_color("#363636")
ax.spines["left"].set_color("#363636")
ax.spines["bottom"].set_color("#363636")

# Spine placement
# https://matplotlib.org/stable/gallery/ticks_and_spines/spine_placement_demo.html

# Advanced Annotations
# https://matplotlib.org/stable/tutorials/text/annotations.html#plotting-guide-annotation
ax.annotate("Mean Value",
            xy=(myDataset.Zr.mean(), 0.0026), xycoords='data',
            xytext=(myDataset.Zr.mean() + 250, 0.0035), textcoords='data',
            arrowprops=dict(arrowstyle="fancy",
                            color="0.5",
                            shrinkB=5,
                            connectionstyle="arc3,rad=0.3",
                            ),
            )

ax.annotate("Modal \n value ",
            xy=(294, 0.0045), xycoords='data',
            xytext=(0, 0.005), textcoords='data',
            arrowprops=dict(arrowstyle="fancy",
                            color="0.5",
                            shrinkB=5,
                            connectionstyle="arc3,rad=-0.3",
                            ),
            )

# Legend: https://matplotlib.org/stable/api/legend_api.html
ax.legend(title='My Legend')

fig.tight_layout()
```

**清单 C.1** matplotlib 图表的高级个性化

![](img/b73c199e01551d756634b3f21e677f87_218_0.png)

**图 C.1** 代码清单 C.1 的结果

<sup>12</sup> https://matplotlib.org/stable/tutorials/introductory/usage.html.
<sup>13</sup> https://matplotlib.org.

© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021
M. Petrelli, *Introduction to Python in Earth Science Data Analysis*, Springer Textbooks in Earth Sciences, Geography and Environment, https://doi.org/10.1007/978-3-030-78055-5



## 附录 D：使用 Pandas

### D.1 如何在 Pandas 中执行常见操作

导入 Excel 文件：

```
In [1]: import pandas as pd

In [1]: myDataset = pd.read_excel('Smith_glass_post_NYT_data.xlsx'
    , sheet_name='Supp_traces')
```

导入 .csv 文件：

```
In [1]: import pandas as pd

In [1]: myDataset = MyData = pd.read_csv('DEM.csv')
```

获取列标签：

```
In [3]: myDataset.columns
Out[3]: Index(['Analysis no.', 'Strat. Pos.', 'Eruption', 'controlcode', 'Sample',
        'Epoch', 'Crater size', 'Date of analysis', 'Si/bulk cps',
        'SiO2* (EMP)', 'Sc', 'Rb', 'Sr', 'Y', 'Zr', 'Nb', 'Cs', 'Ba',
        'La', 'Ce', 'Pr', 'Nd', 'Sm', 'Eu', 'Gd', 'Tb', 'Dy', 'Ho',
        'Er', 'Tm', 'Yb', 'Lu', 'Hf', 'Ta', 'Pb', 'Th', 'U'],
       dtype='object')
```

获取 DataFrame 的形状（即行数和列数）：

```
In [4]: myDataset.shape
Out[4]: (370, 37)
```

选择单列：

```
In[5]: myDataset['Rb']
Out[5]:
0 355.617073
1 367.233701
2 293.320592
3 344.871192
4 352.352196
...
365 358.479709
366 405.655463
367 328.080366
368 333.859656
369 351.240272
Name: Rb, Length: 370, dtype: float64
```

或

```
In[6]: myDataset.Rb
Out[6]:
0 355.617073
1 367.233701
2 293.320592
3 344.871192
4 352.352196
...
365 358.479709
366 405.655463
367 328.080366
368 333.859656
369 351.240272
Name: Rb, Length: 370, dtype: float64
```

选择整个 DataFrame 的前两行：

```
In[7]: myDataset[0:2]
Out[7]:
Analysis no. ... Pb Th U
0 ... 60.930984 35.016435 9.203411
1 ... 59.892427 34.462577 10.459280
[2 rows x 37 columns]
```

选择单列的前四行：

```
In[8]: myDataset['Rb'][0:4]
Out[8]:
0 355.617073
1 367.233701
2 293.320592
3 344.871192
Name: Rb, dtype: float64
```

将单列的前四行转换为 NumPy 数组：

```
Out[9]: myDataset.Rb[0:4].to_numpy()
Out[9]: array([355.61707274, 367.23370121, 293.32059158, 344.87119168])
```

选择单个单元格：

```
In[10]: myDataset['Rb'][4]
Out[10]: 352.3521959503882
```

或使用行和列索引（注意行和列的顺序与上一个示例相反）：

```
In[11]: myDataset.iloc[4,11]
Out[11]: 352.3521959503882
```

排序：

```
In[12]: myDataset.sort_values(by='SiO2* (EMP)', ascending=False)
Out[12]:
Analysis no.  ...  SiO2* (EMP)  ...   Th         U
228           ...  62.410000    ...  56.114101 15.548608
236           ...  62.410000    ...  47.402098 12.345041
...           ...  ...         ...  ...        ...
304           ...  54.425402    ...  16.539421 5.256582
318           ...  54.425402    ...  16.539421 5.256582
[370 rows x 37 columns]
```

筛选：

(1) 定义一个子 DataFrame，包含所有锆含量高于 400 的样本

```
In[13]: myDataset1 = myDataset[myDataset.Zr > 400]
```

(2) 定义一个子 DataFrame，包含所有锆含量在 400 到 450 之间的样本

```
In[14]: myDataset2 = myDataset[((myDataset.Zr > 400)&(myDataset.Zr < 500))]
```

处理缺失数据：

(1) 删除任何有缺失数据的行

```
In[15]: myDataset3 = myDataset.dropna(how='any')
In[16]: myDataset.shape
Out[16]: (370, 37) <- 原始数据集
In[17]: myDataset3.shape
Out[17]: (366, 37) <- 有 4 个样本包含缺失数据
```

(2) 用固定值（例如 5）替换缺失数据

```
In[18]: myDataset4 = myDataset.fillna(value=5)
```

## 延伸阅读

### 第一部分：面向地质学家的 Python 入门指南

- 1. Beazley D, Jones B (2013) Python Cookbook. O’Reilly Media, Inc
- 2. Bisong E (2019) Matplotlib and Seaborn. In: Building machine learning and deep learning models on google cloud platform, pp 151–165. Apress
- 3. Bressert E (2012) SciPy and NumPy: an overview for developers. O’Reilly Media, Inc
- 4. Chen DY (2017) Pandas for everyone: Python data analysis. Addison-Wesley Professional
- 5. Dowek G, Lévy J-J (2011) Introduction to the theory of programming languages. Springer, London. [https://doi.org/10.1007/978-0-85729-076-2](https://doi.org/10.1007/978-0-85729-076-2)
- 6. Downey A (2016) Think Python. O’Reilly Media, Inc
- 7. Gabrielli M, Martini S (2010) Programming languages: principles and paradigms. Springer, London. [https://doi.org/10.1007/978-1-84882-914-5](https://doi.org/10.1007/978-1-84882-914-5)
- 8. Hunt J (2019) A beginners guide to Python 3 programming. Springer International Publishing. [https://doi.org/10.1007/978-3-030-20290-3](https://doi.org/10.1007/978-3-030-20290-3)
- 9. Lubanovic B (2019) Introducing Python: modern computing in simple packages. O’Reilly Media, Inc
- 10. Matthes E (2019) Python crash course: a hands-on, project-based introduction to programming. No Starch Press
- 11. McKinney W (2017) Python for Data Analysis, 2nd Edition [Book]. O’Reilly Media, Inc
- 12. Meurer A, Smith CP, Paprocki M, Čertík O, Kirpichev SB, Rocklin M, Kumar A, Ivanov S, Moore JK, Singh S, Rathnayake T, Vig S, Granger BE, Muller RP, Bonazzi F, Gupta H, Vats S, Johansson F, Pedregosa F, Scopatz A (2017) SymPy: symbolic computing in Python. PeerJ Comput Scie 3:e103. [https://doi.org/10.7717/peerj-cs.103](https://doi.org/10.7717/peerj-cs.103)
- 13. Paper D (2020) Hands-on Scikit-Learn for machine learning applications. Apress. [https://doi.org/10.1007/978-1-4842-5373-1](https://doi.org/10.1007/978-1-4842-5373-1)
- 14. Rollinson H (1993) Using geochemical data: evaluation. Presentation, Routledge, Interpretation. Routledge
- 15. Rossant C (2018) IPython Cookbook, 2nd edn. Packt Publishing
- 16. Smith V, Ischia R, Pearce N (2011) Tephrostratigraphy and glass compositions of post-15 kyr Campi Flegrei eruptions: implications for eruption history and chronostratigraphic markers. Quat Sci Revi 30(25–26):3638–3660. [https://doi.org/10.1016/J.QUASCIREV.2011.07.012](https://doi.org/10.1016/J.QUASCIREV.2011.07.012)
- 17. Sweigart A (2019) Automate the boring stuff with Python: practical programming for total beginners. No Starch Press
- 18. Turbak FA, Gifford DK (2008) Design concepts in programming languages. MIT Press
- 19. Van Roy P, Haridi S (2004) Concepts, techniques, and models of computer programming. MIT Press

### 第二部分：描述地质数据

- 20. Blundy J, Wood B (1994) Prediction of crystal-melt partition coefficients from elastic moduli. Nature 372(6505):452–454. https://doi.org/10.1038/372452a0
- 21. Blundy J, Wood B (2003) Partitioning of trace elements between crystals and melts. Earth Planet Sci Lett 210:383–397
- 22. Branch MA, Coleman TF, Li Y (1999) A subspace, interior, and conjugate gradient method for large-scale bound-constrained minimization problems. SIAM J Sci Comput 21(1):1–23. https://doi.org/10.1137/S1064827595289108
- 23. Chatterjee S, Hadi AS (2013) Regression analysis by example, 5th Edn. Wiley
- 24. Healy K (2019) Data visualization: a practical introduction. Princeton University Press
- 25. Heumann C, Schomaker M, Shalabh (2017) Introduction to statistics and data analysis: With exercises, solutions and applications in R. Springer International Publishing. https://doi.org/10.1007/978-3-319-46162-5
- 26. Holcomb ZC (1998) Fundamentals of descriptive statistics, 1st Edn. Routledge
- 27. Kopka H, Daly PW (2003) Guide to LaTeX. Addison-Wesley Professional
- 28. Lamport L (1994) LaTeX: a document preparation system. Addison Wesley
- 29. Meltzer A, Kessel R (2020) Modelling garnet-fluid partitioning in H2O-bearing systems: a preliminary statistical attempt to extend the crystal lattice-strain theory to hydrous systems. Contrib. Mineral. Petrol. 175(8):80. https://doi.org/10.1007/s00410-020-01719-8
- 30. Mittelbach F, Goossens M, Braams J, Carlisle D, Rowley C (2004) The LaTeX Companion, 2nd edn. Addison-Wesley Professional
- 31. Montgomery DC, Peck EA, Geoffrey Vining G (2012) Introduction to linear regression analysis. Wiley
- 32. Moré JJ (1978) The Levenberg–Marquardt algorithm: implementation and theory. In G Watson (ed), Numerical analysis. lecture notes in mathematics, pp 105–116. Springer, Berlin, Heidelberg. https://doi.org/10.1007/BFb0067700
- 33. Motulsky H, Christopoulos A (2004) Fitting models to biological data using linear and nonlinear regression: a practical guide to curve fitting. Oxford University Press
- 34. Olson DL, Lauhoff G (2019) Descriptive data mining. Springer, Singapore. https://doi.org/10.1007/978-981-13-7181-3
- 35. Ross SM (2017) Introductory statistics, 4th edn. Academic Press
- 36. Seber GAF, Wild CJ (1989). Nonlinear regression. Wiley
- 37. Tufte E (2001) The visual display of quantitative information, 2nd edn. Graphics Press
- 38. Voglis C, Lagaris IE (2004) A rectangular trust region dogleg approach for unconstrained and bound constrained nonlinear optimization. In: Simos T, Maroulis G (eds), Wseas international conference on applied mathematics, corfu, greece, pp 562–565. Taylor, Francis Inc. https://doi.org/10.1201/9780429081385-138



## 第三部分：地质学中的积分与微分方程

39. Agarwal RP, O'Regan D (2008) 常微分方程导论。Springer
40. Anderson DL (1989) 地球理论。Blackwell Scientific Publications
41. Atkinson KE, Han W, Stewart D (2009) 常微分方程的数值解。Wiley
42. Burd A (2019) 地球与环境科学中的数学方法。Cambridge University Press
43. Costa F, Chakraborty S, Dohmen R (2003) 微量元素与主量元素之间的扩散耦合，以及利用斜长石计算岩浆滞留时间的模型。Geochimica et Cosmochimica Acta 67(12):2189–2200. https://doi.org/10.1016/S0016-7037(02)01345-5
44. Costa F, Shea T, Ubide T (2020) 扩散年代学与岩浆过程的时间尺度。Nat Rev Earth Environ 1(4):201–214. https://doi.org/10.1038/s43017-020-0038-x
45. Crank J (1975) 扩散数学，第二版。Clarendon Press
46. Dziewonski AM, Anderson DL (1981) 初步参考地球模型。Phys Earth Planet Inter 25(4):297–356. https://doi.org/10.1016/0031-9201(81)90046-7
47. Fick A (1855) 论扩散。Annalen der Physik und Chemie 170(1):59–86. https://doi.org/10.1002/andp.18551700105
48. Griffiths DF, Higham DJ (2010) 常微分方程的数值方法。Springer, London
49. King D, Billingham J, Otto SR (2003) 微分方程。线性、非线性、常微分、偏微分。Cambridge University Press
50. Li Z, Qiao Z, Tang T (2017) 微分方程的数值解。Cambridge Univ Press. https://doi.org/10.1017/9781316678725
51. Linge S, Langtangen HP (2017) 偏微分方程的有限差分计算，第一版。Springer International Publishing. https://doi.org/10.1007/978-3-319-55456-3
52. Mazumder S (2015) 偏微分方程的数值方法：有限差分与有限体积法。Academic Press
53. Moore A, Coogan L, Costa F, Perfit M (2014) 2005-2006年东太平洋海隆9°50′ N喷发前数周的原始岩浆补给与晶粥解聚。Earth Planet Sci Lett 403:15–26. https://doi.org/10.1016/J.EPSL.2014.06.015
54. Morton KW, Mayers DF (2005) 偏微分方程的数值解。Cambridge Univ Press. https://doi.org/10.1017/CBO9780511812248
55. Paul A, Laurila T, Vuorinen V, Divinski SV (2014) 固体中的热力学、扩散与柯肯达尔效应。Springer Int Publ. https://doi.org/10.1007/978-3-319-07461-0
56. Poirier J (2000) 地球内部物理导论，第二版。Cambridge University Press
57. Priestley H (1997) 积分导论。Oxford University Press
58. Slavinić P, Cvetković Marko (2016) 碳氢化合物勘探中地下构造和圈闭的体积计算——数值积分与基于单元的模型比较。Open Geosci 8(1). https://doi.org/10.1515/geo-2016-0003
59. Strang G, Herman E, OpenStax College, Open Textbook Library (2016) 微积分。第一卷。OpenStax—Rice University
60. Zill D (2012) 带建模应用的微分方程初级课程。Cengage Learning, Inc

## 第四部分：概率密度函数与误差分析

61. Agterberg F (2018) 金属矿床区域及全球规模-频率分布的统计建模。数学地球科学手册，第505–523页。Springer
62. Ahrens LH (1953) 地球化学基本定律。Nature 172(4390):1148. https://doi.org/10.1038/1721148a0
63. Ballio F, Guadagnini A (2004) 地下水文学中数值蒙特卡洛模拟的收敛性评估。Water Res Res 40(4):4603. https://doi.org/10.1029/2003WR002876
64. Barbu A, Zhu S-C (2020) 蒙特卡洛方法，第一版。Springer Nature. Davies J, Marzoli A, Bertrand H, Youbi N, Ernesto M, Schaltegger U (2017) 三叠纪末大灭绝由CAMP侵入活动引发。Nat Commun 8(1):15596. https://doi.org/10.1038/ncomms15596
65. Everitt B (2006) 剑桥统计学辞典，第三版。Cambridge University Press
66. Gramacki A (2018) 非参数核密度估计及其计算方面，第37卷。Springer International Publishing
67. Haramoto H, Matsumoto M, L'Ecuyer P (2008) 多项式空间中线性递归的快速跳跃算法。序列及其应用—seta 2008，第290–298页。Springer
68. Hughes I, Hase T (2010) 测量及其不确定性：现代误差分析实用指南。Oxford University Press
69. Johnston D (2018) 随机数生成器——原理与实践：工程师和程序员指南。Walter de Gruyter GmbH
70. Liu SA, Wu H, Shen SZ, Jiang G, Zhang S, Lv Y, Zhang H, Li S (2017) 锌同位素证据表明二叠纪末大灭绝前岩浆活动剧烈。Geology 45(4):343–346. https://doi.org/10.1130/G38644.1
71. O'Neill ME (2014) PCG：一族简单、快速、空间高效、统计学上良好的随机数生成算法。www.pcg-random.org
72. Puetz SJ (2018) 全球U-Pb年龄关系型数据库。Geosci Front 9(3):877–891. https://doi.org/10.1016/j.gsf.2017.12.004
73. Reimann C, Filzmoser P (2000) 地球化学中正态与对数正态数据分布：一个迷思的终结。对地球化学和环境数据统计处理的影响。Environ Geol 39(9):1001–1014. https://doi.org/10.1007/s002549900081
74. Rocholl A (1998) 微束参考物质的主量和微量元素成分及均质性：玄武岩玻璃USGS BCR-2G。Geostand Geoanal Res 22(1):33–45. https://doi.org/10.1111/j.1751-908X.1998.tb00543.x
75. Salmon JK, Moraes MA, Dror RO, Shaw DE (2011) 并行随机数：像1、2、3一样简单。见：SC '11：2011年高性能计算、网络、存储和分析国际会议论文集，第1–12页。https://doi.org/10.1145/2063384.2063405
76. Schwartz LM (1975) 蒙特卡洛模拟中的随机误差传播。Anal Chem 47(6):963–964. https://doi.org/10.1021/ac60356a027
77. Silverman BW (1998) 统计与数据分析的密度估计。Hall/CRC, Chapman
78. Taylor JR (1997) 误差分析导论：物理测量中的不确定性研究，第二版。University Science Books
79. Tegner C, Marzoli A, McDonald I, Youbi N, Lindström S (2020) 铂族元素将三叠纪末大灭绝与中大西洋火成岩省联系起来。Sci Rep 10(1):1–8. https://doi.org/10.1038/s41598-020-60483-8
80. Tobutt DC (1982) 边坡稳定性的蒙特卡洛模拟方法。Comput Geosci 8(2):199–208. https://doi.org/10.1016/0098-3004(82)90021-8
81. Troyan V, Kiselev Y (2010) 地球物理数据处理的统计方法。World Scientific Publishing Company
82. Ulianov A, Müntener O, Schaltegger U (2015) ICPMS信号作为泊松过程：基本概念回顾。J Anal Atom Spectr 30(6):1297–1321. https://doi.org/10.1039/C4JA00319E
83. Wang Z, Yin Z, Caers J, Zuo R (2020) 基于蒙特卡洛的矿产远景图风险回报分析框架。Geosci Front 11(6):2297–2308. https://doi.org/10.1016/j.gsf.2020.02.010

## 第五部分：稳健统计与机器学习

- 84. Abedi M, Norouzi G-H, Bahroudi A (2012) 用于矿产远景区多分类的支持向量机。Comput Geosci 46:272–283. https://doi.org/10.1016/j.cageo.2011.12.014
85. Bentley JL (1975) 用于关联搜索的多维二叉搜索树。Commun ACM 18(9):509–517. https://doi.org/10.1145/361002.361007
86. Bishop C (2006) 模式识别与机器学习。Springer
87. Breiman L (1996) Bagging预测器。Mach Learn 24(2):123–140. https://doi.org/10.1023/A:1018054314350
88. Breiman L (2001) 随机森林。Mach Learn 45(1):5–32. https://doi.org/10.1023/A:1010933404324
89. Breiman L, Friedman JH, Olshen RA, Stone CJ (2017) 分类与回归树。CRC Press. https://doi.org/10.1201/9781315139470
90. Cannata A, Montalto P, Aliotta M, Cassisi C, Pulvirenti A, Privitera E, Patanè D (2011) 使用模式识别技术对埃特纳火山次声事件进行聚类和分类。Geophys J Int 185(1):253–264. https://doi.org/10.1111/j.1365-246X.2011.04951.x
91. D’Agostino R, Pearson ES (1973) 正态性偏离检验。Biometrika 60:613–622
92. D’Agostino RB (1971) 适用于中等和大样本量的正态性综合检验。Biometrika 58:341–348
93. Devine JD, Murphy MD, Rutherford MJ, Barclay J, Sparks RSJ, Carroll MR, Young SR, Gardner IE (1998) 蒙特塞拉特岛苏弗里耶尔火山喷发安山岩岩浆的喷发前压力-温度条件及近期再加热的岩石学证据。Geophys Res Lett 25(19):3669–3672. https://doi.org/10.1029/98GL01330
94. Friedman JH (2002) 随机梯度提升。Comput Stat Data Anal 38(4):367–378. https://doi.org/10.1016/S0167-9473(01)00065-2
95. Geurts P, Ernst D, Wehenkel L (2006) 极端随机树。Mach Learn 63(1):3–42. https://doi.org/10.1007/s10994-006-6226-1
96. Goldstein E, Coco G (2014) 沉降速度预测的机器学习方法。Water Res Res 50(4):3595–3601. https://doi.org/10.1002/2013WR015116
97. Hearst MA, Dumais ST, Osuna E, Platt J, Schölkopf B (1998) 支持向量机。IEEE Intell Syst Appl 13(4):18–28. https://doi.org/10.1109/5254.708428
98. Hirschschmann MM, Ghiorso MS, Davis FA, Gordon SM, Mukherjee S, Grove TL, Krawczynski M, Medard E, Till CB, Medard E, Till CB (2008) 实验相关系数据库：用于实验岩浆相平衡数据的数据库和网络门户。Geochem Geophys Geosyst 9(3), n/a-n/a. https://doi.org/10.1029/2007GC001894
99. Ho T (1998) 用于构建决策森林的随机子空间方法。IEEE Trans Patt Anal Mach Intell 20(8):832–844. https://doi.org/10.1109/34.709601
100. Huang C, Davis L, Townshend J (2002) 支持向量机用于土地覆盖分类的评估。Int J Remote Sens 23(4):725–749. https://doi.org/10.1080/01431160110040323
101. Huber PJ, Ronchetti EM (2009) 稳健统计，第二版。Wiley
102. Jain A, Murty M, Flynn P (1999) 数据聚类：综述。ACM Comput Surv 31(3):264–323. https://doi.org/10.1145/331499.331504
103. Jordan M, Mitchell T (2015) 机器学习：趋势、观点与前景。Science 349(6245):255–260. https://doi.org/10.1126/science.aaa8415



进一步阅读

- 104. Kotsiantis S (2007) 监督式机器学习：分类技术综述。Informatica (Ljubljana) 31(3):249–268
- 105. Le Maitre R (1982) 数值岩石学。Elsevier
- 106. Lee J, Verleysen M (2009) 降维质量评估：基于排名的标准。Neurocomputing 72(7–9):1431–1443. https://doi.org/10.1016/j.neucom.2008.12.017
- 107. Maronna RA, Martin RD, Yohai VJ (2006) 稳健统计：理论与方法，第二版。Wiley. https://doi.org/10.1002/0470010940
- 108. Masotti M, Mollo S, Freda C, Gaeta M, Moore G (2013) 针对碱性分异岩浆的单斜辉石-液相温度计和压力计。Contribut Mineral Petrol 166(6):1545–1561. https://doi.org/10.1007/s00410-013-0927-9
- 109. Masotti M, Falsaperla S, Langer H, Spampinato S, Campanini R (2006) 支持向量机在意大利埃特纳火山颤动分类中的应用。Geophys Res Lett 33(20). https://doi.org/10.1029/2006GL027441
- 110. Murphy K (2012) 机器学习。MIT Press
- 111. Natekin A, Knoll A (2013) 梯度提升机器：教程。Front Neurorobot 7:21. https://doi.org/10.3389/fnbot.2013.00021
- 112. Neave DA, Bali E, Guðfinnsson GH, Halldórsson SA, Kahl M, Schmidt AS, Holtz F (2019) 天然与实验拉斑玄武岩中的单斜辉石-液相平衡与地质温压计：2014–2015年冰岛Holuhraun火山喷发。J Petrol 60(8):1653–1680. https://doi.org/10.1093/petrology/egz042
- 113. Nimis P (1995) 基于晶体结构建模的玄武岩系统单斜辉石地质压力计。Contribut Mineral Petrol 121(2):115–125. https://doi.org/10.1007/s004100050093
- 114. Nimis P, Ulmer P (1998) 岩浆岩单斜辉石地质压力计 第一部分：适用于无水和含水、基性和超基性系统的扩展结构压力计。Contribut Mineral Petrol 133(1–2):122–135. https://doi.org/10.1007/s004100050042
- 115. Pauletta PN (1992) 概率图与现代统计软件。见：Page C, LePage R (编) 计算科学与统计。Springer, New York, pp 489–491
- 116. Pedregosa F, Varoquaux GG, Gramfort A, Michel V, Thirion B, Grisel O, Blondel M, Prettenhofer P, Weiss R, Dubourg V, Vanderplas J, Passos A, Cournapeau D, Brucher M, Perrot M, Duchesnay É (2011) Scikit-learn：Python中的机器学习。J Mach Learn Res 12(85):2825–2830
- 117. Petrelli M, Bizzarri R, Morgavi D, Baldanza A, Perugini D (2017) 结合机器学习技术、微量分析和大型地球化学数据集，用于复杂火山地区的火山灰年代学研究：意大利中部更新世岩浆活动的新年龄限制。Quat Geochronol 40:33–44. https://doi.org/10.1016/j.quageo.2016.12.003
- 118. Petrelli M, Caricchi L, Perugini D (2020) 机器学习温压计：应用于含单斜辉石岩浆。J Geophys Res: Solid Earth 125(9). https://doi.org/10.1029/2020JB020130
- 119. Petrelli M, Perugini D (2016) 通过机器学习解决岩石学问题：利用地球化学和同位素数据进行构造判别的研究案例。Contribut Mineral Petrol 171(10). https://doi.org/10.1007/s00410-016-1292-2
- 120. Petrelli M, Perugini D, Moroni B, Poli G (2003) 使用自组织映射和模糊逻辑从古建筑确定石灰华来源。Appl Artif Intell 17(8–9):885–900. https://doi.org/10.1080/0883951073187251
- 121. Putirka K (2008) 矿物、包裹体和火山过程导论。Rev Mineral Geochem 69:1–8. https://doi.org/10.2138/rmg.2008.69.1
- 122. Putirka K, Mikaelian H, Ryerson F, Shaw H (2003) 针对基性、演化和含挥发分熔岩成分的新单斜辉石-液相温压计，并应用于来自西藏和爱达荷州斯内克河平原的熔岩。Am Mineral 88(10):1542–1554. https://doi.org/10.2138/am-2003-1017
- 123. Shai S.-S., Shai B.-D (2013) 理解机器学习：从理论到算法，卷9781107057。Cambridge University Press. https://doi.org/10.1017/CBO9781107298019
- 124. Shapiro SS, Wilk MB (1965) 正态性方差分析检验（完全样本）。Biometrika 52(3/4):591. https://doi.org/10.2307/2333709
- 125. Smola A, Schölkopf B (2004) 支持向量回归教程。Stat Comput 14(3):199–222. https://doi.org/10.1023/B:STCO.0000035301.49549.88
- 126. Stephens MA (1974) 拟合优度的EDF统计及一些比较。J Am Stat Assoc 69:730–737
- 127. Thode HC (2002) 正态性检验。CRC Press
- 128. Zhang Y, Haghani A (2015) 一种用于改善行程时间预测的梯度提升方法。Transport Res Part C: Emerg Technol 58:308–324. https://doi.org/10.1016/j.trc.2015.02.019
- 129. Zuo R, Carranza E (2011) 支持向量机：用于矿产远景填图的工具。Comput Geosci 37(12):1967–1975. https://doi.org/10.1016/j.cageo.2010.09.014
