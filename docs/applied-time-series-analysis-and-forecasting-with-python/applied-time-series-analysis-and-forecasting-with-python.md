# Python 应用时间序列分析与预测


## 前言

这是一个数据丰富的时代，数据几乎无处不在。当今最大的挑战之一是如何处理各种各样的数据。众所周知，时间序列数据是最常见的数据类型。因此，分析和预测时间序列的方法和技术已成为处理现实世界数据问题不可或缺的工具之一。本书的一部分内容正是关于这些方法和技术。它将介绍广泛的时间序列模型和构建充分模型的方法。另一部分是关于通用编程语言Python。Python的历史相对较短，但其受欢迎程度一直在稳步上升。近年来，Python在解决数据科学问题和人工智能挑战方面一直占据领先地位。本书将向您展示如何使用Python及其扩展包来实现时间序列分析和预测。因此，它是时间序列分析原理与Python编程的有机结合。

本书源于黄灿泉自2003年以来在厦门大学讲授的时间序列分析课程。超过18年的时间序列分析课程教学经验，使他认识到并理解了学生学习这门课程的困难。因此，在撰写本书的过程中，他一直尽力使本书对读者友好且有趣，希望读者能够彻底而快速地掌握时间序列分析的精髓。

本书面向本科生和研究生，以及所有对使用Python进行时间序列分析和预测感兴趣的人。要理解本书，只需要具备概率论和统计学的预备知识，这相当于本科生两个学期的概率与统计课程。此外，线性（矩阵）代数知识有助于更好地理解本书的第7-9章。

黄灿泉撰写了本书的每一章以及Python代码，并对全书负责。阿拉·彼得鲁希娜验证了Python代码并创建了Quantlets，数值示例的代码已用小符号🔍标出。我们相信，这些在www.quantlet.com和https://github.com/QuantLet/pyTSA/上公开可用的Quantlets为统计科学知识的传播做出了宝贵贡献。我们欢迎本书的所有读者对我们现有的代码提出修改建议，或添加其他编程语言的代码。与沃尔夫冈·卡尔·赫尔德教授共同开发的免费在线配套课程可通过https://quantinar.com获取。

我们要感谢Guido van Rossum、Python软件基金会以及所有开源Python包开发者，使Python在各个领域的应用成为可能。特别感谢牛津大学的Kevin Sheppard回答我们关于他优秀的Python包arch的咨询，并感谢匿名审稿人的建议。我们还要感谢Veronika Rosteck、Daniel Ignatius Jagadisan和施普林格团队的支持和耐心。

阿拉·彼得鲁希娜要感谢柏林洪堡大学IRTG 1792的沃尔夫冈·卡尔·赫尔德教授和所有同事的帮助和宝贵建议，以及她的父母、姐妹和儿子无条件的支持和鼓励。

黄灿泉要感谢杨向群教授、王梓坤教授和顾明高教授在他研究生学习期间的指导。他特别感谢沃尔夫冈·卡尔·赫尔德教授邀请他访问柏林洪堡大学。他感谢北卡罗来纳大学夏洛特分校的蒋建成、北卡罗来纳大学教堂山分校的朱宏图和香港中文大学的宋心远的鼓励。最后，他感谢家人的爱和理解。

厦门，中国
柏林，德国
2022年5月

黄灿泉
阿拉·彼得鲁希娜


# 第1章
时间序列概念与 Python

好的开始是成功的一半。在本章中，我们将通过观察一些现实生活中的时间序列示例来理解时间序列的概念，并了解时间序列分析的简要历史和目标。我们介绍编程语言 Python 及其扩展包，并演示其在时间序列领域的一些有用用法。我们还介绍平稳性的概念以及两个重要的时间序列模型：白噪声和随机游走。最后，我们讨论使用 Python 对时间序列数据进行可视化以进一步检查时间序列的不同方法。

## 1.1 时间序列的概念

正确理解时间序列的概念是进行任何时间序列分析的前提。在本节中，为了更好地理解时间序列的概念，我们通过展示三个真实时间序列的时间序列图来观察它们，然后给出时间序列的定义。我们还简要介绍了时间序列分析的历史和目标。

### 1.1.1 什么是时间序列

如今是大数据时代。世界充满了各种各样的数据。而时间序列是最常见的数据类型之一。在日常生活以及科学技术领域中，都存在大量的时间序列数据。然而，什么是时间序列？粗略地说，时间序列是按时间顺序观察到的来自自然或社会过程（或试验）的数据序列。因此，它是按“时间”排序的，我们绝不能交换时间序列中任何两个值的位置。存在![](img/42fc0f5c9898c62e117bd3b08f6a4da3_12_0.png)

图 1.1 2017年6月23日至2018年6月22日的比特币价格时间序列图

我们的日常生活中有很多时间序列的例子。例如，你每周日测量的体重构成一个时间序列；一家上市公司股票的每日收盘价也构成一个时间序列。任何时间序列分析的第一步总是绘制记录的时间序列数据并仔细检查该图。在坐标系中，让时间索引 $t$ 位于横轴，观测值位于纵轴。这样，时间序列数据就相对于时间绘制出来。这样的图被称为*时间序列图*或*时间图*。它易于绘制，但在分析时间序列时非常有用。它展示了时间序列的演变模式。该模式包括时间序列的趋势和/或季节性（周期）。以下是几个时间序列的例子。

*例 1.1（比特币价格时间序列）* 近年来，数字货币非常热门，而比特币是最著名的。从2017年6月23日到2018年6月22日，每天结束时记录比特币价格，记录的数据构成了比特币价格时间序列。现在我们可以用Python来绘制它（在接下来的章节中，我们将学习如何用Python绘制）。图1.1是比特币价格时间序列图。从图中我们观察到，比特币价格从2017年10月开始急剧上涨，并在2017年底达到顶峰（实际上，峰值是2017年12月16日达到的19187.0美元）。此后，价格波动下跌。这个时间序列图清晰地反映了某些人对比特币的狂热。¹

¹ 2021年11月9日，比特币的最高价格已超过67331美元。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_13_0.png)

图 1.2 每头奶牛月平均产奶量时间序列图

例 1.2（每头奶牛平均产奶量） 一个奶牛场记录了从1962年1月到1975年12月每头奶牛的月平均产奶量。图1.2是该数据的时间序列图。从该图中，我们清楚地看到该时间序列具有线性上升趋势，因此我们说这个时间序列具有确定性增长趋势（成分）。同时，我们也看到该时间序列具有12个月的周期，因此我们说这个时间序列具有确定性季节性（成分）。此外，产奶量在年中较高，在年初和年末较低。

例 1.3（美国每年出生的男孩和女孩数量） 图1.3是1940年至2002年美国每年出生的男孩和女孩数量的时间序列图。从图中我们观察到，美国每年出生的男孩和女孩数量在1960年代初达到最高，在1970年代快速下降，然后在1980年代再次迅速增加。有趣的是，每年出生的男孩数量总是大于女孩数量。也许这是因为女性的平均寿命比男性长，为了平衡世界上的男女比例，大自然安排了这样一种机制并有意为之。

在上面的例子中，我们看到时间序列是按时间顺序排列的数据序列。然而，我们必须意识到，在时间 $t$ 到来之前，我们无法获得时间 $t$ 的时间序列值。同时，时间序列值受到许多随机因素的影响。因此，时间 $t$ 的时间序列值是随机的。例如，直到2001年结束，我们才能知道2001年美国出生的男孩数量。此外，我们经常使用符号如 $X_t$ 来表示时间 $t$ 的时间序列变量。也就是说，当时间 $t$ 到来时我们获得的值是随机变量 $X_t$ 的一个实现（或样本或观测值），它可以表示为 $x_t$。现在我们正式给出下面的定义。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_14_0.png)

图 1.3 美国每年出生的男孩和女孩数量时间序列图

**定义 1.1** 一个按顺序排列的随机变量序列 $\{X_t\}$ 被称为时间序列，其中 $t$ 是时间索引且 $t \in T = \{\cdots, -n, \cdots, -1, 0, 1, \cdots, n, \cdots\}$。已记录的时间序列值被称为该时间序列的一个实现（或样本或观测值）。

显然，时间序列是有序的，有时也被称为*（离散）随机过程*（参见第9.2节）。在明确的上下文中，时间序列的一个实现（或样本或观测值）也可以简称为时间序列，并且通常表示为 $\{x_{1:n}\} = \{x_t; t = 1, 2, \cdots, n\}$，因为观测值的数量总是有限的。请注意，我们有时使用 $\{a : b\}$ 来表示 $\{a, a + 1, \cdots, b\}$，其中 $a$ 和 $b$ 是任意整数且 $a \leq b$，而 $x_{1:n} = \{x_{1:n}\}$ 用来表示 $\{x_1, x_2, \cdots, x_n\} = \{x_t; t = 1, 2, \cdots, n\}$。

### 1.1.2 时间序列分析简史

早在公元前28年的中国西汉时期，就有关于太阳黑子的记录（例如，参见Needham (1959) 和 Tong (1990)）。如今，我们可以从比利时布鲁塞尔皇家天文台获得1700年至2017年的年平均太阳黑子总数。它构成了一个长度为318年的时间序列。图1.4是其时间序列图，我们看到其中存在某种周期性但没有趋势。换句话说，自1700年以来，太阳黑子数量时间序列的演变模式几乎没有改变。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_15_0.png)

**图 1.4** 1700年至2017年年平均太阳黑子总数时间图

时间序列分析的理论发展始于1920年代和1930年代，当时俄罗斯数学家A. N. Kolmogorov正在构建概率论的严格基础。在那个时期，俄罗斯统计学家E. Slutsky和英国统计学家G. U. Yule和J. Walker引入了MA（移动平均）模型和AR（自回归）模型来表示时间序列，并使用移动平均法来消除时间序列中的季节性影响。例如，参见Slutsky (1927) 和 Yule (1927)。随后，H. Wold为平稳时间序列发展了ARMA（自回归移动平均）模型。1970年，G. E. P. Box和G. M. Jenkins的经典著作《时间序列分析：预测与控制》出版，其中包含了（可能是非平稳的）时间序列的完整建模过程：识别、估计、诊断和预测。² 如今，Box-Jenkins模型（或过程）可能是最常用的，许多预测和季节性调整方法都可以追溯到这些模型。

时间序列分析持续发展的一个方向是多元ARMA模型，其中VAR（向量自回归）模型尤其变得流行。遗憾的是，这些技术仅适用于平稳时间序列。然而，现实生活中的时间序列通常具有上升趋势，这表明非平稳性（即单位根）。在1980年代和1990年代，发展了一些重要的单位根检验。另一方面，人们发现非平稳多元时间序列可能具有共同的单位根。这些时间序列被称为协整时间序列，可用于误差修正模型中，其中长期关系和短期动态机制都被估计。

² 我们注意到这本书的第五版也在2016年出版。

另一个发展方向是非线性时间序列分析，包括著名的ARCH（自回归条件异方差）模型。ARCH模型及其扩展模型对时间序列变化的条件方差或波动性进行建模。这些模型已被证明对金融时间序列非常有用。正是ARCH模型的发明和协整理论使得C. W. J Granger和R. F. Engle在2003年获得了诺贝尔经济学奖。当然，还有很多其他非线性模型没有在这里提及。此外，过去几十年中，时间序列的非参数和半参数模型也得到了很大发展。

近年来，一方面，时间序列分析已被应用于人工智能领域。另一方面，用于时间序列预测的人工智能方法受到了关注，例如，我们可以使用神经网络方法来预测时间序列的未来演变。因此，这可能是一个研究时间序列的新方向。

### 1.1.3 时间序列分析的目标

时间序列分析的目标取决于应用背景。然而，一个共同的目标是使用描述性统计方法分析时间序列数据，其中时间序列图尤其有用。从时间序列图中，我们应该检查时间序列是否具有：(1) 确定性趋势；(2) 确定性季节性；(3) 行为模式的剧烈变化；以及 (4) 异常值和/或异常现象。另一方面，在计量经济学、量化金融、地震学、气象学和地球物理学领域，时间序列分析最重要的目标是预测时间序列的未来演变；在信号处理和通信工程领域，时间序列分析特别用于信号检测和估计；在数据挖掘、模式识别和机器学习领域，时间序列分析可用于聚类、分类、异常检测以及预测。

## 1.2 编程语言 Python

在本节中，首先，我们简要介绍编程语言Python及其安装方法。其次，我们演示一些重要的Python用法。第三，我们讨论如何安装Python扩展包。最后，我们介绍几个在数据分析和科学计算中常用的Python扩展包。

### 1.2.1 简介与安装

Python 是一种解释型、高级的通用编程语言。它最初由荷兰人（现居美国）吉多·范罗苏姆先生创建，并于 1991 年发布供人们免费使用。目前，它由 Python 软件基金会运营，这是一个专门为拥有 Python 相关知识产权而成立的非营利组织。Python 拥有简洁而有效的面向对象编程方法，其设计哲学强调代码的可读性，尤其显著地使用了有意义的空白。它提供了清晰的架构，支持从小型到大型规模的编程。它拥有一个庞大而全面的标准库，支持许多常见的编程任务，例如连接到 Web 服务器、使用正则表达式搜索文本以及读取和修改文件。它可以通过添加用编译语言（如 C 或 C++）实现的新模块来轻松扩展。Python 提供了多种基本数据类型：数字（浮点数、复数和无限长整数）、字符串（包括 ASCII 和 Unicode）、列表和字典。它还支持引发和捕获异常，从而实现更清晰的错误处理。Python 的自动内存管理使你无需在代码中手动分配和释放内存。近年来，Python 在解决大数据科学任务和人工智能挑战方面持续占据领先地位。

Python 解释器和标准库可以从 Python 网站 [https://www.python.org/](https://www.python.org/) 以源代码或二进制形式免费获取，适用于所有主要操作系统（OS）。根据你计算机的操作系统，你可以将相应的 Python 解释器下载到你的计算机上并轻松安装。由于标准库随 Python 解释器一起分发，因此它会与 Python 一起安装。在本书中，我们为 Windows 10 安装 Python-3.6.5-amd64，所有代码都在此版本的 Python 上运行。我们不打算全面介绍 Python 的语法和语义，你可以参考 Python 网站上的文档和相关书籍。我们只演示本书中常用的一些 Python 用法。目前，有许多所谓的增强版或集成版 Python。如果你是初学者，我们不推荐使用其中任何一种，因为使用原生 Python，我们可以更好地理解它。如果你有一些 Python 经验，你可以使用你习惯的任何 Python 发行版。而 Anaconda 可能是你最喜欢的平台。

### 1.2.2 演示

安装好 Python 后，我们可以通过从开始菜单按下 IDLE 按钮来启动它，并获得一个类似于以下内容的提示符：

```
Python 3.6.5 (v3.6.5:f59c0932b4, Mar 28 2018, 17:00:18)
[MSC v.1900 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>>
```

Python 解释器的确切外观将取决于你使用的版本。这个窗口是 Python 的控制台，我们在其中输入 Python 命令。解释器以交互方式读取和执行命令。为了看看它是否工作，让我们尝试以下命令：

```
>>> print("I love Python!")
```

当我们按 Enter 键运行命令时，会出现以下输出：

```
I love Python!
```

从 Python 3.0 及更高版本开始，命令 `print` 用作函数，语法变为

```
print("string" or variable_name)
```

让我们看以下示例：

```
>>> str_variable = "so far so good"
>>> print(str_variable)
so far so good
>>> int_variable = 9876
>>> print(int_variable)
9876
>>> print(str_variable , "and", int_variable)
so far so good and 9876
```

值得注意的是，作为 Python 的一条规则，如果你使用等号 (=) 将一个变量赋值给另一个变量，那么这两个变量实际上变成了同一个变量，即一个变量的改变会导致另一个变量发生相同的变化。以下是两个示例：

```
>>> x=[5,6,8]  #example No.1
>>> y=x
>>> y
[5, 6, 8]
>>> y[0]=9
>>> y
[9, 6, 8]
>>> x
[9, 6, 8]
>>> x[2]=3
>>> y
[9, 6, 3]
>>> a = ['Mary', 'Susan', 'Lamb']  #example No.2
>>> b=a
>>> b[2]='Candy'
>>> a
['Mary', 'Susan', 'Candy']
>>> a[1]='Tom'
>>> b
['Mary', 'Tom', 'Candy']
```

我们看到变量 $y$ 和 $x$ 完全相同，变量 $b$ 和 $a$ 也是如此。此外，根据 Python 的默认规则，序列的索引从 0 开始，而不是从 1 开始。例如，变量 $x$ 的索引从 0 开始，如果你尝试运行 `x[3]`，会出现错误：

```
>>> x=[5,6,8]
>>> x[0];x[1];x[2]
5
6
8
>>> x[3]
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    x[3]
IndexError: list index out of range
```

另一方面，它接受负索引，用于从序列末尾进行索引：

```
>>> x=[5,6,8]
>>> x[-1];x[-2];x[-3]
8
6
5
>>> x[-4]
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    x[-4]
IndexError: list index out of range
```

Python 中有一个非常有用的函数 `range(a,b,s)`，它生成一个整数序列。请注意，这个序列属于一个独立的类 "range"，为了将其转换为列表，我们必须使用函数 `list()`。函数 `range(a,b,s)` 经常在 `for` 循环中使用。所有三个参数 $a$、$b$ 和 $s$ 都是整数，可以是正数或负数。如果省略参数 $s$（称为 `step` 且不等于零），则默认为 1。如果省略起始参数 $a$，则默认为 0，此时唯一的参数是 $b$。此外，序列从 $a$ 开始，按步长 $s$ 生成。如果 $s$ 为正数，则最后一个元素是小于 $b$ 的最大 $a + i * s$。如果 $s$ 为负数，则最后一个元素是大于 $b$ 的最小 $a + i * s$。让我们看以下示例：

```
>>> x=range(10); y=range(2,10); z=range(1,10, 2)
>>> x; y; z
range(0, 10)
range(2, 10)
range(1, 10, 2)
# the three sequences do not appear.
>>> type(x); type(y); type(z)
<class 'range'>
<class 'range'>
<class 'range'>
>>> list(x); list(y); list(z)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
[2, 3, 4, 5, 6, 7, 8, 9]
[1, 3, 5, 7, 9]
# the three sequences appear and belong to class 'list'.
```

```
>>> for i in range(5,-5,-2):
        print(i)

5
3
1
-1
-3
>>> a = ['Mary', 'Susan', 'Lamb']
>>> for i in range(3):
        print(i, a[i])

0 Mary
1 Susan
2 Lamb
```

模块是一个包含 Python 定义和语句的文件，旨在供其他 Python 程序使用。Python 标准库中有许多内置模块。虽然这些模块是内置的，但在使用时必须将它们导入到控制台中。现在我们介绍几个 Python 内置模块，它们在本书中经常使用。

- `math` 该模块提供数学函数，例如 `math.gcd(x,y)`、`math.exp(x)`、`math.sqrt(x)`、`math.sin(x)` 等等。它还提供重要的常量，例如 `math.pi` 和 `math.e` 等。

    ```python
    >>> import math
    >>> math.gcd(186,4); math.exp(3.2); math.sqrt(3)
    2
    24.532530197109352
    1.7320508075688772
    >>> math.sin(2); math.pi; math.e
    0.909297426825681
    3.141592653589793
    2.718281828459045
    ```

- `statistics` 该模块提供用于计算数据统计信息的函数。例如，`statistics.mean()`、`statistics.variance()` 和 `statistics.median()` 分别计算数据的平均值、方差和中位数。

    ```python
    >>> import statistics as stat
    >>> x=[2.75, 1.75, 1.25, 0.25, 0.5, 1.25, 3.5]
    >>> stat.mean(x);stat.variance(x);stat.median(x)
    1.6071428571428572
    1.3720238095238095
    1.25
    ```

- `random` 该模块实现了用于各种分布的伪随机数生成器。这些分布包括均匀分布、正态（高斯）分布、对数正态分布、伽马分布和贝塔分布等。

    ```python
    >>> import random
    >>> random.random()
    0.9397756353438375
    # generating a random float uniformly in [0.0,1.0)
    >>> random.uniform(0.1, 2)
    0.532676850467863
    # generating a random float uniformly in [0.1,2.0)
    >>> random.gauss(1, 2.3)
    1.1516985733451488
    # generating a random float from the Gauss distribution
    # with mean 1 and standard deviation 2.3
    >>> random.sample(range(100), 10)
    [44, 80, 23, 96, 59, 31, 15, 6, 41, 66]
    # sampling ten integers from range(100) without replacement
    ```

- `datetime` 该模块提供了用于处理日期和时间的基本类。以下是一些示例。

    ```python
    >>> from datetime import date
    >>> nowday = date.today()
    >>> nowday
    datetime.date(2018, 8, 3)
    >>> mybirthday = date(1999, 7, 31)
    >>> age = nowday - mybirthday
    >>> age.days
    6943
    >>> import datetime
    >>> nowdatetime=datetime.datetime.now()
    >>> print(nowdatetime)
    2018-08-03 08:48:35.057793
    ```

### 1.2.3 Python 扩展包及其一些用法

有大量的第三方 Python 扩展包，应用于各个领域。在本小节中，我们介绍其中几个。它们在科学计算、统计分析、数据可视化等方面非常有用。首先，我们建议你使用 `pip` 来安装和管理 Python 扩展包。从 Python 3.4 开始，它默认包含在 Python 安装程序中，因此已经安装好了。右键单击开始菜单，我们将看到 Windows PowerShell（管理员）菜单。打开它，我们会得到一个类似这样的提示符：

```
PS C:\WINDOWS\system32>
```

如果你想从网络安装一个扩展包，请输入并运行以下命令：

```
PS C:\WINDOWS\system32> pip install packagename
```

这里的 `pip` 是一个 Python 包安装和管理工具。只要你使用的网络畅通无阻，通常安装都会成功。如果你已经下载并存储了一个包（例如，pandas 包）到你的电脑上，那么你可以运行下面的命令来安装它：

```
PS C:\WINDOWS\system32> pip install J:\extension\pandas-0.23.4-cp36-cp36m-win_amd64.whl
# "J:\extension\pandas-0.23.4-cp36-cp36m-win_amd64.whl"
# 是 pandas 的路径和名称
```

以下是我们已经安装的五个 Python 扩展包：

-   Numpy（版本 1.15.4）是一个基础且通用的数组处理包，旨在处理大型多维任意记录（如数字、字符串、对象等）数组。它还包括用于集成 C/C++ 和 Fortran 代码的工具；随机数生成器；离散傅里叶变换等等。此外，Numpy 也可以用作通用数据的高效多维容器。它具备定义任意数据类型的能力，这使其能够与各种数据库无缝且快速地集成。其主页是 https://www.numpy.org/。
-   Pandas（版本 0.23.4）是一个提供快速、灵活和富有表现力的数据结构的 Python 扩展包。它旨在使处理结构化（表格化、多维、可能异构）和时间序列数据变得容易。此外，它构建在 Numpy 之上，旨在与许多其他第三方库在科学计算环境中良好集成。Pandas 的两个主要数据结构是一维的 Series 和二维的 DataFrame。它们处理了金融、统计、社会科学和许多工程领域的绝大多数典型用例。Pandas 的主页是 https://pandas.pydata.org/。
-   Scipy（版本 1.1.0，发音为 Sigh Pie）是一个用于数学、科学和工程的开源软件。Scipy 库依赖于 Numpy 并与 Numpy 数组一起工作。它提供了许多用户友好且高效的数值例程，用于科学和工程计算。例如，该库中包含用于快速傅里叶变换、数值积分、优化、信号处理等的模块。其主页是 https://www.scipy.org/。
-   Matplotlib（版本 3.3.3）是一个 Python 2D 绘图库，它可以在各种硬拷贝格式和跨平台的交互式环境中生成出版物质量的图形。使用它，我们只需几行代码就可以生成时间序列图、直方图、箱线图、条形图、饼图、散点图等。更多细节，请参见 Hunter (2007)。
-   Statsmodels（版本 0.12.1）是一个 Python 包，它提供了用于估计许多不同统计模型的类和函数，以及进行统计检验和统计数据探索。它涵盖了线性回归模型、广义线性模型、时间序列分析、马尔可夫转换模型、生存分析、多元统计和非参数统计等。更多细节，请参考 Seabold 和 Perktold (2010)。

这五个 Python 扩展包对于大数据分析、人工智能以及时间序列分析都非常有用。许多其他用于大数据或人工智能的扩展包也依赖于它们。

示例 1.4（展示上述五个包的一些用法）从均值为 4.1、标准差为 2.2 的正态（高斯）分布中抽取 1000 个随机数（称为模拟样本）。然后 (1) 绘制模拟样本的直方图；(2) 将模拟数组转换为 pd.Series（时间序列），并绘制时间序列图。

以下是我们执行的 Python 命令。图 1.5 是直方图，图 1.6 是时间序列图。

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> np.random.seed(135) # 用于重复
>>> x=np.random.normal(loc=4.1, scale=2.2, size=1000)
# 其中 loc=4.1= 均值；scale=2.2= 标准差
>>> type(x)
<class 'numpy.ndarray'>
# x 属于 'numpy.ndarray' 类
>>> h_fig=plt.hist(x, bins=25) #bins=25 是分箱的数量
>>> plt.xlabel('simulated sample'); plt.ylabel('frequency')
>>> plt.show()
>>> xts=pd.Series(x)
>>> type(xts)
<class 'pandas.core.series.Series'>
>>> xts.plot(); plt.xlabel('Time'); plt.ylabel('Simulated sample')
>>> plt.show()
```

示例 1.4 中生成的时间序列实际上是一个特殊的白噪声序列。我们将在第 1.3.4 节正式定义和讨论它。

Python 生态系统（即 Python 及其所有扩展包）中有大量的语法和用法。请注意，同一个函数有时可以用不同的模块或脚本实现，我们应该选择一个简单明了的，正如 Python 之禅所说（运行命令 `import this`，你可以看到这个禅意）。我们将在本书中学习越来越多的这个生态系统中的语法和用法。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_24_0.png)

图 1.5 示例 1.4 中模拟样本的直方图

pyTSA_SimGauss

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_24_1.png)

图 1.6 示例 1.4 中模拟样本的时间序列图

pyTSA_SimGauss

## 1.3 时间序列矩函数与平稳性

在本节中，我们将定义和讨论关于时间序列分析的几个重要概念，如平稳性、自相关函数等。我们还将介绍两个基本的时间序列模型：白噪声和随机游走。

### 1.3.1 矩函数

为了完全描述时间序列 $\{X_t\}$ 的概率结构，必须给出其有限维分布族，即对于任意正整数 $n$，以及任意时间点 $t_1, t_2, \cdots, t_n$，以下分布函数是给定的：

$F_{t_{1:n}}(x_{1:n}) = F_{t_1, t_2, \cdots, t_n}(x_1, x_2, \cdots, x_n) = \Pr(X_{t_1} \leq x_1, X_{t_2} \leq x_2, \cdots, X_{t_n} \leq x_n)$ (1.1)

其中 $x_i \in R, i = 1, 2, \cdots, n$。此时，我们说时间序列 $\{X_t\}$ 遵循给定的分布（族）。然而，通常计算这些分布函数是非常困难的。幸运的是，这些多变量分布中的大部分信息可以用它们的矩（即均值、偏差等）来描述。

**定义 1.2** (1) 时间序列的均值函数（一阶矩）定义为

$\mu_t = \mathrm{E}(X_t)$ (1.2)

即 $\mu_t$ 是时间序列在时间点 $t$ 的期望值。(2) 时间序列的方差（偏差）函数（二阶中心矩）定义为

$\sigma_t^2 = \mathrm{Var}(X_t) = \mathrm{E}[(X_t - \mu_t)^2]$ (1.3)

此外，$\sigma_t = \sqrt{\sigma_t^2}$ 称为标准差函数。

通常，$\mu_t$（以及 $\sigma_t^2$）在不同的时间点可以不同。此外，显然它们是经典统计学中相关概念的自然推广，并具有类似的性质。

**定义 1.3**

(1) 时间序列的自协方差函数定义为

$\gamma(s, t) = \mathrm{Cov}(X_s, X_t) = \mathrm{E}[(X_s - \mu_s)(X_t - \mu_t)]$ (1.4)

(2) 时间序列的自相关函数定义为

$$\rho(s, t) = \text{Corr}(X_s, X_t) = \frac{\gamma(s, t)}{\sigma_s \sigma_t} = \frac{\text{Cov}(X_s, X_t)}{\sqrt{\text{Var}(X_s)\text{Var}(X_t)}} \quad (1.5)$$

自协方差和自相关都衡量同一时间序列上两个点 $X_s$ 和 $X_t$ 之间的（线性）相关性，但后者是无量纲的，更容易使用和解释。它们常用的性质如下：对于任意整数 $s$ 和 $t$，

$$\gamma(t, t) = \sigma_t^2; \quad \gamma(s, t) = \gamma(t, s); \quad |\gamma(s, t)| \leq \sigma_s \sigma_t \quad (1.6)$$

$$\rho(t, t) \equiv 1; \quad \rho(s, t) = \rho(t, s); \quad |\rho(s, t)| \leq 1 \quad (1.7)$$

### 1.3.2 平稳性与遍历性

现在我们定义时间序列的平稳性。如果一个时间序列具有这种性质，那么它就处于某种类型的统计平衡状态。有两种常用的平稳性，定义如下。

**定义 1.4** 如果对于任意整数 $n \geq 1$ 和任意整数 $k$，$\{X_1, \cdots, X_n\}$ 和 $\{X_{1+k}, \cdots, X_{n+k}\}$ 具有相同的联合分布，则时间序列 $\{X_t\}$ 是严格平稳的或具有严格平稳性。

显然，严格平稳性是一个非常严格的条件，通常难以验证。幸运的是，我们在本书中主要使用一种较弱形式的平稳性，它相对容易检验。

**定义 1.5** 如果 (1) $\text{E}(X_t) = \mu$ 是一个常数，并且 (2) 对于任意时间 $t$，$\text{E}(X_t^2) < \infty$，且对于每个整数 $k$，$\text{Cov}(X_t, X_{t+k}) = \gamma(k)$ 与 $t$ 无关，则时间序列 $\{X_t\}$ 是弱平稳的或具有弱平稳性。

注意以下几点：

-   如果 $\text{E}(X_t) = \mu$ 是一个常数，则称时间序列 $\{X_t\}$ 是*均值平稳*的。
-   如果 $\text{Var}(X_t) = \text{E}[(X_t - \mu_t)^2] = \sigma^2$ 是一个常数，则称时间序列 $\{X_t\}$ 是*方差平稳*的。
-   如果一个时间序列既是均值平稳又是方差平稳的，那么它的时间序列图会在均值线 $y = \mu$ 周围波动。
-   显然，弱平稳性包括均值平稳性和方差平稳性。
-   如果一个时间序列具有弱平稳性，那么 $\gamma_k = \gamma(k) = \text{Cov}(X_t, X_{t+k})$ 称为 $\{X_t\}$ 的滞后 $k$ *自协方差函数*，而 $\rho_k = \rho(k) = \gamma(k)/\gamma(0)$ 称为 $\{X_t\}$ 的滞后 $k$ *自相关函数*。此外，对于任意整数 $k$，$\gamma(-k) = \gamma(k)$ 且 $\rho(-k) = \rho(k)$。

- 若 $E(X_t^2) < \infty$，则严平稳性蕴含弱平稳性，但反之不成立。换言之，一般而言，严平稳性比弱平稳性更难应用。
- 在本书中，与大多数教科书一样，我们用平稳性代表弱平稳性，因此大多省略“弱”或“弱”这个词。

## 示例 1.5（两个特殊的平稳时间序列）

(1) 假设 $\{X_t\}$ 独立同分布，且一阶矩和二阶矩存在。那么它是一个平稳时间序列，其自相关函数为

$$\rho(k) = \begin{cases} 1, & k=0 \\ 0, & \text{其他} \end{cases} \quad (1.8)$$

这样的时间序列被称为白噪声（见第 1.3.4 节）。此外，根据大数定律，当 $n \to \infty$ 时，

$$\frac{1}{n}(X_1 + \cdots + X_n) \to \mu \quad (1.9)$$

其中 $\mu$ 是 $\{X_t\}$ 的期望值（均值）。换句话说，我们可以用 $\{X_t\}$ 的样本均值 $\sum_{t=1}^n x_t/n$ 来估计 $\{X_t\}$ 的均值 $\mu$。

(2) 假设 $\{Y_t\}$ 是一个时间序列，其中对于所有 $t$，$Y_t = Y$，且 $Y$ 是一个随机变量，满足 $E(Y) = \nu$ 和 $\text{Var}(Y) = \sigma^2$。根据定义 1.5，$\{Y_t\}$ 显然是平稳的。然而，对于任何整数 $n \ge 1$，

$$\frac{1}{n}(Y_1 + \cdots + Y_n) = Y \quad (1.10)$$

这意味着，即使 $\{Y_t\}$ 是平稳的，其样本均值 $\sum_{t=1}^n y_t/n$ 也不能用来估计 $\{Y_t\}$ 的均值 $\nu$。

为了防止出现类似示例 1.5 (2) 的情况，我们引入以下定义：

**定义 1.6** 假设 $\{X_t\}$ 是一个平稳时间序列，其均值为 $\mu$，方差为 $\sigma^2$。

(1) 如果满足
$$\lim_{n \to \infty} E\left[\left(\frac{1}{n} \sum_{t=1}^n X_t - \mu\right)^2\right] = 0 \quad (1.11)$$
则称 $\{X_t\}$ 是均值遍历的。

(2) 如果满足
$$\lim_{n \to \infty} \mathrm{E}\left[\frac{1}{n} \sum_{t=1}^{n}\left(X_{t}-\mu\right)^{2}-\sigma^{2}\right]^{2}=0 \quad (1.12)$$
则称 $\{X_t\}$ 是方差遍历的。

(3) 如果 $\{X_t\}$ 既是均值遍历的又是方差遍历的，则称它是遍历的。

显然，时间序列在某个时期内通常只能被观测一次，并且时间序列在不同时间点通常是相关的。因此，为了估计其潜在参数，我们必须对时间序列施加一些条件。从现在起，我们假设本书中研究的所有平稳时间序列都是遍历的。因此，对于任何具有均值 $\mu$ 和方差 $\sigma^2$ 的平稳时间序列，我们都可以通过足够长的样本 $\{x_t; 1 \le t \le n\}$ 来很好地估计 $\mu$ 和 $\sigma^2$。

### 1.3.3 样本自相关函数

在实践中，$\mu$、$\gamma(k)$ 和 $\rho(k)$ 都是未知的，必须从时间序列数据中进行估计。这引出了以下定义：

**定义 1.7** 设 $\{x_t; 1 \le t \le n\}$ 是来自 $\{X_t\}$ 的一个大小为 $n$ 的时间序列样本。

- (1) $\bar{x} = \sum_{t=1}^{n} x_t / n$ 称为 $\{X_t\}$ 的样本均值。
- (2) $c_k = \sum_{t=1}^{n-k} (x_{t+k} - \bar{x})(x_t - \bar{x}) / n$ 称为 $\{X_t\}$ 的样本自协方差函数。
- (3) $r_k = c_k / c_0$ 称为 $\{X_t\}$ 的样本自相关函数。

关于此定义，请注意以下几点：

- 与大多数文献一样，本书使用 ACF 来表示样本自相关函数以及自相关函数。ACF 所指代的内容可以从上下文中轻松识别。
- 显然 $c_0$ 是 $\{X_t\}$ 的样本方差。此外，$r_0 = c_0 / c_0 = 1$，并且对于任何整数 $k$，$|r_k| \le 1$。
- 当我们计算任何固定长度 $n$ 的样本序列的 ACF 时，我们不能对较大的 $k$ 值对应的 $r_k$ 值过于自信，因为当 $k$ 较大时，可用于计算 $r_k$ 的 $(x_{t+k}, x_t)$ 对数较少。一个经验法则是不估计 $k > n/3$ 的 $r_k$（见 Chan 2010, pp.19–20），另一个法则是 $n \ge 50$，$k \le n/4$（见 Box et al. 2016, p31）。无论如何，谨慎行事总是一个好主意。
- 我们也根据定义 1.7 计算非平稳时间序列样本的 ACF。然而，在这种情况下，随着 $k$ 的增加，ACF 或 $r_k$ 衰减得非常缓慢或几乎不衰减。
- 将 ACF ($r_k$) 对滞后 $k$ 作图很简单，但对分析时间序列样本非常有帮助。这样的 ACF 图被称为*相关图*。
- 如果 $\{X_t\}$ 是平稳的，且 $E(X_t) = 0$，并且对于所有 $k \neq 0$，$\rho_k = 0$，即它是一个白噪声序列（见下一小节），那么 $r_k$ 的抽样分布渐近服从均值为 0、方差为 $1/n$ 的正态分布。因此，$r_k$ 落在区间 $[-1.96/\sqrt{n}, 1.96/\sqrt{n}]$ 内的概率约为 95%。

现在我们可以总结：(1) 如果一个时间序列的时间序列图明显显示出趋势或/和季节性，那么它肯定是非平稳的；(2) 如果 ACF $r_k$ 随着滞后 $k$ 的增加衰减得非常缓慢或几乎不衰减，那么该时间序列也应该是非平稳的。

请注意，从现在起我们经常使用 Python 包 PythonTsa，它是专门为本书准备的，包含几个用于分析时间序列的重要 Python 函数以及本书中分析的大多数数据集。读者可以像其他 Python 包一样使用 pip 安装它。数据文件夹 Ptsadata 也在 PythonTsa 包中，从该文件夹我们可以获取要分析的数据集。相关的 Python 代码示例可以在示例 1.6 中看到。此外，PythonTsa 中的函数 acf_pacf_fig 是用于绘制 ACF 和 PACF 的命令。acf_pacf_fig 中的参数 both 是布尔值：当 both=True 时，同时绘制 ACF 和 PACF；当 both=False 时，仅绘制 ACF。

示例 1.6（中国季度 GDP）文件夹 Ptsadata 中的数据集 “gdpquarterlychina1992.1-2017.4” 是 1992 年至 2017 年的中国季度 GDP。现在我们用 Python 生成其时间序列图和相关图。Python 命令如下：

```
>>> import pandas as pd
>>> import numpy as np
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_csv(dtpath + 'gdpquarterlychina1992.1-2017.4.csv',header=0)
>>> dates = pd.date_range(start='1992',periods=len(x),freq='Q')
>>> x.index=dates
>>> import matplotlib.pyplot as plt
>>> x.plot(); plt.title('Chinese Quarterly GDP 1992-2017')
>>> plt.ylabel('billions of RMB')
>>> plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(x, both=False, lag=60) #plotting ACF
>>> plt.show()
```

图 1.7 是中国季度 GDP 的时间序列图。它清楚地显示出增长趋势和季节性效应，因此这个时间序列是非平稳的。图 1.8 是相关图（ACF 图），我们看到 ACF 值非常缓慢地落入 95% 置信（区间）带内，然后继续落在置信带之外。

![图 1.7 1992年至2017年中国季度GDP的时间序列图](img/42fc0f5c9898c62e117bd3b08f6a4da3_30_0.png)

pyTSA_GDPChina

![图 1.8 1992年至2017年中国季度GDP的相关图（ACF图）](img/42fc0f5c9898c62e117bd3b08f6a4da3_30_1.png)

pyTSA_GDPChina

### 1.3.4 白噪声与随机游走

白噪声是时间序列的构建模块，在时间序列分析中至关重要。我们下面正式定义它。

**定义 1.8** 如果一个时间序列 $\{W_t\}$ 满足以下条件，则称为白噪声序列或纯随机序列：(1) 对于所有 $t$，$\mathrm{E}(W_t) = \mu$ 是一个常数；(2) 对于所有 $t$，$\mathrm{Var}(W_t) = \sigma_w^2$ 是一个常数；(3) 它在不同时间点是不相关的，即当 $t \neq s$ 时，$\mathrm{Cov}(W_t, W_s) = 0$。

在时间序列模型中，白噪声反映了不可观测的信息，有时被称为*新息项（序列）*。在各种工程应用中，白噪声被用作噪声模型和在不同频率上具有相同强度的随机信号。我们将其表示为 $W_t \sim \mathrm{WN}(\mu, \sigma_w^2)$。有时我们进一步要求白噪声序列是独立同分布的，并通过写作 $W_t \sim \mathrm{iid}(\mu, \sigma_w^2)$ 来区分。此外，如果分布是正态（高斯）的，我们将白噪声表示为 $W_t \sim \mathrm{iidN}(\mu, \sigma_w^2)$。不失一般性，我们通常假设均值 $\mathrm{E}(W_t) = \mu = 0$。显然 $\{W_t\}$ 是平稳的，并且 $\{W_t\}$ 的自相关具有以下重要性质：

$$\rho(k) = \begin{cases} 1, & k = 0 \\ 0, & \text{其他} \end{cases} \tag{1.13}$$

*示例 1.7（模拟高斯白噪声）* 模拟一个均值为 0、方差为 1 的高斯白噪声，然后生成其时间序列图和相关图。Python 代码如下：

```
>>> from numpy import random
>>> import pandas as pd
>>> random.seed(135) # for repeat
>>> x=random.normal(loc=0, scale=1, size=1000)
>>> xts=pd.Series(x)
>>> import matplotlib.pyplot as plt
>>> xts.plot(); plt.xlabel('Time')
>>> plt.ylabel('Simulated white noise'); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(xts, both=False, lag=30) # plotting ACF
>>> plt.show()
```

图 1.9 是模拟的高斯白噪声的时间序列图，我们看到它始终在水平线 $y = 0$ 附近波动。图 1.10 是模拟的高斯白噪声的相关图。它展示了白噪声自相关函数的特征，即对于所有 $k \neq 0$，$\rho(k) = 0$。因此，有一种直观的方法来检验一个平稳时间序列是否为白噪声：检查其 ACF 图，如果 ACF 图类似于图 1.10，那么我们倾向于认为该时间序列是白噪声。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_32_0.png)

**图 1.9** 模拟的高斯白噪声 iidN(0,1) 的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_32_1.png)

**图 1.10** 模拟的高斯白噪声 iidN(0,1) 的相关图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_33_0.png)

图 1.11 混沌的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_33_1.png)

图 1.12 混沌的自相关函数图

**示例 1.8（类似白噪声的混沌）** 在“Ptsadata”文件夹中有一个名为“chaos”的时间序列数据集。绘制其时间序列图和相关图。
图 1.11 是时间序列图，图 1.12 是相关图。比较图 1.12 和图 1.10（示例 1.7 中高斯白噪声的相关图），我们可以发现这两幅图非常相似，以至于我们猜测图 1.12 应该是某种白噪声的相关图。然而，我们错了。用于绘制图 1.12 的时间序列数据“chaos”实际上来自确定性函数 (1.14)（称为逻辑斯蒂映射）。令初始值 $x_0 = 0.3$，通过 (1.14) 我们得到时间序列数据集“chaos”。生成数据集“chaos”的 Python 代码如下，而绘制图 1.11 和图 1.12 的代码则留作练习。

$x_t = 4.0x_{t-1}(1 - x_{t-1}), x_0 \in (0, 1)$ (1.14)

```
>>> import pandas as pd
>>> x=pd.Series(dtype=float)
>>> y=0.3   # start value
>>> for t in range(1,501):
    y=4.0*y*(1-y)
    x=x.append(pd.Series(y))
# append will be deprecated. Use "x.loc[t-1]=y" instead.
>>> index=range(1, 501)
>>> x.index=index
```

这个例子表明，在分析数据之前，我们必须了解时间序列数据的背景。此外，请注意，根据定义 1.1，所有时间序列都是随机的，因此本例中讨论的时间序列应被视为一个特例。通常，确定性时间序列可以被视为一种特殊的时间序列。当然，这不是本书讨论的重点。

另一个有趣且有用的时间序列模型是随机游走。“随机游走”一词最早由 Pearson (1905) 提出。随机游走在许多科学领域都有应用，包括生态学、心理学、计算机科学、物理学、生物学以及经济学。例如，在物理学中，随机游走用于描述液体或气体中分子的运动路径；在经济学中，用于描述金融市场中股票的价格变动。随机游走的定义如下：

**定义 1.9** 如果一个时间序列 $\{X_t\}$ 满足以下方程，则称为随机游走

$X_t = X_{t-1} + W_t$ (1.15)

其中 $\{W_t\}$ 是白噪声，并且对于所有 $t$，$W_t$ 和 $X_{t-1}$ 不相关。

如果 $W_t \sim \text{iidN}(0, \sigma_w^2)$，那么 $\{X_t\}$ 是高斯（正态）随机游走。根据公式 (1.15)，时间序列 $\{X_t\}$ 在时间 $t$ 的值等于该序列在时间 $t-1$ 的值加上由白噪声 $\{W_t\}$ 生成的一个完全随机的值。利用公式 (1.15)，我们可以轻松得到

$X_t = X_{t-1} + W_t = X_{t-2} + W_{t-1} + W_t = \cdots = X_0 + W_1 + W_2 + \cdots + W_{t-1} + W_t$

因此，对于所有 $t$，$E(X_t) = E(X_0)$ 是一个常数。也就是说，随机游走是均值平稳的。然而，另一方面，我们有

$\text{Var}(X_t) = \text{Var}(X_{t-1}) + \sigma_w^2 > \text{Var}(X_{t-1})$

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_35_0.png)

由此可见，随机游走不是方差平稳的。自然地，它更不可能是平稳的。因此，随机游走是一种非平稳时间序列，既没有确定性趋势，也没有确定性季节性。下面的 Python 代码生成了三个标准（$\sigma_w^2 = 1$）高斯随机游走的模拟路径。它们如图 1.13 所示，从图中我们可以看到每条路径看起来都非常不同，但实际上它们都是由同一个随机游走生成的。

```
>>> import numpy as np
>>> import pandas as pd
>>> from numpy.random import normal
>>> import matplotlib.pyplot as plt
>>> np.random.seed(1357)
>>> a=normal(size=300); b=normal(size=300); c=normal(size=300)
>>> x=np.cumsum(a); y=np.cumsum(b); z=np.cumsum(c)
>>> xyz=pd.DataFrame({'x': x, 'y': y, 'z': z})
>>> xyz.index=range(1,301)
>>> xyz.plot(style=['-', '--', ':']); plt.show()
#style means matplotlib line style per column
```

**示例 1.9（示例 1.1 续）** 示例 1.1 中的时间序列数据是 2017 年 6 月 23 日至 2018 年 6 月 22 日的比特币收盘价。它以 Microsoft Excel xlsx 格式存储。为了将其导入控制台，我们必须首先安装两个包：xlrd 和 xlwt，安装方式与安装 Python 扩展包相同。从图 1.1（时间序列图）和图 1.14（自相关函数图）可以清楚地看出，比特币价格时间序列是非平稳的。现在我们用符号 $\{X_t\}$ 表示这个时间序列，并对 $\{X_t\}$ 取自然对数。这样我们就得到了比特币价格的对数时间序列 $\{\log(X_t)\}$。图 1.15 和图 1.16 分别是 $\{\log(X_t)\}$ 的时间序列图和自相关函数图。从中我们看到

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_36_0.png)

图 1.14 示例 1.9 中比特币价格时间序列的自相关函数图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_36_1.png)

图 1.15 示例 1.9 中比特币价格序列对数的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_37_0.png)

图 1.16 示例 1.9 中比特币价格时间序列对数的自相关函数图

对数时间序列也是非平稳的。我们继续采取新的行动。令

$$Y_t = \log(X_t) - \log(X_{t-1})$$

这个操作称为一阶差分运算。我们将在下一章详细讨论它。我们将绘制 $\{Y_t\}$ 的时间序列图和自相关函数图，看看会发生什么。这两幅图分别如图 1.17 和图 1.18 所示。此时，我们看到了非常不同的情况：$\{Y_t\}$ 似乎是平稳的，其自相关函数看起来与白噪声的自相关函数非常相似。实际上，这是金融时间序列的一个典型事实。下面是本例的 Python 代码。

```
>>> import pandas as pd
>>> import numpy as np
>>> from PythonTsa.datadir import getdtapath
>>> dtpath=getdtapath()
>>> bitcoin=pd.read_excel(dtpath +'BitcoinPrice17-6-23
-18-6-22.xlsx', header=0)
>>> dat=pd.date_range('2017-06-23',periods=len(bitcoin),freq='D')
>>> bitcoin.index=dat
>>> price=bitcoin['ClosingP']
>>> import matplotlib.pyplot as plt
>>> price.plot(); plt.title('Bitcoin Price 2017.6.23-2018.6.22')
>>> plt.ylabel('Price in USD'); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(price, lag=25)
>>> plt.show()
>>> logp=np.log(price)
>>> logp.plot(); plt.title('Logarithm of the Bitcoin Price')
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_38_0.png)

图 1.17 示例 1.9 中比特币对数价格序列差分的时间序列图

```
>>> plt.ylabel('log(price)'); plt.show()
>>> acf_pacf_fig(logp, lag=25)
>>> plt.show()
>>> dlogp=logp.diff(1)
>>> dlogp=dlogp.dropna() #delete "NaN"
>>> dlogp.plot()
>>> plt.title('Difference of Logarithm of the Bitcoin Price')
>>> plt.show()
>>> acf_pacf_fig(dlogp, lag=25)
>>> plt.show()
```

现在假设 $\{P_t\}$ 是某个金融产品（例如股票、债券、期货、汇率等）在时间 $t$ 的收盘价。显然，该产品的收益率为 $R_t = (P_t - P_{t-1})/P_{t-1}$。注意，对于对数函数，如果 $x$ 很小，我们有 $\log(1 + x) \approx x$。此外，金融产品的收益率通常很小。因此

$$R_t = \frac{P_t - P_{t-1}}{P_{t-1}} \approx \log(1 + \frac{P_t - P_{t-1}}{P_{t-1}}) = \log(P_t) - \log(P_{t-1})$$

也就是说，如果我们令 $Z_t = \log(P_t)$，那么

$$Z_t \approx Z_{t-1} + R_t \quad (1.16)$$

在金融中，为了数学上的方便，我们倾向于使用 $Z_t - Z_{t-1}$ 作为金融产品在时间 $t$ 的收益率（通常称为*对数收益率*）。正如我们在示例 1.9 中所看到的，在大多数情况下，收益率 $R_t$ 的表现类似于白噪声，并且

## 1.4 时间序列数据可视化

在本节中，我们将讨论如何使用Python及其扩展包来导入和可视化时间序列数据。我们将看到，Python生态系统对于这些任务来说既强大又易于使用。

时间序列的可视化对我们检查数据非常有用。实际上，我们在前面的章节中已经使用这种方法观察了一些时间序列。现在，我们进一步说明如何将时间序列数据导入控制台，并使用Python及其扩展进行可视化。时间序列数据以不同的格式存储，因此我们必须使用不同的方法将其导入控制台。让我们看下面的两个例子。

示例 1.10（示例 1.2 续）示例 1.2 中的时间序列是某奶牛场每月记录的每头奶牛的平均产奶量，其顺序是从左到右。我们使用扩展包 `pandas` 中的函数 `pd.concat()` 将 DataFrame `milk` 中的一行连接到另一行的末尾，从而得到 Series `mseries`（即一个时间序列）。除了示例 1.2 中图 1.2 所示的内容外，我们这里分别绘制了图 1.19 和图 1.20 所示的年度和月度箱线图。从图 1.19 中，我们清楚地看到每头奶牛的平均产奶量逐年线性增长，但自 1973 年以来增长几乎停止。从图 1.20 中，我们观察到平均产奶量在五月和六月最高，在二月和十一月最低。换句话说，这两种箱线图具有不同的功能，对于检查数据都是必需的。以下是用于导入和处理时间序列数据的 Python 代码。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.datadir import getdatapath
>>> dtpath=getdtpath()
>>> milk=pd.read_excel(dtpath +'milk.xlsx',header=None)
>>> type(milk)
<class 'pandas.core.frame.DataFrame'>
>>> milk
    0    1    2    3    4    5    6    7      8      9
0  589  561  640  656  727  697  640  599  568.0  577.0
1  553  582  600  566  653  673  742  716  660.0  617.0
2  583  587  565  598  628  618  688  705  770.0  736.0
3  678  639  604  611  594  634  658  622  709.0  722.0
4  782  756  702  653  615  621  602  635  677.0  635.0
5  736  755  811  798  735  697  661  667  645.0  688.0
6  713  667  762  784  837  817  767  722  681.0  687.0
7  660  698  717  696  775  796  858  826  783.0  740.0
8  701  706  677  711  734  690  785  805  871.0  845.0
9  801  764  725  723  690  734  750  707  807.0  824.0
10 886  859  819  783  740  747  711  751  804.0  756.0
11 860  878  942  913  869  834  790  800  763.0  800.0
12 826  799  890  900  961  935  894  855  809.0  810.0
13 766  805  821  773  883  898  957  924  881.0  837.0
14 784  791  760  802  828  778  889  902  969.0  947.0
15 908  867  815  812  773  813  834  782  892.0  903.0
16 966  937  896  858  817  827  797  843    NaN    NaN
>>> mseries=pd.concat([milk.loc[0],milk.loc[1],milk.loc[2],
    milk.loc[3],milk.loc[4],milk.loc[5],milk.loc[6],
    milk.loc[7],milk.loc[8],milk.loc[9],milk.loc[10],
    milk.loc[11],milk.loc[12],milk.loc[13],milk.loc[14],
    milk.loc[15],milk.loc[16]],ignore_index='true')
# milk.loc[i] 是 DataFrame milk 中的第 (i+1) 行
>>> type(mseries)
<class 'pandas.core.series.Series'>
>>> mts=mseries.drop([168,169])
# 删除 mseries 中最后两个 NaN 值
>>> mts
0      589.0
1      561.0
2      640.0
      ...
165    827.0
166    797.0
167    843.0
Length: 168, dtype: float64
>>> timeindex=pd.date_range('1962-01',periods=168,freq='M')
# 为 Series mts 设置时间索引
>>> mts.index=timeindex
>>> mts
1962-01-31    589.0
1962-02-28    561.0
1962-03-31    640.0
            ...
1975-10-31    827.0
1975-11-30    797.0
1975-12-31    843.0
Freq: M, Length: 168, dtype: float64
```

```python
#绘制图 1.2 所示的时间序列图
>>> mts.plot()
>>> plt.title('1962年1月至1975年12月每头奶牛的平均产奶量')
>>> plt.xlabel('时间'); plt.ylabel('平均产奶量'); plt.show()
#绘制图 1.19 所示的年度箱线图
>>> my=np.array(mts).reshape(14,12)
>>> myt=np.transpose(my)
>>> year=[1962, 1963, 1964, 1965, 1966, 1967, 1968, 1969,
         1970, 1971,1972, 1973, 1974, 1975]
>>> myt=pd.DataFrame(myt, columns=year)
>>> bp=myt.boxplot()
>>> plt.xlabel('年份'); plt.ylabel('平均产奶量'); plt.show()
#绘制图 1.20 所示的月度箱线图
>>> month=['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul',
          'Aug', 'Sep', 'Oct', 'Nov','Dec']
>>> myd=pd.DataFrame(my, columns=month)
>>> bpm=myd.boxplot()
>>> plt.xlabel('月份'); plt.ylabel('平均产奶量'); plt.show()
```

示例 1.11（示例 1.3 续）示例 1.3 中的数据集来自互联网，因此你必须能够访问互联网。图 1.3 显示了时间序列图，下面是绘制它们的 Python 命令。这里我们也绘制了时间序列数据的条形图和滞后图。除了每年男孩数量总是多于女孩数量这一事实外，图 1.21 还显示男孩时间序列的演变模式与女孩的几乎相同。滞后图用于帮助评估时间序列是否具有自相关性。如果具有自相关性，滞后图将显示出可识别的模式。否则，滞后图将不会显示出可识别的模式。图 1.22 是男孩和女孩时间序列的滞后图。从中我们可以清楚地看到，男孩和女孩时间序列都不是纯随机的。也就是说，它们都具有自相关性。

```python
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> url= 'http://s3.amazonaws.com/assets.datacamp.com/course
         /dasi/present.txt'
>>> birth= pd.read_csv(url, sep=' ')
>>> birth.to_csv('G:\datasets\Noboyngirl.csv')
#将数据 birth 存储到文件 Noboyngirl.csv 中
>>> birth
   year    boys    girls
1  1940  1211684  1148715
2  1941  1289734  1223693
3  1942  1444365  1364631
..   ...      ...      ...
61 2000  2076969  1981845
62 2001  2057922  1968011
63 2002  2057979  1963747

[63 rows x 3 columns]
>>> birth_year = birth.set_index('year')
# 数据的 'year' 列用作数据的索引
>>> birth_year
```

| 年份 | 男孩 | 女孩 |
|---|---|---|
| 1940 | 1211684 | 1148715 |
| 1941 | 1289734 | 1223693 |
| 1942 | 1444365 | 1364631 |
| ... | ... | ... |
| 2000 | 2076969 | 1981845 |
| 2001 | 2057922 | 1968011 |
| 2002 | 2057979 | 1963747 |

[63 rows x 2 columns]

```python
#绘制男孩和女孩时间序列图
>>> birth_year.plot(); plt.show()
# 在黑白打印时，使用不同的线条来区分图 1.3 所示的两个时间序列图
>>> boy,= plt.plot(birth_year['boys'],'b-', label='boys')
# 'b-' 表示蓝色实线
>>> girl,= plt.plot(birth_year['girls'],'r--',label='girls')
# 'r--' 表示红色虚线
>>> plt.legend(handles=[boy, girl]); plt.show()
# 绘制图 1.21 所示的男孩和女孩系列的条形图
>>> fig = plt.figure()
>>> birth_year[:30].plot(kind='bar', color=['black','grey'],
    ax=fig.add_subplot(211))
>>> birth_year[30:].plot(kind='bar', color=['black','grey'],
    ax=fig.add_subplot(212))
>>> plt.show()
# 绘制图 1.22 所示的男孩和女孩滞后图
>>> from pandas.plotting import lag_plot
# 注意命令 "lag_plot" 不在 matplotlib 中
>>> fig = plt.figure()
>>> lag_plot(birth_year['boys'], ax=fig.add_subplot(211))
>>> plt.title('男孩的滞后图')
>>> lag_plot(birth_year['girls'], ax=fig.add_subplot(212))
>>> plt.title('女孩的滞后图')
>>> plt.show()
```

在本章中，我们通过展示来自理论和实践各个领域的时间序列示例，阐述了时间序列的概念。我们介绍了诸如平稳性、自相关性等概念。我们还学习了六种可视化方法：时间序列图、直方图、相关图（ACF 图）、箱线图、条形图和滞后图。它们对于理解和分析时间序列都非常有帮助。还有许多其他的数据可视化方法。我们将在需要时随时介绍它们。

## 习题

**1.1** 解释时间序列的概念，并给出几个日常生活中的时间序列例子。

**1.2** 在你的计算机上安装本章讨论的Python及其扩展包，然后重新运行本章中所有的Python代码。

**1.3** 文件夹“Ptsadata”中的时间序列数据“BitcoinPrice17-6-23-18-6-22”是2017年6月23日至2018年6月22日的比特币价格。编写Python代码绘制其直方图和滞后图并运行。该时间序列是否具有自相关性？

**1.4** 文件夹“Ptsadata”中的时间序列数据“Yearly mean total sunspot number 1700–2017”是1700年至2017年的年平均太阳黑子数。使用Python绘制其直方图、相关图（ACF图）和滞后图。该时间序列是否具有自相关性？

**1.5** 模拟一个均值为2.3、标准差为1.2、样本量为10的正态白噪声样本，然后计算样本均值和样本标准差。你对计算结果满意吗？如果样本量为10,000呢？

**1.6** 证明：如果一个时间序列 $\{X_t\}$ 服从正态分布族，那么弱平稳性等价于严平稳性。

**1.7** 该陈述是：如果时间序列 $\{X_t\}$ 满足 (1) 对于任意时间 $t$，$E(X_t^2) < \infty$；(2) 对于任意时间 $t$ 和 $k$，$\text{Cov}(X_t, X_{t+k}) = \gamma(k)$，那么 $\{X_t\}$ 是平稳的。如果你认为这是正确的，请证明它。否则，构建一个简单的模型作为反例。

**1.8** 假设 $X_t = (-1)^t X$，其中 $X$ 是一个具有有限均值和方差的随机变量。找出 $X$ 的一个必要且充分条件，使得 $\{X_t\}$ 是（弱）平稳的。

**1.9** 令 $\varepsilon_t \sim \text{WN}(0, \sigma^2)$ 为一个白噪声序列。(1) 用 $\varepsilon_t$ 构建一个最简单的模型，使其均值平稳但方差不平稳。(2) 用 $\varepsilon_t$ 构建一个最简单的模型，使其方差平稳但均值不平稳。

## 第2章
探索性时间序列数据分析

本章使用Python进行探索性时间序列数据分析。事实上，我们在第1章中已经通过时间序列图、相关图、箱线图、滞后图等进行了一些探索性数据分析。本章引入了另一个相关概念“偏自相关函数”，它有助于时间序列建模。我们考虑如何统计检验一个平稳时间序列是否为白噪声，这在所得模型的诊断中是不可或缺的。我们还通过模拟讨论了简单时间序列组合的影响。最后，我们详细阐述了时间序列分解和平滑的方法与技术。

## 2.1 偏自相关函数

在1.3节中，我们介绍了自相关函数（ACF）的概念并讨论了其性质。现在我们知道如何使用时间序列样本来估计其ACF并绘制其ACF图（相关图）。在时间序列分析中还有另一个相关概念：偏自相关函数（PACF），它同样有助于时间序列建模。在本节中，我们将解释和定义PACF，并讨论如何用Python绘制PACF图。

### 2.1.1 PACF的定义

令 $\{X_t\}$ 为一个平稳时间序列，且 $\mathrm{E}(X_t) = 0$。这里假设 $\mathrm{E}(X_t) = 0$ 仅为简洁起见。如果 $\mathrm{E}(X_t) = \mu \neq 0$，可以用 $\{X_t - \mu\}$ 替换 $\{X_t\}$。现在考虑对于任意整数 $k \ge 2$，$X_t$ 对 $\{X_{t-k+1:t-1}\}$ 的线性回归（预测）。我们用 $\hat{X}_t$ 表示这个回归（预测）：

$$\hat{X}_t = \alpha_1 X_{t-1} + \cdots + \alpha_{k-1} X_{t-k+1}$$

其中 $\{\alpha_1, \cdots, \alpha_{k-1}\}$ 满足

$$\{\alpha_1, \cdots, \alpha_{k-1}\} = \arg \min_{\beta_1, \cdots, \beta_{k-1}} \mathbb{E}[X_t - (\beta_1 X_{t-1} + \cdots + \beta_{k-1} X_{t-k+1})]^2$$

即，$\{\alpha_1, \cdots, \alpha_{k-1}\}$ 是通过最小化预测的均方误差来选择的。类似地，令 $\hat{X}_{t-k}$ 表示 $X_{t-k}$ 对 $\{X_{t-k+1:t-1}\}$ 的回归（预测）：

$$\hat{X}_{t-k} = \eta_1 X_{t-1} + \cdots + \eta_{k-1} X_{t-k+1}$$

注意，如果 $\{X_t\}$ 是平稳的，那么 $\{\alpha_{1:k-1}\} = \{\eta_{1:k-1}\}$。现在令 $\hat{Z}_{t-k} = X_{t-k} - \hat{X}_{t-k}$ 和 $\hat{Z}_t = X_t - \hat{X}_t$。那么 $\hat{Z}_{t-k}$ 是从 $X_{t-k}$ 中移除中间变量 $\{X_{t-k+1:t-1}\}$ 影响后的残差，而 $\hat{Z}_t$ 是从 $X_t$ 中移除 $\{X_{t-k+1:t-1}\}$ 影响后的残差。

**定义 2.1** 一个平稳时间序列 $\{X_t\}$（其中 $\mathbb{E}(X_t) = 0$）在滞后 $k$ 处的偏自相关函数（PACF）定义为

$$\phi_{11} = \text{Corr}(X_{t-1}, X_t) = \frac{\text{Cov}(X_{t-1}, X_t)}{[\text{Var}(X_{t-1})\text{Var}(X_t)]^{1/2}} = \rho_1$$

以及

$$\phi_{kk} = \text{Corr}(\hat{Z}_{t-k}, \hat{Z}_t) = \frac{\text{Cov}(\hat{Z}_{t-k}, \hat{Z}_t)}{[\text{Var}(\hat{Z}_{t-k})\text{Var}(\hat{Z}_t)]^{1/2}}, \quad k \ge 2$$

根据相关系数的性质（例如，参见Casella and Berger 2002, P172），$|\phi_{kk}| \le 1$。另一方面，以下定理为估计平稳时间序列的PACF铺平了道路，其证明可参见Fan and Yao (2003)。

**定理 2.1** 令 $\{X_t\}$ 为一个平稳时间序列，且 $\mathbb{E}(X_t) = 0$，并且 $\{a_{1k}, \cdots, a_{kk}\}$ 满足

$$\{a_{1k}, \cdots, a_{kk}\} = \arg \min_{a_1, \cdots, a_k} \mathbb{E}(X_t - a_1 X_{t-1} - \cdots - a_k X_{t-k})^2$$

那么对于 $k \ge 1$，有 $\phi_{kk} = a_{kk}$。

**例 2.1（一个特例：$\phi_{22}$）** 假设 $\{X_t\}$ 是一个平稳时间序列，且 $\mathrm{E}(X_t) = 0$。计算 $\phi_{22}$。此时，我们有

$$\hat{X}_1 = \rho_1 X_2, \quad \hat{X}_3 = \rho_1 X_2$$

证明很简单，留作练习。因此

$$\begin{aligned} \mathrm{Cov}(X_1 - \rho_1 X_2, X_3 - \rho_1 X_2) &= \gamma_2 - 2\rho_1\gamma_1 + \rho_1^2\gamma_0 \\ &= \gamma_0(\rho_2 - 2\rho_1^2 + \rho_1^2) \\ &= \gamma_0(\rho_2 - \rho_1^2) \end{aligned}$$

以及

$$\begin{aligned} \mathrm{Var}(X_1 - \rho_1 X_2) &= \mathrm{Var}X_1 - 2\rho_1\mathrm{Cov}(X_1, X_2) + \rho_1^2\mathrm{Var}X_2 \\ &= \gamma_0(1 - 2\rho_1^2 + \rho_1^2) \\ &= \gamma_0(1 - \rho_1^2) \end{aligned}$$

类似地，$\mathrm{Var}(X_3 - \rho_1 X_2) = \gamma_0(1 - \rho_1^2)$。因此，

$$\begin{aligned} \phi_{22} &= \mathrm{Corr}(X_1 - \rho_1 X_2, X_3 - \rho_1 X_2) \\ &= \frac{\mathrm{Cov}(X_1 - \rho_1 X_2, X_3 - \rho_1 X_2)}{[\mathrm{Var}(X_1 - \rho_1 X_2)\mathrm{Var}(X_3 - \rho_1 X_2)]^{1/2}} \\ &= \frac{\rho_2 - \rho_1^2}{1 - \rho_1^2} \end{aligned}$$

PACF清楚地衡量了 $X_{t-k}$ 和 $X_t$ 之间未被 $\{X_{t-k+1:t-1}\}$ 解释的相关性。此外，它有助于识别AR模型。关于PACF的更多讨论可以在本书的第3章和第4章中找到。

### 2.1.2 样本PACF和PACF图

对于时间序列样本，有几种方法可以估计PACF。细节在第3章和第4章中讨论。现在我们专注于如何使用Python实现PACF估计和绘图。与ACF图类似，将 $\phi_{kk}$ 对滞后 $k$ 作图就形成了PACF图。在绘制PACF之前，有两点需要注意：

- 为了比较，我们加性地定义 $\phi_{00} = 1$ 并将其也绘制出来。
- 无论时间序列是否平稳，我们仍然根据定义2.1绘制其PACF，然后检查PACF图，就像我们对ACF所做的那样。

![图 2.1 例2.2中季度汇率的时间序列图](img/42fc0f5c9898c62e117bd3b08f6a4da3_49_0.png)

![图 2.2 使用Statsmodels绘制的季度汇率的ACF和PACF](img/42fc0f5c9898c62e117bd3b08f6a4da3_49_1.png)

**例 2.2（英镑兑新西兰元的季度汇率）** 文件夹“Ptsadata”中的数据集“ExchRate NZ per UK”来自Cowpertwait and Metcalfe (2009)。这个时间序列是1991年3月至2000年9月英镑兑新西兰元的季度汇率。其时间序列图如图2.1所示。其演变模式相对复杂：大致来说，在1992年结束的初始激增之后，一个下降模式导致在1996年左右达到最小值，随后在时间序列的后半段重新上升。图2.2是该时间序列的ACF和PACF图，使用Python包statsmodels（版本0.12.1）绘制。在图2.2中，我们发现了两个错误：(1) $|\phi_{17,17}| > 1$。这与对于任何 $k \ge 0$ 都有 $|\phi_{kk}| \le 1$ 的事实相矛盾；(2) 刻度线在

## 2.1 偏自相关函数

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_50_0.png)

水平（时间）轴上的刻度变为小数，例如 2.5、7.5 等。¹ 现在让我们查看使用 Python 包 PythonTsa 绘制的图 2.3。它看起来很正常，而且更重要的是，它与使用 R 绘制的图 2.4 完全一致。²

以下是示例 2.2 的 Python 代码。

```
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_csv(dtpath +'ExchRate NZ per UK.txt',header=0)
>>> dates = pd.date_range('1991', periods=len(x), freq='Q')
>>> x.index=dates; xts=pd.Series(x['xrate'])
>>> xts.plot(); plt.xlabel('Years')
>>> plt.ylabel('Exchange rate'); plt.show()
# 接下来是使用 statsmodels 绘制 ACF 和 PACF
>>> from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
>>> fig = plt.figure()
>>> plot_acf(xts, lags=17, ax= fig.add_subplot(211))
>>> plot_pacf(xts, lags=17, ax= fig.add_subplot(212))
>>> plt.show()
# 接下来是使用 PythonTsa 绘制 ACF 和 PACF
```

> ¹ 在 statsmodels v. 0.13.1 中有一个警告：FutureWarning：默认方法“yw”可能产生超出 [−1, 1] 区间的 PACF 值。在 0.13 版本之后，默认值将更改为未调整的 Yule-Walker（“ywm”）。您现在可以通过设置 method='ywm' 来使用此方法。这种方法能得到正确的 PACF 值，但第二个错误仍然存在。我们将向开发者报告此问题。
² 根据 R 的用法，水平（时间）轴上的刻度以周期数为单位，并且 φ₀₀ = 1 不会被绘制出来。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_51_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_51_1.png)

图 2.4 R 绘制的季度汇率的 ACF 和 PACF

```
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(xts, both=True, lag=17)
>>> plt.show()
```

## 2.2 白噪声检验

我们在第 1.3.4 节中定义了白噪声并讨论了它的一些性质。一个重要的问题是如何检验一个平稳时间序列是否是白噪声。在第 1.3.4 节中，我们使用了平稳时间序列的时间序列图和 ACF 图来判断该时间序列是否是白噪声。在本节中，我们将讨论如何通过统计检验来判断一个平稳时间序列是否是白噪声。对于一个平稳时间序列 $\{X_t\}$，显然，当且仅当其自相关函数（ACF）$\rho_k = 0$ 对于任意整数 $k \neq 0$ 时，它才是白噪声。有几种方法可以检验一个平稳时间序列是否是白噪声（例如，参见 Brockwell and Davis 1991, 2016 以及 Fan and Yao 2003）。现在我们重点关注 Box-Pierce 和 Ljung-Box 两种类型的组合（Q）检验。根据定义 1.7，$r_k$ 是 $\{X_t\}$ 的样本 ACF，如果 $\{X_t\}$ 是一个白噪声序列，那么 $r_k$ 渐近服从均值为 0、方差为 $1/n$ 的正态分布，其中 $n$ 是样本量。这自然引出了 Box-Pierce 检验统计量（参见 Box and Pierce 1970）

$$Q_{BP}(m) = n \sum_{k=1}^{m} r_k^2$$

用于检验原假设 $H_0 : \rho_1 = \cdots = \rho_m = 0$ 对备择假设 $H_1 : \rho_i \neq 0$（对于某个 $i \in \{1 : m\}$），其中 $1 \leq m < T$ 是任意给定的整数，$T$ 是样本量。在原假设 $\{X_t\}$ 是白噪声（$H_0$ 为真）下，$Q_{BP}(m)$ 渐近服从自由度为 $m$ 的卡方分布 $\chi^2(m)$。然而，Ljung 和 Box (1978) 认为卡方分布不能足够精确地近似原假设下统计量 $Q_{BP}(m)$ 的分布，并提出了一个修正形式的统计量

$$Q_{LB}(m) = n(n+2) \sum_{k=1}^{m} \frac{r_k^2}{n-k} \quad (2.1)$$

它仍然渐近且更好地服从卡方分布 $\chi^2(m)$，通常被称为 Ljung-Box 统计量，并且比 Box-Pierce 统计量更受青睐。注意，在原假设下，对于每个整数 $1 \leq m < T$，$Q_{LB}(m)$ 的 $p$ 值应大于 0.05（显著性水平）。

*示例 2.3（示例 2.2 续）* 英镑兑新西兰元的季度汇率 $\{X_t\}$ 是一个金融价格时间序列。根据示例 1.9 的思路，我们对 $\{X_t\}$ 取自然对数，然后对 $\{\log(X_t)\}$ 进行差分。因此我们得到收益率时间序列

$$Y_t = \log(X_t) - \log(X_{t-1})$$

图 2.5 是 $\{Y_t\}$ 的时间序列图，它似乎既没有趋势也没有季节性。此外，从图 2.6，即 $\{Y_t\}$ 的 ACF 图来看，我们看到这个 ACF 图看起来像白噪声的相关图，只是滞后 1 的 ACF 值似乎不为零。那么，$\{Y_t\}$ 到底是不是白噪声呢？现在让我们对 $\{Y_t\}$ 进行 Ljung-Box 检验。在 Python 包 `statsmodels` 中，有几个用于 Ljung-Box 检验的函数，其中 `statsmodels.tsa.stattools` 模块中的 `acf` 函数和 `statsmodels.stats.diagnostic` 模块中的 `acorr_ljungbox` 函数易于使用。为了比较它们的用法，我们同时运行这两个函数。以下是 Python 代码，从结果可以清楚地看出，由于 $Q_{LB}(1)$ 的 $p$ 值为 0.0106，$Q_{LB}(2)$ 的 $p$ 值为 0.0308，$\{Y_t\}$ 不可能是白噪声。如果我们对 $\{Y_t\}$ 进行差分，或者对 $\{\log(X_t)\}$ 进行二阶差分，我们得到新的时间序列

$$Z_t = Y_t - Y_{t-1}$$

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_53_0.png)

图 2.5 对数季度汇率差分的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_53_1.png)

图 2.6 对数季度汇率差分的 ACF 图

其相关图如图 2.7 所示，几乎与白噪声的相关图完全相同。此外，所有 $Q_{LB}(m)$ 的 $p$ 值都大于 0.05。因此，新的时间序列可以被视为白噪声。

```
>>> logxts=np.log(xts)
>>> dlogxts=logxts.diff(1)
>>> dlogxts=dlogxts.dropna()  #删除 "NaN"
>>> dlogxts.plot(marker='o', markersize=5)
>>> plt.title('Difference of Logarithm of the ExchRate NZ per UK')
>>> plt.show()
>>> acf_pacf_fig(dlogxts, both=False, lag=17)  #仅绘制 ACF
>>> plt.show()
>>> from statsmodels.tsa.stattools import acf
>>> r,q,p=acf(dlogxts,nlags=35,qstat=True)
# r 代表 ACF；q 代表 Ljung-Box 统计量；p 代表 p 值
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_54_0.png)

图 2.7 对数季度汇率二阶差分的 ACF 图

```
>>> p
array([0.01061724, 0.03083645, 0.05136147, 0.09819017, 0.16076553,
       ...])
>>> from statsmodels.stats.diagnostic import acorr_ljungbox
>>> q1,p1=acorr_ljungbox(dlogxts,lags=35,return_df=False,boxpierce=False)
>>> p1
array([0.01061724, 0.03083645, 0.05136147, 0.09819017, 0.16076553,
       ...])
>>> ddlogxts=dlogxts.diff(1) # 再次差分
>>> ddlogxts=ddlogxts.dropna()
>>> acf_pacf_fig(ddlogxts, both=False, lag=17)
>>> plt.show()
>>> r2,q2,p2=acf(ddlogxts,nlags=35,qstat=True)
>>> p2
array([0.10279916, 0.07226889, 0.09256769, 0.06353298, 0.0743523 ,
       0.12230988, 0.1563488 , 0.21311281, 0.28660097, 0.36751679,
       0.44441684, 0.52889322, 0.53656066, 0.55838455, 0.63132226,
       0.70003144, 0.75306299, 0.80635176, 0.79263419, 0.82537154,
       0.84889291, 0.74786537, 0.79541059, 0.72526094, 0.72807138,
       0.76359134, 0.76365521, 0.67031202, 0.69953091, 0.6323352 ,
       0.55188113, 0.58532784, 0.632728  , 0.61512833, 0.59652958])
```

*示例 2.4（1961 年至 2016 年宝洁（PG）股票的月度收益率）* 时间序列数据“1961 年至 2016 年宝洁股票的月度收益率”（记为 PG 序列）是“Ptsadata”文件夹中数据集“1961 年至 2016 年宝洁股票和 3 个市场指数的月度收益率”的一部分。我们首先绘制 PG 序列的时间序列图，如图 2.8 所示，并使用 `describe()` 函数计算 PG 序列的描述性统计量，例如均值 = 0.010342 > 0，标准差 = 0.055383。因此，如果你购买了这只股票，平均而言你可能会赚钱。此外，从图 2.8 我们发现两者

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_55_0.png)

图 2.8 1961年至2016年PG股票月度收益率的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_55_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_55_2.png)

图 2.9 1961年至2016年PG股票月度收益率的ACF和PACF图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_55_3.png)

PG序列的最大值和最小值出现在1999年左右。此外，我们可以使用`idxmax`和`idxmin`命令获取它们的精确位置。最大值和最小值的位置分别在1998年10月31日和2000年3月31日。那是亚洲经济危机发生的动荡时期。观察图2.9和Ljung-Box检验的*p*值，我们得出结论：PG序列确实是一个白噪声。以下是本例的Python代码。

```
>>> import pandas as pd
>>> import numpy as np
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_table(dtpath +'monthly returns of Procter & Gamble stock & 3 market indexes 1961 to 2016.csv', sep=',', header=0)
>>> timeindex= pd.date_range('1961', periods=len(x), freq='M')
>>> x.index=timeindex
>>> yts=x['RET']
>>> import matplotlib.pyplot as plt
>>> yts.plot(); plt.show()
>>> yts.describe()
count    672.000000
mean       0.010342
std        0.055383
min       -0.357041
25%       -0.021283
50%        0.007384
75%        0.044261
max        0.250931
Name: RET, dtype: float64
>>> pd.Series.idxmax(yts) # get the position of the maximum
Timestamp('1998-10-31 00:00:00', freq='M')
>>> pd.Series.idxmin(yts) # get the position of the minimum
Timestamp('2000-03-31 00:00:00', freq='M')
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(yts, both=True, lag=17)
>>> plt.show()
>>> from statsmodels.tsa.stattools import acf
>>> r,q,p=acf(yts,qstat=True)
>>> p
array([0.41254176, 0.38900645, 0.54029397, 0.69709275, 0.81666593,
       0.11107219, 0.15000765, 0.20494966, 0.1976198 , 0.26606154,
       0.30642527, 0.25597948, 0.26708488, 0.29372717, 0.27787471,
       0.1902881 , 0.20381855, 0.24892409, 0.28338075, ...])
```

## 2.3 简单的时间序列组合

在下一节讨论如何分解时间序列之前，我们先在本节看看简单时间序列的组合。给定三个非常简单的时间序列，然后以不同的方式组合它们。以下是这三个时间序列：

- (1) $F_t = 0.2 + 0.1t$。它显然是一个线性递增函数。如果一个时间序列有一个像$F_t$这样的分量，那么它就具有*确定性趋势分量*。
- (2) $P_t = 2\sin(2\pi t/50 + 0.3\pi)$。它实际上是一个周期为50的周期函数，或者说是振幅为2、相位偏移为$0.3\pi$的正弦波。如果一个时间序列有一个像$P_t$这样的分量，那么它就具有*确定性季节性*或确定性季节分量。但季节分量不一定总是周期函数。
- (3) $X_t = \text{np.random.normal}(\text{loc}=0, \text{scale}=4.2, \text{size}=500)$。这是一个从均值为零、标准差为4.2的正态分布中抽样得到的随机实数序列。此外，它是一个高斯白噪声$X_t \sim \text{iidN}(0, 4.2^2)$。除了确定性序列外，任何时间序列都有一个像$X_t$这样或更复杂的随机部分，这个随机分量（部分）被称为随机（随机）变化分量。

这三个时间序列加上加法（+）和乘法（$\times$）运算可以组合成14种不同的方式，包括仅由两个时间序列组合的情况。所有组合如下：

$F_t + P_t, \quad F_t \times P_t, \quad F_t + X_t, \quad F_t \times X_t, \quad P_t + X_t, \quad P_t \times X_t$

以及

$F_t + P_t + X_t, \quad (F_t + P_t) \times X_t, \quad (F_t + X_t) \times P_t, \quad (P_t + X_t) \times F_t$

$F_t \times P_t \times X_t, \quad (F_t \times P_t) + X_t, \quad (F_t \times X_t) + P_t, \quad (P_t \times X_t) + F_t$

其中$F_t + P_t$和$F_t \times P_t$是确定性时间序列，不予考虑。我们将图2.10、图2.11和图2.12中所示的12种组合的时间序列图绘制出来。这里我们只检查其中的6种组合，其余的留给读者作为练习。

- $M_t = P_t + X_t$。时间序列$M_t$是周期函数$P_t$和高斯白噪声$X_t$的简单相加。其时间序列图如图2.10的第三面板所示。我们观察到该时间序列被白噪声污染得如此严重，以至于我们几乎看不到其中的周期（季节）分量。此外，其均值为$2\sin(2\pi t/50 + 0.3\pi)$，不是常数。但它显然是方差平稳的。
- $G_t = F_t + P_t + X_t$。时间序列$G_t$是通过将线性递增函数$F_t$加到$M_t$上形成的。其时间序列图如图2.11的顶部面板所示。我们预期该时间序列具有线性递增趋势，事实也确实如此。另一方面，像$M_t$一样，我们无法观察到其中存在季节分量。此外，尽管是非平稳的，但它是方差平稳的。
- $S_t = F_t \times P_t \times X_t$。时间序列$S_t$是$F_t$、$P_t$和$X_t$相互作用的结果。其时间序列图如图2.12的顶部面板所示。我们无法在时间序列图中看到任何趋势或季节性。趋势$F_t$和季节分量$P_t$都被掩盖了。有趣的是，其均值为零，但方差不是常数。换句话说，尽管是非平稳的，但它是均值平稳的。
- $V_t = F_t \times P_t + X_t$。时间序列$V_t$是通过将两个确定性分量相乘，然后将随机变化分量加到乘积上而形成的。其时间序列图如图2.12的第二面板所示。我们观察到该时间序列具有某种季节性，但我们看不到其中的趋势。线性递增趋势被隐藏了。此外，请注意其方差

$$\text{Var}(V_t) = \text{E}(V_t - \text{E}(V_t))^2 = \text{E}(X_t)^2 = 4.2^2$$

所以$V_t$是方差平稳的，尽管不是均值平稳的。

- $Y_t = (F_t + X_t) \times P_t$。时间序列$Y_t$是$F_t \times P_t$和$X_t \times P_t$的和。$Y_t$的时间序列图如图2.11的第三面板所示。我们看到$Y_t$的时间序列图与$V_t$的时间序列图似乎没有太大区别。换句话说，通过检查它们的时间序列图不容易区分彼此。然而，$V_t$是方差平稳的，但$Y_t$的方差是

$$\text{Var}(Y_t) = \text{E}(Y_t - \text{E}(Y_t))^2 = \text{E}(P_t X_t)^2 = 4.2^2 P_t^2$$

因此$Y_t$不是方差平稳的。

- $Z_t = (P_t + X_t) \times F_t$。时间序列$Z_t$是$M_t$和$F_t$的乘积。其时间序列图如图2.11的底部面板所示。时间序列图显示，尽管它确实同时具有趋势和季节性，但似乎两者都没有。此外，它既不是均值平稳的，也不是方差平稳的。其波动性随时间推移变得越来越大。

总之，这六个时间序列由$F_t$、$P_t$和$X_t$组成。我们看到确定性分量$F_t$和$P_t$的真实特征在时间序列图中趋于消失。此外，其中一些是均值平稳的，一些是方差平稳的，而另一些既不是均值平稳也不是方差平稳的。这表明，如果我们不知道时间序列的确定性分量是什么样子，那么分解时间序列并不容易。本节的Python代码如下，其中图2.12的代码留给读者作为练习。

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> t=np.arange(500)
>>> f_t=0.2+0.1*t
>>> f_t=pd.Series(f_t)
>>> p_t=2*np.sin(2*np.pi*t/50 +0.3*np.pi)
>>> p_t=pd.Series(p_t)
>>> np.random.seed(1357)
>>> x_n=np.random.normal(loc=0, scale=4.2, size=500)
>>> x_n=pd.Series(x_n)
>>> fx_n=f_t+x_n; fx=f_t*x_n
>>> px_n=p_t+x_n; px=p_t*x_n
>>> fig = plt.figure()
>>> fx_n.plot(ax= fig.add_subplot(411))
>>> plt.title('$0.2+0.1t$+N(0,$4.2^2$)')
>>> fx.plot(ax= fig.add_subplot(412))
>>> plt.title('($0.2+0.1t$)N(0,$4.2^2$)')
>>> px_n.plot(ax= fig.add_subplot(413))
```

## 2.4 时间序列分解与平滑

在实践中，许多现实世界的时间序列都具有确定性季节性（成分）或确定性趋势（成分）。其中一些可能同时具备两者。我们在第1章中已经观察过几个具有趋势和/或季节性的时间序列例子。从时间序列中提取出趋势和季节性成分后，剩余的部分就是其随机（波动）成分。分解时间序列有助于更好地理解它并提高预测准确性。在本节中，我们将进一步讨论如何将时间序列分解为其成分。了解时间序列的背景有助于找到其成分。例如，在大多数情况下，销售数据具有确定性季节性，而宏观经济时间序列则具有确定性趋势。

### 2.4.1 确定性成分与分解模型

时间序列 $\{X_t\}$ 的确定性趋势（成分）应具备以下特征：

-   它反映了时间序列中的系统性变化，且这种变化相对缓慢。
-   它可以表示为时间 $T(t) = T_t$ 的非周期函数。

时间序列 $\{X_t\}$ 的确定性季节性（成分）应具备以下特征：

-   它反映了时间序列中的系统性变化。
-   季节性具有固定的频率。这个固定频率通常被称为（最小）季节周期。
-   一个周期内的变动模式与下一个周期内的变动模式相似。换句话说，季节性效应在时间、方向和幅度上都相当稳定。

季节性也被称为季节性波动；季节性效应；季节性成分；等等。它往往是由日历变化、天气、决策时机等因素引起的。此外，在一些文献中，会从时间序列中分解出一个称为周期的成分。在本书中，我们将周期与趋势合并（有时称为趋势-周期成分），因此，一个时间序列中最多有三个可分解的成分。

实践中常用的两种分解模型是：

(1) 加法模型 $X_t = T_t + S_t + R_t$；(2) 乘法模型 $X_t = T_t S_t R_t$，其中 $T_t$、$S_t$ 和 $R_t$ 分别表示趋势、季节性和随机成分。只要时间序列中的变动在一个周期到下一个周期之间几乎是重复的，或者季节性成分 $S_t$ 看起来像时间 $t$ 的数学周期函数，这两种分解模型就拟合得很好。此外，一般来说，如果季节性波动的幅度不随时间序列的水平变化，加法分解模型更为合适。当季节性波动似乎与时间序列的水平成比例时，乘法分解模型更为合适。请注意，乘法分解模型要求时间序列数据中的值为非零。

*示例 2.5（澳大利亚就业总人数）* 有工作确实很重要！文件夹 Ptsadata 中的数据集“AustraliaEmployedTotalPersons”来自澳大利亚统计局（http://www.abs.gov.au/）。它是1978年2月至2018年11月澳大利亚月度就业总人数的时间序列（单位：千人）。其时间序列图如图2.13所示。我们看到其中存在线性增长趋势，但似乎没有季节性。为了更仔细地检查该时间序列，我们绘制了一个新的时间序列图，如图2.14所示，其时间窗口为2013年1月至2017年1月。此时我们清楚地观察到其中存在季节性，周期为12个月或1年。此外，我们能够绘制季节性图（即季节性子序列图），它可以清晰地展示时间序列的每个季节性模式及其变化。本示例的季节性图如图2.15所示，其中水平红线表示每个季节的均值。很容易看出，所有季节性模式几乎相同，季节性几乎没有变化。

现在我们选择加法模型来分解这个时间序列，结果图如图2.16所示（乘法分解留给读者作为练习）。从图2.16底部面板的残差时间序列图来看，分解效果还不错。让我们看看图2.17所示的分解残差序列的ACF图。它看起来像一个平稳时间序列的ACF图，除了滞后12和滞后24处的ACF值。这两个ACF值表明该时间序列应具有季节性相关性，这将在第5章中详细讨论。此外，我们取时间窗口为36个月，并绘制了滚动均值和滚动标准差，如图2.18所示。我们观察到滚动均值和滚动标准差几乎是常数，这进一步验证了残差序列应该是平稳的。以下是本示例的Python代码。

```python
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> aul=pd.read_excel(dtpath +
    'AustraliaEmployedTotalPersons.xlsx', header=0)
>>> timeindex= pd.date_range('1978-02',periods=len(aul),freq='M')
>>> aul.index=timeindex
>>> aults=aul['EmployedP']
>>> aults.plot(); plt.show()
# 绘制2013.1至2017.1的时间序列图
>>> aults['2013-01':'2017-01'].plot(); plt.show()
```

```python
>>> from statsmodels.graphics.tsaplots import month_plot
>>> month_plot(aults); plt.show() #绘制季节性图
>>> from statsmodels.tsa.seasonal import seasonal_decompose
>>> aultsdeca=seasonal_decompose(aults, model='additive')
>>> aultsdeca.plot(); plt.show()
```

```python
>>> aultsdecaResid=aultsdeca.resid.dropna()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(aultsdecaResid, both=False, lag=48)
>>> plt.show()
>>> ar=aultsdecaResid
>>> rolm=pd.Series.rolling(ar, window=36, center=True).mean()
>>> rolstd=pd.Series.rolling(ar, window=36, center=True).std()
>>> plt.plot(aultsdecaResid, label='dec resid')
>>> plt.plot( rolm, label='resid roll mean', linestyle='--' )
>>> plt.plot(rolstd, label='resid roll std', linestyle=':')
>>> plt.title('Add. decom. resid. of Australian employed persons')
>>> plt.legend(); plt.show()
```

### 2.4.2 分解与平滑方法

在2.4.1节中，我们介绍了加法和乘法分解模型，并将它们应用于分解澳大利亚就业人数时间序列。但我们不知道它们是如何工作的。在本节中，我们将讨论时间序列分解的基本原理。第一种方法是中心移动平均或滤波。

**中心移动平均（滤波）方法** 中心移动平均或滤波方法通常用于平滑或滤波时间序列 $\{X_{1:n}\}$，以估计其确定性趋势。阶数为 $p$ 的中心移动平均定义为

$T_t = (X_{t-d} + X_{t-d+1} + \cdots + X_{t+d-1} + X_{t+d})/p, \ d = (p-1)/2, \ p$ 为奇数。

以及

$T_t = (0.5X_{t-d} + X_{t-d+1} + \cdots + X_{t+d-1} + 0.5X_{t+d})/p, \ d = p/2, \ p$ 为偶数。

其中，对于奇数 $p \ge 3$，$t$ 的范围是从 $(p+1)/2$ 到 $n-d = n-(p-1)/2$；对于偶数 $p \ge 2$，$t$ 的范围是从 $(p+2)/2$ 到 $n-d = n-p/2$。请注意，如果时间序列具有季节性，阶数 $p$ 应等于周期，以便平均掉季节性成分。为了看看趋势估计是什么样子，我们以示例1.6中的中国季度GDP序列为例。图2.19和图2.20分别显示了中国季度GDP序列的3阶和12阶移动平均。我们看到，两种估计的趋势都比原始时间序列更平滑，并且观察到12阶移动平均估计的趋势比3阶移动平均估计的趋势更平滑。遗憾的是，在进行阶数为 $p$ 的中心移动平均时，对于奇数 $p$ 我们必须损失 $2d = p-1$ 个数据，对于偶数 $p$ 必须损失 $2d = p$ 个数据。图2.19和图2.20的Python代码留给读者作为练习。

**Holt-Winters平滑** Holt-Winters平滑由Holt (1957) 和 Winters (1960) 提出，它使用指数加权移动平均来更新具有趋势和季节性的时间序列的三个成分的估计。这三个成分是（经季节性调整的）水平、斜率和季节性成分。请注意，在一些文献中，斜率被称为“趋势”，但它与2.4.1节中的趋势概念明显不同。很容易理解，一个周期内的季节性模式可能与下一个周期内的季节性模式不同。

## 2.4 时间序列分解与平滑

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_68_0.png)

**图 2.19** 1992年至2017年中国季度GDP的3阶移动平均

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_68_1.png)

**图 2.20** 中国季度GDP（1992–2017）的12阶移动平均

由于时尚潮流的变幻、气候的变化等等，季节性模式在不同时期可能会发生变化。Holt-Winters平滑的优势在于它允许这种季节性模式的变化。现在我们重点关注两种常用的Holt-Winters平滑方法。第一种是加法Holt-Winters平滑，其平滑方程为

$$L_t = \alpha(X_t - S_{t-p}) + (1 - \alpha)(L_{t-1} + B_{t-1})$$
$$B_t = \beta(L_t - L_{t-1}) + (1 - \beta)B_{t-1}$$
$$S_t = \gamma(X_t - L_t) + (1 - \gamma)S_{t-p}$$

其中 $0 \le \alpha \le 1$, $0 \le \beta \le 1$, 和 $0 \le \gamma \le 1$ 称为平滑参数，$p$ 是周期长度。此时，Holt-Winters $h$ 步预测函数为

$$\hat{X}_{t+h|t} = L_t + hB_t + S_{t+h-p(k+1)}$$

其中 $k$ 是 $(h - 1)/p$ 的整数部分，这确保了用于预测的季节指数估计来自样本的最后一年。时间 $t$ 的水平估计是时间 $t$ 的季节调整后时间序列值与时间 $t - 1$ 的水平估计的加权平均。斜率是时间 $t$ 和 $t - 1$ 之间某种水平增量，类似于数学中的斜率概念。时间 $t$ 的季节性成分估计是原始观测值减去时间 $t$ 的水平估计与前一个周期点 $t - p$ 的季节性成分值的加权平均。

如果一个时间序列有趋势但没有季节性，Holt-Winters平滑就变成了Holt趋势平滑或双（参数）指数平滑：

$$L_t = \alpha X_t + (1 - \alpha)(L_{t-1} + B_{t-1})$$
$$B_t = \beta(L_t - L_{t-1}) + (1 - \beta)B_{t-1}$$

如果一个时间序列既没有趋势也没有季节性，Holt-Winters平滑就变成了简单指数平滑或单（参数）指数平滑：

$$L_t = \alpha X_t + (1 - \alpha)L_{t-1} \quad (2.2)$$

容易证明，公式 (2.2) 等价于

$$L_t = \alpha X_t + \alpha(1 - \alpha)X_{t-1} + \cdots + \alpha(1 - \alpha)^{t-2}X_2 + \alpha(1 - \alpha)^{t-1}X_1$$

也等价于

$$L_t = \sum_{i=0}^{\infty} \alpha(1 - \alpha)^i X_{t-i} = \alpha X_t + \alpha(1 - \alpha)X_{t-1} + \alpha(1 - \alpha)^2 X_{t-2} + \cdots \quad (2.3)$$

由于公式 (2.3) 中的权重呈指数级快速递减，这种平滑被称为*指数平滑*或*指数加权移动平均*。

第二种是乘法Holt-Winters平滑，其平滑方程为

$$L_t = \alpha(X_t / S_{t-p}) + (1 - \alpha)(L_{t-1} + B_{t-1})$$
$$B_t = \beta(L_t - L_{t-1}) + (1 - \beta)B_{t-1}$$
$$S_t = \gamma(X_t / L_t) + (1 - \gamma)S_{t-p}$$

此时，Holt-Winters $h$ 步预测函数为

$$\hat{X}_{t+h|t} = (L_t + h B_t) S_{t+h-p(k+1)}$$

乘法Holt-Winters平滑的特殊情况也可以讨论。例如，如果一个时间序列有季节性但没有趋势，那么乘法Holt-Winters平简化为以下形式：

$$L_t = \alpha(X_t/S_{t-p}) + (1-\alpha)L_{t-1}$$
$$S_t = \gamma(X_t/L_t) + (1-\gamma)S_{t-p}$$

关于Holt-Winters平滑方法的更多信息，可以在Hyndman和Athanasopoulos (2018) 以及Ord等人 (2017) 中找到。在下一小节中，作为一个案例研究，我们将考虑分解一个现实生活中的时间序列。

### 2.4.3 示例

示例 2.6（示例 1.6 续）从示例 1.6 中我们清楚地看到，1992年至2017年的中国季度GDP既有增长趋势也有季节性。现在我们使用Python函数 `seasonal_decompose` 对其进行分解。加法分解结果图和乘法分解结果图分别如图 2.21 和 2.22 所示。通过比较图 2.21 底部面板所示的加法分解残差时间图与图 2.22 底部面板所示的乘法分解残差时间图，以及图 2.23 所示的两个残差序列滞后图，结果表明乘法分解比加法分解稍好。然而，从图 2.24 中我们观察到，乘法分解残差序列的自相关图不像平稳时间序列的自相关图。换句话说，中国季度GDP序列中应该存在某种尚未揭示的结构。因此，与示例 2.5 不同，这里的两个分解结果都不令人满意。

现在我们转向使用加法Holt-Winters平滑方法来平滑和预测中国季度GDP序列。平滑结果图如图 2.25 所示。我们看到图 2.25 第三面板所示的斜率图与图 2.21 和 2.22 第二面板所示的趋势图明显不同。此外，图 2.25 底部面板所示的季节性成分时间序列图显示出周期性变化。通过观察图 2.26 所示的中国季度GDP Holt-Winters平滑残差的时间序列图、图 2.27 所示的残差滞后图以及图 2.28 所示的残差ACF图，我们可以说中国季度GDP序列中的趋势和季节性成分已被完全移除，残差序列看起来像一个平稳时间序列。此外，在ACF图中，我们看到滞后12的ACF值

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_71_0.png)

图 2.21 1992年至2017年中国季度GDP的加法分解

pyTSA_GDPChinaDecomposition

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_71_1.png)

图 2.22 1992年至2017年中国季度GDP的乘法分解

pyTSA_GDPChinaDecomposition

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_72_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_72_1.png)

**图 2.23** 中国季度GDP（1992–2017）分解残差的滞后图

显著不为零，这表明残差序列应具有季节性相关（这个术语是传统的，或许应称为周期性相关）。现在我们能够预测中国季度GDP的未来值，并获得2018年的样本外预测值：

202178.3, 222846.7, 234333.5, 254601.4

分别对应2018年的第一季度、第二季度、第三季度和第四季度。另一方面，2018年四个季度的中国实际GDP分别为

198783.1, 220178.0, 231937.7, 253598.6

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_73_0.png)

图 2.24 中国季度GDP（1992–2017）乘法分解残差的ACF图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_73_1.png)

图 2.25 中国季度GDP的Holt-Winters平滑结果图

数据可从中国国家统计局网站获取：http://www.stats.gov.cn/。将预测值与实际值进行比较可知，就本例而言，加法Holt-Winters平滑的样本外预测结果是令人满意的。一般来说，Holt-Winters平滑方法非常适合宏观经济数据。此外，图 2.29 展示了中国季度GDP序列与其Holt-Winters样本外和样本内预测的比较。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_74_0.png)

图 2.26 中国季度GDP Holt-Winters平滑残差的时间图

![](img/img/42fc0f5c9898c62e117bd3b08f6a4da3_74_1.png)

图 2.27 中国季度GDP Holt-Winters平滑残差的滞后图

最后，我们对中国季度GDP Holt-Winters平滑的残差序列进行Ljung-Box检验。我们发现，对于滞后 *m* ≤ 20，所有 *p* 值都非常小。这表明残差序列具有季节性和/或自相关性，这正是我们将在第3章和第4章讨论的主题。

以下是示例 2.6 的Python代码：

```python
>>> import pandas as pd
```

## 2.4 时间序列分解与平滑

```python
>>> import numpy as np
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_csv(dtpath +
                   'gdpquarterlychina1992.1-2017.4.csv',header=0)
>>> dates = pd.date_range(start='1992',periods=len(x),freq='Q')
>>> x.index=dates
>>> x=pd.Series(x['GDP'])
>>> from statsmodels.tsa.seasonal import seasonal_decompose
>>> xdeca=seasonal_decompose(x, model='additive')
>>> xdecm=seasonal_decompose(x, model='multiplicative')
>>> import matplotlib.pyplot as plt
>>> xdeca.plot(); plt.show()
>>> xdecm.plot(); plt.show()
>>> from pandas.plotting import lag_plot
>>> fig = plt.figure()
>>> lag_plot(xdeca.resid, ax=fig.add_subplot(211))
>>> plt.title('Additive Decomposition')
>>> lag_plot(xdecm.resid, ax=fig.add_subplot(212))
>>> plt.title('Multiplicative Decomposition')
>>> plt.show()
>>> xdecmResid=xdecm.resid
>>> xdecmResid=xdecmResid.dropna()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(xdecmResid, both=False, lag=20)
>>> plt.show()
>>> from statsmodels.tsa.holtwinters import ExponentialSmoothing
>>> xhwfit=ExponentialSmoothing(x,trend='add',seasonal='add',
    seasonal_periods=4).fit(method='L-BFGS-B')
>>> ax1=plt.subplot(411);x.plot();plt.setp(ax1.get_xticklabels(),
        visible=False); plt.ylabel('GDP')
>>> ax2=plt.subplot(412,sharex=ax1);xhwfit.level.plot();plt.setp
        (ax2.get_xticklabels(),visible=False); plt.ylabel('Level')
>>> ax3=plt.subplot(413,sharex=ax1);xhwfit.slope.plot();plt.setp
        (ax3.get_xticklabels(),visible=False); plt.ylabel('Slope')
# 现在 "slope" 已被移除，改用 "trend"。
>>> ax4=plt.subplot(414, sharex=ax1); xhwfit.season.plot();
        plt.ylabel('Season')
>>> plt.show()
>>> xhwfit.resid.plot(); plt.show()
>>> lag_plot( xhwfit.resid); plt.show()
>>> acf_pacf_fig(xhwfit.resid, both=False, lag=20)
>>> plt.show()
>>> y=xhwfit.forecast(4)  #样本外预测
>>> y
2018-03-31    202178.288835
2018-06-30    222846.650597
2018-09-30    234333.458081
2018-12-31    254601.425695
Freq: Q-DEC, dtype: float64
>>> z=xhwfit.predict(start='1992-03-31',end='2018-12-31')
#样本内预测与样本外预测
>>> z=pd.DataFrame(z,columns=['Predict'])
>>> zx=z.join(x)
>>> Predict,=plt.plot(zx['Predict'],marker='.',label='Predict')
>>> GDP,=plt.plot(zx['GDP'], linewidth=1.0, label='GDP')
>>> plt.title('Chinese Quarterly GDP and Predict')
>>> plt.legend(handles=[Predict, GDP]); plt.show()
>>> from statsmodels.tsa.stattools import acf
>>> r,q,p=acf(xhwfit.resid,qstat=True, nlags=20)
>>> p
array([2.09574355e-03, 6.72877624e-03, 7.87531414e-04, 1.30115533e-04,
       1.58990371e-04, 1.35621751e-04, 5.24844206e-06, 9.11896120e-06,
       1.05247148e-06, 6.89591301e-07, 1.42558449e-06, 5.86893273e-12,
       5.61549021e-12, 1.44169367e-11, 2.39456667e-11, 4.62614486e-13,
       9.99850424e-13, 2.82861168e-13, 1.07451681e-15, 2.64968588e-15])
```

还有其他分解方法，如SEATS、STL、X11等。读者可以在Dagum和Bianconcini (2016)以及Hyndman和Athanasopoulos (2018)中找到它们。还有其他平滑方法，如核平滑、局部多项式拟合、平滑样条方法等。读者可以参考Ghosh (2018)、Fan和Yao (2003)以及Chacón和Duong (2018)。

## 习题

- 2.1 检验第2.3节中未检验的合成时间序列。
- 2.2 编写并运行图2.12的Python代码。
- 2.3 对示例2.5中的澳大利亚就业总人数进行乘法分解，然后解释分解残差的性质。
- 2.4 编写并运行图2.19和图2.20的Python代码（提示：使用函数`rolling().mean()`）。
- 2.5 在Python包`statsmodels`中找到绘制季度季节图的命令，然后绘制示例2.6数据集的季节图，并对图形给出你的评论。
- 2.6 使用乘法Holt-Winters平滑方法分析数据集“gdpquarterlychina1992.1-2017.4.csv”，并将你的结果与示例2.6中的结果进行比较。
- 2.7 文件夹“Ptsa-data”中的时间序列数据“AustraliaUnemployedTotalPersons”来自澳大利亚统计局。对其进行探索性数据分析。
- 2.8 对于解释经济统计数据（如失业数据或GDP数据），识别季节性成分的存在并将其移除非常重要，以消除季节性影响对原始时间序列的影响并揭示真实趋势。这个过程称为*季节性调整*，如果从原始时间序列数据中移除了季节性成分，则得到的值称为*经季节性调整的时间序列*。使用`seasonal_decompose`函数，对时间序列数据“gdpquarterlychina1992.1-2017.4.csv”进行季节性调整，并描述经季节性调整的序列与趋势成分之间有何不同。
- **2.9** 通过互联网，下载2018年7月1日至今的每日比特币收盘价。然后使用第1章和第2章介绍的方法对下载的数据集进行探索性时间序列数据分析。

## 第3章 平稳时间序列模型

本章首先介绍后移算子，它被广泛用于简化模型，以及差分，这是使非平稳时间序列平稳化的一种方法。然后我们介绍一个关于平稳性的统计检验——KPSS平稳性检验。第三，我们定义MA、AR和ARMA模型，并讨论它们的性质，包括可逆性、因果性等。我们还将ARMA模型与ARMA过程区分开来。

## 3.1 后移算子、差分与平稳性检验

### 3.1.1 后移算子

后移（或滞后）算子类似于数学中的矩阵，但作用于时间序列$\{X_t\}$。用$B$表示后移，我们定义后移算子为

$$B X_t = X_{t-1}$$

即，$B$作用于$\{X_t\}$时具有将数据向后移动一步的效果。通常，我们定义

$$B^n X_t = B^{n-1}(B X_t) = X_{t-n}$$

对于任意整数$n \geq 1$，且$B^0 X_t = X_t$。$B$本身的运算性质类似于矩阵的性质。例如，对于任意实数$\alpha$和$\beta$，以及任意时间序列$\{X_t\}$和$\{Y_t\}$，我们有

$$B(\alpha X_t \pm \beta Y_t) = B(\alpha X_t) \pm B(\beta Y_t) = \alpha X_{t-1} \pm \beta Y_{t-1}$$

以及

$$(1 - B)^n X_t = \sum_{i=0}^n (-1)^i \frac{n!}{i!(n-i)!} B^i X_t = \sum_{i=0}^n (-1)^i \frac{n!}{i!(n-i)!} X_{t-i}$$

使用后移算子$B$，随机游走可以写成$(1 - B)X_t = W_t$，其中$W_t \sim \text{WN}(0, \sigma^2)$。在接下来的章节中，我们将看到后移算子被广泛用于简化模型表达。

### 3.1.2 差分与平稳性

在示例1.9中，我们已经看到，对于非平稳时间序列，通过计算连续时间序列值之间的差分，我们可以使其平稳化。这种使非平稳时间序列平稳化的方法称为*差分*。它有助于稳定时间序列的均值和方差，从而消除（或减少）趋势和季节性。我们正式给出以下定义。

**定义 3.1** 使用后移算子$B$，(1) $d$阶差分（或$d$阶差分）定义为

$$\nabla^1 X_t = \nabla X_t = (1 - B)X_t = X_t - X_{t-1}, \quad \nabla^d X_t = (1 - B)^d X_t$$

它也称为$d$阶差分算子。(2) 滞后$k$差分定义为

$$\nabla_1 X_t = \nabla X_t = (1 - B)X_t = X_t - X_{t-1}, \quad \nabla_k X_t = (1 - B^k)X_t = X_t - X_{t-k}$$

(3) 如果(2)中的滞后$k$是季节数（或时间序列的周期），则滞后$k$差分称为季节性差分。

请注意关于此定义的以下几点说明：

- 我们进行差分是为了使非平稳时间序列平稳化。
- 如果一个时间序列具有趋势但没有季节性，为了使其平稳化，只需使用$d$阶差分。
- 如果一个时间序列具有季节性，我们应该首先进行季节性差分，然后考虑是否需要$d$阶差分。这是因为季节性差分后的序列有时会是平稳的。
- $\nabla^d \neq \nabla_d$，除非$d = 1$。

请注意，通过差分使时间序列平稳化是拟合ARIMA模型过程的重要组成部分，这将在接下来的章节中讨论。通过差分使非平稳时间序列平稳化的例子将在下一小节中给出。

### 3.1.3 KPSS 平稳性检验

平稳性检验一直是时间序列分析中的一个重要问题。在实践中，我们只能使用时间序列数据集来检验时间序列的平稳性。在前两章中，我们通过观察时间序列图和相关图来判断一个时间序列是否平稳。如果一个时间序列有明显的趋势或季节性，那么它显然是非平稳的。对于非平稳的时间序列，我们会尽一切努力消除其趋势和/或季节性，以便进一步分析。然而，困难在于如何检验一个既无明显趋势也无清晰季节性的时间序列是否平稳。Kwiatkowski, Phillips, Schmidt, and Shin (KPSS, 1992) 提出了一种检验原假设的方法，即一个可观测的时间序列是（水平）平稳的或趋势平稳的（围绕一个确定性趋势平稳）。该时间序列可以首先表示为确定性趋势、随机游走和平稳误差之和，该检验是针对随机游走方差为零的假设进行的拉格朗日乘数检验。关于 KPSS 平稳性检验的更多细节将在第 9 章讨论。对于 KPSS 检验的应用，在模块 `statsmodels.tsa.stattools` 中，有一个测试函数 `kpss`，它就是 KPSS 平稳性检验，其中参数 `regression='c'` 表示该函数检验的是没有明显趋势和清晰季节性的时间序列的平稳性。

示例 3.1（南半球温度波动数据序列）文件夹 Ptsadata 中的数据集 “Southtemperature” 是南半球的月度温度波动序列（1850年1月–2007年12月），这些数据提取自东英吉利大学气候研究单元维护的数据库。该数据集从左到右读取。为了使其属于 `pandas` 中的 `Series` 类，我们使用 `pd.concat` 函数连接其中的每一行。由于它有 158 行，我们使用 `for` 循环来完成此连接。温度数据的时间序列图如图 3.1 所示，我们看到它有趋势但没有季节性。因此，我们对该序列进行一阶差分，然后绘制差分后温度序列的时间序列图，如图 3.2 所示，该图显示没有趋势（趋势已被消除）。我们继续绘制一阶差分温度数据的 ACF，如图 3.3 所示，我们观察到对于任何 $k \geq 2$，滞后 $k$ 处的 ACF 值几乎为零。时间序列图和 ACF 图都表明差分后的温度序列应该是平稳的。现在我们进一步使用 KPSS 平稳性检验来检验差分后温度序列的平稳性。检验结果显示，检验统计量的 $p$ 值大于 0.1，这为差分后的温度序列是平稳的提供了有力的证据。总之，尽管原始温度序列是非平稳的，但一阶差分后的温度序列是平稳的。此示例的 Python 代码如下。

```
>>> import numpy as np
>>> import pandas as pd
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_82_0.png)

图 3.1 南半球温度数据的时间序列图

pyTSA_TemperatureSH

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_82_1.png)

图 3.2 南半球一阶差分温度数据的时间图

pyTSA_TemperatureSH

```
>>> tem=pd.read_csv(dtapath +'Southtemperature.txt',
                    header=None,sep='\s+')
# now read_table is deprecated, use read_csv instead.
>>> temts=pd.concat([tem.loc[0],tem.loc[1]],ignore_index='true')
>>> for i in range(2,158):
        temts=pd.concat([temts,tem.loc[i]],ignore_index='true')
>>> type(temts)
<class 'pandas.core.series.Series'>
>>> dates = pd.date_range('1850', periods= len(temts), freq='M')
>>> temts.index=dates
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_83_0.png)

图 3.3 南半球一阶差分温度数据的 ACF 图

```
>>> import matplotlib.pyplot as plt
>>> temts.plot(); plt.show()
>>> dt=temts.diff(1)  # the first differencing
>>> dt=dt.dropna()
>>> dt.plot(); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(dt, both=False, lag=48)
>>> plt.show()
>>> from statsmodels.tsa.stattools import kpss
>>> kpss(dt,regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.026191175282707216, 0.1, 56,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
```

示例 3.2（中国季度 GDP）我们在前面的章节中讨论了 1992 年至 2017 年的中国季度 GDP 序列。从图 1.7 中，我们看到该时间序列既有趋势又有季节性。由于它是季度数据，季节数自然为 4。现在我们对其进行滞后 4 的季节性差分，并绘制季节性差分后序列的时间序列图，如图 3.4 所示。从图 3.4 中，我们观察到季度 GDP 序列中的季节性已被移除。此外，季节性差分后的序列意外地揭示了 2009 年前后 GDP 值急剧下降的事实。由于季节性的影响，这一事实无法从图 1.7 所示的原始时间序列图中看出。众所周知，2008 年发生在美国的次贷抵押贷款危机引发了全球经济危机。与其他经济体一样，中国经济在 2009 年前后也受到了全球经济危机的影响。季节性差分后序列的时间序列图很好地展示了这一重大事件。遗憾的是，季节性差分后的序列仍然是非平稳的。我们继续对季节性差分后的序列进行一阶差分，得到季节性和一阶差分后的序列。从其时间序列图（如图 3.5 所示）中，我们看到原始序列或季节性差分后序列中的趋势已被消除，得到的序列看起来是平稳的。从其 ACF 图（如图 3.6 所示）中，我们观察到滞后 4、12 和 16 以及 5、7 和 19 处的 ACF 值显著不为零。这表明得到的序列中存在自相关和季节性相关。换句话说，时间序列的相关性无法通过差分消除。最后，KPSS 检验结果验证了季节性和一阶差分后的序列是平稳的。以下是此示例的 Python 代码。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_84_0.png)

图 3.4 中国季度 GDP 季节性差分后的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_84_1.png)

图 3.5 中国季度 GDP 季节性和一阶差分后的时间图

```
>>> import pandas as pd
>>> import numpy as np
>>> from PythonTsa.datadir import getdtpath
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_85_0.png)

图 3.6 中国季度 GDP 季节性和一阶差分后的 ACF 图

```
>>> dtapath=getdtpath()
>>> x=pd.read_csv(dtapath +
    'gdpquarterlychina1992.1-2017.4.csv',header=0)
>>> dates = pd.date_range(start='1992',periods=len(x),freq='Q')
>>> x.index=dates; x=pd.Series(x['GDP'])
>>> dx=x.diff(4)  # seasonal differencing
>>> dx=dx.dropna()
>>> import matplotlib.pyplot as plt
>>> dx.plot(marker='o',ms=3) # ms means marker size
>>> plt.show()
>>> dldx=dx.diff(1)
>>> dldx=dldx.dropna()
>>> dldx.plot(marker='o',ms=3); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(dldx, both=True, lag=44)
>>> plt.show()
>>> from statsmodels.tsa.stattools import kpss
>>> kpss(dldx, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.10664288385692093, 0.1, 3,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
```

示例 3.3（澳大利亚月度抗糖尿病药物销售额）文件夹 Ptsadata 中的数据集 “AntidiabeticDrugSales” 是 1991 年 7 月至 2008 年 6 月澳大利亚的月度抗糖尿病药物销售额。它来自澳大利亚医疗保险。这里我们使用符号 $a10$ 来表示它。为了稳定序列 $a10$ 的方差函数，我们对 $a10$ 取对数，得到 $a10$ 的对数序列（$loga10$）。比较图 3.8 与图 3.7，我们可以发现 $loga10$ 的滚动标准差线几乎是水平的，而 $a10$ 的滚动标准差线是

## 3.1 后移算子、差分与平稳性检验

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_86_0.png)

图 3.7 澳大利亚抗糖尿病药物销售的时间序列图与滚动标准差

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_86_1.png)

图 3.8 澳大利亚抗糖尿病药物销售对数序列的时间序列图与滚动标准差

上升。这表明对数变换确实稳定了序列 *a10* 的方差，尽管 *loga10* 仍然具有趋势和季节性。现在我们对 *loga10* 进行滞后12期的季节性差分，得到结果序列 *dloga10*。其时间序列图如图3.9所示，看起来平稳性良好。KPSS检验进一步证实了其平稳性。请注意，对于具有趋势和季节性的序列 *loga10*，滞后12期的季节性差分同时移除了其中的季节性和趋势。不再需要一阶差分。以下是本例的代码。

```
>>> import pandas as pd
>>> import numpy as np
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> a10=pd.read_csv(dtpath + \n        'AntidiabeticDrugSales.csv',header=None)
>>> dates=pd.date_range(start='1991-07',periods=len(a10),freq='M')
>>> a10.index=dates; a10=pd.Series(a10[0])
>>> import matplotlib.pyplot as plt
>>> rolma10=pd.Series.rolling(a10, window=36, center=True).mean()
>>> rolstda10=pd.Series.rolling(a10, window=36, center=True).std()
>>> from pandas.plotting import register_matplotlib_converters
>>> register_matplotlib_converters()
# explicitly register matplotlib converters.
>>> import matplotlib.pyplot as plt
>>> plt.plot(a10, label='a10')
>>> plt.plot(rolma10, label='a10 roll mean', linestyle='--')
>>> plt.plot(rolstda10, label='a10 roll std', linestyle=':')
>>> plt.legend(); plt.show()
>>> loga10=np.log(a10)
>>> rolmloga10=pd.Series.rolling(loga10,window=36,center=True).mean()
>>> rolstdloga10=pd.Series.rolling(loga10,window=36,center=True).std()
>>> plt.plot(loga10, label='loga10')
>>> plt.plot(rolmloga10, label='loga10 roll mean', linestyle='--')
>>> plt.plot(rolstdloga10, label='loga10 roll std', linestyle=':')
>>> plt.legend(); plt.show()
>>> dloga10=loga10.diff(12)
>>> dloga10=dloga10.dropna()
>>> dloga10.plot(); plt.show()
>>> from statsmodels.tsa.stattools import kpss
>>> kpss(dloga10, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.1634206184632204, 0.1, 7,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_87_0.png)

图 3.9 澳大利亚抗糖尿病药物销售对数序列的季节性差分

## 3.2 移动平均模型

自20世纪20年代以来，人们提出了许多用于时间序列数据统计建模的模型，其中由Slutsky（1927）首次引入的移动平均模型是最早被研究的模型之一。

### 3.2.1 移动平均模型的定义

我们首先定义移动平均模型，然后给出一些解释。

**定义 3.2** (1) 以下方程称为 $q$ 阶移动平均模型，记为 MA($q$)：

$$X_t = \mu + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \theta_2 \varepsilon_{t-2} + \cdots + \theta_q \varepsilon_{t-q} \quad (3.1)$$

其中 $\{\varepsilon_t\} \sim \text{WN}(0, \sigma_\varepsilon^2)$，即 $\{\varepsilon_t\}$ 是一个白噪声序列，$\mu, \theta_1, \cdots, \theta_q$ 是实值参数（系数），且 $\theta_q \neq 0$。(2) 如果一个时间序列 $\{X_t\}$ 是平稳的，并且满足如(3.1)所示的方程，那么我们称其为一个 MA($q$) 过程。

请注意关于此定义的以下几点说明：

- 为简便起见，我们通常假设截距（常数项）$\mu = 0$；否则，我们可以考虑 $\{X_t - \mu\}$。
- 我们区分 MA 模型的概念与 MA 过程的概念。
- 有时方程(3.1)中的 $\varepsilon_t$ 被称为*新息项*或*冲击项*。
- 由方程(3.1)或 MA($q$) 模型生成的序列 $\{X_t\}$ 显然总是平稳的。

此外，使用后移算子 $B$，MA($q$) 模型可以重写为

$$X_t = \theta(B)\varepsilon_t$$

其中 $\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$ 是 MA 多项式。

**定义 3.3** 如果一个模型生成的时间序列 $\{X_t\}$ 是平稳的，那么我们称该模型是平稳的。

请注意，此定义不仅适用于 MA 模型，也适用于任何可以生成时间序列的模型。据此，MA($q$) 模型总是平稳的。这是 MA($q$) 模型的一个重要性质。

*示例 3.4（一个 MA(2) 模型）* 给定一个 MA(2) 模型如下

$$X_t = \varepsilon_t + 0.6\varepsilon_{t-1} - 0.3\varepsilon_{t-2}$$

其中 $\varepsilon_t \sim \text{iidN}(0,1)$，从该 MA(2) 模型中模拟一个大小（长度）为500的样本，然后绘制其时间序列图、ACF 和 PACF 图。Python 函数 `arma_generate_sample` 可以生成这个时间序列样本。图3.10是时间序列图，它既没有趋势也没有季节性，看起来非常平稳。图3.11是模拟样本的 ACF 和 PACF 图。从中我们观察到，在滞后2之后，除了滞后11处，几乎所有的 ACF 值都为零，而滞后3、4、6和12处的 PACF 值似乎都不为零。此外，从图3.12所示的滞后图中，我们可以发现滞后1的自相关为正，滞后2的自相关为负。与此相反，图3.13所示的滞后图强烈地可视化了滞后3和4处的零自相关。本例的Python代码如下。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_89_0.png)

图 3.10 示例3.4中模拟的MA(2)样本的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_89_1.png)

图 3.11 示例3.4中模拟的MA(2)样本的ACF和PACF图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_90_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_90_1.png)

图 3.12 示例3.4中模拟的MA(2)样本的滞后1和2图

```
>>> import numpy as np
>>> import pandas as pd
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> ma=np.array([1, 0.6,-0.3])
>>> np.random.seed(123457)
>>> x= arma_generate_sample(ar=[1], ma=ma, nsample=500)
# ar=[1] means no ar part in the model
>>> type(x)
<class 'numpy.ndarray'>  # x is not a series
>>> x=pd.Series(x)
>>> type(x)
<class 'pandas.core.series.Series'>  # now x is a series
>>> import matplotlib.pyplot as plt
>>> x.plot(); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(x, both=True, lag=20)
>>> plt.show()
>>> from pandas.plotting import lag_plot
>>> fig = plt.figure()
>>> lag_plot(x, lag=1, ax=fig.add_subplot(211))
>>> lag_plot(x, lag=2, ax=fig.add_subplot(212))
>>> plt.show()
>>> fig = plt.figure()
>>> lag_plot(x, lag=3, ax=fig.add_subplot(211))
>>> lag_plot(x, lag=4, ax=fig.add_subplot(212))
>>> plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_91_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_91_1.png)

图 3.13 示例3.4中模拟的MA(2)样本的滞后3和4图

### 3.2.2 移动平均模型的性质

我们首先给出关于 ACF 和 PACF 性质的一个定义：

**定义 3.4** (1) 如果存在 $h$ 使得 ACF $\rho_h \neq 0$ 且对于所有 $k > h$，$\rho_k = 0$，那么我们说 ACF 在滞后 $h$ 之后截尾。类似地，如果存在 $h$ 使得 PACF $\phi_{hh} \neq 0$ 且对于所有 $k > h$，$\phi_{kk} = 0$，那么我们说 PACF 在滞后 $h$ 之后截尾。(2) 如果对于任意 $n > 0$，存在 $m \geq n$ 使得 ACF $\rho_m \neq 0$（PACF $\phi_{mm} \neq 0$），那么我们说 ACF（PACF）拖尾。

现在我们转向移动平均模型的性质。除了3.2.1节中提到的平稳性外，移动平均模型还具有以下性质。设 $\{X_t\}$ 为 MA($q$) 模型。那么我们有

(1) $\mathrm{E}(X_t) = \mu$。
(2) $\gamma_0 = \mathrm{Var}(X_t) = (1 + \theta_1^2 + \cdots + \theta_q^2)\sigma_\epsilon^2$。
(3) 自协方差函数

$$\gamma_k = \mathrm{Cov}(X_t, X_{t+k}) = \begin{cases} 0, & \text{if } k > q, \ \sigma_\epsilon^2 \sum_{i=0}^{q-k} \theta_i \theta_{i+k}, & \text{if } 0 \leq k \leq q \end{cases}$$
其中 $\theta_0 = 1$。

(4) 自相关函数

$$\rho_k = \mathrm{Corr}(X_t, X_{t+k}) = \begin{cases} 1, & \text{if } k = 0, \ 0, & \text{if } k > q, \ \sum_{i=0}^{q-k} \theta_i \theta_{i+k} / \sum_{i=0}^q \theta_i^2, & \text{if } 0 < k \leq q. \end{cases}$$

上述性质证实了所有移动平均模型都是平稳的。请注意，对于所有 $k > q$，$\rho_k = 0$，即 MA($q$) 模型的 ACF 在滞后 $q$ 之后截尾，这对于构建 MA 模型非常有帮助。

*示例 3.5（MA(1) 模型的性质）* 设 $X_t = \varepsilon_t + \theta_1 \varepsilon_{t-1}$。那么我们有自相关函数（ACF）

$$\rho_k = \mathrm{Corr}(X_t, X_{t+k}) = \begin{cases} 1, & \text{if } k = 0, \ 0, & \text{if } k > 1, \ \theta_1 / (1 + \theta_1^2), & \text{if } k = 1. \end{cases}$$

MA(1) 模型在滞后2处的偏自相关（PACF）为

$$\phi_{22} = \frac{-\theta_1^2}{1 + \theta_1^2 + \theta_1^4}.$$

事实上，现在 $\rho_1 = \theta_1/(1 + \theta_1^2)$，$\rho_2 = 0$，并且根据例 2.1，我们有

$$\phi_{22} = \frac{\rho_2 - \rho_1^2}{1 - \rho_1^2} = \frac{-\rho_1^2}{1 - \rho_1^2} = \frac{-\theta_1^2}{1 + \theta_1^2 + \theta_1^4}.$$

一般地，我们有

$$\phi_{kk} = \frac{(-1)^{k+1}\theta_1^k(1 - \theta_1^2)}{1 - \theta_1^{2(k+1)}} = \frac{(-1)^{k+1}\theta_1^k}{1 + \theta_1^2 + \theta_1^4 + \cdots + \theta_1^{2k}}. \quad (3.2)$$

证明留给读者作为练习。

### 3.2.3 可逆性

考虑两个 MA(1) 模型：(1) $X_t = \varepsilon_t + \theta\varepsilon_{t-1}$ 和 (2) $Y_t = \varepsilon_t + \theta^{-1}\varepsilon_{t-1}$。根据例 3.5，很容易看出它们具有相同的自相关函数。因此存在一个问题：如果使用样本 ACF 来估计系数或选择这两个模型，哪一个更可取？此外，我们知道新息序列 $\{\varepsilon_t\}$ 是不可观测的。因此，我们希望使用数据 $\{X_t\}$ 或 $\{Y_t\}$ 来表示新息序列，以便估计它们。

我们将模型 (1) 重写为对所有 $t$ 成立的 $\varepsilon_t = X_t - \theta\varepsilon_{t-1}$。那么我们有

$$\varepsilon_t = X_t - \theta\varepsilon_{t-1} = X_t - \theta(X_{t-1} - \theta\varepsilon_{t-2}) = X_t - \theta X_{t-1} + \theta^2\varepsilon_{t-2}$$

我们可以继续这种代换，并且当且仅当 $|\theta| < 1$ 时，我们得到

$$\varepsilon_t = X_t + (-\theta)X_{t-1} + (-\theta)^2X_{t-2} + (-\theta)^3X_{t-3} + \cdots$$

类似地，模型 (2) 可以形式化地重写为

$$\varepsilon_t = Y_t + \left(-\frac{1}{\theta}\right)Y_{t-1} + \left(-\frac{1}{\theta}\right)^2Y_{t-2} + \left(-\frac{1}{\theta}\right)^3Y_{t-3} + \cdots$$

但如果 $|\theta| < 1$，这个级数是发散的。因此，如果 $|\theta| < 1$，我们自然选择模型 (1) 而放弃模型 (2)。此时，模型 (1) 被称为是可逆的，因为新息项 $\varepsilon_t$ 可以由数据 $\{X_t\}$ 逆向表示。注意模型 (1) 的 MA 多项式是 $1 + \theta z$，其根为 $z = -1/\theta$。因此，根的绝对值 $|z| > 1$ 当且仅当系数的绝对值 $|\theta| < 1$。

一般地，我们定义时间序列的可逆性如下。

**定义 3.5** (1) 如果存在系数 $\pi_j$ 使得

$$\varepsilon_t = X_t + \pi_1 X_{t-1} + \pi_2 X_{t-2} + \pi_3 X_{t-3} + \cdots = \sum_{j=0}^{\infty} \pi_j X_{t-j}, \quad \sum_{j=0}^{\infty} |\pi_j| < \infty$$

其中 $\pi_0 = 1$，则称时间序列 $\{X_t\}$ 是可逆的。此时，我们说时间序列 $\{X_t\}$ 具有 $AR(\infty)$ 表示。(2) 如果一个模型生成的时间序列是可逆的，则称该模型是可逆的。

从现在起，任何得到的 MA 模型都要求是可逆的。为了判断一个 MA 模型是否可逆，可以使用以下定理。

**定理 3.1 (可逆性定理)** *由方程 (3.1) 定义的 $MA(q)$ 模型是可逆的，当且仅当其 MA 多项式 $\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$ 的根的模大于 1 或位于复平面上的单位圆外。*

请注意以下几点说明：

- 根据代数基本定理（参见，例如 Waerden 2003），一个 $q$ 次多项式在复数域中有 $q$ 个根，并且如果它有复根，则它们必须是共轭复数。
- 利用二次多项式 $\theta(z) = 1 + \theta_1 z + \theta_2 z^2$ 的根与系数之间的关系，可以证明该多项式的两个根的模都大于 1 当且仅当
$$\begin{cases} |\theta_2| < 1, \ \theta_2 + \theta_1 > -1, \ \theta_2 - \theta_1 > -1. \end{cases}$$
因此，我们可以方便地使用系数的三个不等式来判断一个 MA(2) 模型是否可逆。
- 也可以证明，给定一个自相关函数，存在唯一的可逆 MA 过程，其自相关函数就是给定的那个。
- 可以证明，对于 MA($q$) 模型，定义 3.5 中的系数 $\{\pi_j\}$ 满足 $\pi_0 = 1$ 且
$$\pi_j = -\sum_{k=1}^{j} \theta_k' \pi_{j-k}, \quad j \ge 1 \text{ 其中 } \theta_k' = \theta_k \text{ 如果 } k \le q \text{ 且 } \theta_k' = 0 \text{ 如果 } k > q.$$
- 方程 (3.2) 表明，可逆 MA(1) 模型的偏自相关函数以指数速率衰减但拖尾（即始终非零）。一般的可逆 MA($q$) 模型的偏自相关函数也是如此。

## 3.2 移动平均模型

例 3.6 (可逆性)

(1) 给定两个 MA 模型

$X_t = \varepsilon_t - 2\varepsilon_{t-1} + 0.6\varepsilon_{t-2} - \varepsilon_{t-3} + \varepsilon_{t-4} + 2\varepsilon_{t-5}$

$X_t = \varepsilon_t - 0.2\varepsilon_{t-1} + 0.6\varepsilon_{t-2} - 0.1\varepsilon_{t-3} + 0.1\varepsilon_{t-4} + 0.2\varepsilon_{t-5}$

其中哪一个是可逆的？两个 MA 模型都是 5 阶的，因此它们对应的 MA 多项式是 5 次的。众所周知，对于一般的 $q \geq 5$ 次多项式，没有封闭形式的根表达式。我们必须找到它们的数值解。幸运的是，Python 提供了求解多项式方程的命令。使用 Python，我们得到模型 (a) 对应 MA 多项式的一个根：$0.6293124+0.11862764j$，其绝对值（模）为 $0.64039567 < 1$。因此模型 (a) 不是可逆的。注意在 Python 中虚数单位用 $j$ 表示而不是 $i$。对于模型 (b)，其对应 MA 多项式的所有根的绝对值都大于 1。所以模型 (b) 是可逆的。

(2) 考虑 MA(2) 模型：

$X_t = \varepsilon_t - \frac{2}{3}\varepsilon_{t-1} + \frac{4}{9}\varepsilon_{t-2}$

其中 $\theta_1 = -2/3, \theta_2 = 4/9$。我们有

$\begin{cases} |\theta_2| = \frac{4}{9} < 1, \ \theta_2 + \theta_1 = \frac{4}{9} - \frac{2}{3} = -\frac{2}{9} > -1, \ \theta_2 - \theta_1 = \frac{4}{9} + \frac{2}{3} = \frac{10}{9} > -1. \end{cases}$

因此，模型 (c) 是可逆的。此外，我们可以使用 Python 函数 `arma2ar` 来估计定义 3.5 中的系数 $\pi_j$。我们得到

$\varepsilon_t = X_t + 0.6667X_{t-1} + 0.0000X_{t-2} - 0.2963X_{t-3} + \cdots$

此示例的代码如下。

```
>>> import numpy as np
>>> p1=[2, 1, -1, 0.6, -2, 1]    # MA model (a)
>>> r1=np.roots(p1)
>>> r1
array([-1.44125189+0.j        , -0.15868646+0.9059506j ,
       -0.15868646-0.9059506j ,  0.6293124 +0.11862764j,
        0.6293124 -0.11862764j])
>>> abs(r1)
array([1.44125189, 0.91974337, 0.91974337, 0.64039567, 0.64039567])
>>> p2=[0.2, 0.1, -0.1, 0.6, -0.2, 1]    # MA model (b)
>>> r2=np.roots(p2)
>>> r2
array([-1.97706234+0.j        ,  0.9495042 +0.98246025j,
       0.9495042 -0.98246025j, -0.21097303+1.14465167j,
       -0.21097303-1.14465167j])
>>> abs(r2)
array([1.97706234, 1.36630391, 1.36630391, 1.16393173, 1.16393173])
>>> from statsmodels.tsa.arima_process import arma2ar
>>> arma2ar(ar=[1], ma=[1, -2/3, 4/9], lags=16)
array([ 1.        ,  0.66666667,  0.        , -0.2962963 ,
       -0.19753086,  0.        ,  0.0877915 ,  0.05852766,
        0.        , -0.02601229, -0.01734153,  0.        ,
        0.00770735,  0.00513823,  0.        , -0.00228366])
# ar=[1] means no ar part in the model
```

## 3.3 自回归模型

自回归 (AR) 模型最早由 Yule 提出，他在 Yule (1927) 中使用 AR 模型来拟合太阳黑子数序列。它是时间序列分析中的基本模型之一。

### 3.3.1 自回归模型的定义

我们首先给出 AR 模型的定义，然后进行一些解释。

**定义 3.6** (1) 以下方程称为 $p$ 阶自回归模型，记为 AR($p$)：

$$X_t = \varphi_0 + \varphi_1 X_{t-1} + \varphi_2 X_{t-2} + \cdots + \varphi_p X_{t-p} + \varepsilon_t \quad (3.3)$$

其中 $\{\varepsilon_t\} \sim \text{WN}(0, \sigma_\varepsilon^2)$，如果 $s < t$ 则 $\text{E}(X_s \varepsilon_t) = 0$，并且 $\varphi_0, \varphi_1, \cdots, \varphi_p$ 是实值参数（系数），其中 $\varphi_p \neq 0$。(2) 如果一个时间序列 $\{X_t\}$ 是平稳的并且满足如 (3.3) 这样的方程，则我们称其为 AR($p$) 过程。

请注意关于此定义的以下几点说明：

- 为简单起见，我们通常假设截距（常数项）$\varphi_0 = 0$；否则，我们可以考虑 $\{X_t - \mu\}$，其中 $\mu = \varphi_0 / (1 - \varphi_1 - \cdots - \varphi_p)$。
- 我们区分 AR 模型的概念和 AR 过程的概念。AR 模型可能是平稳的也可能不是，而 AR 过程必须是平稳的。
- $\text{E}(X_s \varepsilon_t) = 0 (s < t)$ 意味着过去的 $X_s$ 与当前时刻 $t$ 的 $\varepsilon_t$ 无关。

### 3.3.2 杜宾-莱文森递归算法

在第2.1节中，我们介绍了偏自相关函数（PACF）的概念，并使用Python绘制了PACF图。实际上，定义这个概念还有其他方法。假设 $\{X_t\}$ 是一个均值为零的平稳时间序列。可以证明，对于给定的滞后阶数 $k \geq 1$，偏自相关系数 $\phi_{kk}$ 恰好是AR(k)模型（即 $X_t$ 对 $\{X_{t-k:t-1}\}$ 的回归）中的最后一个系数：

$$X_t = \phi_{k1}X_{t-1} + \phi_{k2}X_{t-2} + \cdots + \phi_{kk}X_{t-k} + \varepsilon_{kt}$$

对于 $1 \le j \le k$，将此方程乘以 $X_{t-j}$，取期望，并除以 $\gamma_0$，我们得到（注意 $\rho_n = \rho_{-n}$）

$$\rho_j = \phi_{k1}\rho_{j-1} + \phi_{k2}\rho_{j-2} + \cdots + \phi_{kk}\rho_{j-k} \quad (3.4)$$

如果已知 $\{\rho_{1:k}\}$，那么我们可以求解这些方程得到 $\phi_{kk}$。

此外，Durbin (1960) 和 Levinson (1947) 提出了一种求解方程组 (3.4) 的方法（现在称为杜宾-莱文森递归算法）。他们证明方程组 (3.4) 可以按如下方式递归求解：

$$\phi_{kk} = \frac{\rho_k - \sum_{j=1}^{k-1} \phi_{k-1,j}\rho_{k-j}}{1 - \sum_{j=1}^{k-1} \phi_{k-1,j}\rho_j}, \quad \phi_{11} = \rho_1$$

其中 $k > 1$，且对于 $1 \le j \le k - 1$，$\phi_{kj} = \phi_{k-1,j} - \phi_{kk}\phi_{k-1,k-j}$。例如，$\phi_{22} = (\rho_2 - \rho_1^2)/(1 - \rho_1^2)$，$\phi_{21} = \phi_{11}(1 - \phi_{22})$，以及

$$\phi_{33} = \frac{\rho_3 - \phi_{21}\rho_2 - \phi_{22}\rho_1}{1 - \phi_{21}\rho_1 - \phi_{22}\rho_2}.$$

因此，给定样本自相关函数（ACF），即 $\rho_k$ 的估计值，我们可以得到 $\phi_{kk}$ 的估计值 $\hat{\phi}_{kk}$。

### 3.3.3 自回归模型的性质

从AR(p)模型，即方程 (3.3) 可以看出，它与多元线性回归模型形式相同。然而，它是用自身的过去值来解释当前值。给定过去值

$$\{X_{(t-p):(t-1)}\} = \{x_{(t-p):(t-1)}\}$$

我们有

$$\mathbf{E}(X_t | X_{(t-p):(t-1)}) = \varphi_0 + \varphi_1 x_{t-1} + \varphi_2 x_{t-2} + \cdots + \varphi_p x_{t-p}$$

这表明，在给定过去值的情况下，该方程的右侧是 $X_t$ 的一个良好估计。此外

$$\text{Var}(X_t | X_{(t-p):(t-1)}) = \text{Var}(\varepsilon_t) = \sigma_\varepsilon^2$$

现在我们假设AR(p)模型，即方程 (3.3)，是平稳的；那么我们有

- (1) 模型均值 $\mathbf{E}(X_t) = \mu = \varphi_0 / (1 - \varphi_1 - \cdots - \varphi_p)$。因此，模型均值 $\mu = 0$ 当且仅当 $\varphi_0 = 0$。
- (2) 如果均值为零或 $\varphi_0 = 0$（下面的 (3) 和 (4) 有相同的假设），注意 $\mathbf{E}(X_t \varepsilon_t) = \sigma_\varepsilon^2$，我们将方程 (3.3) 乘以 $X_t$，取期望，然后得到

$$\text{Var}(X_t) = \gamma_0 = \varphi_1 \gamma_1 + \varphi_2 \gamma_2 + \cdots + \varphi_p \gamma_p + \sigma_\varepsilon^2$$

进一步

$$\gamma_0 = \sigma_\varepsilon^2 / (1 - \varphi_1 \rho_1 - \varphi_2 \rho_2 - \cdots - \varphi_p \rho_p).$$

- (3) 对于所有 $k > p$，偏自相关系数 $\phi_{kk} = 0$，即AR(p)模型的PACF在滞后阶数 $p$ 之后截尾，这对于识别AR模型非常有帮助。事实上，此时 $X_t$ 对 $\{X_{t-k+1:t-1}\}$ 的预测或回归是

$$\hat{X}_t = \varphi_1 X_{t-1} + \cdots + \varphi_{k-1} X_{t-k+1}$$

因此，$X_t - \hat{X}_t = \varepsilon_t$。此外，$X_{t-k} - \hat{X}_{t-k}$ 是 $\{X_{t-k:t-1}\}$ 的函数，而 $\varepsilon_t$ 与 $\{X_{t-k:t-1}\}$ 中的每一个都不相关。因此

$$\text{Cov}(X_{t-k} - \hat{X}_{t-k}, X_t - \hat{X}_t) = \text{Cov}(X_{t-k} - \hat{X}_{t-k}, \varepsilon_t) = 0.$$

根据定义2.1，$\phi_{kk} = 0$。

- (4) 我们将方程 (3.3) 乘以 $X_{t-k}$，取期望，除以 $\gamma_0$，然后得到自相关系数之间的递归关系：

对于 $k \geq 1$，$\rho_k = \varphi_1 \rho_{k-1} + \varphi_2 \rho_{k-2} + \cdots + \varphi_p \rho_{k-p} \quad (3.5)$

对于方程 (3.5)，令 $k = 1, 2, \cdots, p$。那么我们得到一组差分方程，这被称为 *尤尔-沃克方程*。如果已知ACF $\{\rho_{1:p}\}$，那么我们可以求解尤尔-沃克方程以获得 $\{\varphi_{1:p}\}$ 的估计值，其解被称为 *尤尔-沃克估计量*。

- (5) 由于模型现在是平稳的AR($p$)模型，自然满足 $X_t = \varphi_1 X_{t-1} + \varphi_2 X_{t-2} + \cdots + \varphi_p X_{t-p} + \varepsilon_t$。因此 $\phi_{pp} = \varphi_p$。如果AR($p$)模型进一步是高斯的，并且给定一个大小为 $T$ 的样本，那么 (a) 当 $T \to \infty$ 时，$\hat{\phi}_{pp} \to \varphi_p$；(b) 根据Quenouille (1949)，对于 $k > p$，$\sqrt{T} \hat{\phi}_{kk}$ 渐近服从标准正态（高斯）分布 $N(0, 1)$，或者 $\hat{\phi}_{kk}$ 渐近服从 $N(0, 1/T)$ 分布。

*例3.8（平稳AR(2)模型的ACF和PACF）* 在方程 (3.5) 中令 $p = 2$，我们有 $\rho_k = \varphi_1 \rho_{k-1} + \varphi_2 \rho_{k-2}$。(1) 令 $k = 1$ 得到 $\rho_1 = \varphi_1 \rho_0 + \varphi_2 \rho_{-1}$。已知 $\rho_{-1} = \rho_1$ 且 $\rho_0 = 1$，使得 $\rho_1 = \varphi_1 + \varphi_2 \rho_1$。因此 $\rho_1 = \varphi_1 / (1 - \varphi_2)$。(2) 令 $k = 2$ 得到

$$\rho_2 = \varphi_1 \rho_1 + \varphi_2 \rho_0 = \frac{\varphi_1^2 + \varphi_2 - \varphi_2^2}{1 - \varphi_2}.$$

在方程 (3.4) 中令 $k = 1$，我们有 $\rho_1 = \phi_{11} \rho_0$。所以 $\phi_{11} = \rho_1 = \varphi_1 / (1 - \varphi_2)$。在方程 (3.4) 中令 $k = 2$，我们有

$$\begin{cases} \rho_1 = \phi_{21} \rho_0 + \phi_{22} \rho_1 \\ \rho_2 = \phi_{21} \rho_1 + \phi_{22} \rho_0 \end{cases}$$

根据线性代数中的克莱姆法则，我们得到

$$\phi_{22} = \frac{\begin{vmatrix} \rho_0 & \rho_1 \\ \rho_1 & \rho_2 \end{vmatrix}}{\begin{vmatrix} \rho_0 & \rho_1 \\ \rho_1 & \rho_0 \end{vmatrix}} = \frac{\rho_2 - \rho_1^2}{1 - \rho_1^2}$$

因此

$$\phi_{22} = \frac{\frac{\varphi_1^2 + \varphi_2 - \varphi_2^2}{1 - \varphi_2} - \left(\frac{\varphi_1}{1 - \varphi_2}\right)^2}{1 - \left(\frac{\varphi_1}{1 - \varphi_2}\right)^2} = \frac{(1 - \varphi_2)(\varphi_1^2 + \varphi_2 - \varphi_2^2) - \varphi_1^2}{(1 - \varphi_2)^2 - \varphi_1^2} = \varphi_2$$

与MA模型的定义类似，有时方程 (3.3) 中的 $\varepsilon_t$ 被称为新息或冲击项。

此外，使用后移算子 $B$，$AR(p)$ 模型可以重写为

$$\varphi(B)X_t = \varepsilon_t$$

其中 $\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$ 被称为（对应的）AR多项式。此外，在Python包 |StatsModels| 中，$\varphi(B)$ 被称为AR滞后多项式。

例3.7（一个AR(2)模型）给定一个AR(2)模型如下

$$X_t = 0.8X_{t-1} - 0.3X_{t-2} + \varepsilon_t$$

其中 $\varepsilon_t \sim iidN(0,1)$，从该AR(2)模型模拟一个大小（长度）为500的样本，然后对模拟的时间序列数据进行一些分析。使用Python函数 `arma_generate_sample`，我们可以得到这个时间序列样本。其时间序列图如图3.14所示，既没有趋势也没有季节性，看起来是平稳的。其ACF和PACF图如图3.15所示。从中我们观察到，滞后3之后PACF值几乎为零，但滞后11处的ACF值仍然非零。此外，从图3.16所示的滞后图来看，似乎可以看到样本序列中存在滞后11的正自相关。

如果给定一个AR(2)模型如下

$$X_t = 0.8X_{t-1} - 1.3X_{t-2} + \varepsilon_t$$

那么它是非平稳的。这个检验留给读者作为练习。以下是本例的Python代码。

```python
>>> import numpy as np
>>> import pandas as pd
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> ar=np.array([1, -0.8, 0.3])
>>> np.random.seed(123457)
>>> x= arma_generate_sample(ar=ar, ma=[1], nsample=500)
# ma=[1] means no ma part in the model
>>> x=pd.Series(x)
>>> import matplotlib.pyplot as plt
>>> x.plot(); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(x, both=True, lag=20)
>>> plt.show()
>>> from pandas.plotting import lag_plot
>>> lag_plot(x, lag=11);plt.show()
```

图3.14 例3.7中模拟的AR(2)样本的时间序列图

图3.15 例3.7中模拟的AR(2)样本的ACF和PACF图

图3.16 例3.7中模拟的AR(2)样本的滞后11图

### 3.3.4 AR模型的平稳性与因果性

考虑AR(1)模型：

$$X_t = \varphi X_{t-1} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2) \qquad (3.6)$$

当$|\varphi| < 1$时，令$X_{1t} = \sum_{j=0}^\infty \varphi^j \varepsilon_{t-j}$；当$|\varphi| > 1$时，令$X_{2t} = -\sum_{j=1}^\infty \varphi^{-j} \varepsilon_{t+j}$。容易证明$\{X_{1t}\}$和$\{X_{2t}\}$都是平稳的，并且都满足方程(3.6)。也就是说，两者都是方程(3.6)的平稳解。这就引出了一个问题：两者中哪一个更可取？显然，$\{X_{2t}\}$依赖于不可观测的$\{\varepsilon_t\}$的未来值，因此是不自然的。所以我们选择$\{X_{1t}\}$而放弃$\{X_{2t}\}$。换句话说，我们要求方程(3.6)中的系数$\varphi$的绝对值小于1。此时，称AR(1)模型是**因果的**，其因果表达式为$X_t = \sum_{j=0}^\infty \varphi^j \varepsilon_{t-j}$。一般地，因果性的定义如下。

**定义 3.7** (1) 如果存在系数$\psi_j$使得
$$X_t = \sum_{j=0}^\infty \psi_j \varepsilon_{t-j}, \quad \sum_{j=0}^\infty |\psi_j| < \infty$$
其中$\psi_0 = 1$，$\{\varepsilon_t\} \sim \text{WN}(0, \sigma_\varepsilon^2)$，则称时间序列$\{X_t\}$是**因果的**。此时，我们说时间序列$\{X_t\}$具有MA($\infty$)表示。(2) 如果一个模型生成的时间序列是因果的，则称该模型是因果的。

因果性意味着时间序列$\{X_t\}$是由从过去到时刻$t$的白噪声（或新息）引起的。此外，时间序列$\{X_{2t}\}$是一个平稳但非因果的例子。为了确定一个AR模型是否是因果的，类似于MA模型的可逆性，我们有以下定理。

**定理 3.2 (因果性定理)** *由方程(3.3)定义的AR模型是因果的，当且仅当其AR多项式$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$的根的模大于1，或位于复平面的单位圆外。*

注意以下几点说明：

- 根据Brockwell和Davis (2016)第75页关于存在性和唯一性的论述，由方程(3.3)定义的AR模型是平稳的，当且仅当其AR多项式$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p \neq 0$对于所有$|z| = 1$成立，或者AR多项式的所有根都不在单位圆上。因此，对于由方程(3.3)定义的AR模型，其平稳性条件弱于其因果性条件。
- 因果时间序列必然是平稳的。因此，满足因果条件的AR模型自然是平稳的。但平稳的AR模型不一定是因果的。
- 如果由方程(3.3)生成的时间序列$\{X_t\}$不是来自遥远的过去，即
$$t \in T = \{\cdots, -n, \cdots, -1, 0, 1, \cdots, n, \cdots\}$$
而是从一个初始值$X_0$开始，那么它可能是非平稳的，更不用说因果性了。例如，$X_t = 0.2X_{t-1} + \varepsilon_t$，初始值$X_0 \equiv 0$是非平稳的。证明留给读者作为练习。
- 根据二次多项式$\varphi(z) = 1 - \varphi_1 z - \varphi_2 z^2$的根与系数的关系，可以证明该多项式的两个根的模都大于1，当且仅当
$$\begin{cases} |\varphi_2| < 1, \ \varphi_2 + \varphi_1 < 1, \ \varphi_2 - \varphi_1 < 1. \end{cases}$$
因此，我们可以方便地使用这三个不等式来判断一个AR(2)模型是否是因果的。
- 可以证明，对于由方程(3.3)定义的AR($p$)模型，定义3.7中的系数$\{\psi_j\}$满足$\psi_0=1$且
$$\psi_j = \sum_{k=1}^{j} \varphi'_k \psi_{j-k}, j \ge 1 \text{ 其中 } \varphi'_k = \varphi_k \text{ 若 } k \le p \text{ 且 } \varphi'_k = 0 \text{ 若 } k > p.$$
关于因果性定理及上述说明，可参考例如Brockwell和Davis (2016)第74–75页，Fan和Yao (2003)第31–32页，以及Shumway和Stoffer (2017)第87页和第495页。

**例 3.9 (因果性)** 我们有两个AR模型：
$$X_t = 0.2X_{t-1} + 0.6X_{t-2} - 0.1X_{t-3} + 0.1X_{t-4} + 0.2X_{t-5} + \varepsilon_t \quad (i)$$
$$X_t = 0.2X_{t-1} - 0.6X_{t-2} - 0.1X_{t-3} + 0.1X_{t-4} + 0.2X_{t-5} + \varepsilon_t \quad (ii)$$
模型(i)对应的AR多项式为
$$\varphi(z) = 1 - 0.2z - 0.6z^2 + 0.1z^3 - 0.1z^4 - 0.2z^5$$
它有一个根$z = 1$（称为单位根）。因此模型(i)是非平稳的，更不用说因果性了。模型(i)的时间序列图如图3.17所示，表现出明显的非平稳性。模型(ii)对应的AR多项式为
$$\varphi(z) = 1 - 0.2z + 0.6z^2 + 0.1z^3 - 0.1z^4 - 0.2z^5$$

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_104_0.png)

**图 3.17** 例3.9中非因果AR(5)模型的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_104_1.png)

**图 3.18** 例3.9中因果AR(5)模型的时间序列图

它的所有根的模都大于1。因此模型(ii)是因果的，其时间序列图如图3.18所示，看起来非常平稳。本例的Python代码如下。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> p1=[-0.2, -0.1, 0.1, -0.6, -0.2, 1]   # AR model (i)
>>> r1=np.roots(p1)
>>> r1
array([1.44333302, 1.44333302, 1.54923912, 1.54923912, 1.])
>>> p2=[-0.2, -0.1, 0.1, 0.6, -0.2, 1]    # AR model (ii)
>>> r2=np.roots(p2)
>>> r2
array([-1.27880602+1.13255338j, -1.27880602-1.13255338j,
       1.5769574 +0.j         ,  0.24032732+1.01430874j,
       0.24032732-1.01430874j])
>>> abs(r2)
array([1.70822188, 1.70822188, 1.5769574 , 1.04239121, 1.04239121])
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> ar1=np.array([1, -0.2, -0.6, 0.1, -0.1, -0.2])
>>> np.random.seed(123457)
>>> x1= arma_generate_sample(ar=ar1, ma=[1], nsample=500)
>>> x1=pd.Series(x1)
>>> x1.plot(); plt.show()
>>> ar2=np.array([1, -0.2, 0.6, 0.1, -0.1, -0.2])
>>> np.random.seed(123457)
>>> x2= arma_generate_sample(ar=ar2, ma=[1], nsample=500)
>>> x2=pd.Series(x2)
>>> x2.plot(); plt.show()
```

**例 3.10 (MA(∞)表示)** 给定AR(2)模型
$$X_t = 0.8X_{t-1} - 0.3X_{t-2} + \varepsilon_t$$
其中$\varphi_1 = 0.8, \varphi_2 = -0.3$。因此
$$\begin{cases} |\varphi_2| = 0.3 < 1, \ \varphi_2 + \varphi_1 = 0.5 < 1, \ \varphi_2 - \varphi_1 = -1.1 < 1. \end{cases}$$
该AR(2)模型是因果的。其MA(∞)表示可以通过Python函数`arma2ma`得到：
$$X_t = \varepsilon_1 + 0.800\varepsilon_2 + 0.340\varepsilon_3 + 0.032\varepsilon_4 - 0.076\varepsilon_5 + \cdots$$

```python
>>> from statsmodels.tsa.arima_process import arma2ma
>>> arma2ma(ar=[1, -0.8, 0.3], ma=[1], lags=15)
array([ 1.00000000e+00,  8.00000000e-01,  3.40000000e-01,
       3.20000000e-02, -7.64000000e-02, -7.07200000e-02,
      -3.36560000e-02, -5.70880000e-03,  5.52976000e-03,
       6.13644800e-03,  3.25023040e-03,  7.59249920e-04,
      -3.67669184e-04, -5.21910323e-04, -3.07227503e-04])
```

## 3.4 自回归移动平均模型

本节我们介绍一类重要的时间序列模型，称为自回归移动平均（ARMA）模型。从名称可以想象，ARMA模型是由AR和MA模型组合而成的。如果我们只使用AR模型或MA模型来拟合一个时间序列，有时不得不面对一个很长的AR或MA模型，以捕捉该时间序列的复杂结构。另一方面，我们希望用一个简约的模型来拟合数据。这就是我们将AR和MA模型结合起来形成一个新的、简约模型的原因。

### 3.4.1 定义

现在我们给出ARMA模型的定义如下。

**定义 3.8** (1) 以下方程称为阶为$(p, q)$的自回归移动平均模型，记为ARMA$(p, q)$：
$$X_t = \varphi_0 + \varphi_1 X_{t-1} + \cdots + \varphi_p X_{t-p} + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \cdots + \theta_q \varepsilon_{t-q} \quad (3.7)$$
其中$\{\varepsilon_t\} \sim \text{WN}(0, \sigma_\varepsilon^2)$，若$s < t$则$\text{E}(X_s \varepsilon_t) = 0$，且$\{\varphi_k\}$和$\{\theta_k\}$是实值参数（系数），满足$\varphi_p \neq 0$和$\theta_q \neq 0$。(2) 如果一个时间序列$\{X_t\}$是平稳的并满足形如(3.7)的方程，则称其为ARMA$(p, q)$过程。

我们通常假设截距（常数项）$\varphi_0 = 0$。使用后移算子$B$，ARMA$(p, q)$模型可以重写为
$$\varphi(B)X_t = \theta(B)\varepsilon_t$$
其中$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$是AR多项式，$\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$是MA多项式。我们总是假设$\varphi(z)$和$\theta(z)$没有公因子。此外，$\varphi(B)X_t = \varepsilon_t$和$X_t = \theta(B)\varepsilon_t$分别称为ARMA$(p, q)$模型的*AR部分*和*MA部分*。当然，AR模型和MA模型都是ARMA模型的两个特例：AR$(p)$=ARMA$(p, 0)$和MA$(q)$= ARMA$(0, q)$。

**例 3.11 (一个ARMA(2,2)模型)** 考虑以下ARMA(2,2)模型：
$$X_t = 0.8X_{t-1} - 0.6X_{t-2} + \varepsilon_t + 0.7\varepsilon_{t-1} + 0.4\varepsilon_{t-2}$$
我们可以用Python模拟它。其时间序列图如图3.19所示，看起来是平稳的。此外，其ACF和PACF图如图3.20所示。ACF和PACF似乎都呈现拖尾，即对于滞后$k \geq 3$，许多ACF和PACF值仍然非零。本例的Python代码如下。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_107_0.png)

图 3.19 示例 3.11 中 ARMA(2,2) 模型的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_107_1.png)

图 3.20 示例 3.11 中 ARMA(2,2) 模型的 ACF 和 PACF 图

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> ar=np.array([1, -0.8, 0.6])
>>> ma=np.array([1, 0.7, 0.4])
>>> np.random.seed(123457)
>>> x= arma_generate_sample(ar=ar, ma=ma, nsample=500)
>>> x=pd.Series(x)
>>> x.plot(); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(x, both=True, lag=50)
>>> plt.show()
```

### 3.4.2 ARMA 模型的性质

关于平稳性、可逆性和因果性，以下定理不难理解。

> **定理 3.3** (1) *ARMA(p, q)* 是平稳的，当且仅当其 *AR* 部分是平稳的。(2) *ARMA(p, q)* 是可逆的，当且仅当其 *MA* 部分是可逆的。(3) *ARMA(p, q)* 是因果的，当且仅当其 *AR* 部分是因果的。

对于 $AR(\infty)$ 表示中的系数 $\{\pi_j\}$ 和 $MA(\infty)$ 表示中的系数 $\{\psi_j\}$，容易证明以下命题。

- 如果由 (3.7) 定义的 *ARMA(p, q)* 模型是可逆的，那么其 $AR(\infty)$ 表示为

$$\varepsilon_t = \sum_{j=0}^{\infty} \pi_j X_{t-j} = (\sum_{j=0}^{\infty} \pi_j B^j)X_t$$

其中 $\pi_0 = 1$，且对于 $j \geq 1$

$$\pi_j = -\sum_{k=1}^{j} \theta_k \pi_{j-k} - \varphi_j \quad \text{其中 } \theta_k = 0 \text{ 当 } k > q, \varphi_j = 0 \text{ 当 } j > p.$$

- 如果由 (3.7) 定义的 *ARMA(p, q)* 模型是因果的，那么其 $MA(\infty)$ 表示为

$$X_t = \sum_{j=0}^{\infty} \psi_j \varepsilon_{t-j} = (\sum_{j=0}^{\infty} \psi_j B^j)\varepsilon_t$$

其中 $\psi_0 = 1$，且对于 $j \geq 1$

$$\psi_j = \sum_{k=1}^{j} \varphi_k \psi_{j-k} + \theta_j \quad \text{其中 } \varphi_k = 0 \text{ 当 } k > p, \theta_j = 0 \text{ 当 } j > q.$$

如果一个 ARMA(p, q) 模型 (3.7) 是因果的，且 $\{\varepsilon_t\} \sim iid(0, \sigma_\varepsilon^2)$，对于每个自然数 $h$，记 $r(h) = (r_1, ..., r_h)$ 和 $\rho(h) = (\rho_1, ..., \rho_h)$，那么 $r(h)$ 渐近服从正态分布 $N(\rho(h), n^{-1} W)$，其中 $n$ 是样本量，$W$ 是协方差矩阵。这是 ARMA 模型样本 ACF 的一个重要大样本性质。详情可参见 Anderson 和 Walker (1964) 以及 Brockwell 和 Davis (1991)。

## 示例 3.12 (ARMA 模型的因果性与可逆性)

(1) 给定一个 ARMA(2, 2) 模型：

$$X_t = 0.8X_{t-1} - 0.6X_{t-2} + \varepsilon_t + 0.7\varepsilon_{t-1} + 0.4\varepsilon_{t-2}$$

其中 $\varphi_1 = 0.8$, $\varphi_2 = -0.6$ 且 $\theta_1 = 0.7$, $\theta_2 = 0.4$；它是因果的，因为

$$|\varphi_2| = 0.6 < 1, \quad \varphi_2 + \varphi_1 = -0.6 + 0.8 = 0.2 < 1, \quad \varphi_2 - \varphi_1 = -0.6 - 0.8 = -1.4 < 1$$

它也是可逆的，因为

$$|\theta_2| = 0.4 < 1, \quad \theta_2 + \theta_1 = 0.4 + 0.7 = 1.1 > -1, \quad \theta_2 - \theta_1 = 0.4 - 0.7 = -0.3 > -1$$

因此它同时具有 MA(∞) 表示和 AR(∞) 表示。此外，其 MA(∞) 表示为

$$X_t = \varepsilon_t + 1.5000\varepsilon_{t-1} + 1.0000\varepsilon_{t-2} - 0.1000\varepsilon_{t-3} - 0.6800\varepsilon_{t-4} + ...$$

其 AR(∞) 表示为

$$\varepsilon_t = X_t - 1.5000X_{t-1} + 1.2500X_{t-2} - 0.2750X_{t-3} - 0.3075X_{t-4} + ...$$

相应的 Python 代码如下。

```python
>>> from statsmodels.tsa.arima_process import arma2ma
>>> arma2ma(ar=[1, -0.8, 0.6], ma=[1, 0.7, 0.4], lags=9)
array([ 1.    ,  1.5   ,  1.    , -0.1   , -0.68  ,
       -0.484 ,  0.0208,  0.30704,  0.233152])
>>> from statsmodels.tsa.arima_process import arma2ar
>>> arma2ar(ar=[1, -0.8, 0.6], ma=[1, 0.7, 0.4], lags=9)
array([ 1.    , -1.5   ,  1.25  , -0.275 , -0.3075,
        0.32525, -0.104675, -0.0568275,  0.08164925])
```

(2) 考虑以下 ARMA 模型：

$$X_t = 0.2X_{t-1} + 0.6X_{t-2} - 0.1X_{t-3} + 0.3X_{t-4} + \varepsilon_t + 0.4\varepsilon_{t-1} - 0.8\varepsilon_{t-2} + 0.9\varepsilon_{t-3} \qquad (a)$$

模型 (a) 是一个 ARMA(4,3) 模型。其 AR 多项式为

$$\varphi(z) = 1 - 0.2z - 0.6z^2 + 0.1z^3 - 0.3z^4$$

并且有一个根 $z = 1$。因此模型 (a) 既不是因果的也不是平稳的。另一方面，其 MA 多项式为

$$\theta(z) = 1 + 0.4z - 0.8z^2 + 0.9z^3$$

并且有一个根 $z = -0.70674545$ 在单位圆内。所以模型 (a) 不是可逆的。此外，我们可以使用 Python 函数直接检查 ARMA 模型是否平稳和/或可逆。以下是相应的 Python 代码。

```python
>>> import numpy as np
>>> import statsmodels.api as sm
>>> map=[0.9, -0.8, 0.4, 1]  # 模型 (a) 的 MA 多项式
>>> maroot=np.roots(map)
>>> maroot
array([ 0.79781717+0.96728461j,  0.79781717-0.96728461j,
       -0.70674545+0.j        ])
>>> ar=[1, -0.2, -0.6, 0.1, -0.3] # AR 多项式的系数
>>> ma=[1, 0.4, -0.8, 0.9]
>>> arma_process = sm.tsa.ArmaProcess(ar, ma)
>>> arma_process.isstationary    # 检查平稳性
True
# 错误！我们将向开发者报告此问题。
>>> arma_process.isinvertible    # 检查可逆性
False
>>> from PythonTsa.CheckStationarynInvertible
    import isstationary, isinvertible
>>> isstationary(arma_process)
False
>>> isinvertible(arma_process)
False
```

现在我们讨论 ARMA 模型的真实（理论）ACF 和 PACF 的行为。让我们从一个例子开始。

### 示例 3.13 (ARMA(1,1) 模型的 ACF)

考虑以下因果 ARMA(1,1) 模型：

$$X_t = \varphi X_{t-1} + \varepsilon_t + \theta \varepsilon_{t-1} \qquad (3.8)$$

将其乘以 $X_{t-k}$ 然后取期望，我们得到

$$\gamma_k = \varphi \gamma_{k-1} + \mathrm{E}(X_{t-k}\varepsilon_t) + \theta \mathrm{E}(X_{t-k}\varepsilon_{t-1}) \qquad (3.9)$$

对于 $k \ge 2$，方程 (3.9) 变为 $\gamma_k = \varphi \gamma_{k-1}$。由于 $\mathrm{E}(X_t \varepsilon_{t-1}) = (\varphi + \theta)\sigma_\varepsilon^2$ 且 $\gamma_{-k} = \gamma_k$，在方程 (3.9) 中令 $k = 0$ 得到

$$\gamma_0 = \varphi \gamma_1 + \sigma_\varepsilon^2 + \theta(\varphi + \theta)\sigma_\varepsilon^2$$

在方程 (3.9) 中令 $k = 1$ 得到

$$\gamma_1 = \varphi\gamma_0 + \theta\sigma_\varepsilon^2$$

解上述两个方程，我们有

$$\gamma_0 = \frac{1 + \theta^2 + 2\varphi\theta}{1 - \varphi^2}\sigma_\varepsilon^2$$

和

$$\gamma_1 = \frac{(\varphi + \theta)(1 + \varphi\theta)}{1 - \varphi^2}\sigma_\varepsilon^2.$$

此外，我们得到

$$\gamma_k = \varphi\gamma_{k-1} = \cdots = \varphi^{k-1}\gamma_1 = \frac{(\varphi + \theta)(1 + \varphi\theta)}{1 - \varphi^2}\sigma_\varepsilon^2\varphi^{k-1}, \quad k \geq 2$$

以及 ACF

$$\rho_k = \frac{\gamma_k}{\gamma_0} = \frac{(\varphi + \theta)(1 + \varphi\theta)}{1 + \theta^2 + 2\varphi\theta}\varphi^{k-1}, \quad k \geq 1.$$

通常，对于一个因果 ARMA($p, q$) 模型 $\varphi(B)X_t = \theta(B)\varepsilon_t$，容易得到 Yule-Walker 方程：

$$\rho_k - \varphi_1\rho_{k-1} - \varphi_2\rho_{k-2} - \cdots - \varphi_p\rho_{k-p} = 0, \quad k > q$$

可以证明该方程的通解为

$$\rho_k = c_1z_1^{-k} + \cdots + c_pz_p^{-k}$$

其中 $\{c_{1:p}\}$ 是常数（不全为零），$\{z_{1:p}\}$ 是 AR 多项式 $\varphi(z)$ 的根。注意到由于 ARMA($p, q$) 模型的因果性，$|z_i| > 1$，因此 $\rho_k$ 以指数速率衰减但拖尾。

对于 ARMA($p, q$) 模型的 PACF $\phi_{kk}$，根据 Durbin-Levinson 递归算法，使用上面求出的 $\rho_k$，我们可以计算出任意多个 $\phi_{kk}$ 的值。此外，因为一个可逆的 ARMA 模型具有 AR($\infty$) 表示，PACF $\phi_{kk}$ 将会拖尾。总之，我们得到表 3.1，关于一个因果且可逆的 ARMA 模型的 ACF 和 PACF 的行为，这在模型识别中很有用。

表 3.1 ARMA 模型的 ACF 和 PACF 的行为

| | MA($q$) | AR($p$) | ARMA($p, q$) ($p > 0, q > 0$) |
|---|---|---|---|
| ACF | 在滞后 $q$ 后截尾 | 拖尾 | 拖尾 |
| PACF | 拖尾 | 在滞后 $p$ 后截尾 | 拖尾 |

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_112_0.png)

图 3.21 示例 3.14 中 ARMA(2,2) 模型的真实 ACF 和 PACF 图

### 示例 3.14 (ARMA 模型真实 ACF 和 PACF 的拖尾)

给定一个 ARMA(2, 2) 模型：

$$X_t = 0.8X_{t-1} - 0.6X_{t-2} + \varepsilon_t + 0.7\varepsilon_{t-1} + 0.4\varepsilon_{t-2}$$

使用 Python 包 `PythonTsa` 中的函数 `Tacf_pacf_fig`，我们可以绘制出如图 3.21 所示的 ARMA(2, 2) 模型的真实（理论或模型）ACF 和 PACF 图。我们看到真实 ACF 和 PACF 都快速衰减到零。同时，对于滞后 $k \geq 3$，许多 ACF 和 PACF 值仍然非零，即真实 ACF 和 PACF 都拖尾。

```python
>>> import matplotlib.pyplot as plt
>>> ar=[1, -0.8, 0.6]
>>> ma=[1, 0.7, 0.4]
>>> from PythonTsa.True_acf import Tacf_pacf_fig
>>> Tacf_pacf_fig(ar,ma, both=True, lag=20)
>>> plt.show()
```

本章定义了 MA、AR 和 ARMA 模型，并详细阐述了它们的性质。现在我们准备好将 ARMA 模型拟合到时间序列了。

来自平稳过程的样本。下一章将讨论如何为平稳时间序列构建ARMA模型。

## 习题

**3.1** 选择一个你感兴趣的国家，并使用本章介绍的方法分析其季度GDP序列。

**3.2** 给定一个AR(2)模型如下
$$X_t = 0.8X_{t-1} - 1.3X_{t-2} + \varepsilon_t$$
其中 $\varepsilon_t \sim \text{iidN}(0,1)$，首先，从该AR(2)模型中模拟一个长度为100的样本，然后绘制其时间序列图。第三，求其AR多项式的根并判断其是否平稳。

**3.3** 证明对于AR模型，如果均值为零，则 $\text{E}(X_t \varepsilon_t) = \sigma_\varepsilon^2$。

**3.4** 假设 $X_t = \varphi_1 X_{t-1} + \varepsilon_t$ 是平稳的。证明 (1) $\gamma_0 = \text{Var}(X_t) = \sigma_\varepsilon^2 / (1 - \varphi_1^2)$；(2) $\gamma_k = \varphi_1^k \sigma_\varepsilon^2 / (1 - \varphi_1^2)$；(3) $\phi_{11} = \varphi_1$。

**3.5** 假设 $X_t = \varphi_1 X_{t-1} + \varphi_2 X_{t-2} + \varepsilon_t$ 是平稳的。证明
$$\gamma_0 = \text{Var}(X_t) = \frac{(1 - \varphi_2)\sigma_\varepsilon^2}{(1 + \varphi_2)[(1 - \varphi_2)^2 - \varphi_1^2]}.$$

**3.6** 令 $X_t = \varepsilon_t + \theta_1 \varepsilon_{t-1}$。证明对于 $k \ge 1$，我们有
$$\phi_{kk} = \frac{(-1)^{k+1} \theta_1^k (1 - \theta_1^2)}{1 - \theta_1^{2(k+1)}} = \frac{(-1)^{k+1} \theta_1^k}{1 + \theta_1^2 + \theta_1^4 + \cdots + \theta_1^{2k}}.$$

**3.7** 对于 $|\varphi| < 1$，令 $X_t = \sum_{j=0}^{\infty} \varphi^j \varepsilon_{t-j}$，$\varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2)$。证明 $\{X_t\}$ 是平稳的。

**3.8** 证明 $X_t = 0.2X_{t-1} + \varepsilon_t$ 在初始值 $X_0 \equiv 0$ 下是非平稳的。

**3.9** 对于一个因果ARMA($p, q$)模型 $\varphi(B)X_t = \theta(B)\varepsilon_t$，证明
$$\gamma(k) = \text{Cov}(X_{t+k}, X_t) = \sigma_\varepsilon^2 \sum_{j=0}^{\infty} \psi_j \psi_{j+k}$$
其中 $\{\psi_j\}$ 是MA($\infty$)表示中的系数。

**3.10** 判断以下哪些模型是因果的和/或可逆的：
- (1) $X_t = 1.8X_{t-1} + 0.8X_{t-2} + \varepsilon_t + 0.2\varepsilon_{t-1} - 0.6\varepsilon_{t-2}$。
- (2) $X_t = 0.8X_{t-1} - 0.8X_{t-2} + 0.4X_{t-3} + \varepsilon_t + 0.2\varepsilon_{t-1} - 0.6\varepsilon_{t-2} + 0.3\varepsilon_{t-3}$。
- (3) $X_t = 0.7X_{t-1} - 0.8X_{t-2} + 0.6X_{t-3} + \varepsilon_t - 0.2\varepsilon_{t-1} - 0.6\varepsilon_{t-2} + 0.3\varepsilon_{t-3}$。

**3.11** 给定三个ARMA模型
- (1) $X_t = \varepsilon_t + 0.2\varepsilon_{t-1} - 0.6\varepsilon_{t-2} - 0.3\varepsilon_{t-3}$。
- (2) $X_t = 0.7X_{t-1} - 0.8X_{t-2} + 0.6X_{t-3} + \varepsilon_t$。
- (3) $X_t = 0.7X_{t-1} - 0.8X_{t-2} + 0.6X_{t-3} + \varepsilon_t - 0.2\varepsilon_{t-1} - 0.6\varepsilon_{t-2} + 0.3\varepsilon_{t-3}$。

分别绘制它们的真实ACF和PACF图，然后观察ACF和PACF的行为。

## 第4章
### ARMA和ARIMA建模与预测

在本章中，给定一个来自ARMA过程的时间序列样本（数据），我们考虑如何构建一个能充分表征该过程的ARMA模型。我们还考虑如何将ARIMA模型拟合到具有趋势但无季节性的时间序列。我们介绍矩方法、（条件）最小二乘法以及最大似然法；详细阐述几种定阶方法以及如何使用Python及其扩展包来选择模型阶数；并估计模型。然后我们进行残差分析和模型诊断。最后，使用所得模型预测时间序列的未来值。

## 4.1 模型构建问题

为了构建ARMA模型，要求时间序列数据集是平稳的。因此，在估计ARMA模型之前，我们应该使用第3.1节中的程序检查时间序列数据是否平稳。

在第3章中，我们已经给出了ARMA模型的定义并详细阐述了其性质。现在我们知道方程(3.7)是ARMA(p, q)模型：

$$X_t = \varphi_0 + \varphi_1 X_{t-1} + \cdots + \varphi_p X_{t-p} + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \cdots + \theta_q \varepsilon_{t-q} \quad (4.1)$$

其中 $\{\varepsilon_t\} \sim \text{WN}(0, \sigma_\varepsilon^2)$，$\varphi_p \neq 0$，$\theta_q \neq 0$，且 $\varphi_0$ 是截距项（常数项）。ARMA(p, q)模型的另一种表达式是

$$\varphi(B)X_t = \varphi_0 + \theta(B)\varepsilon_t$$

其中 $\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$，$\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$。因此，需要估计的参数数量是 $p + q + 2$。此外，在实践中，阶数(p, q)也是未知的，需要确定。

选择ARMA模型阶数 $(p, q)$ 有两个重要步骤。一个是首先计算ACF和PACF，然后通过表3.1选择阶数$(p, q)$。另一个是使用一些信息准则，如AIC、BIC、HQIC等。我们将在第4.3节详细介绍这些方法。

如果 $X_t$ 没有季节性，并且通过差分，我们得到 $Y_t = \nabla^d X_t = (1 - B)^d X_t$ 是平稳的（有时我们需要先对原始序列进行变换），那么我们可以为 $Y_t$ 构建一个ARMA$(p, q)$模型如下：

$$\varphi(B)Y_t = \varphi_0 + \theta(B)\varepsilon_t.$$

用原始时间序列 $X_t$ 表示这个模型，我们有

$$\varphi(B)(1 - B)^d X_t = \varphi_0 + \theta(B)\varepsilon_t. \quad (4.2)$$

**定义 4.1** (1) 方程(4.2)中 $Y_t = (1 - B)^d X_t$ 是平稳的，称为ARIMA$(p, d, q)$模型。(2) 满足方程(4.2)的时间序列 $X_t$ 称为ARIMA$(p, d, q)$过程或遵循ARIMA$(p, d, q)$模型。

显然，只要 $d \geq 1$，ARIMA$(p, d, q)$过程就是非平稳的，而当 $d = 0$ 时，ARIMA$(p, d, q)$过程就变成了ARMA$(p, q)$过程。此外，请注意ARIMA代表“自回归积分滑动平均”，我们通过构建ARMA$(p, q)$模型来构建ARIMA$(p, d, q)$模型。

总之，将ARMA模型拟合到给定时间序列数据集（样本）有几个基本步骤：
- 绘制时间序列数据（时间图、ACF和PACF）并进行平稳性检验，以检查其是否平稳。对于非平稳数据，通过变换和/或差分使其平稳。一个通用的数据变换是Box-Cox变换：如果 $\lambda \neq 0$，$Y_t = \lambda^{-1}(X_t^\lambda - 1)$；否则 $Y_t = \log(X_t)$。后者最常用。
- 选择模型的阶数 $(p, q)$（即识别模型）。
- 估计参数。
- 诊断然后接受模型或考虑新模型。

## 4.2 估计方法

本节考虑在给定平稳时间序列样本 $\{X_{1:n}\}$ 时构建ARMA模型的几种常见参数估计方法。它们都有悠久的历史，但仍然充满活力。为简单起见，我们在本节中假设常数项 $\varphi_0 = 0$。否则，令 $Z_t = X_t - \mu$，其中 $\mu = \text{E}(X_t)$。那么方程(4.1)变为

$$Z_t = \varphi_1 Z_{t-1} + \cdots + \varphi_p Z_{t-p} + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \cdots + \theta_q \varepsilon_{t-q}$$

其中常数项为零或不存在常数项。此外，$\mu$ 可以用样本均值 $\sum_{t=1}^n X_t/n$ 估计，并且 $\varphi_0 = \mu(1 - \varphi_1 - \cdots - \varphi_p)$。因此，只要我们能得到 $\varphi_1, \cdots, \varphi_p$ 的估计，那么 $\varphi_0$ 的估计也就得到了。

### 4.2.1 新息算法

新息算法是一种递归算法，广泛应用于时间序列建模和预测。请注意，本小节讨论的算法适用于所有具有有限二阶矩的时间序列，无论它们是否平稳。

假设 $\{X_t\}$ 是一个均值为零且 $\mathrm{E}(X_t^2) < \infty, t \ge 1$ 的时间序列。记自协方差函数为 $\kappa(i, j) = \mathrm{E}(X_i X_j)$。令 $\hat{X}_1 = 0$ 且 $\hat{X}_j = \mathrm{E}(X_j | X_1, X_2, \cdots, X_{j-1}) (j \ge 2)$ 为一步线性预测器。进一步，令 $\nu_n = \mathrm{E}(X_{n+1} - \hat{X}_{n+1})^2, n \ge 0$，显然 $\nu_0 = \kappa(1, 1)$。一步预测误差 $\{X_n - \hat{X}_n\}$ 被称为*新息*。可以证明存在系数 $\theta_{nj}$，使得一步超前线性预测器可以递归计算：

$$\hat{X}_1 = 0, \text{ 且 } \hat{X}_{n+1} = \sum_{j=1}^n \theta_{nj} \left( X_{n+1-j} - \hat{X}_{n+1-j} \right) \text{ 对于 } n = 1, 2, \cdots$$

以下递归生成这些系数和均方误差 $\nu_n$（记住 $\nu_0 = \kappa(1, 1)$）的算法被称为*新息算法*：

$$\begin{cases} \theta_{n,n-k} = \nu_k^{-1} \left( \kappa(n+1, k+1) - \sum_{j=0}^{k-1} \theta_{k,k-j} \theta_{n,n-j} \nu_j \right), & 0 \le k < n \\ \nu_n = \kappa(n+1, n+1) - \sum_{j=0}^{n-1} \theta_{n,n-j}^2 \nu_j. \end{cases}$$

关于新息算法的说明如下：
- 这里有趣的是，可以证明新息 $\{X_n - \hat{X}_n\}$ 是一个不相关的时间序列。将原始序列 $\{X_t\}$ 转换为不相关序列 $\{X_n - \hat{X}_n\}$ 的过程称为*预白化*。
- h步超前预测器 $\hat{X}_n(h)$ 也可以通过以下公式计算

$$\hat{X}_n(h) = \sum_{j=h}^{n+h-1} \theta_{n+h-1, j} \left( X_{n+h-j} - \hat{X}_{n+h-j} \right) \text{ 对于 } n = 1, 2, \cdots$$

### 4.2.2 矩估计法

矩估计法由P. 切比雪夫于1887年和K. 皮尔逊于1894年提出。其核心思想是首先将总体（理论）矩表示为待估参数的函数。然后令这些表达式等于相应的样本矩，且此类方程的数量应与待估参数的数量相同。求解这些方程即可得到这些参数的*矩估计量（估计器）*。一般而言，矩估计量被视为初步估计，用作其他估计程序的起始值。

回顾第1.3节的定义1.7，给定来自平稳时间序列$\{X_t\}$的样本$\{X_t; 1 \le t \le n\}$，样本自协方差和自相关函数分别定义为

$$\hat{\gamma}_k = c_k = \frac{1}{n} \sum_{t=1}^{n-k} (X_{t+k} - \bar{X})(X_t - \bar{X}) \text{ 和 } \hat{\rho}_k = r_k = \frac{c_k}{c_0}$$

其中$\bar{X} = \sum_{t=1}^n X_t/n$是样本均值。$\bar{X}$和$\hat{\gamma}_k$都是样本矩，而$\hat{\rho}_k$是样本矩的函数。此外，$\bar{X}$、$\hat{\gamma}_k$和$\hat{\rho}_k$分别是时间序列均值、自协方差和自相关的矩估计量。具体来说，$\hat{\gamma}_0$是序列方差$\gamma_0 = \text{Var}(X_t)$的估计量。

在第3.3.3节中，对于AR($p$)模型，我们推导出了Yule-Walker方程：

$$\varphi_1 \rho_{k-1} + \varphi_2 \rho_{k-2} + \cdots + \varphi_p \rho_{k-p} = \rho_k, \quad 1 \le k \le p$$

以及

$$\sigma_{\epsilon}^2 = \gamma_0 (1 - \varphi_1 \rho_1 - \varphi_2 \rho_2 - \cdots - \varphi_p \rho_p).$$

将方程中的$\rho_k$替换为$\hat{\rho}_k = r_k$（$1 \le k \le p$），理论上可以求解Yule-Walker方程，得到$\{\varphi_{1:p}\}$的矩估计量$\{\hat{\varphi}_{1:p}\}$，这被称为*Yule-Walker估计量（估计器）*。用矩阵表示，Yule-Walker方程可以写为

$$\boldsymbol{\rho}\boldsymbol{\varphi} = \boldsymbol{\rho} \text{ 和 } \sigma_{\epsilon}^2 = \gamma_0(1 - \boldsymbol{\varphi}'\boldsymbol{\rho})$$

其中

$$\boldsymbol{\rho} = \begin{pmatrix} \rho_0 & \rho_1 & \cdots & \rho_{p-1} \\ \rho_1 & \rho_0 & \cdots & \rho_{p-2} \\ \vdots & \vdots & \vdots & \vdots \\ \rho_{p-1} & \rho_{p-2} & \cdots & \rho_0 \end{pmatrix}, \quad \boldsymbol{\varphi} = \begin{pmatrix} \varphi_1 \\ \varphi_2 \\ \vdots \\ \varphi_p \end{pmatrix}, \quad \boldsymbol{\rho} = \begin{pmatrix} \rho_1 \\ \rho_2 \\ \vdots \\ \rho_p \end{pmatrix}.$$

Yule-Walker估计量为

$$\hat{\boldsymbol{\varphi}} = \hat{\boldsymbol{\rho}}^{-1}\hat{\boldsymbol{\rho}} = \boldsymbol{R}^{-1}\boldsymbol{r} \text{ 和 } \hat{\sigma}_{\epsilon}^2 = \hat{\gamma}_0(1 - \boldsymbol{r}'\boldsymbol{R}^{-1}\boldsymbol{r})$$

其中

$$\boldsymbol{R} = \begin{pmatrix} 1 & r_1 & \cdots & r_{p-1} \\ r_1 & 1 & \cdots & r_{p-2} \\ \vdots & \vdots & \vdots & \vdots \\ r_{p-1} & r_{p-2} & \cdots & 1 \end{pmatrix}, \quad \boldsymbol{r} = \begin{pmatrix} r_1 \\ r_2 \\ \vdots \\ r_p \end{pmatrix}.$$

并具有以下大样本性质：

**定理 4.1** *如果$\hat{\boldsymbol{\varphi}}$是$\boldsymbol{\varphi}$的Yule-Walker估计量，那么$\sqrt{n}(\hat{\boldsymbol{\varphi}} - \boldsymbol{\varphi})$的分布渐近收敛于$N(\mathbf{0}, \sigma_{\epsilon}^2\gamma_0^{-1}\boldsymbol{\rho}^{-1})$。*

在实践中，我们倾向于使用Durbin-Levinson递归算法来计算$\boldsymbol{\varphi}$的Yule-Walker估计量，而无需昂贵地求逆$\boldsymbol{R}$。除了Yule-Walker程序外，Burg算法也适用于AR模型的初步估计。对于MA($q$)以及ARMA($p, q$)($q > 0$)模型，新息算法和Hannan-Rissanen算法都用于获得其参数的初步估计。关于所有这些细节，可以在Brockwell和Davis (1991, 2016)中找到。

### 4.2.3 条件最小二乘法

最小二乘法（LS）可能是统计学中最流行的估计技术。在他的回忆录中，C. F. 高斯提到他之前就发现了最小二乘法，并早在1795年就用它来估计一颗小行星的轨道。另一方面，A.M. 勒让德（1805）也对最小二乘法做出了贡献。详情可参考Stigler (1981)。

仍然考虑一个AR(p)模型：

$$X_t = \varphi_1 X_{t-1} + \cdots + \varphi_p X_{t-p} + \varepsilon_t = \varphi' X_{t-1} + \varepsilon_t$$

其中

$$\varphi' = (\varphi_1 \varphi_2 \cdots \varphi_p) \text{ 和 } X_{t-1} = (X_{t-1} X_{t-2} \cdots X_{t-p})'$$

令$X_0 = (X_0 X_{-1} \cdots X_{1-p})' = \mathbf{0}$作为一个附加条件，则条件误差平方和（css）为

$$S_c(\varphi) = \sum_{t=1}^n \varepsilon_t^2 = \sum_{t=1}^n (X_t - \varphi' X_{t-1})^2.$$

根据标准回归分析程序，$\varphi$的（条件）最小二乘估计量为

$$\hat{\varphi} = \left( \sum_{t=1}^n X_{t-1} X_t \right) \left( \sum_{t=1}^n X_{t-1} X_{t-1}' \right)^{-1}.$$

例如，在$p = 1$的简单情况下，我们有

$$\hat{\varphi}_1 = \left( \sum_{t=1}^n X_{t-1} X_t \right) \left( \sum_{t=1}^n X_{t-1} X_{t-1}' \right)^{-1} = \left( \sum_{t=2}^n X_{t-1} X_t \right) \left( \sum_{t=2}^n X_{t-1}^2 \right)^{-1}.$$

对于一般的ARMA(p, q)模型，类似地，我们需要一个条件

$$X_0 = X_{-1} = \cdots = X_{1-p} = \varepsilon_0 = \varepsilon_{-1} = \cdots = \varepsilon_{1-q}$$

以便使用最小二乘法估计其参数。在此条件下，我们可以用样本$\{X_{1:n}\}$和系数来表示不可观测的误差$\varepsilon_t$。例如，在$p = q = 1$的简单情况下，我们有

$$X_t = \varphi_1 X_{t-1} + \varepsilon_t + \theta_1 \varepsilon_{t-1} \text{ 和 } X_0 = \varepsilon_0 = 0.$$

那么

$$\varepsilon_1 = X_1, \varepsilon_2 = X_2 - \varphi_1 X_1 - \theta_1 X_1, \cdots, \varepsilon_n = X_n - \varphi_1 X_{n-1} - \theta_1 \varepsilon_{n-1}.$$

现在，ARMA(p, q)模型的条件误差平方和为

$$S_c(\varphi, \theta) = \sum_{t=1}^n \varepsilon_t^2 = \sum_{t=1}^n (X_t - \varphi_1 X_{t-1} - \cdots - \varphi_p X_{t-p} - \theta_1 \varepsilon_{t-1} - \cdots - \theta_q \varepsilon_{t-q})^2$$

其中$\theta = (\theta_1 \cdots \theta_q)'$。关于$(\varphi, \theta)$最小化$S_c(\varphi, \theta)$即可得到条件最小二乘估计量。困难在于，如果$q > 0$，问题是非线性的，没有闭式解。因此，我们需要依赖数值优化技术，例如高斯-牛顿法。更多细节可以在Shumway和Stoffer (2017)中找到。

### 4.2.4 极大似然法

极大似然法（ML）由R. A. 费舍尔于1922年提出。它是一种最具统计学色彩的计算程序。如今，存在各种各样的极大似然程序。

假设$\{X_t\}$是一个均值为零、自协方差函数为$\kappa(i, j) = \mathbb{E}(X_i X_j)$的正态（高斯）时间序列。令$\boldsymbol{X}_n = (X_1 \ X_2 \ \cdots \ X_n)'$和$\hat{\boldsymbol{X}}_n = (\hat{X}_1 \ \hat{X}_2 \ \cdots \ \hat{X}_n)'$，其中$\hat{X}_1 = 0$且$\hat{X}_j = \mathbb{E}(X_j | X_1, X_2, \cdots, X_{j-1})$（$j \ge 2$）。此外，令$\Gamma_n$为自协方差矩阵$\Gamma_n = \mathbb{E}(\boldsymbol{X}_n \boldsymbol{X}_n')$。那么$\boldsymbol{X}_n$的似然函数为

$$L(\Gamma_n) = (2\pi)^{-\frac{n}{2}} (\det \Gamma_n)^{-\frac{1}{2}} \exp\left(-\frac{1}{2} \boldsymbol{X}_n' \Gamma_n^{-1} \boldsymbol{X}_n\right).$$

应用新息算法，似然可以简化为

$$L(\Gamma_n) = (2\pi)^{-\frac{n}{2}} (v_0 v_1 \cdots v_{n-1})^{-\frac{1}{2}} \exp\left[-\frac{1}{2} \sum_{j=1}^n (X_j - \hat{X}_j)^2 / v_{j-1}\right]. \quad (4.3)$$

现在假设$\{X_t\}$是一个因果且可逆的高斯（正态）时间序列，并满足ARMA(p, q)模型：

$$\varphi(B)X_t = \theta(B)\varepsilon_t, \{\varepsilon_t\} \sim \text{WN}(0, \sigma_{\varepsilon}^2)$$

其中$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$，$\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$。令$\varphi = (\varphi_1 \ \varphi_2 \ \cdots \ \varphi_p)'$，$\theta = (\theta_1 \ \theta_2 \ \cdots \ \theta_q)'$和$\beta = (\varphi, \theta)'$。此时，似然函数(4.3)可以重写为

$$L(\beta, \sigma_{\varepsilon}^2) = (2\pi)^{-\frac{n}{2}} \sigma_{\varepsilon}^{-n} [r_0(\beta) r_1(\beta) \cdots r_{n-1}(\beta)]^{-\frac{1}{2}} \exp\left[-\frac{S(\beta)}{2\sigma_{\varepsilon}^2}\right] \quad (4.4)$$其中

$$S(\beta) = \sum_{j=1}^{n} [(X_j - \hat{X}_j(\beta))^2 / r_{j-1}(\beta)] \quad (4.5)$$

且 $r_j(\beta) = \nu_j / \sigma_\epsilon^2$, $\hat{X}_j(\beta) = \hat{X}_j$。$r_j = \nu_j / \sigma_\epsilon^2$ 和 $\hat{X}_j$ 都是仅关于 $\beta$ 的函数，我们在式 (4.4) 和 (4.5) 中明确表示了这一点。将 $\log L(\beta, \sigma_\epsilon^2)$ 对 $\sigma_\epsilon^2$ 求偏导，并注意到 $\hat{X}_j(\beta)$ 和 $r_j(\beta)$ 与 $\sigma_\epsilon^2$ 无关（$\nu_j$ 可以表示为 $\sigma_\epsilon^2 f_j(\beta)$），我们发现 $\beta$ 和 $\sigma_\epsilon^2$ 的*最大似然估计量* (MLE) 为

$$\hat{\beta} \text{ 和 } \hat{\sigma}_\epsilon^2 = n^{-1} S(\hat{\beta})$$

其中 $\hat{\beta}$ 使下式最小化

$$\ell(\beta) = \log[n^{-1} S(\beta)] + n^{-1} \sum_{j=1}^{n} \log r_{j-1}(\beta).$$

此外，式 (4.5) 可以看作是误差平方和的一种变换形式，使式 (4.5) 中 $S(\beta)$ 最小化的 $\beta$ 值 $\tilde{\beta}$ 被称为*（无条件）最小二乘估计量*。

有几点说明如下：

-   无论是 $\beta$ 的最大似然估计还是最小二乘估计，通常都必须通过数值计算来完成。
-   即使 $\{X_t\}$ 不是高斯过程，我们仍然可以将式 (4.4) 视为数据拟合优度的一种度量，并选择使该度量最大化的参数 $(\beta, \sigma_\epsilon^2)$。事实上，只要 $\{\epsilon_t\} \sim \text{iid}(0, \sigma_\epsilon^2)$，无论时间序列的联合分布如何，估计量 $\hat{\beta}$ 的大样本分布是相同的（渐近正态），同时估计量 $\hat{\sigma}_\epsilon^2$ 依概率收敛于 $\sigma_\epsilon^2$（参见 Brockwell and Davis 1991, Section 10.8 以及 Fan and Yao 2003, Page 97）。
-   基于上述原因，我们将始终把式 (4.4) 称为样本 $X_n = (X_1 \ X_2 \ \cdots \ X_n)'$ 的“似然”函数（或“高斯似然”函数），并将通过最大化（高斯）似然导出的估计量称为“最大似然”估计量，无论其底层分布如何。

在本节最后，我们给出关于上述所有估计量大样本性质的一个结论：在适当条件下，对于因果可逆的 ARMA 模型，最大似然估计、无条件最小二乘估计和条件最小二乘估计（每种方法都由矩估计初始化），在 $\hat{\sigma}_\epsilon^2$ 是一致估计且 $\hat{\beta}$ 的渐近分布是最佳渐近正态分布的意义上，都提供了 $\sigma_\epsilon^2$ 和 $\beta = (\varphi, \theta)'$ 的最优估计。换句话说，它们是渐近等价的。更多细节可参见 Brockwell and Davis (1991, 2016), Fan and Yao (2003) 以及 Shumway and Stoffer (2017)。

## 4.3 阶数确定

到目前为止，我们只有一种为 ARMA$(p, q)$ 模型选择适当阶数 $(p, q)$ 的方法。即，根据表 3.1，如果样本 ACF 在滞后 $q$ 后截尾，我们选择阶数 $(0, q)$ 作为所需模型的阶数；如果样本 PACF 在滞后 $p$ 后截尾，我们选择阶数 $(p, 0)$。但如果样本 ACF 和 PACF 同时拖尾，那么我们就无法使用表 3.1 来确定阶数。幸运的是，基于 Kullback-Leibler 信息指数（参见 Kullback and Leibler 1951），Akaike (1973) 引入了一种信息准则，可用于选择 ARMA 模型的适当阶数 $(p, q)$（即所谓的模型设定或识别）。如今，该准则被称为 *Akaike 信息准则* (AIC)。其一般表达式为

$$\text{AIC} = -2(\text{最大化对数似然}) + 2(\text{估计参数个数}).$$

在 ARMA$(p, q)$ 建模的背景下，具体我们有

$$\text{AIC} = -2 \log[L(\hat{\beta}, n^{-1}S(\hat{\beta}))] + 2(p + q + 1)$$

其中 $\hat{\beta}$ 是 $\beta$ 的 MLE，$S(\cdot)$ 定义于式 (4.5)。$^1$ 如果阶数 $(\hat{p}, \hat{q})$ 使 AIC 最小化，则初步选择 ARMA$(\hat{p}, \hat{q})$ 作为我们所需的模型。

由于 AIC 有高估模型阶数的倾向，已经提出了各种程序来纠正 AIC 的过拟合特性，其中两种如下。一种是 *贝叶斯信息准则* (BIC)，定义为

$$\text{BIC} = -2(\text{最大化对数似然}) + \log(n)(\text{估计参数个数}).$$

BIC 的名称源于该准则源自不同的贝叶斯论证。例如，参见 Akaike (1977) 和 Schwarz (1978)。另一种是 *Hannan-Quinn 信息准则* (HQIC)，定义为

$$\text{HQIC} = -2(\text{最大化对数似然}) + \log \log(n)(\text{估计参数个数}).$$

我们也选择使 BIC 或 HQIC 最小化的阶数 $(\hat{p}, \hat{q})$。HQIC 准则由 Hannan and Quinn (1979) 首次提出，容易看出 HQIC 介于 AIC 和 BIC 之间，即 HQIC 在一定程度上增加了对模型复杂性的惩罚，但没有 BIC 那么大。关于各种信息准则的综合解释，请参阅 Konishi and Kitagawa (2008)。关于这三个准则的两点说明如下：

-   两个不同的准则（例如，BIC 和 HQIC）在选择阶数 (p, q) 时是不可比较的。每个准则应该比较不同的阶数（即模型），然后做出决定。
-   这些信息准则往往不是选择 ARIMA(p, d, q) 模型适当差分阶数 (d) 的好指南，而仅适用于选择 (p, q) 的值。这是因为差分改变了用于估计似然的数据，使得不同差分阶数的模型之间的 AIC（BIC 或 HQIC）值不可比较。换句话说，我们应该在确定阶数 (p, q) 之前先确定差分阶数 (d)。

在 Python 中实现这些准则时，`statsmodels.tsa` 模块中有一个函数可用于选择 ARMA 模型的阶数 (p, q)。该函数是 `sm.tsa.arma_order_select_ic`。其用法在下面的示例中演示。此外，Python 包 `PythonTsa` 中的函数 `choose_arma` 也用于确定阶数 (p, q)。请注意，该函数中有一个称为*控制系数*的参数（参数），记为 `ctrl`。其取值范围是 $1.0 \le ctrl \le 1.1$，通常 $1.0 \le ctrl \le 1.05$。现在我们解释为什么引入控制系数。在实践中，我们发现对于一些根据 AIC（BIC 或 HQIC）识别的拟合 ARMA 模型，其 AR 或/和 MA 多项式的某些根的模（绝对值）几乎等于 1。换句话说，这样的模型几乎不可能是平稳或可逆的，因此被认为是不合适的。因此，对于一个拟合的 ARMA 模型，如果其 AR 或 MA 多项式存在一个根，其模不大于控制系数 `ctrl`，我们就放弃该模型，即使其 AIC（BIC 或 HQIC）可能是最小的。使用函数 `choose_arma` 的示例如下所示。最后，善意提醒一下，不存在一种一劳永逸或完全自动的选择程序，能够总是从众多模型中一次性选出合适的模型。

## 4.4 模型诊断

众所周知，任何统计模型都只是对现实的近似。因此，进行估计后的诊断检查以查看估计模型是否与数据拟合良好，以及它在多大程度上解释了数据来源过程的背景，这确实很重要。

首先，对于拟合的 ARMA(p, q) 模型，系数 $\phi_p$ 和 $\theta_q$ 的估计量 $\hat{\phi}_p$ 和 $\hat{\theta}_q$ 应该显著不为零。否则，该模型就不是 (p, q) 阶的。

---
$^1$ AIC 倾向于高估阶数。Hurvich and Tsai (1989) 提出了 AIC 的一种修正形式：AICC$= -2 \log[L(\hat{\beta}, n^{-1}S(\hat{\beta}))] + 2n(p + q + 1)(n - p - q - 2)^{-1}$。

如果我们已经为数据 $\{X_{1:n}\}$ 拟合了一个 ARMA(p, q) 模型，并且 $\{\hat{X}_j(\hat{\beta})\}$；$1 \leq j \leq n$ 是从拟合模型中获得的预测（拟合）值，那么

$\hat{\varepsilon}_j = X_j - \hat{X}_j(\hat{\beta})$ 和 $\{[X_j - \hat{X}_j(\hat{\beta})]/[\hat{\sigma}_\varepsilon^2 r_{j-1}(\hat{\beta})]^{1/2}\}$

分别被称为残差和标准化残差。很容易理解，残差的性质对统计模型对数据集的拟合优度具有决定性影响。因此，我们需要对残差进行全面而明确的分析。另一方面，如果估计的模型是合适（充分）的，那么残差应具有近似白噪声的性质。为了检验残差是否类似于白噪声，我们从四个方面分析残差：

-   ACF 绘图：如果拟合模型是合适的，残差的自相关函数（ACF）应类似于白噪声的 ACF。
-   Ljung-Box（箱线）检验：我们在第 2.2 节中介绍了 Ljung-Box（Q 或箱线）统计量，即

$$Q_{LB}(m) = n(n + 2) \sum_{k=1}^{m} \frac{r_k^2}{n - k} \quad (4.6)$$

用于检验一个平稳时间序列是否为白噪声。现在我们利用该统计量来检验残差是否类似于白噪声（即拟合模型是否充分）。在模型充分的原假设下，$Q_{LB}(m)$ 渐近地（$n \to \infty$）服从卡方分布 $\chi^2(m - p - q)$。请注意，建立模型会导致 $p + q$ 个自由度的损失。详情可参见 Box and Pierce (1970) 以及 Ljung and Box (1978)。
-   QQ 绘图或其他正态性检验：在实践中，通常我们不知道 $\varepsilon_t$ 是否服从正态分布。因此，检验残差的正态性实际上就是检验 $\varepsilon_t$ 的正态性。此时，QQ 绘图是最常用的，也可以使用其他正态性检验程序。
-   残差平方的 ACF 绘图：此操作不是为了检验残差是否为白噪声。而是为了检查残差平方是否存在自相关（如果存在，我们说残差具有 ARCH 效应，这在第 6 章中有详细讨论）。

PythonTsa 包中有两个函数可用于通过可视化分析残差。一个是函数

```
plot_LB_pvalue(x, noestimatedcoef, nolags)
```

其中 `x` 是待分析的序列或建模时待诊断的残差；`noestimatedcoef` 是建模时估计系数的数量（对于 ARMA(p, q) 模型为 $p + q$）；`nolags` 是 LB 统计量 (4.6) 中添加项的最大数量，注意 `nolags` 必须大于 `noestimatedcoef`。该函数绘制 Ljung-Box 检验统计量的 $p$ 值对 $m \leq nolags$ 的图。另一个是函数

```
plot_ResidDiag(x, noestimatedcoef, nolags, lag)
```

其中前三个参数与第一个函数相同，`lag` 是 $x$ 的 ACF 和 $x$ 平方的 ACF 的滞后数。它同时绘制 Ljung-Box 统计量的 $p$ 值、QQ 图、残差的 ACF 以及残差平方的 ACF。因此，如果你使用第二个函数，就不需要使用第一个函数。请注意，无论我们是否估计时间序列 $\{X_t\}$ 的均值，$Q_{LB}(m)$ 的自由度都保持不变。例如，参见 Li (2004, Section 2.2)。

## 4.5 预测

预测是时间序列分析的关键任务之一。设 $\{X_t\}$ 是一个均值为零的平稳时间序列，并且给定样本（数据）$\{X_{1:n}\}$。有两种类型的预测，需要加以区分。一种是样本内预测或事后预测，实际上在预测时间点 $t_0$（$1 \leq t_0 \leq n$）处已经有一个观测值。在这种情况下，预测值被称为*拟合值*或*样本内预测值*。它被用作与给定数据进行核对的手段，以便评估预测模型。另一种是样本外预测或事前预测。此时，我们利用已知数据 $\{X_{1:n}\}$ 来预测当前 $n$ 之后的时间序列未来值（$n$ 被称为*预测原点*）。我们将 $X_{n+h}$ 的预测记为 $\hat{X}_n(h)$、$P_n X_{n+h}$ 或 $X_{n+h}^n$（$h$ 被称为*超前期数*），并称之为*$h$ 步超前预测值（预测）*。此外，我们将预测误差记为 $e_n(h) = X_{n+h} - \hat{X}_n(h)$。为了比较对同一 $X_{n+h}$ 的各种预测，我们需要一个特定的准则，而*最小均方误差准则*是最常用的。也就是说，我们对 $X_{n+h}$ 的预测 $\hat{X}_n(h)$ 必须满足

$$\mathbb{E}[e_n(h)]^2 = \mathbb{E}[X_{n+h} - \hat{X}_n(h)]^2 = \min_g \left\{ \mathbb{E}[X_{n+h} - g(X_{1:n})]^2 \right\}$$

其中 $g(X_{1:n})$ 是观测值 $\{X_{1:n}\}$ 的任何可测函数。可以证明

-   (1) $\hat{X}_{n+1} = \hat{X}_n(1) = \mathbb{E}(X_{n+1}|X_1, X_2, \cdots, X_n)$（$n \geq 1$）。因此 $\hat{X}_n(h)$ 可以通过新息算法递归计算（参见第 4.2.1 节和下面的 (4.7)）。
-   (2) 存在系数 $\{\phi_{nj}; 1 \leq j \leq n\}$ 使得 $\hat{X}_{n+1} = \phi_{n1}X_n + \cdots + \phi_{nn}X_1$，这被称为 $X_{n+1}$ 的*最佳线性预测值*。
-   (3) 对于均值为零的因果 ARMA(p, q) 模型，一步超前预测值通过以下公式递归获得

$$\hat{X}_{n+1} = \begin{cases} 0, & n = 0 \\ \sum_{j=1}^{n} \theta_{nj} (X_{n+1-j} - \hat{X}_{n+1-j}), & 1 \le n < \max(p, q) \\ \sum_{i=1}^{p} \varphi_i X_{n+1-i} + \sum_{j=1}^{q} \theta_{nj} (X_{n+1-j} - \hat{X}_{n+1-j}), & n \ge \max(p, q) \end{cases}$$

其中 $\theta_{nj}$ 由新息算法求得。如果 $n > \max(p, q)$（在实践中，这个不等式几乎总是成立），那么对于所有 $h \ge 1$，$h$ 步超前预测值为

$$\hat{X}_n(h) = \sum_{i=1}^{p} \varphi_i \hat{X}_n(h-i) + \sum_{j=h}^{q} \theta_{n+h-1, j} (X_{n+h-j} - \hat{X}_{n+h-j}), \quad (4.7)$$

注意 $\hat{X}_{n+h-j}$ 是一个一步超前预测值。

关于使用新息算法进行预测的更多细节，例如，参见 Brockwell and Davis (1991, 2016)。

## 4.6 示例

示例 4.1（自 1950 年 1 月以来的 NAO 指数）文件夹 Ptsadata 中的时间序列数据集 "nao" 是自 1950 年 1 月以来的月平均北大西洋涛动（NAO）指数。你也可以从网页下载它

"https://www.cpc.ncep.noaa.gov/products/precip/CWlink/pna/nao.shtml"。

NAO 指数对天气研究很重要，它基于副热带（亚速尔）高压和副极地低压之间的海平面气压差。从图 4.1 所示的时间序列图和图 4.2 上图所示的 ACF 图来看，我们可以说该时间序列看起来是平稳的。更重要的是，我们对其使用了 KPSS 平稳性检验，得到的 p 值为 0.096，这验证了它具有平稳性。

现在假设 NAO 序列来自一个 ARMA 过程，我们想使用 NAO 序列样本为该过程建立一个 ARMA(p, q) 模型。首先，我们需要确定阶数 (p, q)。观察图 4.2 下图所示的 PACF 图，我们清楚地看到它在滞后 1 之后截尾。因此，根据表 3.1，我们应该为该过程选择一个 AR(1) 模型。有人可能会争辩说 ACF 也在滞后 1 之后截尾，因此可以选择一个 MA(1) 模型。然而，此时 MA(1) 模型的 AIC、BIC 和 HQIC 分别为 2358.75、2368.19 和 2362.37。它们分别大于 AR(1) 模型的 AIC (2356.02)、BIC (2365.47) 和 HQIC (2359.64)。因此我们最终为该过程选择了 AR(1) 模型。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_128_0.png)

图 4.1 NAO 指数序列的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_128_1.png)

图 4.2 NAO 指数序列的 ACF 和 PACF 图

在建立模型时，我们发现常数（截距）项与零没有显著差异，因此将其设为零。建模残差的 ACF 和 PACF 图如图 4.3 所示，其行为类似于白噪声的图。此外，使用 Python 包 `PythonTsa` 中的函数 `plot_LB_pvalue`，残差的 Ljung-Box 统计量的 p 值绘制在图 4.4 中，并且都大于 0.1，这表明残差应该是白噪声。换句话说，得到的模型 $X_t = 0.1996X_{t-1} + \varepsilon_t$ 对于 NAO 样本是充分的。请注意，图 4.4 中水平轴上的滞后实际上是 Ljung-Box 统计量中添加项的数量，并且大于或等于 2。最后，

## 4.6 示例

图 4.3 NAO指数AR(1)模型残差的ACF和PACF图

图 4.4 NAO指数AR(1)模型的Ljung-Box统计量的*p*值

利用得到的模型，我们可以绘制出如图4.5所示的样本外和样本内预测图。遗憾的是，从图4.5可以看出，尽管最终模型拟合良好，但预测效果并不理想。本示例的Python代码如下。

```python
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
```

图 4.5 NAO指数序列的样本外和样本内预测

```python
>>> from statsmodels.tsa.arima_model import ARMA
# 对于statsmodels 0.13.0及更高版本，请参见下方最后的代码
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtdapath
>>> dtdapath=getdtdapath()
>>> nao=pd.read_csv(dtdapath +'nao.csv', header=0)
>>> timeindex=pd.date_range('1950-01', periods=len(nao),freq='M')
>>> nao.index=timeindex
>>> naots=nao['index']
# 自动成为一个Series，见下文
>>> type(nao)
<class 'pandas.core.frame.DataFrame'>
>>> type(naots)
<class 'pandas.core.series.Series'>
>>> naots.plot(); plt.show()
>>> acf_pacf_fig(naots, both=True, lag=48); plt.show()
>>> sm.tsa.stattools.kpss(naots, regression="c", nlags=50)
(0.3561836394749189, 0.09604153470908669, 50,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> ar1=ARMA(naots, order=(1,0)).fit(trend='c', disp=False)
>>> print(ar1.summary())
                        ARMA Model Results                        
=================================================================
Dep. Variable:                  index   No. Observations:          831
Model:                 ARMA(1, 0)   Log Likelihood             -1176.007
Method:                       css-mle   S.D. of innovations        0.996
Date:            Wed, 17 Jul 2019   AIC                          2358.013
Time:                    20:37:38   BIC                          2372.181
Sample:                01-31-1950   HQIC                         2363.446
                     - 03-31-2019                                 
=================================================================
                   coef    std err          z      P>|z|      [0.025      0.975]
-----------------------------------------------------------------
const          0.0014      0.035      0.040      0.968      -0.067       0.070
ar.L1.index    0.3562      0.033     10.800      0.000       0.292       0.421
=================================================================
Ljung-Box (Q):                1.35   Durbin-Watson:                   1.998
Prob(Q):                    0.245   Jarque-Bera (JB):                0.857
Heteroskedasticity (H):     0.985   Prob(JB):                        0.652
Skew:                       0.063   Prob(H) (two-sided):             0.933
Kurtosis:                   2.893                                          
=================================================================
```

```
const        0.0040    0.043    0.092    0.927   -0.081    0.089
ar.L1.index  0.1996    0.034    5.867    0.000    0.133    0.266
                    Roots
==============================================================================
                 Real      Imaginary           Modulus     Frequency
------------------------------------------------------------------------------
AR.1            5.0109        +0.0000j           5.0109        0.0000
------------------------------------------------------------------------------
```

```python
# 常数项与零没有显著差异。
>>> ar1=ARMA(naots, order=(1,0)).fit(trend='nc', disp=False)
>>> print(ar1.summary())
                    ARMA Model Results
==============================================================================
Dep. Variable:                  index   No. Observations:                  831
Model:             ARMA(1, 0)         Log Likelihood               -1176.011
Method:               css-mle         S.D. of innovations              0.996
Date:                Wed, 01 May 2019 AIC                           2356.022
Time:                        15:49:57 BIC                           2365.467
Sample:                    01-31-1950 HQIC                          2359.644
                         - 03-31-2019
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ar.L1.index     0.1996      0.034      5.867      0.000       0.133       0.266
                    Roots
==============================================================================
                 Real      Imaginary           Modulus     Frequency
------------------------------------------------------------------------------
AR.1            5.0108        +0.0000j           5.0108        0.0000
------------------------------------------------------------------------------
```

```python
>>> resid1 = ar1.resid
>>> acf_pacf_fig(resid1, both=True, lag=48); plt.show()
>>> plot_LB_pvalue(resid1, noestimatedcoef=1, nolags=30)
>>> plt.show()
# noestimatedcoef = 估计的系数数量
# nolags = LB统计量中添加的最大滞后项数。
>>> ar1.plot_predict(start='2010-04', end='2019-12')
>>> plt.show()
>>> ma1=ARMA(naots, order=(0,1)).fit(trend='nc', disp=False)
>>> ma1.aic; ma1.bic; ma1.hqic
2358.7456128850167
2368.1908724747277
2362.367530551026
# 因此AR(1)优于MA(1)
# 以下代码适用于statsmodels v. 0.13.0及更高版本
>>> from statsmodels.tsa.arima.model import ARIMA
>>> ar1=ARIMA(naots, order=(1,0,0),trend='c').fit()
>>> ar1=ARIMA(naots, order=(1,0,0),trend='n').fit()
>>> pred=ar1.get_prediction(start='2010-04', end='2019-12')
>>> predicts=pred.predicted_mean
>>> predconf=pred.conf_int()
>>> predframe=pd.concat([naots['2010-04-30':], predicts,
                        predconf['2019-04-30':]], axis=1)
>>> predframe.plot(); plt.show()
```

### 示例 4.2（模拟并构建ARMA(2, 2)模型）

假设给定一个ARMA(2, 2)模型：

$$X_t = 0.8X_{t-1} - 0.6X_{t-2} + \varepsilon_t + 0.7\varepsilon_{t-1} + 0.4\varepsilon_{t-2}$$

或

$$X_t - 0.8X_{t-1} + 0.6X_{t-2} = \varepsilon_t + 0.7\varepsilon_{t-1} + 0.4\varepsilon_{t-2}$$

其中 $\varepsilon_t \sim \text{iidN}(0, 1)$ 是标准正态白噪声。

首先，利用Python可以很容易地知道给定的模型既是平稳的又是可逆的。然后，我们从给定的ARMA(2, 2)模型中生成一个大小为500的样本。该样本的时间序列图如图4.6所示，其ACF和PACF图如图4.7所示。不言而喻，该时间序列样本是平稳的。现在我们假装忘记了样本的来源，并打算为其构建一个ARMA(p, q)模型。难点在于确定阶数(p, q)。我们使用Python包PythonTsa中的函数`choose_arma( )`来选择(p, q)，并设置控制系数`ctrl=1.02`。结果表明，三个准则（AIC, BIC, HQIC）都得出了相同的结果(p, q)=(2, 2)。这个结果是理想的，因为样本实际上来自给定的ARMA(2, 2)模型。如果我们使用函数`sm.tsa.arma_order_select_ic`来选择(p, q)，那么它的BIC和HQIC也得出了相同的(p, q)=(2, 2)，但它的AIC得出了(p, q)=(6, 7)，这显然是不合适的。取(p, q)=(2, 2)，估计的模型为

$$X_t = 0.8108X_{t-1} - 0.6313X_{t-2} + \varepsilon_t + 0.7086\varepsilon_{t-1} + 0.4677\varepsilon_{t-2},$$

图 4.6 示例4.2中模拟时间序列样本的时间序列图

图 4.7 示例4.2中模拟时间序列样本的ACF和PACF图

图 4.8 拟合的ARMA(2,2)模型残差的ACF和PACF图

这与给定的模型几乎相同，并且其所有系数都与零有显著差异。更重要的是，建模残差序列通过了正态性检验，并且从图4.8和图4.9可以得出结论，估计的模型对模拟样本拟合良好。此外，根据图4.10，其样本外预测和样本内预测都显得令人满意。以下是本示例的Python代码。

## 4.6 示例

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.Selecting_arma import choose_arma
# 对于 statsmodels 0.13.0 及更高版本，请参阅下方最后的代码
>>> from statsmodels.tsa.arima_model import ARMA
# 对于 statsmodels 0.13.0 及更高版本，请参阅下方最后的代码
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from scipy import stats
>>> ar=np.array([1, -0.8, 0.6])
>>> ma=np.array([1, 0.7, 0.4])
>>> arma_process = sm.tsa.ArmaProcess(ar, ma)
>>> arma_process.isstationary  # 检查平稳性
True
>>> arma_process.isinvertible  # 检查可逆性
True
>>> np.random.seed(12357)
>>> y=arma_generate_sample(ar=ar, ma=ma, nsample=500)
>>> y=pd.Series(y, name='y')
# 将数据转换为 Series 总是一个好主意！
>>> y.plot(); plt.show()
>>> acf_pacf_fig(y, both=True, lag=20)
>>> plt.show()
>>> choose_arma(y, max_p=6, max_q=7, ctrl=1.02)
AIC:
           0        1        2        3 ...        6        7
0        NaN  1859.36      NaN      NaN ...      NaN      NaN
1  2030.95      NaN  1582.53      NaN ...  1479.85      NaN
2  1594.04  1511.55  1456.82  1457.63 ...  1462.64  1462.78
3  1475.13  1477.12  1457.68  1459.22 ...      NaN  1464.76
4  1477.11  1475.17  1459.67  1461.22 ...  1465.89      NaN
5  1469.46  1467.28  1460.79  1462.30 ...      NaN      NaN
6  1462.48  1464.14  1462.64  1464.29 ...      NaN      NaN
AIC 最小值为 1456.82
(p, q)= (array([2], dtype=int64), array([2], dtype=int64))
BIC:
           0        1        2        3 ...        6        7
0        NaN  1872.01      NaN      NaN ...      NaN      NaN
1  2043.59      NaN  1603.60      NaN ...  1517.78      NaN
2  1610.90  1532.63  1482.11  1487.13 ...  1504.79  1509.14
3  1496.20  1502.41  1487.18  1492.94 ...      NaN  1515.33
4  1502.40  1504.67  1493.39  1499.15 ...  1516.47      NaN
5  1498.96  1501.00  1498.73  1504.44 ...      NaN      NaN
6  1496.19  1502.08  1504.78  1510.65 ...      NaN      NaN
BIC 最小值为 1482.11
(p, q)= (array([2], dtype=int64), array([2], dtype=int64))
HQIC:
           0        1        2        3 ...        6        7
0        NaN  1864.32      NaN      NaN ...      NaN      NaN
1  2035.91      NaN  1590.80      NaN ...  1494.73      NaN
2  1600.66  1519.82  1466.75  1469.21 ...  1479.18  1480.97
3  1483.40  1487.04  1469.25  1472.45 ...      NaN  1484.60
4  1487.04  1486.75  1472.91  1476.10 ...  1485.74      NaN
5  1481.03  1480.51  1475.68  1478.83 ...      NaN      NaN
6  1475.71  1479.03  1479.18  1482.48 ...      NaN      NaN
HQIC 最小值为 1466.75
(p, q)= (array([2], dtype=int64), array([2], dtype=int64))
>>> inf=sm.tsa.arma_order_select_ic(y, max_ar=6, max_ma=7,
                                    ic=['aic', 'bic', 'hqic'], trend='nc')
# 对于 statsmodels 0.13.0 及更高版本，使用 trend='n'
>>> inf.aic_min_order
(6, 7)
>>> inf.bic_min_order
(2, 2)
>>> inf.hqic_min_order
(2, 2)
>>> arma22=ARMA(y, order=(2,2)).fit(trend="nc")
>>> print(arma22.summary())
```

ARMA 模型结果
==================
因变量:                  y   观测值数量:                  500
模型:             ARMA(2, 2)   对数似然                -722.842
方法:               css-mle   新息标准差              1.024
日期:        Mon, 29 Apr 2019   AIC                           1455.684
时间:                21:59:45   BIC                           1476.757
样本:                     0   HQIC                          1463.953
==================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ar.L1.y         0.8108      0.047     17.203      0.000       0.718       0.903
ar.L2.y        -0.6313      0.042    -15.147      0.000      -0.713      -0.550
ma.L1.y         0.7086      0.052     13.732      0.000       0.607       0.810
ma.L2.y         0.4677      0.050      9.444      0.000       0.371       0.565
==============================================================================
根
==============================================================================
                 实部           虚部         模        频率
------------------------------------------------------------------------------
AR.1             0.6422         -1.0824j           1.2586        -0.1648
AR.2             0.6422         +1.0824j           1.2586         0.1648
MA.1            -0.7576         -1.2508j           1.4623        -0.3367
MA.2            -0.7576         +1.2508j           1.4623         0.3367
------------------------------------------------------------------------------

```python
>>> resid22 = arma22.resid
>>> acf_pacf_fig(resid22, both=True, lag=20)
>>> plt.show()
>>> plot_LB_pvalue(resid22, noestimatedcoef=4, nolags=26)
>>> plt.show()
>>> stats.normaltest(resid22)
NormaltestResult(statistic=0.48049991217901883,
                 pvalue=0.786431263213941)
>>> arma22.plot_predict(start=450, end=509)
>>> plt.show()
# 以下代码适用于 statsmodels v. 0.13.0 及更高版本
>>> from PythonTsa.Selecting_arma2 import choose_arma2
>>> choose_arma2(y, max_p=6, max_q=7, ctrl=1.02)
>>> from statsmodels.tsa.arima.model import ARIMA
>>> arma22=ARIMA(y, order=(2,0,2),trend='n').fit()
>>> pred=arma22.get_prediction(start=450, end=509)
>>> predicts=pred.predicted_mean
>>> predconf=pred.conf_int()
>>> predframe=pd.concat([y[450:], predicts,
predconf.iloc[-10:]], axis=1)
>>> preframe.plot(); plt.show()
```

示例 4.3（1880年至1985年全球年平均地表气温变化序列）文件夹 Ptsadata 中的时间序列数据集“1880–1985年全球平均地表气温变化”（现记为 GMSATC）来自 Hansen 和 Lebedeff (1987) 对全球变暖问题的研究。从其时间序列图（见图 4.11）可以看出，在1880年至1985年期间，全球变暖趋势清晰可见，且该时间序列是非平稳的。因此，我们对其进行一阶差分以使其平稳。观察差分后序列的时间序列图以及 ACF 和 PACF 图（见图 4.12 和 4.13），并注意到 KPSS 检验统计量的 p 值大于 0.1，我们可以说差分后的序列是平稳的，可以基于该差分序列建立 ARMA(p, q) 模型。现在，我们使用控制系数 ctrl=1.03 的函数 choose_arma( ) 和函数 sm.tsa.arma_order_select_ic 来选择阶数 (p, q)。执行 Python 命令后，我们看到两个函数得到了相同的结果：AIC 和 HQIC 得出 (p, q)=(1, 3)，而 BIC 得出 (p, q)=(1, 1)。这里我们简约地取 (p, q)=(1, 1) 作为我们的 ARMA(p, q) 模型的阶数，而 ARMA(1, 3) 的估计则留作读者的练习。因此，拟合的模型为

$$Y_t = 0.0053 + 0.3926Y_{t-1} + \varepsilon_t - 0.8876\varepsilon_{t-1} \quad (4.8)$$

令 $X_t$ 表示原始序列，则 $Y_t = \nabla X_t = (1 - B)X_t$。因此，估计的模型 (4.8) 可以重写为

$$(1 - 0.3926B)(1 - B)X_t = 0.0053 + (1 - 0.8876B)\varepsilon_t$$

这是一个关于原始序列 $X_t$ 的 ARIMA(1,1,1) 模型，它与 (4.8) 等价。

**图 4.14** 拟合的 ARMA(1,1) 模型的样本外和样本内预测

现在我们诊断这个拟合的模型。首先，我们看到建模残差通过了正态性检验，其 $p$ 值 $= 0.8997$。然后，我们使用 Python 包 PythonTsa 中的函数 `plot_ResidDiag` 来进一步分析残差。运行函数 `plot_ResidDiag`，我们得到图 4.15，其中顶部面板是残差的 Ljung-Box 统计量的 $p$ 值图；第二个面板是正态 Q-Q 图；第三个面板是残差的 ACF 图；底部面板是残差平方的 ACF 图。分别检查图 4.15 顶部、第二个和第三个面板所示的 $p$ 值图、Q-Q 图和 ACF 图，可以得出结论：残差序列表现得像一个正态白噪声，因此估计的模型 (4.1) 非常好地拟合了差分后的序列数据。此外，图 4.15 底部面板中残差平方的 ACF 图表明残差中不存在 ARCH 效应。遗憾的是，从图 4.14 我们看到，拟合的 ARMA(1,1) 模型的样本外和样本内预测都不尽如人意。我们在上一段中留下了一个备选的 ARMA(1, 3) 模型。它表现如何？这是一个有待回答的有趣问题。本示例的 Python 代码如下（图 4.15）。

## 4 ARMA与ARIMA建模与预测

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_140_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_140_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_140_2.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_140_3.png)

图 4.15 差分后GMSATC序列的ARMA(1,1)诊断图

pyTSA_AirTempChange

## 4.6 示例

```python
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.Selecting_arma import choose_arma
>>> from statsmodels.tsa.arima_model import ARMA
# for statsmodels 0.13.0 and later, see the last code below
>>> from scipy import stats
>>> from PythonTsa.ModResidDiag import plot_ResidDiag
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> tep=pd.read_csv(dtpath + 'Global mean surface air temp changes 1880-1985.csv', header=None)
>>> dates=pd.date_range('1880-12',periods=len(tep),freq='A-DEC')
>>> tep.index=dates
>>> tepts=pd.Series(tep[0], name='tep')
>>> plt.plot(tepts, color='b'); plt.show()
>>> dtepts=tepts.diff(1)
>>> dtepts=dtepts.dropna()
>>> dtepts.name='dtep'
>>> plt.plot(dtepts, color='b'); plt.show()
>>> sm.tsa.kpss(dtepts, regression='c', nlags='auto')
InterpolationWarning:
          p-value is greater than the indicated p-value
(0.08259101825264815, 0.1, 12,
 {'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> acf_pacf_fig(dtepts, both=True, lag=20)
>>> plt.show()
>>> choose_arma(dtepts, max_p=7, max_q=7, ctrl=1.03)
AIC:
           0        1        2        3        4        5        6        7
0        NaN -122.23 -129.96 -129.74      NaN      NaN      NaN      NaN
1   -113.35 -130.71 -129.04 -135.56 -133.70      NaN      NaN      NaN
2   -115.28 -129.25      NaN      NaN      NaN      NaN      NaN      NaN
3   -120.97 -128.65      NaN      NaN      NaN      NaN      NaN      NaN
4   -121.02 -126.65      NaN      NaN      NaN      NaN      NaN      NaN
5   -126.98 -125.61 -130.38 -130.29      NaN      NaN      NaN      NaN
6   -125.47      NaN -129.46 -128.63      NaN      NaN      NaN      NaN
7   -131.25 -129.47 -129.32 -128.75      NaN      NaN      NaN      NaN
AIC minimum is -135.56
(p, q)= (array([1], dtype=int64), array([3], dtype=int64))
BIC:
           0        1        2        3        4        5        6        7
0        NaN -114.27 -119.34 -116.47      NaN      NaN      NaN      NaN
1   -105.39 -120.10 -115.77 -119.63 -115.12      NaN      NaN      NaN
2   -104.67 -115.98      NaN      NaN      NaN      NaN      NaN      NaN
3   -107.70 -112.73      NaN      NaN      NaN      NaN      NaN      NaN
4   -105.10 -108.08      NaN      NaN      NaN      NaN      NaN      NaN
5   -108.40 -104.38 -106.49 -103.75      NaN      NaN      NaN      NaN
6   -104.24      NaN -102.92  -99.43      NaN      NaN      NaN      NaN
7   -107.37 -102.93 -100.13  -96.91      NaN      NaN      NaN      NaN
BIC minimum is -120.1
(p, q)= (array([1], dtype=int64), array([1], dtype=int64))
```

HQIC:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 0 | NaN | -119.01 | -125.65 | -124.36 | NaN | NaN | NaN | NaN |
| 1 | -110.12 | -126.41 | -123.66 | -129.11 | -126.17 | NaN | NaN | NaN |
| 2 | -110.98 | -123.87 | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | -115.59 | -122.20 | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | -114.57 | -119.13 | NaN | NaN | NaN | NaN | NaN | NaN |
| 5 | -119.45 | -117.00 | -120.70 | -119.53 | NaN | NaN | NaN | NaN |
| 6 | -116.87 | NaN | -118.70 | -116.80 | NaN | NaN | NaN | NaN |
| 7 | -121.57 | -118.71 | -117.49 | -115.85 | NaN | NaN | NaN | NaN |

HQIC minimum is -129.11
(p, q)= (array([1], dtype=int64), array([3], dtype=int64))

```python
>>> inf= sm.tsa.arma_order_select_ic(dtepts, max_ar=7,
        max_ma=7, ic=['aic', 'bic', 'hqic'], trend='c')
>>> inf.aic_min_order
(1, 3)
>>> inf.bic_min_order
(1, 1)
>>> inf.hqic_min_order
(1, 3)
>>> arma11= ARMA(dtepts, order=(1,1)).fit(trend='c', disp=False)
# here ARMA()=sm.tsa.ARMA()
>>> print(arma11.summary())
```

ARMA Model Results
==============================================================================
Dep. Variable:                   dtep   No. Observations:                  105
Model:             ARMA(1, 1)   Log Likelihood                 69.356
Method: css-mle   S.D. of innovations              0.124
Date:                Wed, 17 Jul 2019   AIC                           -130.713
Time:                        13:33:56   BIC                           -120.097
Sample:                    12-31-1881   HQIC                         -126.411
                         - 12-31-1985
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.0053      0.002      2.196      0.030       0.001       0.010
ar.L1.y        0.3926      0.118      3.329      0.001       0.161       0.624
ma.L1.y       -0.8876      0.060    -14.738      0.000      -1.006      -0.770
==============================================================================
Roots
==============================================================================
                 Real           Imaginary           Modulus         Frequency
------------------------------------------------------------------------------
AR.1            2.5473           +0.0000j           2.5473           0.0000
MA.1            1.1266           +0.0000j           1.1266           0.0000
------------------------------------------------------------------------------

```python
>>> resid11 = arma11.resid
>>> stats.normaltest(resid11)
NormaltestResult(statistic=0.21129120460097417,
                pvalue=0.8997434585916072)
>>> plot_ResidDiag(resid11,noestimatedcoef=2,nolags=20,lag=25)
>>> plt.show()
# noestimatedcoef = number of estimated coefficients
# nolags = max number of added terms in LB statistic.
# lag = number of lags for ACF
```

```python
>>> arma11.plot_predict(start='1960-12', end='1990-12')
>>> plt.show()
# the following is for statsmodels of v. 0.13.0 and later
>>> from PythonTsa.Selecting_arma2 import choose_arma2
>>> choose_arma2(dtepts, max_p=7, max_q=7, ctrl=1.03)
>>> from statsmodels.tsa.arima.model import ARIMA
>>> arma11=ARIMA(dtepts, order=(1,0,1),trend='c').fit()
>>> pred=arma11.get_prediction(start='1960-12', end='1990-12')
>>> predicts=pred.predicted_mean
>>> predconf=pred.conf_int()
>>> predf=pd.concat([dtepts['1960-12-31':], predicts,
            predconf['1986-01-31':]], axis=1)
>>> predf.plot(); plt.show()
```

示例 4.4（1950年1月至1988年6月的美国政府国库券）文件夹Ptsadata中的时间序列数据集“USbill”包含了1950年1月至1988年6月期间美国3个月期政府国库券的月度利率。在使用该时间序列数据之前，我们预留了最后六项用于预测比较。其时间序列图如图4.16所示，可以很容易地看出该时间序列是非平稳的。为了使其平稳，我们对其取对数，然后对对数序列进行一阶差分。观察图4.17和图4.18，并注意到KPSS检验的p值大于0.1，可以得出差分后的对数序列是平稳的。

现在让我们为模型选择可行的阶数。检查图4.18并根据表3.1，我们可能会选择(6,0)或(0,6)作为模型的阶数。另一方面，使用函数choose_arma，我们得到阶数(6, 0)和(0, 1)，而使用函数sm.tsa.arma_order_select_ic，我们得到阶数(6,7), (0, 1)和(6,0)。我们注意到这三种方法都得出了阶数(6,0)。因此，我们取(6,0)作为模型的阶数。阶数为(0, 1), (0,6)或(6,7)的模型留给读者作为练习。为了预测方便，我们采用Python包statsmodels中的函数ARIMA()来估计我们的模型。两者之间的区别在于

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_143_0.png)

图 4.16 美国国库券月度利率的时间序列图

pyTSA_USbill

## 4.6 示例

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_144_0.png)

图 4.17 美国国库券利率对数差分后的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_144_1.png)

图 4.18 美国国库券利率对数差分后的自相关函数（ACF）和偏自相关函数（PACF）图

ARIMA( ) 与 ARMA( ) 的区别在于前者包含差分运算，而后者不包含。此时，使用序列 $y_1 = \log(y)$（即 $\log(Y_t)$）来构建模型。估计的模型如下：

```
X_t = 0.439X_{t-1} - 0.186X_{t-2} + 0.088X_{t-3} + 0.045X_{t-4} - 0.010X_{t-5} - 0.207X_{t-6} + \varepsilon_t
```

表 4.1 1988年美国国库券利率预测值与实际值的比较

| 时间 | 1月 | 2月 | 3月 | 4月 | 5月 | 6月 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 实际利率 | 5.81 | 5.66 | 5.70 | 5.91 | 6.26 | 6.46 |
| 预测利率 | 5.87 | 5.78 | 5.64 | 5.66 | 5.78 | 5.80 |

其中，滞后4期和5期的估计系数不显著，这无关紧要，但滞后6期的估计系数是显著的，这很重要，因为阶数 $p = 6$。从图 4.19 的顶部和第三幅子图分别显示的 $p$-值图和 ACF 图来看，估计的 AR(6) 模型对序列 $X_t = \log(Y_t) - \log(Y_{t-1})$（其中 $Y_t$ 是原始序列）拟合得非常好。图 4.19 第二幅子图中的 Q-Q 图以及正态性检验结果表明，残差不服从正态分布。一个有趣的现象是，图 4.19 第三幅和底部子图分别显示的残差 ACF 图和残差平方 ACF 图表明，残差序列不存在自相关性，而残差平方序列存在自相关性。这一现象表明残差具有 ARCH 效应。

在本例开始时，我们留出了一个大小为 6 的子样本用于与预测值进行比较。现在让我们通过比较来观察表 4.1。我们高兴地看到，前3个月的预测值与实际值非常接近。遗憾的是，后3个月的预测值与实际值不太接近。然而，这是很常见的，因为无论你使用什么方法，离现在越远，就越难预测。此外，从图 4.20 所示的样本外和样本内预测来看，我们可以说预测效果非常出色。

最后，你可以使用以下 Python 代码来重现本例中的所有结果和图表。

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> import statsmodels.api as sm
>>> from PythonTsa.Selecting_arma import choose_arma
>>> from statsmodels.tsa.arima_model import ARIMA
# 对于 statsmodels 0.13.0 及更高版本，请参见下面的最后代码
>>> from PythonTsa.ModResidDiag import plot_ResidDiag
>>> from scipy import stats
>>> from PythonTsa.datadir import getdtapath
>>> dtapath=getdtapath()
>>> rat=pd.read_csv(dtapath + 'USbill.csv',header=None)
>>> rat.tail(6)
      0     1
456  1988/1/31  5.81
457  1988/2/29  5.66
458  1988/3/31  5.70
459  1988/4/30  5.91
460  1988/5/31  6.26
461  1988/6/30  6.46
>>> y=rat[:456]
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_146_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_146_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_146_2.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_146_3.png)

图 4.19 美国国库券序列对数的 ARIMA(6,1,0) 诊断图

pyTSA_USbill

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_147_0.png)

图 4.20 美国国库券利率对数的样本外和样本内预测

```
# 留出最后6项用于预测比较
>>> y.tail(6)
            0      1
450  1987/7/31  5.69
451  1987/8/31  6.04
452  1987/9/30  6.40
453  1987/10/31  6.13
454  1987/11/30  5.69
455  1987/12/31  5.77
>>> y.rename(columns={0:'time', 1:'bill'},inplace=True)
# ARIMA 要求列名为 '字符串'。
>>> dates=pd.date_range('1950-1',periods=len(y),freq='M')
>>> y.index=dates
>>> y=y['bill']
>>> y.plot(); plt.show()
>>> ly=np.log(y)
>>> dly=ly.diff(1)
>>> dly=dly.dropna()
>>> dly.plot(); plt.show()
>>> acf_pacf_fig(dly, both=True, lag=24)
>>> plt.show()
>>> sm.tsa.stattools.kpss(dly, regression="c", nlags='auto')
InterpolationWarning:
  p-value is greater than the indicated p-value
(0.06937042978189786, 0.1, 5,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> choose_arma(dly, max_p=6, max_q=7, ctrl=1.05)
AIC:
           0          1          2          3  ...          6          7
0        NaN -1017.97  -1015.99  -1014.41  ...  -1018.82  -1032.96
1  -1000.99  -1015.99        NaN        NaN  ...        NaN  -1031.27
2  -1012.98  -1014.34  -1012.87  -1019.94  ...  -1028.06        NaN
3 -1016.75 -1014.94     NaN     NaN ...     NaN     NaN
4 -1015.37 -1013.88 -1028.33     NaN ...     NaN     NaN
5 -1018.71 -1025.74 -1031.12     NaN ...     NaN     NaN
6 -1036.71 -1034.72 -1034.68     NaN ...     NaN     NaN
AIC minimum is -1036.71
(p, q)= (array([6], dtype=int64), array([0], dtype=int64))
BIC:
          0          1          2          3 ...          6          7
0       NaN -1005.61   -999.51   -993.81 ...   -985.86   -995.87
1  -988.63   -999.51        NaN        NaN ...        NaN   -990.07
2  -996.50   -993.74   -988.15   -991.09 ...   -986.86        NaN
3  -996.15   -990.22        NaN        NaN ...        NaN        NaN
4  -990.65   -985.04   -995.37        NaN ...        NaN        NaN
5  -989.86   -992.78   -994.04        NaN ...        NaN        NaN
6 -1003.75   -997.63   -993.48        NaN ...        NaN        NaN
BIC minimum is -1005.61
(p, q)= (array([0], dtype=int64), array([1], dtype=int64))
HQIC:
          0          1          2          3 ...          6          7
0       NaN -1013.10 -1009.50 -1006.30 ... -1005.84 -1018.35
1  -996.12 -1009.50        NaN        NaN ...        NaN -1015.04
2 -1006.48 -1006.23 -1003.13 -1008.57 ... -1011.83        NaN
3 -1008.63 -1005.20        NaN        NaN ...        NaN        NaN
4 -1005.63 -1002.52 -1015.34        NaN ...        NaN        NaN
5 -1007.34 -1012.75 -1016.51        NaN ...        NaN        NaN
6 -1023.73 -1020.11 -1018.45        NaN ...        NaN        NaN
HQIC minimum is -1023.73
(p, q)= (array([6], dtype=int64), array([0], dtype=int64))
>>> res = sm.tsa.arma_order_select_ic(dly, max_ar=6, max_ma=7,
        ic=['aic', 'bic', 'hqic'], trend='nc')
# 对于 statsmodels 0.13.0 及更高版本，使用 trend='n'
>>> res.aic_min_order
(6, 7)
>>> res.bic_min_order
(0, 1)
>>> res.hqic_min_order
(6, 0)
>>> arima610=ARIMA(ly, order=(6,1,0)).fit(trend='nc')
# 常数项显著为零。
>>> print(arima610.summary())
                        ARMA Model Results                        
=================================================================
Dep. Variable:              D.bill   No. Observations:          455
Model:             ARMA(6, 1, 0)   Log Likelihood          525.973
Method: css-mle   S.D. of innovations      0.076
Date: Sun, 12 May 2019   AIC                  -1037.946
Time: 20:24:03   BIC                  -1009.104
Sample: 02-28-1950   HQIC                 -1026.583
         - 12-31-1987
-----------------------------------------------------------------
                coef    std err          z      P>|z|      [0.025      0.975]
-----------------------------------------------------------------
ar.L1.D.bill  0.4385      0.046      9.561      0.000       0.349       0.528
ar.L2.D.bill -0.1860      0.050     -3.697      0.000      -0.285      -0.087
ar.L3.D.bill  0.0878  0.051  1.712  0.088  -0.013  0.188
ar.L4.D.bill  0.0445  0.051  0.866  0.387  -0.056  0.145
ar.L5.D.bill -0.0101  0.051  -0.200  0.841  -0.109  0.089
ar.L6.D.bill -0.2065  0.046  -4.497  0.000  -0.296  -0.116

Roots

| Real | Imaginary | Modulus | Frequency |
|---|---|---|---|
| AR.1 | 1.0999 | -0.5491j | 1.2293 | -0.0737 |
| AR.2 | 1.0999 | +0.5491j | 1.2293 | 0.0737 |
| AR.3 | 0.0861 | -1.2211j | 1.2242 | -0.2388 |
| AR.4 | 0.0861 | +1.2211j | 1.2242 | 0.2388 |
| AR.5 | -1.2105 | -0.8205j | 1.4624 | -0.4052 |
| AR.6 | -1.2105 | +0.8205j | 1.4624 | 0.4052 |

```
>>> resid610=arima610.resid
>>> plot_ResidDiag(resid610,noestimatedcoef=6,nolags=24,lag=24)
>>> plt.show()
>>> stats.normaltest(resid610)
NormaltestResult(statistic=67.59229104473481,
    pvalue=2.10145691355842e-15)
>>>fo=arima610.predict(start='1988-01',end='1988-06',typ='levels')
#typ='levels' 意味着：预测变量 'ly' 的水平值。
#typ='linear' 用于预测 'dly'
>>> np.exp(fo)
1988-01-31    5.871458
1988-02-29    5.776394
1988-03-31    5.639406
1988-04-30    5.663803
1988-05-31    5.783622
1988-06-30    5.798004
Freq: M, dtype: float64
>>> arima610.plot_predict(start='1980-01', end='1988-06')
>>> plt.show()
# 以下代码适用于 statsmodels v. 0.13.0 及更高版本
>>> from PythonTsa.Selecting_arma2 import choose_arma2
>>> choose_arma2(dly, max_p=6, max_q=7, ctrl=1.05)
>>> from statsmodels.tsa.arima.model import ARIMA
>>> arima610=ARIMA(ly, order=(6,1,0),trend='n').fit()
>>> pred=arima610.get_prediction(start='1980-01',end='1988-06')
>>> predicts=pred.predicted_mean
>>> predconf=pred.conf_int()
>>> np.exp(predicts.tail(6))
>>> predf=pd.concat([ly['1980-01-31':], predicts,
                predconf['1988-01-31':]], axis=1)
>>> predf.plot(); plt.show()
```

## 问题

4.1 使用函数 `sm.tsa.arma_order_select_ic` 来确定阶数 $(p, q)$，以便为示例 4.1 中的时间序列数据 NAO 构建 ARMA$(p, q)$ 模型。然后估计一个 $(p, q) \neq (1, 0)$ 的 ARMA$(p, q)$ 模型并进行解释。

4.2 对于示例 4.2 中的模拟时间序列样本，我们观察到其偏自相关函数（PACF）如图 4.7 所示，似乎在滞后 3 之后截尾。因此，可以使用 ARMA(3,0) 模型来拟合该样本。请构建此模型，并将其与示例 4.2 中的拟合模型进行比较。

4.3 我们得到了示例 4.3 中的时间序列 `dtepts`。现在使用 ARMA(1,3) 模型对其进行拟合，然后将拟合模型与示例 4.3 中估计的 ARMA(1,1) 模型进行比较。

4.4 分别使用 ARIMA(6,1,7)、ARIMA(0,1,1) 和 ARIMA(0,1,6) 模型来拟合示例 4.4 中的数据 `ly`。它们是合适的模型吗？为什么？

4.5 假设时间序列 $X_t$ 服从 MA(1) 模型 $X_t = \varepsilon_t + \theta \varepsilon_{t-1}, \varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2)$。推导该序列的创新算法。

4.6 对于 AR(1) 模型 $X_t = \varphi X_{t-1} + \varepsilon_t$，求系数 $\varphi$ 和 $\sigma_\varepsilon^2$ 的矩估计。

4.7 对于 MA(1) 模型 $X_t = \varepsilon_t + \theta \varepsilon_{t-1}$，求系数 $\theta$ 的矩估计，并给出你的评论。

4.8 对于一个因果且可逆的 ARMA(1, 1) 模型 $X_t - \varphi X_{t-1} = \varepsilon_t + \theta \varepsilon_{t-1}, \varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2)$，推导创新算法，并求一步预测值 $\hat{X}_{n+1}$。

4.9 设 $X_t$ 是一个因果且可逆的时间序列，其均值为 $\mu$，并满足 ARMA(1,1) 模型：

$$(1 - \varphi B)(X_t - \mu) = \varepsilon_t - \theta \varepsilon_{t-1}$$

- (1) 推导预测函数 $\hat{X}_n(h)$ 关于 $\varphi, \theta$ 和 $\varepsilon_t$ 的公式。
- (2) 当 $h \to \infty$ 时，$\hat{X}_n(h)$ 会趋向于什么？解释这个极限。
- (3) 求 $\text{Var}(e_n(h))$ 的公式。$\lim_{h \to \infty} \text{Var}(e_n(h))$ 是多少？

## 第5章
非平稳时间序列模型

本章重点介绍 Box-Jenkins 方法，用于为非平稳时间序列构建模型。它包含了第 4 章介绍的非季节性时间序列的 ARIMA 建模，以及本章将要讨论的季节性时间序列的 SARIMA 建模。通过案例研究，我们演示了如何使用 Python 实现 Box-Jenkins 方法。此外，我们还讨论了 REGARMA 模型。

## 5.1 Box-Jenkins 方法

在第 4 章中，我们考虑了非季节性时间序列的建模问题。我们采用的流程如下：如果一个时间序列是非平稳的，我们通过差分（有时加上变换）使其平稳，然后使用适当的 ARMA 模型来拟合差分后的数据。这是 Box-Jenkins 建模方法的一个特例（参见 Box 等人 2016）。对于季节性时间序列，也提出了类似的方法来建模。

### 5.1.1 季节性差分

假设我们有一个具有趋势和季节周期 $s$ 的非平稳时间序列 $\{X_t\}$。如果差分序列

$$Y_t = \nabla^d \nabla_s^D X_t = (1 - B)^d (1 - B^s)^D X_t \quad (5.1)$$

是平稳的，那么我们就可以开始考虑为 $\{Y_t\}$ 寻找一个合适模型的问题。在公式 (5.1) 中，$B$ 是后移算子；$\nabla^d = (1 - B)^d$ 是 $d$ 阶（普通）差分；$\nabla_s^D = (1 - B^s)^D$ 是 $D$ 阶季节性差分。在大多数情况下，$D \leq 2$。注意，公式 (5.1) 中的差分会丢失 $d + Ds$ 个数据点，也就是说，$\{Y_t\}$ 比 $\{X_t\}$ 少 $d + Ds$ 个数据点。现在让我们看一个实际的例子。

示例 5.1（美国 20 岁及以上女性月度就业数据） 文件夹 Ptsadata 中的时间序列数据集 “USFemalesAged20+Job1948-81” 来自 Andrews 和 Herzberg 数据集。它是 1948 年至 1981 年美国 20 岁及以上女性的月度就业数据。其季节性图如图 5.1 所示，它们显示出几乎相同的模式。从其时间序列图（图 5.2）以及其子序列（1963–1965）的时间序列图（图 5.3）中，我们可以观察到该时间序列同时具有趋势和季节性，尽管季节性受到噪声影响，似乎不是那么强。因此，(1) 我们对数据进行一次季节性差分，然后进行一阶差分；(2) 我们检查差分后的序列是否平稳。Python 函数 `sm.tsa.statespace.tools.diff` 可以用于同时实现季节性差分和普通差分。其用法在下面的 Python 代码中进行了演示。在本例中，$D = 1; s = 12$；且 $d = 1$。经过双重差分后，差分序列 dDx 从 1949 年 2 月开始，丢失了 $Ds + d = 13$ 个数据点。从其时间序列图（图 5.4）或其 KPSS 平稳性检验的 $p$ 值 $> 0.1$ 来看，很容易看出差分后的序列是平稳的。更重要的是，我们发现差分后的序列具有季节性相关性，因为图 5.5 中季节性滞后 12 处的 ACF 值显著不为零。因此，一个问题出现了：如何对季节性相关性进行建模？

```python
>>> import pandas as pd
>>> import numpy as np
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from statsmodels.graphics.tsaplots import month_plot
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_csv(dtpath + 'USFemalesAged20+Job1948-81.csv', header=None)
>>> dates = pd.date_range(start='1948-01',periods=len(x),freq='M')
>>> x.index=dates
>>> x=pd.Series(x[0])
>>> month_plot(x); plt.show()
>>> x.plot(); plt.show()
>>> x['1963-01' : '1965-12'].plot(marker='.'); plt.show()
>>> dDx=sm.tsa.statespace.tools.diff(x,k_diff=1,k_seasonal_diff=1,seasonal_periods=12)
# k_diff 是普通差分的阶数。
# k_seasonal_diff 是季节性差分的阶数。
# seasonal_periods 是季节周期。
>>> dDx.head()
1949-02-28    -124.0
1949-03-31     -21.0
1949-04-30     126.0
1949-05-31     166.0
1949-06-30    -56.0
Freq: M, Name: 0, dtype: float64
>>> dDx.plot(); plt.show()
>>> acf_pacf_fig(dDx, both=True, lag=36)
>>> plt.show()
>>> sm.tsa.kpss(dDx, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.022502332513746816, 0.1, 5,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
```

### 5.1.2 SARIMA 模型

众所周知，我们使用 ARMA 模型来刻画时间序列的普通相关性，而 ARMA 模型的形式为 $\varphi(B)Y_t = \theta(B)\varepsilon_t$，这提醒我们可以使用 $\Phi(B^s)Y_t = \Theta(B^s)\varepsilon_t$ 这样的形式来对季节性相关性进行建模。如果一个时间序列同时具有普通相关性和季节性相关性，例如，示例 5.1 中的差分序列就具有这两种相关性（可以从图 5.5 中观察到），那么我们应该将 $\varphi(B)Y_t = \theta(B)\varepsilon_t$ 和 $\Phi(B^s)Y_t = \Theta(B^s)\varepsilon_t$ 结合起来，以便对这两种类型的相关性进行建模。这引出了以下定义。

**定义 5.1** 如果 $d$ 和 $D$ 是非负整数，$B$ 是后移算子，那么时间序列 $\{X_t\}$ 是一个具有*季节周期* $s$ 的 SARIMA$(p, d, q)(P, D, Q)_s$ 过程，如果差分序列 $Y_t = (1 - B)^d(1 - B^s)^D X_t$ 是平稳的，并且 $\{X_t\}$ 满足以下模型

$$\varphi(B)\Phi(B^s)(1 - B)^d(1 - B^s)^D X_t = \theta(B)\Theta(B^s)\varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2) \qquad (5.2)$$

其中 $\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p$ ($\varphi_p \neq 0$) 和 $\theta(z) = 1 + \theta_1 z + \cdots + \theta_q z^q$ ($\theta_q \neq 0$)，众所周知，分别是 AR 多项式和 MA 多项式；而 $\Phi(z) = 1 - \Phi_1 z - \cdots - \Phi_P z^P$ ($\Phi_P \neq 0$) 和 $\Theta(z) = 1 + \Theta_1 z + \cdots + \Theta_Q z^Q$ ($\Theta_Q \neq 0$) 分别称为*季节性 AR 多项式*和*季节性 MA 多项式*。此外，公式 (5.2) 本身被称为 SARIMA$(p, d, q)(P, D, Q)_s$ 模型，其中仍然要求 $Y_t = (1 - B)^d(1 - B^s)^D X_t$ 是平稳的。

关于定义 5.1 的五点说明如下：

- 正如 $\varphi(B)$ 和 $\theta(B)$ 都是用于建模普通相关性一样，$\Phi(B^s)$ 和 $\Theta(B^s)$ 都是用于建模季节性相关性。
- 与 ARMA 建模一样，我们要求为 $Y_t = (1 - B)^d(1 - B^s)^D X_t$ 得到的模型 SARMA$(p, q)(P, Q)_s$ 既是因果的又是可逆的。可以证明，得到的模型是因果的，当且仅当对于任何 $|z| \leq 1$，$\varphi(z) \neq 0$ 且 $\Phi(z) \neq 0$；它是可逆的，当且仅当对于任何 $|z| \leq 1$，$\theta(z) \neq 0$ 且 $\Theta(z) \neq 0$。注意 $\Phi(z)$ 和 $\Theta(z)$ 的次数分别是 $P$ 和 $Q$，而不是 $Ps$ 和 $Qs$（参见 Brockwell 和 Davis 2016 年第 177 页的说明 1）。

## 5.1 季节性ARIMA模型

• 如果 $X_t$ 是平稳的，即 $d = D = 0$，则模型 (5.2) 简化为 $\varphi(B)\Phi(B^s)X_t = \theta(B)\Theta(B^s)\varepsilon_t$，即 SARMA$(p, q)(P, Q)_s$ 模型。

• 如果 $p = q = d = 0$，则模型 (5.2) 简化为 $\Phi(B^s)(1 - B^s)^D X_t = \Theta(B^s)\varepsilon_t$，称为（纯）SARIMA$(P, D, Q)_s$ 模型。

• 如果 $X_t$ 是平稳的，即 $d = D = 0$ 且 $p = q = 0$，则模型 (5.2) 简化为 $\Phi(B^s)X_t = \Theta(B^s)\varepsilon_t$，称为（纯）SARMA$(P, Q)_s$ 模型。此外，如果 $Q = 0$，SARMA$(P, Q)_s$ 简化为（纯）SAR$(P)_s$；如果 $P = 0$，SARMA$(P, Q)_s$ 简化为（纯）SMA$(Q)_s$。

### 例 5.2（纯季节性AR、MA和ARMA模型）

假设时间序列 $\{X_t\}$ 是平稳的，季节周期为4，满足 $f(X_t, \varepsilon_t) = 0$，则

(1) 如果方程 $f(X_t, \varepsilon_t) = 0$ 可以表示为

$$ (1 - 0.36B^4)X_t = \varepsilon_t \text{ 或 } X_t = 0.36X_{t-4} + \varepsilon_t, $$

那么它是一个季节周期为4的季节性AR(1)模型，即一个纯SAR$(1)_4$模型。

(2) 如果方程 $f(X_t, \varepsilon_t) = 0$ 可以表示为

$$ X_t = (1 + 0.46B^4)\varepsilon_t \text{ 或 } X_t = \varepsilon_t + 0.46\varepsilon_{t-4}, $$

那么它是一个季节周期为4的季节性MA(1)模型，即一个纯SMA$(1)_4$模型。

(3) 如果方程 $f(X_t, \varepsilon_t) = 0$ 可以表示为

$$ (1 - 0.36B^4)X_t = (1 + 0.46B^4)\varepsilon_t \text{ 或 } X_t - 0.36X_{t-4} = \varepsilon_t + 0.46\varepsilon_{t-4}, $$

那么它是一个季节周期为4的季节性ARMA(1,1)模型，即一个纯SARMA$(1, 1)_4$模型。

现在让我们绘制它们的真实ACF和PACF，然后观察这些图。以下是我们运行的Python代码。

```python
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.True_acf import Tacf_pacf_fig
>>> ar1=np.array([1,0,0,0,-0.36])
>>> Tacf_pacf_fig(ar=ar1,ma=[1], both=True, lag=20)
>>> plt.show()
>>> ma1=np.array([1,0,0,0,0.46])
>>> Tacf_pacf_fig(ar=[1], ma=ma1, both=True, lag=20)
>>> plt.show()
>>> Tacf_pacf_fig(ar=ar1, ma=ma1, both=True, lag=20)
>>> plt.show()
```

从图5.6所示的纯SAR$(1)_4$模型的真实ACF和PACF图中，我们看到真实PACF在季节滞后4之后截尾，并且在滞后1、2和3处全为零，而真实ACF在季节滞后4、8等处拖尾。从图5.7所示的纯SMA$(1)_4$模型的真实ACF和PACF图中，我们看到真实ACF在季节滞后4之后截尾，并且在滞后1、2和3处全为零，而真实PACF在季节滞后4、8等处拖尾。从图5.8所示的纯SARMA(1, 1)₄模型的真实ACF和PACF图中，我们看到真实ACF和PACF都在季节滞后4、8等处拖尾，而在任何整数k对应的滞后 $h \neq ks$ 处两者都为零。

**表5.1 纯SARMA模型的ACF和PACF性质**

| | SMA(Q)s | SAR(P)s | SARMA(P, Q)s (P > 0, Q > 0) |
|---|---|---|---|
| ACF | 在滞后Qs之后截尾 | 在滞后ks (k = 1, 2, ...)处拖尾 | 在滞后ks (k = 1, 2, ...)处拖尾 |
| PACF | 在滞后ks (k = 1, 2, ...)处拖尾 | 在滞后Ps之后截尾 | 在滞后ks (k = 1, 2, ...)处拖尾 |

注：无论是ACF还是PACF，它们在滞后 $l \neq ks$（k为任意整数）处的值都为零。

例5.2展示了三种纯SARMA模型的ACF和PACF性质。将这些性质推广，我们可以得到表5.1，该表在识别仅具有季节性相关的时间序列的纯SARMA模型时很有用。然而，在实践中，具有季节周期的平稳时间序列往往同时具有季节性相关性和普通相关性。此外，这类时间序列往往来自SARMA(p, q)(P, Q)s过程。例如，从例5.1中差分序列的ACF图（图5.5）中，我们看到仅在滞后2、3和季节滞后12处的ACF值显著非零。换句话说，差分序列同时具有季节性相关性和普通相关性，我们可以认为该差分序列是由SARMA(0, 2)(0, 1)12过程生成的。为了更好地理解一般SARMA(p, q)(P, Q)s模型的ACF和PACF行为，让我们看下面的例子。

### 例 5.3（模拟SARMA过程）

现在我们有三个季节周期为4的SARMA过程如下：

(1) 它是一个 SAR(1)(1)₄ = SARMA(1, 0)(1, 0)₄ 过程

$$(1 - 0.2B)(1 - 0.3B^4)X_t = \varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 2^2),$$

它是 $(1 - \varphi_1 B)(1 - \Phi_1 B^4)X_t = \varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, \sigma_\varepsilon^2)$ 的一个特例。我们首先模拟该过程的一个大小为1000的样本，然后绘制如图5.9所示的样本ACF和PACF。从PACF图中，我们看到仅在滞后1和季节滞后4处PACF值显著非零。从ACF图中，我们发现ACF在季节滞后4、8等处拖尾。换句话说，如果我们想使用模拟样本作为数据集来建立时间序列模型，我们可以使用SAR(1)(1)₄模型来拟合该样本。通过执行相应的Python命令，我们得到 $\varphi_1$、$\Phi_1$ 和 $\sigma_\varepsilon^2$ 的估计值分别为0.1748、0.3334和4.1549。它们都显著非零，并且分别接近真实值0.2、0.3和4。关于使用Python构建SARMA模型的详细信息，请参见第5.2节。

(2) 它是一个 SMA(1)(1)₄ = SARMA(0, 1)(0, 1)₄ 过程

$$X_t = (1 + 0.5B)(1 + 0.4B^4)\varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 2^2),$$

它是 $X_t = (1 + \theta_1 B)(1 + \Theta_1 B^4)\varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, \sigma_\varepsilon^2)$ 的一个特例。该过程模拟样本的ACF和PACF图如图5.10所示。从ACF图中，我们观察到在滞后1和季节滞后4处，ACF值显著非零，并且季节性ACF在季节滞后 $1s = 4$ 之后截尾。此外，滞后3和5处的ACF值似乎也显著非零。事实上，对于SMA(1)(1)₄模型，容易证明

$$\rho_1 = \frac{\theta_1}{1+\theta_1^2}, \quad \rho_4 = \frac{\Theta_1}{1+\Theta_1^2}, \quad \rho_3 = \rho_5 = \frac{\theta_1\Theta_1}{(1+\theta_1^2)(1+\Theta_1^2)}, \quad \rho_k = 0 \ (k \neq 1, 3, 4, 5).$$

因此，只要 $\theta_1 \neq 0$ 且 $\Theta_1 \neq 0$，那么 $\rho_3 = \rho_5 \neq 0$。此外，对于所有 $k > 5$，我们有 $\rho_k = 0$。那么，我们是否可以选择 $q = 5$ 作为所需模型SMA($q$)($Q$)₄的阶数？注意滞后3和5与季节滞后4相邻，并且 $\rho_3$ 和 $\rho_5$ 受 $\rho_4$（即 $\Theta_1$）的影响（这种现象在季节性时间序列中很典型）。在这种情况下，$\rho_5$ 的样本值可能不应用于确定SMA($q$)($Q$)₄中MA部分的阶数。也许你会认为证据不够充分。好吧，让我们使用SMA(5)(1)₄模型来拟合模拟样本。结果显示在以下Python代码中。我们看到 $\theta_2, \theta_3, \theta_4, \text{和} \theta_5$ 的估计值都显著为零，而 $\theta_1 \text{和} \Theta_1$ 的估计值显著非零。也就是说，合适的模型应该是SMA(1)(1)₄模型。

(3) 它是一个 SARMA(1, 1)(1, 1)₄ 过程

$$(1 - 0.2B)(1 - 0.3B^4)X_t = (1 + 0.5B)(1 + 0.4B^4)\varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 2^2).$$

该过程模拟样本的ACF和PACF图如图5.11所示。从ACF图中，我们发现ACF和季节性ACF都拖尾。从PACF图中，我们看到PACF拖尾，而季节性PACF似乎在滞后 $1s = 4$ 之后截尾。因此，在这种情况下，我们无法通过其ACF或PACF来确定SARMA($p, q$)($P, Q$)ₛ模型的阶数。

## 5.2 SARIMA 模型构建

本节我们将探讨如何为给定的具有季节性的时间序列数据构建合适的 SARIMA 模型，以及如何使用 Python 实现这一过程。

### 5.2.1 基本思路

对于给定的时间序列数据集 $\{X_t\}$，一项艰巨的任务是选择一个合适的模型来拟合它。如果时间序列是非平稳的，无论是季节性还是非季节性，根据 Box-Jenkins 方法，首先，我们应该通过差分（有时加上变换）使其平稳。其次，我们应该为 SARMA$(p, q)(P, Q)_s$ 模型选择阶数 $(p, q)(P, Q)$，该模型用于拟合差分后的序列 $\{Y_t = (1 - B)^d(1 - B^s)^D X_t\}$。第三，估计模型。第四，诊断模型，如果估计的模型不令人满意，我们应该从步骤 1 重新开始。最后，使用得到的模型来预测时间序列未来的走势。在选择阶数 $(p, q)(P, Q)$ 时，作为一个好的经验法则，我们可以通过表 5.1 检查季节性 ACF 和 PACF 来确定阶数 $P$ 或 $Q$；同时，我们也通过表 3.1 检查普通 ACF 和 PACF 来确定阶数 $p$ 或 $q$。如果季节性 ACF 和 PACF 都拖尾，或者普通 ACF 和 PACF 都拖尾，那么我们需要信息准则（如 AICC、BIC 和 HQIC）来识别模型。

众所周知，差分 (5.1) 会丢弃最前面的 $d + Ds$ 个数据点。由于头部的 $d + Ds$ 个残差是在没有使用最终模型的情况下估计的，因此在分析残差时，我们应该舍弃这 $d + Ds$ 个残差，以获得正确的结果。此外，对于季节性时间序列，正如我们在示例 3.3 中看到的，我们应该首先进行季节性差分，如果季节性差分后的序列是平稳的，那么就不应该进行普通差分。

### 5.2.2 案例研究

示例 5.4（重新审视中国季度 GDP） 我们在前面的章节中已经多次分析了中国季度 GDP 序列。从图 1.7 所示的时间序列图中，我们观察到其方差随时间推移变得越来越大。因此，我们首先对序列 $x$ 取对数，得到对数序列 $\ln x$。然后，我们对对数序列进行季节性差分和一阶差分，得到差分后的对数序列 $dD\ln x$。很容易看出序列 $dD\ln x$ 是平稳的（图 5.12）。从图 5.13 所示的 ACF 和 PACF 图来看，普通 ACF 和 PACF 似乎都拖尾，并且滞后 1 的 ACF 值和 PACF 值都非常显著。因此，阶数 $(p, q) = (1, 1)$、$(p, q) = (2, 0)$ 和 $(p, q) = (0, 2)$ 都是备选方案。这里我们选择 $(p, q) = (0, 2)$，另外两个留作练习。另一方面，季节性 PACF 值在滞后 4、8、12、16 等处没有显著非零；季节性 ACF 值在滞后 4 和 8 处没有显著非零，而滞后 12 的季节性 ACF 值似乎显著。因此，阶数 $(P, Q) = (0, 0)$ 和 $(P, Q) = (0, 3)$ 是备选方案。我们这里选择阶数 $(P, Q) = (0, 0)$，另一个留给读者。总之，我们选择模型 SARIMA(0, 1, 2)(0, 1, 0)$_4$ 来拟合对数序列 $\ln x$。

图 5.11 示例 5.3 中模型 SARMA(1, 1)(1, 1)4 的样本 ACF 和 PACF

```python
# Below is the code for Example 5.3 (1).
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> phi = np.r_[0.2]
>>> theta = np.r_[0.0]
>>> Phi = np.r_[0.3]
>>> Theta = np.r_[0.0]
>>> sigma2=4.0
>>> params=np.r_[phi, theta, Phi, Theta, sigma2]
>>> sarsim=sm.tsa.SARIMAX([0], order=(1,0,1), seasonal_order=(1,0,1,4)).simulate(params=params,nsimulations=1000)
>>> simts=pd.Series(sarsim)
>>> acf_pacf_fig(simts, both=True, lag=24)
>>> plt.show()
>>> sarima1010 = sm.tsa.SARIMAX(simts, order=(1,0,0), seasonal_order=(1,0,0,4))
>>> sarimaRes1010=sarima1010.fit(disp=False)
>>> print(sarimaRes1010.summary())
```

SARIMAX Results
==============================================================================
Dep. Variable:                  y   No. Observations:                 1000
Model:             SARIMAX(1,0,0)x(1,0,0,4)   Log Likelihood            -2131.336
Date:                Sun, 29 Sep 2019   AIC                           4268.672
Time:                        05:29:11   BIC                           4283.395
Sample:                             0   HQIC                          4274.268
                                   - 1000
Covariance Type:                  opg
==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ar.L1          0.1748      0.032      5.490      0.000       0.112       0.237
ar.S.L4        0.3334      0.030     11.160      0.000       0.275       0.392
sigma2         4.1549      0.190     21.822      0.000       3.782       4.528
==============================================================================
Ljung-Box (Q):                 31.63   Jarque-Bera (JB):              0.83
Prob(Q):                        0.82   Prob(JB):                       0.66
Heteroskedasticity (H):         0.95   Skew:                          -0.05
Prob(H) (two-sided):            0.65   Kurtosis:                       2.90
==============================================================================
Warnings:
[1] Covariance matrix calculated using the outer product of gradients (complex-step).
# the estimates may be a little different as simulated sample
# may be different for every simulation.
# Below is the code for Example 5.3 (2).
>>> phi = np.r_[0.0]
>>> theta = np.r_[0.5]
>>> Phi = np.r_[0.0]
>>> Theta = np.r_[0.4]
>>> sigma2=4.0
>>> params=np.r_[phi, theta, Phi, Theta, sigma2]
>>> smasim=sm.tsa.SARIMAX([0], order=(1,0,1), seasonal_order=(1,0,1,4)).simulate(params=params,nsimulations=1000)
>>> simts=pd.Series(smasim)
>>> acf_pacf_fig(simts, both=True, lag=24)
>>> plt.show()
>>> sarima0501 = sm.tsa.SARIMAX(simts, order=(0,0,5), seasonal_order=(0,0,1,4))  # now order=(0,0,[1,1,1,0,1])
>>> sarimaRes0501=sarima0501.fit(disp=False)
>>> print(sarimaRes0501.summary())
```

SARIMAX Results
==============================================================================
Dep. Variable:                      y   No. Observations:               1000
Model:             SARIMAX(0,0,5)x(0,0,1,4)   Log Likelihood           -2134.646
Date:                Mon, 30 Sep 2019   AIC                           4283.293
Time:                        20:47:59   BIC                           4317.647
Sample:                             0   HQIC                          4296.350
                                   - 1000
Covariance Type:                  opg
==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ma.L1           0.4811      0.032     14.988      0.000       0.418       0.544
ma.L2          -0.0035      0.036     -0.097      0.923      -0.075       0.068
ma.L3           0.0271      0.037      0.741      0.459      -0.045       0.099
ma.L4           0.0612      0.099      0.616      0.538      -0.133       0.256
ma.L5           0.0292      0.059      0.499      0.618      -0.085       0.144
ma.S.L4         0.3667      0.091      4.026      0.000       0.188       0.545
sigma2          4.1805      0.185     22.577      0.000       3.818       4.543
==============================================================================
Ljung-Box (Q):                 25.80   Jarque-Bera (JB):              2.68
Prob(Q):                        0.96   Prob(JB):                       0.26
Heteroskedasticity (H):         1.09   Skew:                          -0.12
Prob(H) (two-sided):            0.42   Kurtosis:                       3.08
==============================================================================
Warnings:
[1] Covariance matrix calculated using the outer product of gradients (complex-step).

```python
# Below is the code for Example 5.3 (3).
>>> phi = np.r_[0.2]
>>> theta = np.r_[0.5]
>>> Phi = np.r_[0.3]
>>> Theta = np.r_[0.4]
>>> sigma2=4.0
>>> params=np.r_[phi, theta, Phi, Theta, sigma2]
>>> smasim=sm.tsa.SARIMAX([0], order=(1,0,1), seasonal_order=(1,0,1,4)).simulate(params=params,nsimulations=1000)
>>> simts=pd.Series(smasim)
>>> acf_pacf_fig(simts, both=True, lag=24)
>>> plt.show()
```

## 5 非平稳时间序列模型

## 5.2 SARIMA 模型构建

从以下 SARIMAX 结果中，我们看到 $\theta_1$、$\theta_2$ 和 $\sigma_\epsilon^2$ 的估计量都是显著的。从图 5.14 所示的模型诊断图中，我们得出结论：所得模型是合适的，可以写成

$$(1 - B)(1 - B^4) \ln(X_t) = (1 + 0.4940B + 0.2688B^2)\epsilon_t$$

此外，残差序列应具有 ARCH 效应，因为平方残差的 ACF 值在滞后 1 期是显著的。在进行预测时，我们应首先预测 $\ln(X_t)$，然后通过 $X_t = \exp[\ln(X_t)]$ 得到 $X_t$。通过与实际值比较（参见例 2.6），预测值仅勉强令人满意。你可以运行以下 Python 代码来重现本例中的结果。

```python
>>> import pandas as pd
>>> import numpy as np
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.ModResidDiag import plot_ResidDiag
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> x=pd.read_csv(dtpath + 'gdpquarterlychina1992.1-2017.4.csv', header=0)
>>> dates = pd.date_range(start='1992',periods=len(x),freq='Q')
>>> x.index=dates
>>> x=pd.Series(x['GDP'])
>>> lx=np.log(x)
>>> dDlx=sm.tsa.statespace.tools.diff(lx, k_diff=1, k_seasonal_diff=1, seasonal_periods=4)
>>> dDlx.plot(marker='o',ms=3); plt.show()
>>> acf_pacf_fig(dDlx, both=True, lag=44)
>>> plt.show()
>>> sm.tsa.kpss(dDlx, regression='c', nlags='auto')
InterpolationWarning:
  p-value is greater than the indicated p-value
  (0.10298546572401573, 0.1, 4,
  {'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> sarima0200 = sm.tsa.SARIMAX(lx, order=(0,1,2),
                                seasonal_order=(0,1,0,4))
>>> sarimaRes0200=sarima0200.fit(disp=False)
>>> print(sarimaRes0200.summary())
                        SARIMAX Results                        
==============================================================================
Dep. Variable:                    GDP   No. Observations:                  104
Model:             SARIMAX(0,1,2)x(0,1,0,4)   Log Likelihood                274.805
Date:                Thu, 03 Oct 2019   AIC                           -543.610
Time:                        16:18:08   BIC                           -535.824
Sample:                    03-31-1992   HQIC                          -540.460
                         - 12-31-2017                                         
Covariance Type:                      opg                                         
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ma.L1          0.4940      0.080      6.142      0.000       0.336       0.652
ma.L2          0.2688      0.102      2.645      0.008       0.070       0.468
sigma2         0.0002   3.19e-05      7.102      0.000       0.000       0.000
==============================================================================
Ljung-Box (Q):                45.88   Jarque-Bera (JB):              0.02
Prob(Q):                        0.24   Prob(JB):                      0.99
Heteroskedasticity (H):       0.52   Skew:                         -0.00
Prob(H) (two-sided):          0.07   Kurtosis:                      3.07
==============================================================================

Warnings:
[1] Covariance matrix calculated using the outer product of
    gradients (complex-step).
```

```python
>>> resid0200=sarimaRes0200.resid[5:]
# drop 1+4=5 residuals at head.
>>> plot_ResidDiag(resid0200,noestimatedcoef=2,nolags=28,lag=32)
>>> plt.show()
>>> fore0200=sarimaRes0200.predict(start='2018-03-31',
                                end='2018-12-31')
>>> np.exp(fore0200)
2018-03-31    200804.519028
2018-06-30    223319.096238
2018-09-30    235608.407056
2018-12-31    261203.751808
Freq: Q-DEC, dtype: float64
```

例 5.5（1991年7月至2008年6月澳大利亚皮质类固醇药物销售）

文件夹 Ptsadata 中的时间序列数据集“h02July1991June2008”是1991年7月至2008年6月澳大利亚皮质类固醇药物的销售数据（单位：每月百万张处方）。你也可以在 Hyndman 和 Athanasopoulos (2018) 的第 8.9 节中找到它。在下文中，我们将该序列记为 h02。从图 5.15 所示的时间序列图中，我们看到该序列具有很强的季节性。因此，我们首先对其进行季节性差分，然后检查季节性差分后的序列是否平稳。观察图 5.16 所示的时间序列图、图 5.17 所示的 ACF 图以及季节性差分序列的 KPSS 检验结果（p 值大于 0.1），我们得出结论：差分后的序列是平稳的。

考察图 5.17 所示的季节性差分序列的 ACF 和 PACF 图，我们观察到普通 ACF 在滞后 5 期后截尾，普通 PACF 在滞后 3 期后截尾；同时，季节性 ACF 在滞后 12 期后截尾，季节性 PACF 在滞后 24 期后截尾。因此，我们有四个模型可供选择：SARIMA(3, 0, 0)(2, 1, 0)12、SARIMA(3, 0, 0)(0, 1, 1)12、SARIMA(0, 0, 5)(0, 1, 1)12 和 SARIMA(0, 0, 5)(2, 1, 0)12。通过执行相应的 Python 命令并检查估计结果，我们发现只有模型 SARIMA(0, 0, 5)(2, 1, 0)12 值得进一步考虑，其初步估计结果如下表 SARIMAX Results 所示，看起来是完美的。然而，从图 5.18 所示的模型诊断图中，我们看到残差的 Ljung-Box 检验 p 值在滞后 8 和 9 期小于 0.05。因此，初步估计的模型并不合适。注意，ma.L4（即系数 $\theta_4$）的 p 值为 0.065，这表明 $\theta_4 = 0$。因此，我们重新构建模型 SARIMA(0, 0, 5)(2, 1, 0)12，令 $\theta_4 = 0$。此时，从图 5.19 所示的模型诊断图中，我们欣喜地看到 p 值图是完美的，我们得到了一个适合序列 h02 的模型：

$$(1+0.272B^{12}+0.259B^{24})(1-B^{12})X_t = (1+0.205B+0.498B^2+0.510B^3+0.350B^5)\epsilon_t.$$

此外，求解季节性 AR 多项式 $\Phi(z) = 1+0.2718z+0.2590z^2$ 和普通 MA 多项式 $\theta(z) = 1+0.2048z+0.4979z^2+0.5102z^3+0.3496z^5$，我们发现这两个多项式的所有根的模都大于 1。这进一步验证了所得模型是令人满意的。

```python
>>> import pandas as pd
>>> import numpy as np
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
```

>>> from PythonTsa.ModResidDiag import plot_ResidDiag
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> h02=pd.read_csv(dtpath + 'h02July1991June2008.csv', header=0)
>>> dates = pd.date_range(start='1991-07',periods=len(h02),freq='M')
>>> h02.index=dates
>>> h02=pd.Series(h02['h02'])
>>> h02.plot(); plt.show()
>>> Dh02=sm.tsa.statespace.tools.diff(h02, k_diff=0,
                                       k_seasonal_diff=1,seasonal_periods=12)
>>> Dh02.plot(); plt.show()
>>> acf_pacf_fig(Dh02, both=True, lag=36)
>>> plt.show()
>>> sm.tsa.kpss(Dh02, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.30447532679666206, 0.1, 8,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> sarima005210 = sm.tsa.SARIMAX(h02, order=(0,0,5),
                                  seasonal_order=(2,1,0,12))
>>> sarimaMod005210=sarima005210.fit(disp=False)
>>> print(sarimaMod005210.summary())

```
                        SARIMAX 结果
==============================================================================
因变量:                    h02   观测值数量:                  204
模型:             SARIMAX(0,0,5)x(2,1,0,12)   对数似然值                281.231
日期:                Tue, 08 Oct 2019   AIC                           -546.463
时间:                        21:18:54   BIC                           -520.403
样本:                    07-31-1991   HQIC                          -535.908
                         - 06-30-2008                                         
协方差类型:                  opg                                         
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ma.L1          0.2658      0.067      3.938      0.000       0.133       0.398
ma.L2          0.5511      0.072      7.620      0.000       0.409       0.693
ma.L3          0.5679      0.066      8.632      0.000       0.439       0.697
ma.L4          0.1406      0.076      1.848      0.065      -0.009       0.290
ma.L5          0.3591      0.077      4.693      0.000       0.209       0.509
ar.S.L12      -0.2861      0.071     -4.005      0.000      -0.426      -0.146
ar.S.L24      -0.2968      0.077     -3.858      0.000      -0.448      -0.146
sigma2         0.0031      0.000     10.067      0.000       0.002       0.004
==============================================================================
Ljung-Box (Q):                45.79   Jarque-Bera (JB):              5.17
Prob(Q):                        0.24   Prob(JB):                      0.08
异方差性 (H):       1.66   偏度:                         -0.21
Prob(H) (双侧):          0.04   峰度:                      3.69
==============================================================================

警告:
[1] 协方差矩阵使用梯度的外积（复步长法）计算。
```

>>> resid005210=sarimaMod005210.resid[12:]
>>> plot_ResidDiag(resid005210, noestimatedcoef=7, nolags=48, lag=36)
>>> plt.show()
>>> sarima0054210 = sm.tsa.SARIMAX(h02, order=(0,0,[1,1,1,0,1]),
                                  seasonal_order=(2,1,0,12))
# [1,1,1,0,1] 表示默认情况下 ma.L4=0。
>>> sarimaMod0054210=sarima0054210.fit(disp=False)
>>> print(sarimaMod0054210.summary())
```
                        SARIMAX 结果
==============================================================================
因变量:                    h02   观测值数量:                  204
模型:             SARIMAX(0,0,(1,2,3,5))x(2,1,(),12)   对数似然值       279.791
日期:                Tue, 08 Oct 2019   AIC                           -545.583
时间:                        21:47:02   BIC                           -522.780
样本:                    07-31-1991   HQIC                          -536.347
                         - 06-30-2008                                         
协方差类型:                  opg                                         
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ma.L1          0.2048      0.061      3.346      0.001       0.085       0.325
ma.L2          0.4979      0.064      7.787      0.000       0.373       0.623
ma.L3          0.5102      0.069      7.355      0.000       0.374       0.646
ma.L5          0.3496      0.075      4.684      0.000       0.203       0.496
ar.S.L12      -0.2718      0.068     -3.995      0.000      -0.405      -0.138
ar.S.L24      -0.2590      0.074     -3.477      0.001      -0.405      -0.113
sigma2         0.0031      0.000     10.335      0.000       0.003       0.004
==============================================================================
Ljung-Box (Q):                44.03   Jarque-Bera (JB):              4.04
Prob(Q):                        0.31   Prob(JB):                      0.13
异方差性 (H):         1.54   偏度:                         -0.08
Prob(H) (双侧):            0.09   峰度:                      3.69
==============================================================================

警告:
[1] 协方差矩阵使用梯度的外积（复步长法）计算。
```

>>> resid0054210=sarimaMod0054210.resid[12:]
>>> plot_ResidDiag(resid0054210, noestimatedcoef=6, nolags=48, lag=36)
>>> plt.show()
>>> arp=[-0.2590,-0.2718, 1]
>>> aroot=np.roots(arp)
>>> abs(aroot)
array([2.55850611, 1.50908526])
>>> map=[0.3496,0,0.5102,0.4979,0.2048, 1]
>>> maroot=np.roots(map)
>>> abs(maroot)
array([1.13613429, 1.28364679, 1.28364679, 1.23610088, 1.23610088])

## 5.3 REGARMA 模型

众所周知，许多非平稳时间序列往往具有确定性趋势和/或季节性，如果我们能消除趋势和季节性，它们就会变得平稳。在前面的章节中，我们使用差分法来消除趋势和季节性，然后对已经平稳的差分序列拟合 SARMA(p, q)(P, Q)s 模型。在本节中，我们考虑一种特殊类型的非平稳时间序列，其确定性成分可以用回归模型表示，而误差部分可以用 ARMA 模型表示。具体来说，我们引入一个新模型：REGARMA 模型，即带有 ARMA 误差的回归模型，或 ARMAX 模型。假设内生（即因变量或响应变量）序列 $\{Y_t\}$ 的外生（即自变量或解释变量）变量为 $\{(X_{t1}, X_{t2}, \cdots, X_{tk})\}$。那么 REGARMA 模型的形式为

$$\begin{cases} Y_t = c + \beta_1 X_{t1} + \beta_2 X_{t2} + \cdots + \beta_k X_{tk} + Z_t \\ \varphi(B)Z_t = \theta(B)\varepsilon_t \end{cases}$$

其中 $c$ 是常数项；$\beta_1, \beta_2, \cdots, \beta_k$ 是未知的固定回归系数；且 $\varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2)$。在实践中，一个关键点是为因变量找到“真实”的外生变量。

时间序列随时间发展和演变，因此很明显，“时间” $t$ 是最重要的外生变量。因此，我们可以用“时间” $t$ 来表示确定性趋势和季节性。现在假设 $\{X_t\}$ 是一个季节周期为 $s$ 的时间序列。所谓的谐波季节性回归模型具有以下形式

$$X_t = p_t + \sum_{k=1}^K \{a_k \sin(2\pi kt/s)\} + \sum_{j=1}^J \{b_j \cos(2\pi jt/s)\} + Z_t \quad (5.3)$$

其中 $p_t$ 是待估计的 $t$ 的多项式；$a_k$ 和 $b_j$ 是未知参数；$K, J \le s/2$；且 $Z_t$ 遵循 ARMA 过程。众所周知，傅里叶级数（即正弦和余弦项的级数）可以逼近任何（周期性）函数。因此，我们可以使用正弦或余弦项（即傅里叶项）来描述序列的季节性行为。这类 REGARMA 模型对于季节周期较大的时间序列非常有用。例如，参见 Hyndman 和 Athanasopoulos (2018) 的第 9.5 节。现在让我们看下面的例子。

*示例 5.6（1856 年至 2005 年全球温度变化序列）* 文件夹 Ptsadata 中的时间序列数据集 "GlobalTemperature" 是从 1856 年 1 月到 2005 年 12 月的全球温度序列，表示为相对于 1961-1990 年期间月均值的距平。在气候变化研究中，该序列起着核心作用。该数据集（现在记为 GMTC）来自 Cowpertwait 和 Metcalfe (2009)，也可以从互联网免费下载：http://www.cru.uea.ac.uk/cru/data/。其时间序列图如图 5.20 所示。从中我们可以看到，总体上，趋势随时间上升。根据该序列的背景，尽管被掩盖了，但它肯定具有很强的季节性。自然，最受关注的是趋势；因此我们使用重采样函数来消除每年内的任何季节性影响，并生成从 1856 年到 2005 年的年度温度序列（记为 GYTC）。年度平均温度的时间序列图是

## 5.3 REGARMA 模型

图 5.20 示例 5.6 中 GMTC 序列从 1856 年到 2005 年的时间序列图

图 5.21 示例 5.6 中 GYTC 序列从 1856 年到 2005 年的时间序列图

如图 5.21 所示，显然该图要平滑得多。此外，从大约 1970 年开始的上升趋势已被用作全球变暖的证据。

现在我们尝试为 GMTC 序列从 1970 年到 2005 年的子序列拟合一个谐波季节性回归模型。首先，我们尝试 (5.3) 中 $K = J = 6$ 的情况。从下面 Python 程序的第一个表格中，我们发现只有 `const`、`x1`、`x3` 和 `x5` 的系数是显著的。因此，我们使用 `const`、`x1`、`x3` 和 `x5`（此时 $K = 2$ 且 $J = 0$）重新拟合，并得到

图 5.22 GMTC 子序列 OLS 模型残差的 ACF 和 PACF

图 5.23 GMTC 子序列 OLS 残差的 ar2 残差的 ACF 和 PACF

下面程序中第二个表格所示的结果。我们看到所有系数都是显著的。此外，残差（误差）通过了 KPSS 平稳性检验，其 PACF 如图 5.22 所示，在滞后 2 之后截尾。这表明误差遵循 AR(2) 模型。估计 AR(2) 模型得到下面程序中的第三个表格。估计的 AR(2) 模型残差的

图 5.24 子序列 OLS 残差的 ar2 残差的 L-B 统计量的 *p* 值

ACF 和 PACF 图如图 5.23 所示，此外，估计的模型通过了系数显著性检验和残差的 Ljung-Box 检验（检查图 5.24 所示的 *p* 值图），这表明估计的模型是合适的。最终，我们得到谐波季节性回归模型

> $$\begin{cases} Y_t = 0.175 + 0.184\frac{m_t - 1987.958}{10.392} + 0.020 \sin(2\pi m_t) + 0.016 \sin(4\pi m_t) + Z_t \\ Z_t = 0.494Z_{t-1} + 0.307Z_{t-2} + \varepsilon_t \end{cases}$$

(5.4)

其中 $m_t = tim_t$ 代表时间变量。

利用上述初步建模信息（即 $K = 2$ 且 $J = 0$），我们可以使用刚刚用过的 ARMA 函数同时估计整个模型 (5.4)。结果显示在下面程序的第四个表格中。图 5.25 所示的 ACF 和 PACF 图以及图 5.26 所示的 *p* 值图都验证了第四个表格中的估计模型是充分的，并且与模型 (5.4) 几乎相同。注意，我们发现第二个表格中 const、x1、x2、x3 的区间估计与第四个表格中相应的区间估计略有不同。这是因为如果误差序列存在自相关，那么标准误差很可能被低估或高估。第四个表格中的结果更准确，因为考虑了误差序列中的自相关。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import math
```

图 5.25 子序列 pyTSA_GlobalTemperature 的 ARMAX 模型残差的 ACF 和 PACF

图 5.26 子序列 pyTSA_GlobalTemperature 的 ARMAX 模型残差的 L-B 统计量的 p 值

```python
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from statsmodels.tsa.arima_model import ARMA
# for statsmodels of v 0.13.0 and later, see the last code below
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> gtem=pd.read_csv(dtpath + 'GlobalTemperature.txt',
header=None,sep='\s+')
>>> gtemts=pd.concat([gtem.loc[0],gtem.loc[1]],ignore_index='true')
>>> for i in range(2, len(gtem)):
        gtemts=pd.concat([gtemts,gtem.loc[i]],ignore_index='true')
>>> dates=pd.date_range('1856-01',periods= len(gtemts),freq='M')
>>> gtemts.index=dates
>>> gtemts.plot(); plt.show()
>>> ygtemts=gtemts.resample(rule='12M', kind='period').mean()
# transform gtemts into annual mean data
>>> ydates=pd.date_range('1856',periods=len(ygtemts),freq='A')
>>> ygtemts.index=ydates
>>> ygtemts.plot(); plt.show()
>>> temp=gtemts['1970-01' : '2005-12']
>>> COS=np.zeros((len(temp), 6))
>>> SIN=np.zeros((len(temp), 6))
>>> SIN.shape
(432, 6) # a 432*6 zero matrix
>>> tim=np.zeros((len(temp)))
>>> for i in range(36):
        for j in range(12):
            tim[i*12+j]=1970.0+i+j/12.0
# tim is a time variable similar to the function 'time' in R.
>>> pi=math.pi
>>> for i in range(6):
        COS[:, i]=np.cos(2 * pi * (i+1) * tim)
        SIN[:, i]=np.sin(2 * pi * (i+1) * tim)
>>> TIME = (tim- np.mean(tim))/np.sqrt(np.var(tim))
# tim is standardized for reducing computation error.
>>> np.mean(tim)
1987.9583333333333
>>> np.sqrt(np.var(tim))
10.39227700248104
>>> Z = np.column_stack((TIME, COS[:,0], SIN[:,0], COS[:,1],
        SIN[:,1], COS[:,2], SIN[:,2], COS[:,3], SIN[:,3],
        COS[:,4], SIN[:,4], COS[:,5], SIN[:,5]))
>>> Z= sm.add_constant(Z)
# adding the constant term.
>>> OLSmod= sm.OLS(temp, Z).fit()
>>> print(OLSmod.summary())
```

OLS 回归结果
==============================================================================
Dep. Variable:                      y   R-squared:                       0.688
Model:                            OLS   Adj. R-squared:                  0.678
Method:                 Least Squares   F-statistic:                     70.94
Date:                Sat, 26 Oct 2019   Prob (F-statistic):           4.93e-97
Time:                        11:09:58   Log-Likelihood:                 287.48
No. Observations:                 432   AIC:                            -547.0
Df Residuals:                     418   BIC:                            -490.0
Df Model:                          13
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const    0.1750    0.006   28.762    0.000    0.163    0.187
x1       0.1840    0.006   30.214    0.000    0.172    0.196
x2       0.0065    0.009    0.760    0.448   -0.010    0.023
x3       0.0204    0.009    2.373    0.018    0.004    0.037
x4       0.0119    0.009    1.378    0.169   -0.005    0.029
x5       0.0158    0.010    1.605    0.109   -0.004    0.035
x6       0.0055    0.009    0.644    0.520   -0.011    0.022
x7       0.0034    0.009    0.390    0.697   -0.014    0.020
x8       0.0047    0.009    0.545    0.586   -0.012    0.022
x9       0.0015    0.009    0.170    0.865   -0.015    0.018
x10      0.0028    0.009    0.320    0.749   -0.014    0.020
x11      0.0030    0.009    0.354    0.723   -0.014    0.020
x12     -0.0013    0.007   -0.180    0.857   -0.016    0.013
x13   1.197e+08  1.44e+09    0.083    0.934 -2.72e+09  2.96e+09
==============================================================================
Omnibus:                    3.694   Durbin-Watson:                   0.576
Prob(Omnibus):              0.158   Jarque-Bera (JB):                3.560
Skew:                       0.162   Prob(JB):                        0.169
Kurtosis:                   3.304   Cond. No.                     2.38e+11
==============================================================================
Warnings:
[1] Standard Errors assume that the covariance matrix of the
    errors is correctly specified.
[2] The smallest eigenvalue is 7.68e-21. This might indicate
    that there are strong multicollinearity problems or that
    the design matrix is singular.
>>> X = np.column_stack((TIME, SIN[:,0], SIN[:,1]))
>>> X = sm.add_constant(X)
>>> OLSmodel= sm.OLS(temp, X).fit()
>>> print(OLSmodel.summary())
                    OLS 回归结果
==============================================================================
Dep. Variable:                      y   R-squared:                       0.685
Model:                            OLS   Adj. R-squared:                  0.683
Method:                 Least Squares   F-statistic:                     310.8
Date:                Sun, 20 Oct 2019   Prob (F-statistic):           4.61e-107
Time:                        16:58:16   Log-Likelihood:                 285.59
No. Observations:                 432   AIC:                            -563.2
Df Residuals:                     428   BIC:                            -546.9
Df Model:                           3
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.1750      0.006     28.982      0.000       0.163       0.187
x1             0.1839      0.006     30.443      0.000       0.172       0.196
x2             0.0204      0.009      2.390      0.017       0.004       0.037
x3             0.0162      0.009      1.891      0.059      -0.001       0.033
==============================================================================
Omnibus:                    5.476   Durbin-Watson:                   0.580
Prob(Omnibus):              0.065   Jarque-Bera (JB):                5.412
Skew:                       0.218   Prob(JB):                       0.0668
Kurtosis:                   3.332   Cond. No.                         1.42
==============================================================================
```

## 5.3 REGARMA 模型

警告：
[1] 标准误差假设误差的协方差矩阵被正确指定。
>>> OLSresid=OLSmodel.resid
>>> acf_pacf_fig(OLSresid, both=True, lag=36)
>>> plt.show()
>>> sm.tsa.kpss(OLSresid, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.034017819549384036, 0.1, 11,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> ar2=ARMA(OLSresid, order=(2,0)).fit(trend='nc',disp=False)
>>> print(ar2.summary())

ARMA 模型结果
======================================================================
因变量:                  y   观测值数量:                  432
模型:             ARMA(2, 0)   对数似然值                456.779
方法: css-mle   创新的标准差              0.084
日期: Sun, 20 Oct 2019   AIC                          -907.557
时间: 20:14:48   BIC                          -895.352
样本: 01-31-1970   HQIC                         -902.739
- 12-31-2005
======================================================================
                 系数    标准误差          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ar.L1.y         0.4938      0.046     10.747      0.000       0.404       0.584
ar.L2.y         0.3072      0.046      6.646      0.000       0.217       0.398
======================================================================
根
======================================================================
                 实部           虚部           模         频率
------------------------------------------------------------------------------
AR.1            1.1715         +0.0000j            1.1715            0.0000
AR.2           -2.7791         +0.0000j            2.7791            0.5000
------------------------------------------------------------------------------

>>> ar2Resid=ar2.resid
>>> acf_pacf_fig(ar2Resid, both=True, lag=36)
>>> plt.show()
>>> plot_LB_pvalue(ar2Resid, noestimatedcoef=2, nolags=30)
>>> plt.show()
>>> Y = np.column_stack((TIME, SIN[:,0], SIN[:,1]))
>>> regar=ARMA(temp,order=(2,0),exog=Y).fit(trend='c',disp=False)
# 外生变量不应包含常数项，这在 "fit" 中指定。
>>> print(regar.summary())

ARMA 模型结果
======================================================================
因变量:                  y   观测值数量:                  432
模型:             ARMA(2, 0)   对数似然值                456.927
方法: css-mle   创新的标准差              0.084
日期: Sun, 20 Oct 2019   AIC                          -899.853
时间: 21:54:13   BIC                          -871.374
样本: 01-31-1970   HQIC                         -888.610
- 12-31-2005
======================================================================

| 系数 | 标准误差 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| const | 0.1765 | 0.020 | 8.790 | 0.000 | 0.137 | 0.216 |
| x1 | 0.1765 | 0.020 | 8.985 | 0.000 | 0.138 | 0.215 |
| x2 | 0.0179 | 0.009 | 2.067 | 0.039 | 0.001 | 0.035 |
| x3 | 0.0149 | 0.005 | 2.969 | 0.003 | 0.005 | 0.025 |
| ar.L1.y | 0.4936 | 0.046 | 10.747 | 0.000 | 0.404 | 0.584 |
| ar.L2.y | 0.3078 | 0.046 | 6.660 | 0.000 | 0.217 | 0.398 |

根

| 实部 | 虚部 | 模 | 频率 |
|---|---|---|---|
| AR.1 | 1.1709 | +0.0000j | 1.1709 | 0.0000 |
| AR.2 | -2.7745 | +0.0000j | 2.7745 | 0.5000 |

>>> regarResid=regar.resid
>>> acf_pacf_fig(regarResid, both=True, lag=36)
>>> plt.show()
>>> plot_LB_pvalue(regarResid, noestimatedcoef=5, nolags=30)
>>> plt.show()
# 以下适用于 statsmodels v 0.13.0 及更高版本
>>> from statsmodels.tsa.arima.model import ARIMA
>>> ar2=ARIMA(OLSresid, order=(2,0,0),trend='n').fit()
>>> regar=ARIMA(temp,order=(2,0,0),exog=Y,trend='c').fit()

在本章中，我们详细阐述了 SARIMA 模型。这类模型是时间序列分析中的强大工具，因为它们能够对广泛的时间序列进行建模。另一方面，自然地，也存在一些时间序列，例如金融时间序列，SARIMA 模型往往拟合不佳。此外，我们还考虑了 REGARMA 模型以及谐波季节性回归模型。后者对于具有长季节周期的时间序列尤其有用。

## 习题

**5.1** 为示例 5.1 中的时间序列数据构建一个合适的 SARIMA 模型，然后诊断该模型。

**5.2** 模拟一个大小为 1000 的 SMA(1)(1)₄ 过程样本

$$X_t = (1 - 0.5B)(1 + 0.4B^4)\varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 2^2).$$

然后使用模拟样本构建一个合适的模型并进行评述。

**5.3** 模拟一个大小为 1000 的 SARMA(0, 1)(1, 0)₆ 过程样本

$$X_t - 0.6X_{t-6} = \varepsilon_t - 0.5\varepsilon_{t-1}, \quad \varepsilon_t \sim \text{iidN}(0, 2^2).$$

然后使用模拟样本构建一个合适的模型并进行评述。

**5.4** 模拟一个大小为 1000 的 SARMA(1, 0)(0, 1)₆ 过程样本

$$X_t - 0.6X_{t-1} = \varepsilon_t - 0.5\varepsilon_{t-6}, \quad \varepsilon_t \sim \text{iidN}(0, 2^2).$$

然后使用模拟样本构建一个合适的模型并进行评述。

**5.5** 模拟一个大小为 1000 的 SARMA(1, 1)(1, 1)₄ 过程样本

$$(1 - 0.2B)(1 + 0.3B^4)X_t = (1 - 0.5B)(1 + 0.4B^4)\varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 2^2).$$

然后使用模拟样本构建一个合适的模型并进行评述。

**5.6** 分别使用 SARIMA(2, 1, 0)(0, 1, 0)₄ 和 SARIMA(1, 1, 1)(0, 1, 0)₄ 模型拟合示例 5.4 中的对数序列（即 1x），然后将它们与示例 5.4 中得到的模型进行比较。

**5.7** 使用 SARIMA(0, 1, 2)(0, 1, 3)₄ 模型拟合示例 5.4 中的对数序列（即 1x），然后将你的模型与示例 5.4 中得到的模型进行比较。（提示：注意 $\Theta_1$ 和 $\Theta_2$ 的显著性。）

**5.8** 验证示例 5.5 中的 SARIMA(3, 0, 0)(2, 1, 0)₁₂、SARIMA(3, 0, 0)(0, 1, 1)₁₂ 和 SARIMA(0, 0, 5)(0, 1, 1)₁₂ 模型都是不合适的。

**5.9** 对示例 5.5 中的原始序列（即 h02）取对数，然后为对数序列 1h02=log(h02) 构建一个合适的模型。（提示：检查 D1h02 = $(1 - B^{12})\ln(\text{h02})$ 是否平稳。）

**5.10** 从示例 3.1 中的南半球温度波动数据序列中提取一个从 1970 年 1 月到 2007 年 12 月的子序列。然后使用示例 5.6 中的方法分析该子序列。

# 第 6 章
金融时间序列及相关模型

金融时间序列分析是近几十年来最热门的研究课题之一。在本章中，我们通过实际金融数据来阐述金融时间序列的典型事实。为了刻画这些事实，需要不同于 Box-Jenkins 的新模型。因此，ARCH 模型于 1982 年由 R. F. Engle 首次提出，此后被众多学者扩展。我们还演示了如何使用 Python 及其库来实现 ARCH 及其一些扩展模型的建模。

## 6.1 金融时间序列的典型事实

正如我们在示例 4.4 和 5.4 中所看到的，许多时间序列都具有 ARCH 效应，即尽管（建模残差）序列是白噪声，但其平方序列可能是自相关的。更重要的是，在实践中，大量金融时间序列被发现具有这一特性，因此 ARCH 效应已成为金融时间序列的典型事实之一。

### 6.1.1 收益率序列示例

自 20 世纪 70 年代以来，随着计算机和互联网技术的进步，金融业蓬勃发展。金融产品（包括各种衍生品）的交易产生了大量数据，形成了金融时间序列。对于金融而言，金融产品的收益率是最令人感兴趣的，因此我们的注意力集中在收益率序列上。正如我们在第 1.3 节中所看到的，如果 {P_t} 是收盘价

## 6.1 金融时间序列的典型化事实

假设在时间 $t$，某金融产品的价格为 $P_t$，那么该产品的收益率为

$$X_t = (P_t - P_{t-1})/P_{t-1} \approx \log(P_t) - \log(P_{t-1}). \quad (6.1)$$

收益率序列 $\{X_t\}$ 已被广泛独立研究。并且，许多金融工具、市场和时间段共有的重要典型化特征已被总结。请注意，如果你购买了该金融产品，那么它就成为你的资产，其收益率也就成为你的资产收益率。现在让我们看以下例子。

*例 6.1（1961年至2016年宝洁公司股票的月度收益率）*
我们在例2.4中初步讨论了这个收益率（PG）序列，并得出它是一个白噪声序列的结论。现在我们给出更多证据来支持这一结论。收益率序列的KPSS检验的 $p$ 值大于0.1，这进一步说明该序列是平稳的。收益率序列的Ljung-Box检验的 $p$ 值图如图6.1所示，这明显表明该序列是白噪声。然而，对于平方收益率序列，从图6.2和图6.3中，我们清楚地看到它是自相关的，即收益率序列具有ARCH效应。此外，我们可以绘制收益率序列数据的直方图和核密度估计（KDE），如图6.4所示。我们还可以绘制一个均值为smean=1.0342、标准差为scal=5.5383的正态密度图，其中smean和scal是根据收益率数据计算得出的，也显示在图6.4中。仔细观察图6.4，我们发现与正态密度相比，收益率数据的分布密度在左侧有一个肥（厚）尾，并且是非对称的（对称轴是均值 $x = 1.0342$），这两者都是金融时间序列的典型化事实。要重现本例中的结果和图形，请运行以下Python代码。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_185_0.png)

**图 6.1** 例6.1中PG收益率序列的Ljung-Box检验的 $p$ 值图

pyTSA_ReturnsPG2

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_186_0.png)

**图 6.2** 例6.1中PG平方收益率序列的ACF图

pyTSA_ReturnsPG2

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_186_1.png)

**图 6.3** PG平方收益率序列的Ljung-Box检验的 $p$ 值图

pyTSA_ReturnsPG2

```python
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> import statsmodels.api as sm
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from scipy.stats import norm
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> pgret=pd.read_csv(dtpath + 'monthly returns of Procter and Gamble stock and 3 market indexes 1961 to 2016.csv', header=0)
>>> pgret=pgret['RET']
>>> dates=pd.date_range('1961-01', periods= len(pgret),freq='M')
>>> pgret.index=dates
>>> pgret=100*pgret
# many pgret values are too small, which may affect convergence
# of the optimizer when estimating the parameters, so rescale it.
>>> sm.tsa.kpss(pgret, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.11109642750067264, 0.1, 4, {'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> plot_LB_pvalue(pgret, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> acf_pacf_fig(pgret**2, lag=48)
>>> plt.show()
>>> plot_LB_pvalue(pgret**2, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> fig = plt.figure()
>>> ax = fig.add_subplot(111)
>>> hfig=ax.hist(pgret, bins=40, density=True, label='Histogram')
>>> kde = sm.nonparametric.KDEUnivariate(pgret)
>>> kde.fit()
>>> ax.plot(kde.support, kde.density, label='KDE')
>>> smean=np.mean(pgret)
>>> scal=np.std(pgret, ddof=1)
>>> normden=norm.pdf(kde.support, loc=smean, scale=scal)
>>> ax.plot(kde.support, normden, label='Normal density')
>>> ax.legend(loc='best')
>>> plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_187_0.png)

**图 6.4** PG收益率序列的直方图、KDE和正态密度

*例 6.2（2014年10月23日至2019年7月7日的德国DAX日指数）* 文件夹Ptsadata中的数据集“DAX”是2014年10月23日至2019年7月7日的德国DAX日指数。它是来自雅虎财经的每日调整收盘价（如图6.5上图所示）。现在我们根据公式（6.1）将其转换为（对数）收益率logret，以研究收益率序列（如图6.5下图所示）。使用与例6.1相同的方法，很容易证明收益率序列是平稳的，并且具有ARCH效应和肥尾。然而，它不是白噪声，这可以从图6.6中看出。因此，我们应该首先为其建立一个合适的ARMA模型（见第6.2.2节）。收益率序列的更多分析留给读者作为练习。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_188_0.png)

**图 6.5** 例6.2中DAX日指数和日对数收益率的时间图

```python
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> dax=pd.read_csv(dtpath + 'DAX.csv', header=0)
>>> dax.rename(columns={'Adj Close' : 'index'}, inplace=True)
>>> dax['logreturns']=np.log(dax['index']/dax['index'].shift(1))
>>> dax = dax.dropna()
>>> logret = dax['logreturns']
>>> logret.index = dax['Date']
>>> fig = plt.figure()
>>> dax['index'].plot(ax= fig.add_subplot(211))
>>> plt.ylabel('Dax daily index')
>>> plt.xticks([])
>>> logret.plot(ax= fig.add_subplot(212))
>>> plt.ylabel('Daily log return')
>>> plt.xticks(rotation=15)
>>> plt.show()
>>> plot_LB_pvalue(logret, noestimatedcoef=0, nolags=36)
>>> plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_189_0.png)

**图 6.6** 例6.2中对数收益率的Ljung-Box检验的 *p* 值图

### 6.1.2 金融时间序列的典型化事实

现在我们简要列出并描述金融收益率序列的几个重要典型化事实（特征）：

- *肥（厚）尾*：收益率的分布密度函数通常比相应的正态分布密度的尾部更肥（更厚）。我们已经从图6.4中观察到了这一现象（特征）。
- *ARCH效应*：虽然收益率序列通常可以被视为白噪声，但其平方（和绝对值）序列通常可能是自相关的，并且这些自相关性很少为负。例如，参见图4.19、6.2和6.3。
- *波动聚集*：收益率的大幅变动往往在时间上聚集，小幅变动之后往往也是小幅变动，正如例如图1.17、2.8、4.1和6.5所示。
- *非对称性*：正如我们在图6.4中所看到的，资产收益率的分布略微负偏。一个可能的解释是，交易者对不利信息的反应比对有利信息的反应更强烈。

请注意：（1）一个金融时间序列不一定具有所有典型化事实；（2）非金融时间序列可能具有一个或多个典型化事实（例如，参见问题6.5）；（3）在金融中，波动率有各种定义。我们只考虑通常定义的波动率，即（条件）波动率是时间序列的（条件）标准差（方差）。

## 6.2 GARCH模型

我们在上一节总结了金融时间序列的几个典型化事实（特征）。问题是哪些模型可以刻画这些特征。遗憾的是，Box-Jenkins模型无法捕捉其中任何一个。幸运的是，由Engle（1982）首先提出的ARCH模型可以捕捉一些典型化事实，因此很快被大量学者扩展。ARCH是自回归条件异方差的缩写，即ARCH模型是关于时间序列的时变方差（波动率）的。

### 6.2.1 ARCH模型

具体地，我们给出ARCH模型的定义如下。

**定义 6.1** 一个阶数 $p \geq 1$ 的ARCH($p$)模型具有如下形式
$$
\begin{cases}
X_t = \sigma_t \varepsilon_t \\
\sigma_t^2 = \omega + \alpha_1 X_{t-1}^2 + \alpha_2 X_{t-2}^2 + \cdots + \alpha_p X_{t-p}^2
\end{cases} \tag{6.2}$$
其中 $\omega \geq 0$，$\alpha_i \geq 0$，且 $\alpha_p > 0$ 是常数，$\varepsilon_t \sim \text{iid}(0, 1)$，并且 $\varepsilon_t$ 独立于 $\{X_k; k \leq t-1\}$。如果一个随机过程 $X_t$ 满足公式(6.2)，则称其为ARCH($p$)过程。

根据定义6.1，$\sigma_t^2$（和 $\sigma_t$）独立于 $\varepsilon_t$。此外，通常进一步假设 $\varepsilon_t \sim \text{N}(0, 1)$。然而，有时我们需要进一步假设 $\varepsilon_t$ 服从标准化的（偏态）学生t分布或广义误差分布，以捕捉金融时间序列的更多特征。

令 $\mathscr{F}_s$ 表示由 $\{X_k; k \leq s\}$ 生成的信息集，即sigma域 $\sigma(X_k; k \leq s)$。容易看出，对于任何 $s < t$，$\mathscr{F}_s$ 独立于 $\varepsilon_t$。

根据定义6.1和条件数学期望的性质，我们有

$$\mathrm{E}(X_t|\mathscr{F}_{t-1}) = \mathrm{E}(\sigma_t \varepsilon_t|\mathscr{F}_{t-1}) = \sigma_t \mathrm{E}(\varepsilon_t|\mathscr{F}_{t-1}) = \sigma_t \mathrm{E}(\varepsilon_t) = 0 \qquad (6.3)$$

以及

$$\mathrm{Var}(X_t^2|\mathscr{F}_{t-1}) = \mathrm{E}(X_t^2|\mathscr{F}_{t-1}) = \mathrm{E}(\sigma_t^2 \varepsilon_t^2|\mathscr{F}_{t-1}) = \sigma_t^2 \mathrm{E}(\varepsilon_t^2|\mathscr{F}_{t-1}) = \sigma_t^2 \mathrm{E}(\varepsilon_t^2) = \sigma_t^2.$$

这意味着 $\sigma_t^2$ 是 $X_t$ 的条件方差，并且它根据 $\{X_k^2; t-p \le k \le t-1\}$ 的先前值演化，类似于一个AR($p$)模型。因此，模型(6.2)被命名为ARCH($p$)模型。

作为ARCH($p$)模型的一个例子，让我们考虑ARCH(1)模型

$$\begin{cases} X_t = \sigma_t \varepsilon_t \\ \sigma_t^2 = \omega + \alpha_1 X_{t-1}^2. \end{cases} \qquad (6.4)$$

明确地说，无条件均值

$$\mathrm{E}(X_t) = \mathrm{E}(\sigma_t \varepsilon_t) = \mathrm{E}(\sigma_t)\mathrm{E}(\varepsilon_t) = 0.$$

此外，ARCH(1)模型可以表示为

$$X_t^2 = \sigma_t^2 + X_t^2 - \sigma_t^2 = \omega + \alpha_1 X_{t-1}^2 + \sigma_t^2 \varepsilon_t^2 - \sigma_t^2 = \omega + \alpha_1 X_{t-1}^2 + \eta_t,$$

即，

$$X_t^2 = \omega + \alpha_1 X_{t-1}^2 + \eta_t \qquad (6.5)$$

其中 $\eta_t = \sigma_t^2(\varepsilon_t^2 - 1)$。可以证明 $\eta_t$ 是一个新的白噪声，这留给读者作为练习。因此，如果 $0 < \alpha_1 < 1$，方程(6.5)是序列 $X_t^2$ 的一个平稳AR(1)模型。于是，无条件方差

$$\mathrm{Var}(X_t) = \mathrm{E}(X_t^2) = \mathrm{E}(\omega + \alpha_1 X_{t-1}^2 + \eta_t) = \omega + \alpha_1 \mathrm{E}(X_t^2),$$

即，

$$\mathrm{Var}(X_t) = \mathrm{E}(X_t^2) = \frac{\omega}{1-\alpha_1}.$$

此外，对于 $h > 0$，根据条件数学期望的性质并由(6.3)，我们有

$$\mathrm{E}(X_{t+h}X_t) = \mathrm{E}(\mathrm{E}(X_{t+h}X_t|\mathscr{F}_{t+h-1})) = \mathrm{E}(X_t\mathrm{E}(X_{t+h}|\mathscr{F}_{t+h-1})) = 0.$$

总之，如果 $0 < \alpha_1 < 1$，我们有：

- 任何由方程(6.4)定义的ARCH(1)过程 $\{X_t\}$ 都服从白噪声 $WN(0, \omega/(1 - \alpha_1))$。
- 由于 $X_t^2$ 是由(6.5)定义的AR(1)过程，$\text{Corr}(X_t^2, X_{t+h}^2) = \alpha_1^{|h|} > 0$，这揭示了ARCH效应。
- 很明显，对于任何 $t > s$，$\text{E}(\eta_t | \mathcal{F}_s) = 0$，并且由方程(6.5)，对于任何 $k > 1$：

$$\begin{aligned} \text{Var}(X_{t+k} | \mathcal{F}_t) &= \text{E}(X_{t+k}^2 | \mathcal{F}_t) \\ &= \text{E}(\omega + \alpha_1 X_{t+k-1}^2 + \eta_{t+k} | \mathcal{F}_t) \\ &= \omega + \alpha_1 \text{Var}(X_{t+k-1} | \mathcal{F}_t), \end{aligned}$$

这反映了波动聚集性，即大的（小的）波动之后会跟随大的（小的）波动。

此外，我们能够证明由方程(6.4)定义的 $X_t$ 具有比相应正态分布更厚的尾部，这留给读者作为练习。最后，请注意，ARCH(1)模型的这些性质可以推广到ARCH($p$)模型。

### 6.2.2 GARCH模型

扩展ARCH模型的一个自然想法是在模型中包含一个移动平均部分，这类似于从AR模型扩展到ARMA模型。事实上，早在1986年，T. Bollerslev就给出了广义ARCH模型的定义。

**定义6.2** 一个阶为（$p \ge 1, q \ge 0$）的GARCH($p, q$)模型具有如下形式

$$\begin{cases} X_t = \sigma_t \varepsilon_t \\ \sigma_t^2 = \omega + \sum_{i=1}^p \alpha_i X_{t-i}^2 + \sum_{j=1}^q \beta_j \sigma_{t-j}^2 \end{cases} \quad (6.6)$$

其中 $\omega \ge 0, \alpha_i \ge 0, \beta_j \ge 0, \alpha_p > 0$，且 $\beta_q > 0$ 是常数，$\varepsilon_t \sim \text{iid}(0, 1)$，并且 $\varepsilon_t$ 独立于 $\{X_k; k \le t - 1\}$。如果一个随机过程 $X_t$ 满足方程(6.6)，则称其为GARCH($p, q$)过程。

在实践中，已经发现对于某些时间序列，由(6.2)定义的ARCH($p$)模型只有在阶 $p$ 很大时才能提供充分的拟合。通过在(6.6)中允许过去的波动率影响当前的波动率，可能会得到一个更简约的模型。这就是我们需要GARCH模型的原因。此外，请注意阶 $p \ge 1$ 的条件。定义6.2中的GARCH模型具有以下性质。

**命题6.1** 如果 $X_t$ 是(6.6)中定义的 $GARCH(p, q)$ 过程，并且 $\sum_{i=1}^p \alpha_i + \sum_{j=1}^q \beta_j < 1$，则以下命题成立。

- $X_t^2$ 服从 $ARMA(m, q)$ 模型

$$X_t^2 = \omega + \sum_{i=1}^m (\alpha_i + \beta_i)X_{t-i}^2 + \eta_t - \sum_{j=1}^q \beta_j \eta_{t-j}$$

其中对于 $i > p$，$\alpha_i = 0$，对于 $j > q$，$\beta_j = 0$，$m = \max(p, q)$，且 $\eta_t = \sigma_t^2(\varepsilon_t^2 - 1)$。

- $X_t$ 是一个白噪声，满足

$$\mathrm{E}(X_t) = 0, \quad \mathrm{E}(X_{t+h}X_t) = 0 \text{ 对于任何 } h \neq 0, \quad \mathrm{Var}(X_t) = \frac{\omega}{1 - \sum_{i=1}^m (\alpha_i + \beta_i)}.$$

- $\sigma_t^2$ 是 $X_t$ 的条件方差，即我们有

$$\mathrm{E}(X_t | \mathscr{F}_{t-1}) = 0, \quad \sigma_t^2 = \mathrm{Var}(X_t^2 | \mathscr{F}_{t-1}).$$

- 模型(6.6)反映了厚尾和波动聚集性。

尽管资产收益率序列通常可以被视为白噪声，但存在这样的收益率序列，它可能是自相关的（见例6.2）。更重要的是，给定的原始时间序列不一定是收益率序列，并且同时，其值可能是负的。如果一个时间序列是自相关的，我们必须首先为该序列建立一个充分的模型（例如，一个ARMA模型）以消除其中的任何自相关性。然后检查残差序列是否具有ARCH效应，如果有，则进一步对残差建模。换句话说，如果一个时间序列 $Y_t$ 是自相关的并且具有ARCH效应，那么能够捕捉 $Y_t$ 特征的GARCH模型应该具有如下形式

$$\begin{cases} Y_t = f(Z_t, Y_{t-1}, X_{t-1}, Y_{t-2}, X_{t-2}, \cdots) + X_t & (6.7) \\ X_t = \sigma_t \varepsilon_t \\ \sigma_t^2 = \omega + \sum_{i=1}^p \alpha_i X_{t-i}^2 + \sum_{j=1}^q \beta_j \sigma_{t-j}^2 & (6.8) \end{cases}$$

其中方程(6.7)被称为*均值方程（模型）*，方程(6.8)被称为*波动率（方差）方程（模型）*，$Z_t$ 是外生回归变量的代表。如果 $Y_t$ 是收益率序列，那么通常 $Y_t = r + X_t$，其中 $r$ 是一个常数，意味着预期收益率是固定的。

下面我们模拟一个 $GARCH(1,1)$ 过程，以考察GARCH模型能够捕捉什么。我们使用Sheppard (2020) 的Python包 `arch`（版本4.14）来实现模拟。¹ 当然，我们应该首先安装它。稍后它也将用于估计GARCH模型。

**例6.3（模拟一个GARCH(1,1)过程）** 给定一个GARCH(1, 1)过程如下

$$\begin{cases} X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iidN}(0, 1) \\ \sigma_t^2 = 0.1 + 0.2X_{t-1}^2 + 0.6\sigma_{t-1}^2, \end{cases}$$

首先，从这个GARCH过程模拟一个大小为1000的样本；然后检查该模型能够刻画金融时间序列的哪些特征。以下是模拟和分析模拟样本的代码。

```python
>>> import numpy as np
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from arch.univariate import arch_model
>>> sim_mod = arch_model(None, p=1, q=1)
>>> params=[0, 0.1, 0.2, 0.6]
# 通常，params=[r, omega, alpha, beta]
>>> sim_data = sim_mod.simulate(params, nobs=1000)
>>> simdata=sim_data['data']
>>> simdata.plot(); plt.show()
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> acf_pacf_fig(simdata, both=False, lag=36)
>>> plt.show()
>>> acf_pacf_fig(simdata**2, both=False, lag=36)
>>> plt.show()
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> plot_LB_pvalue(simdata, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> fig = plt.figure()
>>> ax = fig.add_subplot(111)
>>> hfig=ax.hist(simdata, bins=40, density=True, label='Histogram')
>>> kde = sm.nonparametric.KDEUnivariate(simdata)
>>> kde.fit()
>>> ax.plot(kde.support, kde.density, label='KDE')
>>> smean=np.mean(simdata)
>>> scal=np.std(simdata, ddof=1)
>>> from scipy.stats import norm
>>> normden=norm.pdf(kde.support, loc=smean, scale=scal)
>>> ax.plot(kde.support, normden, label='Normal density')
>>> ax.legend(loc='best'); plt.show()
```

图6.7所示的模拟序列的时间图显示了波动聚集性。图6.8所示的其ACF图和图6.9所示的模拟序列的Ljung-Box检验的p值清楚地表明该序列是一个白噪声。

¹ 本章中以下所有Python代码也使用Python V. 3.9.7、statsmodels V. 0.13.1和arch V. 5.1.0进行了验证。

### 6.2.3 估计与检验

首先，将给定的（资产）价格序列转换为对数收益率序列总是一个好主意。对于给定的时间序列数据 $Y_t$，估计 GARCH 模型有四个基本步骤：

1.  如果 $Y_t$ 存在自相关性，那么为了消除其中的任何自相关性，我们可以采用第 4 章和第 5 章介绍的建模程序，为给定数据构建一个适当的均值模型。此时，均值方程的残差序列 $X_t$ 应该是一个白噪声。
2.  检验 $X_t$ 是否具有 ARCH 效应。如果是，则继续为其构建一个充分的波动率模型；否则，停止。检验 ARCH 效应有几种方法，例如，利用残差平方序列 $X_t^2$：根据命题 6.1，如果 $X_t$ 是一个 GARCH 过程，那么 $X_t^2$ 应该服从一个 ARMA 模型。因此，我们可以通过其（偏）自相关函数（(P)ACF）和 Ljung-Box 检验来考察 $X_t^2$。如果 $X_t^2$ 具有显著的自相关性，那么 $X_t$ 应该具有 ARCH 效应。
3.  如果 ARCH 效应在统计上显著，则使用波动率模型拟合 $X_t$，从而我们可以获得估计的波动率方程（模型）。请注意，尽管关于确定 GARCH 模型阶数 $(p, q)$ 的研究很少，但在实践中人们发现，在大多数情况下，只使用并拟合了低阶的 GARCH 模型 $(p \le 2, q \le 2)$。
4.  对拟合的模型进行诊断检查，并在必要时进行修正。此时，对于一个设定正确的 GARCH 模型，“标准化”残差序列 $\tilde{\varepsilon}_t = X_t / \tilde{\sigma}_t$ 应该是独立同分布的，即 iid(0,1)。因此，我们可以通过考察序列 $\tilde{\varepsilon}_t$ 来诊断拟合的 GARCH 模型是否充分。请注意，$\tilde{\sigma}_t$ 是条件波动率 $\sigma_t$ 的估计值，而不是 $X_t$ 标准差的估计值。

### 6.2.4 示例

在本小节中，我们将考虑如何使用 Python 及其扩展包来实现 GARCH 模型的估计。让我们看下面的例子。

例 6.4（例 6.1 续）从例 6.1 中，我们看到收益率序列 pgret 是一个白噪声，并且具有 ARCH 效应。现在我们将为收益率序列构建一个适当的 GARCH 模型。由于收益率序列是平稳的，均值模型的形式为 $r_t = \mu + X_t$。由于常数均值估计值 mu=1.0918 在统计上是显著的（见下表“常数均值 - GARCH 模型结果”），估计的 GARCH 模型由以下均值方程和波动率方程组成：

$$
\begin{cases}
R_t = 1.0918 + X_t \\
X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iidN}(0, 1) \\
\sigma_t^2 = 2.8447 + 0.1252 X_{t-1}^2 + 0.7843 \sigma_{t-1}^2.
\end{cases}
$$
(6.9)

观察图 6.12 所示的模型残差的 Ljung-Box 检验 $p$ 值图和图 6.13 所示的残差平方的 Ljung-Box 检验 $p$ 值图。结果表明，残差是不相关的，残差平方也是不相关的。换句话说，ARCH 效应被完全捕捉到了，估计的 GARCH 模型 (6.9) 是充分的。唯一的缺陷是残差不服从正态分布，这可以从图 6.14 的 QQ 图中看出。这是因为收益率序列具有厚尾特征，如图 6.4 所示。

众所周知，学生 T 分布比正态分布具有更厚的尾部。因此，现在我们在模型 (6.9) 中用标准 T 分布替换正态分布，并重新估计该模型。我们得到一个新的估计模型如下：

$$
\begin{cases}
R_t = 1.0157 + X_t \\
X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iidT}(0, 1) \\
\sigma_t^2 = 2.7251 + 0.0952 X_{t-1}^2 + 0.8139 \sigma_{t-1}^2
\end{cases}
$$
(6.10)

其中 T(0, 1) 表示标准 T 分布。从图 6.15 和 6.16 可以很容易地看出，模型 (6.10) 适合收益率序列。此外，比较图 6.17 所示的模型 (6.10) 残差的 QQ 图和图 6.14 所示的模型 (6.9) 残差的 QQ 图，我们得出结论：学生 T 分布能更好地捕捉厚尾特征。执行例 6.1 及以下的 Python 代码可以重现本例中的估计模型和图表。

```python
>>> from arch import arch_model
>>> archmod = arch_model(pgret).fit()
Optimization terminated successfully.    (Exit mode 0)
            Current function value: 2078.9678389780875
            Iterations: 7
            Function evaluations: 49
            Gradient evaluations: 7
>>> print(archmod.summary())
Constant Mean - GARCH Model Results
========================================
Dep. Variable:          RET   R-squared:              -0.000
Mean Model:       Constant Mean   Adj. R-squared:         -0.000
Vol Model:             GARCH   Log-Likelihood:        -2078.97
Distribution:           Normal   AIC:                    4165.94
Method:       Maximum Likelihood   BIC:                    4183.98
No. Observations: 672
Date: Tue, Mar 10 2020 Df Residuals: 668
Time: 07:50:12 Df Model: 4

| coef | std err | t | P>|t| | 95.0% Conf. Int. |
|---|---|---|---|---|---|
| mu | 1.0918 | 0.209 | 5.225 | 1.746e-07 | [0.682, 1.501] |

| coef | std err | t | P>|t| | 95.0% Conf. Int. |
|---|---|---|---|---|---|
| omega | 2.8447 | 1.586 | 1.794 | 7.287e-02 | [-0.264, 5.953] |
| alpha[1] | 0.1252 | 6.013e-02 | 2.083 | 3.726e-02 | [7.390e-03, 0.243] |
| beta[1] | 0.7843 | 9.104e-02 | 8.615 | 6.982e-18 | [0.606, 0.963] |

Covariance estimator: robust
>>> archresid = archmod.std_resid
>>> plot_LB_pvalue(archresid, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> plot_LB_pvalue(archresid**2, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> from statsmodels.graphics.api import qqplot
>>> qqplot(archresid, line='q', fit=True)
>>> plt.show()
>>> garchT = arch_model(pgret, p=1, q=1, dist='StudentsT')
>>> res = garchT.fit()
Optimization terminated successfully. (Exit mode 0)
Current function value: 2072.196841697201
Iterations: 10
Function evaluations: 78
```

梯度评估次数：10

```
>>> print(res.summary())
常数均值 - GARCH 模型结果
==============================================================================
因变量：                     RET   R-squared:                      -0.000
均值模型：            常数均值   Adj. R-squared:                 -0.000
波动率模型：                   GARCH   Log-Likelihood:               -2072.20
分布：      标准化学生t分布   AIC:                           4154.39
方法：            最大似然法   BIC:                           4176.94
                                        观测数：                 672
日期：                Wed, Mar 11 2020   残差自由度：                     667
时间：                        06:40:42   模型自由度：                           5
==============================================================================
                       均值模型                       
==============================================================================
                 系数    标准误          t      P>|t|      95.0% 置信区间
------------------------------------------------------------------------------
mu             1.0157      0.199      5.103  3.336e-07   [  0.626,  1.406]
==============================================================================
                      波动率模型                      
==============================================================================
                 系数    标准误          t      P>|t|      95.0% 置信区间
------------------------------------------------------------------------------
omega          2.7251      1.071      2.545  1.094e-02   [  0.626,  4.824]
alpha[1]       0.0952  3.619e-02      2.630  8.530e-03   [2.426e-02,  0.166]
beta[1]        0.8139  5.421e-02     15.014  5.913e-51   [  0.708,  0.920]
==============================================================================
                          分布                          
==============================================================================
                 系数    标准误          t      P>|t|      95.0% 置信区间
------------------------------------------------------------------------------
nu             9.6180      3.339      2.880  3.976e-03   [  3.073, 16.163]
==============================================================================
协方差估计量：稳健
```

```
# nu 表示 T 分布的自由度
>>> archresidT = res.std_resid
>>> plot_LB_pvalue(archresidT, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> plot_LB_pvalue(archresidT**2, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> from scipy import stats
>>> qqplot(archresidT, stats.t, distargs=(9.62,),line='q',fit=True)
# 参数 "stats.t" 和 "distargs" 分别表示 T 分布及其自由度。
>>> plt.show()
```

示例 6.5（标准普尔 500 指数日收益率）文件夹 Ptsadata 中的时间序列数据集 "SP500dailyreturns" 是 1999 年 1 月 5 日至 2018 年 12 月 12 日的 SP500 指数日收益率。其时间序列图如图 6.18 所示。从其自相关函数（ACF）和偏自相关函数（PACF）图（图 6.19）以及 KPSS 检验结果可以很容易地看出，该收益率序列是平稳的。然而，由于它未能通过 Ljung-Box 检验（见图 6.20 所示的 p 值图），因此它不是白噪声。因此，我们首先应该为其建立一个合适的 ARMA 模型。此时，我们发现很难确定拟合收益率序列的 ARMA 模型的阶数 (p, q)。经过数十次尝试，我们选择了阶数 $(p, q) = (15, 2)$，并通过 `SARIMAX()` 函数得到了估计的 ARMA(15, 2) 模型。估计的 ARMA(15, 2) 模型显示在下面的第一个 `SARIMAX Results` 表中。仔细观察，我们发现几个参数的估计在统计上并不显著。因此，我们通过固定参数 `intercept = ar.L8 = ar.L10 = ar.L14 = 0` 来优化这个模型。我们最终得到了下面第二个 `SARIMAX Results` 表中所示的最终 ARMA 模型（即均值模型）。分别比较第二个估计模型的 AIC、BIC 和 HQIC 与第一个估计模型的 AIC、BIC 和 HQIC，可以看出第二个模型优于第一个模型。此外，由于其残差通过了 Ljung-Box 检验（见图 6.21 和 6.22），因此最终的 ARMA 模型是合适的。同时，从图 6.23 我们发现残差序列存在 ARCH 效应。

现在我们转向使用均值模型残差为收益率序列建立一个合适的 GARCH（波动率）模型。我们发现 GARCH（波动率）模型的阶数应选择为 $(p, q) = (2, 2)$。最终的波动率模型显示在下面的零均值 - GARCH 模型结果表中。从图 6.24、6.25、6.26 和 6.27 可以看出，该波动率模型是合适的，即 GARCH 模型残差不相关且不再具有 ARCH 效应。美中不足的是，图 6.28 所示的 QQ 图表明残差的经验分布左尾比正态分布的左尾更重。执行以下 Python 命令可以重现本示例中的所有结果和图表。

```
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> ret=pd.read_csv(dtpath + 'SP500dailyreturns.csv', header=None)
>>> ret.columns=['returns']
>>> ret=pd.Series(ret['returns'])
>>> ret.plot(); plt.show()
>>> acf_pacf_fig(ret, both=True, lag=40)
>>> plt.show()
>>> sm.tsa.kpss(ret, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.1501534339907281, 0.1, 22,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> plot_LB_pvalue(ret, noestimatedcoef=0, nolags=30)
>>> plt.show()
>>> arma152=sm.tsa.SARIMAX(ret, order=(15,0,2), trend='c').fit(disp=False)
>>> print(arma152.summary())
```

```
                        SARIMAX 结果                        
==============================================================================
因变量：                returns   观测数：                 5030
模型：             SARIMAX(15, 0, 2)   Log Likelihood               -8009.710
日期：                Thu, 13 Feb 2020   AIC                          16057.420
时间：                        22:14:48   BIC                          16181.360
样本：                             0   HQIC                         16100.846
                                  - 5030                                         
协方差类型：                  opg                                         
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
intercept      0.0575      0.041      1.414      0.157      -0.022       0.137
ar.L1         -0.5845      0.061     -9.594      0.000      -0.704      -0.465
ar.L2         -0.7568      0.059    -12.890      0.000      -0.872      -0.642
ar.L3         -0.0750      0.013     -5.799      0.000      -0.100      -0.050
ar.L4         -0.0599      0.011     -5.241      0.000      -0.082      -0.038
ar.L5         -0.0590      0.011     -5.519      0.000      -0.080      -0.038
ar.L6         -0.0494      0.012     -4.227      0.000      -0.072      -0.026
ar.L7         -0.0688      0.012     -5.510      0.000      -0.093      -0.044
ar.L8         -0.0169      0.012     -1.436      0.151      -0.040       0.006
ar.L9         -0.0339      0.012     -2.749      0.006      -0.058      -0.010
ar.L10         0.0125      0.012      1.040      0.298      -0.011       0.036
ar.L11        -0.0191      0.012     -1.556      0.120      -0.043       0.005
ar.L12         0.0419      0.012      3.590      0.000       0.019       0.065
ar.L13         0.0201      0.013      1.548      0.122      -0.005       0.046
```

## 6 金融时间序列及相关模型

```
ar.L14    0.0001    0.013    0.010    0.992   -0.025    0.026
ar.L15   -0.0538    0.011   -5.114    0.000   -0.074   -0.033
ma.L1     0.5111    0.060    8.483    0.000    0.393    0.629
ma.L2     0.6688    0.057   11.704    0.000    0.557    0.781
sigma2    1.4146    0.015   95.337    0.000    1.385    1.444
==============================================================================
Ljung-Box (Q):                40.56   Jarque-Bera (JB):     10575.16
Prob(Q):                       0.45   Prob(JB):                0.00
Heteroskedasticity (H):        0.46   Skew:                   -0.22
Prob(H) (two-sided):           0.00   Kurtosis:               10.09
==============================================================================
Warnings:
[1] Covariance matrix calculated using the outer product of
    gradients (complex-step).
```

```
>>> arma122=sm.tsa.SARIMAX(ret,
    order=([1,1,1,1,1,1,1,0,1,0,0,1,1,1,0,1],0,2), trend='n').fit(disp=False)
>>> print(arma122.summary())
```

```
                           SARIMAX Results                            
==============================================================================
Dep. Variable:              returns   No. Observations:                 5030
Model:             SARIMAX([1,2,3,4,5,6,7,9,11,12,13,15],0,2)   Log Likelihood               -8011.944
Date:                Thu, 13 Feb 2020   AIC                           16053.888
Time:                        22:26:16   BIC                           16151.736
Sample:                             0   HQIC                          16088.172
                                   - 5030                                         
Covariance Type:                  opg                                         
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ar.L1         -0.5797      0.050    -11.513      0.000      -0.678      -0.481
ar.L2         -0.7495      0.053    -14.270      0.000      -0.852      -0.647
ar.L3         -0.0728      0.012     -6.058      0.000      -0.096      -0.049
ar.L4         -0.0580      0.011     -5.305      0.000      -0.079      -0.037
ar.L5         -0.0574      0.010     -5.589      0.000      -0.078      -0.037
ar.L6         -0.0378      0.010     -3.846      0.000      -0.057      -0.019
ar.L7         -0.0542      0.010     -5.590      0.000      -0.073      -0.035
ar.L9         -0.0319      0.008     -3.752      0.000      -0.049      -0.015
ar.L11        -0.0302      0.010     -3.086      0.002      -0.049      -0.011
ar.L12         0.0335      0.010      3.454      0.001       0.014       0.052
ar.L13         0.0209      0.010      2.151      0.031       0.002       0.040
ar.L15        -0.0537      0.008     -6.504      0.000      -0.070      -0.038
ma.L1          0.5073      0.050     10.231      0.000       0.410       0.604
ma.L2          0.6631      0.052     12.770      0.000       0.561       0.765
sigma2         1.4159      0.014     97.777      0.000       1.387       1.444
==============================================================================
Ljung-Box (Q):                43.38   Jarque-Bera (JB):     10524.97
Prob(Q):                       0.33   Prob(JB):                0.00
Heteroskedasticity (H):        0.46   Skew:                   -0.22
Prob(H) (two-sided):           0.00   Kurtosis:               10.07
==============================================================================
Warnings:
[1] Covariance matrix calculated using the outer product of
    gradients (complex-step).
```

## 6.2 GARCH 模型

[1] 协方差矩阵使用梯度的外积（复步法）计算。

```
>>> xresid = arma122.resid
>>> acf_pacf_fig(xresid, both=True, lag=40)
>>> plt.show()
>>> plot_LB_pvalue(xresid, noestimatedcoef=14, nolags=30)
>>> plt.show()
>>> acf_pacf_fig(xresid**2, lag=40)
>>> plt.show()
>>> from arch import arch_model
>>> garch = arch_model(xresid, p=2, q=2, mean='Zero')
>>> garchmod = garch.fit(disp='off')
>>> print(garchmod.summary())
```

零均值 - GARCH 模型结果

| 因变量： | 无 | R-squared： | 0.000 |
| :--- | :--- | :--- | :--- |
| 均值模型： | 零均值 | 调整后 R-squared： | 0.000 |
| 波动率模型： | GARCH | 对数似然值： | -6941.21 |
| 分布： | 正态 | AIC： | 13892.4 |
| 方法： | 最大似然 | BIC： | 13925.0 |
| | | 观测数： | 5030 |
| 日期： | 2020年3月19日，星期四 | 残差自由度： | 5025 |
| 时间： | 07:47:34 | 模型自由度： | 5 |

波动率模型

| | 系数 | 标准误 | t | P>|t| | 95.0% 置信区间 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| omega | 0.0301 | 8.450e-03 | 3.558 | 3.738e-04 | [1.350e-02, 4.662e-02] |
| alpha[1] | 0.0607 | 2.217e-02 | 2.740 | 6.141e-03 | [1.730e-02, 0.104] |
| alpha[2] | 0.1090 | 2.058e-02 | 5.298 | 1.170e-07 | [6.871e-02, 0.149] |
| beta[1] | 0.2236 | 0.300 | 0.745 | 0.456 | [-0.365, 0.812] |
| beta[2] | 0.5841 | 0.279 | 2.095 | 3.614e-02 | [3.773e-02, 1.131] |

协方差估计量：稳健

```
>>> garchresid = garchmod.std_resid
>>> acf_pacf_fig(garchresid, both=True, lag=40)
>>> plt.show()
>>> plot_LB_pvalue(garchresid, noestimatedcoef=0, nolags=30)
>>> plt.show()
>>> acf_pacf_fig(garchresid**2, both=True, lag=40)
>>> plt.show()
>>> plot_LB_pvalue(garchresid**2, noestimatedcoef=0, nolags=30)
>>> plt.show()
>>> from statsmodels.graphics.api import qqplot
>>> qqplot(garchresid, line='q', fit=True); plt.show()
```

## 6.3 其他扩展

如上所示，GARCH 模型成功捕捉了金融时间序列的一些重要特征。然而，它无法刻画金融时间序列的所有典型事实。例如，金融市场对坏消息和好消息的反应是不同的。存在一定程度的非对称性，这是 GARCH 模型无法捕捉的。因此，有许多 GARCH 模型的扩展来捕捉这些特征。这里我们讨论两种扩展。

### 6.3.1 EGARCH 模型

Nelson (1991) 提出的指数 GARCH (EGARCH) 模型用于允许正负收益之间存在非对称效应。其形式为

$$\begin{cases} X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iid}(0, 1) \\ \ln \sigma_t^2 = \omega + \sum_{i=1}^p \alpha_i (|\varepsilon_{t-i}| - \text{E}|\varepsilon_{t-i}|) + \sum_{j=1}^o \gamma_j \varepsilon_{t-j} + \sum_{k=1}^q \beta_k \ln \sigma_{t-k}^2. \end{cases}$$

注意，如果 $\varepsilon_t \sim \text{iidN}(0, 1)$，那么 $\text{E}|\varepsilon_h| = \sqrt{2/\pi}$，并且 EGARCH 模型的系数可以是正的或负的，这与 GARCH 模型不同。为了更好地理解 EGARCH 模型，让我们考虑阶数为 $(p=1, o=1, q=1)$ 的简单情况：

$$\ln \sigma_t^2 = \omega + \alpha_1 (|\varepsilon_{t-1}| - \text{E}|\varepsilon_{t-1}|) + \gamma_1 \varepsilon_{t-1} + \beta_1 \ln \sigma_{t-1}^2 = \omega + g(\varepsilon_{t-1}) + \beta_1 \ln \sigma_{t-1}^2$$

其中

$$g(\varepsilon_h) = \alpha_1 (|\varepsilon_h| - \text{E}|\varepsilon_h|) + \gamma_1 \varepsilon_h = \begin{cases} (\gamma_1 + \alpha_1)\varepsilon_h - \alpha_1 \text{E}|\varepsilon_h| & \text{if } \varepsilon_h \ge 0, \\ (\gamma_1 - \alpha_1)\varepsilon_h - \alpha_1 \text{E}|\varepsilon_h| & \text{if } \varepsilon_h < 0. \end{cases}$$

注意 $\varepsilon_h = X_h / \sigma_h$。方程 (6.12) 展示了对正负收益 $X_h$ 响应的非对称性。此外，由于负收益在金融市场中往往具有更大的影响，我们预期 $\gamma_1$ 为负。

### 6.3.2 TGARCH 模型

Glosten 等人 (1993) 和 Zakoian (1994) 引入了门限 GARCH (即 TGARCH) 模型来处理杠杆效应。TGARCH 模型具有以下形式

$$\begin{cases} X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iid}(0, 1) \\ \sigma_t^s = \omega + \sum_{i=1}^p \alpha_i |X_{t-i}|^s + \sum_{j=1}^o \gamma_j |X_{t-j}|^s I_{[X_{t-j}<0]} + \sum_{k=1}^q \beta_k \sigma_{t-k}^s \end{cases}$$ (6.13)

其中 $I_{[X_{t-j}<0]}$ 是 $X_{t-j}$ 为负的指示函数，即，

$$I_{[X_{t-j}<0]} = \begin{cases} 1 & \text{if } X_{t-j} < 0, \\ 0 & \text{if } X_{t-j} \ge 0. \end{cases}$$

如果幂 $s = 2$，模型 (6.13) 也称为 GJR-GARCH 模型；如果 $s = 1$，模型 (6.13) 也称为 ZGARCH 模型。为了说明，考虑阶数为 $(p = 1, o = 1, q = 1)$ 的简单 TGARCH/ZGARCH 模型：

$$\sigma_t = \omega + \alpha_1 |X_{t-1}| + \gamma_1 |X_{t-1}| I_{[X_{t-1}<0]} + \beta_1 \sigma_{t-1}$$

其中系数 $\alpha_1$、$\gamma_1$ 和 $\beta_1$ 应满足与 GARCH 模型类似的条件，并且 $\gamma_1$ 有时被称为*杠杆效应系数*。由于我们有

$$\alpha_1 |X_{t-1}| + \gamma_1 |X_{t-1}| I_{[X_{t-1}<0]} = \begin{cases} (\alpha_1 + \gamma_1)|X_{t-1}| & \text{if } X_{t-1} < 0, \\ \alpha_1 |X_{t-1}| & \text{if } X_{t-1} \ge 0, \end{cases}$$

很容易看出，正的 $X_{t-1}$ 对 $\sigma_t$ 的贡献是 $\alpha_1 |X_{t-1}|$，而负的 $X_{t-1}$ 具有更大的影响 $(\alpha_1 + \gamma_1)|X_{t-1}|$。TGARCH/ZGARCH 模型使用零作为其门限来分离过去收益的影响。

### 6.3.3 一个例子

*例 6.6 (IBM 股票对数收益率)* 文件夹 Ptsa-data 中的数据集 "ibmlogret" 是 IBM 股票从 2000 年 1 月到 2019 年 12 月的月度对数收益率序列，如图 6.29 所示。它通过了 KPSS 平稳性检验，并且图 6.30 所示的 ACF 和 PACF 图也说明了该序列的平稳性。另一方面，从图 6.31 所示的对数收益率的 Ljung-Box 检验的 $p$ 值可以清楚地看出它存在自相关。因此，我们应该首先为收益率序列建立一个合适的 ARMA 模型。使用函数 `choose_arma`，

## 6.3 其他扩展

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_213_0.png)

图 6.29 示例 6.6 中 IBM 股票对数收益率的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_213_1.png)

图 6.30 示例 6.6 中 IBM 股票对数收益率的 ACF 和 PACF 图

我们选择阶数 $(p, q) = (0, 1)$。从 ARMA 模型结果表中，我们看到系数的估计值 $(-0.1555)$ 显著不为零，因为 $p$ 值为 0.017。同时，通过检查图 6.32 所示的残差 Ljung-Box 检验的 $p$ 值图，估计的 ARMA(0,1) 的残差序列 $\{X_t\} = \text{armaresid}$ 表现为白噪声；并且残差具有 ARCH 效应；参见图 6.33 所示的平方残差 Ljung-Box 检验的 $p$ 值图。现在我们尝试为序列 $\text{armaresid}$ 构建一个合适的 GARCH 模型。结果发现没有合适的 GARCH 模型；参见零均值 - GARCH 模型结果表，其中 $\alpha_1$ 的估计值为零。因此，我们决定尝试 EGARCH 模型。从零均值 - EGARCH 模型结果表中，我们观察到所有系数的估计值在统计上都是显著的。此外，图 6.34 所示的估计 EGARCH 模型残差的 Ljung-Box 检验的 *p* 值图表明残差序列不相关；图 6.35 所示的平方残差 Ljung-Box 检验的 *p* 值图表明残差不再具有 ARCH 效应。此外，图 6.36 所示的残差 QQ 图除了左尾外令人满意。总之，估计的 EGARCH 模型很好地拟合了序列 $\{X_t\} = \text{armaresid}$。最后，IBM 股票对数收益率序列的完整结果模型如下：

> $$\begin{cases} R_t = X_t - 0.1555X_{t-1} \\ X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iidN}(0, 1) \\ \ln \sigma_t^2 = 0.1072 - 0.0901 \varepsilon_{t-1} + 0.9716 \ln \sigma_{t-1}^2. \end{cases}$$

其中 $R_t$ 表示对数收益率序列。要重现本示例中的结果和图表，请运行下面的 Python 代码。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_214_0.png)

图 6.31 示例 6.6 中 IBM 股票对数收益率的 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_214_1.png)

图 6.32 IBM 对数收益率 ARMA(0,1) 模型残差的 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_215_0.png)

图 6.33 IBM 对数收益率 ARMA 模型平方残差的 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_215_1.png)

图 6.34 示例 6.6 中序列 armaresid 的 EGARCH 模型残差的 LB 检验 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_216_0.png)

图 6.35 示例 6.6 中序列 armaresid 的 EGARCH 模型平方残差的 LB 检验 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_216_1.png)

图 6.36 示例 6.6 中序列 armaresid 的 EGARCH 模型残差的 QQ 图

pyTSA_ReturnsIBM

```
>>> import pandas as pd
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> ibm=pd.read_csv(dtpath + 'ibmlogret.csv',header=0)
>>> logret=ibm['logreturn']
>>> logret.index=ibm['date']
>>> logret.plot(); plt.show()
>>> sm.tsa.kpss(logret, regression='c', nlags='auto')
InterpolationWarning: p-value is greater than the indicated p-value
(0.07583649910331416, 0.1, 5, {'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> acf_pacf_fig(logret, both=True, lag=36)
>>> plt.show()
>>> plot_LB_pvalue(logret, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> from PythonTsa.Selecting_arma import choose_arma
# for statsmodels 0.13.0 and later, see the last code below
>>> choose_arma(logret, max_p=2, max_q=2, ctrl=1.01)
>>> arma=sm.tsa.ARMA(logret, order=(0,1)).fit(trend='nc')
# for statsmodels 0.13.0 and later, see the last code below
>>> print(arma.summary())

ARMA Model Results
==================
Dep. Variable:          logreturn   No. Observations:        240
Model:                 ARMA(0, 1)   Log Likelihood        -811.524
Method:                  css-mle   S.D. of innovations      7.116
Date:            Sat, 04 Apr 2020   AIC                   1627.047
Time:                    08:36:03   BIC                   1634.009
Sample:             01-01-2000      HQIC                  1629.852
                     - 12-01-2019
=================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-----------------------------------------------------------------
ma.L1.logreturn -0.1555      0.065     -2.389      0.017      -0.283      -0.028
=================================================================
Roots
=================================================================
                 Real        Imaginary           Modulus        Frequency
-----------------------------------------------------------------
MA.1            6.4303        +0.0000j           6.4303        0.0000
-----------------------------------------------------------------

>>> armaresid=arma.resid
>>> plot_LB_pvalue(armaresid, noestimatedcoef=1, nolags=36)
>>> plt.show()
>>> plot_LB_pvalue(armaresid**2, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> from arch import arch_model
>>> garch = arch_model(armaresid, p=1, q=1,
    mean='Zero').fit(disp='off')
>>> print(garch.summary())

Zero Mean - GARCH Model Results
==============================
Dep. Variable:          None   R-squared:              0.000
Mean Model:         Zero Mean   Adj. R-squared:         0.004
Vol Model:             GARCH   Log-Likelihood:       -798.690
Distribution:         Normal   AIC                   1603.38
Method:     Maximum Likelihood   BIC                   1613.82
No. Observations: 240
Date: Sun, Apr 05 2020 Df Residuals: 237
Time: 07:23:29 Df Model: 3
Volatility Model
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.
------------------------------------------------------------------------------
omega          0.8071      0.841      0.959      0.337     [ -0.842,  2.456]
alpha[1]       0.0000   3.142e-02      0.000      1.000 [-6.159e-02,6.159e-02]
beta[1]        0.9756   4.809e-02     20.286  1.721e-91     [  0.881,  1.070]
==============================================================================
Covariance estimator: robust
```

```
>>> egarch = arch_model(armaresid, p=0, o=1, q=1, mean='Zero',
    vol='EGARCH').fit(disp='off')
>>> print(egarch.summary())
              Zero Mean - EGARCH Model Results
==============================================================================
Dep. Variable:                   None   R-squared:                       0.000
Mean Model:                 Zero Mean   Adj. R-squared:                  0.004
Vol Model:                      EGARCH   Log-Likelihood:               -792.663
Distribution:                  Normal   AIC:                           1591.33
Method:            Maximum Likelihood   BIC:                           1601.77
                                        No. Observations:                 240
Date:                Sat, Apr 04 2020   Df Residuals:                     237
Time:                        17:52:19   Df Model:                           3
Volatility Model
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.
------------------------------------------------------------------------------
omega          0.1072   6.157e-02      1.741  8.165e-02 [-1.347e-02,  0.228]
gamma[1]      -0.0901   3.596e-02     -2.506  1.222e-02  [ -0.161,-1.963e-02]
beta[1]        0.9716   1.588e-02     61.182      0.000     [  0.940,  1.003]
==============================================================================
Covariance estimator: robust
```

```
>>> egarchresid=egarch.std_resid
>>> plot_LB_pvalue(egarchresid, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> plot_LB_pvalue(egarchresid**2, noestimatedcoef=0, nolags=36)
>>> plt.show()
>>> from statsmodels.graphics.api import qqplot
>>> qqplot(egarchresid, line='q', fit=True); plt.show()
# the following is for statsmodels of v. 0.13.0 and later
>>> from PythonTsa.Selecting_arma2 import choose_arma2
>>> choose_arma2(logret, max_p=2, max_q=2, ctrl=1.01)
>>> from statsmodels.tsa.arima.model import ARIMA
>>> arma=ARIMA(logret, order=(0,0,1),trend='n').fit()
```

在金融领域，一个极其重要的衡量指标是与投资组合相关的风险，而资产收益率波动率（方差）是风险衡量中使用的关键因素。因此，理解波动率的变化对于金融市场至关重要。投资者要求更高的预期回报作为持有风险更高资产的补偿。在本章中，我们讨论了 ARCH 和 GARCH模型及其一些扩展。还有其他替代方法可用于捕捉异方差效应和其他典型特征，例如，GARCH-M模型、随机波动率模型等。

更多关于金融时间序列分析的理论和技术细节，可以参考例如Campbell等人（2012）、Tsay（2010）以及Fan和Yao（2003）的著作。至于金融时间序列分析在金融行业的应用，Franke等人（2019）是一本优秀的教科书，适合大学生和从业者。Hilpisch（2015）是一本近期出版的书籍，其中使用Python实现了分析技术。

## 习题

**6.1** 首先，像示例6.1那样，对示例6.2中的收益率序列`logret`进行描述性分析。`logret`是白噪声吗？然后为其建立一个完整且合适的模型。

**6.2** 证明如果 $\varepsilon_t \sim \text{iidN}(0, 1)$ 且 $0 < \alpha_1 < 1$，则 (1) 式(6.5)中的 $\eta_t = \sigma_t^2(\varepsilon_t^2 - 1)$ 是白噪声；(2) $X_t$ 的峰度，即 $\text{E}(X_t^4)/[\text{E}(X_t^2)]^2$ 大于3。（提示：$\text{E}(\varepsilon_t^4) = 3$，且峰度大于3意味着尾部比相应的正态分布更厚。）

**6.3** 给定一个GARCH(2,1)过程如下

$$\begin{cases} X_t = \sigma_t \varepsilon_t, \varepsilon_t \sim \text{iidN}(0, 1) \\ \sigma_t^2 = 0.1 + 0.2 X_{t-1}^2 + 0.1 X_{t-2}^2 + 0.6 \sigma_{t-1}^2, \end{cases}$$

模拟一个大小为1000的样本，然后像示例6.3那样分析模拟数据，并为模拟序列建立一个合适的GARCH模型。（建议：多次进行此练习！）

**6.4** 使用 $\eta_t = \sigma_t^2(\varepsilon_t^2 - 1)$，(1) 将式(6.6)中定义的 $p = 2, q = 1$ 的GARCH(2,1)模型重写为ARMA(2,1)模型；(2) 将式(6.6)中定义的 $p = 1, q = 2$ 的GARCH(1,2)模型重写为ARMA(2,2)模型。

**6.5** 对于示例3.1中的南半球温度波动数据序列，它是否存在ARCH效应？为该时间序列建立一个完整且合适的模型。

**6.6** 在命题6.1的条件下，证明如果 $X_t$ 是一个平稳过程，那么我们有

$$E(X_t^2) = \frac{\omega}{1 - \sum_{i=1}^m (\alpha_i + \beta_i)}.$$

**6.7** 验证示例6.1中收益率`pgret`的绝对序列是自相关的，示例6.2中收益率`logret`的绝对序列也是自相关的。然后回答问题：收益率序列是否倾向于独立？

**6.8** 在示例6.5中，如果我们用 $\varepsilon_t \sim \text{iidT}(0, 1)$ 替换 $\varepsilon_t \sim \text{iidN}(0, 1)$，并重新拟合GARCH(2,2)模型到序列`xresid`，我们能否获得一个更好的模型？

**6.9** 在示例6.6中，(1) 对于序列`armaresid`，尝试ZGARCH模型，我们能否为其建立一个合适的ZGARCH模型？(2) 如果用 $\varepsilon_t \sim \text{iidT}(0, 1)$ 替换 $\varepsilon_t \sim \text{iidN}(0, 1)$，EGARCH或ZGARCH模型能否更好地拟合序列`armaresid`？

## 第7章
多元时间序列分析

在本章中，我们考虑多元（向量）时间序列分析和预测问题。与单变量情况不同，我们现在面临多元时间序列的两个困难：可识别性和维数灾难。因此，本章重点介绍一种特殊且有用的VAR模型。首先，介绍多元时间序列和一般VARMA模型的基本概念。然后，我们详细阐述VAR模型的构建、预测、格兰杰因果检验和脉冲响应分析。

## 7.1 基本概念

在前面的章节中，我们已经详细阐述了单变量时间序列分析和预测的方法论和技术。然而，在实践中，我们也经常遇到多元时间序列的情况。例如，一个简单的宏观经济系统至少有三个时间序列变量：消费、投资和出口，它们往往相互依赖，需要作为一个系统一起研究。多元时间序列分析同时考虑多个时间序列，研究变量之间随时间变化的动态关系，并预测多元时间序列的未来值。一般来说，单变量时间序列分析的大多数基本概念都可以扩展到多元情况。我们应该特别注意多元情况与单变量情况之间相同概念的差异。

### 7.1.1 协方差和相关矩阵函数

首先，我们来看一个例子：一个投资组合。它由 $K$ 只股票组成。投资组合的收益率可以表示为一个 $K$ 维向量时间序列 $\mathbf{X}_t = (X_{t1}, \cdots, X_{tK})'$，其中 $X_{tk}$ 表示投资组合中股票 $X_k$ 在时间 $t$ 的收益率，且 $1 \le k \le K$。这样的时间序列不仅具有与单变量时间序列相似的性质，还具有独特的特征。

**定义 7.1** 一个 $K$ 维向量过程 $\mathbf{X}_t = (X_{t1}, \cdots, X_{tK})'$ 被称为 $K$ 维向量（多元）时间序列，如果每个分量过程 $X_{tk}$（$1 \le k \le K$）都是一个单变量时间序列。

对于多元时间序列，发现两个不同分量时间序列之间的关系很重要，尽管每个分量时间序列可以独立研究。这引出了以下定义。

**定义 7.2**

(1) $K$ 维向量时间序列 $\mathbf{X}_t = (X_{t1}, \cdots, X_{tK})'$ 的均值向量（函数）是

$$\boldsymbol{\mu}_t = \mathrm{E}(\mathbf{X}_t) = (\mu_{t1}, \cdots, \mu_{tK})' = (\mathrm{E}X_{t1}, \cdots, \mathrm{E}X_{tK})'.$$

(2) 协方差矩阵（函数）是

$$\boldsymbol{\Gamma}(t+h, t) = \mathrm{Cov}(\mathbf{X}_{t+h}, \mathbf{X}_t) = \mathrm{E}[(\mathbf{X}_{t+h} - \boldsymbol{\mu}_{t+h})(\mathbf{X}_t - \boldsymbol{\mu}_t)'] = [\gamma_{ij}(t+h, t)]_{K \times K}$$

其中 $\gamma_{ij}(t+h, t) = \mathrm{Cov}(X_{t+h,i}, X_{t,j})$，当 $i = j$ 时是分量序列 $X_{ti}$ 的自协方差；当 $i \neq j$ 时是两个分量序列 $X_{ti}$ 和 $X_{tj}$ 的互协方差。

(3) 相关矩阵（函数）是

$$\boldsymbol{\rho}(s, t) = \mathrm{Corr}(\mathbf{X}_s, \mathbf{X}_t) = [\rho_{ij}(s, t)]_{K \times K} = \left[ \frac{\gamma_{ij}(s, t)}{\sqrt{\gamma_{ii}(s, s)\gamma_{jj}(t, t)}} \right]_{K \times K}$$

其中 (i) $\rho_{ij}(s, t) = \gamma_{ij}(s, t) / \sqrt{\gamma_{ii}(s, s)\gamma_{jj}(t, t)}$，当 $i = j$ 时是分量序列 $X_{ti}$ 的自相关；当 $i \neq j$ 时是两个分量序列 $X_{ti}$ 和 $X_{tj}$ 的互相关。(ii) $\gamma_{ii}(s, s)$ 是分量序列 $X_{ti}$ 在时间 $s$ 的方差，$\gamma_{jj}(t, t)$ 是分量序列 $X_{tj}$ 在时间 $t$ 的方差。

请注意，在一些文献中，协方差（相关）矩阵函数被称为互协方差（互相关）矩阵函数，而在另一些文献中，它被称为自协方差（自相关）矩阵函数。实际上，协方差（相关）矩阵的对角元素是自相关的，而非对角元素是互相关的。

### 7.1.2 平稳性和向量白噪声

我们知道，单变量时间序列的平稳性对于为其建立合适的模型很重要。在多元情况下也是如此。因此，我们将平稳性的概念扩展到多元情况。

**定义 7.3** 一个多元（向量）时间序列 $\mathbf{X}_t = (X_{t1}, \cdots, X_{tK})'$ 被称为（弱）平稳的，如果其均值向量 $\mathbf{E}(\mathbf{X}_t)$ 和协方差矩阵 $\text{Cov}(\mathbf{X}_{t+h}, \mathbf{X}_t)$ 都与 $t$ 无关。也就是说，它们可以表示为

$\mathbf{E}(\mathbf{X}_t) = \boldsymbol{\mu}$ 且 $\text{Cov}(\mathbf{X}_{t+h}, \mathbf{X}_t) = \boldsymbol{\Gamma}(h) = [\gamma_{ij}(h)]_{K \times K}$ 对于所有时间点 $t$，

其中 $\boldsymbol{\Gamma}(h)$ 被称为向量时间序列的 $h$ 阶滞后协方差矩阵。

这个定义看起来与单变量情况下的定义相似。然而，它要求对于任意两个分量序列 $X_{ti}$ 和 $X_{tj}$，有 $\gamma_{ij}(t + h, t) = \gamma_{ij}(h)$。不难证明平稳向量时间序列的以下性质。

**命题 7.1** *如果向量时间序列 $\mathbf{X}_t = (X_{t1}, \cdots, X_{tK})'$ 是平稳的，那么我们有：*

- (1) 它的每个分量序列 $X_{tk}$（$k = 1, \cdots, K$）都是一个单变量平稳时间序列。

- (2) 相关矩阵可以写为

$$\boldsymbol{\rho}(h) = [\rho_{ij}(h)]_{K \times K} = \left[ \frac{\gamma_{ij}(h)}{\sqrt{\gamma_{ii}(0)\gamma_{jj}(0)}} \right]_{K \times K} = \mathbf{D}^{-1/2} \boldsymbol{\Gamma}(h) \mathbf{D}^{-1/2}$$

其中 $\mathbf{D} = \text{Diag}[\gamma_{11}(0), \gamma_{22}(0), \cdots, \gamma_{KK}(0)]$ 是一个对角矩阵，且 $\gamma_{ii}(0) = \text{Var}(X_{ti})$。

- (3) 对于任意整数 $h$，有 $\boldsymbol{\Gamma}(h) = \boldsymbol{\Gamma}(-h)'$ 和 $\boldsymbol{\rho}(h) = \boldsymbol{\rho}(-h)'$。

- (4) 对于所有 $1 \le i, j \le K$ 和任意整数 $h$，有 $|\gamma_{ij}(h)| \le \sqrt{\gamma_{ii}(0)\gamma_{jj}(0)}$ 和 $|\rho_{ij}(h)| \le 1$。特别地，对于 $1 \le i \le K$，有 $\rho_{ii}(0) = 1$。

- (5) 协方差和相关矩阵都是半正定的，因此对于任意正整数 $n$ 和任意一组 $K$ 维实向量 $\mathbf{a}_1, \mathbf{a}_2, \cdots, \mathbf{a}_n$，

$$\sum_{i,j=1}^n \mathbf{a}_i' \boldsymbol{\Gamma}(i - j) \mathbf{a}_j \ge 0 \quad \text{and} \quad \sum_{i,j=1}^n \mathbf{a}_i' \boldsymbol{\rho}(i - j) \mathbf{a}_j \ge 0.$$

众所周知，白噪声序列在单变量时间序列建模中用作构建模块。在多元情况下，有一个具有相同功能的对应物。现在我们给出它的定义。

**定义 7.4** 向量时间序列 $\boldsymbol{\varepsilon}_t = (\varepsilon_{t1}, \cdots, \varepsilon_{tK})'$ 被称为均值向量为 $\mathbf{0}$、协方差矩阵为 $\boldsymbol{\Sigma}$ 的**向量白噪声**，如果满足 (1) $\mathrm{E}(\boldsymbol{\varepsilon}_t) = \mathbf{0}$，(2) $\mathrm{E}(\boldsymbol{\varepsilon}_t \boldsymbol{\varepsilon}_t') = \boldsymbol{\Sigma}$，以及 (3) $\mathrm{E}(\boldsymbol{\varepsilon}_s \boldarepsilon_t') = \mathbf{0} (s \neq t)$，其中 $\boldsymbol{\Sigma}$ 是一个对称正定矩阵。

尽管这个定义看起来与单变量情形下的定义相似，但以下关于它的说明值得注意：

- 向量白噪声序列显然是平稳的，其每个分量 $\varepsilon_{tk} (k = 1, \cdots, K)$ 都是一个单变量白噪声序列。
- 尽管白噪声序列的分量在不同时间点上是不相关的，但它们可能是同期相关的，除非协方差矩阵 $\boldsymbol{\Sigma}$ 是一个对角矩阵。
- 我们将白噪声序列表示为 $\boldsymbol{\varepsilon}_t \sim \mathrm{WN}(\mathbf{0}, \boldsymbol{\Sigma})$。有时我们进一步要求白噪声序列是独立同分布的（iid），并通过写作 $\boldsymbol{\varepsilon}_t \sim \mathrm{iid}(\mathbf{0}, \boldsymbol{\Sigma})$ 来区分。此外，如果白噪声 $\boldsymbol{\varepsilon}_t \sim \mathrm{N}(\mathbf{0}, \boldsymbol{\Sigma})$（$K$维正态分布），则我们记为 $\boldsymbol{\varepsilon}_t \sim \mathrm{iidN}(\mathbf{0}, \boldsymbol{\Sigma})$。
- 协方差矩阵函数

$$\boldsymbol{\Gamma}(h) = \begin{cases} \boldsymbol{\Sigma}, & \text{如果 } h = 0, \\ \mathbf{0}, & \text{其他情况}. \end{cases}$$

- 对于任意 $h \neq 0$，相关矩阵函数 $\boldsymbol{\rho}(h) = \mathbf{0}$。至于 $\boldsymbol{\rho}(0)$，其所有对角线元素为1，非对角线元素可能非零。

*例 7.1（一个二元平稳时间序列）* 假设 $\boldsymbol{\varepsilon}_t \sim \mathrm{WN}(\mathbf{0}, \mathbf{I})$，且向量时间序列

$$\mathbf{X}_t = \begin{bmatrix} X_{t1} \\ X_{t2} \end{bmatrix} = \begin{bmatrix} \varepsilon_t \\ \varepsilon_t + 0.75\varepsilon_{t-10} \end{bmatrix}.$$

那么很容易看出均值向量 $\boldsymbol{\mu} = \mathbf{0}$。协方差矩阵函数为

$$\boldsymbol{\Gamma}(0) = \mathrm{E}(\mathbf{X}_t \mathbf{X}_t') = \begin{bmatrix} \mathrm{E}\varepsilon_t^2 & \mathrm{E}(\varepsilon_t^2 + 0.75\varepsilon_t \varepsilon_{t-10}) \\ \mathrm{E}(\varepsilon_t^2 + 0.75\varepsilon_t \varepsilon_{t-10}) & \mathrm{E}(\varepsilon_t + 0.75\varepsilon_{t-10})^2 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 1.5625 \end{bmatrix},$$

类似地，

$$\boldsymbol{\Gamma}(-10) = \boldsymbol{\Gamma}(10)' = \begin{bmatrix} 0 & 0.75 \\ 0 & 0.75 \end{bmatrix},$$

并且对于 $h \neq 0, 10, -10$，有 $\boldsymbol{\Gamma}(h) = \mathbf{0}$。方差向量为

$$\boldsymbol{\sigma}^2 = \mathrm{Var}(\mathbf{X}_t) = \begin{bmatrix} \mathrm{Var}(X_{t1}) \\ \mathrm{Var}(X_{t2}) \end{bmatrix} = \begin{bmatrix} 1 \\ 1.5625 \end{bmatrix}.$$

相关矩阵函数为

$$\rho(0) = \begin{bmatrix} 1 & 0.8 \\ 0.8 & 1 \end{bmatrix}, \quad \rho(-10) = \rho(10)' = \begin{bmatrix} 0 & 0.6 \\ 0 & 0.48 \end{bmatrix},$$

并且对于 $h \neq 0, 10, -10$，有 $\rho(h) = \mathbf{0}$。

### 7.1.3 样本协方差与相关矩阵

如果我们有一个来自平稳 $K$ 维时间序列的大小为 $T$ 的样本 $\mathbf{X}_{1:T} = \{\mathbf{X}_1, \mathbf{X}_2, \cdots, \mathbf{X}_T\}$，那么我们可以计算：

(1) 样本均值向量

$$\overline{\mathbf{X}} = \frac{1}{T} \sum_{t=1}^T \mathbf{X}_t = \frac{1}{T} \left( \sum_{t=1}^T X_{t1}, \sum_{t=1}^T X_{t2}, \cdots, \sum_{t=1}^T X_{tK} \right)' = (\overline{X}_1, \overline{X}_2, \cdots, \overline{X}_K)'. \tag{7.1}$$

(2) 样本协方差矩阵函数

$$\hat{\mathbf{\Gamma}}(h) = \begin{cases} \frac{1}{T} \sum_{t=1}^{T-h} (\mathbf{X}_{t+h} - \overline{\mathbf{X}})(\mathbf{X}_t - \overline{\mathbf{X}})' = [\hat{\gamma}_{ij}(h)]_{K \times K}, & 0 \leq h \leq T - 1, \\ \hat{\mathbf{\Gamma}}(-h)', & 1 - T \leq h < 0 \end{cases} \tag{7.2}$$

其中 $\hat{\gamma}_{ij}(h) = \frac{1}{T} \sum_{t=1}^{T-h} (X_{t+h,i} - \overline{X}_i)(X_{t,j} - \overline{X}_j)$。

(3) 样本相关矩阵函数

$$\hat{\rho}(h) = [\hat{\rho}_{ij}(h)]_{K \times K} = \left[ \frac{\hat{\gamma}_{ij}(h)}{\sqrt{\hat{\gamma}_{ii}(0)\hat{\gamma}_{jj}(0)}} \right]_{K \times K} = \hat{\mathbf{D}}^{-1/2} \hat{\mathbf{\Gamma}}(h) \hat{\mathbf{D}}^{-1/2} \tag{7.3}$$

其中 $\hat{\mathbf{D}} = \text{Diag}[\hat{\gamma}_{11}(0), \hat{\gamma}_{22}(0), \cdots, \hat{\gamma}_{KK}(0)]$。

自然地，$\overline{\mathbf{X}}$、$\hat{\mathbf{\Gamma}}(h)$ 和 $\hat{\rho}(h)$ 分别是均值向量 $\boldsymbol{\mu}$、协方差矩阵函数 $\mathbf{\Gamma}(h)$ 和相关矩阵函数 $\rho(h)$ 的估计量。显然，$\overline{\mathbf{X}}$ 是 $\boldsymbol{\mu}$ 的无偏估计量。更重要的是，在某些条件下，$\overline{\mathbf{X}}$、$\hat{\mathbf{\Gamma}}(h)$ 和 $\hat{\rho}(h)$ 分别是 $\boldsymbol{\mu}$、$\mathbf{\Gamma}(h)$ 和 $\rho(h)$ 的一致估计量。关于它们的大样本性质的更多细节，可以参考例如 Wei (2019)、Brockwell and Davis (2016, 第8章) 和 Tsay (2014)。此外，与单变量情形类似，对于一个非平稳向量时间序列样本，我们也可以通过 (7.1)、(7.2) 和 (7.3) 分别计算所谓的样本均值、样本协方差矩阵和样本相关矩阵。它们当然不具备平稳向量时间序列样本的相同性质。

与单变量情形中的 ACF 图类似，样本相关函数 $\hat{\rho}_{ij}(h)$ 的图有助于我们判断向量时间序列或所得残差序列的平稳性和白噪声特性。`PythonTsa` 包中的函数 `multi_ACFfig(x, n lags)` 是绘制此类图的工具。参数 `n lags` 实际上是 (7.3) 中的滞后 $h$。如果维度为 $K$，则有 $K^2$ 个这样的图。因此，当 $K$ 很大时，绘制样本相关函数会变得繁琐。此时，一个替代方案是总结 $\hat{\Gamma}(h)$（$\hat{\rho}(h)$）的信息。对于任意 $h > 0$，在原假设 $H_0: \Gamma(h) = \mathbf{0}$（即 $\rho(h) = \mathbf{0}$）下，检验统计量

$$\eta(h) = \frac{T^2}{T - h} \text{tr}[\hat{\Gamma}(h)' \hat{\Gamma}(0)^{-1} \hat{\Gamma}(h) \hat{\Gamma}(0)^{-1}]$$

渐近服从自由度为 $K^2$ 的卡方分布，其中 $\text{tr}[\mathbf{A}] = \sum_{i=1}^K a_{ii}$ 称为矩阵 $\mathbf{A}$ 的迹，$a_{11}, \cdots, a_{KK}$ 是 $\mathbf{A}$ 的对角线元素。统计量 $\eta(h)$ 可称为*滞后 $h$ 处相关矩阵的扩展迹*。因此，我们可以计算该检验的 $\chi^2(K^2)$ 统计量的 $p$ 值，并将 $p$ 值对滞后 $h$ 作图。例如，参见 Tsay (2014, 第1章)。`PythonTsa` 包中的函数 `MultiTrCorrPvalue` 用于实现这种替代方案。稍后将给出示例。

### 7.1.4 多元 Portmanteau 检验

与单变量情形一样，检查一个 $K$ 维平稳向量时间序列 $\mathbf{X}_t$ 是否相关，以及检验所得残差序列是否为白噪声序列，都是至关重要的。单变量时间序列的 Portmanteau 检验已被多位作者扩展到向量情形，例如 Hosking (1980)、Li and McLeod (1981)。并且至今，该主题仍在研究中，例如参见 Mahdi and Mcleod (2012) 和 Thu (2017)。

假设大小为 $T$ 的样本 $\mathbf{X}_{1:T} = \{\mathbf{X}_1, \mathbf{X}_2, \cdots, \mathbf{X}_T\}$ 来自一个均值向量为 $\mathbf{0}$、协方差矩阵为 $\Sigma = \Gamma(0)$ 的平稳 $K$ 维时间序列 $\mathbf{X}_t$。显然，$\mathbf{X}_t$ 是一个白噪声序列当且仅当对于任意整数 $h > 0$，有 $\rho(h) = \mathbf{0}$。*多元 Portmanteau 检验*旨在检验 $H_0: \rho(1) = \rho(2) = \cdots = \rho(m) = \mathbf{0}$ 对 $H_1: \rho(s) \neq \mathbf{0}$（对于某个 $1 \leq s \leq m$），其中 $m$ 是一个正整数。原始的检验统计量为

$$Q(m) = T \sum_{h=1}^m \text{tr}[\hat{\Gamma}(h)' \hat{\Gamma}(0)^{-1} \hat{\Gamma}(h) \hat{\Gamma}(0)^{-1}]. \quad (7.4)$$

(7.4) 有两种广泛使用的修正形式。一种是

$$Q_{LB}(m) = T^2 \sum_{h=1}^m \frac{1}{T-h} \text{tr}[\hat{\Gamma}(h)' \hat{\Gamma}(0)^{-1} \hat{\Gamma}(h) \hat{\Gamma}(0)^{-1}]$$

它类似于单变量情形下的 Ljung-Box 检验统计量，通常被称为多元 Ljung-Box 检验统计量，由 Hosking (1980) 引入。另一种是

$$Q_{LM}(m) = T \sum_{h=1}^m \text{tr}[\hat{\Gamma}(h)' \hat{\Gamma}(0)^{-1} \hat{\Gamma}(h) \hat{\Gamma}(0)^{-1}] + \frac{K^2 m(m+1)}{2T}$$

由 Li 和 McLeod (1981) 给出。一般来说，(7.5) 和 (7.6) 相对于 (7.4) 都有显著的改进。例如，参见 Lütkepohl (2005) 和 Li (2004)。另一方面，在大样本情况下，$Q_{LB}(m)$ 和 $Q_{LM}(m)$ 都渐近等价于 $Q(m)$。并且在原假设和其他某些温和条件下，这三个综合统计量都渐近服从自由度为 $mK^2$ 的卡方分布。

PythonTsa 包中有一个函数用于实现综合检验。该函数是

```
MultiQpvalue_plot(x,p,q,noestimatedcoef,nolags,modified)
```

其中参数 p 和 q 是 VARMA 模型的阶数（见第 6.2 节），默认为零；noestimatedcoef 是模型中估计系数的数量，默认为零；nolags 是一个正整数，表示对 $m = 1, 2, \cdots, nolags$ 进行综合检验；modified 是布尔值，默认情况下 modified=True，这意味着计算 $Q_{LB}(m)$；否则如果 modified=False，则计算 $Q_{LM}(m)$。一旦执行该函数，P 值图会自动生成。如果需要，也可以获得检验统计量值和 P 值。

例 7.2（四维高斯白噪声）如果白噪声 $\varepsilon_t \sim N(0, \Sigma)$，则它是高斯（正态）白噪声。现在假设四维白噪声 $\varepsilon_t \sim N(0, \Sigma)$，其中

$$\Sigma = \begin{bmatrix} 1.0 & 0.6 & 0.2 & 0.1 \\ 0.6 & 1.0 & 0.1 & 0.4 \\ 0.2 & 0.1 & 1.0 & 0.5 \\ 0.1 & 0.4 & 0.5 & 1.0 \end{bmatrix}$$

是一个对称正定矩阵。因此，我们有 $\rho(0) = \Sigma$，并且对于任何整数 $h > 0$，$\Gamma(h) = \rho(h) = 0$。我们首先使用 numpy 包中的函数 multivariate_normal 模拟一个大小为 10,000 的白噪声样本。然后应用函数 `multi_ACFfig` 绘制样本相关函数图。图 7.1 显示了样本相关函数图，并展示了白噪声相关函数的特征。然而，由于空间有限，样本相关函数 $\hat{\rho}_{ij}(h)$ 的值无法清晰看到。现在我们绘制样本相关矩阵扩展迹的 $P$ 值图。从图 7.2 中，我们观察到所有 $P$ 值都远大于 0.05，这意味着样本来自白噪声过程。最后，使用函数 `MultiQpvalue_plot` 绘制该样本的综合检验 $P$ 值图，如图 7.3 所示。水平轴上的标签“Lag”实际上是 (7.5) 中的 $m$。我们还看到所有 $P$ 值都远大于 0.05，即我们应再次接受样本来自白噪声过程。以下是该示例的 Python 代码。

```
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> mean = [0,0,0,0]
>>> cov = [[1.0,0.6,0.2,0.1],
...         [0.6,1.0,0.1,0.4],
...         [0.2,0.1,1.0,0.5],
...         [0.1,0.4,0.5,1.0]]
>>> np.random.seed(1517)
>>> x= np.random.multivariate_normal(mean, cov, size=10000)
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> multi_ACFfig(x, nlags=12)
>>> plt.show()
>>> from PythonTsa.MultiCorrPvalue import MultiTrCorrPvalue
>>> tr_st, pv = MultiTrCorrPvalue(x, lags=20)
>>> plt.show()
>>> from PythonTsa.plot_multi_Q_pvalue import MultiQpvalue_plot
>>> qs, pv = MultiQpvalue_plot(x, nolags=24)
>>> plt.show()
```

例 7.3（美国 GDP 和失业率向量时间序列）文件夹 Ptsadata 中的数据集“USQgdpunemp”来自 Tsay (2014)。列“gdp”和“rate”分别是 1948 年至 2011 年的美国季度实际 GDP 和失业率，数据经过季节性调整。首先，我们对“gdp”取对数，得到二维向量时间序列 mda ['lgdp', 'rate']。我们绘制序列 mda 的样本相关函数图，如图 7.4 所示。从图 7.4 的图中，我们看到随着滞后 h（在水平轴上）增加，相关函数非常缓慢或几乎不衰减，因此序列 mda 应该是非平稳的。其次，我们对 mda 进行差分，得到差分序列 dmda。对于 dmda，我们绘制时间序列图（如图 7.5 所示）和相关函数图（如图 7.6 所示）。我们观察到图 7.6 中的相关函数图与图 7.4 中的非常不同，前者相关函数值快速进入 95% 置信（区间）带。这加上图 7.5 中时间序列图的模式表明，差分序列 dmda 应该是平稳的。第三，我们对序列 dmda 进行综合（Ljung-Box）检验，得到 p 值图如图 7.7 所示。我们看到所有 p 值几乎为零。这说明序列 dmda 不是向量白噪声，而是相关的，因此对其进行建模值得考虑。

该示例的 Python 代码如下。

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> from PythonTsa.plot_multi_Q_pvalue import MultiQpvalue_plot
>>> from PythonTsa.datadir import getdtdpath
>>> dtdpath=getdtdpath()
>>> mda=pd.read_csv(dtdpath + 'USQgdpunemp.csv', header=0)
>>> mda=mda[['gdp', 'rate']]
>>> dates=pd.date_range('1948-01', periods=len(mda), freq='Q')
>>> mda.index=dates
>>> mda['gdp']=np.log(mda['gdp'])
>>> mda.columns=['lgdp', 'rate']
>>> multi_ACFfig(mda, nlags=16)
>>> plt.show()
>>> dmda = mda.diff(1).dropna()
>>> dmda.columns=['dlgdp', 'drate']
>>> dmda.plot(); plt.show()
>>> multi_ACFfig(dmda, nlags=16)
>>> plt.show()
>>> qs, pv = MultiQpvalue_plot(dmda, nolags=16)
>>> plt.show()
```

## 7.2 VARMA 模型

与单变量情形类似，我们可以为平稳向量（多元）时间序列定义自回归移动平均模型。它们是一类广泛使用的多元时间序列模型。它们在形式上类似于单变量情形下的 ARMA 模型。然而，它们存在一些新的问题。

### 7.2.1 定义

**定义 7.5** (1) 假设 $p$, $q$ 都是非负整数，则以下方程称为 $K$ 维向量（多元）$(p, q)$ 阶自回归移动平均模型，记为 VARMA$(p, q)$：

$$\mathbf{X}_t - \mathbf{\Phi}_1 \mathbf{X}_{t-1} - \cdots - \mathbf{\Phi}_p \mathbf{X}_{t-p} = \boldsymbol{\nu} + \boldsymbol{\varepsilon}_t + \mathbf{\Theta}_1 \boldsymbol{\varepsilon}_{t-1} + \cdots + \mathbf{\Theta}_q \boldsymbol{\varepsilon}_{t-q} \quad (7.7)$$

其中 $\boldsymbol{\nu}$ 是 $K$ 维常数向量；$\boldsymbol{\varepsilon}_t \sim \text{WN}(\mathbf{0}, \mathbf{\Sigma})$；$\mathbf{\Phi}_1, \cdots, \mathbf{\Phi}_p$ 是 AR 部分的 $K \times K$ 矩阵参数（系数），且 $\mathbf{\Phi}_p \neq \mathbf{0}$；$\mathbf{\Theta}_1, \cdots, \mathbf{\Theta}_q$ 是 MA 部分的 $K \times K$ 矩阵参数（系数），且 $\mathbf{\Theta}_q \neq \mathbf{0}$。(2) 如果向量时间序列 $\{\mathbf{X}_t\}$ 是平稳的并满足如 (7.7) 的方程，则我们称其为 VARMA$(p, q)$ 过程。

我们对定义 7.5 给出一些说明：

-   如果向量时间序列 $\{\mathbf{X}_t\}$ 是 VARMA$(p, q)$ 过程或 VARMA$(p, q)$ 模型 (7.7) 是平稳的，则其均值向量

    $$\boldsymbol{\mu} = \text{E}(\mathbf{X}_t) = (\mathbf{I} - \mathbf{\Phi}_1 - \cdots - \mathbf{\Phi}_p)^{-1} \boldsymbol{\nu}$$

    其中 $\mathbf{I}$ 是单位矩阵。

-   使用后移（滞后）算子 $B$，VARMA$(p, q)$ 模型可以重写为

    $$\mathbf{\Phi}(B)\mathbf{X}_t = \boldsymbol{\nu} + \mathbf{\Theta}(B)\boldsymbol{\varepsilon}_t$$

    其中 $\mathbf{\Phi}(z) = \mathbf{I}_K - \mathbf{\Phi}_1 z - \cdots - \mathbf{\Phi}_p z^p$ 和 $\mathbf{\Theta}(z) = \mathbf{I}_K + \mathbf{\Theta}_1 z + \cdots + \mathbf{\Theta}_q z^q$ 分别是 VAR 和 VMA 矩阵多项式。注意矩阵 $\mathbf{\Phi}(z)$、$\mathbf{\Theta}(z)$ 的每个元素都是一个实系数多项式，次数分别小于或等于 $p$、$q$。

-   如果 $p > 0$, $q = 0$，则 VARMA$(p, q)$ 模型简化为 VAR$(p)$ 模型

    $$\mathbf{X}_t = \boldsymbol{\nu} + \mathbf{\Phi}_1 \mathbf{X}_{t-1} + \cdots + \mathbf{\Phi}_p \mathbf{X}_{t-p} + \boldsymbol{\varepsilon}_t, \quad \text{即 } \mathbf{\Phi}(B)\mathbf{X}_t = \boldsymbol{\nu} + \boldsymbol{\varepsilon}_t.$$

    这是 VARMA 模型的一个极其有用的子类，也称为 VARMA 模型 (7.7) 的 VAR 部分。

-   如果 $p = 0$, $q > 0$，则 VARMA$(p, q)$ 模型简化为 VMA$(q)$ 模型

    $$\mathbf{X}_t = \boldsymbol{\nu} + \boldsymbol{\varepsilon}_t + \mathbf{\Theta}_1 \boldsymbol{\varepsilon}_{t-1} + \cdots + \mathbf{\Theta}_q \boldsymbol{\varepsilon}_{t-q}, \quad \text{即 } \mathbf{X}_t = \boldsymbol{\nu} + \mathbf{\Theta}(B)\boldsymbol{\varepsilon}_t.$$

    它也被称为 VARMA 模型 (7.7) 的 VMA 部分。

现在我们给出一个 VAR 模型（过程）的例子，然后用 Python 绘制其时间序列图和理论相关函数图。

### 7.2.2 性质

首先，我们将可逆性和因果性这两个概念推广到多元时间序列。

定义 7.6 假设 $\varepsilon_t \sim \text{WN}(\mathbf{0}, \Sigma)$。(1) 如果存在元素绝对可和的矩阵 $\Pi_h$，使得对于所有 $t$，有

$$\varepsilon_t = \Pi_0 \mathbf{X}_1 + \Pi_1 \mathbf{X}_{t-1} + \Pi_2 \mathbf{X}_{t-2} + \cdots = \sum_{h=0}^{\infty} \Pi_h \mathbf{X}_{t-h},$$

则称向量时间序列 $\mathbf{X}_t$ 是可逆的。此时，我们称向量时间序列 $\mathbf{X}_t$ 具有 VAR($\infty$) 表示。(2) 如果存在元素绝对可和的矩阵 $\Psi_h$，使得对于所有 $t$，有

$$\mathbf{X}_t = \Psi_0 \varepsilon_t + \Psi_1 \varepsilon_{t-1} + \Psi_2 \varepsilon_{t-2} + \cdots = \sum_{h=0}^{\infty} \Psi_h \varepsilon_{t-h},$$

则称向量时间序列 $\mathbf{X}_t$ 是因果的。此时，我们称向量时间序列 $\mathbf{X}_t$ 具有 VMA($\infty$) 表示。

以下是对定义 7.6 的说明：

- 对于一个 $K \times K$ 矩阵序列 $\mathbf{A}_h = [a_{ij}(h)]$，如果对于 $1 \le i, j \le K$，有 $\sum_{h=1}^{\infty} |a_{ij}(h)| < \infty$，则我们称其具有绝对可和的元素。
- 因果向量时间序列显然是平稳的。
- 在一些文献中，例如 Lütkepohl (2005)，术语“因果(causality)”被替换为“稳定(stability)”，这可能是为了避免将“因果性”与“格兰杰因果性”混淆。
- 与单变量情况类似，多元序列的模型通常要求既是因果的又是可逆的。

不失一般性，在以下两个定理中，我们假设 VARMA 过程 $\{\mathbf{X}_t\}$ 具有零均值向量。否则，我们可以考虑 $\{\mathbf{X}_t - \mu\}$。这两个定理的证明可以在例如 Brockwell 和 Davis (1991) 等文献中找到。

定理 7.1（多元可逆性定理）(1) VARMA($p, q$) 过程（模型）(7.7) 是可逆的，当且仅当其 VMA 矩阵多项式的行列式 $\det \Theta(z) = |I_K + \Theta_1 z + \cdots + \Theta_q z^q| \ne 0$ 对于所有满足 $|z| \le 1$ 的 $z \in \mathcal{C}$（复数域）成立。(2) VARMA($p, q$) 过程 (7.7) 是可逆的，当且仅当其 VMA 部分是可逆的。(3) VAR($p$) 过程总是可逆的。(4) 如果 VARMA($p, q$) 过程 (7.7) 是可逆的，那么其 VAR($\infty$) 表示的系数矩阵可以通过以下方程递归计算：

$$\Pi_h = -\Phi_h - \sum_{k=1}^{\infty} \Theta_k \Pi_{h-k}, \quad h = 0, 1, \cdots$$

其中 $\Phi_0 = -\mathbf{I}$，对于 $h > p$，$\Phi_h = \mathbf{0}$；对于 $h > q$，$\Theta_h = \mathbf{0}$；对于 $h < 0$，$\Pi_h = \mathbf{0}$。

**定理 7.2（多元因果性定理）** (1) VARMA($p, q$) 过程（模型）(7.7) 是因果的，当且仅当其 VAR 矩阵多项式的行列式 $\det \Phi(z) = |I_K - \Phi_1 z - \cdots - \Phi_p z^p| \ne 0$ 对于所有满足 $|z| \le 1$ 的 $z \in \mathcal{C}$（复数域）成立。(2) VARMA($p, q$) 过程 (7.7) 是因果的，当且仅当其 VAR 部分是因果的。(3) VMA($q$) 过程总是因果的。(4) 如果 VARMA($p, q$) 过程 (7.7) 是因果的，那么其 VMA($\infty$) 表示的系数矩阵可以通过以下方程递归计算：

$$\Psi_h = \Theta_h + \sum_{k=1}^{\infty} \Phi_k \Psi_{h-k}, \quad h = 0, 1, \cdots$$

其中 $\Theta_0 = \mathbf{I}$，对于 $h > q$，$\Theta_h = \mathbf{0}$；对于 $h > p$，$\Phi_h = \mathbf{0}$；对于 $h < 0$，$\Psi_h = \mathbf{0}$。

请注意：(1) 在这两个定理中，我们没有使用“$\det \Theta(z)$ 的所有根（零点）的模大于 1 或位于单位圆外”和“$\det \Phi(z)$ 的所有根（零点）的模大于 1 或位于单位圆外”的表述，因为 $\det \Theta(z)$ 可能对所有 $z \in \mathcal{C}$ 都是非零常数，$\det \Phi(z)$ 也可能如此。参见示例 7.6。(2) 对于一个因果 VAR($p$) 过程，其 VMA($\infty$) 表示的系数矩阵简化为

$$\Psi_0 = \mathbf{I}_K, \quad \Psi_h = \sum_{k=1}^{\min(h,p)} \Phi_k \Psi_{h-k}, \quad \text{对于 } h = 1, 2, \cdots \tag{7.8}$$

示例 7.5（示例 7.4 续）执行以下 Python 代码，我们可以确定一个 VAR 模型是否是因果的（稳定的）。现在结果 "True" 说明示例 7.4 中的 VAR(2) 模型是因果的。此外，其 VMA($\infty$) 表示的系数矩阵估计如下：

$\Psi_1 = [[0.5, 0.2, 0.0], [0.4, 0.3, 0.5], [0.5, 0.2, 0.3]]$, $\Psi_2 = [[0.33, 0.17, 0.10], [0.38, 0.07, 0.30], [0.17, 0.23, 0.09]]$, $\Psi_3 = [[0.245, 0.102, 0.115], [0.156, 0.106, 0.075], [0.091, 0.089, 0.112]]$, $\cdots$。

```python
>>> varProcess.is_stable()
True
>>> varProcess.ma_rep(maxn=3)
array([[[1. , 0. , 0. ],
        [0. , 1. , 0. ],
        [0. , 0. , 1. ]],

       [[0.5 , 0.2 , 0. ],
        [0.4 , 0.3 , 0.5 ],
        [0.5 , 0.2 , 0.3 ]],

       [[0.33 , 0.17 , 0.1 ],
        [0.38 , 0.07 , 0.3 ],
        [0.17 , 0.23 , 0.09 ]],

       [[0.245, 0.102, 0.115],
        [0.156, 0.106, 0.075],
        [0.091, 0.089, 0.112]]])
```

示例 7.6（可识别性问题）考虑以下 VARMA(1, 1) 模型

$$\mathbf{X}_t = \mathbf{\Phi}_1 \mathbf{X}_{t-1} + \boldsymbol{\varepsilon}_t + \mathbf{\Theta}_1 \boldsymbol{\varepsilon}_{t-1} \tag{7.9}$$

其中

$$\mathbf{\Phi}_1 = \begin{bmatrix} 0 & a+b \\ 0 & 0 \end{bmatrix}, \quad \mathbf{\Theta}_1 = \begin{bmatrix} 0 & -b \\ 0 & 0 \end{bmatrix}$$

且 $a, b$ 是任意给定的实数。

首先，一个有趣的小发现是，对于所有 $z \in \mathbb{C}$，有 $\det(\mathbf{I} - \mathbf{\Phi}_1 z) \equiv 1 \equiv \det(\mathbf{I} + \mathbf{\Theta}_1 z)$。其次，容易证明对于任意实数 $a, b$，该 VARMA(1,1) 模型既是因果的又是可逆的，这留给读者作为练习。第三，对于任意给定的 $b$，由于 $(\mathbf{I} - \mathbf{\Phi}_1 B)^{-1} = (\mathbf{I} + \mathbf{\Phi}_1 B)$，那么 (7.9) 的 VMA 表示为

$$\begin{aligned} \mathbf{X}_t &= (\mathbf{I} - \mathbf{\Phi}_1 B)^{-1} (\mathbf{I} + \mathbf{\Theta}_1 B) \boldsymbol{\varepsilon}_t \\ &= (\mathbf{I} + \mathbf{\Phi}_1 B) (\mathbf{I} + \mathbf{\Theta}_1 B) \boldsymbol{\varepsilon}_t \\ &= \boldsymbol{\varepsilon}_t + \mathbf{\Psi}_1 \boldsymbol{\varepsilon}_{t-1} \end{aligned}$$

其中

$$\mathbf{\Psi}_1 = \begin{bmatrix} 0 & a \\ 0 & 0 \end{bmatrix}.$$

也就是说，这个 VMA 表示对应于无限多个因果且可逆的 VARMA(1,1) 模型。因此，我们并不总是能够通过来自给定 VMA 表示的样本数据集唯一地识别一个 VARMA 模型。需要施加进一步的限制。更多关于这些问题的细节可以在 Tsay (2014)、Lütkepohl (2005) 等文献中找到。

在多元时间序列分析中，另一个主要困难是高维问题（称为维数灾难）。例如，考虑一个具有零常数向量的十维 VARMA(5, 5) 模型。维度仅为十，并不算大。然而，其系数的数量是 $10^2(5 + 5) = 1000$。有时，时间序列样本的长度可能远短于模型参数的长度（数量）。传统的时间序列方法并非为处理这类高维变量而设计。即使以当今计算机的算力和速度，仍有许多棘手的问题尚未解决。参见例如 Wei (2019)。

## 7.3 VAR 模型构建与分析

在上一节中，我们看到在没有更多限制条件的情况下，仅凭样本数据集并不总能唯一地识别一个 VARMA 模型。幸运的是，在 VAR 模型类别中，唯一地识别一个 VAR 模型是没有问题的。此外，由于其更易于解释，VAR 模型在实践中经常被使用。因此，我们重点关注 VAR 模型的构建。

### 7.3.1 VARMA 过程的 VAR(1) 表示

任何 VARMA 过程都可以用一个 VAR(1) 模型来表示。这里我们给出一个例子，对于一般情况，可参见例如 Lütkepohl (2005, p 426)。假设 $\mathbf{X}_t$ 是一个 $K$ 维的 VARMA(1,1) 过程

$$\mathbf{X}_t = \mathbf{\Phi}_1 \mathbf{X}_{t-1} + \boldsymbol{\varepsilon}_t + \mathbf{\Theta}_1 \boldsymbol{\varepsilon}_{t-1}. \tag{7.10}$$

令

$$\mathbf{Y}_t = \begin{bmatrix} \mathbf{X}_t \\ \boldsymbol{\varepsilon}_t \end{bmatrix}, \quad \mathbf{A} = \begin{bmatrix} \mathbf{\Phi}_1 & \mathbf{\Theta}_1 \\ \mathbf{0} & \mathbf{0} \end{bmatrix}, \quad \mathbf{U}_t = \begin{bmatrix} \boldsymbol{\varepsilon}_t \\ \boldsymbol{\varepsilon}_t \end{bmatrix}.$$

那么很容易证明

$$\mathbf{Y}_t = \mathbf{A} \mathbf{Y}_{t-1} + \mathbf{U}_t. \tag{7.11}$$

而且，

$$\det(\mathbf{I}_{2K} - \mathbf{A}z) = \left| \begin{bmatrix} \mathbf{I}_K & \mathbf{0} \\ \mathbf{0} & \mathbf{I}_K \end{bmatrix} - \begin{bmatrix} \mathbf{\Phi}_1 & \mathbf{\Theta}_1 \\ \mathbf{0} & \mathbf{0} \end{bmatrix} z \right| = \left| \begin{bmatrix} \mathbf{I}_K - \mathbf{\Phi}_1 z & -\mathbf{\Theta}_1 z \\ \mathbf{0} & \mathbf{I}_K \end{bmatrix} \right| = \det(\mathbf{I}_K - \mathbf{\Phi}_1 z).$$

这说明 VAR(1) 模型 (7.11) 是因果的，当且仅当 VARMA(1, 1) 模型 (7.10) 是因果的。(7.11) 是 (7.10) 的一个 VAR(1) 表示。

### 7.3.2 VAR 模型构建步骤

原则上，VAR 模型的构建过程类似于单变量情况。现在我们感兴趣的是将以下 $K$ 维 VAR($p$) 模型

$$\mathbf{X}_t = \boldsymbol{\nu} + \mathbf{\Phi}_1 \mathbf{X}_{t-1} + \cdots + \mathbf{\Phi}_p \mathbf{X}_{t-p} + \boldsymbol{\varepsilon}_t, \quad \boldsymbol{\varepsilon}_t \sim \text{WN}(\mathbf{0}, \mathbf{\Sigma}) \tag{7.12}$$

拟合到给定的长度（大小）为 $T$ 的 $K$ 维多元时间序列数据上。那么我们应该采取以下步骤。

首先，通过绘制所有分量序列的时间图、相关函数等来检查序列数据是否平稳。对于非平稳数据或非平稳分量数据（有时某些分量是平稳的，而其他则不是），对数据或分量数据进行变换（例如，取对数）和/或差分，使其平稳。

其次，识别模型。即，为 VAR 模型选择阶数 $p$。我们继续使用信息准则 AIC、BIC 和 HQIC 来帮助确定阶数 $p$。在 VAR 建模的情况下，它们的形式分别为

$$\text{AIC}(p) = \ln[\det \tilde{\Sigma}(p)] + \frac{2}{T} pK^2, \quad \text{BIC}(p) = \ln[\det \tilde{\Sigma}(p)] + \frac{\ln(T)}{T} pK^2$$

和

$$\text{HQIC}(p) = \ln[\det \tilde{\Sigma}(p)] + \frac{2 \ln[\ln(T)]}{T} pK^2$$

其中 $\tilde{\Sigma}(p)$ 是 $\Sigma$ 的一个估计量。此外，我们在选择阶数 $p$ 时也引入了 FPE 准则。Akaike (1969) 提出了一个称为最终预测误差 (FPE) 的准则来选择阶数 $p$。FPE 找到使近似均方一步预测误差最小化的 VAR 模型的阶数 $p$。它可以推导为

$$\text{FPE}(p) = \left( \frac{T + Kp + 1}{T - Kp - 1} \right)^K \det \tilde{\Sigma}(p).$$

如果 $\hat{p}$ 使 FPE($p$) 最小化，那么我们选择 $\hat{p}$ 作为 VAR 模型的阶数。Lütkepohl (2005) 也比较了这些阶数选择准则。更多细节，可参见 Akaike (1969) 和 Lütkepohl (2005) 等。请注意，不同的准则可能为同一个向量时间序列选择不同的阶数，我们有时不得不为同一个时间序列尝试几个模型。

第三，估计 VAR($p$) 模型的参数。它们可以通过 LS 或 ML 或贝叶斯方法进行估计。关于参数的 LS 或 ML 或贝叶斯估计量的性质和大样本性质，可参见例如 Lütkepohl (2005) 和 Tsay (2014)。

第四，诊断估计模型以确定其是否充分。为了完成这一步，我们需要分析残差序列，有时还需要检验估计量的显著性。此时请注意，对于第 7.1.4 节中的 portmanteau 检验，渐近卡方分布的自由度被调整为 $K^2(m - p)$。注意 $K^2 p$ 实际上是模型 (7.12) 中 $\Phi_1, \cdots, \Phi_p$ 的估计参数数量。自然地，如果得到的模型是合适的，那么我们可以用它来进行预测。

第五，精炼拟合模型。如果维度 $K$ 适中或较大，向量时间序列模型可能包含许多参数。在实践中，我们经常发现某些参数的估计在统计上不显著，但它们却对拟合模型的充分性有影响。因此，通过移除一些不显著的参数来精炼模型是有利的。遗憾的是，不存在简化估计模型的最优方法。原则上，我们首先删除最不显著的参数（例如，$p$ 值大于 0.5），然后重新估计模型，并检查重新估计模型的适当性。参见第 7.4 节中的示例。

### 7.3.3 格兰杰因果关系

为了便于理解，我们考虑二维 VAR(1) 模型

$$\mathbf{X}_t = \boldsymbol{\nu} + \boldsymbol{\Phi}_1 \mathbf{X}_{t-1} + \boldsymbol{\varepsilon}_t, \quad \boldsymbol{\varepsilon}_t \sim \text{WN}(\mathbf{0}, \boldsymbol{\Sigma})$$

其中

$$\mathbf{X}_t = \begin{bmatrix} X_{t1} \\ X_{t2} \end{bmatrix}, \quad \boldsymbol{\nu} = \begin{bmatrix} \nu_1 \\ \nu_2 \end{bmatrix}, \quad \boldsymbol{\Phi}_1 = \begin{bmatrix} \varphi_{11}(1) & \varphi_{12}(1) \\ \varphi_{21}(1) & \varphi_{22}(1) \end{bmatrix}, \quad \boldsymbol{\varepsilon}_t = \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix}.$$

该模型可以明确地重写为

$$\begin{cases} X_{t1} = \nu_1 + \varphi_{11}(1)X_{t-1,1} + \varphi_{12}(1)X_{t-1,2} + \varepsilon_{t1} \\ X_{t2} = \nu_2 + \varphi_{21}(1)X_{t-1,1} + \varphi_{22}(1)X_{t-1,2} + \varepsilon_{t2}. \end{cases}$$

如果 $\boldsymbol{\Phi}_1$ 的所有非对角线元素都为 0，即 $\varphi_{12}(1) = \varphi_{21}(1) = 0$，那么 $X_{t1}$ 和 $X_{t2}$ 不相关。在这种情况下，我们说这两个分量序列是*解耦的*。如果 $\varphi_{12}(1) = 0$ 但 $\varphi_{21}(1) \neq 0$，那么我们有一个单向关系，其中 $X_{t1}$ 作为输入变量，$X_{t2}$ 作为输出变量。在计量经济学文献中，该模型意味着两个序列之间存在*格兰杰因果关系*，其中 $X_{t1}$ 导致 $X_{t2}$，但不被 $X_{t2}$ 所导致。格兰杰因果关系的正式定义和更多细节可以在 Granger (1969) 和 Lütkepohl (2005) 等文献中找到。请注意，如果 $\boldsymbol{\Sigma}$ 不是对角矩阵，那么 $X_{t1}$ 和 $X_{t2}$ 是同期（或瞬时）相关的。此时，我们说 $X_{t1}$ 和 $X_{t2}$ 具有同期（或瞬时）格兰杰因果关系。Python 包 `statsmodels` 的 `statsmodels.tsa.vector_ar` 模块中的 `test_causality` 函数用于检验关于指定变量不存在格兰杰因果关系的原假设是否可以被拒绝。

### 7.3.4 脉冲响应分析

在上一小节中，我们简要讨论了多元时间序列系统中变量之间的格兰杰因果关系。我们也可以从另一个角度考虑变量之间的关系。在实践中，尤其是在计量经济学中，我们经常想知道一个变量的变化对另一个变量的影响。换句话说，我们将研究系统中一个变量对另一个变量*脉冲*的*响应*。这类研究被称为*脉冲响应分析*，有时也称为*乘数分析*。不失一般性，假设一个 $K$ 维因果 $VAR(p)$ 过程如下：

$$\mathbf{X}_t = \mathbf{\Phi}_1 \mathbf{X}_{t-1} + \mathbf{\Phi}_2 \mathbf{X}_{t-2} + \cdots + \mathbf{\Phi}_p \mathbf{X}_{t-p} + \boldsymbol{\varepsilon}_t, \quad \boldsymbol{\varepsilon}_t \sim \text{WN}(\mathbf{0}, \mathbf{\Sigma}).$$

为了研究 $X_{t1}$ 中的脉冲（冲击或变化）对 $\mathbf{X}_{t+h}$ ($h > 0$) 的影响，我们可以假设对于 $t < 0$，$\mathbf{X}_t = \mathbf{0}$，并且 $\boldsymbol{\varepsilon}_0 = (1, 0, \cdots, 0)'$，这意味着 $\mathbf{X}_0 = \boldsymbol{\varepsilon}_0$ 且 $X_{01}$ 增加了 1。现在我们可以追踪在 $t = 1, 2, \cdots$ 期间系统发生的情况，前提是不再有进一步的脉冲发生，即对于 $t > 0$，$\boldsymbol{\varepsilon}_t = \mathbf{0}$。使用因果 $VAR(p)$ 模型的 MA 表示，其系数矩阵 $\mathbf{\Psi}_h$ 由 (7.8) 给出，我们得到

$$\mathbf{X}_1 = \mathbf{\Psi}_1 \boldsymbol{\varepsilon}_0 = \begin{bmatrix} \Psi_{11}(1) \\ \Psi_{21}(1) \\ \vdots \\ \Psi_{K1}(1) \end{bmatrix} = \mathbf{\Psi}_{\cdot 1}(1), \quad \mathbf{X}_2 = \mathbf{\Psi}_2 \boldsymbol{\varepsilon}_0 = \begin{bmatrix} \Psi_{11}(2) \\ \Psi_{21}(2) \\ \vdots \\ \Psi_{K1}(2) \end{bmatrix} = \mathbf{\Psi}_{\cdot 1}(2), \quad \cdots$$

其中 $\mathbf{\Psi}_{\cdot 1}(h)$ 是 $\mathbf{\Psi}_h$ 的第一列。类似地，为了研究 $X_{ti}$ 中的单位脉冲对 $\mathbf{X}_{t+h}$ ($h > 0$) 的影响，令 $\boldsymbol{\varepsilon}_0 = \mathbf{e}_i = (0, \cdots, 0, 1, 0 \cdots, 0)'$，其中 $\mathbf{e}_i$ 的第 $i$ 个元素为 1，其余所有元素为零。我们得到

$$\mathbf{X}_0 = \mathbf{e}_i, \quad \mathbf{X}_1 = \mathbf{\Psi}_{\cdot i}(1), \quad \mathbf{X}_2 = \mathbf{\Psi}_{\cdot i}(2), \quad \cdots$$

其中 $\mathbf{\Psi}_{\cdot i}(h)$ 是因果 $VAR(p)$ 模型的 MA 表示的系数矩阵 $\mathbf{\Psi}_h$ 的第 $i$ 列。因此，$\mathbf{\Psi}_h$ 被称为*脉冲响应系数*。有时兴趣集中在一个变量的脉冲在几个或更多时期内的累积效应上。因此，求和

$$\widetilde{\mathbf{\Psi}}(n) = \sum_{h=0}^n \mathbf{\Psi}_h$$

被称为对 $\mathbf{X}_t$ 的单位脉冲在 $n$ 个时期内的*累积（累计）响应*。$\widetilde{\mathbf{\Psi}}(n)$ 的元素被称为*第 n 期暂态乘数*。

所有未来时期的累积响应总和定义为

$$\widetilde{\Psi}(\infty) = \sum_{h=0}^{\infty} \Psi_h$$

并被称为*总乘数*或*长期效应*。不难证明

$$\widetilde{\Psi}(\infty) = (\mathbf{I}_K - \mathbf{\Phi}_1 - \cdots - \mathbf{\Phi}_p)^{-1}.$$

更多细节，例如，可参见 Lütkepohl (2005) 和 Tsay (2014)。

我们可以通过调用 `statsmodels.tsa.vector_ar` 模块中的 `irf` 函数（方法）来实现脉冲响应分析。这些结果可以使用 `plot` 函数进行可视化。默认情况下，会绘制95%置信水平下的渐近标准误。顺便提一下，脉冲响应分析在宏观经济计量分析中经常使用。

## 7.4 示例

*示例 7.7（西德宏观经济数据）* 文件夹 Ptsdata 中的数据集 “EconGermany” 是从1960年第一季度到1982年第四季度的季度、经季节调整的西德固定投资（inv.）、可支配收入（inc.）和消费支出（cons.）。它来自 Lütkepohl (2005)，构成了一个小型的宏观经济系统。其时间序列图如图 7.10 所示，显示出线性增长趋势。因此我们对其取对数，然后对对数进行一阶差分（图 7.11）。观察图 7.11 中的时间序列图和图 7.12 中的相关函数图，我们认为西德经济时间序列对数的一阶差分应该是平稳的，并且可以为该序列建立一个合适的 VAR 模型。我们采取以下步骤。

首先，我们通过 VAR 类使用函数 `select_order( )` 来为 VAR($p$) 模型选择阶数 $p$。遗憾的是，不同的准则选择了不同的阶数。我们最终通过试错法选择了阶数 $p = 2$。

其次，使用 `fit` 和 `summary` 方法，我们得到表格

回归结果摘要，

其中展示了 VAR(2) 模型参数的估计值和其他有用信息。

第三，使用 `is_stable` 方法，我们看到拟合的 VAR(2) 模型是因果的（稳定的）。此外，图 7.13 中模型残差的相关函数图和图 7.14 中模型残差的 portmanteau 检验的 $p$ 值图表明，模型残差可以被视为白噪声。换句话说，估计的模型是合适的，尽管其中一些参数的估计在统计上不显著。我们可以将 VAR(2) 模型写为如下形式：

$$\begin{bmatrix} X_{t1} \\ X_{t2} \\ X_{t3} \end{bmatrix} = \begin{bmatrix} -0.012 \\ 0.016 \\ 0.014 \end{bmatrix} + \begin{bmatrix} -0.299 & 0.379 & 0.666 \\ 0.039 & -0.146 & 0.256 \\ -0.005 & 0.281 & -0.321 \end{bmatrix} \begin{bmatrix} X_{t-1,1} \\ X_{t-1,2} \\ X_{t-1,3} \end{bmatrix} + \begin{bmatrix} -0.139 & 0.182 & 0.668 \\ 0.054 & 0.007 & 0.018 \\ 0.041 & 0.363 & -0.128 \end{bmatrix} \begin{bmatrix} X_{t-2,1} \\ X_{t-2,2} \\ X_{t-2,3} \end{bmatrix} + \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \\ \varepsilon_{t3} \end{bmatrix}$$

其中 $(X_{t1}, X_{t2}, X_{t3})' = (inv., inc., cons.)'$，$(\varepsilon_{t1}, \varepsilon_{t2}, \varepsilon_{t3})' = \varepsilon_t \sim \text{WN}(\mathbf{0}, \mathbf{\Sigma})$，并且

$$\mathbf{\Sigma} = \begin{bmatrix} 0.002004 & 0.000065 & 0.000140 \\ 0.000065 & 0.000125 & 0.000061 \\ 0.000140 & 0.000061 & 0.000098. \end{bmatrix}$$

第四，现在我们可以使用得到的 VAR(2) 模型来预测时间序列的未来值。请注意，我们仅使用从1960年6月30日到1981年12月31日时间窗口的数据来估计模型。我们观察到点预测并不令人满意，然而，95%置信水平下的区间预测是可接受的，因为大多数实际值都落在相应的预测区间内，参见以下 Python 代码及相关结果以及图 7.15。

第五，我们转向进行格兰杰因果检验和脉冲响应分析。例如，原假设（即收入不是消费的格兰杰原因）在5%显著性水平下被拒绝，然而，另一个原假设（即消费不是收入的格兰杰原因）在5%显著性水平下未被拒绝。此外，这两个结果都符合经济学的常识。至于脉冲响应分析，从图 7.16 和 7.17 中，我们观察到一个变量的脉冲对系统中另一个变量的影响在滞后9期左右消失，并且累积响应 $\widetilde{\Psi}(n)$ 在滞后6期收敛。

要重现本示例中的结果，请运行以下 Python 代码。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.api import VAR
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> gEco=pd.read_csv(dtpath + 'EconGermany.dat',
                    header=0,sep='\s+')
# 数据的扩展名是 dat，而不是 csv 或 txt。
# 需要参数 sep='\s+'。
>>> dates=pd.date_range('1960-03', periods=len(gEco), freq='Q')
>>> gEco.index=dates
>>> gEco=gEco[['inv.', 'inc.', 'cons.']]
>>> gEco.plot(); plt.show()
>>> dlge=np.log(gEco).diff(1).dropna()
>>> dlge.plot(); plt.show()
>>> dlge.tail(4)
            inv.        inc.        cons.
1982-03-31 -0.035565  0.007226  0.004484
1982-06-30  0.028310 -0.007989  0.000894
1982-09-30  0.008459  0.003812  0.005795
1982-12-31 -0.001204  0.008714  0.009290
>>> dlgem=dlge['1960-06-30':'1981-12-31']
# 留出最后四个数据用于预测比较
>>> dlgem.tail(4)
            inv.        inc.        cons.
1981-03-31 -0.022553  0.020437  0.011252
1981-06-30  0.031899  0.009475  0.008819
1981-09-30  0.011561  0.013659  0.019223
1981-12-31 -0.047068  0.015385  0.008576
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> multi_ACFfig(dlgem, nlags=10); plt.show()
>>> dlgemMod=VAR(dlgem)
>>> print(dlgemMod.select_order(maxlags=4))
<statsmodels.tsa.vector_ar.var_model.LagOrderResults object.
Selected orders are: AIC -> 2, BIC -> 0, FPE -> 2, HQIC -> 1>
>>> print(dlgemMod.select_order(maxlags=9))
<statsmodels.tsa.vector_ar.var_model.LagOrderResults object.
Selected orders are: AIC -> 1, BIC -> 0, FPE -> 1, HQIC -> 0>
>>> dlgemRes = dlgemMod.fit(maxlags=2, ic=None, trend='c')
# ic=None 因为阶数已经选定。
>>> print(dlgemRes.summary())
Summary of Regression Results
=================================
Model:                 VAR
Method:                OLS
Date:          Tue, 05, May, 2020
Time:                  11:35:35
No. of Equations:    3.00000    BIC:              -24.0674
Nobs:               85.0000    HQIC:             -24.4282
Log likelihood:     707.684    FPE:              1.93219e-11
AIC:               -24.6709    Det (Omega_mle):  1.52386e-11

Results for equation inv.
==============================================================================
                coefficient  std. error    t-stat       prob
------------------------------------------------------------------------------
const           -0.011545    0.014813    -0.779      0.436
L1.inv.         -0.298530    0.117464    -2.541      0.011
L1.inc.          0.379067    0.512410     0.740      0.459
L1.cons.         0.665986    0.581375     1.146      0.252
L2.inv.         -0.138900    0.116888    -1.188      0.235
L2.inc.          0.182435    0.499537     0.365      0.715
L2.cons.         0.668114    0.577267     1.157      0.247
==============================================================================

Results for equation inc.
==============================================================================
                coefficient  std. error    t-stat       prob
------------------------------------------------------------------------------
```

## 7 多元时间序列分析

```
const        0.015567    0.003699    4.208    0.000
L1.inv.      0.039380    0.029335    1.342    0.179
L1.inc.     -0.146334    0.127969   -1.144    0.253
L1.cons.     0.256283    0.145192    1.765    0.078
L2.inv.      0.053811    0.029192    1.843    0.065
L2.inc.      0.007450    0.124754    0.060    0.952
L2.cons.     0.018477    0.144166    0.128    0.898
=============================================================================
cons. 方程的结果
=============================================================================
            系数        标准误      t统计量    概率
------------------------------------------------------------------------------
const        0.014256    0.003273    4.355    0.000
L1.inv.     -0.005134    0.025956   -0.198    0.843
L1.inc.      0.280842    0.113229    2.480    0.013
L1.cons.    -0.321276    0.128468   -2.501    0.012
L2.inv.      0.041347    0.025829    1.601    0.109
L2.inc.      0.363444    0.110384    3.293    0.001
L2.cons.    -0.128282    0.127561   -1.006    0.315
=============================================================================
残差的相关矩阵
            inv.      inc.      cons.
inv.    1.000000  0.130754  0.316526
inc.    0.130754  1.000000  0.554385
cons.   0.316526  0.554385  1.000000
>>> dlgemRes.is_stable()
True
>>> resid=dlgemRes.resid
>>> multi_ACFfig(resid, nlags=10)
>>> plt.show()
>>> from PythonTsa.plot_multi_Q_pvalue import MultiQpvalue_plot
>>> q,p=MultiQpvalue_plot(resid,p=2,q=0,noestimatedcoef=18,nolags=24)
>>> plt.show()
>>> coefMat=dlgemRes.coefs
>>> coefMat
array([[[-0.29852954,  0.37906743,  0.66598562],
        [ 0.03938029, -0.14633432,  0.25628306],
        [-0.00513406,  0.28084152, -0.32127566]],

       [[-0.13889995,  0.18243526,  0.66811412],
        [ 0.05381098,  0.00744979,  0.01847657],
        [ 0.04134668,  0.36344357, -0.12828162]]])
>>> sigma_u=dlgemRes.sigma_u
>>> sigma_u
            inv.      inc.      cons.
inv.    0.002004  0.000065  0.000140
inc.    0.000065  0.000125  0.000061
cons.   0.000140  0.000061  0.000098
>>> dlgem=dlgem.values
# 转换为 'numpy.ndarray' 类
>>> type(dlgem)
<class 'numpy.ndarray'>
# 用于预测时，数据需要属于 'ndarray' 类
>>> fore_interval=dlgemRes.forecast_interval(dlgem, steps=4)
>>> point,lower,upper=dlgemRes.forecast_interval(dlgem,steps=4)
>>> point
array([[0.02777827, 0.01473927, 0.01903946],
       [0.01350363, 0.01712411, 0.01468125],
       [0.01224347, 0.01931209, 0.01834218],
       [0.01539323, 0.01904964, 0.01862259]])
>>> lower
array([[-0.05997249, -0.0071755 , -0.00035114],
       [-0.07852948, -0.00562412, -0.0056024 ],
       [-0.08028986, -0.00372197, -0.00345532],
       [-0.0776575 , -0.0041226 , -0.00329656]])
>>> upper
array([[0.11552903, 0.03665404, 0.03843006],
       [0.10553675, 0.03987234, 0.03496491],
       [0.1047768 , 0.04234616, 0.04013969],
       [0.10844396, 0.04222187, 0.04054173]])
>>> dlgemRes.plot_forecast(steps=4); plt.show()
>>> g1=dlgemRes.test_causality(caused='cons.', causing='inc.',
       kind='f', signif=0.05)
>>> print(g1)
<statsmodels.tsa.vector_ar.hypothesis_test_results.
CausalityTestResults object.
H_0: inc. does not Granger-cause cons.:
reject at 5% significance level.
Test statistic: 7.038, critical value: 3.034>, p-value: 0.001>
>>> g2=dlgemRes.test_causality(caused='inc.', causing='cons.',
       kind='f', signif=0.05)
>>> print(g2)
<statsmodels.tsa.vector_ar.hypothesis_test_results.
CausalityTestResults object.
H_0: cons. does not Granger-cause inc.:
fail to reject at 5% significance level.
Test statistic: 1.718, critical value: 3.034>, p-value: 0.182>
>>> irf=dlgemRes.irf(periods=10)
>>> irf.plot(); plt.show()
>>> irf.plot_cum_effects(); plt.show()
```

示例 7.8（美国宏观经济时间序列）这个美国季度宏观经济数据集构建于 Python 包 statsmodels 中。它来自美国圣路易斯联邦储备银行。我们从数据集中提取变量 realgdp、realcons 和 realinv，构成一个三维向量时间序列（图 7.18）。对序列取对数，然后对对数值进行一阶差分，我们得到新序列 dLdata（图 7.19）。图 7.19 中的时间序列图和图 7.20 中 dLdata 的相关函数图都表明序列 dLdata（myd）应该是平稳的。我们选择 p = 3 作为 VAR(p) 模型的阶数，而备选阶数 p = 1 留给读者作为练习。此外，我们采用 VARMAX 类而不是 VAR 类，因为我们希望细化估计模型，而 VAR 类中似乎没有这样的机制。在 VARMAX 类中，由于使用状态空间方法进行估计，其计算结果被称为状态空间模型结果。

我们发现，在首次估计的 VAR(3) 模型中，有许多参数的估计值在统计上不显著，参见下面的第一个表格“状态空间模型结果”。更重要的是，尽管首次拟合模型的残差序列的相关图类似于白噪声，但其未能通过多重检验，参见图 7.21 和图 7.22。因此，我们继续细化拟合的 VAR(3) 模型。如果参数估计的 $p$ 值大于 0.2，即 $\mathbb{P} > |z| > 0.2$，我们就将其固定为零。但是，通过反复试验，我们取消了表格“realinv 方程的结果”中变量 L1.realinv 和 L2.realcons 的参数（coef）的固定。请注意，我们选择了估计方法：method='bfgs'，因为 VARMAX 类中的其他估计方法不适用于当前的拟合。最终，我们得到了第二次估计的 VAR(3) 模型，参见下面的第二个表格“状态空间模型结果”。此外，我们观察到第二次估计的 VAR(3) 模型残差序列通过了多重检验，其相关函数图看起来像向量白噪声，参见图 7.23 和图 7.24。因此，第二次估计的 VAR(3) 模型是充分且可接受的。此外，第二次估计的 VAR(3) 模型的 AIC = -3878.198、BIC = -3809.039 和 HQIC = -3850.207 分别小于首次估计的 VAR(3) 模型的 AIC = -3856.548、BIC = -3737.989 和 HQIC = -3808.564。也就是说，第二个模型比第一个更合适。现在是时候预测时间序列了。检查图 7.25 中的预测（或拟合）值，我们看到预测总体上是令人满意的。但对于一些实际值的尖峰，拟合值并不那么好。

以下是此示例的 Python 代码和一些结果。

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.api import VAR
>>> from statsmodels.tsa.api import VARMAX
>>> import statsmodels.api as sm
>>> mdata = sm.datasets.macrodata.load_pandas().data
>>> mdata = mdata[['realgdp','realcons','realinv']]
>>> dates=pd.date_range('1959-01', periods=len(mdata), freq='Q')
>>> mdata.index=dates
>>> mdata.plot(); plt.show()
>>> dLdata = np.log(mdata).diff(1).dropna()
# 取对数，差分，然后删除缺失值
>>> fig = plt.figure()
>>> dLdata['realgdp'].plot(ax= fig.add_subplot(311))
>>> plt.title('Differenced log of real GDP')
>>> dLdata['realcons'].plot(ax= fig.add_subplot(312))
>>> plt.title('Differenced log of real consume')
>>> dLdata['realinv'].plot(ax= fig.add_subplot(313))
```

图 7.19 示例 7.8 中美国经济数据对数一阶差分的时间序列图

图 7.20 示例 7.8 中美国经济数据对数差分的相关图

图 7.21 示例 7.8 中首次估计模型的残差相关图

## 7.4 示例

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_255_0.png)

图 7.22 示例 7.8 中首次估计模型残差的 *p* 值（用于组合检验）

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_255_1.png)

图 7.23 示例 7.8 中精炼模型的残差相关图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_256_0.png)

图 7.24 示例 7.8 中精炼模型残差组合检验的 *p* 值图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_256_1.png)

图 7.25 示例 7.8 中美国经济数据的真实值与预测值对比图

```
>>> plt.title('Differenced log of real invest')
>>> plt.show()
>>> dLdata.tail(3)
            realgdp  realcons   realinv
2009-03-31 -0.016612  0.001511 -0.175598
2009-06-30 -0.001851 -0.002196 -0.067561
2009-09-30  0.006862  0.007265  0.020197
>>> myd=dLdata['1959-06-30' : '2008-12-31']
# 留出最后三个数据用于预测比较
>>> myd.tail(4)
          realgdp  realcons  realinv
2008-03-31 -0.001823 -0.001496 -0.019276
2008-06-30  0.003614  0.000150 -0.027435
2008-09-30 -0.006781 -0.008948 -0.017836
2008-12-31 -0.013805 -0.007843 -0.069165
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> multi_ACFfig(myd, nlags=10)
>>> plt.show()
>>> mydmod1=VAR(myd)
>>> print (mydmod1.select_order(maxlags=10))
<statsmodels.tsa.vector_ar.var_model.LagOrderResults object.
Selected orders are: AIC -> 1, BIC -> 1, FPE -> 1, HQIC -> 1>
>>> print (mydmod1.select_order(maxlags=11))
<statsmodels.tsa.vector_ar.var_model.LagOrderResults object.
Selected orders are: AIC -> 3, BIC -> 1, FPE -> 3, HQIC -> 1>
# 此处选择 p=3 用于 VAR(p)。
>>> mydmod=VARMAX(myd, order=(3,0), enforce_stationarity=True)
>>> modfit=mydmod.fit(disp=False)
>>> print (modfit.summary())
```

| | | | | | |
|---|---|---|---|---|---|
| 状态空间模型结果 | | | | | |
| 因变量： | ['realgdp','realcons','realinv'] | 观测数： | 199 | | |
| 模型： | VAR(3) | 对数似然值 | 1964.274 | | |
| | + 截距项 | AIC | -3856.548 | | |
| 日期： | 2020年5月1日，星期五 | BIC | -3737.989 | | |
| 时间： | 21:10:22 | HQIC | -3808.564 | | |
| 样本： | 1959-06-30 | | | | |
| | - 2008-12-31 | | | | |
| 协方差类型： | opg | | | | |
| Ljung-Box (Q)： | 34.74,44.73,40.31 | Jarque-Bera (JB)： | 15.72,0.90,11.03 | | |
| Prob(Q)： | 0.71, 0.28, 0.46 | Prob(JB)： | 0.00, 0.64, 0.00 | | |
| 异方差性 (H)： | 0.25,0.38,0.51 | 偏度： | 0.39, -0.03, -0.37 | | |
| Prob(H) (双侧)： | 0.00,0.00,0.01 | 峰度： | 4.14, 3.32, 3.88 | | |
| realgdp 方程结果 | | | | | |
| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| 截距项 | 0.0016 | 0.001 | 1.191 | 0.234 | -0.001 | 0.004 |
| L1.realgdp | -0.3249 | 0.228 | -1.425 | 0.154 | -0.772 | 0.122 |
| L1.realcons | 0.6898 | 0.162 | 4.271 | 0.000 | 0.373 | 1.006 |
| L1.realinv | 0.0348 | 0.038 | 0.907 | 0.364 | -0.040 | 0.110 |
| L2.realgdp | 0.0033 | 0.234 | 0.014 | 0.989 | -0.455 | 0.461 |
| L2.realcons | 0.2890 | 0.174 | 1.661 | 0.097 | -0.052 | 0.630 |
| L2.realinv | -0.0080 | 0.033 | -0.247 | 0.805 | -0.072 | 0.056 |
| L3.realgdp | -0.1376 | 0.235 | -0.586 | 0.558 | -0.598 | 0.323 |
| L3.realcons | 0.1537 | 0.172 | 0.893 | 0.372 | -0.184 | 0.491 |
| L3.realinv | 0.0076 | 0.037 | 0.205 | 0.837 | -0.065 | 0.081 |

### realcons 方程结果

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| 截距项 | 0.0048 | 0.001 | 3.861 | 0.000 | 0.002 | 0.007 |
| L1.realgdp | -0.1393 | 0.164 | -0.849 | 0.396 | -0.461 | 0.182 |
| L1.realcons | 0.2724 | 0.112 | 2.429 | 0.015 | 0.053 | 0.492 |
| L1.realinv | 0.0249 | 0.027 | 0.912 | 0.362 | -0.029 | 0.079 |
| L2.realgdp | -0.0980 | 0.205 | -0.477 | 0.633 | -0.500 | 0.304 |
| L2.realcons | 0.2136 | 0.164 | 1.300 | 0.194 | -0.108 | 0.536 |
| L2.realinv | 0.0069 | 0.028 | 0.252 | 0.801 | -0.047 | 0.061 |
| L3.realgdp | -0.3604 | 0.193 | -1.869 | 0.062 | -0.738 | 0.018 |
| L3.realcons | 0.4186 | 0.135 | 3.111 | 0.002 | 0.155 | 0.682 |
| L3.realinv | 0.0424 | 0.031 | 1.381 | 0.167 | -0.018 | 0.103 |

### realinv 方程结果

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| 截距项 | -0.0163 | 0.008 | -2.148 | 0.032 | -0.031 | -0.001 |
| L1.realgdp | -2.1033 | 1.133 | -1.856 | 0.063 | -4.324 | 0.118 |
| L1.realcons | 4.4487 | 0.816 | 5.450 | 0.000 | 2.849 | 6.049 |
| L1.realinv | 0.2297 | 0.192 | 1.198 | 0.231 | -0.146 | 0.605 |
| L2.realgdp | 0.0649 | 1.320 | 0.049 | 0.961 | -2.522 | 2.652 |
| L2.realcons | 0.8353 | 0.961 | 0.869 | 0.385 | -1.048 | 2.718 |
| L2.realinv | -0.0336 | 0.173 | -0.194 | 0.846 | -0.373 | 0.306 |
| L3.realgdp | -0.0558 | 1.136 | -0.049 | 0.961 | -2.283 | 2.171 |
| L3.realcons | -0.4920 | 0.938 | -0.524 | 0.600 | -2.330 | 1.346 |
| L3.realinv | -0.0181 | 0.182 | -0.099 | 0.921 | -0.375 | 0.339 |

### 误差协方差矩阵

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| sqrt.var.realgdp | 0.0074 | 0.000 | 16.070 | 0.000 | 0.007 | 0.008 |
| sqrt.cov.realgdp.realcons | 0.0038 | 0.000 | 9.800 | 0.000 | 0.003 | 0.005 |
| sqrt.var.realcons | 0.0050 | 0.000 | 16.969 | 0.000 | 0.004 | 0.006 |
| sqrt.cov.realgdp.realinv | 0.0291 | 0.003 | 10.928 | 0.000 | 0.024 | 0.034 |
| sqrt.cov.realcons.realinv | -0.0152 | 0.002 | -7.900 | 0.000 | -0.019 | -0.011 |
| sqrt.var.realinv | 0.0195 | 0.001 | 14.312 | 0.000 | 0.017 | 0.022 |

警告：
[1] 协方差矩阵使用梯度的外积（复步法）计算。

```
>>> resid=modfit.resid
>>> multi_ACFig(resid, nlags=10)
>>> plt.show()
>>> from PythonTsa.plot_multi_Q_pvalue import MultiQpvalue_plot
>>> qs, pv = MultiQpvalue_plot(resid, p=3, q=0,
noestimatedcoef=27, nlags=24)
>>> plt.show()
```

```
>>> param=mydmod.param_names
>>> mydmodf=VARMAX(myd, order=(3,0), enforce_stationarity=False)
# 当 `enforce_stationarity=True` 时，无法固定单个自回归参数。
# 在这种情况下，必须固定所有自回归参数或不固定任何参数。
>>> with mydmodf.fix_params({param[0]: 0.0, param[5]: 0.0,
param[6]: 0.0, param[8]: 0.0, param[9]: 0.0, param[11]: 0.0,
param[12]: 0.0, param[14]: 0.0, param[15]: 0.0, param[17]: 0.0,
param[24]: 0.0, param[26]: 0.0,param[27]: 0.0, param[28]: 0.0,
param[29]: 0.0}):
        modff = mydmodf.fit(method='bfgs')
```

优化成功终止。
        当前函数值：-9.849744
        迭代次数：44
        函数评估次数：57
        梯度评估次数：57

```
>>> print(modff.summary())
```

状态空间模型结果
==============================================================================
因变量：   ['realgdp','realcons','realinv']   观测数：      199
模型：            VAR(3) + 截距项   对数似然值    1960.099
日期：            2020年5月2日，星期六   AIC               -3878.198
时间：                    05:57:48   BIC               -3809.039
样本：                 1959-06-30   HQIC              -3850.207
                     - 2008-12-31
协方差类型：                  opg
==============================================================================
Ljung-Box(Q)：37.29,46.84,40.92   Jarque-Bera (JB)：16.50,1.15,8.05
Prob(Q)：          0.59,0.21,0.43   Prob(JB)：          0.00,0.56,0.02
异方差性(H)：
                 0.25,0.41,0.54   偏度：              0.43,-0.07,-0.34
Prob(H) (双侧)：
                 0.00,0.00,0.01   峰度：          4.12,3.35,3.72
==============================================================================
realgdp 方程结果
==============================================================================
                 系数    标准误          z      P>|z| [0.025  0.975]
------------------------------------------------------------------------------
截距项 (固定)    0        nan        nan        nan      nan      nan
L1.realgdp      -0.1618      0.069     -2.348      0.019   -0.297   -0.027
L1.realcons       0.5946      0.099      5.987      0.000    0.400    0.789
L1.realinv (固定)    0        nan        nan        nan      nan      nan
L2.realgdp (固定)    0        nan        nan        nan      nan      nan
L2.realcons       0.3274      0.071      4.635      0.000    0.189    0.466
L2.realinv (固定)    0        nan        nan        nan      nan      nan
L3.realgdp (固定)    0        nan        nan        nan      nan      nan
L3.realcons       0.1337      0.059      2.277      0.023    0.019    0.249
L3.realinv (固定)    0        nan        nan        nan      nan      nan
realcons 方程结果
==============================================================================

## 7 多元时间序列分析

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| 截距项 | 0.0038 | 0.001 | 5.191 | 0.000 | 0.002 | 0.005 |
| L1.realgdp (固定) | 0 | nan | nan | nan | nan | nan |
| L1.realcons | 0.2016 | 0.065 | 3.088 | 0.002 | 0.074 | 0.330 |
| L1.realinv (固定) | 0 | nan | nan | nan | nan | nan |
| L2.realgdp (固定) | 0 | nan | nan | nan | nan | nan |
| L2.realcons | 0.1728 | 0.064 | 2.689 | 0.007 | 0.047 | 0.299 |
| L2.realinv (固定) | 0 | nan | nan | nan | nan | nan |
| L3.realgdp | -0.2285 | 0.098 | -2.334 | 0.020 | -0.420 | -0.037 |
| L3.realcons | 0.3338 | 0.088 | 3.801 | 0.000 | 0.162 | 0.506 |
| L3.realinv | 0.0325 | 0.017 | 1.916 | 0.055 | -0.001 | 0.066 |

realinv 方程的结果

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| 截距项 | -0.0231 | 0.004 | -5.963 | 0.000 | -0.031 | -0.016 |
| L1.realgdp | -1.6803 | 0.625 | -2.690 | 0.007 | -2.905 | -0.456 |
| L1.realcons | 4.1178 | 0.553 | 7.448 | 0.000 | 3.034 | 5.201 |
| L1.realinv | 0.1101 | 0.079 | 1.393 | 0.164 | -0.045 | 0.265 |
| L2.realgdp (固定) | 0 | nan | nan | nan | nan | nan |
| L2.realcons | 1.0428 | 0.366 | 2.851 | 0.004 | 0.326 | 1.760 |
| L2.realinv (固定) | 0 | nan | nan | nan | nan | nan |
| L3.realgdp (固定) | 0 | nan | nan | nan | nan | nan |
| L3.realcons (固定) | 0 | nan | nan | nan | nan | nan |
| L3.realinv (固定) | 0 | nan | nan | nan | nan | nan |

误差协方差矩阵

| 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| sqrt.var.realgdp | 0.0076 | 0.000 | 17.988 | 0.000 | 0.007 | 0.008 |
| sqrt.cov.realgdp.realcons | 0.0039 | 0.000 | 10.476 | 0.000 | 0.003 | 0.005 |
| sqrt.var.realcons | 0.0050 | 0.000 | 19.189 | 0.000 | 0.004 | 0.006 |
| sqrt.cov.realgdp.realinv | 0.0296 | 0.003 | 11.829 | 0.000 | 0.025 | 0.035 |
| sqrt.cov.realcons.realinv | -0.0152 | 0.002 | -9.258 | 0.000 | -0.018 | -0.012 |
| sqrt.var.realinv | 0.0197 | 0.001 | 15.735 | 0.000 | 0.017 | 0.022 |

警告：
[1] 协方差矩阵使用梯度的外积（复步长法）计算。

```python
>>> residf = modff.resid
>>> multi_ACFfig(residf, nlags=10)
>>> plt.show()
>>> qs, pv = MultiQpvalue_plot(residf, p=3, q=0,
        noestimatedcoef=13, nlags=24)
>>> plt.show()
>>> fore = modff.predict(end='2009-09-30')
>>> realgdpFitgdp = pd.DataFrame({'realgdp': dLdata['realgdp'],
        'fittedgdp': fore['realgdp']})
>>> realconsFitcons = pd.DataFrame({'realcons': dLdata['realcons'],
        'fittedcons': fore['realcons']})
>>> realinvFitinv = pd.DataFrame({'realinv': dLdata['realinv'],
        'fittedinv': fore['realinv']})
>>> fig = plt.figure()
>>> realgdpFitgdp.plot(style=['-', '--'], ax=fig.add_subplot(311))
>>> realconsFitcons.plot(style=['-', '--'], ax=fig.add_subplot(312))
>>> realinvFitinv.plot(style=['-', '--'], ax=fig.add_subplot(313))
>>> plt.show()
```

在本章中，我们介绍了多元时间序列分析的基本概念和方法，以及如何使用Python对向量时间序列进行分析。我们看到，维度灾难仍然是一个有待解决的难题。近年来，已有多部关于多元时间序列分析的专著出版，例如，Tsay (2014)、Gómez (2016) 和 Wei (2019) 等。Gómez (2016) 是一本关于使用状态空间方法进行多元时间序列分析的著作，而状态空间方法正是下一章的主要主题。此外，Lütkepohl (2005) 已成为多重时间序列分析的经典之作。感兴趣的读者可以参考这些著作以获取更多理论和技术细节。

## 习题

**7.1** 假设 $\varepsilon_t \sim N(\mathbf{0}, \Sigma)$ 是一个五维高斯（正态）白噪声，其中

$$
\Sigma = \begin{bmatrix}
1.0 & 0.6 & 0.2 & 0.1 & 0.3 \\
0.6 & 1.0 & 0.1 & 0.4 & 0.2 \\
0.2 & 0.1 & 1.0 & 0.5 & 0.1 \\
0.1 & 0.4 & 0.5 & 1.0 & 0.2 \\
0.3 & 0.2 & 0.1 & 0.2 & 1.0
\end{bmatrix}
$$

从该白噪声中模拟一个大小为10,000的样本。然后绘制样本自相关函数图、样本相关矩阵扩展迹的 $p$-值图，以及该样本的 Portmanteau 检验的 $p$-值图。最后，解释这些图的特征。（建议：为了加深理解，请不设置随机种子，多次进行此练习！）

**7.2** 证明例7.6中的 VARMA(1,1) 模型对于任意实数 $a$、$b$ 既是因果的又是可逆的，然后求出其 VAR 表示。

**7.3** 给定一个三维 VAR(2) 过程

$$
\mathbf{X}_t = \boldsymbol{v} + \boldsymbol{\Phi}_1 \mathbf{X}_{t-1} + \boldsymbol{\Phi}_2 \mathbf{X}_{t-2} + \boldsymbol{\varepsilon}_t
$$

其中 $\mathbf{X}_t = (X_{t1}, X_{t2}, X_{t3})'$，$\boldsymbol{v} = (2, 1, 0)'$，$\boldsymbol{\varepsilon}_t \sim \text{WN}(\mathbf{0}, \boldsymbol{\Sigma})$，且

$$
\boldsymbol{\Phi}_1 = \begin{bmatrix} 0.7 & 0.1 & 0.0 \\ 0.0 & 0.4 & 0.1 \\ 0.9 & 0.0 & 0.8 \end{bmatrix}, \quad \boldsymbol{\Phi}_2 = \begin{bmatrix} -0.2 & 0.0 & 0.0 \\ 0.0 & 0.1 & 0.1 \\ 0.0 & 0.0 & 0.0 \end{bmatrix}, \quad \boldsymbol{\Sigma} = \begin{bmatrix} 0.26 & 0.03 & 0.0 \\ 0.03 & 0.09 & 0.0 \\ 0.0 & 0.0 & 0.81 \end{bmatrix}.
$$

(1) 证明过程 $\mathbf{X}_t$ 是因果的（稳定的）。
(2) 确定 $\mathbf{X}_t$ 的均值向量。
(3) 将过程 $\mathbf{X}_t$ 重写为 VAR(1) 形式。
(4) 估计其 VMA($\infty$) 表示的系数矩阵。
(5) 对此 VAR(2) 过程进行 Granger 因果检验。
(6) 对此 VAR(2) 过程进行脉冲响应分析。

**7.4** 在例7.8中，通过运行命令 `mydmod.select_order`，我们看到信息准则和 FPE 也为拟合数据集 `myd` 的 VAR($p$) 模型选择了 $p=1$。当然，VAR(1) 比 VAR(3) 更简约。现在将 VAR(1) 拟合到数据集 `myd`，并解释你拟合的模型是否充分。此外，尝试将 VAR(2) 拟合到数据集 `myd`，看看会发生什么。

**7.5** 文件夹 Ptsadata 中的数据集 “dlGDPukcaus1q1980.csv” 包含了英国、加拿大和美国从1980年第一季度到2011年第一季度的季度 GDP 增长率。为该时间序列数据建立一个 VAR 模型，并对模型残差进行诊断检查。如有必要，对估计的模型进行优化。

**7.6** 在例7.3中，我们得出结论，应该考虑为差分序列 `dmça` 建立一个充分的模型。现在对序列 `dmça` 进行建模，诊断拟合的模型，并对其进行优化。

## 第8章 状态空间模型与马尔可夫转换模型

状态空间方法或模型为处理时间序列分析中的广泛问题提供了一种统一且灵活的方法论和技术，也应用于包括人工智能在内的其他领域。本章介绍了状态空间方法的基本原理及其在Python中SARIMAX建模的应用，通过局部水平模型阐述了状态空间模型与ARIMAX模型之间的关系，最后讨论了在计量经济学和其他学科中有用的马尔可夫转换模型。

## 8.1 状态空间模型与表示

状态空间模型或方法由 Kalman (1960) 和 Kalman 与 Bucy (1961) 为控制工程而开发，实际上是一个非常通用的模型，涵盖了整个一类感兴趣的特例。状态空间建模为处理时间序列分析中的广泛问题提供了一种统一的方法。自20世纪70年代以来，已出版了大量关于状态空间建模的专著和教科书。例如，Tsay 和 Chen (2019) 给出了许多状态空间方法在经典和新颖应用中的例子。Gómez (2016) 使用状态空间方法分析多元时间序列。Casals 等人 (2016) 讨论了时间序列状态空间方法的理论和应用。Harvey (1989) 有一个2014年发布的在线版本，侧重于使用状态空间方法进行结构时间序列模型的分析和预测。Durbin 和 Koopman (2012) 是一本关于使用状态空间方法进行时间序列分析的优秀教科书。此外，许多时间序列书籍都包含了这个主题。例如，Shumway 和 Stoffer (2017, 第6章)、Brockwell 和 Davis (2016, 第9章) 以及 Tsay (2010, 第11章) 都有专门的章节来讨论状态空间方法和技术。特别是，关于状态空间方法在应用方面的介绍，

### 8.1.1 状态空间模型

状态空间模型是如何构建的？假设存在一个系统，其中 $\mathbf{X}_t$ 是系统在时间 $t$ 的（未观测到的）状态向量，$\mathbf{Y}_t$ 是时间 $t$ 的观测或测量向量。该系统的一般状态空间模型由两个方程组成：一个描述系统输出（观测值）如何作为不同动态分量的线性组合来实现，另一个描述系统动态特性，即系统随时间的演变。具体来说，我们给出以下定义。

**定义 8.1** 线性状态空间模型的形式为

$$\mathbf{X}_{t+1} = \mathbf{c}_t + \mathbf{F}_t \mathbf{X}_t + \mathbf{D}_t \mathbf{u}_t + \mathbf{R}_t \boldsymbol{\eta}_t, \quad \boldsymbol{\eta}_t \sim \mathrm{N}(\mathbf{0}, \mathbf{Q}_t), \tag{8.1}$$
$$\mathbf{Y}_t = \mathbf{d}_t + \mathbf{Z}_t \mathbf{X}_t + \mathbf{B}_t \mathbf{u}_t + \boldsymbol{\varepsilon}_t, \quad \boldsymbol{\varepsilon}_t \sim \mathrm{N}(\mathbf{0}, \mathbf{H}_t), \tag{8.2}$$

其中 $\mathbf{X}_t$ 是 $m$ 维（未观测到的）状态向量，称为状态变量；$\mathbf{Y}_t$ 是 $k$ 维观测向量，称为内生变量；$\mathbf{u}_t$ 是 $n$ 维输入向量，称为控制变量或外生变量；$\boldsymbol{\eta}_t$ 是 $r$ 维状态误差（扰动或噪声）；$\boldsymbol{\varepsilon}_t$ 是 $k$ 维观测误差（扰动或噪声）。方程 (8.1) 和 (8.2) 分别称为状态方程和观测方程。

关于定义 8.1 的说明：

- 方程 (8.1) 和 (8.2) 有时也分别称为*转移方程*和*测量方程*。
- 状态截距 $\mathbf{c}_t$ 是 $m$ 维向量，系数 $\mathbf{F}_t$、$\mathbf{D}_t$ 和 $\mathbf{R}_t$ 分别是 $m \times m$、$m \times n$ 和 $m \times r$ 矩阵。
- 观测截距 $\mathbf{d}_t$ 是 $k$ 维向量，系数 $\mathbf{Z}_t$ 和 $\mathbf{B}_t$ 分别是 $k \times m$ 和 $k \times n$ 矩阵。
- 状态误差协方差矩阵 $\mathbf{Q}_t$ 和观测误差协方差矩阵 $\mathbf{H}_t$ 分别是 $r \times r$ 和 $k \times k$ 的半正定矩阵。
- 通常假设 $\boldsymbol{\eta}_t$ 和 $\boldsymbol{\varepsilon}_t$ 不相关，即对所有 $s$ 和 $t$，$\mathrm{E}(\boldsymbol{\eta}_s \boldsymbol{\varepsilon}_t') = \mathbf{0}$，但如果需要，两者可以相关。例如，参见 Gómez (2016, 第4章)。
- 初始状态向量 $\mathbf{X}_1$ 假设与所有误差项 $\boldsymbol{\eta}_t$ 和 $\boldsymbol{\varepsilon}_t$ 不相关，且通常 $\mathbf{X}_1 \sim \mathrm{N}(\mathbf{a}_1, \mathbf{P}_1)$。此外，必须首先指定 $\mathbf{X}_1$ 分布的均值 $\mathbf{a}_1$ 和协方差矩阵 $\mathbf{P}_1$，这称为*初始化*。
- 在许多重要的特例中，包括 ARIMA、VARMA 等，参数 $\mathbf{c}_t$、$\mathbf{F}_t$、$\mathbf{D}_t$、$\mathbf{R}_t$、$\mathbf{Q}_t$、$\mathbf{d}_t$、$\mathbf{Z}_t$、$\mathbf{B}_t$ 和 $\mathbf{H}_t$ 都是时不变的，因此时间下标将被省略。在这种情况下，状态空间模型也称为时间齐次的。

*示例 8.1（具有时变系数的 CAPM）* 在金融学中，资本资产定价模型（CAPM）为具有风险收益的资产定价提供了理论框架，并用于确定金融资产的适当必要收益率。现在我们考虑一个具有时变系数的 CAPM，如下所示：

$$R_t = \alpha_t + \beta_t R_{M,t} + \varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, \sigma_\varepsilon^2)$$

其中 $R_t$ 是资产的超额收益，$R_{M,t}$ 是市场的超额收益。此外，它允许时变截距 $\alpha_t$ 和斜率 $\beta_t$ 像随机游走一样演变。换句话说，$\alpha_t$ 和 $\beta_t$ 分别遵循

$$\alpha_t = \alpha_{t-1} + \eta_t, \quad \eta_t \sim \text{iidN}(0, \sigma_\eta^2) \quad \text{and} \quad \beta_t = \beta_{t-1} + \upsilon_t, \quad \upsilon_t \sim \text{iidN}(0, \sigma_\upsilon^2)$$

其中创新项 $\varepsilon_t$、$\eta_t$ 和 $\upsilon_t$ 假设相互不相关。如果我们令状态向量 $\mathbf{X}_t = (\alpha_t, \beta_t)'$，那么我们可以很容易地将 CAPM 重写为状态空间模型

$$\mathbf{X}_{t+1} = \mathbf{X}_t + \boldsymbol{\eta}_t,$$
$$R_t = [1, R_{M,t}]\mathbf{X}_t + \varepsilon_t$$

其中 $\boldsymbol{\eta}_t = (\eta_{t+1}, \upsilon_{t+1})'$。

### 8.1.2 时间序列的状态空间表示

什么是时间序列的状态空间形式或表示？我们给出以下定义。

**定义 8.2** 如果存在一个由方程 (8.1) 和 (8.2) 指定的状态空间模型对应于向量时间序列 $\mathbf{Y}_t$，则称该向量时间序列 $\mathbf{Y}_t$ 具有状态空间形式或表示。

有大量时间序列可以用状态空间形式表示。它们包括前面章节中由 SARIMA 和 VARMAX 模型生成的所有过程。现在让我们看几个例子。

*示例 8.2（MA(1) 模型的状态空间形式）* 给定以下 MA(1) 模型

$$Y_t = \mu + \varepsilon_t + \theta \varepsilon_{t-1},$$

并令 $X_{t+1} = \theta \varepsilon_t$，则我们得到 MA(1) 模型的表示如下：

$$X_{t+1} = 0 \cdot X_t + \theta \varepsilon_t,$$
$$Y_t = \mu + X_t + \varepsilon_t.$$

*示例 8.3（ARMA(1,1) 模型的状态空间形式）* 考虑以下因果且可逆的 ARMA(1,1) 模型

$$Y_t = \varphi_0 + \varphi Y_{t-1} + \varepsilon_t + \theta \varepsilon_{t-1}. \tag{8.3}$$

令状态变量 $X_t = Y_t - \varepsilon_t$。那么我们有

$$X_{t+1} = \varphi_0 + \varphi X_t + (\theta + \varphi)\varepsilon_t, \tag{8.4}$$
$$Y_t = X_t + \varepsilon_t. \tag{8.5}$$

这两个方程构成了 ARMA(1,1) 模型 (8.3) 的状态空间表示，并且与之等价。

请注意，ARMA(1,1) 模型存在其他状态空间表示。事实上，令 $X_t = \varphi X_{t-1} + \varepsilon_t$，即一个 AR(1) 过程，状态向量 $\mathbf{X}_t = (X_{t-1}, X_t)'$。那么我们得到等价模型

$$\begin{bmatrix} X_t \\ X_{t+1} \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 0 & \varphi \end{bmatrix} \begin{bmatrix} X_{t-1} \\ X_t \end{bmatrix} + \begin{bmatrix} 0 \\ \varepsilon_{t+1} \end{bmatrix}, \text{ 即 } \mathbf{X}_{t+1} = \begin{bmatrix} 0 & 1 \\ 0 & \varphi \end{bmatrix} \mathbf{X}_t + \begin{bmatrix} 0 \\ 1 \end{bmatrix} \eta_t,$$

其中 $\eta_t = \varepsilon_{t+1}$。我们说这个方程只是 (8.3) 的状态方程，而观测方程是

$$Y_t = \varphi_0(1 - \varphi)^{-1} + \theta X_{t-1} + X_t = \varphi_0(1 - \varphi)^{-1} + [\theta \ 1] \mathbf{X}_t. \tag{8.6}$$

实际上，此时由于 $X_t = \varphi X_{t-1} + \varepsilon_t$，我们有

$$Y_t - \varphi Y_{t-1} = \varphi_0(1 - \varphi)^{-1} + \theta X_{t-1} + X_t - \varphi[\varphi_0(1 - \varphi)^{-1} + \theta X_{t-2} + X_{t-1}]$$
$$= \varphi_0(1 - \varphi)^{-1}(1 - \varphi) + (\theta - \varphi)X_{t-1} + X_t - \varphi \theta X_{t-2}$$
$$= \varphi_0 + (\theta - \varphi)X_{t-1} + X_t - \theta(X_{t-1} - \varepsilon_{t-1})$$
$$= \varphi_0 + X_t - \varphi X_{t-1} + \theta \varepsilon_{t-1}$$
$$= \varphi_0 + \varepsilon_t + \theta \varepsilon_{t-1}.$$

这意味着方程 (8.3) 成立。因此方程 (8.6) 是 (8.3) 的观测方程。

示例 8.3 说明，单个时间序列可能存在几种状态空间形式。换句话说，状态空间表示不是唯一的。此外，值得注意的是，任何线性状态空间模型都可以反向转换为等效的VARMAX表示。例如，可参见Casals等人（2016，第9章）和Gómez（2016）。

## 8.2 卡尔曼递归

本节为简化起见并突出关键思想，我们不考虑在状态空间模型(8.1)–(8.2)中包含控制变量。即，状态空间模型现在如下所示：

$$\mathbf{X}_{t+1} = \mathbf{c}_t + \mathbf{F}_t \mathbf{X}_t + \mathbf{R}_t \boldsymbol{\eta}_t, \quad \boldsymbol{\eta}_t \sim \mathrm{N}(\mathbf{0}, \mathbf{Q}_t), \qquad (8.7)$$
$$\mathbf{Y}_t = \mathbf{d}_t + \mathbf{Z}_t \mathbf{X}_t + \boldsymbol{\varepsilon}_t, \quad \boldsymbol{\varepsilon}_t \sim \mathrm{N}(\mathbf{0}, \mathbf{H}_t), \qquad (8.8)$$
$$\mathbf{X}_1 \sim \mathrm{N}(\mathbf{a}_1, \mathbf{P}_1), \qquad (8.9)$$

这对于大多数目的而言已经足够。

一旦为观测值$\mathbf{Y}_{1:t} = \{\mathbf{Y}_1, \mathbf{Y}_2, \cdots, \mathbf{Y}_t\}$指定了状态空间模型，我们就可以考虑一系列重要的算法及其应用。这些算法都是递归算法，由于Kalman（1960）和Kalman与Bucy（1961）的开创性论文，通常被称为*卡尔曼递归*。与状态空间模型(8.7)–(8.9)相关的三个基本问题如下：

- *卡尔曼滤波*：给定$\mathbf{Y}_{1:t}$，恢复或估计$\mathbf{X}_t$
- *卡尔曼预测*：给定$\mathbf{Y}_{1:t}$，预测$\mathbf{X}_s$，其中$s > t$
- *卡尔曼平滑*：给定$\mathbf{Y}_{1:t}$，估计$\mathbf{X}_s$，其中$s < t$

为简化起见，我们引入以下符号。令$\mathbf{X}_{h|j} = \mathrm{E}(\mathbf{X}_h|\mathbf{Y}_{1:j})$和$\mathbf{P}_{h|j} = \mathrm{Var}(\mathbf{X}_h|\mathbf{Y}_{1:j}) = \mathrm{E}[(\mathbf{X}_h - \mathbf{X}_{h|j})(\mathbf{X}_h - \mathbf{X}_{h|j})'|\mathbf{Y}_{1:j}]$分别为给定$\mathbf{Y}_{1:j}$条件下$\mathbf{X}_h$的条件均值向量（即估计值）和协方差矩阵，其中我们定义初始值$\mathbf{X}_{1|0} = \mathbf{a}_1$和$\mathbf{P}_{1|0} = \mathbf{P}_1$（当$h = 1, j = 0$时）。注意，如果将$\mathbf{X}_{h|j}$视为给定$\mathbf{Y}_{1:j}$条件下$\mathbf{X}_h$的估计值，那么$\mathbf{P}_{h|j}$就是估计误差的协方差矩阵。此外，令$\boldsymbol{\nu}_h = \mathbf{Y}_h - \mathbf{Z}_h \mathbf{X}_{h|h-1} - \mathbf{d}_h$为$\boldsymbol{\varepsilon}_h$的估计值，$\mathbf{V}_h = \mathbf{Z}_h \mathbf{P}_{h|h-1} \mathbf{Z}_h' + \mathbf{H}_h$为给定$\mathbf{Y}_{1:(h-1)}$条件下$\boldsymbol{\nu}_h$的条件协方差矩阵。以下三个定理给出了一组解决上述三个基本问题的卡尔曼递归算法。

**定理 8.1（卡尔曼滤波）** *卡尔曼滤波具有如下递归算法*

$$\mathbf{X}_{t|t} = \mathbf{X}_{t|t-1} + \mathbf{P}_{t|t-1} \mathbf{Z}_t' \mathbf{V}_t^{-1} \boldsymbol{\nu}_t, \qquad (8.10)$$
$$\mathbf{P}_{t|t} = \mathbf{P}_{t|t-1} - \mathbf{P}_{t|t-1} \mathbf{Z}_t' \mathbf{V}_t^{-1} \mathbf{Z}_t \mathbf{P}_{t|t-1} \qquad (8.11)$$

其中$\mathbf{X}_{t|t}$是滤波估计值，$\mathbf{P}_{t|t}$是相应的误差协方差矩阵。此外，给定$\mathbf{Y}_{1:t}$条件下$\mathbf{X}_t$的条件分布为$N(\mathbf{X}_{t|t}, \mathbf{P}_{t|t})$。

**定理 8.2（卡尔曼预测）** *$\mathbf{X}_{t+1}$的一步超前预测值$\mathbf{X}_{t+1|t}$和误差协方差矩阵$\mathbf{P}_{t+1|t}$由以下递归确定*

$$\mathbf{X}_{t+1|t} = \mathbf{c}_t + \mathbf{F}_t \mathbf{X}_{t|t},$$
$$\mathbf{P}_{t+1|t} = \mathbf{F}_t \mathbf{P}_{t|t} \mathbf{F}_t' + \mathbf{R}_t \mathbf{Q}_t \mathbf{R}_t'.$$

在这种情况下，给定$\mathbf{Y}_{1:t}$条件下$\mathbf{X}_{t+1}$的条件分布为$N(\mathbf{X}_{t+1|t}, \mathbf{P}_{t+1|t})$。

**定理 8.3（卡尔曼平滑）** *对于$s = t, \cdots, 2, 1$，平滑估计值$\mathbf{X}_{s|t}$和误差协方差矩阵$\mathbf{P}_{s|t}$由以下向后递归确定*

$$\mathbf{r}_{s-1} = \mathbf{Z}_s' \mathbf{V}_s^{-1} \boldsymbol{\nu}_s + \mathbf{L}_s' \mathbf{r}_s \quad \text{其中 } \mathbf{r}_t = \mathbf{0},$$
$$\mathbf{X}_{s|t} = \mathbf{X}_{s|s-1} + \mathbf{P}_{s|s-1} \mathbf{r}_{s-1},$$
$$\mathbf{M}_{s-1} = \mathbf{Z}_s' \mathbf{V}_s^{-1} \mathbf{Z}_s + \mathbf{L}_s' \mathbf{M}_s \mathbf{L}_s \quad \text{其中 } \mathbf{M}_t = \mathbf{0},$$
$$\mathbf{P}_{s|t} = \mathbf{P}_{s|s-1} - \mathbf{P}_{s|s-1} \mathbf{M}_{s-1} \mathbf{P}_{s|s-1},$$

其中$\mathbf{L}_s = \mathbf{F}_s - \mathbf{K}_s \mathbf{Z}_s$，$\mathbf{K}_s = \mathbf{F}_s \mathbf{P}_{s|s-1} \mathbf{Z}_s' \mathbf{V}_s^{-1}$，称为时间$s$的卡尔曼增益（矩阵）。

注意，将式(8.10)代入式(8.12)，我们得到$\mathbf{X}_{t+1}$的一步超前预测值

$$\mathbf{X}_{t+1|t} = \mathbf{c}_t + \mathbf{F}_t (\mathbf{X}_{t|t-1} + \mathbf{P}_{t|t-1} \mathbf{Z}_t' \mathbf{V}_t^{-1} \boldsymbol{\nu}_t) = \mathbf{c}_t + \mathbf{F}_t \mathbf{X}_{t|t-1} + \mathbf{K}_t \boldsymbol{\nu}_t.$$

从上式可以看出，卡尔曼增益作为一种权重，对预测进行了某种改进。此外，考虑给定$\mathbf{Y}_{1:t}$条件下观测变量$\mathbf{Y}_{t+1}$的一步超前预测，并利用式(8.8)，我们得到

$$\mathbf{Y}_{t+1|t} = \mathrm{E}(\mathbf{Y}_{t+1}|\mathbf{Y}_{1:t}) = \mathbf{d}_{t+1} + \mathbf{Z}_{t+1} \mathbf{X}_{t+1|t},$$

预测误差的协方差矩阵为

$$\begin{aligned} \mathrm{Var}(\mathbf{Y}_{t+1}|\mathbf{Y}_{1:t}) &= \mathrm{E}[(\mathbf{Y}_{t+1} - \mathbf{Y}_{t+1|t})(\mathbf{Y}_{t+1} - \mathbf{Y}_{t+1|t})'|\mathbf{Y}_{1:t}] \\ &= \mathrm{E}[(\mathbf{Z}_{t+1}(\mathbf{X}_{t+1} - \mathbf{X}_{t+1|t}) + \boldsymbol{\epsilon}_{t+1})((\mathbf{X}_{t+1} - \mathbf{X}_{t+1|t})'\mathbf{Z}_{t+1}' + \boldsymbol{\epsilon}_{t+1}')|\mathbf{Y}_{1:t}] \\ &= \mathbf{Z}_{t+1} \mathbf{P}_{t+1|t} \mathbf{Z}_{t+1}' + \mathbf{H}_{t+1} \\ &= \mathbf{V}_{t+1}. \end{aligned}$$

因此，一步超前预测问题得到了完全解决。

这些卡尔曼递归提供了以在线方式计算预测的必要且高效的算法。关于初始化和参数估计问题以及这些定理的证明，可以在Durbin和Koopman（2012）、Tsay（2010，第11章）、Harvey（1989）等文献中找到。接下来，我们将讨论状态空间模型和卡尔曼递归的一些应用。

## 8.3 局部水平模型与SARIMAX模型

### 8.3.1 局部水平模型

在本小节中，我们考虑一个著名的状态空间模型，即*局部水平模型*或*随机游走加噪声模型*。其形式为

$$Y_t = \mu_t + \varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, \sigma_\varepsilon^2), \qquad (8.14)$$
$$\mu_{t+1} = \mu_t + \eta_t, \quad \eta_t \sim \text{iidN}(0, \sigma_\eta^2) \qquad (8.15)$$

其中$\{\varepsilon_t\}$和$\{\eta_t\}$互不相关，且独立于$\mu_1 \sim \text{N}(a_1, p_1)$。在某些文献中，$\mu_t$被称为序列$Y_t$的趋势。显然，如果$\sigma_\eta = 0$，则$Y_t$是平稳的且没有趋势；如果$\sigma_\eta \neq 0$，则$\mu_t$实际上是序列$Y_t$的随机趋势（也是一个随机游走）。此外，如果$\sigma_\varepsilon = 0$，则$Y_t = \mu_t$。当$\sigma_\varepsilon \neq 0$时，我们对序列$Y_t$进行一阶差分，得到

$$(1 - B)Y_t = \eta_{t-1} + \varepsilon_t - \varepsilon_{t-1}.$$

令$\xi_t = \eta_{t-1} + \varepsilon_t - \varepsilon_{t-1}$。显然，$\xi_t$是平稳的，且$\xi_t \sim \text{N}(0, 2\sigma_\varepsilon^2 + \sigma_\eta^2)$。此外，$\xi_t$的自相关系数为

$$\rho_k = \begin{cases} -\sigma_\varepsilon^2 / (2\sigma_\varepsilon^2 + \sigma_\eta^2) \neq 0 & \text{如果 } k = 1, \\ 0 & \text{如果 } k > 1. \end{cases}$$

这说明$\xi_t$服从MA(1)模型（见表3.1），因此局部水平模型(8.14)–(8.15)具有ARIMA(0,1,1)表示

$$(1 - B)Y_t = (1 + \theta B)\omega_t$$

其中$\omega_t$是一个白噪声序列。这种表示可以视为ARIMAX模型的一个特例。这也是将状态空间模型转换为等效ARIMAX模型的一个例子。

令$\sigma_\varepsilon = 2$，$\sigma_\eta = 1$。则可得$\rho_1 = -2^2 / (2 \times 2^2 + 1) = -4/9$。此时，我们可以从$\sigma_\varepsilon = 2$和$\sigma_\eta = 1$的局部水平模型中模拟一个大小为300的样本。其时间序列图如图8.1所示，图中显示

## 8.3 局部水平模型与SARIMAX模型

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_270_0.png)

图 8.1 从局部水平模型（$\sigma_{\varepsilon} = 2$ 且 $\sigma_{\eta} = 1$）模拟的样本的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_270_1.png)

图 8.2 局部水平模型样本差分后的时间序列图

序列的非平稳性。如果我们对样本进行一阶差分，得到差分序列，那么我们可以分别绘制差分序列的时间序列图和自相关函数图，如图8.2和图8.3所示。我们看到，时间序列图显示差分序列具有平稳性，滞后1阶的样本自相关函数值（即样本 $\rho_1$）约为 $-0.4$（几乎与真实值 $-4/9$ 相同）且统计显著，同时，所有其他自相关函数值均不显著。

```python
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.RandomWalk import RandomWalk_with_drift
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> np.random.seed(1379)
>>> rw0= RandomWalk_with_drift(drift=0.0, nsample=300, burnin=10)
>>> wn=np.random.normal(loc=0, scale=2.0, size=300)
>>> y=rw0+wn
>>> y.plot();plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_271_0.png)

图 8.3 局部水平模型样本差分序列的自相关函数图

```python
>>> dy=y.diff().dropna()
>>> dy.plot();plt.show()
>>> acf_pacf_fig(dy, both=False, lag=20)
>>> plt.show()
```

局部水平模型是结构时间序列模型（或不可观测成分模型）的一个简单案例。感兴趣的读者可以参考Durbin和Koopman (2012) 以及Harvey (1989) 等文献。

### 8.3.2 SARIMAX模型

如果我们考虑外部因素对时间序列的影响，那么我们需要引入外生回归变量，即输入变量。SARIMAX模型就是这样一类描述输入变量功能的模型。它们有多种形式，我们在此介绍一种常用的形式如下：

$$\begin{cases} X_t = \beta_t \mathbf{Y}_t + Z_t, & (8.16a) \\ \varphi(B)\Phi(B^s)(1-B)^d(1-B^s)^D Z_t = \theta(B)\Theta(B^s)\varepsilon_t, \varepsilon_t \sim \text{WN}(0, \sigma_\varepsilon^2) & (8.16b) \end{cases}$$

其中 $X_t$ 是所考虑的单变量时间序列，$\mathbf{Y}_t = (Y_{t1}, Y_{t2}, \cdots, Y_{tk})'$ 是输入变量（外生回归变量），$\beta_t = (\beta_{t1}, \beta_{t2}, \cdots, \beta_{tk})$ 是对应于 $\mathbf{Y}_t$ 的系数，$Z_t$ 是回归误差。而方程 (8.16b) 是第5章中介绍的SARIMA$(p, d, q) \times (P, D, Q)_s$ 模型。因此，方程 (8.16a)–(8.16b) 构成了一个具有SARIMA误差的回归模型。注意，在许多情况下，$\beta_t = \beta$ 是时不变的。现在让我们看一个使用Python实现SARIMAX建模的例子。这里使用的Python函数是模块 `statsmodels.tsa.statespace.sarimax` 中的 `SARIMAX()`。

例 8.4 (SARIMAX模型构建) 文件夹Ptsadata中的数据集“USEconomicChange.csv”是一个时间序列，包含从1970年第一季度到2016年第三季度五个美国宏观经济变量的变化（即增长率）。这五个变量分别是消费（cons）、收入（inc）、生产（prod）、储蓄（sav）和失业率（unem）。首先，我们观察这五个变量的相关图，如图8.4所示。结果表明，这五个变量作为一个五维向量序列应该是平稳的。根据经济常识，我们选择消费变量cons作为内生（因）变量，其他所有变量，即inc、prod、sav和unem作为外生回归变量。在函数SARIMAX()中，设置参数 endog = cons 和 exog= {inc, prod,sav, unem}，并通过试错法，我们为ARIMA(p,d,q)模型选择 order = (1,0,1)。同时，所有其他参数均采用默认值。因此，ARMA模型将被写成Harvey状态空间表示形式。关于Harvey表示的更多细节，请参考Durbin和Koopman (2012) 以及Harvey (1989) 等文献。估计的SARIMAX模型显示在以下Python代码的SARIMAX Results表中。我们看到，inc和prod的估计系数为正，而sav和unem的估计系数为负。这在经济学上是可取的。此外，估计的SARIMAX模型残差的自相关函数图和Ljung-Box检验的p值图分别如图8.5和图8.6所示。它们清楚地表明，残差序列可以被视为白噪声，因此估计的模型应该是充分的。然而，当我们绘制估计的SARIMAX模型残差平方的自相关函数图和Ljung-Box检验的p值图（如图8.7和图8.8所示）时，我们意外地发现残差平方序列中存在自相关（ARCH效应）。因此，我们需要继续对估计的SARIMAX模型的残差进行建模。我们对残差拟合一个GARCH模型，并得到了估计的GARCH(1,1)模型，该模型显示在以下Python代码的Zero Mean - GARCH Model Results表中。估计的GARCH(1,1)模型残差和残差平方的Ljung-Box检验的p值图分别如图8.9和图8.10所示。它们表明残差和残差平方都可以被视为白噪声序列，其中不再存在自相关。总之，我们为给定的数据集构建了一个完整且合适的模型如下：

$$\begin{cases} cons_t = 0.253 + 0.731inc_t + 0.051prod_t - 0.046sav_t - 0.169unem_t + Z_t, \\ Z_t + 0.815Z_{t-1} = \eta_t + 0.729\eta_{t-1}, \\ \eta_t = \sigma_t\varepsilon_t, \varepsilon_t \sim iidN(0, 1), \\ \sigma_t^2 = 0.004 + 0.195\eta_{t-1}^2 + 0.776\sigma_{t-1}^2. \end{cases}$$

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> from statsmodels.tsa.statespace.sarimax import SARIMAX
>>> from arch import arch_model
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> uscc=pd.read_csv(dtpath + 'USEconomicChange.csv')
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_273_0.png)

图 8.4 例8.4中美国宏观经济变化时间序列的相关图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_273_1.png)

图 8.5 例8.4中SARIMAX模型残差序列的自相关函数图

```python
>>> dates=pd.date_range('1970/3/31', periods=len(uscc), freq='Q')
>>> uscc.index=dates
>>> uscc=uscc.drop(columns=['Time'])
>>> uscc.rename(columns={'Consumption':'cons', 'Income':'inc', 'Production':'prod','Savings':'sav','Unemployment':'unem'}, inplace=True)
>>> multi_ACFfig(uscc, nlags=12)
>>> plt.show()
>>> X=uscc[['inc','prod','sav','unem']]
>>> Y=uscc['cons']
>>> X=sm.add_constant(X, prepend=False)
>>> sarimaxmod=SARIMAX(endog=Y,exog=X, order=(1,0,1))
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_274_0.png)

图 8.6 例8.4中SARIMAX模型残差的Ljung-Box检验的 *p* 值

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_274_1.png)

图 8.7 例8.4中SARIMAX模型残差平方序列的自相关函数图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_275_0.png)

图 8.8 例8.4中SARIMAX模型残差平方的Ljung-Box检验的 *p* 值

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_275_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_275_2.png)

图 8.9 例8.4中GARCH模型残差的Ljung-Box检验的 *p* 值

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_275_3.png)

```python
>>> sarimaxfit=sarimaxmod.fit(disp=False)
>>> print(sarimaxfit.summary())
                        SARIMAX Results                        
==============================================================
Dep. Variable:                   cons   No. Observations:        187
Model:             SARIMAX(1, 0, 1)   Log Likelihood         -52.873
Date:                Sat, 04 Dec 2021   AIC                     121.746
Time:                        20:15:53   BIC                     147.595
Sample:                    03-31-1970   HQIC                    132.220
                         - 09-30-2016                                             
Covariance Type:                  opg                                             
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_276_0.png)

图 8.10 示例 8.4 中 GARCH 模型平方残差的 Ljung-Box 检验的 *p* 值

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| inc | 0.7313 | 0.033 | 22.148 | 0.000 | 0.667 | 0.796 |
| prod | 0.0506 | 0.027 | 1.898 | 0.058 | -0.002 | 0.103 |
| sav | -0.0460 | 0.002 | -23.691 | 0.000 | -0.050 | -0.042 |
| unem | -0.1690 | 0.128 | -1.322 | 0.186 | -0.420 | 0.082 |
| const | 0.2534 | 0.038 | 6.589 | 0.000 | 0.178 | 0.329 |
| ar.L1 | -0.8148 | 0.218 | -3.743 | 0.000 | -1.242 | -0.388 |
| ma.L1 | 0.7290 | 0.257 | 2.836 | 0.005 | 0.225 | 1.233 |
| sigma2 | 0.1030 | 0.009 | 11.474 | 0.000 | 0.085 | 0.121 |

Ljung-Box (L1) (Q): 0.00 Jarque-Bera (JB): 21.79
Prob(Q): 0.96 Prob(JB): 0.00
异方差性 (H): 0.51 偏度: 0.52
Prob(H) (双侧): 0.01 峰度: 4.32

```
警告:
[1] 协方差矩阵使用梯度的外积（复步法）计算。
>>> sarimaxresid=sarimaxfit.resid
>>> acf_pacf_fig(sarimaxresid, both=False, lag=20)
>>> plt.show()
>>> plot_LB_pvalue(sarimaxresid, noestimatedcoef=2, nolags=20)
>>> plt.show()
# 残差来自模型 (8.16b)，因此 noestimatedcoef=2。
>>> acf_pacf_fig(sarimaxresid**2, both=False, lag=20)
>>> plt.show()
>>> plot_LB_pvalue(sarimaxresid**2, noestimatedcoef=0, nolags=20)
>>> plt.show()
>>> archmod = arch_model(sarimaxresid, mean='Zero').fit(disp='off')
```

```
# mean='Zero' 表示 GARCH 模型中没有均值方程。
>>> print(archmod.summary())
零均值 - GARCH 模型结果
==============================================================================
因变量:                   None   R-squared:                       0.000
均值模型:                 零均值   Adj. R-squared:                  0.005
波动模型:                      GARCH   Log-Likelihood:                -35.8494
分布:                  正态   AIC:                             77.6988
方法:            最大似然   BIC:                             87.3921
                                       观测数:                 187
                                       残差自由度:                     184
                                       模型自由度:                           3
==============================================================================
波动率模型
==============================================================================
                 系数    标准误          t      P>|t|      95.0% 置信区间
------------------------------------------------------------------------------
omega       4.0515e-03  3.711e-03      1.092      0.275 [-3.222e-03,1.133e-02]
alpha[1]        0.1950  7.952e-02      2.453      1.418e-02  [3.917e-02,  0.351]
beta[1]         0.7756  7.608e-02     10.195      2.078e-24  [  0.627,  0.925]
==============================================================================
协方差估计量: 稳健
>>> archresid = archmod.std_resid
>>> plot_LB_pvalue(archresid, noestimatedcoef=0, nolags=20)
>>> plt.show()
>>> plot_LB_pvalue(archresid**2, noestimatedcoef=0, nolags=20)
>>> plt.show()
```

## 8.4 马尔可夫转换模型

马尔可夫转换模型是一类灵活的非线性时间序列模型。自 Hamilton (1989) 发表以来，它在经济和商业周期分析中尤其流行。本节将简要介绍该模型。

### 8.4.1 定义

马尔可夫转换模型在计量经济学和其他学科中被广泛使用。它涉及多个结构，这些结构刻画了时间序列变量在不同机制下的行为，并允许在这些结构之间进行转换。马尔可夫转换模型提供了这样一种转换机制，使其由一个遵循一阶马尔可夫链的不可观测状态变量控制。它有时也被称为（马尔可夫）机制转换模型。Frühwirth-Schnatter (2006) 对该模型进行了详细的贝叶斯分析。Kim 和 Nelson (1999) 详细阐述了一类具有马尔可夫转换的状态空间模型。对于时间序列 $X_t$，一个一般的马尔可夫转换模型形式为

$$X_t = \mu_{S_t} + \mathbf{Y}_t \boldsymbol{\beta}_{S_t} + \varphi_{1, S_t}(X_{t-1} - \mu_{S_{t-1}} - \mathbf{Y}_{t-1} \boldsymbol{\beta}_{S_{t-1}}) + \cdots + \varphi_{p, S_t}(X_{t-p} - \mu_{S_{t-p}} - \mathbf{Y}_{t-p} \boldsymbol{\beta}_{S_{t-p}}) + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2) \quad (8.17)$$

其中 $\mathbf{Y}_t = (Y_{t1}, Y_{t2}, \cdots, Y_{tk})$ 是输入变量（外生回归元），$\boldsymbol{\beta}_{S_t}$ 是相应的回归系数向量，$S_t$ 是表示机制的马尔可夫链。这里，机制被视为马尔可夫链可能处于的状态。假设状态变量 $S_t$ 的所有可能值为 $S = \{1 : K\}$。那么 $S_t$ 满足马尔可夫性质

$$P(S_t = j | S_{t-1} = i, S_{t-2} = s_{t-2}, \cdots, S_1 = s_1) = P(S_t = j | S_{t-1} = i) = p_{ij}$$

其中 $j, i, s_{t-2}, \cdots, s_1 \in S$，$p_{ij}$ 被称为从状态 $i$ 到状态 $j$ 的*一步转移概率*。状态转移由（状态）转移（概率）矩阵 $\mathbf{P} = [p_{ij}]$ 控制。此外，误差 $\varepsilon_t$ 也可写为 $\varepsilon_t = \sigma_{S_t} \eta_t$，其中 $\eta_t \sim \text{WN}(0, 1)$。并且通常假设误差 $\varepsilon_t$ 服从正态分布，即 $\varepsilon_t \sim \text{iidN}(0, \sigma_{S_t}^2)$。

如果方程 (8.17) 中没有外生回归元，则简化为

$$X_t = \mu_{S_t} + \varphi_{1, S_t}(X_{t-1} - \mu_{S_{t-1}}) + \cdots + \varphi_{p, S_t}(X_{t-p} - \mu_{S_{t-p}}) + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2)$$

并被称为*马尔可夫转换自回归模型*。Hamilton (1989) 使用马尔可夫转换自回归模型的一个特例来研究美国 GDP 增长率的商业周期动态。如果方程 (8.17) 中没有自回归项，则简化为

$$X_t = \mu_{S_t} + \mathbf{Y}_t \boldsymbol{\beta}_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2) \quad (8.18)$$

并被称为*马尔可夫转换（动态）回归模型*。此外，在某些应用中，自回归系数没有转换，那么马尔可夫转换模型简化为

$$X_t = \mu_{S_t} + \mathbf{Y}_t \boldsymbol{\beta}_{S_t} + \varphi_1(X_{t-1} - \mu_{S_{t-1}} - \mathbf{Y}_{t-1} \boldsymbol{\beta}_{S_{t-1}}) + \cdots + \varphi_p(X_{t-p} - \mu_{S_{t-p}} - \mathbf{Y}_{t-p} \boldsymbol{\beta}_{S_{t-p}}) + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2). \quad (8.19)$$

自然地，误差 $\varepsilon_t$ 的方差也可能没有转换：$\sigma_{S_t}^2 = \sigma^2$。然而，为了使方程 (8.17) 中的马尔可夫转换模型有意义，在常数项、回归系数、自回归系数和误差方差中，至少有一个必须具有转换机制。此外，请注意方程 (8.17) 的一个重要替代形式是

$$X_t = \varphi_{0, S_t} + \varphi_{1, S_t} X_{t-1} + \cdots + \varphi_{p, S_t} X_{t-p} + \mathbf{Y}_t \boldsymbol{\beta}_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2). \quad (8.20)$$

这是马尔可夫转换模型的另一种形式。有关更多信息，请参见 Tsay 和 Chen (2019)、McCulloch 和 Tsay (1994) 等。

示例 8.5（两状态马尔可夫转换模型）考虑以下自回归阶数为 1 且有一个外生回归元的两状态马尔可夫转换模型：

$$X_t = \mu_{S_t} + Y_t \beta_{S_t} + \varphi_{S_t} (X_{t-1} - \mu_{S_{t-1}} - Y_{t-1} \beta_{S_{t-1}}), \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2).$$

如果两个状态为 $S = \{0, 1\}$，那么模型的状态转移由转移概率驱动

$$P(S_t = 1 | S_{t-1} = 0) = a, \quad P(S_t = 0 | S_{t-1} = 1) = b$$

其中 $0 < a, b < 1$。转移矩阵为

$$\mathbf{P} = \begin{bmatrix} 1-a & a \\ b & 1-b \end{bmatrix}.$$

在这种情况下，我们需要估计参数 $a, b, \mu_0, \mu_1, \beta_0, \beta_1, \varphi_0, \varphi_1, \sigma_0^2$ 和 $\sigma_1^2$ 来构建两状态马尔可夫转换模型。

### 8.4.2 示例

关于马尔可夫转换模型估计问题的理论讨论，读者可以参考 Tsay 和 Chen (2019)、Frühwirth-Schnatter (2006) 以及 Kim 和 Nelson (1999) 等。至于进行马尔可夫转换模型的估计，`statsmodels` 包中有两个 Python 函数（类）可用：`MarkovRegression` 和 `MarkovAutoregression`。函数 `MarkovAutoregression` 用于估计方程 (8.17) 中的模型，`MarkovRegression` 用于估计方程 (8.18) 中的马尔可夫转换回归模型。注意，为了估计方程 (8.20) 中的模型，我们可以将滞后因变量 $X_{t-1}, \dots, X_{t-p}$ 视为外生回归元的一部分，然后使用函数 `MarkovRegression`。接下来，我们给出几个马尔可夫转换模型应用的例子。

示例 8.6（德国 DAX 日指数的对数收益率）文件夹 Ptsadata 中的数据集 “DAXlogret” 是德国 DAX 日指数从 2014 年 10 月 24 日到 2019 年 7 月 19 日的对数收益率序列，记为 `logret`。其时间序列图如图 8.11 所示，明显显示出异方差性。因此，我们尝试为该数据集拟合一个马尔可夫转换自回归模型。我们发现可以选择阶数 $p = 1$。估计的模型显示在以下 Python 代码的 Markov Switching Model Results 表中。两者

## 8.4 马尔可夫转换模型

模型残差的自相关函数图（如图8.12所示）和Ljung-Box检验的p值图（如图8.13所示）表明，所估计的模型是合适的。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> daxlogret=pd.read_csv(dtpath + 'DAXlogret.csv',header=0)
>>> daxlogret.index=pd.DatetimeIndex(daxlogret.Date)
>>> logret=daxlogret.Logret
>>> logret.plot(title='Log returns of Germany DAX daily index')
>>> plt.show()
>>> mod= sm.tsa.MarkovAutoregression(logret, k_regimes=2,
        order=1, switching_variance=True)
>>> modfit=mod.fit()
>>> print(modfit.summary())
```

马尔可夫转换模型结果
==============================
因变量：                Logret   观测值数量：        1190
模型：            MarkovAutoregression   对数似然值        3692.208
日期：            Mon, 20 Dec 2021   AIC                -7368.417
时间：                    16:23:08   BIC                -7327.763
样本：                         0   HQIC               -7353.096
                         - 1190
协方差类型：            approx
状态0参数
==============================
                系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.0008      0.000      2.643      0.008       0.000       0.001
sigma2     5.438e-05   5.55e-06      9.791      0.000   4.35e-05   6.53e-05
ar.L1         -0.0253      0.040     -0.630      0.529      -0.104       0.053
状态1参数
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const         -0.0013      0.001     -1.483      0.138      -0.003       0.000
sigma2         0.0003   3.44e-05      8.724      0.000       0.000       0.000
ar.L1         -0.1172      0.055     -2.125      0.034      -0.225      -0.009
                      状态转换参数
==============================================================================
                 系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
p[0->0]         0.9287      0.022     42.967      0.000       0.886       0.971
p[1->0]         0.1354      0.047      2.869      0.004       0.043       0.228
==============================================================================
警告：
[1] 协方差矩阵使用数值（复步长）微分计算。
>>> modresid=modfit.resid
>>> acf_pacf_fig(modresid, both=False, lag=25); plt.show()
>>> plot_LB_pvalue(modresid, noestimatedcoef=0, nolags=25)
>>> plt.show()
```

示例 8.7（联邦基金利率、产出缺口与通货膨胀率） 在本例中，我们将分析一个内置于Python包statsmodels中的美国经济季度数据集。它包含三个时间序列变量：fedfunds、ogap和inf。其中，fedfunds是联邦基金利率的时间序列，ogap是产出缺口（即GDP缺口）的序列，inf是通货膨胀率的序列。fedfunds和ogap的样本期间为1954年7月1日至2010年10月1日，但inf的样本期间为1955年7月1日至2010年10月1日。这三个变量的时间序列图如图8.14所示。请注意，ogap和inf被视为两个可能对内生变量fedfunds产生影响的外生变量。通过试错法，我们最终选择公式（8.17）中的马尔可夫转换模型，其阶数p=4，状态数为2，误差项ε_t的方差以及回归系数均不进行转换，来拟合该数据集。估计的模型显示在以下Python代码中的“马尔可夫转换模型结果”表中。我们看到，大多数参数的估计值在统计上是显著的，特别是无论状态是0还是1，滞后4阶的自回归系数的估计值。更重要的是，观察模型残差序列的自相关函数图（如图8.15所示）和残差的Ljung-Box检验p值图（如图8.16所示），我们得出结论：该残差序列可以视为白噪声。（顺便提一下，我们曾尝试估计其他几个马尔可夫转换模型，但它们的残差都表现出序列相关性。）因此，我们已经为这三个变量建立了一个充分的马尔可夫转换模型。最后，我们可以绘制高、低联邦基金利率状态的平滑概率图（如图8.17所示），并计算高、低状态的预期持续时间。结果表明，高状态预计将持续约3.6个季度，而低状态预计将持续约38.4个季度。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from statsmodels.tsa.regime_switching.tests.test_markov_regression import fedfunds, ogap, inf
>>> index=pd.date_range('1954-07-01', '2010-10-01', freq='QS')
>>> dta_fedfunds = pd.Series(fedfunds, index=index)
>>> dta_ogap = pd.Series(ogap, index=index)
>>> dta_inf = pd.Series(inf, index=index)
>>> dta_inf.head()
1954-07-01         NaN
1954-10-01         NaN
1955-01-01         NaN
1955-04-01         NaN
1955-07-01   -0.234724
>>> fig = plt.figure()
>>> dta_fedfunds.plot(ax=fig.add_subplot(311))
>>> plt.title("Federal funds rate")
>>> dta_ogap.plot(ax=fig.add_subplot(312))
>>> plt.title("Output gap")
>>> dta_inf.plot(ax=fig.add_subplot(313))
>>> plt.title("Inflation rate")
>>> plt.show()
>>> exog1 = pd.concat((dta_ogap, dta_inf), axis=1).iloc[4:]
>>> mymod_fedfunds = sm.tsa.MarkovAutoregression(
        dta_fedfunds.iloc[4:], k_regimes=2, order=4,
        exog=exog1, switching_ar=False, switching_variance=False)
>>> myres_fedfunds = mymod_fedfunds.fit()
>>> print(myres_fedfunds.summary())
```

马尔可夫转换模型结果
==============================================================================
                  系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.1389      0.335      0.415      0.678      -0.518       0.796
ar.L1          1.1467      0.072     15.930      0.000       1.006       1.288
ar.L2         -0.4909      0.097     -5.079      0.000      -0.680      -0.301
ar.L3          0.4459      0.093      4.813      0.000       0.264       0.627
ar.L4         -0.1438      0.065     -2.218      0.027      -0.271      -0.017
                非转换参数
==============================================================================
                  系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
x1             0.2657      0.042      6.372      0.000       0.184       0.347
x2             1.2091      0.032     38.107      0.000       1.147       1.271
sigma2         0.5332      0.056      9.502      0.000       0.423       0.643
                状态转换参数
==============================================================================
                  系数    标准误          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
p[0->0]        0.7189      0.133      5.400      0.000       0.458       0.980
p[1->0]        0.0261      0.014      1.841      0.066      -0.002       0.054
==============================================================================
警告：
[1] 协方差矩阵使用数值（复步长）微分计算。

```python
>>> myresid=myres_fedfunds.resid
>>> acf_pacf_fig(myresid, both=True, lag=25); plt.show()
>>> plot_LB_pvalue(myresid, noestimatedcoef=0, nolags=25)
>>> plt.show()
>>> fig = plt.figure()
>>> ax1=fig.add_subplot(211)
>>> myres_fedfunds.smoothed_marginal_probabilities[0].plot(ax=ax1)
>>> plt.title('Smoothed probabilities of being in the high federal funds rate regime')
>>> ax2=fig.add_subplot(212)
>>> myres_fedfunds.smoothed_marginal_probabilities[1].plot(ax=ax2)
>>> plt.title('Smoothed probabilities of being in the low federal funds rate regime')
>>> plt.show()
>>> print(myres_fedfunds.expected_durations)
[ 3.55737378 38.37500431]
```

示例 8.8（标普500指数的绝对收益率） 待分析的数据集同样内置于Python包statsmodels中，记为areturns。它是标普500指数的绝对收益率，是一个从2004年5月4日至2014年5月3日的周度时间序列。其时间序列图如图8.18所示，明显表现出异方差性。我们选择阶数为4的马尔可夫转换自回归模型来拟合该数据集。估计的模型显示在以下Python代码中的第一个“马尔可夫转换模型结果”表中。我们观察到，误差项ε_t的方差估计值显著为0.6316

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_287_0.png)

**图 8.18** 示例 8.8 中 S&P 500 绝对收益率的时间序列图

当状态为 0 时，方差较小（small），而当状态为 1 时，方差显著较大（big），为 2.4475。这一结果说明状态切换是必要的。模型残差的 ACF 和 PACF 图（如图 8.19 所示）看起来像白噪声。然而，遗憾的是，模型残差的 Ljung-Box 检验 p 值图（如图 8.20 所示）并不理想。现在我们对时间序列数据 `areturns` 取对数，并为对数绝对收益率建立一个马尔可夫切换自回归模型。估计的模型如下面 Python 代码中的第二个马尔可夫切换模型结果表所示。在这种情况下，模型残差的 ACF 和 PACF 图（如图 8.21 所示）像白噪声，而且模型残差的 Ljung-Box 检验 p 值图（如图 8.22 所示）是理想的（即，所有 p 值均大于或等于 0.05）。因此，第二个估计的模型更可接受。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import statsmodels.api as sm
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from statsmodels.tsa.regime_switching.tests.test_markov_regression import areturns
>>> index=pd.date_range("2004-05-04", "2014-5-03", freq="W")
>>> dta_areturns = pd.Series(areturns, index=index)
>>> dta_areturns.plot(title="Absolute Returns of S&P 500")
>>> plt.show()
>>> myMauto1= sm.tsa.MarkovAutoregression(dta_areturns, k_regimes=2, order=4, switching_variance=True)
>>> myfit1=myMauto1.fit()
>>> print(myfit1.summary())
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_288_0.png)

图 8.19 示例 8.8 中绝对收益率模型残差的 ACF 和 PACF 图

pyTSA_MarkovReturnsSP500

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_288_1.png)

图 8.20 示例 8.8 中 `areturns` 模型残差的 Ljung-Box 检验 p 值

pyTSA_MarkovReturnsSP500

```
Markov Switching Model Results
==============================================================================
Dep. Variable:                  y   No. Observations:                  517
Model:             MarkovAutoregression   Log Likelihood                -740.582
Date:                Mon, 20 Dec 2021   AIC                           1509.164
Time:                        04:01:16   BIC                           1568.636
Sample:             05-09-2004 - 04-27-2014   HQIC                          1532.467
Covariance Type:            approx
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_289_0.png)

图 8.21 示例 8.8 中对数绝对收益率模型残差的 ACF 和 PACF 图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_289_1.png)

图 8.22 示例 8.8 中对数绝对收益率模型残差的 Ljung-Box 检验 p 值

状态 0 参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| const | 1.0694 | 0.062 | 17.153 | 0.000 | 0.947 | 1.192 |
| sigma2 | 0.6316 | 0.062 | 10.133 | 0.000 | 0.509 | 0.754 |
| ar.L1 | 0.0538 | 0.048 | 1.127 | 0.260 | -0.040 | 0.147 |
| ar.L2 | 0.0142 | 0.047 | 0.306 | 0.760 | -0.077 | 0.105 |
| ar.L3 | 0.0564 | 0.055 | 1.026 | 0.305 | -0.051 | 0.164 |
| ar.L4 | 0.1808 | 0.053 | 3.387 | 0.001 | 0.076 | 0.285 |

状态 1 参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| const | 4.4808 | 0.362 | 12.363 | 0.000 | 3.770 | 5.191 |
| sigma2 | 2.4475 | 0.686 | 3.568 | 0.000 | 1.103 | 3.792 |
| ar.L1 | 1.1134 | 0.130 | 8.586 | 0.000 | 0.859 | 1.368 |
| ar.L2 | -0.2053 | 0.170 | -1.209 | 0.227 | -0.538 | 0.128 |
| ar.L3 | -0.3090 | 0.169 | -1.828 | 0.068 | -0.640 | 0.022 |
| ar.L4 | -0.0948 | 0.110 | -0.858 | 0.391 | -0.311 | 0.122 |

状态转移参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| p[0->0] | 0.9461 | 0.017 | 57.150 | 0.000 | 0.914 | 0.979 |
| p[1->0] | 0.7261 | 0.092 | 7.888 | 0.000 | 0.546 | 0.907 |

警告：
[1] 协方差矩阵使用数值（复步）微分计算。

```python
>>> myresid1=myfit1.resid
>>> acf_pacf_fig(myresid1, both=True, lag=25); plt.show()
>>> plot_LB_pvalue(myresid1, noestimatedcoef=0, nolags=25)
>>> plt.show()
>>> Ldta=np.log(dta_areturns)
>>> myMauto= sm.tsa.MarkovAutoregression(Ldta,
    k_regimes=2, order=4, trend='n', switching_variance=True)
>>> myfit=myMauto.fit()
>>> print(myfit.summary())
```

马尔可夫切换模型结果

| Dep. Variable: | y | No. Observations: | 517 |
|---|---|---|---|
| Model: | MarkovAutoregression | Log Likelihood | -774.828 |
| Date: | Tue, 21 Dec 2021 | AIC | 1573.655 |
| Time: | 06:15:31 | BIC | 1624.632 |
| Sample: | 05-09-2004 - 04-27-2014 | HQIC | 1593.630 |
| Covariance Type: | approx | | |

状态 0 参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| sigma2 | 6.3165 | 1.774 | 3.560 | 0.000 | 2.839 | 9.794 |
| ar.L1 | 0.5610 | 0.080 | 6.977 | 0.000 | 0.403 | 0.719 |
| ar.L2 | 0.0465 | 0.154 | 0.301 | 0.763 | -0.256 | 0.349 |
| ar.L3 | 0.0727 | 0.188 | 0.387 | 0.699 | -0.296 | 0.441 |
| ar.L4 | -0.3439 | 0.096 | -3.590 | 0.000 | -0.532 | -0.156 |

状态 1 参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| sigma2 | 0.7327 | 0.062 | 11.830 | 0.000 | 0.611 | 0.854 |
| ar.L1 | 0.0732 | 0.040 | 1.839 | 0.066 | -0.005 | 0.151 |
| ar.L2 | 0.0719 | 0.041 | 1.761 | 0.078 | -0.008 | 0.152 |
| ar.L3 | 0.0718 | 0.038 | 1.886 | 0.059 | -0.003 | 0.146 |
| ar.L4 | 0.1677 | 0.041 | 4.138 | 0.000 | 0.088 | 0.247 |

状态转移参数

| coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|
| p[0->0] | 6.567e-07 | nan | nan | nan | nan | nan |
| p[1->0] | 0.1206 | 0.033 | 3.710 | 0.000 | 0.057 | 0.184 |

警告：
[1] 协方差矩阵使用数值（复步）微分计算。

```python
>>> myresid=myfit.resid
>>> acf_pacf_fig(myresid, both=True, lag=25); plt.show()
>>> plot_LB_pvalue(myresid, noestimatedcoef=0, nolags=25)
>>> plt.show()
```

在本章中，我们讨论了线性状态空间模型及其应用，以及马尔可夫切换模型。它们在各个领域都很有用。当然，这里的处理是入门性的。关于状态空间方法的更多信息，包括非线性和非高斯状态空间模型，请参见，例如，Tsay 和 Chen (2019)；Douc 等人 (2014)；以及 Durbin 和 Koopman (2012)。至于马尔可夫切换模型，读者可以参考 Frühwirth-Schnatter (2006) 和 Kim 与 Nelson (1999) 等。

## 习题

8.1 验证状态空间模型 (8.4) 和 (8.5) 指定了 ARMA(1, 1) 模型 (8.3)，因此前者等价于后者。

8.2 为以下因果 AR(p) 模型找到一个状态空间形式：
$$Y_t = \varphi_1 Y_{t-1} + \cdots + \varphi_p Y_{t-p} + \varepsilon_t.$$

8.3 如果状态空间模型 (8.7)–(8.9) 是时不变的，即参数 $\mathbf{c}_t$, $\mathbf{F}_t$, $\mathbf{R}_t$, $\mathbf{Q}_t$, $\mathbf{d}_t$, $\mathbf{Z}_t$, 和 $\mathbf{H}_t$ 不随时间变化，推导卡尔曼滤波（预测和平滑）公式。

8.4 文件夹 Ptsadata 中的数据集 “realGdpConsInv” 来自美国圣路易斯联邦储备银行。它包含三个经济变量：realgdp、realcons 和 realinv。令 realcons 和 realinv 为外生回归变量。然后将 SARIMAX 模型拟合到该数据集。最后对模型残差进行分析。

8.5 对于示例 8.6 中的变量 logret，令滞后 logret 为外生回归变量。然后使用函数 `MarkovRegression` 将以下马尔可夫切换模型拟合到示例 8.6 的数据集：
$$X_t = \mu_{S_t} + X_{t-1}\beta_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2)$$
最后将你的结果与示例 8.6 的结果进行比较。

8.6 将状态数为 2 的马尔可夫切换模型
$$X_t = \mu_{S_t} + X_{t-1}\beta_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma^2)$$
拟合到示例 8.7 中的时间序列 `fedfunds`，然后对模型残差进行分析。此外，如果误差 $\varepsilon_t$ 的方差具有切换性，情况如何？

8.7 对于示例 8.7 中的三个变量 `fedfunds`、`ogap` 和 `inf`，令滞后 `fedfunds` 作为外生回归变量的一部分，然后使用函数 `MarkovRegression` 构建一个如下所示的马尔可夫切换（自）回归模型：
$$X_t = \mu_{S_t} + (X_{t-1}, Y_t, Z_t)\beta_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma^2)$$
其中状态数为 2，$X_{t-1}$ 是滞后 `fedfunds`，$Y_t$ 是 `ogap`，$Z_t$ 是 `inf`。最后对估计的模型进行诊断检查。它是否合适？

8.8 考虑马尔可夫切换模型
$$X_t = \mu_{S_t} + X_{t-1}\beta_{S_t} + \varepsilon_t, \quad \varepsilon_t \sim \text{WN}(0, \sigma_{S_t}^2).$$
使用 Python 函数 `MarkovRegression` 将该模型拟合到示例 8.8 的数据集。你对结果满意吗？

## 第9章
非平稳性与协整

本章探讨时间序列分析的一些高级主题。我们定义了随机趋势和随机季节性这两个概念，介绍了几种单位根和平稳性检验，并使用Python实现了这些检验。我们还详细阐述了如何模拟标准布朗运动，这在金融及其他学科领域非常有用。最后，我们简要讨论了格兰杰表示定理和向量误差修正模型。

## 9.1 随机趋势与随机季节性

在第2.4节中，我们描述了时间序列中确定性趋势和确定性季节性的特征。此外，在实践中，大量时间序列具有确定性季节性（成分）或确定性趋势（成分），其中一些可能两者兼有。自然，它们都是非平稳的。另一方面，既没有确定性趋势也没有确定性季节性的时间序列不一定是平稳的。随机游走就是一个这样的例子。因此，要检验一个没有确定性趋势和季节性的时间序列是否平稳并不容易。此外，必须注意，对于具有确定性趋势的时间序列，其均值函数是非恒定的。

### 9.1.1 确定性趋势与随机趋势

什么是时间序列中的随机趋势？在回答这个问题之前，让我们先看一个下面的例子。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_294_0.png)

图 9.1 例9.1中过程 $X_t = 0.3 + 0.2t + \eta_t$ 的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_294_1.png)

图 9.2 例9.1中过程 $X_t = 0.3 + 0.2t + \eta_t$ 去趋势后的时间序列图

*例9.1（具有趋势成分的时间序列）* 考虑时间序列 $X_t = \alpha + \beta t + \eta_t$，其中 $\beta \neq 0$ 且 $\eta_t = \eta_{t-1} + \varepsilon_t$，$\varepsilon_t \sim \text{WN}(0, 1)$ 是一个随机游走。当 $\alpha = 0.3$ 且 $\beta = 0.2$ 时，其时间序列图如图9.1所示。显然，该时间序列中存在确定性趋势，因此它是非平稳的。同时，该序列没有季节性。此外，如果我们从时间序列中去除确定性趋势，我们得到序列 $\eta_t$，它是一个随机游走，也是非平稳的，见图9.2。换句话说，该时间序列中有两个成分，它们都使其非平稳。一个成分是我们熟知的，即确定性趋势。另一个是新的，将在下面定义。另外，如果我们对去除确定性趋势后的时间序列 $\eta_t$ 进行差分，那么差分后的序列是白噪声 $\nabla \eta_t = \varepsilon_t$，因此是平稳的，见图9.3和图9.4。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_295_0.png)

图 9.3 例9.1中过程 $\eta_t$ 差分后的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_295_1.png)

图 9.4 例9.1中过程 $\eta_t$ 差分后的ACF图

以下是本例中使用的Python代码。

```python
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.RandomWalk import RandomWalk_with_drift
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> np.random.seed(1373)
>>> rw0= RandomWalk_with_drift(drift=0.0, nsample=250, burnin=10)
# burnin: the number of observation at the beginning of the
# sample to drop. Used to reduce dependence on initial values.
>>> rw0.plot(); plt.show()
>>> t=np.arange(1,len(rw0)+1)
>>> Mydata=0.3+0.2*t+rw0
>>> Mydata.plot(); plt.show()
>>> drw=rw0.diff(1).dropna()
>>> drw.plot(); plt.show()
>>> acf_pacf_fig(drw, both=False, lag=15)
>>> plt.show()
```

例9.1引出了以下关于随机趋势的定义。

**定义 9.1** (1) 如果一个时间序列在去除其确定性成分后仍然是非平稳的，那么只要去除确定性成分后的序列经过普通差分后是平稳的，就称其具有随机（随机）趋势。(2) 如果一个非平稳时间序列没有确定性成分，那么只要其普通差分后的序列是平稳的，就称其具有随机（随机）趋势。

关于定义9.1的说明：

-   具有随机趋势的时间序列应满足两个条件：(1) 它是非平稳的，并且如果它具有确定性成分（确定性趋势和/或季节性），那么去除确定性成分后的序列仍然是非平稳的；(2) 普通差分后的序列是平稳的，这也保证了随机成分是随机趋势，而不是随机季节性。
-   例9.1中的时间序列 $X_t = \alpha + \beta t + \eta_t$ 属于定义9.1的情况(1)，请注意它同时具有确定性趋势和随机趋势。如果我们考虑随机游走 $Y_t = Y_{t-1} + \varepsilon_t$，它显然属于定义9.1的情况(2)。
-   有时很难区分时间序列中的随机趋势和确定性趋势。数据的背景通常有助于区分它们。例如，金融产品的对数价格序列往往具有随机趋势，而宏观经济的年度或季节性调整时间序列通常具有确定性趋势（有时也可能具有随机趋势）。例9.2和习题9.13给出了两个实际例子。

*例9.2（IBM股票收盘价序列中的随机趋势）* 文件夹Ptsadata中的数据集“IBM.csv”是IBM股票从1966年1月到2020年3月的月度价格时间序列。我们现在只考虑收盘价的对数序列。其时间序列图如图9.5所示。该时间图说明了时间序列的非平稳性，并显示了序列方向的不断变化。也就是说，该时间图表明时间序列具有随机趋势。此外，差分后的对数序列（即收益率序列）的时间图如图9.6所示，是平稳序列的典型时间图；图9.7所示的ACF图类似于白噪声；图9.8所示的Ljung-Box检验p值图表明，差分后的对数序列完全可以视为白噪声。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.LjungBoxtest import plot_LB_pvalue
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> IBM=pd.read_csv(dtpath + 'IBM.csv', header=0)
>>> IBM['Date']=pd.to_datetime(IBM['Date'])
>>> IBM.index=IBM['Date']
>>> IBMclose=IBM.Close
>>> LIBMclose=np.log(IBMclose)
>>> LIBMclose.plot()
>>> plt.xticks(rotation=15)
>>> plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_297_0.png)

图 9.5 IBM股票对数收盘价序列的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_297_1.png)

图 9.6 IBM股票差分后对数收盘价序列的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_298_0.png)

图 9.7 IBM股票差分后对数收盘价序列的ACF图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_298_1.png)

图 9.8 IBM股票差分后对数收盘价序列的Ljung-Box检验p值图

```python
>>> dLIBMclose=LIBMclose.diff(1).dropna()
>>> dLIBMclose.plot()
>>> plt.show()
>>> acf_pacf_fig(dLIBMclose, both=False, lag=20)
>>> plt.show()
>>> plot_LB_pvalue(dLIBMclose, noestimatedcoef=0, nolags=30)
>>> plt.show()
```

### 9.1.2 确定性季节性与随机季节性

现在我们转向随机季节性的概念。让我们看一个关于时间序列中季节性的例子。

*例9.3（平稳季节性AR(1)过程与季节性随机游走）* 普通随机游走 $X_t = X_{t-1} + \varepsilon_t$ 是众所周知的。*季节性随机游走* 定义为 $X_t = X_{t-p} + \varepsilon_t$，其中 $p > 1$ 是季节性周期，$\varepsilon_t \sim \text{WN}(0, \sigma^2)$。它们都是非平稳的。在本例中，我们考虑由 $X_t = \varphi X_{t-4} + \varepsilon_t$ 生成的季节性AR(1)过程，其中季节性周期 $p = 4$，即该时间序列可以视为季度序列。此外，如果 $|\varphi| < 1$，则该序列是平稳的SAR(1)$_4$过程；如果 $\varphi = 1$，则该序列是季节性周期为4的季节性随机游走。在 $\varphi = 0.2$、$\varphi = 0.6$、$\varphi = 0.8$ 和 $\varphi = 1$ 的情况下，它们的时间图如图9.9所示，ACF图如图9.10所示，季节性图如图9.11所示。我们观察到，随着 $\varphi$ 趋近于1，它们的平稳性变得越来越弱。更有趣的是，当 $\varphi$ 较小时，每个季节性样本均值几乎相等，每个季节性图几乎具有相同的模式。换句话说，季节性子序列的连接序列仍然是平稳的（见图9.12）。事实上，只要 $|\varphi| < 1$，由于其平稳性，每个时间点的均值都是相同的。相反，当 $\varphi = 1$ 时，即 $X_t$ 是季节性随机游走且非平稳，尽管同一季节内不同时间点的均值相同（因为 $X_t = X_{t-p} + \varepsilon_t$ 意味着对每个时间点 $t$ 有 $\text{E}X_t = \text{E}X_{t-p}$），但不同季节的均值往往不同。其季节性子序列的连接序列也是非平稳的（见图9.13）。此时，$X_t$ 被称为具有如下定义的随机季节性。要重现本例中的图表，请运行以下Python代码。

```python
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> import pandas as pd
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> sar1=np.array([1, 0, 0, 0, -0.2])
>>> sar2=np.array([1, 0, 0, 0, -0.6])
>>> sar3=np.array([1, 0, 0, 0, -0.8])
>>> sar4=np.array([1, 0, 0, 0, -1.0])
>>> np.random.seed(137)
>>> x1= arma_generate_sample(ar=sar1, ma=[1], nsample=200)
>>> x2= arma_generate_sample(ar=sar2, ma=[1], nsample=200)
>>> x3= arma_generate_sample(ar=sar3, ma=[1], nsample=200)
>>> x4= arma_generate_sample(ar=sar4, ma=[1], nsample=200)
>>> x1=pd.Series(x1); x2=pd.Series(x2)
>>> x3=pd.Series(x3); x4=pd.Series(x4)
>>> fig = plt.figure()
>>> x1.plot(marker='.',ax= fig.add_subplot(221))
>>> plt.title('$X_t=0.2X_{t-4}+\epsilon_t$')
>>> x2.plot(marker='.',ax= fig.add_subplot(222))
```

## 9 非平稳性与协整

## 9.1 随机趋势与随机季节性

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_300_0.png)

图 9.9 示例 9.3 中季节性 AR 过程与季节性随机游走的时间序列图

```python
>>> plt.title('$X_t=0.6X_{t-4}+\epsilon_t$')
>>> x3.plot(marker='.',ax= fig.add_subplot(223))
>>> plt.title('$X_t=0.8X_{t-4}+\epsilon_t$')
>>> x4.plot(marker='.',ax= fig.add_subplot(224))
>>> plt.title('$X_t=1.0X_{t-4}+\epsilon_t$')
>>> plt.show()
>>> fig = plt.figure()
>>> ax= fig.add_subplot(221)
>>> acf_pacf_fig(x1,both=False,lag=16)
>>> plt.title('$X_t=0.2X_{t-4}+\epsilon_t$')
>>> ax= fig.add_subplot(222)
>>> acf_pacf_fig(x2,both=False,lag=16)
>>> plt.title('$X_t=0.6X_{t-4}+\epsilon_t$')
>>> ax= fig.add_subplot(223)
>>> acf_pacf_fig(x3,both=False,lag=16)
>>> plt.title('$X_t=0.8X_{t-4}+\epsilon_t$')
>>> ax= fig.add_subplot(224)
>>> acf_pacf_fig(x4,both=False,lag=16)
>>> plt.title('$X_t=1.0X_{t-4}+\epsilon_t$')
>>> plt.show()
>>> from statsmodels.graphics.tsaplots import quarter_plot
>>> speriod=pd.date_range('2001-01', periods=len(x1),freq='Q')
>>> x1.index=speriod
>>> x2.index=speriod
>>> x3.index=speriod
>>> x4.index=speriod
>>> fig = plt.figure()
>>> quarter_plot(x1, ax= fig.add_subplot(221))
>>> plt.title('Seasonal plot for $X_t=0.2X_{t-4}+\epsilon_t$')
>>> quarter_plot(x2, ax= fig.add_subplot(222))
>>> plt.title('Seasonal plot for $X_t=0.6X_{t-4}+\epsilon_t$')
>>> quarter_plot(x3, ax= fig.add_subplot(223))
>>> plt.title('Seasonal plot for $X_t=0.8X_{t-4}+\epsilon_t$')
>>> quarter_plot(x4, ax= fig.add_subplot(224))
>>> plt.title('Seasonal plot for $X_t=1.0X_{t-4}+\epsilon_t$')
>>> plt.show()
>>> y=pd.DataFrame(index=range(0,int(len(x1)/4)),
...                columns=['0','1','2','3'])
>>> for i in range(0,4):
...     for j in range(i, len(x1), 4):
...         y.iat[int(j/4),i]=x1[j]
>>> z=pd.concat([y['0'],y['1'],y['2'],y['3']],ignore_index=True)
>>> fig = plt.figure()
>>> ax= fig.add_subplot(211)
>>> z.plot()
>>> plt.title('The concatenate series of the seasonal subseries
...            for $X_t=0.2X_{t-4}+\epsilon_t$')
>>> ax= fig.add_subplot(212)
>>> acf_pacf_fig(z,both=False,lag=16)
>>> plt.show()
>>> srw=pd.DataFrame(index=range(0,int(len(x1)/4)),
                    columns=['0','1','2','3'])
>>> for i in range(0,4):
        for j in range(i, len(x4), 4):
            srw.iat[int(j/4),i]=x4[j]
>>> csrw=pd.concat([srw['0'],srw['1'],srw['2'],srw['3']],
                   ignore_index=True)
>>> fig = plt.figure()
>>> ax= fig.add_subplot(211)
>>> csrw.plot()
>>> plt.title('The concatenate series of the seasonal subseries
              for $X_t=1.0X_{t-4}+\epsilon_t$')
>>> ax= fig.add_subplot(212)
>>> acf_pacf_fig(csrw,both=False,lag=16)
>>> plt.show()
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_2.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_3.png)

图 9.11 示例 9.3 中季节性 AR 过程与季节性随机游走的季节性图

pyTSA_Seasonality

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_4.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_302_5.png)

图 9.12 示例 9.3 中 $X_t = 0.2X_{t-4} + \varepsilon_t$ 的季节性子序列拼接序列

pyTSA_Seasonality

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_303_0.png)

图 9.13 示例 9.3 中 $X_t = 1.0X_{t-4} + \varepsilon_t$ 的季节性子序列拼接序列

**定义 9.2** (1) 如果一个季节性时间序列在去除其确定性成分后仍然是非平稳的，那么只要去除确定性成分后的序列的季节性差分序列是平稳的，就称其具有随机（随机）季节性。(2) 如果一个非平稳季节性时间序列没有确定性成分，那么只要其季节性差分序列是平稳的，就称其具有随机（随机）季节性。

关于定义 9.2 的说明：

-   具有随机季节性的季节性时间序列应满足两个条件：
    (1) 它是非平稳的，并且如果它具有确定性成分（确定性趋势和/或季节性），那么去除确定性成分后的序列仍然是非平稳的，以及 (2) 季节性差分序列是平稳的，这也保证了随机成分是随机季节性，而不是随机趋势。
-   如果一个季节性序列具有确定性季节性，我们可以采用第 5.3 节介绍的方法（即傅里叶级数）为确定性季节性建立一个合适的谐波季节性回归模型。而残差序列正是去除确定性季节性后的序列。
-   在一些文献中，平稳的季节性时间序列也被视为具有随机季节性，例如，参见 Ghysels 和 Osborn (2001, 第 8 页)，他们认为 $X_t = \varphi X_{t-p} + \varepsilon_t$, $|\varphi| < 1$ 具有随机季节性，其中 $p$ 是季节周期。

*示例 9.4（美国季度未季节性调整 GDP 序列中的确定性与随机季节性）* 文件夹 Ptsadata 中的数据集 “usGDPnotAdjust.csv” 是美国从 1947 年第一季度到 2021 年第三季度的季度未季节性调整 GDP 序列（单位：百万美元）。数据来源于圣路易斯联邦储备银行。首先，我们对序列取对数以降低其量级和波动性，得到对数序列 `lugdap`。其时间序列图如图 9.14 所示。显然它是非平稳的。现在我们尝试使用函数 `seasonal_decompose` 对对数序列进行分解。分解结果如图 9.15 所示。残差序列 `myresid` 就是从对数序列中去除确定性趋势和季节性后的剩余部分。其时间序列图（图 9.15 底部面板）未显示，因为所有数据都紧密围绕在 1 附近。我们单独绘制了如图 9.16 所示的时间序列图。我们观察到，尽管确定性季节性已被去除，残差序列中仍然存在季节性。同时，图 9.17 所示的残差序列的 ACF 图表明它是非平稳的。接下来，我们对残差序列进行季节性差分，得到季节性差分序列 dmyresid。差分后的序列不再有季节性，并且是平稳的，参见图 9.18 和 9.19。此外，我们可以提供更多证据来支持差分序列是平稳的断言。实际上，我们可以对季节性差分序列进行 KPSS 平稳性检验（更多细节参见第 9.3.3 节）。KPSS 检验的 p 值大于 0.1，这有力地支持了我们的断言。总而言之，除了确定性趋势和季节性之外，美国季度未季节性调整 GDP 的对数序列中还存在随机季节性。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_304_0.png)

**图 9.14** 美国季度未季节性调整 GDP 对数序列的时间序列图

pyTSA_SeasonalityUSGDP

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_305_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_305_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_305_2.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_305_3.png)

图 9.15 美国季度未季节性调整 GDP 对数序列的分解

pyTSA_SeasonalityUSGDP

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_306_0.png)

图 9.16 示例 9.4 中从美国季度未季节性调整 GDP 对数序列中去除确定性趋势和季节性后的残差时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_306_1.png)

图 9.17 示例 9.4 中从美国季度未季节性调整 GDP 对数序列中去除确定性趋势和季节性后的残差 ACF 图

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.seasonal import seasonal_decompose
>>> from statsmodels.tsa.statespace.tools import diff
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from statsmodels.tsa.stattools import kpss
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> usgdp=pd.read_csv(dtpath + 'usGDPnotAdjust.csv',header=0)
>>> timeindx=pd.date_range('1947-01',periods=len(usgdp),freq='QS')
>>> usgdp.index=timeindx
>>> usgdp=usgdp['NA000334Q']
```

## 9.1 随机趋势与随机季节性

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_307_0.png)

图 9.18 在例9.4中，从美国季度未调整GDP的对数序列中去除确定性趋势和季节性后，季节性差分残差的时间序列图

pyTSA_SeasonalityUSGDP

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_307_1.png)

图 9.19 在例9.4中，从美国季度未调整GDP的对数序列中去除确定性趋势和季节性后，季节性差分残差的自相关函数图

pyTSA_SeasonalityUSGDP

```
>>> lusgdp=np.log(usgdp)
>>> lusgdp=lusgdp.rename('lusGDP')
>>> lusgdp.plot(); plt.show()
>>> xdec=seasonal_decompose(lusgdp, model='multi')
>>> xdec.plot(); plt.show()
>>> myresid=xdec.resid.dropna()
>>> myresid.plot(); plt.show()
>>> acf_pacf_fig(myresid, both=False, lag=32)
>>> plt.show()
>>> dmyresid=diff(myresid, k_diff=0, k_seasonal_diff=1,
seasonal_periods=4)
>>> dmyresid.plot(); plt.show()
>>> acf_pacf_fig(dmyresid, both=False, lag=32)
>>> plt.show()
>>> kpss(dmyresid, regression='c', nlags='auto')
InterpolationWarning: The test statistic is outside
of the range of p-values available in the
look-up table. The actual p-value is greater than
the p-value returned.
(0.06178378477917526, 0.1, 5,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
```

## 9.2 布朗运动与模拟

1828年，苏格兰植物学家R. 布朗用显微镜观察到花粉颗粒在液体中的不规则运动过程。1905年，A. 爱因斯坦为这一过程提供了一个概率模型。实际上，早在1900年，L. 巴舍利耶就为巴黎证券交易所的股票价格提出了这样一个模型。后来，在20世纪20年代，N. 维纳对这一课题进行了深入研究。这种过程模型是最重要的随机过程之一，它在自然科学和社会科学的许多领域都有应用。特别是，这一过程对于将在第9.3节介绍的单位根检验理论是不可或缺的。

接下来，我们将向读者简要介绍概率论的一些基本概念。之所以在此时严格介绍概率论和随机过程的基本概念，是因为读者已经对随机过程，特别是时间序列有了足够的感性认识，从而能够理解这些抽象概念。概率论的基础主要是由柯尔莫哥洛夫（1933年德文版，1936年俄文版，1956年英文版）建立的公理化体系。

### 9.2.1 概率空间

概率空间是为描述随机现象而设计的抽象结构。假设 $\Omega$ 是一个给定的非空集合，其元素称为*基本事件*。那么，我们可以给出一般概率论的一些基本概念。

**定义 9.3** 设 $\mathscr{F}$ 是给定非空集合 $\Omega$ 的子集的集合。如果 $\mathscr{F}$ 满足以下性质，则称其为 $\Omega$ 上的 $\sigma$-代数（或波莱尔域）：

- (i) 空集 $\emptyset \in \mathscr{F}$。
- (ii) 如果 $A \in \mathscr{F}$，则 $A^c = \Omega \setminus A \in \mathscr{F}$。
- (iii) 如果 $A_i \in \mathscr{F}, i = 1, 2, \cdots$，则 $\bigcup_{i=1}^{\infty} A_i \in \mathscr{F}$。

此时，二元组 $(\Omega, \mathscr{F})$ 称为可测空间，$\mathscr{F}$ 中的元素称为（随机）事件，$\mathscr{F}$ 也称为事件域。

注意：(1) 由性质 (i) 和 (ii) 可知，$\Omega \in \mathscr{F}$；(2) 可以证明，随机事件经过某些运算得到的新集合仍在 $\mathscr{F}$ 中，例如，如果任意 $A, B, C \in \mathscr{F}$，则 $A \cap B = AB \in \mathscr{F}$，$A \cup B = A + B \in \mathscr{F}$，$A \cap (B \cup C) = A(B + C) = AB + AC \in \mathscr{F}$，$A \setminus B = AB^c \in \mathscr{F}$。

**定义 9.4** 可测空间 $(\Omega, \mathscr{F})$ 上的概率测度是一个定义域为 $\mathscr{F}$ 的函数 $P$，满足：

- (i) 对任意 $A \in \mathscr{F}$，$P(A) \geq 0$。
- (ii) $P(\Omega) = 1$。
- (iii) 如果 $A_i \in \mathscr{F}$，$i = 1, 2, \cdots$ 且两两不相交，即对任意 $i \neq j$，$A_i A_j = \emptyset$，则 $P(\bigcup_{i=1}^\infty A_i) = \sum_{i=1}^\infty P(A_i)$。

此时，三元组 $(\Omega, \mathscr{F}, P)$ 称为概率空间。对于任意事件 $A \in \mathscr{F}$，值 $P(A)$ 是事件 $A$ 发生的概率。如果 $P(A) = 1$，我们说事件 $A$ 以概率1发生，或几乎必然（a.s.）发生。

显然，对于空事件 $\emptyset$，其发生的概率为 $P(\emptyset) = 0$。此外，理论上，对于每个事件 $A \in \mathscr{F}$，其发生的概率都可以计算出来。

**定义 9.5** 设 $(\Omega, \mathscr{F}, P)$ 是一个概率空间。定义在 $\Omega$ 上的实值单值函数 $X(\omega)$ 称为随机变量，如果对于每个实数 $x$，$\{\omega; X(\omega) \leq x\} \in \mathscr{F}$，并且进一步地，$F(x) = P(\{\omega; X(\omega) \leq x\})$ 称为随机变量 $X(\omega)$ 的累积分布函数（cdf）。

因此，随机变量实际上是从 $\Omega$ 到实数集的函数。然而，随机变量 $X(\omega)$ 通常简写为 $X$。我们也说随机变量 $X(\omega)$ 是 $\mathscr{F}$-可测的，因为对于每个实数 $x$，$\{\omega; X(\omega) \leq x\} \in \mathscr{F}$。可以证明，随机变量的累积分布函数完全决定了该随机变量的概率规律。

**定义 9.6** 随机（或随机）过程是定义在概率空间 $(\Omega, \mathscr{F}, P)$ 上的一族参数化的随机变量 $\{X_t(\omega); t \in T\}$，其中 $T$ 是一个称为参数空间的有序集。

关于定义 9.6 的说明：

- 参数空间 $T$ 可以是除 $\Omega$ 外的任何集合，例如半直线 $[0, \infty)$，任意区间 $[a, b]$，整数集，非负整数集等。如果 $T$ 是离散的，如整数集，则 $\{X_t(\omega); t \in T\}$ 通常称为离散时间随机过程或时间序列。另一方面，如果 $T$ 是连续的，如区间 $[0, 1]$，则 $\{X_t(\omega); t \in T\}$ 是连续时间随机过程。
- 对于每个固定的 $t \in T$，$X_t(\omega)$ 是一个随机变量。
- 对于每个固定的 $\omega_0 \in \Omega$，$X_t(\omega_0)$ 可以看作参数 $t \in T$ 的函数，记为 $X(t, \omega_0)$，它称为随机过程 $X_t(\omega)$ 的一条（样本）路径或实现。
- 我们也可以将过程 $X_t(\omega)$ 视为从 $T \times \Omega = \{(t, \omega); t \in T, \omega \in \Omega\}$ 到实数集的二元函数 $(t, \omega)$。这是随机分析中的一个自然观点。
- 为简便起见，随机过程 $\{X_t(\omega); t \in T\}$ 通常写作 $\{X_t; t \in T\}$ 或 $\{X(t); t \in T\}$。

在下一小节中，我们将介绍一个非常重要的连续时间随机过程：布朗运动。它是随机分析中的一个基本过程。

### 9.2.2 布朗运动

众所周知，随机游走及其一阶差分在时间序列分析中起着至关重要的作用。而布朗运动是连续时间过程中随机游走的对应物。它构成了随机分析的基本构建模块。以下是标准布朗运动的定义。

**定义 9.7** 一个连续时间随机过程 $\{B(t); 0 \le t \le 1\}$ 被称为标准布朗运动（SBM），如果它满足：

- (1) $B(0) = 0$ a.s.
- (2) 对于任意整数 $n \ge 3$ 和任意一组时间点 $0 \le t_1 < t_2 < \cdots < t_n \le 1$，增量 $\{B(t_i) - B(t_{i-1}); i = 2 : n\}$ 是独立的。
- (3) 对于 $0 \le s < t \le 1$，$B(t) - B(s) \sim \mathrm{N}(0, t - s)$。

以下是关于定义 9.7 的几点说明：

- 根据柯尔莫哥洛夫连续性定理，可以证明总存在一个标准布朗运动 $B(t)$，它作为时间 $t$ 的函数以概率1连续。例如，参见 (Øksendal 2003, pp13–14)。
- 尽管标准布朗运动 $B(t)$ 以概率1连续，但它处处不可微。
- 最后两个性质表明布朗运动具有平稳独立增量。
- 布朗运动也称为维纳过程。
- 显然，对于任意 $t \in (0, 1]$，$B(t) \sim \mathrm{N}(0, t)$。
- 在 $K$ 维情况下，有类似的 $K$ 维标准布朗运动 $\{\mathbf{B}(t) = (B_1(t), \cdots, B_K(t)); 0 \le t \le 1\}$ 的定义。此时，对于 $0 \le s < t \le 1$，$\mathbf{B}(t) - \mathbf{B}(s) \sim \mathrm{N}[\mathbf{0}, (t - s)\mathbf{I}_K]$，其中 $\mathbf{I}_K$ 是单位矩阵。

正是 N. 维纳在1923年证明了存在一个具有连续样本路径并满足定义 9.7 中性质的随机过程。后来，这个过程被称为布朗运动或维纳过程。

为了模拟布朗运动，我们需要对其进行离散化。以下定理提供了保证。

## 9.2 布朗运动

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_311_0.png)

图 9.20 标准布朗运动的三个模拟样本路径

**定理 9.1 (唐斯克定理)** 假设 $\{Z_i; i = 1 : n\}$ 是一个独立同分布的随机变量序列，其均值为 0，方差为 1。对于任意给定的 $t \in [0, 1]$，我们有

$$S_n(t) = \frac{1}{\sqrt{n}} \sum_{i=1}^{[nt]} Z_i \xrightarrow{d} B(t),$$

即，当 $n \to \infty$ 时，$S_n(t)$ 依分布收敛于一个标准布朗运动 $B(t)$，其中 $[nt]$ 是 $nt$ 的最大整数部分，如果 $[nt] = 0$，则定义 $S_n(t) = 0$。

关于定理 9.1 的注释：

-   定理 9.1 是泛函中心极限定理的一种简单形式。例如，参见 (Billingsley 1999)。
-   有时我们假设 $\{Z_i; i = 1 : n\}$ 是独立的标准正态随机变量。
-   依分布收敛（在某些文献中记为 $\xrightarrow{d}$ 或 $\Longrightarrow$ 或 $\xrightarrow{L}$）也称为弱收敛。
-   如果 $\{\mathbf{Z}_i; i = 1 : n\}$ 是一个独立同分布的 $K$ 维随机向量序列，其均值向量为 $\mathbf{0}$，协方差矩阵为 $\mathbf{I}_K$，那么其部分和依分布收敛于一个 $K$ 维标准布朗运动 $\mathbf{B}(t)$。

在 PythonTsa 包中，函数 `simulSBM(n, seed, fig)` 生成标准布朗运动的一个样本路径。例如，运行以下代码将生成如图 9.20 所示的三个标准布朗运动的模拟样本路径。

```
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.SimulSBM import simulSBM
>>> x=simulSBM(seed=1357, fig=False)
>>> y=simulSBM(seed=357, fig=False)
>>> z=simulSBM(seed=3571, fig=False)
# if seed is fixed, the same SBM is reproduced.
# if fig = True, a SBM plot is automatically generated.
>>> xyz=pd.DataFrame({'SBM1': x, 'SBM2': y, 'SBM3': z})
>>> xyz.plot(style=['-', '--', ':'])
>>> plt.xlabel('Time $t$')
>>> plt.ylabel('Standard Brownian Motion')
>>> plt.show()
```

布朗运动在一般随机分析中的应用可以在例如 Applebaum (2009), Øksendal (2003), Karatzas and Shreve (1998) 等文献中找到。关于在金融中的应用，参见 Franke et al. (2019), Hilpisch (2015), Klebaner (2005), and Shreve (2004) 等。此外，这些参考文献也有助于理解下一节的实质内容。

## 9.3 平稳性、非平稳性与单位根检验

众所周知，现实世界中的大多数时间序列都是非平稳的，并且存在不同类型的非平稳性。在本节中，我们首先介绍两种非平稳性，然后讨论单位根以及平稳性检验问题。

### 9.3.1 趋势平稳与差分平稳

存在两种非平稳时间序列，它们对于刻画经济和金融变量非常重要。我们首先在下面给出它们的定义。

**定义 9.8** (1) 如果一个时间序列 $Y_t$ 具有 $Y_t = T_t + X_t$ 的形式，其中 $T_t$ 是其确定性趋势，$X_t$ 是平稳的，那么 $Y_t$ 被称为趋势平稳的。(2) 如果一个时间序列具有随机趋势（成分），并且其差分序列是平稳的，那么它被称为差分平稳的。

请注意，趋势平稳和差分平稳序列都是非平稳的。它们经常出现在经济学和金融学等领域。现在我们用一个例子来更好地理解定义 9.8。

*例 9.5 (一个典型的趋势平稳模型和差分平稳模型)* (1) 考虑时间序列 $X_t = \alpha + \beta t + \varepsilon_t$，其中 $\beta \neq 0$ 且 $\varepsilon_t \sim \text{WN}(0, \sigma^2)$ 是白噪声。显然，去除确定性趋势后的序列是平稳的，因此它是趋势平稳的。如果我们对 $X_t$ 进行差分，得到差分序列 $\nabla X_t = \beta + \varepsilon_t - \varepsilon_{t-1}$，那么尽管差分序列是平稳的，但由于它是不可逆的，因此并不理想。(2) 看看序列 $Y_t = \beta + Y_{t-1} + \varepsilon_t$。它是一个随机游走加上常数 $\beta$，被称为带有漂移 $\beta$ 的*随机游走*。其差分序列 $\nabla Y_t = \beta + \varepsilon_t$ 显然是平稳的，因此它是差分平稳的。此外，很容易得到带有漂移的随机游走的另一种表达式：$Y_t = \beta t + Y_0 + \sum_{i=1}^t \varepsilon_i$。也就是说，带有漂移的随机游走似乎具有确定性趋势。然而，去除确定性趋势后的序列 $Z_t = Y_0 + \sum_{i=1}^t \varepsilon_i$ 仍然是非平稳的。总之，趋势平稳模型的性质与差分平稳模型的性质有显著不同，因此趋势平稳模型的处理方法也与差分平稳模型的处理方法非常不同。

$X_t = 0.1 + 0.4t + \varepsilon_t$（其中 $\varepsilon_t \sim \text{WN}(0, 2^2)$）和带有漂移 0.4 的随机游走的时间序列图如图 9.21 所示。我们观察到这两个时间序列图看起来彼此相似，并且带有漂移 0.4 的随机游走似乎也具有斜率为 0.4 的线性趋势。这就引出了一个问题：如果给定用于绘制图 9.21 时间图的样本，并且不知道是哪个时间序列过程生成了该样本，那么应该选择这两个模型中的哪一个来拟合该样本？

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_313_0.png)

图 9.21 序列 $X_t = 0.1 + 0.4t + \varepsilon_t$ 和带有漂移 0.4 的随机游走的时间序列图

```
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from PythonTsa.RandomWalk import RandomWalk_with_drift
>>> t=pd.Series(range(300),dtype='float64')
>>> Tt=0.1+0.4*t
>>> np.random.seed(13711)
>>> wn=np.random.normal(loc=0, scale=2, size=300)
>>> X=Tt+wn
>>> Y=RandomWalk_with_drift(drift=0.4, nsample=300, burnin=10)
>>> XY=pd.DataFrame({'$X_t=0.1+0.4t+\varepsilon_t$':X,
                    '$Y_t=0.4 +Y_{t-1}+ \varepsilon_t$':Y})
>>> XY.plot(style=['-', ':']); plt.show()
```

### 9.3.2 单位根检验

在例 9.5 中，提出了这样一个问题：这两个模型中哪一个可能被选中来拟合给定的时间序列样本 $\{X_{1:T}\}$？这里的两个模型是 $X_t = \alpha + \beta t + \varepsilon_t$ 和 $X_t = \beta + X_{t-1} + \varepsilon_t$。换句话说，这两个过程中的哪一个生成了样本数据？解决这个问题很简单，就是检验样本数据是否来自过程 $X_t = \beta + X_{t-1} + \varepsilon_t$。现在我们要构建一个假设检验框架。为了说明关键思想，我们假设 $X_0 = 0$ 和 $\beta = 0$ 是给定的。考虑检验以下 AR(1) 模型中的 AR 系数 $\alpha$

$$X_t = \alpha X_{t-1} + \varepsilon_t, \quad \varepsilon_t \sim \text{iidN}(0, 1). \tag{9.1}$$

一对假设被设定为原假设 $H_0 : \alpha = 1$ 对备择假设 $H_1 : \alpha < 1$。在原假设下，方程 (9.1) 中的模型是一个随机游走。如果使用样本数据 $\{X_{1:T}\}$ 使得检验通过，那么可以接受样本 $\{X_{1:T}\}$ 遵循随机游走。这样的检验被称为随机游走或*单位根检验*，因为 AR 多项式是 $\varphi(z) = 1 - z$，且 $z = 1$ 是其根，而原假设仅仅是序列 $X_t$ 中存在一个单位根。不难得到方程 (9.1) 中 $\alpha$ 的普通最小二乘估计量 (OLSE) $\hat{\alpha}$

$$\hat{\alpha} = \frac{\sum_{t=1}^T X_t X_{t-1}}{\sum_{t=1}^T X_{t-1}^2}.$$

在原假设 $H_0 : \alpha = 1$ 下，我们也有

$$T(\hat{\alpha} - 1) = \frac{\frac{1}{T} \sum_{t=1}^T X_{t-1} \varepsilon_t}{\frac{1}{T^2} \sum_{t=1}^T X_{t-1}^2}. \tag{9.2}$$

为了理解方程 (9.2) 中检验统计量的渐近性质，有必要首先研究分子和分母的渐近性质。对于方程 (9.2) 中的分子，我们有

$$X_t^2 = X_{t-1}^2 + 2X_{t-1}\varepsilon_t + \varepsilon_t^2, \quad \text{即}, \quad X_{t-1}\varepsilon_t = \frac{1}{2}(X_t^2 - X_{t-1}^2 - \varepsilon_t^2).$$

因此，

$$\frac{1}{T} \sum_{t=1}^T X_{t-1} \varepsilon_t = \frac{1}{2} \left( \frac{X_T^2}{T} - \frac{1}{T} \sum_{t=1}^T \varepsilon_t^2 \right).$$根据大数定律，第二项

$$\frac{1}{T} \sum_{t=1}^{T} \varepsilon_t^2 \to \mathrm{E}(\varepsilon_t^2) = \mathrm{Var}(\varepsilon_t) = 1 \text{ 几乎必然成立。}$$

另一方面，$X_t = \sum_{i=1}^{t} \varepsilon_i \sim \mathrm{N}(0, t)$ 且 $B(1) \sim \mathrm{N}(0, 1)$。因此，

$$\frac{X_T}{\sqrt{T}} \sim \mathrm{N}(0, 1) \text{ 且 } \frac{X_T^2}{T} \xrightarrow{d} B^2(1).$$

现在利用伊藤引理，我们得到

$$\frac{1}{T} \sum_{t=1}^{T} X_{t-1} \varepsilon_t \xrightarrow{d} \frac{1}{2} [B^2(1) - 1] = \int_0^1 B(t) dB(t). \tag{9.3}$$

至于公式 (9.2) 中的分母，注意到 $X_t = \sum_{i=1}^{t} \varepsilon_i$，并且根据定理 9.1，我们有

$$\frac{X_t}{\sqrt{T}} = \frac{1}{\sqrt{T}} \sum_{i=1}^{t} \varepsilon_i \xrightarrow{d} B(t)$$

以及

$$\frac{1}{T^2} \sum_{t=1}^{T} X_{t-1}^2 = \sum_{t=1}^{T} \left( \frac{X_{t-1}}{\sqrt{T}} \right)^2 \frac{1}{T} \xrightarrow{d} \int_0^1 B^2(t) dt. \tag{9.4}$$

总之，将 (9.3) 和 (9.4) 代入 (9.2)，我们最终得到

$$T(\hat{\alpha} - 1) \xrightarrow{d} \frac{\int_0^1 B(t) dB(t)}{\int_0^1 B^2(t) dt} \text{ 当 } T \to \infty.$$

如果检验统计量是 $\tau = (\hat{\alpha} - 1)/\mathrm{se}(\hat{\alpha})$，那么同样可以证明

$$\tau \xrightarrow{d} \frac{\int_0^1 B(t) dB(t)}{\sqrt{\int_0^1 B^2(t) dt}} \text{ 当 } T \to \infty.$$

这些极限随机变量通常被称为单位根检验统计量或迪基-富勒统计量。早在 1979 年，迪基和富勒 (Dickey and Fuller, 1979) 就对它们进行了研究。相应的极限分布没有封闭形式。这些检验统计量的临界值和相应的数值分位数已通过模拟制表。此外，这些结果已被推广到诸如增广迪基-富勒 (ADF) 单位根检验等情况。假设时间序列 $X_t$ 服从 AR($p$) 模型 $\varphi(B)X_t = \varepsilon_t$，其中

$$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p.$$

如果 AR 多项式有一个单位根，那么它可以写成

$$\varphi(z) = \phi(z)(1 - z) \text{ 其中 } \phi(z) = 1 - \phi_1 z - \cdots - \phi_{p-1} z^{p-1}.$$

并且 AR($p$) 模型变为 $\phi(B)\nabla X_t = \varepsilon_t$，即，

$$X_t = X_{t-1} + \phi_1 \nabla X_{t-1} + \cdots + \phi_{p-1} \nabla X_{t-p+1} + \varepsilon_t.$$

因此，检验 $\varphi(z)$ 中的单位根等价于检验以下模型中的 $\rho = 0$

$$\nabla X_t = \rho X_{t-1} + \phi_1 \nabla X_{t-1} + \cdots + \phi_{p-1} \nabla X_{t-p+1} + \varepsilon_t. \quad (9.5)$$

在原假设 $H_0 : \rho = 0$ 下，可以证明检验统计量 $\tau = \hat{\rho}/\text{se}(\hat{\rho})$（其中 $\hat{\rho}$ 是 $\rho$ 的普通最小二乘估计量）与随机游走情形具有相同的极限分布。模型 (9.5) 中没有常数项（即截距）。然而，一些时间序列需要带有常数项或确定性趋势的 AR 模型来拟合。除了模型 (9.5)，单位根检验中还常用另外两个模型：

$$\nabla X_t = c + \rho X_{t-1} + \phi_1 \nabla X_{t-1} + \cdots + \phi_{p-1} \nabla X_{t-p+1} + \varepsilon_t$$

以及

$$\nabla X_t = c + bt + \rho X_{t-1} + \phi_1 \nabla X_{t-1} + \cdots + \phi_{p-1} \nabla X_{t-p+1} + \varepsilon_t.$$

菲利普斯和佩伦 (Phillips and Perron, 1988) 考虑了新息 $\varepsilon_t$ 中的自相关和条件异方差，并修正了检验统计量以进行单位根检验。他们的方法现在被称为菲利普斯-佩伦 (PP) 单位根检验。PP 和 ADF 检验是渐近等价的。关于这些检验的更多细节，请参见 Tsay (2014)、Hamilton (1994)、Phillips and Perron (1988) 和 Dickey and Fuller (1979) 等文献。

*例 9.6（单位根过程）* 如果一个 AR 模型具有单位根，那么由该 AR 模型表示的时间序列被称为*单位根过程*。带漂移的随机游走 $X_t = \beta + X_{t-1} + \varepsilon_t$ 是一个著名的单位根过程。注意，单位根过程有很多。以下 AR(5) 模型是另一个例子

$$X_t = 0.2X_{t-1} + 0.6X_{t-2} + 0.2X_{t-5} + \varepsilon_t.$$

![图 9.22 例 9.6 中具有单位根的 AR(5) 模型的时间序列图](img/42fc0f5c9898c62e117bd3b08f6a4da3_317_0.png)

其 AR 多项式为 $\varphi(z) = 1 - 0.2z - 0.6z^2 - 0.2z^5$，显然 $z = 1$ 是其单位根。它的其他根的模都大于 1，参见以下 Python 代码中的解。因此，这个时间序列是一个单位根过程。图 9.22 显示了它的时间序列图。显然其中存在一个随机趋势，它也是一个差分平稳序列。现在令

$\varphi(z) = 1 - 0.2z - 0.6z^2 - 0.2z^5 = (1 - \phi_1 z - \phi_2 z^2 - \phi_3 z^3 - \phi_4 z^4)(1 - z) = \phi(z)(1 - z)$。

那么很容易得到 $\phi(z) = 1 + 0.8z + 0.2z^2 + 0.2z^3 + 0.2z^4$，它没有单位根。一般来说，对于一个具有单个单位根的 $AR(p)$ 模型 $\varphi(B)X_t = \varepsilon$，如果 $\varphi(z)$ 写成

$\varphi(z) = 1 - \varphi_1 z - \cdots - \varphi_p z^p = (1 - \phi_1 z - \cdots - \phi_{p-1} z^{p-1})(1 - z) = \phi(z)(1 - z)$，

不难验证对于 $1 \le k \le p - 1$，

$$\phi_k = \sum_{i=1}^{k} \varphi_i - 1 = - \sum_{i=k+1}^{p} \varphi_i. \quad (9.6)$$

证明留给读者作为练习。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> p=[-0.2, 0.0, 0.0, -0.6, -0.2, 1]
>>> roots=np.roots(p)
>>> abs(roots)
array([1.35580506, 1.35580506, 1.64925479, 1.64925479, 1.    ])
>>> ar=np.array([1, -0.2, -0.6, 0.0, 0.0, -0.2])
>>> np.random.seed(12347)
>>> x= arma_generate_sample(ar=ar, ma=[1], nsample=500)
>>> x=pd.Series(x)
>>> x.plot(); plt.show()
```

*例 9.7（单位根检验）* 文件夹 Ptsadata 中的数据集“us-q-rgdp”是美国从 1947 年第一季度到 2021 年第二季度的季度实际国内生产总值 (GDP) 序列。数据来自圣路易斯联邦储备银行，单位为十亿链式 2012 美元，并经过季节性调整。为了减少异方差性，我们在分析前对数据取对数。图 9.23 显示了取对数后数据的时间序列图。我们观察到该序列中存在一个确定性的、几乎线性的上升趋势。因此，我们在 ADF 检验函数 adfuller() 中设置参数 regression='ct'，这意味着回归模型中存在一个确定性趋势（即常数和线性时间趋势）$c + bt$（关于 adfuller() 的更多细节，请参见第 9.3.3 节）。ADF 检验的 $p$ 值为 0.9649，因此我们有强有力的证据支持原假设：该序列中存在一个单位根。确定性趋势成分可以通过线性回归从序列中提取。回归结果展示在下面的“OLS 回归结果”表中，拟合的确定性趋势也显示在图 9.23 中。明确地说，残差序列就是从数据中移除拟合趋势部分后的剩余部分。从图 9.24 所示的时间图中，我们看到残差序列中不再有确定性趋势。注意，残差序列中仍然存在单位根，因为 ADF 检验的 $p$ 值为 0.5214。换句话说，移除确定性趋势并不能移除单位根。此外，如果我们直接对取对数后的数据进行差分，结果表明差分后的序列应该是平稳的，参见图 9.25 和 9.26 所示的差分序列的时间图和 ACF 图，并注意 ADF 检验的 $p$ 值约为 0.0000。我们得出结论，美国季度实际 GDP 时间序列是一个带有确定性趋势的差分平稳序列。以下 Python 代码用于分析此示例。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import statsmodels.api as sm
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.stattools import adfuller, kpss
>>> from PythonTsa.datadir import getdtapath
>>> dtpath=getdtapath()
>>> usrgdp=pd.read_csv(dtpath + ‘us-q-rgdp.csv’, header=0)
>>> usrgdp.index=usrgdp[‘DATE’]
>>> usrgdp=usrgdp.GDPC1
>>> lusrgdp=np.log(usrgdp)
```

## 9.3 平稳性、非平稳性与单位根检验

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_319_0.png)

图 9.23 示例 9.7 中美国季度 GDP 对数的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_319_1.png)

图 9.24 示例 9.7 中去除确定性趋势后序列的时间序列图

```
>>> lusrgdp.name='lrgdp'
>>> adfuller(lusrgdp, regression='ct')
(-0.8094, 0.9649, 0, 297,
{'1%': -3.9896, '5%': -3.4254, '10%': -3.1358}, -1719.2924)
# This result is edited.
>>> kpss(lusrgdp, regression='ct', nlags='auto')
InterpolationWarning: The test statistic is outside of the range
of p-values available in the look-up table. The actual p-value
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_320_0.png)

图 9.25 示例 9.7 中对数序列一阶差分的时间图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_320_1.png)

图 9.26 示例 9.7 中对数序列一阶差分的 ACF 图

```
is smaller than the p-value returned.
(0.5538, 0.01, 10, {'10%': 0.119, '5%': 0.146, '2.5%': 0.176, '1%': 0.216})
# This result is edited.
>>> t=pd.Series(range(len(lusrgdp)), dtype='float64')
>>> t.index=lusrgdp.index
>>> t.name='trend'
>>> ct=sm.add_constant(t, prepend=False)
>>> modfit=sm.OLS(lusrgdp, ct).fit()
>>> print(modfit.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                  lrgdp   R-squared:                       0.988
Model:                            OLS   Adj. R-squared:                  0.988
Method:                 Least Squares   F-statistic:                 2.467e+04
Date:                Thu, 14 Oct 2021   Prob (F-statistic):           4.07e-287
Time:                        08:17:08   Log-Likelihood:                 356.15
No. Observations:                 298   AIC:                            -708.3
Df Residuals:                     296   BIC:                            -700.9
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
trend          0.0078   4.95e-05    157.070      0.000       0.008       0.008
const          7.7328      0.008    910.597      0.000       7.716       7.749
==============================================================================
Omnibus:                       27.097   Durbin-Watson:                   0.025
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               29.127
Skew:                          -0.725   Prob(JB):                     4.73e-07
Kurtosis:                       2.508   Cond. No.                         342.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix
    of the errors is correctly specified.
```

```
>>> myfitted=modfit.fittedvalues
>>> dnf=pd.DataFrame({'Log US real GDP':lusrgdp, 'Trend':myfitted})
>>> dnf.plot(style=['-', ':'])
>>> plt.xticks(rotation=15)
>>> plt.show()
>>> myresid=modfit.resid
>>> myresid.plot()
>>> plt.xticks(rotation=15)
>>> plt.show()
>>> adfuller(myresid, regression='c')
(-1.5244, 0.5214, 2, 295,
{'1%': -3.4527, '5%': -2.8714, '10%': -2.5720}, -1716.7014)
# This result is edited.
>>> kpss(myresid, regression='c', nlags='auto')
(0.5538, 0.0296, 10,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
# This result is edited.
>>> dlusrgdp=lusrgdp.diff().dropna()
>>> dlusrgdp.plot()
>>> plt.xticks(rotation=15)
>>> plt.show()
>>> acf_pacf_fig(dlusrgdp, both=False, lag=36)
>>> plt.show()
>>> adfuller(dlusrgdp, regression='c')
(-10.1855, 6.5257e-18, 1, 295,
{'1%': -3.4527, '5%': -2.8714, '10%': -2.5720}, -1711.3256)
# This result is edited.
>>> kpss(dlusrgdp, regression='c', nlags='auto')
(0.4930, 0.0432, 4,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
# This result is edited.
```

### 9.3.3 平稳性检验

检验一个时间序列是否平稳，一直是时间序列分析中一个棘手且重要的问题。Kwiatkowski 等人（KPSS，1992）提出了一种直接检验平稳性原假设（备择假设为单位根）的方法。设 $\{X_{1:T}\}$ 为需要进行平稳性检验的观测序列。假设该时间序列可以表示为

$$X_t = \beta' D_t + \sum_{i=1}^t \varepsilon_i + \eta_t \quad (9.7)$$
$$R_t = \sum_{i=1}^t \varepsilon_i = R_{t-1} + \varepsilon_t, \quad \varepsilon_t \sim \text{iid}(0, \sigma_\varepsilon^2) \quad (9.8)$$

其中 $\beta' = (c, 0)$ 或 $(c, b)$，$D_t' = (1, t)$，即 $\beta' D_t = c$ 或 $c + bt$ ($b \neq 0$) 是一个常数或确定性趋势，而 $\eta_t$ 是平稳的，且可能具有条件异方差性。显然，如果方差 $\sigma_\varepsilon^2 = 0$，则随机游走 $R_t = R_{t-1} + \varepsilon_t$ 实际上为零，因此式 (9.7) 中的时间序列 $X_t$ 是平稳的（当 $\beta' D_t = c$ 时）或趋势平稳的（当 $\beta' D_t = c + bt$ 时）。$X_t$ 平稳或趋势平稳的原假设被表述为 $H_0 : \sigma_\varepsilon^2 = 0$。在原假设 $H_0 : \sigma_\varepsilon^2 = 0$ 下，KPSS 平稳性检验统计量为

$$KPSS_T = \frac{\sum_{t=1}^T S_t^2}{T^2 \hat{\sigma}_\eta^2}$$

其中 $S_t = \sum_{i=1}^t \hat{\eta}_i$，$\hat{\eta}_i$ 是式 (9.7) 中回归模型的残差序列，$\hat{\sigma}_\eta^2$ 是 $\eta_t$ 长期方差的一致估计量。使用 Bartlett 窗口 $w(s, l) = 1 - s/(1 + l)$ 作为最优权重函数来估计长期方差，可以得到

$$\hat{\sigma}_\eta^2 = T^{-1} \sum_{t=1}^T \hat{\eta}_t^2 + 2T^{-1} \sum_{s=1}^l \left[ (1 - \frac{s}{1+l}) \sum_{t=1+s}^T \hat{\eta}_t \hat{\eta}_{t-s} \right].$$

此外，可以证明，如果 $\beta'D_t = c$，则

$$KPSS_T \xrightarrow{d} \int_0^1 V^2(t)dt$$

其中 $V(t) = B(t) - tB(1)$ 被称为*一阶布朗桥*；如果 $\beta'D_t = c + bt$，则

$$KPSS_T \xrightarrow{d} \int_0^1 V_2^2(t)dt$$

其中

$$V_2(t) = B(t) + t(2 - 3t)B(1) + 6t(t - 1) \int_0^1 B(s)ds$$

被称为*二阶布朗桥*。这些检验统计量的临界值和数值分位数是通过模拟得到的。更多细节请参见 Kwiatkowski 等人（1992）和 Hobijn 等人（2004）。

现在我们转向如何使用 Python 检验时间序列平稳性的问题。首先，Python 包 `statsmodels` 中有一个 KPSS 平稳性检验函数 `kpss()`。粗略地说，如果 `kpss()` 中的参数 `regression` 等于 `'c'`，且 KPSS 检验的 *p* 值大于 0.05，则该序列应该是（水平）平稳的；如果参数 `regression` 等于 `'ct'`，且 KPSS 检验的 *p* 值大于 0.05，则该序列应该是趋势平稳的。否则，如果原假设被拒绝，即 KPSS 检验的 *p* 值远小于 0.05，则该序列应该是非平稳的。

ADF 和 PP 检验用于确定时间序列中是否存在单位根，从而帮助判断该序列是否平稳。如果原假设未能被拒绝，这些检验提供了序列具有单位根或非平稳的证据。在 `statsmodels` 包中，函数 `adfuller()` 用于进行 ADF 单位根检验。如果 `adfuller()` 中的参数 `regression` 等于 `'nc'` 或 `'c'`，且 ADF 检验的 *p* 值远小于 0.05，则该序列应该是平稳的；如果参数 `regression` 等于 `'ct'` 或 `'ctt'`，且 ADF 检验的 *p* 值远小于 0.05，则该序列应该是趋势平稳的。此外，PP 单位根检验可以在 Python 包 `arch` 中找到。

*示例 9.8（示例 9.7 续）* 从示例 9.7 的 Python 代码中，我们看到美国季度实际 GDP 对数序列的 KPSS 检验 *p* 值小于 0.01，因此该对数序列应该是非平稳的。此外，ADF 检验得出了相同的结论。对于去除确定性趋势后的序列或残差序列，KPSS 检验（此时 *p* 值为 0.0296）和 ADF 检验（*p* 值为 0.5214）得到了相同的结果。即去除了确定性趋势的序列仍然是非平稳的或具有单位根。不幸的是，对差分序列进行平稳性的KPSS检验失败了，因为此时的 *p* 值为0.0432。当然，众所周知，所有统计检验偶尔都会出错。

在前面的章节中，已经有很多使用KPSS平稳性检验的例子。这里我们不想再举更多例子。

## 9.4 协整与格兰杰表示定理

在一个经济系统中，时间序列层面的变量通常是非平稳的。然而，这些变量的某些线性组合可能是平稳的。这种现象在其他领域也有发现。协整理论研究这些组合的效果以及变量之间的关系。注意，在本节中，为简单起见，我们称由VAR模型生成的随机过程为VAR过程，无论它是否平稳。此时，我们也说该随机过程服从VAR模型。

### 9.4.1 虚假回归与 *I(d)* 过程

回归分析在数据科学和各种其他学科中被广泛使用。但是，当回归中的部分或全部变量是非平稳时，必须小心，因为回归结果可能成立也可能不成立。格兰杰和纽博尔德（1974）使用模拟方法研究了这种现象。现在我们首先给出 *I(d)* 过程的概念。

**定义 9.9** 假设 $\boldsymbol{\varepsilon}_t$ 是一个 $K$ 维白噪声 $\text{WN}(\mathbf{0}, \mathbf{\Sigma})$。
(1) 一个因果 $K$ 维时间序列 $\mathbf{X}_t = \mathbf{\Psi}(B)\boldsymbol{\varepsilon}_t = \sum_{h=0}^{\infty} \mathbf{\Psi}_h \boldsymbol{\varepsilon}_{t-h}$ 被称为0阶单整（记为 $I(0)$）或一个 $I(0)$ 过程，如果 $\mathbf{\Psi}(1) = \sum_{h=0}^{\infty} \mathbf{\Psi}_h \neq \mathbf{0}$，其中 $\mathbf{\Psi}(B) = \sum_{h=0}^{\infty} \mathbf{\Psi}_h B^h$，$B$ 是滞后算子。
(2) 一个 $K$ 维时间序列 $\mathbf{X}_t$ 被称为 $d$ 阶单整（记为 $I(d)$），如果 $(1-B)^d \mathbf{X}_t$ 是 $I(0)$ 但 $(1-B)^{d-1} \mathbf{X}_t$ 是非平稳的。

关于定义9.9，请注意以下几点：

- 显然，一个 $I(0)$ 过程是平稳的。然而，一个平稳过程不一定是 $I(0)$。参见下面的例9.9。
- $K$ 维白噪声 $\boldsymbol{\varepsilon}_t$ 是 $I(0)$。
- 为了将我们限制在真正的单整过程中，对 $I(0)$ 过程施加了条件 $\sum_{h=0}^{\infty} \mathbf{\Psi}_h \neq \mathbf{0}$。详情请再次参见例9.9。
- 如果 $\mathbf{X}_t$ 是 $I(0)$，那么 $\boldsymbol{v} + \mathbf{X}_t$ 也被认为是 $I(0)$，其中 $\boldsymbol{v}$ 是一个常数向量。
- 一个单变量过程是 $I(d)$ 意味着它有 $d$ 个单位根。

例9.9（平稳过程可能是也可能不是I(0)）假设 $X_t$ 是一个因果AR(1)过程，即 $X_t = \varphi X_{t-1} + \varepsilon_t$，其中 $|\varphi| < 1$ 且 $\varepsilon_t \sim WN(0, 1)$。那么 $X_t$ 具有MA($\infty$)表示 $X_t = \psi(B)\varepsilon_t = \sum_{h=0}^{\infty} \psi_h \varepsilon_{t-h} = \sum_{h=0}^{\infty} \varphi^h \varepsilon_{t-h}$，并且 $\sum_{h=0}^{\infty} \varphi^h = 1/(1-\varphi) \neq 0$。根据定义9.9，$X_t$ 是 $I(0)$。

令 $Y_t = \nabla X_t = X_t - X_{t-1}$。那么 $Y_t$ 是平稳的但不是 $I(0)$。实际上，

$$Y_t = \sum_{h=0}^{\infty} \varphi^h \varepsilon_{t-h} - \sum_{h=0}^{\infty} \varphi^h \varepsilon_{t-1-h} = \varepsilon_t + \sum_{h=1}^{\infty} (\varphi^h - \varphi^{h-1}) \varepsilon_{t-h} = \sum_{h=0}^{\infty} \hat{\varphi}_h \varepsilon_{t-h}$$

并且

$$\sum_{h=0}^{\infty} \hat{\varphi}_h = 1 + \sum_{h=1}^{\infty} (\varphi^h - \varphi^{h-1}) = 0.$$

实际上，既然 $X_t$ 是平稳的，就不应该对它进行差分。换句话说，一个 $d \geq 1$ 的 $I(d)$ 过程必须是非平稳的。

令 $Z_t = \sum_{h=1}^t a_h$，其中 $a_h$ 是任何 $I(0)$ 过程，例如白噪声 $\varepsilon_h$。即 $Z_t = Z_{t-1} + a_t$，并且是非平稳的。同时，$Z_t$ 的差分是 $\nabla Z_t = a_t$。因此，$Z_t$ 是一个真正的单整过程，即 $I(1)$ 过程。

例9.10（虚假回归）假设 $X_t$ 和 $Y_t$ 是两个独立的随机游走，如下所示：

$$X_t = X_{t-1} + \varepsilon_t, \varepsilon_t \sim iidN(0, 1) \text{ 且 } Y_t = Y_{t-1} + \eta_t, \eta_t \sim iidN(0, 1).$$

$X_t$ 和 $Y_t$ 都自然是 $I(1)$ 但非协整（见定义9.10）。我们现在从 $X_t$ 中抽取一个大小为300的样本，从 $Y_t$ 中抽取另一个样本，并在图9.27中展示它们。它们看起来正相关，然后我们将 $Y_t$ 对 $X_t$ 进行回归。回归结果在下面Python代码的第一个表格“OLS回归结果”中。在表格中，我们看到估计的斜率系数为0.6639，t统计量很大，为17.342（即显著），回归 $R^2$ 适中，为0.502。然而，$X_t$ 和 $Y_t$ 是独立的；因此回归 $\hat{Y}_t = 2.3623 + 0.6639\hat{X}_t$ 是虚假的。此外，图9.28和9.29所示的回归残差的时间图和ACF图清楚地表明残差序列是非平稳的。使用ADF检验，我们得到相同的结果，因为ADF检验的 $p$ 值为0.1201。这些事实也解释了回归方程是不可接受的。如果我们对 $X_t$ 和 $Y_t$ 进行差分，得到平稳的 $\nabla X_t$ 和 $\nabla Y_t$，那么将 $\nabla Y_t$ 对 $\nabla X_t$ 进行回归可以揭示两个序列之间的正确关系。见下面Python代码中的第二个表格“OLS回归结果”。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
```

![图9.27 两个独立I(1)过程的模拟样本路径](img/42fc0f5c9898c62e117bd3b08f6a4da3_326_0.png)

![图9.28 例9.10中模拟样本的回归残差时间图](img/42fc0f5c9898c62e117bd3b08f6a4da3_326_1.png)

```python
>>> from statsmodels.tsa.stattools import adfuller, kpss
>>> from statsmodels.tsa.arima_process import arma_generate_sample
>>> import statsmodels.api as sm
>>> import statsmodels.formula.api as smf
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> ar=np.array([1, -1.0])
>>> np.random.seed(1373)
>>> x= arma_generate_sample(ar=ar, ma=[1], nsample=300)
>>> y= arma_generate_sample(ar=ar, ma=[1], nsample=300)
>>> x=pd.Series(x); y=pd.Series(y)
>>> xy=pd.DataFrame({'x': x, 'y': y})
```

![图9.29 例9.10中模拟样本的回归残差ACF图](img/42fc0f5c9898c62e117bd3b08f6a4da3_327_0.png)

```python
>>> xy.plot(style=['-', ':']); plt.show()
>>> regresults = smf.ols('y ~ x', data=xy).fit()
>>> print(regresults.summary())
```

```
OLS回归结果
==============================================================================
因变量:                      y   R方:                       0.502
模型:                            OLS   调整R方:                  0.501
方法:                 最小二乘法   F统计量:                     300.7
日期:                2020年7月19日, 星期日   Prob (F统计量):           4.60e-47
时间:                        09:39:37   对数似然:                -772.86
观测数:                 300   AIC:                             1550.
残差自由度:                     298   BIC:                             1557.
模型自由度:                           1                                         
协方差类型:            非稳健                                         
==============================================================================
                 系数    标准误          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
截距          2.3623      0.400      5.900      0.000       1.574       3.150
x              0.6639      0.038     17.342      0.000       0.589       0.739
==============================================================================
Omnibus:                        4.360   Durbin-Watson:                   0.131
Prob(Omnibus):                  0.113   Jarque-Bera (JB):                4.230
偏度:                           0.290   Prob(JB):                        0.121
峰度:                       3.035   条件数:                         22.9
==============================================================================

警告:
[1] 标准误假设误差协方差矩阵被正确指定。
```

```python
>>> resid=regresults.resid
>>> resid.plot(); plt.show()
```

### 9.4.2 协整

单个经济时间序列变量可能波动剧烈。然而，经济和市场力量倾向于将许多此类变量保持在一起，形成一种均衡关系。这引出了协整的概念。

定义 9.10 设 $\mathbf{X}_t$ 是一个 $K$ 维 $I(1)$ 过程。如果存在一个向量 $\boldsymbol{\beta} \neq \mathbf{0}$，使得通过适当选择 $\boldsymbol{\beta}'\mathbf{X}_0$，$\boldsymbol{\beta}'\mathbf{X}_t$ 是平稳的，则称 $\mathbf{X}_t$ 是协整的，$\boldsymbol{\beta}$ 是协整向量，$\boldsymbol{\beta}'\mathbf{X}_t$ 是协整过程（或序列）。线性无关的协整向量的数量称为协整秩，由协整向量张成的空间称为协整空间。

关于定义 9.10 的注释：

-   通常，如果存在一个向量 $\boldsymbol{\beta} \neq \mathbf{0}$，使得 $\boldsymbol{\beta}'\mathbf{X}_t$ 是 $I(h)$ 且 $h < d$，则称一个 $I(d)$ 过程是协整的。然而，在实际应用中，最常见的情况是 $d = 1$ 且 $h = 0$。
-   由于 $\mathbf{X}_t$ 是 $I(1)$（因此是非平稳的），仅要求 $\boldsymbol{\beta}'\mathbf{X}_t$ 是平稳的。
-   如果 $\mathbf{X}_t$ 是 $I(1)$ 且 $\mathbf{A}$ 是一个满秩矩阵，那么 $\mathbf{A}\mathbf{X}_t$ 也是 $I(1)$。此外，如果 $\boldsymbol{\beta}$ 是协整向量，那么 $(\mathbf{A}^{-1})'\boldsymbol{\beta}$ 是 $\mathbf{A}\mathbf{X}_t$ 的协整向量。
-   即使 $\mathbf{X}_t$ 的一个分量是 $I(1)$ 而其余分量是 $I(0)$，多元过程 $\mathbf{X}_t$ 仍然是 $I(1)$。这样，$\mathbf{X}_t$ 中单个分量的平稳性就成为了协整的一个特例。

例 9.11（一个二维协整过程）考虑以下二维 VAR(1) 过程

$$\begin{bmatrix} X_{t1} \\ X_{t2} \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ -\varphi & 0 \end{bmatrix} \begin{bmatrix} X_{t-1,1} \\ X_{t-1,2} \end{bmatrix} + \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix}$$

其中 $(\varepsilon_{t1}, \varepsilon_{t2})' \sim \text{WN}(\mathbf{0}, \mathbf{I}_2)$ 且 $\varphi$ 是任意实数。$\mathbf{X}_t = (X_{t1}, X_{t2})'$ 显然是非平稳的，因为分量 $X_{t1}$ 是一个随机游走 $X_{t1} = X_{t-1,1} + \varepsilon_{t1}$。对 $\mathbf{X}_t$ 进行差分，我们得到

$$\nabla\mathbf{X}_t = \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix} + \begin{bmatrix} 0 & 0 \\ -\varphi & -1 \end{bmatrix} \begin{bmatrix} \varepsilon_{t-1,1} \\ \varepsilon_{t-1,2} \end{bmatrix} \text{ 且 } \mathbf{I}_2 + \begin{bmatrix} 0 & 0 \\ -\varphi & -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ -\varphi & 0 \end{bmatrix} \neq \mathbf{0}.$$

因此，$\nabla\mathbf{X}_t$ 是 $I(0)$，而 $\mathbf{X}_t$ 是 $I(1)$。现在令 $\boldsymbol{\beta} = (\varphi, 1)'$，则组合

$$\boldsymbol{\beta}'\mathbf{X}_t = \varphi X_{t1} + X_{t2} = \varphi X_{t1} - \varphi X_{t-1,1} + \varepsilon_{t2} = \varphi \varepsilon_{t1} + \varepsilon_{t2}$$

是显式平稳的。因此，二维过程 $\mathbf{X}_t$ 是协整的，其协整向量为 $\boldsymbol{\beta} = (\varphi, 1)'$。

例 9.12（一个三维协整过程）令 $\boldsymbol{\varepsilon}_t = (\varepsilon_{t1}, \varepsilon_{t2}, \varepsilon_{t3})' \sim \text{WN}(\mathbf{0}, \mathbf{I}_3)$ 且

$$\mathbf{X}_t = \begin{bmatrix} X_{t1} \\ X_{t2} \\ X_{t3} \end{bmatrix} = \begin{bmatrix} \varepsilon_{t2} + \sum_{h=1}^t \varepsilon_{h1} \\ \varepsilon_{t3} + \frac{1}{2} \sum_{h=1}^t \varepsilon_{h1} \\ \varepsilon_{t3} \end{bmatrix}.$$

首先，$\mathbf{X}_t$ 是非平稳的，因为前两个分量包含共同项 $\sum_{h=1}^t \varepsilon_{h1}$，而该项是非平稳的（见例 9.9）。其次，差分

$$\nabla \mathbf{X}_t = \begin{bmatrix} \varepsilon_{t1} + \varepsilon_{t2} - \varepsilon_{t-1,2} \\ \frac{1}{2}\varepsilon_{t1} + \varepsilon_{t3} - \varepsilon_{t-1,3} \\ \varepsilon_{t3} - \varepsilon_{t-1,3} \end{bmatrix} = \begin{bmatrix} 1 & 1 & 0 \\ \frac{1}{2} & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \\ \varepsilon_{t3} \end{bmatrix} + \begin{bmatrix} 0 & -1 & 0 \\ 0 & 0 & -1 \\ 0 & 0 & -1 \end{bmatrix} \begin{bmatrix} \varepsilon_{t-1,1} \\ \varepsilon_{t-1,2} \\ \varepsilon_{t-1,3} \end{bmatrix},$$

且

$$\begin{bmatrix} 1 & 1 & 0 \\ \frac{1}{2} & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix} + \begin{bmatrix} 0 & -1 & 0 \\ 0 & 0 & -1 \\ 0 & 0 & -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ \frac{1}{2} & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} \neq \mathbf{0}.$$

因此，$\nabla \mathbf{X}_t$ 是 $I(0)$，而 $\mathbf{X}_t$ 是 $I(1)$。此外，

$$(1, -2, 0)\mathbf{X}_t = X_{t1} - 2X_{t2} = \varepsilon_{t2} - 2\varepsilon_{t3}$$

是平稳的，因为 $(\varepsilon_{t1}, \varepsilon_{t2}, \varepsilon_{t3})' \sim \text{WN}(\mathbf{0}, \mathbf{I}_3)$，且 $\boldsymbol{\beta} = (1, -2, 0)'$ 是 $\mathbf{X}_t$ 的一个协整向量。由于 $\mathbf{X}_t$ 没有确定性成分且是非平稳的，而一阶差分 $\nabla \mathbf{X}_t$ 是平稳的，它必然具有一个随机趋势。另一方面，显然，正是共同部分 $\sum_{h=1}^t \varepsilon_{h1}$ 使得该过程非平稳。我们将部分 $\sum_{h=1}^t \varepsilon_{h1}$ 称为过程 $\mathbf{X}_t$ 的*共同随机趋势*。

### 9.4.3 格兰杰表示定理

现在我们在向量自回归框架内考虑协整问题。回顾 $K$ 维 VAR($p$) 模型

$$\mathbf{X}_t = \boldsymbol{\Phi}_1 \mathbf{X}_{t-1} + \cdots + \boldsymbol{\Phi}_p \mathbf{X}_{t-p} + \boldsymbol{\varepsilon}_t, \quad \text{即}, \quad \boldsymbol{\Phi}(B)\mathbf{X}_t = \boldsymbol{\varepsilon}_t \qquad (9.9)$$

其中 $\boldsymbol{\Phi}(z) = I_K - \boldsymbol{\Phi}_1 z - \cdots - \boldsymbol{\Phi}_p z^p$ 是 VAR 矩阵多项式。这里，由 VAR($p$) 模型 (9.9) 生成的时间序列 $\mathbf{X}_t$ 简称为 VAR($p$) 过程。

根据经验法则，Granger 和 Newbold (1974) 建议，如果 $R^2$ 大于 Durbin-Watson 统计量，则应谨慎。Phillips (1986) 为这一发现提供了理论基础，并指出只有当数据是协整的时，使用 $I(1)$ 数据进行回归才有意义。更重要的是，我们将在例 9.15 中给出一个伪回归的真实案例，并在以下小节中简要介绍协整的概念和理论。

```
>>> acf_pacf_fig(resid, both=False, lag=25)
>>> plt.show()
>>> adfuller(resid, regression='ctt')
(-3.4724, 0.1201, 0, 299,
{'1%': -4.4103, '5%': -3.8523, '10%': -3.656}, 878.2873)
>>> dxy = xy.diff(1).dropna()
>>> dxy.columns = ['dx', 'dy']
>>> dregresults = smf.ols('dy ~ dx', data=dxy).fit()
>>> print(dregresults.summary())
```

```
                            OLS Regression Results
==============================================================================
Dep. Variable:                     dy   R-squared:                       0.000
Model:                            OLS   Adj. R-squared:                 -0.003
Method:                 Least Squares   F-statistic:                   0.009652
Date:                Sun, 19 Jul 2020   Prob (F-statistic):              0.922
Time:                        13:52:03   Log-Likelihood:                -409.56
No. Observations:                 299   AIC:                             823.1
Df Residuals:                     297   BIC:                             830.5
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.0473      0.055      0.855      0.393      -0.062       0.156
dx            -0.0056      0.057     -0.098      0.922      -0.117       0.106
==============================================================================
Omnibus:                        3.083   Durbin-Watson:                   2.192
Prob(Omnibus):                  0.214   Jarque-Bera (JB):                3.159
Skew:                          -0.237   Prob(JB):                        0.206
Kurtosis:                       2.833   Cond. No.                         1.05
==============================================================================
Warnings:
[1] Standard Errors assume that the covariance matrix of
    the errors is correctly specified.
```

其可能是非平稳的。令

$$\Phi = -\Phi(1) = \Phi_1 + \cdots + \Phi_p - I_K$$

以及

$$\Gamma = -\left.\frac{d\Phi(z)}{dz}\right|_{z=1} + \Phi = 2\Phi_1 + 3\Phi_2 + \cdots + (1+p)\Phi_p - I_K.$$

利用这些记号，我们给出一个著名的条件，在该条件下平稳的VAR(p)过程是I(0)的。

**定理 9.2** 如果 $\mathbf{X}_t$ 是一个平稳的VAR(p)过程，且对所有复数 $\{z; |z| < 1\}$ 有 $\det[\Phi(z)] \neq 0$，那么 $\mathbf{X}_t$ 可以被赋予一个初始分布，使其成为I(0)过程，当且仅当 $\Phi$ 是满秩的。在这种情况下，$\mathbf{X}_t$ 没有单位根，并且

$$\mathbf{X}_t = \Psi(B)\varepsilon_t = \sum_{h=0}^{\infty} \Psi_h \varepsilon_{t-h}$$

其中 $\Psi(z) = \sum_{h=0}^{\infty} \Psi_h z^h = [\Phi(z)]^{-1}$ 在 $|z| < 1+\delta$ 时收敛，其中 $\delta > 0$。

注意，从 (9.10) 式容易看出，$\Phi$ 的满秩条件简单地意味着 $\det[\Phi(1)] \neq 0$。另一方面，如果 $\Phi$ 是降秩的，那么我们有一个协整系统。

接下来，我们首先给出矩阵 $\alpha$ 的正交补的定义，然后介绍格兰杰表示定理。

**定义 9.11** 设 $\alpha$ 是一个秩为 $r$ ($r < K$) 的 $K \times r$ 矩阵。那么 $\alpha$ 的一个正交补，记为 $\alpha_{\perp}$，是一个秩为 $(K-r)$ 的 $K \times (K-r)$ 矩阵，使得 $\alpha' \alpha_{\perp} = \mathbf{0}$。如果 $\alpha$ 是一个非奇异方阵 ($r=K$)，则定义 $\alpha_{\perp} = \mathbf{0}$。

**定理 9.3 (格兰杰表示定理)** 如果 $\mathbf{X}_t$ 是一个VAR(p)过程，且对所有复数 $\{z; |z| < 1\}$ 有 $\det[\Phi(z)] \neq 0$，那么 $\mathbf{X}_t$ 是I(1)的，当且仅当 $\Phi = \alpha \beta'$，其中 $\alpha$ 和 $\beta$ 是秩为 $r$ ($r < K$) 的满秩 $K \times r$ 矩阵，并且 $\alpha_{\perp}' \Gamma \beta_{\perp}$ 是满秩的。在这种情况下，$\nabla \mathbf{X}_t$ 和 $\beta' \mathbf{X}_t$ 可以被赋予初始分布，使其成为I(0)过程。此外，$\mathbf{X}_t$ 可以表示为

$$\mathbf{X}_t = \beta_{\perp} (\alpha_{\perp}' \Gamma \beta_{\perp})^{-1} \alpha_{\perp}' \sum_{h=1}^{t} \varepsilon_h + \Psi(B)\varepsilon_t,$$

并且满足向量误差修正方程（模型）

$$\nabla \mathbf{X}_t = \alpha \beta' \mathbf{X}_{t-1} + \sum_{h=1}^{p-1} \Gamma_h \nabla \mathbf{X}_{t-h} + \varepsilon_t \quad (9.13)$$

其中 $\Gamma_h = -(\Phi_{h+1} + \cdots + \Phi_p)$，$h = 1, 2, \cdots, p-1$。

关于格兰杰表示定理的注释：

-   它给出了一个I(1) VAR过程是协整的条件。在这种情况下，$\mathbf{X}_t$ 有时被称为秩为 $r$ 的协整过程或具有协整秩 $r$。此外，$\beta' \mathbf{X}_t$ 被称为协整序列。
-   它通过 (9.12) 式将I(1) VAR过程分解为I(1)和I(0)分量，并得到共同的随机趋势 $\alpha_{\perp}' \sum_{h=1}^t \varepsilon_h$。
-   如果 $\beta = (\beta_1, \beta_2, \cdots, \beta_r)$，那么 $\beta$ 的每个分量 $\beta_i$ ($i = 1, 2, \cdots, r$) 都是一个协整向量，并且在代数上它们是线性无关的。在这种情况下，$\beta$ 被称为协整矩阵，而 $\alpha$ 是载荷矩阵。
-   它推导出了具有协整秩 $r$ 的I(1) VAR过程的向量误差修正模型 (VECM) (9.13)。
-   有时矩阵 $\Phi$ 被称为长期影响矩阵，而 $\Gamma_h$ 是短期影响矩阵。
-   如果秩 $r = 0$，那么 $\nabla \mathbf{X}_t$ 是一个因果VAR($p-1$)过程，且 $\mathbf{X}_t$ 是非协整的；如果 $r = K$，那么根据定理 9.2，$\mathbf{X}_t$ 是一个因果VAR($p$)过程。

例 9.13 (格兰杰表示定理的应用) 考虑以下二维VAR(1)过程

$$\mathbf{X}_t = \Phi_1 \mathbf{X}_{t-1} + \varepsilon_t = \begin{bmatrix} 1-\alpha & 2\alpha \\ 0 & 1 \end{bmatrix} \begin{bmatrix} X_{t-1,1} \\ X_{t-1,2} \end{bmatrix} + \begin{bmatrix} \varepsilon_{t,1} \\ \varepsilon_{t,2} \end{bmatrix}$$

其中 $0 < \alpha < 1$ 且 $\varepsilon_t = (\varepsilon_{t1}, \varepsilon_{t2})' \sim \text{WN}(\mathbf{0}, \mathbf{I}_2)$。此时，VAR矩阵多项式为 $\Phi(z) = I_2 - \Phi_1 z$。因此，$\det[\Phi(z)] = (1-z)(1+\alpha z - z)$ 并且

$$\Phi = -\Phi(1) = \begin{bmatrix} -\alpha & 2\alpha \\ 0 & 0 \end{bmatrix}, \quad \Gamma = 2\Phi_1 - I_2 = \begin{bmatrix} 1-2\alpha & 4\alpha \\ 0 & 1 \end{bmatrix}.$$

令 $\det[\Phi(z)] = (1-z)(1+\alpha z - z) = 0$。由于 $0 < \alpha < 1$，我们得到两个根 $z = 1$ 和 $z = (1-\alpha)^{-1} > 1$。换句话说，对所有复数 $\{z; |z| < 1\}$ 有 $\det[\Phi(z)] \neq 0$。令 $\alpha = (-\alpha, 0)'$ 和 $\beta = (1, -2)'$，那么 $\Phi = \alpha \beta'$，$\alpha_{\perp} = (0, 1)'$，$\beta_{\perp} = (2, 1)'$。此外，$\alpha_{\perp}' \Gamma \beta_{\perp} = 1$。显然，格兰杰表示定理的条件得到满足，因此 $\mathbf{X}_t$ 是I(1)的。

现在考虑 $\mathbf{X}_t$ 的协整问题。不难得到

$$\nabla\mathbf{X}_t = \begin{bmatrix} X_{t1} - X_{t-1,1} \\ X_{t2} - X_{t-1,2} \end{bmatrix} = \begin{bmatrix} -\alpha(X_{t-1,1} - 2X_{t-1,2}) + \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix}. \tag{9.14}$$

因此，有 $X_{t1} - 2X_{t2} = (1 - \alpha)(X_{t-1,1} - 2X_{t-1,2}) + \varepsilon_{t1} - 2\varepsilon_{t2}$。也就是说，$Y_t = (1 - \alpha)Y_{t-1} + \eta_t$ 是一个AR(1)模型，其中 $Y_t = X_{t1} - 2X_{t2}$ 且 $\eta_t = \varepsilon_{t1} - 2\varepsilon_{t2}$。此外，由于 $0 < 1 - \alpha < 1$，$Y_t = (1 - \alpha)Y_{t-1} + \eta_t$ 是因果的。因此，$Y_t = X_{t1} - 2X_{t2}$ 具有MA($\infty$)表示

$$X_{t1} - 2X_{t2} = \sum_{h=0}^{\infty} (1 - \alpha)^h (\varepsilon_{t-h,1} - 2\varepsilon_{t-h,2}). \tag{9.15}$$

因此 $\beta'\mathbf{X}_t = X_{t1} - 2X_{t2}$ 是I(0)的，并且 $\mathbf{X}_t$ 是协整的。此外，将 (9.15) 代入 (9.14)，结果为

$$\nabla\mathbf{X}_t = \begin{bmatrix} -\alpha \sum_{h=0}^{\infty} (1 - \alpha)^h (\varepsilon_{t-h-1,1} - 2\varepsilon_{t-h-1,2}) + \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix}$$
$$= \begin{bmatrix} \varepsilon_{t1} \\ \varepsilon_{t2} \end{bmatrix} + \begin{bmatrix} -\alpha & 2\alpha \\ 0 & 0 \end{bmatrix} \begin{bmatrix} \varepsilon_{t-1,1} \\ \varepsilon_{t-1,2} \end{bmatrix} + \begin{bmatrix} -\alpha(1-\alpha) & 2\alpha(1-\alpha) \\ 0 & 0 \end{bmatrix} \begin{bmatrix} \varepsilon_{t-2,1} \\ \varepsilon_{t-2,2} \end{bmatrix} + \cdots$$

不难看出，矩阵系数的和 $\sum_{h=0}^{\infty} \Psi_h \neq \mathbf{0}$。因此，$\nabla\mathbf{X}_t$ 也是I(0)的。

显然，$\mathbf{X}_t$ 的第二个分量是一个随机游走 $X_{t2} = X_{t-1,2} + \varepsilon_{t2}$。也就是说，$X_{t2} = \sum_{h=1}^{t} \varepsilon_{h2} + X_{02}$。注意到 (9.15)，我们得到

$$X_{t1} = 2X_{t2} + \sum_{h=0}^{\infty} (1 - \alpha)^h (\varepsilon_{t-h,1} - 2\varepsilon_{t-h,2})$$
$$= 2 \sum_{h=1}^{t} \varepsilon_{h2} + \sum_{h=0}^{\infty} (1 - \alpha)^h (\varepsilon_{t-h,1} - 2\varepsilon_{t-h,2}) + 2X_{02}.$$

此外，令 $\mathbf{X}_0 = \mathbf{0}$，我们得到

$$\mathbf{X}_t = \begin{bmatrix} 2 \sum_{h=1}^{t} \varepsilon_{h2} + \sum_{h=0}^{\infty} (1 - \alpha)^h (\varepsilon_{t-h,1} - 2\varepsilon_{t-h,2}) \\ \sum_{h=1}^{t} \varepsilon_{h2} \end{bmatrix}$$
$$= \begin{bmatrix} 0 & 2 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} \sum_{h=1}^{t} \varepsilon_{h1} \\ \sum_{h=1}^{t} \varepsilon_{h2} \end{bmatrix} + \sum_{h=0}^{\infty} \begin{bmatrix} (1-\alpha)^h & -2(1-\alpha)^h \\ 0 & 0 \end{bmatrix} \begin{bmatrix} \varepsilon_{t-h,1} \\ \varepsilon_{t-h,2} \end{bmatrix}.$$

也就是说，$\mathbf{X}_t = \beta_{\perp} \alpha_{\perp}' \sum_{h=1}^t \epsilon_h + \sum_{h=0}^{\infty} \Psi_h \epsilon_{t-h}$，这正是 $\mathbf{X}_t$ 的格兰杰表示。而共同的随机趋势是 $\alpha_{\perp}' \sum_{h=1}^t \epsilon_h = \sum_{h=1}^t \epsilon_{h2}$。最后，从 (9.14) 容易得到

$$\nabla \mathbf{X}_t = \begin{bmatrix} -\alpha(X_{t-1,1} - 2X_{t-1,2}) + \epsilon_{t1} \\ \epsilon_{t2} \end{bmatrix} = \begin{bmatrix} -\alpha & 2\alpha \\ 0 & 0 \end{bmatrix} \mathbf{X}_{t-1} + \boldsymbol{\epsilon}_t = \alpha \beta' \mathbf{X}_{t-1} + \boldsymbol{\epsilon}_t,$$

这正是 $\mathbf{X}_t$ 的向量误差修正模型。

### 9.4.4 向量误差修正模型的估计

现在我们考虑如何应用定理 9.2，并在给定 $K$ 维时间序列数据的情况下估计VECM (9.13)。指定和估计VECM的步骤如下：

1.  检查数据 $\mathbf{X}_t$ 是否为I(1)。对于 $\mathbf{X}_t$ 是I(1)，要求 $\mathbf{X}_t$ 是非平稳的，且差分 $\nabla \mathbf{X}_t$ 是平稳的。在实践中，我们只需验证原始序列是非平稳的，而一阶差分序列是平稳的。
2.  检验协整。我们可以使用 `statsmodels.tsa.stattools` 模块中的函数 `coint()` 来检验数据的协整性。函数 `coint()` 实际上使用了增广恩格尔-格兰杰两步协整检验程序。注意，原假设是没有协整关系。
3.  确定VECM (9.13) 的阶数 $p$ 和协整秩 $r$。我们可以分别使用 `statsmodels.tsa.vector_ar.vecm` 模块中的函数 `select_order` 和 `select_coint_rank` 来选择阶数 $p$ 和协整秩 $r$。
4.  估计参数。在这一步，我们利用 `statsmodels.tsa.vector_ar.vecm` 模块中的类 `VECM` 来估计VECM (9.13) 中的所有参数。
5.  对残差进行诊断检验。残差自相关的Portmanteau检验统计量现在渐近服从 $\chi^2(mK^2 - K^2(p-1) - Kr)$ 分布。这里注意 $K^2(p-1) + Kr$ 实际上是 $\alpha$ 和 $\Gamma_h$ ($h=1, \cdots, p-1$) 中估计参数的数量。参见 Brüggemann 等人 (2006) 和 Lütkepohl (2005, pp345-347) 等文献。

6. 如果数据生成过程模型包含确定性项（这在实践中有时会发生），那么我们可以为观测数据建立VECM模型，如下所示：

$$\nabla \mathbf{X}_t = \boldsymbol{\alpha} \left[ \boldsymbol{\beta}' \ \boldsymbol{\eta}' \right] \begin{bmatrix} \mathbf{X}_{t-1} \ \mathbf{D}_{t-1}^{co} \end{bmatrix} + \sum_{h=1}^{p-1} \boldsymbol{\Gamma}_h \nabla \mathbf{X}_{t-h} + \mathbf{C} \mathbf{D}_t + \boldsymbol{\varepsilon}_t \quad (9.16)$$

其中，$\mathbf{D}_{t-1}^{co}$ 包含所有位于协整关系内部（或受限于协整关系）的确定性项，$\mathbf{D}_t$ 包含所有剩余的确定性项，$\mathbf{C}$ 是一个待估计的相应系数矩阵。请注意，这里假设一个特定的确定性项只出现一次，要么在 $\mathbf{D}_{t-1}^{co}$ 中，要么在 $\mathbf{D}_t$ 中。更多信息，请参阅例如 Lütkepohl (2005) 和 Johansen (1995)。

*示例 9.14（WTI原油与布伦特原油价格的协整关系）*
文件夹 Ptsadata 中的数据集“WTI-Brent”来自美国能源信息署。它包含了从1987年5月到2020年7月的西德克萨斯中质原油（WTI）和布伦特原油的月度现货价格（美元/桶）时间序列。我们对价格时间序列取对数以降低其波动性。原始时间序列和对数时间序列图分别如图 9.30 和 9.31 所示。显然，两者都是非平稳的，参见图 9.32 所示的相关图。如果我们对对数时间序列进行一阶差分，那么一阶差分后的对数时间序列就变成了平稳序列，参见图 9.33 所示的时间序列图和图 9.34 所示的相关图。换句话说，对数时间序列可以被视为 $I(1)$ 序列。

现在我们可以尝试为对数时间序列建立一个合适的VECM模型。使用 `coint` 函数，我们得到协整检验的 $p$ 值为 $1.0182 \times 10^{-5}$。也就是说，对数时间序列是协整的。我们可以通过 `select_order` 函数选择阶数 $p=2$，并通过 `select_coint_rank` 函数选择协整秩 $r=1$。此外，通过 VECM 类和 `fit` 方法，我们获得了对数时间序列的估计VECM模型，结果见以下代码中的表格。最后，我们对VECM残差序列进行诊断检验。比较图 9.32 所示的对数时间序列相关图与图 9.35 所示的VECM残差序列相关图，我们看到图 9.32 是典型的二维非平稳序列相关图；然而，图 9.35 是二维白噪声的相关图。更重要的是，图 9.36 所示的VECM残差序列的 portmanteau 检验 $p$ 值图表明，所有 $p$ 值都大于 0.05，因此估计的VECM模型是充分的。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> from statsmodels.tsa.stattools import coint, adfuller, kpss
>>> from statsmodels.tsa.vector_ar.vecm \
    import VECM, coint_johansen, select_coint_rank, select_order
>>> from PythonTsa.plot_multi_ACF import multi_ACFfig
>>> from PythonTsa.plot_multi_Q_pvalue import MultiQpvalue_plot
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_336_0.png)

图 9.30 WTI和布伦特原油价格时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_336_1.png)

图 9.31 WTI和布伦特原油对数价格时间序列图

```python
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> bwoil=pd.read_csv(dtpath + 'WTI-Brent.csv')
# By default, header=0 in pd.read_csv
>>> dates=pd.date_range('1987-05', periods=len(bwoil),freq='M')
>>> bwoil.index=dates
>>> bwoil.plot(style=['-', ':']); plt.show()
>>> logbw=np.log(bwoil)
>>> logbw.columns=['LBrent', 'LWTI']
>>> logbw.plot(style=['-', ':']); plt.show()
>>> multi_ACFfig(logbw, nlags=18)
>>> plt.show()
# the 2 results below have been edited.
>>> adfuller(logbw.LWTI, regression='c')
(-1.666959, 0.448211, 4, 394, {'1%': -3.4471, '5%': -2.8689,
 '10%': -2.5707}, -723.0741)
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_337_0.png)

图 9.32 WTI和布伦特原油对数价格相关图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_337_1.png)

图 9.33 WTI和布伦特原油对数价格差分后的时间序列图

```python
>>> adfuller(logbw.LBrent, regression='c')
(-1.5777887, 0.494741, 4, 394, {'1%': -3.4471, '5%': -2.8689,
 '10%': -2.5707}, -693.6955)
>>> dlogbw=logbw.diff(1).dropna()
>>> dlogbw.columns=['DLBrent', 'DLWTI']
>>> dlogbw.plot(style=['-', ':']); plt.show()
>>> multi_ACFfig(dlogbw, nlags=18)
>>> plt.show()
>>> coint(logbw.LWTI, logbw.LBrent, trend='c')
(-5.62099238958, 1.0182223032005589e-05,
array([-3.92416899, -3.35152508, -3.05512345]))
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_338_0.png)

图 9.34 WTI和布伦特原油对数价格差分后的相关图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_338_1.png)

图 9.35 WTI和布伦特原油对数价格VECM残差相关图

## 9.4 协整与格兰杰表示定理

333

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_339_0.png)

图 9.36 WTI和布伦特原油对数价格VECM残差的 portmanteau 检验 *p* 值

pyTSA_CointegrationOil

```python
>>> selord=select_order(data=logbw,maxlags=10,deterministic='co')
>>> selord.selected_orders
{'aic': 2, 'bic': 1, 'hqic': 2, 'fpe': 2}
>>> scr=select_coint_rank(logbw, det_order=0, k_ar_diff=2)
>>> print(scr.summary())
Johansen cointegration test using trace test statistic
with 5% significance level
=============================================
r_0 r_1 test statistic critical value
---------------------------------------------
  0   2            28.20            15.49
  1   2             3.031             3.841
---------------------------------------------
>>> scr.rank
1
>>> vecmod=VECM(endog=logbw, k_ar_diff=2, coint_rank=1,
                deterministic='co')
>>> vecmfit=vecmod.fit()
>>> print(vecmfit.summary())
Det. terms outside the coint. relation & lagged endog. parameters
for equation LBrent
=================================================================
                coef    std err          z      P>|z|    [0.025    0.975]
-----------------------------------------------------------------
const          0.0054      0.037      0.148      0.882    -0.066     0.077
L1.LBrent      0.1513      0.166      0.911      0.362    -0.174     0.477
L1.LWTI        0.1751      0.174      1.005      0.315    -0.166     0.517
L2.LBrent     -0.0630      0.165     -0.382      0.702    -0.386     0.260
L2.LWTI       -0.0899      0.173     -0.521      0.603    -0.428     0.248
Det. terms outside the coint. relation & lagged endog. parameters
for equation LWTI

==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.0577      0.035      1.649      0.099      -0.011       0.126
L1.LBrent      0.1568      0.159      0.988      0.323      -0.154       0.468
L1.LWTI        0.1611      0.167      0.967      0.333      -0.165       0.488
L2.LBrent      0.0610      0.157      0.388      0.698      -0.248       0.370
L2.LWTI       -0.1713      0.165     -1.039      0.299      -0.494       0.152
==============================================================================
```

方程 LBrent 的载荷系数（alpha）

```python
==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ecl            0.0094      0.088      0.107      0.915      -0.163       0.182
==============================================================================
```

方程 LWTI 的载荷系数（alpha）

```python
==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
ecl            0.1372      0.084      1.630      0.103      -0.028       0.302
==============================================================================
```

载荷系数列1的协整关系

```python
==============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
beta.1         1.0000          0          0      0.000       1.000       1.000
beta.2        -1.1103      0.017    -65.910      0.000      -1.143      -1.077
==============================================================================
```

```python
>>> vecmresid=vecmfit.resid
>>> multi_ACfig(vecmresid, nlags=18)
>>> plt.show()
>>> q,p=MultiQpvalue_plot(vecmresid,p=3,q=0,noestimatedcoef=10,
                        nolags=24)
>>> plt.show()
#noestimatedcoef=K**2*(p-1)+K*r=2**2*2+2*1=10
>>> vecmfit.sigma_u
array([[0.0091748 , 0.00836409],
       [0.00836409, 0.00837841]])
#Estimates of white noise process covariance matrix
```

关于协整和VECM的更多信息，读者可以参考 Pfaff (2008)、Lütkepohl (2005)、Johansen (1996)、Phillips and Ouliaris (1990)、Engle and Granger (1987) 等文献。

### 9.4.5 虚假回归与非协整的真实案例

我们经常模拟这样的两个时间序列，其中一个对另一个的回归是虚假的。然而，在本小节中，我们将分析一个虚假回归和非协整的真实案例。

示例 9.15（虚假回归与非协整的真实案例）文件夹 Ptsadata 中的数据集“USmacroInRate”来自美联储圣路易斯联邦储备银行。它包含两个美国季度宏观经济变量和两个利率，如下所示：

-   **rgnp**：美国实际国民生产总值（GNP），以十亿链式2005美元计价，并经过季节性调整。
-   **tb3m**：美国3个月期国库券利率，通过季度内月度利率的简单平均获得。
-   **gs10**：美国10年期固定期限利率，其获取方法与tb3m相同。
-   **m1sk**：美国M1货币存量，由月度数据的平均值获得，以十亿美元计价，并经过季节性调整。

采样期从1959年第一季度到2012年第二季度。这四个变量构成了一个小型的货币系统。Tsay（2014，第5章）对它们进行了协整分析。这里我们不重复相同的分析，而是进行一些略有不同且有趣的分析。为了使这些数据的量级一致并降低波动性，我们对`rgnp`和`m1sk`取对数，得到数据集`lrgnp`和`lm1sk`。图9.37展示了四个序列`lrgnp`、`tb3m`、`gs10`和`lm1sk`的时间序列图。我们看到`lrgnp`和`lm1sk`具有非常相似的上升趋势模式，而`tb3m`和`gs10`是另外两个具有相似变化趋势的序列。很容易理解，`lrgnp`代表经济增长，`lm1sk`反映储蓄状况。它们的时间序列图似乎表明，`lm1sk`随着`lrgnp`的增长而增加。因此，我们可以将`lm1sk`对`lrgnp`进行回归。回归结果如下表第一个“OLS回归结果”所示，且回归模型看起来是合适的。但是，通过ADF和KPSS检验，发现残差序列具有单位根且是非平稳的，因为ADF和KPSS检验的p值分别为0.5212和0.0138，此外，参见图9.38所示的残差序列时间图。因此，回归结果是不可接受的。现在我们要看看这两个序列是否协整。使用协整检验函数`coint`，我们得到协整检验的p值为0.3676，并注意到原假设是不存在协整关系。结果表明这两个变量是非协整的。这说明估计的回归模型是一个伪回归模型。此外，如果我们对两个序列进行一阶差分，差分后的序列分别记为`dlrgnp`和`dlm1sk`，那么通过ADF和KPSS检验，差分后的序列都是平稳的，即`lrgnp`和`lm1sk`都是I(1)。注意，将`dlm1sk`对`dlrgnp`进行回归的结果向我们揭示了真相。参见下面第二个“OLS回归结果”表，其中`dlrgnp`系数估计的p值为0.197。这意味着该系数的估计值实际上为零。这个结果清楚地表明，在美国经济体系中，尽管它们的时间序列图如此相似，但经济增长对储蓄的影响非常小。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import statsmodels.formula.api as smf
```

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_1.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_2.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_3.png)

图9.37 四个美国季度宏观经济和利率变量的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_4.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_5.png)

图9.38 两个美国季度宏观经济变量模型残差的时间序列图

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_342_6.png)

## 9.4 协整与格兰杰表示定理

```python
>>> from statsmodels.tsa.stattools import coint, adfuller, kpss
>>> import statsmodels.api as sm
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> usm=pd.read_table(dtpath + 'USmacronInRate.txt',
                      sep='\s+', header=0)
>>> usm=usm[['rgnp', 'tb3m', 'gs10', 'm1sk']]
>>> timeindex=pd.date_range('1959-01',periods=len(usm),freq='QS')
>>> usm.index = timeindex
>>> usm.rgnp=np.log(usm.rgnp)
>>> usm.m1sk=np.log(usm.m1sk)
>>> usm.columns=['lrgnp', 'tb3m', 'gs10', 'lm1sk']
>>> fig=plt.figure()
>>> usm.lrgnp.plot(ax= fig.add_subplot(221))
>>> plt.title('Log of the U.S. real GNP')
>>> usm.lm1sk.plot(ax= fig.add_subplot(222))
>>> plt.title('Log of the U.S. M1 money stock')
>>> usm.tb3m.plot(ax= fig.add_subplot(223))
>>> plt.title('Rate of U.S. 3-month treasury bills')
>>> usm.gs10.plot(ax= fig.add_subplot(224))
>>> plt.title('U.S. 10-year constant maturity interest rate')
>>> plt.show()
>>> olsres = smf.ols('usm.lm1sk ~ usm.lrgnp', data=usm).fit()
>>> print(olsres.summary())
```

```
                        OLS Regression Results                        
==============================================================================
Dep. Variable:              usm.lm1sk   R-squared:                       0.969
Model:                            OLS   Adj. R-squared:                  0.968
Method:                 Least Squares   F-statistic:                     6521.
Date:                Sun, 16 Aug 2020   Prob (F-statistic):           3.52e-161
Time:                        00:32:25   Log-Likelihood:                 102.52
No. Observations:                 214   AIC:                            -201.0
Df Residuals:                     212   BIC:                            -194.3
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -9.0752      0.190    -47.673      0.000      -9.450      -8.700
usm.lrgnp      1.7396      0.022     80.753      0.000       1.697       1.782
==============================================================================
Omnibus:                       67.306   Durbin-Watson:                   0.019
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               16.637
Skew:                           0.400   Prob(JB):                     0.000244
Kurtosis:                       1.893   Cond. No.                         166.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of
    the errors is correctly specified.
```

```python
>>> olsresid=olsres.resid
>>> olsresid.plot(); plt.show()
# the 3 results below have been edited.
>>> adfuller(olsresid, regression='ct')
(-2.1443, 0.5212, 2, 211,
{'1%': -4.0023, '5%': -3.4315, '10%': -3.1394}, -1023.6568)
>>> kpss(olsresid, regression='ct', nlags='auto')
(0.2059, 0.0138, 9,
{'10%': 0.119, '5%': 0.146, '2.5%': 0.176, '1%': 0.216})
>>> coint(usm.lrgnp, usm.lm1sk, trend='c')
(-2.3120, 0.3676, array([-3.9486, -3.3650, -3.0644]))
>>> dusm=usm.diff(1).dropna()
>>> dusm.columns=['dlrgnp', 'dtb3m', 'dgs10', 'dlm1sk']
# the 4 results below have been edited.
>>> kpss(dusm.dlrgnp, regression='c', nlags='auto')
(0.3868, 0.0828, 6,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> adfuller(dusm.dlrgnp, regression='c')
(-7.0630, 5.1660e-10, 1, 211,
{'1%': -3.4617, '5%': -2.8753, '10%': -2.5741}, -1333.0989)
>>> kpss(dusm.dlm1sk, regression='c', nlags='auto')
(0.1415, 0.1, 8,
{'10%': 0.347, '5%': 0.463, '2.5%': 0.574, '1%': 0.739})
>>> adfuller(dusm.dlm1sk, regression='c')
(-3.4354, 0.0098, 11, 201,
{'1%': -3.4633, '5%': -2.8760, '10%': -2.5745}, -1253.0813)
>>> olsres2=smf.ols('dusm.dlm1sk ~ dusm.dlrgnp', data=dusm).fit()
>>> print(olsres2.summary())
```

```
                        OLS Regression Results                        
==============================================================================
Dep. Variable:          dusm.dlm1sk   R-squared:                       0.008
Model:                            OLS   Adj. R-squared:                  0.003
Method:                 Least Squares   F-statistic:                     1.678
Date:                Wed, 27 Oct 2021   Prob (F-statistic):              0.197
Time:                        07:03:42   Log-Likelihood:                625.39
No. Observations:                 213   AIC:                           -1247.
Df Residuals:                     211   BIC:                           -1240.
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.0141      0.001     12.042      0.000       0.012       0.016
dusm.dlrgnp   -0.1297      0.100     -1.295      0.197      -0.327       0.068
==============================================================================
Omnibus:                       41.089   Durbin-Watson:                   0.719
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               93.611
Skew:                           0.885   Prob(JB):                     4.71e-21
Kurtosis:                       5.723   Cond. No.                         113.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix
    of the errors is correctly specified.
```

在本章中，我们讨论了时间序列分析中的一些高级主题，包括随机趋势和季节性的概念、单位根检验、平稳性检验、协整概念以及格兰杰表示定理。我们还分析了回归分析中的伪回归现象。人们相信

## 问题

**9.1** 解释时间序列 $X_t = \sum_{i=1}^t \varepsilon_i$（其中 $\varepsilon_i \sim \text{WN}(0, \sigma^2)$）具有随机趋势。

**9.2** 分别使用 Python 从平稳季节性 AR 过程 $X_t = 0.2X_{t-12} + \epsilon_t$（即月度序列）和季节性随机游走 $X_t = X_{t-12} + \epsilon_t$ 中生成一个大小为 720 的样本。然后 (1) 绘制两个模拟样本的季节性图，可以得出什么结论？(2) 分别检验两个模拟样本的季节性子序列连接序列的平稳性。

**9.3** 使用函数 `simulSBM()` 但不运行 `pd.DataFrame()` 来重现图 9.20。

**9.4** 像 $X_t = 0.3X_{t-4} + \varepsilon_t$，$\varepsilon_t \sim \text{WN}(0, 1)$ 这样的平稳季节性时间序列是否具有随机季节性？为什么？

**9.5** 给定时间序列 $Y_t = 0.1 - 0.2t + X_t$，其中 $X_t$ 是平稳的，那么一阶差分序列 $\nabla Y_t = -0.2 + \nabla X_t$，并且由于 $\nabla X_t$ 仍然是平稳的，所以 $\nabla Y_t$ 是平稳的。现在回答问题：$Y_t$ 是差分平稳的吗？

**9.6** 在 Ptsadata 文件夹中有一个时间序列数据集 “RwalkwDrift0.3”。如果绘制其时间序列图，我们可以观察到时间序列中似乎存在线性上升趋势。现在尝试使用线性模型 $X_t = \alpha + \beta t + \varepsilon$ 拟合趋势，然后分析回归结果，并检查残差序列。

**9.7** 证明公式 (9.6) 成立。

**9.8** 对示例 9.7 中数据的对数序列进行 Phillips-Perron（单位根）检验，并将你的结果与示例 9.7 的结果进行比较。（提示：Phillips-Perron 检验的 Python 函数可以在 ‘arch’ 包中找到。）

**9.9** 假设 $Y_t$ 是 $I(0)$。证明 $X_t = a + bt + Y_t$ 是 $I(1)$。$Z_t = a + bt^2 + Y_t$ 是 $I(2)$ 过程吗？为什么？

**9.10** 验证 $Y_t = \sum_{h=1}^t X_h$ 是 $I(1)$，其中 $X_h$ 是示例 9.9 中定义的因果 AR(1) 过程。

**9.11** 找出示例 9.11 中二维协整过程的共同随机趋势。

**9.12** 考虑示例 9.13 中的二维 VAR(1) 过程，证明公式 (9.14) 和 $X_{t1} - 2X_{t2} = (1 - \alpha)(X_{t-1,1} - 2X_{t-1,2}) + \varepsilon_{t1} - 2\varepsilon_{t2}$ 都成立。

**9.13** 检查示例 9.15 中的序列 `lrgnp` 是否具有确定性趋势和随机趋势。

**9.14** 在示例 9.15 中，我们已经知道序列 `lrgnp` 和 `lm1sk` 尽管其时间图模式非常相似，但它们是非协整的。现在分析序列 `tb3m` 和 `gs10` 的协整问题。

## 第10章
用于时间序列分析的现代机器学习方法

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_347_0.png)

人工智能（AI）在过去几十年中取得了相当大的成就，AI 方法已被提出作为统计方法在时间序列预测和分类方面的替代方案。本章介绍了这方面的最新进展，包括人工神经网络和深度学习、Google 的 TensorFlow 等。现在 Python 包 Keras 已经成为 TensorFlow 的一个前端模块。我们还讨论了如何使用 TensorFlow 并编写 Python 代码来实现时间序列预测。

## 10.1 引言

在本节中，我们简要介绍什么是人工智能（AI）及其发展历史，然后我们简要了解用于时间序列分析（包括预测和分类）的新兴 AI 方法。

### 10.1.1 人工智能简史

人们普遍认为 *人工智能*（AI）一词是由 J. McCarthy（1927–2011）在 1955 年提出的。后来，在 1956 年夏天，J. McCarthy、M. Minsky、N. Rochester 和 C. Shannon 在美国新罕布什尔州汉诺威的达特茅斯学院组织了一个为期 2 个月的 AI 研讨会，这标志着人工智能已成为一个独立的学科。J. McCarthy 因其对 AI 的贡献而获得了 1971 年的图灵奖。那么，什么是人工智能？McCarthy（2007）指出：

它是使智能机器，特别是智能计算机程序的科学和工程。它与使用计算机理解人类智能的类似任务有关，但 AI 不必局限于生物学上可观察的方法。

尽管由于 AI 涉及如此多的领域，不同的人对 AI 有不同的看法，但这个定义给出了一个清晰且易于理解的 AI 陈述。此外，请注意 *机器学习*（ML）是 AI 的一个子领域，而 *深度学习*（DL）是机器学习的一个分支。为了更好地理解，下面给出了机器学习和深度学习的定义。机器学习是使机器（计算机）在没有明确编程的情况下行动和思考的科学和工程，也就是说，它允许机器通过分析、自我训练、观察和经验来人性化且理性地处理新情况。机器学习的名称首次由 A. Turing 在他 1950 年的论文 “computing machinery and intelligence” 中引入。深度学习是研究如何利用（深层或多层）*人工神经网络* 来实现机器学习的过程。从技术上讲，深度学习使机器学习数据的适当表示，以便这些表示可用于得出结论。人工神经网络的概念以及深度学习的更多细节将在第 10.2 节和第 10.3 节中讨论。关于 AI、ML 和 DL 之间的差异，例如参见（Mueller and Massaron 2019）。此外，我们应该知道 *统计学习* 是一种以机器学习为考量的统计学。它是 AI 领域中一套强大且不可或缺的工具。同时，AI 也依赖于许多其他学科，如认知科学、计算机科学、神经科学、优化理论等。关于统计学习的更多内容，读者可以参考 Hastie et al. (2017)、James et al. (2017) 等。

在相当长的一段时间里，许多研究人员相信，类人 AI 可以通过让程序员手工制作足够大的显式规则集来处理知识来实现。这种方法被称为 *符号 AI*，从 1950 年代到 1980 年代末一直是 AI 领域的主流范式。它在 1980 年代 *专家系统* 蓬勃发展期间达到了顶峰。然而，事实证明，为解决更复杂、模糊的问题（如语音识别、图像分类或语言翻译）制定显式规则是困难的。机器学习应运而生，成为 AI 的一种新方法。此外，尽管机器学习直到 1990 年代才开始蓬勃发展，但它已迅速成为 AI 最成功的分支。与此同时，大量的科学方法被应用于 AI 领域，包括各种各样的数理统计技术。这极大地促进了 AI 以及机器学习的发展。

在这个世纪，几乎到处都有非常大的数据集可用，并且出现了大量新的 AI 技术。因此，AI 在过去二十年中发展得更快。特别是，深度学习方法在 AI 中带来了重大突破。AI 的各个分支正变得越来越融合。许多 AI 应用已深深嵌入许多行业的基础设施中，AI 本身已成为一个产业。AI 对人类日常生活的影响越来越大。

关于 AI 以及机器学习的定义和历史的更多细节，读者可以参见 Russell and Norvig (2016, 2021)、Nilsson (2010) 和 McCarthy (2007) 等。

### 10.1.2 时间序列分析中的人工智能

1990 年代见证了越来越多的研究工作投入到使用 AI 方法进行时间序列预测的领域。例如，Zhang et al. (1998) 概述了截至 1998 年用于时间序列预测的人工神经网络方法。Hochreiter and Schmidhuber (1997) 首次介绍了长短期记忆（LSTM）算法，并讨论了 LSTM 的优点和局限性。LSTM 是一种高效的、基于梯度的神经网络算法，至今仍用于时间序列预测。在过去的二十年里，随着深度学习技术的出现，用于时间序列分析的无监督学习新方法得到了极大的发展。关于这个领域已经出现了大量的文献。以下仅是几个最新的例子。

Gamboa (2017) 总结了深度学习技术在时间序列预测、分类以及异常检测方面的应用，并指出深度学习方法对时间序列分析领域有大量贡献。深度学习方法往往是 “黑盒” 模型，它们没有阐明如何利用实际场景中存在的全部输入。Lim et al. (2020) 提出了一种新颖的基于注意力的深度学习架构，称为时间融合转换器（TFT）。它将高性能的多范围预测与对时间动态的可解释洞察相结合。为了学习不同尺度的时间关系，TFT 使用循环层进行局部处理，使用可解释的自注意力层处理长期依赖关系。TFT 还利用专门的组件来选择相关特征，并使用一系列门控层来抑制不必要的组件，从而在各种场景中实现高性能。使用各种真实世界的数据集，Lim et al. (2020) 表明 TFT 实现了最先进的预测性能。关于 AI 时间序列预测的更多细节，参见 Lim et al. (2020)、Rangapuram et al. (2018) 和 Gamboa (2017) 等。

传统的统计时间序列分析通常很少关注分类问题。然而，在 AI 领域解决分类问题至关重要，因为许多 AI 应用都与分类有关。自然地，时间序列分类（TSC）在 AI 应用中也非常重要。但 AI 时间序列分类是一个年轻且具有挑战性的领域。Fawaz et al. (2019) 给出了用于 TSC 的深度学习方法的综述，并指出只有少数 TSC 算法考虑了深度神经网络来执行此 TSC 任务，这令人惊讶，因为深度学习在其他领域（如计算机视觉、文本文档分类和语音识别）已经取得了非常成功的应用。通过在 97 个时间序列数据集上训练 8730 个深度学习模型，Fawaz et al. (2019) 进行了迄今为止最详尽的深度神经网络用于时间序列分类的实证研究。

迄今为止的TSC研究。结果表明，深度学习能够实现当前TSC领域的最先进性能。此外，Fons等人（2020）指出，数据增强方法已在计算机视觉的分类任务中得到广泛应用并取得了巨大成功；然而，它们在TSC中的应用仍处于早期阶段。随后，Fons等人（2020）使用两种最先进的深度学习模型评估了应用于股票数据集的几种增强方法。结果表明，当与交易策略结合使用时，几种数据增强方法能显著提升金融表现。关于AI时间序列分类的更多细节，感兴趣的读者可以参考Fawaz等人（2019）；Fons等人（2020）及其参考文献，以及Guennec等人（2016）等。

简而言之，AI领域的时间序列分析包括预测、分类、异常检测、聚类（参见Maharaj等人（2019）及其参考文献）等。通过AI方法进行时间序列分析既具挑战性又前景广阔、引人入胜且值得考虑。同时，另一个值得关注的重要方法是将统计方法与AI技术相结合来分析时间序列，以获得更好的性能。

## 10.2 人工神经网络

本节首先简要介绍人工神经网络的起源和历史，然后详细描述人工神经网络模型。

### 10.2.1 人工神经网络的发展

人工神经网络的概念源于McCulloch和Pitts（1943），该工作现在被普遍认为是人工智能领域的开创性工作。这篇开创性的文章描述了一种用于智能的简化神经网络架构，并迅速成为人工神经网络研究的基础性著作，尽管其中描述的神经元与真实的生物神经元相比被大大简化了。现在对人工神经网络有各种定义，它们倾向于被简称为神经网络或神经网络模型。人工神经网络的其他名称包括连接主义模型、神经计算（模型）和并行分布式处理（模型）。其核心在于，人工神经网络是一个模拟人脑或其他生物大脑与现实世界物体交互的（数学）模型。从技术上讲，人工神经网络是由自适应简化处理单元组成的、大规模并行互连的网络。其组织结构可以模拟生物神经系统与现实世界物体的交互。这些（处理）单元也被称为（人工）神经元，在数学和统计学中有时也称为节点。自1943年以来，人工智能和统计学的研究者一直对神经网络的特性感兴趣，例如它们进行分布式计算、容忍噪声输入、学习等能力。

从20世纪40年代到60年代，除了McCulloch和Pitts（1943）之外，还有一系列关于神经网络的工作，以下是几个重要的例子：

- 1949年，D. Hebb提出了一种修改神经元间连接强度的简单更新规则。他的规则，现在称为*赫布学习*，至今仍是一个有影响力的模型。
- 1950年，M. Minsky和D. Edmonds建造了第一台神经网络计算机，模拟了一个由40个神经元组成的网络。
- 1957年，F. Rosenblatt发明了他的感知机，它有一个简单的学习算法，可以将图像分类到不同类别。尽管感知机存在局限性，但它已被公认为深度学习神经网络的先驱。此外，F. Rosenblatt不仅在1962年的著作《神经动力学原理：感知机与大脑机制理论》中详细描述了感知机，还提出了大脑机制的理论。
- 早在20世纪60年代，用于多层神经网络的反向传播学习算法就被发明了。例如，参见（Bryson and Ho 1969）。反向传播方法在参数空间中实现梯度下降（一种数学优化方法），以最小化输出误差，是深度学习领域的一个关键算法。1970年，S. Linnainmaa创建了一种现代类型的反向传播方法，它对离散稀疏神经网络非常高效。例如，参见（Schmidhuber 2015）。有趣的是，它在20世纪80年代中期被研究人员重新发现。
- 1965年，A. Ivakhnenko和V. Lapa发表了《控制论预测装置》，介绍了第一个通用的、可工作的监督式深度前馈多层感知机学习算法。这被认为是深度学习神经网络领域的开创性工作。

然而，从20世纪70年代到80年代中期，神经网络研究处于低潮期，其研究资金几乎降至零，部分原因是M. Minsky和S. Papert在他们1969年的著作《感知机》中指出了单个人工神经元的计算局限性。此外，要进行神经网络应用，我们需要好的算法、大型数据集和更快的计算机。但是，在那个时期这些条件无法满足。而且，反向传播算法似乎被遗忘了。尽管如此，少数不屈不挠的连接主义者坚持研究神经网络模型和应用。以下仅举三个例子：

- Fukushima（1980）首次提出了受神经生理学见解启发的卷积神经网络（CNN）架构（称为neocognitron），现在CNN被广泛用于计算机视觉。
- J. Hopfield在他1982年的文章《具有涌现集体计算能力的神经网络与物理系统》中引入了一种现在称为Hopfield网络的神经网络。
- Ackley等人（1985）对M. Minsky和S. Papert广为接受的观点（即神经网络不可能有学习算法）提出了一个反例。

1986年标志着人工神经网络的回归。G. Hinton、D. Touretzky和T. Sejnowski在那一年于卡内基梅隆大学组织了第一届连接主义暑期学校。几个不同的研究小组重新发明了反向传播学习算法。例如，在《自然》杂志上，D. Rumelhart、G. Hinton和R. Williams发表了论文《通过反向传播误差学习表示》，其中详细介绍了反向传播算法。参见Rumelhart等人（1986）。此外，由D. Rumelhart和J. McClelland编辑的两卷本《并行分布式处理》出版了。所有这些都重新点燃了研究人员对神经网络的热情。从那时起，在开发新的神经网络学习算法以及将其应用于各个领域方面取得了许多重要进展。这里我们仅举几例：

- Hornik等人（1989）以及Hecht-Nielsen（1989）表明，一个具有足够隐藏节点的单隐藏层神经网络可以以任意精度逼近任何多元连续函数。
- 1990年，Y. LeCun等人在《神经信息处理系统进展》上发表了《使用反向传播网络进行手写数字识别》。这是第一篇关于使用反向传播算法训练卷积神经网络以完成手写数字低分辨率图像分类任务的文章。
- 为了克服反向传播算法中的梯度消失问题，Schmidhuber（1992）使用无监督预训练来训练一堆循环神经网络，以促进非常深的循环神经网络中的监督学习。
- 1995年，A. Bell和T. Sejnowski发表了《一种用于盲分离和盲解卷积的信息最大化方法》，描述了一种用于独立成分分析（ICA）的无监督学习算法。ICA为盲源（语音）分离问题提供了解决方案，并已在许多应用中使用。
- 如第10.1.2节所述，Hochreiter和Schmidhuber（1997）首次引入了LSTM循环神经网络，它擅长学习长期依赖关系，已成为深度学习的关键算法之一。
- Hinton等人（2006）介绍了一种新颖且快速的训练深度神经网络的算法，通过逐层预训练一个隐藏层，并比较了各种学习算法的错误率。他们使一个深度神经网络能够以最先进的精度（>98%）识别手写数字。后来，“深度学习”一词几乎在所有地方都变得流行起来，深度学习技术已被大规模应用于不同领域。
- Glorot等人（2011）表明，如果隐藏层由激活函数ReLU（参见第10.2.2节）组成，那么非常深的神经网络的监督训练会快得多。

围棋是一种起源于古代中国的棋盘游戏，至今在许多地区，尤其是东亚，仍然非常流行。棋盘有 $19 \times 19 = 361$ 个交叉点，围棋的总步数极其庞大。2016年3月，韩国围棋18次世界冠军李世石与DeepMind的AlphaGo进行了一场五局对决并落败。AlphaGo使用深度学习网络来评估棋盘局面和可能的走法。因此，AlphaGo成为第一个击败人类围棋世界冠军的人工智能程序。但AlphaGo是事先被告知游戏规则的。2019年，DeepMind的MuZero取代了AlphaGo以及AlphaZero。此外，2020年12月23日发表在《自然》杂志上的一篇文章描述了MuZero，这是在追求通用算法道路上迈出的重要一步。MuZero能够掌握围棋、国际象棋、将棋和Atari游戏，而无需被告知规则，这得益于它在未知环境中规划制胜策略的能力。欲了解更多详情，感兴趣的读者可以参考DeepMind的主页：[https://deepmind.com/](https://deepmind.com/)。

### 10.2.2 神经网络模型

自20世纪40年代以来，通过对生物神经系统的探究，研究人员提出了多种类型的神经网络模型。首先，让我们来看一个人工神经网络的基础单元，即神经元模型或人工神经元，通常简称为神经元。观察图10.1，我们可以发现一个神经元模型由以下关键组件构成：

-   一个输入向量 $X = (x_1, x_2, \cdots, x_n)'$，代表神经元接收到的外部信息或信号。
-   一个相应的权重（强度或参数）向量 $W = (w_1, w_2, \cdots, w_n)'$ 和一个常数 $b$，代表偏置。

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_353_0.png)

![](img/42fc0f5c9898c62e117bd3b08f6a4da3_354_0.png)

图 10.2 多层前馈神经网络模型示意图

-   输入信号的加权和 $s = \sum_{i=1}^{n} w_i x_i + b$，这意味着输入信息被神经元进行了预处理。这个和通常被称为*净输入*。
-   一个函数 $y = f(s)$，称为*激活函数*。它可以被视为神经元的决策机制。其值是决策的结果，可以简称为*激活值*。目前已经有一些广泛使用的激活函数，例如sigmoid函数 $\text{sigmoid}(s|a) = 1/(1 + e^{-as})$，其中 $a$ 是其斜率参数，我们通常令 $a = 1$；双曲正切函数 $\tanh(s) = (1 - e^{-2s})/(1 + e^{-2s})$；ReLU（修正线性单元）函数 $\text{ReLU}(s) = \max(s, 0)$；Swish函数 $\text{swish}(s|a) = s/(1 + e^{-as})$ 等等。注意，激活函数的值也是神经元的输出值，可以传递给其他神经元。

一个神经网络由许多相互连接的神经元组成。这些神经元在神经网络的每一层中按固定顺序排列。第一层是输入层，接收外部信息；最后一层是输出层，传递神经网络做出的决策；输入层和输出层之间的所有层都称为隐藏层。注意，神经网络的每一层可能有不同数量的神经元。图10.2展示了一个具有两个隐藏层的前馈神经网络。此外，一个神经网络可以被视为一个向量值函数 $(y_1, \cdots, y_m) = (g_1(X), \cdots, g_m(X))$，其中 $X$ 是输入向量。神经网络的功能由其网络架构或结构以及神经元的机制决定，而网络的架构主要由其神经元数量、层数以及神经元之间的互连类型构成。已经存在多种类型的神经网络，例如前馈神经网络（FNNs）、至少有一个反馈回路的循环神经网络（RNNs）以及卷积神经网络（CNNs）。这里我们将详细描述FNNs，对于其他类型的神经网络，读者可以参考Chollet (2021)、Aggarwal (2018) 和 Goodfellow et al. (2016) 等文献。

前馈神经网络是一种简单但有用的神经网络架构。如图10.2所示，其信息（或信号）流是单向的，没有反馈。现在我们有一个具有 $K-1$ 个隐藏层的FNN，其中输入层和输出层分别表示为第0层和第 $K$ 层，并假设输入向量为 $X = (x_1, x_2, \cdots, x_n)'$；输出向量为 $Y = (y_1, y_2, \cdots, y_m)'$，第 $i$ 层（$1 \le i \le K$）中神经元 $j$ 的权重向量为 $W_j^{(i)} = (w_{j1}^{(i)}, w_{j2}^{(i)}, \cdots, w_{jn_i}^{(i)})$，其中 $n_i$ 是第 $i-1$ 层的神经元数量，且 $n_{K+1} = m$。注意 $W_j^{(i)}$ 是一个行向量，那么我们可以将网络写为

$$H_i = (h_{i1}, h_{i2}, \cdots, h_{i,n_{i+1}})' = \left( f_i(W_1^{(i)}H_{i-1} + b_1^{(i)}), f_i(W_2^{(i)}H_{i-1} + b_2^{(i)}), \cdots, f_i(W_{n_{i+1}}^{(i)}H_{i-1} + b_{n_{i+1}}^{(i)}) \right)'$$

其中 $H_0 = X$；$f_i(\cdot)$ 是第 $i$ 层的激活函数，$B^{(i)} = (b_1^{(i)}, \cdots, b_{n_{i+1}}^{(i)})$ 是第 $i$ 层的偏置向量，$1 \le i \le K$。如果任务是预测，那么估计的输出向量是

$$\hat{Y} = (\hat{y}_1, \hat{y}_2, \cdots, \hat{y}_m)' = H_K = (h_{K1}, h_{K2}, \cdots, h_{K,n_{K+1}})'$$

另一方面，如果任务是分类，那么输出向量是

$$Y = (y_1, y_2, \cdots, y_m)' = \left( \frac{\exp(h_{K1})}{\sum_{t=1}^m \exp(h_{Kt})}, \frac{\exp(h_{K2})}{\sum_{t=1}^m \exp(h_{Kt})}, \cdots, \frac{\exp(h_{Km})}{\sum_{t=1}^m \exp(h_{Kt})} \right)'$$

此时，对于每个 $1 \le t \le m$，$0 < y_t < 1$ 且 $\sum_{t=1}^m y_t = 1$。因此，它们可以被视为分类对象的概率。此外，向量值函数

$$f(s_1, s_2, \cdots, s_m) = \left( \frac{\exp(s_1)}{\sum_{t=1}^m \exp(s_t)}, \frac{\exp(s_2)}{\sum_{t=1}^m \exp(s_t)}, \cdots, \frac{\exp(s_m)}{\sum_{t=1}^m \exp(s_t)} \right)$$

被称为*softmax函数*。在 $m=1$ 且 $Y$ 为布尔值的特殊情况下，前馈神经网络简化为F. Rosenblatt发明的*感知机*，输出 $Y = g(h_{K1})$，其中 $g(s)$ 是*阶跃函数*

$$g(s) = \begin{cases} 1 & \text{if } s > 0, \\ 0 & \text{if } s \le 0. \end{cases}$$

## 10.3 深度学习与反向传播算法

在本节中，我们概述深度学习的含义，然后讨论深度学习的一个关键算法：反向传播方法。

### 10.3.1 什么是深度学习？

尽管第一个深度学习系统早在1965年就被发明出来（Goodfellow et al. 2016; Schmidhuber 2015），但“深度学习”这个术语直到2006年才成为一个流行语。这里的“学习”是指估计或寻找使神经网络表现出期望行为的权重（参数），而估计的过程就是训练神经网络；“深度”通常意味着训练后的神经网络中隐藏层的数量很大。不幸的是，目前还没有明确的规则来确定神经网络应该有多少层或多少个神经元才能达到期望的目标。已经有许多成功的例子，仅仅通过调整层数和/或神经元数量，一个神经网络就能优于其他神经网络。因此，为了实现一个合适的神经网络，人们可能需要花费大量时间尝试不同的层和神经元组合。更重要的是，随着层数和神经元数量的增加，神经网络中权重（参数）的规模会迅速变得巨大。这对计算机或计算系统的计算能力提出了挑战。目前，广泛使用并行计算（包括在CPU和GPU上同时处理）来增强计算能力。关于深度学习的更多信息，读者可以参考Chollet (2021)、Aggarwal (2018)、Goodfellow et al. (2016)、Schmidhuber (2015) 等文献。

### 10.3.2 梯度下降与反向传播算法

梯度下降法很早就被发现了，普遍认为A. L. Cauchy在1847年首次发明了该方法。梯度下降算法（方法）用于在机器（深度）学习建模中最小化损失函数或训练误差。最小化误差的目标是通过反向传播算法实现的。反向传播的工作原理如下：首先，输入从输入层通过隐藏层前馈到输出层，在那里通过比较网络输出与实际值来计算误差。然后，误差将被反向传播到隐藏层和输入层，在此过程中调整连接权重和偏置以减少误差。这个过程通过朝梯度方向进行调整来完成，并且这个过程会重复很多轮，直到误差最小化或训练过程停止以避免过拟合。

目前关于深度学习和神经网络的文献已非常丰富。如需了解深度学习和神经网络的过去、现在和未来，可参阅LeCun等人（2015年）和Schmidhuber（2015年）的著作及其参考文献，两者均对深度学习进行了出色的综述。此外，Fan等人（2019年）从统计学角度详细阐述了深度学习的理论。Sejnowski（2018年）对过去几十年深度学习的发展进行了宏观介绍，并描述了其对科学和人类日常生活的影响。

## 10.4 时间序列预测与TensorFlow

### 10.4.1 时间序列预测

如第10.1.2节所述，自20世纪90年代以来，研究人员一直在探索通过机器学习方法进行时间序列分析的主题。循环神经网络（RNN）诞生于20世纪80年代。它们对时间序列数据很有用，因为每个神经元或单元都可以利用其内部记忆来维持关于先前输入的信息。但简单的RNN存在一个根本问题，即无法捕捉时间序列中的长期依赖关系。这是RNN在实践中逐渐淡出的主要原因，直到长短期记忆（LSTM）神经网络取得了一些良好成果。另一种特殊的RNN是门控循环单元（GRU）算法（网络），由K. Cho等人于2014年提出。GRU与LSTM非常相似，但架构更简单。关键区别在于，GRU比LSTM参数更少，因为它缺少输出门。在数据集较小的情况下，GRU往往表现出更好的性能。

此外，为了加速学习并实现更快的收敛以及更高的准确性，在训练神经神经网络之前对特征（数据）进行转换或缩放非常重要。归一化和标准化是两种常见的方法。示例见第10.5.2节。关于通过机器学习方法进行时间序列预测的更多关键进展，读者可以参考Lazzeri（2021年）；Lim和Zohren（2021年）；Torres等人（2021年）等文献。

### 10.4.2 TensorFlow与Keras

近年来，许多由AI公司或研究人员构建的深度学习框架应运而生，例如Caffe(2)、Chainer、CNTK、Keras、MxNet、PaddlePaddle、(Py)Torch、TensorFlow和Theano等。这些框架都是开源的，极大地促进了深度学习技术在各个领域的应用。感兴趣的读者可以访问它们的网站了解更多信息。我们在此关注TensorFlow和Keras。

TensorFlow由Google开发。它是一个免费的端到端开源机器学习平台。它可用于通过数据流编程实现一系列任务，但特别专注于深度神经网络的训练和推理。TensorFlow的主要目的是使工程师和研究人员能够操作数值张量上的数学表达式。它不仅可以在CPU上运行，还可以在GPU和TPU上运行，从而加速建模和预测过程。其主页是https://www.tensorflow.org/。

Python包Keras由F. Chollet创建。它是一个为人类而非机器设计的API（应用程序编程接口）。它提供了一种便捷的方式来定义和训练任何类型的深度学习模型，并提供清晰且可操作的错误消息。读者可以参考Keras文档https://keras.io/和Chollet（2021年）了解更多详情。请注意，Keras现在默认是TensorFlow的前端。

我们将在下文中使用2.3.1版本的TensorFlow来分析和预测时间序列。如果您安装了独立的Keras，我们建议您卸载它，因为它可能与Tensorflow.keras（即TensorFlow中的Keras）冲突。

## 10.5 实现与示例

### 10.5.1 实现步骤

经典统计方法与机器学习方法在时间序列建模和预测方面存在几个主要差异。接下来，我们将介绍在部署时间序列建模和预测时机器学习方法的基本步骤。我们假设已给出一个清洗过的时间序列数据集：

- 步骤1：将样本数据集划分为子集。样本数据集通常被划分为三个子集：训练集、验证集和测试集，它们互不重叠。训练集用于估计机器学习模型。这个估计过程就是训练机器学习模型从历史数据中学习，以便预测未来的数据点。验证集用于对估计模型进行无偏评估，并微调估计模型的超参数以改进模型。测试集用于通过比较预测值（拟合值）与训练集和测试集的实际值，来确定估计模型对训练集是欠拟合还是过拟合，并进一步评估估计机器学习模型的预测能力。
- 步骤2：转换或缩放数据序列。与经典统计建模类似，要使用机器学习方法，我们需要将数据集的值转换到某个特定范围，例如单位区间[0,1]。这个过程通常称为归一化或标准化。有几种方法可以实现。更多信息，读者可以参考Python包`scikit-learn`网站上的用户指南，并参阅Pedregosa等人（2011年）。请注意，转换后的数据序列不一定是平稳的。参见示例10.1。
- 步骤3：适配机器学习算法。不同的深度学习框架对数据表示有不同的要求。因此，我们需要准备输入数据集的适当表示，以便在选定的深度学习框架中使用。请注意，步骤1-3可视为数据预处理的一部分。
- 步骤4：指定与训练。根据您选择的深度学习框架的要求，指定相关参数，从而获得可执行的Python代码。然后通过运行代码来训练和验证机器学习模型，并得到训练（估计）好的模型。
- 步骤5：测试与预测。使用测试数据集可以进行预测并评估训练好的模型。有几种评估方法。例如，(1) 绘制实际值和拟合（预测）值的时间序列图以进行比较，(2) 计算评估指标mape（平均绝对百分比误差），这在机器学习领域常用（详情请参阅`scikit-learn`包的用户指南），以及(3) 分析残差序列。

### 10.5.2 一个示例

*示例10.1（通过机器学习方法进行时间序列预测）* 文件夹Ptsadata中的数据集“elec-temp”是一个从2012年1月1日00:00:00到2014年12月31日23:00:00的逐小时电力负荷和温度序列。这是2014年全球能源预测竞赛（GEF-Com2014）（Hong等人，2016年）的一个预测主题。我们在此仅考虑电力负荷序列。负荷序列是一个“大”数据集，其长度（即样本量）为26,304。此外，其中至少包含三类季节性周期。第一类是24小时的小时周期（见图10.3和10.4），第二类是12个月的月度周期（见图10.5），第三类是4个季度的季度周期（见图10.6）。因此，要将经典统计模型拟合到负荷序列数据并不容易。我们现在将通过深度学习方法训练一个RNN，然后通过训练好的模型预测数据点。我们选择2.3.1版本的TensorFlow作为我们的深度学习平台。¹ 首先，将电力负荷数据集`loads`划分为训练集、验证集和测试集（见图10.7）。然后，对训练集、验证集和测试集进行归一化。从图10.8所示的归一化训练集的自相关函数（ACF）图可以看出，归一化后的子序列仍然是非平稳的。第三，准备数据表示以满足TensorFlow框架的要求。实际上，我们将在门控循环单元（GRU）内训练一个RNN。我们指定RNN层中的单元数`latent_dim`，每个小批量的样本点数

¹ 以下Python代码也已在Python V. 3.9.7、TensorFlow V. 2.7.0和statsmodels V. 0.13.1环境下验证通过。

## 10种用于时间序列分析的现代机器学习方法

## 10.5 实现与示例

`batch_size`、训练算法将迭代的最大次数`epochs`等。然后顺序地拟合模型。最后，我们评估训练好的模型。图10.9展示了拟合（预测）值与实际值的比较，评估指标`mape`为0.0154。因此，训练好的模型似乎具有良好的预测能力。不幸的是，图10.10所示的残差序列的ACF图表明，残差仍然具有显著的季节性相关性。因此，值得进一步改进。

```python
>>> import numpy as np
>>> import pandas as pd
>>> import matplotlib.pyplot as plt
>>> import statsmodels.api as sm
>>> from sklearn.preprocessing import MinMaxScaler
>>> from tensorflow.keras.models import Model, Sequential
>>> from tensorflow.keras.layers import GRU, Dense
>>> from tensorflow.keras.callbacks import EarlyStopping
>>> from sklearn.metrics import mean_absolute_percentage_error
>>> from PythonTsa.plot_acf_pacf import acf_pacf_fig
>>> from PythonTsa.datadir import getdtpath
>>> dtpath=getdtpath()
>>> tsdta=pd.read_csv(dtpath + 'elec-temp.csv')
>>> tsdta['time']=pd.to_datetime(tsdta['time'])
>>> tsdta.index=tsdta['time']
>>> loadts=tsdta.drop(columns=['time', 'temp'])
>>> len(loadts)
26304
>>> loadts1=loadts[loadts.index < '2012-01-14 23:00:00']
>>> loadts1.plot(); plt.show()
>>> loadts2=loadts[loadts.index >'2014-12-18 00:00:00']
>>> loadts2.plot(); plt.show()
>>> loadts3=loadts[(loadts.index > '2012-03-01 00:00:00')
                   &(loadts.index < '2014-03-01 00:00:00')]
>>> loadts3.plot(); plt.show()
>>> loadts4=loadts[loadts.index <= '2013-12-31 23:00:00']
>>> loadts4.plot(); plt.show()
>>> validtime = '2014-09-01 00:00:00'
>>> testtime = '2014-11-01 00:00:00'
>>> loadts[loadts.index <validtime].rename(columns
={'load':'train'}).join(loadts[(loadts.index >= validtime)&(loadts.index < testtime)].rename(columns={'load':'validation'}), how='outer').join(loadts[testtime:].rename(columns={'load':'test'}), how='outer').plot(y=['train', 'validation', 'test'], style=['-','-.','--'])
>>> plt.ylabel('Electricity load')
>>> plt.show()
>>> train = loadts.copy()[loadts.index < validtime]
>>> valid = loadts.copy()[(loadts.index >= validtime)&(loadts.index < testtime)]
>>> test = loadts.copy()[loadts.index >= testtime]
>>> scaler = MinMaxScaler()
>>> train['load'] = scaler.fit_transform(train)
>>> valid['load'] = scaler.fit_transform(valid)
>>> test['load'] = scaler.fit_transform(test)
>>> acf_pacf_fig(train.load, lag=72)
>>> plt.show()
>>> T = 24
# 让输入为前24小时负荷值的向量。
>>> HORIZON = 1
# 单步预测
>>> train_shifted = train.copy()
>>> train_shifted['y_t+1'] = train_shifted['load']
                                .shift(-1, freq='H')
>>> for t in range(1, T+1):
        train_shifted[str(T-t)] = train_shifted['load']
                                .shift(T-t, freq='H')
>>> y_col = 'y_t+1'
>>> X_cols = ['load_t-23','load_t-22','load_t-21','load_t-20',
            'load_t-19','load_t-18','load_t-17','load_t-16',
            'load_t-15','load_t-14','load_t-13','load_t-12',
            'load_t-11','load_t-10','load_t-9', 'load_t-8',
            'load_t-7', 'load_t-6', 'load_t-5', 'load_t-4',
            'load_t-3', 'load_t-2', 'load_t-1', 'load_t']
>>> train_shifted.columns = ['load_original']+[y_col]+X_cols
>>> train_shifted = train_shifted.dropna(how='any')
>>> y_train = np.array(train_shifted[y_col])
# 等同于 y_train = train_shifted[y_col].to_numpy()
>>> X_train = np.array(train_shifted[X_cols])
>>> X_train = X_train.reshape(X_train.shape[0], T, 1)
>>> valid_shifted = valid.copy()
>>> test_shifted = test.copy()
>>> valid_shifted['y_t+1'] = valid_shifted['load']
        .shift(-1, freq='H')
>>> test_shifted['y_t+1'] = test_shifted['load']
        .shift(-1, freq='H')
>>> for t in range(1, T+1):
        valid_shifted[str(T-t)] = valid_shifted['load']
        .shift(T-t, freq='H')
>>> for t in range(1, T+1):
        test_shifted[str(T-t)] = test_shifted['load']
        .shift(T-t, freq='H')
>>> valid_shifted.columns = ['load_original']+[y_col]+X_cols
>>> test_shifted.columns = ['load_original']+[y_col]+X_cols
>>> valid_shifted = valid_shifted.dropna(how='any')
>>> test_shifted = test_shifted.dropna(how='any')
>>> y_valid = np.array(valid_shifted[y_col])
>>> y_test = np.array(test_shifted[y_col])
>>> X_valid = np.array(valid_shifted[X_cols])
>>> X_test = np.array(test_shifted[X_cols])
>>> X_valid = X_valid.reshape(X_valid.shape[0], T, 1)
>>> X_test = X_test.reshape(X_test.shape[0], T, 1)
>>> latent_dim = 6
>>> batch_size = 32
>>> epochs = 15
>>> model = Sequential()
>>> model.add(GRU(latent_dim, input_shape=(T, 1)))
>>> model.add(Dense(HORIZON))
>>> model.compile(optimizer='RMSprop', loss='mse')
>>> model.summary()
```

模型："sequential"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| gru (GRU) | (None, 6) | 162 |
| dense (Dense) | (None, 1) | 7 |

总参数：169
可训练参数：169
不可训练参数：0

```python
>>> GRU_earlystop = EarlyStopping(monitor='val_loss',
        min_delta=0, patience=5)
>>> model_fit=model.fit(X_train,y_train,batch_size=batch_size,
        epochs=epochs,
        validation_data=(X_valid, y_valid),
        callbacks=[GRU_earlystop], verbose=1)
>>> preds = model.predict(X_test)
>>> evdta = pd.DataFrame(preds, columns=['t+'+str(t)
        for t in range(1, HORIZON+1)])
>>> evdta['time'] = test_shifted.index
>>> evdta = pd.melt(evdta, id_vars='time',
        value_name='fitted', var_name='h')
>>> evdta['actual'] = np.transpose(y_test).ravel()
>>> evdta[['fitted', 'actual']] = scaler.inverse_transform(evdta[['fitted', 'actual']])
>>> evdta.head()
           time    h      fitted  actual
0 2014-11-01 23:00:00  t+1  2532.896325  2566.0
1 2014-11-02 00:00:00  t+1  2533.742236  2449.0
2 2014-11-02 01:00:00  t+1  2350.824881  2411.0
3 2014-11-02 02:00:00  t+1  2470.362840  2412.0
4 2014-11-02 03:00:00  t+1  2482.103156  2460.0
>>> mean_absolute_percentage_error(evdta['actual'],
                                 evdta['fitted'])
0.015369812857679263
>>> evdta[evdta.time<'2014-11-08'].plot(x='time',
    y=['fitted', 'actual'],style=['--r', '-b'])
>>> plt.ylabel('Electricity load')
>>> plt.show()
>>> resid=evdta['actual']-evdta['fitted']
>>> acf_pacf_fig(resid, lag=72)
>>> plt.show()
```

### 10.6 结论

通过机器学习方法进行时间序列分析（包括预测和分类）正受到越来越多的关注。尽管深度学习在计算机视觉、文本文档分类和语音识别等其他领域取得了非常成功的应用，但深度学习在时间序列分析方面仍有很长的路要走。这既充满挑战，也前景广阔。

## 习题

**10.1** 首先使用Python分别绘制sigmoid（取$a = 1, 2, 3$）、tanh和ReLU函数。然后证明$\tanh(s) = 2\text{sigmoid}(s|2) - 1$。

**10.2** 尽你所能为示例10.1中的电力负荷序列构建一个经典的统计模型，然后进行模型残差分析。如果无法构建模型，请给出你的理由。

**10.3** 常识告诉我们，电力负荷与温度有关。示例10.1中的数据集`tsdta`给出了一个温度序列`temp`和一个对应的电力负荷序列`load`。现在尝试使用`tsdta`训练一个机器学习模型，并使用训练好的模型进行预测。

## 10.4

近年来，已有多篇关于使用机器学习方法进行时间序列分析（包括预测和分类）的论文发表。感兴趣的读者可以选择并研读这些论文，以了解该领域的最新进展。

## 参考文献

Ackley, D., Hinton, G., Sejnowski, T.: A learning algorithm for Boltzmann machines. Cogn. Sci. **9**, 147–169 (1985)
Aggarwal, C.C.: Neural Networks and Deep Learning. Springer, Switzerland (2018)
Akaike, H.: Fitting autoregressive models for prediction. Ann. Inst. Stat. Math. **21**, 243–247 (1969)
Akaike, H.: Information theory and an extension of the maximum likelihood principle. In: Proceedings of the 2nd International Symposium on Information Theory, Budapest (1973)
Akaike, H.: On entropy maximization principle. In: Krishnaiah, P. R. (ed.) Applications of statistics, pp. 27–41. North-Holland Publishing Company, Amsterdam (1977)
Anderson, T.W., Walker, A.M.: On the asymptotic distribution of the autocorrelations of a sample from a linear stochastic process. Ann. Math. Stat. **35**, 1296–1303 (1964)
Applebaum, D.: Lévy Processes and Stochastic Calculus, 2nd edn. Cambridge University Press, New York (2009)
Billingsley, P.: Convergence of Probability Measures, 2nd edn. Wiley, New York (1999)
Box, G.E.P., Jenkins, G.M., Reinsel, G.C., Ljung, G.M.: Time Series Analysis: Forecasting and Control, 5th edn. Wiley, Hoboken, NJ (2016)
Box, G.E.P., Pierce, D.: Distribution of residual autocorrelations in autoregressive-integrated moving average time series models. J. Am. Stat. Assoc. **65**, 1509–1526 (1970)
Brockwell, P.J., Davis, R.A.: Time Series: Theory and Methods, 2nd edn. Springer, New York (1991)
Brockwell, P.J., Davis, R.A.: Introduction to Time Series and Forecasting, 3rd edn. Springer, Switzerland (2016)
Brüggemann, R., Lütkepohl, H., Saikkonen, P.: Residual autocorrelation testing for vector error correction models. J. Econ. **134**, 579–604 (2006)
Bryson, A., Ho, Y.: Applied Optimal Control: Optimization, Estimation, and Control. Blaisdell Publishing Company, Waltham, MA (1969)
Campbell, J.Y., Lo, A.W., MacKinlay, A.C.: The Econometrics of Financial Markets, 2nd edn. Princeton University Press, Princeton, NJ (2012)
Casals, J., Garcia-Hiernaux, A., Jerez, M., Sotoca, S., Trindade, A.A.: State-Space Methods for Time Series Analysis: Theory, Applications and Software. CRC Press, London (2016)
Casella, G., Berger, R.L.: Statistical Inference, 2nd edn. Duxbury Press, Belmont (2002)
Chacón, J.E., Duong, T.: Multivariate Kernel Smoothing and Its Applications. CRC Press, London (2018)
Chan, N.H.: Time Series: Applications to Finance with R and S-plus, 2nd ed. John Wiley, New Jersey (2010)

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2022
C. Huang, A. Petukhina, *Applied Time Series Analysis and Forecasting with Python*, Statistics and Computing, https://doi.org/10.1007/978-3-031-13584-2

Chollet, F.: Deep Learning with Python, 2nd ed. Manning Publications, New York (2021). https://www.manning.com/

Cowpertwait, P., Metcalfe, A.: Introductory Time Series with R. Springer, New York (2009)

Dagum, E.B., Bianconcini, S.: Seasonal Adjustment Methods and Real Time Trend-Cycle Estimation. Springer, Switzerland (2016)

Dickey, D.A., Fuller, W.A.: Distribution of the estimates for autoregressive time series with a unit root. J. Am. Stat. Assoc. **74**, 427–431 (1979)

Douc, R., Moulines, E., Stoffer, D.S.: Nonlinear Time Series: Theory, Methods, and Applications with R Examples. CRC Press, Boca Raton (2014)

Durbin, J.: The fitting of time series models. Review of the International Institute of Statistics **28**, 233–244 (1960)

Durbin, J., Koopman, S.J.: Time Series Analysis by State Space Methods, 2nd edn. Oxford University Press, Oxford, UK (2012)

Engle, R.F.: Autoregressive conditional heteroscedasticity with estimates of the variance of United Kingdom inflation. Econometrica **50**, 987–1007 (1982)

Engle, R.F., Granger, C.W.J.: Co-integration and error correction: representation, estimation, and testing. Econometrica **55**, 251–276 (1987)

Fan, J., Yao, Q.: Nonlinear Time Series: Nonparametric and Parametric Methods. Springer, New York (2003)

Fan, J., Ma, C., Zhong, Y.: A Selective Overview of Deep Learning (2019). https://arxiv.org/abs/1904.05526v2. Cited 6 Feb 2021

Fawaz, H.I. et al.: Deep learning for time series classification: a review. Data Min. Knowl. Disc. **33**, 917–963 (2019)

Fons, E. et al.: Evaluating Data Augmentation for Financial Time Series Classification (2020). https://arxiv.org/abs/2010.15111v1. Cited 7 Nov 2020

Franke, J., Härdle, W.K., Hafner, C.M.: Statistics of Financial Markets: An Introduction, 5th edn. Springer, Switzerland (2019)

Frühwirth-Schnatter, S.: Finite Mixture and Markov Switching Models. Springer, New York (2006)

Fukushima, K.: Neocognitron: A self-organizing neural network model for a mechanism of pattern recognition unaffected by shift in position. Biol. Cybern. **36**, 193–202 (1980)

Gamboa, J.: Deep Learning for Time-Series Analysis (2017). https://arxiv.org/abs/1701.01887. Cited 7 Dec 2018

Ghosh, S.: Kernel Smoothing: Principles, Methods and Applications. Wiley, Hoboken, NJ (2018)

Ghysels, E., Osborn, D.R.: The Econometric Analysis of Seasonal Time Series. Cambridge University Press, Cambridge (2001)

Glorot, X., Bordes, A., Bengio, Y.: Deep sparse rectifier neural networks. In: Proceedings of the 14th International Conference on Artificial Intelligence and Statistics, pp. 315–323 (2011)

Glosten, L.R., Jagannathan, R., Runkle, D.E.: On the relation between the expected value and the volatility of nominal excess return on stocks. J. Financ. **48**, 1779–1801 (1993)

Goodfellow, I., Bengio, Y., Courville, A.: Deep Learning. MIT Press, Cambridge, MA (2016)

Gómez, V.: Multivariate Time Series With Linear State Space Structure. Springer, Switzerland (2016)

Granger, C.W.J.: Investigating causal relations by econometric models and cross-spectral methods. Econometrica **37**, 424–438 (1969)

Granger, C.W.J., Newbold, P.: Spurious regressions in econometrics. J. Econ. **2**, 111–120 (1974)

Guennec, A.L., et al.: Data augmentation for time series classification using convolutional neural networks. In: ECML/PKDD Workshop on Advanced Analytics and Learning on Temporal Data, Sep 2016, Riva Del Garda, Italy (2016)

Hamilton, J.D.: A new approach to the economic analysis of nonstationary time series and the business cycle. Econometrica **57**, 357–384 (1989)

Hansen, J.E., Lebedeff, S.: Global trends of measured surface air temperature. J. Geophys. Res. **92**, 13345–13372 (1987)

Harvey, A.C.: Forecasting, Structural Time Series Models and the Kalman Filter. Cambridge University Press, Cambridge (1989)

Hastie, T., Tibshirani, R., Friedman, J.: The Elements of Statistical Learning: Data Mining, Inference, and Prediction, 2nd edn. and 12th printing. Springer, New York (2017)

Hecht-Nielsen, R.: Theory of the backpropagation neural network. In: International Joint Conference on Neural Networks, pp. 593–605. IEEE, New York (1989)

Hilpisch, Y.: Derivatives analytics with Python: data analysis, models, simulation, calibration and hedging. Wiley, West Sussex, UK (2015)

Hinton, G.E., Osindero, S., Teh, Y.: A fast learning algorithm for deep belief nets. Neural Comput. **18**, 1527–1554 (2006)

Hobijn, B., Frances, B.H., Ooms, M.: Generalizations of the KPSS-test for stationarity. Statistica Neerlandica **52**, 483–502 (2004)

Hochreiter, S., Schmidhuber, J.: Long short-term memory. Neural Comput. **9**(8), 1735–1780 (1997)

Holt, C.E.: Forecasting trends and seasonals by exponentially weighted averages. O.W.R. Memorandum no.52, Carnegie Institute of Technology, Pittsburgh (1957)

Hong, T., et al.: Probabilistic energy forecasting: Global Energy Forecasting Competition 2014 and beyond. Int. J. Forecast. **32**(3), 896–913 (2016)

Hornik, K., Stinchcombe, M., White, H.: Multilayer feedforward networks are universal approximators. Neural Netw. **2**(5), 359–366 (1989)

Hosking, J.R.M.: The multivariate portmanteau statistic. J. Am. Stat. Assoc. **75**, 602–608 (1980)

Hunter, J.D.: Matplotlib: A 2D graphics environment. Comput. Sci. Eng. **9**(3), 90–95 (2007)

Hurvich, C.M., Tsai, C.L.: Regression and time series model selection in small samples. Biometrika **76**, 297–307 (1989)

Hyndman, R.J., Athanasopoulos, G.: Forecasting: Principles and Practice, 2nd edn. OTexts, Melbourne (2018)

James, G. et al.: An Introduction to Statistical Learning: with Applications in R, 1st edn. and 7th printing. Springer, New York (2017)

Johansen, S.: Likelihood-Based Inference in Cointegrated Vector Autoregressive Models. Oxford University Press, New York (1995)

Johansen, S.: Likelihood-based inference for cointegration of some nonstationary time series. In Cox, D.R., Hinkley, D.V., Barndorff-Nielsen, O.E. (eds.) Time Series Models In Econometrics, Finance and Other Fields. Chapman and Hall, New York (1996)

Kalman, R.E.: A new approach to linear filtering and prediction problems. Trans. ASME J. Basic Eng. (Series D) **82**, 35–45 (1960)

Kalman, R.E., Bucy, R.S.: New results in linear filtering and prediction theory. Trans. ASME J. Basic Eng. (Series D) **83**, 95–108 (1961)

Karatzas, I., Shreve, S.E.: Brownian Motion and Stochastic Calculus, 2nd edn. Springer, New York (1998)

Kim, C.J., Nelson, C.R.: State-Space Models with Regime Switching: Classical and Gibbs-Sampling Approaches with Applications. The MIT Press, Cambridge (1999)

Klebaner, F.C.: Introduction to Stochastic Calculus with Applications, 2nd edn. Imperial College Press, London (2005)

Kolmogorov, A.N.: Foundations of the Theory of Probability, 2nd English edn. Chelsea Publishing Company, New York (1956). (The original German monograph is Grundbegriffe der Wahrscheinlichkeitsrechnung published in 1933)

Konishi, S., Kitagawa, G.: Information Criteria and Statistical Modeling. Springer, New York (2008)

Kullback, S., Leibler, R.A.: On information and sufficiency. Ann. Math. Statist. **22**, 79–86 (1951)

Kwiatkowski, D., Phillips, P.C.B., Schmidt, P., Shin, Y.: Testing the null hypothesis of stationarity against the alternative of a unit root: How sure are we that economic time series have a unit root?. J. Econ. **54**, 159–178 (1992)

## 参考文献

Lazzeri, F.: 《Python时间序列预测机器学习》. Wiley出版社, 印第安纳州印第安纳波利斯 (2021)

LeCun, Y., Bengio, Y., Hinton, G.E.: 深度学习. Nature **521**, 436–444 (2015)

Levinson, N.: 滤波器设计与预测中的维纳均方根误差准则. J. Math. Phys. **25**, 261–278 (1947)

Li, W.K., McLeod, A.I.: 多变量ARMA时间序列模型中残差自相关的分布. J. R. Stat. Soc. **B43**, 231–239 (1981)

Li, W.K.: 《时间序列诊断检验》. Chapman and Hall/CRC出版社, 佛罗里达州博卡拉顿 (2004)

Lim, B., 等: 用于可解释多步时间序列预测的时间融合Transformer (2020). https://arxiv.org/abs/1912.09363v3. 引用日期 2020年11月4日

Lim, B., Zohren, S.: 深度学习时间序列预测综述. Phil. Trans. R. Soc. A **379**(2194) (2021)

Ljung, G., Box, G.E.P.: 时间序列模型拟合优度的一种度量. Biometrika **66**, 67–72 (1978)

Lütkepohl, H.: 《多元时间序列分析新导论》. Springer出版社, 柏林 (2005)

Maharaj, E.A., D'Urso, P., Caiado, J.: 《时间序列聚类与分类》. CRC出版社, 佛罗里达州博卡拉顿 (2019)

Mahdi, E., Mcleod, I.: 改进的多元Portmanteau检验. J. Time Ser. Anal. **33**, 2 (2012)

McCarthy, J.: 什么是人工智能？(2007年11月12日修订版). http://jmc.stanford.edu/articles/whatisai/whatisai.pdf. 引用日期 2020年10月6日

McCulloch, W.S., Pitts, W.: 神经活动中蕴含思想的逻辑演算. Bull. Math. Biophys. **5**(4), 115–133 (1943)

McCulloch, R.E., Tsay, R.S.: 通过马尔可夫转换模型对经济时间序列进行统计分析. J. Time Ser. Anal. **15**, 523–539 (1994)

Mueller, J.P., Massaron, L.: 《深度学习入门》. John Wiley出版社, 新泽西州霍博肯 (2019)

Needham, J.: 《中国科学技术史》第三卷. 剑桥大学出版社, 英国剑桥 (1959)

Nelson, D.: 资产收益中的条件异方差：一种新方法. Econometrica **59**, 347–370 (1991)

Nilsson, N.J.: 《人工智能的探索：思想与成就史》. 剑桥大学出版社, 纽约 (2010)

Øksendal, B.: 《随机微分方程：导论与应用》第6版. Springer出版社, 柏林 (2003)

Ord, K., Fildes, R., Kourentzes, N.: 《商业预测原理》第2版. Wessex出版社, 纽约 (2017)

Pearson, K.: 随机游走问题. Nature **72**, 294 (1905)

Pedregosa, F., 等: Scikit-learn：Python中的机器学习. JMLR **12**, 2825–2830 (2011)

Pfaff, B.: 《使用R分析整合与协整时间序列》第2版. Springer出版社, 纽约 (2008)

Phillips, P.C.B.: 理解计量经济学中的伪回归. J. Econ. **33**, 311–340 (1986)

Phillips, P.C.B., Ouliaris, S.: 基于残差的协整检验的渐近性质. Econometrica **58**, 73–93 (1990)

Phillips, P.C.B., Perron, P.: 时间序列回归中的单位根检验. Biometrika **75**, 335–346 (1988)

Quenouille, M.H.: 时间序列相关性的近似检验. J. R. Stat. Soc. B **11**, 68–84 (1949)

Rangapuram, S.S. 等: 用于时间序列预测的深度状态空间模型. 载于：第32届神经信息处理系统会议 (NIPS 2018), 加拿大蒙特利尔 (2018)

Rumelhart, D., Hinton, G., Williams, R.: 通过反向传播误差学习表征. Nature **323**, 533–536 (1986)

Russell, S.J., Norvig, P.: 《人工智能：一种现代方法》第3版. Pearson Education出版社, 英国埃塞克斯 (2016)

Russell, S.J., Norvig, P.: 《人工智能：一种现代方法》第4版. Pearson Education出版社, 新泽西州霍博肯 (2021)

Schmidhuber, J.: 使用历史压缩原理学习复杂、扩展序列. Neural Comput. **4**(2), 234–242 (1992)

Schmidhuber, J.: 神经网络中的深度学习：综述. Neural Netw. **61**, 85–117 (2015)

Schwarz, G.E.: 模型维度的估计. Ann. Stat. **6**, 461–464 (1978)

Seabold, S., Perktold, J.: Statsmodels：使用Python进行计量经济学与统计建模. 载于：第9届Python科学会议论文集, 奥斯汀 (2010)

Sejnowski, T.J.: 《深度学习革命》. MIT出版社, 马萨诸塞州剑桥 (2018)

Sheppard, K.: Bashtage/arch: Release 4.15. Zenodo (2020). [https://doi.org/10.5281/zenodo.593254](https://doi.org/10.5281/zenodo.593254). 引用日期 2020年6月24日

Shreve, S.E.: 《金融随机微积分II：连续时间模型》. Springer出版社, 纽约 (2004)

Shumway, R.H., Stoffer, D.S.: 《时间序列分析及其应用：R示例》第4版. Springer出版社, 纽约 (2017)

Slutsky, E.: 随机原因的叠加作为循环过程的来源 (俄文). Problems of Economic Conditions **3**, (1927). 英文翻译载于 Econometrica **5**, 105–146 (1937)

Stigler, S.M.: 高斯与最小二乘法的发明. Ann. Stat. **9**(3), 465–474 (1981)

Thu, H.N.: 多元时间序列建模中的诊断检验. 载于：Rojas, I., 等 (编) 《时间序列分析与预测进展》, 统计学贡献 (2017)

Tong, H.: 《非线性时间序列：动力系统方法》. 牛津大学出版社, 牛津 (1990)

Torres, J.F. 等: 深度学习时间序列预测综述. Big Data **9**(1), 3–21 (2021)

Tsay, R.S.: 《金融时间序列分析》第3版. Wiley出版社, 新泽西州霍博肯 (2010)

Tsay, R.S.: 《使用R的多元时间序列分析与金融应用》. Wiley出版社, 新泽西州霍博肯 (2014)

Tsay, R.S., Chen, R.: 《非线性时间序列分析》. Wiley出版社, 新泽西州霍博肯 (2019)

Turing, A.: 计算机器与智能. Mind **59**, 433–460 (1950)

Waerden, B.L.v.d.: 《代数 I》第7版. Springer出版社, 柏林 (2003)

Wei, W.W.S.: 《多元时间序列分析与应用》. Wiley出版社, 新泽西州霍博肯 (2019)

Winters, P.R.: 通过指数加权移动平均预测销售额. Manag. Sci. **6**, 324–342 (1960)

Yule, G.U.: 关于研究受扰序列周期性的方法，特别参考沃尔夫太阳黑子数. Philos. Trans. R. Soc. Lond. A **226**, 267–298 (1927)

Zakoian, J.M.: 门限异方差模型. J. Econ. Dyn. Control **18**, 931–955 (1994)

Zhang, G., Patuwo, B.E., Hu, M.Y.: 使用人工神经网络预测：最新进展. Int. J. Forecast. **14**(1), 35–62 (1998)

## 索引

### A

- 累积（累计）响应, 237
- ACF 和 PACF 行为
    - AR 模型, 103
    - ARMA 模型, 103
    - MA 模型, 103
- ACF 和 PACF 性质
    - 纯 SARMA 模型, 149
- 激活函数, 348
- 激活值, 348
- 赤池信息准则 (AIC), 115
- 几乎必然 (a.s.), 303
- AlphaGo, 347
- ARCH 效应, 117
- ARCH 模型, 183
- ARIMA(p, d, q) 模型, 108
- ARIMA(p, d, q) 过程, 108
- ARMA(p, q) 过程, 98
- ARMAX 模型, 165
- AR 多项式, 88
- AR(p) 过程, 88
- AR(∞) 表示, 86
- 人工智能 (AI), 341
- 人工神经网络, 341
- (人工) 神经元, 344
- 增广迪基-富勒 (ADF) 检验, 309
- 自相关函数 (ACF), 16
- 自协方差函数, 16
- 自回归 (AR) 模型, 88
- 自回归条件异方差 (ARCH), 183
- 自回归移动平均 (ARMA) 模型, 98

### B

- 反向传播算法, 350
- 后移算子, 72
- 贝叶斯信息准则 (BIC), 115
- 最佳线性预测器, 118
- Box-Cox 变换, 108
- Box-Jenkins 方法, 144
- Box-Pierce 检验, 43

### C

- 资本资产定价模型 (CAPM), 259
- 因果性, 94
- AR 模型的因果性, 94
- 因果性定理, 94
- 中心化移动平均 (滤波), 58
- 脉冲响应系数, 237
- 协整矩阵, 326
- 协整序列, 326
- 协整向量, 326
- 协整, 322
- 协整秩, 326
- 共同随机趋势, 326
- 卷积神经网络 (CNN), 348
- 相关矩阵 (函数), 216
- 相关图, 18
- 协方差矩阵 (函数), 216
- 累积分布函数 (cdf), 303
- 维数灾难, 232
- 截尾, 84

### D

- 数据预处理, 352
- 数据可视化, 29
- 深度学习 (DL), 341
- 确定性季节性 (成分), 53
- 确定性趋势 (成分), 53
- 模型诊断, 116
- 差分平稳性, 306
- 差分, 72
- Donsker 定理, 305
- Durbin-Levinson 递归算法, 91

### E

- EGARCH 模型, 204
- 内生变量, 258
- 遍历性, 17
- 外生 (控制) 变量, 258
- 探索性时间序列数据分析, 37
- 扩展迹相关矩阵, 220

### F

- 前馈神经网络 (FNN), 348
- 事件域, 302
- 一阶布朗桥, 317
- 拟合值, 118
- 预测, 118
- 预测原点, 118
- 傅里叶级数, 166

### G

- GARCH 模型, 185
- GJR-GARCH 模型, 205
- 梯度下降, 350
- 格兰杰因果性, 235
- 格兰杰表示定理, 325

### H

- Hannan-Quinn 信息准则 (HQIC), 115
- 谐波季节回归模型, 166
- Heaviside 函数, 349
- 时间序列分析史, 5
- Holt-Winters 平滑, 58
- h 步向前预测器 (预测), 118

### I

- 可识别性问题, 232
- 脉冲响应, 236
- 初始化, 258
- 新息算法, 109
- 新息 (冲击) 项, 80
- 输入变量, 265
- 样本内预测器, 118
- 可逆性, 86
- ARMA 模型的可逆性, 100
- 可逆性定理, 86
- *I(d)* 过程, 318

### K

- 卡尔曼滤波, 261
- 卡尔曼预测, 262
- 卡尔曼增益 (矩阵), 262
- 卡尔曼递归, 261
- 卡尔曼平滑, 262
- Keras, 351
- KPSS 平稳性检验, 73, 316

### L

- 提前期, 118
- 最小二乘估计量 (LSE), 114
- 杠杆效应系数, 205
- Ljung-Box 检验, 43
- 载荷矩阵, 326
- 局部水平模型, 263
- 对数收益率, 28
- 长期效应, 237
- 长短期记忆 (LSTM) 算法, 343

### M

- 机器学习 (ML), 341
- MA 多项式, 80
- MA(*q*) 过程, 80
- MA(*∞*) 表示, 94
- 马尔可夫转换自回归模型, 272
- 马尔可夫转换模型, 272
- 马尔可夫转换 (动态) 回归模型, 272
- 最大似然估计量 (MLE), 114
- 均值方程 (模型), 186
- 可测空间, 302
- 观测方程, 258
- 条件最小二乘法, 112
- 最小二乘法 (LS), 112
- 最大似然法 (ML), 113
- 矩估计法, 110
- 最小均方误差准则, 118
- 矩估计 (估计量), 110
- 矩函数, 16
- 移动平均 (MA) 模型, 80

## 索引

乘数分析，236
多元因果定理，230
多元可逆性定理，230
多元李-麦克劳德检验，221
多元柳恩-博克斯检验，221
多元混成检验，221
多元（向量）时间序列，216
MuZero，347

## N

新认知机，345
净输入，347
神经网络模型，347
节点，344
正态性检验，117
归一化，352

## O

时间序列分析的目标，6
观测方程，258
一步转移概率（矩阵），272
阶数确定，115
正交补，325
样本外预测，118
产出缺口（GDP缺口），276

## P

偏自相关函数（PACF），37
感知机，345
菲利普斯-佩龙（PP）单位根检验，310
混成（Q）检验，43
预白化，110
概率测度，303
概率空间，303
ARMA模型的性质，100
自回归（AR）模型的性质，92
GARCH模型的性质，185
MA模型的性质，84
Python，7
Python扩展包，12

## R

随机事件，302
随机变量，303
随机游走，24
修正线性单元（ReLU）函数，348
循环神经网络（RNN），348
REGARMA模型，165
机制转换模型，272
残差，117

## S

样本自相关函数，18
样本自协方差函数，18
样本相关矩阵（函数），219
样本协方差矩阵（函数），219
样本偏自相关函数，39
SARIMA(p, d, q)(P, D, Q)s模型，147
SARIMA模型构建，155
SARIMA(p, d, q)(P, D, Q)s过程，147
SARIMAX模型，265
季节性AR多项式，147
季节性相关，147
D阶季节性差分，144
季节性MA多项式，147
季节性周期，147
二级布朗桥，317
σ-代数，302
简单时间序列组合，47
Softmax函数，349
伪回归，319
标准布朗运动，304
标准化，352
标准化残差，117
状态方程，258
状态空间模型（方法），258
状态空间表示（形式），259
状态变量，258
平稳性，17
ARMA模型的平稳性，100
AR模型的平稳性，94
向量时间序列的平稳性，217
平稳模型，80
统计学习，342
随机过程，303
随机季节性，297
随机趋势，289
金融时间序列的典型事实（特征）
- ARCH效应，182
- 非对称性，183
- 厚尾（重尾），182
- 波动聚集，182

## T

拖尾，84
TensorFlow，351
TGARCH模型，205
时间齐次，258
时不变，258
时间（序列）图，2
时间序列，4
时间序列分类（TSC），343
时间序列分解，53
时间序列平滑，53
总乘数，237
矩阵的迹，220
训练模型，353
转移方程，258
趋势平稳性，306

## U

单位根检验，309

## V

方差（波动率）方程（模型），186
VARMA(p, q)模型，227
VARMA(p, q)过程，227
VAR矩阵多项式，227
VAR(p)模型，227
VAR模型构建，233
VAR(∞)表示，230
向量误差修正模型（VECM），326
向量时间序列
- AIC，234
- BIC，234
向量白噪声，218
VMA矩阵多项式，227
VMA(q)模型，227
VMA(∞)表示，230

## W

白噪声，21
维纳过程，304

## Y

尤尔-沃克方程，93
尤尔-沃克估计量，93
尤尔-沃克估计量
- 大样本性质，111

## Z

ZGARCH模型，205