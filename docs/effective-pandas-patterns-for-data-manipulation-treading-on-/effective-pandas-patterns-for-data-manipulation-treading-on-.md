# Effective Pandas： 数据处理模式




# 目录

关于作者 ............................................................................................................. 359

索引 ................................................................................................................................ 361

其他可用资源 ................................................................................................................. 377

还有一件事 ............................................................................................................... 379

# 前言

Python 易于学习。你可以在一天内学会基础并开始高效工作。但仅仅了解 Python，在转向 pandas 时可能会遇到困难或感到困惑。它借鉴了 NumPy 的一些理念，而这些在更广泛的 Python 生态系统中并不常见。本书旨在帮助你掌握 pandas。

多年来，我曾在大型企业环境、小型初创公司以及 Python 和数据科学会议上教授许多人 Python 和 pandas。我见识过哪些地方会让人绊倒，哪些地方会让人困惑。具备正确的背景知识、接纳的态度，再深吸一口气，大部分困惑便会烟消云散。

话虽如此，pandas 是一个卓越的工具。全世界有许多人使用它并取得了巨大成功。我希望能赋能你也能做到这一点。

干杯！
马特

## 第1章

### 引言

自世纪之交以来，我一直在以某种专业身份使用 Python。我在那段时间观察到的一个趋势是 Python 被广泛应用于数据科学的各个方面——数据收集、数据清洗、分析、机器学习和可视化。pandas 库在这一领域获得了大量采用。

pandas[^1] 是一个用于 Python 的数据分析库，近年来人气激增。其网站是这样描述的：

> “pandas 是一个开源、BSD 许可的库，为 Python 编程语言提供高性能、易于使用的数据结构和数据分析工具。”
>
> —pandas.pydata.org

我对 pandas 的描述是：pandas 是一个内存分析工具，具有类似 SQL 的构造、基本的统计和分析支持，以及图形绘制能力。因为 pandas 构建于 Cython 和 NumPy 之上，它比纯 Python 代码有更少的内存开销，运行速度更快。许多人使用 pandas 来替代 Excel、执行 ETL（提取转换加载处理，将数据从一个地方移动到另一个地方）、处理表格数据、加载 CSV 或 JSON 文件、为机器学习做准备等等。尽管它起源于金融领域（用于时间序列分析），但现在它已成为一个通用的数据操作库。

凭借其 NumPy 血统，pandas 采用了一些普通 Python 程序员可能不熟悉或未意识到的“NumPy 特有方式”。是的，你可以去使用 Cython 以一种类似 Python 的方言进行快速的类型化数据分析，但使用 pandas，你无需如此。这项工作已经为你完成。如果你使用 pandas 和向量化操作，你可以在编写 Python 代码的同时，获得接近 C 语言级别的数值计算速度。

### 1.1 本书适用对象

本指南旨在介绍 pandas 及最佳实践模式。如果你需要处理表格数据，并且需要超越 Excel 的功能，那么本书就是为你准备的。本书涵盖了该库的许多（但非全部）方面，以及一些对于 Python 老用户来说可能违反直觉，甚至不符合 Python 风格的陷阱或细节。

本书假设你具备基本的 Python 知识。作者撰写的 *《图解 Python 3》(Illustrated Guide to Python 3)* 提供了所有必要的背景知识。

[^1] pandas (http://pandas.pydata.org) 在其网站中使用小写名称，因此本书将遵循这一惯例。当我指代特定代码时，我会使用等宽字体。

### 1.2 本书中的数据

本书已尽力使用能体现真实世界 pandas 用法的数据。作为一个视觉型学习者，我喜欢看到数据的来龙去脉。因此，我尽量避免只展示一堆无意义的随机数字表格。我将展示多年来使用 pandas 所总结出的最佳实践。

我选择了多种数据集，以表明本书给出的建议适用于你可能遇到的大多数情况。

### 1.3 提示、表格和图像

本书中的提示、表格和图表是我在多年使用 pandas 过程中收集的。它们来源于我在使用 pandas 并教会他人如何使用该库后，开发的笔记、备忘录和常见问题。

在本书的纸质版中，有一个在开发过程中也经过实战测试的索引。不可避免地，当我为咨询或客户进行分析时，我会检查索引是否包含我需要的信息。如果没有，我会添加它。

如果你喜欢本书，请考虑在亚马逊上撰写评论。这是感谢作者的最佳方式之一。

## 第2章

## 安装

本书将全程使用 Python 3！除非有充分的理由，否则请不要使用 Python 2。Python 3 是该语言的未来，当前的 pandas 版本不支持 Python 2。

### 2.1 Anaconda

解决了这个问题后，让我们来谈谈 pandas 的安装。在大多数平台上，安装 pandas 最简单、最轻松的方法是使用 Anaconda 发行版[^2]。Anaconda 是一个 Python 元发行版，包含了许多传统上很难安装的额外包，除非你拥有编译 Fortran 和 C 代码所需的工具链。Anaconda 允许你跳过编译步骤，因为它为大多数平台提供了二进制文件。Anaconda 发行版本身是免费提供的，但也提供商业支持。安装 Anaconda 包后，你应该会有一个 `conda` 可执行文件。运行以下命令将安装 pandas：

```
$ conda install pandas
```

> **注意**

本书显示的命令是在 UNIX 命令提示符下运行的。它们以提示符 `$` 为前缀。除非另有说明，这些命令也可以在 Windows 命令提示符下运行。不要输入提示符。它只是为了区分通过终端或命令提示符运行的命令与 Python 代码。

我们可以通过尝试导入 pandas 包来验证这是否有效：

```
$ python
>>> import pandas
>>> pandas.__version__
'1.3.2'
```

> **注意**

上面的命令显示了一个 Python 提示符 `>>>`。不要输入 Python 提示符。它的存在是为了方便区分 Python 代码和 Python 代码的输出。例如，上面的输出 `'1.3.2'` 前面就没有提示符。本书还包括次级 Python 提示符 `...`，用于超过一行的代码。

> 请注意，Jupyter 单元格中不使用 Python 提示符。

如果库成功导入，你应该就可以开始使用了。

### 2.2 Pip

如果你不使用 Anaconda，我建议你使用 pip[^3] 安装 pandas。pandas 库可以通过 pip 在 Windows、Mac 和 Linux 上安装。

可能需要为操作系统准备从源代码构建 pandas 所需的依赖项和 Python 的适当头文件。在 Ubuntu 上，这很简单，其他环境可能有所不同：

```
$ sudo apt-get install build-essential python-all-dev
```

使用 virtualenv[^4] 将避免在安装期间需要超级用户权限。因为 virtualenv 使用 pip，如果发行版上找到的版本滞后，它可以下载并安装更新版本的 pandas。

在 Mac 和 Linux 平台上，以下命令创建一个 virtualenv 沙盒并在其中安装最新的 pandas（假设也安装了先决文件）：

```
$ python3 -m venv pandas-env
$ source pandas-env/bin/activate
(pandas-env)$ pip install pandas
```

一旦安装了 pandas，确认你可以导入该库并检查版本：

```
$ source pandas-env/bin/activate
(pandas-env)$ python
>>> import pandas
>>> pandas.__version__
'1.3.2'
```

在 Windows 上，你将打开命令提示符并运行以下命令来创建虚拟环境：

```
> python -m venv pandas-env
> pandas-env/Scripts/activate
(pandas-env)> pip install pandas
```

> **注意**
上面的命令中显示了 Windows 命令提示符 `>`。不要输入它。只需输入提示符后的命令即可。

尝试导入该库并检查版本：

```
(pandas-env)> python
>>> import pandas
>>> pandas.__version__
'1.3.2'
```

[^2] https://anaconda.com/downloads
[^3] http://pip-installer.org/
[^4] http://www.virtualenv.org



### 2.3. Jupyter 概述

![Jupyter 主页](img/45632ceba5f37f31e6cc5c395788bbc9_18_0.png)

图 2.1：Jupyter 主页。

我建议你将 Jupyter（或连接到它的程序）用作数据探索工具。我使用的是 Jupyter Classic，不过也有其他选项：JupyterLab、通过 PyCharm、VSCode、Emacs 连接到 Jupyter，以及 Google Colab。Jupyter Classic 提供基本功能，并包含在许多云环境中。

Jupyter Notebook 是一个在浏览器中结合交互式编码和文本的环境。这使我们能够轻松地共享代码以及围绕该代码的叙述性说明。科学界一个著名的例子就是引力波的发现。⁵

Jupyter 这个名称是对一个先前名为 iPython Notebook 的开源项目的重新命名。重新命名是为了强调，尽管后端是用 Python 编写的，但 Jupyter 支持多种*内核*来运行其他语言，包括 Julia（名称中的“Ju”部分）、Python（“pyt”）和 R（“er”）。这些都是流行的数据科学编程语言。

Jupyter 的架构包括一个运行各种内核的服务器。使用*笔记本*，我们可以与内核进行交互。通常我们使用浏览器来完成此操作，但也存在其他接口，例如 Emacs 模式（ein）、PyCharm 或 VSCode。

要安装 Jupyter，请输入：

```
$ pip install notebook
```

Jupyter 安装后，使用以下命令启动：

```
$ jupyter-notebook
```

然后导航到 https://localhost:8888 ，你应该会看到 Jupyter 主页。

点击右侧写着“New”的下拉按钮，然后选择 Python 3。

此时，你会看到一个带有空单元格的笔记本。Jupyter 是一个*模态*环境。有两种模式：命令模式和编辑模式。命令模式用于创建和操作单元格。编辑模式用于更改单个单元格内部的内容。

两种模式都有许多命令。如果你处于命令模式（你会看到单元格周围的框是蓝色的），可以键入“h”，它会弹出一个包含命令和编辑模式键盘快捷键的窗口。不用担心记住所有快捷键。以下是你在命令模式下最常用的命令：

- h - 显示帮助（按 ESC 关闭）
- a - 在上方创建单元格
- b - 在下方创建单元格
- x - 剪切单元格
- c - 复制单元格
- v - 在下方粘贴单元格
- Enter - 进入编辑模式
- m - 将单元格类型更改为 Markdown
- y - 将单元格类型更改为代码
- ii - 中断内核
- 00 - 重启内核
- Ctr-Enter - 执行单元格

当你点击一个单元格或按 Enter 键时，你就进入了*编辑模式*。你会看到，如果处于编辑模式，轮廓会变成绿色。在编辑模式下，你拥有基本的编辑功能。需要了解的几个键：

- Ctr-Enter - 运行单元格（执行 Python 代码，渲染 Markdown）
- ESC - 返回命令模式
- TAB - 制表符补全
- Shift-TAB - 显示工具提示（按 ESC 关闭）

![在 Jupyter 中运行单元格](img/45632ceba5f37f31e6cc5c395788bbc9_20_0.png)

图 2.3：在 Jupyter 中使用基本 Python 命令运行单元格。

### 2.4 总结

在本章中，我们了解了如何使用 Anaconda 或 Pip 设置 Python 环境。我们还介绍了 Jupyter Notebook。我建议你熟悉 Jupyter。它不仅是免费和开源的，而且许多大型云提供商也在其环境中提供 Jupyter。

### 2.5 练习

1. 在你的机器上安装 pandas（使用 Anaconda 或 pip）。
2. 在你的机器上安装 Jupyter。
3. 启动 Jupyter 并在单元格中运行以下代码：

```
import pandas
pandas.show_versions()
```

# 第 3 章：数据结构

理解 pandas 的一个关键是理解其数据模型。pandas 的核心是两种数据结构。最广泛使用的数据结构是 Series 和 DataFrame，用于处理数组数据和表格数据。此表显示了它们在电子表格和数据库世界中的类比。

| 数据结构 | 维度 | 电子表格类比 | 数据库类比 | 线性代数 |
| --- | --- | --- | --- | --- |
| Series | 1D | 列 | 列 | 列向量 |
| DataFrame | 2D | 单个工作表 | 表 | 矩阵 |

图 3.1：pandas 数据结构的不同维度

与电子表格世界的类比阐明了这些类型之间的基本区别。DataFrame 类似于具有行和列的工作表，而 Series 类似于单列数据（在本文中，当我们提到一列数据时，我们指的是 Series）。

深入研究这些核心数据结构会有所帮助，因为一点理解就能大大提升对该库的使用效果。我们将花大量时间讨论 Series 和 DataFrame。Series 和 DataFrame 共享一些特性。例如，它们都有索引，我们需要研究索引才能理解 pandas 的工作原理。

此外，因为 DataFrame 可以被视为一系列实际上是 Series 对象的列的集合，所以我们必须首先全面研究 Series。此外（对某些人来说可能有些奇怪），我们将在遍历行时看到这一点，而行被表示为 Series（然而，如果你发现自己持续处理行而不是列，那么你可能没有以最佳方式使用 pandas）。

有些人将这些数据结构与 Python 列表或字典进行比较，我认为这种比较过于牵强，没有提供太多益处。将列表和字典的方法映射到 pandas 的数据结构上只会导致混淆。

### 3.1 总结

pandas 库包含两种主要的数据结构以及用于操作它们的相关函数。本书将重点介绍 Series 和 DataFrame。首先，我们将研究 Series，因为 DataFrame 可以被视为表示为 Series 对象的列的集合。

![显示 pandas 中主要数据结构关系的图。即，一个数据框可以有一个或多个系列。](img/45632ceba5f37f31e6cc5c395788bbc9_23_0.png)

图 3.2：显示 pandas 中主要数据结构关系的图。即，一个数据框可以有一个或多个系列。

### 3.2 练习

1. 如果你有一个包含数据的电子表格，你会使用哪种 pandas 数据结构来保存数据？为什么？
2. 如果你有一个包含数据的数据库，你会使用哪种 pandas 数据结构来保存数据？为什么？

# 第 4 章：Series 入门

Series 用于建模一维数据。Series 对象还包含一些额外的数据，包括索引和名称。pandas 中一个贯穿始终的概念是轴的概念。因为 Series 是一维的，所以它有一个*轴*——索引。

下面是一个歌曲数量表，由艺术家创作。我们将用它来探索 Series：

| 艺术家 | 数据 |
|---|---|
| 0 | 145 |
| 1 | 142 |
| 2 | 38 |
| 3 | 13 |

如果你想在纯 Python 中表示这些数据，你可以使用类似于以下内容的数据结构。字典 `series` 在 'data' 键下存储了一个数据点列表。除了实际数据的字典条目外，还有数据对应索引值的显式条目（在 'index' 键下），以及数据名称的条目（在 'name' 键下）：

```
>>> series = {
...     'index': [0, 1, 2, 3],
...     'data': [145, 142, 38, 13],
...     'name': 'songs'
... }
```

下面定义的 `get` 函数可以根据索引从该数据结构中提取项目：

```
>>> def get(series, idx):
...     value_idx = series['index'].index(idx)
...     return series['data'][value_idx]

>>> get(series, 1)
142
```

> **注意**
> 本书中的代码示例显示为直接输入解释器中的形式。以 `>>>` 和 `...` 开头的行分别是解释器的*输入提示符*和*续行提示符*。没有以这些序列之一开头的行是运行代码后解释器的输出。



# 4. 系列介绍

> 在 Jupyter（和 IPython）中，你看不到提示符。我包含它们是为了帮助区分代码和输出。
Python 解释器会自动打印最后一次调用的返回值（即使没有 print 语句）。如果你想使用本书中的代码示例，请不要包含解释器提示符。

### 4.1 索引抽象

乍一看，索引的这种双重抽象似乎没有必要——列表已经有整数索引了。但 pandas 的妙处在于此。通过允许非整数值，该数据结构支持其他索引类型，例如字符串、日期，以及任意顺序的索引，甚至重复的索引值。

下面是一个索引为字符串值的示例：

```
>>> songs = {
...     'index': ['Paul', 'John', 'George', 'Ringo'],
...     'data': [145, 142, 38, 13],
...     'name': 'counts'
... }

>>> get(songs, 'John')
142
```

考虑到该库在分析金融数据或*时间序列数据*方面的历史，索引是 pandas 数据结构的核心特性。许多对 Series 执行的操作直接作用于索引或通过索引查找进行。

### 4.2 pandas Series

有了这个背景知识，让我们看看如何在 pandas 中创建一个 Series。从列表创建 Series 对象很容易：

```
>>> import pandas as pd
>>> songs2 = pd.Series([145, 142, 38, 13],
...                   name='counts')

>>> songs2
0    145
1    142
2     38
3     13
Name: counts, dtype: int64
```

当解释器打印我们的 Series 时，pandas 会尽力根据当前终端大小进行格式化。Series 是一维的。然而，这看起来像是二维的。最左边的一列是*索引*，它包含索引条目。索引不是值的一部分。索引的通用名称是*轴*，索引的值——0, 1, 2, 3——被称为*轴标签*。数据——145, 142, 38, 和 13——也被称为 Series 的*值*。pandas 中的二维结构——DataFrame——有两个轴，一个用于行，另一个用于列。

输出中的最右列包含 Series 的*值*——145, 142, 38, 和 13。在这种情况下，它们是整数（控制台表示说 *dtype*: int64，dtype 意思是数据类型，int64 意思是 64 位整数），但通常，Series 的值可以保存字符串、浮点数、布尔值或任意 Python 对象。为了获得最佳速度（并利用向量化操作），值应该是相同类型的，尽管这不是必需的。

检查 Series（或 DataFrame）的索引很容易，因为它是对象的一个属性：

```
>>> songs2.index
RangeIndex(start=0, stop=4, step=1)
```

索引的默认值是单调递增的整数。songs2 有一个基于整数的索引。

**注意**

索引也可以是基于字符串的，在这种情况下，pandas 表示索引的数据类型是 object（不是 string）：

```
>>> songs3 = pd.Series([145, 142, 38, 13],
...     name='counts',
...     index=['Paul', 'John', 'George', 'Ringo'])
```

请注意，我们打印 Series 时看到的 dtype 是值的类型，而不是索引的类型。尽管这看起来像二维的，但请记住，索引不是值的一部分：

```
>>> songs3
Paul      145
John      142
George     38
Ringo      13
Name: counts, dtype: int64
```

当我们检查 index 属性时，我们看到 dtype 是 object：

```
>>> songs3.index
Index(['Paul', 'John', 'George', 'Ringo'],
dtype='object')
```

Series 的实际数据（或值）不必是数值型的或同质的。我们可以在 Series 中插入 Python 对象：

```
>>> class Foo:
...     pass
```

```
>>> ringo = pd.Series(
...     ['Richard', 'Starkey', 13, Foo()],
...     name='ringo')

>>> ringo
0                     Richard
1                     Starkey
2                          13
3    <__main__.Foo instance at 0x...>
Name: ringo, dtype: object
```

在上述情况下，Series 的 *dtype（数据类型）* 是 object（意味着一个 Python 对象）。这可能是好的也可能是坏的。
object 数据类型也用于包含字符串值的 Series。此外，它还用于具有异构或混合类型的值。如果你的 Series 中只有数值型数据，你不会希望它存储为 Python 对象，而是存储为 `int64` 或 `float64`，这允许你进行向量化数值操作。
如果你有时间数据并且它显示为 `object` 类型，那么日期很可能是字符串。使用字符串而不是日期类型是不好的，因为这样你就无法获得如果类型是 `datetime64[ns]` 时会有的日期操作。另一方面，包含字符串数据的 Series 具有 object 类型。别担心，我们将在本书后面看到如何转换类型。

### 4.3 NaN 值

一个 NumPy 用户可能熟悉但通常 Python 用户不熟悉的值是 `NaN`。当 pandas 确定一个 Series 持有数值但找不到一个数字来表示某个条目时，它将使用 `NaN`。这个值代表*非数字*（Not A Number），在算术运算中通常被忽略。（类似于 SQL 中的 NULL）。
这是一个包含 `NaN` 的 Series：

```
>>> import numpy as np
>>> nan_series = pd.Series([2, np.nan],
...     index=['Ono', 'Clapton'])
>>> nan_series
Ono       2.0
Clapton   NaN
dtype: float64
```

> **注意**
需要注意的一点是，这个 Series 的类型是 `float64`，而不是 `int64`！类型是浮点数是因为 `float64` 支持 `NaN`，而 `int64` 不支持。当 pandas 看到数值数据 (2) 以及 `np.nan` 时，它将 2 强制转换为浮点值。

下面是 pandas 如何忽略 `NaN` 的一个示例。`.count` 方法计算 Series 中的值的数量，它会忽略 `NaN`。在这种情况下，它表示 Series 中的项目数量为 1，即索引位置 Ono 的值为 2，而忽略了索引位置 Clapton 的 `NaN` 值：

```
>>> nan_series.count()
1

>>> nan_series.size
2
```

你可以使用 `.size` 属性检查条目数（包括缺失值）。

**注意**

如果你从 CSV 文件加载数据，一个原本是数值列的空值将成为 NaN。稍后，像 .fillna 和 .dropna 这样的方法将解释如何处理 NaN。

None, NaN, nan, <NA>, 和 null 在本书中指的是在 pandas Series 或 DataFrame 中发现的空或缺失数据时，是同义词。

### 4.4 NaN 的可选整数支持

int64 类型不支持缺失数据。许多人认为这是 pandas 的一个缺陷。从 pandas 0.24 开始，有了对另一种整数类型的可选支持，该类型可以保存缺失值，下面表示为 <NA>。文档称此类型为可空整数类型。当你创建一个 Series 时，你可以传入 dtype='Int64'（注意大小写）：

```
>>> nan_series2 = pd.Series([2, None],
...                     index=['Ono', 'Clapton'],
...                     dtype='Int64')
>>> nan_series2
Ono            2
Clapton    <NA>
dtype: Int64
```

对这些 Series 的操作仍然忽略 NaN 或 <NA>：

```
>>> nan_series2.count()
1
```

**注意**

你可以使用 .astype 方法将列转换为可空整数类型。只需使用字符串 'Int64' 作为类型：

```
>>> nan_series.astype('Int64')
Ono            2
Clapton    <NA>
dtype: Int64
```

我通常忽略 'Int64'，因为我倾向于清理缺失数据。此外，当你在 pandas 中摄取数据时，大多数函数默认使用 'int64'（小写）。

### 4.5 类似 NumPy

Series 对象的行为类似于 NumPy 数组。如下所示，两种类型都响应索引操作：

```
>>> import numpy as np
>>> numpy_ser = np.array([145, 142, 38, 13])
>>> songs3[1]
142
>>> numpy_ser[1]
142
```

它们都有共同的方法：

```
>>> songs3.mean()
84.5
>>> numpy_ser.mean()
84.5
```

它们也都具有*布尔数组*的概念。布尔数组是一个与你正在处理的 Series 具有相同索引且具有布尔值的 Series，它可以用作掩码来过滤项目。普通的 Python 列表不支持这种花哨的索引操作，比如将列表放入索引操作中。
在这个例子中，我们将创建一个掩码：

```
>>> mask = songs3 > songs3.median()   # boolean array

>>> mask
Paul        True
John        True
George      False
Ringo       False
Name: counts, dtype: bool
```

一旦我们有了掩码，我们就可以将其用作过滤器。我们只需要将掩码传递给一个索引操作。如果掩码对于给定索引具有 True 值，则保留该值。否则，该值被丢弃。上面的掩码代表值高于 Series 中位数的位置。

```
>>> songs3[mask]
Paul     145
John     142
Name: counts, dtype: int64
```



### 4.6 类别数据

NumPy 也支持布尔数组的过滤，但缺乏数组上的 `.median` 方法。相反，NumPy 在 NumPy 命名空间中提供了一个中位数函数。在 NumPy 中的等效形式如下所示：
>>> numpy_ser[numpy_ser > np.median(numpy_ser)]
array([145, 142])

> **注意**

NumPy 和 pandas 都采用了使用 `import` 语句结合 `as` 语句将导入重命名为两个字母缩写的惯例。这称为 *别名化*：
>>> import pandas as pd
>>> import numpy as np

重命名导入提供了轻微的输入便利（少输入四个字符），同时仍允许用户明确其命名空间。
请注意，你可能会在代码示例、博客或文档中看到以下写法：
>>> from pandas import *

尽管你在网上的示例中经常看到 *星号导入*，但我建议不要使用星号导入。我在本书的示例或为客户编写的代码中从不使用它们。它们有可能覆盖命名空间中的项目，并使追踪定义的来源变得更加困难（尤其是当你有多个星号导入时）。正如 Python 之禅所述，“明了胜于隐晦”^6。

当你加载数据时，可以指明数据是类别型的。如果我们知道数据仅限于少数几个值；我们可能希望使用类别数据。类别值有几个好处：

- 比字符串占用更少的内存
- 提升性能
- 可以具有排序
- 可以对类别执行操作
- 强制值属于某个类别

类别不限于字符串；我们也可以将数字或日期时间值转换为类别数据。
要创建一个类别，我们向 Series 构造函数传递 `dtype="category"`。或者，我们可以在一个 Series 上调用 `.astype("category")` 方法：

^6 在解释器中输入 `import this` 以查看 Python 之禅。或搜索“PEP 20”。

## 4. Series 简介

```python
>>> s = pd.Series(['m', 'l', 'xs', 's', 'xl'], dtype='category')
>>> s
0    m
1    l
2   xs
3    s
4   xl
dtype: category
categories (5, object): ['l', 'm', 's', 'xl', 'xs']
```

如果这个 Series 代表尺码，那么存在一个自然的排序，因为小号小于中号。默认情况下，类别没有排序。我们可以通过检查 `.cat` 属性（它包含各种属性）来验证这一点：

```python
>>> s.cat.ordered
False
```

要将一个非类别的 Series 转换为有序类别，我们可以使用 `CategoricalDtype` 构造函数和适当的参数创建一个类型。然后我们将此类型传递给 `.astype` 方法：

```python
>>> s2 = pd.Series(['m', 'l', 'xs', 's', 'xl'])
>>> size_type = pd.api.types.CategoricalDtype(
...     categories=['s','m','l'], ordered=True)
>>> s3 = s2.astype(size_type)
...
>>> s3
0    m
1    l
2  NaN
3    s
4  NaN
dtype: category
categories (3, object): ['s' < 'm' < 'l']
```

在这种情况下，我们将类别限制为仅为 's'、'm' 和 'l'，但数据中包含不属于这些类别的值。将数据转换为类别类型会用 NaN 替换那些多余的值。
如果我们有有序类别，我们可以对它们进行比较：

```python
>>> s3 > 's'
0     True
1     True
2    False
3    False
4    False
dtype: bool
```

前面的例子是从现有的非类别数据创建了一个新的 Series。我们也可以向类别数据添加排序信息。我们只需要确保指定了类别的所有成员，否则 pandas 会抛出 `ValueError`：

```python
>>> s.cat.reorder_categories(['xs','s','m','l', 'xl'],
...                           ordered=True)
0    m
1    l
2   xs
3    s
4   xl
dtype: category
categories (5, object): ['xs' < 's' < 'm' < 'l' < 'xl']
```

Categories (5, object): ['xs' < 's' < 'm' < 'l' < 'xl']

> **注意**

字符串和日期时间 Series 有一个 `str` 和 `dt` 属性，允许我们执行特定于该类型的常见操作。如果我们将这些类型转换为类别类型，我们仍然可以使用 `str` 或 `dt` 属性：

```python
>>> s3.str.upper()
0 M
1 L
2 NaN
3 S
4 NaN
dtype: object
```

| 方法 | 描述 |
| --- | --- |
| pd.Series(data=None, index=None, dtype=None, name=None, copy=False) | 从数据（序列、字典或标量）创建一个 Series。 |
| s.index | 访问 Series 的索引。 |
| s.astype(dtype, errors='raise') | 将 Series 转换为指定的数据类型。要忽略错误（并返回原始对象），使用 `errors='ignore'`。 |
| s[boolean_array] | 返回 `s` 中 `boolean_array` 为 True 的值。 |
| s.cat.ordered | 判断一个类别 Series 是否有序。 |
| s.cat.reorder_categories(new_categories, ordered=False) | 向 Series 添加类别（可能有序）。`new_categories` 必须包含所有类别。 |

*表 4.1：Series 概览属性和方法*

### 4.7 总结

Series 对象是一种一维数据结构。它可以容纳数值数据、时间数据、字符串或任意的 Python 对象。如果你处理的是数值数据，使用 pandas 而不是 Python 列表会让你受益匪浅。Pandas 更快，消耗更少的内存，并且内置了非常有用的数据操作方法。此外，索引抽象允许通过位置或标签访问值。Series 也可以有空值，并且与 NumPy 数组有些相似。它是 pandas 的主要工作主力；掌握它将带来丰厚的回报。

### 4.8 练习

1. 使用 Jupyter，创建一个包含过去七天温度值的 Series。过滤掉低于平均值的值。
2. 使用 Jupyter，创建一个包含你喜欢的颜色的 Series。使用类别类型。

# 第 5 章

# Series 深入探讨

你可以对 Series 执行许多操作。在本章中，我们将介绍其中的许多操作。

我们将从美国燃油经济性网站<sup>7</sup> 获取数据。该网站包含自 1984 年以来在美国销售的汽车品牌和型号的效率数据。

### 5.1 加载数据

我在我的 GitHub 仓库中有一份此数据的副本。pandas 的一个很好的特性是 `read_csv` 函数不仅可以接受 URL，还可以接受 ZIP 文件。因为这个 ZIP 文件只包含一个文件，我们可以使用这个函数。如果是一个包含多个文件的 ZIP 文件，我们需要解压数据以提取我们感兴趣的文件。

我们将要研究的数据集中的前几列是 `city08` 和 `highway08`，它们分别提供了在城市和高速公路上行驶时的英里每加仑使用情况信息：

```python
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/' \
...     'vehicles.csv.zip'
>>> df = pd.read_csv(url)
>>> city_mpg = df.city08
>>> highway_mpg = df.highway08
```

让我们看看数据：

```python
>>> city_mpg
0        19
1         9
2        23
3        10
4        17
...   
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: int64
```

> <sup>7</sup>https://www.fueleconomy.gov/feg/download.shtml

![](img/45632ceba5f37f31e6cc5c395788bbc9_35_0.png)

图 5.1：当你在句号后按下 TAB 键时，Jupyter 会弹出一个自动补全选项列表。

```python
>>> highway_mpg
0          25
1          14
2          33
3          12
4          23
         ..
41139      26
41140      28
41141      24
41142      24
41143      21
Name: highway08, Length: 41144, dtype: int64
```

看起来每个 Series 大约有 40,000 个整数条目。因为这个 Series 的类型是 `int64`，所以我们知道没有值是缺失的。

### 5.2 Series 属性

pandas 库提供了很多功能。内置的 `dir` 函数会列出对象的属性。让我们看看一个 Series 有多少属性：

```python
>>> len(dir(city_mpg))
457
```

哇！一个 Series 有超过 400 个属性。相比之下，一个 Python 列表或字典大约有 40 个属性。不要担心；如果你熟悉像 Jupyter 这样的工具，你不需要记住所有这些。如果你有一个 Series 对象，你可以在句号后按 TAB 键，它会弹出一个补全列表。（其他工具也能够为 Python 对象执行此操作）。

所有这些属性提供了什么功能？以下是摘要。有很多方法可以对它们进行分类，我大致将根据方法的结果进行分类：

- 双下划线方法（`.__add__`、`.__iter__` 等）提供了许多数值操作、循环、属性访问和索引访问。对于数值操作，它们返回 Series。
- 许多数值操作对应的运算符方法允许我们调整行为（除了 `.__add__` 之外还有一个 `.add` 方法）。



### 5.3 总结

在本章中，我们介绍了pandas对象拥有大量属性和方法的概念。不要因此感到不知所措。你不需要记住所有的方法。

### 5.4 练习

1.  从Jupyter中探索一个Series的五个属性的文档。
2.  `.str`属性下有多少个属性？查看其中三个的文档。
3.  `.dt`属性下有多少个属性？查看其中三个的文档。

## 第6章：运算符（与双下划线方法）

### 6.1 引言

本章将回顾Series中存在的一些运算符或魔术方法，即*双下划线方法*。简而言之，这些是决定Python语言如何对操作做出反应的协议。例如，当你使用`+`运算时，Python会调用`__add__`方法。当你使用`for`语句进行循环时，Python会调用`__iter__`方法。

本文不会深入探讨双下划线方法（dunder methods，即double underscore methods）或魔术方法（magic methods）。

让我们看看pandas Series是如何实现的。

### 6.2 双下划线方法

这是一个纯Python的例子。当你运行这段代码时：

```python
>>> 2 + 4
6
```

在底层，Python运行的是：

```python
>>> (2).__add__(4)
6
```

一个拥有`__add__`方法的Python整数对象会对`+`运算做出响应。因为Series对象也有这个方法，所以你可以对它使用`+`。还有一个`__div__`方法支持除法。计算两个Series平均值的一种方法如下：

```python
>>> (city_mpg + highway_mpg)/2
0         22.0
1         11.5
2         28.0
3         11.0
4         20.0
         ...
41139     22.5
41140     24.0
41141     21.0
41142     21.0
41143     18.5
Length: 41144, dtype: float64
```

注意结果的类型是`float64`。

### 6.3 索引对齐

值得注意的是，你可以在一个Series上应用大多数数学运算，另一个Series也可以使用标量（就像我们使用除法那样）。当你对两个Series进行运算时，pandas会在执行操作前*对齐*索引。对齐会将左侧Series中的每个索引条目与右侧Series索引中具有相同名称的每个条目进行匹配。在上述情况中，具有相同索引名称的值被相加，然后除以2。这些操作返回一个Series对象。

由于索引对齐，你需要确保索引：

-   是唯一的（没有重复项）
-   在两个Series中都是共通的

如果这些情况不存在，你将得到缺失值或结果的组合爆炸。这里有一个简单示例，展示了两个Series具有重复索引条目以及非共通条目：

```python
>>> s1 = pd.Series([10, 20, 30], index=[1,2,2])
>>> s2 = pd.Series([35, 44, 53], index=[2,2,4], name='s2')
>>> s1
1    10
2    20
2    30
dtype: int64

>>> s2
2    35
2    44
4    53
Name: s2, dtype: int64

>>> s1 + s2
1     NaN
2    55.0
2    64.0
2    65.0
2    74.0
4     NaN
dtype: float64
```

注意索引名称1和4的结果是`NaN`，而索引名称2有四个结果——s1中的每个`2`都与s2中的每个`2`相匹配。

#### 重复索引对齐

s1

|   |   |
|---|---|
| **1** | 10 |
| **2** | 20 |
| **2** | 30 |

s2

|   |   |
|---|---|
| **2** | 35 |
| **2** | 44 |
| **4** | 53 |

s1 + s2

|   |   |
|---|---|
| **1** | nan |
| **2** | 55.00 |
| **2** | 64.00 |
| **2** | 65.00 |
| **2** | 74.00 |
| **4** | nan |

*图6.1：索引条目在运算前会对齐。如果它们不是唯一的，你会得到索引条目的组合爆炸。注意s1中的每个`2`名称都匹配s2索引中的每个`2`名称。*

s1.add(s2, fill_value=0)

|   |   |
|---|---|
| **1** | 10.00 |
| **2** | 55.00 |
| **2** | 64.00 |
| **2** | 65.00 |
| **2** | 74.00 |
| **4** | 53.00 |

*图6.2：像`.add`这样的运算方法的一个优点是你可以指定一个填充值。索引条目仍会在执行运算前对齐。*

### 6.4 广播

当你使用标量执行数学运算时，pandas会将该操作*广播*到所有值。在上述情况中，值被相加。这使得编写数学运算变得容易，也使代码易于阅读。

广播还有另一个优势。对于许多数学运算，这些运算经过优化，在CPU中运行非常快。这被称为*向量化*。（一个数字pandas Series是内存中的一块数据，现代CPU利用一种称为SIMD（单指令/多数据）的技术对这块内存应用数学运算。）

可用的运算包括：`+`, `-`, `/`, `//`（地板除）, `%`（取模）, `@`（矩阵乘法）, `**`（幂运算）, `<`, `<=`, `==`, `!=`, `>=`, `>`, `&`（按位与）, `^`（按位异或）, `|`（按位或）。

### 6.5 迭代

注意Series上也有一个`__iter__`方法，你可以遍历Series中的项目。然而，我建议避免对Series使用`for`循环。那是一种*代码异味*，表明你可能正在以错误的方式做事。你正在移除pandas的优势之一——向量化和在C级别的运算。如果你使用循环来搜索或筛选值，我们将看到有其他通常更快的方法来完成，而且它们使代码更易于理解。

### 6.6 运算符方法

你可能想知道为什么pandas还为标准运算符提供方法。通常，函数和方法有参数，允许你根据参数*参数化*或改变行为。双下划线方法通常在索引对齐后其中一个操作数缺失时填充`NaN`（对于Int64则是`<NA>`）。运算符方法有一个`fill_value`参数，可以改变这种行为。如果其中一个操作数缺失，它将使用`fill_value`代替。

如果我们使用默认参数调用`.add`方法，结果将与`+`运算符相同：

```python
>>> s1 + s2
1     NaN
2    55.0
2    64.0
2    65.0
2    74.0
4     NaN
dtype: float64

>>> s1.add(s2)
1     NaN
2    55.0
2    64.0
2    65.0
2    74.0
4     NaN
dtype: float64
```

然而，我们可以使用`fill_value`参数指定使用零代替：

```python
>>> s1.add(s2, fill_value=0)
1    10.0
2    55.0
2    64.0
2    65.0
2    74.0
4    53.0
dtype: float64
```

### 6.7 链式调用

使用方法而非运算符的另一个风格上的原因是它使*链式调用*操作更加容易。因为大多数pandas方法不会就地修改数据，而是返回一个新对象，我们可以继续在返回的对象上附加方法调用。我们将在本书中看到许多这样的例子。链式调用使代码易于阅读和理解。我们也可以使用运算符进行链式调用，但这需要我们将操作用括号括起来。

下面，我们使用运算符计算城市和高速公路里程的平均值：

```python
>>> ((city_mpg +
...     highway_mpg)
... / 2
... )
0         22.0
1         11.5
2         28.0
3         11.0
4         20.0
         ...
41139     22.5
41140     24.0
41141     21.0
41142     21.0
41143     18.5
Length: 41144, dtype: float64
```

这是一个使用链式调用计算城市和高速公路里程平均值的例子：

```python
>>> (city_mpg
...     .add(highway_mpg)
...     .div(2)
... )
0         22.0
1         11.5
2         28.0
3         11.0
4         20.0
         ...
41139     22.5
41140     24.0
41141     21.0
41142     21.0
41143     18.5
Length: 41144, dtype: float64
```

这是一个简单的例子，但我真的很喜欢链式调用如何帮助理解代码。我喜欢将这些操作放在单独的行中。我这样理解：“我们正在获取*city_mpg* Series，然后我们将*highway_mpg* Series加到它上面。最后，我们除以二。”

| 方法 | 运算符 | 描述 |
| :--- | :--- | :--- |
| s.add(s2) | s + s2 | Series相加 |
| s.radd(s2) | s2 + s | Series相加（反向） |
| s.sub(s2) | s - s2 | Series相减 |
| s.rsub(s2) | s2 - s | Series相减（反向） |
| s.mul(s2) / s.multiply(s2) | s * s2 | Series相乘 |
| s.rmul(s2) | s2 * s | Series相乘（反向） |
| s.div(s2) / s.truediv(s2) | s / s2 | Series相除 |



## 6. 运算符（与双下划线方法）

| 方法 | 运算符 | 描述 |
|---|---|---|
| `s.rdiv(s2)` `s.rtruediv(s2)` | `s2 / s` | 系列除法 |
| `s.mod(s2)` | `s % s2` | 系列取模 |
| `s.rmod(s2)` | `s2 % s` | 系列取模 |
| `s.floordiv(s2)` | `s // s2` | 系列整除 |
| `s.rfloordiv(s2)` | `s2 // s` | 系列整除 |
| `s.pow(s2)` | `s ** s2` | 系列幂运算 |
| `s.rpow(s2)` | `s2 ** s` | 系列幂运算 |
| `s.eq(s2)` | `s2 == s` | 系列元素级相等比较 |
| `s.ne(s2)` | `s2 != s` | 系列元素级不等比较 |
| `s.gt(s2)` | `s > 2` | 系列元素级大于比较 |
| `s.ge(s2)` | `s >= 2` | 系列元素级大于或等于比较 |
| `s.lt(s2)` | `s < 2` | 系列元素级小于比较 |
| `s.le(s2)` | `s <= 2` | 系列元素级小于或等于比较 |
| `np.invert(s)` | `~s` | 布尔系列的元素级取反（无pandas方法）。 |
| `np.logical_and(s, s2)` | `s & s2` | 布尔系列的元素级逻辑与（无pandas方法）。 |
| `np.logical_or(s, s2)` | `s | s2` | 布尔系列的元素级逻辑或（无pandas方法）。 |

表 6.1: 数学方法与运算符

### 6.8 总结

Pandas 系列响应大多数常见的数学运算。你可以直接使用运算符，操作将广播到所有值。或者，如果你想使链式调用更方便或参数化操作行为，也可以调用运算符的对应方法。

### 6.9 练习

使用你选择的数据集：

1.  将一个数值系列加到自身。
2.  向一个数值系列加10。
3.  使用 .add 方法将一个数值系列加到自身。
4.  阅读 .add 方法的文档。

## 第 7 章

## 聚合方法

聚合方法将系列的值归约为一个标量。聚合是你的老板希望看到的数据汇报数字。如果你在一家汉堡店工作，老板走进来问餐厅经营状况如何，你不会回答：“莎莉点了一个汉堡和薯条。乔点了一个芝士汉堡和奶昔。汤姆点了……”。

你的老板不关心那种细节。他们关心的是：

- 有多少人光顾（计数）
- 点了多少食物（计数）
- 总收入是多少（求和）
- 人们何时光顾（偏度）
- 平均消费金额是多少（均值）

聚合允许你将详细数据归约为单个值。本章将探讨如何在系列上执行此操作。

### 7.1 聚合

如果我们想计算系列的平均值，可以使用聚合方法 .mean：

```
>>> city_mpg.mean()
18.369045304297103
```

还有几个聚合属性。它们以 .is_ 开头。你不需要调用它们；它们会求值为 True 或 False：

```
>>> city_mpg.is_unique
False
```

```
>>> city_mpg.is_monotonic_increasing
False
```

需要注意的一个方法是 .quantile 方法。默认情况下，它返回 50% 分位数。你可以指定另一个分位数级别，或者传入一个分位数列表。在后一种情况下，调用 .quantile 的结果不再返回标量，而是一个 Series 对象：

## 系列聚合

```
>>> city_mpg.quantile()
17.0

>>> city_mpg.quantile(.9)
24.0

>>> city_mpg.quantile([.1, .5, .9])
0.1    13.0
0.5    17.0
0.9    24.0
Name: city08, dtype: float64
```

### 7.2 属性的计数与均值

这里是 pandas 中计算聚合的一个巧妙技巧。如果你想计算满足某些条件的值的数量，可以使用 .sum 方法。例如，如果我们想得到油耗大于 20 的汽车数量和百分比，可以使用以下代码：

```
>>> (city_mpg
...     .gt(20)
...     .sum()
... )
10272
```

如果你想计算满足某些条件的值的百分比，可以应用 .mean 方法：

```
>>> (city_mpg
...     .gt(20)
...     .mul(100)
...     .mean()
... )
24.965973167412017
```

这个技巧源于 Python 将 True 视为 1，将 False 视为 0。（在语言的早期版本中，True 和 False 不存在，因此程序员使用 1 和 0 作为替代）。为了保持向后兼容性，该语言保留了布尔值的数学运算。如果你对一个布尔值系列求和，结果是 True 值的计数。如果你对一个布尔值系列取均值，结果是 True 值所占的比例。你可以将此技巧用于任何布尔值系列。

系列上有一系列聚合方法，它们列在下面的表格中。

### 7.3 .agg 和聚合字符串

最后，.agg 方法执行聚合（考虑到其名称，这并不太令人惊讶）。但与 .quantile 类似，它根据调用方式也会以其他方式转换数据。

你可以使用 .agg 来计算均值：

```
>>> city_mpg.agg('mean')
```

然而，使用 city_mpg.mean() 更简单。.agg 的优势在于能够执行多次聚合。在这种情况下，它返回一个系列。你可以传入聚合方法的名称、NumPy 归约函数、Python 聚合，或者定义自己的聚合函数。以下是一个调用所有这些类型归约的示例：

```
>>> import numpy as np
>>> def second_to_last(s):
...     return s.iloc[-2]

>>> city_mpg.agg(['mean', np.var, max, second_to_last])
mean                       18.369045
var                        62.503036
max                       150.000000
second_to_last             18.000000
Name: city08, dtype: float64
```

以下是 .agg 方法接受的字符串。你也可以传入其他字符串，但它们将返回非聚合结果。当你向 .agg 传入一个字符串时，pandas 会将其映射到 Series 上找到的方法：

| 方法 | 描述 |
|---|---|
| 'all' | 如果每个值都为真，则返回 True。 |
| 'any' | 如果任何值为真，则返回 True。 |
| 'autocorr' | 返回系列与其平移自身的 Pearson 相关系数。可以通过关键字参数覆盖滞后阶数（默认为 1）。 |
| 'corr' | 返回系列与其他系列的 Pearson 相关系数。需要指定 other。 |
| 'count' | 返回非缺失值的计数。 |
| 'cov' | 返回系列与其他系列的协方差。需要指定 other。 |
| 'dtype' | 系列的数据类型。 |
| 'dtypes' | 系列的数据类型。 |
| 'empty' | 如果系列中没有值，则为 True。 |
| 'hasnans' | 如果系列中存在缺失值，则为 True。 |
| 'idxmax' | 返回最大值的索引值。 |
| 'idxmin' | 返回最小值的索引值。 |
| 'is_monotonic' | 如果值始终递增，则为 True。 |
| 'is_monotonic_decreasing' | 如果值始终递减，则为 True。 |
| 'is_monotonic_increasing' | 如果值始终递增，则为 True。 |
| 'kurt' | 返回“超额”峰度（0 为正态分布）。大于 0 的值比正态分布有更多异常值。 |
| 'mad' | 返回平均绝对偏差。 |
| 'max' | 返回最大值。 |
| 'mean' | 返回平均值。 |
| 'median' | 返回中位数。 |
| 'min' | 返回最小值。 |
| 'nbytes' | 返回数据的字节数。 |
| 'ndim' | 返回数据的维度数 (1)。 |
| 'nunique' | 返回唯一值的计数。 |
| 'quantile' | 返回中位数。可以通过 q 参数指定其他分位数。 |
| 'sem' | 返回无偏标准误差。 |
| 'size' | 返回数据的大小。 |
| 'skew' | 返回数据的无偏偏度。负值表示尾部在左侧。 |
| 'std' | 返回数据的标准差。 |
| 'sum' | 返回系列的总和。 |

表 7.1: 聚合字符串及其描述

下面是各种聚合方法和属性的表格。

| 方法 | 描述 |
|---|---|
| s.agg(func=None, axis=0, *args, **kwargs) | 如果 func 是单个聚合函数，则返回标量。如果向 func 传入聚合列表，则返回一个系列。 |
| s.all(axis=0, bool_only=None, skipna=True, level=None) | 如果每个值都为真，则返回 True。否则返回 False |
| s.any(axis=0, bool_only=None, skipna=True, level=None) | 如果至少有一个值为真，则返回 True。否则返回 False |
| s.autocorr(lag=1) | 返回 s 与其平移后的 Pearson 相关系数 |
| s.corr(other, method='pearson') | 返回 'pearson'、'spearman'、'kendall' 或可调用对象的相关系数。 |
| s.cov(other, min_periods=None) | 返回协方差。 |
| s.max(axis=None, skipna=None, level=None, numeric_only=None) | 返回最大值。 |
| s.min(axis=None, skipna=None, level=None, numeric_only=None) | 返回最小值。 |
| s.mean(axis=None, skipna=None, level=None, numeric_only=None) | 返回平均值。 |
| s.median(axis=None, skipna=None, level=None, numeric_only=None) | 返回中位数。 |
| s.prod(axis=None, skipna=None, level=None, numeric_only=None, min_count=0) | 返回 s 值的乘积。 |

36



### 7.4 小结

在本章中，我们讨论了在序列中汇总数据的方法。当你开始分析数据时，会发现这些方法会频繁出现。需要注意的是，这些方法同样适用于数据框。

### 7.5 练习

使用你选择的数据集：

- 1. 计算序列中非缺失值的数量。
- 2. 计算序列中的条目数。
- 3. 计算序列中唯一条目的数量。
- 4. 计算序列的平均值。
- 5. 计算序列的最大值。
- 6. 使用 `.agg` 方法计算上述所有内容。

---

# 第8章
转换方法

有时你需要更改数据类型。这可能是由于数据格式不包含类型信息，或者通过更改类型可以获得更好的性能（更多的操作选项或使用更少的内存）。
在本章中，我们将探讨你可能想要对序列进行的各种转换。

### 8.1 自动转换

在 pandas 1.0 中，引入了一个新的转换方法，`.convert_dtypes`。它尝试将序列转换为支持 `pd.NA` 的类型。在我们的 `city_mpg` 序列示例中，它会将类型从 `int64` 更改为 `Int64`：

```python
>>> city_mpg.convert_dtypes()
0        19
1         9
2        23
3        10
4        17
        ...
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: Int64
```

我发现 `.convert_dtypes` 有点过于“神奇”了。我更倾向于对数据的处理有更明确的控制。
要为序列指定类型，可以尝试使用 `.astype` 方法。我们的城市油耗可以用16位整数存储，但8位整数不行，因为有符号8位整数的最大值为127，而我们的数据中有些汽车的值为150：

```python
>>> city_mpg.astype('Int16')
0        19
1         9
2        23
3        10
4        17
        ...
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: Int16
```

```python
>>> city_mpg.astype('Int8')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: cannot safely cast non-equivalent int64 to int8
```

使用正确的类型可以节省大量内存。默认的数值类型宽度为8字节（64位，即 `int64` 或 `float64`）。如果可以使用更窄的类型，就可以减少内存占用，从而腾出内存来处理更多数据。
你可以使用 NumPy 来查看整数和浮点数类型的限制：

```python
>>> np.iinfo('int64')
iinfo(min=-9223372036854775808, max=9223372036854775807, dtype=int64)

>>> np.iinfo('uint8')
iinfo(min=0, max=255, dtype=uint8)

>>> np.finfo('float16')
finfo(resolution=0.001, min=-6.55040e+04, max=6.55040e+04, dtype=float16)

>>> np.finfo('float64')
finfo(resolution=1e-15, min=-1.7976931348623157e+308,
      max=1.7976931348623157e+308, dtype=float64)
```

### 8.2 内存使用

要计算序列的内存使用量，可以使用 `.nbytes` 属性或 `.memory_usage` 方法。后者在处理对象类型时很有用，因为你可以传入 `deep=True` 来包含序列中 Python 对象使用的内存量。
这里我们比较了默认数值整数与 `Int16` 的内存使用情况：

```python
>>> city_mpg.nbytes
329152

>>> city_mpg.astype('Int16').nbytes
123432
```

对对象类型使用 `.nbytes` 只会显示 Pandas 对象本身占用的内存量。汽车的 *品牌* 是字符串，存储为对象类型。要获取包含字符串的内存量，我们需要使用 `.memory_usage` 方法：

```python
>>> make = df.make
>>> make.nbytes
329152

>>> make.memory_usage()
329280

>>> make.memory_usage(deep=True)
2606395
```

`.nbytes` 的值仅是数据本身使用的内存，不包括序列的辅助部分。`.memory_usage` 包含了索引的内存，并且可以包括对象类型的内存贡献。

在下一节中，我们将讨论转换为分类类型。可以看到，对于 `make` 数据，我们将节省大量内存：

```python
>>> (make
....     .astype('category')
....     .memory_usage(deep=True)
.... )
95888
```

### 8.3 字符串和分类类型

`.astype` 方法也可以将数值序列转换为字符串，如果你传入 `str` 的话。请注意下面示例中的 `dtype`：

```python
>>> city_mpg.astype(str)
0        19
1         9
2        23
3        10
4        17
        ...
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: object
```

要转换为分类类型，可以传入 `'category'` 作为类型：

```python
>>> city_mpg.astype('category')
0        19
1         9
2        23
3        10
4        17
        ...
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: category
Categories (105, int64): [6, 7, 8, 9, ..., 137, 138, 140, 150]
```

分类序列对字符串数据很有用，并且可以节省大量内存。这是因为当你有字符串数据时，pandas 会存储 Python 字符串。当你将其转换为分类数据时，pandas 不再为每个值使用 Python 字符串，而是进行优化，使得重复值不会被重复存储。你仍然拥有 `.str` 属性提供的所有功能，但它可能带来大量的内存节省（如果你有许多重复值）以及性能提升，因为你不需要执行那么多的字符串操作。

### 8.4 有序分类

要创建有序分类，你需要定义自己的 `CategoricalDtype`：

```python
>>> values = pd.Series(sorted(set(city_mpg)))
>>> city_type = pd.CategoricalDtype(categories=values,
...                                    ordered=True)
>>> city_mpg.astype(city_type)
0       19
1        9
2       23
3       10
4       17
..
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: category
Categories (105, int64): [6 < 7 < 8 < 9 ... 137 < 138 < 140 < 150]
```

下面关于分类的部分将讨论它们的更多特性。
下表列出了你可以传入 `.astype` 的类型。

| 字符串或类型 | 描述 |
| :--- | :--- |
| str 'str' | 转换为 Python 字符串类型 |
| 'string' | 转换为 pandas 字符串类型（支持 pd.NA） |
| int 'int' 'int64' 'int32' 'uint32' | 转换为 NumPy int64。转换为32位有符号或无符号 NumPy 整数（也可以使用16位和8位）。 |
| 'Int64' | 转换为 pandas Int64（支持 pd.NA）。转换浮点数或字符串时可能会出错。 |
| float 'float' 'float64' | 转换为 NumPy float64（也可以支持32位或16位）。 |
| 'category' | 转换为分类类型（支持 pd.NA）。也可以使用 CategoricalDtype 的实例。 |
| dates | 不要用于日期转换，请使用 pd.to_datetime。 |

*表 8.1：列转换的类型和字符串*

### 8.5 转换为其他类型

`.to_numpy` 方法（或 `.values` 属性）将返回一个 NumPy 数组，而 `.to_list` 将返回一个 Python 列表。我建议除非必要，否则避免使用这些方法。有时使用原生 NumPy 会更快，但也有缺点。我发现 pandas 对象更友好，代码也更容易阅读。使用 Python 列表会显著降低代码性能。

如前所述，序列对象是数据框中的一列。然而，你可能需要将序列转换回数据框。当我们讨论数据框时，我们将展示如何向其中添加列，但如果你只需要一个单列的数据框，可以使用 `.to_frame` 方法：



### 8.6 总结

```
>>> city_mpg.to_frame()
       city08
0          19
1           9
2          23
3          10
4          17
...        ...
41139      19
41140      20
41141      18
41142      18
41143      16
[41144 rows x 1 columns]
```

此外，有许多转换方法可以将数据导出为其他格式，包括 CSV、Excel、HDF5、SQL、JSON 等。这些方法也存在于数据框中，我发现我只在数据框上使用它们，而从不在 Series 对象上使用。我们将在数据框序列化章节中更详细地讨论它们。请了解这些方法，并认识到如果你理解了它们在数据框上的工作方式，这些知识将可以映射回 Series。

最后，要转换为 datetime，请使用 pandas 中的 `to_datetime` 函数。如果你想要添加时区信息，则稍微复杂一些。日期部分将对此进行讨论。

| 方法 | 描述 |
| --- | --- |
| s.convert_dtypes(infer_objects=True, convert_string=True, convert_integer=True, convert_boolean=True, convert_floating=True) | 将类型转换为适当的 pandas 1 类型（支持 NA）。不会尝试减少整数或浮点类型的大小。 |
| s.astype(dtype, copy=True, errors='raise') | 将 series 转换为特定类型。如果 errors='ignore'，则在错误时返回原始 series。 |
| pd.to_datetime(arg, errors='raise', dayfirst=False, yearfirst=False, utc=None, format=None, exact=True, unit=None, infer_datetime_format=False, origin='unix', cache=True) | 将 arg（一个 series）转换为 datetime。使用 format 指定 strftime 字符串。 |
| s.to_numpy(dtype=None, copy=False, na_value=object, **kwargs) | 将 series 转换为 NumPy 数组。 |
| s.values | 将 series 转换为 NumPy 数组。 |
| s.to_frame(name=None) | 返回 series 的数据框表示。 |
| pd.CategoricalDtype(categories=None, ordered=False) | 创建分类数据的类型。 |
| **表 8.2：聚合方法和属性** | |

### 8.6 总结

拥有正确的类型非常方便。它不仅节省内存，还启用了一些原本繁琐的操作。每当我教授学生数据分析的基础知识时，我都会确保他们逐列检查并确定该列的正确类型。

## 8. 转换方法

### 8.7 练习

使用你选择的数据集：

- 1. 将一个数字列转换为更小的类型。
- 2. 计算通过转换为更小数字类型节省的内存。
- 3. 将一个字符串列转换为分类类型。
- 4. 计算通过转换为分类类型节省的内存。

# 第 9 章
## 操作方法

我认为操作方法是 pandas 的主力工具。当我有一个数据集，试图理解、清理和建模时，我会使用作用于 series 并返回新 series（通常具有相同索引）的方法，然后将其放回我正在处理的数据框中。我们在此讨论的大多数方法操作 series 的值但保留索引。在本章中，我们将探讨这些方法。

### 9.1 .apply 和 .where

`.apply` 是一个奇特的方法，我经常告诉学生要避免使用它，但有时它很方便。此方法允许你逐个元素地对每个值应用一个函数。如果你传入一个适用于数组的 NumPy 函数，它会将操作广播到 series。

然而，通常当我看到这个方法被使用时，这是一个代码坏味道。为什么呢？因为 `.apply` 方法通常对 series 中的每个单独值进行操作，对于每个值都会调用一次函数。如果你的 series 中有一百万个值，它将被调用一百万次。它打破了我们可以利用 pandas 中快速向量化代码路径，让我们回到使用缓慢的 Python 代码。

例如，我们之前检查了里程表中的值是否大于 20。我们也可以用 `.apply` 方法来完成。我将使用 Jupyter 的 `%%timeit` 单元格魔法来微基准测试这一点（注意这只能在 Jupyter 或 IPython 中工作）：

```
>>> def gt20(val):
...     return val > 20
```

```
>>> %%timeit
>>> city_mpg.apply(gt20)
7.32 ms ± 390 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

相比之下，如果我们使用广播的 `.gt` 方法，它的运行速度几乎快 50 倍：

```
>>> %%timeit
>>> city_mpg.gt(20)
156 µs ± 30.2 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

这里是另一个例子。我将查看数据集中的 `make` 列。这包含了每辆汽车的制造公司。其中有很多品牌。我可能想将我的数据集限制为显示前五个品牌，并将其他所有内容标记为 Other。为此，我将使用 `.value_counts` 方法获取频率：

```
>>> make = df.make
```

```
>>> make
0         Alfa Romeo
1           Ferrari
2             Dodge
3             Dodge
4            Subaru
          ...
41139        Subaru
41140        Subaru
41141        Subaru
41142        Subaru
41143        Subaru
Name: make, Length: 41144, dtype: object
```

```
>>> make.value_counts()
Chevrolet                 4003
Ford                      3371
Dodge                     2583
GMC                       2494
Toyota                    2071
                          ...
Superior Coaches Div E.p. Dutton       1
Vixen Motor Company                   1
London Coach Co Inc                   1
Panoz Auto-Development                1
Qvale                                 1
Name: make, Length: 136, dtype: int64
```

索引中的前五个条目是我想要保留的值，其他所有内容我想用 *Other* 替换。以下是使用 `.apply` 的示例：

```
>>> top5 = make.value_counts().index[:5]
>>> def generalize_top5(val):
...     if val in top5:
...         return val
...     return 'Other'
```

```
>>> make.apply(generalize_top5)
0        Other
1        Other
2        Dodge
3        Dodge
4        Other
          ...
41139    Other
41140    Other
41141    Other
41142    Other
41143    Other
Name: make, Length: 41144, dtype: object
```

请注意，当我们已经定义了一个要传递给 `.apply` 的函数时，我们并不调用该函数。在上面的例子中，我们没有调用 `generalize_top5`，只是将其传递给 `.apply`。`.apply` 方法会为我们调用该函数。

在上面的例子中，`generalize_top5` 对每个值调用一次。一种更快、更符合习惯的方式是使用 `.where` 方法。此方法接受一个 *布尔数组* 来标记条件为真的位置。`.where` 方法保留调用它的 series（下面的例子中是 make）中布尔数组为真的值，如果布尔数组为假，则使用第二个参数 other 的值：

```
>>> make.where(make.isin(top5), other='Other')
0 Other
1 Other
2 Dodge
3 Dodge
4 Other
...
41139 Other
41140 Other
41141 Other
41142 Other
41143 Other
Name: make, Length: 41144, dtype: object
```

`.where` 方法经过优化，如果你查看计时结果，它大约快六倍：

```
>>> %%timeit
>>> make.apply(generalize_top5)
23.3 ms ± 3.31 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

```
>>> %%timeit
>>> make.where(make.isin(top5), 'Other')
4.49 ms ± 1.94 ms per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

`.where` 方法的补充是 `.mask` 方法。在条件为 False 的地方，它保留原始值；如果为 True，则用 other 参数替换值。以下是我们 where 语句的 .mask 版本：

### .where 方法

| make | |
|---|---|
| 0 | Oldsmobile |
| 1 | Chrysler |
| 2 | Ford |
| 3 | Jeep |
| 4 | BMW |
| 15 | Chevrolet |
| 16 | Mitsubishi |
| 17 | GMC |
| 18 | Chevrolet |
| 19 | Suzuki |

| make.isin(top5) | |
|---|---|
| 0 | False |
| 1 | False |
| 2 | True |
| 3 | False |
| 4 | False |
| 15 | True |
| 16 | False |
| 17 | True |
| 18 | True |
| 19 | False |

```
make.where(
make.isin(top5),
other='Other')
```

| | |
|---|---|
| 0 | Other |
| 1 | Other |
| 2 | Ford |
| 3 | Other |
| 4 | Other |
| 15 | Chevrolet |
| 16 | Other |
| 17 | GMC |
| 18 | Chevrolet |
| 19 | Other |

```
top5
['Chevrolet', 'Ford', 'Dodge', 'GMC', 'Toyota']
```

图 9.1：.where 方法保留索引为 True 的值，并使用 other 参数指定 False 的值。



## 9. 操作方法

```python
>>> make.mask(~make.isin(top5), other='Other')
0         Other
1         Other
2         Dodge
3         Dodge
4         Other
         ...
41139     Other
41140     Other
41141     Other
41142     Other
41143     Other
Name: make, Length: 41144, dtype: object
```

波浪号 `~` 执行布尔数组的反转，将所有真值切换为假值，反之亦然。

在 pandas 中，完成某项任务往往不止一种方法。我个人倾向于使用 `.where`，而忽略 `.mask`，因为它是 `.where` 的补集。

### 9.2 使用 Pandas 进行 If Else 判断

我将再展示一段代码，以说明我认为 pandas 存在一个缺点的地方。如果我想保留前五名品牌，并将前十名中的其余品牌标记为 *Top10*，其余的标记为 *Other*，pandas 没有内置方法来做到这一点。我可以使用以下函数并结合 `.apply` 方法：

```python
>>> vc = make.value_counts()
>>> top5 = vc.index[:5]
>>> top10 = vc.index[:10]
>>> def generalize(val):
...     if val in top5:
...         return val
...     elif val in top10:
...         return 'Top10'
...     else:
...         return 'Other'

>>> make.apply(generalize)
0         Other
1         Other
2         Dodge
3         Dodge
4         Other
         ...
41139     Other
41140     Other
41141     Other
41142     Other
41143     Other
Name: make, Length: 41144, dtype: object
```

要在 pandas 中复现此功能，我需要链式调用 `.where`：

```python
>>> (make
...     .where(make.isin(top5), 'Top10')
...     .where(make.isin(top10), 'Other')
... )
```

```python
0       Other
1       Other
2       Dodge
3       Dodge
4       Other
        ...
41139    Other
41140    Other
41141    Other
41142    Other
41143    Other
Name: make, Length: 41144, dtype: object
```

另一个选择是使用 NumPy 库中的 `select` 函数。此函数适用于 pandas Series。其接口接受一个布尔数组列表和一个包含相应替换值的列表。最后，你可以为它提供一个默认值：

```python
>>> import numpy as np
>>> np.select([make.isin(top5), make.isin(top10)],
...     [make, 'Top10'], 'Other')
array(['Other', 'Other', 'Dodge', ..., 'Other', 'Other', 'Other'],
      dtype=object)
```

注意，这会返回一个 NumPy 数组。如果需要，你可以将其包装成一个 Series。对于比链式调用 `.where` 更长的 if 语句，我喜欢这种语法，因为我认为它更容易理解：

```python
>>> pd.Series(np.select([make.isin(top5), make.isin(top10)],
...     [make, 'Top10'], 'Other'), index=make.index)
0       Other
1       Other
2       Dodge
3       Dodge
4       Other
        ...
41139    Other
41140    Other
41141    Other
41142    Other
41143    Other
Length: 41144, dtype: object
```

### 9.3 缺失数据

填充缺失数据是另一个常见操作，这一点很重要，因为许多机器学习算法在存在缺失数据时无法工作。此外，谨慎地了解有多少数据缺失，以确保你从数据中获得完整的信息，是明智之举。

`cylinders` 列有缺失值。还记得我们用来计算具有某种属性的项目数量的技巧吗？我们可以用它来确定缺失条目的数量。我们将属性转换为布尔值（使用 `.isna`），然后对其调用 `.sum`：

```python
>>> cyl = df.cylinders
>>> (cyl
...     .isna()
...     .sum()
... )
206
```

仅从 *cylinders* Series 来看，很难确定这些值为何缺失。通常，我们会有更多的上下文，而 DataFrame 会提供这些信息。我们将使用与气缸值对应的 *make* 列来提供一些见解。首先，让我们找到 *cylinders* 列中值缺失的索引，然后显示这些品牌是什么：

```python
>>> missing = cyl.isna()
>>> make.loc[missing]
7138       Nissan
7139       Toyota
8143       Toyota
8144       Ford
8146       Ford
         ...
34563      Tesla
34564      Tesla
34565      Tesla
34566      Tesla
34567      Tesla
Name: make, Length: 206, dtype: object
```

> **注意**
> 我们经常使用相同的术语来表示不同的项。在 pandas 中，Series 和 DataFrame 都有一个 *index*（索引），即命名每一行的值。此外，我们使用 *index operation*（索引操作），通过方括号（`[` 和 `]`）执行，从 Series 或 DataFrame 中选择值。我将尽量使用名词 "index" 来讨论 Series 或 DataFrame 的成员。如果我使用 "index" 作为动词，或说 "index operation"，则指的是选择数据子集。下面，我是对 `.loc` 属性进行索引。我也可以说我正在执行一个索引操作：

`make.loc[missing]`

我们将在讨论索引时介绍 `.loc` 属性。目前，请理解如果我们用一个布尔数组索引 `.loc`，它会返回布尔数组为真的行。

### 9.4 填充缺失数据

看起来，气缸信息在电动汽车中缺失。特斯拉汽车——因为它有电动发动机，而不是内燃机——有零个气缸。`.fillna` 方法允许你为任何缺失数据指定一个替换值。要用 0 填充缺失值，我们可以这样做：

```python
>>> cyl[cyl.isna()]
7138       NaN
7139       NaN
8143       NaN
8144       NaN
8146       NaN
         ...
34563      NaN
34564      NaN
34565      NaN
34566      NaN
34567      NaN
Name: cylinders, Length: 206, dtype: float64
```

# Series 的缺失数据

![](img/45632ceba5f37f31e6cc5c395788bbc9_62_0.png)

图 9.2：我们可以丢弃缺失数据或用其他值填充它。

```python
>>> cyl.fillna(0).loc[7136:7141]
7136    6.0
7137    6.0
7138    0.0
7139    0.0
7140    6.0
7141    6.0
Name: cylinders, dtype: float64
```

> **注意**
> 在本书中，我展示的几乎每个操作都不会修改数据。换句话说，上述操作返回一个新的 Series，其中缺失值被替换为零。如果我想更新我的 `cyl` 变量，我需要将其赋值给这个新结果。通常，我最终会链式调用每个命令，并构建一系列操作。

### 9.5 数据插值

替换缺失数据的另一个选择是 `.interpolate` 方法。如果数据是有序的（时间序列数据通常如此）并且数据中存在空洞，这会很方便。例如，如果你有温度测量值 `temp`，你可以使用以下方法填充这些值：

```python
>>> temp = pd.Series([32, 40, None, 42, 39, 32])
>>> temp
0    32.0
1    40.0
2     NaN
3    42.0
4    39.0
5    32.0
dtype: float64

>>> temp.interpolate()
0    32.0
1    40.0
2    41.0
3    42.0
4    39.0
5    32.0
dtype: float64
```

请注意，索引标签 2 的值缺失，但是，索引标签 1 和 3 有值。插值后，缺失值变为 41.0，这是缺失值周围值的插值结果。

### 9.6 数据截断

如果你的数据中有异常值，你可能想使用 `.clip` 方法。在下面的示例中，`city` 的前 447 个条目范围从 9 到 31：

```python
>>> city_mpg.loc[:446]
0      19
1       9
2      23
3      10
4      17
      ...
442    15
443    15
444    15
445    15
446    31
Name: city08, Length: 447, dtype: int64
```

# .sort_values 方法

![](img/45632ceba5f37f31e6cc5c395788bbc9_64_0.png)

图 9.3：`.sort_values` 方法将返回一个按值排序的新 Series（原始标签按相应顺序排列）。

我们可以使用以下代码将值修剪到第 5 百分位（11.0）和第 95 百分位（27.0）之间：

```python
>>> (city_mpg
...     .loc[:446]
...     .clip(lower=city_mpg.quantile(.05),
...            upper=city_mpg.quantile(.95)))
0      19
1      11
2      23
3      11
4      17
      ...
442    15
443    15
444    15
445    15
446    27
Name: city08, Length: 447, dtype: int64
```

实际上，如果你深入研究 `.clip` 的实现，你会看到它调用了 `.where`。以下是 `.clip` 调用的 `._clip_with_scalar` 方法的一部分：

```python
if upper is not None:
    subset = self.to_numpy() <= upper
    result = result.where(subset, upper)
if lower is not None:
    subset = self.to_numpy() >= lower
    result = result.where(subset, lower)
```

### 9.7 值排序

还有其他操作方法可能返回具有不同索引条目的对象。`.sort_values` 方法将按升序对值进行排序，并相应地重新排列索引：

```python
>>> city_mpg.sort_values()
7981      6
```

## 9. 操作方法

34557      6
37161      6
21060      6
35887      6
...
34563    138
34564    140
32599    150
31256    150
33423    150
Name: city08, Length: 41144, dtype: int64

请注意，由于索引对齐，你仍然可以在已排序的序列上执行数学运算（以及许多其他操作）：

```
>>> (city_mpg.sort_values() + highway_mpg) / 2
0      22.0
1      11.5
2      28.0
3      11.0
4      20.0
...
41139    22.5
41140    24.0
41141    21.0
41142    21.0
41143    18.5
Length: 41144, dtype: float64
```

### 9.8 对索引进行排序

如果你想对一个序列的索引进行排序，可以使用 `.sort_index` 方法。下面我们先通过对值排序来“打乱”索引，然后再基本恢复原状：

```
>>> city_mpg.sort_values().sort_index()
0      19
1       9
2      23
3      10
4      17
..
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: int64
```

### 9.9 删除重复项

许多数据集都有重复条目。`.drop_duplicates` 方法会移除出现多次的值。你可以使用 `keep` 参数来决定是保留第一次出现的重复值还是最后一次。如果将其设置为 'last'，它将使用最后一个值。默认值是 'first'。如果你将其设置为 False，它会移除所有重复值（包括初始值）。请注意，此调用会保留原始索引。但是，现在只有 105 个结果（从 41144 个减少而来），因为重复项已被移除：

```
>>> city_mpg.drop_duplicates()
0      19
1       9
2      23
3      10
4      17
...
34364    127
34409    114
34564    140
34565    115
34566    104
Name: city08, Length: 105, dtype: int64
```

### 9.10 数据排名

`.rank` 方法会返回一个序列，该序列保留原始索引但使用原始序列中值的排名。你可以使用 `method` 参数来控制排名方式。默认情况下，如果两个值相同，它们的排名将是它们所占位置的平均值。你可以指定 'min' 将相同的值放在同一排名，或者 'dense' 以不跳过任何位置：

```
>>> city_mpg.rank()
0    27060.5
1      235.5
2    35830.0
3        607.5
4       19484.0
...
41139   27060.5
41140   29719.5
41141   23528.0
41142   23528.0
41143   15479.0
Name: city08, Length: 41144, dtype: float64

>>> city_mpg.rank(method='min')
0       25555.0
1         136.0
2       35119.0
3         336.0
4       17467.0
...
41139   25555.0
41140   28567.0
41141   21502.0
41142   21502.0
41143   13492.0
Name: city08, Length: 41144, dtype: float64

>>> city_mpg.rank(method='dense')
0        14.0
1         4.0
2        18.0
3         5.0
4        12.0
...
41139    14.0
41140    15.0
41141    13.0
41142    13.0
41143    11.0
Name: city08, Length: 41144, dtype: float64
```

### 9.11 替换数据

`.replace` 方法允许你将值映射到新值。指定如何替换值的方式有很多种。你可以指定一个完整的字符串来替换另一个字符串，或者使用字典将旧值映射到新值。此示例使用了前一种方法：

```
>>> make.replace('Subaru', 'スバル')
0           Alfa Romeo
1              Ferrari
2              Dodge
3              Dodge
4              スバル
...
41139            スバル
41140            スバル
41141            スバル
41142            スバル
41143            スバル
Name: make, Length: 41144, dtype: object
```

如果你提供 `regex=True` 参数，`to_replace` 参数的值可以包含正则表达式。在此示例中，我们使用正则表达式捕获组（它们通过表达式中的括号指定）。在 `value` 参数中，我们在替换原始值时引用这些组（`\1` 指第一个括号内的内容，`\2` 指第二个括号内的内容）：

```
>>> make.replace(r'(Fer)ra(r.*)',
    value=r'\2-other-\1', regex=True)
0       Alfa Romeo
1    ri-other-Fer
2          Dodge
3          Dodge
4         Subaru
       ...
41139       Subaru
41140       Subaru
41141       Subaru
41142       Subaru
41143       Subaru
Name: make, Length: 41144, dtype: object
```

### 9.12 数据分箱

你也可以对数据进行分箱。使用 `cut` 函数，你可以创建等宽的箱体：

```
>>> pd.cut(city_mpg, 10)
0     (5.856, 20.4]
1     (5.856, 20.4]
2        (20.4, 34.8]
3        (5.856, 20.4]
4        (5.856, 20.4]
    ...
41139    (5.856, 20.4]
41140    (5.856, 20.4]
41141    (5.856, 20.4]
41142    (5.856, 20.4]
41143    (5.856, 20.4]
Name: city08, Length: 41144, dtype: category
Categories (10, interval[float64]): [(5.856, 20.4] < (20.4, 34.8] < ...
    (121.2, 135.6] < (135.6, 150.0]]
```

请注意，此调用的结果是一个具有分类值的序列。
如果你对箱体边缘有特定的尺寸，可以指定它们。在以下示例中，创建了五个箱体（因此你需要提供六个边缘值）：

```
>>> pd.cut(city_mpg, [0, 10, 20, 40, 70, 150])
0        (10, 20]
1        (0, 10]
2        (20, 40]
3        (0, 10]
4        (10, 20]
    ...
41139    (10, 20]
41140    (10, 20]
41141    (10, 20]
41142    (10, 20]
41143    (10, 20]
Name: city08, Length: 41144, dtype: category
Categories (5, interval[int64]): [(0, 10] < (10, 20] < (20, 40]
    < (40, 70] < (70, 150]]
```

请注意，箱体是半开区间。它们不包含起始值，但包含结束值。如果 city_mpg 序列中有值为 0 或高于 150 的值，它们在分箱后将会丢失。
你也可以使用分位数对数据进行分箱。如果你想创建 10 个箱体，每个箱体包含大约相同数量的条目（而不是每个箱体宽度相同），请使用 `qcut` 函数：

```
>>> pd.qcut(city_mpg, 10)
0        (18.0, 20.0]
1        (5.999, 13.0]
2        (21.0, 24.0]
3        (5.999, 13.0]
4        (16.0, 17.0]
    ...
41139    (18.0, 20.0]
41140    (18.0, 20.0]
41141    (17.0, 18.0]
41142    (17.0, 18.0]
41143    (15.0, 16.0]
Name: city08, Length: 41144, dtype: category
Categories (10, interval[float64]): [(5.999, 13.0] < (13.0, 14.0] < ...
    (18.0, 20.0] < (20.0, 21.0] < (21.0, 24.0] < (24.0, 150.0]]
```

这两个函数都允许你设置要使用的标签，而不是它们生成的分类区间：

```
>>> pd.qcut(city_mpg, 10, labels=list(range(1,11)))
0        7
1        1
2        9
3        1
4        5
  ..
41139    7
41140    7
41141    6
41142    6
41143    4
Name: city08, Length: 41144, dtype: category
Categories (10, int64): [1 < 2 < 3 < 4 ... 7 < 8 < 9 < 10]
```

| 方法 | 描述 |
| :--- | :--- |
| `s.apply(func, convert_dtype=True, args=(), **kwds)` | 传入一个适用于该序列的 NumPy 函数，或一个适用于单个值的 Python 函数。args 和 kwds 是 func 的参数。返回一个序列，如果 func 返回一个序列，则返回一个数据框。 |
| `s.where(cond, other=nan, inplace=False, axis=None, level=None, errors='raise', try_cast=False)` | 传入一个布尔序列/数据框、列表或可调用对象作为 cond。如果值为 True，则保留它，否则使用 other 的值。如果它是一个函数，它接收一个序列并应返回一个布尔序列。 |
| `np.select(condlist, choicelist, default=0)` | 传入一个布尔数组列表作为 condlist。如果值为 true，则使用 choicelist 中对应的值。如果多个条件为 True，则只使用第一个。返回一个 NumPy 数组。 |
| `s.fillna(value=None, method=None, axis=None, inplace=False, limit=None, downcast=None)` | 传入一个标量、字典、序列或数据框作为 value。如果它是标量，则使用该值；否则使用旧值的索引来映射到新值。 |
| `s.interpolate(method='linear', axis=0, limit=None, inplace=False, limit_direction=None, limit_area=None, downcast=None, **kwargs)` | 对缺失值执行插值。方法可以是 linear, time 等。 |
| `s.clip(lower=None, upper=None, axis=None, inplace=False, *args, **kwargs)` | 返回一个新序列，其中的值被截断到 lower 和 upper 之间。 |
| `s.sort_values(axis=0, ascending=True, inplace=False, kind='quicksort', na_position='last', ignore_index=False, key=None)` | 返回一个按值排序的序列。kind 选项可以是 'quicksort', 'mergesort' (稳定), 或 'heapsort'。na_position 指示 NaN 的位置，可以是 'first' 或 'last'。 |
| `s.sort_index(axis=0, level=None, ascending=True, inplace=False, kind='quicksort', na_position='last', sort_remaining=True, ignore_index=False, key=None)` | 返回一个按索引排序的序列。kind 选项可以是 'quicksort', 'mergesort' (稳定), 或 'heapsort'。na_position 指示 NaN 的位置，可以是 'first' 或 'last'。 |
| `s.drop_duplicates(keep='first', inplace=False)` | 删除重复项。keep 可以是 'first', 'last' 或 False。（如果为 False，则移除所有重复的值）。 |

### 9.13 总结

在本章中，我们探讨了许多用于修改数据的有用方法和函数。我们学习了如何使用`.apply`方法进行函数应用，但建议尽量避免使用它，转而使用`np.select`以获得更好的性能。我们讨论了处理缺失数据的各种方法。我们看到了如何对值和索引进行排序。我们可以替换数据，也可以对数据进行分箱。随着你开始分析数据，这些操作将变得非常有用。

### 9.14 练习

使用你选择的数据集：

- 1. 使用`.apply`，从一个数值列创建一个新序列，如果值大于或等于均值则为'high'，如果低于均值则为'low'。
- 2. 使用`np.select`，从一个数值列创建一个新序列，如果值大于或等于均值则为'high'，如果低于均值则为'low'。
- 3. 计时比较前两种解决方案，看看哪个更快。
- 4. 将一个数值序列的缺失值替换为中位数。
- 5. 将一个数值序列的值裁剪（clip）到第10和第90百分位数之间。
- 6. 使用一个分类列，将任何不在前5个最频繁值中的值替换为'Other'。
- 7. 使用一个分类列，将任何不在前10个最频繁值中的值替换为'Other'。
- 8. 编写一个函数，接受一个分类序列和一个数字(n)，并返回一个替换后的序列，该序列将任何不在前n个最频繁值中的值替换为'Other'。
- 9. 使用一个数值列，将其分箱为10个等宽的组。
- 10. 使用一个数值列，将其分箱为10个等频的组（每个箱包含相同数量的观测值）。

# 第10章

# 索引操作

在pandas的世界里，“索引”是一个含义丰富的术语。序列（Series）和数据框（DataFrame）都有一个索引（每行左侧的标签）。此外，这两种类型都支持Python的索引运算符（`[]`）。但这还不是全部！它们都有属性（`.loc`和`.iloc`），你可以对它们进行索引（使用Python的索引运算符）。本节将涉及两个方面：更改索引，以及使用索引运算符访问序列的部分内容。

### 10.1 准备数据与重命名索引

为了便于解释各种操作，我将使用汽车行驶里程数据序列（包含城市每加仑英里数），并将每辆汽车的品牌（make）作为索引插入。这是因为许多操作是基于索引位置进行的，而另一些则是基于索引标签进行的。如果两者都是整数值，可能会有些令人困惑，但如果索引是字符串标签，则会清晰得多。

我们将使用`.rename`方法来更改索引标签。我们可以传入一个字典，将先前的索引标签映射到新标签：

```
>>> city2 = city_mpg.rename(make.to_dict())
>>> city2
Alfa Romeo    19
Ferrari        9
Dodge         23
Dodge         10
Subaru        17
...            
Subaru        19
Subaru        20
Subaru        18
Subaru        18
Subaru        16
Name: city08, Length: 41144, dtype: int64
```

要查看索引，你可以访问`.index`属性：

```
>>> city2.index
Index(['Alfa Romeo', 'Ferrari', 'Dodge', 'Dodge', 'Subaru', 'Subaru',
       'Toyota', 'Toyota', 'Toyota',
       ...
       'Saab', 'Saturn', 'Saturn', 'Saturn', 'Saturn', 'Subaru', 'Subaru',
       'Subaru', 'Subaru', 'Subaru'],
      dtype='object', length=41144)
```

### 序列的 `.rename` 方法

```
s

0   Dave
1   Suzy
2   Adam
3   Liv

s.rename(index={0: 'first'})

first   Dave
1       Suzy
2       Adam
3       Liv
```

```
def to_str(val):
    return f"idx-{val}"
s.rename(to_str)

idx-0   Dave
idx-1   Suzy
idx-2   Adam
idx-3   Liv
```

```
s2 = pd.Series(['a', 'b', 'c', 'd'])
s.rename(index=s2)

a   Dave
b   Suzy
c   Adam
d   Liv
```

```
s.rename(index="first")

0   Dave
1   Suzy
2   Adam
3   Liv
```

**只更改了 `.name` 属性！**

图10.1：`.rename`方法将返回一个新序列，该序列包含原始值但具有新的索引标签。如果你传入一个标量值，它将在返回的新序列上更改序列的`.name`属性，而索引保持不变。

`.rename`方法还接受一个序列、一个标量、一个接受旧标签并返回新标签的函数，或者一个序列。当我们传入一个序列并且索引值相同时，传入序列中的值将被用作索引：

```
>>> city2 = city_mpg.rename(make)
>>> city2
Alfa Romeo   19
Ferrari       9
Dodge        23
Dodge        10
Subaru       17
..
Subaru       19
Subaru       20
Subaru       18
Subaru       18
Subaru       16
Name: city08, Length: 41144, dtype: int64
```

但要小心！如果你向`.rename`传入一个标量值（一个字符串），索引将保持不变，但序列的`.name`属性将会更新。

### 10.2 重置索引

```
>>> city2.rename('citympg')
Alfa Romeo    19
Ferrari        9
Dodge         23
Dodge         10
Subaru        17
..              
Subaru        19
Subaru        20
Subaru        18
Subaru        18
Subaru        16
Name: citympg, Length: 41144, dtype: int64
```

### 10.2 重置索引

有时你需要一个唯一的索引来执行某些操作。如果你想将索引设置为单调递增（即从零开始的唯一整数），可以使用`.reset_index`方法。默认情况下，此方法将返回一个数据框，并将当前索引移至一个新列：

```
>>> city2.reset_index()
            index  city08
0      Alfa Romeo      19
1          Ferrari       9
2            Dodge      23
3            Dodge      10
4           Subaru      17
...            ...     ...
41139       Subaru      19
41140       Subaru      20
41141       Subaru      18
41142       Subaru      18
41143       Subaru      16

[41144 rows x 2 columns]
```

要丢弃当前索引并返回一个序列，请使用`drop=True`参数：

```
>>> city2.reset_index(drop=True)
0        19
1         9
2        23
3        10
4        17
..        
41139    19
41140    20
41141    18
41142    18
41143    16
Name: city08, Length: 41144, dtype: int64
```

请注意，你可以分别使用`.sort_values`和`.sort_index`对值和索引进行排序。因为它们保持相同的索引，只是重新排列了顺序，所以它们不会影响基于索引对齐的操作。

### 序列的 `.reset_index` 方法

### 10.3 `.loc` 属性

现在让我们将重点转移到使用索引运算符提取数据。你可以直接对序列对象进行索引，但我建议不要这样做。我更倾向于稍微明确一些。我会使用`.loc`或`.iloc`属性进行索引。

`.loc`属性处理索引*标签*。它允许你提取序列的部分数据。你可以将以下内容传入`.loc`的索引操作中：

- 一个索引标签的标量值。
- 一个索引标签的列表。
- 一个标签切片（闭区间，因此包含停止值）。
- 一个索引。
- 一个布尔数组（与序列具有相同的索引标签，但包含True或False值）。
- 一个接受序列并返回上述任一类型的函数。

如果你传入一个带有索引标签的标量值，需要小心。如果索引中有重复标签，它将返回一个序列；但如果该标签只有一个值，它将返回一个标量。在下面的例子中，'Subaru'有多个索引条目，而'Fisker'只有一个。注意它们返回的类型。一个返回序列，另一个返回标量：



## 10. 索引操作

### Series 的 .loc 属性

![](img/45632ceba5f37f31e6cc5c395788bbc9_78_0.png)

图 10.3：通过 .loc 属性进行索引时，如果索引标签重复，则会返回一个 Series。

```
>>> city2.loc['Subaru']
Subaru 17
Subaru 21
Subaru 22
Subaru 19
Subaru 20
..
Subaru 19
Subaru 20
Subaru 18
Subaru 18
Subaru 16
Name: city08, Length: 885, dtype: int64

>>> city2.loc['Fisker']
20
```

如果想确保返回一个 Series，请传入一个列表，而不是单个标量值。这个列表可以包含单个值，也可以包含多个值：

```
>>> city2.loc[['Fisker']]
Fisker 20
Name: city08, dtype: int64

>>> city2.loc[['Ferrari', 'Lamborghini']]
Ferrari 9
Ferrari 12
Ferrari 11
Ferrari 10
Ferrari 11
..
Lamborghini 6
Lamborghini 8
Lamborghini 8
Lamborghini 8
Lamborghini 8
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_79_0.png)

图 10.4：使用索引名称列表通过 .loc 属性进行索引，将返回一个 Series。

```
Name: city08, Length: 357, dtype: int64
```

如果你习惯了 Python 的常规列表切片，接下来的这个选项可能看起来有点奇怪。我们切片序列时使用的是整数索引位置，但使用 .loc，我们可以使用带有字符串值的切片。需要注意的是，如果索引标签有重复，那么在使用这些标签切片之前，pandas 会首先对索引进行排序。否则，你会看到一个 KeyError：

```
>>> city2.loc['Ferrari':'Lamborghini']
Traceback (most recent call last):
  ...
KeyError: "Cannot get left slice bound for non-unique label: 'Ferrari'"

>>> city2.sort_index().loc['Ferrari':'Lamborghini']
Ferrari         10
Ferrari         13
Ferrari         13
Ferrari          9
Ferrari         10
...
Lamborghini     12
Lamborghini      9
Lamborghini      8
Lamborghini     13
Lamborghini      8
Name: city08, Length: 11210, dtype: int64
```

请注意，使用 .loc 进行切片时，遵循闭区间。闭区间包含起始索引和结束索引。这种行为与 Python 在字符串和列表切片行为中的半开区间不同（半开区间包含起始索引，一直到但不包括结束索引）。我们将在后面看到，.iloc 属性也支持半开区间的切片。

标签切片还有一个技巧。如果你有一个已排序的索引，你可以使用并非实际标签的字符串进行切片。例如，如果我想获取 city2 中所有以 F 开头的标签，一直到那些也以 G、H、I 开头的索引标签，并且精确地包含 'J'，但不包括其他碰巧以 *J* 开头的任何内容，我可以这样做。请注意，起始或结束值没有字面上的标签，因此这些值不包含在内：

![](img/45632ceba5f37f31e6cc5c395788bbc9_80_0.png)

图 10.5：使用切片通过 .loc 属性进行索引将返回一个 Series。请注意，使用标签切片是*闭合的*，并且包含结束值。

```
>>> city2.sort_index().loc["F":"J"]
Federal Coach    15
Federal Coach    13
Federal Coach    13
Federal Coach    14
Federal Coach    13
..
Isuzu            15
Isuzu            15
Isuzu            15
Isuzu            27
Isuzu            18
Name: city08, Length: 9040, dtype: int64
```

你也可以将 pandas Index 传递给 .loc。当你有具有相同索引的并行 pandas 对象时，这很有用。如果你已经过滤了其中一个，你可以通过将其索引传递给 .loc 来使另一个对象与其对齐。然而，你需要注意重复的索引标签。

一个例子会让这一点更清楚。我们的 city2 Series 有许多重复的索引标签。如果我们使用一个只包含 'Dodge' 的简单 Index 对 .loc 进行索引，我们会得到该标签的所有值。如果我们想将一个 Series 与新索引对齐，使用索引会很有用：

![](img/45632ceba5f37f31e6cc5c395788bbc9_81_0.png)

图 10.6：.loc 属性可以在索引操作中接受一个 Index（没有双关意）。注意重复的索引标签，因为这可能导致组合爆炸。

```
>>> idx = pd.Index(['Dodge'])
>>> city2.loc[idx]
Dodge    23
Dodge    10
Dodge    12
Dodge    11
Dodge    11
..
Dodge    18
Dodge    17
Dodge    14
Dodge    14
Dodge    11
Name: city08, Length: 2583, dtype: int64
```

然而，如果我们在 Index 中重复 'Dodge'，之前的操作将产生两倍数量的值，即组合爆炸：

```
>>> idx = pd.Index(['Dodge', 'Dodge'])
>>> city2.loc[idx]
Dodge    23
Dodge    10
Dodge    12
Dodge    11
Dodge    11
..
Dodge    18
Dodge    17
Dodge    14
Dodge    14
Dodge    11
Name: city08, Length: 5166, dtype: int64
```

你也可以将布尔数组传递给 .loc。请记住，布尔数组是一个 Series，它与你要操作的 Series（或 DataFrame）具有相同的索引标签，并且具有布尔值。如果你使用布尔数组通过 .loc 执行索引操作，它将只返回布尔数组为 True 的值。

在下面的示例中，我们将筛选出城市油耗大于 50 的值。首先，我将创建一个布尔数组并将其存储在一个名为 mask 的变量中：

```
>>> mask = city2 > 50
>>> mask
Alfa Romeo    False
Ferrari       False
Dodge         False
Dodge         False
Subaru        False
...
Subaru        False
Subaru        False
Subaru        False
Subaru        False
Subaru        False
Name: city08, Length: 41144, dtype: bool
```

然后我将在通过 .loc 执行的索引操作中使用该布尔数组：

```
>>> city2.loc[mask]
Nissan    81
Toyota    81
Toyota    81
Ford      74
Nissan    84
...
Tesla     140
Tesla     115
Tesla     104
Tesla      98
Toyota    55
Name: city08, Length: 236, dtype: int64
```

你可以看到只有 236 个条目的油耗大于 50。

> **注意**
> .loc 属性能够通过指定索引名称以及使用布尔数组来提取值。通过使用布尔数组，你可以从 Series 中提取几乎任何数据。当你将其与 DataFrame 一起使用并能够基于不同列组合逻辑时，这变得更加功能强大。

最后，你可以将函数与 .loc 属性一起使用。这在链接操作时会很方便。在多次操作之后，你正在操作的中间对象可能具有与原始对象完全不同的索引。通过使用函数，你将能够访问中间 Series 并能够基于它创建行过滤器。对于 Series 对象来说，这似乎有些小题大做，但在 DataFrame 中非常方便。

这里有一个例子。我有一个包含去年旧价格信息的 Series。我知道那段时间成本增加了 10%。如果我想找到通货膨胀后所有高于 3 美元的新价格，我们可以将这些操作链接在一起：

| Item | Cost |
|---|---|
| Gum | 1.00 |
| Cookie | 2.25 |
| Melon | 3.99 |
| Roll | 0.99 |
| Carrots | 2.79 |

```
def gt3(ser):
    return ser > 3

inflation = 1.10
```

```
(cost
  .mul(inflation)
  .loc[gt3]
)
```

| Item | New Cost |
|---|---|
| Melon | 4.39 |
| Carrots | 3.07 |

基于中间值过滤

```
(cost
  .mul(inflation)
  .loc[cost > 3]
)
```

| Item | New Cost |
|---|---|
| Melon | 4.39 |

基于原始值过滤

图 10.7：.loc 属性可以接受一个函数。该函数接受当前调用它的 Series，并应返回一个标量、列表、切片或索引。

```
>>> cost = pd.Series([1.00, 2.25, 3.99, .99, 2.79],
...     index=['Gum', 'Cookie', 'Melon', 'Roll', 'Carrots'])
>>> inflation = 1.10
>>> (cost
...     .mul(inflation)
...     .loc[lambda s_: s_ > 3]
... )
Melon     4.389
Carrots   3.069
dtype: float64
```

如果我在考虑通货膨胀之前计算布尔数组（即使用旧的 Series 而不是链式中间值），我会得到错误的答案：

```
>>> cost = pd.Series([1.00, 2.25, 3.99, .99, 2.79],
...     index=['Gum', 'Cookie', 'Melon', 'Roll', 'Carrots'])
>>> inflation = 1.10
>>> mask = cost > 3
>>> (cost
...     .mul(inflation)
...     .loc[mask]
... )
Melon     4.389
dtype: float64
```

> **注意**
> 上面的正确示例使用了一个 lambda 函数。这是 Python 提供的一种语法，用于在一行代码中创建一个函数。我们也可以定义一个常规的 Python 函数。以下两种方式是等效的：



# 10. 索引操作

# Series的.iloc属性

| | |
|---|---|
| Paul | 145 |
| John | 142 |
| George | 38 |
| Ringo | 13 |
| George | 2 |

图 10.8：通过.iloc属性索引将按series中的位置返回一个标量。

```
>>> def gt3(s):
...     return s > 3

>>> gt3 = lambda s: s > 3
```

创建lambda函数的基本规则是使用lambda语句，后跟参数（本例中为`s`）。参数后跟冒号和你想要返回的内容。注意，lambda函数中有一个隐式的return语句。此外，它只能包含一个*表达式*，而不能是一个*语句*。因此，它被限制为单行代码。

### 10.4 .iloc属性

Series也支持通过.iloc属性进行索引。此属性类似于.loc，但有一些不同之处。当我们使用此属性进行切片时，我们是按索引位置提取项目。.iloc属性支持以下方式的索引：

-   一个标量索引位置（一个整数）
-   一个索引位置的列表
-   一个位置切片（半开区间，因此不包括停止值）。
-   一个布尔值的NumPy数组（或Python列表）。
-   一个接受Series并返回上述选项之一的函数。

在下面的示例中，我们将通过使用标量对.iloc进行切片来提取第一个值和最后一个值。请注意，由于索引位置是唯一的，当我们在某个位置使用.iloc索引时，我们将始终得到一个标量值：

```
>>> city2.iloc[0]
19
```

我们也可以使用负索引来提取最后一个值：

```
>>> city2.iloc[-1]
16
```

如果我们想返回一个Series对象，可以用一个位置列表来索引它。这个列表可以包含单个索引，也可以包含多个索引值。以下代码将返回一个包含第一个、第二个和最后一个值的Series：

```
>>> city2.iloc[[0,1,-1]]
Alfa Romeo    19
Ferrari        9
Subaru        16
Name: city08, dtype: int64
```

我们也可以对.iloc使用切片。在这种情况下，切片的行为与Python列表中的切片相同，遵循半开区间。也就是说，它们包括第一个索引，一直进行到但不包括最后一个索引。如果我们想返回前五个项目，可以使用.head方法或以下代码，该代码从位置0开始，包括1、2、3和4，但不包括5：

```
>>> city2.iloc[0:5]
Alfa Romeo    19
Ferrari        9
Dodge         23
Dodge         10
Subaru        17
Name: city08, dtype: int64
```

要返回最后八个值，可以使用以下代码。在Python中，负索引位置从末尾开始计数。位置-1是最后一个索引，-2是倒数第二个，依此类推。如果我们不指定结束索引，切片将一直进行到末尾：

```
>>> city2.iloc[-8:]
Saturn    21
Saturn    24
Saturn    21
Subaru    19
Subaru    20
```

74

# Series的.iloc属性

```
s
s.iloc[0:3]
s.loc[-2:]
```

| | |
|---|---|
| **Paul** | 145 |
| **John** | 142 |
| **George** | 38 |
| **Ringo** | 13 |
| **George** | 2 |

![](img/45632ceba5f37f31e6cc5c395788bbc9_86_0.png)

![](img/45632ceba5f37f31e6cc5c395788bbc9_86_1.png)

| | |
|---|---|
| **Paul** | 145 |
| **John** | 142 |
| **George** | 38 |

![](img/45632ceba5f37f31e6cc5c395788bbc9_86_2.png)

![](img/45632ceba5f37f31e6cc5c395788bbc9_86_3.png)

| | |
|---|---|
| **John** | 142 |
| **Ringo** | 13 |

图 10.10：使用切片对.iloc属性进行索引使用的是位置的半开区间。

```
Subaru   18
Subaru   18
Subaru   16
Name: city08, dtype: int64
```

你也可以使用一个布尔值的NumPy数组（或Python列表），但如果我们使用所谓的布尔数组（一个包含布尔值的pandas Series），这将会失败：

```
>>> mask = city2 > 50
>>> city2.iloc[mask]
Traceback (most recent call last):
  ...
ValueError: iLocation based boolean indexing cannot use an indexable as a mask
```

我们可以将掩码转换为NumPy数组或Python列表，这样.iloc选择就能工作了：

```
>>> city2.iloc[mask.to_numpy()]
Nissan     81
Toyota     81
Toyota     81
Ford       74
Nissan     84
       ...
Tesla     140
Tesla     115
Tesla     104
Tesla      98
Toyota     55
Name: city08, Length: 236, dtype: int64
```

```
>>> city2.iloc[list(mask)]
Nissan     81
Toyota     81
Toyota     81
Ford       74
Nissan     84
       ...
```

```
Tesla      140
Tesla      115
Tesla      104
Tesla       98
Toyota      55
Name: city08, Length: 236, dtype: int64
```

最后，你可以向`.iloc`传递一个函数，该函数接受调用它的Series。这个函数可以返回上述`.iloc`的任何选项。我还没有发现传递函数的真实用例。因为我会用这种功能来提取链式方法调用的结果中的值，所以更倾向于使用`.loc`，因为它接受布尔数组。

### 10.5 头部和尾部

`.head`和`.tail`方法分别对于提取Series开头或末尾的值非常有用。这些方法用于快速检查数据块。以下代码检查开头和末尾的三个值：

```
>>> city2.head(3)
Alfa Romeo    19
Ferrari        9
Dodge         23
Name: city08, dtype: int64
```

```
>>> city2.tail(3)
Subaru    18
Subaru    18
Subaru    16
Name: city08, dtype: int64
```

### 10.6 抽样

虽然前两种方法允许我们检查数据，但对数据进行抽样可能是更好的选择。通常数据的前几个条目可能是不完整的、测试数据或不代表所有值。抽样可能是一个更好的选择。下面的代码随机提取六个值：

```
>>> city2.sample(6, random_state=42)
Volvo          16
Mitsubishi     19
Buick          27
Jeep           15
Land Rover     13
Saab           17
Name: city08, dtype: int64
```

### 10.7 过滤索引值

`.filter`方法将通过精确匹配、子字符串或正则表达式过滤索引标签。这些功能分别由互斥的`items`、`like`和`regex`参数控制。
请注意，使用`items`进行精确匹配在遇到重复索引标签时会失败：

### 10.8 重新索引

```
>>> city2.filter(items=['Ford', 'Subaru'])
Traceback (most recent call last):
  ...
ValueError: cannot reindex from a duplicate axis
```

使用`like`我们可以进行子字符串匹配：

```
>>> city2.filter(like='rd')
Ford    18
Ford    16
Ford    17
Ford    17
Ford    15
  ..
Ford    26
Ford    19
Ford    21
Ford    18
Ford    19
Name: city08, Length: 3371, dtype: int64
```

我们也可以指定一个正则表达式来匹配索引值：

```
>>> city2.filter(regex='(Ford)|(Subaru)')
Subaru   17
Subaru   21
Subaru   22
Ford     18
Ford     16
  ..
Subaru   19
Subaru   20
Subaru   18
Subaru   18
Subaru   16
Name: city08, Length: 4256, dtype: int64
```

### 10.8 重新索引

`.reindex`方法允许你通过索引标签提取值。它将使Series符合所提供的索引标签的顺序，或者返回一个具有该顺序的新Series。与.loc和.filter不同，你可以传入不在索引中的标签，它不会抛出错误。相反，它会插入缺失值。然而，.reindex方法不喜欢Series中存在重复的索引标签，如果你有重复的标签，它会抛出错误：

```
>>> city2.reindex(['Missing', 'Ford'])
Traceback (most recent call last):
  ...
ValueError: cannot reindex from a duplicate axis
```

请注意，即使Series中存在重复索引标签时这会失败，你可以在调用中多次传入同一个索引标签，它将重复该索引（city具有唯一的数字索引）：

```
>>> city_mpg.reindex([0, 0, 10, 20, 2_000_000])
0         19.0
0         19.0
10        23.0
```

77



## 10. 索引操作

### Series 的 .reindex 方法

```python
s.reindex(['Paul', 'John', 'Eric'])
```

![img](img/45632ceba5f37f31e6cc5c395788bbc9_89_0.png)

ValueError 异常！由于存在重复标签

```python
s.iloc[:-1].reindex(['Paul', 'John', 'Eric'])
```

返回一个 Series！

![img](img/45632ceba5f37f31e6cc5c395788bbc9_89_1.png)

图 10.11：.reindex 方法会将索引*调整*为一个新的索引。

```
20      14.0
2000000 NaN
Name: city08, dtype: float64
```

如果你的 Series 有部分索引标签相同，并且你希望其中一个具有另一个的索引，那么这个方法就是救星：

```python
>>> s1 = pd.Series([10,20,30], index=['a', 'b', 'c'])
>>> s2 = pd.Series([15,25,35], index=['b', 'c', 'd'])
```

```python
>>> s2
b    15
c    25
d    35
dtype: int64
```

```python
>>> s2.reindex(s1.index)
a    NaN
b    15.0
c    25.0
dtype: float64
```

| 方法 | 描述 |
|---|---|
| s.rename(index=None, *, level=None, errors='ignore') | 返回一个 Series，如果 index 是标量，则更新 .name 属性。如果 index 是函数、Series 或字典，则返回一个索引经过映射更新的 Series（函数作用于索引名称，Series 和字典将索引名称映射到一个新值）。 |
| s.index | 返回 Series 的索引。 |
| s.reset_index(level=None, drop=False, name=None, inplace=False) | 返回一个带有新的整数索引的 DataFrame（当 drop=True 时返回 Series）。 |

### 10.9. 小结

| 方法 | 描述 |
|---|---|
| s.sort_index(axis=0, level=None, ascending=True, inplace=False, kind='quicksort', na_position='last', sort_remaining=True, ignore_index=False, key=None) | 返回一个索引已排序的 Series。kind 选项可以是 'quicksort'、'mergesort'（稳定）或 'heapsort'。na_position 表示 NaN 的位置，可以是 'first' 或 'last'。 |
| s.loc[idx] | 按名称切片 Series。idx 可以是标量（提取该名称处的值）、名称列表、包含结束位置的名称切片、布尔数组、索引或函数（接受 Series 并返回前述项之一）。 |
| s.iloc[idx] | 按索引位置切片 Series。idx 可以是标量（提取该索引位置的值）、索引列表、包含索引位置的切片（半开区间，包括起始但不包括结束索引）、布尔列表或函数（接受 Series 并返回前述项之一）。 |
| s.head(n=5) | 返回包含前 n 个值的 Series。 |
| s.tail(n=5) | 返回包含后 n 个值的 Series。 |
| s.sample(n=None, frac=None, replace=False, weights=None, random_state=None, axis=None) | 返回包含 n 个随机条目的 Series。也可以使用 frac 指定比例（如果 frac > 1，请指定 replace=True）。 |
| s.filter(items=None, like=None, regex=None, axis=None) | 返回一个 Series，其索引值来自 items 列表、匹配 like 子字符串或匹配 regex（正则表达式）搜索的结果。 |
| s.reindex(index=None, method=None, copy=True, level=None, limit=None, tolerance=None) | 返回一个索引已调整的 Series。 |

表 10.1：索引操作、方法和属性

## 10.9 小结

索引是 pandas 的基础结构。Series 和 DataFrame 都有索引。为了充分利用 pandas，理解如何操作索引非常重要。我们通常有两个 pandas 对象，如果想对它们执行操作，可能需要它们具有相似的索引值。例如，当我们将一个 Series 加到另一个 Series 时，pandas 会对齐索引值，并为每个索引条目添加相应的值。

我们还看到，可以通过 .loc 和 .iloc 进行索引，分别按名称和位置提取值。在处理 pandas DataFrame 和 Series 时，你会经常用到这两个属性。

### 10.10 练习

使用你选择的数据集：

- 1. 查看索引。
- 2. 对索引排序。
- 3. 将索引设置为从 0 开始的单调递增整数。
- 1. 将索引设置为从 0 开始的单调递增整数，然后将这些整数转换为字符串版本。将其保存为 s2。
- 2. 使用 s2，提取前 5 个条目。
- 3. 使用 s2，提取后 5 个条目。
- 4. 使用 s2，从索引位置 10 开始提取一百个条目。
- 5. 使用 s2，创建一个包含索引条目 '20'、'10' 和 '2' 的 Series。

## 第 11 章：字符串操作

在本章中，我们将探讨包含字符串数据的 Series。字符串数据通常用于存储自由格式文本、半结构化文本、分类数据以及本应为其他类型（通常是数值或日期时间）的数据。我们将了解文本数据的常见操作。

### 11.1 字符串和对象

在 pandas 1.0 之前，如果在 Series 中存储字符串，底层类型是 object。这很遗憾，因为 object 类型也可用于其他包含 Python 类型的 Series（如列表、字典或自定义类）。此外，object 类型用于混合类型。如果你的 Series 中同时包含数字和字符串，其类型也是 object。

Pandas 1.0 引入了新的 'string' 类型。除了比 object 更明确外，它还支持非 NaN 的缺失值。

`make` 列默认具有 object 类型：

```python
>>> make
0        Alfa Romeo
1              Ferrari
2                Dodge
3                Dodge
4               Subaru
...
41139            Subaru
41140            Subaru
41141            Subaru
41142            Subaru
41143            Subaru
Name: make, Length: 41144, dtype: object
```

你可以使用 .astype 方法将其转换为 string 类型：

```python
>>> make.astype('string')
0        Alfa Romeo
1              Ferrari
2                Dodge
3                Dodge
4               Subaru
...
41139            Subaru
41140            Subaru
41141            Subaru
41142            Subaru
41143            Subaru
Name: make, Length: 41144, dtype: string
```

'string' 类型与存储在 object（和 category）类型 Series 中的字符串的主要区别在于，当你使用 'string' Series 时，字符串方法返回可空类型。如果字符串方法的结果是缺失值，pandas 将使用具有原生 pandas 可空类型的新类型。否则，行为类似。

### 11.2 分类字符串

如果你有低基数字符串列，可以考虑为它们使用分类类型。你将能访问许多相同的字符串操作方法（尽管在这种情况下有些不可用）。主要优势在于节省内存和提高性能，因为操作只需要对各个类别进行，而不需要对 Series 中的每个值进行：

```python
>>> make.astype('category')
0         Alfa Romeo
1             Ferrari
2              Dodge
3              Dodge
4              Subaru
...
41139         Subaru
41140         Subaru
41141         Subaru
41142         Subaru
41143         Subaru
Name: make, Length: 41144, dtype: category
Categories (136, object): ['AM General', 'ASC Incorporated', 'Acura', 'Alfa Romeo', ..., 'Volvo', 'Wallace Environmental', 'Yugo', 'smart']
```

我们将在后面深入探讨分类。

### 11.3 .str 访问器

object、'string' 和 'category' 类型有一个 .str 访问器，它提供字符串操作方法。这些方法大多模仿 Python 字符串方法。如果你精通 Python 字符串方法，许多 pandas 变体应该会得心应手。这是 Python 字符串方法 .lower：

```python
>>> 'Ford'.lower()
'ford'
```

这是作用于 Series 的 pandas 方法 .lower：

```python
>>> make.str.lower()
0         alfa romeo
1             ferrari
2              dodge
3              dodge
4              subaru
...
41139         subaru
41140         subaru
41141         subaru
41142         subaru
```

### Series 的字符串方法

![img](img/45632ceba5f37f31e6cc5c395788bbc9_94_0.png)

![img](img/45632ceba5f37f31e6cc5c395788bbc9_94_1.png)

![img](img/45632ceba5f37f31e6cc5c395788bbc9_94_2.png)

![img](img/45632ceba5f37f31e6cc5c395788bbc9_94_3.png)

图 11.1：.str 访问器将允许你操作 Series 中的字符串，就像操作 Python 字符串一样。



## 11. 字符串操作

这里是另一个使用 Python `.find` 方法的示例：

```
>>> 'Alfa Romeo'.find('A')
0
```

以下是 pandas 版本：

```
>>> make.str.find('A')
0        0
1       -1
2       -1
3       -1
4       -1
  ..
41139   -1
41140   -1
41141   -1
41142   -1
41143   -1
Name: make, Length: 41144, dtype: int64
```

许多方法在字符串和 pandas Series 中是通用的。它们将在本章后面的一个表格中列出。

### 11.4 搜索

有一些方法利用正则表达式来执行搜索、替换和分割。本书不会深入探讨正则表达式，因为有些书籍专门研究这一主题。
要找到所有非字母字符（忽略空格），你可以使用以下代码：

```
>>> make.str.extract(r'([^a-z A-Z])')
           0
0        NaN
1        NaN
2        NaN
3        NaN
4        NaN
  ...      ...
41139    NaN
41140    NaN
41141    NaN
41142    NaN
41143    NaN

[41144 rows x 1 columns]
```

这返回一个主要包含缺失值的 DataFrame，经检查用处不大。如果我们将其合并为一个 Series（使用参数 `expand=False`），就可以链接 `.value_counts` 方法来查看非缺失值的计数：

```
>>> (make
... .str.extract(r'([^a-z A-Z])', expand=False)
... .value_counts()
... )
-    1727
.     46
,      9
Name: make, dtype: int64
```

> **提示**

我喜欢使用与上述类似的技术来搜索从 CSV 文件中读取的非数字字符。如果 CSV 文件中的某列包含非数字字符，可以使用以下代码来查找它们：

```
(col
    .str.extract(r'([^0-9.])', expand=False)
    .value_counts()
)
```

在诊断出问题数据后，你可以替换它们或将其删除，并将该列转换为适当的数字类型。

### 11.5 分割

处理调查数据时，你可能会遇到分箱的数值。该调查可能有一个包含不同范围的下拉菜单。它可能问：你的年龄是多少？并提供 20-29、30-39、40-49 等选项。这些调查结果以字符串形式返回，因为 pandas 无法处理连字符。因此，我们无法对年龄执行数学运算，例如计算最小值或平均值。

以下是一个使用 `.split` 方法提取连字符前的值并将其转换为数字的示例：

```
>>> age = pd.Series(['0-10', '11-15', '11-15', '61-65', '46-50'])
>>> age
0     0-10
1    11-15
2    11-15
3    61-65
4    46-50
dtype: object
```

如果我们直接在 Series 上调用 `.split`，会得到一个包含列表的 Series：

```
>>> age.str.split('-')
0     [0, 10]
1    [11, 15]
2    [11, 15]
3    [61, 65]
4    [46, 50]
dtype: object
```

拥有一个包含 Python 列表的 Series 使得操作数据变得困难。为了解决这个问题，我们可以提供 `expand=True` 参数来检索一个 DataFrame。如果我只想使用第一列作为年龄值，可以链接一个 `.iloc` 操作来提取第一列，然后使用 `.astype` 方法将字符串转换为整数：

```
>>> (age
...     .str.split('-', expand=True)
...     .iloc[:,0]
...     .astype(int)
... )
0     0
1    11
2    11
3    61
4    46
Name: 0, dtype: int64
```

这将使我们的年龄偏向较小的一侧。如果你想只使用分箱值的尾数，可以使用 `.slice` 方法或直接在 `.str` 上执行切片操作：

```
>>> (age
...     .str.slice(-2)
...     .astype(int)
... )
0    10
1    15
2    15
3    65
4    50
dtype: int64
```

```
>>> (age
...     .str[-2:]
...     .astype(int)
... )
0    10
1    15
2    15
3    65
4    50
dtype: int64
```

我们可以使用以下代码计算分箱范围的平均值：

```
>>> (age
...     .str.split('-', expand=True)
...     .astype(int)
...     .mean(axis='columns')
... )
0     5.0
1    13.0
2    13.0
3    63.0
4    48.0
dtype: float64
```

我们还没有真正深入探讨 DataFrame，但简而言之，上面的代码会将列转换为数字，然后对每一行应用 `.mean` 方法（跨行操作通过 `axis='columns'` 参数实现）。当我们讨论 DataFrame 轴时，这将变得更加清楚。

最后，如果你想获得范围之间的随机数，可以这样做：

```
>>> import random
>>> def between(row):
...     return random.randint(*row.values)

>>> (age
...     .str.split('-', expand=True)
...     .astype(int)
...     .apply(between, axis='columns')
... )
0        7
1       15
2       15
3       63
4       49
dtype: int64
```

### 11.6 使用 Cython 优化 .apply

前面的例子使用了 `.apply`，到现在，你应该知道我通常反对使用该方法，因为它很慢。让我们暂时离开字符串，看看如何使用 Cython 来提高速度。

Cython 是 Python 的超集，可以编译为本地代码。要在 Jupyter 中启用它，你需要运行以下单元格魔法：

```
%load_ext Cython
```

然后你可以使用 Cython 定义函数。我将首先“cythonize” `between` 函数：

```
%%cython
import random
def between_cy(row):
    return random.randint(*row.values)
```

当我对其基准测试时，它并不比当前代码快。如果你在 Cython 代码中添加类型，可以获得速度提升。我在这里尝试一下：

```
%%cython
import random
cpdef int between_cy3(int x, int y):
    return random.randint(x, y)
```

因为我调用 `.apply` 是跨列轴进行的，所以 `between` 函数需要处理一行（转换为 Series）的数据。我将使用 lambda 来拆分 Series，然后调用 `between_cy3`：

```
(age
 .str.split('-', expand=True)
 .astype(int)
 .apply(lambda row: between_cy3(row[0], row[1]), axis=1)
)
```

我仍然没有获得很大的提升。使用 `prun` 我看到我花了相当多的时间在索引操作上（`row[0]` 和 `row[1]`）：

```
%prun -l 10 (age.str.split('-', expand=True).astype(int)
    .apply(lambda row: between_cy3(row[0], row[1]), axis=1))

31786620 function calls (31786601 primitive calls) in 12.334 seconds

Ordered by: internal time
List reduced from 308 to 10 due to restriction <10>

ncalls  tottime  percall  cumtime  percall filename:lineno(function)
10000000    1.533    0.000    5.190    0.000 series.py:928(__getitem__)
10000000    0.708    0.000    2.908    0.000 series.py:1034(_get_value)
10000006    0.674    0.000    2.075    0.000 generic.py:5489(__setattr__)
 500001    0.607    0.000    3.311    0.000 apply.py:937(series_generator)
1000000    0.591    0.000    1.390    0.000 base.py:5175(_get_values_for_loc)
1000000    0.534    0.000    0.809    0.000 range.py:379(get_loc)
 500006    0.501    0.000    0.501    0.000 {method 'split' of 'str' objects}
 500000    0.494    0.000    0.557    0.000 managers.py:1712(set_values)
 500003    0.461    0.000    1.327    0.000 series.py:627(name)
 500000    0.439    0.000    6.832    0.000 <string>:1(<lambda>)
```

我将改变策略，直接传入两个 NumPy 数组并返回一个 NumPy 数组：

```
%%cython
cimport numpy as np
import numpy as np
import random
cpdef np.ndarray[int] apply_between_cy4(np.ndarray[int] x, np.ndarray[int] y):
    cdef np.ndarray[int] res = np.empty(len(x), dtype='int32')
    for i in range(len(x)):
        res[i] = random.randint(x[i], y[i])
    return res
```

我可以使用以下代码运行它，在一个包含 500,000 个值的数据集上，它的运行速度快了 8 倍：

```
(age
 .str.split('-', expand=True)
 .astype(int)
 .pipe(lambda df_: apply_between_cy4(df_.iloc[:, 0].to_numpy(dtype='int32'),
                                     df_.iloc[:, 1].to_numpy(dtype='int32')))
)
```

### 11.7 替换文本

Series 和 `.str` 属性都有 `.replace` 方法，并且这些方法有重叠的功能。如果我想替换单个字符，我通常使用 `.str.replace`，但如果许多值都有完整的替换项，我会使用 `.replace`。
如果我想将大写字母 "A" 替换为上面带圆圈的 Unicode 字母 Å，我可以使用以下代码：

```
>>> make.str.replace('A', 'Å')
0        Ålfa Romeo
1            Ferrari
2              Dodge
3              Dodge
4             Subaru
...
41139        Subaru
41140        Subaru
41141        Subaru
41142        Subaru
41143        Subaru
Name: make, Length: 41144, dtype: object
```

这将替换所有品牌中的 "A"，例如 Audi、Acura、Ashton Martin、Alfa Romeo 等。
然而，下面的版本，直接在 Series 上调用 `.replace`，不会替换任何内容，因为它试图替换整个字符串 'A'，而没有品牌名称是这个：



```markdown
# 11. 字符串操作

> 在 pandas 中，我们经常提到向量化操作。事实证明，pandas 在处理字符串方面并未做高度优化。字符串操作并未向量化。我通常不赞成使用 `.apply` 方法，因为除非使用 NumPy 函数，否则会失去向量化，操作会通过 Python 走慢速路径，而不是 CPU 上的 SIMD 指令。由于字符串操作本身就慢，在这种情况下，我倒是可以接受使用 `.apply`。

还有许多其他字符串操作。下表列出了字符串方法。

| 方法 | 描述 |
| --- | --- |
| `.str.capitalize()` | 将字符串首字母大写 |
| `.str.casefold()` | 将 Unicode/大小写不敏感字符串转为小写 |
| `.str.cat(others=None, sep='', na_rep=None, join='inner')` | 如果 others 为 None，则返回一个由 sep 分隔的值组成的字符串。否则，对齐索引（如果 others 是 Series）并连接值 |
| `.str.center(width, fillchar=' ')` | 将字符串居中对齐 |
| `.str.contains(pat, case=True, flags=0, na=np.nan, regex=True)` | 如果 pat 匹配值，则返回布尔数组 |
| `.str.count(pat, flags=0)` | 返回一个 Series，其中包含 pat 在每个值中出现的次数 |
| `.str.decode(encoding)` | 适用于字节字符串，将其解码为 Unicode 字符串 |
| `.str.encode(encoding)` | 将 Unicode 字符串编码为字节字符串 |
| `.str.endswith(pat, na=np.nan)` | 如果值以 pat 结尾，则返回布尔数组 |
| `.str.extract(pat, flags=0, expand=True)` | 返回一个 DataFrame，其中包含每个正则表达式捕获组的第一个匹配项（使用命名组作为列名）。如果 `expand=False`，则返回 Series |
| `.str.extractall(pat, flags=0)` | 返回一个 DataFrame，其中包含每个正则表达式捕获组的所有匹配项（使用命名组作为列名）。该 DataFrame 具有多层索引，其中内层索引名为 `match`，并包含匹配编号 |
| `.str.find(sub, start=None, end=None)` | 返回 sub 的最低索引。如果未找到则返回 -1 |
| `.str.findall(pat, flags=0)` | 返回一个 Series，其中包含每个值的匹配列表 |
| `.str.get(i)` | 返回一个 Series，其中包含系列中每个值（`val`）的 `val[i]` 结果 |
| `.str.get_dummies(sep='|')` | 返回一个 DataFrame，其中每个值位于自己的列中，并用 0/1 表示该索引标签是否缺少/出现了该值。如果字符串有多个值，可以用 sep 分隔 |
| `.str.index(sub, start=None, end=None)` | 返回 sub 的最低索引。如果未找到则引发 `ValueError` |
| `.str.isalnum()` | 如果字符是字母数字，则返回布尔数组 |
| `.str.isalpha()` | 如果字符是字母，则返回布尔数组 |
| `.str.isdecimal()` | 如果字符是十进制数字，则返回布尔数组 |
| `.str.isdigit()` | 如果字符是数字，则返回布尔数组 |
| `.str.islower()` | 如果字符是小写，则返回布尔数组 |
| `.str.isnumeric()` | 如果字符是数字字符，则返回布尔数组 |
| `.str.isspace()` | 如果字符是空白字符，则返回布尔数组 |
| `.str.istitle()` | 如果字符是标题大小写，则返回布尔数组 |
| `.str.isupper()` | 如果字符是大写，则返回布尔数组 |
| `.str.join(sep)` | 给定一个包含字符串列表的 Series，用 sep 连接每个元素 |
| `.str.len()` | 返回一个 Series，其中包含每个值的长度（适用于列表或集合） |
| `.str.ljust(width, fill=' ')` | 返回左对齐的 Series |
| `.str.lower()` | 返回小写 Series |
| `.str.lstrip(to_strip=None)` | 返回一个 Series，其中删除了左侧的 `to_strip`（默认为空白） |
| `.str.match(pat, case=True, flags=0, na=np.nan)` | 如果 pat 匹配值（从开头锚定），则返回布尔数组。使用 `.str.contains` 匹配字符串中的任意位置。（使用 `.str.extract` 提取字符串。） |
| `.str.normalize(form)` | 返回 Series 的 Unicode 正规形式。form 可以是 'NFC'、'NFKC'、'NFD' 或 'NFKD' |
| `.str.pad(width, side='left', fill=' ')` | 返回一个填充到长度 width 的 Series。side 可以是 'left'、'right' 或 'both' |
| `.str.partition(sep, expand=True)` | 返回一个包含三列的 DataFrame：第一个 sep 之前的部分、sep 本身以及之后的部分 |
| `.str.repeat(repeats)` | 返回一个 Series，其中的值重复 `repeats` 次。`repeats` 可以是标量或列表 |
| `.str.replace(pat, repl, n=-1, case=True, flags=0, regex=True)` | 返回一个 Series，其中 pat 被替换为 repl。`n` 是替换一个值的次数。`repl` 可以是字符串或接受匹配对象并返回字符串的可调用对象 |
| `.str.rfind(sub, start=None, end=None)` | 返回 sub 的最高索引。如果未找到则返回 -1 |
| `.str.rindex(sub, start=None, end=None)` | 返回 sub 的最高索引。如果未找到则引发 `ValueError` |
| `.str.rjust(width, fill=' ')` | 返回右对齐的 Series |
| `.str.rpartition(sep, expand=True)` | 返回一个包含三列的 DataFrame：最后一个 sep 之前的部分、sep 本身以及之后的部分 |
| `.str.rsplit(pat, n=-1, expand=False)` | 返回一个 Series（如果 `expand=False`），其中包含从右侧分割的值列表，分割次数限制为 `n` |
| `.str.rstrip(to_strip=None)` | 返回一个 Series，其中删除了右侧的 `to_strip`（默认为空白） |
| `.str.slice(start=None, stop=None, step=None)` | 返回一个 Series。等同于 `s[start:stop:step]` |
| `.str.slice_replace(start=None, stop=None, repl=None)` | 返回一个 Series，其中切片被 `repl` 的值替换 |
| `.str.split(pat, n=-1, expand=False)` | 返回一个 Series（如果 `expand=False`），其中包含按 sep 分割的值列表，分割次数限制为 `n` |
| `.str.startswith(pat, na=np.nan)` | 如果值以 pat 开头，则返回布尔数组 |
| `.str.strip(to_strip=None)` | 返回一个 Series，其中删除了左右两侧的 `to_strip`（默认为空白） |
| `.str.swapcase()` | 返回大小写互换的 Series |
| `.str.title()` | 返回标题大小写的 Series |
| `.str.translate(table)` | 返回使用字典 `table` 替换字符的 Series。`table` 将码位映射到新码位（是数字而不是字符串）。映射到 `None` 的键会被删除 |
| `.str.upper()` | 返回大写 Series |
| `.str.wrap(width)` | 返回一个限制为 `width` 的换行 Series |
| `.str.zfill(width)` | 返回一个限制为 `width` 并用 '0' 左填充的 Series |

*表 11.1：字符串方法*

你可以使用字典来指定完整替换。（这非常明确，但如果你有 20,000 个带连字符的数值，并且你想为所有 20,000 个数字去掉连字符，这可能会有问题。你将不得不创建一个包含所有条目的字典，这是项繁琐的工作。）：

```python
>>> make.replace({'Audi': 'Äudi', 'Acura': 'Äcura',
...     'Ashton Martin': 'Äshton Martin',
...     'Alfa Romeo': 'Älfa Romeo'})
0      Älfa Romeo
1         Ferrari
2          Dodge
3          Dodge
4         Subaru
          ...
41139     Subaru
41140     Subaru
41141     Subaru
41142     Subaru
41143     Subaru
Name: make, Length: 41144, dtype: object
```

或者，你可以指定使用正则表达式（通过 `regex=True` 参数）仅替换字符串的一部分：

```python
>>> make.replace('A', 'Å', regex=True)
0      Älfa Romeo
1         Ferrari
2          Dodge
3          Dodge
4         Subaru
          ...
41139     Subaru
41140     Subaru
41141     Subaru
41142     Subaru
41143     Subaru
Name: make, Length: 41144, dtype: object
```

我使用 `.str.replace` 来替换子字符串，使用 `.replace` 来替换完整字符串的映射。

### 11.7 替换文本

[CODE_EXAMPLE_START]
>>> make.replace('A', 'Å')
0      Alfa Romeo
1         Ferrari
2          Dodge
3          Dodge
4         Subaru
          ...
41139     Subaru
41140     Subaru
41141     Subaru
41142     Subaru
41143     Subaru
Name: make, Length: 41144, dtype: object
[CODE_EXAMPLE_END]

### 11.8 总结

对象类型、'string' 类型和 'category' 类型的 Series 都可用于存储字符串数据。它们都有 `.str` 访问器。如果你熟悉 Python 字符串，你会获得许多相同的功能。此外，还可以使用正则表达式进行操作。

### 11.9 练习

使用你选择的一个数据集：

1.  使用字符串列，将值转为小写。
2.  使用字符串列，切片出第一个字符。
3.  使用字符串列，切片出最后三个字符。
4.  使用字符串列，创建一个提取数值的 Series。
5.  使用字符串列，创建一个提取非 ASCII 值的 Series。
6.  使用字符串列，创建一个 DataFrame，其中包含该列每个字符的虚拟列。
```



## 第12章
## 日期与时间操作

Pandas 允许你创建包含日期和时间信息的 Series。在本章中，我们将探讨处理日期数据时常用的一些操作。

### 12.1 日期理论

我们来简要讨论一下日期。协调世界时（UTC）是0度经线的时间标准。它有一个极好的特性，即单调递增。我住在犹他州盐湖城，属于*美国/丹佛*时区，与UTC的时差为6或7小时，具体取决于一年中的时间。

简而言之，一个时区可能包含一个或多个偏移量（取决于是否实行夏令时或政治因素）。表示日期有一个标准化格式，即 ISO 8601。它不包含时区，但可选择包含偏移量。

关于时区名称的说明。来自 iana.org 的公共时区数据库（也称为 Olsen 数据库）提供了有关时区及其历史的数据和代码。根据其文档：

> 时区通常由大陆或海洋标识，然后是包含该时钟的最大城市名称。例如，America/New_York 代表美国东部时区的大部分地区；America/Phoenix 代表亚利桑那州的大部分地区，该地区使用山地时间但不实行夏令时（DST）；America/Detroit 代表密歇根州的大部分地区，该地区使用东部时间但1975年的夏令时规则不同；其他条目代表更小的区域，例如印第安纳州的Starke县，该县于1991年从中央时间切换到东部时间，并于2006年切换回来。

https://data.iana.org/time-zones/tz-link.html

获取正确的时区名称很重要，并且可能令人困惑或困难。如我所说，我住在盐湖城。如果我搜索“盐湖城的时区”，我会得到“Mountain Daylight Time”或“GMT-6”。两者都不是时区。你可能还会看到“US/Mountain”、“MST”或“MDT”。这些也不是时区。这些是已弃用的名称或偏移量。正确的时区名称是“America/Denver”。然而，许多应用程序支持错误的名称。

我建议在搜索时加上“IANA”（例如“IANA Timezone for Salt Lake City”），然后在这个维基百科文章（显示已弃用名称）中仔细检查你的结果${}^{8}$。

### America/Denver 时区

图 12.1：当春季开始实行夏令时时，会产生虚构的时间。当秋季夏令时结束时，会出现模糊的时间（除非你包含偏移量）。

同样重要的是要有偏移量信息。实行夏令时的时区在秋季时间回拨时可能出现“模糊时间”。例如，在盐湖城，2015年11月1日凌晨1:59（MDT）之后，时钟会回到凌晨1:00（MST）。在那一天有两个凌晨1:30。一个是在MDT，另一个是一小时后的MST。

因此，如果你处理本地时间，你需要三样东西：时间、时区和偏移量。如果你只关心时间间隔，你可以只使用UTC时间或自UNIX纪元以来的秒数。

在跳到示例之前，让我们再介绍几个术语。不带时区或偏移量的时间称为“naive”时间。用本地时间指定的时间也称为“民用时间”或“墙上时间”。UTC时间是明确的。它不会重复。

Naive时间是模糊的。每天每个时区都会多次出现下午2:37。美国/山地时间的凌晨1:29看起来可能足够具体，但这取决于上下文。在11月的第一个星期日，你还需要偏移量信息，因为它是模糊的。有MDT的凌晨1:29，然后MDT凌晨1:59之后是MST凌晨1:00，还有另一个MST的凌晨1:29！

程序员的一个通用建议是将日期存储为UTC时间，然后在需要时将其转换为本地时间。ISO 8601格式不足以存储精确的本地日期，因为它支持偏移量但不支持时区。如果你需要本地时间，我建议你存储以下两种选项之一：

- UTC日期和时区
- 本地日期、偏移量和时区

> 注意
> pandas库可以使用datetime64[ns]类型支持以UTC值存储的日期。它还支持来自单个时区的本地时间。它似乎支持（我的意思是操作可以成功执行而没有错误）在单个Series中使用多个时区。然而，底层数据类型将是不支持 .dt 访问器的 pd.Timestamp 对象。
> 如果你有时间数据并且需要处理多个时区，我可能会按时区拆分数据，将每个时区放入自己的DataFrame或Series中。

### 12.2 加载UTC时间数据

这里是一系列包含UTC日期的字符串。让我们将其转换为日期Series。你需要记住传递 `utc=True` 参数给 `pd.to_datetime`：

```
>>> col = pd.Series(['2015-03-08 08:00:00+00:00',
...     '2015-03-08 08:30:00+00:00',
...     '2015-03-08 09:00:00+00:00',
...     '2015-03-08 09:30:00+00:00',
...     '2015-11-01 06:30:00+00:00',
...     '2015-11-01 07:00:00+00:00',
...     '2015-11-01 07:30:00+00:00',
...     '2015-11-01 08:00:00+00:00',
...     '2015-11-01 08:30:00+00:00',
...     '2015-11-01 08:00:00+00:00',
...     '2015-11-01 08:30:00+00:00',
...     '2015-11-01 09:00:00+00:00',
...     '2015-11-01 09:30:00+00:00',
...     '2015-11-01 10:00:00+00:00'])
```

```
>>> utc_s = pd.to_datetime(col, utc=True)
>>> utc_s
0    2015-03-08 08:00:00+00:00
1    2015-03-08 08:30:00+00:00
2    2015-03-08 09:00:00+00:00
3    2015-03-08 09:30:00+00:00
4    2015-11-01 06:30:00+00:00
                       ...
9    2015-11-01 08:00:00+00:00
10   2015-11-01 08:30:00+00:00
11   2015-11-01 09:00:00+00:00
12   2015-11-01 09:30:00+00:00
13   2015-11-01 10:00:00+00:00
Length: 14, dtype: datetime64[ns, UTC]
```

注意结果的类型。它表明日期是以UTC格式存储的。一旦你将Series转换为 `datetime64[ns]` 对象，你就可以利用 `.dt` 属性。

让我们将这个Series转换为美国/丹佛时区：

```
>>> utc_s.dt.tz_convert('America/Denver')
0    2015-03-08 01:00:00-07:00
1    2015-03-08 01:30:00-07:00
2    2015-03-08 03:00:00-06:00
3    2015-03-08 03:30:00-06:00
4    2015-11-01 00:30:00-06:00
                       ...
9    2015-11-01 01:00:00-07:00
10   2015-11-01 01:30:00-07:00
11   2015-11-01 02:00:00-07:00
12   2015-11-01 02:30:00-07:00
13   2015-11-01 03:00:00-07:00
Length: 14, dtype: datetime64[ns, America/Denver]
```

请注意，如果你的数据带有非00:00的偏移量，你仍然可以使用相同的代码来加载数据：

```
>>> s = pd.Series(['2015-03-08 01:00:00-07:00',
...     '2015-03-08 01:30:00-07:00',
...     '2015-03-08 03:00:00-06:00',
```

```
>>> pd.to_datetime(s, utc=True).dt.tz_convert('America/Denver')
```

```
0     2015-03-08 01:00:00-07:00
1     2015-03-08 01:30:00-07:00
2     2015-03-08 03:00:00-06:00
3     2015-03-08 03:30:00-06:00
4     2015-11-01 00:30:00-06:00
          ...
9     2015-11-01 01:00:00-07:00
10    2015-11-01 01:30:00-07:00
11    2015-11-01 02:00:00-07:00
12    2015-11-01 02:30:00-07:00
13    2015-11-01 03:00:00-07:00
Length: 14, dtype: datetime64[ns, America/Denver]
```

### 12.3 加载本地时间数据

如果我们想加载本地日期信息，我们需要日期、偏移量和时区。让我们假设我们有一个Series包含本地时间信息，另一个Series包含偏移量：

```
>>> time = pd.Series(['2015-03-08 01:00:00',
...     '2015-03-08 01:30:00',
...     '2015-03-08 02:00:00',
...     '2015-03-08 02:30:00',
...     '2015-03-08 03:00:00',
...     '2015-03-08 02:00:00',
...     '2015-03-08 02:30:00',
...     '2015-03-08 03:00:00',
...     '2015-03-08 03:30:00',
...     '2015-11-01 00:30:00',
...     '2015-11-01 01:00:00',
...     '2015-11-01 01:30:00',
...     '2015-11-01 02:00:00',
...     '2015-11-01 02:30:00',
...     '2015-11-01 01:00:00',
...     '2015-11-01 01:30:00',
...     '2015-11-01 02:00:00',
...     '2015-11-01 02:30:00',
...     '2015-11-01 03:00:00'])
```

```
>>> offset = pd.Series([-7, -7, -7, -7, -7, -6, -6,
...     -6, -6, -6, -6, -6, -6, -6, -7, -7, -7, -7, -7])
```

我们希望将偏移量应用于相应的时间。pandas中的机制是使用 `.groupby` 和 `.transform` 来实现这一点。（我们将在后续的分组章节中详细解释这些。）



基本思路是将所有具有相同偏移量的日期分组，然后对它们调用 `.dt.tz_localize`。我们对每个偏移量重复此操作。调用 `.transform` 方法允许我们处理一个分组，然后返回与分组对象（未进行聚合）原始长度相同的结果：

```
>>> (pd.to_datetime(time)
...     .groupby(offset)
...     .transform(lambda s: s.dt.tz_localize(s.name)
...                        .dt.tz_convert('America/Denver'))
... )
0    2015-03-07 18:00:07-07:00
1    2015-03-07 18:30:07-07:00
2    2015-03-07 19:00:07-07:00
3    2015-03-07 19:30:07-07:00
4    2015-03-07 20:00:07-07:00
                  ...
14   2015-10-31 19:00:07-06:00
15   2015-10-31 19:30:07-06:00
16   2015-10-31 20:00:07-06:00
17   2015-10-31 20:30:07-06:00
18   2015-10-31 21:00:07-06:00
Length: 19, dtype: datetime64[ns, America/Denver]
```

请注意，此操作没有报错，看起来成功运行了。然而，如果你仔细观察，偏移量是错误的，它将分钟移动了7或6分钟，而不是小时。我们需要使用不同的偏移量，我们希望它们分别是 `'-07:00'` 和 `'-06:00'`：

```
>>> offset = offset.replace({-7:'-07:00', -6:'-06:00'})
>>> local = (pd.to_datetime(time)
...     .groupby(offset)
...     .transform(lambda s: s.dt.tz_localize(s.name)
...                        .dt.tz_convert('America/Denver'))
... )
>>> local
0    2015-03-08 01:00:00-07:00
1    2015-03-08 01:30:00-07:00
2    2015-03-08 03:00:00-06:00
3    2015-03-08 03:30:00-06:00
4    2015-03-08 04:00:00-06:00
                  ...
14   2015-11-01 01:00:00-07:00
15   2015-11-01 01:30:00-07:00
16   2015-11-01 02:00:00-07:00
17   2015-11-01 02:30:00-07:00
18   2015-11-01 03:00:00-07:00
Length: 19, dtype: datetime64[ns, America/Denver]
```

### 12.4 将本地时间转换为 UTC

如果你有一个包含本地时间信息（存储为 `datetime64[ns]` 而不是字符串）的序列，你可以使用 `.dt.tz_convert` 方法将其更改为 UTC 时间：

```
>>> local.dt.tz_convert('UTC')
0    2015-03-08 08:00:00+00:00
1    2015-03-08 08:30:00+00:00
2    2015-03-08 09:00:00+00:00
3    2015-03-08 09:30:00+00:00
4    2015-03-08 10:00:00+00:00
     ...
14   2015-11-01 08:00:00+00:00
15   2015-11-01 08:30:00+00:00
16   2015-11-01 09:00:00+00:00
17   2015-11-01 09:30:00+00:00
18   2015-11-01 10:00:00+00:00
Length: 19, dtype: datetime64[ns, UTC]
```

### 12.5 转换为纪元时间

如果你有一个包含 UTC 或本地时间信息的序列，你可以使用以下代码获取自 UNIX 纪元以来的秒数：

```
>>> secs = local.view(int).floordiv(1e9).astype(int)
>>> secs
0    1425801600
1    1425803400
2    1425805200
3    1425807000
4    1425808800
    ...
14   1446364800
15   1446366600
16   1446368400
17   1446370200
18   1446372000
Length: 19, dtype: int64
```

要将纪元信息加载到 UTC，请使用以下方法：

```
>>> (pd.to_datetime(secs, unit='s')
...  .dt.tz_localize('UTC'))
0    2015-03-08 08:00:00+00:00
1    2015-03-08 08:30:00+00:00
2    2015-03-08 09:00:00+00:00
3    2015-03-08 09:30:00+00:00
4    2015-03-08 10:00:00+00:00
    ...
14   2015-11-01 08:00:00+00:00
15   2015-11-01 08:30:00+00:00
16   2015-11-01 09:00:00+00:00
17   2015-11-01 09:30:00+00:00
18   2015-11-01 10:00:00+00:00
Length: 19, dtype: datetime64[ns, UTC]
```

### 12.6 操作日期

为了进一步演示日期操作，我将读取一个来自当地滑雪场降雪量水平的数据集。

```
>>> url = 'https://github.com/mattharrison/datasets' + \
...         '/raw/master/data/alta-noaa-1980-2019.csv'
>>> alta_df = pd.read_csv(url)
```

我将展示如何处理包含日期信息的序列。然后我们将查看一个索引中包含日期的序列。日期序列将从 *DATE* 列中提取。

请记住，当你读取 CSV 时，默认情况下它不会将列转换为日期。你可以在读取 CSV 时使用 `parse_dates` 参数来尝试转换日期，但 `to_datetime` 函数功能更强大。我通常建议在 `read_csv` 函数之外处理日期：

```
>>> dates = pd.to_datetime(alta_df.DATE)
>>> dates
0       1980-01-01
1       1980-01-02
2       1980-01-03
3       1980-01-04
4       1980-01-05
        ...
14155   2019-09-03
14156   2019-09-04
14157   2019-09-05
14158   2019-09-06
14159   2019-09-07
Name: DATE, Length: 14160, dtype: datetime64[ns]
```

一个包含日期的序列有点单调。然而，你会看到包含日期列的数据框。请记住，列只是一个序列，能够将该列作为数据框的一部分进行操作将非常有用。

注意，日期的类型是 `datetime64[ns]`。这赋予了我们一些超能力。它为序列添加了一个 `.dt` 属性，允许我们执行各种日期操作。

要获取西班牙语的工作日名称，我可以指定相应的语言环境：

```
>>> dates.dt.day_name('es_ES')
0             Martes
1           Miércoles
2             Jueves
3            Viernes
4            Sábado
         ...
14155          Martes
14156        Miércoles
14157          Jueves
14158         Viernes
14159         Sábado
Name: DATE, Length: 14160, dtype: object
```

> **注意**
要在 Linux 上获取语言环境列表，请在终端运行 `locale` 命令。我的输出如下所示：
$ locale -a
C
C.UTF-8
POSIX
en_US.utf8
es_ES
es_ES.iso88591
spanish

`.dt` 属性的许多属性是属性，而不是方法。许多人问我为什么它们是属性而不是方法？属性是不可参数化的。你只能得到结果。还要注意，你不会在属性末尾加上括号（即，你不会*调用*它）。如果你这样做，你会得到一个错误，提示它不可调用。属性的创建者认为它们没有可选项。例如，`.is_month_end` 只告诉你某天是否是该月的最后一天，所以它是一个属性。然而，`.strftime` 需要我们通过格式字符串进行参数化，所以它是一个方法：

```
>>> dates.dt.is_month_end
0        False
1        False
2        False
3        False
4        False
...
14155    False
14156    False
14157    False
14158    False
14159    False
Name: DATE, Length: 14160, dtype: bool
```

这里我们将日期格式化为字符串：

```
>>> dates.dt.strftime('%d/%m/%y')
0        01/01/80
1        02/01/80
2        03/01/80
3        04/01/80
4        05/01/80
...
14155    03/09/19
14156    04/09/19
14157    05/09/19
14158    06/09/19
14159    07/09/19
Name: DATE, Length: 14160, dtype: object
```

| 代码 | 含义 | 示例 |
| :--- | :--- | :--- |
| %y | 年 (十进制) | 14 |
| %Y | 年 (世纪) | 2014 |
| %m | 月 (填充) | 08 |
| %b | 月 (区域设置缩写) | Aug |
| %B | 月 (全称) | August |
| %d | 日 (填充) | 04 |
| %a | 工作日 (区域设置缩写) | Mon |
| %A | 工作日 (区域设置全称) | Monday |
| %H | 小时 (24小时制填充) | 22 |
| %I | 小时 (12小时制填充) | 10 |
| %M | 分钟 (填充) | 25 |
| %S | 秒 (填充) | 24 |
| %p | 上午/下午 | PM |
| %-d | 日 (Unix风格未填充*) | 4 |
| %e | 日 (Unix风格未填充*) | 4 |
| %c | 区域设置表示法 | Mon Aug 4 22:25:24 2014 |
| %x | 区域设置日期 | 08/04/14 |
| %X | 区域设置时间 | 22:25:24 |
| %W | 周数 (周一为第一天) | 31 |
| %U | 周数 (周日为第一天) | 31 |
| %j | 年中日 (填充) | 216 |
| %z | UTC偏移量 | +0000 |
| %Z | 时区 | MDT |
| %% | 百分号 | % |

图 12.2：`strftime` 代码表

下面是 `.dt` 方法和属性的表格。

| 方法 | 描述 |
| :--- | :--- |
| .ceil(freq=None, ambiguous=None, nonexistent=None) | 根据 `freq` 中的偏移别名返回向上取整结果。`nonexistent` 参数控制夏令时问题。 |
| .date | 属性，包含一个 Python `datetime.date` 对象序列。 |
| .day | 属性，包含一个月中的日序列。 |
| .day_name(locale='en_us') | 返回星期几的字符串。 |
| .dayofweek | 属性，包含一周中的日（数字，0 表示星期一）。 |
| .dayofyear | 属性，包含一年中的日序列。 |
| .days_in_month | 属性，包含当月天数序列。 |
| .daysinmonth | 属性，包含当月天数序列。 |
| .floor(freq=None, ambiguous=None, nonexistent=None) | 根据 `freq` 中的偏移别名返回向下取整结果。`nonexistent` 参数控制夏令时问题。 |
| .hour | 属性，包含日期中的小时序列。 |
| .is_leap_year | 属性，包含布尔值序列，指示日期是否为闰年。 |
| .is_month_end | 属性，包含布尔值序列，指示日期是否为月末。 |
| .is_month_start | 属性，包含布尔值序列，指示日期是否为月初。 |
| .is_quarter_end | 属性，包含布尔值序列，指示日期是否为季末。 |
| .is_quarter_start() | 属性，包含布尔值序列，指示日期是否为季初。 |
| .is_year_end | 属性，包含布尔值序列，指示日期是否为年末。 |



# 12. 日期与时间操作

| .dt 方法/属性 | 描述 |
|---|---|
| .is_year_start | 布尔值序列的属性，表示日期是否为年初。 |
| .microsecond | 日期微秒部分的序列属性。 |
| .minute | 日期分钟部分的序列属性。 |
| .month | 日期月份（数字）的序列属性。 |
| .month_name(locale='en_us') | 返回日期月份（字符串）的序列。 |
| .nanosecond | 日期纳秒部分的序列属性。 |
| .normalize() | 返回将日期转换到午夜的序列。 |
| .quarter | 日期季度（数字 1-4）的序列属性。 |
| .round(freq=None, ambiguous=None, nonexistent=None) | 根据固定频率（不能是像 'ME' 这样的期末频率）进行四舍五入。`nonexistent` 参数用于控制夏令时时间问题。 |
| .second | 日期秒部分（数字）的序列属性。 |
| .strftime(date_format) | 返回字符串日期的序列。使用 strftime 格式代码进行格式化。 |
| .time | 由 Python datetime.time 对象组成的序列属性。 |
| .timetz | 由包含时区信息的 Python datetime.time 对象组成的序列属性。 |
| .to_period(freq) | 返回由 pandas Period 对象组成的序列。 |
| .to_pydatetime() | 返回由 datetime.datetime 对象组成的 numpy 数组。 |
| .tz | 时区属性。 |
| .tz_convert(tz) | 将一个时区感知的序列转换到另一个时区。 |
| .tz_localize(tz, ambiguous=None, nonexistent=None) | 将时区无关的序列转换为时区感知的序列。 |
| .week | 日期周数（数字 1-53）的序列属性。 |
| .weekday | 日期星期几的序列属性，数字 0 表示星期一。 |
| .weekofyear | 日期周数（数字 1-53）的序列属性。 |
| .year | 日期年份的序列属性。 |

*表 12.1：.dt 方法与属性*

### 12.7 总结

本章中，我们探讨了如何将序列转换为日期序列。我们讨论了时区、偏移量、本地时间和 UTC 时间。如果你有 UTC 时间，可以将其转换为特定时区。如果你有本地时间，则需要偏移量信息才能将其转换为时区（因为许多本地时间存在歧义）。如果你有一个包含多个时区日期的序列，我建议将其保持为 UTC 格式，因为除非将它们拆分为单一的时区，否则 pandas 将无法对这些日期进行操作。

### 12.8 练习

使用你选择的数据集：

- 将一个包含日期信息的列转换为日期格式。
- 将一个日期列转换为 UTC 日期。
- 将一个日期列转换为带时区的本地日期。
- 将一个日期列转换为 epoch 时间戳值。
- 将一个 epoch 数字转换为 UTC 时间。

# 第 13 章

## 索引中的日期

如果你的索引包含日期，就可以对数据进行一些强大的操作和聚合。

我们将转换视角，查看以日期为索引的数据。我们将查看滑雪场每天的降雪量：

```python
>>> snow = (alta_df
...        .SNOW
...        .rename(dates)
... )
```

```python
>>> snow
1980-01-01    2.0
1980-01-02    3.0
1980-01-03    1.0
1980-01-04    0.0
1980-01-05    0.0
             ...
2019-09-03    0.0
2019-09-04    0.0
2019-09-05    0.0
2019-09-06    0.0
2019-09-07    0.0
Name: SNOW, Length: 14160, dtype: float64
```

### 13.1 查找缺失数据

让我们查找缺失数据。处理时间数据中的缺失值有一些方法。我们可以使用 `.any()` 来检查是否存在任何缺失值：

```python
>>> snow.isna().any()
True
```

确实有缺失数据。让我们看看缺失值的位置：

```python
>>> snow[snow.isna()]
1985-07-30    NaN
1985-09-12    NaN
1985-09-19    NaN
1986-02-07    NaN
1986-06-26    NaN
            ..
2017-04-26    NaN
2017-09-20    NaN
2017-10-02    NaN
2017-12-23    NaN
2018-12-03    NaN
Name: SNOW, Length: 365, dtype: float64
```

有了日期索引，我们可以向 `.loc` 索引属性提供部分日期字符串。这能让我们检查缺失数据前后的情况，以探究数据缺失的原因：

```python
>>> snow.loc['1985-09':'1985-09-20']
1985-09-01    0.0
1985-09-02    0.0
1985-09-03    0.0
1985-09-04    0.0
1985-09-05    0.0
...
1985-09-16    0.0
1985-09-17    0.0
1985-09-18    0.0
1985-09-19    NaN
1985-09-20    0.0
Name: SNOW, Length: 20, dtype: float64
```

### 13.2 填充缺失数据

我们经常遇到带有缺失值的时间序列数据。例如，在降雪数据中，1985-09-19 这一天的值就缺失了。（参见前面的代码。）

这个值看起来可以用零来填充（因为这是夏末）：

```python
>>> (snow
...     .loc['1985-09':'1985-09-20']
...     .fillna(0)
... )
1985-09-01    0.0
1985-09-02    0.0
1985-09-03    0.0
1985-09-04    0.0
1985-09-05    0.0
...
1985-09-16    0.0
1985-09-17    0.0
1985-09-18    0.0
1985-09-19    0.0
1985-09-20    0.0
Name: SNOW, Length: 20, dtype: float64
```

然而，一月份（冬季中期）的这些值可能并非为零。（我不清楚这些值缺失的原因。是传感器故障了吗？是有人忘记记录数值了？还是真的就是零？）处理缺失数据的最佳方式是咨询领域专家，以确定其缺失原因：

```python
>>> snow.loc['1987-12-30':'1988-01-10']
1987-12-30    6.0
1987-12-31    5.0
1988-01-01    NaN
1988-01-02    0.0
1988-01-03    0.0
1988-01-06    6.0
1988-01-07    4.0
1988-01-08    9.0
1988-01-09    5.0
1988-01-10    2.0
Name: SNOW, Length: 12, dtype: float64
```

### 13.3 插值

Pandas 提供了多种处理缺失数据的技巧。让我们用十二月底到一月初的缺失数据来演示。请注意在演示过程中 1 月 1 日的值会发生什么变化。

我们可以分别使用 `.ffill` 和 `.bfill` 进行前向填充或后向填充：

```python
>>> (snow
...     .loc['1987-12-30':'1988-01-10']
...     .ffill()
... )
1987-12-30    6.0
1987-12-31    5.0
1988-01-01    5.0
1988-01-02    0.0
1988-01-03    0.0
            ...
1988-01-06    6.0
1988-01-07    4.0
1988-01-08    9.0
1988-01-09    5.0
1988-01-10    2.0
Name: SNOW, Length: 12, dtype: float64
```

```python
>>> (snow
...     .loc['1987-12-30':'1988-01-10']
...     .bfill()
... )
1987-12-30    6.0
1987-12-31    5.0
1988-01-01    0.0
1988-01-02    0.0
1988-01-03    0.0
            ...
1988-01-06    6.0
1988-01-07    4.0
1988-01-08    9.0
1988-01-09    5.0
1988-01-10    2.0
Name: SNOW, Length: 12, dtype: float64
```

我们也可以使用 `.interpolate` 进行插值。默认情况下，它会对缺失值进行线性插值：

```python
>>> (snow
...     .loc['1987-12-30':'1988-01-10']
...     .interpolate()
... )
1987-12-30    6.0
1987-12-31    5.0
1988-01-01    2.5
1988-01-02    0.0
1988-01-03    0.0
            ...
1988-01-06    6.0
1988-01-07    4.0
1988-01-08    9.0
1988-01-09    5.0
1988-01-10    2.0
Name: SNOW, Length: 12, dtype: float64
```

我们可以使用下面的代码，将冬季缺失的值（如果季度是 1 或 4）用插值填充，其他缺失值则填充为 0。（因为索引是日期时间，所以我们可以直接访问其 `.dt` 属性。）

这是 `.where` 方法的一个好例子。下面是 `winter` 和 `snow` 值的真值表。

| Winter (冬季) | Snow (降雪值) |
| :--- | :--- |
| True (I) | True (II) |
| False (III) | False (IV) |

当是冬季且我们缺失降雪值时，我们将进行插值。这对应于 I 和 IV 区域。当不是冬季且缺失降雪值时，我们将填充 0（III 和 IV 区域）。回想一下，`.where` 方法保留第一个参数为 `True` 的值，所以我们用 `~` 来反转条件：

```python
>>> winter = (snow.index.quarter == 1) | (snow.index.quarter == 4)
>>> (snow
...     .where(~(winter & snow.isna()), snow.interpolate())
...     .where(~(~winter & snow.isna()), 0)
... )
1980-01-01    2.0
1980-01-02    2.5
1980-01-03    1.0
1980-01-04    0.0
1980-01-05    0.0
            ...
2019-09-03    0.0
2019-09-04    0.0
2019-09-05    0.0
2019-09-06    0.0
2019-09-07    0.0
Name: SNOW, Length: 14160, dtype: float64
```

我们可以验证这些值，以确保其正确性：

```python
>>> (snow
...     .where(~(winter & snow.isna()), snow.interpolate())
...     .where(~(~winter & snow.isna()), 0)
...     .loc[['1985-09-19', '1988-01-01']]
... )
1985-09-19    0.0
1988-01-01    2.5
Name: SNOW, dtype: float64
```



> **注意**

这些`.where`语句在双重否定时可能容易让人困惑。我喜欢在Jupyter中工作，在那里我可以快速尝试代码并验证结果。请你也这样做！

### 13.4 删除缺失值

我们也可以直接使用`.dropna`方法删除缺失数据：

```
>>> (snow
...     .loc['1987-12-30':'1988-01-10']
...     .dropna()
... )
1987-12-30     6.0
1987-12-31     5.0
1988-01-02     0.0
1988-01-03     0.0
1988-01-05     2.0
1988-01-06     6.0
1988-01-07     4.0
1988-01-08     9.0
1988-01-09     5.0
1988-01-10     2.0
Name: SNOW, dtype: float64
```

使用此方法时要小心，只应在与确认删除数据没问题的领域专家讨论后才使用。以后可能很难判断数据是否缺失。例如，如果你绘制此数据，除非非常仔细地观察，否则可能看不出有数据被删除了。

### 13.5 移动数据

我们可以上下移动数据，这对时间序列等序列数据很有用。此方法适用于任何pandas序列，但在我们想要与前一个或后一个条目进行比较时，对时间序列特别有用。以下是前向和后向移动：

```
>>> snow.shift(1)
1980-01-01     NaN
1980-01-02     2.0
1980-01-03     3.0
1980-01-04     1.0
1980-01-05     0.0
...
2019-09-03     0.0
2019-09-04     0.0
2019-09-05     0.0
2019-09-06     0.0
2019-09-07     0.0
Name: SNOW, Length: 14160, dtype: float64
```

```
>>> snow.shift(-1)
1980-01-01     3.0
1980-01-02     1.0
1980-01-03     0.0
1980-01-04     0.0
1980-01-05     1.0
...
2019-09-03    0.0
2019-09-04    0.0
2019-09-05    0.0
2019-09-06    0.0
2019-09-07    NaN
Name: SNOW, Length: 14160, dtype: float64
```

### 13.6 滚动平均

要计算五日移动平均，我们可以利用`.shift`进行如下操作：

```
>>> (snow
...     .add(snow.shift(1))
...     .add(snow.shift(2))
...     .add(snow.shift(3))
...     .add(snow.shift(4))
...     .div(5)
... )
```

```
1980-01-01    NaN
1980-01-02    NaN
1980-01-03    NaN
1980-01-04    NaN
1980-01-05    1.2
    ...
2019-09-03    0.0
2019-09-04    0.0
2019-09-05    0.0
2019-09-06    0.0
2019-09-07    0.0
Name: SNOW, Length: 14160, dtype: float64
```

这样写起来有点繁琐。幸运的是，pandas有锦囊妙计。有一个`.rolling`方法，允许我们指定窗口大小。此方法返回一个Rolling对象，我们可以对其应用各种聚合方法。如果我们对其应用`.mean`，会得到与上面非常相似的结果：

```
>>> (snow
...     .rolling(5)
...     .mean()
... )
```

```
1980-01-01    NaN
1980-01-02    NaN
1980-01-03    NaN
1980-01-04    NaN
1980-01-05    1.2
    ...
2019-09-03    0.0
2019-09-04    0.0
2019-09-05    0.0
2019-09-06    0.0
2019-09-07    0.0
Name: SNOW, Length: 14160, dtype: float64
```

以下是可用于Rolling对象的方法：

| 方法 | 描述 |
| :--- | :--- |
| r.agg(func=None, axis=0, *args, **kwargs) | 如果func是单个聚合函数，则返回标量。如果func是聚合列表，则返回序列。（aggregate是同义词。） |
| r.apply(func, args=None, kwargs=None) | 对滚动组应用自定义聚合函数。 |
| r.corr(other, method='pearson') | 返回'pearson'、'spearman'、'kendall'或可调用对象的相关系数。 |
| r.count(other, method='pearson') | 返回非NaN值的计数。 |
| r.cov(other, min_periods=None) | 返回协方差。 |
| r.max(axis=None, skipna=None, level=None, numeric_only=None) | 返回最大值。 |
| r.min(axis=None, skipna=None, level=None, numeric_only=None) | 返回最小值。 |
| r.mean(axis=None, skipna=None, level=None, numeric_only=None) | 返回均值。 |
| r.median(axis=None, skipna=None, level=None, numeric_only=None) | 返回中位数。 |
| r.quantile(q=.5, interpolation='linear') | 默认返回50%分位数。注意，如果q是列表，则返回Series。 |
| r.sem(axis=None, skipna=None, level=None, ddof=1, numeric_only=None) | 返回均值的无偏标准误差。 |
| r.std(axis=None, skipna=None, level=None, ddof=1, numeric_only=None) | 返回样本标准差。 |
| r.var(axis=None, skipna=None, level=None, ddof=1, numeric_only=None) | 返回无偏方差。 |
| r.skew(axis=None, skipna=None, level=None, numeric_only=None) | 返回无偏偏度。 |

表 13.1: 滚动方法和属性

### 13.7 重采样

因为此序列以日期为索引，所以它拥有更多超能力。我们可以使用`.resample`方法在不同级别聚合值。在高层级上，我们按某个间隔（每年、每月、每周）对日期条目进行分组，然后在该间隔聚合值。

例如，要找出每月的最大降雪量，我们可以使用此代码：

```
>>> (snow
...     .resample('M')
...     .max()
... )
1980-01-31     20.0
1980-02-29     25.0
1980-03-31     16.0
1980-04-30     10.0
1980-05-31      9.0
                ...
2019-05-31      5.1
2019-06-30      0.0
2019-07-31      0.0
2019-08-31      0.0
2019-09-30      0.0
Freq: M, Name: SNOW, Length: 477, dtype: float64
```

`.resample`调用中的'M'字符串是pandas所称的*偏移别名*。这是一个指定分组频率的字符串。使用*M*表示按月末对所有值进行分组。如果你查看结果的索引，会发现每个日期都是月末。如果我们想每两个月末聚合一次，可以使用'2M'作为偏移别名：

```
>>> (snow
...     .resample('2M')
...     .max()
... )
1980-01-31    20.0
1980-03-31    25.0
1980-05-31    10.0
1980-07-31     1.0
1980-09-30     0.0
              ...
2019-01-31    19.0
2019-03-31    20.7
2019-05-31    18.0
2019-07-31     0.0
2019-09-30     0.0
Freq: 2M, Name: SNOW, Length: 239, dtype: float64
```

如果我们想聚合每个滑雪季（通常在五月结束）的最大值，可以使用以下代码。此偏移别名'A-MAY'表示我们希望按年分组（'A'），但在每年五月结束：

```
>>> (snow
...     .resample('A-MAY')
...     .max()
... )
1980-05-31    25.0
1981-05-31    26.0
1982-05-31     34.0
1983-05-31     38.0
1984-05-31     25.0
      ...
2016-05-31     15.0
2017-05-31     26.0
2018-05-31     21.8
2019-05-31     20.7
2020-05-31      0.0
Freq: A-MAY, Name: SNOW, Length: 41, dtype: float64
```

以下是偏移别名表。

| 偏移别名 | 日期偏移 | 描述 |
| :--- | :--- | :--- |
| None | DateOffset | 默认1天 |
| 'B' | BDay | 工作日（周一至周五） |
| 'C' | CDay | 自定义工作日 |
| 'W' | Week | 周（可在末尾添加-MON以在周一结束） |
| 'WOM' | WeekOfMonth | 月的第N周的第N天 |
| 'LWOM' | LastWeekOfMonth | 月的最后一周的第N天 |
| 'M' | MonthEnd | 月末 |
| 'MS' | MonthBegin | 月初 |
| 'BM' | BMonthEnd | 工作月末 |
| 'BMS' | BMonthBegin | 工作月初 |
| 'CBM' | CBMonthEnd | 自定义工作月末 |
| 'CBMS' | CBMonthBegin | 自定义工作月初 |
| 'SM' | SemiMonthEnd | 半月末（15日和月末） |
| 'SMS' | SemiMonthBegin | 半月初（15日和月初） |
| 'Q' | QuarterEnd | 季末（可指定-JAN以在一月结束季度） |
| 'QS' | QuarterBegin | 季初 |
| 'BQ' | BQuarterEnd | 工作季末 |
| 'BQS' | BQuarterBegin | 工作季初 |
| 'REQ' | FY5253Quarter | 零售季度末（52-53周） |
| 'A' | YearEnd | 日历年末（可指定-MAY以在五月结束年度） |
| 'AS' / 'BYS' | YearBegin | 日历年初 |
| 'BA' | BYearEnd | 工作年末 |
| 'BAS' | BYearBegin | 工作年初 |
| 'RE' | FY5253 | 零售年末（52-53周） |
| 'BH' | BusinessHour | 工作时间 |
| 'CBH' | CustomBusinessHour | 自定义工作时间 |
| 'D' | Day | 天 |
| 'H' | Hour | 小时 |
| 'T' / 'min' | Minute | 分钟 |
| 'S' | Second | 秒 |
| 'L' / 'ms' | Milli | 毫秒 |
| 'U' / 'us' | Micro | 微秒 |
| 'N' | Nano | 纳秒 |

![](img/45632ceba5f37f31e6cc5c395788bbc9_125_0.png)



调用 `.resample` 的结果是一个 `DateTimeIndexResampler` 对象。除了求最大值（如示例所示），它还能执行许多其他操作。请参阅下一节的表格。

### 13.8 收集聚合值（但保留索引）

下面，我们不再使用 `.resample` 进行聚合，而是利用 `.transform` 方法，该方法作用于聚合组，但返回一个具有原始索引的序列。这使得计算季度降雪量中某一天所占百分比等操作变得容易：

```python
>>> (snow
...     .div(snow
...           .resample('Q')
...           .transform('sum'))
...     .mul(100)
...     .fillna(0)
...     )
1980-01-01    0.527009
1980-01-02    0.790514
1980-01-03    0.263505
1980-01-04    0.000000
1980-01-05    0.000000
           ...
2019-09-03    0.000000
2019-09-04    0.000000
2019-09-05    0.000000
2019-09-06    0.000000
2019-09-07    0.000000
Name: SNOW, Length: 14160, dtype: float64
```

要计算一个雪季中每个月的降雪量占比，我们可以这样做：

```python
>>> season2017 = snow.loc['2016-10':'2017-05']
>>> (season2017
...     .resample('M')
...     .sum()
...     .div(season2017
...           .sum())
...     .mul(100)
...     )
2016-10-31     2.153969
2016-11-30     9.772637
2016-12-31    15.715995
2017-01-31    25.468688
2017-02-28    21.041085
2017-03-31     9.274033
2017-04-30    14.738732
2017-05-31     1.834862
Freq: M, Name: SNOW, dtype: float64
```

以下是可在重采样对象上使用的操作表。

## 13. 索引中的日期

| 方法 | 描述 |
| :--- | :--- |
| `.agg(func, *args, **kwargs)` | 对组应用函数（传入函数、字符串函数名、函数列表或字典（将列名映射到前面的函数/字符串/列表））。如果调用单个函数，则返回序列；否则，对于多个函数，返回数据框。 |
| `.aggregate(func, *args, **kwargs)` | 与 `.agg` 相同 |
| `.apply(func, *args, **kwargs)` | 与 `.agg` 相同 |
| `.asfreq(fill_value=None)` | 返回指定频率的值（类似于 `.reindex`）。 |
| `.backfill(limit=None)` | 向后填充缺失值。 |
| `.bfill(limit=None)` | 与 `.backfill` 相同 |
| `.count()` | 返回组中非缺失项的计数。 |
| `.ffill(limit=None)` | 向前填充缺失值。 |
| `.fillna(method, limit=None)` | 用于填充上采样时缺失数据的方法（'ffill'、'bfill' 或 'nearest'）。 |
| `.first()` | 返回一个序列，包含每个组的第一个值。 |
| `.get_group(name, obj=None)` | 返回指定名称分组频率对应的序列。 |
| `.interpolate(method='linear', axis=0, limit=None, limit_direction='forward', limit_area=None, downcast=None, **kwargs,)` | 返回一个包含插值后值的序列。 |
| `.last()` | 返回一个序列，包含每个组的最后一个值。 |
| `.max()` | 返回一个序列，包含每个组的最大值。 |
| `.mean()` | 返回一个序列，包含每个组的均值。 |
| `.median()` | 返回一个序列，包含每个组的中位数。 |
| `.min()` | 返回一个序列，包含每个组的最小值。 |
| `.nearest(limit=None)` | 用最近的值填充缺失值。 |
| `.ngroups` | 聚合中分组数量的属性。 |
| `.nunique()` | 返回一个序列，包含每个组的唯一值数量。 |
| `.ohlc()` | 返回一个包含开盘价、最高价、最低价、收盘价列的数据框。 |
| `.pad(limit=None)` | 与 `.ffill` 相同。 |
| `.pipe(func, *args, **kwargs)` | 对重采样对象应用函数。 |
| `.plot()` | 绘制各组。 |
| `.prod()` | 返回一个序列，包含每个组的乘积。 |
| `.quantile(q=0.5)` | 返回一个序列，包含分位数。如果 `q` 是列表，则返回多级索引序列。 |
| `.sem()` | 返回一个序列，包含每个组的平均值的标准误差。 |
| `.size()` | 返回一个序列，包含每个组的大小（行数，包括缺失值）。 |
| `.std()` | 返回一个序列，包含每个组的标准差。 |
| `.sum()` | 返回一个序列，包含每个组的总和。 |
| `.transform(function, *args, **kwargs)` | 返回一个序列，其索引与原始（未分组的）序列相同。函数接受一个组并返回一个具有相同索引的组。 |
| `.var()` | 返回一个序列，包含每个组的方差。 |

## 表 13.2：序列上的重采样方法

### 13.9 分组操作

还有一个 `.groupby` 方法，它相当于一个通用的 `.resample`，我在数据框上比序列上更多地使用它。这里有一个创建函数的例子，该函数通过查看包含日期信息的索引来确定滑雪季。它将一个雪季定义为从十月到次年九月：

```python
>>> def season(idx):
...     year = idx.year
...     month = idx.month
...     return year.where((month < 10), year+1)
```

我们现在可以将这个函数与 `.groupby` 方法一起使用，来聚合一个雪季的所有值。这里我们计算每个雪季的总降雪量：

```python
>>> (snow
...     .groupby(season)
...     .sum()
... )
1980    457.5
1981    503.0
1982    842.5
1983    807.5
1984    816.0
         ...
2015    284.3
2016    354.6
2017    524.0
2018    308.8
2019    504.5
Name: SNOW, Length: 40, dtype: float64
```

> 注意
> 我们也可以使用 `.resample` 并采用锚定偏移别名来完成上述操作。索引将是日期而非整数：

```python
>>> (snow
...     .resample('A-SEP')
...     .sum()
... )
1980-09-30    457.5
1981-09-30    503.0
1982-09-30    842.5
1983-09-30    807.5
1984-09-30    816.0
             ...
2015-09-30    284.3
2016-09-30    354.6
2017-09-30    524.0
2018-09-30    308.8
2019-09-30    504.5
Freq: A-SEP, Name: SNOW, Length: 40, dtype: float64
```

## .resample 方法

data

| date | value |
|---|---|
| 1990/01/01 | 5.00 |
| 1990/01/10 | 2.70 |
| 1990/01/24 | 3.20 |
| 1990/02/01 | 0.00 |
| 1990/02/10 | 1.10 |
| 1990/02/24 | 8.00 |

> 偏移别名 'M' 在月度级别进行聚合。`.transform` 方法将结果放入原始索引中。

```python
(data
.resample('M')
.sum()
)
```

```python
(data
.resample('M')
.transform('sum')
)
```

| date | value |
|---|---|
| 1990/01/31 | 10.90 |
| 1990/02/28 | 9.10 |

| date | value |
|---|---|
| 1990/01/01 | 10.90 |
| 1990/01/10 | 10.90 |
| 1990/01/24 | 10.90 |
| 1990/02/01 | 9.10 |
| 1990/02/10 | 9.10 |
| 1990/02/24 | 9.10 |

图 13.4：如果你的索引包含日期，你可以使用 `.resample` 方法按日期频率进行聚合。`.transform` 方法会获取聚合结果，并将其放回贡献了该值的单元格中（使用原始索引）。

### 13.10 累积操作

当我们深入探讨数据框时，会展示更多此类分组操作。掌握这些操作需要一些时间，但回报巨大，因为它使得许多原本需要编写大量声明式代码的计算变得简单。

还有一些适用于序列数据的累积方法。它们是 `.cummin`、`.cummax`、`.cumprod` 和 `.cumsum`。它们分别返回累积最小值、最大值、乘积和总和。要计算一个雪季的降雪量，我们可以结合 `.cumsum` 和切片：

```python
>>> (snow
...     .loc['2016-10':'2017-09']
...     .cumsum()
... )
2016-10-01    0.0
2016-10-02    0.0
2016-10-03    4.9
2016-10-04    4.9
2016-10-05    5.5
              ...
2017-09-26    524.0
2017-09-27    524.0
2017-09-28    524.0
2017-09-29    524.0
2017-09-30    524.0
Name: SNOW, Length: 364, dtype: float64
```

或者，如果我们想为每年都进行这个计算，可以结合 `.resample`、`.transform` 和 `'cumsum'`：

```python
>>> (snow
...     .resample('A-SEP')
...     .transform('cumsum')
... )
1980-01-01    2.0
1980-01-02    5.0
1980-01-03    6.0
1980-01-04    6.0
1980-01-05    6.0
              ...
2019-09-03    504.5
2019-09-04    504.5
2019-09-05    504.5
2019-09-06    504.5
2019-09-07    504.5
Name: SNOW, Length: 14160, dtype: float64
```

| 方法 | 描述 |
| --- | --- |
| `pd.to_datetime(arg, errors='raise', dayfirst=False, yearfirst=False, utc=None, format=None, exact=True, unit='ns', infer_datetime_format=False, origin='unix', cache=True)` | 将参数（列表、序列或标量）转换为日期索引、序列或时间戳。将 errors 设为 'coerce' 会使无效值变为 NaT，'ignore' 则保持不变。使用 format 指定 strftime 格式，或者如果只有一种格式类型，则将 infer_datetime_format 设置为 True。 |



## 13. 索引中的日期

| 方法 | 描述 |
| :--- | :--- |
| `.isna()` | 返回一个布尔数组（系列），指示值缺失的位置。 |
| `.fillna(value=None, method=None, limit=None, downcast=None)` | 返回一个系列，其中缺失值被设置为 `value`（标量、字典、系列）。使用 `method` 来填充额外的空值（'bfill' 或 'ffill'），但仅填充 `limit` 次。提供 `downcast='infer'` 以在可能的情况下将浮点数转换为整数。 |
| `.loc` | 如果索引是日期时间类型，可以使用部分字符串索引。例如 '2010' 选择 2010 年的全部数据。'2010-10' 选择 2010 年 10 月的数据。停止索引包含该停止时段。使用 `Timestamp` 和 `datetime` 对象进行索引则不是部分索引。 |
| `.ffill(limit=None)` | 向前填充缺失值。 |
| `.bfill(limit=None)` | 向后填充缺失值。 |
| `.interpolate(method='linear', axis=0, limit=None, inplace=False, limit_direction='forward', limit_area=None, downcast=None, **kwargs)` | 返回一个包含插值后的值的系列。 |
| `.where(cond, other=nan, level=None, errors='raise', try_cast=False)` | 返回一个系列，其中在 `cond` 为 `False` 的位置，值被替换为 `other`。`cond` 可以是布尔数组或函数（传入系列，返回布尔数组）。`other` 可以是标量、系列或函数（传入系列，返回标量或系列）。 |
| `.dropna()` | 返回一个移除了缺失值的系列。 |
| `.shift(periods=1, freq=None, fill_value=None)` | 返回一个数据向前移动了 `periods` 个位置的系列（`periods` 可以是负数）。如果是时间序列且 `freq` 是偏移别名，索引值将根据偏移别名进行移动。使用 `fill_value` 填充空值。 |
| `.rolling(window, min_periods=None, center=False, win_type=None, closed='right')` | 返回一个用于聚合的 `Window` 或 `Rolling` 类。`window` 可以是窗口大小、偏移别名（用于时间序列）或 `BaseIndexer`。设置 `center=True` 以将标签置于窗口中心。要使用非均匀加权的窗口，请将 `win_type` 设置为包含 Scipy 窗口类型的字符串。 |
| `.resample(rule, closed='left', label='left', convention='start', kind=None, level=None, origin='start_day', offset=None)` | 返回一个用于聚合的 `Resampler` 对象。使用 `rule` 来指定 `DateOffset`、`TimeDelta` 或偏移别名字符串。 |
| `.transform(func)` | 返回一个索引相同但值被转换的系列。在 `.groupby` 或 `.resample` 的结果上使用时效果最佳。当在 `groupby` 或 `resample` 上调用时，`func` 可以是聚合函数或字符串。 |
| `.groupby(by=None, level=None, sort=True, group_keys=True, observed=False, dropna=True)` | 返回一个用于聚合的 `groupby` 对象。`by` 可以是一个函数（传入索引，返回标签）、映射（将索引映射到标签的字典或系列）或标签序列。使用 `observed=True` 以限制分类系列中的组合爆炸问题。 |
| `.cummax(skipna=True)` | 返回系列的累积最大值。 |
| `.cummin(skipna=True)` | 返回系列的累积最小值。 |
| `.cumprod(skipna=True)` | 返回系列的累积乘积。 |
| `.cumsum(skipna=True)` | 返回系列的累积和。 |

表 13.3：日期操作方法

### 13.11 总结

在本章中，我们探索了许多在 pandas 中操作日期信息的方法。无论你是在系列中还是在索引（时间序列）中操作日期，都有不同的选项可供选择。

### 13.12 练习

使用你选择的数据集：

- 1. 将包含日期信息的列转换为日期格式。
- 2. 将日期信息放入数值列的索引中。
- 3. 计算该列每个月的平均值。
- 4. 计算该列每 2 个月的平均值。
- 5. 计算该列每月占总量的百分比。
- 6. 计算大小为 7 的滚动窗口的平均值。
- 7. 使用 `.loc` 提取某一年的前 3 个月。
- 8. 使用 `.loc` 提取某一年的后 4 个月。

# 第 14 章

## 使用系列绘图

检查统计摘要和表格可以揭示许多关于数据的信息。另一种在更直观层面理解数据的技术是将其可视化。我是绘图的忠实粉丝，因为它带来了很多我认为用其他方法无法获得的洞见。我曾使用可视化来调试和发现代码中的错误。掌握可视化将对你大有裨益。在本章中，我们将探索如何使用 pandas 从系列中创建图表。

### 14.1 在 Jupyter 中绘图

Pandas 与 Matplotlib 有原生集成。要在 Jupyter 中利用它，请确保包含以下单元格魔术命令，以告诉 Jupyter 在浏览器中显示图表：

```
%matplotlib inline
```

### 14.2 .plot 属性

一个系列对象有一个 `.plot` 属性。这个属性很有趣，因为你可以直接调用它来创建图表，或者访问它的子属性。让我们加载雪数据并创建一些图表：

```
>>> url = 'https://github.com/mattharrison/datasets/raw/master/\
...     'data/alta-noaa-1980-2019.csv'
>>> alta_df = pd.read_csv(url)
>>> dates = pd.to_datetime(alta_df.DATE)
>>> snow = (alta_df
...     .SNOW
...     .rename(dates)
... )

>>> snow
1980-01-01     2.0
1980-01-02     3.0
1980-01-03     1.0
1980-01-04     0.0
1980-01-05     0.0
            ...
2019-09-03     0.0
2019-09-04     0.0
2019-09-05     0.0
2019-09-06     0.0
2019-09-07     0.0
Name: SNOW, Length: 14168, dtype: float64
```

## 14. 使用系列绘图

![](img/45632ceba5f37f31e6cc5c395788bbc9_135_0.png)

图 14.1：基本直方图。

![](img/45632ceba5f37f31e6cc5c395788bbc9_135_1.png)

图 14.2：过滤掉零值并设置 20 个箱的直方图。

以下绘图属性可用于绘制系列图表：bar、barh、box、hist、kde、line 和 pie。接下来的章节将对它们进行探索。

### 14.3 直方图

如果你有连续的数值数据，绘制直方图可以让你了解数据的分布情况：

```
>>> snow.plot.hist()

```

雪数据严重偏斜。我们可能想删除零条目再试一次。我们还将更改箱的数量：

```
>>> snow[snow>0].plot.hist(bins=20, title='Snowfall Histogram (in)')

```

### 14.4 箱线图

![](img/45632ceba5f37f31e6cc5c395788bbc9_136_0.png)

图 14.3：基本箱线图。

![](img/45632ceba5f37f31e6cc5c395788bbc9_136_1.png)

图 14.4：一个更好的基本箱线图，显示了每年一月的降雪量。

你也可以创建箱线图来查看数据的分布。在这个例子中，它看起来不太像一个箱子。这是因为大多数时候不下雪，所以图表显示任何下雪的时间都被视为异常值：

```
>>> snow.plot.box()
```

如果我们将其限制为一月的降雪量（忽略零值），它看起来更像一个箱子：

```
>>> (snow
...     [lambda s:(s.index.month == 1) & (s>0)]
...     .plot.box()
... )
```

### 14.5 核密度估计图

另一种选择是查看核密度估计（KDE）。这本质上是一个平滑的直方图：

```
>>> (snow
...     [lambda s:(s.index.month == 1) & (s>0)]
...     .plot.kde()
... )
```

### 14.6 折线图

对于数值型时间序列值，我们可以绘制折线图：

```
>>> snow.plot.line()
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_138_0.png)

图 14.7：基本折线图的最后几个值。

pandas 中的折线图将系列中的值绘制在 y 轴上，索引绘制在 x 轴上。这个图表有点拥挤，因为我们将 40 年的日数据压缩到了 x 轴上。我们可以切片最后几年的数据来放大视图，或者通过重采样来查看趋势。这里我们提取最后 300 个值：

```
>>> (snow
...     .iloc[-300:]
...     .plot.line()
... )
```

请注意，通过如上编写代码，我可以轻松注释掉 `.plot.line()` 这一行，并检查将要被绘制的系列。

这里我将按月汇总，并使用 `.resample` 的 'M' 偏移别名和 `.mean` 聚合方法来查看平均降雪量：

```
>>> (snow
...     .resample('M')
...     .mean()
...     .plot.line()
... )
```

### 14.7 具有多种聚合的折线图

使用数据框绘图会更加强大。为了让你有个概念，我们将使用 `.quantile` 方法提取 50%、90% 和 99% 的值。这返回一个具有多级索引的系列（我们稍后会详细讨论）。如果我们链式调用 `.unstack` 方法，可以将内部索引（包含分位数名称的那个）提取到列中，创建一个每个分位数一列的数据框。如果绘制这个数据框，每条线将代表一个分位数：

```
>>> (snow
...     .resample('Q')
...     .quantile([.5, .9, .99])
...     .unstack()
...     .iloc[-100:]
...     .plot.line()
... )
```



## 14. 使用 Series 进行绘图

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_139_0.png)

图 14.8：重采样后的折线图。

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_139_1.png)

图 14.9：来自数据框的重采样折线图。

### 14.8 条形图

你也可以创建条形图。这类图表便于比较数值。在上一节中，我们查看了每个月的降雪百分比：

```python
>>> season2017 = (snow.loc['2016-10':'2017-05'])
>>> (season2017
...     .resample('M')
...     .sum()
...     .div(season2017.sum())
...     .mul(100)
...     .rename(lambda idx: idx.month_name())
...     )
October        2.153969
November       9.772637
December      15.715995
January       25.468688
February      21.041085
March          9.274033
April         14.738732
May            1.834862
Name: SNOW, dtype: float64
```

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_140_0.png)

图 14.10：基础 Series 条形图。

如果你在 Series 上绘制条形图，它会将索引绘制在 x 轴上，并为每个值绘制一个条形。我们将添加一个对 `.plot.bar` 的调用并设置标题：

```python
>>> (season2017
...     .resample('M')
...     .sum()
...     .div(season2017.sum())
...     .mul(100)
...     .rename(lambda idx: idx.month_name())
...     .plot.bar(title='2017 Monthly Percent of Snowfall')
... )
```

你可以使用 `.barh` 方法创建水平条形图：

```python
>>> (season2017
...     .resample('M')
...     .sum()
...     .div(season2017.sum())
...     .mul(100)
...     .rename(lambda idx: idx.month_name())
...     .plot.barh(title='2017 Monthly Percent of Snowfall')
... )
```

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_141_0.png)

图 14.11：基础 Series 水平条形图。

我喜欢将条形图用于分类数据。让我们引入汽车数据的品牌：

```python
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...         'vehicles.csv.zip'
>>> df = pd.read_csv(url)
>>> make = df.make
```

`.value_counts` 方法是我理解分类数据中值的首选工具。它将类别放在索引中，并将计数作为 Series 的值：

```python
>>> make.value_counts()
Chevrolet              4003
Ford                   3371
Dodge                  2583
GMC                    2494
Toyota                 2071
...
E. P. Dutton, Inc.        1
Mahindra                  1
London Taxi               1
Panos                     1
Lambda Control Systems    1
Name: make, Length: 136, dtype: int64
```

通过添加 `.plot.bar` 也很容易可视化这一点。这会将类别绘制在 x 轴上：

```python
>>> (make
...     .value_counts()
...     .plot.bar()
... )
```

然而，你可以看到图表非常拥挤。根据一个粗略的经验法则，我不喜欢创建超过 30 个条形的条形图。让我们使用一些 pandas 代码将其限制为 10 个品牌并水平绘制：

```python
>>> top10 = make.value_counts().index[:10]
>>> (make
...     .where(make.isin(top10), 'Other')
...     .value_counts()
...     .plot.barh()
... )
```

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_142_0.png)

图 14.12：拥挤的条形图。

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_142_1.png)

图 14.13：将长尾成员分组以获得清晰的条形图。

### 14.9 饼图

![图片](img/45632ceba5f37f31e6cc5c395788bbc9_143_0.png)

图 14.14：基础 Series 饼图。

如果你是偏好饼图的那类人，也可以创建饼图：

```python
>>> (season2017
...    .resample('M')
...    .sum()
...    .div(season2017.sum())
...    .mul(100)
...    .rename(lambda idx: idx.month_name())
...    .plot.pie(title='2017 Monthly Percent of Snowfall')
... )
```

### 14.10 样式设置

你可能注意到我的图表看起来不像 Matplotlib 的默认图表。我正在使用 Seaborn 库在绘图前设置字体和调色板。要执行类似操作，你可以使用如下代码：

```python
import matplotlib
import seaborn as sns
color_palette = ["#440154", "#482677", "#404788", "#33638d", "#287d8e",
    "#1f968b", "#29af7f", "#55c667", "#73d055", "#b8de29", "#fde725"]
fp = matplotlib.font_manager.FontProperties(
    fname='/Fonts/roboto/Roboto-Condensed.ttf')
with sns.plotting_context(rc=dict(font='Roboto', palette=color_palette)):
    fig, ax = plt.subplots(dpi=600, figsize=(10,4))
    snow.plot.hist()
    fig.savefig('snowhist.png', dpi=600, bbox_inches='tight')
```

| 方法 | 描述 |
|---|---|
| s.plot(ax=None, style=None, logx=False, logy=False, xticks=None, yticks=None, xlim=None, ylim=None, xlabel=None, ylabel=None, rot=None, fontsize=None, colormap=None, table=False, **kwargs) | 通用绘图参数。使用 ax 来使用现有的 Matplotlib 轴，style 用于设置颜色和标记样式（参见 matplotlib.marker），_ticks 用于指定刻度位置，_lim 用于指定刻度限制，_label 用于指定 x/y 标签（默认为索引/列名），rot 用于旋转标签，fontsize 用于设置刻度标签大小，colormap 用于着色，position，table 用于根据数据创建表格。其他参数传递给 plt.plot |
| s.plot.bar(position=.5, color=None) | 创建条形图。使用 position 指定标签对齐方式（0-左，1-右）。使用 color（字符串，列表）指定线条颜色。 |
| s.plot.barh(x=None, y=None, color=None) | 创建水平条形图。使用 position 指定标签对齐方式（0-左，1-右）。使用 color（字符串，列表）指定线条颜色。 |
| s.plot.hist(bins=10) | 创建直方图。使用 bins 更改分箱数量。 |
| s.plot.box() | 创建箱线图。 |
| s.plot.kde(bw_method='scott', ind=None) | 创建核密度估计图。使用 bw_method 计算估计器带宽（参见 scipy.stats.gaussian_kde）。使用 ind 指定用于 PDF 估计的评估点（点的 NumPy 数组，或具有等间距点的整数）。 |
| s.plot.line(color=None) | 创建折线图。使用 color 指定线条颜色。 |
| s.plot.pie() | 创建饼图。 |

表 14.1：Series 绘图方法

### 14.11 总结

在本章中，我们探讨了使用 Series 对象的基本绘图功能。我们展示了一部分在绘制数据框时能获得的功能。我们稍后会进一步探讨这一点。另外，请注意，因为绘图功能是构建在 Matplotlib 之上的，所以你可以使用 Matplotlib 来自定义图表。

### 14.12 练习

使用你选择的数据集：

- 1. 从一个数字列创建一个直方图。更改分箱大小。
- 2. 从一个数字列创建一个箱线图。
- 3. 从一个数字列创建一个核密度估计图。
- 4. 从一个数字列创建一个折线图。
- 5. 从一个分类列的频数计数创建一个条形图。
- 6. 从一个分类列的频数计数创建一个饼图。

# 第 15 章

## 分类操作

到目前为止，我们处理的都是数字和日期数据。另一种常见的数据形式是文本数据，文本数据的一个子集是分类数据。分类数据是具有重复性的文本数据。在本节中，我们将探讨如何使用 pandas 处理分类数据。

### 15.1 分类数据

分类是描述数据的标签。通常，存在重复的值，如果它们具有内在顺序，则称为 *有序* 值。一个例子是衬衫尺寸：小、中、大。没有顺序的值，如颜色，称为 *名义* 值。此外，你可以通过分箱将数字数据转换为类别。

我们将首先查看燃料经济性数据集中的分类值。*品牌* 列包含分类信息：

```python
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master/' \
...     'data/vehicles.csv.zip'
>>> df = pd.read_csv(url)
>>> make = df.make
>>> make
0            Alfa Romeo
1              Ferrari
2                Dodge
3                Dodge
4                Subaru
...
41139            Subaru
41140            Subaru
41141            Subaru
41142            Subaru
41143            Subaru
Name: make, Length: 41144, dtype: object
```

### 15.2 频数计数

我喜欢使用 `.value_counts` 方法来确定值的 *基数*。值的频率可以告诉你一个列是否是分类的。如果每个值都是唯一的或自由形式的文本，那么它就不是分类数据：



## 15. 类别型数据操作

```python
>>> make.value_counts()
Chevrolet        4003
Ford             3371
Dodge            2583
GMC              2494
Toyota           2071
                   ...
London Taxi          1
General Motors       1
E. P. Dutton, Inc.   1
RUF Automobile       1
JBA Motorcars, Inc.  1
Name: make, Length: 136, dtype: int64
```

我们也可以检查唯一项目的规模和数量来推断基数：

```python
>>> make.shape, make.nunique()
((41144,), 136)
```

### 15.3 类别型数据的好处

类别型数据的首要好处是它们占用更少的内存：

```python
>>> cat_make = make.astype('category')
>>> make.memory_usage(deep=True)
2606395
>>> cat_make.memory_usage(deep=True)
95888
```

另一个好处是，类别型计算在许多操作中可能更快。例如，我们仍然可以访问分类上的 `.str` 属性。让我们比较一下从字符串类型与类别类型创建大写结果的情况：

```python
>>> %%timeit
cat_make.str.upper()
1.41 ms ± 37.4 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
>>> %%timeit
make.str.upper()
11.5 ms ± 45.7 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

在这种情况下，使用类别型数据，相同的操作速度快了十倍。请注意，字符串操作不会返回类别型系列。

另外，请记住，我们之前展示的分箱函数 `pd.cut` 和 `pd.qcut`，会创建类别型结果。

### 15.4 转换为有序类别

如果我们想从品牌中创建一个有序类别（例如字母顺序），我们可以这样做：

```python
>>> make_type = pd.CategoricalDtype(
...     categories=sorted(make.unique()), ordered=True)
>>> ordered_make = make.astype(make_type)
>>> ordered_make
0         Alfa Romeo
1           Ferrari
2             Dodge
3             Dodge
4            Subaru
           ...
41139        Subaru
41140        Subaru
41141        Subaru
41142        Subaru
41143        Subaru
Name: make, Length: 41144, dtype: category
Categories (136, object): [AM General < ASC Incorporated < Acura
 < Alfa Romeo ... Volvo < Wallace Environmental < Yugo < smart]
```

有序类别型数据的好处在于，你可以为项目指定一个词法顺序。如果项目有一个顺序，你可以使用像最大值和最小值这样的归约操作（在那里你可以指定顺序，而不是使用字母顺序）：

```python
>>> ordered_make.max()
'smart'

>>> cat_make.max()
Traceback (most recent call last):
  ...
TypeError: Categorical is not ordered for operation max
you can use .as_ordered() to change the Categorical to an ordered one
```

你也可以根据这个顺序对系列进行排序：

```python
>>> ordered_make.sort_values()
20288        AM General
20289        AM General
369          AM General
358          AM General
19314        AM General
           ...
31289           smart
31290           smart
29605           smart
22974           smart
26882           smart
Name: make, Length: 41144, dtype: category
Categories (136, object): [AM General < ASC Incorporated < Acura <
       Alfa Romeo ... Volvo < Wallace Environmental < Yugo < smart]
```

### 15.5 `.cat` 访问器

此外，类别型系列的 `.cat` 属性上附有一些方法。如果你需要重命名类别，可以使用 `.rename_categories` 方法。你需要传入一个与当前类别长度相同的列表，或者一个将旧值映射到新值的字典。这里我们将使用这两种方法将类别转为小写：

```python
>>> cat_make.cat.rename_categories(
...     [c.lower() for c in cat_make.cat.categories])
0       alfa romeo
1           ferrari
2             dodge
3           dodge
4          subaru
          ...
41139      subaru
41140      subaru
41141      subaru
41142      subaru
41143      subaru
Name: make, Length: 41144, dtype: category
Categories (136, object): [am general, asc incorporated, acura, alfa
    romeo, ..., volvo, wallace environmental, yugo, smart]

>>> ordered_make.cat.rename_categories(
...     {c:c.lower() for c in ordered_make.cat.categories})
0      alfa romeo
1         ferrari
2           dodge
3           dodge
4          subaru
          ...
41139      subaru
41140      subaru
41141      subaru
41142      subaru
41143      subaru
Name: make, Length: 41144, dtype: category
Categories (136, object): [am general < asc incorporated < acura
    < alfa romeo ... volvo < wallace environmental < yugo < smart]
```

`.cat` 属性还允许你添加或删除类别，以及更改名义类别的顺序。

这里我们更改排序。之前 *smart* 是最大值，因为它被小写了。让我们忽略大小写进行排序：

```python
>>> ordered_make.cat.reorder_categories(
...     sorted(cat_make.cat.categories, key=str.lower))
0      Alfa Romeo
1         Ferrari
2           Dodge
3           Dodge
4          Subaru
          ...
41139      Subaru
41140      Subaru
41141      Subaru
41142      Subaru
41143      Subaru
Name: make, Length: 41144, dtype: category
Categories (136, object): ['Acura' < 'Alfa Romeo' ...
    'Volvo' < 'VPG' < 'Wallace Environmental' < 'Yugo']
```

### 15.6 类别型数据的陷阱

以下是使用类别型数据时需要注意的一些奇特之处。对类别型数据应用 `.value_counts` 方法或 `.groupby` 会使用所有类别，即使它们没有对应的值。在这个例子中，我们将查看前一百个条目并计算条目的频率。请注意，这会返回超过一百个结果，因为它包含了每一个类别！：

```python
>>> ordered_make.iloc[:100].value_counts()
Dodge                        17
Oldsmobile                    8
Ford                          8
Buick                         7
Mazda                         5
...
Panos                         0
Panoz Auto-Development        0
Panther Car Company Limited   0
Peugeot                       0
AM General                    0
Name: make, Length: 136, dtype: int64
```

类似地，使用 `.groupby` 方法也会使用所有类别（当我们按数据框中的两个类别分组并得到组合爆炸时，这甚至是一个更大的问题）：

```python
>>> (cat_make
...    .iloc[:100]
...    .groupby(cat_make.iloc[:100])
...    .first()
...    )
make
AM General                              NaN
ASC Incorporated                       NaN
Acura                                   NaN
Alfa Romeo                       Alfa Romeo
American Motors Corporation            NaN
...
Volkswagen                       Volkswagen
Volvo                                Volvo
Wallace Environmental                   NaN
Yugo                                     NaN
smart                                    NaN
Name: make, Length: 136, dtype: category
Categories (136, object): ['AM General', 'ASC Incorporated', ...
                          'Wallace Environmental', 'Yugo', 'smart']
```

将其与仅来自字符串系列的结果进行比较：

```python
>>> (make
...    .iloc[:100]
...    .groupby(make.iloc[:100])
...    .first()
...    )
make
Alfa Romeo                       Alfa Romeo
Audi                                Audi
BMW                                  BMW
Buick                             Buick
CX Automotive                  CX Automotive
...
Rolls-Royce                   Rolls-Royce
Subaru                            Subaru
Toyota                            Toyota
Volkswagen                      Volkswagen
Volvo                 Volvo
Name: make, Length: 25, dtype: object
```

`.groupby` 有一个可选参数 `observed`，可以告诉它只包含有值的结果：

```python
>>> (cat_make
...     .iloc[:100]
...     .groupby(cat_make.iloc[:100], observed=True)
...     .first()
... )
make
Alfa Romeo      Alfa Romeo
Ferrari         Ferrari
Dodge           Dodge
Subaru          Subaru
Toyota          Toyota
...
Mazda           Mazda
Oldsmobile      Oldsmobile
Plymouth        Plymouth
Pontiac         Pontiac
Rolls-Royce     Rolls-Royce
Name: make, Length: 25, dtype: object
```

另外，请注意，使用 `.iloc` 拉出单个值会返回一个标量，但如果你传入一个列表，即使它是一个值，也会返回一个类别型数据：

```python
>>> ordered_make.iloc[0]
'Alfa Romeo'

>>> ordered_make.iloc[[0]]
0    Alfa Romeo
Name: make, dtype: category
Categories (136, object): [AM General < ASC Incorporated < Acura < Alfa Romeo ... Volvo < Wallace Environmental < Yugo < smart]
```

### 15.7 泛化

在操作方法章节中，我们在探索 `.where` 方法时讨论了泛化类别。这里值得重复类似的代码，因为我发现我经常想要限制类别值的数量：

```python
>>> def generalize_topn(ser, n=5, other='Other'):
...     topn = ser.value_counts().index[:n]
...     if isinstance(ser.dtype, pd.CategoricalDtype):
...         ser = ser.cat.set_categories(
...             topn.set_categories(list(topn)+[other]))
...     return ser.where(ser.isin(topn), other)

>>> cat_make.pipe(generalize_topn, n=20, other='NA')
0                  NA
1                  NA
2               Dodge
3               Dodge
4              Subaru
...
41139           Subaru
```



## 15. 类别操作

我喜欢做的另一个概括是分层的。假设我想从制造国提取国家信息，但我只想要美国和德国的类别，并想将其他所有内容标记为“其他”：

```python
>>> def generalize_mapping(ser, mapping, default):
...     seen = None
...     res = ser.astype(str)
...     for old, new in mapping.items():
...         mask = ser.str.contains(old)
...         if seen is None:
...             seen = mask
...         else:
...             seen |= mask
...         res = res.where(~mask, new)
...     res = res.where(seen, default)
...     return res.astype('category')

>>> generalize_mapping(cat_make, {'Ford': 'US', 'Tesla': 'US',
...     'Chevrolet': 'US', 'Dodge': 'US',
...     'Oldsmobile': 'US', 'Plymouth': 'US',
...     'BMW': 'German'}, 'Other')
```

```
0      Other
1      Other
2        US
3        US
4      Other
...
41139  Other
41140  Other
41141  Other
41142  Other
41143  Other
Name: make, Length: 41144, dtype: category
Categories (3, object): ['German', 'Other', 'US']
```

| 方法 | 描述 |
| :--- | :--- |
| `.astype(dtype)` | 返回一个转换为类别的序列。对于无序类别，将 dtype 设置为 'category'；对于有序类别，设置为 CategoricalDType。 |
| `pd.CategoricalDType(categories, ordered=False)` | 创建类别类型。将 categories 设置为类别列表。 |
| `pd.cut(x, bins, right=True, labels=None, retbins=False, precision=3, include_lowest=False, duplicates='raise', ordered=True)` | 将 x（一个序列）中的值分箱。如果 bins 是一个整数，则使用等宽分箱。如果 bins 是一个数字列表（定义最小和最大位置），则使用这些数字作为边界。right 定义右边界是开区间还是闭区间。labels 允许我们指定分箱的名称。超出范围的值将是缺失值。 |
| `pd.qcut(x, q, labels=None, retbins=False, precision=3, duplicates='raise')` | 将 x（一个序列）中的值分入 q 个大小相等的分箱中（例如，十分位数用 10，四分位数用 4）。或者，我们可以传入一个分位数边界的列表。超出范围的值将是缺失值。 |
| `.cat.add_categories(new_categories)` | 返回一个添加了新类别的序列。如果是有序类别，新值将被添加到末尾（最高位）。 |
| `.cat.as_ordered()` | 将类别序列转换为有序序列。使用 `.reorder_categories` 或 `CategoricalDtype` 来指定顺序。 |
| `.cat.categories` | 一个属性，包含类别的索引。 |
| `.cat.codes` | 一个属性，包含一个带有类别代码的序列（类别索引）。 |
| `.cat.ordered` | 一个布尔属性，指示序列是否有序。 |
| `.cat.remove_categories(removals)` | 返回一个删除了类别的序列（替换为 NaN）。 |
| `.cat.remove_unused_categories()` | 返回一个删除了未使用类别的序列。 |
| `.cat.rename_categories(new_categories)` | 返回一个类别被替换为列表（使用新值）或字典（将旧值映射到新值）的序列。 |
| `.cat.reorder_categories(new_categories)` | 返回一个类别被替换为列表的序列。 |
| `.cat.set_categories(new_categories, ordered=False, rename=False)` | 返回一个类别被替换为列表的序列。 |

**表 15.1：** 类别属性和方法

### 15.8 总结

如果你正在处理文本数据，值得考虑将文本数据转换为类别数据是否有意义。这样做可以节省大量内存并加速许多操作。类别序列有一个 `.cat` 属性，允许你操作类别。

### 15.9 练习

使用你选择的数据集：

- 1. 将一个文本列转换为类别列。你节省了多少内存？
- 2. 通过分箱（`pd.cut`）将一个数值列转换为类别列。你节省了多少内存？
- 3. 使用 `generalize_topn` 函数来限制你列中的类别数量。你节省了多少内存？

## 第16章 数据框

在 pandas 中，一维 Series 的二维对应物是 DataFrame。如果我们想理解这种数据结构，了解它的构造方式会很有帮助。本章将介绍数据框。

### 16.1 数据库和电子表格类比

如果你将数据框视为面向行的，那么其接口会感觉不对。许多表格数据结构是面向行的。这也许是因为电子表格和 CSV 文件是逐行处理的。也许是因为许多 OLTP 数据库开箱即用就是面向行的。而 DataFrame 通常用于分析目的，将其视为面向列的更容易理解，其中每一列都是一个 Series。

> **注意**
>
> 实际上，许多高度优化的分析数据库（那些用于 OLAP 多维数据集的数据库）也是面向列的。以列式方式布局数据可以提高性能并需要更少的资源。单一类型的列可以轻松压缩。对一列进行分析只需加载该列，而面向行的数据库则需要读取整个数据库才能访问完整的一列。

### 16.2 一个简单的 Python 版本

下面是一个简单的尝试，旨在创建一个面向列的表格化 Python 数据结构。它有一个基于 0 的整数索引，但这并非必需，索引也可以是基于字符串的。每一列类似于之前开发的类 Series 结构：

```python
>>> df = {
...     'index':[0,1,2],
...     'cols': [
...       { 'name':'growth',
...         'data':[.5, .7, 1.2] },
```

$^{9}$ *OLTP*（联机事务处理）数据库的特点是用于事务性数据。银行账户就是一个例子，其中数据完整性至关重要，但可能需要多个用户并发访问。与之相反，*OLAP*（联机分析处理）则为复杂查询和聚合进行了优化。通常，报告系统使用这类数据库，它们可能以非规范化的形式存储数据以加快访问速度。

```python
>>> df = [{
...     'name': 'Name',
...     'data': ['Paul', 'George', 'Ringo']
... }]
```

行通过索引访问，列可以通过列名访问。以下是访问行和列的简单函数：

```python
>>> def get_row(df, idx):
...     results = []
...     value_idx = df['index'].index(idx)
...     for col in df['cols']:
...         results.append(col['data'][value_idx])
...     return results

>>> get_row(df, 1)
[0.7, 'George']

>>> def get_col(df, name):
...     for col in df['cols']:
...         if col['name'] == name:
...             return col['data']

>>> get_col(df, 'Name')
['Paul', 'George', 'Ringo']
```

### 16.3 数据框

使用 pandas 的 DataFrame 对象，可以像这样创建之前的数据结构：

```python
>>> import pandas as pd
>>> df = pd.DataFrame({
...     'growth': [.5, .7, 1.2],
...     'Name': ['Paul', 'George', 'Ringo'] })

>>> df
   growth   Name
0     0.5   Paul
1     0.7  George
2     1.2   Ringo
```

最左边的值，0、1 和 2，是索引。有两列，*growth* 和 *Name*。这个数据结构（就像一个 Series）有数百个属性和方法。我们将在下面重点介绍其中许多主要功能。

我们可以通过基于位置的索引方式之一，使用 `.iloc` 属性来访问一行：

```python
>>> df.iloc[2]
growth        1.2
Name       Ringo
Name: 2, dtype: object
```

列也可以通过多种方法访问。一种是直接通过列名对对象进行索引：

```python
>>> df['Name']
0      Paul
1    George
2     Ringo

Name: Name, dtype: object
```

注意列的类型是一个 pandas Series 实例。任何可以应用于 Series 的操作也可以应用于列：

```python
>>> type(df['Name'])
<class 'pandas.core.series.Series'>

>>> df['Name'].str.lower()
0       paul
1     george
2      ringo
Name: Name, dtype: object
```

> 注意
>
> DataFrame 重写了 `__getattr__`，允许将列作为属性访问。这通常可以正常工作，但如果列名与现有方法或属性冲突，则会失败。如果列名不是有效的属性名称（例如包含空格的列名），它也会失败：
>
> ```python
> >>> df.Name
> 0       Paul
> 1     George
> 2      Ringo
> Name: Name, dtype: object
> ```
>
> 你会发现许多人建议永远不要使用属性访问来提取列，他们更喜欢使用索引查找。虽然索引查找即使对于没有正确 Python 属性名称（字母数字或下划线）的列也能工作，但我发现我经常在使用 Jupyter 时使用属性访问！为什么呢？因为使用属性访问时，制表符补全效果更好。（我也倾向于将列名清理为无冲突的 Python 属性名称。）

以上内容应该为为什么如此详细地介绍 Series 提供了线索。当需要列操作时，通常会涉及 Series 方法。此外，两种数据结构中的索引行为是相同的。



## 16. 数据框

### 16.4 构造

数据框可以从多种类型的输入创建：

-   列（字典的列表）
-   行（字典的列表）
-   CSV 文件（pd.read_csv）
-   NumPy ndarray 数组
-   其他：SQL、HDF5、arrow 等

之前创建 df 的示例展示了如何从列创建数据框。下面是一个从行创建数据框的示例：

```
>>> pd.DataFrame([
...     {'growth':.5, 'Name':'Paul'},
...     {'growth':.7, 'Name':'George'},
...     {'growth':1.2, 'Name':'Ringo'}])
  Name  growth
0  Paul      0.5
1  George     0.7
2  Ringo      1.2
```

类似地，下面是一个从 CSV 文件加载此数据的示例（我将使用 StringIO 模拟一个文件）：

```
>>> from io import StringIO
>>> csv_file = StringIO("""growth,Name
... .5,Paul
... .7,George
... 1.2,Ringo""")

>>> pd.read_csv(csv_file)
  growth   Name
0    0.5   Paul
1    0.7  George
2    1.2   Ringo
```

`pd.read_csv` 函数力求智能处理其输入。如果你传入一个 URL，它会下载该文件。如果文件扩展名以 `.xz`、`.bz2` 或 `.zip` 结尾，它会自动解压文件（你可以提供 `compression='bz2'` 参数来显式强制解压具有不同扩展名的文件）。

解析 CSV 文件后，pandas 会尽力为每列分配一个类型。“尽力”意味着如果该列是整数且没有缺失值，它会将数值转换为 `int64`。其他数值列则转换为 `float64`（如果它们有小数位或存在缺失值）。如果存在非数值，pandas 将使用 `object` 类型。通常 `object` 意味着该列包含字符串类型的数据，但也可能是混合类型的列，其中包含字符串数据和以浮点数形式存储的 `nan` 值。

`pd.read_csv` 函数的一个参数是 `dtypes`。它接受一个将列名映射到类型的字典。你可以使用下面列出的类型：

| 类型 | 描述 |
|---|---|
| float64 | 浮点数。可以指定不同的大小，例如：float16、float32 或 float64。 |
| int64 | 整数。可以在前面加 `u` 表示无符号整数。可以指定大小，例如：int8、int16、int32 或 int64。不支持缺失值。 |
| Int64 | 可空整数。支持整数列中的 `<NA>`。可以在前面加 `U` 表示无符号整数。可以指定大小，例如：Int16、Int32 或 Int64。 |
| datetime64[ns] | 日期时间类型 |
| datetime64[ns, tz] | 带时区的日期时间类型 |
| timedelta[ns] | 日期时间差 |
| category | 用于指定分类列 |
| object | 用于其他列，例如字符串或 Python 对象 |
| string | 用于文本数据。支持 `<NA>` 表示缺失值。 |

图 16.2：pandas 中的数据类型

> **提示**
> 话虽如此，根据我的经验，使用 `dtype` 参数时，更简单的方法是在数据加载到数据框后转换许多类型。我会将每一列作为 Series 来处理，并在那时使用 `.astype` 方法或某个 `to_*` 函数。

数据框也可以从 NumPy 数组实例化。列名需要作为 `columns` 参数传递给构造函数：

```
>>> import numpy as np
>>> np.random.seed(42)
>>> pd.DataFrame(np.random.randn(10,3),
...     columns=['a', 'b', 'c'])
          a         b         c
0  0.496714 -0.138264  0.647689
1  1.523030 -0.234153 -0.234137
2  1.579213  0.767435 -0.469474
3  0.542560 -0.463418 -0.465730
4  0.241962 -1.913280 -1.724918
5 -0.562288 -1.012831  0.314247
6 -0.908024 -1.412304  1.465649
7 -0.225776  0.067528 -1.424748
8 -0.544383  0.110923 -1.150994
9  0.375698 -0.600639 -0.291694
```

### 16.5 数据框的轴

与 Series 只有一个轴不同，数据框有两个轴。它们通常被称为轴 0 和 1，或“索引”（或“行”）轴和“列”轴：

```
>>> df.axes
[RangeIndex(start=0, stop=3, step=1),
 Index(['growth', 'Name'], dtype='object')]
```

例如，我们可以使用标签 0 和 1 来计算数据框沿索引或沿列的总和：

```
>>> df.sum(axis=0)
growth 2.4
Name PaulGeorgeRingo
dtype: object

>>> df.sum(axis=1)
0 0.5
1 0.7
2 1.2
dtype: float64
```

我们也可以明确写出轴名称。这是我偏好的方法，因为它更易读：

```
>>> df.sum(axis='index')
growth 2.4
Name PaulGeorgeRingo
dtype: object

>>> df.sum(axis='columns')
0 0.5
1 0.7
2 1.2
dtype: float64
```

由于许多操作接受 `axis` 参数，因此记住 0 是索引、1 是列非常重要：

```
>>> df.axes[0]
RangeIndex(start=0, stop=3, step=1)

>>> df.axes[1]
Index(['growth', 'Name'], dtype='object')
```

> **提示**
> 这里有一个帮助记忆哪个是 0 轴、哪个是 1 轴的窍门。回想一下 Series。它和 DataFrame 一样，有一个索引。*轴 0 是沿着索引方向*。一个有助于记忆的助记法是数字 1 看起来像一列（轴 1 是跨越列）：

```
>>> df = pd.DataFrame({'Score1': [None, None],
... 'Score2': [85, 90]})
>>> df
 Score1 Score2
0 None 85
1 None 90
```

如果我们想对每列求和，那么我们沿着索引或行轴（axis=0）向下求和：
```
>>> df.apply(np.sum, axis=0)
Score1 0
Score2 175
dtype: int64
```

如果要沿着每行求和，我们跨越列轴（axis=1）求和：
```
>>> df.apply(np.sum, axis=1)
0 85
1 90
dtype: int64
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_160_0.png)

图 16.3：展示轴 0 和轴 1 关系的图。注意，当操作沿着轴 0 应用时，它是沿着列向下应用的。同样，沿着轴 1 的操作是在行中的值上横向操作。

表 16.1：数据框创建

| 代码 | 描述 |
|---|---|
| pd.DataFrame(data=None, index=None, columns=None) | 从标量、序列、字典、ndarray 或数据框创建数据框。 |
| .axes | 索引和列的元组。 |

### 16.6 总结

在本章中，我们介绍了一种类似于 pandas 数据框实现的 Python 数据结构。它阐明了数据框的索引和列式特性。然后我们查看了数据框的主要组成部分，以及列实际上就是 Series 对象。我们看到了构造数据框的各种方法。最后，我们了解了数据框的两个轴。

在接下来的章节中，我们将更深入地探讨并观察数据框的实际应用。

### 16.7 练习

1.  创建一个数据框，包含你同事的名字、他们的年龄（或估计值）和他们的职位。
2.  将 name 列的值首字母大写。
3.  计算 age 列的值总和。

## 第 17 章

### 与 Series 和 DataFrame 的相似之处

我们已经花了本书很大一部分篇幅来介绍 Series，同时大部分忽略了你将经常使用的另一个 pandas 类：DataFrame。不用担心！我们关于 Series 对象讨论的很多内容都直接适用于数据框。

在接下来的几章中，我们将在深入探讨数据框的独特功能之前，先探讨这两个类之间的相似之处。

我们将探讨来自锡耶纳学院 2018 年民调的一个数据集。该数据包含了对美国总统在各种属性上的排名。

当我其中一个孩子向我展示了基于此数据制作的可视化图表时，我了解到了这个数据集。我将先提取原始数据并展示如何重建该可视化图表。然后，我们将使用总统数据来演示数据框的更多功能。

### 17.1 获取数据

维基百科上有来自锡耶纳学院的数据¹⁰。我使用以下命令抓取了数据。（鉴于维基百科随时可能更改，无法保证此代码对你仍然有效。）：

```
url = 'https://en.wikipedia.org/wiki/'\
    'Historical_rankings_of_presidents_of_the_United_States'
pres_dfs = pd.read_html(url)
df = pres_dfs[-4]
```

加载数据后，我移除了一些行（第一行和最后一行），将“Political Party”列重命名为“Party”，然后将其转换为分类列类型：

```
(df
 .iloc[1:-1]
 .rename(columns={'Political party': 'Party'})
 .assign(Party=lambda df_:df_
         .Party
         .str.replace(r'\[.*\]', '')
         .astype('category'))
)
```

以下是列名及其相关说明：

-   Bg = Background

¹⁰https://en.wikipedia.org/wiki/Historical_rankings_of_presidents_of_the_United_States



## 17. 与 Series 和 DataFrame 的相似之处

- Im = 想象力
- Int = 正直度
- IQ = 智商
- L = 运气
- WR = 冒险意愿
- AC = 妥协能力
- EAb = 执行能力
- LA = 领导能力
- CAb = 沟通能力
- OA = 综合能力
- PL = 政党领导力
- RC = 与国会的关系
- CAp = 法院任命
- HE = 经济处理
- EAp = 行政任命
- DA = 国内政绩
- FPA = 外交政策成就
- AM = 避免重大失误
- EV = 专家观点
- O = 综合排名

至此，我已导出数据并将其保存为CSV文件（以避免未来维基百科可能发生的数据变更）。你可以从我的GitHub账户加载这些数据：

```python
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     'siena2018-pres.csv'
>>> df = pd.read_csv(url, index_col=0)

>>> df
```

总统 | 政党 | Bg | ... | AM | EV | O
--- | --- | --- | --- | --- | --- | ---
乔治·华盛顿 | 独立 | 7 | ... | 1 | 2 | 1
约翰·亚当斯 | 联邦党 | 3 | ... | 16 | 10 | 14
托马斯·杰斐逊 | 民主共和党 | 2 | ... | 7 | 5 | 5
詹姆斯·麦迪逊 | 民主共和党 | 4 | ... | 11 | 8 | 7
詹姆斯·门罗 | 民主共和党 | 9 | ... | 6 | 9 | 8
... | ... | ... | ... | ... | ... | ...
乔治·H·W·布什 | 共和党 | 10 | ... | 17 | 21 | 21
42 比尔·克林顿 | 民主党 | 21 | ... | 30 | 14 | 15
43 乔治·W·布什 | 共和党 | 17 | ... | 36 | 34 | 33
44 巴拉克·奥巴马 | 民主党 | 24 | ... | 10 | 11 | 17
45 唐纳德·特朗普 | 共和党 | 43 | ... | 41 | 42 | 42

[44 行 x 23 列]

请注意，从CSV加载数据时，我们会丢失pandas的高级类型，因此我需要重新设置这些类型：

```python
>>> df.dtypes
President    object
Party        object
Bg           int64
Im           int64
Int          int64
...
DA           int64
FPA          int64
AM           int64
EV           int64
O            int64
Length: 23, dtype: object
```

下面是一个名为 `tweak_siena_pres` 的函数，用于清理这些数据：

```python
>>> def tweak_siena_pres(df):
...     def int64_to_uint8(df_):
...         cols = df_.select_dtypes('int64')
...         return (df_
...                 .astype({col:'uint8' for col in cols}))
...
...     return (df
...     .rename(columns={'Seq.':'Seq'})     # 1
...     .rename(columns={k:v.replace(' ', '_') for k,v in
...       {'Bg': 'Background',
...       'PL': 'Party leadership', 'CAb': 'Communication ability',
...       'RC': 'Relations with Congress', 'CAp': 'Court appointments',
...       'HE': 'Handling of economy', 'L': 'Luck',
...       'AC': 'Ability to compromise', 'WR': 'Willing to take risks',
...       'EAp': 'Executive appointments', 'OA': 'Overall ability',
...       'Im': 'Imagination', 'DA': 'Domestic accomplishments',
...       'Int': 'Integrity', 'EAb': 'Executive ability',
...       'FPA': 'Foreign policy accomplishments',
...       'LA': 'Leadership ability',
...       'IQ': 'Intelligence', 'AM': 'Avoid crucial mistakes',
...       'EV': "Experts' view", 'O': 'Overall'}.items()})
...     .astype({'Party':'category'})  # 2
...     .pipe(int64_to_uint8)  # 3
...     .assign(Average_rank=lambda df_:(df_.select_dtypes('uint8') # 4
...             .sum(axis=1).rank(method='dense').astype('uint8')),
...             Quartile=lambda df_:pd.qcut(df_.Average_rank, 4,
...             labels='1st 2nd 3rd 4th'.split())
...     )
...     )
```

我们将在后续章节详细介绍 `tweak_siena_pres` 函数中展示的所有功能。这里我将简要解释一下链式操作。

## 创建一个 tweak_ 函数

|  | 观测日期 | 降水量 | 降雪量 | 观测温度 |
|---|---|---|---|---|
| 0 | 1980/01/01 | 0.1 | 1 | 25 |
| 1 | 1980/01/02 | T | 0 | 18 |

*字符串列*
*字符串列（包含 "T"）*

`.assign` 方法中的 lambda 函数接收的是中间数据框！

```python
def tweak_snow(df_):
    return (df_
            .rename(columns=lambda c: c.lower().replace(' ', '_').replace('.', ''))
            .assign(obs_date=lambda df2: pd.to_datetime(df2.obs_date),
                    precip=df_['Precip.'].replace('T', 0).astype(float)))
```

|  | obs_date | precip | snowfall | t_obs |
|---|---|---|---|---|
| 0 | 1980-01-01 | 0.10 | 1 | 25 |
| 1 | 1980-01-02 | 0.00 | 0 | 18 |

图 17.1：一个调整函数在使用 Jupyter 时，对于保持数据整理性和合理性非常有用。

第一个 `.rename` 调用（#1）去除了名为 *Seq.* 的列中的句点。下一个 `.rename` 调用使用字典推导式将简短的列名替换为更长的名称，同时将空格替换为下划线。`.astype` 调用（#2）将 *Party* 列的类型设置为分类（category）。生成的数据框通过 `.pipe` 调用（#3）传递给 `int64_to_uint8` 函数。这会将所有 `int64` 列转换为无符号8位整数列（因为所有数值都小于44，我们可以用更小的类型存储这些信息）。最后的 `.assign` 调用创建了一个 *Average_rank* 列，方法是计算一行所有数值的总和，然后对结果值进行*密集*排序。它还创建了一个 *Quartile* 列，通过将 *Average_rank* 列划分为四个分箱来实现。

> **注意**

你将在本书后面看到许多“调整”函数的例子。这是我喜欢遵循的一种模式。在我的 Jupyter 笔记本顶部，我会将原始数据加载到一个数据框中。然后在下一个单元格中，我会创建一个调整函数（通常用这种链式风格编写），该函数接受原始数据并返回一个清理好的数据集。

这样做有几个好处。如果你使用 Jupyter 有一段时间了，你就会知道你的笔记本可能会变得难以管理，它有许多单元格，而且在工作时你可能以任意顺序执行了它们。当你回到笔记本时，可能很难恢复到数据处于所需形式的状态。如果你遵循这种模式，就可以轻松地打开笔记本，加载原始数据，然后在下一个单元格中清理它。

将代码编写为函数的另一个优点是，你可以将其提取出来并在生产代码中利用它。

我强烈建议你开始在笔记本中采用这种实践，这将大大改善你的数据工作流程。

有了这些清理后的数据，我们可以将其与 Seaborn 库结合来可视化数据。我们将用 Seaborn 制作热力图，然后右对齐标签，旋转它们，并为绘图添加标题：

```python
>>> import matplotlib.pyplot as plt
>>> import seaborn as sns
>>> fig, ax = plt.subplots(figsize=(10,10), dpi=600)
>>> g = sns.heatmap((tweak_siena_pres(df)
...     .set_index('President')
...     .iloc[:,2:-1]
...     ),annot=True, cmap='viridis', ax=ax)
>>> g.set_xticklabels(g.get_xticklabels(), rotation=45, fontsize=8,
...     ha='right')
>>> _ = plt.title('Presidential Ranking')
>>> fig.savefig('img/pandas2/20-pres.png', bbox_inches='tight')
```

但本章的目的不是研究可视化，而是要看到你可以用 Series 做的大多数事情，同样可以用 DataFrame 来做。让我们开始比较。

### 17.2 查看数据

DataFrame 具有 `.head` 和 `.tail` 方法，用于查看数据的前几行或后几行。我也喜欢使用 `.sample`，因为我的经验是，数据的前几行通常不代表整体数据。顶部的行可能缺少一些条目或只是测试数据：

```python
>>> pres = tweak_siena_pres(df)
>>> pres.head(3)
           总统           政党 ...  Average_rank  Quartile
Seq.                                                    ...
1    乔治·华盛顿    独立 ...             1        1st
2          约翰·亚当斯      联邦党 ...            13        2nd
3    托马斯·杰斐逊  民主共和党 ...      5        1st

[3 行 x 25 列]

>>> pres.sample(3)
           总统          政党 ...  Average_rank  Quartile
Seq.                                                     ...
18    尤利西斯·S·格兰特    共和党 ...            24        3rd
36  林登·B·约翰逊      民主党 ...            16        2nd
21  切斯特·A·阿瑟    共和党 ...            34        4th

[3 行 x 25 列]
```

| 方法 | 描述 |
| :--- | :--- |
| .head(n=5) | 返回包含前 n 行数据的数据框。 |
| .tail(n=5) | 返回包含后 n 行数据的数据框。 |
| s.sample(n=None, frac=None, replace=False, weights=None, random_state=None, axis=None) | 返回包含 n 个随机条目的数据框。也可以通过 frac 指定比例（如果 frac > 1，可以指定 replace=True）。 |

表 17.1：数据框查看方法



## 17. 与 Series 和 DataFrame 的相似之处

![](img/45632ceba5f37f31e6cc5c395788bbc9_167_0.png)

### 17.3 总结

本章演示了如何从维基百科加载数据，然后清理数据，创建一个“调整”函数。如果你遵循这种创建函数来清理数据的模式，在使用 pandas 时会让你的生活轻松很多。

### 17.4 练习

使用你选择的表格数据集：

- 1. 根据数据创建一个 dataframe。
- 2. 查看数据的前 20 行。
- 3. 从你的数据中采样 30 行。

## 第 18 章：DataFrame 中的数学方法

我们已经看到可以在 pandas 的 Series 对象上执行数学运算。在本章中，我们将展示也可以对 dataframe 进行数学运算。

我们将首先查看基本的数学运算。我们将使用清理过的数据版本：

```python
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     'siena2018-pres.csv'
>>> df = pd.read_csv(url, index_col=0)
>>> pres = tweak_siena_pres(df)
```

### 18.1 索引对齐

我们可以对 dataframe 执行数学运算。有像 `.add` 和 `.div` 这样的数学方法，我们也有双下方法（dunder methods），允许我们使用像 `+`、`-`、`/` 和 `*` 这样的运算符。
请注意，当我们执行数学运算时，索引会*对齐*。为了演示对齐，我将把索引值为 0-2 行和索引位置为 0-3 列的值相加，然后与索引值为 1-5 行和 0-4 列的值相加：

```python
>>> scores = (pres
...   .loc[:, 'Background':'Average_rank']
... )
>>> scores
```

```
      Background Imagination  ...  Overall  Average_rank
Seq.                                                      
1               7            7  ...        1             1
2               3           13  ...       14            13
3               2            2  ...        5             5
4               4            6  ...        7             7
5               9           14  ...        8             8
...           ...          ...  ...      ...           ...
41             18           27  ...       21            21
42             21           12  ...       15            15
43             17           29  ...       33            33
44             24           11  ...       17            17
45             43           40  ...       42            42

[44 rows x 22 columns]
```

我们将提取数据的两个部分：

```python
>>> s1 = scores.iloc[:3, :4]
>>> s1
      Background  Imagination  Integrity  Intelligence
Seq.
1               7            7          1            10
2               3           13          4             4
3               2            2         14             1
```

```python
>>> s2 = scores.iloc[1:6, :5]
>>> s2
      Background  Imagination  Integrity  Intelligence  Luck
Seq.
2               3           13          4             4   24
3               2            2         14             1    8
4               4            6          7             3   16
5               9           14         11            18    6
6               1            9          6             5   29
```

现在让我们将它们相加。

```python
>>> s1 + s2
      Background  Imagination  Integrity  Intelligence  Luck
Seq.
1             NaN          NaN        NaN           NaN  NaN
2             6.0         26.0        8.0           8.0  NaN
3             4.0          4.0       28.0           2.0  NaN
4             NaN          NaN        NaN           NaN  NaN
5             NaN          NaN        NaN           NaN  NaN
6             NaN          NaN        NaN           NaN  NaN
```

只有重叠的行（第 2 和第 3 行）和列（从 *Background* 到 *Intelligence*）会被加在一起。其他值都是缺失的！

### 18.2 重复的索引条目

如果你有重复的索引值，左侧 dataframe 中的每个索引值都会与右侧 dataframe 中的索引匹配。在执行对齐索引的操作之前，你应该注意是否有重复的索引值。

让我们添加一个在索引中有重复值的 dataframe（通过将 dataframe 与其自身连接创建）：

```python
>>> scores.iloc[:3, :4] + pd.concat([scores.iloc[1:6, :5]]*2)
      Background  Imagination  Integrity  Intelligence  Luck
Seq.
1             NaN          NaN        NaN           NaN  NaN
2             6.0         26.0        8.0           8.0  NaN
2             6.0         26.0        8.0           8.0  NaN
3             4.0          4.0       28.0           2.0  NaN
3             4.0          4.0       28.0           2.0  NaN
...           ...          ...        ...           ...  ...
4             NaN          NaN        NaN           NaN  NaN
5             NaN          NaN        NaN           NaN  NaN
5             NaN          NaN        NaN           NaN  NaN
6             NaN          NaN        NaN           NaN  NaN
6             NaN          NaN        NaN           NaN  NaN

[11 rows x 5 columns]
```

```python
>>> pd.concat([scores.iloc[1:6, :5]]*2).index.duplicated().any()
True
```

| 方法 | 描述 |
|---|---|
| `.add(other, axis='columns', level=None, fill_value=None)` | 将 other 沿轴加到 dataframe 上。与运算符不同，可以指定 `fill_value`。 |
| `.sub(other, axis='columns', level=None, fill_value=None)` | 从 dataframe 中沿轴减去 other。与运算符不同，可以指定 `fill_value`。 |
| `.mul(other, axis='columns', level=None, fill_value=None)` | 将 other 与 dataframe 沿轴相乘。与运算符不同，可以指定 `fill_value`。 |
| `.div(other, axis='columns', level=None, fill_value=None)` | 将 dataframe 沿轴除以 other。与运算符不同，可以指定 `fill_value`。 |
| `.truediv(other, axis='columns', level=None, fill_value=None)` | 与 `.div` 相同。 |
| `.floordiv(other, axis='columns', level=None, fill_value=None)` | 将 dataframe 沿轴整除 other。与运算符不同，可以指定 `fill_value`。 |
| `.mod(other, axis='columns', level=None, fill_value=None)` | 沿轴对 other 执行取模运算。与运算符不同，可以指定 `fill_value`。 |
| `.pow(other, axis='columns', level=None, fill_value=None)` | 沿轴进行 other 次幂运算。与运算符不同，可以指定 `fill_value`。 |

表 18.1：DataFrame 数学方法

### 18.3 总结

在本章中，我们演示了在 dataframe 上的数学运算。我通常对 series 执行数学运算，但在 dataframe 中拥有此功能也不错。我们还演示了索引对齐。

### 18.4 练习

使用你选择的表格数据集：

- 1. 根据数据创建一个 dataframe 并将其与自身相加。
- 2. 根据数据创建一个 dataframe 并将其乘以二。
- 3. 之前练习的结果是否等效？

## 第 19 章：循环和聚合

通常我们希望对 dataframe 中的项目应用操作。我们可能希望使用循环、`.apply` 方法或聚合方法来做到这一点。

### 19.1 For 循环

你可以对 dataframe 使用 for 循环，尽管在进行数值操作时通常要避免使用 for 循环。当我在 pandas 代码中看到 for 循环时，这意味着这是一个缓慢的操作，你无法利用可以加速许多操作的向量化。然而，有时 for 循环是合适的（我在给图表贴标签时会使用它们）。
如果你需要遍历一个 dataframe，这里有三种方法可以做到。`.iteritems` 方法给你一个包含列名和列（一个 series）的元组。`.iterrows` 方法给你一个包含索引值和行（转换为 series）的元组。最后，`.itertuples` 方法给你一个表示为命名元组的行（索引在位置 0）：

```python
>>> # iteration over columns (col_name, series) tuple
>>> for col_name, col in pres.iteritems():
...     print(col_name, type(col))
...     break
Seq <class 'pandas.core.series.Series'>
```

```python
>>> # iteration over rows (index, row(as a series)) tuple
>>> for idx, row in pres.iterrows():
...     print(idx, type(row))
...     break
1 <class 'pandas.core.series.Series'>
```

```python
>>> # iteration over rows as namedtuple (index as first item)
>>> for tup in pres.itertuples():
...     print(tup[0], tup.Party)
...     break
1 Independent
```

### 19.2 聚合

series 中的聚合也适用于 dataframe。你需要记住，dataframe 有两个维度。这意味着你可以跨两个维度进行聚合。所以你可以沿轴 0（索引）或轴 1（列）求和。在这个例子中，我们将计算



## 19. 循环与聚合

计算每一行的平均值。我们将使用 `.loc` 来提取数值列，然后沿列求和，再将结果除以列的长度：

```
>>> scores = (pres
...     .loc[:, 'Background':'Average_rank']
... )
>>> scores.sum(axis='columns') / len(scores.columns)
Seq.
1      3.681818
2     14.454545
3      6.545455
4      9.636364
5     10.454545
...
41    20.818182
42    14.636364
43    30.363636
44    15.818182
45    39.772727
Length: 44, dtype: float64
```

（注意，我们也可以使用 `.mean(axis=1)` 来完成上述操作。）

我们可以使用 `.agg` 方法进行多个聚合操作。下面，我们将统计每列的非缺失值数量、每列的条目数（包括缺失值）、每列的总和，并运行一个自定义聚合（该聚合仅返回索引 1 的值）：

```
>>> pres.agg(['count', 'size', 'sum', lambda col: col.loc[1]])
        Seq ... Quartile
count     44 ...      44
size      44 ...      44
sum  12345678910111213141516171819202122/2423252627... ...      NaN
<lambda>   1 ...      1st
[4 rows x 26 columns]
```

我们可以传入一个字典，对单个列执行多个聚合操作：

```
>>> pres.agg({'Luck': ['count', 'size'], 'Overall': ['count', 'max']})
      Luck  Overall
count  44.0     44.0
size   44.0      NaN
max    NaN     44.0
```

你可以使用关键字参数和元组来指定结果聚合的索引值：

```
>>> pres.agg(Intelligence_count=('Intelligence', 'count'),
...          Intelligence_size=('Intelligence', 'size')
...          )
              Intelligence
Intelligence_count       44
Intelligence_size        44
```

`.describe` 方法是一个元聚合，它返回一个包含每个数值列摘要统计信息的数据框：

```
>>> pres.describe()
      Background  Imagination ...  Overall  Average_rank
count   44.000000    44.000000 ...  44.000000    44.000000
```

### `.describe` 方法

```
mpg
```

```
| | make | year | city08 | highway08 |
|---|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 19 | 25 |
| 1 | Ferrari | 1985 | 9 | 14 |
| 2 | Dodge | 1985 | 23 | 33 |
| 3 | Dodge | 1985 | 10 | 12 |
| 4 | Subaru | 1993 | 17 | 23 |
| 41139 | Subaru | 1993 | 19 | 26 |
| 41140 | Subaru | 1993 | 20 | 28 |
| 41141 | Subaru | 1993 | 18 | 24 |
| 41142 | Subaru | 1993 | 18 | 24 |
| 41143 | Subaru | 1993 | 16 | 21 |
```

```
mpg.describe()
```

- 数值列的摘要统计信息
- 使用 `include='all'` 来显示其他类型
- 计数是非 NA 值

```
| | year | city08 | highway08 |
|---|---|---|---|
| count | 41144.00 | 41144.00 | 41144.00 |
| mean | 2001.54 | 18.37 | 24.50 |
| std | 11.14 | 7.91 | 7.73 |
| min | 1984.00 | 6.00 | 9.00 |
| 25% | 1991.00 | 15.00 | 20.00 |
| 50% | 2002.00 | 17.00 | 24.00 |
| 75% | 2011.00 | 20.00 | 28.00 |
| max | 2020.00 | 150.00 | 124.00 |
```

图 19.1：`.describe` 方法提供了非缺失值的计数、均值、标准差、最小值、最大值和四分位数。

```
mean   22.000000  21.750000   ...  22.500000  22.500000
std    12.409674  12.519984   ...  12.845233  12.845233
min     1.000000   1.000000   ...   1.000000   1.000000
25%    11.750000  11.000000   ...  11.750000  11.750000
50%    22.000000  21.500000   ...  22.500000  22.500000
75%    32.250000  32.250000   ...  33.250000  33.250000
max    43.000000  43.000000   ...  44.000000  44.000000

[8 rows x 22 columns]
```

> **注意**
摘要统计中的 *计数* 行在 pandas 中有特定含义。它不是行的总数，而是非缺失（非 na）行的计数。

### 19.3 `.apply` 方法

与 Series 类似，DataFrame 也有一个 `.apply` 方法。和 Series 方法一样，你应该谨慎使用 DataFrame 的 `.apply` 方法。更具体地说，如果你处理的是数字，可能希望考虑是否能以向量化的方式进行操作。

另外，请记住 DataFrame 是二维的。因此，当你在 DataFrame 上调用 `.apply` 时，你处理的是整行或整列，而不是单个值。正因为如此，我发现我很少使用这个方法。

你在实践中看到的大多数 `.apply` 示例都是展示其如何工作的无聊示例，但也给你一种错误的印象，认为应该在任何地方都使用它，包括处理这些无聊示例的情况。

例如，如果你想计算每行总统排名的分布范围，我会这样做：

```
>>> (pres
...     .select_dtypes('number')
...     .pipe(lambda df_:df_.max(axis='columns')
...             - df_.min(axis='columns'))
...     )
Seq.
1       17
2       28
3       19
4       16
5       13
        ..
41      19
42      36
43      24
44      22
45      34
Length: 44, dtype: uint8
```

`.apply` 版本看起来像这样：

```
>>> (pres
...     .select_dtypes('number')
...     .apply(lambda row: row.max()-row.min(), axis='columns')
...     )
Seq.
1       17
2       28
3       19
4       16
5       13
        ..
41      19
42      36
43      24
44      22
```

它们看起来很相似，但前者执行的是优化的最大最小值计算，而后者对每一行进行单独的计算。

或者你可能会看到一个展示如何在索引轴上使用 `.apply` 的示例。如果你使用 `.apply` 并设置 `axis='index'`，它会对每一列调用该函数。你可能会遇到像计算每列总和这样的无聊示例：

```
>>> pres.select_dtypes('number').apply('sum')  # axis=0
Background                           968
Imagination                          957
Integrity                            990
Intelligence                         990
Luck                                 990
...
Foreign_policy_accomplishments       990
Avoid_crucial_mistakes               990
Experts'_view                        990
Overall                              990
Average_rank                         990
Length: 22, dtype: int64
```

在这种情况下，它会计算每列的总和，但为什么不直接调用一次 `.sum()` 来获得相同的结果呢？

```
>>> pres.select_dtypes('number').sum()  # axis=0
Background                           968
Imagination                          957
Integrity                            990
Intelligence                         990
Luck                                 990
...
Foreign_policy_accomplishments       990
Avoid_crucial_mistakes               990
Experts'_view                        990
Overall                              990
Average_rank                         990
Length: 22, dtype: int64
```

我曾在复制电子表格中的复杂逻辑时使用过 `.apply`。这里是一些示例数据：

```
>>> import io
>>> billing_data = \
... '''cancel_date,period_start,start_date,end_date,rev,sum_payments
... 12/1/2019,1/1/2020,12/15/2019,5/15/2020,999,50
... ,1/1/2020,12/15/2019,5/15/2020,999,50
... ,1/1/2020,12/15/2019,5/15/2020,999,1950
... 1/20/2020,1/1/2020,12/15/2019,5/15/2020,499,0
... ,1/1/2020,12/24/2019,5/24/2020,699,100
... ,1/1/2020,11/29/2019,4/29/2020,799,250
... ,1/1/2020,1/15/2020,4/29/2020,799,250'''
>>> bill_df = pd.read_csv(io.StringIO(billing_data),
...     parse_dates=['cancel_date', 'period_start', 'start_date',
...                  'end_date'])
>>> bill_df
```

```
| | cancel_date | period_start | start_date | end_date | rev | sum_payments |
|---|---|---|---|---|---|---|
| 0 | 2019-12-01 | 2020-01-01 | 2019-12-15 | 2020-05-15 | 999 | 50 |
| 1 | NaT | 2020-01-01 | 2019-12-15 | 2020-05-15 | 999 | 50 |
| 2 | NaT | 2020-01-01 | 2019-12-15 | 2020-05-15 | 999 | 1950 |
| 3 | 2020-01-20 | 2020-01-01 | 2019-12-15 | 2020-05-15 | 499 | 0 |
| 4 | NaT | 2020-01-01 | 2019-12-24 | 2020-05-24 | 699 | 100 |
| 5 | NaT | 2020-01-01 | 2019-11-29 | 2020-04-29 | 799 | 250 |
| 6 | NaT | 2020-01-01 | 2020-01-15 | 2020-04-29 | 799 | 250 |
```

这是一些逻辑。如果开始和结束日期将周期开始日期包含在内，我们检查收入是否大于支付总额：

```
>>> def calc_unbilled_rec(vals):
...     cancel_date, period_start, start_date, end_date, rev, \
...         sum_payments = vals
...     if cancel_date < period_start:
...         return
...     if start_date < period_start and end_date > period_start:
...         if rev > sum_payments:
...             return rev - sum_payments
...         else:
...             return 0
```

我们可以使用 `.apply` 来用每行的值调用此函数。注意，要将其应用于行，需要传入 `axis='columns'`：

```
>>> bill_df.apply(calc_unbilled_rec, axis='columns')
0         NaN
1    949.0
2      0.0
3    499.0
4    599.0
5    549.0
6         NaN
dtype: float64
```

下面尝试使用 `np.select` 进行向量化。遗憾的是，在我的机器上，对于这个小型数据集，它的运行速度慢了大约两倍。然而，如果数据集有十万行，它的运行速度会快大约 200 倍！

```
>>> import numpy as np
>>> pd.Series(np.select([
...         (bill_df.cancel_date < bill_df.period_start),   # 1
...         ((bill_df.start_date < bill_df.period_start) &  # 2
...             (bill_df.end_date > bill_df.period_start) &
...             (bill_df.rev > bill_df.sum_payments)),
...         ((bill_df.start_date < bill_df.period_start) &  # 3
...             (bill_df.end_date > bill_df.period_start) &
...             (bill_df.rev <= bill_df.sum_payments))
...     ],
...     [np.nan, bill_df.rev - bill_df.sum_payments, 0],   # 1, 2, 3
...     np.nan))  # default
0         NaN
1    949.0
2      0.0
3    499.0
4    599.0
5    549.0
6         NaN
```



## 第19章 循环与聚合

> **注意**
> 注意你的计时。速度在小数据集上较慢的代码，在大数据集上未必更慢！

| 方法 | 描述 |
|---|---|
| .iteritems() | 迭代由列名和序列组成的元组。 |
| .iterrows() | 迭代由索引名和行（以序列形式表示）组成的元组。类型信息不会保留。 |
| .itertuples(index=True, name="Pandas") | 迭代由行组成的具名元组。默认包含索引。使用 `name` 参数指定具名元组的类名（或设置为 `None` 以返回普通元组）。 |
| .sum(axis=0, skipna=True, level=None, numeric_only=None, min_count=0) | 返回沿轴的求和结果。空序列的默认值为 0，设置 `min_count=1` 以返回 `nan`。 |
| .min(axis=0, skipna=True, level=None, numeric_only=None) | 返回沿轴的最小值。 |
| .max(axis=0, skipna=True, level=None, numeric_only=None) | 返回沿轴的最大值。 |
| .idxmin(axis=0, skipna=True) | 返回沿轴第一个最小值的索引。 |
| .idxmax(axis=0, skipna=True) | 返回沿轴第一个最大值的索引。 |
| .agg(func=None, axis=0, *args, **kwargs) | 使用 `func` 沿轴进行聚合。`func` 可以是一个折叠列（或行）的函数、字符串、函数（或字符串）列表、轴到函数的字典、列表或字符串。 |
| .describe(percentiles=[.25, .5, .75], include=None, exclude=None, datetime_is_numeric=False) | 返回数据框的汇总统计信息。 |
| .apply(func=None, axis=0, raw=False, result_type=None, *args, **kwargs) | 沿轴应用 `func`。如果 `func` 返回一个序列，则返回一个数据框。如果 `func` 返回一个标量，则返回一个序列。 |
| np.select(condlist, choicelist, default=0) | 模拟 if-then 语句。将布尔数组列表传递给 `condlist`，将对应的值列表传递给 `choicelist`。 |

表 19.1：数据框循环方法

### 19.4 总结

在本章中，我们演示了数据框的循环和聚合方法。我们还演示了 `.apply` 方法。

### 19.5 练习

选择一个表格数据集：

- 1. 遍历每一行，并计算最大值和最小值。
- 2. 使用 `.agg` 方法计算每一行和每一列的最大值和最小值。
- 3. 使用 `.apply` 方法计算每一行和每一列的最大值和最小值。

## 第20章

## 列类型、`.assign` 和内存使用

在本章中，我们将探讨更新列、创建列以及更改列类型。我们将展示如何查看这如何影响内存使用。

### 20.1 转换方法

在 pandas 中有多种更改序列类型的方法和函数。我们可以使用 `.astype` 来更新列类型。或者，我们可以使用 `.assign` 方法来返回一个具有更新类型的新数据框。

`.astype` 方法允许我们使用字典指定每列的类型。

`.assign` 方法是一个需要掌握的关键方法。你通过关键字参数指定列名。如果参数名是现有列，它将更改该列的值。如果参数名是新列，它会创建一个新列。需要注意的是，此方法返回一个新数据框，它不会改变现有数据框。

你还应该知道，你可以为关键字参数传递一个标量值、一个序列或一个可调用对象。可调用对象（函数或 lambda）应接受数据框的当前状态（这在链接调用时很重要，因为每一步都返回一个新数据框），并应返回一个标量或序列。

我们在 `tweak_siena_pres` 和 `int64_to_uint8` 函数中看到了一些这些方法的例子。以下是相关代码片段：

```
def tweak_siena_pres(df):
    def int64_to_uint8(df_):
        # ...
        return (df_
                ...
                .astype({col:'uint8' for col in cols}))
    return (df
            # ...
            .astype({'Party':'category'})
            .pipe(int64_to_uint8)
            .assign(Average_rank=lambda df_:(df_.select_dtypes('uint8')
                    .sum(axis=1).rank(method='dense').astype('uint8')),
                   )
            )
```

### 20.2 内存使用

需要注意的一件事是内存使用。你通常可以通过更改类型来缩减数据框的内存使用，而不会丢失任何数据。

以下是总统数据的原始列大小：

```
>>> df.memory_usage(deep=True)
Index      3662
President  3175
Party      2976
Bg          352
Im          352
...
DA          352
FPA         352
AM          352
EV          352
0           352
Length: 24, dtype: int64
```

以下是数值已被优化的列的大小：

```
>>> pres.memory_usage(deep=True)
Index                   3662
President               3175
Party                    624
Background                44
Imagination               44
...
Avoid_crucial_mistakes    44
Experts'_view             44
Overall                   44
Average_rank              44
Quartile                 456
Length: 26, dtype: int64
```

你可以看到排名列使用更少的内存，因为它们存储为 `uint8` 值而不是 `int64`。

如果你在 REPL 中并且不需要操作 `.memory_usage` 的结果，一个替代方法是调用 `.info`，它不返回一个序列，而是将结果打印到屏幕：

```
>>> pres.info(memory_usage='deep')
<class 'pandas.core.frame.DataFrame'>
Index: 44 entries, 1 to 45
Data columns (total 25 columns):
 #   Column             Non-Null Count  Dtype   
---  ------             --------------  ------  
 0   President          44 non-null     object  
 1   Party              44 non-null     category
 2   Background         44 non-null     uint8   
 3   Imagination        44 non-null     uint8   
 4   Integrity          44 non-null     uint8   
 5   Intelligence       44 non-null     uint8   
 6   Luck               44 non-null     uint8   
 7   Willing_to_take_risks 44 non-null     uint8   
 8   Ability_to_compromise 44 non-null     uint8   
 9   Executive_ability  44 non-null     uint8   
 10  Leadership_ability 44 non-null     uint8   
 11  Communication_ability 44 non-null     uint8   
 12  Overall_ability           44 non-null  uint8
 13  Party_leadership           44 non-null  uint8
 14  Relations_with_Congress    44 non-null  uint8
 15  Court_appointments         44 non-null  uint8
 16  Handling_of_economy        44 non-null  uint8
 17  Executive_appointments     44 non-null  uint8
 18  Domestic_accomplishments   44 non-null  uint8
 19  Foreign_policy_accomplishments 44 non-null  uint8
 20  Avoid_crucial_mistakes     44 non-null  uint8
 21  Experts'_view              44 non-null  uint8
 22  Overall                    44 non-null  uint8
 23  Average_rank               44 non-null  uint8
 24  Quartile                   44 non-null  category
dtypes: category(2), object(1), uint8(22)
memory usage: 8.7 KB
```

| 方法 | 描述 |
| :--- | :--- |
| .astype(dtype, copy=True, errors='raise') | 将数据框转换为指定类型。（更常见的是在序列上使用。） |
| .assign(**kwargs) | 返回一个具有更新或新列的新数据框。`kwargs` 将列名映射到函数、标量或序列。如果使用函数，它将接收数据框的当前状态，并应返回一个标量或序列。如果使用函数，后续列可以引用 `kwargs` 中的先前列。 |
| .memory_usage(index=True, deep=False) | 返回一个序列，其中包含每列的内存使用量（以字节为单位）。默认包含索引。使用 `deep=True` 以显示对象列消耗的空间。 |
| .info(verbose=None, buf=None, max_cols=None, memory_usage=None, show_counts=None) | 将数据框摘要打印到标准输出。使用 `memory_usage='deep'` 以显示对象列的内存使用。 |

表 20.1：本章的数据框方法

### 20.3 总结

序列章节展示了如何将序列的类型从一种转换为另一种。对于数据框，我们希望优化每列的类型。要创建具有更新列的数据框，我们使用 `.assign` 方法。如果你掌握了这种方法，你将消除 pandas 用户在尝试使用其他方法更改列时遇到的许多错误。

### 20.4 练习

选择一个表格数据集：

- 1. 找到一个数值列并更改其类型。你节省了内存吗？你失去精度了吗？
- 2. 找到一个字符串列并将其转换为类别类型。内存使用发生了什么变化？对几个字符串操作进行计时。它们在类别列上更快还是在字符串列上更快？



## 1. 绪论

本研究旨在探讨人工智能技术在医疗领域的应用现状及未来发展趋势。随着深度学习算法的突破，AI辅助诊断系统在医学影像分析、病理切片识别等方面展现出了显著的优势。然而，数据隐私保护、模型可解释性以及法律法规的滞后性仍然是制约该技术大规模落地的关键因素。

- 技术层面：提高算法精度与泛化能力
- 应用层面：拓展至慢病管理与药物研发
- 伦理层面：建立健全的数据治理框架

| 领域 | 现状 | 挑战 |
| :--- | :--- | :--- |
| 医学影像 | 辅助筛查 | 标注成本高 |
| 药物研发 | 靶点发现 | 周期长 |
| 慢病管理 | 早期预警 | 用户依从性低 |

![](img/45632ceba5f37f31e6cc5c395788bbc9_185_0.png)

## 第21章

## 创建和更新列

本章探讨在pandas中创建和更新列的“唯一正确方法”。这可能是本书中最具争议的主题，或许是因为它不常被讨论，并且语法一开始可能不清晰。

### 21.1 加载数据

我们将查看一个来自JetBrains<sup>11</sup>的Python用户数据集。
让我们加载数据：

```
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     '2020-jetbrains-python-survey.csv'
>>> jb = pd.read_csv(url)
>>> jb
     is.python.main other.lang.None  ...  age   country.live
0             Yes            NaN  ...  30-39             NaN
1             Yes            NaN  ...  21-29           India
2             Yes            NaN  ...  30-39     United States
3             Yes            NaN  ...   NaN             NaN
4             Yes            NaN  ...  21-29           Italy
...            ...            ...  ...   ...             ...
54457          Yes            NaN  ...  21-29  Russian Federation
54458          Yes            NaN  ...   NaN             NaN
54459          Yes            NaN  ...  21-29  Russian Federation
54460          Yes            NaN  ...  30-39           Spain
54461          Yes            NaN  ...  21-29          Algeria

[54462 rows x 264 columns]
```

这是一个相当不错的数据集。它有超过50,000行和264列。然而，我们需要清理它以进行探索性分析。
一些列具有类似虚拟变量的编码。例如，以*database*开头的列以数据库名称结尾。在这些列的值中，包含了数据库名称。因为一个用户可能使用多个数据库，这是一种编码该信息的方法。然而，它也会创建许多列，每个数据库一列。为了使本书的数据易于处理，我将过滤掉像数据库列这样的列。

<sup>11</sup>https://www.jetbrains.com/lp/python-developers-survey-2020/

## 21. 创建和更新列

以下是确定一个特征是否可以具有多个值（如数据库）并移除这些特征的代码：

```
>>> import collections
>>> counter = collections.defaultdict(list)
>>> for col in sorted(jb.columns):
...     period_count = col.count('.')
...     if period_count >= 2:
...         part_end = 2
...     else:
...         part_end = 1
...     parts = col.split('.')[:part_end]
...     counter['.'.join(parts)].append(col)
>>> uniq_cols = []
>>> for cols in counter.values():
...     if len(cols) == 1:
...         uniq_cols.extend(cols)
```

```
>>> uniq_cols
['age', 'are.you.datascientist', 'company.size',
 'country.live', 'employment.status', 'first.learn.about.main.ide',
 'how.often.use.main.ide', 'ide.main', 'is.python.main', 'job.team',
 'main.purposes', 'missing.features.main.ide', 'nps.main.ide',
 'python.years', 'python2.version.most', 'python3.version.most',
 'several.projects', 'team.size', 'use.python.most', 'years.of.coding']
```

注意这些列名中包含句点。我将用下划线替换它们，因为这样我们就可以通过属性（使用点号）来访问列名。
让我们看看age列：

```
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .age
...     .value_counts(dropna=False)
... )
NaN                29701
21-29               9710
30-39               7512
40-49               3010
18-20               2567
50-59               1374
60 or older          588
Name: age, dtype: int64
```

我将从*age*列中提取前两个字符并转换为数字。由于存在缺失值，我们必须转换为浮点数：

```
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .age
...     .str.slice(0, 2)
...     .astype(float)
... )
0    30.0
1    21.0
2    30.0
3     NaN
4    21.0
      ...
54457    21.0
54458     NaN
54459    21.0
54460    30.0
54461    21.0
Name: age, Length: 54462, dtype: float64
```

> **注意**
你也可以将`.str.slice(0,2)`写成`.str[0:2]`。

注意，目前pandas（这是个bug<sup>12</sup>）不能直接将字符串转换为'Int64'，你需要先转换为浮点数。

```
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .age
...     .str.slice(0,2)
...     .astype('Int64')
... )
Traceback (most recent call last):
  ...
TypeError: object cannot be converted to an IntegerDtype

>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .age
...     .str.slice(0,2)
...     .astype(float)
...     .astype('Int64')
... )
0           30
1           21
2           30
3         <NA>
4           21
         ...
54457       21
54458     <NA>
54459       21
54460       30
54461       21
Name: age, Length: 54462, dtype: Int64
```

现在这一列已经清理好了，让我们把它放入一个数据框中。这就是`.assign`派上用场的地方。提醒一下，我们在本书中看到的所有操作都不会修改或更新序列或数据框。相反，它们返回新的序列或数据框。正是这一点使得我们贯穿本书的链式风格成为可能。
有时（实际上相当常见）你会看到网上告诉你这样做：

<sup>12</sup>https://github.com/pandas-dev/pandas/issues/33254

## 21. 创建和更新列

```
>>> jb2 = jb[uniq_cols]
>>> age_slice = jb.age.str.slice(0, 2)
>>> age_float = age_slice.astype(float)
>>> age_int = age_float.astype('Int64')
>>> jb2['age'] = age_int
SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/
stable/user_guide/indexing.html#returning-a-view-versus-a-copy

jb2['age'] = age_int
```

有时上述代码可以工作，但你可以看到那臭名昭著的SettingWithCopyWarning警告，告诉你它可能不起作用。然而，如果你使用`.assign`，你就能完全避开这个问题。

另外请注意，`jb2['age'] = age_int`这一行不返回任何东西。你无法在其上进行链式调用！`.assign`方法将让你更新或添加一列，并且还会返回一个数据框以供链式调用：

```
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .assign(age=lambda df_:df_.age
...             .str.slice(0,2)
...             .astype(float)
...             .astype('Int64'))
...     )
        age ...   years_ofCoding
0        30 ...    1-2 years
1        21 ...    3-5 years
2        30 ...    3-5 years
3      <NA> ...    11+ years
4        21 ... Less than 1 year
...      ... ...              ...
54457    21 ...    1-2 years
54458  <NA> ...    1-2 years
54459    21 ...   6-10 years
54460    30 ...    3-5 years
54461    21 ...    1-2 years

[54462 rows x 20 columns]
```

> **注意**

当你调用`.assign`时，通常传递一个与要创建或更新的列名相对应的关键字参数。你可以将该参数赋值给一个序列、一个标量或一个函数。你会看到我的许多示例都使用了lambda函数。

使用函数（它可以是普通函数，但我们经常使用lambda来将逻辑内联）有一个看不见的好处。这个函数将接受数据框的*当前状态*。如果你在调用`.assign`之前的链中进行了任何过滤或操作，它将体现在这个数据框中。

在上面的例子中，我的lambda看起来像这样：

```
.assign(age=lambda df_:df_.age
```

这种情况下，我本可以不使用lambda，因为*age*列没有被重命名。代码本可以是这样：

```
.assign(age=jb.age
```

稍后，我们将看到更新*country.live*和*python.years*列。因为我们在链中有一个`.rename`，我们将使用lambda来分别引用新的列名*country_live*和*python_years*。

链式调用的另一个好处是，这段代码读起来像一个分步骤的食谱。首先，我们提取想要的列，然后重命名列，最后更新age列（使用它自己的食谱）。

一旦你习惯了这种编程风格，你就会开始思考对数据进行逐步更改。这将使你的代码更易于阅读和理解。

最后，有些人抱怨从源数据开始工作很慢、很繁琐、很重复。也许吧。但是，在我参与的几乎每一个数据项目中，老板都会过来要求对数据做出解释。使用链式调用使得逐步解释变得容易。而使用网上大多数人推崇的那种pandas风格，这将是一个巨大的头疼事。

好吧，还有一点。链式调用还将使（未来的）查询引擎优化器能够加速链式的pandas代码。就像SQL优化器可以进行谓词下推一样，可以想象优化器（或一个支持该pandas API的未来工具）会对链进行操作。使用链将使这成为可能。

我就不再为`.assign`摇旗呐喊了。似乎许多人对这种编码风格几乎过敏。然而，他们却无法提出任何更好的方案，只能使用在其他地方随处可见的意大利面条式代码。

### 21.2 更多列清理

*are_you_datascientist*列可以使用`.replace`方法转换为布尔列：

```
>>> import numpy as np
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .assign(age=lambda df_:df_.age.str.slice(0,2)
...                        .astype(float).astype('Int64'),
...             are_you_datascientist=lambda df_: df_.are_you_datascientist
...             .replace({'Yes': True, 'No': False, np.nan: False})
...     )
...     .are_you_datascientist
...     )
0      False
1       True
2      False
3      False
4      False
  ...
54457  False
54458  False
54459  False
54460   True
54461  False
Name: are_you_datascientist, Length: 54462, dtype: object
```



## 21. 创建和更新列

接下来处理下一列。我们来看看 *company_size* 列。我将使用 `.value_counts` 方法查看其唯一值：

```python
>>> (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .assign(age=lambda df_:df_.age.str.slice(0,2)
...              .astype(float).astype('Int64'),
...            are_you_datascientist=lambda df_: df_.are_you_datascientist
...               .replace({'Yes': True, 'No': False, np.nan: False})
...     )
...     .company_size
...     .value_counts(dropna=False)
... )
NaN                     35037
51-500                    4608
More than 5,000           3635
11-50                     3507
2-10                      2558
1,001-5,000               1934
Just me                   1492
501-1,000                 1165
Not sure                   526
Name: company_size, dtype: int64
```

这里我也会进行替换。可以使用拆分或正则表达式来提取这些值。我打算提取区间的左值。代码将如下所示：

```python
company_size=lambda df_:df_.company_size.replace({'Just me': 1,
    'Not sure': np.nan, 'More than 5,000': 5000,
    '2-10': 2, '11-50':11,'51-500': 51, '501-1,000':501,
    '1,001-5,000':1001}).astype('Int64'),
```

我不会逐一展示每列的处理代码，但以下是我将对各列采取的步骤概览：

- *country_live* - 转换为分类类型。
- *employment_status* - 用 'Other' 填充缺失值，并转换为分类类型。
- *is_python_main* - 转换为分类类型。
- *team_size* - 按半角连字符拆分，提取第一列，将 'More than 40' 替换为 41，将 *company_size* 为 1 的对应值替换为 1，并将其转换为浮点数。
- *years_of_coding* - 将 'Less than 1 year' 替换为 .5，然后用正则表达式提取数字，并将其转换为浮点数。
- *python_years* - 将 '_' 替换为 '.'，然后用正则表达式提取数字，并将其转换为浮点数。
- *use_python_most* - 将缺失值替换为 'Unknown'。

列处理完成后，我们将删除 *python2_version_most* 列：

## 21.2. 更多列清理

```python
>>> jb2 = (jb
... [uniq_cols]
... .rename(columns=lambda c: c.replace('.', '_'))
... .assign(age=lambda df_:df_.age.str.slice(0,2).astype(float)
...         .astype('Int64'),
...         are_you_datascientist=lambda df_:df_.are_you_datascientist
...             .replace({'Yes': True, 'No': False, np.nan: False}),
...         company_size=lambda df_:df_.company_size.replace({
...             'Just me': 1, 'Not sure': np.nan,
...             'More than 5,000': 5000, '2-10': 2, '11-50':11,
...             '51-500': 51, '501-1,000':501,
...             '1,001-5,000':1001}).astype('Int64'),
...         country_live=lambda df_:df_.country_live.astype('category'),
...         employment_status=lambda df_:df_.employment_status
...             .fillna('Other').astype('category'),
...         is_python_main=lambda df_:df_.is_python_main
...             .astype('category'),
...         team_size=lambda df_:df_.team_size
...             .str.split(r'-', n=1, expand=True)
...             .iloc[:,0].replace('More than 40 people', 41)
...             .where(df_.company_size!=1, 1).astype(float),
...         years_of_coding=lambda df_:df_.years_of_coding
...             .replace('Less than 1 year', .5).str.extract(r'(\d+)')
...             .astype(float),
...         python_years=lambda df_:df_.python_years
...             .replace('Less than 1 year', .5).str.extract(r'(\d+)')
...             .astype(float),
...         python3_ver=lambda df_:df_.python3_version_most
...             .str.replace('_', '.').str.extract(r'(\d\.\d)')
...             .astype(float),
...         use_python_most=lambda df_:df_.use_python_most
...             .fillna('Unknown')
...        )
...     .drop(columns=['python2_version_most'])
... )
```

生成的 DataFrame 拥有清晰的列名和更易于分析的数据：

```python
>>> jb2
   age are_you_datascientist  ... years_of_coding python3_ver
0   30                 False  ...             1.0         3.7
1   21                  True  ...             3.0         3.6
2   30                 False  ...             3.0         3.6
3  <NA>                 False  ...            11.0         3.8
4   21                 False  ...             NaN         3.8
... ...
54457   21                 False  ...             1.0         3.6
54458  <NA>                 False  ...             1.0         3.7
54459   21                 False  ...             6.0         3.7
54460   30                  True  ...             3.0         3.7
54461   21                 False  ...             1.0         3.8

[54462 rows x 20 columns]
```

[54462 行 x 20 列]

经过检查，*team_size* 列仍然缺少很多条目。看起来有超过 5,000 名受访者受雇但忽略了输入团队规模：

```python
>>> (jb2
...     .query('team_size.isna()')
...     .employment_status
...     .value_counts(dropna=False)
... )
Fully employed by a company / organization   5279
Working student                              696
Partially employed by a company / organization   482
Self-employed                                430
Freelancer                                     0
Other                                          0
Retired                                        0
Student                                        0
Name: employment_status, dtype: int64
```

我将使用另一个 `.assign` 调用，利用机器学习来预测该列的缺失值。我将使用 CatBoost 库来完成此任务。该库的一个优点是它可以接受缺失值，也接受字符串值（因此得名类别提升）。许多机器学习库要求所有数据都是数值型的，并且不能有缺失值。

虽然 CatBoost 可以处理来自 pandas DataFrame 的数据，但它不喜欢原生的 pandas 类型（如 'Int64' 或 'category'），因此我将创建一个函数 `prep_for_ml`，在进行预测时使用两个字典推导式来更改列的数据类型。

由于这不是一本关于机器学习的书，我将不会深入探讨具体细节，但可以说我们是在所有 `team_size` 不缺失的行上训练模型，并使用训练好的模型来预测缺失值。您可能希望使用更简单的方法，如 `.fillna` 来填补这些缺失值。（您可以注意到，我有点回避处理剩余的缺失值，只是在最后调用了 `.dropna`。另外，请注意，填补值之后的汇总统计数据可能会产生偏差。）

```python
>>> import catboost as cb
>>> import numpy as np

>>> def prep_for_ml(df):
...     # 移除 pandas 类型
...     return (df
...             .assign(**{col:df[col].astype(float)
...                        for col in df.select_dtypes('number')},
...                   **{col:df[col].astype(str).fillna('')
...                        for col in df.select_dtypes(['object', 'category'])})
...            )

>>> def predict_col(df, col):
...     df = prep_for_ml(df)
...     missing = df.query(f'~{col}.isna()')
...     cat_idx = [i for i,typ in enumerate(df.drop(columns=[col]).dtypes)
...                if str(typ) == 'object']
...     X = (missing
...          .drop(columns=[col])
...          .values
...         )
...     y = missing[col]
...     model = cb.CatBoostRegressor(iterations=20, cat_features=cat_idx)
```

```python
...     model.fit(X,y, cat_features=cat_idx)
...     pred = model.predict(df.drop(columns=[col]))
...     return df[col].where(~df[col].isna(), pred)
```

预测缺失值的函数准备好了，让我们试一试：

```python
>>> jb2 = (jb
...     [uniq_cols]
...     .rename(columns=lambda c: c.replace('.', '_'))
...     .assign(age=lambda df_:df_.age.str.slice(0,2).astype(float)
...                 .astype('Int64'),
...             are_you_datascientist=lambda df_:df_.are_you_datascientist
...                 .replace({'Yes': True, 'No': False, np.nan: False}),
...             company_size=lambda df_:df_.company_size.replace({
...                 'Just me': 1, 'Not sure': np.nan,
...                 'More than 5,000': 5000, '2–10': 2, '11–50': 11,
...                 '51–500': 51, '501–1,000': 501,
...                 '1,001–5,000': 1001}).astype('Int64'),
...             country_live=lambda df_:df_.country_live.astype('category'),
...             employment_status=lambda df_:df_.employment_status
...                 .fillna('Other').astype('category'),
...             is_python_main=lambda df_:df_.is_python_main
...                 .astype('category'),
...             team_size=lambda df_:df_.team_size
...                 .str.split(r'-', n=1, expand=True)
...                 .iloc[:,0].replace('More than 40 people', 41)
...                 .where(df_.company_size!=1, 1).astype(float),
...             years_of_coding=lambda df_:df_.years_of_coding
...                 .replace('Less than 1 year', .5).str.extract(r'(\d+)')
...                 .astype(float),
...             python_years=lambda df_:df_.python_years
...                 .replace('Less than 1 year', .5).str.extract(r'(\d+)')
...                 .astype(float),
...             python3_ver=lambda df_:df_.python3_version_most
...                 .str.replace('_', '.').str.extract(r'(\d\.\d)')
...                 .astype(float),
...             use_python_most=lambda df_:df_.use_python_most
...                 .fillna('Unknown')
...     )
...     .assign(team_size=lambda df_:predict_col(df_, 'team_size')
...                 .astype(int))
...     .drop(columns=['python2_version_most'])
...     .dropna()
... )
>>> jb2
```

age are_you_datascientist ... years_of_coding python3_ver
1 21 True ... 3.0 3.6
2 30 False ... 3.0 3.6
10 21 False ... 1.0 3.8
11 21 True ... 3.0 3.9
13 30 True ... 3.0 3.7
... ... ... ... ...
54456 30 False ... 6.0 3.6
54457 21 False ... 1.0 3.6
54459 21 False ... 6.0 3.7
54460 30 True ... 3.0 3.7
54461 21 False ... 1.0 3.8



## 21. 创建和更新列

[13711 行 x 20 列]

至此，我对整个处理流程相当满意（通常我会在 Jupyter 中逐环节地开发和调试这个流程）。我喜欢做的是创建一个函数（我通常将其命名为 *tweak_\**），并将其放在 Jupyter notebook 的顶部，位于加载原始数据的单元格下方。这样，打开一个 notebook，加载原始数据，然后运行我的调整函数来清理数据就变得非常简单。之后，我就可以顺利地继续工作了。如果发现需要进一步修改数据框，我会更新调整函数，这样所有的修改都能在一个地方找到。以这种方式编程 pandas 需要一点自律，但你会从中受益，因为你的代码会更容易使用、理解和调试！

以下是我清理后的代码看起来会是什么样子：

```
>>> import catboost as cb
>>> import numpy as np
>>> import pandas as pd

>>> import collections

>>> def get_uniq_cols(jb):
...     counter = collections.defaultdict(list)
...     for col in sorted(jb.columns):
...         period_count = col.count('.')
...         if period_count >= 2:
...             part_end = 2
...         else:
...             part_end = 1
...         parts = col.split('.')[:part_end]
...         counter['.'.join(parts)].append(col)
...     uniq_cols = []
...     for cols in counter.values():
...         if len(cols) == 1:
...             uniq_cols.extend(cols)
...     return uniq_cols

>>> def prep_for_ml(df):
...     # 移除 pandas 类型
...     return (df
...         .assign(**{col:df[col].astype(float)
...                  for col in df.select_dtypes('number')},
...                 **{col:df[col].astype(str).fillna('')
...                  for col in df.select_dtypes(['object', 'category'])})
...     )

>>> def predict_col(df, col):
...     df = prep_for_ml(df)
...     missing = df.query(f'~{col}.isna()')
...     cat_idx = []
...     for i,typ in enumerate(df.drop(columns=[col]).dtypes):
...         if str(typ) == 'object':
...             cat_idx.append(i)
...     X = (missing
...         .drop(columns=[col])
...         .values
...         )
...     y = missing[col]
...     model = cb.CatBoostRegressor(iterations=20, cat_features=cat_idx)
...     model.fit(X, y, cat_features=cat_idx)
...     pred = model.predict(df.drop(columns=[col]))
...     return df[col].where(~df[col].isna(), pred)

>>> def tweak_jb(jb):
...     uniq_cols = get_uniq_cols(jb)
...     return (jb
...         [uniq_cols]
...         .rename(columns=lambda c: c.replace('.', '_'))
...         .assign(age=lambda df_:df_.age.str.slice(0,2).astype(float)
...                 .astype('Int64'),
...                 are_you_datascientist=lambda df_:df_
...                     .are_you_datascientist
...                     .replace({'Yes': True, 'No': False, np.nan: False}),
...                 company_size=lambda df_:df_.company_size.replace({
...                     'Just me': 1, 'Not sure': np.nan,
...                     'More than 5,000': 5000, '2-10': 2, '11-50':11,
...                     '51-500': 51, '501-1,000':501,
...                     '1,001-5,000':1001}).astype('Int64'),
...                 country_live=lambda df_:df_.country_live
...                     .astype('category'),
...                 employment_status=lambda df_:df_.employment_status
...                     .fillna('Other').astype('category'),
...                 is_python_main=lambda df_:df_.is_python_main
...                     .astype('category'),
...                 team_size=lambda df_:df_.team_size
...                     .str.split(r'-', n=1, expand=True)
...                     .iloc[:,0].replace('More than 40 people', 41)
...                     .where(df_.company_size!=1, 1).astype(float),
...                 years_of_coding=lambda df_:df_.years_of_coding
...                     .replace('Less than 1 year', .5)
...                     .str.extract(r'(\d+)').astype(float),
...                 python_years=lambda df_:df_.python_years
...                     .replace('Less than 1 year', .5)
...                     .str.extract(r'(\d+)').astype(float),
...                 python3_ver=lambda df_:df_.python3_version_most
...                     .str.replace('_', '.').str.extract(r'(\d\.\d)')
...                     .astype(float),
...                 use_python_most=lambda df_:df_.use_python_most
...                     .fillna('Unknown')
...             )
...         .assign(team_size=lambda df_:predict_col(df_, 'team_size')
...                 .astype(int))
...         .drop(columns=['python2_version_most'])
...         .dropna()
...     )
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     '2020-jetbrains-python-survey.csv'
>>> jb = pd.read_csv(url)
>>> jb2 = tweak_jb(jb)
```

## 21.2. 更多列清理

| 方法 | 描述 |
|---|---|
| .rename(mapper=None, index=None, columns=None, axis=0, copy=True, level=None, errors='ignore') | 更改轴标签。将 columns 或 index 作为字典（将旧值映射到新值）或函数（接受旧值并返回新值）传递。 |
| .replace(to_replace=None, value=None, limit=None, regex=False, method='pad') | 将 to_replace 中的值（字符串、正则表达式、数字、序列或先前的列表、字典（如果 value 为 None 则进行映射替换）、序列或 None）替换为 value。如果 to_replace 是一个列表且没有 value，你可以使用 method 进行 bfill 或 ffill。 |
| .drop(labels=None, axis=0, index=None, columns=None, level=None, errors='raise') | 删除具有指定标签的行或列。使用 columns='age' 而不是 labels='age', axis='1'。 |
| .dropna(axis=0, how='any', thresh=None, subset=None) | 删除具有缺失值的行 (axis=0) 或列 (axis=1)。通过 thresh 要求一定数量的缺失值。通过 subset 限制列。 |
| .query(expr) | 计算 expr 以过滤数据框。通过添加 @ 前缀引用变量。在包含空格的列名周围使用反引号。 |
| .assign(**kwargs) | 返回一个具有更新或新列的新数据框。kwargs 将列名映射到函数、标量或序列。如果使用函数，它将传入数据框的当前状态，并应返回标量或序列。如果你使用函数，后续列可以在 kwargs 中引用前面的列。 |

表 21.1：数据框章节方法

### 21.3 总结

如果需要更新列或添加新列，请使用 .assign 方法。如果 .assign 方法是链式调用的一部分，你可能希望将其与函数结合使用，以获取正在处理的数据框的当前状态。我通常会创建一个函数来清理数据，然后将其放在 notebook 的顶部，位于加载数据的位置下方，这样我就可以分两步加载原始数据并进行清理。

### 21.4 练习

使用你选择的数据集：

+   1. 创建一个 "tweak" 函数来清理数据。
    2. 探索原始数据和调整后数据的内存使用情况。

# 第 22 章：处理缺失和重复数据

我们已经了解了如何使用 Series 查找缺失和重复的数据，现在让我们将其应用到数据框上。如果你正在对数据进行分析或创建机器学习模型，你会希望在开始报告之前确保数据是完整的。此外，如果你尝试在包含缺失值的数据框上训练许多机器学习模型，它们将无法成功训练。

本章我们将跳回到总统数据。

### 22.1 缺失数据

确定数据缺失的位置涉及我们在 Series 上看到的相同方法。我们只需要记住数据框多了一个维度。数据框有一个 .isna 方法，它返回一个包含 true 和 false 值的数据框，指示值是否缺失：

```
>>> pres.isna()
      President  Party  ... Average_rank  Quartile
Seq.                                       ...                                                  
1         False  False  ...        False     False
2         False  False  ...        False     False
3         False  False  ...        False     False
4         False  False  ...        False     False
5         False  False  ...        False     False
...         ...    ...  ...          ...       ...
41        False  False  ...        False     False
42        False  False  ...        False     False
43        False  False  ...        False     False
44        False  False  ...        False     False
45        False  False  ...        False     False

[44 rows x 25 columns]
```

因为这些列中的每一列都是一个布尔数组，你可以用它们来选择值缺失的行。

让我们看看 Integrity 缺失的行：

```
>>> pres[pres.Integrity.isna()]
```

看起来这一列没有缺失值。

我们可以对结果求和，以获取缺失值列的计数：

```
>>> pres.isna().sum()
President              0
Party                  0
Background             0
```

187



## 缺失数据

```
auto
```

| make | year | cylinders | drive |
|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 4.00 | Rear-Wheel |
| 1 | Ferrari | 1985 | 12.00 | Rear-Wheel |
| 2 | Dodge | 1985 | 4.00 | Front-Wheel |
| 3 | Dodge | 1985 | 8.00 | Rear-Wheel |
| 4 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41139 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41140 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41141 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41142 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41143 | Subaru | 1993 | 4.00 | 4-Wheel or |

```
auto.isna()
```

| make | year | cylinders | drive |
|---|---|---|---|
| 0 | False | False | False | False |
| 1 | False | False | False | False |
| 2 | False | False | False | False |
| 3 | False | False | False | False |
| 4 | False | False | False | False |
| 41139 | False | False | False | False |
| 41140 | False | False | False | False |
| 41141 | False | False | False | False |
| 41142 | False | False | False | False |
| 41143 | False | False | False | False |

```
auto.isna().any()
```

```
(auto.isna().sum())
```

计数

```
(auto.isna().mean().mul(100))
```

百分比

| | |
|---|---|
| make | False |
| year | False |
| cylinders | True |
| drive | True |

| | |
|---|---|
| make | 0 |
| year | 0 |
| cylinders | 206 |
| drive | 1189 |

| | |
|---|---|
| make | 0.00 |
| year | 0.00 |
| cylinders | 0.50 |
| drive | 2.89 |

图 22.1：使用 `.isna` 创建一个表示缺失值的布尔数组，计算其数量或获取其百分比。

## DataFrame 的缺失数据

```
data
```

| | day | snow |
|---|---|---|
| 0 | Mon | 0.00 |
| 1 | Tue | nan |
| 2 | Wed | 18.00 |
| 3 | Thu | 12.00 |
| 4 | Fri | nan |
| 5 | Sat | 7.00 |
| 6 | Sun | 8.00 |

```
(data
    .assign(snow=
        data.snow.where(
            cond=~((data.day=='Tue') &
                    (data.snow.isna())),
            other=10),
        s_missing=data.snow.isna())
)
```

| | day | snow | s_missing |
|---|---|---|---|
| 0 | Mon | 0.00 | False |
| 1 | Tue | 10.00 | True |
| 2 | Wed | 18.00 | False |
| 3 | Thu | 12.00 | False |
| 4 | Fri | nan | True |
| 5 | Sat | 7.00 | False |
| 6 | Sun | 8.00 | False |

当条件 `cond` 为真时，`.where` 会保留原始值。

图 22.2：一个更复杂的使用 `.where` 填充缺失值的例子。

```
Imagination          0
Integrity            0
...                 ..
Avoid_crucial_mistakes  0
Experts'_view        0
Overall              0
Average_rank         0
Quartile             0
Length: 25, dtype: int64
```

我们可以取它们的平均值来得到缺失的比例。在这个例子中，没有缺失值：

```
>>> pres.isna().mean()
President            0.0
Party                0.0
Background           0.0
Imagination          0.0
Integrity            0.0
...                 ..
Avoid_crucial_mistakes  0.0
Experts'_view        0.0
Overall              0.0
Average_rank         0.0
Quartile             0.0
Length: 25, dtype: float64
```

掌握了这些工具，你应该能够诊断和定位缺失数据。一旦找出数据缺失的位置，你就需要决定采取什么行动。你可以使用 `.dropna` 删除缺失值。DataFrame 上有一个 `.fillna` 方法和一个 `.interpolate` 方法。但通常情况下，当处理多个表示不同事物的列时，这些方法过于粗糙。（我发现它们在对数据进行分组后很有用）。我通常会在 Series 级别进行处理，然后使用 `.assign` 更新列并填充缺失值。

## 22. 处理缺失和重复数据

### 22.2 重复数据

就像 Series 的 `.drop_duplicates` 方法一样，DataFrame 也有相同的方法。当不带任何参数调用时，它通常是一个过于粗略的工具，不适合用于 DataFrame。然而，`subset` 参数允许你指定想要考虑的列来决定是否删除行：

```
>>> pres.drop_duplicates()
             President              Party   ...  Average_rank  Quartile
Seq.                                                                  ...
1      George Washington        Independent    ...             1       1st
2              John Adams          Federalist    ...            13       2nd
3      Thomas Jefferson  Democratic-Republican    ...             5       1st
4          James Madison  Democratic-Republican    ...             7       1st
5          James Monroe  Democratic-Republican    ...             8       1st
...                   ...                  ...    ...           ...       ...
41      George H. W. Bush          Republican    ...            21       2nd
42           Bill Clinton          Democratic    ...            15       2nd
43         George W. Bush          Republican    ...            33       3rd
44         Barack Obama          Democratic    ...            17       2nd
45         Donald Trump          Republican    ...            42       4th

[44 rows x 25 columns]
```

因为没有任何一行是完全相同的副本，所以上述调用没有删除任何行。如果我们只想保留每个政党的第一位总统，可以这样做：

```
>>> pres.drop_duplicates(subset='Party')
                President      ... Quartile
Seq.                              ...
1      George Washington      ...      1st
2              John Adams      ...      2nd
3      Thomas Jefferson      ...      1st
7        Andrew Jackson      ...      2nd
9  William Henry Harrison      ...      4th
16       Abraham Lincoln      ...      1st

[6 rows x 25 columns]
```

你可以使用 `keep` 参数来指定如何保留值。默认值 `'first'` 会保留第一个值。你可以使用 `'last'` 或 `False` 分别保留最后一个值或删除所有重复项：

```
>>> pres.drop_duplicates(subset='Party', keep='last')
        President                         Party   ...  Average_rank  Quartile
Seq.                                                   ...
2        John Adams                   Federalist   ...            13       2nd
6  John Quincy Adams  Democratic-Republican   ...            18       2nd
10        John Tyler                Independent   ...            37       4th
13    Millard Fillmore                      Whig   ...            39       4th
44      Barack Obama                  Democratic   ...            17       2nd
45      Donald Trump                  Republican   ...            42       4th

[6 rows x 25 columns]
```

```
>>> pres.drop_duplicates(subset='Party', keep=False)
        President              Party   ...  Average_rank  Quartile
Seq.                                            ...
2        John Adams        Federalist   ...            13       2nd

[1 rows x 25 columns]
```

要删除重复行，但仅当与**前一行**重复时（而不是与任意行重复），我们需要一些额外的逻辑。我们通过创建一个新列来实现这一点，该列指示当前行的值是否与上一行的值不同。这标识了是否是一组连续相同值的第一条记录。然后，我们可以将此与一个 lambda 函数和 `.loc` 结合使用：

```
>>> (pres
...     .assign(first_in_party_seq=lambda df_: df_.Party != df_.Party.shift(1),
...             )
...     .loc[lambda df_:df_.first_in_party_seq]
... )
         President  ...  first_in_party_seq
Seq.  ...                       
1         George Washington  ...                True
2              John Adams  ...                True
3        Thomas Jefferson  ...                True
7          Andrew Jackson  ...                True
9   William Henry Harrison  ...                True
...                  ...  ...                  ...
40         Ronald Reagan  ...                True
42          Bill Clinton  ...                True
43        George W. Bush  ...                True
44        Barack Obama  ...                True
45        Donald Trump  ...                True

[26 rows x 26 columns]
```

| 方法 | 描述 |
| :--- | :--- |
| .isna() | 返回一个布尔型 DataFrame，其维度与原 DataFrame 相同，在单元格缺失的位置为 True。 |
| .sum(axis=0, skipna=True, level=None, numeric_only=None, min_count=0) | 沿指定轴求和。空序列的默认值为 0，设置 `min_count=1` 可在列/行为空时返回 NaN 而非 0。 |
| .mean(axis=0, skipna=True, level=None, numeric_only=None, min_count=0) | 沿指定轴求平均值。 |
| .drop_duplicates(subset=None, keep='first', ignore_index=False) | 返回删除了重复行的 DataFrame。使用 `subset` 指定要考虑的特定列。`keep` 可以是 `'first'`、`'last'` 或 `False`（删除所有重复项）。设置 `ignore_index=True` 可重置索引。 |

表 22.1：DataFrame 章节方法

### 22.3 总结

在本章中，我们学习了如何诊断 DataFrame 中缺失数据的数量。在后面的章节中，我们将学习如何在 JetBrains 调查数据中填充缺失数据。在时间序列章节中，我们将研究处理顺序数据集中缺失数据的方法。

### 22.4 练习

使用你选择的数据集：

- 1. 找出哪些列存在缺失数据。



## 22. 处理缺失和重复数据

- 2. 计算每列的缺失值数量。
- 3. 计算每列的缺失值百分比。
- 4. 找出包含缺失数据的行。
- 5. 找出重复的行。

## 23. 对列和索引进行排序

在本章中，我们将探讨如何对列和索引值进行排序。

### 23.1 对列进行排序

`.sort_values` 方法可以按照任意列对数据框的行进行排序。在这个例子中，我们按政党名称的字母顺序进行排序：

```python
>>> pres.sort_values(by='Party')
        President  ... Quartile
Seq.                     ...
22/24     Grover Cleveland  ...   3rd
32  Franklin D. Roosevelt  ...   1st
17         Andrew Johnson  ...   4th
33      Harry S. Truman  ...   1st
15       James Buchanan  ...   4th
...         ...  ...   ...
18     Ulysses S. Grant  ...   3rd
45         Donald Trump  ...   4th
13      Millard Fillmore  ...   4th
12       Zachary Taylor  ...   3rd
9   William Henry Harrison  ...   4th

[44 rows x 25 columns]
```

你也可以按多列进行排序，并指定每列是按升序（默认）还是降序排序。这里我们先按*Party*列的字母升序排序，再按*Average_rank*列的降序排序：

```python
>>> (pres
...   .sort_values(by=['Party', 'Average_rank'],
...                  ascending=[True, False])
...  )
       President       Party  ... Average_rank  Quartile
Seq.                          ...
17    Andrew Johnson  Democratic  ...           44       4th
15    James Buchanan  Democratic  ...           43       4th
14    Franklin Pierce  Democratic  ...           41       4th
39       Jimmy Carter  Democratic  ...           27       3rd
8     Martin Van Buren  Democratic  ...           25       3rd
...         ...           ...   ...          ...       ...
26  Theodore Roosevelt  Republican  ...            4       1st
16    Abraham Lincoln  Republican  ...            3       1st
13      Millard Fillmore  Whig  ...           39       4th
9   William Henry Harrison  Whig  ...           38       4th
12       Zachary Taylor  Whig  ...           30       3rd

[44 rows x 25 columns]
```

与内置的 `sorted` 函数类似，你可以向 `.sort_values` 方法提供一个键函数，以确定如何对排序列进行排序。让我们按总统的姓氏对行进行排序。我们将使用 `.str.split` 来分隔名字的各个部分：

```python
>>> (pres
...    .President
...    .str.split()
...    )
Seq.
1       [George, Washington]
2             [John, Adams]
3       [Thomas, Jefferson]
4        [James, Madison]
5        [James, Monroe]
...
41   [George, H., W., Bush]
42             [Bill, Clinton]
43       [George, W., Bush]
44        [Barack, Obama]
45        [Donald, Trump]
Name: President, Length: 44, dtype: object
```

这是一个适合使用 `.apply` 的场景（另一个提示是我们在处理字符串，这不是向量化操作。）每个值都是一个 Python 列表，我们需要最后一个值：

```python
>>> (pres
...    .President
...    .str.split()
...    .apply(lambda val: val[-1])
...    )
Seq.
1       Washington
2             Adams
3       Jefferson
4        Madison
5        Monroe
...
41             Bush
42          Clinton
43             Bush
44             Obama
45             Trump
Name: President, Length: 44, dtype: object
```

太好了，我们只需要把这个逻辑放入键函数中：

```python
>>> (pres
...    .sort_values(by='President',
...                 key=lambda name_ser: name_ser
...                         .str.split()
...                         .apply(lambda val:val[-1]))
...    )
```

| President | Party | Quartile |
| :--- | :--- | :--- |
| Abraham Lincoln | Republican | 1st |
| Andrew Jackson | Democratic | 2nd |
| Andrew Johnson | Democratic | 4th |
| Barack Obama | Democratic | 2nd |
| Benjamin Harrison | Republican | 4th |
| William Henry Harrison | Whig | 4th |
| William Howard Taft | Republican | 2nd |
| William McKinley | Republican | 2nd |
| Woodrow Wilson | Democratic | 2nd |
| Zachary Taylor | Whig | 3rd |

[44 rows x 24 columns]

### 23.2 对列顺序进行排序

如果你想对列进行排序，可以使用 `.sort_index` 方法，并适当地设置 axis 的值：

```python
>>> pres.sort_index(axis='columns')
Ability_to_compromise ... Willing_to_take_risks
Seq. ...
1 2 ... 6
2 31 ... 14
3 14 ... 5
4 6 ... 15
5 7 ... 16
... ... ...
41 13 ... 27
42 3 ... 17
43 28 ... 20
44 16 ... 23
45 42 ... 25

[44 rows x 25 columns]
```

> 我发现自己并不经常使用这个方法，除非我有一个包含字符串值的索引（我们稍后会看到）。

### 23.3 设置和排序索引

你可以使用 `.set_index` 将一列数据添加到索引中。你可能希望接着对索引进行排序：

```python
>>> (pres
... .set_index('President')
... .sort_index()
... )
```

| President | Party | Background | ... | Average_rank | Quartile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Abraham Lincoln | Republican | 28 | ... | 3 | 1st |
| Andrew Jackson | Democratic | 37 | ... | 19 | 2nd |
| Andrew Johnson | Democratic | 42 | ... | 44 | 4th |
| Barack Obama | Democratic | 24 | ... | 17 | 2nd |
| Benjamin Harrison | Republican | 33 | ... | 36 | 4th |
| William Henry Harrison | Whig | 22 | ... | 38 | 4th |
| William Howard Taft | Republican | 12 | ... | 22 | 2nd |
| William McKinley | Republican | 29 | ... | 20 | 2nd |
| Woodrow Wilson | Democratic | 8 | ... | 12 | 2nd |
| Zachary Taylor | Whig | 30 | ... | 30 | 3rd |

[44 rows x 24 columns]

如果你对一个包含重复字符串索引值的索引进行排序，那么你就可以按索引进行切片。如果你没有对索引进行排序，你将会得到一个 KeyError：

```python
>>> (pres
... .set_index('Party')
... .loc['Democratic':'Republican']
... )
Traceback (most recent call last):
  ...
KeyError: "Cannot get left slice bound for non-unique label: 'Democratic'"
```

对索引进行排序后，我们就可以按名称对索引进行切片：

```python
>>> (pres
... .set_index('Party')
... .sort_index()
... .loc['Democratic':'Republican']
... )
```

| Party | President | Background | ... | Average_rank | Quartile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Democratic | Grover Cleveland | 26 | ... | 23 | 3rd |
| Democratic | Franklin D. Roosevelt | 6 | ... | 2 | 1st |
| Democratic | Andrew Johnson | 42 | ... | 44 | 4th |
| Democratic | Harry S. Truman | 31 | ... | 9 | 1st |
| Democratic | James Buchanan | 36 | ... | 43 | 4th |
| Republican | Theodore Roosevelt | 5 | ... | 4 | 1st |
| Republican | William McKinley | 29 | ... | 20 | 2nd |
| Republican | Benjamin Harrison | 33 | ... | 36 | 4th |
| Republican | Ulysses S. Grant | 20 | ... | 24 | 3rd |
| Republican | Donald Trump | 43 | ... | 42 | 4th |

[41 rows x 24 columns]

| 方法 | 描述 |
| :--- | :--- |
| `.sort_values(by, axis=0, ascending=True, kind='quicksort', na_position='last', ignore_index=False, key=None)` | 返回沿轴排序后的数据框。使用 `by` 指定列（字符串）或列列表（当 axis=0 时）。如果仅排序单列，可以使用 `kind='mergesort'` 或 `kind='stable'` 进行稳定排序。键函数接受一个序列，并应返回一个具有相同索引的序列。 |
| `.sort_index(axis=0, level=None, ascending=True, kind='quicksort', na_position='last', sort_remaining=True, ignore_index=False, key=None)` | 返回索引（axis=0）或列（axis=1）已排序的数据框。可以使用 `level` 指定单个或多个级别。可以使用 `ascending` 指定每个级别的排序方向。`ignore_index` 可以重置索引。键函数接受一个索引，并应返回一个索引。对于多级索引，每个索引会独立传递给该函数。 |
| `.set_index(keys, drop=True, append=False, verify_integrity=False)` | 返回带有新索引的数据框。`keys` 参数可以是列名、索引标签的序列（或 numpy 数组），或列名或序列的列表。`drop` 参数表示是否删除用于索引的列。`append` 参数允许你添加额外的索引级别。你可以通过设置 `verify_integrity=True` 来检查重复的索引值。 |
| `.loc` | 用于通过索引和列名进行索引访问的属性。切片使用闭区间（包含起点和终点）。 |

#### 表 23.1：数据框排序和索引方法

### 23.4 总结

在本章中，我们展示了如何对索引和列进行排序。如果你想根据任意值进行排序，可以使用 `key` 参数来确定排序方式。你也可以按多个列排序，并控制排序的方向。如果索引包含字符串，对索引进行排序就特别有用，因为排序后，你就可以按字符串值（或子字符串）进行切片。

### 23.5 练习

使用你选择的数据集：

- 1. 对索引进行排序。
- 2. 将索引设置为一个字符串列，对该索引进行排序，然后按索引值的子字符串进行切片。
- 3. 按单个列排序。
- 4. 按单个列进行降序排序。
- 5. 按两个列排序。
- 6. 按字符串列的最后一个字母排序。



## 第24章：筛选与索引操作

我喜欢将数据存储在列中，而非索引中。但有时你也需要操作索引。本章将探讨一些更改索引的操作，以及由此产生的操作。随后，我们将学习如何根据索引名称和位置（以及列名称和位置）来提取数据。

### 24.1 重命名索引

在这个例子中，我们将使用 `.rename` 方法来更新索引值。该方法接受一个函数，该函数接收当前值并返回一个新值。这里，我们将使用总统姓名的首字母：

```
>>> def name_to_initial(val):
...     names = val.split()
...     return ' '.join([f'{names[0][0]}.', *names[1:]])

>>> (pres
... .set_index('President')
... .rename(name_to_initial)
... )
```

| President | Party | ... | Quartile |
|---|---|---|---|
| G. Washington | Independent | ... | 1st |
| J. Adams | Federalist | ... | 2nd |
| T. Jefferson | Democratic-Republican | ... | 1st |
| J. Madison | Democratic-Republican | ... | 1st |
| J. Monroe | Democratic-Republican | ... | 1st |
| ... | ... | ... | ... |
| G. H. W. Bush | Republican | ... | 2nd |
| B. Clinton | Democratic | ... | 2nd |
| G. W. Bush | Republican | ... | 3rd |
| B. Obama | Democratic | ... | 2nd |
| D. Trump | Republican | ... | 4th |

[44 rows x 24 columns]

### 24.2 重置索引

如果你想要一个单调递增的整数索引来表示数据框，可以使用 `.reset_index` 方法：

```
>>> (pres
...    .set_index('President')
...    .reset_index()
... )
```

| President | Party | ... | Average_rank | Quartile |
|---|---|---|---|---|
| George Washington | Independent | ... | 1 | 1st |
| John Adams | Federalist | ... | 13 | 2nd |
| Thomas Jefferson | Democratic-Republican | ... | 5 | 1st |
| James Madison | Democratic-Republican | ... | 7 | 1st |
| James Monroe | Democratic-Republican | ... | 8 | 1st |
| ... | ... | ... | ... | ... |
| George H. W. Bush | Republican | ... | 21 | 2nd |
| Bill Clinton | Democratic | ... | 15 | 2nd |
| George W. Bush | Republican | ... | 33 | 3rd |
| Barack Obama | Democratic | ... | 17 | 2nd |
| Donald Trump | Republican | ... | 42 | 4th |

[44 rows x 25 columns]

### 24.3 数据框索引、筛选与查询

我们已经了解了如何使用布尔数组对序列进行索引并限制其返回结果。我们也可以对数据框执行相同操作。让我们找出 *Average_rank* 低于10的总统。首先，我们将创建一个布尔数组，其中列 *Average_rank* 的值小于10。然后，我们将使用这个布尔数组对数据框进行索引：

```
>>> lt10 = pres.Average_rank < 10
>>> pres[lt10]
```

| President | ... | Quartile |
|---|---|---|
| George Washington | ... | 1st |
| Thomas Jefferson | ... | 1st |
| James Madison | ... | 1st |
| James Monroe | ... | 1st |
| Abraham Lincoln | ... | 1st |
| Theodore Roosevelt | ... | 1st |
| Franklin D. Roosevelt | ... | 1st |
| Harry S. Truman | ... | 1st |
| Dwight D. Eisenhower | ... | 1st |

[9 rows x 25 columns]

让我们再添加一个条件，如果他们是共和党人：

```
>>> pres[lt10 & (pres.Party == 'Republican')]
```

| President | Party | ... | Average_rank | Quartile |
|---|---|---|---|---|
| Abraham Lincoln | Republican | ... | 3 | 1st |
| Theodore Roosevelt | Republican | ... | 4 | 1st |
| Dwight D. Eisenhower | Republican | ... | 6 | 1st |

[3 rows x 25 columns]

> **注意**
>
> 在索引操作中组合条件时要小心。如果我们内联上述操作，会得到不同的结果：
>
> ```
> >>> pres[pres.Average_rank < 10 & pres.Party == 'Republican']
> Traceback (most recent call last):
>   ...
> TypeError: unsupported operand type(s) for &: 'int' and 'Categorical'
> ```
>
> 这是因为 `&` 运算符的优先级高于 `>=`。因此，上述操作实际上等同于执行 `pres.Average_rank < (10 & pres.Party == 'Republican')`。让我们看看这会产生什么结果：
>
> ```
> >>> 10 & pres.Party == 'Republican'
> Traceback (most recent call last):
>   ...
> TypeError: unsupported operand type(s) for &: 'int' and 'Categorical'
> ```
>
> 有时，如果你比较的不是分类数据，这里会返回一个结果，但由于优先级问题，你可能得不到想要的答案。
>
> 这里要记住的是，如果在索引操作中内联多个条件，你应该始终将它们放在括号中：

```
>>> pres[(pres.Average_rank < 10) & (pres.Party == 'Republican')]
          President     Party  ...  Average_rank  Quartile
Seq.                                                    ...
16   Abraham Lincoln  Republican  ...            3       1st
26  Theodore Roosevelt  Republican  ...            4       1st
34  Dwight D. Eisenhower  Republican  ...            6       1st
[3 rows x 25 columns]
```

数据框有一个独特的方法（在序列中找不到），即 `.query` 方法。我们无需创建布尔数组，而是创建一个类似SQL的字符串，在其中指定我们想要的条件：

```
>>> pres.query('Average_rank < 10 and Party == "Republican"')
          President     Party  ...  Average_rank  Quartile
Seq.                                                    ...
16   Abraham Lincoln  Republican  ...            3       1st
26  Theodore Roosevelt  Republican  ...            4       1st
34  Dwight D. Eisenhower  Republican  ...            6       1st
[3 rows x 25 columns]
```

在 `.query` 中，我们可以使用 `and` 或 `or`，这与我们想要组合布尔数组时需要使用 `&` 不同（同样，在 `.query` 中也可以使用 `or` 和 `not`）。我们也无需过多担心优先级和括号问题。

如果你有一个现有的变量，并想在字符串中引用它，可以在变量前加上 `@`：

```
>>> lt10 = pres.Average_rank < 10
>>> pres.query('@lt10 and Party == "Republican"')
          President     Party  ...  Average_rank  Quartile
Seq.                                                    ...
16   Abraham Lincoln  Republican  ...            3       1st
26  Theodore Roosevelt  Republican  ...            4       1st
34  Dwight D. Eisenhower  Republican  ...            6       1st
[3 rows x 25 columns]
```

#### .query 方法

`mpg`

| | make | year | city08 | highway08 |
|---|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 19 | 25 |
| 1 | Ferrari | 1985 | 9 | 14 |
| 2 | Dodge | 1985 | 23 | 33 |
| 3 | Dodge | 1985 | 10 | 12 |
| 4 | Subaru | 1993 | 17 | 23 |
| 41139 | Subaru | 1993 | 19 | 26 |
| 41140 | Subaru | 1993 | 20 | 28 |
| 41141 | Subaru | 1993 | 18 | 24 |
| 41142 | Subaru | 1993 | 18 | 24 |
| 41143 | Subaru | 1993 | 16 | 21 |

```
makes = ['Ford', 'Toyota']  # 使用 @ 引用变量
(mpg
  .query("make.isin(@makes) and city08 > 50"))
```

| | make | year | city08 | highway08 |
|---|---|---|---|---|
| 7139 | Toyota | 2000 | 81 | 64 |
| 8143 | Toyota | 2001 | 81 | 64 |
| 8144 | Ford | 2001 | 74 | 58 |
| 9212 | Toyota | 2002 | 87 | 69 |
| 10329 | Toyota | 2003 | 87 | 69 |
| 34286 | Toyota | 2019 | 52 | 48 |
| 34287 | Toyota | 2019 | 58 | 53 |
| 34307 | Toyota | 2019 | 55 | 53 |
| 34341 | Toyota | 2020 | 53 | 52 |
| 34644 | Toyota | 2020 | 55 | 53 |

*Series 不支持此方法！*

图 24.1：`.query` 方法允许你在字符串中调用方法、包含变量以及组合条件表达式。

### 24.4 按位置索引

`.iloc` 属性使我们能够从数据框中提取行和列。这里我们提取位置为1的行。请注意，它会将结果作为序列返回（即使它代表一行）：

```
>>> pres.iloc[1]
President                      John Adams
Party                      Federalist
Background                             3
Imagination                           13
Integrity                              4
...
Avoid_crucial_mistakes                16
Experts'_view                         10
Overall                               14
Average_rank                          13
Quartile                              2nd
Name: 2, Length: 25, dtype: object
```

#### 数据框的 .iloc 属性

`mpg`

| | make | year | city08 | highway08 |
|---|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 19 | 25 |
| 1 | Ferrari | 1985 | 9 | 14 |
| 2 | Dodge | 1985 | 23 | 33 |
| 3 | Dodge | 1985 | 10 | 12 |
| 4 | Subaru | 1993 | 17 | 23 |
| 41139 | Subaru | 1993 | 19 | 26 |
| 41140 | Subaru | 1993 | 20 | 28 |
| 41141 | Subaru | 1993 | 18 | 24 |
| 41142 | Subaru | 1993 | 18 | 24 |
| 41143 | Subaru | 1993 | 16 | 21 |

```
(mpg.iloc[[0, 10, 100], [2, 0]])
```

| | city08 | make |
|---|---|---|
| 0 | 19 | Alfa Romeo |
| 10 | 23 | Toyota |
| 100 | 10 | Rolls-Royce |

图 24.2：使用 `.iloc` 按位置选择行和列。请注意，Python 的索引从0开始，所以0是第一个条目，1是第二个，依此类推。

在下一个例子中，我们不是传递标量位置，而是将位置1放入一个列表中传递。有时你会听到人们说使用“嵌套列表”。严格来说，这不是一个嵌套列表。它是一个索引操作（外层方括号）包含一个列表（内层方括号）。它不返回序列，而是返回一个包含单行的数据框：

```
>>> pres.iloc[[1]]
            President        Party  ... Average_rank  Quartile
Seq.                       ...                             
2        John Adams  Federalist  ...           13        2nd

[1 rows x 25 columns]
```

我们也可以传递切片和列表：

```
>>> pres.iloc[[0, 5, 10]]
                President  ...  Quartile
Seq.                       ...         
1        George Washington  ...       1st
6       John Quincy Adams  ...       2nd
11          James K. Polk  ...       1st

[3 rows x 25 columns]

>>> pres.iloc[0:11:5]
                President  ...  Quartile
Seq.                       ...         
1        George Washington  ...       1st
6       John Quincy Adams  ...       2nd
```



# 24. 筛选与索引操作

最后，你可以向索引操作传入一个函数。该函数接收一个数据框，并应返回适用于 `.iloc` 的有效选项。以下两种操作应产生相同的结果：

```python
>>> pres.iloc[[0, 5, 10]]
              President  ...    Quartile
Seq.  ...   
1     George Washington  ...         1st
6     John Quincy Adams  ...         2nd
11        James K. Polk  ...         1st

[3 rows x 25 columns]

>>> pres.iloc[lambda df: [0,5,10]]
              President  ...    Quartile
Seq.  ...   
1     George Washington  ...         1st
6     John Quincy Adams  ...         2nd
11        James K. Polk  ...         1st

[3 rows x 25 columns]
```

到目前为止，这看起来与在序列上进行索引非常相似。但请记住，数据框是二维的。我们一直在传入一个*行索引器*，但我们也可以传入一个*列索引器*。你将列索引器放在行索引器之后，用逗号分隔。
这里我们只提取第二列（位置索引 1）。因为对于列索引器我们使用的是标量，所以它将返回一个序列：

```python
>>> pres.iloc[[0, 5, 10], 1]
Seq.
1               Independent
6      Democratic-Republican
11                Democratic
Name: Party, dtype: category
Categories (6, object): ['Democratic', 'Democratic-Republican', ... 
                        'Republican', 'Whig']
```

如果我们希望结果是一个数据框（即使它只有一列），我们需要为列索引器传入一个列表：

```python
>>> pres.iloc[[0, 5, 10], [1]]
                     Party
Seq.
1               Independent
6      Democratic-Republican
11                Democratic
```

我们也可以向列索引器传入列列表或切片。如果我们想包含所有行，但只筛选列，则传入 `:` 作为行索引器以选择所有行：

```python
>>> pres.iloc[:, [1, 2]]
              Party  Background
Seq. 
1          Independent        7
2             Federalist        3
3  Democratic-Republican        2
4  Democratic-Republican        4
5  Democratic-Republican        9
...                 ...       ...
41            Republican       10
42             Democratic       21
43            Republican       17
44             Democratic       24
45            Republican       43

[44 rows x 2 columns]

>>> pres.iloc[:, 1:3]
            Party  Background
Seq.                             
1       Independent           7
2        Federalist           3
3  Democratic-Republican       2
4  Democratic-Republican       4
5  Democratic-Republican       9
...                 ...       ...
41            Republican       10
42             Democratic       21
43            Republican       17
44             Democratic       24
45            Republican       43

[44 rows x 2 columns]
```

### 24.5 按名称索引

让我们探索在数据框上按索引条目名称进行索引。这通过 `.loc` 上的索引实现。如果你对 `.loc` 和 `.iloc` 感到困惑，只需记住 `.iloc` 是按位置索引，计算机程序通常使用变量 `i` 来表示索引位置。
需要注意的一点是在处理整数索引时 `.iloc` 和 `.loc` 的区别。特别是，切片行为不同。使用 `.iloc` 进行切片遵循半开区间（包含第一个索引但不包含最后一个）。使用 `.loc` 进行切片遵循闭区间（包含起始和结束索引）。（我知道我们在序列章节中提过这一点，但由于它可能令人困惑，所以值得重复说明）。
我将在下面的示例中尝试切出从 1 到 5 的索引名称。因为我使用的是 `.loc`，这将匹配名称。然而，索引不是整数索引，所以这会失败（我们将 Seq 列设为索引，而它包含条目 "22/24"，导致 pandas 将其保留为字符串）：

```python
>>> pres.loc[1:5]
Traceback (most recent call last):
  ...
TypeError: cannot do slice indexing on Index with these
indexers [1] of type int
```

让我们用字符串再试一次：

```python
>>> pres.loc['1':'5']
              President ... Quartile
Seq.                                  
1       George Washington ...      1st
2            John Adams ...      2nd
3      Thomas Jefferson ...      1st
4         James Madison ...      1st
5         James Monroe ...      1st
```

# 数据框的 .loc 属性

与此形成对比的是位置切片。这将返回从第二个位置开始的四行（按位置，忽略名称）：

```python
>>> pres.iloc[1:5]
         President ... Quartile
Seq.        ...       ...
2        John Adams ...      2nd
3    Thomas Jefferson ...      1st
4     James Madison ...      1st
5     James Monroe ...      1st

[4 rows x 25 columns]
```

让我们稍微转换一下视角，看看一个列中包含字符串条目的数据框。我打算将政党放入索引，然后提取所有的辉格党条目：

```python
>>> (pres
...     .set_index('Party')
...     .loc['Whig']
... )
          President  Background ... Average_rank  Quartile
Party     ...       ...
Whig    William Henry Harrison     22 ...            38        4th
Whig           Zachary Taylor     30 ...            30        3rd
Whig        Millard Fillmore     40 ...            39        4th

[3 rows x 24 columns]
```

注意，即使我们为索引名称使用了标量值，这也会返回一个数据框。实际上，如果我们传入一个列表，它会返回相同的结果：

```python
>>> (pres
...    .set_index('Party')
...    .loc[['Whig']]
... )
```

```
Party      President           Background  ...  Average_rank  Quartile
Whig  William Henry Harrison           22  ...            38        4th
Whig            Zachary Taylor           30  ...            30        3rd
Whig         Millard Fillmore           40  ...            39        4th

[3 rows x 24 columns]
```

这是因为 *Whig* 有多个条目。这是需要谨慎处理的领域之一。例如，*Federalist* 政党只有一个条目。所以如果你用那个名字索引，使用标量会返回一个序列，而使用列表则返回一个数据框：

```python
>>> (pres
...    .set_index('Party')
...    .loc['Federalist']
... )
President           John Adams
Background                  3
Imagination                 13
Integrity                    4
Intelligence                 4
...
Avoid_crucial_mistakes      16
Experts'_view               10
Overall                     14
Average_rank                13
Quartile                    2nd
Name: Federalist, Length: 24, dtype: object

>>> (pres
...    .set_index('Party')
...    .loc[['Federalist']]
... )
```

```
Party         President  Background  ...  Average_rank  Quartile
Federalist     John Adams           3  ...            13        2nd

[1 rows x 24 columns]
```

还有一件事是使用字符串索引进行切片。有两点要记住：

-   如果你想切片，请先对索引进行排序。
-   你可以使用部分值进行切片。

如果你在切片前不对索引进行排序，你会得到一个错误：

```python
>>> (pres
...    .set_index('Party')
...    .loc['Democratic':'Independent']
... )
Traceback (most recent call last):

  File "<stdin>", line 1, in <module>

KeyError: "Cannot get left slice bound for non-unique label: 'Democratic'"
```

如果你对索引进行排序，你会得到结果：

```python
>>> (pres
...    .set_index('Party')
...    .sort_index()
...    .loc['Democratic':'Independent']
... )
```

```
Party                President          Quartile
Democratic        Grover Cleveland           3rd
Democratic    Franklin D. Roosevelt          1st
Democratic           Andrew Johnson          4th
Democratic       Harry S. Truman             1st
Democratic          James Buchanan           4th
...                    ...                  ...
Democratic-Republican  James Madison         1st
Democratic-Republican  Thomas Jefferson      1st
Federalist            John Adams             2nd
Independent        George Washington         1st
Independent            John Tyler            4th

[22 rows x 24 columns]
```

注意你也可以在已排序的索引上使用部分字符串：

```python
>>> (pres
...    .set_index('President')
...    .sort_index()
...    .loc['C':'Thomas Jefferson', 'Party':'Integrity']
... )
```

```
President               Party      Integrity
Calvin Coolidge        Republican        17
Chester A. Arthur      Republican        37
Donald Trump           Republican        44
Dwight D. Eisenhower   Republican         5
Franklin D. Roosevelt  Democratic        16
...                    ...              ...
Richard Nixon          Republican        43
Ronald Reagan          Republican        24
Rutherford B. Hayes    Republican        32
Theodore Roosevelt     Republican         8
Thomas Jefferson  Democratic-Republican    14

[31 rows x 4 columns]
```

你不能在分类索引上使用部分字符串：

```python
>>> (pres
...    .set_index('Party')
...    .sort_index()
...    .loc['D':'J']
```



### 24.6. 使用函数与 .loc 进行筛选

```
... )
Traceback (most recent call last):
  ...
KeyError: 'D'
```

如果你将分类索引转换为字符串索引，就可以使用部分字符串：

```
>>> (pres
...     .assign(Party=pres.Party.astype(str))
...     .set_index('Party')
...     .sort_index()
...     .loc['D':'J']
... )
President ... Quartile
Party ...
Democratic Grover Cleveland ... 3rd
Democratic Franklin D. Roosevelt ... 1st
Democratic Andrew Johnson ... 4th
Democratic Harry S. Truman ... 1st
Democratic James Buchanan ... 4th
... ... ...
Democratic-Republican James Madison ... 1st
Democratic-Republican Thomas Jefferson ... 1st
Federalist John Adams ... 2nd
Independent George Washington ... 1st
Independent John Tyler ... 4th

[22 rows x 24 columns]
```

你也可以对列进行切片（如果列已排序）：

```
>>> (pres
...     .set_index('President')
...     .sort_index()
...     .sort_index(axis='columns')
...     .loc['C':'Thomas Jefferson', 'B':'D']
... )
Background ... Court_appointments
President ...
Calvin Coolidge 32 ... 31
Chester A. Arthur 41 ... 33
Donald Trump 43 ... 40
Dwight D. Eisenhower 11 ... 5
Franklin D. Roosevelt 6 ... 2
... ... ...
Richard Nixon 16 ... 32
Ronald Reagan 27 ... 18
Rutherford B. Hayes 35 ... 27
Theodore Roosevelt 5 ... 9
Thomas Jefferson 2 ... 7

[31 rows x 3 columns]
```

你应该知道，你可以向 .loc 传入布尔数组和函数。这里，我选择平均排名小于十的行和前三列：

```
>>> (pres
.... .loc[pres.Average_rank < 10, lambda df_: df_.columns[:3]]
... )
```

| 序号 | 总统 | 政党 | 背景 |
|---|---|---|---|
| 1 | George Washington | Independent | 7 |
| 3 | Thomas Jefferson | Democratic-Republican | 2 |
| 4 | James Madison | Democratic-Republican | 4 |
| 5 | James Monroe | Democratic-Republican | 9 |
| 16 | Abraham Lincoln | Republican | 28 |
| 26 | Theodore Roosevelt | Republican | 5 |
| 32 | Franklin D. Roosevelt | Democratic | 6 |
| 33 | Harry S. Truman | Democratic | 31 |
| 34 | Dwight D. Eisenhower | Republican | 11 |
```

向 .loc 传递函数的一个优点是，函数将接收数据框的当前状态。如果你在操作链中使用 .loc，列名或行可能已经更改，因此，如果基于开始操作链的原始数据框进行筛选，你可能无法获取所需的数据。

### 24.7 .query 与 .loc

在 pandas 中，做事情的方法通常不止一种。你可能想知道应该使用 .query 还是 .loc。

如果你进行了大量的链式操作（我推荐这样做），.query 的优势在于它作用于中间数据框。有人可能会争辩说 .loc 也是如此，但在使用布尔数组与 .loc 时，用户通常插入基于原始数据而非中间数据的布尔数组。你需要使用函数与 .loc 结合才能访问原始数据框。

另一方面，.query 不支持列选择，但 .loc 支持。我认为你不应该只学习其中一个而忽略另一个。两者都学，然后根据你的需求判断哪个更合适。

| 方法 | 描述 |
|---|---|
| `.rename(mapper=None, index=None, columns=None, axis=0, copy=True, level=None, errors='ignore')` | 更改轴标签。将列或索引作为字典（将旧值映射到新值）或函数（接受旧值并返回新值）传递。 |
| `.reset_index(level=None, drop=False, col_level=0, col_fill='')` | 返回一个具有新索引（或新级别）的数据框。要删除某个级别，请通过 level 指定（按位置或名称）。位置 0 是最外层级别，依此类推。或者，-1 是最内层级别。索引值会移动到列中，如果 drop=True 则会被删除。col_level 决定在多列级别情况下索引标签的位置，其他级别将获得 col_fill 的值。 |
| `.set_index(keys, drop=True, append=False, verify_integrity=False)` | 返回一个具有新索引的数据框。keys 参数可以是列名、用于索引的标签序列（或 numpy 数组），或列名或序列的列表。drop 参数指示是否删除用作索引的列。append 参数允许你添加额外的索引级别。你可以通过设置 verify_integrity=True 来检查重复的索引值。 |
| `.sort_index(axis=0, level=None, ascending=True, kind='quicksort', na_position='last', sort_remaining=True, ignore_index=False, key=None)` | 返回一个索引（axis=0）或列（axis=1）已排序的数据框。可以使用 levels 指定单个级别或多个级别。可以使用 ascending 指定每个级别的排序方向。选择轴（默认是 axis=0）。使用 by 指定列（字符串）或列列表（对于 axis=0）。如果只对一列排序，可以使用 kind='mergesort' 或 kind='stable' 进行稳定排序。可以使用 ignore_index 重置索引。key 函数接受一个索引并应返回一个索引；对于多级索引，每个索引会单独传递给函数。 |
| `.query(expr)` | 计算表达式以筛选数据框。通过在其前加上 @ 来引用变量。在包含空格的列名周围使用反引号。 |
| `.iloc` | 通过索引和列位置进行索引的属性。切片使用半开区间（包含起点但不包含终点）。 |
| `.loc` | 通过索引和列名进行索引的属性。切片使用闭区间（包含起点和终点）。 |

表 24.1：数据框筛选与索引方法

### 24.8 总结

在本章中，我们探讨了重命名索引。然后我们看到了如何根据名称或位置提取行和列。

### 24.9 练习

使用你选择的数据集：

1.  按名称提取前两行。
2.  按位置提取前两行。
3.  按名称提取最后两列。
4.  按位置提取最后两列。

# 第 25 章：使用数据框绘图

我喜欢 pandas 的一个特点是与 Matplotlib 的集成。这种集成使得创建各种图表变得容易，只要你了解想要什么类型的图表。在本章中，我们将探讨 pandas 的内置绘图功能。

### 25.1 折线图

数据框有一个 .plot 属性，你可以用来绘图。折线图很容易创建。请记住，pandas 会将索引绘制在 x 轴上，每列将是自己的线条。这是一个默认图表。它有点难以处理，但沿着 x 轴是总统（从第一位到最后一位）。每条线代表分数从一位总统到另一位总统的变化：

```
>>> pres.plot().legend(bbox_to_anchor=(1,1))
```

让我们制作另一个更复杂的折线图。每条线将跟踪一位总统的分数。如果我们想让每条线代表一位总统，那么每列就需要代表总统的数据。

我将向你展示我如何构建这个。让我们将操作链接起来。我们需要将总统的名字放入索引中：

```
>>> (pres
...    .set_index('President')
... )
              Party  ... Quartile
President            ...        
George Washington     Independent  ...      1st
John Adams            Federalist   ...      2nd
Thomas Jefferson      Democratic-Republican ... 1st
James Madison         Democratic-Republican ... 1st
James Monroe          Democratic-Republican ... 1st
...                   ... ...      ...
George H. W. Bush     Republican   ...      2nd
Bill Clinton          Democratic   ...      2nd
George W. Bush        Republican   ...      3rd
Barack Obama          Democratic   ...      2nd
Donald Trump          Republican   ...      4th

[44 rows x 24 columns]
```

接下来，我们将筛选出想要的列（我们还将每隔一位总统移除，以便图表有一些喘息空间）：



## 25. 使用数据框进行绘图

![](img/45632ceba5f37f31e6cc5c395788bbc9_225_0.png)

图 25.1：每条线代表一个类别，展示了它如何随总统更迭而变化。

```python
>>> (pres
...     .set_index('President')
...     .loc[::2, 'Background':'Overall']
... )
                  Background   ...    Overall
President               ...   ...        ...
George Washington         7   ...          1
Thomas Jefferson          2   ...          5
James Monroe              9   ...          8
Andrew Jackson           37   ...         19
William Henry Harrison   22   ...         39
                      ...   ...        ...
Lyndon B. Johnson        15   ...         16
Gerald Ford              18   ...         27
Ronald Reagan            27   ...         13
Bill Clinton             21   ...         15
Barack Obama             24   ...         17

[22 rows x 21 columns]
```

接下来，让我们使用 .T 转置结果：

```python
>>> (pres
...     .set_index('President')
...     .loc[::2, 'Background':'Overall']
...     .T
... )
```

## .plot 方法

mpg

| | make | year | city08 | highway08 |
|---|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 19 | 25 |
| 1 | Ferrari | 1985 | 9 | 14 |
| 2 | Dodge | 1985 | 23 | 33 |
| 3 | Dodge | 1985 | 10 | 12 |
| 4 | Subaru | 1993 | 17 | 23 |
| 41139 | Subaru | 1993 | 19 | 26 |
| 41140 | Subaru | 1993 | 20 | 28 |
| 41141 | Subaru | 1993 | 18 | 24 |
| 41142 | Subaru | 1993 | 18 | 24 |
| 41143 | Subaru | 1993 | 16 | 21 |

```python
(mpg
.groupby('year')
.mean()
.plot())
```

将每一列与索引一起绘制！

![](img/45632ceba5f37f31e6cc5c395788bbc9_226_0.png)

图 25.2：你也可以调用 .plot 属性。默认情况下，它将创建一个折线图，将每个数值列与索引一起绘制。`kind` 属性指定图表类型。我建议使用特定的绘图类型属性，而不是使用 `kind`。

## 25. 使用数据框进行绘图

![](img/45632ceba5f37f31e6cc5c395788bbc9_227_0.png)

```
President       George Washington ... Barack Obama
Background                       7 ...          24
Imagination                      7 ...          11
Integrity                        1 ...          13
Intelligence                    10 ...           9
Luck                             1 ...          15
...                            ... ...         ...
Domestic_accomplishments        2 ...          13
Foreign_policy_accomplishments  2 ...          20
Avoid_crucial_mistakes           1 ...          10
Experts'_view                   2 ...          11
Overall                          1 ...          17

[21 rows x 22 columns]
```

这些数据看起来不错。每一列将成为一条独立的线。让我们绘制它：

```python
>>> (pres
...    .set_index('President')
...    .loc[::2, 'Background':'Overall']
...    .T
...    .plot()
...    )
```

这是个不错的开始，但我们可以做得更好。让我们清理一下这个图表。因为 pandas 利用了 Matplotlib，我将使用该库的一些功能：

![](img/45632ceba5f37f31e6cc5c395788bbc9_228_0.png)

图 25.4：为每位总统绘制的、经过整理的折线图。

- 标记每个属性
- 旋转属性标签
- 移动图例
- 为 y 轴添加标签

```python
>>> import matplotlib.pyplot as plt
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> (pres
...    .set_index('President')
...    .loc[::2, 'Background':'Overall']
...    .T
...    .plot(ax=ax, rot=45).legend(bbox_to_anchor=(1,1))
... )
>>> ax.set_xticks(range(21))
>>> ax.set_xticklabels(pres
...    .loc[::, 'Background':'Overall'].columns, ha='right')
>>> ax.set_ylabel('Rank')
```

这仍然有点难以阅读。通常，我们希望将注意力吸引到单条线上。让我们突出显示华盛顿。可视化专家常用的一个技巧是调暗其他颜色。我将使用 `.pipe` 方法创建一个颜色列表，以指示每条线的颜色：

```python
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> colors = []
>>> def set_colors(df):
...    for col in df.columns:
...        if 'George' in col:
...            colors.append('#990000')
...        else:
...            colors.append('#999999')
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_229_0.png)

图 25.5：为每位总统绘制的、经过整理的折线图，并突出了乔治·华盛顿。

```
...    return df

>>> (pres
...    .set_index('President')
...    .iloc[:2, 'Background':'Overall']
...    .T
...    .pipe(set_colors)
...    .plot(ax=ax, rot=45, color=colors)
...    .legend(bbox_to_anchor=(1,1))
... )
>>> ax.set_xticks(range(21))
>>> ax.set_xticklabels(pres
...    .loc[:,'Background':'Overall'].columns, ha='right')
>>> ax.set_ylabel('Rank')
```

### 25.2 条形图

让我们制作一个条形图，比较每位总统的4个属性。再次记住，pandas 会将索引绘制在 x 轴上。以下是数据：

```python
>>> (pres
...    .set_index('President')
...    .iloc[:, -5:-1]
... )
             Avoid_crucial_mistakes  ...  Average_rank
President          ...                     ...
George Washington                   1  ...            1
John Adams                         16  ...           13
Thomas Jefferson                    7  ...            5
James Madison                      11  ...            7
James Monroe                        6  ...            8
...                                ...  ...          ...
[39 rows x 3 columns]
```

George H. W. Bush | 17 | ... | 21
Bill Clinton | 30 | ... | 15
George W. Bush | 36 | ... | 33
Barack Obama | 10 | ... | 17
Donald Trump | 41 | ... | 42

[44 rows x 4 columns]

这是图表。每个值将作为总统标签上方的一个独立条形显示：

```python
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> (pres
... .set_index('President')
... .iloc[:, -5:-1]
... .plot.bar(rot=45, figsize=(12,4), ax=ax)
... )
>>> ax.set_xticklabels(labels=ax.get_xticklabels(), ha='right')
>>> ax.legend(bbox_to_anchor=(1,1))
```

通常，阅读*水平条形图*会更容易。我们不需要歪着头去读标签。通过将 `.bar` 改为 `.barh`，我们可以创建一个水平条形图：

```python
>>> (pres
... .set_index('President')
... .iloc[:, -5:]
... .plot.barh(figsize=(4,12))
... .legend(bbox_to_anchor=(1,1))
... )
```

### 25.3 散点图

散点图对于确定两个数值列之间的关系很有用。我们可以评估当一个值变化时，另一个值往往会发生什么。这是一个用于示例*Integrity*（诚信）和*Avoid crucial mistakes*（避免关键错误）之间关系的散点图：

```python
>>> (pres
... .plot.scatter(x='Integrity', y='Avoid_crucial_mistakes')
... )
```

看起来，随着诚信排名的下降，避免关键错误的排名也会下降。确实，皮尔逊相关系数也似乎表明了这一点：

```python
>>> pres.Integrity.corr(pres.Avoid_crucial_mistakes)
0.7455954897815362
```

我喜欢添加其他维度并按它们着色。让我们使用 `c` 参数指定着色列，按*Luck*（运气）来着色这个图：

```python
>>> (pres
... .plot.scatter(x='Integrity', y='Avoid_crucial_mistakes',
... c='Luck', cmap='viridis')
... )
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_231_0.png)

## .plot.barh 方法

mpg

| | make | year | city08 | highway08 |
|---|---|---|---|---|
| **0** | Alfa Romeo | 1985 | 19 | 25 |
| **1** | Ferrari | 1985 | 9 | 14 |
| **2** | Dodge | 1985 | 23 | 33 |
| **3** | Dodge | 1985 | 10 | 12 |
| **4** | Subaru | 1993 | 17 | 23 |
| **41139** | Subaru | 1993 | 19 | 26 |
| **41140** | Subaru | 1993 | 20 | 28 |
| **41141** | Subaru | 1993 | 18 | 24 |
| **41142** | Subaru | 1993 | 18 | 24 |
| **41143** | Subaru | 1993 | 16 | 21 |

将每一列绘制为条形！

```python
def topn(ser, n=5):
    vals = ser.value_counts().index[:n]
    return ser.where(ser.isin(vals), 'Other')

(mpg
 .make
 .pipe(topn)
 .value_counts()
 .plot.barh())
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_232_0.png)

图 25.7：`.plot.barh` 方法会将每一列绘制为条形图。因为它是水平条形图，所以它会将索引放在 y 轴上。



## 25. 使用数据框绘图

![img/45632ceba5f37f31e6cc5c395788bbc9_233_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_233_0.png)

图 25.8：4个属性的条形图。

![img/45632ceba5f37f31e6cc5c395788bbc9_233_1.png](img/45632ceba5f37f31e6cc5c395788bbc9_233_1.png)

图 25.9：正直度与避免重大失误的散点图。

```python
... )
```

### 25.4 面积图和堆叠条形图

数据框可以使用 `.area` 方法创建堆叠面积图。当你想了解每列的相对贡献，并且数据的顺序很重要时，这种图表很有用。如果数值之间没有关联性和顺序，我更喜欢堆叠条形图。

下面，我用 `y` 参数指定了我想要的数值列。绘图后，我调整了刻度和标签的数量：

```python
>>> (pres
... .plot.area(x='President',
...             y='Background Imagination Intelligence Luck '
...              'Willing_to_take_risks Ability_to_compromise'.split(),
...             rot=45)
```

![img/45632ceba5f37f31e6cc5c395788bbc9_234_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_234_0.png)

图 25.10：按幸运度着色的正直度与避免重大失误的散点图。

![img/45632ceba5f37f31e6cc5c395788bbc9_234_1.png](img/45632ceba5f37f31e6cc5c395788bbc9_234_1.png)

图 25.11：正直度与避免重大失误的六边形分箱图，显示数值密度所在的位置。

![img/45632ceba5f37f31e6cc5c395788bbc9_235_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_235_0.png)

```python
... )
>>> ax.set_xticks(range(len(pres)))
>>> ax.set_xticklabels(labels=pres.President, ha='right')
```

在这种情况下，使用折线图表明了从一任总统到下一任总统的某种连续性。由于总统的行为应该在一定程度上独立于前几届政府，我更喜欢使用堆叠条形图：

```python
>>> (pres
...     .plot.bar(x='President',
...              y='Background Imagination Integrity Intelligence Luck \
...                'Willing_to_take_risks Ability_to_compromise'.split(),
...              rot=45, stacked=True))
>>> ax.set_xticks(range(len(pres)))
>>> ax.set_xticklabels(labels=pres.President, ha='right')
```

### 25.5 使用 KDE、直方图和箱线图查看列分布

如果列中有数值信息，你可以用 `.describe` 对各列运行摘要统计。要可视化每列的分布，你可以用 `.hist` 或 `.density` 绘图。

我打算打乱总统数据的顺序，把总统的名字放在列中，数值评分放在索引中。我将把它限制为九位总统：

```python
>>> (pres
...     .set_index('President')
...     .loc[:, 'Background':'Average_rank']
...     .iloc[:9]
...     .T
... )
```

![img/45632ceba5f37f31e6cc5c395788bbc9_236_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_236_0.png)

图 25.13：堆叠条形图。

```
President          George Washington  ...  William Henry Harrison
Background                          7  ...                     22
Imagination                         7  ...                     38
Integrity                           1  ...                     28
Intelligence                       10  ...                     37
Luck                                1  ...                     44
...                               ...  ...                    ...
Foreign_policy                      2  ...                     44
Avoid_crucial_mistakes              1  ...                     37
Experts'_view                       2  ...                     39
Overall                             1  ...                     39
Average_rank                        1  ...                     38

[22 rows x 9 columns]
```

`.describe` 方法总结了每一列，在本例中是每位总统的评分：

```python
>>> (pres
...     .set_index('President')
...     .loc[:, 'Background':'Average_rank']
...     .iloc[:9]
...     .T
...     .describe()
... )
count            22.000000  ...          22.000000
mean              3.681818  ...          36.909091
std               4.444219  ...           5.485124
min               1.000000  ...          22.000000
25%               1.000000  ...          36.250000
50%               2.000000  ...          38.000000
75%               5.000000  ...          40.750000
max              18.000000  ...          44.000000
```

![img/45632ceba5f37f31e6cc5c395788bbc9_237_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_237_0.png)

[8 rows x 9 columns]

让我们用核密度估计（KDE）来可视化每位总统的评分：

```python
>>> (pres
...     .set_index('President')
...     .loc[:, 'Background':'Average_rank']
...     .iloc[:9]
...     .T
...     .plot.density()
... )
```

你也可以创建直方图。由于评分不多，这组数据生成的直方图不是很美观：

```python
>>> (pres
...     .set_index('President')
...     .loc[:, 'Background':'Average_rank']
...     .iloc[:9]
...     .T
...     .plot.hist()
... )
```

最后，你可以创建箱线图来总结各列的分布：

```python
>>> ax = (pres
...     .set_index('President')
...     .loc[:, 'Background':'Average_rank']
...     .iloc[:9]
...     .T
...     .plot.box()
... )
>>> ax.set_xticklabels(labels=(pres.President[:9]), ha='right')
```

**方法与描述**

| 方法 | 描述 |
|---|---|
| `.plot(ax=None, style=None, subplots=False, logx=False, logy=False, xticks=None, yticks=None, xlim=None, ylim=None, xlabel=None, ylabel=None, rot=None, fontsize=None, colormap=None, table=False, **kwargs)` | 通用绘图参数。使用 `ax` 可使用现有的 Matplotlib 坐标轴，`style` 指定颜色和标记样式（参见 `matplotlib.marker`），`subplots` 为每列创建一个新图，`_ticks` 指定刻度位置，`_lim` 指定刻度限制，`_label` 指定 x/y 标签（默认为索引/列名），`rot` 旋转标签，`fontsize` 设置刻度标签大小，`colormap` 用于着色，`table` 可用数据创建表格。其他参数会传递给 `plt.plot`。 |
| `.plot.area(x=None, y=None, stacked=True)` | 创建堆叠面积图。使用 `x` 列作为 x 轴。将每个 `y`（可以是列表）列绘制为一条线。使用 `stack=False` 创建非堆叠图。 |
| `.plot.bar(x=None, y=None, stacked=False)` | 创建条形图。使用 `x` 列作为 x 轴。将每个 `y`（可以是列表）列绘制为一个条形。使用 `stack=True` 可将每个 x 值的条形堆叠起来。 |
| `.plot.barh(x=None, y=None, stacked=False)` | 创建水平条形图。使用 `y` 列作为 x 轴。将每个 `x`（可以是列表）列绘制为一个条形。使用 `stack=True` 可将每个 y 值的条形堆叠起来。 |
| `.plot.kde(bw_method='scott', ind=None)` | 创建核密度估计图。数据框的每一列都会有自己的图。使用 `bw_method` 计算估计器带宽（参见 `scipy.stats.gaussian_kde`）。使用 `ind` 指定用于 PDF 估计的评估点（NumPy 点数组，或具有等间距点的整数）。 |
| `.plot.density()` | `.plot.kde` 的同义词。 |
| `.plot.hist(bins=10)` | 创建直方图。数据框的每一列都会有自己的图。使用 `bins` 更改分箱数量。 |
| `.plot.box(by=None)` | 为每列相对于索引创建箱线图。 |
| `.plot.scatter(x=None, y=None, c=None, s=None, **kwargs)` | 创建散点图。`y` 只能是单个列名，不能是列表。可以使用 `c` 参数指定用于着色的列。可以使用 `s` 参数指定用于确定点大小的列。 |
| `.plot.hexbin(x=None, y=None, C=None, reduce_C_function=None, gridsize=100)` | 创建六边形分箱图。`y` 只能是单个列名，不能是列表。`C` 可以是一个包含 x,y 点的列。`reduce_C_function` 是一个可调用对象，用于减少一个分箱中的值（默认 `np.mean`）。`gridsize` 是 x 方向或 (x,y) 对的六边形数量。 |
| `.plot.line(x=None, y=None, color=None)` | 将所有列与 x 轴上的索引绘制为折线。或者用 `x` 指定一列作为 x 轴，用 `y` 指定要绘制为折线的列（或多列）。`color` 可以是单个指定颜色的字符串、一个要循环使用的颜色列表，或一个将列映射到颜色的字典。 |
| `.plot.pie()` | 一个你不应该使用的方法。（请改用 `.bar`。） |

**表 25.1：数据框绘图方法**



## 25. 使用数据框进行绘图

![img/45632ceba5f37f31e6cc5c395788bbc9_239_0.png](img/45632ceba5f37f31e6cc5c395788bbc9_239_0.png)

图 25.15：显示每位总统分数分布的直方图。

![img/45632ceba5f37f31e6cc5c395788bbc9_239_1.png](img/45632ceba5f37f31e6cc5c395788bbc9_239_1.png)

图 25.16：显示每位总统分数分布的箱线图。

### 25.6 总结

在本章中，我们探讨了使用序列对象进行基本绘图的功能。我们展示了使用数据框绘图时所能获得的部分功能。我们将在后面对此进行更深入的探讨。另请注意，由于绘图功能构建在 Matplotlib 之上，你可以使用 Matplotlib 来自定义图表。

### 25.7 练习

使用你选择的某个数据集：

- 1. 从一个数值列创建直方图。更改箱体大小。
- 2. 从一个数值列创建箱线图。
- 3. 从一个数值列创建核密度估计图。
- 4. 从一个数值列创建折线图。
- 5. 从一个分类列的频率计数创建条形图。
- 6. 从一个分类列的频率计数创建饼图。

# 第 26 章

## 使用虚拟变量重塑数据框

在本章中，我们将探讨操作和重塑数据框的各种选项。当你开始分析数据时，各种模式会浮现，我们将为你提供应对这些模式所需的工具。

### 26.1 虚拟列

创建*虚拟列*是将分类列转换为数值列的一种方法。这个过程很简单。如果你有一列重复的字符串值，就为每个值创建一个新列，并在对应于原始值的新列中插入 1 或 0。

我们将使用 JetBrains Python 2020 调查数据来查看一个具体示例。职业列几乎已经是虚拟格式了。但它们不是包含 1 和 0 的条目，而是包含职位名称和 NaN：

```
>>> jb.filter(like='job.role')
     job.role.DBA  ...  job.role.Other
0             NaN  ...            NaN
1             NaN  ...            NaN
2             NaN  ...            NaN
3             NaN  ...            NaN
4             NaN  ...            NaN
...            ...  ...            ...
54457          NaN  ...            NaN
54458          NaN  ...            NaN
54459          NaN  ...            NaN
54460          NaN  ...            NaN
54461          NaN  ...            NaN

[54462 rows x 13 columns]
```

首先，我们将把这些职业列折叠成单个列，然后我将展示如何创建适当的虚拟列。我正在逐步构建这个折叠链条，并逐一讲解每个环节。在得到上述职业列之后，我们将使用 `.where` 方法将职位名称替换为 1：

```
>>> (jb
... .filter(like=r'job.role.*t')
... .where(jb.isna(), 1)
... )
     job.role.DBA  ...  job.role.Systems analyst  job.role.Other
0      NaN  ...       NaN    NaN
1      NaN  ...       NaN    NaN
2      NaN  ...       NaN    NaN
3      NaN  ...       NaN    NaN
4      NaN  ...       NaN    NaN
...    ...  ...       ...    ...
54457  NaN  ...         1    NaN
54458  NaN  ...       NaN    NaN
54459  NaN  ...       NaN    NaN
54460  NaN  ...       NaN    NaN
54461  NaN  ...       NaN    NaN

[54462 rows x 13 columns]
```

现在，我们将用 0 替换 NaN：

```
>>> (jb
...    .filter(like=r'job.role.*t')
...    .where(jb.isna(), 1)
...    .fillna(0)
... )
     job.role.DBA  ...  job.role.Systems analyst  job.role.Other
0               0  ...                         0              0
1               0  ...                         0              0
2               0  ...                         0              0
3               0  ...                         0              0
4               0  ...                         0              0
...           ...  ...                       ...            ...
54457           0  ...                         1              0
54458           0  ...                         0              0
54459           0  ...                         0              0
54460           0  ...                         0              0
54461           0  ...                         0              0

[54462 rows x 13 columns]
```

接下来，我们使用 `.idxmax` 方法。此方法沿某个轴扫描，并报告最大值所在的索引（或列）。在我们的例子中，每一行都应该有一个对应于职业列的单一值：

```
>>> (jb
...    .filter(like=r'job.role')
...    .where(jb.isna(), 1)
...    .fillna(0)
...    .idxmax(axis='columns')
... )
0          job.role.Business analyst
1    job.role.Developer / Programmer
2    job.role.Developer / Programmer
3                        job.role.DBA
4                        job.role.DBA
                               ...
54457            job.role.Systems analyst
54458                        job.role.DBA
54459      job.role.CIO / CEO / CTO
54460  job.role.Developer / Programmer
54461               job.role.Architect
Length: 54462, dtype: object
```

最后，我们将移除字符串 'job.role.'：

```
>>> job = (jb
...     .filter(like=r'job.role')
...     .where(jb.isna(), 1)
...     .fillna(0)
...     .idxmax(axis='columns')
...     .str.replace('job.role.', '', regex=False)
... )
>>> job
0               Business analyst
1         Developer / Programmer
2         Developer / Programmer
3                           DBA
4                           DBA
...
54457            Systems analyst
54458                       DBA
54459           CIO / CEO / CTO
54460     Developer / Programmer
54461                   Architect
Length: 54462, dtype: object
```

现在，job 序列看起来就像一个包含分类数据的列了。这正是我们通常希望转换为虚拟列的那种列。

如果你想从一个序列（或一个包含多个字符串列的数据框）创建虚拟列，请调用 `pd.get_dummies` 函数。请注意，这不是序列或数据框的方法：

```
>>> dum = pd.get_dummies(job)
>>> dum
            Architect  ...  Technical writer
0                 0  ...                 0
1                 0  ...                 0
2                 0  ...                 0
3                 0  ...                 0
4                 0  ...                 0
...              ...  ...               ...
54457              0  ...                 0
54458              0  ...                 0
54459              0  ...                 0
54460              0  ...                 0
54461              1  ...                 0

[54462 rows x 13 columns]
```

### 26.2 撤销虚拟列

将数据从虚拟列格式转换回单列有多种方法。最易读但最慢的方法是使用 `.idxmax`。请注意，你应当在只包含虚拟列的数据框上执行此操作：

```
>>> dum.idxmax(axis='columns')
0               Business analyst
1         Developer / Programmer
2         Developer / Programmer
3                           DBA
4                           DBA
...
54457              Systems analyst
54458                     DBA
54459          CIO / CEO / CTO
54460  Developer / Programmer
54461              Architect
Length: 54462, dtype: object
```

最快的方法（在我的机器上大约快 8 倍）需要一点 NumPy 知识：

```
>>> i, j = np.where(dum)
>>> pd.Series(dum.columns[j], i)
0           Business analyst
1    Developer / Programmer
2    Developer / Programmer
3                     DBA
4                     DBA
   ...
54457       Systems analyst
54458              DBA
54459    CIO / CEO / CTO
54460   Developer / Programmer
54461         Architect
Length: 54462, dtype: object
```

请根据你的需求选择。

表 26.1：数据框重塑方法

| 方法 | 描述 |
| :--- | :--- |
| `.filter(items=None, like=None, regex=None, axis=1)` | 返回一个按索引轴标签过滤的数据框。使用 `items` 指定名称列表。使用 `like` 指定子字符串。使用 `regex` 指定正则表达式。 |
| `.where(cond, other=nan, axis=None, level=None, errors='raise', try_cast=None)` | 替换 `cond`（一个布尔数组）为 False 的值。我通常在序列上使用此方法。 |
| `.fillna(value=None, method=None, axis=None, limit=None, downcast=None)` | 返回一个填充了缺失值的数据框。`value` 可以是标量、字典（将列映射到值）、序列（索引的值）或数据框。使用 `method` 指定 `'bfill'`、`'pad'` 或 `'ffill'`。你可以使用 `limit` 限制替换数量。使用 `downcast` 指定一个将列映射到新类型的字典（例如从 float64 映射到 int64）。 |
| `.idxmax(axis=0, skipna=True)` | 返回某个轴上第一个最大值的索引。 |
| `pd.get_dummies(data, prefix=None, prefix_sep='_', dummy_na=False, sparse=False, drop_first=False, dtype=None)` | 返回一个将 `data` 中的字符串/分类列转换为虚拟列的数据框。 |
| `np.where(condition, x=None, y=None)` | 返回一个 numpy 数组，当 `condition`（布尔数组）为 True 时使用值 `x`（标量、序列），否则使用 `y`（标量、序列）。 |



### 26.3 总结

哑变量是将分类变量编码为数字的一种方法。许多人会使用此选项来为机器学习准备数据，因为许多机器学习算法不支持字符串数据，只支持数字。

### 26.4 练习

使用你选择的数据集：

- 从一个字符串列创建派生的哑变量列。
- 还原哑变量列。

## 第27章

## 通过透视和分组重塑数据

本章将探讨数据操作中最强大的选项之一：数据透视表。Pandas提供了多种创建数据透视表的语法。一种是使用`.pivot_table`方法，另一种常见的是利用`.groupby`方法，你也可以使用`pd.crosstab`函数来表示其中的一些操作。

我们将使用清理后的JetBrains调查数据来探讨所有这些方法：

```
>>> jb2
        age  are_you_datascientist ...  years_of_coding  python3_ver
1        21                   True ...              3.0         3.6
2        30                  False ...              3.0         3.6
10       21                  False ...              1.0         3.8
11       21                   True ...              3.0         3.9
13       30                   True ...              3.0         3.7
...     ...                   ... ...              ...         ...
54456    30                  False ...              6.0         3.6
54457    21                  False ...              1.0         3.6
54459    21                  False ...              6.0         3.7
54460    30                   True ...              3.0         3.7
54461    21                  False ...              1.0         3.8

[13711 rows x 20 columns]
```

### 27.1 一个基本示例

当你的老板要求你"按X列获取数字"时，这应该是一个提示，让你去透视（或分组）数据。假设你的老板问："每种就业状态按国家划分的平均年龄是多少？"这就像你在数学课上必须学会做的应用题一样，你需要将文字转化为数学运算。在这个例子中，我们需要选择一个pandas操作，然后将问题映射到这些操作中。

我会将这个问题转化为：

- 将国家作为索引
- 每种就业状态作为一列
- 在每个单元格中填入平均年龄

这些可以清晰地映射到`.pivot_table`方法的参数上。一个解决方案如下所示：

```
>>> (jb2
...     .pivot_table(index='country_live', columns='employment_status',
...                 values='age', aggfunc='mean')
... )
```

| country_live | Fully employed | ... | Working student |
|---|---|---|---|
| Algeria | 31.2 | ... | <NA> |
| Argentina | 30.632184 | ... | 23.0 |
| Armenia | 22.071429 | ... | <NA> |
| Australia | 32.935622 | ... | 24.125 |
| Austria | 31.619565 | ... | 25.5 |
| ... | ... | ... | ... |
| United States | 32.429163 | ... | 21.842697 |
| Uruguay | 27.0 | ... | <NA> |
| Uzbekistan | 21.0 | ... | <NA> |
| Venezuela | 29.769231 | ... | 30.0 |
| Viet Nam | 22.857143 | ... | 21.0 |

[76 rows x 4 columns]

事实上，我们也可以使用`pd.crosstab`函数。因为这是一个函数，我们需要将数据作为序列而非列名提供：

```
>>> pd.crosstab(index=jb2.country_live, columns=jb2.employment_status,
...             values=jb2.age, aggfunc='mean')
```

| country_live | Fully employed | ... | Working student |
|---|---|---|---|
| Algeria | 31.2 | ... | <NA> |
| Argentina | 30.632184 | ... | 23.0 |
| Armenia | 22.071429 | ... | <NA> |
| Australia | 32.935622 | ... | 24.125 |
| Austria | 31.619565 | ... | 25.5 |
| ... | ... | ... | ... |
| United States | 32.429163 | ... | 21.842697 |
| Uruguay | 27.0 | ... | <NA> |
| Uzbekistan | 21.0 | ... | <NA> |
| Venezuela | 29.769231 | ... | 30.0 |
| Viet Nam | 22.857143 | ... | 21.0 |

[76 rows x 4 columns]

最后，我们可以使用`.groupby`方法调用来完成此操作。调用`.groupby`返回一个DataFrameGroupBy对象。它是一个惰性对象，在我们指定要执行的聚合操作之前不会进行任何计算。我们也可以提取一列，然后只对该列执行聚合，而不是对所有未分组的列执行聚合。

这个操作稍微复杂一些。我们提取age列，然后为每个`country_live`和`employment_status`组计算平均值。接着，我们利用`.unstack`将最内层的索引提取出来并推入列中（我们稍后会深入探讨`.unstack`）。你可以将`.groupby`及其后续方法视为`.pivot_table`和`pd.crosstab`的底层基础：

```
>>> (jb2
...     .groupby(['country_live', 'employment_status'])
...     .age
...     .mean()
...     .unstack()
... )
```

| country_live | Fully employed | ... | Working student |
|---|---|---|---|
| Algeria | 31.2 | ... | <NA> |
| Argentina | 30.632184 | ... | 23.0 |
| Armenia | 22.071429 | ... | <NA> |
| Australia | 32.935622 | ... | 24.125 |
| Austria | 31.619565 | ... | 25.5 |
| ... | ... | ... | ... |
| United States | 32.429163 | ... | 21.842697 |
| Uruguay | 27.0 | ... | <NA> |
| Uzbekistan | 21.0 | ... | <NA> |
| Venezuela | 29.769231 | ... | 30.0 |
| Viet Nam | 22.857143 | ... | 21.0 |

[76 rows x 4 columns]

### 数据透视表

auto

| | make | year | cylinders | drive | city08 |
|---|---|---|---|---|---|
| 0 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 1 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 2 | BMW | 1993 | 12.00 | Rear-Wheel | 11 |
| 3 | Chevrolet | 1993 | 4.00 | Front-Whee | 18 |
| 4 | Chevrolet | 1993 | 6.00 | Front-Whee | 17 |
| 9409 | Ford | 1993 | 6.00 | Front-Whee | 19 |
| 9410 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 11 |
| 9411 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 15 |
| 9412 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 16 |
| 9413 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 10 |

```
(auto.pivot_table(aggfunc="max",
    index="year",
    columns="make",
    values="city08"))
```

| | BMW | Chevrolet | Ford | Tesla |
|---|---|---|---|---|
| 1984 | 21.00 | 33.00 | 35.00 | nan |
| 1985 | 21.00 | 39.00 | 36.00 | nan |
| 1986 | 21.00 | 44.00 | 34.00 | nan |
| 1987 | 19.00 | 44.00 | 31.00 | nan |
| 1988 | 18.00 | 44.00 | 33.00 | nan |
| 2016 | 137.00 | 128.00 | 110.00 | 102.00 |
| 2017 | 137.00 | 128.00 | 118.00 | 131.00 |
| 2018 | 129.00 | 128.00 | 118.00 | 136.00 |
| 2019 | 124.00 | 128.00 | 43.00 | 140.00 |
| 2020 | 26.00 | 30.00 | 24.00 | nan |

图 27.1：`.pivot_table`方法允许你为索引选择列，为列选择列，并选择要聚合的列。（如果你指定多个要聚合的列，你将获得分层列。）

### 交叉表

auto

| | make | year | cylinders | drive | city08 |
|---|---|---|---|---|---|
| 0 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 1 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 2 | BMW | 1993 | 12.00 | Rear-Wheel | 11 |
| 3 | Chevrolet | 1993 | 4.00 | Front-Whee | 18 |
| 4 | Chevrolet | 1993 | 6.00 | Front-Whee | 17 |
| 9409 | Ford | 1993 | 6.00 | Front-Whee | 19 |
| 9410 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 11 |
| 9411 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 15 |
| 9412 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 16 |
| 9413 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 10 |

```
(pd.crosstab(aggfunc="max",
    index=auto.year,
    columns=auto.make,
    values=auto.city08))
```

| | BMW | Chevrolet | Ford | Tesla |
|---|---|---|---|---|
| 1984 | 21.00 | 33.00 | 35.00 | nan |
| 1985 | 21.00 | 39.00 | 36.00 | nan |
| 1986 | 21.00 | 44.00 | 34.00 | nan |
| 1987 | 19.00 | 44.00 | 31.00 | nan |
| 1988 | 18.00 | 44.00 | 33.00 | nan |
| 2016 | 137.00 | 128.00 | 110.00 | 102.00 |
| 2017 | 137.00 | 128.00 | 118.00 | 131.00 |
| 2018 | 129.00 | 128.00 | 118.00 | 136.00 |
| 2019 | 124.00 | 128.00 | 43.00 | 140.00 |
| 2020 | 26.00 | 30.00 | 24.00 | nan |

图 27.2：`pd.crosstab`函数允许你为索引选择列，为列选择列，并选择一个要聚合的列。你无法聚合多个列（与`.pivot_table`不同）。

许多程序员和SQL分析师觉得`.groupby`语法很直观，而Excel爱好者通常觉得`.pivot_table`方法更得心应手。`crosstab`函数在某些情况下也很好用。



## 分组操作

auto

|  | make | year | cylinders | drive | city08 |
|---|---|---|---|---|---|
| 0 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 1 | BMW | 1993 | 8.00 | Rear-Wheel | 14 |
| 2 | BMW | 1993 | 12.00 | Rear-Wheel | 11 |
| 3 | Chevrolet | 1993 | 4.00 | Front-Wheel | 18 |
| 4 | Chevrolet | 1993 | 6.00 | Front-Wheel | 17 |
| 9409 | Ford | 1993 | 6.00 | Front-Wheel | 19 |
| 9410 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 11 |
| 9411 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 15 |
| 9412 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 16 |
| 9413 | Chevrolet | 1985 | 8.00 | Rear-Wheel | 10 |

```
(auto.groupby(['year', 'make'])
 .city08
 .max()
 .unstack())
```

|  | BMW | Chevrolet | Ford | Tesla |
|---|---|---|---|---|
| 1984 | 21.00 | 33.00 | 35.00 | nan |
| 1985 | 21.00 | 39.00 | 36.00 | nan |
| 1986 | 21.00 | 44.00 | 34.00 | nan |
| 1987 | 19.00 | 44.00 | 31.00 | nan |
| 1988 | 18.00 | 44.00 | 33.00 | nan |
| 2016 | 137.00 | 128.00 | 110.00 | 102.00 |
| 2017 | 137.00 | 128.00 | 118.00 | 131.00 |
| 2018 | 129.00 | 128.00 | 118.00 | 136.00 |
| 2019 | 124.00 | 128.00 | 43.00 | 140.00 |
| 2020 | 26.00 | 30.00 | 24.00 | nan |

图 27.3: `.groupby` 方法允许你选择用于索引的列和用于聚合的列。你可以使用 `.unstack` 方法将内部列解堆，以模拟数据透视表和交叉制表。

使用交叉制表（`pd.crosstab`）稍微复杂一些，因为它期望的是两列的"交叉制表"，一列用于索引，另一列用于列。为了获得一个用于交叉制表的"列"，我们将一列赋值为一个标量值（这将诱使交叉制表仅创建一个以标量值命名的列）：

### 27.2 使用自定义聚合函数

你的老板感谢你提供了关于按国家划分的就业年龄状况的洞察，并表示她有一个更重要的问题："各国 Emacs 用户的百分比是多少？"

我们需要一个函数，该函数接受一个组（在本例中是一个系列），该组包含各国受访者关于 IDE 偏好的数据，并返回选择 Emacs 的百分比：

```
>>> def per_emacs(ser):
...     return ser.str.contains('Emacs').sum() / len(ser) * 100
```

## 数据分组

auto

|  | make | year | cylinders | drive |
|---|---|---|---|---|
| 0 | Alfa Romeo | 1985 | 4.00 | Rear-Wheel |
| 1 | Ferrari | 1985 | 12.00 | Rear-Wheel |
| 2 | Dodge | 1985 | 4.00 | Front-Wheel |
| 3 | Dodge | 1985 | 8.00 | Rear-Wheel |
| 4 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41139 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41140 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41141 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41142 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41143 | Subaru | 1993 | 4.00 | 4-Wheel or |

```
(auto
.groupby("make")
.mean())
```

|  | year | cylinders |
|---|---|---|
| AM General | 1984.33 | 5.00 |
| ASC Incorporated | 1987.00 | 6.00 |
| Acura | 2005.48 | 5.24 |
| Alfa Romeo | 1998.58 | 5.10 |
| American Motors Corporation | 1984.48 | 5.41 |
| Volkswagen | 2002.81 | 4.55 |
| Volvo | 2002.35 | 4.86 |
| Wallace Environmental | 1991.50 | 7.81 |
| Yugo | 1988.38 | 4.00 |
| smart | 2013.95 | 3.00 |

图 27.4: 当你的老板要求你按制造商获取平均值时，你应该意识到你需要使用 `.groupby('make')`。

> 注意
> 当你需要在 pandas 中计算百分比时，可以使用 `.mean` 方法。以下代码等同于上面的代码：
> ```
> >>> def per_emacs(ser):
> ...     return ser.str.contains('Emacs').mean() * 100
> ```

我们现在准备好进行透视。在这种情况下，我们仍然希望 `country_live` 在索引中，但我们只想要一个单独的列，即 Emacs 百分比。因此，我们不提供 `columns` 参数：

```
>>> (jb2
... .pivot_table(index='country_live', values='ide_main', aggfunc=per_emacs)
... )
        ide_main
country_live        
Algeria          0.000000
Argentina      3.669725
Armenia        0.000000
Australia      3.649635
Austria        1.562500
...
United States  4.486466
Uruguay        0.000000
Uzbekistan     0.000000
Venezuela      0.000000
Viet Nam       0.000000

[76 rows x 1 columns]
```

## Groupby：拆分、应用、合并

![](img/45632ceba5f37f31e6cc5c395788bbc9_254_0.png)

图 27.5: 分组操作将数据拆分为组。你可以对组应用聚合函数。然后，聚合的结果被合并。我们用于分组的列将被放置在索引中。

使用 `pd.crosstab` 稍微复杂一些，因为它期望的是两列的"交叉制表"，一列进入索引，另一列进入列。为了获得交叉制表的"列"，我们将一列赋值为单个标量值（这将诱使交叉制表仅创建一个以标量值命名的列）：

## 27. 通过透视和分组重塑数据

```
>>> pd.crosstab(index=jb2.country_live,
...             columns=jb2.assign(iden='emacs_per').iden,
...             values=jb2.ide_main, aggfunc=per_emacs)
iden          emacs_per
country_live        
Algeria          0.000000
Argentina        3.669725
Armenia          0.000000
Australia        3.649635
Austria          1.562500
...                   ...
United States    4.486466
Uruguay          0.000000
Uzbekistan       0.000000
Venezuela        0.000000
Viet Nam         0.000000

[76 rows x 1 columns]
```

最后，这是使用 `.groupby` 的版本。我觉得这个版本非常清晰。按 `country_live` 列分组，只提取 `ide_main` 列。计算每个组中 Emacs 用户的百分比：

```
>>> (jb2
...     .groupby('country_live')
...     [['ide_main']]
...     .agg(per_emacs)
...     )
                 ide_main
country_live           
Algeria          0.000000
Argentina        3.669725
Armenia          0.000000
Australia        3.649635
Austria          1.562500
...                   ...
United States    4.486466
Uruguay          0.000000
Uzbekistan       0.000000
Venezuela        0.000000
Viet Nam         0.000000

[76 rows x 1 columns]
```

### 27.3 多重聚合

假设你的老板问："每个国家的最小和最大年龄是多少？"当你看到"每个"或"按"时，你的思维应该想到紧随其后的任何内容都应该放在索引中。这个问题可以使用数据透视表或使用 `groupby` 来回答。（我们可以使用交叉制表，但你需要添加一列来做到这一点，这对我来说感觉很不自然）。

以下是 `.pivot_table` 的解决方案。`country_live` 列放在 `index` 参数中。`age` 是我们想要聚合的值，所以放在 `values` 参数中。我们需要为 `aggfunc` 参数指定一个包含 `min` 和 `max` 的序列：

## 使用多重聚合进行数据分组

auto

|  | make | year | cylinders | drive |
|---|---|---|---|---|
| 1 | Ferrari | 1985 | 12.00 | Rear-Wheel |
| 2 | Dodge | 1985 | 4.00 | Front-Wheel |
| 3 | Dodge | 1985 | 8.00 | Rear-Wheel |
| 4 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 5 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41139 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41140 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41141 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41142 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41143 | Subaru | 1993 | 4.00 | 4-Wheel or |

```
(auto
.groupby('make')
.agg(['min', 'max']))
```

层次化列！

|  | year min | year max | cylinders min | cylinders max |
|---|---|---|---|---|
| Acura | 1986 | 2020 | 4.00 | 6.00 |
| Audi | 1984 | 2020 | 4.00 | 12.00 |
| BMW | 1984 | 2020 | 2.00 | 12.00 |
| BYD | 2012 | 2019 | nan | nan |
| Bentley | 1998 | 2019 | 8.00 | 12.00 |
| VPG | 2011 | 2013 | 8.00 | 8.00 |
| Vector | 1992 | 1997 | 8.00 | 12.00 |
| Volvo | 1984 | 2019 | 4.00 | 8.00 |
| Yugo | 1986 | 1990 | 4.00 | 4.00 |
| smart | 2008 | 2019 | 3.00 | 3.00 |

图 27.6: 你可以利用 `.agg` 方法与 `.groupby` 一起执行多重聚合。

## 27. 通过透视和分组重塑数据

```
>>> (jb2
...     .pivot_table(index='country_live', values='age',
...                  aggfunc=(min, max))
... )
```

```
                 max  min
country_live     
Algeria          60   18
Argentina        60   18
Armenia          30   18
Australia        60   18
Austria          50   18
...              ..   ..
United States    60   18
Uruguay          40   21
Uzbekistan       21   21
Venezuela        50   18
Viet Nam         60   18

[76 rows x 2 columns]
```

当你使用 `.groupby` 方法查看此问题时，首先确定你想要放在索引中的内容，即 `country_live`。然后，我们将从每个组中提取 `age` 列。最后，我们将应用两个聚合函数，`min` 和 `max`：

```
>>> (jb2
...     .groupby('country_live')
...     .age
...     .agg([min, max])
... )
```

```
                 min  max
country_live     
Algeria          18   60
Argentina        18   60
Armenia          18   30
Australia        18   60
Austria          18   50
...              ..   ..
United States    18   60
Uruguay          21   40
Uzbekistan       21   21
Venezuela        18   50
Viet Nam         18   60

[76 rows x 2 columns]
```

以下是使用 `pd.crosstab` 的示例。我不推荐这样做，但提供它以帮助解释交叉制表的工作原理。同样，我们希望 `country_live` 在索引中。使用交叉制表时，我们需要提供一个系列以在列中展开。我们不能使用 `age` 列作为 `columns` 参数，因为我们想要对这些数字进行聚合，因此需要将它们设置为 `values` 参数。相反，我将创建一个包含单个标量值（字符串 `'age'`）的新列。我们可以将两个想要使用的聚合函数都提供给 `aggfunc` 参数。下面是我的解决方案。注意，它具有层次化列：

```
>>> pd.crosstab(jb2.country_live, values=jb2.age, aggfunc=(min, max),
...           columns=jb2.assign(val='age').val)
```

```
val         age age
    max min    
country_live    
```



### 27.4 按列聚合

在之前的例子中，我们看到了如何对单个列应用多个聚合。我们也可以对多个列应用多个聚合。这里，我们按国家获取每个数值列的最小值和最大值：

```
>>> (jb2
...    .pivot_table(index='country_live',
...                  aggfunc=(min, max))
...    )
         age        ... years_of_coding
       max min ...           max min
country_live      ...               
Algeria      60  18 ...          11.0 1.0
Argentina    60  18 ...          11.0 1.0
Armenia      30  18 ...          11.0 1.0
Australia    60  18 ...          11.0 1.0
Austria      50  18 ...          11.0 1.0
...          ..  ..  ...           ... ...
United States 60 18 ...          11.0 1.0
Uruguay      40  21 ...          11.0 1.0
Uzbekistan   21  21 ...           6.0 1.0
Venezuela    50  18 ...          11.0 1.0
Viet Nam     60  18 ...           6.0 1.0

[76 rows x 32 columns]
```

这是使用 `groupby` 的版本：

```
>>> (jb2
...    .groupby('country_live')
...    .agg([min, max])
...    )
         age        ... years_of_coding
       max min ...           max min
country_live      ...               
Algeria      60  18 ...          11.0 1.0
Argentina    60  18 ...          11.0 1.0
Armenia      30  18 ...          11.0 1.0
Australia    60  18 ...          11.0 1.0
Austria      50  18 ...          11.0 1.0
...          ..  ..  ...           ... ...
United States 60 18 ...          11.0 1.0
Uruguay       40  21  ...        11.0  1.0
Uzbekistan    21  21  ...         6.0  1.0
Venezuela     50  18  ...        11.0  1.0
Viet Nam      60  18  ...         6.0  1.0

[76 rows x 32 columns]
```

我不会用 `pd.crosstab` 来做这个，我也建议你不要这样做。

有时，我们想为每一列指定不同的聚合。使用 `.pivot_table` 和 `.groupby` 方法时，我们都可以提供一个字典，将列映射到一个聚合函数或一个聚合函数列表。

假设你的老板问：“每个国家的最小和最大年龄以及平均团队规模是多少？” 这是将其转换为数据透视表的方法：

```
>>> (jb2
...    .pivot_table(index='country_live',
...                 aggfunc={'age': ['min', 'max'],
...                         'team_size': 'mean'})
... )
```

```
                age     team_size
               max  min       mean
country_live                             
Algeria          60   18   3.722222
Argentina        60   18   4.146789
Armenia          30   18   4.235294
Australia        60   18   3.354015
Austria          50   18   3.132812
...             ..   ..        ...
United States    60   18   4.072673
Uruguay          40   21   3.700000
Uzbekistan       21   21   2.750000
Venezuela        50   18   3.227273
Viet Nam         60   18   4.666667

[76 rows x 3 columns]
```

这是使用 `groupby` 的版本：

```
>>> (jb2
...    .groupby('country_live')
...    .agg({'age': ['min', 'max'],
...          'team_size': 'mean'})
... )
```

```
                age     team_size
               min  max       mean
country_live                             
Algeria          18   60   3.722222
Argentina        18   60   4.146789
Armenia          18   30   4.235294
Australia        18   60   3.354015
Austria          18   50   3.132812
...             ..   ..        ...
United States    18   60   4.072673
Uruguay          21   40   3.700000
Uzbekistan       21   21   2.750000
Venezuela        18   50   3.227273
Viet Nam         18   60   4.666667

[76 rows x 3 columns]
```

这些结果的一个烦人之处在于它们具有层次化的列。总的来说，我觉得这种列类型处理起来既烦人又令人困惑。它们在堆叠和反堆叠时确实很有用，我们将在后面的章节中探讨。不过，我喜欢移除它们，我稍后也会展示一个通用的方法。

但我想展示最后一个特定于 `.groupby` 的特性，这可能会让你更倾向于使用它，因为在 `.pivot_table` 中没有等效的功能。这个特性叫做命名聚合。当在 groupby 对象上调用 `.agg` 方法时，你可以使用一个关键字参数来传递一个包含列和聚合函数的元组。关键字参数将被转换为一个（扁平化的）列名。

我们可以这样重写前面的例子：

```
>>> (jb2
... .groupby('country_live')
... .agg(age_min=('age', min),
...      age_max=('age', max),
...      team_size_mean=('team_size', 'mean')
... )
... )
```

```
                age_min  age_max  team_size_mean
country_live                             
Algeria              18       60      3.722222
Argentina            18       60      4.146789
Armenia              18       30      4.235294
Australia            18       60      3.354015
Austria              18       50      3.132812
...
United States        18       60      4.072673
Uruguay              21       40      3.700000
Uzbekistan           21       21      2.750000
Venezuela            18       50      3.227273
Viet Nam             18       60      4.666667

[76 rows x 3 columns]
```

注意，上面的结果具有扁平的列。

### 27.5 按层次结构分组

我刚才提到了层次化的列有多困扰我。我承认，它们有时很有用。现在我将向你展示如何创建层次化索引。假设你的老板想了解每个国家和编辑器的最小和最大年龄。我们希望在索引中同时包含国家和编辑器。我们只需要传入一个包含所需索引列的列表：

```
>>> (jb2.pivot_table(index=['country_live', 'ide_main'],
...                  values='age', aggfunc=[min, max]))
```

```
                    min  max
                    age  age
country_live ide_main        
Algeria      Atom      21   60
             Eclipse + Pydev   18   18
             IDLE             40   40
             Jupyter Notebook 30   30
             Other           30   30
...
Viet Nam     Other           21   21
             PyCharm Community Edition 21   30
             PyCharm Professional Edition 21   21
             VS Code         18   30
             Vim             21   40

[813 rows x 2 columns]
```

这是使用 `groupby` 的版本：

```
>>> (jb2
... .groupby(by=['country_live', 'ide_main'])
... [['age']]
... .agg([min, max])
... )
```

```
                    age        
                    min  max
country_live ide_main        
Algeria      Atom      21   60
             Eclipse + Pydev   18   18
             Emacs           <NA> <NA>
             IDLE             40   40
             IntelliJ IDEA   <NA> <NA>
...
Viet Nam     Python Tools for Visual Studio (PTVS) <NA> <NA>
             Spyder          <NA> <NA>
             Sublime Text    <NA> <NA>
             VS Code         18   30
             Vim             21   40

[1216 rows x 2 columns]
```

仔细观察的人会注意到，`.groupby` 和 `.pivot_table` 应用多个聚合的结果并不完全相同。有几处不同：

- 层次化的列级别被交换了（使用数据透视表时，`age` 在 `min` 和 `max` 内部；但使用分组时，它在外部）
- 行数不同

我不确定为什么 pandas 会交换这些级别。你可以使用 `.swaplevel` 方法来更改它。然而，我个人会使用带命名聚合的 groupby 来获得扁平的列：

```
>>> (jb2
...   .groupby(by=['country_live', 'ide_main'])
...   [['age']]
...   .agg([min, max])
...   .swaplevel(axis='columns')
... )
```

```
                                min   max
                                age   age
country_live ide_main
Algeria      Atom                  21    60
             Eclipse + Pydev       18    18
             Emacs                <NA>  <NA>
             IDLE                  40    40
             IntelliJ IDEA        <NA>  <NA>
...
Viet Nam     Python Tools for Visual Studio (PTVS) <NA>  <NA>
             Spyder                <NA>  <NA>
             Sublime Text          <NA>  <NA>
             VS Code               18    30
             Vim                   21    40

[1216 rows x 2 columns]
```

```
>>> (jb2
...   .groupby(by=['country_live', 'ide_main'])
...   .agg(age_min=('age', min), age_max=('age', max))
... )
```

```
                                age_min  age_max
country_live ide_main
Algeria      Atom                     21       60
             Eclipse + Pydev          18       18
             Emacs                   <NA>     <NA>
             IDLE                     40       40
...
```

## 通过多列展平分组数据

auto

| | make | year | cylinders | drive |
|---|---|---|---|---|
| 1 | Ferrari | 1985 | 12.00 | Rear-Wheel |
| 2 | Dodge | 1985 | 4.00 | Front-Wheel |
| 3 | Dodge | 1985 | 8.00 | Rear-Wheel |
| 4 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 5 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41139 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41140 | Subaru | 1993 | 4.00 | Front-Wheel |
| 41141 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41142 | Subaru | 1993 | 4.00 | 4-Wheel or |
| 41143 | Subaru | 1993 | 4.00 | 4-Wheel or |

```
(auto
.groupby(['make', 'year'])
.max()
.reset_index())
```

| | make | year | cylinders |
|---|---|---|---|
| 0 | Acura | 1986 | 6.00 |
| 1 | Acura | 1987 | 6.00 |
| 2 | Acura | 1988 | 6.00 |
| 3 | Acura | 1989 | 6.00 |
| 4 | Acura | 1990 | 6.00 |
| 1345 | smart | 2015 | 3.00 |
| 1346 | smart | 2016 | 3.00 |
| 1347 | smart | 2017 | 3.00 |
| 1348 | smart | 2018 | nan |
| 1349 | smart | 2019 | nan |

图 27.7：使用列列表进行分组将创建一个多重索引，即一个具有层次级别的索引。



## 27. 通过透视和分组重塑数据

越南 IntelliJ IDEA <NA> <NA> ...
...
越南 Python Tools for Visual Studio (PTVS) <NA> <NA>
Spyder <NA> <NA>
Sublime Text <NA> <NA>
VS Code 18 30
Vim 21 40

[813 行 x 2 列]

行数不同的原因稍微复杂一些。我已将 `country_live` 和 `ide_main` 列设置为分类类型。当对分类列执行 `groupby` 时，即使没有对应的值，pandas 也会创建这些列的笛卡尔积。你可以看到上面有几行两个值都是 `<NA>`。透视表版本（本节开头）则没有这些缺失值。

> **注意**

在对多个高基数分类列进行分组时要小心。你可能会生成一个非常大（且稀疏）的结果集！

你当然可以之后再调用 `.dropna`，但我更倾向于使用 `observed` 参数：

```python
>>> (jb2
... .groupby(by=['country_live', 'ide_main'], observed=True)
... .agg(age_min=('age', min), age_max=('age', max))
... )
```

| country_live | ide_main | age_min | age_max |
|---|---|---|---|
| 印度 | Atom | 18 | 40 |
| | Eclipse + Pydev | 18 | 40 |
| | Emacs | 21 | 40 |
| | IDLE | 18 | 40 |
| | IntelliJ IDEA | 21 | 30 |
| ... | ... | ... | ... |
| 多米尼加共和国 | Vim | 21 | 21 |
| 摩洛哥 | Jupyter Notebook | 30 | 30 |
| | PyCharm Community Edition | 21 | 40 |
| | Sublime Text | 21 | 30 |
| | VS Code | 21 | 30 |

这样看起来好多了！

### 27.6 使用函数进行分组

到目前为止，我们一直是按列中找到的各种值进行分组。有时我想按现有列以外的东西进行分组，我有几个选择。
通常，我会创建一个包含我想要分组的值的特殊列。此外，透视表和 `groupby` 操作都支持传入一个函数而不是列名。这个函数接受一个索引标签，并应返回一个用于分组的值。在下面的示例中，我们根据索引值是偶数还是奇数进行分组。然后计算每组的大小。以下是分组函数和 `.pivot_table` 实现：

```python
>>> def even_grouper(idx):
...     return 'odd' if idx % 2 else 'even'

>>> jb2.pivot_table(index=even_grouper, aggfunc='size')
even    6849
odd     6862
dtype: int64
```

以下是 `.groupby` 版本：

```python
>>> (jb2
...    .groupby(even_grouper)
...    .size()
... )
even    6849
odd     6862
dtype: int64
```

当我们稍后研究时间序列操作时，我们将看到 pandas 提供了一个方便的 `pd.Grouper` 类，使我们能够轻松地按时间属性进行分组。

| 方法 | 描述 |
|---|---|
| pd.crosstab(index, columns, values=None, rownames=None, colnames=None, aggfunc=None, margins=False, margins_name='All', dropna=True, normalize=False) | 从索引（series 或 series 列表）和列（series 或 series 列表）创建一个交叉表（默认为计数）。可以指定一个列（series）以及一个聚合函数 `aggfunc` 来聚合值。使用 `margins=True` 会添加小计。使用 `dropna=False` 会保留没有值的列。可以在 'all' 值、行（'index'）或 'columns' 上进行归一化。 |
| .pivot_table(values=None, index=None, columns=None, aggfunc='mean', fill_value=None, margins=False, margins_name='All', dropna=True, observed=False, sort=True) | 创建一个透视表。使用 `index`（series、列名、`pd.Grouper` 或其列表）指定索引条目。使用 `columns`（series、列名、`pd.Grouper` 或其列表）指定列条目。`aggfunc`（函数、函数列表、字典（列名映射到函数或函数列表））指定用于聚合值的函数。缺失值用 `fill_value` 替换。设置 `margins=True` 以添加小计/总计。使用 `dropna=False` 会保留没有值的列。对于分类分组器，使用 `observed=True` 仅显示出现过的值。 |
| .groupby(by=None, axis=0, level=None, as_index=True, sort=True, group_keys=True, observed=False, dropna=True) | 返回一个分组器对象，使用 `by`（列名、函数（接受每个索引值，返回组名/ID）、series、`pd.Grouper` 或列名列表）进行分组。使用 `as_index=False` 将分组键保留为列。常用的绘图参数。对于分类分组器，使用 `observed=True` 仅显示出现过的值。使用 `dropna=False` 会保留没有值的列。 |
| .stack(level=-1, dropna=True) | 将列级别推入索引级别。可以指定列级别（-1 是最内层）。 |
| .unstack(level=-1, dropna=True) | 将索引级别推入列级别。可以指定索引级别（-1 是最内层）。 |

表 27.1：DataFrame 透视和分组方法

| 方法 | 描述 |
|---|---|
| 列访问 | 通过属性或索引操作访问列。 |
| g.agg(func=None, *args, engine=None, engine_kwargs=None, **kwargs) | 对组应用聚合函数 `func`。`func` 可以是字符串、函数（接受一列并返回一个归约结果）、上述内容的列表，或者一个将列名映射到字符串、函数或字符串和/或函数列表的字典。 |
| g.aggregate | 与 `g.agg` 相同。 |
| g.all(skipna=True) | 如果所有值都为真值，则将每组折叠为 True。 |
| g.any(skipna=True) | 如果任何值为真值，则将每组折叠为 True。 |
| g.apply(func, *args, **kwargs) | 对每组应用一个函数。该函数应接受该组（作为 dataframe）并返回标量、series 或 dataframe。这些分别返回 series、dataframe（每个 series 作为一行）和 dataframe（索引作为结果的内部索引）。 |
| g.count() | 每组非缺失值的计数。 |
| g.ewm(com=None, span=None, halflife=None) | 返回一个指数加权分组器。可以指定质量中心 (com)、衰减跨度或半衰期。需要对此应用进一步的聚合。 |
| g.expanding(min_periods=1, center=False, axis=0, method='single') | 返回一个扩展窗口对象。可以指定每个周期的最小观察数 (min_periods)、在窗口中心设置标签，以及是针对“单个”列还是整个组（'table'）执行。需要对此应用进一步的聚合。 |
| g.filter(func, dropna=True, *args, **kwargs) | 返回原始 dataframe，但已过滤掉的组被移除。`func` 是一个谓词函数，接受一个组并返回 True 以保留该组的值。如果 `dropna=False`，则计算结果为 False 的组用 NaN 填充。 |
| g.first(numeric_only=False, min_count=-1) | 返回每组的第一行。如果 `min_count` 设置为正值，则组必须具有那么多行，否则值用 NaN 填充。 |
| g.get_group(name, obj=None) | 返回包含指定组的 dataframe。 |
| g.groups | 一个属性，包含将组名映射到索引值列表的字典。（另见 `.indices`。） |
| g.head(n=5) | 返回每组的前 n 行。使用原始索引。 |
| g.idxmax(axis=0, skipna=True) | 返回每组最大值的索引标签。 |
| g.idxmin(axis=0, skipna=True) | 返回每组最小值的索引标签。 |
| g.indices | 一个属性，包含将组名映射到索引值 `np.array` 的字典。（另见 `.groups`。） |
| g.last(numeric_only=False, min_count=-1) | 返回每组的最后一行。如果 `min_count` 设置为正值，则组必须具有那么多行，否则值用 NaN 填充。 |
| g.max(numeric_only=False, min_count=-1) | 返回每组的最大行。如果 `min_count` 设置为正值，则组必须具有那么多行，否则值用 NaN 填充。 |
| g.mean(numeric_only=True) | 返回每组的平均值。 |
| g.min(numeric_only=False, min_count=-1) | 返回每组的最小行。如果 `min_count` 设置为正值，则组必须具有那么多行，否则值用 NaN 填充。 |
| g.ndim | 一个属性，结果的维度数。 |
| g.ngroup(ascending=True) | 返回一个 series，其索引是原始索引，值是每个组的编号。 |
| g.ngroups | 一个属性，组数。 |
| g.nth(n, dropna=None) | 从每组中取第 n 行。 |
| g.nunique(dropna=True) | 返回一个 dataframe，包含每组的唯一计数。 |
| g.ohlc() | 返回一个 dataframe，包含每组的开盘价、最高价、最低价和收盘价。 |
| g.pipe(func, *args, **kwargs) | 将 `func` 应用于每组。 |
| g.prod(numeric_only=True, min_count=0) | 返回一个 dataframe，包含每组的乘积。 |
| g.quantile(q=.5, interpolation='linear') | 返回一个 dataframe，包含每组的分位数。可以为 `q` 传递一个列表，并为每个值获得内部索引。 |
| g.rank(method='average', na_option='keep', ascending=True, pct=False, axis=0) | 返回一个 dataframe，包含每组的数值排名。`method` 允许指定并列处理方式。'average'、'min'、'max'、'first'（使用它们在 series 中出现的顺序）、'dense'（类似 'min'，但排名在并列后仅增加一）。`na_option` 允许你指定 NaN 处理方式。'keep'（保持为 NaN）、'top'（移到最小）、'bottom'（移到最大）。 |
| g.resample(rule, *args, **kwargs) | 创建一个重采样对象，其偏移别名频率由 `rule` 指定。需要对此应用进一步的聚合。 |
| g.rolling(window_size) | 创建一个滚动分组器。需要对此应用进一步的聚合。 |
| g.sample(n=None, frac=None, replace=False, weights=None, random_state=None) | 返回一个 dataframe，包含每组的样本。使用原始索引。 |
| g.sem(ddof=1) | 返回每组均值的标准误差均值。可以指定自由度 (ddof)。 |
| g.shift(periods=1, freq=None, axis=0, fill_value=None) | 为每组创建偏移值。使用原始索引。 |
| g.size() | 返回一个 series，包含每组的大小。 |
| g.skew(axis=0, skipna=True, level=None, numeric_only=False) | 返回一个 series，包含数值列作为分组索引的内部级别，并插入无偏偏度。 |
| g.std(ddof=1) | 返回每组的标准差。可以指定自由度 (ddof)。 |
| g.sum(numeric_only=True, min_count=0) | 返回一个 dataframe，包含每组的和。 |



## 27. 通过分组和透视重塑数据

| 方法 | 描述 |
| :--- | :--- |
| g.tail(n=5) | 返回每个组的最后 n 行。使用原始索引。 |
| g.take(indices, axis=0) | 返回一个数据框，其中包含每个组的指定索引位置（indices）。位置是相对于组内的。 |
| g.transform(func, *args, **kwargs) | 返回一个保留原始索引的数据框。该函数将接收一个分组，并应返回与分组维度相同的数据框。 |
| g.var(ddof=1) | 返回每个组的方差。可以指定自由度（ddof）。 |
| 表 27.2：分组方法和操作 | |

### 27.7 总结

分组是 pandas 提供的最强大的工具之一。它是 `.pivot_table` 方法的基础，而后者又实现了 `pd.crosstab` 函数。这些结构之所以难以学习，是因为操作本身的复杂性、结果的层次结构以及语法。如果你使用 `.groupby`，记得写出你的链式调用，并一步步地进行。这将帮助你理解正在发生什么。你也需要多加练习这些操作。一旦你掌握了语法，练习将帮助你掌握这些概念。

## 28.8 练习

使用你选择的数据集：

- 1. 按分类列分组，并计算数值列的均值。
- 2. 按分类列分组，并计算数值列的均值和最大值。
- 3. 按分类列分组，并应用一个自定义聚合函数来计算数值列的众数。
- 4. 按两个分类列分组，并计算数值列的均值。
- 5. 按分箱后的数值列分组，并计算数值列的均值。

## 第28章

## 更多聚合

在上一章中，我们介绍了 pandas 的分组以及相关的透视和交叉表功能。我们将更深入地探讨 groupby 对象的 `.transform` 方法和 `.filter` 方法。

### 28.1 保留行的聚合

假设我们仍在查看 JetBrains 数据集，并希望添加一个新列，表示来自某个国家的响应计数。一种方法是创建一个透视表（或分组），统计每个国家的响应数，然后将该数据合并回原始数据框。但是，如果我们跟随 `.groupby` 使用 `.transform` 方法，我们会得到聚合结果，但它们并未被折叠。结果是基于原始索引的。

这也是我倾向于使用 `.groupby` 而非 `.pivot_table` 的原因之一，即灵活性。（来自软件背景并熟悉 SQL 可能也不无裨益）。

以下是每个原始行对应的国家计数。我们可以向 `.transform` 方法提供自定义函数，或者利用现有函数。我们想使用 'size' 函数来获取新的计数。但是，我们只想将其应用于单个列，选择哪一列并不重要，因此我将使用 age：

```
>>> (jb2
...     .groupby('country_live')
...     .age
...     .transform('size')
... )
1          1063
2          2697
10          334
11         2697
13          135
...
54456        99
54457       502
54459       502
54460       298
54461        18
Name: age, Length: 13711, dtype: int64
```

这是创建新列 country_responses 的代码：

```
>>> (jb2
...     .assign(country_responses=(jb2
...    .groupby('country_live')
...    .age
...    .transform('size'))
... )
```

## 28. 更多聚合

### Transform 操作

auto

| | make | year | cylinders | drive | city08 |
|---|---|---|---|---|---|
| 0 | BMW | 1984 | 4.00 | nan | 21 |
| 1 | BMW | 1984 | 4.00 | nan | 21 |
| 2 | Chevrolet | 1984 | 8.00 | nan | 13 |
| 3 | Chevrolet | 1984 | 8.00 | nan | 13 |
| 4 | Ford | 1984 | 4.00 | nan | 21 |
| 232 | BMW | 2020 | 4.00 | Rear-Wheel | 21 |
| 233 | Chevrolet | 2020 | 4.00 | Front-Whee | 22 |
| 234 | Chevrolet | 2020 | 4.00 | Front-Whee | 30 |
| 235 | Ford | 2020 | 4.00 | Front-Whee | 24 |
| 236 | Ford | 2020 | 4.00 | Front-Whee | 24 |

```
(auto
.groupby(['year', 'make'])
.city08
.mean())
```

```
(auto
.groupby(['year', 'make'])
.city08
.transform('mean'))
```

.transform 保留原始索引

| | | | |
|---|---|---|---|
| 1984 | BMW | 21.00 | 0 | 21.00 |
| 1984 | Chevrolet | 13.00 | 1 | 21.00 |
| 1984 | Ford | 21.00 | 2 | 13.00 |
| 1985 | BMW | 19.50 | 3 | 13.00 |
| 1985 | Chevrolet | 11.50 | 4 | 21.00 |
| 2019 | Ford | 16.00 | 232 | 22.50 |
| 2019 | Tesla | 132.00 | 233 | 26.00 |
| 2020 | BMW | 22.50 | 234 | 26.00 |
| 2020 | Chevrolet | 26.00 | 235 | 24.00 |
| 2020 | Ford | 24.00 | 236 | 24.00 |

图 28.1：`.transform` 方法允许我们对分组执行聚合操作，但以原始索引的形式返回聚合结果。

```
...    .groupby('country_live')
...    .age
...    .transform('size'))
... )
```

age are_you_datascientist ... python3_ver country_responses
1    21          True    ...       3.6           1063
2    30          False   ...       3.6           2697
10   21          False   ...       3.8            334
11   21          True    ...       3.9           2697
13   30          True    ...       3.7            135
...  ...         ...     ...       ...             ...
54456 30         False   ...       3.6             99
54457 21         False   ...       3.6            502
54459 21         False   ...       3.7            502
54460 30         True    ...       3.7            298
54461 21         False   ...       3.8             18

[13711 行 x 21 列]

下表列出了 `.transform` 接受的字符串参数（你可以在 `pd.core.groupby.generic.base` 中找到它们）。返回 Series 的参数用 (S) 标记。

| 字符串 | 描述 |
| :--- | :--- |
| 'all' | 如果所有值都为真值，则为每个值返回 True。 |
| 'any' | 如果任何值为真值，则为每个值返回 True。 |
| 'backfill' | 为分组进行后向填充值。 |
| 'bfill' | 为分组进行后向填充值。 |
| 'count' | 分组中非 NA 值的计数。 |
| 'cumcount' | 分组中每个项目的数量，从 0 开始 (S)。 |
| 'cummax' | 每个组的累积最大值。 |
| 'cummin' | 每个组的累积最小值。 |
| 'cumprod' | 每个组的累积乘积。 |
| 'cumsum' | 每个组的累积和。 |
| 'diff' | 每行减去前一行。分组需要是数值型。 |
| 'ffill' | 前向填充每个组。 |
| 'fillna' | 填充每个组的缺失值。必须指定 method ('ffill' 或 'bfill') 或 value 参数。 |
| 'first' | 每个组的第一行。 |
| 'idxmax' | 每个组最大值的索引。 |
| 'idxmin' | 每个组最小值的索引。 |
| 'last' | 每个组的最后一行。 |
| 'mad' | 每个组的平均绝对偏差。 |
| 'max' | 每个组的最大值。 |
| 'mean' | 每个组的平均值。 |
| 'median' | 每个组的中位数。 |
| 'min' | 每个组的最小值。 |
| 'nth' | 每个组的第 N 个值。必须指定 n 参数。 |
| 'nunique' | 每个组的唯一值数量。 |
| 'pad' | 'ffill' 的同义词。 |
| 'pct_change' | 每个组当前行与前一行的百分比变化。分组需要是数值型。 |
| 'prod' | 每个组的乘积。 |
| 'quantile' | 每个组的中位数。指定 q（0-1）以更改分位数。分组需要是数值型。 |
| 'rank' | 每个组的排名。 |
| 'sem' | 每个组的无偏标准误。 |
| 'shift' | 将每个组的行向下移动。可以指定 periods（默认为 1），或对于日期索引指定 freq。 |
| 'size' | 每个组的大小。仅适用于包含单列的分组（不是数据框）。 |
| 'skew' | 每个组的偏度。 |
| 'std' | 每个组的标准差。 |
| 'sum' | 每个组的总和。（会将字符串相加！） |
| 'var' | 每个组的方差。 |

表 28.1：Groupby Transform 字符串

## 28. 更多聚合

### 28.2 过滤分组的部分

我们对分组操作的讨论展示了如何按某些列进行聚合。在上一节中，我们探讨了 groupby 对象的 `.transform` 方法，看到我们可以在分组上计算聚合，但保留原始索引。在本节中，我们将探索如何按聚合条件过滤分组的部分，但以原始索引返回结果。

使用清理后的 JetBrains 数据，让我们移除任何国家大小小于国家中位数大小的行。中位数值似乎是 60.5：

```
>>> (jb2
...    .country_live
...    .value_counts())
United States      2697
Germany            1137
India              1063
United Kingdom      699
France              674
...                 ...
Saudi Arabia         12
Sri Lanka            10
Morocco               9
Tunisia               7
Uzbekistan            4
Name: country_live, Length: 76, dtype: int64
```

```
>>> (jb2
...    .country_live
...    .value_counts()
...    .median())
60.5
```

使用我们现有的 pandas 知识，我们可以计算中位数大小，然后过滤掉低于该大小的国家：

```
>>> countries_to_remove = (jb2
...    .country_live
...    .value_counts()
...    .lt(60.5)
...    .index)
```

以下是结果。请注意索引值在跳跃，暗示正在进行过滤：

```
>>> (jb2
...    .query('~country_live.isin(@countries_to_remove)')
... )
    age are_you_datascientist   ... years_of_coding python3_ver
1      21                  True   ...             3.0        3.6
2      30                 False   ...             3.0        3.6
10     21                 False   ...             1.0        3.8
11     21                  True   ...             3.0        3.9
13     30                  True   ...             3.0        3.7
...   ...                   ...   ...              ...        ...
54450  30                 False   ...            11.0        3.8
54456  30                 False   ...             6.0        3.6
54457  21                 False   ...             1.0        3.6
54459  21                 False   ...             6.0        3.7
54460  30                  True   ...             3.0        3.7
```

260



### 28.2 分组方法

groupby 对象的 `.filter` 方法将前面几行代码合并为一个操作。`.filter` 方法接受一个函数，该函数接收当前分组。如果函数返回 `True`（它必须返回一个标量，而不是一个 Series 或 DataFrame），则这些行将被保留在结果中：

```python
>>> (jb2
... .groupby('country_live')
... .filter(lambda g: g.country_live.size >= 60.5)
... )
```

```
          age are_you_datascientist  ...  years_of_coding python3_ver
1         21                 True  ...              3.0        3.6
2         30                False  ...              3.0        3.6
10        21                False  ...              1.0        3.8
11        21                 True  ...              3.0        3.9
13        30                 True  ...              3.0        3.7
...       ...                   ...  ...              ...        ...
54450     30                False  ...             11.0        3.8
54456     30                False  ...              6.0        3.6
54457     21                False  ...              1.0        3.6
54459     21                False  ...              6.0        3.7
54460     30                 True  ...              3.0        3.7
```

```
[12635 rows x 20 columns]
```

| 方法 | 描述 |
| :--- | :--- |
| g.filter(func, dropna=True, *args, **kwargs) | 返回原始 DataFrame，但移除了被过滤的分组。`func` 是一个谓词函数，它接受一个分组并返回 `True` 以保留该分组的值。如果 `dropna=False`，则计算结果为 `False` 的分组将用 `NaN` 填充。 |
| g.transform(func, *args, **kwargs) | 返回一个具有原始索引的 DataFrame。该函数将接收一个分组，并应返回一个与分组维度相同的 DataFrame。 |

表 28.2：章节分组方法

### 28.3 总结

你经常需要进行分组和聚合，但希望结果保留原始索引，而不是聚合后的索引。`.transform` 方法将允许你保留原始索引。如果你想基于聚合数据进行过滤，但保留原始索引（不包括被过滤的行），请在 groupby 对象上使用 `.filter` 方法。

### 28.4 练习

使用你选择的数据集：

- 1. 添加一个新列，该列是按字符串列分组的数值列的总和。
- 2. 过滤掉按字符串列分组后条目少于 3 个的行。

## 28. 更多聚合

### 过滤操作

```
auto
```

| | make | year | cylinders | drive | city08 |
|---|---|---|---|---|---|
| 0 | BMW | 1984 | 4.00 | nan | 21 |
| 1 | BMW | 1984 | 4.00 | nan | 21 |
| 2 | Chevrolet | 1984 | 8.00 | nan | 13 |
| 3 | Chevrolet | 1984 | 8.00 | nan | 13 |
| 4 | Ford | 1984 | 4.00 | nan | 21 |
| 232 | BMW | 2020 | 4.00 | Rear-Wheel | 21 |
| 233 | Chevrolet | 2020 | 4.00 | Front-Wheel | 22 |
| 234 | Chevrolet | 2020 | 4.00 | Front-Wheel | 30 |
| 235 | Ford | 2020 | 4.00 | Front-Wheel | 24 |
| 236 | Ford | 2020 | 4.00 | Front-Wheel | 24 |

```python
(
    .groupby(['year', 'make'])
    .city08
    .mean() > 20)
)
```

```python
(
    .groupby(['year', 'make'])
    .city08
    .filter(lambda g:g.mean() > 20)
)
```

| | | |
|---|---|---|
| 1984 | BMW | True |
| 1984 | Chevrolet | False |
| 1984 | Ford | True |
| 1985 | BMW | False |
| 1985 | Chevrolet | False |
| 2019 | Ford | False |
| 2019 | Tesla | True |
| 2020 | BMW | True |
| 2020 | Chevrolet | True |
| 2020 | Ford | True |

因过滤结果为假而移除

| | |
|---|---|
| 0 | 21 |
| 1 | 21 |
| 4 | 21 |
| 5 | 21 |
| 16 | 21 |
| 232 | 21 |
| 233 | 22 |
| 234 | 30 |
| 235 | 24 |
| 236 | 24 |

图 28.2：`.filter` 方法允许我们根据分组的聚合结果来过滤原始数据。

## 第 29 章

### 交叉表深入探讨

我们已经看到，你可以使用 `crosstab` 函数来模拟一些 groupby 和数据透视表操作。（事实上，如果你查看 `crosstab` 的源代码，你会看到它内部调用了 `.pivot_table`。而 `.pivot_table` 内部又调用了 `.groupby`！）

让我们使用总统数据来探索交叉表的更多功能。

### 29.1 交叉表摘要

使用 JetBrains 数据集，让我们按国家和年龄总结受访者数量：

```python
>>> pd.crosstab(index=jb2.country_live, columns=jb2.age)
age             18   21    30    40   50   60
country_live
Algeria          2    7     5     3    0    1
Argentina        1   38    44    20    5    1
Armenia          1   13     3     0    0    0
Australia        4   58   110    63   30    9
Austria          1   31    62    22   12    0
...
United States   40  753  1042   478  264  120
Uruguay          0    6    13     1    0    0
Uzbekistan       0    4     0     0    0    0
Venezuela        1   10     4     5    2    0
Viet Nam         1   26     4     1    0    1
```

```
[76 rows x 6 columns]
```

### 29.2 添加边际汇总

`.pivot_table` 和 `crosstab` 都有一个 `margins` 参数，它会在右侧和底部分别添加一列和一行，用于汇总数据：

```python
>>> pd.crosstab(index=jb2.country_live, columns=jb2.age,
...             margins=True)
age             18   21    30    40   50   60   All
country_live
Algeria          2    7     5     3    0    1    18
Argentina        1   38    44    20    5    1   109
Armenia          1   13     3     0    0    0    17
Australia        4   58   110    63   30    9   274
Austria          1   31    62    22   12    0   128
...        ...    ...    ...    ...    ...    ...
Uruguay         0      6     13      1      0      0      20
Uzbekistan      0      4      0      0      0      0       4
Venezuela       1     10      4      5      2      0      22
Viet Nam        1     26      4      1      0      1      33
All           315   5270   5054   2028    822    222   13711
```

```
[77 rows x 7 columns]
```

## 29. 交叉表深入探讨

### 29.3 标准化结果

`crosstab` 函数还有另一个参数 `normalize`，它将计算每个单元格的百分比：

```python
>>> pd.crosstab(index=jb2.country_live, columns=jb2.age,
...             normalize=True)
age            18      21  ...    50     60
country_live                  ...
Algeria       0.000146  0.000511  ...  0.000000  0.000073
Argentina     0.000073  0.002771  ...  0.000365  0.000073
Armenia       0.000073  0.000948  ...  0.000000  0.000000
Australia     0.000292  0.004230  ...  0.002188  0.000656
Austria       0.000073  0.002261  ...  0.000875  0.000000
...                 ...       ...  ...      ...       ...
United States  0.002917  0.054919  ...  0.019255  0.008752
Uruguay        0.000000  0.000438  ...  0.000000  0.000000
Uzbekistan     0.000000  0.000292  ...  0.000000  0.000000
Venezuela      0.000073  0.000729  ...  0.000146  0.000000
Viet Nam       0.000073  0.001896  ...  0.000000  0.000073
```

```
[76 rows x 6 columns]
```

你也可以按列或按行进行标准化。（这与我见过的大多数轴操作相反，因为指定 'columns' 通常意味着沿列轴应用操作。）这里我们将每列标准化为总和为 1：

```python
>>> pd.crosstab(index=jb2.country_live, columns=jb2.age,
...             normalize='columns')
age            18      21  ...    50     60
country_live                  ...
Algeria       0.006349  0.001328  ...  0.000000  0.004505
Argentina     0.003175  0.007211  ...  0.006083  0.004505
Armenia       0.003175  0.002467  ...  0.000000  0.000000
Australia     0.012698  0.011006  ...  0.036496  0.040541
Austria       0.003175  0.005882  ...  0.014599  0.000000
...                 ...       ...  ...      ...       ...
United States  0.126984  0.142884  ...  0.321168  0.540541
Uruguay        0.000000  0.001139  ...  0.000000  0.000000
Uzbekistan     0.000000  0.000759  ...  0.000000  0.000000
Venezuela      0.003175  0.001898  ...  0.002433  0.000000
Viet Nam       0.003175  0.004934  ...  0.000000  0.004505
```

```
[76 rows x 6 columns]
```

如果你按 `'index'` 标准化，每一行的总和将为 1.0：

```python
>>> pd.crosstab(index=jb2.country_live, columns=jb2.age,
...             normalize='index')
age            18      21  ...    50     60
```

### 29.4 使用交叉表的分层列

| country_live | ... | ... |
| --- | --- | --- |
| Algeria | 0.111111 0.388889 ... 0.000000 0.055556 | ... |
| Argentina | 0.009174 0.348624 ... 0.045872 0.009174 | ... |
| Armenia | 0.058824 0.764706 ... 0.000000 0.000000 | ... |
| Australia | 0.014599 0.211679 ... 0.109489 0.032847 | ... |
| Austria | 0.007812 0.242188 ... 0.093750 0.000000 | ... |
| ... | ... | ... |
| United States | 0.014831 0.279199 ... 0.097887 0.044494 | ... |
| Uruguay | 0.000000 0.300000 ... 0.000000 0.000000 | ... |
| Uzbekistan | 0.000000 1.000000 ... 0.000000 0.000000 | ... |
| Venezuela | 0.045455 0.454545 ... 0.090909 0.000000 | ... |
| Viet Nam | 0.030303 0.787879 ... 0.000000 0.030303 | ... |

[76 行 x 6 列]

此外，我们可以使用交叉表创建分层索引和列。让我们看看按人们使用Python的场所和Python版本划分的国家和年龄分布，然后重点关注美国：

```python
>>> (pd.crosstab(index=[jb2.country_live, jb2.age],
...               columns=[jb2.use_python_most, jb2.python3_version_most])
...      .loc[['United States']]
... )
```

| use_python_most | Computer graphics | ... | Web development |
| --- | --- | --- | --- |
| **python3_version_most** | **Python 3_5 or lower** | ... | **Python 3_9** |
| **country_live** | **age** | ... | ... |
| United States | 18 | 0 ... | 0 |
| ... | 21 | 0 ... | 4 |
| ... | 30 | 0 ... | 14 |
| ... | 40 | 0 ... | 8 |
| ... | 50 | 0 ... | 2 |
| ... | 60 | 0 ... | 1 |

[6 行 x 84 列]

让我们再深入一点，只看数据分析和Web开发：

```python
>>> (pd.crosstab(index=[jb2.country_live, jb2.age],
...               columns=[jb2.use_python_most, jb2.python3_version_most])
...      .loc[['United States'], ['Data analysis', 'Web development']]
... )
```

| use_python_most | Data analysis | ... | Web development |
| --- | --- | --- | --- |
| **python3_version_most** | **Python 3_5 or lower** | ... | **Python 3_9** |
| **country_live** | **age** | ... | ... |
| United States | 18 | 0 ... | 0 |
| ... | 21 | 1 ... | 4 |
| ... | 30 | 3 ... | 14 |
| ... | 40 | 0 ... | 8 |
| ... | 50 | 2 ... | 2 |
| ... | 60 | 0 ... | 1 |

[6 行 x 10 列]

## 29. 深入了解交叉表

```python
(pd.crosstab([jb2.country_live, jb2.age], [jb2.use_python_most, jb2.python3_version_most])
.loc[['United States'], ['Data analysis', 'Web development']]
.style.background_gradient(cmap='viridis', axis=None)
)
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_277_0.png)

### 29.5 热力图

让我再教你一个小技巧。还记得我说过人类不擅长提取突出的部分吗？我喜欢添加一些可视化来让这些突出。我将使用 `.style` 属性来更改背景渐变色（这在 Jupyter 中效果很好，如果需要生成图表，我会使用 Seaborn 的 heatmap 函数）：

```python
(pd.crosstab(index=[jb2.country_live, jb2.age], columns=[jb2.use_python_most, jb2.python3_version_most])
.loc[['United States'], ['Data analysis', 'Web development']]
.style.background_gradient(cmap='viridis', axis=None)
)
```

这清楚地表明，在这份数据中，Python 3.8 是最受欢迎的，30岁年龄组也是如此。

### 表格 29.1: 本章方法

| 方法 | 描述 |
| --- | --- |
| pd.crosstab(index, columns, values=None, rownames=None, colnames=None, aggfunc=None, margins=False, margins_name='All', dropna=True, normalize=False) | 根据索引（系列或系列列表）和列（系列或系列列表）创建交叉表（默认为计数）。可以指定一个列（系列）以及一个聚合函数 `aggfunc` 来聚合值。使用 `margins=True` 将添加小计。使用 `dropna=False` 将保留没有值的列。可以对 'all' 值、行（'index'）或 'columns' 进行归一化。 |
| .style.background_gradient( cmap='PuBu', low=0, high=0, axis=0, subset=None, text_color_threshold=0.408, vmin=None, vmax=None, gmap=None) | 在 Jupyter 中使用 Matplotlib 色图 (cmap) 为数据框着色。使用 `vmin` 和 `vmax` 指定色图的端点。如果 `axis=None`，则应用于整个数据框。 |

### 29.6 总结

我们可能生活在没有 `pd.crosstab` 函数的世界中。然而，对于某些操作来说，它是

# 第 30 章
## 数据的融合、转置和堆叠

我们已经展示了很多操作数据框的方法。但我们还没有结束。在本章中，我们将展示一些更复杂的操作，你可以对数据框执行这些操作，让数据为你所用。你可能不会经常用到这些操作，但当你需要时，你会感激它们的存在。

### 30.1 数据融合

我们可以对数据进行的另一种转换是将其“融合”（melt）。在查看融合数据的方法之前，让我们先讨论一下数据的结构。组织相同数据的两种方式是“宽”（也称为 *堆叠* 或 *记录* 形式）和“长”（有时称为 *整洁* 形式）数据。（请注意，这与“大数据”不同，后者指的是数据量。）

OLAP 数据库是一种针对报告优化的分析数据库。在 OLAP 术语中，有 *事实* 和 *维度* 的概念。事实是被测量和报告的值，而维度是描述事实条件的值。一个事实通常有多个维度。在销售场景中，典型的事实是某商品的销售额和成本。维度可能包括商品销售的商店、日期和客户。

然后可以 *切片* 维度以探索数据。我们可能想按商店查看销售情况。维度可能是分层的，一个商店可以有区域、邮政编码或州，我们可以按这些维度中的任何一个查看销售情况。

这里是跟踪学生年龄和分数的数据。测试列是事实列，其他列是维度：

| name | age | test1 | test2 | teacher |
|---|---|---|---|---|
| Adam | 15 | 95 | 80 | Ashby |
| Bob | 16 | 81 | 82 | Ashby |
| Dave | 16 | 89 | 84 | Jones |
| Fred | 15 | | 88 | Jones |

分数数据是宽格式的。与长格式相反，长格式中每行包含一个事实（可能还有描述维度的其他变量）。如果我们认为测试分数是一个事实，那么这个宽格式在一行中有多个事实。因此，它被称为宽格式。

通常，工具要求数据以长格式存储，并且每行只有一个事实。这种格式是 *反规范化* 的，会重复许多维度，但可能使分析更容易。

我们分数数据的一个长版本如下所示（注意我们丢弃了教师信息）：

### 数据融合

scores

| | name | age | test1 | test2 | teacher |
|---|---|---|---|---|---|
| 0 | Adam | 15 | 95.00 | 80 | Ashby |
| 1 | Bob | 16 | 81.00 | 82 | Ashby |
| 2 | Suzy | 16 | 89.00 | 94 | Jones |
| 3 | Fred | 15 | nan | 88 | Jones |

```python
pd.melt(scores, id_vars=['name', 'age'],
        value_vars=['test1', 'test2'])
```

| | name | age | variable | value |
|---|---|---|---|---|
| 0 | Adam | 15 | test1 | 95.00 |
| 1 | Bob | 16 | test1 | 81.00 |
| 2 | Suzy | 16 | test1 | 89.00 |
| 3 | Fred | 15 | test1 | nan |
| 4 | Adam | 15 | test2 | 80.00 |
| 5 | Bob | 16 | test2 | 82.00 |
| 6 | Suzy | 16 | test2 | 94.00 |
| 7 | Fred | 15 | test2 | 88.00 |

图 30.1: 使用 pandas 融合数据。融合允许你将列堆叠在一起。

| name | age | test | score |
|---|---|---|---|
| Adam | 15 | test1 | 95 |
| Bob | 16 | test1 | 81 |
| Dave | 16 | test1 | 89 |
| Fred | 15 | test1 | NaN |
| Adam | 15 | test2 | 80 |
| Bob | 16 | test2 | 82 |
| Dave | 16 | test2 | 84 |
| Fred | 15 | test2 | 88 |

让我们展示如何将宽数据转换为长数据。我们将从创建一个包含分数的数据框开始：

```python
>>> scores = pd.DataFrame({
...     'name':['Adam', 'Bob', 'Dave', 'Fred'],
...     'age': [15, 16, 16, 15],
...     'test1': [95, 81, 89, None],
...     'test2': [80, 82, 84, 88],
...     'teacher': ['Ashby', 'Ashby', 'Jones', 'Jones']})

>>> scores
   name  age  test1  test2 teacher
0  Adam   15   95.0     80   Ashby
1   Bob   16   81.0     82   Ashby
2  Dave   16   89.0     84   Jones
```



# 30. 数据的融化、转置与堆叠

## 30.1. 融化数据

目前，每次考试的成绩都放在单独的列中。如果我们想计算所有考试的平均分，就需要费一番功夫将所有考试成绩列提取出来，堆叠在一起，然后计算均值。让我们将数据融化并转换成*长格式*。下面，我们保留姓名和年龄作为维度，并将考试分数提取为事实：

```
>>> scores.melt(id_vars=['name', 'age'],
...              value_vars=['test1', 'test2'])
   name  age variable  value
0  Adam   15    test1   95.0
1   Bob   16    test1   81.0
2  Dave   16    test1   89.0
3  Fred   15    test1     NaN
4  Adam   15    test2   80.0
5   Bob   16    test2   82.0
6  Dave   16    test2   84.0
7  Fred   15    test2   88.0
```

运用我们已学的技术，可以通过构建方法链来实现此操作。但 `.melt` 方法是一个非常便捷的方法。下面是手动编写的非融化版本：

```
>>> (scores
...   .groupby(['name', 'age'])
...   .apply(lambda g: pd.concat([
...     g[['test1']].rename(columns={'test1':'val'}).assign(var='test1'),
...     g[['test2']].rename(columns={'test2':'val'}).assign(var='test2')]))
...   .reset_index()
...   .drop(columns='level_2')
... )
   name  age   val    var
0  Adam   15  95.0  test1
1  Adam   15  80.0  test2
2   Bob   16  81.0  test1
3   Bob   16  82.0  test2
4  Dave   16  89.0  test1
5  Dave   16  84.0  test2
6  Fred   15   NaN  test1
7  Fred   15  88.0  test2
```

如您所见，融化版本要容易创建得多。如果想将事实列的描述改为更具描述性的名称，可以将其作为 `var_name` 参数传递。我们可以通过提供 `value_name` 参数来更改值列的名称（默认为 `value`）。此处我们将描述改为 `test`，值改为 `score`：

```
>>> scores.melt(id_vars=['name', 'age'],
...              value_vars=['test1', 'test2'],
...              var_name='test', value_name='score')
   name  age   test  score
0  Adam   15  test1   95.0
1   Bob   16  test1   81.0
2  Dave   16  test1   89.0
3  Fred   15  test1     NaN
4  Adam   15  test2   80.0
5   Bob   16  test2   82.0
6  Dave   16  test2   84.0
7  Fred   15  test2   88.0
```

如果想保留教师信息，需要将其包含在 `id_vars` 参数中：

```
>>> scores.melt(id_vars=['name', 'age', 'teacher'],
...         value_vars=['test1', 'test2'],
...         var_name='test', value_name='score')
  name  age teacher  test  score
0  Adam   15  Ashby  test1   95.0
1   Bob   16  Ashby  test1   81.0
2  Dave   16  Jones  test1   89.0
3  Fred   15  Jones  test1    NaN
4  Adam   15  Ashby  test2   80.0
5   Bob   16  Ashby  test2   82.0
6  Dave   16  Jones  test2   84.0
7  Fred   15  Jones  test2   88.0
```

> **注意**

长数据也称为 *整洁* 数据。请参阅 Hadley Wickham 的《整洁数据》论文¹⁴。

### 30.2 逆融化数据

使用数据透视表，我们可以从长格式转换为宽格式。这是我们上一节中融化的数据：

```
>>> melted = scores.melt(id_vars=['name', 'age', 'teacher'],
...         value_vars=['test1', 'test2'],
...         var_name='test', value_name='score')
>>> melted
  name  age teacher  test  score
0  Adam   15  Ashby  test1   95.0
1   Bob   16  Ashby  test1   81.0
2  Dave   16  Jones  test1   89.0
3  Fred   15  Jones  test1    NaN
4  Adam   15  Ashby  test2   80.0
5   Bob   16  Ashby  test2   82.0
6  Dave   16  Jones  test2   84.0
7  Fred   15  Jones  test2   88.0
```

反向操作会更复杂一些，因为我们将从原始数据中保留的 ID 变量放入分层索引中。我通常使用 `.reset_index` 方法展平分层索引。你可以使用 `.pivot_table` 或 `.groupby` 来完成：

```
>>> (melted
... .pivot_table(index=['name', 'age', 'teacher'],
...              columns='test', values='score')
... .reset_index())
test  name  age teacher  test1  test2
0     Adam   15  Ashby   95.0   80.0
1      Bob   16  Ashby   81.0   82.0
2     Dave   16  Jones   89.0   84.0
3     Fred   15  Jones    NaN   88.0
```

¹⁴http://vita.had.co.nz/papers/tidy-data.html

### 逆转融化

melted

| | name | age | variable | value |
|---|---|---|---|---|
| 0 | Adam | 15 | test1 | 95.00 |
| 1 | Bob | 16 | test1 | 81.00 |
| 2 | Suzy | 16 | test1 | 89.00 |
| 3 | Fred | 15 | test1 | nan |
| 4 | Adam | 15 | test2 | 80.00 |
| 5 | Bob | 16 | test2 | 82.00 |
| 6 | Suzy | 16 | test2 | 94.00 |
| 7 | Fred | 15 | test2 | 88.00 |

```
(melted
.pivot_table(index=['name', 'age'],
             columns='variable', values='value')
.reset_index()
)
```

| | name | age | test1 | test2 |
|---|---|---|---|---|
| 0 | Adam | 15 | 95.00 | 80.00 |
| 1 | Bob | 16 | 81.00 | 82.00 |
| 2 | Fred | 15 | nan | 88.00 |
| 3 | Suzy | 16 | 89.00 | 94.00 |

图 30.2：使用 pandas 逆转融化数据。通过透视数据，你可以指定堆叠列（值）的标签列（列）。

```
>>> (melted
...   .groupby(['name', 'age', 'teacher', 'test'])
...   .score
...   .mean()
...   .unstack()
...   .reset_index()
... )
test  name  age teacher  test1  test2
0     Adam   15   Ashby   95.0   80.0
1      Bob   16   Ashby   81.0   82.0
2     Dave   16   Jones   89.0   84.0
3     Fred   15   Jones    NaN   88.0
```

### 30.3 转置数据

我们一直在探索重塑数据的方法。我们已经看到并使用了一种常见的重塑数据方法，即 `.transpose` 方法或 `.T` 属性。记住，这是将行和列互换。我发现我主要在两个地方使用转置：

- 在 Jupyter 中查看更多数据
- 为绘图交换轴

转置通常适用于查看更多数据，因为 pandas 默认使用数值索引。当数值索引进入列时，它占用的水平空间更少，你可以看到更多数据而无需来回滚动。

关于查看数据，我有一些想法。通常在我教学时，学生会问如何在 Jupyter 中关闭 pandas 的默认行为，该行为只显示有限数量的行和列。（如果你真的想，可以修改 `pd.options.display.max_columns` 和 `pd.options.display.min_rows` 来调整这些。）我通常会劝他们不要更改这些设置。

然而，如果你更改这些设置以查看更多数据，并发现自己滚动浏览一百万行数据，你的蜘蛛感应应该会警觉起来，告诉你做法不对。人类不适合通过滚动浏览行数据来寻找有趣的数据。最好使用计算机（经过优化以搜索数据）来查找你可能感兴趣的行。我喜欢的利用计算机为我们搜索的两种方法是可视化和过滤数据。

说到这一点，如果你使用 `.transpose` 方法在屏幕上查看更多数据，你可能不想转置整个数据集。请记住，pandas 按列类型存储和优化数据。如果将包含不同数据类型（字符串、日期、数字）的一行转换为一列，这可能是一个缓慢且消耗内存的操作。最好提取前几行、后几行或采样数据，然后再进行转置。

当我们探索绘图部分的线图时，我们展示了一个转置数据的示例。我们有一个总统数据集，索引中包含总统姓名，列中包含各种技能的评分。当我们绘制此数据的线图时，每个特征都是一条线。相反，我们希望每位总统成为一条线，因此我们转置了数据。

```
In [190]:
jb2
.head(10)
.T
```

```
Out [190]:
```

| | 1 | 2 | 10 | 11 | 13 | 14 | 15 | 17 | 22 | 25 |
|---|---|---|---|---|---|---|---|---|---|---|
| age | 21.0 | 30.0 | 21.0 | 21.0 | 30.0 | 30.0 | 50.0 | 30.0 | 40.0 | 50.0 |
| are_you_datascientist | True | False | False | True | True | True | False | True | False | True |
| company_size | 5000.0 | 5000.0 | 51.0 | 51.0 | 5000.0 | 501.0 | 1001.0 | 2.0 | 51.0 | 11.0 |
| country_live | India | United States | Other country | United States | Belgium | Ecuador | Germany | Chile | Australia | United States |
| employment_status | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization | Fully employed by a company / organization |
| first_learn_about_main_ide | School / University | Friend / Colleague | School / University | Online learning platform / Online course | Social network | Other | Friend / Colleague | Social network | Technical review / Forum / Blog | Search engines |
| how_often_use_main_ide | Daily | Daily | Daily | Daily | Daily | Weekly | Daily | Daily | Daily | Daily |
| ide_main | VS Code | Vim | IntelliJ IDEA | PyCharm Community Edition | VS Code | VS Code | Vim | VS Code | VS Code | PyCharm Professional Edition |
| is_python_main | Yes | Yes | Yes | Yes | Yes | Yes | No, I use Python as a secondary language | Yes | No, I use Python as a secondary language | Yes |
| job_team | Work in a team | Work on your own project(s) independently | Work in a team | Work in a team | Work in a team | Work on your own project(s) independently | Work in a team | Work on your own project(s) independently | Work in a team | Work on your own project(s) independently |
| main_purposes | Both for work and personal | Both for work and personal | Both for work and personal | Both for work and personal | Both for work and personal | For work | For work | Both for work and personal | Both for work and personal | Both for work and personal |
| missing_features_main_ide | No, it has all the features I need | No, it has all the features I need | No, it has all the features I need | No, it has all the features I need | No, it has all the features I need | No, it has all the features I need | Yes - Please list: | No, it has all the features I need | No, it has all the features I need | Yes - Please list: |
| nps_main_ide | 8.0 | 10.0 | 10.0 | 9.0 | 10.0 | 10.0 | 5.0 | 10.0 | 10.0 | 9.0 |
| python_years | 3.0 | 3.0 | 1.0 | 3.0 | 6.0 | 3.0 | 1.0 | 1.0 | 6.0 | 11.0 |
| python3_version_most | 3.6 | 3.6 | 3.8 | 3.9 | 3.7 | 3.8 | 3.6 | 3.8 | 3.7 | 3.8 |
| several_projects | Yes, I work on one main and several side projects | Yes, I work on one main and several side projects | Yes, I work on one main and several side projects | Yes, I work on many different projects | Yes, I work on many different projects | Yes, I work on many different projects | Yes, I work on many different projects | Yes, I work on many different projects | Yes, I work on one main and several side projects | Yes, I work on one main and several side projects |
| team_size | 2 | 5 | 2 | 2 | 2 | 5 | 2 | 0 | 2 | 2 |
| use_python_most | Software prototyping | DevOps / System administration / Writing autom... | Web development | Data analysis | Data analysis | Programming of web parsers / scrapers / crawlers | Web development | Machine learning | Software prototyping | Data analysis |
| years_of_coding | 3.0 | 3.0 | 1.0 | 3.0 | 3.0 | 3.0 | 11.0 | 1.0 | 11.0 | 11.0 |

图 30.4：Jupyter 显示数据框的转置视图。请注意，我们无需滚动即可在屏幕上看到十个完整的数据样本。

### 30.4 堆叠与逆堆叠

我之前使用过 `.unstack` 方法但没有讨论过。它（及其补充方法 `.stack`）是重塑数据的有力方法。从高层次看，`.unstack` 将索引级别移动到列中。我们通常对多索引数据执行此操作，将其中一个索引移至列中（创建分层列）。`.stack` 方法则相反，将多级列移至索引中。

让我们看一个使用 JetBrains 数据的示例：

```
>>> jb2
    age are_you_datascientist  ...  years_of_coding python3_ver
```

## 30. 融合、转置与堆叠数据

| index | country_live | are_you_datascientist | python3_ver | company_size |
|---|---|---|---|---|
| 1 | 21 | True | 3.0 | 3.6 |
| 2 | 30 | False | 3.0 | 3.6 |
| 10 | 21 | False | 1.0 | 3.8 |
| 11 | 21 | True | 3.0 | 3.9 |
| 13 | 30 | True | 3.0 | 3.7 |
| ... | ... | ... | ... | ... |
| 54456 | 30 | False | 6.0 | 3.6 |
| 54457 | 21 | False | 1.0 | 3.6 |
| 54459 | 21 | False | 6.0 | 3.7 |
| 54460 | 30 | True | 3.0 | 3.7 |
| 54461 | 21 | False | 1.0 | 3.8 |

[13711 行 x 20 列]

我们将通过多列分组来创建一个分层或多重索引。让我们按国家查看 `are_you_datascientist` 列的回答大小：

```
>>> (jb2
...     .groupby(['country_live', 'are_you_datascientist'])
...     .size()
... )
```

| country_live | are_you_datascientist | |
|---|---|---|
| Algeria | False | 12 |
| | True | 5 |
| | Other | 1 |
| Argentina | False | 89 |
| | True | 16 |
| .. | .. | .. |
| Venezuela | True | 4 |
| | Other | 2 |
| Viet Nam | False | 16 |
| | True | 14 |
| | Other | 3 |
| Length: 228, dtype: int64 | | |

请注意，结果是一个具有多重索引的序列。这个结果很有用，但有点难以浏览。如果我们让国家作为索引，每个 `are_you_datascientist` 的回答作为独立的列，会更容易查看。我们可以通过将内部索引取消堆叠为列来实现这一点（注意，你也可以用 `pd.crosstab` 来完成这个操作）：

```
>>> (jb2
...     .groupby(['country_live', 'are_you_datascientist'])
...     .size()
...     .unstack()
... )
```

| country_live | are_you_datascientist | False | True | Other |
|---|---|---|---|---|
| Algeria | | 12 | 5 | 1 |
| Argentina | | 89 | 16 | 4 |
| Armenia | | 15 | 2 | 0 |
| Australia | | 210 | 50 | 14 |
| Austria | | 93 | 32 | 3 |
| ... | ... | ... | ... | ... |
| United States | | 2008 | 589 | 100 |
| Uruguay | | 10 | 9 | 1 |
| Uzbekistan | | 3 | 1 | 0 |
| Venezuela | | 16 | 4 | 2 |
| Viet Nam | | 16 | 14 | 3 |

[76 行 x 3 列]

默认情况下，.unstack 将内部索引提升为列。因为这个操作是在序列上执行的，所以它被转换成了数据框。（如果我们在数据框上执行 .unstack，我们将得到一个带有嵌套列的数据框。）

如果我们想提升国家索引（外部索引），我们可以按名称或位置指定它。外部索引 *country_live* 的位置是 0，*are_you_datascientist* 的位置是 1：

```
>>> (jb2
...     .groupby(['country_live', 'are_you_datascientist'])
...     .size()
...     .unstack(0)
... )
```

| are_you_datascientist | country_live | Algeria | Argentina | ... | Venezuela | Viet Nam |
|---|---|---|---|---|---|---|
| False | | 12 | 89 | ... | 16 | 16 |
| True | | 5 | 16 | ... | 4 | 14 |
| Other | | 1 | 4 | ... | 2 | 3 |

[3 行 x 76 列]

在这种情况下，我倾向于使用索引名称（而不是索引位置），因为它更容易理解（也少了一件需要记忆的事情）：

```
>>> (jb2
...     .groupby(['country_live', 'are_you_datascientist'])
...     .size()
...     .unstack('country_live')
... )
```

| are_you_datascientist | country_live | Algeria | Argentina | ... | Venezuela | Viet Nam |
|---|---|---|---|---|---|---|
| False | | 12 | 89 | ... | 16 | 16 |
| True | | 5 | 16 | ... | 4 | 14 |
| Other | | 1 | 4 | ... | 2 | 3 |

[3 行 x 76 列]

### 30.5 堆叠

让我们看看堆叠。之前我们看到，我们可以用 .pivot_table 方法指定多个聚合函数。结果是一个具有分层列的数据框：

```
>>> (jb2
...     .pivot_table(index='country_live',
...                  aggfunc={'age': ['min', 'max'],
...                           'company_size': ['min', 'max']})
... )
```

| country_live | age_max | age_min | company_size_max | company_size_min |
|---|---|---|---|---|
| Algeria | 60 | 18 | 5000 | 1 |
| Argentina | 60 | 18 | 5000 | 1 |
| Armenia | 30 | 18 | 5000 | 1 |
| Australia | 60 | 18 | 5000 | 1 |
| Austria | 50 | 18 | 5000 | 1 |
| ... | .. | .. | .. | .. |

# 堆叠与取消堆叠数据

scores

| | name | age | test1 | test2 | teacher |
|---|---|---|---|---|---|
| 0 | Adam | 15 | 95.00 | 80 | Ashby |
| 1 | Bob | 16 | 81.00 | 82 | Ashby |
| 2 | Suzy | 16 | 89.00 | 94 | Jones |
| 3 | Fred | 15 | nan | 88 | Jones |

```
gb = (scores
    .groupby(['teacher', 'age'])
    .min()
)
```

| | name | test1 | test2 |
|---|---|---|---|
| Ashby, 15 | Adam | 95.00 | 80 |
| Ashby, 16 | Bob | 81.00 | 82 |
| Jones, 15 | Fred | nan | 88 |
| Jones, 16 | Suzy | 89.00 | 94 |

teachers = gb.unstack()

gb = teachers.stack()

| | name (15) | name (16) | test1 (15) | test1 (16) | test2 (15) | test2 (16) |
|---|---|---|---|---|---|---|
| Ashby | Adam | Bob | 95.00 | 81.00 | 80 | 82 |
| Jones | Fred | Suzy | nan | 89.00 | 88 | 94 |

图 30.5：使用 pandas 堆叠和取消堆叠数据。堆叠将列标签放入索引。取消堆叠将索引标签移入列。

```
United States 60 18 5000 1
Uruguay 40 21 5000 2
Uzbekistan 21 21 5000 1
Venezuela 50 18 5000 1
Viet Nam 60 18 5000 1

[76 行 x 4 列]
```

在前面的例子中，我们看到可以通过索引名称（放入索引前的列名）或位置来取消堆叠索引。在这个例子中，我们想将分层列之一堆叠到索引中。列没有名称，所以我们必须使用位置。最外层的列级别是 0。按此级别堆叠会将 age 和 company_size 移入索引：

```
>>> (jb2
...     .pivot_table(index='country_live',
...                  aggfunc={'age': ['min', 'max'],
...                          'company_size': ['min', 'max']}))
... .stack(0)
... )
```

| country_live | | max | min |
|---|---|---|---|
| Algeria | age | 60 | 18 |
| | company_size | 5000 | 1 |
| Argentina | age | 60 | 18 |
| | company_size | 5000 | 1 |
| Armenia | age | 30 | 18 |
| ... | ... | .. | .. |
| Uzbekistan | company_size | 5000 | 1 |
| Venezuela | age | 50 | 18 |
| | company_size | 5000 | 1 |
| Viet Nam | age | 60 | 18 |
| | company_size | 5000 | 1 |

[152 行 x 2 列]

如果我们想将内部列 *max* 和 *min* 移入索引，这是默认行为。或者，我们可以将级别 1 指定为 .stack 的参数：

```
>>> (jb2
... .pivot_table(index='country_live',
...              aggfunc={'age': ['min', 'max'],
...                       'company_size': ['min', 'max']})
... .stack(1)
... )
```

| country_live | | age | company_size |
|---|---|---|---|
| Algeria | max | 60 | 5000 |
| | min | 18 | 1 |
| Argentina | max | 60 | 5000 |
| | min | 18 | 1 |
| Armenia | max | 30 | 5000 |
| ... | .. | ... | ... |
| Uzbekistan | min | 21 | 1 |
| Venezuela | max | 50 | 5000 |
| | min | 18 | 1 |
| Viet Nam | max | 60 | 5000 |
| | min | 18 | 1 |

[152 行 x 2 列]

最后，如果你想更改分层索引或列中级别的顺序，可以使用 .swaplevel 方法：

```
>>> (jb2
... .pivot_table(index='country_live',
...              aggfunc={'age': ['min', 'max'],
...                       'company_size': ['min', 'max']})
... .stack(1)
... .swaplevel()
... )
```

| country_live | | age | company_size |
|---|---|---|---|
| max | Algeria | 60 | 5000 |
| min | Algeria | 18 | 1 |
| max | Argentina | 60 | 5000 |
| min | Argentina | 18 | 1 |
| max | Armenia | 30 | 5000 |
| ... | ... | ... | ... |
| min | Uzbekistan | 21 | 1 |
| max | Venezuela | 50 | 5000 |
| min | Venezuela | 18 | 1 |
| max | Viet Nam | 60 | 5000 |
| min | Viet Nam | 18 | 1 |

[152 行 x 2 列]

### 30.6 扁平化分层索引和列

当你开始应用分组操作时，可能会得到一个分层索引或列。在实践中，我发现这些嵌套结构难以处理，通常希望移除（或扁平化）它们。

让我们先讨论移除分层索引，因为这很简单。我们使用 .reset_index 方法。这是一个具有分层索引的数据框：

```
>>> (jb2
...     .groupby(['country_live', 'age'])
...     .mean()
... )
```

| country_live | age | company_size | ... | python3_ver |
|---|---|---|---|---|
| Algeria | 18 | 2.0 | ... | 3.650000 |
| | 21 | 725.428571 | ... | 3.757143 |
| | 30 | 1.6 | ... | 3.700000 |
| | 40 | 1674.0 | ... | 3.766667 |
| | 50 | <NA> | ... | NaN |
| ... | ... | ... | ... | ... |
| Viet Nam | 21 | 348.346154 | ... | 3.711538 |
| | 30 | 266.25 | ... | 3.750000 |
| | 40 | 51.0 | ... | 3.800000 |
| | 50 | <NA> | ... | NaN |
| | 60 | 1.0 | ... | 3.900000 |

[456 行 x 6 列]

我们可以使用 .reset_index 将每个索引级别推入列中：

```
>>> (jb2
...     .groupby(['country_live', 'age'])
...     .mean()
...     .reset_index()
... )
```

| | country_live | age | ... | years_of_coding | python3_ver |
|---|---|---|---|---|---|
| 0 | Algeria | 18 | ... | 6.000000 | 3.650000 |
| 1 | Algeria | 21 | ... | 2.428571 | 3.757143 |
| 2 | Algeria | 30 | ... | 3.800000 | 3.700000 |
| 3 | Algeria | 40 | ... | 6.666667 | 3.766667 |
| 4 | Algeria | 50 | ... | NaN | NaN |
| .. | ... | ... | ... | ... | ... |
| 451 | Viet Nam | 21 | ... | 1.923077 | 3.711538 |
| 452 | Viet Nam | 30 | ... | 3.500000 | 3.750000 |
| 453 | Viet Nam | 40 | ... | 6.000000 | 3.800000 |
| 454 | Viet Nam | 50 | ... | NaN | NaN |
| 455 | Viet Nam | 60 | ... | 1.000000 | 3.900000 |



## 30.6 展平层级索引与列

另一种方法是，在使用 `.groupby` 时，你可以设置 `as_index` 参数为 `False`，这样结果就不会将分组列插入索引，它们将保持为列：

```python
>>> (jb2
... .groupby(['country_live', 'age'], as_index=False)
... .mean()
... )
    country_live  age  ... years_of_coding  python3_ver
0        Algeria   18  ...      6.000000      3.650000
1        Algeria   21  ...      2.428571      3.757143
2        Algeria   30  ...      3.800000      3.700000
3        Algeria   40  ...      6.666667      3.766667
4        Algeria   50  ...             NaN           NaN
..          ...  ...  ...            ...           ...
451      Viet Nam   21  ...      1.923077      3.711538
452      Viet Nam   30  ...      3.500000      3.750000
453      Viet Nam   40  ...      6.000000      3.800000
454      Viet Nam   50  ...             NaN           NaN
455      Viet Nam   60  ...      1.000000      3.900000
```

现在让我们来探讨展平层级列。可惜的是，`.reset_index` 方法对列名不起作用。我们通常不希望将列名推入行，而是想将它们合并成单一级别的列名。而pandas中没有便捷的方法来做到这一点。

这是一个具有层级列的数据示例。对于每个国家，我们按年龄细分的每个数值列的平均值：

```python
>>> (jb2
... .groupby(['country_live', 'age'])
... .mean()
... .unstack()
... )
              company_size          ... python3_ver
age                18        21      ...       50       60
country_live                                          ...
Algeria           2.0   725.428571     ...       NaN  3.900000
Argentina        51.0   459.789474     ...  3.720000  3.800000
Armenia          11.0  1015.461538     ...       NaN       NaN
Australia         4.25  1055.689655     ...  3.756667  3.777778
Austria          11.0   785.258065     ...  3.700000       NaN
...              ...         ...     ...       ...       ...
United States   707.4  1640.298805     ...  3.742045  3.742500
Uruguay          <NA>       31.0     ...       NaN       NaN
Uzbekistan       <NA>    1265.75     ...       NaN       NaN
Venezuela         2.0       25.1     ...  3.800000       NaN
Viet Nam         51.0  348.346154     ...       NaN  3.900000
```

除了缺乏便捷的列展平方法是pandas API中的一个巨大缺陷外，雪上加霜的是，你必须修改数据框来更新列。记住，修改通常会阻碍我们的链式操作。

## 展平具有多重聚合的分组数据

auto

| | make | year | cylinders | drive |
|---|---|---|---|---|
| **1** | Ferrari | 1985 | 12.00 | Rear-Wheel |
| **2** | Dodge | 1985 | 4.00 | Front-Whee |
| **3** | Dodge | 1985 | 8.00 | Rear-Wheel |
| **4** | Subaru | 1993 | 4.00 | 4-Wheel or |
| **5** | Subaru | 1993 | 4.00 | Front-Whee |
| **41139** | Subaru | 1993 | 4.00 | Front-Whee |
| **41140** | Subaru | 1993 | 4.00 | Front-Whee |
| **41141** | Subaru | 1993 | 4.00 | 4-Wheel or |
| **41142** | Subaru | 1993 | 4.00 | 4-Wheel or |
| **41143** | Subaru | 1993 | 4.00 | 4-Wheel or |

```python
def flatten(df_):
    cols = ['_'.join(cs) for cs in df_.columns.to_flat_index()]
    df_.columns = cols
    return df_
(auto
.groupby('make')
.agg(['min', 'max'])
.pipe(flatten))
```

| | year_min | year_max | cylinders_min | cylinders_max |
|---|---|---|---|---|
| **Acura** | 1986 | 2020 | 4.00 | 6.00 |
| **Audi** | 1984 | 2020 | 4.00 | 12.00 |
| **BMW** | 1984 | 2020 | 2.00 | 12.00 |
| **BYD** | 2012 | 2019 | nan | nan |
| **Bentley** | 1998 | 2019 | 8.00 | 12.00 |
| **VPG** | 2011 | 2013 | 8.00 | 8.00 |
| **Vector** | 1992 | 1997 | 8.00 | 12.00 |
| **Volvo** | 1984 | 2019 | 4.00 | 8.00 |
| **Yugo** | 1986 | 1990 | 4.00 | 4.00 |
| **smart** | 2008 | 2019 | 3.00 | 3.00 |

图 30.6: 分组然后展平层级列。

## 30.6 展平层级索引与列

为了解决这个问题，我创建了一个用于展平列的函数。该函数将每一级列用下划线连接起来。然后我将这个函数与 `.pipe` 方法结合使用。这让我可以在链式操作中执行列展平操作：

```python
>>> def flatten_cols(df):
...     cols = ['_'.join(map(str, vals))
...             for vals in df.columns.to_flat_index()]
...     df.columns = cols
...     return df
```

```python
>>> (jb2
...  .groupby(['country_live', 'age'])
...  .mean()
...  .unstack()
...  .pipe(flatten_cols)
... )
```

| country_live | company_size_18 | ... | python3_ver_60 |
|---|---|---|---|
| Algeria | 2.0 | ... | 3.900000 |
| Argentina | 51.0 | ... | 3.800000 |
| Armenia | 11.0 | ... | NaN |
| Australia | 4.25 | ... | 3.777778 |
| Austria | 11.0 | ... | NaN |
| ... | ... | ... | ... |
| United States | 707.4 | ... | 3.742500 |
| Uruguay | <NA> | ... | NaN |
| Uzbekistan | <NA> | ... | NaN |
| Venezuela | 2.0 | ... | NaN |
| Viet Nam | 51.0 | ... | 3.900000 |

[76 rows x 36 columns]

| 方法 | 描述 |
|---|---|
| `.melt(id_vars=None, value_vars=None, var_name=None, value_name='value', col_level=None, ignore_index=True)` | 返回一个透视后的数据框。将 `value_vars` 中的每个列垂直堆叠。保留 `id_vars` 列。 |
| `g.transform(func, *args, **kwargs)` | 返回一个具有原始索引的数据框。函数将被传递一个分组，并应返回一个与分组维度相同的数据框。 |
| `pd.options.display.max_columns` | 设置属性以配置pandas最多显示这么多列。 |
| `pd.options.display.min_rows` | 设置属性以配置pandas最多显示这么多行。 |
| `.stack(level=-1, dropna=True)` | 将列级别推入索引级别。可以指定列级别（-1是最内层）。 |
| `.unstack(level=-1, dropna=True)` | 将索引级别推入列级别。可以指定索引级别（-1是最内层）。 |
| `.swaplevel(i=-2, j=-1, axis=0)` | 交换多级索引对象的级别（0是最外层，-1（或多级索引的长度）是最内层）。可以为 `i` 和 `j` 指定名称。 |

281

## 30. 融合、转置和堆叠数据

| 方法 | 描述 |
| --- | --- |
| `.reset_index(level=None, drop=False, col_level=0, col_fill='')` | 返回一个具有新索引（或新级别）的数据框。要移除一个级别，请通过 `level`（按位置或名称）指定。位置 0 是最外层，向上递增。或者，-1 是最内层。索引值将移动到列，如果 `drop=True` 则被丢弃。`col_level` 决定在有多个列级别时索引标签的位置，其他级别将获得 `col_fill` 的值。 |
| `.pipe(func, *args, **kwargs)` | 将函数应用于数据框。返回函数的结果。 |

表 30.1: 本章方法

### 30.7 总结

在本章中，我们展示了如何对数据进行透视和逆透视。如果你使用Seaborn库进行绘图，你可能需要转换数据以便使用该库绘图。我们还探索了堆叠和逆堆叠数据。最后，我们展示了如何移除嵌套的列和索引。

### 30.8 练习

使用你选择的数据集：

1. 将两个数值列的值透视到单个列中。添加一个新列来指示这些值的含义。
2. 对上述操作进行逆透视。
3. 按两列分组，取平均值，然后对结果进行逆堆叠。
4. 按两列分组，取平均值，然后对结果进行逆堆叠，并展平列。

# 第31章

# 处理时间序列

在本章中，我们将探索如何操作和处理时间序列数据。需要注意的是，当我们说“时间序列”时，我们指的不是pandas的Series对象，而是具有日期组件的数据。通常我们会将该日期组件放在pandas系列或数据框的索引中，因为这使我们能够轻松地进行时间聚合。

### 31.1 加载数据

在本节中，我将探讨来自美国地质调查局的数据集，该数据集涉及犹他州一条名为Dirty Devil河的河流流量[^15]。

该数据是一个制表符分隔的ASCII文件，详细描述见此处[^16]。

各列是：

- `agency_cd` - 收集数据的机构
- `site_no` - 站点的USGS识别码
- `datetime` - 日期
- `tz_cd` - 时区
- `144166_00060` - 流量（立方英尺/秒）
- `144166_00060_cd` - 流量状态。"A"（已批准），"P"（临时），"e"（估计）。
- `144167_00065` - 水位（英尺）
- `144167_00065_cd` - 水位状态。"A"（已批准），"P"（临时），"e"（估计）。

以下是我加载数据的代码。我还包含了一个`tweak`函数，该函数将日期信息转换为实际日期并重命名一些列。注意该文件不是CSV文件，但我们可以指定制表符作为分隔符。此外，我们需要跳过几行：

[^15]: https://nwis.waterdata.usgs.gov/usa/nwis/uv/?cb_00060=on&cb_00065=on-&format=rdb&site_no=09333500&period=&begin_date=2000-01-01&end_date=2020-09-28

[^16]: https://help.waterdata.usgs.gov/faq/about-tab-delimited-output 另请参见此链接了解“gage”拼写的说明：https://www.usgs.gov/faqs/why-does-usgs-use-spelling-gage-instead-gauge



## 31. 处理时间序列数据

```python
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master'\
...     '/data/dirtydevil.txt'
>>> df = pd.read_csv(url, skiprows=lambda num: num < 34 or num == 35,
...                  sep='\t')
>>> def tweak_river(df_):
...     return (df_
...     .assign(datetime=pd.to_datetime(df_.datetime))
...     .rename(columns={'144166_00060': 'cfs',
...                      '144167_00065': 'gage_height'})
...     .set_index('datetime')
... )
```

```python
>>> dd = tweak_river(df)
>>> dd
```

| datetime                | agency_cd | site_no | ... | gage_height | 144167_00065_cd |
| :---------------------- | :-------- | :------ | :-- | :---------- | :-------------- |
| 2001-05-07 01:00:00     | USGS      | 9333500 | ... | NaN         | NaN             |
| 2001-05-07 01:15:00     | USGS      | 9333500 | ... | NaN         | NaN             |
| 2001-05-07 01:30:00     | USGS      | 9333500 | ... | NaN         | NaN             |
| 2001-05-07 01:45:00     | USGS      | 9333500 | ... | NaN         | NaN             |
| 2001-05-07 02:00:00     | USGS      | 9333500 | ... | NaN         | NaN             |
| ...                     | ...       | ...     | ... | ...         | ...             |
| 2020-09-28 08:30:00     | USGS      | 9333500 | ... | 6.16        | P               |
| 2020-09-28 08:45:00     | USGS      | 9333500 | ... | 6.15        | P               |
| 2020-09-28 09:00:00     | USGS      | 9333500 | ... | 6.15        | P               |
| 2020-09-28 09:15:00     | USGS      | 9333500 | ... | 6.15        | P               |
| 2020-09-28 09:30:00     | USGS      | 9333500 | ... | 6.15        | P               |

[539305 行 x 7 列]

### 31.2 添加时区信息

很多时候，日期列缺少时区信息。在 Dirty Devil 数据集中，*tz_cd* 列包含时区偏移量缩写：

```python
>>> dd.tz_cd
datetime
2001-05-07 01:00:00    MDT
2001-05-07 01:15:00    MDT
2001-05-07 01:30:00    MDT
2001-05-07 01:45:00    MDT
2001-05-07 02:00:00    MDT
                        ...
2020-09-28 08:30:00    MDT
2020-09-28 08:45:00    MDT
2020-09-28 09:00:00    MDT
2020-09-28 09:15:00    MDT
2020-09-28 09:30:00    MDT
Name: tz_cd, Length: 539305, dtype: object
```

我上面忽略了它，并得到了“naive”时间数据。将时区信息放入日期列可能既慢、又容易出错、还令人沮丧。我花了几个小时摆弄这个数据集，试图添加时区信息。

我的结论是，尽管文档和 API 使得 `pd.to_datetime` 看起来应该能处理时区数据，但我不建议走那条路。通常，你应该使用 `pd.to_datetime` 来获取 naive 时间，然后使用 `.dt.tz_localize` 将 naive 时间转换为带时区的时间。

我曾尝试将 `datetime` 和 `tz_cd` 列连接起来，然后传入 `pd.to_datetime`。这确实能工作，但耗时两分钟，而将数据转换为 naive 日期列的代码只用了其中一小部分时间（54 毫秒）。我尝试使用格式字符串、用备用拼写替换时区，以及在 `pd.to_datetime` 中使用偏移量[^1]，试图加快转换速度。这些尝试要么静默失败，要么报错。

在 pandas 核心开发者的帮助下，我用下面的代码将 2 分钟的耗时减少到了 15 秒。关键点在于使用数值化的日期偏移量（而非时区缩写）以及 `utc=True`：

```python
>>> def tweak_river(df_):
...     return (df_
...             .assign(datetime=lambda df_:
...                        pd.to_datetime(df_.datetime + " " +
...                                        df_.tz_cd.str.replace('MST', '-0700')
...                                        .str.replace('MDT', '-0600'),
...                                        format='%Y-%m-%d %H:%M %z', utc=True))
...             .rename(columns={'144166_00060': 'cfs',
...                               '144167_00065': 'gage_height'})
...             .set_index('datetime')
...     )
```

然而，我最终将运行时间降到了 1 秒。代码更复杂了，但这比其他代码快了 15 到 120 倍。

对于我的数据集，我编写了以下函数 `to_america_denver_time`，将我的日期解析（含时区信息）从 2 分钟减少到了 2 秒。我按偏移量列进行分组，然后使用分组名称（即偏移量名称）调用 `.dt.tz_localize`。这会创建一个包含本地时间的日期列。但请注意，它们使用的是偏移量而非时区。

要添加时区，你需要在创建本地时间后使用 `.dt.tz_convert`：

```python
>>> def to_america_denver_time(df_, time_col, tz_col):
...     return (df_
...             .assign(**{tz_col: df_[tz_col].replace('MDT', 'MST7MDT')})
...             .groupby(tz_col)
...             [time_col]
...             .transform(lambda s: pd.to_datetime(s)
...                                .dt.tz_localize(s.name, ambiguous=True)
...                                .dt.tz_convert('America/Denver'))
...     )
```

```python
>>> def tweak_river(df_):
...     return (df_
...             .assign(datetime=to_america_denver_time(df_, 'datetime',
...                                                     'tz_cd'))
...             .rename(columns={'144166_00060': 'cfs',
...                               '144167_00065': 'gage_height'})
...             .set_index('datetime')
...     )
```

```python
>>> dd = tweak_river(df)
```

以下是结果数据：

```python
>>> dd
```

| datetime                   | agency_cd | ... | gage_height | 144167_00065_cd |
| :------------------------- | :-------- | :-- | :---------- | :-------------- |
| 2001-05-07 01:00:00-06:00  | USGS      | ... | NaN         | NaN             |
| 2001-05-07 01:15:00-06:00  | USGS      | ... | NaN         | NaN             |
| 2001-05-07 01:30:00-06:00  | USGS      | ... | NaN         | NaN             |
| 2001-05-07 01:45:00-06:00  | USGS      | ... | NaN         | NaN             |
| 2001-05-07 02:00:00-06:00  | USGS      | ... | NaN         | NaN             |
| ...                        | ...       | ... | ...         | ...             |
| 2020-09-28 08:30:00-06:00  | USGS      | ... | 6.16        | P               |
| 2020-09-28 08:45:00-06:00  | USGS      | ... | 6.15        | P               |
| 2020-09-28 09:00:00-06:00  | USGS      | ... | 6.15        | P               |
| 2020-09-28 09:15:00-06:00  | USGS      | ... | 6.15        | P               |
| 2020-09-28 09:30:00-06:00  | USGS      | ... | 6.15        | P               |

[539305 行 x 7 列]

**注意：** 让我吃亏的一点是，我曾试图使用 'MST' 和 'MDT' 作为偏移量名称。底层处理时区信息的 pytz 库并不喜欢它们。（要查看有效名称列表，请检查 `pytz.all_timezones`。）该数据对应的时区是 *America/Denver*。

### 31.3 探索数据

我打算可视化该河流随时间变化的流量（cfs）：

```python
>>> import matplotlib.pyplot as plt
>>> fig, ax = plt.subplots(dpi=600)
>>> dd.cfs.plot()
```

观察这个可视化图表，似乎存在一些相当大的异常值。（查看直方图或调用 `.describe` 也能证实这一点）：

```python
>>> dd.cfs.describe()
count     493124.000000
mean         104.460537
std          477.341329
min            0.000000
25%           34.700000
50%           81.000000
75%          115.000000
max        35800.000000
Name: cfs, dtype: float64
```

### 31.4 切片时间序列数据

因为 DataFrame 的索引中包含日期时间数据，我们获得了一些特殊的切片能力。我们可以使用代表日期（或日期部分）的字符串进行切片。下面我们将切出 2018 年及之后的所有行：

```python
>>> (dd
... .cfs
... .loc['2018':]
... )
```

![Dirty Devil 河流量可视化图](img/45632ceba5f37f31e6cc5c395788bbc9_298_0.png)

图 31.1：Dirty Devil 河流量可视化图。

```
datetime
2018-01-01 00:00:00-07:00    92.80
2018-01-01 00:15:00-07:00    88.30
2018-01-01 00:30:00-07:00    90.50
2018-01-01 00:45:00-07:00    90.50
2018-01-01 01:00:00-07:00    94.00
                          ...
2020-09-28 08:30:00-06:00     9.53
2020-09-28 08:45:00-06:00     9.20
2020-09-28 09:00:00-06:00     9.20
2020-09-28 09:15:00-06:00     9.20
2020-09-28 09:30:00-06:00     9.20
Name: cfs, Length: 95886, dtype: float64
```

我们也可以包含月份信息。当你在结束切片中只指定月份时，它会包含从该月份开始的所有条目（这与使用 `.loc` 的部分字符串切片和使用 `.iloc` 的位置切片行为不同）：

```python
>>> (dd
...    .cfs
...    .loc['2018/3':'2019/5']
... )
```

| datetime                   | cfs   |
| :------------------------- | :---- |
| 2018-03-01 00:00:00-07:00  | 104.0 |
| 2018-03-01 00:15:00-07:00  | 107.0 |
| 2018-03-01 00:30:00-07:00  | 107.0 |
| 2018-03-01 00:45:00-07:00  | 105.0 |
| 2018-03-01 01:00:00-07:00  | 103.0 |



## 31. 处理时间序列

![](img/45632ceba5f37f31e6cc5c395788bbc9_299_0.png)

图 31.2：2018年3月至2019年5月Dirty Devil河的流量可视化。

```
...
2019-05-31 22:45:00-06:00    121.0
2019-05-31 23:00:00-06:00    123.0
2019-05-31 23:15:00-06:00    123.0
2019-05-31 23:30:00-06:00    125.0
2019-05-31 23:45:00-06:00    123.0
Name: cfs, Length: 43862, dtype: float64
```

让我们可视化一下这段数据的样子：

```
>>> (dd
...     .cfs
...     .loc['2018/3':'2019/5']
...     .plot()
... )
```

我将对可视化进行裁剪，并将上限值限制为400，然后再次尝试可视化：

```
>>> (dd
...     .cfs
...     .loc['2018/3':'2019/5']
...     .clip(upper=400)
...     .plot()
... )
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_300_0.png)

图 31.3：2018年3月至2019年5月Dirty Devil河的流量可视化，数值被裁剪至400。

因为索引是时间序列，我们可以利用其重新采样的能力。如今一个常见的操作是在每日数据之上绘制7天滚动平均数据。`.rolling` 方法接受一个移动窗口大小 `window`，并且与分组操作类似，你通常会对结果进行聚合。让我们来操作一下：

```
>>> dd2018 = (dd
...    .cfs
...    .loc['2018/3':'2019/5']
...    .clip(upper=400))

>>> ax = (dd2018
...    .resample('D')
...    .mean()
...    .plot(figsize=(10,4), alpha=.5, linewidth=1, label='Daily')
...    )

>>> ax = (dd2018
...    .resample('D')
...    .mean()
...    .rolling(7)
...    .mean()
...    .plot(figsize=(10,4), ax=ax, label='7-day Rolling')
...    )
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_301_0.png)

图 31.4：2018年3月至2019年5月Dirty Devil河每日和每周级别流量的可视化，数值被裁剪至400。

```
>>> ax.legend()
>>> ax.set_title('Dirty Devil Flow 2018 (cfs)')
```

### 31.5 缺失的时间序列数据

让我们看看如何处理时间序列中的缺失数据。首先，我们将使用 .isna 进行搜索。.query 方法的一个好处是你可以从它内部调用其他方法。这里我们使用 .query 和 .isna 来查找 cfs 列中的缺失值：

```
>>> (dd
...     [['cfs']]
...     .loc['2018/3':'2019/5']
...     .query('cfs.isna()')
... )
```

| datetime | cfs |
|---|---|
| 2018-07-07 13:15:00-06:00 | NaN |
| 2018-07-07 13:30:00-06:00 | NaN |
| 2018-07-07 13:45:00-06:00 | NaN |
| 2018-07-07 14:00:00-06:00 | NaN |
| 2018-07-07 14:15:00-06:00 | NaN |
| ... | ... |
| 2018-08-18 08:15:00-06:00 | NaN |
| 2018-08-18 08:30:00-06:00 | NaN |
| 2018-08-18 08:45:00-06:00 | NaN |
| 2018-08-18 09:15:00-06:00 | NaN |
| 2018-08-18 10:30:00-06:00 | NaN |
| [337 rows x 1 columns] | |

![](img/45632ceba5f37f31e6cc5c395788bbc9_302_0.png)

图 31.5：Dirty Devil河流量缺失数据的可视化。

以下是用于可视化7月7日至8日缺失数据的代码。这将帮助我们理解各种处理这些缺失值的方法的工作原理：

```
>>> (dd
...    [['cfs']]
...    .loc['2018/7/7':'2018/7/8']
...    .plot(figsize=(10,3))
... )
```

系列章节讨论了填充缺失数据的各种方法。让我们在下面可视化这些方法。我为每条线添加了一个偏移量，以便你能看到其行为：

```
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,3))
>>> dd_july = (dd
...    ['cfs']
...    .loc['2018/7/7 11:00':'2018/7/7 20:00']
... )
```

```
>>> dd_july.plot(ax=ax, label='original', linewidth=2)
>>> (dd_july
...    .bfill()
...    .add(.05)
...    .plot(label='bfill', ax=ax, linewidth=.5))
```

```
>>> (dd_july
...    .ffill()
...    .add(.1)
...    .plot(label='ffill', ax=ax, linewidth=.5))
```

```
>>> (dd_july
...    .interpolate(method='polynomial', order=3)
...    .add(.15)
...    .plot(label='interpolate poly (order 3)', ax=ax, linewidth=.5))
```

```
>>> (dd_july
...    .interpolate()
...    .add(.2)
...    .plot(label='interpolate default', ax=ax, linewidth=.5))
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_303_0.png)

图 31.6：填充Dirty Devil河流量中缺失数据的可视化。

```
>>> (dd_july
...     .interpolate(method='nearest')
...     .add(.25)
...     .plot(label='interpolate nearest', ax=ax, linewidth=.5))

>>> (dd_july
...     .fillna(1)
...     .add(.3)
...     .plot(label='fillna 1', ax=ax, linewidth=.5))

>>> ax.legend()
>>> ax.set_title('Missing Values Demo')
```

### 31.6 探索季节性

时间序列数据可能具有季节性成分。让我们研究如何使用 pandas（及相关工具）来探索这一点。我们将探索 Dirty Devil 数据集的立方英尺每秒列（$cfs$）。我们可以通过结合使用 `.groupby` 和 `.describe` 来总结此列的月度行为。请注意，我们已经有一个包含日期信息的索引，因此人们可能会认为我们可以使用偏移别名 'M' 的 `.resample`。然而，`.resample` 操作会将每个月的结束日期放在索引中，而按月份编号进行的 `.groupby` 在索引中将只有十二个条目：

```
>>> (dd
...     .groupby(dd.index.month)
...     .cfs
...     .describe()
... )
```

| | count | mean | std | ... | 50% | 75% | max |
|---|---|---|---|---|---|---|---|
| datetime | | | | ... | | | |
| 1 | 26011.0 | 117.268802 | 29.000354 | ... | 114.0 | 132.0 | 265.0 |
| 2 | 41309.0 | 125.890293 | 24.280297 | ... | 125.0 | 141.0 | 303.0 |
| 3 | 51807.0 | 127.037609 | 48.885942 | ... | 116.0 | 136.0 | 750.0 |
| 4 | 50669.0 | 82.786214 | 74.133528 | ... | 70.0 | 97.8 | 2140.0 |
| 5 | 49507.0 | 63.007851 | 68.791835 | ... | 43.9 | 78.5 | 1960.0 |
| 6 | 41379.0 | 74.327241 | 139.857378 | ... | 32.0 | 82.5 | 2460.0 |
| 7 | 37089.0 | 62.775011 | 115.285805 | ... | 17.4 | 68.2 | 1660.0 |
| 8 | 37584.0 | 74.676246 | 247.800553 | ... | 25.6 | 59.1 | 7320.0 |
| 9 | 42272.0 | 128.309332 | 546.921269 | ... | 20.0 | 55.9 | 9540.0 |
| 10 | 44647.0 | 196.285529 | 1455.942059 | ... | 57.4 | 80.9 | 35800.0 |
| 11 | 42165.0 | 97.194344 | 39.743333 | ... | 89.3 | 105.0 | 766.0 |
| 12 | 28685.0 | 100.042608 | 26.700535 | ... | 97.8 | 113.0 | 407.0 |

[12 rows x 8 columns]

我们也可以通过绘图来可视化这些成分。这是一个将每个月的平均值绘制为条形图的链式调用：

```
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> (dd
... .groupby(dd.index.month)
... ['cfs']
... .describe()
... ['mean']
... .plot.bar(ax=ax)
... )
```

我们也可以绘制各分位数的折线图（我没有显示最大值，因为有太多异常值，它会使Y轴爆炸）：

```
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> (dd
... .groupby(dd.index.month)
... ['cfs']
... .describe()
... .loc[:, 'min':'75%']
... .plot.bar(ax=ax)
... )
```

为了更加花哨，我们可以利用 pandas 的 .boxplot 方法，但那样的话，我更喜欢使用 Seaborn<sup>18</sup>，它构建在 Matplotlib 和 pandas 之上，提供了强大的功能。我将使用 Seaborn 的 boxplot 函数，并将裁剪后的测量值传递给 data 参数。我们还需要指定在 x 和 y 轴上绘制什么。我从索引中创建一个包含月份数据的列（并将其从 *datetime* 重命名为 *Month*），并将 *cfs* 列分别用于 x 和 y：

![](img/45632ceba5f37f31e6cc5c395788bbc9_305_0.png)

图 31.8：Dirty Devil河流量月度分位数的可视化。

![](img/45632ceba5f37f31e6cc5c395788bbc9_305_1.png)

图 31.9：Dirty Devil河流量月度分位数的箱线图。

```
>>> import seaborn as sns
>>> fig, ax = plt.subplots(dpi=600, figsize=(10,4))
>>> sns.boxplot(data=dd.assign(cfs=dd.cfs.clip(upper=400)),
...     x=dd.index.month.rename('Month'), y='cfs', ax=ax)
```

这样的图表可以帮助我们理解数据中看到的月度模式。对于更复杂的时间序列分析，我会考虑使用像 Kats<sup>19</sup> 这样的库。

<sup>18</sup>https://seaborn.pydata.org/

<sup>19</sup>https://facebookresearch.github.io/Kats/



### 31.7 重采样数据

我们在时间序列部分探讨过重采样，但我想展示一下使用偏移别名带来的部分强大功能。我们将使用来自 Dirty Devil 数据集的水流数据来深入探讨重采样。该数据以15分钟为间隔进行采样：

```
>>> dd.cfs
datetime
2001-05-07 01:00:00-06:00    71.00
2001-05-07 01:15:00-06:00    71.00
2001-05-07 01:30:00-06:00    71.00
2001-05-07 01:45:00-06:00    70.00
2001-05-07 02:00:00-06:00    70.00
                          ...
2020-09-28 08:30:00-06:00     9.53
2020-09-28 08:45:00-06:00     9.20
2020-09-28 09:00:00-06:00     9.20
2020-09-28 09:15:00-06:00     9.20
2020-09-28 09:30:00-06:00     9.20
Name: cfs, Length: 539305, dtype: float64
```

让我们将这些信息从15分钟的间隔聚合为每日间隔。因为索引中包含日期信息，我们可以结合使用 `.resample` 和 `'D'`（每日）作为偏移别名。我将使用 `.median` 作为聚合方法，因为水流数据呈现严重的偏态分布：

```
>>> (dd
...     .resample('D')
...     .median()
... )
                           site_no    cfs  gage_height
datetime                                               
2001-05-07 00:00:00-06:00  9333500.0  71.50          NaN
2001-05-08 00:00:00-06:00  9333500.0  69.00          NaN
2001-05-09 00:00:00-06:00  9333500.0  63.50          NaN
2001-05-10 00:00:00-06:00  9333500.0  55.00          NaN
2001-05-11 00:00:00-06:00  9333500.0  55.00          NaN
...                             ...    ...          ...
2020-09-24 00:00:00-06:00  9333500.0   9.53         6.16
2020-09-25 00:00:00-06:00  9333500.0  10.20         6.18
2020-09-26 00:00:00-06:00  9333500.0  10.90         6.20
2020-09-27 00:00:00-06:00  9333500.0  10.20         6.18
2020-09-28 00:00:00-06:00  9333500.0   9.53         6.16

[7085 rows x 3 columns]
```

### 31.8 使用偏移别名的规则

如果我们想合并多天，也可以通过在别名前提供一个数字 *规则* 来实现。你可以在偏移别名前插入一个数字。在这个例子中，我们将使用 '2D' 来聚合每两天的数据。请注意结果索引的变化：

```
>>> (dd
...     .resample('2D')
...     .median()
... )
                           site_no    cfs  gage_height
datetime
2001-05-07 00:00:00-06:00 9333500.0 69.00 NaN
2001-05-09 00:00:00-06:00 9333500.0 56.00 NaN
2001-05-11 00:00:00-06:00 9333500.0 54.00 NaN
2001-05-13 00:00:00-06:00 9333500.0 47.00 NaN
2001-05-15 00:00:00-06:00 9333500.0 54.00 NaN
...
2020-09-20 00:00:00-06:00 9333500.0 6.83 6.07
2020-09-22 00:00:00-06:00 9333500.0 7.68 6.10
2020-09-24 00:00:00-06:00 9333500.0 9.86 6.17
2020-09-26 00:00:00-06:00 9333500.0 10.50 6.19
2020-09-28 00:00:00-06:00 9333500.0 9.53 6.16

[3543 rows x 3 columns]
```

### 31.9 组合偏移别名

我们也可以组合偏移别名。如果我们想按三天、2小时和10分钟的间隔进行聚合，可以将所有这些规则与偏移别名组合成一个字符串：

```
>>> (dd
...   .resample('3D2H10min')
...   .median()
... )

site_no  cfs  gage_height
datetime
2001-05-07 00:00:00-06:00 9333500.0 67.00 NaN
2001-05-10 02:10:00-06:00 9333500.0 55.00 NaN
2001-05-13 04:20:00-06:00 9333500.0 49.00 NaN
2001-05-16 06:30:00-06:00 9333500.0 50.00 NaN
2001-05-19 08:40:00-06:00 9333500.0 46.00 NaN
...
2020-09-14 13:20:00-06:00 9333500.0 5.79 6.030
2020-09-17 15:30:00-06:00 9333500.0 6.04 6.040
2020-09-20 17:40:00-06:00 9333500.0 7.11 6.080
2020-09-23 19:50:00-06:00 9333500.0 10.03 6.175
2020-09-26 22:00:00-06:00 9333500.0 9.86 6.170

[2293 rows x 3 columns]
```

### 31.10 锚定偏移别名

偏移别名中的某些频率允许你修改频率窗口的结束时间。你可以将此操作用于每周、每季度和每年的频率。请注意，默认情况下季度在3月、6月、9月和12月结束：

```
>>> (dd
...   .resample('Q')
...   .median()
... )

site_no  cfs  gage_height
datetime
2001-06-30 00:00:00-06:00 9333500.0 44.00 NaN
2001-09-30 00:00:00-06:00 9333500.0 27.00 NaN
2001-12-31 00:00:00-07:00 9333500.0 85.00 NaN
2002-03-31 00:00:00-07:00 9333500.0 122.00 NaN
2002-06-30 00:00:00-06:00  9333500.0  46.00       NaN
...                       ...        ...       ...
2019-09-30 00:00:00-06:00  9333500.0  13.30      6.21
2019-12-31 00:00:00-07:00  9333500.0  92.10      6.75
2020-03-31 00:00:00-06:00  9333500.0  126.00     6.99
2020-06-30 00:00:00-06:00  9333500.0  23.20      6.55
2020-09-30 00:00:00-06:00  9333500.0  5.79       5.96

[78 rows x 3 columns]
```

我们可以附加 `-JAN` 来强制季度在1月、4月、7月和10月结束：

```
>>> (dd
...     .resample('Q-JAN')
...     .median()
... )
                  site_no    cfs  gage_height
datetime                                   
2001-07-31 00:00:00-06:00  9333500.0   42.0          NaN
2001-10-31 00:00:00-07:00  9333500.0   39.0          NaN
2002-01-31 00:00:00-07:00  9333500.0  116.0          NaN
2002-04-30 00:00:00-06:00  9333500.0   96.0          NaN
2002-07-31 00:00:00-06:00  9333500.0   13.0          NaN
...                        ...        ...         ...
2019-10-31 00:00:00-06:00  9333500.0   12.8          6.25
2020-01-31 00:00:00-07:00  9333500.0  116.0          6.84
2020-04-30 00:00:00-06:00  9333500.0  116.0          6.98
2020-07-31 00:00:00-06:00  9333500.0   13.9          6.37
2020-10-31 00:00:00-06:00  9333500.0    0.5          5.49

[78 rows x 3 columns]
```

对于每年和每季度的偏移别名，你可以使用 -JAN、-FEB、... -DEC 来更改锚点。对于每周的偏移别名，你可以使用 -SUN、-MON、... -SAT 来更改锚点。

### 31.11 重采样到更细粒度的频率

请记住，这条河流的流量数据是以15分钟为频率的。如果我们想要将其频率设为两分钟，可以这样做：

```
>>> (dd
...     .resample('2min')
...     .median()
... )
                        site_no    cfs  gage_height
datetime                                          
2001-05-07 01:00:00-06:00  9333500.0   71.0          NaN
2001-05-07 01:02:00-06:00        NaN    NaN          NaN
2001-05-07 01:04:00-06:00        NaN    NaN          NaN
2001-05-07 01:06:00-06:00        NaN    NaN          NaN
2001-05-07 01:08:00-06:00        NaN    NaN          NaN
...                           ...    ...         ...
2020-09-28 09:22:00-06:00        NaN    NaN          NaN
2020-09-28 09:24:00-06:00        NaN    NaN          NaN
2020-09-28 09:26:00-06:00        NaN    NaN          NaN
2020-09-28 09:28:00-06:00        NaN    NaN          NaN
2020-09-28 09:30:00-06:00  9333500.0    9.2          6.15

[5100736 rows x 3 columns]
```

你会注意到现在出现了一堆缺失数据。你可能需要参考关于缺失数据的部分，并采用适当的选项来处理它。下面，我们对缺失值进行插值：

```
>>> (dd
...     .resample('2min')
...     .median()
...     .interpolate()
... )

                     site_no    cfs  gage_height
datetime                                          
2001-05-07 01:00:00-06:00  9333500.0   71.0          NaN
2001-05-07 01:02:00-06:00  9333500.0   71.0          NaN
2001-05-07 01:04:00-06:00  9333500.0   71.0          NaN
2001-05-07 01:06:00-06:00  9333500.0   71.0          NaN
2001-05-07 01:08:00-06:00  9333500.0   71.0          NaN
...                              ...    ...          ...
2020-09-28 09:22:00-06:00  9333500.0    9.2         6.15
2020-09-28 09:24:00-06:00  9333500.0    9.2         6.15
2020-09-28 09:26:00-06:00  9333500.0    9.2         6.15
2020-09-28 09:28:00-06:00  9333500.0    9.2         6.15
2020-09-28 09:30:00-06:00  9333500.0    9.2         6.15

[5100736 rows x 3 columns]
```

### 31.12 使用 pd.Grouper 对日期列进行分组

`.resample` 方法是聚合索引中包含日期数据的强大方式。但如果你想按包含日期信息的列来聚合 DataFrame 呢？这时就要用到 `pd.Grouper` 类了。

下面是一个使用 `.resample` 在 Dirty Devil 数据上进行锚定偏移别名聚合的示例。它按在1月结束的季度进行聚合：

```
>>> (dd
...     .resample('Q-JAN')
...     .median()
... )

                            site_no    cfs  gage_height
datetime                                          
2001-07-31 00:00:00-06:00  9333500.0   42.0          NaN
2001-10-31 00:00:00-07:00  9333500.0   39.0          NaN
2002-01-31 00:00:00-07:00  9333500.0  116.0          NaN
2002-04-30 00:00:00-06:00  9333500.0   96.0          NaN
2002-07-31 00:00:00-06:00  9333500.0   13.0          NaN
...                              ...    ...          ...
2019-10-31 00:00:00-06:00  9333500.0   12.8         6.25
2020-01-31 00:00:00-07:00  9333500.0  116.0         6.84
2020-04-30 00:00:00-06:00  9333500.0  116.0         6.98
2020-07-31 00:00:00-06:00  9333500.0   13.9         6.37
2020-10-31 00:00:00-06:00  9333500.0    0.5         5.49

[78 rows x 3 columns]
```

假设我们有一个想要进行聚合的日期列（我将把索引移入一列，命名为 *datetime*），我们可以使用 `pd.Grouper` 执行相同的聚合。`key` 参数指定要分组的列，`freq` 参数指定偏移别名：



# 31.12. 使用 pd.Grouper 对日期列进行分组

```python
>>> (
... dd
...    .reset_index()
...    .groupby(pd.Grouper(key='datetime', freq='Q-JAN'))
...    .median()
... )
```

| site_no | cfs | gage_height |
|---|---|---|
| 2001-07-31 00:00:00-06:00 | 9333500.0 | 42.0 | NaN |
| 2001-10-31 00:00:00-07:00 | 9333500.0 | 39.0 | NaN |
| 2002-01-31 00:00:00-07:00 | 9333500.0 | 116.0 | NaN |
| 2002-04-30 00:00:00-06:00 | 9333500.0 | 96.0 | NaN |
| 2002-07-31 00:00:00-06:00 | 9333500.0 | 13.0 | NaN |
| ... | ... | ... | ... |
| 2019-10-31 00:00:00-06:00 | 9333500.0 | 12.8 | 6.25 |
| 2020-01-31 00:00:00-07:00 | 9333500.0 | 116.0 | 6.84 |
| 2020-04-30 00:00:00-06:00 | 9333500.0 | 116.0 | 6.98 |
| 2020-07-31 00:00:00-06:00 | 9333500.0 | 13.9 | 6.37 |
| 2020-10-31 00:00:00-06:00 | 9333500.0 | 0.5 | 5.49 |

[78 行 x 3 列]

| 方法 | 描述 |
|---|---|
| `pd.to_datetime(arg, errors='raise', dayfirst=False, yearfirst=False, utc=False, format=None, exact=True, unit=None, infer_datetime_format=False, origin='unix', cache=True)` | 将参数转换为日期时间。不保证返回 datetime64 类型。使用 `utc=True` 可将本地时间转换为 UTC（时区感知）时间。使用 format 参数指定 strftime 字符串。解析自纪元以来的时间时，设置 unit='s' 表示秒。 |
| `s.dt.tz_localize(tz, ambiguous='raise', nonexistent='raise')` | 返回转换为指定时区的日期。设置 `tz=None` 可转换为本地时间。对于模糊时间（时钟因夏令时回调），设置为 'infer' 可根据顺序推断，或提供 True/False 数组来指定夏令时/非夏令时时间，或设为 'NaT' 留空。对于不存在的时间（时钟前拨），将 nonexistent 设为 'shift_forward'、'shift_backward'、'NaT' 或 timedelta 对象。 |
| `s.dt.tz_convert(tz)` | 从现有时区转换为另一个时区。设置 `tz=None` 可转换为 UTC 时间。 |
| `df.loc` | 如果你的数据框/序列具有日期时间索引，可以使用部分日期字符串进行切片。 |
| `df.resample(rule, axis=0, closed=None, label=None, convention='start', kind=None, on=None, level=None, origin='start_day')` | 返回重采样后的数据框（索引中包含日期，或使用 `on` 指定日期列）。将 `closed` 设置为 'right' 以包含区间右侧（对于 M/A/Q/BM/BQ/W，默认为 'right'）。将 `label` 设置为 'right' 以使用右侧标签作为桶标签。可以指定起始时间戳。 |
| `df.rolling(window, min_periods=None, center=False, win_type=None, on=None, axis=0, closed=None, method='single')` | 返回用于执行聚合计算的窗口对象。 |
| `s.bfill(axis=0, limit=None, downcast=None)` | 向后填充缺失值。是 `s.fillna(method='bfill')` 的另一种语法。 |
| `s.ffill(axis=0, limit=None, downcast=None)` | 向前填充缺失值。是 `s.fillna(method='ffill')` 的另一种语法。 |

# 31. 处理时间序列

```python
s.interpolate(method='linear', axis=0, limit=None, limit_direction='forward', limit_area=None, downcast=None, **kwargs,)
```

返回插值后的序列。

```python
s.fillna(value=None, method=None, axis=0, limit=None, downcast=None)
```

使用值（标量、字典、序列）或方法（'ffill'、'bfill' 或 'nearest'）填充缺失数据。

```python
pd.Grouper(key=None, level=None, freq=None, axis=0, sort=False, closed=None, label=None, convention=None, origin='start_day', offset=None, dropna=True)
```

基于列（key）或日期索引（key=None）和偏移别名（freq）返回分组对象。

表 31.1：本章方法

### 31.13 总结

pandas 中有许多工具可以操作时间序列数据。我建议在操作数据时大量结合可视化，以验证结果。

### 31.14 练习

使用你选择的数据集：

- 1. 将日期列从字符串转换为正确的日期格式。
- 2. 按月份名称分组数据，并查看均值。
- 3. 按每年的每个月分组数据，并查看均值。
- 4. 将日期列插入索引，并按日期切出部分行。

# 第 32 章

# 连接数据框

数据框存储表格数据。数据库也存储表格数据。你可以对数据框执行许多与对数据库表相同的操作。在本节中，我们将探讨连接数据框的理论。

以下是我们将用于示例的两个表：

| Index | color | name |
|---|---|---|
| 0 | Blue | John |
| 1 | Blue | George |
| 2 | Purple | Ringo |

| Index | carcolor | name |
|---|---|---|
| 3 | Red | Paul |
| 1 | Blue | George |
| 2 | | Ringo |

### 32.1 向数据框添加行

假设我们有两个数据框，希望将它们合并为一个包含两者所有行的数据框。最简单的方法是使用 concat 函数。下面我们创建这些数据框：

```python
>>> import pandas as pd
>>> import numpy as np
>>> df1 = pd.DataFrame({'name': ['John', 'George', 'Ringo'],
...                     'color': ['Blue', 'Blue', 'Purple']})
>>> df2 = pd.DataFrame({'name': ['Paul', 'George', 'Ringo'],
...                     'carcolor': ['Red', 'Blue', np.nan]},
...                    index=[3, 1, 2])
```

pandas 库中的 concat 函数接受一个要合并的数据框列表。当你希望将多个文件合并为一个数据框时，此函数非常有用。它会找到所有同名列，并为每个重复的列使用单个列。在这个例子中，*name* 列是两个数据框共有的：

```python
>>> pd.concat([df1, df2])
  carcolor   color      name
0      NaN    Blue      John
1      NaN    Blue     George
   carcolor  color    name
2       NaN  Purple     Ringo
3       Red     NaN      Paul
1      Blue     NaN    George
2       NaN     NaN     Ringo
```

请注意，.concat 会保留索引值，因此结果数据框中会有重复的索引值。如果你希望在出现重复时引发错误，可以传递 verify_integrity=True 参数设置：

```python
>>> pd.concat([df1, df2], verify_integrity=True)
Traceback (most recent call last):
  ...
ValueError: Indexes have overlapping values:
  Int64Index([1, 2], dtype='int64')
```

或者，如果你希望 pandas 为你创建新的索引值，可以传递 ignore_index=True 作为参数：

```python
>>> pd.concat([df1, df2], ignore_index=True)
  carcolor  color    name
0      NaN   Blue    John
1      NaN   Blue   George
2      NaN  Purple    Ringo
3      Red     NaN     Paul
4     Blue     NaN   George
5      NaN     NaN    Ringo
```

### 32.2 向数据框添加列

concat 函数也可以基于索引值而非列来对齐数据框。如果你设置 axis=1，就会得到这种行为。我不常使用这个操作，而是使用 .assign 来创建列。不过，以下是沿着列轴进行 concat 的一个例子：

```python
>>> pd.concat([df1, df2], axis=1)
    name  color   name carcolor
0   John   Blue     NaN     NaN
1  George   Blue  George    Blue
2  Ringo  Purple   Ringo     NaN
3    NaN    NaN    Paul     Red
```

注意，这会重复 name 列。使用 SQL，我们可以基于公共列连接两个数据库表。如果要对数据框执行类似于数据库连接的操作，我们需要使用 .merge 方法。我们将在下一节介绍这个方法。

### 32.3 连接

数据库有不同类型的连接。四种常见的连接包括内连接、外连接、左连接和右连接。数据框有两种方法来支持这些操作：.join 和 .merge。我更喜欢 .merge 方法。

> 注意
.join 方法旨在基于索引而非列进行连接。在实践中，我发现我更常基于列而非索引值进行连接。

# 内连接

df1

| name | pet |
|---|---|
| Fred | Dog |
| Suzy | Dog |
| Suzy | Cat |
| Bob | Fish |

df2

| Name | Color |
|---|---|
| Suzy | Black |
| Suzy | Blue |
| Suzy | Red |
| Fred | Green |
| Joe | Yellow |
| Joe | Blue |

```python
(
df1
 .merge(df2.assign(name=df2.Name))
)
```

| name | pet | Name | Color |
|---|---|---|---|
| Fred | Dog | Fred | Green |
| Suzy | Dog | Suzy | Black |
| Suzy | Dog | Suzy | Blue |
| Suzy | Dog | Suzy | Red |
| Suzy | Cat | Suzy | Black |
| Suzy | Cat | Suzy | Blue |
| Suzy | Cat | Suzy | Red |

注意，每个 Suzy 行都与 df2 中的每个 Suzy 匹配！

图 32.1：.merge 方法默认执行内连接。结果数据框将仅包含连接列值在两个数据框中都存在的行。

如果你希望 .join 方法基于列值进行连接，你需要先将该列设置为索引：

```python
>>> df1.set_index('name').join(df2.set_index('name'))
         color carcolor
name                   
John      Blue      NaN
George    Blue     Blue
Ringo    Purple      NaN
```

直接使用 .merge 方法更简单。

.merge 方法的默认连接类型是内连接。.merge 方法会在要连接的数据框中查找公共列名。该方法对齐这些列中的值。如果两列中的值相同，则保留它们以及两个数据框的其余列。在对齐列中仅出现在一个数据框中的行将被丢弃：

```python
>>> df1.merge(df2)  # 内连接
       name color carcolor
0  George   Blue     Blue
1    Ringo  Purple      NaN
```

当传入 how='outer' 参数设置时，将执行外连接。同样，该方法会查找公共列名。它对齐这些列的值，并添加



## 32. 连接数据框

## 左连接

df1

|   | name | pet |
|---|------|-----|
| 0 | Fred | Dog |
| 1 | Suzy | Dog |
| 2 | Suzy | Cat |
| 3 | Bob  | Fish|

df2

|   | Name | Color |
|---|------|-------|
| 0 | Suzy | Black |
| 1 | Suzy | Blue  |
| 2 | Suzy | Red   |
| 3 | Fred | Green |
| 4 | Joe  | Yellow|
| 5 | Joe  | Blue  |

```python
(df1
 .merge(df2.assign(name=df2.Name), how='left')
)
```

|   | name | pet  | Name | Color |
|---|------|------|------|-------|
| 0 | Fred | Dog  | Fred | Green |
| 1 | Suzy | Dog  | Suzy | Black |
| 2 | Suzy | Dog  | Suzy | Blue  |
| 3 | Suzy | Dog  | Suzy | Red   |
| 4 | Suzy | Cat  | Suzy | Black |
| 5 | Suzy | Cat  | Suzy | Blue  |
| 6 | Suzy | Cat  | Suzy | Red   |
| 7 | Bob  | Fish | nan  | nan   |

![](img/45632ceba5f37f31e6cc5c395788bbc9_315_0.png)

注意，每个 Suzy 行都与 df2 中的每个 Suzy 匹配！Bob 有缺失值。

图 32.2：左连接保留了左合并列（橙色和红色）的所有值。右数据框中独有的值（黄色）被丢弃。注意 *Suzy* 的组合爆炸，因为左侧的每个值都与右侧的所有值匹配。

来自两个数据框其他列的值。如果任一数据框在连接字段中的值在另一个数据框中不存在，新列将用 NaN 填充：

```python
>>> df1.merge(df2, how='outer')
     name  color carcolor
0   John    Blue      NaN
1  George    Blue     Blue
2   Ringo  Purple      NaN
3    Paul     NaN     Red
```

要执行 *左连接*，传入 `how='left'` 参数设置。左连接仅保留调用 `.merge` 方法的数据框中列的值。如果另一个数据框缺少对齐的值，则用 NaN 填充它们的值：

```python
>>> df1.merge(df2, how='left')
     name  color carcolor
0   John    Blue      NaN
1  George    Blue     Blue
2   Ringo  Purple      NaN
```

## 右连接

```python
df1
```

```python
df2
```

|   | name | pet |
|---|------|-----|
| 0 | Fred | Dog |
| 1 | Suzy | Dog |
| 2 | Suzy | Cat |
| 3 | Bob  | Fish|

|   | Name | Color |
|---|------|-------|
| 0 | Suzy | Black |
| 1 | Suzy | Blue  |
| 2 | Suzy | Red   |
| 3 | Fred | Green |
| 4 | Joe  | Yellow|
| 5 | Joe  | Blue  |

```python
(df1
 .merge(df2.assign(name=df2.Name), how='right')
)
```

|   | name | pet  | Name | Color |
|---|------|------|------|-------|
| 0 | Suzy | Dog  | Suzy | Black |
| 1 | Suzy | Cat  | Suzy | Black |
| 2 | Suzy | Dog  | Suzy | Blue  |
| 3 | Suzy | Cat  | Suzy | Blue  |
| 4 | Suzy | Dog  | Suzy | Red   |
| 5 | Suzy | Cat  | Suzy | Red   |
| 6 | Fred | Dog  | Fred | Green |
| 7 | Joe  | nan  | Joe  | Yellow|
| 8 | Joe  | nan  | Joe  | Blue  |

![](img/45632ceba5f37f31e6cc5c395788bbc9_316_0.png)

注意，每个 Suzy 行都与 df2 中的每个 Suzy 匹配！Joe 有缺失值。

图 32.3：右连接保留了右合并列（橙色和黄色）的所有值。左数据框中独有的值（红色）被丢弃。

```python
>>> df1.merge(df2, how='right')
      name  color  carcolor
0  George   Blue      Blue
1   Ringo  Purple       NaN
2     Paul    NaN       Red
```

如果我们想在名称不同的列上连接，可以使用 `left_on` 和 `right_on` 参数。如果我们不想在所有公共列上合并，我们也可以指定列的子集：

```python
>>> df1.merge(df2, how='right', left_on='color',
...            right_on='carcolor')
  name_x  color name_y  carcolor
0   John   Blue  George     Blue
1  George   Blue  George     Blue
2    NaN    NaN    Paul      Red
3    NaN    NaN   Ringo       NaN
```

`.merge` 方法还有其他几个参数，在实践中很有用。下表列出了它们：

## 32. 连接数据框

## 外连接

df1

df2

|   | name | pet |
|---|------|-----|
| 0 | Fred | Dog |
| 1 | Suzy | Dog |
| 2 | Suzy | Cat |
| 3 | Bob  | Fish|

|   | Name | Color |
|---|------|-------|
| 0 | Suzy | Black |
| 1 | Suzy | Blue  |
| 2 | Suzy | Red   |
| 3 | Fred | Green |
| 4 | Joe  | Yellow|
| 5 | Joe  | Blue  |

```python
(df1
 .merge(df2.assign(name=df2.Name), how='outer')
)
```

|   | name | pet  | Name | Color |
|---|------|------|------|-------|
| 0 | Fred | Dog  | Fred | Green |
| 1 | Suzy | Dog  | Suzy | Black |
| 2 | Suzy | Dog  | Suzy | Blue  |
| 3 | Suzy | Dog  | Suzy | Red   |
| 4 | Suzy | Cat  | Suzy | Black |
| 5 | Suzy | Cat  | Suzy | Blue  |
| 6 | Suzy | Cat  | Suzy | Red   |
| 7 | Bob  | Fish | nan  | nan   |
| 8 | Joe  | nan  | Joe  | Yellow|
| 9 | Joe  | nan  | Joe  | Blue  |

![](img/45632ceba5f37f31e6cc5c395788bbc9_317_0.png)

注意，每个 Suzy 行都与 df2 中的每个 Suzy 匹配！Bob 和 Joe 有缺失值。

图 32.4：外连接保留了左右合并列的所有值。

| 参数         | 含义                                                                                 |
|--------------|--------------------------------------------------------------------------------------|
| on           | 连接依据的列名。字符串或列表。（默认是名称的交集）。                                 |
| left_on      | 左数据框的列名。字符串或列表。当名称不重叠时使用。                                   |
| right_on     | 右数据框的列名。字符串或列表。当名称不重叠时使用。                                   |
| left_index   | 基于左数据框索引连接。布尔值                                                         |
| right_index  | 基于右数据框索引连接。布尔值                                                         |

### 32.4 连接指示器

`.merge` 方法有一个选项可以添加一个列，该列指示行中的数据来自何处。如果包含 `indicator=True` 参数，pandas 将创建一个名为 `_merge` 的列。`indicator` 参数也可以是一个字符串，在这种情况下，新列将使用该字符串的名称而不是 `_merge`。

`_merge` 列将具有 `left_only`、`right_only` 或 `both` 的值，以指示该行分别来自调用 `.merge` 的数据框、传入的数据框，或两者兼有：

```python
>>> df1.merge(df2, how='outer',
...     indicator=True)
      name   color carcolor        _merge
0     John    Blue     NaN      left_only
1   George    Blue    Blue          both
2     Ringo  Purple     NaN          both
3      Paul     NaN     Red     right_only
```

### 32.5 合并验证

`.merge` 方法最近添加了一个有用的选项，即 `validate` 参数。如果连接验证了一个约束，它将引发 `MergeError`。该约束可以是 `'1:1'`、`'1:m'` 或 `'m:1'`，以确保连接键确实是一对一、一对多或多对一。您也可以指定 `'m:m'` 以表示多对多，但该约束总是被忽略。

在以下示例中，左键是 *color*，其值不唯一（多），右键是 *carcolor*，其值是唯一的（一），因此约束应为 `'m:1'`。如果我们传入错误的约束，例如一对多约束，将引发 `MergeError`：

```python
>>> df1.merge(df2, how='right', left_on='color',
...     right_on='carcolor', validate='1:m')
Traceback (most recent call last):
  ...
pandas.errors.MergeError: Merge keys are not unique in left dataset; not a one-to-many merge
```

此参数对于检查数据是否符合预期非常有用。我建议在合并后验证数据。

### 32.6 连接数据示例

在上一节中，我们讨论了连接数据背后的理论。在本节中，我们将看一个具体的例子。

我们在本书中看到的大部分数据都是通过单个 CSV 文件提供的。有时我们拥有来自多个来源的数据，我们需要将它们组合起来。本节将探讨连接一个真实世界的数据集。

### 32.7 Dirty Devil 流量和天气数据

在本节中，我们将重新讨论 Dirty Devil 数据。让我们加载流量和水尺高度数据。在这种情况下，我们将 *datetime* 列保留为列，而不将其用作索引：

```python
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     'dirtydevil.txt'
>>> df = pd.read_csv(url, skiprows=lambda num: num < 34 or num == 35,
...     sep='\t')
>>> def to_us_mountain_time(df_, time_col, tz_col):
...     return (df_
...         .assign(**{tz_col: df_[tz_col].replace('MDT',
...                         'MST7MDT')})
...         .groupby(tz_col)
...         [time_col]
...         .transform(lambda s: pd.to_datetime(s)
...                    .dt.tz_localize(s.name, ambiguous=True)
...                    .dt.tz_convert('US/Mountain'))
...     )
>>> def tweak_river(df_):
...     return (df_
...         .assign(datetime=to_us_mountain_time(df_, 'datetime', 'tz_cd'))
...         .rename(columns={'144166_00060': 'cfs',
...                         '144167_00065': 'gage_height'}))
```



## 32. 合并数据框

```python
dd = tweak_river(df)
dd
agency_cd   site_no   ...   gage_height 144167_00065_cd
0   USGS   9333500  ...          NaN            NaN
1   USGS   9333500  ...          NaN            NaN
2   USGS   9333500  ...          NaN            NaN
3   USGS   9333500  ...          NaN            NaN
4   USGS   9333500  ...          NaN            NaN
...   ...    ...  ...          ...            ...
539300   USGS   9333500  ...         6.16               P
539301   USGS   9333500  ...         6.15               P
539302   USGS   9333500  ...         6.15               P
539303   USGS   9333500  ...         6.15               P
539304   USGS   9333500  ...         6.15               P

[539305 rows x 8 columns]
```

我还将加载一些来自犹他州汉克斯维尔（河流附近城市）的气象数据<sup>20</sup>。然后，我们将把这两个数据集合并在一起，以便同时拥有流量数据以及温度和降水量信息。

一些有趣的列包括：

* *DATE* - 日期
* *PRCP* - 降水量，单位为英寸
* *TMIN* - 当日最低温度（华氏度）
* *TMAX* - 当日最高温度（华氏度）
* *TOBS* - 观测温度（华氏度），即测量时的温度

```python
>>> url = 'https://github.com/mattharrison/datasets/raw/master/data/'\
...     'hanksville.csv'

>>> temp_df = pd.read_csv(url)
>>> def tweak_temp(df_):
...     return (df_
...             .assign(DATE=pd.to_datetime(df_.DATE)
...                    .dt.tz_localize('US/Mountain', ambiguous=False))
...             .loc[:,['DATE', 'PRCP', 'TMIN', 'TMAX', 'TOBS']]
...     )

>>> temp_df = tweak_temp(temp_df)
>>> temp_df
                    DATE  PRCP  TMIN  TMAX  TOBS
0 2000-01-01 00:00:00-07:00  0.02  21.0  43.0  28.0
1 2000-01-02 00:00:00-07:00  0.03  24.0  39.0  24.0
2 2000-01-03 00:00:00-07:00  0.00   7.0  39.0  18.0
3 2000-01-04 00:00:00-07:00  0.00   5.0  39.0  25.0
4 2000-01-05 00:00:00-07:00  0.00  10.0  44.0  22.0
...                       ...   ...   ...   ...   ...
```

6843 2020-09-20 00:00:00-06:00 0.00 46.0 92.0 83.0
6844 2020-09-21 00:00:00-06:00 0.00 47.0 92.0 84.0
6845 2020-09-22 00:00:00-06:00 0.00 54.0 84.0 77.0
6846 2020-09-23 00:00:00-06:00 0.00 47.0 91.0 87.0
6847 2020-09-24 00:00:00-06:00 0.00 43.0 94.0 88.0

[6848 rows x 5 columns]
```

20 https://www.ncdc.noaa.gov/cdo-web/

### 32.8 合并数据

pandas API 提供了一个用于合并数据的函数 `pd.merge`。它还有两个用于连接数据的方法，`.join` 和 `.merge`，它们是对该函数的封装。我将使用 `.merge` 方法。

让我们尝试使用 `.merge` 并按日期进行合并。此方法会尝试按具有相同名称的列进行合并。`dd` 数据框有一个 *datetime* 列，而 `temp_df` 有一个 *DATE* 列。我们可以使用 `left_on` 和 `right_on` 参数来帮助它知道如何对齐数据。`.merge` 方法默认尝试进行 *内连接*。这意味着在合并列中具有相同值的行将被连接在一起：

```python
>>> (dd
...     .merge(temp_df, left_on='datetime', right_on='DATE')
...     )
            agency_cd   site_no             datetime  ...   TMIN  TMAX  TOBS
0          USGS  9333500 2001-05-08 00:00:00-06:00  ...   43.0  85.0  58.0
1          USGS  9333500 2001-05-09 00:00:00-06:00  ...   36.0  92.0  64.0
2          USGS  9333500 2001-05-10 00:00:00-06:00  ...   50.0  92.0  67.0
3          USGS  9333500 2001-05-11 00:00:00-06:00  ...   46.0  87.0  60.0
4          USGS  9333500 2001-05-12 00:00:00-06:00  ...   45.0  93.0  72.0
...        ...      ...                   ...  ...    ...   ...   ...
4968       USGS  9333500 2020-09-20 00:00:00-06:00  ...   46.0  92.0  83.0
4969       USGS  9333500 2020-09-21 00:00:00-06:00  ...   47.0  92.0  84.0
4970       USGS  9333500 2020-09-22 00:00:00-06:00  ...   54.0  84.0  77.0
4971       USGS  9333500 2020-09-23 00:00:00-06:00  ...   47.0  91.0  87.0
4972       USGS  9333500 2020-09-24 00:00:00-06:00  ...   43.0  94.0  88.0

[4973 rows x 13 columns]
```

这看起来成功了，但存在一些问题。请记住，`dd` 数据集的频率是15分钟，而 `temp_df` 只有每日数据，所以我们只使用了午夜的值。我们可能应该使用重采样技巧来计算每个日期的流量中位数，然后再进行合并。在这种情况下，我们将希望使用分组数据的索引进行合并，因此我们指定 `left_index=True`：

```python
>>> (dd
...     .groupby(pd.Grouper(key='datetime', freq='D'))
...     .median()
...     .merge(temp_df, left_index=True, right_on='DATE')
...     )
            site_no     cfs  gage_height  ...   TMIN  TMAX  TOBS
492     9333500.0  71.50          NaN  ...   41.0  82.0  55.0
493     9333500.0  69.00          NaN  ...   43.0  85.0  58.0
494     9333500.0  63.50          NaN  ...   36.0  92.0  64.0
495     9333500.0  55.00          NaN  ...   50.0  92.0  67.0
496     9333500.0  55.00          NaN  ...   46.0  87.0  60.0
...          ...    ...          ...  ...    ...   ...   ...
6843    9333500.0   6.83         6.07  ...   46.0  92.0  83.0
6844    9333500.0   6.83         6.07  ...   47.0  92.0  84.0
```

6845 9333500.0 7.39 6.09 ... 54.0 84.0 77.0
6846 9333500.0 7.97 6.11 ... 47.0 91.0 87.0
6847 9333500.0 9.53 6.16 ... 43.0 94.0 88.0

[6356 rows x 8 columns]
```

这样看起来更好（并且给了我们更多的数据行）。

### 32.9 验证合并后的数据

让我们验证一下我们是否进行了一对一的连接，即流量数据中的每个日期都只与温度数据中的一个日期匹配。我们可以使用 `validate` 参数来做到这一点：

```python
>>> (dd
...     .groupby(pd.Grouper(key='datetime', freq='D'))
...     .median()
...     .merge(temp_df, left_index=True, right_on='DATE',
...            how='inner', validate='1:1')
... )
        site_no   cfs  gage_height  ...  TMIN  TMAX  TOBS
492  9333500.0  71.50          NaN  ...  41.0  82.0  55.0
493  9333500.0  69.00          NaN  ...  43.0  85.0  58.0
494  9333500.0  63.50          NaN  ...  36.0  92.0  64.0
495  9333500.0  55.00          NaN  ...  50.0  92.0  67.0
496  9333500.0  55.00          NaN  ...  46.0  87.0  60.0
...         ...    ...          ...  ...   ...   ...   ...
6843 9333500.0   6.83         6.07  ...  46.0  92.0  83.0
6844 9333500.0   6.83         6.07  ...  47.0  92.0  84.0
6845 9333500.0   7.39         6.09  ...  54.0  84.0  77.0
6846 9333500.0   7.97         6.11  ...  47.0  91.0  87.0
6847 9333500.0   9.53         6.16  ...  43.0  94.0  88.0

[6356 rows x 8 columns]
```

由于没有引发 `MergeError`，我们知道我们的数据具有不重复的日期字段。

### 32.10 合并数据的可视化

你们知道我是可视化的忠实粉丝。让我们来可视化合并后的时间序列。我们将在合并链上添加内容：将日期放入索引，提取2014年及之后的年份，使用 *cfs*、*gage_height*、*PRCP* 和 *TOBS* 列，插值缺失值，计算15天的滚动平均值，并将结果绘制在各自的子图中：

```python
>>> fig, ax = plt.subplots(dpi=600)
>>> (dd
...     .groupby(pd.Grouper(key='datetime', freq='D'))
...     .median()
...     .merge(temp_df, left_index=True, right_on='DATE',
...            how='inner', validate='1:1')
...     .set_index('DATE')
...     .loc['2014':,['cfs', 'gage_height', 'PRCP', 'TOBS']]
...     .interpolate()
...     .rolling(15)
...     .mean()
...     .plot(subplots=True, figsize=(10,8), ax=ax)
... )
>>> fig.suptitle('Dirty Devil Metrics (15 day average)')
```

## 肮脏魔鬼河指标（15天平均值）

![](img/45632ceba5f37f31e6cc5c395788bbc9_322_0.png)

这是温度与河流流量的散点图。我按照一年中的月份为它们着色：

```python
>>> fig, ax = plt.subplots(dpi=600)
>>> dd2 = (dd
    .groupby(pd.Grouper(key='datetime', freq='D'))
    .median()
    .merge(temp_df, left_index=True, right_on='DATE',
           how='inner', validate='1:1')
    .query('cfs < 400')
    )
>>> (dd2
    .plot.scatter(x='cfs', y='TOBS', c=dd2.DATE.dt.month,
                  ax=ax, cmap='hsv', alpha=.5)
    )
>>> ax.set_title('Observation Temperature (TOBS) '
    'vs River Flow (cubic feet per sec)\nColored by Month')
```

| 方法 | 描述 |
| :--- | :--- |
| `pd.concat(objs, axis=0, join='outer', ignore_index=False, keys=None, levels=None, names=None, verify_integrity=False, sort=False, copy=True)` | 沿指定轴组合一个对象列表。 |



## 32. 连接数据框

| 方法 | 描述 |
|------|------|
| `df.set_index(keys, drop=True, append=False, verify_integrity=False)` | 返回一个具有新索引的数据框。`keys`参数可以是列名、用于索引的标签序列（或numpy数组），或列名/序列的列表。`drop`参数指示是否删除用于索引的列。`append`参数允许添加额外的索引级别。可以通过设置`verify_integrity=True`来检查重复的索引值。 |
| `df.join(other, on=None, how='left', lsuffix='', rsuffix='', sort=False)` | 返回一个将`df`与`other`通过索引名连接的数据框。可以指定连接方式为`'left'`、`'right'`、`'outer'`或`'inner'`。如果列名重叠，可以指定后缀。或者，可以使用`on`来指定`df`中要与`other`的索引连接的列名。建议使用`df.merge`代替。 |
| `df.merge(right, how='inner', on=None, left_on=None, right_on=None, left_index=False, right_index=False, sort=False, suffixes=('_x', '_y'), copy=True, indicator=False, validate=None)` | 返回一个将`df`与`other`通过重叠列连接的数据框。可以指定连接方式为`'left'`、`'right'`、`'outer'`、`'inner'`或`'cross'`。可以用`on`指定特定的列。可以用`left_on`和`right_on`指定任一数据框的唯一列。可以用`left_index`和`right_index`在索引上连接。可以用`'one_to_one'`（`'1:1'`）、`'one_to_many'`（`'1:m'`）或`'many_to_one'`（`'m:1'`）来验证合并。`'many_to_many'`（`'m:m'`）不做任何检查。 |

## 表 32.1：章节方法

### 32.11 总结

数据通常通过与其他数据结合来增加其实用性。在20世纪70年代，*关系代数*被发明用来描述表格数据之间的各种连接。`DataFrame`的`.merge`方法让我们在pandas世界中对表格数据应用这些操作。本章描述了通过`.merge`可以进行的连接操作以及四种基本连接类型。

### 32.12 练习

- 1. 创建一个员工数据框。它应包含：

| 索引 | 姓名 | 公司 |
|-------|------|---------|
| 0 | Fred | AMZN |
| 1 | John | GOOG |
| 2 | Sally | GOOG |
| 3 | Annie | NFLX |

创建一个地点数据框。它应包含：

# 观测温度 (TOBS) 与河流流量 (立方英尺/秒)
按月份着色

![](img/45632ceba5f37f31e6cc5c395788bbc9_324_0.png)

| 索引 | 股票代码 | 地点 |
|-------|--------|----------|
| 0     | AMZN   | 西雅图  |
| 1     | GOOG   | 旧金山 |

- 1. 我们需要进行哪种类型的连接才能获取每位员工的地点？
- 2. 你将如何验证这个连接？

## 第 33 章

## 导出数据

本书的大部分内容都涉及探索数据、调整数据和可视化数据。此外，你可能还需要与他人共享数据。在本章中，我们将探讨一些用于导出数据的方法。

### 33.1 肮脏魔鬼数据

在本节中，我们将重新审视“肮脏魔鬼”数据。让我们加载流量和水位数据：

```
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master\
...     '/data/dirtydevil.txt'
>>> df = pd.read_csv(url, skiprows=lambda num: num <34 or num == 35,
...                 sep='\t')
>>> def to_denver_time(df_, time_col, tz_col):
...     return (df_
...         .assign(**{tz_col: df_[tz_col].replace('MDT', 'MST7MDT')})
...         .groupby(tz_col)
...         [time_col]
...         .transform(lambda s: pd.to_datetime(s)
...             .dt.tz_localize(s.name, ambiguous=True)
...             .dt.tz_convert('America/Denver'))
...     )

>>> def tweak_river(df_):
...     return (df_
...         .assign(datetime=to_denver_time(df_, 'datetime', 'tz_cd'))
...         .rename(columns={'144166_00060': 'cfs',
...                          '144167_00065': 'gage_height'})
...         .set_index('datetime')
...     )

>>> dd = tweak_river(df)
>>> dd
```

datetime | agency_cd | ... | gage_height | 144167_00065_cd
--- | --- | --- | --- | ---
2001-05-07 01:00:00-06:00 | USGS | ... | NaN | NaN
2001-05-07 01:15:00-06:00 | USGS | ... | NaN | NaN
2001-05-07 01:30:00-06:00 | USGS | ... | NaN | NaN
2001-05-07 01:45:00-06:00 | USGS | ... | NaN | NaN
2001-05-07 02:00:00-06:00 | USGS | ... | NaN | NaN

```
2020-09-28 08:30:00-06:00     USGS   ...     6.16     P
2020-09-28 08:45:00-06:00     USGS   ...     6.15     P
2020-09-28 09:00:00-06:00     USGS   ...     6.15     P
2020-09-28 09:15:00-06:00     USGS   ...     6.15     P
2020-09-28 09:30:00-06:00     USGS   ...     6.15     P

[539305 行 x 7 列]
```

### 33.2 读取与写入

pandas中有一堆处理数据导入的函数。它们都以`read_`开头。类似地，数据框对象上有类似的导出方法。这些导出方法以`.to_`开头。我们将在本章中讨论常见的导出方法。

### 33.3 创建CSV文件

逗号分隔值（CSV）文件无处不在。它自20世纪70年代初就已存在。这种格式的好处是人类可读，而这就是它大部分的优点了。在很长一段时间里，CSV文件没有标准。2005年发布了一个标准，但损害已经造成。因此，转义机制、编码、标头处理和数据类型都存在问题。当你查看`pd.read_csv`函数的接口时，你可以看到pandas开发者为解决所有这些问题所做的尝试。它有超过40个参数！

要将我们的数据写入文件，我们可以使用`.to_csv`方法。需要注意的是，默认情况下，pandas会在CSV中写入索引值，但在读取CSV时，除非我们指定索引的列，否则它会创建一个新的索引：

```
>>> dd.to_csv('/tmp/dd.csv')
```

> **注意**
如果你不提供文件名，`.to_csv`将返回本应写入文件的字符串内容，而不是实际写入文件。我们将在本书中利用这一点来查看导出内容的样子。

让我们看看导出的前五行是什么样子：

```
>>> print(dd.head(5).to_csv())
datetime,agency_cd,site_no,tz_cd,cfs,144166_00060_cd,gage_height,14416
2001-05-07 01:00:00-06:00,USGS,9333500,MDT,71.0,A:[91],,
2001-05-07 01:15:00-06:00,USGS,9333500,MDT,71.0,A:[91],,
2001-05-07 01:30:00-06:00,USGS,9333500,MDT,71.0,A:[91],,
2001-05-07 01:45:00-06:00,USGS,9333500,MDT,70.0,A:[91],,
2001-05-07 02:00:00-06:00,USGS,9333500,MDT,70.0,A:[91],,
```

如果我们想读取此文件并将*datetime*设置为索引，可以使用以下代码：

```
>>> dd2 = pd.read_csv('/tmp/dd.csv', index_col='datetime')
```

请注意，CSV文件除了尝试将字符串转换为数字外，不会进行太多类型转换。你可以使用`parse_dates`参数尝试将索引转换为正确的日期，但我建议创建一个调整函数并重新查看处理时区的部分，以正确处理此问题（提示：它看起来会与上面的`tweak_river`函数非常相似）。

### 33.4 导出到Excel

另一个常用的选项是将数据框导出为Excel电子表格。这种方法的好处是世界基本上围绕着Excel运转。每个人在幼儿园就学会了如何使用它，商学院至今仍在教授它。因此，Excel驱动着大部分的商业世界。

> **注意**

你必须确保安装了`openpyxl`才能使用Excel支持。通常只安装pandas库不会安装完整的Excel支持。

让我们将数据导出到Excel：

```
>>> dd.to_excel('/tmp/dd.xlsx')
Traceback (most recent call last):
  ...
ValueError: Excel does not support datetimes with timezones.
Please ensure that datetimes are timezone unaware before writing to Excel.
```

哎呀！这不太成功。我们需要在导出到Excel之前删除时区信息。

请注意，导出到Excel比写入CSV文件慢一点。（还要注意Excel可以读取CSV文件，所以如果你可以处理没有pandas在xlsx文件中插入的有限格式和类型信息，向你那些Excel迷朋友发送CSV文件可能也可以。）:

```
>>> (dd
...   .reset_index()
...   .assign(datetime=lambda df_: df_.datetime.dt.tz_convert(tz=None))
...   .set_index('datetime')
...   .to_excel('/tmp/dd.xlsx')
... )
```

Excel的另一个好处是你可以在一个电子表格中写入多个工作表。在这个例子中，我们将2010年的数据写入一个工作表，将2011年的数据写入另一个工作表：

```
>>> writer = pd.ExcelWriter('/tmp/dd2.xlsx')
>>> dd2 = (dd
...   .reset_index()
...   .assign(datetime=lambda df_: df_.datetime.dt.tz_convert(tz=None))
...   .set_index('datetime')
... )
>>> (dd2
...   .loc['2010':'2010-12-31']
...   .to_excel(writer, sheet_name='2010')
... )
>>> (dd2
...   .loc['2011':'2011-12-31']
...   .to_excel(writer, sheet_name='2011')
... )
>>> writer.save()
```



## 33. 导出数据

### 33.5 Feather

这是一个相对较新的选项。Feather是一种用于持久化数据框中列式数据的二进制文件格式。这并不奇怪，因为pandas的创造者也参与了它的开发。Feather通常速度很快，并且能保留类型信息（在大多数情况下）。如果你碰巧需要处理R、Julia或其他语言的数据，它也应该能被这些语言支持。

> **注意**
> 你需要安装`feather-format`库才能使用此功能。

让我们尝试导出数据：

```
>>> dd.to_feather('/tmp/dd.fea')
Traceback (most recent call last):
  ...
ValueError: feather does not support serializing
<class 'pandas.core.indexes.datetimes.DatetimeIndex'> for the index;
you can .reset_index() to make the index into column(s)
```

哎呀。看来我们需要将索引转换为非日期类型：

```
>>> (dd
...  .reset_index()
...  .to_feather('/tmp/dd.fea')
... )
```

让我们看看它在保留信息方面表现如何：

```
>>> dd2 = pd.read_feather('/tmp/dd.fea')
>>> dd2.set_index('datetime').equals(dd)
True
```

太棒了！看起来这方法有效（除了我们的索引问题）。Feather相对较快，并且支持大多数数据类型。

### 33.6 SQL

你可以使用`.to_sql`方法将数据框存入SQL表。在这个例子中，我们将创建一个SQLite数据库，并将数据插入名为`dd`的表中。

> **注意**
> 你需要安装`sqlalchemy`才能使用SQL功能。

```
>>> import sqlite3
>>> con = sqlite3.connect('dd.db')
>>> dd.to_sql('dd', con, if_exists='replace')
让我们从数据库中读取：
>>> import sqlalchemy as sa
>>> eng = sa.create_engine('sqlite:///dd.db')
>>> sa_con = eng.connect()
>>> dd2 = pd.read_sql('dd', sa_con, index_col='datetime')
>>> dd2.equals(dd)
False
```

```
>>> dd2
            agency_cd  site_no  ... gage_height  144167_00065_cd
datetime                                          ...
2001-05-07 01:00:00     USGS  9333500  ...         NaN            None
2001-05-07 01:15:00     USGS  9333500  ...         NaN            None
2001-05-07 01:30:00     USGS  9333500  ...         NaN            None
2001-05-07 01:45:00     USGS  9333500  ...         NaN            None
2001-05-07 02:00:00     USGS  9333500  ...         NaN            None
...                    ...      ...  ...         ...              ...
2020-09-28 08:30:00     USGS  9333500  ...        6.16                P
2020-09-28 08:45:00     USGS  9333500  ...        6.15                P
2020-09-28 09:00:00     USGS  9333500  ...        6.15                P
2020-09-28 09:15:00     USGS  9333500  ...        6.15                P
2020-09-28 09:30:00     USGS  9333500  ...        6.15                P

[539305 rows x 7 columns]
```

看起来我们可以从数据库中读取表，但它与原始数据并不相等。仔细检查发现，我们带有有时区感知日期的索引在存储时保留了时区数据，但当数据从数据库取出时，这部分信息被丢弃了。

这里有一个使用`sqlite3`命令行工具检查数据库的示例：

```
$ sqlite3 dd.db
SQLite version 3.31.1 2020-01-27 19:55:54
Enter ".help" for usage hints.
sqlite> .schema
CREATE TABLE IF NOT EXISTS "dd" (
"datetime" TIMESTAMP,
 "agency_cd" TEXT,
 "site_no" INTEGER,
 "tz_cd" TEXT,
 "cfs" REAL,
 "144166_00060_cd" TEXT,
 "gage_height" REAL,
 "144167_00065_cd" TEXT
);
CREATE INDEX "ix_dd_datetime"ON "dd" ("datetime");
sqlite> SELECT * FROM dd LIMIT 1;
2001-05-07 01:00:00-06:00|USGS|9333500|MDT|71.0|A:[91]||
sqlite>
```

如果我们用时区信息更新索引，我们的数据框就等于原始数据了：

```
>>> (dd2
...   .reset_index()
...   .assign(datetime=lambda df_: df_.datetime
...           .dt.tz_localize('America/Denver', ambiguous=False))
...   .set_index('datetime')
...   .equals(dd)
... )
True
```

### 33.7 JSON

实现后端服务的人经常需要使用JavaScript对象表示法（JSON）来序列化数据。pandas库有一个`.to_dict`方法可以将数据格式化为字典。它还有一个`.to_json`方法，支持将数据导出为多种布局的JSON格式。

让我们先试试`.to_dict`。虽然它不是严格的JSON，但两者都是字典表示形式（JSON被序列化为字符串）：

```
>>> obj = dd.to_dict()
```

没有对应的`pd.read_dict`函数。相反，数据框上有一个名为`.from_dict`的类方法。让我们看看用这种方法进行往返转换的效果：

```
>>> dd2 = pd.DataFrame.from_dict(obj)
>>> dd.equals(dd2)
True
```

> **注意**
> 字典导出不支持重复的索引名。与`.to_json`（当使用`orient='columns'`调用时会引发`ValueError`）不同，它会静默地丢弃数据。

好了，现在来看`.to_json`：

```
>>> dd.to_json('/tmp/dd.json.gz')
>>> dd2 = pd.read_json('/tmp/dd.json')
>>> dd2
                 agency_cd  site_no   ... gage_height  144167_00065_cd
2001-05-07 07:00:00    USGS  9333500   ...         NaN             None
2001-05-07 07:15:00    USGS  9333500   ...         NaN             None
2001-05-07 07:30:00    USGS  9333500   ...         NaN             None
2001-05-07 07:45:00    USGS  9333500   ...         NaN             None
2001-05-07 08:00:00    USGS  9333500   ...         NaN             None
                      ...      ...   ...         ...              ...
2020-09-28 14:30:00    USGS  9333500   ...        6.16                P
2020-09-28 14:45:00    USGS  9333500   ...        6.15                P
2020-09-28 15:00:00    USGS  9333500   ...        6.15                P
2020-09-28 15:15:00    USGS  9333500   ...        6.15                P
2020-09-28 15:30:00    USGS  9333500   ...        6.15                P

[539305 rows x 7 columns]
```

```
>>> dd2.equals(dd)
False
```

它们不相等，因为索引中的日期被导出（并转换）为UTC日期（尽管它们带有*America/Denver*时区信息）。让我们把它们转换回*America/Denver*时区：

```
>>> dd3 = (dd2
...     .reset_index()
...     .rename(columns={'index':'datetime'})
...     .assign(datetime=lambda df_: df_.datetime.dt.tz_localize(tz='UTC')
...             .dt.tz_convert('America/Denver'))
...     .set_index('datetime')
...     )
```

```
>>> dd3
                     agency_cd    ...  gage_height  144167_00065_cd
datetime                                                  ...           
2001-05-07 01:00:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:15:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:30:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:45:00-06:00    USGS  ...          NaN              NaN
2001-05-07 02:00:00-06:00    USGS  ...          NaN              NaN
...                         ...  ...          ...              ...
2020-09-28 08:30:00-06:00    USGS  ...         6.16                P
2020-09-28 08:45:00-06:00    USGS  ...         6.15                P
2020-09-28 09:00:00-06:00    USGS  ...         6.15                P
2020-09-28 09:15:00-06:00    USGS  ...         6.15                P
2020-09-28 09:30:00-06:00    USGS  ...         6.15                P

[539305 rows x 7 columns]
```

让我们检查一下现在它们是否相等：

```
>>> dd3.equals(dd)
False
```

仍然不相等。事实证明这是一个舍入问题（在调试章节中，我们将展示如何找出这个问题）：

```
>>> dd3.round(3).equals(dd)
True
```

> **注意**
> *.to_json*方法将日期导出为epoch整数：

```
>>> dd.head()
                       agency_cd    ...  gage_height  144167_00065_cd
datetime                                                  ...           
2001-05-07 01:00:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:15:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:30:00-06:00    USGS  ...          NaN              NaN
2001-05-07 01:45:00-06:00    USGS  ...          NaN              NaN
2001-05-07 02:00:00-06:00    USGS  ...          NaN              NaN
```



## 33. 导出数据

```
[5 rows x 7 columns]

>>> dd.head().to_json()[:60]
'{"agency_cd":{"9892188000000":"USGS","9892197000000":"USGS",'

Pandas 将纪元整数转换为无时区信息的 UTC 时间（它们具有 UTC 墙上时间，但没有时区信息）。
```

| 方法 | 描述 |
| :--- | :--- |
| df.to_csv(path_or_buf=None, sep=',', na_rep='', float_format=None, columns=None, header=True, index=True, index_label=None, mode='w', encoding='utf8', compression='infer', quoting=csv.QUOTE_MINIMAL, quotechar='"', line_terminator=os.linesep, chunksize=None, date_format=None, doublequote=True, escapechar=None, decimal='.', errors='strict', storage_options=None) | 写入 CSV 文件（如果未指定，则输出到标准输出）。可以使用 '%.3f' 指定 float_format（将 .1234 格式化为 .123）。 |
| pd.read_csv(filepath_or_buffer, sep=',', header='infer', names=None, index_col=None, usecols=None, squeeze=False, prefix='', mangle_dupe_cols=True, dtype=None, engine=None, converters=None, true_values=None, false_values=None, skipinitialspace=False, skiprows=None, skipfooter=0, nrows=None, na_values=None, keep_default_na=True, na_filter=True, verbose=False, skip_blank_lines=True, parse_dates=False, infer_datetime_format=False, keep_date_col=False, date_parser=None, dayfirst=False, cache_dates=True, iterator=False, chunksize=None, compression='infer', thousands=None, decimal='.', lineterminator=None, quotechar='"', quoting=0, doublequote=True, escapechar=None, comment=None, encoding=None, encoding_errors='strict', dialect=None, error_bad_lines=None, warn_bad_lines=None, on_bad_lines=None, delim_whitespace=False, low_memory=True, memory_map=False, float_precision=None, storage_options=None) | 从 CSV 文件创建数据框。 |

| 函数/方法 | 描述 |
| :--- | :--- |
| `df.to_excel(excel_writer, sheet_name='Sheet1', ...)` | 写入 Excel 格式的文件或 ExcelWriter 实例。 |
| `pd.ExcelWriter(path, engine=None, ...)` | 创建一个用于将数据框写入工作表的类。 |
| `pd.read_excel(io, sheet_name=0, header=0, ...)` | 从 Excel 文件或字典（将工作表名称映射到数据框）创建数据框，如果 sheet_name 是一个列表。 |
| `df.to_feather(path)` | 写入 Feather 格式的文件。 |
| `pd.read_feather(path, columns=None, ...)` | 从 Feather 文件创建数据框。 |
| `sqlite3.connect(database, timeout=None, ...)` | 打开到 SQLite 数据库的连接。使用 database=':memory:' 创建内存数据库。 |
| `sa.create_engine(url, **kwargs)` | 从数据库连接字符串创建 SQLAlchemy 引擎。 |
| `eng.connect()` | 从 SQLAlchemy 引擎获取数据库连接。 |
| `df.to_sql(name, con, schema=None, ...)` | 使用名称从数据框创建一个 SQL 表。将结果存储在连接 con 指定的数据库中。对于 if_exists，可以指定 'replace' 或 'append'。 |
| `pd.read_sql(sql, con, index_col=None, ...)` | 从 SQL 查询创建数据框。 |

| 方法 | 描述 |
| :--- | :--- |
| `df.to_dict(orient='dict', into=dict)` | 将数据框序列化为字典。方向可以是 'dict'（列到索引到值的字典）、'list'（列到值列表）、'series'（列到序列）、'split'（包含索引、列和数据键的字典）、'records'（字典列表（列到值））、'index'（索引到列到值的字典）。 |
| `pd.Dataframe.from_dict(data, orient='columns', dtype=None, columns=None)` | 从字典创建数据框。方向可以是 'columns'（类似 .to_dict 中的 'dict'）或 'index'。 |
| `df.to_json(path_or_buf=None, orient=None, date_format='epoch', double_precision=10, force_ascii=True, date_unit='ms', default_handler=None, lines=False, compression='infer', index=True, indent=None, storage_options=None)` | 将数据框序列化为 JSON。方向可以是 'columns'（列到索引到值的字典）、'list'（列到值列表）、'series'（列到序列）、'split'（包含索引、列和数据键的字典）、'records'（字典列表（列到值））、'index'（索引到列到值的字典）、'data'（值列表）、'values'（值数组）、'table'（模式和数据的字典）。可以使用 'iso'（ISO8601）更改日期格式。 |
| `pd.read_json(path_or_buf=None, orient=None, typ='frame', dtype=None, convert_axes=None, convert_dates=True, keep_default_dates=True, numpy=False, precise_float=False, date_unit=None, encoding='utf-8', encoding_errors='strict', lines=False, chunksize=None, compression='infer', nrows=None, storage_options=None)` | 从 JSON 创建数据框。 |
| `df.round(decimals=0)` | 创建一个将小数四舍五入到给定位置的数据框。 |
| `df.equals(other)` | 比较两个数据框是否具有相同的形状和值。列应具有相同的类型。 |

表 33.1：章节方法

### 33.8 总结

使用 pandas 导出数据有多种格式。正如我在本书中不断强调的，导出数据后，您需要仔细检查数据，以确认其中包含的内容。某些格式，如 CSV，会丢失大部分类型信息。其他格式会尝试保留类型信息，但可能会在时区或舍入问题上遇到困难。

### 33.9 练习

使用您选择的数据集：

1. 将数据框中的数据导出到 CSV 文件。
2. 将数据框中的数据导出到 SQLite 数据库。
3. 将数据框中的数据导出到 Feather 文件。
4. 将数据框中的数据导出到 JSON。

# 第 34 章

## 数据框样式

在本章中，我将演示如何在 Jupyter 中为数据框设置样式。

### 34.1 加载数据

本节我们将使用 Dirty Devil 数据集。

```python
>>> import pandas as pd

>>> url = 'https://github.com/mattharrison/datasets/raw/master'\
...     '/data/dirtydevil.txt'
>>> df = pd.read_csv(url, skiprows=lambda num: num <34 or num == 35,
...                  sep='\t')
>>> def tweak_river(df_):
...     return (df_
...     .assign(datetime=pd.to_datetime(df_.datetime))
...     .rename(columns={'144166_00060': 'cfs',
...                       '144167_00065': 'gage_height'})
...     .set_index('datetime')
... )

>>> dd = tweak_river(df)
>>> dd
```

```
                agency_cd  site_no  ... gage_height 144167_00065_cd
datetime                               ...
2001-05-07 01:00:00      USGS  9333500  ...         NaN             NaN
2001-05-07 01:15:00      USGS  9333500  ...         NaN             NaN
2001-05-07 01:30:00      USGS  9333500  ...         NaN             NaN
2001-05-07 01:45:00      USGS  9333500  ...         NaN             NaN
2001-05-07 02:00:00      USGS  9333500  ...         NaN             NaN
...                     ...      ...  ...         ...             ...
2020-09-28 08:30:00      USGS  9333500  ...        6.16                P
2020-09-28 08:45:00      USGS  9333500  ...        6.15                P
2020-09-28 09:00:00      USGS  9333500  ...        6.15                P
2020-09-28 09:15:00      USGS  9333500  ...        6.15                P
2020-09-28 09:30:00      USGS  9333500  ...        6.15                P

[539305 rows x 7 columns]
```

现在我们有了基本数据，我将进行一些聚合和列创建。看看你能否理解以下代码在做什么。我会在展示后立即解释，但在阅读完本书后，你应该开始练习阅读代码，并确保你能理解它的作用。

```python
>>> import sparklines
>>> agg_flow = (dd
    #.resample('M')  # resample .agg 不支持命名聚合
    .groupby(pd.Grouper(freq='M'))
    .agg(cfs=('cfs', 'median'),
         total_flow=('cfs', lambda ser:(ser*15*60).sum()),
         gage_height=('gage_height', 'median'),
         flow_trend=('cfs', lambda ser: sparklines.sparklines(
             ser
             .fillna(0)
             .resample('2D')
             .median()
             .fillna(0))
             [0])
    )
    .assign(quarterly_flow=lambda df_: df_
            .total_flow
            .resample('Q')
            .transform('sum'),
            percent_quarterly_flow=lambda df2_: df2_
            .total_flow / df2_.quarterly_flow,
            off_goal=lambda df3_: df3_.percent_quarterly_flow-.33,
            cost=lambda df4_: df4_.total_flow * .0002)
)
>>> agg_flow
```

```
          datetime     cfs    total_flow  ...   off_goal         cost
2001-05-31     47.00  105383700.0  ...   0.525199  21076.7400
2001-06-30     23.00  178434000.0  ...  -0.185199   3568.6800
2001-07-31     17.00   77814000.0  ...  -0.298037   1556.2800
2001-08-31     52.50  192848220.0  ...   0.462151  38569.6440
2001-09-30     26.00   42819300.0  ...  -0.154114   8563.8600
...
2020-05-31     21.25   60721029.0  ...  -0.098571  12144.2058
2020-06-30     10.20   24475410.0  ...  -0.236716   4895.0820
2020-07-31     10.80   67073337.0  ...   0.428016  13414.6674
2020-08-31      0.32   11042316.0  ...  -0.205207   2208.4632
2020-09-30      5.79   10369692.0  ...  -0.212809   2073.9384

[233 rows x 8 columns]
```

这里可能有个难点... sparklines 库。我们先跳过它，描述链条的其余部分。

按索引中的月份分组（注意我正在使用命名聚合，并且如注释所述，.resample 方法的结果不支持命名聚合）。对于每个组，计算 cfs 列的中位数，计算 cfs 列的 total_flow（它是 15 分钟的值，所以我们将其乘以 15 得到分钟，再乘以 60 得到秒），并创建一个使用 sparklines 的 flow_trend 列。

分组之后，我们将创建更多列。quarterly_flow 将我们的月度数据重新采样到季度级别并求和。percent_quarterly_flow 将 total_flow 除以 quarterly_flow。off_goal 列假设每个月应贡献季度总额的 33%。



水流并衡量我们离目标有多远。*cost* 列基于每立方英尺水耗两分钱的假设来计算费用。

### 34.2 迷你图

迷你图<sup>21</sup>是由爱德华·塔夫特创造的一种小型图表，它没有轴或坐标系。其目的是展示一个大致的趋势。Python 中的 sparklines 库<sup>22</sup>就是该想法的一种 Unicode 条形图实现。
如果你有一系列数字，你可以创建一个表示它们的 Unicode 字符串：

```
>>> import sparklines
>>> sparklines.sparklines(range(10))
['_▁▂▃▄▅▆▇█']
```

那么，让我们重新审视这段代码：

```
...        flow_trend=('cfs', lambda ser: sparklines.sparklines(
...                   ser
...                   .resample('2D')
...                   .median()
...                   .fillna(0))
...                   [0])
```
我们使用 *cfs* 列，将其重采样为每两天一次（请记住，这个序列 `ser` 是单月内每15分钟的数据），计算河流流量的中位数，并用零填充缺失值。这会给我们一个包含两天中位值的时间序列。我们将这些数据传入 sparklines 库以生成一个 Unicode 条形图。sparklines 库返回一个包含该字符串的列表，因此我们将其从列表中提取出来。
生成的列如下所示：

```
>>> agg_flow.flow_flow
datetime
2001-05-31    ▁▃▄▅▆▇███▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁
2001-06-30    ▃▅▇██▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2001-07-31    ▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2001-08-31    ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2001-09-30    ▅▅▅▆▇██▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
...
2020-05-31    ▁▁▂▄▅▆▇▇█▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2020-06-30    ▂▄▅▆▇▇█▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2020-07-31    ▄▅▆▇▇█▇▆▅▄▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2020-08-31    ▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
2020-09-30    ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
Freq: M, Name: flow_trend, Length: 233, dtype: object
```

### 34.3 .style 属性

到目前为止，我们大多数链式操作的结果都是一个序列（Series）或数据框（DataFrame）。数据框的 `.style` 属性允许你进行链式调用，但你只能链接更多的样式方法，而不能更新数据框本身。如果你想设置输出样式，应该在链式操作的最后一步（或几步）进行。

<sup>21</sup> 这种嵌入迷你图的创意用法灵感来源于这条推文 https://twitter.com/pmbaumgartner/status/1084645...

<sup>22</sup> https://github.com/deeplook/sparklines

### 34.4 格式化

样式设置中你可以做的一件事是控制格式。让我们让 *cost* 列显示美元符号，更改 *datetime* 列的格式，将 *percent_quarterly_flow* 转换为百分比，并为 *off_goal* 列添加正负号。这是通过 `.format` 方法完成的。

### 34.5 嵌入条形图

接下来我们要做的是在单元格背景中嵌入一个条形图。我们为此使用 `.bar` 方法。

```
(agg_flow
 .reset_index()
 .style
 # 在此之后，我们操作的不再是数据框，而是一个“样式器”对象
 .format({'cost': '${:,.2f}', 'datetime': '{:%Y/%m}/01',
          'percent_quetary_flow': '{:.1%}',
          'off_goal': '{:+.1%}',
          **{col: '{:.1f}' for col in ['cfs', 'total_flow', 'quarterly_flow']},
          na_rep='Missing'})
 .bar(subset='cfs', color='#c07fef', vmax=agg_flow.cfs.quantile(.95))
 .bar(subset='off_goal', color=['red', 'green'], align='mid')
 .highlight_null(null_color='#fef70c')  # 真希望这是 highlight_na
 .highlight_max(axis=0, color='green')
)
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_341_0.png)

图 34.2：为 *cfs* 和 *off_goal* 列添加条形图。突出显示缺失值和最大值。

*cfs* 列的条形图被裁剪（通过 `vmax`），限制在95%分位数，否则由于异常值的存在它们无法显示。*off_goal* 列的条形图指定了两种颜色来区分正值和负值。

### 34.6 高亮显示

有几种样式方法可以突出显示值。你可以突出显示缺失值、最小值、最大值、一个范围或一个分位数范围。我们的示例突出显示了缺失值和最大值。

### 34.7 热图与渐变

你可以根据单元格的值为其设置背景色。我们在交叉表部分已经演示过这一点。这里我们将使用红色颜色图（color map）为 *cost* 列着色。我们将设置 `vmax` 以表示任何超过 $25,000 的值都超出了预算。

根据数据的不同，你可能希望选择不同的颜色图。对于相关性分析，你想使用发散（diverging）颜色图。对于正数数据，你可以考虑使用递增（increasing）或连续（continuous）颜色图。

### 34.8 标题

`.set_caption` 方法允许你为表格指定标题文本。它将显示在数据框之前。

```
(agg_flow
 .reset_index()
 .style
 # 在此之后，我们操作的不再是数据框，而是一个“样式器”对象
 .format({'cost': '${:,.2f}', 'datetime': '{:%Y/%m}/01',
          'percent_quetary_flow': '{:.1%}',
          'off_goal': '{:+.1%}',
          **{col: '{:.1f}' for col in ['cfs', 'total_flow', 'quarterly_flow']},
          na_rep='Missing'})
 .bar(subset='cfs', color='#c07fef', vmax=agg_flow.cfs.quantile(.95))
 .bar(subset='off_goal', color=['red', 'green'], align='mid')
 .highlight_null(null_color='#fef70c')  # 真希望这是 highlight_na
 .highlight_max(axis=0, color='green')
 .background_gradient(axis=0, cmap='Reds', subset='cost', vmin=1_000, vmax=25_000)
 .set_caption('Dirty Devil Summary')
 )
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_343_0.png)

### 34.9 CSS 属性

`.set_properties` 方法允许你为每个单元格设置 CSS 属性。
`.applymap` 方法也可以让你设置 CSS 属性。你传入一个函数，该函数接受单元格的值，并返回一个包含该单元格 CSS 属性的字符串。
设置 CSS 样式的另一种方式是使用 `.set_table_styles` 方法。此方法允许你为选择器（selector）指定 CSS 属性。

### 34.10 粘性与隐藏

如果你发现向下滚动数据框时丢失列标题，或向侧面滚动时丢失索引很烦人，那么你很幸运。`.set_sticky` 方法将使标题在滚动时保持固定。但请注意，你应该在链式操作的最后调用此方法，因为如果在它之后设置某些 CSS 样式，你可能会失去粘性效果。

### 34.11 隐藏索引

最后，你可以隐藏索引。在图片中你可以看到我们已经使索引消失了。

| 方法 | 描述 |
|---|---|
| | |

## 34.11. 隐藏索引

`.format(formatter=None, subset=None, na_rep=None, precision=None, decimal='.', thousands=None, escape=None)` 返回一个 Styler。formatter 可以是一个字符串，一个接受值并返回其字符串表示的可调用对象（callable），或者一个将列名映射到 Python 格式规范字符串或可调用对象的字典。subset 是要应用格式化的列或列的列表（如果未使用字典格式）。使用 na_rep 指定缺失数字的替代表示。使用 precision 指定浮点数的小数位数。使用 decimal 更改小数分隔符。使用 thousands 指定千位分隔符的字符。escape 参数可以指定 'html' 或 'latex' 以提供正确转义的单元格内容。

`.bar(subset=None, axis=0, color='#d65f5f', width=100, align='left', vmin=None, vmax=None)` 返回一个 Styler。在单元格背景中绘制条形图。subset 是要应用的列或列的列表。如果为 color 指定一个二元组，则第一个颜色用于负值。width 是单元格宽度的百分比。align 默认为 'left'，你可以指定 'zero' 表示从单元格中心开始，或 'mid' 表示如果所有值均为负数，则从中心到右侧对齐，否则为 (max-min)/2。使用 vmin 和 vmax 裁剪值。

`.highlight_max(null_color='red', subset=None, axis=0, props=None)` 返回一个突出显示最大值的 Styler。你可以使用 props 指定 CSS 属性。`.highlight_null(null_color='red', subset=None, props=None)` 返回一个突出显示缺失值的 Styler。你可以使用 props 指定 CSS 属性。`.background_gradient(cmap='PuBu', low=0, high=0, axis=0, subset=None, text_color_threshold=0.408, vmin=None, vmax=None, gmap=None)` 返回一个基于值突出显示背景颜色的 Styler。使用 cmap 指定 Matplotlib 颜色图。

`.set_caption(caption)` 返回一个 Styler。创建 HTML 标题。如果使用 LaTeX，可以指定一个包含完整标题和简短标题的元组。

`.set_properties(subset=None, **kwargs)` 返回一个 Styler。设置每个单元格的 CSS 属性。你可以通过关键字参数指定，但很可能需要使用字典解包，因为许多 CSS 属性包含连字符（例如：**{'background-color': 'red'}）。

`.applymap(func, subset=None, **kwargs)` 返回一个 Styler。设置每个单元格的 CSS 属性。func 接受单元格的当前值，并返回一个包含 CSS 属性的字符串。你可以通过 kwargs 向 func 传递额外参数。

`.set_table_styles(table_styles, axis=0, overwrite=True)` 返回一个 Styler。为表格、列、行或 HTML 选择器设置 CSS 属性。table_styles 可以是一个字典列表（将 'selector' 映射到 CSS 选择器，将 'props' 映射到 CSS 属性），或者是一个字典（将列名（或如果 axis=1 则是索引名）映射到行 CSS 选择器（选择器和属性的列表））。



## 34. 数据框样式设置

| 方法 | 描述 |
|---|---|
| `.set_sticky(axis=0, pixel_size=None, levels=None)` | 返回一个 Styler 对象。如果 axis=1，则将列设置为固定。如果 axis=0，则将索引设置为固定。请确保将此方法作为最后的样式操作之一调用，否则可能无法生效。 |
| `.hide_index(subset=None)` | 返回一个 Styler 对象。隐藏索引或子集中指定的索引值。 |

表 34.1：样式设置方法

### 34.12 总结

在本章中，我们演示了 pandas 的许多样式功能。还有一些功能我们没有演示。你可以自由探索这些功能，看看它们是否有用。我们还演示了如何创建 Unicode 火花图。

### 34.13 练习

使用你选择的数据集：

- 1. 将前两列的背景色设置为蓝色。
- 2. 通过指定精度和千位分隔符来格式化数值。
- 3. 在列中包含柱状图。
- 4. 为列设置背景渐变。
- 5. 设置固定列标题。

### 34.13 练习

```
(agg_flow
.reset_index()
.style
# 在此之后，我们处理的不再是数据框，而是一个 "styler" 对象
.format({'cost': '${:,.2f}', 'datetime': '{:%Y/%m}/01',
         'percent_quarterly_flow': '{:.1%}',
         'off_goal': '{:+.1%}',
         **{col: '{:.1f}' for col in ['cfs', 'total_flow', 'quarterly_flow']}},
        na_rep='Missing')
.bar(subset='cfs', color='#c07fef', vmax=agg_flow.cfs.quantile(.95))
.bar(subset='off_goal', color=['red', 'green'], align='mid')
.highlight_null(null_color='#fef70c')  # 希望这是 highlight_na
.highlight_max(axis=0, color='green')
.background_gradient(axis=0, cmap='Reds', subset='cost', vmin=1_000, vmax=25_000)
.set_caption('Dirty Devil Summary')
.set_properties(**{'background-color': '#999'}, subset='datetime')
.applymap(lambda val: f'color: "grey"; opacity: 80%; background-color:{"#4589ae" if val > 0 else "#c07fef"}' ,
          subset='cfs')
.set_table_styles([{'selector': 'td:hover', 'props': 'background-color: pink; font-size:14pt;'}])
)
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_346_0.png)

图 34.4：使用 `.set_properties` 为 `datetime` 列设置 CSS 属性。注意 `datetime` 列是灰色的。使用 `.applymap` 为 `cfs` 列设置 CSS 属性。注意 `cfs` 的字体和背景已更改。使用 `.set_table_styles` 为悬停状态设置 CSS 属性。注意，当你将鼠标悬停在单元格上时，样式会被设置。

## 34. 数据框样式设置

```
(agg_flow
 .reset_index()
 .style
 # 在此之后，我们处理的不再是数据框，而是一个 "styler" 对象
 .format({'cost': '${:,.2f}', 'datetime': '{:%Y/%m}/01',
          'percent_quarterly_flow': '{:.1%}',
          'off_goal': '{:+.1%}',
          **{col: '{:.1f}' for col in ['cfs', 'total_flow', 'quarterly_flow']}},
          na_rep='Missing')
 .bar(subset='cfs', color='#c07fef', vmax=agg_flow.cfs.quantile(.95))
 .bar(subset='off_goal', color=['red', 'green'], align='mid')
 .highlight_null(null_color='#fef70c') # 希望这是 highlight_na
 .highlight_max(axis=0, color='green')
 .background_gradient(axis=0, cmap='Reds', subset='cost', vmin=1_000, vmax=25_000)
 .set_caption('Dirty Devil Summary')
 .set_properties(**{'background-color': '#999'}, subset='datetime')
 .applymap(lambda val: f'color: "grey"; opacity: 80%; background-color:{"#4589ae" if val > 0 else "#c07fef"}',
           subset='cfs')
 # .set_table_styles 如果放在后面会破坏固定标题
 .set_table_styles([{'selector': 'td:hover', 'props': 'background-color: pink; font-size:14pt;'}])
 .set_sticky(axis='columns')
)
```

|  | datetime | cfs | total_flow | gage_height | flow_trend | quarterly_flow | percent_quarterly_flow | off_goal | cost |
|---|---|---|---|---|---|---|---|---|---|
| 37 | 2004/06/01 | 20.0 | 19911600.0 | Missing | ▂▃▅▇▃▁▁▁▃▅▃▃▅▇▃▁▁▁ | 81373500.0 | 24.5% | -8.5% | $3,982.32 |
| 38 | 2004/07/01 | 67.5 | 76338000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 22224600.0 | 34.3% | +1.3% | $1,526.76 |
| 39 | 2004/08/01 | 141.0 | 145908000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 22224600.0 | 65.7% | +34.7% | $2,918.16 |
| 40 | 2004/09/01 | Missing | 0.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 22224600.0 | 0.0% | -33.0% | $0.00 |
| 41 | 2004/10/01 | 239.0 | 517851000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 79268400.0 | 65.3% | +33.3% | $10,357.02 |
| 42 | 2004/11/01 | 104.0 | 274833000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 79268400.0 | 34.7% | +1.7% | $5,496.66 |
| 43 | 2004/12/01 | Missing | 0.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 79268400.0 | 0.0% | -33.0% | $0.00 |
| 44 | 2005/01/01 | 146.0 | 1406502000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 311058900.0 | 45.2% | -12.2% | $28,130.04 |
| 45 | 2005/02/01 | 150.0 | 783765000.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 311058900.0 | 25.2% | -7.8% | $15,675.30 |
| 46 | 2005/03/01 | 116.0 | 92032200.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 311058900.0 | 29.6% | -3.4% | $18,406.44 |
| 47 | 2005/04/01 | 121.0 | 356106600.0 | Missing | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 1485798300.0 | 24.0% | -9.0% | $71,221.32 |

图 34.5：使用 .set_sticky 确保列保持可见。你可以看到我们正在查看索引值 37，但列标题仍然可见。

```
(agg_flow
.reset_index()
.style
# 在此之后，我们处理的不再是数据框，而是一个 "styler" 对象
.format({'cost': '${:,.2f}', 'datetime': '{:%Y/%m}/Q1',
        'percent_quarterly_flow': '{:.1%}',
        'off_goal': '{:+.1%}',
        **{col: '{:.1f}' for col in ['cfs', 'total_flow', 'quarterly_flow']}
        },
        na_rep='Missing')
.bar(subset='cfs', color='#c87fef', vmax=agg_flow.cfs.quantile(.95))
.bar(subset='off_goal', color=['red', 'green'], align='mid')
.highlight_null(null_color='#fef70c')  # 希望这是 highlight_na
.highlight_max(axis=0, color='green')
.background_gradient(axis=0, cmap='Reds', subset='cost', vmin=1_000, vmax=25_000)
.set_caption('Dirty Devil Summary')
.set_properties(**{'background-color': '#f99'}, subset='datetime')
.applymap(lambda val: f"color: 'grey'; opacity: 80%; background-color:{'#4589ae' if val > 0 else '#c87fef'}" ,
          subset='cfs')
# .set_table_styles 如果放在后面会破坏固定标题
.set_table_styles([{'selector': 'td:hover', 'props': 'background-color: pink; font-size:14pt;'}])
.set_sticky(axis='columns')
.hide_index()
)
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_348_0.png)

图 34.6：使用 .hide_index 隐藏索引。

## 34. 数据框样式设置

![](img/45632ceba5f37f31e6cc5c395788bbc9_349_0.png)

图 34.7：精选的 Matplotlib 颜色映射表。连续色（viridis 到 cividis）。递增色（Purples 到 Greys）。发散色（RdBu 到 Spectral）。循环色（twilight 到 hsv）。分类色（Set1 和 tab10）。

## 第 35 章

## 调试 Pandas

在本章中，我们将探讨各种调试 Pandas 的技巧。

### 35.1 检查数据框是否相等

我们将探讨的第一个技巧是检查两个数据框是否相等。这在序列化和反序列化数据后尤其有用，不幸的是，这比应有的要困难一些。我们可以使用 .equals 方法来检查两个数据框是否相等，但如果它们不相等，诊断问题就很困难。

让我们用我们的 Dirty Devil 数据来逐步分析一个例子：

```
>>> import pandas as pd
>>> url = 'https://github.com/mattharrison/datasets/raw/master'\
...     '/data/dirtydevil.txt'
>>> df = pd.read_csv(url, skiprows=lambda num: num < 34 or num == 35,
...                  sep='\t')
>>> def to_denver_time(df_, time_col, tz_col):
...     return (df_
...         .assign(**{tz_col: df_[tz_col].replace('MDT', 'MST7MDT')})
...         .groupby(tz_col)
...         [time_col]
...         .transform(lambda s: pd.to_datetime(s)
...             .dt.tz_localize(s.name, ambiguous=True)
...             .dt.tz_convert('America/Denver'))
...     )
>>> def tweak_river(df_):
...     return (df_
...         .assign(datetime=to_denver_time(df_, 'datetime', 'tz_cd'))
...         .rename(columns={'144166_00060': 'cfs',
...                         '144167_00065': 'gage_height'})
...     )
>>> dd = tweak_river(df)
>>> dd
    agency_cd site_no ... gage_height 144167_00065_cd
0       USGS 9333500 ...         NaN             NaN
1       USGS 9333500 ...         NaN             NaN
2       USGS 9333500 ...         NaN             NaN
3       USGS 9333500 ...         NaN             NaN
4       USGS 9333500 ...         NaN             NaN
...       ...     ... ...         ...             ...
539300  USGS 9333500 ...        6.16               P
```



## 35. 调试 Pandas

539301     USGS  9333500 ...       6.15            P
539302     USGS  9333500 ...       6.15            P
539303     USGS  9333500 ...       6.15            P
539304     USGS  9333500 ...       6.15            P

[539305 行 x 8 列]

现在让我们通过 JSON 来回转换一下，并评估是否得到了相同的数据：

```
>>> dd2 = pd.read_json(dd.to_json())
>>> dd.equals(dd2)
False
```

不，数据不同！我们的任务是找出 dd 和 dd2 为什么不同。
我们可以量化不同值的数量：

```
>>> (dd
...     .ne(dd2)
...     .sum()
... )
agency_cd                  0
site_no                    0
datetime              539305
tz_cd                      0
cfs                    48048
144166_00060_cd        46181
gage_height           125656
144167_00065_cd       105928
dtype: int64
```

我们还可以查看不同值的百分比：

```
>>> (dd
...     .ne(dd2)
...     .mean()
...     .mul(100)
... )
agency_cd                  0.000000
site_no                    0.000000
datetime             100.000000
tz_cd                    0.000000
cfs                    8.909244
144166_00060_cd        8.563058
gage_height           23.299617
144167_00065_cd       19.641576
dtype: float64
```

pandas 库在测试命名空间中隐藏了一个函数，它能提供一些帮助，即 `pd.testing.assert_frame_equal`。这个函数本意是给 pandas 的核心开发者在开发和测试库时使用的，但让我们在这里试试：

```
>>> pd.testing.assert_frame_equal(dd, dd2)
Traceback (most recent call last):
  ...
AssertionError: Attributes of DataFrame.iloc[:, 2]
(column name="datetime") are different

Attribute "dtype" are different
[left]:  datetime64[ns, America/Denver]
[right]: datetime64[ns]
```

## 35.1. 检查数据框是否相等

好的，它提示 datetime 列的类型不同。正如我们在 JSON 序列化部分所看到的，当我们序列化时，会丢失时区信息。让我们解决这个问题，然后重试：

```
>>> pd.testing.assert_frame_equal(dd,
...     (dd2
...      .assign(datetime=dd2.datetime
...             .dt.tz_localize('UTC')
...             .dt.tz_convert('America/Denver')))
... )
```

在这种情况下，没有引发断言，它保持安静！然而 `.equals` 仍然失败：

```
>>> dd.equals(dd2
...     .assign(datetime=dd2.datetime
...            .dt.tz_localize('UTC')
...            .dt.tz_convert('America/Denver'))
... )
False
```

让我们试试 `assert_frame_equal` 的 `check_exact` 参数：

```
>>> pd.testing.assert_frame_equal(dd,
...     (dd2
...      .assign(datetime=dd2.datetime
...             .dt.tz_localize('UTC')
...             .dt.tz_convert('America/Denver'))),
...     check_exact=True
... )
Traceback (most recent call last):
  ...
AssertionError: DataFrame.iloc[:, 4] (column name="cfs") are different

DataFrame.iloc[:, 4] (column name="cfs") values are different (0.34619 %)
[index]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, ...]
[left]:  [71.0, 71.0, 71.0, 70.0, 70.0, 69.0, 70.0, 70.0, 70.0, 70.0, ...]
[right]: [71.0, 71.0, 70.0, 70.0, 70.0, 69.0, 70.0, 70.0, 70.0, 70.0, ...]
```

看起来 `cfs` 列中的一些值不同。让我们用 `.ne` 方法检查这些。这个方法会返回一个布尔数组，其中序列中不相等的值为真：

```
>>> dd[dd.cfs.ne(dd2.cfs)]
        agency_cd  site_no  ... gage_height  144167_00065_cd
96246        USGS  9333500  ...         NaN              NaN
96247        USGS  9333500  ...         NaN              NaN
96248        USGS  9333500  ...         NaN              NaN
96249        USGS  9333500  ...         NaN              NaN
96250        USGS  9333500  ...         NaN              NaN
...           ...      ...  ...         ...              ...
538678       USGS  9333500  ...        6.06                P
538728       USGS  9333500  ...        6.06                P
538735       USGS  9333500  ...        6.06                P
538739       USGS  9333500  ...        6.06                P
538753       USGS  9333500  ...        6.06                P

[48048 行 x 8 列]
```

好的，让我们看看两个数据集中行标签 96246 处的 `cfs` 值：

```
>>> dd.loc[96246].cfs, dd2.loc[96246].cfs
(1.7, 1.7000000000000002)
```

看起来我们有舍入问题。让我们解决它们并再次检查：

```
>>> dd.round(2).equals(
...     dd2
...         .assign(datetime=dd2.datetime
...                     .dt.tz_localize('UTC')
...                     .dt.tz_convert('America/Denver'))
...     .round(2)
...     )
True
```

这是我写的一个小函数，用于帮助诊断数据框在哪里不相同：

```
>>> def cmp_dfs(df1, df2, round_amt=3):
...     diff_cols = set(df1.columns) ^ set(df2.columns)
...     if diff_cols:
...         print(f'Different columns {diff_cols}')
...     if df1.shape != df2.shape:
...         print(f'Different shapes {df1.shape} {df2.shape}')
...     bad = False
...     for col in df1.columns:
...         s1 = df1[col]
...         s2 = df2[col]
...         if s1.equals(s2):
...             continue
...         bad = True
...         if s1.dtype != s2.dtype:
...             print(f'{col} types differ {s1.dtype} vs {s2.dtype}')
...         if s1.dtype == float:
...             if s1.round(round_amt).equals(s2.round(round_amt)):
...                 print(f'{col} has rounding differences'
...                       f'{df1[s1.ne(s2)][col].dropna().iloc[0]} '
...                       f'vs {df2[s1.ne(s2)][col].dropna().iloc[0]}')
...             else:
...                 print(f'{col} differs {df1[s1.ne(s2)][col].dropna()}')
...     if not bad:
...         print('Same')
```

```
>>> cmp_dfs(dd, dd2)
datetime types differ datetime64[ns, America/Denver] vs datetime64[ns]
datetime differs 0         2001-05-07 01:00:00-06:00
1         2001-05-07 01:15:00-06:00
2         2001-05-07 01:30:00-06:00
3         2001-05-07 01:45:00-06:00
4         2001-05-07 02:00:00-06:00
                     ...
539300    2020-09-28 08:30:00-06:00
539301    2020-09-28 08:45:00-06:00
539302    2020-09-28 09:00:00-06:00
539303    2020-09-28 09:15:00-06:00
539304    2020-09-28 09:30:00-06:00
Name: datetime, Length: 539305, dtype: datetime64[ns, America/Denver]
cfs has rounding differences 1.7 vs 1.7000000000000002
gage_height has rounding differences 3.28 vs 3.2800000000000002
```

请随意利用这个函数和本节中描述的其他函数来发现你的数据框为什么不相等。

### 35.2 调试链式操作

在本节中，我们将探讨调试数据框或序列上的链式操作。在我的职业生涯中，我曾教过成千上万的人使用 pandas。我也看过客户和学生编写的很多 pandas 代码。几乎普遍都是混乱的代码。我理解。我过去也那样写 pandas 代码。大量使用链式操作和创建函数来调整我的数据，对纠正我的弊病大有帮助。

我一直是在社交媒体上倡导链式操作的积极分子。偶尔，我会听到有人抗议说他们不喜欢链式操作。当被问及原因时，他们通常语无伦次。诸如代码过多、复制数据（是的，有复制，但并不比非链式 pandas 更多）以及难以调试等借口随之而来。我不接受代码过多这个说法。事实上，我认为链式操作产生的代码更少。pandas 是一个内存库，它的工作原理就是复制数据，这个论点是站不住脚的。让我们来解决调试问题。

我将展示一个我创建的 "tweak" 函数，用于分析燃油经济性数据²³。

以下是我的 tweak 函数：

```
>>> import pandas as pd
>>> autos = pd.read_csv('https://github.com/mattharrison/datasets/raw/'
...     'master/data/vehicles.csv.zip')
>>> def to_tz(df_, time_col, tz_offset, tz_name):
...     return (df_
...             .groupby(tz_offset)
...             [time_col]
...             .transform(lambda s: pd.to_datetime(s)
...                        .dt.tz_localize(s.name, ambiguous=True)
...                        .dt.tz_convert(tz_name)))

>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...             [cols]
...             .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...                     displ=autos.displ.fillna(0).astype('float16'),
...                     drive=autos.drive.fillna('Other').astype('category'),
...                     automatic=autos.trany.str.contains('Auto'),
...                     speeds=autos.trany.str.extract(r'(\d)+').fillna('20')
...                         .astype('int8'),
...                     offset=autos.createdOn
...                         .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...                         .replace('EDT', 'EST5EDT'),
...                     str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...                              autos.createdOn.str.slice(-4)),
...                     createdOn=lambda df_: to_tz(df_, 'str_date',
...                                   'offset', 'America/New_York'),
...                     ffs=autos.eng_dscr.str.contains('FFS')
...                    )
...             .astype({'highway08': 'int8', 'city08': 'int16',
...                     'comb08': 'int16', 'fuelCost08': 'int16',
```



## 35. 调试 Pandas

```
>>> tweak_autos(autos)
   city08  comb08  highway08  ...  offset       str_date  ffs
0      19      21        25  ...     EST  Jan 01 00:00:00 2013  True
1       9      11        14  ...     EST  Jan 01 00:00:00 2013  False
2      23      27        33  ...     EST  Jan 01 00:00:00 2013  True
3      10      11        12  ...     EST  Jan 01 00:00:00 2013  NaN
4      17      19        23  ...     EST  Jan 01 00:00:00 2013  True
...    ...      ...        ...  ...     ...           ...   ...
41139  19      22        26  ...     EST  Jan 01 00:00:00 2013  True
41140  20      23        28  ...     EST  Jan 01 00:00:00 2013  True
41141  18      21        24  ...     EST  Jan 01 00:00:00 2013  True
41142  18      21        24  ...     EST  Jan 01 00:00:00 2013  True
41143  16      18        21  ...     EST  Jan 01 00:00:00 2013  True

[41144 rows x 17 columns]
```

假设你遇到了这个 `tweak_autos` 函数，并想理解它的作用。首先，你要明白它是像食谱一样，一步步写出来的：

-   提取出 `cols` 中的列。
-   创建各种新列（`.assign`）。
-   转换列的数据类型（`.astype`）。
-   在根据旧列创建新列后，删除不再需要的额外列（`.drop`）。

反对链式调用的人说，这种方式根本无法调试。我有几种调试链式调用的方法。第一种是使用注释。我会注释掉所有操作，然后逐行执行。这非常方便，可以直观地看到链式调用过程中发生了什么。让我们通过调试来看看这四个步骤。首先提取列：

```
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...             [cols]
...             # .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...             #         displ=autos.displ.fillna(0).astype('float16'),
...             #         drive=autos.drive.fillna('Other').astype('category'),
...             #         automatic=autos.trany.str.contains('Auto'),
...             #         speeds=autos.trany.str.extract(r'(\d)+').fillna('20')
...             #         .astype('int8'),
...             #         offset=autos.createdOn
...             #         .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...             #         .replace('EDT', 'EST5EDT'),
...             #         str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...             #                  autos.createdOn.str.slice(-4)),
...             #         createdOn=lambda df_: to_tz(df_, 'str_date',
...             #      'offset', 'America/New_York'),
...             #      ffs=autos.eng_dscr.str.contains('FFS')
...             # )
...             # .astype({'highway08': 'int8', 'city08': 'int16',
...             #          'comb08': 'int16', 'fuelCost08': 'int16',
...             #          'range': 'int16',  'year': 'int16',
...             #          'make': 'category'})
...             # .drop(columns=['trany', 'eng_dscr'])
...             )
```

```
>>> tweak_autos(autos)
      city08  comb08  ...  range                  createdOn   year
0        19      21  ...      0  Tue Jan 01 00:00:00 EST 2013  1985
1         9      11  ...      0  Tue Jan 01 00:00:00 EST 2013  1985
2        23      27  ...      0  Tue Jan 01 00:00:00 EST 2013  1985
3        10      11  ...      0  Tue Jan 01 00:00:00 EST 2013  1985
4        17      19  ...      0  Tue Jan 01 00:00:00 EST 2013  1993
...     ...     ...  ...    ...                        ...    ...
41139    19      22  ...      0  Tue Jan 01 00:00:00 EST 2013  1993
41140    20      23  ...      0  Tue Jan 01 00:00:00 EST 2013  1993
41141    18      21  ...      0  Tue Jan 01 00:00:00 EST 2013  1993
41142    18      21  ...      0  Tue Jan 01 00:00:00 EST 2013  1993
41143    16      18  ...      0  Tue Jan 01 00:00:00 EST 2013  1993

[41144 rows x 14 columns]
```

现在让我们看看 `.assign` 之后的结果：

```
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...             [cols]
...             .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...                     displ=autos.displ.fillna(0).astype('float16'),
...                     drive=autos.drive.fillna('Other').astype('category'),
...                     automatic=autos.trany.str.contains('Auto'),
...                     speeds=autos.trany.str.extract(r'(\d+)').fillna('20')
...                           .astype('int8'),
...                     offset=autos.createdOn
...                           .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...                           .replace('EDT', 'EST5EDT'),
...                     str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...                              autos.createdOn.str.slice(-4)),
...                     createdOn=lambda df_: to_tz(df_, 'str_date',
...                                'offset', 'America/New_York'),
...                     ffs=autos.eng_dscr.str.contains('FFS')
...                     )
...     # .astype({'highway08': 'int8', 'city08': 'int16',
...     #          'comb08': 'int16', 'fuelCost08': 'int16',
...     #          'range': 'int16',  'year': 'int16',
...     #          'make': 'category'})
...     # .drop(columns=['trany', 'eng_dscr'])
...     )
```

```
>>> tweak_autos(autos)
```

| | city08 | comb08 | highway08 | ... | offset | str_date | ffs |
|---|---|---|---|---|---|---|---|
| 0 | 19 | 21 | 25 | ... | EST | Jan 01 00:00:00 2013 | True |
| 1 | 9 | 11 | 14 | ... | EST | Jan 01 00:00:00 2013 | False |
| 2 | 23 | 27 | 33 | ... | EST | Jan 01 00:00:00 2013 | True |
| 3 | 10 | 11 | 12 | ... | EST | Jan 01 00:00:00 2013 | NaN |
| 4 | 17 | 19 | 23 | ... | EST | Jan 01 00:00:00 2013 | True |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 41139 | 19 | 22 | 26 | ... | EST | Jan 01 00:00:00 2013 | True |
| 41140 | 20 | 23 | 28 | ... | EST | Jan 01 00:00:00 2013 | True |
| 41141 | 18 | 21 | 24 | ... | EST | Jan 01 00:00:00 2013 | True |
| 41142 | 18 | 21 | 24 | ... | EST | Jan 01 00:00:00 2013 | True |
| 41143 | 16 | 18 | 21 | ... | EST | Jan 01 00:00:00 2013 | True |

[41144 rows x 19 columns]

更改列类型通常没有直观的视觉影响，所以我将同时取消注释最后两个步骤：

```
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...     [cols]
...     .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...             displ=autos.displ.fillna(0).astype('float16'),
...             drive=autos.drive.fillna('Other').astype('category'),
...             automatic=autos.trany.str.contains('Auto'),
...             speeds=autos.trany.str.extract(r'(\d)+').fillna('20')
...                    .astype('int8'),
...             offset=autos.createdOn
...                    .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...                    .replace('EDT', 'EST5EDT'),
...             str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...                      autos.createdOn.str.slice(-4)),
...             createdOn=lambda df_: to_tz(df_, 'str_date',
...                         'offset', 'America/New_York'),
...             ffs=autos.eng_dscr.str.contains('FFS')
...     )
...     .astype({'highway08': 'int8', 'city08': 'int16',
...              'comb08': 'int16', 'fuelCost08': 'int16',
...              'range': 'int16',  'year': 'int16',
...              'make': 'category'})
...     .drop(columns=['trany', 'eng_dscr'])
...     )
```

```
>>> tweak_autos(autos)
    city08  comb08  highway08  ...  offset      str_date  ffs
0      19      21       25  ...     EST  Jan 01 00:00:00 2013  True
1       9      11       14  ...     EST  Jan 01 00:00:00 2013  False
2      23      27       33  ...     EST  Jan 01 00:00:00 2013  True
3      10      11       12  ...     EST  Jan 01 00:00:00 2013  NaN
4      17      19       23  ...     EST  Jan 01 00:00:00 2013  True
...    ...     ...       ...  ...     ...                   ...  ...
41139   19      22       26  ...     EST  Jan 01 00:00:00 2013  True
41140   20      23       28  ...     EST  Jan 01 00:00:00 2013  True
41141   18      21       24  ...     EST  Jan 01 00:00:00 2013  True
```



| 41142 | 18 | 21 | 24 | ... | EST | Jan 01 00:00:00 | 2013 | True |
| 41143 | 16 | 18 | 21 | ... | EST | Jan 01 00:00:00 | 2013 | True |

41144 行 x 17 列

注释掉链式操作是一种有效的调试技巧。

### 35.3 调试链式操作 第二部分

我不会就此停止介绍调试技巧。这里再介绍一种技巧，它允许你查看链中任何方法调用后的中间状态。请记住，`.pipe` 方法会将数据框或序列的当前状态传递给一个函数。这个函数可以返回任何东西，但通常返回一个数据框或序列。

想象一个函数，它只返回传入给它的数据框（或序列），但同时将其表示形式打印到屏幕上。这就是下面 `show` 函数的作用。这个函数利用 Jupyter 中的 `display` 函数创建一个可选的 HTML 标头，并将数据显示为 HTML 而不是字符串版本：

```python
>>> from IPython.display import display, HTML
>>> def show(df_, rows=20, cols=30, title=None):
...     if title:
...         display(HTML(f'<h2>{title}</h2>'))
...     with pd.option_context('display.min_rows', rows,
...                            'display.max_columns', cols):
...         display(df_)
...     return df_
```

让我们将 `show` 放入 `tweak_autos` 函数中，就在创建新列之后，但在我们转换类型之前。图片展示了新的输出。

在链式操作中，另一个有用的工具是检查中间数据框的形状，以确保你没有意外地删除了所有行，或者在合并后没有产生组合爆炸的数据量。你可以利用 `.pipe` 和一个打印数据形状的函数：

```python
>>> def shape(df_):
...     print(df_.shape)
...     return df_
```

### 35.4 调试链式操作 第三部分

我们在调试方面势头正劲。让我们继续！

那些为不使用链式操作辩护的人提出的另一个抱怨是，他们真的想要看到每个操作的中间状态。例如，他们可能会这样写 `tweak_autos` 链：

```python
cols = ['city08', 'comb08', 'highway08', 'cylinders', 'displ',
        'drive', 'eng_dscr', 'fuelCost08', 'make', 'model',
        'trany', 'range', 'createdOn', 'year']
autos2 = autos[cols]
cyl_nona = autos.cylinders.fillna(0)
cyl_int8 = cyl_nona.astype('int8')
autos2['cylinders'] = cyl_int8
displ_nona = autos.displ.fillna(0)
displ_float16 = displ_nona.astype('float16')
autos2['displ'] = displ_float16
...
```

## 35. 调试 Pandas

```python
from IPython.display import display, HTML
def show(df_, rows=20, cols=50, title=None):
    if title:
        display(HTML(f'<h2>{title}</h2>'))
    with pd.option_context('display.min_rows', rows, 'display.max_columns', cols):
        display(df_)
    return df_

def tweak_autos(autos):
    cols = ['city08', 'comb08', 'highway08', 'cylinders', 'displ', 'drive', 'eng_dscr',
            'fuelCost08', 'make', 'model', 'trany', 'range', 'createdOn', 'year']
    return (autos
    [cols]
    .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
            displ=autos.displ.fillna(0).astype('float16'),
            drive=autos.drive.fillna('Other').astype('category'),
            automatic=autos.trany.str.startswith('A'),
            speeds=autos.trany.str.extract(r'(\d+)').fill('20').astype('int8'),
            tz=autos.createdOn.str.extract(r'\d\d\d\d ([A-Z]{3})?').replace('EDT', 'EST5EDT'),
            str_date=(autos.createdOn.str.slice(4,19) + ' ' + autos.createdOn.str.slice(-4)),
            createdOn=lambda df_: to_tz(df_, 'str_date', 'tz', 'US/Eastern'),
            ffs=autos.eng_dscr.str.contains('FFS')
           )
    .pipe(show, rows=2, title='New Cols')
    .astype({'highway08': 'int8', 'city08': 'int16', 'comb08': 'int16', 'fuelCost08': 'int16',
            'range': 'int16', 'year': 'int16', 'make': 'category'})
    .drop(columns=['trany', 'eng_dscr'])
    )

tweak_autos(autos)
```

新列

| | city08 | comb08 | highway08 | cylinders | displ | drive | eng_dscr | fuelCost08 | make | model | trany | range | createdOn | year | automatic | speeds | tz | str_date | ffs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 19 | 21 | 25 | 4 | 2.000000 | 后轮驱动 | (FFS) | 2000 | Alfa Romeo | Spider Veloce 2000 | 手动 5速 | 0 | 2013-01-01 00:00:00-05:00 | 1985 | False | 5 | EST | Jan 01 00:00:00 2013 | True |
| 41143 | 16 | 18 | 21 | 4 | 2.199219 | 四轮或全轮驱动 | (FFS,TRBO) | 2900 | Subaru | Legacy AWD Turbo | 自动 4速 | 0 | 2013-01-01 00:00:00-05:00 | 1993 | True | 4 | EST | Jan 01 00:00:00 2013 | True |

41144 行 × 19 列

| | city08 | comb08 | highway08 | cylinders | displ | drive | fuelCost08 | make | model | range | createdOn | year | automatic | speeds | tz | str_date | ffs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 19 | 21 | 25 | 4 | 2.000000 | 后轮驱动 | 2000 | Alfa Romeo | Spider Veloce 2000 | 0 | 2013-01-01 00:00:00-05:00 | 1985 | False | 5 | EST | Jan 01 00:00:00 2013 | True |
| 1 | 9 | 11 | 14 | 12 | 4.898438 | 后轮驱动 | 3850 | Ferrari | Testarossa | 0 | 2013-01-01 00:00:00-05:00 | 1985 | False | 5 | EST | Jan 01 00:00:00 2013 | False |
| 2 | 23 | 27 | 33 | 4 | 2.199219 | 前轮驱动 | 1550 | Dodge | Charger | 0 | 2013-01-01 00:00:00-05:00 | 1985 | False | 5 | EST | Jan 01 00:00:00 2013 | True |
| 3 | 10 | 11 | 12 | 8 | 5.199219 | 后轮驱动 | 3850 | Dodge | B150/B250 Wagon 2WD | 0 | 2013-01-01 00:00:00-05:00 | 1985 | True | 3 | EST | Jan 01 00:00:00 2013 | NaN |

图 35.1：在链中插入 show 函数以调试中间状态。

```python
autos2.drop(columns=['trany', 'eng_dscr'], inplace=True)
```

我忽略了大部分的列更新和类型更改，但我想你已经明白了：大多数用户会取出一列，对其进行操作，最后再将其放回去。反对链式操作的人声称，能够使用这些变量中的任何一个来检查状态是很有用的。（别管这些变量只是呆在全局内存中浪费空间。）

诚然，中间状态在开发期间可能有用，但这种效用在分析过程中会很快消失，并且还会造成混乱。它只是噪音。

如果你确实想要数据框的中间状态，猜猜怎么着？你可以通过利用 `.pipe` 来实现。下面是一个函数 `get_var`，它将创建一个全局变量，其中包含数据框中间值的内容。只需使用 `.pipe` 将此函数插入链中：

```python
>>> def get_var(df, var_name):
...     globals()[var_name] = df
...     return df
```

让我们使用 `get_var` 创建一个变量 `new_cols`，其中包含 `tweak_autos` 在创建新列后的状态：

```python
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...		[cols]
...		.assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...			displ=autos.displ.fillna(0).astype('float16'),
...			drive=autos.drive.fillna('Other').astype('category'),
...			automatic=autos.trany.str.contains('Auto'),
...			speeds=autos.trany.str.extract(r'(\d+)').fillna('20')
...				.astype('int8'),
...			offset=autos.createdOn
...				.str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...				.replace('EDT', 'EST5EDT'),
...			str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...				autos.createdOn.str.slice(-4)),
...			createdOn=lambda df_: to_tz(df_, 'str_date',
...				'offset', 'America/New_York'),
...			ffs=autos.eng_dscr.str.contains('FFS')
...		)
...		.pipe(get_var, 'new_cols')
...		.astype({'highway08': 'int8', 'city08': 'int16',
...			'comb08': 'int16', 'fuelCost08': 'int16',
...			'range': 'int16', 'year': 'int16',
...			'make': 'category'})
...		.drop(columns=['trany', 'eng_dscr'])
...	)
```

```python
>>> res = tweak_autos(autos)
>>> new_cols
	city08	comb08	highway08	...	offset		str_date			ffs
0	19	21	25	...	EST	Jan 01 00:00:00 2013	True
1	9	11	14	...	EST	Jan 01 00:00:00 2013	False
2	23	27	33	...	EST	Jan 01 00:00:00 2013	True
3	10	11	12	...	EST	Jan 01 00:00:00 2013	NaN
4	17	19	23	...	EST	Jan 01 00:00:00 2013	True
...	...	...	...	...	...				...
41139	19	22	26	...	EST	Jan 01 00:00:00 2013	True
41140	20	23	28	...	EST	Jan 01 00:00:00 2013	True
41141	18	21	24	...	EST	Jan 01 00:00:00 2013	True
41142	18	21	24	...	EST	Jan 01 00:00:00 2013	True
41143	16	18	21	...	EST	Jan 01 00:00:00 2013	True

[41144 行 x 19 列]
```

让我们检查存储在 `new_cols` 中的中间状态：

你可以使用 `.pipe` 方法来调试链式操作的中间状态。

### 35.5 调试链式操作 第四部分

在 Jupyter 中调试代码的另一个选择是利用 pdb 调试器。在 Jupyter notebook 中，有两种主要方法可以实现这一点。一种是在遇到异常后立即运行 `%debug` 命令。另一种调用调试器的方法是显式调用 `set_trace` 函数。

让我们看看第一种方法。我将在链中插入一个链接来调用一个引发异常的 `err` 函数。当我们运行它时，它会引发一个异常：

```python
>>> def err(*args):
...	1/0
```



## 35. 调试 Pandas

```python
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...     [cols]
...     .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...             displ=autos.displ.fillna(0).astype('float16'),
...             drive=autos.drive.fillna('Other').astype('category'),
...             automatic=autos.trany.str.contains('Auto'),
...             speeds=autos.trany.str.extract(r'(\d)+').fillna('20')
...                 .astype('int8'),
...             offset=autos.createdOn
...                 .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...                 .replace('EDT', 'EST5EDT'),
...             str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...                     autos.createdOn.str.slice(-4)),
...             createdOn=lambda df_: to_tz(df_, 'str_date',
...                 'offset', 'America/New_York'),
...             ffs=autos.eng_dscr.str.contains('FFS')
...             )
...     .pipe(err)
...     .astype({'highway08': 'int8', 'city08': 'int16',
...             'comb08': 'int16', 'fuelCost08': 'int16',
...             'range': 'int16', 'year': 'int16',
...             'make': 'category'})
...     .drop(columns=['trany', 'eng_dscr'])
...     )

>>> res = tweak_autos(autos)
Traceback (most recent call last):
  ...
ZeroDivisionError: division by zero
```

这只会抛出一个异常。但如果你在 Jupyter 中运行，你可以在抛出异常后进入调试器。在一个新单元格中，运行命令 `%debug`。你现在就进入了调试器。以下是我发现有用的 pdb 命令的简要概述：

- h - (帮助) 显示命令。
- l - (列表) 列出断点周围的代码。
- s - (步入) 步入函数/方法。
- w - (位置) 显示你在堆栈中的位置。
- u - (上移) 在堆栈中上移。
- d - (下移) 在堆栈中下移。
- c - (继续) 继续运行代码。
- q - (退出) 退出运行代码。

另一种进入调试器的机制是调用 `set_trace` 函数。将 `err` 替换为此函数：

```python
In [*]: %debug
> <ipython-input-78-3d2e9488ca38>(35)err()
     33     return df_
     34 def err(*args):
---> 35     1/0
     36
     37
ipdb> args
args = (
  city08  comb08  highway08  cylinders  displ \
0      19      21         25          4  2.000000
1       9      11         14         12  4.898438
2      23      27         33          4  2.199219
3      10      11         12          8  5.199219
4      17      19         23          4  2.199219
..     ..      ..        ...        ...       ...
41139   19      22         26          4  2.199219
41140   20      23         28          4  2.199219
41141   18      21         24          4  2.199219
41142   18      21         24          4  2.199219
41143   16      18         21          4  2.199219

                        drive eng_dscr  fuelCost08            make \
0           Rear-Wheel Drive     (FFS)        2000      Alfa Romeo
1           Rear-Wheel Drive  (GUZZLER)        3850        Ferrari
2          Front-Wheel Drive     (FFS)        1550          Dodge
3          Rear-Wheel Drive        NaN        3850          Dodge
4  4-Wheel or All-Wheel Drive  (FFS,TRBO)        2700         Subaru
..                        ...       ...         ...            ...
41139     Front-Wheel Drive     (FFS)        1900         Subaru
41140     Front-Wheel Drive     (FFS)        1850         Subaru
```

![](img/45632ceba5f37f31e6cc5c395788bbc9_362_0.png)

```python
>>> from IPython.core.debugger import set_trace
>>> def err(*args):
...     set_trace()
```

> **注意**
> 当调试器在 Jupyter 中运行时，其他单元格无法运行。请确保在执行其他单元格之前，输入 `c` 或 `q` 来结束你的调试会话。

### 35.6 调试 Apply（及相关方法）

当你调用 `.apply`、`.assign`、`.groupby(...).apply`、`.groupby(...).agg`、`.groupby(...).transform`、`.pipe` 等方法时，要跟踪 Pandas 传递的内容可能会令人困惑。传入的是什么？是 Series、DataFrame 还是 Group？一个答案是查看文档，文档通常很好（尽管有一些空白）。此外，能够访问被传递的对象也很有用，这样你就可以在 Jupyter 中操作它，并弄清楚你希望你的 `.apply`（或 `.groupby(...).apply` 或 `.groupby(...).agg` ...）做什么。

我们可以采取一种类似于使用 `.pipe` 进行调试的方法，并创建一个函数来帮助我们。`debug_var` 函数接受一个项（这是我们想要检查的）。这个函数会将该项存储在 `debug_item` 变量中（我们可以根据需要覆盖它）以供将来检查。然后函数抛出一个 `DebugException` 以阻止进一步处理。我们将把这个函数传递给 `.apply`。

以下是该函数：

```python
>>> class DebugException(Exception):
...     pass
>>> def debug_var(thing, *, name='debug_item', raise_ex=True):
...     globals()[name] = thing
...     if raise_ex:
...         raise DebugException
...     return thing
```

让我们使用这个函数来探索 `.apply` 是如何工作的。什么被传递给了 `.apply` 方法？接入这个函数并找出答案。让我们在燃油经济性数据上使用它：

```python
>>> def tweak_autos(autos):
...     cols = ['city08', 'comb08', 'highway08', 'cylinders',
...             'displ', 'drive', 'eng_dscr', 'fuelCost08',
...             'make', 'model', 'trany', 'range', 'createdOn',
...             'year']
...     return (autos
...             [cols]
...             .assign(cylinders=autos.cylinders.fillna(0).astype('int8'),
...                     displ=autos.displ.fillna(0).astype('float16'),
...                     drive=autos.drive.fillna('Other').astype('category'),
...                     automatic=autos.trany.str.contains('Auto'),
...                     speeds=autos.trany.str.extract(r'(\d+)').fillna('20')
...                         .astype('int8'),
...                     offset=autos.createdOn
...                         .str.extract(r'\d\d:\d\d ([A-Z]{3}?)')
...                         .replace('EDT', 'EST5EDT'),
...                     str_date=(autos.createdOn.str.slice(4,19) + ' ' +
...                         autos.createdOn.str.slice(-4)),
...                     createdOn=lambda df_: to_tz(df_, 'str_date',
...                         'offset', 'America/New_York'),
...                     ffs=autos.eng_dscr.str.contains('FFS')
...                     )
...             .astype({'highway08': 'int8', 'city08': 'int16',
...                     'comb08': 'int16', 'fuelCost08': 'int16',
...                     'range': 'int16', 'year': 'int16',
...                     'make': 'category'})
...             .drop(columns=['trany', 'eng_dscr'])
...     )

>>> autos2 = tweak_autos(autos)
>>> autos2.apply(debug_var, name='this')
Traceback (most recent call last):
  ...
DebugException
```

```python
>>> this
0         19
1          9
2         23
3         10
4         17
..
41139     19
41140     20
41141     18
41142     18
41143     16
Name: city08, Length: 41144, dtype: int16
```

看起来这是一个单独的列。`.apply` 方法将对每一个单独的列调用我们的函数。

我已经从上面的异常中移除了整个堆栈跟踪，但我试图说服我的学生，他们应该尝试理解堆栈跟踪。在前面的部分，我们讨论了调试器以及如何步进堆栈以探索发生了什么。

让我们重新运行这个，但加上 `axis=1` 参数，看看什么被传递给了我们的函数：

```python
>>> autos2.apply(debug_var, axis=1)
Traceback (most recent call last):
  ...
DebugException

>>> debug_item
city08                                   19
comb08                                   21
highway08                                25
cylinders                                4
displ                                   2.0
drive                       Rear-Wheel Drive
fuelCost08                             2000
make                            Alfa Romeo
model                 Spider Veloce 2000
range                                    0
createdOn     2013-01-01 00:00:00-05:00
year                                   1985
automatic                             False
speeds                                   5
tz                                      EST
str_date          Jan 01 00:00:00 2013
ffs                                    True
Name: 0, dtype: object
```

看起来它传入的是一个表示为 Series 的行。让我们用 `.assign` 试试：

```python
>>> (autos2
...  .assign(new_col=debug_var)
... )
Traceback (most recent call last):
  ...
DebugException

>>> debug_item
       city08  comb08  highway08  ...    tz            str_date    ffs
0          19      21        25  ...  EST  Jan 01 00:00:00 2013   True
1           9      11        14  ...  EST  Jan 01 00:00:00 2013  False
2          23      27        33  ...  EST  Jan 01 00:00:00 2013   True
3          10      11        12  ...  EST  Jan 01 00:00:00 2013    NaN
4          17      19        23  ...  EST  Jan 01 00:00:00 2013   True
...        ...     ...        ...  ...   ...                  ...    ...
41139      19      22        26  ...  EST  Jan 01 00:00:00 2013   True
41140      20      23        28  ...  EST  Jan 01 00:00:00 2013   True
41141      18      21        24  ...  EST  Jan 01 00:00:00 2013   True
41142      18      21        24  ...  EST  Jan 01 00:00:00 2013   True
41143      16      18        21  ...  EST  Jan 01 00:00:00 2013   True

[41144 rows x 17 columns]
```

## 35. 调试Pandas

看起来 `debug_item` 是整个数据框。
让我们在调用 `.groupby(...).agg` 并使用字典时尝试一下：

```
>>> (autos2.groupby('make').agg({'city08': debug_var}))
Traceback (most recent call last):
  ...
DebugException
```

```
>>> debug_item
Series([], Name: city08, dtype: int16)
```

看起来 `debug_item` 是 `city08` 列。
你明白了吧。掌握了这个中间变量，你应该能在分析中取得进展。

> **注意**
除了创建变量，你还可以将此技术与 `%debug` 单元格魔法结合使用。这会在异常发生的位置将你带入调试器。

### 35.7 内存使用

因为 pandas 要求你将数据加载到内存中，所以你需要关注数据的大小。由于 pandas 通常不修改数据，你需要一些额外开销才能操作数据。我通常建议客户准备比所分析数据大小多3到10倍的内存。
探索数据的一种方式是查看 `.info` 方法。只需记住使用 `memory_usage='deep'` 选项，这样你就能考虑到数据框可能使用的任何 Python 对象（例如字符串）：

```
>>> dd.info(memory_usage='deep')
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 539305 entries, 0 to 539304
Data columns (total 8 columns):
 #   Column              Non-Null Count  Dtype                                  
---  ------              --------------  -----                                  
 0   agency_cd           539305 non-null object                                 
 1   site_no             539305 non-null int64                                  
 2   datetime            539305 non-null datetime64[ns, America/Denver]        
 3   tz_cd               539305 non-null object                                 
 4   cfs                 493124 non-null float64                                
 5   144166_00060_cd     493124 non-null object                                 
 6   gage_height         433377 non-null float64                                
 7   144167_00065_cd     433377 non-null object                                 
dtypes: datetime64[ns, America/Denver](1), float64(2), int64(1), object(4)
memory usage: 135.1 MB
```

另一种选择是使用第三方库 `memory-profiler`。你可以用 pip 安装它：

```
pip install memory-profiler
```

如果你使用 Jupyter，你将需要运行安装扩展，以便使用 `%memit` 单元格魔法。在 Jupyter 的一个单元格中运行此命令：

```
%load_ext memory_profiler
```

现在你可以利用 `%%memit` 单元格魔法了。它会运行一个单元格，并从操作系统的角度跟踪进程分配了多少内存。它还会报告内存使用量增长了多少：

```
>>> %% memit
>>> dd = tweak_river(df)
peak memory: 384.42 MiB, increment: 254.99 MiB
```

如果你发现内存使用过多，请考虑：

-   采样行以限制数据量
-   只加载你需要的列
-   将类型更改为更高效的类型（例如，在表示人类年龄时使用 'int8' 而不是 'int64'，或者对分类数据使用 'category'）
-   增加内存（或使用内存更大的机器）

### 35.8 计时信息

除了你的数据使用了多少内存，你可能还希望你的代码尽可能快地运行。在本书中，我们强调了最佳实践，但我们也看到 pandas 通常有两种（或三种或四种）方式来做某件事。
当客户问什么更快时，我通常的回答是“这取决于”。这是真的。如果你比较两段代码并在少量数据上进行基准测试，不能保证在面对更多数据时，快速的代码仍然更快。（特别注意 `.apply`、`.query` 和日期转换。）
说了“这取决于”之后，我会接着说“基准测试一下看看”。你可以使用 `%%time` 单元格魔法来测量 Jupyter 中单元格的时钟时间：

```
>>> %%time
>>> dd = tweak_river(df)
CPU times: user 228 ms, sys: 8.8 ms, total: 237 ms
Wall time: 235 ms
```

另一个提供计时信息的单元格魔法是 `%%timeit`。这会多次运行单元格，并给出运行时间的平均值和标准差：

```
>>> %%timeit
>>> dd = tweak_river(df)
233 ms ± 9.11 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

| 方法 | 描述 |
|---|---|
| df.equals(other) | 比较两个数据框是否具有相同的形状和值。列应具有相同的类型。 |
| df.eq(other, axis='columns', level=None) | 返回具有相同索引和列的数据框，但布尔值表示值是否逐元素相同。 |
| df.ne(other, axis='columns', level=None) | 返回具有相同索引和列的数据框，但布尔值表示值是否逐元素不同。 |

| 方法 | 描述 |
| :--- | :--- |
| `pd.testing.assert_frame_equal(left, right, check_dtype=True, check_index_type='equiv', check_column_type='equiv', check_frame_type=True, check_names=True, by_blocks=False, check_exact=False, check_datetimelike_compat=False, check_categorical=True, check_like=False, check_freq=True, check_flags=True, rtol=1e-05, atol=1e-08, obj='DataFrame')` | 用于确定两个数据框是否相同的实用函数。可以使用 rtol（相对容差）和 atol（绝对容差）来更改数值容差。 |
| `df.round(decimals=0)` | 创建一个将小数四舍五入到指定位数的数据框。 |
| `.pipe(func, *args, **kwargs)` | 对数据框应用一个函数。返回函数的结果。 |
| `IPython.display.display(*objs, include=None, exclude=None, metadata=None, transient=None, display_id=None, **kwargs)` | 在 Jupyter 中显示对象。 |
| `df.info(verbose=None, buf=None, max_cols=None, memory_usage=None, show_counts=None)` | 将数据框摘要打印到标准输出。使用 memory_usage='deep' 显示对象列内存使用情况。 |

表 35.1：章节方法

### 35.9 总结

在本章中，我们展示了使用 pandas 时理解正在发生什么的各种技术。成功使用 pandas 的关键之一是理解操作对你的数据做了什么，并能够验证操作是否按预期工作。我们还展示了如何分析内存使用和计时。

### 35.10 练习

使用你选择的数据集，创建一个调整函数来执行一系列操作。

1. 使用调试器单步执行你的调整函数的调用链。
2. 将你的调用链的中间状态捕获到一个变量中。
3. 测量调整函数运行所需的时间。
4. 确定调整函数运行所需的内存。

## 第36章

## 总结

感谢你学习 pandas 库。希望随着你读完本书，你已经开始欣赏这个库的强大之处。你可能会想，现在读完了这本书，接下来该做什么？

多年来，我教过许多人 Python 和 pandas，他们通常会问如何继续学习。我的答案很简单：找一个你想做的项目，并找个借口使用 Python 或 pandas。如果你在商业环境中使用 Excel，试着看看是否可以在 Jupyter 和 pandas 中复制你的工作。如果你对机器学习感兴趣，可以看看 Kaggle 上的项目来尝试你的新技能。或者干脆找一些你感兴趣的数据，开始玩起来。

对于喜欢视频和屏幕录制的人，我提供了一个名为 PyCast²⁴ 的屏幕录制服务，其中包含许多在各种项目中使用 Python 和 pandas 的示例。

由于 pandas 是一个开源项目，你可以为这个库做出贡献并改进它。这个库仍在积极开发中。

## 关于作者

![](img/45632ceba5f37f31e6cc5c395788bbc9_370_0.png)

Matt Harrison 自 2000 年起开始使用 Python。他经营着 MetaSnake，一家 Python 和数据科学咨询公司以及企业培训机构。过去，他曾在搜索、构建管理和测试、商业智能和存储等领域工作。

他曾在 Strata、SciPy、SCALE、PyCON 和 OSCON 等会议以及地方用户会议上演讲和教授教程。本书的结构和内容基于他向许多人教授 Python 的第一手经验。

他在 hairysun.com 上写博客，并偶尔在 @_mharrison_ 上发布有用的 Python 相关信息。



## 索引

-   'category'，82，136
-   'string' 系列，81
-   +，27
-   ...，13
-   .T，271
-   .__add__，27
-   .__iter__，30
-   .add，30，31
-   .add (dataframe)，159
-   .add_categories，141
-   .agg，35，36，115，244
-   .agg (dataframe)，164
-   .aggregate，115
-   .all，36
-   .any，36，105
-   .apply，46，115
-   .apply (Series)，45，60
-   .apply (dataframe)，166
-   .apply (generalize values)，48
-   .applymap，332
-   .as_ordered，141
-   .asfreq，115
-   .assign，178
-   .assign (example)，183
-   .astype，17，21，39，41，43，81，136，141
-   .astype (convert to ordered category)，20
-   .astype (example)，183
-   .astype(category)，19
-   .autocorr，36
-   .backfill，115
-   .background_gradient，266
-   .bar，330
-   .barh，219
-   .bfill，107，115
-   .box，125
-   .capitalize，90
-   .casefold，90
-   .cat，20，90，137
    -   .cat.add_categories，141
    -   .cat.as_ordered，141
    -   .cat.categories，141
    -   .cat.codes，141
    -   .cat.ordered，21，141
    -   .cat.remove_categories，141
    -   .cat.remove_unused_categories，141
    -   .cat.rename_categories，141
    -   .cat.reorder_categories，21，141
    -   .cat.set_categories，141
-   .categories，141
-   .ceil，101
-   .center，90
-   .clip，52，288
-   .codes，141
-   .contains，90
-   .convert_dtypes，39，43
-   .corr，36
-   .count，36，90，115
-   .cov，36
-   .cumsum，119
-   .date，101
-   .day，101
-   .day_name，99，101
-   .dayofweek，101
-   .dayofyear，101
-   .days_in_month，101
-   .daysinmonth，101
-   .decode，90
-   .describe，164
-   .div，31
-   .div (dataframe)，159
-   .drop (example)，183
-   .drop_duplicates，54
-   .drop_duplicates (Series)，60
-   .drop_duplicates (dataframe)，190
-   .dropna，109
-   .dropna (example)，183
-   .dt，21，99
-   .dt.tz_convert，97，317
-   .dt.tz_localize，284
-   .dtype，146
-   .duplicated，160
-   .encode，90
-   .endswith，90
-   .eq，31
-   .equals，339
-   .extract，84，90
-   .extractall，90
-   .ffill，107，115
-   .fillna，50，106，115
-   .fillna (Series)，60
-   .fillna (example)，183
-   .filter，76，78
-   .filter (example)，231
-   .filter (on groupby)，261
-   .find，90
-   .findall，90
-   .first，115
-   .floor，101
-   .floordiv，31
-   .format，330
-   .ge，31
-   .get，90
-   .get_dummies，90
-   .get_group，115
-   .groupby，117，237
-   .groupby (add timezone)，96
-   .gt，31
-   .head，76，78，155
-   .hide_index，332
-   .highlight_gradient，331
-   .highlight_max，331
-   .highlight_null，331
-   .hist，124
-   .hour，101
-   .idxmax (example)，232，233
-   .iloc，73，144，204
-   .iloc (dataframe)，202
-   .iloc[idx] (Series)，78
-   .index，15，65，78，90
-   .info，172
-   .info (example)，354
-   .interpolate，52，107，115
-   .interpolate (Series)，60
-   .interpolate (example)，291
-   .is_leap_year，101
-   .is_monotonic，36
-   .is_monotonic_decreasing，36
-   .is_monotonic_increasing，33，36
-   .is_month_end，99，101
-   .is_month_start，101
-   .is_quarter_end，101
-   .is_quarter_start，101
-   .is_unique，33，36
-   .is_year_end，101
-   .is_year_start，101
-   .isalnum，90
-   .isalpha，90
-   .isdecimal，90
-   .isdigit，90
-   .islower，90
-   .isna，49，105
-   .isna (dataframe)，187
-   .isna (timeseries example)，290
-   .isnumeric，90
-   .isspace，90
-   .istitle，90
-   .isupper，90
-   .iteritems，163
-   .iterrows，163
-   .itertuples，163
-   .join，90
-   .kde，126
-   .kurtosis，36
-   .last，115
-   .le，31
-   .len，90
-   .line，126
-   .ljust，90
-   .loc (Series)，66
-   .loc (dataframe)，205
-   .loc (partial dates)，106
-   .loc[idx] (Series)，78
-   .lower，82，90
-   .lstrip，90
-   .lt，31
-   .match，90
-   .max，36，115
-   .mean，33，36，115
-   .mean (percentage trick)，34
-   .median，36，115
-   .melt，267，269
-   .memory_usage，40，136
-   .memory_usage (dataframe)，172
-   .merge，309
-   .microsecond，101
-   .min，36，115
-   .minute，101
-   .month，101
-   .month_name，101
-   .mul，31
-   .name，65
-   .nanosecond，101
-   .nbytes，40
-   .ne，31，341
-   .nearest，115
-   .ngroups，115
-   .normalize，90，101
-   .nunique，36，115，136
-   .ohlc，115
-   .ordered，141
-   .pad，90，115
-   .partition，90
-   .pipe，115，140，279
-   .pipe (example)，279，347
-   .pipe (get plot colors)，217
-   .pivot_table，237
-   .plot，115，123，213，219
-   .plot (dataframe)，226
-   .plot.area (dataframe)，226
-   .plot.bar，129
-   .plot.bar (dataframe)，226
-   .plot.barh (dataframe)，226
-   .plot.box (dataframe)，226
-   .plot.density (dataframe)，226
-   .plot.hexbin (dataframe)，226
-   .plot.hist (dataframe)，226
-   .plot.kde (dataframe)，226
-   .plot.line，127，213
-   .plot.line (dataframe)，226
-   .plot.pie，132
-   .plot.pie (dataframe)，226
-   .plot.scatter (dataframe)，226
-   .pow，31
-   .prod，36，115
-   .quantile，33，36，115
-   .quarter，101
-   .query，201，290
-   .radd，31
-   .rank，55
-   .rdiv，31
-   .read_html，151
-   .reindex，77，78
-   .remove_categories，141
-   .remove_unused_categories，141
-   .rename，63，78，153
-   .rename (dataframe)，199
-   .rename (example)，183
-   .rename (set index)，105
-   .rename_categories，137，141
-   .reorder_categories，141
-   .repeat，90
-   .replace，56，88，90，179
-   .replace (Series)，60
-   .replace (example)，183
-   .resample，111，288，295
-   .reset_index，65，78，199，278
-   .rfind，90
-   .rfloordiv，31
-   .rindex，90
-   .rjust，90
-   .rmul，31
-   .rolling，110，288
-   .round，101
-   .rpartition，90
-   .rpow，31
-   .rsplit，90
-   .rstrip，90
-   .rsub，31
-   .rtruediv，31
-   .sample，76，78，155
-   .savefig，133
-   .second，101
-   .sem，36，115
-   .set_caption，331
-   .set_categories，141
-   .set_index，195
-   .set_properties，332
-   .set_sticky，332
-   .set_table_styles，332
-   .set_xticklabels，216
-   .set_xticks，216
-   .set_ylabel，216
-   .shift，109
-   .size，36，115
-   .skew，36
-   .slice，86，90
-   .slice_replace，90
-   .sort_index，54，78，195
-   .sort_index (Series)，60
-   .sort_values，53，193
-   .sort_values (Series)，60
-   .split，85，90
-   .stack，275
-   .startswith，90
-   .std，36，115
-   .str，21，82
    -   .str.capitalize，90
    -   .str.casefold，90
    -   .str.cat，90
    -   .str.center，90
    -   .str.contains，90
    -   .str.count，90
    -   .str.decode，90
    -   .str.encode，90
    -   .str.endswith，90
    -   .str.extract，84，90
    -   .str.extract (example)，183
    -   .str.extractall，90
    -   .str.find，90
    -   .str.findall，90
    -   .str.get，90
    -   .str.get_dummies，90
    -   .str.index，90
    -   .str.isalnum，90
    -   .str.isalpha，90
    -   .str.isdecimal，90
    -   .str.isdigit，90
    -   .str.islower，90
    -   .str.isnumeric，90
    -   .str.isspace，90
    -   .str.istitle，90
    -   .str.isupper，90
    -   .str.join，90
    -   .str.len，90
    -   .str.ljust，90
    -   .str.lower，90
    -   .str.lstrip，90
    -   .str.match，90
    -   .str.normalize，90
    -   .str.pad，90
    -   .str.partition，90
    -   .str.repeat，90
    -   .str.replace，88，90
    -   .str.rfind，90
    -   .str.rindex，90
    -   .str.rjust，90
    -   .str.rpartition，90
    -   .str.rsplit，90
    -   .str.rstrip，90
    -   .str.slice，86，90
    -   .str.slice_replace，90
    -   .str.split，85，90
    -   .str.split (example)，183
    -   .str.startswith，90
    -   .str.strip，90
    -   .str.swapcase，90
    -   .str.title，90
    -   .str.translate，90
    -   .str.upper，90
    -   .str.wrap，90
    -   .str.zfill，90
-   .strftime，100，101
-   .strip，90
-   .style，266
-   .sub，31
-   .sum，115
-   .sum (count trick)，34
-   .sum (dataframe)，163
-   .swapcase，90
-   .swaplevel，251，277
-   .tail，76，78，155
-   .time，101
-   .timetz，101
-   .title，90
-   .to_csv，316
-   .to_dict，320
-   .to_excel，317
-   .to_frame，42，43
-   .to_list，42
-   .to_numpy，42，43
-   .to_period，101
-   .to_pydatetime，101
-   .to_sql，319
-   .transform，115，257
-   .transform (add timezone)，96
-   .translate，90
-   .transpose，271
-   .truediv，31
-   .tz，101
-   .tz_convert，97，101，317
-   .tz_localize，101
-   .upper，90
-   .value_counts，46，135，181
-   .values，42，43
-   .var，36，115
-   .week，101
-   .weekday，101
-   .weekofyear，101
-   .where，46，108
-   .where (Series)，60
-   .where (example)，183，231
-   .where (generalize categories)，140
-   .where (truth table)，108
-   .wrap，90
-   .year，101
-   .zfill，90
-   : (row or column slice)，204
-   <NA>，17
-   >>>，13
-   @ (query variable)，201
-   %%memit，355
-   %%time，355
-   %%timeit，45，355
-   %debug，349
-   %load_ext，87
-   %matplotlib inline，123
-   %prun，87
-   ~ (invert)，31，48
-   add，31
-   add (dataframe)，159
-   为日期添加时区，96
-   为散点图添加颜色，219
-   添加行，301
-   agg，35，36，115，244
-   agg (dataframe)，164
-   aggfunc，244
-   aggfunc (example)，246
-   aggregate，115
-   聚合方法，33
-   聚合方法，34
-   聚合属性，33
-   聚合字符串，35
-   使用字典进行聚合，164
-   使用多个规约进行聚合，35
-   使用元组进行聚合，164
-   聚合，163
-   每列聚合，248
-   别名，19
-   对齐索引，160
-   对齐索引，28
-   all，36
-   anaconda，5
-   锚定偏移别名，296
-   年度聚合，297
-   any，36，105
-   apply，46，115
-   apply (dataframe)，166
-   apply (Series)，60
-   应用于数据框的一行，168
-   applymap，332
-   apt-get，6
-   area (dataframe)，226
-   as，19
-   as_index，279
-   as_ordered，141
-   升序排列，193
-   asfreq，115
-   assert_frame_equal，340
-   assign，178
-   assign (example)，183
-   astype，39，41，136
-   astype (example)，183
-   属性，99
-   序列的属性，24
-   autocorr，36
-   分箱范围的平均值，86
-   轴，147
-   轴，13，14
-   轴 0 和 1，147
-   axis=1，302
-   后向填充，107
-   backfill，115
-   background_gradient，266
-   bar (dataframe)，226
-   条形图，129，219
-   数据框单元格中的条形图，330
-   barh，219
-   barh (dataframe)，226
-   bfill，107，115
-   分箱数据，85
-   数据分箱，59
-   布尔数组，18，46，70，187，200
-   布尔值转换，179
-   both，306
-   box (dataframe)，226
-   箱线图，293
-   箱线图，125
-   广播，28



## 索引

-   按计算, 244
-   计算百分比技巧, 34
-   首字母大写, 90
-   捕获组, 57
-   基数, 135
-   大小写折叠, 90
-   cat, 20, 90, 137
-   CatBoost, 182
-   类别型（分箱）, 59
-   类别类型, 82
-   CategoricalDtype, 20, 42, 136
-   类别, 141
-   类别, 135
-   类别, 19
-   类别类型, 41
-   向上取整, 101
-   居中对齐, 90
-   链式操作, 31, 178
-   链式调用 .where, 49
-   更改索引标签, 63
-   更改偏移别名规则, 295
-   更改多层索引级别, 277
-   check_exact, 341
-   检查数据帧是否相等, 339
-   clip, 52
-   裁剪数据, 288
-   闭区间, 68, 205
-   cmp_dfs, 342
-   编码, 141
-   着色背景, 266
-   着色散点图, 219
-   颜色映射, 331
-   列格式化, 330
-   列索引器, 204
-   列连接, 303
-   特定列的聚合, 248
-   组合爆炸, 28, 70, 252
-   组合偏移别名, 296
-   命令提示符, 6
-   比较两个数据帧, 342
-   concat, 301
-   连接列, 302
-   连接行, 301
-   conda, 5
-   使索引一致, 77
-   包含, 90
-   转换方法, 39
-   将日期转换为协调世界时, 97
-   转换为布尔值, 179
-   转换为类别, 136
-   转换为 Int64 的 bug, 177
-   转换类型, 39
-   将宽数据转换为长数据, 268
-   convert_dtypes, 39
-   协调世界时, 93
-   corr, 36
-   count, 36, 90, 115
-   计数, 165
-   计数缺失值, 49
-   计数条件技巧, 34
-   列数, 187
-   cov, 36
-   创建 CSV 文件, 316
-   叉积, 70
-   交叉表, 263
-   CSV, 316
-   CSV 文件中的非数字字符, 85
-   累积操作, 119
-   图表中的自定义字体, 133
-   自定义 groupby 函数, 241
-   cut, 59
-   cython, 87
-   虚线, 85
-   数据结构, 11
-   DataFrame, 144
-   DataFrame, 11
-   数据帧过滤, 200
-   从 NumPy 创建数据帧, 147
-   日期, 101
-   日期索引, 105
-   日期切片, 106
-   日期理论, 93
-   日期作为索引, 111
-   日, 101
-   日名, 101
-   星期几, 101
-   一年中的第几天, 101
-   当月天数, 101
-   当月天数, 101
-   debug_var, 351
-   调试器, 349
-   调试 apply, 351
-   调试链式操作, 343, 344
-   调试中间状态, 347
-   使用 .pipe 进行调试, 347
-   解码, 90
-   深层内存使用量, 40, 172
-   deep=True, 40
-   密度（数据帧）, 226
-   降序, 193
-   describe, 164
-   诊断数据帧差异, 342
-   字典聚合, 164
-   字典推导式, 153
-   dir, 24
-   display, 347
-   div, 31
-   div（数据帧）, 159
-   DPI, 133
-   drop（示例）, 183
-   删除缺失值, 109
-   drop_duplicates, 54
-   drop_duplicates（数据帧）, 190
-   drop_duplicates（Series）, 60
-   dropna, 109
-   dropna（示例）, 183
-   dtype, 146
-   dtype='category', 19
-   虚拟列, 231
-   虚拟列转为单列, 233
-   虚拟编码, 175
-   魔术方法, 27
-   重复数据, 54
-   重复索引对齐, 160
-   编码, 90
-   endswith, 90
-   纪元, 98
-   eq, 31
-   等大小分桶, 59
-   equals, 339
-   精确匹配过滤索引, 76
-   导出 Excel, 317
-   expand=True, 85
-   导出 CSV, 316
-   导出数据, 315
-   导出到 Excel, 317
-   表达式, 73
-   extract, 84, 90
-   extract（示例）, 183
-   extractall, 90
-   False, 35
-   ffill, 107, 115
-   figsize, 133
-   fill_value, 30
-   填充缺失数据（时间序列）, 291
-   fillna, 50, 106, 115
-   fillna（示例）, 183
-   fillna（Series）, 60
-   filter, 76
-   filter（示例）, 231
-   过滤 groupby, 261
-   过滤数据帧, 200
-   过滤分组的部分内容, 260
-   find, 90
-   findall, 90
-   查找 CSV 中的非数字字符, 85
-   细粒度频率, 298
-   finfo, 40
-   first, 115
-   序列中的第一个元素, 191
-   展平列, 279
-   展平索引, 278
-   向下取整, 101
-   floordiv, 31
-   绘图字体, 133
-   逐项计算, 244
-   for 循环, 163
-   for 循环（Series）, 30
-   format, 330
-   前向填充, 107
-   缺失数据的比例, 187
-   频率计数, 135
-   燃油经济性数据集, 23
-   函数（用于分组）, 252
-   带 .loc 的函数, 71
-   ge, 31
-   泛化类别, 46, 140
-   泛化值, 48
-   get, 90
-   get_dummies, 90, 233
-   get_group, 115
-   get_var, 348
-   全局变量, 348
-   group（正则表达式）, 57
-   分组数据, 237
-   按间隔分组日期, 111
-   groupby, 117, 237
-   groupby（添加时区）, 96
-   groupby 过滤, 260
-   按日期列分组, 298
-   按函数分组, 252
-   按多列分组, 250
-   对类别型数据分组, 139
-   与类别型数据一起分组, 252
-   gt, 31
-   使用索引进行索引, 69
-   使用布尔数组进行索引, 70
-   指示器, 306
-   info, 172
-   info（示例）, 354
-   内连接, 302, 303, 309
-   将 Series 插入为索引, 63
-   安装 pandas, 5
-   Int64, 17, 39
-   int64, 39
-   中间状态, 347
-   插值, 52, 107, 115
-   插值（示例）, 291
-   插值（Series）, 60
-   is_leap_year, 101
-   is_monotonic, 36
-   is_monotonic_decreasing, 36
-   is_monotonic_increasing, 33, 36
-   is_month_end, 101
-   is_month_start, 101
-   is_quarter_end, 101
-   is_quarter_start, 101
-   is_unique, 33, 36
-   is_year_end, 101
-   is_year_start, 101
-   isalnum, 90
-   isalpha, 90
-   isdecimal, 90
-   isdigit, 90
-   islower, 90
-   isna, 105
-   isna（数据帧）, 187
-   isna（时间序列示例）, 290
-   isnumeric, 90
-   isspace, 90
-   istitle, 90
-   isupper, 90
-   半开区间, 68
-   head, 76, 155
-   热力图, 155, 266
-   hexbin（数据帧）, 226
-   六边形分箱图, 219
-   hide_index, 332
-   分层列, 246, 249
-   分层交叉制表, 265
-   多层索引, 250
-   在图中高亮线条, 217
-   highlight_gradient, 331
-   highlight_max, 331
-   highlight_null, 331
-   hist, 124
-   hist（数据帧）, 226
-   直方图, 124
-   水平条形图, 219
-   小时, 101
-   HTML 输出, 347
-   序列中的元素（第一个）, 191
-   迭代, 30
-   iteritems, 163
-   iterrows, 163
-   itertuples, 163
-   JetBrains 数据清理, 184
-   join, 90, 302
-   连接指示器, 306
-   连接数据, 309
-   连接, 302
-   idxmax（示例）, 232, 233
-   if else 向量化, 48
-   pandas 中的 if/else, 108
-   iinfo, 40
-   iloc, 73, 144, 204
-   iloc（数据帧）, 202
-   iloc 结合函数（数据帧）, 204
-   import, 19
-   包含所有行, 204
-   索引, 90
-   索引, 13-15
-   索引（带日期）, 105
-   索引对齐, 28, 160
-   索引轴, 147
-   索引过滤, 76
-   索引连接, 302
-   索引切片, 68
-   索引排序, 54
-   按名称索引（数据帧）, 205
-   使用函数进行索引, 71, 204
-   Jupyter, 7
-   Jupyter 绘图, 123
-   kde, 126
-   kde（数据帧）, 226
-   保留序列的第一个元素, 191
-   核密度估计图, 126
-   关键函数（排序）, 194
-   峰度, 36
-   标注坐标轴, 216
-   标签, 14
-   lambda, 178
-   lambda（示例）, 183
-   lambda 函数, 73
-   last, 115
-   le, 31
-   左连接, 302, 304
-   left_only, 306
-   图例位置, 216
-   len, 90
-   限制类别数, 130
-   折线图, 126
-   折线图（数据帧）, 226
-   折线图, 126, 127, 213
-   ljust, 90
-   加载 Cython, 87
-   加载数据, 23
-   loc（数据帧）, 205
-   loc（Series）, 66
-   locale, 99
-   长数据, 267
-   lower, 52, 82, 90
-   lstrip, 90
-   lt, 31
-   使用机器学习处理缺失值, 182
-   魔术方法, 27
-   多对多, 307
-   边际, 263
-   mask, 18, 46
-   match, 90
-   数学方法（数据帧）, 159
-   Matplotlib, 123
-   matplotlib 颜色映射, 331
-   max, 36, 115
-   max_columns, 272
-   最大类别, 136
-   行的最大列值, 232
-   列的最大索引值, 232
-   mean, 33, 36, 115
-   中位数, 36, 115
-   melt, 269
-   memit, 355
-   memory_profiler, 355
-   memory_usage, 40, 136, 354
-   memory_usage（数据帧）, 172
-   merge, 303, 309
-   合并指示器, 306
-   合并验证, 307
-   MergeError, 307
-   方法, 99
-   微秒, 101
-   min, 36, 115
-   min_rows, 272
-   最小类别, 136
-   分钟, 101
-   缺失数据, 49, 50, 187
-   缺失数据（在时间序列中）, 105
-   缺失值, 181
-   单调递增索引, 199
-   月份, 101
-   月份名, 101
-   月度行为, 292
-   移动图例, 216
-   mul, 31
-   多层索引, 250
-   多重聚合, 35
-   多个函数（用于聚合）, 244
-   命名聚合, 249
-   NaN, 16
-   纳秒, 101
-   nbytes, 40
-   ne, 31, 341
-   nearest, 115
-   负索引, 73
-   ngroups, 115
-   名义变量, 135
-   规范化, 90, 101, 263, 264
-   非数字, 16
-   Notebook, 7
-   np.finfo, 40
-   np.iinfo, 40
-   np.invert, 31
-   np.logical_and, 31
-   np.logical_or, 31
-   np.select, 49, 60, 168
-   np.where（示例）, 234
-   NULL, 16
-   可空整数类型, 17
-   NumPy, 17, 147
-   NumPy（select）, 49
-   nunique, 36, 115
-   对象型 Series, 81
-   observed, 252
-   observed=True, 139
-   偏移别名, 111, 295
-   偏移别名锚点, 296
-   偏移别名组合, 296
-   偏移别名规则, 295
-   偏移别名表, 114
-   ohlc, 115
-   一对多, 307
-   一对一, 307
-   一对一合并验证, 310
-   运算符方法, 30
-   有序, 141
-   有序类别, 42, 135
-   有序分类变量, 135
-   外连接, 302, 303
-   异常值, 52
-   pad, 90, 115
-   Panel, 11
-   部分日期切片, 106, 286
-   部分日期切片, 287
-   部分字符串切片, 208
-   partition, 90
-   pd.CategoricalDtype, 43, 141
-   pd.concat, 301
-   pd.crosstab, 237, 263
-   pd.cut, 59, 141
-   pd.cut（Series）, 60
-   pd.get_dummies, 233
-   pd.Grouper, 298
-   pd.options.display.max_columns, 272
-   pd.options.display.min_rows, 272
-   pd.qcut, 59, 141
-   pd.qcut（Series）, 60
-   pd.read_csv, 23, 146
-   pd.read_html, 151
-   pd.read_sql, 319
-   pd.Series, 21
-   pd.testing.assert_frame_equal, 340
-   pd.to_datetime, 43, 95
-   pdb, 349
-   缺失数据百分比, 187
-   百分比, 241
-   饼图（数据帧）, 226
-   饼图, 132
-   pip, 6
-   pipe, 115, 140
-   pipe（示例）, 347
-   pipe（获取绘图颜色）, 217
-   透视数据, 237
-   pivot_table, 237
-   plot, 115, 123, 213, 219
-   绘图标签, 216
-   绘图样式, 133
-   绘图标题, 129
-   plot.line, 213
-   绘图, 123
-   绘制 .value_counts, 130
-   pow, 31
-   预测缺失值, 182
-   为机器学习准备数据, 182
-   总统数据, 151
-   prod, 36, 115
-   分析代码性能, 87
-   属性, 99
-   prun, 87
-   pytz.all_timezones, 286
-   qcut, 59
-   分位数, 33, 36, 115
-   分位数离散化, 59
-   季度, 101
-   季度聚合, 297
-   query, 201
-   查询变量, 201
-   radd, 31
-   范围, 85
-   排名, 55
-   rdiv, 31
-   重新排列多层索引级别, 277
-   read_csv, 23, 146
-   read_sql, 319
-   食谱, 178
-   正则表达式, 57, 84
-   正则表达式索引过滤, 76



## 索引

reindex, 77
两列之间的关系, 219
Remove timezone information, 317
remove_categories, 141
remove_unused_categories, 141
rename, 63
rename (dataframe), 199
rename (example), 183
rename (set index), 105
rename index, 199
rename_categories, 137, 141
reorder_categories, 20, 141
repeat, 90
replace, 56, 88, 90, 179
replace (example), 183
replace (Series), 60
resample, 111, 295
resampling time series, 288
reset_index, 65, 199
rfind, 90
rfloordiv, 31
right join, 302, 304
right_only, 306
rindex, 90
rjust, 90
rmul, 31
rolling, 110, 288
rot, 226
rotate labels, 226
rotate plot labels, 216
round, 101
row axis, 147
row indexer, 204
rpartition, 90
rpow, 31
rsplit, 90
rstrip, 90
rsub, 31
rtruediv, 31
running sequence, 191

sample, 76, 155
saving plots, 133
scalar (result from loc), 66
scatter (dataframe), 226
scatter plot, 219
Seaborn, 133, 293
Seaborn heatmap, 155
searching, 84
seasonality, 292
second, 101
select (NumPy), 49, 60
sem, 36, 115
Series, 14, 11
series, 13
Series (Constructor), 21
series attributes, 24
series sorting, 53
set_caption, 331
set_categories, 141
set_index, 195
set_properties, 332
set_sticky, 332
set_table_styles, 332
set_trace, 349
set_xticklabels, 216
set_xticks, 216
set_ylabel, 216
SettingWithCopyWarning, 178
shift, 109
show, 347
Siena College, 151
size, 36, 115
skew, 36
slice, 86, 90
slice all rows, 204
slice directly off of .str, 86
slice index by name, 196
slice_replace, 90
slicing dates, 106
slicing string index, 207
slicing the index, 68
slicing time series, 286
slicing with duplicate labels, 68
sort index before slicing, 207
sort_index, 54, 195
sort_index (Series), 60
sort_values, 53, 193
sort_values (Series), 60
sorting columns, 195
sorting the index, 195
source data, 179
special methods, 27
specify column type, 146
split, 85, 90
split (example), 183
SQL, 319
stacking columns into the index, 275
startswith, 90
statement, 73
std, 36, 115
str, 82
strftime, 100, 101
string types, 41
strings for transform, 259
strip, 90
style, 266
styling plots, 133
sub, 31
subset (duplicates), 190
substring filter index, 76
substring slicing, 68
sum, 115
sum (dataframe), 163
summarize by group, 237
summary statistics, 164
survey data, 85, 184
swapcase, 90
swaplevel, 251
swapping multi-index levels, 277
tail, 76, 155
testing.assert_frame_equal, 340
tidy data, 270
time, 101, 355
time series, 105
timeit, 355
timetz, 101
timezone, 284
Timezone (remove), 317
title, 90
title plot, 129
to_dict, 320
to_excel, 317
to_frame, 42
to_list, 42
to_numpy, 42
to_period, 101
to_pydatetime, 101
to_sql, 319
transform, 115, 257
transform (add timezone), 96
transform strings, 259
translate, 90
transpose, 271
True, 35
truediv, 31
truth table (.where), 108
tuple aggregation, 164
tweak function, 154, 344
tweak function (example), 184
tweak_siena_pres, 153
type conversion, 42
tz, 101, 284
tz_convert, 97, 101, 317
tz_localize, 101
undo dummy columns, 233
unmelt data, 270
unordered categories, 135
updating a series, 46
upper, 52, 90
US Fuel Economy dataset, 23
UTC, 93
UTC dates, 95
utc=True, 95
validate (example), 310
validate (merging), 310
validate .where, 108
validate merge, 307
value_counts, 46, 181
values, 42, 14
var, 36, 115
vectorization, 28
viewing data, 272
viridis, 331
virtualenv, 6
visualize time series, 288
week, 101
weekday, 101
weekly aggregations, 297
weekofyear, 101
where, 46, 108
where (example), 183, 231
where (Series), 60
wide data, 267
wrap, 90
year, 101
zfill, 90

## 其他可用资源

如果您有兴趣参加企业培训来学习 Pandas，请联系 MetaSnake。MetaSnake 已为全球多个团队提供过现场和在线培训。详情请访问 https://metasnake.com。

如果您有兴趣参加按需培训，请访问 https://store.metasnake.com 查看按需课程。

## 还有一件事

感谢您购买并阅读本书。如果您觉得这本书有帮助，我有一个大大的请求。作为一名独立作者，我没有大型出版商强大的营销力量来推广我的书。我也尽量将书定价定在更亲民的水平。如果您喜欢这本书，希望您能花一点时间在亚马逊或社交媒体上留下真实的评价。简短的评论，说明这本书如何帮助了您以及您学到了什么，都会产生巨大的影响。一个快速的评论对其他可能对这本书感兴趣的人很有用。再次感谢！
