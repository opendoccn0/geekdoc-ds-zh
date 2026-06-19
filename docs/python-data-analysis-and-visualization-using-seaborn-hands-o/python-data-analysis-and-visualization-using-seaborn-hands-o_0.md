
![](img/image_rsrc9F4.jpg)

# 关于作者

斯蒂芬·G·施密特目前是一名专业软件开发者。在家乡一所名校担任近十年教师后，他决定投身于自己最大的热情——编程。在将职业生涯初期奉献给教学之后，他决定除了通过私人课程教学外，还为初学者编写一些编程书籍。如果你想了解更多关于编程和机器学习的知识，我可以提供帮助。

# 目录

关于作者

目录

使用 Seaborn 进行 Python 数据分析与可视化

第一部分：简介

Seaborn 简介 – Python

什么是 Seaborn

Seaborn 中不同类别的绘图

安装 Seaborn 库

Seaborn 库的依赖项

使用 seaborn 的一些基本绘图

Matplotlib 与 Seaborn 的区别

Matplotlib 与 Seaborn 的区别对照表

使用 Seaborn 绘制图形

条形散点图

蜂群散点图

条形图

计数图

箱线图

小提琴图

条形散点图

第二部分：多图绘制

使用 Seaborn 在 Python 中绘制网格图

使用鸢尾花数据集

使用小费数据集

Python – `seaborn.FacetGrid()` 方法

`seaborn.FacetGrid()` :

Python – `seaborn.PairGrid()` 方法

`seaborn.PairGrid()` :

Seaborn 中的多图网格

Seaborn 中的关系图 – 第一部分

`Seaborn.relplot()`

Seaborn 中的关系图 – 第二部分

`Seaborn.scatterplot()`

`Seaborn.lineplot()`

使用 Seaborn 折线图进行数据可视化

安装

单线图

设置不同样式

多线图

折线图中的误差线

沿折线图的颜色调色板

在 Python 中使用 Seaborn 绘制散点图

散点图

创建散点图

在 Seaborn 散点图中使用不同属性对变量进行分组

第三部分：分类图

Seaborn | 分类图

Python3

条形图

Python3

计数图

Python3

箱线图

Python3

小提琴图

Python3

条形散点图

Python3

蜂群散点图

Python3

Python3

因子图

Python3

在 Python 中使用 seaborn 绘制条形图

`Seaborn.barplot()`

在 Python 中使用 seaborn 绘制计数图

`Seaborn.countplot()`

在 Seaborn 计数图中使用不同属性对变量进行分组

在 Python 中使用 Seaborn 绘制箱线图

箱线图

在 Seaborn 箱线图中使用不同属性对变量进行分组

在 Python 中使用 Seaborn 绘制小提琴图

小提琴图

在 Seaborn 小提琴图中使用不同属性对变量进行分组：

在 Python 中使用 Seaborn 绘制条形散点图

条形散点图

使用 Stripplot 绘制单个水平条形散点图

使用 jitter 参数绘制条形散点图

使用 linewidth 在数据点周围绘制轮廓

使用 hue 参数绘制条形散点图

在主要分类轴的不同位置绘制 hue 变量的每个级别

使用 marker 和 alpha 参数绘制大点和不同的美学效果

在 Python 中使用 Seaborn 绘制蜂群散点图

蜂群散点图

在 Seaborn 蜂群散点图中使用不同属性对变量进行分组

Python – `seaborn.factorplot()` 方法

使用 seaborn 中的因子图绘制不同类型的图

因子图

Python Seaborn – Catplot

Python3

Python3

Python3

Python3

Python3

Python3

Python3

Python3

Python3

第四部分：分布图

Seaborn | 分布图

分布图

联合分布图

使用 Seaborn histplot 制作带密度图的直方图

使用 Pairplot Seaborn 和 Pandas 进行数据可视化

Pandas

`seaborn.pairplot()`

使用 Pairplot Seaborn 和 pandas 进行数据可视化

Seaborn Kdeplot – 综合指南

绘制简单的一维 kde 图像：

使用 Shade 填充曲线覆盖的区域：

使用 Vertical 绘制指示是在 X 轴还是 Y 轴上绘制

两个变量的双变量 Kdeplot：

鸢尾花两个变量的双变量 Kdeplot：

第五部分：回归图

Seaborn | 回归图

Python – `seaborn.lmplot()` 方法

`seaborn.Implot()` 方法

Python – `seaborn.regplot()` 方法

`seaborn.regplot()` :

机器学习 | Seaborn 中的矩阵图

Seaborn 热力图 – 综合指南

`seaborn.heatmap()`

基本热力图

锚定颜色映射

选择颜色映射

居中颜色映射

显示单元格值

自定义分隔线

隐藏颜色条

移除标签

使用 Seaborn Clustermap 在 Python 中绘制层次聚类热力图

什么是聚类？

绘制层次聚类热力图

第六部分：自定义绘图

使用 Seaborn 更改绘图的轴标签、设置标题和图形大小

如何设置 Seaborn 图表的标题和字体

让我们使用 seaborn 创建一些基本绘图：

如何在 Python 中使用 Seaborn 将图例放置在绘图外部

如何更改 Seaborn 图例的字体大小、位置和颜色

更改 Seaborn 图例的字体大小




# 使用 Seaborn 进行 Python 数据分析与可视化

## 第一部分：简介

### Seaborn 简介 – Python

**前提条件 – Matplotlib 库**

可视化是数据叙事的重要组成部分，我们可以通过简单地绘制数据特征从数据中获取大量信息。Python 提供了众多用于数据可视化的库，我们已经在本文中了解了 Matplotlib 库，接下来我们将了解 Seaborn 库。

### 什么是 Seaborn

Seaborn 是一个用于在 Python 中绘制统计图形的出色可视化库。它提供了精美的默认样式和调色板，使统计图更具吸引力。它建立在 Matplotlib 库之上，并与 `pandas` 的数据结构紧密集成。

Seaborn 旨在使可视化成为探索和理解数据的核心部分。它提供了面向数据集的 API，以便我们可以为同一变量切换不同的可视化表示，从而更好地理解数据集。

### Seaborn 中不同类别的绘图

绘图主要用于可视化变量之间的关系。这些变量可以是完全数值型的，也可以是类别型的，例如组、类或划分。Seaborn 将绘图分为以下几类：

*   **关系图：** 此图用于理解两个变量之间的关系。
*   **分类图：** 此图处理分类变量及其可视化方式。
*   **分布图：** 此图用于检查单变量和双变量分布。
*   **回归图：** Seaborn 中的回归图主要用于添加视觉指南，以帮助在探索性数据分析期间强调数据集中的模式。
*   **矩阵图：** 矩阵图是散点图的数组。
*   **多图网格：** 这是一种在数据集的不同子集上绘制同一图的多个实例的有用方法。

### Seaborn 库的安装

对于 Python 环境：

```
pip install seaborn
```

对于 conda 环境：

```
conda install seaborn
```

### Seaborn 库的依赖项

在使用 Seaborn 之前，必须安装一些库。这里我们将列出使用 Seaborn 必需的一些基础库。

*   Python 3.6 或更高版本
*   `numpy` (>= 1.13.3)
*   `scipy` (>= 1.0.1)
*   `pandas` (>= 0.22.0)
*   `matplotlib` (>= 2.1.2)

然而，我们必须注意，如果尝试使用 Seaborn

### 使用 seaborn 的一些基本绘图

**Histplot：** Seaborn Histplot 用于可视化单变量分布集（单个变量）。它绘制直方图，并包含一些其他变体，如 `kdeplot` 和 `rugplot`。Histplot 函数接受多个参数，但重要的是：

*   `data`：这是您要可视化的数组、序列或数据框。它是必需参数。
*   `x`：这指定数据中用于直方图的列。如果您的数据是数据框，可以通过名称指定列。
*   `y`：当您想创建双变量直方图时，这指定数据中用于直方图的列。默认情况下，它设置为 `None`，表示将绘制单变量直方图。
*   `bins`：这指定将数据划分为区间进行绘图时使用的 bin 数量。默认情况下，它设置为 "auto"，使用算法确定最佳 bin 数量。
*   `kde`：此参数控制是否在直方图之外显示数据的核密度估计（KDE）。默认情况下，它设置为 `False`，表示不会绘制 KDE。

```python
import numpy as np
import seaborn as sns
sns.set(style="white")
# Generate a random univariate dataset
rs = np.random.RandomState(10)
d = rs.normal(size=100)
# Plot a simple histogram and kde
sns.histplot(d, kde=True, color="m")
```

输出：

![使用 seaborn 的直方图](img/image_rsrc9F5.jpg)

**Distplot：** Seaborn distplot 用于可视化单变量分布集（单个特征），并绘制直方图，包含一些其他变体，如 `kdeplot` 和 `rugplot`。

该函数接受多个参数，但最重要的是：

*   `a`：这是您要可视化的数组、序列或数据列表。它是必需参数。
*   `bins`：这指定将数据划分为区间进行绘图时使用的 bin 数量。默认情况下，它设置为 "auto"，使用算法确定最佳 bin 数量。
*   `kde`：此参数控制是否在直方图之外显示数据的核密度估计（KDE）。默认情况下，它设置为 `True`，表示将绘制 KDE。
*   `hist`：此参数控制是否显示数据的直方图。默认情况下，它设置为 `True`，表示将绘制直方图。

```python
import numpy as np
import seaborn as sns
sns.set(style="white")
# Generate a random univariate dataset
rs = np.random.RandomState(10)
d = rs.normal(size=100)
# Define the colors to use
colors = ["r", "g", "b"]
# Plot a histogram with multiple colors
sns.distplot(d, kde=True, hist=True, bins=10,
             rug=True,
             hist_kws={"alpha": 0.3, "color": colors[0]},
             kde_kws={"color": colors[1], "lw": 2},
             rug_kws={"color": colors[2]})
```

输出：

![使用 seaborn 的 distplot](img/image_rsrc9F6.jpg)

**注意：** `distplot` 函数在较新版本的 Seaborn 库中已被弃用。

**Lineplot：** 折线图是 seaborn 库中最基本的绘图之一。此图主要用于以某种时间序列的形式可视化数据，即以连续的方式。

```python
import seaborn as sns
sns.set(style="dark")
fmri = sns.load_dataset("fmri")
# Plot the responses for different
# events and regions
sns.lineplot(x="timepoint",
             y="signal",
             hue="region",
             style="event",
             data=fmri)
```

**Lmplot：** lmplot 是另一个最基本的绘图。它显示一条代表线性回归模型的线，以及二维空间中的数据点，`x` 和 `y` 可以分别设置为水平和垂直标签。

```python
import seaborn as sns
sns.set(style="ticks")
# Loading the dataset
df = sns.load_dataset("anscombe")
# Show the results of a linear regression
sns.lmplot(x="x", y="y", data=df)
```

输出：

![使用 seaborn 的 Lmplot](img/image_rsrc9F7.jpg)

### Matplotlib 与 Seaborn 的区别




## 数据可视化

数据可视化是数据的图形化表示。它将庞大的数据集转换为小型图表，从而辅助数据分析和预测。它是数据科学中不可或缺的元素，使复杂数据更易于理解和获取。

### Matplotlib 和 Seaborn

Matplotlib 和 Seaborn 是 Python 数据可视化的支柱。

#### Matplotlib

它是一个 Python 库，用于在 `Numpy` 和 `Pandas` 等其他库的帮助下绘制图表。它是 Python 中用于数据可视化的强大工具。它用于创建统计推断和绘制数组的二维图形。它最初由 John D. Hunter 于 2002 年引入。它使用 `Pyplot` 提供类似 MATLAB 的免费开源接口。它能够处理各种操作系统及其图形后端。

#### Seaborn

它也是一个 Python 库，用于在 `Matplotlib`、`Pandas` 和 `Numpy` 的帮助下绘制图表。它建立在 `Matplotlib` 之上，被认为是 `Matplotlib` 库的超集。它有助于可视化单变量和双变量数据。它使用精美的主题来装饰 `Matplotlib` 图形。它在绘制线性回归模型时扮演着重要角色。它用于制作静态时间序列数据的图表。它消除了图表的重叠，并有助于美化图表。

### Matplotlib 和 Seaborn 的差异对比表

| 特性 | Matplotlib | Seaborn |
| --- | --- | --- |
| 功能 | 用于制作基本图表。借助条形图、直方图、饼图、散点图、折线图等可视化数据集。 | Seaborn 包含多种用于数据可视化的模式和图表。它使用迷人的主题。它有助于将整个数据汇编到单个图表中。它还提供数据分布。 |
| 语法 | 使用相对复杂和冗长的语法。例如：条形图的语法 - `matplotlib.pyplot.bar(x_axis, y_axis)`。 | 使用相对简单的语法，更易于学习和理解。例如：条形图的语法 - `seaborn.barplot(x_axis, y_axis)`。 |
| 处理多个图形 | 我们可以同时打开和使用多个图形。但是，它们需要分别关闭。一次关闭一个图形的语法：`matplotlib.pyplot.close()`。关闭所有图形的语法：`matplotlib.pyplot.close("all")` | Seaborn 为每个图形的创建设置了时间。然而，这可能导致内存不足（OOM）问题。 |
| 可视化 | Matplotlib 与 `Numpy` 和 `Pandas` 紧密集成，是 Python 中用于数据可视化的图形包。`Pyplot` 提供与 MATLAB 类似的特性和语法。因此，MATLAB 用户可以轻松学习它。 | Seaborn 在处理 `Pandas` 数据框方面更为便捷。它使用基本的方法集在 Python 中提供精美的图形。 |
| 灵活性 | Matplotlib 高度可定制且功能强大 | Seaborn 通过其默认主题避免了图表的重叠 |
| 数据框和数组 | Matplotlib 能够高效地处理数据框和数组。它将图形和坐标轴视为对象。它包含各种用于绘图的有状态 API。因此，像 `plot()` 这样的方法可以在没有参数的情况下工作。 | Seaborn 比 Matplotlib 更具功能性和组织性，并将整个数据集视为一个单元。Seaborn 不太有状态，因此在调用 `plot()` 等方法时需要参数。 |
| 用例 | Matplotlib 使用 `Pandas` 和 `Numpy` 绘制各种图表 | Seaborn 是 Matplotlib 的扩展版本，它使用 Matplotlib 以及 `Numpy` 和 `Pandas` 来绘制图表 |

## 使用 Seaborn 绘制图表

本文将向您介绍如何在 Python 中使用 Seaborn 进行绘图，Seaborn 是 Python 中最流行的统计可视化库。

#### 安装

安装 seaborn 最简单的方法是使用 pip。在终端中输入以下命令：

```
pip install seaborn
```

或者，您可以从这里下载并手动安装。

### 使用 Seaborn 绘制分类散点图

#### Stripplot

```python
# Python program to illustrate
# Plotting categorical scatter
# plots with Seaborn

# importing the required module
import matplotlib.pyplot as plt
import seaborn as sns

# x axis values
x = ['sun', 'mon', 'fri', 'sat', 'tue', 'wed', 'thu']

# y axis values
y = [5, 6.7, 4, 6, 2, 4.9, 1.8]

# plotting strip plot with seaborn
ax = sns.stripplot(x, y);

# giving labels to x-axis and y-axis
ax.set(xlabel='Days', ylabel='Amount_spend')

# giving title to the plot
plt.title('My first graph');

# function to show plot
plt.show()
```

输出：

![](img/image_rsrc9F8.jpg)

解释：这是借助 seaborn 绘制的一种分类数据散点图。

*   分类数据在 x 轴上表示，对应的值通过 y 轴表示。

*   `.striplot()` 函数用于定义图表类型并将其绘制在画布上。

*   `.set()` 函数用于设置 x 轴和 y 轴的标签。

*   `.title()` 函数用于为图表添加标题。

*   要查看图表，我们使用 `.show()` 函数。

#### 使用 seaborn 内置数据集绘制 Stripplot

```python
# Python program to illustrate
# Stripplot using inbuilt data-set
# given in seaborn

# importing the required module
import matplotlib.pyplot as plt
import seaborn as sns

# use to set style of background of plot
sns.set(style="whitegrid")

# loading data-set
iris = sns.load_dataset('iris')

# plotting strip plot with seaborn
# deciding the attributes of dataset on
# which plot should be made
ax = sns.stripplot(x='species', y='sepal_length', data=iris)

# giving title to the plot
plt.title('Graph')

# function to show plot
plt.show()
```

输出：

![](img/image_rsrc9F9.jpg)

解释：

*   `iris` 是 seaborn 模块中已存在的用于使用的数据集。

*   我们使用 `.load_dataset()` 函数来加载数据。我们也可以通过在参数中提供文件的路径和名称来加载任何其他文件。

*   `.set(style="whitegrid")` 函数在这里也用于定义图表的背景。如果我们想要深色背景，可以使用 "darkgrid" 代替 whitegrid。

*   在 `.stripplot()` 函数中，我们需要定义数据集的哪个属性放在 x 轴上，哪个属性放在 y 轴上。`data = iris` 意味着我们之前定义的属性应从给定的数据中获取。

*   我们也可以用 matplotlib 绘制这个图表，但 matplotlib 的问题在于其默认参数。Seaborn 之所以在处理 DataFrame 时如此出色，是因为例如，来自 DataFrame 的标签会自动传播到图表或其他数据结构，正如您在上图中看到的，列名 `species` 出现在 x 轴上，列名 `stepal_length` 出现在 y 轴上，这在 matplotlib 中是不可能的。我们必须显式定义 x 轴和 y 轴的标签。

#### Swarmplot

```python
# Python program to illustrate
# plotting using Swarmplot

# importing the required module
import matplotlib.pyplot as plt
import seaborn as sns

# use to set style of background of plot
sns.set(style="whitegrid")

# loading data-set
iris = sns.load_dataset('iris')

# plotting strip plot with seaborn
# deciding the attributes of dataset on
# which plot should be made
ax = sns.swarmplot(x='species', y='sepal_length', data=iris)

# giving title to the plot
plt.title('Graph')

# function to show plot
plt.show()
```

输出：

![](img/image_rsrc9FA.jpg)

解释：

这与 stripplot 非常相似，但唯一的区别是它不允许标记重叠。它会导致图表中的标记产生抖动，从而使图表易于阅读且不会丢失信息，如上图所示。




### Seaborn 绘图函数

我们使用 `.swarmplot()` 函数来绘制蜂群图。

在 Seaborn 和 Matplotlib 之间，我们能注意到的另一个区别是，使用 DataFrame 时，Matplotlib 的操作并不那么顺畅，这在我们使用 Pandas 进行探索性分析时可能会很烦人。而这正是 Seaborn 轻松做到的，其绘图函数可以直接操作包含整个数据集的 DataFrame 和数组。

**注意：** 如果需要，我们也可以更改特定轴上的数据表示。

**示例：**

```python
# 导入所需模块
import matplotlib.pyplot as plt
import seaborn as sns

# 用于设置绘图背景样式
sns.set(style="whitegrid")

#### 加载数据集
iris = sns.load_dataset('iris')

# 使用 seaborn 绘制蜂群图
# 决定数据集的哪些属性用于绘图
ax = sns.swarmplot(x='sepal_length', y='species', data=iris)

# 为绘图添加标题
plt.title('Graph')

# 显示绘图的函数
plt.show()
```

**输出：**

![](img/image_rsrc9FB.jpg)

同样的操作也可以在条形图中完成。最后，我们可以说 Seaborn 是 Matplotlib 的扩展版本，它试图将一系列定义明确的复杂任务变得简单。

## 条形图 (Barplot)

条形图基本上用于根据某些方法聚合分类数据，默认情况下是求平均值。它也可以被理解为分组操作的可视化。要使用此图，我们为 x 轴选择一个分类列，为 y 轴选择一个数值列，我们会看到它创建了一个按分类列计算平均值的图。

**语法：**

`barplot([x, y, hue, data, order, hue_order, …])`

```python
# 导入 seaborn 库
import seaborn as sns

# 读取数据集
df = sns.load_dataset('tips')

# 将估计器从均值更改为标准差
sns.barplot(x='sex', y='total_bill', data=df, palette='plasma')
```

**输出：**

![](img/image_rsrc9FC.jpg)

**解释：**

观察该图，我们可以说男性的平均 `total_bill` 比女性更高。

*   `palette` 用于设置绘图的颜色。
*   `estimator` 用作每个分类箱内的统计估计函数。

## 计数图 (Countplot)

计数图基本上是计算类别并返回其出现次数的计数。它是 seaborn 库提供的最简单的图之一。

**语法：**

`countplot([x, y, hue, data, order, …])`

```python
# 导入 seaborn 库
import seaborn as sns

# 读取数据集
df = sns.load_dataset('tips')
sns.countplot(x='sex', data=df)
```

**输出：**

![](img/image_rsrc9FD.jpg)

**解释：**

观察该图，我们可以说数据集中的男性数量多于女性。由于它只返回基于分类列的计数，我们只需要指定 `x` 参数。

## 箱线图 (Boxplot)

箱线图是通过四分位数来描绘数值数据分组的可视化表示。箱线图也用于检测数据集中的异常值。

**语法：**

`boxplot([x, y, hue, data, order, hue_order, …])`

```python
# 导入 seaborn 库
import seaborn as sns

# 读取数据集
df = sns.load_dataset('tips')
sns.boxplot(x='day', y='total_bill', data=df, hue='smoker')
```

**输出：**

![](img/image_rsrc9FE.jpg)

**解释：**

`x` 接收分类列，`y` 是数值列。因此我们可以看到每天的总账单花费。`hue` 参数用于进一步添加分类分隔。观察该图，我们可以说不吸烟的人在周五的账单比吸烟的人更高。

## 小提琴图 (Violinplot)

它类似于箱线图，但它提供了更高级的可视化，并使用核密度估计来更好地描述数据分布。

**语法：**

`violinplot([x, y, hue, data, order, …])`

```python
# 导入 seaborn 库
import seaborn as sns

# 读取数据集
df = sns.load_dataset('tips')
sns.violinplot(x='day', y='total_bill', data=df, hue='sex', split=True)
```

**输出：**

![](img/image_rsrc9FF.jpg)

**解释：**

*   `hue` 用于使用 `sex` 类别进一步分离数据。
*   设置 `split=True` 将为每个级别绘制一半的小提琴图。这可以更容易地直接比较分布。

## 条带图 (Stripplot)

它基本上是基于类别创建散点图。

**语法：**

`stripplot([x, y, hue, data, order, …])`

```python
# 导入 seaborn 库
import seaborn as sns

# 读取数据集
df = sns.load_dataset('tips')
sns.stripplot(x='day', y='total_bill', data=df, jitter=True, hue='smoker', dodge=True)
```

**输出：**

![](img/image_rsrc9FG.jpg)

**解释：**

*   条带图的一个问题是，你无法真正分辨哪些点堆叠在一起，因此我们使用 `jitter` 参数添加一些随机噪声。
*   `jitter` 参数用于添加一定量的抖动（仅沿分类轴），当您有许多点且它们重叠时，这可以使分布更容易观察。
*   `hue` 用于提供额外的分类分隔。
*   设置 `split=True` 用于根据 `hue` 参数指定的类别绘制单独的条带图。

## 第二部分：多图绘制

### 使用 Seaborn 在 Python 中绘制网格图

网格是允许您将绘图类型映射到网格行和列的通用绘图类型，这有助于您创建类似的分隔符分隔的绘图。在本文中，我们将使用两个不同的数据集（Iris 和 Tips）来演示网格图。

#### 使用 Iris 数据集

我们将使用 Iris 数据集，这是一个非常著名的内置数据集。它包含一堆不同鸢尾花（花朵）的测量值。该数据集包含四个测量值：花萼距离、花萼重量、花瓣长度和花瓣宽度。我们将对下面使用的所有示例使用以下代码片段。

**代码片段：**

```python
import seaborn as sns
import matplotlib.pyplot as plt

iris = sns.load_dataset("iris")
iris.head()

# YOUR CODE HERE
```

**输出：**

![](img/image_rsrc9FH.jpg)

**注意：** 将下面的代码片段放在 `YOUR CODE HERE` 的位置。

#### 成对图 (Pair Plot)

成对图就像整个数据集的自动联合图。在样本中，成对图映射成对关系。`pairplot()` 方法生成一个 Axes 映射，使得每个数据向量在 y 轴上分布在单行中，在 x 轴上分布在单列中。这会生成如下所示的绘图。

```python
sns.pairplot(data=iris)
```

![](img/image_rsrc9FJ.jpg)

我们使用 `hue` 来为绘图中每种类型的 `species` 可视化独立的颜色。`palette` 用于自定义绘图的颜色，如下所示。

```python
sns.pairplot(iris, hue="species", palette="rainbow")
```

![](img/image_rsrc9FK.jpg)

#### 成对网格 (Pair Grid)

我们可以使用 seaborn 的 `PairGrid` 机制自定义成对图。`PairGrid` 获取所有数值列并将它们网格化，制作子图，如下所示。

```python
sns.PairGrid(data=iris)
```

![](img/image_rsrc9FM.jpg)

我们可以通过调用其上的 `.map` 来映射到网格。在这里，我们通过 `.scatter` 调用了散点图。现在所有的网格都将是散点图类型。我们可以使用 `.map` 定义我们想要在网格中使用的绘图类型。

```python
g = sns.PairGrid(iris)
g.map(plt.scatter) # 所有网格绘制散点图
```

![](img/image_rsrc9FN.jpg)

要映射到上三角网格、下三角网格和对角线网格，我们调用 `PairGrid` 上的 `.map_upper`、`.map_lower`、`.map_diag`。在这里我们可以看到对角线是 `hist` 类型的图，上三角网格是 `scatter` 类型的图，下三角网格是 `kde` 类型的图。

```python
g = sns.PairGrid(iris)
g.map_diag(plt.hist)
g.map_upper(plt.scatter)
g.map_lower(sns.kdeplot)
```

![](img/image_rsrc9FP.jpg)

#### 使用 Tips 数据集

我们将使用另一个内置数据集。该数据集包含七个特征：总账单、小费、性别、吸烟者、星期、时间、大小。我们将对下面使用的所有示例使用以下代码片段。

**代码片段：**

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
tips.head()

# YOUR CODE HERE
```





| import seaborn as sns
import matplotlib.pyplot as plt
tips = sns.load_dataset("tips")
tips.head()
# YOUR CODE HERE |

输出：

![](img/image_rsrc9FR.jpg)

注意：请将以下代码片段放置在 `YOUR CODE HERE` 的位置。

#### FacetGrid

`FacetGrid` 是一种基于函数创建绘图网格的通用方法。其对象使用数据框作为输入，并使用变量的名称来定义网格的行、列或颜色维度。

在这里我们可以看到，由于 `smoker` 列中有两种类型的值，即 `smoker = No` 和 `smoker = Yes`，因此这会在网格中创建两行，一行用于 `smoker = Yes`，另一行用于 `smoker = No`。对于列，由于 `time` 列中有两种类型的值，即 `time = Lunch` 和 `time = Dinner`，因此这会在网格中创建两列，一列用于 `time = Lunch`，另一列用于 `time = Dinner`。

```python
g = sns.FacetGrid(tips, col="time", row="smoker")
```

![](img/image_rsrc9FS.jpg)

总账单以直方图的形式绘制在我们使用 `map` 创建的网格上。

```python
g = sns.FacetGrid(tips, col="time", row="smoker")
g = g.map(plt.hist, "total_bill")
```

![](img/image_rsrc9FT.jpg)

在这里，我们定义了 `hue` 为 `sex`，并绘制了一个散点图，其中 X 轴为 `total_bill`，Y 轴为 `tip`。

```python
g = sns.FacetGrid(tips, col="time", row="smoker", hue='sex')
g = g.map(plt.scatter, "total_bill", "tip").add_legend()
```

![](img/image_rsrc9FU.jpg)

### Joint Grid

`JointGrid` 是 `jointplot()` 网格类型的通用版本。Seaborn 的 `jointplot` 显示了两个变量（双变量）和一维轮廓（单变量）在边缘上的关系。此绘图是封装了 `JointGrid` 的乘积形式。

```python
g = sns.JointGrid(x="total_bill", y="tip", data=tips)
```

![](img/image_rsrc9FV.jpg)

```python
g = sns.JointGrid(x="total_bill", y="tip", data=tips)
g = g.plot(sns.regplot, sns.distplot)
```

![](img/image_rsrc9FW.jpg)

### Python – `seaborn.FacetGrid()` 方法

**前提条件：** Seaborn 编程基础

Seaborn 是一个基于 `matplotlib` 的 Python 数据可视化库。它提供了一个高级接口，用于绘制美观且信息丰富的统计图形。Seaborn 有助于解决 Matplotlib 面临的两个主要问题；这些问题是什么？

*   默认的 Matplotlib 参数
*   处理数据框

由于 Seaborn 补充并扩展了 Matplotlib，学习曲线相当平缓。如果你了解 Matplotlib，那么你已经掌握了 Seaborn 的一半。

#### `seaborn.FacetGrid()` :

*   `FacetGrid` 类有助于使用多个面板，分别可视化数据集子集中一个变量的分布以及多个变量之间的关系。
*   `FacetGrid` 最多可以绘制三个维度：行、列和色调。前两个维度与生成的轴数组有明显的对应关系；可以将 `hue` 变量视为沿深度轴的第三个维度，其中不同的级别用不同的颜色绘制。
*   `FacetGrid` 对象接受一个数据框作为输入，以及将构成网格行、列或色调维度的变量名称。变量应该是分类的，变量每个级别的数据将用于沿该轴的分面。

```python
seaborn.FacetGrid(data, **kwargs)
```

`Seaborn.FacetGrid` 使用许多参数作为输入，主要参数如下表所示：

| 参数 | 描述 | 值 |
| :--- | :--- | :--- |
| `data` | 整洁（“长格式”）的数据框，其中每列是一个变量，每行是一个观测值。 | DataFrame |
| `row`, `col`, `hue` | 定义数据子集的变量，这些子集将绘制在网格的单独分面上。请参阅“*_order”参数以控制此变量级别的顺序。 | 字符串 |
| `palette` | 用于“hue”变量不同级别的颜色。 | 调色板名称、列表或字典，可选 |

以下是上述方法的实现：

#### 示例 1：

*   Python3

```python
# 导入包
import seaborn
import matplotlib.pyplot as plt

# 从 seaborn 加载数据框
df = seaborn.load_dataset('tips')

############# 主要部分 ##############
# 使用带有色调的列形成 facetgrid
graph = seaborn.FacetGrid(df, col="sex", hue="day")

# 将上述 facetgrid 与一些属性映射
graph.map(plt.scatter, "total_bill", "tip", edgecolor="w").add_legend()

# 显示对象
plt.show()

# 此代码由 Deepanshu Rustagi 贡献。
```

输出：

![](img/image_rsrc9FX.jpg)

#### 示例 2：

*   Python3

```python
# 导入包
import seaborn
import matplotlib.pyplot as plt

# 从 seaborn 加载数据框
df = seaborn.load_dataset('tips')

############# 主要部分 ##############
# 使用带有色调的列形成 facetgrid
graph = seaborn.FacetGrid(df, row='smoker', col='time')

# 将上述 facetgrid 与一些属性映射
graph.map(plt.hist, 'total_bill', bins=15, color='orange')

# 显示对象
plt.show()

# 此代码由 Deepanshu Rustagi 贡献。
```

输出：

![](img/image_rsrc9FY.jpg)

#### 示例 3：

*   Python3

```python
# 导入包
import seaborn
import matplotlib.pyplot as plt

# 从 seaborn 加载数据框
df = seaborn.load_dataset('tips')

############# 主要部分 ##############
# 使用带有色调的列形成 facetgrid
graph = seaborn.FacetGrid(df, col='time', hue='smoker')

# 将上述 facetgrid 与一些属性映射
graph.map(seaborn.regplot, "total_bill", "tip").add_legend()

# 显示对象
plt.show()

# 此代码由 Deepanshu Rustagi 贡献。
```

输出：

![](img/image_rsrc9FZ.jpg)

### Python – `seaborn.PairGrid()` 方法

**前提条件：** Seaborn 编程基础

Seaborn 是一个基于 `matplotlib` 的 Python 数据可视化库。它提供了一个高级接口，用于绘制美观且信息丰富的统计图形。Seaborn 有助于解决 Matplotlib 面临的两个主要问题；这些问题是什么？

*   默认的 Matplotlib 参数
*   处理数据框

由于 Seaborn 补充并扩展了 Matplotlib，学习曲线相当平缓。如果你了解 Matplotlib，那么你已经掌握了 Seaborn 的一半。

#### `seaborn.PairGrid()` :

*   用于绘制数据集中成对关系的子图网格。
*   此类将数据集中的每个变量映射到多轴网格中的列和行。不同的轴级绘图函数可用于在上三角和下三角中绘制双变量图，并且每个变量的边际分布可以显示在对角线上。
*   它还可以通过 `hue` 参数表示额外的条件化级别，该参数以不同的颜色绘制数据的不同子集。这使用颜色来解析第三个维度上的元素，但仅将子集绘制在彼此之上，并且不会像接受 `hue` 的轴级函数那样为特定可视化定制 `hue` 参数。

```python
seaborn.PairGrid(data, **kwargs)
```

`Seaborn.PairGrid` 使用许多参数作为输入，主要参数如下表所示：

| 参数 | 描述 | 值 |
| :--- | :--- | :--- |
| `data` | 整洁（长格式）的数据框，其中每列是一个变量，每行是一个观测值。 | DataFrame |
| `hue` | “data”中的变量，用于将绘图方面映射到不同的颜色。 | 字符串（变量名），可选 |
| `palette` | 用于映射“hue”变量的颜色集。如果是字典，键应该是“hue”变量中的值。 | 字典或 seaborn 调色板 |
| `vars` | “data”中要使用的变量，否则使用每个具有数字数据类型的列。 | 变量名列表，可选 |
| `dropna` | 在绘图前从数据中删除缺失值。 | 布尔值，可选 |

以下是上述方法的实现：

#### 示例 1：

*   Python3




### Seaborn 中的多图网格

**前提条件：** Matplotlib，Seaborn

在本文中，我们将探讨多维绘图数据。这是一种在数据集的不同子集上绘制同一图表多个实例的有用方法。它能让观察者快速从复杂数据集中提取大量信息。在 Seaborn 中，我们可以通过两种方式在单个窗口中绘制多个图形。第一种是借助`FacetGrid()`函数，第二种是借助 matplotlib 隐式实现。

#### FacetGrid

`FacetGrid`是一种基于函数绘制网格的通用方法。它有助于可视化单个变量的分布以及多个变量之间的关系。其对象使用数据框作为输入，并使用变量名来定义网格的列、行或颜色维度，语法如下：

**语法：** `seaborn.FacetGrid(data, **kwargs)`

*   `data`：整洁的数据框，其中每列是一个变量，每行是一个观测值。
*   `**kwargs`：它接受许多参数作为输入，例如`row`、`col`、`hue`、`palette`等。

以下是上述方法的实现：

导入所有需要的 Python 库

```python
import seaborn as sns
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

##### 示例 1

在这里，我们初始化网格，这会设置 matplotlib 的图形和坐标轴，但不会在上面绘制任何内容。我们使用的是 Exercise 数据集，这是 Seaborn 内置的一个知名数据集。

该类的基本用法与`FacetGrid`非常相似。首先初始化网格，然后将绘图函数传递给`map`方法，该方法将在每个子图上调用。

```python
# 从 seaborn 加载数据框
exercise = sns.load_dataset("exercise")
# 使用列创建 facetgrid
sea = sns.FacetGrid(exercise, col="time")
```

输出：

![](img/image_rsrc9G2.jpg)

##### 示例 2

此函数将绘制图形并为坐标轴添加注释。要创建关系图，首先初始化网格，然后将绘图函数传递给`map`方法，该方法将在每个子图上调用。

```python
# 使用带色调的列创建 facetgrid
sea = sns.FacetGrid(exercise, col="time", hue="kind")
# 将上述 facetgrid 与一些属性映射
sea.map(sns.scatterplot, "pulse", "time", alpha=.8)
# 添加图例
sea.add_legend()
```

输出：

![](img/image_rsrc9G3.jpg)

##### 示例 3

有几个选项可以控制网格的外观，这些选项可以传递给类构造函数。

```python
sea = sns.FacetGrid(exercise, row="diet", col="time", margin_titles=True)
sea.map(sns.regplot, "id", "pulse", color=".3", fit_reg=False, x_jitter=.1)
```

输出：

![](img/image_rsrc9G4.jpg)

##### 示例 4

图形的大小通过提供每个分面的高度以及纵横比来设置：

```python
sea = sns.FacetGrid(exercise, col="time", height=4, aspect=.5)
sea.map(sns.barplot, "diet", "pulse", order=["no fat", "low fat"])
```

输出：

![](img/image_rsrc9G5.jpg)

##### 示例 5

分面的默认顺序源自 DataFrame 中的信息。如果用于定义分面的变量是分类类型，则使用类别的顺序。否则，分面将按类别级别出现的顺序排列。但是，可以使用相应的`*_order`参数指定任何分面维度的顺序：

```python
exercise_kind = exercise.kind.value_counts().index
sea = sns.FacetGrid(exercise, row="kind", row_order=exercise_kind, height=1.7, aspect=4)
sea.map(sns.kdeplot, "id")
```

输出：

![](img/image_rsrc9G6.jpg)

##### 示例 6

如果一个变量有很多级别，你可以将其沿列绘制，但进行“换行”使其跨越多行。执行此操作时，不能使用行变量。

```python
g = sns.PairGrid(exercise)
g.map_diag(sns.histplot)
g.map_offdiag(sns.scatterplot)
```

输出：

![](img/image_rsrc9G7.jpg)

##### 示例 7

在这个例子中，我们将看到也可以借助`pairplot()`函数绘制多图网格。这显示了 DataFrame 中(n, 2)个变量组合的关系，以绘图矩阵的形式呈现，对角线上的图是单变量图。

```python
# 导入包
import seaborn
import matplotlib.pyplot as plt
# 使用 seaborn 加载数据集
df = seaborn.load_dataset('tips')
# 带 hue='size'的 pairplot
seaborn.pairplot(df, hue='size')
plt.show()
```

输出：

![](img/image_rsrc9G8.jpg)

#### 方法 2：借助 matplotlib 隐式实现

在这里，我们将学习如何使用 matplotlib 和 seaborn 创建子图。

导入所有需要的 Python 库

```python
import seaborn as sns
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
# 即使只使用 matplotlib，也将 seaborn 设置为默认样式
sns.set()
```

##### 示例 1

在这里，我们初始化不带参数的网格，返回一个 Figure 和一个 Axes，我们可以使用以下语法解包。

```python
figure, axes = plt.subplots()
figure.suptitle('Geeksforgeeks - 一个没有数据的坐标轴')
```

输出：

![](img/image_rsrc9G9.jpg)

##### 示例 2

在这个例子中，我们创建一个 1 行 2 列的绘图，仍然没有传递数据，即`nrows`和`ncols`。如果按此顺序给出，我们不需要输入参数名称，只需输入其值。

*   `figsize`设置图形的总尺寸。
*   `sharex`和`sharey`用于在图表之间共享一个或两个坐标轴。

```python
figure, axes = plt.subplots(1, 2, sharex=True, figsize=(10,5))
figure.suptitle('Geeksforgeeks')
axes[0].set_title('第一个没有数据的图表')
axes[1].set_title('第二个没有数据的图表')
```

输出：

![](img/image_rsrc9GA.jpg)

##### 示例 3

如果你有很多级别

```python
figure, axes = plt.subplots(3, 4, sharex=True, figsize=(16,8))
figure.suptitle('Geeksforgeeks - 3 x 4 个没有数据的坐标轴')
```

输出：

![](img/image_rsrc9GB.jpg)

##### 示例 4

在这里，我们初始化 matplotlib 的图形和坐标轴。在这个例子中，我们借助 Exercise 数据集（这是 Seaborn 内置的一个知名数据集）将所需数据传递给它们。使用此方法，你可以借助 matplotlib 在 Seaborn 中通过隐式的行和列绘制任意数量的多图网格和任意风格的图形。我们在这里使用`sns.boxplot`，需要将参数设置为坐标轴变量中对应的元素。

```python
```



## 关系图

### Seaborn 中的关系图 – 第一部分

关系图用于可视化数据点之间的统计关系。可视化是必要的，因为它允许人类看到数据中的趋势和模式。理解数据集中变量如何相互关联及其关系的过程被称为统计分析。

与 matplotlib 不同，Seaborn 还提供了一些默认数据集。在本文中，我们将使用一个名为'tips'的默认数据集。该数据集提供了关于在餐厅用餐的人们是否给服务员小费、他们的性别以及是否吸烟等信息。

让我们先看看这个数据集。

```python
# 导入库
import seaborn as sns
# 读取数据集
data = sns.load_dataset('tips')
# 打印前五条记录
print(data.head())
```

输出：

```
   total_bill   tip     sex smoker  day    time  size
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
2       21.01  3.50    Male     No  Sun  Dinner     3
3       23.68  3.31    Male     No  Sun  Dinner     2
4       24.59  3.61  Female     No  Sun  Dinner     4
```

要绘制关系图，Seaborn 提供了三个函数。它们是：

*   `relplot()`
*   `scatterplot()`
*   `lineplot()`

#### `seaborn.relplot()`

此函数提供了对其他不同轴级函数的访问，这些函数通过子集的语义映射显示两个变量之间的关系。

语法：

```python
seaborn.relplot(x=None, y=None, data=None, **kwargs)
```

参数：

| 参数 | 值 | 用途 |
| --- | --- | --- |
| `x`, `y` | 数值型 | 输入数据变量 |
| `data` | 数据框 | 正在使用的数据集。 |
| `hue`, `size`, `style` | 数据中的名称；可选 | 将产生不同颜色元素的分组变量。 |
| `kind` | `scatter` 或 `line`；默认：`scatter` | 定义绘图类型，是 `scatterplot()` 还是 `lineplot()`。 |
| `row`, `col` | 数据中的变量名；可选 | 决定网格分面的分类变量。 |
| `col_wrap` | 整数；可选 | 在此宽度处“包装”列变量，使列分面跨越多行。 |
| `row_order`, `col_order` | 字符串列表；可选 | 组织网格行和列的顺序。 |
| `palette` | 名称、列表或字典；可选 | 用于 `hue` 变量不同级别的颜色。 |
| `hue_order` | 列表；可选 | `hue` 变量级别出现的指定顺序。 |
| `hue_norm` | 元组或 `Normalize` 对象；可选 | 当 `hue` 变量为数值型时，应用于其的颜色图的数据单位归一化。 |
| `sizes` | 列表、字典或元组；可选 | 确定图中每个点的大小。 |
| `size_order` | 列表；可选 | `size` 变量级别出现的指定顺序。 |
| `size_norm` | 元组或 `Normalize` 对象；可选 | 当 `size` 变量为数值型时，用于缩放绘图对象的数据单位归一化。 |
| `legend` | `"brief"`, `"full"` 或 `False`；可选 | 如果为 `"brief"`，数值型 `hue` 和 `size` 变量将用均匀间隔值的样本表示。如果为 `"full"`，每个组都将在图例中获得一个条目。如果为 `False`，则不添加图例数据也不绘制图例。 |
| `height` | 标量；可选 | 每个分面的高度（以英寸为单位）。 |
| `aspect` | 标量；可选 | 每个分面的纵横比，即宽度/高度。 |
| `facet_kws` | 字典；可选 | 传递给 `FacetGrid` 的其他关键字参数字典。 |
| `kwargs` | 键值对 | 其他关键字参数传递给底层绘图函数。 |

##### 示例 1：可视化显示 tips 数据集中所有数据点的最基础绘图。

```python
# 导入库
import seaborn as sns
# 选择样式
sns.set(style="ticks")
# 读取数据集
tips = sns.load_dataset('tips')
# 绘制数据点的简单可视化
sns.relplot(x="total_bill", y="tip", data=tips)
```

输出：

![](img/image_rsrc9GF.jpg)

##### 示例 2：根据类别（此处为时间）对数据点进行分组。

```python
# 导入库
import seaborn as sns
# 选择样式
sns.set(style="ticks")
# 读取数据集
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", hue="time", data=tips)
```

输出：

![](img/image_rsrc9GG.jpg)

##### 示例 3：使用时间和性别来确定网格的分面。

```python
# 导入库
import seaborn as sns
# 选择样式
sns.set(style="ticks")
# 读取数据集
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", hue="day", col="time", row="sex", data=tips)
```

输出：

![](img/image_rsrc9GH.jpg)

##### 示例 4：使用`size`属性，我们可以看到不同大小的数据点。

```python
# 导入库
import seaborn as sns
# 选择样式
sns.set(style="ticks")
# 读取数据集
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", hue="day", size="size", data=tips)
```

输出：

![](img/image_rsrc9GJ.jpg)

### Seaborn 中的关系图 – 第二部分

**前提条件：** Seaborn 中的关系图 – 第一部分

在本文的上一部分中，我们学习了`relplot()`。现在，我们将了解 Seaborn 库中提供的另外两个关系图，即`scatterplot()`和`lineplot()`。这两个图也可以借助`relplot()`中的`kind`参数来绘制。基本上，`relplot()`默认给我们`scatterplot()`，如果我们传递参数`kind="line"`，它会给我们`lineplot()`。

#### 示例 1：使用`relplot()`可视化 tips 数据集。

```python
import seaborn as sns
sns.set(style="ticks")
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", data=tips)
```

输出：

![](img/image_rsrc9GK.jpg)

#### 示例 2：使用`relplot()`并设置`kind="scatter"`。

```python
import seaborn as sns
sns.set(style="ticks")
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", kind="scatter", data=tips)
```

输出：

![](img/image_rsrc9GK.jpg)

#### 示例 3：使用`relplot()`并设置`kind="line"`。

```python
import seaborn as sns
sns.set(style="ticks")
tips = sns.load_dataset('tips')
sns.relplot(x="total_bill", y="tip", kind="line", data=tips)
```

输出：

![](img/image_rsrc9GM.jpg)



## Seaborn 数据可视化：`scatterplot()` 与 `lineplot()`

虽然这两种图都可以使用 `relplot()` 绘制，但 Seaborn 也提供了专门的函数来可视化这类图表。与 `relplot()` 相比，这些函数还提供了一些其他功能。让我们更详细地讨论这些函数：

### `Seaborn.scatterplot()`

散点图是统计可视化的主要工具。它使用点云来描绘两个变量的联合分布，其中每个点代表数据集中的一个观测值。这种描绘方式允许我们推断出关于它们之间是否存在有意义关系的大量信息。

**语法：**

`seaborn.scatterplot(x=None, y=None, data=None, **kwargs)`

**参数：**

| 参数 | 值 | 用途 |
| --- | --- | --- |
| `x`, `y` | 数值型 | 输入数据变量 |
| `data` | 数据框 | 正在使用的数据集。 |
| `hue`, `size`, `style` | 数据中的名称；可选 | 分组变量，将生成具有不同颜色的元素。 |
| `palette` | 名称、列表或字典；可选 | 用于 `hue` 变量不同级别的颜色。 |
| `hue_order` | 列表；可选 | `hue` 变量级别出现的指定顺序。 |
| `hue_norm` | 元组或 `Normalize` 对象；可选 | 当 `hue` 变量为数值型时，应用于其的颜色图的数据单位归一化。 |
| `sizes` | 列表、字典或元组；可选 | 确定图中每个点的大小。 |
| `size_order` | 列表；可选 | `size` 变量级别出现的指定顺序。 |
| `size_norm` | 元组或 `Normalize` 对象；可选 | 当 `size` 变量为数值型时，用于缩放绘图对象的数据单位归一化。 |
| `markers` | 布尔值、列表或字典；可选 | 确定每个数据点标记形状的对象。 |
| `style_order` | 列表；可选 | `style` 变量级别出现的指定顺序。 |
| `alpha` | 浮点数 | 点的成比例不透明度。 |
| `legend` | `"brief"`, `"full"`, 或 `False`；可选 | 如果为 `"brief"`，数值型 `hue` 和 `size` 变量将用均匀间隔值的样本表示。如果为 `"full"`，每个组将在图例中获得一个条目。如果为 `False`，则不添加图例数据也不绘制图例。 |
| `ax` | `matplotlib` 坐标轴；可选 | 要在其中绘制图的坐标轴对象。 |
| `kwargs` | 键值对 | 其他关键字参数将传递到底层绘图函数。 |

**示例 1：** 使用标记绘制散点图，以区分人们访问餐厅的时间。

```python
import seaborn as sns
sns.set(style="ticks")
tips = sns.load_dataset('tips')
markers = {"Lunch": "s", "Dinner": "X"}
ax = sns.scatterplot(x="total_bill", y="tip", style="time", markers=markers, data=tips)
```

**输出：**

![](img/image_rsrc9GN.jpg)

**示例 2：** 传递数据向量而不是数据框中的名称。

```python
import seaborn as sns
iris = sns.load_dataset("iris")
sns.scatterplot(x=iris.sepal_length, y=iris.sepal_width, hue=iris.species, style=iris.species)
```

**输出：**

![](img/image_rsrc9GP.jpg)

### `Seaborn.lineplot()`

散点图非常有效，但没有普遍最优的可视化类型。对于某些数据集，你可能希望考虑一个变量随时间的变化，或类似连续变量的变化。在这种情况下，绘制折线图是更好的选择。

**语法：**

`seaborn.lineplot(x=None, y=None, data=None, **kwargs)`

**参数：**

| 参数 | 值 | 用途 |
| --- | --- | --- |
| `x`, `y` | 数值型 | 输入数据变量 |
| `data` | 数据框 | 正在使用的数据集。 |
| `hue`, `size`, `style` | 数据中的名称；可选 | 分组变量，将生成具有不同颜色的元素。 |
| `palette` | 名称、列表或字典；可选 | 用于 `hue` 变量不同级别的颜色。 |
| `hue_order` | 列表；可选 | `hue` 变量级别出现的指定顺序。 |
| `hue_norm` | 元组或 `Normalize` 对象；可选 | 当 `hue` 变量为数值型时，应用于其的颜色图的数据单位归一化。 |
| `sizes` | 列表、字典或元组；可选 | 确定图中每个点的大小。 |
| `size_order` | 列表；可选 | `size` 变量级别出现的指定顺序。 |
| `size_norm` | 元组或 `Normalize` 对象；可选 | 当 `size` 变量为数值型时，用于缩放绘图对象的数据单位归一化。 |
| `markers`, `dashes` | 布尔值、列表或字典；可选 | 确定每个数据点标记形状的对象。 |
| `style_order` | 列表；可选 | `style` 变量级别出现的指定顺序。 |
| `units` | 长格式变量 | 标识采样单元的分组变量。使用时，将为每个单元绘制一条具有正确术语的单独线，但不会插入图例条目。当不需要确切身份时，对于显示实验重复分布很有用。 |
| `estimator` | `pandas` 方法的名称或可调用对象或 `None`；可选 | 通过多个观测值在相同 `x` 点聚合向量 `y` 的方法。如果为 `None`，则将绘制所有观测值。 |
| `ci` | 整数或 `"sd"` 或 `None`；可选 | 使用估计器聚合时要绘制的置信区间的大小。`"sd"` 表示绘制标准差。 |
| `n_boot` | 整数；可选 | 用于置信区间测量的引导次数。 |
| `seed` | 整数、`numpy.random.Generator` 或 `numpy.random.RandomState`；可选 | 用于可重复引导的种子或随机数生成器。 |
| `sort` | 布尔值；可选 | 如果为 `True`，则对数据进行排序。 |
| `err_style` | `"band"` 或 `"bars"`；可选 | 使用半透明误差带显示置信区间或离散误差线。 |
| `err_kws` | 关键字参数字典 | 控制误差线美学的附加参数。 |
| `legend` | `"brief"`, `"full"`, 或 `False`；可选 | 如果为 `"brief"`，数值型 `hue` 和 `size` 变量将用均匀间隔值的样本表示。如果为 `"full"`，每个组将在图例中获得一个条目。如果为 `False`，则不添加图例数据也不绘制图例。 |
| `ax` | `matplotlib` 坐标轴；可选 | 要在其中绘制图的坐标轴对象。 |
| `kwargs` | 键值对 | 其他关键字参数将传递到底层绘图函数。 |

**示例 1：** 使用 `lineplot()` 对 `"fmri"` 数据集进行基本可视化。

```python
import seaborn as sns
sns.set(style='whitegrid')
fmri = sns.load_dataset("fmri")
sns.lineplot(x="timepoint", y="signal", data=fmri)
```

**输出：**

![](img/image_rsrc9GR.jpg)

**示例 2：** 根据类别（此处为区域和事件）对数据点进行分组。

```python
import seaborn as sns
sns.set(style='whitegrid')
fmri = sns.load_dataset("fmri")
sns.lineplot(x="timepoint", y="signal", hue="region", style="event", data=fmri)
```

**输出：**

![](img/image_rsrc9GS.jpg)

**示例 3：** 一个复杂的图，可视化 `"dots"` 数据集，以展示 Seaborn 的强大功能。在此示例中，使用了定量颜色映射。

```python
import seaborn as sns
sns.set(style='whitegrid')
dots = sns.load_dataset("dots").query("align == 'dots'")
sns.lineplot(x="time", y="firing_rate", hue="coherence", style="choice", data=dots)
```

**输出：**

![](img/image_rsrc9GT.jpg)

### 使用 Seaborn 折线图进行数据可视化

**前提条件：**

*   Seaborn
*   Matplotlib

以图形方式呈现数据以传达一些信息被称为数据可视化。它基本上是一张图片，帮助人们解释数据所代表的内容，并详细研究其性质。逐行处理大规模数据是一项极其繁琐的任务，因此数据可视化成为理想的替代方案。

Seaborn 是一个基于 `matplotlib` 的 Python 库，用于数据可视化。它提供了一种以统计图表格式呈现数据的媒介，作为传达信息的有吸引力且信息丰富的媒介。

#### 安装

像任何其他 Python 库一样，可以使用 `pip` 轻松安装 Seaborn：

```bash
pip install seaborn
```



这个库是 Anaconda 发行版的一部分，通常如果你的 IDE 受到 Anaconda 支持，只需导入即可使用，但也可以通过以下命令安装：

```
conda install seaborn
```

### 单线图

单线图使用连接数据点的线在 x-y 轴上呈现数据。为了获得图形，Seaborn 内置了一个名为`lineplot()`的函数来绘制线图。

语法：`lineplot(x,y,data)`

其中，

*   `x` – x 轴的数据变量
*   `y` – y 轴的数据变量
*   `data` – 要绘制的数据

示例：

使用的数据集 - 畅销书（该图显示了与亚马逊畅销小说相关的数据。）

```python
# 导入模块
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

# 导入数据
data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\bestsellers.csv")

# 选择所需的行和列
data = data.iloc[2:10, :]

# 绘制单线图
sn.lineplot(x="Year", y="User Rating", data=data)

# 显示图表
plt.show()
```

输出：

![](img/image_rsrc9GU.jpg)

### 设置不同的样式

线图也可以使用 seaborn 模块本身提供的`set()`函数以不同的背景样式显示。

语法：

`set()`

属性：

*   Context：绘图上下文参数
*   Style：定义样式
*   Palette：设置调色板
*   Font：字体
*   Font_scale：设置字体大小
*   Color_codes：如果设置为 True，则激活调色板，颜色的简写符号可以从调色板重新映射。
*   rc：覆盖上述参数的参数

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")
data = data.iloc[2:10, :]
sn.lineplot(x="kepid", y="koi_duration", data=data, hue="koi_score")
sn.set(style="darkgrid")
plt.show()
```

输出：

![](img/image_rsrc9GV.jpg)

### 多线图

有时功能要求数据相互比较，对于这种情况可以绘制多线图。多线图有助于区分数据，以便相对于其他数据进行研究和理解。每个`lineplot`基本上遵循单线图的概念，但在屏幕上的呈现方式不同。每个数据的线图可以通过改变其颜色、线条样式、大小或所有列出的属性来使其不同，并且可以使用刻度尺来读取它。

#### 根据颜色进行区分

`lineplot(x,y,data,hue)`

其中，`hue`决定根据哪个变量来显示数据

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
# 导入模块
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

# 导入数据
data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")

# 选择所需数据
data = data.iloc[2:10, :]

# 使用不同颜色方案绘制数据
sn.lineplot(x="kepid", y="koi_period", data=data, hue="koi_score")

# 显示图表
plt.show()
```

![](img/image_rsrc9GW.jpg)

#### 根据线条样式进行区分

`lineplot(x,y,data,style)`

其中，`style`决定根据哪个变量来显示数据

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")
data = data.iloc[2:10, :]

# 仅使用样式
sn.lineplot(x="kepid", y="koi_period", data=data, style="koi_score")
plt.show()

# 同时使用样式和色调
sn.lineplot(x="kepid", y="koi_period", data=data, hue="koi_score", style="koi_score")
plt.show()
```

输出：

![](img/image_rsrc9GX.jpg)

#### 根据大小进行区分

`lineplot(x,y,data,size)`

其中，`size`决定根据哪个变量来显示数据

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")
data = data.iloc[2:10, :]

# 仅使用样式
sn.lineplot(x="kepid", y="koi_period", data=data, size="koi_score")
plt.show()

# 同时使用样式、大小和色调
sn.lineplot(x="kepid", y="koi_period", data=data, size="koi_score", hue="koi_score", style="koi_score")
plt.show()
```

输出：

![](img/image_rsrc9GY.jpg)

### 线图中的误差线

误差线用于显示线图中的误差率，可用于研究图中的区间。为此，可以使用`err_style`属性。它只接受两个属性，`band`或`bars`。

语法：

`lineplot(x,y,data,err_style)`

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")
data = data.iloc[2:10, :]
sn.lineplot(x="kepid", y="koi_duration", data=data, err_style="band")
plt.show()
```

输出：

![](img/image_rsrc9GZ.jpg)

### 沿线图的调色板

线条描绘的颜色方案可以使用`palette`属性与`hue`一起更改。使用`palette`支持的不同颜色可以从 - SEABORN COLOR PALETTE 中选择。

语法：

`lineplot(x,y,data,hue,palette)`

示例：

使用的数据集 - 累积（数据显示了由 NASA 编制的系外行星空间研究数据集。）

```python
import seaborn as sn
import matplotlib.pyplot as plt
import pandas as pd

data = pd.read_csv("C:\\Users\\Vanshi\\Desktop\\gfg\\cumulative.csv")
data = data.iloc[2:10, :]
sn.lineplot(x="kepid", y="koi_period", data=data, hue="koi_score", palette="pastel")
plt.show()
```

输出：

![](img/image_rsrc9H0.jpg)

### 在 Python 中使用 Seaborn 绘制散点图

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 matplotlib 库之上，并与 pandas 的数据结构紧密集成。

#### 散点图

散点图可以与多个语义分组一起使用，这有助于在图中更好地理解。它们可以绘制二维图形，通过使用`hue`、`size`和`style`参数的语义，可以映射最多三个额外的变量来增强图形。所有参数控制视觉语义，用于识别不同的子集。使用冗余语义有助于使图形更易于理解。

语法：`seaborn.scatterplot(x=None, y=None, hue=None, style=None, size=None, data=None, palette=None, hue_order=None, hue_norm=None, sizes=None, size_order=None, size_norm=None, markers=True, style_order=None, x_bins=None, y_bins=None, units=None, estimator=None, ci=95, n_boot=1000, alpha='auto', x_jitter=None, y_jitter=None, legend='brief', ax=None, **kwargs)`

参数：

*   `x`, `y`：应该是数值型的输入数据变量。
*   `data`：数据框，其中每列是一个变量，每行是一个观测值。
*   `size`：分组变量，将生成不同大小的点。
*   `style`：分组变量，将生成不同标记的点。
*   `palette`：分组变量，将生成不同标记的点。
*   `markers`：确定如何为不同级别绘制标记的对象。
*   `alpha`：点的成比例不透明度。

返回：此方法返回绘制了图表的 Axes 对象。

#### 创建散点图

让我们使用`seaborn.scatterplot()`函数可视化"fmri"数据集。我们将只使用该函数的`x`、`y`参数。

代码：

```python
import seaborn
seaborn.set(style='whitegrid')
fmri = seaborn.load_dataset("fmri")
seaborn.scatterplot(x="timepoint", y="signal", data=fmri)
```

输出：

![](img/image_rsrc9H1.jpg)

根据类别对数据点进行分组，这里是区域和事件。



## Seaborn 散点图与分类图

### 基础散点图

#### 使用 `fmri` 数据集

```python
import seaborn as sns
sns.set(style='whitegrid')
fmri = sns.load_dataset("fmri")
sns.scatterplot(x="timepoint", y="signal", hue="region", style="event", data=fmri)
```

输出：

![](img/image_rsrc9H2.jpg)

#### 使用 `tips` 数据集

```python
import seaborn as sns
sns.set(style='whitegrid')
tip = sns.load_dataset('tips')
sns.scatterplot(x='day', y='tip', data=tip)
```

输出：

![](img/image_rsrc9H3.jpg)

### 散点图属性详解

#### 1. 添加 `marker` 属性

默认使用蓝色圆圈表示数据点。可以通过 `marker` 属性自定义标记样式。

```python
sns.scatterplot(x='day', y='tip', data=tip, marker='+')
```

输出：

![](img/image_rsrc9H4.jpg)

#### 2. 添加 `hue` 属性

使用不同颜色表示数据点，用于分组多个数据变量。

语法：`seaborn.scatterplot(x, y, data, hue)`

```python
sns.scatterplot(x='day', y='tip', data=tip, hue='time')
```

输出：

![](img/image_rsrc9H5.jpg)

上图展示了小费和账单与午餐或晚餐时间的关系。蓝色代表晚餐，橙色代表午餐。

尝试使用 `hue='day'`：

```python
sns.scatterplot(x='day', y='tip', data=tip, hue='day')
```

![](img/image_rsrc9H6.jpg)

#### 3. 添加 `style` 属性

使用不同标记样式分组数据点。

语法：`seaborn.scatterplot(x, y, data, style)`

```python
sns.scatterplot(x='day', y='tip', data=tip, hue="time", style="time")
```

输出：

![](img/image_rsrc9H7.jpg)

#### 4. 添加 `palette` 属性

使用不同颜色映射生成数据点。

语法：`seaborn.scatterplot(x, y, data, palette="color_name")`

```python
sns.scatterplot(x='day', y='tip', data=tip, hue='time', palette='pastel')
```

输出：

![](img/image_rsrc9H8.jpg)

#### 5. 添加 `size` 属性

使用不同大小表示数据点。

语法：`seaborn.scatterplot(x, y, data, size)`

```python
sns.scatterplot(x='day', y='tip', data=tip, hue='size', size="size")
```

输出：

![](img/image_rsrc9H9.jpg)

#### 6. 添加 `legend` 属性

控制图例显示方式：
- `legend='brief'`：简短图例，数值变量用均匀间隔的样本表示
- `legend='full'`：完整图例，每个分组都有条目
- `legend=False`：不显示图例

语法：`seaborn.scatterplot(x, y, data, legend="brief")`

```python
sns.scatterplot(x='day', y='tip', data=tip, hue='day', sizes=(30, 200), legend='brief')
```

输出：

![](img/image_rsrc9HA.jpg)

#### 7. 添加 `alpha` 属性

控制数据点的透明度。

语法：`seaborn.scatterplot(x, y, data, alpha="0.2")`

```python
sns.scatterplot(x='day', y='tip', data=tip, alpha=0.1)
```

输出：

![](img/image_rsrc9HB.jpg)

## 分类图

### 概述

分类图用于可视化变量之间的关系，这些变量可以是数值型或类别型（如组、类或分类）。本文介绍如何使用 Seaborn 库可视化分类变量。

Seaborn 除了是统计绘图库外，还提供了一些默认数据集。我们将使用名为 `tips` 的默认数据集，其中包含餐厅顾客信息，包括是否给小费、性别、是否吸烟等。

#### 加载数据集

```python
import seaborn as sns
from warnings import filterwarnings
df = sns.load_dataset('tips')
df.head()
```

![](img/image_rsrc9HC.jpg)

### 条形图 (`barplot`)

条形图用于按某种方法（默认是均值）聚合分类数据，可以理解为分组操作的可视化。选择分类列作为 x 轴，数值列作为 y 轴，图表会按分类列计算均值。

语法：`barplot([x, y, hue, data, order, hue_order, …])`

```python
sns.set_style('darkgrid')
sns.barplot(x='sex', y='total_bill', data=df, palette='plasma')

# 或者使用标准差作为估计量
import numpy as np
sns.barplot(x='sex', y='total_bill', data=df, palette='plasma', estimator=np.std)
```

输出：

![](img/image_rsrc9HD.jpg)

**分析**：男性平均账单高于女性。
- `palette`：设置图表颜色
- `estimator`：用于每个分类箱内的统计函数

### 计数图 (`countplot`)

计数图统计分类变量的出现次数，是 Seaborn 最简单的图表之一。

语法：`countplot([x, y, hue, data, order, …])`

```python
sns.countplot(x='sex', data=df)
```

输出：

![](img/image_rsrc9HE.jpg)

**分析**：数据集中男性数量多于女性。由于只返回基于分类列的计数，只需指定 x 参数。

### 箱线图 (`boxplot`)

箱线图（又称箱须图）显示定量数据的分布，用于变量间的比较。箱线图显示数据集的四分位数，须线延伸显示其余分布，点表示异常值。

语法：`boxplot([x, y, hue, data, order, hue_order, …])`

```python
sns.boxplot(x='day', y='total_bill', data=df, hue='smoker')
```

输出：

![](img/image_rsrc9HF.jpg)

**分析**：x 取分类列，y 取数值列。可以看到每天的总账单情况。`hue` 参数用于进一步分类。不吸烟者在周五的账单高于吸烟者。

### 小提琴图 (`violinplot`)

类似于箱线图，但提供更高级的可视化，使用核密度估计更好地描述数据分布。

语法：`violinplot([x, y, hue, data, order, …])`

```python
sns.violinplot(x='day', y='total_bill', data=df, hue='sex', split=True)
```

输出：

![](img/image_rsrc9HG.jpg)

**分析**：
- `hue`：使用性别类别进一步分离数据
- `split=True`：为每个级别绘制半个小提琴图，便于直接比较分布

### 散点图 (`stripplot`)

基于类别创建散点图。

语法：`stripplot([x, y, hue, data, order, …])`




### 条形散点图

`sns.stripplot(x='day', y='total_bill', data=df, jitter=True, hue='smoker', dodge=True)`

输出：

![](img/image_rsrc9HH.jpg)

解释/分析 –

*   条形散点图的一个问题是，你无法真正分辨哪些点是堆叠在一起的，因此我们使用 `jitter` 参数来添加一些随机噪声。

*   `jitter` 参数用于添加一定量的抖动（仅沿分类轴），当数据点很多且相互重叠时，这有助于更清晰地观察分布情况。

*   `hue` 用于提供额外的分类区分。

*   设置 `split=True` 可以根据 `hue` 参数指定的类别绘制独立的条形散点图。

### 蜂群图

它与条形散点图非常相似，不同之处在于点的位置经过调整以避免重叠。有些人也喜欢结合小提琴图和条形散点图的思想来形成这种图。使用蜂群图的一个缺点是，有时它们无法很好地扩展到非常大的数据量，并且排列它们需要大量的计算。因此，如果我们想正确地可视化蜂群图，可以将其绘制在小提琴图之上。

语法：

`swarmplot([x, y, hue, data, order, …])`

示例：

Python3

`sns.swarmplot(x='day', y='total_bill', data=df)`

输出：

![](img/image_rsrc9HJ.jpg)

示例：

Python3

`sns.violinplot(x='day', y='total_bill', data=df)`
`sns.swarmplot(x='day', y='total_bill', data=df, color='black')`

输出：

![](img/image_rsrc9HK.jpg)

#### 因子图

它是所有这些图中最通用的，并提供了一个名为 `kind` 的参数来选择我们想要的图的类型，从而省去了单独编写这些图的麻烦。`kind` 参数可以是 `bar`、`violin`、`swarm` 等。

语法：

`sns.factorplot([x, y, hue, data, row, col, …])`

示例：

Python3

`sns.factorplot(x='day', y='total_bill', data=df, kind='bar')`

输出：

![](img/image_rsrc9HM.jpg)

### Python 中使用 seaborn 的条形图

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### `seaborn.barplot()`

`seaborn.barplot()` 方法用于绘制条形图。条形图通过每个矩形的高度表示数值变量的集中趋势估计值，并使用误差条提供该估计值周围不确定性的某种指示。

语法：`seaborn.barplot(x=None, y=None, hue=None, data=None, order=None, hue_order=None, estimator=<function mean at 0x7fa4c4f67940>, ci=95, n_boot=1000, units=None, seed=None, orient=None, color=None, palette=None, saturation=0.75, errcolor='.26', errwidth=None, capsize=None, dodge=True, ax=None, **kwargs)`

参数：此方法接受以下参数，描述如下：

*   `x`, `y`：此参数接受数据中的变量名或向量数据，用于绘制长格式数据的输入。
*   `hue`：（可选）此参数接受用于颜色编码的列名。
*   `data`：（可选）此参数接受 DataFrame、数组或数组列表，用于绘图的数据集。如果 `x` 和 `y` 缺失，则将其解释为宽格式。否则，应为长格式。
*   `color`：（可选）此参数接受 matplotlib 颜色，所有元素的颜色，或渐变调色板的种子。

返回：返回绘图所在的 `Axes` 对象。

#### 在 Seaborn 条形图中使用不同属性对变量进行分组

示例 1：绘制一组按分类变量分组的垂直条形图。

使用 seaborn 创建一个简单的条形图。

语法：

`seaborn.barplot(x, y, data)`

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 绘制类别与票价的条形图
sns.barplot(x='class', y='fare', data=df)

# 显示图表
plt.show()
```

输出：

![条形图 - 1](img/image_rsrc9HN.jpg)

示例 2：绘制一组带有两个变量嵌套分组的垂直条形图。

使用 `hue` 参数和两个变量创建条形图。

语法：

`seaborn.barplot(x, y, data, hue)`

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 绘制类别与票价的条形图，并按性别分组
sns.barplot(x='class', y='fare', hue='sex', data=df)

# 显示图表
plt.show()
```

输出：

![条形图-2](img/image_rsrc9HP.jpg)

示例 3：显示水平条形图。

交换 `data` 变量，而不是两个数据变量，这意味着轴将每个数据变量表示为一个轴。

`X` 表示 x 轴，`y` 表示 y 轴。

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 绘制票价与类别的水平条形图，并按性别分组
sns.barplot(x='fare', y='class', hue='sex', data=df)

# 显示图表
plt.show()
```

输出：

![条形图-3](img/image_rsrc9HR.jpg)

示例 4：按给定顺序绘制所有条形。

通过传递显式的 `order` 来控制条形图顺序。

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 按给定顺序绘制类别与票价的条形图
sns.barplot(x='class', y='fare', data=df, order=["Third", "Second", "First"])

# 显示图表
plt.show()
```

输出：

![条形图-4](img/image_rsrc9HS.jpg)

示例 5：使用 `color` 属性以单一颜色绘制所有条形。

所有元素的颜色。

语法：

`seaborn.barplot(x, y, data, color)`

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 使用相同颜色绘制类别与票价的条形图
sns.barplot(x='class', y='fare', data=df, color="salmon")

# 显示图表
plt.show()
```

输出：

![条形图-5](img/image_rsrc9HT.jpg)

示例 6：使用 `ci` 属性绘制没有误差条的条形图。

我们将使用 `None`，这意味着不执行引导，也不会绘制误差条。

语法：

`seaborn.barplot(x, y, data, ci)`

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# 绘制类别与票价的条形图
# 不带误差条
sns.barplot(x='class', y='fare', data=df, ci=None)

# 显示图表
plt.show()
```

输出：

![条形图-6](img/image_rsrc9HU.jpg)

示例 7：使用 `palette` 为 `hue` 变量的不同级别指定颜色。

使用 `palette`，我们可以生成不同颜色的点。在下面的示例中，我们可以看到 `palette` 可以负责生成具有不同颜色映射值的条形图。

语法：

`seaborn.barplot(x, y, data, palette="color_name")`

*   Python3

```python
# 导入所需的库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

sns.barplot(x='class', y='fare', hue='sex', data=df, palette='pastel')

# 显示图表
plt.show()
```

输出：

![](img/image_rsrc9HV.jpg)

`palette` 的可能值有：

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r,
GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r,
Pastel1, Pastel1_r, Pastel2, Pastel2_r, PiYG, PiYG_r, PuBu, PuBuGn, PuBuGn_r, PuBu_r, PuOr, PuOr_r, PuRd, PuRd_r,
Purples, Purples_r, RdBu, RdBu_r, RdGy, RdGy_r, RdPu, RdPu_r, RdYlBu, RdYlBu_r, RdYlGn, RdYlGn_r, Reds, Reds_r, Set1,





### Seaborn 可视化示例

#### 示例 8：使用统计函数 `NumPy.median` 和 `NumPy.mean` 进行估计

在每个分类箱内使用统计函数 `NumPy.median` 和 `NumPy.mean` 进行估计。

##### Python3

```python
# importing the required library
import seaborn as sns
from numpy import median
import matplotlib.pyplot as plt

# read a titanic.csv file
# from seaborn library
df = sns.load_dataset('titanic')
sns.barplot(x='class', y='fare', hue='sex', data=df, estimator=median)

# Show the plot
plt.show()
```

**输出：**

![](img/image_rsrc9HW.jpg)

##### 使用 `NumPy.mean`

```python
from numpy import mean
sns.barplot(x='class', y='fare', hue='sex', data=df, estimator=mean)
```

**输出：**

![](img/image_rsrc9HX.jpg)

#### 示例 9：使用 `saturation` 参数

`saturation` 参数用于设置绘制颜色时原始饱和度的比例。较大的色块通常使用略微降低饱和度的颜色效果更好，但如果希望绘图颜色与输入颜色规范完全匹配，请将其设置为 1。

**语法：**

`seaborn.barplot(x, y, data, saturation)`

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a titanic.csv file
# from seaborn library
df = sns.load_dataset('titanic')
sns.barplot(x='class', y='fare', hue='sex', data=df, saturation=0.1)

# Show the plot
plt.show()
```

**输出：**

![](img/image_rsrc9HY.jpg)

#### 示例 10：使用 `matplotlib.axes.Axes.bar()` 参数控制样式

我们可以使用 `linewidth` 设置框架绘图元素的灰色线条的宽度。增加 `linewidth` 时，点也会自动增大。

**语法：**

`seaborn.barplot(x, y, data, linewidth, edgecolor)`

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a titanic.csv file
# from seaborn library
df = sns.load_dataset('titanic')
sns.barplot(x="class", y="fare", data=df,
            linewidth=2.5, facecolor=(1, 1, 1, 0),
            errcolor=".2", edgecolor=".2")
```

**输出：**

![](img/image_rsrc9HZ.jpg)

### 使用 Seaborn 的 Countplot

Seaborn 是一个用于 Python 中统计图形绘制的优秀可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### `seaborn.countplot()`

`seaborn.countplot()` 方法用于使用条形图显示每个分类箱中的观测计数。

**语法：** `seaborn.countplot(x=None, y=None, hue=None, data=None, order=None, hue_order=None, orient=None, color=None, palette=None, saturation=0.75, dodge=True, ax=None, **kwargs)`

**参数：** 此方法接受以下参数：

*   `x`, `y`：此参数接受数据中的变量名或向量数据，可选，用于绘制长格式数据的输入。
*   `hue`：（可选）此参数接受用于颜色编码的列名。
*   `data`：（可选）此参数接受 DataFrame、数组或数组列表，用于绘图的数据集。如果 `x` 和 `y` 缺失，则解释为宽格式。否则，预期为长格式。
*   `order`, `hue_order`：（可选）此参数接受字符串列表。用于绘制分类级别的顺序，否则级别从数据对象推断。
*   `orient`：（可选）此参数接受 `"v"` | `"h"`，绘图的方向（垂直或水平）。这通常从输入变量的 dtype 推断，但可用于指定当“分类”变量是数值型或绘制宽格式数据时。
*   `color`：（可选）此参数接受 `matplotlib` 颜色，所有元素的颜色，或渐变调色板的种子。
*   `palette`：（可选）此参数接受调色板名称、列表或字典，用于 `hue` 变量不同级别的颜色。应该是可以被 `color_palette()` 解释的内容，或者是将 `hue` 级别映射到 `matplotlib` 颜色的字典。
*   `saturation`：（可选）此参数接受浮点值，绘制颜色时原始饱和度的比例。较大的色块通常使用略微降低饱和度的颜色效果更好，但如果希望绘图颜色与输入颜色规范完全匹配，请将其设置为 1。
*   `dodge`：（可选）此参数接受布尔值，当使用 `hue` 嵌套时，元素是否应沿分类轴移动。
*   `ax`：（可选）此参数接受 `matplotlib` Axes，用于绘制绘图的 Axes 对象，否则使用当前 Axes。
*   `kwargs`：此参数接受键、值映射，其他关键字参数传递给 `matplotlib.axes.Axes.bar()`。

**返回值：** 返回绘图所在的 Axes 对象。

以下示例说明了 `seaborn` 库的 `countplot()` 方法。

#### 在 Seaborn countplot 中使用不同属性分组变量

##### 示例 1：显示单个分类变量的值计数

如果我们只使用一个数据变量而不是两个数据变量，则意味着轴将这些数据变量中的每一个表示为一个轴。

`X` 表示 x 轴，`y` 表示 y 轴。

**语法：**

`seaborn.countplot(x)`

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a tips.csv file from seaborn library
df = sns.load_dataset('tips')

# count plot on single categorical variable
sns.countplot(x='sex', data=df)

# Show the plot
plt.show()
```

**输出：**

![Countplot-1](img/image_rsrc9J0.jpg)

##### 示例 2：显示两个分类变量的值计数并使用 `hue` 参数

当点绘制在二维中时，可以通过根据第三个变量为点着色来向绘图添加另一个维度。

**语法：**

`seaborn.countplot(x, y, hue, data)`

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a tips.csv file from seaborn library
df = sns.load_dataset('tips')

# count plot on two categorical variables
sns.countplot(x='sex', hue="smoker", data=df)

# Show the plot
plt.show()
```

**输出：**

![countplot-2](img/image_rsrc9J1.jpg)

##### 示例 3：水平绘制条形图

在上面的示例中，我们看到了如何绘制单个水平 countplot，这里可以通过交换数据变量与另一个轴来执行多个水平 countplot。

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a tips.csv file from seaborn library
df = sns.load_dataset('tips')

# count plot along y axis
sns.countplot(y='sex', hue="smoker", data=df)

# Show the plot
plt.show()
```

**输出：**

![countplot-3](img/image_rsrc9J2.jpg)

##### 示例 4：使用不同的调色板属性

使用 `palette`，我们可以生成具有不同颜色的点。在下面的示例中，我们可以看到 `palette` 可以负责生成具有不同 colormap 值的 countplot。

**语法：**

`seaborn.countplot(x, y, data, hue, palette)`

##### Python3

```python
# importing the required library
import seaborn as sns
import matplotlib.pyplot as plt

# read a tips.csv file from seaborn library
df = sns.load_dataset('tips')

# use a different colour palette in count plot
sns.countplot(x='sex', data=df, palette="Set2")

# Show the plot
plt.show()
```

**输出：**

![countplot-4](img/image_rsrc9J3.jpg)

`palette` 的可能值包括：

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r,
GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r,
Set1_r, Set2, Set2_r, Set3, Set3_r, Spectral, Spectral_r, Wistia, Wistia_r, YlGn, YlGnBu, YlGnBu_r, YlGn_r, YlOrBr,
YlOrBr_r, YlOrRd, YlOrRd_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, bone, bone_r, brg, brg_r, bwr, bwr_r,
cividis, cividis_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, flag, flag_r, gist_earth,
gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern




### Seaborn 可视化示例

#### 示例 5：在绘图中使用颜色参数

使用颜色属性为所有元素设置颜色。

**语法：**

`seaborn.countplot(x, y, data, color)`

##### Python3

```python
# 导入所需库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

sns.countplot(x='class', y='fare', hue='sex', data=df, color="salmon")

# 显示绘图
plt.show()
```

**输出：**

![输出](img/image_rsrc9J4.jpg)

#### 示例 6：在绘图中使用饱和度参数

原始饱和度的比例，用于绘制颜色。较大的色块通常在略微降低饱和度时看起来更好，但如果希望绘图颜色与输入颜色规范完全匹配，请将此值设置为 1。

**语法：**

`seaborn.colorplot(x, y, data, saturation)`

##### Python3

```python
# 导入所需库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# class v / s fare barplot
sns.countplot(x='sex', data=df, color="salmon", saturation=0.1)

# 显示绘图
plt.show()
```

**输出：**

![输出](img/image_rsrc9J5.jpg)

#### 示例 7：使用 `matplotlib.axes.Axes.bar()` 参数控制样式

我们可以使用 `linewidth` 设置构成绘图元素的灰色线条的宽度。增加 `linewidth` 时，点也会自动增大。

**语法：**

`seaborn.countplot(x, y, data, linewidth, edgecolor)`

##### Python3

```python
# 导入所需库
import seaborn as sns
import matplotlib.pyplot as plt

# 从 seaborn 库读取 titanic.csv 文件
df = sns.load_dataset('titanic')

# class v / s fare barplot
sns.countplot(x='sex', data=df, color="salmon", facecolor=(0, 0, 0, 0), linewidth=5, edgecolor=sns.color_palette("BrBG", 2))

# 显示绘图
plt.show()
```

**输出：**

![输出](img/image_rsrc9J6.jpg)

### Colormap 可能的值

`Accent`, `Accent_r`, `Blues`, `Blues_r`, `BrBG`, `BrBG_r`, `BuGn`, `BuGn_r`, `BuPu`, `BuPu_r`, `CMRmap`, `CMRmap_r`, `Dark2`, `Dark2_r`, `GnBu`, `GnBu_r`, `Greens`, `Greens_r`, `Greys`, `Greys_r`, `OrRd`, `OrRd_r`, `Oranges`, `Oranges_r`, `PRGn`, `PRGn_r`, `Paired`, `Paired_r`, `Pastel1`, `Pastel1_r`, `Pastel2`, `Pastel2_r`, `PiYG`, `PiYG_r`, `PuBu`, `PuBuGn`, `PuBuGn_r`, `PuBu_r`, `PuOr`, `PuOr_r`, `PuRd`, `PuRd_r`, `Purples`, `Purples_r`, `RdBu`, `RdBu_r`, `RdGy`, `RdGy_r`, `RdPu`, `RdPu_r`, `RdYlBu`, `RdYlBu_r`, `RdYlGn`, `RdYlGn_r`, `Reds`, `Reds_r`, `Set1`, `Set1_r`, `Set2`, `Set2_r`, `Set3`, `Set3_r`, `Spectral`, `Spectral_r`, `Wistia`, `Wistia_r`, `YlGn`, `YlGnBu`, `YlGnBu_r`, `YlGn_r`, `YlOrBr`, `YlOrBr_r`, `YlOrRd`, `YlOrRd_r`, `afmhot`, `afmhot_r`, `autumn`, `autumn_r`, `binary`, `binary_r`, `bone`, `bone_r`, `brg`, `brg_r`, `bwr`, `bwr_r`, `cividis`, `cividis_r`, `cool`, `cool_r`, `coolwarm`, `coolwarm_r`, `copper`, `copper_r`, `cubehelix`, `cubehelix_r`, `flag`, `flag_r`, `gist_earth`, `gist_earth_r`, `gist_gray`, `gist_gray_r`, `gist_heat`, `gist_heat_r`, `gist_ncar`, `gist_ncar_r`, `gist_rainbow`, `gist_rainbow_r`, `gist_stern`

### 使用 Seaborn 绘制箱线图

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### 箱线图

箱线图有助于维护定量数据的分布，以便于比较变量或跨分类变量的水平。箱线图的主体显示四分位数和中位数的置信区间（如果启用）。中位数在每个箱体的中位数处有水平线，而须线是延伸到最极端非离群数据点的垂直线，帽线是须线末端的水平线。

**语法：** `seaborn.boxplot(x=None, y=None, hue=None, data=None, order=None, hue_order=None, orient=None, color=None, palette=None, saturation=0.75, width=0.8, dodge=True, fliersize=5, linewidth=None, whis=1.5, ax=None, **kwargs)`

**参数：**

- `x`, `y`, `hue`: 用于绘制长格式数据的输入。
- `data`: 用于绘制的数据集。如果 `x` 和 `y` 缺失，则解释为宽格式。
- `color`: 所有元素的颜色。

**返回值：** 返回绘制了绘图的 `Axes` 对象。

#### 示例 1：使用 `violinplot()` 对 "fmri" 数据集进行基本可视化

##### Python3

```python
import seaborn
seaborn.set(style='whitegrid')
fmri = seaborn.load_dataset("fmri")
seaborn.boxplot(x="timepoint", y="signal", data=fmri)
```

**输出：**

![输出](img/image_rsrc9J7.jpg)

#### 示例 2：使用 `boxplot()` 对 "tips" 数据集进行基本可视化

##### Python3

```python
import seaborn
seaborn.set(style='whitegrid')
tip = seaborn.load_dataset('tips')
seaborn.boxplot(x='day', y='tip', data=tip)
```

**输出：**

![输出](img/image_rsrc9J8.jpg)

### 在 Seaborn 箱线图中使用不同属性对变量进行分组

#### 1. 仅使用一个轴绘制单个水平箱线图

如果我们只使用一个数据变量而不是两个数据变量，那么这意味着轴将这些数据变量中的每一个表示为一个轴。

`X` 表示 x 轴，`y` 表示 y 轴。

**语法：**

`seaborn.boxplot(x)`

##### Python3

```python
# Python 程序，用于说明使用 seaborn 中内置数据集的箱线图
# 导入所需模块
import seaborn

# 用于设置绘图背景样式的
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")
seaborn.boxplot(x=tip['total_bill'])
```

**输出：**

![输出](img/image_rsrc9J9.jpg)

#### 2. 绘制水平箱线图

在上面的示例中，我们看到了如何绘制单个水平箱线图，这里可以通过将数据变量与另一个轴交换来执行多个水平箱线图。

##### Python3

```python
# Python 程序，用于说明使用 seaborn 中内置数据集的箱线图
# 导入所需模块
import seaborn

# 用于设置绘图背景样式的
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")
seaborn.boxplot(x='tip', y='day', data=tip)
```

**输出：**

![输出](img/image_rsrc9JA.jpg)

#### 3. 使用 `hue` 参数

当点在二维中绘制时，可以通过根据第三个变量为点着色来向绘图添加另一个维度。

**语法：**

`seaborn.boxplot(x, y, hue, data)`

##### Python3

```python
# Python 程序，用于说明使用 seaborn 中内置数据集的箱线图
# 导入所需模块
import seaborn

# 用于设置绘图背景样式的
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("fmri")
seaborn.boxplot(x="timepoint", y="signal", hue="region", data=fmri)
```

**输出：**

![输出](img/image_rsrc9JB.jpg)

#### 4. 使用 `linewidth` 在数据点周围绘制轮廓

构成绘图元素的灰色线条的宽度。增加 `linewidth` 时，点也会自动增大。

**语法：**

`seaborn.boxplot(x, y, data, linewidth)`

##### Python3

```python
# Python 程序，用于说明使用 seaborn 中内置数据集的箱线图
# 导入所需模块
import seaborn

# 用于设置绘图背景样式的
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")
seaborn.boxplot(x='day', y='tip', data=tip, linewidth=2.5)
```

**输出：**

![输出](img/image_rsrc9JC.jpg)

#### 5. 在主要分类轴的不同位置绘制 `hue` 变量的每个级别

当使用 `hue` 嵌套时，将 `dodge` 设置为 `True` 将沿分类轴分离不同 `hue` 级别的点。`Palette` 用于 `hue` 变量的不同级别。

**语法：**

`seaborn.boxplot(x, y, data, hue, palette, dodge)`

##### Python3



# 使用 Seaborn 内置数据集绘制箱线图的 Python 程序

```python
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")

seaborn.boxplot(x="day", y="total_bill", hue="smoker", data=tips, palette="Set2", dodge=True)
```

输出：

![](img/image_rsrc9JD.jpg)

`palette`的可能取值为：

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r, GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r, Pastel1, Pastel1_r, Pastel2, Pastel2_r, PiYG, PiYG_r, PuBu, PuBuGn, PuBuGn_r, PuBu_r, PuOr, PuOr_r, PuRd, PuRd_r, Purples, Purples_r, RdBu, RdBu_r, RdGy, RdGy_r, RdPu, RdPu_r, RdYlBu, RdYlBu_r, RdYlGn, RdYlGn_r, Reds, Reds_r, Set1, Set1_r, Set2, Set2_r, Set3, Set3_r, Spectral, Spectral_r, Wistia, Wistia_r, YlGn, YlGnBu, YlGnBu_r, YlGn_r, YlOrBr, YlOrBr_r, YlOrRd, YlOrRd_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, bone, bone_r, brg, brg_r, bwr, bwr_r, cividis, cividis_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, flag, flag_r, gist_earth, gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern

#### 6. 控制绘图方向（垂直或水平）

当我们使用`orient`参数为`"h"`时，它绘制的是水平方向；如果使用`"v"`，则指的是垂直方向。

语法：

```python
seaborn.boxplot(data, orient)
```

```python
# 使用 Seaborn 内置数据集绘制箱线图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")

seaborn.boxplot(data=tip, orient="h")
```

输出：

![](img/image_rsrc9JE.jpg)

让我们检查垂直方向：

```python
seaborn.boxplot(data=tip, orient="v")
```

输出：

![](img/image_rsrc9JF.jpg)

#### 7. 使用颜色属性为所有元素着色

```python
# 使用 Seaborn 内置数据集绘制箱线图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tip = seaborn.load_dataset("tips")

seaborn.boxplot(x='day', y='tip', data=tip, color="green")
```

输出：

![](img/image_rsrc9JG.jpg)

### 使用 Seaborn 绘制小提琴图

Seaborn 是一个用于 Python 中统计图形绘制的出色可视化库。它提供了美观的默认样式和调色板，使统计图更具吸引力。它建立在 matplotlib 库之上，并与 pandas 的数据结构紧密集成。

#### 小提琴图

小提琴图执行与须线图或箱线图类似的活动。因为它在一个或多个分类变量上显示多个定量数据。它是在多个单元上显示多个数据的一种有效且吸引人的方式。“宽格式”数据框有助于维护每个数值列，这些列可以在图形上绘制。可以使用 NumPy 或 Python 对象，但 pandas 对象更可取，因为关联的名称将用于注释轴。

语法：`seaborn.violinplot(x=None, y=None, hue=None, data=None, order=None, hue_order=None, bw='scott', cut=2, scale='area', scale_hue=True, gridsize=100, width=0.8, inner='box', split=False, dodge=True, orient=None, linewidth=None, color=None, palette=None, saturation=0.75, ax=None, **kwargs)`

参数：

- `x`, `y`, `hue`：用于绘制长格式数据的输入。
- `data`：用于绘图的数据集。
- `scale`：用于缩放每个小提琴宽度的方法。

返回值：此方法返回绘制了图形的 Axes 对象。

#### 示例 1：使用`violinplot()`对“fmri”数据集进行基本可视化

```python
import seaborn

seaborn.set(style='whitegrid')

fmri = seaborn.load_dataset("fmri")

seaborn.violinplot(x="timepoint", y="signal", data=fmri)
```

输出：

![](img/image_rsrc9JH.jpg)

#### 示例 2：根据类别对数据点进行分组，此处为区域和事件

```python
import seaborn

seaborn.set(style='whitegrid')

fmri = seaborn.load_dataset("fmri")

seaborn.violinplot(x="timepoint", y="signal", hue="region", style="event", data=fmri)
```

输出：

![](img/image_rsrc9JJ.jpg)

#### 示例 3：使用`lineplot()`对“tips”数据集进行基本可视化

```python
import seaborn

seaborn.set(style='whitegrid')

tip = seaborn.load_dataset('tips')

seaborn.violinplot(x='day', y='tip', data=tip)
```

输出：

![](img/image_rsrc9JK.jpg)

### 在 Seaborn 小提琴图中使用不同属性对变量进行分组

#### 1. 仅使用一个轴绘制单个水平小提琴图

如果我们只使用一个数据变量而不是两个数据变量，那么这意味着该轴将每个数据变量表示为一个轴。

`X`表示 x 轴，`y`表示 y 轴。

语法：

```python
seaborn.violinplot(x)
```

```python
# 使用 Seaborn 内置数据集绘制小提琴图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tips = seaborn.load_dataset("tips")

seaborn.violinplot(x=tips["total_bill"])
```

输出：

![](img/image_rsrc9JM.jpg)

#### 2. 绘制水平小提琴图

在上面的例子中，我们看到了如何绘制单个水平小提琴图，这里可以通过交换数据变量与另一个轴来执行多个水平绘图。

```python
# 使用 Seaborn 内置数据集绘制小提琴图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tips = seaborn.load_dataset("tips")

seaborn.violinplot(x="tip", y="day", data=tips)
```

输出：

![](img/image_rsrc9JN.jpg)

#### 3. 使用`hue`参数

当点在二维中绘制时，可以通过根据第三个变量为点着色来向绘图添加另一个维度。

语法：

```python
sns.violinplot(x, y, hue, data)
```

```python
# 使用 Seaborn 内置数据集绘制小提琴图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tips = seaborn.load_dataset("tips")

seaborn.violinplot(x="day", y="total_bill", hue="time", data=tips)
```

输出：

![](img/image_rsrc9JP.jpg)

#### 4. 使用`linewidth`绘制数据点周围的轮廓

构成绘图元素的灰色线条的宽度。每当我们增加`linewidth`时，点也会自动增加。

语法：

```python
seaborn.violinplot(x, y, data, linewidth)
```

```python
# 使用 Seaborn 内置数据集绘制小提琴图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tips = seaborn.load_dataset("tips")

seaborn.violinplot(x='day', y='tip', data=tips, linewidth=4)
```

输出：

![](img/image_rsrc9JR.jpg)

#### 5. 在主要分类轴的不同位置绘制`hue`变量的每个级别

当使用`hue`嵌套时，将`dodge`设置为`True`将沿着分类轴分离不同`hue`级别的点。`Palette`用于`hue`变量的不同级别。

语法：

```python
seaborn.violinplot(x, y, data, hue, palette, dodge)
```

```python
# 使用 Seaborn 内置数据集绘制小提琴图的 Python 程序
# 导入所需模块
import seaborn

# 用于设置绘图背景样式
seaborn.set(style="whitegrid")

#### 加载数据集
tips = seaborn.load_dataset("tips")

seaborn.violinplot(x="day", y="total_bill", hue="smoker", data=tips, palette="Set2", dodge=True)
```

输出：

![](img/image_rsrc9JS.jpg)

`palette`的可能取值为：



### Seaborn 可视化参数详解

#### 调色板（Palette）选项

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r,
GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r,
Pastel1, Pastel1_r, Pastel2, Pastel2_r, PiYG, PiYG_r, PuBu, PuBuGn, PuBuGn_r, PuBu_r, PuOr, PuOr_r, PuRd, PuRd_r,
Purples, Purples_r, RdBu, RdBu_r, RdGy, RdGy_r, RdPu, RdPu_r, RdYlBu, RdYlBu_r, RdYlGn, RdYlGn_r, Reds, Reds_r, Set1,
Set1_r, Set2, Set2_r, Set3, Set3_r, Spectral, Spectral_r, Wistia, Wistia_r, YlGn, YlGnBu, YlGnBu_r, YlGn_r, YlOrBr,
YlOrBr_r, YlOrRd, YlOrRd_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, bone, bone_r, brg, brg_r, bwr, bwr_r,
cividis, cividis_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, flag, flag_r, gist_earth,
gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern

#### 7. 通过显式顺序控制小提琴图顺序

```python
# Python program to illustrate
# violinplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
# use to set style of background of plot
seaborn.set(style="whitegrid")
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.violinplot(x="time", y="tip", data=tips, order=["Dinner", "Lunch"])
```

输出：

![](img/image_rsrc9JT.jpg)

#### 8. 添加调色板（palette）属性

使用调色板可以生成不同颜色的点。在下面的例子中，我们可以看到调色板可以负责生成具有不同颜色映射值的小提琴图。

语法：

`seaborn.violinplot(x, y, data, palette="color_name")`

```python
# Python program to illustrate
# violinplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
# use to set style of background of plot
seaborn.set(style="whitegrid")
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.violinplot(x='day', y='total_bill', data=tips, hue='time', palette='pastel')
```

输出：

![](img/image_rsrc9JU.jpg)

#### 9. 添加饱和度（saturation）参数

绘制颜色时原始饱和度的比例。较大的色块通常在稍微降低饱和度时看起来更好，但如果您希望绘图颜色与输入颜色规范完全匹配，请将其设置为 `1`。

语法：

`seaborn.violinplot(x, y, data, saturation)`

```python
# Python program to illustrate
# violinplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
# use to set style of background of plot
seaborn.set(style="whitegrid")
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.violinplot(x='day', y='tip', data=tips, saturation=0.03)
```

输出：

![](img/image_rsrc9JV.jpg)

#### 10. 添加颜色（color）参数

它将为所有元素设置颜色，或作为渐变调色板的种子。

语法：

`seaborn.violinplot(x, y, data, color)`

```python
# Python program to illustrate
# violinplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
# use to set style of background of plot
seaborn.set(style="whitegrid")
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.violinplot(x='day', y='tip', data=tips, color="Yellow")
```

输出：

![](img/image_rsrc9JW.jpg)

#### 11. 按每个分箱中的观测数量缩放小提琴宽度

```python
# Python program to illustrate
# violinplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
# use to set style of background of plot
seaborn.set(style="whitegrid")
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.violinplot(x="day", y="total_bill", hue="sex", data=tips, palette="Set2", split=True, scale="count")
```

输出：

![](img/image_rsrc9JX.jpg)

### 使用 Seaborn 在 Python 中绘制条形图（Stripplot）

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### 条形图（Strip plot）

条形图可以单独绘制。它是箱线图或小提琴图的良好补充，可以在显示所有观测值的同时，提供底层分布的某种表示。它用于绘制基于类别的散点图。

语法：`seaborn.stripplot(*, x=None, y=None, hue=None, data=None, order=None, hue_order=None, jitter=True, dodge=False, orient=None, color=None, palette=None, size=5, edgecolor='gray', linewidth=0, ax=None, **kwargs)`

参数：

*   `x`, `y`, `hue`: 用于绘制长格式数据的输入。
*   `data`: 用于绘制的数据集。
*   `order`: 绘制分类级别的顺序。
*   `color`: 所有元素的颜色，或渐变调色板的种子。

返回：此方法返回绘制了图形的 `Axes` 对象。

示例：使用 `stripplot()` 对 "tips" 数据集进行基本可视化

```python
import seaborn
import matplotlib.pyplot as plt
seaborn.set(style='whitegrid')
tip = seaborn.load_dataset("tips")
seaborn.stripplot(x="day", y="total_bill", data=tip)
plt.show()
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20201015151658/strip1.jpeg`](img/image_rsrc9JY.jpg)

#### 使用 Stripplot 绘制单个水平条形图

如果我们只使用一个数据变量而不是两个数据变量，那么这意味着该轴将这些数据变量中的每一个表示为一个轴。

`X` 表示 x 轴，`y` 表示 y 轴。

语法：

`seaborn.stripplot(x)`

代码：

```python
# Python program to illustrate
# Stripplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
import matplotlib.pyplot as plt
# use to set style of background of plot
seaborn.set(style='whitegrid')
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.stripplot(x=tips["total_bill"])
```

输出：

![](img/image_rsrc9JZ.jpg)

#### 使用 jitter 参数绘制条形图

`jitter` 可用于提供沿水平轴的位移，这在存在大量数据点簇时非常有用。您可以指定抖动量（均匀随机变量支持宽度的一半），或者只使用 `True` 作为良好的默认值。

语法：

`seaborn.stripplot(x, y, data, jitter)`

代码：

```python
# Python program to illustrate
# Stripplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
import matplotlib.pyplot as plt
# use to set style of background of plot
seaborn.set(style='whitegrid')
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.stripplot(x="day", y="total_bill", data=tips, jitter=0.1)
```

输出：

![](img/image_rsrc9K0.jpg)

#### 使用 linewidth 在数据点周围绘制轮廓

绘制图形元素的灰色线条的宽度。当我们增加 `linewidth` 时，点也会自动增加。

语法：

`seaborn.stripplot(x, y, data, linewidth)`

```python
# Python program to illustrate
# Stripplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
import matplotlib.pyplot as plt
# use to set style of background of plot
seaborn.set(style='whitegrid')
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.stripplot(y="total_bill", x="day", data=tips, linewidth=3)
```

输出：

![](img/image_rsrc9K1.jpg)

我们可以使用 `edgecolor` 更改颜色

```python
seaborn.stripplot(y="total_bill", x="day", data=tips, linewidth=2, edgecolor='green')
```

输出：

![](img/image_rsrc9K2.jpg)

#### 使用 hue 参数绘制条形图

当点在二维中绘制时，可以通过根据第三个变量为点着色来向绘图添加另一个维度。

语法：

`sns.stripplot(x, y, hue, data)`

```python
# Python program to illustrate
# Stripplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn
import matplotlib.pyplot as plt
# use to set style of background of plot
seaborn.set(style='whitegrid')
# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.stripplot(x="day", y="total_bill", hue="time", data=tips)
```



## Python Seaborn 可视化教程

### Stripplot 使用

```python
import seaborn
import matplotlib.pyplot as plt

seaborn.set(style='whitegrid')
tips = seaborn.load_dataset("tips")
seaborn.stripplot(x="sex", y="total_bill", hue="day", data=tips)
```

输出：

![](img/image_rsrc9K3.jpg)

在主要分类轴的不同位置绘制色调变量的每个层级。

当使用色调嵌套时，将 `dodge` 设置为 `True` 会将不同色调层级的条带沿分类轴分开。而 `palette` 用于色调变量的不同层级。

语法：

`seaborn.stripplot(x, y, data, hue, palette, dodge)`

```python
seaborn.stripplot(x="day", y="total_bill", hue="smoker", data=tips, palette="Set2", dodge=True)
```

输出：

![](img/image_rsrc9K4.jpg)

`palette` 的可能值有：

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r, GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r, Pastel1, Pastel1_r, Pastel2, Pastel2_r, PiYG, PiYG_r, PuBu, PuBuGn, PuBuGn_r, PuBu_r, PuOr, PuOr_r, PuRd, PuRd_r, Purples, Purples_r, RdBu, RdBu_r, RdGy, RdGy_r, RdPu, RdPu_r, RdYlBu, RdYlBu_r, RdYlGn, RdYlGn_r, Reds, Reds_r, Set1, Set1_r, Set2, Set2_r, Set3, Set3_r, Spectral, Spectral_r, Wistia, Wistia_r, YlGn, YlGnBu, YlGnBu_r, YlGn_r, YlOrBr, YlOrBr_r, YlOrRd, YlOrRd_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, bone, bone_r, brg, brg_r, bwr, bwr_r, cividis, cividis_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, flag, flag_r, gist_earth, gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern, gist_stern_r, gist_yarg, gist_yarg_r, gnuplot, gnuplot2, gnuplot2_r, gnuplot_r, gray, gray_r, hot, hot_r, hsv, hsv_r, icefire, icefire_r, inferno, inferno_r, jet, jet_r, magma

### 绘制大点和不同美学效果

我们将使用 `alpha` 来管理数据点的透明度，并使用 `marker` 来自定义数据点的标记。

```python
import seaborn
import matplotlib.pyplot as plt

seaborn.set(style='whitegrid')
tips = seaborn.load_dataset("tips")
seaborn.stripplot(x="day", y="total_bill", hue="smoker", data=tips, palette="Set1", size=20, marker="s", alpha=0.2)
plt.show()
```

输出：

![](img/image_rsrc9K5.jpg)

### 在 Python 中使用 Seaborn 的 Swarmplot

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### Swarm Plot

Seaborn 的 `swarmplot` 可能类似于 `stripplot`，只是点被调整过，因此它们不会相互重叠，这有助于更好地表示值的分布。蜂群图可以单独绘制，但它也是箱线图的一个很好的补充，最好是因为关联的名称将用于注释轴。这种类型的图有时被称为“蜂群”。

语法：`seaborn.swarmplot(x=None, y=None, hue=None, data=None, order=None, hue_order=None, dodge=False, orient=None, color=None, palette=None, size=5, edgecolor='gray', linewidth=0, ax=None, **kwargs)`

参数：

- `x`, `y`, `hue`：用于绘制长格式数据的输入。
- `data`：用于绘制的数据集。
- `color`：所有元素的颜色。
- `size`：标记的半径，以点为单位。

#### 示例 1：使用 `swarmplot()` 对 "fmri" 数据集进行基本可视化

```python
import seaborn
seaborn.set(style='whitegrid')
fmri = seaborn.load_dataset("fmri")
seaborn.swarmplot(x="timepoint", y="signal", data=fmri)
```

输出：

![](img/image_rsrc9K6.jpg)

#### 示例 2：根据类别对数据点进行分组，这里是区域和事件。

```python
import seaborn
seaborn.set(style='whitegrid')
fmri = seaborn.load_dataset("fmri")
seaborn.swarmplot(x="timepoint", y="signal", hue="region", data=fmri)
```

输出：

![](img/image_rsrc9K7.jpg)

#### 示例 3：使用 `swarmplot()` 对 "tips" 数据集进行基本可视化

```python
import seaborn
seaborn.set(style='whitegrid')
tip = seaborn.load_dataset('tips')
seaborn.swarmplot(x='day', y='tip', data=tip)
```

输出：

![](img/image_rsrc9K8.jpg)

### 在 Seaborn Swarmplot 中使用不同属性对变量进行分组

#### 1. 仅使用一个轴绘制单个水平蜂群图

如果我们只使用一个数据变量而不是两个数据变量，那么这意味着轴将每个数据变量表示为一个轴。

`x` 表示 x 轴，`y` 表示 y 轴。

语法：

`seaborn.swarmplot(x)`

```python
import seaborn
seaborn.set(style="whitegrid")
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x=tips["total_bill"])
```

输出：

![](img/image_rsrc9K9.jpg)

#### 2. 绘制水平蜂群

在上面的例子中，我们看到了如何绘制单个水平蜂群图，这里可以通过交换数据变量与另一个轴来执行多个水平蜂群图。

```python
import seaborn
seaborn.set(style="whitegrid")
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="total_bill", y="day", data=tips)
```

输出：

![](img/image_rsrc9KA.jpg)

#### 3. 使用 hue 参数

当点在二维中绘制时，可以通过根据第三个变量为点着色来向图中添加另一个维度。

语法：

`sns.swarmplot(x, y, hue, data)`

```python
import seaborn
seaborn.set(style="whitegrid")
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="day", y="total_bill", hue="time", data=tips)
```

输出：

![](img/image_rsrc9KB.jpg)

#### 4. 使用 linewidth 在数据点周围绘制轮廓

构成绘图元素的灰色线条的宽度。每当我们增加 `linewidth` 时，点也会自动增加。

语法：

`seaborn.swarmplot(x, y, data, linewidth)`

```python
import seaborn
seaborn.set(style="whitegrid")
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="day", y="total_bill", data=tips, linewidth=2)
```

输出：

![](img/image_rsrc9KC.jpg)

我们可以使用 `edgecolor` 更改颜色：

```python
seaborn.swarmplot(y="total_bill", x="day", data=tips, linewidth=2, edgecolor='green')
```

输出：

![](img/image_rsrc9KD.jpg)

#### 5. 在主要分类轴的不同位置绘制色调变量的每个层级

当使用色调嵌套时，将 `dodge` 设置为 `True` 会将不同色调层级的点沿分类轴分开。而 `palette` 用于色调变量的不同层级。

语法：

`seaborn.stripplot(x, y, data, hue, palette, dodge)`

```python
import seaborn
seaborn.set(style="whitegrid")
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="day", y="total_bill", hue="smoker", data=tips, palette="Set2", dodge=True)
```

输出：

![](img/image_rsrc9KE.jpg)

`palette` 的可能值有：

Accent, Accent_r, Blues, Blues_r, BrBG, BrBG_r, BuGn, BuGn_r, BuPu, BuPu_r, CMRmap, CMRmap_r, Dark2, Dark2_r



GnBu, GnBu_r, Greens, Greens_r, Greys, Greys_r, OrRd, OrRd_r, Oranges, Oranges_r, PRGn, PRGn_r, Paired, Paired_r,
Pastel1, Pastel1_r, Pastel2, Pastel2_r, PiYG, PiYG_r, PuBu, PuBuGn, PuBuGn_r, PuBu_r, PuOr, PuOr_r, PuRd, PuRd_r,
Purples, Purples_r, RdBu, RdBu_r, RdGy, RdGy_r, RdPu, RdPu_r, RdYlBu, RdYlBu_r, RdYlGn, RdYlGn_r, Reds, Reds_r, Set1,
Set1_r, Set2, Set2_r, Set3, Set3_r, Spectral, Spectral_r, Wistia, Wistia_r, YlGn, YlGnBu, YlGnBu_r, YlGn_r, YlOrBr,
YlOrBr_r, YlOrRd, YlOrRd_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, bone, bone_r, brg, brg_r, bwr, bwr_r,
cividis, cividis_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, flag, flag_r, gist_earth,
gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern,

#### 6. 绘制大尺寸点与不同美学效果：使用 marker 和 alpha 参数

我们将使用 `alpha` 来管理数据点的透明度，并使用 `marker` 来自定义数据点的标记。

*   Python3

```python
# Python program to illustrate
# swarmplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn

# use to set style of background of plot
seaborn.set(style="whitegrid")

# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="day", y="total_bill", hue="smoker",
                  data=tips, palette="Set2", size=20, marker="D",
                  edgecolor="gray", alpha=.25)
```

输出：

![](img/image_rsrc9KF.jpg)

#### 7. 通过传递显式顺序控制群集图的顺序

*   Python3

```python
# Python program to illustrate
# swarmplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn

# use to set style of background of plot
seaborn.set(style="whitegrid")

# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x="time", y="tip", data=tips,
                  order=["Dinner", "Lunch"])
```

输出：

![](img/image_rsrc9KG.jpg)

#### 8. 添加 size 属性

使用 `size` 我们可以生成点，并且可以生成不同大小的点。

语法：

`seaborn.swarmplot( x, y, data, size)`

*   Python3

```python
# Python program to illustrate
# swarmplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn

# use to set style of background of plot
seaborn.set(style="whitegrid")

# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x='day', y='total_bill', data=tips,
                  hue='smoker', size=10)
```

输出：

![](img/image_rsrc9KH.jpg)

#### 9. 添加 palette 属性

使用 `palette` 我们可以生成不同颜色的点。在下面的例子中，我们可以看到 `palette` 可以负责生成具有不同颜色映射值的群集图。

语法：

`seaborn.swarmplot( x, y, data, palette=”color_name”)`

*   Python3

```python
# Python program to illustrate
# swarmplot using inbuilt data-set
# given in seaborn
# importing the required module
import seaborn

# use to set style of background of plot
seaborn.set(style="whitegrid")

# loading data-set
tips = seaborn.load_dataset("tips")
seaborn.swarmplot(x='day', y='total_bill', data=tips,
                  hue='time', palette='pastel')
```

输出：

![](img/image_rsrc9KJ.jpg)

### Python – `seaborn.factorplot()` 方法

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### `seaborn.factorplot()` 方法

`seaborn.factorplot()` 方法用于将分类图绘制到 `FacetGrid` 上。

语法：`seaborn.factorplot(x=None, y=None, hue=None, data=None, row=None, col=None, col_wrap=None, estimator=, ci=95, n_boot=1000, units=None, seed=None, order=None, hue_order=None, row_order=None, col_order=None, kind=’strip’, height=5, aspect=1, orient=None, color=None, palette=None, legend=True, legend_out=True, sharex=True, sharey=True, margin_titles=False, facet_kws=None, **kwargs)`

参数：此方法接受以下参数，描述如下：

*   `x`, `y`：此参数接受 `data` 中的变量名，用于绘制长格式数据的输入。
*   `hue`：（可选）此参数接受用于颜色编码的列名。
*   `data`：此参数接受 `DataFrame`，用于绘制的长格式（整洁）数据集。每列应对应一个变量，每行应对应一个观测值。
*   `row`, `col`：（可选）此参数接受 `data` 中的变量名，这些分类变量将决定网格的分面。
*   `col_wrap`：（可选）此参数接受整数值，在此宽度“包裹”列变量，以便列分面跨越多行。与行分面不兼容。
*   `estimator`：（可选）此参数接受一个可调用对象，该对象将向量映射为标量，用于在每个分类箱内进行估计的统计函数。
*   `ci`：（可选）此参数接受浮点数或“sd”或 None 值，围绕估计值绘制的置信区间的大小。如果为“sd”，则跳过自举法并绘制观测值的标准差。如果为 None，则不执行自举法，也不会绘制误差线。
*   `n_boot`：（可选）此参数接受整数值，计算置信区间时使用的自举迭代次数。
*   `units`：（可选）此参数接受 `data` 中的变量名或向量数据，采样单元的标识符，将用于执行多层自举并考虑重复测量设计。
*   `seed`：（可选）此参数接受整数值、`numpy.random.Generator` 或 `numpy.random.RandomState`，用于可重复自举的种子或随机数生成器。
*   `order`, `hue_order`：（可选）此参数接受字符串列表，绘制分类级别的顺序，否则级别将从数据对象中推断。
*   `row_order`, `col_order`：（可选）此参数接受字符串列表，组织网格行和/或列的顺序，否则顺序将从数据对象中推断。
*   `kind`：（可选）此参数接受字符串值，要绘制的图的种类（对应于分类绘图函数的名称）。选项有：“point”、“bar”、“strip”、“swarm”、“box”、“violin”或“boxen”。
*   `height`：（可选）此参数接受浮点值，每个分面的高度（以英寸为单位）。
*   `aspect`：（可选）此参数接受浮点值，每个分面的纵横比，因此 `aspect * height` 给出每个分面的宽度（以英寸为单位）。
*   `orient`：（可选）此参数接受值，应为“v”或“h”，图的方向（垂直或水平）。这通常从输入变量的数据类型推断，但可用于指定“分类”变量是数值型或绘制宽格式数据时。
*   `color`：（可选）此参数接受 `matplotlib` 颜色，所有元素的颜色，或渐变调色板的种子。
*   `palette`：（可选）此参数接受调色板名称、列表或字典，用于 `hue` 变量不同级别的颜色。应是可以被 `color_palette()` 解释的内容，或者是将 `hue` 级别映射到 `matplotlib` 颜色的字典。
*   `legend`：（可选）此参数接受布尔值，如果为 True 且存在 `hue` 变量，则在图上绘制图例。
*   `legend_out`：（可选）此参数接受布尔值，如果为 True，图形尺寸将扩展，图例将绘制在图外的中心右侧。
*   `share{x, y}`：（可选）此参数接受布尔值、‘col’ 或 ‘row’，如果为 True，分面将跨列共享 y 轴和/或跨行共享 x 轴。
*   `margin_titles`：（可选）此参数接受布尔值，如果为 True，行变量的标题将绘制在最后一列的右侧。此选项是实验性的，可能不适用于所有情况。
*   `facet_kws`：（可选）此参数接受字典对象，传递给 `FacetGrid` 的其他关键字参数的字典。




### kwargs

`kwargs`：此参数接受键值对，其他关键字参数将传递给底层绘图函数。

#### 返回值

此方法返回带有绘图的 `FacetGrid` 对象，以便进一步调整。

### 注意

如需下载 Tips 数据集，请点击此处。以下示例说明了 `seaborn` 库的 `factorplot()` 方法。

##### 示例 1

**Python3**

```python
# importing the required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Tips.csv')

# point plot(by default)
sns.factorplot(x='size', y='tip', data=df)

# Show the plot
plt.show()
```

**输出：**

![点图](img/image_rsrc9KK.jpg)

##### 示例 2

**Python3**

```python
# importing the required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Tips.csv')

# point plot using hue attribute
# for colouring out points
# according to the sex
sns.factorplot(x='size', y='tip', hue='sex', data=df)

# Show the plot
plt.show()
```

**输出：**

![着色点图](img/image_rsrc9KM.jpg)

### 使用 seaborn 中的因子图绘制不同类型的图表

#### 前提条件

Seaborn 简介

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### 因子图

`因子图` 用于绘制不同类型的分类图。默认显示的是点图，但我们可以通过使用 `kind` 参数来绘制其他 seaborn 分类图，例如箱线图、小提琴图、条形图或散点图。

**注意：** 如需查看 Pokemon 数据集文件，请点击此处。

#### 数据集片段

![宝可梦数据集图片](img/image_rsrc9KN.jpg)

#### 代码 1：使用 seaborn 的 factorplot() 方法绘制点图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Stage v / s Attack point plot
sns.factorplot(x='Stage', y='Attack', data=df)
sns.factorplot(x='Stage', y='Defense', data=df)

# Show the plots
plt.show()
```

**输出：**

![点图](img/image_rsrc9KP.jpg)

#### 代码 2：使用 seaborn 的 factorplot() 方法绘制小提琴图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Type 1 v / s Attack violin plot
sns.factorplot(x='Type 1', y='Attack', kind='violin', data=df)

# show the plots
plt.show()
```

**输出：**

![小提琴图](img/image_rsrc9KR.jpg)

#### 代码 3：使用 seaborn 的 factorplot() 方法绘制条形图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Type 1 v / s Defense bar plot
# with Stage column is used for
# colour encoding i.e
# on the basis of Stages different
# colours is decided, here in this
# dataset, 3 Stage is mention so
# 3 different colours is used.
sns.factorplot(x='Type 1', y='Defense', kind='bar', hue='Stage', data=df)

# show the plots
plt.show()
```

**输出：**

![条形图](img/image_rsrc9KS.jpg)

#### 代码 4：使用 seaborn 的 factorplot() 方法绘制箱线图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Stage v / s Defense box plot
sns.factorplot(x='Stage', y='Defense', kind='box', data=df)

# show the plots
plt.show()
```

**输出：**

![箱线图](img/image_rsrc9KT.jpg)

#### 代码 5：使用 seaborn 的 factorplot() 方法绘制散点图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Stage v / s Defense strip plot
sns.factorplot(x='Stage', y='Defense', kind='strip', data=df)

# show the plots
plt.show()
```

**输出：**

![散点图](img/image_rsrc9KU.jpg)

#### 代码 6：使用 seaborn 的 factorplot() 方法绘制计数图

```python
# importing required library
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# read a csv file
df = pd.read_csv('Pokemon.csv')

# Stage v / s count - count plot
sns.factorplot(x='Stage', kind='count', data=df)

# show the plots
plt.show()
```

**输出：**

![计数图](img/image_rsrc9KV.jpg)

### Python Seaborn – Catplot

Seaborn 是一个基于 `matplotlib` 的 Python 数据可视化库。它提供了一个高级接口，用于绘制有吸引力且信息丰富的统计图形。Seaborn 有助于解决 `Matplotlib` 面临的两个主要问题：

*   默认的 `Matplotlib` 参数
*   处理数据框

由于 Seaborn 补充并扩展了 `Matplotlib`，学习曲线相当平缓。如果你了解 `Matplotlib`，那么你已经掌握了 Seaborn 的一半。Seaborn 库相比其他绘图库具有许多优势：

*   它非常易于使用，需要的代码语法更少
*   与 `pandas` 数据结构配合得非常好，这正是数据科学家所需要的。
*   它建立在另一个庞大而深入的数据可视化库 `Matplotlib` 之上。

#### 语法

`seaborn.catplot(*, x=None, y=None, hue=None, data=None, row=None, col=None, kind='strip', color=None, palette=None, **kwargs)`

#### 参数

*   `x`, `y`, `hue`：`data` 中变量的名称
    用于绘制长格式数据的输入。有关解释，请参见示例。
*   `data`：`DataFrame`
    用于绘图的长格式（整洁）数据集。每列应对应一个变量，每行应对应一个观测值。
*   `row`, `col`：`data` 中变量的名称，可选
    决定网格分面的分类变量。
*   `kind`：`str`，可选
    要绘制的图的类型，对应于分类轴级绘图函数的名称。选项有：“strip”、“swarm”、“box”、“violin”、“boxen”、“point”、“bar”或“count”。
*   `color`：`matplotlib` 颜色，可选
    所有元素的颜色，或渐变调色板的种子。
*   `palette`：调色板名称、列表或字典
    用于 `hue` 变量不同级别的颜色。应该是可以被 `color_palette()` 解释的内容，或者是将 `hue` 级别映射到 `matplotlib` 颜色的字典。
*   `kwargs`：键值对
    其他关键字参数将传递给底层绘图函数。

#### 示例

如果你正在处理涉及任何分类变量的数据，例如调查响应，那么可视化和比较数据不同特征的最佳工具就是分类图。在 seaborn 中绘制分类图非常容易。在此示例中，`x`、`y` 和 `hue` 接受数据中特征的名称。`hue` 参数根据目标变量用不同颜色编码点。

**Python3**

```python
import seaborn as sns

exercise = sns.load_dataset("exercise")
g = sns.catplot(x="time", y="pulse", hue="kind", data=exercise)
```

**输出：**

![](img/image_rsrc9KW.jpg)

对于计数图，我们将 `kind` 参数设置为 `count`，并使用 `data` 参数输入数据。让我们从探索 `time` 特征开始。我们从 `catplot()` 函数开始，并使用 `x` 参数指定我们要显示类别的轴。

**Python3**

```python
import seaborn as sns

sns.set_theme(style="ticks")
exercise = sns.load_dataset("exercise")
g = sns.catplot(x="time", kind="count", data=exercise)
```

**输出：**

![](img/image_rsrc9KX.jpg)

绘制分类数据的另一个流行选择是条形图。在计数图示例中，我们的图只需要一个变量。在条形图中，我们通常使用一个分类变量和一个定量变量。让我们看看 `time` 如何相互比较。

**Python3**

```python
import seaborn as sns

exercise = sns.load_dataset("exercise")
g = sns.catplot(x="time", y="pulse", kind="bar", data=exercise)
```

**输出：**

![](img/image_rsrc9KY.jpg)




要创建水平条形图，我们需要交换 x 和 y 轴的特征。当类别很多或类别名称很长时，改变图表方向是个好主意。

```python
import seaborn as sns
exercise = sns.load_dataset("exercise")
g = sns.catplot(x="pulse", y="time", kind="bar", data=exercise)
```

输出：

![](img/image_rsrc9KZ.jpg)

使用不同的图表类型来可视化相同的数据：

```python
import seaborn as sns
exercise = sns.load_dataset("exercise")
g = sns.catplot(x="time", y="pulse", hue="kind", data=exercise, kind="violin")
```

输出：

![](img/image_rsrc9M0.jpg)

```python
import seaborn as sns
exercise = sns.load_dataset("exercise")
g = sns.catplot(x="time", y="pulse", hue="kind", col="diet", data=exercise)
```

输出：

![](img/image_rsrc9M1.jpg)

创建多个列分面，并将它们包装到网格的行中。`aspect`参数可以在保持高度不变的情况下改变宽度。

```python
titanic = sns.load_dataset("titanic")
g = sns.catplot(x="alive", col="deck", col_wrap=4, data=titanic[titanic.deck.notnull()], kind="count", height=2.5, aspect=.8)
```

输出：

![](img/image_rsrc9M2.jpg)

水平绘图，并将其他关键字参数传递给绘图函数：

```python
g = sns.catplot(x="age", y="embark_town", hue="sex", row="class", data=titanic[titanic.embark_town.notnull()], orient="h", height=2, aspect=3, palette="Set3", kind="violin", dodge=True, cut=0, bw=.2)
```

输出：

![](img/image_rsrc9M3.jpg)

箱线图是一种可能有点难以理解但能非常优美地描绘数据分布的可视化图表。最好从箱线图的例子开始解释。我将使用 Seaborn 中一个常见的内置数据集：

```python
tips = sns.load_dataset('tips')
sns.catplot(x='day', y='total_bill', data=tips, kind='box');
```

输出：

![](img/image_rsrc9M4.jpg)

使用箱线图进行异常值检测：

![](img/image_rsrc9M5.jpg)

蓝色箱子的边缘是所有账单分布的第 25 和第 75 百分位数。这意味着周四 75%的账单低于 20 美元，而另外 75%（从底部到顶部）高于近 13 美元。箱子中的水平线显示了分布的中位数。

*   通过从第 75 百分位数减去第 25 百分位数来找到四分位距（IQR）：75% — 25%

*   下异常值限值通过从第 25 百分位数减去 1.5 倍的 IQR 来计算：25% — 1.5*IQR

*   上异常值限值通过将 1.5 倍的 IQR 加到第 75 百分位数来计算：75% + 1.5*IQR

## 第四部分：分布图

### Seaborn | 分布图

Seaborn 是一个基于 Matplotlib 的 Python 数据可视化库。它提供了一个高级接口，用于绘制吸引人且信息丰富的统计图形。本文讨论 Seaborn 中的分布图，用于检查单变量和双变量分布。在本文中，我们将讨论 4 种分布图，即：

1.  `joinplot`

2.  `distplot`

3.  `pairplot`

4.  `rugplot`

除了提供不同类型的可视化图表外，Seaborn 还包含一些内置数据集。我们将在本文中使用`tips`数据集。“tips”数据集包含关于可能在餐厅用餐并是否留下小费、他们的年龄、性别等信息。让我们看看它。代码：

```python
# 导入必要的库
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline
# 忽略警告
from warnings import filterwarnings
#### 加载数据集
df = sns.load_dataset('tips')
# 数据集的前五条记录
df.head()
```

![](img/image_rsrc9M6.jpg)

现在，让我们继续看图表。

### Distplot

它基本上用于单变量观测集，并通过直方图进行可视化，即只有一个观测值，因此我们选择数据集中的一个特定列。语法：

`distplot(a[, bins, hist, kde, rug, fit, ...])`

示例：

```python
# 设置绘图的背景样式
sns.set_style('whitegrid')
sns.distplot(df['total_bill'], kde=False, color='red', bins=30)
```

输出：

![](img/image_rsrc9M7.jpg)

解释：

*   KDE 代表核密度估计，这是 Seaborn 中的另一种图表。

*   `bins`用于设置图表中所需的箱数，这实际上取决于你的数据集。

*   `color`用于指定图表的颜色

现在看这个，我们可以说大部分给出的总账单在 10 到 20 之间。

### Joinplot

它用于绘制两个变量的双变量和单变量图形。它基本上结合了两个不同的图表。语法：

`jointplot(x, y[, data, kind, stat_func, ...])`

示例：

```python
sns.jointplot(x='total_bill', y='tip', data=df)
```

输出：

![](img/image_rsrc9M8.jpg)

```python
sns.jointplot(x='total_bill', y='tip', data=df, kind='kde')
# KDE 显示点最匹配的密度
```

![](img/image_rsrc9M9.jpg)

解释：

*   `kind`是一个变量，帮助我们处理如何可视化数据的问题。它有助于查看 joinplot 内部的情况。默认是散点图，可以是六边形、回归（reg）或 kde。

*   `x`和`y`是两个字符串，是列名，通过指定`data`参数使用该列包含的数据。

*   这里我们可以看到 y 轴上的小费和 x 轴上的总账单，以及两者之间的线性关系，表明总账单随着小费的增加而增加。

    *   `hue`设置数据集中条目之间的分类分离。

    *   `palette`用于设计图表。

### 使用 Seaborn histplot 制作带密度图的直方图

直方图是表示一组连续数据分布的可视化工具。在直方图中，数据被分成一组区间或箱（通常在 x 轴上），落入每个箱中的数据点数量对应于该箱上方条形的高度。这些箱的宽度可能相等也可能不相等，但它们是相邻的（没有间隙）。

密度图（也称为核密度图）是评估数据分布的另一种可视化工具。它可以被视为平滑的直方图。密度图的峰值有助于显示值在区间上的集中位置。有多种平滑技术。核密度估计（KDE）是用于平滑直方图的技术之一。

Seaborn 是 Python 中基于 matplotlib 的数据可视化库。在本文中，我们将使用`seaborn.histplot()`绘制带密度图的直方图。

语法：`seaborn.histplot(data, x, y, hue, stat, bins, binwidth, discrete, kde, log_scale)`

参数：

*   `data`：以 Dataframe 或 Numpy 数组形式输入的数据

*   `x`, `y`（可选）：要分别定位在 x 轴和 y 轴上的数据键

*   `hue`（可选）：语义数据键，映射以确定绘图元素的颜色

*   `stat`（可选）：计数、频率、密度或概率

返回：此方法返回绘制了图表的 matplotlib 轴。

示例 1：我们将使用`random.randn()`方法生成数据。

```python
# 导入必要的库
import seaborn as sns
import numpy as np
import pandas as pd
# 生成随机数数据集
np.random.seed(1)
num_var = np.random.randn(1000)
num_var = pd.Series(num_var, name="Numerical Variable")
# 绘制直方图
sns.histplot(data=num_var, kde=True)
```

输出：

![](img/image_rsrc9MA.jpg)

默认情况下，`seaborn.histplot`的`kde`参数设置为 false。因此，通过将`kde`设置为 true，计算核密度估计以平滑分布，并绘制密度图线。

示例 2：让我们在这个例子中使用 Seaborn 库中的样本数据集 Penguins。这个数据集显示了不同岛屿上不同企鹅物种的特征（体重、鳍状肢长度、喙长度、性别）。

```python
```



### 数据可视化：使用 Seaborn 和 Pandas 进行 Pairplot

数据可视化是以图形格式呈现数据。这对于数据分析极其重要，主要得益于以数据为中心的 Python 包的出色生态系统。它有助于理解数据，无论数据多么复杂，通过总结和呈现大量数据为简单易懂的格式来阐明数据的重要性，并有助于清晰有效地传达信息。

![](img/image_rsrc9ME.jpg)

`Pandas` 和 `Seaborn` 是这些包之一，使数据导入和分析变得更加容易。在本文中，我们将使用 `Pandas` 和 `Pairplot Seaborn` 来分析数据。

#### Pandas

`Pandas` 提供了清理和处理数据的工具。它是用于数据分析的最流行的 Python 库。在 `pandas` 中，数据表称为数据框。

那么，让我们从创建一个 `Pandas` 数据框开始：

##### 示例 1

```python
# Python code demonstrate creating
import pandas as pd

# initialise data of lists.
data = {'Name': ['Mohe', 'Karnal', 'Yrik', 'jack'],
        'Age': [30, 21, 29, 28]}

# Create DataFrame
df = pd.DataFrame(data)

# Print the output.
display(df)
```

输出：

![](img/image_rsrc9MF.jpg)

##### 示例 2：从系统加载 CSV 数据并通过 pandas 显示。

```python
# import module
import pandas

# load the csv
data = pandas.read_csv("nba.csv")

# show first 5 column
data.head()
```

输出：

![](img/image_rsrc9MG.jpg)

#### `seaborn.pairplot()`

要绘制数据集中多个成对双变量分布，可以使用 `pairplot()` 函数。这显示了 DataFrame 中 (n, 2) 变量组合的关系，作为绘图矩阵，对角线绘图是单变量绘图。

语法：`seaborn.pairplot(data, **kwargs)`

参数：

- `data`：整洁（长格式）的数据框，其中每列是一个变量，每行是一个观测值。
- `hue`：`data` 中用于将绘图方面映射到不同颜色的变量。
- `palette`：字典或 seaborn 调色板
- `{x, y}_vars`：变量名列表，可选
- `dropna`：布尔值，可选

##### 示例 1

```python
# importing packages
import seaborn
import matplotlib.pyplot as plt

# loading dataset using seaborn
df = seaborn.load_dataset('tips')

# pairplot with hue sex
seaborn.pairplot(df, hue='size')
plt.show()
```

输出：

![](img/image_rsrc9G8.jpg)

### 使用 Pairplot Seaborn 和 pandas 进行数据可视化

我们了解了如何创建 pandas 数据框和 Pairplot。我们将使用 pandas 通过 pairplot 可视化数据。

##### 示例 1

在此示例中，我们将简单地绘制一个带有 pandas 数据框的 pairplot。这里我们只是加载 `nba.csv` 数据并创建一个数据框，尽管作为参数传递给 pairplot。

```python
# importing packages
import seaborn
import pandas

# load the csv
data = pandas.read_csv("nba.csv")

# pairplot
seaborn.pairplot(data)
```

输出：

![](img/image_rsrc9MH.jpg)

##### 示例 2

在此示例中，我们将使用 `hue` 属性来可视化特定列。

```python
# importing packages
import seaborn
import pandas

# load the csv
data = pandas.read_csv("nba.csv")
seaborn.pairplot(data.head(), hue='Age')
```

输出：

![](img/image_rsrc9MJ.jpg)

##### 示例 3

在此示例中，我们将传递关键字参数字典用于双变量绘图函数（`plot_kws` 和 `diag_kws`）。

```python
# importing packages
import seaborn
import pandas

# load the csv
data = pandas.read_csv("nba.csv")
seaborn.pairplot(data, hue='Age', diag_kind='kde',
                 plot_kws={'edgecolor': 'k'}, size=4)
```

输出：

![](img/image_rsrc9MK.jpg)

### Seaborn Kdeplot – 综合指南

核密度估计（KDE）图和 `Kdeplot` 允许我们从数据集中估计连续或非参数的概率密度函数曲线，这意味着我们可以为多个样本创建单个图形，这有助于更高效的数据可视化。

为了使用 `Seaborn` 模块，我们需要使用以下命令安装该模块：

```
pip install seaborn
```

语法：`seaborn.kdeplot(x=None, *, y=None, vertical=False, palette=None, **kwargs)`

参数：

- `x`, `y`：向量或数据中的键
- `vertical`：布尔值（`True` 或 `False`）
- `data`：`pandas.DataFrame`、`numpy.ndarray`、映射或序列

我们通过一些具体示例学习一些参数的用法：

首先导入相应的库

```python
import pandas as pd
import seaborn as sb
import numpy as np
from matplotlib import pyplot as plt
%matplotlib inline
```

#### 绘制简单的一维 kde 图像：

让我们看看变量 x 轴和 y 轴的 Kde，因此让我们将 x 变量传递给 `kdeplot()` 方法。

```python
# data x and y axis for seaborn
x = np.random.randn(200)
y = np.random.randn(200)

# Kde for x var
sns.kdeplot(x)
```

输出：

![](img/image_rsrc9MM.jpg)

然后检查 y 轴。

```python
sns.kdeplot(y)
```

输出：

![](img/image_rsrc9MN.jpg)

#### 使用 Shade 填充曲线覆盖的区域：

我们可以使用 `shade` 高亮显示曲线覆盖的区域。如果为 `True`，则在 kde 曲线下方区域执行阴影处理，`color` 控制曲线和阴影的颜色。

```python
sns.kdeplot(x, shade=True)
```

输出：

![](img/image_rsrc9MP.jpg)

你可以使用 `color` 属性更改 Shade 颜色：

```python
sns.kdeplot(x, shade=True, color="Green")
```

输出：

![](img/image_rsrc9MR.jpg)

#### 使用 Vertical 绘制指示是在 X 轴还是在 Y 轴上绘制

```python
sns.kdeplot(x, vertical=True)
```

输出：

![](img/image_rsrc9MS.jpg)

#### 两个变量的双变量 Kdeplot：

简单地将两个变量传递给 `seaborn.kdeplot()` 方法。

```python
sns.kdeplot(x, y)
```

输出：

![](img/image_rsrc9MT.jpg)

#### 使用 `shade` 属性为曲线覆盖的区域着色：

```python
sns.kdeplot(x, y, shade=True)
```

输出：

![](img/image_rsrc9MU.jpg)

现在你可以使用 `cmap` 属性更改颜色：

```python
sns.kdeplot(x, y, cmap="winter_r")
```

输出：

![](img/image_rsrc9MV.jpg)

#### Cbar 的使用：如果为 `True`，则添加颜色条以注释双变量图中的颜色映射。注意：目前不支持带有 `hue` 变量的绘图。

```python
sns.kdeplot(x, y, shade=True, cbar=True)
```

输出：

![](img/image_rsrc9MW.jpg)

#### 让我们看看使用 Iris 数据集的示例，它绘制了宽格式数据集每列的分布：

Iris 数据集由 3 种不同类型的鸢尾花（Setosa、Versicolour 和 Virginica）的花瓣和花萼长度组成，存储在 150×4 `numpy.ndarray` 中。

#### 加载 iris 数据集用于 Kdeplot：

```python
iris = sns.load_dataset('iris')
iris
```

输出：

![](img/image_rsrc9MX.jpg)

#### iris 两个变量的双变量 Kdeplot：



一旦我们确定了物种，如果我们想简单地计算`petal_length`和`petal_width`，只需将两个变量（`Setosa`和`virginica`）传入`seaborn.kdeplot()`方法即可。

*   Python3

```python
setosa = iris.loc[iris.species == "setosa"]
virginica = iris.loc[iris.species == "virginica"]
sns.kdeplot(setosa.petal_length, setosa.petal_width)
```

输出：

![](img/image_rsrc9MY.jpg)

再看一个例子，如果我们想计算另一个变量属性`sepal_width`和`sepal_length`。

*   Python3

```python
sns.kdeplot(setosa.sepal_width, setosa.sepal_length)
```

输出：

![](img/image_rsrc9MZ.jpg)

如果我们传入两个带有不同变量的独立`Kdeplot`：

*   Python3

```python
sns.kdeplot(setosa.petal_length, setosa.petal_width)
sns.kdeplot(virginica.petal_length, virginica.petal_width)
```

输出：

![](img/image_rsrc9N0.jpg)

## 第五部分：回归图

### Seaborn | 回归图

Seaborn 中的回归图主要用于添加视觉引导，以在探索性数据分析期间强调数据集中的模式。顾名思义，回归图在两个参数之间创建一条回归线，并帮助可视化它们的线性关系。本文介绍了 seaborn 中的这类图表，并展示了可以调整此类图表的大小、纵横比、比例等的方法。

Seaborn 不仅是一个可视化库，还是内置数据集的提供者。在这里，我们将使用 seaborn 中名为‘tips’的数据集之一。`tips`数据集包含可能在餐厅用餐的人的信息，以及他们是否留下了小费。它还提供了关于人们性别、是否吸烟、日期、时间等信息。

在开始回归图之前，让我们先看看数据集。

#### 加载数据集

*   Python3

```python
# 导入库
import seaborn as sns
#### 加载数据集
dataset = sns.load_dataset('tips')
# 数据集的前五条记录
dataset.head()
```

输出

![](img/image_rsrc9N1.jpg)

现在让我们开始介绍 seaborn 中的回归图。

Seaborn 中的回归图可以借助`lmplot()`函数轻松实现。`lmplot()`可以理解为一个基本上创建线性模型图的函数。`lmplot()`制作一个非常简单的线性回归图。它创建一个散点图，并在其上添加一条线性拟合线。

#### 简单线性图

*   Python3

```python
sns.set_style('whitegrid')
sns.lmplot(x='total_bill', y='tip', data=dataset)
```

输出

![](img/image_rsrc9N2.jpg)

#### 解释

指定`x`和`y`参数以提供 x 轴和 y 轴的值。`sns.set_style()`用于在背景中设置网格，而不是默认的白色背景。`data`参数用于指定绘制图表的信息来源。

#### 带有附加参数的线性图

*   Python3

```python
sns.set_style('whitegrid')
sns.lmplot(x='total_bill', y='tip', data=dataset, hue='sex', markers=['o', 'v'])
```

输出

![](img/image_rsrc9N3.jpg)

#### 解释

为了使用这些图表获得更好的分析能力，我们可以指定`hue`以在图表中进行分类分离，并使用来自 matplotlib 标记符号的标记。由于我们有两个独立的类别，因此在指定标记时需要传入一个符号列表。

#### 设置图表的大小和颜色

*   Python3

```python
sns.set_style('whitegrid')
sns.lmplot(x='total_bill', y='tip', data=dataset, hue='sex', markers=['o', 'v'], scatter_kws={'s': 100}, palette='plasma')
```

输出

![](img/image_rsrc9N4.jpg)

#### 解释

在这个例子中，seaborn 做的是间接调用 matplotlib 参数来影响散点图。我们指定了一个名为`scatter_kws`的参数。我们必须注意，`scatter_kws`参数只改变散点图的大小，而不改变回归线。回归线保持不变。我们还使用`palette`参数来改变图表的颜色。其余部分与第一个例子中解释的相同。

#### 显示多个图表

*   Python3

```python
sns.lmplot(x='total_bill', y='tip', data=dataset, col='sex', row='time', hue='smoker')
```

输出

![](img/image_rsrc9N5.jpg)

#### 解释

在上面的代码中，我们通过指定行和列来绘制多个图表。每一行包含数据集中指定的不同时间的小费与总账单的图表。每一列包含不同性别的小费与总账单的图表。通过指定`hue`参数，根据是否吸烟进行了进一步的分离。

#### 图表的大小和纵横比

*   Python3

```python
sns.lmplot(x='total_bill', y='tip', data=dataset, col='sex', row='time', hue='smoker', aspect=0.6, size=4, palette='coolwarm')
```

输出

![](img/image_rsrc9N6.jpg)

#### 解释

假设我们在输出中有大量的图表，我们需要设置它的大小和纵横比以便更好地可视化。

`aspect`: 标量，可选，指定每个方面的纵横比，因此“aspect * height”给出每个方面的宽度（以英寸为单位）。

### Python – `seaborn.lmplot()` 方法

Seaborn 是一个用于 Python 中统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图表更具吸引力。它建立在 matplotlib 库之上，并与 pandas 的数据结构紧密集成。

#### `seaborn.lmplot()` 方法

`seaborn.lmplot()` 方法用于将散点图绘制到 `FacetGrid` 上。

语法：`seaborn.lmplot(x, y, data, hue=None, col=None, row=None, palette=None, col_wrap=None, height=5, aspect=1, markers='o', sharex=True, sharey=True, hue_order=None, col_order=None, row_order=None, legend=True, legend_out=True, x_estimator=None, x_bins=None, x_ci='ci', scatter=True, fit_reg=True, ci=95, n_boot=1000, units=None, seed=None, order=1, logistic=False, lowest=False, robust=False, logx=False, x_partial=None, y_partial=None, truncate=True, x_jitter=None, y_jitter=None, scatter_kws=None, line_kws=None, size=None)`

参数：此方法接受以下参数，描述如下：

*   `x`, `y`: (可选) 这些参数是数据中的列名。
*   `data`: 此参数是 DataFrame。
*   `hue`, `col`, `row`: 这些参数定义数据的子集，这些子集将绘制在网格中的单独方面上。请参阅 `*_order` 参数以控制此变量级别的顺序。
*   `palette`: (可选) 此参数是调色板名称、列表或字典，用于 `hue` 变量不同级别的颜色。应该是可以被 `color_palette()` 解释的内容，或者是将色相级别映射到 matplotlib 颜色的字典。
*   `col_wrap`: (可选) 此参数是整数类型，在此宽度“包裹”列变量，以便列方面跨越多行。与行方面不兼容。
*   `height`: (可选) 此参数是每个方面的高度（以英寸为单位）。
*   `aspect`: (可选) 此参数是每个方面的纵横比，因此 `aspect * height` 给出每个方面的宽度（以英寸为单位）。
*   `markers`: (可选) 此参数是 matplotlib 标记代码或标记代码列表，用于散点图的标记。如果是列表，则列表中的每个标记将用于 `hue` 变量的每个级别。
*   `share{x, y}`: (可选) 此参数是布尔类型、‘col’ 或 ‘row’，如果为真，则方面将在列之间共享 y 轴和/或在行之间共享 x 轴。
*   `{hue, col, row}_order`: (可选) 此参数是列表，分面变量级别的顺序。默认情况下，这将是数据中出现的级别的顺序，或者如果变量是 pandas 分类变量，则是类别顺序。
*   `legend`: (可选) 此参数接受布尔值，如果为 True 且存在 `hue` 变量，则添加图例。




### `legend_out`
（可选）此参数接受布尔值。如果为`True`，图形尺寸将扩展，图例将绘制在绘图区域外的中心右侧。

### `x_estimator`
（可选）此参数是一个可调用对象，将向量映射为标量。将此函数应用于`x`的每个唯一值，并绘制结果估计值。当`x`是离散变量时，此参数很有用。如果指定了`x_ci`，此估计值将进行自举，并绘制置信区间。

### `x_bins`
（可选）此参数是整数或向量。将`x`变量分箱为离散的箱，然后估计中心趋势和置信区间。此分箱仅影响散点图的绘制方式；回归仍拟合到原始数据。此参数被解释为均匀大小（不一定等间距）的箱的数量或箱中心的位置。使用此参数时，意味着`x_estimator`的默认值为`numpy.mean`。

### `x_ci`
（可选）此参数是`"ci"`、`"sd"`、`[0, 100]`范围内的整数或`None`。绘制离散`x`值的中心趋势时使用的置信区间大小。如果为`"ci"`，则遵循`ci`参数的值。如果为`"sd"`，则跳过自举并显示每个箱中观测值的标准差。

### `scatter`
（可选）此参数接受布尔值。如果为`True`，则绘制包含底层观测值（或`x_estimator`值）的散点图。

### `fit_reg`
（可选）此参数接受布尔值。如果为`True`，则估计并绘制关联`x`和`y`变量的回归模型。

### `ci`
（可选）此参数是`[0, 100]`范围内的整数或`None`。回归估计的置信区间大小。这将使用回归线周围的半透明带绘制。置信区间通过自举估计；对于大型数据集，建议通过将此参数设置为`None`来避免该计算。

### `n_boot`
（可选）此参数是用于估计`ci`的自举重采样次数。默认值试图平衡时间和稳定性；对于绘图的“最终”版本，您可能希望增加此值。

### `units`
（可选）此参数是`data`中的变量名。如果`x`和`y`观测值嵌套在采样单元内，则可以在此处指定。这将在计算置信区间时通过执行多级自举（同时重采样单元和单元内的观测值）来考虑。这不会以其他方式影响回归的估计或绘制方式。

### `seed`
（可选）此参数是整数、`numpy.random.Generator`或`numpy.random.RandomState`。用于可重复自举的种子或随机数生成器。

### `order`
（可选）此参数，如果`order`大于 1，则使用`numpy.polyfit`估计多项式回归。

### `logistic`
（可选）此参数接受布尔值。如果为`True`，则假设`y`是二元变量，并使用`statsmodels`估计逻辑回归模型。请注意，这比线性回归计算强度大得多，因此您可能希望减少自举重采样次数（`n_boot`）或将`ci`设置为`None`。

### `lowess`
（可选）此参数接受布尔值。如果为`True`，则使用`statsmodels`估计非参数`lowess`模型（局部加权线性回归）。请注意，目前无法为此类模型绘制置信区间。

### `robust`
（可选）此参数接受布尔值。如果为`True`，则使用`statsmodels`估计稳健回归。这将降低异常值的权重。请注意，这比标准线性回归计算强度大得多，因此您可能希望减少自举重采样次数（`n_boot`）或将`ci`设置为`None`。

### `logx`
（可选）此参数接受布尔值。如果为`True`，则估计形式为`y ~ log(x)`的线性回归，但在输入空间中绘制散点图和回归模型。请注意，`x`必须为正数才能工作。

### `{x, y}_partial`
（可选）此参数是`data`中的字符串或矩阵。在绘图前从`x`或`y`变量中剔除的混淆变量。

### `truncate`
（可选）此参数接受布尔值。如果为`True`，则回归线受数据限制。如果为`False`，则延伸到`x`轴限制。

### `{x, y}_jitter`
（可选）此参数是向`x`或`y`变量添加此大小的均匀随机噪声。噪声在拟合回归后添加到数据副本中，仅影响散点图的外观。在绘制取离散值的变量时，这可能很有帮助。

### `{scatter, line}_kws`
（可选）字典。

#### 返回值
此方法返回带有绘图的`FacetGrid`对象，以便进一步调整。

### 注意
要下载 Tips 数据集，请点击此处。

以下示例说明了 seaborn 库的 `lmplot()` 方法。

#### 示例 1：带回归线的散点图（默认）。

*   Python3

```python
# 导入所需库
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 读取 csv 文件
df = pd.read_csv('Tips.csv')

# 带回归线的散点图（默认）
sns.lmplot(x='total_bill', y='tip', data=df)

# 显示绘图
plt.show()
```

输出：

![scatter plot](img/image_rsrc9N7.jpg)

#### 示例 2：不带回归线的散点图。

*   Python3

```python
# 导入所需库
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 读取 csv 文件
df = pd.read_csv('Tips.csv')

# 不带回归线的散点图
sns.lmplot(x='total_bill', y='tip', fit_reg=False, data=df)

# 显示绘图
plt.show()
```

输出：

![scatter plot 2](img/image_rsrc9N8.jpg)

#### 示例 3：使用 hue 属性根据性别为点着色的散点图。

*   Python3

```python
# 导入所需库
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 读取 csv 文件
df = pd.read_csv('Tips.csv')

# 使用 hue 属性根据性别为点着色的散点图
sns.lmplot(x='total_bill', y='tip', fit_reg=False, hue='sex', data=df)

# 显示绘图
plt.show()
```

输出：

![coloured scatter plot](img/image_rsrc9N9.jpg)

### Python – `seaborn.regplot()` 方法

Seaborn 是一个基于 `matplotlib` 的 Python 数据可视化库。它提供了一个高级接口，用于绘制吸引人且信息丰富的统计图形。Seaborn 有助于解决 Matplotlib 面临的两个主要问题：

*   默认的 Matplotlib 参数
*   处理数据框

由于 Seaborn 补充并扩展了 Matplotlib，学习曲线相当平缓。如果您了解 Matplotlib，那么您已经掌握了 Seaborn 的一半。

#### `seaborn.regplot()`

此方法用于绘制数据和线性回归模型拟合。有多种互斥的选项可用于估计回归模型。有关更多信息，请点击此处。

#### 语法
`seaborn.regplot(x, y, data=None, x_estimator=None, x_bins=None, x_ci='ci', scatter=True, fit_reg=True, ci=95, n_boot=1000, units=None, order=1, logistic=False, lowess=False, robust=False, logx=False, x_partial=None, y_partial=None, truncate=False, dropna=True, x_jitter=None, y_jitter=None, label=None, color=None, marker='o', scatter_kws=None, line_kws=None, ax=None)`

#### 参数
以下是一些主要参数的描述：

*   `x`, `y`：这些是输入变量。如果是字符串，则应与`data`中的列名对应。使用 pandas 对象时，轴将用系列名标记。
*   `data`：这是数据框，其中每列是一个变量，每行是一个观测值。
*   `lowess`：（可选）此参数接受布尔值。如果为`True`，则使用`statsmodels`估计非参数`lowess`模型（局部加权线性回归）。
*   `color`：（可选）应用于所有绘图元素的颜色。
*   `marker`：（可选）用于散点图图标的标记。

#### 返回值
包含绘图的`Axes`对象。




以下是上述方法的实现：

##### 示例 1

*   Python3

```python
# importing required packages
import seaborn as sns
import matplotlib.pyplot as plt

# loading dataset
data = sns.load_dataset("mpg")

# draw regplot
sns.regplot(x="mpg", y="acceleration", data=data)

# show the plot
plt.show()

# This code is contributed
# by Deepanshu Rustagi.
```

输出：

![](img/image_rsrc9NA.jpg)

##### 示例 2

*   Python3

```python
# importing required packages
import seaborn as sns
import matplotlib.pyplot as plt

# loading dataset
data = sns.load_dataset("titanic")

# draw regplot
sns.regplot(x="age", y="fare", data=data, dropna=True)

# show the plot
plt.show()

# This code is contributed
# by Deepanshu Rustagi.
```

输出：

![](img/image_rsrc9NB.jpg)

##### 示例 3

*   Python3

```python
# importing required packages
import seaborn as sns
import matplotlib.pyplot as plt

# loading dataset
data = sns.load_dataset("exercise")

# draw regplot
sns.regplot(x="id", y="pulse", data=data)

# show the plot
plt.show()

# This code is contributed
# by Deepanshu Rustagi.
```

输出：

![](img/image_rsrc9NC.jpg)

##### 示例 4

*   Python3

```python
# importing required packages
import seaborn as sns
import matplotlib.pyplot as plt

# loading dataset
data = sns.load_dataset("attention")

# draw regplot
sns.regplot(x="solutions", y="score", data=data)

# show there plot
plt.show()

# This code is contributed
# by Deepanshu Rustagi.
```

输出：

![](img/image_rsrc9ND.jpg)

### ML | Seaborn 中的矩阵图

Seaborn 是 Python 提供的一个出色的可视化库。它提供了多种图表，从而展现出惊人的可视化能力。其中一些包括计数图、散点图、配对图、回归图、矩阵图等等。本文将介绍 Seaborn 中的矩阵图。

#### 示例 1：热力图

热力图是展示某种矩阵图的一种方式。要使用热力图，数据应为矩阵形式。我们所说的矩阵，是指索引名和列名必须以某种方式匹配，这样我们填充在单元格中的数据才是相关的。让我们看一个例子来更好地理解这一点。

代码：Python 程序

*   Python3

```python
# import the necessary libraries
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline

# load the tips dataset
dataset = sns.load_dataset('tips')

# first five entries of the tips dataset
dataset.head()

# correlation between the different parameters
tc = dataset.corr()

# plot a heatmap of the correlated data
sns.heatmap(tc)
```

![](img/image_rsrc9NE.jpg)

数据集的前五条记录

![](img/image_rsrc9NF.jpg)

相关性矩阵

![](img/image_rsrc9NG.jpg)

相关性矩阵的热力图

为了获得更好的热力图可视化效果，我们可以添加 `annot`、`linewidth` 和 `line colour` 等参数。

*   Python3

```python
# import the necessary libraries
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline

# load the tips dataset
dataset = sns.load_dataset('tips')

# first five entries of the tips dataset
dataset.head()

# correlation between the different parameters
tc = dataset.corr()

sns.heatmap(tc, annot=True, cmap='plasma', linecolor='black', linewidths=1)
```

解释

*   `annot` 用于标注属于这些单元格的实际值。

*   `cmap` 用于你想要的颜色映射，例如 coolwarm、plasma、magma 等。

*   `linewidth` 用于设置分隔单元格的线条宽度。

*   `linecolor` 用于设置分隔单元格的线条颜色。

这是一个展示这些属性的图表。

![](img/image_rsrc9NH.jpg)

因此，我们可以说热力图所做的就是根据渐变为单元格着色，并使用一些参数来增强数据可视化。

#### 示例 2：聚类图

聚类图使用层次聚类。它基于行和列的相似性执行聚类。

*   Python3

```python
# import the necessary libraries
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline

# load the flights dataset
fd = sns.load_dataset('flights')

# make a dataframe of the data
df = pd.pivot_table(values='passengers', index='month', columns='year', data=fd)

# first five entries of the dataset
df.head()

# make a clustermap from the dataset
sns.clustermap(df, cmap='plasma')
```

![](img/image_rsrc9NJ.jpg)

数据集的前五条记录

![](img/image_rsrc9NK.jpg)

使用数据透视表创建的矩阵（前五条记录）

![](img/image_rsrc9NM.jpg)

给定数据的聚类图

我们还可以使用 `standard_scale` 参数来更改颜色条的比例。

*   Python3

```python
# import the necessary libraries
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
%matplotlib inline

# load the flights dataset
fd = sns.load_dataset('flights')

# make a dataframe of the data
df = pd.pivot_table(values='passengers', index='month', columns='year', data=fd)

# first five entries of the dataset
df.head()

# make a clustermap from the dataset
sns.clustermap(df, cmap='plasma', standard_scale=1)
```

![](img/image_rsrc9NN.jpg)

使用标准缩放后的聚类图

`standard_scale = 1` 将数据归一化到 0 到 1 的范围。我们可以看到，月份和年份不再按顺序排列，因为在聚类图中，它们是根据相似性进行聚类的。

因此，我们可以得出结论：热力图会按照我们给出的顺序显示事物，而聚类图则根据相似性对数据进行聚类。

### Seaborn 热力图 – 综合指南

热力图被定义为使用颜色来可视化矩阵值的数据图形表示。其中，为了表示更常见的值或更高的活动，通常使用更亮的颜色（主要是红色系）；而为了表示不常见或活动值较低的情况，则倾向于使用较暗的颜色。热力图也被称为阴影矩阵。Seaborn 中的热力图可以使用 `seaborn.heatmap()` 函数绘制。

#### `seaborn.heatmap()`

语法：`seaborn.heatmap(data, *, vmin=None, vmax=None, cmap=None, center=None, annot_kws=None, linewidths=0, linecolor=’white’, cbar=True, **kwargs)`

重要参数：

*   `data`：可以强制转换为 `ndarray` 的二维数据集。

*   `vmin`, `vmax`：用于锚定颜色映射的值，否则它们将从数据和其他关键字参数中推断出来。

*   `cmap`：从数据值到颜色空间的映射。

*   `center`：绘制发散数据时，颜色映射居中的值。

*   `annot`：如果为 `True`，则在每个单元格中写入数据值。

*   `fmt`：添加注释时使用的字符串格式化代码。

*   `linewidths`：分隔每个单元格的线条宽度。

*   `linecolor`：分隔每个单元格的线条颜色。

*   `cbar`：是否绘制颜色条。

除 `data` 外，所有参数都是可选的。

返回：`matplotlib.axes._subplots.AxesSubplot` 类型的对象

让我们通过示例来理解热力图。

#### 基本热力图

使用默认参数制作热力图。我们将使用 NumPy 模块的 `randint()` 函数创建一个 10×10 的二维数据。

*   Python3

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))
print("The data to be plotted:\n")
print(data)

# plotting the heatmap
hm = sn.heatmap(data=data)

# displaying the plotted heatmap
plt.show()
```

输出：

要绘制的数据：

[[46 30 55 86 42 94 31 56 21  7]
[68 42 95 28 93 13 90 27 14 65]
[73 84 92 66 16 15 57 36 46 84]
[ 7 11 41 37  8 41 96 53 51 72]
[52 64  1 80 33 30 91 80 28 88]
[19 93 64 23 72 15 39 35 62  3]
[51 45 51 17 83 37 81 31 62 10]
[ 9 28 30 47 73 96 10 43 30  2]
[74 28 34 26  2 70 82 53 97 96]
[86 13 60 51 95 26 22 29 14 29]]

![](img/image_rsrc9NP.jpg)

我们将在所有示例中使用相同的数据。

#### 锚定颜色映射



如果我们将 `vmin` 值设置为 30，`vmax` 值设置为 70，那么只有值在 30 到 70 之间的单元格才会被显示。这被称为锚定颜色映射。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
vmin = 30
vmax = 70

# plotting the heatmap
hm = sn.heatmap(data=data, vmin=vmin, vmax=vmax)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NR.jpg)

### 选择颜色映射

在这一部分，我们将探讨 `cmap` 参数。Matplotlib 为我们提供了多种颜色映射，你可以在这里查看所有选项。在我们的示例中，我们将使用 `tab20`。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
cmap = "tab20"

# plotting the heatmap
hm = sn.heatmap(data=data, cmap=cmap)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NS.jpg)

### 居中颜色映射

通过将 `center` 参数设置为 0，可以将 `cmap` 居中到 0。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
cmap = "tab20"
center = 0

# plotting the heatmap
hm = sn.heatmap(data=data, cmap=cmap, center=center)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NT.jpg)

### 显示单元格值

如果我们想显示单元格的值，可以将参数 `annot` 设置为 `True`。`fmt` 用于选择显示的单元格内容的数据类型。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
annot = True

# plotting the heatmap
hm = sn.heatmap(data=data, annot=annot)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NU.jpg)

### 自定义分隔线

我们可以使用 `linewidths` 和 `linecolor` 参数分别更改分隔单元格的线条的粗细和颜色。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
linewidths = 2
linecolor = "yellow"

# plotting the heatmap
hm = sn.heatmap(data=data, linewidths=linewidths, linecolor=linecolor)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NV.jpg)

### 隐藏颜色条

我们可以通过将 `cbar` 参数设置为 `False` 来禁用颜色条。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
cbar = False

# plotting the heatmap
hm = sn.heatmap(data=data, cbar=cbar)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NW.jpg)

### 移除标签

我们可以通过在 `xticklabels` 和 `yticklabels` 参数中分别传递 `False` 来禁用 x 轴标签和 y 轴标签。

```python
# importing the modules
import numpy as np
import seaborn as sn
import matplotlib.pyplot as plt

# generating 2-D 10x10 matrix of random numbers
# from 1 to 100
data = np.random.randint(low=1, high=100, size=(10, 10))

# setting the parameter values
xticklabels = False
yticklabels = False

# plotting the heatmap
hm = sn.heatmap(data=data, xticklabels=xticklabels, yticklabels=yticklabels)

# displaying the plotted heatmap
plt.show()
```

输出：

![](img/image_rsrc9NX.jpg)

### 使用 Seaborn Clustermap 在 Python 中绘制层次聚类热图

Seaborn 是一个用于 Python 统计图形绘制的惊人可视化库。它提供了漂亮的默认样式和调色板，使统计图更具吸引力。它建立在 `matplotlib` 库之上，并与 `pandas` 的数据结构紧密集成。

#### 什么是聚类？

聚类基本上是根据数据中变量之间的关系对数据进行分组。聚类算法有助于在无监督学习中获取结构化数据。最常见的聚类类型如下所示。

![](img/image_rsrc9NY.jpg)

聚类类型

在这里，我们将特别探讨层次聚类，尤其是凝聚（自底向上）层次聚类。在凝聚聚类中，我们从将每个数据点视为一个簇开始，然后重复地将两个最近的簇合并成更大的簇，直到我们只剩下一个簇。在对数据执行凝聚聚类后绘制的图称为树状图。

#### 绘制层次聚类热图

说到热图，它是数据的图形表示，其中值使用颜色表示。颜色强度的变化描述了数据如何在空间上聚类或变化。

`seaborn` 的 `clustermap()` 函数绘制给定矩阵数据集的层次聚类热图。它返回一个聚类网格索引。

以下是一些示例，展示了从数据集生成的层次聚类热图：

在 `Flights` 数据集中，数据（乘客数量）根据月份和年份进行聚类：

**示例 1：**

```python
# Importing the library
import seaborn as sns
from sunbird.categorical_encoding import frequency_encoding

# Load dataset
data = sns.load_dataset('flights')

# Categorical encoding
frequency_encoding(data, 'month')

# Clustering data row-wise and
# changing color of the map.
sns.clustermap(data, figsize=(7, 7))
```

输出：

![](img/image_rsrc9NZ.jpg)

聚类图左侧的图例指示了有关聚类图的信息，例如，亮色表示乘客较多，深色表示乘客较少。

**示例 2：**

```python
# Importing the library
import seaborn as sns
from sunbird.categorical_encoding import frequency_encoding

# Load dataset
data = sns.load_dataset('flights')

# Categorical encoding
frequency_encoding(data, 'month')

# Clustering data row-wise and
# changing color of the map.
sns.clustermap(data, cmap='coolwarm', figsize=(7, 7))
```

输出：

![](img/image_rsrc9P0.jpg)

这里我们更改了聚类图的颜色。

## 第 6 部分：自定义绘图

### 使用 Seaborn 更改轴标签、设置标题和图形尺寸

Seaborn 是 Python 的可视化库，作为 `Matplotlib` 的扩展构建而成。Seaborn 有轴级函数（`scatterplot`、`regplot`、`boxplot`、`kdeplot` 等）以及图形级函数（`lmplot`、`factorplot`、`jointplot`、`relplot` 等）。轴级函数返回绘制了图形的 `Matplotlib` 轴对象，而图形级函数包含的轴总是以有意义的方式组织。图形需要进行的基本自定义包括设置标题、设置轴标签和调整图形尺寸。对于轴级函数，任何自定义都是在轴对象上进行的；对于图形级函数，则是在图形对象上进行的。

注意：上述解释中的轴指的是图形的一部分或图形的顶层，而不是数学上多个轴的术语。考虑图形上的一个绘图。这就是一个绘图轴。现在，考虑图形上的多个子图。每个子图都是一个轴。

让我们看一些示例，以更好地理解使用 Seaborn 进行自定义。

```python
# Import required libraries
import matplotlib.pyplot as plt
import seaborn as sns

# Load data set
tips = sns.load_dataset("tips")
tips.head()
```

输出：



![](img/image_rsrc9P1.jpg)

#### 示例 1：使用 axes 对象自定义绘图

对于 axes 级别的函数，将 `figsize` 参数传递给 `plt.subplots()` 函数以设置图形大小。`plt.subplots()` 函数返回 `Figure` 和 `Axes` 对象。这些对象是预先创建的，之后绘图将绘制在其上。我们利用 `set_title()`、`set_xlabel()` 和 `set_ylabel()` 函数来更改轴标签并为绘图设置标题。我们可以通过 `size` 属性设置文本大小。请确保在创建绘图时分配 axes 级别的对象。然后，该对象用于设置标题和标签，如下所示。

```python
# Set figure size (width, height) in inches
fig, ax = plt.subplots(figsize=(5, 3))
# Plot the scatterplot
sns.scatterplot(ax=ax, x="total_bill", y="tip", data=tips)
# Set label for x-axis
ax.set_xlabel("Total Bill (USD)", size=12)
# Set label for y-axis
ax.set_ylabel("Tips (USD)", size=12)
# Set title for plot
ax.set_title("Bill vs Tips", size=24)
# Display figure
plt.show()
```

输出：

![](img/image_rsrc9P2.jpg)

#### 示例 2：使用 pyplot 对象自定义散点图

我们也可以使用 `matplotlib.pyplot` 对象，通过 `xlabel()`、`ylabel()` 和 `title()` 函数来更改轴标签并设置绘图标题。与上面的示例类似，我们可以通过 `size` 属性设置文本大小。`plt.figure()` 函数创建一个 `Figure` 实例，而 `figsize` 参数允许设置图形大小。

```python
# Set figure size (width, height) in inches
plt.figure(figsize=(5, 3))
# Plot scatterplot
sns.scatterplot(x="total_bill", y="tip", data=tips)
# Set label for x-axis
plt.xlabel("Total Bill (USD)", size=12)
# Set label for y-axis
plt.ylabel("Tips (USD)", size=12)
# Set title for figure
plt.title("Bill vs Tips", size=24)
# Display figure
plt.show()
```

输出：

![](img/image_rsrc9P2.jpg)

#### 示例 3：在同一图形中自定义多个绘图

Seaborn 的 `relplot` 函数返回一个 `FacetGrid` 对象，这是一个图形级别的对象。该对象允许方便地管理子图。为了给包含多个子图的完整图形添加标题，我们使用 `suptitle()` 方法。`subplots_adjust()` 方法用于通过指定子图的 `top`、`bottom`、`left` 和 `right` 边缘位置来避免子图标题和图形标题重叠。要设置图形大小，请在 `set()` 方法中传递一个键为 `'figure.figsize'` 的字典。`set()` 方法允许在单个步骤中设置多个主题参数。

```python
# Set figure size
sns.set(rc={'figure.figsize': (20, 20), 'axes.labelsize': 12})
# Plot scatter plot
g = sns.relplot(data=tips, x="total_bill", y="tip", col="time",
                hue="day", style="day", kind="scatter")
# Title for the complete figure
g.fig.suptitle("Tips by time of day", fontsize='x-large', fontweight='bold')
# Adjust subplots so that titles don't overlap
g.fig.subplots_adjust(top=0.85)
# Set x-axis and y-axis labels
g.set_axis_labels("Tip", "Total Bill (USD)")
# Display the figure
plt.show()
```

输出：

![](img/image_rsrc9P3.jpg)

### 如何设置 Seaborn 图表的标题和字体

在本文中，我们将了解如何在 seaborn 图表中设置标题和字体。数据可视化是以图形格式呈现数据。这对于数据分析极其重要，主要归功于以数据为中心的 Python 包的出色生态系统，而 seaborn 是一个用于在 Python 中绘制统计图形的绝佳可视化库。

#### 安装

对于 python 环境：

```bash
pip install seaborn
```

对于 conda 环境：

```bash
conda install seaborn
```

#### 让我们使用 seaborn 创建一些基本图表

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g")
```

输出：

![](img/image_rsrc9P4.jpg)

现在我们可以使用 `set_title()` 函数添加标题。此函数能够设置标题和字体样式。

**语法：** `Axes.set_title(label, fontdict)`

**参数：**

*   `label`：字符串
*   `fontdict`：一个控制标题文本外观的字典。

#### 示例 1：在 seaborn 图表中添加标题

在此示例中，我们将使用 `set_title()` 函数设置标题。

**语法：** `set_title("Label")`

**代码：**

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g").set_title('Seaborn')
```

输出：

![](img/image_rsrc9P5.jpg)

#### 示例 2：增大标题的字体大小

这里我们使用 `fontsize` 属性来增大字体大小。

**语法：** `set_title("Label", fontdict={'fontsize': int})`

**代码：**

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g").set_title('Seaborn', fontdict={'fontsize': 30})
```

输出：

![](img/image_rsrc9P6.jpg)

#### 示例 3：设置字体的垂直对齐方式

这里我们使用 `verticalalignment` 属性来设置字体的对齐方式。有效的 `verticalalignment` 对齐值；支持的值有 `'top'`、`'bottom'`、`'center'`、`'baseline'`、`'center_baseline'`。

**语法：** `set_title("Label", fontdict={'fontsize': int, 'verticalalignment': "'top', 'bottom', 'center', 'baseline', 'center_baseline'"})`

**代码：**

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g").set_title('seaborn', fontdict={'fontsize': 30, 'verticalalignment': 'bottom'})
```

输出：

![](img/image_rsrc9P7.jpg)

#### 示例 4：设置水平对齐方式

这里我们使用 `horizontalalignment` 属性来设置字体的对齐方式。有效的 `horizontalalignment` 对齐值；支持的值有 `'center'`、`'right'`、`'left'`。

**语法：** `set_title("Label", fontdict={'fontsize': int, 'horizontalalignment': "'center', 'right', 'left'"})`

**代码：**

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g").set_title('seaborn', fontdict={'fontsize': 24, 'horizontalalignment': 'left'})
```

输出：

![](img/image_rsrc9P8.jpg)

现在使用 `horizontalalignment='right'` 检查右侧对齐：

```python
# Importing libraries
import numpy as np
import seaborn as sns

# Selecting style as white,
# dark, whitegrid, darkgrid
# or ticks
sns.set(style="white")

# Generate a random univariate
# dataset
rs = np.random.RandomState(10)
d = rs.normal(size=50)

# Plot a simple histogram and kde
# with binsize determined automatically
sns.distplot(d, kde=True, color="g").set_title('seaborn', fontdict={'fontsize': 24, 'horizontalalignment': 'right'})
```



### 如何在 Python 中使用 Seaborn 将图例放置在绘图区域外

Seaborn 是一个基于 matplotlib 的 Python 数据可视化库。它提供了一个高级接口，用于绘制美观且信息丰富的统计图形。基本上，它帮助我们美化使用 matplotlib 制作的基础绘图。此外，它还提供了不同的绘图技术，以简化我们的探索性数据分析（EDA）。使用这些图表时，为特定图表提供图例也变得很重要。

在接下来的文章中，我们将了解如何将图例放置在我们的绘图上，并且在本文后面，我们还将了解如何使用 Seaborn 将图例放置在绘图区域外。

我们将从导入必要的库开始。

```python
import seaborn as sns
import matplotlib.pyplot as plt
```

我们将不仅使用 Seaborn 来绘制数据，还使用它来导入我们的数据集。这里我们将使用 seaborn 的 Gamma 数据集。

```python
# set our graph style to whitegrid
sns.set(style="whitegrid")

# load the gammas dataset
ds = sns.load_dataset("gammas")

# use seaborn's lineplot to plot our timeplot
# and BOLD signal columns
sns.lineplot(data=ds, x="timepoint", y="BOLD signal", hue="ROI")
plt.show()
```

输出：

![](img/image_rsrc9PA.jpg)

我们可以看到，这绘制了一个带有图例的漂亮折线图。我们可以看到图例框在绘图区域内。这在许多图表中可能是个问题，因此我们需要将图例框保持在绘图区域外。

我们可以通过使用 matplotlib 的 legend 函数并提供必要的参数来实现这一点。

```python
plt.legend(bbox_to_anchor=(1, 1), loc=2)
```

输出：

![](img/image_rsrc9PB.jpg)

我们也可以根据需要调整参数。

```python
plt.legend(bbox_to_anchor=(1.02, 1), loc=2)
```

输出：

![](img/image_rsrc9PC.jpg)

因此，这种技术可用于许多图例框出现在图表上的场景，否则这可能会对我们的 EDA 有用。

### 如何更改 Seaborn 图例的字体大小、位置和颜色

Seaborn 是一个在 matplotlib 之上，使用 pandas 数据结构在 Python 中制作统计图形的库。Seaborn 图例是位于图表上的对话框，其中包含图表中不同属性及其相应颜色的描述。我们可以轻松更改 seaborn 图例的属性，包括字体大小、位置、背景颜色等。

在这里，我们将学习更改 seaborn 图例的字体大小、位置和颜色的方法。

#### 更改 Seaborn 图例的字体大小

要更改 Seaborn 图例的字体大小，有两种不同的方法，如下所列：

1.  使用 matplotlib 库中的`matplotlib.pyplot.setp()`函数。

2.  使用 matplotlib 库中的`matplotlib.pyplot.legend()`函数。

##### 使用 matplotlib 库中的`matplotlib.pyplot.setp()`函数：

借助此方法，用户可以通过指定特定的字体大小、图表和主题（用户是否要更改图例中文本的字体大小）来轻松更改 seaborn 图例的字体大小。

```python
# import modules
import seaborn as sns
import matplotlib.pylab as plt

sns.set_style("whitegrid")

# load dataset
tips = sns.load_dataset("tips")

# depict illustration
gfg = sns.stripplot(x="sex", y="total_bill", hue="day", data=tips, jitter=True)

# for legend text
plt.setp(gfg.get_legend().get_texts(), fontsize='10')

# for legend title
plt.setp(gfg.get_legend().get_title(), fontsize='20')
plt.show()
```

输出：

![](img/image_rsrc9PD.jpg)

##### 使用 matplotlib 库中的`matplotlib.pyplot.legend()`函数：

这是更改任何 Seaborn 图例字体大小的最简单方法之一，在此我们只需传递`fontsize`参数，该参数允许我们传递字体大小值，它将更改字体大小。

```python
# import modules
import seaborn as sns
import matplotlib.pylab as plt

sns.set_style("whitegrid")

# load dataset
tips = sns.load_dataset("tips")

# depict illustration
gfg = sns.stripplot(x="sex", y="total_bill", hue="day", data=tips, jitter=True)
gfg.legend(fontsize=5)
plt.show()
```

输出：

![](img/image_rsrc9PE.jpg)

#### 更改 Seaborn 图例的位置

我们使用 matplotlib 库中的`matplotlib.pyplot.legend()`函数，并传递`bbox_to_anchor`参数，该参数允许我们传递一个(x,y)元组以及所需的偏移量，以更改 seaborn 图例的位置。

```python
# import modules
import seaborn as sns
import matplotlib.pylab as plt

sns.set_style("whitegrid")

# load dataset
tips = sns.load_dataset("tips")

# depict illustration
fg = sns.stripplot(x="sex", y="total_bill", hue="day", data=tips, jitter=True)

# to change the legends location
gfg.legend(bbox_to_anchor=(1.2, 1))
plt.show()
```

输出：

![](img/image_rsrc9PF.jpg)

#### 更改 Seaborn 图例的颜色

只需使用 matplotlib 库中的`matplotlib.pyplot.set_facecolor()`函数，并传递用户希望在 seaborn 图例中使用的颜色名称。

```python
# import modules
import matplotlib.pyplot as plt
import numpy as np

# depict illustration
g = np.random.rand(20, 1)
plt.plot(g, label='gfg')
legend = plt.legend()
frame = legend.get_frame()
frame.set_facecolor('green')
plt.show()
```

输出：

![](img/image_rsrc9PG.jpg)

### 如何在 seaborn 的每个子图中添加居中文本

在本文中，我们将了解如何使用 seaborn 在每个子图的中心上方添加文本。将标题居中是展示数据可变性的好方法。它可以应用于图表，为呈现的数据提供额外的信息层。

#### 使用的函数：

**FacetGrid**：这是一种基于函数绘制网格的通用方法。它帮助我们可视化变量的分布以及多个变量之间的关系。`FacetGrid`对象使用数据框作为输入，以及构成网格列、行、维度的变量名称，语法如下：

语法：`seaborn.FacetGrid(data, **kwargs)`

*   `data`：整洁的数据框，其中每列是一个变量，每行是一个观测值。

*   `**kwargs`：它使用许多参数作为输入，例如`row`、`col`、`hue`、`palette`等。

**Map 方法**：`map()`方法广泛用于对数据序列应用函数或操作。它在对可迭代对象的所有元素应用特定函数后，对作为输入的迭代器的所有项目应用一个函数，并返回。

语法：`map(function, iterable)`

参数：

*   `function` 必需：要为每个项目执行的函数。

*   `iterable` 必需：行-列、序列或迭代器对象的集合。

**Text 方法**：此函数用于在数据坐标的`x`、`y`位置向轴添加文本。

语法：`text(x, y, text, fontsize=int)`

*   `x`, `y`：放置文本的位置。

*   `text`："你的文本"。

*   `fontsize`：整数形式的文本大小。

以下是上述方法的实现：

**示例 1**：这里我们通过调用`sns.regplot`绘制一个 regplot 图，此方法用于绘制数据和线性回归模型。

这里我们有一个图表，我们在图表的内部某个区域添加了注释，我们在位置`x=10`和`y=120`处添加文本，字体大小`fontsize=12`。请在下面找到我的代码：

```python
##### Python3
```



### Seaborn 图表注释与设置

#### 在 Seaborn 图表中添加文本注释

##### 示例 1：使用 `regplot` 添加注释

```python
# Import Library
import seaborn as sns

# style must be one of white, dark,
# whitegrid, darkgrid (Optional)
sns.set_style("darkgrid")

# Loading default data of seaborn
exercise = sns.load_dataset("exercise")

g = sns.FacetGrid(exercise, row="diet", col="time", margin_titles=True)
g.map(sns.regplot, "id", "pulse", color=".3")

# Set Title for each subplot
col_order = ['Deltaic', 'Plains', 'Hummock', 'Swale', 'Sand Dunes', 'Mountain']

# embedding center-text with its title
# using loop.
for txt, title in zip(g.axes.flat, col_order):
    txt.set_title(title)
    # add text
    txt.text(10, 120, 'Geeksforgeeks', fontsize=12)
```

![](img/image_rsrc9PH.jpg)

##### 示例 2：使用 `kdeplot` 添加注释

在此示例中，我们通过调用 `sns.kdeplot` 绘制核密度估计图，它表示数据值的概率分布，即曲线下方的面积。我们在此图的特定区域添加了注释，文本位置为 `x=10.58` 和 `y=0.04`，字体大小为 `fontsize=11`。

```python
# import Library
import seaborn as sns
import pandas as pd

# style must be one of white, dark,
# whitegrid, darkgrid (Optional)
sns.set_style("darkgrid")

# Loading default data of seaborn
exercise = sns.load_dataset("exercise")
exercise_kind = exercise.kind.value_counts().index

g = sns.FacetGrid(exercise, row="kind", row_order=exercise_kind, height=1.7, aspect=4)
g.map(sns.kdeplot, "id")

# Set Title
col_order = ['Deltaic Plains', 'Hummock and Swale', 'Sand Dunes']

# embedding center-text with its title
# at each iteration
for txt, title in zip(g.axes.flat, col_order):
    txt.set_title(title)
    # add text
    txt.text(10.58, 0.04, 'Geeksforgeeks', fontsize=11)
```

![](img/image_rsrc9PJ.jpg)

##### 示例 3：使用 `lineplot` 添加注释

在此示例中，我们绘制折线图，`sns.lineplot` 通常用于识别一段时间内的趋势。我们在此图的特定区域添加了注释，文本位置为 `x=15` 和 `y=6`，字体大小为 `fontsize=12`。

```python
# Import Library
import seaborn as sns
import pandas as pd

# style must be one of white,
# dark, whitegrid, darkgrid
sns.set_style("darkgrid")

# Loading default data of seaborn
tips = sns.load_dataset("tips")

g = sns.FacetGrid(tips, row="sex", col="smoker", margin_titles=True)
g.map(sns.lineplot, "total_bill", 'tip')

# Set Title for each subplot
col_order = ['Deltaic Plains', 'Hummock and Swale', 'Sand Dunes', 'Mountain']

# embedding center-text with its
# title at each iteration
for txt, title in zip(g.axes.flat, col_order):
    txt.set_title(title)
    # add text
    txt.text(15, 6, 'Geeksforgeeks', fontsize=12)
```

![](img/image_rsrc9PK.jpg)

##### 示例 4：使用 `barplot` 添加注释

在此示例中，我们将通过调用 `sns.barplot` 绘制条形图。它用于可视化图形中 `x` 和 `y` 的数值型和分类型数据变量，以发现它们之间的关系。我们在此图的特定区域添加了注释，文本位置为 `x=-0.2` 和 `y=60`，字体大小为 `fontsize=12`。

```python
# import Library
import seaborn as sns
import pandas as pd

# style must be one of white, dark,
# whitegrid, darkgrid
sns.set_style("darkgrid")

# Loading default data of seaborn
exercise = sns.load_dataset("exercise")

g = sns.FacetGrid(exercise, col="time", height=4, aspect=.5)
g.map(sns.barplot, "diet", "pulse", order=["no fat", "low fat"])

# Set Title for each subplot
col_order = ['Deltaic Plains', 'Hummock and Swale', 'Sand Dunes']

# embedding center-text with its title
# at each iteration
for txt, title in zip(g.axes.flat, col_order):
    txt.set_title(title)
    # add text
    txt.text(-0.2, 60, 'Geeksforgeeks', fontsize=12)
```

![](img/image_rsrc9PM.jpg)

### 如何设置 Seaborn 图表的图形大小？

Seaborn 是一个基于 Matplotlib 的 Python 数据可视化库。它用于绘制吸引人且信息丰富的统计图形。要调整 Seaborn 图形的大小，我们将使用 `matplotlib.pyplot` 的 `subplots` 函数。

#### 更改 Seaborn 坐标轴图形大小的示例

`matplotlib.pyplot.subplots()` 创建一个图形和一组子图。它有一个名为 `figsize` 的参数，该参数接受一个元组作为参数，其中包含图形的高度和宽度。它返回图形和坐标轴数组。在调用 Seaborn 图形时，我们将 `ax` 参数设置为 `matplotlib.pyplot.subplots` 在设置所需图形尺寸后返回的坐标轴数组。

##### 示例 1：设置图形大小为 `(4, 5)`

我们将考虑两名学生并绘制他们的条形图，并将图形大小设置为 `(4, 5)`。

```python
# Importing libraries
import seaborn as sns
import matplotlib.pyplot as plt

# Setting the data
x = ["Student1", "Student2"]
y = [70, 87]

# setting the dimensions of the plot
fig, ax = plt.subplots(figsize=(4, 5))

# drawing the plot
sns.barplot(x, y, ax=ax)
plt.show()
```

![](img/image_rsrc9PN.jpg)

##### 示例 2：设置图形大小为 `(6, 6)`

我们将绘制一个大小为 `(6, 6)` 的图形。

```python
# Importing libraries
import seaborn as sns
import matplotlib.pyplot as plt

# Setting the data
x = ["Student1", "Student2"]
y = [80, 68]

# setting the dimensions of the plot
fig, ax = plt.subplots(figsize=(6, 6))

# drawing the plot
sns.barplot(x, y, ax=ax)
plt.show()
```

![](img/image_rsrc9PP.jpg)

##### 示例 3：使用 `figsize` 设置箱线图大小

在此示例中，我们将创建箱线图并使用 `figsize` 设置图表大小。

```python
# Importing libraries
import seaborn as sns
import matplotlib.pyplot as plt

# Setting the data
x = ["Student1", "Student2"]
y = [70, 87]

# setting the dimensions of the plot
fig, ax = plt.subplots(figsize=(40, 5))

# drawing the plot
sns.boxplot(x=y)
plt.show()
```

![](img/image_rsrc9PR.jpg)

### 在 Seaborn 和 Matplotlib 中旋转坐标轴刻度标签

Seaborn 和 Matplotlib 都是 Python 中常用的数据可视化库。我们可以使用 Matplotlib 绘制各种类型的图形，如散点图、折线图、条形图、直方图等。另一方面，Seaborn 提供了多种可视化模式。它使用简单的语法，并具有有趣的默认主题。它专门用于统计可视化。

#### 在 Matplotlib 中创建基本图形

```python
import numpy as np
import matplotlib.pyplot as plt

data = {'Cristopher': 20, 'Agara': 15, 'Jayson': 30, 'Peter': 35}
names = list(data.keys())
age = list(data.values())

fig = plt.figure(figsize=(10, 5))

# creating the bar plot
plt.bar(names, age, color='blue', width=0.4)
plt.xlabel("Names")
plt.ylabel("Age of the person")
plt.show()
```

![](img/image_rsrc9PS.jpg)

#### 在 Seaborn 中创建基本图形

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.barplot(x=["Asia", "Africa", "Antartica", "Europe"], y=[90, 60, 30, 10])
plt.show()
```

![](img/image_rsrc9PT.jpg)

在绘制这些图形时，会出现一个问题——x 轴标签或 y 轴标签重叠，导致难以阅读 x 轴和 y 轴上的内容。因此，我们通过旋转 x 轴标签或 y 轴标签来解决这个问题。

#### 在 Matplotlib 中旋转 X 轴标签

我们使用 `plt.xticks(rotation=#)`，其中 `#` 可以是我们希望旋转 x 轴标签的任何角度。

```python
import numpy as np
import matplotlib.pyplot as plt

data = {'Cristopher': 20, 'Agara': 15, 'Jayson': 30, 'Peter': 35}
names = list(data.keys())
age = list(data.values())

fig = plt.figure(figsize=(10, 5))

# creating the bar plot
plt.bar(names, age, color='blue', width=0.4)
plt.xlabel("Names")
plt.xticks(rotation=45)
plt.ylabel("Age of the person")
plt.show()
```

![](img/image_rsrc9PU.jpg)

#### 在 Seaborn 中旋转 X 轴标签

通过使用 `FacetGrid`，我们将条形图分配给变量 `g`，然后调用函数 `set_xticklabels(labels=#x 轴上的标签列表, rotation=*)`，其中 `*` 可以是我们希望旋转 x 轴标签的任何角度。

```python
import seaborn as sns
import matplotlib.pyplot as plt

# 示例代码待补充
```



#### 在 Matplotlib 中旋转 Y 轴标签

我们使用 `plt.xticks(rotation=#)`，其中 `#` 可以是我们希望旋转 Y 轴标签的任意角度。

```python
import numpy as np
import matplotlib.pyplot as plt

data = {'Cristopher': 20, 'Agara': 15, 'Jayson': 30, 'Peter': 35}
courses = list(data.keys())
values = list(data.values())

fig = plt.figure(figsize=(8, 5))
# creating the bar plot
plt.bar(courses, values, color='blue', width=0.4)
plt.yticks(rotation=45)
plt.xlabel("Names")
plt.ylabel("Age of the person")
plt.show()
```

输出：

![](img/image_rsrc9PW.jpg)

#### 在 Seaborn 中旋转 Y 轴标签

通过使用 `FacetGrid`，我们将 `barplot` 赋值给变量 `g`，然后调用函数 `set_yticklabels(labels=#我们想要的 Y 轴标签刻度, rotation=*)`，其中 `*` 可以是我们希望旋转 Y 轴标签的任意角度。

```python
import seaborn as sns
import matplotlib.pyplot as plt

g = sns.barplot(x=["Asia", "Africa", "Antartica", "Europe"], y=[90, 30, 60, 10])
g.set_yticklabels(labels=[0, 20, 40, 60, 80], rotation=30)
# Show the plot
plt.show()
```

输出：

![](img/image_rsrc9PX.jpg)

### 如何在 Seaborn 图中设置坐标轴标签和范围？

在本文中，我们将学习如何在 Seaborn 图中设置坐标轴标签和范围。让我们先讨论一些概念。

*   `Axis` 是图中包含数据空间的区域。`Axes` 包含两个或三个（在 3D 情况下）轴对象，这些对象负责处理数据范围。
*   `Axes Labels` 是描述坐标轴值的含义、单位和方向的标签。
*   `Axes Limits` 是坐标轴值的范围，用于筛选坐标轴上所需的值。

在本文中，内容涵盖设置坐标轴标签、坐标轴范围，以及同时设置两者。最后，你将学会如何在 Seaborn 图中设置坐标轴标签和范围。

#### 设置坐标轴标签

##### 方法 1

要在 Seaborn 图中设置坐标轴标签，我们使用 `matplotlib` 库中的 `matplotlib.axes.Axes.set()` 函数。

语法：`Axes.set(self, xlabel, ylabel, fontdict=None, labelpad=None, **kwargs)`

参数：

*   `xlabel` : str - X 轴的标签文本。
*   `ylabel` : str - Y 轴的标签文本。
*   `labelpad` : 标量，可选，默认：None
*   `**kwargs` : 文本属性

返回值：它将更改 X 轴和 Y 轴的标签。

示例：在这个例子中，我们将使用单个 `matplotlib.axes.Axes.set()` 函数，并通过一次调用更改标签，我们将同时传递 `xlabel` 和 `ylabel` 参数，这将更改用户绘图。

```python
# import seaborn
import seaborn as sns
sns.set_style("whitegrid")

# import data
tips = sns.load_dataset("tips")

# plot boxplot
gfg = sns.boxplot(x="day", y="total_bill", data=tips)

# add label to the axis and label to the plot
gfg.set(xlabel="GFG X", ylabel="GFG Y", title='some title')
```

输出：

![](img/image_rsrc9PY.jpg)

##### 方法 2

要在 Seaborn 图中设置坐标轴标签，我们使用 `matplotlib` 库中的 `matplotlib.axes.Axes.set_ylabel()` 和 `matplotlib.axes.Axes.set_xlabel()` 函数。

语法：

`Axes.set_xlabel(self, xlabel, fontdict=None, labelpad=None, **kwargs)`

`Axes.set_ylabel(self, xlabel, fontdict=None, labelpad=None, **kwargs)`

参数：此方法接受以下参数。

*   `xlabel` : 此参数是标签文本。
*   `labelpad` : 此参数是从坐标轴边界框（包括刻度和刻度标签）开始的间距，单位为点。

返回值：此方法不返回任何值。

示例：在这个例子中，我们将分别使用 `matplotlib.axes.Axes.set_ylabel()` 和 `matplotlib.axes.Axes.set_xlabel()` 函数，并将标签名称作为参数传递以更改绘图的标签。

```python
# import seaborn
import seaborn as sns
sns.set_style("whitegrid")

# load data
tips = sns.load_dataset("tips")

# plot boxplot
gfg = sns.boxplot(x="day", y="total_bill", data=tips)

# This will add title to plot
gfg.set_title("GFG - GFG")

# This will add label to X-axis
gfg.set_xlabel("GFG X")

# This will add label to Y-axis
gfg.set_ylabel("GFG Y")
```

输出：

![](img/image_rsrc9PZ.jpg)

#### 设置坐标轴范围

用于更改范围的函数：

1.  `matplotlib.axes.Axes.set_xlim()` 函数：`matplotlib` 库的 axes 模块用于设置 X 轴视图范围。
2.  `matplotlib.axes.Axes.set_ylim()` 函数：`matplotlib` 库的 axes 模块用于设置 Y 轴视图范围。

语法：

`Axes.set_xlim(self, left=None, right=None, emit=True, auto=False, *, xmin=None, xmax=None)`

`Axes.set_ylim(self, bottom=None, top=None, emit=True, auto=False, *, ymin=None, ymax=None)`

参数：

*   `bottom`: 此参数是数据坐标中的下限 xlim/ylim。
*   `top`: 此参数是数据坐标中的上限 xlim/ylim。
*   `emit`: 此参数用于通知观察者范围更改。
*   `auto`: 此参数用于开启 X 轴/Y 轴的自动缩放。
*   `xmin`, `xmax`, `ymin`, `ymax`: 这些参数等同于 `bottom` 和 `top`，同时传递 `xmin`/`ymin` 和 `bottom` 或 `xmax`/`ymax` 和 `top` 是错误的。

返回值：`bottom`, `top`: 这返回数据坐标中的新 X 轴/Y 轴范围。

示例：

```python
# import packages
import matplotlib.pyplot as plt
import seaborn as sns

# create data
data = [3, 7, 9, 11, 12, 14, 15, 16, 18, 19, 20, 23, 25, 28]

# plot distplot
fig, ax = plt.subplots()
sns.distplot(data, ax=ax)

# change the limits of X-axis
ax.set_xlim(1, 70)
plt.show()
```

输出：

![](img/image_rsrc9R0.jpg)

#### 设置坐标轴标签和坐标轴范围

在这个特定的例子中，我们将借助 Python 库的合适所需函数，在单个代码中同时更改绘图的标签和范围。

```python
# import packages
import matplotlib.pyplot as plt
import seaborn as sns

# create data
data = [3, 7, 9, 11, 12, 14, 15, 16, 18, 19, 20, 23, 25, 28]

# plot distplot
fig, ax = plt.subplots()
sns.distplot(data, ax=ax)

# This will change the limits of the x-axis
ax.set_xlim(1, 70)

# This will add label to the X-axis
ax.set_xlabel("GFG X")

# This will add label to the Y-axis
ax.set_ylabel("GFG Y")

# This will add title to the plot
ax.set_title("GFG - GFG")
plt.show()
```

输出：

![](img/image_rsrc9R1.jpg)

### 如何在 Seaborn 中更改坐标轴范围？

`Seaborn` 是一个基于 `matplotlib` 的 Python 数据可视化库。它提供了一个高级接口，用于绘制美观且信息丰富的统计图形。`Axes` 类包含大多数图形元素：`Axis`、`Tick`、`Line2D`、`Text`、`Polygon` 等，并设置坐标系。`Axes` 模块中有两种方法可用于更改范围：

1.  `matplotlib.axes.Axes.set_xlim()`：`matplotlib` 库的 axes 模块用于设置 X 轴视图范围。
2.  `matplotlib.axes.Axes.set_ylim()`：`matplotlib` 库的 axes 模块用于设置 Y 轴视图范围。

语法：

`Axes.set_xlim(self, left=None, right=None, emit=True, auto=False, *, xmin=None, xmax=None)`

`Axes.set_ylim(self, bottom=None, top=None, emit=True, auto=False, *, ymin=None, ymax=None)`

参数：

*   `bottom`: 此参数是数据坐标中的下限 xlim/ylim。
*   `top`: 此参数是数据坐标中的上限 xlim/ylim。
*   `emit`: 此参数用于通知观察者范围更改。
*   `auto`: 此参数用于开启 X 轴/Y 轴的自动缩放。
*   `xmin`, `xmax`, `ymin`, `ymax`: 这些参数等同于 `bottom` 和 `top`，同时传递 `xmin`/`ymin` 和 `bottom` 或 `xmax`/`ymax` 和 `top` 是错误的。

返回值：

`bottom`, `top`: 这返回数据坐标中的新 X 轴/Y 轴范围。

示例 1：

```python
import seaborn as sns
import matplotlib.pyplot as plt

g = sns.barplot(x=["Asia", "Africa", "Antartica", "Europe"], y=[90, 30, 60, 10])
g.set_xticklabels(labels=["Asia", "Africa", "Antartica", "Europe"], rotation=30)
# Show the plot
plt.show()
```

输出：

![](img/image_rsrc9PV.jpg)



### Seaborn – 调色板

在本文中，我们将了解 `seaborn.color_palette()`，它可用于为绘图着色。使用调色板，我们可以生成不同颜色的点。在下面的示例中，我们可以看到调色板可以负责生成不同的颜色映射值。

**语法：** `seaborn.color_palette(palette=None, n_colors=None, desat=None)`

**参数：**

*   `palette`：调色板的名称，或为 `None` 以返回当前调色板。
*   `n_colors`：调色板中的颜色数量。
*   `desat`：每种颜色的去饱和度比例。

**返回值：** RGB 元组列表或 `matplotlib.colors.Colormap`

我们将对使用 `color_palette()` 的不同方式进行分类 −

*   定性调色板
*   顺序调色板
*   发散调色板

#### 定性调色板

当变量本质上是分类变量时，使用定性调色板，分配给每个组的颜色需要是不同的。变量的每个可能值在绘图中被分配来自定性调色板的一种颜色，如图所示。

![](img/image_rsrc9R3.jpg)

**示例：**

*   Python3

```python
from matplotlib import pyplot as plt
import seaborn as sns
current_palette = sns.color_palette()
sns.palplot(current_palette)
plt.show()
```

**输出：**

![](img/image_rsrc9R4.jpg)

#### 顺序调色板

在顺序调色板中，颜色从较浅到较深顺序移动。当分配给着色的变量是数值型或具有内在有序值时，可以使用顺序调色板来描绘，如图所示。

![](img/image_rsrc9R5.jpg)

**示例：**

*   Python3

```python
from matplotlib import pyplot as plt
import seaborn as sns
current_palette = sns.color_palette()
sns.palplot(sns.color_palette("Greys"))
plt.show()
```

**输出：**

![](img/image_rsrc9R6.jpg)

#### 发散调色板

当我们处理混合值（如正值和负值（低值和高值））时，发散调色板最适合可视化。

![](img/image_rsrc9R7.jpg)

**示例：**

*   Python3

```python
from matplotlib import pyplot as plt
import seaborn as sns
current_palette = sns.color_palette()
sns.palplot(sns.color_palette("terrain_r", 7))
plt.show()
```

**输出：**

![](img/image_rsrc9R8.jpg)

让我们通过一些示例来理解这一点：

##### 示例 1

在此示例中，我们使用了 `sns.color_palette()` 来构建颜色映射，并使用 `sns.palplot()` 来显示颜色映射中存在的颜色，属性为 "deep"。

*   Python3

```python
# 导入模块
import pandas as pd
import seaborn as sns
sns.palplot(sns.color_palette("deep", 10))
```

**输出：**

![](img/image_rsrc9R9.jpg)

调色板的可能值为：

‘Accent’, ‘Accent_r’, ‘Blues’, ‘Blues_r’, ‘BrBG’, ‘BrBG_r’, ‘BuGn’, ‘BuGn_r’, ‘BuPu’, ‘BuPu_r’, ‘CMRmap’, ‘CMRmap_r’, ‘Dark2’, ‘Dark2_r’, ‘GnBu’, ‘GnBu_r’, ‘Greens’, ‘Greens_r’, ‘Greys’, ‘Greys_r’, ‘OrRd’, ‘OrRd_r’, ‘Oranges’, ‘Oranges_r’, ‘PRGn’, ‘PRGn_r’, ‘Paired’, ‘Paired_r’, ‘Pastel1’, ‘Pastel1_r’, ‘Pastel2’, ‘Pastel2_r’, ‘PiYG’, ‘PiYG_r’, ‘PuBu’, ‘PuBuGn’, ‘PuBuGn_r’, ‘PuBu_r’, ‘PuOr’, ‘PuOr_r’, ‘PuRd’, ‘PuRd_r’, ‘Purples’, ‘Purples_r’, ‘RdBu’, ‘RdBu_r’, ‘RdGy’, ‘RdGy_r’, ‘RdPu’, ‘RdPu_r’, ‘RdYlBu’, ‘RdYlBu_r’, ‘RdYlGn’, ‘RdYlGn_r’, ‘Reds’, ‘Reds_r’, ‘Set1’, ‘Set1_r’, ‘Set2’, ‘Set2_r’, ‘Set3’, ‘Set3_r’, ‘Spectral’, ‘Spectral_r’, ‘Wistia’, ‘Wistia_r’, ‘YlGn’, ‘YlGnBu’, ‘YlGnBu_r’, ‘YlGn_r’, ‘YlOrBr’, ‘YlOrBr_r’, ‘YlOrRd’, ‘YlOrRd_r’, ‘afmhot’, ‘afmhot_r’, ‘autumn’, ‘autumn_r’, ‘binary’, ‘binary_r’, ‘bone’, ‘bone_r’, ‘brg’, ‘brg_r’, ‘bwr’, ‘bwr_r’, ‘cividis’, ‘cividis_r’, ‘cool’, ‘cool_r’, ‘coolwarm’, ‘coolwarm_r’, ‘copper’, ‘copper_r’, ‘cubehelix’, ‘cubehelix_r’, ‘flag’, ‘flag_r’, ‘gist_earth’, ‘gist_earth_r’, ‘gist_gray’, ‘gist_gray_r’, ‘gist_heat’, ‘gist_heat_r’, ‘gist_ncar’, ‘gist_ncar_r’, ‘gist_rainbow’, ‘gist_rainbow_r’, ‘gist_stern’, ‘gist_stern_r’, ‘gist_yarg’, ‘gist_yarg_r’, ‘gnuplot’, ‘gnuplot2’, ‘gnuplot2_r’, ‘gnuplot_r’, ‘gray’, ‘gray_r’, ‘hot’, ‘hot_r’, ‘hsv’, ‘hsv_r’, ‘icefire’, ‘icefire_r’, ‘inferno’, ‘inferno_r’, ‘jet’, ‘jet_r’, ‘magma’, ‘magma_r’, ‘mako’, ‘mako_r’, ‘nipy_spectral’, ‘nipy_spectral_r’, ‘ocean’, ‘ocean_r’, ‘pink’, ‘pink_r’, ‘plasma’, ‘plasma_r’, ‘prism’, ‘prism_r’, ‘rainbow’, ‘rainbow_r’, ‘rocket’, ‘rocket_r’, ‘seismic’, ‘seismic_r’, ‘spring’, ‘spring_r’, ‘summer’, ‘summer_r’, ‘tab10’, ‘tab10_r’, ‘tab20’, ‘tab20_r’, ‘tab20b’, ‘tab20b_r’, ‘tab20c’, ‘tab20c_r’, ‘terrain’, ‘terrain_r’, ‘turbo’, ‘turbo_r’, ‘twilight’, ‘twilight_r’, ‘twilight_shifted’, ‘twilight_shifted_r’, ‘viridis’, ‘viridis_r’, ‘vlag’, ‘vlag_r’, ‘winter’, ‘winter_r’

##### 示例 2

在此示例中，我们使用了 `sns.color_palette()` 来构建颜色映射，并使用 `sns.palplot()` 来显示颜色映射中存在的颜色，属性为 "muted"。

*   Python3

```python
import pandas as pd
import seaborn as sns
sns.palplot(sns.color_palette("muted", 10))
```

**输出：**

![](img/image_rsrc9RA.jpg)

##### 示例 3

在此示例中，我们使用了 `sns.color_palette()` 来构建颜色映射，并使用 `sns.palplot()` 来显示颜色映射中存在的颜色，属性为 "bright"。

*   Python3

```python
import pandas as pd
import seaborn as sns
sns.palplot(sns.color_palette("bright", 10))
```

**输出：**

![](img/image_rsrc9RB.jpg)

##### 示例 4

在此示例中，我们使用了 `sns.color_palette()` 来构建颜色映射，并使用 `sns.palplot()` 来显示颜色映射中存在的颜色，属性为 "dark"。

*   Python3

```python
import pandas as pd
import seaborn as sns
sns.palplot(sns.color_palette("dark", 10))
```

**输出：**

![](img/image_rsrc9RC.jpg)

##### 示例 5

在此示例中，我们使用了 `sns.color_palette()` 来构建颜色映射，并使用 `sns.palplot()` 来显示颜色映射中存在的颜色，属性为 "BuGn_r"。

*   Python3

```python
import pandas as pd
import seaborn as sns
sns.palplot(sns.color_palette("BuGn_r", 10))
```

**输出：**

![](img/image_rsrc9RD.jpg)

##### 示例 6

在此示例中，创建一个自定义调色板并将其设置为当前调色板。

*   Python3

```python
import pandas as pd
import seaborn as sns
color = ["green", "White", "Red", "Yellow", "Green", "Grey"]
sns.set_palette(color)
sns.palplot(sns.color_palette())
```

**输出：**

![](img/image_rsrc9RE.jpg)

## Seaborn | 样式与颜色

Seaborn 是 Python 中的一个统计绘图库。它拥有美观的默认样式。本文介绍在 seaborn 中为不同类型的绘图设置样式的方法。

### Seaborn 图形样式

这会影响诸如轴的颜色、是否默认启用网格以及其他美学元素等。

设置样式主题的方法如下：

*   white
*   dark
*   whitegrid
*   darkgrid
*   ticks

#### 将背景设置为白色

借助 `countplot` 和 seaborn 中默认存在的数据集来设置样式。`load_dataset()` 函数用于加载数据集。`set_style()` 函数用于设置绘图样式。

*   Python3

```python
import seaborn as sns
import matplotlib.pyplot as plt
# 加载 seaborn 中默认存在的 tips 数据集
tips = sns.load_dataset('tips')
sns.set_style('white')
# 创建一个计数图
sns.countplot(x='sex', data=tips)
```

**输出：**

![](img/image_rsrc9RF.jpg)

#### 将背景设置为 ticks

通过设置 `set_style('ticks')`，刻度线会出现在绘图的侧面。`palette` 属性用于设置条形图的颜色。它有助于区分数据块。

*   Python3

```python
import seaborn as sns
import matplotlib.pyplot as plt
tips = sns.load_dataset('tips')
sns.set_style('ticks')
sns.countplot(x='sex', data=tips, palette='deep')
```

**输出：**

![](img/image_rsrc9RG.jpg)

#### 将背景设置为 darkgrid



### Seaborn 样式与上下文设置

#### Darkgrid 样式

设置 `set_style('darkgrid')` 后，图表两侧会出现 Darkgrid 网格。`palette` 属性用于设置条形图的颜色，有助于区分不同的数据块。

```python
import seaborn as sns
import matplotlib.pyplot as plt

# load the tips dataset present by default in seaborn
tips = sns.load_dataset('tips')
sns.set_style('darkgrid')

# make a countplot
sns.countplot(x='sex', data=tips)
```

输出：

![](img/image_rsrc9RH.jpg)

#### Whitegrid 样式

设置 `set_style('whitegrid')` 后，图表两侧会出现 Whitegrid 网格。`palette` 属性用于设置条形图的颜色，有助于区分不同的数据块。

```python
import seaborn as sns
import matplotlib.pyplot as plt

# load the tips dataset present by default in seaborn
tips = sns.load_dataset('tips')
sns.set_style('whitegrid')

# make a countplot
sns.countplot(x='sex', data=tips)
```

输出：

![](img/image_rsrc9RJ.jpg)

#### 移除坐标轴边框

`despine()` 函数默认移除图表右侧和上方的边框。`sns.despine(left=True)` 可以移除左侧的边框。

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.countplot(x='sex', data=tips)
sns.despine()
```

输出：

![](img/image_rsrc9RK.jpg)

#### 尺寸与宽高比

##### 非网格图

`figure()` 是 matplotlib 用于绘制图形的函数。`figsize` 用于设置图形的尺寸。

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
plt.figure(figsize=(12, 3))
sns.countplot(x='sex', data=tips)
```

输出：

![](img/image_rsrc9RM.jpg)

##### 网格图

此示例展示了数据集中 `tips` 与 `total_bill` 的回归图。`lmplot` 代表线性模型图，用于创建回归图。`x='total_bill'` 设置 x 轴为 `total_bill`，`y='tip'` 设置 y 轴为 `tips`，`size=2` 用于设置图表的高度，`aspect` 用于在保持高度不变的情况下设置宽度。

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.lmplot(x='total_bill', y='tip', size=2, aspect=4, data=tips)
```

输出：

![](img/image_rsrc9RN.jpg)

#### 缩放与上下文

`set_context()` 允许我们覆盖默认参数。这会影响标签、线条和图表其他元素的大小，但不影响整体样式。

上下文选项包括：

*   `poster`
*   `paper`
*   `notebook`
*   `talk`

##### 示例 1：使用 poster

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.set_context('poster', font_scale=2)
sns.countplot(x='sex', data=tips, palette='coolwarm')
```

输出：

![](img/image_rsrc9RP.jpg)

##### 示例 2：使用 paper

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.set_context('paper', font_scale=2)
sns.countplot(x='sex', data=tips, palette='coolwarm')
```

输出：

![](img/image_rsrc9RR.jpg)

##### 示例 3：使用 notebook

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.set_context('notebook', font_scale=2)
sns.countplot(x='sex', data=tips, palette='coolwarm')
```

输出：

![](img/image_rsrc9RS.jpg)

##### 示例 4：使用 talk

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset('tips')
sns.set_context('talk', font_scale=2)
sns.countplot(x='sex', data=tips, palette='coolwarm')
```

输出：

![](img/image_rsrc9RT.jpg)

# 结语

本书献给那些每天花时间给我写信的读者。每天早上，我都会收到各种各样的邮件——有些是请求，有些是抱怨，还有极少数只是简单地说声谢谢。所有这些邮件都鼓励并挑战着我作为一名作者——去更好地完善我的书和我自己。

谢谢！
