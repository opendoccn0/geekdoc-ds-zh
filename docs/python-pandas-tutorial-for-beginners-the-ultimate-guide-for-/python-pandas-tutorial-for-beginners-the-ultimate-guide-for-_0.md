
![](img/image_rsrc67S.jpg)

![蓝黄简约大胆战略创新书籍封面 (1).jpg](img/image_rsrc67T.jpg)

# Python Pandas 初学者教程：终极入门指南

（书籍语言：英语）

**作者**

Kavi & Shila

**出版商**

Kavi & Shila 图书出版公司

巴拉加特 481105（中央邦）

版权所有 © 2024 kdp 版权所有 保留所有权利。

未经出版商事先书面许可，不得以任何形式或任何方式（包括影印、录音或其他电子或机械方法）复制、分发或传播本出版物的任何部分，但评论中包含的简短引用和版权法允许的某些其他非商业用途除外。

## 目录

什么是 Pandas？

为什么选择 Pandas？

Pandas 的应用

目标受众：谁应该学习 Pandas

学习 Pandas 的先决条件

Pandas 代码库

第 - 1 章：简介

Pandas 的主要特性

第 - 2 章：环境设置

Windows

Linux

第 - 3 章：数据结构简介

维度与描述

可变性

Series

关键点

DataFrame

列的数据类型

关键点

Panel

关键点

第 - 4 章：Python Pandas - Series

`pandas.Series`

创建空 Series

示例

从 ndarray 创建 Series

示例 1

示例 2

从字典创建 Series

示例 1

示例 2

从标量创建 Series

通过位置访问 Series 中的数据

示例 1

示例 2

示例 3

使用标签（索引）检索数据

示例 1

示例 2

示例 3

第 - 5 章：DataFrame

DataFrame 的特性

结构

`pandas.DataFrame`

创建 DataFrame

创建空 DataFrame

示例

从列表创建 DataFrame

示例 1

示例 2

示例 3

从 ndarray / 列表的字典创建 DataFrame

示例 1

示例 2

从字典列表创建 DataFrame

示例 1

示例 2

示例 3

从 Series 字典创建 DataFrame

示例

列选择

示例

列添加

示例

列删除

示例

行选择、添加和删除

按标签选择

按整数位置选择

切片行

添加行

删除行

第 - 6 章：Panel

`pandas.Panel()`

创建 Panel

从 3D ndarray 创建

从 DataFrame 对象的字典创建

创建空 Panel

从 Panel 中选择数据

使用 items

使用 major_axis

使用 minor_axis

第 - 7 章：基本功能

Series 基本功能

示例

`axes`

`empty`

`ndim`

`size`

`values`

Head & Tail

DataFrame 基本功能

示例

`T`（转置）

`axes`

`dtypes`

`empty`

`ndim`

`shape`

`size`

`values`

Head & Tail

第 - 8 章：描述性统计

示例

`sum()`

`axis=1`

`mean()`

`std()`

函数与描述

数据汇总

第 - 9 章：函数应用

逐表函数应用

`adder` 函数

逐行或逐列函数应用

示例 1

示例 2

示例 3

逐元素函数应用

示例 1

示例 2

第 - 10 章：重新索引

示例

重新索引以与其他对象对齐

示例

重新索引时填充

示例

重新索引时填充的限制

示例

重命名

第 - 11 章：迭代

迭代 DataFrame

`iteritems()`

`iterrows()`

`itertuples()`

第 - 12 章：排序

按标签排序

排序顺序

对列排序

按值排序

排序算法

第 - 13 章：处理文本数据

`lower()`

`upper()`

`len()`

`strip()`

`split(pattern)`

`cat(sep=pattern)`

`get_dummies()`

`contains ()`

`replace(a,b)`

`repeat(value)`

`count(pattern)`

`startswith(pattern)`

`endswith(pattern)`

`find(pattern)`

`findall(pattern)`

`swapcase()`

`islower()`

`isupper()`

`isnumeric()`

第 - 14 章：选项与自定义

`get_option(param)`

`display.max_rows`

`display.max_columns`

`set_option(param,value)`

`display.max_rows`

`display.max_columns`

`reset_option(param)`

`display.max_rows`

`describe_option(param)`

`display.max_rows`

`option_context()`

`display.max_rows`



## 常用参数

# 第 15 章：索引与选择数据

## .loc()

#### 示例 1

#### 示例 2

### 示例 3

### 示例 4

#### 示例 5

## .iloc()

#### 示例 1

#### 示例 2

### 示例 3

## .ix()

#### 示例 1

#### 示例 2

## 符号的使用

#### 示例 1

#### 示例 2

### 示例 3

## 属性访问

### 示例

# 第 16 章：统计函数

## 百分比变化

## 协方差

### 协方差序列

### 相关系数

### 数据排名

## 第 17 章：窗口函数

### .rolling() 函数

### .expanding() 函数

### .ewm() 函数

## 第 18 章：聚合

### 在 DataFrame 上应用聚合

### 对整个 DataFrame 应用聚合

#### 对 DataFrame 的单列应用聚合

#### 对 DataFrame 的多列应用聚合

#### 对 DataFrame 的单列应用多个函数

#### 对 DataFrame 的多列应用多个函数

#### 对 DataFrame 的不同列应用不同函数

# 第 19 章：缺失数据

## 数据何时以及为何缺失？

## 检查缺失值

#### 示例 1

#### 示例 2

## 缺失数据的计算

#### 示例 1

#### 示例 2

## 清理/填充缺失数据

### 用标量值替换 NaN

#### 前向填充和后向填充 NA

#### 示例 1

#### 示例 2

### 删除缺失值

#### 示例 1

#### 示例 2

#### 替换缺失值或通用值

#### 示例 1

#### 示例 2

## 第 20 章：GroupBy

## 将数据拆分为组

### 示例

### 查看组

### 示例

### 遍历组

### 选择一个组

### 聚合

### 同时应用多个聚合函数

### 转换

### 过滤

## 第 21 章：合并/连接

### 基于一个键合并两个 DataFrame

### 基于多个键合并两个 DataFrame

### 使用 'how' 参数进行合并

## 左连接

## 右连接

## 外连接

## 内连接

# 第 22 章：连接

## 连接对象

### 使用 append 进行连接

## 时间序列

### 获取当前时间

### 创建时间戳

### 创建时间范围

### 更改时间频率

### 转换为时间戳

## 第 23 章：日期功能

### 创建日期范围

### 更改日期频率

### bdate_range

### 偏移别名

## 第 24 章：时间差

### 字符串

### 整数

### 数据偏移

### to_timedelta()

### 运算

#### 加法运算

#### 减法运算

## 第 25 章：分类数据

### 对象创建

#### category

### pd.Categorical

### 描述

### 获取分类的属性

### 重命名分类

### 添加新分类

### 移除分类

## 分类数据的比较

# 第 26 章：可视化

## 基础绘图：plot

### 柱状图

### 直方图

### 箱线图

### 面积图

### 散点图

### 饼图

# 第 27 章：IO 工具

## read.csv

### 自定义索引

### 转换器

### header_names

### skiprows

## 第 28 章：稀疏数据

### 稀疏数据类型

## 第 29 章：注意事项与陷阱

### 在 Pandas 中使用 If/真值语句

### 按位布尔运算

### isin 操作

### Reindexing 与 ix 陷阱

## 第 30 章：与 SQL 的比较

### SELECT

### WHERE

### GroupBy

### 前 N 行

Pandas 是一个开源的、BSD 许可的 Python 库，为 Python 编程语言提供高性能、易于使用的数据结构和数据分析工具。本 Pandas 教程是为那些想要学习 Pandas Python 包基础和高级功能的人准备的。Python 与 Pandas 一起被广泛应用于包括金融、经济、统计、分析等在内的学术和商业领域。在本教程中，我们将学习 Python Pandas 的各种功能以及如何在实践中使用它们。

什么是 Pandas？

Pandas 是一个强大的 Python 库，专门设计用于处理具有“关系型”或“标签化”数据的数据框。其目标与使用 Python 进行现实世界的数据分析相一致。其灵活性和功能性使其在各种数据相关任务中不可或缺。因此，这个 Python 包非常适合数据操作、操作数据集、探索数据框、数据分析和机器学习相关任务。要使用它，我们首先应该使用 pip 命令安装它，例如 `pip install pandas`，然后像 `import pandas as pd` 这样导入它。成功安装和导入后，我们就可以享受 pandas 的创新功能来处理数据集或数据框。Pandas 的多功能性和易用性使其成为在 Python 中处理结构化数据的首选工具。

通常，Pandas 使用 Series 和 DataFrame 来操作数据框；其中 Series 处理一维标签数组，可以保存任何类型的数据，如整数、字符串和对象，而 DataFrame 是一个二维数据结构，以表格形式（使用行和列）管理和操作数据。

为什么选择 Pandas？

Pandas 的妙处在于它简化了与数据框相关的任务，使得处理数据框时许多耗时、重复的任务变得简单，例如：




# Pandas 概述

## 核心功能

1.  **导入数据集** - 支持电子表格、逗号分隔值（CSV）文件等多种形式。

2.  **数据清洗** - 处理缺失值，并将其表示为 `NaN`、`NA` 或 `NaT`。

3.  **尺寸可变性** - 可以从 `DataFrame` 和更高维对象中添加和删除列。

4.  **数据规范化** – 将数据规范化为适合分析的格式。

5.  **数据对齐** - 对象可以显式地与一组标签对齐。

    直观地合并和连接数据集 – 我们可以合并和连接数据集。

6.  **数据集的重塑和透视** – 可以根据需要对数据集进行重塑和透视。

7.  **高效操作和提取** - 使用基于标签的智能切片、索引和子集技术，操作和提取大型数据集的特定部分。

8.  **统计分析** - 对数据集执行统计操作。

9.  **数据可视化** - 可视化数据集并揭示洞察。

## Pandas 的应用

Pandas 最常见的应用如下：

1.  **数据清洗**：Pandas 提供了清洗杂乱数据、处理不完整或不一致的数据、处理缺失值、删除重复项以及标准化格式以进行有效数据分析的功能。

2.  **数据探索**：Pandas 可以轻松地总结统计数据、发现趋势，并使用内置绘图函数、`Matplotlib` 或 `Seaborn` 集成来可视化数据。

3.  **数据准备**：Pandas 可以进行透视、融合、转换变量，并基于公共列合并数据集，为分析准备数据。

4.  **数据分析**：Pandas 支持描述性统计、时间序列分析、分组操作和自定义函数。

5.  **数据可视化**：Pandas 本身具有基本的绘图功能；它集成了 `Matplotlib`、`Seaborn` 和 `Plotly` 等数据可视化库，以创建创新的可视化效果。

6.  **时间序列分析**：Pandas 支持时间序列数据的日期/时间索引、重采样、频率转换和滚动统计。

7.  **数据聚合和分组**：Pandas 的 `groupby()` 函数允许你聚合数据并计算分组摘要统计信息，或对组应用函数。

8.  **数据输入/输出**：Pandas 通过读写 CSV、Excel、JSON、SQL 数据库等，使数据输入和导出变得简单。

9.  **机器学习**：Pandas 与 `Scikit-learn` 配合良好，用于数据准备、特征工程和模型输入数据。

10. **网络爬虫**：Pandas 可与 `BeautifulSoup` 或 `Scrapy` 一起使用，用于解析和分析结构化的网络数据，进行网络爬虫和数据提取。

11. **金融分析**：Pandas 在金融领域常用于股票市场数据分析、金融指标计算和投资组合优化。

12. **文本数据分析**：Pandas 的字符串操作、正则表达式和文本挖掘功能有助于分析文本数据。

13. **实验数据分析**：Pandas 使得操作和分析大型数据集、执行统计测试以及可视化结果变得容易。

## 受众：谁应该学习 Pandas

本 Pandas 教程是为那些想了解 Pandas Python 包基础和高级功能的人准备的。它在数据科学、工程、研究、农业科学、管理、统计以及其他相关领域应用最为广泛，在这些领域中，对数据集的计算需要或探索数据框以找出做出有效决策所需的数据洞察。完成本教程后，你将发现自己精通了 pandas Python 包，从而可以进一步提升在 `Matplotlib`、`SciPy`、`scikit-learn`、`scikit-image` 等其他 Python 包上的专业水平，以持续精通 Python 语言。

Pandas 库使用了 `NumPy` 的大部分功能。建议你阅读我们关于 `NumPy` 的教程。

## 学习 Pandas 的先决条件

你应该对计算机编程有基本的了解。对 Python 和任何一种编程语言有基本的了解是加分项。统计学和数学的基础知识有助于数据分析和解释。Pandas 提供了用于描述性统计、聚合和计算摘要指标的函数。通过具备上述坚实的基础，你将能够很好地利用 Pandas 的强大功能来执行数据操作和分析任务。

## Pandas 代码库

你可以在 `https://github.com/jvns/pandas-cookbook` 找到 Pandas 的源代码。

# 第 1 章：简介

Pandas 是一个开源的 Python 库，利用其强大的数据结构提供高性能的数据操作和分析工具。Pandas 这个名字来源于 Panel Data（面板数据）——计量经济学中的多维数据。

2008 年，开发者 Wes McKinney 在需要一个高性能、灵活的数据分析工具时开始开发 pandas。

在 Pandas 之前，Python 主要用于数据整理和准备工作，对数据分析的贡献很小。Pandas 解决了这个问题。使用 Pandas，无论数据来源如何，我们都可以完成数据处理和分析中的五个典型步骤——加载、准备、操作、建模和分析。

Python 与 Pandas 一起被广泛应用于学术和商业领域，包括金融、经济、统计、分析等。

## Pandas 的主要特性

1.  快速高效的 `DataFrame` 对象，支持默认和自定义索引。

2.  用于从不同文件格式将数据加载到内存数据对象中的工具。

3.  数据对齐和缺失数据的集成处理。

4.  数据集的重塑和透视。

5.  大型数据集的基于标签的切片、索引和子集选择。

6.  可以从数据结构中删除或插入列。

7.  用于聚合和转换的分组数据。

8.  高性能的数据合并和连接。

9.  时间序列功能。

# 第 2 章：环境设置

标准的 Python 发行版不包含 Pandas 模块。一个轻量级的替代方案是使用流行的 Python 包安装器 `pip` 安装 `NumPy`。

```
pip install pandas
```

如果你安装 Anaconda Python 包，Pandas 将默认安装，如下所示 −

## Windows

1.  Anaconda（来自 `https://www.continuum.io`）是一个免费的 Python 发行版，包含 SciPy 栈。它也适用于 Linux 和 Mac。

2.  Canopy（`https://www.enthought.com/products/canopy/`）提供免费和商业发行版，包含完整的 SciPy 栈，适用于 Windows、Linux 和 Mac。

3.  Python (x,y) 是一个免费的 Python 发行版，包含 SciPy 栈和 Spyder IDE，适用于 Windows 操作系统。（可从 `http://python-xy.github.io/` 下载）

## Linux

使用各自 Linux 发行版的包管理器来安装 SciPy 栈中的一个或多个包。

### 对于 Ubuntu 用户

```
sudo apt-get install python-numpy python-scipy python-matplotlib ipython ipython notebook python-pandas python-sympy python-nose
```

### 对于 Fedora 用户

```
sudo yum install numpyscipy python-matplotlibipython python-pandas sympy python-nose atlas-devel
```

# 第 3 章：数据结构简介

Pandas 处理以下三种数据结构 −

1.  `Series`

2.  `DataFrame`

3.  `Panel`

这些数据结构建立在 `Numpy` 数组之上，这意味着它们速度很快。

## 维度与描述

理解这些数据结构的最佳方式是，高维数据结构是其低维数据结构的容器。例如，`DataFrame` 是 `Series` 的容器，`Panel` 是 `DataFrame` 的容器。

| 数据结构 | 维度 | 描述 |
| --- | --- | --- |
| `Series` | 1 | 一维带标签的同质数组，大小不可变。 |
| `Data Frames` | 2 | 通用的二维带标签、大小可变的表格结构，列可能具有异构类型。 |
| `Panel` | 3 | 通用的三维带标签、大小可变的数组。 |




构建和处理二维或更多维数组是一项繁琐的任务，用户在编写函数时需要考虑数据集的方向。但使用 Pandas 数据结构，可以减轻用户的思维负担。

例如，对于表格数据（`DataFrame`），思考索引（行）和列比思考轴 0 和轴 1 在语义上更有帮助。

## 可变性

所有 Pandas 数据结构都是值可变的（可以更改），除了 `Series` 之外，所有数据结构的大小也是可变的。`Series` 的大小是不可变的。

注意 − `DataFrame` 被广泛使用，是最重要的数据结构之一。`Panel` 的使用则少得多。

## Series

`Series` 是一个一维的、同质数据的类数组结构。例如，下面的 Series 是整数 10, 23, 56, … 的集合。

| 10 | 23 | 56 | 17 | 52 | 61 | 73 | 90 | 26 | 72 |

### 要点

1.  同质数据

2.  大小不可变

3.  数据值可变

## DataFrame

`DataFrame` 是一个二维的、异质数据的数组。例如，

| Name | Age | Gender | Rating |
| --- | --- | --- | --- |
| Steve | 32 | Male | 3.45 |
| Lia | 28 | Female | 4.6 |
| Vin | 45 | Male | 3.9 |
| Katie | 38 | Female | 2.78 |

该表表示一个组织销售团队的数据及其整体绩效评级。数据以行和列的形式表示。每一列代表一个属性，每一行代表一个人。

### 列的数据类型

四列的数据类型如下 −

| Column | Type |
| --- | --- |
| Name | String |
| Age | Integer |
| Gender | String |
| Rating | Float |

### 要点

1.  异质数据

2.  大小可变

3.  数据可变

## Panel

`Panel` 是一个三维的、异质数据的数据结构。在图形表示中很难表示 Panel。但 Panel 可以被描述为 `DataFrame` 的容器。

### 要点

1.  异质数据

2.  大小可变

3.  数据可变

# 第 4 章：Python Pandas - Series

`Series` 是一个一维的带标签的数组，能够保存任何类型的数据（整数、字符串、浮点数、Python 对象等）。轴标签统称为索引。

## pandas.Series

可以使用以下构造函数创建 `pandas.Series` −

```
pandas.Series( data, index, dtype, copy)
```

构造函数的参数如下 −

| Sr.No | Parameter & Description |
| --- | --- |
| 1 | `data` 数据可以采用多种形式，如 `ndarray`、列表、常量 |
| 2 | `index` 索引值必须是唯一的且可哈希的，长度与数据相同。如果未传递索引，则默认为 `np.arange(n)`。 |
| 3 | `dtype` dtype 用于数据类型。如果为 `None`，则将推断数据类型 |
| 4 | `copy` 复制数据。默认为 `False` |

可以使用各种输入创建 Series，例如 −

1.  数组

2.  字典

3.  标量值或常量

### 创建空 Series

可以创建的基本 Series 是空 Series。

### 示例

[在线演示](http://tpcg.io/gtANpp)

```python
#import the pandas library and aliasing as pd
import pandas as pd

s = pd.Series()

print s
```

其输出如下 −

```
Series([], dtype: float64)
```

### 从 ndarray 创建 Series

如果数据是 `ndarray`，则传递的索引必须具有相同的长度。如果未传递索引，则默认索引将是 `range(n)`，其中 `n` 是数组长度，即 `[0,1,2,3…. range(len(array))-1]`。

#### 示例 1

[在线演示](http://tpcg.io/FLrJSx)

```python
#import the pandas library and aliasing as pd
import pandas as pd
import numpy as np

data = np.array(['a','b','c','d'])
s = pd.Series(data)

print s
```

其输出如下 −

```
0   a
1   b
2   c
3   d
dtype: object
```

我们没有传递任何索引，因此默认情况下，它分配了从 0 到 `len(data)-1` 的索引，即 0 到 3。

#### 示例 2

[在线演示](http://tpcg.io/gAGm9R)

```python
#import the pandas library and aliasing as pd
import pandas as pd
import numpy as np

data = np.array(['a','b','c','d'])
s = pd.Series(data,index=[100,101,102,103])

print s
```

其输出如下 −

```
100  a
101  b
102  c
103  d
dtype: object
```

我们在这里传递了索引值。现在我们可以在输出中看到自定义的索引值。

### 从字典创建 Series

可以将 `dict` 作为输入传递，如果未指定索引，则字典键将按排序顺序用于构造索引。如果传递了索引，则将提取数据中与索引标签对应的值。

#### 示例 1

[在线演示](http://tpcg.io/AES3sj)

```python
#import the pandas library and aliasing as pd
import pandas as pd
import numpy as np

data =  {'a'  :  0.,  'b'  :  1.,  'c'  :  2.}
s = pd.Series(data)

print s
```

其输出如下 −

```
a 0.0
b 1.0
c 2.0
dtype: float64
```

注意 − 字典键用于构造索引。

#### 示例 2

[在线演示](http://tpcg.io/UYPfMz)

```python
#import the pandas library and aliasing as pd
import pandas as pd
import numpy as np

data =  {'a'  :  0.,  'b'  :  1.,  'c'  :  2.}
s = pd.Series(data,index=['b','c','d','a'])

print s
```

其输出如下 −

```
b 1.0
c 2.0
d NaN
a 0.0
dtype: float64
```

注意 − 索引顺序被保留，缺失的元素用 `NaN`（非数字）填充。

### 从标量创建 Series

如果数据是标量值，则必须提供索引。该值将被重复以匹配索引的长度。

[在线演示](http://tpcg.io/DAa5Bv)

```python
#import the pandas library and aliasing as pd
import pandas as pd
import numpy as np

s = pd.Series(5, index=[0,  1,  2,  3])

print s
```

其输出如下 −

```
0  5
1  5
2  5
3  5
dtype: int64
```

### 通过位置访问 Series 中的数据

Series 中的数据访问方式类似于 `ndarray`。

#### 示例 1

检索第一个元素。正如我们已经知道的，数组的计数从零开始，这意味着第一个元素存储在零位置，依此类推。

[在线演示](http://tpcg.io/0XykSB)

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve the first element
print s[0]
```

其输出如下 −

```
1
```

#### 示例 2

检索 Series 中的前三个元素。如果在前面插入 `:`，则将提取从该索引开始的所有项目。如果使用两个参数（中间用 `:` 分隔），则提取两个索引之间的项目（不包括停止索引）。

[在线演示](http://tpcg.io/RuNATH)

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve the first three element
print s[:3]
```

其输出如下 −

```
a  1
b  2
c  3
dtype: int64
```

### 示例 3

检索最后三个元素。

[在线演示](http://tpcg.io/wKa6WD)

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve the last three element
print s[-3:]
```

其输出如下 −

```
c  3
d  4
e  5
dtype: int64
```

### 使用标签（索引）检索数据

`Series` 类似于固定大小的 `dict`，你可以通过索引标签获取和设置值。

#### 示例 1

使用索引标签值检索单个元素。

[在线演示](http://tpcg.io/N7jQ50)

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve a single element
print s['a']
```

其输出如下 −

```
1
```

#### 示例 2

使用索引标签值列表检索多个元素。

[在线演示](http://tpcg.io/iVbMDT)

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve multiple elements
print s[['a','c','d']]
```

其输出如下 −

```
a  1
c  3
d  4
dtype: int64
```

### 示例 3

如果标签不存在，则会引发异常。

```python
import pandas as pd

s = pd.Series([1,2,3,4,5],index =  ['a','b','c','d','e'])

#retrieve multiple elements
print s['f']
```

其输出如下 −

```
…
KeyError: 'f'
```

# 第 5 章：DataFrame

`DataFrame` 是一个二维数据结构，即数据以表格形式在行和列中对齐。

## DataFrame 的特性

1.  列可能具有不同的类型

2.  大小 – 可变

3.  带标签的轴（行和列）

4.  可以对行和列执行算术运算

## 结构

假设我们正在创建一个包含学生数据的 DataFrame。



## pandas.DataFrame

![结构表](img/image_rsrc67U.jpg)

你可以将其视为一个 SQL 表格或电子表格数据表示。

## pandas.DataFrame

一个 `pandas.DataFrame` 可以使用以下构造函数创建：

`pandas.DataFrame(data, index, columns, dtype, copy)`

构造函数的参数如下：

| 序号 | 参数与描述 |
| :--- | :--- |
| 1 | `data`：`data` 接受多种形式，如 `ndarray`、`Series`、`map`、列表、字典、常量以及另一个 `DataFrame`。 |
| 2 | `index`：用于行标签。用于结果帧的 `Index` 是可选的。如果未传递索引，则默认为 `np.arange(n)`。 |
| 3 | `columns`：用于列标签。可选的默认语法是 `np.arange(n)`。这仅在未传递索引时成立。 |
| 4 | `dtype`：每列的数据类型。 |
| 5 | `copy`：此命令（或无论它是什么）用于复制数据，默认值为 `False`。 |

## 创建 DataFrame

一个 `pandas.DataFrame` 可以使用多种输入创建，例如：

1.  列表
2.  字典
3.  `Series`
4.  `Numpy ndarrays`
5.  另一个 `DataFrame`

在本章的后续部分，我们将看到如何使用这些输入创建 `DataFrame`。

### 创建空 DataFrame

可以创建的基本 `DataFrame` 是一个空的 `DataFrame`。

**示例**

[在线演示](http://tpcg.io/pYtdhG)

```python
#import the pandas library and aliasing as pd
import pandas as pd

df = pd.DataFrame()

print df
```

其输出如下：

```
Empty DataFrame
Columns: []
Index: []
```

### 从列表创建 DataFrame

可以使用单个列表或列表的列表创建 `DataFrame`。

**示例 1**

[在线演示](http://tpcg.io/cqMm2H)

```python
import pandas as pd

data =  [1,2,3,4,5]

df = pd.DataFrame(data)

print df
```

其输出如下：

```
   0
0  1
1  2
2  3
3  4
4  5
```

**示例 2**

[在线演示](http://tpcg.io/4O3Ab7)

```python
import pandas as pd

data =  [['Alex',10],['Bob',12],['Clarke',13]]

df = pd.DataFrame(data,columns=['Name','Age'])

print df
```

其输出如下：

```
    Name  Age
0   Alex   10
1    Bob   12
2  Clarke   13
```

**示例 3**

[在线演示](http://tpcg.io/9bLwXj)

```python
import pandas as pd

data =  [['Alex',10],['Bob',12],['Clarke',13]]

df = pd.DataFrame(data,columns=['Name','Age'],dtype=float)

print df
```

其输出如下：

```
    Name   Age
0   Alex  10.0
1    Bob  12.0
2  Clarke  13.0
```

**注意**：观察 `dtype` 参数将 `Age` 列的类型更改为浮点数。

### 从 ndarray/列表的字典创建 DataFrame

所有 `ndarray` 必须具有相同的长度。如果传递了 `index`，则 `index` 的长度应等于数组的长度。

如果未传递 `index`，则默认情况下，`index` 将是 `range(n)`，其中 `n` 是数组长度。

**示例 1**

[在线演示](http://tpcg.io/sWDCEY)

```python
import pandas as pd

data =  {'Name':['Tom',  'Jack',  'Steve',  'Ricky'],'Age':[28,34,29,42]}

df = pd.DataFrame(data)

print df
```

其输出如下：

```
   Age    Name
0   28     Tom
1   34    Jack
2   29   Steve
3   42   Ricky
```

**注意**：观察值 `0,1,2,3`。它们是使用函数 `range(n)` 分配给每个的默认索引。

**示例 2**

现在让我们使用数组创建一个带索引的 `DataFrame`。

[在线演示](http://tpcg.io/juJRE9)

```python
import pandas as pd

data =  {'Name':['Tom',  'Jack',  'Steve',  'Ricky'],'Age':[28,34,29,42]}

df = pd.DataFrame(data, index=['rank1','rank2','rank3','rank4'])

print df
```

其输出如下：

```
        Age    Name
rank1   28     Tom
rank2   34    Jack
rank3   29   Steve
rank4   42   Ricky
```

**注意**：观察 `index` 参数为每一行分配了一个索引。

### 从字典列表创建 DataFrame

可以将字典列表作为输入数据传递以创建 `DataFrame`。字典键默认用作列名。

**示例 1**

以下示例展示了如何通过传递字典列表来创建 `DataFrame`。

[在线演示](http://tpcg.io/PynkrD)

```python
import pandas as pd

data =  [{'a':  1,  'b':  2},{'a':  5,  'b':  10,  'c':  20}]

df = pd.DataFrame(data)

print df
```

其输出如下：

```
   a   b     c
0  1   2   NaN
1  5  10  20.0
```

**注意**：观察 `NaN`（非数字）被追加到缺失区域。

**示例 2**

以下示例展示了如何通过传递字典列表和行索引来创建 `DataFrame`。

[在线演示](http://tpcg.io/qRx0ic)

```python
import pandas as pd

data =  [{'a':  1,  'b':  2},{'a':  5,  'b':  10,  'c':  20}]

df = pd.DataFrame(data, index=['first',  'second'])

print df
```

其输出如下：

```
        a   b     c
first   1   2   NaN
second  5  10  20.0
```

**示例 3**

以下示例展示了如何使用字典列表、行索引和列索引创建 `DataFrame`。

[在线演示](http://tpcg.io/Biq25j)

```python
import pandas as pd

data =  [{'a':  1,  'b':  2},{'a':  5,  'b':  10,  'c':  20}]

#With two column indices, values same as dictionary keys
df1 = pd.DataFrame(data, index=['first',  'second'], columns=['a',  'b'])

#With two column indices with one index with other name
df2 = pd.DataFrame(data, index=['first',  'second'], columns=['a',  'b1'])

print df1
print df2
```

其输出如下：

```
#df1 output
        a   b
first   1   2
second  5  10

#df2 output
        a    b1
first   1   NaN
second  5   NaN
```

**注意**：观察 `df2` `DataFrame` 是使用与字典键不同的列索引创建的；因此，在相应位置追加了 `NaN`。而 `df1` 是使用与字典键相同的列索引创建的，因此没有追加 `NaN`。

### 从 Series 的字典创建 DataFrame

可以将 `Series` 的字典传递以形成 `DataFrame`。结果索引是所有传递的 `Series` 索引的并集。

**示例**

[在线演示](http://tpcg.io/yn5FTV)

```python
import pandas as pd

d =  {'one'  : pd.Series([1,  2,  3], index=['a',  'b',  'c']),
   'two'  : pd.Series([1,  2,  3,  4], index=['a',  'b',  'c',  'd'])}

df = pd.DataFrame(d)

print df
```

其输出如下：

```
   one  two
a  1.0    1
b  2.0    2
c  3.0    3
d  NaN    4
```

**注意**：观察对于 `Series` `one`，没有传递标签 `'d'`，但在结果中，对于 `d` 标签，追加了 `NaN`。

现在让我们通过示例来理解列的选择、添加和删除。

### 列选择

我们将通过从 `DataFrame` 中选择一列来理解这一点。

**示例**

[在线演示](http://tpcg.io/Rq2wBY)

```python
import pandas as pd

d =  {'one'  : pd.Series([1,  2,  3], index=['a',  'b',  'c']),
   'two'  : pd.Series([1,  2,  3,  4], index=['a',  'b',  'c',  'd'])}

df = pd.DataFrame(d)

print df ['one']
```

其输出如下：

```
a    1.0
b    2.0
c    3.0
d    NaN
Name: one, dtype: float64
```

### 列添加

我们将通过向现有数据框添加新列来理解这一点。

**示例**

[在线演示](http://tpcg.io/dPCFDX)

```python
import pandas as pd

d =  {'one'  : pd.Series([1,  2,  3], index=['a',  'b',  'c']),
   'two'  : pd.Series([1,  2,  3,  4], index=['a',  'b',  'c',  'd'])}

df = pd.DataFrame(d)

# Adding a new column to an existing DataFrame object with column label by passing new series
print  ("Adding a new column by passing as Series:")
df['three']=pd.Series([10,20,30],index=['a','b','c'])
print df

print  ("Adding a new column using the existing columns in DataFrame:")
df['four']=df['one']+df['three']
print df
```

其输出如下：

```
Adding a new column by passing as Series:
   one  two  three
a  1.0    1   10.0
b  2.0    2   20.0
c  3.0    3   30.0
d  NaN    4    NaN

Adding a new column using the existing columns in DataFrame:
   one  two  three  four
a  1.0    1   10.0  11.0
b  2.0    2   20.0  22.0
c  3.0    3   30.0  33.0
d  NaN    4    NaN   NaN
```

### 列删除

列可以被删除或弹出；让我们举一个例子来理解如何操作。

**示例**

[在线演示](http://tpcg.io/tHyPQW)

```python
# Using the previous DataFrame, we will delete a column
# using del function
import pandas as pd

d =  {'one'  : pd.Series([1,  2,  3], index=['a',  'b',  'c']),
   'two'  : pd.Series([1,  2,  3,  4], index=['a',  'b',  'c',  'd'])}
```



# 行的选择、添加与删除

现在，我们将通过示例来理解行的选择、添加和删除。让我们从选择的概念开始。

## 按标签选择

可以通过将行标签传递给 `loc` 函数来选择行。

[在线演示](http://tpcg.io/FYCqj5)

```python
import pandas as pd

d = {'one': pd.Series([1, 2, 3], index=['a', 'b', 'c']),
     'two': pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])}

df = pd.DataFrame(d)

print df.loc['b']
```

其输出如下 −

```
one 2.0
two 2.0
Name: b, dtype: float64
```

结果是一个以 DataFrame 列名为标签的 Series。并且，该 Series 的 `Name` 是用于检索它的标签。

## 按整数位置选择

可以通过将整数位置传递给 `iloc` 函数来选择行。

[在线演示](http://tpcg.io/lA7zea)

```python
import pandas as pd

d = {'one': pd.Series([1, 2, 3], index=['a', 'b', 'c']),
     'two': pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])}

df = pd.DataFrame(d)

print df.iloc[2]
```

其输出如下 −

```
one   3.0
two   3.0
Name: c, dtype: float64
```

## 切片行

可以使用 ` : ` 运算符选择多行。

[在线演示](http://tpcg.io/iNZZv6)

```python
import pandas as pd

d = {'one': pd.Series([1, 2, 3], index=['a', 'b', 'c']),
     'two': pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])}

df = pd.DataFrame(d)

print df[2:4]
```

其输出如下 −

```
one  two
c  3.0    3
d  NaN    4
```

## 添加行

使用 `append` 函数向 DataFrame 添加新行。此函数会将行追加到末尾。

[在线演示](http://tpcg.io/8zJwv2)

```python
import pandas as pd

df = pd.DataFrame([[1, 2], [3, 4]], columns=['a', 'b'])
df2 = pd.DataFrame([[5, 6], [7, 8]], columns=['a', 'b'])

df = df.append(df2)

print df
```

其输出如下 −

```
a  b
0  1  2
1  3  4
0  5  6
1  7  8
```

## 删除行

使用索引标签从 DataFrame 中删除或丢弃行。如果标签重复，则会删除多行。

如果你观察上面的例子，标签是重复的。让我们删除一个标签，看看会有多少行被删除。

[在线演示](http://tpcg.io/Eq7pwq)

```python
import pandas as pd

df = pd.DataFrame([[1, 2], [3, 4]], columns=['a', 'b'])
df2 = pd.DataFrame([[5, 6], [7, 8]], columns=['a', 'b'])

df = df.append(df2)

# 删除标签为 0 的行
df = df.drop(0)

print df
```

其输出如下 −

```
a b
1 3 4
1 7 8
```

在上面的例子中，删除了两行，因为这两行都包含相同的标签 0。

# 第 6 章：Panel

Panel 是一个三维的数据容器。术语 Panel 数据源自计量经济学，并且部分负责了 pandas 这个名字的由来 − pan(el)-da(ta)-s。

三个轴的名称旨在为描述涉及 Panel 数据的操作提供一些语义含义。它们是 −

1.  `items` − 轴 0，每个 item 对应一个包含在其中的 DataFrame。
2.  `major_axis` − 轴 1，它是每个 DataFrame 的索引（行）。
3.  `minor_axis` − 轴 2，它是每个 DataFrame 的列。

## `pandas.Panel()`

可以使用以下构造函数创建 Panel −

`pandas.Panel(data, items, major_axis, minor_axis, dtype, copy)`

构造函数的参数如下 −

| 参数 | 描述 |
| --- | --- |
| `data` | 数据接受多种形式，如 `ndarray`、`series`、`map`、`lists`、`dict`、常量以及另一个 `DataFrame` |
| `items` | `axis=0` |
| `major_axis` | `axis=1` |
| `minor_axis` | `axis=2` |
| `dtype` | 每列的数据类型 |
| `copy` | 复制数据。默认为 false |

## 创建 Panel

可以使用多种方式创建 Panel，例如 −

*   从 `ndarrays` 创建
*   从 `DataFrame` 的 `dict` 创建

### 从 3D `ndarray` 创建

[在线演示](http://tpcg.io/joQRq9)

```python
# 创建一个空的 panel
import pandas as pd
import numpy as np

data = np.random.rand(2,4,5)
p = pd.Panel(data)

print p
```

其输出如下 −

```
<class 'pandas.core.panel.Panel'>
Dimensions: 2 (items) x 4 (major_axis) x 5 (minor_axis)
Items axis: 0 to 1
Major_axis axis: 0 to 3
Minor_axis axis: 0 to 4
```

注意 − 观察空 panel 和上面 panel 的维度，所有对象都是不同的。

### 从 `DataFrame` 对象的 `dict` 创建

[在线演示](http://tpcg.io/2lC1h3)

```python
# 创建一个空的 panel
import pandas as pd
import numpy as np

data = {'Item1': pd.DataFrame(np.random.randn(4, 3)),
        'Item2': pd.DataFrame(np.random.randn(4, 2))}

p = pd.Panel(data)

print p
```

其输出如下 −

```
Dimensions: 2 (items) x 4 (major_axis) x 3 (minor_axis)
Items axis: Item1 to Item2
Major_axis axis: 0 to 3
Minor_axis axis: 0 to 2
```

## 创建空 Panel

可以使用 `Panel` 构造函数创建一个空的 panel，如下所示 −

[在线演示](http://tpcg.io/6IoJuL)

```python
# 创建一个空的 panel
import pandas as pd

p = pd.Panel()

print p
```

其输出如下 −

```
<class 'pandas.core.panel.Panel'>
Dimensions: 0 (items) x 0 (major_axis) x 0 (minor_axis)
Items axis: None
Major_axis axis: None
Minor_axis axis: None
```

## 从 Panel 中选择数据

使用以下方式从 panel 中选择数据 −

1.  `Items`
2.  `Major_axis`
3.  `Minor_axis`

### 使用 `Items`

[在线演示](http://tpcg.io/c7pygU)

```python
# 创建一个空的 panel
import pandas as pd
import numpy as np

data = {'Item1': pd.DataFrame(np.random.randn(4, 3)),
        'Item2': pd.DataFrame(np.random.randn(4, 2))}

p = pd.Panel(data)

print p['Item1']
```

其输出如下 −

```
          0          1          2
0  0.488224  -0.128637   0.930817
1  0.417497   0.896681   0.576657
2 -2.775266   0.571668   0.290082
3 -0.400538  -0.144234   1.110535
```

我们有两个 items，并且我们检索了 item1。结果是一个有 4 行 3 列的 `DataFrame`，它们分别是 `Major_axis` 和 `Minor_axis` 维度。

### 使用 `major_axis`

可以使用方法 `panel.major_xs(index)` 访问数据。

[在线演示](http://tpcg.io/E7C5s4)

```python
# 创建一个空的 panel
import pandas as pd
import numpy as np

data = {'Item1': pd.DataFrame(np.random.randn(4, 3)),
        'Item2': pd.DataFrame(np.random.randn(4, 2))}

p = pd.Panel(data)

print p.major_xs(1)
```

其输出如下 −

```
      Item1       Item2
0  0.417497    0.748412
1  0.896681   -0.557322
2  0.576657         NaN
```

### 使用 `minor_axis`

可以使用方法 `panel.minor_xs(index)` 访问数据。

[在线演示](http://tpcg.io/wj53EO)

```python
# 创建一个空的 panel
import pandas as pd
import numpy as np

data = {'Item1': pd.DataFrame(np.random.randn(4, 3)),
        'Item2': pd.DataFrame(np.random.randn(4, 2))}

p = pd.Panel(data)

print p.minor_xs(1)
```

其输出如下 −

```
      Item1       Item2
0  -0.128637   -1.047032
1   0.896681   -0.557322
2   0.571668    0.431953
3  -0.144234    1.302466
```

注意 − 观察维度的变化。

# 第 7 章：基本功能

到目前为止，我们已经学习了三种 Pandas 数据结构以及如何创建它们。我们将主要关注 `DataFrame` 对象，因为它在实时数据处理中的重要性，同时也会讨论一些其他的数据结构。

## Series 基本功能

| 序号 | 属性或方法及描述 |
| --- | --- |
| 1 | `axes` 返回行轴标签的列表 |
| 2 | `dtype` 返回对象的 dtype。 |
| 3 | `empty` 如果 Series 为空，则返回 `True`。 |
| 4 | `ndim` 返回底层数据的维度数，根据定义为 1。 |



# Pandas Series 与 DataFrame 基础功能

## Series 属性

| 序号 | 属性或方法 | 描述 |
| :--- | :--- | :--- |
| 5 | `size` | 返回底层数据中的元素数量。 |
| 6 | `values` | 将 Series 作为 ndarray 返回。 |
| 7 | `head()` | 返回前 n 行。 |
| 8 | `tail()` | 返回后 n 行。 |

现在，让我们创建一个 Series 并查看上述所有表格化的属性操作。

### 示例

[在线演示](http://tpcg.io/m653mZ)

```python
import pandas as pd
import numpy as np

# 创建一个包含 100 个随机数的 Series
s = pd.Series(np.random.randn(4))
print(s)
```

其输出如下：

```
0   0.967853
1  -0.148368
2  -1.395906
3  -1.758394
dtype: float64
```

### `axes`

返回 Series 的标签列表。

[在线演示](http://tpcg.io/zhvOdD)

```python
import pandas as pd
import numpy as np

# 创建一个包含 100 个随机数的 Series
s = pd.Series(np.random.randn(4))
print("The axes are:")
print(s.axes)
```

其输出如下：

```
The axes are:
[RangeIndex(start=0, stop=4, step=1)]
```

上述结果是 0 到 5 的值列表的紧凑格式，即 `[0,1,2,3,4]`。

### `empty`

返回一个布尔值，表示对象是否为空。`True` 表示对象为空。

[在线演示](http://tpcg.io/o0C9rU)

```python
import pandas as pd
import numpy as np

# 创建一个包含 100 个随机数的 Series
s = pd.Series(np.random.randn(4))
print("Is the Object empty?")
print(s.empty)
```

其输出如下：

```
Is the Object empty?
False
```

### `ndim`

返回对象的维度数。根据定义，Series 是一维数据结构，因此它返回 1。

[在线演示](http://tpcg.io/dWB0Vq)

```python
import pandas as pd
import numpy as np

# 创建一个包含 4 个随机数的 Series
s = pd.Series(np.random.randn(4))
print(s)
print("The dimensions of the object:")
print(s.ndim)
```

其输出如下：

```
0   0.175898
1   0.166197
2  -0.609712
3  -1.377000
dtype: float64
The dimensions of the object:
1
```

### `size`

返回 Series 的大小（长度）。

[在线演示](http://tpcg.io/SXZuZm)

```python
import pandas as pd
import numpy as np

# 创建一个包含 4 个随机数的 Series
s = pd.Series(np.random.randn(2))
print(s)
print("The size of the object:")
print(s.size)
```

其输出如下：

```
0   3.078058
1  -1.207803
dtype: float64
The size of the object:
2
```

### `values`

将 Series 中的实际数据作为数组返回。

[在线演示](http://tpcg.io/eodLiV)

```python
import pandas as pd
import numpy as np

# 创建一个包含 4 个随机数的 Series
s = pd.Series(np.random.randn(4))
print(s)
print("The actual data series is:")
print(s.values)
```

其输出如下：

```
0   1.787373
1  -0.605159
2   0.180477
3  -0.140922
dtype: float64
The actual data series is:
[ 1.78737302 -0.60515881  0.18047664 -0.1409218 ]
```

### `head()` 与 `tail()`

要查看 Series 或 DataFrame 对象的小样本，请使用 `head()` 和 `tail()` 方法。

`head()` 返回前 n 行（观察索引值）。默认显示的元素数量为五，但您可以传递一个自定义数字。

[在线演示](http://tpcg.io/AIT1Hj)

```python
import pandas as pd
import numpy as np

# 创建一个包含 4 个随机数的 Series
s = pd.Series(np.random.randn(4))
print("The original series is:")
print(s)
print("The first two rows of the data series:")
print(s.head(2))
```

其输出如下：

```
The original series is:
0   0.720876
1  -0.765898
2   0.479221
3  -0.139547
dtype: float64
The first two rows of the data series:
0   0.720876
1  -0.765898
dtype: float64
```

`tail()` 返回后 n 行（观察索引值）。默认显示的元素数量为五，但您可以传递一个自定义数字。

[在线演示](http://tpcg.io/k7mIKS)

```python
import pandas as pd
import numpy as np

# 创建一个包含 4 个随机数的 Series
s = pd.Series(np.random.randn(4))
print("The original series is:")
print(s)
print("The last two rows of the data series:")
print(s.tail(2))
```

其输出如下：

```
The original series is:
0 -0.655091
1 -0.881407
2 -0.608592
3 -2.341413
dtype: float64
The last two rows of the data series:
2 -0.608592
3 -2.341413
dtype: float64
```

## DataFrame 基础功能

现在让我们了解什么是 DataFrame 基础功能。下表列出了有助于 DataFrame 基础功能的重要属性或方法。

| 序号 | 属性或方法 | 描述 |
| :--- | :--- | :--- |
| 1 | `T` | 转置行和列。 |
| 2 | `axes` | 返回一个列表，其中仅包含行轴标签和列轴标签。 |
| 3 | `dtypes` | 返回此对象中的数据类型。 |
| 4 | `empty` | 如果 NDFrame 完全为空 [无项目]；如果任何轴的长度为 0，则为 `True`。 |
| 5 | `ndim` | 轴数 / 数组维度。 |
| 6 | `shape` | 返回表示 DataFrame 维度的元组。 |
| 7 | `size` | NDFrame 中的元素数量。 |
| 8 | `values` | NDFrame 的 Numpy 表示。 |
| 9 | `head()` | 返回前 n 行。 |
| 10 | `tail()` | 返回后 n 行。 |

现在，让我们创建一个 DataFrame 并查看上述所有属性如何操作。

### 示例

[在线演示](http://tpcg.io/4CANHN)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)
print("Our data series is:")
print(df)
```

其输出如下：

```
Our data series is:
   Age    Name  Rating
0   25     Tom    4.23
1   26   James    3.24
2   25   Ricky    3.98
3   23     Vin    2.56
4   30   Steve    3.20
5   29   Smith    4.60
6   23    Jack    3.80
```

### `T`（转置）

返回 DataFrame 的转置。行和列将互换。

[在线演示](http://tpcg.io/1OW286)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)
print("The transpose of the data series is:")
print(df.T)
```

其输出如下：

```
The transpose of the data series is:
            0     1      2     3      4      5      6
Age        25    26     25    23     30     29     23
Name      Tom  James  Ricky   Vin  Steve  Smith   Jack
Rating   4.23   3.24   3.98  2.56    3.2    4.6    3.8
```

### `axes`

返回行轴标签和列轴标签的列表。

[在线演示](http://tpcg.io/IrADKg)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)
print("Row axis labels and column axis labels are:")
print(df.axes)
```

其输出如下：

```
Row axis labels and column axis labels are:
[RangeIndex(start=0, stop=7, step=1), Index(['Age', 'Name', 'Rating'], dtype='object')]
```

### `dtypes`

返回每列的数据类型。

[在线演示](http://tpcg.io/9DHSRj)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)
print("The data types of each column are:")
print(df.dtypes)
```

其输出如下：

```
The data types of each column are:
Age       int64
Name     object
Rating  float64
dtype: object
```

### `empty`

返回一个布尔值，表示对象是否为空；`True` 表示对象为空。

[在线演示](http://tpcg.io/AhYFfF)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)
print("Is the object empty?")
```



# DataFrame 属性与方法

## 基本属性

### empty

`print df.empty`

其输出如下：

是否为空对象？

`False`

### ndim

返回对象的维度数。根据定义，`DataFrame` 是一个二维对象。

[在线演示](http://tpcg.io/jM8CLd)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our object is:")
print df

print("The dimension of the object is:")
print df.ndim
```

其输出如下：

```
Our object is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The dimension of the object is:
2
```

### shape

返回一个表示 `DataFrame` 维度的元组。元组 `(a,b)`，其中 `a` 表示行数，`b` 表示列数。

[在线演示](http://tpcg.io/B8cy5N)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our object is:")
print df

print("The shape of the object is:")
print df.shape
```

其输出如下：

```
Our object is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The shape of the object is:
(7, 3)
```

### size

返回 `DataFrame` 中的元素数量。

[在线演示](http://tpcg.io/PUhFAn)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our object is:")
print df

print("The total number of elements in our object is:")
print df.size
```

其输出如下：

```
Our object is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The total number of elements in our object is:
21
```

### values

以 `NDarray` 形式返回 `DataFrame` 中的实际数据。

[在线演示](http://tpcg.io/8gD3wH)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our object is:")
print df

print("The actual data in our data frame is:")
print df.values
```

其输出如下：

```
Our object is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The actual data in our data frame is:
[[25 'Tom' 4.23]
 [26 'James' 3.24]
 [25 'Ricky' 3.98]
 [23 'Vin' 2.56]
 [30 'Steve' 3.2]
 [29 'Smith' 4.6]
 [23 'Jack' 3.8]]
```

## Head & Tail

要查看 `DataFrame` 对象的小样本，请使用 `head()` 和 `tail()` 方法。`head()` 返回前 n 行（观察索引值）。默认显示的元素数量为五，但您可以传递自定义数量。

[在线演示](http://tpcg.io/510KTX)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our data frame is:")
print df

print("The first two rows of the data frame is:")
print df.head(2)
```

其输出如下：

```
Our data frame is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The first two rows of the data frame is:
   Age   Name   Rating
0   25    Tom    4.23
1   26  James    3.24
```

`tail()` 返回最后 n 行（观察索引值）。默认显示的元素数量为五，但您可以传递自定义数量。

[在线演示](http://tpcg.io/8NjD8r)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack']),
     'Age': pd.Series([25,26,25,23,30,29,23]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print("Our data frame is:")
print df

print("The last two rows of the data frame is:")
print df.tail(2)
```

其输出如下：

```
Our data frame is:
   Age    Name     Rating
0   25     Tom      4.23
1   26     James    3.24
2   25     Ricky    3.98
3   23     Vin      2.56
4   30     Steve    3.20
5   29     Smith    4.60
6   23     Jack     3.80

The last two rows of the data frame is:
   Age   Name  Rating
5   29  Smith    4.60
6   23   Jack    3.80
```

# 第 8 章：描述性统计

大量方法共同计算 `DataFrame` 上的描述性统计信息和其他相关操作。其中大多数是聚合函数，如 `sum()`、`mean()`，但有些方法（如 `sumsum()`）会产生相同大小的对象。一般来说，这些方法接受一个轴参数，就像 `ndarray.{sum, std, ...}` 一样，但轴可以通过名称或整数指定。

1.  `DataFrame` − “index” (`axis=0`，默认)，“columns” (`axis=1`)

让我们创建一个 `DataFrame`，并在本章中使用此对象进行所有操作。

### 示例

[在线演示](http://tpcg.io/mxUPOg)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack',
                        'Lee','David','Gasper','Betina','Andres']),
     'Age': pd.Series([25,26,25,23,30,29,23,34,40,30,51,46]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8,3.78,2.98,4.80,4.10,3.65])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print df
```

其输出如下：

```
   Age    Name  Rating
0    25     Tom    4.23
1    26   James    3.24
2    25   Ricky    3.98
3    23     Vin    2.56
4    30   Steve    3.20
5    29   Smith    4.60
6    23    Jack    3.80
7    34     Lee    3.78
8    40   David    2.98
9    30  Gasper    4.80
10   51  Betina    4.10
11   46  Andres    3.65
```

### sum()

返回请求轴的值的总和。默认情况下，轴是索引 (`axis=0`)。

[在线演示](http://tpcg.io/6i87U7)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack',
                        'Lee','David','Gasper','Betina','Andres']),
     'Age': pd.Series([25,26,25,23,30,29,23,34,40,30,51,46]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8,3.78,2.98,4.80,4.10,3.65])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print df.sum()
```

其输出如下：

```
Age                                             382
Name     TomJamesRickyVinSteveSmithJackLeeDavidGasperBe...
Rating                                        44.92
dtype: object
```

每个单独的列被单独相加（字符串被追加）。

### axis=1

此语法将产生如下所示的输出。

[在线演示](http://tpcg.io/ZKpldf)

```python
import pandas as pd
import numpy as np

# 创建一个 Series 字典
d = {'Name': pd.Series(['Tom','James','Ricky','Vin','Steve','Smith','Jack',
                        'Lee','David','Gasper','Betina','Andres']),
     'Age': pd.Series([25,26,25,23,30,29,23,34,40,30,51,46]),
     'Rating': pd.Series([4.23,3.24,3.98,2.56,3.20,4.6,3.8,3.78,2.98,4.80,4.10,3.65])}

# 创建一个 DataFrame
df = pd.DataFrame(d)

print df.sum(axis=1)
```



# Pandas 描述性统计与函数应用

## 描述性统计

### `sum()` 函数

`sum()` 函数返回数值列的总和。

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.sum(1))
```

其输出如下：

```
0     29.23
1     29.24
2     28.98
3     25.56
4     33.20
5     33.60
6     26.80
7     37.78
8     42.98
9     34.80
10    55.10
11    49.65
dtype: float64
```

### `mean()` 函数

`mean()` 函数返回平均值。

[在线演示](http://tpcg.io/8OBdwn)

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.mean())
```

其输出如下：

```
Age       31.833333
Rating     3.743333
dtype: float64
```

### `std()` 函数

`std()` 函数返回数值列的贝塞尔标准差。

[在线演示](http://tpcg.io/fdzqaQ)

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.std())
```

其输出如下：

```
Age       9.232682
Rating    0.661628
dtype: float64
```

## 函数与描述

让我们来了解 Python Pandas 中描述性统计下的函数。下表列出了重要的函数：

| 序号 | 函数 | 描述 |
| :--- | :--- | :--- |
| 1 | `count()` | 非空观测值的数量 |
| 2 | `sum()` | 值的总和 |
| 3 | `mean()` | 值的平均值 |
| 4 | `median()` | 值的中位数 |
| 5 | `mode()` | 值的众数 |
| 6 | `std()` | 值的标准差 |
| 7 | `min()` | 最小值 |
| 8 | `max()` | 最大值 |
| 9 | `abs()` | 绝对值 |
| 10 | `prod()` | 值的乘积 |
| 11 | `cumsum()` | 累积和 |
| 12 | `cumprod()` | 累积乘积 |

**注意**：由于 `DataFrame` 是异构数据结构，通用操作并非适用于所有函数。

1.  像 `sum()`、`cumsum()` 这样的函数可以处理数值和字符（或字符串）数据元素而不会出错。尽管在实践中，字符聚合通常不被使用，但这些函数不会抛出任何异常。
2.  像 `abs()`、`cumprod()` 这样的函数在 `DataFrame` 包含字符或字符串数据时会抛出异常，因为无法执行此类操作。

## 数据汇总

`describe()` 函数计算 `DataFrame` 列的统计摘要。

[在线演示](http://tpcg.io/ZBh8TV)

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.describe())
```

其输出如下：

```
             Age     Rating
count  12.000000  12.000000
mean   31.833333   3.743333
std     9.232682   0.661628
min    23.000000   2.560000
25%    25.000000   3.230000
50%    29.500000   3.790000
75%    35.500000   4.132500
max    51.000000   4.800000
```

此函数给出均值、标准差和四分位距（IQR）值。并且，该函数排除字符列，仅提供数值列的摘要。`include` 参数用于传递关于需要考虑哪些列进行汇总的必要信息。它接受一个值列表；默认值为 `'number'`。

1.  `object` - 汇总字符串列
2.  `number` - 汇总数值列
3.  `all` - 汇总所有列（不应将其作为列表值传递）

现在，在程序中使用以下语句并检查输出：

[在线演示](http://tpcg.io/jwRaST)

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.describe(include=['object']))
```

其输出如下：

```
        Name
count     12
unique    12
top     Ricky
freq       1
```

现在，使用以下语句并检查输出：

[在线演示](http://tpcg.io/xT1DSD)

```python
import pandas as pd
import numpy as np

# Create a Dictionary of series
d = {'Name': pd.Series(['Tom', 'James', 'Ricky', 'Vin', 'Steve', 'Smith', 'Jack',
                        'Lee', 'David', 'Gasper', 'Betina', 'Andres']),
     'Age': pd.Series([25, 26, 25, 23, 30, 29, 23, 34, 40, 30, 51, 46]),
     'Rating': pd.Series([4.23, 3.24, 3.98, 2.56, 3.20, 4.6, 3.8, 3.78, 2.98, 4.80, 4.10, 3.65])
}

# Create a DataFrame
df = pd.DataFrame(d)

print(df.describe(include='all'))
```

其输出如下：

```
              Age       Name     Rating
count   12.000000         12  12.000000
unique        NaN         12        NaN
top           NaN      Ricky        NaN
freq          NaN          1        NaN
mean    31.833333        NaN   3.743333
std      9.232682        NaN   0.661628
min     23.000000        NaN   2.560000
25%     25.000000        NaN   3.230000
50%     29.500000        NaN   3.790000
75%     35.500000        NaN   4.132500
max     51.000000        NaN   4.800000
```

## 第 9 章：函数应用

要将您自己的或另一个库的函数应用于 Pandas 对象，您应该了解三个重要的方法。下面将讨论这些方法。使用哪种合适的方法取决于您的函数是期望在完整的 `DataFrame` 上操作，还是按行或列操作，或是逐元素操作。

1.  表级函数应用：`pipe()`
2.  行或列级函数应用：`apply()`
3.  逐元素函数应用：`applymap()`

### 表级函数应用

可以通过传递函数和适当数量的参数作为 `pipe` 参数来执行自定义操作。因此，操作是在整个 `DataFrame` 上执行的。

例如，向 `DataFrame` 中的所有元素添加一个值 2。那么，

`adder` 函数

`adder` 函数将两个数值作为参数相加并返回总和。

```python
def adder(ele1, ele2):
    return ele1 + ele2
```

我们现在将使用自定义函数在 `DataFrame` 上执行操作。

```python
df = pd.DataFrame(np.random.randn(5, 3), columns=['col1', 'col2', 'col3'])
df.pipe(adder, 2)
```

让我们看看完整的程序：

[在线演示](http://tpcg.io/PxtAxb)

```python
import pandas as pd
import numpy as np

def adder(ele1, ele2):
    return ele1 + ele2

df = pd.DataFrame(np.random.randn(5, 3), columns=['col1', 'col2', 'col3'])
df.pipe(adder, 2)

print(df.apply(np.mean))
```

其输出如下：

```
       col1       col2       col3
0  2.176704   2.219691   1.509360
1  2.222378   2.422167   3.953921
2  2.241096   1.135424   2.696432
3  2.355763   0.376672   1.182570
4  2.308743   2.714767   2.130288
```

### 行或列级函数应用

可以使用 `apply()` 方法沿 `DataFrame` 或 `Panel` 的轴应用任意函数，该方法与描述性统计方法一样，接受一个可选的 `axis` 参数。默认情况下，操作按列执行，将每列视为类数组。

**示例 1**

[在线演示](http://tpcg.io/8w3cnj)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), columns=['col1', 'col2', 'col3'])
df.apply(np.mean)

print(df.apply(np.mean))
```

其输出如下：

```
col1   -0.288022
col2    1.044839
col3   -0.187009
dtype: float64
```

通过传递 `axis` 参数，可以按行执行操作。

**示例 2**

[在线演示](http://tpcg.io/ipKm63)

```python
import pandas as pd
```



# 第 10 章：重新索引

重新索引会更改 DataFrame 的行标签和列标签。重新索引意味着使数据符合特定轴上给定的标签集。

通过索引可以完成多种操作，例如 −

1.  重新排列现有数据以匹配新的标签集。
2.  在标签位置插入缺失值（NA）标记，这些位置原本没有该标签的数据。

### 示例

[在线演示](http://tpcg.io/0OG48J)

```python
import pandas as pd
import numpy as np

N=20
df = pd.DataFrame({
   'A': pd.date_range(start='2016-01-01',periods=N,freq='D'),
   'x': np.linspace(0,stop=N-1,num=N),
   'y': np.random.rand(N),
   'C': np.random.choice(['Low','Medium','High'],N).tolist(),
   'D': np.random.normal(100,  10, size=(N)).tolist()
})

#reindex the DataFrame
df_reindexed = df.reindex(index=[0,2,5], columns=['A',  'C',  'B'])
print df_reindexed
```

其输出如下 −

```
          A     C   B
0 2016-01-01   Low NaN
2 2016-01-03  High NaN
5 2016-01-06   Low NaN
```

## 重新索引以与其他对象对齐

你可能希望获取一个对象并重新索引其轴，使其标签与另一个对象相同。请考虑以下示例以理解这一点。

### 示例

[在线演示](http://tpcg.io/ZCZkA3)

```python
import pandas as pd
import numpy as np

df1 = pd.DataFrame(np.random.randn(10,3),columns=['col1','col2','col3'])
df2 = pd.DataFrame(np.random.randn(7,3),columns=['col1','col2','col3'])
df1 = df1.reindex_like(df2)
print df1
```

其输出如下 −

```
       col1      col2      col3
0 -2.467652 -1.211687 -0.391761
1 -0.287396  0.522350  0.562512
2 -0.255409 -0.483250  1.866258
3 -1.150467 -0.646493 -0.222462
4  0.152768 -2.056643  1.877233
5 -1.155997  1.528719 -1.343719
6 -1.015606 -1.245936 -0.295275
```

**注意** − 这里，`df1` DataFrame 被修改并重新索引，使其与`df2`相同。列名必须匹配，否则整个列标签将被添加为 NAN。

## 重新索引时填充

`reindex()`接受一个可选参数`method`，它是一个填充方法，其值如下 −

1.  `pad/ffill` − 向前填充值
2.  `bfill/backfill` − 向后填充值
3.  `nearest` − 从最近的索引值填充

### 示例

[在线演示](http://tpcg.io/AZVdTh)

```python
import pandas as pd
import numpy as np

df1 = pd.DataFrame(np.random.randn(6,3),columns=['col1','col2','col3'])
df2 = pd.DataFrame(np.random.randn(2,3),columns=['col1','col2','col3'])

# Padding NAN's
print df2.reindex_like(df1)

# Now Fill the NAN's with preceding Values
print  ("Data Frame with Forward Fill:")
print df2.reindex_like(df1,method='ffill')
```

其输出如下 −

```
       col1      col2      col3
0  1.311620 -0.707176  0.599863
1 -0.423455 -0.700265  1.133371
2       NaN       NaN       NaN
3       NaN       NaN       NaN
4       NaN       NaN       NaN
5       NaN       NaN       NaN

Data Frame with Forward Fill:
       col1      col2      col3
0  1.311620 -0.707176  0.599863
1 -0.423455 -0.700265  1.133371
2 -0.423455 -0.700265  1.133371
3 -0.423455 -0.700265  1.133371
4 -0.423455 -0.700265  1.133371
5 -0.423455 -0.700265  1.133371
```

**注意** − 最后四行被填充了。

## 重新索引时填充的限制

`limit`参数在重新索引时提供了对填充的额外控制。Limit 指定了连续匹配的最大次数。让我们考虑以下示例以理解这一点 −

### 示例

[在线演示](http://tpcg.io/tbRhpJ)

```python
import pandas as pd
import numpy as np

df1 = pd.DataFrame(np.random.randn(6,3),columns=['col1','col2','col3'])
df2 = pd.DataFrame(np.random.randn(2,3),columns=['col1','col2','col3'])

# Padding NAN's
print df2.reindex_like(df1)

# Now Fill the NAN's with preceding Values
print  ("Data Frame with Forward Fill limiting to 1:")
print df2.reindex_like(df1,method='ffill',limit=1)
```

其输出如下 −

```
       col1      col2      col3
0  0.247784  2.128727  0.702576
1 -0.055713 -0.021732 -0.174577
2       NaN       NaN       NaN
3       NaN       NaN       NaN
4       NaN       NaN       NaN
5       NaN       NaN       NaN

Data Frame with Forward Fill limiting to 1:
       col1      col2      col3
0  0.247784  2.128727  0.702576
1 -0.055713 -0.021732 -0.174577
2 -0.055713 -0.021732 -0.174577
3       NaN       NaN       NaN
4       NaN       NaN       NaN
5       NaN       NaN       NaN
```

**注意** − 注意，只有第 7 行被第 6 行填充了。然后，其余行保持原样。

## 重命名

`rename()`方法允许你根据某个映射（字典或 Series）或任意函数重新标记轴。

让我们考虑以下示例来理解这一点 −

[在线演示](http://tpcg.io/ydH8P5)

```python
import pandas as pd
import numpy as np

df1 = pd.DataFrame(np.random.randn(6,3),columns=['col1','col2','col3'])
print df1

print  ("After renaming the rows and columns:")
print df1.rename(columns={'col1'  :  'c1',  'col2'  :  'c2'},
index =  {0  :  'apple',  1  :  'banana',  2  :  'durian'})
```

其输出如下 −

```
       col1      col2      col3
0  0.486791  0.105759  1.540122
1 -0.990237  1.007885 -0.217896
2 -0.483855 -1.645027 -1.194113
3 -0.122316  0.566277 -0.366028
4 -0.231524 -0.721172 -0.112007
5  0.438810  0.000225  0.435479

After renaming the rows and columns:
          c1        c2      col3
apple   0.486791  0.105759  1.540122
banana -0.990237  1.007885 -0.217896
durian -0.483855 -1.645027 -1.194113
3      -0.122316  0.566277 -0.366028
4      -0.231524 -0.721172 -0.112007
5       0.438810  0.000225  0.435479
```

`rename()`方法提供了一个`inplace`命名参数，默认为`False`，它会复制底层数据。传入`inplace=True`以就地重命名数据。

# 第 11 章：迭代

对 Pandas 对象进行基本迭代的行为取决于类型。当迭代 Series 时，它被视为类似数组，基本迭代会产生值。其他数据结构，如 DataFrame 和 Panel，遵循类似字典的约定，迭代对象的键。

简而言之，基本迭代（`for i in object`）产生 −

1.  Series − 值
2.  DataFrame − 列标签
3.  Panel − 项目标签

# 迭代 DataFrame

```python
import numpy as np
df = pd.DataFrame(np.random.randn(5,3),columns=['col1','col2','col3'])

df.apply(np.mean,axis=1)

print df.apply(np.mean)
```

其输出如下 −

```
col1    0.034093
col2   -0.152672
col3   -0.229728
dtype: float64
```

### 示例 3

[在线演示](http://tpcg.io/et7myX)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5,3),columns=['col1','col2','col3'])
df.apply(lambda x: x.max()  - x.min())

print df.apply(np.mean)
```

其输出如下 −

```
col1   -0.167413
col2   -0.370495
col3   -0.707631
dtype: float64
```

## 逐元素函数应用

并非所有函数都可以向量化（既不是返回另一个数组的 NumPy 数组，也不是任何值），DataFrame 上的`applymap()`方法以及 Series 上类似的`map()`方法接受任何接受单个值并返回单个值的 Python 函数。

#### 示例 1

[在线演示](http://tpcg.io/yYUiOL)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5,3),columns=['col1','col2','col3'])

# My custom function
df['col1'].map(lambda x:x*100)

print df.apply(np.mean)
```

其输出如下 −

```
col1    0.480742
col2    0.454185
col3    0.266563
dtype: float64
```

#### 示例 2

[在线演示](http://tpcg.io/byOLhu)

```python
import pandas as pd
import numpy as np

# My custom function
df = pd.DataFrame(np.random.randn(5,3),columns=['col1','col2','col3'])
df.applymap(lambda x:x*100)

print df.apply(np.mean)
```

其输出如下 −

```
col1    0.395263
col2    0.204418
col3   -0.795188
dtype: float64
```



# 迭代 DataFrame

迭代 DataFrame 会得到列名。让我们通过以下示例来理解这一点。

[在线演示](http://tpcg.io/rUbXBx)

```python
import pandas as pd
import numpy as np

N=20

df = pd.DataFrame({
   'A': pd.date_range(start='2016-01-01',periods=N,freq='D'),
   'x': np.linspace(0,stop=N-1,num=N),
   'y': np.random.rand(N),
   'C': np.random.choice(['Low','Medium','High'],N).tolist(),
   'D': np.random.normal(100,  10, size=(N)).tolist()
   })

for col in df:
   print col
```

其输出如下：

```
A
C
D
x
y
```

要迭代 DataFrame 的行，我们可以使用以下函数：

1.  `iteritems()` - 迭代 (key, value) 对
2.  `iterrows()` - 将行作为 (index, series) 对进行迭代
3.  `itertuples()` - 将行作为命名元组进行迭代

## iteritems()

将每一列作为 key-value 对进行迭代，其中 key 是标签，value 是 Series 对象。

[在线演示](http://tpcg.io/qJsxJK)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(4,3),columns=['col1','col2','col3'])

for key,value  in df.iteritems():
   print key,value
```

其输出如下：

```
col1 0    0.802390
1    0.324060
2    0.256811
3    0.839186
Name: col1, dtype: float64

col2 0    1.624313
1   -1.033582
2    1.796663
3    1.856277
Name: col2, dtype: float64

col3 0   -0.022142
1   -0.230820
2    1.160691
3   -0.830279
Name: col3, dtype: float64
```

注意，每一列都作为 Series 中的 key-value 对单独迭代。

## iterrows()

`iterrows()` 返回一个迭代器，该迭代器生成每个索引值以及包含每行数据的 Series。

[在线演示](http://tpcg.io/Udup0C)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(4,3),columns =  ['col1','col2','col3'])

for row_index,row in df.iterrows():
   print row_index,row
```

其输出如下：

```
0  col1    1.529759
col2    0.762811
col3   -0.634691
Name: 0, dtype: float64

1  col1   -0.944087
col2    1.420919
col3   -0.507895
Name: 1, dtype: float64

2  col1   -0.077287
col2   -0.858556
col3   -0.663385
Name: 2, dtype: float64

3  col1    -1.638578
col2     0.059866
col3     0.493482
Name: 3, dtype: float64
```

注意 - 因为 `iterrows()` 迭代行，所以它不会保留行的数据类型。`0,1,2` 是行索引，`col1,col2,col3` 是列索引。

## itertuples()

`itertuples()` 方法将返回一个迭代器，为 DataFrame 中的每一行生成一个命名元组。元组的第一个元素是行对应的索引值，其余值是行值。

[在线演示](http://tpcg.io/9hN111)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(4,3),columns =  ['col1','col2','col3'])

for row in df.itertuples():
    print row
```

其输出如下：

```
Pandas(Index=0, col1=1.5297586201375899, col2=0.76281127433814944, col3=-0.6346908238310438)
Pandas(Index=1, col1=-0.94408735763808649, col2=1.4209186418359423, col3=-0.50789517967096232)
Pandas(Index=2, col1=-0.07728664756791935, col2=-0.85855574139699076, col3=-0.6633852507207626)
Pandas(Index=3, col1=0.65734942534106289, col2=-0.95057710432604969, col3=0.80344487462316527)
```

注意 - 迭代时不要尝试修改任何对象。迭代仅用于读取，迭代器返回原始对象的副本（视图），因此更改不会反映在原始对象上。

[在线演示](http://tpcg.io/Q2eEc9)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(4,3),columns =  ['col1','col2','col3'])

for index, row in df.iterrows():
   row['a']  =  10

print df
```

其输出如下：

```
col1       col2       col3
0  -1.739815   0.735595  -0.295589
1   0.635485   0.106803   1.527922
2  -0.939064   0.547095   0.038585
3  -1.016509  -0.116580  -0.523158
```

注意，没有更改被反映。

# 第 12 章：排序

Pandas 中有两种排序方式：

1.  按标签
2.  按实际值

让我们看一个带输出的示例。

```python
import pandas as pd
import numpy as np

unsorted_df=pd.DataFrame(np.random.randn(10,2),index=[1,4,6,2,3,5,9,8,0,7],columns=['col2','col1'])

print unsorted_df
```

其输出如下：

```
col2       col1
1  -2.063177   0.537527
4   0.142932  -0.684884
6   0.012667  -0.389340
2  -0.548797   1.848743
3  -1.044160   0.837381
5   0.385605   1.300185
9   1.031425  -1.002967
8  -0.407374  -0.435142
0   2.237453  -1.067139
7  -1.445831  -1.701035
```

在 `unsorted_df` 中，标签和值都是无序的。让我们看看如何对它们进行排序。

## 按标签排序

使用 `sort_index()` 方法，通过传递 `axis` 参数和排序顺序，可以对 DataFrame 进行排序。默认情况下，排序是按行标签升序进行的。

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame(np.random.randn(10,2),index=[1,4,6,2,3,5,9,8,0,7],columns =  ['col2','col1'])

sorted_df=unsorted_df.sort_index()

print sorted_df
```

其输出如下：

```
col2       col1
0   0.208464   0.627037
1   0.641004   0.331352
2  -0.038067  -0.464730
3  -0.638456  -0.021466
4   0.014646  -0.737438
5  -0.290761  -1.669827
6  -0.797303  -0.018737
7   0.525753   1.628921
8  -0.567031   0.775951
9   0.060724  -0.322425
```

## 排序顺序

通过向 `ascending` 参数传递布尔值，可以控制排序顺序。让我们通过以下示例来理解这一点。

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame(np.random.randn(10,2),index=[1,4,6,2,3,5,9,8,0,7],columns =  ['col2','col1'])

sorted_df = unsorted_df.sort_index(ascending=False)

print sorted_df
```

其输出如下：

```
col2        col1
9    0.825697    0.374463
8   -1.699509    0.510373
7   -0.581378    0.622958
6   -0.202951    0.954300
5   -1.289321   -1.551250
4    1.302561    0.851385
3   -0.157915   -0.388659
2   -1.222295    0.166609
1    0.584890   -0.291048
0    0.668444   -0.061294
```

## 对列排序

通过传递 `axis` 参数（值为 `0` 或 `1`），可以对列标签进行排序。默认情况下，`axis=0`，按行排序。让我们通过以下示例来理解这一点。

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame(np.random.randn(10,2),index=[1,4,6,2,3,5,9,8,0,7],columns =  ['col2','col1'])

sorted_df=unsorted_df.sort_index(axis=1)

print sorted_df
```

其输出如下：

```
col1        col2
1   -0.291048    0.584890
4    0.851385    1.302561
6    0.954300   -0.202951
2    0.166609   -1.222295
3   -0.388659   -0.157915
5   -1.551250   -1.289321
9    0.374463    0.825697
8    0.510373   -1.699509
0   -0.061294    0.668444
7    0.622958   -0.581378
```

## 按值排序

与索引排序类似，`sort_values()` 是按值排序的方法。它接受一个 `by` 参数，该参数将使用 DataFrame 的列名来对值进行排序。

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame({'col1':[2,1,1,1],'col2':[1,3,2,4]})

sorted_df = unsorted_df.sort_values(by='col1')

print sorted_df
```

其输出如下：

```
col1  col2
1    1    3
2    1    2
3    1    4
0    2    1
```

注意，`col1` 的值已排序，相应的 `col2` 值和行索引会随 `col1` 一起改变。因此，它们看起来是无序的。

`by` 参数接受一个列值列表。

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame({'col1':[2,1,1,1],'col2':[1,3,2,4]})

sorted_df = unsorted_df.sort_values(by=['col1','col2'])

print sorted_df
```

其输出如下：

```
col1 col2
2   1   2
1   1   3
3   1   4
0   2   1
```

## 排序算法

`sort_values()` 提供了从 `mergesort`、`heapsort` 和 `quicksort` 中选择算法的选项。`mergesort` 是唯一稳定的算法。

[在线演示](http://tpcg.io/bdoS7P)

```python
import pandas as pd
import numpy as np

unsorted_df = pd.DataFrame({'col1':[2,1,1,1],'col2':[1,3,2,4]})

sorted_df = unsorted_df.sort_values(by='col1'  ,kind='mergesort')
```




# 第 13 章：处理文本数据

在本章中，我们将讨论基本的 `Series`/`Index` 上的字符串操作。在后续章节中，我们将学习如何在 `DataFrame` 上应用这些字符串函数。

Pandas 提供了一组字符串函数，使得操作字符串数据变得简单。最重要的是，这些函数会忽略（或排除）缺失值/`NaN` 值。

几乎所有这些方法都与 Python 字符串函数兼容（参考：https://docs.python.org/3/library/stdtypes.html#string-methods）。因此，请将 `Series` 对象转换为字符串对象，然后再执行操作。

现在让我们看看每个操作是如何执行的。

| 序号 | 函数与描述 |
| --- | --- |
| 1 | `lower()` 将 `Series`/`Index` 中的字符串转换为小写。 |
| 2 | `upper()` 将 `Series`/`Index` 中的字符串转换为大写。 |
| 3 | `len()` 计算字符串长度。 |
| 4 | `strip()` 帮助从 `Series`/`Index` 中每个字符串的两侧去除空白字符（包括换行符）。 |
| 5 | `split(' ')` 使用给定的模式分割每个字符串。 |
| 6 | `cat(sep=' ')` 使用给定的分隔符连接 `Series`/`Index` 的元素。 |
| 7 | `get_dummies()` 返回一个包含独热编码值的 `DataFrame`。 |
| 8 | `contains(pattern)` 如果子字符串包含在元素中，则为每个元素返回布尔值 `True`，否则返回 `False`。 |
| 9 | `replace(a,b)` 将值 `a` 替换为值 `b`。 |
| 10 | `repeat(value)` 将每个元素重复指定的次数。 |
| 11 | `count(pattern)` 返回每个元素中模式出现的次数。 |
| 12 | `startswith(pattern)` 如果 `Series`/`Index` 中的元素以该模式开头，则返回 `true`。 |
| 13 | `endswith(pattern)` 如果 `Series`/`Index` 中的元素以该模式结尾，则返回 `true`。 |
| 14 | `find(pattern)` 返回模式首次出现的第一个位置。 |
| 15 | `findall(pattern)` 返回模式所有出现的列表。 |
| 16 | `swapcase()` 交换大小写。 |
| 17 | `islower()` 检查 `Series`/`Index` 中每个字符串的所有字符是否均为小写。返回布尔值。 |
| 18 | `isupper()` 检查 `Series`/`Index` 中每个字符串的所有字符是否均为大写。返回布尔值。 |
| 19 | `isnumeric()` 检查 `Series`/`Index` 中每个字符串的所有字符是否均为数字。返回布尔值。 |

现在让我们创建一个 `Series`，看看上述所有函数是如何工作的。

[在线演示](http://tpcg.io/xImdhb)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t', np.nan,  '1234','SteveSmith'])

print s
```

其输出如下 −

```
0            Tom
1   William Rick
2           John
3        Alber@t
4            NaN
5           1234
6    Steve Smith
dtype: object
```

## lower()

[在线演示](http://tpcg.io/X8ltxA)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t', np.nan,  '1234','SteveSmith'])

print s.str.lower()
```

其输出如下 −

```
0            tom
1   william rick
2           john
3        alber@t
4            NaN
5           1234
6    steve smith
dtype: object
```

## upper()

[在线演示](http://tpcg.io/Y42pST)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t', np.nan,  '1234','SteveSmith'])

print s.str.upper()
```

其输出如下 −

```
0            TOM
1   WILLIAM RICK
2           JOHN
3        ALBER@T
4            NaN
5           1234
6    STEVE SMITH
dtype: object
```

## len()

[在线演示](http://tpcg.io/6SmL4C)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t', np.nan,  '1234','SteveSmith'])

print s.str.len()
```

其输出如下 −

```
0     3.0
1    12.0
2     4.0
3     7.0
4     NaN
5     4.0
6    10.0
dtype: float64
```

## strip()

[在线演示](http://tpcg.io/TSXCMy)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s
print  ("After Stripping:")
print s.str.strip()
```

其输出如下 −

```
0            Tom
1   William Rick
2           John
3        Alber@t
dtype: object

After Stripping:
0            Tom
1   William Rick
2           John
3        Alber@t
dtype: object
```

## split(pattern)

[在线演示](http://tpcg.io/bQzFpz)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s
print  ("Split Pattern:")
print s.str.split(' ')
```

其输出如下 −

```
0            Tom
1   William Rick
2           John
3        Alber@t
dtype: object

Split Pattern:
0   [Tom, , , , , , , , , , ]
1   [, , , , , William, Rick]
2   [John]
3   [Alber@t]
dtype: object
```

## cat(sep=pattern)

[在线演示](http://tpcg.io/uwVdKe)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.cat(sep='_')
```

其输出如下 −

```
Tom _ William Rick_John_Alber@t
```

## get_dummies()

[在线演示](http://tpcg.io/wZ8JXV)

```python
import pandas as pd
import numpy as np

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.get_dummies()
```

其输出如下 −

```
   William Rick   Alber@t   John   Tom
0             0         0      0     1
1             1         0      0     0
2             0         0      1     0
3             0         1      0     0
```

## contains()

[在线演示](http://tpcg.io/OZOF4o)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.contains(' ')
```

其输出如下 −

```
0     True
1     True
2    False
3    False
dtype: bool
```

## replace(a,b)

[在线演示](http://tpcg.io/8imdSG)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s
print  ("After replacing @ with $:")
print s.str.replace('@','$')
```

其输出如下 −

```
0   Tom
1   William Rick
2   John
3   Alber@t
dtype: object

After replacing @ with $:
0   Tom
1   William Rick
2   John
3   Albert
dtype: object
```

## repeat(value)

[在线演示](http://tpcg.io/5ORmzQ)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.repeat(2)
```

其输出如下 −

```
0   Tom            Tom
1   William Rick   William Rick
2                  JohnJohn
3                  Alber@tAlber@t
dtype: object
```

## count(pattern)

[在线演示](http://tpcg.io/L0z9Mc)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print  ("The number of 'm's in each string:")
print s.str.count('m')
```

其输出如下 −

```
The number of 'm's in each string:
0    1
1    1
2    0
3    0
```

## startswith(pattern)

[在线演示](http://tpcg.io/zfKtcw)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print  ("Strings that start with 'T':")
print s.str.startswith('T')
```

其输出如下 −

```
0     True
1    False
2    False
3    False
dtype: bool
```

## endswith(pattern)

[在线演示](http://tpcg.io/SlYFmD)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print  ("Strings that end with 't':")
print s.str.endswith('t')
```

其输出如下 −

```
Strings that end with 't':
0    False
1    False
2    False
3     True
dtype: bool
```

## find(pattern)

[在线演示](http://tpcg.io/4O9VNo)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.find('e')
```

其输出如下 −

```
0    -1
1    -1
2    -1
3     3
dtype: int64
```

`-1` 表示元素中不存在该模式。

## findall(pattern)

[在线演示](http://tpcg.io/i0Y1y0)

```python
import pandas as pd

s = pd.Series(['Tom ',  ' William Rick',  'John',  'Alber@t'])

print s.str.findall('e')
```

其输出如下 −

```
0    []
1    []
2    []
3    [e]
dtype: object
```

空列表 (`[]`) 表示元素中不存在该模式。

## swapcase()

[在线演示](http://tpcg.io/4dpAFQ)

```python
import pandas as pd
```





# 字符串方法

## swapcase()

```python
import pandas as pd

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t'])

print s.str.swapcase()
```

其输出如下 −

```
0  tOM
1  wILLIAM rICK
2  jOHN
3  aLBER@T
dtype: object
```

## islower()

[在线演示](http://tpcg.io/wML4aC)

```python
import pandas as pd

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t'])

print s.str.islower()
```

其输出如下 −

```
0  False
1  False
2  False
3  False
dtype: bool
```

## isupper()

[在线演示](http://tpcg.io/waTnX1)

```python
import pandas as pd

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t'])

print s.str.isupper()
```

其输出如下 −

```
0  False
1  False
2  False
3  False
dtype: bool
```

## isnumeric()

[在线演示](http://tpcg.io/OgPrz8)

```python
import pandas as pd

s = pd.Series(['Tom',  'William Rick',  'John',  'Alber@t'])

print s.str.isnumeric()
```

其输出如下 −

```
0  False
1  False
2  False
3  False
dtype: bool
```

# 第 14 章：选项与自定义

Pandas 提供了 API 来自定义其行为的某些方面，其中最常用的是显示设置。

该 API 由五个相关函数组成。它们是 −

1.  `get_option()`
2.  `set_option()`
3.  `reset_option()`
4.  `describe_option()`
5.  `option_context()`

现在让我们了解这些函数是如何运作的。

## get_option(param)

`get_option` 接受一个参数，并返回如下输出所示的值 −

### display.max_rows

显示默认的数值数量。解释器读取此值，并将此值作为显示的行数上限进行显示。

[在线演示](http://tpcg.io/qSakiE)

```python
import pandas as pd

print pd.get_option("display.max_rows")
```

其输出如下 −

```
60
```

### display.max_columns

显示默认的数值数量。解释器读取此值，并将此值作为显示的行数上限进行显示。

[在线演示](http://tpcg.io/n8cWY1)

```python
import pandas as pd

print pd.get_option("display.max_columns")
```

其输出如下 −

```
20
```

这里，60 和 20 是默认的配置参数值。

## set_option(param,value)

`set_option` 接受两个参数，并将值设置给参数，如下所示 −

### display.max_rows

使用 `set_option()`，我们可以更改要显示的默认行数。

[在线演示](http://tpcg.io/78Xxx6)

```python
import pandas as pd

pd.set_option("display.max_rows",80)

print pd.get_option("display.max_rows")
```

其输出如下 −

```
80
```

### display.max_columns

使用 `set_option()`，我们可以更改要显示的默认行数。

[在线演示](http://tpcg.io/zL607v)

```python
import pandas as pd

pd.set_option("display.max_columns",30)

print pd.get_option("display.max_columns")
```

其输出如下 −

```
30
```

## reset_option(param)

`reset_option` 接受一个参数，并将值重置回默认值。

### display.max_rows

使用 `reset_option()`，我们可以将值更改回要显示的默认行数。

[在线演示](http://tpcg.io/O7iNzM)

```python
import pandas as pd

pd.reset_option("display.max_rows")

print pd.get_option("display.max_rows")
```

其输出如下 −

```
60
```

## describe_option(param)

`describe_option` 打印参数的描述。

### display.max_rows

使用 `reset_option()`，我们可以将值更改回要显示的默认行数。

[在线演示](http://tpcg.io/ljqd0X)

```python
import pandas as pd

pd.describe_option("display.max_rows")
```

其输出如下 −

```
display.max_rows : int
    If max_rows is exceeded, switch to truncate view. Depending on
    'large_repr', objects are either centrally truncated or printed as
    a summary view. 'None' value means unlimited.

    In case python/IPython is running in a terminal and `large_repr`
    equals 'truncate' this can be set to 0 and pandas will auto-detect
    the height of the terminal and print a truncated object which fits
    the screen height. The IPython notebook, IPython qtconsole, or
    IDLE do not run in a terminal and hence it is not possible to do
    correct auto-detection.
[default: 60] [currently: 60]
```

## option_context()

`option_context` 上下文管理器用于在 `with` 语句中临时设置选项。当您退出 `with` 块时，选项值会自动恢复 −

### display.max_rows

使用 `option_context()`，我们可以临时设置值。

[在线演示](http://tpcg.io/GNSCEU)

```python
import pandas as pd

with pd.option_context("display.max_rows",10):

   print(pd.get_option("display.max_rows"))

   print(pd.get_option("display.max_rows"))
```

其输出如下 −

```
10
10
```

请注意第一个和第二个打印语句之间的区别。第一个语句打印由 `option_context()` 设置的值，该值在上下文本身内是临时的。在 `with` 上下文之后，第二个打印语句打印配置的值。

## 常用参数

| 序号 | 参数与描述 |
| --- | --- |
| 1 | `display.max_rows` 显示要显示的最大行数 |
| 2 | `display.max_columns` 显示要显示的最大列数 |
| 3 | `display.expand_frame_repr` 显示 DataFrame 以拉伸页面 |
| 4 | `display.max_colwidth` 显示最大列宽 |
| 5 | `display.precision` 显示小数的精度 |

# 第 15 章：索引与选择数据

在本章中，我们将讨论如何切分数据，以及通常如何获取 pandas 对象的子集。

Python 和 NumPy 的索引运算符 "[ ]" 和属性运算符 "." 提供了对 Pandas 数据结构的快速便捷访问，适用于广泛的用例。然而，由于要访问的数据类型事先未知，直接使用标准运算符存在一些优化限制。对于生产代码，我们建议您利用本章中介绍的优化的 pandas 数据访问方法。

Pandas 现在支持三种类型的多轴索引；这三种类型在下表中提及 −

| 序号 | 索引与描述 |
| --- | --- |
| 1 | `.loc()` 基于标签 |
| 2 | `.iloc()` 基于整数 |
| 3 | `.ix()` 同时基于标签和整数 |

## .loc()

Pandas 提供了多种方法来进行纯粹基于标签的索引。切片时，起始边界也包含在内。整数是有效的标签，但它们指的是标签而不是位置。

`.loc()` 有多种访问方法，例如 −

1.  单个标量标签
2.  标签列表
3.  切片对象
4.  布尔数组

`loc` 接受两个由 ',' 分隔的单个/列表/范围运算符。第一个表示行，第二个表示列。

#### 示例 1

[在线演示](http://tpcg.io/gu1cbs)

```python
#import the pandas library and aliasing as pd

import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(8,  4),

index =  ['a','b','c','d','e','f','g','h'], columns =  ['A',  'B',  'C',  'D'])

#select all rows for a specific column

print df.loc[:,'A']
```

其输出如下 −

```
a   0.391548
b  -0.070649
c  -0.317212
d  -2.162406
e   2.202797
f   0.613709
g   1.050559
h   1.122680
Name: A, dtype: float64
```

#### 示例 2

[在线演示](http://tpcg.io/LLWJv9)

```python
# import the pandas library and aliasing as pd

import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(8,  4),

index =  ['a','b','c','d','e','f','g','h'], columns =  ['A',  'B',  'C',  'D'])

# Select all rows for multiple columns, say list[]

print df.loc[:,['A','C']]
```

其输出如下 −

```
A           C
a    0.391548    0.745623
b   -0.070649    1.620406
c   -0.317212    1.448365
d   -2.162406   -0.873557
e    2.202797    0.528067
f    0.613709    0.286414
g    1.050559    0.216526
h    1.122680   -1.621420
```

### 示例 3

[在线演示](http://tpcg.io/7CIW3D)

```python
# import the pandas library and aliasing as pd

import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(8,  4),

index =  ['a','b','c','d','e','f','g','h'], columns =  ['A',  'B',  'C',  'D'])

# Select few rows for multiple columns, say list[]

print df.loc[['a','b','f','h'],['A','C']]
```

其输出如下 −

```
A          C
a   0.391548   0.745623
b  -0.070649   1.620406
f   0.613709   0.286414
h   1.122680  -1.621420
```

### 示例 4

[在线演示](http://tpcg.io/jHlY6f)




# 导入 pandas 库并简写为 pd

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4),
                  index=['a','b','c','d','e','f','g','h'], columns=['A', 'B', 'C', 'D'])
```

# 选择所有列的行范围

```python
print df.loc['a':'h']
```

其输出如下 −

```
A           B          C          D
a    0.391548   -0.224297   0.745623   0.054301
b   -0.070649   -0.880130   1.620406   1.419743
c   -0.317212   -1.929698   1.448365   0.616899
d   -2.162406    0.614256  -0.873557   1.093958
e    2.202797   -2.315915   0.528067   0.612482
f    0.613709   -0.157674   0.286414  -0.500517
g    1.050559   -2.272099   0.216526   0.928449
h    1.122680    0.324368  -1.621420  -0.741470
```

示例 5

[在线演示](http://tpcg.io/r10CMa)

# 导入 pandas 库并简写为 pd

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4),
                  index=['a','b','c','d','e','f','g','h'], columns=['A', 'B', 'C', 'D'])
```

# 使用布尔数组获取值

```python
print df.loc['a']>0
```

其输出如下 −

```
A  False
B   True
C  False
D  False
Name: a, dtype: bool
```

## .iloc()

Pandas 提供了多种方法来实现纯整数索引。与 Python 和 NumPy 一样，这些索引从 0 开始。

各种访问方法如下 −

1.  一个整数
2.  一个整数列表
3.  一个值范围

示例 1

[在线演示](http://tpcg.io/z3hYiN)

# 导入 pandas 库并简写为 pd

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

# 选择特定列的所有行

```python
print df.iloc[:4]
```

其输出如下 −

```
A          B           C           D
0   0.699435   0.256239   -1.270702   -0.645195
1  -0.685354   0.890791   -0.813012    0.631615
2  -0.783192  -0.531378    0.025070    0.230806
3   0.539042  -1.284314    0.826977   -0.026251
```

示例 2

[在线演示](http://tpcg.io/qaisRO)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

# 整数切片

```python
print df.iloc[:4]
print df.iloc[1:5, 2:4]
```

其输出如下 −

```
A          B           C           D
0   0.699435   0.256239   -1.270702   -0.645195
1  -0.685354   0.890791   -0.813012    0.631615
2  -0.783192  -0.531378    0.025070    0.230806
3   0.539042  -1.284314    0.826977   -0.026251

C          D
1  -0.813012   0.631615
2   0.025070   0.230806
3   0.826977  -0.026251
4   1.423332   1.130568
```

示例 3

[在线演示](http://tpcg.io/ShjTIM)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

# 通过值列表进行切片

```python
print df.iloc[[1, 3, 5], [1, 3]]
print df.iloc[1:3, :]
print df.iloc[:,1:3]
```

其输出如下 −

```
B           D
1   0.890791    0.631615
3  -1.284314   -0.026251
5  -0.512888   -0.518930

A           B           C           D
1  -0.685354    0.890791   -0.813012    0.631615
2  -0.783192   -0.531378    0.025070    0.230806

B           C
0   0.256239   -1.270702
1   0.890791   -0.813012
2  -0.531378    0.025070
3  -1.284314    0.826977
4  -0.460729    1.423332
5  -0.512888    0.581409
6  -1.204853    0.098060
7  -0.947857    0.641358
```

## .ix()

除了纯标签索引和整数索引外，Pandas 还提供了一种混合方法，使用 `.ix()` 运算符进行对象的选择和子集化。

示例 1

[在线演示](http://tpcg.io/yAHWfV)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

# 整数切片

```python
print df.ix[:4]
```

其输出如下 −

```
A          B           C           D
0   0.699435   0.256239   -1.270702   -0.645195
1  -0.685354   0.890791   -0.813012    0.631615
2  -0.783192  -0.531378    0.025070    0.230806
3   0.539042  -1.284314    0.826977   -0.026251
```

示例 2

[在线演示](http://tpcg.io/GIRJkp)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

# 索引切片

```python
print df.ix[:,'A']
```

其输出如下 −

```
0   0.699435
1  -0.685354
2  -0.783192
3   0.539042
4  -1.044209
5  -1.415411
6   1.062095
7   0.994204
Name: A, dtype: float64
```

## 符号的使用

从具有多轴索引的 Pandas 对象中获取值时，使用以下符号 −

| 对象 | 索引器 | 返回类型 |
| --- | --- | --- |
| Series | `s.loc[indexer]` | 标量值 |
| DataFrame | `df.loc[row_index,col_index]` | Series 对象 |
| Panel | `p.loc[item_index,major_index, minor_index]` | `p.loc[item_index,major_index, minor_index]` |

注意 − `.iloc()` 和 `.ix()` 应用相同的索引选项并返回相同的值。

现在让我们看看如何在 DataFrame 对象上执行每个操作。我们将使用基本索引运算符 `[ ]` −

示例 1

[在线演示](http://tpcg.io/wSPMk7)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

```python
print df['A']
```

其输出如下 −

```
0  -0.478893
1   0.391931
2   0.336825
3  -1.055102
4  -0.165218
5  -0.328641
6   0.567721
7  -0.759399
Name: A, dtype: float64
```

注意 − 我们可以向 `[ ]` 传递一个值列表来选择这些列。

示例 2

[在线演示](http://tpcg.io/pKPgIJ)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

```python
print df[['A','B']]
```

其输出如下 −

```
A           B
0  -0.478893   -0.606311
1   0.391931   -0.949025
2   0.336825    0.093717
3  -1.055102   -0.012944
4  -0.165218    1.550310
5  -0.328641   -0.226363
6   0.567721   -0.312585
7  -0.759399   -0.372696
```

示例 3

[在线演示](http://tpcg.io/lSPofg)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

```python
print df[2:2]
```

其输出如下 −

```
Columns: [A, B, C, D]
Index: []
```

## 属性访问

可以使用属性运算符 `.` 来选择列。

示例

[在线演示](http://tpcg.io/6RvBky)

```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(8, 4), columns=['A', 'B', 'C', 'D'])
```

```python
print df.A
```

其输出如下 −

```
0   -0.478893
1    0.391931
2    0.336825
3   -1.055102
4   -0.165218
5   -0.328641
6    0.567721
7   -0.759399
Name: A, dtype: float64
```

# 第 16 章：统计函数

统计方法有助于理解和分析数据的行为。我们现在将学习一些可以应用于 Pandas 对象的统计函数。

## 百分比变化

Series、DataFrame 和 Panel 都有 `pct_change()` 函数。此函数将每个元素与其前一个元素进行比较，并计算变化百分比。

[在线演示](http://tpcg.io/iWl35h)

```python
import pandas as pd
import numpy as np
s = pd.Series([1,2,3,4,5,4])
print s.pct_change()
df = pd.DataFrame(np.random.randn(5, 2))
print df.pct_change()
```

其输出如下 −

```
0        NaN
1   1.000000
2   0.500000
3   0.333333
4   0.250000
5  -0.200000
dtype: float64

          0          1
0       NaN        NaN
1 -15.151902   0.174730
2  -0.746374  -1.449088
3  -3.582229  -3.165836
4  15.601150  -1.860434
```

默认情况下，`pct_change()` 在列上操作；如果你想按行应用相同的操作，请使用 `axis=1()` 参数。

## 协方差

协方差应用于序列数据。Series 对象有一个 `cov` 方法来计算序列对象之间的协方差。NA 值将被自动排除。

### 协方差序列

[在线演示](http://tpcg.io/GJi6hW)

```python
import pandas as pd
import numpy as np
s1 = pd.Series(np.random.randn(10))
s2 = pd.Series(np.random.randn(10))
print s1.cov(s2)
```

其输出如下 −

```
-0.12978405324
```

当协方差方法应用于 DataFrame 时，它会计算所有列之间的协方差。

[在线演示](http://tpcg.io/tpyvYo)

```python
import pandas as pd
import numpy as np
frame = pd.DataFrame(np.random.randn(10, 5), columns=['a', 'b', 'c', 'd', 'e'])
```



# Pandas 数据操作与窗口函数

## 协方差与相关性

`print frame['a'].cov(frame['b'])`

`print frame.cov()`

其输出如下 −

```
-0.58312921152741437

a           b           c           d            e
a   1.780628   -0.583129   -0.185575    0.003679    -0.136558
b  -0.583129    1.297011    0.136530   -0.523719     0.251064
c  -0.185575    0.136530    0.915227   -0.053881    -0.058926
d   0.003679   -0.523719   -0.053881    1.521426    -0.487694
e  -0.136558    0.251064   -0.058926   -0.487694     0.960761
```

**注意** − 观察第一条语句中 `a` 和 `b` 列之间的协方差，该值与 DataFrame 上 `cov` 方法返回的值相同。

### 相关性

相关性显示任意两个值数组（序列）之间的线性关系。计算相关性的方法有多种，例如皮尔逊（默认）、斯皮尔曼和肯德尔。

[在线演示](http://tpcg.io/ZQNvSc)

```python
import pandas as pd
import numpy as np

frame = pd.DataFrame(np.random.randn(10,  5), columns=['a',  'b',  'c',  'd',  'e'])

print frame['a'].corr(frame['b'])
print frame.corr()
```

其输出如下 −

```
-0.383712785514

a          b          c          d           e
a   1.000000  -0.383713  -0.145368   0.002235   -0.104405
b  -0.383713   1.000000   0.125311  -0.372821    0.224908
c  -0.145368   0.125311   1.000000  -0.045661   -0.062840
d   0.002235  -0.372821  -0.045661   1.000000   -0.403380
e  -0.104405   0.224908  -0.062840  -0.403380    1.000000
```

如果 DataFrame 中存在任何非数值列，它将被自动排除。

### 数据排名

数据排名为元素数组中的每个元素生成排名。在出现并列的情况下，分配平均排名。

[在线演示](http://tpcg.io/BN2J67)

```python
import pandas as pd
import numpy as np

s = pd.Series(np.random.np.random.randn(5), index=list('abcde'))

s['d']  = s['b']  # so there's a tie

print s.rank()
```

其输出如下 −

```
a  1.0
b  3.5
c  2.0
d  3.5
e  5.0
dtype: float64
```

`rank` 方法可选择接受一个参数 `ascending`，默认为 true；当为 false 时，数据将被反向排名，较大的值被赋予较小的排名。

`rank` 支持不同的并列处理方法，通过 `method` 参数指定 −

1.  `average` − 并列组的平均排名
2.  `min` − 组中的最低排名
3.  `max` − 组中的最高排名
4.  `first` − 按数组中出现的顺序分配排名

## 窗口函数

为了处理数值数据，Pandas 提供了几种变体，如 `rolling`、`expanding` 和指数移动权重，用于窗口统计。其中包括求和、均值、中位数、方差、协方差、相关性等。

我们现在将学习如何将这些函数应用于 DataFrame 对象。

### `.rolling()` 函数

此函数可应用于一系列数据。指定 `window=n` 参数，并在此基础上应用适当的统计函数。

[在线演示](http://tpcg.io/fp8I5n)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10,  4),
                  index = pd.date_range('1/1/2000', periods=10),
                  columns =  ['A',  'B',  'C',  'D'])

print df.rolling(window=3).mean()
```

其输出如下 −

```
A           B           C           D
2000-01-01        NaN         NaN         NaN         NaN
2000-01-02        NaN         NaN         NaN         NaN
2000-01-03   0.434553   -0.667940   -1.051718   -0.826452
2000-01-04   0.628267   -0.047040   -0.287467   -0.161110
2000-01-05   0.398233    0.003517    0.099126   -0.405565
2000-01-06   0.641798    0.656184   -0.322728    0.428015
2000-01-07   0.188403    0.010913   -0.708645    0.160932
2000-01-08   0.188043   -0.253039   -0.818125   -0.108485
2000-01-09   0.682819   -0.606846   -0.178411   -0.404127
2000-01-10   0.688583    0.127786    0.513832   -1.067156
```

**注意** − 由于窗口大小为 3，前两个元素为空值，从第三个元素开始，其值将是第 n、n-1 和 n-2 个元素的平均值。因此，我们也可以应用上述提到的各种函数。

### `.expanding()` 函数

此函数可应用于一系列数据。指定 `min_periods=n` 参数，并在此基础上应用适当的统计函数。

[在线演示](http://tpcg.io/cpuMOV)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10,  4),
                  index = pd.date_range('1/1/2000', periods=10),
                  columns =  ['A',  'B',  'C',  'D'])

print df.expanding(min_periods=3).mean()
```

其输出如下 −

```
A           B           C           D
2000-01-01        NaN         NaN         NaN         NaN
2000-01-02        NaN         NaN         NaN         NaN
2000-01-03   0.434553   -0.667940   -1.051718   -0.826452
2000-01-04   0.743328   -0.198015   -0.852462   -0.262547
2000-01-05   0.614776   -0.205649   -0.583641   -0.303254
2000-01-06   0.538175   -0.005878   -0.687223   -0.199219
2000-01-07   0.505503   -0.108475   -0.790826   -0.081056
2000-01-08   0.454751   -0.223420   -0.671572   -0.230215
2000-01-09   0.586390   -0.206201   -0.517619   -0.267521
2000-01-10   0.560427   -0.037597   -0.399429   -0.376886
```

### `.ewm()` 函数

`ewm` 应用于一系列数据。指定 `com`、`span` 或 `halflife` 参数中的任何一个，并在此基础上应用适当的统计函数。它以指数方式分配权重。

[在线演示](http://tpcg.io/MuZ7Nm)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10,  4),
                  index = pd.date_range('1/1/2000', periods=10),
                  columns =  ['A',  'B',  'C',  'D'])

print df.ewm(com=0.5).mean()
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   0.865131   -0.453626   -1.137961    0.058747
2000-01-03  -0.132245   -0.807671   -0.308308   -1.491002
2000-01-04   1.084036    0.555444   -0.272119    0.480111
2000-01-05   0.425682    0.025511    0.239162   -0.153290
2000-01-06   0.245094    0.671373   -0.725025    0.163310
2000-01-07   0.288030   -0.259337   -1.183515    0.473191
2000-01-08   0.162317   -0.771884   -0.285564   -0.692001
2000-01-09   1.147156   -0.302900    0.380851   -0.607976
2000-01-10   0.600216    0.885614    0.569808   -1.110113
```

窗口函数主要用于通过平滑曲线来图形化地发现数据中的趋势。如果日常数据变化很大且数据点很多，那么取样本并绘图是一种方法，应用窗口计算并在结果上绘制图形是另一种方法。通过这些方法，我们可以平滑曲线或趋势。

### 聚合

一旦创建了 `rolling`、`expanding` 和 `ewm` 对象，就可以使用多种方法对数据执行聚合操作。

### 在 DataFrame 上应用聚合

让我们创建一个 DataFrame 并对其应用聚合。

[在线演示](http://tpcg.io/nQeBh8)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10,  4),
                  index = pd.date_range('1/1/2000', periods=10),
                  columns =  ['A',  'B',  'C',  'D'])

print df

r = df.rolling(window=3,min_periods=1)

print r
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   0.790670   -0.387854   -0.668132    0.267283
2000-01-03  -0.575523   -0.965025    0.060427   -2.179780
2000-01-04   1.669653    1.211759   -0.254695    1.429166
2000-01-05   0.100568   -0.236184    0.491646   -0.466081
2000-01-06   0.155172    0.992975   -1.205134    0.320958
2000-01-07   0.309468   -0.724053   -1.412446    0.627919
2000-01-08   0.099489   -1.028040    0.163206   -1.274331
2000-01-09   1.639500   -0.068443    0.714008   -0.565969
2000-01-10   0.326761    1.479841    0.664282   -1.361169

Rolling [window=3,min_periods=1,centre=False,axis=0]
```

我们可以通过向整个 DataFrame 传递一个函数来进行聚合，或者通过标准的 get item 方法选择一列。

### 对整个 DataFrame 应用聚合

[在线演示](http://tpcg.io/QrLE7F)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10,  4),
```



# 对数据框的单列应用聚合

[在线演示](http://tpcg.io/gaomm7)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10, 4),
                  index=pd.date_range('1/1/2000', periods=10),
                  columns=['A', 'B', 'C', 'D'])

print(df)

r = df.rolling(window=3, min_periods=1)

print(r['A'].aggregate(np.sum))
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   1.879182   -1.038796   -3.215581   -0.299575
2000-01-03   1.303660   -2.003821   -3.155154   -2.479355
2000-01-04   1.884801   -0.141119   -0.862400   -0.483331
2000-01-05   1.194699    0.010551    0.297378   -1.216695
2000-01-06   1.925393    1.968551   -0.968183    1.284044
2000-01-07   0.565208    0.032738   -2.125934    0.482797
2000-01-08   0.564129   -0.759118   -2.454374   -0.325454
2000-01-09   2.048458   -1.820537   -0.535232   -1.212381
2000-01-10   2.065750    0.383357    1.541496   -3.201469
```

```
2000-01-01   1.088512
2000-01-02   1.879182
2000-01-03   1.303660
2000-01-04   1.884801
2000-01-05   1.194699
2000-01-06   1.925393
2000-01-07   0.565208
2000-01-08   0.564129
2000-01-09   2.048458
2000-01-10   2.065750
Freq: D, Name: A, dtype: float64
```

# 对数据框的多列应用聚合

[在线演示](http://tpcg.io/0Dxh4z)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10, 4),
                  index=pd.date_range('1/1/2000', periods=10),
                  columns=['A', 'B', 'C', 'D'])

print(df)

r = df.rolling(window=3, min_periods=1)

print(r[['A', 'B']].aggregate(np.sum))
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   1.879182   -1.038796   -3.215581   -0.299575
2000-01-03   1.303660   -2.003821   -3.155154   -2.479355
2000-01-04   1.884801   -0.141119   -0.862400   -0.483331
2000-01-05   1.194699    0.010551    0.297378   -1.216695
2000-01-06   1.925393    1.968551   -0.968183    1.284044
2000-01-07   0.565208    0.032738   -2.125934    0.482797
2000-01-08   0.564129   -0.759118   -2.454374   -0.325454
2000-01-09   2.048458   -1.820537   -0.535232   -1.212381
2000-01-10   2.065750    0.383357    1.541496   -3.201469
```

```
A           B
2000-01-01   1.088512   -0.650942
2000-01-02   1.879182   -1.038796
2000-01-03   1.303660   -2.003821
2000-01-04   1.884801   -0.141119
2000-01-05   1.194699    0.010551
2000-01-06   1.925393    1.968551
2000-01-07   0.565208    0.032738
2000-01-08   0.564129   -0.759118
2000-01-09   2.048458   -1.820537
2000-01-10   2.065750    0.383357
```

# 对数据框的单列应用多个函数

[在线演示](http://tpcg.io/RRWiGO)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10, 4),
                  index=pd.date_range('1/1/2000', periods=10),
                  columns=['A', 'B', 'C', 'D'])

print(df)

r = df.rolling(window=3, min_periods=1)

print(r['A'].aggregate([np.sum, np.mean]))
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   1.879182   -1.038796   -3.215581   -0.299575
2000-01-03   1.303660   -2.003821   -3.155154   -2.479355
2000-01-04   1.884801   -0.141119   -0.862400   -0.483331
2000-01-05   1.194699    0.010551    0.297378   -1.216695
2000-01-06   1.925393    1.968551   -0.968183    1.284044
2000-01-07   0.565208    0.032738   -2.125934    0.482797
2000-01-08   0.564129   -0.759118   -2.454374   -0.325454
2000-01-09   2.048458   -1.820537   -0.535232   -1.212381
2000-01-10   2.065750    0.383357    1.541496   -3.201469
```

```
sum       mean
2000-01-01   1.088512   1.088512
2000-01-02   1.879182   0.939591
2000-01-03   1.303660   0.434553
2000-01-04   1.884801   0.628267
2000-01-05   1.194699   0.398233
2000-01-06   1.925393   0.641798
2000-01-07   0.565208   0.188403
2000-01-08   0.564129   0.188043
2000-01-09   2.048458   0.682819
2000-01-10   2.065750   0.688583
```

# 对数据框的多列应用多个函数

[在线演示](http://tpcg.io/hX9t4x)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(10, 4),
                  index=pd.date_range('1/1/2000', periods=10),
                  columns=['A', 'B', 'C', 'D'])

print(df)

r = df.rolling(window=3, min_periods=1)

print(r[['A', 'B']].aggregate([np.sum, np.mean]))
```

其输出如下 −

```
A           B           C           D
2000-01-01   1.088512   -0.650942   -2.547450   -0.566858
2000-01-02   1.879182   -1.038796   -3.215581   -0.299575
2000-01-03   1.303660   -2.003821   -3.155154   -2.479355
2000-01-04   1.884801   -0.141119   -0.862400   -0.483331
2000-01-05   1.194699    0.010551    0.297378   -1.216695
2000-01-06   1.925393    1.968551   -0.968183    1.284044
2000-01-07   0.565208    0.032738   -2.125934    0.482797
2000-01-08   0.564129   -0.759118   -2.454374   -0.325454
2000-01-09   2.048458   -1.820537   -0.535232   -1.212381
2000-01-10   2.065750    0.383357    1.541496   -3.201469
```

```
A                      B
sum       mean         sum        mean
2000-01-01   1.088512   1.088512   -0.650942   -0.650942
2000-01-02   1.879182   0.939591   -1.038796   -0.519398
2000-01-03   1.303660   0.434553   -2.003821   -0.667940
2000-01-04   1.884801   0.628267   -0.141119   -0.047040
2000-01-05   1.194699   0.398233    0.010551    0.003517
2000-01-06   1.925393   0.641798    1.968551    0.656184
2000-01-07   0.565208   0.188403    0.032738    0.010913
2000-01-08   0.564129   0.188043   -0.759118   -0.253039
2000-01-09   2.048458   0.682819   -1.820537   -0.606846
2000-01-10   2.065750   0.688583    0.383357    0.127786
```

# 对数据框的不同列应用不同的函数

[在线演示](http://tpcg.io/KB1gmL)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(3, 4),
                  index=pd.date_range('1/1/2000', periods=3),
                  columns=['A', 'B', 'C', 'D'])

print(df)

r = df.rolling(window=3, min_periods=1)

print(r.aggregate({'A': np.sum, 'B': np.mean}))
```

其输出如下 −

```
A          B          C          D
2000-01-01  -1.575749  -1.018105   0.317797  0.545081
2000-01-02  -0.164917  -1.361068   0.258240  1.113091
2000-01-03   1.258111   1.037941  -0.047487  0.867371
```

```
A          B
2000-01-01  -1.575749  -1.018105
2000-01-02  -1.740666  -1.189587
2000-01-03  -0.482555  -0.447078
```

# 第 19 章：缺失数据



# Pandas 中的缺失数据

在现实场景中，缺失数据始终是一个问题。机器学习和数据挖掘等领域由于缺失值导致的数据质量差，其模型预测的准确性面临严重问题。在这些领域中，缺失值处理是提高模型准确性和有效性的主要关注点。

## 数据何时以及为何缺失？

让我们考虑一个关于产品的在线调查。很多时候，人们不会分享所有与他们相关的信息。有些人分享了他们的使用体验，但没有分享使用了多久；有些人分享了使用了多久，但没有分享他们的联系信息。因此，数据总会以某种方式缺失一部分，这在实时场景中非常常见。

现在让我们看看如何使用 Pandas 处理缺失值（例如 `NA` 或 `NaN`）。

[在线演示](http://tpcg.io/hkilCE)

```python
# import the pandas library
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df)
```

其输出如下：

```
        one        two      three
a  0.077988   0.476149   0.965836
b       NaN        NaN        NaN
c -0.390208  -0.551605  -2.301950
d       NaN        NaN        NaN
e -2.000303  -0.788201   1.510072
f -0.930230  -0.670473   1.146615
g       NaN        NaN        NaN
h  0.085100   0.532791   0.887415
```

通过重新索引，我们创建了一个包含缺失值的 `DataFrame`。在输出中，`NaN` 表示非数字。

## 检查缺失值

为了更容易地检测缺失值（并跨不同的数组数据类型），Pandas 提供了 `isnull()` 和 `notnull()` 函数，它们也是 `Series` 和 `DataFrame` 对象的方法。

#### 示例 1

[在线演示](http://tpcg.io/0tgyWJ)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df['one'].isnull())
```

其输出如下：

```
a    False
b     True
c    False
d     True
e    False
f    False
g     True
h    False
Name: one, dtype: bool
```

#### 示例 2

[在线演示](http://tpcg.io/lkOoIZ)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df['one'].notnull())
```

其输出如下：

```
a     True
b    False
c     True
d    False
e     True
f     True
g    False
h     True
Name: one, dtype: bool
```

## 缺失数据的计算

*   对数据求和时，`NA` 将被视为零。
*   如果数据全部为 `NA`，则结果将为 `NA`。

#### 示例 1

[在线演示](http://tpcg.io/gEtZNY)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df['one'].sum())
```

其输出如下：

```
2.02357685917
```

#### 示例 2

[在线演示](http://tpcg.io/Z7bUHD)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(index=[0,1,2,3,4,5], columns=['one','two'])
print(df['one'].sum())
```

其输出如下：

```
nan
```

## 清理/填充缺失数据

Pandas 提供了多种清理缺失值的方法。`fillna` 函数可以通过几种方式用非空数据“填充” `NA` 值，我们将在以下部分进行说明。

### 用标量值替换 NaN

以下程序展示了如何将 `NaN` 替换为 `0`。

[在线演示](http://tpcg.io/xImTll)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(3, 3), index=['a', 'c', 'e'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c'])
print(df)
print("NaN replaced with '0':")
print(df.fillna(0))
```

其输出如下：

```
        one        two     three
a -0.576991  -0.741695  0.553172
b       NaN        NaN       NaN
c  0.744328  -1.735166  1.749580

NaN replaced with '0':
        one        two     three
a -0.576991  -0.741695  0.553172
b  0.000000   0.000000  0.000000
c  0.744328  -1.735166  1.749580
```

这里，我们用零值填充；我们也可以用任何其他值填充。

### 向前和向后填充 NA

使用在重新索引章节中讨论的填充概念，我们将填充缺失值。

| 序号 | 方法与操作 |
| :--- | :--- |
| 1 | `pad/fill` - 向前填充方法 |
| 2 | `bfill/backfill` - 向后填充方法 |

#### 示例 1

[在线演示](http://tpcg.io/2Ilx2B)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df.fillna(method='pad'))
```

其输出如下：

```
        one        two      three
a  0.077988   0.476149   0.965836
b  0.077988   0.476149   0.965836
c -0.390208  -0.551605  -2.301950
d -0.390208  -0.551605  -2.301950
e -2.000303  -0.788201   1.510072
f -0.930230  -0.670473   1.146615
g -0.930230  -0.670473   1.146615
h  0.085100   0.532791   0.887415
```

#### 示例 2

[在线演示](http://tpcg.io/WU1Vwc)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df.fillna(method='backfill'))
```

其输出如下：

```
        one        two      three
a  0.077988   0.476149   0.965836
b -0.390208  -0.551605  -2.301950
c -0.390208  -0.551605  -2.301950
d -2.000303  -0.788201   1.510072
e -2.000303  -0.788201   1.510072
f -0.930230  -0.670473   1.146615
g  0.085100   0.532791   0.887415
h  0.085100   0.532791   0.887415
```

### 删除缺失值

如果你想简单地排除缺失值，那么可以使用 `dropna` 函数并配合 `axis` 参数。默认情况下，`axis=0`，即长行，这意味着如果一行中的任何值为 `NA`，则整行将被排除。

#### 示例 1

[在线演示](http://tpcg.io/xQrPtr)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df.dropna())
```

其输出如下：

```
        one        two      three
a  0.077988   0.476149   0.965836
c -0.390208  -0.551605  -2.301950
e -2.000303  -0.788201   1.510072
f -0.930230  -0.670473   1.146615
h  0.085100   0.532791   0.887415
```

#### 示例 2

[在线演示](http://tpcg.io/aI3iMG)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randn(5, 3), index=['a', 'c', 'e', 'f', 'h'], columns=['one', 'two', 'three'])
df = df.reindex(['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'])
print(df.dropna(axis=1))
```

其输出如下：

```
Empty DataFrame
Columns: []
Index: [a, b, c, d, e, f, g, h]
```

### 替换缺失值（或）通用值

很多时候，我们需要用某个特定值替换通用值。我们可以通过应用 `replace` 方法来实现这一点。

用标量值替换 `NA` 与 `fillna()` 函数的行为等效。

#### 示例 1

[在线演示](http://tpcg.io/DQ0Q2X)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({'one':[10,20,30,40,50,2000], 'two':[1000,0,30,40,50,60]})
print(df.replace({1000:10,2000:60}))
```

其输出如下：

```
   one  two
0   10   10
1   20    0
2   30   30
3   40   40
4   50   50
5   60   60
```

#### 示例 2

[在线演示](http://tpcg.io/MHWZco)

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({'one':[10,20,30,40,50,2000], 'two':[1000,0,30,40,50,60]})
print(df.replace({1000:10,2000:60}))
```

其输出如下：

```
   one  two
0   10   10
1   20    0
2   30   30
3   40   40
4   50   50
5   60   60
```

## 第 20 章：GroupBy



任何分组操作都涉及对原始对象执行以下操作之一。它们是 −

1.  拆分对象
2.  应用函数
3.  合并结果

在许多情况下，我们将数据拆分成集合，并对每个子集应用某些功能。在应用功能时，我们可以执行以下操作 −

1.  聚合 − 计算汇总统计量
2.  转换 − 执行某些特定于组的操作
3.  过滤 − 根据某些条件丢弃数据

现在让我们创建一个 `DataFrame` 对象，并对其执行所有操作 −

[在线演示](http://tpcg.io/mQwCim)

```python
#import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
print df
```

其输出如下 −

```
Points   Rank     Team   Year
0      876      1   Riders   2014
1      789      2   Riders   2015
2      863      2   Devils   2014
3      673      3   Devils   2015
4      741      3    Kings   2014
5      812      4    kings   2015
6      756      1    Kings   2016
7      788      1    Kings   2017
8      694      2   Riders   2016
9      701      4   Royals   2014
10     804      1   Royals   2015
11     690      2   Riders   2017
```

## 将数据拆分为组

Pandas 对象可以拆分为其任何对象。有多种方法可以拆分对象，例如 −

*   `obj.groupby('key')`
*   `obj.groupby(['key1','key2'])`
*   `obj.groupby(key,axis=1)`

现在让我们看看如何将分组对象应用于 `DataFrame` 对象

### 示例

[在线演示](http://tpcg.io/7lPjhL)

```python
# import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
print df.groupby('Team')
```

其输出如下 −

```
<pandas.core.groupby.DataFrameGroupBy object at 0x7fa46a977e50>
```

### 查看组

[在线演示](http://tpcg.io/W2ryf8)

```python
# import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
print df.groupby('Team').groups
```

其输出如下 −

```
{'Kings': Int64Index([4, 6, 7],      dtype='int64'),
'Devils': Int64Index([2, 3],         dtype='int64'),
'Riders': Int64Index([0, 1, 8, 11],  dtype='int64'),
'Royals': Int64Index([9, 10],        dtype='int64'),
'kings' : Int64Index([5],            dtype='int64')}
```

### 示例

按多列分组 −

[在线演示](http://tpcg.io/xtwOmK)

```python
# import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
print df.groupby(['Team','Year']).groups
```

其输出如下 −

```
{('Kings', 2014): Int64Index([4], dtype='int64'),
('Royals', 2014): Int64Index([9], dtype='int64'),
('Riders', 2014): Int64Index([0], dtype='int64'),
('Riders', 2015): Int64Index([1], dtype='int64'),
('Kings', 2016): Int64Index([6], dtype='int64'),
('Riders', 2016): Int64Index([8], dtype='int64'),
('Riders', 2017): Int64Index([11], dtype='int64'),
('Devils', 2014): Int64Index([2], dtype='int64'),
('Devils', 2015): Int64Index([3], dtype='int64'),
('kings', 2015): Int64Index([5], dtype='int64'),
('Royals', 2015): Int64Index([10], dtype='int64'),
('Kings', 2017): Int64Index([7], dtype='int64')}
```

### 遍历组

有了 `groupby` 对象，我们可以像遍历 `itertools.obj` 一样遍历该对象。

[在线演示](http://tpcg.io/01BI3V)

```python
# import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
grouped = df.groupby('Year')

for name,group  in grouped:
   print name
   print  group
```

其输出如下 −

```
2014
Points  Rank     Team   Year
0     876     1   Riders   2014
2     863     2   Devils   2014
4     741     3   Kings    2014
9     701     4   Royals   2014

2015
Points  Rank     Team   Year
1     789     2   Riders   2015
3     673     3   Devils   2015
5     812     4    kings   2015
10    804     1   Royals   2015

2016
Points  Rank     Team   Year
6     756     1    Kings   2016
8     694     2   Riders   2016

2017
Points  Rank    Team   Year
7     788     1   Kings   2017
11    690     2  Riders   2017
```

默认情况下，`groupby` 对象的标签名称与组名称相同。

### 选择组

使用 `get_group()` 方法，我们可以选择单个组。

[在线演示](http://tpcg.io/kPn3xQ)

```python
# import the pandas library
import pandas as pd

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
grouped = df.groupby('Year')
print grouped.get_group(2014)
```

其输出如下 −

```
Points  Rank     Team    Year
0     876     1   Riders    2014
2     863     2   Devils    2014
4     741     3   Kings     2014
9     701     4   Royals    2014
```

### 聚合

聚合函数为每个组返回一个聚合值。一旦创建了 `group by` 对象，就可以对分组数据执行多个聚合操作。

一个明显的方法是通过 `aggregate` 或等效的 `agg` 方法进行聚合 −

[在线演示](http://tpcg.io/XWUrDZ)

```python
# import the pandas library
import pandas as pd
import numpy as np

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
   'Points':[876,789,863,673,741,812,756,788,694,701,804,690]}

df = pd.DataFrame(ipl_data)
grouped = df.groupby('Year')
print grouped['Points'].agg(np.mean)
```

其输出如下 −

```
Year
2014   795.25
2015   769.50
2016   725.00
2017   739.00
Name: Points, dtype: float64
```

查看每个组大小的另一种方法是应用 `size()` 函数 −

[在线演示](http://tpcg.io/xD38fT)

```python
import pandas as pd
import numpy as np

ipl_data =  {'Team':  ['Riders',  'Riders',  'Devils',  'Devils',  'Kings',
   'kings',  'Kings',  'Kings',  'Riders',  'Royals',  'Royals',  'Riders'],
   'Rank':  [1,  2,  2,  3,  3,4  ,1  ,1,2  ,  4,1,2],
   'Year':  [2014,2015,2014,2015,2014,2015,2016,2017,2016,2014,2015,2017],
```



# Pandas 数据处理与合并操作

## 聚合操作

### 多重聚合函数

使用分组后的 Series，可以传递函数列表或字典进行聚合，并生成 DataFrame 作为输出。

[在线演示](http://tpcg.io/nwvQqu)

```python
# import the pandas library
import pandas as pd
import numpy as np

ipl_data = {'Team': ['Riders', 'Riders', 'Devils', 'Devils', 'Kings',
   'kings', 'Kings', 'Kings', 'Riders', 'Royals', 'Royals', 'Riders'],
   'Rank': [1, 2, 2, 3, 3, 4, 1, 1, 2, 4, 1, 2],
   'Year': [2014, 2015, 2014, 2015, 2014, 2015, 2016, 2017, 2016, 2014, 2015, 2017],
   'Points': [876, 789, 863, 673, 741, 812, 756, 788, 694, 701, 804, 690]}

df = pd.DataFrame(ipl_data)
grouped = df.groupby('Team')
print grouped['Points'].agg([np.sum, np.mean, np.std])
```

输出结果如下：

```
Team      sum      mean          std
Devils   1536   768.000000   134.350288
Kings    2285   761.666667    24.006943
Riders   3049   762.250000    88.567771
Royals   1505   752.500000    72.831998
kings     812   812.000000          NaN
```

## 转换操作

对分组或列进行转换，返回一个与被分组对象索引大小相同的对象。因此，转换应返回与分组块大小相同的结果。

[在线演示](http://tpcg.io/x0VSXB)

```python
# import the pandas library
import pandas as pd
import numpy as np

ipl_data = {'Team': ['Riders', 'Riders', 'Devils', 'Devils', 'Kings',
   'kings', 'Kings', 'Kings', 'Riders', 'Royals', 'Royals', 'Riders'],
   'Rank': [1, 2, 2, 3, 3, 4, 1, 1, 2, 4, 1, 2],
   'Year': [2014, 2015, 2014, 2015, 2014, 2015, 2016, 2017, 2016, 2014, 2015, 2017],
   'Points': [876, 789, 863, 673, 741, 812, 756, 788, 694, 701, 804, 690]}

df = pd.DataFrame(ipl_data)
grouped = df.groupby('Team')
score = lambda x: (x - x.mean()) / x.std() * 10
print grouped.transform(score)
```

输出结果如下：

```
Points        Rank        Year
0   12.843272  -15.000000  -11.618950
1    3.020286    5.000000   -3.872983
2    7.071068   -7.071068   -7.071068
3   -7.071068    7.071068    7.071068
4   -8.608621   11.547005  -10.910895
5         NaN          NaN          NaN
6   -2.360428   -5.773503    2.182179
7   10.969049   -5.773503    8.728716
8   -7.705963    5.000000    3.872983
9   -7.071068    7.071068   -7.071068
10   7.071068   -7.071068    7.071068
11  -8.157595    5.000000   11.618950
```

## 过滤操作

过滤根据定义的标准筛选数据，并返回数据子集。使用 `filter()` 函数进行过滤。

[在线演示](http://tpcg.io/k5yavG)

```python
import pandas as pd
import numpy as np

ipl_data = {'Team': ['Riders', 'Riders', 'Devils', 'Devils', 'Kings',
   'kings', 'Kings', 'Kings', 'Riders', 'Royals', 'Royals', 'Riders'],
   'Rank': [1, 2, 2, 3, 3, 4, 1, 1, 2, 4, 1, 2],
   'Year': [2014, 2015, 2014, 2015, 2014, 2015, 2016, 2017, 2016, 2014, 2015, 2017],
   'Points': [876, 789, 863, 673, 741, 812, 756, 788, 694, 701, 804, 690]}

df = pd.DataFrame(ipl_data)
print df.groupby('Team').filter(lambda x: len(x) >= 3)
```

输出结果如下：

```
Points  Rank     Team   Year
0      876     1   Riders   2014
1      789     2   Riders   2015
4      741     3   Kings    2014
6      756     1   Kings    2016
7      788     1   Kings    2017
8      694     2   Riders   2016
11     690     2   Riders   2017
```

在上述过滤条件中，我们要求返回在 IPL 中参赛三次或以上的队伍。

## 第 21 章：合并/连接

Pandas 提供了功能齐全、高性能的内存连接操作，其惯用法与 SQL 等关系数据库非常相似。

Pandas 提供了一个函数 `merge`，作为所有标准数据库连接操作的入口点：

```python
pd.merge(left, right, how='inner', on=None, left_on=None, right_on=None,
left_index=False, right_index=False, sort=True)
```

其中使用了以下参数：

1. `left` - 一个 DataFrame 对象。
2. `right` - 另一个 DataFrame 对象。
3. `on` - 要连接的列（名称）。必须在左右 DataFrame 对象中都存在。
4. `left_on` - 左 DataFrame 中用作键的列。可以是列名或长度等于 DataFrame 长度的数组。
5. `right_on` - 右 DataFrame 中用作键的列。可以是列名或长度等于 DataFrame 长度的数组。
6. `left_index` - 如果为 True，则使用左 DataFrame 的索引（行标签）作为连接键。对于具有 MultiIndex（层次结构）的 DataFrame，级别数必须与右 DataFrame 的连接键数匹配。
7. `right_index` - 与 `left_index` 用法相同，但用于右 DataFrame。
8. `how` - 可以是 `'left'`、`'right'`、`'outer'`、`'inner'` 之一。默认为 inner。每种方法如下所述。
9. `sort` - 按连接键的字典顺序对结果 DataFrame 排序。默认为 True，设置为 False 在许多情况下会显著提高性能。

现在让我们创建两个不同的 DataFrame 并对其执行合并操作。

[在线演示](http://tpcg.io/ZELvxb)

```python
# import the pandas library
import pandas as pd

left = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Alex', 'Amy', 'Allen', 'Alice', 'Ayoung'],
   'subject_id': ['sub1', 'sub2', 'sub4', 'sub6', 'sub5']})

right = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Billy', 'Brian', 'Bran', 'Bryce', 'Betty'],
   'subject_id': ['sub2', 'sub4', 'sub3', 'sub6', 'sub5']})

print left
print right
```

输出结果如下：

```
Name  id   subject_id
0   Alex   1         sub1
1    Amy   2         sub2
2  Allen   3         sub4
3  Alice   4         sub6
4  Ayoung  5         sub5

Name  id   subject_id
0  Billy   1         sub2
1  Brian   2         sub4
2  Brand    3         sub3
3  Bryce   4         sub6
4  Betty   5         sub5
```

### 在键上合并两个 DataFrame

[在线演示](http://tpcg.io/AO704f)

```python
import pandas as pd

left = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Alex', 'Amy', 'Allen', 'Alice', 'Ayoung'],
   'subject_id': ['sub1', 'sub2', 'sub4', 'sub6', 'sub5']})

right = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Billy', 'Brian', 'Bran', 'Bryce', 'Betty'],
   'subject_id': ['sub2', 'sub4', 'sub3', 'sub6', 'sub5']})

print pd.merge(left, right, on='id')
```

输出结果如下：

```
Name_x   id  subject_id_x   Name_y   subject_id_y
0  Alex     1          sub1    Billy           sub2
1  Amy      2          sub2    Brian           sub4
2  Allen    3          sub4     Bran           sub3
3  Alice    4          sub6    Bryce           sub6
4  Ayoung   5          sub5    Betty           sub5
```

### 在多个键上合并两个 DataFrame

[在线演示](http://tpcg.io/1dIrAb)

```python
import pandas as pd

left = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Alex', 'Amy', 'Allen', 'Alice', 'Ayoung'],
   'subject_id': ['sub1', 'sub2', 'sub4', 'sub6', 'sub5']})

right = pd.DataFrame({
   'id': [1, 2, 3, 4, 5],
   'Name': ['Billy', 'Brian', 'Bran', 'Bryce', 'Betty'],
   'subject_id': ['sub2', 'sub4', 'sub3', 'sub6', 'sub5']})

print pd.merge(left, right, on=['id', 'subject_id'])
```

输出结果如下：

```
Name_x   id   subject_id   Name_y
0    Alice    4         sub6    Bryce
1   Ayoung    5         sub5    Betty
```

### 使用 `how` 参数合并

`merge` 的 `how` 参数指定如何确定要包含在结果表中的键。如果键组合在左表或右表中都不存在，则连接表中的值将为 NA。

以下是 `how` 选项及其等效 SQL 名称的摘要：



# Pandas 合并与连接

## 合并方法

| 合并方法 | SQL 等效操作 | 描述 |
| :--- | :--- | :--- |
| left | LEFT OUTER JOIN | 使用左对象的键 |
| right | RIGHT OUTER JOIN | 使用右对象的键 |
| outer | FULL OUTER JOIN | 使用键的并集 |
| inner | INNER JOIN | 使用键的交集 |

## 左连接

[在线演示](http://tpcg.io/dh1jjG)

```python
import pandas as pd

left = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5']})

right = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5']})

print pd.merge(left, right, on='subject_id', how='left')
```

其输出如下 −

```
Name_x   id_x   subject_id   Name_y   id_y
0     Alex      1         sub1      NaN    NaN
1      Amy      2         sub2    Billy    1.0
2    Allen      3         sub4    Brian    2.0
3    Alice      4         sub6    Bryce    4.0
4   Ayoung      5         sub5    Betty    5.0
```

## 右连接

[在线演示](http://tpcg.io/j3Hfa8)

```python
import pandas as pd

left = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5']})

right = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5']})

print pd.merge(left, right, on='subject_id', how='right')
```

其输出如下 −

```
Name_x  id_x   subject_id   Name_y   id_y
0      Amy   2.0         sub2    Billy      1
1    Allen   3.0         sub4    Brian      2
2    Alice   4.0         sub6    Bryce      4
3   Ayoung   5.0         sub5    Betty      5
4      NaN   NaN         sub3     Bran      3
```

## 外连接

[在线演示](http://tpcg.io/EmK4fw)

```python
import pandas as pd

left = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5']})

right = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5']})

print pd.merge(left, right, how='outer', on='subject_id')
```

其输出如下 −

```
Name_x  id_x   subject_id   Name_y   id_y
0     Alex   1.0         sub1      NaN    NaN
1      Amy   2.0         sub2    Billy    1.0
2    Allen   3.0         sub4    Brian    2.0
3    Alice   4.0         sub6    Bryce    4.0
4   Ayoung   5.0         sub5    Betty    5.0
5      NaN   NaN         sub3     Bran    3.0
```

## 内连接

连接操作将基于索引执行。连接操作遵循被调用的对象。因此，`a.join(b)` 不等于 `b.join(a)`。

[在线演示](http://tpcg.io/FSfHCD)

```python
import pandas as pd

left = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5']})

right = pd.DataFrame({
   'id':[1,2,3,4,5],
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5']})

print pd.merge(left, right, on='subject_id', how='inner')
```

其输出如下 −

```
Name_x   id_x   subject_id   Name_y   id_y
0      Amy      2         sub2    Billy      1
1    Allen      3         sub4    Brian      2
2    Alice      4         sub6    Bryce      4
3   Ayoung      5         sub5    Betty      5
```

# 第 22 章：连接

Pandas 提供了多种便捷的工具，用于轻松组合 Series、DataFrame 和 Panel 对象。

```python
pd.concat(objs,axis=0,join='outer',join_axes=None,
ignore_index=False)
```

1.  `objs` − 这是 Series、DataFrame 或 Panel 对象的序列或映射。
2.  `axis` − {0, 1, ...}，默认为 0。这是要沿其连接的轴。
3.  `join` − {‘inner’, ‘outer’}，默认为 ‘outer’。如何处理其他轴上的索引。outer 表示并集，inner 表示交集。
4.  `ignore_index` − 布尔值，默认为 False。如果为 True，则不使用连接轴上的索引值。结果轴将被标记为 0, ..., n - 1。
5.  `join_axes` − 这是 Index 对象的列表。用于其他 (n-1) 个轴的特定索引，而不是执行内部/外部集合逻辑。

## 连接对象

`concat` 函数承担了沿一个轴执行连接操作的所有繁重工作。让我们创建不同的对象并进行连接。

[在线演示](http://tpcg.io/PSnGQT)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print pd.concat([one,two])
```

其输出如下 −

```
Marks_scored     Name   subject_id
1             98     Alex         sub1
2             90      Amy         sub2
3             87    Allen         sub4
4             69    Alice         sub6
5             78   Ayoung         sub5
1             89    Billy         sub2
2             80    Brian         sub4
3             79     Bran         sub3
4             97    Bryce         sub6
5             88    Betty         sub5
```

假设我们想为分割后的 DataFrame 的每个部分关联特定的键。我们可以通过使用 `keys` 参数来实现 −

[在线演示](http://tpcg.io/a2gIJx)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print pd.concat([one,two],keys=['x','y'])
```

其输出如下 −

```
x  1  98    Alex    sub1
2  90    Amy     sub2
3  87    Allen   sub4
4  69    Alice   sub6
5  78    Ayoung  sub5
y  1  89    Billy   sub2
2  80    Brian   sub4
3  79    Bran    sub3
4  97    Bryce   sub6
5  88    Betty   sub5
```

结果的索引是重复的；每个索引都被重复。

如果结果对象需要遵循自己的索引，请将 `ignore_index` 设置为 True。

[在线演示](http://tpcg.io/zTxEI1)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print pd.concat([one,two],keys=['x','y'],ignore_index=True)
```

其输出如下 −

```
Marks_scored     Name    subject_id
0             98     Alex          sub1
1             90      Amy          sub2
2             87    Allen          sub4
3             69    Alice          sub6
4             78   Ayoung          sub5
5             89    Billy          sub2
6             80    Brian          sub4
7             79     Bran          sub3
8             97    Bryce          sub6
9             88    Betty          sub5
```

请注意，索引完全改变，并且键也被覆盖。

如果需要沿 `axis=1` 添加两个对象，则新列将被追加。

[在线演示](http://tpcg.io/r7PsfE)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
```



# Pandas 数据操作与时间序列

## 数据连接

### 使用 `concat` 连接

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print pd.concat([one,two],axis=1)
```

输出如下：

```
Marks_scored    Name  subject_id   Marks_scored    Name   subject_id
1           98      Alex      sub1         89         Billy         sub2
2           90       Amy      sub2         80         Brian         sub4
3           87     Allen      sub4         79          Bran         sub3
4           69     Alice      sub6         97         Bryce         sub6
5           78    Ayoung      sub5         88         Betty         sub5
```

### 使用 `append` 连接

`Series` 和 `DataFrame` 上的 `append` 实例方法是 `concat` 的一个有用快捷方式。这些方法实际上早于 `concat`。它们沿 `axis=0`（即索引）进行连接。

[在线演示](http://tpcg.io/8vNz5e)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print one.append(two)
```

输出如下：

```
Marks_scored    Name  subject_id
1           98      Alex      sub1
2           90       Amy      sub2
3           87     Allen      sub4
4           69     Alice      sub6
5           78    Ayoung      sub5
1           89     Billy      sub2
2           80     Brian      sub4
3           79      Bran      sub3
4           97     Bryce      sub6
5           88     Betty      sub5
```

`append` 函数也可以接受多个对象。

[在线演示](http://tpcg.io/q53ZU5)

```python
import pandas as pd

one = pd.DataFrame({
   'Name':  ['Alex',  'Amy',  'Allen',  'Alice',  'Ayoung'],
   'subject_id':['sub1','sub2','sub4','sub6','sub5'],
   'Marks_scored':[98,90,87,69,78]},
   index=[1,2,3,4,5])

two = pd.DataFrame({
   'Name':  ['Billy',  'Brian',  'Bran',  'Bryce',  'Betty'],
   'subject_id':['sub2','sub4','sub3','sub6','sub5'],
   'Marks_scored':[89,80,79,97,88]},
   index=[1,2,3,4,5])

print one.append([two,one,two])
```

输出如下：

```
Marks_scored   Name    subject_id
1           98     Alex          sub1
2           90      Amy          sub2
3           87    Allen          sub4
4           69    Alice          sub6
5           78   Ayoung          sub5
1           89    Billy          sub2
2           80    Brian          sub4
3           79     Bran          sub3
4           97    Bryce          sub6
5           88    Betty          sub5
1           98     Alex          sub1
2           90      Amy          sub2
3           87    Allen          sub4
4           69    Alice          sub6
5           78   Ayoung          sub5
1           89    Billy          sub2
2           80    Brian          sub4
3           79     Bran          sub3
4           97    Bryce          sub6
5           88    Betty          sub5
```

## 时间序列

Pandas 提供了一套强大的工具来处理时间序列数据，尤其是在金融领域。在处理时间序列数据时，我们经常会遇到以下情况：

1.  生成时间序列
2.  将时间序列转换为不同的频率

Pandas 提供了一套相对紧凑且自包含的工具集来执行上述任务。

### 获取当前时间

`datetime.now()` 返回当前日期和时间。

[在线演示](http://tpcg.io/kWwYGQ)

```python
import pandas as pd

print pd.datetime.now()
```

输出如下：

```
2017-05-11 06:10:13.393147
```

### 创建时间戳

时间戳数据是最基本的时间序列数据类型，它将值与时间点关联起来。对于 pandas 对象，这意味着使用时间点。让我们看一个例子。

[在线演示](http://tpcg.io/rh2RRm)

```python
import pandas as pd

print pd.Timestamp('2017-03-01')
```

输出如下：

```
2017-03-01 00:00:00
```

也可以转换整数或浮点数纪元时间。这些的默认单位是纳秒（因为时间戳就是这样存储的）。然而，纪元时间通常以其他单位存储，可以指定这些单位。让我们看另一个例子。

[在线演示](http://tpcg.io/GycKXv)

```python
import pandas as pd

print pd.Timestamp(1587687255,unit='s')
```

输出如下：

```
2020-04-24 00:14:15
```

### 创建时间范围

[在线演示](http://tpcg.io/VkRCo2)

```python
import pandas as pd

print pd.date_range("11:00",  "13:30", freq="30min").time
```

输出如下：

```
[datetime.time(11, 0) datetime.time(11, 30) datetime.time(12, 0)
datetime.time(12, 30) datetime.time(13, 0) datetime.time(13, 30)]
```

### 更改时间频率

[在线演示](http://tpcg.io/ibTECB)

```python
import pandas as pd

print pd.date_range("11:00",  "13:30", freq="H").time
```

输出如下：

```
[datetime.time(11, 0) datetime.time(12, 0) datetime.time(13, 0)]
```

### 转换为时间戳

要将类似日期的对象（例如字符串、纪元时间或混合类型）的 `Series` 或类列表对象转换为时间戳，可以使用 `to_datetime` 函数。当传入 `Series` 时，它返回一个 `Series`（具有相同的索引），而类列表对象则转换为 `DatetimeIndex`。请看以下示例。

[在线演示](http://tpcg.io/OdHJ5x)

```python
import pandas as pd

print pd.to_datetime(pd.Series(['Jul 31, 2009','2010-01-10',  None]))
```

输出如下：

```
0  2009-07-31
1  2010-01-10
2         NaT
dtype: datetime64[ns]
```

`NaT` 表示 "Not a Time"（相当于 `NaN`）。

让我们再看一个例子。

[在线演示](http://tpcg.io/nIQJj7)

```python
import pandas as pd

print pd.to_datetime(['2005/11/23',  '2010.12.31',  None])
```

输出如下：

```
DatetimeIndex(['2005-11-23', '2010-12-31', 'NaT'], dtype='datetime64[ns]', freq
```

## 日期功能

作为时间序列的扩展，日期功能在金融数据分析中扮演着重要角色。在处理日期数据时，我们经常会遇到以下情况：

1.  生成日期序列
2.  将日期序列转换为不同的频率

### 创建日期范围

使用 `date.range()` 函数，通过指定周期和频率，我们可以创建日期序列。默认情况下，范围的频率是天。

[在线演示](http://tpcg.io/74AmP0)

```python
import pandas as pd

print pd.date_range('1/1/2011', periods=5)
```

输出如下：

```
DatetimeIndex(['2011-01-01', '2011-01-02', '2011-01-03', '2011-01-04', '2011-01-05'],
              dtype='datetime64[ns]', freq='D')
```

### 更改日期频率

[在线演示](http://tpcg.io/axPu73)

```python
import pandas as pd

print pd.date_range('1/1/2011', periods=5,freq='M')
```

输出如下：

```
DatetimeIndex(['2011-01-31', '2011-02-28', '2011-03-31', '2011-04-30', '2011-05-31'],
              dtype='datetime64[ns]', freq='M')
```

### `bdate_range`

`bdate_range()` 代表工作日日期范围。与 `date_range()` 不同，它排除了星期六和星期日。

[在线演示](http://tpcg.io/0DNJwl)

```python
import pandas as pd

print pd.date_range('1/1/2011', periods=5)
```

输出如下：

```
DatetimeIndex(['2011-01-01', '2011-01-02', '2011-01-03', '2011-01-04', '2011-01-05'],
              dtype='datetime64[ns]', freq='D')
```

请注意，在 3 月 3 日之后，日期跳到了 3 月 6 日，排除了 4 日和 5 日。请查看日历确认这些日期。

像 `date_range` 和 `bdate_range` 这样的便捷函数使用了多种频率别名。`date_range` 的默认频率是日历日，而 `bdate_range` 的默认频率是工作日。

[在线演示](http://tpcg.io/W8n6Ol)

```python
import pandas as pd

start = pd.datetime(2011,  1,  1)
end  = pd.datetime(2011,  1,  5)
print pd.date_range(start,  end)
```

输出如下：

```
DatetimeIndex(['2011-01-01', '2011-01-02', '2011-01-03', '2011-01-04', '2011-01-05'],
              dtype='datetime64[ns]', freq='D')
```

### 偏移别名

许多字符串别名被赋予了常用的时间序列频率。我们将这些别名称为偏移别名。

| 别名 | 描述 | 别名 | 描述 |
| --- | --- | --- | --- |



| B | 工作日频率 | BQS | 工作季度开始频率 |
|---|---|---|---|
| D | 日历日频率 | A | 年度（年）结束频率 |
| W | 每周频率 | BA | 工作年结束频率 |
| M | 月末频率 | BAS | 工作年开始频率 |
| SM | 半月末频率 | BH | 工作小时频率 |
| BM | 工作月末频率 | H | 小时频率 |
| MS | 月初频率 | T, min | 分钟频率 |
| SMS | SMS 半月初频率 | S | 秒频率 |
| BMS | 工作月初频率 | L, ms | 毫秒 |
| Q | 季度末频率 | U, us | 微秒 |
| BQ | 工作季度末频率 | N | 纳秒 |
| QS | 季度开始频率 |  |  |

## 第 24 章：时间差

时间差是时间上的差异，以不同的单位表示，例如天、小时、分钟、秒。它们可以是正数也可以是负数。

我们可以使用各种参数创建 `Timedelta` 对象，如下所示 −

### 字符串

通过传递字符串字面量，我们可以创建一个时间差对象。

[在线演示](http://tpcg.io/Ehzwrs)

```python
import pandas as pd

print pd.Timedelta('2 days 2 hours 15 minutes 30 seconds')
```

其输出如下 −

```
2 days 02:15:30
```

### 整数

通过传递带有单位的整数值，参数可以创建一个 `Timedelta` 对象。

[在线演示](http://tpcg.io/FD2u3g)

```python
import pandas as pd

print pd.Timedelta(6,unit='h')
```

其输出如下 −

```
0 days 06:00:00
```

### 数据偏移量

数据偏移量，例如 - 周、天、小时、分钟、秒、毫秒、微秒、纳秒，也可以在构造中使用。

[在线演示](http://tpcg.io/fZkuuu)

```python
import pandas as pd

print pd.Timedelta(days=2)
```

其输出如下 −

```
2 days 00:00:00
```

### `to_timedelta()`

使用顶级的 `pd.to_timedelta`，你可以将标量、数组、列表或系列从可识别的时间差格式/值转换为 `Timedelta` 类型。如果输入是 `Series`，它将构造一个 `Series`；如果输入是标量类，则构造一个标量；否则将输出一个 `TimedeltaIndex`。

[在线演示](http://tpcg.io/6qUIdb)

```python
import pandas as pd

print pd.Timedelta(days=2)
```

其输出如下 −

```
2 days 00:00:00
```

### 操作

你可以对 `Series`/ `DataFrames` 进行操作，并通过对 `datetime64[ns]` `Series` 或 `Timestamps` 进行减法操作来构造 `timedelta64[ns]` `Series`。

现在让我们创建一个包含 `Timedelta` 和 datetime 对象的 `DataFrame`，并对其执行一些算术运算 −

[在线演示](http://tpcg.io/Dp1KmQ)

```python
import pandas as pd

s = pd.Series(pd.date_range('2012-1-1', periods=3, freq='D'))

td = pd.Series([ pd.Timedelta(days=i)  for i in range(3)  ])

df = pd.DataFrame(dict(A = s, B = td))

print df
```

其输出如下 −

```
A      B
0  2012-01-01 0 days
1  2012-01-02 1 days
2  2012-01-03 2 days
```

### 加法操作

[在线演示](http://tpcg.io/IFSqGP)

```python
import pandas as pd

s = pd.Series(pd.date_range('2012-1-1', periods=3, freq='D'))

td = pd.Series([ pd.Timedelta(days=i)  for i in range(3)  ])

df = pd.DataFrame(dict(A = s, B = td))

df['C']=df['A']+df['B']

print df
```

其输出如下 −

```
A      B          C
0 2012-01-01 0 days 2012-01-01
1 2012-01-02 1 days 2012-01-03
2 2012-01-03 2 days 2012-01-05
```

### 减法操作

[在线演示](http://tpcg.io/HG0Ggw)

```python
import pandas as pd

s = pd.Series(pd.date_range('2012-1-1', periods=3, freq='D'))

td = pd.Series([ pd.Timedelta(days=i)  for i in range(3)  ])

df = pd.DataFrame(dict(A = s, B = td))

df['C']=df['A']+df['B']

df['D']=df['C']+df['B']

print df
```

其输出如下 −

```
A      B          C          D
0 2012-01-01 0 days 2012-01-01 2012-01-01
1 2012-01-02 1 days 2012-01-03 2012-01-04
2 2012-01-03 2 days 2012-01-05 2012-01-07
```

## 第 25 章：分类数据

在实时数据中，数据通常包含重复的文本列。性别、国家和代码等特征总是重复的。这些是分类数据的例子。

分类变量只能取有限且通常是固定数量的可能值。除了固定长度外，分类数据可能有顺序，但不能执行数值运算。分类是 Pandas 的一种数据类型。

分类数据类型在以下情况下很有用 −

1.  仅由少数不同值组成的字符串变量。将这样的字符串变量转换为分类变量将节省一些内存。

2.  变量的词法顺序与逻辑顺序（“一”、“二”、“三”）不同。通过转换为分类并指定类别的顺序，排序和最小/最大值将使用逻辑顺序而不是词法顺序。

3.  作为向其他 Python 库发出的信号，表明此列应被视为分类变量（例如，使用合适的统计方法或绘图类型）。

### 对象创建

分类对象可以通过多种方式创建。不同的方式如下所述 −

#### category

在 pandas 对象创建中指定 `dtype` 为 `"category"`。

[在线演示](http://tpcg.io/DOLnqE)

```python
import pandas as pd

s = pd.Series(["a","b","c","a"], dtype="category")

print s
```

其输出如下 −

```
0  a
1  b
2  c
3  a
dtype: category
Categories (3, object): [a, b, c]
```

传递给系列对象的元素数量是四个，但类别只有三个。在输出 `Categories` 中观察相同情况。

#### `pd.Categorical`

使用标准的 pandas `Categorical` 构造函数，我们可以创建一个分类对象。

`pandas.Categorical(values, categories, ordered)`

让我们举个例子 −

[在线演示](http://tpcg.io/c7R0OA)

```python
import pandas as pd

cat = pd.Categorical(['a',  'b',  'c',  'a',  'b',  'c'])

print cat
```

其输出如下 −

```
[a, b, c, a, b, c]
Categories (3, object): [a, b, c]
```

让我们再看一个例子 −

[在线演示](http://tpcg.io/YfMzIr)

```python
import pandas as pd

cat = cat=pd.Categorical(['a','b','c','a','b','c','d'],  ['c',  'b',  'a'])

print cat
```

其输出如下 −

```
[a, b, c, a, b, c, NaN]
Categories (3, object): [c, b, a]
```

这里，第二个参数表示类别。因此，任何不在类别中的值都将被视为 `NaN`。

现在，看看下面的例子 −

[在线演示](http://tpcg.io/SCV9Ja)

```python
import pandas as pd

cat = cat=pd.Categorical(['a','b','c','a','b','c','d'],  ['c',  'b',  'a'],ordered=True)

print cat
```

其输出如下 −

```
[a, b, c, a, b, c, NaN]
Categories (3, object): [c < b < a]
```

从逻辑上讲，顺序意味着 `a` 大于 `b`，`b` 大于 `c`。

### 描述

在分类数据上使用 `.describe()` 命令，我们得到与字符串类型的 `Series` 或 `DataFrame` 类似的输出。

[在线演示](http://tpcg.io/TdbptQ)

```python
import pandas as pd

import numpy as np

cat = pd.Categorical(["a",  "c",  "c", np.nan], categories=["b",  "a",  "c"])

df = pd.DataFrame({"cat":cat,  "s":["a",  "c",  "c", np.nan]})

print df.describe()

print df["cat"].describe()
```

其输出如下 −

```
cat s
count    3 3
unique   2 2
top      c c
freq     2 2
count     3
unique    2
top       c
freq      2
Name: cat, dtype: object
```

### 获取类别的属性

`obj.cat.categories` 命令用于获取对象的类别。

[在线演示](http://tpcg.io/a9QCSb)

```python
import pandas as pd

import numpy as np

s = pd.Categorical(["a",  "c",  "c", np.nan], categories=["b",  "a",  "c"])

print s.categories
```

其输出如下 −

```
Index([u'b', u'a', u'c'], dtype='object')
```

`obj.ordered` 命令用于获取对象的顺序。

[在线演示](http://tpcg.io/ZYFaLm)

```python
import pandas as pd

import numpy as np

cat = pd.Categorical(["a",  "c",  "c", np.nan], categories=["b",  "a",  "c"])

print cat.ordered
```

其输出如下 −

```
False
```

该函数返回 `False`，因为我们没有指定任何顺序。

### 重命名类别

重命名类别是通过向 `series.cat.categories` `series.cat.categories` 属性分配新值来完成的。

[在线演示](http://tpcg.io/sPBOCX)

```python
import pandas as pd

s = pd.Series(["a","b","c","a"], dtype="category")
```



# 分类数据操作

`s.cat.categories = ["Group %s" % g for g in s.cat.categories]`

`print s.cat.categories`

其输出如下 −

```
Index([Group a', Group b', Group c'], dtype='object')
```

初始类别 `[a,b,c]` 通过对象的 `s.cat.categories` 属性进行了更新。

## 添加新类别

使用 `Categorical.add.categories()` 方法，可以添加新的类别。

[在线演示](http://tpcg.io/o1qlKd)

```python
import pandas as pd

s = pd.Series(["a","b","c","a"], dtype="category")

s = s.cat.add_categories([4])

print s.cat.categories
```

其输出如下 −

```
Index([u'a', u'b', u'c', 4], dtype='object')
```

## 移除类别

使用 `Categorical.remove_categories()` 方法，可以移除不需要的类别。

[在线演示](http://tpcg.io/pIPR0V)

```python
import pandas as pd

s = pd.Series(["a","b","c","a"], dtype="category")

print ("Original object:")

print s

print ("After removal:")

print s.cat.remove_categories("a")
```

其输出如下 −

```
Original object:

0  a

1  b

2  c

3  a

dtype: category

Categories (3, object): [a, b, c]

After removal:

0  NaN

1  b

2  c

3  NaN

dtype: category

Categories (2, object): [b, c]
```

## 分类数据的比较

分类数据与其他对象的比较在三种情况下是可能的 −

1.  与长度相同的类列表对象（`list`、`Series`、`array` 等）进行相等性（`==` 和 `!=`）比较。

2.  当 `ordered==True` 且类别相同时，分类数据与另一个分类 `Series` 进行所有比较（`==`、`!=`、`>`、`>=`、`<` 和 `<=`）。

3.  分类数据与标量进行所有比较。

请看以下示例 −

[在线演示](http://tpcg.io/rxoqQT)

```python
import pandas as pd

cat = pd.Series([1,2,3]).astype("category", categories=[1,2,3], ordered=True)

cat1 = pd.Series([2,2,2]).astype("category", categories=[1,2,3], ordered=True)

print cat>cat1
```

其输出如下 −

```
0  False

1  False

2  True

dtype: bool
```

# 第 26 章：可视化

## 基础绘图：plot

`Series` 和 `DataFrame` 上的此功能只是 `matplotlib` 库 `plot()` 方法的一个简单包装器。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(10,4),index=pd.date_range('1/1/2000',

   periods=10), columns=list('ABCD'))

df.plot()
```

其输出如下 −

![基础绘图](img/image_rsrc67V.jpg)

如果索引由日期组成，它会调用 `gct().autofmt_xdate()` 来格式化 x 轴，如上图所示。

我们可以使用 `x` 和 `y` 关键字来绘制一列对另一列的图。

绘图方法允许使用除默认折线图之外的少数几种绘图样式。这些方法可以作为 `plot()` 的 `kind` 关键字参数提供。这些包括 −

1.  `bar` 或 `bath` 用于条形图

2.  `hist` 用于直方图

3.  `box` 用于箱线图

4.  `'area'` 用于面积图

5.  `'scatter'` 用于散点图

### 条形图

现在让我们通过创建一个条形图来看看它是什么。条形图可以通过以下方式创建 −

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.rand(10,4),columns='a','b','c','d')

df.plot.bar()
```

其输出如下 −

![条形图

要生成堆叠条形图，请传递 `stacked=True` −

```python
import pandas as pd

df = pd.DataFrame(np.random.rand(10,4),columns='a','b','c','d')

df.plot.bar(stacked=True)
```

其输出如下 −

![堆叠条形图

要获得水平条形图，请使用 `barh` 方法 −

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.rand(10,4),columns='a','b','c','d')

df.plot.barh(stacked=True)
```

其输出如下 −

![水平条形图

### 直方图

可以使用 `plot.hist()` 方法绘制直方图。我们可以指定分箱的数量。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame({'a':np.random.randn(1000)+1,'b':np.random.randn(1000),'c':

np.random.randn(1000)  -  1}, columns=['a',  'b',  'c'])

df.plot.hist(bins=20)
```

其输出如下 −

![使用 plot.hist() 绘制的直方图](img/image_rsrc67Z.jpg)

要为每一列绘制不同的直方图，请使用以下代码 −

```python
import pandas as pd

import numpy as np

df=pd.DataFrame({'a':np.random.randn(1000)+1,'b':np.random.randn(1000),'c':

np.random.randn(1000)  -  1}, columns=['a',  'b',  'c'])

df.diff.hist(bins=20)
```

其输出如下 −

![按列绘制的直方图](img/image_rsrc680.jpg)

### 箱线图

可以通过调用 `Series.box.plot()` 和 `DataFrame.box.plot()`，或 `DataFrame.boxplot()` 来绘制箱线图，以可视化每列中值的分布。

例如，这是一个箱线图，表示在 `[0,1)` 上均匀随机变量的 10 次观测的五次试验。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.rand(10,  5), columns=['A',  'B',  'C',  'D',  'E'])

df.plot.box()
```

其输出如下 −

![箱线图](img/image_rsrc681.jpg)

### 面积图

可以使用 `Series.plot.area()` 或 `DataFrame.plot.area()` 方法创建面积图。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.rand(10,  4), columns=['a',  'b',  'c',  'd'])

df.plot.area()
```

其输出如下 −

![面积图](img/image_rsrc682.jpg)

### 散点图

可以使用 `DataFrame.plot.scatter()` 方法创建散点图。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.rand(50,  4), columns=['a',  'b',  'c',  'd'])

df.plot.scatter(x='a', y='b')
```

其输出如下 −

![散点图](img/image_rsrc683.jpg)

### 饼图

可以使用 `DataFrame.plot.pie()` 方法创建饼图。

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(3  * np.random.rand(4), index=['a',  'b',  'c',  'd'], columns=['x'])

df.plot.pie(subplots=True)
```

其输出如下 −

![饼图](img/image_rsrc684.jpg)

# 第 27 章：IO 工具

Pandas I/O API 是一组顶级读取器函数，通过 `pd.read_csv()` 等方式访问，通常返回一个 Pandas 对象。

读取文本文件（或平面文件）的两个主力函数是 `read_csv()` 和 `read_table()`。它们都使用相同的解析代码来智能地将表格数据转换为 `DataFrame` 对象 −

```python
pandas.read_csv(filepath_or_buffer, sep=',', delimiter=None, header='infer',

names=None, index_col=None, usecols=None

pandas.read_csv(filepath_or_buffer, sep='\t', delimiter=None, header='infer',

names=None, index_col=None, usecols=None
```

以下是 csv 文件数据的样子 −

```
S.No,Name,Age,City,Salary

1,Tom,28,Toronto,20000

2,Lee,32,HongKong,3000

3,Steven,43,Bay Area,8300

4,Ram,38,Hyderabad,3900
```

将此数据保存为 `temp.csv` 并对其进行操作。

```
S.No,Name,Age,City,Salary

1,Tom,28,Toronto,20000

2,Lee,32,HongKong,3000

3,Steven,43,Bay Area,8300

4,Ram,38,Hyderabad,3900
```

将此数据保存为 `temp.csv` 并对其进行操作。

## read.csv

`read.csv` 从 csv 文件读取数据并创建一个 `DataFrame` 对象。

```python
import pandas as pd

df=pd.read_csv("temp.csv")

print df
```

其输出如下 −

```
S.No     Name   Age       City   Salary

0     1      Tom    28    Toronto    20000

1     2      Lee    32   HongKong     3000

2     3   Steven    43   Bay Area     8300

3     4      Ram    38  Hyderabad     3900
```

### 自定义索引

这指定了 csv 文件中的一列，使用 `index_col` 来自定义索引。

```python
import pandas as pd

df=pd.read_csv("temp.csv",index_col=['S.No'])

print df
```

其输出如下 −

```
S.No   Name   Age       City   Salary

1       Tom    28    Toronto    20000

2       Lee    32   HongKong     3000

3    Steven    43   Bay Area     8300

4       Ram    38  Hyderabad     3900
```

### 转换器

列的 `dtype` 可以作为字典传递。

```python
import pandas as pd

df = pd.read_csv("temp.csv", dtype={'Salary': np.float64})

print df.dtypes
```

其输出如下 −

```
S.No       int64

Name      object

Age        int64

City      object

Salary   float64

dtype: object
```

默认情况下，`Salary` 列的 `dtype` 是 `int`，但结果显示为 `float`，因为我们显式地转换了类型。

因此，数据看起来像浮点数 −

```
S.No   Name   Age      City    Salary
```



# Pandas 数据处理与注意事项

## 数据读取与处理

### 指定列名

使用 `names` 参数指定列名。

```python
import pandas as pd

df=pd.read_csv("temp.csv", names=['a',  'b',  'c','d','e'])

print df
```

输出如下：

```
a        b    c           d        e
0   S.No     Name   Age       City   Salary
1      1      Tom   28     Toronto    20000
2      2      Lee   32    HongKong     3000
3      3   Steven   43    Bay Area     8300
4      4      Ram   38   Hyderabad     3900
```

注意，自定义列名被添加到表头，但文件中的原始表头并未被移除。现在，我们使用 `header` 参数来移除它。

如果表头不在第一行，将行号传递给 `header`。这将跳过前面的行。

```python
import pandas as pd

df=pd.read_csv("temp.csv",names=['a','b','c','d','e'],header=0)

print df
```

输出如下：

```
a        b    c           d        e
0  S.No     Name   Age       City   Salary
1      1      Tom   28     Toronto    20000
2      2      Lee   32    HongKong     3000
3      3   Steven   43    Bay Area     8300
4      4      Ram   38   Hyderabad     3900
```

### 跳过行

`skiprows` 跳过指定的行数。

```python
import pandas as pd

df=pd.read_csv("temp.csv", skiprows=2)

print df
```

输出如下：

```
2      Lee   32    HongKong   3000
0   3   Steven   43    Bay Area   8300
1   4      Ram   38   Hyderabad   3900
```

## 稀疏数据

稀疏对象在数据匹配特定值（NaN / 缺失值，尽管可以选择任何值）时会被“压缩”。一个特殊的 `SparseIndex` 对象跟踪数据被“稀疏化”的位置。这在一个例子中会更有意义。所有标准的 Pandas 数据结构都应用了 `to_sparse` 方法。

[在线演示](http://tpcg.io/DYNVlP)

```python
import pandas as pd

import numpy as np

ts = pd.Series(np.random.randn(10))

ts[2:-2]  = np.nan

sts = ts.to_sparse()

print sts
```

输出如下：

```
0   -0.810497
1   -1.419954
2         NaN
3         NaN
4         NaN
5         NaN
6         NaN
7         NaN
8    0.439240
9   -1.095910
dtype: float64

BlockIndex

Block locations: array([0, 8], dtype=int32)

Block lengths: array([2, 2], dtype=int32)
```

稀疏对象的存在是为了内存效率。

现在假设你有一个大型的 NA DataFrame 并执行以下代码：

[在线演示](http://tpcg.io/6mTwkZ)

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(10000,  4))

df.ix[:9998]  = np.nan

sdf = df.to_sparse()

print sdf.density
```

输出如下：

```
0.0001
```

任何稀疏对象都可以通过调用 `to_dense` 转换回标准的密集形式。

[在线演示](http://tpcg.io/V52l1M)

```python
import pandas as pd

import numpy as np

ts = pd.Series(np.random.randn(10))

ts[2:-2]  = np.nan

sts = ts.to_sparse()

print sts.to_dense()
```

输出如下：

```
0   -0.810497
1   -1.419954
2         NaN
3         NaN
4         NaN
5         NaN
6         NaN
7         NaN
8    0.439240
9   -1.095910
dtype: float64
```

### 稀疏数据类型

稀疏数据应与其密集表示具有相同的数据类型。目前支持 `float64`、`int64` 和布尔类型。根据原始数据类型，`fill_value` 默认值会变化：

*   `float64` − `np.nan`
*   `int64` − `0`
*   `bool` − `False`

让我们执行以下代码来理解这一点：

[在线演示](http://tpcg.io/0ObMVz)

```python
import pandas as pd

import numpy as np

s = pd.Series([1, np.nan, np.nan])

print s

s.to_sparse()

print s
```

输出如下：

```
0   1.0
1   NaN
2   NaN
dtype: float64

0   1.0
1   NaN
2   NaN
dtype: float64
```

## 注意事项与陷阱

注意事项意味着警告，陷阱意味着未预见的问题。

### 在 Pandas 中使用 If/真值语句

Pandas 遵循 numpy 的约定，当你尝试将某些内容转换为布尔值时会引发错误。这发生在 `if` 语句或使用布尔运算符 `and`、`or` 或 `not` 时。结果应该是什么并不明确。它应该是 `True` 因为它不是零长度吗？还是 `False` 因为它包含 `False` 值？这不清楚，因此，Pandas 会引发 `ValueError`。

[在线演示](http://tpcg.io/ruBPNX)

```python
import pandas as pd

if pd.Series([False,  True,  False]):

   print  'I am True'
```

输出如下：

```
ValueError: The truth value of a Series is ambiguous. 

Use a.empty, a.bool() a.item(),a.any() or a.all().
```

在 `if` 条件中，不清楚该如何处理它。错误提示建议使用 `None` 或上述方法之一。

[在线演示](http://tpcg.io/gURfHG)

```python
import pandas as pd

if pd.Series([False,  True,  False]).any():

   print("I am any")
```

输出如下：

```
I am any
```

要在布尔上下文中评估单元素 pandas 对象，请使用 `.bool()` 方法。

[在线演示](http://tpcg.io/vVaYzu)

```python
import pandas as pd

print pd.Series([True]).bool()
```

输出如下：

```
True
```

### 按位布尔运算

按位布尔运算符如 `==` 和 `!=` 将返回一个布尔序列，这几乎总是所需的。

[在线演示](http://tpcg.io/kWMxCZ)

```python
import pandas as pd

s = pd.Series(range(5))

print s==4
```

输出如下：

```
0 False
1 False
2 False
3 False
4 True
dtype: bool
```

### `isin` 操作

这返回一个布尔序列，显示 Series 中的每个元素是否完全包含在传递的值序列中。

[在线演示](http://tpcg.io/S0G1QG)

```python
import pandas as pd

s = pd.Series(list('abc'))

s = s.isin(['a',  'c',  'e'])

print s
```

输出如下：

```
0 True
1 False
2 True
dtype: bool
```

### `reindex` 与 `ix` 陷阱

许多用户会发现自己使用 `ix` 索引功能作为从 Pandas 对象中选择数据的简洁手段。

[在线演示](http://tpcg.io/5lsxj0)

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(6,  4), columns=['one',  'two',  'three',

'four'],index=list('abcdef'))

print df

print df.ix[['b',  'c',  'e']]
```

输出如下：

```
one        two      three       four
a   -1.582025   1.335773   0.961417  -1.272084
b    1.461512   0.111372  -0.072225   0.553058
c   -1.240671   0.762185   1.511936  -0.630920
d   -2.380648  -0.029981   0.196489   0.531714
e    1.846746   0.148149   0.275398  -0.244559
f   -1.842662  -0.933195   2.303949   0.677641

one        two      three       four
b    1.461512   0.111372  -0.072225   0.553058
c   -1.240671   0.762185   1.511936  -0.630920
e    1.846746   0.148149   0.275398  -0.244559
```

当然，在这种情况下，这与使用 `reindex` 方法完全等效。

[在线演示](http://tpcg.io/OCiwNW)

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(6,  4), columns=['one',  'two',  'three',

'four'],index=list('abcdef'))

print df

print df.reindex(['b',  'c',  'e'])
```

输出如下：

```
one        two      three       four
a    1.639081   1.369838   0.261287  -1.662003
b   -0.173359   0.242447  -0.494384   0.346882
c   -0.106411   0.623568   0.282401  -0.916361
d   -1.078791  -0.612607  -0.897289  -1.146893
e    0.465215   1.552873  -1.841959   0.329404
f    0.966022  -0.190077   1.324247   0.678064

one        two      three       four
b   -0.173359   0.242447  -0.494384   0.346882
c   -0.106411   0.623568   0.282401  -0.916361
e    0.465215   1.552873  -1.841959   0.329404
```

有些人可能会据此得出结论，`ix` 和 `reindex` 是 100% 等效的。在整数索引的情况下，这是正确的。例如，上述操作也可以表示为：

[在线演示](http://tpcg.io/q5X8sN)

```python
import pandas as pd

import numpy as np

df = pd.DataFrame(np.random.randn(6,  4), columns=['one',  'two',  'three',

'four'],index=list('abcdef'))

print df

print df.ix[[1,  2,  4]]

print df.reindex([1,  2,  4])
```

输出如下：

```
one        two      three       four
```




a   -1.015695  -0.553847   1.106235  -0.784460

b   -0.527398  -0.518198  -0.710546  -0.512036

c   -0.842803  -1.050374   0.787146   0.205147

d   -1.238016  -0.749554  -0.547470  -0.029045

e   -0.056788   1.063999  -0.767220   0.212476

f    1.139714   0.036159   0.201912   0.710119

one        two      three       four

b   -0.527398  -0.518198  -0.710546  -0.512036

c   -0.842803  -1.050374   0.787146   0.205147

e   -0.056788   1.063999  -0.767220   0.212476

one  two  three  four

1   NaN  NaN    NaN   NaN

2   NaN  NaN    NaN   NaN

4   NaN  NaN    NaN   NaN

需要记住的是，`reindex` 仅执行严格的标签索引。在某些特殊情况下，例如索引同时包含整数和字符串时，这可能会导致一些潜在的意外结果。

## 第 30 章：与 SQL 的比较

由于许多潜在的 Pandas 用户对 SQL 有一定了解，本页旨在提供一些示例，展示如何使用 pandas 执行各种 SQL 操作。

```python
import pandas as pd

url =  'https://raw.github.com/pandasdev/pandas/master/pandas/tests/data/tips.csv'

tips=pd.read_csv(url)

print tips.head()
```

其输出如下 −

```
total_bill   tip      sex  smoker  daytime  size
0        16.99  1.01   Female      No  Sun  Dinner      2
1        10.34  1.66     Male      No  Sun  Dinner      3
2        21.01  3.50     Male      No  Sun  Dinner      3
3        23.68  3.31     Male      No  Sun  Dinner      2
4        24.59  3.61   Female      No  Sun  Dinner      4
```

### SELECT

在 SQL 中，选择是通过逗号分隔的列列表（或使用 `*` 选择所有列）来完成的 −

```sql
SELECT total_bill, tip, smoker, time
FROM tips
LIMIT 5;
```

在 Pandas 中，列选择是通过向 DataFrame 传递列名列表来完成的 −

```python
tips[['total_bill', 'tip', 'smoker', 'time']].head(5)
```

让我们检查完整程序 −

```python
import pandas as pd

url =  'https://raw.github.com/pandasdev/pandas/master/pandas/tests/data/tips.csv'

tips=pd.read_csv(url)

print tips[['total_bill',  'tip',  'smoker',  'time']].head(5)
```

其输出如下 −

```
total_bill   tip  smoker     time
0       16.99  1.01      No   Dinner
1       10.34  1.66      No   Dinner
2       21.01  3.50      No   Dinner
3       23.68  3.31      No   Dinner
4       24.59  3.61      No   Dinner
```

调用 DataFrame 而不传递列名列表将显示所有列（类似于 SQL 的 `*`）。

### WHERE

SQL 中的过滤通过 `WHERE` 子句完成。

```sql
SELECT * FROM tips WHERE time = 'Dinner' LIMIT 5;
```

DataFrame 可以通过多种方式进行过滤；最直观的方式是使用布尔索引。

```python
tips[tips['time'] == 'Dinner'].head(5)
```

让我们检查完整程序 −

```python
import pandas as pd

url =  'https://raw.github.com/pandasdev/pandas/master/pandas/tests/data/tips.csv'

tips=pd.read_csv(url)

print tips[tips['time']  ==  'Dinner'].head(5)
```

其输出如下 −

```
total_bill   tip      sex  smoker  daytime  size
0       16.99  1.01   Female     No   Sun  Dinner    2
1       10.34  1.66     Male     No   Sun  Dinner    3
2       21.01  3.50     Male     No   Sun  Dinner    3
3       23.68  3.31     Male     No   Sun  Dinner    2
4       24.59  3.61   Female     No   Sun  Dinner    4
```

上述语句将一个由 `True`/`False` 对象组成的 Series 传递给 DataFrame，返回所有值为 `True` 的行。

### GroupBy

此操作获取数据集中每个组的记录数。例如，一个查询获取按性别划分的小费数量 −

```sql
SELECT sex, count(*)
FROM tips
GROUP BY sex;
```

Pandas 中的等效操作是 −

```python
tips.groupby('sex').size()
```

让我们检查完整程序 −

```python
import pandas as pd

url =  'https://raw.github.com/pandasdev/pandas/master/pandas/tests/data/tips.csv'

tips=pd.read_csv(url)

print tips.groupby('sex').size()
```

其输出如下 −

```
sex
Female   87
Male    157
dtype: int64
```

### 前 N 行

SQL 使用 `LIMIT` 返回前 n 行 −

```sql
SELECT * FROM tips
LIMIT 5 ;
```

Pandas 中的等效操作是 −

```python
tips.head(5)
```

让我们检查完整示例 −

```python
import pandas as pd

url =  'https://raw.github.com/pandas-dev/pandas/master/pandas/tests/data/tips.csv'

tips=pd.read_csv(url)

tips = tips[['smoker',  'day',  'time']].head(5)

print tips
```

其输出如下 −

```
smoker   day     time
0      No   Sun   Dinner
1      No   Sun   Dinner
2      No   Sun   Dinner
3      No   Sun   Dinner
4      No   Sun   Dinner
```

这些是我们在 Pandas 库的前几章中学到并进行比较的一些基本操作。

谢谢

