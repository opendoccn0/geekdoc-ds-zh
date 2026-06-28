# Python 和 Pylink 眼动追踪指南







## 前言

Python 在科学家中越来越受欢迎。其在心理学中的应用已从编写基于计算机的实验任务脚本扩展到研究的各个方面，包括但不限于数据收集、分析和可视化。大约17年前我开始研究生学习时，对计算机编程知之甚少。我尝试了不同的编程语言和工具，但最终选择了Python，因其语法简单、灵活、通用且社区开放。

本书内容主要基于我的研究经验和之前教授的课程。市面上有不少Python书籍以面向心理学家设计的编程工具（如PsychoPy）为特色。本书的独特之处在于其专注于眼动追踪。

眼动追踪是心理学和神经科学实验室中广泛使用的研究技术。实验室中使用的眼动仪通常比消费产品（如VR眼镜）或可用性实验室中常见的设备更快、更准确，当然也更昂贵。本书介绍的眼动仪是SR Research有限公司（加拿大）制造的EyeLink系列追踪器。可以说，EyeLink眼动仪是市场上最好的研究级追踪器。这款高速眼动仪具有无与伦比的精确度和准确性，已用于超过9000篇同行评审期刊文章。

本书将首先介绍Python的构建模块和语法，然后讨论可用于编程心理学实验的库，即PsychoPy和Pygame。对于眼动追踪，本书将详细涵盖Pylink库。随书的示例脚本可在GitHub上免费获取，地址为 https://github.com/zhiguo-eyelab/Pylink_book。本书是眼动追踪研究人员的有用参考，也可用于研究生或本科生的编程课程。

特别感谢 Sam Hutton 博士、沈继业博士、Jon Peirce 博士和 Sebastiaan Mathôt 博士对本书早期版本提出的宝贵反馈。

中国杭州

王志国




# 第 1 章
Python 简明入门教程

![Image](img/f9083d36bb917eabf5d445c531cdf2f6_9_0.png)


本章将重点介绍实现简单心理实验所需的 Python 编程语言的基本特性。关于 Python 更全面的介绍，我推荐访问 Python 官方网站（https://docs.python.org）上的教程，特别是如果你编程经验不多的话。Mark Pilgrim 的免费在线书籍 *Dive into Python* 也是一个非常有用的参考。

## 安装 Python

有许多不同的 Python “发行版”（例如 Anaconda, Canopy），它们捆绑了官方 Python 发行版中不包含的功能和工具。本书将介绍可从 https://www.python.org 免费获取的官方 Python 发行版。本书中的示例脚本基于 Python 3（也可从 https://github.com/zhiguo-eyelab/Pylink_book 获取）。

## Windows

要在 Windows PC 上安装 Python 3，请下载安装程序，运行它，并勾选“Add Python 3.x to PATH”和“Install launcher for all users”选项。当你在 Windows PC 上有多个 Python 版本时，Python 启动器是一个方便的工具（图 1.1）。

## macOS 和 Linux

要验证你的 Mac 上是否有 Python 3，请启动终端并在命令行提示符下输入 *python3*。如下方的 shell 输出所示，我的 MacBook 有 Python 3.6.6。如果你的 Mac 上没有 Python 3，请从 https://www.python.org 下载 Mac OS X 安装程序并安装。

```
Zhiguos-MacBook-Pro:~ zhiguo$ python3
Python 3.6.6 (v3.6.6:4cf1f54eb7, Jun 26 2018, 19:50:54)
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

如果你使用 Ubuntu 或其他基于 Debian 的 Linux 发行版，请在终端中运行以下命令来安装 Python 3.6 或更高版本。

```
sudo apt install python3.6
```



## 安装 Python 模块

成千上万的 Python 模块由社区积极开发和维护。这些模块极大地扩展了 Python 的功能，使用户能够使用他人针对常见问题已创建的解决方案。Python 模块的首选安装工具是 *pip*，它现在已成为官方 Python 发行版中包含的一个模块。借助 *pip*，用户可以从公共（例如，Python 包索引，或 PyPI）或私有在线存储库中搜索、下载和安装 Python 模块。在 macOS 和 Linux 系统上，pip 命令采用以下格式。其中，"-m" 选项请求 Python 解释器查找其后的模块（即下面命令中的 "pip"）并执行它。

```
python -m pip install SomePackage
```

上述命令将为你计算机上的默认 Python 检索并安装一个模块。要为特定版本的 Python 安装模块，请在 "python" 命令中包含版本号。

```
python3.x -m pip install SomePackage
```

pip 命令默认安装模块的最新版本。如果需要特定版本的模块，请在命令中包含版本号。例如，下面的命令将安装 Pygame 1.9.6 而不是最新版本（2.0.1，截至本书编写时）。

```
Zhiguos-MacBook-Pro-2:~ zhiguo$ python3.7 -m pip install pygame==1.9.6
Collecting pygame==1.9.6
  Downloading https://files.pythonhosted.org/packages/32/37/453bbb62f90feff2a2b75fc739b674319f5f6a8789d5d21c6d2d7d4d2face/pygame-1.9.6-cp37-cp37m-macosx_10_11_intel.whl (4.9MB)
    |████████████████████████████| 4.9MB 6.8MB/s
```

在 Windows 上，可以使用 Python 启动器（"py"）来启动特定版本。

该请求因被视为高风险而被拒绝



```python
>>> 'this is a string'
'this is a string'
>>> "this is a string"
'this is a string'
>>> print("this is a string")
this is a string
>>> print("\" can be used in a string")
" can be used in a string
```

*print()*函数通过省略引号，帮助在shell中生成更易读的输出。请注意上面代码框中的最后一条shell命令输出了一个字符串开头的双引号。由于Python语法规定双引号标记字符串的开始或结束，我们需要让Python解释器知道这个双引号只是字符串中的一个普通双引号。解决方案是用Python转义字符`"\"`（反斜杠）来转义这个双引号。此操作被称为“转义”，这在许多（如果不是全部）编程语言中都会见到，用于处理特殊字符（例如，`"\n"`表示换行）和语法保留字符。通过添加转义字符，`"\"`转义双引号，`"\\"`转义反斜杠。字符串也可以包含需要转义字符的特殊格式字符。制表符（`"\t"`）和换行符（`"\n"`）是很好的例子。

```
>>> print("\"")
"
>>> print("\\")
\
>>> print("this is a tab\t see it?\nstart a new line")
this is a tab		see it?
start a new line
```

Python的一个特点是字符串可以用`"+"`运算符连接，用`"*"`运算符重复。在下面的shell示例中，字符串`"Python"`被重复三次，然后与另一个字符串`"123"`连接或“粘合”在一起。

```
>>> 'Python' * 3 + '123'
'PythonPythonPython123'
```

字符串中的字符是被索引的，第一个字符索引为0，第二个字符索引为1，依此类推。索引从右到左时为负数。我们可以使用单个索引（在一对方括号内）来检索一个字符，或者使用索引范围来提取多个字符。

```
>>> s = "Python"
>>> s[0]
'P'
>>> s[-2]
'o'
>>> s[0:3]
'Pyt'
```

在上面显示的最后一条shell命令中，索引范围[0:3]从字符串`"Python"`中检索了前三个字符——`"Pyt"`。你可能想知道为什么这条命令没有提取第四个字符，即使它的索引（3）也在方括号内。最好将索引视为一个不可见的标记，表示其右侧的元素。当从右到左方向时，索引0的右侧没有字符，因此我们可以从字符串`"Python"`检索的第一个字符的索引是−1。

![](img/f9083d36bb917eabf5d445c531cdf2f6_17_0.png)

## 布尔值

布尔值是*True*或*False*。它们是比较和布尔运算的返回值。例如，语句`"3 < 5"`将返回*True*；语句`"True and False"`将返回*False*，而`"True and True"`将返回*True*。布尔值经常用于控制流语句中，例如在*if*语句中（详见后续章节）。
布尔值可以被解释为数字，*True* = 1，*False* = 0。因此，`"True + True"`将返回2。你也可以对其他Python数据类型执行布尔运算。对于数字，0是*False*，所有非零数字是*True*；对于像列表、元组、集合和字典这样的结构化数据（见下文），空的是*False*，非空的是*True*。Python还有一个常量*None*表示空值；将*None*与任何其他数据类型进行比较总是返回*False*。

## 列表

列表是一个由逗号分隔的、相同或不同数据类型的值序列。列表中的项可以通过索引访问，就像字符串一样。

```
>>> a = [1, 2, 3, 4]
>>> b = ['a', 1, [1, 2], 3.0]
>>> b[2]
[1, 2]
>>> b[-1]
3.0
>>> a + b
[1, 2, 3, 4, 'a', 1, [1, 2], 3.0]
```

与字符串一样，列表可以用`"+"`运算符连接（见上面的最后一条shell命令），用`"*"`运算符重复。列表是可变的。你可以改变一个列表，例如，用*append()*在末尾添加项，或者用*sort()*对项进行排序。其他可以在列表上执行的常见操作包括*count()*、*extend()*、*insert()*、*pop()*、*remove()*等。

## 元组

元组由逗号分隔的值组成。与列表类似，元组可以包含不同类型的元素序列，例如数字、字符串、列表和元组。元组中的项通常包含在一对圆括号（小括号）中，但我们在将元组传递给变量时可以省略圆括号。与列表不同，元组是不可变的。你不能删除或替换元组的元素。

```
>>> t = 1, 'a', 3.567, [1,2,3]
>>> t
(1, 'a', 3.567, [1, 2, 3])
```

空元组可以用一对圆括号()声明；单元素元组可以用该项后跟一个逗号声明。

```
>>> t = 0.4,
>>> t
(0.4,)
```

请注意上面的单元素元组在括号内有一个逗号。如果没有逗号，Python解释器将返回括号内括起来的值。

```
>>> t = (0.4)
>>> t
0.4
```

元组可用于存储脚本运行期间不应该更改的数据，例如，显示器的分辨率。

## 字典

字典有时被称为“关联内存”。字典是一组键值对，键和值由冒号分隔。空字典可以用一对花括号实例化。键可用于从字典中检索关联的值。例如，在下面的shell命令中，`d['A']`返回字典d中与键`'A'`关联的值，即65。要向现有字典添加新的键值对，只需在方括号中指定新键，并为其传递一个值，例如`d['D'] = 68`。

```
>>> d = {'A': 65, 'B': 66, 'C': 67}
>>> d['A']
65
>>> d['D'] = 68
>>> d
{'A': 65, 'B': 66, 'C': 67, 'D': 68}
```

有点令人困惑的是，你可以使用*list()*函数提取字典的键。此函数按照*键值*对添加到字典的顺序返回键。要检查单个键是否在字典中，请使用*in*运算符。

```
>>> list(d)
['A', 'B', 'C', 'D']
>>> 'C' in d
True
```

## 集合

集合包含唯一的（不重复的）和未排序的值；它符合集合的数学定义。集合用花括号或`set()`函数定义。请注意，要创建一个空集合，你必须使用`set()`函数，而不是`{}`；后者将创建一个空字典。

```
>>> {'a', 'a', 'a'}
set(['a'])
>>> set(['a', 'a', 'a'])
set(['a'])
```

与列表不同，集合中的项必须都是唯一的。利用这一特性，可以通过将列表转换为集合再转换回列表来快速删除列表中的重复项。

```
>>> x = [1, 2, 3, 4, 1, 2, 4, 5]
>>> list(set(x))
[1, 2, 3, 4, 5]
```

还有一些其他方便的方法可以用于集合。例如，`pop()`会随机从集合中移除一个项并返回它（不放回抽样）；`union()`方法组合两个集合，`intersection()`方法返回两个集合共有的项，而`difference()`方法返回一个集合，该集合是两个集合的差集。

```
>>> x = {1, 2, 3, 4, 5, 6, 7}
>>> x.pop()
1
>>> x
set([2, 3, 4, 5, 6, 7])
>>> y = {'a', 'b', 'c', 2, 3}
>>> x.union(y)
set(['a', 2, 3, 4, 5, 6, 7, 'c', 'b'])
>>> x.intersection(y)
set([2, 3])
>>> x.difference(y)
set([4, 5, 6, 7])
```

## 运算符

运算符是保留的关键字或字符，可用于对值和变量执行操作。Python支持的算术运算符包括加法（+）、减法（–）、乘法（*）、除法（/）、整除（//）、取模（%）和幂（**）。

对于逻辑运算（与、或、非），Python运算符是关键字*and*、*or*和*not*（全部小写）。例如，表达式`"True or False"`将返回*True*。

```
>>> True and True
True
>>> True or False
True
```

Python还允许我们比较两个值或变量，以查看它们是否相等（==）或不等（!=），或者一个是否大于（>）或小于（<）另一个，或者一个是否大于等于（>=）或小于等于（<=）另一个。

赋值运算符在Python中用于为变量赋值。=是最简单的赋值运算符；例如，`"x = 5"`将值`"5"`赋给变量`"x"`。Python还支持复合赋值运算符；例如，`"x += 1"`等同于`"x = x + 1"`（即，将x加1并将结果赋给x）。我们将在PsychoPy中操作动态刺激时经常使用复合运算符（见第2章）。

Python中其他常用的运算符包括身份运算符（*is*、*is not*）和成员运算符（*in*、*not in*）。这些运算符有助于使你的代码类似于自然语言。在下面的语句中，`"1 in x"`返回*True*，因为1是x（[1, 2, 3]）的成员。

```
>>> x = [1, 2, 3]
>>> x is False
False
>>> 1 in x
True
>>> 3 not in x
False
```

我们需要讨论的最后一件事是运算符优先级，即Python解释器首先计算哪些运算符。例如，在`"5 + 3 * 2"`中，乘法运算首先执行。无需深入细节；这个
```



## 数据转换

内置的 `type()` 函数可用于揭示数字或任何其他 Python 数据值的类型。空值 `None` 有其自身的数据类型，即 `NoneType`。

```
>>> a = 3.14
>>> type(a)
<class 'float'>
>>> type(True)
<class 'bool'>
>>> type(None)
<class 'NoneType'>
```

Python 有内置的数据类型转换函数。例如，`int()` 函数将浮点数或数字字符串转换为整数。`hex()` 函数将整数转换为十六进制字符串。`str()` 函数将数字或任何其他对象转换为字符串。

```
>>> int(10.24)
10
>>> int('110')
110
>>> hex(255)
'0xff'
>>> str(10.338)
'10.338'
```

## 控制流

在最直接的形式中，Python 脚本可能包含多个语句，这些语句可以逐行、依次求值和执行，如图 1.2 所示的脚本。然而，许多有用的脚本将涉及不止语句的顺序执行，并依赖于复杂的控制流机制。

在我们深入了解 Python 常用的控制流功能之前，值得注意的是，Python 语句是按缩进分组的，而不是像某些编程语言中那样使用花括号或圆括号。下面显示的代码片段将计算所有小于 100 的整数之和。我们将在后面讨论 `for` 循环；目前，只需注意语句 `x += i` 是 `for` 循环的一部分，如缩进所示。

```
x = 0
for i in range(100):
    x += i
print(x)
```

### if 语句

通常，一条语句只有在满足特定条件时才会执行（即条件执行）。例如，我们希望在注视十字在屏幕上显示 1000 毫秒后才呈现目标刺激，或者我们只在练习阶段被试准确率高于 80% 时才进入测试阶段。在 Python 中，简单的条件执行通常涉及以下格式的 `if` 语句。

```
if expression_a:
    do_something_a
elif expression_b:
    do_something_b
elif expression_c:
    do_something_c
else:
    do_something_d
```

如果“expression_a”为 True，Python 解释器将执行“do_something_a”；否则，解释器将评估其他表达式。`elif`（if-else）和 `else` 语句是可选的，但它们有助于确定是否满足多个条件之一。在下面的示例脚本中，我们首先在 shell 中显示一个提示，要求用户输入一个字符串并按 ENTER 键确认。然后，我们检查字符串的长度。

```
s = input('Enter a string here: ')
if len(s) < 5:
    print('Length of string: s < 5')
elif len(s) < 10:
    print('Length of string: 4 < s < 10')
else:
    print('Length of string: s > 9')
```

### for 语句

*for* 语句用于遍历序列（例如，字符串、列表、元组）或可迭代对象（例如，*range()* 函数的返回值）的元素。

```
for target_list in iterable_object:
    do_something_a
else:
    do_something_b
```

在求值 *for* 语句时，“iterable_object”中的项目将按顺序分配给“target_list”。else 子句是可选的；如果存在，当“iterable_object”中的项目耗尽时将执行它。如果需要，可以使用 `break` 语句来跳出 `for` 循环。

```
iterable = zip([1, 2, 3, 4, 5], [101, 102, 103, 104, 105])
print(iterable,'\n')
for i, j in iterable:
    print(i, j)
    if i > 4:
        break
print('Variables i and j will persist after the loop is finished')
print(i, j)
```

在此代码片段中，我们首先使用 *zip()* 函数构建一个元组列表（参见下面的 shell 输出）。借助 `for` 循环，我们然后遍历列表中的所有元组。*for* 语句中的“target_list”包含变量 *i* 和 *j*。在每次迭代中，我们将元组的第一个和第二个值分别传递给 *i* 和 *j*；然后在 shell 中打印 *i* 和 *j*。注意变量 *i* 和 *j* 在 `for` 循环结束后不会被清除。

```
[(1, 101), (2, 102), (3, 103), (4, 104), (5, 105)]
1 101
2 102
3 103
4 104
5 105
Variables i and j will persist after the loop is finished
5 105
```

### while 语句

只要条件表达式为真，*while* 循环中的语句就会重复执行。`while` 循环可以使用可选的“else”子句；当 `while` 循环终止时（例如，当条件表达式为假时），解释器将执行 else 子句。如果需要，可以使用 `break` 语句退出 `while` 循环。

```
while conditional_expression:
    do_something_a
else:
    do_something_b
```

在下面的代码片段中，“while”语句中的条件表达式是“i < 5”。在每次迭代中，变量 *i* 增加 1，然后在 shell 中打印出来。当条件表达式求值为 *false* 时，例如当 *i* 的值为 5 时，循环终止，*else* 部分打印出一条通知（即“while loop ended”）。

```
i = 0
while i < 5:
    i += 1
    print(i)
else:
    print('while loop ended')
```

*while* 部分的 shell 输出是从 1 到 5 的数字序列。

```
1
2
3
4
5
while loop ended
```

### 循环的更多用法

字典的 *items()* 方法是可迭代的，可用于遍历所有键值对。

```
dict = {'a':1, 'b':2, 'c':3}
for k, v in dict.items():
    print(k, v)
```

*enumerate()* 函数允许我们遍历并索引序列的元素，例如列表或元组。默认情况下，索引从 0 开始，但可以指定起始索引（例如，在下面的代码片段中为 1）。

```
s = ('a', 'b', 'c')
for i, v in enumerate(s, 1):
    print(i, v)
```

当你需要同时遍历两个或多个序列时，*zip()* 函数是另一个便捷的工具。

```
for k, v in zip(('a', 'b', 'c'), (1, 2, 3)):
    print(k, v)
```

*range()* 函数提供了另一种循环方式。

```
for i in range(1,5):
    print('This is item: ', i)
```

### 列表推导式

列表推导式是从另一个列表创建列表的一种简洁方式。例如，*range()* 函数可用于创建整数列表；`list(range(5))` 将返回 [0, 1, 2, 3, 4]。如果我们想创建一个所有小于 20 的偶数列表呢？一种繁琐的方法是声明一个空列表，然后使用循环添加每个偶数。

```
evens = []
for i in range(20):
    if i%2 == 0:
        evens.append(i)
```

使用列表推导式，只需一行代码即可解决此问题。

```
evens = [i for i in range(20) if i%2 == 0]
```

如上面的代码所示，列表推导式包含括号，括号内是一个表达式（*i*），后跟一个 `for` 语句，然后是零个或多个 `for` 或 `if` 语句。这是一个更复杂的例子。

```
>>> [(x, y) for x in [1, 2] for y in [1, 2, 3, 4] if x == y]
[(1, 1), (2, 2)]
```

使用列表推导式，还可以将函数应用于列表以创建新列表。在下面的语句中，我们将 *abs()* 函数应用于由 *range()* 函数生成的数字序列（-5 到 4）。

```
>>> [abs(x) for x in range(-5, 5)]
[5, 4, 3, 2, 1, 0, 1, 2, 3, 4]
```

Python 也支持集合推导式和字典推导式，尽管返回值分别是集合和字典。下面的字典推导式示例交换了字典 *y* 的键和值。

```
>>> y = {'a':1, 'b':2, 'c':3}
>>> {v:k for k, v in y.items()}
{1: 'a', 2: 'b', 3: 'c'}
```

## 函数

当需要在脚本中多次执行相同任务时，函数非常方便。Python 附带了许多内置函数，例如 *int()*、*list()*、*abs()* 等。我们也可以定义自定义函数，为实验脚本添加有用的功能。例如，在屏幕上绘制一个 Gabor 图形是值得在函数中实现的，这样每次绘制时我们都可以轻松地改变其位置、大小、空间频率等。函数定义以关键字 *def* 开头，后跟函数名和传递给函数的参数列表。参数本质上是传递给函数进行处理的变量（例如，Gabor 的大小、位置和空间频率）。函数体通常包含一个或多个语句，以及一个可选的指定函数要返回（输出）的值的行。

```
def function_name(arg_1, arg_2, ...):
    """Docstring"""
    Statement 1
    Statement 2
    ...
    return value
```

在 Python 中，函数的返回值是可选的；如果未指定返回值，函数将返回 *None*。对于一个将两个数字相加的函数，函数定义可以这样：

```
def my_add(number_1, number_2):
    """ Add up two numbers and return the sum. """
    my_sum = number_1 + number_2
    return my_sum
```

包含在三重引号中的文本是文档字符串，即函数的帮助信息。例如，*help(my_add)* 将返回“Add up two numbers and return the sum.”。我们通过向其传递两个数字来调用 *my_add()* 函数。

```
my_add(100, 200)
```



# 输出

对于程序的输出，我们可以使用 *print()* 函数将其呈现在标准输出设备（屏幕）上，或将其写入文件。

## 输出格式化

通常，将输出格式化为人类可读的格式会很有帮助。过去，使用 "%" 运算符是将值嵌入字符串的标准方式。例如，在下面的命令中，三个数字用“制表符”（\t）分隔。其中的 "%d" 是占位符，它们将被字符串后面元组中的值替换，即 (1, 2, 3)。

```
>>> print('%d\t%d\t%d' % (1, 2, 3))
1	2	3
```

对于浮点数，使用 % 运算符还可以在格式化字符串中指定小数点后的位数。例如，要保留三位小数，可以使用 "%.3f"，即以三位小数格式化一个浮点值（"f"）。

```
>>> print('PI = %.3f' % 3.1415926)
PI = 3.142
```

这种字符串格式化方法在 Python 3 中仍然有效；然而，现在推荐的方法是 *format()* 函数，它提供了更大的灵活性。例如，我们希望包含在字符串中的值不一定需要按顺序出现。在下面的语句中，第二个值 "eggs" 首先出现，因为第一个 {} 表达式引用的是值列表中的第二项。

```
>>> '{1} and {0}'.format('spam', 'eggs')
'eggs and spam'
```

关键字也可以用于格式化字符串。在下面的示例语句中，“Chinese food”由格式化字符串中的关键字 "food" 表示。

```
>>> '{food} is {adjective}.'.format(food='Chinese food', adjective='great')
'Chinese food is great.'
```

也可以使用 f-string（以 "f" 或 "F" 为前缀的字符串）将 Python 表达式的返回值嵌入字符串中。在下面的示例中，Python 表达式包含在 {} 中。我们希望包含在字符串中的值是 *math.pi*。冒号后面的部分指定了值的格式；整数 10 表示该值占用 10 个字符的宽度；".3f" 要求 Python 为浮点值 *math.pi* 显示三位小数。F-string 在 Python 3.6 版本中引入，并且在程序员中迅速流行起来。你将在本书附带的示例脚本中看到大量的 f-string。

```
>>> f'Pi is close to {math.pi:10.3f}'
'Pi is close to  3.142'
```

## 文件

实验任务通常涉及操作文件，例如，从文件中读取任务参数，或将从测试会话中收集的研究数据写入文件。要打开一个文件，最简单的解决方案是调用 *open()* 函数，该函数返回一个我们可以操作的文件对象，例如添加新的数据行。*open()* 函数接受两个参数：文件名和模式标志。

```
open(filename, mode)
```

第一个参数是指定文件名（包括路径）的字符串，第二个参数是指定操作模式的字符串。常用的操作模式如下所列。模式参数是可选的；如果省略模式参数，则默认为 ‘r’：
- ‘r’ —— 只读，文件不能被修改。
- ‘w’ —— 写入，用相同文件名覆盖现有文件。
- ‘a’ —— 追加，向具有相同文件名的现有文件追加内容。
- ‘r+’ —— 读写。

文件通常以“文本”模式操作，其中从文件读取或向文件写入字符字符串。要向文件写入字符串，请使用 *write()* 方法。要读取文件的内容，请使用 *read(size)* 方法。*size* 参数指定要读取的数据量（例如，要读取的字符数）。如果省略此选项，整个文件将被读入内存。你也可以调用 *readline()* 方法从文件中提取单行。重复调用 *readline()* 最终会到达文件末尾。在下面的示例脚本中，我们首先打开一个名为“file_op.txt”的文件，然后向其中写入三行，之后关闭文件。然后，我们打开该文件，使用 *readline()* 和 *read()* 读取其内容，然后将检索到的文本打印到标准输出（屏幕）。

```
#! /usr/bin/env python3
# 
# Filename: file_operation.py
# Author: Zhiguo Wang
# Date: 2/3/2020
# 
# Description:
# 打开、读取和写入纯文本文件
file_name = 'file_op.txt'
# 使用“写”权限打开文件，
# 向文件中写入三行文本，然后
# 关闭文件
print('Wring three lines of text to %s' % file_name)
file = open(file_name, 'w')
for i in range(3):
    file.write('This is line %d\n' % (i+1))
file.close()
# 以只读模式打开 file_op.txt，使用
# readline() 方法读取第一行，然后关闭文件
print('\n\nRead the first line in %s' % file_name)
file = open('file_op.txt', 'r')
line = file.readline()
print(line)
file.close()
# 以只读模式打开 file_op.txt，读取前四个字符
print('\n\nRead the first four characters in %s' % file_name)
file = open('file_op.txt', 'r')
txt = file.read(4)
print(txt)
file.close()
# 以只读模式打开 file_op.txt，然后遍历所有行
file = open('file_op.txt', 'r')
for line in file:
    print(line)
file.close()
# 在“with”语句中打开 file_op.txt
with open('file_op.txt', 'r') as file:
    for line in file:
        print(line.rstrip())
```

一种更快且更节省内存的方式是直接遍历文件对象来读取行（参见下面的代码片段）。我们也可以在“with”语句中打开文件，确保文件操作完成后文件能被正确关闭。

请注意，*readline()* 函数会提取一行，并将“换行”字符（\n）放在末尾。“换行”字符对于 Python 解释器判断是否到达文件末尾是必要的，因为文件的最后一行通常不以“换行”字符结尾。你可以使用字符串方法 *rstrip()* 去除末尾的“换行”字符。

## 模块

模块是你可以导入到脚本中以访问其定义的函数、类和常量的文件。模块可以是一个包含你在实验中频繁调用的自定义程序的脚本。它通常以“.py”扩展名结尾，并且模块名称可以通过全局变量“__name__”（两个下划线）访问。

```
>>> import pygame
>>> pygame.__name__
'pygame'
```

在 Python 中，一切（常量、函数等）都是对象。模块中的对象可以通过模块名后跟一个句点（"."）和对象名来访问。要访问模块中的对象，你需要使用 *import* 命令将模块导入到你的脚本或交互式解释器中。你可以导入一个模块并重命名它。

```
>>> import numpy as np
```

你可以从一个模块导入所有对象（通常不推荐这样做）。

```
>>> from pygame import *
```

你也可以从一个模块中选择性地导入几个对象。

```
>>> from math import sin, cos, hypot
```

## 选择一个 Python 模块来构建你的实验

计算机化的实验任务在某些方面可以被视为视频游戏。视觉和听觉刺激被呈现，参与者通过键盘、鼠标或游戏手柄对各种任务操纵做出反应。已经为视觉科学家开发了几个 Python 模块，例如 PsychoPy、pyexperiment 和 visionEGG。这些 Python 模块具有为计算机化实验精心实现的功能。本书将重点关注 PsychoPy，因为它被广泛使用且具有许多吸引人的特性（第 2 章）。我们还将简要介绍 Pygame，它对于某些研究来说是一个很好的轻量级解决方案（第 3 章）。

本书将涵盖构建实验任务所必需的工具和函数。关于 Pygame 的全面介绍，我推荐 Will McGugan 所著的 *Beginning Game Development with Python and Pygame: From Novice to Professional*。关于 PsychoPy，可以考虑 Jon Pierce 所著的 *Building Experiments in PsychoPy*。这是了解 PsychoPy 图形化编程界面的好参考书，但它也在面向更高级用户的章节中涵盖了编码。



# 第2章 使用PsychoPy构建实验


有几种Python模块或基于Python的工具可用于构建心理学实验。PsychoPy（也可作为独立应用程序使用）是最受欢迎的工具之一。PsychoPy严重依赖的底层库包括Pyglet、Pygame以及其他一些用于图像处理、视频和音频播放等的库。在这些库的基础上，是一套便捷的函数，用于生成复杂的视觉刺激（例如，棋盘格和Gabor斑块）、注册键盘和鼠标事件，以及与眼动仪、脑电图（EEG）和其他常用研究设备进行交互。PsychoPy还包括用于显示器校准、颜色转换等的实用工具。

作为一个积极维护且快速发展的研究工具，PsychoPy的部分功能不可避免地会过时，同时也会有新的功能出现。本章将涵盖本书撰写时仍然有效且可能在近期保持有效的核心功能。我将首先介绍PsychoPy的几个核心模块（例如，visual、monitors、events），并提供示例，然后介绍一种处理实验试次的简单方法。

## 安装PsychoPy

PsychoPy可以作为Python模块通过“pip”安装。例如，在命令提示符下执行“py -3.6 -m pip install psychopy”将为Windows上的Python 3.6安装PsychoPy及其所有依赖项。如果偏好图形用户界面，可以从[https://www.psychopy.org](https://www.psychopy.org/)免费下载Windows或macOS的PsychoPy独立版本进行安装。独立版本自带Python 3.6。它是一个自包含的Python环境，不会干扰计算机上安装的任何其他Python版本。

PsychoPy的独立版本具有一个图形编程界面——称为“Builder”——通过拖放功能组件到时间线上来构建实验任务。本书将不涉及Builder界面。相反，我们将专注于PsychoPy的“Coder”界面，该界面允许用户像使用另一个Python IDE一样编写和调试脚本。PsychoPy Coder界面由一个编辑器、一个Python shell和一个输出窗口组成，用于显示调试信息，例如警告、错误和脚本输出（见图2.1）。

在本书撰写时，PsychoPy的版本是3.2（[https://www.psychopy.org/](https://www.psychopy.org/)）。尽管如此，本书中包含的示例脚本也应在更新版本中有效。

## 一个基础的PsychoPy脚本

在我们详细讨论PsychoPy的各个模块之前，我们将首先浏览一个简短的脚本，以熟悉PsychoPy的基本元素。这个简短的脚本将在屏幕上显示一个漂移的Gabor，直到按下某个键。要运行此脚本，请在PsychoPy Coder中打开它，然后单击菜单栏上的运行按钮或按热键F5。

```python
#!/usr/bin/env python3
#
# Filename: first_script.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# A short but functioning script in PsychoPy

from psychopy import visual, core, event, monitors


# Set up the monitor parameters, so we can use 'deg' as the screen units
mon_mac15 = monitors.Monitor("mac15", distance=57.0, width=32.0)
mon_mac15.setSizePix([1280, 800])


# Open a window
win = visual.Window([800, 600], monitor=mon_mac15, units="deg")


# Prepare a Gabor in memory
gabor = visual.GratingStim(win, tex="sin", mask="gauss", size=6.0,
                          ori=45.0)


# Draw the Gabor on screen and wait for a key press
while not event.getKeys():
    # Draw the Gabor on screen
    gabor.draw()
    win.flip()

    # Update the phase following each screen refresh
    gabor.phase += 0.05


# close the window and quit PsychoPy
win.close()
core.quit()
```

这个脚本的结构非常直接。我们首先导入此脚本所需的PsychoPy模块，特别是*visual*、*core*、*event*和*monitor*模块。然后，我们使用*monitor.Monitor()*创建一个Monitor对象，用于存储各种显示器参数，例如眼屏距离（厘米）、屏幕宽度（厘米）和原始屏幕分辨率（像素）。

```python
mon_mac15 = monitors.Monitor("mac15", distance=57.0, width=32.0)
mon_mac15.setSizePix([1280, 800])
```

有了正确的显示器参数，我们就可以使用*visual.Window()*打开一个窗口。我们将在后续章节详细讨论*visual.Window()*的常用参数。这里我们指定了屏幕尺寸（像素）、显示器配置以及我们将用于控制刺激大小的屏幕单位。

```python
win = visual.Window([800, 600], monitor=mon_mac15, units="deg")
```

PsychoPy的优点之一是它允许你在测试过程中动态地操纵刺激的属性（例如，位置、颜色、空间频率、相位等）。在这个脚本中，我们首先使用*visual.GratingStim()*创建一个Gabor斑块。我们将其大小设置为6.0°视觉角（我们稍后将讨论屏幕单位），方向设置为45.0°。

```python
gabor = visual.GratingStim(win, tex="sin", mask="gauss", size=6.0,
                           ori=45.0)
```

我们调用*draw()*方法在视频内存中准备Gabor；然后，我们调用*flip()*函数将其显示在屏幕上。<sup>1</sup> 我们在*while*循环中重复这些操作，并在每次屏幕刷新后更新Gabor的相位（增加0.05）。因此，Gabor看起来在屏幕上漂移。

```python
while not event.getKeys():
    # Draw the Gabor on screen
    gabor.draw()
    win.flip()

    # Update the phase of the Gabor following each screen refresh
    gabor.phase += 0.05
```

> 现代显卡都支持硬件双重缓冲。在任何时刻，前缓冲区中的内容都在屏幕上被主动显示，而后缓冲区则正在被绘制。当后缓冲区中的绘制完成后，可以切换（翻转）两个缓冲区，使后缓冲区成为前缓冲区，其内容显示在屏幕上，通常与显示器的垂直消隐信号同步。

event.getKeys()函数将返回自上次调用此函数以来你按下的键的列表。我们在while循环中使用“not event.getKeys()”作为条件表达式。只要event.getKeys()返回的列表（键的列表）为空，while循环就会继续。如果列表不为空（例如，如果按下了某个键），我们就会中断循环并关闭PsychoPy窗口。

这个简短的脚本需要PsychoPy的visual、core、event和monitors模块。visual模块包含窗口管理和视觉刺激生成的例程；core模块包含与计时相关的基础功能（例如，时钟）。event模块处理键盘和鼠标事件，而monitors模块提供显示器配置工具。根据你的实验脚本的性质和复杂程度，你可能需要使用其他PsychoPy模块，例如hardware、data、sound和gui。本章将重点介绍对眼动追踪研究至关重要的模块，特别是与视觉刺激生成和键盘/鼠标事件注册相关的模块。关于PsychoPy及其各种功能的概述，请参阅Pierce等人（2019）以及Pierce和Macaskill（2018）。

## 打开一个窗口

PsychoPy窗口本质上是你的视觉刺激的容器，打开窗口通常是实验脚本的第一步。在调用visual.Window()打开PsychoPy窗口时，可以配置许多参数。通常，采用默认参数值是安全的，但也有几个例外，例如size、color、fullscr和units。所有参数的详细信息都列在PsychoPy文档中。这里我们将重点介绍几个。

```python
visual.Window(size=(800, 600), pos=None, color=(0, 0, 0), colorSpace='rgb',
    rgb=None, dkl=None, lms=None, fullscr=None, allowGUI=None, monitor=None,
    bitsMode=None, winType=None, units=None, gamma=None, blendMode='avg',
    screen=0, viewScale=None, viewPos=None, viewOri=0.0, waitBlanking=True,
    allowStencil=False, multiSample=False, numSamples=2, stereo=False,
    name='window1', checkTiming=True, useFBO=False, useRetina=True,
    autoLog=True, gammaErrorPolicy='raise', bpc=(8, 8, 8), depthBits=8, stencilBits=8, backendConf=None)
```

## 屏幕单位

计算机图形学中的屏幕单位是“像素”。屏幕左上角的像素坐标通常是(0, 0)；屏幕的右下角对应于水平和垂直像素的最大数量减1。一

PsychoPy 在屏幕坐标原点方面与传统惯例不同，其屏幕坐标原点位于屏幕中心，负值向左下延伸，正值向右上延伸，与笛卡尔坐标系一致。

除了屏幕像素，PsychoPy 还支持其他几种屏幕单位。在视觉科学中最有用的屏幕单位是“视觉角度”（以度为单位），它反映了物体在视网膜上的大小（参见图 2.2 的示意图）。

像素是计算机图形学的原生单位。为了在显示器上绘制一条长 1°（视觉角度）的线，我们需要知道 1° 视觉角度对应多少像素。要获取此信息，我们需要屏幕的分辨率（以像素为单位）、可见屏幕区域的物理尺寸（以厘米为单位）以及眼睛到屏幕的距离（以厘米为单位）。如果我们考虑到大多数计算机显示器都是平面的，眼睛到屏幕的距离会随注视位置而变化，情况可能会更复杂。在 PsychoPy 中，您可以使用以下视觉角度单位之一：

-   *deg*——假设 1 度的视觉角度在屏幕的所有部分跨越相同数量的像素。
-   *degFlatPos*——仅针对刺激位置校正屏幕平坦度，不改变刺激的大小和形状。
-   *degFlat*——针对刺激的每个顶点校正屏幕平坦度，因此正方形在周边会变大并变成菱形。

除了视觉角度度数，PsychoPy 还支持以下屏幕单位：

-   *norm*——归一化，可见屏幕区域在 x 和 y 方向的范围从 -1 到 1。
-   *cm*——屏幕上的厘米。
-   *height*——相对于屏幕高度。垂直屏幕范围是 -0.5 到 0.5；对于 4:3 比例的屏幕，水平屏幕范围是 -0.67 到 0.67。
-   *pix*——屏幕像素。

屏幕像素（"pix"）是我为眼动追踪研究推荐的单位，因为追踪器返回的注视位置是以屏幕像素坐标表示的。

## Monitor

为了在所需的屏幕单位（例如视觉角度度数）中正确呈现刺激，PsychoPy 需要有关显示器的一些信息，例如观看距离、屏幕的物理尺寸和分辨率。这些参数可以在 PsychoPy Coder 界面中配置，但我强烈建议定义一个 *Monitor* 对象来明确指定这些参数。这种做法提高了代码的透明度。

在下面的代码片段中，我们创建了一个 *Monitor* 对象，将其命名为“mac15”，将屏幕分辨率设置为 1280 × 800 像素，并将屏幕宽度和观看距离分别设置为 32 厘米和 57 厘米。然后，在打开新的 PsychoPy 窗口时，我们将此 *Monitor* 对象传递给 *visual.Window()* 的“monitor”参数。

```
mon_mac15 = monitors.Monitor("mac15", distance=57.0, width=32.0)
mon_mac15.setSizePix([1280, 800])
win = visual.Window([800, 600], monitor=mon_mac15, units="deg")
```

## Gamma

在计算机图形学中，输出设备（例如显示器或打印机）并不总是给出请求的输出。例如，黑色和白色的 RGB 值分别是 (0, 0, 0) 和 (255, 255, 255)。您可以想象，将 RGB 三元组中的值从 0 增加到 255 将产生亮度线性增加的灰度。如图 2.3 所示，情况并非如此；屏幕上的结果灰度不是线性的，而是遵循 gamma 函数（最简单的形式为 $y = x^\gamma$）。

视频输出中的非线性在许多实验任务中通常不是大问题，但它很容易搞乱测量知觉阈值的心理物理学任务。PsychoPy 提供了从测量的屏幕亮度推导 gamma 值的函数；有关详细信息，请参阅 PsyPsychoPy 文档的 *monitors* 部分。

![](img/f9083d36bb917eabf5d445c531cdf2f6_41_0.png)

**Fig. 2.3** 计算机显示器的非线性输出通常遵循 gamma 函数。此图说明了使用光度计测量的屏幕亮度如何随请求的 RGB 值变化。

## Vertical Blanking

老式阴极射线管（CRT）显示器通过在屏幕上以水平线图案扫描电子束来显示图像。在每行结束时，电子束返回到下一行的起始位置（水平回扫）；在最后一行结束时，电子束返回到屏幕顶部（垂直回扫）。显示器在水平和垂直回扫期间使电子束空白以避免显示回扫线（参见图 2.4 的示意图）。显示器的刷新率精确地描述了它绘制完整屏幕的速度。60 Hz 显示器将每秒重绘屏幕 60 次；因此，要绘制完整屏幕，显示器需要 1000/60 = 约 16.67 毫秒。

这意味着图像的像素不会同时显示，而是一次一个地出现在屏幕上。我们可以随时请求显示器绘制图像，但最好等到下一次垂直回扫。否则，您可能会看到屏幕撕裂——对象的“下部”在其“上部”之前绘制。现代液晶显示器（LCD）不再依赖电子束，但许多 LCD 显示器仍然以类似方式更新屏幕。

![](img/f9083d36bb917eabf5d445c531cdf2f6_42_0.png)

视觉刺激首先绘制在内存缓冲区中，我们需要调用 *flip()* 函数将缓冲区的内容显示在屏幕上。将“waitBlanking”参数设置为 *True* 可确保 *flip()* 函数在收到垂直空白信号之前不执行。因此，*flip()* 返回的时间是新屏幕的实际开始时间。

## Call a Function on Window Flip

PsychoPy 中窗口对象的一个方便方法是 *callOnFlip()*，即在我们 *flip()* 窗口的同时执行某些操作。例如，我们可以使用此方法发送 TTL 信号（参见第 7 章）以在 EEG 数据中标记视觉刺激的起始时间。
*callOnFlip()* 的第一个参数是在即将到来的窗口翻转时要执行的函数。其他参数是您通常会直接传递给此函数的参数。下面的示例脚本首先定义了一个打印当前时间的函数，即 *print_time()*。然后，我们请求 PsychoPy 在即将到来的窗口翻转时执行此函数。窗口翻转后，我们打印出当前时间以检查 *print_time()* 函数的执行时间是否与窗口翻转时间相同。由于 *print_time()* 函数返回时间很短，这两个时间戳应该匹配。

```
#!/usr/bin/env python3
#
# Filename: demo_callOnFlip.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# Check the timing accuracy of the .callonFlip() function

from psychopy import visual, core

win = visual.Window(size=[1200, 800], units="pix", fullscr=True)

# A function to print out the current time
def print_time():
    current_t = core.getTime()
    print(f'print_time() executed at time: {current_t:.3f}')

# In a for-loop, check if print_time() is executed at the same time as
# the window flip
for i in range(10):
    win.callOnFlip(print_time)
    flip_t = win.flip()
    print(f'Actual window flipping time was: {flip_t:.3f}')
    core.wait(0.5)

# Close the window and quit PsychoPy
win.close()
core.quit()
```

## Taking Screenshots

PsychoPy 的 `visual.Window()` 对象还有其他一些有用的方法。例如，`fps()` 方法返回自上次调用此函数或自窗口初始打开以来的帧率估计值。`getActualFrameRate()` 方法将运行一个测试并报告屏幕的帧率。您还可以使用 `getMovieFrame()` 和 `saveMovieFrames()` 方法将屏幕内容捕获为图像或视频。下面的简短脚本说明了这些功能。截屏可能很耗时，不建议用于时间关键型任务。

```
# Filename: demo_screenshot.py
# Author: Zhiguo Wang
# Date: 11/7/2020
#
# Description:
# Get the actual frame rate, then take a screenshot

from psychopy import visual, core

# Open a window
win = visual.Window(size=[800, 600], units="pix")

# Get frame rate (frame per second)
fps = win.getActualFrameRate()
print(f'Frame rate is: {fps} FPS')

# Capture the screen
win.color = (0, 0, 0)
win.getMovieFrame()

# Show the screen for 1.0 second
win.flip()
core.wait(1.0)

# Save captured screen to a JPEG
win.saveMovieFrames("gray_window.jpg")

# Quit PsychoPy
win.close()
core.quit()
```

上述脚本的输出显示，我的 MacBook 的实际帧率为 60 FPS（帧/秒）。

```
Frame rate is: 60.006520908485754 FPS
```



## 视觉刺激

PsychoPy 的一大优势在于它支持多种视觉刺激类型，包括形状、图像、文本和模式（例如棋盘格）。本节将简要介绍一些较常使用的刺激类型。

## 形状

PsychoPy 可以绘制多种形状，例如矩形、圆形、多边形，当然还有线条。除了专用的绘图函数如 *visual.Rect()*、*visual.Circle()*、*visual.Polygon()* 和 *visual.Line()*，PsychoPy 还有一个名为 *visual.ShapeStim()* 的抽象类，它能够绘制具有任意顶点数量的形状。

```
visual.ShapeStim(win, units='', colorSpace='rgb', fillColor=False, lineColor=False, lineWidth=1.5, vertices=((-0.5, 0), (0, 0.5), (0.5, 0)), windingRule=None, closeShape=True, pos=(0, 0), size=1, ori=0.0, opacity=1.0, contrast=1.0, depth=0, interpolate=True, name=None, autoLog=None, autoDraw=False, color=False, lineRGB=False, fillRGB=False, fillColorSpace=None, lineColorSpace=None)
```

下面的代码展示了如何使用 *visual.ShapeStim()* 绘制线条和矩形；对于线条，需要将 "closeShape" 参数设置为 *False*。其他形状函数都是 *visual.ShapeStim()* 的特例。

```
#!/usr/bin/env python3
#
# Filename: shapes.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# Drawing in PsychoPy

from psychopy import visual, event, core

# Open a Window
win = visual.Window(size=[800, 600], units='pix')

# Line
line_vertices = [(-400, -300), (400, 300)]
line = visual.ShapeStim(win, vertices=line_vertices,
lineColor='white', closeShape=False)

# Rectangle
rect_vertices = [(-400, -300), (-320, -300), (-320, -240), (-400, -240)]
rect = visual.ShapeStim(win, vertices=rect_vertices,
fillColor='blue', lineWidth=0)

# Polygon
poly = visual.Polygon(win, edges=6, radius=100, fillColor='green')

# Move the rectangle along the line and change the filling color of
# the polygon when it overlaps with the rectangle
while True:
    if rect.overlaps(poly):
        poly.fillColor = 'red'
    else:
        poly.fillColor = 'green'
    line.draw()
    poly.draw()
    rect.draw()
    win.flip()
    # Update the position of the rectangle following each flip
    rect.pos += (4, 3)
    # Break out when the rectangle reaches the end of the line
    if rect.contains((400, 300)):
        break

# Close the window and quit PsychoPy
win.close()
core.quit()
```

上面的短脚本会持续更新矩形的位置，使其沿着我们在屏幕上绘制的线条移动。当然，如果需要，你也可以动态地改变它的颜色、大小等。

*visual.ShapeStim()* 的一个有用特性是 *contains()* 方法，它用于检查屏幕上的点 (x, y) 是否位于形状的边界内。在上面的示例脚本中，我们使用 *contains()* 来检查屏幕的右上角是否在矩形内；如果是，我们就终止任务。

如上所述，有像 *visual.Rect()* 这样的专用方法可用于在 PsychoPy 中绘制各种形状。在示例脚本中，我们使用 *visual.Polygon()* 在屏幕中心绘制了一个六边形，我们在其中指定了多边形的边数 (6) 和半径。

```
poly = visual.Polygon(win, edges=6, radius=100, fillColor='green')
```

*overlaps()* 方法是 *visual.ShapeStim()* 类的另一个有用特性。它允许你检查一个形状是否与另一个形状重叠。在示例脚本中，我们检查矩形是否与六边形重叠。如果是，我们将六边形的颜色更改为 'red'。

```
if rect.overlaps(poly):
    poly.fillColor = 'red'
else:
    poly.fillColor = 'green'
```

## GratingStim

*visual.GratingStim()* 是 PsychoPy 中最多功能的视觉刺激之一。它是一个纹理，后面跟着一个可选的透明蒙版（也称为滤波器）。纹理和蒙版都可以是任意的位图，这些位图可以在水平或垂直方向上重复（循环），例如，光栅、Gabor 刺激块（带有高斯蒙版的光栅）和棋盘格。

```
visual.GratingStim(win, tex='sin', mask='none', units='', pos=(0.0, 0.0), size=None, sf=None, ori=0.0, phase=(0.0, 0.0), texRes=128, rgb=None, dkl=None, lms=None, color=(1.0, 1.0, 1.0), colorSpace='rgb', contrast=1.0, opacity=None, depth=0, rgbPedestal=(0.0, 0.0, 0.0), interpolate=False, blendmode='avg', name=None, autoLog=None, autoDraw=False, maskParams=None)
```

在这里，我们将简要介绍一些常用的参数和方法，当然，会附带示例。纹理（“tex”）参数可以是 'sin'（正弦波）、'sqr'（方波）、'saw'（锯齿波）、'triangle wave'（三角波），或 *None*（默认）。纹理也可以是尺寸为 2 的幂（例如 128 × 128）的图像，或者值在 -1 和 1 之间的 NumPy 数组 (<https://numpy.org>)。“mask”参数可以设置为 'circle'、'gauss'（二维高斯滤波器）、'raisedCos'（升余弦滤波器）、'cross' 或 *None*。关于 PsychoPy 中纹理和蒙版的详细讨论，我推荐 Sebastiaan Mathot 的一个优秀教程。

*visual.GratingStim()* 的另一个关键参数是空间频率（“sf”）。设置 “sf” 参数时，我们应该考虑屏幕单位。如果屏幕单位是像素（'pix'），空间频率必须是 1 的分数，例如 *sf* = 1/20.0，因为无法在单个像素内重复位图。

![](img/f9083d36bb917eabf5d445c531cdf2f6_48_0.png)

图 2.5 *visual.GratingStim()* 可用于生成各种视觉模式

```
#!/usr/bin/env python3
#
# Filename: demo_GratingStim.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# The GratingStim() function in PsychoPy

from psychopy import visual, core
import numpy as np

# Open a window
win = visual.Window(size=(600, 400), units="pix", color=[0, 0, 0])

# Prepare the stimuli in memory
grating = visual.GratingStim(win, tex='sqr', mask=None, size=128, sf=1/32.0, pos=(-200, 100))
gabor = visual.GratingStim(win, tex='sin', mask='gauss', size=128, sf=1/32.0, pos=(0, 100))
checker = visual.GratingStim(win, tex='sqrXsqr', mask='circle', size=128, sf=1/32.0, pos=(200, 100))
# Customize texture
# a 8 x 8 grid of random values between -1 and 1
custom_texture = np.random.random((8, 8))*2 - 1
numpy_texture = visual.GratingStim(win, tex=custom_texture, mask=None, size=128, pos=(-200, -100))
# Use an image as the texture
image_texture = visual.GratingStim(win, tex='texture.png', mask='raisedCos', size=128, pos=(0, -100))
# You get a rectangle with no texture or mask
no_texture = visual.GratingStim(win, tex=None, mask=None, size=128, pos=(200, -100))

# Show the stimuli
grating.draw()
gabor.draw()
checker.draw()
numpy_texture.draw()
image_texture.draw()
no_texture.draw()
win.flip()

# Take a screenshot and save it to a PNG
win.getMovieFrame()
```

该示例脚本将纹理设置为方波、正弦波、棋盘格、图像以及一个值在 -1 和 1 之间随机的 8 × 8 NumPy 数组。蒙版被设置为 None、“gauss”、“circle” 或 “raisedCos”。如果纹理和蒙版参数都设置为 *None*，结果将是一个明亮的正方形，因为默认对比度是 1（最大值）。你需要一个名为 “texture.png” 的 128 × 128（像素）PNG 图像文件才能运行此脚本。最终屏幕效果请参见图 2.5。

## TextStim

在屏幕上呈现文本并不像听起来那么简单。虽然向被试显示文本消息相对简单，但在 PsychoPy 中为阅读任务正确格式化文本可能具有挑战性。例如，在眼动追踪任务中，最好将文本分割成兴趣区，以方便后续的数据分析。可以使用 *visual.TextStim()* 或 *visual.TextBox()* 来呈现文本刺激，但 PsychoPy 中的文本渲染通常较慢。在某些场景下，在测试期间动态更新文本可能不是一个好主意。这里我们简要讨论一下 *visual.TextStim()* 的几个参数。示例脚本请参见 *Aperture* 部分。

```
visual.TextStim(win, text='Hello World', font='', pos=(0.0, 0.0), depth=0, rgb=None, color=(1.0, 1.0, 1.0), colorSpace='rgb', opacity=1.0, contrast=1.0, units='', ori=0.0, height=None, antialias=True, bold=False, italic=False, alignHoriz=None, alignVert=None, alignText='center', anchorHoriz='center', anchorVert='center', fontFiles=(), wrapWidth=None, flipHoriz=False, flipVert=False, languageStyle='LTR', name=None, autoLog=None)
```



## 字体与字体文件

“字体”参数需要指定一个系统字体来显示文本。可以传递给`visual.TextStim()`的确切字体名称取决于操作系统。在macOS上，可以通过“字体册”应用程序找到字体名称。在Windows上，可以通过控制面板中的“字体”部分列出字体名称。目前没有简单的方法可以以编程方式检索所有可用系统字体的名称。但是，由于Matplotlib模块是PsychoPy的依赖项，因此可以使用`matplotlib.font_manager`来检索系统字体的名称。在下面的代码片段中，`get_fontconfig_fonts()`返回所有字体文件；然后我们使用`get_name()`来获取字体的名称。从命令行运行此脚本应该会返回你可以在PsychoPy中使用的所有字体名称。

```
#!/usr/bin/env python3
#
# Filename: get_fontNames.py
# Author: Zhiguo Wang
# Date: 2/7/2020
#
# Description:
# Retrieve the names of all available system fonts
# Run this script from the command line

from matplotlib import font_manager


f_list = font_manager.get_fontconfig_fonts()
f_names = []
for font in f_list:
    try:
        f = font_manager.FontProperties(fname=font).get_name()
        f_names.append(f)
    except:
        pass

print(f_names)
```

## 从右到左文本

此参数只能在初始化`TextStim()`对象时设置。此参数有助于正确显示某些从右到左书写的语言（例如希伯来语）的文本。此参数的默认值是‘LTR’（从左到右，区分大小写）；将其设置为‘RTL’将正确显示从右到左语言的文本。

## 换行宽度

此参数指定文本在换行前应运行的宽度。如果我们没有显式设置*TextStim()*的单位，则*wrapWidth*参数的单位将与屏幕相同。

```
text = visual.TextStim(win, text="Moving window example by Zhiguo "*24,
                  height=30, color='black', wrapWidth=760)
```

## 光圈

PsychoPy的*visual*模块允许用户设置一个“光圈”来隐藏或显示窗口的一部分。

```
visual.Aperture(win, size=1, pos=(0, 0), ori=0, nVert=120,
                shape='circle', inverted=False, units=None, name=None, autoLog=None)
```

要使用光圈功能，我们需要打开一个启用了*allowStencil*参数的窗口。

```
win = visual.Window(size=(800, 600), units="pix", allowStencil=True)
```

设置光圈只需一行代码。“shape”参数可以说是最重要的参数；它可以是“circle”、“triangle”，或者更有用的是一个包含手绘形状顶点的列表。如果需要，可以将“inverted”参数设置为*True*以显示光圈外部的内容，而不是内部的内容。结合能够将注视数据传回运行PsychoPy的计算机的高速眼动仪，此功能可用于创建注视依赖掩码，模拟黄斑变性情况（见图2.6）。

我使用以下脚本生成了图2.6。该脚本使用鼠标位置来模拟注视，而不是使用眼动仪传递注视数据，盲点随鼠标移动。

```
#!/usr/bin/env python3
#
# Filename: demo_aperture.py
# Author: Zhiguo Wang
# Date: 2/7/2020
#
# Description:
# Simulating a macular degeneration condition in PsychoPy

from psychopy import visual, core, event


# Open a window
win = visual.Window(size=(800, 600), units="pix", allowStencil=True)

# Create an aperture of arbitrary shape
vert = [(0.1, .50), (.45, .20), (.10, -.5), (-.60, -.5), (-.5, .20)]
apt = visual.Aperture(win, size=200, shape=vert, inverted=True)
apt.enabled = True

# Initialize a mouse object
mouse = event.Mouse(visible=False)

# Prepare the stimuli
text = visual.TextStim(win, text="Moving window example by Zhiguo "*24,
                       height=30, color='black', wrapWidth=760)

# Mouse-contingent moving window
while not event.getKeys():
    apt.pos = mouse.getPos()
    text.draw()
    win.flip()

# Close the window and quit PsychoPy
win.close()
core.quit()
```

图 2.6 使用光圈模拟黄斑变性情况

![](img/f9083d36bb917eabf5d445c531cdf2f6_54_0.png)

PsychoPy还支持其他类型的视觉刺激，例如随机点、径向刺激（例如旋转楔形）、评定量表、视频等等。要了解更多关于这些刺激的信息，值得查看可以从PsychoPy Coder菜单访问的各种示例脚本。

## 鼠标

鼠标是许多实验任务中不可或缺的交互渠道。一些研究人员甚至利用鼠标移动轨迹来探究决策过程的时间动态，尽管鼠标位置样本的计时精度可能存在问题。要在项目中使用鼠标，首先用`event.Mouse()`创建一个鼠标对象。然后，我们可以访问鼠标对象的各种属性和方法。例如，`getPos()`将返回当前鼠标位置，`setPos()`将把鼠标光标置于给定的屏幕位置。

下面的短脚本演示了最常用的鼠标功能。任务很简单：我们在屏幕上呈现两个选项，并指示被试移动鼠标点击其中一个选项。我们在鼠标移动时绘制其运动轨迹。

```
#!/usr/bin/env python3
#
# Filename: demo_mouse.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A short demo illustrating the various mouse functions in PsychoPy

from psychopy import visual, event, core


# Open a window
win = visual.Window(size=(800, 600), winType='pyglet', units='pix')

# Create a Mouse object
mouse = event.Mouse(visible=True, win=win)

# Prepare the stimuli in memory
text_prompt = visual.TextStim(win=win, text='Do you like PsychoPy?',
                             height=30, pos=(0, 250))
text_yes = visual.TextStim(win=win, text='YES', height=30,
                          pos=(-200, 150), color='red')
text_no = visual.TextStim(win=win, text='NO',  height=30,
                         pos=(200, 150), color='green')
circle_yes = visual.Polygon(win=win, edges=32, radius=60,
                           pos=(-200, 150), fillColor='white')
circle_no = visual.Polygon(win=win, edges=32, radius=60,
                          pos=(200, 150), fillColor='white')
fix_cross = visual.TextStim(win=win, text='+', height=30, pos=(0, -150))
mouse_traj = visual.ShapeStim(win=win, lineColor='black',
                              closeShape=False, lineWidth=5)

# Clear cached events
event.clearEvents()

# Set the mouse position, so the movement starts from the fixation cross
mouse.setPos((0, -150))

# Use a list to store the mouse position
traj = [mouse.getPos()]

# In a while loop, check if the "yes" or "no" circle has been clicked
while not (mouse.isPressedIn(circle_no) or mouse.
           isPressedIn(circle_yes)):
    # Following a position change, add the new mouse position to 'traj'
    if mouse.mouseMoved():
        traj.append(mouse.getPos())

    # Put stimuli on display and draw the mouse trajectory
    text_prompt.draw()
    circle_no.draw()
    circle_yes.draw()
    text_no.draw()
    text_yes.draw()
    fix_cross.draw()
    mouse_traj.vertices = traj  # this can be slow
    mouse_traj.draw()
    win.flip()

# Close the window and quit PsychoPy
win.close()
core.quit()
```

该脚本本身相对简单；这里唯一值得一提的是*isPressedIn()*方法，我们用它来检查某个视觉刺激是否被点击。建议在脚本开头调用*event.clearEvents()*，这样缓存的鼠标和键盘事件就不会干扰响应记录。此脚本会在你移动鼠标时绘制轨迹，直到你点击“YES”或“NO”响应选项（见图2.7）。

## 键盘

PsychoPy提供了多种处理键盘事件的方法。最简单的解决方案是使用*event.getKeys()*和*event.waitKeys()*。这两种方法的计时精度都不是很好。当实验任务的计时至关重要时，推荐的解决方案是*keyboard*模块，它封装了来自Psychtoolbox的PsychHID库。

## 使用事件模块监控键盘事件

*event.waitKeys()*函数在等待键盘输入时会暂停一切。另一方面，*event.getKeys()*函数通常用于在*while*循环中检查是否按下了任何键。这两个函数都要求用户指定一个“keyList”参数，即*keyList = ['z', 'slash']*将过滤掉除z和slash之外的所有键。棘手的是按键的名称（例如“enter”、“backslash”）在不同平台上并不一致。有关可能的按键名称的完整列表，请参见[https://www.pygame.org/docs/ref/key.html](https://www.pygame.org/docs/ref/key.html)。



图 2.7 决策任务中的鼠标轨迹

已记录在案。然而，只需几行代码就能弄清楚按键名称，这很简单。

```python
from psychopy import visual, event, core
my = visual.Window(size=(100, 100))
while True:
    key = event.waitKeys(timeStamped=True)
    print(key)
```

此代码片段的 shell 输出如下所示。`event.waitKeys()` 函数返回一个按下的按键列表。由于我们将 `timeStamped` 参数设置为 `True`，所有按键都带有时间戳。

```python
[['a', 5.818389608990401]]
[['b', 6.602048815984745]]
[['apostrophe', 13.980140805011615]]
[['slash', 15.94004777900409]]
[['backslash', 18.18008749600267]]
[['return', 19.80443760601338]]
```

## 使用 PsychHID 监控键盘事件

使用 Psychtoolbox PsychHID 库注册键盘事件是 PsychoPy 的一项新功能。此功能仅适用于 64 位 Python；对于 32 位 Python，它会回退到 `event.getKeys()`。

```python
#!/usr/bin/env python3
#
# Filename: demo_PsychHID.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# Using PsychHID to register keyboard events in PsychoPy

from psychopy.hardware import keyboard
from psychopy import core, visual

win = visual.Window((200, 200))

# Create a keyboard object
kb = keyboard.Keyboard()

# We define a function to print out the key presses
def waitKey():
    ''' a function to detect a single keypress'''

    got_key = False
    while not got_key:
        keys = kb.getKeys()
        if keys:
            for key in keys:
                print(key.name, key.duration, key.rt, key.tDown)
            got_key = True

# A simple response time task
# Change the window color following each key press
for i in range(10):
    win.color = (i % 2 * 1.0, -1, -1)
    win.flip()
    kb.clearEvents()
    kb.clock.reset()  # reset the clock
    waitKey()

# Close the window and quit PsychoPy
win.close()
core.quit()
```

在示例脚本中，我们首先初始化一个 PsychHID Keyboard，它接受以下参数。

```python
keyboard.Keyboard(device=-1,
                   bufferSize=10000,
                   waitForStart=False,
                   clock=None)
```

“device” 参数仅适用于 Linux 和 macOS，它允许用户从多个键盘设备中进行选择，然后调用 `start()` 和 `stop()` 来切换不同键盘设备的输入。当设置为 −1 时，PsychoPy 将使用默认键盘。`bufferSize` 参数指定在开始丢弃最早的按键之前，缓冲区中存储多少次按键。你还可以提供一个 “clock” 参数来指定使用哪个 `core.Clock()` 对象，³ 如果不提供，PsychoPy 将使用全局时钟。“waitForStart” 参数通常设置为 `False`，因为通常无需手动启动/停止轮询键盘。

要监控键盘事件，在 `while` 循环中，我们调用 `getKeys()` 来检索缓存的按键事件列表，从中可以提取按键名称、持续时间（从按下到释放）、响应时间（从最近一次时钟重置开始）以及按键的时间戳。

## 试次控制

一个实验任务通常涉及行为的重复测量，每次测量被称为一个“试次”。大多数眼动实验中的一个试次通常包含多个事件。例如，试次可能从呈现一个注视点开始，接着呈现一张图片，图片保留在屏幕上直到获得键盘响应。实现任何具有多个试次的实验都会引发几个重要问题。如何以随机顺序呈现试次？哪些试次被分组到区组中？如果发生错误，是否应该回收一个试次并在稍后再次呈现给被试？在考虑实验试次的控制时，所有这些问题都需要处理。在此，我将介绍一种使用 Python 列表控制试次呈现的非常简单（但灵活）的方法。

在深入细节之前，值得强调的是，将试次放入一个包含另一个 for 循环的大 for 循环中通常是个糟糕的主意（我见过太多这样的 MATLAB 脚本）。它会使代码难以阅读，甚至对作者自己也是如此。相反，通常更倾向于定义一个“试次”函数来处理单个试次中会发生的一系列事件。当然，这个试次函数应该根据预先指定的参数来改变实验试次的行为。然后，试次控制就变成了一个简单的任务：指定一个可迭代结构（例如列表）或电子表格中所有试次的参数，实验脚本可以在开始时读取这些参数。以下伪代码阐明了这个简单的想法。

```python
# Define a trial function
def run_trial(par1, par2, par3):
    '''present the trial events based on the parameters'''

    do_something here
    return trial_result

# Specify the parameters of all unique trials in a list
trials = [[t1_par1, t1_par2, t1_par3],
          [t2_par1, t2_par2, t2_par3],
          ...
          [tn_par1, tn_par2, tn_par3]]

# Iterate over all the trials
for trial_pars in trials:
    par1, par2, par3 = trial_pars
    run_trial(par1, par2, par3)
```

假设我们想在每个实验试次中操纵三个参数（par1, par2, par3）。在实际实验中，这些参数可能编码视觉刺激的特征，如大小、颜色或位置。对于单个试次，这三个参数的值存储在一个列表或元组中，例如，试次 1 的值为 [t1_par1, t1_par2, t1_par3]。然后，我们将这些列表放入另一个列表中，就像我们在上面伪代码的第二步中所做的那样。接着，我们遍历该列表，并在每次循环迭代中将相关的试次参数传递给试次函数。

如果我们需要每个独特的试次重复 24 次，我们可以简单地将独特试次列表乘以 24，例如 `trial2Test = trials[:] * 24`。如果试次要以随机顺序呈现，我们可以调用 random 模块中的 `random.shuffle()`，例如 `random.shuffle(trial2Test)`。

上面伪代码中的 `run_trial` 函数不需要返回任何值，但如果你需要回收错误的试次，返回值会很有用。例如，下面的示例脚本允许参与者按右箭头键通过一个试次，按左箭头键回收一个试次。如果你按右箭头键，`run_trial()` 函数返回 `False`；如果你按左箭头键，`run_trial()` 函数返回 `True`。在一个 `while` 循环中，我们首先随机化试次列表，然后取出最后一个试次并将其从 `trial_list` 中弹出。如果该试次的返回值（`should_recycle`）为 `True`，我们将其添加回 `trial_list`。如果所有试次都已成功完成，`while` 循环将终止。

图 2.8 显示了以下脚本运行时的屏幕截图。当前正在测试的试次是“t3”。如果我们一直按左箭头键来回收这个试次，“t3”将保留在 `trial_list` 中，并在后面的迭代中再次呈现。

```python
#!/usr/bin/env python3
#
# Filename: trial_recycle.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# This demo shows how to recycle a trial

import random
from psychopy import visual, event, core

win = visual.Window(size=(600, 400), units='pix')

def run_trial(trial_id):
    """a simple function to run a single trial"""

    # Show some info on the screen
    task_instruction = f'This is Trial: {trial_id}\n\n' + \
                      'RIGHT--> Next trial\n' + \
                      'LEFT--> Recycle current trial'
    msg = visual.TextStim(win, text=task_instruction)
    msg.draw()
    win.flip()

    # wait for a response
    key = event.waitKeys(keyList=['left', 'right'])

    # clear the window
    win.clearBuffer()
    win.flip()
    core.wait(0.5)

    if 'right' in key:
        return False
    if 'left' in key:
        return True

trial_list = ['t1', 't2', 't3', 't4', 't5']

# Recycle trials with a while-loop
while len(trial_list) > 0:
```

³ PsychoPy 允许用户实例化多个时钟来为不同目的跟踪时间，例如，一个全局时钟来跟踪自任务开始以来经过的时间，另一个时钟来计算每个试次的响应时间。



## 随机化试次列表
random.shuffle(trial_list)

# 获取最后一个试次并从 trial_list 中移除
trial_to_test = trial_list.pop()

# 运行单个试次
should_recycle = run_trial(trial_to_test)

# 如果返回值为 True（即需要回收），则将该试次添加回 trial_list
if should_recycle:
    trial_list.append(trial_to_test)

# 显示试次列表中剩余的试次
print(f'你刚刚完成的试次是: {trial_to_test}')
print(f'列表中剩余的试次: {trial_list}')

# 关闭窗口并退出 PsychoPy
win.close()
core.quit()

此处说明的试次控制方法，当你拥有有限数量的唯一实验条件时非常有用，例如下一节介绍的西蒙效应脚本。你可以使用一个包含逗号分隔值的文本来存储试次参数。然后，你可以逐行读取该文本文件，以在你的实验脚本中构建一个试次参数列表。你也可以使用 PsychoPy 提供的试次控制例程（ExperimentHandler）；详细信息可以在 PsychoPy 文档的数据部分找到。

## 一个真实示例：西蒙效应

前面的章节已经涵盖了构建简单实验任务所需的所有编程工具。本节将介绍一个实现著名西蒙效应的简短脚本。在这个任务中，参与者对出现在屏幕左侧或右侧的圆盘颜色做出反应。圆盘的颜色决定了哪个按钮（手）——左或右——是正确反应，例如，红色圆盘对应左按钮，蓝色圆盘对应右按钮。圆盘的位置是无关的。如果一个红色圆盘出现在屏幕左侧，这将给我们一个一致试次，因为圆盘位置（左）与正确反应（红色圆盘的左按钮）是一致的。然而，如果一个蓝色圆盘出现在左侧，该试次就是*不一致*的，因为圆盘位置（左）与正确反应（蓝色圆盘的右按钮）不同。“西蒙效应”指的是一个非常稳健的发现：与一致试次相比，不一致试次会带来显著的反应成本。换句话说，即使目标位置无关，如果目标需要对侧手做出反应，反应时间也会更长。当然，这只是对西蒙效应过于简化的概述；感兴趣的读者会发现 Lu 和 Proctor (1995) 的综述有所帮助（图 2.9）。

该任务的脚本如下所列。整个任务可以用不到 100 行代码实现，包括空行和注释。

#!/usr/bin/env python3
#
# 文件名: simon_effect.py
# 作者: Zhiguo Wang
# 日期: 2021年2月6日
#
# 描述:
# 在 PsychoPy 中测量西蒙效应

import random
from psychopy import visual, core, event, gui

# 打开一个窗口并准备刺激
win = visual.Window((1280, 800), units='pix', fullscr=False, color='black')
text_msg = visual.TextStim(win, text='message')
tar_stim = visual.GratingStim(win, tex='None', mask='circle', size=60.0)

# 可能的目标位置
tar_pos = {'left': (-200, 0), 'right': (200, 0)}

# 所有可能的试次参数组合列表
trials = [
    ['left', 'red', 'z', 'congruent'],
    ['left', 'blue', 'slash', 'incongruent'],
    ['right', 'red', 'z', 'incongruent'],
    ['right', 'blue', 'slash', 'congruent']
]

def run_trial(trial_pars, data_file, participant):
    """ 运行单个试次。

    trial_pars -- 目标位置、颜色和正确按键，例如，
                  ['left', 'red', 'z', 'cong']
    data_file -- 用于保存试次数据的文件
    participant -- 包含参与者信息的字典，
                   {'id':1, 'name':zw}"""

    # 解包参数列表
    pos, color, cor_key, congruency = trial_pars

    # 设置目标位置和颜色
    tar_stim.pos = tar_pos[pos]
    tar_stim.color = color

    # 呈现一个注视点 750 毫秒
    text_msg.text = '+'
    text_msg.draw()
    win.flip()
    core.wait(0.750)

    # 呈现目标并等待按键反应
    tar_stim.draw()
    win.flip()
    t_tar_onset = core.getTime()
    tar_resp = event.waitKeys(1500, ['z', 'slash'], timeStamped=True)

    # 将数据写入文件
    trial_data = list(participant.values()) + \
        trial_pars + [t_tar_onset] + \
        list(tar_resp[0])
    trial_data = map(str, trial_data)  # 将列表项转换为字符串
    data_file.write(','.join(trial_data) + '\n')

    # 清屏并设置 500 毫秒的试次间隔
    win.color = 'black'
    win.flip()
    core.wait(0.500)

# ------- 真实实验从这里开始 --------

# 通过对话框获取参与者信息
participant = {'Participant ID': 0, 'Participant Initials': 'zw'}
dlg = gui.DlgFromDict(participant, title='请在此处输入参与者信息')

# 以写权限打开一个数据文件
d_file = open(participant['Participant Initials']+'.csv', 'w')

# 显示任务说明
text_msg.text = '按 Z 键 对应 红色\n按 / 键 对应 蓝色\n\n按 <空格键> 开始'
text_msg.draw()
win.flip()
event.waitKeys(keyList=['space'])

# 随机打乱试次列表并遍历所有试次
random.seed = 1000  # 设置随机种子
trial_list = trials[:]*2
random.shuffle(trial_list)
for pars in trial_list:
    run_trial(pars, d_file, participant)

# 关闭数据文件
d_file.close()

# 关闭窗口并退出 PsychoPy
win.close()
core.quit()

该脚本以导入必要的库和模块开始。注意，除了常用的 PsychoPy 模块（*visual*、*event* 和 *core*）外，我们还导入了 Python 的 random 模块来处理试次随机化。

import random
from psychopy import visual, core, event, gui

像往常一样，我们需要先打开一个窗口；然后，我们使用 *visual.GratingStim()* 在内存中创建目标刺激。注意，将 “tex” 参数设置为 *None*，将 “mask” 参数设置为 “circle” 将给我们一个最大对比度（即一个实心圆盘）的 *visual.GratingStim()*。

# 打开一个窗口并准备刺激
win = visual.Window((1024, 768), units='pix', fullscr=False, color='black')

tar_stim = visual.GratingStim(win, tex='None', mask='circle', size=60.0)

对于这个简单任务，一个试次的参数包括目标位置、目标颜色、正确反应按键和一致性。假设目标出现在屏幕左侧；如果需要的反应按键是 'z'，我们将得到一个一致试次；如果需要的反应按键是 '/'（斜杠），我们将得到一个不一致试次。参与者必须对红色目标按 'z'，对蓝色目标按 '/'。考虑每个参数的所有可能值，我们构建了一个唯一试次的列表。

# 所有可能的试次参数组合列表
trials = [
    ['left', 'red', 'z', 'congruent'],
    ['left', 'blue', 'slash', 'incongruent'],
    ['right', 'red', 'z', 'incongruent'],
    ['right', 'blue', 'slash', 'congruent']
]

这里每个唯一试次的参数都存储在一个列表中，例如，['left', 'red', 'z', 'congruent']；这些列表然后存储在另一个列表（trials）中。注意，在试次参数列表中，'left' 和 'right' 用于指定目标位置。屏幕像素坐标中的实际目标位置存储在一个名为 tar_pos 的字典中。因此，tar_pos['left'] 将给我们 (-200, 0)，tar_pos['right'] 将给我们 (200, 0)。

# 可能的目标位置
tar_pos = {'left': (-200, 0), 'right': (200, 0)}

当然，该脚本最关键的部分是 run_trial() 函数。此函数接受三个参数：一个存储试次参数的列表（trial_pars），一个用于记录每次试次收集数据的文件（data_file），以及一个存储参与者信息的字典（participant）。

def run_trial(trial_pars, data_file, participant):
    """ 运行单个试次。

    trial_pars -- 目标位置、颜色和正确按键，例如，
                  ['left', 'red', 'z', 'cong']
    data_file -- 用于保存试次数据的文件
    participant -- 包含参与者信息的字典，
                   {'id':1, 'name':zw}"""

在每次试次开始时，我们解包试次参数（trial_pars）以更新刺激位置和颜色等。然后，我们呈现注视点和目标，并等待受试者做出反应。



## 一个实际例子：西蒙效应

```python
# 解包参数列表
pos, color, cor_key, congruency = trial_pars

# 设置目标位置和颜色
tar_stim.pos = tar_pos[pos]
tar_stim.color = color
```

试次函数末尾的代码起初可能看起来相当复杂，但它只是将所有试次数据转换为可写入文本文件格式的一系列步骤。首先，我们将参与者信息、试次参数和响应数据连接成一个长列表。使用显式的换行符（“\”）可以使长语句跨多行书写。

```python
# 将数据写入文件
trial_data = list(participant.values()) + \
    trial_pars + [t_tar_onset] + \
    list(tar_resp[0])
```

然后，我们使用 *map* 函数将列表中的所有项目转换为字符串，该函数将 *str* 函数应用于 *trial_data* 中的所有项目。

```python
trial_data = map(str, trial_data)  # 转换为字符串
```

接着，我们使用字符串方法 *join()* 用逗号连接列表中的项目。使用 write() 方法将生成的字符串保存到文本文件（*data_file*）。

```python
data_file.write(','.join(trial_data) + '\n')
```

尽管这种数据记录方法可能显得有些“低科技”，但它非常可靠。我们在每个试次结束时将数据写入纯文本文件；因此，即使任务在测试会话中途崩溃，到目前为止运行的所有试次的数据也已经保存。我从未使用这种简单的数据记录方法丢失过任何数据。生成的 .csv 文件可以加载到 Excel 或 R 中进行进一步检查（见 **图 2.10**）。

![](img/f9083d36bb917eabf5d445c531cdf2f6_69_0.png)

图 2.10 八个试次测试会话的输出

上面的代码只是准备工作。真正的任务始于使用 PsychoPy 的 `gui` 模块创建的一个简单对话框。在脚本中，我们使用一个字典来构建对话框，并存储实验者输入的参与者信息。

```python
participant = {'Participant ID': 0, 'Participant Initials': 'zw'}
dlg = gui.DlgFromDict(participant, title='Enter participant info here')
```

然后我们打开一个文本文件，以便稍后可用于存储实验数据。

```python
# 以写权限打开数据文件
d_file = open(participant['Participant Initials']+'.csv', 'w')
```

本任务有四个独特的试次，所有独特试次的参数都存储在一个列表（`trials`）中。下一步是构建我们想要测试的试次列表（`trial_list`）。必须理解的是，计算机只能进行伪随机化。然而，使用固定的随机种子，尽管试次是随机的，但所有参与者都将按相同的顺序完成试次。因此，在所有任务中使用固定的随机种子可能并非最佳选择。

```python
random.seed = 1000  # 设置随机种子
trial_list = trials[:]*2
random.shuffle(trial_list)
```

为了测试所有实验试次，我们需要 *for* 循环的帮助。在 *for* 循环的每次迭代中，我们将每个试次的参数（*pars*）、我们刚刚打开的数据文件（*d_file*）以及我们从对话框收集的参与者信息（*participant*）传递给 *run_trial()* 函数。*run_trial()* 函数将呈现刺激、记录键盘响应，并将收集的数据写入文件。当所有试次完成时，*for* 循环终止。

```python
for pars in trial_list:
    run_trial(pars, d_file, participant)
```

所有试次呈现后，脚本将关闭数据文件、关闭窗口并退出 PsychoPy。

```python
# 关闭数据文件
d_file.close()

# 关闭窗口并退出 PsychoPy
win.close()
core.quit()
```

本章涵盖的 PsychoPy 和 Python 特性应足以实现许多实验任务。PsychoPy 附带的示例代码几乎涵盖了 PsychoPy 的所有方面，是入门或了解 PsychoPy 及其功能的绝佳之处。PsychoPy 的在线参考手册也是一个很棒的信息来源，我强烈推荐。

# 第 3 章
## 使用 Pygame 构建实验

![](img/f9083d36bb917eabf5d445c531cdf2f6_71_0.png)


Pygame 是流行的 SDL 多媒体库的 Python 封装。<sup>1</sup> Pygame 适用于创建二维图形和监控键盘、鼠标以及游戏手柄事件等任务。鉴于我们已经介绍了提供良好计时精度和易于使用的丰富功能集的 PsychoPy，专门用一章来介绍 Pygame 可能显得有些多余。然而，PsychoPy 依赖大约 60 个其他 Python 模块，而 Pygame 不需要额外的依赖项。它是一个轻量级的解决方案，对一些研究人员具有吸引力。探索 Pygame 也将使我们能够巩固在第 1 章和第 2 章讨论的基本 Python 技能。

在本书的第一章中，我提到了一些专为构建心理学实验设计的 Python 模块，例如 PsychoPy。这些模块已针对精确计时进行了优化，尽管某些库的表现优于其他库（比较可参见 Bridges 等人，2020）。如果你使用 Pygame 编写一个对计时至关重要的实验任务，不要忘记验证计时精度和可靠性。

> <sup>1</sup> Pygame 概述，请参见 https://www.pygame.org/docs/tut/PygameIntro.html。

## 安装 Pygame

Pygame 可以通过 “pip” 轻松安装（安装说明见第 1 章）。在本书编写期间，Pygame 发布了一个重大更新（版本 2.0）。*pip* 默认会安装版本 2.0，但你可以根据需要安装旧版本（1.9.6）。本章中介绍的示例脚本应能与 Pygame 1.9.6 和 2.0 版本正常工作。

要测试你是否已成功安装 Pygame，请启动一个 Python shell 并输入以下命令，看看是否可以正常导入 Pygame。

```python
import pygame
```

Pygame 提供了多个功能模块，包括 *display, draw, font, image, key, mixer, mouse, time* 等。如第 1 章所述，对这些模块的深入讨论可以在 Will McGugan 所著的 *《使用 Python 和 Pygame 进行游戏开发入门：从新手到专业人士》* 中找到。在本章中，我们将通过示例介绍最常用的模块。在我们深入探讨之前，有几点需要说明。

请注意，大多数 Pygame 模块在使用其各种功能之前需要 “初始化”。例如，要播放音频文件并在屏幕上显示文本，我们需要初始化 *mixer* 和 *font* 模块。

```python
pygame.mixer.init()
pygame.font.init()
```

一种常见的做法是在脚本开头调用 *pygame.init()* 来初始化所有模块。这种方法的缺点是，如果某些模块不可用（例如，在没有适当声音驱动程序的情况下加载 *mixer* 模块），Pygame 可能会报错或崩溃。

Pygame 库包含许多常量；例如，*pygame.K_z* 代表字母 “z” 的 ASCII 码（即 122）。使用 “pygame.” 前缀引用这些常量可能很繁琐。为避免这种情况，你可以在脚本开头导入 Pygame 库的所有 “本地” 常量。

```python
from pygame.locals import *
```



## 显示

与 PsychoPy 类似，创建实验任务的第一步是打开一个窗口。窗口本质上是一个显示图像的表面。打开窗口就像拿到一块白板，你可以在上面绘制各种几何图形或贴上图片。在 Pygame 中，我们使用 display 模块中的 `set_mode()` 函数来打开窗口。

```
pygame.display.set_mode(size=(0, 0), flags=0, depth=0, display=0)
```

`pygame.display.set_mode()` 接受多个参数。size 参数需要一个元组来指定窗口的像素尺寸。如果以全屏模式打开窗口，但所需的窗口尺寸不是支持的屏幕分辨率之一，Pygame 将使用最接近的匹配项。depth 参数通常不设置，这样 Pygame 会默认选择系统最佳、最快的色深。我们需要指定的是 flags 参数，它决定了要初始化哪种类型的窗口。我们可以通过按位或（OR）运算组合多个标志，使用管道符 (`|`) 分隔选项。为了获得更好的时序性能，在大多数实验脚本中，我们应该提供 `FULLSCREEN`、`DOUBLEBUF` 和 `HWSURFACE` 标志，以充分利用现代显卡的全部潜力（例如，硬件加速）。

```
pygame.display.set_mode((1440, 900), HWSURFACE|DOUBLEBUF|FULLSCREEN)
```

display 模块还提供了一个便捷工具来获取所有支持的屏幕分辨率，即 `pygame.display.list_modes()`。请仅在调用 `pygame.init()` 或 `pygame.display.init()` 之后使用此函数。

```
>>> pygame.display.list_modes()
[(2560, 1600), (2048, 1280), (1650, 1050), (1440, 900), (1280, 800), (1152, 720), (1024, 768), (800, 600), (840, 524), (640, 480)]
```

另一个常用的函数是 `pygame.display.get_surface()`，它返回当前活动的窗口。在下面伪代码中定义的自定义绘图函数里，调用 `pygame.display.get_surface()` 可以获取活动窗口的引用，以便我们可以在其上绘图。

```
pygame.display.set_mode((600, 400))

def my_draw_circle(size, where):
    """ draw a circle """

    surf = pygame.display.get_surface()
    pygame.draw.circle(surf, color, where, size)
    pygame.display.flip()
```

大多数现代显卡支持双缓冲。使用双缓冲时，计算机在后缓冲区绘制图形。要将图形显示在屏幕上，我们需要调用 `pygame.display.flip()` 将后缓冲区翻转到前台，如上面的伪代码所示。

```
pygame.display.flip()
```

如果你设置了带有 HWSURFACE 和 DOUBLEBUF 标志的显示模式，`pygame.display.flip()` 将在交换图形缓冲区之前等待垂直重绘信号。因此，可以通过记录两次连续调用 `pygame.display.flip()` 之间的时间间隔来检查显示器刷新间隔。下面的简短脚本演示了这个技巧。

在该脚本中，我们首先导入 Pygame 及其本地常量，初始化模块，获取显示器支持的原生分辨率，然后打开一个具有双缓冲和硬件加速的全屏窗口。然后，我们记录每次调用 `pygame.display.flip()` 的时间戳，计算屏幕刷新间隔，并将其存储在一个列表 (`intv`) 中。

```python
#!/usr/bin/env python3
#
# Filename: display_demo.py
# Author: Zhiguo Wang
# Date: 2/11/2021
#
# Description:
# Open a window to assess monitor refresh consistency

import pygame
from pygame.locals import *

# Initialize Pygame & its modules
pygame.init()

# Get the native resolution supported by the monitor
scn_res = pygame.display.list_modes()[0]

# Open a window
win = pygame.display.set_mode(scn_res, DOUBLEBUF | HWSURFACE | FULLSCREEN)

# An empty list to store the monitor refresh intervals
intv = []

# Flip the video buffer, then grab the timestamp of the first retrace
pygame.display.flip()

# Get the timestamp of the 'previous' screen retrace
t_before_flip = pygame.time.get_ticks()

# Use a for-loop to flip the video buffer 200 times
for i in range(200):
    # Switching the window color between black and white
    if i % 2 == 0:
        win.fill((255, 255, 255))
    else:
        win.fill((0, 0, 0))
    # Flip the video buffer to show the screen
    pygame.display.flip()

    # Get the timestamp of the 'current' screen retrace
    t_after_flip = pygame.time.get_ticks()
    # Get the refresh interval
    flip_intv = t_after_flip - t_before_flip
    # Store the refresh interval to "intv"
    intv.append(flip_intv)
    # Reset the timestamp of the 'previous' retrace
    t_before_flip = t_after_flip

# Print out the max, min, and average refresh intervals
intv_max = max(intv)
intv_min = min(intv)
intv_avg = sum(intv)*1.0/len(intv)
print('Max: {}, Min: {}, Mean: {}'.format(intv_max, intv_min, intv_avg))

# Quit Pygame
pygame.quit()
```

在该脚本中，`pygame.time.get_ticks()` 用于获取自调用 `pygame.init()` 以来经过的毫秒数。在进入 `for` 循环之前，调用此函数为我们提供一个起始时间戳 (`t_before_flip`)。

```
# Flip the video buffer, then grab the timestamp of the first retrace
pygame.display.flip()

# Get the timestamp of the 'previous' screen retrace
t_before_flip = pygame.time.get_ticks()
```

在 `for` 循环中，我们获取每次窗口翻转后的时间 (`t_after_flip`)，计算屏幕刷新间隔 (`flip_intv`)，并将该间隔追加到我们在 `for` 循环外初始化的列表 (`intv`) 中。

```
# Get the timestamp of the 'current' screen retrace
t_after_flip = pygame.time.get_ticks()
# Get the refresh interval
flip_intv = t_after_flip - t_before_flip
# Store the refresh interval to "intv"
intv.append(flip_intv)
# Reset the timestamp of the 'previous' retrace
t_before_flip = t_after_flip
```

一旦 `for` 循环完成，我们就打印出最小、最大和平均刷新间隔。如果一切正常，你应该期望平均间隔接近一个重绘周期的持续时间。例如，对于一个能够以 60 Hz 重绘图形的显示器，一个重绘周期的持续时间是 16.67 毫秒。

```
# Print out the max, min, and average refresh intervals
intv_max = max(intv)
intv_min = min(intv)
intv_avg = sum(intv)*1.0/len(intv)
print('Max: {}, Min: {}, Mean: {}'.format(intv_max, intv_min, intv_avg))
```

在 IDLE 中运行此脚本将对你的显卡和显示器进行快速测试。我的 MacBook Pro 的测试结果并不理想，它拥有集成的 Intel 显卡和 60-Hz 内置屏幕。平均屏幕刷新间隔为 19.58 毫秒，远长于我们为 60-Hz 屏幕预期的 16.67 毫秒。我的 Windows 台式机的测试结果相当不错，它拥有 Nvidia GeForce GTX 显卡和 144-Hz 明基显示器。这里的比较是关于显卡和显示器的，而不是操作系统。我们也可以在配备独立显卡的 Mac 上实现可靠的计时。

```
Max: 139, Min: 8, Mean: 19.58 # Results from my MacBook Pro
Max: 8, Min: 2, Mean: 6.89 # Results from my desktop PC
```

## 事件

要创建一个交互式应用程序，有必要了解 Pygame 如何检测和处理各种“事件”。例如，当你点击窗口的“关闭”按钮时，Pygame 会生成一个 QUIT 事件；当你按下键盘时，Pygame 会生成一个 KEYDOWN 事件。Pygame 原生支持几种其他类型的事件，例如，MOUSEMOTION（鼠标移动）和 JOYBUTTONDOWN（操纵杆按钮按下）。
Pygame 将所有事件放入一个队列中。首选的事件处理函数是 `pygame.event.get()`，它获取所有排队的事件，然后清空队列。`pygame.event.get()` 将返回一个列表，其中包含自上次调用此函数以来添加到队列中的事件。

```
[<Event(12-Quit {})>]
[<Event(5-MouseButtonDown {'pos': (192, 124), 'button': 1, 'window': None})>]
[<Event(2-KeyDown {'unicode': 'a', 'key': 97, 'mod': 0, 'scancode': 0, 'window': None})>]
[<Event(4-MouseMotion {'pos': (0, 185), 'rel': (0, 1), 'buttons': (0, 0, 0), 'window': None})>]
```

如上面的 shell 输出所示，`pygame.event.get()` 在一个列表中返回事件。每个事件包含一个唯一的代码；例如，“MouseMotion”的事件代码是 4。这些事件代码是 Pygame 常量；在 Python shell 中输入“pygame.MOUSEMOTION”将返回事件代码 4。

```
>>> pygame.MOUSEMOTION
4
```



事件除了包含事件代码外，还包含其他信息。在上面展示的 MOUSEMOTION 事件中，可以检索到的事件属性包括 ‘pos’、‘rel’ 和 ‘buttons’，它们分别对应当前鼠标位置 (0, 185)、自上一个 MOUSEMOTION 事件以来鼠标移动的距离 (0, 1)，以及鼠标按钮的状态 (0, 0, 0)。

```python
while True:
    ev_list = pygame.event.get()
    for ev in ev_list:
        if ev.type == MOUSEMOTION:
            print(ev.pos)
```

上面的代码片段用于监控和获取鼠标位置。在一个 *while* 循环中，首先调用 *pygame.event.get()* 返回一个事件列表，我们可以遍历该列表以查看是否存在 MOUSEMOTION 事件。如果存在，我们打印出存储在该事件中的鼠标 “pos”。我们可以使用类似的方法来获取按键和其他事件。下面的示例脚本将在鼠标移动时打印出鼠标位置，在鼠标点击时打印出按钮编号，在按键时打印出按键的 ASCII 码，并在点击窗口的 “关闭” 按钮时终止脚本。

```python
#!/usr/bin/env python3
#
# Filename: event_demo.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# A short script showing how to handle Pygame events

import sys
import pygame
from pygame.locals import *

# Initialize Pygame and open a window
pygame.init()
scn = pygame.display.set_mode((640, 480))

# Constantly polling for new events in a while-loop
while True:
    ev_list = pygame.event.get()
    for ev in ev_list:
        # Mouse motion
        if ev.type == MOUSEMOTION:
            print(ev.pos)

        # Mouse button down
        if ev.type == MOUSEBUTTONDOWN:
            print(ev.button)

        # Key down
        if ev.type == KEYDOWN:
            print(ev.key)

        # Quit Pygame if the "close window" button is pressed
        if ev.type == QUIT:
            pygame.quit()
            sys.exit()
```

## 其他常用 Pygame 模块

### draw 模块

对于简单绘图（例如形状和线条），请使用 *draw* 模块。*draw* 模块中常用的功能包括 `draw.polygon()`、`draw.circle()`、`draw.line()`、`draw.rect()`、`draw.ellipse()` 等。使用此模块创建的几何图形质量不是很高，但对于需要简单图形的任务（如本章介绍的 Posner 提示任务）应该足够了。

在下面的脚本中，每次鼠标点击时，我们将鼠标位置添加到一个列表（*points*）中。当列表中有超过三个点时，我们绘制一个多边形，并用实心圆标记顶点（图 3.1）。

```python
#!/usr/bin/env python3
#
# Filename: draw_demo.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# A script illustrating the drawing functions in Pygame

import pygame
import sys
from pygame.locals import *

# Initialize pygame and open a window
pygame.init()

# Open a window
scn = pygame.display.set_mode((640, 480))

# An empty list to store clicked screen positions
points = []

while True:
    # Poll Pygame events
    for ev in pygame.event.get():
        # Quit Pygame and Python if the "close window"
        # button is clicked
        if ev.type == QUIT:
            pygame.quit()
            sys.exit()

        # Append the current mouse position to the list when
        # a mouse button down event is detected
        if ev.type == MOUSEBUTTONDOWN:
            points.append(ev.pos)

    # Clear the screen
    scn.fill((255, 255, 255))

    # Draw a polygon after three mouse clicks
    if len(points) >= 3:
        pygame.draw.polygon(scn, (0, 255, 0), points)

    # Highlight the screen locations that have been clicked
    for point in points:
        pygame.draw.circle(scn, (0, 0, 255), point, 10)

    # Flip the video buffer to show the drawings
    pygame.display.flip()
```

调用 *pygame.quit()* 会取消初始化所有 Pygame 模块。因此，绘图函数在 *while* 循环中可能会崩溃。为了优雅地终止脚本，我们调用 *sys.exit()* 来完全退出 Python 解释器，而不是在点击 “关闭” 窗口按钮时只调用 *pygame.quit()*。

### font 模块

使用 Pygame 时，我们需要初始化一个字体对象来在屏幕上渲染文本。要创建字体对象，可以调用 *pygame.font.SysFont()* 使用系统字体，或者调用 *pygame.font.Font()* 使用自定义的 TrueType[2] 字体文件。对于跨平台应用程序，您可能更倾向于使用 *pygame.font.Font()*，因为您选择的字体可能并非在所有平台上都可用，而且字体的名称在不同平台上可能不同。您还可以指定一个系统字体列表，这样 Pygame 会先尝试这些字体，然后再回退到 “默认” 字体。“默认” 字体可以通过 *pygame.font.get_default_font()* 获取。要列出操作系统上所有可用的字体，请调用 *pygame.font.get_fonts()*。

```
>>> pygame.font.get_default_font()
'freesansbold.ttf'
>>> pygame.font.get_fonts()
['cochin', 'iowanoldstyle', 'avenir', 'nanumgothic', 'bitstreamverasansmono',
...
'bodoniornaments', 'weibeitc', 'libiansc', 'plantagenetcherokee']
```

下面的简短脚本展示了如何在 Pygame 中渲染文本。要呈现文本，我们首先需要初始化一个字体对象（*fnt*），它控制文本的外观。该脚本说明了字体对象可用的两个重要方法：*size()* 和 *render()*。*render()* 方法会将文本转换为一个 surface，可以使用 *blit* 将其绘制到 Pygame 窗口上。*size()* 方法在传入文本（“Hello, World!”）时，返回该文本 surface 的尺寸。

> ²TrueType 是一种由 Apple 和 Microsoft 在 20 世纪 80 年代末开发的字体标准。它是 macOS 和 Windows 上最常见的字体格式。

```python
#!/usr/bin/env python3
#
# Filename: text_demo.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# Text rendering example in Pygame

import pygame, sys

# Initialize Pygame
pygame.init()

# Open a window
win = pygame.display.set_mode((300,200))

# Create a font object and enable 'underline'
fnt = pygame.font.SysFont('arial', 32, bold=True, italic=True)
fnt.set_underline(True)

# Using the size() method to estimates the width and height of
# the rendered text surface
demo_text = 'Hello, World!'
w, h = fnt.size(demo_text)

# Render the text to get a text surface
win.fill((0, 0, 0))
text_surf = fnt.render(demo_text, True, (255,0,0))

# Show(blit) the text surface at the window center
win.blit(text_surf, (150-w/2,100-h/2))
pygame.display.flip()

# Show the text until a key is pressed
while True:
    for ev in pygame.event.get():
        if ev.type == pygame.KEYUP:
            pygame.quit()
            sys.exit()
```

对于字体对象，可以通过 set_underline() 和 set_bold() 方法启用或禁用下划线和加粗。然而，set_italic() 方法只允许“伪渲染斜体文本”，它以“在许多字体类型上看起来效果不佳”的方式倾斜字体（参见 Pygame 文档）。font 模块不支持文本换行，因此没有简单的解决方案来呈现多行文本。尽管如此，您可以使用 size() 来计算文本中每个单词的尺寸，以帮助确定哪个单词会到达窗口边缘以及何时渲染新行。

### image 模块

image 模块允许用户轻松地在 Pygame 中处理图像。Pygame 支持常用格式，如 BMP、PNG 和 JPEG。Pygame 加载图像的函数是 pygame.image.load()，它将返回一个 surface，可以使用 blit() 将其绘制到 Pygame 窗口上。

```python
win = pygame.display.set_mode((800, 600))  # open a window
img = pygame.image.load('test.png') # load an image
win.blit(img, (0,0))  # blit the image to the top-left corner of the window
```

### 一个实际例子：Posner 提示任务

如前所述，Pygame 非常适合简单的实验任务，例如经典的 Posner 提示任务（Posner 1980）。在下面的例子中，我将使用 Fu 等人（2019）近期发表的一篇论文的任务流程，该研究考察了阅读障碍儿童在空间注意力转移方面是否比健康对照组慢。该任务的设计相对简单。屏幕上始终有三个框（占位符），中间的一个包含一个注视点。一段时间后，两个外围框中的一个会通过使其边框短暂变厚来被提示。然后，一个圆形目标出现，可能在提示框中，也可能在另一个框中。参与者需要对目标做出快速反应。提示和目标之间的刺激间隔（ISI）被操纵以揭示注意力定向的时间进程。

图 3.2 说明了单次试验中发生的事件序列。初始注视屏幕呈现 1000 毫秒；然后，其中一个外围占位符短暂闪烁（提示）。在 0、100、300 或 700 毫秒的 ISI（在试验块内随机化）之后，目标出现在提示的外围框或未提示的框中。



## 一个真实案例：波斯纳线索任务

![](img/f9083d36bb917eabf5d445c531cdf2f6_84_0.png)

图 3.2 Fu 等人 (2019) 研究中使用的波斯纳线索任务

一、本实验也监测了眼动，但为简洁起见，此处未包含相关代码。

```python
#!/usr/bin/env python3
#
# Filename: posner_cueing.py
# Author: Zhiguo Wang
# Date: 2/7/2021
#
# Description:
# A Posner cueing task implemented in Pygame

import random
import pygame
import sys
from pygame import display, draw, Rect, time, event, key, mouse
from pygame.locals import *

# Set a few constants
sz = 90  # size of the placeholder
colors = {'gray': (128, 128, 128),
          'white': (255, 255, 255),
          'black': (0, 0, 0)}
pos = {'left': (212, 384),
       'center': (512, 384),
       'right': (812, 384)}

# List of all unique trials, [cue_pos, tar_pos, isi, cueing, cor_key]
trials = []
for cue_pos in ['left', 'right']:
    for tar_pos in ['left', 'right']:
        for isi in [0, 100, 300, 700]:
            if cue_pos == tar_pos:
                cueing = 'cued'
            else:
                cueing = 'uncued'
            if tar_pos == 'left':
                cor_key = 'z'
            else:
                cor_key = '/'
            trials.append([cue_pos, tar_pos, isi, cueing, cor_key])

def draw_frame(frame, trial_pars):
    ''' Draw the possible screens.

    frame -- which frame to draw, e.g., 'fix', 'cue', 'target'
    trial_pars--parameters, [cue_pos, tar_pos, isti, cueing, cor_key]'''

    # Unpack the trial parameters
    cue_pos, tar_pos, isi, cueing, cor_key = trial_pars

    # Clear the screen and fill it with black
    win.fill(colors['black'])

    # The place holders are visible on all screens
    # Here, 'pos' is a dictionary;
    # we retrieve both the key and value pairs in a for-loop
    for key, (x, y) in pos.items():
        # Draw the place holder
        draw.rect(win, colors['gray'], Rect(x - sz/2, y - sz/2, sz, sz),1)

        # The fixation cross is visible on all screens
        if key == 'center':
            draw.line(win, colors['gray'], (x - 20, y), (x + 20, y), 3)
            draw.line(win, colors['gray'], (x, y - 20), (x, y + 20), 3)

    # Draw the fixation screen-- three placeholders with a cross
    if frame == 'fix':
        pass

    # Draw the cue (a bright box--a Rect)
    if frame == 'cue':
        c_x, c_y = pos[cue_pos]  # coordinates of the cue
        draw.rect(win, colors['white'], Rect(c_x - sz/2, c_y - sz/2,
                                             sz, sz), 5)

    # Draw the target (a filled white disk)
    if frame == 'target':
        draw.circle(win, colors['white'], pos[tar_pos], 20)

    display.flip()

def run_trial(trial_pars, subj_info, data_file):
    ''' Run a single trial.

    trial_pars -- a list specifying trial parameters,
                [cue_pos, tar_pos, isi, cueing, cor_key]
    subj_info -- info about the subject [id, name, age]
    data_file -- an open file to save the trial data.'''

    # Show the fixation then wait for 1000 ms
    draw_frame('fix', trial_pars)
    time.wait(1000)

    # Show the cue for 100 ms
    draw_frame('cue', trial_pars)
    time.wait(100)

    # Inter-stimulus interval (ISI)
    draw_frame('fix', trial_pars)
    time.wait(trial_pars[2])

    # Show the target and register a keypress response
    draw_frame('target', trial_pars)
    tar_onset = time.get_ticks()
    tar_resp = -32768  # response time
    resp_key = -32768  # key pressed

    # Check for key presses
    time_out = False
    got_key = False
    event.clear()  # clear buffered events
    while not (time_out or got_key):
        # Check for time out (1500 ms)
        if time.get_ticks() - tar_onset > 1500:
            time_out = True

        # Check if any key has been pressed
        for ev in event.get():
            if ev.type == KEYDOWN:
                if ev.key in [K_z, K_SLASH]:
                    tar_resp = time.get_ticks()
                    resp_key = key.name(ev.key)
                    got_key = True

# write data to file
trial_data = subj_info + trial_pars + [tar_onset, tar_resp, resp_key]
trial_data = map(str, trial_data)
data_file.write(','.join(trial_data) + '\n')

# ITI (inter-trial interval)
draw_frame('fix', trial_pars)
time.wait(1500)

# -- Real experiment starts from here --
# Get subject info from the Python shell
subj_id = input('Subject ID (e.g., 01): ')
subj_age = input('Subject Age: ')
subj_info = [subj_id, subj_age]

# Open a CSV file to store the data
d_file = open('d_{}.csv'.format(subj_info[0]), 'w')

# Open a window, add the FULLSCREEN flag for precise timing
win = display.set_mode((1024, 768), HWSURFACE | DOUBLEBUF)
# Hide the mouse cursor
mouse.set_visible(False)

# Randomly shuffle the trial list and test them one by one
test_trials = trials[:]*1  # how many trials to test
random.shuffle(test_trials)  # randomize
for pars in test_trials:
    run_trial(pars, subj_info, d_file)

# Close the data files
d_file.close()

# Quit Pygame
pygame.quit()
sys.exit()
```

该脚本的结构与上一章介绍的 PsychoPy 示例类似。脚本首先导入必要的 Pygame 模块并定义常量，例如占位符的大小和位置，以及任务中使用的颜色（灰色、白色和黑色）。

```python
# Set a few constants
sz = 90  # size of the placeholder
colors = {'gray': (128, 128, 128),
          'white': (255, 255, 255),
          'black': (0, 0, 0)}
pos = {'left': (212, 384),
       'center': (512, 384),
       'right': (812, 384)}
```

本任务中也使用了上一章详细介绍的简单试次控制方法。对于一个给定的试次，我们需要操控线索和目标的位置、线索-目标间隔（ISI），当然，我们还需要知道哪个键是正确的按键。将这些变量放入一个 Python 列表中，你会得到类似 [线索位置, 目标位置, 间隔, 正确按键] 的东西。通过嵌套 *for* 循环，以下代码行将所有可能的唯一试次放入一个列表中。请注意，我在列表中添加了另一个变量 *cueing*，它可以是 "cued"（目标在线索框中）或 "uncued"（目标在无线索框中）。这个变量将简化数据分析时推导线索效应（线索-无线索）的任务。

```python
# List of all unique trials, [cue_pos, tar_pos, isi, cueing, cor_key]
trials = []
for cue_pos in ['left', 'right']:
    for tar_pos in ['left', 'right']:
        for isi in [0, 100, 300, 700]:
            if cue_pos == tar_pos:
                cueing = 'cued'
            else:
                cueing = 'uncued'
            if tar_pos == 'left':
                cor_key = 'z'
            else:
                cor_key = '/'
            trials.append([cue_pos, tar_pos, isi, cueing, cor_key])
```

如图 3.2 所示，该任务涉及绘制多个屏幕，即一个包含注视点和三个占位符（空框）的注视屏幕，一个包含相同元素但其中一个占位符变亮的线索屏幕，以及一个包含注视点、占位符和目标（一个明亮圆盘）的目标屏幕。这里我们定义一个简单的函数，可用于绘制所有屏幕。该函数将接受两个参数：*frame* 和 *trial_pars*。参数 *frame* 是三种屏幕类型的标签；它可以是 'fix'、'cue' 或 'target'。参数 *trial_pars* 是一个控制每次试次行为的列表，例如目标将出现在哪里。

```python
def draw_frame(frame, trial_pars):
    """ Draw the possible screens.

    frame -- which frame to draw, e.g., 'fix','cue', 'target'
    trial_pars -- parameters, [cue_pos, tar_pos, isi, cueing, cor_key]"""
    ......
```

与 PsychoPy 示例的一个显著不同之处在于，我们需要编写一个简短的程序来监控键盘事件。在目标出现在屏幕上之后，我们获取当前时间戳并清空事件缓冲区。然后，我们使用一个 *while* 循环来检测按键，或者直到 1500 毫秒过去。在 PsychoPy 中，我们只需要从 *event* 或 *hardware* 模块调用 *waitKeys()* 函数即可。

```python
# Show the target and register a keypress response
draw_frame('target', trial_pars)
tar_onset = time.get_ticks()
tar_resp = -32768 # response time
resp_key = -32768 # key pressed

# Check for key presses
time_out = False
got_key = False
event.clear() # clear buffered events
while not (time_out or got_key):
    # Check for time out (1500 ms)
    if time.get_ticks() - tar_onset > 1500:
        time_out = True

    # Check if any key has been pressed
    for ev in event.get():
        if ev.type == KEYDOWN:
            if ev.key in [K_z, K_SLASH]:
                tar_resp = time.get_ticks()
                resp_key = key.name(ev.key)
                got_key = True
```



# 第四章
认识 Pylink


本章介绍了 Pygame 最常用的模块，并提供了一个完整的示例，展示了可用于实现各种实验任务的 Pygame 函数。Pygame 库是为计算机程序员设计的，而非为实验心理学家设计。正如此处的示例所示，Pygame 脚本往往比 PsychoPy 的脚本更长且更不直接。尽管如此，Pygame 仍然是一个有用的多媒体库，可用于实现各种实验任务。

## 眼动追踪简介

将拇指放在这一页上，一直注视着拇指，你会发现拇指两侧的文字都变得难以阅读，除非你将注意力从拇指上移开。为什么？因为大多数光敏感细胞（视锥细胞）集中于视网膜上一个被称为**中央凹**的微小区域，并且随着与中央凹距离的增加，视觉敏锐度会呈指数级下降。中央凹对应大约1–2度的视觉角度。一度大约是手臂伸直时拇指的大小。为了检查视野中的物体，眼睛需要快速转动以改变注视方向，大约每秒3–4次。这些快速的眼球运动被称为“**扫视**”。在扫视之间，眼睛会保持相对静止，以便处理视觉细节。这些相对稳定的时期被称为“**注视**”。

自19世纪70年代以来，研究人员已经开发了多种记录眼球运动的方法，包括电磁和光学技术。目前，大多数商业眼动追踪设备都采用了基于视频的解决方案，其优点在于使用舒适，并能提供实验室研究所需的高精度和高准确度。

基于视频的眼动追踪器的工作原理如图4.1所示。一个红外（IR）光源照亮眼睛区域，一台相机高速（例如1000 Hz）拍摄眼睛图像。相机过滤掉可见光，以获得红外光谱下清晰的眼睛图像。除了照亮眼睛外，红外光源还会在角膜上产生一个明亮的“**闪光点**”，称为“**角膜反射**”，简称CR。当眼球转动时，瞳孔的位置相对于CR会发生变化。我们使用图像分析软件来计算相机传感器坐标系中瞳孔中心与CR中心之间的向量（瞳孔减去CR）。这个向量会随着眼睛的转动而变化，但头部移动时（在1立方英寸空间内；参见Merchant等人1974年）则不会变化。因此，可以容忍轻微的头部移动，没有必要使用牙棒来保持头部完全静止。

为了使追踪器能够报告世界坐标系中的注视位置，需要一个校准过程来建立一个映射函数，将相机传感器坐标系中的原始瞳孔-CR数据映射到受试者当前正在注视的空间位置（例如屏幕像素坐标）。校准结果是一个复杂的回归模型，使眼动追踪器能够估算参与者的注视位置。

SR Research EyeLink®眼动追踪器被广泛应用于各种研究环境中。使用该追踪器通常涉及在刺激呈现PC（或EyeLink术语中的Display PC）上启动实验脚本、调整相机以获得最佳追踪效果、校准追踪器、评估校准结果，然后启动任务以记录眼球运动数据。该追踪器的操作简单直接，我建议用户参阅相关的EyeLink用户手册和学习资源（[https://www.sr-support.com](https://www.sr-support.com)）以获取详细的指南和说明。

EyeLink追踪器附带一个应用程序编程接口（API），允许用户开发定制的眼动追踪应用程序。该API的Python封装器就是Pylink库，本章将重点介绍其提供的基本功能。Pylink库兼容Python 2和Python 3。本书中包含的示例脚本已在Python 3.6下测试通过，但也应在更新的Python版本中运行。

## 安装 Pylink

要使用Pylink，您首先需要安装最新版本的EyeLink Developer's Kit，其中包含EyeLink API和其他一些有用的工具。EyeLink Developer's Kit支持所有主要平台（Windows、macOS和Ubuntu Linux）。Windows和macOS的EyeLink Developer's Kit安装程序可从SR Support论坛（[https://www.sr-support.com/](https://www.sr-support.com/)）免费获取。对于Ubuntu Linux，SR Research已为用户设置了软件仓库，并在SR Support论坛上发布了详细的安装指南。一旦您在Ubuntu机器上配置了软件仓库，就可以运行以下命令安装EyeLink Developer's Kit。

```
sudo apt install eyelinke-display-software
```

## "install_pylink.py" 脚本

安装Developer's Kit后，最新版本的Pylink库可以在以下文件夹中找到。该文件夹还包含一个“install_pylink.py”脚本，它可以帮助为您的计算机上所有可用的Python版本安装Pylink。

**Windows：** `C:\Program Files (x86)\SR Research\EyeLink\SampleExperiments\Python`
**macOS：** `/Applications/Eyelink/SampleExperiments/Python`
**Linux：** `/usr/share/EyeLink/SampleExperiments/Python`

在macOS上，在终端中运行以下命令。请将“python3.x”替换为目标版本，例如“python3.6”。

```
cd /Applications/Eyelink/SampleExperiments/python/
sudo python3.x install_pylink.py
```

*install_pylink.py* 脚本在Ubuntu Linux上安装了EyeLink Developer's Kit后也可用。

在Windows上，通过在开始菜单中搜索“CMD”打开命令行窗口；然后执行以下命令（将“-3.x”替换为目标版本，例如“-3.6”）。

```
cd C:\Program Files (x86)\SR Research\EyeLink\SampleExperiments\Python\
py -3.x install_pylink.py
```

## 手动安装 Pylink

当然，您也可以通过将Pylink库复制到Python的“site-packages”文件夹（Windows和macOS）或“dist-package”文件夹（Ubuntu Linux）来手动安装Pylink。如果不确定“site-package”或“dist-package”文件夹的位置，请打开Python shell，然后输入以下命令以显示Python路径。

```
>>> import site
>>> site.getsitepackages()
```

在我的MacBook上，Python shell中输出如下。

```
Zhiguos-MacBook-Pro-2:~ zhiguo$ python3.8
Python 3.8.7 (v3.8.7:6503f05dd5, Dec 21 2020, 12:45:15) 
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import site
>>> site.getsitepackages()
['/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages']
```

一旦您定位了“site-package”文件夹，请导航到包含“pylink”库的文件夹，然后将“pylink”库复制到“site-packages”文件夹。在macOS或Linux上，使用带有“-R”选项的“cp”命令（递归复制，即复制文件夹及其内容）。

手动安装Pylink仅在您将PsychoPy或Pygame用作Python模块时才需要。PsychoPy的独立版本已预装了Pylink；通常，不需要额外的配置。不过，如果您需要替换



## 使用 pip 安装 Pylink

Pylink 库也包含在 EyeLink 开发者套件中，以 Python wheel 文件的形式提供（位于“wheels”文件夹内）。针对不同的 Python 版本和系统架构，提供了不同的 wheel 文件。你可以使用 *pip* 来安装这些本地的 wheel 文件，方法是在 Windows 命令提示符或 macOS/Ubuntu 终端中执行一条命令（可能需要管理员权限）。

```
pip install *.whl
```

请将 `*.whl` 替换为与你计划使用的 Python 版本和系统架构相匹配的具体 wheel 文件（见下文示例）。

```
pip install sr_research_pylink-2.0.42917.0-cp38-cp38-macosx_10_9_x86_64.whl
```

在独立版的 PsychoPy 中，Pylink 库版本的正确存放路径如下。

Windows: `C:\Program Files\PsychoPy3\Lib\site-packages`
macOS: `/Applications/PsychoPy.app/Contents/Resources/lib/python3.6`

## 眼动追踪实验概览

EyeLink 眼动追踪系统具有独特的“双计算机”设计，包含一台专用的主机 PC，用于记录眼动数据，以及一台显示 PC，负责呈现刺激。两台计算机通过以太网链路进行通信。这种双计算机设置允许在主机 PC 上进行实时数据采集，且不会被实验任务本身所中断。以太网链路允许显示 PC 发送指令来控制眼动仪，并在需要时（例如，对于注视点依随任务）检索实时的眼动数据。

Pylink 库是核心 EyeLink API 函数的一个封装，它允许用户（除其他功能外）打开与主机 PC 的连接、将摄像头图像传输到显示 PC 屏幕，以及在显示 PC 上校准追踪器。我们将在本章概述常用的 Pylink 函数，但首先，我们将概述运行一个 EyeLink 实验通常涉及的操作。

使用 EyeLink 追踪器进行的典型实验涉及以下操作：

- 初始化与主机 PC 的连接。
- 在主机 PC 上打开一个 EDF（EyeLink 数据格式）数据文件。
- 向主机 PC 发送命令以设置追踪参数。
- 打开一个全屏窗口用于摄像头设置和校准。
- 校准追踪器，然后运行一组实验试次。如果需要测试多个试次块，请重复此过程。
- 在主机 PC 上关闭 EDF 数据文件，并在需要时将副本传输到显示 PC。
- 终止与主机 PC 的连接。

我们将从一个仅包含几行代码的简单脚本开始，同时仍涵盖上述所有操作。请记住，此脚本仅用于说明；本章后面的部分将详细介绍实际眼动追踪任务所需的额外命令。下面的代码有大量注释，目前无需解释每个调用函数的参数。

```python
#!/usr/bin/env python3
#
# Filename: basic_example.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A basic script showing how to connect/disconnect
# the tracker, open/close EDF data file, configure tracking parameter,
# calibrate the tracker, and start/stop recording

import pylink

# Step 1: Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Step 2: open an EDF data file on the EyeLink Host PC
tk.openDataFile('test.edf')

# Step 3: set some tracking parameters
tk.sendCommand("sample_rate 1000")

# Step 4: open a calibration window
pylink.openGraphics()

# Step 5: calibrate the tracker, then run five trials
tk.doTrackerSetup()

for i in range(5):
    # log a message in the EDF data file
    tk.sendMessage(f'Trial: {i}')

    # start recording
    tk.startRecording(1, 1, 1, 1)

    # record data for 2 seconds
    pylink.msecDelay(2000)

    # stop recording
    tk.stopRecording()

# Step 6: close the EDF data file and download it from the Host PC
tk.closeDataFile()
tk.receiveDataFile('test.edf', 'test.edf')

# Step 7: close the link to the tracker, then close the window
tk.close()
pylink.closeGraphics()
```

## 连接/断开追踪器

在眼动追踪实验开始时，我们需要与主机 PC 建立一个活动的连接。如果没有这个连接，实验脚本就无法发送命令来控制追踪器，也无法从眼动仪接收注视数据。初始化连接的命令是 `pylink.EyeLink()`。这个命令只接受一个参数，即主机 PC 的 IP 地址。如果你省略 IP 地址，此函数将使用 EyeLink 主机 PC 的默认地址，即 100.1.1.1。

命令 `pylink.EyeLink()` 返回一个 EyeLink 对象（即下面示例代码中的 `tk`），它有一系列方法，我们可以使用这些方法通过运行在主机 PC 上的软件与眼动仪进行交互。一旦建立了活动连接，EyeLink 主机 PC 的状态将切换为“链路已打开”（显示在其屏幕的右上角）。

```python
tk = pylink.EyeLink('100.1.1.1')
```

要与主机 PC 通信，显示 PC 必须与主机 PC 位于同一网络中。根据 EyeLink 用户手册，显示 PC 的 IP 地址通常设置为 100.1.1.2，子网掩码为 255.255.255.0。“连接失败”错误最常见的原因是显示 PC 的 IP 地址设置不正确。

你实验室里的眼动仪可能并不总是可用，或者你可能发现，在未物理连接到 EyeLink 主机 PC 的计算机上调试你的实验脚本更为方便。如果你的脚本不依赖于实时眼动数据，你可以使用以下命令打开一个到追踪器的模拟连接。

```python
tk = pylink.EyeLink(None)
```

当任务完成时，我们使用 `close()` 命令终止连接。

```python
tk.close()
```

## 打开/关闭 EDF 数据文件

EyeLink 主机 PC 是一台专用于眼动追踪和数据记录的机器。在新测试会话开始时，我们在主机 PC 上打开一个数据文件来存储眼动数据。在关闭数据文件后，可以在测试会话结束时从主机 PC 检索数据文件。为了向后兼容，EDF 文件名不应超过八个字符（不包括“.edf”扩展名）。要在主机 PC 上打开 EDF 数据文件，请使用以下命令。

```python
tk.openDataFile('test.edf')
```

要关闭当前在主机 PC 上打开的 EDF 数据文件，请调用以下命令。

```python
tk.closeDataFile()
```

## 配置追踪器

各种参数（例如，采样率或追踪的眼睛）可以通过点击 EyeLink 主机 PC 软件上的相关 GUI 按钮进行更改。然而，一种不太容易出错的方法是从你的实验脚本使用 `sendCommand()` 函数向主机 PC 发送命令来配置追踪器参数。例如，下面的命令将采样率设置为 1000 Hz。

```python
tk.sendCommand("sample_rate 1000")
```

## 打开用于校准的窗口

如前所述，我们需要校准追踪器以估计参与者正在注视的空间位置。对于基于屏幕的任务，校准通常涉及在屏幕的不同位置呈现一个注视目标。正如我们在前面章节中看到的，绘制东西到屏幕的第一步是打开一个窗口。最直接的方法是调用 Pylink 函数 `pylink.openGraphics()` 来打开一个校准窗口。但也可以使用 PsychoPy 或 Pygame 窗口进行校准（有关自定义校准图形的信息，请参见第 7 章）。

```python
pylink.openGraphics()
```

在追踪器校准完成或测试会话结束时，调用以下命令关闭窗口。

```python
pylink.closeGraphics()
```

## 校准追踪器

使用 EyeLink 追踪器时，校准通常是一个两步过程：校准追踪器并评估所得的校准模型。这两个步骤都涉及在一系列已知的屏幕位置呈现视觉目标。要求观察者移动视线以跟随校准目标。校准过程可以使用 3、5、9 或 13 个屏幕位置。如果你使用下巴托来固定观察者的头部，9 点校准将给你最好的结果。当头部可以自由移动时（即，在不受约束的情况下进行追踪），5 点或 13 点校准将为你提供更好的结果。



## 校准与验证

远程模式下，校准后有一个验证过程。在此过程中，一个视觉目标会出现在已知的屏幕位置，观察者需要移动视线跟随该目标。通过比较眼动仪报告的注视位置与目标的物理位置，眼动仪可以估算不同屏幕位置的注视误差。这个两步程序（校准和验证）只需要一条Pylink命令：

```
tk.doTrackerSetup()
```

除了呈现校准目标外，`doTrackerSetup()` 命令还可以将摄像机图像传输到显示电脑（见图4.2），以便进行摄像机对焦和阈值调整。一旦眼动仪进入校准模式，实验者可以按 `Enter` 键显示或隐藏摄像机图像（见图4.2左侧面板），按 `C` 键进行校准，按 `V` 键进行验证，按 `O` 键（输出的缩写）退出校准例程。

## 开始/停止记录

通常，最好在每个试验开始时开始数据记录，在每个试验结束时停止记录。这样做，眼动仪会跳过试验间间隔，减小EDF数据文件的大小，并简化后续分析阶段的工作。在需要连续记录的情况下（例如，在fMRI或EEG研究中），可以在一个会话（或运行）开始时开始数据记录，并在会话结束时停止。

要开始数据记录，请调用 `startRecording()`。该命令有四个参数，指定在EDF数据文件中记录哪些类型的数据（事件或样本；关于EyeLink数据类型的简要讨论，请参见第6章和第8章），以及在测试期间通过链接可用哪些类型的数据。当四个参数都设为1时，眼动仪将在数据文件中记录事件和样本，并通过链接提供这两种类型的数据。

图4.2 一个显示摄像机图像（左）和校准目标（右）的校准窗口

要停止记录，请调用 `stopRecording()` 命令。

```
tk.stopRecording()
```

## 日志消息

建议记录消息以标记测试期间发生的各种事件，并存储有助于数据分析的信息。在示例脚本中，`sendMessage()` 命令用于记录当前的试验编号。所有消息都带有时间戳，并存储在EDF数据文件中。

```
tk.sendMessage(f'Trial: {i}')
```

## 获取EDF数据文件

所有EDF数据文件都存储在主机电脑上，除非被删除或覆盖。当一个测试会话结束时，我们使用 `closeDataFile()` 关闭EDF文件，并使用 `receiveDataFile()` 将EDF文件下载到显示电脑。`receiveDataFile()` 命令有两个参数——要下载的EDF文件和要将EDF文件存储在显示电脑上的位置。下面的命令不会更改EDF文件名；当然，如果需要，你可以重命名下载的EDF文件并将其添加到所需的文件夹（例如，“~/results/subj_01.edf”）。

```
tk.closeDataFile()
tk.receiveDataFile('test.edf', 'test.edf')
```

## 一个真实示例：自由观看

上一节的示例脚本说明了眼动仪集成的关键步骤，但没有向参与者呈现任何刺激。本节将提供一个完整的脚本，说明常用的命令和推荐用于EyeLink眼动仪的脚本协议。这个示例脚本中实现的任务很简单。我们在屏幕上呈现一张图片，当参与者观看完毕后按下一个键。完整的脚本如下所示；我将详细解释脚本的关键部分。

在这个脚本中，Pygame库被用于呈现视觉刺激和记录参与者响应。原因是Pylink的内置函数 `pylink.openGraphics()` 基于SDL库，而Pygame也基于同一个库。因此，当我们调用 `pylink.openGraphics()` 时，Pylink可以使用现有的Pygame窗口来校准眼动仪。在后面的章节中，我们将讨论如何使用PsychoPy窗口进行校准以及如何自定义校准例程的行为。

```python
#!/usr/bin/env python3
#
# Filename: free_viewing.py
# Author: Zhiguo Wang
# Date: 2/7/2020
#
# Description:
# A free-viewing task implemented in Pygame.
# Press any key to terminate a trial

import os
import random
import pylink
import pygame
from pygame.locals import *

# Screen resolution
SCN_W, SCN_H = (1280, 800)

# Step 1: Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Step 2: open an EDF data file on the EyeLink Host PC
tk.openDataFile('freeview.edf')
# Optional file header
tk.sendCommand("add_file_preamble_text 'Free Viewing Task'")

# Step 3: Set tracking parameters, e.g., sampling rate
#
# Put the tracker in offline mode before we change its parameters
tk.setOfflineMode()

# Set the sampling rate to 1000 Hz
tk.sendCommand("sample_rate 1000")

# Send screen resolution to the tracker
tk.sendCommand(f"screen_pixel_coords = 0 0 {SCN_W-1} {SCN_H-1}")

# Record a DISPLAY_SCREEN message to let Data Viewer know the
# correct screen resolution to use when visualizing the data
tk.sendMessage(f'DISPLAY_COORDS 0 0 {SCN_W - 1} {SCN_H - 1}')

# Set the calibration type to 9-point (HV9)
tk.sendCommand("calibration_type = HV9")

# Step 4: open a Pygame window; then, call pylink.openGraphics()
# to request Pylink to use this window for calibration
pygame.display.set_mode((SCN_W, SCN_H), DOUBLEBUF | FULLSCREEN)
pygame.mouse.set_visible(False)  # hide the mouse cursor
pylink.openGraphics()

# Step 5: calibrate the tracker, then run through the trials
tk.doTrackerSetup()

# Parameters of all trials stored in a list
t_pars = [
    ['quebec.jpg', 'no_people'],
    ['woods.jpg', 'with_people']
    ]

# Define a function to group the lines of code that will be executed
# in each trial
def run_trial(params):
    ''' Run a trial

    params: image, condition in a list,
    e.g., ['quebec.jpg', 'no_people'] '''

    # Unpacking the picture and correct keypress

    pic, cond = params

    # Load the picture, scale the image to fill up the screen

    pic_path = os.path.join('images', pic)
    img = pygame.image.load(pic_path)
    img = pygame.transform.scale(img, (SCN_W, SCN_H))

    # Record_status_message: show some info on the Host PC

    tk.sendCommand(f"record_status_message 'Picture: {pic}'")

    # Drift-check; re-calibrate if ESCAPE is pressed
    # parameters: x, y, draw_target, allow_setup

    tk.doDriftCorrect(int(SCN_W/2), int(SCN_H/2), 1, 1)

    # Start recording
    # parameters: file_event, file_sample, link_event, link_sample
    tk.startRecording(1, 1, 1, 1)
    # Wait for 100 ms to cache some samples
    pylink.msecDelay(100)

    # Present the image
    surf = pygame.display.get_surface()
    surf.blit(img, (0, 0))
    pygame.display.flip()

    # Log a message to mark image onset
    tk.sendMessage('image_onset')

    # Log a '!V IMGLOAD' message to the EDF data file, so Data Viewer
    # knows where to find the image when visualizing the gaze data
    img_path = f'images/{pic}'
    tk.sendMessage(f'!V IMGLOAD FILL {img_path}')

    # Wait for a key response
    pygame.event.clear()  # clear all cached events
    got_key = False
    while not got_key:
        for ev in pygame.event.get():
            if ev.type == KEYDOWN:
                tk.sendMessage(f'Keypress {ev.key}')
                got_key = True

    # clear the screen
    surf.fill((128, 128, 128))
    pygame.display.flip()

    # clear the host backdrop as well
    tk.sendCommand('clear_screen 0')

    # Log a message to mark image offset
    tk.sendMessage('image_offset')

    # stop recording
    tk.stopRecording()

# Run through the trials in a random order
random.shuffle(t_pars)
for trial in t_pars:
    run_trial(trial)

# Step 6: close the EDF data file and download it
tk.closeDataFile()
tk.receiveDataFile('freeview.edf', 'freeview.edf')

# Step 7: close the link to the tracker and quit Pygame
tk.close()
pygame.quit()
```

如前所述，这个脚本使用Pygame函数来呈现图片和记录键盘响应。因此，脚本以导入Pygame和Pygame本地常量（参见第3章）开始。然后，我们通过将一个二元元组 (1280, 800) 解包到两个变量 SCN_W 和 SCN_H 来指定屏幕尺寸。我们将所有试验的参数存储在一个列表 (t_pars) 中，就像我们在第2章和第3章的示例脚本中所做的那样。对于与眼动相关的命令，我在这里重点介绍几个重要的。

## EDF文件中的Preamble Text

一个好做法是在EDF数据文件中放入一些头部信息。否则，很难分辨哪个EDF数据文件属于哪个研究项目。请注意，头部文本，即“Free Viewing Task”，需要放在一对单引号中，整个命令需要放在双引号中。确保这是实验会话中发送的第一条EyeLink命令/消息。

```
# optional file header to identify the experimental task
tk.sendCommand("add_file_preamble_text 'Free Viewing Task'")
```

## 离线模式

`setOfflineMode()` 命令在EyeLink脚本中经常被调用。这个命令将眼动仪置于离线（空闲）模式，以便它可以接受配置命令。



## EyeLink 主机命令

Pylink 可以发送多种命令来控制追踪器。此示例脚本演示了一些常用命令，例如“sample_rate”。其中“screen_pixel_coords”命令尤为重要，因为追踪器需要此信息来估算以视角度数为单位的眼动速度。速度数据是准确在线检测眼动事件（扫视和注视）所必需的。“calibration_type”命令控制校准网格的大小，例如3点（HV3）、5点（HV5）和9点（HV9）。

```
# 将采样率设置为 1000 Hz
tk.sendCommand("sample_rate 1000")

# 将屏幕分辨率发送给追踪器
tk.sendCommand(f"screen_pixel_coords = 0 0 {SCN_W-1} {SCN_H-1}")

# 将校准类型设置为9点（HV9）
tk.sendCommand("calibration_type = HV9")
```

## 校准窗口

如前所述，*pylink.openGraphics()* 命令将打开一个窗口，以便应用程序可以在显示电脑上绘制眼动追踪器摄像头图像、显示校准目标并处理键盘事件。目前无需讨论此函数封装的所有例程。如果已有活动的 Pygame 窗口，当我们调用 *pylink.openGraphics()* 时，Pylink 将使用该窗口进行校准。

## 记录状态消息

建议在每次试验开始时，在主机电脑屏幕的右下角显示一些试验信息（见图 4.3）。这通过发送“record_status_message”命令来实现。

```
# Record_status_message：在主机电脑上显示一些信息
tk.sendCommand(f"record_status_message 'Picture: {pic}'")
```

在此示例脚本中，记录状态消息仅显示当前试验编号。它也可以包含更多信息，以便实验者轻松识别正在测试哪个试验、已完成多少试验、当前试验属于哪个实验条件等（图 4.3）。

## 漂移检查/漂移校正

此示例脚本中展示的最关键命令之一是 *doDriftCorrect()*。执行此命令后，屏幕上会出现一个目标，要求实验者（或参与者）注视该目标。实验者（或参与者）按下一个键来注册当前注视位置。追踪器将比较追踪器估算的注视位置和目标的实际位置，并报告当前的跟踪精度。

此功能被称为漂移校正或漂移检查，可将其视为跟踪精度的1点验证。漂移校正的概念源自早期头戴式 EyeLink 眼动追踪器。在这些型号中，头带可能滑动并导致注视数据漂移（尤其是在仅瞳孔模式下跟踪时）。该问题通过根据漂移校正程序报告的注视误差对注视数据进行线性校正来解决。对于较新的 EyeLink 眼动追踪器，默认情况下，漂移检查目标处的任何注视误差不再用于校正校准模型，因为瞳孔-CR 跟踪算法对头部或摄像头的微小位移具有鲁棒性。相反，对于所有较新的 EyeLink 型号，漂移校正例程充当“漂移检查”；它检查跟踪精度，并允许用户在必要时重新校准。

```
# 漂移检查；如果按下 ESCAPE 则重新校准
# 参数：x, y, draw_target, allow_setup
tk.doDriftCorrect(int(SCN_W/2), int(SCN_H/2), 1, 1)
```

*doDriftCorrect()* 命令接受四个参数。前两个是漂移检查目标的 x、y 像素坐标。注意，x、y 必须是整数，例如 512、384。第三个参数指定 Pylink 是否应该绘制目标。如果设置为 0，我们需要首先在 (x、y) 像素坐标处绘制自定义目标，然后调用 *doDriftCorrect()* 命令。第四个参数控制如果按下 ESCAPE 键，Pylink 是否应该触发校准例程。

## 日志消息

每当发生关键事件时（例如，图片出现在屏幕上），都应向追踪器发送消息。通过 EDF 数据文件中的这些消息，我们可以确定特定事件发生的时间，并对记录进行有意义的分析分割。示例脚本在图片出现在屏幕上后立即向追踪器发送“Image_onset”消息。

```
# 发送消息以标记图像呈现
tk.sendMessage('Image_onset')
```

除了用户定义的消息外，我们还可以记录对 SR Research Data Viewer 中的离线数据分析和可视化有用的消息。我们将在第5章中详细讨论这些消息。在这个基本示例脚本中，IMGLOAD 消息的特殊“!IV”前缀表示该消息是为 Data Viewer 准备的。

```
# 记录一条 DISPLAY_SCREEN 消息，以便 Data Viewer
# 知道在可视化数据时使用正确的屏幕分辨率
tk.sendMessage(f'DISPLAY_SCREEN 0 0 {SCN_W - 1} {SCN_H - 1}')

# 将一条 '!IV IMGLOAD' 消息记录到 EDF 数据文件，以便 Data Viewer
# 在可视化注视数据时知道在哪里找到图像
img_path = os.path.join('images', pic)
tk.sendMessage(f'!IV IMGLOAD FILL {img_path}')
```

## 错误和异常处理

到目前为止尚未涉及的一个重要主题是错误和异常处理，即如果命令失败了我们应该怎么做。为了保持代码简洁易懂，本书中介绍的示例脚本并未完全实现错误处理。这并不意味着错误处理不重要。恰恰相反。为了说明错误处理的重要性，我将给出两个与上一节介绍的简短自由观看脚本相关的例子。

如果在追踪器未连接时执行 `pylink.EyeLink('100.1.1.1')` 命令，Python 解释器将引发运行时错误，抱怨“无法连接到 100.1.1.1 处的追踪器”。此错误将使你的脚本崩溃并打印出许多其他错误消息。

```
>>> pylink.EyeLink('100.1.1.1')
连接超时Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/pylink/eyelink.py", line 207, in __init__
    self.open(trackeraddress,0)
RuntimeError: Could not connect to tracker at 100.1.1.1
```

处理此错误的正确方法是将 `pylink.EyeLink('100.1.1.1')` 命令放在 `try` 语句中。

```
# 连接到追踪器
try:
    tk = pylink.EyeLink('100.1.1.1')
except RuntimeError as err:
    fix = '\n请仔细检查刺激呈现电脑的 IP 地址！'
    print(err, fix)
```

使用 try 语句，Python 解释器不会硬崩溃，而是会给出一个自定义的警告消息。

```
>>>
无法连接到 100.1.1.1 处的追踪器
请仔细检查刺激呈现电脑的 IP 地址！
```

我不会深入探讨细节，但感兴趣的用户应参考官方 Python 文档 (https://docs.python.org/3/tutorial/errors.html)。类似的技巧可用于处理自由观看脚本中与 `doDriftCorrect()` 命令相关的异常；例如，如果此命令失败，我们可以调用 `doTrackerSetup()` 来重新校准追踪器。

除了用于异常处理的内置 Python 例程外，自定义代码也可用于处理潜在的错误。例如，EDF 数据文件名只能包含字母、数字和下划线（"_"），并且长度限制为八个字符。如果你需要为每个测试会话指定一个唯一的 EDF 数据文件名，明智的做法是检查文件名是否符合这些规则。

```
from string import ascii_letters, digits

# 循环直到指定有效的 EDF 数据文件名
print('请指定一个 EDF 数据文件名。\n' + \
'文件名应仅包含字母、数字\n' + \
'和下划线；不应超过 8 个字符')
while True:
    edf_fname = input('\n-->')

# 去除尾部空格（如果有的话）
edf_fname = edf_fname.rstrip()

# 如果 'edf_fname' 中包含 '.edf' 扩展名，则将其移除
edf_fname = edf_fname.split('.')[0]

# 检查文件名是否有效
allowed_char = ascii_letters + digits + '_'
if not all([c in allowed_char for c in edf_fname]):
    print('错误：文件名中包含无效字符')
elif len(edf_fname) > 8:
    print('错误：EDF 文件名不应超过 8 个字符')
else:
    break

# 打印 EDF 文件名
print('你指定的文件名是：', edf_fname)
```

通过此代码片段，将出现一个 Python shell，提示你指定一个 EDF 数据文件名。只有当你输入了有效的文件名时，Python 解释器才会中断循环。

```
>>>
请指定一个 EDF 数据文件名。
文件名应仅包含字母、数字
和下划线；不应超过 8 个字符

-->asdfg@
错误：文件名中包含无效字符

-->abcd12345
错误：EDF 文件名不应超过 8 个字符

-->abcd1234.edf
你指定的文件名是：  abcd1234
```



如前所述，为简洁起见，本书提供的示例脚本中并未充分考虑错误处理。我强烈建议读者查看 EyeLink 开发者套件中包含的示例脚本，以了解这方面的良好实践。这些脚本妥善处理了使用 Pylink 库时可能发生的错误和异常。

在本章中，我们简要讨论了眼动追踪以及 Pylink 库的基本特性和功能。在编写任务程序时，务必牢记数据分析和可视化的需求。在实验脚本上投入少量时间，可以在分析阶段节省大量时间。第 5 章将讨论允许与 Data Viewer 无缝集成的编程协议，Data Viewer 是 SR Research 提供的一款强大的数据分析和可视化软件。

# 第 5 章
准备支持 Data Viewer 分析和可视化的脚本

## 内容

- 试次分段 108
- 试次变量 111
- 兴趣区 112
- 背景图形 115
  - 图像 116
  - 视频 119
  - 简单绘图 120
  - 绘图列表文件 122
- 目标位置 123
- PsychoPy 示例脚本 125
  - Stroop 任务 125
  - 视频 133
  - 追踪任务 138

Data Viewer 是 SR Research 开发的一个软件包，用于可视化和分析 EyeLink® 数据（见图 5.1）。当然，可以编写 Python 脚本来检索特定分析所需的眼动数据（见第 8 章）。然而，Data Viewer 是一个非常方便的工具，用于处理使用 EyeLink 眼动仪记录的眼动数据。常用的依赖测量，如兴趣区的注视时间和注视次数，只需点击几次鼠标即可获得。

分析眼动数据时，通常更倾向于将记录分段为“试次”，即我们操纵特定刺激或实验条件的短时间段。一个实验通常包含数十个甚至数百个试次，允许研究者估算给定实验条件下的典型（平均）结果模式。为了使 Data Viewer 能够将眼动数据分段为试次并便于进一步分析，我们需要在 EyeLink 数据文件中记录一些信息，以便 Data Viewer 知道：（a）每个试次的开始和结束时间；（b）一个试次属于哪个或哪些条件；（c）关键试次事件的开始/结束时间，例如刺激开始；（d）与试次相关的兴趣区的位置和开始时间；以及（e）参与者在试次中的反应（反应时间、正确率等）。将任务期间呈现的图像或视频提供给 Data Viewer 也很有帮助。然后，可以在背景图像或视频上绘制眼动数据，以促进数据分析和解释。

108

## 5 准备支持 Data Viewer 分析和可视化的脚本

![](img/f9083d36bb917eabf5d445c531cdf2f6_113_0.png)

图 5.1 SR Research 开发的 Data Viewer 软件是分析和可视化眼动数据的便捷工具

在实验脚本中，可以在眼动数据文件中记录特殊的“Data Viewer 集成”消息，以方便在 Data Viewer 中进行数据分析。以下部分将讨论各种 Data Viewer 集成消息，并用简短的脚本说明其用法。这些脚本仅用于说明目的。如果您需要实验任务的模板，请使用本章最后一节提供的示例脚本。您也可以参阅 EyeLink Data Viewer 用户手册，了解集成消息的详细描述。

## 试次分段

Data Viewer 需要知道每个试次的开始和结束时间，才能将记录分段为试次，这与脑电图数据分析中的分段（epoching）非常相似。试次的开始和结束由以保留关键字 TRIALID 和 TRIAL_RESULT 开头的消息标记。当 Data Viewer 看到关键字“TRIALID”和“TRIAL_RESULT”时，它知道这些标记了试次的开始和结束。这不是强制性的，但您可以在 TRIALID 和 TRIAL_RESULT 消息中包含额外信息。

```
TRIALID <有助于识别试次的值>
TRIAL_RESULT <代表可能试次结果的值>
```

消息使用 *sendMessage()* 函数写入 EDF 文件。假设“tk”是我们已经初始化的追踪器连接；我们可以在每个试次开始时包含以下代码行。在 TRIALID 标记之后，您总是需要发送一些数据来帮助识别当前试次。

```
tk.sendMessage('TRIALID 1')
```

在试次结束时，我们包含以下代码行来发送“TRIAL_RESULT”消息。这里，我们在 TRIAL_RESULT 消息中添加一个标志“0”，表示试次成功完成。

```
tk.sendMessage('TRIAL_RESULT 0')
```

以下脚本说明了在典型实验中使用 TRIALID 和 TRIAL_RESULT 消息。

```
#!/usr/bin/env python3
#
# 文件名：trial_segmentation.py
# 作者：王志国
# 日期：2021年2月6日
#
# 描述：
# 该脚本说明了 Data Viewer 用于将记录分段为试次的 TRIALID 和 TRIAL_RESULT 消息

import pylink

# 连接到追踪器
tk = pylink.EyeLink()

# 在主机上打开一个 EDF
# 文件名长度不得超过 8 个字符
tk.openDataFile('seg.edf')

# 运行五个试次
for trial in range(1, 6):
    # 打印一条消息以显示当前试次
    print(f'试次编号: {trial}')
    # 记录一条 TRIALID 消息以标记试次开始
    tk.sendMessage(f'TRIALID {trial}')

    # 开始记录
    tk.startRecording(1, 1, 1, 1)

    # 假设我们正在执行某项操作 2 秒
    pylink.pumpDelay(2000)

    # 停止记录
    tk.stopRecording()

    # 记录一条 TRIAL_RESULT 消息以标记试次结束
    tk.sendMessage('TRIAL_RESULT 0')

    # 等待 100 毫秒以捕获会话结束事件
    pylink.msecDelay(100)

# 关闭 EDF 文件并从主机 PC 下载它
tk.closeDataFile()
tk.receiveDataFile('seg.edf', 'trial_segmentation_demo.edf')

# 关闭连接
tk.close()
```

在这里，我们使用了一个 f-string 将当前试次编号（1、2、3 等）嵌入到 TRIAL_ID 消息中。当我们将生成的数据文件加载到 Data Viewer 中时，将会有五个试次。从图 5.2 可以清楚地看到，这五个试次被正确分段，TRIALID 和 TRIAL_RESULT 消息标记了每个试次的开始和结束。

如前所述，在大多数 EyeLink 实验中，眼动仪被指示在每个试次开始和停止记录。我们在记录开始之前发送 TRIALID 消息，在记录结束之后发送 TRIAL_RESULT 消息。然而，这不是强制性的；在 fMRI 和 EEG 研究中，您可以在数据记录进行时向追踪器发送 TRIALID 和 TRIAL_RESULT 消息。这样，您将获得一个连续的记录，其中包含多对 TRIALID 和 TRIAL_RESULT 消息，允许 Data Viewer 软件将记录分段为试次。

![](img/f9083d36bb917eabf5d445c531cdf2f6_116_0.png)

图 5.2 Data Viewer 默认使用关键字“TRIALID”和“TRIAL_RESULT”将眼动记录分段为试次

## 试次变量

一个实验通常涉及对变量的操纵。例如，在 Stroop 任务中，我们有颜色与单词含义一致或不一致的试次；例如，显示蓝色的单词“RED”将给我们一个不一致的试次。通常，将任务中操纵的所有变量记录在 EDF 数据文件中是很好的做法。然后，我们可以根据这些变量对眼动数据进行分组，以进行可视化或统计分析。除了实验者操纵的变量外，一个试次可能还会产生额外的变量，例如反应时间和正确率。这些变量也可能有助于眼动数据分析。例如，试次可以根据正确和错误的反应进行分组，或者可以排除反应极快或极慢的试次。

试次变量消息通常应在每个试次结束时发送，以便包含在记录过程中可能更新的变量，例如反应时间、正确率等。这些消息应在标记试次结束的 TRIAL_RESULT 消息之前发送。试次变量消息的格式如下所列。消息中的前缀“!V”告知 Data Viewer 该消息用于特定目的。前缀后是关键字“TRIAL_VAR”和两个附加参数——<trial_var_label> 和 <trial_var_value>，即变量的名称和我们在当前试次中分配给该变量的值。

```
!V TRIAL_VAR <trial_var_label> <trial_var_value>
```



## 兴趣区

兴趣区（Interest Areas，简称 IAs），也称为关注区域（Areas of Interest，AOIs）或感兴趣区域（Regions of Interest，ROIs），在许多注视数据分析中不可或缺。在 Data Viewer 中，一个兴趣区可以是矩形、椭圆形或“自由绘制”的形状。每个兴趣区都有一个唯一的 ID（例如 1、2、3）和一个有意义的标签（可选）。虽然兴趣区可以在数据收集后在 Data Viewer 中手动定义，但也可以在实验脚本中定义。在实验脚本本身中创建兴趣区有几个优点。它尤其适用于诸如视觉搜索或视觉世界范式等任务，在这些任务中，目标和干扰项的位置可能会在不同试验中变化。可以将特殊的“兴趣区”消息写入 EDF 文件，这些消息将允许 Data Viewer 在分析过程中显示兴趣区。在测试期间记录的兴趣区消息可以采用以下格式之一。消息总是以“!V”为前缀，后跟“IAREA”命令和一个指定兴趣区形状的标志，即“RECTANGLE”（矩形）、“ELLIPSE”（椭圆）和“FREEHAND”（自由绘制）。兴趣区 `<id>` 选项是必需的，每个兴趣区应唯一，但兴趣区的 `[label string]`（标签字符串）是可选的。

```
!V IAREA RECTANGLE <id> <left> <top> <right> <bottom> [label string]
!V IAREA ELLIPSE <id> <left> <top> <right> <bottom> [label string]
!V IAREA FREEHAND <id> <x1, y1> <x2, y2> ... <xn, yn> [label string]
```

作为示例，我们将以下兴趣区消息插入到我们迄今为止一直在使用的极简风格脚本中，紧接在 `tk.startRecording(1, 1, 1, 1)` 命令之后。请记住，Data Viewer 将使用兴趣区消息的时间戳来确定在试验回放期间何时显示它们。在 Data Viewer 中，可以通过选择每个试验下的“自定义兴趣区集”字段来检查每个兴趣区的详细信息（见图 5.4）。

**图 5.4** Data Viewer 从 EDF 数据文件中的消息重建兴趣区

假设实验任务涉及许多兴趣区（例如，阅读任务）。在这种情况下，所有兴趣区定义可以放在一个纯文本文件中，称为兴趣区集（.ias）文件。在 .ias 文件中，定义了多个兴趣区，每个兴趣区占一行。请注意，在 .ias 文件中的兴趣区定义不再需要“!V”前缀。

```
RECTANGLE | 1 | 51 | 29 | 146 | 82 | Buck
RECTANGLE | 2 | 146 | 29 | 195 | 82 | did
RECTANGLE | 3 | 195 | 29 | 244 | 82 | not
RECTANGLE | 4 | 244 | 29 | 311 | 82 | read
RECTANGLE | 5 | 311 | 29 | 360 | 82 | the
RECTANGLE | 6 | 360 | 29 | 536 | 82 | newspapers
```

要让 Data Viewer 读取兴趣区集文件，请在实验脚本中包含以下格式的消息。

```
!V IAREA FILE <ias_file>
```

兴趣区集文件也可以包含每个兴趣区的开始和结束时间戳，这有助于创建“动态”兴趣区。有关兴趣区格式的更多信息，请参阅 Data Viewer 用户手册。

## 背景图形

为了数据检查和可视化，同时拥有背景图形（例如，图像）和注视数据（采样、注视、眼跳等）是很有帮助的。由于 EDF 文件只包含眼动跟踪数据和消息，而不包含图像，因此理想的解决方案是在 EDF 数据文件中嵌入指向图像存储位置的消息。这样，当导入数据文件时，Data Viewer 将找到每个试验的背景图形。背景图形可以是图像、简单的绘图，甚至是视频。

如第 4 章所述，让跟踪器知道屏幕尺寸（以像素为单位）至关重要，这样跟踪器才能利用此信息估计眼球运动的速度。为了正确地将注视数据叠加在背景图形之上，我们必须在 EDF 数据文件中记录一个 `DISPLAY_COORDS` 消息。此消息告知 Data Viewer 屏幕的大小，其格式如下所列。

```
DISPLAY_COORDS <left> <top> <right> <bottom>
```

此消息通常在数据记录开始之前发送给跟踪器。在下面的示例代码中，`DISPLAY_COORDS` 消息是一个保留关键字，不像 `TRIALID` 和 `TRIAL_RESULT` 消息那样带有“!V”前缀。

```
tk.sendMessage('DISPLAY_COORDS 0 0 1023 767')
```

## 图像

对于指定背景图像的消息，格式可以是以下之一。命令“!V IMGLOAD”后跟一个关键字，该关键字指定图像的参考点。“FILL”命令将拉伸图像以填充整个屏幕；“TOP_LEFT”和“CENTER”命令告诉 Data Viewer 将图像的左上角或中心放置在指定的屏幕像素坐标处，即 `<x_position>` 和 `<y_position>`。`[width]` 和 `[height]` 参数是可选的。

```
!V IMGLOAD FILL <image>
!V IMGLOAD TOP_LEFT <image> <x_position> <y_position> [width] [height]
!V IMGLOAD CENTER <image> <x_position> <y_position> [width] [height]
```

`<image>` 文件名应包含图像文件的完整路径，该路径相对于 EDF 数据文件本身的位置。假设我们的脚本文件夹具有以下结构，EDF 数据文件保存在“data_files”文件夹中，而脚本使用的图像保存在“images”文件夹中。

在“image_1.png”出现在屏幕上后，我们立即发送给跟踪器的消息应采用以下格式。在此消息中，“.”（一个点）代表 EDF 数据文件夹（即“data_files”），而“..”（两个点）表示在文件夹层次结构中向上移动一级。

```
tk.sendMessage('!V IMGLOAD FILL ./../images/image_1.png')
```



## IMGLOAD 命令

为了说明 IMGLOAD 命令的用法，我们在目前为止使用的脚本中，于记录开始后立即添加一条消息。此消息的格式比上一条简单得多，因为图像存储在与 EDF 数据文件相同的目录中。此处我们还发送 DISPLAY_COORDS 命令，以记录正确的屏幕分辨率用于数据可视化。

```
#!/usr/bin/env python
#
# Filename: image_load.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# This script illustrates the IAREA messages
# that Data Viewer uses to reconstruct interest areas

import pylink


# Connect to the tracker
tk = pylink.EyeLink()


# Open an EDF on the Host; filename must not exceed 8 characters
tk.openDataFile('imgload.edf')


# Assume the screen resolution is 1280 x 800 pixels
SCN_W, SCN_H = (1280, 800)


# Pass the screen coordinates to the tracker
coords = f"screen_pixel_coords = 0 0 {SCN_W - 1} {SCN_H - 1}"
tk.sendCommand(coords)

# Record a DISPLAY_COORDS message to let Data Viewer know the
# correct screen resolution to use when visualizing the data
tk.sendMessage(f'DISPLAY_COORDS 0 0 {SCN_W - 1} {SCN_H - 1}')

# Run through five trials
for trial in range(1, 6):
    # Print out a message to show the current trial
    print(f'Trial #: {trial}')

    # Log a TRIALID message to mark the trial start
    tk.sendMessage(f'TRIALID {trial}')

    # Start recording
    tk.startRecording(1, 1, 1, 1)

    # Assuming an image is presented in the task, and we would like
    # to have the same image in the background when visualizing data
    # in Data Viewer
    tk.sendMessage('!\V IMGLOAD FILL woods.jpg')

    # Pretending that we are doing something for 2-sec
    pylink.pumpDelay(2000)

    # Stop recording
    tk.stopRecording()

    # Log a TRIAL_RESULT message to mark trial ends
    tk.sendMessage('TRIAL_RESULT 0')

# Wait for 100 to catch session end events
pylink.msecDelay(100)

# Close the EDF file and download it from the Host PC
tk.closeDataFile()
tk.receiveDataFile('imgload.edf', 'imgload_demo.edf')

# Close the link
tk.close()
```

当我们加载 EDF 数据文件时，图像将显示在 Data Viewer 中（见图 5.5）。IMGLOAD 命令通常隐藏在 Data 面板中。勾选 Preference 面板中的 "Include Display Command Messages" 选项，将显示 IMGLOAD 命令以及其他集成消息（例如 TRIALID）。

**图 5.5** Data Viewer 软件截图，显示用于注视数据叠加的背景图像

需要注意的是，背景图像消息的时间戳控制着该图像在 Data Viewer 试次回放期间的显示时间。因此，这些消息应在将图像绘制到屏幕的代码之后立即发送。如果无法做到这一点，请为 IMGLOAD 消息添加一个时间偏移量，以便 Data Viewer 在加载 EDF 数据文件时能校正其时间（参见本章包含的 Stroop 脚本以了解此方法的示例）。

## 视频

对于涉及视频的任务，将视频加载到 Data Viewer 中以便正确定义动态兴趣区并将注视数据分配给正确的视频帧，这是可取的。要将视频作为回放录制数据时的背景图形，Data Viewer 需要知道每帧的时间戳以及视频在屏幕上的位置。为此，我们需要为视频的每一帧在 EDF 数据文件中记录“!V VFRAME”消息。VFRAME 消息的格式如下。

```
!V VFRAME <frame_number> <pos_x> <pos_y> <movie_file>
```

请注意，对于视频位置，我们需要以屏幕像素坐标指定视频左上角的位置。有关 VFRAME 消息用法的示例，请参阅本章后半部分的视频示例脚本。

## 简单绘图

Data Viewer 还能识别那些请求其绘制简单图形作为注视叠加背景的消息。考虑一个屏幕，其中注视点两侧有两个圆圈，红色的那一个是扫视目标。每次向参与者展示此屏幕时，我们可以截取屏幕截图，并向追踪器发送适当的图像加载消息，以便图像能自动加载到 Data Viewer 中。一个替代的轻量级解决方案是直接在 Data Viewer 中使用预定义格式的消息绘制形状。

Data Viewer 支持多种绘图命令。CLEAR 命令清除屏幕；DRAWLINE 命令绘制一条线；DRAWBOX 命令绘制一个矩形，而 FILLBOX 命令绘制一个填充的方框。FIXPOINT 命令可用于绘制空心或实心的圆。

```
!V CLEAR <red> <green> <blue>
!V DRAWLINE <red> <green> <blue> <x_start> <y_start> <x_end> <y_end>
!V DRAWBOX <red> <green> <blue> <left> <top> <right> <bottom>
!V FILLBOX <red> <green> <blue> <left> <top> <right> <bottom>
!V FIXPOINT <target_red> <target_green> <target_blue> <erase_red> <erase_green> <erase_blue> <x> <y> <outer_diameter> <inner_diameter>
```

我们需要为绘图命令提供颜色（RGB 格式）和屏幕像素坐标。对于 FIXPOINT 命令，目标颜色（<target_*>）是轮廓线的颜色，而擦除颜色（<erase_*>）是注视中心（或“填充”）的颜色。在下面的示例脚本中，我们使用 FIXPOINT 命令绘制一个黑点作为中央注视点，一个空心圆作为非目标，以及一个红色实心圆作为扫视目标。请注意，我们还发送了 DISPLAY_COORDS 消息，以便 Data Viewer 知道屏幕的大小以及在何处绘制 FIXPOINT。

Data Viewer 根据消息重建的屏幕可能与测试时呈现的屏幕不完全一致，但对于数据可视化来说已足够（见图 5.6）。

```
#!/usr/bin/env python
#
# Filename: simple_drawing.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# This script illustrates the various drawing commands
# supported by Data Viewer

import pylink

# Connect to the tracker
tk = pylink.EyeLink()

# Open an EDF on the Host; filename must not exceed 8 characters
tk.openDataFile('drawing.edf')

# Assume the screen resolution is 1280 x 800 pixels
SCN_W, SCN_H = (1280, 800)

# Pass the screen coordinates to the tracker
coords = f'screen_pixel_coords = 0 0 {SCN_W - 1} {SCN_H - 1}'
tk.sendCommand(coords)

# Record a DISPLAY_COORDS message to let Data Viewer know the
# correct screen resolution to use when visualizing the data
tk.sendMessage(f'DISPLAY_COORDS 0 0 {SCN_W - 1} {SCN_H - 1}')

# Run through five trials
for trial in range(1, 6):
    # Print out a message to show the current trial
    print(f'Trial #: {trial}')

    # Log a TRIALID message to mark trial start
    tk.sendMessage(f'TRIALID {trial}')

    # Start recording
    tk.startRecording(1, 1, 1, 1)

    # Clear the screen to show a white background
    tk.sendMessage('!V CLEAR 255 255 255')
    # Draw a central fixation dot
    tk.sendMessage('!V FIXPOINT 0 0 0 0 0 0 512 384 25 0')
    # Draw the non-target
    tk.sendMessage('!V FIXPOINT 0 0 0 255 255 255 312 384 80 75')
    # Draw the target
    tk.sendMessage('!V FIXPOINT 255 0 0 255 0 0 712 384 80 0')

    # Pretending that we are doing something for 2-sec
    pylink.pumpDelay(2000)

    # Stop recording
    tk.stopRecording()

    # Log a TRIAL_RESULT message to mark trial ends
    tk.sendMessage('TRIAL_RESULT 0')

# Wait for 100 to catch session end events
pylink.msecDelay(100)

# Close the EDF file and download it from the Host PC
tk.closeDataFile()
tk.receiveDataFile('drawing.edf', 'drawing_demo.edf')

# Close the link
tk.close()
```

## 绘制列表文件

假设在 Data Viewer 中构建刺激屏幕需要大量的图像加载和绘图消息。在这种情况下，可以使用单个消息指向一个纯文本文件，该文件包含所有 Data Viewer 集成命令。这些文件被称为绘制列表文件，其扩展名为“.dlf”（即“draw list file”的缩写）。绘制列表文件可以包含简单的绘图命令，以及加载背景图像的命令。与兴趣区集文件类似，绘制列表文件中的命令不需要“!V”前缀。在下面的 .dlf 示例文件中，第一条命令清除屏幕并用白色填充；第二条命令将图像“color.bmp”绘制在屏幕像素位置（33, 33）作为其左上角；第三条命令将在背景图像之上绘制一个位于（512, 384）的注视点。



## 数据查看器从EDF数据文件中记录的绘图命令重构背景图形

```
CLEAR 255 255 255

IMGLOAD TOP_LEFT color.bmp 33 33 772 644

FIXPOINT 0 0 0 255 255 255 512 384 18 4
```

在实验脚本中，我们按以下格式记录一条消息，以指向绘图列表文件。与兴趣区设置文件类似，`<draw list file>` 参数应包含绘图列表文件的完整路径，该路径相对于EDF数据文件的存储位置。

```
!V DRAW_LIST <draw list file>
```

## 目标位置

对于涉及移动目标（即，平滑追踪任务）的实验，可以使用 TARGET_POS 消息记录目标位置，以便数据查看器可以利用这些消息重构目标运动轨迹。这些消息的格式如下所示。如果有两个移动目标，则需要使用分号。用户可以使用任何关键字来定义单个目标的位置；但是，如果通过同一命令定义两个目标，请使用默认的 `<Target1 Key>` 和 `<Target2 Key>` 值，即 "TARG1" 和 "TARG2"。目标位置必须是一对位于括号内的 x、y 坐标，例如 (411, 322)；可见性参数可以是 1（可见）或 0（隐藏）。

```
!V TARGET_POS <Target1 Key> <(target1 x, target1 y)> <target 1 visibility> <target 1 step>; <Target2 Key> <(target2 x, target2 y)> <target 2 visibility> <target 2 step>
```

TARGET_POS 消息在下一次屏幕刷新之前不会更新，也就是说，当屏幕可以改变目标位置时才会更新。对于两个 TARGET_POS 消息之间的时间间隔，可以将 "step" 参数设置为 0，在这种情况下，数据查看器将插值计算两次屏幕刷新之间各个采样点的目标位置（见图 5.7）。如果 "step" 参数设置为 1，则目标位置将以步进方式变化。

目标位置数据对于推导平滑追踪任务中的增益和相位滞后等因变量是必需的。我们将在下一节中提供一个示例脚本，以说明 TARGET_POS 消息的使用。

图 5.7 数据查看器根据EDF数据文件中记录的 TARGET_POS 消息重构了目标运动模式

## PsychoPy 中的示例脚本

本节将提供三个简短的脚本，以说明本章讨论的数据查看器集成消息。这些示例反映了我对 Pylink 库的了解以及我的个人编码偏好。SR Research 提供了一套 Pylink 示例，说明了他们推荐的编码规范。这些示例包含在 EyeLink Developer's Kit 中。

## Stroop 任务

第一个示例脚本实现了经典的 "Stroop 任务"。正如 Colin MacLeod 在 1992 年指出的，"在认知心理学领域，不可能找到一个对 Stroop 效应至少没有一知半解的人。" 近三十年后，MacLeod 的说法仍然成立。Stroop 任务要求参与者说出一个颜色词的印刷颜色。例如，当参与者看到用蓝色印刷的单词 "red" 时，他们应该说 "blue"。在这些 "不一致" 试次中，语义干扰显著延迟了反应，相比之下，在 "一致" 试次中，例如，用绿色印刷的单词 "green"，则没有这种干扰。

下面的 PsychoPy 脚本展示了 Stroop 任务和数据查看器集成消息，最值得注意的是试次变量消息。该脚本包含大量注释，但我将进一步解释其中的部分代码。

```python
#!/usr/bin/env python3
#
# Filename: Stroop_task.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A Stroop task implemented in PsychoPy

import pylink
import os
import random
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy

# Monitor resolution
SCN_W, SCN_H = (1280, 800)

# Step 1: Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Step 2: Open an EDF data file on the Host
tk.openDataFile('stroop.edf')
# Add preamble text (file header)
tk.sendCommand("add_file_preamble_text 'Stroop task demo'")

# Step 3: Set up tracking parameters
#
# Put the tracker in idle mode before we change its parameters
tk.setOfflineMode()

# Sample rate, 250, 500, 1000, or 2000 (depending on the tracker models,
# not all sample rate options are supported)
tk.sendCommand('sample_rate 500')

# Pass screen resolution to the tracker
tk.sendCommand(f"screen_pixel_coords = 0 0 {SCN_W-1} {SCN_H-1}")

# Send a DISPLAY_COORDS message so Data Viewer knows the correct screen size
tk.sendMessage(f"DISPLAY_COORDS = 0 0 {SCN_W-1} {SCN_H-1}")

# Choose a calibration type, H3, HV3, HV5, HV13 (HV = horizontal/vertical)
tk.sendCommand("calibration_type = HV9")

# Step 4: # open a window for graphics and calibration
#
# Create a monitor object to store monitor information
customMon = monitors.Monitor('demoMon', width=35, distance=65)

# Open a PsychoPy window
win = visual.Window((SCN_W, SCN_H), fullscr=False,
                    monitor=customMon, units='pix')

# Request Pylink to use the PsychoPy window for calibration
graphics = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(graphics)

# Step 5: calibrate the tracker, and run through all the trials
calib_prompt = "Press LEFT to RED\nRIGHT to BLUE\n\nEnter to calibrate"
calib_msg = visual.TextStim(win, text=calib_prompt, color='white')
calib_msg.draw()
win.flip()

# Calibrate the tracker
tk.doTrackerSetup()

# Step 6: Run through all the trials
#
# Specify all possible experimental trials in a list; the columns are
# 'text', 'text_color', 'correct_answer' and "congruency"
my_trials = [
    ['red',  'red',  'left',  'cong'],
    ['red',  'blue', 'right', 'incg'],
    ['blue', 'blue', 'right', 'cong'],
    ['blue', 'red',  'left',  'incg']
]

# For convenience, define a run_trial function to group
# the lines of code repeatedly executed in each trial
def run_trial(params):
    """ Run a single trial

    params: a list containing trial parameters, e.g.,
            ['red',  'red',  'left',  'cong']"""

    # Unpacking the parameters
    text, text_color, correct_answer, congruency = params

    # Prepare the stimuli
    word = visual.TextStim(win=win, text=text, font='Arial',
                           height=100.0, color=text_color)

    # Take the tracker offline
    tk.setOfflineMode()

    # Send a "TRIALID" message to mark the start of a trial
    tk.sendMessage(f"TRIALID {text} {text_color} {congruency}")

    # Record_status_message : show some info on the Host PC
    msg = f"record_status_message 'Congruency={congruency}'"
    tk.sendCommand(msg)

    # Drift check/correction, params, x, y, draw_target, allow_setup
    tk.doDriftCorrect(int(SCN_W/2.0), int(SCN_H/2.0), 1, 1)

    # Put the tracker in idle mode before we start recording
    tk.setOfflineMode()

    # Start recording
    # params: file_sample, file_event, link_sample, link_event (1-yes, 0-no)
    tk.startRecording(1, 1, 1, 1)

    # Wait for 100 ms to cache some samples
    pylink.msecDelay(100)

    # Draw the target word on the screen
    word.draw()
    win.flip()
    # Record the onset time of the stimuli
    tar_onset = core.getTime()
    # Send a message to mark the onset of visual stimuli
    tk.sendMessage("stim_onset")

    # Save a screenshot to use as background graphics in Data Viewer
    if not os.path.exists('screenshots'):
        os.mkdir('screenshots')
    screenshot = f'screenshots/cond_{text}_{text_color}.jpg'
    win.getMovieFrame()
    win.saveMovieFrames(screenshot)

    # The command we used to take screenshots takes time to return
    # we need to provide a "time offset" in the IMGLOAD message, so
    # Data Viewer knows the correct onset time of the screen
    msg_offset = int((core.getTime() - tar_onset) * 1000)
    # Send an IMGLOAD message to let DV know which screenshot to load
    scn_shot = '../' + screenshot
    tk.sendMessage(f'{msg_offset} !V IMGLOAD FILL {scn_shot}')

    # Clear buffered events (in PsychoPy), then wait for key presses
    event.clearEvents(eventType='keyboard')
    gotKey = False
    key_pressed, RT, ACC = ['None', 'None', 'None']
    while not gotKey:
        keyp = event.getKeys(['left', 'right', 'escape'])
        if len(keyp) > 0:
            key_pressed = keyp[0]  # which key was pressed
            RT = core.getTime() - tar_onset  # response time
            # correct=1, incorrect=0
            ACC = int(key_pressed == correct_answer)

            # Send a message mark the key response
            tk.sendMessage(f"Key_resp {key_pressed}")
            gotKey = True

    # Clear the window at the end of a trial
    win.color = (0, 0, 0)
    win.flip()

    # Stop recording
    tk.stopRecording()
```



# 将试次变量发送到EDF数据文件中记录
tk.sendMessage(f"!V TRIAL_VAR word {text}")
tk.sendMessage(f"!V TRIAL_VAR color {text_color}")
tk.sendMessage(f"!V TRIAL_VAR congruency {congruency}")
pylink.pumpDelay(2)  # 给追踪器一个短暂休息
tk.sendMessage(f"!V TRIAL_VAR key_pressed {key_pressed}")
tk.sendMessage(f"!V TRIAL_VAR RT {round(RT * 1000)}")
tk.sendMessage(f"!V TRIAL_VAR ACC {ACC}")

# 发送“TRIAL_RESULT”消息以标记试次结束
tk.sendMessage(f"TRIAL_RESULT {ACC}")

# 按随机顺序运行一个包含8个试次的区块
trials_to_test = my_trials[:] * 2
random.shuffle(trials_to_test)
for trial in trials_to_test:
    run_trial(trial)

# 步骤7：关闭EDF数据文件
tk.setOfflineMode()  # 将追踪器置于离线模式
pylink.pumpDelay(100)  # 等待100毫秒
tk.closeDataFile()

# 步骤8：将EDF文件下载到本地文件夹（'edfData'）
msg = '正在从EyeLink主机PC下载EDF文件 ...'
edf = visual.TextStim(win, text=msg, color='white')
edf.draw()
win.flip()

if not os.path.exists('edfData'):
    os.mkdir('edfData')
tk.receiveDataFile('stroop.edf', 'edfData/stroop_demo.edf')

# 步骤9：关闭与追踪器的连接，关闭图形窗口
tk.close()
win.close()
core.quit()

## 用于校准的自定义图形

在脚本开头，除了各种标准库（例如 *pylink* 和 *random*）以及PsychoPy模块（*visual* 等）之外，我们还导入了一个名为“EyeLinkCoreGraphicsPsychoPy”的模块。该模块包含在随本书提供的示例脚本中（可从 https://github.com/zhiguo-eyelab/Pylink_book 获取）。在EyeLink开发者工具包中有一个功能更完整的版本。我们将在第7章详细讨论这个模块。目前，只需知道这个模块包含一组函数，用于在追踪器校准期间在显示器PC上绘制校准目标和摄像头图像等。要使用此模块，请将其与实验脚本放在同一文件夹中，然后在实验脚本中导入它。

```
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy
```

将追踪器连接（tk）和PsychoPy窗口（win）传递给 *EyeLinkCoreGraphicsPsychoPy* 将创建一个“图形环境”（graphics）。然后我们将此图形环境传递给 *pylink.openGraphicsEx()*，以请求Pylink使用 *EyeLinkCoreGraphicsPsychoPy* 模块中定义的自定义图形函数。

```
graphics = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(graphics)
```

## DISPLAY_COORDS 消息

如前所述，需要在EDF数据文件中记录一条“DISPLAY_COORDS”消息，以存储用于数据收集的屏幕分辨率。数据查看器需要此信息来绘制背景图形并正确叠加注视点。

```
# 发送 DISPLAY_COORDS 消息，以便数据查看器了解正确的屏幕尺寸
tk.sendMessage(f"DISPLAY_COORDS = 0 0 {SCN_W-1} {SCN_H-1}")
```

## TRIALID 和 TRIAL_RESULT 消息

我们记录 TRIALID 和 TRIAL_RESULT 消息以标记单个试次的开始和结束。这些消息必须包含关键字“TRIALID”或“TRIAL_RESULT”，但也可以包含额外信息。在上面的示例脚本中，我们将试次参数（例如，text, textColor 和 congruency）放在 TRIALID 消息中。对于 TRIAL_RESULT 消息，它包含了反应准确性变量（ACC）。如果你计划使用数据查看器以外的工具分析数据，这些额外信息会很有用。

```
# 发送“TRIALID”消息以标记试次开始
tk.sendMessage(f"TRIALID {text} {text_color} {congruency}")
# 发送“TRIAL_RESULT”消息以标记试次结束
tk.sendMessage(f"TRIAL_RESULT {ACC}")
```

PsychoPy中的示例脚本 131

## 记录状态消息

如前一章所述，在主机PC上显示一些关于当前试次的信息会很有帮助，这样实验者可以轻松监控任务进度，并确保参与者积极参与任务。在上面的示例脚本中，状态消息显示了呈现的单词及其颜色，例如，在主机PC屏幕右下角显示“word: blue, color: red”。

```
# record_status_message：在主机PC上显示一些信息
msg = f"record_status_message 'Congruency-{congruency}'"
tk.sendCommand(msg)
```

## 背景图形：IMGLOAD 消息

上面的示例脚本在屏幕上显示刺激，然后截屏并将其保存到硬盘。将屏幕截图保存到文件需要一点时间，可能会影响 IMGLOAD 消息的时序。可以通过在 IMGLOAD 消息开头添加一个时间偏移量（以毫秒为单位）来避免这个潜在问题。在此示例中，IMGLOAD 消息的时间偏移量是当前时间（通过 *core.getTime()* 获取）与图像出现在屏幕上的时间（*tar_onset*）之间的差值。

```
msg_offset = int((core.getTime() - tar_onset) * 1000)
# 发送 IMGLOAD 消息，让数据查看器知道要加载哪个截图
scn_shot = '../' + screenshot
tk.sendMessage(f'{msg_offset} !V IMGLOAD FILL {scn_shot}')
```

包含截屏代码是为了说明我们可以在 IMGLOAD 消息中包含“时间偏移量”。由于脚本只会生成四个独特的截图（例如，“cond_red_red.jpg”），你可以使用 if 语句检查当前试次的截图是否已存在于“screenshots”文件夹中。如果存在，则跳过截屏代码以消除消息的时间偏移量。

## 试次变量消息

对于这个Stroop任务，我们将每个试次的参数存储在一个列表中。有两个目标词（“red”和“blue”），每个词都可能是红色或蓝色，因此总共有四种可能的组合。列表中指定的四个项目对应于呈现的单词、单词颜色和正确的键盘反应（左箭头键或右箭头键）。列表中还包含一个额外变量（congruency），用于标记当前实验试次所属的条件（即一致或不一致）。

```
# 在列表中指定所有可能的实验试次；各列分别为
# 'text', 'text_color', 'correct_answer' 和 "congruency"
my_trials = [
    ['red',   'red',  'left',  'cong'],
    ['red',   'blue', 'right', 'incg'],
    ['blue',  'blue', 'right', 'cong'],
    ['blue',  'red',  'left',  'incg']
    ]
```

每个试次的参数，连同反应数据（例如，反应时间和准确性），都保存在EDF数据文件中，以便进行离线数据分析。上面的示例脚本包含几个试次变量消息。当EDF数据文件加载到数据查看器中时，这些变量将出现在试次变量管理器中。EyeLink主机PC可以处理大致同时到达的多条消息；然而，如果你有很多消息要发送，建议每三到四条消息调用一次 *pylink.pumpDelay()* 以给追踪器一个短暂的休息（几毫秒）。

```
# 将试次变量发送到EDF数据文件中记录
tk.sendMessage(f"!V TRIAL_VAR word {text}")
tk.sendMessage(f"!V TRIAL_VAR color {text_color}")
tk.sendMessage(f"!V TRIAL_VAR congruency {congruency}")
pylink.pumpDelay(2) # 给追踪器一个短暂休息
tk.sendMessage(f"!V TRIAL_VAR key_pressed {key_pressed}")
tk.sendMessage(f"!V TRIAL_VAR RT {round(RT * 1000)}")
tk.sendMessage(f"!V TRIAL_VAR ACC {ACC}")
```

## 标记关键试次事件的消息

为了在数据查看器中正确分析和可视化眼动数据，除了上述数据查看器集成消息外，拥有标记关键试次事件发生的消息也很重要。没有这些消息，就无法判断在记录过程中何时发生了什么事件。在实际操作中，这些消息（例如，“stim_onset”，“key_resp”）允许你定义对你的分析方案至关重要的时间窗口（即数据查看器术语中的“兴趣期”）。

```
# 发送一条消息以标记视觉刺激的开始
tk.sendMessage("stim_onset")
```



在上面的示例脚本中，当视觉刺激出现在屏幕上时，我们向追踪器发送了一条消息。当参与者发出键盘响应时，我们使用以下消息记录此事件。

```python
# Send a message mark the key response
tk.sendMessage(f"Key_resp {key_pressed}")
```

## 视频

PsychoPy 3 对视频播放的支持有所改进。为了正确分析在观看视频期间记录的眼动，最好在 Data Viewer 中播放视频，以便在需要时可以定义动态兴趣区域。此处提供的视频示例展示了如何在 PsychoPy 脚本中嵌入 Data Viewer 集成消息。

```python
#!/usr/bin/env python3
#
# Filename: video_task.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# Play video and record eye movements in Psychopy

import pylink
import os
import random
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy
from psychopy.constants import FINISHED

# Screen resolution
SCN_W, SCN_H = (1280, 800)

# STEP 1: Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Step 2: Open an EDF data file on the Host
tk.openDataFile('video.edf')
# Add preamble text (file header)
tk.sendCommand("add_file_preamble_text 'Movie playback demo'")

# Step 3: Set up tracking parameters
#
# put the tracker in idle mode before we change its parameters
tk.setOfflineMode()

# Sample rate, 250, 500, 1000, or 2000 (depending on the tracker models,
# not all sample rate options are supported)
tk.sendCommand('sample_rate 500')

# Pass screen resolution  to the tracker
tk.sendCommand(f"screen_pixel_coords = 0 0 {SCN_W-1} {SCN_H-1}")

# Send a DISPLAY_COORDS message so Data Viewer knows the correct screen size
tk.sendMessage(f"DISPLAY_COORDS = 0 0 {SCN_W-1} {SCN_H-1}")

# Choose a calibration type, H3, HV3, HV5, HV13 (HV = horizontal/vertical)
tk.sendCommand("calibration_type = HV9")

# Step 4: # open a window for graphics and calibration
#
# Create a monitor object to store monitor information
customMon = monitors.Monitor('demoMon', width=35, distance=65)

# Open a PsychoPy window
win = visual.Window((SCN_W, SCN_H), fullscr=False,
                   monitor=customMon, units='pix')

# Request Pylink to use the PsychoPy window for calibration
graphics = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(graphics)

# Step 5: Calibrate the tracker, and run through all the trials
calib_prompt = "Press ENTER to calibrate the tracker"
calib_msg = visual.TextStim(win, text=calib_prompt, color='white', )
calib_msg.draw()
win.flip()

# Calibrate the tracker
tk.doTrackerSetup()

# Step 6: Run through a couple of trials
# put the videos we would like to play in a list
trials = [
    ['t1', 'driving.mov'],
    ['t2', 'driving.mov']
    ]

# Here, we define a helper function to group the code executed on each trial
def run_trial(pars):
    """ pars corresponds to a row in the trial list"""
    # Retrieve parameters from the trial list
    trial_num, movie_file = pars

    # Load the video to display
    mov = visual.MovieStim3(win, filename=movie_file, size=(960, 540))

    # Take the tracker offline
    tk.setOfflineMode()

    # Send the standard "TRIALID" message to mark the start of a trial
    tk.sendMessage(f"TRIALID {trial_num} {movie_file}")

    # Record_status_message : show some info on the Host PC
    msg = f"record_status_message 'Movie File: {movie_file}'"
    tk.sendCommand(msg)

    # Drift check/correction, params, x, y, draw_target, allow_setup
    tk.doDriftCorrect(int(SCN_W/2.0), int(SCN_H/2.0), 1, 1)

    # Put the tracker in idle mode before we start recording
    tk.setOfflineMode()

    # Start recording
    # params: file_sample, file_event, link_sampe, link_event (1-yes, 0-no)
    tk.startRecording(1, 1, 1, 1)

    # Wait for 100 ms to cache some samples
    pylink.msecDelay(100)

    # The size of the video
    mo_width, mo_height = mov.size

    # play the video till the end
    frame_n = 0
    prev_frame_timestamp = mov.getCurrentFrameTime()
    while mov.status is not FINISHED:
        # draw a movie frame and flip the video buffer
        mov.draw()
        win.flip()

        # if a new frame is drawn, check frame timestamp and
        # send a VFRAME message
        current_frame_timestamp = mov.getCurrentFrameTime()
        if current_frame_timestamp != prev_frame_timestamp:
            frame_n += 1
            # send a message to mark the onset of each video frame
            tk.sendMessage(f'Video_Frame: {frame_n}')

            # VFRAME message: "!V VFRAME frame_num movie_pos_x,
            # movie_pos_y, path_to_movie_file"
            x = int(SCN_W/2.0 - mo_width/2.0)
            y = int(SCN_H/2.0 - mo_height/2.0)
            path_to_movie = '../' + movie_file
            msg = f"!V VFRAME {frame_n} {x} {y} {path_to_movie}"
            tk.sendMessage(msg)
            prev_frame_timestamp = current_frame_timestamp

    # Send a message to mark the end of the video
    tk.sendMessage("Video_terminates")

    # Clear the subject display
    win.color = (0, 0, 0)
    win.flip()

    # Stop recording
    tk.stopRecording()

    # Send a 'TRIAL_RESULT' message to mark the end of trial
    tk.sendMessage('TRIAL_RESULT')

# Run a block of 2 trials, in random order
test_list = trials[:]
random.shuffle(test_list)
for trial in test_list:
    run_trial(trial)

# Step 7: Close the EDF data file and put the tracker in idle mode
tk.setOfflineMode()  # put the tracker in Offline
pylink.pumpDelay(100)  # wait for 100 ms
tk.closeDataFile()

# Step 8: Download EDF file to a local folder ('edfData')
msg = 'Downloading EDF file from the EyeLink Host PC ...'
edfTransfer = visual.TextStim(win, text=msg, color='white')
edfTransfer.draw()
win.flip()

if not os.path.exists('edfData'):
    os.mkdir('edfData')
tk.receiveDataFile('video.edf', 'edfData/video_demo.edf')

# Step 9: Close the connection to tracker, close graphics
tk.close()
win.close()
core.quit()
```

这个脚本与 Stroop 示例非常相似。唯一值得一提的代码行是与视频播放相关的部分。首先，我们加载视频片段以创建一个 *visual.MovieStim3()* 对象；然后，我们在 *while* 循环中反复调用 *draw()* 方法并翻转视频缓冲区，以在屏幕上显示视频帧。

```python
# Load the video to display
mov = visual.MovieStim3(win, filename=movie_file, size=(960, 540))

while mov.status is not FINISHED:
    # draw a movie frame and flip the video buffer
    mov.draw()
    win.flip()
```

为了让 Data Viewer 正确播放视频，需要将适当的消息写入 EDF 文件，以便 Data Viewer 知道何时加载每个视频帧。消息以“!V VFRAME”命令开头，后跟当前帧编号、视频左上角的 x 和 y 像素坐标以及视频文件的路径（相对于存储 EDF 数据文件的文件夹）。

```
!V VFRAME frame_num movie_pos_x movie_pos_y path_to_file
```

我们可以使用 *getCurrentFrameTime()* 函数来检索相对于视频文件开始的当前帧时间。在视频播放开始之前，*getCurrentFrameTime()* 函数将返回一个负的时间戳。脚本将此负时间戳存储在一个名为 *prev_frame_timestamp* 的变量中。在 while 循环中，我们检查当前帧时间是否与 *prev_frame_timestamp* 变量不同；如果我们知道屏幕上出现了一个新帧，我们发送一条标准消息来标记该帧的开始。然后，我们记录一条单独的 VFRAME 消息，以便 Data Viewer 可以在播放期间使用它来绘制视频帧。当然，在 while 循环的末尾，我们需要将当前帧时间分配给 *prev_frame_timestamp* 变量，以便在下一次迭代中使用它来检查屏幕上是否出现了新帧。

```python
# play the video till the end
frame_n = 0
prev_frame_timestamp = mov.getCurrentFrameTime()
while mov.status is not FINISHED:
    # draw a movie frame and flip the video buffer
    mov.draw()
    win.flip()

    # if a new frame is drawn, check frame timestamp and
    # send a VFRAME message
```



当前帧时间戳 = mov.getCurrentFrameTime()
if current_frame_timestamp != prev_frame_timestamp:
    frame_n += 1
    # 发送一条消息来标记每个视频帧的开始
    tk.sendMessage(f'Video_Frame: {frame_n}')
    # VFRAME 消息: "!V VFRAME frame_num movie_pos_x,
    # movie_pos_y, path_to_movie_file"
    x = int(SCN_W/2 - mo_width/2)
    y = int(SCN_H/2 - mo_height/2)
    path_to_movie = '../' + movie_file
    msg = f"!V VFRAME {frame_n} {x} {y} {path_to_movie}"
    tk.sendMessage(msg)
    prev_frame_timestamp = current_frame_timestamp
```

## 平滑追踪任务

平滑追踪任务在临床研究中经常被使用。在该任务中，参与者需要跟随一个按特定模式移动的视觉目标。在下面的示例脚本中，视觉目标遵循一个预定义的圆形运动模式。与眼动追踪相关的代码与之前的示例脚本基本相同。我们将详细讨论这个特定追踪任务的代码行。

```python
#!/usr/bin/env python3
#
# Filename: pursuit_task.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A simple smooth pursuit task implemented in PsychoPy

import pylink
import os
import random
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy
from math import sin, pi

# Monitor resolution
SCN_W, SCN_H = (1280, 800)

# Step 1: Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Step 2: Open an EDF data file on the Host
tk.openDataFile('pursuit.edf')
# Add preamble text (file header)
tk.sendCommand("add_file_preamble_text 'Smooth pursuit demo'")

# Step 3: Setup Host parameters
# put the tracker in idle mode before we change its parameters
tk.setOfflineMode()
pylink.msecDelay(50)

# Sample rate, 250, 500, 1000, or 2000 (depending on the tracker models,
# not all sample rate options are supported)
tk.sendCommand('sample_rate 500')

# Pass screen resolution  to the tracker
tk.sendCommand(f"screen_pixel_coords = 0 0 {SCN_W-1} {SCN_H-1}")

# Send a DISPLAY_COORDS message so Data Viewer knows the correct screen size
tk.sendMessage(f"DISPLAY_COORDS = 0 0 {SCN_W-1} {SCN_H-1}")

# Choose a calibration type, H3, HV3, HV5, HV13 (HV = horizontal/vertical)
tk.sendCommand("calibration_type = HV9")

# Step 4: # open a window for graphics and calibration
#
# Create a monitor object to store monitor information
customMon = monitors.Monitor('demoMon', width=35, distance=65)

# Open a PsychoPy window
win = visual.Window((SCN_W, SCN_H), fullscr=True,
                   monitor=customMon, units='pix')

# Request Pylink to use the PsychoPy window for calibration
graphics = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(graphics)

# Step 5: prepare the pursuit target, the clock and the movement parameters
target = visual.GratingStim(win, tex=None, mask='circle', size=25)
pursuitClock = core.Clock()

# Parameters for the Sinusoidal movement pattern
# [amp_x, amp_y, phase_x, phase_y, freq_x, freq_y]
mov_pars = [
    [300, 300, pi*3/2, 0, 1/8.0, 1/8.0],
    [300, 300, pi/2, 0, 1/8.0, 1/8.0]
    ]

# Step 6: Provide instructions and calibrate the tracker
calib_prompt = 'Press Enter twice to calibrate the tracker'
calib_msg   = visual.TextStim(win, text=calib_prompt, color='white',
                               units='pix')
calib_msg.draw()
win.flip()

# Calibrate the tracker
tk.doTrackerSetup()

# Step 7: Run through a couple of trials
# define a function to group the code that will executed on each trial
def run_trial(trial_duration, movement_pars):
    """ Run a smooth pursuit trial
    
    trial_duration: the duration of the pursuit movement
    movement_pars: [amp_x, amp_y, phase_x, phase_y, freq_x, freq_y]
    The following equation defines a sinusoidal movement pattern
    y(t) = amplitude * sin(2 * pi * frequency * t + phase)
    for circular or elliptic movements, the phase in x and y directions
    should be pi/2 (direction matters)."""
    
    # Parse the movement pattern parameters
    amp_x, amp_y, phase_x, phase_y, freq_x, freq_y = movement_pars
    
    # Take the tracker offline
    tk.setOfflineMode()
    
    # Send the standard "TRIALID" message to mark the start of a trial
    tk.sendMessage("TRIALID")
    
    # Record_status_message : show some info on the Host PC
    tk.sendCommand("record_status_message 'Pursuit demo'")
    
    # Drift check/correction, params, x, y, draw_target, allow_setup
    tar_x = amp_x*sin(phase_x)
    tar_y = amp_y*sin(phase_y)
    target.pos = (tar_x, tar_y)
    target.draw()
    win.flip()
    
    tk.doDriftCorrect(int(tar_x + SCN_W/2.0), int(SCN_H/2.0 - tar_y), 0,1)
    # Put the tracker in idle mode before we start recording
    tk.setOfflineMode()
    
    # Start recording
    # params: file_sample, file_event, link_sampe, link_event (1-yes, 0-no)
    tk.startRecording(1, 1, 1, 1)

    # Wait for 100 ms to cache some samples
    pylink.msecDelay(100)

    # Send a message to mark movement onset
    frame = 0
    while True:
        target.pos = (tar_x, tar_y)
        target.draw()
        win.flip()
        flip_time = core.getTime()
        frame += 1
        if frame == 1:
            tk.sendMessage('Movement_onset')
            move_start = core.getTime()
        else:
            _x = int(tar_x + SCN_W/2.0)
            _y = int(SCN_H/2.0 - tar_y)
            tar_msg = f'!V TARGET_POS target {_x}, {_y} l 0'
            tk.sendMessage(tar_msg)

        time_elapsed = flip_time - move_start

        # update the target position
        tar_x = amp_x * sin(2 * pi * freq_x * time_elapsed + phase_x)
        tar_y = amp_y * sin(2 * pi * freq_y * time_elapsed + phase_y)

        # break if the time elapsed exceeds the trial duration
        if time_elapsed > trial_duration:
            break

    # clear the window
    win.color = (0, 0, 0)
    win.flip()

    # Stop recording
    tk.stopRecording()

    # Send trial variables to record in the EDF data file
    tk.sendMessage(f"!V TRIAL_VAR amp_x {amp_x:.2f}")
    tk.sendMessage(f"!V TRIAL_VAR amp_y {amp_y:.2f}")
    tk.sendMessage(f"!V TRIAL_VAR phase_x {phase_x:.2f}")
    pylink.pumpDelay(2)  # give the tracker a break
    tk.sendMessage(f"!V TRIAL_VAR phase_y {phase_y:.2f}")
    tk.sendMessage(f"!V TRIAL_VAR freq_x {freq_x:.2f}")
    tk.sendMessage(f"!V TRIAL_VAR freq_y {freq_y:.2f}")
    tk.sendMessage(f"!V TRIAL_VAR duration {trial_duration:.2f}")

    # Send a 'TRIAL_RESULT' message to mark the end of trial
    tk.sendMessage('TRIAL_RESULT')

# Run a block of 2 trials, in random order
test_list = mov_pars[:]
random.shuffle(test_list)
for trial in test_list:
    run_trial(8.0, trial)
# Step 8: Close the EDF data file and put the tracker in idle mode
tk.setOfflineMode()  # put the tracker in Offline
pylink.pumpDelay(100)  # wait for 100 ms
tk.closeDataFile()
# Step 9: Download EDF file to a local folder ('edfData')
msg = 'Downloading EDF file from the EyeLink Host PC ...'
edf = visual.TextStim(win, text=msg, color='white')
edf.draw()
win.flip()

if not os.path.exists('edfData'):
    os.mkdir('edfData')
tk.receiveDataFile('pursuit.edf', 'edfData/pursuit_demo.edf')

# Step 10: Close the connection to tracker, close graphics
tk.close()
win.close()
core.quit()
```

研究人员在实现平滑追踪任务时，经常使用正弦运动模式。视觉目标的x、y位置遵循以下方程。

```
    tar_x = amplitude_x * sin(2 * pi * freq_x * time_elapsed + phase_x)
    tar_y = amplitude_y * sin(2 * pi * freq_y * time_elapsed + phase_y)
```

在这些方程中，*amplitude_\** 参数决定了正弦波的振幅。例如，如果水平方向的振幅为300像素，假设屏幕中心为0，则目标将在–300到+300像素的范围内移动。*frequency_\** 参数指定了正弦波的频率——

数值表示每秒发生的振荡（周期）次数。*t*参数指定从运动开始后经过的时间。*phase_*参数决定运动的起始相位，即从何处开始运动。例如，在水平方向上，如果起始相位为0 [sin(0) = 0]，运动从中心开始（在*t* = 0时）；如果起始相位为pi/2 [sin(pi/2) = 1]，则从右侧开始；如果起始相位为pi*3/2 [sin(pi*3/2) = -1]，则从左侧开始。

通过调整这些参数，我们可以灵活地配置目标运动模式、速度和幅度。对于垂直运动，将水平方向的振幅设为0（*amplitude_x* = 0）；对于水平运动，将垂直方向的振幅设为0（*amplitude_y* = 0）。对于圆形或椭圆形运动，水平和垂直方向的起始相位应相差pi/2。如果垂直方向的起始相位比水平方向大pi/2，运动将是顺时针的；如果垂直方向的起始相位比水平方向大pi/2，运动将是逆时针的。水平和垂直方向之间的其他起始相位差将产生复杂的李萨如轨迹。

我们需要发送以下消息来将目标位置记录到EDF数据文件中。请注意，PsychoPy使用的屏幕坐标原点(0, 0)是屏幕中心。我们需要转换目标位置，使其以屏幕左上角为(0, 0)，这是Data Viewer假定的原点。借助*while*循环，每次屏幕重绘时都会向跟踪器发送TARGET_POS消息。

```
_x = int(tar_x + SCN_W/2.0)
_y = int(SCN_H/2.0 - tar_y)
tar_msg = f'!V TARGET_POS target {_x}, {_y} 1 0'
tk.sendMessage(tar_msg)
```
本章讨论了需要记录到EDF数据文件中的各种消息，以便在Data Viewer软件中进行分析和可视化。我们将在第8章讨论分析和可视化眼动数据的其他方法。但如前所述，Data Viewer对于各种眼动分析任务来说是一个非常方便的工具。我建议您记录本章讨论的消息，即使您不打算使用Data Viewer进行分析和可视化。这些消息是成熟数据记录协议的一部分，在使用MATLAB、Python或任何其他编程语言或工具分析数据时可能非常有用。

# 第6章
记录期间访问注视数据

![](img/f9083d36bb917eabf5d445c531cdf2f6_149_0.png)

## 内容

- 采样点和事件
- 访问采样数据
    - 访问采样点的命令
    - PsychoPy中的示例：注视跟随窗口
- 访问眼动事件
    - 访问事件的命令
    - PsychoPy中的示例：注视触发

第4章和第5章讨论的眼动应用仅涉及“被动记录”。我们在参与者执行任务时记录眼动，但在任务期间不以任何方式使用眼动数据。然而，在许多研究场景中，有必要访问实时注视数据以驱动刺激的呈现。例如，在移动窗口任务中，观察者可以查看当前注视位置周围的小屏幕区域。在扫视适应任务中，目标在扫视开始后立即移动。本章将重点讨论记录期间眼动数据的检索。

## 采样点和事件

在记录期间，可以从EyeLink主机PC获取两种类型的数据——采样点和事件。关于这两种数据的详细讨论将在第8章中进行。目前，只需知道采样点是“原始”眼动数据，包含x、y注视位置和瞳孔大小。它们每1或2毫秒提供一次，具体取决于采样率。事件是从采样数据中检测到的注视、扫视和眨眼。

将采样数据解析为注视和扫视可能是一个复杂的话题，不同的研究领域有不同的惯例和方法。EyeLink跟踪器使用的算法基于速度，并在记录期间由主机PC软件应用。如果眼动速度或加速度超过预设阈值，则检测到扫视；当速度和加速度都降至阈值以下时，同一扫视结束。新注视的开始紧随前一个扫视的结束；扫视的开始紧随前一个注视的结束（见图6.1）。您可以在EyeLink用户手册中找到有关扫视解析算法的更多细节。

EyeLink跟踪器的高采样率允许在记录期间识别眼动事件，跟踪器可以通过链接提供这些事件。采样数据可以以接近实时的方式访问（见图6.2），延迟在一到两个采样点范围内（取决于采样率和滤波器设置）。另一方面，眼动事件需要一些时间来识别，无法以实时方式访问。例如，为了检测扫视开始，算法包含一个短暂的验证期，以确保速度或加速度确实超过阈值。因此，事件数据通常会延迟约20-40毫秒通过链接传输，具体取决于跟踪器配置。

EyeLink跟踪器允许灵活控制眼动数据。当您调用`startRecording()`时，必须指定四个参数，让跟踪器知道是否应将采样点和事件数据保存到文件并通过链接提供。

```
<file_samples> -- 1，将采样点写入EDF；0，禁用采样点记录
<file_events> -- 1，将事件写入EDF；0，禁用事件记录
<link_samples> -- 1，通过链接发送采样点；0，禁用链接采样点
<link_events> -- 1，通过链接发送事件；0，禁用链接事件
```

![](img/f9083d36bb917eabf5d445c531cdf2f6_150_0.png)

![](img/f9083d36bb917eabf5d445c531cdf2f6_151_0.png)

图6.2 EyeLink主机PC的屏幕截图，显示实时注视数据用于驱动注视光标。眼动数据也可以通过以太网链接从另一台设备访问

以下命令将跟踪器设置为在EDF数据文件中同时记录事件和采样点，并通过链接提供事件和采样点。将<link_samples>和<link_events>参数切换为0将禁用记录期间通过链接访问采样点和事件。

```
tk.startRecording(1, 1, 1, 1)
```

## 访问采样数据

一旦我们开始记录并确保眼动数据将通过链接可用，我们就可以使用各种命令在测试期间检索采样点或事件。在注视跟随任务中，采样点的检索很有用，例如，McConkie和Rayner（1975）的经典移动窗口任务（综述见Rayner，2014）。在边界跨越任务中，我们也需要快速在线检索注视采样点，当注视跨越屏幕上的不可见边界时，我们操纵刺激。

## 访问采样点的命令

我们使用*getNewestSample()*函数来检索最新的采样点。此函数将返回最新的*sample*，其中包含许多我们可以提取的属性。例如，以下代码片段确定最新的采样点来自左眼、右眼还是双眼，并返回分辨率数据（即，在当前注视位置，1度视角对应多少像素）以及采样点的时间戳。

```
smp = tk.getNewestSample() # 检索最新的采样点
is_left = smp.isLeftSample() # 左眼采样点
is_right = smp.isRightSample() # 右眼采样点
is_bino = smp.isBinocular() # 双眼记录开启
res = smp.getPPD() # 当前注视位置1度对应多少像素
time_stamp = smp.getTime() # 跟踪器上的时间戳
```

要获取当前注视位置，我们调用*getLeftEye()*或*getRightEye()*分别获取左右眼的实际*SampleData*。在以下代码片段中，如果右眼数据可用，我们从右眼数据流中检索注视位置；否则，我们从左眼数据流中提取数据。

```
# 轮询最新的采样点
dt = smp.getNewestSample()
if smp is not None:
    # 获取注视、HREF、原始瞳孔大小数据
    if smp.isRightSample():
        gaze = smp.getRightEye().getGaze()
        href = smp.getRightEye().getHREF()
        raw = smp.getRightEye().getRawPupil()
        pupil = smp.getRightEye().getPupilSize()
    elif smp.isLeftSample():
        gaze = smp.getLeftEye().getGaze()
        href = smp.getLeftEye().getHREF()
        raw = smp.getLeftEye().getRawPupil()
        pupil = smp.getLeftEye().getPupilSize()
```



除了注视位置（以屏幕像素坐标表示）外，样本还可能包含HREF或RAW数据，这取决于追踪器的配置。HREF是头部参考数据，即相对于头部的眼睛旋转；在研究眼睛实际运动的生理学研究中，它可能很有帮助。RAW数据来自相机传感器的原始数据；在研究人员希望使用自己的校准程序校准追踪器的研究中很有用。例如，可以调整信号增益和偏移量，将RAW信号范围映射到已知的屏幕区域。HREF数据可以通过 `getHREF()` 检索，RAW数据可以通过 `getRawPupil()` 检索，瞳孔大小数据可以通过 `getPupilSize()` 检索。

下面是一个简短的脚本，演示如何检索各种类型的样本数据，包括注视、HREF、RAW和瞳孔大小数据。

```python
#!/usr/bin/env python3
#
# Filename: sample_retrieval.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A short script illustrating online retrieval of sample data

import pylink


# Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Open an EDF data file on the Host PC
tk.openDataFile('smp_test.edf')

# Put the tracker in offline mode before we change tracking parameters
tk.setOfflineMode()

# Set sample rate to 1000 Hz
tk.sendCommand('sample_rate 1000')

# Make gaze, HREF, and raw (PUPIL) data available over the link
sample_flag = 'LEFT,RIGHT,GAZE,GAZERES,PUPIL,HREF,AREA,STATUS,INPUT'
tk.sendCommand(f'link_sample_data = {sample_flag}')

# Open an SDL window for calibration
pylink.openGraphics()

# Set up the camera and calibrate the tracker
tk.doTrackerSetup()

# Put tracker in idle/offline mode before we start recording
tk.setOfflineMode()

# Start recording
error = tk.startRecording(1, 1, 1, 1)

# Wait for a moment
pylink.msecDelay(100)

# Open a plain text file to store the retrieved sample data
text_file = open('sample_data.csv', 'w')

# Current tracker time
t_start = tk.trackerTime()
smp_time = -1
while True:
    # Break after 5 seconds have elapsed
    if tk.trackerTime() - t_start > 5000:
        break

    # Poll the latest samples
    smp = tk.getNewestSample()
    if smp is not None:
        # Grab gaze, HREF, raw, & pupil size data
        if smp.isRightSample():
            gaze = smp.getRightEye().getGaze()
            href = smp.getRightEye().getHREF()
            raw = smp.getRightEye().getRawPupil()
            pupil = smp.getRightEye().getPupilSize()
        elif smp.isLeftSample():
            gaze = smp.getLeftEye().getGaze()
            href = smp.getLeftEye().getHREF()
            raw = smp.getLeftEye().getRawPupil()
            pupil = smp.getLeftEye().getPupilSize()

        timestamp = smp.getTime()

        # Save gaze, HREF, raw, & pupil data to the plain text
        # file, if the sample is new
        if timestamp > smp_time:
            smp_data = map(str, [timestamp, gaze, href, raw, pupil])
            text_file.write('\t'.join(smp_data) + '\n')
            smp_time = timestamp

# Stop recording
tk.stopRecording()

# Close the plain text file
text_file.close()
# Put the tracker to the offline mode
tk.setOfflineMode()
# Close the EDF data file on the Host
tk.closeDataFile()

# Download the EDF data file from Host
tk.receiveDataFile('smp_test.edf', 'smp_test.edf')

# Close the link to the tracker
tk.close()

# Close the window
pylink.closeGraphics()
```

在脚本中，我们首先连接到追踪器，打开校准窗口，校准追踪器，然后关闭校准窗口。接着，我们向追踪器发送两条命令，以确保追踪器以1000 Hz的频率运行，并且最重要的是，使HREF和原始PUPIL数据可通过链路获取。第二条命令 (`link_sample_data`) 控制在录制过程中可以通过链路访问哪些类型的样本数据。这里无需深入探讨细节；有关可包含在此命令中的样本数据标志（例如，`GAZE`、`HREF`、`PUPIL`）的更多信息，请参阅EyeLink用户手册。

```python
# Set sample rate to 1000 Hz
tk.sendCommand('sample_rate 1000')

# Make gaze, HREF, and raw (PUPIL) data available over the link
sample_flag = 'LEFT,RIGHT,GAZE,GAZERES,PUPIL,HREF,AREA,STATUS,INPUT'
tk.sendCommand(f'link_sample_data = {sample_flag}')
```

为了演示，我们打开一个纯文本文件来存储录制期间访问的样本数据。请注意，在进入 *while* 循环之前，我们调用 `trackerTime()` 来获取EyeLink主机PC上的当前时间；在 *while* 循环中，我们反复调用此函数来检查是否已过去5秒。如果是，我们跳出循环。

```python
# Open a plain text file to store the retrieved sample data
text_file = open('sample_data.csv', 'w')

# Current tracker time
t_start = tk.trackerTime()

while True:
    # Break after 5 seconds have elapsed
    if tk.trackerTime() - t_start > 5000:
        break
```

样本和事件数据的时间戳都根据EyeLink主机PC上的时钟记录。`trackerTime()` 返回的时间与EDF文件中记录的时间相同。您可以通过将 `trackerTime()` 返回的时间作为消息发送给追踪器来验证这一点。

回到脚本，使用一个 *while* 循环来不断检查是否有新样本可用。判断样本是否为新的一种方法是将其时间戳与上一个样本进行比较。如果样本是新的，我们将其保存到文本文件中。

```python
# Save gaze, HREF, raw, & pupil data to the plain text
# file, if the sample is new
if timestamp > smp_time:
    smp_data = map(str, [timestamp, gaze, href, raw, pupil])
    text_file.write('\t'.join(smp_data) + '\n')
    smp_time = timestamp
```

在此示例中，我们仅为了演示而将样本记录到纯文本文件中。在实际实验中，以这种方式记录样本是不合理的，因为它会产生相当大的开销，并且数据已经存储在EDF文件中。请参阅下面输出文本文件的摘录。各列依次为样本时间戳、注视位置、HREF x/y、原始数据和瞳孔大小（以任意单位表示的面积或直径）。

```
3577909.0 (872.0999755859375, 392.70001220703125) (1631.0, 7100.0) (-1924.0, -3891.0) 366.0
3577910.0 (872.2000122070312, 393.3999938964844) (1632.0, 7093.0) (-1924.0, -3889.0) 365.0
3577911.0 (872.2999877929688, 393.79998779296875) (1632.0, 7090.0) (-1924.0, -3888.0) 365.0
3577912.0 (872.2000122070312, 397.20001220703125) (1631.0, 7060.0) (-1924.0, -3876.0) 365.0
3577913.0 (872.0999755859375, 397.29998779296875) (1630.0, 7059.0) (-1925.0, -3875.0) 365.0
3577914.0 (870.7000122070312, 397.3999938964844) (1619.0, 7059.0) (-1930.0, -3875.0) 362.0
3577915.0 (870.7000122070312, 397.3999938964844) (1619.0, 7058.0) (-1930.0, -3875.0) 362.0
```

## PsychoPy中的一个示例：注视随窗口

以下示例脚本实现了一个简单的注视随窗口任务，利用了PsychoPy的 *Aperture* 功能。我们使用一个 *aperture* 来揭示以当前注视位置为中心的矩形区域（见图6.3）。

![](img/f9083d36bb917eabf5d445c531cdf2f6_157_0.png)

**图6.3** 在PsychoPy中实现的一个简单注视随窗口任务

```python
#!/usr/bin/env python3
#
# Filename: gaze_contingent_window.py
# Author: Zhiguo Wang
# Date: 2/6/2021
#
# Description:
# A gaze-contingent window task implemented in PsychoPy

import pylink
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy

# Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Open an EDF data file
tk.openDataFile('psychopy.edf')

# Put the tracker in offline mode before we change tracking parameters
tk.setOfflineMode()

# Make all types of sample data available over the link
sample_flags = 'LEFT,RIGHT,GAZE,GAZERES,PUPIL,HREF,AREA,STATUS,INPUT'
tk.sendCommand(f'link_sample_data = {sample_flags}')

# Screen resolution
SCN_W, SCN_H = (1280, 800)

# Open a PsychoPy window with the "allowStencil" option
win = visual.Window((SCN_W, SCN_H), fullscr=False,
                    units='pix', allowStencil=True)

# Pass the display pixel coordinates (left, top, right, bottom) to the tracker
coords = f"screen_pixel_coords = 0 0 {SCN_W - 1} {SCN_H - 1}"
tk.sendCommand(coords)

# Request Pylink to use the custom EyeLinkCoreGraphicsPsychoPy library
# to draw calibration graphics (target, camera image, etc.)
genv = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(genv)

# Calibrate the tracker
calib_msg = visual.TextStim(win, text='Press ENTER to calibrate')
calib_msg.draw()
```



win.flip()
tk.doTrackerSetup()

# 设置一个孔径并将其用作与注视点同步的窗口
gaze_window = visual.Aperture(win, shape='square', size=200)
gaze_window.enabled = **True**

# 加载一张背景图像以填满屏幕
img = visual.ImageStim(win, image='woods.jpg', size=(SCN_W, SCN_H))

# 在开始记录前，将追踪器置于离线模式
tk.setOfflineMode()

# 开始记录
tk.startRecording(1, 1, 1, 1)

# 缓存一些样本
pylink.msecDelay(100)

# 显示图像，直到按下任意键
gaze_pos = (-32768, -32768)
while not event.getKeys():
    # 检查是否有新样本
    smp = tk.getNewestSample()
    if smp is not None:
        if smp.isRightSample():
            gaze_x, gaze_y = smp.getRightEye().getGaze()
        elif smp.isLeftSample():
            gaze_x, gaze_y = smp.getLeftEye().getGaze()

        # 绘制背景图像
        img.draw()

        # 使用当前的注视位置更新窗口
        gaze_window.pos = (gaze_x - SCN_W/2.0, SCN_H/2.0 - gaze_y)
        win.flip()

# 停止记录
tk.stopRecording()
# 将追踪器置于离线模式
tk.setOfflineMode()
# 在主机上关闭EDF数据文件
tk.closeDataFile()

# 从主机下载EDF数据文件
tk.receiveDataFile('psychopy.edf', 'psychopy.edf')

# 关闭与追踪器的连接
tk.close()

# 关闭图形窗口
win.close()
core.quit()
```

与在线样本检索相关的代码与前面的示例非常相似。这里唯一的新内容是，我们使用检索到的注视数据来更新孔径的位置。请注意，对于检索到的注视数据的坐标，其原点是屏幕的左上角。由于PsychoPy中使用的屏幕坐标系原点是屏幕中心，因此需要进行一些转换。

```
# 显示图像，直到按下任意键
gaze_pos = (-32768, -32768)
while not event.getKeys():
    # 检查是否有新样本
    smp = tk.getNewestSample()
    if smp is not None:
        if smp.isRightSample():
            gaze_x, gaze_y = smp.getRightEye().getGaze()
        elif smp.isLeftSample():
            gaze_x, gaze_y = smp.getLeftEye().getGaze()

    # 绘制背景图像
    img.draw()

    # 使用当前的注视位置更新窗口
    gaze_window.pos = (gaze_x - SCN_W/2.0, SCN_H/2.0 - gaze_y)
    win.flip()
```

## 访问眼动事件

如前所述，主机PC在记录过程中会在线解析样本数据以检测眼动事件，例如扫视、注视和眨眼的开始与结束。根据追踪器的设置，事件和样本数据都可以保存在EDF数据文件中，并在测试期间通过链接提供。可以将EDF数据文件转换为纯文本文件（参见第8章）以检查追踪器解析的各种眼动事件。在下面显示的示例数据行中，我们看到两对事件：SSACC（扫视开始）和ESACC（扫视结束），以及SFIX（注视开始）和EFIX（注视结束）。事件标签后的字母“L”（或“R”）表示数据来自左眼或右眼。请注意，对于“开始”事件，时间戳是唯一记录的数据。对于“结束”事件，则提供了摘要数据，例如，在EFIX事件的情况下，包括注视持续时间（2368毫秒）、注视期间样本的平均x和y注视位置（755, 447）以及注视期间的平均瞳孔大小（5161）。

```
SSACC L 659818
ESACC L 659818 659962 148 749.0 413.0 752.0 437.0 0.35 571
SFIX L 659966
EFIX L 659966 662330 2368 755.0 447.0 5161
```

眼动事件在许多研究场景中都很有用。例如，扫视结束事件可用于确定顺/反扫视任务中的反应准确性，然后有条件地进行后续试验。在线的注视事件可用于监测参与者在显示关键刺激之前是否注视了屏幕的正确区域，或者开发眼动输入应用程序，根据参与者在屏幕上的注视位置和时长生成按键或鼠标点击事件。

### 访问事件的命令

Pylink库使用预定义的常量来表示可以在线检索的眼动事件类型。例如，如果你在Python shell中输入“pylink.STARTBLINK”（不带引号）（导入Pylink后），shell将返回相应的常量“3”。所有眼动事件的Pylink常量列在表6.1中。请注意，样本数据被视为一种特殊类型的“事件”——SAMPLE_TYPE，由常量（200）表示。

```
>>> import pylink
>>> pylink.STARTBLINK
3
```

当谈论眼动事件时，人们通常指的是注视和扫视。然而，正如你从表6.1中看到的，这些并不是你在记录期间可以检索到的唯一类型的事件。例如，主机PC也会标记眨眼的开始和结束。当主机PC无法再推导出有效的X、Y注视位置时，眨眼的开始被标记。眨眼事件被“包裹”在（眨眼）扫视中，即事件序列是SSACC、SBLINK、EBLINK、ESACC。这样做的原因是，当眼睑在瞳孔上方下降时，从相机的角度看，瞳孔中心在快速变化（随着眼睑下降并遮挡上半部分而向下移动）。追踪器会看到眼球的快速向下“运动”，并报告一个扫视开始事件。当眼睑重新打开时，追踪器看到瞳孔中心迅速稳定下来。感知到的“运动”速度低于速度阈值，从而检测到扫视结束事件。

在上一节中，我们演示了如何在最新样本到达时读取它，使用*getNewestSample()*。EyeLink API还允许用户按数据到达的相同顺序访问缓冲在队列中的数据（样本和事件）。缓冲有助于防止脚本未能立即读取到达的数据时发生数据丢失；但是，如果队列包含大量数据，从队列访问数据会引入延迟，或者如果队列未及时清空，可能会导致数据丢失。要访问队列中的事件数据，我们首先调用*getNextData()*检查是否有事件；此命令将返回一个代表事件的代码（见表6.1）。如果此命令返回0，则队列中没有数据（样本或事件）；否则，我们调用*getFloatData()*从队列中获取数据。应尽可能频繁地调用*getNextData()*和*getFloatData()*函数对来清空队列（例如，在*while*循环内），这样我们检索到的事件就是最新的事件。

如前所述，在测试期间访问眼动事件并非实时。当眼动事件（例如，STARTSACC和ENDFIX）可通过链接获得时，它可能已经发生了大约20-40毫秒。下面的简短脚本展示了如何检查事件检索延迟。我们在一个*while*循环中连续检查注视和扫视的开始和结束事件。如果检测到事件，我们记录一条包含事件时间戳（基于主机PC时钟）的消息。此消息将带有一个时间戳。通过比较此消息时间戳和事件时间戳，我们可以确定事件发生和它通过链接可用之间的延迟。

**表6.1 各种眼动事件的Pylink常量**

| 变量 | 常量 | 描述 |
| :--- | :---: | :--- |
| STARTBLINK | 3 | 眨眼开始（瞳孔消失） |
| ENDBLINK | 4 | 眨眼结束（瞳孔重现） |
| STARTSACC | 5 | 扫视开始 |
| ENDSACC | 6 | 扫视结束 |
| STARTFIX | 7 | 注视开始 |
| ENDFIX | 8 | 注视结束 |
| FIXUPDATE | 9 | 在注视期间更新注视摘要数据 |
| MESSAGEEVENT | 24 | 追踪器收到的消息 |
| BUTTONEVENT | 25 | 按钮按下 |
| INPUTEVENT | 28 | 主机并行端口引脚状态的变化 |
| SAMPLE_TYPE | 200 | 样本数据 |

```python
#!/usr/bin/env python3
#
# 文件名：event_retrieval.py
# 作者：Wang Zhiguo
# 日期：2021年5月26日
#
# 描述：
# 一个演示眼动事件在线检索的简短脚本

import pylink

# 连接到追踪器
tk = pylink.EyeLink('100.1.1.1')

# 在主机PC上打开一个EDF数据文件
tk.openDataFile('ev_test.edf')

# 在更改追踪参数之前，将追踪器置于离线模式
tk.setOfflineMode()

# 将采样率设置为1000 Hz
tk.sendCommand('sample_rate 1000')

# 使所有类型的事件数据都可通过链接获得
event_figs = 'LEFT,RIGHT,FIXATION,FIXUPDATE,SACCADE,BLINK,BUTTON,INPUT'
tk.sendCommand(f'link_event_filter = {event_figs}')

# 打开一个SDL窗口用于校准
pylink.openGraphics()

# 设置相机并校准追踪器
tk.doTrackerSetup()

# 在开始记录前，将追踪器置于空闲/离线模式
tk.setOfflineMode()
```



# 记录开始
tk.startRecording(1, 1, 1, 1)

# 等待block start事件到达，如果没有事件或样本可用则发出警告
block_start = tk.waitForBlockStart(100, 1, 1)
if block_start == 0:
    print("ERROR: No link data received!")

# 检查眼睛可用性；0-左眼，1-右眼，2-双眼
# 如果在双眼追踪模式下，读取右眼数据
eye_to_read = tk.eyeAvailable()
if eye_to_read == 2:
    eye_to_read = 1

# 获取当前追踪器时间
t_start = tk.trackerTime()
while True:
    # 超过5秒后中断
    if tk.trackerTime() - t_start > 5000:
        break

    # 从缓冲区中检索最旧的事件
    dt = tk.getNextData()
    if dt in [pylink.STARTSACC, pylink.ENDSACC,
              pylink.STARTFIX, pylink.ENDFIX]:
        ev = tk.getFloatData()
        # 仅查找右眼事件；0-左眼，1-右眼
        if ev.getEye() == eye_to_read:
            # 当通过链路接收到事件时，向追踪器发送一条消息；在消息中包含时间戳以检查链路延迟
            if dt == pylink.STARTSACC:
                tk.sendMessage(f'STARTSACC {ev.getTime()}')
            if dt == pylink.ENDSACC:
                tk.sendMessage(f'ENDSACC {ev.getTime()}')
            if dt == pylink.STARTFIX:
                tk.sendMessage(f'STARTFIX {ev.getTime()}')
            if dt == pylink.ENDFIX:
                tk.sendMessage(f'ENDFIX {ev.getTime()}')

# 停止记录
tk.stopRecording()

# 关闭主机上的EDF数据文件
tk.closeDataFile()

# 从主机下载EDF数据文件
tk.receiveDataFile('ev_test.edf', 'ev_test.edf')

# 关闭与追踪器的链接
tk.close()

# 关闭窗口
pylink.closeGraphics()

与样本数据一样，我们发送一个命令（*link_event_filter*）来控制在录制期间通过链路可以访问哪些类型的事件数据。有关此命令中可以包含的事件数据标志（例如，FIXATION, SACCADE, BLINK）的更多信息，请参阅EyeLink用户手册。

```
# 使所有类型的事件数据都可通过链路访问
event_flgs = 'LEFT,RIGHT,FIXATION,FIXUPDATE,SACCADE,BLINK,BUTTON,INPUT'
tk.sendCommand(f'link_event_filter = {event_flgs}')
```

一个特殊的“block start”事件在录制开始后通过链路传递。此事件包含有关录制期间将可用数据的信息，我们使用*waitForBlockStart()*在链路队列中查找此事件。传递给此函数的三个参数指定等待block start事件的时间长度以及录制期间是否可用样本、事件或两种类型的数据。如果没有数据可通过链路访问，此函数返回0。

```
# 等待block start事件到达，如果没有事件或样本可用则发出警告
block_start = tk.waitForBlockStart(100, 1, 1)
if block_start == 0:
    print("ERROR: No link data received!")
```

一旦接收到block start事件，我们就可以使用*eyeAvailable()*来检查数据是否来自左眼、右眼或双眼。我们需要这个信息来确保我们检索的事件数据来自我们感兴趣的眼睛（例如，在双眼追踪期间）。

```
# 检查眼睛可用性；0-左眼，1-右眼，2-双眼
# 如果在双眼追踪模式下，读取右眼数据
eye_to_read = tk.eyeAvailable()
if eye_to_read == 2:
    eye_to_read = 1
```

在脚本末尾，我们使用`receiveDataFile()`从主机PC下载EDF数据文件。然后，我们使用SR Research提供的EDF转换器将EDF数据文件转换为纯文本文件（详见第8章）。为了简单起见，我们配置EDF转换器仅提取眼睛事件和消息，忽略样本。

在下面的文件摘录中，第一行数据以关键字“EFIX”开头，表示一次注视的结束。该数据行还包含有关同一注视的一些摘要信息，即开始时间、结束时间、持续时间、平均注视位置和平均瞳孔大小。这次注视在5725698毫秒结束，随后在5725699毫秒出现一个扫视开始事件（“SSACC”）。第三行数据包含由我们运行在显示PC上的脚本写入的消息。它以关键字“MSG”开头，时间戳为5725717毫秒。此消息是在我们的脚本通过链路接收到EFIX事件时记录的。该EFIX事件发生在5725698毫秒；它与第一行数据中摘要的注视是同一个。因此，检索EFIX事件的链路延迟为5725717 - 5725698 = 19毫秒。使用上述脚本，在我的测试环境中，扫视开始事件（SSACC）的平均链路延迟约为18毫秒。扫视结束事件（ESACC）的链路延迟约为35毫秒，注视开始事件（SFIX）的链路延迟约为34毫秒。这些延迟限制了事件数据在注视相关任务中的实用性。如果你希望注视相关任务尽快发生，请使用样本数据而不是事件数据。

```
EFIX R 5725568 5725698 131 560.5 294.0 335
SSACC R 5725699
MSG 5725717 ENDFIX 5725698.0
MSG 5725717 STARTSACC 5725699.0
ESACC R 5725699 5725753 55 556.1 291.1 122.6 129.5 13.10 451
SFIX R 5725754
MSG 5725788 ENDSACC 5725753.0
MSG 5725788 STARTFIX 5725754.0
```

您可能想要从眼睛事件中检索更多信息，而不仅仅是其时间戳。下面的代码片段展示了如何从ESACC事件中检索开始和结束时间、幅度、峰值速度以及开始和结束位置。

```
# 当前追踪器时间
t_start = tk.trackerTime()
while True:
    # 超过5秒后中断
    if tk.trackerTime() - t_start > 5000:
        break

    # 从缓冲区中检索最旧的事件
    dt = tk.getNextData()
    if dt == pylink.ENDSACC:
        ev = tk.getFloatData()
        # 仅查找右眼事件；0-左眼，1-右眼
        if ev.getEye() == eye_to_read:
            print('ENDSACC Event: \n',
                  'Amplitude', ev.getAmplitude(), '\n',
                  'Angle', ev.getAngle(), '\n',
                  'AverageVelocity', ev.getAverageVelocity(), '\n',
                  'PeakVelocity', ev.getPeakVelocity(), '\n',
                  'StartTime', ev.getStartTime(), '\n',
                  'StartGaze', ev.getStartGaze(), '\n',
                  'StartHREF', ev.getStartHREF(), '\n',
                  'StartPPD', ev.getStartPPD(), '\n',
                  'StartVelocity', ev.getStartVelocity(), '\n',
                  'EndTime', ev.getEndTime(), '\n',
                  'EndGaze', ev.getEndGaze(), '\n',
                  'EndHREF', ev.getEndHREF(), '\n',
                  'EndPPD', ev.getEndPPD(), '\n',
                  'EndVelocity', ev.getEndVelocity(), '\n',
                  'Eye', ev.getEye(), '\n',
                  'Time', ev.getTime(), '\n',
                  'Type', ev.getType(), '\n')
```

上述代码片段的输出如下所列。扫视幅度和各种速度度量以视觉角度度为单位报告。*getStartPPD()*和*getEndPPD()*函数返回在扫视事件开始和结束时，屏幕上有多少像素对应1度视觉角度的估计值。这些度量都需要正确的屏幕配置，该配置要么存储在主机PC上，要么在实验脚本中指定（见第4章）。

可用于从眼睛事件中检索信息的Pylink命令在表6.2中进行了总结。为清晰起见，我们根据其功能对这些命令进行了分组：

```
ENDSACC Event:
    Amplitude (4.537407467464733, 0.5766124065721234)
    Angle -7.242339197477229
    AverageVelocity 102.0999984741211
    PeakVelocity 175.3000030517578
    StartTime 52627.0
    StartGaze (417.79998779296875, 1739.0999755859375)
    StartHREF (-1450.0, -2441.0)
    StartPPD (48.0, 49.70000076293945)
    StartVelocity 5.800000190734863
    EndTime 52671.0
    EndGaze (633.0999755859375, 1767.699951171875)
    EndHREF (-236.0, -2669.0)
    EndPPD (48.5, 49.20032176294065)
    EndVelocity 37.599998474121094
    Eye 1
    Time 52671.0
    Type 6
```

1.  所有事件均可使用的命令。在此组命令中，*getTime()*返回事件发生的时间点（基于主机PC时钟），*getEye()*返回被追踪的眼睛（0-左眼，1-右眼，2-双眼），*getType()*返回事件类型（即表6.1中列出的常量），*getStatus()*返回与事件相关的错误或警告（如果有的话）。
2.  这些命令返回事件的开始和结束时间。
3.  这些命令返回以GAZE坐标表示的眼睛位置数据。
4.  这些命令返回以HREF坐标表示的眼睛位置数据。
5.  这些命令返回分辨率数据（PPD，每度像素数），即屏幕上有多少像素对应1度视觉角度。
6.  这些命令返回速度数据。
7.  这些命令返回瞳孔大小数据。
8.  仅适用于ENDSACC事件的命令；它们返回扫视幅度和方向。

值得一提的是，注视更新（FIXUPDATE）事件报告与注视结束事件（ENDFIX）相同的数据集，但以预设间隔（默认为50毫秒）在注视开始后报告。这样，就有可能在注视结束之前访问正在进行的注视状态（例如，平均注视位置）。此特性在HCI应用中非常有用，例如使用视线控制鼠标光标。



## 访问眼事件

表 6.2 用于检索事件数据的 Pylink 命令。此处我们用“X”标记每个眼事件可用的属性

| 序号 | Pylink 命令 | STARTSACC | ENDSACC | STARTFIX | ENDFIX | STARTBLINK | ENDBLINK | FIXUPDATE |
|---|---|---|---|---|---|---|---|---|
| 1 | getTime() | X | X | X | X | X | X | X |
| | getEye() | X | X | X | X | X | X | X |
| | getType() | X | X | X | X | X | X | X |
| | getStatus() | X | X | X | X | X | X | X |
| 2 | getStartTime() | X | X | X | X | | | X |
| | getEndTime() | X | X | X | X | | | X |
| 3 | getStartGaze() | X | X | X | X | | | X |
| | getEndGaze() | | X | X | X | | | X |
| | getAverageGaze() | | X | X | X | | | X |
| 4 | getStartHREF() | X | X | X | X | | | X |
| | getEndHREF() | | X | X | X | | | X |
| | getAverageHREF() | | X | X | X | | | X |
| 5 | getStartPPD() | X | X | X | X | | | X |
| | getEndPPD() | | X | X | X | | | X |
| 6 | getStartVelocity() | X | X | X | X | | | X |
| | getEndVelocity() | | X | X | X | | | X |
| | getAverageVelocity() | | X | X | X | | | X |
| | getPeakVelocity() | | X | | X | | | X |
| 7 | getStartPupilSize() | | X | X | X | | | X |
| | getEndPupilSize() | | X | X | X | | | X |
| | getAveragePupilSize() | | X | X | X | | | X |
| 8 | getAmplitude() | | X | | X | | | X |
| | getAngle() | | X | | X | | | X |

## PsychoPy 中的一个示例：注视触发器

虽然链路延迟限制了眼事件数据在快速注视相关变化中的实用性，但在线解析的眼事件在许多研究场景中仍然非常有用。例如，ENDSACC 事件可用于在视觉引导扫视任务中，就在任务内部计算扫视反应时间。换句话说，眼动数据无需在单独的步骤中进行分析；脚本本身就可以计算扫视潜伏期这一关键指标。另一方面，FIXUPDATE 事件可用于设置“注视触发器”，使得只有当参与者注视屏幕某一特定位置达到一定时间时，任务才会进入下一步（参见下面的示例脚本）。

```python
#!/usr/bin/env python3
#
# Filename: gaze_trigger.py
# Author: Zhiguo Wang
# Date: 5/26/2021
#
# Description:
# A gaze trigger implemented in PsychoPy

import pylink
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy
from math import hypot

# Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Open an EDF data file on the Host PC
tk.openDataFile('psychopy.edf')

# Put the tracker in offline mode before we change tracking parameters
tk.setOfflineMode()

# Make all types of eye events available over the link, especially the
# FIXUPDATE event, which reports the current status of a fixation at
# predefined intervals (default = 50 ms)
event_flags = 'LEFT,RIGHT,FIXATION,FIXUPDATE,SACCADE,BLINK,BUTTON,INPUT'
tk.sendCommand(f'link_event_filter = {event_flags}')

# Screen resolution
SCN_W, SCN_H = (1280, 800)

# Open a PsychoPy window
win = visual.Window((SCN_W, SCN_H), fullscr=False, units='pix')

# Pass the display pixel coordinates (left, top, right, bottom) to the tracker
coords = f"screen_pixel_coords = 0 0 {SCN_W - 1} {SCN_H - 1}"
tk.sendCommand(coords)

# Request Pylink to use the custom EyeLinkCoreGraphicsPsychoPy library
# to draw calibration graphics (target, camera image, etc.)
genv = EyeLinkCoreGraphicsPsychoPy(tk, win)
pylink.openGraphicsEx(genv)

# Calibrate the tracker
calib_msg = visual.TextStim(win, text='Press ENTER twice to calibrate')
calib_msg.draw()
win.flip()
tk.doTrackerSetup()

# Run 3 trials in a for-loop
# in each trial, first show a fixation dot, wait for the participant
# to gaze at the fixation dot, then present an image for 2 secs
for i in range(3):
    # Prepare the fixation dot in memory
    fix = visual.GratingStim(win, tex='None', mask='circle', size=30.0)

    # Load the image
    img = visual.ImageStim(win, image='woods.jpg', size=(SCN_W, SCN_H))

    # Put tracker in Offline mode before we start recording
    tk.setOfflineMode()

    # Start recording
    tk.startRecording(1, 1, 1, 1)

    # Wait for the block start event to arrive, give a warning
    # if no event or sample is available
    block_start = tk.waitForBlockStart(100, 1, 1)
    if block_start == 0:
        print("ERROR: No link data received!")

    # Check eye availability; 0-left, 1-right, 2-binocular
    # read data from the right eye if tracking in binocular mode
    eye_to_read = tk.eyeAvailable()
    if eye_to_read == 2:
        eye_to_read = 1

    # Show the fixation dot
    fix.draw()
    win.flip()

    # Gaze trigger
    # wait for gaze on the fixation dot (for a minimum of 300 ms)
    fix_dot_x, fix_dot_y = (SCN_W/2.0, SCN_H/2.0)
    triggered = False
    fixation_start_time = -32768
    while not triggered:
        # Check if any new events are available
        dt = tk.getNextData()
        if dt == pylink.FIXUPDATE:
            ev = tk.getFloatData()
            if ev.getEye() == eye_to_read:
                # 1 deg = ? pixels in the current fixation
                ppd_x, ppd_y = ev.getEndPPD()

                # Get the gaze error
                gaze_x, gaze_y = ev.getAverageGaze()
                gaze_error = hypot((gaze_x - fix_dot_x)/ppd_x,
                                   (gaze_y - fix_dot_y)/ppd_y)

                if gaze_error < 1.5:
                    # Update fixation_start_time, following the first
                    # FIXUPDATE event
                    if fixation_start_time < 0:
                        fixation_start_time = ev.getStartTime()
                    else:
                        # Break if the gaze is on the fixation dot
                        # for > 300 ms
                        if (ev.getEndTime() - fixation_start_time) >= 300:
                            triggered = True
                else:
                    fixation_start_time = -32768

    # Show the image for 2 secs
    img.draw()
    win.flip()
    core.wait(2.0)

    # Clear the screen
    win.color = (0, 0, 0)
    win.flip()
    core.wait(0.5)

    # Stop recording
    tk.stopRecording()

# Close the EDF data file on the Host
tk.closeDataFile()

# Download the EDF data file from Host
tk.receiveDataFile('psychopy.edf', 'psychopy.edf')

# Close the link to the tracker
tk.close()

# Close the graphics
win.close()
core.quit()
```

此脚本与上一节介绍的注视相关窗口任务类似。这里值得一提的是 FIXUPDATE 事件的使用。这种特殊的眼事件允许用户在注视结束之前访问当前正在进行的注视信息。在注视开始后，追踪器通过在链路上提供新的 FIXUPDATE 事件，以预定义的时间间隔（默认为 50 ms）报告关于当前注视的信息。FIXUPDATE 事件返回的数据集与 FIXEND 事件相同。在示例脚本中，我们使用 *getAverageGaze()* 命令来检索注视更新间隔期间的平均注视位置。然后我们利用可通过 FIXUPDATE 事件访问的分辨率数据，检查平均注视位置是否接近注视点。如果注视点在 < 1.5 度范围内持续超过 300 毫秒，我们就跳出 while 循环。

```python
# 1 deg = ? pixels in the current fixation
ppd_x, ppd_y = ev.getEndPPD()

# Get the gaze error
gaze_x, gaze_y = ev.getAverageGaze()
gaze_error = hypot((gaze_x - fix_dot_x)/ppd_x,
                   (gaze_y - fix_dot_y)/ppd_y)
if gaze_error < 1.5:
    # Update fixation_start_time, following the first
    # FIXUPDATE event
    if fixation_start_time < 0:
        fixation_start_time = ev.getStartTime()
    else:
        # Break if the gaze is on the fixation dot
        # for > 300 ms
        if (ev.getEndTime() - fixation_start_time) >= 300:
            triggered = True
else:
    fixation_start_time = -32768
```

简要回顾一下，EyeLink 追踪器每秒最多对眼睛成像 2000 次，并且每次眼睛成像都会被分析以估算眼睛（或注视）位置。除了原始眼睛位置数据（样本）外，追踪器在记录期间还能检测并记录眼事件。本章说明了如何在记录过程中通过以太网链路访问样本和事件数据。在接下来的章节中，我们将涵盖关于 Pylink 库的更高级主题（第 7 章），并讨论 Python 中的数据分析和可视化（第 8 章）。



# 第 7 章
Pylink 的高级用法

![](img/f9083d36bb917eabf5d445c531cdf2f6_175_0.png)

## 目录

- 绘制到主机 PC
    - 在主机上绘制简单图形
    - bitmapBackdrop() 函数
    - imageBackdrop() 函数
- 通过主机 PC 发送 TTL 信号
- 校准与自定义核心图形

第 4、5、6 章讨论了 Pylink 的常用功能，它是 EyeLink API 的 Python 封装。在本章中，我们将讨论三个高级主题：(a) 如何向主机 PC 发送绘图命令或图像，以便在录制期间显示背景；(b) 如何使用主机 PC 的并行端口将 TTL 信号转发给第三方设备；以及 (c) 如何自定义用于追踪器校准的图形例程。第一个主题在许多研究场景中都很有用；然而，除非您正在开发高级眼动追踪应用，否则第二和第三个主题可以安全跳过。

## 绘制到主机 PC

在数据录制期间，在主机 PC 屏幕上显示一些背景图形会很有帮助。然后我们可以实时检查注视数据，以检测追踪问题（例如，在阅读任务中，注视点总是高于或低于文本行），并监控被试的任务表现。Pylink 库提供了三种可能的解决方案，我们将依次讨论。

### 在主机上绘制简单图形

第一种解决方案是向主机 PC 发送“绘图”命令。这些绘图命令将在录制模式下，在主机 PC 屏幕上绘制简单图形，如矩形或注视十字。主机 PC 支持的绘图命令在主机 PC 上 /elcl/exe 文件夹中的 COMMANDS.INI 文件中有文档说明。例如，`clear_screen` 命令将清除主机屏幕，而 `draw_line` 命令将绘制一条线。主机 PC 支持有限数量的颜色。主机 PC 上可用的颜色及其对应的颜色代码列于表 7.1。以下绘图命令将清除主机 PC 屏幕并用黑色（颜色代码 0）填充。

```python
tk = pylink.EyeLink()
tk.sendCommand('clear_screen 0')
```

主机 PC 支持的绘图命令也可作为 Pylink 函数使用。因此，调用 Pylink 函数 `clearScreen(0)` 也会清除主机显示屏并用黑色填充。有关主机绘图命令及其对应的 Pylink 封装函数列表，请参见表 7.2。

```python
tk.clearScreen(0)
```

当您想在屏幕上标记少量关键位置时，绘图命令非常有用，例如，在反向眼跳任务中正确和错误的眼跳目标位置，或平滑追踪目标的轨迹和限制。

| 颜色代码 | 颜色名称 | 颜色代码 | 颜色名称 | 颜色代码 | 颜色名称 | 颜色代码 | 颜色名称 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 黑色 | 4 | 红色 | 8 | 深灰色 | 12 | 浅红色 |
| 1 | 蓝色 | 5 | 品红色 | 9 | 浅蓝色 | 13 | 亮品红色 |
| 2 | 绿色 | 6 | 棕色 | 10 | 浅绿色 | 14 | 黄色 |
| 3 | 青色 | 7 | 浅灰色 | 11 | 浅青色 | 15 | 亮白色 |

表 7.1：主机 PC 上可用的颜色。

| Pylink 封装函数 | 主机支持的命令 |
| :--- | :--- |
| echo() | echo \<text\> |
| drawText() | draw_text \<x1\> \<y1\> \<color\> \<text\> |
| drawLine() | draw_line \<x1\> \<y1\> \<x2\> \<y2\> \<color\> |
| drawFilledBox() | draw_filled_box \<x1\> \<y1\> \<x2\> \<y2\> \<color\> |
| drawCross() | draw_cross \<x\> \<y\> \<color\> |
| drawBox() | draw_box \<x1\> \<y1\> \<x2\> \<y2\> \<color\> |
| clearScreen() | clear_screen \<color\> |

表 7.2：主机绘图命令及其对应的 Pylink 封装函数。

### bitmapBackdrop() 函数

`bitmapBackdrop()` 函数向主机 PC 发送图像作为背景。所有版本的 EyeLink 主机 PC 都支持此命令。但是，此函数可能较慢，不推荐用于对时序要求严格的任务（例如，事件相关的 fMRI 任务）。使用此函数时，应在试次开始时、数据录制开始前调用。为了完整性，下面将讨论此函数的参数。新手用户可以跳过细节，直接使用本节末尾提供的示例代码。

```
bitmapBackdrop(<iwidth>, <iheight>, <pixels>, <crop_x>, <crop_y>, <crop_width>, <crop_height>, <host_x>, <host_y>, <xfer_option>)
```

`<iwidth>` 和 `<iheight>` 参数指定图像的宽度和高度。`<pixels>` 参数是格式化为二维数组的原始图像像素（稍后解释）。如果您需要在主机屏幕上显示图像的一部分而不是整个图像，则 `<crop_*>` 参数很有用。`<host_x>` 和 `<host_y>` 参数控制图像在主机上的位置。`<xfer_options>` 参数决定了图像在主机上的外观；默认值是 `BX_MAXCONTRAST`，即它会最大化对比度以获得最清晰的图像。

`<pixel>` 参数需要一个包含原始图像像素的二维数组。每行图像的像素放在一个列表中，例如 [pix_1, pix_2, .... pix_n]；构成图像的行放在另一个列表中，例如 [line_1, line_2, ..., line_n]。每个图像像素表示为一个 RGB 值的元组，即 (R, G, B)，或一个指定 alpha 通道和 RGB 值的十六进制值，即 0xAARRGGBB。例如，您可以按照以下格式，使用 RGB 值的 `<pixel>` 列表构建一个 6 x 6 像素的棋盘格（见图 7.1）。

```python
# 以带有 RGB 元组的 <pixel> 格式构建图像
white_rgb = (255, 255, 255)
black_rgb = (0, 0, 0)
pixels_rgb = [
    [black_rgb, black_rgb, black_rgb, white_rgb, white_rgb, white_rgb],
    [black_rgb, black_rgb, black_rgb, white_rgb, white_rgb, white_rgb],
    [black_rgb, black_rgb, black_rgb, white_rgb, white_rgb, white_rgb],
    [white_rgb, white_rgb, white_rgb, black_rgb, black_rgb, black_rgb],
    [white_rgb, white_rgb, white_rgb, black_rgb, black_rgb, black_rgb],
    [white_rgb, white_rgb, white_rgb, black_rgb, black_rgb, black_rgb],
]
```

![](img/f9083d36bb917eabf5d445c531cdf2f6_178_0.png)

![](img/f9083d36bb917eabf5d445c531cdf2f6_178_1.png)

![](img/f9083d36bb917eabf5d445c531cdf2f6_178_2.png)

图 7.1：一个 6 × 6 像素的图像。`bitmapBackdrop()` 函数支持的 `<pixel>` 格式需要一个包含此图像所有像素的二维列表。

使用十六进制值的相同 `<pixel>` 列表将为您提供相同的棋盘格。

```python
# 以带有十六进制值 alpha-R-G-B 的 <pixel> 格式构建图像
white_hex = 0x00FFFFFF
black_hex = 0x0
pixels_hex = [
    [black_hex, black_hex, black_hex, white_hex, white_hex, white_hex],
    [black_hex, black_hex, black_hex, white_hex, white_hex, white_hex],
    [black_hex, black_hex, black_hex, white_hex, white_hex, white_hex],
    [white_hex, white_hex, white_hex, black_hex, black_hex, black_hex],
    [white_hex, white_hex, white_hex, black_hex, black_hex, black_hex],
    [white_hex, white_hex, white_hex, black_hex, black_hex, black_hex],
]
```

没有 Pylink 函数可以将图像转换为 `bitmapBackdrop()` 函数支持的 `<pixel>` 格式。但是，使用 Python 图像库 (PIL)，这种转换只需几行代码。

在下面的示例代码中，我们使用 Python 图像库 (PIL) 的 Image 模块打开图像，获取宽度和高度，然后通过调用 `load()` 方法创建一个名为“pixels”的像素访问对象。然后，我们使用列表推导式技巧（见第 1 章）将图像像素重新格式化为二维数组。接着，我们调用 `bitmapBackdrop()` 命令在主机 PC 屏幕上显示图像（图 7.2）。

```python
#!/usr/bin/env python3
#
# 文件名: bitmap_backdrop.py
# 作者: Zhiguo Wang
# 日期: 4/27/2021
#
# 描述:
# 将图像传输到主机以用作背景

import pylink
from PIL import Image

# 连接到追踪器
tk = pylink.EyeLink('100.1.1.1')

# 将显示尺寸（左、上、右、下）传递给追踪器
tk.sendCommand('screen_pixel_coords = 0 0 1023 767')

# 在传输图像之前将追踪器置于离线模式
tk.setOfflineMode()

# 将图像转换为 bitmapBackdrop() 命令支持的 <pixel> 格式
im = Image.open('quebec.jpeg')  # 使用 PIL 打开图像
w, h = im.size  # 获取图像的宽度和高度
pixels = im.load()  # 访问像素数据
# 重新格式化像素
pixels_img = [[pixels[i, j] for i in range(w)] for j in range(h)]

# 将图像传输到主机 PC 屏幕
tk.sendCommand('clear_screen 0')
tk.sendCommand('echo PIXELs_FROM_IMAGE')
tk.bitmapBackdrop(w, h, pixels_img, 0, 0, w, h,
                  50, 50, pylink.BX_MAXCONTRAST)

# 在主机 PC 上显示图像 3 秒
pylink.msecDelay(3000)

# 清除主机屏幕
tk.sendCommand('clear_screen 0')

# 关闭连接
tk.close()
```

使用上述列表推导技巧将图像转换为`<pixel>`格式，在一台性能尚可的机器上大约需要30毫秒。在我的配置中，对于1920 x 1080像素的图像，执行*bitmapBackdrop()*函数本身大约需要300–400毫秒；对于800 x 600像素的图像，则大约需要85毫秒。如前所述，这种时间开销可能对某些实验任务造成问题，你应该始终在数据记录开始前调用*bitmapBackdrop()*函数。

## **imageBackdrop()函数**

最新版本的EyeLink开发者工具包引入了一个新函数，用于将图像发送到主机PC用作背景，即*imageBackdrop()*。

```
imageBackdrop(<image_file>, <crop_x>, <crop_y>, <crop_width>, <crop_height>, <host_x>, <host_y>, <xfer_option>)
```

*imageBackdrop()*命令的一个优势是它不需要任何图像格式转换。该命令的第一个参数是图像文件。其余参数与*bitmapBackdrop()*命令相同，但除了

## 通过主机PC发送TTL

TTL代表晶体管-晶体管逻辑，这是一种包含两个晶体管的逻辑单元，确保输出要么为低电平（<0.8 V），要么为高电平（>2.4 V）。输出（高和低）被转换为数字信号1和0，从而实现系统（例如，PC和打印机）之间的数据传输。如今，TTL一词通常指信号本身。计算机通过并行端口发送TTL，该端口通常有25个引脚（有时称为D-Sub25或DB25）。引脚分为四种类型：数据、状态、控制和接地（见图7.3）。数据、状态和控制引脚被称为寄存器，它们在计算机内存中有地址（数据寄存器通常为0x378，状态寄存器通常为0x379，控制寄存器通常为0x37A）。通过写入一个“字节”（例如10000000），我们可以将八个数据引脚的输出更改为低电平或高电平，从而将0（0x0）到255（0xFF）之间的值发送到另一个设备。

眼动与脑电图记录的共同定位允许研究人员进行基于ICA的伪影剔除和事件相关的分析，这些分析与眼动事件时间锁定，例如，注视相关电位（FRPs）。有多种方法可以确保脑电图和眼动数据包含共同的“同步信号”，以便在离线分析时在时间上对齐。如果你的刺激呈现PC有并行端口，你可以使用Y形分线器电缆将相同的TTL信号同时发送到脑电图记录设备和EyeLink主机PC。如果刺激呈现PC没有并行端口，你可以发送一个命令来请求EyeLink主机PC记录并将TTL信号转发到脑电图设备。用于此任务的EyeLink主机命令是“write_ioport”，它被封装在Pylink的`writeIOPort()`函数中。`writeIOPort()`函数接受两个参数：

-   `<ioport>`—要写入的并行端口地址。EyeLink II/1000主机PC上板载并行端口卡的基地址是0x378，EyeLink 1000 Plus主机PC上是0x8。
-   `<data>`—要写入的字节，例如十进制的15或十六进制的0xF。

```python
#!/usr/bin/env python3
#
# Filename: TTL_through_host.py
# Author: Zhiguo Wang
# Date: 4/27/2021
#
# Description:
# Sending TTLs through the EyeLink Host PC
# Here we assume an EyeLink 1000 Plus tracker is being tested, so the
# base address is 0x8. For EyeLink 1000, the base address is 0x378

import pylink

# Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Open and EDF data file on the Host
tk.openDataFile('ttl_test.edf')

# Start recording
tk.startRecording(1, 1, 1, 1)

# Using the Pylink function writeIOPort to send TTLs

# Clear the Data Register
tk.writeIOPort(0x8, 0)
pylink.pumpDelay(100)

for i in range(201, 209):
    # Write a TTL to the Data Register
    tk.writeIOPort(0x8, i)
    # TTL signal duration--20 ms
    pylink.pumpDelay(20)
    # Clear the Data Register
    tk.writeIOPort(0x8, 0)
    # Wait for 1 second before we send the next TTL
    pylink.pumpDelay(1000)

# Using the Host 'write_ioport' command to send TTLs
# The "*" in the command request the Host to log the command in
# the EDF data file

# Clear the Data Register
tk.sendCommand('write_ioport 0x8 0')
pylink.pumpDelay(100)

for j in range(1, 9):
    # Write a TTL to the Data Register
    tk.sendCommand(f'*write_ioport 0x8 {j}')
    # TTL signal duration--20 ms
    pylink.pumpDelay(20)
    # Clear the Data Register
    tk.sendCommand('write_ioport 0x8 0')
    # Wait for 1 second before we send the next TTL
    pylink.pumpDelay(1000)

# Stop recording
tk.stopRecording()

# Close the EDF data file and download it from the Host PC
tk.closeDataFile()
tk.receiveDataFile('ttl_test.edf', 'ttl_test.edf')

# Close the link to the tracker
tk.close()
```

上面的脚本展示了如何通过主机PC使用Pylink的*writeIOPort()*函数或主机命令'*write_ioport*'来发送TTL。后者更受青睐，因为它允许我们将命令记录在EDF数据文件中。

在发送任何TTL之前，我们首先清除数据寄存器。注意，我在'*write_ioport*'主机命令中添加了一个星号。这个额外的标志将请求EyeLink主机记录此命令并将TTL转发到其他设备。EyeLink主机PC记录的数据行示例如下框所示。

```
MSG 264631 !CMD 0 write_ioport 0x8 0
MSG 264641 !CMD 0 write_ioport 0x8 7
MSG 265641 !CMD 0 write_ioport 0x8 0
```

到目前为止讨论的眼动与脑电图共同定位方法都是“仅TTL”解决方案。你也可以通过以太网链路向主机PC发送消息，然后将匹配的TTL发送到脑电图设备。在离线分析中，使用匹配的TTL和消息来共同定位数据。讨论各种共同定位解决方案超出了本书的范围。EYE-EEG工具箱网站（http://www2.hu-berlin.de/eyetracking-eeg/tutorial.html）提供了一个优秀的教程。

## 校准与自定义CoreGraphics

本节将介绍关于EyeLink校准流程的一些技术细节。作为一个高级主题，新手用户完全可以跳过。不过，对于那些希望对校准过程有更多控制的用户来说，它可能很有用，例如，用图片替换默认的校准目标。

**图 7.4** 一个自定义CoreGraphics库也处理相机图像的绘制。

EyeLink主机PC控制校准流程。当在显示PC上运行实验脚本时，会向主机PC发送一个命令来触发校准流程。校准目标在显示PC上的绘制由EyeLink API处理，它监听主机PC以获取下一个校准目标的绘制位置指令。EyeLink API附带了用于在显示PC上绘制校准目标等的图形例程。这些图形例程基于SDL库构建，我们调用*pylink.openGraphics()*命令来调用它们。EyeLink API还允许用户使用SDL以外的库来自定义这些图形例程。为方便起见，我们将这些图形例程称为“CoreGraphics”。在本节中，我将讨论PsychoPy中实现的自定义CoreGraphics库的各种功能。

在深入之前，请注意CoreGraphics库执行的任务不仅仅是绘制校准目标。它还处理相机图像的绘制（见图7.4）以及显示PC端键盘和鼠标输入的注册。通过在显示PC屏幕上获得相机图像，实验者可以轻松判断瞳孔和角膜反射阈值是否合理，以及摄像头是否对准，而无需查看主机PC屏幕。如果主机PC位于单独的控制室，此功能尤其有用。

各种自定义CoreGraphics例程的细节对普通用户来说并不重要。你不需要直接调用这些例程；你只需要请求Pylink使用自定义的CoreGraphics库。要使用Pylink中提供的默认CoreGraphics库，我们调用*pylink.openGraphics()*。要使用自定义的CoreGraphics库，我们改为调用*pylink.openGraphicsEx()*。这里，“Ex”代表“外部”，与“内置”相对。

```python
#!/usr/bin/env python3
#
# Filename: demo.py
# Author: Zhiguo Wang
# Date: 2/4/2021
#
# Description:
# This short script shows how to request Pylink to use the
# EyeLinkCoreGraphicPsychoPy library

import pylink
from psychopy import visual, core, event, monitors
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy

# Connect to the tracker
tk = pylink.EyeLink('100.1.1.1')

# Open a PsychoPy window
SCN_WIDTH, SCN_HEIGHT = (1280, 800)
```

## 校准与自定义 CoreGraphics

在上文的示例脚本中，我们首先导入了 PsychoPy 中实现的 CoreGraphics 库（模块），即 *EyeLinkCoreGraphicsPsychoPy*。我们将在本章稍后简要讨论“类”的概念。目前，只需知道 *EyeLinkCoreGraphicsPsychoPy* 是一个 Python 类，它有助于配置和执行校准程序。

```
from EyeLinkCoreGraphicsPsychoPy import EyeLinkCoreGraphicsPsychoPy
```

我们连接到追踪器（*tk*）并打开一个 PsychoPy 窗口（*win*）。然后，我们调用 *EyeLinkCoreGraphicsPsychoPy()* 并向其传递两个参数——追踪器连接（*tk*）和 PsychoPy 窗口（*win*），以设置自定义图形环境（*genv*）。

```
# Create a custom graphics environment (genv) for calibration
genv = EyeLinkCoreGraphicsPsychoPy(tk, win)
```

接着，我们调用 pylink.openGraphicsEx() 来请求 Pylink 使用这个自定义图形环境（*genv*）。

```
pylink.openGraphicsEx(genv)
```

下面展示了一个在 PsychoPy 中实现的、基本但功能可用的自定义 CoreGraphics 库。EyeLink Developer's Kit 中包含了一个功能更丰富的实现。这里，我将简要讨论在自定义 CoreGraphics 库中需要定义的各个函数的用途。

```
#!/usr/bin/env python3
#
# Filename: EyeLinkCoreGraphicsPsychoPy.py
# Author: Zhiguo Wang
# Date: 2/4/2021
#
# Description:
# An EyeLink coregraphics library (calibration routine)
# for PsychoPy experiments.

import os
import platform
import array
import string
import pylink
from psychopy import visual, event, core
from math import sin, cos, pi
from PIL import Image, ImageDraw
from psychopy.sound import Sound

class EyeLinkCoreGraphicsPsychoPy(pylink.EyeLinkCustomDisplay):
    def __init__(self, tracker, win):
        '''Initialize
        tracker: an EyeLink instance (connection)
        win: the PsychoPy window we use for calibration'''

        pylink.EyeLinkCustomDisplay.__init__(self)

        # background and target color
        self._backgroundColor = win.color
        self._foregroundColor = 'black'

        # window to use for calibration
        self._display = win
        # make the mouse cursor invisible
        self._display.mouseVisible = False

        # display width & height
        self._w, self._h = win.size

        # resolution fix for Mac retina displays
        if 'Darwin' in platform.system():
            sys_cmd = 'system_profiler SPDisplaysDataType | grep Retina'
            is_ret = os.system(sys_cmd)
            if is_ret == 0:
                self._w = int(self._w / 2.0)
                self._h = int(self._h / 2.0)

        # store camera image pixels in an array
        self._imagebuffer = array.array('I')

        # store the color palette for camera image drawing
        self._pal = None

        # initial size of the camera image
        self._size = (384, 320)

        # initial mouse configuration
        self._mouse = event.Mouse(False)
        self.last_mouse_state = -1

        # camera image title
        self._msgHeight = self._size[1]/16.0
        self._title = visual.TextStim(self._display, '',
                                    wrapWidth=self._w,
                                    color=self._foregroundColor)

        # calibration target
        self._targetSize = self._w/64.
        self._tar = visual.Circle(self._display,
                                size=self._targetSize,
                                lineColor=self._foregroundColor,
                                lineWidth=self._targetSize/2)

        # calibration sounds (beeps)
        self._target_beep = Sound('type.wav', stereo=True)
        self._error_beep = Sound('error.wav', stereo=True)
        self._done_beep = Sound('qbeep.wav', stereo=True)

        # a reference to the tracker connection
        self._tracker = tracker

        # for a clearer view we always enlarge the camera image
        self.imgResize = None

    def setup_cal_display(self):
        '''Set up the calibration display'''

        self._display.clearBuffer()

    def clear_cal_display(self):
        '''Clear the calibration display'''

        self._display.color = self._backgroundColor
        self._display.flip()

    def exit_cal_display(self):
        '''Exit the calibration/validation routine'''

        self.clear_cal_display()

    def record_abort_hide(self):
        '''This function is called if aborted'''

        pass

    def erase_cal_target(self):
        '''Erase the target'''

        self.clear_cal_display()

    def draw_cal_target(self, x, y):
        '''Draw the target'''

        self.clear_cal_display()

        # target position
        xVis = (x - self._w/2.0)
        yVis = (self._h/2.0 - y)

        # draw the calibration target
        self._tar.pos = (xVis, yVis)
        self._tar.draw()
        self._display.flip()

    def play_beep(self, beepid):
        ''' Play a sound during calibration/drift-correction.'''

        if beepid in [pylink.CAL_TARG_BEEP, pylink.DC_TARG_BEEP]:
            self._target_beep.play()
        elif beepid in [pylink.CAL_ERR_BEEP, pylink.DC_ERR_BEEP]:
            self._error_beep.play()
        elif beepid in [pylink.CAL_GOOD_BEEP, pylink.DC_GOOD_BEEP]:
            self._done_beep.play()
        core.wait(0.4)

    def getColorFromIndex(self, colorindex):
        '''Retrieve the colors for camera image elements, e.g., crosshair'''

        if colorindex == pylink.CR_HAIR_COLOR:
            return (255, 255, 255)
        elif colorindex == pylink.PUPIL_HAIR_COLOR:
            return (255, 255, 255)
        elif colorindex == pylink.PUPIL_BOX_COLOR:
            return (0, 255, 0)
        elif colorindex == pylink.SEARCH_LIMIT_BOX_COLOR:
            return (255, 0, 0)
        elif colorindex == pylink.MOUSE_CURSOR_COLOR:
            return (255, 0, 0)
        else:
            return (128, 128, 128)

    def draw_line(self, x1, y1, x2, y2, colorindex):
        '''Draw a line'''

        color = self.getColorFromIndex(colorindex)

        # scale the coordinates
        w, h = self._img.im.size
        x1 = int(x1 / 192 * w)
        x2 = int(x2 / 192 * w)
        y1 = int(y1 / 160 * h)
        y2 = int(y2 / 160 * h)

        # draw the line
        if not any([x < 0 for x in [x1, x2, y1, y2]]):
            self._img.line([(x1, y1), (x2, y2)], color)

    def draw_lozenge(self, x, y, width, height, colorindex):
        """ draw a lozenge to show the defined search limits """

        color = self.getColorFromIndex(colorindex)

        # scale the coordinates
        w, h = self._img.im.size
        x = int(x / 192 * w)
        y = int(y / 160 * h)
        width = int(width / 192 * w)
        height = int(height / 160 * h)

        # draw the lozenge
        if width > height:
            rad = int(height / 2.)
            if rad == 0:
                return
            else:
                self._img.line([(x + rad, y), (x + width - rad, y)], color)
                self._img.line([(x + rad, y + height),
                               (x + width - rad, y + height)], color)
                self._img.arc([x, y, x + rad*2, y + rad*2], 90, 270, color)
                self._img.arc([x + width - rad*2, y, x + width, y + height],
                             270, 90, color)
        else:
            rad = int(width / 2.)
            if rad == 0:
                return
            else:
                self._img.line([(x, y + rad), (x, y + height - rad)], color)
                self._img.line([(x + width, y + rad),
                               (x + width, y + height - rad)], color)
                self._img.arc([x, y, x + rad*2, y + rad*2], 180, 360, color)
                self._img.arc([x, y + height-rad*2, x + rad*2, y + height],
                             0, 180, color)

    def get_mouse_state(self):
        """Get the current mouse position and status"""

        w, h = self._display.size
        X, Y = self._mouse.getPos()
```



## 缩放鼠标位置，使光标保持在摄像头图像上

```python
mX = (X + w/2.0)/w*self._size[0]/2.0
mY = (h/2.0 - Y)/h*self._size[1]/2.0
```

state = self._mouse.getPressed()[0]

return ((mX, mY), state)

```python
def get_input_key(self):
    '''此函数被重复调用以检查键盘事件'''

    ky = []
    for keycode, modifier in event.getKeys(modifiers=True):
        k = pylink.JUNK_KEY
        if keycode == 'f1': k = pylink.F1_KEY
        elif keycode == 'f2': k = pylink.F2_KEY
        elif keycode == 'f3': k = pylink.F3_KEY
        elif keycode == 'f4': k = pylink.F4_KEY
        elif keycode == 'f5': k = pylink.F5_KEY
        elif keycode == 'f6': k = pylink.F6_KEY
        elif keycode == 'f7': k = pylink.F7_KEY
        elif keycode == 'f8': k = pylink.F8_KEY
        elif keycode == 'f9': k = pylink.F9_KEY
        elif keycode == 'f10': k = pylink.F10_KEY
        elif keycode == 'pageup': k = pylink.PAGE_UP
        elif keycode == 'pagedown': k = pylink.PAGE_DOWN
        elif keycode == 'up': k = pylink.CURS_UP
        elif keycode == 'down': k = pylink.CURS_DOWN
        elif keycode == 'left': k = pylink.CURS_LEFT
        elif keycode == 'right': k = pylink.CURS_RIGHT
        elif keycode == 'backspace': k = ord('\b')
        elif keycode == 'return': k = pylink.ENTER_KEY
        elif keycode == 'space': k = ord(' ')
        elif keycode == 'escape': k = 27
        elif keycode == 'tab': k = ord('\t')
        elif keycode in string.ascii_letters:
            k = ord(keycode)
        elif k == pylink.JUNK_KEY:
            k = 0

        # 用于调节 CR 的加号和减号
        if keycode in ['num_add', 'equal']:
            k = ord('+')
        if keycode in ['num_subtract', 'minus']:
            k = ord('-')

        # 处理键修饰符
        if modifier['alt'] is True: mod = 256
        elif modifier['ctrl'] is True: mod = 64
        elif modifier['shift'] is True: mod = 1
        else:
            mod = 0

        ky.append(pylink.KeyInput(k, mod))

    return ky
```

```python
def exit_image_display(self):
    '''清除摄像头图像'''

    self.clear_cal_display()
    self._display.flip()

def alert_printf(self, msg):
    '''打印错误消息。'''

    print("Error: " + msg)

def setup_image_display(self, width, height):
    ''' 设置摄像头图像

    返回 1 以显示高分辨率摄像头图像'''

    self.last_mouse_state = -1
    self._size = (width, height)

    return 1

def image_title(self, text):
    '''在摄像头图像下方绘制标题文本'''

    self._title.text = text

def draw_image_line(self, width, line, totlines, buff):
    '''逐像素、逐行显示图像'''

    for i in range(width):
        try:
            self._imagebuffer.append(self._pal[buff[i]])
        except:
            pass

    if line == totlines:
        bufferv = self._imagebuffer.tostring()
        img = Image.frombytes("RGBX", (width, totlines), bufferv)
        self._img = ImageDraw.Draw(img)
        # 绘制十字准线
        self.draw_cross_hair()
        # 缩放摄像头图像
        self.imgResize = img.resize((width*2, totlines*2))
        cam_img = visual.ImageStim(self._display,
                                   image=self.imgResize,
                                   units='pix')
        cam_img.draw()
        # 绘制摄像头图像标题
        self._title.pos = (0, - totlines - self._msgHeight)
        self._title.draw()
        self._display.flip()

        # 清除摄像头图像缓冲区
        self._imagebuffer = array.array('I')
```

```python
def set_image_palette(self, r, g, b):
    """给定一组 RGB 颜色，创建一个表示调色板的 24 位数字列表。
    例如，RGB (1,64,127) 将被保存为 82047，
    即 00000001 01000000 01111111"""

    self._imagebuffer = array.array('I')

    sz = len(r)
    i = 0
    self._pal = []
    while i < sz:
        rf = int(b[i])
        gf = int(g[i])
        bf = int(r[i])
        self._pal.append((rf << 16) | (gf << 8) | (bf))
        i = i+1
```

我们第一章没有讨论面向对象编程。对于通常只涉及几百行代码的实验任务，面向对象编程通常是不必要的，但对于大规模应用来说则是不可或缺的。无需深入细节，但理解*类*和*对象*的概念很有帮助。对象是类的一个实例。例如，我用来写这本书的电脑是“笔记本电脑”类的一个实例。这台电脑被归类为“笔记本电脑”，是因为它具有定义笔记本电脑的属性（例如，小巧的外形、内置键盘和屏幕）和功能（例如，计算、娱乐）。一旦我们实例化了一个类的具体对象，我们就可以检索或更改其属性，并请求它为我们执行任务。对象可以执行的任务称为“方法”。更重要的是，我们可以基于父类（“笔记本电脑”）创建一个新的类（例如，“MacBook”），这样新类“MacBook”将继承“笔记本电脑”类的所有属性和方法。

在自定义 CoreGraphics 库中定义的 *EyeLinkCoreGraphicsPsychoPy* 类是一个子类，它继承了 Pylink *EyeLinkCustomDisplay* 类的所有属性和方法。在这个库中，我们用在 PsychoPy 中工作的自定义方法覆盖了从 *EyeLinkCustomDisplay* 类继承的各种方法（例如，*draw_cal_target*）。这样，校准程序就能在使用 PsychoPy 创建的任务中顺利运行。

```python
class EyeLinkCoreGraphicsPsychoPy(pylink.EyeLinkCustomDisplay):
    def __init__(self, tracker, win):
        '''初始化

        tracker：一个 EyeLink 实例（连接）
        win：我们用于校准的 PsychoPy 窗口'''

        pylink.EyeLinkCustomDisplay.__init__(self)

        # 背景和目标颜色
        self._backgroundColor = win.color
        self._foregroundColor = 'black'

        # 用于校准的窗口
        self._display = win
```

当 *EyeLinkCoreGraphicsPsychoPy* 类的一个实例被初始化时，第一个函数 `__init__(self, win, tracker)` 会被执行。这里，我们需要传递两个参数，即我们建立的追踪器连接（*tracker*）和我们想要用于校准的窗口（*win*）。在这个函数中，我们还设置了一些属性，比如校准屏幕的背景色和警告蜂鸣声。

在 CoreGraphics 库中，我们为校准屏幕操作、校准目标绘制、警告蜂鸣声播放、鼠标和键盘事件处理以及摄像头图像绘制定义了五组自定义函数。

```python
def getColorFromIndex(self, colorindex):
    """检索用于摄像头图像元素的颜色，例如十字准线"""

def draw_line(self, x1, y1, x2, y2, colorindex):
    """绘制一条线"""

def draw_lozenge(self, x, y, width, height, colorindex):
    """绘制一个菱形以显示定义的搜索限制"""
```

对于校准屏幕，我们定义了 setup_cal_display()、exit_cal_display() 和 clear_cal_display() 函数。这些函数都是为了清除校准屏幕以便进行额外的绘制。

```python
def setup_cal_display(self):
    """设置校准显示"""

def clear_cal_display(self):
    """清除校准显示"""

def exit_cal_display(self):
    """退出校准/验证例程"""
```

对于校准目标绘制，库有两个函数，erase_cal_target() 和 draw_cal_target()。当需要在屏幕上绘制或擦除校准目标时，EyeLink API 会调用这些函数。

```python
def erase_cal_target(self):
    """擦除校准/验证和漂移检查目标"""

def draw_cal_target(self, x, y):
    """绘制校准/验证和漂移检查目标"""
```

*play\_beep()* 函数将播放警告蜂鸣声，让实验者知道校准是否良好等。

```python
def play_beep(self, beepid):
    """如果被请求，则播放警告蜂鸣声"""
```

*getColorFromIndex()* 函数检索我们用于绘制各种图形元素的颜色，例如标记瞳孔和 CR 中心的十字准线。*draw\_line()* 和 *draw\_lozenge()* 函数在我们需要在摄像头图像上绘制十字、搜索限制等时被调用（见图 7.4）。

CoreGraphics 库还允许用户使用鼠标在摄像头图像上选择要追踪的眼睛，并按热键（如 C 键）来控制主机 PC 的校准例程。为此，我们定义了两个函数来注册键盘和鼠标事件：*get\_mouse\_state()* 和 *get\_input\_key()*。

```python
def get_mouse_state(self):
    """获取当前鼠标位置和状态"""

def get_input_key(self):
    """此函数被重复调用以检查键盘事件"""
```

要在显示 PC 上显示或隐藏摄像头图像，我们需要定义两个函数：*setup\_image\_display()* 和 *exit\_image\_display()*。如果 *setup\_image\_display()* 函数返回 1，EyeLink API 将请求主机 PC 传输高分辨率摄像头图像（384 × 320 像素）。

```python
def exit_image_display(self):
    """退出摄像头图像显示"""

def setup_image_display(self, width, height):
    """ 设置摄像头图像

    返回 1 以显示高分辨率摄像头图像"""

    self.last_mouse_state = -1
    self._size = (width, height)

    return 1
```



*image_title()* 函数用于在显示电脑的摄像头图像下方（参见图7.4）显示瞳孔与角膜反射阈值以及目标距离（在远程模式下跟踪时）。主机会通过以太网链路将此信息作为字符串传递，而 CoreGraphics 库负责向实验者显示此信息。

```
def image_title(self, text):
    '''Show pupil CR thresholds below the image'''
```

我们可以请求主机将摄像头图像传输到显示电脑上显示。收到请求后，主机首先将摄像头图像像素转换为调色板索引数组，每个索引代表调色板中的一个预定义颜色。一旦显示电脑接收到像素索引，EyeLink API 就会使用 *draw_image_line()* 函数，根据预定义的调色板逐行重建图像，并在到达摄像头图像最后一行（即 *line == totlines* 时）将图像显示在屏幕上。图像行（像素行）被缓冲在一个数组（*self._imagebuffer*）中。Python 图像库（PIL，PsychoPy 的一个依赖项）的 Image 模块用于将此缓冲数组转换为图像；然后我们在图像上绘制十字准线、搜索范围等，调整其大小，并在 PsychoPy 窗口中显示。

```
def draw_image_line(self, width, line, totlines, buff):
    '''Draw the camera image'''
```

如前所述，主机将发送摄像头图像像素的调色板索引。主机还会发送我们可以用来确定每个像素 RGB 值的调色板。我们将此调色板存储到全局变量 *self._pal* 中。这是通过 *set_image_palette()* 方法完成的。当我们在上面的 *draw_image_line()* 方法中读取图像行时，我们根据其调色板索引 *self._pal[buff[i]]* 提取每个像素的 RGB 值。

```
def set_image_palette(self, r, g, b):
    '''Get the color palette for the camera image'''
```

用户在此需要掌握的关键概念是，自定义的 CoreGraphics 库只是一组 Pylink 可识别的函数。当请求 Pylink 执行与校准相关的任务（例如绘制校准目标）时，就会执行 CoreGraphics 库中定义的相应函数。你可以用 Pygame 或任何其他编程工具或库（例如 OpenSesame）来实现你的库。然而，在大多数情况下这并非必要；此类库已包含在 EyeLink 开发者工具包中，或可从 SR Research 支持网站获取。

我们已经在第 4、5 和 6 章涵盖了 Pylink 库的常用函数。在本章中，我们进一步讨论了 Pylink 库的三个高级功能。在下一章，也是最后一章中，我们将转换话题，讨论眼动数据分析和可视化。

# 第八章 眼动数据分析与可视化

![](img/f9083d36bb917eabf5d445c531cdf2f6_200_0.png)

## 目录

- EyeLink EDF 数据文件 198
    - 样本数据 198
    - 事件 199
    - EDF 数据文件中的其他有用信息 200
- EDF 转换器 201
- 从 ASC 文件中提取数据 203
    - 使用字符串函数 split() 解析 ASC 文件。204
    - 使用正则表达式解析 ASC 文件。209
- 数据可视化 212
    - 注视轨迹图。212
    - 热图。216
    - 扫视路径。221
    - 基于兴趣区的图。222

眼动数据的分析和可视化是一个值得专门著书论述的话题。有许多工具可用于分析或可视化眼动数据。EyeLink 开发者工具包附带一组库（例如 EDF 访问 API）和工具，可用于处理眼动数据。本章将概述存储在 EyeLink EDF 数据文件中眼动数据的格式，并分享一些关于数据提取和可视化的技巧。如果你有一份 Data Viewer 软件副本（它有助于输出数百个因变量），通常无需从 ASC 文件中手动提取数据。然而，如果所需的分析相对简单，例如提取反向/正向扫视任务中的扫视反应时间，或者分析协议在 Data Viewer 中不可用，例如计算扫视轨迹曲率，那么此处说明的技巧可能会很有用。

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2021 Z. Wang, *Eye-Tracking with Python and Pylink*, https://doi.org/10.1007/978-3-030-82635-2_8

## EyeLink EDF 数据文件

EDF 代表“EyeLink 数据格式”。与一些以纯文本格式输出数据的其他眼动仪不同，EyeLink 数据以二进制形式保存，以节省磁盘空间，更重要的是保护数据完整性。EDF 数据文件中包含的数据可通过 EDF 访问 API 获取。根据实验设置，EDF 数据文件通常包含样本数据、在线解析的眼动事件（如扫视和注视）、消息以及附加信息（如记录参数）。我将简要讨论每种数据类型的格式。详细信息，请参阅 EyeLink 1000 Plus 用户手册。

## 样本数据

EyeLink 眼动仪以每秒高达 2000 次的频率对眼睛进行成像。主机会处理每一幅眼部图像以提取瞳孔和角膜反射中心。样本数据与每幅眼部图像相关联。它包含一个时间戳（摄像头捕获眼部图像的时间）、从眼部图像中提取的眼球位置数据、瞳孔大小以及 I/O 事件（例如，并行端口 INPUT）。EyeLink 眼动仪以多种参考坐标系记录眼球位置数据，即 PUPIL、HREF 和 GAZE。PUPIL 数据基于摄像头传感器上的原始坐标。原始 PUPIL 数据很少需要，但对于实现自定义校准模型（在线或离线）可能有用。HREF 是头部参考位置数据，它测量眼球在眼窝中相对于头部的旋转量。这类数据对于研究实际眼球运动速度等的生理学研究可能很有帮助。GAZE 数据是最常用的眼球位置数据类型；它是校准平面上的注视位置——通常是计算机屏幕。在基于屏幕的研究中，GAZE 数据代表眼睛正在注视的屏幕像素坐标。

除了眼球位置数据，EyeLink 样本数据还包含瞳孔大小信息。瞳孔大小数据反映了眼动仪识别为瞳孔的阈值化摄像头传感器像素的数量（乘以一个比例因子）。这些“任意单位”中的瞳孔大小很少（如果可能的话）直接在被试间进行比较，因为其数值会反映眼睛到摄像头距离和摄像头角度的差异。在典型的瞳孔测量任务中，研究人员会使用“基线”时期，并为每个实验条件推导出“百分比变化”度量（关于瞳孔数据合理基线校正的讨论，请参阅 Mathôt 等人，2018）。EyeLink 眼动仪报告的瞳孔大小数据是比率尺度的，这允许推导此类百分比度量。要将瞳孔大小数据转换为现实世界单位（例如毫米），可以记录一个已知大小的假眼（或纸上打印的黑点）以推导转换因子。详细的说明可在 SR Research 支持网站上找到。

由于大多数研究人员使用平面屏幕呈现刺激，请记住，对应于 1 度视角的像素数量会随注视位置而变化。对应于 1 度视角的像素数量在 EyeLink 术语中称为“分辨率”。当眼睛注视屏幕中心时，分辨率最低；当注视屏幕角落时，分辨率最高。眼动仪始终将分辨率作为样本数据的一部分进行记录，即在当前注视位置，相当于单度视角的水平轴和垂直轴上的像素数量。

EDF 访问 API 允许用户输出上述部分或全部样本数据。样本数据行的格式取决于用户的选择。在包含分辨率数据的情况下，数据行（来自单眼记录）的列包含样本的时间戳，随后是注视位置、瞳孔大小和分辨率数据。样本数据行以数据标志结束。在下面的数据行中，“...”（三个点）表示一切正常。如果出现问题，例如角膜反射跟踪丢失，字母将替换一个或多个尾随的点。

```
94711501    647.0    423.9    120.0    42.90    47.30    ...
94711502    647.9    425.0    120.0    42.90    47.40    ...
94711503    648.8    425.8    121.0    42.90    47.40    ...
94711504    649.7    426.7    121.0    42.90    47.40    ...
94711505    650.3    426.8    121.0    42.90    47.40    ...
94711506    650.7    426.3    121.0    42.90    47.40    ...
94711507    650.9    425.7    120.0    42.90    47.30    ...
94711508    650.8    425.0    120.0    42.90    47.30    ...
```

当你需要检查眼球运动的时间动态时，样本数据通常最有用，例如兴趣区内注视随时间变化的概率、扫视轨迹的曲率，或关键实验操作后的瞳孔大小变化。它对于分析来自视觉世界范式的数据所需的时间进程（分箱）分析也至关重要。

## 事件

将样本数据解析为扫视和注视是大量研究的焦点，并且可能因研究领域和硬件参数（如采样速度）而异（关于研究人员间的最新调查，请参阅 Hessels 等人，2018）。一般来说，用于将注视数据解析为扫视和注视的算法可分为在线（例如，在记录过程中应用）或离线（在数据记录后应用）两种。解析算法也可以大致分为基于注视位置离散度的算法和基于眼球运动速度的算法（Salvucci 和 Goldberg，2000）。EyeLink 使用的算法...

## 跟踪器基于速度计算，并在记录过程中实时应用。因此，它们能够以相对较短的延迟可靠地检测扫视和注视。在线解析的眼动事件通常与采样数据一同保存在EDF数据文件中。眼动事件的数据格式取决于事件类型。对于事件的起始点，数据行中通常只有一个时间戳。例如，以下两行数据分别标记了双眼新注视（SFIX）的开始。

```
SFIX L   111328822
SFIX R   111328822
```

对于事件的结束点，则有摘要数据可用，该数据以一个定义结束事件类型的关键词开头（例如，ESACC表示扫视的终止）。关键词后是一个单字母代码，指示数据指的是哪只眼睛，接着是表示事件开始和结束时间的时间戳，以及附加信息（例如，扫视持续时间、振幅等）。以下示例数据行包含开始和结束时间戳、扫视持续时间、X和Y方向的起始位置、X和Y方向的结束位置、振幅和峰值速度。事件数据行的具体格式取决于事件类型以及您从EDF文件中检索数据时选择的选项。所有可能的数据行格式的详细信息，请参阅EyeLink 1000 Plus用户手册。

```
ESACC L 111329254 111329274 22 1650.2 428.0 1643.1 479.6 1.13 66
ESACC R 111329256 111329274 20 1657.6 425.5 1652.1 474.0 1.06 70
```

事件在计算常用因变量（如注视次数、回视等）时不可或缺。

## EDF数据文件中的其他有用信息

除了眼动数据本身，EDF数据文件还包含数据分析所必需的附加信息。这些附加信息包括消息、按钮事件和记录参数。消息对数据分析至关重要。消息数据行以关键词“MSG”开头，后跟一个时间戳、一个可选的时间偏移量和消息本身。可选的偏移量偶尔用于消息无法及时发送的情况，例如，下面数据行中的-13。

```
MSG     111321680 -13 DISPLAY ON
```

消息之所以重要，有两个原因。

a) 消息标记了关键试验事件的发生（起始时间），例如，当刺激呈现到屏幕上时。没有消息，将很难确定研究中不同试验事件的时间。

b) 特殊消息可用于存储在数据查看器（Data Viewer）中正确分析和可视化眼动数据所需的信息。这些消息通常以“!V”开头，后跟一个命令（例如“IMGLOAD CENTER”）和附加信息（参见第6章）。

数据记录块的开始和结束由关键词“START”和“END”标记。记录参数存储在以“RECCFG”关键词（即记录配置）开头的数据行中。记录会话中的瞳孔和CR阈值存储在以关键词“THRESHOLDS”开头的数据行中。更多信息，请参阅EyeLink用户手册。

## EDF转换器

SR Research提供了一个EDF转换器，供用户从EDF数据文件中提取眼动数据。提取的数据存储在纯文本文件中，扩展名为.ASC（见图8.1）。可以使用Python逐行读取ASCII文件。

EDF转换器具有非常直观的用户界面。输出文件的格式可以通过偏好设置菜单进行配置。在图8.2中，“输出分辨率数据”选项被勾选，因此转换后的ASC文件中的采样数据行将包含两列额外的数据，指定水平和垂直方向上1度视角对应的像素数。

EyeLink开发者套件也附带了一个命令行版本的EDF转换器。在macOS上，您可以在以下文件夹中找到此命令行工具。

```
/Applications/EyeLink/EDF_Access_API/Example
```

您可以在/usr/local/bin中创建一个符号链接，以便在终端中访问“edf2asc”。

```
sudo ln -s /Applications/EyeLink/EDF_Access_API/Example/edf2asc /usr/local/bin/edf2asc
```

在Windows上，您也可以在EDF Access API文件夹中找到该命令行工具。

```
C:\Program Files (x86)\SR Research\EyeLink\EDF_Access_API\Example
```

# 8 眼动数据分析与可视化

![](img/f9083d36bb917eabf5d445c531cdf2f6_205_0.png)

图 8.1 EDF转换器生成的ASC数据文件示例

![](img/f9083d36bb917eabf5d445c531cdf2f6_205_1.png)

图 8.2 SR Research提供的EDF转换器允许用户导出不同类型的数据

要使*edf2asc*命令行工具在系统范围内可访问，请转到“我的电脑 -> 属性 -> 高级 -> 环境变量 -> Path”，并添加上述目录。

一旦*edf2asc*命令行工具在系统范围内可访问，您可以使用以下命令将EDF数据文件转换为ASC文件。

```
edf2asc [options] <input .edf file>
```

使用此命令时，您可以设置许多选项，这些选项与图形用户界面应用程序中可用的偏好设置相对应（图8.2）。例如，选项“-p <path>”指定转换后的ASC文件的保存位置。可以指定输出文件名。如果未指定，EDF转换器将使用输入文件名加上“.asc”扩展名来保存转换后的文件。输入“edf2asc”而不带任何选项将在命令行中打印所有可能的选项。

您可以使用*os.system()*在Python脚本中执行“edf2asc”命令，将EDF数据文件转换为ASC格式。例如，以下代码将转换当前工作目录中的所有EDF数据文件。这里，传递给*os.system()*的命令是“edf2asc -y *.edf”。选项“-y”要求*edf2asc*无需用户确认即可转换EDF数据文件。命令中的*是一个通配符，即代表字符串中零个或多个字符的字符。字符串“*.edf”将给我们当前工作目录中所有以“.edf”扩展名结尾的文件。

```
import os
os.system('edf2asc -y *.edf')
```

## 从ASC文件中提取数据

转换后的ASC文件是纯文本文件。您可以使用任何编程语言从中提取数据。一个典型的工作流程是逐行读取ASC文件以扫描有用信息。在ASC文件中，以“*”开头的行是引导文本（文件头），以“#”、“;”或“/”开头的行是注释。这些行可以安全忽略。采样数据行总是以时间戳开头，即由0-9组成的数字，而眼动事件、消息等数据行总是以大写字母开头（例如，关键词“SSACC”和“ESACC”）。您还可能在采样数据行中看到点（“.”），它们表示发生眨眼期间的缺失值。

这里我将介绍两种从转换后的ASC文件中提取数据的技术。在您深入此方法之前，您可能还想看看其他可能对您的数据分析目标有用的免费工具，例如Sebastiaan Mathôt的“Python EyeLinkParser”¹和Matthias Mittner的“pypillometry”²。

## 使用字符串函数split()解析ASC文件

在本示例中，我们将在背景图像上绘制注视路径。采样眼动数据记录于一个自由观看任务中（见第4章），在该任务中参与者每次试验被动观看一张图片。EDF数据文件存储在名为“freeview”的文件夹中，该文件夹还包含任务中呈现的图片（文件夹结构见下文）。假设我们已经转换了EDF文件（freeview.edf）并将生成的ASC文件保存在与EDF数据文件相同的文件夹中。以下简短脚本将读取ASC文件中的数据行，寻找注视事件，并寻找包含每次试验中呈现图像信息的消息，最后在相关图像上绘制注视路径。

```
|\_ freeview
|    |\_ freeview.edf
|    |\_ freeview.asc
|    |\_ images
|        |\_ quebec.jpg
|        |\_ woods.jpg
|\_ parse_ASC_4scanpath.py
```

一个实验试验的注视路径如图8.3所示，用于生成此图的简短脚本如下所示。

为了使脚本简短简单，我们使用PIL库中的*Image*和*ImageDraw*模块来操作背景图像和绘制注视路径。我们首先导入这些模块。然后打开转换后的ASC文件，并在for循环中逐行读取ASC文件的内容。我们调用字符串方法*rstrip()*去除数据行中的尾随空格（如果有的话）。然后我们调用字符串方法*split()*将数据行转换为Python列表。

```
tmp_data = line.rstrip().split()
```



## 从 ASC 文件中提取数据

![img/f9083d36bb917eabf5d445c531cdf2f6_208_0.png](img/f9083d36bb917eabf5d445c531cdf2f6_208_0.png)

图 8.3 由 ASC 文件构建的扫描路径

```python
#!/usr/bin/env python3
#
# Filename: parse_ASC_4scanpath.py
# Author: Zhiguo Wang
# Date: 5/25/2021
#
# Description:
# Parse an ASC file to extract fixations, then plot the scanpath.

import os
from PIL import Image, ImageDraw
from math import sqrt

# Open the converted ASC file
asc = open(os.path.join('freeview', 'freeview.asc'))

new_trial = False
trial = 0
for line in asc:
    # Convert the current data line into a list
    tmp_data = line.rstrip().split()

    # Get the correct screen resolution from the DISPLAY_COORDS message
    # MSG    4302897 DISPLAY_COORDS 0 0 1279 799
    if 'DISPLAY_COORDS' in line:
        scn_w = int(tmp_data[-2]) + 1
        scn_h = int(tmp_data[-1]) + 1

    # Look for the message marking image onset
    if 'image_onset' in line:
        new_trial = True
        trial += 1
        print(f'Processing trial # {trial} ...')

        # Store the position and duration of all fixations in lists
        fix_coords = []
        fix_duration = []

    if new_trial:
        # Path to the background image
        # MSG    3558923 !V IMGLOAD FILL images/woods.jpg
        if 'IMGLOAD' in line:
            bg_image = tmp_data[-1]

        # Retrieve the coordinates and duration of all fixations
        # EFIX R 80790054 80790349 296 981.3 554.5 936 63.50 63.50
        if 'EFIX' in line:
            duration, x, y = [int(float(x)) for x in tmp_data[4:7]]
            fix_coords.append((x, y))
            fix_duration.append(duration)

    # Look for the message marking image offset, draw the scanpath
    if 'image_offset' in line:
        # Open the image and resize it to fill up the screen
        img = os.path.join('freeview', bg_image)
        pic = Image.open(img).resize((scn_w, scn_h))

        # Create an ImageDraw object
        draw = ImageDraw.Draw(pic)

        # Draw the scanpath
        draw.line(fix_coords, fill=(0, 0, 255), width=2)

        # Draw circles to represent the fixations, the diameter reflects
        # the fixation duration, scaled to its maximum
        for i, d in enumerate(fix_duration):
            sz = sqrt(d / max(fix_duration) * 256)
            gx, gy = fix_coords[i]
            draw.ellipse([gx-sz, gy-sz, gx+sz, gy+sz],
                         fill=(255, 255, 0), outline=(0, 0, 255))

        # Save the scanpath for each trial
        pic.save(f'scanpath_trial_{trial}.png', 'PNG')

# Close the ASC file
asc.close()
```

例如，对于以下数据行，上述命令返回的列表是 ['MSG', 4302897, 'DISPLAY_COORDS', '0.00', '0.00', '1279.00', '799.00']。DISPLAY_COORDS 数据行记录了显示屏左上角和右下角的像素坐标。当屏幕分辨率为 1280 x 800 像素时，左上角坐标为 (0, 0)，右下角坐标为屏幕分辨率减 1，即 (1279, 799)。

```
MSG 4302897 DISPLAY_COORDS 0 0 1279 799
```

为了正确地将注视点叠加到屏幕上，我们需要知道屏幕的像素尺寸。我们从“DISPLAY_COORDS”数据行（见上文）获取此信息，该数据行在我们每次开始新的记录块时发送给跟踪器。请注意，`tmp_data[-1]` 将返回 `tmp_data` 中的最后一个元素，而 `tmp_data[-2]` 将返回倒数第二个元素。

```python
scn_w = int(tmp_data[-2]) + 1
scn_h = int(tmp_data[-1]) + 1
```

示例 EDF 数据文件包含“image_onset”消息，标记图像出现在屏幕上的时间。如果我们遇到包含此消息的数据行，则将 `new_trial` 变量设置为 `True`。请注意，我们还创建了两个空列表来存储注视坐标和持续时间，即 `fix_coord = []` 和 `fix_duration = []`。我们使用这些列表来存储图像呈现期间发生的所有注视的位置和持续时间。

```python
# Look for the message marking image onset
if 'image_onset' in line:
    new_trial = True
    trial += 1
    print(f'Processing trial # {trial} ...')

    # Store the position and duration of all fixations in lists
    fix_coords = []
    fix_duration = []
```

在自由观看任务中，实验脚本将“IMGLOAD”命令记录到 EDF 数据文件中，以指向测试期间呈现的图像。

```
MSG     3558923 !V IMGLOAD FILL images/woods.jpg
```

在循环遍历转换后的 ASC 文件数据行时，我们查找“IMGLOAD”关键字并提取背景图像的路径。

```python
if 'IMGLOAD' in line:
    bg_image = tmp_data[-1]
```

从以“EFIX”关键字开头的数据行中，我们提取注视坐标和持续时间；然后将它们附加到 *fix_coords* 和 *fix_duration* 列表中。稍后，我们可以使用 *fix_coords* 列表来构建扫描路径。

```python
# Retrieve the coordinates and duration of all fixations
# EFIX R 80790054 80790349 296 981.3 554.5 936 63.50 63.50
if 'EFIX' in line:
    duration, x, y = [int(float(x)) for x in tmp_data[4:7]]
    fix_coords.append((x, y))
    fix_duration.append(duration)
```

在每个试验结束时，实验脚本会清除屏幕并向跟踪器发送“image_offset”消息以记录此事件。当我们在 ASC 文件中看到此消息时，我们打开背景图像文件并将其用作绘图画布。然后，我们绘制扫描路径并将结果画布保存为 PNG 文件。在生成的扫描路径图中，注视点由大小不同的点表示（反映注视持续时间）。³

```python
# Look for the message marking image offset, draw the scanpath
if 'image_offset' in line:
    # Open the image and resize it to fill up the screen
    img = os.path.join('freeview', bg_image)
    pic = Image.open(img).resize((scn_w, scn_h))

    # Create an ImageDraw object
    draw = ImageDraw.Draw(pic)

    # Draw the scanpath
    draw.line(fix_coords, fill=(0, 0, 255), width=2)

    # Draw circles to represent the fixations, the diameter reflects
    # the fixation duration, scaled to its maximum
    for i, d in enumerate(fix_duration):
        sz = sqrt(d / max(fix_duration) * 256)
        gx, gy = fix_coords[i]
        draw.ellipse([gx-sz, gy-sz, gx+sz, gy+sz],
                     fill=(255, 255, 0), outline=(0, 0, 255))

    # Save the scanpath for each trial
    pic.save(f'scanpath_trial_{trial}.png', 'PNG')
```

³ 为保持脚本简单，我们在遇到“image_offset”消息时停止查找 EFIX 事件。因此，如果最后一次注视与此消息重叠，脚本可能会将其忽略。

在完成所有实验试次的处理后，我们关闭 ASC 文件。

```python
# Close the ASC file
asc.close()
```

## 使用正则表达式解析 ASC 文件

在前面的示例中，我们演示了如何使用字符串方法 split() 从 ASC 文件中提取眼动数据和事件/消息信息。另一种方法是使用“正则表达式”，尽管其底层原理基本相同。我们逐行读取 ASC 文件，扫描关键字，并根据数据行格式抓取感兴趣的数据。在下面的简短脚本中，我们提取所有的注视和扫视 END 事件，并将它们放入 Pandas 数据框中以供进一步分析。Pandas 是一个用于数据分析和处理的 Python 库；Pandas 中的数据框是行和列组成的二维数据表，类似于电子表格。⁴

```python
#!/usr/bin/env python3
#
# Filename: parse_ASC_re.py
# Author: Zhiguo Wang
# Date: 5/25/2021
#
# Description:
# Parse the ASC file with regular expressions (re).

import os
import re
import pandas as pd

# Open the converted ASC file
asc = open(os.path.join('freeview', 'freeview.asc'))

efix = []  # fixation end events
esac = []  # saccade end events
for line in asc:
    # Extract all numbers and put them in a list
    tmp_data = [float(x) for x in re.findall(r'-?\d+\.?\d*', line)]

    # retrieve events parsed from the right eye recording
    if re.search('\^EFIX R', line):
        efix.append(tmp_data)
    elif re.search('\^ESACC R', line):
        esac.append(tmp_data)
    else:
        pass

# Put the extracted data into pandas data frames
# EFIX R 80790054 80790349 296 981.3 554.5 936
efix_colname = ['startT', 'endT', 'duration', 'avgX', 'avgY', 'avgPupil']
efixFRM = pd.DataFrame(efix, columns=efix_colname)
# ESACC R 80790350 80790372 23 982.6 551.8 864.9 587.9 1.94 151
esac_colname = ['startT', 'endT', 'duration', 'startX', 'startY',
                'endX', 'endY', 'amplitude', 'peakVel']
esacFRM = pd.DataFrame(esac, columns=esac_colname)

# Close the ASC file
asc.close()
```

在这个示例脚本中，我们打开 ASC 文件并创建两个空列表来存储注视和扫视 END 事件。然后，我们在一个 for 循环中检查数据行。在扫描数据行时，我们首先使用标准 Python 模块“re”（正则表达式）中的 *re.findall()* 函数提取所有数字（如果有的话）。正则表达式是一门复杂的学问，感兴趣的用户可以查阅官方 Python 文档中的教程。⁵ 我将解释本示例中使用的正则表达式，特别是以下命令。

```python
re.findall(r'-?\d+\.?\d*', line)
```

⁵ https://docs.python.org/3/library/re.html



## 从 ASC 文件中提取数据

我们传递给 `re.findall()` 的第一个参数是一个使用正则表达式构建的“模式”。在这里，问号（"?"）表示其前面的元素（左侧）应重复 0 次或 1 次。因此，"-?" 让我们能够查找正值（不带 "-"）或负值（带 "-"）。"\d" 代表 Unicode 十进制数字 [0–9] 及其他数字字符。加号 "+" 要求前面的正则表达式至少重复一次，因此 "\d+" 将给我们一串数字。"+" 符号后面是 "\."，以在模式中包含小数点（"."）。由于 "." 在正则表达式中可以表示任何内容，因此需要转义字符 "\"。我们需要“转义”这个特性，以便将点识别为常规的小数点。点后面跟着另一个 "*"，使小数点在模式中可选。然后，另一个 "\d" 后面跟着一个星号（"*"），表示小数点后应跟随零个或多个数字。`re.findall()` 调用将返回一个数字字符串，我们将其转换为浮点数以进行进一步分析。

我们用于识别不同类型数据行的正则表达式是脱字符（"^"），它仅检查字符串的开头以寻找匹配。以 "EFIX" 开头的行是“注视结束”事件的数据行，而以 "ESACC" 开头的行是“扫视结束”事件的数据行。

```python
# 从右眼记录中检索解析的事件
if re.search('^EFIX R', line):
    efix.append(tmp_data)
elif re.search('^ESACC R', line):
    esac.append(tmp_data)
else:
    pass
```

这个简短脚本的最后一项工作是将提取的注视和扫视 END 事件放入我们可以用于进一步分析的 Pandas 数据框中。添加了列标题以使数据框列更易于解释和处理。对于注视结束事件，列包括注视开始时间、结束时间、注视持续时间、X 和 Y 方向的平均注视位置以及平均瞳孔大小。

```
>>> efixFRM
    startT      endT  duration  avgX   avgY  avgPupil
0  94711370.0  94711843.0     474.0  645.5  421.4   119.0
1  94711859.0  94711881.0      23.0  642.7  421.4   118.0
2  94711927.0  94712064.0     138.0  449.2  279.3   117.0
3  94712111.0  94712339.0     229.0  664.9  408.2   111.0
4  94712362.0  94712551.0     190.0  692.2  448.6   107.0
5  94712599.0  94712899.0     301.0  557.1  231.0   115.0
6  94712946.0  94713129.0     184.0  321.6  191.5   113.0
```

## 数据可视化

揭示观察者注视行为的潜力使得数据可视化成为眼动数据分析的重要方面。有各种数据可视化方法，从用于揭示整体视觉选择过程的简单扫描路径和“热图”，到显示注视在对象或兴趣区之间转移的复杂和弦图。虽然数据可视化无法替代严格的统计分析，但如果使用得当，它是传达研究结果的有效方式。在接下来的部分，我们将演示如何在 Python 中实现一些常见的可视化技术。要全面了解研究者使用过的各种眼动可视化技术，读者可以阅读 Blascheck 等人（2017）最近的文献综述，这将是一个有趣的阅读。

本节根据数据抽象级别（样本 -> 事件 -> 兴趣区）介绍可视化技术。

### 注视轨迹图

注视轨迹图经常用于商业数据分析软件和神经生理学出版物中可视化样本数据。这种类型的图表显示了注视位置在水平和垂直方向上随时间的变化。我们可以使用注视轨迹图来可视化对各种实验操作的眼动反应——例如，周边视觉目标出现后的注视位置变化。一些商业软件（例如，Data Viewer）还允许用户根据注视轨迹目视检查检测到的眼事件（扫视和注视），因此可以检查事件解析算法在检测眼事件方面的效果如何。

有许多 Python 库可用于可视化随时间变化的注视轨迹（例如，*Matplotlib*、*Seaborn* 和 *Bokeh*）。第一步是从 ASC 文件中提取样本数据。然后，你只需要一个折线图。请注意，ASC 文件中的某些样本数据行可能包含缺失值，例如由于眨眼。默认情况下，缺失值在 ASC 文件中用 "." 表示（参见下面的示例数据行）。

```
80855874     1506.4     269.0     729.0      ...
80855875          .          .        0.0      ...
```

请参阅下面的短脚本，它绘制了单次试验的注视轨迹。

```python
#!/usr/bin/env python3
#
# 文件名: gaze_trace_plot.py
# 作者: Zhiguo Wang
# 日期: 5/25/2021
#
# 描述:
# 从 ASC 文件中提取样本，然后绘制注视轨迹图。

import os
import re
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# 使用 edf2asc 命令行工具将 EDF 转换为 ASC 文件
# 如果你在 macOS 上从 IDLE 运行此脚本，请务必从命令行启动 IDLE
# （例如，在终端中输入 "idle3.6"）
#
# 命令行 "edf2asc" 转换器的选项
#     -r, 仅输出右眼数据
#     -y, 如果 ASC 文件存在则覆盖它
cmd = 'edf2asc -r -y freeview/freeview.edf'
os.system(cmd)

# 打开转换后的 ASC 文件
asc = open(os.path.join('freeview', 'freeview.asc'))

new_trial = False
trial_DFs = {}  # 元组中所有试验的样本
trial = 0
for line in asc:
    # 从数据行中提取数值
    values = [float(x) for x in re.findall(r'-?\d+\.?\d*', line)]

    # 查找标记图像开始的信息
    if re.search('image_onset', line):
        new_trial = True
        trial += 1
        print(f'处理试验 # {trial}...')

        # 将样本存储在列表中（时间戳，x，y，瞳孔大小）
        tmp_DF = []

    # 样本数据行总是以数字字面量开头
    if new_trial and re.search('^\d', line):
        # 80855874     1506.4       269.0      729.0   ...
        # 80855875        .            .         0.0   ...
        if len(values) == 4:  # 正常样本行
            tmp_DF.append(values)
        else:  # 包含缺失值的样本行（例如，跟踪丢失）
            tmp_DF.append([values[0], np.nan, np.nan, np.nan])

    if re.search('image_offset', line):  # 标记图像结束的信息
        # 将样本放入 pandas 数据框并存储在 trial_DFs 中
        colname = ['timestamp', 'gaze_x', 'gaze_y', 'pupil']
        trial_DFs[trial] = pd.DataFrame(tmp_DF, columns=colname)
        new_trial = False

# 关闭 ASC 文件
asc.close()

# 绘制试验 # 1 的注视轨迹和瞳孔大小数据
trial_DFs[1].plot(y=['gaze_x', 'gaze_y', 'pupil'])
plt.show()
```

在脚本的开头，我们导入了一些用于数据操作（NumPy<sup>9</sup> 和 Pandas）和可视化（matplotlib.pyplot）的 Python 模块。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

我们不使用 EDF 转换器的 GUI 版本，而是调用命令行工具 "edf2asc" 将 EDF 数据文件转换为 ASC 文件。要调用 *edf2asc* 命令，我们导入标准 Python 模块 *os*，并在脚本中添加以下行。"-r" 选项有助于在记录为双眼时仅提取右眼数据。*edf2asc* 命令的 "-y" 选项将在 ASC 文件存在时覆盖它。如果你在 macOS 上从 IDLE 运行脚本，请务必从终端启动 IDLE。

```python
cmd = 'edf2asc -r -y freeview/freeview.edf'
os.system(cmd)
```

<sup>9</sup>https://numpy.org/

然后，我们打开 ASC 文件，并将每次实验试验的样本数据读取并存储到 Pandas 数据框中。我们将这些数据框放入一个字典中，并用相应的试验编号标记每个数据框，例如 1、2、3、4、5。下面的伪代码说明了这种方法对于存储实验试验样本数据为何有用。要检索存储试验 1 样本数据的 Pandas 数据框，请调用 *trial_DFs[1]*。

```python
trial_DFs = {1:dataFrame1, 2:dataFrame2, 3:dataFrame3}
```

在示例脚本中，我们使用 for 循环逐行检查 ASC 文件。对于每个数据行，我们使用正则表达式 *re.findall(r'-?\d+\.?\d*', line)* 提取所有数字字符串；然后，我们使用列表推导技巧将字符串转换为数字。

```python
# 从数据行中提取数值
values = [float(x) for x in re.findall(r'-?\d+\.?\d*', line)]
```

我们只对图像呈现期间记录的数据感兴趣。"image_onset" 消息标记了图像的开始。一旦我们在数据行中检测到此消息，我们就创建一个列表来存储样本。

```python
# 查找标记图像开始的信息
if re.search('image_onset', line):
    new_trial = True
    trial += 1
    print(f'处理试验 # {trial}...')

    # 将样本存储在列表中（时间戳，x，y，瞳孔大小）
    tmp_DF = []
```

因为我们只从 EDF 数据文件中提取了右眼数据，所以样本行默认包含四个数字（时间戳、gazeX、gazeY、瞳孔大小）。相反，缺失的样本数据行只有两个数值（参见下面的示例数据行）。

```
80855874    1506.4       269.0       729.0      ...
80855875    .            .           0.0        ...
```



一个样本数据行总是以时间戳开头。我们使用 `re.search()` 函数来检查一行数据是否代表样本数据，即 `re.search('^\d', line)`；如果确认是，我们会进一步检查该行有多少个数字。如果存在缺失值，我们会用 NumPy 常量 `np.nan` 来表示它们。

```python
# A sample data line always starts with a numerical literal
if new_trial and re.search('^\d', line):
    # 80855874    1506.4    269.0    729.0     ...
    # 80855875    .    .        0.0     ...
    if len(values) == 4:  # normal sample line
        tmp_DF.append(values)
    else:  # sample line with missing values (e.g., tracking loss)
        tmp_DF.append([values[0], np.nan, np.nan, np.nan])
```

然后我们将样本数据 `[timestamp, x, y, pupil size]` 追加到一个列表（`tmp_DF`）中。如果检测到 "image_offset" 消息，我们会将样本数据转换为 Pandas 数据帧，并将其存储在 `for` 循环外部创建的字典（`trial_DFs`）中。

```python
if re.search('image_offset', line):  # message marking image offset
    # Put samples in a pandas data frame and store it in trial_DFs
    colname = ['timestamp', 'gaze_x', 'gaze_y', 'pupil']
    trial_DFs[trial] = pd.DataFrame(tmp_DF, columns=colname)
```

试验 1 的结果图如图 8.4 所示，该图展示了 13 秒内 x、y 注视位置和瞳孔大小。请注意，在图像呈现快结束时发生了一次眨眼。

```python
# Plot the gaze trace and pupil size data from trial # 1
trial_DFs[1].plot(y=['gaze_x', 'gaze_y', 'pupil'])
plt.show()
```

## **热图**

热图也可以称为注意力图、注视点图或亮度图。它是在背景刺激物（通常是静态图像）上可视化注视点的一种方式，有助于识别观众感兴趣的区域或对象。根据用于构建地图的数据不同，热图有不同类型，例如，注视时长、注视次数、相对注视时长或被试者百分比。数据的性质可能会影响热图的实用性和解释。例如，要检查搜索效率，基于注视次数（直到做出反应）的热图可能比基于注视时长的热图更有用。然而，注视次数本身会受到观众检查刺激物总时间的影响，从而导致解释上的限制。另一个需要考虑的关键因素是定义“注视”的标准，例如最小持续时间。此外，由于热图是在时间上聚合注视点，因此时间序列信息会丢失。关于使用和解释热图时可能出现的各种问题，请参阅 Bojko (2009) 的讨论。

本节说明如何创建一个基于注视时长的简单热图。基于时长的热图是二维高斯分布的叠加。注视时长决定了每个高斯分布的高度，注视位置决定了每个高斯分布的中心。对于二维高斯分布的离散程度（spread），目前没有共识。一般来说，它受最有用的中央凹视野大小（半径约 1 度）或眼动仪已知的跟踪精度（通常在 0.15–1.0 度范围内）的限制。无论哪种情况，1 度的视角似乎是一个稳妥的选择。如前所述，EyeLink EDF 数据文件中包含分辨率数据；因此，很容易计算出对于每次注视，1 度视角对应多少像素。为了在转换后的 ASC 文件中包含分辨率数据，需要将 "-res" 选项传递给 `edf2asc` 命令。选项 "-e" 要求 `edf2asc` 仅提取眼动事件，因此脚本扫描的数据行会更少。

```python
#!/usr/bin/env python3
#
# Filename: heatmap_simple.py
# Author: Zhiguo Wang
# Date: 4/28/2021
#
# Description:
# Extract fixations from an ASC file to create a heatmap

import os
import re
import numpy as np
from PIL import Image
from matplotlib import cm

# Convert EDFs to ASC files with the edf2asc command-line tool
# If you run this script from IDLE on macOS, be sure to launch IDLE
# from the command-line (e.g., enter "idle3.6" in the terminal)
#
# Options for the command line "edf2asc" converter
#    -e, output event data only
#    -res, output resolution data if present
#    -y, overwrite ASC file if exists
cmd = 'edf2asc -e -res -y freeview/freeview.edf'
os.system(cmd)

# Open the converted ASC file
asc = open('freeview/freeview.asc', 'r')

# Transparency for the heatmap
alpha = 0.5

new_trial = False
trial = 0
for line in asc:
    # Extract all numerical values from the data line
    values = [float(x) for x in re.findall(r'-?\d+\.?\d*', line)]

    # Get the correct screen resolution from the GAZE_COORDS message
    # MSG    4302897 DISPLAY_COORDS 0 0 1279 799
    if re.search('DISPLAY_COORDS', line):
        scn_w = int(values[-2]) + 1
        scn_h = int(values[-1]) + 1

    # Look for the message marking image onset
    if re.search('image_onset', line):
        new_trial = True
        trial += 1
        print(f'processing trial # {trial}...')

        # Initialize the heatmap matrix
        w, h = np.meshgrid(np.linspace(0, scn_w, scn_w),
                           np.linspace(0, scn_h, scn_h))
        heatmap = np.exp(-(w**2 + h**2)) * 0

    if new_trial:
        if re.search('EFIX', line):
            # EFIX R 80790373 80790527 155 855.5 596.0 881 63.60 63.75
            start_t, end_t, duration, x, y, peakv, res_x, res_y = values

            # add the new fixation to the heatmap
            heatmap += duration * np.exp(-(1.0*(w - x)**2/(2*res_x**2) + 
                                           1.0*(h - y)**2/(2*res_y**2)))

        # Path to the background image
        # MSG    3558923 !V IMGLOAD FILL images/woods.jpg
        if 'IMGLOAD' in line:
            bg_image = line.rstrip().split()[-1]

        # Look for the message marking image offset, create a heatmap
        if re.search('image_offset', line):
            # Open the image and resize it to fill up the screen
            img = os.path.join('freeview', bg_image)
            pic = Image.open(img).convert('RGBA').resize((scn_w, scn_h))

            # Apply a colormap (from the colormap library of MatplotLib)
            heatmap = np.uint8(cm.jet(heatmap/np.max(heatmap))*255)

            # blending
            heatmap = Image.fromarray(heatmap)
            blended = Image.blend(pic, heatmap, alpha)

            # Save the heatmap as a PNG file
            blended.save(f'heatmap_trial_{trial}.png', 'PNG')
            new_trial = False

# Close the ASC file
asc.close()
```

该脚本与图 8.3 所示的扫描路径图非常相似，不同之处在于，当开始一个新的试验时，我们首先使用网格（mesh grid）创建初始热图矩阵。

```python
# Initialize the heatmap matrix
w, h = np.meshgrid(np.linspace(0, scn_w, scn_w),
                   np.linspace(0, scn_h, scn_h))
heatmap = np.exp(-(w**2 + h**2)) * 0
```

每次遇到一个新的注视点时，我们会根据当前的注视位置和持续时间，向热图矩阵添加一个二维高斯分布。二维高斯分布的离散程度设置为当前注视位置的分辨率（1°）。

```python
if re.search('EFIX', line):
    # EFIX R 80790373 80790527 155 855.5 596.0 881 63.60 63.75
    start_t, end_t, duration, x, y, peakv, res_x, res_y = values

    # add the new fixation to the heatmap
    heatmap += duration * np.exp(-(1.0*(w - x)**2/(2*res_x**2) +
    1.0*(h - y)**2/(2*res_y**2)))
```

在试验结束时，我们从 Matplotlib 库加载一个颜色映射（colormap）。然后，我们使用 `Image.blend()` 将热图与背景图像混合（参见图 8.5）。

```python
# Look for the message marking image offset, create a heatmap
if re.search('image_offset', line):
    # Open the image and resize it to fill up the screen
    img = os.path.join('freeview', bg_image)
    pic = Image.open(img).convert('RGBA').resize((scn_w, scn_h))

    # Apply a colormap (from the colormap library of MatplotLib)
    heatmap = np.uint8(cm.jet(heatmap/np.max(heatmap))*255)

    # blending
    heatmap = Image.fromarray(heatmap)
    blended = Image.blend(pic, heatmap, alpha)

    # Save the heatmap as a PNG file
    blended.save(f'heatmap_trial_{trial}.png', 'PNG')
    new_trial = False
```



## 扫视路径

扫视路径是一系列注视和眼跳交替出现的序列，它可以提供关于观看者视觉搜索策略（行为）的信息。扫视路径通常由圆圈（代表注视）和连接它们的直线（代表眼跳）构成。圆圈的直径可以变化，以表示注视的持续时间。在最简单的扫视路径图中，可以省略注视圆圈，只显示眼跳路径。我们在上一节中已经介绍了一个绘制扫视路径的示例脚本（见图8.3）。附加信息，如注视序列，可以通过为注视添加索引标签来在图中显示。我们也可以使用箭头来表示眼跳的方向。当然，我们也可以用标签来显示注视持续时间。

这种可视化技术面临的一个主要挑战是杂乱。对于持续时间超过几秒钟的记录，要确定注视和眼跳的顺序变得具有挑战性。虽然扫视路径可视化可以作为单个试次的有效表示，但比较试次或条件之间的扫视路径是一项复杂的任务。关于比较扫视路径的各种统计方法，感兴趣的读者可以参考Anderson等人（2015）的论文。

**图8.6** 一个时间线图，显示了视线在每个兴趣区域随时间变化的百分比。（根据Griffin和Bock 2000重绘）

## 基于兴趣区域的绘图

眼动事件将原始样本数据抽象到具有心理学意义的层面。进一步的抽象是根据场景中的“语义”对眼动事件（尤其是注视）进行分组，以揭示哪些物体或区域吸引了眼睛。这种分析通常涉及创建兴趣区域或“感兴趣区域”，这些区域可用于生成因变量（例如，停留时间和注视次数），以进行进一步的统计分析。

兴趣区域也对数据可视化很有用。一种常见的可视化技术是基于原始样本数据构建的时间线图，以揭示决策过程的时间特征。这种可视化技术利用了眼睛在给定时刻只能注视一个位置这一事实。例如，在Griffin和Bock（2000）一篇被广泛引用的论文中，参与者用简单的句子描述图画，如“狗在追邮递员。”在一项任务中，作者要求参与者在记录眼动的同时，说出谁是“受事者”（事件中被作用的人或物，例如“邮递员”）。作者基于观看“施动者”（狗）和“受事者”（邮递员）的概率，在连续的4毫秒时间区间内绘制了时间线图。生成的图显示，人们在图片呈现后约288毫秒就能识别出受事者（即，注视受事者的开始偏离注视施动者的；见图8.6）。

**图8.7** 左侧面板显示了在自由观看任务中兴趣区域之间注视转换的扫视路径图；右侧面板是基于相同数据集创建的弦图

这种可视化也经常出现在使用经典视觉世界范式的研究中，在该范式中，当参与者处理听觉刺激时，屏幕上会呈现多个物体。目前没有现成的Python工具用于这种类型的数据可视化，但有不少R包可以使用，例如*VWPre*[^10]和*eyetrackingR*[^11]。

兴趣区域在可视化物体或区域之间注视转换时也很有用。如果转换的时间方面不是关键，可以使用弦图来可视化转换。图8.7的左侧面板展示了一个典型实验任务的扫视路径，参与者观看了一幅描绘快乐的熊一家放风筝的图画。我们设定了五个兴趣区域，分别代表熊爸爸、熊妈妈、熊姐姐、熊弟弟和风筝所占据的场景区域。从图中可以清楚地看出，扫视路径非常复杂，很难判断兴趣区域之间的转换是否有清晰的模式。在这种情况下，弦图将有助于揭示转换的模式（图8.7，右侧面板）。

要创建弦图，你需要一个描述兴趣区域之间转换（连接）的矩阵。使用*chord*模块，创建弦图只需要一行代码。生成的弦图（见图8.7，右侧面板）非常说明问题。大部分转换发生在熊之间；与风筝的转换很少。

[^10]: https://rdrr.io/cran/VWPre
[^11]: http://www.eyetracking-r.com/

```python
#!/usr/bin/env python3
#
# Filename: chord_diagram.py
# Author: Zhiguo Wang
# Date: 4/28/2021
#
# Description:
# A chord diagram to capture the transitions between interest areas

import chord

# The co-occurrence matrix
trans_matrix = [[0, 3, 1, 4, 1],
                [3, 0, 3, 6, 1],
                [1, 3, 0, 9, 1],
                [4, 6, 9, 0, 0],
                [1, 1, 1, 0, 0]]

# Column and row names for the transition matrix
ia_label = ['Brother', 'Mother', 'Father', 'Sister', 'Kite']

# Create a chord diagram and save it to an HTML file
chord.Chord(trans_matrix, ia_label).to_html('transition.html')
```

本最后一章简要讨论了EyeLink数据结构和几种常用的数据可视化技术。由于篇幅限制，我们没有深入探讨示例脚本中使用的流行数据科学库，例如NumPy、Matplotlib和Pandas。如果你想了解更多关于这些库的知识，我推荐Jake VanderPlas的《*Python数据科学手册*》。作者已慷慨地将这本书免费提供在线阅读，[https://jakevdp.github.io/PythonDataScienceHandbook](https://jakevdp.github.io/PythonDataScienceHandbook)。

可穿戴眼动仪的普及推动了现实世界眼动追踪研究的强劲势头。虽然在这类研究中，任务设计和编程不再是主要关注点，但数据挖掘至关重要。Pylink库是一个以任务为中心的库，有助于构建实验室研究。我不会惊讶在不久的将来能看到一个以数据为中心、专门为现实世界眼动追踪定制的库。

## 参考文献

N.C. Anderson, F. Anderson, A. Kingstone, W.F. Bischof, A comparison of scanpath comparison methods. *Behav. Res. Methods* **47**(4), 1377–1392 (2015). https://doi.org/10.3758/s13428-014-0550-3

T. Blascheck, K. Kurzhalis, M. Raschke, M. Burch, D. Weiskopf, T. Ertl, Visualization of eye tracking data: A taxonomy and survey. *Comput. Graphics Forum* **36**(8), 260–284 (2017). https://doi.org/10.1111/cgf.13079

A. Bojko, Informative or misleading? Heatmaps deconstructed, in *Human-Computer Interaction. New Trends*, ed. by J. A. Jacko, (Springer, Berlin/Heidelberg, 2009), pp. 30–39

D. Bridges, A. Pitiot, M.R. MacAskill, J.W. Peirce, The timing mega-study: comparing a range of experiment generators, both lab-based and online. *PeerJ* **8**, e9414 (2020). https://doi.org/10.7717/peerj.9414

W. Fu, J. Zhao, Y. Ding, Z. Wang, Dyslexic children are sluggish in disengaging spatial attention. *Dyslexia* **25**(2), 158–172 (2019). https://doi.org/10.1002/dys.1609

Z.M. Griffin, K. Bock, What the eyes say about speaking. *Psychol. Sci.* **11**(4), 274–279 (2000). https://doi.org/10.1111/1467-9280.00255

R.S. Hessels, D.C. Niehorster, M. Nyström, R. Andersson, I.T.C. Hooge, Is the eye-movement field confused about fixations and saccades? A survey among 124 researchers. *R. Soc. Open Sci.* **5**(8), 180502 (2018). https://doi.org/10.1098/rsos.180502

F. Huettig, J. Rommers, A.S. Meyer, Using the visual world paradigm to study language processing: a review and critical evaluation. *Acta Psychol.* **137**(2), 151–171 (2011). https://doi.org/10.1016/j.actpsy.2010.11.003

C.H. Lu, R.W. Proctor, The influence of irrelevant location information on performance—A review of the Simon and spatial Stroop effects. *Psychon. Bull. Rev.* **2**(2), 174–207 (1995)

C.M. MacLeod, The Stroop task: The “gold standard” of attentional measures. *J. Exp. Psychol. Gen.* **121**(1), 12–14 (1992). https://doi.org/10.1037/0096-3445.121.1.12

G.W. McConkie, K. Rayner, The span of the effective stimulus during a fixation in reading. *Percept. Psychophys.* **17**(6), 578–586 (1975). https://doi.org/10.3758/BF03203972

J. Merchant, R. Morrissette, J.L. Porterfield, Remote measurement of eye direction allowing subject motion over one cubic foot of space. *IEEE Trans. Biomed. Eng.* **21**(4), 309–317 (1974). https://doi.org/10.1109/TBME.1974.324318

M.I. Posner, Orienting of attention. *Q. J. Exp. Psychol.* **32**(1), 3–25 (1980)

K. Rayner, The gaze-contingent moving window in reading: development and review. *Vis. Cogn.* **22**(3–4), 242–258 (2014). https://doi.org/10.1080/13506285.2013.879084



## 索引

### **A**

- *amplitude_* 参数，142
- 光圈（Aperture），45，47
- 5点/13点校准，93
- 9点校准，93
- 应用程序编程接口（API），87
- 任意单位，198
- 感兴趣区域（AOIs），112
- 算术运算符，13
- ASC 文件，212，215
    - 行，203
    - 正则表达式，209–211
    - 样本数据行，203
    - 扫视路径，205
    - 字符串函数 split()，204，207–209
- 赋值运算符，13
- 联想记忆，11

### **B**

- 背景图形，数据查看器
    - 数据录制，116
    - 绘图列表文件，122
    - EDF 文件，115
    - 图像，116–119
    - 屏幕尺寸，115
    - 简单绘图，120
    - 视频，119，120
- bitmapBackdrop() 函数，172，174，176
- 眨眼（Blinks），145
- 布尔值（Booleans），9
- 构建器（Builder），28
- 内置函数，20

### **C**

- 校准（Calibration），94，180–195
- “calibration_type” 命令，100
- *callOnFlip()* 函数，35
- 阴极射线管（CRT），34
- 弦图（Chord diagram），223
- *clear_cal_display(),* 192
- *clearScreen(0),* 172
- 视觉杂乱（Cluttering），221
- Coder 界面，28
- 商用眼动仪，86
- 复杂回归模型，86
- 一致试验（Congruent trial），55
- 控制流，Python
    - *for* 语句，16
    - *if* 语句，15
    - 缩进，15
    - 列表推导式，19
    - 循环，18
    - 顺序执行，14
    - *while* 循环语句，17
- CoreGraphics 库，180，181，183，191–194
- 角膜反射（CR），86
- 提示屏幕（Cue screen），83
- 自定义 CoreGraphics，180–195

### **D**

- 数据转换，14
- 数据记录方法，61
- 数据引脚，177
- 数据寄存器（Data Register），177
- 数据类型，Python
    - 布尔值，9
    - 数据转换，14
    - 字典，11
    - 列表，10
    - 数字，7
    - 运算符，13，14
    - 集合，12
    - 字符串，7–9
    - 元组，10，11
- 数据查看器（Data Viewer）
    - 分析与可视化，143
    - 背景图形（见 背景图形，数据查看器）
    - 实验条件，107
    - 实验脚本，108
    - 眼动数据处理，107
    - EyeLink 数据文件，107
    - IAs/AOIs/ROIs，112–115
    - 整合消息，108，125，132
    - 软件包，107，197
    - 目标位置，123，124
    - 试验，107
    - 试验分割，108–110
    - 试验变量，111，112
- 数据可视化
    - 注视轨迹图，212–216
    - 热图，212，216–220
    - 基于兴趣区的图表，222–224
    - 观察者的注视行为，212
    - Python，212
    - 扫视路径，221
- 字典（Dictionaries），11
- 显示模块，Pygame
    - 自定义绘图函数，67
    - 深度参数，67
    - 实验脚本，67
    - 图形，68，70
    - 模式，68
    - 显示器刷新间隔，68
    - 屏幕刷新间隔，70
    - 屏幕分辨率，67
    - set_mode() 函数，67
    - 尺寸参数，67
    - 时间戳，70
- DISPLAY_COORDS 消息，116
- doDriftCorrect() 命令，101
- 双缓冲（Double buffering），68
- draw_cal_target()，192
- draw_image_line() 函数，194
- 绘图命令，120
- draw_line()，193
- 绘图列表文件（Draw list file），122
- draw_lozenge()，193
- draw() 方法，137
- 绘图模块（Draw module），73，75
- 漂移校正/漂移检查，101
- 基于持续时间的热图，217

### **E**

- EDF 访问 API，199
- EDF 转换器，201–203，214
- EDF 数据文件，156
- edf2asc 命令，214，217
- edf2asc 命令行工具，203
- EEG 共定位方法，180
- EEG 记录设备，178
- 注视结束（EFIX），156
- 扫视结束（ESACC），156，166
- Enumerate() 函数，18
- erase_cal_target()，192
- 错误与异常处理，Pylink
    - 内置 Python 例程，103
    - 自定义警告消息，103
    - 解释器，102
    - Python shell，104
    - 脚本，102
    - 技巧，103
    - try 语句，103
- 事件（Events），199，200
- exit_cal_display()，192
- exit_image_display()，193
- 眼动事件访问命令
    - 数据标志，161
    - EFIX 事件，162
    - ESACC，162
    - eyeAvailable()，161
    - 注视（fixations），157
    - 功能，163
    - getEndPPD()，163
    - getFloatData()，158
    - getNewestSample()，158
    - getNextData()，158
    - getStartPPD()，163
    - (link_event_filter) 控制，161
    - 运动（movement），158
    - Python shell，157
    - receiveDataFile()，162
    - 扫视（saccades），157
    - 样本数据（sample data），157
    - SFIX，162
    - SSACC，162
    - waitForBlockStart()，161
    - while 循环，158
- 眼动事件，157
- 眼动事件摘要，222
- 眼动数据分析
    - ASC 文件（见 ASC 文件）
    - EDF 转换器，201-203
    - EyeLink EDF 数据文件（见 EyeLink EDF 数据文件）
- 眼动，86
- EyeLink API，181，192
- EyeLinkCoreGraphicsPsychoPy()，129，182，191
- EyeLinkCustomDisplay 类，191
- EyeLink® 数据，107
- EyeLink 数据格式（EDF），198
- EyeLink Data Viewer 用户手册，108
- EyeLink 开发者套件，87，88，125
- EyeLink EDF 数据文件
    - ASC 文件，214
    - 二进制形式，198
    - EDF 访问 API，198
    - 事件，199，200
    - freeview，204
    - 自由观看任务，208
    - “image_onset” 消息，207
    - 信息，200
    - 消息，200，201
    - 纯文本格式，198
    - 录制块，201
    - 录制参数，201
    - 分辨率数据，217
    - 右眼数据，215
    - 样本（samples），198，199
- EyeLink 眼动追踪系统
    - 校准过程，93，94
    - 连接/断开追踪器，91，92
    - 显示计算机，89-90
    - 以太网链路，89
    - 打开/关闭 EDF 数据文件，92
    - 打开校准窗口，93
    - 操作，90
    - Pylink 库，89
    - 检索 EDF 数据文件，95
    - 脚本，90
    - 开始/停止录制，94，95
    - 追踪器配置，93
    - “双计算机”设计，89
- EyeLink 主计算机，132，172，178，180
    - 访问事件数据（见 眼动事件访问命令）
    - 访问样本数据（见 样本数据访问命令）
    - 控件，181
    - 事件数据，145
    - 注视，146
    - 实时注视数据，147
    - 扫视，146
    - 样本数据，145
- EyeLink 追踪器记录眼位数据，198
- EyeLink 追踪器，87
    - 简要验证，146
    - 眼动事件，146
    - 灵活控制，146
    - 采样率，146
    - 基于速度，145
- EyeLink 用户手册，146，151

### **F**

- *frequency_* 参数，142
- 文件操作，24
- 文件，22-24
- 注视次数，217
- 注视结束事件（ENDFIX），164
- 注视开始事件（SFIX），162
- 注视相关电位（FRPs），177
- 注视（Fixations），86，145，217，221，222
- 注视屏幕（Fixation screen），83
- 注视更新（FIXUPDATE），164
- FIXUPDATE 事件，166，169
- *Font* 模块，75，77
- *For* 语句，16
- 中央凹（Fovea），85
- *fps()* 方法，36
- 自由观看任务
    - 校准窗口，100
    - 漂移检查/漂移校正，101
    - EyeLink 主机命令，100
    - 记录消息，102
    - 离线模式，99
    - 引导文本，EDF 文件，99
    - Pygame 库，96
    - 录制状态消息，100
    - 注册键盘响应，99
    - 脚本，95

### **G**

- Gabor 斑块，30
- Gamma 函数，33
- 注视点窗口
    - 光圈特征，153
    - 在线样本检索，156
    - 屏幕坐标，156
- GAZE 数据，198
- 注视轨迹图，212-217
- 注视触发任务
    - FIXUPDATE 事件，169
    - *getAverageGaze()* 命令，169
    - 参与者，166
    - 原始眼位数据，170
- *getActualFrameRate()* 方法，36
- getColorFromIndex() 函数，193
- get_input_key()，193
- get_mouse_state()，193
- getNewestSample() 函数，148
- 图形环境，130
- 列表推导式，19
- load() 方法，174
- 逻辑运算，13

### **H**

- 热图（Heatmap），212，216–220
- 主机计算机背景
    - bitmapBackdrop() 函数，172，174，176
    - 调色板，194
    - 颜色，172
    - 数据录制，171
    - 绘制简单图形，171，172
    - 注视数据，171
    - imageBackdrop() 函数，176，177
    - TTL，177–180
- HREF，198

### **I**

- 基于 ICA 的伪迹剔除，177
- 身份运算符，13，14
- IDLE，7
- *If* 语句，15
- ImageBackdrop() 函数，176，177
- *Image.blend()*，220
- "image_offset" 消息，215，216
- *Image* 模块，77
- *image_title()* 函数，194
- IMGLOAD 消息，102，131
- 红外（IR），86
- "Install_pylink.py" 脚本，87
- 集成开发环境（IDEs），6
- 基于兴趣区的图表，222–224
- 兴趣区（IAs），112
- 刺激间隔（ISI），77
- *Items()* 方法，18

### **K**

- 键盘，65
    - 事件处理，49
    - 事件模块，50
    - PsychHID 库，49，51，52

### **L**

- 笔记本电脑，191
- 液晶显示器（LCDs），34
- 李萨如轨迹（Lissajous trajectory），143
- 列表（List），10

### **M**

- Matplotlib 模块，44
- 消息（Messages），200，201
- 方法（Methods），191
- 模块（Modules），24
- *Monitor 对象*，33
- 显示器参数，33
- 鼠标，47，49，65
- 鼠标位置，72
- MOUSEMOTION 事件，72

### **N**

- 非线性（Nonlinearity），33

### **O**

- 面向对象编程，191
- 对象（Objects），24
- 官方 Python 发行版，7
- 官方 Python 文档，14，103
- 在线解析的眼动事件，200
- *open()* 函数，22
- 运算符（Operators），13，14
- *os.system()*，203
- 输出格式化，21，22
- *overlaps()* 方法，40

### **P**

- Pandas 数据，209，211，215，216
- 解析注视数据，199
- 解析样本数据，199
- 解析算法，199
- 被动录制，145
- *phase_* 参数*，143
- 引脚布局，DB25 并口，177
- 像素，32，174
- *play_beep()* 函数，193
- Posner 提示任务
    - 方框，77
    - 定义常量，82
    - 设计，77
    - *frame* 和 *trial_pars*，83
    - 初始注视屏幕，77
    - 多屏幕绘制，83
    - PsychoPy，83
    - Pygame 模块，82

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2021
Z. Wang, *Eye-Tracking with Python and Pylink*, https://doi.org/10.1007/978-3-030-82635-2



## 索引

### P

-   Python列表, 82
-   脚本, 82
-   试次控制方法, 82
-   Print()函数, 21
-   Pro/反向眼跳任务, 157
-   伪代码, 215
-   PsychHID库, 51
-   PsychoPy, 25, 182, 183
    -   优点, 30
    -   Coder界面, 33
    -   复杂视觉刺激, 27
    -   文档, 31, 33
    -   注视点随动窗口, 153
    -   安装, 28
    -   键盘, 49
    -   底层库, 27
    -   模块, 30, 31, 59
    -   鼠标, 47, 49
    -   追踪任务, 138, 142, 143
    -   脚本, 29-31
    -   试次控制, 55
    -   视频播放, 133, 137
    -   视觉刺激 (见 视觉刺激, PsychoPy)
-   PsychoPy窗口
    -   callOnFlip()函数, 35
    -   实验脚本, 31
    -   伽马校正, 33
    -   显示器, 33
    -   屏幕单位, 32, 33
    -   截屏, 36, 37
    -   垂直消隐, 34, 35
-   PUPIL数据, 198
-   瞳孔大小数据, 198
-   追踪任务, 138, 142, 143
-   Pygame
    -   显示 (见 显示模块, Pygame)
    -   显示模块, 67
    -   实验任务, 84
    -   功能模块, 66
    -   安装, 66
    -   库, 66
    -   多媒体库, 84
    -   PsychoPy, 65
    -   Python包装器, 65
    -   任务 (见 Posner线索任务)
    -   对时间敏感的实验任务, 65
-   pygame.event.get()函数, 72
-   Pygame事件
    -   事件代码, 72
    -   JOYBUTTONDOWN, 71
    -   KEYDOWN事件, 71
    -   MOUSEMOTION, 71
    -   入队, 71
    -   QUIT事件, 71
-   Pygame模块, 66
    -   绘图模块, 73, 75
    -   字体模块, 75, 77
    -   图像模块, 77
-   Pylink
    -   校准, 180-195
    -   命令, 163, 165
    -   自定义核心图形, 180-195
    -   错误处理, 102
    -   眼动追踪系统 (见 EyeLink眼动追踪系统)
    -   自由观看 (见 自由观看任务)
    -   函数, 105, 172
    -   pylink.EyeLink()命令, 91
-   Pylink安装
    -   EyeLink开发者套件, 87
    -   "install_pylink.py"脚本, 87, 88
    -   手册, 88, 89
    -   使用pip, 89
-   Pylink库, 89, 224
-   pylink.openGraphics(), 181
-   pylink.openGraphicsEx(), 181, 183
-   Pylink writeIOPort()函数, 178, 179
-   Python, 203, 210, 212, 214, 223
    -   控制流 (见 控制流, Python)
    -   发行版, 2
    -   函数, 20
    -   安装, 2
    -   解释型语言, 4
    -   模块安装, 3, 4
    -   输出, 21-24
-   Python图像库 (PIL), 174, 194
-   Python解释器, 4
-   Python模块, 25
-   Python包索引 (PyPI), 3
-   Python脚本, 6, 7
-   Python shell, 4, 5

### R

-   Range()函数, 18
-   re.findall()函数, 210, 211
-   re.search()函数, 216
-   兴趣区 (ROIs), 112
-   寄存器, 177
-   正则表达式, 209-211
-   分辨率, 199
-   分辨率数据, 217
-   run_trial()函数, 53, 63

### S

-   眼跳偏移事件 (ESACC), 162
-   眼跳起始事件 (SSACC), 162
-   眼跳, 86, 145, 221
-   眼跳适应任务, 145
-   样本访问命令
    -   (link_sample_data) 控制, 151
    -   getHREF(), 149
    -   getLeftEye()/getRightEye(), 148
    -   getNewestSample()函数, 148
    -   getPupilSize(), 149
    -   getRawPupil(), 149
    -   trackerTime(), 152
-   扫视路径, 204, 205, 208, 212, 220, 221, 223
-   屏幕像素, 32, 33
-   屏幕单位, 32
-   脚本编辑器, 6, 7
-   语义, 222
-   set_image_palette()方法, 194
-   集合, 12
-   setup_cal_display(), 192
-   setup_image_display()函数, 193
-   形状, 38–40
-   西蒙效应
    -   数据记录方法, 61
    -   定义, 56
    -   实验数据, 62
    -   for循环, 63
    -   gui模块, 62
    -   库和模块, 59
    -   map函数, 61
    -   概述, 56
    -   被试信息, 61
    -   伪随机化, 62
    -   run_trial()函数, 60
    -   屏幕像素, 60
    -   脚本, 56
    -   目标刺激, 59
    -   试次参数, 59, 60
-   正弦运动模式, 142
-   声音, 66
-   SR Research EyeLink® 眼动仪, 86
-   注视开始 (SFIX), 156
-   眼跳开始 (SSACC), 156
-   状态寄存器, 177
-   字符串方法join(), 61
-   字符串方法split(), 204, 207–209
-   字符串, 8, 9
-   斯特鲁普任务
    -   自定义图形, 校准, 129, 130
    -   DISPLAY_COORDS消息, 130
    -   示例脚本, 125
    -   IMGLOAD消息, 131
    -   不一致试次, 125
    -   标记关键试次事件的消息, 132, 133
    -   被试, 125
    -   PsychoPy脚本, 125
    -   记录状态消息, 131
    -   试次变量消息, 131, 132
    -   TRIALID和TRIAL_RESULT消息, 130

### T

-   TARGET_POS消息, 123, 124, 143
-   晶体管-晶体管逻辑 (TTL), 177–180
-   试次
    -   定义, 52
    -   事件处理, 52
    -   眼动追踪实验, 52
    -   问题, 52
    -   迭代, 54
    -   参数, 53
    -   伪代码, 53
    -   随机顺序, 53
    -   循环使用, 56
    -   run_trial函数, 53
-   试次控制方法, 55
-   试次变量管理器, 132
-   试次变量, 111–113
-   试次变量值编辑器, 112
-   TRIAL_RESULT消息, 108–110
-   TRIALID消息, 108–110
-   Try语句, 103
-   元组, 10, 11
-   二维高斯分布, 217, 220

### U

-   用户自定义消息, 102

### V

-   垂直消隐, 34, 35
-   VFRAME消息, 120, 137
-   基于视频的眼动仪
    -   相机滤光片, 86
    -   角膜反射 (CR), 86
    -   注视位置, 86
    -   操作, 86
    -   工作原理, 86
-   视角计算, 32
-   视角单位, 32
    -   visual.GratingStim(), 40, 41, 43
-   视觉刺激, PsychoPy
    -   光圈, 45, 47
    -   GratingStim, 40, 41, 43
    -   形状, 38–40
    -   TextStim, 43
    -   visual.TextStim()
        -   字体和字体文件, 44
        -   参数, 43
        -   从右到左的文本, 44
        -   文本刺激, 43
        -   换行宽度, 45
-   "!V VFRAME"命令, 137

### W

-   "waitForStart"参数, 52
-   waitKeys()函数, 83
-   可穿戴式眼动仪, 224
-   While循环语句, 17
-   write()方法, 22
-   writeIOPort()函数, 178

### Z

-   Zip()函数, 18
