
![](img/cover.png)

# 使用 Python 和 JavaScript 进行 Web 数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 书籍可用于教育、商业或销售推广用途。大多数书名也提供在线版本（[`oreilly.com`](http://oreilly.com/)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：Michelle Smith
*   开发编辑：Shira Evans
*   制作编辑：Greg Hyman
*   内页设计师：David Futato
*   封面设计师：Karen Montgomery
*   插画师：Kate Dullea
*   2016 年 7 月：第一版
*   2022 年 12 月：第二版

# 早期发布修订历史

*   2021-09-29：首次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098111878`](http://oreilly.com/catalog/errata.csp?isbn=9781098111878)。

O’Reilly 标志是 O’Reilly Media, Inc.的注册商标。*使用 Python 和 JavaScript 进行 Web 数据可视化*、封面图片及相关商业外观是 O’Reilly Media, Inc.的商标。

虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书内容而造成的任何损害。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-11180-9

# 第 1 章 使用 Matplotlib 可视化数据

作为一名数据可视化专家，掌握数据的最佳方式之一是通过交互式可视化，利用各种图表和绘图来总结和优化数据集。传统上，这一探索阶段的成果会以静态图表呈现，但越来越多地被用于构建更具吸引力的交互式 Web 图表，例如您可能见过的酷炫 D3 可视化效果（我们将在[后续链接]中构建其中一个）。

Python 的 Matplotlib 及其扩展库（如专注于统计的 Seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可通过 IPython（Qt 和 Notebook 版本）进行交互使用，提供了一种非常强大且直观的方式来发现数据中的有趣细节。本章将介绍 Matplotlib 及其优秀扩展库之一——Seaborn。

## Pyplot 与面向对象的 Matplotlib

Matplotlib 有时可能令人困惑，尤其是当您随意浏览在线示例时。主要复杂因素在于创建图表有两种主要方式，它们足够相似容易混淆，但又差异显著，导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的`pyplot`模块交互。第二种面向对象的方法使用更熟悉的图形和坐标轴类概念，提供编程替代方案。我将在后续章节中阐明它们的区别，但作为粗略的经验法则，如果您正在交互式地处理单个图表，`pyplot`的全局状态是一个便捷的快捷方式。对于所有其他场合，使用面向对象方法显式声明图形和坐标轴更为合理。

### 启动交互式会话

我们将使用[Jupyter notebook](http://jupyter.org)进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后您可以在 IPython 会话中使用[Matplotlib 魔法命令](http://bit.ly/1UAH8on)之一来启用交互式 Matplotlib。单独使用`%matplotlib`将使用默认 GUI 后端创建绘图窗口，但您可以直接指定后端。以下命令应在标准和 Qt 控制台 IPython 中工作：^(1)

```
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，可以使用`inline`指令。请注意，使用内联绘图时，创建后无法修改，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论您是交互式使用 Matplotlib 还是在 Python 程序中使用，都会使用类似的导入：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

#### 注意

您会发现许多 Matplotlib 示例使用`pylab`。Pylab 是一个便捷模块，将`matplotlib.pyplot`（用于绘图）和 NumPy 批量导入到单个命名空间中。Pylab 现在基本已弃用，即使没有弃用，我仍然建议避免使用此命名空间，而是显式合并导入`pyplot`和`numpy`。

虽然 NumPy 和 Pandas 不是必需的，但 Matplotlib 设计为与它们良好协作，处理 NumPy `array`，并关联处理 Pandas `Series`。

创建内联绘图的能力是享受与 Matplotlib 交互的关键，我们通过以下“魔法”^(2)指令在 IPython 中实现：

```
In [0]: %matplotlib inline
```

您的 Matplotlib 绘图现在将插入到 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebook 中，绘图会合并到活动单元格中。

### 修改绘图

在内联模式下，运行 IPython 单元格或（多行）输入后，绘图上下文会被刷新。这意味着您无法使用`gcf`（获取当前图形）方法修改先前单元格或输入中的绘图，而必须在新的输入/单元格中重复所有绘图命令并添加任何修改。

#### 使用 Pyplot 全局状态进行交互式绘图

`pyplot`模块提供了一个可以交互操作的全局状态。^(3) 这旨在用于交互式数据探索，当您创建简单绘图（通常包含单个图形）时效果最佳。`pyplot`很方便，您会看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们很快会看到）就显得尤为重要。在演示全局绘图的使用之前，让我们借助 Panda 有用的`period_range`方法创建一些随机数据来显示：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') 
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

创建一个包含 200 个日（`d`）元素的 Pandas `datetime`索引，从当前时间（`datetime.now()`）开始。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

将`datetime`索引转换为 Python `datetimes`。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

创建三个 200 元素的随机数组，沿 0 轴求和。

我们现在有一个包含 200 个时间槽的 y 轴和三个用于互补 x 值的随机数组。它们作为单独的参数提供给`(line)plot`方法：

```
plt.plot(x, y)
```

这给出了如图 1-1 所示的图表，虽然不算特别鼓舞人心。请注意 Matplotlib 如何自然地处理多维 NumPy 线数组。

![dvpj 1001](img/dvpj_1001.png)

##### 图 1-1. 默认线图



尽管普遍认为 Matplotlib 的默认设置并不理想，但其优势之一在于你可以进行大量的自定义配置。正因如此，才涌现出一个丰富的图表库生态系统，它们在 Matplotlib 的基础上提供了更好的默认设置、更吸引人的配色方案等。让我们通过使用原生 Matplotlib 来调整默认图表，看看这些自定义配置的实际效果。

## 配置 Matplotlib

Matplotlib 提供了广泛的[配置选项](http://bit.ly/1ZWSMKA)，这些选项可以在 [`matplotlibrc` 文件](http://bit.ly/1UTaxJ1)中指定，也可以通过类似字典的 `rcParams` 变量动态设置。这里我们更改绘图线条的宽度和默认颜色：

```python
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

你可以在[官方网站](http://bit.ly/21r1YHF)找到一个 `matplotlibrc` 文件的示例。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

### 设置图形大小

如果你的图表默认可读性不佳或宽高比不理想，你可能需要更改其大小。默认情况下，Matplotlib 使用英寸作为绘图尺寸单位。考虑到 Matplotlib 可以保存到多种后端（通常是基于矢量图形的），这是合理的。这里我们使用 `pyplot` 将图形大小设置为八乘四英寸，分别使用 `rcParams` 和 `gcf`：

```python
# set figure size to 8 by 4 inches
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

### 使用点而非像素

Matplotlib 使用点（points）而非像素（pixels）来度量其图形的大小。这是印刷质量出版物公认的度量标准，而 Matplotlib 正是用来生成出版级图像的。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整此值。这个数值越高，图像质量越好。对于在 IPython 会话中交互式显示的内联图形，分辨率通常是用于生成绘图的后端引擎（例如 Qt、WXAgg、tkinter）的产物。有关后端的解释，请参见[此处](https://matplotlib.org/stable/tutorials/introductory/usage.html#backend)。

### 标签和图例

图 1-1 除了其他内容外，还需要告诉我们这些线条代表什么。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它也是高度可配置的。为我们的三条线添加标签涉及一点间接操作，因为 `plot` 方法只接受一个标签，并将其应用于生成的所有线条。有用的是，plot 命令会返回所有创建的 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

```python
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

[`legend`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.legend.html) 方法可以设置标签、建议图例框的位置，并配置许多其他内容：

```python
plt.legend(plots, ('foo', 'bar', 'baz'), 
           loc='best', 
           framealpha=0.5, 
           prop={'size':'small', 'family':'monospace'}) 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO2-1)

为我们的三个绘图设置标签。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO2-2)

使用 `best` 位置应能避免遮挡线条。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO2-3)

设置图例的透明度。

![4](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO2-4)

这里我们调整图例的字体属性。^(4)

### 标题和坐标轴标签

添加标题和坐标轴标签非常简单：

```python
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 `figtext` 方法添加一些文本：^(5)

```python
plt.figtext(0.995, 0.01, 
            u'© Acme designs 2021',
            ha='right', va='bottom') 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

文本相对于图形大小的位置。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

水平（`ha`）和垂直（`va`）对齐方式。

完整代码见示例 1-1，生成的图表见图 1-2。

#### 示例 1-1\. 自定义折线图

```python
plots = plt.plot(x, y)
plt.legend(plots, ('foo', 'bar', 'baz'), loc='best,
                    framealpha=0.25,
                    prop={'size':'small', 'family':'monospace'})
plt.gcf().set_size_inches(8, 4)
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
plt.grid(True) 
plt.figtext(0.995, 0.01, u'\u00a9 Acme Designs 2021',
ha='right', va='bottom')
plt.tight_layout() 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO4-1)

这将为图形添加一个点状网格，标记坐标轴刻度。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

[`tight_layout` 方法](http://bit.ly/1Qc75KX)应能确保你所有的绘图元素都在图形框内。否则，你可能会发现刻度标签或图例被截断。

![dvpj 1002](img/dvpj_1002.png)

##### 图 1-2\. 自定义折线图

我们在示例 1-1 中使用了 `tight_layout` 方法，以防止绘图元素被遮挡或截断。已知 `tight_layout` 在某些系统上（特别是 OS X）会引起问题。如果你遇到任何问题，这个[问题讨论串](https://github.com/matplotlib/matplotlib/issues/1852)可能会有所帮助。目前，最好的建议是在当前图形上使用 `set_tight_layout` 方法：

```python
plt.gcf().set_tight_layout(True)
```

### 保存你的图表

Matplotlib 的一个亮点在于保存你的绘图，它提供了多种输出格式。^(6) 可用的格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。

保存操作非常简单：

```python
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 `format="svg"` 显式设置格式，但 Matplotlib 能识别 *.svg* 后缀。为避免标签被截断，请使用 `tight_layout` 方法。^(7)

## 图形与面向对象的 Matplotlib

如上所示，交互式地操作 Pyplot 的全局状态对于快速数据草图和单图工作来说效果很好。但是，如果你想对图表有更多控制，Matplotlib 的 `figure` 和 `axes` 面向对象编程（OOP）方法是可行之道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的 Matplotlib，我们处理的是一个 `figure`（图形），你可以将其视为一个绘图区域，其中嵌入了一个或多个 `axes`（坐标轴，或称为绘图）。`figure` 和 `axes` 都有可以独立指定的属性。从这个意义上说，前面讨论的交互式 `pyplot` 路径是在全局图形的单个坐标轴上进行绘图。

我们可以使用 Pyplot 的 `figure` 方法创建一个图形：

```python
fig = plt.figure(
          figsize=(8, 4), # figure size in inches
          dpi=200, # dots per inch
          tight_layout=True, # fit axes, labels, etc. to canvas
          linewidth=1, edgecolor='r' # 1 pixel wide, red border
          )
```



如你所见，图形（figure）与全局 `pyplot` 模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即，使用 `fig.text()` 而非 `plt.fig_text()`）。每个 `figure` 可以包含多个坐标轴（axes），每个坐标轴都类似于单一的全局绘图状态，但其显著优势在于一个图形上可以存在多个坐标轴，每个坐标轴都具有独立的属性。

### 坐标轴与子图

`figure.add_axes` 方法允许精确控制坐标轴在图形中的位置（例如，使你能够将一个较小的绘图嵌入主图中）。绘图元素的定位使用 0 → 1 的坐标系，其中 1 代表图形的宽度或高度。你可以使用一个包含四个元素的列表或元组来指定位置，以设置左下角和右上角的边界 [bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]：

```
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

示例 1-2 展示了使用我们的随机测试数据，将较小的坐标轴插入较大坐标轴所需的代码。结果如 图 1-3 所示。

#### 示例 1-2. 使用 figure.axes 插入绘图

```
fig = plt.figure(figsize=(8,4))
# --- 主坐标轴
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- 插入的坐标轴
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' 代表绿色
ax.set_xticks([]); 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

这选择了我们随机 NumPy y 数据的第一列。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

移除了我们嵌入绘图中的 x 轴刻度和标签。

![dvpj 1003](img/dvpj_1003.png)

##### 图 1-3. 使用 figure.add_axes 插入的绘图

尽管 `add_axes` 为我们微调图表外观提供了很大的空间，但大多数时候，Matplotlib 的内置网格布局系统让事情变得简单得多。^(8) 最简单的选项是使用 `figure.subplots`，它允许你指定等大小绘图的行-列布局。如果你想要一个包含不同大小绘图的网格，`gridspec` 模块是你的首选。

不带参数调用 `subplots` 会返回一个带有单个坐标轴的图形。这在用法上最接近使用 Pyplot 状态机。示例 1-3 展示了与 示例 1-1 中 `pyplot` 演示等效的图形和坐标轴，生成了 图 1-2 中的图表。注意对 `figure` 和 `axes` 使用的“设置器”方法。

#### 示例 1-3. 使用单个图形和坐标轴绘图

```
figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best', framealpha=0.25,
prop={'size':'small', 'family':'monospace'})
ax.set_title('Random trends')
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
ax.grid(True)
figure.text(0.995, 0.01, u'\u00a9 Acme Designs 2021',
ha='right', va='bottom')
figure.tight_layout()
```

调用 `subplots` 并指定行数 (`nrows`) 和列数 (`ncols`) 的参数（如 示例 1-4 所示）允许多个绘图放置在网格布局中（结果见 图 1-4）。`subplots` 的调用返回图形和一个按行-列顺序排列的坐标轴数组。在示例中，我们指定了一列，因此 `axes` 是一个包含三个堆叠坐标轴的单一数组。我们利用 Python 方便的 `zip` 方法生成三个包含线条数据的字典。[`zip`](https://docs.python.org/3.3/library/functions.html#zip) 接受长度为 *n* 的列表或元组，并返回 *n* 个列表，通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在 `for` 循环中，我们使用 `enumerate` 提供一个索引 `i`，我们用它按行选择一个坐标轴，并使用我们打包好的 `labelled_data` 来提供绘图属性。

注意 `subplots` 调用中指定的共享 x 轴和 y 轴。这使得三个图表的比较变得容易，特别是在现在已归一化的 y 轴上。为了避免冗余的 x 标签，我们只在最后一行调用 `set_xlabel`，使用了 Python 方便的负索引。

#### 示例 1-4. 使用子图

```
fig, axes = plt.subplots(
                    nrows=3, ncols=1, 
                    sharex=True, sharey=True, 
                    figsize=(8, 8))
labelled_data = zip(y.transpose(), 
                    ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('Three Random Trends', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('Cum. sum')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
axes[-1].set_xlabel('Date') 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO6-1)

指定一个三行一列的子图网格。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO6-2)

我们希望共享 x 轴和 y 轴，自动调整限制以便于比较。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO6-3)

将 y 转换为行-列格式，并将线条数据、标签和线条颜色打包在一起。

![4](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

为共享的 x 轴中的最后一个添加标签。

既然我们已经介绍了 IPython 和 Matplotlib 交互的两种方式——使用全局状态（通过 `plt` 访问）和面向对象的 API，让我们来看一些你将用于探索数据集的常见图表类型。

![dvpj 1004](img/dvpj_1004.png)

##### 图 1-4. 三个子图

## 图表类型

除了刚刚演示的折线图，Matplotlib 还提供了多种图表类型。我现在将演示一些在探索性数据可视化中常用的图表。

### 柱状图

简单的柱状图是许多可视化数据探索的支柱。与大多数 Matplotlib 图表一样，它有相当多的自定义选项。我们现在将介绍几个变体，让你了解其要点。

示例 1-5 中的代码生成了 图 1-5 中的柱状图。注意你必须指定自己的柱子和标签位置。这种灵活性深受 Matplotlib 核心用户的喜爱，而且相当容易掌握。尽管如此，这可能会变得乏味。在这里编写一些辅助方法是微不足道的，而且有许多库封装了 Matplotlib，使事情变得更加用户友好。正如我们将在 第 2 章 中看到的，Pandas 内置的基于 Matplotlib 的绘图使用起来要简单得多。

#### 示例 1-5. 一个简单的柱状图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data =   [3, 6, 10, 4]

bar_width = 0.5
xlocations = np.array(range(len(foo_data))) + bar_width 
plt.bar(xlocations, foo_data, width=bar_width)
plt.yticks(range(0, 12))
plt.xticks(xlocations, labels) 
plt.title("Prizes won by Fooland")
plt.gca().get_xaxis().tick_bottom()
plt.gca().get_yaxis().tick_left()
plt.gcf().set_size_inches((8, 4))
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO7-1)

这里我们创建了中间的柱子位置，相隔两个 `bar_width`。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO7-2)

这将刻度标签放置在柱子的中间。

![dvpj 1005](img/dvpj_1005.png)

##### 图 1-5. 一个简单的柱状图



多组条形图尤其有用。在示例 1-6 中，我们添加了更多国家数据（一个虚构的 Barland），并使用`subplots`方法生成分组条形图（参见图 1-6）。我们再次手动指定条形位置，添加了两组条形——这次使用`ax.bar`。请注意，我们坐标轴的 x 轴限制会自动以 0.5 为增量进行合理调整：

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

如果自动缩放无法达到预期效果，请使用相应的设置方法（本例中为`set_xlim`）。

#### 示例 1-6\. 创建分组条形图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4 
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland') 
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')
#--- ticks, labels, grids, and title
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2) 
fig.savefig('mpl_barchart_multi.png', dpi=200) 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO8-1)

对于宽度为`1`的两组条形，此条形宽度提供了 0.1 的条形间距。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib 支持标准 HTML 颜色，接受十六进制值或颜色名称。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

我们使用`pad`参数来指定图形周围的间距，该间距是字体大小的分数。

![4](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

这将以每英寸 200 点的高分辨率保存图形。

![dvpj 1006](img/dvpj_1006.png)

##### 图 1-6\. 分组条形图

使用水平条形通常很有用，特别是当条形数量很多和/或使用刻度标签时，这些标签如果放在同一行可能会相互重叠。将图 1-6 侧转很容易，只需将`bar`方法替换为其水平对应方法`barh`，并交换坐标轴标签和限制即可（参见图 1-7）。

#### 示例 1-7\. 将示例 1-6 转换为水平条形

```
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') 
ax.barh(ylocs, bar_data, bar_width, color='perpu', label='Barland')
# --- labels, grids and title, then save
ax.set_xticks(range(12)) 
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# ...
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO9-1)

要创建水平条形图，我们使用`barh`代替`bar`。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

水平图表需要交换水平轴和垂直轴。

![dvpj 1007](img/dvpj_1007.png)

##### 图 1-7\. 将条形侧转

在 Matplotlib 中实现堆叠条形很容易。^(9)示例 1-8 将图 1-6 转换为堆叠形式；图 1-8 显示了结果。诀窍是使用`bar`的`bottom`参数，将升起的条形底部设置为前一组的顶部。

#### 示例 1-8\. 将示例 1-6 转换为堆叠条形

```
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc', 
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='perpu',    
       label='Barland', bottom=foo_data)
# --- labels, grids and title, then save
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
# ...
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO10-1)

`foo_data`和`bar_data`条形组共享相同的 x 位置。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO10-2)

`bar_data`组的底部是`foo_data`的顶部，从而形成堆叠条形。

![dvpj 1008](img/dvpj_1008.png)

##### 图 1-8\. 堆叠条形图

### 散点图

另一种有用的图表是散点图，它接受二维点数组，并提供点大小、颜色等选项。

示例 1-9 展示了一个快速散点图的代码，使用 Matplotlib 自动缩放 x 和 y 轴限制。我们通过添加正态分布的随机数（标准差为 10）来创建一条带噪声的线。图 1-9 显示了生成的图表。

#### 示例 1-9\. 一个简单的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient 
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) 

fig.suptitle('A Simple Scatterplot')
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO11-1)

`randn`生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后添加一个依赖于 x 的值。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

大小相等的 x 和 y 数组提供了点坐标。

![dvpj 1009](img/dvpj_1009.png)

##### 图 1-9\. 一个简单的散点图

我们可以通过传递一个标记大小数组和颜色索引到当前默认颜色映射表来调整单个点的大小和颜色。需要注意的一点，可能会令人困惑的是，我们指定的是标记边界框的面积，而不是圆的直径。这意味着如果我们想让点的直径加倍，必须将大小增加四倍。^(10)在示例 1-10 中，我们为简单的散点图添加了大小和颜色信息，生成了图 1-10。

#### 示例 1-10\. 调整点大小和颜色

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) 
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 
ax.scatter(x, y, s=size, c=colors, alpha=0.5) 
fig.suptitle('Scatterplot with Color and Size Specified')
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO12-1)

这为默认颜色映射表生成了 100 个介于 0 和 1 之间的随机颜色值。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

我们使用幂运算符`**`对 2 到 10 之间的值（我们标记的宽度范围）进行平方。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

我们使用`alpha`参数使我们的标记半透明。

![dvpj 1010](img/dvpj_1010.png)

##### 图 1-10\. 调整点大小和颜色

#### Matplotlib 颜色映射表

Matplotlib 拥有种类繁多的颜色映射表，选择合适的颜色映射表可以显著提高可视化质量。详情请参阅[颜色映射表文档](https://matplotlib.org/stable/tutorials/colors/colormaps.html)。

##### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中是我们散点图的 x 和 y 坐标。这条线本质上是穿过图表点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 和 NumPy 交互的好方法。



在示例 1-11 中，我们使用了 NumPy 非常有用的`polyfit`函数，为 x 和 y 数组定义的点生成最佳拟合线的梯度和常数。然后，我们将这条线绘制在与散点图相同的坐标轴上（参见图 1-11）。

###### 示例 1-11. 带回归线的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y ,1) 
ax.plot(x, m*x + c) 
fig.suptitle('Scatterplot With Regression-line')
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO13-1)

我们使用 NumPy 的一维`polyfit`函数，为穿过我们随机点的最佳拟合线获取线梯度（`m`）和常数（`c`）。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

使用梯度和常数在散点图的坐标轴上绘制一条线（`y` = `mx` + `c`）。

![dvpj 1011](img/dvpj_1011.png)

###### 图 1-11. 带回归线的散点图

在进行线性回归时，绘制置信区间通常是一个好主意。这可以基于点的数量和分布，给出线拟合可靠性的概念。置信区间可以通过 Matplotlib 和 NumPy 实现，但有点麻烦。幸运的是，有一个建立在 Matplotlib 之上的库，它拥有用于统计分析和数据可视化的额外专用功能，并且在许多人看来，其外观比 Matplotlib 的默认设置要好得多。这个库就是 Seaborn，我们现在将快速了解一下。

#### Seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中^(11)，并且对我们数据可视化者来说同样重要的是，它们能与 Pandas 良好协作：

*   [*Bokeh*](http://bokeh.pydata.org/en/latest/) 是一个交互式可视化库，以 Web 为中心，生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。这是一项伟大的成就，其设计理念与 D3 类似。^(12)

但是，对于那种为了感受数据并建议可视化方案所必需的交互式、探索性数据可视化，我推荐[Seaborn](http://stanford.edu/~mwaskom/software/seaborn/index.html)。Seaborn 通过一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、Pandas 以及 Scipy 和[Statsmodels](http://statsmodels.sourceforge.net/stable/)中的统计例程良好协作。

Seaborn 的优点之一是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 的丰富工具来调整图表。从这个意义上说，它不是 Matplotlib 及相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 Seaborn，只需扩展你的标准 Matplotlib 导入即可：

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了多种绘图样式，可以通过调用`use`方法并传入样式键来调用。让我们将当前样式设置为 Seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以在这里查看所有可用的样式及其视觉效果[here](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)。

Seaborn 的许多函数设计为接受 Pandas 的`DataFrame`，允许你指定，例如，描述二维散点的列值。让我们使用示例 1-9 中现有的 x 和 y 数组来创建一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些`data`，其中包含 x（`'dummy_x'`）和 y（`'dummy_y'`）值的列。示例 1-12 演示了使用 Seaborn 专用的线性回归图`lmplot`，它生成了图 1-12 中的图表。请注意，对于某些 Seaborn 图，要调整图形大小，我们需要传递以英寸为单位的尺寸（高度）和宽高比（宽度/高度）。另请注意，Seaborn 共享`pyplot`的全局上下文。

###### 示例 1-12. 使用 Seaborn 的线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

`x`和`y`参数指定了`DataFrame`数据的列名，这些列名定义了绘图点的坐标。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

要设置图形大小，我们提供以英寸为单位的高度和宽高比（宽度/高度）。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

Seaborn 共享`pyplot`全局上下文，允许你像保存 Matplotlib 图表一样保存其图表。

![dvpj 1012](img/dvpj_1012.png)

###### 图 1-12. 使用 Seaborn 的线性回归图

正如你对一个强调图表美观性的库所期望的那样，Seaborn 允许大量的视觉自定义。让我们对图 1-12 的外观进行一些更改，并将置信区间调整为 68%的[标准误差](https://en.wikipedia.org/wiki/Standard_error)估计（结果参见图 1-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

提供散点图组件的关键字参数，将点的颜色设置为石板灰。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

提供线图组件的关键字参数，设置线宽和样式。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

使用 Matplotlib 标记代码`D`将绘图标记设置为菱形。

![4](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

我们将置信区间设置为 68%，即标准误差估计值。

![dvpj 1013](img/dvpj_1013.png)

###### 图 1-13. 自定义 Seaborn 散点图

Seaborn 提供了许多超出 Matplotlib 基本功能集的有用图表。让我们看看其中一个最有趣的，使用 Seaborn 的`FacetGrid`来绘制多维数据的反射。

### FacetGrids

通常被称为“网格”或“格子”绘图，在数据集的不同子集上绘制同一图表的多个实例的能力，是获得数据鸟瞰图的好方法。大量信息可以在一个图表中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 推广的[小多图](https://en.wikipedia.org/wiki/Small_multiple)有关。

`FacetGrid`要求数据采用 Pandas `DataFrame`的形式（参见[待添加链接]），并采用 ggplot 的创建者 Hadley Whickam 所称的“整洁”形式，这意味着`DataFrame`中的每一列应该是一个变量，每一行是一个观测值。



让我们使用 `Tips`（Seaborn 的一个测试数据集）^(13) 来展示 `FacetGrid` 的实际应用。`Tips` 是一个小型数据集，展示了小费在不同维度（如星期几或顾客是否吸烟）上的分布情况。首先，我们使用 `load_dataset` 方法将 `Tips` 数据集加载到 Pandas 的 `DataFrame` 中：

```
In [0]: tips = sns.load_dataset('tips')
Out[0]:
     total_bill   tip     sex smoker   day    time  size
0         16.99  1.01  Female     No   Sun  Dinner     2
1         10.34  1.66    Male     No   Sun  Dinner     3
2         21.01  3.50    Male     No   Sun  Dinner     3
3         23.68  3.31    Male     No   Sun  Dinner     2
...
```

要创建一个 `FacetGrid`，我们需要指定 `tips` `DataFrame` 和一个感兴趣的列，例如顾客的吸烟状态。这一列将用于创建我们的绘图分组；在本例中，即 `'smoker=Yes'` 和 `'smoker=No'`。然后，我们使用网格的 `map` 方法来创建多个散点图，展示小费金额与总账单之间的关系。

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map` 接受一个绘图类（本例中为 `scatter`）和两个（`tips`）散点图所需的维度。

这将生成如图 1-14 所示的两个散点图，每个吸烟状态一个，展示了小费与总账单的相关性。

![dvpj 1014](img/dvpj_1014.png)

##### 图 1-14. 使用散点图的 Seaborn `FacetGrid`

我们可以通过指定散点图中使用的标记来包含 `tips` 数据的另一个维度。让我们为女性设置红色菱形，为男性设置蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

为 `sex` 维度添加了标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设置为红色和蓝色。

![dvpj 1015](img/dvpj_1015.png)

##### 图 1-15. 使用菱形和方形标记按性别区分的散点图

我们不仅可以使用列，还可以使用行来按维度创建数据子集。结合两者，并借助 `regplot`^(14)，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

添加了一个时间行，将小费按午餐和晚餐分开。

图 1-16 展示了四个 `regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。图表标题显示了所使用的数据子集，每一行具有相同的时间和吸烟状态。

![dvpj 1016](img/dvpj_1016.png)

##### 图 1-16. 可视化五个维度

我们可以使用在示例 1-12 中看到的 `lmplot` 来实现相同的效果，它封装了 `FacetGrid` 和 `regplot` 的功能以方便使用。以下代码生成了图 1-16。

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",\
markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

请注意这里使用了 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `kws_hue` 字典。

`lmplot` 提供了一个便捷的快捷方式来生成 `FacetGrid` `regplot`，但 `FacetGrid` 的 `map` 允许你使用 Seaborn 和 Matplotlib 图表的全部功能来在维度子集上创建绘图。这是一种非常强大的技术，也是深入挖掘数据的好方法。

### Pairgrids

Pairgrids 是另一种相当酷的 Seaborn 绘图类型，提供了一种快速评估多维数据的方法。与 `FacetGrid` 不同，你不是将数据集分成子集，然后按指定维度进行比较。使用 Pairgrids 时，数据集的维度会在一个方形网格中进行两两比较。默认情况下，所有维度都会进行比较，但你可以通过在声明 `Pairgrid` 时向 `vars` 参数提供一个列表来指定哪些维度需要绘图。^(15)

让我们使用经典的鸢尾花数据集来演示这种两两比较的实用性，该数据集展示了一组包含三种鸢尾花物种成员的一些关键统计数据。首先，我们加载示例数据集：

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length sepal_width  petal_length  petal_width  species
0           5.1         3.5           1.4          0.2   setosa
1           4.9         3.0           1.4          0.2   setosa
2           4.7         3.2           1.3          0.2   setosa
...
```

为了捕捉花瓣和花萼维度按物种划分的关系，我们首先创建一个 `PairGrid` 对象，将其色调设置为 `species`，然后使用其映射方法在成对网格的对角线和非对角线上创建绘图，生成图 1-17 中的图表。

```
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

![1](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO20-1)

使用 Seaborn 的 `set_theme` 方法调整字体大小（请参阅[此处](https://seaborn.pydata.org/generated/seaborn.set_theme.html#seaborn.set_theme)查看完整的可用调整列表）。

![2](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

设置标记和子条按物种着色。

![3](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

在网格的对角线上放置物种维度的直方图。

![4](img/#ch01.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

使用标准散点图比较对角线上的维度。

正如你在图 1-17 中看到的，几行 Seaborn 代码就能创建出一组信息丰富的图表，关联不同的鸢尾花指标。这种图被称为[散点图矩阵](http://bit.ly/1XuexDu)，是发现多变量数据集中变量对之间线性相关性的绝佳方式。目前，网格中存在冗余：例如，`sepal_width-petal_length` 和 `petal_length-septal_width` 的绘图。`PairGrid` 让你有机会利用主对角线上方或下方的冗余绘图来提供数据的不同视角。请查看 [Seaborn 文档中的一些示例](http://stanford.io/1YydS2V) 获取更多信息。^(16)

我在本节中介绍了一些 Seaborn 绘图，在下一章探索我们的诺贝尔奖数据集时，你还会看到更多。但 Seaborn 还有许多其他非常方便且功能强大的绘图工具，主要是统计性质的。为了进一步研究，我建议从 [Seaborn 主文档](http://stanford.io/28L8ezk) 开始。那里有一些很好的示例、文档完善的 API 和一些不错的教程，应该能补充你在本章学到的内容。

![dvpj 1017](img/dvpj_1017.png)

##### 图 1-17. 鸢尾花度量的 Pairgrid 总结

### 总结



本章介绍了 Matplotlib，这是 Python 的绘图利器。它是一个庞大且成熟的库，拥有丰富的文档和活跃的社区。如果你有特定的定制需求，很可能已经有人提供了示例。我建议你启动一个 [Jupyter Notebook](http://jupyter.org)，并用数据集进行尝试。

我们看到了 Seaborn 如何通过一些有用的统计方法扩展了 Matplotlib，并且它拥有许多人认为更优的美学设计。它还允许访问 Matplotlib 的图形和坐标轴内部结构，以便在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 Pandas 来探索我们刚刚抓取和清洗的诺贝尔奖数据集。我们将使用本章演示的一些图表类型，并了解一些新的实用图表。

^(1) 如果你在启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 OS X 且 `%matplotlib qt` 不起作用，请尝试 `%matplotlib osx`）。

^(2) IPython 拥有大量此类函数，为标准 Python 解释器提供了许多有用的额外功能。请在 [IPython 网站](https://ipython.org/ipython-doc/dev/interactive/tutorial.html)上查看它们。

^(3) 这受到了 [Matlab](http://uk.mathworks.com/products/matlab/) 的启发。

^(4) 更多详情请参阅[文档](https://matplotlib.org/stable/api/font_manager_api.html)。

^(5) 详情请参阅 [Matplotlib 网站](http://bit.ly/1YyaMMr)。

^(6) 除了提供多种格式外，它还理解 [LaTex](https://www.latex-project.org/) 数学模式，这意味着你可以在标题、图例等中使用数学符号。这是 Matplotlib 深受学术界喜爱的原因之一，因为它能够生成期刊质量的图像。

^(7) 更多详情请参阅 [Matplotlib 网站](https://matplotlib.org/stable/tutorials/intermediate/tight_layout_guide.html)。

^(8) 方便的 `tight_layout` 选项假定使用网格布局的子图。

^(9) 堆叠条形图是否是理解数据分组的好方法值得商榷。请参阅 [Solomon Messing 的博客](https://solomonmg.github.io/post/whento-use-stacked-barcharts/)，其中有一篇很好的讨论和一个“良好”使用的例子。

^(10) 设置标记大小，而不是宽度或半径，实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。

^(11) 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们是任何封装库都能轻松实现的优化。

^(12) D3 和 Bokeh 都向经典可视化著作致敬，即 Leland Wilkinson 的 *The Grammar of Graphics* (Springer)。

^(13) Seaborn 有许多方便的数据集，你可以在 [GitHub](https://github.com/mwaskom/seaborn-data) 上找到它们。

^(14) `regplot` 等同于 示例 1-12 中使用的 `lmplot`。后者为了方便结合了 `regplot` 和 `FacetGrid`。

^(15) 还有 `x_vars` 和 `y_vars` 参数，允许你指定非方形网格。

^(16) 对于好奇的人，[bl.ocks.org 网站](https://bl.ocks.org/mbostock/3213173)上有一个构建散点图矩阵的 D3 示例。

# 第 2 章 使用 Pandas 探索数据

在上一章中，我们清洗了从维基百科抓取的诺贝尔奖数据集（[链接待补充]）。现在是时候开始探索我们崭新的数据集了，寻找有趣的模式、可以讲述的故事，以及其他可能构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以获得对建议可视化的整体概念。示例 2-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

### 示例 2-1. 我们清洗后的诺贝尔奖数据集

```
[{
 'category': u'Physiology or Medicine',
 'date_of_birth': u'8 October 1927',
 'date_of_death': u'24 March 2002',
 'gender': 'male',
 'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'name': u'C\xe9sar Milstein',
 'country': u'Argentina',
 'place_of_birth': u'Bah\xeda Blanca ,  Argentina',
 'place_of_death': u'Cambridge , England',
 'year': 1984,
 'born_in': NaN
 },
 ...
 }]
```

示例 2-1 中的数据表明了许多我们可能想要研究的*故事*，其中包括：

*   获奖者中的性别差异

*   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）

*   个人获奖者的详细信息，例如他们获奖时的平均年龄或预期寿命

*   使用 `born_in` 和 `country` 字段，从出生地到归化国的地理旅程

这些研究方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了居里夫人，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量最多，而不是绝对数量？”，以及“奖项的国家分布是否存在历史趋势，即从旧的（科学）世界（欧洲大国）到新的（美国和崛起的亚洲国家）的更替？”在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

## 开始探索

为了开始我们的探索，让我们从命令行启动一个 Jupyter notebook：

```
$ jupyter notebook
```

我们将使用*魔法*命令 `matplotlib` 来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形大小、字体等*之前*更改样式：

```
matplotlib.style.use('seaborn') 

plt.rcParams['figure.figsize'] = (8, 4) 
plt.rcParams['font.size'] = '12'
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO1-1)

我们将使用 seaborn 主题来绘制图表，可以说比 Matplotlib 的默认主题更具吸引力。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO1-2)

将默认绘图大小设置为八英寸乘四英寸。

在[链接待补充]的末尾，我们将清洗后的数据集保存为 `json` 文件。让我们将清洗后的数据加载到 Pandas `DataFrame` 中，准备开始探索。

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：




## 使用 Pandas 进行绘图

```
df.info()

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 13 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   category        858 non-null    object
 1   country         858 non-null    object
 2   date_of_birth   858 non-null    datetime64[ns, UTC]
 3   date_of_death   559 non-null    datetime64[ns, UTC]
 4   gender          858 non-null    object
 5   link            858 non-null    object
 6   name            858 non-null    object
 7   place_of_birth  831 non-null    object
 8   place_of_death  524 non-null    object
 9   text            858 non-null    object
 10  year            858 non-null    int64
 11  award_age       858 non-null    int64
 12  born_in         102 non-null    object
dtypes: datetime64ns, UTC, int64(2), object(9)
memory usage: 87.3+ KB
```

请注意，我们的出生日期和死亡日期列具有标准的 Pandas 数据类型 `object`。为了进行日期比较，我们需要将它们转换为日期时间类型 `datetime64`。我们可以使用 Pandas 的 [`to_datetime`](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.to_datetime.html) 方法来实现此转换：

```
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

运行 `df.info()` 现在应该显示两个日期时间列：

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) 是世界校准时钟和时间的主要时间标准。通常，遵循此标准是可取的。

`to_datetime` 通常无需额外参数即可工作，但值得检查转换后的列以确保正确。在我们的诺贝尔奖数据集中，一切检查无误。

Pandas 的 `Series` 和 `DataFrame` 都集成了绘图功能，它封装了最常见的 Matplotlib 图表，我们在上一章中已经探讨过其中一些。这使得在与 `DataFrame` 交互时，可以轻松获得快速的可视化反馈。如果你想可视化一些更复杂的内容，Pandas 容器可以与原生 Matplotlib 配合良好。你也可以使用标准的 Matplotlib 自定义设置来调整 Pandas 生成的图表。

让我们来看一个 Pandas 集成绘图的示例，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配并不平等。让我们通过对 *gender* 类别使用条形图来快速感受这种差异。示例 2-2 生成了 图 2-1，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

### 示例 2-2\. 使用 Pandas 的集成绘图查看性别差异

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dvpj 1101](img/dvpj_1101.png)

##### 图 2-1\. 按性别划分的奖项数量

在 示例 2-2 中，性别分组的 `size` 方法产生的 `Series` 有自己的集成 `plot` 方法，它将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female     47
male      811
dtype: int64
```

除了默认的折线图，Pandas 的 `plot` 方法还接受一个 `kind` 参数，用于选择其他可能的图表类型。更常用的包括：

*   `bar` 或 `barh`（*h* 代表水平）用于条形图

*   `hist` 用于直方图

*   `box` 用于箱线图

*   `scatter` 用于散点图

你可以在[文档](http://pandas.pydata.org/pandas-docs/stable/visualization.html#other-plots)中找到 Pandas 集成图表的完整列表，以及一些接受 `DataFrame` 和 `Series` 作为参数的 Pandas 绘图函数。

让我们扩展对性别差异的研究，并开始扩展我们的绘图知识。

## 性别差异

让我们按奖项类别分解 图 2-1 中显示的性别数字。Pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键访问。

```
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO3-1)

使用 `category` 和 `gender` 键获取一个组。

使用 `size` 方法获取这些组的大小，返回一个带有 `MultiIndex` 的 `Series`，该索引按类别和性别标记值：

```
by_cat_gen.size()
Out:
category                gender
Chemistry               female      4
                        male      167
Economics               female      1
                        male       74
...
Physiology or Medicine  female     11
                        male      191
dtype: int64
```

我们可以直接绘制这个多索引 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平条形图。此代码生成 图 2-2：

```
by_cat_gen.size().plot(kind='barh')
```

![dvpj 1102](img/dvpj_1102.png)

##### 图 2-2\. 绘制多键分组

图 2-2 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进图表，使这些差异更清晰。

### 展开分组

图 2-2 不是最容易阅读的图表，即使我们改进了条形的排序。方便的是，Pandas `Series` 有一个很酷的 `unstack` 方法，它接受多个索引——在这种情况下是性别和类别——并分别将它们用作列和索引，以创建一个新的 `DataFrame`。绘制这个 `DataFrame` 会得到一个更可用的图表，因为它按性别比较奖项获得情况。以下代码生成 图 2-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![dvpj 1103](img/dvpj_1103.png)

##### 图 2-3\. 展开的分组大小 Series

让我们通过按女性获奖者数量（从低到高）对条形组进行排序，并添加一个总获奖者条形组进行比较，来改进 图 2-3。示例 2-3 生成 图 2-4 中的图表。

### 示例 2-3\. 对性别分组进行排序和求和

```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1) 
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True) 
cat_gen_sz[['female', 'total', 'male']].plot(kind='barh')
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO4-1)

对男性和女性总数求和。`axis` 参数为 `0` 表示按索引求和，`1` 表示按列求和。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO4-2)

使用 `female` 字段对行进行排序，从低到高。

![dvpj 1104](img/dvpj_1104.png)

##### 图 2-4\. 按女性获奖者数量排序的条形图

忽略经济学——诺贝尔奖类别中一个近期且有争议的新增项——图 2-4 显示，男性和女性获奖者数量差异最大的是物理学，只有两位女性获奖者。让我们提醒自己她们是谁：

```
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]

Out:
                       name    country  year
269    Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie         Poland  1903
```




虽然大多数人都听说过玛丽·居里——她实际上是四位荣获两次诺贝尔奖的杰出获奖者之一——但很少有人听说过玛丽亚·格佩特-梅耶。^(1) 鉴于当前鼓励女性投身科学的驱动力，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点关于玛丽亚·格佩特-梅耶的事迹。

### 历史趋势

观察近年来女性获奖者比例是否有任何增长将会很有趣。一种可视化方式是使用随时间变化的分组条形图。让我们快速绘制一个图表，使用`unstack`，如图 2-3 所示，但使用年份和性别列。

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 2-5 中生成的难以阅读的图表仅具有功能性。可以观察到女性获奖分布的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 Pandas 卓越的灵活性来修复它们。

![dvpj 1105](img/dvpj_1105.png)

##### 图 2-5\. 按年份和性别划分的奖项

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为条形图的每个条形或条形组添加标签，这在我们百年奖项的情况下造成了标签混乱。我们需要的是能够根据需要减少轴标签数量的能力。在 Matplotlib 中有多种方法可以做到这一点；我将演示我所发现的最可靠的方法。这是你会想要重用的那种东西，所以将其放入一个专用函数中是合理的。示例 2-4 展示了一个用于减少 x 轴刻度数量的函数。

### 示例 2-4\. 减少 x 轴标签数量

```
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ Thin x-ticks and adjust rotation """
    ticks = ax.xaxis.get_ticklocs() 
    ticklabels = [l.get_text()\
                  for l in ax.xaxis.get_ticklabels()] 
    ax.xaxis.set_ticks(ticks[::tick_gap]) 
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],\ 
                            rotation=rotation) 
    ax.figure.show()
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO5-1)

获取 x 刻度的现有位置和标签，目前每个条形一个。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO5-3)

以`tick_gap`（默认`10`）的间隔设置新的刻度位置和标签。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO5-5)

旋转标签以提高可读性，默认为向上对角线方向。

除了需要减少刻度数量外，图 2-5 中的 x 轴范围不连续，缺少了二战期间的 1939-1945 年，当时没有颁发诺贝尔奖。我们希望看到这样的空白，因此我们需要手动设置 x 轴范围，以包含从诺贝尔奖开始到当前的所有年份。

当前未堆叠的分组大小使用自动年份索引：

```
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
Out:
gender  female  male
year
1901       NaN     6.0
1902       NaN     7.0
...
2014         2.0    11.0
[111 rows x 2 columns]
```

为了看到奖项分布中的任何空白，我们只需用一个包含完整年份范围的索引来重新索引这个`Series`：

```
new_index = pd.Index(np.arange(1901, 2015), name='year') 
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index) 
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO6-1)

这里我们创建了一个名为`year`的完整范围索引，覆盖所有诺贝尔奖年份。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO6-2)

我们用新的连续索引替换了原来的不连续索引。

图 2-5 的另一个问题是条形数量过多。虽然我们确实得到了并排的男性和女性条形，但它看起来很混乱，并且有混叠伪影。最好有专门的男性和女性图表，但堆叠起来以便于比较。我们可以使用在“坐标轴和子图”中看到的子图方法来实现这一点，使用 Pandas 数据，但使用我们的 Matplotlib 知识自定义绘图。示例 2-5 展示了如何做到这一点，并生成了图 2-6 中的图表。

### 示例 2-5\. 按年份堆叠的性别奖项

```
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])

year_gen_sz = by_year_gender.size().unstack().reindex(new_index)

fig, axes = plt.subplots(nrows=2, ncols=1, 
            sharex=True, sharey=True, figsize=(16, 8)) 

ax_f = axes[0]
ax_m = axes[1]

fig.suptitle('Nobel Prize-winners by gender', fontsize=16)

ax_f.bar(year_gen_sz.index, year_gen_sz.female) 
ax_f.set_ylabel('Female winners')

ax_m.bar(year_gen_sz.index, year_gen_sz.male)
ax_m.set_ylabel('Male winners')

ax_m.set_xlabel('Year')
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO7-1)

创建两个坐标轴，位于一个两（行）乘一（列）的网格上。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO7-2)

我们将共享 x 轴和 y 轴，这将使两个图表之间的比较更有意义。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO7-3)

我们为坐标轴的条形图（`bar`）方法提供连续的年份索引和未堆叠的性别列。

![dvpj 1106](img/dvpj_1106.png)

##### 图 2-6\. 按年份和性别划分的奖项，绘制在两个堆叠的坐标轴上

因此，我们对性别分布调查的结论是存在巨大差异，但如图 2-6 所示，近年来略有改善。此外，由于经济学是一个异常值，科学领域的差异最大。考虑到女性获奖者数量相当少，这里没有更多可看的了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现可用于可视化。

## 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这在 Pandas 中用一行代码就能轻松完成，这里为了便于阅读而拆分：

```
df.groupby('country').size().order(ascending=False)\
        .plot(kind='bar', figsize=(12,4))
```

这生成了图 2-7，显示美国获得了大部分奖项。

绝对奖项数量必然有利于人口众多的国家。让我们看看一个更公平的比较，可视化人均奖项。

![dvpj 1107](img/dvpj_1107.png)

##### 图 2-7\. 按国家划分的绝对获奖数量

### 人均获奖者

获奖者的绝对数量必然有利于较大的国家，这就引出了一个问题：如果我们考虑人口规模，数字会如何变化？为了测试人均获奖数量，我们需要将绝对奖项数量除以人口规模。在[待添加链接]中，我们从网上下载了一些国家数据并将其存储到 MongoDB 中。现在让我们检索它，并用它来生成相对于人口规模的奖项图表。

首先，让我们获取国家分组大小，以国家名称作为索引标签：

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...
```

现在让我们将国家数据加载到`DataFrame`中，并回顾一下它包含的数据：



```
df_countries = pd.read_json('data/winning_country_data.json', orient='index')

df_countries.loc['Japan'] # 按国家名称索引

Out:
gini                   38.1
name                  Japan
alpha3Code              JPN
area               377930.0
latlng        [36.0, 138.0]
capital               Tokyo
population        127080000
Name: Japan, dtype: object
```

我们的国家数据集已经按其`name`列建立了索引。如果我们将同样以国家名称为索引的`ngsz`国家组规模`Series`添加到其中，这两个数据集将基于共享的索引进行合并，从而为我们的国家数据添加一个新的`nobel_wins`列。然后，我们可以通过将该列除以人口规模来创建一个`nobel_wins_per_capita`列：

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] = df_countries.nobel_wins / df_countries.population
```

现在我们只需要按新的`nobel_wins_per_cap`列对`df_countries` `DataFrame`进行排序，并绘制人均诺贝尔奖获奖情况，生成图 2-8。

```
df.countries.sort_values(by='nobel_wins_per_capita', ascending=False).nobel_per_capita.plot(kind='bar', figsize=(12, 4))
```

![dvpj 1108](img/dvpj_1108.png)

##### 图 2-8. 人均国家奖项数量

这显示加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://en.wikipedia.org/wiki/Derek_Walcott)的故乡，其 17.5 万的小人口使其拥有很高的人均诺贝尔奖获奖数。

让我们看看通过筛选获奖超过两次的国家，较大国家的情况如何：

```
df_countries[df_countries.nobel_wins > 2].sort_values(by='nobel_wins_per_capita', ascending=False).nobel_wins_per_capita.plot(kind='bar')
```

图 2-9 中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其规模。

![dvpj 1109](img/dvpj_1109.png)

##### 图 2-9. 人均国家奖项数量，筛选出获奖三次或以上的国家

将国家奖项计数的衡量标准从绝对数量改为人均数量会产生很大差异。现在让我们稍微细化一下搜索，关注奖项类别，寻找其中有趣的发现。

### 按类别划分的奖项

让我们深入研究一下绝对奖项数据，看看按类别的获奖情况。这需要按国家和类别列进行分组，获取这些组的大小，展开结果`Series`，然后绘制结果`DataFrame`的列。首先，我们获取按国家分组的类别规模：

```
nat_cat_sz = df.groupby(['country', 'category']).size().unstack()
nat_cat_sz
Out:
category     Chemistry  Economics  Literature  Peace  \...
country
Argentina            1        NaN         NaN      2
Australia          NaN          1           1    NaN
Austria              3          1           1      2
Azerbaijan         NaN        NaN         NaN    NaN
Bangladesh         NaN        NaN         NaN      1
```

然后我们使用`nat_cat_sz` `DataFrame`为六个诺贝尔奖类别生成子图：

```
COL_NUM = 2
ROW_NUM = 3

fig, axes = plt.subplots(ROW_NUM, COL_NUM, figsize=(12,12))

for i, (label, col) in enumerate(nat_cat_sz.iteritems()): 
    ax = axes[int(i/COL_NUM), i%COL_NUM]
    col = col.order(ascending=False)[:10] 
    col.plot(kind='barh', ax=ax)
    ax.set_title(label)

plt.tight_layout() 
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO8-1)

`iteritems`返回一个迭代器，以(列标签, 列)元组的形式遍历`DataFrame`的列。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO8-2)

`order`首先通过制作副本来对列的`Series`进行排序。它等同于`sort(inplace=False)`。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO8-3)

`tight_layout`应能防止子图之间的标签重叠。如果你在使用`tight_layout`时遇到任何问题，请参阅“标题和坐标轴标签”的结尾部分。

这将生成图 2-10 中的图表。

图 2-10 中几个有趣的发现是美国在经济学奖项上的压倒性主导地位，反映了二战后的经济共识，以及法国在文学奖项上的领先地位。

![dvpj 1110](img/dvpj_1110.png)

##### 图 2-10. 按国家和类别划分的奖项

### 奖项分布的历史趋势

既然我们已经知道了按国家划分的奖项汇总统计数据，那么奖项分布是否存在任何有趣的历史趋势？让我们用一些折线图来探索一下。

首先，让我们将默认字体大小增加到 20 磅，以使图表标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新展开的`DataFrame`。与之前一样，我们添加一个`new_index`以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country']).size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的历史累计总和。我们可以进一步探索各个类别的趋势，但现在我们将查看所有类别的总和。Pandas 有一个方便的`cumsum`方法正是用于此目的。让我们选取美国列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成图 2-11 中的图表。

![dvpj 1111](img/dvpj_1111.png)

##### 图 2-11. 美国获奖者的累计总和随时间变化

折线图中的空白处是字段为`NaN`的地方，即美国没有获奖的年份。`cumsum`算法在此处返回`NaN`。让我们用零填充这些空白以消除间隙：

```
by_year_nat_sz['United States'].fillna(0).cumsum().plot()
```

这将生成图 2-12 中显示的更清晰的图表。

![dvpj 1112](img/dvpj_1112.png)

##### 图 2-12. 美国获奖者的累计总和随时间变化

让我们将美国的获奖率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country']).size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']].cumsum().plot()
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO9-1)

获取国家列名列表并移除美国。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO9-2)

使用我们的非美国国家名称列表创建一个`'Not_US'`列，即`not_US`列表中所有国家奖项的总和。

此代码生成图 2-13 中显示的图表。

![dvpj 1113](img/dvpj_1113.png)

##### 图 2-13. 美国与世界其他地区的奖项收获对比

`'Not_US'`的收获显示出在奖项年份中稳步增长，而美国则在二战结束前后显示出快速增长。让我们进一步调查这一点，看看区域差异。我们将关注北美、欧洲和亚洲的两三个最大赢家：



## 获奖者的年龄与预期寿命

我们拥有所有获奖者的出生日期，以及其中 559 人的去世日期。结合他们获奖的年份，我们掌握了相当丰富的个体数据可供挖掘。让我们来探究获奖者的年龄分布，并尝试从中了解他们的寿命情况。

### 获奖时的年龄

在[待补充链接]中，我们通过用获奖年份减去获奖者年龄，为诺贝尔奖数据集添加了一个`'award_age'`列。一个快速简便的方法是使用 Pandas 的直方图来评估这一分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求将年龄数据分为 20 个区间。这生成了图 2-17，显示 60 岁出头是获奖的黄金年龄，而如果你在 100 岁之前还没获奖，那可能就没戏了。注意 20 岁左右的异常值，那是最近获奖的 17 岁和平奖得主[马拉拉·优素福扎伊](https://en.wikipedia.org/wiki/Malala_Yousafzai)。

![dvpj 1117](img/dvpj_1117.png)

##### 图 2-17\. 获奖时的年龄分布

我们可以使用 Seaborn 的`displot`来更好地感受分布情况，在直方图上添加核密度估计（KDE）^(2)。以下单行代码生成了图 2-18，显示我们的黄金年龄在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dvpj 1118](img/dvpj_1118.png)

##### 图 2-18\. 叠加了 KDE 的获奖时年龄分布

[箱线图](https://en.wikipedia.org/wiki/Box_plot)是可视化连续数据的好方法，它显示了四分位数，第一和第三四分位数标记了箱体的边缘，第二四分位数（或中位数）标记了箱体中的线。通常，如图 2-19 所示，水平端线（称为须线端点）表示数据的最大值和最小值。让我们使用 Seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这生成了图 2-19，显示按性别划分的分布相似，女性的平均年龄略低。请注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![dvpj 1119](img/dvpj_1119.png)

##### 图 2-19\. 按性别划分的获奖者年龄

Seaborn 相当出色的`violinplot`将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成了图 2-20。

```
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

regions = [ 
    {'label':'N. America',
      'countries':['United States', 'Canada']},
    {'label':'Europe',
     'countries':['United Kingdom', 'Germany', 'France']},
    {'label':'Asia',
     'countries':['Japan', 'Russia', 'India']}
]

for region in regions: 
    by_year_nat_sz[region['label']] =\
        by_year_nat_sz[region['countries']].sum(axis=1)

by_year_nat_sz[[r['label'] for r in regions]].cumsum()\
  .plot() 
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO10-1)

我们通过选择三个大洲中获奖最多的两三个国家，创建了我们的大洲国家列表。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO10-2)

为`regions`列表中的每个`dict`创建一个带有区域标签的新列，对其`countries`成员求和。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO10-3)

绘制所有新区域列的累积和。

这给出了图 2-14 中的图表。亚洲的获奖率多年来略有上升，但值得注意的主要一点是北美在 1940 年代中期左右获奖数量的巨大增长，并在 1980 年代中期左右在总获奖数上超过了衰落的欧洲。

![dvpj 1114](img/dvpj_1114.png)

##### 图 2-14\. 按地区划分的历史获奖趋势

让我们通过总结 16 个最大获奖国（不包括异常的美国）的获奖率，来提高之前国家图表的分辨率：

```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True)  

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\ 
    sharex=True, sharey=True, 
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]): 
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) 
    ax.set_title(nat)
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO11-1)

将我们的国家组从获奖最多到最少进行排序。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO11-2)

获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴以便进行标准化比较。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO11-4)

遍历从第二行（1）开始的排序索引，排除美国（0）。

![4](img/#ch02.xhtml_co_exploring_data_with_pandas_CO11-5)

选择`nat`国家名称列，并在网格坐标轴`ax`上绘制其获奖的累积和。

这生成了图 2-15，显示一些国家如日本、澳大利亚和以色列在历史上呈上升趋势，而其他国家则趋于平缓。

![dvpj 1115](img/dvpj_1115.png)

##### 图 2-15\. 美国之后 16 个最大获奖国的获奖率

总结国家获奖率随时间变化的另一个好方法是使用热力图，并将总数按十年划分。Seaborn 库提供了一个很好的热力图。让我们导入它并使用其`set`方法，通过缩放来增加标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分成块也称为[*分箱*](https://en.wikipedia.org/wiki/Data_binning)，因为它创建了数据的*箱*。Pandas 有一个方便的`cut`方法专门用于这项工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将`DataFrame`的`groupby`方法与`cut`的结果一起使用，它将按索引值的范围进行分组。以下代码生成了图 2-16。

```
bins = np.arange(df.year.min(), df.year.max(), 10) 

by_year_nat_binned = df.groupby('country',\
    [pd.cut(df.year, bins, precision=0)])\ 
    .size().unstack().fillna(0)

plt.figure(figsize=(8, 8))

sns.heatmap(\
  by_year_nat_binned[by_year_nat_binned.sum(axis=1) > 2],\ 
  cmap='rocket_r') 
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO12-1)

获取我们从 1901 年开始的十年分箱范围（1901, 1911, 1921…）。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO12-2)

使用`bins`范围将我们的诺贝尔奖年份按十年划分，`precision`设置为`0`以得到整数年份。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO12-3)

在绘制热力图之前，我们筛选出拥有超过两个诺贝尔奖的国家。

![4](img/#ch02.xhtml_co_exploring_data_with_pandas_CO12-4)

我们使用连续的*rocket_r*热力图来突出差异。查看所有 Pandas 调色板[这里](https://seaborn.pydata.org/tutorial/color_palettes.html)。

图 2-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，这在 1980 年代左右逐渐消失。

既然我们已经研究了诺贝尔奖国家，现在让我们将注意力转向个体获奖者。利用手头的数据，我们能发现关于他们的任何有趣之处吗？

![dvpj 1116](img/dvpj_1116.png)

##### 图 2-16\. 按十年划分的国家诺贝尔奖获奖情况



### 获奖者的预期寿命

现在，我们通过从各自的出生日期中减去已知的死亡日期，来考察诺贝尔奖获得者的寿命。我们将这些数据存储在一个新的 `'age_at_death'` 列中：

```python
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64` 数据可以进行合理的加减运算，生成一个 Pandas `timedelta` 列。我们可以使用其 `dt` 方法获取以天为单位的间隔，然后除以 365 得到以浮点数表示的死亡年龄。

我们复制 `'age_at_death'` 列，^(3) 并移除所有空值 `NaN` 行。然后，可以用它来制作图 2-21 所示的直方图和核密度估计图。

```python
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO14-1)

移除所有 `NaN` 以清理数据并减少绘图错误（例如，`distplot` 在遇到 `NaN` 时会失败）。

![dvpj 1121](img/dvpj_1121.png)

##### 图 2-21. 诺贝尔奖获得者的预期寿命

图 2-21 显示诺贝尔奖获得者是一个异常长寿的群体，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而普通人群中男性的平均预期寿命远低于女性，这一点就更加令人印象深刻。造成这种长寿的一个因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到 50 多岁或 60 多岁才会获得表彰，这排除了那些在获得认可之前就去世的亚群体，从而推高了寿命数据。

图 2-21 显示获奖者中有一些百岁老人。让我们找出他们：

```python
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

现在，让我们叠加几个核密度估计图，以显示男性和女性获奖者死亡率的差异：

```python
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO15-1)

创建一个仅包含有效 `'age_at_death'` 字段的 `DataFrame`。

这将生成图 2-22，考虑到女性获奖者数量较少且分布更平缓，该图显示男性和女性的平均寿命接近。女性诺贝尔奖获得者的寿命似乎比普通人群中的女性相对要短一些。

![dvpj 1122](img/dvpj_1122.png)

##### 图 2-22. 按性别划分的诺贝尔奖获得者预期寿命

小提琴图提供了另一个视角，如图 2-23 所示。

```python
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![dvpj 1123](img/dvpj_1123.png)

##### 图 2-23. 按性别划分的获奖者预期寿命

### 预期寿命随时间增长

让我们进行一点历史人口统计分析，看看诺贝尔奖获得者的出生日期与其预期寿命之间是否存在相关性。我们将使用 Seaborn 的 `lmplot` 之一来提供散点图和带有置信区间的线性拟合（参见“Seaborn”）。

```python
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO16-1)

创建一个临时 `DataFrame`，移除所有没有 `'age_at_death'` 字段的行。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO16-2)

创建一个新的 `DataFrame`，仅包含来自精炼后的 `df_temp` 的两个相关列。我们使用其 [`dt` 访问器](http://pandas.pydata.org/pandas-docs/stable/basics.html#basics-dt-accessors)仅从 `date_of_birth` 中提取年份。

这将生成图 2-24，显示在奖项存续期间，预期寿命增加了大约十年。

![dvpj 1124](img/dvpj_1124.png)

##### 图 2-24. 出生日期与死亡年龄的相关性

## 诺贝尔奖得主的流散

在[待补充链接]中清理我们的诺贝尔奖数据集时，我们发现了重复条目，记录了获奖者出生地和获奖时的国家。我们保留了这些数据，这给了我们 104 位获奖者，他们获奖时的国家与出生国不同。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来显示所有 `born_in`/`country` 对。以下代码生成了图 2-25 中的热力图：

```python
by_bornin_nat = df[df.born_in.notnull()].groupby(\ 
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in' 
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",\ 
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

![1](img/#ch02.xhtml_co_exploring_data_with_pandas_CO17-1)

选择所有具有 `'born_in'` 字段的行，并根据此字段和国家列进行分组。

![2](img/#ch02.xhtml_co_exploring_data_with_pandas_CO17-2)

我们重命名行索引和列名，使其更具描述性。

![3](img/#ch02.xhtml_co_exploring_data_with_pandas_CO17-3)

Seaborn 的 `heatmap` 试图为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin` 和 `vmax`）才能看到所有单元格。

图 2-25 显示了一些有趣的模式，讲述了一个关于迫害和庇护的故事。首先，美国是诺贝尔奖得主迁移的主要目的地，其次是英国。注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。审视这些群体中的个人，表明大多数人是在二战前夕反犹太法西斯政权崛起以及对犹太少数群体的迫害日益加剧的情况下被迫流离失所的。

![dvpj 1125](img/dvpj_1125.png)

##### 图 2-25. 诺贝尔奖得主的流散

举个例子，所有四位从德国移居英国的诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：

```python
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]

Out:
                    name date_of_birth                category
119  Ernst Boris Chain    1906-06-19  Physiology or Medicine
484   Hans Adolf Krebs    1900-08-25  Physiology or Medicine
486           Max Born    1882-12-11                 Physics
503       Bernard Katz    1911-03-26  Physiology or Medicine
```



恩斯特·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学领域最重要的发现之一，它调控着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元突触连接的基本特性。

在获奖的移民中，有许多这样杰出的名字。一个有趣的发现是，部分诺贝尔奖得主曾是著名的[儿童运输行动](https://en.wikipedia.org/wiki/Kindertransport)的参与者。这是一项有组织的救援行动，发生在二战爆发前九个月，将来自德国、奥地利、捷克斯洛伐克和波兰的 1 万名犹太儿童运送到英国。这些儿童中，有四位后来获得了诺贝尔奖。

### 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和获奖年份等关键领域，寻找有趣的故事和趋势，以便我们能够进行视觉化呈现或讲述。我们使用了大量的`Matplotlib`（通过`Pandas`）和`Seaborn`图表，从基础的条形图到更复杂的统计摘要图，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具，将使你能够快速把握数据集的特征，这是围绕数据构建可视化的前提。我们在数据中发现了足够多的故事，足以支撑一个网络可视化项目。在下一章中，我们将构思并设计这样一个诺贝尔奖得主可视化项目，精选本章中获得的精华。

^(1) 据轶事记载，我亲自询问或在演讲听众中问到的人，无人知晓*另一位*女性诺贝尔物理学奖得主的名字。

^(2) 详情请参阅[维基百科](https://en.wikipedia.org/wiki/Kernel_density_estimation)。本质上，数据经过平滑处理，并推导出概率密度函数。

^(3) 我们在从天数推导年份时，忽略了闰年和其他微妙、复杂的因素。

### 关于作者

**凯兰·戴尔**是一名职业程序员、前研究科学家、业余黑客、独立研究者、偶尔的创业者、越野跑者和不断进步的爵士钢琴家。在担任研究科学家的 15 年左右时间里，他编写了大量代码，学习了许多库，并最终选定了一些喜爱的工具。如今，他发现`Python`、`JavaScript`和一点`C++`足以解决大多数问题。他专注于快速原型开发和可行性研究，具有算法思维，但也乐于构建有趣的东西。
