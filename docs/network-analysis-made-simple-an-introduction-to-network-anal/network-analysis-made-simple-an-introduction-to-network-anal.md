# 网络分析入门指南：使用 Python 和 NetworkX 进行网络分析与应用图论




# 前言

嘿，感谢你选择这本电子书。我们在制作这些材料时乐在其中，也希望你能从中学习新知识时同样乐趣无穷。

应用网络分析和图论概念在我们的世界中正变得越来越重要。图问题无处不在。一旦你掌握了如何在应用场景中使用图，你会发现你对数据问题的看法会发生巨大变化。我们希望这本书能成为你学习旅程的一部分。

购买这本书意味着你选择支持我们，作者。这对我们意义重大，因为这本书是我们在世界各地会议上教授应用网络分析5年学习和教学的结晶。我们选择通过LeanPub出版这本书的原因是：只要我们对本书进行更新，你也会收到更新的副本。而且因为这本书是数字版的，我们很容易将更新发送给你。

需要说明的是，本书的全文也可在配套网站上获取，网址是 https://ericmjl.github.io/Network-Analysis-Made-Simple。在那里，你会找到一个指向Binder的链接，这样你就可以与代码进行交互，通过自己动手操作和调试代码来学习新知识。（调试代码并修复它是一件你*应该*去做的事情——这是最好的学习方式之一！）

如果你对内容有疑问，或者发现希望指出的勘误，请前往 https://github.com/ericmjl/Network-Analysis-Made-Simple/ 并在那里提交一个issue。我们一定会妥善处理并予以确认。

我们希望这本书能成为你学习旅程中的一块垫脚石。享受阅读吧！

Eric & Mridul

# 学习目标

我们通过这本书为你设定的学习目标可以分为技术层面和思维层面。

## 技术要点

首先，我们希望让你熟悉NetworkX应用程序编程接口（API）。选择NetworkX的原因是它对初学者极其友好，并且其API与图论概念非常契合。

其次，我们希望向你展示如何以一种不仅仅展示“毛线球”的方式来可视化图数据。在整本书中，你将看到我们称之为*理性图可视化*的示例。我们的一位作者Eric Ma开发了一个配套包nxviz，它为图可视化提供了一个声明式且便捷的API（换句话说，是尝试建立一种“语法”）。

第三，在本书中，你将接触到基本的图算法，例如查找特殊的图结构或在图中查找路径。图算法将向你展示如何“在图上思考”，而掌握这一点将拓宽你与图数据结构交互的能力。

第四，你还将了解图论与其他数学和计算领域（如统计推断和线性代数）之间的联系。

## 思维目标

除了技术要点，我们希望拓宽你思考数据的方式。

我们希望赋予你的第一个思维能力是能够从“关系”的角度来思考你的数据。正如你将学到的，关系是图之所以有趣的根源。*关系洞察*正是由此产生。

我们希望赋予你的第二个思维能力是“在图上思考”。这需要通过练习来掌握。然而，一旦你掌握了它，你会发现自己越来越熟悉**算法思维**，即从解决该问题的**算法**角度来审视问题。

# 图简介

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="k4KHoLC7TFE", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/k4KHoLC7TFE" frameborder="0" allowfullscreen ></iframe>

在我们的世界中，网络是建模复杂*关系*问题的极其有用的*数据建模工具*。基于面向网络的数据模型，它们已在各种场景中得到了广泛应用。

## 网络的*形式化*定义

在探索网络示例之前，我们想先给你一个更形式化的网络定义。原因是了解*形式化*定义有助于我们完善对网络的应用。所以请稍安勿躁。

在稍微学术化的文献中，网络更正式地被称为**图**。

图由两个对象*集合*组成：

-   **节点集**：图中的“实体”。
-   **边集**：图中实体之间“关系”的记录。

例如，如果一个**节点集** $n$ 由以下元素组成：

$$n = \{a, b, c, d, ...\}$$

那么，**边集** $e$ 将表示为元素*对*的元组：

$$e = \{(a, b), (a, c), (c, d), ...\}$$

如果你从边集 $e$ 中提取每个节点，它应该构成节点集 $n$ 的*至少一个子集*。（它至少是一个子集，因为 $n$ 中的每个节点不一定都参与一条边。）

如果你画出一个网络，“节点”通常表示为形状，如圆形，而“边”则是形状之间的连线。

# 网络示例

既然我们已经有了图的正式定义，让我们继续探索图的例子。
我（Eric Ma）基于生物学家的背景，喜欢的一个例子是蛋白质-蛋白质相互作用网络。在这里，图可以如下定义：

-   节点/实体是蛋白质，
-   边/关系定义为“已知一个蛋白质与另一个蛋白质结合”。

一个更通俗的网络例子是航空运输网络。在这里，图可以如下定义：

-   节点/实体是机场
-   边/关系定义为“至少有一家航空公司在机场之间运营航班”。

另一个更贴近生活的例子是我们无处不在的社交网络！以Twitter为例，图可以如下定义：

-   节点/实体是单个用户
-   边/关系定义为“一个用户决定关注另一个用户”。

现在你已经看到了定义图的框架，我们想邀请你回答以下问题：**在你的专业领域中，*你*见过哪些网络的例子？**
请列出来。

# 图的类型

正如你可能看到的，只要节点和边被严格定义，图就是一种非常灵活的数据模型，可以用来建模世界。（如果节点和边定义得*马虎*，那么，我们以后会遇到很多可解释性问题。）

如果你同时是LinkedIn和Twitter的用户，你可能会直觉地认为这两个“社交图”的结构有*细微*差别。你在这点上绝对正确！

Twitter是我们直觉上称之为**有向**图的一个例子。为什么会这样？关键在于交互是如何建模的。一个用户可以关注另一个用户，但另一个用户不一定需要回关。因此，这种关系具有*方向性*。

LinkedIn是我们直觉上称之为**无向**图的一个例子。为什么会这样？关键在于，当两个用户是LinkedIn连接时，我们*自动*在他们之间分配一条双向边。因此，为了方便起见，我们可以将双向边折叠成一条*无向*边，从而得到一个无向图。

如果我们想把LinkedIn变成一个有向图，我们可能需要保留谁发起了邀请的信息。这样，这种关系就自动是双向的。

# 边定义了图中有趣的部分

在研究生院时，我（Eric Ma）曾参加过由我论文委员会的一位教授组织的一次研讨会。那天的演讲者是哈佛公共卫生学院的教职员工John Quackenbush。虽然那天的主题在我的记忆中已经模糊，但有一句话脱颖而出：

> 图的核心在于其边，而非其节点。（John Quackenbush，哈佛公共卫生学院）

确实，这是一个需要记住的关键点！没有边，节点仅仅是实体的集合。在数据表中，它们对应于行。这本身可能很有趣，但不会产生实体之间的*关系洞察*。

## NetworkX API

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 简介

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id='sdF0uJo2KdU', width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/sdF0uJo2KdU" frameborder="0" allowfullscreen ></iframe>

在本章中，我们将向你介绍 NetworkX API。这将使你能够在计算机内存中创建和操作图，从而为你提供一种更具体地探索图论思想的语言。

在整本书中，我们将使用不同的图数据集来帮助我们巩固概念。在本节中，我们将使用一个七年级学生的社交网络。在这里，节点代表单个学生，边代表他们之间的关系。个体之间的边显示了七年级学生将其他七年级学生选为最喜欢的同学的频率。

数据来源于 [Konect](http://konect.uni-koblenz.de/networks/moreno_seventh) 图数据仓库。

## 数据模型

在 NetworkX 中，图数据以类似字典的方式存储。它们被放置在一个 `Graph` 对象下，通常使用变量 `G` 进行实例化，如下所示：

```python
G = nx.Graph()
```

当然，你可以自由地将图命名为任何你想要的名字！

节点是属性 `G.nodes` 的一部分。在那里，节点数据被存储在一个类似字典的容器中，其中键是节点 ID，值是一个属性字典。节点数据可以使用如下语法访问：

<sup>1</sup>http://konect.uni-koblenz.de/networks/moreno_seventh

`G.nodes[node1]`

边是属性 `G.edges` 的一部分，它也存储在一个类似字典的容器中。边数据可以使用如下语法访问：

`G.edges[node1, node2]`

由于图的字典式实现，任何可哈希的对象都可以是节点。这意味着字符串和元组可以，但列表和集合不行。

## 加载数据

让我们加载一些真实的网络数据，以感受一下 NetworkX API。这个数据集来自一项对七年级学生的研究。

> 这个有向网络包含了来自维多利亚州一所学校的 29 名七年级学生之间的亲近度评分。除了其他问题外，学生们被要求为三种不同的活动提名他们喜欢的同学。节点代表一个学生。两个节点之间的边表示左边的学生选择了右边的学生作为他或她的答案。边的权重在 1 到 3 之间，显示了左边的学生选择右边的学生作为他/她最喜欢的频率。

在原始数据集中，学生来自一所男子学校。然而，我已经修改了数据集，使其成为一所男女同校的学校。

```python
import networkx as nx
from datetime import datetime
import matplotlib.pyplot as plt
import numpy as np
import warnings
from nams import load_data as cf

warnings.filterwarnings('ignore')
```

```python
G = cf.load_seventh_grader_network()
```

http://konect.uni-koblenz.de/networks/moreno_seventh

## 理解图的基本统计信息

当你获得图数据时，你想做的第一件事就是检查它的基本图统计信息：图中表示的节点数和边数。这是对数据的基本健全性检查，你不应该跳过。

## 查询图类型

你需要知道的第一件事是图的类型：

```python
type(G)
```

```
networkx.classes.digraph.DiGraph
```

因为图是一个 DiGraph，这告诉我们图是**有向**的。如果是无向的，类型会改变：

```python
H = nx.Graph()
type(H)
```

```
networkx.classes.graph.Graph
```

## 查询节点信息

现在让我们查询节点集：

```python
list(G.nodes())[0:5]
```

```
[1, 2, 3, 4, 5]
```

`G.nodes()` 返回节点的“视图”。我们实际上不能对视图进行切片并获取子集，但我们*至少*可以看到存在哪些节点。为了简洁起见，我们将 `G.nodes()` 传入 `list()` 构造函数进行切片，这样就不会污染输出。因为 NodeView 是可迭代的，所以我们可以查询它的长度：

```python
len(G.nodes())
```

```
29
```

如果我们的节点附加了元数据，我们可以通过传入 `data=True` 同时查看元数据：

```python
list(G.nodes(data=True))[0:5]
```

```
[(1, {'gender': 'male'}),
 (2, {'gender': 'male'}),
 (3, {'gender': 'male'}),
 (4, {'gender': 'male'}),
 (5, {'gender': 'male'})]
```

`G.nodes(data=True)` 返回一个 NodeDataView，你可以看到它类似于字典。此外，我们可以选择单个节点：

```python
G.nodes[1]
```

```
{'gender': 'male'}
```

现在，因为 NodeDataView 类似于字典，所以循环遍历 `G.nodes(data=True)` 非常类似于循环遍历字典的键值对。因此，我们可以这样写：

```python
for n, d in G.nodes(data=True):
    # n 是节点
    # d 是元数据字典
    ...
```

这类似于我们循环遍历字典的方式：

```python
for k, v in dictionary.items():
    # 在循环中做一些事情
```

自然地，这引出了我们的第一个练习。

## 练习：总结节点元数据

你能统计图中男性和女性的数量吗？

```python
from nams.solutions.intro import node_metadata

#### 将下一行替换为你的答案
mf_counts = node_metadata(G)
```

通过检查下面的 `test_answer` 函数来测试你的实现。

```python
from typing import Dict

def test_answer(mf_counts: Dict):
    assert mf_counts['female'] == 17
    assert mf_counts['male'] == 12

test_answer(mf_counts)
```

使用这种类似字典的语法，我们可以查询与任何节点关联的元数据。

## 查询边信息

既然你已经学会了如何查询节点信息，现在让我们看看如何查询图中的所有边：

```python
list(G.edges())[0:5]
```

```
[(1, 2), (1, 3), (1, 4), (1, 5), (1, 6)]
```

与 `NodeView` 类似，`G.edges()` 返回一个也是可迭代的 `EdgeView`。与上面一样，我们在切片列表中缩写了输出以保持可读性。因为 `G.edges()` 是可迭代的，我们可以获取它的长度来查看图中存在的边数。

```python
len(G.edges())
```

```
376
```

同样，我们也可以查询所有边的元数据：

```python
list(G.edges(data=True))[0:5]
```

```
[(1, 2, {'count': 1}),
 (1, 3, {'count': 1}),
 (1, 4, {'count': 2}),
 (1, 5, {'count': 2}),
 (1, 6, {'count': 3})]
```

此外，只要它们存在于图中，我们就可以选择单个边：

```python
G.edges[15, 10]
```

```
{'count': 2}
```

这将返回该边的元数据字典。
如果边不存在，那么我们会得到一个错误：

```python
>>> G.edges[15, 16]
```

```
---------------------------------------------------------------------------
KeyError                                Traceback (most recent call last)
<ipython-input-21-ce014cab875a> in <module>
----> 1 G.edges[15, 16]

~/anaconda/envs/nams/lib/python3.7/site-packages/networkx/classes/reportviews.py in __getitem__(self, e)
    928     def __getitem__(self, e):
    929         u, v = e
--> 930         return self._adjdict[u][v]
    931 
    932     # EdgeDataView methods

KeyError: 16
```

与 NodeDataView 类似，EdgeDataView 也类似于字典，不同之处在于键是 2 元组而不是单个可哈希对象。因此，我们可以编写如下语法来循环遍历边列表：

```python
for n1, n2, d in G.edges(data=True):
    # n1, n2 是节点
    # d 是元数据字典
    ...
```

自然地，这引出了我们的下一个练习。

## 练习：总结边元数据

你能编写代码来验证任何学生将另一个学生评为最喜欢的最高次数是 3 次吗？

```python
from nams.solutions.intro import edge_metadata

#### 将下一行替换为你的答案
maxcount = edge_metadata(G)
```

同样，你可以使用下面的测试函数来测试你的答案：

```python
def test_maxcount(maxcount):
    assert maxcount == 3

test_maxcount(maxcount)
```

## 操作图

太棒了！你现在知道如何查询图的：

- 它的节点集，可选地包括元数据
- 单个节点元数据
- 它的边集，可选地包括元数据，以及
- 单个边的元数据

现在，让我们学习如何操作图。具体来说，我们将学习如何向图中添加节点和边。

## 添加节点

NetworkX 图 API 让你可以轻松地添加节点：

## 添加边

它还允许你轻松地添加一条边：

```python
G.add_edge(node1, node2, edge_data1=some_value, edge_data2=some_value)
```

## 通过关键字参数添加元数据

在这两种情况下，传递给 `.add_node()` 的关键字参数都会被自动收集到元数据字典中。
了解这一点，你就具备了完成下一个练习所需的知识。

## 练习：向图中添加学生

我们发现有两名学生被遗漏在网络之外，分别是30号和31号学生。他们是一男（30号）一女（31号），并且是一对喜欢彼此以及与7号个体（即计数=3）待在一起的搭档，每对关系都是双向的。请将此信息添加到图中。

```python
from nams.solutions.intro import adding_students

#### REPLACE THE NEXT LINE WITH YOUR ANSWER
G = adding_students(G)
```

你可以通过执行下面的测试函数来验证图是否已正确创建。

```python
def test_graph_integrity(G):
    assert 30 in G.nodes()
    assert 31 in G.nodes()
    assert G.nodes[30]['gender'] == 'male'
    assert G.nodes[31]['gender'] == 'female'
    assert G.has_edge(30, 31)
    assert G.has_edge(30, 7)
    assert G.has_edge(31, 7)
    assert G.edges[30, 7]['count'] == 3
    assert G.edges[7, 30]['count'] == 3
    assert G.edges[31, 7]['count'] == 3
    assert G.edges[7, 31]['count'] == 3
    assert G.edges[30, 31]['count'] == 3
    assert G.edges[31, 30]['count'] == 3
    print('All tests passed.')

test_graph_integrity(G)
```

所有测试均已通过。

## 编码模式

以下是一些在使用 NetworkX 进行网络分析时推荐的编码模式，它们源于我个人使用该包的经验。

### 使用列表推导式进行迭代

为了简洁，我建议你使用以下方式：

```python
[d['attr'] for n, d in G.nodes(data=True)]
```

如果节点不重要，你可以这样做：

```python
[d['attr'] for _, d in G.nodes(data=True)]
```

### 使用列表推导式遍历边

类似的模式也可以用于边：

```python
[n2 for n1, n2, d in G.edges(data=True)]
```

或

```python
[n2 for _, n2, d in G.edges(data=True)]
```

如果你构建的图是有向图，并且有“源”和“汇”，那么我建议你使用以下变量命名方式：

```python
[(sc, sk) for sc, sk, d in G.edges(data=True)]
```

或

```python
[d['attr'] for sc, sk, d in G.edges(data=True)]
```

## 延伸阅读

要更深入地了解 NetworkX API，请务必查看 [NetworkX 文档](https://networkx.readthedocs.io)。

## 进一步练习

这里有一些你可以用来练习的进一步练习。

### 练习：单相思的友谊

尝试找出哪些学生拥有“单相思”的友谊，即他们至少将另一名学生评为自己最喜欢的人，但对方并未至少一次将他们评为自己最喜欢的人。

> 提示：这里的目标是获取一个边的列表，其中反向边不存在。
> 提示：你可能需要类方法 `G.has_edge(n1, n2)`。它返回图中节点 `n1` 和 `n2` 之间是否存在边。

```python
from nams.solutions.intro import unrequitted_friendships_v1
#### REPLACE THE NEXT LINE WITH YOUR ANSWER
unrequitted_friendships = unrequitted_friendships_v1(G)
assert len(unrequitted_friendships) == 124
```

在之前于 ODSC East 2018 举行的一次会议上，其他一些课程参与者提供了以下解决方案，你可以通过取消注释以下单元格来查看。
第一个由 [@schwanne](https://github.com/schwanne) 提供的是上述解决方案的列表推导式版本：

```python
from nams.solutions.intro import unrequitted_friendships_v2
# unrequitted_friendships_v2??
```

这个由 @end0⁵ 提供的是一个涉及集合的独特方案。

```python
from nams.solutions.intro import unrequitted_friendships_v3
# unrequitted_friendships_v3??
```

## 解答答案

以下是上述练习的答案。

```python
import nams.solutions.intro as solutions
import inspect

print(inspect.getsource(solutions))
```

```python
"""
Solutions to Intro Chapter.
"""


def node_metadata(G):
    """Counts of students of each gender."""
    from collections import Counter

    mf_counts = Counter([d["gender"] for n, d in G.nodes(data=True)])
    return mf_counts


def edge_metadata(G):
    """Maximum number of times that a student rated another student."""
    counts = [d["count"] for n1, n2, d in G.edges(data=True)]
    maxcount = max(counts)
    return maxcount


def adding_students(G):
    """How to nodes and edges to a graph."""
    G = G.copy()
    G.add_node(30, gender="male")
    G.add_node(31, gender="female")
    G.add_edge(30, 31, count=3)
    G.add_edge(31, 30, count=3)  # reverse is optional in undirected network
    G.add_edge(30, 7, count=3)  # but this network is directed
    G.add_edge(7, 30, count=3)
    G.add_edge(31, 7, count=3)
    G.add_edge(7, 31, count=3)
    return G


def unrequited_friendships_v1(G):
    """Answer to unrequited friendships problem."""
    unrequited_friendships = []
    for n1, n2 in G.edges():
        if not G.has_edge(n2, n1):
            unrequited_friendships.append((n1, n2))
    return unrequited_friendships


def unrequited_friendships_v2(G):
    """Alternative answer to unrequited friendships problem. By @schwanne."""
    return len([(n1, n2) for n1, n2 in G.edges() if not G.has_edge(n2, n1)])


def unrequited_friendships_v3(G):
    """Alternative answer to unrequited friendships problem. By @end0."""
    links = ((n1, n2) for n1, n2, d in G.edges(data=True))
    reverse_links = ((n2, n1) for n1, n2, d in G.edges(data=True))

    return len(list(set(links) - set(reverse_links)))
```

## 图可视化

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 简介

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="v9HrR_AF5Zc", width="100%")
```

在本章中，我们想向你介绍图可视化的奇妙世界。
你可能见过被可视化为“毛线球”的图。除了传达图的复杂性之外，“毛线球”并没有真正传达太多其他信息。因此，我在本章结束时的目标是向你介绍我称之为*理性图可视化*的内容。
但在我们这样做之前，让我们首先确保我们理解如何使用 NetworkX 的绘图功能将图绘制到屏幕上。在紧急情况下，对于小型图来说，这非常方便。

### 毛线球

节点-链接图是我们将在出版物中看到的规范图。节点通常绘制为圆圈，而边绘制为线条。
节点-链接图很常见，这有一个很好的理由：它绘制起来很方便！在 NetworkX 中，我们可以使用以下方式绘制节点-链接图：

```python
from nams import load_data as cf
import networkx as nx
import matplotlib.pyplot as plt

G = cf.load_seventh_grader_network()
```

```python
nx.draw(G)
```

彼此连接更紧密的节点会聚集在一起。初始节点放置通常是随机的，因此实际上很难确定性地生成相同的图形。如果网络足够小可以可视化，并且节点标签足够小可以放入圆圈内，那么你可以使用 `with_labels=True` 参数为绘图带来一定程度的信息性：

```python
G.is_directed()
```

```python
True
```

```python
nx.draw(G, with_labels=True)
```

以这种方式绘制图的缺点是，大型图最终看起来像毛线球。你能想象一个比我们拥有的28个节点更多的图吗？正如你可能想象的那样，默认的 `nx.draw(G)` 可能不适合生成视觉洞察。

### 矩阵图

我们可视化图的另一种方式是以矩阵形式可视化它。节点位于 x 轴和 y 轴上，填充的正方形表示节点之间的边。
我们可以使用 `nxviz.MatrixPlot` 方便地绘制图的矩阵形式：

import nxviz as nv
from nxviz import annotate

nv.matrix(G, group_by="gender", node_color_by="gender")
annotate.matrix_group(G, group_by="gender")

/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env\n/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(

![](img/396e4f5cfe7138e9a6c79ce26da6be09_25_0.png)

从图可视化中你能看出什么？有几点是显而易见的：

- 对角线是空的：没有学生投票给自己作为最喜爱的人。
- 矩阵关于对角线不对称：这是一个有向图！

（无向图关于对角线是对称的。）
你可能会进一步推测存在某种聚类现象，但如果不应用适当的聚类算法到邻接矩阵上，我们很难确切知道。毕竟，我们只需重新排列轴上的节点顺序，就能产生一个看似随机的矩阵。

## 弧线图

弧线图是另一种合理的图可视化方式。在这里，我们将节点沿水平轴排列，如果节点之间有边连接，就在它们之间绘制*弧线*。我们还可以选择根据某些元数据对它们进行分组和着色。在这个学生图的案例中，我们根据“性别”进行分组和着色。

```python
# a = ArcPlot(G, node_color='gender', node_grouping='gender')
nv.arc(G, node_color_by="gender", group_by="gender")
annotate.arc_group(G, group_by="gender")
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_26_0.png)

弧线图是下一个可视化——广受欢迎的 Circos 图——的基础。

## Circos 图

Circos 图由 BC 癌症研究中心的 [Martin Krzywinski](http://circos.ca/) 开发。`nxviz.CircosPlot` 从原始设计中汲取灵感，将弧线图的两端连接成一个圆。同样，我们可以根据节点元数据对节点进行着色和排序：

```python
nv.circos(G, group_by="gender", node_color_by="gender")
annotate.circos_group(G, group_by="gender")
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_27_0.png)

一般来说，你可以将 Circos 图视为弧线图更紧凑、更美观的版本。

## 蜂巢图

我们将展示的最后一个图是蜂巢图。

```python
from nxviz import plots
import matplotlib.pyplot as plt

nv.hive(G, group_by="gender", node_color_by="gender")
annotate.hive_group(G, group_by="gender")
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_28_0.png)

如你所见，使用蜂巢图时，我们首先将节点沿两条或三条径向轴分组。在这个案例中，我们将男生沿一条径向轴排列，女生沿另一条排列。我们也可以选择沿每条轴对节点进行排序。在这个案例中，没有选择特定的排序方式。

接下来，我们绘制边。我们首先绘制*组间*的边。这在图的左侧显示，连接“黄色”和“绿色”（男生/女生）组中的节点。然后我们处理*组内*的边。这是通过在绘制边之前克隆节点径向轴来完成的。

## 理性图可视化的原则

当我在 nxviz 中实现这些可视化时，我学到了关于实现图可视化的一个重要经验：

> 为了最具信息量和沟通性，图可视化应首先优先考虑以一种有意义的方式放置节点。

在某种程度上，这非常有道理。节点是图中的“实体”，对应于人、蛋白质和端口。对于“实体”，我们有自然的分组、排序和汇总（简化）方式。（“简化”的一个例子是计算事物的数量。）优先考虑节点放置使我们能够迎合受众对分组、排序和简化的自然感知。

所以，下次当你看到一个“毛线球”时，我希望你能批判它未能传达的信息，并可能运用同样的原则来设计一个更好的可视化！

# 枢纽节点

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 简介

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="-oimHbVDdDA", width=560, height=315)
```

<iframe width="560" height="315" src="https://www.youtube.com/embed/-oimHbVDdDA" frameborder="0" allowfullscreen ></iframe>

由于图中的关系结构，我们可以开始思考节点因其与图中其他节点的关系而产生的“重要性”。

在继续之前，让我们思考一个相关且当代的例子。

### 一个例子：接触者追踪

在撰写本文时（2020年4月），在图中寻找重要节点实际上具有了我们以前可能没有意识到的重要性。随着 COVID-19 病毒的传播，接触者追踪变得非常重要。在传染病接触网络中，个体是节点，个体之间的某种接触是边，这个接触网络中的一个“重要”节点将是一个被感染的个体，并且在感染期间与许多人有过接触。

### 我们的数据集：“Sociopatterns”

本章我们将使用的数据集是“sociopatterns network”数据集。顺便说一句，它也是关于传染病的。

给读者的说明：我们最初于2014年从 Konect 网站获取了该数据集。不幸的是，它现在已不可用。sociopatterns.org 网站托管了一个格式略有不同的边列表，因此它看起来会与我们这里的内容不同。

根据 Konect 上的原始描述，以下是该数据集的描述：

http://www.sociopatterns.org/datasets/infectious-sociopatterns-dynamic-contact-networks/

该网络描述了2009年在都柏林科学画廊举办的“INFECTIOUS: STAY AWAY”展览期间人们的面对面行为。节点代表展览参观者；边代表至少持续20秒的面对面接触。两个节点之间可能存在多条边，表示多次接触。该网络包含互动最多的一天的数据。

为了简化网络，我们只表示了个体之间的最后一次接触。

```python
from nams import load_data as cf
G = cf.load_sociopatterns_network()
```

它被加载为一个无向图对象：

```python
type(G)
```

```
networkx.classes.graph.Graph
```

像往常一样，在进行任何分析之前，我们应该了解基本的图统计信息。

```python
len(G.nodes()), len(G.edges())
```

```
(410, 2765)
```

## 重要性的一个度量：“邻居数量”

节点重要性的一个度量是该节点拥有的**邻居**数量。什么是**邻居**？我们将使用以下定义：

> 节点的邻居是通过一条边与该节点相连的节点。

让我们使用 NetworkX API 来探索这个概念。
每个 NetworkX 图都提供了一个 `G.neighbors(node)` 类方法，它允许我们查询图中给定节点的邻居数量：

```python
G.neighbors(7)
```

```
<dict_keyiterator at 0x7fa2457aea40>
```

它返回一个生成器，不会立即返回确切的邻居列表。这意味着我们无法知道它的确切长度，因为它是一个生成器。如果你尝试这样做：

```python
len(G.neighbors(7))
```

你会得到以下错误：

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-13-72c56971d077> in <module>
----> 1 len(G.neighbors(7))

TypeError: object of type 'dict_keyiterator' has no len()
```

因此，我们需要将其转换为列表，以便知道它的长度和成员：

```python
list(G.neighbors(7))
```

```
[5, 6, 21, 22, 37, 48, 51]
```

如果某些节点拥有大量的邻居列表，那么使用 `dict_keyiterator` 可能是一种很好的节省内存的技术，因为它惰性地生成邻居。

## 练习：对节点拥有的邻居数量进行排序

既然我们知道如何获取给定节点的邻居节点列表，请尝试以下练习：

> 你能根据每个人拥有的邻居数量，创建一个按重要性排序的列表吗？

这里有一些提示：

- 你可以考虑使用 `pandas` Series。这将是解决该问题的一种现代且惯用的方式。
- 你也可以考虑使用 Python 的 `sorted` 函数。

## 将“邻居”概念推广到任意规模的图

邻居的概念简单而引人入胜，但它留下了一丝不满足：难以比较不同大小的图。一个节点仅仅因为拥有更多邻居就更重要吗？如果它位于一个极其庞大的图中呢？难道我们不期望它拥有更多邻居吗？

因此，我们需要一个归一化因子。一个合理的因子实际上是*一个给定节点可能连接到的节点数量*。通过将节点拥有的邻居数量与其可能拥有的邻居数量之比，我们得到了**度中心性**指标。

形式化定义，一个节点（我们称之为 $d$）的度中心性是该节点拥有的邻居数量（我们称之为 $n$）除以它*可能*拥有的邻居数量（我们称之为 $N$）：

$$d = \frac{n}{N}$$

NetworkX 提供了一个方便计算度中心性的函数：

```python
import networkx as nx
import pandas as pd
dcs = pd.Series(nx.degree_centrality(G))
dcs
```

```
100    0.070905
101    0.031785
102    0.039120
103    0.063570
104    0.041565
      ...
89     0.009780
91     0.051345
96     0.036675
99     0.034230
98     0.002445
Length: 410, dtype: float64
```

`nx.degree_centrality(G)` 返回给我们一个键值对字典，其中键是节点 ID，值是度中心性分数。为了节省输出长度，我擅自将其转换为 pandas Series，以便于显示。

顺便说一下，我们也可以对 Series 进行排序，以找到度中心性最高的节点：

```python
dcs.sort_values(ascending=False)
```

```
1  51      0.122249
2  272     0.114914
3  235     0.105134
4  195     0.105134
5  265     0.083130
6          ...
7  390     0.002445
8  135     0.002445
9  398     0.002445
10 186     0.002445
11 98      0.002445
12 Length: 410, dtype: float64
```

这个列表顺序看起来熟悉吗？应该熟悉，因为度中心性指标的分子与邻居数量相同，而分母是一个常数。

## 图指标的分布

你应该了解的一个重要概念是，以节点为中心的值的分布可以表征图的类别。

我们所说的“以节点为中心的值的分布”是什么意思？一个例子是度分布，即图中节点度值的集合。

通常，你可能熟悉绘制直方图来可视化值的分布，但在本书中，我们将像躲避瘟疫一样避免使用直方图。我在 2018 年写的一篇[博客文章](https://ericmjl.github.io/blog/2018/7/14/ecdfs/)中详细说明了很多原因，但主要观点是：

1.  用直方图更容易撒谎。
2.  你更容易获得有信息量的统计信息（中位数、四分位距、极值/异常值）。

## 练习：度分布

在下一个练习中，我们将练习使用经验累积分布函数图来可视化这些值。

我已经为你编写了一个可以使用的 ECDF 函数。它的 API 如下所示：

```python
x, y = ecdf(list_of_values)
```

给你可以直接绘制的 x 和 y 值。

练习提示如下：

绘制度中心性和度分布的 ECDF。

首先为**度中心性**绘制：

```python
from nams.functions import ecdf
from nams.solutions.hubs import ecdf_degree_centrality

#### REPLACE THE FUNCTION CALL WITH YOUR ANSWER
ecdf_degree_centrality(G)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_35_0.png)

现在为**度**绘制：

```python
from nams.solutions.hubs import ecdf_degree

#### REPLACE THE FUNCTION CALL WITH YOUR ANSWER
ecdf_degree(G)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_36_0.png)

它们形状相同这一事实不应该让你感到惊讶！

## 练习：那个分母呢？

度中心性定义中的分母 $N$ 是“一个节点*可能*连接到的节点数量”。你能想到两种定义 $N$ 的方式吗？

```python
from nams.solutions.hubs import num_possible_neighbors

#### UNCOMMENT TO SEE MY ANSWER
# print(num_possible_neighbors())
```

## 练习：Circos 绘图

让我们练习一下 `nxviz` API。

可视化图 G，同时按“order”节点属性对其进行排序和着色。

```python
from nams.solutions.hubs import circos_plot

#### REPLACE THE NEXT LINE WITH YOUR ANSWER
circos_plot(G)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_37_0.png)

这是使用弧形图的另一种视图。

```python
import nxviz as nv
nv.arc(G, sort_by="order", node_color_by="order")
```

```
<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_38_0.png)

## 练习：视觉洞察

既然我们知道节点颜色和顺序是根据人员进入展览的“顺序”排列的，那么这个可视化告诉你什么？

```python
from nams.solutions.hubs import visual_insights

#### UNCOMMENT THE NEXT LINE TO SEE MY ANSWER
# print(visual_insights())
```

## 练习：研究度中心性和节点顺序

我们从可视化图中可能获得的一个见解是，具有高度中心性的节点也可能负责在 Circos 图中交叉的边。为了验证这一点，绘制以下内容：

-   x 轴：节点度中心性
-   y 轴：邻居的 order（一个节点属性）与节点的 order 之间的最大差值。

```python
from nams.solutions.hubs import dc_node_order

dc_node_order(G)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_39_0.png)

度中心性之间某种程度的正相关可能告诉我们这种趋势是成立的。一个进一步的应用问题是，这些节点的什么行为会导致这种模式。这些节点实际上是展览工作人员吗？还是有其他原因导致他们停留这么久？当然，这需要加入更多信息，我们将这些信息叠加在图上（通过将它们添加为节点或边属性），然后才能做出进一步的陈述。

## 反思

在本章中，我们定义了一个节点重要性的指标：度中心性指标。在我们研究的例子中，它可以帮助我们识别疾病接触网络中潜在的传染病超级传播者。在其他情况下，它可能帮助我们发现：

-   社交网络中的消息放大器/有影响力的人，以及
-   潜在拥挤的机场，这些机场有大量的进出连接（这仍然与传染病传播有关！）
-   以及更多！

你能想到哪些其他场景，其中节点拥有的邻居数量可以成为该节点重要性的指标？

## 解答

以下是上述练习的解答。

```python
from nams.solutions import hubs
import inspect

print(inspect.getsource(hubs))
```

```python
"""Solutions to Hubs chapter."""

import matplotlib.pyplot as plt
import networkx as nx
import pandas as pd
import nxviz as nv
from nxviz import annotate

from nams import ecdf
```

```python
def rank_ordered_neighbors(G):
    """
    Uses a pandas Series to help with sorting.
    """
    s = pd.Series({n: len(list(G.neighbors(n))) for n in G.nodes()})
    return s.sort_values(ascending=False)
```

```python
def rank_ordered_neighbors_original(G):
    """Original implementation of rank-ordered number of neighbors."""
    return sorted(G.nodes(), key=lambda x: len(list(G.neighbors(x))), reverse=True)
```

```python
def rank_ordered_neighbors_generator(G):
    """
    Rank-ordered generator of neighbors.

    Contributed by @dgerlanc.

    Ref: https://github.com/ericmjl/Network-Analysis-Made-Simple/issues/75
    """
```

## 路径

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="JjpbztqP9_0", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/JjpbztqP9_0" frameborder="0" allowfullscreen ></iframe>

图遍历类似于沿着图行走，逐个节点地移动，受连接节点的边的约束。图遍历对于理解图中某些部分的局部结构以及寻找连接网络中两个节点的路径特别有用。

在本章中，我们将学习如何在图中执行路径查找，特别是通过*广度优先搜索*算法寻找*最短路径*。

## 广度优先搜索

BFS算法是计算机科学课程的基石，这有充分的理由：它教会学习者如何“在图上思考”，将人置于“笨拙的计算机”的位置，无法利用视觉皮层“直接知道”如何从一个节点追踪到另一个节点。作为一个主题，学习如何进行BFS还能向学习者传授算法思维。

## 练习：设计算法

尝试这个练习，以实践算法思维。

1.  在一张纸上，构思一个有15-20个节点的图。以你喜欢的方式连接它们。
2.  选择两个节点。假装你站在其中一个节点上，但你看不到超过一个邻居的距离。
3.  在你只能看到一个邻居距离的节点但拥有无限好的记忆的情况下，找出如何找到从你站立的节点到另一个节点的*一条*路径。

如果你成功设计了算法，你应该得到下面的答案。

```python
from nams import load_data as cf
G = cf.load_sociopatterns_network()
```

```python
from nams.solutions.paths import bfs_algorithm

# 取消下一行的注释以获取答案。
# bfs_algorithm()
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(
```

### 练习：实现算法

既然你已经看到了算法是如何工作的，尝试实现它！

```python
# 在下面填写空白处

def path_exists(node1, node2, G):
    """
    此函数检查图G中两个节点（node1，node2）之间是否存在路径。
    """
    visited_nodes = ____
    queue = [____]

    while len(queue) > 0:
        node = __________
        neighbors = list(________________)
        if ____ in ________:
            # print('Path exists between nodes {0} and {1}'.format(node1, node2))
            return True
        else:
            visited_nodes.___(____)
            nbrs = [_ for _ in ________ if _ not in ____________]
            queue = ____ + ____

# print('Path does not exist between nodes {0} and {1}'.format(node1, node2))
return False
```

```python
# 取消下面两行的注释以查看答案
from nams.solutions.paths import path_exists
# path_exists??
```

```python
# 根据下面的测试函数检查你的答案
from random import sample
import networkx as nx

def test_path_exists(N):
    """
    N: 抽样检查的次数。
    """
    for i in range(N):
        n1, n2 = sample(G.nodes(), 2)
        assert path_exists(n1, n2, G) == bool(nx.shortest_path(G, n1, n2))
    return True
```

```python
assert test_path_exists(10)
```

## 可视化路径

之前那个练习的目标之一是帮助你“在图上思考”。既然你已经学会了如何这样做，你可能想知道，“我如何可视化穿过图的路径？”首先，如果你检查上面的test_path_exists函数，你会注意到NetworkX提供了一个shortest_path()函数供你使用。下面是使用nx.shortest_path()的样子。

```python
path = nx.shortest_path(G, 7, 400)
path
```

```
[7, 51, 188, 230, 335, 400]
```

如你所见，它返回最短路径上的节点，顺便说一下，顺序与你遍历的顺序完全一致。但要注意一点！如果从一个节点到另一个节点有多条最短路径，NetworkX只会返回其中一条。那么如何*只*绘制这些节点呢？你可以使用G.subgraph(nodes)来返回一个新图，该图仅包含nodes中的节点以及它们之间存在的边。之后，你可以使用任何你喜欢的绘图库。我们将在这里展示一个使用nxviz矩阵图的例子。让我们看看它的实际效果：

```python
import nxviz as nv
g = G.subgraph(path)
nv.matrix(g, sort_by="order")
```

```
<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_47_0.png)

png

瞧！现在我们已经（1）提取了子图，并（2）将其绘制到屏幕上！在这种情况下，矩阵图因其紧凑性而成为合适的可视化方式。非对角线也显示每个节点都是下一个节点的邻居。

你还会注意到，如果你尝试修改图g，比如添加一个节点：

```python
g.add_node(2048)
```

你会得到一个错误：

```
---------------------------------------------------------------------------
NetworkXError                           Traceback (most recent call last)
<ipython-input-10-ca6aa4c26819> in <module>
----> 1 g.add_node(2048)

~/anaconda/envs/nams/lib/python3.7/site-packages/networkx/classes/function.py in frozen(*args, **kwargs)
    156 def frozen(*args, **kwargs):
    157     """Dummy method for raising errors when trying to modify frozen graphs"""
--> 158     raise nx.NetworkXError("Frozen graph can't be modified")
    159 
    160 
NetworkXError: Frozen graph can't be modified
```

从语义角度来看，这非常合理：子图 g 是更大图 G 的完美子集，除非修改更大的容器图，否则不应允许对其进行修改。

## 练习：绘制带有一度邻居的路径

尝试下一个练习：

> 扩展图的绘制，包含每个节点的邻居。使用任何 nxviz 绘图（nv.matrix、nv.arc、nv.circos）；尝试看看哪个能帮助你更好地讲述故事。

```python
from nams.solutions.paths import plot_path_with_neighbors

### YOUR SOLUTION BELOW

plot_path_with_neighbors(G, 7, 400)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_48_0.png)

在这种情况下，我们选择了弧形图，因为我们只有一组节点，但有一个逻辑顺序来排列它们。因为路径遵循这个顺序，所以高亮显示的边看起来就像是图中的跳跃。

## 瓶颈节点

我们现在将重新审视“重要节点”的概念，这次利用我们关于路径的知识。

在“枢纽”章节中，我们看到一个节点之所以“重要”，可能是因为它连接到许多其他节点。

路径给了我们另一种定义。如果我们想象必须在图中从一个节点传递消息到另一个节点，那么可能存在“瓶颈”节点，如果移除它们，消息在图中流动会变得更加困难。

衡量这种重要性的一个指标是“中介中心性”指标。在一个通用“消息”流动的图中，具有高中介中心性的节点是那些有高比例最短路径流经它的节点。换句话说，它的行为就像一个*瓶颈*。

## NetworkX 中的中介中心性

NetworkX 提供了一个“中介中心性”函数，其行为与“度中心性”函数一致，因为它返回从节点到指标的映射：

```python
import pandas as pd

pd.Series(nx.betweenness_centrality(G))
```

```
100    0.014809
101    0.001398
102    0.000748
103    0.006735
104    0.001198
      ...
89     0.000004
91     0.006415
96     0.000323
99     0.000322
98     0.000000
Length: 410, dtype: float64
```

## 练习：比较度中心性和中介中心性

制作一个散点图，x 轴为度中心性，y 轴为中介中心性。它们之间是否相关？

```python
import matplotlib.pyplot as plt
import seaborn as sns

# YOUR ANSWER HERE:
```

```python
from nams.solutions.paths import plot_degree_betweenness
plot_degree_betweenness(G)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_50_0.png)

## 思考一下...

...度中心性和中介中心性相关性不强，这合理吗？
你能想到一个场景，其中节点具有“高”中介中心性但“低”度中心性吗？在查看下面的图表之前，请先思考一下你的答案。

```python
nx.draw(nx.barbell_graph(5, 1))
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_51_0.png)

## 回顾

在本章中，你学到了以下内容：

- 1. 你弄清楚了如何实现广度优先搜索算法来寻找最短路径。
- 2. 你学会了如何从更大的图中提取子图。
- 3. 你实现了子图的可视化，这应该有助于你与同事沟通。
- 4. 你计算了图的中介中心性指标，并可视化了它们与度中心性的相关性。

## 解决方案

以下是上述练习的解决方案。

```python
from nams.solutions import paths
import inspect

print(inspect.getsource(paths))
```

```python
"""Solutions to Paths chapter."""

import matplotlib.pyplot as plt
import networkx as nx
import pandas as pd
import seaborn as sns
from nams.functions import render_html

def bfs_algorithm():
    """
    How to design a BFS algorithm.
    """
    ans = """
How does the breadth-first search work?
It essentially is as follows:

1. Begin with a queue that has only one element in it: the starting node.
2. Add the neighbors of that node to the queue.
    1. If destination node is present in the queue, end.
    2. If destination node is not present, proceed.
3. For each node in the queue:
    1. Remove node from the queue.
    2. Add neighbors of the node to the queue. Check if destination node is present or not.
    3. If destination node is present, end. <!--Credit: @cavaunpeu for finding bug in pseudocode.-->
    4. If destination node is not present, continue.
"""
    return render_html(ans)

def path_exists(node1, node2, G):
    """
    This function checks whether a path exists between two nodes (node1,
    node2) in graph G.
    """
    visited_nodes = set()
    queue = [node1]

    while len(queue) > 0:
        node = queue.pop()
        neighbors = list(G.neighbors(node))
        if node2 in neighbors:
            return True
        else:
            visited_nodes.add(node)
            nbrs = [n for n in neighbors if n not in visited_nodes]
            queue = nbrs + queue

    return False

def path_exists_for_loop(node1, node2, G):
    """
    This function checks whether a path exists between two nodes (node1,
    node2) in graph G.

    Special thanks to @ghirlekar for suggesting that we keep track of the
    "visited nodes" to prevent infinite loops from happening. This also
    removes the need to remove nodes from queue.

    Reference: https://github.com/ericmjl/Network-Analysis-Made-Simple/issues/3

    With thanks to @joshporter1 for the second bug fix. Originally there was
    an extraneous "if" statement that guaranteed that the "False" case would
    never be returned - because queue never changes in shape. Discovered at
    PyCon 2017.

    With thanks to @chendaniely for pointing out the extraneous "break".

    If you would like to see @dgerlanc's implementation, see
    https://github.com/ericmjl/Network-Analysis-Made-Simple/issues/76
    """
    visited_nodes = set()
    queue = [node1]

    for node in queue:
        neighbors = list(G.neighbors(node))
        if node2 in neighbors:
            return True
        else:
            visited_nodes.add(node)
            queue.extend([n for n in neighbors if n not in visited_nodes])

    return False

def path_exists_deque(node1, node2, G):
    """An alternative implementation."""
    from collections import deque

    visited_nodes = set()
    queue = deque([node1])

    while len(queue) > 0:
        node = queue.popleft()
        neighbors = list(G.neighbors(node))
        if node2 in neighbors:
            return True
        else:
            visited_nodes.add(node)
            queue.extend([n for n in neighbors if n not in visited_nodes])

    return False

import nxviz as nv
from nxviz import annotate, highlights

def plot_path_with_neighbors(G, n1, n2):
    """Plot a path with the neighbors of the nodes along that path."""
    path = nx.shortest_path(G, n1, n2)
    nodes = [*path]
    for node in path:
        nodes.extend(list(G.neighbors(node)))
    nodes = list(set(nodes))

    g = G.subgraph(nodes)
    nv.arc(
        g, sort_by="order", node_color_by="order", edge_aes_kwargs={"alpha_scale": 0.5}
    )
    for n in path:
        highlights.arc_node(g, n, sort_by="order")
    for n1, n2 in zip(path[:-1], path[1:]):
        highlights.arc_edge(g, n1, n2, sort_by="order")


def plot_degree_betweenness(G):
    """Plot scatterplot between degree and betweenness centrality."""
    bc = pd.Series(nx.betweenness_centrality(G))
    dc = pd.Series(nx.degree_centrality(G))

    df = pd.DataFrame(dict(bc=bc, dc=dc))
    ax = df.plot(x="dc", y="bc", kind="scatter")
    ax.set_ylabel("Betweenness\nCentrality")
    ax.set_xlabel("Degree Centrality")
    sns.despine()
```

# 结构

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="3DWSRCbPPJs", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/3DWSRCbPPJs" frameborder="0" allowfullscreen ></iframe>

如果你还记得，在本书开头，我们看到了 John Quackenbush 的一句话，大意是图之所以有趣是因为它的边。在本章中，我们将再次看到这一点，因为我们将弄清楚如何利用边来在图中找到特殊的*结构*。

## 三角形

我们要学习的第一个结构是**三角形**。三角形非常有趣！它们可以被认为是图中“最简单的复杂结构”。根据应用的不同，三角形也可以具有语义丰富的含义。举一个不太恰当的例子，社交网络中的三角恋通常不受欢迎，而另一方面，当我们把两个我们认识的人连接在一起时，我们实际上是*完成*了一个三角形。

## 加载数据

为了了解三角形，我们将利用一个医生信任网络。以下是数据描述：

> > 这个有向网络捕捉了伊利诺伊州皮奥里亚、布卢明顿、昆西和盖尔斯堡城镇中 246 名医生之间的创新传播。数据收集于 1966 年。一个节点代表一名医生，两名医生之间的边表示左边的医生说右边的医生是他的朋友，或者如果他需要建议或对讨论感兴趣，他会向右边的医生请教。即使列出的多个条件都成立，两个节点之间也始终只存在一条边。

## 练习：在图中寻找三角形

本练习将锻炼你“在图上思考”的能力，就像你在前面章节中所做的那样。

利用你已有的知识，你能想到几种在图中寻找三角形的策略吗？

```python
from nams import load_data as cf
G = cf.load_physicians_network()
```

```python
from nams.solutions.structures import triangle_finding_strategies

# triangle_finding_strategies()
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(
```

## 练习：判断一个节点是否处于三角形关系中

现在，让我们来实现下一段代码。

编写一个函数，用于判断一个节点是否处于三角形关系中。该函数应接收一个图 `G` 和一个节点 `n`，如果节点 `n` 处于任何三角形关系中，则返回布尔值 `True`；如果节点 `n` 不处于任何三角形关系中，则返回布尔值 `False`。

一个可能对你有帮助的提示：

每个图对象 `G` 都有一个 `G.has_edge(n1, n2)` 方法，你可以用它来判断图中 `n1` 和 `n2` 之间是否存在边。

另外：

`itertools.combinations` 允许你遍历可迭代对象中所有 *K-组合* 的项。

```python
def in_triangle(G, node):
    # Your answer here
    pass

# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import in_triangle

# UNCOMMENT THE NEXT LINE TO SEE MY ANSWER
# in_triangle??
```

现在，在下面测试你的实现！如果你的答案正确，代码单元格将不会报错。

```python
from random import sample
import networkx as nx

def test_in_triangle():
    nodes = sample(G.nodes(), 10)
    for node in nodes:
        assert in_triangle(G, 3) == bool(nx.triangles(G, 3))

test_in_triangle()
```

正如你从上面的测试函数中看到的，NetworkX 提供了一个 `nx.triangles(G, node)` 函数。它返回一个节点参与的三角形数量。我们将其转换为布尔值，作为一种检查节点是否参与三角形关系的技巧，因为 0 等价于布尔值 `False`，而任何非零数字都等价于布尔值 `True`。

## 练习：提取三角形用于绘图

我们将利用你已经掌握的另一项知识：提取子图的能力。我们将绘制一个节点参与的所有三角形。

给定一个节点，编写一个函数，提取出所有与该节点处于三角形关系中的邻居节点。然后，在一个新函数中，实现代码来绘制仅包含这些节点的子图。

```python
def get_triangle_neighbors(G, n):
    # Your answer here
    pass

# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import get_triangle_neighbors

# UNCOMMENT THE NEXT LINE TO SEE MY ANSWER
# get_triangle_neighbors??
```

```python
def plot_triangle_relations(G, n):
    # Your answer here
    pass

# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import plot_triangle_relations

plot_triangle_relations(G, 3)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_59_0.png)

## 三元闭包

在专业圈子里，为两个人牵线搭桥是你在职业上能做的最有价值的事情之一。你在那一刻所做的，就是我们所说的 **三元闭包**。从算法上讲，如果我们维护一个连接图，我们也可以做同样的事情！
本质上，我们寻找的是“开放”或“未完成”的三角形。
在本节中，我们将尝试实现一个基础的三元闭包系统。

## 练习：设计算法

你会使用什么图逻辑来识别三元闭包的机会？尝试写下你的总体策略，或者与他人讨论。

```python
from nams.solutions.structures import triadic_closure_algorithm

# UNCOMMENT FOR MY ANSWER
# triadic_closure_algorithm()
```

## 练习：实现三元闭包。

现在，尝试实现三元闭包。
编写一个函数，接收一个图 `G` 和一个节点 `n`，返回所有以 `n` 为中心节点的潜在三元闭包的邻居节点。

```python
def get_open_triangles_neighbors(G, n):
    # Your answer here
    pass


# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import get_open_triangles_neighbors

# UNCOMMENT THE NEXT LINE TO SEE MY ANSWER
# get_open_triangles_neighbors??
```

## 练习：绘制开放三角形

现在，编写一个函数，接收一个图 `G` 和一个节点 `n`，绘制出该节点 `n` 以及所有它可以帮助闭合三角形的邻居节点。

```python
def plot_open_triangle_relations(G, n):
    # Your answer here
    pass

# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import plot_open_triangle_relations

plot_open_triangle_relations(G, 3)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_61_0.png)

## 团

三角形在图论环境中很有趣，因为三角形是存在的最简单的复杂团。

但是等等！“团”的定义是什么？

> “团”是图中一组节点，它们彼此之间通过边完全连接。

## 练习：最简单的团

根据这个定义，最简单的“团”可能是什么？

```python
from nams.solutions.structures import simplest_clique

# UNCOMMENT THE NEXT LINE TO SEE MY ANSWER
# simplest_clique()
```

## k-团

团通过其大小 $k$ 来标识，$k$ 是团中存在的节点数量。
三角形是我们认为的 $k = 3$ 的 $k$-团。
带有交叉对角线连接的正方形是我们认为的 $k = 4$ 的 $k$-团。
到现在，你应该已经掌握了这个概念的要点。

## 极大团

与 $k$-团这个概念相关的是另一个概念，称为“极大团”。
极大团定义如下：

> 极大团是图中的一个节点子图，
> 1. 不能再向其中添加任何其他节点，并且
> 2. 仍然是一个团。

NetworkX 提供了一种查找所有极大团的方法：

```python
# I have truncated the output to the first 5 maximal cliques.
list(nx.find_cliques(G))[0:5]
```

```
[[1, 2], [1, 3], [1, 4, 5, 6], [1, 7], [1, 72]]
```

## 练习：寻找大小为 $k$ 的极大团

编写一个生成器函数，生成所有大小为 $k$ 的极大团。

我要求使用生成器是出于良好实践的考虑；你永远不知道返回的列表何时可能因内存消耗而爆炸，因此生成器是减少内存使用的廉价且简单的方法。

```python
def size_k_maximal_cliques(G, k):
    # Your answer here
    pass

# COMMENT OUT THE IMPORT LINE TO TEST YOUR ANSWER
from nams.solutions.structures import size_k_maximal_cliques
```

现在，根据下面的测试函数测试你的实现。

```python
def test_size_k_maximal_cliques(G, k):
    clique_generator = size_k_maximal_cliques(G, k)
    for clique in clique_generator:
        assert len(clique) == k

test_size_k_maximal_cliques(G, 5)
```

## 团分解

团的一个 *超级* 漂亮的性质是，每个大小为 $k$ 的团都可以分解为大小为 $k - 1$ 的团的集合。

这对你来说有意义吗？如果没有，想想三角形（3-团）。它们可以分解为三条边（2-团）。

再想想 4-团。4-团内部包含四个 3-团。*如果你仍然不相信，就把它画出来！*

## 练习：在图中寻找所有 $k$-团

了解了 $k$-团的这个性质，编写一个生成器函数，利用 `nx.find_cliques(G)` 函数生成图中所有的 $k$-团。

一些帮助你的提示：

如果一个 $k$-团可以分解为它的 $k - 1$ 个团，那么 $k - 1$ 个团可以分解为 $k - 2$ 个团，依此类推，直到你遇到 2-团。这意味着所有大小为 $k$ 的团都包含大小为 $n < k$（其中 $n >= 2$）的团。

```python
def find_k_cliques(G, k):
    # 请在此处填写你的答案
    pass

# 注释掉导入行以测试你的答案
from nams.solutions.structures import find_k_cliques

def test_find_k_cliques(G, k):
    for clique in find_k_cliques(G, k):
        assert len(clique) == k

test_find_k_cliques(G, 3)
```

## 连通分量

既然我们已经深入探讨了团的概念，现在我们将探索“连通分量”这一思想。为此，我将让你绘制我们正在处理的图。

```python
import nxviz as nv

nv.circos(G)

<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_64_0.png)

## 练习：视觉洞察

从这个 CircosPlot 的渲染图中，你对图的结构有什么视觉上的洞察？

```python
from nams.solutions.structures import visual_insights

# 取消注释以查看我的答案
# visual_insights()
```

## 定义连通分量

来自维基百科：

> 在图论中，无向图的连通分量（或简称分量）是一个子图，其中任意两个顶点都通过路径相互连接，并且该子图与超图中的任何其他顶点都不相连。

NetworkX 提供了一个函数来让我们找到所有的连通分量：

```python
ccsubgraph_nodes = list(nx.connected_components(G))
```

让我们看看存在多少个连通分量子图：

```python
len(ccsubgraph_nodes)
```

```
4
```

## 练习：可视化连通分量子图

在这个练习中，我们将绘制图的 Circos 图，但根据节点所属的连通分量子图对其进行着色和排序。

回顾 Circos API：

```python
c = CircosPlot(G, node_order='node_attribute', node_color='node_attribute')
c.draw()
plt.show()  # 或 plt.savefig(...)
```

请按照以下步骤完成此任务。

首先，为每个节点标记一个唯一标识符，表示其所属的连通分量子图。使用 `subgraph` 来存储这个元数据。

```python
def label_connected_component_subgraphs(G):
    # 请在此处填写你的答案
    return G


# 注释掉导入行以测试你的答案
from nams.solutions.structures import label_connected_component_subgraphs
G_labelled = label_connected_component_subgraphs(G)

# 取消注释以查看答案
# label_connected_component_subgraphs??
```

现在，绘制一个 CircosPlot，其节点顺序和着色由 `subgraph` 键决定。

```python
def plot_cc_subgraph(G):
    # 请在此处填写你的答案
    pass


# 注释掉导入行以测试你的答案
from nams.solutions.structures import plot_cc_subgraph
from nxviz import annotate

plot_cc_subgraph(G_labelled)
annotate.circos_group(G_labelled, group_by="subgraph")
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_67_0.png)

使用弧形图也能清晰地向我们展示组间没有连接。

```python
nv.arc(G_labelled, group_by="subgraph", node_color_by="subgraph")
annotate.arc_group(G_labelled, group_by="subgraph", rotation=0)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_67_1.png)

*看！* 看起来非常清楚，确实存在四个互不相连的医生群体。

## 解答

```python
from nams.solutions import structures
import inspect

print(inspect.getsource(structures))
```

```python
"""结构章节的解答。"""

from itertools import combinations

import networkx as nx
from nxviz import circos
from nams.functions import render_html
```

```python
def triangle_finding_strategies():
    """
    如何寻找三角形。
    """
    ans = """
一种方法是取一个节点，查看它的邻居。
如果它的邻居之间也相互连接，
那么我们就找到了一个三角形。

另一种方法是从一个给定的节点开始，
然后向外走两步。
如果起始节点是两步之外节点的邻居，
那么我们所走的路径就勾勒出了一个三角形中的节点。
"""
    return render_html(ans)
```

```python
def in_triangle(G, node):
    """
    返回给定节点是否存在于三角形关系中。
    """
    for nbr1, nbr2 in combinations(G.neighbors(node), 2):
        if G.has_edge(nbr1, nbr2):
            return True
    return False
```

```python
def get_triangle_neighbors(G, node) -> set:
    """
    返回与节点参与三角形关系的邻居。
    """
    neighbors1 = set(G.neighbors(node))
    triangle_nodes = set()
    for nbr1, nbr2 in combinations(neighbors1, 2):
        if G.has_edge(nbr1, nbr2):
            triangle_nodes.add(nbr1)
            triangle_nodes.add(nbr2)
    return triangle_nodes
```

```python
def plot_triangle_relations(G, node):
    """
    绘制给定节点的所有三角形关系。
    """
    triangle_nbrs = get_triangle_neighbors(G, node)
    triangle_nbrs.add(node)
    nx.draw(G.subgraph(triangle_nbrs), with_labels=True)
```

```python
def triadic_closure_algorithm():
    """
    如何进行三元闭包。
    """
    ans = """
我建议采用以下策略：

1.  选择一个节点
1.  对于每一对邻居：
    1.  如果邻居之间没有连接，
        那么这是一个潜在的待闭合三角形。

这个策略在给定一个“中心”节点 `n` 的情况下，
为你提供了潜在的三元闭包。

另一种方法是向外追踪两度的路径，
并询问终点节点是否是起点的邻居。
如果不是，那么我们就有另一个三元闭包可以完成。
"""
    return render_html(ans)
```

```python
def get_open_triangles_neighbors(G, node) -> set:
    """
    返回与节点参与开放三角形关系的邻居。
    """
    open_triangle_nodes = set()
    neighbors = list(G.neighbors(node))

    for n1, n2 in combinations(neighbors, 2):
        if not G.has_edge(n1, n2):
            open_triangle_nodes.add(n1)
            open_triangle_nodes.add(n2)

    return open_triangle_nodes
```

```python
def plot_open_triangle_relations(G, node):
    """
    绘制给定节点的开放三角形关系。
    """
    open_triangle_nbrs = get_open_triangles_neighbors(G, node)
    open_triangle_nbrs.add(node)
    nx.draw(G.subgraph(open_triangle_nbrs), with_labels=True)
```

```python
def simplest_clique():
    """
    回答“最简单的团是什么”。
    """
    return render_html("最简单的团是一条边。")
```

```python
def size_k_maximal_cliques(G, k):
    """
    返回所有大小为 k 的极大团。
    """
    for clique in nx.find_cliques(G):
        if len(clique) == k:
            yield clique
```

```python
def find_k_cliques(G, k):
    """
    查找所有大小为 k 的团。
    """
    for clique in nx.find_cliques(G):
        if len(clique) >= k:
            for nodeset in combinations(clique, k):
                yield nodeset
```

```python
def visual_insights():
    """
    视觉洞察练习的答案。
    """
    ans = """
我们或许可以假设存在 3 个，
也许是 4 个不同的节点“社区”，
它们彼此完全不相连，
也就是说，它们之间没有路径。
"""
    print(ans)
```

```python
def label_connected_component_subgraphs(G):
    """标记所有连通分量子图。"""
    G = G.copy()
    for i, nodeset in enumerate(nx.connected_components(G)):
        for n in nodeset:
            G.nodes[n]["subgraph"] = i
    return G
```

```python
def plot_cc_subgraph(G):
    """绘制所有连通分量子图。"""
    c = circos(G, node_color_by="subgraph", group_by="subgraph")
```

## 图的输入/输出

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

## 介绍

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="3sJnTpeFXZ4", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/3sJnTpeFXZ4" frameborder="0" allowfullscreen ></iframe>

为了让你熟悉图的概念，我特意避开了从磁盘加载图数据的更学究气的问题。话虽如此，以下场景最终会发生：一个图数据集会落到你手中，你需要将其加载到内存中并开始分析它。

因此，我们将介绍图的输入/输出，特别是如何将你收到的图数据转换为神奇的 NetworkX 对象 `G` 的 API。

让我们开始吧！

## 图数据作为表格

让我们回顾一下在入门章节中学到的内容。图可以用两组集合来表示：

-   节点集
-   边集

## 节点集作为表格

假设我们有一个包含 3 个节点的图：A、B、C。我们可以用纯文本、计算机可读的格式来表示它：

假设节点也带有元数据。那么，我们也可以将元数据附加在节点上：

```
1 A, circle, 5
2 B, circle, 7
3 C, square, 9
```

这看起来熟悉吗？是的，节点集可以存储为 CSV 格式，其中一列是节点 ID，其余列是元数据。

## 边集作为表格

如果节点之间有 4 条边（这是一个有向图），我们也可以用纯文本、计算机可读的格式来表示这些边：

```
1 A, C
2 B, C
3 A, B
4 C, A
```

假设我们还有其他元数据，也可以用相同的 CSV 格式表示：

```
1 A, C, red
2 B, C, orange
3 A, B, yellow
4 C, A, green
```

如果你在数据领域待了一段时间，这应该不会让你感到陌生。是的，边集也可以存储为 CSV 格式！其中两列表示边所涉及的节点，其余列表示元数据。

## 组合表示

实际上，也可以选择将节点集和边集表格合并成一个合并格式：

```
1 n1, n2, colour, shape1, num1, shape2, num2
2 A, C, red, circle, 5, square, 9
3 B, C, orange, circle, 7, square, 9
4 A, B, yellow, circle, 5, circle, 7
5 C, A, green, square, 9, circle, 5
```

在本章中，我们将要查看的数据集将以这两种方式格式化。让我们开始吧。

### 数据集

我们将使用 Divvy 共享单车数据集。

> Divvy 是芝加哥的一项共享单车服务。自 2013 年以来，Divvy 已将其共享单车数据集公开发布。2013 年的数据集包含两个文件：- Divvy_- Stations_2013.csv，包含系统中的站点；- DivvyTrips_2013.csv，包含行程。

让我们深入研究数据！

```python
from pyprojroot import here
```

首先，我们需要解压数据集：

```python
import zipfile
import os
from nams.load_data import datasets

# This block of code checks to make sure that a particular directory is present.
if "divvy_2013" not in os.listdir(datasets):
    print('Unzipping the divvy_2013.zip file in the datasets folder.')
    with zipfile.ZipFile(datasets / "divvy_2013.zip","r") as zip_ref:
        zip_ref.extractall(datasets)
```

现在，让我们加载两个表格。
首先是站点表：

```python
import pandas as pd

stations = pd.read_csv(datasets / 'divvy_2013/Divvy_Stations_2013.csv', parse_dates=['online date'], encoding='utf-8')
print(stations.head().to_markdown())
```

| | id | name | latitude | longitude | dpcapacity | landmark | online date |
|---|---|---|---|---|---|---|---|
| 0 | 5 | State St & Harrison St | 41.874 | -87.6277 | 19 | 30 | 2013-06-28 00:00:00 |
| 1 | 13 | Wilton Ave & Diversey Pkwy | 41.9325 | -87.6527 | 19 | 66 | 2013-06-28 00:00:00 |
| 2 | 14 | Morgan St & 18th St | 41.8581 | -87.6511 | 15 | 163 | 2013-06-28 00:00:00 |
| 3 | 15 | Racine Ave & 18th St | 41.8582 | -87.6565 | 15 | 164 | 2013-06-28 00:00:00 |
| 4 | 16 | Wood St & North Ave | 41.9103 | -87.6725 | 15 | 223 | 2013-08-12 00:00:00 |

```python
print(stations.describe().to_markdown())
```

| | id | latitude | longitude | dpcapacity | landmark |
|---|---|---|---|---|---|
| count | 300 | 300 | 300 | 300 | 300 |
| mean | 189.063 | 41.8963 | -87.6482 | 16.8 | 192.013 |
| std | 99.4845 | 0.0409522 | 0.0230011 | 4.67399 | 120.535 |
| min | 5 | 41.7887 | -87.7079 | 11 | 1 |
| 25% | 108.75 | 41.8718 | -87.6658 | 15 | 83.75 |
| 50% | 196.5 | 41.8946 | -87.6486 | 15 | 184.5 |
| 75% | 276.25 | 41.9264 | -87.6318 | 19 | 288.25 |
| max | 351 | 41.9784 | -87.5807 | 47 | 440 |

现在，让我们加载行程表。

```python
trips = pd.read_csv(datasets / 'divvy_2013/Divvy_Trips_2013.csv',
                   parse_dates=['starttime', 'stoptime'])
print(trips.head().to_markdown())
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/IPython/core/interactiveshell.py:3165: DtypeWarning: Columns (10) have mixed types.Specify dtype option on `import` or set `low_memory=False`.
has_raised = await self.run_ast_nodes(code_ast.body, cell_name,
```

| | trip_id | starttime | stoptime | bikeid | tripduration | from_station_id | from_station_name | to_station_id | to_station_name | usertype | gender | birthyear |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 4118 | 2013-06-27 12:11:00 | 2013-06-27 12:16:00 | 480 | 316 | 85 | Michigan Ave & Oak St | 28 | Larrabee St & Menomonee St | Customer | nan | nan |
| 1 | 4275 | 2013-06-27 14:44:00 | 2013-06-27 14:45:00 | 77 | 64 | 32 | Racine Ave & Congress Pkwy | 32 | Racine Ave & Congress Pkwy | Customer | nan | nan |
| 2 | 4291 | 2013-06-27 14:58:00 | 2013-06-27 15:05:00 | 77 | 433 | 32 | Racine Ave & Congress Pkwy | 19 | Loomis St & Taylor St | Customer | nan | nan |
| 3 | 4316 | 2013-06-27 15:06:00 | 2013-06-27 15:09:00 | 77 | 123 | 19 | Loomis St & Taylor St | 19 | Loomis St & Taylor St | Customer | nan | nan |
| 4 | 4342 | 2013-06-27 15:13:00 | 2013-06-27 15:27:00 | 77 | 852 | 19 | Loomis St & Taylor St | 55 | Halsted St & James M Rochford St | Customer | nan | nan |

```python
import janitor
trips_summary = (
    trips
    .groupby(["from_station_id", "to_station_id"])
    .count()
    .reset_index()
    .select_columns(
        [
            "from_station_id",
            "to_station_id",
            "trip_id"
        ]
    )
    .rename_column("trip_id", "num_trips")
)
```

```python
print(trips_summary.head().to_markdown())
```

|    | from_station_id | to_station_id | num_trips |
|---:|----------------:|--------------:|----------:|
|  0 |               5 |             5 |       232 |
|  1 |               5 |            13 |         1 |
|  2 |               5 |            14 |        15 |
|  3 |               5 |            15 |         9 |
|  4 |               5 |            16 |         4 |

## 图模型

给定这些数据，如果我们希望使用图作为站点间行程数量的数据模型，那么自然地，节点将是站点，边将是它们之间的行程。
这个图将是有向的，因为从站点 A 到 B 的行程可能比反向的多。
有了这个定义，我们就可以开始构建图了！

## 从 pandas 边列表创建 NetworkX 图

NetworkX 提供了一种极其便捷的方式来从 pandas DataFrame 加载数据：

```python
import networkx as nx

G = nx.from_pandas_edgelist(
    df=trips_summary,
    source="from_station_id",
    target="to_station_id",
    edge_attr=["num_trips"],
    create_using=nx.DiGraph
)
```

## 检查图

一旦图加载到内存中，我们就可以检查它以获取摘要图统计信息。

```python
print(nx.info(G))
```

```
Name:
Type: DiGraph
Number of nodes: 300
Number of edges: 44422
Average in degree: 148.0733
Average out degree: 148.0733
```

你会注意到边元数据已被正确添加：我们记录了站点之间的行程数量。

```python
list(G.edges(data=True))[0:5]
```

```
[(5, 5, {'num_trips': 232}),
 (5, 13, {'num_trips': 1}),
 (5, 14, {'num_trips': 15}),
 (5, 15, {'num_trips': 9}),
 (5, 16, {'num_trips': 4})]
```

然而，节点元数据并不存在：

```python
list(G.nodes(data=True))[0:5]
```

```
[(5, {}), (13, {}), (14, {}), (15, {}), (16, {})]
```

## 添加节点元数据注释

我们手头有丰富的站点数据，例如每个站点的经度和纬度，丢弃它将非常可惜，特别是当我们可能将其用于分析或可视化目的时。让我们看看如何添加这些信息。

首先，回顾一下 stations 数据框的样子：

```python
print(stations.head().to_markdown())
```

| | id | name | latitude | longitude | dpcapacity | landmark | online date |
|---|---|---|---|---|---|---|---|
| 0 | 5 | State St & Harrison St | 41.874 | -87.6277 | 19 | 30 | 2013-06-28 00:00:00 |
| 1 | 13 | Wilton Ave & Diversey Pkwy | 41.9325 | -87.6527 | 19 | 66 | 2013-06-28 00:00:00 |
| 2 | 14 | Morgan St & 18th St | 41.8581 | -87.6511 | 15 | 163 | 2013-06-28 00:00:00 |
| 3 | 15 | Racine Ave & 18th St | 41.8582 | -87.6565 | 15 | 164 | 2013-06-28 00:00:00 |
| 4 | 16 | Wood St & North Ave | 41.9103 | -87.6725 | 15 | 223 | 2013-08-12 00:00:00 |

id 列给出了图中的节点 ID，因此如果我们设置 id 为索引，然后遍历每一行，我们就可以将其余列视为字典键和值，并将信息添加到图中。

让我们看看实际操作。

```python
for node, metadata in stations.set_index("id").iterrows():
    for key, val in metadata.items():
        G.nodes[node][key] = val
```

现在，我们的节点元数据应该已经填充好了。

```python
list(G.nodes(data=True))[0:5]
```

## 练习：过滤图的边

利用你已掌握的图操作知识，现在尝试*过滤*边。

提示：NetworkX 图对象可以使用 `G.copy()` 进行深拷贝：

```
G_copy = G.copy()
```

提示：NetworkX 图对象也允许你移除边：

```
G.remove_edge(node1, node2)  # 不返回任何内容
```

```
def filter_graph(G, minimum_num_trips):
    """
    过滤图，使得仅保留具有 minimum_num_trips 次或更多次行程的边。
    """
    G_filtered = G.____()
    for _, _, _ in G.____(data=____):
        if d[__________] < ___:
            G_________.___________(_, _)
    return G_filtered

from nams.solutions.io import filter_graph

G_filtered = filter_graph(G, 50)
```

## 使用 GeoPlot 进行可视化

nxviz 提供了一个 GeoPlot 对象，可以让你快速可视化地理空间图数据。

关于地理空间可视化的一点说明：

> 作为 nxviz 的创建者，我建议使用专业的地理空间包来构建自定义的地理空间图可视化，例如 pysal<sup>10</sup>。
话虽如此，nxviz 可能也能满足你快速查看数据的需求。

<sup>10</sup>http://pysal.org/

```
import nxviz as nv

c = nv.geo(G_filtered, node_color_by="dpcapacity")
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env\n/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_82_0.png)

这看起来熟悉吗？我觉得看起来很像芝加哥 :)

玩笑归玩笑，这个可视化确实有助于说明大部分行程发生在靠近市中心的站点之间。

## 序列化图

由于 NetworkX 图是 Python 对象，保存它们的标准方法是使用序列化。你可以这样做：

```
nx.write_gpickle(G, file_path)
```

这是一个实际操作的例子：

```
nx.write_gpickle(G, "/tmp/divvy.pkl")
```

为了展示它可以被加载回内存：

```
G_loaded = nx.read_gpickle("/tmp/divvy.pkl")
```

## 练习：检查图的完整性

如果你收到一个 pickle 格式的图数据集，你应该始终根据参考属性检查它，以确保其数据完整性。

> 编写一个函数来测试图是否具有正确的节点和边数量。

```
def test_graph_integrity(G):
    """测试原始 Divvy 图的完整性。"""
    # 你的解决方案在这里
    pass

from nams.solutions.io import test_graph_integrity

test_graph_integrity(G)
```

## 其他文本格式

CSV 文件和 pandas DataFrame 为我们提供了一种存储图数据的便捷方式，如果可能，请务必坚持要求你的数据合作者提供这种格式的图数据。如果他们没有提供，也没关系！毕竟，Python 非常通用。
在这本电子书中，我们从非 CSV 来源加载数据，有时通过直接解析文本文件，有时通过将特殊字符视为类 CSV 文件中的分隔符，有时则通过解析 JSON。
你可以通过浏览 `load_data.py` 的源文件并研究我们如何构建图对象，来查看我们加载数据的其他示例。

## 解决方案

本章练习的解决方案如下

```python
from nams.solutions import io
import inspect

print(inspect.getsource(io))
```

```python
"""I/O 章节的解决方案"""

def filter_graph(G, minimum_num_trips):
    """
    过滤图，使得仅保留具有 minimum_num_trips 次或更多次行程的边。
    """
    G_filtered = G.copy()
    for u, v, d in G.edges(data=True):
        if d["num_trips"] < minimum_num_trips:
            G_filtered.remove_edge(u, v)
    return G_filtered

def test_graph_integrity(G):
    """测试原始 Divvy 图的完整性。"""
    assert len(G.nodes()) == 300
    assert len(G.edges()) == 44422
```

# 测试

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="SdbKs-crm-g", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/SdbKs-crm-g" frameborder="0" allowfullscreen ></iframe>

到本书的这个阶段，你应该已经注意到我们为数据编写了许多*测试*。

## 为什么要测试？

### 如果你喜欢它，就给它一个承诺...

...如果你依赖它，就测试它。

我个人主张为我们的数据编写测试，因为作为数据科学家，我们数据的字段及其正确的值构成了“数据编程接口”（DPI），就像函数签名构成了“应用程序编程接口”（API）一样。既然我们测试我们所依赖的 API，我们可能也应该测试我们所依赖的 DPI。

## 测试什么

在思考要测试数据的哪个部分时，可能会感到困惑。毕竟，数据似乎是从随机过程中生成的（我的贝叶斯狐狸尾巴露出来了），而且测试随机过程似乎很困难。

话虽如此，根据我处理数据的经验，我可以建议几个原则。

### 测试不变性

首先，我们测试数据的**不变属性**。用通俗的话说，就是我们知道*应该*为真的事情。

以 Divvy 自行车数据集为例，我们知道每个节点都应该有一个站点名称。因此，我们至少可以测试每个节点上是否存在 `station_name` 属性。例如：

```python
def test_divvy_nodes(G):
    """测试 Divvy 数据集上的节点元数据。"""
    for n, d in G.nodes(data=True):
        assert "station_name" in d.keys()
```

### 测试非空性

其次，我们可以测试那些**不**应该为空的值是否确实不为空。
再次使用 Divvy 自行车数据集的例子，如果我们*还*知道站点名称不能为空或空字符串，那么我们可以将其纳入测试。

```python
def test_divvy_nodes(G):
    """测试 Divvy 数据集上的节点元数据。"""
    for n, d in G.nodes(data=True):
        assert "station_name" in d.keys()
        assert bool(d["station_name"])
```

### 测试边界值

我们还可以测试边界值。例如，在芝加哥市内，我们知道纬度和经度值应该在 41.85003, -87.65005 附近。如果我们得到的数据值，比如说，在 [41, 42]; [-88, -87] 范围之外，那么我们也知道数据存在问题。
这是一个例子：

```python
def test_divvy_nodes(G):
    """测试 Divvy 数据集上的节点元数据。"""
    for n, d in G.nodes(data=True):
        # 测试站点名称。
        assert "station_name" in d.keys()
        assert bool(d["station_name"])

        # 测试经度/纬度
        assert d["latitude"] >= 41 and d["latitude"] <= 42
        assert d["longitude"] >= -88 and d["longitude"] <= -87
```

> 向地理空间专家致歉：我真的不知道芝加哥的边界框经纬度坐标，所以如果你知道这些坐标，请联系我，以便我可以更新测试。

## 持续数据测试

测试的关键理念是让测试在后台持续运行，无需你手动干预启动。这就像有一个机器人在后台始终为你执行检查，你无需亲自启动它们。

为此，你需要配备一些工具。我不会在此深入探讨，因为我将在不久的将来撰写一篇关于“持续数据测试”的文章。不过，以下是核心要点。

首先，**使用 pytest 来设置测试**。你本质上是编写一个 `test_something.py` 文件，在其中编写你的测试套件，而你的测试函数都只是简单的函数。

```python
# test_data.py
def test_divvy_nodes(G):
    """Test node metadata on Divvy dataset."""
    for n, d in G.nodes(data=True):
        # Test for station names.
        assert "station_name" in d.keys()
        assert bool(d["station_name"])

        # Test for longitude/latitude
        assert d["latitude"] >= 41 and d["latitude"] <= 42
        assert d["longitude"] >= -88 and d["longitude"] <= -87
```

在命令行中，如果你运行 `pytest`，它会自动发现当前工作目录下所有 `.py` 文件中所有以 `test_` 为前缀的函数。

其次，**设置一个持续的流水线系统**来持续运行数据测试。例如，你可以根据你组织所采用的工具，设置 Jenkins<sup>11</sup>、Travis<sup>12</sup>、Azure Pipelines<sup>13</sup>、Prefect<sup>14</sup> 等。

有时数据测试比软件测试耗时更长，特别是如果你从数据库中拉取数据转储，因此你可能希望将这部分测试放在单独的流水线中运行。

## 延伸阅读

- 在我的文章合集中，我写过关于[测试数据](https://ericmjl.github.io/essays-on-data-science/software-skills/testing/#tests-for-data)<sup>15</sup>的内容。
- Itamar Turner-Trauring 写过关于[保持测试快速高效](https://pythonspeed.com/articles/slow-tests-fast-feedback/)<sup>16</sup>的文章，这对于保持你编写测试的动力至关重要。

<sup>11</sup> https://www.jenkins.io/
<sup>12</sup> https://travis-ci.org/
<sup>13</sup> https://azure.microsoft.com/en-us/services/devops/pipelines/
<sup>14</sup> https://www.prefect.io/
<sup>15</sup> https://ericmjl.github.io/essays-on-data-science/software-skills/testing/#tests-for-data
<sup>16</sup> https://pythonspeed.com/articles/slow-tests-fast-feedback/

## 二部图

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 简介

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="BYOK12I9vgI", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/BYOK12I9vgI" frameborder="0" allowfullscreen ></iframe>

在本章中，我们将探讨二部图及其应用。

### 什么是二部图？

顾名思义，二部图具有两个（bi）节点分区（partite）。换句话说，我们可以将节点分配到两个分区之一。（相比之下，我们之前看到的所有图都是*单部图*：它们只有一个分区。）

### 二部图的规则

对于单部图，你可能记得一些适用的规则。

首先，节点和边属于一个*集合*。这意味着节点集合只包含唯一的成员，即不能有重复的节点。边集合也是如此。

除了这两个基本规则，二部图还增加了一条额外规则：边只能出现在**不同**分区的节点之间。换句话说，同一分区内的节点不允许相互连接。

### 二部图的应用

我们在哪里看到二部图的应用？这里有一个与电子商务非常相关、触及我们日常生活的例子：

我们可以使用二部图来建模客户购买产品的行为。这里，两个节点集合是**客户**节点和**产品**节点，边表示客户 $C$ 购买了产品 $P$。

基于这个图，我们可以进行有趣的分析，例如根据共同的产品购买情况找到彼此相似的客户。
你能想到二部图模型有用的其他情况吗？

### 数据集

这里是犯罪分析中的另一个应用，与本章将使用的示例相关：

这个二部网络包含至少在一个犯罪案件中出现过的人，他们可能是嫌疑人、受害者、证人，或者同时是嫌疑人和受害者。左侧节点代表一个人，右侧节点代表一起犯罪。两个节点之间的边表示左侧节点参与了右侧节点所代表的犯罪。

这个犯罪数据集也来源于 Konect。

```python
from nams import load_data as cf
G = cf.load_crime_network()
for n, d in G.nodes(data=True):
    G.nodes[n]["degree"] = G.degree(n)
```

如果你检查节点，你会看到它们包含一个特殊的元数据关键字：`bipartite`。这是 NetworkX 可以用来识别给定分区节点的一个特殊关键字。

### 可视化犯罪网络

为了帮助我们理清思路，让我们可视化犯罪网络。

```python
import nxviz as nv
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(7, 7))
nv.circos(G, sort_by="degree", group_by="bipartite", node_color_by="bipartite", node_aes_kwargs={"size_scale": 3})
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being deprecated in favour of a new API focused on advancing a grammar of network graphics. If your plotting code depends on the old API, please consider pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(

<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_91_0.png)

png

### 练习：提取每个节点集合

一个有用的功能是提取每个分区的节点集合。这在稍后与 NetworkX 的二部图算法交互时会很方便。

编写一个函数，从指定的节点分区中提取所有节点。如果指定的分区中不存在节点，它还应该引发一个普通的异常。（作为防止用户输入无效分区名称的预防措施）。

```python
import networkx as nx

def extract_partition_nodes(G: nx.Graph, partition: str):
    nodeset = [_ for _, _ in ______ if __________]
    if ____________:
        raise Exception(f"No nodes exist in the partition {partition}!")
    return nodeset

from nams.solutions.bipartite import extract_partition_nodes
# Uncomment the next line to see the answer.
# extract_partition_nodes??
```

### 二部图投影

在二部图中，一个有用的任务是计算图到其某个节点集合的投影。

“图的投影”是什么意思？最好用这张图来可视化：

```python
from nams.solutions.bipartite import draw_bipartite_graph_example, bipartite_example_graph
from nxviz import annotate
import matplotlib.pyplot as plt

bG = bipartite_example_graph()
pG = nx.bipartite.projection.projected_graph(bG, "abcd")
ax = draw_bipartite_graph_example()
plt.sca(ax[0])
annotate.parallel_labels(bG, group_by="bipartite")
plt.sca(ax[1])
annotate.arc_labels(pG)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_93_0.png)

如上图所示，我们首先从一个具有两个节点集合的二部图开始，即“字母”集合和“数字”集合。这个二部图到“字母”节点集合的投影是一个构建的图，它只包含“字母”节点，并且边连接“字母”节点是因为它们共享与某个“数字”节点的连接。右边的红色边基本上就是左边描绘的红色路径。

### 计算图投影

如何使用 NetworkX 计算图投影？事实证明，NetworkX 有一个二部图子模块，它为我们提供了与二部图算法交互所需的所有设施。
首先，我们需要检查该图是否确实是二部图。NetworkX 为我们提供了一个函数来完成此操作：

```python
from networkx.algorithms import bipartite

bipartite.is_bipartite(G)
```

```
output
True
```

现在我们已经确认该图确实是二部图，我们可以使用 NetworkX 二部图子模块函数来生成到某个节点分区的二部图投影。
首先，我们需要从特定分区中提取节点。

person_nodes = extract_partition_nodes(G, "person")
crime_nodes = extract_partition_nodes(G, "crime")

接下来，我们可以计算投影：

person_graph = bipartite.projected_graph(G, person_nodes)
crime_graph = bipartite.projected_graph(G, crime_nodes)

这样，我们就得到了投影图！
现在来检查一下它们：

list(person_graph.edges(data=True))[0:5]

[('p1', 'p336', {}),
 ('p1', 'p756', {}),
 ('p1', 'p694', {}),
 ('p1', 'p93', {}),
 ('p2', 'p39', {})]

list(crime_graph.edges(data=True))[0:5]

[('c1', 'c4', {}),
 ('c1', 'c3', {}),
 ('c1', 'c2', {}),
 ('c2', 'c4', {}),
 ('c2', 'c3', {})]

那么，这些投影图的*含义*是什么？

- 对于`person_graph`，我们找到了*因共同参与（无论是作为证人还是嫌疑人）某起犯罪而相互关联的个体*。
- 对于`crime_graph`，我们找到了*因有共同涉案人员而相互关联的犯罪*。

仅凭这张图，我们就能发现相当有用的信息。让我们利用一个练习，运用你已有的知识从投影图中提取有用信息。

## 练习：找出与其他犯罪有最多共同连接的犯罪

根据与个体的共同连接数量，找出彼此最相似的犯罪。

*提示：这是一个度中心性问题！*

```python
import pandas as pd

def find_most_similar_crimes(cG: nx.Graph):
    """
    找出与其他犯罪最相似的犯罪。
    """
    dcs = _______________
    return _______________

from nams.solutions.bipartite import find_most_similar_crimes
find_most_similar_crimes(crime_graph)
```

```
c110    0.136364
c47     0.070909
c23     0.070909
c95     0.063636
c14     0.061818
c352    0.060000
c432    0.060000
c160    0.058182
c417    0.058182
c525    0.058182
dtype: float64
```

## 练习：找出与其他个体有最多共同连接的个体

现在为个体做类似的事情！

```python
def find_most_similar_people(pG: nx.Graph):
    """
    找出与其他个体最相似的个体。
    """
    dcs = _______________
    return _______________

from nams.solutions.bipartite import find_most_similar_people
find_most_similar_people(person_graph)
```

```
p425 0.061594
p2 0.057971
p356 0.053140
p56 0.039855
p695 0.039855
p497 0.036232
p715 0.035024
p10 0.033816
p815 0.032609
p74 0.030193
dtype: float64
```

## 加权投影

虽然我们能够找出哪些图相互连接，但在生成的投影图中，我们没有记录两个节点之间连接的**强度**。为了保留这些信息，我们需要另一个函数：

weighted_person_graph = bipartite.weighted_projected_graph(G, person_nodes)
list(weighted_person_graph.edges(data=True))[0:5]

[('p1', 'p336', {'weight': 1}),
 ('p1', 'p756', {'weight': 1}),
 ('p1', 'p694', {'weight': 1}),
 ('p1', 'p93', {'weight': 1}),
 ('p2', 'p39', {'weight': 1})]

## 练习：找出能帮助调查某起犯罪相关人员的个体

假设我们是一名试图侦破案件的侦探，现在需要找到其他个体，他们虽然没有卷入与某个体*完全相同*的犯罪，但可能因为与该个体共同卷入其他犯罪而能为我们提供关于该个体的信息。

实现一个函数，输入一个二部图`G`、一个字符串`person`和一个字符串`crime`，返回一个其他`persons`的列表，这些个体**没有**卷入该`crime`，但通过其他犯罪与该`person`相连。它应该返回一个*排序列表*，基于**共同犯罪的数量**（从高到低），因为排序有助于分诊。

list(G.neighbors('p1'))

['c1', 'c2', 'c3', 'c4']

def find_connected_persons(G, person, crime):
    # 步骤 0：检查给定的 "person" 和 "crime" 是否相连。
    if ________________________:
        raise ValueError(f"Graph does not have a connection between {person} and {crime}!")

    # 步骤 1：计算人员节点的加权投影。
    person_nodes = ________________________
    person_graph = bipartite.________________________(-, ________________________)

    # 步骤 2：在投影图中找到给定 `person` 节点的邻居。
    candidate_neighbors = ________________________

    # 步骤 3：如果候选邻居卷入了给定的犯罪，则将其从集合中移除。
    for p in G.neighbors(crime):
        if ________________________:
            ________________________

    # 步骤 4：按共同连接数量对候选邻居进行排序。
    __________ = []
    ## 你可能需要在这里使用一个 for 循环
    return pd.DataFrame(__________).sort_values("__________", ascending=False)

from nams.solutions.bipartite import find_connected_persons
print(find_connected_persons(G, 'p2', 'c10').to_markdown())

| | node | weight |
|---|---|---|
| 27 | p67 | 4 |
| 1 | p361 | 2 |
| 29 | p338 | 2 |
| 14 | p356 | 2 |
| 25 | p223 | 1 |
| 26 | p608 | 1 |
| 28 | p578 | 1 |
| 30 | p304 | 1 |
| 31 | p186 | 1 |
| 32 | p661 | 1 |
| 33 | p781 | 1 |
| 34 | p820 | 1 |
| 0 | p39 | 1 |
| 36 | p401 | 1 |
| 37 | p710 | 1 |
| 38 | p300 | 1 |
| 39 | p287 | 1 |
| 40 | p309 | 1 |
| 41 | p5 | 1 |
| 42 | p587 | 1 |
| 43 | p563 | 1 |
| 44 | p806 | 1 |
| 45 | p286 | 1 |
| 35 | p320 | 1 |
| 23 | p528 | 1 |
| 24 | p360 | 1 |
| 22 | p439 | 1 |
| 2 | p499 | 1 |
| 3 | p449 | 1 |
| 4 | p4 | 1 |
| 5 | p471 | 1 |
| 6 | p48 | 1 |
| 7 | p90 | 1 |
| 8 | p475 | 1 |
| 9 | p498 | 1 |
| 10 | p690 | 1 |
| 11 | p620 | 1 |
| 12 | p603 | 1 |
| 13 | p660 | 1 |
| 15 | p768 | 1 |
| 16 | p782 | 1 |
| 17 | p495 | 1 |
| 18 | p305 | 1 |
| 19 | p665 | 1 |
| 20 | p773 | 1 |
| 21 | p211 | 1 |
| 46 | p716 | 1 |

## 度中心性

度中心性指标是我们可以为二部图计算的。回想一下，度中心性指标是一个节点的邻居数量除以*可能的*邻居总数。

在单部图中，分母可以是节点总数减一（如果不允许自环）或者就是节点总数（如果允许自环）。

## 练习：二部图的分母是什么？

思考片刻，然后写下你的答案。

from nams.solutions.bipartite import bipartite_degree_centrality_denominator
from nams.functions import render_html
bipartite_degree_centrality_denominator()

'\n一个节点_可能_拥有的邻居总数\n是另一个分区中的节点数量。\n这自然地源于二部图的定义，\n其中节点_只能_连接到另一个分区中的节点。\n'

## 练习：哪些个体卷入了最多的犯罪？

找出与最多犯罪相连的个体（单数或复数）。

为此，你需要使用`nx.bipartite.degree_centrality`，而不是常规的`nx.degree_centrality`函数。

`nx.bipartite.degree_centrality`要求你传入一个分区中的节点集，以便它能正确地对另一个集合中的节点进行分区。不过，返回的是两个集合中节点的度中心性。这里有一个例子向你展示如何使用该函数：

dcs = nx.bipartite.degree_centrality(my_graph, nodes_from_one_partition)

def find_most_crime_person(G, person_nodes):
    dcs = _________________________
    return _________________________

from nams.solutions.bipartite import find_most_crime_person
find_most_crime_person(G, person_nodes)

'p815'

## 解答

以下是上述练习的解答。

from nams.solutions import bipartite
import inspect

print(inspect.getsource(bipartite))

import networkx as nx
import pandas as pd
from nams.functions import render_html

def extract_partition_nodes(G: nx.Graph, partition: str):
    nodeset = [n for n, d in G.nodes(data=True) if d["bipartite"] == partition]
    if len(nodeset) == 0:
        raise Exception(f"No nodes exist in the partition {partition}!")
    return nodeset

def bipartite_example_graph():
    bG = nx.Graph()
    bG.add_nodes_from("abcd", bipartite="letters")
    bG.add_nodes_from(range(1, 4), bipartite="numbers")
    bG.add_edges_from([("a", 1), ("b", 1), ("b", 3), ("c", 2), ("c", 3), ("d", 1)])
    return bG

## 线性代数

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="uTHihJiRELc", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/uTHihJiRELc" frameborder="0" allowfullscreen ></iframe>

在本章中，我们将探讨图与线性代数之间的关系。这两个主题之间的深刻联系非常有趣，我将通过探索三个主题来向你展示：

1.  路径查找
2.  消息传递
3.  二部图投影

## 预备知识

不过，在深入探讨线性代数部分之前，我们必须先确保一些概念清晰明了。以线性代数形式处理图时，我们需要的最重要的东西是**邻接矩阵**。例如，对于四个连接成链的节点：

```python
import networkx as nx
nodes = list(range(4))
G1 = nx.Graph()
G1.add_nodes_from(nodes)
G1.add_edges_from(zip(nodes, nodes[1:]))
```

我们可以可视化这个图：

```python
nx.draw(G1, with_labels=True)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_105_0.png)

我们也可以可视化它的邻接矩阵：

```python
import nxviz as nv

m = nv.matrix(G1)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_106_0.png)

我们还可以将邻接矩阵作为NumPy数组获取：

```python
A1 = nx.to_numpy_array(G1, nodelist=sorted(G1.nodes()))
A1
```

```
array([[0., 1., 0., 0.],
       [1., 0., 1., 0.],
       [0., 1., 0., 1.],
       [0., 0., 1., 0.]])
```

## 对称性

请记住，对于无向图，邻接矩阵将关于对角线对称，而对于有向图，邻接矩阵将是*不对称*的。

## 路径查找

在路径章节中，我们可以使用广度优先搜索算法*查找任意两个节点之间的最短路径*。

事实证明，使用邻接矩阵，我们可以回答一个相关的问题，即*两个节点之间存在多少条长度为K的路径*。

要了解如何做到这一点，我们需要了解矩阵幂与图路径长度之间的关系。

让我们取上面的邻接矩阵，将其提升到二次幂，看看它告诉我们什么。

```python
import numpy as np
np.linalg.matrix_power(A1, 2)
```

```
array([[1., 0., 1., 0.],
       [0., 2., 0., 1.],
       [1., 0., 2., 0.],
       [0., 1., 0., 1.]])
```

## 练习：邻接矩阵幂？

你认为邻接矩阵中的值与什么相关？如果在小组学习，请与你的邻居讨论；如果独自完成，请写下你的想法。

```python
from nams.solutions.linalg import adjacency_matrix_power
from nams.functions import render_html

adjacency_matrix_power()
```

```
'\n1. 对角线等于每个节点的度。\n1. 非对角线也包含值，\n这些值对应于行轴上的节点和列轴上的节点之间\n存在的长度为2的路径数量。\n\n事实上，对角线也具有相同的含义！\n\n对于终端节点，只有1条路径\n从自身回到自身，\n而对于中间节点，有2条路径\n从自身回到自身！\n'
```

## 更高次矩阵幂

即使我们使用更高次幂，邻接矩阵幂的语义含义也得以保留。例如，如果我们使用三次矩阵幂：

```python
np.linalg.matrix_power(A1, 3)
```

```
array([[0., 2., 0., 1.],
       [2., 0., 3., 0.],
       [0., 3., 0., 2.],
       [1., 0., 2., 0.]])
```

你应该能够说服自己：

1.  无法在3步内从一个节点回到自身，这解释了对角线的值，以及
2.  当你从“从一个节点到另一个节点的方式”的角度思考时，非对角线具有正确的值。

## 对于有向图呢？

“步数”的解释对有向图也成立吗？是的！让我们看看实际效果。

```python
G2 = nx.DiGraph()
G2.add_nodes_from(nodes)
G2.add_edges_from(zip(nodes, nodes[1:]))
nx.draw(G2, with_labels=True)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_109_0.png)

## 练习：有向图矩阵幂

说服自己，得到的邻接矩阵幂与无向图具有相同的语义含义，即*在K步内从“行”节点到“列”节点的方式数量*。（我为你提供了三个不同的矩阵幂。）

```python
A2 = nx.to_numpy_array(G2)
np.linalg.matrix_power(A2, 2)
```

```python
def draw_bipartite_graph_example():
    """绘制一个二部图示例及其对应的投影。"""
    import matplotlib.pyplot as plt
    import nxviz as nv
    from nxviz import annotate, plots, highlights

    fig, ax = plt.subplots(nrows=1, ncols=2, figsize=(8, 4))
    plt.sca(ax[0])
    bG = bipartite_example_graph()
    nv.parallel(bG, group_by="bipartite", node_color_by="bipartite")
    annotate.parallel_group(bG, group_by="bipartite", y_offset=-0.5)
    highlights.parallel_edge(bG, "a", 1, group_by="bipartite")
    highlights.parallel_edge(bG, "b", 1, group_by="bipartite")

    pG = nx.bipartite.projected_graph(bG, nodes=list("abcd"))
    plt.sca(ax[1])
    nv.arc(pG)
    highlights.arc_edge(pG, "a", "b")
    return ax
```

```python
def find_most_similar_crimes(cG: nx.Graph):
    """
    查找与其他犯罪最相似的犯罪。
    """
    dcs = pd.Series(nx.degree_centrality(cG))
    return dcs.sort_values(ascending=False).head(10)
```

```python
def find_most_similar_people(pG: nx.Graph):
    """
    查找与其他人员最相似的人员。
    """
    dcs = pd.Series(nx.degree_centrality(pG))
    return dcs.sort_values(ascending=False).head(10)
```

```python
def find_connected_persons(G, person, crime):
    """关于涉案人员的练习答案"""
    # 步骤0：检查给定的“person”和“crime”是否相连。
    if not G.has_edge(person, crime):
        raise ValueError(
            f"图中没有{person}和{crime}之间的连接！"
        )

    # 步骤1：计算人员节点的加权投影。
    person_nodes = extract_partition_nodes(G, "person")
    person_graph = nx.bipartite.weighted_projected_graph(G, person_nodes)

    # 步骤2：在投影图中查找给定`person`节点的邻居。
    candidate_neighbors = set(person_graph.neighbors(person))

    # 步骤3：如果候选邻居涉及给定犯罪，则将其从集合中移除。
    for p in G.neighbors(crime):
        if p in candidate_neighbors:
            candidate_neighbors.remove(p)

    # 步骤4：根据共享连接数对候选邻居进行排序。
    data = []
    for nbr in candidate_neighbors:
        data.append(dict(node=nbr, weight=person_graph.edges[person, nbr]["weight"]))
    return pd.DataFrame(data).sort_values("weight", ascending=False)
```

```python
def bipartite_degree_centrality_denominator():
    """二部图度中心性分母的答案。"""

    ans = """
一个节点_可能_拥有的邻居总数
是另一个分区中的节点数。
这自然地来自二部图的定义，
其中节点_只能_连接到另一个分区中的节点。
"""
    return ans
```

```python
def find_most_crime_person(G, person_nodes):
    dcs = (
        pd.Series(nx.bipartite.degree_centrality(G, person_nodes))
        .sort_values(ascending=False)
        .to_frame()
    )
    return dcs.reset_index().query("index.str.contains('p')").iloc[0]["index"]
```

## 消息传递

现在让我们深入探讨这里的第二个主题：消息传递。
为了展示消息传递在图上是如何工作的，我们从有向线性链开始，因为这将使事情更容易理解。

## “消息”的矩阵表示形式

我们的图邻接矩阵包含按特定顺序排列在行和列上的节点。我们还可以创建一个“消息”矩阵 $M$，使用相同的节点顺序作为行，而列则代表一个旨在从一个节点“传递”到另一个节点的“消息”：

```python
M = np.array([1, 0, 0, 0])
M
```

```
array([1, 0, 0, 0])
```

注意值 1 的位置——在第一个节点上。
如果我们取 M 并将其与 A2 进行矩阵乘法，看看我们得到什么：

```python
M @ A2
```

```
array([0., 1., 0., 0.])
```

消息已经被传递到了下一个节点！如果我们再传递一次消息：

```python
M @ A2 @ A2
```

```
array([0., 0., 1., 0.])
```

现在，消息位于第 3 个节点上！
我们可以制作一个动画来更清晰地可视化这一点。*代码中有注释解释正在发生的事情！*

```python
def propagate(G, msg, n_frames):
    """
    根据传播计算节点值。

    旨在在传递给 anim() 函数（下面定义）之前或传递时使用。

    :param G: 一个 NetworkX 图。
    :param msg: 消息的初始状态。
    :returns: 一个列表，表示每个节点上消息状态的 1/0。
    """
    # 初始化一个列表来存储每个时间步的消息状态。
    msg_states = []

    # 设置变量 `new_msg` 为初始消息状态。
    new_msg = msg

    # 获取图 G 的邻接矩阵。
    A = nx.to_numpy_array(G)

    # 在每个时间步执行消息传递
    for i in range(n_frames):
        msg_states.append(new_msg)
        new_msg = new_msg @ A

    # 返回消息状态。
    return msg_states
```

```python
from IPython.display import HTML
import matplotlib.pyplot as plt
from matplotlib import animation

def update_func(step, nodes, colors):
    """
    每个动画时间步的更新函数。

    :param step: 由 matplotlib 的 FuncAnimation 传入。必须存在于函数签名中。
    :param nodes: 由 nx.draw_networkx_edges() 返回。是一个颜色数组。
    :param colors: 预计算颜色的列表。
    """
    nodes.set_array(colors[step].ravel())
    return nodes

def anim(G, initial_state, n_frames=4):
    """
    动画函数！
    """
    # 首先，预计算所有帧上的消息传递状态。
    colors = propagate(G, initial_state, n_frames)
    # 实例化一个图形
    fig = plt.figure()
    # 预计算节点位置，以便它们在整个动画中保持固定
    pos = nx.kamada_kawai_layout(G)
    # 将节点绘制到屏幕上
    nodes = nx.draw_networkx_nodes(G, pos=pos, node_color=colors[0].ravel(), node_size=20)
    # 将边绘制到屏幕上
    ax = nx.draw_networkx_edges(G, pos)
    # 最后，通过 matplotlib 返回动画。
    return animation.FuncAnimation(fig, update_func, frames=range(n_frames), fargs=(nodes, colors))
```

```python
# 初始化消息
msg = np.zeros(len(G2))
msg[0] = 1

# 使用消息传播为图制作动画。
# HTML(anim(G2, msg, n_frames=4).to_html5_video())
```

## 二部图与矩阵

上面关于消息传递的部分假设的是单部图，或者至少是消息可以在节点之间有意义地传递的图。

在本节中，我们将探讨二部图。

回顾之前二部图的定义：

- 节点被分成两个分区（因此是“二”-“部”）。
- 边只能出现在不同分区的节点之间。

二部图有一个自然的矩阵表示，称为**双邻接矩阵**。一个分区的节点是行，另一个分区的节点是列。

NetworkX 的 `bipartite` 模块提供了一个计算二部图双邻接矩阵的函数。

让我们从一个玩具二部图开始，一个“客户-产品”购买记录图，包含 4 个产品和 3 个客户。矩阵表示可能如下：

```python
# 行 = 客户，列 = 产品，1 = 客户购买了产品，0 = 客户未购买产品。
cp_mat = np.array([[0, 1, 0, 0],
                   [1, 0, 1, 0],
                   [1, 1, 1, 1]])
```

从这个“双邻接”矩阵，可以通过将矩阵与其转置相乘来计算到客户的投影。

```python
c_mat = cp_mat @ cp_mat.T  # c_mat 表示“客户矩阵”
c_mat
```

```
array([[1, 0, 1],
       [0, 2, 2],
       [1, 2, 4]])
```

我们得到的是基于共同购买的客户连通性矩阵。对角线是原始图中客户的度，即他们最初进行的购买次数，非对角线是基于共同产品的连通性矩阵。

要获得产品矩阵，我们将转置矩阵放在矩阵乘法的左侧。

```python
p_mat = cp_mat.T @ cp_mat  # p_mat 表示“产品矩阵”
p_mat
```

```
array([[2, 1, 2, 1],
       [1, 2, 1, 1],
       [2, 1, 2, 1],
       [1, 1, 1, 1]])
```

你现在可以试着说服自己，对角线是客户购买该产品的次数，非对角线是产品的连通性矩阵，其权重基于两个客户的相似程度。

## 练习

在以下练习中，你将使用来自亚马逊的客户-产品图。此数据集下载自 [UCSD 的 Julian McAuley 网站](http://jmcauley.ucsd.edu/data/amazon/)，对应于数字音乐数据集。

这是一个二部图。两个分区是：

- 客户：进行评论的客户。
- 产品：被评论的音乐。

在原始数据集中（参见 `datasets/` 目录中的原始 JSON），它们被称为：

- 客户：`reviewerID`
- 产品：`asin`

```python
from nams import load_data as cf

G_amzn = cf.load_amazon_reviews()
```

## 获取对角线。

```python
degrees = customer_mat.diagonal()
```

最后，找出拥有最高度数的客户的索引。

```python
cust_idx = np.argmax(degrees)
cust_idx
```

```
294
```

我们可以通过按度数对客户节点进行排序来独立验证这一点。

```python
import pandas as pd
import janitor

# 我们需要使用一些 pandas 技巧来正确获取结果。
deg = (
    pd.Series(dict(nx.degree(G_amzn, customer_nodes)))
    .to_frame()
    .reset_index()
    .rename_column("index", "customer")
    .rename_column(0, "num_reviews")
    .sort_values('num_reviews', ascending=False)
)
print(deg.head().to_markdown())
```

| | customer | num_reviews |
|---|---|---|
| 294 | A9Q28YTL YREO7 | 578 |
| 86 | A3HU0B9XUEVHIM | 375 |
| 77 | A3KJ6JAZPH382D | 301 |
| 307 | A3C6ZCBUNXUT7V | 261 |
| 218 | A8IFUOL8S9BZC | 256 |

确实，客户 294 是拥有最多评论数的那位！

## 示例：寻找相似客户

现在，我们来计算基于共享评论的两个相似客户。这涉及以下步骤：

1.  我们构建一个仅由对角线组成的稀疏矩阵。`scipy.sparse.diags(elements)` 将根据 `elements` 内的元素构建一个稀疏对角矩阵。
2.  从客户矩阵投影中减去对角线。这将得到客户-客户相似度矩阵，该矩阵应仅包含客户矩阵投影的非对角线元素。
3.  最后，获取客户之间权重（共享评论数）最高的索引。（此代码已为你提供。）

```python
import scipy.sparse as sp

# 构建对角线元素。
customer_diags = sp.diags(degrees)
# 减去非对角线部分。
off_diagonals = customer_mat - customer_diags
# 计算最相似个体的索引。
np.unravel_index(np.argmax(off_diagonals), customer_mat.shape)
```

```
(294, 86)
```

## 性能：对象 vs. 矩阵

最后，为了说明为什么你可能希望使用矩阵而不是图对象来计算其中一些统计信息，让我们对两种得到相同答案的方法进行计时。

### 对象

让我们首先使用 NetworkX 的内置机制来寻找最相似的客户。

```python
from time import time

start = time()

# 计算投影
G_cust = nx.bipartite.weighted_projected_graph(G_amzn, customer_nodes)

# 识别最相似的客户
most_similar_customers = sorted(G_cust.edges(data=True), key=lambda x: x[2]['weight'], reverse=True)[0]

end = time()
print(f'{end - start:.3f} seconds')
print(f'Most similar customers: {most_similar_customers}')
```

```
15.934 seconds
Most similar customers: ('A3HU0B9XUEVHIM', 'A9Q28YTLYREO7', {'weight': 154})
```

### 矩阵

现在，让我们用矩阵形式实现相同的功能。

```python
start = time()

# 使用矩阵计算投影
mat = nx.bipartite.matrix.biadjacency_matrix(G_amzn, customer_nodes)
cust_mat = mat @ mat.T

# 识别最相似的客户
degrees = customer_mat.diagonal()
customer_diags = sp.diags(degrees)
off_diagonals = customer_mat - customer_diags
c1, c2 = np.unravel_index(np.argmax(off_diagonals), customer_mat.shape)

end = time()
print(f'{end - start:.3f} seconds')
print(f'Most similar customers: {customer_nodes[c1]}, {customer_nodes[c2]}, {cust_mat[c1, c2]}')
```

```
0.471 seconds
Most similar customers: A9Q28YTLYREO7, A3HU0B9XUEVHIM, 154
```

在现代 PC 上，使用矩阵形式进行矩阵计算应该比面向对象的形式快大约 10-50 倍。（用于构建本书的 Web 服务器可能不一定具备执行此操作的软件堆栈，因此你看到的报告时间可能无法反映预期的加速效果。）我建议你启动一个 Binder 会话或克隆本书到本地，亲自测试代码。

你可能会注意到，“对象”代码更容易阅读，但矩阵代码的性能远超对象代码。这种权衡在计算中很常见，不应让你感到惊讶。话虽如此，仅速度提升就是使用矩阵的一个绝佳理由！

### 在 GPU 上加速

如果你对更多加速垂涎欲滴，并且你的日常计算设备上有 GPU，那么你非常幸运！

RAPIDS.AI<sup>18</sup> 项目有一个名为 cuGraph<sup>19</sup> 的包，它提供 GPU 加速的图算法。从 0.16.0 版本开始，所有 cuGraph 算法都将能够接受 NetworkX 图对象！这源于 GitHub 和 Twitter 上的在线对话，对我们个人而言，这充分说明了开源项目的力量！

因为 cuGraph 确实假设你可以访问 GPU，并且因为我们假设本书的大多数读者可能无法轻松获得 GPU，我们将把如何安装和使用 cuGraph 的教学委托给 cuGraph 开发者及其[文档](https://docs.rapids.ai/api/cugraph/stable/api.html)<sup>20</sup>。尽管如此，如果你确实有能力安装和使用 RAPIDS 堆栈，一定要去看看！

<sup>18</sup>https://rapids.ai
<sup>19</sup>https://github.com/rapidsai/cugraph
<sup>20</sup>https://docs.rapids.ai/api/cugraph/stable/api.html

## 统计推断

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
```

### 引言

```python
from IPython.display import YouTubeVideo

YouTubeVideo(id="P-0CJpO3spg", width="100%")
```

<iframe width="100%" height="300" src="https://www.youtube.com/embed/P-0CJpO3spg" frameborder="0" allowfullscreen ></iframe>

在本章中，我们将探讨如何在图上进行统计推断。

### 统计学复习

在我们能够继续进行图上的统计推断之前，我们必须先复习一下统计学世界中的一些概念。否则，我们最终使用的方法可能会显得有点*奇怪*，从而难以理解。

为了复习统计学概念，让我们设定几个陈述并探讨它们的含义。

### 我们关注的是随机性模型

与所有统计学事物一样，我们关注的是随机性模型。在这里，概率分布为我们提供了一种思考随机事件以及如何为其分配可信度点数的方法。

#### 以抽象的方式...

思考概率分布的最抽象方式是，它是所有“事物”可能性的空间，不同的可信度点数*分布*在每个可能的“事物”上。

#### 更具体一点：抛硬币

一个更具体的例子是考虑抛硬币。在这里，所有“事物”可能性的空间是“正面”和“反面”的集合。如果我们有一枚公平的硬币，那么我们有 0.5 的可信度点数*分配*给“正面”和“反面”中的每一个。

#### 另一个例子：掷骰子

另一个具体的例子是考虑六面骰子。在这里，所有“事物”可能性的空间是范围 [1, 6] 内的数字集合。如果我们有一个公平的骰子，那么我们有 1/6 的可信度点数分配给每个数字。（不公平的骰子会在每个面上有不平等的可信度点数*分布*。）

#### 基于图的例子：社交网络

如果我们收到一个具有 5 个节点和 6 条边的无向社交网络图，我们必须记住，这个具有 6 条边的图仅仅是构建 5 节点、6 边图的 $\binom{15}{6}$ 种方式之一。（15 的出现是因为在 5 节点无向图中可以构建 15 条边。）

### 假设检验

统计推断中的一个常见任务是计算在假设的“零”现实模型下观察到某个值或更极端值的概率。这就是我们通常所说的“假设检验”，也是经常被误解的术语“p 值”出现的地方。

#### 通过模拟进行抛硬币的假设检验

例如，抛硬币的假设检验遵循以下逻辑：

- 我观察到 10 次抛硬币中有 8 次是正面，这给了我正面概率 $p = 0.8$（一个汇总统计量）。
- 在公平硬币的“零分布”下，我模拟从 10 次抛硬币中得到的正面概率（汇总统计量）的分布。
- 最后，我使用该分布来计算观察到 $p = 0.8$ 或更极端值的概率。

#### 图中的假设检验

当我们对图进行假设检验时，同样的协议也适用。首先，我们计算一个描述我们图的*汇总统计量*。

其次，我们提出一个*零图模型*，并在该零图模型的模拟版本下计算我们的汇总统计量。

第三，我们考察在假设的图零模型分布下，观察到第一步计算出的汇总统计量值或更极端值的概率。

## 随机图创建模型

由于我们将处理图中的随机性模型，让我们来看一些例子。

## Erdos-Renyi（又称“二项式”）图

一个易于研究的图是Erdos-Renyi图，也称为“二项式”图。

这里的数据生成故事是：我们实例化一个具有$n$个节点的无向图，共有$\frac{n^2-n}{2}$条可能的边。每条边被创建的概率为$p$。

```python
import networkx as nx

G_er = nx.erdos_renyi_graph(n=30, p=0.2)
nx.draw(G_er)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_123_0.png)

你可以验证，大约有20%的$\frac{30^2-30}{2} = 435$条边。

```python
len(G_er.edges())
```

```
90
```

```python
len(G_er.edges()) / 435
```

```
0.20689655172413793
```

我们也可以查看度分布：

```python
import pandas as pd
from nams.functions import ecdf
import matplotlib.pyplot as plt

x, y = ecdf(pd.Series(dict(nx.degree(G_er))))
plt.scatter(x, y)
```

```
<matplotlib.collections.PathCollection at 0x7f0d7c4ff880>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_124_0.png)

## Barabasi-Albert图

这个图生成器的数据生成故事本质上是：拥有许多边的节点会优先获得新的边连接。这就是我们所说的“优先连接”过程。

```python
G_ba = nx.barabasi_albert_graph(n=30, m=3)
nx.draw(G_ba)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_125_0.png)

```python
len(G_ba.edges())
```

```
81
```

以及度分布：

```python
x, y = ecdf(pd.Series(dict(nx.degree(G_ba))))
plt.scatter(x, y)
```

```
<matplotlib.collections.PathCollection at 0x7f0d792097f0>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_126_0.png)

你可以看到，即使两个图之间的边数相似，它们的度分布也大相径庭。

## 加载数据

在这个笔记本中，我们将研究一个蛋白质-蛋白质相互作用网络，并检验该网络*不是*由Erdos-Renyi图描述的数据生成过程产生的假设。

让我们加载一个[蛋白质-蛋白质相互作用网络数据集](http://konect.uni-koblenz.de/networks/moreno_propro)²¹。

> 这个无向网络包含酵母中的蛋白质相互作用。研究表明，度数高的蛋白质对酵母的生存比其他蛋白质更重要。一个节点代表一个蛋白质，一条边代表两个蛋白质之间的代谢相互作用。该网络包含自环。

```python
from nams import load_data as cf

G = cf.load_propro_network()
for n, d in G.nodes(data=True):
    G.nodes[n]["degree"] = G.degree(n)
```

一如既往，让我们确保了解图的一些基本统计数据。

```python
len(G.nodes())
```

```
1870
```

```python
len(G.edges())
```

```
2277
```

我们还要检查图的度分布。

```python
x, y = ecdf(pd.Series(dict(nx.degree(G))))
plt.scatter(x, y)
```

```
<matplotlib.collections.PathCollection at 0x7f0d78fc6f70>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_127_0.png)

最后，我们应该可视化该图以获得直观感受。

```python
import nxviz as nv
from nxviz import annotate

nv.circos(G, sort_by="degree", node_color_by="degree", node_aes_kwargs={"size_scale": 10})
annotate.node_colormapping(G, color_by="degree")
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_128_0.png)

从这个可视化中我们可能推断出的一点是，绝大多数节点的度数非常小，而极少数节点的度数很高。这会促使我们思考：什么过程可能导致了这个图的生成？

## 推断图生成模型

给定一个图数据集，我们如何确定哪个数据生成模型提供了最佳拟合？
一种方法是将图生成模型的特征与图的特征进行比较。这里的逻辑是，如果我们有一个适合数据的良好图生成模型，理论上，我们应该在图生成模型生成的图中观察到所观察图的特征。

## 度分布比较

让我们比较数据、几个Erdos-Renyi图和几个Barabasi-Albert图之间的度分布。

### 与Barabasi-Albert图的比较

```python
from ipywidgets import interact, IntSlider

m = IntSlider(value=2, min=1, max=10)

@interact(m=m)
def compare_barabasi_albert_graph(m):
    fig, ax = plt.subplots()
    G_ba = nx.barabasi_albert_graph(n=len(G.nodes()), m=m)
    x, y = ecdf(pd.Series(dict(nx.degree(G_ba))))
    ax.scatter(x, y, label="Barabasi-Albert Graph")

    x, y = ecdf(pd.Series(dict(nx.degree(G))))
    ax.scatter(x, y, label="Protein Interaction Network")
    ax.legend()
```

```
interactive(children=(IntSlider(value=2, description='m', max=10, min=1), Output()), _dom_classes=('widget-int...
```

### 与Erdos-Renyi图的比较

```python
from ipywidgets import FloatSlider
p = FloatSlider(value=0.6, min=0, max=0.1, step=0.001)

@interact(p=p)
def compare_erdos_renyi_graph(p):
    fig, ax = plt.subplots()
    G_er = nx.erdos_renyi_graph(n=len(G.nodes()), p=p)
    x, y = ecdf(pd.Series(dict(nx.degree(G_er))))
    ax.scatter(x, y, label="Erdos-Renyi Graph")

    x, y = ecdf(pd.Series(dict(nx.degree(G))))
    ax.scatter(x, y, label="Protein Interaction Network")
    ax.legend()
    ax.set_title(f"p={p}")
```

```
interactive(children=(FloatSlider(value=0.1, description='p', max=0.1, step=0.001), Output()), _dom_classes=('...
```

仅根据度分布，你认为哪个模型能更好地描述蛋白质-蛋白质相互作用网络的生成？

## 定量模型比较

每次我们为Barabasi-Albert图模型代入一个$m$值时，我们使用的是众多可能的Barabasi-Albert图模型中的一个，每个模型都有不同的$m$。同样，每次我们为Erdos-Renyi模型选择一个不同的$p$时，我们使用的是众多可能的Erdos-Renyi图模型中的一个，每个模型都有不同的$p$。

为了定量比较度分布，我们可以使用数据之间的[Wasserstein距离](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wasserstein_distance.html)。让我们看看如何实现这一点。

```python
from scipy.stats import wasserstein_distance

def erdos_renyi_degdist(n, p):
    """Return a Pandas series of degree distribution of an Erdos-Renyi graph."""
    G = nx.erdos_renyi_graph(n=n, p=p)
    return pd.Series(dict(nx.degree(G)))

def barabasi_albert_degdist(n, m):
    """Return a Pandas series of degree distribution of an Barabasi-Albert graph."""
    G = nx.barabasi_albert_graph(n=n, m=m)
    return pd.Series(dict(nx.degree(G)))
```

```python
deg = pd.Series(dict(nx.degree(G)))

er_deg = erdos_renyi_degdist(n=len(G.nodes()), p=0.001)
ba_deg = barabasi_albert_degdist(n=len(G.nodes()), m=1)
wasserstein_distance(deg, er_deg), wasserstein_distance(deg, ba_deg)
```

```
(0.792513368983957, 0.5272727272727269)
```

请注意，由于图是以非确定性方式实例化的，重新运行上面的单元格将为每个新生成的图提供不同的值。
现在让我们绘制上面显示的两个特定Erdos-Renyi和Barabasi-Albert图模型与我们的图数据之间的Wasserstein距离。

```python
import matplotlib.pyplot as plt
from tqdm.autonotebook import tqdm

er_dist = []
ba_dist = []
for _ in tqdm(range(100)):
    er_deg = erdos_renyi_degdist(n=len(G.nodes()), p=0.001)
    er_dist.append(wasserstein_distance(deg, er_deg))

    ba_deg = barabasi_albert_degdist(n=len(G.nodes()), m=1)
    ba_dist.append(wasserstein_distance(deg, ba_deg))

# er_degs = [erdos_renyi_degdist(n=len(G.nodes()), p=0.001) for _ in range(100)]
```

## 解读

尽管上述陈述可能准确，但它仍未将各点与*生物学*联系起来。

让我们思考一下这个图的生成模型。巴拉巴西-阿尔伯特图为我们提供了一个“富者愈富”的模型。给定图的当前状态，如果我们想添加一条新边，首先会以与节点现有边数成正比的概率选择一个节点。然后，再以与节点现有边数成正比的概率选择另一个节点。最后，在它们之间添加一条边。这会产生一种效果，即为拥有大量边的节点“丰富”更多边。

这如何与生物学联系起来呢？

我们不一定能提供一个具体的答案，但这个模型可能有助于提出新的假设。

例如，如果“结合”类型的蛋白质-蛋白质相互作用是由亚结构域驱动的，那么通过重组获得某个结构域的蛋白质，最终可能能够与该结构域能结合的所有其他东西结合。通过这种方式，拥有该特定结合结构域的蛋白质更容易获得新的边。

检验这些假设将是完全不同的事情，目前，我提出上述假设时是持保留态度的。换句话说，假设的机制可能完全错误。然而，我希望这个例子说明了使用“图生成模型”可以帮助我们缩小关于观察世界的假设范围。

## 权力的游戏

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
import pandas as pd
import networkx as nx
import community
import numpy as np
import matplotlib.pyplot as plt
```

### 简介

在本章中，我们将以《权力的游戏》为例，练习我们新学到的网络分析技能。

这很令人惊讶，对吧？一部奇幻电视剧/小说与网络科学或Python（不是龙）之间有什么关系？

如果你没听说过《权力的游戏》，那你一定很擅长隐藏。《权力的游戏》是HBO制作的一部非常受欢迎的电视剧，改编自乔治·R·R·马丁同样非常受欢迎的系列小说《冰与火之歌》。在这个笔记本中，我们将分析《权力的游戏》书中角色的共现网络。这里，如果两个角色的名字在书中彼此相距15个单词以内出现，则认为他们共现。

下图是我们将在本章分析内容的预览。

该数据集公开提供5本书的数据，地址为 https://github.com/mathbeveridge/asoiaf。这是一个交互网络，通过连接两个角色（当他们的名字或昵称在书中彼此相距15个单词以内出现时）创建。边的权重对应于交互次数。

博客：https://networkofthrones.wordpress.com

```python
from nams import load_data as cf
books = cf.load_game_of_thrones_data()
```

生成的DataFrame `books` 有5列：Source、Target、Type、weight和book。Source和Target是由一条边连接的两个节点。我们知道网络可以有有向边或无向边，在这个网络中所有边都是无向的。每条边的weight属性告诉我们角色在书中互动的次数，book列告诉我们书的编号。

让我们看看数据。

```python
# 我们还将这个weight_inv添加到数据集中。
# 为什么？我们将在后面的部分讨论。
books['weight_inv'] = 1/books.weight
```

```python
print(books.head().to_markdown())
```

| id | Source | Target | Type | weight | book | weight_inv |
|---|---|---|---|---|---|---|
| 0 | Addam-Marbrand | Jaime-Lannister | Undirected | 3 | 1 | 0.333333 |
| 1 | Addam-Marbrand | Tywin-Lannister | Undirected | 6 | 1 | 0.166667 |
| 2 | Aegon-I-Targaryen | Daenerys-Targaryen | Undirected | 5 | 1 | 0.2 |
| 3 | Aegon-I-Targaryen | Eddard-Stark | Undirected | 4 | 1 | 0.25 |
| 4 | Aemon-Targaryen-(Maester-Aemon) | Alliser-Thorne | Undirected | 4 | 1 | 0.25 |

从上面的数据我们可以看到，角色Addam Marbrand和Tywin Lannister在第一本书中互动了6次。

我们可以使用pandas DataFrame来调查这些数据。让我们找出Robb Stark在第三本书中的所有互动。

```python
robbstark = (
    books.query("book == 3")
    .query("Source == 'Robb-Stark' or Target == 'Robb-Stark'")
)
```

```python
print(robbstark.head().to_markdown())
```

| id | Source | Target | Type | weight | book | weight_inv |
|---|---|---|---|---|---|---|
| 1468 | Aegon-Frey-(son-of-Stevron) | Robb-Stark | Undirected | 5 | 3 | 0.2 |
| 1582 | Arya-Stark | Robb-Stark | Undirected | 14 | 3 | 0.0714286 |
| 1604 | Balon-Greyjoy | Robb-Stark | Undirected | 6 | 3 | 0.166667 |
| 1677 | Bran-Stark | Robb-Stark | Undirected | 18 | 3 | 0.0555556 |
| 1683 | Brandon-Stark | Robb-Stark | Undirected | 3 | 3 | 0.333333 |

如你所见，这些数据很容易转化为一个网络问题。现在是时候创建一个网络了。我们为每本书创建一个图。可以创建一个MultiGraph（节点间有多条边的图）而不是5个图，但分析和操作单个Graph对象比操作MultiGraph更容易。

```python
# 创建MultiGraph的示例

# all_books_multigraph = nx.from_pandas_edgelist(
# books, source='Source', target='Target',
# edge_attr=['weight', 'book'],
# create_using=nx.MultiGraph)
```

```python
# 我们使用nx.from_pandas_edgelist创建一个图对象列表，
# 并指定边属性。

graphs = [nx.from_pandas_edgelist(
    books[books.book==i],
    source='Source', target='Target',
    edge_attr=['weight', 'weight_inv'])
    for i in range(1, 6)]
```

```python
# 与第一本书关联的Graph对象。
graphs[0]
```

```
<networkx.classes.graph.Graph at 0x7f6f1e63abe0>
```

```python
# 要访问图中带有边属性权重数据（data=True）的关系边
relationships = list(graphs[0].edges(data=True))
```

```python
relationships[0:3]
```

```
[('Addam-Marbrand',
 'Jaime-Lannister',
 {'weight': 3, 'weight_inv': 0.3333333333333333}),
('Addam-Marbrand',
 'Tywin-Lannister',
 {'weight': 6, 'weight_inv': 0.16666666666666666}),
('Jaime-Lannister', 'Aerys-II-Targaryen', {'weight': 5, 'weight_inv': 0.2})]
```

## 找出这些网络中最重要的节点（即角色）。

让我们运用我们的网络分析知识来解读我们刚刚创建的这些图。
是琼恩·雪诺、提利昂、丹妮莉丝，还是其他人？让我们看看！正如我们在教程第一部分所看到的，网络科学为我们提供了许多不同的指标来衡量网络中节点的重要性。请注意，计算网络中最重要的节点没有“正确”的方法，每个指标都有不同的含义。
首先，让我们通过查看节点拥有的邻居数量（即它连接到的节点数量）来衡量节点在网络中的重要性。例如，在Twitter上，一个有影响力的账户（其中关注者-被关注者关系构成网络）就是一个拥有大量关注者的账户。这种重要性度量称为度中心性。
使用这个度量，让我们从第一本书（`graphs[0]`）和第五本书（`graphs[4]`）中提取前十位重要角色。
注意：我们使用的是从零开始的索引，因此第一本书的图通过`graphs[0]`访问。

```python
# 我们使用内置的degree_centrality方法
deg_cen_book1 = nx.degree_centrality(graphs[0])
deg_cen_book5 = nx.degree_centrality(graphs[4])
```

`degree_centrality`返回一个字典，要访问结果，我们可以直接使用角色的名字。

```python
deg_cen_book1['Daenerys-Targaryen']
```

## 根据度中心性，第一本书中最重要的5个角色。

```python
# 以下表达式按度中心性对字典进行排序，
# 并从图中返回前5个结果

sorted(deg_cen_book1.items(),
       key=lambda x:x[1],
       reverse=True)[0:5]
```

```
[('Eddard-Stark', 0.3548387096774194),
 ('Robert-Baratheon', 0.2688172043010753),
 ('Tyrion-Lannister', 0.24731182795698928),
 ('Catelyn-Stark', 0.23118279569892475),
 ('Jon-Snow', 0.19892473118279572)]
```

## 根据度中心性，第五本书中最重要的5个角色。

```python
sorted(deg_cen_book5.items(),
       key=lambda x:x[1],
       reverse=True)[0:5]
```

```
[('Jon-Snow', 0.1962025316455696),
 ('Daenerys-Targaryen', 0.18354430379746836),
 ('Stannis-Baratheon', 0.14873417721518986),
 ('Tyrion-Lannister', 0.10443037974683544),
 ('Theon-Greyjoy', 0.10443037974683544)]
```

为了可视化度中心性的分布，我们来绘制一个度中心性的直方图。

```python
plt.hist(deg_cen_book1.values(), bins=30)
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_141_0.png)

上图显示了一个预期的结果：大部分角色与其他角色的连接不多，而一些角色则在整个网络中高度连接。现实世界中一个贴近的例子是像Twitter这样的社交网络，少数人拥有数百万的连接（关注者），但大多数用户并没有连接到那么多其他用户。这种类似指数衰减的特性类似于现实世界网络中的幂律分布。

```python
# 一个双对数图，用于展示图中幂律的“特征”。
from collections import Counter
hist = Counter(deg_cen_book1.values())
plt.scatter(np.log2(list(hist.keys())),
            np.log2(list(hist.values())),
            alpha=0.9)
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_142_0.png)

## 练习

创建一个新的中心性度量，`weighted_degree(Graph, weight)`，它接收一个图和一个权重属性，并返回一个加权度字典。加权度是通过将一个节点所有边的权重相加来计算的，并根据此度量找出前五个角色。

```python
from nams.solutions.got import weighted_degree

plt.hist(list(weighted_degree(graphs[0], 'weight').values()), bins=30)
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_143_0.png)

```python
sorted(weighted_degree(graphs[0], 'weight').items(), key=lambda x:x[1], reverse=True)[0:5]
```

```
[('Eddard-Stark', 1284),
 ('Robert-Baratheon', 941),
 ('Jon-Snow', 784),
 ('Tyrion-Lannister', 650),
 ('Sansa-Stark', 545)]
```

## 中介中心性

让我们对中介中心性也做同样的分析，看看是否有任何不同。由于不同的中心性方法使用不同的底层度量，它们会发现网络中重要的节点。像中介中心性这样的中心性方法，会发现对网络结构至关重要的节点，这些节点将网络紧密地连接在一起。

```python
# 首先检查无权重（仅结构）的情况

sorted(nx.betweenness_centrality(graphs[0]).items(),
       key=lambda x:x[1], reverse=True)[0:10]
```

```
[('Eddard-Stark', 0.2696038913836117),
 ('Robert-Baratheon', 0.21403028397371796),
 ('Tyrion-Lannister', 0.1902124972697492),
 ('Jon-Snow', 0.17158135899829566),
 ('Catelyn-Stark', 0.1513952715347627),
 ('Daenerys-Targaryen', 0.08627015537511595),
 ('Robb-Stark', 0.07298399629664767),
 ('Drogo', 0.06481224290874964),
 ('Bran-Stark', 0.05579958811784442),
 ('Sansa-Stark', 0.03714483664326785)]
```

```python
# 现在我们考虑交互作用

sorted(nx.betweenness_centrality(graphs[0],
       weight='weight_inv').items(),
       key=lambda x:x[1], reverse=True)[0:10]
```

```
[('Eddard-Stark', 0.5926474861958733),
 ('Catelyn-Stark', 0.36855565242662014),
 ('Jon-Snow', 0.3514094739901191),
 ('Robert-Baratheon', 0.3329991281604185),
 ('Tyrion-Lannister', 0.27137460040685846),
 ('Daenerys-Targaryen', 0.202615518744551),
 ('Bran-Stark', 0.0945655332752107),
 ('Robb-Stark', 0.09177564661435629),
 ('Arya-Stark', 0.06939843068875327),
 ('Sansa-Stark', 0.06870095902353966)]
```

我们可以看到无权重和加权中心性度量之间存在一些差异。另一点需要注意的是，我们使用的是`weight_inv`属性，而不是`weight`（角色之间的交互次数）。这个决定是基于我们想要如何定义角色的“重要性”。中介中心性的基本思想是找到对网络结构至关重要的节点。由于中介中心性底层计算的是最短路径，在加权中介中心性的情况下，它最终会惩罚交互次数多的角色。通过使用`weight_inv`，我们将提升那些与其他角色交互频繁的角色。

## PageRank

这个价值十亿美元的算法，PageRank通过计算指向一个页面的链接数量和质量来粗略估计该网站的重要性。其基本假设是，更重要的网站更有可能从其他网站获得链接。

注意：我们不需要在PageRank中担心`weight`和`weight_inv`，因为该算法对权重的使用方式相反（较大的权重更好）。这可能会让人困惑，因为不同的中心性度量对权重有不同的定义。因此，在使用中心性度量中的权重之前，最好先查看一下文档。

```python
# PageRank中默认的权重属性是'weight'
# 所以我们使用weight=None来获取无权重的结果
sorted(nx.pagerank_numpy(graphs[0],
                        weight=None).items(),
       key=lambda x:x[1], reverse=True)[0:10]
```

```
[('Eddard-Stark', 0.04552079222830671),
 ('Tyrion-Lannister', 0.03301362462493269),
 ('Catelyn-Stark', 0.030193105286631914),
 ('Robert-Baratheon', 0.02983474222773675),
 ('Jon-Snow', 0.02683449952206619),
 ('Robb-Stark', 0.021562941297247524),
 ('Sansa-Stark', 0.020008034042864654),
 ('Bran-Stark', 0.019945786786238318),
 ('Jaime-Lannister', 0.017507847202846937),
 ('Cersei-Lannister', 0.017082604584758087)]
```

```python
sorted(nx.pagerank_numpy(
    graphs[0], weight='weight').items(),
    key=lambda x:x[1], reverse=True)[0:10]
```

```
[('Eddard-Stark', 0.0723940110049824),
 ('Robert-Baratheon', 0.0485172757050994),
 ('Jon-Snow', 0.04770689062474911),
 ('Tyrion-Lannister', 0.04367437892706296),
 ('Catelyn-Stark', 0.034667034701307414),
 ('Bran-Stark', 0.029774200539800212),
 ('Robb-Stark', 0.02921618364519686),
 ('Daenerys-Targaryen', 0.027089622513021085),
 ('Sansa-Stark', 0.026961778915683125),
 ('Cersei-Lannister', 0.02163167939741897)]
```

## 练习

### 这些技术之间存在相关性吗？

找出这四种技术之间的相关性。

- pagerank (权重 = 'weight')
- betweenness_centrality (权重 = 'weight_inv')
- weighted_degree
- 度中心性

提示：使用pandas的相关性分析

```python
from nams.solutions.got import correlation_centrality

print(correlation_centrality(graphs[0]).to_markdown())
```

|    |        0 |        1 |        2 |        3 |
|---:|---------:|---------:|---------:|---------:|
|  0 | 1        | 0.910352 | 0.992166 | 0.949307 |
|  1 | 0.910352 | 1        | 0.87924  | 0.790526 |
|  2 | 0.992166 | 0.87924  | 1        | 0.95506  |
|  3 | 0.949307 | 0.790526 | 0.95506  | 1        |

## 角色重要性在各本书中的演变

根据度中心性，第一本书中最重要的角色是艾德·史塔克，但他甚至没有进入第五本书的前10名。重要性在五本书的过程中发生了变化，因为你知道，总会发生一些事情 ;)

让我们看看几个角色的度中心性演变，比如艾德·史塔克、琼恩·雪诺和提利昂，他们在第一本书的度中心性前10名中出现过。

我们创建一个数据框，列是角色，索引是书，每个条目是该角色在特定书中的度中心性，并绘制艾德·史塔克、琼恩·雪诺和提利昂的度中心性演变图。我们可以看到，艾德·史塔克在网络中的重要性逐渐消失，而琼恩·雪诺在第四本书中有所下降，但在第五本书中突然上升。

```python
evol = [nx.degree_centraltiy(graph)
        for graph in graphs]
evol_df = pd.DataFrame.from_records(evol).fillna(0)
evol_df[['Eddard-Stark',
         'Tyrion-Lannister',
         'Jon-Snow']].plot()
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_147_0.png)

```python
set_of_char = set()
for i in range(5):
    set_of_char |= set(list(
        evol_df.T[i].sort_values(
            ascending=False)[0:5].index))
set_of_char
```

## 练习

绘制上述角色在五本书中中介中心性的演变。

```python
from nams.solutions.got import evol_betweenness
```

```python
evol_betweenness(graphs)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_149_0.png)

## 那么史坦尼斯·拜拉席恩是怎么回事？

```python
sorted(nx.degree_centrality(graphs[4]).items(),
       key=lambda x:x[1], reverse=True)[:5]
```

```python
[('Jon-Snow', 0.1962025316455696),
 ('Daenerys-Targaryen', 0.18354430379746836),
 ('Stannis-Baratheon', 0.14873417721518986),
 ('Tyrion-Lannister', 0.10443037974683544),
 ('Theon-Greyjoy', 0.10443037974683544)]
```

```python
sorted(nx.betweenness_centrality(graphs[4]).items(),
       key=lambda x:x[1], reverse=True)[:5]
```

```python
[('Stannis-Baratheon', 0.45283060689247934),
 ('Daenerys-Targaryen', 0.2959459062106149),
 ('Jon-Snow', 0.24484873673158666),
 ('Tyrion-Lannister', 0.20961613179551256),
 ('Robert-Baratheon', 0.17716906651536968)]
```

```python
nx.draw(nx.barbell_graph(5, 1), with_labels=True)
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_150_0.png)

众所周知，较高的中介中心性意味着该节点对网络结构至关重要。在第五本书中，史坦尼斯·拜拉席恩的情况似乎与上述示例中的节点5具有相似的特征，因为它似乎维系着整个网络。

从上述哑铃图示例的中介中心性得分可以明显看出，节点5是该网络中最重要的节点。

```python
nx.betweenness_centrality(nx.barbell_graph(5, 1))
```

```python
{0: 0.0,
 1: 0.0,
 2: 0.0,
 3: 0.0,
 4: 0.5333333333333333,
 6: 0.5333333333333333,
 7: 0.0,
 8: 0.0,
 9: 0.0,
 10: 0.0,
 5: 0.5555555555555556}
```

## 网络中的社区检测

如果一个网络的节点可以轻松地分组为（可能重叠的）节点集，使得每个节点集内部连接紧密，则称该网络具有社区结构。有多种算法和定义可用于计算网络中的这些社区。

我们将使用Louvain社区检测算法来查找图中的模块。

```python
import nxviz as nv
from nxviz import annotate
plt.figure(figsize=(8, 8))

partition = community.best_partition(graphs[0], randomize=False)

# Annotate nodes' partitions
for n in graphs[0].nodes():
    graphs[0].nodes[n]["partition"] = partition[n]
    graphs[0].nodes[n]["degree"] = graphs[0].degree(n)

nv.matrix(graphs[0], group_by="partition", sort_by="degree", node_color_by="partition")
annotate.matrix_block(graphs[0], group_by="partition", color_by="partition")
annotate.matrix_group(graphs[0], group_by="partition", offset=-8)
```

/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(

![](img/396e4f5cfe7138e9a6c79ce26da6be09_153_0.png)

社区的一个常见定义特征是，社区内部的边比社区之间的边更密集。

```python
# louvain community detection find us 8 different set of communities
partition_dict = {}
for character, par in partition.items():
    if par in partition_dict:
        partition_dict[par].append(character)
    else:
        partition_dict[par] = [character]
```

```python
len(partition_dict)
```

```python
8
```

```python
partition_dict[2]
```

```python
['Bran-Stark',
 'Rickon-Stark',
 'Robb-Stark',
 'Luwin',
 'Theon-Greyjoy',
 'Hali',
 'Hallis-Mollen',
 'Hodor',
 'Hullen',
 'Joseth',
 'Nan',
 'Osha',
 'Rickard-Karstark',
 'Rickard-Stark',
 'Stiv',
 'Jon-Umber-(Greatjon)',
 'Galbart-Glover',
 'Roose-Bolton',
 'Maege-Mormont']
```

如果我们绘制这些网络社区，会发现与包含所有角色的原始网络相比，这是一个更密集的网络。

```python
nx.draw(nx.subgraph(graphs[0], partition_dict[3]))
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_155_0.png)

png

```python
nx.draw(nx.subgraph(graphs[0],partition_dict[1]))
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_156_0.png)

我们可以通过计算网络和社区的密度来验证这一点。例如，以下示例中，社区内角色之间的网络密度是原始网络的5倍。

```python
nx.density(nx.subgraph(
    graphs[0], partition_dict[4])
          )/nx.density(graphs[0]))
```

```python
25.42543859649123
```

## 练习

使用我们已经创建的 `partition_dict`，根据节点的度中心性找出各分区中最重要的节点。

```python
from nams.solutions.got import most_important_node_in_partition
```

```python
most_important_node_in_partition(graphs[0], partition_dict)
```

```python
{7: 'Tyrion-Lannister',
 1: 'Daenerys-Targaryen',
 6: 'Eddard-Stark',
 3: 'Jon-Snow',
 5: 'Sansa-Stark',
 2: 'Robb-Stark',
 0: 'Waymar-Royce',
 4: 'Danwell-Frey'}
```

## 解答

以下是上述练习的解答。

```python
from nams.solutions import got
import inspect

print(inspect.getsource(got))
```

```python
import pandas as pd
import networkx as nx


def weighted_degree(G, weight):
    result = dict()
    for node in G.nodes():
        weight_degree = 0
        for n in G.edges([node], data=True):
            weight_degree += n[2]["weight"]
        result[node] = weight_degree
    return result


def correlation_centrality(G):
    cor = pd.DataFrame.from_records(
        [
            nx.pagerank_numpy(G, weight="weight"),
            nx.betweenness_centrality(G, weight="weight_inv"),
            weighted_degree(G, "weight"),
            nx.degree_centrality(G),
        ]
    )
    return cor.T.corr()


def evol_betweenness(graphs):
    evol = [nx.betweenness_centrality(graph, weight="weight_inv") for graph in graphs]
    evol_df = pd.DataFrame.from_records(evol).fillna(0)

    set_of_char = set()
    for i in range(5):
        set_of_char |= set(list(evol_df.T[i].sort_values(ascending=False)[0:5].index))

    evol_df[list(set_of_char)].plot(figsize=(19, 10))


def most_important_node_in_partition(graph, partition_dict):
    max_d = {}
    deg = nx.degree_centrality(graph)
    for group in partition_dict:
        temp = 0
        for character in partition_dict[group]:
            if deg[character] > temp:
                max_d[group] = character
                temp = deg[character]
    return max_d
```

## 机场网络

```python
%load_ext autoreload
%autoreload 2
%matplotlib inline
%config InlineBackend.figure_format = 'retina'
import networkx as nx
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
```

### 简介

在本章中，我们将分析1990年至2015年间美国机场网络的演变。该数据集包含25年[1995-2015]的美国各机场间航班数据以及这些航线的元数据。数据来源于美国交通部交通统计局。

让我们看看能从中发现什么！

```python
from nams import load_data as cf
pass_air_data = cf.load_airports_data()
```

在 `pass_air_data` 数据框中，我们拥有每年在特定航线上飞行的人数信息，以及运营该航线的航空公司列表。

```python
print(pass_air_data.head().to_markdown())
```

| id | YEAR | ORIGIN | DEST | UNIQUE_CARRIER_NAME | PASSENGERS |
|---|---|---|---|---|---|
| 0 | 1990 | ABE | ACY | {'US Airways Inc.'} | 73 |
| 1 | 1990 | ABE | ATL | {'Eastern Air Lines Inc.'} | 73172 |
| 2 | 1990 | ABE | AVL | {'Westair Airlines Inc.'} | 0 |
| 3 | 1990 | ABE | AVP | {'Westair Airlines Inc.', 'US Airways Inc.', 'Eastern Air Lines Inc.'} | 8397 |
| 4 | 1990 | ABE | BHM | {'Eastern Air Lines Inc.'} | 59 |

该数据集中的每一行代表美国境内两个机场之间在特定年份的一条唯一航线

年份。让我们看看2006年有多少人从纽约JFK飞往奥斯汀。
注意：如果你是航空爱好者并且喜欢猜测机场IATA代码，这将是一个有趣的章节。

```python
jfk_aus_2006 = (pass_air_data
.query('YEAR == 2006')
.query("ORIGIN == 'JFK' and DEST == 'AUS'"))

print(jfk_aus_2006.head().to_markdown())
```

| id | YEAR | ORIGIN | DEST | UNIQUE_CARRIER_NAME | PASSENGERS |
|---|---|---|---|---|---|
| 215634 | 2006 | JFK | AUS | {'Shuttle America Corp.', 'Ameristar Air Cargo', 'JetBlue Airways', 'United Parcel Service'} | 105290 |

从上面的pandas查询中，我们看到根据这个数据集，2006年有105290名乘客从JFK飞往AUS。

但是这个数据集如何转化为一个应用网络分析问题呢？在上一章中，我们为每本书创建了不同的图对象。让我们创建一个包含所有边的图对象。

NetworkX为我们提供了Multi(Di)Graphs来建模两个节点之间有多条边的网络。

在这种情况下，数据框中的每一行都代表两个机场之间的有向边，常识表明，如果有一个从机场A到机场B的航班，那么肯定也有一个从机场B到机场A的航班，即边的方向不应该重要。但在这个数据集中，我们有各个方向的数据（A -> B 和 B -> A），所以我们创建一个MultiDiGraph。

```python
passenger_graph = nx.from_pandas_edgelist(
    pass_air_data, source='ORIGIN',
    target='DEST', edge_key='YEAR',
    edge_attr=['PASSENGERS', 'UNIQUE_CARRIER_NAME'],
    create_using=nx.MultiDiGraph())
```

我们创建了一个MultiDiGraph对象passenger_graph，它包含了数据框pass_air_data中的所有信息。ORIGIN和DEST代表用于构建边的数据框pass_air_data中的列名。由于这是一个MultiDiGraph，我们也可以为两个节点之间的多条边指定一个名称/键，edge_key用于表示该名称，在这个图中YEAR用于区分两个节点之间的多条边。PASSENGERS和UNIQUE_CARRIER_NAME作为边属性添加，可以使用节点和键从MultiDiGraph对象中访问。

让我们检查一下是否可以使用我们的passenger_graph访问相同的信息（2006年JFK和AUS之间的航线）。

要检查图中两个节点之间的边，我们可以使用语法GraphObject[source][target]，并进一步使用GraphObject[source][target][attribute]指定边属性。

```python
passenger_graph['JFK']['AUS'][2006]
```

```python
{'PASSENGERS': 105290.0,
 'UNIQUE_CARRIER_NAME': "{'Shuttle America Corp.', 'Ameristar Air Cargo', 'JetBlue Airways', 'United Parcel Service'}"}
```

现在让我们使用新构建的乘客图来查看25年间乘客量的变化。

```python
# 纽约-JFK和SFO之间的航线

values = [(year, attr['PASSENGERS'])
          for year, attr in
          passenger_graph['JFK']['SFO'].items()]
x, y = zip(*values)
plt.plot(x, y)
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_161_0.png)

我们看到所有数据集中都有一些常见的趋势，比如2001年（9/11之后）和2008年（经济衰退）的急剧下降。

```python
# SFO和芝加哥-ORD之间的航线

values = [(year, attr['PASSENGERS'])
          for year, attr in
          passenger_graph['SFO']['ORD'].items()]
x, y = zip(*values)
plt.plot(x, y)
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_162_0.png)

要找到总体趋势，我们可以使用我们的`pass_air_data`数据框来计算一年中飞行的总乘客数。

```python
pass_air_data.groupby(
    ['YEAR']).sum()['PASSENGERS'].plot()
plt.show()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_163_0.png)

## 练习

根据乘客数量，找出1990年和2015年最繁忙的航线，并绘制这些航线上乘客数量的时间序列。

你可以使用DataFrame而不是使用网络。这样会更快 :)

```python
from nams.solutions.airport import busiest_route, plot_time_series

print(busiest_route(pass_air_data, 1990).head().to_markdown())
```

| id | YEAR | ORIGIN | DEST | UNIQUE_CARRIER_NAME | PASSENGERS |
|---|---|---|---|---|---|
| 3917 | 1990 | LAX | HNL | {'Heavylift Cargo Airlines Lt', 'Hawaiian Airlines Inc.', 'Pan American World Airways (1)', 'Delta Air Lines Inc.', 'Trans World Airways LLC', 'World Airways Inc.', 'China Airlines Ltd.', 'Korean Air Lines Co. Ltd.', 'Qantas Airways Ltd.', 'P.T. Garuda Indonesian Arwy', 'Air New Zealand', 'Continental Air Lines Inc.', 'American Airlines Inc.', 'Northwest Airlines Inc.', 'Philippine Airlines Inc.', 'Malaysian Airline System', 'Singapore Airlines Ltd.', 'Flagship Express Services', 'United Air Lines Inc.', 'Eastern Air Lines Inc.'} | 1.82716e+06 |

```python
plot_time_series(pass_air_data, 'LAX', 'HNL')
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_164_0.png)

```python
print(busiest_route(pass_air_data, 2015).head().to_markdown())
```

| id | YEAR | ORIGIN | DEST | UNIQUE_CARRIER_NAME | PASSENGERS |
|---|---|---|---|---|---|
| 445978 | 2015 | LAX | SFO | {'Hawaiian Airlines Inc.', 'Delta Air Lines Inc.', 'SkyWest Airlines Inc.', 'Atlas Air Inc.', 'Asiana Airlines Inc.', 'Compass Airlines', 'Southwest Airlines Co.', 'American Airlines Inc.', 'Western Global', 'Vision Airlines', 'China Airlines Ltd.', 'Korean Air Lines Co. Ltd.', 'Mesa Airlines Inc.', 'Alaska Airlines Inc.', 'ABX Air Inc', 'Aeromexico', 'Kalitta Air LLC', 'Virgin America', 'Nippon Cargo Airlines', 'Swift Air, LLC', 'US Airways Inc.', 'United Air Lines Inc.', 'Tyrolean Jet Service'} | 1.86907e+06 |

```python
plot_time_series(pass_air_data, 'LAX', 'SFO')
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_166_0.png)

在进入本章的下一部分之前，让我们创建一个方法来从passenger_graph中提取特定年份的边，以便我们可以在更细粒度的尺度上更好地分析数据。

```python
def year_network(G, year):
    """ 从MultiGraph中提取特定年份的边。
        边还填充了两个属性，weight和weight_inv，
        其中weight是乘客数量，weight_inv是其倒数。
    """
    year_network = nx.DiGraph()
    for edge in G.edges:
        source, target, edge_year = edge
        if edge_year == year:
            attr = G[source][target][edge_year]
            year_network.add_edge(
                source, target,
                weight=attr['PASSENGERS'],
                weight_inv=1/(attr['PASSENGERS']
                if attr['PASSENGERS'] != 0.0 else 1),
                airlines=attr['UNIQUE_CARRIER_NAME'])
    return year_network
```

```python
pass_2015_network = year_network(passenger_graph, 2015)
```

```python
# 从多有向图中提取了一个有向图
# 节点数 = 机场数
# 边数 = 航线数

print(nx.info(pass_2015_network))
```

```
Name:
Type: DiGraph
Number of nodes: 1258
Number of edges: 25354
Average in degree:  20.1542
Average out degree:  20.1542
```

## 可视化机场

```python
# 加载所有机场的GPS坐标
from nams import load_data as cf
lat_long = cf.load_airports_GPS_data()
lat_long.columns = [
    "CODE4",
    "CODE3",
    "CITY",
    "PROVINCE",
    "COUNTRY",
    "UNKNOWN1",
    "UNKNOWN2",
    "UNKNOWN3",
    "UNKNOWN4",
    "UNKNOWN5",
    "UNKNOWN6",
    "UNKNOWN7",
    "UNKNOWN8",
    "UNKNOWN9",
    "LATITUDE",
    "LONGITUDE"
]
lat_long
```

```python
wanted_nodes = list(pass_2015_network.nodes())
us_airports = lat_long.query("CODE3 in @wanted_nodes").drop_duplicates(subset=["CODE3"]).set_index("CODE3")
us_airports
# us_airports
```

| | CODE4 | CITY | PROVINCE | COUNTRY | UNKNOWN1 | UNKNOWN2 | UNKNOWN3 | UNKNOWN4 | UNKNOWN5 | UNKNOWN6 | UNKNOWN7 | UNKNOWN8 | UNKNOWN9 | LATITUDE | LONGITUDE |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CODE3 | | | | | | | | | | | | | | | |
| ABI | KABI | ABILENE RGNL | ABILENE | USA | 32 | 24 | 40 | N | 99 | 40 | 54 | W | 546 | 32.411 | -99.682 |
| ABQ | KABQ | NaN | ALBUQUERQUE | USA | 0 | 0 | 0 | U | 0 | 0 | 0 | 0 | 0.000 | 0.000 | |
| ACK | KACK | NANTUCKET MEM | NANTUCKET | USA | 41 | 15 | 10 | N | 70 | 3 | 36 | W | 15 | 41.253 | -70.060 |
| ACT | KACT | WACO RGNL | WACO | USA | 31 | 36 | 40 | N | 97 | 13 | 49 | W | 158 | 31.611 | -97.230 |
| ACY | KACY | ATLANTIC CITY INTERNATIONAL | ATLANTIC CITY | USA | 39 | 27 | 27 | N | 74 | 34 | 37 | W | 23 | 39.458 | -74.577 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| BQN | TJBQ | RAFAEL HERNANDEZ | AGUADILLA | PUERTO RICO | 18 | 29 | 41 | N | 67 | 7 | 46 | W | 73 | 18.495 | -67.129 |
| SIG | TJIG | FERNANDO LUIS RIBAS DOMINICCI | SAN JUAN | PUERTO RICO | 18 | 27 | 24 | N | 66 | 5 | 53 | W | 4 | 18.457 | -66.098 |
| MAZ | TJMZ | EUGENIO MARIA DE HOSTOS | MAYAGUEZ | | | | | | | | | | | | |

<td>波多黎各</td> <td>18</td> <td>15</td> <td>20</td> <td>N</td> <td>67</td> <td>8</td> <td>54</td> <td>W</td> <td>9</td> <td>18.256</td> <td>-67.148</td> </tr> <tr> <th>PSE</th> <td>TJPS</td> <td>MERCEDITA</td> <td>PONCE</td> <td>波多黎各</td> <td>18</td> <td>0</td> <td>29</td> <td>N</td> <td>66</td> <td>33</td> <td>46</td> <td>W</td> <td>8</td> <td>18.008</td> <td>-66.563</td> </tr> <tr> <th>SJU</th> <td>TJSJ</td> <td>路易斯·穆尼奥斯·马林国际机场</td> <td>圣胡安</td> <td>波多黎各</td> <td>18</td> <td>26</td> <td>21</td> <td>N</td> <td>66</td> <td>0</td> <td>6</td> <td>W</td> <td>3</td> <td>18.439</td> <td>-66.002</td> </tr> </tbody> </table> <p>363 行 × 15 列</p> </div>

```
# 用经纬度标注图
no_gps = []
for n, d in pass_2015_network.nodes(data=True):
    try:
        pass_2015_network.nodes[n]["longitude"] = us_airports.loc[n, "LONGITUDE"]
        pass_2015_network.nodes[n]["latitude"] = us_airports.loc[n, "LATITUDE"]
        pass_2015_network.nodes[n]["degree"] = pass_2015_network.degree(n)

    # 有些节点没有表示
    except KeyError:
        no_gps.append(n)

# 获取具有GPS坐标的节点子图
has_gps = set(pass_2015_network.nodes()).difference(no_gps)
g = pass_2015_network.subgraph(has_gps)
```

让我们首先只绘制节点，即机场。像关岛、美属维尔京群岛这样的地方也包含在此数据集中，因为它们在此数据集中被视为国内机场。

```
import nxviz as nv
from nxviz import nodes, plots, edges
plt.figure(figsize=(20, 9))
pos = nodes.geo(g, aesthetics_kwargs={"size_scale": 1})
plots.aspect_equal()
plots.despine()
```

```
/home/runner/work/Network-Analysis-Made-Simple/Network-Analysis-Made-Simple/nams_env/lib/python3.8/site-packages/nxviz/__init__.py:18: UserWarning:
nxviz has a new API! Version 0.7.0 onwards, the old class-based API is being
deprecated in favour of a new API focused on advancing a grammar of network
graphics. If your plotting code depends on the old API, please consider
pinning nxviz at version 0.6.3, as the new API will break your old code.

To check out the new API, please head over to the docs at
https://ericmjl.github.io/nxviz/ to learn more. We hope you enjoy using it!

(This deprecation message will go away in version 1.0.)

warnings.warn(
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_170_0.png)

我们也要绘制航线（边）。

```
import nxviz as nv
from nxviz import nodes, plots, edges, annotate
plt.figure(figsize=(20, 9))
pos = nodes.geo(g, color_by="degree", aesthetics_kwargs={"size_scale": 1})
edges.line(g, pos, aesthetics_kwargs={"alpha_scale": 0.1})
annotate.node_colormapping(g, color_by="degree")
plots.aspect_equal()
plots.despine()
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_171_0.png)

在我们进一步讨论之前，让我们先简要讨论一下有向网络和PageRank。

## 有向图与PageRank

下图解释了PageRank算法背后的基本思想。节点的“重要性”取决于指向该节点的入链，即如果一个“重要”节点A指向节点B，它将增加节点B的PageRank分数，并且这是迭代运行的。在给定的图中，尽管节点C只连接到一个节点，但它被认为是“重要”的，因为连接是到节点B，而节点B是一个“重要”节点。

![](img/396e4f5cfe7138e9a6c79ce26da6be09_172_0.png)

来源：维基百科

为了更好地理解这一点，让我们通过一个例子来说明。

```
# 创建一个空的有向图对象
G = nx.DiGraph()
# 添加一条从1到2的边，权重为4
G.add_edge(1, 2, weight=4)
```

```
print(G.edges(data=True))
```

```
[(1, 2, {'weight': 4})]
```

```
# 访问从1到2的边
G[1][2]
```

```
{'weight': 4}
```

当我们尝试访问从2到1的边时会发生什么？

```
G[2][1]
```

```
---------------------------------------------------------------------------
KeyError                                 Traceback (most recent call last)
<ipython-input-137-d6b8db3142ef> in <module>
      1 # Access edge from 2 to 1
----> 2 G[2][1]

~/miniconda3/envs/nams/lib/python3.7/site-packages/networkx/classes/coreviews.py in __getitem__(self, key)
     52 
     53     def __getitem__(self, key):
---> 54         return self._atlas[key]
     55 
     56     def copy(self):

KeyError: 1
```

正如预期的那样，当我们尝试访问从2到1的边时会得到一个错误，因为这是一个有向图。

```
G.add_edges_from([(1, 2), (3, 2),
                  (4, 2), (5, 2),
                  (6, 2), (7, 2)])
# nx.draw_spring(G, with_labels=True)
nv.circos(G, node_aes_kwargs={"size_scale": 0.3})
```

```
<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_174_0.png)

仅通过观察上面的例子，我们就可以得出结论，节点2应该具有最高的PageRank分数，因为所有节点都指向它。
通过计算此图的PageRank可以证实这一点。

```
nx.pagerank(G)
```

```
{1: 0.0826448180198328,
 2: 0.5041310918810031,
 3: 0.0826448180198328,
 4: 0.0826448180198328,
 5: 0.0826448180198328,
 6: 0.0826448180198328,
 7: 0.0826448180198328}
```

当我们添加一条从节点5到节点6的边时会发生什么。

```
G.add_edge(5, 6)
nv.circos(G, node_aes_kwargs={"size_scale": 0.3})
# nx.draw_spring(G, with_labels=True)
```

```
<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_175_0.png)

```
nx.pagerank(G)
```

```
{1: 0.08024854052495894,
 2: 0.4844028780560986,
 3: 0.08024854052495894,
 4: 0.08024854052495894,
 5: 0.08024854052495894,
 6: 0.11435441931910648,
 7: 0.08024854052495894}
```

正如预期的那样，分数发生了一些变化（6的分数增加了），但总体趋势保持不变，节点2仍然领先。

```
G.add_edge(2, 8)
nv.circos(G, node_aes_kwargs={"size_scale": 0.3})
```

```
<AxesSubplot:>
```

![](img/396e4f5cfe7138e9a6c79ce26da6be09_176_0.png)

现在我们添加了一条从2到新节点8的边。由于节点2已经具有较高的PageRank分数，这应该会传递给节点8。让我们看看这能带来多大的差异。

```
nx.pagerank(G)
```

```
{1: 0.05378612718073915,
2: 0.3246687852772877,
3: 0.05378612718073915,
4: 0.05378612718073915,
5: 0.05378612718073915,
6: 0.0766454192258098,
7: 0.05378612718073915,
8: 0.3297551595932067}
```

在这个例子中，节点8现在甚至比节点2更“重要”，尽管节点8只有一个入连接。
让我们回到机场，并利用这些知识来分析网络。

## 机场网络中的重要枢纽

那么，让我们看看这个网络中的重要节点，即这个网络中的重要机场。
我们将使用本书中介绍过的中心性度量，如PageRank、介数中心性和度中心性。
让我们尝试计算`passenger_graph`的PageRank。

机场网络

173

```
nx.pagerank(passenger_graph)
```

```
---------------------------------------------------------------------------
NetworkXNotImplemented            Traceback (most recent call last)
<ipython-input-144-15a6f513bf9b> in <module>
      1 # Let's try to calulate the PageRank measures of this graph.
----> 2 nx.pagerank(passenger_graph)

<decorator-gen-435> in pagerank(G, alpha, personalization, max_iter, tol, nstart, weight, dangling)

~/miniconda3/envs/nams/lib/python3.7/site-packages/networkx/utils/decorators.py in _not_implemented_for(not_implement_for_func, *args, **kwargs)
     78         if match:
     79             msg = 'not implemented for %s type' % ' '.join(graph_types)
---> 80             raise nx.NetworkXNotImplemented(msg)
     81         else:
     82             return not_implement_for_func(*args, **kwargs)

NetworkXNotImplemented: not implemented for multigraph type
```

由于PageRank在NetworkX中没有为多重图定义，我们需要使用我们提取的年度子网络。

```
# 由于pagerank将采用加权度量
# 默认情况下我们传入None以进行
# 无权重网络的计算
PR_2015_scores = nx.pagerank(
    pass_2015_network, weight=None)
```

```
# 让我们检查JFK的PageRank分数
PR_2015_scores['JFK']
```

```
0.0036376572979606586
```

```
# 根据无权重PageRank的前10个机场
top_10_pr = sorted(PR_2015_scores.items(),
                   key=lambda x:x[1],
                   reverse=True)[:10]
```

## 根据无权中介中心性排名的前10个机场
top_10_bc = sorted(
    nx.betweenness_centrality(pass_2015_network,
    weight=None).items(), key=lambda x:x[1],
    reverse=True)[0:10]

## 根据度中心性排名的前10个机场
top_10_dc = sorted(
    nx.degree_centrality(pass_2015_network).items(),
    key=lambda x:x[1], reverse=True)[0:10]

在查看结果之前，请思考一下我们刚刚计算的内容，并尝试猜测哪些机场应该名列前茅，准备好迎接惊喜吧 :D

## PageRank
top_10_pr

[('ANC', 0.010425531156396332),
 ('HPN', 0.008715287139161587),
 ('FAI', 0.007865131822111036),
 ('DFW', 0.007168038232113773),
 ('DEN', 0.006557279519803018),
 ('ATL', 0.006367579588749718),
 ('ORD', 0.006178836107660135),
 ('YIP', 0.005821525504523931),
 ('ADQ', 0.005482597083474197),
 ('MSP', 0.005481962582230961)]

## 中介中心性
top_10_bc

[('ANC', 0.28907458480586606),
 ('FAI', 0.08042857784594384),
 ('SEA', 0.06745549919241699),
 ('HPN', 0.06046810178534726),
 ('ORD', 0.045544143864829294),
 ('ADQ', 0.040170160000905696),
 ('DEN', 0.038543251364241436),
 ('BFI', 0.03811277548952854),
 ('MSP', 0.03774809342340624),
 ('TEB', 0.036229439542316354)]

## 度中心性
top_10_dc

[('ATL', 0.3643595863166269),
 ('ORD', 0.354813046937152),
 ('DFW', 0.3420843277645187),
 ('MSP', 0.3261734287987271),
 ('DEN', 0.31821797931583135),
 ('ANC', 0.3046937151949085),
 ('MEM', 0.29196499602227527),
 ('LAX', 0.2840095465393795),
 ('IAH', 0.28082736674622116),
 ('DTW', 0.27446300715990457)]

度中心性的结果乍一看很有道理，ATL是亚特兰大，ORD是芝加哥，这些无疑是人们在计算机场“重要性”排名时会预期的顶级机场。但当我们查看PageRank和中介中心性时，我们发现了一个意想不到的机场‘ANC’。请思考一下像PageRank和中介中心性这样的度量指标以及它们计算的内容。请注意，目前我们使用的是网络的核心结构，没有使用其他元数据，例如乘客数量。这些计算都是基于无权网络的。

‘ANC’是安克雷奇机场的机场代码，位于阿拉斯加，根据PageRank和中介中心性，它是这个网络中最重要的机场。这难道不奇怪吗？你怎么看？

看起来‘ANC’对于网络的核心结构至关重要，因为它是连接阿拉斯加与美国其他地区的主要机场。这解释了其高中介中心性得分，并且有从其他主要机场飞往‘ANC’的航班，这解释了其高PageRank得分。

相关博客文章：https://toreopsahl.com/2011/08/12/why-anchorage-is-not-that-important-binary-ties-and-sample-selection/

让我们看看加权版本，即考虑飞往这些地方的人数。

# 回顾上一章，我们在计算中介中心性时使用了 weight_inv
sorted(nx.betweenness_centrality(
    pass_2015_network, weight='weight_inv').items(),
    key=lambda x:x[1], reverse=True)[0:10]

[('SEA', 0.4192179843829966),
 ('ATL', 0.3589665389741017),
 ('ANC', 0.32425767084369994),
 ('LAX', 0.2668567170342895),
 ('ORD', 0.10008664852621497),
 ('DEN', 0.0964658422388763),
 ('MSP', 0.09300021788810685),
 ('DFW', 0.0926644126226465),
 ('FAI', 0.08824779747216016),
 ('BOS', 0.08259764427486331)]

sorted(nx.pagerank(
    pass_2015_network, weight='weight').items(),
    key=lambda x:x[1], reverse=True)[0:10]

[('ATL', 0.037535963029303135),
 ('ORD', 0.028329766122739346),
 ('SEA', 0.028274564067008245),
 ('ANC', 0.027127866647567035),
 ('DFW', 0.02570050418889442),
 ('DEN', 0.025260024346433315),
 ('LAX', 0.02394043498608451),
 ('PHX', 0.018373176636420224),
 ('CLT', 0.01780703930063076),
 ('LAS', 0.017649683141049966)]

当我们根据乘客数量进行调整后，我们看到“重要性”排名发生了变化，现在看起来更合理一些。根据加权PageRank，亚特兰大、芝加哥、西雅图位列前三，而安克雷奇现在排名第四。

为了更全面地了解这一点，我们应该使用更多关于航线的元数据进行分析，而不仅仅是乘客数量。

# 这个网络的可达性如何？

假设你是一家航空公司的数据科学主管，你的工作是使你的航空公司网络尽可能“连通”。

为了将这个问题转化为网络科学，我们计算这个网络的平均最短路径长度，它能让我们了解平均需要在网络中跳转多少次才能从一个机场到达网络中的任何其他机场。

我们可以使用内置的networkx方法 `average_shortest_path_length` 来查找网络的平均最短路径长度。

nx.average_shortest_path_length(pass_2015_network)

---------------------------------------------------------------------------
NetworkXError                             Traceback (most recent call last)
<ipython-input-157-acfe9bf3572a> in <module>
----> 1 nx.average_shortest_path_length(pass_2015_network)

~/miniconda3/envs/nams/lib/python3.7/site-packages/networkx/algorithms/shortest_path/generic.py in average_shortest_path_length(G, weight, method)
    401     # Shortest path length is undefined if the graph is disconnected.
    402     if G.is_directed() and not nx.is_weakly_connected(G):
--> 403         raise nx.NetworkXError("Graph is not weakly connected.")
    404     if not G.is_directed() and not nx.is_connected(G):
    405         raise nx.NetworkXError("Graph is not connected.")

NetworkXError: Graph is not weakly connected.

等等，什么？这个网络不是“连通的”（暂时忽略“弱”这个术语）。这似乎很奇怪。这意味着存在一些节点无法从另一组节点到达，这在交通网络中尤其不是好消息。

让我们看看这些无法到达的偏远机场。

components = list(
    nx.weakly_connected_components(
    pass_2015_network))

# 网络中有3个弱连通分量。
for c in components:
    print(len(c))

1255
2
1

# 让我们分别看看包含2个和1个机场的分量。
print(components[1])
print(components[2])

{'SSB', 'SPB'}
{'AIK'}

机场‘SSB’和‘SPB’是水上飞机机场的代码，它们之间有航班，因此它们与更大的机场网络不连通是有道理的。

这个机场更奇怪，因为它自成一个分量，即有一个从AIK到AIK的航班。经过进一步调查，这似乎只是这个数据集中的一个异常值。

AIK_DEST_2015 = pass_air_data[
    (pass_air_data['YEAR'] == 2015) &
    (pass_air_data['DEST'] == 'AIK')]
print(AIK_DEST_2015.head().to_markdown())

| id | YEAR | ORIGIN | DEST | UNIQUE_CARRIER_NAME | PASSENGERS |
|---|---|---|---|---|---|
| 433338 | 2015 | AIK | AIK | {'Wright Air Service'} | 0 |

# 让我们把它们移除，我们不喜欢它们
pass_2015_network.remove_nodes_from(
    ['SPB', 'SSB', 'AIK'])

# 我们的网络现在是弱连通的
nx.is_weakly_connected(pass_2015_network)

True

# 它不是强连通的
nx.is_strongly_connected(pass_2015_network)

False

# 强连通图与弱连通图。

让我们通过一个例子来理解弱连通和强连通有向图。

# 注意：强连通和弱连通的概念仅适用于有向图。
G = nx.DiGraph()

# 让我们创建一个循环有向图，1 -> 2 -> 3 -> 1
G.add_edge(1, 2)
G.add_edge(2, 3)
G.add_edge(3, 1)
nx.draw(G, with_labels=True)

在上面的例子中，无论我们从哪里开始遍历网络，我们都可以到达任何节点，如果我们从2开始，我们可以通过3到达1。在这个网络中，每个节点都可以从其他节点“到达”，即网络是强连通的。

nx.is_strongly_connected(G)

True

# 让我们添加一个新的连接
G.add_edge(3, 4)
nx.draw(G, with_labels=True)

从上面的例子可以明显看出，我们*不能*遍历整个网络图。如果我们从节点4开始，我们就会被困在该节点，没有任何方法可以离开节点4。这是假设我们严格遵循边的方向。在这种情况下，网络不是强连通的，但如果我们观察结构并假设边的方向无关紧要，那么即使我们从节点4开始，我们也可以到达网络中的任何其他节点。

在有向网络的无向副本是连通的情况下，我们称该有向网络为弱连通。

## 练习

如何降低该网络的平均最短路径长度？
思考一种有效的方法来添加新边，以降低平均最短路径长度。让我们看看能否想出一个好办法。
规则很简单：
- 你不能添加超过当前边数2%的新边（约500条边）

```python
from nams.solutions.airport import add_opinated_edges
```

```python
new_routes_network = add_opinated_edges(pass_2015_strong)
```

```python
nx.average_shortest_path_length(new_routes_network)
```

```
3.0888508809747615
```

通过使用一种启发式方法，我们成功降低了网络的平均最短路径长度。请查看下面的解决方案，以理解该启发式方法背后的思想，也请尝试提出你自己的启发式方法。

## 我们能找到特定航空公司的可达性吗？

让我们看看如何利用航空公司元数据来计算特定航空公司的可达性。

```python
# 我们可以通过边属性 airlines 获取运营该航线的航空公司
pass_2015_network['JFK']['SFO']
```

```
{'weight': 1179941.0,
 'weight_inv': 8.4750000211875e-07,
 'airlines': "{'Delta Air Lines Inc.', 'Virgin America', 'American Airlines Inc.', '\n Sun Country Airlines d/b/a MN Airlines', 'JetBlue Airways', 'Vision Airlines', 'Unit\n ed Air Lines Inc.'}"}
```

```python
# 一个从边属性中提取航空公司名称的辅助函数
def str_to_list(a):
    return a[1:-1].split(', ')
```

```python
for origin, dest in pass_2015_network.edges():
    pass_2015_network[origin][dest]['airlines_list'] = str_to_list(
        (pass_2015_network[origin][dest]['airlines']))
```

让我们从机场网络中提取美联航的网络。

```python
united_network = nx.DiGraph()
for origin, dest in pass_2015_network.edges():
    if "'United Air Lines Inc.'" in pass_2015_network[origin][dest]['airlines_list']:
        united_network.add_edge(
            origin, dest,
            weight=pass_2015_network[origin][dest]['weight'])
```

```python
# 节点数量 -> 机场数量
# 边数量 -> 航线数量
print(nx.info(united_network))
```

```
Name: 
Type: DiGraph
Number of nodes: 194
Number of edges: 1894
Average in degree:   9.7629
Average out degree:  9.7629
```

```python
# 让我们根据 PageRank 找出美联航的枢纽机场
sorted(nx.pagerank(
    united_network, weight='weight').items(),
        key=lambda x:x[1], reverse=True)[0:5]
```

```
[('ORD', 0.08385772266571424),
 ('DEN', 0.06816244850418422),
 ('LAX', 0.053065234147240105),
 ('IAH', 0.044410609028379185),
 ('SFO', 0.04326197030283029)]
```

```python
# 让我们根据度中心性找出美联航的枢纽机场
sorted(nx.degree_centrality(
    united_network).items(),
        key=lambda x:x[1], reverse=True)[0:5]
```

```
[('ORD', 1.0),
 ('IAH', 0.9274611398963731),
 ('DEN', 0.8756476683937824),
 ('EWR', 0.8134715025906736),
 ('SFO', 0.6839378238341969)]
```

## 解决方案

以下是上述练习的解决方案。

```python
from nams.solutions import airport
import inspect

print(inspect.getsource(airport))
```

```python
import networkx as nx
import pandas as pd

def busiest_route(pass_air_data, year):
    return pass_air_data[
        pass_air_data.groupby(["YEAR"])["PASSENGERS"].transform(max)
        == pass_air_data["PASSENGERS"]
    ].query(f"YEAR == {year}")

def plot_time_series(pass_air_data, origin, dest):
    pass_air_data.query(f"ORIGIN == '{origin}' and DEST == '{dest}'").plot(
        "YEAR", "PASSENGERS"
    )

def add_opinated_edges(G):
    G = nx.DiGraph(G)
    sort_degree = sorted(
        nx.degree_centrality(G).items(), key=lambda x: x[1], reverse=True
    )
    top_count = 0
    for n, v in sort_degree:
        count = 0
        for node, val in sort_degree:
            if node != n:
                if node not in G._adj[n]:
                    G.add_edge(n, node)
                    count += 1
                    if count == 25:
                        break
        top_count += 1
        if top_count == 20:
            break
    return G
```