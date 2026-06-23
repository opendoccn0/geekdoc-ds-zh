
![](img/cover.jpg)

![img](img/cover.jpg)

# 面向初学者的数据科学 Python

使用 Matplotlib、Numpy 和 Pandas 进行数据操作的完整指南

Brian Brock

**版权所有 © 2023 Brian Brock- 保留所有权利**。

未经作者书面许可，不得以任何形式或任何方式（电子、机械、影印、录音和扫描）复制、存储在检索系统中或传播本出版物的任何部分

## 目录

引言

第 1 章

什么是数据科学？

数据科学如何运作？

用于数据科学的 Python

第 2 章

Python | Pandas DataFrame

第 3 章

Python 中的 NumPy

第 4 章

Python | Matplotlib 简介

第 5 章

在 Python 中获取输入

Python input 函数如何工作

在 Python 和其他语言中，如何

为变量赋值 87

第 6 章

数据类型

第 7 章

Python 集合

创建集合

第 8 章

Python 中的控制流

第 9 章

Python 函数

第 10 章

如何使用 Python 创建和操作 SQL 数据库

Python 与 SQL：为什么？

第 11 章

数据科学中的伦理以及数据的正确隐私和使用

描述伦理。

为什么伦理在数据科学中至关重要？

# 引言

在一个数据驱动的世界里，组织处理着 PB 和 EB 级的数据，大数据时代随着其存储需求的扩大而开始。在 2010 年之前，数据存储对许多企业来说是一个关键挑战和担忧的根源。一旦存储不再是问题，得益于`Hadoop`等框架，数据处理成为了焦点。在这种情况下，数据科学至关重要。近年来，其发展在许多方面加速，因此，如果我们想为未来做好准备，我们必须理解它以及我们如何为其做出贡献。

`Python`是一种高级、开源、解释型语言，为面向对象编程提供了一种极好的方法。数据科学家认为，它是各种项目和应用程序的最佳语言之一。使用`Python`处理数学、统计和科学函数轻而易举。它为处理数据科学应用程序提供了顶级的库。`Python`是一种强大的语言，可用于自定义其他程序的界面。

# 第 1 章

## 什么是数据科学？

数据科学结合了各种工具、算法和机器学习原理。从最基本的形式来看，它是利用业务、编程和分析技能从结构化或非结构化数据中提取有价值的信息或见解。它是一个包含算术、统计学、计算机科学等多个组成部分的领域。数据科学家是在各自领域表现出色，并对其希望从事的行业有透彻理解的人。虽然不简单，但也不是不可能。所有建模活动，包括概念化、开发和实施，都必须以数据为起点。未来数据科学家的职位广告将非常受欢迎。考虑到这一点，准备好调整自己以适应这个社会。

### 数据科学如何运作？

数据科学不是一个可以快速学习然后我们就可以自称数据科学家的单一步骤过程。它经历几个阶段，每个组成部分都至关重要。要达到顶峰，必须始终遵循正确的程序。每个行动都有价值，并在你的模型中被考虑在内。系好安全带，准备好了解这些过程。

• **问题陈述：** 数据科学与其他类型的工作没有什么不同，没有动机就无法开始。准确而清晰地陈述或创建你的问题陈述至关重要。你的陈述决定了你的整个模型将运行得多么好。这被许多科学家视为数据科学中最关键和最重要的里程碑。所以一定要明确你的问题以及它将如何使公司或任何其他群体受益。

• **数据收集：** 定义问题陈述之后的下一个逻辑步骤是寻找你的模型可能需要的数据。进行彻底的研究并收集你所需的所有信息。数据可以以结构化和非结构化的形式存在。它可能呈现多种形式，包括电影、电子表格、带代码的表格等。你必须汇编所有这些来源。

• **数据清洗：** 接下来是清洗，因为你已经确定了动机并收集了数据。确实如此！对于数据科学家来说，清洗数据是他们最喜欢的任务。数据清洗的目标是消除数据集中的重复、冗余和缺失数据。借助`Python`或`R`编程，有许多工具可以完成此任务。选择哪一个完全取决于你。关于选择哪个，不同的科学家有不同的意见。在涉及统计部分时，选择`R`而不是`Python`，因为它可以访问超过 12,000 个包。使用`Python`是因为它快速、易于访问，并且允许我们借助各种包完成与`R`相同的任务。

• **数据分析和探索：** 是时候发挥你内心的福尔摩斯了，因为这是最重要的数据科学任务之一。数据分析涉及寻找隐藏的模式、观察行为、展示一个变量相对于其他变量的影响，并得出结论。借助使用库和任何编程语言创建的各种图表，我们可以探索数据。与`Python`中的`Matplotlib`相比，`R`中的`GGplot`是最著名的模型之一。

• **数据建模：** 一旦你的数据可视化研究完成，你必须开始创建一个假设模型，以便将来做出准确的预测。在这里，你必须选择一个最适合你模型的可靠算法。算法有多种类型，包括`SVMs`（支持向量机）、聚类、回归和分类。你可以使用机器学习算法作为你的模型。你的模型使用训练数据进行训练，然后使用测试数据进行测试。有多种方法可以做到这一点。其中之一是`K-fold`方法，其中你的整个数据集被分为训练数据和测试数据。你的模型基于这些基础进行训练。



• **实现与优化：** 你仔细遵循了每一条指令，创建了你认为最精确的模型。然而，你如何评估你的模型表现如何？这就引出了优化的作用。通过检查数据的准确性，你可以对其进行评估并确定其运行效果。总而言之，你评估数据模型的有效性，并尝试对其进行优化以实现更精确的预测。部署是启动你的模型并让其他人从中受益的行为。你也可以向企业和个人征求反馈，以了解他们的需求并改进你的概念。

## 给数据科学新生的建议

• **好奇心：** 没有好奇心，将很难决定如何使用这些事实。

• **判断力：** 如果你对情况没有先入为主的看法，你将不知从何入手。

• **善于辩论：** 这是因为如果你能够辩论并提出一个论点，至少你可以开始。然后，你可以根据从数据中学到的东西来调整你的假设。

## 数据科学的 Python

Python 是一种高级、开源、解释型语言，提供了一种出色的面向对象编程方法。数据科学家将其视为各种项目和应用的最佳语言之一。Python 在处理数学、统计和科学函数方面具有出色的能力。它提供了优秀的库来处理数据科学的应用。

由于其简单易用，Python 是科学和研究领域最受欢迎的编程语言之一。没有工程背景的人也可以轻松学习如何使用它。此外，它更适合快速原型开发。

来自学术界和工业界的工程师声称，通过 Python API 提供的深度学习框架，以及科学包，极大地提高了 Python 的生产力和多功能性。Python 深度学习框架已经发生了重大变化，并且正在快速发展。

在应用领域方面，机器学习科学家也偏爱 Python。在开发欺诈检测算法和网络安全等领域时，开发者倾向于选择 Java，但他们选择 Python 用于情感分析和自然语言处理（NLP）等应用，因为它拥有庞大的工具库，可以更轻松地解决复杂的业务问题并构建健壮的系统。

Python 语言具有以下实用特性：

• 因为它使用了优雅的语法，程序更易于阅读。

• 这种语言易于学习，这使得应用程序运行起来很简单。

• 广泛的公共库和社区支持。

• Python 的交互模式使得测试代码变得容易。

• Python 使得将用另一种编译语言（如`C++`或`C`）创建的新模块添加到现有代码中变得容易。

• Python 是一种强大的语言，可以集成到其他程序中以提供可定制的接口。

• 允许开发者在 Linux、Windows、Mac OS X、UNIX 和其他操作系统上运行他们的代码。

• 它属于几类免费软件。Python 的使用、下载和应用添加都是免费的。

## 数据科学中常用的主要库

• **Numpy：** `Numpy`是一个 Python 包，提供数学函数来管理大型多维数组。它提供了众多的数组、矩阵和线性代数方法和函数。

`NumPy`是数值 Python 的缩写。它为 Python 中的 n 维数组和矩阵操作提供了许多实用功能。该库提供的`NumPy`数组类型上的数学运算向量化提高了性能并加速了执行。`NumPy`使得操作大型多维数组和矩阵变得简单。

• **Pandas：** `Pandas`是用于数据操作和分析的最广泛使用的 Python 库。`Pandas`为处理大量结构化数据提供了实用工具。`Pandas`提供了进行分析的最简单方法。它提供了广泛的数据结构，并允许操作时间序列数据和数值表。`Pandas`是处理数据的理想工具。`Pandas`旨在使数据操作、聚合和可视化变得快速而简单。在`Pandas`中，有两种数据结构：

`Series`：它在单维度中管理和存储数据。

DataFrame 可以处理和存储二维数据。

• **Matplotlib：** 这个优秀的 Python 数据可视化库叫做`Matplotlib`。任何组织都应该高度重视描述性分析和数据可视化。`Matplotlib`提供了多种更有效地可视化数据的方法。使用`Matplotlib`可以轻松制作折线图、饼图、直方图和其他专业级图形。使用`Matplotlib`，图形的所有组件都可以被修改。`Matplotlib`中的交互工具包括缩放、规划和以图形格式存储图表。

• **Scipy：** `Scipy`是一个受欢迎的 Python 科学计算和数据科学库。`Scipy`为计算机编程和科学数学提供了出色的能力。`SciPy`包含用于科学和工程中常见任务的子模块，如优化、线性代数、积分、插值、特殊函数、FFT、信号和图像处理、ODE 求解器和统计模型。

使用`Scikit-Learn` Python 的`Sklearn`包用于机器学习。`Sklearn`提供了与机器学习相关的算法和函数。`Sklearn`基于`Matplotlib`、`SciPy`和`NumPy`。`Sklearn`为数据挖掘和分析提供了简单的工具。它通过可靠的用户界面为消费者提供了一组标准的机器学习算法。`Scikit-Learn`有助于快速将流行的算法应用于数据集并解决实际问题。

# 第 2 章

## Python | Pandas DataFrame

`Pandas DataFrame`是一个二维、大小可变、可能异构的带标签轴（行和列）的表格数据结构。数据在 DataFrame 中按行和列排列，它是一个二维数据结构。`Pandas DataFrame`的三个主要部分是数据、行和列。

![`media.geeksforgeeks.org/wp-content/uploads/finallpandas.png`](img/image.png)

我们将简要了解所有这些可以在`Pandas DataFrame`上执行的基本操作：

• 创建 DataFrame

• 处理行和列

• 索引和选择数据

• 处理缺失数据

• 遍历行和列

### 创建 Pandas DataFrame

在现实世界中，`Pandas DataFrame`将通过从现有存储加载数据集来创建，存储可以是 SQL 数据库、CSV 文件和 Excel 文件。`Pandas DataFrame`可以从列表、字典和字典列表等创建。DataFrame 可以通过不同的方式创建，以下是一些我们创建 DataFrame 的方式：

使用列表创建 DataFrame：可以使用单个列表或列表的列表来创建`DataFrame`。

![Image](img/image.emf)

在 IDE 上运行

输出：

![`media.geeksforgeeks.org/wp-content/uploads/df_from_list1.png`](img/image-1.png)

从 ndarray/列表的字典创建`DataFrame`：要从 narray/列表的字典创建`DataFrame`，所有 narray 必须具有相同的长度。如果提供了索引，则索引长度必须与数组的长度匹配。如果未传递索引，则默认情况下，索引将是`range(n)`，其中`n`是数组长度。

![Image](img/image-1.emf)

IDE 运行

输出：

![`media.geeksforgeeks.org/wp-content/uploads/df2-1.png`](img/image-2.png)

### 处理行和列

数据在 DataFrame 中按行和列排列，它是一个二维数据结构。我们可以对行/列执行基本操作，如选择、删除、添加和重命名。



**列选择：** 要在 Pandas DataFrame 中选择一列，我们可以通过列名来访问列。

![Image](img/image-2.emf)

IDE 运行

输出：

![`media.geeksforgeeks.org/wp-content/uploads/df_col1.png`](img/image-3.png)

**行选择：** Pandas 提供了一种独特的方法来从 DataFrame 中检索行。`DataFrame.loc[]` 方法用于从 Pandas DataFrame 中检索行。也可以通过向 `iloc[]` 函数传递整数位置来选择行。

注意：我们将在下面的示例中使用 `nba.csv` 文件。

![Image](img/image-3.emf)

输出：\s 如输出图像所示，由于每次只使用了一个参数，因此返回了两个 Series。

![`media.geeksforgeeks.org/wp-content/uploads/out1-22.jpg`](img/image.jpeg)

## 索引和选择数据

在 Pandas 中，从 DataFrame 中选择特定的行和列构成了索引。选择所有行和部分列、部分行和所有列，或每行每列的一部分，这就是所谓的索引。索引的另一个名称是子集选择。

### 使用索引运算符 `[]` 对 DataFrame 进行索引：

对象后面的方括号被称为索引运算符。`.loc` 和 `.iloc` 索引器也使用索引运算符来进行选择。在本句中使用索引运算符 `df`。

### 选择单列

只需将列名放在方括号内即可仅选择该列。

![Image 输出：![`media.geeksforgeeks.org/wp-content/uploads/snippp.jpg`](img/image-1.jpeg)

### 使用 `.loc[]` 对 DataFrame 进行索引：

此函数使用行和列的标签来选择数据。`df.loc` 索引器选择数据的方式与仅使用索引运算符不同。可以选择行或列的子集。此外，它还可以同时选择行和列的子集。

### 选择单行

为了使用 `.loc` 函数选择单行，我们在 `.loc` 函数中包含一个行标签。

![Image](img/image-5.emf)

输出：

由于每次只使用了一个参数，因此返回了两个 Series，如输出图像所示。

![`media.geeksforgeeks.org/wp-content/uploads/index10.png`](img/image-4.png)

### 使用 `.iloc[]` 对 DataFrame 进行索引：

我们可以使用此函数按位置检索行和列。为此，我们必须同时指定所需行和列的所需位置。虽然 `df.iloc` 索引器与 `df.loc` 非常相似，但它只选择整数位置。

### 选择单行

为了使用 `.iloc[]` 选择单行，我们可以向 `.iloc[]` 函数传递一个整数。

![Image](img/image-6.emf)

输出：

![`media.geeksforgeeks.org/wp-content/uploads/pandas7.png`](img/image-5.png)

## 处理缺失数据

当一个或多个项目、整个单元或两者都没有提供信息时，就称为缺失数据。在现实生活中，缺失数据是一个非常严重的问题。在 Pandas 中，缺失数据也可以指 NA（不可用）值。

### 使用 `isnull()` 和 `notnull()` 函数检查缺失值：

在 Pandas DataFrame 中，我们使用 `isnull()` 和 `notnull()` 函数来检查缺失值。这两个函数都有助于确定值是否为 NaN。这些函数也可以与 Pandas Series 一起使用，以查找 Series 中的空值。

输出：

![Image](img/image-7.emf)

![`media.geeksforgeeks.org/wp-content/uploads/Capture1-41.png`](img/image-6.png)

### 使用 `fillna()`、`replace()` 和 `interpolate()` 函数填充缺失值：

这些函数用自己的值替换 NaN 值，以填充数据集中的空值。所有这些函数都可以用空值填充 DataFrame 的数据集。`interpolate()` 函数主要用于填充 DataFrame 中的 NA 值，但它不是硬编码值，而是使用各种插值技术来填充间隙。

![Image](img/image-8.emf)

输出：

![`media.geeksforgeeks.org/wp-content/uploads/pd4.jpg`](img/image-2.jpeg)

### 使用 `dropna()` 函数，我们可以从 DataFrame 中删除缺失值。

此函数可以通过多种方式删除数据集中包含空值的行和列。

![Image](img/image-9.emf)

![`media.geeksforgeeks.org/wp-content/uploads/Capture16-1.png`](img/image-7.png)

我们现在删除至少包含一个 NaN 值（空值）的行。

![Image](img/image-10.emf)

输出

![`media.geeksforgeeks.org/wp-content/uploads/Capture17-1.png`](img/image-8.png)

## 遍历列和行

一次取一个元素称为迭代。Pasdas DataFrame 由行和列组成，因此我们必须像遍历字典一样遍历 DataFrame，以便循环遍历它。

### 遍历行：

我们可以使用 `iteritems()`、`iterrows()` 和 `itertuples()` 函数来遍历行。这三个函数将有助于遍历行。

![Image](img/image-11.emf)

使用 IDE 运行

![`media.geeksforgeeks.org/wp-content/uploads/Capture12-5.png`](img/image-9.png)

现在，我们使用 `iterrows()` 函数来检索每一行的元素。

![Image](img/image-12.emf)

IDE 运行

输出：

![`media.geeksforgeeks.org/wp-content/uploads/pd1.jpg`](img/image-3.jpeg)

### 要遍历列，需要创建一个 DataFrame 列的列表，然后遍历该列表以删除 DataFrame 列。

![Image](img/image-13.emf)

使用 IDE 运行

![`media.geeksforgeeks.org/wp-content/uploads/Capture12-5.png`](img/image-9.png)

我们现在遍历列。为了遍历列，我们首先创建一个 DataFrame 列的列表，然后遍历该列表。

![Image](img/image-14.emf)

输出：

![`media.geeksforgeeks.org/wp-content/uploads/Capture55.jpg`](img/image-4.jpeg)

## DataFrame 技术

![Image](img/image-15.emf)

# 第 3 章

# Python 中的 NumPy

通过阅读本书，你可以了解更多关于 NumPy 的信息，NumPy 是一个用于数组处理的流行 Python 库。NumPy 是什么？NumPy 是一个用于处理数组的通用包。它提供了一个具有出色速度的多维数组对象，以及与这些数组交互的功能。它是科学计算的基石 Python 模块。该程序是开源的。它具有许多特性，包括以下关键特性：

• 强大的 N 维数组对象

• 复杂（广播）操作

• C/C++ 和 Fortran 代码集成工具；实用的线性代数、傅里叶变换和随机数函数；

NumPy 是一个强大的多维数据容器，在科学之外有许多应用。Numpy 能够声明任何数据类型，这使得 NumPy 能够快速轻松地与各种数据库交互。安装：

• 可以使用 pip 命令 `pip install numpy` 在 Mac 和 Linux 系统上安装 NumPy。

• Windows 缺乏与 Linux 或 Mac 类似的包管理器。

值得注意的是，下面介绍的示例都无法在在线 IDE 上运行。

### 1\. NumPy 的数组

同构多维数组是 NumPy 的核心组件。

• 在 NumPy 中，维度被称为轴，它是一个由相同类型项目（通常是数字）组成的表，由正整数元组索引。秩是轴的总数。

NumPy 中的数组类称为 `ndarray`。别名 `array` 是它的另一个名称。

示例：

![Image](img/image-16.emf)

Python 3

![Image](img/image-17.emf)

输出：

![Image](img/image-18.emf)

### 2\. 创建数组：

在 NumPy 中，可以通过多种方式创建数组。

• 例如，`array` 方法允许你将传统的 Python 列表或元组转换为数组。序列中元素的类型用于确定结果数组的类型。



• 通常，数组的元素最初是未知的，但其大小是已知的。因此，NumPy 提供了许多使用初始占位数据构建数组的例程。这减少了对昂贵的数组增长操作的需求。`np.zeros`、`np.ones`、`np.full`、`np.empty` 等就是几个例子。

• NumPy 提供了一种类似于 `range` 的方法来创建数字序列，不同之处在于它输出的是数组而不是列表。

• `arange`：返回在指定范围内均匀分布的值。步长是给定的。

• `Linspace`：返回在指定区间内等间距分布的值。返回的元素数量是 `num`。

• 重塑数组：我们可以使用 `reshape` 技术重塑数组。考虑一个形状为 `(a1, a2, a3,..., aN)` 的数组。可以将其重塑并更改为形状为 `(b1, b2, b3,..., bM)` 的不同数组。唯一的先决条件是 `a1 x a2 x a3... x aN = b1 x b2... x b3... x bM`。（即，保持数组的原始大小。）

• 展平数组：我们可以使用 `flatten` 技术获得一个已缩减为一维的数组副本。它将接受一个 `order` 参数。`C` 是默认值（用于行优先顺序）。对于列优先顺序，输入 `"F."`。

注意：生成数组时，可以显式指定类型。

• Python3

![Image](img/image-19.emf)

输出：

由提供的列表构成的数组

![Image](img/image-20.emf)

3\. 理解数组索引的基础对于分析和使用数组对象至关重要。NumPy 提供了多种数组索引选项。

• 切片：NumPy 数组支持切片，就像 Python 中的列表一样。鉴于数组可能有多个维度，你必须为每个维度定义一个切片。

• 整数数组索引：在此函数中，为每个维度的索引提供列表。为了创建一个新的任意数组，相关元素被一对一映射。

• 布尔数组索引：此技术用于选择满足要求的数组元素。

Python 3

![Image](img/image-21.emf)

输出

![Image](img/image-22.emf)

4\. NumPy 中的基本操作提供了多种内置算术函数。

• 单数组操作：我们可以使用重载的算术运算符对数组执行逐元素操作以构建新数组。对于运算符 `+=`、`-=` 和 `*=`，当前数组会被修改。

Python 3

![Image](img/image-23.emf)

输出：

![Image](img/image-24.emf)

• 一元运算符：`ndarray` 类提供了许多作为方法的一元操作。例如 `sum`、`minimum`、`maximum` 等。通过提供 `axis` 参数，这些函数也可以按行或按列使用。

• Python 3

![Image](img/image-25.emf)

结果：

![Image](img/image-26.emf)

• 二元运算符：当这些操作逐元素应用于数组时，会创建一个新数组。所有基本算术运算符，如 `+`、`-`、`/` 等，都可用。对于运算符 `+=`、`-=` 和 `=`，当前数组会被修改。

• Python 3

![Image](img/image-27.emf)

结果：

![Image](img/image-28.emf)

• 通用函数（`ufunc`）：NumPy 提供了常见的数学运算，包括 `sin`、`cos` 和 `exp`。这些操作也是数组上的逐元素操作，输出是一个数组。

通用函数 `np.add`、`np.subtract`、`np.multiply`、`np.divide`、`np.sum` 等可用于执行我们上面使用重载运算符执行的所有操作。

4\. 数组排序：可以使用简单的 `np.sort` 方法对 NumPy 数组进行排序。

Python 3

![Image](img/image-29.emf)

输出。

![Image](img/image-30.emf)

让我们更深入地研究一下。

![Image](img/image-31.emf)

• Python 3

结果：

![Image](img/image-32.emf)

## 在 Scikit-learn 中构建学习模型：一个用于 Python 的机器学习库

前提条件：如何开始使用机器学习

`scikit-learn` 是一个开源的 Python 工具包，它使用统一的接口实现了各种机器学习、预处理、交叉验证和可视化方法。

Scikit-learn 的显著特点包括：

• 易于使用且高效的数据挖掘和分析工具。包括支持向量机、随机森林、梯度提升、k-means 等分类、回归和聚类算法。

• 可在各种场景中重复使用，并且对所有人开放。

• 构建在 Matplotlib、SciPy 和 NumPy 之上。

• 开源，可用于商业目的；BSD 许可证。

在本书中，我们将研究如何使用 `scikit-learn` 快速创建机器学习模型。

安装需要 NumPy 和 SciPy 作为 Scikit-learn 的依赖项。

在安装 `scikit-learn` 之前，请确保已安装 NumPy 和 SciPy。一旦 NumPy 和 SciPy 成功安装，安装 `scikit-learn` 最简单的方法是使用 `pip`：

```
pip install -U scikit-learn
```

让我们立即开始建模过程。

### 步骤 1：安装数据集

简单来说，数据集就是数据的集合。一个数据集通常由两个主要部分组成：

• **特征**本质上是我们数据中的变量，通常称为预测变量、输入或属性。由于可能存在多个特征，因此可以用特征矩阵来表示它们，通常用字母 `"X"` 表示。术语“特征名称”指的是所有特征名称的列表。

• **响应**（也称为目标、标签或输出）这是根据特征变量得出的输出变量。在大多数情况下，我们只有一个响应列，它由响应向量表示（字母 `'y'` 通常用于表示响应向量）。目标名称指的是响应向量可能取的所有不同值。

示例数据集加载 `scikit-learn` 包含一些示例数据集，包括用于分类的 `iris` 和 `digits` 数据集，以及用于回归的 `boston` 房价数据集。

下面提供了一个如何加载示例数据集的示例：

![Image](img/image-33.emf)

输出

![Image](img/image-34.emf)

• **使用 Python 加载外部数据集** 现在假设我们想从外部源加载一个数据集。可以使用 `pandas` 包来快速加载和操作数据集。

使用下面列出的 `pip` 命令安装 `pandas`：

```
pip install pandas
```

`pandas` 中的重要数据类型包括：

**Series：** 一个一维的带标签数组，称为 Series，可以容纳任何类型的数据。

**DataFrame：** 一个二维的带标签数据结构，其列可以是多种类型。它可以与电子表格、SQL 表或 Series 对象的字典相比较。它通常是使用最广泛的 `pandas` 对象。

• Python

![Image](img/image-35.emf)

输出：

![Image](img/image-36.emf)

### 步骤 2：拆分数据集

每个机器学习模型的正确性是一个关键考虑因素。现在，可以使用提供的数据集训练模型，然后使用该模型预测同一数据集的响应值，以确定模型的正确性。

然而，这种方法有几个缺点，例如：

• 目标是估计模型在样本外数据上的可能性能。

为什么在训练准确性最大化时，会奖励那些不一定能泛化我们模型的过度复杂的模型。

• 过于复杂的模型可能会对训练数据集过拟合。

我们应该使用数据的第一部分来训练我们的机器学习模型，第二部分来测试我们的模型。

总结一下：

• 将数据集分成两半，创建一个训练集和一个测试集。

• 使用训练集训练模型。

• 在测试数据上运行模型并评估其性能。

训练测试拆分的好处

• 可以使用与训练集不同的数据来训练和评估模型。



• 由于测试数据集的响应值已知，因此可以评估预测结果。

• 测试精度比训练精度能更准确地预测样本外性能。

考虑以下示例：

• Python

![Image](img/image-37.emf)

结果：

![Image](img/image-38.emf)

`train_test_split`函数使用以下参数列表，并进行解释：

• `X`, `y`：分别是需要划分的特征矩阵和响应向量。

• `test_size`：这指的是测试数据与提供数据的比例。例如，对 150 行的`X`使用`test_size = 0.4`，将得到 150 x 0.4 = 60 行的测试数据。

• `random_state`：通过使用`random_state = 某个数字`，可以确保你的划分始终相同。如果你想要可重复的结果，例如在检查文档一致性时（以便每个人都能看到相同的数字），这很有用。

步骤 3：训练模型

现在是时候使用我们的数据集来训练一些预测模型了。Scikit-learn 提供了多种机器学习技术，并具有统一/一致的接口用于拟合、预测精度等。

下面的示例中使用了 KNN 分类器。

由于我们只关心理解它是如何实现的，因此不会深入探讨算法如何运作的具体细节。

现在考虑以下情况：

• Python

![Image](img/image-39.emf)

结果：

![Image](img/image-40.emf)

上述代码的重要细节：

• 使用公式：`knn = KNeighborsClassifier(n_neighbors=3)`，我们生成一个`knn`分类器对象。

分类器使用`X_train`数据进行训练。这个过程称为拟合。我们传递相应的响应向量和特征矩阵。

我们现在需要在`X_test`数据上测试我们的分类器。`knn.fit(X_train, y_train)`为此使用了`knn.predict`技术。`y_pred = knn.predict(X_test)`给出了预测的响应向量。

通过比较`y_test`和`y_pred`，我们现在想要确定我们模型的准确性。为此使用的方法来自`metrics`模块。`accuracy_score`：

```python
print(metrics.accuracy_score(y_test, y_pred))
```

• 考虑你希望模型基于样本数据进行预测的情况。然后，可以像传递任何特征矩阵一样轻松地传递样本输入。

`sample = [[3, 5, 4, 2], [2, 3, 5, 4]]`

`preds = knn.predict(sample)`

• 如果不想反复训练分类器，而是想使用预训练的分类器，可以使用`joblib`存储分类器。只需`joblib.dump(knn, "iris_knn.pkl")`即可。

• 如果你想加载已保存的分类器，请使用以下过程：

`knn = joblib.load("iris_knn.pkl")`

随着本文接近尾声，以下是使用 scikit-learn 相对于某些其他机器学习库（如 R 库）的一些优势：

• 为机器学习模型提供一致的接口

• 提供多个具有合理默认值的调优参数

优秀的文档和广泛的配套任务功能。

• 一个充满活力的开发和支持社区。

# 第 4 章

# Python | Matplotlib 简介

Matplotlib 是一个用于数组 2D 显示的优秀 Python 可视化库。Matplotlib 是一个多平台数据可视化包，旨在处理更大的 SciPy 堆栈，并基于 NumPy 数组构建。

可视化最大的优势之一是它让我们能够以易于理解的形式直观地访问大量数据。Matplotlib 中有多种图表，包括折线图、条形图、散点图、直方图等。

安装：Matplotlib 及其大多数依赖项在 Windows、Linux 和 macOS 系统中以 wheel 包形式提供。要安装，请输入以下命令。

![Image](img/image-41.emf)

导入 Matplotlib

![Image](img/image-42.emf)

Matplotlib 中有多种图表类型。图表有助于识别趋势、模式和关系。它们通常是推理定量数据的工具。这里讨论几个示例图表。

折线图：

![Image](img/image-43.emf)

输出：

![`media.geeksforgeeks.org/wp-content/uploads/line-plot-300x254.png`](img/image-10.png)

条形图：

![Image](img/image-44.emf)

结果：

![`media.geeksforgeeks.org/wp-content/uploads/bar-plot-300x254.png`](img/image-11.png)

六边形输出：

![Image](img/image-45.emf)

结果

![`media.geeksforgeeks.org/wp-content/uploads/histogram-1-300x256.png`](img/image-12.png)

散点图：

![Image](img/image-46.emf)

结果

![`media.geeksforgeeks.org/wp-content/uploads/scatter-plot-300x252.png`](img/image-13.png)

Matplotlib 的`Axes`类的小提琴图

Matplotlib 是一个 Python 包，是 NumPy 库的数值和数学补充。

`Axes`类主要包含`Axis`、`Tick`、`Line2D`、`Text`、`Polygon`等图形元素，并建立坐标系。此外，`Axes`对象通过`callbacks`属性支持回调。

# 示例代码

![Image](img/image-47.emf)

结果：

![`media.geeksforgeeks.org/wp-content/uploads/20200330175202/axes.jpg`](img/image-5.jpeg)

`Axes`类小提琴图

要为数据集中的每个列或序列数据集中的每个向量创建小提琴图，请使用`matplotlib`包中`axes`模块的`Axes.violinplot()`函数。

使用语法`Axes.violinplot(self, dataset, positions=None, vert=True, widths=0.5, showmeans=False, showextrema=True, showmedians=False, points=100, bw_method=None, *, data=None)`创建小提琴图。

参数：此方法接受以下参数，详细说明如下：

• `dataset`：此参数由一系列数据组成。

• `positions`：此参数用于设置小提琴的位置。

• `vert`：此参数是可选的布尔值。如果为`True`，则支持垂直小提琴图。否则为水平。

• `widths`：使用标量或序列，此参数用于设置每个小提琴的宽度。

• `showmeans`：此参数的值是布尔值。用于切换是否渲染均值。

• `showextrema`：此参数包含一个布尔值。用于切换是否渲染极值。

• `showmedians`：此参数包含一个布尔值。用于切换是否渲染中位数。

• `points`：此参数指定评估每个高斯核密度估计的点数。

返回：返回以下结果：

• 输出：返回一个字典，将每个小提琴图组件映射到一组`matplotlib.collections`实例。

下面的示例展示了`matplotlib.axes`。

`matplotlib.axes`函数`Axes.violinplot()`：

示例 1：

![Image](img/image-48.emf)

结果

![`media.geeksforgeeks.org/wp-content/uploads/20200401114603/vio.jpg`](img/image-6.jpeg)

示例 2：

![Image](img/image-49.emf)

结果

![`media.geeksforgeeks.org/wp-content/uploads/20200401114606/vio1.jpg`](img/image-7.jpeg)

# 第 5 章

# Python 中的输入

为了获取数据或提供特定结果，开发者经常需要与用户交互。如今，大多数程序使用对话框向用户询问某种输入。Python 为我们提供了两个内置函数来读取键盘输入。

• `input(prompt)`

• `raw_input(prompt)`



# Python `input()` 函数详解

`input()` 函数首先获取用户输入来创建一个字符串。返回的对象的值类型始终为 `"str"`。整个语句作为字符串返回，表达式不会被求值。Python 提供的一个内置函数示例就是 `input`，它接受用户输入。当使用 `input` 函数时，程序会暂停，等待用户输入。当用户按下回车键时，程序恢复并返回用户的输入。

### 语法

![Image](img/image-50.emf)

# Python

![Image](img/image-51.emf)

### 输出

![`media.geeksforgeeks.org/wp-content/uploads/input1-4.png`](img/image-14.png)

### 以字符串作为输入

- Python3

![Image](img/image-52.emf)

### 输出

```
Your name, please.
Ram
Ram
```

## Python `input()` 函数的工作原理

- 当 `input()` 函数运行时，程序流程将暂停，直到用户提供输入。
- 打印在输出屏幕上以请求用户输入值的文本或消息是可选的；换句话说，将显示在屏幕上的提示不是必需的。
- `input` 函数将你输入的任何内容转换为字符串。即使输入的是整数值，`input()` 函数仍然会将其转换为字符串。你必须在代码中使用类型转换来显式地将其转换为整数。
- Python3

![Image](img/image-53.emf)

### 输出

![`media.geeksforgeeks.org/wp-content/uploads/Capture4-10.png`](img/image-15.png)

早期版本的函数 `raw_input()` 是可用的（如 Python 2.x）。此函数按原样获取键盘输入，将其转换为字符串，然后将其返回给我们要存储它的变量。

### 示例

- Python

![Image](img/image-54.emf)

### 输出

![`media.geeksforgeeks.org/wp-content/uploads/Capture5-5.png`](img/image-16.png)

在这种情况下，变量 `g` 接收用户在程序运行时输入的字符串值。按下回车键会停止 `raw_input()` 函数的数据输入。也可以使用 `raw_input()` 输入数字数据。

## 在 Python 和其他语言中如何为变量赋值

### 方法 1：直接初始化

在此方法中，你将在 Python 中直接赋值，而在其他编程语言（如 C 和 C++）中，你必须首先初始化变量的数据类型。与其他编程语言相比，Python 不需要显式声明变量。该变量现在可以使用了。

![Image](img/image-55.emf)

### 输出

### 方法 2：使用条件运算符（`?:`）

此方法的另一个名称是三元运算符。条件运算符的基本语法如下：

```
condition? True Value: False Value
```

你可以使用条件运算符在单行中创建 Python 代码。条件运算符的工作方式是首先计算条件，如果条件为真，则打印第一个表达式（True 值）。如果不是，则计算第二个表达式（False 值）。

其他常用语言中的语法如下所列。

![Image](img/image-56.emf)

### 输出

```
a 的值是 1。
```

使用单行 `if-else` 代替 Python 条件运算符（`?:`）。

- Python3

![Image](img/image-57.emf)

### 输出

![Image](img/image-58.emf)

### Python：向值列表添加值

为两个字典提供值列表元素到字典 2 值的映射。

![Image](img/image-59.emf)

#### 方法 #1：嵌套字典推导式

在这里，我们使用外部字典从字典 1 中提取所有键，并使用内部字典推导式将值元素映射到字典 2。

- Python3

![Image](img/image-60.emf)

### 输出

![Image](img/image-61.emf)

#### 方法 #2：使用字典推导式和 `items()`

此方法与上述方法之间的唯一区别是使用 `items()` 来访问元素。

- Python3

![Image](img/image-62.emf)

### 输出

![Image](img/image-63.emf)

## Python | 使用 `print()` 函数打印

在 Python 中，使用 `print()` 方法将消息打印到屏幕或其他标准输出设备。

使用以下语法：`print(value(s), sep=", end=", file=file, flush=flush)`

### 参数

- **`value(s)`：** 选择任意数量的值。在打印之前成为字符串。
- 如果有多个对象，**`sep='separator'`**（可选）指定如何分隔它们。默认值：`" "`。
- **`end='end'`：**（可选）指定在打印结束后打印什么。默认值为 `"\n"`。
- **`file`：** 一个具有 `write` 方法的对象，可选。默认值：`sys.stdout`。
- **`flush`：** 一个布尔值，指示输出是刷新（`True`）还是缓冲（`False`）。默认值为 `False`。

它将输出返回到屏幕。

`print()` 函数可以在没有参数的情况下使用，但它需要在末尾加上空括号，以指示 Python 使用函数的调用而不是名称。现在将讨论可以与 `print()` 函数一起使用的可选参数。

### 字符串中的文本

字符串字面量在 Python `print` 语句中的主要目的是在 `print()` 函数打印时格式化或设置特定字符串的外观。

- `\n`：此字符串字面量用于在打印语句后插入一个新的空行。
- `""`：使用空引号（`""`）打印空行。

### 示例

- Python3

![Image](img/image-64.emf)

### 输出

![`media.geeksforgeeks.org/wp-content/uploads/20201222161256/CommandPrompt202012221608.gif`](img/image.gif)

`print()` 函数的 `end` 关键字用于指定在打印完成后应打印的文本。其默认设置为 `"\n"`，这会导致在执行 `print()` 语句后换行。

### Python `print()` 不换行示例

- Python3

![Image](img/image-66.emf)

### 输出

![Image](img/image-67.emf)

### `flush` 参数

通常，Python 中的 I/O 是缓冲的，这意味着它们是分批使用的。这就是 `flush` 发挥作用的地方，因为它允许用户选择是否需要将写入的内容缓冲。它最初设置为 `false`。如果设置为 `true`，则会一个接一个地写出一系列字符。此过程需要很长时间，因为分块写入比一次写入一个字符更简单。让我们看一个例子，以更好地理解 `print()` 函数如何使用 `flush` 参数。

### 示例

考虑创建一个倒计时计时器，每秒将剩余时间添加到同一行。它看起来像这样：

```
3>>>2>>>1>>>Start
```

此代码的初始实现将类似于以下内容：

- Python3

![Image](img/image-68.emf)

因此，上述代码在添加文本后不添加尾随换行符，然后休眠一秒钟。倒计时完成后，它打印 `Start` 并结束该行。当按原样运行时，代码等待三秒钟，然后一次性打印整个文档。由于文本块的缓冲，这是 3 秒的浪费，如下所示：

![`media.geeksforgeeks.org/wp-content/uploads/20201222161256/CommandPrompt202012221608.gif`](img/image.gif)

缓冲有其目的，但如上例所示，它也可能产生意想不到的后果。`print()` 函数使用 `flush` 参数来解决同样的问题。现在将 `flush` 参数设置为 `true`，并再次观察结果。

- Python3

![Image](img/image-69.emf)

### 输出

### 分隔符

`print()` 函数可以接受任意数量的位置参数。这些参数可以用 `","` 分隔符分隔。它们主要用于在单个 `print()` 函数中格式化多个语句。

### 示例

- Python3

![Image](img/image-70.emf)

### 输出

### 参数 `file`



# Python 编程基础

## `print()` 函数的工作原理

与普遍看法相反，`print()` 函数并不直接将消息显示为文本。这些操作由底层代码层完成，这些层能够以字节形式读取数据（消息）。一个名为 `print()` 的接口在这些层之上，将实际打印委托给一个类似流或文件的对象。通过 `file` 参数，`print()` 函数的默认输出目标被设置为 `sys.stdout`。

### 将 `print()` 输出到文件

• Python3

![Image](img/image-71.emf)

输出：

"Good day, geeks!\n'

### 示例：使用 Python 的 `print()` 函数

• Python3

![Image](img/image-72.emf)

输出：

![Image](img/image-73.emf)

## 运行 Python 代码

Python 程序是解释执行的，而不是编译。现在让我们编写一些 Python 代码并运行它。请确保您使用的计算机上已安装 Python。

### 如何创建 Python 文件

Python 文件使用 `.py` 扩展名存储。启动文本编辑器后，将文件保存为 `hello.py`。打开它并输入以下代码：

• Python3

![Image](img/image-74.emf)

### 检查文件内容

从终端使用 `cd` 命令导航到新创建文件（`hello.py`）所在的目录，然后在终端中输入以下命令：

```
Python hello.py
```

**Windows 系统**：打开命令提示符，输入 `cd` 命令移动到文件所在目录，然后输入文件名作为命令来运行它。

## Python 变量

Python 不要求先声明变量。它们可以直接使用。与大多数其他编程语言一样，Python 变量是区分大小写的。

### 示例

• Python3

![Image](img/image-75.emf)

结果是

![Image](img/image-76.emf)

## Python 表达式

在 Python 中，可以使用算术运算符和一些内置函数来执行算术运算。

• Python3

![Image](img/image-77.emf)

结果是

![Image](img/image-78.emf)

## Python 条件语句

在 Python 中，可以使用 `if-else` 和 `elif`（else if）语句来产生条件输出。

• Python3

![Image](img/image-79.emf)

结果是

![Image](img/image-80.emf)

## 使用 Python 函数

Python 使用关键字 `def` 在函数名前声明一个函数。Python 不需要显式指定函数的返回类型。通过将函数名放在括号中，并在其后放置参数列表，可以调用该函数。

• Python3

![Image](img/image-81.emf)

结果是

![Image](img/image-82.emf)

因此，Python 是一种更简单、更不复杂的编程语言。Python 的简洁性本身正在鼓励其广泛使用。

## Python 运算符

Python 运算符的总体目的是对值和变量执行操作。这些是可用于算术和逻辑运算的通用符号。本书将探讨各种 Python 运算符。

• 独特的符号是运算符。例如：`+` , `*` , `/` 等。
• 操作数：指运算符所应用的值。

### 算术运算符

算术运算符用于执行加法、减法、乘法和除法等数学运算。

• 在 Python 3.x 中，两个整数相除的结果是浮点数，而在 Python 2.x 中，两个整数相除的结果是整数。Python 3.x 使用 `//`（整数除法）函数来获得整数结果。

![Image](img/image-83.emf)

**运算符优先级**：

• P：括号
• E：指数
• M：乘法（乘法和除法具有相同的优先级）
• D：除法
• A：加法（加法和减法具有相同的优先级）
• S：减法

我们可以使用取模运算符获取数字的最后一位或几位。考虑以下情况：

• `x % 10` 产生最后一位数字
• `x % 100` 产生最后两位数字

例如，Python 的算术运算符

• Python3

![Image](img/image-84.emf)

输出

```
13
5
36
2.25
2
1
6561
```

### 比较运算符

比较值的关系运算符。根据条件，它返回 `True` 或 `False`。

![Image](img/image-85.emf)

`=` 是比较运算符，也是赋值运算符。

Python 比较运算符示例。

• Python3

![Image](img/image-86.emf)

### 逻辑运算符

逻辑运算符执行逻辑与、逻辑或和逻辑非等操作。它用于组合条件语句。

![Image](img/image-87.emf)

例如，Python 的逻辑运算符

• Python3

![Image](img/image-88.emf)

输出

![Image](img/image-89.emf)

### 位运算符

位运算符执行逐位操作。它们用于操作二进制数。

![Image](img/image-90.emf)

例如，Python 的位运算符

• Python3

![Image](img/image-91.emf)

输出

![Image](img/image-92.emf)

### 赋值运算符

赋值运算符用于为变量赋值。

![Image](img/image-93.emf)

Python 的赋值运算符示例。

• Python3

![Image](img/image-94.emf)

输出

![Image](img/image-95.emf)

### 身份运算符

身份运算符 `is` 和 `is not` 用于确定两个值是否位于内存的同一区域。即使两个变量相等，也不一定意味着它们是同一个对象。

![Image](img/image-96.emf)

身份运算符示例。

• Python3

![Image](img/image-97.emf)

输出

```
True
True
```

### 成员运算符

成员运算符 `in` 和 `not in` 用于确定一个值或变量是否在序列中。

![Image](img/image-98.emf)

例如：成员运算符

• Python3

![Image](img/image-99.emf)

输出

![Image](img/image-100.emf)

### 运算符优先级和结合性

运算符优先级和结合性定义了运算符的优先级。

#### 运算符优先级

当表达式中有多个具有不同优先级的运算符时，使用此规则来决定首先执行哪个操作。

运算符优先级示例

• Python3

![Image](img/image-101.emf)

输出

![Image](img/image-102.emf)

#### 运算符结合性

运算符结合性用于确定表达式中是否包含两个或多个具有相同优先级的运算符。它可以是从右到左，也可以是从左到右。

考虑运算符结合性。

• Python3

![Image](img/image-103.emf)

输出

![Image](img/image-104.emf)

## 深入了解 Python 运算符

使用除法运算符，您可以将两个数字相除并获得商作为结果。为此，将第一个或最左边的数字除以第二个或最右边的数字。

存在两类除法运算符：

### 1. 浮点除法

无论两个输入数字是整数还是浮点数，此运算符总是返回浮点数作为商。考虑以下情况：

![Image](img/image-105.emf)

### 2. 整数除法（地板除法）：

此运算符需要一个参数，该参数决定它返回的商。如果任何输入数字是浮点数，则输出以浮点数形式返回。它也被称为“地板除法”，因为如果任何数字为负数，输出将被向下取整。考虑以下情况：

![Image](img/image-106.emf)

考虑以下 Python 语句。

• Python3

![Image](img/image-107.emf)

输出：

![Image](img/image-108.emf)

第一个输出是正常的，但当我们进入 Java/C++ 世界时，第二个输出可能会让我们惊讶。对于整数和浮点数参数，Python 的 `//` 运算符充当地板除法。然而，`/` 除法运算符总是产生一个浮点值。




注意：当给定一个表达式或值时，`//` 运算符返回小于或等于该值的最大整数。因此，在上面的代码中，`5/2` 返回 `2`。我们知道 `5/2` 等于 `2.5`，而小于或等于 `2.5` 的最大整数是 `2`。（这与常规数学运算相反，在常规数学中，结果是 `3`）。

### 示例

• Python3

![Image](img/image-109.emf)

### 输出

![Image](img/image-110.emf)

实际上是 `//` 执行了地板除法。对于浮点数和整数参数，它都返回向下取整的值。

• Python3

![Image](img/image-111.emf)

### 输出

![Image](img/image-112.emf)

以此为例。

## 三元运算符

三元运算符，也称为条件表达式，是一种根据给定条件是真还是假来计算值的运算符。Python 2.5 版本引入了它。

通过简单地允许单行条件测试来代替多行 if-else，使代码变得更加紧凑。

### 语法：

![Image](img/image-113.emf)

• 使用三元运算符的简单方法

• Python

![Image](img/image-114.emf)

### 输出：

`10`

• 使用 Lambda、元组和字典的直接方法

• Python

![Image](img/image-115.emf)

### 输出：

![Image](img/image-116.emf)

• 嵌套的 if-else 公式可以用来表示三元运算符：

• Python

![Image](img/image-117.emf)

上述方法可以表示为：

• Python

![Image](img/image-118.emf)

### 输出：

![Image](img/image-119.emf)

• 要将 print 函数与三元运算符一起使用，请按如下方式操作：-

在 Python 3 中使用三元运算符，找出两个数中较大的一个。

• Python3

![Image](img/image-120.emf)

### 输出：

![Image](img/image-121.emf)

### 重要细节：

• 在评估给定条件（`a b`）后，结果是 `an` 或 `b`，具体取决于条件返回的布尔值。

• 参数的顺序与其他编程语言（如 C/C++）不同（参见 C/C++ 三元运算符）。

Python 中最不重要的操作是条件表达式。

在 2.5 版本之前，没有三元运算符时，

在像下面这样的表达式中，解释器会检查表达式是否为真，如果是，则计算 `on true` 函数，否则计算 `on false` 函数。

### 语法：

![Image](img/image-122.emf)

### 示例

• Python

![Image](img/image-123.emf)

### 输出：

`10`

值得注意的是，这种方法的唯一缺点是 `on true` 不能是 `0` 或 `False`。如果发生这种情况，`on false` 将总是被评估。如果表达式为真，解释器将检查 `on true`，但如果它是零或假，它将被迫检查 `on false`，这将给出整个表达式的最终结果。

# 第 6 章

## 数据类型

### Python 中的集合 3（字符串、列表、元组、迭代）

#### Python 的字符串

字符串是一组字符，可以包含字母、数字和特殊字符的任意组合。在 Python 中，可以使用单引号、双引号甚至三引号来表示。这些引号仅表示字符串的开始和结束；它们不是字符串本身的一部分。字符串是不可变的，因此不能更改。可以使用索引或切片技术来访问字符串的每个元素。

• Python

![Image](img/image-124.emf)

### 结果：

![Image](img/image-125.emf)

#### Python 列表：

列表是 Python 最强大的数据结构之一。列表是一种序列数据。Python 的 `list()` 方法用于创建一个空列表。它们与其他语言中的指定数组非常相似。列表之所以如此有效，是因为它不必是统一的。一个列表中可以包含字符串、数字和其他对象。列表也可以用来实现栈和队列。列表在声明后可以更改，因为它们是可变的。可以通过索引和切片操作来访问列表的元素。

• Python

![Image](img/image-126.emf)

### 结果是：

![Image](img/image-127.emf)

#### Python 元组：

元组是一系列不可变的 Python 对象。元组和列表的唯一区别是，一旦声明，元组就不能被修改。通常，元组比列表更快。

• Python

![Image](img/image-128.emf)

### 结果是：

![Image](img/image-129.emf)

#### Python 迭代

可以使用 Python 的 `for` 和 `while` 循环来执行迭代或循环。除了特定条件外，我们还可以迭代字符串、列表和元组。

**示例 1：用于条件的 while 循环迭代**

Python

![Image](img/image-130.emf)

### 结果是：

![Image](img/image-131.emf)

**示例 2：在字符串上迭代 for 循环**

Python

![Image](img/image-132.emf)

### 结果是：

![Image](img/image-133.emf)

**示例 3：遍历 for 循环的集合**

Python

![Image](img/image-134.emf)

### 结果是：

![Image](img/image-135.emf)

**示例 4：迭代范围的 for 循环**

• Python

![Image](img/image-136.emf)

### 结果是：

![Image](img/image-137.emf)

#### Google 字符串

Python 中的字符串是表示 Unicode 字符的字节集合。

例如，字符串 `'Geeksforgeeks'` 或 `"Geeksforgeeks,"`

在 Python 中，单个字符只是一个长度为 1 的字符串，因为没有字符数据类型。要访问字符串的组成部分，请使用方括号。

由 Python 3 为极客制作的计算机科学门户

![Image](img/image-138.emf)

### 输出

![Image](img/image-139.emf)

#### Python 字符串创建

在 Python 中，可以使用单引号、双引号甚至三引号来创建字符串。

#### 访问 Python 字符串中的字符

Python 3

![Image](img/image-140.emf)

![Image](img/image-141.emf)

可以使用 Python 中的索引方法来访问字符串中的特定字符。通过索引，可以使用负地址引用来访问字符串末尾的字符，例如 `-1` 表示最后一个字符，`-2` 表示倒数第二个字符，依此类推。

访问超出允许范围的索引将导致 `IndexError`。只允许提供整数、浮点数和其他会导致 `TypeError` 的类型作为索引。

![Python 中的字符串](img/image-8.jpeg)

Python3

![Image](img/image-142.emf)

### 输出：

![Image](img/image-143.emf)

#### 反转 Python 字符串

我们可以通过从字符串中访问字符来反转它们。如果我们在字符串后面写 `[::-1]`，字符串将被反转。

Python 3

![Image](img/image-144.emf)

### 输出：

![Image](img/image-145.emf)

`skeegrofskeeg`

我们也可以使用内置的 `join` 和 `reversed` 函数来反转字符串。

Python 3

![Image](img/image-146.emf)

### 输出：`skeegrofskeeg`

![Image](img/image-147.emf)

#### 切割字符串

切片过程用于访问字符串中特定的字符子集。可以使用切片运算符（冒号）来切割字符串。

#### 使用 Python 3 从字符串中删除/更新

Python 不允许从字符串中更新或删除字符。由于无法从字符串中分配或删除项目，这将导致错误。虽然有一个内置的 `del` 关键字可以用来删除整个字符串。这是因为字符串是不可变的，这意味着一旦字符串的元素被分配，就不能修改。只能给新字符串赋予相同的名称。

**重新访问一个字符**

Python3 错误：`String1[2] = 'p'` 在文件 `"/home/360bb1830c83a918fc78aa8979195653.py"` 的第 10 行，最近一次调用在最后。

`'str' object does not permit item assignment`，这是一个类型错误

**更改整个字符串：**

Python 3 输出：字符删除：

Python3

![Image](img/image-148.emf)

错误：文件 `"/home/499e96a61e19944e7e45b7a6e1276742.py"`，第 10 行，在 `del String1[2]` 中，回溯（最近一次调用在最后）

错误：`'str' object does not permit deleting items`

**删除整个字符串：**





# 使用 `del` 关键字

使用 `del` 关键字可以删除整个字符串。此外，字符串已被销毁，无法再打印，因此尝试打印它将导致错误。

Python 3：

![Image](img/image-149.emf)

![Image](img/image-150.emf)

```
Traceback (most recent call last):
  File "/home/e4b8f2170f140da99d2fe57d9d8c6a94.py", line 12, in <module>
    print(String1)
NameError: name 'String1' is not defined
```

# 转义序列

Python 的转义序列在打印包含单引号和双引号的字符串时会产生 `SyntaxError`，因为字符串本身已包含这些字符，无法再使用它们中的任何一个来生成。因此，要打印这样的字符串，必须使用三引号或转义序列。

转义序列以反斜杠开头，并有多种可能的解释。当使用单引号表示字符串时，所有单引号都必须转义，双引号也必须转义。

Python 3

![Image](img/image-151.emf)

结果：

当使用 `r` 或 `R` 时，它表示该字符串是原始字符串，其中包含的任何转义序列都将被忽略。

Python3

![Image](img/image-152.emf)

# 将字符串格式化为输出

![Image](img/image-153.emf)

Python 的 `format()` 函数是一个极其灵活和有效的字符串格式化工具，可用于格式化字符串。在字符串格式方法中使用花括号作为占位符，以便根据位置或关键字来保存参数以指示顺序。

Python 3 输出：通过使用格式说明符，可以对浮点数和整数（如二进制、十六进制等）进行四舍五入或以指数形式显示。

Python 3 输出：使用格式说明符和冒号分隔它们，字符串可以 `左对齐()` 或 `居中对齐()`（:）。

Python3 输出：使用百分号运算符代替 format 函数，完成了旧式格式化。

Python 3

![Image](img/image-154.emf)

输出

![Image](img/image-155.emf)

![Image](img/image-156.emf)

使用 `3.2f` 格式：

Integer1 的值为 12.35。

使用 `3.4f` 格式：

Integer1 的值为 12.3457。

# Python 中的列表

类似于其他语言中指定的动态缩放数组（如 C++ 中的 `vector` 和 Java 中的 `ArrayList`），Python 列表与之类似。列表是一组由符号 `[]` 表示并用逗号分隔的项目。

数据集合存储在列表中，这是一种序列数据类型。其他序列数据格式是元组和字符串。

Python 列表示例

这里，我们使用 `[` 来创建一个 Python 列表]。

• `["Geeks", "for", "Geeks"]` Python3 输出

Python 编程语言中最基本的容器是列表。Python 中最有效的工具是列表，因为它们不一定是同构的。整数、字符串和对象等数据类型都可以在一个列表中找到。因为列表是可变的，即使在创建后也可以对其进行更改。

# Python 列表构造

只需将序列放在方括号 `` 中即可在 Python 中创建列表。与集合不同，列表不需要内置函数来创建。

列表可能包含可变元素，而集合则不能。

## 示例 1：使用 Python 创建列表

• 在 Python 3 中创建列表的输出复杂度

时间复杂度为 O(1)，空间复杂度为 O(n)

## 示例 2：向列表中添加多个唯一或重复元素。

创建列表时可以提供多个不同或重复的值作为序列，因为列表可以包含具有不同位置的重复项。

• Python3

![Image![Image](img/image-158.emf) 结果

![Image](img/image-159.emf)

# 访问列表中的元素

通过索引号引用列表条目。要检索列表中的特定项目，请在索引运算符中输入 `[]`。索引必须由整数组成。使用嵌套索引来检索嵌套列表。

## 示例 1：使用列表访问元素

• Python3

![Image](img/image-160.emf) 结果

![Image](img/image-161.emf)

## 示例 2：从多维列表中访问项目。

• Python3

![Image](img/image-162.emf) 结果

# 反向索引

在 Python 中，负序列索引表示从数组末尾开始的位置。只需写 `List[-3]` 即可，而无需像 `List[len(List)-3]` 那样计算偏移量。从末尾开始，负索引使用像 `-1` 这样的数字表示最后一个项目，`-2` 表示倒数第二个项目，依此类推。

• Python3 结果

使用负索引访问元素

Geeks

## 访问列表中元素的复杂度：

时间复杂度：O(1)

空间复杂度：O(1)

# 获取 Python 列表的大小

要确定 Python 中列表的长度，请使用 `len()`。

Python 3 输出 0 3

# 将 Python 列表用作输入

可以输入一个元素列表，作为字符串、整数、浮点数等。但是，默认是字符串。

图 1：

Python 3

![Image](img/image-163.emf)

输出：

![Image](img/image-164.emf)

输入以下元素：NERDS FOR NERDS

列表为 `['GEEKS', 'FOR', 'GEEKS']`。

图 2：

• Python

![Image](img/image-165.emf)

输出：

![Image](img/image-166.emf) 指示列表的长度：4

添加整数部分：6 3 9 10

列表为 `[6, 3, 9, 10]`。

# 如何向 Python 列表添加元素

## 方法 1：使用 `add()` 方法

使用内置的 `append()` 函数可以将元素添加到列表中。`append()` 方法一次只能向列表添加一个元素；必须使用循环来使用 `append()` 方法添加多个元素。由于元组是不可变的，也可以使用 `append` 方法将它们添加到列表中。与集合不同，列表可以使用 `append()` 方法添加到现有列表中。

• Python 3 中 `append()` 函数的时间复杂度

![Image](img/image-167.emf)

![Image](img/image-168.emf)

向列表添加元素时 (1)

空间复杂度：O(1)

## 使用 `insert()` 方法

`insert()` 方法用于在所需位置添加元素，而不是使用仅将成员添加到列表末尾的 `append()` 方法。`insert()` 方法需要两个参数，而 `append()` 只需要一个（位置，值）。

• 使用 `insert()` 函数向列表添加成员的时间复杂度

Python 3

![Image](img/image-169.emf)

输出

![Image](img/image-170.emf)

(n)

空间复杂度：O(1)

## 方法 3：使用 `extend()` 方法

除了 `append()` 和 `insert()` 方法外，还有第三种向列表添加元素的方法，称为 `extend()`。此函数用于一次向列表添加多个元素。

请记住，`extend()` 和 `append()` 方法只能在末尾添加组件。

Python 3

![Image](img/image-171.emf)

• 输出

![Image](img/image-172.emf)

使用 `extend()` 方法向列表添加条目的复杂度：

时间复杂度：O(n)

空间复杂度：O(1)

# 翻转列表

可以使用 Python 的 `reverse()` 函数来反转列表。

• 从列表中删除元素

Python 3

![Image](img/image-173.emf)

输出

![Image](img/image-174.emf)

## 方法 1：使用 `delete()` 方法

内置的 `remove()` 函数允许从列表中删除元素，但如果元素不在列表中，则会引发错误。由于 `Remove()` 方法一次只删除一个元素，因此使用迭代器来删除一系列元素。使用 `remove()` 函数删除提供的项目。

请注意，列表的 `Remove` 函数仅删除搜索元素的第一个实例。

图 1：

• Python3

![Image](img/image-175.emf)

结果

![Image](img/image-176.emf)

图 2：

• 从列表中删除元素的复杂度

Python 3

![Image](img/image-177.emf)

输出

![Image](img/image-178.emf)

（使用 `remove()` 方法）：

时间复杂度：O(n)

空间复杂度：O(1)




# 方法二：应用 `pop()`

`pop()` 函数也可用于删除并返回列表元素，但默认情况下，它只移除列表的最后一个元素。要从特定位置移除列表元素，`pop()` 方法需要将元素的索引作为参数。

• Python 3

![Image](img/image-179.emf)

输出

![Image](img/image-180.emf)

使用 `pop()` 方法从列表中删除项目的时间复杂度：

O(1)/O 时间复杂度 (n)（移除最后一个元素为 O(1)，移除第一个和中间元素为 O(n)）

空间复杂度：O (1)

## 切割列表

使用切片，我们可以获取子字符串和子列表。Python 列表中的切片操作可用于打印列表中选定的元素子集，而不是包含所有元素的整个列表。

使用冒号 (`:`) 对列表执行切片操作。

使用 `[: Index]` 打印从范围开头开始的元素。

`[:-Index]` 将从末尾开始打印元素。

使用 `[Index:]` 打印到指定索引末尾的元素。

使用 `[::-1]` 以相反顺序打印整个列表。

注意：使用负索引从后向前打印列表条目。

![python-list-slicing](img/image-9.jpeg)

### 理解列表切片：

• `pr[0]` 访问第一个项目；

• `pr[-4]` 访问倒数第四个项目；

• `pr[-5]` 访问倒数第五个项目。

• `pr[2:]` 按顺序访问从第三个到最后一个的项目列表，`[5, 7, 11, 13]`。

• `pr[:4]` 访问列表中的第一个到第四个项目，`[2, 3, 5, 7]`。

• `pr[2:4]` 访问从第三个到第五个条目的列表，`[5, 7]`。

• `pr[1::2]` 从第二个项目开始，访问交替的项目 `[3, 7, 13]`。

• Python3

![Image](img/image-181.emf)

结果

![Image](img/image-182.emf)

### 不利索引列表切割

• Python3

![Image](img/image-183.emf)

结果

![Image](img/image-184.emf)

## 理解列表

Python 通过列表推导式从其他可迭代对象（如元组、字符串、数组、列表等）创建新列表。`for` 循环通过为每个元素执行括号中的表达式来遍历列表推导式的每个元素。

`新列表 = [表达式 (元素) for 元素 in 旧列表 if 条件]`

例如：

• Python 3

![Image](img/image-185.emf)

输出

![Image](img/image-186.emf)

上述代码可以通过与以下代码进行比较来理解：

• Python 3：

![Image](img/image-187.emf)

输出

`[1, 9, 25, 49, 81]`

Python 的列表推导式和 `ord()` 函数可用于删除除字母以外的所有字符。

从包含字母和其他字符的字符串中删除除字母以外的所有字符，然后输出新创建的字符串。示例：

![Image](img/image-188.emf)

此问题已有解决方案，请参阅从字符串中删除除字母以外的所有字符的链接。使用列表推导式，我们将快速在 Python 中找到此问题的解决方案。方法是：

1\. 遍历字符串

2\. 选择 `[a-z]` 或 `[A-Z]` 范围内的字符。

3\. 将它们全部打印出来。

Python 函数 `ord()` 和 `range()` 是如何工作的？

• `ord()` 方法返回一个整数，表示指定 Unicode 字符的 Unicode 码位。

例如，`ord("5") = 53`，`ord("A") = 65`，`ord("$") = 36`。

• `range(a,b,step)` 函数创建一个元素列表，该列表跨越 `a` 和 `b` 的值，并以指定的步长递增/递减。

GeeksforGeeks 是 Python 3 的输出。

• Python3

![Image](img/image-189.emf)

输出：

GeeksforGeeks

![Image](img/image-190.emf)

## Python 数值

元组是类似于列表的 Python 对象组。元组是值的集合，可以是任何类型，并由整数索引。

元组的值在语法上由逗号分隔。虽然不是必需的，但更典型的做法是将值列表括在括号中来定义元组。这使得理解 Python 元组更加简单。

### 创建元组

在 Python 中，元组是通过将一系列由“逗号”分隔的值组合在一起创建的，可以使用也可以不使用括号。

不使用括号创建 Python 元组称为元组打包。

可以使用此 Python 程序向元组添加元素。

• Python 3

![Image](img/image-191.emf)

结果：

![Image](img/image-192.emf)

### 从多种数据类型创建元组。

元组可以包含任意数量的元素和任何形式的数据（如字符串、整数、列表等）。虽然有点困难，但可以创建只包含一个元素的元组。括号中的一个元素是不够的；需要一个尾随的“逗号”才能将其转换为元组。

• Python 3

![Image](img/image-193.emf)

结果：

![Image](img/image-194.emf)

元组构造挑战：

时间复杂度为 O(1)，辅助空间为 O(n)

### 获取多个元素

大多数情况下，元组包含一系列异构元素，可以通过解包或索引进行检索。元组是不可变的（对于命名元组，甚至可以通过属性访问）。列表的元素通常是同构的，可以通过遍历列表来访问。列表是可修改的。

注意：解包元组时，左侧变量应与提供的元组 `a` 中的值数量匹配。

• Python 3

![Image](img/image-195.emf)

结果：

![Image](img/image-196.emf)

访问元组中的元素可能因多种原因而具有挑战性。

时间复杂度：O (1)

空间复杂度：O (1)

### 多个元素的组合

连接两个或多个元组的技术称为连接。使用“+”运算符进行连接。元组总是从原始元组的末尾开始连接。其他算术运算不适用于元组。

列表和元组不能连接；只有相同的数据类型才能在不产生错误的情况下连接。

![`media.geeksforgeeks.org/wp-content/uploads/Tuple-Concatenation-1.jpg`](img/image-10.jpeg)

• Python 3

![Image](img/image-197.emf)

结果：

![Image](img/image-198.emf)

时间复杂度：O (1)

额外空间：O (1)

### 分割元组

切片用于从元组中检索特定范围或切片的子元素。列表和数组也可以通过切片进行分割。虽然切片允许检索一组元素，但列表中的索引只允许检索单个元素。

注意：也可以使用负增量值反转元组的顺序。

![`media.geeksforgeeks.org/wp-content/uploads/Slicing-of-Tuple-1.jpg`](img/image-11.jpeg)

• 遍历/搜索元组中成员的复杂度

Python 3：

![Image](img/image-199.emf)

![Image](img/image-200.emf)

时间复杂度：O(1) 空间复杂度：O (1)

### 删除元组

元组是不可变的，因此不能删除其任何组件。使用 `del()` 方法会删除整个元组。

注意：删除后打印元组会产生错误。

Python

![Image](img/image-201.emf)

```
Traceback (most recent call last):
  File "/home/efa50fd0709dec08434191f32275928a.py", line 7, in <module>
    print(Tuple1)
NameError: name 'Tuple1' is not defined
```

![Image](img/image-202.emf)

### 列表与元组：

![Image](img/image-203.emf)

## Python 从列表中删除所有空元组。

在本章中，我们将了解如何从给定的元组列表中删除空元组。我们将探索使用不同技术和方法在 Python 中删除元组的不同方法。示例：

![Image](img/image-204.emf)

### 方法一：运用列表推导式的概念

• Python 3

![Image](img/image-205.emf)

结果：

![Image](img/image-206.emf)

### 方法二：使用 `filter()` 方法。

通过将 `None` 作为参数传递给 Python 内置函数 `filter()`，我们可以过滤掉空元素。所需结果仅在 Python 2 中显示，因为 Python 3

![Image](img/image-207.emf)



![Image](img/image-208.emf)

会产生一个生成器，不过此技术兼容 Python 2 及以上版本。与列表推导式相比，`filter()` 更快。让我们观察一下在 Python 2 中执行程序时会发生什么。

• Python

结果：

让我们尝试在 Python 3 及更高版本中运行应用程序，看看会发生什么。如前所述，在 Python 3 中运行程序时会返回一个生成器。

Python 3

![Image](img/image-209.emf)

输出：

"filter object at 0x7fe26eb0f3c8"

使用 `len()` 函数是方法 #3。

• Python3

![Image](img/image-210.emf)

结果

![Image](img/image-211.emf)

# 第 7 章

# Python 集合

集合是 Python 中一种无序、可迭代、可变的数据类型集合，没有重复元素。集合可以包含多种元素，但元素没有预定义的顺序。集合的主要优势在于它有一种高度优化的方式来确定某个元素是否包含在集合中，这是它相对于列表的主要优点。

## 创建集合

可以使用内置的 `set()` 函数，通过将序列括在花括号中并用逗号分隔，来从可迭代对象或序列生成集合。

因为集合是可变的，所以它不能包含像列表或字典这样的可变项。

• Python3

![Image](img/image-212.emf)

结果

![Image](img/image-213.emf)

集合只包含唯一的项，但在创建集合时，也可以传入多个重复值。集合中元素的排列是任意且固定的。集合中的项不必是相同类型；可以向集合提供混合数据类型的不同值。

• Python3

![Image](img/image-214.emf)

结果

![Image](img/image-215.emf)

使用不同技术创建集合

• Python3

![Image](img/image-216.emf)

结果

{1, 2, 3}

向集合中添加元素

使用 `add()` 方法

可以使用集合内置的 `add()` 函数向其添加元素。使用循环而不是 `add()` 方法（一次只能添加一个元素）可以一次添加多个元素。

请注意，虽然元组可以被添加（因为它们是不可变的，因此是可哈希的），但列表不能作为元素添加到集合中，因为它们是不可哈希的。

• Python3

![Image](img/image-217.emf)

结果

![Image](img/image-218.emf)

`update()` 方法用法

`update()` 函数用于添加两个或多个组件。除了其他集合外，`update()` 方法还接受列表、字符串、元组和其他输入。在所有这些情况下都避免使用重复元素。

• Python3

![Image](img/image-219.emf)

结果

![Image](img/image-220.emf)

访问集合

由于集合是无序的，因此无法通过使用索引来访问集合项，因为它们没有索引。但是，你可以使用 `for` 循环遍历集合元素，或使用 `in` 关键字检查某个特定值是否包含在集合中。

• Python3

![Image](img/image-221.emf)

结果

![Image](img/image-222.emf)

从集合中删除元素

使用 `delete()` 或 `discard()` 方法：

可以使用内置的 `remove()` 函数从集合中删除元素，但如果该元素不在集合中，则会引发 `KeyError`。使用 `discard()` 函数可以从集合中删除元素而不会引发 `KeyError`；否则，该元素将保持不变。

• Python3

![Image](img/image-223.emf)

结果

![Image](img/image-224.emf)

使用 `pop()` 方法：`pop()` 函数用于从集合中删除并返回一个元素时，只删除集合中的最后一个元素。

如果集合是无序的，则无法通过使用 `pop()` 函数来判断弹出了哪个元素。

• Python3

![Image](img/image-225.emf)

结果

![Image](img/image-226.emf)

使用 `clear()` 函数：`clear()` 函数用于删除集合中的所有元素。

• Python3

![Image](img/image-227.emf)

结果

![Image](img/image-228.emf)

Python 仅支持那些在不改变其应用的冻结集或集合的情况下返回结果的方法和运算符。冻结集是不可变对象。集合的组件可以随时更改，但冻结集的组件在创建后不会更改。

如果未提供参数，则返回一个空的 `frozenset`。

• Python 3

![Image](img/image-229.emf)

输出

![Image](img/image-230.emf)

将对象类型转换为集合

Python 3

![Image](img/image-231.emf)

`my list`、`my str` 和 `my dict` 作为集合输出以下值：1, 2, 3, 'f', 'G', 'r', 'o' ,'s', 和 'e'。

集合过程

![Image](img/image-232.emf)

Python 字典与其他只能存储单个值作为元素的数据类型不同，Python 中的字典是一种无序的数据值集合，用于存储像映射一样的数据值。

Python 字典示例 字典包含一个 `key:value` 对。为了使字典更高效，提供了键值对。

• 使用以下方式创建字典

Python 3

![Image](img/image-233.emf)

![Image](img/image-234.emf)

在 Python 中，可以通过将元素列表括在花括号内并用逗号分隔来创建字典。字典存储值对，其中一个对元素是键，另一个是其 `key:value`。与不能重复且必须是不可变的键不同，字典中的值可以是任何数据类型，并且可以重复。

请注意，字典键区分大小写；同名但大小写不同的键将被区别对待。

• Python 3 中的内置函数 `dict` 也可以生成字典。只需将两个花括号放在一起即可得到一个空字典。

• Python 3

![Image](img/image-235.emf)

输出：

![Image](img/image-236.emf)

字典创建复杂度：

时间复杂度为 `O(len(dict))`。

空间复杂度为 `O(n)` 嵌套字典。

• Python 3

![Image](img/image-237.emf)

输出：

![Image](img/image-238.emf)

1: "Geeks," 2: "For," 3: "A": "Welcome," B: "To," 和 C: "Geeks"

使用新词扩展字典

可以使用多种方法添加项。例如，通过同时定义值和键，`Dict[Key] = "Value,"` 可以一次向字典添加一个值。使用内置的 `update()` 方法，可以修改字典中的现有值。也可以使用嵌套键值扩展现有字典。

注意：添加值时，如果键值组合已存在，则更新该值。如果不存在，则向字典添加新的键和值。

• Python 3 中向字典添加元素的复杂度

时间复杂度：`O(1)/O(n)`

空间复杂度：`O(1)`

![`media.geeksforgeeks.org/wp-content/uploads/Dictionary-Creation-1.jpg`](img/image-12.jpeg)

访问字典的组件

要访问字典的项，请引用其键名。方括号可用作键。

• Python 3

![Image](img/image-239.emf)

输出：

{1: 'Geeks', 2: 'For', 3: {'A': 'Welcome', 'B': 'To', 'C': 'Geeks'}}

还有一个名为 `get()` 的方法，可用于从字典中获取条目。

此方法在将键作为参数后返回该值。

访问字典元素：复杂度

时间复杂度：`O(1)` 空间复杂度：`O(1)`

使用以下方式访问嵌套字典元素

Python 3

![Image](img/image-240.emf)

![Image](img/image-241.emf)

使用索引 `[]` 技术获取嵌套字典中任何键的值。

• Python 3

![Image](img/image-242.emf)

输出

![Image](img/image-243.emf)

: 1: "Geeks" Geeks

字典方法

`get()` 根据其键返回键的值；`copy()` 返回字典的副本；`items()` 返回一个包含每个键值对元组的列表；`keys()` 返回一个包含字典键的列表。



以下两个函数用于移除指定键的元素：`pop()` 和 `popitem()`。

• `update()` - 用提供的键值对更新字典。

• `values()` - 提供字典所有值的列表。

• Python3

![Image](img/image-244.emf)

## Python 中的数组作为输出

![Image](img/image-245.emf)

一组存储在连续内存区域中的项目被称为数组。其目的是将相同类别的对象分组存储。因此，通过简单地将一个偏移量加到一个基值（即数组第一个元素存储的内存地址，通常用数组名表示）上，就可以更容易地确定每个元素的位置。

为了简单起见，想象一段楼梯，每一步上放着一个值（比如，你的一个朋友）。只需知道他们还剩多少步要走，就可以在这里找到你的任何一个朋友。Python 有一个名为`array`的模块可以处理数组。当我们只需要处理特定数据类型的值时，它们可能会很有用。用户可以将列表用作数组。然而，用户无法限制存储在列表中的元素类型。使用`array`模块创建的数组的所有元素必须是相同类型。

### 创建数组

在 Python 中，通过导入`array`模块来创建数组。可以使用语法`array(data type, value list)`创建数组，它接受两个参数：一个数据类型和一个值列表。

• 在 Python 3 中创建数组的复杂度：

时间复杂度 O(1)

额外空间：O(n)

可以使用以下列出的数据类型来创建各种其他数据类型。

### 向数组添加元素

可以使用内置的`insert()`函数向数组添加元素。`insert`命令可以向数组添加一个或多个数据元素。根据需要，可以在数组的开头、结尾或任何指定索引处插入新元素。也可以使用`append()`函数将参数中指定的值添加到数组的末尾。

• Python 3

![Image](img/image-246.emf)

结果：

{1: 'Geeks'}

Geeks

For

向数组添加元素的复杂度：

时间复杂度：O(1)/O(n)（在数组末尾插入元素为 O(1)，在数组开头和整个数组中插入元素为 O(n)）

额外空间：O(1)

### 访问数组的元素

要访问数组的项目，请引用索引号。要访问数组中的特定项目，请使用索引运算符`[]`。索引必须是整数。

• Python 3

![Image](img/image-247.emf)

结果：

![Image](img/image-248.emf)

访问数组中的元素很困难，原因如下：

时间复杂度：O(1)

额外空间：O(1)

![`media.geeksforgeeks.org/wp-content/uploads/CommonArticleDesign1-min.png`](img/image-17.png)

### 从数组中移除元素

可以通过使用数组内置的`remove()`函数来移除元素，但是，如果该元素在集合中不存在，则会引发错误。由于`Remove()`方法一次只移除一个元素，因此使用迭代器来删除一系列元素。但是，默认情况下，`pop()`函数只移除数组的最后一个成员。要从数组的特定位置移除一个元素，需要将该元素的索引作为参数提供给`pop()`方法。

注意：列表的`Remove`函数只消除搜索元素的第一个实例。

![Image](img/image-249.emf)

![Image](img/image-250.emf)

• 在 Python 3 中从数组移除元素的复杂度：

时间复杂度：O(1)/O(n)（从数组末尾删除元素为 O(1)，从数组开头和所有元素中删除元素为 O(n)）。

额外空间：O(1)

![`media.geeksforgeeks.org/wp-content/uploads/CommonArticleDesign2-min.png`](img/image-18.png)

### 分割数组

有几种方法可以打印 Python 数组中的整个元素数组，但我们使用切片操作来显示数组中选定范围的元素。使用冒号（`:`）对数组进行切片操作。使用`[:Index]`打印从开头到范围的元素，`[:-Index]`打印从范围到末尾的元素，`[Index:]`打印从特定索引到末尾的元素，`[Start Index:End Index]`打印范围内的元素，`[:]`使用切片操作打印整个列表。此外，使用`[::-1]`以相反顺序打印整个数组。

• Python3

![Image](img/image-251.emf)

结果

![Image](img/image-252.emf)

### 在数组中搜索特定元素

我们使用 Python 内置的`index()`方法在数组中搜索特定元素。此方法返回参数中提到的值第一次出现的索引。

• Python 3

![Image](img/image-253.emf)

结果：

![Image](img/image-254.emf)

在数组中搜索成员很困难，因为：

时间复杂度：O(n)

额外空间：O(1)

### 更新数组元素

要更新数组中的元素，我们只需将新值分配给要更改的目标索引。

使用以下方式更新数组中成员的复杂度

![`media.geeksforgeeks.org/wp-content/uploads/CommonArticleDesign3-min.png`](img/image-19.png)

Python 3：

![Image](img/image-255.emf)

![Image](img/image-256.emf)

![Image](img/image-257.emf)

![Image](img/image-258.emf)

时间复杂度：O(n)

额外空间：O(1)

![Image](img/image-259.emf)

![Image](img/image-260.emf)

# 第 8 章：Python 中的控制流

在现实生活中，有时我们必须做出选择，并根据这些选择来决定下一步做什么。编程中也会遇到类似的情况，我们必须做出选择，然后根据这些选择执行接下来的代码块。编程语言使用决策语句来确定程序的执行流程。

Python 使用`if-else-elif`表达式来做决策。

最简单的决策语句是“if”语句。它用于确定是否执行特定的语句或语句块，即，如果特定条件为真，是否执行语句块。

语法：

如果条件为真，则将执行以下语句。

此评估的结果对于条件将是真或假。如果语句支持布尔值，当值为真时，它将执行其下方的语句块，否则不会。我们也可以在条件中使用括号（"("或")"）。

众所周知，Python 使用缩进来区分代码块。因此，如下例所示，if 语句下的代码块将被识别：

![Image](img/image-261.emf)

### Python if 语句流程图

![if-statement-in-python](img/image-13.jpeg)

### Python if 语句示例

Python 3

![Image](img/image-262.emf)

输出

If, I'm not in.

因为 if 语句的条件为假。因此，执行 if 语句之后的代码块。

### if-else

单独的 if 语句表明，如果条件为真，将执行一个语句块，如果为假，则不会执行。但是，如果条件为假而我们想采取另一个行动呢？这时就引入了 else 语句。如果条件为假，我们可以将 else 语句与 if 语句结合使用来执行一段代码。

语法：

![Image](img/image-263.emf)

### Python if-else 语句流程图

![if-else-statement in python](img/image-14.jpeg)

### Python if-else 语句示例 1

Python 3

输出：只要 if 语句中的条件为真，在调用不在块中的语句（没有空格）后，else 语句之后的代码块就会运行。

Python 列表推导式中的 if else，如示例 2 所示。

### 嵌套 if

Python 3

![Image](img/image-264.emf)

输出

![Image](img/image-265.emf)



# Python 控制流与循环

## 嵌套 If 语句

一个作为另一个 `if` 语句目标的 `if` 语句被称为嵌套。`if` 语句可以通过将一个放在另一个内部来嵌套。是的，Python 允许我们将一个 `if` 语句堆叠在另一个内部。因此，我们可以在一个 `if` 语句内部嵌套另一个。

### 语法

![Python 嵌套 If 语句流程图](img/image-263.emf)
![Python 中的 if-else 语句](img/image-14.jpeg)

### 示例：Python 嵌套 if 输出

```python
# Python3
```

![Image](img/image-264.emf)
![Image](img/image-265.emf)

## If-Else 链

用户可以在这里从多种替代方案中选择。`if` 语句从下往上执行。当控制 `if` 的条件之一满足时，与该 `if` 关联的语句被执行，梯子的其余部分被跳过。如果没有任何条件满足，则执行最后的 `else` 语句。

![Image](img/image-266.emf)
![Image](img/image-267.emf)

### 语法

![Python if-then-else 语句流程图](img/image-268.emf)
![嵌套 if](img/image-15.jpeg)

### Python if else 表达式示例

```python
## Python 3
```

![Image](img/image-269.emf)

### 输出

![Image](img/image-270.emf)

## 简写 If 声明

当 `if` 块只需要执行一条语句时，可以使用简写 `if`。语句和 `if` 语句可以放在同一行。

### 语法

`if condition: statement`

### 示例：Python if 简写

```python
## Python 3
```

输出：`i` 小于 15。

## 简写 If-Else 子句

当 `if` 和 `else` 块中只需要执行一条语句时，可以使用此方法将 `if-else` 语句写在一行上。

### 语法

![Image](img/image-271.emf)

### 示例：Python 的 if/else 简写

```python
# Python3
```

![Python 中的 if-else-if 梯子](img/image-16.jpeg)

## Python 比较运算符链接

在编程语言中，检查两个以上的条件是相当常见的。让我们想象一下我们希望检查以下情况：

`a < b < c`

以下是最典型的语法：

```python
if a == b and b == c:
```

这可以通过利用比较运算符链接在 Python 中更有效地编写。以下可以用来表示一个运算符链：

```python
if a < b < c: {.....}
```

根据 Python 中的关联性和优先级，所有比较操作在 Python 中具有相同的优先级，该优先级低于任何算术、移位或位运算。表达式如 `a`、`b` 和 `c` 也具有标准的数学解释，这与 C 不同。

### Python 比较运算符列表

在比较运算符中，链接：

1.  比较产生布尔值，`True` 或 `False`。
2.  比较可以任意链接。例如，`x < y == z` 类似于 `x < y and y == z`，但是 `y` 只被求值一次。（然而，在这两种情况下，当 `x < y` 被确定为假时，`z` 根本不会被检查。）
3.  如果 `a`、`b`、`c`、...、`y`、`z` 是表达式，`op1`、`op2`、...、`opN` 是比较运算符，那么 `a op1 b op2 c ... y opN z` 等效于 `a op1 b and b op2 c and ... y opN z`，但每个表达式只被求值一次。
4.  此外，`Op1 Op2 Op3` 是允许的，因为它不表示 `a` 和 `c` 之间的任何比较。

```python
# Python
```

### 结果

```
i is 20
```

### 另一个示例

```python
# Python
```

### 输出

```
True
False
```

## Python 中的 For 循环

Python `for` 循环用于顺序迭代可迭代对象，如字符串、元组、列表、集合或字典。

Python 中没有等效的 `for (i=0; i<n; i++)` 循环。其他语言中的每个循环都类似于英语中的 "for" 循环。学习如何使用 `for` 循环进行顺序遍历。

请注意，Python 中的 `for` 循环仅实现基于集合的迭代。

### 语法

```python
for var in iterable:
    statement
```

### For 循环图

![Python For 循环](img/image-17.jpeg)

在这种情况下，可迭代对象是项目集合，如列表和元组。对于可迭代对象中的每个项目，`for` 循环内的缩进语句再次被执行。每次执行循环时，变量 `var` 被设置为可迭代对象中下一个项目的值。

### Python for 循环示例

#### 示例 1：在 Python 列表中使用 For 循环

```python
## Python 3
```

### 输出

```
Geeks
for
geeks
```

#### 示例 2：在 Python 字典中使用 For 循环

```python
# Python3
```

### 输出

![Image](img/image-276.emf)

#### 示例 3：在 Python 字符串中使用 For 循环

```python
## Python 3
```

![Image](img/image-277.emf)
![Image](img/image-278.emf)

## 循环控制语句

循环控制语句将执行从正常路径转移。当执行退出作用域时，该作用域内产生的所有自动对象都将被删除。Python 支持以下控制语句。

### Continue 语句

Python 中的 `continue` 命令将光标移回循环的开始。

#### 示例：带 Continue 语句的 Python for 循环

```python
## Python 3
```

### 输出

![Image](img/image-280.emf)

### Break 语句

Python 中的 `break` 语句从循环中移除控制。

#### 示例：带 Break 语句的 Python For 循环

```python
# Python3
```

### 输出

![Image](img/image-282.emf)

### Pass 语句

编写空循环语句。`pass` 也用于类、函数和空控制语句。

#### 示例：使用 Pass 语句的 Python For 循环

```python
## Python 3
```

### 输出

```
Last Letter : s
```

## Python 的 range() 方法

当用户需要执行预定次数的活动时，他们可以使用 Python 中的内置 `range()` 方法。Python (2.x) 中的 `xrange()` 函数在 Python (3.x) 中简称为 `range()`。

使用 `range()` 方法创建一系列数字。用户可以通过改变传递给函数的参数数量来指定该数字序列的起点和终点以及每个数字之间的差值大小。`range()` 的三个主要参数是：

- **start:** 作为返回整数序列起点的整数。
- **stop:** 序列中必须出现的整数。整数范围在 `stop – 1` 结束。
- **step:** 确定序列中每个整数之间增量的整数值。

### 示例：Python 中 for 循环中的 range 函数

```python
# Python3
```

### 输出

![Image](img/image-285.emf)

## 带 else 的 Python for 循环

在大多数编程语言（C/C++、Java 等）中，`else` 语句的使用随着 `if` 条件语句的引入而受到限制。但 Python 也允许我们将 `for` 循环与 `else` 条件结合使用。

**注意：** 只有当循环未被 `break` 语句终止时，才会执行 `for`/`while` 后面的 `else` 块。

```python
## Python 3
```

### 输出

![Image](img/image-287.emf)

## Python 中的循环技术

Python 提供了内置函数，允许在一系列顺序容器中使用多种循环策略。这些技术对于需要特定循环方法且保持代码通用结构的项目特别有益，例如竞争性编程。与传统循环方法相比，无需声明额外变量，从而节省了大量时间和内存。

### 它们在哪里使用？

不同的循环策略主要在我们实际上不需要改变主容器的结构和顺序的情况下有用；相反，我们只需要打印元素以供一次性使用，而无需对容器进行就地更改。这有时可以用来节省时间。

以下是一些使用 Python 数据结构的循环策略：



# Python 循环与函数

## 循环方法

### 方法 1：使用 `enumerate()`

`enumerate()` 用于遍历容器，输出每个索引的编号和内容。

根据 Python 3，最佳编码平台是 Geeks for Geeks。

![Image](img/image-288.emf)

输出。

![Image](img/image-289.emf)

![Image](img/image-290.emf)

Geeks for Geeks 是最佳编码平台

### 方法 2：使用 `zip()`

使用 `zip()` 合并两个相似的容器（列表-列表或字典-字典）并按顺序打印值。只有当较小的容器为空时，循环才会继续。以下是 `zip()` 和 `enumerate()` 的详细解释。

**示例**

• Python3

![Image](img/image-291.emf)

输出：

![Image](img/image-292.emf)

### 方法 3：使用 `iteritem()`

此方法在 Python 3 之前使用，使用 `iteritems()` 遍历字典并依次打印每个键值对。

### 方法 4：使用 `items()`

第四种方法涉及使用 `items()`，与 `iteritems()` 相比有一些缺点，但在字典上实现了相同的目的。

• 耗时较多。在大型字典上调用需要大量时间。

• 需要大量内存。有时使用字典会调用两倍的内存。

**示例 1：** 使用 `iteritems` 产生的键值对是 `geeks for only geeks`。

Python 3

![Image](img/image-293.emf)

**示例 2：**

Python 3

![Image](img/image-294.emf)

输出：

![Image](img/image-295.emf)

### 方法 5：使用 `sorted()`

使用 `sorted()` 按排序顺序打印容器。它只打印一次容器的排序顺序，而不是对容器进行排序。通过结合使用 `set()` 可以消除重复出现。

**示例 1：**

Python 3

![Image](img/image-296.emf)

输出

![Image](img/image-297.emf)

### 方法 6：使用 `reversed()`

使用 `reversed()` 按相反顺序输出容器的值。它不对初始列表进行任何修改。

**图 1：**

• Python 3

![Image](img/image-300.emf)

结果：

![Image](img/image-301.emf)

**图 2：**

Python 3

![Image](img/image-302.emf)

输出为

7

4

1.

### 循环方法总结

• 这些方法需要更少的编码时间，并且易于使用。

• 与 `for` 和 `while` 循环不同，这些循环方法不需要以任何方式改变容器的结构。它们包含明确说明预期用途的术语。而 `for` 和 `while` 循环不允许预测或猜测，并且难以一目了然地理解。

• 使用循环技术而不是 `for` 和 `while` 循环会导致更紧凑的代码。

# 第 9 章 Python 函数

## 函数定义

Python 函数是一组返回特定任务的行。

其思想是将相似或频繁执行的活动分组到一个函数中，这样，我们就不必为不同的输入重复编写相同的代码，而是可以通过函数调用重复使用其中包含的代码。

## Python 函数语法

![Python Functions](img/image-20.png)

## 创建 Python 函数

可以使用 `def` 关键字编写 Python 函数。

• Python3

![Image](img/image-303.emf)

## 调用 Python 函数

创建函数后，可以通过使用函数名称，后跟包含函数特定参数的括号来调用它。

• Python 3

![Image](img/image-304.emf)

结果：

Welcome to GFG

## 定义和使用参数化函数

如果您熟悉 C/C++ 或 Java，您可能考虑函数的返回类型和参数的数据类型。Python 也允许这样做（特别是对于 Python 3.5 及以上版本）。

### 带参数的 Python 函数语法

![Image](img/image-305.emf)

以下示例使用了您将在本书后面发现的参数，允许您在必要时重新访问它。对于那些具有 C/C++ 或 Java 等语言先验知识的人，这里进行了定义。

• Python3

![Image](img/image-306.emf)

输出：

20 是 5 和 15 相加的结果。

这里有一些更多的实例：

**注意：** 为了练习，请将以下使用语法 1 定义的示例调整为语法 2。

• False Python 3

![Image](img/image-307.emf)

输出

## Python 函数的实参

提供给函数括号的值称为实参。可以向函数传递任意数量的参数，每个参数用逗号分隔。

在这个例子中，我们将创建一个简单的函数来确定参数整数是偶数还是奇数。

Python 3

![Image](img/image-308.emf)

输出

是偶数

和奇数。

## 不同类型的参数

调用函数时，Python 允许传递各种类型的参数。让我们更深入地了解每种类型。

### 默认参数

默认参数是在函数调用未指定值时采用默认值的参数。下面的示例演示了默认参数。

• Python3

![Image](img/image-309.emf)

结果

![Image](img/image-310.emf)

就像 C++ 默认参数一样，函数中的任何数量的参数都可以有默认值。但是，一旦我们有了默认参数，其右侧的所有参数都必须有默认值。

### 关键字参数

允许调用者定义参数名称和值的目的是消除调用者记住参数顺序的要求。

• Python3

![Image](img/image-311.emf)

结果

![Image](img/image-312.emf)

### 可变长度参数

在 Python 中，我们可以使用特殊符号向函数传递可变数量的参数。一对独特的符号是：

非关键字参数（`*args`）和 `**kwargs`（关键字参数）

**示例 1：** Python 输出和可变长度非关键字参数

![Image](img/image-313.emf)

![Image](img/image-314.emf)

**示例 2：** 可变长度关键字参数

• Python 3

![Image](img/image-315.emf)

![Image](img/image-316.emf)

## 文档字符串

文档字符串（Docstring）是函数后出现的第一个字符串。用于描述函数的工作方式。虽然不是必需的，但在函数中使用文档字符串被认为是一个好主意。

要打印函数的文档字符串，请使用以下语法：

`print(function_name.__doc__)`

**示例：** 为函数添加文档字符串。

• Python3

![Image](img/image-317.emf)

结果

判断数字是偶数还是奇数的能力。

## Python 函数返回语句

函数 `return` 语句用于结束函数，将控制权返回给函数的调用者，并返回作为输入传递的值或数据。

语法：`return [expression_list]`

`return` 语句中可以包含在函数执行结束时返回的变量、表达式或常量。如果未满足上述任何条件，则返回 `None` 对象。

**示例：** Python 函数的返回语句

• Python3

![Image](img/image-318.emf)

输出

4

16

## 按值传递还是按引用传递

请记住，Python 函数中的每个变量名都充当引用。每当将变量发送到函数时，都会创建对该对象的更新引用。Python 的参数传递等同于 Java 的引用传递。

• Python 3

![Image](img/image-319.emf)

输出：

[20, 11, 12, 13, 14, 15]

当我们传递引用并将接收到的引用更改为不同的值时，传递和接收参数之间的链接就会断开。考虑以下程序作为示例：

• Python 3

![Image](img/image-320.emf)

输出

(10, 11, 12, 13, 14, 15)

另一个示例表明，如果我们分配一个新值，引用链接就会断开（在函数内部）。

• Python3

![Image](img/image-321.emf)

结果

10

## 练习

尝试预测以下代码的结果。



# Python3

![Image](img/image-322.emf)

输出

2

3

## Python 中的匿名方法

Python 中的匿名函数是指没有名称的函数。众所周知，`lambda`关键字用于构造匿名函数，而`def`关键字用于定义常规函数。更多信息请参见此处。

## Python 3

![Image](img/image-323.emf)

输出：

343

343

## Python 中的函数内函数

“内部函数”或“嵌套函数”是指在另一个函数内部定义的函数。嵌套函数可以访问其外围作用域中的变量。内部函数用于将它们与函数外部发生的任何事情隔离开来。

• Python 3 的

![Image](img/image-324.emf)

## *args 和 **kwargs

本书将讨论 Python 参数`**`（双星号/星号）和`*`（星号/星号）的功能。我们还将在此处介绍一些 Python `args`和`kwargs`示例。使用特定符号，我们可以向函数提供可变数量的参数。

一对特殊的符号是：

![`media.geeksforgeeks.org/wp-content/uploads/20200907141910/keyword-300x176.PNG`](img/image-21.png)

可以使用以下特殊符号传递参数：`*args`（非关键字参数）和`**kwargs`（关键字参数）

当我们不确定应向函数提供多少个参数时，我们使用“通配符”或`*`符号，如下所示：`*args` 或 `**kwargs`。

### 描述 Python *args。

要在 Python 中向函数传递可变数量的参数，请在函数规范中使用特殊语法`*args`。它用于传递可变长度、无关键字的参数列表。

• 按照惯例，符号`*`通常与单词`args`一起用于接收可变数量参数的语法中。

• 使用`*args`，你可以接受比之前定义的形式参数数量更多的参数。使用`*args`，你可以向当前的形式参数添加任意数量的额外参数（包括零个额外参数）。

• 例如，我们希望创建一个`multiply`函数，该函数可以同时乘以任意数量的输入。你可以使用`*args`来实现它。

• 通过使用`*`，我们与`*`关联的变量变得可迭代，从而允许你对其执行`map`和`filter`等高阶函数。

### 用作示例 1 的 Python 程序，演示用于可变数量参数的*args

```python3
![Image](img/image-325.emf)
```

输出

![Image](img/image-326.emf)

### 用作示例 2 的 Python 程序，演示带有额外初始参数的*args

• Python3

![Image](img/image-327.emf)

输出：

![Image](img/image-328.emf)

### Python 中的**kwargs 是什么？

Python 函数定义可以使用特殊语法`**kwargs`发送关键字化的、可变长度的参数列表。使用双星号，我们使用名称`kwargs`。双星号能够传递关键字参数（以及任意数量的关键字参数）是造成这种情况的原因。

• 关键字参数用于在将变量传递给函数之前为其命名。

• `kwargs`可以被视为一个字典，将每个术语与传递给它的值相关联。因此，当我们遍历它们时，`kwargs`的打印顺序似乎没有任何顺序。

### 用作示例 1 的 Python 程序，演示用于可变数量关键字参数的*kwargs。

这里，函数调用的关键字化可变长度参数由`**kwargs`接受。当`first=`时，`first`是键，`"Geeks"`是值。简单来说，我们赋值给谁很重要，我们赋的值有价值。

• Python 3

![Image](img/image-329.emf)

结果：

![Image](img/image-330.emf)

### 用作示例 2 的 Python 程序，演示用于可变数量关键字参数加一个额外参数的**kwargs。

唯一的区别是我们现在允许位置参数代替非关键字参数（`myFun`中的`arg1`）。同样，我们传递的关键字参数由`**kwargs`识别。很简单，对吧？

• Python 3

![Image](img/image-331.emf)

输出：

![Image](img/image-332.emf)

### 同时使用*args 和**kwargs 调用方法

示例 1：在这种情况下，传递给`myFun`函数的参数是`*args`和`**kwargs`。当我们向`myFun`传递`*args`时，它仅仅意味着我们传递了`args`中包含的位置参数和可变长度参数。因此，`"geeks,"`、`"for,"`和`"geeks"`分别传递给参数 1、2 和 3。如果我们向`myFun`提供`**kwargs`作为参数，它会接受关键字参数。这里，`"arg1"`作为键，`"Geeks"`作为值提供给`arg1`，就像`"for"`和`"Geeks"`为`arg2`和`arg3`做同样的事情一样。在传递所有数据后，我们打印所有数据。

• Python 3

![Image](img/image-333.emf)

输出：

![Image](img/image-334.emf)

示例 2：在这种情况下，传递给`myFun`函数的参数是`*args`和`**kwargs`。其中`first="Geeks,"`、`mid="for,"`和`last="Geeks"`作为`**kwargs`提供并在同一行打印，而`"geeks,"`、`"for,"`和`"geeks"`作为`*args`传递。

• Python 3

![Image](img/image-335.emf)

输出：

![Image](img/image-336.emf)

## Python 中的全局变量和局部变量

全局变量在任何函数之外定义，具有全局作用域，而局部变量在函数内部定义，其作用域仅限于该函数。换句话说，我们可以说，虽然全局变量可以在整个程序和所有函数中访问，但局部变量只能在初始化它们的函数内部访问。局部变量是在函数内部创建的变量，仅属于该函数。它不能在函数外部的任何地方访问。让我们看看局部变量的创建。

作为示例，创建局部变量。

• Python3

![Image](img/image-337.emf)

结果

我珍爱 Geeksforgeeks。

让我们看看如果我们尝试在函数外部使用这个局部变量会发生什么。

示例：

Python 3

![Image](img/image-338.emf)

![Image](img/image-339.emf)

### 全局变量

这些是在任何函数内部和外部都可用的变量，并且在任何函数之外定义。让我们看看全局变量的创建。

创建和使用全局变量的示例

• Python3

![Image](img/image-340.emf)

结果

![Image](img/image-341.emf)

变量`s`在函数内部和外部都被使用，并被指定为全局变量。

由于没有局部变量，将使用全局变量的值；但是，局部变量和全局变量必须具有相同的名称。

如果一个变量在全局和函数内部都初始化了会怎样？如果我们更改函数`f()`内部变量的值会发生什么？现在的问题是，局部变量是否会对全局变量产生任何影响，反之亦然。它是否也会影响全局变量？以下代码片段用于测试它：

• Python3

![Image](img/image-342.emf)

结果

我也是。

我珍爱 Geeksforgeeks。

如果在函数作用域内也定义了同名变量，它将只打印函数内部提供的值，而不是全局值。

如果我们尝试在函数内部修改全局变量的值会怎样？让我们通过下面的例子来研究一下。

示例：

• `UnboundLocalError`：局部变量 `"s"` 在赋值前被引用

Python 3

![Image](img/image-343.emf)

为了使上述应用程序运行，我们必须使用`"global"`关键字。那么，这个`global`关键字是什么？



# 第 10 章：如何使用 Python 创建和操作 SQL 数据库

只有在函数内对全局变量进行赋值或修改时，才需要使用`global`关键字。对于打印和访问操作，则无需使用`global`。由于在`f()`内部对`s`进行了赋值，Python“假定”我们想要一个局部变量，这就是第一行代码报错的原因。如果在函数内部修改或创建一个变量，而该变量未被定义为全局变量，它将被视为局部变量。以下示例演示了如何使用`global`关键字来指示 Python 我们希望使用全局变量：

全局术语的使用示例。

• Python3

![Image](img/image-344.emf)

结果

![Image](img/image-345.emf)

现在不再有歧义了。

同时使用全局和局部变量的示例

• Python3

![Image](img/image-346.emf)

结果

![Image](img/image-347.emf)

Python 和 SQL 是数据分析师最重要的两种语言。

在本书中，我将介绍你需要了解的关于连接 Python 和 SQL 的所有知识。

你将学习如何直接从关系型数据库将数据导入机器学习流程，如何将 Python 应用程序中的数据存储到自定义数据库中，以及你能想到的任何其他用例。

我们将一起讨论以下主题：

• 为什么要同时学习 Python 和 SQL？

• 如何设置你的 Python 环境和 MySQL 服务器；

• 在 Python 中连接到 MySQL 服务器；

• 创建新数据库；

• 创建表和表关系；

• 读取数据；

• 向表中填充数据；

• 更新记录；

• 删除记录；

• 从 Python 列表创建记录；

• 创建可复用的函数，以便将来为我们执行所有这些任务。

这里有大量酷炫且有价值的信息。让我们开始吧！

在开始之前快速提醒一下：本书的代码完全可以在一个 Jupyter Notebook 中找到，该 Notebook 位于这个 GitHub 仓库中。强烈建议你继续编码！

## Python 和 SQL：为什么？

Python 对数据分析师和数据科学家有许多好处。由于有各种各样的开源库可用，它对任何数据分析师来说都是一个非常有用的工具。

对于数据分析，我们有`Pandas`、`NumPy`和`Vaex`；对于可视化，我们有`Matplotlib`、`Seaborn`和`Bokeh`；对于机器学习应用，我们有`TensorFlow`、`Scikit-Learn`和`PyTorch`（以及更多更多）。

Python 是目前增长最快的编程语言之一，凭借其（相对）简单的学习曲线和适应性，原因显而易见。

因此，如果我们使用 Python 进行数据分析，考虑所有这些数据的来源就很重要。

尽管数据集的来源范围非常广泛，但数据通常存储在关系型数据库中，尤其是在商业企业中。关系型数据库是一种非常高效、强大且常用的方法，用于生成、读取、更新和删除各种数据。

最流行的关系型数据库管理系统（RDBMS），包括 Oracle、MySQL、Microsoft SQL Server、PostgreSQL 和 IBM DB2，都使用结构化查询语言（SQL）来访问和修改数据。

请记住，由于每个 RDBMS 使用略有不同的 SQL 方言，为一个 RDBMS 编写的 SQL 代码通常无法在另一个 RDBMS 中正常工作，除非进行（通常是最小的）修改。然而，其概念、框架和方法基本相同。

这意味着，对于一名在职数据分析师来说，扎实掌握 SQL 至关重要。如果你知道如何将 Python 和 SQL 结合起来使用，你在处理数据时将拥有更大的优势。

在本文的剩余部分，我们将详细展示如何做到这一点。

## 安装要求和入门

为了跟随本书学习，你必须在计算机上设置好 Python 环境。

虽然有几种方法可以做到这一点，但我使用 Anaconda。如果你需要更多帮助，只需在 Google 上搜索“如何安装 Python”。除了链接的 Jupyter Notebook，也可以使用 Binder 进行编码。

由于 MySQL Community Server 是免费的并且在行业中广泛使用，我们将使用它。如果你使用 Windows，本手册将帮助你进行设置。使用 Mac 和 Linux 的用户也可以在这里找到指南（尽管可能因 Linux 发行版而异）。

在设置好这些之后，我们需要让它们相互通信。

为此，需要安装 MySQL Connector Python 库。要完成此操作，请使用`pip`或遵循以下说明：

```
pip install mysql-connector-python
```

确保你也安装了`pandas`，因为我们将使用它。

```
pip install pandas
```

## 导入库

与每个 Python 项目一样，我们的第一步是导入库。

为了不让其他阅读或审查我们代码的人感到意外，在项目开始时导入我们想要使用的所有库是一个很好的实践。

在本课程中，我们将只使用`pandas`和 MySQL Connector 库。

为了在我们的函数中方便访问，我们单独导入`Error`函数。

## 连接到 MySQL 服务器

![Image](img/image-348.emf)

现在我们的计算机上应该已经安装了 MySQL Community Server。现在我们需要创建一些 Python 代码，使我们能够连接到该服务器。

![Image](img/image-349.emf)

### 我们的 MySQL 服务器连接函数

最好的方法是将这样的代码转换为一个可复用的函数，这样我们就可以用最少的工作量反复重用它。未来的你会感激这一点，因为编写完成后，你可以在所有项目中重用它。

为了更好地理解发生了什么，让我们逐行分析：

第一行列出了函数名（`create_server_connection`）以及它将接受的参数（主机名、用户名和用户密码）。

下一行关闭任何打开的连接，以避免服务器因过多打开的连接而混淆。

下一步是使用 Python 的`try-except`块来处理任何潜在问题。第一部分尝试使用用户提供的参数和`mysql.connector.connect()`方法建立与服务器的连接。如果成功，函数会打印一条愉快的成功消息。

在不幸出现问题的情况下，块的`except`部分会打印 MySQL 服务器返回的错误。

然后，如果连接成功，函数返回一个连接对象。

在实际使用中，我们通过将函数的结果赋值给一个变量来实现这一点，该变量随后作为我们的连接对象。之后，我们可以对其应用不同的方法（如游标）来创建其他有用的东西。

```
create_server_connection = connection("localhost", "root", pw)
```

这里，字符串`root`是 MySQL 服务器的密码，存储在变量`pw`中。

这应该会产生一条成功消息：

![image-146](img/image-22.png)

太棒了！

## 重建数据库

建立连接后，我们现在将在服务器上创建一个新数据库。

在本书中，我们只会执行一次此操作，但我们仍将创建一个可复用的函数，以便我们可以在其他项目中使用它。

![Image](img/image-350.emf)

此函数需要两个参数：`connection`（我们的连接对象）和`query`（一个 SQL 查询，我们将在下一步编写）。通过连接，查询在服务器中执行。

为了创建一个游标对象，我们将`cursor`方法应用于我们的连接对象（MySQL Connector 使用面向对象的编程范式，因此有许多对象从父对象继承属性）。

这个游标对象有各种重要的方法，包括`execute`和`executemany`（我们将在本书中使用它们）。

如果这有帮助，可以想象游标对象让我们能够访问 MySQL 服务器终端窗口中闪烁的光标。




这个，你懂的。

定义查询后，函数随即被调用以构建数据库：

![image-149](img/image-23.png)

本书不会详细介绍这段 SQL 代码的功能，因为我在我的《SQL 入门》系列书籍以及本 GitHub 仓库对应的 Jupyter Notebook 中，已经涵盖了其中使用的所有 SQL 查询。

不过，这大概是你能想到的最简单的 SQL 查询了。如果你能看懂英语，应该就能明白它的作用。

使用上述参数调用 `create database` 函数，就会让我们的服务器创建一个名为 "school" 的数据库。

为什么我们的数据库叫 "school"？现在或许是个好时机，让我们仔细看看本指南中将要使用的具体内容。

## 我们使用的数据库

![ERD](img/image-24.png)

数据库的实体关系图。

我们将按照我上一个系列中的示例，来实践国际语言学校的数据库。这是一所虚构的语言学校，为商业客户提供专业的语言培训。

这张实体关系图（ERD）展示了我们实体（`Teacher`、`Client`、`Course` 和 `Participant`）之间的关系。

本书包含了关于 ERD 是什么、如何创建它以及在开发数据库时需要考虑的因素的所有详细信息。

这个 GitHub 仓库提供了原始的 SQL 代码、数据库需求以及需要输入数据库的数据，但在我们学习本课程的过程中，你也会看到所有这些内容。

## 访问数据库

我们可以更新 `create server connection` 函数，以便直接连接到我们刚刚在 MySQL Server 中创建的数据库。

考虑到一个 MySQL Server 托管多个数据库是可能的，并且实际上相当常见，我们希望始终自动连接到我们感兴趣的数据库。

我们可以这样做：

![Image](img/image-351.emf)

这个函数完全相同，但现在我们将数据库名称作为额外参数提供给 `connect()` 方法。

## 创建查询执行函数

我们将要开发的（目前）最后一个函数是一个至关重要的函数，称为查询执行函数。它将接收我们以字符串形式存储在 Python 中的 SQL 查询，并将它们传递给服务器的 `cursor.execute()` 方法进行处理。

这个函数与我们之前的 `create database` 函数唯一的区别在于，它使用了 `connection.commit()` 方法来确保我们 SQL 查询中指定的命令被执行。

![Image](img/image-352.emf)

这将是我们的主要函数，与 `create db connection` 结合使用，用于构建表、创建这些表之间的关系、向表中添加数据、更新表以及从数据库中删除信息。

这种方法使 SQL 专家能够直接从 Python 脚本中执行他们手头可能有的任何和所有复杂的指令和查询。这可能成为数据管理中一个极其强大的工具。

## 设置表

现在我们的服务器已经准备就绪，我们可以开始执行 SQL 命令并创建我们的数据库了。我们首先要做的是创建相应的表。

我们将从 `Teacher` 表开始。

我们首先将详细描述的 SQL 命令赋值给一个合适的变量名。

![Image](img/image-353.emf)

在这个例子中，我们使用 Python 的三引号多行字符串表示法来保存我们的 SQL 查询，然后使用 `execute query` 函数来执行它。

请记住，这种多行样式的唯一目的是使我们的代码更易于人类理解。如果 SQL 命令以这种方式分散，SQL 和 Python 都不会“在意”。只要语法正确，两种语言都会接受它。

然而，这样做对于提高代码的可读性和清晰度非常有用，方便阅读你代码的人（即使那只是未来的你！）。

SQL 运算符大写也是如此。执行代码的软件不区分大小写，它会将 `CREATE TABLE TEACHER` 和 `create table teacher` 视为相同的指令，尽管这种广泛使用的做法是强烈建议的。

![image-151](img/image-25.png)

运行此代码后，我们收到了成功通知。也可以在 MySQL Server 命令行客户端中确认这一点：

![image-152](img/image-26.png)

太好了！让我们开始创建其余的表。

![Image](img/image-354.emf)

因此，我们四个实体所需的四个表就创建好了。

现在，我们希望定义它们之间的关系并构建另一个表，以管理 `participant` 和 `course` 表之间的多对多关系。

我们采用同样的方法：

![Image](img/image-355.emf)

现在我们的表已经构建完成，必要的约束、主键和外键关系也已添加。

## 填充表

表的下一步是添加一些记录。我们再次使用 `execute query` 将当前的 SQL 命令发送给服务器。让我们再次从 `Teacher` 表开始。

![Image](img/image-356.emf)

这有效吗？可以使用 MySQL 命令行客户端重新检查：

![image-153](img/image-27.png)

看起来不错！

现在填充其余的表。

![Image](img/image-357.emf)

太棒了！我们现在仅使用 Python 命令就创建了一个包含关系、约束和记录的 MySQL 数据库。

为了便于理解，我们采取了这种循序渐进的方式。但此时应该清楚的是，所有内容都可以写入一个单独的 Python 脚本，并使用单个终端命令运行。这很强大。

## 分析数据

我们现在有了一个可用的数据库。作为数据分析师，你可能会在工作的组织中与现有数据库交互。知道如何从这些数据库中提取数据，以便将其放入你的 Python 数据管道中，将非常有价值。我们将立即开始这项工作。

为此，我们需要另一个函数，但这次我们将使用 `cursor.fetchall()` 而不是 `cursor.commit()`。我们正在使用这个函数从数据库读取数据；我们没有进行任何修改。

![Image](img/image-358.emf)

我们将以与 `execute query` 非常相似的方式来实现它。让我们用一个简单的查询来测试一下，看看它的表现。

![Image](img/image-359.emf)

![image-154](img/image-28.png)

正如我们所希望的那样。该函数也可以处理更复杂的查询，比如这个对 `client` 和 `course` 表使用 `JOIN` 的查询。

![Image](img/image-360.emf)

![image-155](img/image-29.png)

做得很好。

为了让这些结果更易于使用或更适合我们修改，我们可能希望以多种形式接收它们，用于我们的 Python 数据管道和流程。

让我们看几个例子，看看我们如何做到这一点。

### 将格式化输出添加到列表

### 从格式化输出创建列表的列表

![Image](img/image-361.emf)

![image-156](img/image-30.png)

### 将格式化输出放入 Pandas DataFrame

![Image](img/image-362.emf)

![image-157](img/image-31.png)

`pandas` 是 Python 数据分析师心爱且可靠的老朋友。我们可以轻松地将数据库的输出转换为 `DataFrame`，然后就有无限的可能性了！

![Image](img/image-363.emf)

![image-158](img/image-32.png)

我希望你能看到可能性正在你面前展开。只需几行代码，我们就能快速轻松地将所有能管理的数据从存储它们的关系数据库中提取出来，放入我们先进的数据分析管道中。这些信息非常有用。

## 维护记录

在维护数据库时，有时需要更新现有记录。我们将在本节中介绍如何操作。





假设 ILS 的现有客户之一——大型商业联合会，正将其总部迁至 `23 Fingiertweg, 14534 Berlin`。作为数据库管理员——也就是我们——在这种情况下需要进行一些调整。

值得庆幸的是，我们可以使用 SQL `UPDATE` 命令和我们的 `execute` 查询函数来完成此操作。

请记住，在这种情况下 `WHERE` 子句至关重要。如果我们运行此查询时不带 `WHERE` 子句，`23 Fingiertweg` 将被更新为 `Client` 表中每条记录的地址。这绝对不是我们想要的结果。

![Image](img/image-364.emf)

还要注意，`UPDATE` 查询中包含了 `WHERE client id = 101` 这个短语。也可以使用 `WHERE client name = "Big Business Federation"`、`WHERE address = "123 Falschungstraße, 10999 Berlin"`，甚至 `WHERE address LIKE "percent Falschung percent"` 这样的表达式。

`WHERE` 子句能够让我们唯一地识别要更新的记录（或多条记录），这一点至关重要。

## 记录删除

在我们的 `execute` 查询函数中使用 `DELETE`，也可以删除记录。

在使用关系数据库时，我们必须谨慎使用 SQL 中的 `DELETE` 操作符。这里没有“您确定要删除此内容吗？”的警告弹窗和回收站，因为这不是 Windows 系统。当我们删除某些内容时，它就真的消失了。

话虽如此，我们偶尔确实需要删除一些东西。为了演示，让我们从 `Course` 数据库中删除一门课程。

首先，让我们花点时间回顾一下我们可用的课程。

![image-174](img/image-33.png)

假设课程 20，“Fortgeschrittenes Russisch”（即“高级俄语”）即将结束，我们需要将其从数据库中删除。

此时，我们如何完成此操作不会让您感到惊讶；我们只需将 SQL 命令保存为字符串，然后将其传递给我们强大的 `execute` 查询函数。

![Image](img/image-365.emf)

让我们验证一下它是否达到了预期效果：

![image-175](img/image-34.png)

正如预期的那样，“高级俄语”课程不再提供。

这同样适用于使用 `DROP TABLE` 和 `DROP COLUMN` 命令删除整个表和列，尽管我们不会在本书中详细介绍这些内容。

不过，请随意尝试它们，因为从一个假设的学校数据库中删除一列或一个表并没有什么区别。在进入生产环境之前，熟悉这些操作是个好主意。

## 天哪，

至此，我们已经能够成功完成持久化数据存储的四个主要操作。

我们现在知道如何：

• 创建全新的数据库、表和记录。

• 从数据库中读取数据，提取数据，并将其存储为各种格式。

• 更新数据库中的现有记录以进行更改。

• 删除不再需要的记录。

能够完成这些事情非常有用。

在结束之前，我们还需要学习最后一个非常有用的技能。

## 从列表创建记录

我们在填充表时发现，可以使用 `execute` 查询函数中的 SQL `INSERT` 命令将记录插入数据库。

鉴于我们使用 Python 来控制 SQL 数据库，如果能够获取一个 Python 数据结构（如列表）并直接将其输入到我们的数据库中，那将非常有帮助。

例如，如果我们想跟踪我们编写的社交媒体程序上的用户活动日志，或者我们创建的 Wiki 上的用户贡献，这可能会派上用场。您可以将其用于许多不同的用途。

如果我们的数据库可能被其他人访问，这种方法也更安全，因为它可以防止 SQL 注入攻击，这种攻击可能会损坏甚至完全破坏我们的数据库。

我们将不再继续使用之前更简单的 `execute()` 方法，而是创建一个使用 `executemany()` 方法的函数。

![Image](img/image-366.emf)

函数创建后，我们必须定义一个 SQL 命令（`'sql'`）和一个我们想要添加到数据库的值列表（`'val'`）。这些值必须保存在元组列表中，因为这是 Python 中通常保存数据的方式。

我们可以编写如下代码将两位新教师添加到数据库：

![Image](img/image-367.emf)

您会看到，我们在 `'sql'` 代码中使用了占位符 `'percent s'` 来表示我们的值。我们打算在 MySQL Python Connector 中对所有数据类型（字符串、整数、日期等）使用 `"percent s"`；它与 Python 中字符串的 `"percent s"` 占位符相似纯属巧合（老实说，有点令人困惑）。

在 Stackoverflow 上，您可能会发现一些问题，人们迷失了方向，试图使用 Python 风格的 `"percent d"` 占位符来表示整数。在这种情况下这将行不通；相反，对于我们要添加值的每一列，我们必须使用 `"percent s"`。

然后，`executemany` 函数获取 `'val'` 列表中的每个元组，用该列的相应值替换占位符，然后为列表中的每个元组执行 SQL 语句。

如果数据格式正确，这可以用于多行数据。为了说明目的，我们将在示例中只添加两位新教授；尽管理论上我们可以添加任意数量的教授。

现在让我们运行此查询，将教师添加到我们的数据库中。

![Image](img/image-368.emf)

![image-177](img/image-35.png)

欢迎 Hank 和 Sue 加入 ILS！

这是另一个非常有用的功能，使我们能够轻松地将 Python 程序和应用程序生成的数据插入到我们的数据库中。

## 结论

本书涵盖了很多内容。

我们学习了如何在 MySQL Server 中建立全新的数据库，向其中添加表，指定这些列之间的关系，以及使用 Python 和 MySQL Connector 将数据加载到这些表中。

在我们的数据库中，我们讨论了如何创建、读取、更新和删除数据。

我们研究了如何从现有数据库中提取数据并将其加载到 pandas DataFrame 中，以便在利用 PyData 栈提供的所有功能的同时，进行分析和其他工作。

另一方面，我们也学习了如何将 Python 程序和应用程序生成的数据写入数据库，以便安全地存储，供后续检索和修改。

# 第 11 章

# 数据科学中的伦理以及数据的正确隐私和使用

数据可用于指导决策并对企业产生重大影响。然而，这种有用的资源也有其缺点。公司如何才能合乎道德地获取、存储和使用数据？哪些权利需要得到保护？处理数据的商业人士必须遵守某些道德标准。数据包含有关个人的个人信息，因此必须适当使用以保护隐私。

## 什么是伦理？

“伦理”一词源于希腊词 ethos，意为“习惯”或“风俗”。伦理教导我们区分对与错。哲学家们对这个重要问题争论了很长时间，并且有很多见解。大多数人将道德，或对“善”的感觉，与伦理联系起来。人类生活在社会中，社会有法律和规范。我们必须能够区分善与恶。伦理涉及区分对与错的情感、规则和社会标准。我们的生活方式必须合理并符合社会规范。

## 为什么伦理在数据科学中至关重要？




数据科学正对医疗科学、智慧城市和交通运输等行业的运营方式产生巨大影响。缺乏伦理考量的数据科学所带来的风险一如既往地显而易见，无论是个人可识别信息的保护、自动化决策中的隐性偏见、心理测量学中自由意志的表象、自动化的社会影响，还是虚拟交流中真相与信任的明显分离。由于数据科学活动对我们关于“人之为人”的概念构成威胁，因此对数据科学伦理的关注需求，远不止于对这些可能问题的概述。

若使用得当，算法在改善世界方面具有巨大潜力。当我们利用它们执行先前需要人工完成的任务时，其优势可能非常显著：例如节省成本、可扩展性、速度、精确性和一致性。此外，由于系统比人类更准确可靠，其结果也更为均衡，且更不易表现出社会歧视。

![数据科学中的伦理](img/image-18.jpeg)

## 数字时代

我们都生活在一个数字时代，科技公司的应用程序对我们的日常生活至关重要。需要乘坐出租车时，我们会呼叫优步。我们使用 Zomato 等服务来订购食物。这些企业掌握着我们的个人信息。我们的电子邮件地址、电话号码、地址、购买历史等等。因此，在现代社会，保护个人数据至关重要。可以说，个人数据保护在近期受到的关注，超过了数据科学伦理的任何其他领域。我们与社交及商业网络关系的数字化革命，使我们的身份、信仰和行为变得更加透明。

印度的《个人数据保护法案》旨在应对与个人及个人可识别数据商业利用相关的风险，同时重申数字公民的权利。这项期待已久且迫切需要的数据保护法案，将取代印度当前过时、陈旧且不足的数据保护政策。它可能会提高用户对自身隐私的认识，并使数据保管者和处理者承担责任。

### 谁监督和控制我们的数据？

这些法律框架试图通过将知情权、反对权、访问权、更正权和被遗忘权等伦理标准编纂成法，来重新平衡组织与个人之间不平等的权力和影响力。

随着数据成为全球经济的新货币，公共与私营部门、个人与社会、资源丰富者与资源匮乏者之间的区别正在被重新诠释。谁拥有个人数据？在明示或默示同意下，谁的权利可以被授予？政府和商业机构应在多大程度上收集大规模的人类接触数据库？这些数据控制者和处理者应因我们的个人信息丢失或滥用而承担多少责任？

## 数据科学伦理

数据科学伦理必须成为分析师、数据科学家和 IT 工作者关注的问题。任何处理数据的人都必须熟悉其基础知识。任何处理任何形式数据的人员，都必须报告任何数据盗窃、不道德的数据收集、存储或使用等事件。

例如，你的公司可能会捕获并保留关于客户旅程的信息，从他们第一次在你的网站上输入电子邮件地址，到他们购买你的产品的那一刻。处理这些数据的可能是营销团队的成员。必须确保该人员的信息安全。

过去，受保护的材料曾被发布到网上并公开，损害了信息被泄露的个人。数据库设置不当、间谍软件、盗窃或在公共论坛发布都可能导致数据泄露。为了处理计算机和数据安全问题，个人和组织必须采用安全的计算实践，执行定期系统审计，并制定相关政策。企业必须实施必要的网络安全措施，以避免数据和信息泄露。对于处理客户资金的银行和其他金融机构来说，这一点更为重要。政策要求即使在设备搬迁或丢弃时，也必须保持保护措施。

### 做出决策的一些道德准则

即使决策符合项目的最佳利益，数据科学家也绝不能在未首先咨询客户的情况下做出决策。数据科学家和客户都需要了解项目的目标和目的。

假设一位数据科学家想代表客户处理某个正在进行的项目。即使该决策符合客户和项目的最佳利益，也必须在客户知情并同意的情况下做出。只有当合同中明确规定或在其权限范围内时，数据科学家才能做出选择。

### 数据保密与隐私

数据科学家始终参与信息的创建、开发和获取。此类信息通常包括客户关联方、客户、员工或与客户签有保密协议的其他方的信息。因此，数据科学家必须注意保护任何敏感信息，无论其类型如何。只有在客户同意的情况下，才应披露或讨论此类信息。关于客户或消费者的数据必须完全保密。

即使客户允许你的公司收集、存储和分析其个人可识别信息（PII），也并不一定意味着他们希望这些信息被公开。

个人可识别信息的示例如下：电话号码、地址、全名、PAN 卡号码等。

确保数据安全地存储在数据库中，以保护个人隐私并防止其落入错误之手。文件加密和双重认证密码保护是两种有助于保护隐私的数据安全技术。

### 数据所有权

个人拥有数据所有权是数据科学的关键伦理原则之一。未经同意收集某人的个人信息是非法且不道德的。因此，获取某人的数据需要获得许可。

获得同意的主要方式包括签署纸质协议、要求用户同意公司条款和条件的数字隐私政策，以及带有复选框的弹出窗口，允许网站使用 Cookie 跟踪用户的在线活动。切勿假定客户同意你收集其数据；务必获得许可，以避免伦理和法律问题。

### 对数据的善意

数据收集和分析必须出于善意。数据专家需要对其使用数据的目的保持透明。如果一个团队收集消费者的支出模式信息是为了开发一款预算应用，那么其目标就是善意的。

### 透明度

除了有权控制其个人信息外，数据主体还有权了解你打算如何收集、存储和使用这些信息。在收集数据时应保持透明。除了制定一项政策，说明如何使用 Cookie 跟踪用户行为以及收集的数据如何安全地存储在数据库中，你还应该开发一个提供个性化在线体验的算法。用户有权访问这些数据，以便他们决定是否接受来自你网站的 Cookie。

## 几个现实世界的例子

### OK Cupid 数据的发布



2016 年，丹麦的 Emil Kirkegaard 和 Julius Daugbjerg Bjerrekr 在开放科学框架上分享了一个包含超过 7 万名 OkCupid 在线约会网站用户数据的数据集。为了创建自己的数据集，研究人员从 OkCupid 网站上抓取了数据，包括用户名（但非真实姓名）、年龄、性别、宗教信仰和性格特征，以及该网站为帮助识别潜在匹配对象而向新用户提出的问题的回答。

这些数据是在 2014 年 11 月至 2015 年 3 月期间获取的，具有高度私密性且非匿名。研究人员声称，他们没有发布用户照片的唯一原因是这样做会占用过多的硬盘空间。

任何使用过可追溯到其本人的用户名，或在多个网站上使用相同登录凭据的人，都可能发现自己突然变得极其脆弱。数据的抓取和上传违背了社会科学家所坚持的基本伦理标准。当在推特上受到质疑时，研究人员辩称这些信息已经是公开的，因为它们已提交给了 OkCupid。

这是一个以不道德方式使用数据的实例。尽管数据是可获取的，但明确地收集和分享它是不恰当的。

## Robinhood 数据被盗事件

美国金融服务公司 Robinhood 报告称，2021 年 11 月，超过五百万交易应用用户受到了数据泄露的影响。攻击者利用了一个客户支持系统来获取电子邮件地址、姓名、电话号码和其他详细信息。该公司表示，在调查过程中没有泄露社会安全号码。借记卡和银行账户未被涉及。

这起数据盗窃事件是由于松散的数据存储安全措施导致的。为避免此类情况，应采取相应措施。

## 数据科学在抗击 Covid-19 中的作用

针对疫情数据的复杂性，一种旨在指导疫情应对的数据科学方法——疫情分析应运而生。

韩国政府利用实时分析加强了预防计划的制定和 Covid-19 阳性患者的监测。这包括由已验证患者提供的个人数据，以及支持实际智慧城市网络的物联网和人工智能系统数据。研究人员可以通过大数据分析来追踪患者的行动轨迹、找到他们的密切接触者，并估算特定区域潜在疫情的规模。这些数据还用于制定预防策略和指南。

这是一个信息被建设性使用的例证。

## 总结

数据科学伦理是当今世界一个至关重要的辩论议题。使用数据的公司和组织在处理数据时必须遵守一定的伦理标准。如果处理得当，数据可以帮助你做出更好的决策并改变世界。
