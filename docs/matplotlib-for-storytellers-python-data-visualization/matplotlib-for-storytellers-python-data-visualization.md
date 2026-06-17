

# Python 数据可视化：Matplotlib 叙事指南


```python
import numpy as np
import pandas as pd
import math
from itertools import combinations
from itertools import product
from sklearn.datasets import load_iris

# matplotlib specific
import matplotlib as mpl
import matplotlib.pyplot as plt

# For Special Topics
# import ternary # requires install
# from ternary.helpers import simplex_iterator
from sklearn.manifold import MDS
from sklearn.decomposition import PCA
from scipy import stats

# Made redundant in the text
from matplotlib.patches import ConnectionPatch
from matplotlib.patches import Rectangle
import matplotlib.gridspec as gridspec
from matplotlib.ticker import MultipleLocator
from matplotlib.colors import colorConverter
from mpl_toolkits.mplot3d import Axes3D
from mpl_toolkits.mplot3d.art3d import Poly3DCollection
import matplotlib.dates as mdates
from matplotlib import font_manager
```

imports.py

## 前言

## 技术说明与前提条件

我使用的是 Python 3.9 和 matplotlib 3.7.1。我还利用了 Jupyter notebook 的单元格魔法命令。我假设你熟悉基本的 Python 编程、NumPy、pandas，甚至 matplotlib。在第一部分中，前提是你已经能够绘制图表，但现在你想要对其进行润色。其他部分假设的背景知识较少。对于那些在阅读本文前需要复习一些 Python 的人，我推荐 Jake VanderPlas 的 *A Whirlwind Tour of Python* 和 *Python Data Science Handbook*。

## 为什么选择 Matplotlib？

尽管有些年头了，但 matplotlib 是 Python 中的标准。matplotlib 与 pandas 集成，而 Seaborn 基于 matplotlib 构建。如果你已经熟悉 R 的 ggplot2，你可能会更喜欢 Plotnine。如果你懂 javascript，你可能会更喜欢离开 Python 并使用 D3。如果你希望你的受众中的顾问感到宾至如归，你可能会更喜欢 Microsoft Excel。

我向任何已经致力于在 Python（以及 Python 社区）中工作并重视可重复性和可定制性的人推荐 matplotlib。等到我们进入第三部分时，我们将不仅仅是绘图，而是进行绘制。这比 Excel 允许的更具创造性，并且我们将保持一个可重复的、纯 Python 的工作流程。

## 好的可视化如同好的写作

本书并非可视化设计指南，但我们必须至少简要考虑一下什么构成了好的可视化，以及为什么你可能会发现 matplotlib 在这方面的用处。

数据可视化是一种交流形式，与写作没有太大不同。Cole Nussbaumer Knaflic 的 *Storytelling with Data* 与 Sir Ernest Gowers 的 *The Complete Plain Words* 等写作风格指南有异曲同工之妙。它们都强调清晰并剔除非本质内容。Matplotlib 在追求清晰方面并没有提供任何独特的优势。相反，其优势在于策略性。Matplotlib 将扩展你的选择。有时直白的散文是合适的，有时只有诗歌才能足够动人以吸引观众的注意力。存在散文式的可视化和诗歌式的可视化，它们都有同样的权衡取舍。

散文精确而直接。诗歌具有某种美感，能引发兴趣并传达更高的真理。熟悉的条形图是散文，平实地报告需要报告的数字。你的老板会在例行会议上欣赏散文。但想象一下，国王必须面对一个艰难的真相。散文是行不通的。只有小丑或莎士比亚式的傻瓜才能传达信息，而且只能通过押韵和谜语。对于你的 C 级受众来说，情况可能也是如此。你的条形图中的小真相对忙碌的 CEO 来说无关紧要。说起来容易做起来难，但用一种诗歌般的可视化来吸引你的 CEO 的注意力，可能会为了其更大的信息而牺牲一些精确性。

制作好的可视化的一个障碍是局限于一小组千篇一律的图形，无论是 Excel、仪表板工具中可用的，还是源于对 matplotlib 的有限了解。摆在我们面前的是摆脱这些千篇一律的、现成的视觉效果的机会。在写作方面，乔治·奥威尔在他那篇值得阅读的文章 *Politics and the English Language* 中很好地指出了“现成短语对思想的入侵”：

> [现成短语]会为你构建句子——在一定程度上甚至会为你思考——在需要时，它们会执行一项重要服务，即部分地向你自己隐藏你的意思。

这里的重要观点是，对现成可视化（就像短语一样）缺乏想象力的应用，不仅会向你的观众隐藏你的意思，甚至会向你自己隐藏你的意思，并创造出一个单调的、一个接一个条形图的演示。

写作与制作视觉效果之间的相似之处更进一层。如果你想*成为*一个好的作家，你需要学习语法，阅读前辈的好作品，大量写作，并在找到自己的声音时稍微绕开规则。换句话说，你需要做很多事情。数据可视化也不例外。在接下来的内容中，你将开始掌握一件事，即 matplotlib 的技术语法。

## 资源与灵感

在你深入之前，你应该对数据可视化感到兴奋。虽然主要博物馆空间严重缺乏对数据可视化的关注（我只记得在库珀·休伊特博物馆看过一个令人失望的展览），但只要你留心观察，你会发现许多精彩的展示。

如果你喜欢听人们谈论数据可视化，我推荐 [Data Stories podcast](https://datastori.es/)。

如果你想从阅读一位先驱的作品开始，可以看看 [Edward Tufte](https://www.edwardtufte.com/tufte/books_vdqi)，他仍在持续创作新内容。如果需要比 Tufte 可能提供的更明确或更具体的领域指导，请参阅 Cole Nussbaumer Knaflic 的 [Storytelling with Data](https://www.storytellingwithdata.com/) 或 Jonathan Schwabish 的 [Better Data Visualization](https://www.amazon.com/Better-Data-Visualization-Guidebook-Journalists/dp/1541618435)。Schwabish 的许多主要主题也在 Schwabish 2014 中有更简要的阐述。我对那些过于规定性的操作指南缺乏耐心（我也从未读过任何关于如何写好文章的书），但我从这些书中获益匪浅。它们在处理诸如前注意加工和呈现更多可视化多样性等基础方面很有用，有助于激发更丰富的表现手法。Knaflic 的书面向商业专业人士，而 Schwabish 则加入了他自己的公共政策背景。因此，Knaflic 集中于我称之为散文式的视觉效果，而 Schwabish 则进一步推向诗歌的领域。Schwabish 讨论了标准与非标准图表之间的权衡，指出新颖性可以鼓励更积极的处理，为在选择性、探索性案例中使用不太精确的图表提供了进一步的理由。

像《纽约时报》和《华尔街日报》这样的媒体机构通常能很好地利用数据可视化。从这些来源以及 [r/DataIsBeautiful](https://www.reddit.com/r/dataisbeautiful/) 和 [r/visualization](https://www.reddit.com/r/visualization/) 子版块中获取适当的灵感。

DataIsUgly 子版块。

官方的 matplotlib 文档仍然是一个很好的资源，特别是自从我开始撰写本书以来，新增了许多教程和画廊。Arthur Turrell 的 *Coding for Economists* 中也有一个很好的数据可视化部分。要更深入地了解 matplotlib，请查看 Scientific Visualization: Python + Matplotlib。

## 文本组织

延续与写作的类比，我围绕两个主要部分构建了本文：散文与诗歌，尽管散文与诗歌之间的区别肯定不如我所划分的那么精确。散文，或第一部分，侧重于通过面向对象接口自定义图表的基础知识。本部分试图在广度上相当全面，同时在深度上只提供最小有效剂量。然后，在第二部分的数学插曲之后，我们进入第三部分的诗歌。本部分不可能全面。我提供了一份在 matplotlib 中绘制的指南，主要使用各种艺术家对象。数学插曲是为那些希望复习我所使用的一些三角学的人准备的。然后，我在第四部分介绍了两个特殊（为了趣味）主题：多维标度和三元图。

# 第一部分

# 散文

![](img/42c9ac4ba8df2a95636e0731bc97be6f_10_0.png)

克劳德·莫奈的《苹果与葡萄静物》（公有领域）

# 第一章

# 面向对象接口

Matplotlib 提供两种接口：一种是 MATLAB 风格的接口，另一种是更繁琐的面向对象接口。如果你自认为是 matplotlib 的厌恶者，那你可能从未忍受过面向对象的头痛。尽管如此，我们仍然使用面向对象接口，因为用它我们能做更多事情。

MATLAB 风格的接口如下所示。

```
1 import matplotlib.pyplot as plt
2 x = 1,0
3 y = 0,1
4 
5 plt.plot(x,y)
6 plt.title("My Plot")
```

面向对象接口则如下所示。

```
1 fig, ax = plt.figure(), plt.axes()
2 ax.plot(x,y)
3 ax.set_title("My Plot")
```

天下没有免费的午餐，所以你会观察到这个接口需要更多代码来完成完全相同的事情。它的优点稍后会更加明显。面向对象编程（OOP）也需要一些新的词汇。OOP 可以与过程式编程作为另一种常见的编程方法进行对比。在过程式编程中，以 MATLAB 风格接口为例，数据和代码是分离的，程序员创建操作程序数据的过程。而 OOP 则专注于创建*对象*，这些对象封装了数据和过程。

对象的数据称为其*属性*，过程或函数称为*方法*。在前面的代码中，我们有图形和坐标轴对象，使用了坐标轴方法 `plot()` 和 `set_title()`，这两个方法在某种意义上都向坐标轴对象添加了数据，因为我们可以通过更多代码从 `ax` 中提取线条和标题。对象本身是*类*的实例。所以 `ax` 是一个对象，也是 Axes 类的一个实例。类还可以分支成子类，这意味着一种特定类型的对象也可能属于一个更通用的类。更深入的知识超出了我们的范围，但这为我们继续构建 matplotlib 的应用知识奠定了足够的词汇基础。因为 `ax` 包含其数据，你可以将 `set_title()` 视为改变 `ax`，这有助于理解 `get_title()` 方法，该方法只是返回属于 `ax` 的标题。对这些对象既包含过程又包含数据有所理解，将有助于开始理解你可能遇到的令人生畏的程序或难以理解的文档。

## 1.1 图形，坐标轴

一个绘图需要一个图形对象和一个坐标轴对象，通常定义为 `fig` 和 `ax`。图形对象是顶层容器。在许多情况下，比如上面的例子，你会在代码开头定义它，之后就不再需要引用它，因为绘图通常是通过坐标轴方法完成的。一个常用的图形参数是 `figsize`，你可以传递一个序列来改变图形的大小。图形和坐标轴对象都有一个 `facecolor` 参数，这可能有助于说明坐标轴和图形之间的区别。

```
fig = plt.figure(figsize = (2,3),
                facecolor = 'gray')
ax = plt.axes(facecolor = 'lightyellow')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_14_0.png)

坐标轴对象，按照惯例命名为 `ax`，在大多数程序中使用更多。代替 `plt.plot()`，你将使用 `ax.plot()`。类似地，`plt.hist()` 被 `ax.hist()` 替换以创建直方图。如果你有使用 MATLAB 接口的经验，你可能通过将 pyplot 函数的 `plt` 前缀替换为 `ax` 来查看是否有等效的坐标轴方法，从而在面向对象风格中取得相当不错的进展。

然而，这种一厢情愿的编码方式并不能让你走到任何地方。例如，`plt.xlim()` 被 `ax.set_xlim()` 替换以设置 x 轴视图限制。要修改标题，`plt.title()` 被 `ax.set_title()` 替换，并且有 `ax.get_title()` 仅仅用于获取标题。坐标轴对象恰好也有一个 `title` 属性，仅用于访问标题，类似于 `get_title()` 方法。许多 matplotlib 方法可以归类为*获取器*或*设置器*，就像这些标题方法一样。绘图方法及其逻辑则不同。后续的 `ax.plot()` 调用不会覆盖先前的调用，并且没有相同的获取器和设置器形式。有一个 `plot()` 方法，但没有单个 `plot` 属性被修改。无论绘制了什么都可以被检索或获取（getter'd？），但这更复杂且很少必要。使用下面的代码查看两次调用 `plot()` 和两次调用 `set_title()` 会发生什么。第二个打印语句表明第二次调用 `set_title()` 会覆盖标题属性，但第二次绘图不会使第一次无效。

```
python
x = np.linspace(0,1,2)
fig, ax = plt.figure(figsize = (8,4)), plt.axes()
ax.plot(x, x)
ax.plot(x, 1 - x)
ax.set_title("My Chart")
print(ax.title)
print(ax.get_title())  # Similar to above line
ax.set_title("My Wholesome Chart")
print(ax.get_title())  # long
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_15_0.png)

坐标轴方法 `set_xlim()` 和 `get_xlim()` 的行为与 `set_title()` 和 `get_title()` 完全一样，但请注意没有可以通过 `ax.xlim` 简单访问的属性，因此获取器和设置器的存在是更基本的模式。¹

## 1.2 混合接口

你也可以混合接口。使用 `plt.gca()` 获取当前坐标轴。使用 `plt.gcf()` 获取当前图形。

```
x = np.linspace(0,1,2)
plt.plot(x,x)
plt.title("My Chart")

ax = plt.gca()
print(ax.title)

ax.plot(x, 1 - x)
ax.set_title('My Wholesome Chart')
print(ax.title)
```

> ¹获取器和设置器被认为是过时的。直接访问属性更符合 Python 风格，但 matplotlib 尚不支持这一点。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_16_0.png)

在上面的例子中，我们从 MATLAB 开始，然后转换为面向对象。我们也可以反向进行，尽管这并不总是理想的，尤其是在使用子图时。下面，我们从图形和坐标轴对象开始，然后使用 axvline() 函数（在坐标轴上产生垂直线）恢复到 MATLAB 风格，关闭坐标轴线和标签，然后保存图形。如果你将 plt.axvline() 替换为 ax.axvline()，plt.axis() 替换为 ax.axis()，fig.savefig() 将与 plt.savefig() 做同样的事情，这个图形看起来不会改变。

```
python
# OOP Start
fig, ax = plt.figure(figsize = (8,5)), plt.axes()

x = np.linspace(0,100,2)
ax.plot(x, x, color = 'gray')

ax.set_xlim([0,100])
ax.set_ylim([0,100])

# Back to pyplot functions
for i in range(101):
    plt.axvline(i,0, i / 100, color = 'C' + str(i))
    plt.axvline(i, i/100, 1, color = 'C' + str(i+5))

plt.axis('off')
plt.savefig('colorful.pdf')
```

Matplotlib 也集成到 pandas 中，Series 和 DataFrame 对象都有一个 plot() 方法，以及其他功能。有优秀的文档可用。这些绘图可以与面向对象接口混合使用。你可以使用一个绘图方法，并将适当的坐标轴对象作为参数指定。下面我们导入鸢尾花数据集，并使用坐标轴方法和 pyplot 函数的混合制作一个箱线图。

> 2https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html

![](img/42c9ac4ba8df2a95636e0731bc97be6f_17_0.png)

```
python
from sklearn.datasets import load_iris
data = load_iris()['data']
df = pd.DataFrame(data)

fig, ax = plt.figure(), plt.axes()

df.plot.box(ax = ax)
ax.yaxis.grid(True)
ax.xaxis.grid(False)

plt.tight_layout()
plt.savefig('irisbox.pdf')
```

irisbox.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_17_1.png)

上述功能非常方便，尤其是在使用子图时，每个子图都将有自己的坐标轴对象，正如我们稍后将看到的那样。

## 第一章 面向对象接口

## 第二章

## 坐标轴外观、刻度与网格

### 2.1 坐标轴比例与范围

最基本的绘图是空图。

```python
fig, ax = plt.figure(), plt.axes()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_20_0.png)

你会注意到，默认情况下绘制的是数据点 (0,0) 和 (1,1) 之间的方形区域。然而，该图默认并非正方形。也就是说，*纵横比*（即高度与宽度的比率）不为1。这可以通过坐标轴方法 `set_aspect()` 来更改。要实现等比例缩放，请使用 `ax.set_aspect('equal')` 或 `ax.set_aspect(1)`。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect('equal')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_21_0.png)

正如我们在第一章中已经介绍的，$x$ 和 $y$ 的范围可以通过坐标轴方法 `set_xlim()` 和 `set_ylim()` 进行调整，它们接受一个包含最小值和最大值的序列。如果你没有显式设置范围，matplotlib 会根据数据自动设置范围。你可以通过获取方法 `get_xlim()` 和 `get_ylim()` 来检索这些范围。下面的程序同时使用了这两种方法。我们绘制了几条线，每次调用绘图后，matplotlib 都会静默地更新坐标轴范围。使用 `fill_between()` 方法（该方法在定义的区域内创建颜色填充）来显示不断扩大的范围。颜色由 matplotlib 自动选择，因为我没有显式指定颜色值。

```python
fig, ax = plt.figure(), plt.axes()

for i in range(1,4):
    ax.plot([0,i], [i,i])
    bottom_y, top_y = ax.get_ylim()
    left_x, right_x = ax.get_xlim()
    ax.fill_between(x = [left_x,right_x],
                    y1 = bottom_y,
                    y2 = top_y,
                    alpha = 0.5/i)

# 防止范围自动进一步拉伸
# 最后一次 fill_between 会再次拉伸范围
ax.set_ylim(bottom_y, top_y)
ax.set_xlim(left_x, right_x)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_22_0.png)

如果你的坐标轴范围限制过于严格，绘图元素就会被裁剪掉。如果你希望绘图元素突破坐标轴的末端，溢出到外部的图形空间中，可以通过在相应的方法中设置 `clip_on = False` 来实现。下面，我们使用 `ax.plot()` 创建两个圆，并设置严格的 x 轴范围。第一个蓝色的圆，如果范围更宽松，它会向左延伸得更远。默认情况下，它被裁剪了，所以我们只看到半个圆。在下一次调用 `ax.plot()` 时，我们创建一个橙色的圆，并设置 `clip_on = False`。结果，该圆向右延伸，超出了坐标轴范围，进入了剩余的图形空间。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(1)

# 创建一个单位圆
u = np.linspace(0, 2*np.pi, 100)
x = np.cos(u)
y = np.sin(u)

# 默认，clip_on = True
ax.plot(x-1, y)

# 未裁剪，延伸超出坐标轴
ax.plot(x+1, y, clip_on = False)

ax.set_xlim(-1, 1)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_23_0.png)

### 2.2 坐标轴线与边框

你可能习惯于没有方框包围的图表。那些默认包含的、包围图表的线被称为*边框*。如果你习惯于典型的 *x* 轴和 *y* 轴线（位于 *y* = 0 和 *x* = 0，就像大多数数学教科书中的图表那样），默认的边框可能也会显得突兀。在本节中，我们将介绍如何修改它们。

首先，你可以直接用 `ax.axis('off')` 消除所有元素。我们在第一章中看到过 `plt.axis('off')` 的类似用法，当时是在一个交替使用 pyplot 函数和面向对象方法的程序中。下面是一个简单的图表，除了标题外空无一物，通过消除坐标轴线和标签变得更加空旷。作为参考，右侧是如果程序中不包含 `ax.axis('off')` 时的相同图表。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_title("Where did everyone go?")
ax.axis('off')
```

no-axis.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_23_1.png)

接下来，我们可以通过 `ax.spines` 访问和修改特定的边框，它返回一个有序字典。使用相应的键访问特定的边框："left"、"right"、"top" 或 "bottom"。可以通过向 `set_visible()` 传递相应的布尔值来切换边框的显示或隐藏。

```python
for spine in 'bottom', 'top', 'left', 'right':
    fig, ax = plt.figure(), plt.axes()
    ax.set_title("No " + spine.title() + " Spine")
    ax.spines[spine].set_visible(False)
    plt.show()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_24_0.png)

其他边框修改可能包括它们的宽度和颜色。同样，我们访问特定的边框，然后使用设置方法，特别是 `set_color` 和 `set_linewidth`。

```python
fig, ax = plt.figure(), plt.axes(facecolor = 'lightyellow')
ax.set_title("Thick Spines")
for spine in 'bottom', 'top', 'left', 'right':
    ax.spines[spine].set_color('black')
    ax.spines[spine].set_linewidth(4)
ax.set_xlim(0,1)
ax.set_ylim(0,1)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_24_1.png)

很容易让人误以为边框仅仅是包围图表的方框的组成部分。但如果我们用 `set_position` 方法修改它们，它们就不必包围图表了。下面，我们通过向 `set_position` 传递 'zero'，将底部边框设置为沿通常的 x 轴，将左侧边框设置为沿通常的 y 轴。右侧和顶部的边框被移除。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_title("Zero Spines")
ax.plot([-1,1], [-1,1])
for spine in 'top', 'right':
    ax.spines[spine].set_visible(False)
for spine in 'bottom', 'left':
    ax.spines[spine].set_position('zero')
```

zero-spines.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_25_1.png)

我们可以更进一步，通过一些巧妙的绘图在坐标轴线的末端添加箭头。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_title("Zero Spines and Arrows")
ax.plot([-1,1], [-1,1])
for spine in 'top', 'right':
    ax.spines[spine].set_visible(False)
for spine in 'bottom', 'left':
    ax.spines[spine].set_position('zero')

# 获取当前范围
xlims = ax.get_xlim()
ylims = ax.get_ylim()

# 添加箭头
ax.plot(xlims[1], 0, ">k", clip_on = False)
ax.plot(0, ylims[1], "^k", clip_on = False)

# 将范围恢复到添加箭头之前
ax.set_xlim(xlims)
ax.set_ylim(ylims)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_26_0.png)

刻度标签确实使上面的图表显得杂乱。这可以在我们介绍完第 2.3 节后解决。Knaflic (2015) 建议移除顶部和右侧边框，作为简化图表、移除不必要图表边框的必要步骤。我认为这一点值得商榷。我习惯于默认的边框包围数据。移除它们可能显得不整洁，好像图表的内容可能会溢出到页面上，或者仿佛图表现在没有任何围栏，容易受到“入侵者”的影响。坐标轴线上的箭头会微妙地促使读者想象绘图区域之外发生的事情。我不喜欢这样，例如，如果我不想给人留下时间序列图中的线性趋势会延续到未来的印象。

### 2.3 刻度

关于刻度的重要坐标轴方法有 `set_xticks`、`set_xticklabels` 以及对应的 y 轴方法。也可以使用通用的 `set_ticks` 和 `set_ticklabels`，通过 `ax.xaxis` 或 `ax.yaxis` 作为坐标轴（而非坐标系）方法来调用。下面进行了演示，首先传入一个刻度位置数组，然后是相应的标签。我使用 LaTeX 字符串来标记刻度。这里，它允许使用分数而不是小数作为刻度标签，使 y 轴更美观。在 x 轴上，我们可以在 x = π 处给出一个合适的 π 标签。

```python
x = np.linspace(0, np.pi * 2, 100)

fig, ax = plt.figure(), plt.axes()
ax.plot(x, np.sin(x))

# Y 轴
ax.set_yticks( [-0.5, 0, 0.5] )
ax.set_yticklabels( [r"$-\frac{1}{2}$", 0,  r"$\frac{1}{2}$"] )

# X 轴
ax.xaxis.set_ticks([np.pi])
ax.xaxis.set_ticklabels([r"$\pi$"])
```

ticks1.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_27_0.png)

## 2.3. 刻度

要完全移除刻度，只需向 `set_ticks()` 传递一个空数组。要自定义坐标轴刻度及其标签的外观，请使用 `set_tick_params` 坐标轴方法。参数包括 `direction`、`width`、`length`、`color`、`pad`、`rotation`、`labelsize`、`labelcolor`。

想象一把测量尺，每英寸都有刻度，更小的间隔处有更小的刻度。到目前为止，我们的刻度缺乏那种深度，但实际上我们可以在 matplotlib 中使用两个刻度级别：主刻度和次刻度。默认情况下，次刻度不显示。

要开始探索这些进一步的自定义，你需要导入额外的格式化器和/或定位器。对于下面的内容，你必须导入 `MultipleLocator`，运行 `from matplotlib.ticker import MultipleLocator`。

```python
heights = pd.Series( {'Shaq': 7 + (1/12),
                       'Yao Ming': 7.5,
                       'Delle Donne': 6 + (5/12)})

fig, ax = plt.figure(figsize = (4,7)), plt.axes()

heights.plot.bar(ax = ax,
                 color = ['#FDB927', '#BA0C2F', '#0C2340'],
                 edgecolor = ['#552583', '#041E42', '#C8102E'],
                 linewidth = 2)
# https://teamcolorcodes.com/
# LA Lakers and Houston Rockets and DC Mystics

# Get rid of ticks on x-axis, rotate text
ax.xaxis.set_tick_params(length = 0, which = 'major',
                         rotation = 0)

ylim0, ylim1 = 0,8
ax.set_ylim([ylim0, ylim1])

ax.set_yticks(range(ylim0, ylim1+1))
#ax.yaxis.set_major_locator(MultipleLocator(1))

ax.yaxis.set_minor_locator(MultipleLocator(1/12))
ax.yaxis.set_tick_params(length = 1, which = 'minor')
ax.yaxis.set_tick_params(length = 2, which = 'major')

ax.set_ylabel("Height (feet)")
ax.set_title("Pro Basketball Players are Tall")
```

主刻度可以很容易地通过 `set_ticks` 及其变体来设置。尽管如此，`MultipleLocator` 和其他定位器对于设置主刻度很有用，无需费心处理坐标轴限制的细节。

对于像 sin $x$ 这样的函数，刻度最自然地放置在 $\pi$ 的倍数处。这可以通过以下方式实现。

```python
x = np.linspace(0, np.pi * 2, 100)

fig, ax = plt.figure(), plt.axes()
ax.plot(x, np.sin(x))

ax.xaxis.set_major_locator(MultipleLocator(np.pi))
```

确实，你可以通过直接使用 `ax.set_xticks([0, np.pi, 2*np.pi])` 来避免定位器类的复杂性。对于如此简单的绘图，就这样做。假设你将刻度设置到 $3\pi$。那么你就将绘图的 $x$ 轴限制扩展到了数据之外。因此，你需要了解你的数据，以便手动进行正确的刻度调整。如果你将使用相同的代码处理不同的数据集，使用无需细节的 `MultipleLocator` 会更容易，你仍然可以依赖限制默认值或独立调整它们。

接下来，你可能想要更改刻度的位置。默认情况下，$x$ 轴刻度在底部，$y$ 轴刻度在左侧。你可以使用坐标轴方法修改这些位置。例如，在时间序列数据中，你可能更喜欢将 $y$ 轴刻度放在右侧。时间向右流逝，将刻度放在右侧有助于强调这种移动。这可以通过 `set_ticks_position('right')` 或更简洁的 `tick_right()` 来实现。后者也接受 `'left'`、`'bottom'` 和 `'top'` 参数。每个都有一个缩写方法，如 `tick_left()`。

```python
fig, ax = plt.figure(), plt.axes()
x = np.arange(10, 30, 1)
y = np.random.normal(size = len(x))
ax.plot(x,y)

# set what ticks are shown
ax.xaxis.set_ticks(x)

# move the ticks
ax.yaxis.tick_right()
ax.xaxis.set_ticks_position('top')

ax.set_title("Some Plot")
```

## 2.4 网格线

在绘图中包含网格线通常是不被鼓励的（Knaflc 2015, Schwabish 2021）。这是不会带来愉悦感的杂乱。也许我们可以到此为止，指示运行 `ax.grid(False)`，如下面的代码所示（或者依赖于自动执行此操作的样式，如默认样式）。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,10,100)
ax.plot(x, np.cos(x)**3)
ax.grid(False)
```

这似乎确实比下面的情况更可取，但它几乎算不上是令人憎恶的。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,10,100)
ax.plot(x, np.cos(x)**3)
ax.grid(True)
```

作为一种折衷方案，你可以为单个坐标轴包含网格线。如果你想强调数据中存在轻微的趋势，那么 y 轴网格线可以帮助将这种模式呈现给眼睛。下面我们绘制带有和不带有最佳拟合线和网格线的图表。坐标轴网格线可以通过使用 `ax.xaxis.grid()` 和 `ax.yaxis.grid()` 独立切换。

```python
fig, ax = plt.figure(), plt.axes()

x = np.linspace(0, 10, 100)
y = 10 + .2*x
points = y + np.random.normal(size = len(x))
ax.scatter(x,points)

ax.set_ylim(0,30)
ax.set_xticks([])
```

```python
fig, ax = plt.figure(), plt.axes()

x = np.linspace(0,10, 100)
y = 10 + .2*x
points = y + np.random.normal(size = len(x))
ax.scatter(x,points)

ax.set_ylim(0,30)
ax.set_xticks([])

# Add grid and line of best fit
ax.yaxis.grid(True)
ax.plot(x, y, color = 'black')
```

我们在第 2.3 节中学到的关于定位刻度的知识可以在这里重新应用，如下面的示例所示。网格线和刻度的位置可以通过 `set_major_locator()` 和 `set_minor_locator()` 方法来设置。`ax.grid()` 用于显示网格线，但请注意它有一个参数 `which`。`which` 的默认值是 `'major'`。要包含次网格线，必须显式创建那些次刻度（至少在默认样式下），然后必须使用 `ax.grid(True, which = 'minor')` 或对于单个坐标轴使用 `ax.xaxis.grid(True, which = 'minor')` 等来切换网格线。

```python
fig, ax = plt.figure(), plt.axes()
ax.xaxis.grid(False)
ax.yaxis.grid(True, linewidth = 3)
ax.yaxis.grid(True, which = 'minor', linewidth = 0.5)
ax.yaxis.set_minor_locator(mpl.ticker.AutoMinorLocator())
```

```python
fig, ax = plt.figure(), plt.axes()
ax.xaxis.grid(False)
ax.yaxis.grid(True, linewidth = 3)
ax.yaxis.grid(True, which = 'minor', linewidth = 0.5)
ax.yaxis.set_minor_locator(mpl.ticker.MultipleLocator(.1))
```

# 第 3 章

## 绘图元素和坐标系

本章可以被匆忙的读者跳过。我包含它是为了建立一些关于基本绘图元素的词汇，然后讨论可以在单个绘图中使用的不同坐标系——不是极坐标与笛卡尔坐标，而是数据坐标与图形坐标。坐标系在未来的章节中确实会反复出现。

### 3.1 图元和容器

一旦你有了你的图形和坐标轴对象，你就会想要向它们添加实际的绘图元素，折线图的线，条形图的条，注释等。我们在第 1 章中已经这样做了，创建了折线图。在 matplotlib 中，这些元素属于 Artist 类，这是一个非常通用的基类。Artist 对象基本上就是你一直游在其中的水——你可能只是没有注意到它。Artist 对象可以是图元或容器。容器包括背景项目，如图形和坐标轴对象。图元是绘图的核心，比如通过调用 `ax.plot()` 创建的线。重要的图元 Artist 对象包括 `Line2D`、`Patches` 和 `Text`。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(1)

# Patches
rect = plt.Rectangle(xy = (0.2, 0.2),
```

## 第三章 元素与坐标系

```python
rect = plt.Rectangle((0.2, 0.2),
                      width = 0.6,
                      height = .6,
                      facecolor = 'C0',
                      edgecolor = 'C1')
patch = ax.add_artist(rect)

# Lines
x, y = [0.5, 0.5], [0, 1]
line, = ax.plot(x, y)
lines = ax.plot(y,x)

# Text
text = ax.text(0.2, 0.8, 'Matlotlib', size = 13)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_37_0.png)

上面代码中可能不寻常的地方在于，我们没有简单地运行 `ax.plot(x, y)`。相反，我们实际上将绘图调用赋值给了一个变量，`line, = ax.plot(x,y)`。通常，这并非必要，但这允许我们在程序的后续部分引用同一个对象。`plot` 方法创建了一个 `Line2D` 对象的元组。在这个例子中，该元组只包含一个项目，并被赋值给变量 `line`。

既然我们有了 `line` 这个对象，我们就可以获取其属性或进行更改。你可以使用 `get_color()` 方法获取颜色，或使用 `set_color()` 方法更改颜色。你甚至可以使用 `line.remove()` 移除绘图元素。这些都是比较小众的用法。然而，我们稍后将在迭代居中文本时使用 `remove()`。我们还将频繁使用 `get_window_extent()` 艺术对象方法来帮助在绘图中布置对象。

### 3.1.1 使用 zorder 排序

#### 默认排序

默认情况下，文本绘制在线条之上，线条绘制在图形元素（如 `fill_between()` 创建的填充区域）之上。在这三个类别中的每一个内部，程序中后创建的对象会绘制在先前创建的对象之上。`zorder` 参数可用于创建不同的排序。`zorder` 值较大的对象会被排列在更靠前的位置。

首先，我们创建并绘制对象，不为任何对象指定 `zorder`，以观察默认行为。我们还使用 `get_zorder()` 打印每个对象的 `zorder`。文本的 `zorder` 为 3，线条的 `zorder` 为 2，每个图形对象的 `zorder` 为 1。注意 `patch1` 和 `patch2` 具有相同的 `zorder`，但红色的 `patch2` 在程序中添加得更晚，因此它绘制在绿色的 `patch1` 之上，就好像 `patch1` 的 `zorder` 更低一样。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_xlim(0,1)
ax.set_ylim(0,1)
ax.set_xticks([])
ax.set_yticks([])

# make colors
green = (.9, .99, .9)
blue = (.9, .9, .99)
red = (.99, .9, .9)

# Text with default zorder of 3
text = ax.text(0.5, 0.5, "Hello, world!",
               size = 30,
               ha = 'center',
               va = 'center')

# Lines with default zorder of 2
line1 = ax.axvline(0.65,
                   linewidth = 10,
                   color = blue)
line2 = ax.plot([0.35, 0.35], [.05, .95],
                linewidth = 10,
                color = blue)

# Patches with default zorder of 1
patch1 = ax.fill_between([0,1], 0.45, .55,
                         facecolor = green,
                         edgecolor = 'black')
patch2 = ax.fill_between([.48,.52], 0, 1,
                         facecolor = red,
                         edgecolor = 'black',
                         linewidth = 2)

# Check zorders
print(text.get_zorder())
print(line1.get_zorder())
print(line2[0].get_zorder())
print(patch1.get_zorder())
print(patch2.get_zorder())
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_39_0.png)

#### 自定义排序

然后，我们反转排序顺序。

```python
fig, ax = plt.figure(), plt.axes()

print(fig.get_zorder())
print(ax.get_zorder())

for i in [0, 0.25, .5, .75]:
    t = ax.fill_between([i, 1], 0.4 - i/10, .6 - i/20,
                        zorder = 1 - i)
    print(t.get_zorder())

ax.set_xlim(0,1)
ax.set_ylim(0,1)
```

### 3.1. 图元与容器

![](img/42c9ac4ba8df2a95636e0731bc97be6f_40_0.png)

#### 坐标轴与刻度排序

请注意，默认情况下，网格线被排列在添加到绘图中的艺术对象之下，无论显示网格线的调用放在何处。这可以使用 `ax.set_axisbelow()` 来更改，该方法也会重新排序刻度。`XAxis` 和 `YAxis` 可以使用 `set_order()` 坐标轴方法独立排序。

```python
fig, ax = plt.figure(), plt.axes()
for i in [0, 0.25, .5, .75]:
    ax.fill_between([i,1], 0.3 - i/10, .7 - i/20,
                    zorder = 2-i)
ax.grid(True, linewidth = 3)
ax.set_xlim(0,1)
ax.set_ylim(0,1)
print(ax.get_zorder())
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_41_0.png)

```python
fig, ax = plt.figure(), plt.axes()
for i in [0, 0.25, .5, .75]:
    ax.fill_between([i,1], 0.3 - i/10, .7 - i/20,
                    zorder = 2-i)
ax.grid(True, linewidth = 3)
ax.set_xlim(0,1)
ax.set_ylim(0,1)
ax.set_axisbelow(False)
print(ax.get_zorder())
```

front-axes.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_41_1.png)

### 3.2. 坐标系与变换 33

```python
fig, ax = plt.figure(), plt.axes()
for i in [0, 0.25, .5, .75]:
    ax.fill_between([i,1], 0.3 - i/10, .7 - i/20,
                    zorder = 2-i)
ax.grid(True, linewidth = 3)
ax.set_xlim(0,1)
ax.set_ylim(0,1)
ax.xaxis.set_zorder(3)
```

front-xaxis.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_42_0.png)

### 3.2 坐标系与变换

到目前为止，我们一直在使用数据坐标，你可能甚至没有意识到还可能存在其他坐标系。当我们在点 (0,0) 和 (1,1) 之间绘制一条线时，我们指的是通常 xy 平面中的值。但通过使用变换，我们也可以根据坐标轴、图形和显示坐标进行绘图。在坐标轴坐标中，(0,0) 是坐标轴的左下角，(1,1) 是右上角。类似地，在图形坐标中，(0,0) 是图形的左下角，(1,1) 是右上角。我们不会介绍第四种类型，即显示坐标，它是像素坐标系统（针对某些后端）。matplotlib 文档告诫说，你应该很少使用显示坐标。然而，显示坐标是从一个系统转换到另一个系统时必要的恶。请注意，在引用显示坐标系统后，不要操作图形或坐标轴的尺寸，否则可能会遇到意外行为。

下面的绘图展示了一组使用坐标轴坐标的绘图调用，然后是一组使用图形坐标的调用，最后是一个使用数据坐标的调用。

```python
fig, ax = plt.figure(facecolor = 'lightgray'), plt.axes()

ax.plot([0, 1], [0, 1],
        linewidth = 3,
        transform = ax.transAxes,
        label = 'axes')

ax.plot([0, 1], [0, 1],
        color = 'C1',
        linewidth = 1,
        transform = fig.transFigure,
        clip_on = False,
        label = 'figure')

ax.plot([0, 1], [0, 1],
        color = 'C2',
        linestyle = 'dashed',
        clip_on = False,
        label = 'data')

ax.set_xlim(0,2)
ax.legend()
```

coords.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_43_0.png)

### 3.2. 坐标系与变换 35

当你希望放置位置独立于数据时，坐标轴和图形坐标通常很有用，也许是为了通过使用 0.5 的坐标轴坐标来强制某些内容保持在绘图的中心。下面，我们利用这一点将消失点设置在垂直中点。

```python
fig, ax = plt.figure(), plt.axes()
ax.axis('off')
# lines to horizon
for i in np.linspace(0,1,50):
    ax.plot([i,.5], [0.00, .5],
            transform = ax.transAxes,
            linewidth = 2,
            zorder = 10-(i-0.5)**2)

# fill bottom half
green = (.1, .5, .1)
ax.fill_between(x = (0,1),
                y1 = 0,
                y2 = 0.5,
                transform = ax.transAxes,
                color = green)

# fill top half
ax.fill_between(x = (0,1),
                y1 = 0.5,
                y2 = 1,
                transform = ax.transAxes,
                color = 'lightblue')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_44_0.png)

我们可以使用适当的变换对象将一个点或一系列点从一个坐标系转换到另一个坐标系。

## 3.3 使用窗口范围

`ax.transData.transform([x,y])` 将 x,y 从数据坐标转换为显示坐标。只需将 `ax.transData` 替换为 `ax.transAxes` 或 `fig.transFigure`，即可将坐标从相应的坐标系转换为显示坐标。反向转换则通过反转变换实现——`ax.transData.inverted().transform([x,y])`。要从数据坐标转换到图形或坐标轴坐标，可以先转换到显示坐标作为中间步骤。例如，`ax.transData.inverted().transform(ax.transAxes.transform([0.5, 0.5]))` 返回坐标轴窗口中心的数据坐标。下面的示例将其分解为两个步骤。同样请注意，所有绘图操作都是在设置紧凑布局和设置坐标轴限制之后进行的，以避免图形尺寸调整并危及我们坐标转换的可靠性。

```python
# 绘图设置
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0, 2*np.pi)
sin, = ax.plot(x, 3*np.sin(x))
ax.set_xlim(0, 10)
ax.set_ylim(-4, 6)
fig.tight_layout()

# 使用坐标轴坐标的垂直线
middle = [0.5, 0.5]
bottom_half = [0, 0.5]
ax.plot(middle, bottom_half,
        transform = ax.transAxes)

# 使用数据坐标继续垂直线
mid_in_display = ax.transAxes.transform([0.5, 0.5])
mid_in_data = ax.transData.inverted().transform(
    mid_in_display)
top_mid_in_display = ax.transAxes.transform([0.5, 1])
top_mid_in_data = ax.transData.inverted()\
    .transform(top_mid_in_display)
x = mid_in_data[0], top_mid_in_data[0]
y = mid_in_data[1], top_mid_in_data[1]
ax.plot(x, y, linestyle = 'dashed')

# 使用图形坐标的水平线
top_wave_display = ax.transData.transform([np.pi/2, 3])
top_wave_figure = fig.transFigure.inverted()\
    .transform(top_wave_display)

y = top_wave_figure[1],  top_wave_figure[1]
ax.plot([0,1], y,
        transform = fig.transFigure,
        linestyle = 'dotted',
        clip_on = False)
```

另一个有用的方法是 `get_window_extent()`，它允许你找到添加到绘图中的某个对象的边界框（包围矩形的角点坐标）。例如，这可以用来找到注释开始或结束的显示坐标。与上一节一样，请注意，如果对图形大小、坐标轴限制或使用的画布进行更改，结果将不会更新且不准确。该方法还需要一个渲染器。其技术原因可以暂时搁置。要么先包含 `fig.canvas.draw()`，这样渲染器就已经被缓存，要么在调用 `get_window_extent()` 时包含参数 `renderer = fig.canvas.get_renderer()`。下面是一个简单的例子。我们以通常的方式使用坐标轴方法 `ax.text()` 创建一个文本对象，但我们采取了非典型的步骤，将该对象赋值给一个变量。在下面的代码中，该变量被命名为 `center_text`，然后我们调用 `get_window_extent()` 作为 Text 方法，或者更抽象地说是 Artist 方法。

```python
fig, ax = plt.figure(), plt.axes()

center_text = ax.text(0.5, 0.5,
                       'centered text',
                       ha = 'center')

fig.canvas.draw()
box = center_text.get_window_extent()
data_box = ax.transData.inverted().transform(box)

# 左边界
ax.axvline(data_box[0][0],
           color = 'green',
           linestyle = 'dashed')

# 右边界
ax.axvline(data_box[1][0],
           color = 'black')
```

那么这有什么用呢？一个格式化的标题可以代替图例，有助于减少杂乱。这有助于我们响应 Schwabish 2021 的号召，直接标注数据，并尽可能避免使用图例。在下面的折线图中，考虑到标题中的颜色编码，图例是不必要的。我们不是使用典型的 `ax.set_title()` 来创建标题，而是使用一系列 `ax.text()` 调用。之所以需要多个，是因为单个 Text 对象无法拥有多种颜色。`ha` 参数用于水平对齐，这将在后面的章节中更详细地介绍。通过使用 `ha = 'left'`，文本将从给定的 $x$ 和 $y$ 坐标开始。

```python
x_len = 200
x = range(0, x_len)

# 创建一个从0开始的高斯随机游走
start = np.zeros(1)
y1 = np.concatenate([start,np.random.normal(0, 1, x_len-1)]).cumsum()
y2 = np.concatenate([start,np.random.normal(0, 1, x_len-1)]).cumsum()

# 开始绘图
fig, ax = plt.figure(figsize = (7,5)), plt.axes()
fig.canvas.draw()

# 添加颜色参数以使默认值明确
ax.plot(x, y1, color = 'C0')
ax.plot(x, y2, color = 'C1')

# 手动调整
shift = .099814 # 标题在x轴上的起始位置
y_level = 1.02
transform = ax.transAxes # 使用坐标轴坐标

t1 = ax.text(shift, y_level, 'Stock Performance:',
             transform = transform,
             ha = 'left',
             fontsize = 13,
             color = 'black')

# 获取文本结束的位置
x_pos = t1.get_window_extent()\
        .transformed(transform.inverted()).x1

t2 = ax.text(x_pos, y_level, ' GenericCo',
             transform = transform,
             ha = 'left',
             fontsize = 13,
             color = 'C0')

x_pos = t2.get_window_extent()\
        .transformed(transform.inverted()).x1

t3 = ax.text(x_pos, y_level, ' &',
             transform = transform,
             ha = 'left',
             fontsize = 13,
             color = 'black')

x_pos = t3.get_window_extent()\
        .transformed(transform.inverted()).x1

t4 = ax.text(x_pos, y_level, ' PerfunctoryInc',
             transform = transform,
             ha = 'left',
             fontsize = 13,
             color = 'C1')

x_pos = t4.get_window_extent()\
        .transformed(transform.inverted()).x1

# 比较到边缘的距离
# 相等意味着完美居中
print(shift, 1-x_pos)
```

multicolor-title.py

# 第4章：文本与标题

## 4.1 简单标题

正如我们在第1章中学到的，我们可以使用坐标轴方法 `set_title()` 添加标题。只需将你选择的字符串作为参数传递即可。对于多行标题，请记住可以在字符串中使用 `\n` 来开始新行。常见的可选参数包括 `color`、`fontsize`、`weight` 和 `loc`。

颜色将在第6章中讨论，但开始时你可以简单地使用任何不太奇特的颜色名称作为字符串。

`fontsize`（或 `size`）可以是一个数字，也可以从 'small'、'medium' 或 'large' 中选择，并且 'small' 和 'large' 可以通过 'x-' 或 'xx-' 前缀来加强。类似地，`weight`（或 `fontweight`）可以是一个数字，也可以从 'bold' 或 'light' 等选项中选择。

`loc` 决定标题的位置，可以是 'left'、'center' 或 'right'。在默认样式中，默认值将是 'center'。你可能更喜欢使用 'left' 来匹配 Google Sheets 的默认设置（从而与我在行业中看到的绝大多数图表相匹配）。`pad` 控制标题与坐标轴顶部之间的间距。

```python
x = np.linspace(0,2,2)
fig, ax = plt.figure(), plt.axes()

ax.plot(x,x)
ax.set_title("Title\n(with Padding)",
          fontsize = 'xx-large',
          weight = 'bold',
          color = 'purple',
          loc = 'left',
          pad = 10)
```

实际上，一个图表可以为每个 `loc` 值设置一个标题。

```python
x = np.linspace(0,2,2)
fig, ax = plt.figure(), plt.axes()

ax.plot(x,x)
ax.set_title("Left Title",
            loc = 'left')
ax.set_title("Right Title",
            loc = 'right')
ax.set_title("I won't be long for this world.",
           loc = 'center')

# 这只会覆盖上面的中心标题
ax.set_title("Center Title")
```

## 4.2 文本与放置

Matplotlib 提供了 `text` 方法，它既可以作为图形方法，也可以作为坐标轴方法。让我们先通过一些代码来理解它们的功能。两者都接受 `$x$` 和 `$y$` 位置作为前两个参数，然后是一个字符串。图形方法等同于使用坐标轴方法并转换为图形坐标。

```python
fig, ax = plt.figure(), plt.axes()

ax.set_xlim([0,10])
ax.set_ylim([0,10])

fig.text(0.5, 0.5, 'Figure Text')
ax.text(0.5, 0.5, 'Axes Text')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_52_0.png)

我们立刻看到，尽管传递了相同的 `$x$` 和 `$y$` 位置值，图形方法和坐标轴方法放置文本的方式却不同。默认情况下，图形方法使用“图形”坐标，其中 (0,0) 是左下角，(1,1) 是右上角。坐标轴方法默认使用 `$x$` 和 `$y$` 数据坐标。我们稍后会修改这一点。

一个更常见的关注点是文本的对齐方式。图形和坐标轴文本方法都包含 `verticalalignment` 和 `horizontalalignment` 参数，可以缩写为 `va` 和 `ha`。默认情况下，文本被放置使得给定坐标位于文本的左下角。

```python
fig, ax = plt.figure(), plt.axes()
x, y = 0.5, 0.5
ax.scatter([x], [y])
ax.text(x,y, 'text', fontsize = 20)
ax.axis('off')
```

对于垂直对齐，选项有 'top'、'bottom' 或 'center'。对于水平对齐，选项有 'left'、'right' 或 'center'。上面演示的默认值是 'bottom' 和 'left'。这确实导致文本位于坐标点的上方和右侧，这可能会令人困惑，但其解释是坐标点位于文本的左下角。可能的对齐方式如下图所示。

```python
fig, ax = plt.figure(), plt.axes()

x1, x2, y = 0.49, 0.51, 0.5
ax.scatter([x1,x2], [y,y])

va_options = ['top', 'bottom', 'center']
ha_options = ['left', 'right', 'center']

counter = 0 # for color cycling
for va in va_options:
    for ha in ha_options:
        # first letter of each option
        label = va[0] + "-" + ha[0]

        # assign label to point
        x = x1
        if 'c' in label:
            x = x2

        ax.text(x, y,
                label,
                va = va,
                ha = ha,
                fontsize = 20,
                color = 'C'+str(counter))
        counter += 1

ax.axis('off')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_55_0.png)

文本可以通过 `rotation` 参数进行旋转。默认情况下，绘图不是正方形的——纵横比（y 单位与 x 单位的比率）不是 1。这意味着由 y = x 创建的 45 度线实际上并不是以 45 度绘制的。然而，根据 `rotation` 参数，旋转 45 度的文本是以 45 度绘制的——该角度不会根据纵横比进行转换。在后面的第 10.1 节中，我将更详细地介绍如何使用一些三角函数来获得精确的角度，如果你想考虑纵横比，将文本倾斜到某个角度。

```python
x = np.linspace(0,10)
fig, ax = plt.figure(), plt.axes()
ax.plot(x,x)
ax.set_aspect(2)
ax.text(5,5,
        'Hello, world!',
        rotation = 45)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_55_1.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_56_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_56_1.png)

### 4.2.1 数字的文本格式化

这里我插入了一个关于 Python 中数字格式化的子章节。严格来说，这与 matplotlib 无关。不过，有时你希望你的文本注释或标题包含格式特定的数字，你会希望 Python 来处理，而不是手动完成。你可能希望使用逗号作为千位分隔符（更易读的 1,000,000 而不是 1000000），你可能希望有前导零（01 而不是 1），或者你可能希望有货币符号（$2 而不是 2）。下表演示了如何使用 `str.format` 来实现这一点。

| 代码 | 输出 |
|---|---|
| `'{:,}'.format(10**6)` | `'1,000,000'` |
| `'${:,.2f}'.format(10**6)` | `'$1,000,000.00'` |
| `'{:0>3.0f}'.format(1)` | `'001'` |
| `'{:>3.0f}'.format(1)` | `' 1'` |
| `'${:0>4.0f}'.format(1)` | `'$0001'` |
| `'{:+,.1f}'.format(1000)` | `'+1,000.0'` |
| `'{:0<+4,.1f}'.format(-1)` | `'-1.0'` |
| `'{:0<5.0f}'.format(1)` | `'10000'` |
| `'{:0<5,.0f}'.format(1)` | `'10000'` |
| `'{:0<8,.0f}'.format(1000)` | `'1,000000'` |
| `'{:.0e}'.format(10.1**6)` | `'1e+06'` |
| `'{:.1f} and {:.1f}'.format(9, 1)` | `'9.0 and 1.0'` |
| `'{1:.1f} and {0:.1f}'.format(9, 1)` | `'1.0 and 9.0'` |
| `'{0:} and {0}'.format(1)` | `'1 and 1'` |
| `'{} and {}'.format(1)` | `IndexError` |

理解以上所有内容需要一些格式规范的知识。格式说明符是一个字符串，可以指定填充、对齐、符号、宽度、分组选项、精度和类型（[[fill]align][sign][#][0][width][grouping_option][.precision][type]]）。这些必须按正确顺序排列，但任何部分都可以省略以接受默认值。这些参数放在花括号内，冒号的右侧，{:}。花括号告诉 Python 将传递给 format() 方法的参数放在哪里。你也可以在 format() 内传递多个参数。默认情况下，它们按顺序放置（第一个参数替换第一个 {}，依此类推），但在冒号的左侧，你也可以指定要使用的参数的索引值。

填充是一个可用于填充数字的字符。与对齐和宽度一起使用，我们可以添加前导零。如果未提供填充字符，默认是空格。使用 '0>4'，这将创建前导零（右对齐），宽度最多为 4。所以 1 变成 '0001'，而 10000 不填充，就是 '10000'。

接下来是分组选项，允许使用逗号或下划线作为千位分隔符。'{:,}'.format(10000) 产生 '10,000'。注意，当与右侧填充的数字一起使用时，填充在查找千位分隔符时会被忽略，所以 '{:0<8,.0f}'.format(1000) 产生令人困惑的 '1,000000'。

接下来是精度，用一个点表示，然后是小数点后要显示的位数，或者根据最后指定的类型，小数点前后的位数。观察 '{:.2}'.format(np.pi) 产生 '3.1'，而 '{:.2f}'.format(np.pi) 产生 '3.14'。对于浮点数，你会想要类型 'f'。使用 'e' 表示科学计数法。你可以在 Python 文档中阅读许多其他类型，包括区域感知类型。¹

无论我们在花括号外放什么，都只是简单地连接到左侧或右侧的文本。所以 '${}'.format(123) 将 123 变成美元数字 '$123'。而 '{} lbs.'.format(123) 将产生 '123 lbs'。

也许当你希望图形文本或文件名采用特定格式时，这会派上用场。我经常在一些文件名中使用前导零，这样按字母顺序排列文件时会保持一致（你的文件系统很可能保持 '1' < '10' < '2'）。如果你正在创建许多将作为动画帧的绘图，并且随着帧的进展，某个数字会递增，填充可能有助于视觉识别。

> ¹https://docs.python.org/3/library/string.html#grammar-token-type

```python
for i in range(3):
    fig, ax = plt.figure(), plt.axes()
    label = '{:0>4}'.format(i)
    ax.set_title("Plot " + label,
                 fontname = 'Courier New',
                 weight = 'bold',
                 fontsize = 30)
    fig.tight_layout()
    fig.savefig(label + ".pdf")
    plt.show()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_58_0.png)

## 4.3 图例

你应该知道，图例提供了绘图中使用的颜色和符号的说明。你可以使用 `legend()` 创建图例，它可以是图形方法或坐标轴方法。没有任何额外自定义时，可以使用 `ax.legend()` 或 `fig.legend()`。这里，我们将只涵盖坐标轴图例。我们将在第 7 章关于多坐标轴和多绘图的部分，当它们更自然有用时，再回到图形图例。

但首先，你需要为你的绘图元素（称为 *artist objects*）添加标签，然后才能创建图例。这可以通过在 `plot()` 等方法中使用 `label` 参数来完成。或者你可以在绘图元素对象上使用 `set_label()`。使用 `set_label()` 会给代码增加一些复杂性，如下例所示。注意图例需要在你想要包含在图例中的带标签的绘图元素之后添加。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0, 2*np.pi, 100)

# Label in one go
ax.plot(x, np.sin(x), label = 'sine')

# Label as Artist method
cos, = ax.plot(x, np.cos(x))
cos.set_label('cosine')
```

## 第四章 文本与标题

```python
# 标签作为艺术家方法
sine3 = ax.plot(x, np.sin(x)**3)
sine3[0].set_label(r'sine$^3$')

# 构建图例
ax.legend()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_59_0.png)

如果你使用 pandas 的绘图方法，标签将根据列或序列名称自动设置。对于这种元素被自动包含在图例中而你又想排除它的情况，你可以在绘图调用中指定 `label = '_nolegend_'` 来排除该元素。

```python
# 构建 DataFrame
n = 100
sqrts = np.concatenate([np.zeros(1),np.ones(n).cumsum()
**0.5] )
ser1 = pd.Series(data = -sqrts, name = 'Lower Bound')
ser2 = pd.Series(data = sqrts, name = 'Upper Bound')
df = pd.DataFrame([ser1,ser2]).T

# 添加随机游走
df['Walk'] = np.concatenate([np.zeros(1),np.random.
normal(size = n).cumsum()])

# 绘图
fig, ax = plt.subplots()
df['Lower Bound'].plot(color = 'black', label = '
Boundary')
df['Upper Bound'].plot(color = 'black', label = '
_nolegend_')
df['Walk'].plot()
```

## 4.3. 图例

```python
ax.legend()
```

pd-legend.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_60_0.png)

一个更常见的问题可能是如何自定义图例的位置及其实际外观。
要更改图例的位置，你可以使用 `loc` 参数。默认值是 `'best'`，其中 best 由 matplotlib 确定。其他有效值包括 `'center'` 和 `'right'`（但不包括 `'left'`），以及像 `'upper center'`、`'center right'` 和 `'lower left'` 这样的修改值。
要更进一步自定义位置，请使用 `bbox_to_anchor` 参数。它接受一个 2 元组或 4 元组，分别给出 $x$ 位置、$y$ 位置，以及可选的宽度和高度。
默认情况下，$x$ 和 $y$ 使用坐标轴坐标。因此，下面的程序将图例放置在坐标轴的顶部中央。对齐方式根据 `loc` 进行。例如，如果 `loc = 'lower right'`，则图例的右下角将放置在指定的 $x$ 和 $y$ 位置。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,2*np.pi,100)
ax.plot(x, np.sin(x), label = 'sine')
ax.plot(x, np.cos(x), label = 'cosine')
ax.plot(x, np.sin(x)**3, label = r'sine$^3$')

# 构建图例
ax.legend(bbox_to_anchor = (0.5,1))
```

legend-bb.py

## 第四章 文本与标题

![](img/42c9ac4ba8df2a95636e0731bc97be6f_61_0.png)

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,2*np.pi,100)
ax.plot(x, np.sin(x), label = 'sine')
ax.plot(x, np.cos(x), label = 'cosine')
ax.plot(x, np.sin(x)**3, label = r'sine$^3$')

# 构建图例
ax.legend(bbox_to_anchor = (0.5,1),
          loc = 'lower right')
```

legend-bb-loc.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_61_1.png)

如果使用 4 元组，该元组将根据 `loc` 被解释为放置图例的绘图区域。

使用 `bbox_transform` 可以使用默认坐标轴坐标以外的坐标系。

## 4.3. 图例

```python
fig, ax = plt.figure(facecolor = 'lightgray'), plt.axes()
x = np.linspace(0,2*np.pi,100)
ax.plot(x, np.sin(x), label = 'sine')
ax.plot(x, np.cos(x), label = 'cosine')
ax.plot(x, np.sin(x)**3, label = r'sine$^3$')

# 构建图例
ax.legend(bbox_to_anchor = (0.5,0),
          loc = 'lower center',
          bbox_transform = fig.transFigure)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_62_0.png)

有许多参数可以更改图例的外观。我们不会涵盖所有参数。两个有用的参数是 `facecolor` 和 `ncol`。前者更改图例的背景颜色，后者设置列数，从而改变图例的默认形状。我在下面的程序中使用了这些参数以及其他一些不言自明的参数。

```python
fig, ax = plt.figure(), plt.axes()

x = np.linspace(0,2*np.pi,100)

ax.plot(x, np.sin(x), label = 'sine')
ax.plot(x, np.cos(x), label = 'cosine')
ax.plot(x, np.sin(x)**3, label = r'sine$^3$')

# 构建图例
ax.legend(bbox_to_anchor = (0.5,-0.3),
          loc = 'lower center',
          ncol = 3,
          facecolor = 'lightgray',
          edgecolor = 'gray',
          shadow = True,
          title = 'Legend')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_63_0.png)

## 4.4 注释

Knaflic 2015 和 Schwabish 2021 都建议直接标记数据，并在有帮助时用解释性注释标注图表，因为这有助于更简单、更直接地传达图表的含义。你可以使用 `text()` 方法调用来注释图表，或者你可以使用 `annotate()` 方法，该方法允许你指定文本放置位置以及指向文本所引用图表部分的线段。

### 4.4.1 标签与箭头

下面的图表没有什么特别之处，但我们通过使用与线条颜色匹配的文本来标记数据，从而避免了创建图例的需要。

```python
fig, ax = plt.figure(), plt.axes()
x = np.arange(-10,6,1)
past = x[x<=0]
future = x[x>=0]

y_historical = np.random.normal(0,1,size = len(past))
y_projected = np.concatenate([y_historical[-1:],
                              np.random.normal(0,3, size = len(
                                  future)-1)])
z_historical = np.random.normal(1,1,size = len(past))
z_projected = np.concatenate([z_historical[-1:],
                              np.random.normal(3,1, size = len(
                                  future)-1)])

ax.plot(past, y_historical)
ax.plot(future, y_projected, linestyle = 'dashed', color = 'C0')

ax.plot(past, z_historical, color = 'C1')
ax.plot(future, z_projected, linestyle = 'dashed', color = 'C1')

# 标记数据
ax.text(future[-1], y_projected[-1],
        s = 'Series A',
        va = 'center',
        color = 'C0',
        size = 13)
ax.text(future[-1], z_projected[-1],
        s = 'Series B',
        va = 'center',
        color = 'C1',
        size = 13)

ax.set_xlim(ax.get_xlim()[0], 9)
ax.set_title("Two Lines Zero Legends")
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_64_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_64_1.png)

接下来，我们使用 `annotate()` 方法。此方法提供了一个选项，可以包含一个从 `xytext` 指向点 `xy` 的箭头。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,1,100) # Pr(heads)
x = x[(x!=0) & (x!=1)]
entropy = -x*np.log2(x) - (1-x)*np.log2(1-x)
ax.plot(x,entropy)
ax.annotate('fair coin',
            xy = (0.5,1),
            xytext = (0.5, 0.1),
            arrowprops=dict(facecolor='white',
                            edgecolor = 'black',
                            width = 3,
                            headwidth = 10,
                            linewidth = 1),
            ha = 'center',
            va= 'top', # 文本在 xytext 周围的对齐方式
            size = 12)

ax.set_title("Coin Flip Entropy")
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_65_0.png)

如果你想要箭头但不要文本，只需使用空字符串 `''`。必须向 `arrowprops` 属性传递一个字典。

```python
fig, ax = plt.figure(),  plt.axes()

# 无箭头，无文本
# 这不会产生任何效果
ax.annotate('',
            xy = (0.1, 0.8),
            xytext = (0.9, 0.9))

# 箭头
ax.annotate('', xy = (0.2, 0.2),
            xytext = (0.8, 0.2),
            arrowprops = dict(color = 'black'))
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_66_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_66_1.png)

最后，也可以在注释中引用特定的艺术家对象，而不是坐标。在下面的例子中，我们将注释放置在 `a_line` 和 `b_line` 的末端。

```python
fig, ax = plt.figure(), plt.axes()
x = np.arange(-10,6,1)
past = x[x<=0]
future = x[x>=0]
y_historical = np.random.normal(0,1,size = len(past))
y_projected = np.concatenate([y_historical[-1:],
                              np.random.normal(0,3, size = len(future)-1)])
z_historical = np.random.normal(1,1,size = len(past))
z_projected = np.concatenate([z_historical[-1:],
                              np.random.normal(3,1, size = len(future)-1)])
ax.plot(past, y_historical)
a_line, = ax.plot(future, y_projected, linestyle = 'dashed', color = 'C0')
ax.plot(past, z_historical, color = 'C1')
b_line, = ax.plot(future, z_projected, linestyle = 'dashed', color = 'C1')

# 标记数据
ax.annotate('Series A',
            xy = (1, y_projected[-1]),
            xycoords = (a_line, 'data'),
            color = 'C0',
            size = 12)
```

## 4.5 花式标题

如果你想对标题的不同部分进行差异化格式设置，就不能仅仅使用 `set_title`。例如，《纽约时报》通常会在图表中同时包含标题和副标题。这需要分别使用 `text()` 和 `set_title()`，因为一个标题只能应用一种格式样式。下面是一个简单的例子。

```python
x = np.linspace(0,2,2)
fig, ax = plt.figure(), plt.axes()
ax.plot(x,x)

ax.set_title("Title",
             weight = 'bold',
             color = 'purple',
             pad = 24)

ax.text(0.5, 1.05,
        s = '(Parenthetical)',
        transform = ax.transAxes,
        ha = 'center')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_68_0.png)

### 4.5.1 多色标题

在第3章中，我们使用了 `get_window_extent()` 这个 `Artist` 方法来创建多色标题。多色标题的优点在于我们可以省去图例。对于不想深入研究 `get_window_extent()` 复杂性的人来说，文本的 x 和 y 位置可以通过目测来确定。

```python
x = range(101)

# Create a Gaussian random walk starting at 0
start = np.zeros(1)
y1 = np.concatenate( [start,np.random.normal(0,1,100)] ).cumsum()
y2 = np.concatenate( [start,np.random.normal(0,1,100)] ).cumsum()

fig, ax = plt.figure(), plt.axes()
plt.tight_layout()
# Color arguments added to make defaults explicit
ax.plot(x,y1, color = 'C0')
ax.plot(x,y2, color = 'C1')

ax.text(0.4, 1.05, ' GenericCo',
        transform = ax.transAxes,
        ha = 'left',
        fontsize = 13,
        color = 'C0')

ax.text(0.4, 1.05, 'Stock Performance:',
        transform = ax.transAxes,
        ha = 'right',
        fontsize = 13,
        color = 'black')

ax.text(0.64, 1.05, '&',
        transform = ax.transAxes,
        ha = 'right',
        fontsize = 13,
        color = 'black')

ax.text(0.64, 1.05, ' PerfunctoryInc',
        transform = ax.transAxes,
        ha = 'left',
        fontsize = 13,
        color = 'C1')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_69_0.png)

更高的优雅度需要更复杂的实现。如果你（可以理解地）对上述方法不满意，可以深入学习第3章涵盖的主题。下面，我们在第 `chapter:elements` 章节解决方案的基础上，创建一个生成多色标题的函数。注意，我们使用 `remove()` 方法移除了文本选项，并且所有操作都在单个图形中完成。这取代了之前手动调整居中对齐的工作。

```python
def color_title(labels, colors, textprops ={'size':'large'}, ax = None, y = 1.013,
            precision = 10**-2):
    "Creates a centered title with multiple colors. "

    if ax == None:
        ax = plt.gca()

    plt.gcf().canvas.draw()
    transform = ax.transAxes # use axes coords

    # initial params
    xT = 0 # where the text ends in x-axis coords
    shift = 0 # where the text starts

    # for text objects
    text = dict()

    while (np.abs(shift - (1-xT)) > precision) and (
        shift <= xT) :
        x_pos = shift

        for label, col in zip(labels, colors):

            try:
                text[label].remove()
            except KeyError:
                pass

            text[label] = ax.text(x_pos, y, label,
                        transform = transform,
                        ha = 'left',
                        color = col,
                        **textprops)

            x_pos = text[label].get_window_extent().transformed(transform.inverted()).x1

        xT = x_pos # where all text ends

        shift += precision/2 # increase for next iteration

        if x_pos > 1: # guardrail
            break
```

```python
x = range(101)
# Create a Gaussian random walk starting at 0
start = np.zeros(1)
y1 = np.concatenate( [start,np.random.normal(0,1,100)] ).cumsum()
y2 = np.concatenate( [start,np.random.normal(0,1,100)] ).cumsum()

fig, ax = plt.figure(), plt.axes()
plt.tight_layout()
# Color arguments added to make defaults explicit
ax.plot(x,y1, color = 'C0')
ax.plot(x,y2, color = 'C1')

labels = ['Stock Performance: ', 'GenericCo', ' & ', 'PerfunctoryInc']
colors = ['black', 'C0', 'black', 'C1']
color_title(labels, colors)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_71_0.png)

## 4.6 字体

最后，你可能想要自定义字体。在 matplotlib 3.6 及更新版本中，有一个 `get_font_names()` 方法可以用来显示可用的字体名称。下面的代码为每种字体创建一个图形。我收到了几条类似“Glyph 105 (i) missing from current font.”的警告信息。

```python
font_list = font_manager.get_font_names()
for f in font_list:
    plt.plot()
    plt.gcf().text(0.5, 0.5,
                   s = f,
                   size = 20,
                   ha = 'center',
                   fontname = f)
    plt.axis('off')
    plt.show()
```

### 4.6.1 使用字体管理器导入字体

如果你对 matplotlib 提供的基本字体不满意，可以添加自己的字体。你可以从 theleagueofmoveabletype.com 或 fonts.google.com 找到可供下载的字体。

下载字体族后，你应该会有一个包含 otf 或 ttf 文件的该字体文件夹。Matplotlib 有一个字体管理器，你只需要告诉 matplotlib 在该文件夹中查找字体。下面使用 `findSystemFonts()` 和 `addfont()` 来完成此操作。添加字体文件后，你可以在 `text()` 调用中像指定任何其他内置字体一样指定该字体。

```python
# font download
# https://fonts.google.com/specimen/Pacifico
# access font and add to font manager
font_dirs = ['Downloads/Pacifico'] # change depending on
    # where you downloaded it
font_files = font_manager.findSystemFonts(fontpaths=font_dirs)
for font_file in font_files:
    font_manager.fontManager.addfont(font_file)

# Make Figure
fig, ax  = plt.figure(), plt.axes()
t = fig.text(0.5,0.5,
            'Live Laugh Love',
            ha = 'center',
            va = 'center')
ax.axis('off')
t.set_size(50)
t.set_name("Pacifico")
t.set_color('yellow')
fig.set_facecolor('brown')
```

font.py

# 第4章 文本与标题

![](img/42c9ac4ba8df2a95636e0731bc97be6f_73_0.png)

# 第5章

# 日期

Matplotlib 可以处理日期，帮助你创建更好的坐标轴刻度和标签格式。Matplotlib 的功能建立在 `datetime` 和 `dateutil` 模块之上。

## 5.1 绘图

让我们导入一些时间序列数据。下面我们使用 pandas 集成，并从一个索引为 pandas Timestamp 值的 DataFrame 进行绘图。Matplotlib 会自动将这些识别为日期并进行合理处理，尽管确切的格式可以改进。

```python
url = 'https://github.com/alexanderthclark/MPL-Data/raw/main/WeatherAug1415Trends.csv'
df = pd.read_csv(url, parse_dates = ['Time'])

fig, ax = plt.figure(), plt.axes()
df.set_index("Time").plot(ax = ax)
ax.set_title("Searches for "weather" spike in the morning.")
ax.legend().set_visible(False)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_75_0.png)

在我们尝试改进格式之前，先看看如果我们尝试使用 axes 的 `plot` 方法会发生什么。

```python
fig, ax = plt.figure(), plt.axes()
ax.plot(df.Time, df.weather)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_75_1.png)

你可能会找到使用 `plot_date()` 的代码，它以前被用来代替 `plot()`。现在这已经不再必要了。

### 5.1.1 时区处理

要获得更深入的了解，请参阅 `datetime.tzinfo` 类和 `pytz` 库。TK

## 5.2 刻度与格式化

### 5.2.1 日期格式

显示的日期和时间的具体格式可以通过 `mdates.DateFormatter()` 进行修改。它接受一个格式字符串并创建一个格式化器，该格式化器可以传递给坐标轴方法 `set_major_formatter()` 或 `set_minor_formatter()`。

以下是一些常见的格式代码，应用于美国肯塔基州路易斯维尔当地时间的 2000年1月30日星期日晚上11:59。这些都可以通过 `pd.Timestamp(year = 2000, month = 1, day = 30, hour = 23, minute = 59, tz = 'America/Kentucky/Louisville').strftime()` 来验证。

| 代码 | 输出/示例 |
| :--- | :--- |
| `%Y` | 四位数年份 |
| `%m` | 月份编号 |
| `%d` | 月份中的日期 |
| `%B` | 月份名称 |
| `%H` | 24小时制的小时 |
| `%M` | 分钟 |
| `%I` | 12小时制的小时 |
| `%p` | AM 或 PM |
| `%A` | 星期几 |
| `%Z` | 时区名称 |
| `%Y-%m` | '2000-01' |
| `%Y/%m/%d` | '2000/01/30' |
| `%B %y` | 'January 00' |
| `%H:%M %Z` | '23:59 EST' |
| `%A %I%p` | 'Sunday 11PM' |

更完整的格式代码列表可以在 [strftime.org](http://strftime.org) 找到。生成实际名称的代码，如 `%A` 或 `%B`，可以转换为小写以生成缩写名称。注意，这些格式会创建带零填充的数字，例如 '07' 而不是 '7'。在 Mac 或 Linux 上，可以使用 `-` 修饰符消除填充，例如使用 `%-H` 或 `%-m` 代替 `%H` 或 `%m`。在 Windows 上，使用 `#`。

```python
fig, ax = plt.figure(), plt.axes()
xformatter = mdates.DateFormatter('%H:%M')
ax.plot(df.Time, df.weather)
ax.set_title("Searches for "weather" spike in the morning.")
ax.set_xlabel("Time (UTC)")
```

## 第五章 日期

```python
ax.xaxis.set_major_formatter(xformatter)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_77_0.png)

```python
fig, ax = plt.figure(), plt.axes()
xformatter = mdates.DateFormatter('%-I%p')
ax.plot(df.Time, df.weather)
ax.set_title("Searches for \"weather\" spike in the morning.")
ax.set_xlabel("Time (UTC)")
ax.xaxis.set_major_formatter(xformatter)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_77_1.png)

## 第六章

### 颜色

像 `plot` 和 `text` 这样的方法都包含一个颜色参数，我们已经使用过了。虽然简单地使用 `color = 'blue'` 就能取得不错的效果，但你也可以使用颜色映射表，或者使用十六进制字符串或 RGB(A) 元组来设置自己的颜色。

### 6.1 颜色映射表

根据你使用的样式表，会有一些默认的颜色映射表，在绘图时（但不包括文本）会默认循环使用这些颜色。这些颜色可以通过字符串 `'C0'`、`'C1'` 等来标识。如果像默认情况一样，你的颜色映射表只有 10 种不同的颜色，那么第 11 种颜色 `'C10'` 是有效的，但它只是指代 `'C0'`，颜色会从那里开始循环。你会注意到，在同一个坐标轴上连续调用绘图函数时，颜色会自动在颜色映射表中移动。文本则不是这样，下面的程序将演示这一点。

```python
fig, ax = plt.figure(), plt.axes()
for i in range(12):
    # Plot color automatically cycles through color map
    ax.plot([0,1], np.ones(2)*i)

    # Text with default color on the left
    ax.text(0, i, 'C' + str(i),
            va = 'center', ha = 'right')

    # Text with variable color on the right
    ax.text(1, i, 'C' + str(i),
            va = 'center', ha = 'left',
            color = 'C'+str(i))
```

```python
ax.axis('off')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_79_0.png)

### 6.2 红、绿、蓝、透明度

RGB 颜色由三个值指定，分别表示红色、绿色和蓝色的量。在 matplotlib 中，这些值介于零和一之间（你可能在其他地方看到介于零和 255 之间的 RGB 值）。这些颜色存在于一个立方体中，因为特定颜色是三元组 $(r, g, b) \in [0, 1]^3$。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_79_1.png)

我喜欢使用 RGB 元组，因为它们可以通过数学运算进行操作。两种颜色可以很容易地取平均值，或者我们可以在两种颜色之间创建渐变。

```python
# Set Colors
green = 76, 217, 100
green = np.array(green)/255
blue = 90, 200, 250
blue = np.array(blue)/255

# How many color changes
segments = 100
interval_starts = np.linspace(0, 1, segments)

fig, ax = plt.subplots(figsize = (8,8))

colors = dict()
for i in range(3):
    colors[i] = np.linspace(blue[i], green[i], segments)

for i in range(segments-1):
    rgb = colors[0][i], colors[1][i], colors[2][i]
    x = interval_starts[i], interval_starts[i+1]
    y = (0.5, 0.5)
    ax.plot(x, y, color = rgb,
            linewidth = 20,
            solid_capstyle = 'round')

ax.set_aspect('equal')
ax.axis('off')
```

gradient.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_81_0.png)

任何颜色都可以通过与白色 (1,1,1) 取平均值来变浅，或者通过与黑色 (0,0,0) 取平均值来变深。我们也可以通过简单地从 (1,1,1) 中减去该三元组来找到 RGB 颜色的反色。RGBA 元组非常相似，增加了第四个 alpha 值来表示不透明度。

由于 RGB 和 RGBA 颜色如此方便，你可能想将像 'C0' 这样的字符串转换为 RGB。`ColorConverter()` 让我们能够做到这一点，使用 `to_rgb()` 和 `to_rgba()` 方法。下面，我们在默认的 'C0' 蓝色、'C1' 橙色和浅蓝色 'C9' 之间创建另一个颜色渐变。

```python
# Set Colors
blue = mpl.colors.ColorConverter().to_rgb('C0')
orange = mpl.colors.ColorConverter().to_rgb('C1')

n_colors = 10
color_strings = dict()
for i in range(n_colors):
    color_strings[i] = 'C'+str(i)
segments = 1000 # How many color changes

fig, ax = plt.subplots(figsize = (14,8))

for c in range(n_colors - 1):
    color1 = mpl.colors.ColorConverter().to_rgb(
        color_strings[c])
    color2 = mpl.colors.ColorConverter().to_rgb(
        color_strings[c+1])

    interval_starts = np.linspace(c, c+1, segments)
    colors = dict()
    for i in range(3):
        colors[i] = np.linspace(color1[i], color2[i],
                                segments)

    for i in range(segments-1):

        rgb = colors[0][i], colors[1][i], colors[2][i]

        x = interval_starts[i], interval_starts[i+1]
        y = [0.3,0.5]

        ax.plot(x, y,
                color = rgb,
                linewidth = 20,
                solid_capstyle = 'round')

    ax.text(c, .51,
            s = 'C'+str(c),
            va = 'bottom',
            size = 12,
            ha = 'center')

ax.text(9, .51,
        s = 'C9',
        va = 'bottom',
        size = 12,
        ha = 'center')

ax.set_aspect('equal')
ax.axis('off')
```

color-map.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_82_0.png)

### 颜色立方体代码

这是一个 RGB 颜色立方体的代码。

```python
light_gray = [.98]*3
fig = plt.figure(figsize = (6,6),
                facecolor = light_gray)
ax = plt.axes(projection='3d',
              facecolor = light_gray)

# control how many cubes/color changes
pieces = 10
grid = np.linspace(0, 1, pieces)[:-1]
width = grid[1] - grid[0]

# Make smaller cube units
for x in grid:
    for y in grid:
        for z in grid:
            vertices = list()
            for prod in product([x,x+width],[y,y+width],
                                [z,z+width]):
                vertices.append(list(prod))

            faces = list()
            for key, face in enumerate([x,y,z]):
                # face is 0
                helper0 = [x for x in vertices if x[key]
                           == face]
                helper1 = [x for x in vertices if x[key]
                           == face + width]
                helper0.sort()
                helper0 = helper0[0:2] + helper0
                           [::-1][0:2]
                helper1.sort()
                helper1 = helper1[0:2] + helper1
                           [::-1][0:2]
                faces.append((helper0))
                faces.append(helper1)

            facecolor = (x + width / 2,
                         y + width / 2,
                         z + width / 2)
            pc = Poly3DCollection(faces,
                                  facecolor = facecolor,
                                  edgecolor = 'black')
            ax.add_collection3d(pc)

# Label Axes
ax.set_xlabel("Red")
ax.set_ylabel('Green')
ax.set_zlabel("Blue")
```

```python
# Set Ticks
ax.set_xticks([0,1])
ax.set_yticks([0,1])
ax.set_zticks([0,1])
# Change padding
ax.xaxis.set_tick_params(pad = 0.1)
ax.yaxis.set_tick_params(pad = 0.1)
ax.zaxis.set_tick_params(pad = 0.1)
# Change azimuth
angle = 45 # + 180 # for second cube
ax.view_init(elev = None, azim = angle)
# Zoom out so labels are not cut off
ax.set_box_aspect([1,1,1], zoom = 0.86)
```

color-cube.py

## 第六章 颜色

## 第七章

### 多坐标轴与多图

#### 7.1 多坐标轴

让我们从一个具体的目标开始，以帮助说明多坐标轴的可能用途。我们想绘制一个标准正态分布。这是熟悉的钟形曲线，$x$ 轴是正态分布可能的取值范围，$y$ 值是概率密度函数 (PDF) 在每个 $x$ 值处的值。此外，我们有一个 $z$ 分数，我们希望可视化能帮助我们看到，如果从这个分布中抽样，我们应该多频繁地得到更小的 $z$ 分数。具体来说，假设我们的 $z$ 分数是 0.674。

为了狭义地回答这个问题，下面的图表做得很好，而无需使用多个 $x$ 或 $y$ 轴。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_xlim(-3.3, 3.3)
x = np.linspace(-4, 4, 200)
ax.plot(x, stats.norm.pdf(x),
        linewidth = 2)
ax.set_title("Normal Distribution")

# Choose a point
z = 0.674
pdfz = stats.norm.pdf(z)
cdfz = stats.norm.cdf(z)

# Indicate point on plot
ax.plot([z, z],
        [0, pdfz],
        color = 'black',
        linestyle = 'dashed')
ax.plot([z], [pdfz],
```

## 第七章 多轴与多图

```python
19          color = 'black',
20          marker = '.')
21 ax.text(z + .1, pdfz,
22         s = '$z = {:}$'.format(z) )
23
24 # Create fill to left
25 x_vals = np.linspace(-3,z,100)
26 ax.fill_between(x_vals,
27                np.zeros(100),
28                stats.norm.pdf(x_vals),
29                color = 'gray',
30                alpha = .2)
31
32 # Area/cumulative density text
33 ax.text(0, pdfz/2,
34         s = "{:.2f}".format(cdfz),
35         size = 15,
36         ha = 'center')
37
38 # Change axes styling
39 ax.spines['bottom'].set_position('zero')
40 ax.spines['top'].set_visible(False)
41 ax.spines['right'].set_visible(False)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_87_0.png)

尽管如此，它仍然依赖读者的目测能力来想象如果z分数改变，该面积会如何变化。图表本身缺乏来自累积分布函数（CDF）的信息，而该函数用于计算我们的z分数位于标准正态分布中75%分位数处。如果你的读者可能对这类思维练习感兴趣，你应该在图中包含更多此类信息。首先，我们可以通过简单地将概率密度函数（PDF）和累积分布函数（CDF）一起绘制来添加这些信息。仍然需要目测来想象z分数为0.7有多罕见，但至少包含了CDF，我们可以稍微精确一些。

```python
1 fig, ax = plt.figure(), plt.axes()
2 x = np.linspace(-3,3,200)
3 pdf_y = stats.norm.pdf(x)
4 cdf_y = stats.norm.cdf(x)
5 ax.plot(x,pdf_y, label = 'PDF')
6 ax.plot(x,cdf_y, label = 'CDF')
7 ax.legend()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_88_0.png)

然而，上面的图表并不理想。在这里，更多的刻度线或网格线将有助于追踪特定z分数对应的CDF值。但除此之外，你可能还会注意到橙色的CDF曲线使蓝色的PDF曲线相形见绌。虽然不是特别极端，但这两个函数覆盖的y值范围差异足够大，以至于共享一个y轴是值得商榷的，因为重点并非要突出这种差异。一个解决方法是在右侧创建第二个y轴。Knaflic（2015）建议不要使用次坐标轴。双轴图表的即时可读性较差，因此请务必谨慎，并格外注意明确哪个图对应哪个y轴。

## 7.1 多轴

### 7.1.1 使用 twinx() 和 twiny()

如果我们想要第二个y轴，或者一个双y轴图表，我们可以像往常一样开始创建一个图表，创建图形和坐标轴对象 `fig, ax`，然后使用 `ax.twinx()` 再创建一个坐标轴对象。给它一个名字，我在下面使用 `ax2`，之后的所有基础操作都相同。双y轴图表是通过 `twinx()` 创建的，因为共享的是x轴，而y轴是独立的。

让我们暂时离开正态分布图，来说明一些基础知识。你会注意到下面图表中的一些问题。

```python
1 fig, ax = plt.figure(), plt.axes()
2 ax2 = ax.twinx()
3 
4 x = np.linspace(0,1,2)
5 ax.plot(x, x, label = 'a')
6 ax2.plot(x, 10-x, label = 'b')
7 
8 ax.set_xlabel("A Label")
9 
10 # This does nothing
11 ax2.set_xlabel("Label Attempt")
12 
13 ax.set_ylabel("Left Y Label")
14 ax2.set_ylabel("Right Y Label")
15 
16 ax.set_title("Positive Slope")
17 ax2.set_title("Negative Slope")
18 
19 ax.legend()
20 ax2.legend()
21 fig.legend(facecolor = 'lightyellow')
```

dual-bad.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_89_0.png)

从第二个 `plot()` 调用开始，一切就开始走下坡路了。

1.  绘制的线条颜色相同。
2.  `set_xlabel()` 对于共享x轴的双轴坐标轴不起作用。
3.  标题重叠。
4.  `legend()` 作为*坐标轴*方法失败了。图形图例放置位置不佳。
5.  不清楚哪条线图对应哪个坐标轴。

为了解决颜色问题，我们必须显式传递颜色值。第二和第三项的修复很简单。只需使用原始坐标轴对象来设置共享轴的标题和标签。对于第四个图例问题，我们必须将 `legend()` 用作图形方法，并显式传递一个 `loc` 值。为了明确哪条线图对应哪个 $y$ 轴，我们可以通过 $y$ 轴标签来告知读者。这不是一个很好的解决方案，但这是我们进行最基本修复的起点。要将一条线与其坐标轴匹配，我们需要遵循太多步骤：通过图例将图与其标签匹配，然后将标签与其坐标轴匹配。

```python
1 fig, ax = plt.figure(), plt.axes()
2 ax2 = ax.twinx()
3 
4 x = np.linspace(0,1,2)
5 ax.plot(x, x, label = 'a')
6 ax2.plot(x, 10-x,
7          label = 'b',
8          color = 'C2',
9          linestyle = 'dotted',
10         linewidth = 2)
11 
12 ax.set_title("Title")
13 
14 ax.set_xlabel("A Label")
15 ax.set_ylabel("Left Y Label\n(a)")
16 ax2.set_ylabel("Right Y Label\n(b)")
17 
18 fig.legend(facecolor = 'lightyellow',
19            bbox_to_anchor = (.5,.92),
20            ncol = 2,
21            loc = 'center',
22            bbox_transform = ax.transAxes)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_91_0.png)

回到正态分布，我们将尝试更好地使图表的哪些部分属于哪个y轴在视觉上更加明显。

```python
fig, ax = plt.figure(), plt.axes()
ax2 = ax.twinx()
x = np.linspace(-3,3,200)
pdf_y = stats.norm.pdf(x)
cdf_y = stats.norm.cdf(x)

# Plot Curves
ax2.plot(x, cdf_y,
         color = 'darkgray',
         linestyle = 'dashed',
         linewidth =2)
ax.plot(x, pdf_y,
        linewidth = 3)

ax.set_title("Normal Distribution")

# Change Ticks
# Use LaTeX \mathbf to make ticks bold
bolded_ticks = [r'$\mathbf{'+"{:.2f}".format(x)+r"}$"
    for x in ax.get_yticks()]
ax.set_yticklabels(bolded_ticks)
ax.tick_params(axis ='y',
               colors = 'C0',
               labelsize = 11)
ax2.tick_params(axis ='y',
                colors = (.25,.25,.25)) # darker gray
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_92_0.png)

在这里，CDF图和次坐标轴充当了CDF主要观点的一种脚注。

添加累积分布函数有所帮助，但那条S形曲线增加了视觉噪声，熟悉PDF和CDF的人可能最好没有它。一个解决方案可能是添加第二个x轴，该轴在第一个x轴的每个点处用CDF值注释图表。

```python
fig, ax = plt.figure(), plt.axes()
ax2 = ax.twinx()

# Plot PDF
x = np.linspace(-3,3,200)
y = stats.norm.pdf(x)
ax.plot(x,y)

# Set x ticks for bottom x-axis
xticks = np.linspace(-2,2,6)
ax.set_xticks(xticks)

# Get corresponding CDF values for each tick
labels2 = list()
for tick in xticks:
    cumulative = stats.norm.cdf(tick)
    labels2.append(round(cumulative,2))

# Add ticks to top x-axis
ax2.set_xticks(xticks)
ax2.set_xticklabels(labels2, color = 'red')

# Clear y ticks
ax.set_yticks([])

# Set Limits
xlims = -3,3
ax2.set_xlim(xlims)
ax.set_xlim(xlims)

# Label and change color
ax.set_xlabel("Value")
ax2.set_xlabel("Percentile", color = 'red')
ax2.spines['top'].set_color('red')
ax2.tick_params(axis ='x', colors = 'red')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_93_0.png)

## 7.2 多图

我们可以通过几种不同的方式向图形添加多个子图。我们将介绍使用 `plt.subplots` 和 `fig.add_subplot`。`plt.subplots` 也可以用作快捷方式，因为 `fig, ax = plt.figure(), plt.axes()` 可以被 `fig, ax = plt.subplots()` 替换，用于任何只有一个子图的图形（即本书中之前所有的 `fig, ax` 实例），因为默认是1×1的单图网格。

### 7.2.1 使用 subplots

`plt.subplots` 创建一个图形*和*坐标轴对象。前两个参数是 `nrows` 和 `ncols`，用于指定结果绘图网格的行数和列数。如果网格不是1×1，那么你将在一个数组中拥有多个坐标轴对象。让我们来看一下。

## 7.2. 多图绘制

```python
fig, ax = plt.subplots()
ax.set_title("Simplest Grid Possible")
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_94_0.png)

现在，让我们来创建非平凡的网格。这里，`ax` 是一个一维数组。

```python
fig, ax = plt.subplots(1,2)
ax[0].set_title("1D Array Index 0")
ax[1].set_title("1D Array Index 1")
plt.tight_layout()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_94_1.png)

下面，`ax` 同样是一个一维数组。

```python
fig, ax = plt.subplots(2,1)
ax[0].set_title("1D Array Index 0")
ax[1].set_title("1D Array Index 1")
plt.tight_layout()
```

## 第7章 多坐标轴与多图

![](img/42c9ac4ba8df2a95636e0731bc97be6f_95_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_95_1.png)

接下来，当有多个行和列时，`ax` 是一个二维数组。

```python
fig, ax = plt.subplots(2,2)
ax[0][0].set_title("0, 0")
ax[0][1].set_title("0, 1")
ax[1][0].set_title("1, 0")
ax[1][1].set_title("1, 1")
plt.tight_layout()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_95_2.png)

`ax` 对象会根据 `squeeze` 参数被尽可能简化，其默认行为是 `squeeze = True`，这样会从数组中挤出不必要的维度。通过切换 `squeeze = False`，`ax` 将始终是一个二维数组。当你需要编写更灵活的代码以适应不同维度的子图时，将此参数设置为 `false` 会很有用。

### 7.2.2 使用 add_subplot

你可以通过使用图形方法 `add_subplot` 来避免索引坐标轴数组。该方法创建一个坐标轴实例，需要指定子图网格的维度，然后是该网格内的索引或顺序。子图不是按其行号和列号排序的，而是按单个数字排序。编号从1开始，向右移动穿过第一行图形，然后继续到下一行，再次从左到右增加，依此类推。下面进行了演示。

```python
fig = plt.figure()
for i in range(1,7):
    ax = fig.add_subplot(2,3,i)
    ax.text(0.5, 0.5,
            s = str(i),
            ha = 'center',
            va = 'center',
            fontsize = 30)
    ax.set_yticks([])
    ax.set_xticks([])
fig.tight_layout()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_96_0.png)

索引值也可以是一个元组。

### 7.2.3 图形注释与图例

在本小节中，我们关注于自定义整个图形。每个子图都可以像通常自定义单个图形一样进行自定义。对于图形对象 `fig`，可以通过迭代 `fig.axes` 来访问坐标轴对象，这样就可以在一个循环中更改所有坐标轴的限制。图形自定义可能包括图形之间的间距、坐标轴的标准化以及标题。

首先，图形方法 `suptitle()` 对于创建适用于整个图形的标题很有用。

```python
fig = plt.figure(facecolor = 'lightgray')

for i in range(1,7):
    ax = fig.add_subplot(2,3,i)
    ax.text(0.5, 0.5,
            s = str(i),
            ha = 'center',
            va = 'center',
            fontsize = 30)
    ax.set_yticks([])
    ax.set_xticks([])
    ax.set_title("Title",
                 fontsize = 12,
                 fontname = 'Times New Roman')

fig.suptitle('SupTitle')
fig.tight_layout(rect = (0,0,1,1)) # no change
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_97_0.png)

有时在保存图形时，`suptitle` 会被截断。这可以通过更改 `tight_layout()` 中的尺寸来解决。将 `rect` 参数设置为一个四元组，例如 `(0,0,1,.95)`。这会修改分配给子图的空间，最后一个值调整垂直上限。

你还可以使用 `ConnectionPatch`（一种 `patch`）在两个不同的子图之间绘制线条。`patch` 将在第三部分中更详细地介绍，但目前它只是一个用于在两个不同坐标轴上的点之间绘制线条的工具。这些点由参数 `xyA` 和 `xyB` 指定。我们使用 `coordsA` 和 `coordsB` 指定坐标系，利用我们在第4.2节学到的关于变换的知识来指定给定的坐标是数据坐标。然后我们使用 `arrowstyle` 参数创建一条两端带箭头的线，`shrinkA` 和 `shrinkB` 参数控制线条在参考点处缩短或收缩的程度。

此代码还使用了 `transform` 参数来指定传递的坐标是数据坐标。有关变换和其他坐标系的复习，请参见第4.2节。

```python
fig = plt.figure(figsize = (7,6))

# Generate random data
n = 100
x = np.random.normal(size = n)
y = np.random.normal(size = n)
# z is determined by x except for one outlier
z = np.concatenate([np.array([4]), 1- x[1:]**2])

# Add x,y scatter plot
ax12 = fig.add_subplot(2,2,(1,2))
ax12.scatter(x,y, alpha = 0.5)

# Add x,z scatter plot
ax3 = fig.add_subplot(2,2,3)
ax3.scatter(x,z, alpha = 0.5)

# Add y,z scatter plot
ax4 = fig.add_subplot(2,2,4)
ax4.scatter(y,z, alpha = 0.5)

# Draw lines connecting the outlier as it appears in each scatter plot
con = ConnectionPatch(
    xyA = (x[0], y[0]),
    coordsA = ax12.transData,
    xyB = (x[0], z[0]),
    coordsB = ax3.transData,
    arrowstyle = "<->",
    shrinkA = 2,
    shrinkB = 0)
fig.add_artist(con)

con = ConnectionPatch(
    xyA = (x[0],y[0]),
    coordsA = ax12.transData,
    xyB = (y[0], z[0] ),
    coordsB = ax4.transData,
    arrowstyle = "<->",
    shrinkA = 2,
    shrinkB = 0)
fig.add_artist(con)

ax12.set_xlabel("$x$")
ax12.set_ylabel("$y$")
ax3.set_ylabel("$z$")
ax3.set_xlabel("$x$")
ax4.set_ylabel("$z$")
ax4.set_xlabel("$y$")
plt.tight_layout()
```

connect-path.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_99_0.png)

## 7.3 GridSpec

对于不规则的图形网格，`GridSpec` 是你的好帮手。你可以指定一个具有若干行和列以及它们之间间距的网格。例如，`grid = plt.GridSpec(2, 3, wspace = 1, hspace = 0.3)`。然后，你可以使用典型的切片语法指定子图位置。例如，`plt.subplot(grid[0,0])`。或者你可以使用 `ax = fig.add_subplot(grid[0,0])` 为子图创建一个坐标轴对象。

```python
fig = plt.figure(figsize=(12,6))
spec = gridspec.GridSpec(ncols=4,
                       nrows=2,
                       figure=fig)
x = np.random.normal(0, 10, size = 300)
y = x**2 + np.random.normal(0, 100, size = 300)

ax1 = fig.add_subplot(spec[0, 0:3])
ax1.plot(x, y,
        linestyle='None',
        marker='.',
        alpha=0.5)

ax2 = fig.add_subplot(spec[0, 3:4], sharey = ax1)
ax2.hist(y, orientation='horizontal', bins=40)

ax3 = fig.add_subplot(spec[1, 0:3], sharex = ax1)
ax3.hist(x, bins = 40)
ax3.invert_yaxis()
plt.tight_layout()
```

gridspec.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_100_0.png)

## 第8章

## 样式配置

这是一个简短的章节，可能会让你松一口气。到目前为止，我们费力调整的许多参数，都可以通过 `plt.style.use` 一次性更改。尝试使用[已有的多种样式表](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html#sphx-glr-gallery-style-sheets-style-sheets-reference-py)。你也可以定义自己的样式表，或者直接在代码中更改某些参数，以在整个会话中应用该样式。

### 8.1 rcParams

通过更新类似字典的变量 `mpl.rcParams` 来直接更改 matplotlib 参数。可用参数的完整列表可以在[文档](https://matplotlib.org/stable/api/matplotlib_configuration_api.html#matplotlib.rcParams)中找到，或者你可以直接打印 `mpl.rcParams` 来检查它。注意上面的行是 `mpl.rcParams` 而不是 `plt.rcParams`，因为我们不是在 pyplot 子模块中工作。因此，你必须先运行 `import matplotlib as mpl`。因为这就像一个 Python 字典，你可以通过简单地更新字典值来调整设置，例如 `mpl.rcParams['axes.grid'] = True`。

使用 `rcParams`，无论是直接使用还是通过自定义样式表，都能在你向代码中添加越来越多的图形时提供复合价值。考虑下面的两个程序。没有 `rcParams`，我们更新每个图形。

```python
x = np.linspace(0,1,2)
```

1https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html#sphx-glr-gallery-style-sheets-style-sheets-reference-py

## 第八章 样式配置

```python
fig1, ax = plt.figure(), plt.axes()
ax.plot(x, x)
ax.grid(True)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
plt.show()

fig2, ax = plt.figure(), plt.axes()
ax.plot(x, 1 - x)
ax.grid(True)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
plt.show()
```

现在，让我们一次性更新 `rcParams` 以应用标准样式。

```python
# 使用 rcParams
mpl.rcParams['axes.grid'] = True
mpl.rcParams['axes.spines.top'] = False
mpl.rcParams['axes.spines.right'] = False

x = np.linspace(0,1,2)
plt.plot(x,x)
plt.savefig("style1.pdf")
plt.show()

plt.plot(x, 1-x)
plt.savefig("style2.pdf")
plt.show()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_103_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_103_1.png)

## 8.2. 定义你自己的样式

这是一个重要的步骤，标志着我们即将戏剧性地结束第一部分。在第二个程序中，我们不仅节省了冗余代码，还回归到了 `pyplot` 函数。面向对象的方法在提供更大定制性方面很有用。但是，至少在这个案例中，既然我们已经爬到了梯子顶端，现在就可以把它踢开了。

## 8.2 定义你自己的样式

一旦你理解了 `rcParams`，你就可以定义自己的样式以供重复使用。Schwabish 2021 建议组织采用数据可视化样式指南。实际上，这也意味着使用 matplotlib 的组织应该选择或创建一个标准的 matplotlib 样式。

要定义你自己的样式，请创建一个扩展名为 `.mplstyle` 的文件，为你希望自定义的各种 `rcParams` 指定一个值。请注意，冒号分隔键和默认值，就像在字典中一样，但我们不用逗号分隔键值对，每对键值占一行。此外，这些值都不是字符串格式，即使你例如在从 `rcParams` 字典更新字体时会使用字符串 `'Times'`。你只需要指定相对于默认值你希望更改的值。

```
axes.spines.left : True
axes.spines.right : False
axes.spines.bottom : True
axes.spines.top : False
xtick.labelsize : large
font.family : Times
```

将上述内容保存为文件 `tiny_style.mplstyle` 并将其放在工作目录中后，我们可以在下面的程序中使用我们的自定义样式。请注意，颜色映射表（colormap）以及许多其他内容相对于默认值没有改变，因为我们在样式文件中没有更改它。

```python
plt.style.use('../../stylelib/tiny-style.mplstyle')

fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,2*np.pi,100)
plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))
plt.title('Hello')
```

## 第八章 样式配置

```python
# 检查更新后的 rcParams
#print(mpl.rcParams)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_105_0.png)

你也可以直接保存对 `rcParams` 字典的修改，并在绘图前运行它。

```python
import matplotlib as mpl
mpl.rcParams['axes.spines.left'] = True
mpl.rcParams['axes.spines.right'] = False
mpl.rcParams['axes.spines.bottom'] = True
mpl.rcParams['axes.spines.top'] = False
mpl.rcParams['axes.titlesize'] = 25
mpl.rcParams['xtick.labelsize'] = 'large'
mpl.rcParams['font.family'] = 'Times'
```

然后将此代码添加到创建绘图之前。我将上述内容保存为 **style_changes.py**，下面我使用 Jupyter 的 `%run` 魔术命令来运行 **style_changes.py**，而无需复制粘贴。

```python
plt.style.use('default')
%run ../../python/style-changes.py

x = np.linspace(0,2*np.pi,100)
plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))
plt.title('Hello')
```

## 8.2. 定义你自己的样式

结果如下

![](img/42c9ac4ba8df2a95636e0731bc97be6f_106_0.png)

### 8.2.1 临时配置

发挥一些创造力，你也可以通过定义一个函数或编写一个 Python 文件来避免修改 `rcParams`，该文件进行某些标准化的绘图修改，然后在你创建图形和坐标轴对象之后运行它，使用 IPython 的 `%run` 魔术命令。

我们将以下内容保存为 `spine-mod.py`，然后在下面使用它来修改绘图。

```python
import matplotlib.pyplot as plt

plt.gca().spines['left'].set_position('zero')
plt.gca().spines['bottom'].set_position('zero')

plt.gca().spines['top'].set_visible(False)
plt.gca().spines['right'].set_visible(False)
```

```python
x = np.linspace(0,2*np.pi,100)
plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))
plt.title('Spine Mods')

%run ../../python/spine-mod.py
```

## 第八章 样式配置

![](img/42c9ac4ba8df2a95636e0731bc97be6f_107_0.png)

在绘图程序中，我们使用 `pyplot` 函数而不是面向对象的方法。请注意，即使我们创建了一个 `ax` 变量，在文件中我们仍然必须使用 `plt.gca()` 而不是 `ax`，因为在 `spine_mod.py` 中没有 `ax` 可以引用²。我们可以改用 `%run -i` 让文件访问我们的全局变量。此外，`%run -i` 消除了再次导入 matplotlib 的需要——我们可以从 `spine-mod.py` 中删除 `import` 语句并使用 `%run -i spine-mod.py`。

我们将以下文件保存为 `spine-mod2.py`，并可以使用下面的程序创建相同的绘图。

```python
ax.spines['left'].set_position('zero')
ax.spines['bottom'].set_position('zero')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
```

```python
x = np.linspace(0, 2*np.pi, 100)
fig, ax = plt.figure(), plt.axes()
ax.plot(x, np.sin(x))
ax.plot(x, np.cos(x))
ax.set_title('Spine Mods')
%run -i ../../python/spine-mod2.py
```

> ²文件外部的变量不在共享作用域中，因为 `%run` 为文件内的变量创建了一个新的命名空间）

![](img/42c9ac4ba8df2a95636e0731bc97be6f_108_0.png)

如果我们的图形包含多个子图，情况会更复杂。在这种情况下，我们可以将所有坐标轴对象作为图形对象的属性来访问。

```python
for ax in fig.axes:
    ax.spines['left'].set_position('zero')
    ax.spines['bottom'].set_position('zero')
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
```

spine-mod3.py

## 8.3 一个最终的散文示例

在本节中，我们将整合到目前为止所学的大部分内容，创建一个折线图，虽然简单，但远非默认样式。我们将模仿《纽约时报》文章《*The Pandemic Changed How We Spent Our Time*》（大流行改变了我们度过时间的方式）中的一张图表，作者是 Ben Casselman 和 Ella Koeze。下面是原图。

## 第八章 样式配置

![](img/42c9ac4ba8df2a95636e0731bc97be6f_109_0.png)

模仿这个图形将需要大量代码，如第 8.3.1 节所示。在第 8.3.2 节中，我们投入精力重新配置样式并创建函数，以帮助减少制作多个此类样式图表所需的繁琐工作。

### 8.3.1 第一次尝试

下面的程序如果不用像 `plot_style` 这样的字典（它将关键字参数和 `plot()` 方法的特定值配对）会更长。这可以在用 `**` 运算符解包后传递给 `plot()`。

```python
ig = plt.figure(figsize = (7,6.5))
ax = plt.axes(facecolor = (.94, .94, .96))

## 添加数据和注释
plot_style = dict(marker = 'o',
                  clip_on = False, # 不要在坐标轴边界裁剪标记
                  linewidth = 3,
                  markersize = 8)
right_text_style = dict(ha = 'left', fontsize = 11,
                        fontname = 'Helvetica',
                        color = (.3,.3,.3),
                        va = 'center')
left_text_style = dict(ha = 'right',
                       fontsize = 12,
                       fontweight = 'bold',
                       fontname = 'Helvetica')
x_vals = [2019,2020]
# 独自一人
col = 'orange'
```

## 8.3. 一个最终的散文示例

101

```python
ax.plot(x_vals, [6,7],
        color = col,
        **plot_style)
ax.text(2019 - .02, 6, 'Alone',
        color = col,
        va = 'center',
        **left_text_style)
ax.text(2020.03, 7, '+57 min.',
        **right_text_style)

# 在家庭内部
col = 'purple'
ax.plot(x_vals, [4.3,2.7],
        color = col,
        **plot_style)
ax.text(2019 - .02, 4.2, 'With people\noutside\nhousehold',
        color = col,
        va = 'bottom',
        **left_text_style)
ax.text(2020.03, 2.7, '-1 hour and 33 min.',
        **right_text_style)

# 在家庭外部
col = 'darkred'
ax.plot(x_vals, [3.9,4.4], color = col,
        **plot_style)
ax.text(2019 - .02, 4, 'With\nhousehold\nmembers only',
        color = col,
        va = 'top',
        **left_text_style)

ax.text(2020.03, 4.4, '+31 min.',
        **right_text_style)


# 标签网格线
text_style = dict(color = (.3,.3,.3),
                  va = 'bottom',
                  ha = 'center',
                  fontname = 'Helvetica',
                  fontsize = 11)

ax.text(2019.5, 0.01, "No Time", **text_style)
for y in [2,4,6,8]:
    ax.text(2019.5, y+.04, "{} hours".format(y),
            **text_style)

# 为 x 轴标记 2020/2021
year_text_style = dict(color = (.3,.3,.3),
                       va = 'bottom',
                       fontname = 'Helvetica',
                       fontsize = 12)
```

## 第八章 样式配置

```python
ax.text(2019, 8.05, '2019',
        ha = 'left', **year_text_style)
ax.text(2020, 8.05, '2020',
        ha = 'right', **year_text_style)

# set main title
ax.set_title("A lonely year", pad = 55, fontweight = 'bold',
             fontname = 'Helvetica',
             fontsize = 18)

# set subtitle
s = 'Average time spent per day during waking hours, May through\nDecember in 2020 vs. 2019'
ax.text(2019.5, 8.5, s, **text_style)

# x axis
ax.set_xticks([])
ax.set_xlim(2019,2020)

# y axis
ax.yaxis.grid(True, color = 'white')
ax.set_yticks([0,2,4,6,8])
ax.set_yticklabels([])
ax.set_ylim([-.02,8])
ax.yaxis.set_tick_params(length = 0, grid_linewidth = 2)

# spines
for i in ['top','left','right']:
    ax.spines[i].set_visible(False)
ax.spines['bottom'].set_color('darkgray')
ax.spines['bottom'].set_linewidth(2)
```

nyt-rep1.py

## 8.3. 最终散文示例

![](img/42c9ac4ba8df2a95636e0731bc97be6f_112_0.png)

### 8.3.2 重构、重构与可重用

```
1 axes.linewidth: 2
2 axes.facecolor: (.94, .94, .96)
3 axes.grid.axis: y
4 axes.grid: True
5 grid.color: white
6 grid.linewidth: 2
7 axes.spines.bottom: True
8 axes.spines.top: False
9 axes.spines.left: False
10 axes.spines.right: False
11 axes.edgecolor: darkgray
12 xtick.bottom: False
13 xtick.top: False
14 ytick.left: False
15 xtick.labeltop: True
16 xtick.labelbottom : False
17 ytick.labelleft: False
18 xtick.color: (.3,.3,.3)
19 text.color: (.3,.3,.3)
20 font.size: 12
21 lines.marker: o
22 lines.markersize: 8
23 lines.linewidth: 3
24 axes.titlesize: 18
25 axes.titleweight: bold
```

## 第八章 样式配置

```
axes.formatter.useoffset: False
```

```python
def title_and_subtitle(title, subtitle = '', pad = 0.01,
    fig = None, ax = None):
    """Add a centered title and subtitle to a plot."""
    if ax == None:
        ax = plt.gca()
    if fig == None:
        fig = plt.gcf()
    fig.canvas.draw()

    top_of_figure = 1 # axes coords
    # update if there are xticks on the top
    tick0 = ax.get_xticklabels()[0]
    top_of_ticklabels = tick0.get_window_extent().\
        transformed(ax.transAxes.inverted()).y1
    top_of_figure = max([top_of_ticklabels,top_of_figure])

    # Add subtitle
    if subtitle:
        subt = ax.text(0.5, top_of_figure + pad,
                       s = subtitle,
                       ha = 'center',
                       va = 'bottom',
                       size = '11',
                       fontname = 'Helvetica',
                       transform = ax.transAxes)
        # update top of figure to top of the subtitle
        top_of_figure = subt.get_window_extent().\
            transformed(ax.transAxes.inverted()).y1

    # add title
    ax.text(0.5, top_of_figure + pad,
            s = title,
            ha = 'center',
            va = 'bottom',
            size = '18',
            fontname = 'Helvetica',
            fontweight = 'bold',
            transform = ax.transAxes,
            color = 'black')
```

```python
data = {2019: [6, 4.3, 3.9],
        2020: [7, 2.7, 4.4]}
df = pd.DataFrame(data = data,
                  index = ['Alone',
                           'With people outside household'])
```

## 8.3. 最终散文示例

105

```python
'With household members only']
```

nyt-helper-data.py

```python
with plt.style.context("../../stylelib/nyt-helper.mplstyle"):

    fig = plt.figure(figsize = (7,6.5))
    ax = plt.axes(facecolor = (.94, .94, .96))

    # plot the data
    colors = ['orange', 'purple', 'darkred']
    df.T.plot(ax = ax, clip_on = False, color = colors)

    # annotate lines
    right_text_style = dict(ha = 'left',
                            fontsize = 11,
                            fontname = 'Helvetica',
                            va = 'center')
    left_text_style = dict(ha = 'right',
                           fontsize = 12,
                           fontweight = 'bold',
                           fontname = 'Helvetica')

    # alone
    ax.text(2019 - .02, 6, 'Alone',
            color = colors[0],
            va = 'center',
            **left_text_style)
    ax.text(2020.03, 7, '+57 min.',
            **right_text_style)

    # Within household
    ax.text(2019 - .02, 4.2, 'With people\noutside\nhousehold',
            color = colors[1],
            va = 'bottom',
            **left_text_style)
    ax.text(2020.03, 2.7, '-1 hour and 33 min.',
            **right_text_style)

    # Outside household
    ax.text(2019 - .02, 4, 'With\nhousehold\nmembers only',
            color = colors[2],
            va = 'top',
            **left_text_style)
    ax.text(2020.03, 4.4, '+31 min.',
            **right_text_style)


    # Title and sub
    t = 'A lonely year'
```

## 第八章 样式配置

```python
s = 'Average time spent per day during waking hours,
May through\nDecember in 2020 vs. 2019'
title_and_subtitle(t,s, fig = fig, ax = ax, pad =
.03)

# Clean ticks etc
yticks = range(0,9,2)
ax.set_yticks(yticks)
ax.set_ylim(0,8)
# add custom labels for y ticks
for tick in yticks:
    label = "{} hours".format(tick)
    if tick == 0:
        label = 'No Time' # custom label
    ax.text(2019.5, tick + .01, label,
            va = 'bottom',
            ha = 'center')

# move x-tick labels to horizontally align
ax.legend().set_visible(False)
x_vals = [2019,2020]
ax.set_xticks(x_vals)
ax.set_xlim(x_vals)
xticks = ax.get_xticklabels()
xticks[0].set_ha('left')
xticks[-1].set_ha('right')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_115_0.png)

# 第二部分

# 数学插曲

![](img/42c9ac4ba8df2a95636e0731bc97be6f_116_0.png)

圣马可大教堂，保罗·乌切洛的地面马赛克（公共领域）

# 第九章

# 数学

在第三部分，我们将开始将 Matplotlib 更多地视为一块空白画布。其复杂性可以以多种方式演变，其中一个关键复杂性是项目在绘图中的放置。做好这一点意味着要理解角度。因此，本数学插曲将引导我们学习三角学和一些基础的线性代数。本章的某些部分并非必需。`plt.Circle()` 可以在不使用任何三角学知识的情况下创建一个圆。相反，我们采用传统方式绘制圆。我们创建大量点，当这些点连接起来时，就形成了一个圆。

为什么要费这个劲？确实，如果你懂三角学，你的 Python 解释器并不会因此对你刮目相看。我们不必在每种情况下都费这个劲，但数学可以弥补对 matplotlib 知识的不足。我宁愿懂数学而少懂一点 matplotlib，也不愿懂数学少而懂很多 matplotlib。数学是持久的知识，在非绘图场景中也很有用。更深入的理解也是我们能够在第 10.2 节创建颜色渐变的原因，这种渐变无法通过简单调用 `plt.Circle()` 来实现。

## 9.1 圆

### 9.1.1 单位圆

单位圆是微积分预备知识的瑰宝。理解它对于手动绘制圆或弧线很有用（尽管也可以使用 Circle 或 Arc 对象）。它告诉我们如何将角度与 $xy$ 平面上的特定点联系起来。对于单位圆上与原点成角度 $\theta$ 的点，我们可以找到其坐标为

$(x, y) = (\cos(\theta), \sin(\theta))$。

从原点向圆上的点画一条线，我们可以创建一个直角三角形，如下图所示。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_119_0.png)

```python
angles = np.linspace(0, 2*np.pi, 101)
x = np.cos(angles)
y = np.sin(angles)

fig, ax = plt.figure(figsize = (5,5)), plt.axes()
ax.set_aspect('equal')

# Make circle
ax.plot(x,y)

# Plot example right triangle
angle = np.pi/3

# make hypotenuse
ax.plot([0,np.cos(angle)], [0,np.sin(angle)],
        linestyle = 'dashed', color ='gray', linewidth = 2)#

# mark point on circle
ax.plot([np.cos(angle)], [np.sin(angle)],
        marker = 'o', color ='gray', markersize = 11)
```

## 9.1. 圆

```python
# dashed lines for opposite and adjacent
ax.plot([0,np.cos(angle)], [0,0],
        linestyle = 'dashed', color ='gray', linewidth = 2)
ax.plot([np.cos(angle),np.cos(angle)], [0,np.sin(angle)],
        linestyle = 'dashed', color ='gray', linewidth = 2)

# Triangle side lengths
fontsize = 14
ax.text(0.5*np.cos(angle) - .02, 0.5*np.sin(angle)+.02,
        '1', rotation = math.degrees(angle), ha = 'center', va = 'bottom', size = fontsize)
ax.text(0.5*np.cos(angle), -.02, r"$\cos(\theta)$",
        rotation = 0, ha = 'center', va = 'top', size = fontsize)
ax.text(np.cos(angle) + .02, 0.5*np.sin(angle), r"$\sin(\theta)$",
        rotation = 0, ha = 'left', va = 'center', size = fontsize)

# make small arc and mark angle
x = np.cos(angles[angles<= angle])
y = np.sin(angles[angles<= angle])
ax.plot(0.2*x,0.2*y, color = 'black')
ax.text(0.2*np.cos(np.pi/10), 0.2*np.sin(np.pi/10),
        r" $\theta$", size = 14)

# clean appearance
%run ../../python/spine-mod.py
ax.set_xticks([-1, 1])
ax.set_yticks([-1, 1])
```

我们可以通过连接点 $(\cos(\theta_1),\sin(\theta_1)),...,(\cos(\theta_2),\sin(\theta_2))$ 来绘制从 $\theta_1$ 到 $\theta_2$ 的圆或弧线，其中在 $\theta_1$ 和 $\theta_2$ 之间包含足够多的中间角度，使得分段线性被平滑化，从而呈现出曲线的外观。在 9.1.2 小节中，我们将考虑如何对非单位圆做同样的事情。

### 9.1.2 非单位圆

单位圆的半径为一，且以原点为中心。我们如何获得其他圆的坐标？改变半径并将圆移离原点有两个步骤。

### 9.1.3 旋转与椭圆

现在我们从三角学跳转到线性代数。矩阵可以表示变换，例如旋转或拉伸。将旋转应用于圆上的每个点，如果对 $x$ 和 $y$ 坐标进行不同程度的拉伸，就会形成一个椭圆。

角度为 $\theta$ 的旋转可以表示为

$$\begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix}.$$

将 $x$ 维度拉伸一个标量 $r$ 可以表示为

$$\begin{bmatrix} r & 0 \\ 0 & 1 \end{bmatrix},$$

而 $y$ 维度的拉伸则表示为

$$\begin{bmatrix} 1 & 0 \\ 0 & r \end{bmatrix}.$$

每个矩阵都通过左乘该点（视为 $2 \times 1$ 列向量）与变换矩阵来逐点应用，

$$\begin{pmatrix} \bar{x} \\ \bar{y} \end{pmatrix} = T \begin{pmatrix} x \\ y \end{pmatrix}.$$

下面我们取一个圆，将其水平压缩、垂直拉伸，然后旋转。$x$ 值乘以 $\frac{1}{2}$，$y$ 值乘以 2，旋转角度为 45 度（$\frac{\pi}{4}$ 弧度）。变换构建如下。

```python
theta = np.pi / 4
rotation_matrix = np.matrix([[np.cos(theta), -np.sin(theta)], [np.sin(theta), np.cos(theta)]])

x_scale = 0.5
x_stretch = np.matrix([[x_scale, 0], [0, 1]])

y_scale = 2
y_stretch = np.matrix([[1, 0], [0, y_scale]])

transformation = rotation_matrix * y_stretch * x_stretch
```

下面我们绘制一个单位圆，然后应用变换创建一个椭圆。

```python
# Create a circle of points
angles = np.linspace(0, 2*np.pi, 100)
x_vals = np.cos(angles)
y_vals = np.sin(angles)

# Begin plot
fig, ax = plt.subplots(1,2)

# simplify axes names
ax0, ax1 = ax[0], ax[1]

# Plot a circle
ax0.plot(x_vals, y_vals)

# Mark the y and x directions/axes
# vertical axis
height = 1.2
p1 = np.array([0,-height])
p2 = np.array([0,height])
points = [p1,p2]
x_vertical = [p[0] for p in points]
y_vertical = [p[1] for p in points]
ax0.plot(x_vertical, y_vertical)

# horizontal axis
width = height
p1 = np.array([height,0])
p2 = np.array([-height,0])
points = [p1,p2]
x_horiz = [p[0] for p in points]
y_horiz = [p[1] for p in points]
ax0.plot(x_horiz, y_horiz)

# Make Ellipse
new_points = [transformation * np.matrix(p).T for p in zip(x_vals,y_vals)]

new_x = [np.array(x).flatten()[0] for x in new_points]
new_y = [np.array(x).flatten()[1] for x in new_points]

# new vertical axis
new_vertical = [transformation * np.matrix(p).T for p in zip(x_vertical, y_vertical)]
new_x_vertical = [np.array(x).flatten()[0] for x in new_vertical]
new_y_vertical = [np.array(x).flatten()[1] for x in new_vertical]

# new horizontal axis
new_horiz = [transformation * np.matrix(p).T for p in zip(x_horiz, y_horiz)]
new_x_horiz = [np.array(x).flatten()[0] for x in new_horiz]
new_y_horiz = [np.array(x).flatten()[1] for x in new_horiz]

# Plot ellipse etc
ax1.plot(new_x, new_y)
ax1.plot(new_x_vertical, new_y_vertical)
ax1.plot(new_x_horiz, new_y_horiz)

# Change axes appearance
args = -2,2
for ax_ in ax0, ax1:
    ax_.set_xlim(args)
    ax_.set_ylim(args)
    ax_.set_xticks(np.linspace(*args,5))
    ax_.set_yticks(np.linspace(*args,5))
ax0.set_aspect('equal')
ax1.set_aspect('equal')
```

## 9.2 直角三角形

理解直角三角形很重要，不一定是为了绘制直角三角形，而是为了理解任意两点之间的角度。连接两点的线段构成了直角三角形的斜边，正如在单位圆中所见。

对于直角三角形中除直角外的任意角度 $\theta$，我们可以讨论该角的对边和邻边。对边是直接与该角相对的边。与直角相对的边是斜边（在毕达哥拉斯定理中长度为 $c$）。SOHCAHTOA 助记符帮助我们理解边长与角度之间的关系。更清晰地写作 SOH-CAH-TOA，它代表正弦对边斜边、余弦邻边斜边、正切对边邻边，意味着

$$\sin \theta = \frac{\text{对边}}{\text{斜边}}$$
$$\cos \theta = \frac{\text{邻边}}{\text{斜边}}$$
$$\tan \theta = \frac{\text{对边}}{\text{邻边}}$$

其中 $\theta$ 是三角形的某个角度（以弧度为单位），对边、邻边和斜边指的是这些边的长度。

通过理解这些函数及其反函数，我们可以恢复图中的角度。这些函数在 math 模块中作为 sin()、cos() 和 tan() 可用。它们的反函数是 asin()、acos() 和 atan()，分别对应反正弦、反余弦和反正切。

math.atan() 是最有用的。取两个点以及连接它们的直线的斜率 $m$。那么 arctan($m$) = $\theta$ 就是这两点之间的角度，以弧度为单位。

```python
fig, ax = plt.figure(), plt.axes()

a = (1,2)
b = (7,6)

# rise over run
slope = (a[1] - b[1]) / (a[0] - b[0])
angle = math.atan(slope) # radians
degrees = math.degrees(angle)

top_angle = math

## add angle semi-circle
x = np.linspace(0, angle, 100)
ax.plot(0.5 * np.cos(x) + a[0],
        0.5 * np.sin(x) + a[1],
        color = 'black')
ax.text(0.5*np.cos(angle/2) + 1.1, 0.5*np.sin(angle/2) +
        2, s = r"${:.1f}".format(degrees) + r"^{\circ}$")

# top slope measured relative to a 90-deg rotation
top_slope = (b[0]-a[0])/(b[1]-a[1])
top_angle = math.atan(top_slope)
x = np.linspace(1.5*np.pi, 1.5*np.pi - top_angle, 100)
ax.plot(0.5*np.cos(x) + b[0],
        0.5*np.sin(x) + b[1],
        color = 'black')
label_angle = 1.5*np.pi - top_angle/2
ax.text(0.5*np.cos(label_angle) + b[0] - 0.13, 0.5*np.sin(label_angle) + b[1] - 0.2,
        s = r"${{:.1f}}".format(math.degrees(top_angle)) + r"^{\circ}$",
        ha = 'center')


# points on left and top
ax.plot([a[0], b[0]], [a[1], b[1]], linestyle = '',
        marker = 'o', color = 'black')

# make a right triangle
ax.plot([a[0], b[0]], [a[1], b[1]], linestyle = 'dashed',
        marker = 'o', color = 'gray', zorder = -1)
ax.plot([a[0], b[0]], [a[1], a[1]], linestyle = 'dashed',
        color = 'gray', zorder = -1)
ax.plot([b[0], b[0]], [a[1], b[1]], linestyle = 'dashed',
        color = 'gray', zorder = -1)
ax.axis('off')
```

# 第10章

### 应用

## 10.1 倾斜文本

假设你想给一条线添加标签。对于一条倾斜的线，你可能更希望文本与线平行，而不是像下面这样。

```python
plt.plot([0,1], [0,1])
plt.text(0.65, 0.5,
         s = 'label',
         size = 30)

ax = plt.gca()
# Cosmetics
ax.grid(False)
ax.set_xticks([])
ax.set_yticks([])
```

如果你知道正确的角度（以度为单位），rotation 参数可以帮上忙。这里的角度是 45 度或 $\frac{\pi}{4}$ 弧度。因此我们将第二行修改为 `plt.text(0.65, 0.5, 'label', size = 30, rotation = 45)`。

但这并没有达到我们想要的效果！绘图坐标系被拉伸了，因为我们没有调用 `ax.set_aspect('equal')`，而且文本没有重新计算角度以使其对齐。

现在让我们在一般情况下彻底解决这个问题，使用三角学，然后使用 `transform_angles`。这是一个我们将与变换 `ax.transData` 一起使用的方法。尝试替换 x2,y2 的值，看看这是否适用于任何角度。

```python
x1, y1 = 0, 0
x2, y2 = 1, 1
x = (x1, x2)
y = (y1, y2)

# plot
fig, ax = plt.figure(), plt.axes()
ax.plot(x,y)

# Find angles and then insert text
slope = (y2 - y1) / (x2 - x1)
true_angle = math.degrees(math.atan(slope))

# dummy_array is the point where the angles are anchored
dummy_array = np.array([[0,0]]) # doesn't matter what pair you use
# matplotlib.org/stable/api/transformations.html#matplotlib.transforms.Transform.transform_angles

plot_angle = ax.transData.transform_angles(
    np.array((true_angle,)),
    dummy_array)[0]
```

ax.text(np.mean(x), np.mean(y),
        s = 'label',
        rotation = plot_angle,
        fontsize = 30,
        va = 'top',
        ha = 'center')

ax.grid(False)
ax.set_xticks([])
ax.set_yticks([])
print(true_angle, plot_angle)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_130_0.png)

## 10.2 圆形排列

利用我们对单位圆的知识，无需借助数学包之外的额外帮助，我们就可以将一些点排列成一个圆。如果你想避免混合使用极坐标和笛卡尔坐标轴，这可能会很有用。

```
n_points = 10
pie_angle = 360/n_points # angle of each slice
starting_angle = 90

fig, ax = plt.subplots()

for i in range(n_points):

    angle = starting_angle + i*pie_angle
    angle = math.radians(angle)
    x = math.cos(angle)
    y = math.sin(angle)

    ax.plot([x],[y], 'o', markersize = 17 - i)

ax.set_aspect('equal')
ax.axis('off')
```

这段代码生成以下结果。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_131_0.png)

下面的代码同样利用三角函数来创建一个按渐变色着色的圆，类似于第6章。我使用了 `solid_capstyle = 'round'` 来圆滑绘制线条的端点，与默认设置相比，这能创造出更整洁的外观。

```
# make a circle gradient
start_color = 255/256, 59/256, 48/256 # red
end_color = 255/256, 255/256, 85/256 # yellow

# How many color changes
segments = 130

# Create figure
fig, ax = plt.figure(figsize = (8,8)), plt.axes()

# Start at 90 degrees and return clockwise
angles = np.linspace(2.5*np.pi, np.pi/2, segments + 1)

# Create the intermediate colors
colors = dict()
for i in range(3):
    colors[i] = np.linspace(start_color[i], end_color[i], segments)

# plot each arc
for i in range(segments):

    start_angle = angles[i]
    end_angle = angles[i+1]

    angle_slice = np.linspace(start_angle, end_angle, 100)

    x_values = np.cos(angle_slice)
    y_values = np.sin(angle_slice)

    rgb = colors[0][i], colors[1][i], colors[2][i]

    ax.plot(x_values, y_values,
            color = rgb,
            linewidth = 20,
            solid_capstyle = 'round')
    ax.set_aspect('equal')
    ax.axis('off')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_132_0.png)

## 10.3 网络图

网络在数学上表示为图——一组顶点以及它们之间的边。在绘制图时，有许多绘图算法可供选择。对于大型网络或复杂的算法，你应该使用像 `nxviz` 这样的现成包。对于小型网络，你可能想避免处理 NetworkX 和 nxviz，而是自己动手绘制。我们将介绍两种简单的布局：弧线图和无向图的圆形布局。

弧线图将所有点放置在一条直线上。连接线被绘制为从一个点到另一个点的弧线。

让我们考虑一个具有四个顶点的完全图，其中每一对顶点都相连。

```
fig, ax = plt.figure(), plt.axes()
x = np.linspace(0,1,4)
ax.plot(x, np.zeros(4),
        marker = 'o',
        linestyle = '',
        markersize = 13)

angles = np.linspace(0,np.pi,100)
for point in x:
    # connect other points
    other_x = x[x > point]
    # construct a half circle
    unit_x, unit_y = np.cos(angles), np.sin(angles)
    for other in other_x:
        # arc is centered between the two points
        shift = np.mean([point,other])
        r = (other - point)/2
        new_x = r*unit_x + shift
        new_y = r*unit_y
        ax.plot(new_x, new_y, zorder = -1)

ax.axis('off')
ax.set_aspect(1.5)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_133_0.png)

接下来我们转向圆形布局。这种布局将每个顶点放置在一个圆上。由于我们的图中只有四个顶点且均匀分布，这实际上会形成一个正方形。我们还为每条边添加了标签。

```
fig, ax = plt.figure(), plt.axes()

n_points = 4

# Draw vertices
angles = np.linspace(0, 2*np.pi, n_points + 1)[0:n_points]
x = np.cos(angles)
y = np.sin(angles)
ax.plot(x, y,
        marker = 'o',
        linestyle = '',
        markersize = 13)

# Draw Edges
points = [p for p in zip(x,y)]
counter = 1
for point, other in combinations(points,2):

    x = [p[0] for p in (point, other)]
    y = [p[1] for p in (point, other)]
    ax.plot(x, y, zorder = -1)

    # add a label
    label_point = .65*np.array(point) + .35*np.array(other)

    run = x[1]-x[0]
    rotation = 90
    ha = 'left'
    if run != 0:
        line_slope = (y[1]-y[0])/(x[1]-x[0])
        rotation = math.atan(line_slope)
        rotation = math.degrees(rotation)
        ha = 'center'
    else:
        print(point, other, rotation)

    # get rgb then blend with white
    line_color = mpl.colors.to_rgb("C"+str(counter))
    lighter = .8*np.ones(3) + .2*np.array(line_color)
    ax.text(label_point[0], label_point[1],
            'label', rotation = rotation,
            bbox = dict(facecolor = lighter),
            va = 'center',
            ha = 'center'
            )

    counter += 1

    ax.axis('off')
    ax.set_aspect('equal')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_135_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_135_1.png)

## 10.4 托尼·霍克的垂直回环

托尼·霍克在1998年成为第一个在垂直回环中滑板的滑板手。我们借助旋转矩阵，在二维空间中纪念这一成就。单位圆就是我们的垂直回环，我们添加两个较小的圆来代表滑板。这就是三角函数。小圆被放置在从单位圆原点出发的一条射线上，以确保它们会与回环内切。在第一个子图中，我们将滑板放置在坡道的底部。虽然不使用旋转矩阵也能生成相同的图形，但我们使用它，这样第一个子图本质上可以通过旋转滑板轮子向上并绕回环运动而被反复重用。

```
thetas = np.linspace(0,2*np.pi,8)[0:-1]
fig = plt.figure(figsize = (12,3))

# Set radius for skateboard wheels
radius = 0.1

# Make individual subplots
for key, theta in enumerate(thetas):
    rotation_matrix = np.matrix([[np.cos(theta), -np.sin(theta)], [np.sin(theta), np.cos(theta)]])

    # Create panel for one frame
    ax = fig.add_subplot(1, len(thetas), key+1)
    ax.set_aspect('equal')

    # Plot the loop itself
    angles = np.linspace(0, 2*np.pi, 100)
    x = np.cos(angles)
    y = np.sin(angles)
    ax.plot(x,y)

    # Make skateboard wheels at bottom of the ramp
    # and then rotate them counter-clockwise according to theta
    centers = list()
    for ang in 1.5*np.pi, 1.6*np.pi:
        center = (1-radius)*np.cos(ang), (1-radius)*np.sin(ang)

        # rotate
        point = np.matrix(center).T
        rotated_point = rotation_matrix*point
        rotated_point = np.array(rotated_point).flatten()
        centers.append(rotated_point)

        # make wheel around new center
        wheel_x = radius*x + rotated_point[0]
        wheel_y = radius*y + rotated_point[1]

        ax.plot(wheel_x, wheel_y)

    # connect the two wheel centers
    c1, c2 = centers
    ax.plot([c1[0],c2[0]], [c1[1],c2[1]])

    ax.axis('off')

    xlim = ax.get_xlim()
    ax.plot(xlim, [-1,-1],
            color = 'C0',
            zorder = -1)
```

tony-hawk.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_137_0.png)

# 第三部分

# 诗意

![](img/42c9ac4ba8df2a95636e0731bc97be6f_138_0.png)

*牛顿* 威廉·布莱克（公有领域）

# 第11章

# 诗意

据报道，乔治·W·布什总统对显示朝鲜和韩国夜间景象的卫星图片非常着迷。韩国灯火通明，而其共产主义邻国则一片漆黑，可能会被误认为是一堆坏掉的像素。这些图片，就像任何数据可视化一样，传达并提炼了大量信息。布什的前顾问凯伦·休斯说，对布什而言，这些图片展示了“自由带来的光明与机遇，以及压迫性政权带来的黑暗”。这些图片，就像任何数据可视化一样，传达并提炼了大量信息。而且，就像一个有效的新颖数据可视化一样，这些图片引发了更积极的兴趣。

散文之后，我们接近了光谱的这一端。Scruton 2015 认为“诗歌关注的是作为一种启示的真理”，与散文的“关于性”截然不同。Scruton 补充道：“当济慈写下他的《夜莺颂》时，他不仅仅是在描述这只鸟和它的歌声：他赋予了它价值。”所以，我们在这里，试图通过呈现方式赋予一些数据以价值。

这是一种不同的任务，你可以在理解数据的重要见解并拥有编辑视角后承担。当劳工统计局报告失业数字时，不应该被编辑化——散文式的折线图和表格就足够了。但有时，你的受众会从预先消化过或更具艺术感的数据呈现中受益。

为此，本部分旨在帮助你构建有趣的图表，主要是通过更审慎地使用 Artist 对象。这

## 第十一章 诗歌

这也将帮助你构建散文式的情节，因为当更简单的方法行不通时，你也可以用这些对象从头开始构建情节。这会更加费力。诗人在其职业生涯中写的字数确实比散文作家少。

## 第十二章

### 应用

#### 12.1 活动日历

让我们从一个散文式柱状图开始，并将其转化为诗歌。假设你有一个目标：每天至少练习小提琴30分钟，并且你已经跟踪了一整周的练习时间。

```python
violin_practice = {'Monday': 0,
                   'Tuesday': 20,
                   'Wednesday': 10,
                   'Thursday': 0,
                   'Friday': 40,
                   'Saturday': 30,
                   'Sunday': 0}

pd.Series(violin_practice).plot.bar()
plt.axhline(30)
plt.ylabel('Minutes of Practice')
plt.text(0, 30, 'Goal', color = 'C0')
plt.title('Violin Practice')
```

violin-bar.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_143_0.png)

这创建了一个完全没问题的图表。但诗人可能会说，为什么要费劲处理所有这些数字，从而模糊了核心意义？我们只需要知道是否达到了30分钟的目标。这种简化可能更具激励性。可能有一些心理学研究支持这一点，但我们将在不诉诸任何此类权威的情况下继续，因为这些研究往往无法复现。让我们创建一个简单的活动日历。

```python
fig, ax = plt.figure(figsize = (8,5)), plt.axes()
spacing_scale = 2.5

for idx, day in enumerate(violin_practice):
    hit_target = violin_practice[day] >= 30

    facecolor = 'black' if hit_target else 'white'
    c = plt.Circle((idx*spacing_scale, 1),
                    radius = .4,
                    facecolor = facecolor,
                    edgecolor = 'black')
    ax.add_artist(c)
    ax.text(idx*spacing_scale, 0,
            s = day,
            ha = 'center',
            va = 'center')

# Eliminate Clutter
ax.set_aspect('equal')
ax.axis('off')

# Set plot window
ax.set_xlim([-1, 6*spacing_scale+1])
ax.set_ylim([0, 2])
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_144_0.png)

你可能心里想着如何进一步美化这个图表。也许应该对那些练习了小提琴但未达到30分钟的日子给予部分认可。或许在这些日子，圆圈可以用浅灰色填充。关键在于，我们正在创建一个我们认为可能更具激励性的图表。

像 Duolingo 或 Peloton 这样的应用将用户体验游戏化，其中一部分就是奖励连续多天的活动。让我们尝试增强图表，使连续记录更加突出。我们将通过添加黄色边框颜色并在连续记录持续时增加其粗细来实现这一点。这为连续记录增加了一些视觉奖励，这在之前的图表中并不明显。

```python
violin_practice = {'Monday': 30,
                   'Tuesday': 0,
                   'Wednesday': 30,
                   'Thursday': 30,
                   'Friday': 40,
                   'Saturday': 0,
                   'Sunday': 60}

fig, ax = plt.figure(figsize = (8,5)), plt.axes()
spacing_scale = 2.5

streak = 0
for idx, day in enumerate(violin_practice):

    hit_target = violin_practice[day] >= 30
    streak += 1*hit_target
    streak = streak if hit_target else 0

    facecolor = 'black' if hit_target else 'white'
    edgecolor = 'yellow' if hit_target else 'black'
    c = plt.Circle((idx*spacing_scale,1),
                    radius = .4,
                    facecolor = facecolor,
                    edgecolor = edgecolor,
                    linewidth = 0.5 + streak)
    ax.add_artist(c)
    ax.text(idx*spacing_scale, 0,
            s = day,
            ha = 'center',
            va = 'center')

# Eliminate Clutter
ax.set_aspect('equal')
ax.axis('off')

# Set plot window
ax.set_xlim([-1, 6*spacing_scale+1])
ax.set_ylim([0, 2])
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_145_0.png)

### 12.2 热力图

#### 12.2.1 谷歌趋势

我们有一个csv文件，其中包含计算机科学家格蕾丝·霍珀和诺贝尔经济学奖得主埃莉诺·奥斯特罗姆按月统计的谷歌搜索趋势热度数据。我们将尝试用几个热力图来可视化这些趋势。

首先，让我们导入数据。如果出于某种奇怪的原因你想用matplotlib来完成这样的任务，我们甚至可以用matplotlib在表格中查看数据。

```python
url = 'https://github.com/alexanderthclark/MPL-Data/raw/main/HopperOstromTrends.csv'
df = pd.read_csv(url, index_col = 'Month')
fig, ax = plt.subplots()
ax.axis('off')
n = 10 # how many rows
ax.table(cellText = df.head(n).values,
         rowLabels = df.head(n).index,
         colLabels = list(df),
         loc = 'center')
```

mpl-table.py

| | Grace Hopper | Elinor Ostrom |
|---|---|---|
| 2004-01 | 7 | 0 |
| 2004-02 | 7 | 0 |
| 2004-03 | 12 | 0 |
| 2004-04 | 8 | 0 |
| 2004-05 | 3 | 0 |
| 2004-06 | 6 | 1 |
| 2004-07 | 3 | 1 |
| 2004-08 | 1 | 1 |
| 2004-09 | 10 | 1 |
| 2004-10 | 8 | 3 |

表格非常无聊。一个 `df.plot()` 折线图能很好地展示这些趋势，但让我们继续制作热力图。这里我们只有两行数据，但想象一下如果我们的数据集中有更多列。折线图就会变成一团乱麻。热力图通过为每个数据系列提供自己的通道，在避免这种情况时很有用。将此视为一个应用的示例，当你有额外的杂乱信息时，它会有所帮助。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_147_0.png)

Matplotlib 提供了 `imshow()` 轴方法，专门用于此目的。稍后，我们将通过向图表添加自己的艺术家对象来创建我们自己的热力图。

#### 使用 `imshow()`

首先，我们可以用转置后的数据框调用 `imshow()`，以了解该方法的作用。进行转置是为了让时间（数据框的行）位于 x 轴上。`aspect` 参数本质上使图表更高。将 `aspect` 设置为 20，每个单元格的高度是其宽度的 20 倍。最后，我用 `cmap = 'Oranges'` 更改了颜色映射，创建了一个单色地图，其中较深的橙色表示较高的搜索量。

```python
fig, ax = plt.figure(figsize = (10,3)), plt.axes()
ax.imshow(df.T,
          aspect = 20,
          cmap = 'Oranges')
ax.set_title("Google Search Trends")
```

heat-basic.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_147_1.png)

一个明显的问题是我们没有有用的标签或刻度，不像我们通过简单的 `df.plot()` 调用可以免费获得的那样。这将通过我们在第 2.3 节学到的刻度自定义来解决。另一个问题是我们的数据表现不佳。由于一个异常值，趋势被淹没了。2013 年 12 月，格蕾丝·霍珀出现在谷歌涂鸦中，引发了大量搜索。所有其他月份都相形见绌。默认情况下，`imshow` 使用线性缩放映射，其中最低值位于颜色映射的底部，最高值位于顶部。结果，几乎所有的观测值都位于颜色映射的底部。可以直接转换数据，也可以更改 `imshow()` 的行为。我们可以用 `norm` 参数转换数据，或者用 `vmin` 和 `vmax` 手动设置颜色映射的顶部和底部值。

首先，我们使用 `mpl.colors.LogNorm()` 在归一化之前对数据进行对数变换。我们还手动稀疏了 x 轴刻度（而不是使用格式化器），然后手动重新标记刻度。

```python
fig, ax = plt.subplots(figsize = (10,3))
ax.imshow(df.T,
          aspect = 20,
          cmap = 'Oranges',
          norm = mpl.colors.LogNorm())
ax.set_title("Google Search Trends")

thinning = 12 # label every 12th month
ax.set_xticks(range(0,len(df),thinning))
ax.set_xticklabels(list(df.T)[::thinning],
                   rotation = 30)
ax.set_yticks(range(2))
ax.set_yticklabels(df.T.index)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_148_0.png)

数据转换有助于原始折线图中看到的趋势更加突出。埃莉诺·奥斯特罗姆的搜索兴趣一直保持稳定，除了 2009 年她与奥利弗·威廉姆森一起获得诺贝尔经济学奖时出现的峰值。由于 2013 年的谷歌涂鸦，格蕾丝·霍珀的搜索兴趣激增

Google Doodle 仍然引人注目，但每年在 Grace Hopper 大会（通常在十月初举行）前后出现的兴趣高峰更为明显。也许你觉得这种变换让热力图变得过于嘈杂。我们可以通过降低颜色梯度达到最大值的阈值，来保持原始线性缩放热力图的宁静感，同时让兴趣高峰更加可见。下面我们将通过降低 `vmax` 来实现这一点。默认情况下，`vmax` 使用数据的最大值（在我们的例子中是 100）。设置 `vmax = 50` 意味着热力图中 50 到 100 之间的值在颜色上不再有区分。我们还将添加一个颜色条。

```python
fig, ax = plt.subplots(figsize = (10,5))
s = ax.imshow(df.T,
             aspect = 20,
             cmap = 'Oranges',
             vmax = 50)

thinning = 12
ax.set_xticks(range(0,len(df),thinning))
ax.set_xticklabels(list(df.T)[::thinning],
                   rotation = 30,
                   ha = 'left')

ax.set_yticks(range(2))
ax.set_yticklabels(df.T.index)
ax.xaxis.set_tick_params(labeltop = True,
                         labelbottom = False,
                         labelsize = 10,
                         tick20n= True,
                         tick10n = True)
cbar = fig.colorbar(mappable = s,
                     ax = ax,
                     orientation = 'horizontal',
                     pad = 0.04,
                     extend = 'max')

ax.set_title("Google Search Trends",
             size = 18,
             pad = 12,
             loc = 'center')
```

## 12.2.2 NHL 常规赛记录

进行中。下面是一种热力图。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_150_0.png)

```python
from PIL import Image

fig, ax = plt.subplots(figsize = (10,10), facecolor = (.98, .98, .98))
teams = 'ABCDEF'
years = range(2002,2009)
ax.set_aspect('equal')
ax.axis('off')

y_pad = -1
for team_key, team in enumerate(teams):
    for year_key, year in enumerate(years):

        year_str = str(year)[-2:] + "-" + str(year+1)[-2:]

        record = min(1,np.random.random()**(team_key+1) + .05)
        if year != 2004:
            circ = plt.Circle((year_key, y_pad*team_key),
                              radius = .25 + (record/2),
                              color = 'C0',
                              alpha = record)
            ax.add_artist(circ)
            ax.text(year_key, y_pad*team_key,
                    s = str(round(100*record))+"%",
                    va= 'center',
                    ha = 'center')

        if year_key == 0:
            ax.text(year_key - 1, y_pad*team_key,
                    s = team,
                    ha = 'right',
                    va= 'center')

        if team_key == 0:
            ax.text(year_key, y_pad*team_key + 1,
                    s = year_str,
                    ha = 'center',
                    va= 'bottom')

ax.set_ylim(y_pad*5 - 1, 1)
ax.set_xlim(-1.5, len(years))

# lockout annotation
string = 'No Season Due To Lockout'
ax.text(2, 0,
        s = '\n'.join(string),
        va= 'top',
        ha = 'center',
        size = 15)

# Add Logo
file = '../../images/predators.png'
img = np.asarray(Image.open(file))
off_img = mpl.offsetbox.OffsetImage(img, zoom=.016)
ab = mpl.offsetbox.AnnotationBbox(off_img, (-1, 0),
                                  xycoords='data',
                                  frameon = False)
#ax.add_artist(ab)
ax.text(.5, 1.05,
        s = "Hockey Regular Season Records",
        size = 20,
        ha = 'center',
        va = 'bottom',
        transform = ax.transAxes)
```

hockey-heat.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_152_0.png)

## 12.3 有向图

有向图出现在许多场景中。对于绘制大型图形，例如社交网络中的关注者-被关注者关系，你最好使用 networkx 和 nxviz 等包。在其他情况下，手动操作可能效果更好。graphviz 库是一个可能的解决方案。在这里，我们将直接使用 matplotlib。有向图的一个用例可能是用于说明表示因果理论的有向无环图（或 DAG）。在有向无环图框架中（主要与 Judea Pearl 在因果推断方面的工作相关），从 X 到 Y 的有向边意味着 X 导致 Y，至少部分如此。这非常适合绘图。下面我们将使用 `plt.circle()` 绘制节点，并使用 `ax.annotate()` 创建边来制作一个图。

在这里，我们将节点创建为圆形对象，然后使用 `ax.annotate()` 绘制边。下面，圆形节点由函数 `make_node()` 创建。然后，有向边由 `directed_edge()` 绘制。这不允许从一个节点回到其自身的边。

```python
def make_node(center, radius = 'auto', label = '', ax = None):
    """Plot labeled circle object to represent a node.
    Run after any changes to axes limits, aspect
    changes, etc if using radius = 'auto'."""
    if ax is None:
        ax = plt.gca()
    t = ax.text(center[0], center[1], label, ha = 'center', va = 'center')
    if radius == 'auto':
        plt.gcf().canvas.draw()
        box = t.get_window_extent().transformed(ax.transData.inverted())
        width = box.x1 - box.x0
        radius = (width/2)*1.2
    c = plt.Circle(center, radius,
                    facecolor = (.9,.99,.9),
                    edgecolor = 'black')
    ax.add_artist(c)
    return c
```

dag-node.py

```python
def directed_edge(c1, c2, ax = None):
    """Draw an arrow from c1 to c2."""

    if ax is None:
        ax = plt.gca()

    center1 = c1.center
    center2 = c2.center

    length = np.linalg.norm(np.array(center1) - np.array(center2))

    r1 = c1.get_radius()
    r2 = c2.get_radius()

    x1, x2 = center1[0], center2[0]
    y1, y2 = center1[1], center2[1]

    # Find start and end of arrow based on circle radii
    # based on linear weights from convex combos
    tail_weight = r1 / length
    tail_x = (1-tail_weight)*x1 + tail_weight*x2
    tail_y = (1-tail_weight)*y1 + tail_weight*y2

    head_weight = r2/ length
    head_x = (1-head_weight)*x2 + head_weight*x1
    head_y = (1-head_weight)*y2 + head_weight*y1

    ax.annotate('', xy = (head_x, head_y),
                xytext = (tail_x, tail_y),
                arrowprops = dict(headwidth = 14,
                                 linewidth = .1,
                                 width = 2))
```

dag-edge.py

## 12.4. 速度表

下面绘制的 DAG 描述了这样一个理论：一个论点的说服力是由其逻辑严密性和传达时的分贝水平共同决定的。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(1)
ax.set_xlim(-4,4)
ax.set_ylim(-3,3)
ax.axis('off')

persuasive = make_node((0,1.5), 1, 'Persuasiveness')
logic = make_node((2.5,-1.5), 1, 'Logic')
decibels = make_node((-2.5,-1.5), 1, 'Decibels')

directed_edge(logic, persuasive)
directed_edge(decibels, persuasive)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_154_0.png)

## 12.4 速度表

控制室或车辆仪表盘上的所有仪表都有一种吸引力。如果你能让仪表盘变得吸引人，你的利益相关者就会更频繁地访问它们。我们将创建一个类似速度表的简单仪表，为报告单个百分位数值增添一些视觉趣味。我们将运用在第 9.1.3 节中学到的关于旋转点的知识。仪表的值将从 0% 到 100%，并将这些值沿着一个半圆放置。仪表的指针将指向一个特定的已实现百分位数值。我们使用旋转矩阵来找到放置指针的正确角度。

```python
def rotation(theta):
    """Construct rotation matrix for angle theta in
    radians."""
    rotation_matrix = np.matrix([[np.cos(theta), -np.sin(theta)], [np.sin(theta), np.cos(theta)]])
    return rotation_matrix


def speedometer(percentile, ax = None, fsize = 20):
    """Constructor speedometer plot along the half
    circle from 0 to pi."""
    # Make half circle from 0 to pi
    angles = np.linspace(0, np.pi, 100)
    x = np.cos(angles)
    y = np.sin(angles)
    if ax is None:
        ax = plt.gca()
    ax.set_aspect('equal')
    ax.axis('off')
    ax.plot(x,y, linewidth = 3, color = 'black')

    # Calculate angle for percentile
    theta = -np.pi * (percentile/100)

    # Draw hand initialized at 180 degrees
    length = 0.8
    base = np.matrix([0,0])
    tip = np.matrix([-length,0])
    points = [base,tip]
    new_points = [rotation(theta)*p.T for p in points]
    x = [np.array(p).flatten()[0] for p in new_points]
    y = [np.array(p).flatten()[1] for p in new_points]

    ax.plot(x,y, color = 'darkred',
            linewidth = 4, solid_capstyle = 'round')
    ax.plot(0,0, marker = 'o',
            color = 'darkred', markersize = 10)

    # Mark every 10pp
    ticks = np.linspace(0,180, 11)
    for angle in ticks: #np.arange(0,181, step = step):
        radians = math.radians(angle)

        # tick line
        x1, y1 = np.cos(radians), np.sin(radians)
        x2, y2 = .95*x1, .95*y1
        ax.plot([x1,x2], [y1,y2],
                color = 'black', zorder = -1)

        # place text label by tick
        raw = 180 - angle
        ptile = raw/180 * 100
        s = "{:.0f}%".format(ptile)
```

## 12.4. 速度表

```python
ax.text(.9*x2, .9*y2, s,
        ha = 'center', zorder = -1)

# 在数值上添加一个半透明的文本，为什么不呢
# 可以编辑以包含原始值或任何想要的内容
ax.text(0.04, .15, '{:.0f}%'.format(percentile),
        va= 'bottom',
        ha = 'center',
        size = fsize,
        alpha = 0.2)
```

```python
speedometer(100, fsize = 65)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_156_0.png)

你可能需要根据情况对尺寸和间距进行进一步修改。下面，我们看到刻度标签有些拥挤。

```python
fig, axx = plt.subplots(1,3, figsize = (10,3))

for ax, p in zip(axx, [20, 50, 80]):
    speedometer(p, ax = ax, fsize = 33)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_156_1.png)

# 第12章. 应用

# 第四部分

# 专题

![](img/42c9ac4ba8df2a95636e0731bc97be6f_158_0.png)

《独角兽与圣母》 作者：多梅尼基诺（公有领域）

# 第13章

# 三元图

## 13.1 三元图

本节介绍 [python-ternary 包](https://github.com/marcharper/python-ternary)。你需要使用 pip 或 conda 安装此包才能跟随操作。你可以使用它在二维单纯形中制作各种图表。也就是说，你可以制作三角形图，其中三角形中的一个点代表对三种可能结果的特定多项式分布。也就是说，该三角形是空间 $\{(p_1, p_2, p_3) \in \mathbb{R}^3 : p_1 + p_2 + p_3 = 1 \text{ and } p_i \in [0, 1] \text{ for } i = 1, 2, 3\}$ 的二维投影。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_160_0.png)

我在几门经济学课程中遇到过这些图表。[Bill Sandholm](https://en.wikipedia.org/wiki/Bill_Sandholm) 教授在他的进化博弈论课程和研究中特别令人难忘地使用了这些图表。

# 第13章. 三元图

这些图表并非最适合包含在本文中的选择。这是一种个人喜好，也是对其他博弈论者的偏爱。

运行 `import ternary` 后，构建图表与我们在第1章中介绍的内容没有太大不同。从图形和三元轴对象开始。然而，`ternary.figure()` 将同时创建这两个对象。它没有类似于 `plt.axes()` 的函数，因为它更接近模仿 `plt.subplots(1,1)` 而不是 `plt.figure()`。但它并非完美的复制品。例如，没有 `figsize` 参数，但可以通过图形方法 `set_size_inches` 进行调整。

```python
figure, tax = ternary.figure()# 一个绘图对象的元组
figure.set_size_inches(4,4)
tax.set_background_color('orange')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_161_0.png)

```python
# 创建绘图
scale = 1 # 边长
figure, tax = ternary.figure(scale=scale)

# 绘制边界
tax.boundary(linewidth= 2.0,
             axes_colors = {'l':'red', 'r': 'blue', 'b': 'green'})
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_162_0.png)

接下来，让我们使用 `scatter` 方法添加一些点，其工作方式与你预期的一样。

```python
scale = 1
figure, tax = ternary.figure(scale=scale)

# 绘制边界
tax.boundary(linewidth= 2.0)

# 散点
points = [(1,0,0), (0,1,0), (0,0,1), (1/3, 1/3, 1/3)]
tax.scatter(points,
           marker = 'o',
           color = ['red', 'yellow', 'green', 'blue'],
           s = 100)
```

scatter-ternary.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_162_1.png)

上面的 $x$ 和 $y$ 轴刻度对应于底部和右侧轴，但这可能会令人困惑，因为 $(0,0)$ 的 $x, y$ 点在三元图中是点 $(0,0,1)$。因此，你可能希望通过完全移除这些刻度和轴来美化图表。

这可以通过 `tax.get_axes().axis('off')` 来完成。这就像 `ax.axis` 一样工作，因此我们也可以传递 `'equal'` 来使轴相等。使用 `gridlines` 方法添加网格线也有助于视觉。下面进行了演示。水平网格线对应于沿右侧轴的值。负斜率的网格线对应于左侧轴。正斜率的网格线对应于底部轴。这些网格线垂直于沿每个轴上升的方向，并且，就像典型的图表一样，它们显示了特定轴值恒定的位置。

```python
scale = 1
figure, tax = ternary.figure(scale=scale)
tax.set_background_color('orange',
                        alpha = 0.5)

# 沿三角形边缘添加刻度
tax.ticks(axis = 'lbr',
           multiple = .25,
           tick_formats = '%.2f',
           offset= 0.02,
           linewidth = 0)

tax.gridlines(multiple = .25,
              color = 'gray',
              linewidth = 0.5,
              linestyle = 'solid')

points = [(0.25, 0.25, 0.5)]
tax.scatter(points,
            marker = 'o',
            color = ['black'],
            s = 100)

tax.boundary(linewidth= 2.0)
tax.get_axes().axis('equal')
tax.get_axes().axis('off')
```

grid-ternary.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_164_0.png)

## 13.2 应用：石头、剪刀、布

在本章中，我们将分析石头剪刀布游戏。如果你需要回顾一下，有两个玩家同时选择石头、剪刀或布中的一种动作。石头赢剪刀，剪刀赢布，布赢石头。选择相同的动作会导致平局。你的任务是根据你对对手选择的预期来选择一个动作。

首先，我们将构建一个热图，显示根据对手对三种动作的概率分布，选择特定动作的净胜率，因此单纯形中的一个点是该对手的策略，颜色代表你获胜的频率。以下是我们将在制作热图时使用的函数，计算一个动作对特定分布的净胜率。

```python
def winning_pct(p, action = 'rock'):
    """给定一个动作选择和对手的策略 p（p 是石头、剪刀和布的概率分布），
    净胜率是多少。"""

    if action.lower() == 'rock':
        winning_pct = p[2] # 获胜概率
        net = p[2] - p[1] # 获胜概率 - 失败概率

    elif action.lower() == 'paper':
        winning_pct = p[0]
        net = p[0] - p[2]

    elif action.lower() == 'scissors':
        winning_pct = p[1]
        net = p[1] - p[0]
    else:
        raise ValueError("输入不是有效的动作")

    return net
```

现在，我们可以使用函数 `winning_pct` 和 `heatmapf` 方法创建热图。

```python
figure, tax = ternary.figure(scale = 20)
# 调整上面的 scale 以获得更高的分辨率
figure.set_size_inches(9, 8)

# 添加热图
tax.heatmapf(winning_pct, boundary=True,
             style="triangular",
             cmap = 'Purples',
             colorbar = False)

tax.boundary(linewidth=2.0)

title = '如果我选择石头的净胜率'
tax.set_title(title + " \n")

tax.right_corner_label('石头',
        position = (.88,0.05,.09), fontsize=10)
tax.top_corner_label('布',
        position = (.01,1.11,.005),fontsize=10)
tax.left_corner_label('剪刀',
        position = (.07,0.05,1), fontsize=10)

tax.get_axes().axis('off')
# 解决标签 bug 的变通方法
tax._redraw_labels()
```

# 13.2. 应用：石头、剪刀、布

![](img/42c9ac4ba8df2a95636e0731bc97be6f_166_0.png)

上述内容的自然延伸可能是重复上述过程，假设你选择石头，然后对动作布和剪刀进行同样的操作。这可以通过简单地更改 `winning_pct` 函数中的默认动作来完成。对于博弈论者来说，更有趣的问题是，给定我对动作的概率分布，我的最佳应对是什么？下面的代码绘制了两个动作之间成对无差异的区域。然后，我们将单纯形划分为三个最佳应对区域。

```python
scale = 1
figure, tax = ternary.figure(scale = scale)
# 调整上面的 scale 以获得更高的分辨率
figure.set_size_inches(9, 8)

# 石头 > 布
# s - p > r - s
# 2s > r + p
p1 = (2/3, 0, 1/3) # 石头、剪刀、布的顺序
p1 = scale * np.array(p1)
p2 = (0, 2/3, 1/3)
p2 = scale * np.array(p2)

tax.line(p1, p2,
          linewidth=3.,
          marker='s',
          color='green',
          linestyle=':')
tax.annotate(' R < P', (.75*p1 + .25*p2),
```

## 第13章 三元图

```python
color = 'green',
    ha = 'left',
    va = 'top')
tax.annotate('R > P  ', (.75*p1 + .25*p2),
    color = 'green',
    ha = 'right',
    va= 'bottom')
```

```python
# Rock > Scissors
# s - p > p - r
# s + r > 2p
p1 = (2/3, 1/3, 0) # rps ordering
p1 = scale * np.array(p1)
p2 = (0, 1/3, 2/3)
p2 = scale * np.array(p2)
```

```python
tax.line(p1, p2,
    linewidth = 3.,
    marker = 's',
    color = 'blue',
    linestyle = ":",
    label = 'RockScissors')
tax.annotate('R > S', (.75*p1 + .25*p2),
    color = 'blue',
    ha = 'left',
    va = 'top')
tax.annotate('R < S', (.75*p1 + .25*p2),
    color = 'blue',
    ha = 'right',
    va= 'bottom')
```

```python
# Paper > Scissors
# r - s > p - r
# 2r > p + s
p1 = (1/3, 2/3, 0) # rps ordering
p1 = scale * np.array(p1)
p2 = (1/3, 0, 2/3)
p2 = scale * np.array(p2)
```

```python
tax.line(p1, p2,
    linewidth = 3,
    marker = 's',
    color = 'red',
    linestyle = ":")
```

```python
tax.annotate('S > P ', (.75*p1 + .25*p2),
    color = 'red',
    ha = 'left',
    va = 'top')
tax.annotate(' S < P', (.75*p1 + .25*p2),
    color = 'red',
    ha = 'right',
    va= 'bottom')

tax.boundary(linewidth=2.0)

# Make pretty as desired
title = 'Pairwise Comparisons'
tax.set_title(title + " \n")

tax.right_corner_label('Rock',
                        position = (.88,0.05,.09),
                        fontsize=10)
tax.top_corner_label('Paper',
                     position = (.01,1.11,.005),
                     fontsize=10)
tax.left_corner_label('Scissors',
                      position = (.07,0.05,1),
                      fontsize=10)

tax.get_axes().axis('off')
tax._redraw_labels()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_168_0.png)

我们可以使用 `heatmap` 方法为最佳应对区域着色，尽管这需要一些工作。首先，我们需要编写一些纯Python代码。回想一下，`heatmap` 需要点与所需颜色之间的对应关系。我们不会使用颜色映射表，而是会以RGBA值的形式显式传递颜色。这有点取巧，因为生成的图表及其颜色不会具有热图典型的有序解释。

```python
def color_point(x, y, z):
    """Given an opponent plays rock at chance x, paper
    at y, and scissors at z, what is the best response?
    Best responses are mapped to RGB colors."""

    # winning pcts for possible responses
    rock_net = z - y
    paper_net = x - z
    scissors_net = y - x

    # get best response as highest net winning pct
    list_  = [rock_net, paper_net, scissors_net]
    best = list_.index(max(list_))

    # map into RGB color weights
    colors = [0, 0, 0]
    colors[best] = 1

    # return RGB tuple with fourth value for opacity (
    alpha)
    return (*tuple(colors), 1.)
```

```python
# Adapted from https://github.com/marcharper/python-
# ternary/blob/master/README.md RGBA section
def generate_heatmap_data(scale=10):
    from ternary.helpers import simplex_iterator
    d = dict()
    for (i, j, k) in simplex_iterator(scale):
        d[(i, j, k)] = color_point(i, j, k)
    return d

# Scale should be chosen high enough for sharp
# resolution
scale = 200
data = generate_heatmap_data(scale)
figure, tax = ternary.figure(scale=scale)
figure.set_size_inches(9, 8)

tax.heatmap(data, style="hexagonal",
    use_rgba=True, colorbar = False)
tax.boundary()
tax.set_title("Best Response Zones")

# Label the corners
labels = 'Rock', 'Paper', 'Scissors'
tax.right_corner_label(labels[0],
    position = (.88,0.05,.09), fontsize=10)
tax.top_corner_label(labels[1],
    position = (.01,1.11,.005),fontsize=10)
tax.left_corner_label(labels[2],
    position = (.07,0.05,1), fontsize=10)

# Label best response zones
tax.annotate("Play Rock",
    (.1* scale,.1 * scale,.8 * scale), weight = 'bold')
tax.annotate("Play Paper",
    (.8*scale, .1*scale, .1*scale), ha = 'right',
    weight = 'bold')
tax.annotate("Play Scissors",
    (.15*scale, .7*scale, .15*scale), ha = 'center',
    color = 'white',  weight = 'bold')

# Clear background and axes
tax.clear_matplotlib_ticks()
tax.get_axes().axis('off')
tax._redraw_labels()
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_170_0.png)

任何检查上述数据的人都会注意到，三角形中的点不是正确的概率向量，因为它们的总和是我们的 `scale` 值200，而不是1。对于这个应用来说，这无关紧要。选择更高的比例是为了在最佳应对区域之间创建更清晰、精确的边界。

## 第14章

## 统计学导论

自2022年秋季以来，我一直教授统计学导论，并且对我的图表非常讲究。根据我大学伦理学教授的说法，美的体验是人类的善，而统计学则不是。¹ 这并没有为制定统计学导论教学大纲提供良好的优先级排序，但作为一名教师，我至少尝试让我的幻灯片和笔记变得有点美。看到一个学生在iPad上捏合缩放，而某个特定的图表没有像素化或以其他方式暴露任何缺陷，这是一个美妙的时刻。

我所有的课程材料图表都是用Python制作的。使用Python工作的优势在于，嗯，就是使用Python工作。我们能够在代码中混合使用Python的统计函数，因此我们获得了比任何手绘（无论是铅笔和纸上还是拖动光标）更高的精度。我们还可以创建高质量的矢量格式图像，如PDF或SVG，这意味着我们可以缩放而不会降低图像质量。

确实，你可能使用R或Tikz等语言实现相同的目标。事实上，对于概率树，我仍然使用Tikz。否则，我对于选择Python没有任何歉意。在本章中，我包含了统计学中出现的一些常见应用。

¹向已故的阿方索·戈麦斯-洛博致敬。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_173_0.png)

### 14.1 概率图

下面，我们绘制维恩图来考虑两个集合 $A$ 和 $B$ 的集合运算。这些集合被勾勒为圆形，要么通过绘制轮廓，要么通过使用Circle艺术家对象。集合运算的结果将用灰色填充。这可能很棘手，因为我坚持圆形轮廓（Artist对象的边缘）必须始终可见，这意味着我们必须注意一个圆重叠另一个圆时可能会遮挡另一个圆的轮廓。

首先，我们绘制 $A$ 和 $B$，只填充 $A$。$A$ 和 $B$ 是Circle对象，我第二个绘制 $B$，这样它就在 $A$ 的前面。这意味着 $B$ 的轮廓不会在 $A$ 下面丢失。我们希望 $B$ 的填充颜色相反——我们不希望它覆盖 $A$。为了防止这种情况，$B$ 用 `facecolor = (1, 1, 1, 0)` 填充，这是白色（RGB 1,1,1）和0%的alpha或不透明度的RGBA颜色，使其透明。我们也可以使用alpha参数，但这会同时应用于 `facecolor` 和 `edgecolor` 参数，而我们希望分别处理它们。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(1)
ax.set_xlim(-1.6,1.6)
ax.set_ylim(-1.1,1.4)
ax.axis('off')

# Add circles with color fill
left_circle = plt.Circle((-0.5, 0), 1,
                        edgecolor = 'black',
                        facecolor = 'gray',
                        linewidth = 2)
right_circle = plt.Circle((0.5, 0), 1,
                         edgecolor = 'black',
                         facecolor = (1, 1, 1, 0), # transparent
                         linewidth = 2,
                         zorder = 5)
ax.add_artist(left_circle)
ax.add_artist(right_circle)

# Labels
ax.text(0, 1.05,
        s = r"$A$",
        va = 'bottom',
        ha = 'center',
        size = 30)
ax.text(-1, 0,
        s = r'$A$',
        ha = 'right',
        va = 'center',
        size = 20)
ax.text(1, 0,
        s = r'$B$',
        ha = 'left',
        va = 'center',
        size = 20)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_174_0.png)

接下来，我们考虑 $A$ 和 $B$ 的并集。这提出了类似的挑战，即不让一个圆的填充覆盖另一个圆的轮廓。首先，我们创建两个Circle对象，用灰色填充并带有黑色轮廓。如果我们到此为止，我们将看到可见的重叠。为了恢复 $A$ 的轮廓，我们添加第三个圆，它有黑色轮廓但填充是透明的。

```python
fig, ax = plt.figure(), plt.axes()
```

## 14.1. 概率图

```python
ax.set_aspect(1)
ax.set_xlim(-1.6, 1.6)
ax.set_ylim(-1.1, 1.4)
ax.axis('off')

# Add circles with color fill
left_circle = plt.Circle((-0.5, 0), 1,
                        edgecolor='black',
                        facecolor='gray',
                        linewidth=2)
left_circle_helper = plt.Circle((-0.5, 0), 1,
                               edgecolor='black',
                               facecolor=(1, 1, 1, 0),
                               linewidth=2)
right_circle = plt.Circle((0.5, 0), 1,
                         edgecolor='black',
                         facecolor='gray',
                         linewidth=2)
ax.add_artist(left_circle)
ax.add_artist(right_circle)
ax.add_artist(left_circle_helper)

# Label
ax.text(0, 1.05,
        s=r"$A \cup B$",
        va='bottom',
        ha='center',
        size=30)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_175_0.png)

要绘制 $A$ 和 $B$ 的交集，我们放弃使用 Circle 对象，转而使用 plot() 和 fill_between() Axes 方法。填充交集区域分两部分完成。

```python
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(1)
ax.set_xlim(-1.6, 1.6)
ax.set_ylim(-1.1, 1.4)
ax.axis('off')

# Add Circles
k = 10_000
angles = np.linspace(0, 2*np.pi, k)
x = np.cos(angles)
y = np.sin(angles)
ax.plot(x - 0.5, y, color='black')
ax.plot(x + 0.5, y, color='black')

# fill circles in two pieces
x = np.cos(angles) - 0.5
t = 0
while x[t] > 0:
    t += 1
ax.fill_between(x[:t], -y[0:t], y[0:t],
                color='gray', zorder=-1)
ax.fill_between(-x[:t], -y[0:t], y[0:t],
                color='gray', zorder=-1)

# Label
ax.text(0, 1.05,
        s=r"$A \cap B$",
        va='bottom',
        ha='center',
        size=30)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_176_0.png)

最后，我们绘制 $A \cap B^C$ 或 $A \setminus B$。为此，我们再次需要第三个透明圆。我们允许一个白色填充的 $B$ 覆盖 $A \cap B$，本质上移除了该区域的填充。然后，我们使用 Circle left_circle_helper 来恢复 A 的轮廓。

```python
fig, ax = plt.figure(edgecolor='black'), plt.axes()
ax.set_aspect(1)
ax.set_xlim(-1.6, 1.6)
ax.set_ylim(-1.1, 1.4)
ax.axis('off')

# Add circles with color fill
left_circle = plt.Circle((-0.5, 0), 1,
                         edgecolor='black',
                        facecolor='gray',
                        linewidth=2)
left_circle_helper = plt.Circle((-0.5, 0), 1,
                                edgecolor='black',
                                facecolor=(1, 1, 1, 0),
                                linewidth=2)
right_circle = plt.Circle((0.5, 0), 1,
                           edgecolor='black',
                           facecolor='white',
                           linewidth=2)
ax.add_artist(left_circle)
ax.add_artist(right_circle)
ax.add_artist(left_circle_helper)

# Label
ax.text(0, 1.05,
        s=r"$A \cap B^C$",
        va='bottom',
        ha='center',
        size=30)
```

A-minus-B.py

![](img/42c9ac4ba8df2a95636e0731bc97be6f_177_0.png)

## 14.2. 分布

我们使用 `hist()` Axes 方法来创建直方图。美化图表只需修改背景元素，如坐标轴和标签，然后为直方图选择合适的箱数和颜色。直方图包含 Patch 对象，这意味着我们可以同时指定 `edgecolor` 和 `facecolor`。下面，我们使用默认设置创建一个直方图。

```python
data = np.random.normal(size=30)
fig, ax = plt.figure(), plt.axes()
ax.hist(data)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_178_0.png)

当你只对数据的形状感兴趣时，你会发现 y 轴信息并不重要。因此，我们将移除 y 轴以（跟我重复）减少杂乱。

```python
#data = np.random.normal(size=30)
fig, ax = plt.figure(), plt.axes()
ax.hist(data, edgecolor='black')
ax.set_yticks([])
for s in 'left', 'top', 'right':
    ax.spines[s].set_visible(False)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_179_0.png)

最后考虑的修改是简单地使用 `bins` 参数来调整直方图中的箱数。

```python
#data = np.random.normal(size=30)
fig, ax = plt.subplots(1, 4, figsize=(9, 3))

for key, b in enumerate([4, 8, 10, 15]):
    ax[key].hist(data, edgecolor='black', bins=b)
    ax[key].set_yticks([])
    for s in 'left', 'top', 'right':
        ax[key].spines[s].set_visible(False)
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_179_1.png)

接下来，密度图可以使用 SciPy 包及其统计模块生成，该模块已通过 `import scipy.stats as stats` 导入。下面是一个正态分布的简单绘图。

```python
x = np.linspace(-4, 4, 100_000)
y = stats.norm.pdf(x)
fig, ax = plt.figure(), plt.axes()
ax.set_aspect(5)

ax.plot(x, y, linewidth=2, color='C0')
ax.fill_between(x, y, color='C0')
ax.set_yticks([])
for s in 'left', 'top', 'right':
    ax.spines[s].set_visible(False)

ylims = ax.get_ylim()
ax.set_ylim(0, ylims[1])
ax.set_title("Normal Distribution")
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_180_0.png)

为了引入抽样分布的概念，将 $x$ 轴标记为 $\mu$ 和 $\bar{x}$（分别代表真实均值和观测样本均值）而非数值量可能很有用。这通过 set_xticklabels() Axes 方法完成，将字符串与同样通过 set_xticks() 手动设置的刻度对齐。

```python
fig, ax = plt.figure(), plt.axes()
x = np.linspace(-4, 4, 100_000)
norm_pdf = stats.norm.pdf(x)
ax.plot(x, norm_pdf)
ax.set_title("Sampling Distribution")

# Clean background elements
ax.set_yticks([])
for s in 'left', 'top', 'right':
    ax.spines[s].set_visible(False)

# Start y-axis at 0
ylims = ax.get_ylim()
ax.set_ylim(0, ylims[1])

# Set x-axis ticks and labels
ax.set_xticks([-1, 0, 1])
ax.set_xticklabels([r"$-\bar{x}$", r'$\mu$', r'$\bar{x}$'])

# Vertical dashed line
x0 = 0, 0
y0 = [0, stats.norm.pdf(0)]
ax.plot(x0, y0, linestyle='dashed', color='gray')

# Fill area for a more extreme sample mean
x_right = x[x > 1]
y_right = norm_pdf[-len(x_right):]
ax.fill_between(x_right, y_right)

x_left = x[x < -1]
y_left = norm_pdf[:len(x_left)]
ax.fill_between(x_left, y_left, color='C0')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_181_0.png)

接下来，我们进行并展示一个单侧比例 z 检验，

$$H_0 : p = \frac{1}{2}$$
$$H_a : p > \frac{1}{2}$$

我们设定 $\alpha = 0.05$，并假设在 30 次试验中观察到 18 次成功。检验统计量和 $p$ 值借助 statsmodels 库和 `proportions_ztest()` 函数计算。

```python
# One-sided test
from statsmodels.stats.proportion import proportions_ztest
z_oneside, pval_oneside = proportions_ztest(
    count=18,
    nobs=30,
    value=.5,
    prop_var=0.5,
    alternative='larger')

# one tail norm
x = np.linspace(-4, 4, 100_000)
norm_pdf = stats.norm.pdf(x)

# Make empty figure
fig, axx = plt.subplots(2, 1,
                        figsize=(10, 5),
                        sharey=True)

for ax in axx:
    # add normal curve
    ax.plot(x, norm_pdf, lw=3)

    # add z stat
    ax.axvline(z_oneside, linestyle='dashed')
    ax.text(z_oneside, 0.3, ' $z$', ha='left', size=12, color='C0')

    # Clean plot
    for s in 'left', 'right', 'top':
        ax.spines[s].set_visible(False)
    ax.yaxis.set_ticks([])
    ax.set_ylim(0, .42)
    ax.set_xlim(-3.1, 3.1)

# draw rejection region
ax = axx[0]
alpha = .05
critical_value = stats.norm.ppf(1 - alpha) # for one-sided
rejection_x = x[x > critical_value]
ax.fill_between(rejection_x, norm_pdf[-len(rejection_x):],
                color='red',
                alpha=0.2)
ax.text(3.1, .14,
        s='Rejection Region',
        fontsize=19,
        color=(.6, .2, .2),
        ha='right')

# shade p-value
ax = axx[1]
more_extreme_x = x[x > z_oneside]
```

## 14.2. 分布

```python
ax.fill_between(more_extreme_x, norm_pdf[-len(more_extreme_x):],
                color = (.2, .2, .2),
                alpha = 0.2)
ax.text(3.1, .13,
        s = 'P-Value',
        fontsize = 19,
        color = (.3, .3, .3),
        ha = 'right')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_183_0.png)

在上图中，两个图共享相同的$x$轴刻度，我更希望检验统计量的垂直线能从一个图延伸到另一个图，以强调两个分布是相同的。在使用堆叠图来说明第一类和第二类错误时，我们再次面临这个挑战，而我们正是在那个背景下解决了这个问题。这可以通过使用`Transform`对象来解决。$x$轴坐标自然地以数据坐标表示。因为我们希望垂直线从一个子图坐标轴延伸到另一个，所以我们应该在图形坐标下工作。这只需要在下面的代码中添加两行特殊代码。混合变换是通过`blended_transform_factory()`函数创建的，然后我们在坐标轴的绘图方法中使用`transform`参数。

```python
x = np.linspace(-3,5, 100_000)

fig = plt.figure(figsize = (10,5))
ax0 = fig.add_subplot(211, zorder = 99)
ax1 = fig.add_subplot(212)

for center, ax in zip([0, 2], [ax0, ax1]):
    # add normal curve
    norm_pdf = stats.norm.pdf(x, center, 1)
    ax.plot(x, norm_pdf, lw = 3)

    # Clean plot
    for s in 'left', 'right', 'top':
        ax.spines[s].set_visible(False)
    ax.yaxis.set_ticks([])
    ax.set_ylim(0, .42)

    # draw rejection region
    ax = ax0
    alpha = 0.05
    critical_value = stats.norm.ppf(1 - alpha) # for one-sided
    rejection_x = x[x > critical_value]
    ax.fill_between(rejection_x,
                    stats.norm.pdf(x, 0, 1)[-len(rejection_x):],
                    color = 'C1',
                    alpha = 0.2)
    # label
    ax.text(2.2, stats.norm.pdf(2), 'Type I Error')

    # Draw critical value line through both plots
    trans = mpl.transforms.blended_transform_factory(ax.transData, fig.transFigure)
    ax.plot([critical_value, critical_value],
            [0, 1],
            color='black',
            linestyle = 'dotted',
            lw=2,
            transform = trans,
            clip_on= False,
            zorder = 99)

    # Draw type II error region
    fail_to_reject_region = x[x <= critical_value]
    ax1.fill_between(fail_to_reject_region,
                     stats.norm.pdf(x, 2, 1)[0:len(fail_to_reject_region)],
                     color = 'C4',
                     alpha = 0.2)
    ax1.text(.1, stats.norm.pdf(.3, 2, 1), 'Type II Error', ha = 'right')
```

![](img/42c9ac4ba8df2a95636e0731bc97be6f_184_0.png)

# 第14章. 统计学导论

# 第15章

## 多维尺度分析

多维尺度分析是一种降维方法，它允许将一组项目及其预定的成对距离转换为笛卡尔空间（通常是二维）中的点排列。这并非一项简单的任务。考虑下面的梗图，它引用了冠状病毒大流行期间的社交距离指南。我们有四个人，形成六种可能的配对，任何两个人都必须保持六英尺的距离。该图显示了当所有距离都恰好是六英尺时，违反勾股定理的不可能的直角三角形。确实，没有办法在二维空间中安排四个人，使他们彼此之间都恰好相距六英尺。这突显了多维尺度分析的一个难点——我们必须接受输出中的一些误差。

# 第15章. 多维尺度分析

![](img/42c9ac4ba8df2a95636e0731bc97be6f_187_0.png)

![](img/42c9ac4ba8df2a95636e0731bc97be6f_187_1.png)

下图有助于说明为什么没有其他排列方式是完美的。每个点$a, b, c$都位于一个半径为六英尺的圆的中心。为了使$b$与$a$相距六英尺，$b$必须位于以$a$为中心的圆上。同样，为了使$b$与$c$相距六英尺，$b$也必须位于以$c$为中心的圆上。对于三个点，这种排列是可能的。但如果我们引入$d$，$d$必须同时位于以$a$、$b$和$c$为中心的三个圆上。然而，没有一个点是三个圆的交点。¹

> ¹代码是（链接待定）。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_188_0.png)

假设我们有四个点，任意两个不同点之间的成对距离为单位距离。应用多维尺度分析会创建一个大致为正方形的图形。

![](img/42c9ac4ba8df2a95636e0731bc97be6f_188_1.png)

待定

# 第15章. 多维尺度分析

# 参考文献

- Borg, I. (2018). *应用多维尺度分析与展开*. Springer.
- Harper, M. (2020). Python-ternary: Python中的三元图. *Zenodo 10.5281/zenodo.594435*. https://doi.org/10.5281/zenodo.594435
- Knafl ic, C. N. (2015). *用数据讲故事：商业专业人士的数据可视化指南*. John Wiley & Sons.
- Orwell, G. (2013). *政治与英语语言*. Penguin UK.
- Schwabish, J. (2014). 经济学家的数据可视化指南. *经济展望杂志*, 28(1), 209–34.
- Schwabish, J. (2021). *更好的数据可视化：学者、研究人员和专家的指南*. Columbia University Press.
- Scruton, R. (2015). 诗歌与真理. 载于 J. Gibson (编), *诗歌哲学*. Oxford University Press.
- Turrell, A., & 贡献者. (2021). *经济学家编程*. 在线. https://aeturrell.github.io/coding-for-economists
- VanderPlas, J. (2016). *Python数据科学手册：处理数据的基本工具*. " O'Reilly Media, Inc."

# 参考文献

# 关于作者

他的名字是亚历山大。他是LinkedIn的数据科学家，也是哥伦比亚大学的兼职助理教授。他拥有威斯康星大学麦迪逊分校的经济学博士学位，并且是Insight健康数据科学研究员项目的校友。