# 数据分析师和科学家的 Python


![](img/cover00786.jpeg)

# 献词

谨以此书献给我的父亲 Shree. B. B. Roy 和母亲 Smt. H. Roy。


# 引言

我对学习 Python 脚本的兴趣面临着一个挑战性的问题——“我该从哪里开始？”。我浏览了无数的在线视频和培训材料，但收效甚微。在我同意支付一笔合理的费用后，一个知名电子学习平台的培训课程让我获得了 Python 脚本的入门知识。学习基本的 Python 命令是一回事，而将它们应用于实际问题则是另一回事。

许多个月来，“哪些 Python 命令在解决实际问题中很重要？”这个问题一直困扰着我。它让我度过了几个不眠之夜，并疯狂地从海量的在线信息中寻找一份简洁的 Python 命令列表。

我设计机器学习模型、通过统计假设进行根本原因分析以及作为数据科学家提供咨询的实践经验，帮助我学习了最关键的 Python 命令。



本书的诞生源于我在掌握和应用 Python 脚本解决众多挑战性任务过程中的思考。本书简洁地列出了核心命令、数据可视化技术以及统计学知识。我已为数据分析师和数据科学家的日常活动精心安排了本书内容。本书旨在为那些希望深入机器学习和数据分析广阔领域的人提供一个快速入门平台。此外，本书也将成为该领域从业者快速参考的工具。

怀着帮助初学者和实践者的希望，并默默祈祷善意，我将引导你通过简单的步骤精通 Python。

让我们一起投入并享受这段 Python 世界的旅程。

谢谢，

Kousik

# 1 我们的第一个 Python 程序

![带有音符的萨克斯管](img/image00681.jpeg)

![音符](img/image00682.jpeg)

在第一章中，我们将学习

*   编写 Python 脚本的编辑器，

*   加载文件进行处理的方法，

*   描述性统计与直方图，以及

*   常用的 Python 运算符。

我们可以在在线编辑器（如 Google Collab）或任何其他编辑器中编写 Python 脚本。我们将在此使用 Google Collab，因为它是开始编写 Python 脚本最快捷的选择。作为参考，我们提到了两种编辑 Python 脚本的选项。

## 1.1 Python 编辑器

### 1.1.1 Google Collab

让我们按照以下步骤使用 Google 账户登录 Google Collab。

1.  登录 [`research.google.com/colaboratory/`](https://research.google.com/colaboratory/)。

2.  使用你的 Google 账户凭证登录。

3.  使用选项“文件 > 新建笔记本”创建一个新笔记本。

![](img/image00683.jpeg)

4.  新笔记本如下所示

![](img/image00684.jpeg)

5.  使用选项“文件 > 重命名”将脚本名称更改为‘python_1.ipynb’。

6.  输入以下代码片段。

`x=[1,2,4,6,8,10,12,14,16]` 将一个值列表赋给变量 `x`。

`print(len(x))` 打印 `x` 的长度。

`print(max(x))` 打印列表 `x` 的最大值。

`print(min(x))` 打印列表 `x` 的最小值。

`print(sum(x))` 打印列表 `x` 中所有值的总和。

7.  按‘ctrl+Enter’或‘运行时 > 运行聚焦单元格’来运行脚本。我们也可以通过点击‘>’（单元格左侧）来运行此脚本。下一个单元格显示了上述脚本的输出。

```
9
16
1
73
```

8.  整个笔记本将如下所示

![](img/image00685.jpeg)

这是我们的第一个 Python 脚本。

### 1.1.2 Python IDE

本书的所有练习都将使用 Google Collab 中的笔记本。然而，为了完整性，我们将简要介绍‘PyCharm 编辑器’。PyCharm 是用于 Python 脚本的流行 IDE。[`www.jetbrains.com/pycharm/`](https://www.jetbrains.com/pycharm/) 中提到的步骤可帮助我们在台式机或笔记本电脑上安装‘PyCharm 编辑器’。

‘PyCharm 编辑器’中的一个 Python 脚本示例如下。

![](img/image00686.jpeg)

## 1.2 加载数据进行分析

### 1.2.1 加载.csv 文件

| 使用选项“文件 > 上传”将文件从本地文件夹上传到 Google Collab 的文件夹。 | ![](img/image00687.jpeg)![](img/image00688.jpeg) |
| --- | --- |
| 在本练习中，我们已将文件‘iris.csv’ [1] 上传到 Google Collab。 | ![](img/image00689.jpeg) |

以下步骤和命令将此文件加载到 Python Notebook 或 Python 工作区。

1.  使用‘+代码’选项输入一个新单元格。

2.  将‘iris.csv’文件加载到 Python Notebook。

```python
import csv    # 导入包 'csv'

with open('iris.csv', newline='') as f:
    # 这里 'f' 是指向文件的指针。
    reader = csv.reader(f)   
    # 读取文件 'f' 的所有行（行）。
    # 将每一行作为 'reader' 变量中的一个元素。
    for row in reader: # 一次取一行（行）。
        print(row) # 逐行打印。
```

```
['sepal.length', 'sepal.width', 'petal.length', 'petal.width', 'variety']
['5.1', '3.5', '1.4', '0.2', 'Setosa']
['4.9', '3.0', '1.4', '0.2', 'Setosa']
['4.7', '3.2', '1.3', '0.2', 'Setosa']
```

![](img/image00690.jpeg)

```
['4.6', '3.1', '1.5', '0.2', 'Setosa']
['5.0', '3.6', '1.4', '0.2', 'Setosa']
['5.4', '3.9', '1.7', '0.4', 'Setosa']
['4.6', '3.4', '1.4', '0.3', 'Setosa']
['5.0', '3.4', '1.5', '0.2', 'Setosa']
['4.4', '2.9', '1.4', '0.2', 'Setosa']
['4.9', '3.1', '1.5', '0.1', 'Setosa']
['5.4', '3.7', '1.5', '0.2', 'Setosa']
['4.8', '3.4', '1.6', '0.2', 'Setosa']
['4.8', '3.0', '1.4', '0.1', 'Setosa']
.
.
.
```

### 1.2.2 加载内置数据集

Python 有用于学习目的的内置数据集。我们可以加载这些数据集进行分析。

```python
pip install pydataset # 安装包 'pydataset'。
```

```python
from pydataset import data
# 从 'pydataset' 导入子包 'data'。
```

```python
data()
# 显示 'pydataset' 中可用的数据框列表。
```

```
dataset_id    title
0    AirPassengers    Monthly Airline Passenger Numbers
1    BJsales    Sales Data with Leading Indicator
2    BOD    Biochemical Oxygen Demand
3    Formaldehyde    Determination of Formaldehyde
4    HairEyeColor    Hair and Eye Color of Students
.........
752    VerbAgg    Verbal Aggression item responses
753    cake    Breakage Angle of Chocolate Cakes
754    cbpp    Contagious bovine pleuropneumonia
755    grouseticks    Data on red grouse ticks
756    sleepstudy    Reaction times in a sleep deprivation
```

```python
df = data('iris') # 加载 'iris' 数据。
```

```python
df # 显示数据框 df 的记录。
```

```
   Sepal.Length  Sepal.Width  Petal.Length  Petal.Width    Species
1          5.1          3.5          1.4          0.2     setosa
2          4.9          3.0          1.4          0.2     setosa
3          4.7          3.2          1.3          0.2     setosa
4          4.6          3.1          1.5          0.2     setosa
5          5.0          3.6          1.4          0.2     setosa
6          5.4          3.9          1.7          0.4     setosa
7          4.6          3.4          1.4          0.3     setosa
8          5.0          3.4          1.5          0.2     setosa
9          4.4          2.9          1.4          0.2     setosa
10         4.9          3.1          1.5          0.1     setosa
...
...
...
148        6.5          3.0          5.2          2.0  virginica
149        6.2          3.4          5.4          2.3  virginica
150        5.9          3.0          5.1          1.8  virginica
```

我们也可以从示例数据集列表中加载其他数据集。例如，我们可以如下加载‘AirPassengers’数据集。

```python
df = data('AirPassengers')
# 将 'airpassengers' 数据加载到数据框 'df'。
```

```python
df # 显示数据框 df 的记录。
```

```
![](img/image00691.jpeg)
    time  AirPassengers
1  1949.000000           112
2  1949.083333           118
3  1949.166667           132
4  1949.250000           129
5  1949.333333           121
6  1949.416667           135
7  1949.500000           148
8  1949.583333           148
9  1949.666667           136
10 1949.750000           119
...
...
...
123 1959.166667           406
124 1959.250000           396
```

## 1.3 描述性统计

以下脚本显示‘iris’数据集的描述性统计。

```python
df = data(iris) # 加载 'iris' 数据集。
```

```python
df.describe() # 生成 'iris' 数据集的描述性统计。
```

```
       Sepal.Length  Sepal.Width  Petal.Length  Petal.Width
count   150.000000   150.000000   150.000000   150.000000
mean      5.843333     3.057333     3.758000     1.199333
std       0.828066     0.435866     1.765298     0.762238
min       4.300000     2.000000     1.000000     0.100000
25%       5.100000     2.800000     1.600000     0.300000
50%       5.800000     3.000000     4.350000     1.300000
75%       6.400000     3.300000     5.100000     1.800000
max       7.900000     4.400000     6.900000     2.500000
```

默认情况下，这些示例数据是 Pandas 数据框对象。

```python
type(df) # 显示变量 df 的类型。
```

```
pandas.core.frame.DataFrame
```

## 1.4 直方图

在绘制数据的直方图之前，让我们先理解‘pandas’数据框的基本概念。

所有数据分析活动都需要将数据保持为表格格式。Pandas 的方法加载具有格式的输入文件 - ‘.csv’（逗号分隔文件）、XLS、记事本和 SQL 表。无论数据源如何，数据都需要以表格格式进行数据转换和分析。

‘pandas’包帮助我们以表格格式存储和处理数据。它有助于轻松存储、转换和可视化绘制数据。本段提到了 Pandas 的一些基本命令；关于 Pandas 的详细讨论将在后续章节中进行。

导入‘pandas’包并将其命名为‘pd’。

```python
import pandas as pd # 将 'pandas' 包导入为 'pd'。
```




要使用某个包中的函数（例如 `read_csv()`），我们需要将脚本写成 `pandas.read_csv()` 的形式。这里 `pandas` 是包名，`read_csv()` 是其函数。为了减少输入量，我们可以用别名 `pd` 加载 `pandas` 包。现在我们可以将脚本写成 `pd.read_csv()`。

## 将 .csv 文件读入 `pandas` 数据框

`I[2] df = pd.read_csv(iris.csv)`

*   从 `iris.csv` 文件中加载 `iris` 数据。

我们将此文件 `iris.csv` 保存在本地工作文件夹中。

上述脚本已将 `iris.csv` 文件加载为表格格式的数据框 `df`。我们将其称为 `pandas` 数据框。

`I[3] df.head()` 显示数据框的前 5 行。

`O[3]`

```
sepal.length sepal.width petal.length petal.width variety
05.13.5 1.4    0.2 Setosa
14.93.0 1.4    0.2 Setosa
24.73.2 1.3    0.2 Setosa
34.63.1 1.5    0.2 Setosa
45.03.6 1.4    0.2 Setosa
```

列名 `variety` 和 `Species` 指的是同一个特征——列名会根据输入数据集的不同而变化。我们上传的 `iris.csv` 文件最后一列是 `variety`，因此该列的标题是 `variety`。

## 绘制直方图

`I[4] df['sepal.length'].hist()`

*   绘制 `sepal.length` 的直方图。

`O[4]`

![](img/image00692.jpeg)

## 1.5 基本 Python 运算符

运算符：加法 (`+`)、减法 (`-`)、乘法 (`*`) 和指数 (`**`) 与其他高级编程语言相同。

以下是一些常用运算符。

| 运算 | Python 运算符 | 描述 |
| --- | --- | --- |
| 取模 | `%` | 求除法的余数，即 `10/4 = 2`，`9/2 = 1`。 |
| 整数除法 | `//` | 仅获取除法的整数部分，不包含小数值。即 `9//2 = 4`，`12//7 = 1`。 |
| 等于 | `==` | 比较两个变量是否相等。 |
| 不等于 | `!=` | 检查两个变量是否不同。 |
| 小于 | `<` | 检查第一个变量是否小于第二个变量。 |
| 小于等于 | `<=` | 检查第一个变量是否小于或等于第二个变量。 |
| 大于 | `>` | 检查第一个变量是否大于第二个变量。 |
| 大于等于 | `>=` | 检查第一个变量是否大于或等于第二个变量。 |

示例：

`I[1] A = 10` 将值 10 赋给变量 `A`。

`I[2] B = 20` 将值 20 赋给变量 `B`。

`I[3] A == B`

*   检查（逻辑比较）`A` 的值是否等于 `B` 的值。

`O[3] False` `A` 的值与 `B` 的值不同。

`I[4] A!=B` 检查 `A` 的值是否与 `B` 不同。

`O[4] True` `A` 的值与 `B` 不同。这是正确的。

## 赋值运算符

赋值运算符包括等于 (`=`)、加并赋值 (`+=`)、减并赋值 (`-=`) 和乘并赋值 (`*=`)。

`I[1] A = 10` 将值 10 赋给变量 `A`。

`I[2] B = 20` 将值 20 赋给变量 `B`。

`I[3] C = B` 将 `B` 的值赋给变量 `C`。

`I[4] C` 显示 `C` 的值。

`O[4] 20` `C` 的值是 20。

`I[5] C += 5` 通过方程 `C = C+5` 计算 `C`。

`I[6] C` 显示 `C` 的值。

`O[6] 25` 显示 `C` 更新后的值为 25。

## 逻辑运算符

逻辑比较运算符包括 AND (`&`)、OR (`|`) 和 NOT (`!`)。

`I[7] (A == 20 ) & (B == 10)`

*   检查 `A` 是否等于 20 且 `B` 是否等于 10。

`O[7] False` 此条件为假。

`I[8] (A == 20 ) | (B == 20)`

*   检查 `A` 是否等于 20，或 `B` 是否等于 20。

`O[8] True` 此条件为真。

`I[9] (A!=20)` 检查 `A` 是否与 20 不同。

`O[9] True` 此条件为真。

## 成员运算符

成员运算符是 `in` 和 `not in`。

`I[10] A=(1,2,3,4)` 将 `A` 声明为一个元组/向量。

`I[11] 2 in A` 检查值 2 是否存在于 `A` 中。

`O[11] True` 这是真的，因为 2 存在于 `A` 中。

`I[12] 5 in A` 检查值 5 是否存在于 `A` 中。

`O[12] False` 这是假的，因为 5 不存在于 `A` 中。

`I[13] 5 not in A` 检查值 5 是否 `not in` `A` 中。

`O[13] True` 这是真的，因为 5 不存在于 `A` 中。

`I[14] 4 not in A` 检查值 4 是否 `not in` `A` 中。

`O[14] False` 这是假的，因为 4 存在于 `A` 中。

## 1.6 Python 中一切都是对象

Python 将变量定义为特定类的对象。Python 的对象具有与之关联的方法和属性。下面的示例展示了 `tuple` 类变量的方法和属性。

`I[1] A=(1,2,3,4,5,5,5,6)`

*   将一个数值元组赋给对象 `A`。

*   我们也可以将此变量称为数值元素的向量。

*   `线性代数` 将数值变量列表称为 `向量`。机器学习算法使用此术语。

`I[2] dir(A)` 显示 `A` 的所有方法和属性。

`O[2]`

```
['__add__',
'__class__',
'__contains__',
'__delattr__',
'__dir__',
'__doc__',
'__eq__',
'__format__',
'__ge__',
'__getattribute__',
'__getitem__',
'__getnewargs__',
'__gt__',
'__hash__',
'__init__',
'__init_subclass__',
'__iter__',
'__le__',
'__len__',
'__lt__',
'__mul__',
'__ne__',
'__new__',
'__reduce__',
'__reduce_ex__',
'__repr__',
'__rmul__',
'__setattr__',
'__sizeof__',
'__str__',
'__subclasshook__',
'count',
'index']
```

通过使用 `dir()` 函数，我们可以查看 `A` 的属性和方法。我们可以如下使用其中任何属性或方法。

`I[3] A.__len__()` 调用 `A` 的方法 `__len__()`。

`O[3] 8` 显示 `A` 的元素数量。

`I[4] A.count(5)` 统计 `5` 在 `A` 中出现的次数。

`O[4] 3` 显示 `5` 在 `A` 中出现的次数。

`I[5] A.index(6)` 调用 `A` 的 `index()` 方法。

`O[5] 7`

*   显示 `6` 在 `A` 中的索引。注意，Python 中的索引从 0 开始，即第一个元素的索引是 0。

## 1.7 总结

在本入门章节中，我们学习了以下要点：

1.  设置 Google Collab 以练习 Python 脚本，
2.  了解 `Pycharm` 作为 Python IDE（我们可能用它来编写 Python 脚本），
3.  从本地文件夹加载 .csv 文件，
4.  从内置 Python 包加载示例数据，
5.  用于描述性统计和直方图的 Python 脚本，
6.  基本 Python 运算符，以及
7.  从单个对象访问方法和属性的方式。

## 1.8 术语或命令回顾

| 序号 | 术语 | 简要描述 |
| --- | --- | --- |
| 1 | `.ipynb` | 交互式 Python notebook 文件的扩展名。 |
| 2 | `print()` | 打印对象（变量）的值。 |
| 3 | `len()` | 获取 Python 对象的长度（元素数量）。 |
| 4 | `max()` | 获取 Python 对象中的最大值。 |
| 5 | `min()` | 获取 Python 对象中的最小值。 |
| 6 | `sum()` | 对 Python 对象的所有值求和。 |
| 7 | `Pycharm` | 一个 Python 开发编辑器（IDE）。 |
| 8 | `.csv` | 逗号分隔文件的扩展名。 |
| 9 | `csv` | 用于读取 csv 文件的 Python 包。 |
| 10 | `import` | 将 Python 包导入到工作环境中。 |
| 11 | `with` | 定义一个文件指针以读写文件。 |
| 12 | `reader()` | 将输入文件的每条记录读入一个列表。 |
| 13 | `open()` | 打开一个文件以进行读取或写入。 |
| 14 | `pip` | Python 的包管理器。它有助于安装 Python 包。 |
| 15 | `pydataset` | 用于示例数据集的包。 |
| 16 | `describe()` | 显示数据框的描述性统计信息。 |
| 17 | `type()` | 显示 Python 对象的类型或类。 |
| 18 | `pandas` | 用于处理格式化表格数据（`pandas`）的包。 |
| 19 | `read_csv()` | Pandas 命令，用于将 .csv 文件读入 `pandas` 数据框。 |
| 20 | `head()` | 显示前 5 行（记录）。 |
| 21 | `hist()` | 绘制 `pandas` 数据框的直方图。 |
| 22 | `in` | 从元素列表中逐个选择元素。同时，它检查元素是否存在于 Python 对象中。 |
| 23 | `dir()` | 显示变量（Python 对象）的属性和方法。 |

## 1.9 问题

1.  3 个常用的 Python IDE 是什么？
2.  哪个 Python 函数显示方法和属性的列表？
3.  哪个 Python 运算符仅从除法运算中返回整数值？
4.  本章提到了哪些 Python 包？
5.  找出以下脚本的输出
    1.  如果 `A = 35`；`B=27`；`C=10`
        1.  `A/B`
        2.  `C +=A`；`print (C)`
        3.  `A//B`
        4.  `A%B`
    2.  如果 `A = 25`；`B = 30`
        1.  `A == B`




## 1.10 下一步是什么？

在下一章中，我们将学习核心的 Python 数据结构、数据类型和程序流程控制。这些是 Python 脚本的基石。我们很期待学习它们。

# 2 Python 数据与程序控制

![一辆自行车](img/image00693.jpeg)

理解数据类型和程序控制对于成为一名成功的 Python 程序员至关重要。Python 拥有程序流程控制、循环和中断命令。本章将详细讨论它们。

在本章中，我们将学习：

*   数据类型和数据结构（列表、字典、数组等），以及

*   程序控制（循环、if-else、while 等）。

## 2.1 数据类型

下图展示了 Python 中不同的数据类型。

![](img/image00694.jpeg)

## 2.2 数据结构

### 2.2.1 列表

定义一个列表

`I[1] a=[1,2,3,4,'x','y']` 定义了一个包含 6 个元素的列表 `a`。

`I[2] print(a)` 显示 `a` 的元素。

`O[2] [1, 2, 3, 4, 'x', 'y']`

`I[3] dir(a)` 显示列表的属性和方法。

`O[3]`

```
['__add__',
'__class__',
'__contains__',
'__delattr__',
'__delitem__',
'__dir__',
'__doc__',
'__eq__',
'__format__',
'__ge__',
'__getattribute__',
'__getitem__',
'__gt__',
'__hash__',
'__iadd__',
'__imul__',
'__init__',
'__init_subclass__',
'__iter__',
'__le__',
'__len__',
'__lt__',
'__mul__',
'__ne__',
'__new__',
'__reduce__',
'__reduce_ex__',
'__repr__',
'__reversed__',
'__rmul__',
'__setattr__',
'__setitem__',
'__sizeof__',
'__str__',
'__subclasshook__',
'append',
'clear',
'copy',
'count',
'extend',
'index',
'insert',
'pop',
'remove',
'reverse',
'sort']
```

从列表中选择元素

从列表中选择元素或引用其元素时，我们需要理解列表的索引是从‘0’开始的。以下练习展示了选择列表元素的各种选项。

选择单个元素

`I[1] a[4]` 选择索引为 4 的元素。

`O[1] ‘x’` 显示列表 `a` 中第 5 个位置的元素。

选择索引范围内的元素

`I[2] a[1:4]` 选择从索引 1 到 (4-1)=3 的元素。

`O[2] [2, 3, 4]` 元素 2 的索引是 1，元素 4 的索引是 3。

选择从开头到某个索引的元素

`I[3] a[:4]` 选择从开头到索引 3 的元素。

`O[3] [1, 2, 3, 4]` 元素 1 的索引是 0，元素 4 的索引是 3。

选择从某个索引到列表末尾的元素

`I[4] a[4:]`

‘到索引’存在，但‘从索引’缺失。‘从索引’的缺失指的是列表的最后一个索引。

`O[4] ['x', 'y']` x 的索引是 4，y 的索引是 5（最后一个索引）。

跳过元素

通过跳过 1 个元素，选择从开头到索引 3 的元素，即从索引‘0’开始选择交替的元素。

`I[5] a[:4:1]`

`O[5] [1, 3]`

`I[6] a[-1]` 选择最后一个元素。‘-1’指的是最后一个元素。

`O[6] ’y’`

从开头到结尾选择每第 3 个元素，即在选择时跳过 2 个元素。

`I[7] a[::3]`

`O[7] [1, 4]`

从最后一个元素开始选择元素。

从最后一个索引到第 3 个索引选择元素，从最后一个元素开始反向计数。最后一个元素的索引是 -1。倒数第二个元素的索引是 -2，倒数第三个元素的索引是 -3。

`I[8] a[-1:-4:-1]`

`O[8] ['y', 'x', 4]`

`I[9] a[-1:-5:-1]`

`O[9] ['y', 'x', 4, 3]`

选择所有元素

`I[10] a[:]` 选择列表的所有元素。

`O[10] [1, 2, 3, 4, 'x', 'y']`

列表的常用操作。

`I[1] len(a)`

*   这是应用于列表 `a` 的 Python 基本函数。

`O[1] 6` 显示 `a` 的记录数。

`I[2] a.__len__()` 这是 `list` 类内部的一个方法。

`O[2] 6` 显示 `a` 的记录数。

`I[3] a.index(‘x’)` 在列表 `a` 中查找‘x’。

`O[3] 4` 显示元素 x 在 `a` 中的索引。

`I[4] a.count(‘x’)` 元素 x 在 `a` 中的出现次数。

`O[4] 1` 显示元素 x 在 `a` 中的出现次数。

`I[5] a.append(‘x’);print(a)`

*   将‘x’追加到 `a` 并显示 `a` 的所有元素。

*   分号‘;’分隔写在单行中的两个命令。

`O[5] [1, 2, 3, 4, 'x', 'y', 'x', 'x']`

`I[6] a.insert(3,’z’);print (a)`

*   在索引 3 处插入‘z’并显示 `a` 的所有元素。

*   这里，索引 3 指的是从列表开头算起的第 4 个位置。

`O[6] [1, 2, 3, 'z', 4, 'x', 'y', 'x', 'x']`

从列表中移除元素‘z’。

`I[7] a.remove(‘z’)`

`O[7] [1, 2, 3, 4, 'x', 'y', 'x', 'x']` ‘z’已从列表 `a` 中移除。

简单地在命令行中写一个 Python 变量会显示其元素。

列表 `a` 显示了元素‘z’，尽管我们在上一步中已经移除了它。这是因为 `remove()` 方法不是“原地”操作。“原地”操作直接将更改应用于对象。

在这个练习中，我们需要将其赋值给一个变量以获取更新后的对象。由于我们没有将 `remove` 操作的更新结果赋值给 `a` 本身，原始列表 `a` 保持不变。

`I[8] a`

`O[8] [1, 2, 3, 'z', 4, 'x', 'y', 'x', 'x']`

`I[9] a.reverse()`

这是一个原地操作；它显示空输出。然而，它已将其元素按相反顺序更新。我们需要单独查看它，如下所示。

`I[10] a`

`O[10] ['x', 'x', 'y', 'x', 4, 'z', 3, 2, 1]`

一个包含所有数值元素的列表使用 `sort()` 方法按特定顺序排列其元素。默认情况下，`sort()` 按升序排列元素。在下面的练习中，我们可以观察到对列表 `b` 应用 `sort()` 方法的结果。

`I[11] b=[1,2,6,9,6,7,3,1];print(b)`

`O[11] [1, 2, 6, 9, 6, 7, 3, 1]`

`I[12] b.sort()`

`O[12] [1, 1, 2, 3, 6, 6, 7, 9]`

对象引用

当一个现有变量 `b` 初始化一个新变量 `b_new` 时，变量 `b_new` 指向相同的内存位置。`b_new` 值的任何更改都会反映在现有变量 `b` 上。

为避免这种情况，

*   我们需要使用 `copy()` 函数，或者

*   使用索引 `[:]` 将所有元素移动到新变量。

![带有躺椅、遮阳伞和棕榈树的海滩](img/image00695.jpeg)

`I[1] b_new = b; print(b_new)`

*   两个命令在一行中。

`O[1]  [1, 1, 2, 3, 6, 6, 7, 9]`

`I[2] print(b)` 显示对象 `b` 的所有元素。

`O[2] [1, 1, 2, 3, 6, 6, 7, 9]`

`I[3] b_new[1] = 5` 将索引‘1’处的元素更改为 5。

`I[4] b_new`

`O[4] [1, 5, 2, 3, 6, 6, 7, 9]` 索引‘1’的值已更改为 5。

`I[5] print(b)`

*   检查此更改是否反映到原始变量 `b`。

`O[5] [1, 5, 2, 3, 6, 6, 7, 9]` b 在索引 1 处的值也已更改。

这种默认的变量复制方法与其他编程语言（即 C、C++、Java 等）不同。为避免 Python 中的这种情况，我们需要将现有变量的所有元素单独复制到新变量，或者在单独的内存位置定义一个新变量。

`I[1] b_new_again = b[:]` 索引 `[:]` 选择 `b` 的所有元素。

`I[2] print(b_new_again)` 显示所有元素。

`O[2] [1, 5, 2, 3, 6, 6, 7, 9]`

`I[3] b_new_again[1] = 14` 将第 1 个索引的值更改为 14。

`I[4] print(b_new_again)` 显示 `b_new_again` 的元素。

`O[4] [1, 14, 2, 3, 6, 6, 7, 9]`

`I[5] print(b)` 显示 `b` 的元素。

`O[5] [1, 5, 2, 3, 6, 6, 7, 9]`

对 `b_new_again` 变量的修改操作使现有变量 `b` 保持不变。

我们可以使用 `copy()` 函数在单独的内存位置定义一个新变量。

`I[1] b_new_copy = b.copy(); print(b)` 将 `b` 复制到 `b_new_copy`。

`O[1] [1, 5, 2, 3, 6, 6, 7, 9]` 显示 `b` 的元素。

`I[2] b_new_copy[1] = 36` 将第 1 个索引的值更改为 36。

`I[3] print(b_new_copy)`

`O[3] [1, 36, 2, 3, 6, 6, 7, 9]`

`I[4] print(b)` 以验证上述更改是否修改了 `b`。

`O[4] [1, 5, 2, 3, 6, 6, 7, 9]`

*   现有变量 `b` 的值保持不变。



上述从现有变量定义新变量的概念同样适用于其他 Python 数据结构，即数组、Pandas、字典和元组。

## 列表推导式

`I[1] cubes = [x**3 for x in range(5)]`

*   列表变量`cubes`保存由`for`循环创建的元素。
*   `列表推导式`在给定条件和范围内创建 Python 对象的元素。
*   在这种方法中，Python 对象本身保存了初始化其元素的条件和循环。

`O[1] [0, 1, 8, 27, 64]`

## Zip

`I[2] list1 = [1,2,3,4]` 赋值`list1`的元素。

`I[3] list2 = [5,6,7,8]` 赋值`list2`的元素。

`I[4] list_zip=zip(list1,list2)` 创建一个 zip 对象。

`zip()`将两个列表的每个元素组合成元素对，`[(1, 5), (2, 6), (3, 7), (4, 8)]`。它被称为生成器类型对象。这种类型的对象仅在脚本请求时才处理其元素。

此操作也称为`惰性`操作，仅在脚本（或算法）请求时才进行求值。

简单列表对象和`zip`对象之间存在差异。

*   列表变量存储其所有元素，并且对该列表执行`print()`函数会显示所有元素。然而，zip 对象（生成器）避免将所有元素存储在内存中。它持有一个指向元素的指针，并根据请求返回元素。
*   列表变量的元素是单个值。然而，`zip`对象的元素是以元组形式存在的元素对。

对于`list_zip`变量，`print()`函数仅显示其对象引用。

`I[5] print(list_zip)`

`O[5] <zip object at 0x7f3da5f94aa0>`

*   仅显示指向对象的引用指针。

`I[6] list(list_zip)` 显示生成器的所有元素。

`O[6] [(1, 5), (2, 6), (3, 7), (4, 8)]`

*   Zip 函数将两个列表的元素成对排列。
*   这些元素中的每一个，即`(1,5)`，都是一个元组。
*   我们将在单独的段落中讨论元组的属性。

`I[7] next(list_zip)` 显示第一个元素。

`O[7] (1,5)`

`I[8] next(list_zip)` 显示第二个元素。

`O[8] (2,6)`

每次`next()`操作都会从`list_zip`变量中删除该元素。现在，我们可以查看剩余的元素如下：

`I[9] list(list_zip)` 显示`list_zip`的剩余元素。

`O[9] [(3, 7), (4, 8)]` 仅存在最后两个元素。

`I[10] list(list_zip)`

*   现在它是空的，因为我们已经使用`list()`函数查看了所有元素。

`O[10] []` zip 对象现在为空。

### 2.2.2 数组

Python 将数组称为列表的列表（子列表）。

`I[1] a=[[1,3],['x',5]]` 这里我们在一个主列表中有两个子列表。

`I[2] print(a)` 显示`a`的元素。

`O[2] [[1, 3], ['x', 5]]`

*   数组`a`中有两个子列表。

数组可以存储混合类型的数据元素。例如，数组`a`包含一个字符元素`x`。

我们将在本书后面看到，NumPy 包处理数值数组，其中所有元素必须是数值类型。NumPy 数组只有数值。

`I[3] a[1][0]` 从数组中检索元素。

`O[3] 'x'` 元素来自第 2 行第 1 列。

由于 NumPy 包操作数组，让我们回顾一下它的一些操作。

`I[4] Import numpy as np` 将 NumPy 包加载为别名`np`。

`I[5] arr = np.array(a)` 从列表`a`定义一个数组`arr`。

`O[5] arr` 显示数组`arr`的元素。

```
array([

['1', '3'],

['x', '5']], dtype='<U21')
```

`I[6] arr[1,0]`

*   检索行索引 1（第 2 行）和列索引 0（第 1 列）处的元素。

`O[6] 'x'`

`I[7] arr[1][0]`

*   从 NumPy 数组检索元素的另一种方式。
*   它首先选择索引`1`的行，然后从选定的行中选择索引`0`的元素。

`O[7] 'x'`

由于 NumPy 数组仅处理数值，我们将创建一个所有值都是数值的数组。

#### 定义数组

`I[8] arr = np.array([[5,3,9],[2,8,5],[0,7,1]])`

*   定义一个数组`arr`。

`I[9] arr`

*   显示`arr`的所有元素。

`O[9]`

```
array([[5, 3, 9],

       [2, 8, 5],

       [0, 7, 1]])
```

#### 展开数组

`I[10] arr.ravel()` 以`list`格式显示元素。

`O[10] array([5, 3, 9, 2, 8, 5, 0, 7, 1])`

#### 最大值和最小值

![一只柯基犬和三个球](img/image00696.jpeg)

`I[11] arr.argmax()`

`O[11] 2` 数组中最大值的索引。

`I[12] arr.argmin()`

`O[12] 6` 数组中最小值的索引。

`I[13] arr.argmin(0)`

*   返回每列的最小元素索引。
*   此参数`(0)`称为轴。这里轴是 0。

`O[13] array([2,0,2])`

*   `axis=0` 对每列进行操作。
*   这里，每列的最小值分别在索引 2（值=0）、0（值=3）和 2（值=1）。

`I[14] arr.argmin(axis=1)`

*   返回每行的最小元素索引。

`O[14] array([1, 0, 0])`

*   行最小值分别在索引 1（值=3）、索引 0（值=2）和索引 0（值=0）。

#### 排序索引

`I[15] arr.argsort(0)`

*   返回每列元素的排序索引。

`O[15]`

```
array([[2, 0, 2],

       [1, 2, 1],

       [0, 1, 0]])
```

它返回每列元素按升序排序的索引。例如，第一列的元素是 5、2 和 0。这些元素按升序排序的索引是 2（值=5）、1（值=2）和 0（值=0）。类似地，数组最后一列的值是 9、5 和 1。这些元素按升序排序的索引是 2（值=9）、1（值=5）和 0（值=1）。

`I[16] arr.argsort(1)`

*   返回每行的排序索引。

`O[16]`

```
array([[1, 0, 2],

       [0, 2, 1],

       [0, 2, 1]])
```

它返回每行元素按升序排序的索引。例如，数组第一行的值是 5、3 和 9。排序值的索引是 1（值=5）、0（值=3）和 2（值=9）。

**注意**

建议在特定方法中使用轴变量之前检查其含义（默认、按行或按列）——`axis`的含义因包的方法而异。

#### 数据类型更改

我们可以使用`astype()`方法更改元素的数据类型。

`I[17] arr.dtype` 获取`arr`的数据类型。

`O[17] dtype('int64')` 显示元素的数据类型。

`I[18] arr=arr.astype('float')` 将元素类型更改为`float`。

`I[19] arr.dtype` 显示元素的新数据类型。

`O[19] dtype('float64')` 显示更改后的数据类型。

`I[20] arr.shape` 显示行数和列数。

`O[20] (3, 3)` （行数，列数）。

`I[21] arr.size` 显示数组的总元素数。

`O[21] 9`

#### 压缩数组

有时，在循环操作中，数组可能具有多个空维度。我们可以使用`squeeze()`方法删除这些空维度。

例如，我们创建了下面具有空维度的数组。

`I[22] arr_squeeze= np.array([[[3]]])`

*   定义一个具有空维度的数组。

`I[23] arr_squeeze` 显示数组的元素。

`O[23] array([[[3]]])`

`I[24] len(arr_squeeze)` 显示总元素数。

`O[24] 1` 它只有一个元素。

`I[25] arr_squeeze.shape` 显示数组的维度。

`O[25] (1,1,1)` 它有 3 个维度。

`I[26] arr_squeeze=arr_squeeze.squeeze()`

*   删除空维度。

`I[27] arr_squeeze` 显示更新后的数组元素。

`O[27] array(3)`

*   它没有维度。
*   它显示元素的值为 3。

`I[28] arr_squeeze.shape` 显示数组的维度。

`O[28] ()` 它没有维度。

#### 数组转列表

要将数组转换为其`list`格式，我们使用以下方法。

`I[29] arr.tolist()` 将数组转换为列表的列表。

`O[29] [[5.0, 3.0, 9.0], [2.0, 8.0, 5.0], [0.0, 7.0, 1.0]]`

#### 转置数组

`I[30] arr.transpose()` 转置数组。

`O[30]`

```
array([[5., 2., 0.],

       [3., 8., 7.],

       [9., 5., 1.]])
```

此操作交换行和列。它将第一行`[5.0, 3.0, 9.0]`放在了第一列。

### 2.2.3 元组




# 元组

`tuple` 类型的变量像列表一样存储元素，但这些元素是不可变的。`list` 允许更新其元素，而 `tuple` 则保护其元素免受任何修改。使用元组的一个例子是存储数组的形状。

```python
tup1 = 1,2,3,4
```

*   `tup1` 接收所有这四个值作为其元素。
*   这些元素共同构成了数据类型 `tuple`。

```python
print(tup1)
```
显示 `tup1` 的元素。

```
(1, 2, 3, 4)
```
请注意元组的 `()` 括号。

```python
tup1[0]
```
显示 `tup1` 的第一个元素（索引 0）。

```
1
```
`tup1` 的第一个元素。元组的索引编号从 `0` 开始。

```python
tup1[1:]
```
选择从第二个元素（索引 1）开始的所有元素。

```
(2,3,4)
```

```python
tup1[0]=5
```
尝试更改 `tup1` 中一个元素的值。

**注意**

此操作对于元组是非法的；因此 Python 会显示以下错误消息。

元组保护元素的值不被更改。在运行此赋值命令时，我们将收到以下错误消息。

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
[<ipython-input-42-1c25f0002d07>](https://localhost:8080/)  in <module>()
----> 1 t[0]=5
TypeError: 'tuple' object does not support item assignment
```

```python
tup2=(4,5,6)
```
定义元组的另一种方式。

```python
print(tup2)
```
打印 `tup2` 的元素。

```
(4,5,6)
```

```python
len(tup2)
```
显示 `tup2` 的长度。

```
3
```

```python
tup2.count(4)
```
查找值 4 在 `tup2` 中的出现次数。

```
1
```
值 4 在 `tup2` 中的出现次数。

```python
tup2.index(4)
```
查找值 4 在 `tup2` 中的索引。

```
0
```
元素 4 在 `tup2` 中的索引。

要查看 `tup2` 的所有可用方法和属性，请使用 `dir(tup2)` 命令。

## 2.2.4 字典

### 定义字典

```python
d={'Toy':50,'Food':75}
```

字典有键及其关联的值。在此示例中，键 `'Toy'` 的值为 50，键 `'Food'` 的值为 75。

```python
print(d)
```
打印键和值。

```
{'Food': 75, 'Toy': 50}
```

*   显示字典 `d` 的键和关联值。

### 键

获取字典的键

```python
d.keys()
```
获取字典 `d` 的键值。

```
dict_keys(['Toy', 'Food'])
```
字典 `'d'` 有两个键。

### 值

获取字典的所有值

```python
d.values()
```
获取字典 `d` 的值。

```
dict_values([50, 75])
```
字典 `d` 的值。

### 键和值

显示字典的每个项目（键和值）。

```python
d.items()
```

```
dict_items([('Toy', 50), ('Food', 75)])
```

### 更新

用新值更新键 `Toy` 的值。

```python
d.update({'Toy':80})
```

```python
print(d)
```

```
{'Toy': 80, 'Food': 75}
```
键 `'Toy'` 获得了新值。

### 插入

向字典中插入一个新元素。

```python
d.update({'Pen':60})
```

```python
d.items()
```
显示字典 `d` 的所有元素。

```
dict_items([('Toy', 80), ('Food', 75), ('Pen', 60)])
```

### Pop()

`pop()` 方法从字典顶部提取值，同时将其从字典中删除。在这种情况下，字典充当栈（后进先出 - LIFO）。

```python
d.pop('Toy')
```

*   从字典中取出键 `Toy` 的值。

```
80
```

```python
print(d)
```
打印字典的元素。

```
{'Food': 75, 'Pen': 60}
```
注意：键 `'Toy'` 在此处不存在。

### 键不存在

如果在检索时键不存在于字典中，它将返回一条错误消息。`get()` 方法有助于避免此错误消息，在这种情况下，它返回一个默认值。下面的示例展示了这一点。

```python
d.get('Pencil',120)
```

它返回默认值 120，因为键 `'Pencil'` 不在字典中。

```
120
```

```python
d.get('Pen',150)
```

它返回字典中键 `Pen` 的值，因为该键已经存在。

```
60
```

## 2.2.5 生成器

我们将通过下面的例子来理解 `生成器` 的概念。让我们编写脚本来返回一些数值元素。

### 背景

```python
def Get_n(n):
    # 定义函数 'Get_n'。
    # 接受一个参数作为输入。
    # 返回从 0 开始的 'n' 个元素。
    num=0 # 初始化为零。
    num_list=[] # 初始化为空列表。
    while num<n: # 开始一个 while 循环。
        num_list.append(num)
        # 将 'num' 追加到列表 'num_list'。
        num = num+1  # 将 num 增加 1。
    return num_list # 返回最终列表。
```

我们将运行下面的脚本来查找所有返回元素的总和。

```python
Num_total = sum(Get_n(500000000))
```

它将首先生成一个包含 500,000,000 个元素的列表。然后，它将所有这些元素相加以获得它们的总和。这种查找所有元素总和的方法可能会因内存不足而失败。

上面定义的函数将所有元素追加到一个巨大的列表中。生成一个元素列表需要为所有元素分配内存。在实际场景中，这是一个不可接受的解决方案，因为此求和任务需要大量的内存存储。

我们可以使用生成器来执行相同的任务。

### 定义生成器函数

```python
def Generate_n(n):  # 定义函数 'Generate_n'
    num = 0
    while num < n:
        yield num  # 使用 'yield' 而不是 'return'。
        num = num + 1
```

```python
Num_total_Gen = sum(Generate_n(500000000))
```

上面的脚本成功地将所有这些元素求和，并返回结果为 124999999750000000。

使用生成器的概念，此脚本避免了将所有元素存储在列表变量中，从而需要更少的内存存储。生成器根据脚本的需要创建记录。它使用运算符 `yield` 而不是 `return`。

### 定义生成器列表

我们通过将列表推导式操作中的 `[]` 替换为 `()` 来将 `list` 定义为生成器。

```python
GenA = (5 * n for n in range(50))  # 这是一个生成器。
```

```python
ListA= [5 * n for n in range(50)] #这是一个列表。
```

```python
next(GenA)
```
返回生成器的第一个元素。

```
0
```

```python
next(GenA)
```
返回生成器的第二个元素。

```
1
```

检索一个元素后，生成器会将其移除。换句话说，如果我们已经查看了生成器 `GenA` 的前两个元素，那么在后续的 `list()` 方法输出中，这两个元素将不存在。

```python
list(GenA)
```
检索生成器 `GenA` 的所有元素。

前两个元素 0 和 1 不在输出中。

```
[10,
15,
20,
25,
30,
….
….
215,
220,
225,
230,
235,
240,
245]
```

### 定义生成器字符串

`iter()` 函数可以将一个简单的字符串变量转换为生成器。

```python
a='string' #定义字符串变量 'a'。
```

```python
a_gen = iter(a) #将变量 'a' 转换为生成器。
```

```python
next(a_gen) #获取生成器的第一个元素。
```

```
's'
```

```python
list(a_gen)
```

*   显示生成器的剩余元素。

```
['t', 'r', 'i', 'n', 'g']
```

*   值 `'s'` 在此处不存在，因为之前的 `next()` 方法已经显示了它。

生成器概念帮助我们处理海量输入数据。

例如，使用许多图像训练神经网络的过程就使用了生成器概念。我们不是将所有图像加载到内存中进行处理，而是使用生成器将一定数量的图像作为单个批次加载。

关于使用生成器进行深度学习模型训练过程的详细讨论超出了本书的范围。

## 2.3 循环

### 2.3.1 For

```python
for i in range(5):
    # 'for' 循环有 ':' 来表示条件的结束和 'for' 代码块的开始。
    # 'range(5)' 代表数字 0,1,2,3 和 4。
    # 'for' 代码块以一行缩进开始。
    # 下面的 'print' 命令在 'for' 循环内部。
    # 此脚本从一个缩进的句子开始。
    print(i)  # 打印 i 的值。
```

```
0
1
2
3
4
```

#### 嵌套 for 循环

行缩进在 Python 的 for 循环中界定了脚本块。嵌套循环将如下所示。

```python
for i in range(5): #开始第一个 'for' 循环。
    print ('*i=',i) #在第一个 'for' 循环内部。
    for j in range(i): #开始第二个 'for' 循环。
```





### 2.3.2 While 循环

在 `while` 循环中，只要条件为 `True`，脚本块就会执行。当条件为 `False` 时，程序控制退出 `while` 循环。

```
I[1]
i=0
while (i < 5):
  print (i)
  i += 1
```

```
O[1]
0
1
2
3
4
```

### 2.3.3 列表推导式

定义

```
I[1] inp_string = 'test string'
I[2] out_list = [s for s in inp_string]
```

方括号 `[]` 包围了 `for` 循环。它存储了 `for` 循环生成的所有元素。`out_list` 的对象类型是 `list`。

**单个条件**

在列表推导式中应用 `if` 条件。

```
I[3] Even_num = [x for x in range(20) if x%2 ==0]
```

*   生成从 0 到 19 的整数值。
*   检查 `even` 值。
*   仅在列表中保留 `even` 元素。

```
I[4] Print(Even_num)
```

显示 `Even_num` 的元素。

```
O[4] [0,2,4,6,8,10,12,14,16,18]
```

所有元素都是 `even`。

**多个条件**

```
I[5]
Num_div_2_5= [y for y in range(100) if y % 2 == 0 if y % 5 == 0]
```

*   生成从 0 到 99 的整数值。
*   检查值是否能被 2 和 5 整除。
*   仅在列表中保留这些值。

```
I[6] print(Num_div_2_5)
```

```
O[6] [0, 10, 20, 30, 40, 50, 60, 70, 80, 90]
```

**带 If-Else 的列表推导式**

我们可以在列表推导式中使用 `if…else` 条件。

```
I[7]
Num_type = ["Even" if i%2==0 else "Odd" for i in range(5)]
```

*   生成从 0 到 4 的整数值。
*   如果元素能被 2 整除，则返回 `Even`。
*   如果元素不能被 2 整除，则返回 `Odd`。
*   列表的元素是 `Even` 或 `Odd`。

```
I[8] print(Num_type)
```

```
O[8] ['Even', 'Odd', 'Even', 'Odd', 'Even']
```

## 2.4 流程控制

### 2.4.1 If-else 语句

```
I[1]
a = 120
b = 30
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
else:
  print("a is greater than b")
```

```
O[1] a is greater than b
```

**单行 if…else 条件**

```
I[2]
age = 25
age_group = "Minor" if age < 18 else "Adult"
print(age_group)
```

```
O[2] Adult
```

### 2.4.2 Break 语句

它终止当前循环的执行，并在下一条语句处恢复执行。

```
I[1]
for i in range(5): # starts a 'for' loop.
  print('*i=',i) # prints i's value.
  for j in range(i): # starts inner 'for' loop.
    print('j=',j) # prints 'j' from inner 'for' loop.
    print(' ') # prints space.
    break # exits the inner 'for' loop.
```

```
O[1]
*i= 0
*i= 1
j= 0
*i= 2
j= 0
*i= 3
j= 0
*i= 4
j= 0
```

### 2.4.3 Continue 语句

它将控制权返回到当前循环的开头，并忽略同一循环的 `continue` 语句下方的剩余代码。

```
I[1]
for i in range(3): # starts a 'for' loop.
  print('*i=',i) # prints i's values.
  for j in range(i): # starts inner 'for' loop.
    print('j=',j) # prints 'j' in inner 'for' loop.
    print(' ') # prints a space.
    continue # returns the control to the inner loop (current loop).
    print('at the end of inner loop') # this line does not run.
```

```
O[1]
*i= 0
*i= 1
j= 0
*i= 2
j= 0
j= 1
```

如果我们移除 `continue` 语句，输出将如下所示。

```
I[2]
for i in range(3):
  print ('*i=',i)
  for j in range(i):
    print ('j=',j)
    print (' ')
    #continue # this line is commented-out.
    print('at the end of the inner loop')
```

```
O[2]
*i= 0
*i= 1
j= 0
at the end of the inner loop
*i= 2
j= 0
at the end of the inner loop
j= 1
at the end of the inner loop
```

### 2.4.4 Pass 语句

`pass` 语句仅用作占位符。此操作不执行任何活动。它是一个 `null` 操作。当我们没有任何操作要执行，但编程语法要求一条语句时，我们使用 `pass` 语句。

```
I[1]
for c in 'Test_Statement':
  if c == 't':
      pass # if 'c' is equal to 't', it does not do anything.
  else:
      print('Current Letter :', c)
```

```
O[1]
Current Letter : T
Current Letter : e
Current Letter : s
Current Letter : _
Current Letter : S
Current Letter : a
Current Letter : e
Current Letter : m
Current Letter : e
Current Letter : n
```

## 2.5 总结

在本章中，我们学习了以下要点：

1.  基本数据类型（`int`, `float`, `bool` 等），
2.  数据结构（`list`, `tuple`, `array`, `dictionary` 和 `generators`），
3.  用于执行重复任务的程序循环（`for`, `while` 和列表推导式），以及
4.  流程控制（`if-else`, `break`, `continue` 和 `pass`）。

## 2.6 术语和命令回顾

| 序号 | 术语 | 简要描述 |
| :--- | :--- | :--- |
| 1 | `index()` | 列表中一个元素的索引。 |
| 2 | `count()` | 列表中给定值的出现次数。 |
| 3 | `append()` | 将一个元素追加/连接到列表。 |
| 4 | `remove()` | 从列表中移除一个元素。 |
| 5 | `reverse()` | 反转列表的元素顺序。 |
| 6 | `sort()` | 按升序对列表的元素进行排序。 |
| 7 | `range()` | 返回一个数字序列。 |
| 8 | `zip()` | 将两个列表的每个元素配对（第一个列表的第一个元素与第二个列表的第一个元素配对，依此类推）成一个元组。 |
| 9 | `list(zipped_var)` | 获取 `zip` 变量的所有元素。此操作后，`zipped_var` 变为空。 |
| 10 | `next()` | 获取顶部元素，同时从 `zip` 变量中移除该元素。 |
| 11 | `array()` | 定义一个数组。 |
| 12 | `numpy` | 用于数值操作的包。 |
| 13 | `ravel()` | 将 NumPy 数组转换为扁平的子列表列表。 |
| 14 | `argmax()` | 返回数组中最大元素的索引。 |
| 15 | `argmin()` | 返回数组中最小元素的索引。 |
| 16 | `axis` | 设置列表操作的方向（按行或按列）。 |
| 17 | `argsort()` | 索引对应于数组元素的排序值。 |
| 18 | `dtype` | 数组元素的数据类型。 |
| 19 | `shape` | 数组的维度（行数和列数）。 |
| 20 | `size` | 数组的元素数量。 |
| 21 | `astype()` | 将数据类型转换为给定的数据类型。 |
| 22 | `squeeze()` | 移除数组中不需要的空维度。 |
| 23 | `tolist()` | 将数组转换为列表。 |
| 24 | `transpose()` | 交换数组的行和列。 |
| 25 | `tuple` | 一个元素列表，保护其元素免受任何更新。 |
| 26 | `dictionary` | 键及其对应值的列表。 |
| 27 | `keys()` | 仅返回字典的键。 |
| 28 | `items()` | 返回字典的元素（键，值）。 |
| 29 | `values()` | 返回字典的值。 |
| 30 | `update()` | 修改字典的元素。 |
| 31 | `pop()` | 从字典中返回第一个元素并从字典中移除该元素。 |
| 32 | `get()` | 从字典中获取给定键的值。如果键不存在，则返回给定的默认值。 |
| 33 | `Generator` | 生成器充当迭代器，以迭代方式处理大量数据上的操作。 |
| 34 | `def` | 定义一个函数。 |
| 35 | `while` | 是一个迭代循环，用于在条件下执行任务。 |
| 36 | `return` | 从用户定义的函数返回特定值。 |
| 37 | `yield` | 从用户定义的生成器函数返回特定值。 |
| 38 | `for` | 在条件下执行任务的迭代循环。 |
| 39 | `list comprehension` | 一种 Pythonic 的方式，用内联条件定义 `list`。 |
| 40 | `if-else` | 根据正负条件执行任务。 |
| 41 | `break` | 执行控制退出当前循环。 |
| 42 | `continue` | 执行控制返回到当前循环的开头。 |
| 43 | `pass` | 一个 `null` 操作，用作占位符。 |

## 2.7 问题

1.  给定列表 `a = [5,6,8,9,4,6,8,9,6,4,6,7,6]`
    1.  找出此列表中的元素总数。
    2.  计算值为 6 的元素数量。
    3.  将另一个列表 `[5,7,4,9]` 追加到列表 `a`。




# 3 图表

![一束花](img/image00700.jpeg)

数据可视化是数据分析师和数据科学家的核心技能。在现实问题中，我们需要理解数据以构建机器学习模型。为了理解数据，我们使用各种数据可视化选项。数据可视化帮助我们理解内部趋势、特征之间的关系，并挖掘数据的任何隐藏模式。

这里，我们的学习目标是：

- 学习`pyplot`包的数据可视化函数，
- 根据数据类型（数值型或分类型）表示数据，以及
- 通过标签、图例和颜色格式化图表。

## 3.1 Pyplot

`pyplot`是 Python 中最常用的绘图包之一。我们从`matplotlib`库中导入它。

以下是安装和加载`pyplot`包的步骤。

```python
I[1] !pip install matplotlib
```

*   安装`matplotlib`。
*   如果已经安装，请忽略这些安装步骤。

```python
I[2] from matplotlib import pyplot as plt
```

*   从主包`matplotlib`导入子包`pyplot`。
*   `pyplot`包的别名是`plt`。

```python
I[3] Import pandas as pd
```

*   导入包`pandas`，别名为`pd`。
*   我们将在另一章中了解更多关于`pandas`的内容。

```python
I[4] df=pd.read_csv("..\\Data\\Census Income.csv")
```

*   加载`.csv`数据集。
*   请从参考部分提到的位置下载此文件并加载到本地文件夹。
*   请根据文件位置调整文件路径。

数据集`Census Income.csv` [2] 存在于 Bit-Bucket 仓库中。参考部分提到了此文件的链接。

## 3.2 数据清洗

```python
I[1] df.head()
```
显示数据框的前 5 条记录。

```python
O[1]
![](img/image00701.jpeg)
```

```python
I[2] df.tail()
```
显示数据框的最后 5 行。

```python
O[2]
![](img/image00702.jpeg)
```

```python
I[3] df['gender'].values
```
显示`gender`的分类值。

```python
O[3]
array([' Male', ' Male', ' Male', ..., ' Male', ' Female', nan], dtype=object)
```

```python
I[4] df['education'].values
```
显示`education`的分类值。

```python
O[4]
array([' Bachelors', ' Bachelors', ' HS-grad', ..., ' HS-grad',
       ' HS-grad', nan], dtype=object)
```

**字符串列**

从分类值的开头移除多余的空格。

```python
I[5] cols = df.columns
```
获取列名。

获取具有字符串类型值的列。

```python
I[6] string_cols=list(df.dtypes[df.dtypes=='object'].index)
```

```python
I[7] for col in string_cols:
```
*   移除列名的前导和尾随空格。
```python
    df[col]=df[col].str.strip()
```

**性别**

```python
I[8] df['gender'].values
```
*   `gender`值中不存在前导空格。
```python
O[8] array(['Male', 'Male', 'Male', ..., 'Male', 'Female', nan], dtype=object)
```

**教育程度**

```python
I[9] df['education'].values
```
*   `education`值中不存在前导空格。
```python
O[9] array(['Bachelors', 'Bachelors', 'HS-grad', ..., 'HS-grad', 'HS-grad',nan], dtype=object)
```

```python
I[10] df.tail()
```
显示数据框的最后 5 行。

```python
O[10]
![](img/image00703.gif)
```

**移除最后一行**

移除数据框的最后一行，因为它包含`NaN`值。

```python
I[11] df=df[0:-1]
```

```python
I[12] df.tail()
```

```python
O[12]
![](img/image00704.gif)
```

## 3.3 离散变量

### 3.3.1 一个离散变量

```python
I[1] from matplotlib import pyplot as plt
```
*   导入`pyplot`包，别名为`plt`。

```python
I[2]
plt.hist(df['education-num'],bins=10);
```
*   绘制`education-num`的直方图，包含 10 个分箱。
```python
plt.grid()
```
显示图表画布上的网格。
`pyplot`包的`grid()`方法在直方图画布上绘制网格线。
```python
plt.show()
```
*   在画布上显示图表。
*   此命令是可选的。

```python
O[2]
![](img/image00705.jpeg)
```

我们可以使用`pandas`的内置方法`hist()`来绘制直方图。

```python
I[3] df['education-num'].hist();
```
*   使用默认分箱数量绘制`education-num`的直方图。

```python
O[3]
![](img/image00705.jpeg)
```

### 3.3.2 两个离散变量

```python
I[1] df['gender'].values
```
*   获取`gender`的分类值。
```python
O[1] array(['Male', 'Male', 'Male', ..., 'Male', 'Female', nan], dtype=object)
```

为每个`gender`类别绘制两个独立的、颜色不同的直方图。

```python
I[2]:
```
*   定义一个包含一行两列的图形。
*   图形尺寸为 8x5 英寸。
*   所有子图的 y 轴比例保持相同。
```python
fig, ax_lst = plt.subplots(1,2,figsize=(8,5),sharey=True)
```




### `suptitle()` 定义图表标题

`fig.suptitle('Histogram of education-num Male and Female')`

`ax_lst[0].hist(df[df['gender']=='Female']['education-num'],color='pink',label='Female');`

*   在 `ax_lst[0]` 引用的子图上绘制直方图。
*   选择女性记录的 `education-num` 值。
*   将图表颜色设置为 `'pink'`。
*   将图表标签设置为 `'Female'`。

`ax_lst[0].legend();` 在图表上合适位置显示图例。

`ax_lst[1].hist(df[df['gender']=='Male']['education-num'], color='blue',alpha=0.6,label='Male');`

*   在 `ax_lst[1]` 引用的子图上绘制直方图。
*   选择男性记录的 `education-num` 值。
*   将图表颜色设置为 `'blue'`。
*   将图表透明度设置为 60%，标签设置为 `'Male'`。

`ax_lst[1].legend();` 在图表上绘制图例框。

`plt.show();` 显示图表。

O[2]![](img/image00706.jpeg)

### 使用 Pandas 内置的 `hist()`

使用 `pandas` 内置方法 `hist()` 绘制直方图。

I[1]

`df.hist(column='education-num', by='gender',color=('blue'), alpha=0.6, sharey=True, figsize=(8,5));`

*   绘制按性别分组的 `education-num` 直方图。
*   将图表颜色设置为 `'blue'`，透明度设置为 60%。
*   将图表尺寸设置为 8x5 英寸。

O[1]

![](img/image00707.jpeg)

### 使用 Pandas 函数绘制不同颜色的图表

要为每个图表设置不同的颜色，我们需要将 `'Female'` 和 `'Male'` 的值排列到两列中。

I[2]

*   仅选择 `'Female'` 行。
*   选择 `'Female'` 行的 `'education-num'`。
*   选择 `'Male'` 行。
*   选择 `'Male'` 行的 `'education-num'`。
*   在上述选定的子数据框上应用 `plot()` 方法。
*   使用选项 `kind='hist'` 来绘制直方图。
*   将图表布局设置为 1 行 2 列。

`pd.DataFrame({'Female':df[df['gender']=='Female']['education-num'], 'Male':df[df['gender']=='Male']['education-num']}).plot( kind='hist', color=('pink','blue'), alpha=0.6,sharey=True,subplots=True, layout=(1,2),figsize=(8,5));`

*   `'sharey'` 保持所有子图的 y 轴刻度相同。
*   `'sharex'` 保持所有子图的 x 轴刻度相同。
*   `'figsize'` 将图表尺寸设置为 8 英寸 x 5 英寸。

O[2]

![](img/image00708.jpeg)

### 重叠直方图

我们可以绘制重叠的直方图。

I[3]:

*   定义图表的布局、尺寸和 y 轴属性。

`fig, ax_lst = plt.subplots(1,1,figsize=(8,5),sharey=True)`

*   选择 `'Male'` 性别的行。
*   选择 `'Male'` 性别的 `'education-num'` 列。
*   将图表颜色设置为 `'blue'`，透明度（transparency）设置为 40%。
*   将此图表标签设置为 `'Male'`，因为同一图表中还有另一个图表。

`plt.hist(df[df['gender']=='Male']['education-num'],color='blue',alpha=0.4,label='Male');`

*   选择 `'Female'` 性别的行。
*   仅选择 `'education-num'` 列。
*   将颜色设置为 `'pink'`，透明度设置为 40%，标签设置为 `'Female'`。

`plt.hist(df[df['gender']=='Female']['education-num'],color='pink',alpha=0.4,label='Female');`

`plt.legend();` 显示两个直方图的图例。

`plt.title('Overlapped Histogram of education-num for both genders');` 为此图表选择合适的标题。

O[3]

![](img/image00709.jpeg)

### 带条形的直方图

要以条形形式查看重叠的直方图，`hist()` 方法使用 `'step'` 选项。

I[4]

*   `plt.subplots()` 返回两个输出——两个对象：图表和子图。
*   在此示例中，`'ax_lst'` 中将只有一个条目，因为我们定义的子图行数和列数为 1,1。
*   请注意 `histtype='step'`。

`fig, ax_lst = plt.subplots(1,1,figsize=(8,5),sharey=True)`

`plt.hist(df[df['gender']=='Male']['education-num'],histtype='step',color='blue',alpha=0.5,bins=10,label='Male');`

*   选择 `'Female'` 性别的 `'education-num'`。
*   将图表类型指定为 `'step'`，颜色指定为 `'green'`。
*   将 `'bins'` 设置为 12，标签设置为 `'Female'`。
*   `legend()` 使用此标签信息。

`plt.hist(df[df['gender']=='Female']['education-num'],histtype='step',color='green',bins=12,label='Female');`

`plt.legend();` 在图表中显示图例框。

`plt.title('Overlapping Step Histogram');`

`plt.show();` 显示图表。这是一个可选命令。

O[4]

![](img/image00710.jpeg)

### 条形图

从两个离散变量绘制条形图：

*   按 `'gender'` 和 `'marital-status'` 对数据框的行进行分组。
*   仅选择 `'gender'` 列。
*   计算每个组的行数。
*   取消数据堆叠。
*   将数据绘制为 `'bar'` 图表。

I[5] `df.groupby(['gender','marital-status']) ['gender'].count ().unstack().plot(kind='bar')`

O[5] `<AxesSubplot:xlabel='gender'>`

![](img/image00711.jpeg)

*   `'plot()'` 命令末尾缺少分号 `';'`。因此，输出显示消息 `<AxesSubplot:xlabel='gender'>` 以及图表。
*   以下示例在 `'plot()'` 函数末尾使用 `';'`。因此，此消息在以下示例的输出中消失。

### 使用 Pyplot 的条形图

我们可以使用 `pyplot` 的 `'bar()'` 方法。

I[6]

*   按 `'gender'` 和 `'marital-status'` 对数据进行分组。
*   仅从分组中选择 `'gender'` 列。
*   计算每个组的行数。
*   取消数据堆叠。
*   显示结果计数。

`df_gender_plot=df.groupby(['gender','marital-status'])['gender'].count().unstack()`

`df_gender_plot` 显示数据框的元素。

O[6]

![](img/image00712.jpeg)

I[7] `import numpy as np`

*   生成数字序列需要 `'numpy'` 包。
*   导入包 `'numpy'`，别名为 `'np'`。

I[8]

*   获取数据框的列名。
*   查找列数。
*   `'arange'` 为每列获取一个从 0 开始的序列号。

`x = np.arange(len (df_gender_plot.columns))`

I[9] `x_space = 0.4`

*   `'x_space'` 设置图表中两个条形之间的距离。

I[10] `print(x)` 显示 `'x'` 的值。

O[10] `[0 1 2 3 4 5 6]`

I[11]

*   查找每个条形在 x 轴上的位置。
*   计算出的 x 值为 -0.2, 0.8, 1.8, 2.8, 3.8, 4.8 和 5.8。
*   来自 `'Male'` 行的计数值设置条形的高度。
*   将标签设置为 `'Male'`，颜色设置为 `'blue'`，透明度设置为 60%。
*   每个条形的宽度为 0.4。

`plt.bar(x=x-x_space/2,height=df_gender_plot.loc['Male',:],data=df_gender_plot,label='Male',color='blue',alpha=0.6,width=0.4);`

*   在下面的脚本中，计算出的 x 值为 0.2, 1.2, 2.2, 3.2, 4.2, 5.2 和 6.2。
*   对于 `'Female'` 图表，将颜色设置为 `'pink'`，透明度设置为 60%。

`plt.bar(x=x+x_space/2,height=df_gender_plot.loc['Female',:],data=df_gender_plot,label='Female',color='pink',alpha=0.6,width=0.4)`

*   通过 `'tick'` 在 x 轴上标记每个 x 值。
*   在 x 轴上写入列名。
*   将 x 轴的标记对齐 45 度。

`Plt.xticks(x,df_gender_plot.columns,rotation=45);`

*   在图表中显示这两个图表的图例。

`plt.legend();`

*   输出如下。

O[11]

![](img/image00713.jpeg)

### 条形图中轴的更改

我们将通过将婚姻状况保留在 x 轴上来查看相同的信息。

I[1] `df.groupby(['gender','marital-status'])['gender'].count ().unstack().T.plot(kind='bar')`

O[1] `<AxesSubplot:xlabel='marital-status'>`

*   `'T'` 属性转置 `'pandas'` 数据框。
*   转置操作交换数据框的行和列。

![](img/image00714.jpeg)

### 绘制聚合值

我们可以在颜色编码的比例尺上绘制离散特征的聚合值。

I[2] `df_grp=df.groupby(['gender','marital-status'])['education-num'].agg('mean')`

*   获取每个组（`'gender'`, `'marital-status'`）的平均 `'education-num'`。

I[3] `gender_col=list(zip(*df_grp.index))[0]`

*   获取包含 `'gender'` 值的第一个列表。
*   命令 `'zip(*df_grp.index)'` 返回两个列表，一个包含 `'gender'` 列表，另一个包含 `'marital-status'` 列表。
*   索引 `'[0]'` 仅提取第一个列表。

I[4] `marital_status_col=list(zip(*df_grp.index))[1]`

*   获取包含 `'marital-status'` 值的第二个列表。




## 3.4 连续变量

可以取小数（十进制）值，并且可以在一个范围内取值的变量被称为连续变量。例如，温度、人的身高和两个地点之间的距离都是连续变量。

### 3.4.1 单个连续变量

#### 直方图

要绘制连续变量的直方图，我们将连续变量的值分成若干个区间（bin）。在这种情况下，区间是一系列值的范围。直方图绘制了特定连续变量在特定值范围（区间）内出现的次数。

```python
I[1] df.age.hist();
```

![image00717](img/image00717.jpeg)

#### 密度图

密度直方图绘制了变量在每个区间的概率。例如，下面的密度图显示了变量（`'age'`）在区间 40 处的概率为 0.025。此图中所有条形的总概率（概率之和）为 1；因此，该密度图下的面积为 1。

```python
I[2] df.age.plot(kind='density');
```

![image00718](img/image00718.jpeg)

#### 折线图

折线图显示了变量沿 x 轴一系列值的趋势。

```python
I[3] df[:50].age.plot();  # picks up only first 50 rows.
```

![image00719](img/image00719.jpeg)

它显示了 50 条记录的`'age'`值。x 轴代表记录的索引，y 轴代表`'age'`特征的值。

#### 面积图

我们使用`'area'`图来比较不同变量的贡献，形式为曲线下的面积。在我们的示例中，我们只绘制了一个面积图；然而，在实践中，我们经常会遇到需要将多个变量叠加绘制的场景。

```python
I[4] df[:50].age.plot(kind='area');
```

![image00720](img/image00720.jpeg)

它显示了 50 条记录的`'age'`值。x 轴代表记录的索引，y 轴代表`'age'`特征的值。

### 3.4.2 两个连续变量

#### 散点图

`'Scatter'`图显示了两个变量之间的关系。它显示了两个特征是否具有相同或相反（`'increasing'`或`'decreasing'`）的趋势。

```python
I[1] gender_color = lambda x: 'blue' if x=='Male' else 'green'
```

```python
I[2] df.plot(x='age',y='education-num',kind='scatter',c=df['gender'].map(gender_color));
```

![image00721](img/image00721.jpeg)

#### 按教育水平划分的平均年龄

以下条形图显示了按`'education-num'`划分的平均`'age'`。

```python
I[3] df.groupby(['education-num'])['age'].agg('mean').plot(kind='bar',ylabel='Average Age',title='Avg age by education-num');
```

![image00722](img/image00722.jpeg)

#### 平均每周工作小时数与教育水平

它以`'bar'`图的形式绘制了平均`'hours-per-week'`与`'education-num'`的关系。

```python
I[4] df.groupby(['education-num'])['hours-per-week'].agg('mean').plot(kind='bar',ylabel='Avg hours per week',title='Avg hours per week Vs education-num');
```

![image00723](img/image00723.jpeg)

#### 两个连续变量的平均值

它绘制了每个`'education-num'`组中两个连续变量`'age'`和`'hours-per-week'`的平均值。

##### 按年龄划分的每周工作小时数

```python
I[5] df.groupby(['education-num'])[['age','hours-per-week']].agg('mean').plot(x='age',y='hours-per-week',kind='scatter',title='hours per week Vs Age');
```

![image00724](img/image00724.jpeg)

##### 按年龄划分的教育水平

它绘制了按`'hours-per-week'`分组的`'education-num'`平均值与`'age'`平均值的关系。

```python
I[6] df.groupby(['hours-per-week'])[['age','education-num']].agg('mean').plot(x='age',y='education-num',kind='scatter',title='education-num Vs Age');
```

![image00725](img/image00725.jpeg)

#### 教育水平与每周工作小时数

```python
I[5] df_grp=pd.DataFrame({'gender':gender_col,'marital_status':marital_status_col,'avg_education_num':df_grp.values})
```

*   定义一个`'pandas'`数据框，包含列`'gender'`、`'marital_status'`和`'avg_education_num'`。

```python
I[6] df_grp
```

|  | Gender | marital_status | avg_education_num |
| --- | --- | --- | --- |
| 0 | Female | Divorced | 10.070359 |
| 1 | Female | Married-AF-spouse | 10.142857 |
| 2 | Female | Married-civ-spouse | 10.378998 |
| 3 | Female | Married-spouse-absent | 9.751220 |
| 4 | Female | Never-married | 10.181246 |
| 5 | Female | Separated | 9.212361 |
| 6 | Female | Widowed | 9.092121 |
| 7 | Male | Divorced | 9.970073 |
| 8 | Male | Married-AF-spouse | 10.222222 |
| 9 | Male | Married-civ-spouse | 10.313387 |
| 10 | Male | Married-spouse-absent | 8.882629 |
| 11 | Male | Never-married | 9.786173 |
| 12 | Male | Separated | 9.423858 |
| 13 | Male | Widowed | 9.101190 |

```python
I[7] df_grp.plot(x='gender',y='marital_status',kind='scatter',c=df_grp['avg_education_num'],colormap='rainbow');
```

![image00715](img/image00715.jpeg)

#### 绘制离散特征的“大小”

我们可以通过相对大小来可视化离散特征。

*   筛选`hours-per-week`在 35 到 40 小时之间的数据。
*   按`'hours-per-week'`和`'gender'`对数据进行分组。
*   计算每个组的记录数。

```python
I[1] grp_df=df[(df['hours-per-week']>=35) & (df['hours-per-week']<=40)].groupby(['hours-per-week','gender']).count()
```

*   获取第一个索引。

```python
I[2] hours_per_week_col=list(zip(*grp_df.index))[0]
```

*   获取第二个索引。

```python
I[3] gender_col=list(zip(*grp_df.index))[1]
```

*   选择第一列的值。

```python
I[4] vals=grp_df.iloc[:,1].values
```

*   显示前 5 个值。

```python
I[5] vals[:5]
```

```
O[5] array([656, 641, 132,  88,  89], dtype=int64)
```

*   定义一个数据框，包含列`'hours_per_week'`、`'gender'`和每个组的记录数。

```python
I[6] grp_df=pd.DataFrame({'hours_per_week':hours_per_week_col,'gender':gender_col,'counts':vals})
```

```python
I[7] grp_df[:5]
```

|  | hours_per_week | gender | counts |
| --- | --- | --- | --- |
| 0 | 35.0 | Female | 656 |
| 1 | 35.0 | Male | 641 |
| 2 | 36.0 | Female | 132 |
| 3 | 36.0 | Male | 88 |
| 4 | 37.0 | Female | 89 |

```python
I[8] fig, ax_lst = plt.subplots(1,1,figsize=(8,5),sharey=True)
```

```python
I[9] grp_df.plot(x='gender',y='hours_per_week',kind='scatter',s=grp_df['counts'],ax=ax_lst);
```

![image00716](img/image00716.jpeg)



它绘制了按`age`分组后，`education_num`的平均值与`hours-per-week`的平均值的关系图。

I[7]

*   按特征`age`对数据框进行分组。

*   选择两个特征 - `hours-per-week`和`education-num`。

*   计算每个分组的平均`hours-per-week`和平均`education-num`。

*   将 x 轴设置为`hours-per-week`。

*   将 y 轴设置为`education-num`。

*   选择图表类型为`scatter`（散点图）。

*   选择图表的标题。

```python
df.groupby(['age'])[['hours-per-week','education-num']].agg('mean').plot(x='hours-per-week',y='education-num',kind='scatter',title='education-num Vs hours-per-week');
```

O[7]

![](img/image00726.jpeg)

## 3.5 一个连续变量和一个离散变量

我们将使用特征`hours-per-week`（连续变量）和`gender`（离散变量）来查看每个性别的平均`hours-per-week`。

选择`hours-per-week`和`gender`。

I[1]
```python
df_hpw_gender=df[['hours-per-week','gender']]
```

显示此数据框的前 5 行。

I[2]
```python
df_hpw_gender.head()
```

O[2]

|  | hours-per-week | gender |
| --- | --- | --- |
| 0 | 40.0 | Male |
| 1 | 13.0 | Male |
| 2 | 40.0 | Male |
| 3 | 40.0 | Male |
| 4 | 40.0 | Female |

查找每个性别分组的平均`hours-per-week`。

I[3]
```python
df_hpw_gender.groupby('gender').mean('hours-per-week')
```

O[3]

|  | hours-per-week |
| --- | --- |
| gender |  |
| Female | 36.410361 |
| Male | 42.428086 |

为每个性别分组的平均`hours-per-week`绘制一个`bar`（条形）图。

I[4]
```python
df_hpw_gender.groupby('gender').mean('hours-per-week').plot(kind='bar');
```

O[4]

![](img/image00727.jpeg)

### 重叠直方图

选择`Male`（男性）性别的记录。

I[5]
```python
df_hpw_gender_male = df_hpw_gender[df_hpw_gender.gender=='Male']
```

选择`Female`（女性）性别的记录。

I[6]
```python
df_hpw_gender_female = df_hpw_gender[df_hpw_gender.gender=='Female']
```

I[7]

*   定义一个图形，其行数和列数分别为 1 和 1。

*   图形的尺寸为 8x5 英寸。

*   通过`sharey`选项，所有子图共享相同的 y 轴刻度。这里，我们只有一个子图（因为行数和列数都是 1,1）；因此`sharey`选项是多余的。

```python
fig, ax_lst = plt.subplots(1,1,figsize=(8,5),sharey=True)
```

*   用`blue`（蓝色）绘制`Male`数据的直方图。

*   选择图表类型为`step`（阶梯图）。

*   选择图表的透明度为 60%。

*   `ax_lst`定义了绘制条形图的轴（或子图）。

```python
df_hpw_gender_male.hist(color='blue',ax=ax_lst,histtype='step',alpha=0.6);
```

*   用`green`（绿色）绘制`Female`数据的直方图，

*   选择类型为`step`，透明度为 60%。

```python
df_hpw_gender_female.hist(color='green',ax=ax_lst,histtype='step',alpha=0.6);
```

*   显示两个图表。

```python
plt.show()
```

O[7]

![](img/image00728.jpeg)

## 3.6 标签、图例和颜色

以下示例展示了`Label`（标签）、`Legends`（图例）和`colours`（颜色）选项的使用。

I[1]

*   使用`gender`对数据框进行分组。

*   计算每个分组的平均`education-num`和平均`hours-per-week`。

```python
df_grp=df.groupby('gender').mean()[['education-num','hours-per-week']]
```

*   显示数据框的前 5 行。

I[2]
```python
df_grp.head()
```

O[2]

|  | education-num | hours-per-week |
| --- | --- | --- |
| gender |  |  |
| Female | 10.035744 | 36.410361 |
| Male | 10.102891 | 42.428086 |

I[3]

*   定义一个图形，其行数和列数分别为 1 和 1。

*   此图形只有一个子图（由于我们只有一个子图，可以忽略此步骤）。我们可以定义具有多个子图的图形，以便在同一图形中绘制多个子图。

*   将图形尺寸设置为 8x5 英寸。

```python
fig, ax_lst = plt.subplots(1,1,figsize=(8,5))
```

*   绘制一个`bar`（条形）图，其中`education-num`为蓝色，`hours-per-week`为绿色。

*   将`legend`（图例）选项标记为`True`。

*   在子图（轴）`ax_lst`上绘制图表。

```python
df_grp.plot(kind='bar',color={'education-num':'blue','hours-per-week':'green'},legend=True,ax=ax_lst)
```

*   绘制一个图例框。它通过颜色提及图表的名称。

```python
plt.legend(loc='best');
```

*   显示图表。

```python
plt.show();
```

O[3]

![](img/image00729.jpeg)

### 男性和女性的每周工作小时数与年龄的关系

*   将`male`（男性）和`female`（女性）的记录存储在单独的数据框中。

I[4]
```python
df_age_hpw_male = df_age_hpw[df_age_hpw.gender=='Male']
```

I[5]
```python
df_age_hpw_female = df_age_hpw[df_age_hpw.gender=='Female']
```

I[6]

*   定义一个只有一个子图的画布（行数和列数分别为 1 和 1）。

*   图形的尺寸为 8x5 英寸。

```python
fig, ax_lst = plt.subplots(1,1,figsize=(8,5));
```

*   选择`male`数据框的前 100 条记录。

*   绘制`hours-per-week`与`age`的散点图。

*   `color_list`列决定了点的颜色。

*   此图表的标签是`Male`。

```python
df_age_hpw_male[:100].plot(x='age',y='hours-per-week',kind='scatter',ax=ax_lst,color=df_age_hpw_male[:100].color_list,label='Male');
```

*   选择前 100 条`female`记录并绘制散点图。

```python
df_age_hpw_female[:100].plot(x='age',y='hours-per-week',kind='scatter',ax=ax_lst,color=df_age_hpw_female[:100].color_list,label='Female');
```

*   将图例框放置在绘图区域的合适（最佳）位置。

```python
plt.legend(loc='best');
plt.show();
```

O[6]

![](img/image00730.jpeg)

## 3.7 总结

恭喜！

我们已经完成了这个关于数据可视化的长章节。我们有信心能够可视化数据，以理解其内在的趋势和关系。

在本章中，我们学习了以下概念。

1.  通过不同图表类型进行数据可视化：

    1.  折线图

    2.  面积图

    3.  条形图

    4.  直方图

    5.  概率密度直方图

    6.  高斯分布（kde）

2.  通过不同数据类型进行数据可视化：

    1.  一个或两个离散变量

    2.  一个或两个连续变量

    3.  一个连续变量和一个离散变量。

3.  使用选项处理图表的装饰：标签、图例和颜色。

## 3.8 术语和命令回顾

| 序号 | 术语 | 简要描述 |
| --- | --- | --- |
| 1 | `matplotlib` | 用于各种数据可视化功能的包。 |
| 2 | `pyplot` | `matplotlib`内部的子包。 |
| 3 | `pandas` | 用于处理表格格式数据框的包。 |
| 4 | `read_csv()` | 将`.csv`格式文件读入 Pandas 数据框。 |
| 5 | `head()` | 显示 Pandas 数据框的前 5 行。 |
| 6 | `tail()` | 显示 Pandas 数据框的后 5 行。 |
| 7 | `values` | 返回分类列的值。 |
| 8 | `index` | 返回 Pandas 数据框的索引。 |
| 9 | `str` | 将 Pandas 列转换为字符串对象。 |
| 10 | `strip()` | 从字符串中移除前导或尾随空格。 |
| 11 | `hist()` | 绘制直方图。 |
| 12 | `bins` | 直方图的分箱数量。 |
| 13 | `grid()` | 在图表中绘制网格线。 |
| 14 | `show()` | 显示（展示）图表。这是一个可选方法。 |
| 15 | `legend()` | 在图表的给定位置绘制图例框。 |
| 16 | `alpha` | 控制图表的透明度。 |
| 17 | `label` | 为图表命名。当有多个图表时很有用。 |
| 18 | `subplots()` | 将整个图表图形划分为不同的子图。 |
| 19 | `suptitle()` | 整个图形的标题。 |
| 20 | `color` | 设置图表的颜色。 |
| 21 | `sharey` | 所有子图使用相同的 y 轴刻度。 |
| 22 | `figsize` | 图表的图形尺寸，单位为英寸。 |
| 23 | `groupby()` | 按给定特征或列对数据进行分组。 |
| 24 | `count()` | 计算行数。与`groupby()`结合使用。 |
| 25 | `unstack()` | 展开数据。 |
| 26 | `len()` | 返回列表的长度。 |
| 27 | `arange()` | 返回一个数值（NumPy）序列范围。 |
| 28 | `loc[]` | 通过行索引和列名选择数据框的特定行和列。 |
| 29 | `iloc[]` | 通过行和列索引号选择数据框的特定行和列。 |
| 30 | `bar()` | 绘制`bar`（条形）图。 |
| 31 | `xticks()` | 在 x 轴上放置`tick`（刻度）标记。 |
| 32 | `rotation` | 将 x 轴刻度标记旋转到给定角度。 |



## 3.9 问题

1.  使用 `pandas` 和 `pydataset.data` 包：

    1.  将 `cake` 数据加载到 Pandas 数据框中。

    2.  使用 Pandas 的 `plot()` 方法绘制下面的折线图。

    ![](img/image00731.jpeg)

2.  使用 `matplotlib.pyplot` 的 `plot()` 为 `cake` 数据框绘制折线图。

    ![](img/image00732.jpeg)

    提示：

    1.  使用 `subplots()` 绘制一个空白画布。
    2.  选择食谱 `A` 的 `temperature`，并使用 `color='blue'`, `label='temperature'`, `linestyle='-.', alpha=0.6` 进行绘制。
    3.  选择食谱 `A` 的 `angle`，并使用 `color='green'`, `label='angle', alpha=0.6` 进行绘制。
    4.  使用第一步中 `subplots()` 生成的 `ax=axes_number` 将上述两个图保持在同一图形中。
    5.  使用 `legend()` 打印这两个折线图的名称。
    6.  使用 `set_title`, `set_xlabel` 和 `set_ylabel` 显示标题、x 轴标签和 y 轴标签文本。

3.  在下面的单个图形中，使用 `pandas` 的 `plot()` 方法为两个不同食谱 `A` 和 `B` 的 `angle` 绘制两个重叠的折线图。

    ![](img/image00733.jpeg)

    提示：

    1.  使用 `pyplot` 中的 `subplots` 创建一个包含一行一列、`figsize=(10,8)` 的图形。
    2.  选择食谱 `A` 的 `angle` 值，并将列名从 `angle` 重命名为 `A`。（这样图例会显示为 `A` - Pandas 的 `plot()` 方法会从列名中获取图例。）
    3.  在此选定的数据框上使用 `plot` 方法，设置 `kind='line'`, `ax=axis_number`（来自步骤 a）。
    4.  类似地，选择食谱 `B` 的 `angle` 值，重命名列并绘制。

4.  使用 `matplotlib` 的 `pyplot` 绘制下面的折线图。

    ![](img/image00734.jpeg)

    提示：

    1.  使用 `subplots(figsize=(10,8))`。
    2.  选择食谱 `A` 的 `angle`。
    3.  使用 `pyplot.plot()` 绘制 `angle` 值，设置 `color='blue', alpha=0.6, linewidth=1, label='A'`。
    4.  选择食谱 `B` 的 `angle`。
    5.  使用 `pyplot.plot()` 绘制 `angle` 值，设置 `color='green', alpha=0.6, linewidth=3, linestyle='--', label='B'`。
    6.  使用 `title()`, `xlabel()`, `ylabel()`, `legend()`, `grid()` 和 `show()` 查看折线图。

5.  为 `cake` 数据框中的 `temperature` 和 `angle` 创建下面的条形图。

    ![](img/image00735.jpeg)

    提示：

    1.  使用 `groupby('recipe')` 选择 `angle` 和 `temperature` 的平均值。
    2.  选定的表格将如下所示：

    | | temperature | angle |
    | --- | --- | --- |
    | recipe | | |
    | A | 200.0 | 33.122222 |
    | B | 200.0 | 31.644444 |
    | C | 200.0 | 31.600000 |

    3.  使用 `pandas` 的 `plot()` 方法，设置 `kind='bar'` 来显示条形图。

6.  运行下面的脚本，并查看使用 `matplotlib.pyplot` 包绘制的条形图。

    1.  这个条形图的颜色与使用 `pandas` 的 `plot()` 方法创建的条形图的颜色有什么区别？
    2.  你是否观察到用于显示标题、x 轴标签和 y 轴标签文本的命令有相似之处？

    ```python
    # 使用 pyplot plot() 绘制条形图
    labels = list(df_temp_angle.index)
    x = np.arange(len(labels))
    print(labels)
    print(x)
    ```

    ```
    ['A', 'B', 'C']
    [0 1 2]
    ```

    ```python
    x = x - x_separation / 2
    ```

    ```
    array([-0.2,  0.8,  1.8])
    ```

    ```python
    x_separation = 0.2
    plt.bar(x=x - x_separation / 2, height=df_temp_angle['temperature'], width=0.2, color='blue', alpha=0.6, label='temperature')
    plt.bar(x=x + x_separation / 2, height=df_temp_angle['angle'], width=0.2, color='green', alpha=0.6, label='angle')
    plt.title('Temperature and angle using pyplot bar()')
    plt.xlabel('Recepies')
    plt.ylabel('Temperature and Angle Values')
    plt.legend(loc='best')
    plt.xticks(x, labels, rotation=90)
    plt.show()
    ```

7.  绘制数据框 `cake` 中变量 `angle` 的直方图。

    ![](img/image00736.jpeg)

    提示：

    1.  在数据框的 `angle` 特征上使用 `hist()`，设置 `bins=20, color='green', alpha=0.6`。
    2.  使用 `title()`, `xlabel()`, `ylabel()` 和 `show()` 查看图表。

8.  使用下面的脚本使用 `pyplot` 包绘制直方图。

    ```python
    plt.hist(df.angle, bins=20, color='blue', alpha=0.6)
    plt.title('Histogram of Angle using plt.hist()')
    plt.xlabel('Angle values')
    plt.grid()
    plt.ylabel('Counts')
    ```

9.  为 `cake` 数据框的 `angle` 特征绘制概率分布图。预期图表如下。

    ![](img/image00737.jpeg)

    提示：

    1.  从数据框中选择 `angle` 特征。
    2.  使用 `pandas` 的 `hist()` 方法，设置 `density=True, bins=20, color='green', alpha=0.6` 来绘制概率分布直方图。

10. 运行下面的脚本，使用 `matplotlib.pyplot` 包查看概率分布图。

    1.  你是否观察到直方图条形边缘的颜色？
    2.  你是否观察到直方图条形的填充颜色（`'blue'`）？
    3.  尝试使用选项 `fill=0` 绘制相同的直方图。你观察到了什么？

    ```python
    plt.hist(df.angle, density=True, bins=20, edgecolor='red', alpha=0.6, fill='blue')
    # 边缘颜色：ec
    plt.title('Density Histogram of Angle using pyplot')
    plt.xlabel('Values of Angle')
    plt.ylabel('Probability')
    plt.grid()
    plt.show()
    ```

11. 下面的脚本有一些空白。它绘制了 `cake` 数据框中 `angle` 特征的多个密度直方图。请填写空白并运行脚本以创建如下所示的图表。

    ```python
    fig, ax = plt.subplots(nrows=1, ncols=2, figsize=(14, 8))
    df.angle.plot(kind=<BLANK>, color=('grey'), alpha=0.6, ax=ax[0], sharey=True, ec='blue', density='True')
    df.angle.plot(kind=<BLANK>, color=('red'), sharey=True, ax=ax[0])
    # 多个分布
    df[df.recipe == 'A'].angle.plot(kind=<BLANK>, color=('blue'), alpha=0.6, sharey=True, ax=ax[1], label='A')
    df[df.recipe == 'B'].angle.plot(kind=<BLANK>, color=('green'), alpha=0.6, sharey=True, ax=ax[1], label='B')
    df[df.recipe == 'C'].angle.plot(kind=<BLANK>, color=('purple'), alpha=0.6, sharey=True, ax=ax[1], label='C')
    plt.legend()
    plt.show()
    ```

    ![](img/image00738.jpeg)

12. 编写一个脚本，使用 `pandas` 的 `plot()` 方法为 `cake` 数据框绘制下面的散点图。

    ![](img/image00739.jpeg)

    提示：

    1.  使用 `subplots()` 创建一个大小为 `(10,6)` 的图形。
    2.  选择食谱 `A` 的 `angle`，并使用 `plot()` 方法，设置 `x='angle', y='temperature', kind='scatter', color='blue', alpha=0.6, label='A', ax=axis_number`（来自步骤 a）。
    3.  类似地，分别使用 `color='green'` 和 `color='pink'` 绘制食谱 `B` 和 `C` 的 `angle`。

13. 运行以下脚本，查看使用 `matplotlib.pyplot` 包创建的散点图。

    ```python
    plt.subplots(figsize=(10, 6))
    plt.scatter(x=df[df.recipe == 'A']['angle'], y=df[df.recipe == 'A']['temperature'], color='blue', alpha=0.6, label='A')
    plt.scatter(x=df[df.recipe == 'A']['angle'], y=df[df.recipe == 'A']['temperature'], color='blue', alpha=0.6, label='A')
    plt.scatter(x=df[df.recipe == 'A']['angle'], y=df[df.recipe == 'A']['temperature'], color='pink', alpha=0.6, label='A')
    plt.title('Scatter plot between temperature and angle using pyplot')
    plt.xlabel('Angle')
    plt.ylabel('Temperature')
    plt.legend()
    plt.show()
    ```

14. 探索性问题

    从内置包中加载样本数据 `AirPassengers`，并执行以下步骤。

    1.  查找 `time` 和 `AirPassengers` 列的均值、标准差。
    2.  绘制 `AirPassengers` 列的直方图。
    3.  在数据框上应用以下命令以按 `time` 绘制 `AirPassengers`。

    ```python
    plot('time', 'AirPassengers')
    ```

## 3.10 接下来是什么？



既然我们已经能够可视化数据，并且了解了 Python 的编程流程和控制结构，我们将在下一章学习处理数值数据所需的工具。这对于所有数据分析师和数据科学家了解数值数据处理工具（`NumPy`）至关重要。`NumPy`包在数据分析领域被称为“瑞士军刀”。我们必须学会使用这个工具。

现在，让我们深吸一口气，跳入`NumPy`的竞技场。

让我们开始吧。

# 4 数值运算

![一把吉他](img/image00740.jpeg)

数据科学家或分析师会对数据执行各种数值运算。本章将帮助我们学习：

- 用于数值数据转换的`NumPy`包，
- 对`NumPy`数组进行排序、子集选择、切片和索引，
- 聚合数据以汇总信息，
- 以及数组上的各种操作。

## 4.1 NumPy 包简介

Python 中的所有数值运算都使用`numpy`包。数据分析师或数据科学家必须了解`numpy`包。日常的数据转换和提取活动需要这个包。

以下脚本导入`numpy`包。

```python
I[1] Import numpy as np
```

*   以别名`np`导入`numpy`包。

以下示例脚本显示了关于 Python 对象`np`的更多信息。

```python
I[2] np.info(np) or help(np)
```

*   显示关于`NumPy`的“帮助信息”。

要获取关于`NumPy`数组的信息。

```python
I[3] np.info(np.array) or help(np.array)
```

*   显示关于`NumPy`数组的“帮助信息”。

## 4.2 创建数组

导入`NumPy`包

```python
I[1] import numpy as np
```

*   以别名`np`导入`numpy`包。

创建示例`NumPy`数组

```python
I[2] a=np.array([10,20,30])
```
定义一个一维数组。

```python
I[3] b=np.array([[10,20,30],[40,50,60]])
```

*   定义一个包含两行的二维数组。

```python
I[4] c=np.array([(10.5,12.3,14.2),(4.0,6.0,8.0),(2.5,3.4,6.7)])
```

*   定义一个包含三行的二维数组。

显示`NumPy`数组的元素

```python
I[5] a
```

```
O[5] array([10, 20, 30])
```
显示`a`的元素。

![实心填充的拼图](img/image00741.jpeg)
```python
I[6] b
```

```
O[6] array([[10, 20, 30],
           [40, 50, 60]])
```
显示`b`的元素。

```python
I[7] c
```

```
O[7]
array([[10.5, 12.3, 14.2],
       [ 4. ,  6. ,  8. ],
       [ 2.5,  3.4,  6.7]])
```
显示`c`的元素。

显示元素的类型。

```python
I[8] a.dtype
```
显示`a`的数据类型。

```
O[8] dtype('int32')
```
元素的类型是“整数”。

```python
I[9] b.dtype
```
显示`b`的数据类型。

```
O[9]  dtype('int32')
```
`b`的元素类型是“整数”。

```python
I[10] c.dtype
```
显示`c`的数据类型。

```
O[10] dtype('float64')
```
元素的类型是“浮点数”。

我们也可以在定义`NumPy`数组时指定数据类型。

```python
I[11] a=np.array([10,20,30],dtype=float)
```

*   数组定义脚本中包含数据类型参数。

## 4.3 获取数组信息

```python
I[1] b.shape
```
获取数组的维度。

![ ](img/image00742.jpeg)
```
O[1] (2,3)
```

*   行数 = 2，列数 = 3。
*   这是一个二维数组，因为它有两个维度：行和列。

```python
I[2] b.shape[0]
```
显示行数。

```
O[2] 2
```
数组`b`有 2 行。

```python
I[3] b.shape[1]
```
返回列数。

```
O[3] 3
```
数组`b`有 3 列。

```python
I[4] len(b)
```
返回总行数。

```
O[4] 2
```
`b`总共有 2 个子列表。

```python
I[5] b.ndim
```
返回数组的维度数。

```
O[5] 2
```
`b`有两个维度（行和列）。

```python
I[6] b.dtype
```
显示数组中元素的数据类型。

```
O[6] dtype('int32')
```
数据类型是“整数”。

```python
I[7] b.dtype.name
```
`dtype`的`name`属性。

```
O[7] 'int32'
```

```python
I[8] b_float=b.astype(float)
```

*   将元素的类型从“整数”转换为“浮点数”。

```python
I[9] b_float
```
显示数组`b_float`的元素。

```
O[9]
array([[10., 20., 30.],
       [40., 50., 60.]])
```

```python
I[10] b_float.astype(int)
```
将元素的数据类型转换为“整数”。

```
O[10]
array([[10, 20, 30],
       [40, 50, 60]])
```

## 4.4 复制数组

我们可以通过以下两种选项将变量复制到另一个变量：

- 使用引用复制：为变量分配另一个名称，但指向相同的内存位置，
- 值复制：将变量的值复制到不同的内存位置，并使用另一个变量名。

默认情况下，Python 使用第一个选项复制变量，即“使用引用复制”。

以下脚本展示了一些复制操作。

使用引用复制

复制到一个变量，但引用相同的内存位置。

```python
I[1] b_copy_same_location = b
```
使用引用复制。

```python
I[2] b_copy_same_location
```
显示数组的元素。

```
O[2]
array([[10, 20, 30],
       [40, 50, 60]])
```

更新值

更改`b_copy_same_location`中一个元素的值。

```python
I[3] b_copy_same_location[0,0]=55
```
将值更改为 55。

```python
I[4] #此更改将反映到‘b’和‘b_copy_same_location’两者。
```

```python
I[5] print(b_copy_same_location)
```
显示更新后的数组。

```
O[5]
[[55 20 30]
[40 50 60]]
```

让我们检查上述赋值操作是否更改了原始元素`b`的值。

```python
I[6] print(b)
```
显示原始变量`b`。

*   这里，对`b_copy_same_location`的赋值操作也更改了原始变量`b`。
*   这是因为变量`b_copy_same_location`和`b`都引用相同的内存位置。

```
O[6]
[[55 20 30]
[40 50 60]]
```

数组的视图

```python
I[7] b_view = b.view()
```

```python
I[8] b_view
```

```
O[8]
array([[55, 20, 30],
       [40, 50, 60]])
```

对`b_view`中任何元素的修改都会同时更改`b`和`b_view`变量。

```python
I[9] b_view[0,0]=66
```

```python
I[10] b_view
```

```
O[10]
array([[66, 20, 30],
       [40, 50, 60]])
```

显示数组`b`的元素。

```python
I[11] b
```

```
O[11]
array([[66, 20, 30],
       [40, 50, 60]])
```

值复制

让我们练习复制变量的第二种选项。

```python
I[12] b_deep_copy_1 = np.copy(b)
```

*   请注意`copy()`方法。
*   使用`copy()`创建数组的`deep_copy`（深拷贝）。
*   对`deep_copy`的任何更改将仅反映在`deep_copy`中。
*   源（原始）数组将保持不变。

```python
I[13] b_deep_copy_1
```

![打印机轮廓](img/image00743.jpeg)
```
O[13]
array([[66, 20, 30],
       [40, 50, 60]])
```

将元素(0,0)更新为 77。

```python
I[14] b_deep_copy_1[0,0]=77
```

显示数组的元素以检查第一个元素。

```python
I[15] b_deep_copy_1
```

```
O[15]
array([[77, 20, 30],
       [40, 50, 60]])
```

显示原始数组`b`的元素，以检查上述赋值操作是否也更新了其第一个元素。

数组`b`保持不变。

![实心填充的打印机](img/image00744.jpeg)
```python
I[16] b
```

```
O[16]
array([[66, 20, 30],
       [40, 50, 60]])
```

复制的附加练习

我们将在下面执行一些更多的“复制”练习以扩展此练习。

创建原始数组`b`的深拷贝。

```python
I[17] b_deep_copy_2 = b.copy()
```

显示原始数组`b`的元素。

```python
I[18] b
```

```
O[18]
array([[66, 20, 30],
       [40, 50, 60]])
```

显示复制数组`b_deep_copy_2`的元素。

```python
I[19] b_deep_copy_2
```

```
O[19]
array([[66, 20, 30],
       [40, 50, 60]])
```

更新复制数组`b_deep_copy_2`的元素(0,0)。

```python
I[20] b_deep_copy_2[0,0]=88
```

显示更新后的数组`b_deep_copy_2`。此数组的第一个元素具有更新后的值‘88’。

```python
I[21] b_deep_copy_2
```

```
O[21]
array([[88, 20, 30],
       [40, 50, 60]])
```

显示原始数组`b`的元素。我们观察到`b`保持不变。

```python
I[22] b
```

```
O[22] array([[66, 20, 30], [40, 50, 60]])
```

## 4.5 数组排序

排序操作有助于将数据排列成升序或降序。

导入`NumPy`包

```python
I[1] import numpy as np
```
以别名`np`导入`numpy`包。

定义数组

定义一个包含数值的数组`a`。请注意，`NumPy`数组内部是一个包含多个子列表的列表。

```python
I[2] a = np.array([[12,13,16,14,15],[62,63,66,64,65],[32,33,36,34,35],[52,53,56,54,55]])
```

显示元素

显示`a`的元素。

```python
I[3] a
```

![ ](img/image00745.jpeg)
```
O[3]
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55]])
```

对数组排序

对数组`a`应用`sort()`方法。

```python
I[4] a.sort()
```



默认情况下，`sort()` 方法按列方向以升序对数组进行排序。

```
I[5] a

O[5]

array([[12, 13, 14, 15, 16],

       [62, 63, 64, 65, 66],

       [32, 33, 34, 35, 36],

       [52, 53, 54, 55, 56]])
```

默认情况下，`axis=-1` 选项表示按最后一个维度对元素进行排序；在此例中，最后一个维度是“列”。

```
I[6] a.sort(axis=-1)  # This is same as 'a.sort()'.

I[7] a

O[7]:

array([[12, 13, 14, 15, 16],

       [62, 63, 64, 65, 66],

       [32, 33, 34, 35, 36],

       [52, 53, 54, 55, 56]])
```

如果存在多个维度，我们可以指定 `axis = 0` 按行排序，`axis=1` 按列排序，`axis=2` 按下一个后续维度排序。

```
I[8] a.sort(axis=1)  # Sorts by column.

I[9] a

O[9]

array([[12, 13, 14, 15, 16],

       [62, 63, 64, 65, 66],

       [32, 33, 34, 35, 36],

       [52, 53, 54, 55, 56]])
```

```
I[10] a.sort(axis=0) # Sorts by row.

I[11] a

O[11]

array([[12, 13, 14, 15, 16],

       [32, 33, 34, 35, 36],

       [52, 53, 54, 55, 56],

       [62, 63, 64, 65, 66]])
```

## 4.6 算术运算

NumPy 包使我们能够轻松执行算术运算。使用 NumPy 包，我们执行数值运算的方式与执行标量变量运算的方式相同。

例如：运算 `5 + 9` 将两个标量数字 5 和 9 相加。

而两个数组的“加法”则需要将数组的每个标量元素相加。这需要一个循环算法。

NumPy 的加法简化了此操作。我们现在可以像两个标量数字相加（`C = A + B`）一样将两个数组相加。

![](img/image00746.jpeg)

我们将对 NumPy 数组进行一些算术运算练习。

### 4.6.1 加法、减法、乘法和除法

**导入**

```
I[1] import numpy as np # imports 'numpy' package as alias 'np'.
```

**定义**

定义第一个 NumPy 数组

```
I[2] a = np.array([[12,13,16,14,15], [62,63,66,64,65], [32,33,36,34,35], [52,53,56,54,55], [82,83,86,84,85]])
```

定义第二个 NumPy 数组。

```
I[3] b = np.array([[5,23,56,64,45], [72,33,16,24,85], [12,43,66,54,35], [32,23,56,44,85], [62,13,26,44,65]])
```

定义第三个 NumPy 数组。

![](img/image00747.jpeg)

```
I[4] c = np.array([6,9,8,4,2])
```

将两个 NumPy 数组相加。

```
I[5] a+b

O[5]

array([[ 17,  36,  72,  78,  60],

       [134,  96,  82,  88, 150],

       [ 44,  76, 102,  88,  70],

       [ 84,  76, 112,  98, 140],

       [144,  96, 112, 128, 150]])
```

使用 NumPy 方法 `add()` 将两个 NumPy 数组相加。

```
I[6]  np.add(a,b)

O[6]

array([[ 17,  36,  72,  78,  60],

       [134,  96,  82,  88, 150],

       [ 44,  76, 102,  88,  70],

       [ 84,  76, 112,  98, 140],

       [144,  96, 112, 128, 150]])
```

**减法**

```
I[7] a-b

O[7]

array([[  7, -10, -40, -50, -30],

       [-10,  30,  50,  40, -20],

       [ 20, -10, -30, -20,   0],

       [ 20,  30,   0,  10, -30],

       [ 20,  70,  60,  40,  20]])
```

使用 NumPy 方法 `subtract()` 对两个 NumPy 数组执行减法操作。

```
I[8] np.subtract(a,b)

O[8]

array([[  7, -10, -40, -50, -30],

       [-10,  30,  50,  40, -20],

       [ 20, -10, -30, -20,   0],

       [ 20,  30,   0,  10, -30],

       [ 20,  70,  60,  40,  20]])
```

**乘法和除法**

```
I[9] a*b # multiplies matrices element-wise.

O[9]

array([[  60,  299,  896,  896,  675],

       [4464, 2079, 1056, 1536, 5525],

       [ 384, 1419, 2376, 1836, 1225],

       [1664, 1219, 3136, 2376, 4675],

       [5084, 1079, 2236, 3696, 5525]])
```

使用 `multiply()` 方法执行两个 NumPy 数组的乘法。

```
I[10] np.multiply(a,b)

O[10]

array([[  60,  299,  896,  896,  675],

       [4464, 2079, 1056, 1536, 5525],

       [ 384, 1419, 2376, 1836, 1225],

       [1664, 1219, 3136, 2376, 4675],

       [5084, 1079, 2236, 3696, 5525]])
```

```
I[11] np.matmul(a,b)

O[11]

array([[ 2566,  1910,  3110,  3220,  4370],

       [11716,  8660, 14110, 14720, 20120],

       [ 6226,  4610,  7510,  7820, 10670],

       [ 9886,  7310, 11910, 12420, 16970],

       [15376, 11360, 18510, 19320, 26420]])
```

将一个 NumPy 数组除以另一个 NumPy 数组。

```
I[12] a/b # returns element-wise division of two matrices.

O[12]

array([[2.40, 0.56, 0.28, 0.21, 0.33],

       [0.86, 1.90, 4.12, 2.66, 0.76],

       [2.66, 0.76, 0.54, 0.62, 1.00],

       [1.62, 2.30, 1.00, 1.22, 0.64],

       [1.32, 6.38, 3.30, 1.90, 1.30]])
```

使用 `divide()` 方法执行 NumPy 数组除法操作。

```
I[13] np.divide(a,b) # returns element-wise division of two matrices.

O[13]

array([[2.40, 0.56, 0.28, 0.21, 0.33],

       [0.86, 1.90, 4.12, 2.66, 0.76],

       [2.66, 0.76, 0.54, 0.62, 1.00],

       [1.62, 2.30, 1.00, 1.22, 0.64],

       [1.32, 6.38, 3.30, 1.90, 1.30]])
```

**取模**

`a` 和 `b` 的取模。它逐元素计算除法后的余数。

```
I[14] a%b  # returns element-wise 'mod' (remainder).

O[14]

array([[ 2, 13, 16, 14, 15],

       [62, 30,  2, 16, 65],

       [ 8, 33, 36, 34,  0],

       [20,  7,  0, 10, 55],

       [20,  5,  8, 40, 20]], dtype=int32)
```

使用 `mod()` 方法。

```
I[15] np.mod(a,b) # returns element-wise 'mod' (remainder).

O[15]

array([[ 2, 13, 16, 14, 15],

       [62, 30,  2, 16, 65],

       [ 8, 33, 36, 34,  0],

       [20,  7,  0, 10, 55],

       [20,  5,  8, 40, 20]], dtype=int32)
```

**形状**

以行数和列数的形式显示 NumPy 数组的形状。

```
I[16] print('shape of a =',a.shape, 'shape of c=',c.shape)

O[16] shape of a = (5, 5) shape of c= (5,)
```

### 4.6.2 指数、对数、正弦和余弦

![](img/image00749.jpeg)

```
I[1] c  # displays values of 'c'.

O[1]  array([6, 9, 8, 4, 2])
```

```
I[2] np.exp(c) # calculates c's exponential element-wise.

O[2]

array([4.034e+02, 8.103e+03, 2.980e+03, 5.459e+01, 7.389e+00])
```

```
I[3] np.exp(c).round(decimals=-1)

O[3]

array([ 400., 8100., 2980.,   50.,   10.])
```

```
I[4] np.log(c).round(decimals=2)

O[4]  array([1.79, 2.2 , 2.08, 1.39, 0.69])
```

```
I[5] np.log10(c) # returns c's base 10 logarithm.

O[5]  array([0.778, 0.954, 0.903, 0.602, 0.301])
```

```
I[6] np.log2(c) # returns base 2 logarithm.

O[6]  array([2.584, 3.169 , 3.000 , 2.000 , 1.000 ])
```

**正弦和余弦**

```
I[7] np.sin(c).round(2) 

O[7] array([-0.28,  0.41,  0.99, -0.76,  0.91])
```

```
I[8] np.cos(c).round(2)

O[8] array([ 0.96, -0.91, -0.15, -0.65, -0.42])
```

### 4.6.3 实用的线性代数运算

**点积**

```
I[1] c = np.array([6,9,8,4,2]) # defines an array (a vector).

I[2] d = np.array([2,3,4,5,6]) # defines another array (a vector).

I[3] c.dot(d)

O[3] 103
```

**向量的长度**

```
I[4] np.sqrt(c.dot(c)) # returns length of the vector 'c'.

O[4] 14.177
```

### 4.6.4 RMSE

两个向量之间的均方根误差。

![](img/image00750.jpeg)

```
I[1]  c-d # finds difference between two vectors.

O[1] array([ 4,  6,  4, -1, -4])
```

```
I[2] np.square(c-d) # gets squares of two vectors' differences.

O[2] array([16, 36, 16,  1, 16], dtype=int32)
```

```
I[3] rmse=np.sqrt(np.mean(np.square(c-d))) # calculates rmse.

rmse # displays rmse.

O[3] 4.123 # Root mean squared Error.
```

### 4.6.5 MAE（平均绝对误差）

两个向量之间的平均绝对误差（MAE）

![](img/image00751.jpeg)

```
I[1] c-d # finds two arrays' differences of element.

O[1]  array([ 4, 6, 4, -1, -4])
```

```
I[2] np.abs(c-d) # gets absolute values of the differences.

O[2] array([4, 6, 4, 1, 4])
```

```
I[3] np.mean(np.abs(c-d)) # gets the absolute value's mean.

O[3] 3.8
```

**两个向量之间的余弦相似度**

![](img/image00752.gif)

```
I[4] c.dot(d) # performs two vectors' dot product.

O[4] 103
```

```
I[5] c.dot(c)
```



## 4.7 NumPy 数组的广播

NumPy 数组的广播特性使得对维度不匹配的数组进行操作成为可能。

在我们的示例中，数组 `a` 的维度是 (5x5)，数组 `c` 的维度是 (1x5)。根据加法和减法的基本原则，参与这些运算的两个数组必须具有相同的维度。

然而，NumPy 包可以对维度不同的数组执行加法和减法。如果我们从 `a` 中减去 `c`，该操作会从 (5x5) 维度的数组中减去 (1x5) 维度的数组。在此过程中，NumPy 包会通过将数组 `c` 的第一行重复 5 次，在内部将其维度从 (1x5) 转换为 (5x5)。换句话说，该操作会逐行地将单行 (1x5) 数组 `c` 从 `a` 的每一行中减去。

通过练习下面的示例，广播的概念将变得清晰。

![](img/image00753.jpeg)

### 减法

```python
I[1]: a-c
```

*   尽管数组 `c` 的维度与数组 `a` 的维度不匹配，但广播特性使其成为合法操作。

```python
O[1]
array([[ 6,  4,  8, 10, 13],
       [56, 54, 58, 60, 63],
       [26, 24, 28, 30, 33],
       [46, 44, 48, 50, 53],
       [76, 74, 78, 80, 83],
       [86, 84, 88, 90, 93]])
```

### 加法

```python
I[2] a+c
```

*   广播特性有助于将 `c` 的一行加到 `a` 的每一行。

```python
O[2]
array([[ 18,  22,  24,  18,  17],
       [ 68,  72,  74,  68,  67],
       [ 38,  42,  44,  38,  37],
       [ 58,  62,  64,  58,  57],
       [ 88,  92,  94,  88,  87],
       [ 98, 102, 104,  98,  97]])
```

![](img/image00747.jpeg)

### 除法

```python
I[3] a/c
```

*   逐元素除以 `a` 的每一行与 `c` 的一行。

```python
O[3]
array([
[ 2.00, 1.44, 2.00,  3.50, 7.50],
[10.33, 7.00,  8.25, 16.00, 32.50],
[ 5.33, 3.66, 4.50,   8.50, 17.50],
[ 8.66, 5.88, 7.00, 13.50, 27.50],
[13.66, 9.22, 10.75,  21.00, 42.50],
[15.33, 10.33,12.00,  23.50, 47.50]
])
```

### 乘法

```python
I[4] a*c
```

*   逐元素将 `a` 的每一行与 `c` 的一行相乘。

```python
O[4]
array([[ 72, 117, 128,  56,  30],
       [372, 567, 528, 256, 130],
       [192, 297, 288, 136,  70],
       [312, 477, 448, 216, 110],
       [492, 747, 688, 336, 170],
       [552, 837, 768, 376, 190]])
```

## 4.8 向量与数组

只有一行或一列的单维数组被称为向量。术语“向量”源自数学分支“线性代数”。

![](img/image00754.jpeg)

```python
I[1] d=np.array([5,5])
```

*   数组 `d` 是单维的。
*   它只有一行维度。
*   这类单维数组被称为向量。

```python
I[2] d.shape
```

显示数组 `d` 的形状。

```python
O[2] (2,)
```

*   它有两行，
*   但没有列维度。
*   在数学运算（即矩阵乘法或转置）中使用它时必须小心，因为 Python 会根据公式中其他操作数的形状，以任何形式（行向量或列向量）表示这些向量。
*   因此，建议在执行数学运算时将向量转换为二维矩阵（行和列）。

```python
I[3]  d.T.shape
```

*   尽管我们对向量进行了转置（使用 `.T` 属性），但向量的形状保持不变。
*   它仍然是 (2,)。
*   这与我们的预期相反——预期的维度是 (,2)。
*   因此，将向量转换为二维数组是安全的。

```python
O[3] (2,)
```

### 形状

让我们检查 `a` 和 `d` 的当前形状。我们将在接下来的练习中使用它们。

```python
I[4] print('shape of a=',a.shape,'shape of d=',d.shape)
```

```python
O[4] shape of a= (5, 5) shape of d= (2,)
```

### 转换维度

```python
I[5]
d=d.reshape(2,1)
```

*   `reshape()` 方法将数组 `d` 的形状从 (2,) 更改为 (2,1)。
*   它将现有数组转换为具有新形状的数组。

数组 `d` 现在有两个维度（行和列）。

```python
I[6] d.shape
```

```python
O[6] (1, 2)
```

它有一行和两列。它有两个维度。

## 4.9 子集、切片、索引

通常，我们需要获取整个数据的一个较小部分（子集），用于数据转换、数据选择和可视化。以下示例展示了这些操作。

我们将使用之前定义的数组 `a`。

```python
I[1] a
```

显示 `a` 的元素。

```python
O[1]
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55],
       [82, 83, 86, 84, 85]])
```

### 行选择

选择索引为 2 的行。注意：数组的索引从 0 开始。

```python
I[2] a[2]
```

```python
O[2] array([32, 33, 36, 34, 35])
```

### 列选择

选择索引为 2 的列。它将选择第 3 列。

```python
I[3] a[:,2]
```

```python
O[3] array([16, 66, 36, 56, 86])
```

选择所有元素。

```python
I[4] a[:]
```

```python
O[4]
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55],
       [82, 83, 86, 84, 85]])
```

### 行和列选择

选择行索引 0,1 和列索引 0,1 和 2。

```python
I[5] a[:2,:3]
```

```python
O[5]
array([[12, 13, 16],
       [62, 63, 66]])
```

选择行索引 0 和 1。

```python
I[6] a[0:2]
```

选择索引从 0 到 2-1=1 的行。

```python
O[6]
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65]])
```

选择行索引 2,3 和列索引 3,4。

```python
I[7] a[2:4,3:5]
```

```python
O[7]
array([[34, 35],
       [54, 55]])
```

### 最后一行和最后一列

选择数组 `a` 的最后一行。

```python
I[8] a[-1]
```

```python
O[8] array([82, 83, 86, 84, 85])
```

选择最后一列。

```python
I[9] a[:,-1]
```

```python
O[9] array([15, 65, 35, 55, 85])
```

选择所有行，列索引从“倒数第 3 个”到“倒数第 2 个”。

```python
I[10] a[:,-3:-1]
```

```python
O[10]
array([[16, 14],
       [66, 64],
       [36, 34],
       [56, 54],
       [86, 84]])
```

*   它以相反的顺序选择了列。

### 反向顺序选择

选择所有行，列从最后一个 (-1) 到“倒数第 5 个索引”。这里，列索引从最后一个位置开始递增 1（从第一个位置开始递减）。此操作反转行或列的顺序。

```python
I[11] a[:,-1:-5:-1]
```

```python
O[11]
array([
[15, 14, 16, 13],
[65, 64, 66, 63],
[35, 34, 36, 33],
[55, 54, 56, 53],
[85, 84, 86, 83]])
```

列是反向顺序的。

### 跳跃选择

选择所有行，列从最后一个 (-1) 到第 5 个索引（从最后一个开始）。这里，列索引从最后一个位置开始递增 2。

```python
I[12] a[:,-1:-5:-2]
```

```python
O[12]
array([[15, 16],
       [65, 66],
       [35, 36],
       [55, 56],
       [85, 86]])
```

### 第一行

选择第一行。

```python
I[13] a[0]
```

```python
O[13] array([12, 13, 16, 14, 15])
```

### 第一行反向顺序

从最后一个元素开始，按反向顺序选择元素。

```python
I[14] a[0][-1:0:-1]
```

```python
O[14] array([15, 14, 16, 13])
```

### 布尔索引

创建布尔索引。

```python
I[15] a> 50
```

```python
O[15]
array([[False, False, False, False, False],
[ True, True, True, True, True],
       [False, False, False, False, False],
[ True, True, True, True, True],
[ True, True, True, True, True]])
```

### 基于值选择

选择值大于 50 的元素。

```python
I[16] a[a>50]
```

```python
O[16] array([62,63,66,64,65,52,53,56,54,55,82,83,86,84,85])
```

## 4.10 聚合操作

聚合操作有助于从数据中提取摘要信息。例如，它从 NumPy 数组中按行或列提取“求和”或“平均值”。

以下示例将详细处理聚合选项。

### 示例数组

```python
I[1] a
```

显示 `a` 的所有元素。

```python
O[1]
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
```



# NumPy 数组操作

## 求和

获取所有元素的总和。

`I[2]` `a.sum()`

`O[2]` `1250`

## 选择子数组

从主数组 `a` 中选择一个子数组。

`I[3]` `a_sub=a[0:3,:2]`

`I[4]` `a_sub`

`O[4]`

```
array([[12, 13],
       [62, 63],
       [32, 33]])
```

## 列向求和

计算数组 `a_sub` 的列向总和。

`I[5]` `a_sub.sum(axis=0)` 获取列向总和。

`O[5]` `array([106, 109])` 两列的两个总和。

## 行向求和

计算数组 `a_sub` 的行向总和。

`I[6]` `a_sub.sum(axis=1)` 返回行向总和。

`O[6]` `array([ 25, 125,  65])` 三行的三个总和。

## 最大值

从数组 `a_sub` 中找到最大值。

`I[7]` `a_sub.max()`

`O[7]` `63`

找到每列的最大元素（列向最大值操作）。

`I[8]` `a_sub.max(axis=0)`

`O[8]` `array([62, 63])` 两列的两个最大值。

返回每行的最大元素（行向最大值操作）。

`I[9]` `a_sub.max(axis=1)`

`O[9]` `array([13, 63, 33])` 三行的三个最大值。

## 最小值

返回此数组所有元素的最小值。

`I[10]` `a_sub.min()`

`O[10]` `12`

获取每列的最小元素。

`I[11]` `a_sub.min(axis=0)`

`O[11]` `array([12, 13])` 两列的两个最小值。

获取每行的最小元素。

`I[12]` `a_sub.min(axis=1)`

`O[12]` `array([12, 62, 32])` 三行的三个最小值。

## 显示元素

显示数组 `a_sub` 的元素。

`I[13]` `a_sub`

`O[13]`

```
array([[12, 13],
       [62, 63],
       [32, 33]])
```

## 数组索引

从数组 `a_sub` 中找到最大值的索引。

`I[14]` `a_sub.argmax()`

*   显示最大值的索引。
*   它将数组展平为单个列表以找到最大值的索引。
*   在此示例中，最大值 63 位于第 3 个索引。
*   元素的索引为：0->12, 1->13, 2->62, 3->63。

`O[14]` `3`

## 列向最大值索引

找到每列最大值的索引。

`I[15]` `a_sub.argmax(axis=0)` 列向操作

`O[15]` `array([1, 1], dtype=int64)`

*   第 1 列的第 2 个元素（索引 1）具有最大值。
*   第 2 列的第 2 个元素（索引 1）具有最大值。

## 行向最大值索引

找到每行最大值的索引。

`I[16]` `a_sub.argmax(axis=1)` 行向操作

`O[16]` `array([1, 1, 1], dtype=int64)`

*   第 1 行的第 2 个元素（索引 1）具有最大值。
*   第 2 行的第 2 个元素（索引 1）具有最大值。
*   第 3 行的第 2 个元素（索引 1）具有最大值。

## 平均值

找到数组 `a_sub` 的平均值。

`I[17]` `a_sub.mean()`

`O[17]` `35.83`

### 中位数

找到数组 `a_sub` 的中位数。

`I[18]` `np.median(a_sub)`

`O[18]` `32.50`

### 标准差

找到数组 `a_sub` 的标准差。

`I[19]` `np.std(a_sub)`

`O[19]` `20.55`

## 行向平均值

计算每行的平均值。

`I[20]` `a_sub.mean(1)` 获取每行的平均值。

`O[20]` `array([12.5, 62.5, 32.5])`

*   它有三行的三个平均值。

## 列向平均值

计算每列的平均值。

`I[21]` `a_sub.mean(0)` 获取每列的平均值。

`O[21]` `array([35.33, 36.33])`

*   它有两列的两个平均值。

## 累积求和

对所有元素执行累积求和。

`I[22]` `a_sub.cumsum()`

`O[22]` `array([ 12,  25,  87, 150, 182, 215], dtype=int32)`

## 百分位数

获取给定百分比的百分位数值。

`I[23]` `np.percentile(a_sub,[25,50,75,99])`

`O[23]` `array([17.75, 32.5 , 54.75, 62.95])`

找到给定概率的分位数值。

`I[24]` `np.quantile(a_sub,[.25,.5,0.75,0.99])`

*   返回给定概率的分位数值。
*   0.5 处的分位数表示中位数，即第 50 百分位数。

`O[24]` `array([17.75, 32.5 , 54.75, 62.95])`

## 显示元素

显示数组 `a_sub` 的元素。

`I[25]` `a_sub`

`O[25]`

```
array([[12, 13],
       [62, 63],
       [32, 33]])
```

## 4.11 重塑数组

![](img/image00755.jpeg)

通常，我们需要在分析过程中以不同的格式查看数据。'重塑'过程将数据转换为新的布局。

NumPy 数组的属性 `reshape()` 执行此转换。

### 重塑

`I[1]` `a_reshape = a[:3,:2]` 从现有数组定义一个子数组。

`I[2]` `a_reshape` 显示后续练习的数组。

`O[2]`

```
array([[12, 13],
       [62, 63],
       [32, 33]])
```

`I[3]` `a_reshape.shape` 显示数组的维度/形状。

`O[3]` `(3, 2)`

`I[4]` `a_reshape.T` 转置数组。

`O[4]`

```
array([[12, 62, 32],
       [13, 63, 33]])
```

`I[5]` `a_reshape.T.shape` 显示转置数组的维度。

*   交换行与列，反之亦然。

`O[5]` `(2, 3)`

`I[6]` `a_reshape_transposed=a_reshape.T`

`I[7]` `a_reshape_transposed` 显示转置后的数组。

*   转置操作不是“原地”操作；
*   因此，原始数组在转置操作后保持不变。
*   我们必须将其分配给一个新变量来保存转置后的数组。
*   以下是转置后的数组。

`O[7]`

```
array([[12, 62, 32],
       [13, 63, 33]])
```

### 展平或拉平

使用 `ravel()` 方法展平（ravel）数组。

`I[8]` `a_reshape.ravel()`

`O[8]` `array([12, 13, 62, 63, 32, 33])`

展平和 ravel 执行相同的数据格式化。

`I[9]` `a_reshape.flatten()`

`O[9]` `array([12, 13, 62, 63, 32, 33])`

查看原始测试数组。

`I[10]` `a_reshape`

`O[10]`

```
array([[12, 13],
       [62, 63],
       [32, 33]])
```

更改数组的形状。

`I[11]` `a_reshape.reshape(2,3)` 不是“原地”操作。

`O[11]`

```
array([[12, 13, 62],
       [63, 32, 33]])
```

*   上述 `reshape()` 在临时内存中执行，不存储重塑后的数组。
*   如果我们再次重塑数组，会得到相同的重塑数组，
*   这表明原始数组在重塑操作后保持不变。
*   我们必须分配一个单独的变量来存储转置后的数组。

`I[12]` `a_reshape.reshape(2,3)`

`O[12]`

```
array([[12, 13, 62],
       [63, 32, 33]])
```

使用 `-1` 让 Python 选择合适的大小。

`I[13]` `a_reshape.reshape(2,-1)`

*   列数中的 `-1` 通知 Python 编译器计算合适的列数。
*   它只取行数，
*   并根据总元素数计算列数。

`O[13]`

```
array([
[12, 13, 62],
 [63, 32, 33]])
```

`I[14]` `a_reshape.reshape(-1,3)`

*   在上面的脚本中，Python 根据列数和总元素数确定行数。

`O[14]`

```
array([[12, 13, 62],
       [63, 32, 33]])
```

### 在现有数组中插入列维度

*   `I[15]` `e=np.array([3,4,9,8,7,0,5,9])` 定义一个数组。

`I[16]` `e.shape` 显示数组 `e` 的形状。

`O[16]` `(8,)` 是一个列向量。它只有行维度。

`I[17]` `e=e.reshape(1,-1)` 重塑为一行一列。

`I[18]` `e`

`O[18]` `array([[3, 4, 9, 8, 7, 0, 5, 9]])`

*   有一行和八列。

### 调整数组大小

`I[19]` `e.resize(2,4)`

*   这是一个“原地”操作；
*   因此它直接修改源数组。

`I[20]` `e`

*   数组 `e` 的形状已从 1x8 更改为 2x4。

`O[20]`

```
array([
[3, 4, 9, 8],
[7, 0, 5, 9]])
```

### 向现有数组追加行

`I[21]` `np.append(e,[1,1,1,1]).reshape(-1,4)`

*   追加 `e` 和行 `[1,1,1,1]`。
*   追加后，它将结果数组重塑为形状为 3x4 的数组。

`O[21]`

```
array([
[3, 4, 9, 8],
[7, 0, 5, 9],
[1, 1, 1, 1]])
```

原始数组 `e` 保持不变，因为 `append()` 不是原地方法。我们需要将其分配给一个新变量来存储追加后的数组。

`I[22]` `e` 显示 `e` 的所有元素。

`O[22]`

```
array([
[3, 4, 9, 8],
[7, 0, 5, 9]])
```

在索引位置 2 插入一个数组。

`I[23]` `np.insert(e,2,[1,1,1,1])`

*   将行数组 `[1,1,1,1]` 插入到数组 `e` 的第 2 个索引。
*   第 2 个索引指的是数组的第 3 个位置。

`O[23]` `array([3, 4, 1, 1, 1, 1, 9, 8, 7, 0, 5, 9])`

`I[24]` `np.insert(e,2,[1,1,1,1]).reshape(-1,4)`

*   插入行数组并重塑结果数组。

`O[24]`

```
array([
[3, 4, 1, 1],
[1, 1, 9, 8],
[7, 0, 5, 9]])
```

*   `insert()` 方法不是原地操作。



## 4.12 创建初始占位符数组

### 零数组

`np.zeros((2,3))` 接受一个元组形式的形状参数。

```
array([
[0., 0., 0.],
[0., 0., 0.]])
```

### 全 1 数组

`np.ones((3,4))` 创建一个所有元素均为 1 的数组。

```
array([
[1., 1., 1., 1.],
[1., 1., 1., 1.],
[1., 1., 1., 1.]])
```

`a_ones=np.ones((3,4),dtype=int)` 元素为整数。

```
array([
[1, 1, 1, 1],
[1, 1, 1, 1],
[1, 1, 1, 1]])
```

### 等间距数组

`np.arange(5,15,2)` 接受起始点、终点和增量步长。

```
array([ 5,  7,  9, 11, 13])
```

`np.arange(15,5,-2)` 数字以 2 为步长递减。

```
array([15, 13, 11,  9,  7])
```

`np.linspace(5,15,11)` 接受起始点、终点和总点数。创建一个包含 11 个等间距数字的序列。

```
array([5., 6., 7., 8., 9., 10., 11., 12., 13., 14., 15.])
```

`np.linspace(5,15,6)` 创建一个包含 6 个等间距数字的序列。

```
array([ 5.,  7.,  9., 11., 13., 15.])
```

### 单位矩阵

`np.eye(4)` 创建一个对角线元素为 1 的单位矩阵。

```
array([
[1., 0., 0., 0.],
[0., 1., 0., 0.],
[0., 0., 1., 0.],
[0., 0., 0., 1.]])
```

### 随机数组

`np.random.random((2,2))` 创建一个 2x2 的随机元素数组。

```
array([
[0.52328675, 0.94430405],
[0.37584495, 0.93295041]])
```

## 4.13 在磁盘上保存和加载数组

我们可以将数组作为 NumPy 对象保存在个人文件夹中。之后，我们可以将此数组加载到 Python 工作区，以进行进一步的操作或数据转换。

让我们从示例数组 `a` 开始。

### 保存和加载单个数组

`a` 显示数组 `a` 的所有元素。

```
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55],
       [82, 83, 86, 84, 85]])
```

`np.save('a_array',a)` 将数组 `a` 保存为 `a_array.npy`。

以下脚本加载已保存的数组。

`np.load('a_array.npy')` 加载一个 NumPy 对象。

```
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55],
       [82, 83, 86, 84, 85]])
```

### 保存和加载两个数组

让我们保存数组 `a` 和 `b`。这里，`b` 是我们的示例数组。前面的段落已经定义了数组 `b`。

```
array([[ 5, 23, 56, 64, 45],
       [72, 33, 16, 24, 85],
       [12, 43, 66, 54, 35],
       [32, 23, 56, 44, 85],
       [62, 13, 26, 44, 65]])
```

`np.savez('ab_array.npz',a,b)` 保存多个 NumPy 数组。

以下脚本加载两个已保存的数组。

`ab_loaded=np.load('ab_array.npz')` 加载已保存的 NumPy 数组。

`ab_loaded.files` 列出数组的名称。

```
['arr_0', 'arr_1']
```

`ab_loaded['arr_0']` 选择特定的数组 `arr_0`。

```
array([[12, 13, 16, 14, 15],
       [62, 63, 66, 64, 65],
       [32, 33, 36, 34, 35],
       [52, 53, 56, 54, 55],
       [82, 83, 86, 84, 85]])
```

`ab_loaded['arr_1']` 选择特定的数组 `arr_1`。

```
array([[ 5, 23, 56, 64, 45],
       [72, 33, 16, 24, 85],
       [12, 43, 66, 54, 35],
       [32, 23, 56, 44, 85],
       [62, 13, 26, 44, 65]])
```

## 4.14 在文本文件上保存和加载数组

### 保存到文本文件

`np.savetxt("a_array.txt",a,delimiter=",")`

在本地文件夹中查看已保存的文件。

`ls` 获取当前文件夹的文件列表。

已保存的文本文件内容将如下所示。

`np.loadtxt("a_array.txt",delimiter=",")`

```
array([
[12., 13., 16., 14., 15.],
[62., 63., 66., 64., 65.],
[32., 33., 36., 34., 35.],
[52., 53., 56., 54., 55.],
[82., 83., 86., 84., 85.]])
```

## 4.15 比较数组

让我们比较两个测试数组 `a` 和 `b`。

```
array([
[12, 13, 16, 14, 15],
[62, 63, 66, 64, 65],
[32, 33, 36, 34, 35],
[52, 53, 56, 54, 55],
[82, 83, 86, 84, 85]])
```

```
array([
[ 5, 23, 56, 64, 45],
[72, 33, 16, 24, 85],
[12, 43, 66, 54, 35],
[32, 23, 56, 44, 85],
[62, 13, 26, 44, 65]])
```

### 相等性

`a == b`

```
array([
[False, False, False, False, False],
[False, False, False, False, False],
[False, False, False, False, True],
[False, False, True, False, False],
[False, False, False, False, False]])
```

`np.equal(a,b)`

```
array([
[False, False, False, False, False],
[False, False, False, False, False],
[False, False, False, False, True],
[False, False, True, False, False],
[False, False, False, False, False]])
```

### 大于

`a>50`

```
array([
[False, False, False, False, False],
[True, True, True, True, True],
[False, False, False, False, False],
[True, True, True, True, True],
[True, True, True, True, True]])
```

## 4.16 过滤数组

过滤操作根据给定条件选择特定元素。

### 大于

`a[a>50]` 选择大于 50 的元素。

```
array([62,63,66,64,65,52,53,56,54,55,82,83,86,84,85])
```

### 介于之间

`a[(a>50) & (a<80)]` 选择介于 50 和 80 之间的元素。

```
array([62, 63, 66, 64, 65, 52, 53, 56, 54, 55])
```

`h = np.array([4,2,9,-6, 8,10])`

`j = np.array([1,9,0, 4,-2, 5])`

### 仅最大值

`list(zip(h,j))` 通过逐元素组合两个数组来创建一个元组列表。

```
[(4, 1), (2, 9), (9, 0), (-6, 4), (8, -2), (10, 5)]
```

`[x if x>y else y for x,y in list(zip(h,j))]` 从 `h` 和 `j` 的每对元素中仅选取最大值。

```
[4, 9, 9, 4, 8, 10]
```

## 4.17 总结

NumPy 包用于格式化数值数据。我们很高兴完成了本章，并学习了这个强大工具的使用。

总之，我们学习了：

1.  创建 NumPy 数组，
2.  从数组中提取信息，
3.  关于复制和排序数组，
4.  使用数学函数（即指数、对数等）转换数据，
5.  关于子集化、聚合、重塑、保存和加载 NumPy 数组，
6.  关于比较、过滤现有 NumPy 数组，
7.  创建用于数组初始化的占位符数组。

## 4.18 术语和命令回顾

| 序号 | 术语 | 简要描述 |
| --- | --- | --- |
| 1 | `numpy` | NumPy 包执行数值运算。 |
| 2 | `info()` | 显示有关包的更多信息。 |
| 3 | `help()` | 显示有关给定对象的帮助文档。 |
| 4 | `array()` | 创建一个 NumPy 数组。 |
| 5 | `dtype` | 返回数组元素的数据类型。 |
| 6 | `shape` | 以行和列计数格式返回数组的形状。 |




## 4.19 问题

1.  如何

    1.  获取 NumPy 数组的行数和列数？

    2.  获取 NumPy 数组的数据类型？

    3.  将 `int32` 元素转换为 `float`？

    4.  深拷贝一个数组？

    5.  创建一个数组的 `视图`？

2.  给定一个 NumPy 数组如下，

    ![](img/image00758.jpeg)

    执行以下操作。

    1.  按列和按行对数组进行排序。

    2.  按行和按列计算元素之和。

    3.  计算每一行和每一列的平均值。

3.  给定两个向量 `vecA = array(5,4,6)` 和 `vecB = array(2,8,4)`，它们位于 (x, y, z) 坐标系中，求

    1.  每个向量的长度，

        提示：![ ]

    2.  这两个向量之间的欧几里得距离，

        提示：![ ]

    3.  这两个向量的点积，以及

        提示：![ ]

    4.  这两个向量之间的余弦相似度。

        提示：![ ]

4.  对于下面的 NumPy 数组

    ![](img/image00763.jpeg)

    1.  仅选择第 2 行和第 3 行（行索引 1 和 2），

    2.  从第一行中选择第 1 列和第 2 列的元素，以及

    3.  从第 2 列和第 3 列中选择第 2 行和第 3 行。

5.  将下面的 NumPy 数组重塑为形状为 (2,3) 的数组。

    ![](img/image00764.jpeg)

6.  给定下面两个数组

    ![](img/image00765.jpeg)   和![](img/image00766.jpeg)

    1.  按行追加它们。[提示：使用 `rbind()`。]

    2.  按列追加它们。[提示：使用 `cbind()`。]

7.  创建初始数组

    1.  形状为 (4,3) 且所有元素均为 1，

    2.  形状为 (2,3) 且所有值均为零，以及

    3.  形状为 (5,3) 且包含随机值。[提示：使用 `random()` 函数]

8.  对于 NumPy 数组 `[6,15,4,-4,-5,6,4,3,2,13,4,5,16,7]`

    1.  找出大于 10 的值，

    2.  找出小于 0 的值，以及

    3.  找出介于 0 和 6 之间（包含 0 和 6）的值。

9.  我们如何将 NumPy 数组保存到 `.txt` 文件并从 `.txt` 文件加载它？

10. 我们如何将 NumPy 数组保存到 `.npy` 文件并将其从磁盘加载为 NumPy 对象？

## 4.20 下一步是什么？

现在，我们知道了转换数据的工具。还有另一种形式的数据，即表格形式。这种形式的数据被称为 `pandas` 数据框。Pandas 在数据分析和数据科学领域无处不在。我们将在下一章深入探讨 Pandas。

接下来学习 Pandas 是令人兴奋的。

# 5 使用数据框（数据表）

![作为装饰品的花艺摆设](img/image00767.jpeg)

数据分析师或数据科学家必须掌握处理表格数据的工具和技术。这种数据格式在 Python 中被称为 `pandas`。

本章的学习将重点关注以下内容：

- 理解 `pandas` 数据框，

- 将数据读入 `pandas`，

- 查看、排序和从 pandas 中选择特定数据，以及

- 重塑和透视 `pandas` 数据框。

## 5.1 创建数据框

我们从 `pandas` 包中导入所需的函数。由于在处理 `pandas` 数据框的同时还会进行数值运算，我们同时导入 `pandas` 和 `numpy` 包。

`I[1] import pandas as pd` 将 `pandas` 包导入为别名 `pd`。

`I[2] import numpy as np` 将 `numpy` 包导入为别名 `np`。

### 5.1.1 从列表创建 Pandas 数据框

我们可以从以下数据类型定义 `pandas` 数据框

*   列表，以及

*   字典。

本节将从列表创建一个 `pandas` 数据框。




此外，我们观察到，首先，字典以‘列表’作为输入；随后，在定义‘pandas’数据框时，该字典又作为输入。在使用字典定义‘pandas’数据框的情况下，我们直接将其传递给 `DataFrame()` 方法。因此，这里我们避免了显式展示使用字典创建数据框的过程。

`I[1] a=[5,8,7,np.nan,9,7,5]` 定义了一个列表。

`I[2] b=[7,8,np.nan,9,7,5,8]` 定义了另一个列表。

`I[3] print("a=",a,"   b=",b)` 显示两个列表。

`O[3] a= [5,8, 7, nan, 9, 7, 5]    b= [7,8, nan, 9, 7, 5, 8]`

从上述两个列表定义‘pandas’数据框。这两个列表是字典的输入，而字典是 `DataFrame()` 方法的输入。

`I[4] df=pd.DataFrame({'a':a,'b':b})`

*   定义了一个‘pandas’数据框。

`I[5] df` 显示数据框 `df` 的元素。

![一只小熊猫在树枝上放松](img/image00768.jpeg) `O[5]`

|  | a | b |  |
| --- | --- | --- | --- |
| 0 | 5.0 | 7.0 |  |
| 1 | 8.0 | 8.0 |  |
| 2 | 7.0 | NaN |  |
| 3 | NaN | 9.0 |  |
| 4 | 9.0 | 7.0 |  |
| 5 | 7.0 | 5.0 |  |
| 6 | 5.0 | 8.0 |  |

显示数据框的类型。

`I[6] type(df)` 显示数据框的类型。

`O[6] pandas.core.frame.DataFrame`

### 5.1.2 Pandas 数据 Series

类似于 NumPy 数组的概念（数组由子列表列表组成），‘pandas’由一系列 Series 组成。

定义一个 Series

`I[1] s=pd.Series([5,8,7,np.nan,9,7,5])`

*   将列表转换为 Series。

`I[2] s`

*   显示 Series 的内容。

`O[2]`

```
0    5.0
1    8.0
2    7.0
3    NaN
4    9.0
5    7.0
6    5.0
dtype: float64
```

`‘NaN’` 代表‘非数字’值。元素的数据类型是‘float64’。

显示对象 `s` 的类型。

`I[3] type(s)`

`O[3] pandas.core.series.Series`

将‘Series’转换为‘pandas’数据框

`I[4] df=pd.DataFrame(s)`

`I[5] type(df)` 返回 `df` 的类型。

`O[5] pandas.core.frame.DataFrame` 是一个‘pandas’数据框。

### 5.1.3 从文件夹读取 csv 文件

在进行此练习之前，我们必须将文件‘diamons.csv’ [3] 保存在本地数据文件夹中。之后，pandas 的‘read_csv’方法将从同一本地文件夹读取它。

`I[1] df = pd.read_csv('..//Data//diamonds.csv')`

`I[2] df` 显示数据框 `df` 的行。

`O[2]`

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 53935 | 53936 | 0.72 | Ideal | D | SI1 | 60.8 | 57.0 | 2757 | 5.75 | 5.76 | 3.50 |
| 53936 | 53937 | 0.72 | Good | D | SI1 | 63.1 | 55.0 | 2757 | 5.69 | 5.75 | 3.61 |
| 53937 | 53938 | 0.70 | Very Good | D | SI1 | 62.8 | 60.0 | 2757 | 5.66 | 5.68 | 3.56 |
| 53938 | 53939 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |
| 53939 | 53940 | 0.75 | Ideal | D | SI2 | 62.2 | 55.0 | 2757 | 5.83 | 5.87 | 3.64 |

53940 行 × 11 列

类似于 csv 文件的读取方法，‘pandas’提供了使用 `read_excel()` 方法读取 excel 文件的选项。`read_fwf()` 方法将固定宽度文本文件读取到‘pandas’数据框中。

### 5.1.4 从 url 读取 csv 文件

‘pandas’方法提供了使用‘url’直接从互联网读取文件的选项。下面是一个示例。

`I[1] csv_url = 'https://covid.ourworldindata.org/data/owid-covid-data.csv'`

`I[2] df = pd.read_csv(csv_url)`

*   将‘url’文件读取到‘pandas’数据框。

`I[3] df` 显示 `df` 的行。

`O[3]`

![](img/image00769.gif)

## 5.2 查看数据

通常，我们希望查看数据框的一部分。例如，我们希望查看前几行和后几行。

`I[1] df = pd.read_csv('..//Data//diamonds.csv') [3]`

*   本地数据文件夹必须存储文件‘diamons.csv’。
*   Python notebook 或 IDE 通过 pandas `read_csv()` 方法读取它。

显示数据框的前 5 行。

`I[2] df.head()`

`O[2]`

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

显示数据框的后 5 行。

`I[3] df.tail()`

`O[3]`

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 53935 | 53936 | 0.72 | Ideal | D | SI1 | 60.8 | 57.0 | 2757 | 5.75 | 5.76 | 3.50 |
| 53936 | 53937 | 0.72 | Good | D | SI1 | 63.1 | 55.0 | 2757 | 5.69 | 5.75 | 3.61 |
| 53937 | 53938 | 0.70 | Very Good | D | SI1 | 62.8 | 60.0 | 2757 | 5.66 | 5.68 | 3.56 |
| 53938 | 53939 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |
| 53939 | 53940 | 0.75 | Ideal | D | SI2 | 62.2 | 55.0 | 2757 | 5.83 | 5.87 | 3.64 |

仅显示前两行。

`I[4] df.head(2)`

`O[4]`

|  | Unnamed: 0 |  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 |  | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 |  | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |

仅显示后 3 行。

`I[5] df.tail(3)`

`O[5]`

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 53937 | 53938 | 0.70 | Very Good | D | SI1 | 62.8 | 60.0 | 2757 | 5.66 | 5.68 | 3.56 |
| 53938 | 53939 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |
| 53939 | 53940 | 0.75 | Ideal | D | SI2 | 62.2 | 55.0 | 2757 | 5.83 | 5.87 | 3.64 |

数据框的索引

`I[6] df.index` 显示数据框的索引。

`O[6] RangeIndex(start=0, stop=53940, step=1)`

列名

`I[7] df.columns`

`O[7] Index(['Unnamed: 0', 'carat', 'cut', 'color', 'clarity', 'depth', 'table','price', 'x', 'y', 'z'],dtype='object')`

描述性统计

`I[8] df.describe()`

`O[8]`

![](img/image00770.gif)

## 5.3 按行和列选择

`I[9] df.head()` 显示数据框的前 5 行。

`O[9]`

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

`I[10] df.iloc[1,:]`

*   选择索引值为 1 的行（即数据框的第 2 行）及其所有列。
*   ‘:’ 指代数据框的所有列。

`O[10]`

```
Unnamed: 0          2
carat            0.21
cut           Premium
color               E
clarity           SI1
depth            59.8
table              61
price             326
x                3.89
y                3.84
z                2.31
Name: 1, dtype: object
```

`I[11] df.iloc[2:4,:]`

*   选择一个行范围及其所有列。
*   ‘:’ 指代所有列。

`O[11]`



# Pandas 数据操作与筛选

## 数据选择与索引

### 使用 `iloc[]` 进行位置索引

`df.iloc[1:9:2,:]`

*   选择从索引 1 到 8（9-1=8）的交替行。
*   选中的行索引为 1, 3, 5 和 7。

输出：

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 5 | 6 | 0.24 | Very Good | J | VVS2 | 62.8 | 57.0 | 336 | 3.94 | 3.96 | 2.48 |
| 7 | 8 | 0.26 | Very Good | H | SI1 | 61.9 | 55.0 | 337 | 4.07 | 4.11 | 2.53 |

`df.iloc[:,1]`

*   仅选择“索引 1”列，即名为`carat`的列。

输出：

```
0        0.23
1        0.21
2        0.23
3        0.29
4        0.31
         ...
53935    0.72
53936    0.72
53937    0.70
53938    0.86
53939    0.75
Name: carat, Length: 53940, dtype: float64
```

`df.iloc[:,1:4].head()`

*   选择列索引 1, 2 和 3，并仅显示前 5 行。

输出：

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.21 | Premium | E |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |

`df.iloc[2:6,1:4]`

*   选择行 2, 3, 4 和 5 以及列 1, 2 和 3。

输出：

|  | carat | cut | color |
| --- | --- | --- | --- |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |
| 5 | 0.24 | Very Good | J |

### 使用 `loc[]` 进行标签索引

`df.loc[1:4,['color','cut']]`

Pandas 数据框的属性`loc[]`通过值（名称）选择特定的行和列。它接受单个列名作为输入，而不是列索引。

输出：

|  | color | cut |
| --- | --- | --- |
| 1 | E | Premium |
| 2 | E | Good |
| 3 | I | Premium |
| 4 | J | Good |

## 更改列名

以下示例使用此数据框的小子部分，将索引名称从数字更改为字母数字。

`df_sub = df.head()`

*   仅选择前 5 行。

`df_sub`

*   显示`df_sub`的元素。

输出：

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

`df_sub.index=list('ABCDE')`

*   将`'A'`, `'B'`, `'C'`和`'D'`分配为`df_sub`的索引。

`df_sub`

*   显示带有新索引的数据。

输出：

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| B | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| C | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| D | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| E | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

`df_sub.columns`

*   显示列名。

输出：

```
Index(['Unnamed: 0', 'carat', 'cut', 'color', 'clarity', 'depth', 'table', 'price', 'x', 'y', 'z'], dtype='object')
```

将列`'Unnamed: 0'`重命名为`'old_index'`。

`df_sub.rename(columns={'Unnamed: 0':'old_index'}, inplace=True)`

`df_sub`

*   显示带有新列名的数据。

输出：

|  | old_index | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| B | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| C | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| D | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| E | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

### 显示索引

`df_sub.index`

输出：

```
Index(['A', 'B', 'C', 'D', 'E'], dtype='object')
```

### 选择特定行和列

`df_sub.loc[['A','D'],:]`

*   选择行索引`'A'`和`'D'`。
*   选择所有列。

输出：

|  | old_index | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| D | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |

`df_sub.loc[['A','B','C'],['carat','cut','color']]`

*   选择特定的行和列。

输出：

|  | carat | cut | color |
| --- | --- | --- | --- |
| A | 0.23 | Ideal | E |
| B | 0.21 | Premium | E |
| C | 0.23 | Good | E |

### 删除列

`df_sub.drop('old_index',axis=1,inplace=True)`

选项`axis=1`在列名中查找名称`'old_index'`并将其删除。

另一方面，选项`axis=0`在行索引中查找索引的名称。

在本练习中，我们想要删除一列。因此，我们使用了选项`axis=1`。

`df_sub`

*   显示`df_sub`的所有元素。
*   现在，列`'old_index'`不存在。

输出：

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| B | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| C | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| D | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| E | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

### 选择单列

`df_sub.color`

*   通过名称选择单列。

输出：

```
A    E
B    E
C    E
D    I
E    J
Name: color, dtype: object
```

`df_sub['color']`

*   这是选择单列的另一种方式。

输出：

```
A    E
B    E
C    E
D    I
E    J
Name: color, dtype: object
```

`df_sub.loc[:,'color']`

*   使用`loc[]`选择特定列。
*   `':'`指所有行。

输出：

```
A    E
B    E
C    E
D    I
E    J
Name: color, dtype: object
```

### 将 Pandas 转换为 NumPy

`df_sub.to_numpy()[2:5,1:5]`

*   将`pandas`转换为`numpy`数组。
*   显示行 2, 3, 4 和列 1, 2, 3, 4。

输出：

```
array([['Good','E','VS1',56.9],
       ['Premium','I','VS2',62.4],
       ['Good','J','SI2',63.3]], dtype=object)
```

## 5.4 筛选

Pandas 数据框中的筛选基于数值和字母数字值的条件进行操作。我们将通过使用数值进行筛选来开始我们的练习。

### 5.4.1 数值筛选

`df.head()`

*   显示数据框的前 5 行。

输出：

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

`df=df.drop('Unnamed: 0',axis=1)`

*   删除列`'Unnamed: 0'`。



选择‘cut’列中值为‘Premium’的行。

```python
df_Premium = df.loc[df.cut=='Premium']
```

```python
df_Premium.head()
```

*   显示数据框的前 5 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 12 | 0.22 | Premium | F | SI1 | 60.4 | 61.0 | 342 | 3.88 | 3.84 | 2.33 |
| 14 | 0.20 | Premium | E | SI2 | 60.2 | 62.0 | 345 | 3.79 | 3.75 | 2.27 |
| 15 | 0.32 | Premium | E | I1 | 60.9 | 58.0 | 345 | 4.38 | 4.42 | 2.68 |

根据筛选条件更新一列。

```python
df_Premium.loc[df_Premium.color=="E",'color']='E_color'
```

*   选择‘color’为‘E’的记录。
*   仅选择‘color’列。
*   将所选行的颜色赋值为‘E_color’。

```python
df_Premium
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E_color | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 12 | 0.22 | Premium | F | SI1 | 60.4 | 61.0 | 342 | 3.88 | 3.84 | 2.33 |
| 14 | 0.20 | Premium | E_color | SI2 | 60.2 | 62.0 | 345 | 3.79 | 3.75 | 2.27 |
| 15 | 0.32 | Premium | E_color | I1 | 60.9 | 58.0 | 345 | 4.38 | 4.42 | 2.68 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 53928 | 0.79 | Premium | E_color | SI2 | 61.4 | 58.0 | 2756 | 6.03 | 5.96 | 3.68 |
| 53930 | 0.71 | Premium | E_color | SI1 | 60.5 | 55.0 | 2756 | 5.79 | 5.74 | 3.49 |
| 53931 | 0.71 | Premium | F | SI1 | 59.8 | 62.0 | 2756 | 5.74 | 5.73 | 3.43 |
| 53934 | 0.72 | Premium | D | SI1 | 62.7 | 59.0 | 2757 | 5.69 | 5.73 | 3.58 |
| 53938 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |

13791 行 × 10 列

## 使用‘where()’进行筛选

```python
df.where((df['cut']=='Premium') & (df['color'] == 'E')).dropna().head(6)
```

*   ‘where()’保留满足匹配条件的行。
*   ‘dropna()’移除‘NaN’行，仅保留具有有效值的行。
*   ‘head(6)’仅显示前 6 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326.0 | 3.89 | 3.84 | 2.31 |
| 14 | 0.20 | Premium | E | SI2 | 60.2 | 62.0 | 345.0 | 3.79 | 3.75 | 2.27 |
| 15 | 0.32 | Premium | E | I1 | 60.9 | 58.0 | 345.0 | 4.38 | 4.42 | 2.68 |
| 53 | 0.22 | Premium | E | VS2 | 61.6 | 58.0 | 404.0 | 3.93 | 3.89 | 2.41 |
| 69 | 0.24 | Premium | E | VVS1 | 60.7 | 58.0 | 553.0 | 4.01 | 4.03 | 2.44 |
| 101 | 0.75 | Premium | E | SI1 | 59.9 | 54.0 | 2760.0 | 6.00 | 5.96 | 3.58 |

```python
df[(df.color=='E') & (df.cut == 'Premium')].head()
```

*   显示所选行的头部。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 14 | 0.20 | Premium | E | SI2 | 60.2 | 62.0 | 345 | 3.79 | 3.75 | 2.27 |
| 15 | 0.32 | Premium | E | I1 | 60.9 | 58.0 | 345 | 4.38 | 4.42 | 2.68 |
| 53 | 0.22 | Premium | E | VS2 | 61.6 | 58.0 | 404 | 3.93 | 3.89 | 2.41 |
| 69 | 0.24 | Premium | E | VVS1 | 60.7 | 58.0 | 553 | 4.01 | 4.03 | 2.44 |

### 5.4.2 字符串

对‘pandas’数据框的筛选也适用于列值的‘字符串’类型。

```python
df.clarity.head()
```

选择前 5 行。

```
0    SI2
1    SI1
2    VS1
3    VS2
4    SI2
Name: clarity, dtype: object
```

#### 以字符开头

选择前 5 个比较标志，检查 clarity 值是否以‘S’开头。

```python
df.clarity.str.startswith('S').head()
```

```
0     True
1     True
2    False
3    False
4     True
Name: clarity, dtype: bool
```

```python
df[df.clarity.str.startswith('S')].head()
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
| 7 | 0.26 | Very Good | H | SI1 | 61.9 | 55.0 | 337 | 4.07 | 4.11 | 2.53 |
| 10 | 0.30 | Good | J | SI1 | 64.0 | 55.0 | 339 | 4.25 | 4.28 | 2.73 |

#### 包含字符

选择前 5 个比较标志，检查 clarity 值是否包含‘1’。

```python
df.clarity.str.contains('1').head()
```

```
0    False
1     True
2     True
3    False
4    False
Name: clarity, dtype: bool
```

```python
df[df.clarity.str.contains('1')].head()
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 6 | 0.24 | Very Good | I | VVS1 | 62.3 | 57.0 | 336 | 3.95 | 3.98 | 2.47 |
| 7 | 0.26 | Very Good | H | SI1 | 61.9 | 55.0 | 337 | 4.07 | 4.11 | 2.53 |
| 9 | 0.23 | Very Good | H | VS1 | 59.4 | 61.0 | 338 | 4.00 | 4.05 | 2.39 |

#### 以字符结尾

选择前 5 个比较标志，检查 clarity 值是否以‘2’结尾。

```python
df.clarity.str.endswith('2').head()
```

选择前 5 行。

```
0     True
1    False
2    False
3     True
4     True
Name: clarity, dtype: bool
```

```python
df[df.clarity.str.endswith('2')].head()
```

*   选择前 5 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
| 5 | 0.24 | Very Good | J | VVS2 | 62.8 | 57.0 | 336 | 3.94 | 3.96 | 2.48 |
| 8 | 0.22 | Fair | E | VS2 | 65.1 | 61.0 | 337 | 3.87 | 3.78 | 2.49 |

## 5.5 排序

以下练习将数据框的索引按降序排序，并显示前 5 行。

```python
df.sort_index(ascending = False).head()
```

*   将索引从高到低排序，即按降序排列。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 53939 | 0.75 | Ideal | D | SI2 | 62.2 | 55.0 | 2757 | 5.83 | 5.87 | 3.64 |
| 53938 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |
| 53937 | 0.70 | Very Good | D | SI1 | 62.8 | 60.0 | 2757 | 5.66 | 5.68 | 3.56 |
| 53936 | 0.72 | Good | D | SI1 | 63.1 | 55.0 | 2757 | 5.69 | 5.75 | 3.61 |
| 53935 | 0.72 | Ideal | D | SI1 | 60.8 | 57.0 | 2757 | 5.75 | 5.76 | 3.50 |

```python
df.sort_values('cut').head()
```

*   按‘cut’列升序对数据框进行排序。
*   显示前 5 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3850 | 1.01 | Fair | F | SI2 | 64.8 | 55.0 | 3477 | 6.37 | 6.26 | 4.10 |
| 51464 | 1.20 | Fair | G | I1 | 66.6 | 57.0 | 2376 | 6.57 | 6.50 | 4.34 |
| 51466 | 0.90 | Fair | G | SI2 | 65.4 | 57.0 | 2376 | 6.01 | 5.97 | 3.98 |
| 10237 | 1.26 | Fair | D | SI2 | 64.5 | 59.0 | 4746 | 6.75 | 6.71 | 4.34 |
| 10760 | 1.01 | Fair | E | SI1 | 69.5 | 55.0 | 4853 | 6.00 | 5.94 | 4.15 |

```python
df.sort_values('cut',ascending=False).head()
```

*   按‘cut’列降序对数据框的值进行排序。
*   显示前 5 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |



## 5.6 重塑 – 透视

`df.head()` 显示数据框的前 5 行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

在本练习中，我们将选取数据框的一个子集。

`df_sub=df[['carat','cut','color']]` 仅选取这三列。

`df_sub.head()` 显示 `df_sub` 的前 5 行。

|  | carat | cut | color |  |
| --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |  |
| 1 | 0.21 | Premium | E |  |
| 2 | 0.23 | Good | E |  |
| 3 | 0.29 | Premium | I |  |
| 4 | 0.31 | Good | J |  |

### 透视

要将数据框转换为其透视格式，我们需要移除其重复行，因为这些值将构成透视数据框的键。如果“键”列中存在重复值，`pivot()` 方法无法将表格转换为其透视格式。

`df_sub=df_sub.drop_duplicates(['cut','color'])` 移除这两个组合列的重复行。

`df_sub.head(10)` 显示 `df_sub` 的前 10 行。

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.21 | Premium | E |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |
| 5 | 0.24 | Very Good | J |
| 6 | 0.24 | Very Good | I |
| 7 | 0.26 | Very Good | H |
| 8 | 0.22 | Fair | E |
| 11 | 0.23 | Ideal | J |

`pivot()` 方法需要以下参数：

- `index`：用于标记透视数据框的行。
- `columns`：用于命名透视数据框的列。
- `values`：透视表中的值。

使用 `cut` 列作为其行（索引），`color` 列作为其列，`carat` 列作为对应于 `cut` 和 `color` 的值元素，将数据框转换为透视格式。

`df_sub_pivot=df_sub.pivot(index='cut',columns='color',values='carat')`

`df_sub_pivot`

在执行 `pivot()` 操作时，透视表的索引需要是唯一的。因此，我们在前面的步骤中从原始数据框中移除了重复行。

| color | D | E | F | G | H | I | J |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cut |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fair | 0.75 | 0.22 | 0.96 | 0.84 | 0.91 | 0.90 | 1.05 |
| Good | 0.26 | 0.23 | 0.23 | 0.72 | 0.31 | 0.30 | 0.31 |
| Ideal | 0.30 | 0.23 | 0.81 | 0.23 | 0.77 | 0.30 | 0.23 |
| Premium | 0.22 | 0.21 | 0.22 | 0.31 | 0.30 | 0.29 | 0.30 |
| Very Good | 0.23 | 0.23 | 0.23 | 0.23 | 0.26 | 0.24 | 0.24 |

### 堆叠

`df_sub.unstack().head()` 显示数据框的非堆叠版本。

数据框的头部部分显示了 'carat' 列的信息。

```
carat  0    0.23
       1    0.21
       2    0.23
       3    0.29
       4    0.31
dtype: object
```

`df_sub.unstack().tail()`

非堆叠数据框的尾部部分显示了 'color' 列的值。

```
color  184    G
       227    G
       255    J
       352    I
       676    D
dtype: object
```

数据框的默认结构称为堆叠形式。“堆叠格式”按行将记录排列在其他记录之上。相反，“非堆叠”格式则将列彼此堆叠放置。

## 5.7 提取摘要信息

`df.head(2)` 显示前 2 条记录。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |

`df.dtypes` 显示每列的数据类型。

```
carat      float64
cut         object
color       object
clarity     object
depth      float64
table      float64
price        int64
x          float64
y          float64
z          float64
dtype: object
```

### 关于列及其内部数据的信息

`df.info()` 显示数据框列的信息，也显示每列的数据类型。

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 53940 entries, 0 to 53939
Data columns (total 10 columns):
#   Column   Non-Null Count  Dtype 
---  ------   --------------  ----- 
0   carat    53940 non-null  float64
1   cut      53940 non-null  object
2   color    53940 non-null  object
3   clarity  53940 non-null  object
4   depth    53940 non-null  float64
5   table    53940 non-null  float64
6   price    53940 non-null  int64 
7   x        53940 non-null  float64
8   y        53940 non-null  float64
9   z        53940 non-null  float64
dtypes: float64(6), int64(1), object(3)
memory usage: 4.1+ MB
```

### 摘要统计

`df[['carat','price']].describe()` 显示特征 `carat` 和 `price` 的描述性统计。

|  | carat | price |
| --- | --- | --- |
| count | 53940.000000 | 53940.000000 |
| mean | 0.797940 | 3932.799722 |
| std | 0.474011 | 3989.439738 |
| min | 0.200000 | 326.000000 |
| 25% | 0.400000 | 950.000000 |
| 50% | 0.700000 | 2401.000000 |
| 75% | 1.040000 | 5324.250000 |
| max | 5.010000 | 18823.000000 |

`df[['color','cut']].describe()` 显示 `color` 和 `cut` 列的描述性统计。两者都是分类特征。

|  | color | cut |
| --- | --- | --- |
| count | 53940 | 53940 |
| unique | 7 | 5 |
| top | G | Ideal |
| freq | 11292 | 21551 |

### 均值

`df.price.mean()`

```
3932.799
```

### 标准差

`df.price.std()`

```
3989.439
```

### 分位数

`df.price.quantile([.25,0.5,0.75,0.99])` 返回 `price` 列的分位数值。

```
0.25      950.00
0.50     2401.00
0.75     5324.25
0.99    17378.22
Name: price, dtype: float64
```

### 中位数

`df.price.median()` 返回 `price` 列的中位数值。

```
2401.0
```

### 唯一值

`df.cut.unique()` 仅选取 `cut` 特征，返回 `cut` 的唯一值。

```
array(['Ideal', 'Premium', 'Good', 'Very Good', 'Fair'], dtype=object)
```

### 唯一值计数

`df.cut.value_counts()` 统计每个唯一 `cut` 的记录数。

```
Ideal        21551
Premium      13791
Very Good    12082
Good          4906
Fair          1610
Name: cut, dtype: int64
```

`df.color.value_counts()` 统计每个唯一 `color` 的记录数。

```
G    11292
E     9797
F     9542
H     8304
D     6775
I     5422
J     2808
Name: color, dtype: int64
```

所有值均为‘NA’。



# 数据分析与操作

## 检查缺失值

### 检查所有值是否为缺失值

`I[13] df.isna().all()`

*   检查每一列的所有值是否均为‘NaN’。

`O[13]`

```
carat      False
cut        False
color      False
clarity    False
depth      False
table      False
price      False
x          False
y          False
z          False
dtype: bool
```

任何值都不是‘NA’。

### 检查是否存在缺失值

`I[14] df.isna().any()`

*   检查每一列是否存在（至少一个）‘NaN’值。

`O[14]`

```
carat      False
cut        False
color      False
clarity    False
depth      False
table      False
price      False
x          False
y          False
z          False
dtype: bool
```

### 按行检查缺失值

`I[15] df.isna().any(axis=1).head()`

*   检查行中是否存在（至少一个）‘NaN’值。

`O[15]`

```
0    False
1    False
2    False
3    False
4    False
dtype: bool
```

`I[16] df.isna().all(axis=1).head()`

*   检查行中的所有值是否均为‘NaN’。

`O[16]`

```
0    False
1    False
2    False
3    False
4    False
dtype: bool
```

## 数据形状

让我们检查原始数据框的记录数和列数。

`I[17] df.shape`

*   获取行数和列数。

`O[17]`

```
(53940, 10)
```
显示行数和列数。

## 选择特定列的摘要统计

`I[18] df.describe().iloc[:4,:]`

*   选择行索引 0, 1, 2 和 3。

`O[18]`

|  | carat | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- |
| count | 53940.00 | 53940.00 | 53940.00 | 53940.00 | 53940.00 | 53940.00 | 53940.00 |
| mean | 0.797940 | 61.749405 | 57.457184 | 3932.799722 | 5.731157 | 5.734526 | 3.538734 |
| std | 0.474011 | 1.432621 | 2.234491 | 3989.439738 | 1.121761 | 1.142135 | 0.705699 |
| min | 0.20 | 43.00 | 43.00 | 326.00 | 0.00 | 0.00 | 0.00 |

## 随机样本

如果数据量很大，我们可以从整个数据的样本中获取描述性统计。

`I[19] df_sub=df.sample(1000,random_state=23)`

它从源数据框中返回一个包含 1000 条记录的样本。选项`random_state`有助于重现随机选择。

`sample()`方法随机选择数据。因此，如果我们多次运行此方法，每次运行的采样记录都会不同。

但是，如果我们想重现相同的随机样本，必须将`random_state`的值设置为与上次运行相同。这在机器学习包中也称为“随机种子”。

### 验证采样数据

`I[20] df_sub.describe().iloc[:4,:]`

尽管采样数据框中的记录数少于原始数据框的记录数，但摘要统计（即均值、标准差）大致相同。

`O[20]`

|  | carat | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- |
| count | 1000.00 | 1000.00 | 1000.00 | 1000.00 | 1000.00 | 1000.00 | 1000.00 |
| mean | 0.799650 | 61.792100 | 57.419900 | 3876.440000 | 5.743320 | 5.749720 | 3.551650 |
| std | 0.463839 | 1.456588 | 2.236362 | 3810.694063 | 1.090475 | 1.081011 | 0.675884 |
| min | 0.230000 | 53.200000 | 53.000000 | 384.000000 | 3.880000 | 3.920000 | 2.430000 |

## 5.8 合并数据框

本节将把两个数据框合并为一个数据框。

### 定义颜色为‘E’的数据框

`I[1] df_E = df[df.color=='E']` 选择颜色为‘E’的行。

`I[2] df_E.head()` 显示前 5 行。

`O[2]`

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 8 | 0.22 | Fair | E | VS2 | 65.1 | 61.0 | 337 | 3.87 | 3.78 | 2.49 |
| 14 | 0.20 | Premium | E | SI2 | 60.2 | 62.0 | 345 | 3.79 | 3.75 | 2.27 |

### 定义颜色为‘J’的数据框

`I[3] df_J=df[df.color=='J']` 选择颜色为‘J’的行。

`I[4] df_J.head()` 显示`df_J`的前 5 行。

`O[4]`

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
| 5 | 0.24 | Very Good | J | VVS2 | 62.8 | 57.0 | 336 | 3.94 | 3.96 | 2.48 |
| 10 | 0.30 | Good | J | SI1 | 64.0 | 55.0 | 339 | 4.25 | 4.28 | 2.73 |
| 11 | 0.23 | Ideal | J | VS1 | 62.8 | 56.0 | 340 | 3.93 | 3.90 | 2.46 |
| 13 | 0.31 | Ideal | J | SI2 | 62.2 | 54.0 | 344 | 4.35 | 4.37 | 2.71 |

### 按行连接

`I[5] df_EJ=pd.concat([df_E,df_J])`

*   按行连接两个`pandas`数据框。

在连接期间，两个数据框必须具有相同数量和名称的列。

`I[6] df_EJ.sample(10,random_state=1)`

*   随机选择 10 条记录。

`O[6]`

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 40342 | 0.33 | Premium | E | IF | 60.8 | 58.0 | 1129 | 4.46 | 4.49 | 2.72 |
| 6372 | 0.32 | Ideal | E | SI2 | 62.7 | 55.0 | 576 | 4.42 | 4.39 | 2.76 |
| 43579 | 0.41 | Ideal | E | VVS1 | 61.3 | 55.0 | 1431 | 4.80 | 4.76 | 2.93 |
| 46084 | 0.60 | Ideal | E | SI1 | 61.5 | 56.0 | 1738 | 5.39 | 5.51 | 3.35 |
| 43421 | 0.57 | Premium | E | SI2 | 61.2 | 57.0 | 1414 | 5.35 | 5.31 | 3.26 |
| 31061 | 0.27 | Premium | E | VVS2 | 61.8 | 59.0 | 752 | 4.18 | 4.14 | 2.57 |
| 49734 | 0.74 | Ideal | J | VS1 | 61.6 | 57.0 | 2154 | 5.77 | 5.83 | 3.57 |
| 16253 | 1.01 | Very Good | E | SI1 | 63.4 | 55.0 | 6501 | 6.38 | 6.42 | 4.06 |
| 34938 | 0.27 | Good | E | VS1 | 57.5 | 63.0 | 377 | 4.24 | 4.28 | 2.45 |
| 35407 | 0.32 | Ideal | E | VS2 | 61.9 | 55.0 | 900 | 4.43 | 4.42 | 2.74 |

### 按列连接

让我们定义两个数据框`df_1`和`df_2`，以便按列连接它们。

`I[7] df_1=df[['carat','cut','color']]` 选择数据的子集。

`I[8] df_2=df[['depth','table','price']]` 选择数据的子集。

`I[9] df_1.head()`

*   显示`df_1`的前 5 条记录。

`O[9]`

|  | carat | cut | color |  |
| --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |  |
| 1 | 0.21 | Premium | E |  |
| 2 | 0.23 | Good | E |  |
| 3 | 0.29 | Premium | I |  |
| 4 | 0.31 | Good | J |  |

`I[10] df_2.head()`

*   显示`df_2`的前 5 条记录。

`O[10]`

|  | depth | table | price |
| --- | --- | --- | --- |
| 0 | 61.5 | 55.0 | 326 |
| 1 | 59.8 | 61.0 | 326 |
| 2 | 56.9 | 65.0 | 327 |
| 3 | 62.4 | 58.0 | 334 |
| 4 | 63.3 | 58.0 | 335 |

`I[11] df_1_2=pd.concat([df_1,df_2],axis=1)`

*   按列连接两个数据框。

选项`axis=1`按列连接两个数据框。

`I[12] df_1_2.head()` 显示`df_1_2`的前 5 行。

`O[12]`

|  | carat | cut | color | depth | table | price |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | 61.5 | 55.0 | 326 |
| 1 | 0.21 | Premium | E | 59.8 | 61.0 | 326 |
| 2 | 0.23 | Good | E | 56.9 | 65.0 | 327 |
| 3 | 0.29 | Premium | I | 62.4 | 58.0 | 334 |
| 4 | 0.31 | Good | J | 63.3 | 58.0 | 335 |

### 连接数据框

定义一个包含颜色及其对应描述（`color_desc`）的新数据框。

`I[13]`

```python
df_color = pd.DataFrame({'color':['E','I','J','D','H'],'color_desc':['E_color','I_color','J_color','D_color','H_color']})
```

`I[14] df_color` 显示整个数据框`df_color`。

`O[14]`

|  | color |  | color_desc |
| --- | --- | --- | --- |
| 0 | E |  | E_color |
| 1 | I |  | I_color |
| 2 | J |  | J_color |
| 3 | D |  | D_color |
| 4 | H |  | H_color |

要将`df_color`与另一个`df`连接，我们首先需要将连接键列转换为索引。

`I[15] df_color=df_color.set_index('color')`

*   将列`color`设置为`df_color`数据框的索引。

`I[16] df_joined = df_1.join(df_color)` 连接两个数据框。

`I[17] df_joined` 显示连接后的数据框。

`O[17]`

|  | carat | cut | color | color_desc |
| --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | E_color |
| 1 | 0.21 | Premium | E | E_color |
| 2 | 0.23 | Good | E | E_color |
| 3 | 0.29 | Premium | I | I_color |



## 5.9 插入新列与行

我们可以向数据框中插入新列。在本练习中，我们将使用列表推导式来创建颜色名称列表。

`color` 列的值 `'E'`、`'D'` 和其他颜色分别映射到 `'E_color'`、`'D_color'` 和 `'H_color'`。

执行列表推导式

`I[1]` `color_list=['E_color' if c == 'E' else ('D_color' if c=='D' else 'H_color') for c in df_1.color ]`

查看 `color_list` 的前 5 个元素。

`I[2]` `color_list[:5]`

`O[2]` `['E_color', 'E_color', 'E_color', 'H_color', 'H_color']`

`I[3]` `type(color_list)` 显示对象 `color_list` 的类型。

`O[3]` `list`

查看 `df_1` 的前 3 行。

`I[4]` `df_1.head(3)` 显示 `df_1` 的前 3 条记录。

`O[4]`

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.21 | Premium | E |
| 2 | 0.23 | Good | E |

在列索引 1（第 2 列位置）插入 `color_name` 列。

`I[5]` `df_1.insert(loc=1,column='color_name',value=color_list)`

`I[6]` `df_1.head()` 显示前 5 行。

`O[6]`

|  | carat | color_name | cut | color |
| --- | --- | --- | --- | --- |
| 0 | 0.23 | E_color | Ideal | E |
| 1 | 0.21 | E_color | Premium | E |
| 2 | 0.23 | E_color | Good | E |
| 3 | 0.29 | H_color | Premium | I |
| 4 | 0.31 | H_color | Good | J |

删除 `color_name` 列。

`I[7]` `df_1=df_1.drop('color_name',axis=1)`

`I[8]` `df_1.head()` 显示前 5 行。

`O[8]` 不再包含 `color_name` 列。

|  |  | carat | cut | color |
| --- | --- | --- | --- | --- |
| 0 |  | 0.23 | Ideal | E |
| 1 |  | 0.21 | Premium | E |
| 2 |  | 0.23 | Good | E |
| 3 |  | 0.29 | Premium | I |
| 4 |  | 0.31 | Good | J |

插入新列

`I[9]` `df_1['color_name_last']=color_list`

*   从 `color_list` 创建一个新列 `color_name_last`。

`I[10]` `df_1.head()` 显示前 5 行。

`O[10]`

|  | carat | cut |  | color | color_name_last |
| --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal |  | E | E_color |
| 1 | 0.21 | Premium |  | E | E_color |
| 2 | 0.23 | Good |  | E | E_color |
| 3 | 0.29 | Premium |  | I | H_color |
| 4 | 0.31 | Good |  | J | H_color |

使用 `assign()` 方法创建新列

或者，我们可以使用 `assign()` 方法来创建新列并设置其值。

首先，让我们从数据框 `df_1` 中移除现有的 `color_name_last` 列。

`I[11]` `df_1=df_1.drop('color_name_last',axis=1)`

`I[12]` `df_1.head()`

`O[12]` 不再包含 `color_name_last` 列。

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.21 | Premium | E |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |

我们已经使用上述脚本移除了 `color_name_assign` 列。在下面的脚本中，我们将使用 `assign` 方法创建一个新列 `color_name_assign`。

`I[13]` `df_1=df_1.assign(color_name_assign = color_list)`

*   注意：`color_name_assign` 是一个变量。因此，它周围没有引号。

`I[14]` `df_1.head()` 显示 `df_1` 的前 5 行。

`O[14]`

|  | carat | cut | color | color_name_assign |
| --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | E_color |
| 1 | 0.21 | Premium | E | E_color |
| 2 | 0.23 | Good | E | E_color |
| 3 | 0.29 | Premium | I | H_color |
| 4 | 0.31 | Good | J | H_color |

移除新创建的列。

`I[15]` `df_1=df_1.drop('color_name_assign',axis=1)`

*   `axis=1` 表示按列操作。

在数据框底部插入行。

`I[16]` `df_row_insert = df_1[:5]` 从 `df_1` 中提取一个子集。

`I[17]` `new_row = [0.5,'Good','J']` 定义一个新行的值。

`I[18]` `df_row_insert` 显示插入前的数据框

`O[18]`

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.50 | Good | J |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |

在数据框末尾插入一行，等同于将另一个数据框追加到该数据框。

`I[19]` `new_df = pd.DataFrame(data=[new_row],columns=['carat','cut','color'])`

*   将数据值 `new_row` 作为列表的一个元素。

*   要输入多行，我们可以在数据列表中指定多个行值。

`I[20]` `new_df`

`O[20]`

|  | Carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.5 | Good | J |

`I[21]` `df_row_insert.append(new_df)`

*   将行追加到表格底部。

`O[21]`

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.50 | Good | J |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |
| 0 | 0.50 | Good | J |

在数据框顶部插入行

以下练习用于在现有数据框顶部插入一行。

`I[22]` `new_df.append(df_row_insert)`

*   将行插入到数据框顶部。

`O[22]`

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.50 | Good | J |
| 0 | 0.23 | Ideal | E |
| 1 | 0.50 | Good | J |
| 2 | 0.23 | Good | E |
| 3 | 0.29 | Premium | I |
| 4 | 0.31 | Good | J |

`ignore_index=False`

此选项保留原始数据框的索引不变。它避免对追加的索引执行重新索引操作。

`I[23]`

*   选择前三行。

*   将 `new_df` 追加到前三行。

*   将从索引 4 开始到数据框末尾的所有行追加到后面。

`df_row_insert[0:3].append(new_df).append(df_row_insert[3:],ignore_index=False)`

`O[23]`

|  | carat |  | cut | color |
| --- | --- | --- | --- | --- |
| 0 | 0.23 |  | Ideal | E |
| 1 | 0.50 |  | Good | J |
| 2 | 0.23 |  | Good | E |
| 0 | 0.50 |  | Good | J |
| 3 | 0.29 |  | Premium | I |
| 4 | 0.31 |  | Good | J |

`ignore_index=True`

它忽略数据框的原始索引，并为追加后的数据框生成新的索引。

`I[24]` `df_row_insert[0:3].append(new_df).append(df_row_insert[3:],ignore_index=True)`

*   选项 `ignore_index=True` 会移除追加数据框的索引并重新索引。

*   如果选项 `ignore_index` 缺失或为 `False`，在本练习中，新插入的行的索引将为 0。

*   下面的示例是针对 `ignore_index=True` 的。

`O[24]`

|  | carat | cut | color |
| --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E |
| 1 | 0.50 | Good | J |
| 2 | 0.23 | Good | E |
| 3 | 0.50 | Good | J |
| 4 | 0.29 | Premium | I |
| 5 | 0.31 | Good | J |

## 5.10 数据分组

分组操作从数据框中提取聚合信息。

`I[1]` `df_grp = df` 保留数据框 `df` 的一个副本。

定义分组

`I[2]` `df_grp_cut=df_grp.groupby('cut')`

*   根据 `cut` 的不同值对行进行分组。

`I[3]` `df_grp_cut.groups.keys()`

*   显示分组键的值。

*   这些是 `cut` 的唯一值。

`O[3]` `dict_keys(['Fair', 'Good', 'Ideal', 'Premium', 'Very Good'])`

选择一个分组

`I[4]` `df_grp_cut.groups['Ideal']`

*   选择特定分组键（`'Ideal'`）的行。

`O[4]`

```
Int64Index([   
0,   11,    13,    16,    39,    40,    41,    51,    52,   55,
            ...
53900, 53915, 53919, 53923, 53924, 53925, 53926, 53929, 53935, 53939], dtype='int64', length=21551)
```

*   以上输出显示了 `Ideal` 分组的行索引。

`I[5]` `df_grp_cut.get_group('Fair').head()`

*   显示此分组的头部。

`O[5]`

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | 0.22 | Fair | E | VS2 | 65.1 | 61.0 | 337 | 3.87 | 3.78 | 2.49 |
| 91 | 0.86 | Fair | E | SI2 | 55.1 | 69.0 | 2757 | 6.45 | 6.33 | 3.52 |
| 97 | 0.96 | Fair | F | SI2 | 66.3 | 62.0 | 2759 | 6.27 | 5.95 | 4.07 |
| 123 | 0.70 | Fair | F | VS2 | 64.5 | 57.0 | 2762 | 5.57 | 5.53 | 3.58 |
| 124 | 0.70 | Fair | F | VS2 | 65.3 | 55.0 | 2762 | 5.63 | 5.58 | 3.66 |

聚合函数 `count()`

`I[6]` `df_grp_cut['price'].count()`

*   对每个分组应用函数 `count()`。



它统计每个分组的行数（记录数）。这里我们选择了`price`列来统计记录数；然而，如果我们选择任何其他列，记录数的统计结果将是相同的。

```
O[6]

cut

Fair          1610

Good          4906

Ideal        21551

Premium     13791

Very Good    12082

Name: price, dtype: int64
```

其他函数的应用，例如`mean`（均值）或`standard deviation`（标准差），如下所示。

### 聚合函数 `mean()`

```python
I[7] df_grp_cut['price'].mean()
```

它返回每个分组`price`列的平均值（均值）。

```
O[7]

cut

Fair         4358.757764

Good         3928.864452

Ideal        3457.541970

Premium     4584.257704

Very Good    3981.759891

Name: price, dtype: float64
```

### 对每个分组应用多个函数

除了应用单个函数，我们还可以对单个列应用多个函数。

```python
I[8] df_grp_cut['price'].agg({'mean','std'})
```

```
O[8]

|  | std | mean |

| --- | --- | --- |

| cut |  |  |

| --- | --- | --- |

| Fair | 3560.386612 | 4358.757764 |

| Good | 3681.589584 | 3928.864452 |

| Ideal | 3808.401172 | 3457.541970 |

| Premium | 4349.204961 | 4584.257704 |

| Very Good | 3935.862161 | 3981.759891 |
```

请注意`agg`函数为计算列（`std`和`mean`）分配的名称。

`rename()`方法为聚合列分配用户自定义的名称。

```python
I[9] df_grp_cut['price'].agg({'mean','std','count'}).rename(columns={'mean':'avg','std':'sigma','count':'Total_num'})
```

```
O[9]

|  | sigma | avg | Total_num |

| --- | --- | --- | --- |

| cut |  |  |  |

| --- | --- | --- | --- |

| Fair | 3560.386612 | 4358.757764 | 1610 |

| Good | 3681.589584 | 3928.864452 | 4906 |

| Ideal | 3808.401172 | 3457.541970 | 21551 |

| Premium | 4349.204961 | 4584.257704 | 13791 |

| Very Good | 3935.862161 | 3981.759891 | 12082 |
```

### 按两个分类列分组

```python
I[10] df_grp.head(3)
```

显示`df_grp`的前 3 行。

```
O[10]

|  | carat | cut | color | clarity | depth | table | price | x | y | z |

| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |

| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |

| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
```

```python
I[11] df_grp_cut_color=df_grp.groupby(['cut','color'])
```

*   按`cut`和`color`两列对数据框进行分组。

```python
I[12] df_grp_cut_color.groups.keys()
```

*   显示新创建的分组数据框的键。

```
O[12]

dict_keys([('Fair', 'D'), ('Fair', 'E'), ('Fair', 'F'), ('Fair', 'G'), ('Fair', 'H'), ('Fair', 'I'), ('Fair', 'J'), ('Good', 'D'), ('Good', 'E'), ('Good', 'F'), ('Good', 'G'), ('Good', 'H'), ('Good', 'I'), ('Good', 'J'), ('Ideal', 'D'), ('Ideal', 'E'), ('Ideal', 'F'), ('Ideal', 'G'), ('Ideal', 'H'), ('Ideal', 'I'), ('Ideal', 'J'), ('Premium', 'D'), ('Premium', 'E'), ('Premium', 'F'), ('Premium', 'G'), ('Premium', 'H'), ('Premium', 'I'), ('Premium', 'J'), ('Very Good', 'D'), ('Very Good', 'E'), ('Very Good', 'F'), ('Very Good', 'G'), ('Very Good', 'H'), ('Very Good', 'I'), ('Very Good', 'J')])
```

```python
I[13]

for (grp_name1,grp_name2),row_indexes in list(df_grp_cut_color.groups.items())[:10]:

print(grp_name1,grp_name2,len(row_indexes))
```

*   仅从分组列表中选择 10 个分组。
*   显示它们的名称和记录数。
*   `df_grp_cout_color.groups`返回一个字典，其中包含`group_names`及其对应的行索引。
*   `df_grp_cut_color.groups.items()`返回一个`dict_items`对象，包含所有项键及其对应的值。
*   `list()`将`items()`函数包装起来，将其转换为列表。

```
O[13]

Fair D 163

Fair E 224

Fair F 312

Fair G 314

Fair H 303

Fair I 175

Fair J 119

Good D 662

Good E 933

Good F 909
```

### 应用聚合函数

```python
I[14] df_grp_cut_color['price'].mean()[:10]
```

它对每个分组/子分组的`price`列应用`mean`函数，并显示前 10 条输出记录。

```
O[14]

cut   color

Fair  D        4291.061350

      E        3682.312500

      F        3827.003205

      G        4239.254777

      H        5135.683168

      I        4685.445714

      J        4975.655462

Good  D        3405.382175

      E        3423.644159

      F        3495.750275

Name: price, dtype: float64
```

### 应用多个聚合函数

我们可以对按多个键分组的数据框应用多个函数。

```python
I[15] df_grp_cut_color['price'].agg(['mean','std','count'])[:10]
```

它对每个分组/子分组的`price`列应用聚合函数`mean`、`std`和`count`。

```
O[15]

|  |  | mean | std | count |

| --- | --- | --- | --- | --- |

| cut | color |  |  |  |

| --- | --- | --- | --- | --- |

| Fair | D | 4291.061350 | 3286.114238 | 163 |

| E | 3682.312500 | 2976.651645 | 224 |

| F | 3827.003205 | 3223.302685 | 312 |

| G | 4239.254777 | 3609.644379 | 314 |

| H | 5135.683168 | 3886.481847 | 303 |

| I | 4685.445714 | 3730.271132 | 175 |

| J | 4975.655462 | 4050.458933 | 119 |

| Good | D | 3405.382175 | 3175.148710 | 662 |

| E | 3423.644159 | 3330.702061 | 933 |
```

## 5.11 快速绘图

`pandas`包内置了将数据可视化为图形格式的方法。虽然我们通常使用`matplotlib`中的`pyplot`包，但我们也使用 Pandas 的内置方法来执行一些数据的快速绘图。

```python
I[1] df.head()
```

显示数据框`df`的前 5 条记录。

```
O[1]

|  | carat | cut | color | clarity | depth | table | price | x | y | z |

| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |

| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |

| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |

| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |

| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
```

为了说明`pyplot`和`pandas`中的选项，我们将在练习中同时使用这两个包`pyplot`和`pandas`的方法。

### 价格与切割

```python
I[2] from matplotlib import pyplot as plt
```

*   导入`pyplot`包并起别名为`plot`。

```python
I[3]

plt.figure(1)

df.groupby('cut')['price'].mean().plot(kind='bar');
```

*   通过标签`1`创建一个空的绘图画布。
*   按`cut`列对数据进行分组。
*   选择`price`列。
*   对每个分组的`price`列应用`mean`函数。
*   在条形图中绘制平均`price`与`cut`的关系。

```
O[3]

![](img/image00771.jpeg)
```

### 价格与颜色

```python
I[4] df.groupby('color')['price'].mean().plot(kind='bar');
```

*   按`color`列对数据进行分组。
*   从分组后的数据框中选择`price`列。
*   对每个分组的`price`列应用`mean`函数。
*   在条形图中绘制平均`price`与`color`的关系。

```
O[4]

![](img/image00772.jpeg)
```

### 价格与净度

```python
I[5] df.groupby('clarity')['price'].mean().plot(kind='bar');
```

*   按`clarity`列对数据框进行分组。
*   选择`price`列。
*   对每个分组的`price`列应用`mean`函数。
*   在条形图中绘制平均`price`与`clarity`的关系。

```
O[5]

![](img/image00773.jpeg)
```

### 绘制按多个键分组的数据

```python
I[6]

fig,ax=plt.subplots(nrows=1,ncols=1,sharex=True,sharey=True,figsize=(10,6))

df.groupby(['cut','color'])['price'].mean().plot(kind='bar',axes=ax);
```

*   `pyplot`包创建一个具有 1 行 1 列的绘图画布，并具有以下属性。
    *   `sharex`：所有子图的 x 轴刻度相同。当一个画布中有多个子图时，此属性有效。在我们的例子中，只有一个子图；因此它在这里无效。
    *   `sharey`：所有子图的 y 轴刻度相同。当一个画布中有多个子图时，此属性适用。
    *   画布（图形）的尺寸为`10 x 6`英寸。
*   按`cut`和`color`两个键对数据进行分组。
*   对每个子分组的`price`列应用`mean`函数。



## 5.12 总结

恭喜。

到目前为止，我们已经学习了基本数据结构、Python 编程流程与循环、数据绘图、NumPy 包以及`pandas`。

我们已经针对 Pandas 的数据框实践了以下项目：

1.  从`.csv`或`url`读取数据到`pandas`数据框。
2.  查看数据框的形状以及行/列的名称。
3.  选择特定的行或列。
4.  过滤、排序和重塑（透视）。
5.  提取摘要信息、合并数据框以及对数据进行分组。
6.  使用`pandas`内置方法通过快速绘图来可视化数据。

## 5.13 术语和命令回顾

| 序号 | 术语 | 简要描述 |
| :--- | :--- | :--- |
| 1 | `data frame` | `pandas`方法`DataFrame()`定义了表格格式的数据。 |
| 2 | `pandas` | 用于处理称为`pandas`的表格数据的 Python 包。 |
| 3 | `numpy` | 用于处理数值数据的 Python 包。 |
| 4 | `nan` | 非数字。 |
| 5 | `type()` | 返回对象的类型。 |
| 6 | `Series()` | `pandas`数据框的构建块。`pandas`数据框的每一列都是`Series`的形式。 |
| 7 | `read.csv()` | 将`.csv`数据文件读取到`pandas`数据框中。 |
| 8 | `head()` | 返回`pandas`数据框的前 5 行或记录。 |
| 9 | `tail()` | 返回`pandas`数据框的最后 5 行。 |
| 10 | `index` | `pandas`数据框的索引。 |
| 11 | `columns` | `pandas`数据框的列名。 |
| 12 | `describe()` | 显示`pandas`数据框的描述性统计信息。 |
| 13 | `iloc[]` | 通过索引号选择特定的行和列。 |
| 14 | `loc[]` | 通过名称选择特定的行和列。 |
| 15 | `drop()` | 从数据框中移除一列或一行。 |
| 16 | `inplace=TRUE` | `drop()`所做的更新将直接应用于现有数据框。 |
| 17 | `to_numpy()` | 将`pandas`数据框转换为 NumPy 数组。 |
| 18 | `where()` | 应用过滤条件以选择特定记录。 |
| 19 | `dropna()` | 移除包含`na`值的行。 |
| 20 | `str.startswith()` | 选择以给定字符开头的行。 |
| 21 | `str.contains()` | 选择包含给定字符的行。 |
| 22 | `str.endswith()` | 选择以给定字符结尾的行。 |
| 23 | `sort_index()` | 根据数据框的索引值排列行。默认情况下，按`升序`排序。 |
| 24 | `ascending=False` | 按降序对数据或索引进行排序。 |
| 25 | `sort_values()` | 根据给定列的值对数据框进行排序。默认情况下，按`升序`排序。 |
| 26 | `drop_duplicates()` | 从数据框中移除重复的行。 |
| 27 | `pivot(index,columns,values)` | 将数据框转换为透视数据框，其中行作为`index`，列作为`columns`，表中的值作为`values`。 |
| 28 | `unstack()` | 将数据框转换为非堆叠格式。它将一列及其行值放置，然后是下一列及其行值，依此类推。 |
| 29 | `dtypes` | 返回 Pandas 的数据类型。 |
| 30 | `info()` | 返回数据框的列名及其数据类型。 |
| 31 | `mean()` | 数据框某一列的平均值。 |
| 32 | `std()` | 数据框某一列的标准差。 |
| 33 | `quantile()` | 返回列值的分位数。 |
| 34 | `median()` | 查找某一列的中位数。 |
| 35 | `unique()` | 获取某一列的唯一（不重复）值。 |
| 36 | `value_counts()` | 返回每个唯一值的记录计数。 |
| 37 | `isna()` | 检查列值是否为`na`。 |
| 38 | `all()` | 检查某一列的所有值是否满足给定条件。 |
| 39 | `all(axis=1)` | 检查某一行的值是否满足给定条件。 |
| 40 | `any()` | 检查某一列中的任何值是否满足给定条件。 |
| 41 | `shape` | 返回数据框的行数和列数。 |
| 42 | `sample` | 从数据框中返回随机记录（行）。 |
| 43 | `random_state` | 设置随机数生成算法的状态。它有助于我们在未来的运行中重新生成相同的随机数。 |
| 44 | `concat(axis=1)` | 按列连接两个数据框。 |
| 45 | `set_index()` | 将数据框的索引设置为新的索引值。 |
| 46 | `join()` | 通过索引连接两个独立的数据框。 |
| 47 | `insert(loc,column,value)` | 在列位置`loc`插入一个`column`，其值为`value`。 |
| 48 | `assign()` | 使用值列表创建一个新列。 |
| 49 | `append()` | 追加两个数据框。 |
| 50 | `append(ignore_index=FALSE)` | 避免对组合数据框的追加索引进行重新索引。 |
| 51 | `groupby()` | 根据给定的键列将数据框转换为组。 |
| 52 | `groups.keys()` | 分组数据框的键。 |
| 53 | `groups[]` | 通过组的键名选择一个组。 |
| 54 | `get_group[]` | 通过组的键名选择一个组。 |
| 55 | `count()` | 返回行数。 |
| 56 | `agg()` | 对分组数据框应用聚合函数，例如`mean()`和`median()`。 |
| 57 | `groups.items()` | 同时返回键的值及其关联的行。 |
| 58 | `figure()` | 为绘图操作定义一个画布。 |



| 59 | `plot(kind='bar')` | 绘制垂直条形图。 |
| 60 | `subplots()` | 将整个画布划分为更小的子图。 |
| 61 | `plot(kind='bar',axes=ax)` | 在由对象 `ax` 标记的子图上绘制垂直条形图。 |
| 62 | `plot(kind='barh')` | 绘制水平条形图。 |
| 63 | `hist()` | 绘制数据框的直方图，并指定分箱数量。 |
| 64 | `plot(kind='scatter')` | 绘制散点图。 |
| 65 | `alpha` | 设置图表的透明度（颜色的透明程度）。 |
| 66 | `color` | 为图表分配特定颜色。 |
| 67 | `plot(kind='box')` | 为给定数据绘制“箱线”图。 |
| 68 | `figsize=(a,b)` | 以‘a’英寸乘‘b’英寸为单位设置图表尺寸。 |
| 69 | `label` | 设置沿‘y 轴’的多个图表的名称。当图表在 y 轴上有多个系列时，此功能很有用。 |
| 70 | `legend(loc='best')` | 在图表区域上为图例框分配一个合适（最佳）的位置。 |

## 5.14 问题

1.  编写代码创建一个空的‘pandas’数据框。[提示：使用 `pd.DataFrame()` 并传入空输入。]

2.  数据框定义与结构：

    1.  使用‘Table_2.1’中显示的输入定义一个数据框。

    2.  这个数据框的布局是什么？[提示：使用 `info()`。]

    3.  将‘Age’列的数据类型从整数更改为浮点数。[提示：使用 `astype()`。]

Table_2.1

|  | Name | Age |
|---|---|---|
| 0 | Aman | 22 |
| 1 | Suraj | 17 |
| 2 | Hari | 23 |
| 3 | Bindu | 12 |

3.  从‘pandas’数据框中提取基本信息：

    1.  从互联网下载‘iris.csv’文件到本地文件夹。

    2.  使用‘pandas’的 `read_csv()` 加载‘iris.csv’文件。

    3.  查找数据框的行数和列数。

    4.  查看数据框的前 5 条和后 7 条记录。

    5.  数据框中有多少种花卉类型？

    6.  每种花卉类型的记录数是多少？[提示：使用 `value_counts()` 方法查找每种花卉类型的记录数。]

4.  使用 iris.csv 文件中的数据创建可视化图表：

    1.  绘制花萼长度与花瓣长度之间的散点图。这两个特征之间是否存在相关性？

    2.  查找每种花卉类型的平均花萼长度和平均花瓣长度。

    3.  为每种花卉类型的花萼和花瓣长度绘制条形图。

5.  从 iris.csv 数据框中提取统计信息：

    1.  查找花瓣长度第 1 和第 3 四分位数之间的记录数。[提示：第 1 四分位数是 25%分位数；第 3 四分位数是 75%分位数。]

    2.  查找花萼长度和花萼宽度的中位数。

    3.  查找所有四个特征（即花萼长度、花萼宽度、花瓣长度和花瓣宽度）的最小值和最大值。

6.  使用 diamond.csv 文件中的数据创建可视化图表。

    1.  从互联网下载‘diamond.csv’文件到本地文件夹。

    2.  使用 Pandas 的 `groupby()` 方法，查找每个‘cut’（切工）下这些特征（`x`、`y` 和 `z`）的平均值。

    3.  将每个‘cut’下这四个特征（`x`、`y` 和 `z`）的平均值绘制为条形图。

    4.  每种‘color’（颜色）类型的钻石平均价格是多少？

    5.  将每种‘color’的平均价格绘制为条形图。

    6.  特征‘table’（台面）最常用的值是什么？

    7.  将前 5 个最常用的‘table’值的行数绘制为条形图。

## 5.15 下一步是什么？

我们是否知道如何以模块化形式编写 Python 脚本，即编写函数？

到目前为止，我们已经学习了使用已定义包的内置函数或方法来编写 Python 代码。

我们能编写自己的函数吗？当然可以。

我们将在下一章学习用户自定义函数。这很令人兴奋。让我们开始吧！

# 6 函数

![气球动物贵宾犬](img/image00780.jpeg)

我们经常使用一组脚本来转换数据或训练机器学习模型。函数将这组脚本转换为单个代码块。之后，我们可以重复调用此函数，而无需复制整个脚本集。

在本章中，我们将学习：

-   定义函数，
-   定义和调用 Lambda 函数，
-   在‘pandas’数据框的特定列上应用函数，
-   处理空值。

## 6.1 定义函数

在我们的练习中，我们将定义一个简单的函数来计算给定数字‘n’的阶乘。

定义一个函数 `fact()`。

```python
def fact(n):
```

-   关键字 `def` 定义一个函数。
-   它位于函数名之前。
-   `()` 保存函数的输入参数（形参）。
-   冒号 `:` 结束函数的定义语句。
-   函数定义之后的缩进部分包含函数的代码块。

```python
    factorial_value = 1  # 初始化为 1。注意缩进。
    for i in range(1, n+1):  # 循环从 1 到 n+1-1=n。
        factorial_value = factorial_value * i  # 计算阶乘。
    return(factorial_value)  # 返回计算出的值。
```

调用函数

```python
fact(5)
```

它返回 5 的阶乘 = 5 x 4 x 3 x 2 x 1 = 120

```
120
```

递归函数

递归函数调用自身来计算中间值。

```python
def fact_recursive(n):  # 函数定义。
    if n==0:  # 退出条件。
        return(1)  # 注意此缩进。
    else:  # 计算阶乘。
        factorial_value = n * fact_recursive(n-1)
        return(factorial_value)
```

调用递归函数。

```python
fact_recursive(5)
```

它返回 5 的阶乘值 = 120。

```
120
```

多个输入

```python
def add_two(a, b=5):
```

-   接受两个输入，`a` 和 `b`。
-   `b` 的默认值是 5。
-   如果在调用此函数时未提供 `b` 的值，`b` 将采用默认值 5。

```python
    add_value = a + b  # 注意行缩进。
    return(add_value)  # 返回加法结果。
```

使用两个输入调用。

```python
add_two(2, 4)  # 输入参数为 a=2, b=4
```

```
6
```

仅使用一个输入调用。

```python
add_two(2)  # 'a' 是 2，'b' 的默认值是 5。
```

```
7
```

可变数量的输入

我们有时会遇到不知道函数确切输入参数数量的情况。例如，我们想定义一个函数来计算所有输入的总和；这里，我们不知道输入值的数量。

另一个例子是打印传递给函数的所有值。这里同样，我们不知道输入值的数量。

在这种情况下，我们将按如下方式传递多个输入。

显示所有值

```python
def show_all(*x):
```

-   将多个输入参数作为元组或列表传递。

```python
    for i in x:
        print(i)
```

```python
show_all([1,2,3,6,5,8])  # 八个输入作为单个列表传递。
```

```
[1, 2, 3, 6, 5, 8]
```

求和所有值

```python
def add_all(*x):  # 接受多个输入参数。
    return(sum(x))  # 将所有输入值相加。
```

```python
add_all(5,4,9,7)  # 输入四个值。
```

```
25  # 四个输入值的总和。
```

```python
add_all(5,4,9,7,6,9)  # 输入六个值。
```

```
40  # 六个输入值的总和。
```

以字典形式传递多个输入

如果我们想将输入值与其关联的名称一起传递，可以使用字典作为函数的输入参数。在这个字典中，键名是变量，键值是输入参数的值。

```python
def multi_arg(**x):  # 将输入作为字典传递。
    print('Variables passed:', x.keys())  # 打印输入变量的名称。
    print('Values passed:', x.values())  # 打印输入变量的值。
    print('argument passed:', x)  # 显示名称和值。
```

调用函数

```python
multi_arg(a=6, b=3, c=9)
```

以下输出显示了输入参数的组成部分。

```
Variables passed: dict_keys(['a', 'b', 'c'])
Values passed: dict_values([6, 3, 9])
argument passed: {'a': 6, 'b': 3, 'c': 9}
```

## 6.2 Lambda 函数

Pythonic 方式定义 Lambda 使得函数可以内联。Lambda 函数的一般语法如下。

`函数名 = lambda 输入变量: 计算表达式`

在我们的练习中，我们将定义一个 lambda 函数来将输入值加倍。

```python
f1 = lambda x: x*2  # 定义一个 lambda 函数 'f1'。
```




I[2] `f1(4)` 调用 lambda 函数 `f1`。

O[2] 8 是 lambda 函数 `f1` 的输出。

Lambda 函数用于计算输入的平方。

I[3] `f2 = lambda x: x*x` 定义了一个 lambda 函数 `f2`。

I[4] `f2(5)` 调用 lambda 函数 `f2`。

O[4] 25 是 lambda 函数 `f2` 的输出。

## 6.3 函数内部的函数

这是定义函数的一种特殊情况。它返回一个具有特定属性的函数（而非值）。之后，这个返回的函数会执行特定的任务。

例如，我们将定义一个名为 `outer_function` 的函数，它返回一个函数 `inner_function`。传递给 `outer_function` 的输入参数决定了 `inner_function` 中的计算方式。

在我们的例子中，如果我们将 2 传递给 `outer_function`，那么 `inner_function` 就会计算传递给它的数字的平方。

如果我们将 3 传递给 `outer_function`，那么 `inner_function` 就会计算传递给它的数字的立方。

I[5]
```python
def outer_function(power):
    def inner_function(x):
        x=pow(x,power)
        return(x)
    return(inner_function)
```
*   计算 `x` 的 `power` 次方，并将结果存储到 `x` 中。
*   最后的 return 语句位于 `inner_function` 之外，但在 `outer_function` 之内。

`outer_function` 接收 `power` 并使用这个 power 的值来定义 `inner_function`。之后，`outer_function` 返回已经包含了 `power` 值的 `inner_function`。如果我们用一个值 `x` 调用 `inner_function`，它将计算 `x` 的 `power` 次方。

### 平方

I[6] `square=outer_function(2)` 定义了 `square`。

变量 `square` 是一个函数，它
*   将初始化的 `power` 值设为 2。
*   需要一个数值作为输入 `x`。
*   计算 `x` 的平方。

I[7] `square(9)` 计算 9 的平方。

O[7] 81

### 立方

I[8] `cube=outer_function(3)` 定义了 `cube`。

变量 `cube` 是一个函数，它
*   将初始化的 `power` 值设为 3。
*   需要一个数值作为输入 `x`。
*   计算 `x` 的立方。

I[9] `cube(4)` 计算 4 的立方。

O[9] 64

## 6.4 Doc_string

它保存了函数的描述。我们可以使用 `help(function_name)` 来了解函数的描述。它向我们展示了来自函数 `doc_string` 文本的信息。

一个 `doc_string` 的示例如下。

I[10]
```python
def add_all(*x):
    """ This function returns the sum of all elements.
    """
    return(sum(x))
```

I[11] `help(add_all)`

O[11]
```
Help on function add_all in module __main__:

add_all(*x)
    This function returns the sum of all elements.
```

## 6.5 将函数应用于数据框

通常，我们想要转换数据框的某一列。我们可以通过循环遍历该列的每个元素来实现。然而，完成此转换任务的推荐且高效的方法是在该列上应用一个函数。

在我们的练习中，我们将使用 `diamond` 数据集。

I[1] `df = pd.read_csv('..//Data//diamonds.csv')`

`diamons.csv` 文件必须存储在本地 `Data` 文件夹中，才能通过 `pandas` 的 `read_csv` 方法读取。请注意根据文件位置更改文件路径。

I[2] `df.head(3)` 显示 `df` 的前 3 条记录。

O[2]
|  | Unnamed: 0 | carat |  | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 |  | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 2 | 0.21 |  | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 3 | 0.23 |  | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |

I[3] `df=df.drop('Unnamed: 0',axis=1)`
*   移除 `Unnamed: 0` 列。

I[4] `df.head(2)` 显示 `df` 的前两条记录。

O[4]
|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |

### 标准化函数

我们将在某一列上应用标准化函数。该函数从所有值中减去均值，然后除以（缩放）该列的标准差。

I[5] `mu=df.price.mean()` 计算平均 `price`。

I[6] `sigma=df.price.std()` 计算 `price` 的标准差。

I[7]
```python
def standardise_func(x):
    x_val = (x-mu)/sigma
    return(x_val)
```
*   标准化这些值。
*   返回计算后的值。

在我们标准化 `price` 列之前，我们将查看 `price` 列的描述性统计信息。

I[8] `df.price.describe()`

O[8]
```
count    53940.000000
mean      3932.799722
std       3989.439738
min        326.000000
25%        950.000000
50%       2401.000000
75%       5324.250000
max      18823.000000
Name: price, dtype: float64
```

让我们在应用标准化函数之前，查看 `price` 列的直方图。

I[9] `df.price.hist();`

O[9]
![](img/image00776.jpeg)

在 `price` 列上应用函数 `standardize_func`，并仅显示前 10 个元素。

I[10] `df.price.apply(standardize_func)[:10]`

O[10]
```
0   -0.904087
1   -0.904087
2   -0.903836
3   -0.902081
4   -0.901831
5   -0.901580
6   -0.901580
7   -0.901329
8   -0.901329
9   -0.901079
Name: price, dtype: float64
```

查看标准化后价格的直方图。

I[11] `df.price.apply(standardise_func).hist();`

O[11]
![](img/image00781.jpeg)

在这里，我们可以观察到，与之前未进行标准化绘制的直方图相比：
*   直方图的形状相同，
*   `x 轴` 的值现在范围从 -1 到 4，
*   `y 轴` 的值（计数）相同。

### 应用于多列

我们将在多列上应用一个函数。

I[12] `df_num=df[['carat','depth','price','x','y','z']]`
*   选择多列。

I[13] `df_num.head(2)` 显示 `df_num` 的前 2 条记录。

O[13]
|  | carat | depth | price |  | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | 61.5 | 326 |  | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | 59.8 | 326 |  | 3.89 | 3.84 | 2.31 |

I[14] `df_num.apply('mean',axis=0)`

这里，`mean` 函数按列作用于每一列。参数 `axis` 的默认值为 0 - 表示按列应用函数。

O[14]
```
carat       0.797940
depth      61.749405
price    3932.799722
x           5.731157
y           5.734526
z           3.538734
dtype: float64
```

### 筛选行

我们可以使用 `apply` 函数根据某些条件来标记数据框的行。一个函数可以将这些条件组合在一起。

让我们定义一个函数来检查给定列的元素是否大于特定值。

I[15]
```python
def greater_than_mean(x):
    flag = x>val
    return(flag)
```

I[16] `val=df_num.price.mean()`

如果一行的价格值大于平均 `price`，则将 `price_flag` 的值设置为 `True`；否则设置为 `False`。

I[17] `df_num=df_num.assign(price_flag=df_num.price.apply(greater_than_mean))`

I[18] `df_num.head()`

下面的输出显示了新创建的 `price_flag` 列及其根据上述函数得到的值。

O[18]
|  | carat | depth | price | x | y | z | price_flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | 61.5 | 326 | 3.95 | 3.98 | 2.43 | False |
| 1 | 0.21 | 59.8 | 326 | 3.89 | 3.84 | 2.31 | False |
| 2 | 0.23 | 56.9 | 327 | 4.05 | 4.07 | 2.31 | False |
| 3 | 0.29 | 62.4 | 334 | 4.20 | 4.23 | 2.63 | False |
| 4 | 0.31 | 63.3 | 335 | 4.34 | 4.35 | 2.75 | False |

选择 `price_flag` 为 `False` 的行。

I[19] `df_num[df_num.price_flag==False].head()`

O[19]
|  | carat | depth | price | x | y | z | price_flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | 61.5 | 326 | 3.95 | 3.98 | 2.43 | False |
| 1 | 0.21 | 59.8 | 326 | 3.89 | 3.84 | 2.31 | False |
| 2 | 0.23 | 56.9 | 327 | 4.05 | 4.07 | 2.31 | False |
| 3 | 0.29 | 62.4 | 334 | 4.20 | 4.23 | 2.63 | False |
| 4 | 0.31 | 63.3 | 335 | 4.34 | 4.35 | 2.75 | False |




选择 `price_flag` 为 `True` 的行。

```python
df_num[df_num.price_flag==True].head()
```

|  | carat | depth | price | x | y | z | price_flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5903 | 0.90 | 62.6 | 3933 | 6.14 | 6.19 | 3.86 | True |
| 5904 | 0.93 | 62.5 | 3933 | 6.15 | 6.28 | 3.87 | True |
| 5905 | 0.83 | 61.5 | 3933 | 6.09 | 6.07 | 3.74 | True |
| 5906 | 0.90 | 60.8 | 3933 | 6.14 | 6.17 | 3.74 | True |
| 5907 | 0.81 | 61.5 | 3933 | 6.01 | 5.96 | 3.68 | True |

## 6.6 空值处理

`null` 值在执行数值运算时会产生问题。由于这些值不是数字，它们无法与其他数值相加。在数据清洗练习中，数据分析师的主要任务就是清理这些 `null` 值。

我们可以通过以下方式清理这些 `null` 值：

*   从数据框中移除它们，
*   用零替换它们，或
*   用计算出的值替换它们。

查找任何值为 `null` 的列。

```python
df.isnull().any()
```

```
carat      False
cut        False
color      False
clarity    False
depth      False
table      False
price      False
x          False
y          False
z          False
dtype: bool
```

显示 `df` 的前 5 行。

```python
df.head()
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

从上面的脚本中，我们观察到这个数据框的列中没有 `null` 值。

为了我们的练习，让我们在现有数据框中引入一个 `null` 值。

```python
df.iloc[0,1]=np.nan
```

将元素 `(0,1)` 设置为 `null`。

```python
df.head()
```

显示 `df` 的前 5 行。

|  | carat |  | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 |  | NaN | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 |  | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 |  | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 |  | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 |  | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

现在，我们观察到 `cut` 列有一个 `null` 值。

```python
df.isna().any()
```

检查每列是否有任何元素为 `na`。

```
carat      False
cut        True
color      False
clarity    False
depth      False
table      False
price      False
x          False
y          False
z          False
dtype: bool
```

移除包含 `null` 值的行。

`dropna()` 方法移除包含 `null` 值的行。

```python
df.dropna().head()
```

移除包含 `null` 值的行。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |
| 5 | 0.24 | Very Good | J | VVS2 | 62.8 | 57.0 | 336 | 3.94 | 3.96 | 2.48 |

用空格替换 `null` 值。

我们可以用空格（`' '`）替换 `null` 值，而不是移除整行。

```python
df.fillna(' ').head()
```

用空格替换 `null`。

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 |  | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

NumPy 的 `Nan` 值

在 NumPy 中，`Nan`（非数字）指的是 `null` 值。

```python
df.loc[0,'x'] = np.nan
```

用 `nan` 填充 `[0,'x']` 的值。

```python
df.head()
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | NaN | E | SI2 | 61.5 | 55.0 | 326 | NaN | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.2 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

下面的脚本显示了 `cut` 和 `x` 列中的 `Nan` 值。

```python
df.isna().any()
```

```
carat      False
cut        True
color      False
clarity    False
depth      False
table      False
price      False
x          True
y          False
z          False
dtype: bool
```

用 `x` 列的平均值替换 `x` 列中的 `Nan`。

```python
df['x']=df.x.fillna(np.mean(df.x)).head()
```

```python
df.head()
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | NaN | E | SI2 | 61.5 | 55.0 | 326 | 5.73119 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89000 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05000 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20000 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34000 | 4.35 | 2.75 |

用分类特征的 `mode` 值替换 `Nan`。

```python
df.cut.mode()
```

```
0    Ideal
dtype: object
```

```python
df.cut=df.cut.fillna(df.cut.mode())
```

```python
df.head(3)
```

|  | carat | cut | color | clarity | depth | table | price | x | y | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 5.73119 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89000 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05000 | 4.07 | 2.31 |

## 6.7 总结

恭喜！

在本章中，我们学习了：

1.  定义函数，
2.  向函数传递参数，
3.  在 Pandas 数据框上应用函数，以及
4.  处理 Pandas 数据框中的 `null` 值。

## 6.8 术语和命令回顾

| 序号 | 术语 | 简要描述 |
| --- | --- | --- |
| 1 | 函数 | 用于执行特定任务的用户自定义函数。 |
| 2 | 递归函数 | 函数调用自身以在循环中执行任务。例如，计算一个数的阶乘需要重复计算比原数小 1 的数的阶乘。 |
| 3 | 默认值 | 如果在调用函数时输入参数缺失，则输入参数假定为此值。 |
| 4 | 多个参数 | 函数可以接受多个参数作为输入，形式可以是列表、元组或字典。 |
| 5 | lambda 函数 | 它是一个内联函数，格式如下。`函数名 = lambda 输入变量: 计算` |
| 6 | 函数内函数 | 一个函数返回一个内部函数。 |
| 7 | doc_string | 描述函数的帮助信息。 |
| 8 | `apply()` | 在 Pandas 的特定列或列上应用一个函数。 |
| 9 | 标准化 | 一种通过从每个元素中减去 `mean` 值并按其标准差进行缩放来转换数据的方法。 |
| 10 | 空值 | 该值不是数字，但存在于数值数组中。 |
| 11 | NumPy 中的 Nan | NumPy 有一个常量值来表示 `Nan` 值。它是 `numpy.nan`。 |



| 12 | `fillna()` | 替换‘pandas’数据框中‘null’值的方法。 |

## 6.9 问题

1.  我们需要使用以下公式转换‘diamond’数据框的‘depth’特征

![](img/image00782.jpeg)

![](img/image00783.jpeg)

![](img/image00784.jpeg)

注意：使用此公式转换数值被称为数据标准化。由于它从每个元素中减去‘均值’，转换后的数据以 0 为中心。

提示：

1.  编写一个执行标准化的函数。

2.  将此函数应用于‘depth’列。

2.  对于‘diamond’数据框，使用以下步骤观察‘carat’值是否为‘对数正态分布’。

    1.  绘制 carat 的直方图。

    2.  使用 ![](img/image00785.jpeg) 对 carat 的值进行对数变换。

    3.  绘制 carat 对数值的直方图。

    4.  观察到与转换前绘制的第 1 个直方图相比，第 2 个直方图类似于正态分布（高斯分布）。

注意：在数据分析或机器学习问题中，我们经常会遇到非正态分布的数据，但其对数变换是正态分布。在这种情况下，我们使用对数变换后的值作为特征。

3.  计算钻石的体积。

    1.  将列‘x’、‘y’和‘z’相乘以获得每个钻石的体积。

    2.  创建一个新特征‘volume’来存储上述计算的值。

    3.  查找每种‘cut’类型的平均‘volume’。

    4.  ‘cut’和平均‘volume’之间是否存在任何趋势？

提示：

计算出的‘volume’将如下所示。

|  | Unnamed: 0 | carat | cut | color | clarity | depth | table | price | x | y | z | volume |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 | 38.202030 |
| 1 | 2 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 | 34.505856 |
| 2 | 3 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 | 38.076885 |
| 3 | 4 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 | 46.724580 |
| 4 | 5 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 | 51.917250 |

每种‘cut’类型的‘volume’将如下所示。

```
cut
Fair         164.950549
Good         136.257267
Ideal        115.394912
Premium      145.052128
Very Good    130.999722
Name: volume, dtype: float64
```

4.  使用 lambda 函数：

    1.  在‘cut’列的任意 3 行中插入‘null’值。

    2.  计算‘cut’列的‘众数’值。这是‘cut’列中出现最频繁的值。

    3.  编写一个 lambda 函数，用其众数值替换‘cut’列中的空值。

5.  定义一个 lambda 函数，组合‘cut’和‘color’的第一个字符以创建新列‘cut_and_color’。

提示：使用 lambda 函数 `x["cut"][0]+x["color"]` 并沿轴‘1’应用它。

结果将如下所示。

```
0        IE
1        PE
2        GE
3        PI
4        GJ
         ..
53935    ID
53936    GD
53937    VD
53938    PH
53939    ID
Length: 53940, dtype: object
```

## 6.10 下一步是什么？

此学习路径帮助您处理数据以提取其固有模式和隐藏关系。这将是您探索数据和分析特征间依赖关系的知识库。这种数据转换知识将使您能够设计机器学习模型来预测未来的输出。

以下是一些练习这些 Python 命令的建议。

1.  将此知识应用于互联网上可用的样本数据，

2.  在个人博客上发布数据分析主题的白皮书，

3.  为同伴学习者进行 Python 培训，

4.  参与讨论论坛回答他人提出的问题，以及

5.  最重要的是，“帮助他人就是帮助自己”。

# 7 参考文献

| [1] | "Bit bucket repository," [在线]. 可用: https://bitbucket.org/kousikroyacademic/public_repository/src/master/data/Census%20Income.csv. |
| [2] | "BitBucket," [在线]. 可用: https://bitbucket.org/kousikroyacademic/public_repository/src/master/data/diamonds.csv. |
| [3] | "Bit Bucket repository," [在线]. 可用: https://bitbucket.org/kousikroyacademic/public_repository/src/master/data/iris.csv. |

# 8 索引

`__len__`, 22, 29

`__main__`, 232

## A

`abs`, 125

`add`, 119

`agg`, 77, 86, 205

`Aggregate`, 134

`AirPassengers`, 14

`all`, 189

`alpha`, 67, 216

`any`, 189, 238

`append`, 30, 44, 201

`apply`, 234

`Apply`, 232

`arange`, 148

`argmax`, 37, 137

`argmin`, 37

`argsort`, 37

算术运算, 118

`array`, 109

`Array`, 35

`ascending`, 179

`assign`, 199

赋值运算符, 19

`astype`, 38, 112

`ax`, 81

`axes`, 213

`axis`, 117, 135, 145, 146, 190

## B

`bar`, 87, 210

`best`, 219

`bins`, 71

`Break`, 51

`Broadcasting`, 127

## C

`color`, 67, 93

`colormap`, 79

`column`, 197

`columns`, 62, 166, 183

比较数组, 152

`concat`, 193, 195

`concatenate`, 145

`contains`, 178

`Continue`, 52

连续变量, 81

一个连续变量, 82

两个连续变量, 84

控制语句, 51

`Break`, 51

`Continue`, 52

`If-else`, 51

`Pass`, 53

复制数组, 112

`copy`, 114

`cos`, 118, 122, 123

`count`, 22, 30, 73, 205

创建数据框, 160

`csv.reader`, 13

`cumsum`, 139

## D

`data ()`, 14

数据与程序控制, 25

数据清洗, 61

数据框, 159

数据结构, 26

数据表, 159

数据类型, 26

`DataFrame`, 69, 78, 80, 161

`decimals`, 123

`deep_copy`, 114

`def`, 44, 226, 228

`delete`, 145

`delimiter`, 151

`density`, 82

`describe`, 16, 166, 186, 233

描述性统计, 16

`diamonds`, 162

`Dictionary`, 42

`dir`, 21

离散变量, 64

一个离散变量, 64

两个离散变量, 66

磁盘, 149

`divide`, 121

`dot`, 124, 126

`drop`, 174, 198, 232

`drop_duplicates`, 182

`dropna`, 176, 240

`dtype`, 38, 80, 110

`dtypes`, 185

## E

`else`, 154, 196

`endswith`, 179

`exp`, 123

指数, 122

`eye`, 148

## F

`factorial`, 226

`False`, 153, 180

`figsize`, 66, 218

`figure`, 210

`files`, 150

`fillna`, 240, 242

过滤, 153, 174

`flatten`, 141

`float`, 112

`float64`, 162

`for`, 226

`For`, 47

`format`, 126

`from matplotlib import pyplot`, 60

`from pydataset import data`, 14

`function`, 226

函数, 225

## G

`Generator`, 44

`get`, 44

`get_group`, 204

Google collab, 8

`grid`, 64

分组数据, 203

`groupby`, 73, 203, 210

## H

`head`, 17, 61, 164, 166, 174, 185

`help`, 231

`hist`, 64, 82, 215, 233

`histogram`, 17

`histtype`, 71

`hstack`, 147

## I

`if`, 154, 196

`If-else`, 51

`ignore_index`, 202

`iloc`, 80, 166

`import csv`, 13

`import numpy`, 116

`import pandas`, 17

导入 pandas, 60

`in`, 207, 226

`index`, 22, 30, 62, 77, 165, 183

索引, 248

索引, 131

`info`, 185

数组信息, 111

`Initial`, 147

`inner_function`, 230

`insert`, 30, 144, 197

`int`, 112

`iris`, 13

`isna`, 239

`isnull`, 238

`items`, 43, 207

`iter`, 47

## K

`keys`, 42, 203

`kind`, 73, 79, 82, 210

## L

`label`, 67, 218

标签、图例和颜色, 93

`lambda`, 85, 230

Lambda 函数, 229

`legend`, 67, 219

`len`, 9, 29, 111

线性代数运算, 124

`linspace`, 148

`list`, 46, 47, 62

`List`, 26

列表推导式:, 33

列表推导式, 49

`load`, 149

加载.csv 文件, 12

加载数据进行分析, 12

加载内置数据集, 14

`loading`, 149

在文本文件上加载数组, 151

`loc`, 169, 174, 197

`log10`, 123

`log2`, 123

`logarithm`, 122

逻辑比较运算符, 20

循环, 47

`For`, 47

`While`, 49

## M

MAE (平均绝对误差), 125

`map`, 85

`max`, 9, 136

`mean`, 77, 91, 138, 187, 205

`median`, 138, 188

成员运算符, 20

`min`, 9, 136

`mod`, 122

`mode`, 242

`Mode`, 121

`multiply`, 120

## N

`nan`, 160, 239

`ndim`, 111

`next`, 34, 46, 47

`npz`, 150

`Numeric`, 174

数值运算, 108

numpy 包, 109

## O

python 中的对象, 21

一个连续变量和一个离散变量, 90

一个连续变量, 82

一个离散变量, 64

`ones`, 147

`operator`, 18

## P

Pandas 数据序列, 161

从列表创建 pandas 数据框, 160

`Pass`, 53

`percentile`, 139

`pip install`, 14

`pip install matplotlib`, 60

`pivot`, 183

`placeholder array`, 147

绘图, 59

`pop`, 43

`print`, 9

Pyplotlib, 60

Python 编辑器, 8

Python IDE, 10

## Q

`quantile`, 139, 187

快速绘图, 209

## R



[random, 149]

[random_state, 191, 193]

[range, 226]

[RangeIndex, 165]

[ravel, 141]

[read_csv, 17, 60, 162, 163]

[read_fwf, 163]

[从文件夹读取 CSV 文件, 162]

[从 URL 读取 CSV 文件, 163]

[recursive, 227]

[参考文献, 247]

[remove, 30]

[rename, 206]

[reshape, 130, 142]

[重塑, 140]

[resize, 143]

[return, 45, 226, 227]

[reverse, 31]

[RMSE, 124]

[round, 123, 127]

## S

[s, 81]

[sample, 191]

[save, 149]

[savetxt, 151]

[savez, 150]

[保存, 149]

[scatter, 85]

[Series, 162]

[set_index, 196]

[shape, 39, 111, 190]

[sharex, 213]

[sharey, 66, 213]

[show, 64]

[sin, 123]

[sine, 122]

[size, 39]

[切片, 131]

[sort, 31, 117]

[sort_values, 180]

[数组排序, 116]

[sqrt, 124]

[square, 124]

[startswith, 177]

[std, 138, 187, 205]

[str, 177]

[str.strip, 63]

[String, 177]

[subplots, 66, 213]

[子集设置, 131]

[subtract, 120]

[sum, 9, 45, 135]

[摘要信息, 185]

[suptitle, 66]

## T

[T, 76, 140]

[tail, 61, 164]

[title, 70]

[tolist, 40]

[transpose, 40]

[转置, 130]

[True, 153, 237]

[元组, 40]

[两个连续变量, 84]

[两个离散变量, 66]

[type, 16, 161]

## U

[unique, 188]

[unstack, 73, 184, 214]

[update, 43]

## V

[value, 197]

[value_counts, 188]

[values, 43, 62, 183]

[向量, 129]

[view, 113]

[查看数据, 164]

[vstack, 146]

## W

[where, 176]

[while, 44]

[While, 49]

[with open, 13]

## Y

[ylabel, 86]

## Z

[zeros, 147]

[zip, 77, 154]

[Zip, 33]
