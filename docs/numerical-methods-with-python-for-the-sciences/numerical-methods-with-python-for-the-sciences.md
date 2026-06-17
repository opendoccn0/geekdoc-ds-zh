
# Python 科学计算数值方法


# 致谢

感谢威廉·伍德和萨米·史密斯抽出时间阅读和编辑了文本的大部分内容。也感谢我的学生，哈莉·布洛克、艾米丽·梅希根和凯西·拉米，在他们学习本课程时指出了书中的错误。


# 1 引言

在指导本科生研究项目多年后，很明显，最受欢迎的项目本质上是应用型的。同样真实的是，大多数“现实世界”的问题无法被显式地解决。也就是说，我们无法找到一个简洁、整齐的公式来解决问题。因此，我们必须使用数值技术来确定所关注问题解的近似值。这些技术通常要求我们重复一个过程数百或数千次，以使近似值“足够接近”实际解，或者使近似值演化到所需的时长。除了这种重复过程，我们还经常需要处理大量数据或操作大型矩阵以得出解决方案。为了解决数学和科学中出现的问题，我们经常需要开发和实现一个*算法*。算法是用于解决问题的过程定义。通常，算法以一系列需要遵循的步骤来呈现，以得出解决方案。在本书中，我们介绍了一些用于解决科学问题的基本思想和方法。一些最常见的挑战包括：

-   定位函数极值的需求；
-   求解大型线性系统的需求；
-   求解微分方程（或微分方程组）的需求；
-   基于样本对总体做出推断的需求（推断统计学）；
-   为一组数据找到“最佳”线性模型的需求（线性回归）；以及
-   对对象进行分类的需求（逻辑回归和神经网络）。

此外，从数学的角度来看，我们需要能够分析函数，例如：

-   绘制函数图像；
-   求函数的导数并绘制其图像；
-   计算函数的定积分。

本书在某种程度上涵盖了所有这些问题。本书面向已修过一学期微积分的数学和科学学生。我们将从入门级别来探讨主题。因此，我们将不得不排除数值方法研究中可用的许多丰富理论。我们的目标是向学生介绍可用的方法类型以及激发这些方法的基本思想。通常，存在比我们涵盖的更先进（且更高效）的方法。然而，我们旨在教授学生在计算背景下“如何”处理问题。如果学生希望更深入地研究某个主题，我们提供了进一步学习的途径。

为了介绍这些技术和方法，我们使用Python编程语言。因此，除了学习数值方法，学生还将学习如何使用Python编程。它是一种强大的语言，对所有人免费可用（因为它是开源的）。本书首先讨论了一些我们必须能够使用编程语言完成的基本任务。这些任务包括：

-   使用Python进行算术运算；
-   定义和绘制函数图像；
-   操作矩阵。

一旦在Python语言的背景下讨论了这些相当基础的概念（第2、3和4章），我们接着将讨论更高级的数值方法，并将其应用于科学场景。

## 数据文件

文本中使用的数据文件可从以下地址获取：

https://www.degruyter.com/document/isbn/9783110776645/html

或通过联系作者 wmiles@stetson.edu。

# 2 Python 的基本操作

## 2.1 获取 Python

Python 编程语言可以通过多种途径获取。快速的网络搜索会显示许多网站，学生可以从这些网站下载并安装该语言。由于可能性众多，我们不打算定义具体的安装过程。我们依赖学生自行查找并安装该语言。学生应确保安装 Python 3 版本，因为 Python 2 未来将不再受支持。在本教材中，我们使用的是 Python 3.8 版本，读者应意识到该语言在持续更新，有时随着新版本的发布，方法和语法会被修改或移除。截至本文撰写时（2022年11月），Python.org 和 ActiveState.com 等网站一直是可靠的来源。除了语言本身，大多数学生会发现拥有一个语言编辑器很有帮助。在为本书编写代码时，我们使用了来自 www.jetbrains.com 的 PyCharm 作为编辑器，但也有许多优秀的编辑器可供选择。在继续学习以下内容之前，学生应安装 Python 语言和所选的语言编辑器（通常先安装 Python，然后安装编辑器）。

## 2.2 加法、减法、乘法和除法

一旦安装了 Python，我们的第一个目标是能够执行简单的算术运算。这相对简单直接。那么，让我们打开一个新文件。我们将使用 PyCharm 作为编辑器，但你可以选择使用不同的编辑器。我们建议编辑器能将 Python 识别为语言。诸如命令高亮和自动补全以及自动缩进等功能非常有帮助。

大多数算术运算如预期的那样。例如，要将 3 和 5 相加，我们只需输入 '3 + 5'。其他运算的示例类似：

| 运算 | 表达式 |
| :--- | :--- |
| 加法： | 3 + 5 |
| 减法： | 3 - 5 |
| 乘法： | 3 * 5 |
| 除法： | 5/3 |

代码：

```
# Chapter 2:
# 2.1,Arithmetic
```

https://doi.org/10.1515/9783110776645-002

```
# Addition, Subtraction, Multiplication, Division

3+5
3-5
3*5
5/3
```

如果我们运行包含这些命令的程序，看起来似乎什么都没有发生。我们会得到消息“Process finished with exit code 0。” Python 实际上执行了请求的操作，但我们没有要求查看结果。查看结果最简单的方法是使用 *print* 命令。为了创建显示这些结果的程序，我们按如下步骤进行。

我们需要将命令写入一个 *程序* 或 *脚本* 中。*程序* 是由语言（本例中为 Python）编译器或解释器按顺序执行的命令列表。编译语言和解释语言之间存在差异，但就我们的目的而言，这种差异并不重要。我们在语言编辑器中编写命令。

当我们第一次打开 PyCharm 时，会被要求打开一个现有项目或创建一个新项目。我们将创建一个名为 *NumMethodProject* 的新项目。学生可以选择不同的名称。这将生成一个如下所示的编辑器窗口。

![](img/92e57e43727f6e464250ba24b0c885cd_15_0.png)

然后，我们使用 *File* → *New* → *Python File* 创建一个新的 Python 文件。

![](img/92e57e43727f6e464250ba24b0c885cd_16_0.png)

我们将文件命名为 *NumMethod*。

![](img/92e57e43727f6e464250ba24b0c885cd_16_1.png)

最后，我们可以在程序中输入命令。

![](img/92e57e43727f6e464250ba24b0c885cd_17_0.png)

现在，我们可以使用 ▷ 运行代码。

![](img/92e57e43727f6e464250ba24b0c885cd_17_1.png)

然后，我们选择要运行的程序。

![](img/92e57e43727f6e464250ba24b0c885cd_18_0.png)

结果，程序运行，输出显示在编辑器窗口的下方窗格中。退出代码‘0’表示程序已执行（运行）且没有错误。如果给出了一个代码，则该代码对应于特定的错误条件，表明我们需要以某种方式修正代码。

![](img/92e57e43727f6e464250ba24b0c885cd_18_1.png)

第一个示例展示了截图。然而，从现在开始，我们将分别列出代码和输出，而不实际显示屏幕截图。我们可以在项目中创建任意数量的文件（使用与刚才相同的方法）。

请注意，我们可以通过在行首添加 # 字符在 Python 中提供注释。*注释* 是在程序运行时不执行的行，而是为程序员提供信息和上下文。通常，注释行指示程序（或程序的一部分）打算做什么。它们对于向将来可能使用或修改代码的其他程序员解释代码非常有帮助。如果我们希望将多行作为注释，可以用三个单引号开始一个注释块。在三个引号之后出现的所有行都被视为注释，直到遇到另一组三个引号。因此，前面程序的前四行（注释行）也可以写成如下形式：

```
'''
Chapter 2:
2.1,Arithmetic

Addition, Subtraction, Multiplication, Division
'''
```

## 2.3 幂运算

幂运算的表示方式与我们预期的略有不同。要将一个数提升到某个幂，我们使用 ** 作为运算符。因此，5³ 表示为 5**3。

```
print(5**3)
```

输出应如下所示。

```
125

Process finished with exit code 0
```

参见练习 1。

## 2.4 显示输出

在前面的示例中，使用了 print 命令来显示操作的结果。然而，很多时候我们希望以特定的方式显示输出。例如，考虑以下脚本：

```
print(1/3)
```

**输出：**
0.3333333333333333

Process finished with exit code 0

虽然输出是正确的，但很少需要将三分之一表示到 13 位小数。因此，我们希望格式化输出使其在视觉上更美观（而不影响结果的值）。此外，通常有多个结果需要显示。

我们可以通过使用逗号分隔要打印的各个项目来修改 print 语句以打印多条信息。请注意，在以下示例中，要打印的第一个对象是一个字面字符串（即字符列表），'3+5 ='。字符串按原样打印，后跟 3 + 5 的值。

```
print('3+5 =', 3+5)
```

**输出：**
3+5 = 8

Process finished with exit code 0

我们可以通过在 Python 中使用 .format() 函数来格式化输出，使其更具可读性。可以应用于 .format 方法的选项有很多，但对我们来说最常见的选项是允许我们固定要显示的小数位数。假设我们希望将 2/3 打印到四位小数。我们可以使用以下代码来实现。

```
print('The value of 2/3 to four decimal places is {:.4f}.'.format(2/3))
```

输出如下：

**输出：**
The value of 2/3 to four decimal places is 0.6667.

在这行代码中，我们希望显示的字符串用单引号括起来。花括号以及冒号表示将在格式部分提供一个参数，而 .4f 强制生成的浮点数显示到四位小数。我们可以有多个参数。假设圆的半径为 4。以下示例使用各种格式选项打印半径和圆的面积。回顾一下，圆的面积由 A = πr² 给出。我们使用 3.14 来近似 π。

代码：

```
print('The radius is {}, and the area is {:.3f}.'.format(4.0, 3.14*4**2))
```

输出：

The radius is 4.0, and the area is 50.240.

在这种格式中，半径的值是格式列表中的第一个值。因此，它与语句字符串部分中的第一对花括号相关联。半径按格式列表中给出的值（4.0）打印，因为花括号内没有包含格式规范。面积是格式列表中的第二个值。面积显示到三位小数。我们将此格式语句与下面的语句进行对比，以进一步演示格式结构的使用。

代码：

```
print('The radius is {:.2f}, and the area is {:.5f}.'.format(4.0, 3.14*4**2))
```

输出：

The radius is 4.00, and the area is 50.24000.

在这种情况下，半径显示两位小数，因为格式规范现在包含 .2f，而面积使用五位小数，如规定所示。

参见练习 2。

## 2.5 练习

1. 使用 Python 计算以下表达式：
    (a) $\frac{4.1^2 - 4^2}{3}$
    (b) $(3 + 2)^3(5 - 1)^4$
2. 回顾球体的体积公式为 $V = \frac{4}{3}\pi r^3$。对于半径为 4.23 cm 的球体，使用格式结构输出句子：“The radius is 4.23 and the volume is xx.xxx.”，其中体积根据公式计算（并替换 xx.xxx）。令 $\pi$ 近似为 3.14。

# 3 函数

## 3.1 指数、对数与三角函数

我们已经了解了如何使用 `**` 运算符进行幂运算。那么计算像 $e^3$ 这样的值呢？有多种方法可以实现，但每种方法都需要我们让 Python 使用一组不属于核心语言的工具。这样一组工具被称为*库*或*包*。要访问该包，我们使用 *import* 命令。至少有两个包包含计算 $e^3$ 所需的工具：*math* 包和 *numpy* 包。在 *math* 包中，有一个名为 *e* 的方法或对象，它代表我们熟知的数字 $e$。要访问该对象，我们使用 *math.e*。*import* 语句用于使该包对 Python 可用。请参见以下代码。

```python
import math
print(math.e)
print(math.e**3)
```

这将显示以下内容：

```
2.718281828459045
20.085536923187664

Process finished with exit code 0
```

因此，现在我们可以访问 $e$ 的值，并可以根据需要使用它。我们可以通过 *math.e**3* 获得 $e^3$ 的值。*math* 包还包含一个名为 *.exp* 的方法，代表指数函数。因此，*math.exp(3)* 也会给出 $e^3$，如下所示。

```python
import math
print(math.e)
print(math.e**3)
print(math.exp(3))
```

```
2.718281828459045
20.085536923187664
20.085536923187668

Process finished with exit code 0
```

https://doi.org/10.1515/9783110776645-003

或者，我们可以使用名为 *numpy* 的库来代替 math 库。Numpy 有一个名为 *exp* 的方法，可以使用命令 *numpy.exp(x)* 计算 $e^x$。因此，$e^3$ 可以通过以下代码找到。

```python
import numpy
print(numpy.exp(3))
```

输出：
```
20.085536923187668

Process finished with exit code 0
```

对数函数类似。例如，要计算 ln(5)，我们可以使用 *math.log(5)* 或 *numpy.log(5)*，具体取决于我们选择导入哪个库。请注意，在这两个包中，“log”表示“ln”而不是以 10 为底的对数。根据我们的经验，我们倾向于比 math 库更频繁地使用 numpy。

Numpy 和 math 包都提供三角函数。角度度量假定为弧度。假设我们希望打印标准角度 0、$\frac{\pi}{6}$、$\frac{\pi}{4}$、$\frac{\pi}{3}$ 和 $\frac{\pi}{2}$ 的正弦和余弦值表。

```python
#print a table of trig values
import numpy
print("angle |{:>5} |{:>5} |{:>5} |{:>5} |{:>5} |".format(\
    '0','π/6','π/4','π/3','π/2'))
print('-----------------------------------------')
print("cos(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|".format(\
    numpy.cos(0),numpy.cos(numpy.pi/6),numpy.cos(numpy.pi/4),\
    numpy.cos(numpy.pi/3),numpy.cos(numpy.pi/2)))
print("sin(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|".format(\
    numpy.sin(0),numpy.sin(numpy.pi/6),numpy.sin(numpy.pi/4),\
    numpy.sin(numpy.pi/3),numpy.sin(numpy.pi/2)))
```

输出：
```
angle |    0 | π/6 | π/4 | π/3 | π/2 |
-----------------------------------------
cos(x)|1.0000|0.8660|0.7071|0.5000|0.0000|
sin(x)|0.0000|0.5000|0.7071|0.8660|1.0000|

Process finished with exit code 0
```

图 3.1：三角函数值表。

从这段简短的代码中可以学到几点。首先，第 3 行使用了一个字符串格式化参数来固定输出的宽度。符号 {:>5} 表示一个宽度为五个字符的字符串字段。这使得表格能够垂直对齐，因为打印了更多行。要打印 π 符号，我们使用了代码 \u03C0。符号的代码可以很容易地在网上找到。在撰写本文时，许多有用的代码可以在这里找到：

https://pythonforundergradengineers.com/unicode-characters-in-python.html

第 3、6、7、9 和 10 行末尾的 \ 表示命令延续到下一行。如果行变得很长，这允许更可读的代码。最后，可以看到整个代码中使用了 numpy.sin()、numpy.cos() 和 numpy.pi 方法。

参见练习 1。

## 3.2 变量

使用计算机语言时，我们需要能够存储值以备将来使用。我们使用*变量*来实现这一点。在数学中，我们习惯于使用像 *x* 和 *y* 这样的变量。在编程中，使用更具描述性的变量名很常见。变量名不能以数字开头，虽然可以使用下划线字符，但大多数特殊字符不允许出现在名称中。否则，变量几乎可以命名为任何东西。例如，在数学中，我们倾向于使用 *h* 或 *h(x)* 来表示高度变量，但在 Python（或大多数计算机语言）中，人们可能会使用整个单词 *height* 作为变量名。因此，不会对变量代表什么产生混淆。从这个意义上说，程序员使用变量和函数名的方式比数学家更明确、更有意义。在本文中，使用了三种主要类型的变量，即：

- 浮点数
- 整数
- 字符串

浮点变量是可以保存小数的变量，而整数变量只期望纯整数。在需要时使用浮点变量很重要。

如果一个变量被赋予一个整数值（没有小数点），那么 Python 会假设该变量是整数变量。在 Python 3 中，如果涉及整数变量的算术运算自然不会产生整数，那么 Python 会将结果转换为浮点类型。这种转换并非所有编程语言都如此，因此必须注意所使用变量的类型。

考虑以下内容：

```python
Code:
1  r = 4
2  print(type(r))
3  q = 3
4  print(type(q))
5  a = r/q
6  print(a)
7  print(type(a))
```

```
Output:
<class 'int'>
<class 'int'>
1.3333333333333333
<class 'float'>
```

请注意，r、q 和 a 都是此代码中的变量。我们使用 type 命令来查看变量中存储了什么类型的内容。由此我们看到，虽然 r 和 q 都是整数类型变量，但 r/q 的结果是非整数。幸运的是，Python 识别这一点并将 a 赋值为浮点变量。

保存字符（或文本）的变量称为字符串变量。以下是一些示例代码。

```python
Code:
1  x = 'Will Miles'
2  print(x)
```

在此代码中，x 保存字符串 Will Miles。字符串必须用单引号或双引号括起来。当我们运行代码时，会给出以下输出。

```
Output:
Will Miles
```

有许多方法可用于字符串。也许令人惊讶的是，我们可以通过计数来添加字符串和乘以它们。这些操作的结果通过以下示例显示。

```python
Code:
1  fname = 'Will'
2  lname = 'Miles'
3  name = fname+lname
4  print(name)
```

**输出：**
```
WillMiles
```

字符串相加导致第二个字符串附加到第一个字符串的末尾。这种组合称为连接。请注意，相加的字符串之间没有添加空格。如果我们想要一个空格，我们可以向 fname 添加一个空格，或者在表达式中显式添加一个空格：

```python
name = fname + ' ' + name
```

将字符串乘以非负整数会创建指定数量的字符串副本并连接起来，如下所示。

```python
**Code:**
1 fname = 'Will'
2 name = 4*fname
3 print(name)
```

**输出：**
```
WillWillWillWill
```

字符串在官方上是字符的*列表*。列表将在本文后面更详细地讨论，但我们可以如下访问字符串变量的部分内容。考虑以下代码。

```python
**Code:**
1 coursename = 'Scientific Computing'
2 print(coursename[3])
3 print(coursename[0:10])
4 print(coursename[11:])
```

**输出：**
```
e
Scientific
Computing
```

请注意，coursename[3] 给出字符串的第四个字符。这是因为 Python 从 0 开始计数。当我们写 coursename[0:10] 时，我们要求列表中的一个范围，从第 0 个元素开始，到第 9 个元素结束。因此，[0:10] 表示从 0 到 10，不包括 10。类似地，coursename[11:] 请求 coursename 的元素，从第 11 个元素开始，一直持续到列表的末尾（在这种情况下是字符串）。这种冒号表示法允许我们根据需要访问字符串或列表的部分内容。

与字符串相关的另一个常见任务是在另一个字符串中查找特定字符串。这可以通过 `.find` 属性来完成。我们使用以下结构：

```
variable name.find('characters to search for')
```

以下代码检查字符串 `'Comp'` 是否存在于由 `coursename` 定义的字符串中。然后尝试在 `coursename` 中查找字符串 `'not'`。

```
Code:
1  coursename = 'Scientific Computing'
2  a = coursename.find('Comp')
3  print(a)
4  b = coursename.find('not')
5  print(b)
```

```
Output:
11
-1
```

当找到字符串时，返回子字符串起始位置的索引。也就是说，`'Comp'` 从 `coursename` 的第十一个元素开始。然而，如果未找到字符串，该方法返回值 -1。稍后介绍控制结构时，我们将看到如何利用这些信息。`.find` 方法区分大小写。也就是说，如果我们搜索的是 `'comp'` 而不是 `'Comp'`，该方法将返回 -1。如果希望忽略大小写，我们可以在搜索字符串之前使用字符串方法 `.upper` 将字符串转换为大写。

```
Code:
1  #use upper case to ignore case sensitivity
2  coursename = 'Scientific Computing'
3  # convert string to upper case
4  Ucourse = coursename.upper()
5  print(Ucourse, coursename)
6  #search for the uppercase of 'comp'
7  a = Ucourse.find('comp'.upper())
8  print(a)
```

```
Output:
SCIENTIFIC COMPUTING Scientific Computing
11
```

Process finished with exit code 0

检查前面的代码，我们看到在第 4 行，`coursename` 的内容被转换为全大写字母。在第 5 行打印转换后的字符串 `Ucourse` 和原始名称时，我们看到原始变量内容并未改变。在第 7 行，搜索的是大写字符串中的大写子字符串。因此，由于所有字母都是大写的，所以没有大小写敏感性。

还有许多其他字符串方法可用。本质上，如果你想对字符串进行操作，第一步应该是在搜索词中包含 'Python' 来搜索你想做的事情。很可能在返回的内容中已经包含了相应的方法。

参见练习 2–4。

## 3.3 定义和使用数学函数

我们已经看到，Python 通过 `math` 和 `numpy` 库提供了许多数学函数（包括三角函数、指数函数和对数函数）。然而，我们通常希望定义自己的函数，并能够方便地调用它们。在 Python 中，我们可以使用 `def` 结构来实现这一点。假设我们希望定义并使用函数 $f(x) = 3x^2 - 2x + 1$。我们将从使用以下代码定义函数开始。

```
Code:
1 def f(x):
2     y = 3.0*x**2-2.0*x+1.0
3     return y
```

代码以 `def` 命令开头，后跟函数名。我们可以为函数选择任何名称。通常，与变量名类似，函数名倾向于表明函数的目的。在这个例子中，函数名是 `f`。函数名之后是函数计算其值或执行任务所需的输入列表。在这个例子中，函数 `f` 需要一个 `x` 的值来计算函数值。在这个例子中，函数值存储在变量 `y` 中。最后，我们必须返回 `y` 的值。`def` 声明后的缩进很重要。所有在 `def` 下缩进的代码行都是函数定义的一部分。一旦缩进结束，函数就完成了。`return` 是必需的，因为定义的函数具有所谓的局部作用域。这意味着在定义的函数内使用的变量和值仅对该函数可知。因此，如果主程序引用在函数内定义的变量，很可能会发生错误。例如，考虑以下代码。

# 3 函数

```
Code:
1  #defining functions
2  x = 3
3  def f(x):
4      y = 3.0*x**2-2.0*x+1.0
5      return y
6
7  print(y)
```

程序首先将 `x` 定义为 3。然后像之前一样定义函数 `f`。然而，当代码尝试打印 `y` 时，遇到了错误。

```
Output:
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/BookCodeChap3.py", line 75, in <module>
    print(y)
NameError: name 'y' is not defined

Process finished with exit code 1
```

这是因为函数定义中定义的 `y` 变量仅限于该函数。因此，“主线”程序不承认 `y` 是一个已定义的变量。这种局部作用域允许我们在需要时重用变量名，即我们仍然可以在主线中定义一个变量 `y`，而不会影响函数定义内使用的变量。此外，将 `x` 定义为 3 对函数没有意义。变量 `x` 是在函数定义之外定义的；因此，函数不知道 `x` 的值。

要使用（或调用）该函数，我们使用函数名并提供必要的参数。例如，可以像往常一样使用 `f(x)` 表示法来计算函数值。例如，如果我们想知道 `x = 3` 时 `f` 的值，我们将计算 `f(3)`。我们可以在 Python 中按如下方式执行此操作。

```
Code:
1  #defining functions
2  def f(x):
3      y = 3.0*x**2-2.0*x+1.0
4      return y
5
6  y = f(3)
7  print('f(3)=',y)
```

输出显示如下。

**Output:**
f(3)= 22.0

Process finished with exit code 0

作为另一个演示函数作用域问题的例子，请考虑以下代码。

```
python
#defining functions
def f(x):
    y = 3.0*x**2-2.0*x+1.0
    return y

y = 10
print('f(3)=',f(3))
print('y=',y)
```

**Output:**
f(3)= 22.0
y= 10

Process finished with exit code 0

请注意，`y` 在函数和主线程序中都被使用。当调用函数时，它不会改变主线中存在的 `y` 的值。

**参见练习 5–6。**

## 3.4 从键盘获取输入

通常，我们希望程序向用户请求输入。例如，我们可能希望输入圆的半径值，并让 Python 计算圆的面积。我们可以通过 `input` 命令来实现此输入。该命令使用以下语法：

```
python
variable_name = input('prompt string')
```

输入以字符串形式接收。因此，如果我们希望将输入用作数字，必须将字符串转换为可用的数字。我们可以通过简单地获取输入并对其应用所需的类型来实现。考虑以下代码，它提示输入圆的半径，计算相应的面积，并显示结果。

```
Code:
1 import numpy as np
2 radius_str = input('Enter the radius: ')
3 #convert the radius to a floating point value
4 radius = float(radius_str)
5 #compute the area, A = pi*r^2
6 area = np.pi*radius**2
7 print('The area of a circle with radius {:.3f} cm is {:.3f}\n8 square cm'.format(radius, area))
```

提示在代码的第 2 行发出，输入的数字（默认情况下作为字符串）在第 4 行转换为浮点变量。在这个小代码中，我们应该认识到一些问题。首先，如果用户输入的不是数字，在第 4 行尝试将输入的文本转换为数字时很可能会发生错误。有办法检查输入是否有效，但我们目前不讨论这一点。就我们的目的而言，我们希望开发能帮助我们解决问题的代码。因此，我们只需认识到在输入数据时需要小心。另外，在第 1 行，注意 `numpy` 被导入为 `np`。这允许我们在访问 `numpy` 包的元素时（如第 6 行所示）输入 `np` 而不是 `numpy`。示例输出如下所示。

```
Output:
Enter the radius: 4.2
The area of a circle with radius 4.200 cm is 55.418 square cm

Process finished with exit code 0
```

参见练习 7–8。

## 3.5 绘制函数图形

为了处理函数，我们经常希望看到其图形。因此，我们将注意力转向使用 Python 生成函数图形的任务。为此，我们创建一个 `x` 值列表，并使用定义的函数计算相应的 `y` 值列表。我们使用另一个名为 `matplotlib` 的库来生成图形。绘图方法位于 `matplotlib` 的一个名为 `pyplot` 的子模块中。因此，我们可以只导入该部分库，以节省一些内存并减少调用方法所需的输入量。

要创建一个x值的列表，Python提供了多种选择。标准列表（或数组）就是用方括号括起来、用逗号分隔的项目列表。在下面的代码中，x和y都是Python中的标准列表。请注意，x是一个整数列表，而y是一个混合类型的列表：包含一些整数、一个浮点数和三个字符串。

```
Code:
1  #Python列表
2  x = [1,2,3,4]
3  print('x=',x)
4  y = [1,'a',3.14,'c','will']
5  print('y=',y)
```

运行代码后，将显示以下内容。

```
Output:
x= [1, 2, 3, 4]
y= [1, 'a', 3.14, 'c', 'will']

Process finished with exit code 0
```

就像处理字符串一样，我们可以使用方括号来访问列表。因此，x[1]的值将是2（同样，因为Python从0开始计数），而y[4] = 'will'。我们也可以像之前处理字符串那样，使用冒号表示法来访问列表的部分内容。

假设我们希望绘制函数 f(x) = x^2 在 x = 0 到 x = 5 之间的图像。要在Python中实现这一点，我们需要一个x值的列表和一个对应的y值列表。因此，让我们将x的列表定义为

```
x = [0,1,2,3,4,5].
```

那么对应的y列表将是

```
y = [0,1,4,9,16,25].
```

现在我们想要绘制这些点并将它们连接起来。这就是我们将使用`matplotlib`包的地方。绘制这些点的代码如下。

```
Code:
1  #绘制函数图像
2  import matplotlib.pyplot as plt
3  x = [0,1,2,3,4,5]
4  y = [0,1,4,9,16,25]
5  plt.plot(x,y)
6  plt.show()
```

在第1行，我们导入了`matplotlib`包中包含的绘图函数。注意，我们导入了所需的模块并将其命名为`plt`。这使我们能够使用这个缩写名称来引用该库，节省了一些输入。第2行和第3行定义了要绘制的函数图像上的点。第4行实际创建了绘图，但没有显示它。最后，第5行显示了绘图。在第4行和第5行中，‘plt’引用了导入的绘图函数库。我们使用点表示法来指明我们希望使用该库中的哪个方法。运行此代码后，我们应该会看到以下图表。

![](img/92e57e43727f6e464250ba24b0c885cd_33_0.png)

记住要包含`plt.show()`非常重要。没有它，看起来就好像什么都没有计算出来。我们还可以包含图表的许多其他属性。我们可以在坐标轴或整个图表上放置标题，可以更改绘图样式，还可以根据需要添加网格。请看下面的代码。

```
Code:
1 #绘制函数图像
2 import matplotlib.pyplot as plt
3 x = [0,1,2,3,4,5]
4 y = [0,1,4,9,16,25]
5 plt.plot(x,y,'b*-',label='f(x)=x^2')
6 plt.xlabel('x-axis')
7 plt.ylabel('y-axis')
8 plt.title('Big Title')
9 plt.grid()
10 plt.show()
```

该代码应生成以下图表。

![](img/92e57e43727f6e464250ba24b0c885cd_34_0.png)

前面的代码中包含了许多新属性。在第5行，一些绘图选项被包含在`plot`命令中。字符串'b*-'被称为格式字符串，表示将使用蓝色线连接数据点。此外，实际的数据点将用星号标记。第5行的`label`属性允许我们为这个绘图应用一个描述，$f(x) = x^2$，这样我们就可以根据需要包含图例。第6行和第7行说明了如何向绘图添加坐标轴标题，第8行允许添加一个整体标题。最后，第9行为绘图显示了一个绘图网格。

我们还可以在同一组坐标轴上包含另一个绘图，并为图表添加图例。假设我们希望在当前绘图中添加导数 $f'(x) = 2x$ 的图像。我们可以使用相同的$x$值列表，但我们需要一个新的$y$值列表。在下面的代码中，我们使用$z$来存储对应于$2x$的$y$值列表。因此，$z=[0, 2, 4, 6, 8, 10]$。然后，执行另一个绘图命令。

```
Code:
1 #绘制函数图像
2 import matplotlib.pyplot as plt
3 x = [0, 1, 2, 3, 4, 5]
4  y = [0,1,4,9,16,25]
5  z = [0,2,4,6,8,10]
6  plt.plot(x,y,'b*-',label='f(x)=x^2')
7  plt.xlabel('x-axis')
8  plt.ylabel('y-axis')
9  plt.title('Big Title')
10 plt.grid()
11 plt.plot(x,z,'b--',label="f'(x)=2x",c='0.45')
12 plt.legend()
13 plt.show()
```

图表现在看起来如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_35_0.png)

在第11行，我们使用了另一种颜色属性。属性`c='0.45'`允许我们以灰度进行绘图。变量`c`可以取0到1之间的任何数字，其中0表示颜色为黑色，1表示白色。中间的值会相应地将颜色设置为某个灰度级别。因此，该曲线将以灰色阴影绘制，使用虚线且没有数据标记。图例放置在第12行。完整的绘图选项列表可以在`matplotlib`的文档中找到：

https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html

**参见练习9–10。**

虽然前面的例子成功地绘制了 $y = x^2$ 在 $x = 0$ 到 $x = 5$ 之间的图像，但图表有明显的拐角，而且我们必须手动输入所有点，而不是使用实际函数来计算$y$值。因此，我们希望找到一种方法，在图表上包含多得多的点（使图表更平滑），并且我们希望定义函数并在Python中使用它，而不是手动计算值。假设我们希望使用间隔为0.1单位的$x$值。那么，我们将得到一个如下所示的列表：

$x = [0, 0.1, 0.2, 0.3, \dots, 5]$。

我们可以输入这51个数字的列表，但这在某种程度上违背了使用计算机的目的。幸运的是，`numpy`库包含一个可以完全做到这一点的方法。我们可以使用一个名为`arange(start, stop, step)`的方法来生成一个`numpy`列表。该方法接受三个参数：

- **start**：所需数字范围中的第一个数字；
- **stop**：列表结束的数字（它不包含在列表中）；
- **step**：列表中每对数字之间的间隔

请看以下代码。

```
python
import numpy as np
x = np.arange(0, 5, 1)
print('x=', x)
```

在第1行，我们将`numpy`库导入为`np`。然后我们将一个值列表赋给`x`，从0开始，到5结束，间隔为1。但是，请注意5不包含在内。程序产生的输出如下所示。

```
Output:
x= [0 1 2 3 4]

Process finished with exit code 0
```

如果我们希望5包含在列表中，那么“结束”值必须大于5。让我们将5改为5.1。现在$x$如下所示。

```
Output:
x= [0. 1. 2. 3. 4. 5.]

Process finished with exit code 0
```

现在，5包含在列表中。此外，所有数字现在都使用了小数点。这是因为，当Python解释器遇到“5.1”时，它假定现在允许并期望使用浮点数。

因此，要获得0到5之间的51个点的列表，我们需要
`x = np.arange(0, 5.1, 0.1)`。一般来说，如果我们希望构造一个从a开始到b结束（包括b）、步长为dx的列表，那么我们应该将步长加到结束值上。因此，命令将如下所示：

```
x = np.arange(a, b+dx, dx)
```

现在我们希望用相关的y值填充另一个列表。为此，我们可以定义感兴趣的函数，并使用它来评估x列表中所有值的函数值。执行此操作的代码如下。

```
Code:
1 import numpy as np
2 def f(x):
3     y = x**2
4     return y
5
6 x = np.arange(0, 5.1, 0.1)
7 print('x=', x)
8 y = f(x)
9 print('y=', y)
```

虽然我们几乎可以在代码中的任何地方定义函数，但通常将函数定义放在代码的顶部。这样，我们可以确保在程序逻辑开始之前所有函数都已定义。第2-4行定义了函数 f(x) = x²。第6行设置x值列表，第7行打印该列表。一旦我们知道一切正常，我们就会想要删除打印语句，因为列表很长，显示需要很多行。在第8行，构建了相关的y值列表。注意，我们使用定义的函数f(x)来一次性计算所有x值的x²。第9行打印y值列表，只是为了确保列表填充正确。同样，我们将来会删除打印语句。运行代码后，将生成以下内容。

```
Output:
x= [0.  0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.  1.1 1.2 1.3 1.4 1.5 1.6
1.7 1.8 1.9 2.  2.1 2.2 2.3 2.4 2.5 2.6 2.7 2.8 2.9 3.  3.1 3.2 3.3 3.4
3.5 3.6 3.7 3.8 3.9 4.  4.1 4.2 4.3 4.4 4.5 4.6 4.7 4.8 4.9 5. ]
y= [0.000e+00 1.000e-02 4.000e-02 9.000e-02 1.600e-01 2.500e-01 3.600e-01
4.900e-01 6.400e-01 8.100e-01 1.000e+00 1.210e+00 1.440e+00 1.690e+00
1.960e+00 2.250e+00 2.560e+00 2.890e+00 3.240e+00 3.610e+00 4.000e+00
4.410e+00 4.840e+00 5.290e+00 5.760e+00 6.250e+00 6.760e+00 7.290e+00
7.840e+00 8.410e+00 9.000e+00 9.610e+00 1.024e+01 1.089e+01 1.156e+01
```

# 3 函数

1.225e+01 1.296e+01 1.369e+01 1.444e+01 1.521e+01 1.600e+01 1.681e+01
1.764e+01 1.849e+01 1.936e+01 2.025e+01 2.116e+01 2.209e+01 2.304e+01
2.401e+01 2.500e+01]

Process finished with exit code 0

通过检查，我们看到 y 列表的值实际上是 x 列表中值的平方。因此，函数工作正常。现在，我们有了 51 对 x 和 y 值。通过这种方式，我们可以构建包含任意多点的列表。鼓励读者修改代码以构建包含 100 个点的列表。

请注意，numpy 可能会使用科学计数法来打印由浮点运算生成的数字。就个人而言，我不喜欢这样，所以我经常使用以下命令更改默认打印选项：

```
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
```

`precision=3` 参数表示显示三位小数。`suppress=1` 参数抑制使用科学计数法，而 `floatmode='fixed'` 选项使所有数字都显示所有小数位，即使有冗余的零。你不需要这个命令。我使用它是因为我不喜欢科学计数法的外观，尤其是当数字不是很大时。

好的，现在我们可以像之前一样绘制函数，使用 matplotlib 函数和 x、y 列表。

```
Code:
1  import numpy as np
2  import matplotlib.pyplot as plt
3  np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
4  def f(x):
5      y = x**2
6      return y
7
8  x = np.arange(0,5.1,0.1)
9  y = f(x)
10 plt.plot(x,y)
11 plt.xlabel('x-axis')
12 plt.ylabel('y-axis')
13 plt.title('f(x) = x^2')
14 plt.grid()
15 plt.show()
```

我们可以看到，生成的图形比之前的图形平滑得多。

![](img/92e57e43727f6e464250ba24b0c885cd_39_0.png)

我们还应该注意，由 matplotlib 生成的图形窗口是一个交互式窗口。我们可以将图形保存到文件，或者按照绘图底部工具栏的指示编辑图形的部分内容。最后，我们可能希望在单独的窗口中绘制多个图形。我们使用 `.figure()` 方法来实现这一点。在下面的代码中，我们在一个窗口中绘制 $f(x) = x^2$，在第二个窗口中绘制 $g(x) = \sin(x)$。请参阅以下修改后的代码。

```
python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
def f(x):
    y = x**2
    return y

x = np.arange(0,5.1,0.1)
y = f(x)
z = np.sin(x)
plt.plot(x,y)
plt.grid()
plt.figure()
plt.plot(x,z)
plt.grid()
plt.show()
```

执行此代码时，会产生两个图形窗口：一个显示 $y = x^2$；另一个显示 $y = \sin(x)$。

![](img/92e57e43727f6e464250ba24b0c885cd_40_0.png)

现在我们来看看如何绘制分段函数。假设我们希望绘制以下函数：

$$f(x) = \begin{cases} x^2 & \text{if } x \leq 0 \\ x + 1 & \text{if } x > 0 \end{cases}$$

要定义这个函数，我们必须能够根据 $x$ 的值做出决策。在 Python（和其他编程语言）中，我们使用 *if* 结构来实现这一点。if 结构的一般形式是：

```
if condition:
    do these statements if condition is true
    executable statements

else:
    do these statements if condition is not true
    executable statements
```

缩进很重要，因为它指示了根据条件结果要执行的代码块。对于我们关心的函数，我们希望有一个如下所示的结构。

**代码：**

```
1 #our first if statement
2 #first get an x value
3 x = float(input('Enter an x value: '))
4 #logic of the piecewise function
5  if x<=0:            #the condition is x<=0
6      y = x**2        #condition is true
7  else:               #otherwise
8      y = x+1         #condition is false
9  print('f({}) = {}'.format(x,y))
```

让我们逐步分析。第 1 行和第 2 行是注释行。Python 通过行首的 # 来识别它们。注释不会被执行。它们是为了帮助我们向他人解释代码的功能。第 3 行允许用户输入一个数字。该数字被转换为浮点值并存储在变量 x 中。第 5 行通过测试 $x \leq 0$ 开始 if 结构。注意 $\leq$ 用 <= 表示。假设用户输入 -1。那么，条件为真。因此，执行第 6 行，$y = (-1)^2 = 1$。第 7 行和第 8 行不会被执行，因为条件为真。然后，执行第 9 行以在屏幕上显示 $f(-1) = 1$。

**输出：**
Enter an x value: -1
f(-1.0) = 1.0

Process finished with exit code 0

如果我们为 x 输入 2，那么第 6 行将不会被执行，因为条件为假。因此，将执行第 8 行以得到 $y = x + 1 = 2 + 1 = 3$。试一试。

**输出：**
Enter an x value: 2
f(2.0) = 3.0

Process finished with exit code 0

在使用 *if* 结构中常见的条件时，我们经常使用逻辑运算符来比较值。因此，我们需要知道如何在 Python 语言中表达通常的运算符。下表显示了如何以适当的方式编写每种类型的运算符。

| 逻辑运算符 | Python 表达式 |
| :--- | :--- |
| = | == |
| ≠ | != |
| > | > |
| ≥ | >= |
| < | < |
| ≤ | <= |

请注意，双等号 (==) 用于进行比较，而单等号 (=) 用于将值赋给变量。我们可以在函数定义中包含 if 结构，如下所示。

```
Code:
1  # define a piecewise function using if statements
2  # in this example, we have named the function pw
3  def pw(x):
4      #logic of the piecewise function
5      if x<=0:    #the condition is x<=0
6          y = x**2    #condition is true
7      else:       #otherwise
8          y = x+1 #condition is false
9      return y
10
11  y1 = pw(-1)
12  y2 = pw(2)
13  print('f({}) = {}'.format(-1,y1))
14  print('f({}) = {}'.format(2,y2))
```

请注意，我们必须包含另一级缩进以满足 *def* 结构的要求。我们将新函数命名为 *pw*。此外，我们必须包含一个 return 语句，以便在计算后可以使用函数的值。最后，该函数在第 11 行和第 12 行中使用，结果由第 13 行和第 14 行显示。执行时，程序产生以下输出。

```
Output:
f(-1) = 1
f(2) = 3

Process finished with exit code 0
```

好的，现在让我们尝试在 *x = -2* 和 *x = 2* 之间绘制该函数。我们将使用与之前绘图程序相同的步骤：

- 导入 matplotlib.pyplot；
- 定义函数；
- 创建 x 值的 numpy 列表；
- 使用函数创建相应的 y 值列表；
- 使用 .plot 绘制函数的图形。

因此，以下代码应该可以工作。

代码：

```
1  import numpy as np
2  import matplotlib.pyplot as plt
3  np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
4  # define a piecewise function using if statements
5  # in this example, we have named the function pw
6  def pw(x):
7      #logic of the piecewise function
8      if x<=0:    #the condition is x<=0
9          y = x**2    #condition is true
10     else:       #otherwise
11         y = x+1 #condition is false
12     return y
13
14 a = -2
15 b = 2
16 n = 100
17 dx = (b-a)/n
18 x = np.arange(a,b+dx,dx)
19 y = pw(x)
20 plt.plot(x,y)
21 plt.show()
```

然而，当我们运行它时，我们得到以下错误。

输出：

```
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/BookCodeChap3.py", line 163, in <module>
    y = pw(x)
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/BookCodeChap3.py", line 152, in pw
    if x<=0:    #the condition is x<=0
ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()

Process finished with exit code 1
```

问题发生在我们要求函数 *pw* 为 *x* 列表中的每个值计算一个值时。一旦将 *if* 结构引入函数，函数就不再知道如何为 *x* 列表中的每个值评估一个不同的值。*pw*该函数实际上只期望一个数字（标量）作为输入。因此，当它遇到一个数字列表时，`if`结构无法逐个元素地执行比较。为了解决这个问题，我们将对`pw`函数进行“向量化”。我们创建一个新函数，使用以下命令进行逐元素比较：

```
vpw = np.vectorize(pw)
```

该函数命名为`vpw`（代表向量化的`pw`）。你可以随意命名，但我倾向于在现有函数名前加一个‘v’，这样如果有多个向量化函数，我就能轻松区分。修改后的代码如下。

代码：

```
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
# 使用if语句定义分段函数
# 在本例中，我们将函数命名为pw
def pw(x):
    #分段函数的逻辑
    if x<=0:    #条件是x<=0
        y = x**2    #条件为真
    else:       #否则
        y = x+1 #条件为假
    return y
vpw = np.vectorize(pw)
a = -2
b = 2
n = 100
dx = (b-a)/n
x = np.arange(a,b+dx,dx)
y = vpw(x)
plt.plot(x,y)
plt.show()
```

注意，`pw`的向量化版本在第13行形成，第19行已修改为使用`vpw`而不是`pw`。x值的列表在第14-18行创建。这看起来只是为了获取一个值列表而做了很多工作，但这样构建列表可以让我们轻松输入起始和结束值。它还允许我们轻松更改希望使用的区间数（点数减1）。间距由代码计算。因此，前期多做一点工作，从长远来看会使代码更灵活。现在代码运行无误，并生成以下图表。

![](img/92e57e43727f6e464250ba24b0c885cd_45_0.png)

从图中我们可以看到，在跳跃间断点（当$x = 0$时）处，图形仍然存在问题。图形是连接的，而它应该显示从一条曲线到另一条曲线的跳跃。解决这种不必要连接的一种方法是分段绘制图形，即使用适当的$x$值列表，先绘制$x^2$部分，然后绘制$x + 1$部分。因此，我们构建一个介于$-2$和$0$之间（包括$0$）的$x$值列表，以及一个介于$0$和$2$之间（不包括$0$）的单独列表。然后，使用函数填充相应的$y$值列表。最后，在同一张图上绘制每个$x$-$y$对。实现此逻辑的代码如下。

代码：

```
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
# 使用if语句定义分段函数
# 在本例中，我们将函数命名为pw
def pw(x):
    #分段函数的逻辑
    if x<=0:    #条件是x<=0
        y = x**2    #条件为真
    else:       #否则
        y = x+1 #条件为假
    return y
vpw = np.vectorize(pw)
#设置-2<x<=0的列表
a = -2
b = 0
n = 50
dx = (b-a)/n
x = np.arange(a,b+dx,dx)
y = vpw(x)
plt.plot(x,y,'b')
#现在处理函数的第二部分
a = 0
b = 2
n = 50
dx = (b-a)/n
# 在此列表中，我们希望排除左端点0
# 因此我们将使用一个略大于0的起始值
x = np.arange(a+dx,b+dx,dx)    #注意，这包括2
y = vpw(x)
plt.plot(x,y,'b')
plt.grid()
plt.show()
```

生成的图形如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_46_0.png)

所以，看来我们并没有解决问题。我们可以看到函数的第二部分（线性部分）似乎没问题。当$x = 0$时，看起来有一个小间隙，这是通过在第29行将列表起始值设为`a+dx`实现的。那么图形的第一部分发生了什么？嗯，由于计算机进行算术运算的方式，数字可能会有微小的偏差，这是由计算机舍入误差引起的。在这种情况下，当Python计算x列表时，列表中的最后一个数字（我们设计为零）实际上是1.7763568394002505e-15。虽然这非常接近零，但它略大于零。因此，分段函数的第二部分被用来计算y值，这导致图形中出现明显错误。为了避免这种舍入误差，我们可以简单地将列表的最后一个元素赋值为我们想要的值。修改后的代码如下。

代码：

```
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
# 使用if语句定义分段函数
# 在本例中，我们将函数命名为pw
def pw(x):
    #分段函数的逻辑
    if x<=0:    #条件是x<=0
        y = x**2    #条件为真
    else:       #否则
        y = x+1 #条件为假
    return y
vpw = np.vectorize(pw)
#设置-2<x<=0的列表
a = -2
b = 0
n = 50
dx = (b-a)/n
x = np.arange(a,b+dx,dx)    #最后一个元素可能略大于零
x[n] = b                     #将最后一个元素赋值为零
y = vpw(x)
plt.plot(x,y,'b')
#现在处理函数的第二部分
a = 0
b = 2
n = 50
dx = (b-a)/n
# 在此列表中，我们希望排除左端点0
# 因此我们将使用一个略大于0的起始值
x = np.arange(a+dx,b+dx,dx)    #注意，这包括2
y = vpw(x)
plt.plot(x,y,'b')
plt.grid()
#plt.plot(0,0,'b.',markersize=11)
#plt.plot(0,1,'b.',fillstyle='none',markersize=11)
plt.show()
```

插入了一行新的第20行，强制右端点为$x = 0$。现在，图形如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_48_0.png)

这个图形通常足以用于信息展示和演示目的，但它没有明确显示函数在$x = 0$处定义的是哪一部分。为了清楚起见，我们可以在函数定义的部分绘制一个实心点，在未定义的部分绘制一个空心点。我们使用后续行在(0,0)处绘制一个点，该点由函数定义，以及在(0,1)处绘制一个点，该点将是函数上的一个空心端点。

```
plt.plot(0, 0, 'b.', markersize=11)
plt.plot(0, 1, 'b.', fillstyle='none', markersize=11)
```

*markersize*参数允许调整绘制点的大小。添加这些行后，图形看起来就类似于我们在教科书中期望看到的图形了。

最后，我们应该指出，*if*结构可以通过使用*elif*选项添加更多条件语句来包含任意数量的部分。例如，如果我们有一个包含三部分的分段函数，例如

$$f(x) = \begin{cases} x^2 & \text{if } x < -1 \\ x & \text{if } -1 \le x \le 1 \\ \sin x & \text{if } x > 1, \end{cases}$$

我们可以将函数定义为

```
def pw(x):
    if x<-1:
        y = x**2
    elif -1<=x<=1:
        y = x
    else:
        y = np.sin(x)
    return y
```

![](img/92e57e43727f6e464250ba24b0c885cd_49_0.png)

参见练习11-13。

## 3.6 练习

1. 使用`print.format`命令和`numpy`包修改图3.1中的表格，以包含更多角度和正切函数，如下所示：

| 角度 | 0 | π/6 | π/4 | π/3 | π/2 | 2π/3 | 3π/4 | 5π/6 | π |
|---|---|---|---|---|---|---|---|---|---|
| cos(x) | 1.0000 | 0.8660 | 0.7071 | 0.5000 | 0.0000 | -0.500 | -0.707 | -0.866 | -1.000 |
| sin(x) | 0.0000 | 0.5000 | 0.7071 | 0.8660 | 1.0000 | 0.8660 | 0.7071 | 0.5000 | 0.0000 |
| tan(x) | 0.0000 | 0.5774 | 1.0000 | 1.7321 | 未定义 | -1.732 | -1.000 | -0.577 | -0.000 |

2. 编写代码，将2赋值给名为*width*的变量，将√5赋值给名为*length*的变量。然后，使用第三个名为*area*的变量来存储具有指定长度和宽度的矩形的面积。使用`print.format`按如下格式显示结果：一个宽度为xx.xx、长度为xx.xx的矩形的面积是xx.xx，其中xx替换为相应的值。

3.  编写代码将字符串‘Albert’存储到名为 *firstname* 的变量中。然后将字符串‘Einstein’存储到名为 *lastname* 的变量中。创建第三个名为 *fullname* 的变量。使用变量和字符串操作将‘Einstein, Albert’赋值给变量 *fullname*。打印所有三个变量的值。

4.  将以下字符串赋值给名为 *basetext* 的变量：‘Force is equal to the product of mass and acceleration.’

-   (a) 在 *basetext* 中搜索子字符串‘mass’。打印结果。
-   (b) 使用冒号:表示法，仅打印 *basetext* 中的单词‘mass’。
-   (c) 使用冒号:表示法，打印从单词‘product’开始到字符串末尾的字符串。

5.  编写代码完成以下任务：

-   (a) 定义函数 $height(t) = -16t^2 + 3t + 100$。
-   (b) 在 $t = 2$ 处计算该函数的值。
-   (c) 将以下内容输出到屏幕：The value of height at $t = 2$ is xx.xxx.（在打印语句的格式中使用三位小数。）

6.  *身体质量指数*根据公式 $\frac{weight}{height^2}$ 计算，其中体重单位为千克，身高单位为米。编写代码定义一个名为 *bmi* 的函数，该函数接受两个参数：身高和体重，并返回身体质量指数。使用该函数计算一个身高1.7米、体重68公斤的人的身体质量指数。按如下格式打印结果：‘A person who is x.x m tall and weighs xx kg has a BMI of xx.xx.’

7.  编写代码完成以下操作：

-   (a) 提示用户输入其体重（千克）。
-   (b) 提示用户输入其身高（米）。
-   (c) 将输入的体重和身高转换为数值。
-   (d) 使用上一题中编写的 *bmi* 函数计算输入数据的BMI。
-   (e) 在有意义的消息中显示结果。

8.  修改第3.4节末尾的面积示例，将面积定义为一个函数，半径作为函数的参数。

9.  使用Python绘制函数 $f(x) = \cos(x)$ 在 $x = 0$ 到 $x = 2\pi$ 之间的图像。

-   (a) 创建一个包含以下 $x$ 值的列表：$0, \frac{\pi}{4}, \frac{\pi}{2}, \frac{3\pi}{4}, \pi, \frac{5\pi}{4}, \frac{3\pi}{2}, \frac{7\pi}{4}, 2\pi$。
-   (b) 计算给定 $x$ 值对应的 $y$ 值。
-   (c) 在绘图语句中使用格式字符串‘go:’。

10. 将 $g(x) = \sin(x)$ 的图像添加到第9题的图中。

-   (a) 使用实线黑线绘制 $g(x)$。
-   (b) 包含一个清晰标识每个函数的图例。
-   (c) 在图中包含网格。
-   (d) 将 $x$ 轴标记为‘x’。

11. 一个物体从一栋100英尺高的建筑物顶部被抛出。物体在 $t$ 秒后离地面的高度由 $h(t) = -16t^2 + 10t + 100$ 给出。

-   (a) 物体何时会落地？
-   (b) 在 $0 \le t \le b$ 区间内绘制此函数图像，其中 $b$ 是你在(a)部分的答案。使用至少50个点，并包含坐标轴标签和网格。

12. 假设一个特定的细菌种群在前三小时呈指数增长，然后由于环境限制，增长转变为有理函数。因此，细菌种群数量由下式给出

$$P(t) = \begin{cases} e^t & \text{if } 0 \le t < 3 \\ \frac{52.5614t+3}{t+5} & \text{if } t \ge 3. \end{cases}$$

-   (a) 在区间 $0 \le t \le 20$ 上绘制种群函数图像。
-   (b) 该函数看起来是否连续？
-   (c) 如果我们希望函数是光滑的，可能需要什么条件？

13. 在区间 $[-2, 3]$ 上绘制函数 $f(x) = \begin{cases} x^2 & \text{if } x < -1 \\ x & \text{if } -1 \le x \le 1 \\ \sin x & \text{if } x > 1 \end{cases}$ 的图像。使用至少100个点。在适当的地方包含实心/空心圆点。

# 4 矩阵、向量和线性系统

我们的下一个主题是求解线性方程组。这对学生来说应该不是一个新的数学主题，但我们希望通过编程来开发求解这些方程组的方法。在科学中，我们经常遇到大型线性系统，因此采用计算机化的方法是必要的。在我们正式开始这个主题之前，我们先介绍一些适用于Python中矩阵和向量的机制和操作。

## 4.1 使用numpy处理矩阵

矩阵就是一个数字的矩形数组。矩阵的*形状*或*大小*由矩阵包含的行数和列数表示。例如，我们说一个有三行四列的矩阵是3乘4或3 × 4。在数学中，我们将数组括在方括号内。所以，如果

$$A = \begin{bmatrix} 1 & 2 & 3 & 4 \\ -2 & 4 & -3 & 5 \end{bmatrix},$$

那么 *A* 是一个2 × 4矩阵。行数与列数相同的矩阵称为*方阵*。各个元素用行和列表示为 *A(row, col)*。因此，*A(2, 4) = A₂,₄ = 5*。有时，使用相应的小写字母，并压缩逗号表示法。例如，我们可能写 *A(2, 4) = a₂₄ = 5*。我们将使用numpy库来处理所有矩阵操作。第一步是创建具有所需数值条目的矩阵。在Python（以及大多数编程语言）中，矩阵就是一个二维列表（数组）——一个列表的列表。如果矩阵相对较小，我们可以显式地创建矩阵，并在矩阵中放入所需的值。以下代码展示了创建矩阵的一种方法，以及访问矩阵元素的一些方法。

```python
import numpy as np
#create the matrix
A = np.array([[1,2,3,4],[-2,4,-3,5],[-1,3,-3,4]])
print('A = ')
print(A)
#access the second row, third column
a23 = A[1,2]
print('The value in the second row, third column is ',a23)
#find the size of the matrix
m,n = np.shape(A)
print('rows = {}. cols = {}'.format(m,n))
#get the third row of the matrix
Arow3 = A[2,:]
print('The third row is ',Arow3)
#get the second column of the matrix
Acol2 = A[:,1]
print('The second column is ',Acol2)
```

输出：
A =
[[ 1  2  3  4]
 [-2  4 -3  5]
 [-1  3 -3  4]]
The value in the second row, third column is  -3
rows = 3. cols = 4
The third row is  [-1  3 -3  4]
The second column is  [2 4 3]

Process finished with exit code 0

矩阵在第3行使用.array方法创建。在第7行，我们展示了如何使用方括号访问矩阵的单个元素。行是第一个索引，列是第二个索引（记住，Python从0开始计数）。我们也可以像处理字符串时那样使用‘:’表示法来访问矩阵的某些部分。我们可以访问任何行或列的全部或部分。第13行和第16行分别展示了如何访问特定的行和列。

有时我们可能希望保留原始矩阵。因此，我们创建原始矩阵的副本，对副本进行更改，然后引用原始矩阵。执行此操作时必须小心，因为矩阵被认为是*不可变的*。因此，使用‘=’进行复制可能不会按预期工作。请参见以下代码和输出。

```python
import numpy as np
#create the matrix
A = np.array([[1,2,3,4],[-2,4,-3,5],[-1,3,-3,4]])
print('A = ')
print(A)
#show that matrices are immutable
B = A
#change B
B[0,0] = 2
#show that A was also changed.
print('A = ')
print(A)
```

输出：
A =
[[ 1  2  3  4]
 [-2  4 -3  5]
 [-1  3 -3  4]]
A =
[[ 2  2  3  4]
 [-2  4 -3  5]
 [-1  3 -3  4]]

Process finished with exit code 0

注意，A[0,0]最初被设置为1。矩阵B被设置为等于A，然后B[0,0]被更改为2。然而，当我们再次打印A时，我们看到A[0,0]现在也是2。因此，更改B也更改了A。这是因为，当我们说A = 一个矩阵时，它实际上意味着A指向内存中存储该矩阵的位置。所以，当B = A时，Python将B设置为指向内存中的同一位置。因此，如果其中一个变量被更改，那么两个变量都会被修改，因为它们都指向同一位置。我们可以通过请求一个‘硬’副本来完成我们需要的操作。我们使用.copy方法来实现。

```python
import numpy as np
#create the matrix
A = np.array([[1,2,3,4],[-2,4,-3,5],[-1,3,-3,4]])
print('Original A = ')
print(A)
#show that matrices are immutable
B = A.copy()
#change B
B[0,0] = 2
#show that A was also changed.
print('A after B has been changed =')
print(A)
print('B after the change =')
print(B)
```

输出：
Original A =

### 4.1.1 加法与减法：A ± B

我们从 A 和 B 的加法与减法开始。

```
Code:
1  import numpy as np
2  #创建矩阵
3  A = np.array([[1,2],[3,4]])
4  B = np.array([[-1,3],[2,-5]])
5  print('A =')
6  print(A)
7  print('B =')
8  print(B)
9  #矩阵相加
10 print('A+B = ')
11 print(A+B)
12 #从A中减去B
13 print('A-B = ')
14 print(A-B)
```

Output:
```
A =
[[1 2]
 [3 4]]
B =
[[-1  3]
 [ 2 -5]]
A+B =
[[ 0  5]
 [ 5 -1]]
A-B =
[[ 2 -1]
 [ 1  9]]

Process finished with exit code 0
```

$A+B$ 创建一个新矩阵，其中 $A$ 和 $B$ 的对应元素相加。同样，$A-B$ 从 $A$ 的每个元素中减去 $B$ 的对应元素。由于使用的是对应元素，$A$ 和 $B$ 必须具有相同的尺寸才能进行加法或减法运算。然而，Python 在某些情况下允许不同尺寸的矩阵进行加法和减法。例如，以下代码将一个 $2\times2$ 矩阵与一个 $1\times2$ 矩阵相加。

```
Code:
1  import numpy as np
2  #创建矩阵
3  A = np.array([[1,2],[3,4]])
4  B = np.array([[-1,3]])
5  print('A =')
6  print(A)
7  print('B =')
8  print(B)
9  #矩阵相加
10 print('A+B = ')
11 print(A+B)
12 #从A中减去B
13 print('A-B = ')
14 print(A-B)
```

这将产生以下输出。

```
Output:
A =
[[1 2]
 [3 4]]
B =
[[-1  3]]
A+B =
[[0 5]
 [2 7]]
A-B =
[[ 2 -1]
 [ 4  1]]

Process finished with exit code 0
```

因为 $B$ 的列数与 $A$ 相同，所以 $B$ 的列被加到/减去 $A$ 的每一行。虽然我们可能会发现利用这种能力的场合，但从数学上讲，对不同尺寸的矩阵进行加法或减法通常是不好的做法。

### 4.1.2 逐元素乘法：$A * B$

我们现在研究使用乘法符号会发生什么。

```
Code:
1  import numpy as np
2  #创建矩阵
3  A = np.array([[1,2],[3,4]])
4  B = np.array([[-1,3],[2,-5]])
5  print('A =')
6  print(A)
7  print('B =')
8  print(B)
9  #逐元素乘法
10 print('A*B = ')
11 print(A*B)
```

```
Output:
A =
[[1 2]
 [3 4]]
B =
[[-1  3]
 [ 2 -5]]
A*B =
[[-1  6]
 [ 6 -20]]

Process finished with exit code 0
```

对于那些已经学习过矩阵乘法的人来说，很明显，在 Python 中，$A * B$ 并不产生通常的矩阵乘积。我们将在后面讨论通常的矩阵乘法。这里演示的乘法称为*逐元素*（或元素级）乘法。结果矩阵的每个元素是 $A$ 和 $B$ 中对应元素的乘积，即，如果 $C = A * B$，那么 $C[i,j] = A[i,j] * B[i,j]$。同样，这应该要求 $A$ 和 $B$ 具有相同的尺寸，但 Python 允许与加法和减法相同类型的场景。

### 4.1.3 逐元素除法：$A/B$

如果我们将上一个代码中的 '*' 改为 '/'，则会出现以下情况。

```
Output:
A =
[[1 2]
 [3 4]]
B =
[[-1  3]
 [ 2 -5]]
A/B =
[[-1.          0.66666667]
 [ 1.5        -0.8        ]]

Process finished with exit code 0
```

这演示了逐元素除法，其中 $C_{ij} = A_{ij}/B_{ij}$。

像以前一样，我们看到 Python 默认显示八位小数。这可能使较大矩阵的显示难以阅读。正如我们在第 3.5 节中所做的那样，我们可以为矩阵设置全局打印选项，以限制显示的小数位数。该命令具有以下形式：

```
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
```

设置这些全局选项会修改先前矩阵的显示，使其如下所示。

```
Output:
A =
[[1 2]
 [3 4]]
B =
[[-1 3]
 [ 2 -5]]
A/B =
[[-1.000 0.667]
 [ 1.500 -0.800]]

Process finished with exit code 0
```

请注意，最终矩阵条目仅显示三位小数，但前两个矩阵显示整数。如果矩阵的任何条目是浮点数，则所有条目都以指定的精度显示。

### 4.1.4 标量乘法：cA

我们现在考虑将矩阵乘以一个数。假设我们有一个矩阵 A。如果我们将 A 乘以一个实数 c，那么我们只需将 A 的所有条目乘以 c。

```
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
#create the matrix
A = np.array([[1,2,3],[1,4,2],[2,-1,3]])
print('A =')
print(A)
#scalar multiplication
#multiply A by 3
print('3A = ')
print(3*A)
```

```
Output:
A =
[[ 1 2 3]
 [ 1 4 2]
 [ 2 -1 3]]
3A =
[[ 3 6 9]
 [ 3 12 6]
 [ 6 -3 9]]
```

Process finished with exit code 0

因此，将矩阵乘以一个数 *c* 会按因子 *c* 缩放矩阵。因此，我们称 *c* 为*标量*，并称这种类型的乘法为*标量乘法*。

### 4.1.5 标准矩阵乘法

对于那些学过线性代数的人来说，以下内容并不新鲜，但我们需要花一些时间来开发一种将两个矩阵相乘的方法，使结果与其他数学原理一致。我们现在熟悉逐元素乘法，但数学为 *AB* 提供了一个更有意义的定义，前提是两个矩阵的尺寸适当。为了使我们的讨论更简洁，我们首先定义一些稍后将使用的术语。*行向量*是具有一个行和有限数量列的矩阵。如果一个矩阵有三行，那么我们可以认为它是由三个行向量组成的。同样，*列向量*是具有有限数量行和一列的矩阵。因此，行向量的一个例子是

**v** = [ 1  3  -2  8  -5 ],

而列向量类似于

**s** = $\begin{bmatrix} 1 \\ 3 \\ -2 \\ -6 \\ 4 \end{bmatrix}$。

在这个例子中，**v** 是 1 × 5，**s** 是 5 × 1。当上下文清楚时，我们经常省略“行”或“列”的指定，并将两者都称为向量。此外，当使用向量时，不需要双索引符号。因此，$v_1$ 表示 **v** 的第一个元素，$v_2$ 表示第二个元素，依此类推。两个向量之间的*点积*定义如下：

设 **a** = [$a_1$ $a_2$ ... $a_n$] 和 **b** = [$b_1$ $b_2$ ... $b_n$]。**a** 和 **b** 的点积是

**a** · **b** = $a_1b_1 + a_2b_2 + \cdots + a_nb_n$。

用求和符号表示，我们有

$$\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i.$$

此外，$\mathbf{a}$ 或 $\mathbf{b}$ 都可以是列向量，定义不会改变。

**示例。** 设 $\mathbf{a} = [1\ 3\ -2\ 8\ 5]$ 和 $\mathbf{b} = [1\ -2\ 4\ -6\ 4]$。那么

$$\begin{aligned} \mathbf{a} \cdot \mathbf{b} &= (1)(1) + (3)(-2) + (-2)(4) + (8)(-6) + (5)(4) \\ &= 1 + (-6) + (-8) + (-48) + (20) \\ &= -41 \end{aligned}$$

有了这些概念和术语，我们现在可以定义标准矩阵乘法。设 $A$ 是一个 $m \times n$ 矩阵，$B$ 是一个 $n \times k$ 矩阵。那么 $AB$ 是一个 $m \times k$ 矩阵，其中 $AB(r, c)$ 等于 $A$ 的第 $r$ 行与 $B$ 的第 $c$ 列的点积。即，

$$AB(r, c) = A_{r, :} \cdot B_{:, c}.$$

**示例。** 设 $A = \begin{bmatrix} 1 & 2 & 3 \\ -1 & 2 & -3 \end{bmatrix}$ 和 $B = \begin{bmatrix} 1 & 2 \\ 0 & 4 \\ -3 & 2 \end{bmatrix}$。那么，

$$AB = \begin{bmatrix} 1(1) + 2(0) + 3(-3) & 1(2) + 2(4) + 3(2) \\ (-1)(1) + 2(0) + (-3)(-3) & (-1)(2) + 2(4) + (-3)(2) \end{bmatrix} = \begin{bmatrix} -8 & 16 \\ 8 & 0 \end{bmatrix}.$$

设 $A$ 是 $m \times n$，$B$ 是 $n \times k$。那么，$AB$ 具有以下性质：

- $B$ 的行数必须等于 $A$ 的列数。否则乘法未定义。
- $A$ 和 $B$ 的顺序很重要，即 $AB$ 不一定等于 $BA$。事实上，有时其中一个未定义。
- 乘积 $AB$ 产生的矩阵具有与 $A$ 相同的行数和与 $B$ 相同的列数。

幸运的是，Python 已经将这种乘法定义为 numpy 的 `.dot` 运算符。前面的例子在 Python 中使用以下代码完成。

**Code:**

```
1  import numpy as np
2  np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
3  #创建矩阵
4  A = np.array([[1,2,3],[-1,2,-3]])
5  B = np.array([[1,2],[0,4],[-3,2]])
6  print('A =')
```

## 4.2 矩阵求逆

在我们通常的实数系统中，我们知道对于任何值 $x$，都有 $(1)x = x$。同样，对于任何非零数 $x$，我们知道 $(1/x)x = 1$。用更一般（抽象）的术语来说，我们称数字 1 为实数的乘法单位元。此外，我们称 $1/x$ 为 $x$ 的乘法逆元。一个数与其逆元的乘积是 1（单位元）。正如我们为矩阵定义了通常的算术运算一样，我们也希望为矩阵定义乘法单位元和乘法逆元。这样做将使我们能够通过 Python（或其他编程语言）构建求解大型线性方程组的方法。

### 4.2.1 单位矩阵

大小为 $n$ 的 *单位矩阵* $I_n$ 是一个方阵（$n \times n$），其主对角线上的元素为 1，其余位置均为 0。因此，

$$I_2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \quad \text{而} \quad I_5 = \begin{bmatrix} 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{bmatrix}$$

只要矩阵的尺寸允许相乘，那么 $AI = A$，且 $IA = A$。这里给出一个使用上一节中 $A$ 矩阵的 Python 示例。

```python
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
#create the matrix
A = np.array([[1,2,3],[-1,2,-3]])
I3 = np.array([[1,0,0],[0,1,0],[0,0,1]])
I2 = np.array([[1,0],[0,1]])
print('A =')
print(A)
print('I3 =')
print(I3)
print('I2 =')
print(I2)
#standard matrix multiplication
C = np.dot(A,I3)
print('(A)(I3) =')
print(C)
D = np.dot(I2,A)
print('(I3)(A) =')
print(D)
print('(A)(I2) =')
print(np.dot(A,I2))
```

**输出：**

```
A =
[[ 1  2  3]
 [-1  2 -3]]
I3 =
[[1 0 0]
 [0 1 0]
 [0 0 1]]
I2 =
[[1 0]
 [0 1]]
(A)(I3) =
[[ 1  2  3]
 [-1  2 -3]]
(I3)(A) =
[[ 1  2  3]
 [-1  2 -3]]
(A)(I2) =
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/basics.py", line 21, in <module>
    print(np.dot(A,I2))
  File "<__array_function__ internals>", line 5, in dot
ValueError: shapes (2,3) and (2,2) not aligned: 3 (dim 1) != 2 (dim 0)

Process finished with exit code 1
```

在代码中，$I_3$ 在第 5 行构建，$I_2$ 在第 6 行构建。乘积 $AI_3$ 在第 14 行计算，$I_2A$ 在第 17 行计算。请注意，当我们尝试计算 $AI_2$（第 21 行）时，程序崩溃了，并给出了一条错误消息，表明矩阵的维度不匹配。

单位矩阵的作用类似于实数中的 1。当我们将一个数乘以 1 时，我们得到的就是原始数字。即 $a \times 1 = a$。同样，在矩阵空间中，只要允许相乘，就有 $AI = A$。

### 4.2.2 矩阵的逆

在实数中，如果 $ax = 1$，那么我们可以解出 $x$ 得到 $x = \frac{1}{a}$。我们称 $\frac{1}{a}$ 为 $a$ 的乘法逆元。类似地，我们希望找到矩阵的乘法逆元。一般来说，只有方阵才有逆矩阵。此外，并非所有方阵都有逆矩阵，但我们有点超前了。设 $A$ 是一个 $n \times n$ 的矩阵。如果 $AX = XA = I_n$，我们称 $X$ 是 *$A$ 的逆矩阵*。我们写作 $X = A^{-1}$。注意 $A^{-1} \neq \frac{1}{A}$，因为 $\frac{1}{A}$ 在矩阵空间中没有意义。指数符号仅用于表示 $A^{-1}$ 是如上定义的矩阵 $A$ 的乘法逆元。求矩阵的逆需要使用一种算法来操作矩阵的行，从而得到逆矩阵。我们将在下一节讨论一些这样的操作算法，但这并非我们当前的主要关注点。幸运的是，Python 有一个方法可以找到矩阵的逆。该方法位于 numpy 包含的线性代数例程中。下面给出一个示例。

```python
import numpy as np
#create the matrix
A = np.array([[1,2,3],[-1,2,-3],[0,2,5]])
print('A =')
print(A)
#find the inverse of A
A_inv = np.linalg.inv(A)
print('A_Inverse =')
print(A_inv)
#confirm the inverse
print('AA_inv = ')
print(np.dot(A,A_inv))
print('A_invA = ')
print(np.dot(A_inv,A))
```

**输出：**

```
A =
[[ 1  2  3]
 [-1  2 -3]
 [ 0  2  5]]
A_Inverse =
[[ 0.8 -0.2 -0.6 ]
 [ 0.25  0.25  0.  ]
 [-0.1 -0.1  0.2 ]]
AA_inv =
[[ 1.00000000e+00  2.77555756e-17 -5.55111512e-17]
 [-2.77555756e-17  1.00000000e+00  5.55111512e-17]
 [-2.77555756e-17 -2.77555756e-17  1.00000000e+00]]
A_invA =
[[ 1.00000000e+00  0.00000000e+00 -4.44089210e-16]
 [ 0.00000000e+00  1.00000000e+00  0.00000000e+00]
 [ 0.00000000e+00  0.00000000e+00  1.00000000e+00]]

Process finished with exit code 0
```

这个程序说明了关于 Python（以及一般编程）的几点。首先，矩阵 $A$ 的逆在第 7 行通过使用 `numpy.linalg.inv(A)` 方法找到。逆 $A^{-1}$ 被求得为

$$A^{-1} = \begin{bmatrix} 0.8 & -0.2 & -0.6 \\ 0.25 & 0.25 & 0 \\ -0.1 & -0.1 & 0.2 \end{bmatrix}$$

第 11 行打印了 $AA^{-1}$ 的结果，它应该是 $I$。然而，这些数字看起来不像 1 和 0。这是因为计算机执行算术运算的方式。它经常必须近似数字，因此常常会累积舍入误差。我们，科学家和程序员，必须认识到哪些本应是零。例如，$A^{-1}(1,2) = 2.7755756 \times 10^{-17}$。因此，这个数字在小数点后有十六个前导零。它非常非常小，我们应该认识到这个数字是计算机试图表示 0。为了使打印输出看起来更美观，我们可以使用之前用过的打印选项命令，或者我们可以将矩阵的条目四舍五入到给定的小数位数。为了完成四舍五入，我们使用命令 `.round(小数位数)`。四舍五入条目的代码如下。

```python
#confirm the inverse
print('AA_inv = ')
AA_inv = np.dot(A,A_inv)
#round the entries to 3 decimal places when printing
print(AA_inv.round(3))
print('A_invA = ')
A_invA=np.dot(A_inv,A)
print(A_invA.round(3))
```

**输出：**

```
AA_inv = 
[[ 1.  0. -0.]
 [-0.  1.  0.]
 [-0. -0.  1.]]
A_invA = 
[[ 1.  0. -0.]
 [ 0.  1.  0.]
 [ 0.  0.  1.]]

Process finished with exit code 0
```

请注意，当我们使用 `.round` 方法（在第 5 行和第 8 行）时，它实际上并没有改变存储在矩阵中的值。如果希望使用四舍五入后的值，必须将它们存储在另一个变量中。例如，我们可以使用命令 `D = AA_inv.round(3)`。这会将 `AA_inv` 的四舍五入值存储在变量 `D` 中。

如果一个矩阵没有逆矩阵，该方法将失败，并报告一个错误，指出该矩阵是 *奇异的*。

```python
import numpy as np
#create the matrix
A = np.array([[1,2,3],[1,2,3],[0,2,5]])
print('A =')
print(A)
#find the inverse of A
A_inv = np.linalg.inv(A)
print('A_Inverse =')
print(A_inv)
```

**输出：**

```
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/basics.py", line 8, in <module>
    A_inv = np.linalg.inv(A)
  File "<__array_function__ internals>", line 5, in inv
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py", line 545, in inv
    ainv = _umath_linalg.inv(a, signature=signature, extobj=extobj)
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py", line 88, in _raise_linalgerror_singular
    raise LinAlgError("Singular matrix")
numpy.linalg.LinAlgError: Singular matrix
A =
[[1 2 3]
 [1 2 3]
 [0 2 5]]

Process finished with exit code 1
```

我们主要使用矩阵逆来求解线性方程组，这将在下一节讨论。然而，特别对矩阵代数和逆矩阵感兴趣的读者应考虑学习 *线性代数* 课程。

**参见练习 2。**

## 4.3 线性方程组

我们现在将注意力转向求解线性方程组。我们在代数中已经学过这些内容，但这里我们从使用计算机和程序以更快、更高效的方式获得解的角度来审视它们。让我们从一个例子开始。考虑以下方程组：

$$x + y + z = 6 \quad (4.1)$$
$$2x - 3y + z = -1 \quad (4.2)$$
$$x + 2y - 3z = -4. \quad (4.3)$$

一个只包含数字或变量的一次幂，以及可能的系数（没有变量在平方根符号下，没有变量在分母中，没有变量彼此相乘）的方程，被称为*线性方程*。上述每个方程都是线性的。我们称这样一组方程为*线性方程组*。在大多数代数课程中，我们学习通过*加法消元法*来求解这类方程组。一般方法是选择两个方程，将它们乘以常数，使得当修改后的方程相加时，其中一个变量被消去。然后，我们选择另一对方程，并消去之前被消去的同一个变量。对于我们当前的例子，这个过程将生成两个包含两个变量的方程。然后我们将新方程乘以常数，使得相加可以消去一个变量。这将使求解剩余变量变得轻而易举。最后，将已知值代入一个只包含两个变量的方程中，求出第二个变量的值。最后，将两个值代入一个原始方程中，求出第三个变量的值。让我们来演练一下这个过程。

我们可以选择任何一对方程。假设我们选择方程 (4.1) 和 (4.2)。我们可以通过将 (4.1) 乘以 $-2$ 来使 $x$ 的系数互为相反数，得到

$$-2x - 2y - 2z = -12$$
$$2x - 3y + z = -1.$$

将这两个方程相加得到

$$-5y - z = -13.$$

接下来，我们将选择方程 (4.1) 和 (4.3)。我们可以通过将其中一个方程乘以 $-1$ 来消去 $x$。这给出

$$-x - y - z = -6$$
$$x + 2y - 3z = -4.$$

将这两个方程相加得到

$$y - 4z = -10.$$

现在我们有一个包含两个变量的两个方程的方程组：

$$-5y - z = -13$$
$$y - 4z = -10.$$

我们可以通过将第二个方程乘以 5 并将其加到第一个方程上来求解这个方程组：

$$-5y - z = -13$$
$$5y - 20z = -50.$$

将这两个方程相加得到

$$-21z = -63,$$

所以 $z = 3$。将 $z = 3$ 代入方程 $y - 4z = -10$ 得到

$$y - 4(3) = -10,$$

所以 $y = 2$。最后，将 $y = 2$ 和 $z = 3$ 代入方程 $x + y + z = 6$ 得到

$$x + 2 + 3 = 6,$$

所以 $x = 1$。该方程组的解是 $x = 1$, $y = 2$, $z = 3$。

将它们相加得到

$$y - 4z = -10.$$

现在，我们有一个包含两个方程的方程组

$$-5y - z = -13$$
$$y - 4z = -10.$$

接下来，我们可以通过将第二个方程乘以 5 来消去 $y$，得到

$$-5y - z = -13$$
$$5y - 20z = -50.$$

将它们相加得到

$$-21z = -63,$$

这意味着 $z = 3$。将 $z = 3$ 代入 $y - 4z = -10$ 得到 $y - 4(3) = -10$。因此，$y = 2$。最后，我们将 $z = 3$ 和 $y = 2$ 代入任何包含 $x$ 的方程。所以 $x + y + z = 6$ 变为 $x + 2 + 3 = 6$，并且 $x = 1$。将值代回方程以求出其他变量值的过程称为*回代*。

如果我们有一个包含四个未知数的四个方程的方程组，我们将选择三对方程，并在每对中消去同一个变量。这将产生一个包含三个未知数的三个方程的方程组。然后，我们将按照前面的例子继续进行。所以你可以看到，随着方程组变大，这个过程将如何进行。这种重复性的过程正是适合计算的地方。然而，编程语言实际上没有能力显式地处理函数。因此，我们需要以不同的方式表示方程组。为此，我们将使用矩阵。

让我们回到之前的例子，我们希望求解方程组

$$x + y + z = 6$$
$$2x - 3y + z = -1$$
$$x + 2y - 3z = -4.$$

为了创建一个表示该方程组的矩阵，我们从每个方程中取出每个变量的系数，并将它们放在一行中。同样，我们将右侧的常数放在相关的行中。例如，第一行将是

$$1 \quad 1 \quad 1 \quad 6.$$

当我们包含第二行和第三行时，我们有

1 1 1 6
2 -3 1 -1
1 2 -3 -4

标准矩阵表示法在数字数组周围放置方括号。在表示方程的特殊情况下，通常在矩阵中放置一条垂直线，以将方程的左侧与右侧分开。因此，我们如下表示该方程组：

$$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 6 \\ 2 & -3 & 1 & -1 \\ 1 & 2 & -3 & -4 \end{array}\right]$$ (4.4)

变量的系数矩阵以及方程的右侧被称为该方程组的*增广矩阵*。

我们已经讨论了计算机如何存储和操作这种类型的结构。由于每一行代表一个方程，我们可以像对方程一样对行进行操作。也就是说，我们可以将行乘以或除以非零数，并且我们可以将两行相加以及将行相减。但是，我们不能完全删除一行。矩阵的大小必须保持不变。我们的目标是找到 $x$, $y$ 和 $z$ 的值。也就是说，我们希望

$$x = n_1$$
$$y = n_2$$
$$z = n_3,$$

其中 $n_1$, $n_2$ 和 $n_3$ 是求解该方程组的变量的值。如果我们将此写成矩阵形式，我们有

$$\left[\begin{array}{ccc|c} 1 & 0 & 0 & n_1 \\ 0 & 1 & 0 & n_2 \\ 0 & 0 & 1 & n_3 \end{array}\right]$$ (4.5)

注意，目标矩阵的左块是 $I$。因此，我们希望使用“方程组合”从 (4.4) 得到 (4.5)。这些方程组合被称为*行变换*，我们遵循的过程被称为*高斯消元法*。遵循的顺序很重要，这样我们就可以避免在执行下一步时撤销前一步取得的进展。通常，我们将从左到右“固定”列。我们执行一个操作，在适当的位置得到一个 1。然后，我们执行操作以强制该列的其余部分包含零。此外，我们通过乘法和除法得到 1，通过将一个方程的倍数与另一个方程组合得到 0。听起来很复杂，但一个例子会澄清一切。所以，我们从 (4.4) 中的矩阵开始

$$\left[\begin{array}{rrr|r}1 & 1 & 1 & 6 \\ 2 & -3 & 1 & -1 \\ 1 & 2 & -3 & -4\end{array}\right],$$

我们从第一列开始。牢记目标，我们希望第一行有一个 1。幸运的是，我们已经有了，所以不需要做任何工作。现在，我们希望在第二行和第三行得到零。考虑第二行。我们希望在 2 的位置得到一个 0。我们不允许简单地从该行的所有元素中减去 2。但是，如果我们将第一行乘以 $-2$（这是允许的），我们将得到

$$\left[\begin{array}{rrr|r}-2 & -2 & -2 & -12 \\ 2 & -3 & 1 & -1 \\ 1 & 2 & -3 & -4\end{array}\right].$$

第一行表示的新方程等价于原始方程（具有相同的解）。现在，将第一行和第二行相加等价于将两个相关的方程相加

$$\begin{array}{rrrr}[-2 & -2 & -2 & -12] \\ + [2 & -3 & 1 & -1] \\ \hline 0 & -5 & -1 & -13.\end{array}$$

我们将把相加的结果放入第二行，替换当前行。这给出

$$\left[\begin{array}{rrr|r}-2 & -2 & -2 & -12 \\ 0 & -5 & -1 & -13 \\ 1 & 2 & -3 & -4\end{array}\right].$$$

我们现在在 2 原来的位置有了零，这正是我们想要的。现在，我们需要将第一行恢复原状，以便我们拥有想要的 1：

$$\left[\begin{array}{rrr|r}1 & 1 & 1 & 6 \\ 0 & -5 & -1 & -13 \\ 1 & 2 & -3 & -4\end{array}\right].$$

所以，在这一点上，我们将第一行乘以 $-2$，将其加到第二行，并替换了第二行。我们将这样表示这个操作：

$$-2R_1 + R_2 \rightarrow R_2.$$

好的，现在我们需要在第三行第一列得到一个零。如果我们称矩阵为 $A$，我们可以用 $A(row, column)$ 表示矩阵中的位置。所以，我们希望 $A(3, 1)$ 为零。我们可以通过从第三行减去第一行来实现这一点：

$$R_3 - R_1 \rightarrow R_3.$$

由此得到

$$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 6 \\ 0 & -5 & -1 & -13 \\ 0 & 1 & -4 & -10 \end{array}\right]$$

第一列已完成。现在处理第二列。根据目标矩阵 (4.5)，我们希望 $A(2, 2) = 1$。为此，我们将第二行除以 $-5$

$$\frac{-1}{5}R_2 \rightarrow R_2.$$

得到

$$\left[\begin{array}{ccc|c} 1 & 1 & 1 & 6 \\ 0 & 1 & \frac{1}{5} & \frac{13}{5} \\ 0 & 1 & -4 & -10 \end{array}\right]$$

现在，将该列的其他行变为零：

$$R_1 - R_2 \rightarrow R_1$$
$$R_3 - R_2 \rightarrow R_3.$$

于是，我们得到

$$\left[\begin{array}{ccc|c} 1 & 0 & \frac{4}{5} & \frac{17}{5} \\ 0 & 1 & \frac{1}{5} & \frac{13}{5} \\ 0 & 0 & -\frac{21}{5} & -\frac{63}{5} \end{array}\right]$$

现在，三列中已有两列完成。接下来，我们通过以下操作强制 $A(3, 3) = 1$

$$\frac{-5}{21}R_3 \rightarrow R_3.$$

得到

$$\left[\begin{array}{ccc|c} 1 & 0 & \frac{4}{5} & \frac{17}{5} \\ 0 & 1 & \frac{1}{5} & \frac{13}{5} \\ 0 & 0 & 1 & 3 \end{array}\right]$$

我们通过以下操作得到必要的零元素

$$\frac{-4}{5}R_3 + R_1 \rightarrow R_1$$
$$\frac{-1}{5}R_3 + R_2 \rightarrow R_2.$$

得到

$$\left[\begin{array}{ccc|c} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right].$$

至此，我们终于完成了。现在我们可以看到解为

$$x = 1, \quad y = 2, \quad z = 3.$$

这工作量很大，尤其是手工计算。因此可以看出，编写一个程序（或使用已有的程序）来求解会很有益处。这将节省大量时间并大大减少错误。我们可以利用矩阵知识和行操作的思想，在 Python 中求解前面的例子，如下所示。

```python
import numpy as np
#np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
#create the matrix
A = np.array([[1,1,1,6],[2,-3,1,-1],[1,2,-3,-4]])
print('A =')
print(A)
#perform row operations to achieve the goal matrix
#-2R1+R2-->R2
print('-2R1+R2-->R2')
A[1,:] = -2*A[0,:]+A[1,:]
print('A =')
print(A)
#-R1+R3-->R3
print('-R1+R3-->R3')
A[2,:] = -1*A[0,:]+A[2,:]
print('A =')
print(A)
print('(-1/5)R2-->R2')
A[1,:] = (-1/5.0)*A[1,:]
print('A =')
print(A)
print('-1R2+R1-->R1')
print('-1R2+R3-->R3')
A[0,:] = -1*A[1,:]+A[0,:]
A[2,:] = -1*A[1,:]+A[2,:]
print('A =')
print(A)
print('(-1/4)R3-->R3')
A[2,:] = (-1/4.0)*A[2,:]
print('A =')
print(A)
print('-1R3+R1-->R1')
A[0,:] = -1*A[2,:]+A[0,:]
print('A =')
print(A)
```

输出：

```
A =
[[ 1  1  1  6]
 [ 2 -3  1 -1]
 [ 1  2 -3 -4]]
-2R1+R2-->R2
A =
[[ 1  1  1  6]
 [ 0 -5 -1 -13]
 [ 1  2 -3 -4]]
-R1+R3-->R3
A =
[[ 1  1  1  6]
 [ 0 -5 -1 -13]
 [ 0  1 -4 -10]]
(-1/5)R2-->R2
A =
[[ 1  1  1  6]
 [ 0  1  0  2]
 [ 0  1 -4 -10]]
-1R2+R1-->R1
-1R2+R3-->R3
A =
[[ 1  0  1  4]
 [ 0  1  0  2]
 [ 0  0 -4 -12]]
(-1/4)R3-->R3
A =
[[1 0 1 4]
 [0 1 0 2]
 [0 0 1 3]]
-1R3+R1-->R1
A =
[[1 0 0 1]
 [0 1 0 2]
 [0 0 1 3]]

Process finished with exit code 0
```

最后打印的矩阵显示我们得到了与之前相同的解：$x = 1, y = 2, z = 3$。

虽然在 Python 中执行行操作不太容易出错，但编写代码来求解方程组仍然相当繁琐。此外，如果我们有一个大型方程组，比如 1,000 个方程和 1,000 个未知数，那么编写每个行操作将更具挑战性。因此，我们需要某种方法来自动化我们的求解算法。实现这种自动化的方法有很多。我们首先以另一种方式来表达我们的方程组。回到我们的示例方程组，

$x + y + z = 6$
$2x - 3y + z = -1$
$x + 2y - 3z = -4$

令 $A$ 为系数矩阵，不包括右侧常数项。所以，

$A = \begin{bmatrix} 1 & 1 & 1 \\ 2 & -3 & 1 \\ 1 & 2 & -3 \end{bmatrix}$.

同时，令 $X$ 为变量的列向量，令 $B$ 为方程右侧常数项的列向量。因此，

$X = \begin{bmatrix} x \\ y \\ z \end{bmatrix}, \quad B = \begin{bmatrix} 6 \\ -1 \\ -4 \end{bmatrix}$.

现在，考虑 $AX$。

$AX = \begin{bmatrix} 1 & 1 & 1 \\ 2 & -3 & 1 \\ 1 & 2 & -3 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix}$
$= \begin{bmatrix} (1)x + (1)y + (1)z \\ 2x + (-3)y + (1)z \\ (1)x + 2y + (-3)z \end{bmatrix}$

$= \begin{bmatrix} x + y + z \\ 2x - 3y + z \\ x + 2y - 3z \end{bmatrix}$

因此，$AX$ 的元素恰好是原始方程的左侧。由于 $B$ 包含右侧常数项，我们可以将原始方程组表示为 $AX = B$。现在，我们可以利用矩阵逆的知识来帮助我们求解方程组。两边左乘 $A^{-1}$ 得到

$$\begin{aligned} AX &= B \\ A^{-1}AX &= A^{-1}B \\ IX &= A^{-1}B \\ X &= A^{-1}B. \end{aligned}$$

我们可以在 Python 中轻松完成此操作。

```python
import numpy as np
#create the coefficient matrix
A = np.array([[1,1,1],[2,-3,1],[1,2,-3]])
#create the right hand side column vector
B = np.array([[6],[-1],[-4]])
print('A =')
print(A)
print('B =')
print(B)
#get the inverse of A
AInv = np.linalg.inv(A)
#multiply the inverse of A by B
X = np.dot(AInv,B)
print('X =')
print(X)
```

```
A =
[[ 1  1  1]
 [ 2 -3  1]
 [ 1  2 -3]]
B =
[[ 6]
 [-1]
 [-4]]
X =
[[1.]
 [2.]
 [3.]]

Process finished with exit code 0
```

Python 还有另一种方法可以帮助求解方程组。*linalg* 模块包含一个 solve 命令。我们仍然需要定义系数矩阵和右侧常数项矩阵。然后，我们可以使用 *.linalg.solve* 方法来求解。

```python
import numpy as np
#np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
#create the matrix
A = np.array([[1,1,1],[2,-3,1],[1,2,-3]])
B = np.array([[6],[-1],[-4]])
print('A =')
print(A)
print('B =')
print(B)
X = np.linalg.solve(A,B)
print('X =')
print(X)
```

```
A =
[[ 1  1  1]
 [ 2 -3  1]
 [ 1  2 -3]]
B =
[[ 6]
 [-1]
 [-4]]
X =
[[1.]
 [2.]
 [3.]]

Process finished with exit code 0
``

在结束本讨论时，我们必须回顾代数知识：线性方程组可能有唯一解（如我们一直在处理的示例问题）、无穷多解或无解。如果方程组有无穷多解或无解，作为实践中的科学家，我们必须认识到这一点。Python 会在后两种情况下报告错误。例如，

$$x + y + z = 6$$
$$2x + 2y + 2z = 12$$
$$x + 2y - 3z = -4$$

有无穷多解。但是，如果我们尝试在 Python 中求解它，会得到以下结果。

```python
import numpy as np
#np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
#create the matrix
A = np.array([[1,1,1],[2,2,2],[1,2,-3]])
B = np.array([[6],[12],[-4]])
print('A =')
print(A)
print('B =')
print(B)
X = np.linalg.solve(A,B)
print('X =')
print(X)
```

```
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/basics.py", line 10, in <module>
    X = np.linalg.solve(A,B)
  File "<__array_function__ internals>", line 5, in solve
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py", line 393, in solve
    r = gufunc(a, b, signature=signature, extobj=extobj)
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py",
        line 88, in _raise_linalgerror_singular
    raise LinAlgError("Singular matrix")
numpy.linalg.LinAlgError: Singular matrix
A =
[[ 1  1  1]
 [ 2  2  2]
 [ 1  2 -3]]
B =
[[ 6]
 [12]
 [-4]]

Process finished with exit code 1
```

另一方面，

$$x + y + z = 6$$
$$2x + 2y + 2z = 6$$
$$x + 2y - 3z = -4$$

无解，但 Python 会报告相同的错误。我们必须意识到这些可能性，并在它们出现时加以处理。我们可以通过编程来处理它们，方法是检查所谓的矩阵的 *行列式*，但这超出了本课程的范围。如果对此感兴趣，我们鼓励读者考虑学习线性代数课程。

正如我们之前所述，我们希望自动化求解线性方程组的一个原因是节省时间。对于非常大的方程组，手动输入系数将耗费大量时间和繁琐的精力。幸运的是，当我们遇到非常大的方程组时，通常会出现以下几种情况：

1.  与方程相关的系数具有特定的模式。
2.  系数是问题解决过程中其他部分计算的结果。

在这两种情况下，我们都可以使用所谓的 *for 循环* 来自动填充矩阵元素，这将在下一章中讨论。

**参见练习 4–6。**

## 4.4 练习

1.  在 Python 中使用 numpy 创建以下矩阵。

$$A = \begin{bmatrix} 1 & -2 & 3 \\ 2 & 1 & 4 \\ 3 & -1 & -2 \end{bmatrix}, \quad B = \begin{bmatrix} 0 & 4 & 2 \\ 3 & -1 & -3 \end{bmatrix},$$

# 5 迭代

虽然求解线性方程组可能是应用数学中最常见的任务，但另一种用于算法化求解问题的常用概念是迭代。我们主要使用迭代来实现两个功能：

-   在时间上推进；
-   改进先前的近似值。

为了将迭代作为一个过程来介绍，我们首先展示一种强大但简单的方法来寻找函数的根。

## 5.1 寻找根：二分法

假设我们有一个连续函数 $f(x)$，如下图所示，我们希望找到函数的根（或零点），图中用黑点标出。也就是说，我们希望求解

$$f(x) = 0.$$

![](img/92e57e43727f6e464250ba24b0c885cd_82_0.png)

如果我们能找到两个数 $a$ 和 $b$，使得 $f(a)$ 和 $f(b)$ 符号相反，那么*介值定理*保证存在一个介于 $a$ 和 $b$ 之间的值 $c$，使得 $f(c) = 0$。从图中我们可以看到 $f(-3) < 0$ 且 $f(-2) > 0$。因此，在 $x = -3$（充当 $a$ 的角色）和 $x = -2$（充当 $b$ 的角色）之间存在一个根。于是，我们可以取 $a$ 和 $b$ 的中点作为根的第一个近似值。取中点等价于将区间 $[a, b]$ 一分为二。因此，令 $x_1 = \frac{a+b}{2}$。在我们的例子中，我们有 $x_1 = \frac{-3+-2}{2} = -2.5$，如下图所示。

https://doi.org/10.1515/9783110776645-005

![](img/92e57e43727f6e464250ba24b0c885cd_83_0.png)

现在，如果 $f(x_1) = 0$，那么我们就完成了，$x_1$ 就是一个根。否则，要么：(a) $f(x_1)$ 和 $f(a)$ 符号不同，要么 (b) $f(x_1)$ 和 $f(b)$ 符号不同。如果 (a) 成立，那么我们知道根位于 $a$ 和 $x_1$ 之间。如果 (b) 成立，那么根位于 $b$ 和 $x_1$ 之间。在所示的函数中，我们看到 $f(-2.5)$ 是负数。因此，在 $x = -2.5$ 和 $x = -2$ 之间必然存在一个根。$x_1 = -2.5$ 处的函数值约为 $f(-2.5) = -0.08534$。现在我们可以将 $a$ 重新赋值为 $-2.5$，而 $b$ 保持不变。我们可以放大新区间的图形。注意区间 $[-2.5, -2]$ 的宽度是原始区间 $[-3, -2]$ 的一半。

![](img/92e57e43727f6e464250ba24b0c885cd_83_1.png)

现在，$x_2 = \frac{-2.5 + -2}{2} = -2.25$。函数在 $x = -2.25$ 处的值约为 $f(-2.25) = 0.85844$。这实际上比我们最初的猜测离 0 更远，但是，由于区间在缩小，我们可以继续这个过程，直到达到所需的接近实际根的程度。我们称 $x_1$ 为第一个近似值或第一个*迭代值*，$x_2$ 为第二个近似值或第二个*迭代值*，依此类推。从图中我们看到 $f(x_2)$ 与 $f(-2.5)$ 符号不同。因此，我们可以将 $b$ 重新赋值为 $x_2 = -2.25$，$a$ 保持不变，并重复该过程。

![](img/92e57e43727f6e464250ba24b0c885cd_84_0.png)

然后，我们可以找到新区间的中点作为下一个近似值，并继续该过程，直到我们得到一个近似值，它要么是精确的根，要么“足够接近”。前五个迭代值的序列，绘制在 $x$ 轴上，如下图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_84_1.png)

请注意，如果起始区间不同于 $[-3, -2]$，迭代值将会改变。例如，如果起始区间是 $[-2.75, -2]$，那么迭代值会“跳动”得更多，因为根更靠近原始区间的中心。对应于起始区间 $[-2.75, -2]$ 的迭代序列在下图中给出。

![](img/92e57e43727f6e464250ba24b0c885cd_85_0.png)

由于该过程是重复的，它非常适合计算。因此，任务就变成了将刚才描述的过程转化为一个我们可以用 Python 编程的算法。对于任何连续函数 $f(x)$，我们可以使用图形来找到 $a$ 和 $b$ 的初始值，使得 $f(a)$ 和 $f(b)$ 符号不同。从编程的角度来看，我们可以通过考虑两个数 $c$ 和 $d$ 的乘积来测试它们是否符号不同。如果 $cd$ 是负数，那么其中一个数是负数，另一个是正数（因此它们符号不同）。我们可以利用这个事实来测试函数值是同号还是异号。现在我们可以更正式地描述*二分算法*。

## 二分算法

假设 $f(x)$ 是区间 $[a, b]$ 上的连续函数，并且 $f(a)$ 和 $f(b)$ 符号不同，即 $f(a)f(b) < 0$。

1.  令 $x = \frac{a+b}{2}$。
2.  如果 $f(x) = 0$ 或足够接近 0，则退出。
3.  如果 $f(a)f(x) < 0$，则 $f(a)$ 和 $f(x)$ 符号不同。因此，根位于 $a$ 和 $x$ 之间。将 $b$ 重新赋值为 $x$ 并返回步骤 (1)。
4.  如果 $f(x)f(b) < 0$，则 $f(x)$ 和 $f(b)$ 符号不同。因此，根位于 $x$ 和 $b$ 之间。将 $a$ 重新赋值为 $x$ 并返回步骤 (1)。

让我们通过一个例子来演示。

**示例。** 令 $f(x) = \frac{x^4}{10} - 2x^2 - x - 3\sin(x) + 5$。使用 Python 绘制 $x = -5$ 到 $x = 5$ 之间的函数图形，得到如下结果。

![](img/92e57e43727f6e464250ba24b0c885cd_86_0.png)

从图中我们可以看到 $f(x)$ 有多个零点。有一个非常接近 $x = -4$，一个在 $x = -4$ 和 $x = -2$ 之间，一个在 $x = 0$ 和 $x = 2$ 之间，还有一个在 $x = 4$ 和 $x = 5$ 之间。可能还有其他零点，但我们可以看到图中显示的这四个。为了说明该方法，让我们尝试找到 $x = 0$ 和 $x = 2$ 之间的那个零点。注意 $f(0) > 0$ 且 $f(2) < 0$。因此，我们对根的第一个近似值是 $x = \frac{a+b}{2} = \frac{0+2}{2} = 1$。$f(0)$、$f(2)$ 和 $f(x_1)$ 的值在 Python 中如下找到。

**代码：**

```python
import numpy as np

def f(x):
    y = x**4/10 - 2*x**2 + -x - 3*np.sin(x) + 5
    return(y)

a = 0
b = 2
print('f({:.4f}) = {:.4f}'.format(a, f(a)))
print('f({:.4f}) = {:.4f}'.format(b, f(b)))
x = (a+b)/2.0
print('f({:.4f}) = {:.4f}'.format(x, f(x)))
```

**输出：**
f(0.0000) = 5.0000
f(2.0000) = -6.1279
f(1.0000) = -0.4244

Process finished with exit code 0

我们可以看到 $f(0)$ 和 $f(1)$ 符号不同。因此，我们现在知道根位于 0 和 1 之间。所以我们将区间的右端点从 $b = 2$ 重新赋值为 $b = 1$。然后，我们重复该过程。因此，我们可以将根的近似值更新为 0 和 1 的中点，即 $x = \frac{0+1}{2} = \frac{1}{2}$。当我们这样做时，我们得到以下结果。

**输出：**
f(0.0000) = 5.0000
f(1.0000) = -0.4244
f(0.5000) = 2.5680

Process finished with exit code 0

现在，我们看到根必须位于 $x = 0.5$ 和 $x = 1$ 之间。所以，我们将 $a$ 重新赋值为 0.5。每个生成新近似值（一个迭代值）的计算过程称为一次*迭代*。下表总结了前十次迭代的结果。

| 迭代次数 | $a$ | $b$ | $x$ | $f(x)$ |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 2 | 1 | -0.4244 |
| 2 | 0 | 1 | 0.5 | 2.5680 |
| 3 | 0.5 | 1 | 0.75 | 1.1117 |
| 4 | 0.75 | 1 | 0.875 | 0.3497 |
| 5 | 0.875 | 1 | 0.9375 | -0.0363 |
| 6 | 0.875 | 0.9375 | 0.9062 | 0.1570 |
| 7 | 0.9062 | 0.9375 | 0.9219 | 0.606 |
| 8 | 0.9219 | 0.9375 | 0.9297 | 0.0120 |
| 9 | 0.9297 | 0.9375 | 0.9336 | -0.0121 |
| 10 | 0.9297 | 0.9336 | 0.9316 | -0.0001 |

请注意，除非我们希望保存迭代值，否则我们可以简单地用当前迭代值替换前一个迭代值。因此，我们可以对所有迭代值使用同一个变量（本例中为 $x$），而不是 $x_1, x_2, \ldots$。在代码中为每次迭代手动更改 $a$ 和 $b$ 是不合理的。为了使代码循环执行另一次迭代，我们将使用一个 *while 循环*。while 循环的一般格式是

```
while condition:
    statements to be executed
```

缩进非常重要。所有在‘while’语句下缩进的代码都是循环的一部分。部分缩进的代码需要更新涉及while条件的变量。循环将执行多次，直到while条件不满足为止，此时代码将跳转到循环下方的下一行。

由于我们是在寻找函数的根，我们希望持续生成迭代值，直到 $f(x)$ 非常接近零。因此，我们需要类似以下的结构。

```
while |f(x)| > 0.0001:
    statements to be executed
```

我们循环的“截止”值称为*容差*。在当前示例中，容差为0.0001。我们通过使用之前学过的if语句来完成 $a$ 和 $b$ 的重新赋值。现在我们展示一个用于寻找连续函数根的二分法算法版本。代码包含注释，指示算法的每一步。

## 代码：

```
1  import numpy as np
2
3  def f(x):
4      y = x**4/10 -2*x**2 + -x-3*np.sin(x) + 5
5      return(y)
6
7  tol = 0.0001
8  a = 0
9  b = 2
10 #we will do the first iterate before our while loop starts so that we
11 #have a value to test against the tolerance
12 x = (a+b)/2
13 while np.abs(f(x))>tol:
14     print('a={:.5f}  f(a)={:.5f},   b={:.5f}  f(b)={:.5f},   \n15         x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
16     #now decide whether we replace a or b with x
17     if f(a)*f(x) < 0:
18         #root is between a and x so replace b
19         b = x
20     elif f(b)*f(x)<0:
21         #root is between b and x so replace a
22         a = x
23     else:
24         # in this case, f(x) must be 0 and we have found the root
25         # so we will know the root value is x and we can end the loop
26         break
27     #recompute the approximation
28     x = (a+b)/2
29 print('final x =',x)
30 print('final f(x) =',f(x))
```

输出：

```
a=0.00000  f(a)=5.00000,  b=2.00000  f(b)=-6.12789,  x=1.00000  f(x)=-0.42441
a=0.00000  f(a)=5.00000,  b=1.00000  f(b)=-0.42441,  x=0.50000  f(x)=2.56797
a=0.50000  f(a)=2.56797,  b=1.00000  f(b)=-0.42441,  x=0.75000  f(x)=1.11172
a=0.75000  f(a)=1.11172,  b=1.00000  f(b)=-0.42441,  x=0.87500  f(x)=0.34974
a=0.87500  f(a)=0.34974,  b=1.00000  f(b)=-0.42441,  x=0.93750  f(x)=-0.03631
a=0.87500  f(a)=0.34974,  b=0.93750  f(b)=-0.03631,  x=0.90625  f(x)=0.15703
a=0.90625  f(a)=0.15703,  b=0.93750  f(b)=-0.03631,  x=0.92188  f(x)=0.06043
a=0.92188  f(a)=0.06043,  b=0.93750  f(b)=-0.03631,  x=0.92969  f(x)=0.01208
a=0.92969  f(a)=0.01208,  b=0.93750  f(b)=-0.03631,  x=0.93359  f(x)=-0.01211
final x = 0.931640625
final f(x) = -1.3723513678343124e-05

Process finished with exit code 0
```

注意，绝对值是通过 `np.abs` 方法实现的。它在第13行用于检查函数值是否接近零。

现在我们有了一个可工作的二分法程序，我们希望将其封装为一个函数，以便我们可以用它来寻找任何合适函数的根。为此，我们将定义一个名为 `bisect` 的函数，它接受四个参数：要寻找根的函数名称、`a`（根的下界）、`b`（根的上界）和容差。在很大程度上，我们可以简单地将现有代码包装在 `def` 结构中，但有一些重要的更改。请参见以下内容。

## 代码：

```
1  def bisect(f,a,b,tol):
2      #we will do the first iterate before our while loop starts so that we
3      #have a value to test against the tolerance
4      x = (a+b)/2
5      while np.abs(f(x))>tol:
6          print('a={:.5f}  f(a)={:.5f},  b={:.5f}  f(b)={:.5f}, \n7              x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
8          #now decide whether we replace a or b with x
9          if f(a)*f(x) < 0:
10             #root is between a and x so replace b
11             b = x
12         elif f(b)*f(x)<0:
13             #root is between b and x so replace a
14             a = x
15         else:
16             # in this case, f(x) must be 0 and we have found the root
17             # so we will know the root value is x and we can end the loop
18             break
19         #recompute the approximation
20         x = (a+b)/2
21     return x
```

这段代码首先需要注意的是第21行添加的return语句。我们必须返回由该方法找到的根。此外，函数f现在是定义的函数bisect的局部变量。在bisect函数中，f是保存要寻找根的函数名称的变量。因此，我们可以定义任何我们想要寻找根的函数，并将其名称传递给bisect函数。例如，假设我们希望找到 $f(x) = e^x - 3$ 的根。通过观察，我们看到 $f(1)$ 是负数，$f(2)$ 是正数。所以，在 $a = 1$ 和 $b = 2$ 之间有一个根。我们可以在函数定义下方添加以下几行代码来调用bisect函数。

## 代码：

```
22 def shifted_exp(x):
23     y = np.exp(x) - 3
24     return y
25
26 tol = 0.0001
27 a = 1
28 b = 2
29 x = bisect(shifted_exp,a,b,tol)
30 print('final x =',x)
31 print('final f(x) =',shifted_exp(x))
```

输出：

```
a=0.00000  f(a)=-2.00000,  b=2.00000  f(b)=4.38906,  x=1.00000  f(x)=-0.28172
a=1.00000  f(a)=-0.28172,  b=2.00000  f(b)=4.38906,  x=1.50000  f(x)=1.48169
a=1.00000  f(a)=-0.28172,  b=1.50000  f(b)=1.48169,  x=1.25000  f(x)=0.49034
a=1.00000  f(a)=-0.28172,  b=1.25000  f(b)=0.49034,  x=1.12500  f(x)=0.08022
a=1.00000  f(a)=-0.28172,  b=1.12500  f(b)=0.08022,  x=1.06250  f(x)=-0.10640
a=1.06250  f(a)=-0.10640,  b=1.12500  f(b)=0.08022,  x=1.09375  f(x)=-0.01455
a=1.09375  f(a)=-0.01455,  b=1.12500  f(b)=0.08022,  x=1.10938  f(x)=0.03246
a=1.09375  f(a)=-0.01455,  b=1.10938  f(b)=0.03246,  x=1.10156  f(x)=0.00886
a=1.09375  f(a)=-0.01455,  b=1.10156  f(b)=0.00886,  x=1.09766  f(x)=-0.00287
a=1.09766  f(a)=-0.00287,  b=1.10156  f(b)=0.00886,  x=1.09961  f(x)=0.00299
final x = 1.0986328125
final f(x) = 6.15721275165626e-05

Process finished with exit code 0
```

该函数被定义为 `shifted_exp`（平移指数函数）。然后，通过在第8行调用bisect函数来找到根。最后，一旦我们确信函数工作正常，我们应该删除bisect函数内的大多数print语句。此外，当函数完成时，我们可以将函数保存在单独的文件中，并在需要时导入该文件。例如，如果我们将从def语句到return语句的函数（并包括任何导入包的行）保存在名为 *bisectfun.py* 的文件中，那么我们可以用以下代码完成前面的示例。

## 代码：

```
1  import numpy as np
2  from bisectfun import *
3
4  def shifted_exp(x):
5      y = np.exp(x) - 3
6      return y
7
8  tol = 0.0001
9  a = 1
10 b = 2
11 x = bisect(shifted_exp,a,b,tol)
12 print('final x =',x)
13 print('final f(x) =',shifted_exp(x))
```

参见练习1–5。

## 5.2 微分方程的欧拉法

迭代的另一个原因是为给定方程在不同时间获得近似值。这种需求在求解*微分方程*时经常出现。*微分方程*（DE）是包含导数的方程。例如，$\frac{d^2y}{dx^2} + y = 3x - 4$ 是一个微分方程。它是一个*二阶*方程，因为出现的最高阶导数是二阶导数。该微分方程的*解*是一个函数 $y(t)$，当将其代入方程时，能使方程成立。有些微分方程相当容易求解。如果我们有

$$\frac{dy}{dx} = 2x + 1,$$

那么我们可以对两边关于 $x$ 积分以得到解：

$$\frac{dy}{dx} = 2x + 1$$
$$\int \frac{dy}{dx} dx = \int (2x + 1) dx$$
$$y(x) = \frac{2x^2}{2} + x + C$$
$$y(x) = x^2 + x + C,$$

其中 $C$ 是积分常数。因此，在这种情况下，有无限多个函数满足该方程。我们可以验证结果

$$\frac{d}{dx}(x^2 + x + C) =? 2x + 1$$
$$2x + 1 + 0 =? 2x + 1$$
$$2x + 1 = 2x + 1 \quad \checkmark$$

其他微分方程则非常困难（或不可能）显式求解。我们知道 $\frac{dy}{dt} = e^{t^2}$ 必须有一个解，但也已经证明 $\int e^{t^2} dt$ 没有闭式解。因此，我们能做的最好的就是尝试为一系列 $t$ 值获得所需函数的值。如果我们将 $t$ 视为时间，那么我们就是在寻求在指定时间点上 $y$ 的近似值。最早且最直接的寻找此类近似值的方法之一归功于欧拉。*欧拉法*适用于可以整理成以下形式的一阶微分方程：

$$\frac{dy}{dt} = f(y, t).$$

一些例子是

$$\frac{dy}{dt} = \frac{y - t}{2}$$
$$\frac{dy}{dt} = e^t - \cos(t)$$
$$\frac{dy}{dt} = e^{t^2}.$$

回顾微积分I，函数 $g(t)$ 在 $t = a$ 处的切线斜率由 $\frac{dg}{dt}(a) = g'(a)$ 给出，切点为 $(a, g(a))$。然后，我们可以使用直线的点斜式来找到切线方程：

$$y - y_1 = m(t - t_1)$$
$$y - g(a) = g'(a)(t - a)$$
$$y = g'(a)(t - a) + g(a).$$

该方法的核心思想是，当 $t$ 接近 $a$ 时，切线与函数本身非常接近。因此，切线可以为函数提供一个合理的近似。所以，当 $t$ 接近 $a$ 时，$g(t) \approx g'(a)(t-a) + g(a)$。对于进阶读者，该方法依赖于 $g(t)$ 的泰勒级数展开，但此处并不要求具备该知识。现在考虑

$$\frac{dy}{dt} = \frac{y-t}{2}.$$

虽然我们不知道函数 $y(t)$ 的具体公式，但如果知道函数上的一个点 $(t_0, y_0)$，我们就可以利用这个方程求出函数的导数。假设我们已知当 $t = 0$ 时，$y = 1$，并且我们想近似计算 $t = 0.5, 1.0, 1.5, 2.0, 2.5, \dots, 5.0$ 时的函数值 $y$。注意 $t$ 值是等间距的。在这种情况下，相邻值相差 0.5。我们用 $\Delta t$ 表示 $t$ 值之间的间距，将 $t = 0$ 和 $y = 1$ 代入微分方程

$$y'(0) = \frac{1-0}{2} = \frac{1}{2}.$$

此外，点 $(0, 1)$ 处的切线方程为

$$y_{\text{tan}} = y'(0)(t-0) + y(0)$$
$$y_{\text{tan}} = \frac{1}{2}(t) + 1.$$

这意味着，对于接近 0 的 $t$ 值，

$$y(t) \approx \frac{1}{2}(t) + 1.$$

$t$ 越接近 0，近似效果越好。现在我们考虑 $t = 0.5$。那么，

$$y(0.5) \approx \frac{1}{2}(0.5) + 1 = 1.25.$$

这样，我们就得到了 $t = 0.5$ 时 $y$ 的一个近似值。因此，$y$ 图像上的一个点大约是 $(0.5, 1.25)$。由于 $y$ 的斜率不是常数（我们如何知道这一点？），我们需要更新斜率并计算新的切线。我们使用近似点 $(0.5, 1.25)$ 来计算切线的斜率。因此，

$$\frac{dy}{dt} = \frac{y-t}{2}$$
$$= \frac{1.25 - 0.5}{2}$$
$$= \frac{0.75}{2}$$
$$= 0.375$$

然后，更新后的切线方程为

$$y - 1.25 = 0.375(t - 0.5)$$
$$y = 0.375(t - 0.5) + 1.25.$$

这使我们能够得到下一个 $t$ 值 $t = 1$ 对应的近似值。

$$y(1) \approx y'(0.5)(1 - 0.5) + y(0.5)$$
$$= 0.375(0.5) + 1.25$$
$$= 1.4375.$$

现在，我们有了三个近似待求函数的点：$(0, 1)$、$(0.5, 1.25)$ 和 $(1, 1.4375)$。可以制作如下数值表。

| 迭代次数 # | $t$ | $y$ |
| :--- | :--- | :--- |
| 0 | 0 | 1 |
| 1 | 0.5 | 1.25 |
| 2 | 1.0 | 1.4375 |

注意 $t$ 值以 $\Delta t$ 为间隔均匀分布。我们将使用下标来表示迭代次数。因此，$t_0 = 0, y_0 = 1, t_1 = 0.5, y_1 = 1.25$，以及 $t_2 = 1.0, y_2 = 1.4375$。

总体思路是使用最新的近似值来计算斜率。然后，更新切线以找到下一个近似值。因此，通常我们有一个当前的近似点 $(t_{\text{current}}, y_{\text{current}})$。那么，更新后切线的斜率由 $y'(t_{\text{current}}, y_{\text{current}})$ 给出，并使用直线的点斜式来求切线方程。

$$y - y_{\text{current}} = y'(t_{\text{current}}, y_{\text{current}})(t - t_{\text{current}})$$
$$y = y'(t_{\text{current}}, y_{\text{current}})(t - t_{\text{current}}) + y_{\text{current}}$$

利用这条切线，我们可以通过以下公式近似下一个 $y$ 值

$$y_{\text{next}} = y'(t_{\text{current}}, y_{\text{current}})(t_{\text{next}} - t_{\text{current}}) + y_{\text{current}}.$$

如果我们用 $n$ 表示当前迭代，用 $n + 1$ 表示下一次迭代，那么前一个方程可以写成

$$y_{n+1} = y'(t_n, y_n)(t_{n+1} - t_n) + y_n.$$

由于 $t$ 值是等间距的，$t_{n+1} - t_n = \Delta t$，因此方程可以表示为

$$y_{n+1} = y'(t_n, y_n)\Delta t + y_n.$$

这个公式被称为*递推公式*，因为序列的下一项取决于其前面的项。当我们在数学中看到递推时，它通常对应于相关编程代码中的循环结构。因此，应该可以编写一个 Python 程序来计算该微分方程的欧拉迭代。我们希望求解

$$\frac{dy}{dt} = \frac{y-t}{2}, \quad 0 \le t \le 5,$$

其中 $y(0) = 1$。给定的点 $(0,1)$ 被称为*初始条件*，它作为我们近似点集的初始点。我们可以选择近似点的间距（或者等价地，选择要计算的近似点的数量）。对于任意实数区间 $[a, b]$，如果我们在该区间内均匀分布 $n + 1$ 个点，那么我们就有 $n$ 个子区间。这意味着每个子区间的宽度（$\Delta t$）由下式给出

$$\Delta t = \frac{b-a}{n}.$$

那么，让我们在 Python 中将这些整合起来。我们首先在第 7-9 行将方程的右侧定义为一个函数，如下所示。

```python
import numpy
import matplotlib.pyplot as plt

#solve dy/dt = (y-t)/2
#where when t=0, y=1

def rhs(t,y):
    m = (y-t)/2
    return m
```

我们令 $a$ 为初始 $t$ 值，$b$ 为最终 $t$ 值。假设我们想要十一个迭代点，那么 $n = 10$。这允许我们按如下方式计算 $\Delta t$。

```python
#initial t value
a = 0
#final t value
b = 5
#number of intervals
n = 10
#delta t
dt = (b-a)/n
```

我们知道，对于每个迭代点，$t$ 必须增加 $\Delta t$ 的量。$t$ 的起始值是 0，结束值是 5。实现这一要求的方法有很多。一种方法是使用 .arange 方法，如下所示：

```python
t = np.arange(a,b+dt,dt)
```

这会生成一个包含所需 $t$ 值的列表。现在，我们需要计算与每个 $t$ 值相关的近似值。我们将使用 $y_{n+1}$ 的公式来完成此操作，但我们也需要一种叫做 *for 循环* 的结构。我们暂时中断对欧拉方法的讨论，来解释这种循环如何工作。

*for 循环*类似于 while 循环，不同之处在于它遍历一组特定的*索引*值。例如，考虑以下内容。

**代码：**

```python
import numpy as np
t = np.arange(0,10,1)
print(t)
for i in t:
    print(i)
```

第 2 行设置了一个包含数字 0,1,2,...,9 的向量。第 4 行开始一个 *for 循环*。变量 $i$ 在每次循环中取 $t$ 列表中的下一个值。因此，第一次循环时，$i = t[0] = 0$，第二次，$i = t[1] = 1, \dots$，第十次，$i = 9$。在循环内部，程序只是打印 $i$ 的值。因此输出如下所示。

**输出：**

```
[0 1 2 3 4 5 6 7 8 9]
0
1
2
3
4
5
6
7
8
9

Process finished with exit code 0
```

与 *while* 循环一样，我们可以通过缩进语句来包含在每次循环中执行的多个语句。一旦缩进结束，循环定义就完成了。

**示例。** 给定 $n = 5$，计算以下求和：$S = \frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n} = \sum_{k=1}^{n} \frac{1}{k}$。

**代码：**

```python
import numpy as np
n = 5
t = np.arange(1,n+1,1)
print(t)
S = 0
for k in t:
    S = S+1.0/k
print('S =',S)
```

$t$ 值被设置为包含 1, 2, 3, 4, 5。变量 $S$ 将保存求和结果，并初始化为零。然后，在第一次循环中，$k = 1$ 且 $S = S + 1/k = 0 + 1/1 = 1$。

第二次循环，$k = 2$ 且 $S = S + 1/k = 1 + 1/2 = 1.5$。

同样，第三次循环，$k = 3$ 且 $S = S + 1/k = 1.5 + 1/3 = 1.83333333$。

第四次循环，$k = 4$ 且 $S = S + 1/k = 1.83333333 + 1/4 = 2.08333333$。

最后，第五次循环，$k = 5$ 且 $S = S + 1/k = 2.08333333 + 1/5 = 2.28333333$。

注意 $S$ 如何在循环遍历 $k$ 值时累加求和的下一项。程序产生以下结果。

**输出：**

```
[1 2 3 4 5]
S = 2.283333333333333
```

尝试将 $n$ 改为 100。你应该得到以下最终答案：$S = 5.187377517639621$。

回到我们的微分方程，我们希望遍历所有 $t$ 值并计算相关的近似值。当我们计算 $\Delta t = \frac{b-a}{n}$ 时，$n$ 是 $[0, 5]$ 区间内长度为 $\Delta t$ 的子区间数量。实际上总共有 $n+1$ 个近似点。因此，我们需要一个 $y$ 列表，有足够的空间在计算近似值时存储 $n + 1$ 个值。我们希望存储所有迭代值，以便稍后绘制它们或用于计算目的。在 Python 中实现这一点的一种方法是创建一个零列表，如下所示：

```python
y = np.zeros(n+1).
```

然后，我们将在计算出近似值后，用这些值替换零。因此，$y$ 初始包含 $n + 1$ 个零。我们已知初始点，在本例中为 $(0, 1)$。这意味着 $y[0] = 1$。因此，我们可以立即赋值该值，并使用 `for` 循环计算其余部分。由于我们已知 $y_0$，我们需要 $y_1, y_2, \dots, y_n$。因此，我们可以设置一个包含数字 1 到 $n$ 的索引列表。然后，我们将此列表用作 `for` 循环中遍历的数字。开始吧。

```python
import numpy as np
import matplotlib.pyplot as plt

# solve dy/dt = (y-t)/2
# where when t=0, y=1

def rhs(t, y):
    m = (y - t) / 2
    return m

# initial t value
a = 0
# final t value
b = 5
# number of intervals
n = 10
# delta t
dt = (b - a) / n

# create a vector of t-values
t = np.arange(a, b + dt, dt)
# create space for the y-values
y = np.zeros(n + 1)
# create a list of indices
i = np.arange(1, n + 1, 1)
# we know the initial value of y to be 1
y[0] = 1
for k in i:
    # compute the Euler approximation
    # use the right hand side function to get the slope of the tangent line
    m = rhs(t[k - 1], y[k - 1])
    # get the next approximation
    y[k] = m * dt + y[k - 1]
# plot the solution
plt.plot(t, y)
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.ylabel('y')
plt.grid()
plt.show()
```

第 25 行创建了一个从 1 到 $n$ 的整数列表。这些数字充当循环、$t$ 值和 $y$ 值的索引号。微分方程的右侧在第 31 行计算，递归方程在第 33 行实现。递归将结果存储在 $y$ 列表的相应位置。最后，程序绘制近似点，生成表示微分方程近似解的图形。当 $n = 10$ 时，我们得到以下近似解。

![](img/92e57e43727f6e464250ba24b0c885cd_99_0.png)

这个特定的微分方程可以通过解析方法求解，得到真实解为

$$y = t + 2 - e^{\frac{1}{2}t}.$$

$\Delta t$ 的大小影响近似的准确性，因为 $\Delta t$ 表示近似点与切点之间的距离。较大的 $\Delta t$ 值往往会导致更大的误差，因为近似点离切点更远。$\Delta t$ 的值越小，近似效果越好。下一张图显示了 $n = 10$ 和 $n = 100$ 的近似解，以及真实解。请注意，使用 100 个点的近似解明显更接近真实解。

![](img/92e57e43727f6e464250ba24b0c885cd_100_0.png)

必须指出，欧拉方法是一种求解特定类型微分方程的非常简单的方法，但许多微分方程过于复杂，无法使用该方法。此外，欧拉方法的准确性高度依赖于 $\Delta t$。事实上，在许多情况下，如果 $\Delta t$ 太大，该方法将失效。在这种情况下，有许多其他可用方法。其中大多数方法超出了本文的范围，但读者可以研究*隐式微分方程求解器*以获取更多信息，或研究微分方程数值方法的*稳定性*。欧拉方法简单直接，当然也展示了迭代的概念。

假设我们希望如下修改欧拉方法。不使用

$$y_{n+1} = y'(t_n, y_n)\Delta t + y_n,$$

我们使用

$$y_{n+1} = y'(t_{n+1}, y_{n+1})\Delta t + y_n.$$

在第一个方程中，$y_{n+1}$ 仅依赖于已知的值，而在第二个方程中，$y_{n+1}$ 依赖于下一个时间步的导数。因此，我们试图同时找到下一个时间步的导数和函数值。这种方法称为*隐式*方法。我们使用修改后的欧拉方法来处理之前的例子，

$$\frac{dy}{dt} = \frac{y - t}{2}, \quad y(0) = 1$$
$$y_{n+1} = y'(t_{n+1}, y_{n+1})\Delta t + y_n$$
$$y_{n+1} = \frac{y_{n+1} - t_{n+1}}{2} \Delta t + y_n.$$

求解 $y_{n+1}$ 得到

$$y_{n+1} = \frac{y_{n+1} - t_{n+1}}{2} \Delta t + y_n$$
$$2y_{n+1} = (y_{n+1} - t_{n+1})\Delta t + 2y_n$$
$$2y_{n+1} - y_{n+1}\Delta t = -t_{n+1}\Delta t + 2y_n$$
$$(2 - \Delta t)y_{n+1} = -t_{n+1}\Delta t + 2y_n$$
$$y_{n+1} = \frac{-t_{n+1}\Delta t + 2y_n}{2 - \Delta t}.$$

如果我们用 Python 实现这个方案，就可以将传统欧拉方法的结果与刚刚描述的方法（我们将新方案称为*隐式欧拉*方法）进行比较。当 $n = 20$ 时，比较结果如下图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_101_0.png)

我们可以看到，隐式方法与显式方法不同。隐式方法通常更难实现，有时需要使用矩阵来求解方程组。然而，从数值角度来看，隐式方法通常更稳定，对 $\Delta t$ 的依赖性较小。这种稳定性的研究可能会在数值分析或计算分析课程中遇到。

**参见练习 6–7。**

### 5.2.1 微分方程组和高阶微分方程

在许多情况下，我们不是试图求解一个特定的微分方程，而是求解一组或一个*系统*的微分方程。我们尚未涉及的另一个问题是微分方程中存在二阶导数（或更高阶）。令人惊讶的是，如果我们能处理方程组，那么我们也能处理许多高阶方程。

假设，不是

$$\frac{dy}{dt} = \frac{y - t}{2},$$

而是

$$\frac{dx}{dt} = y^2 - x$$
$$\frac{dy}{dt} = \frac{y - x}{2}$$

这是一个*微分方程组*。这个特定的系统有两个方程和两个未知函数 $y(t)$ 和 $x(t)$。我们知道 $x$ 和 $y$ 都是函数，因为导数表明自变量是 $t$（在 $\frac{dy}{dt}$ 和 $\frac{dx}{dt}$ 的底部指定）。目标是找到这些函数的近似值。请注意，$x$ 和 $y$ 都出现在两个方程中。因此，我们必须以某种方式同时求解这些方程。与之前的工作一样，我们需要一些初始条件才能继续，例如每个函数的初始条件。让我们假设 $y(0) = 1$ 和 $x(0) = 1.5$。回想一下，在第 4 章中，我们通过将线性方程组转换为矩阵表示，然后操作矩阵以达到所需形式来处理它们。类似地，我们将把微分方程组转换为矩阵形式。然后，我们将推广欧拉方法，使其可以应用于矩阵表示。我们首先构造一个包含所需函数的列向量

$$\mathbf{Y} = \begin{bmatrix} x(t) \\ y(t) \end{bmatrix}.$$

然后，我们定义向量的导数为每个分量导数的向量

$$\frac{d\mathbf{Y}}{dt} = \begin{bmatrix} \frac{dx}{dt} \\ \frac{dy}{dt} \end{bmatrix} = \begin{bmatrix} x'(t) \\ y'(t) \end{bmatrix}.$$

最后，我们将方程的右侧表示为

$$\mathbf{B} = \begin{bmatrix} y^2 - x \\ \frac{y - x}{2} \end{bmatrix}.$$

因此，该系统可以用向量形式表示为

$$\frac{d\mathbf{Y}}{dt} = \mathbf{B}(x, y, t).$$

这看起来与之前表达的单方程形式非常相似。从这一点开始的细节将表明，我们需要将欧拉方法应用于方程向量形式的每个分量。事实证明，迭代的形式可以很自然地推广到向量形式。我们发现

$$\mathbf{Y}_{n+1} = \mathbf{B}(x_n, y_n, t_n)\Delta t + \mathbf{Y}_n.$$

求解 $0 \le t \le 20$ 的示例系统的代码如下。

```python
import numpy as np
import matplotlib.pyplot as plt

def rhs(t, yvec):
    dy = np.zeros(2)
    dy[0] = yvec[1]**2 - yvec[0]
    dy[1] = (yvec[1] - yvec[0]) / 2
    return dy

# initial t value
a = 0
# final t value
b = 20
# number of intervals
n = 500
# delta t
dt = (b - a) / n

# create a vector of t-values
t = np.arange(a, b + dt, dt)
# create space for the y-values
y = np.zeros((n + 1, 2))
# create a list of indices
i = np.arange(1, n + 1, 1)
y[0, 0] = 1.5
y[0, 1] = 1
for k in i:
    # compute the Euler approximation
    # use the right hand side function to get the slope of the tangent line
    dy = rhs(t[k - 1], y[k - 1, :])
    # get the next approximation
    y[k, :] = dy * dt + y[k - 1, :]
# plot the approximations
```

我们需要花些时间来讨论这段代码与我们为单个方程编写的代码之间的差异。

- 首先，在第4-8行，我们定义了右侧函数。在单个方程的代码中，参数是自变量 $t$ 和因变量（期望的函数）$y$ 的值。在系统版本中，第二个参数将包含系统中每个函数值的向量。变量 `yvec` 的第一个分量将包含 $x(t)$ 的值，第二个分量将包含 $y(t)$ 的值。
- 类似地，单个方程版本返回一个斜率 $m$，而系统版本返回一个向量 $dy$，其中包含每个函数的斜率。
- 变量 $a$、$b$、$n$ 和 $\Delta t$ 在系统版本中与单个方程版本保持不变。
- 在第22行，矩阵被初始化以存储 $x(t)$ 和 $y(t)$ 的近似值。请注意，矩阵的行数等于近似值的数量，列数等于系统中函数的数量（本例中为两列）。因此，第一列将存储 $x(t)$ 的近似值，第二列将存储 $y(t)$ 的近似值。
- $y$ 的第 $0^{\text{th}}$ 行对应于系统的初始条件。因此，由于 $x(0) = 1.5$，第 $0^{\text{th}}$ 列为 1.5，即 $y[0, 0] = 1.5$。同样，由于 $y(0) = 1$，$y$ 的第 $1^{\text{st}}$ 列应为 1，即 $y[0, 1] = 1$。
- 第30行调用 `rhs` 函数进行每次迭代的计算。注意第二个参数是 $y[k, :]$。这是 $y$ 的第 $k^{\text{th}}$ 行，是一个包含两个值的向量（`rhs` 函数所期望的）。
- 第32行计算第 $k^{\text{th}}$ 个时间步（迭代）的 $x(t)$ 和 $y(t)$ 的近似值，并将它们赋值给 $y$ 的第 $k^{\text{th}}$ 行。注意这与单个方程版本 $y[k] = m * dt + y[k-1]$ 有多么相似。斜率 $m$ 被斜率向量 $dy$ 替换，而 $y[k]$ 被 $(k-1)^{\text{st}}$ 级别的向量替换。除此之外，迭代过程是相同的。
- 一旦 `for` 循环完成，两个函数的近似值都存储在 $y$ 中。第34行绘制 $y$ 的第一列，代表 $x(t)$，而第35行绘制第二列，代表 $y(t)$。

这将生成以下图形。

## 94 — 5 次迭代

![](img/92e57e43727f6e464250ba24b0c885cd_105_0.png)

请注意，随着 $t$ 变大，$x(t)$ 和 $y(t)$ 似乎都趋近于 1。这是一个平衡点的例子。我们说系统将在点（$x = 1$，$y = 1$）处达到*稳态*。

在包含两个或三个方程（因此有两个或三个函数）的系统中，通常需要同时检查函数的行为。我们通过绘制所谓的*相图*来实现这一点。你可以将相图视为一条路径的图，其中路径上的点由函数值给出。在我们的例子中，我们可以将 $x(t)$ 视为 $x$ 坐标，将 $y(t)$ 视为 $y$ 坐标。相图将如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_105_1.png)

曲线上的箭头显示了随着时间（t）增加而行进的方向。我们可以看出曲线从 (1.5, 1) 开始，这对应于 x 和 y 的初始条件，并螺旋式地到达点 (1, 1)，这对应于稳态。此外，箭头相对于 t 是均匀间隔的。因此，我们可以看到路径上的速度在开始时比接近稳态时更快（在相同时间内行进的距离更长）。一旦系统达到稳态，速度将为零。相图使我们能够了解两条曲线如何相互作用（这是一幅非常酷的图片）。除了方向箭头外，相图是通过绘制 x 函数的值和相应的 y 函数值来完成的。箭头很有帮助，但不是本文的重点。为完整起见，下面给出了绘制相图（包括箭头）的代码。

```
Code:
1 plt.figure()
2 plt.plot(y[:,0],y[:,1])
3 head = 1
4 tail = 0
5 w = 55
6 dx = y[head,0]-y[tail,0]
7 dy = y[head,1]-y[tail,1]
8 plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
9 numarrows = int((n-head)/w)
10 for i in range(4):
11     head = head + w
12     tail = tail + w
13     dx = y[head,0]-y[tail,0]
14     dy = y[head,1]-y[tail,1]
15     plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
16 plt.xlabel('x(t)')
17 plt.ylabel('y(t)')
18 plt.title('Phase Portrait: IC = (1.5,1)')
19 plt.grid()
20 plt.show()
```

这里有许多技术细节我们没有涉及。事实上，对于某些初始条件，该方法可能会失败，并且系统可能无法求解。如果读者对这些主题感兴趣，可能希望学习*数值分析*和*微分方程*课程。

在结束我们对微分方程组的讨论时，我们将注意力转向高阶微分方程。考虑以下方程：

$$\frac{d^2y}{dt^2} - \mu(1-y^2)\frac{dy}{dt} + y = 0.$$

这个方程被称为*范德波尔方程*，出现在包含真空管的电路研究中。我们称该方程为二阶方程，因为最高阶导数是二阶导数。那么，这与微分方程组有什么关系呢？我们的策略是将高阶方程转化为一阶方程组。然后，我们可以使用前面讨论的方法。为了进行转换，我们引入第二个函数，比如 $x(t)$，并将其定义为 $y(t)$ 的导数。即，$x(t) = y'(t)$。那么，$x'(t) = y''(t)$。因此，范德波尔方程可以写成

$$x'(t) - \mu(1 - y^2)x(t) + y(t) = 0$$
$$y'(t) = x(t).$$

从第一个方程解出 $x'$ 得到

$$x'(t) = \mu(1 - y^2)x - y$$
$$y'(t) = x(t).$$

因此，原始的二阶方程被表示为两个一阶方程的系统。然后，我们可以使用系统的欧拉方法来近似 $x(t)$ 和 $y(t)$ 的解。请注意，最感兴趣的近似值是 $y(t)$ 的近似值，因为它是原始方程中唯一的函数。与之前的例子一样，我们需要每个函数的初始条件。通常，这些条件由问题的背景决定。在这个简化的学术环境中，我们没有这样的背景。为了说明目的，假设 $x(0) = 1, y(0) = 1$，且 $\mu = 1$。求解 $0 \le t \le 20$ 的系统，得到 $x(t)$ 和 $y(t)$ 的以下图形。

![](img/92e57e43727f6e464250ba24b0c885cd_107_0.png)

函数 $y(t)$ 被称为*范德波尔振荡器*，我们可以看到它是一个周期函数。对于任何光滑的周期函数，其导数也必须是具有相同周期的周期函数（为什么？）。从 $x(t)$ 的图中可以清楚地看出这一点。由于函数是周期性的，相图也将变成周期性的。这意味着一旦函数建立了它们的周期性，它将反复描绘出相同的环路。系统的相图如下图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_108_0.png)

以下是计算近似值并生成图形的代码。

```python
import numpy as np
import matplotlib.pyplot as plt

def rhs(t,yvec):
    mu = 1
    dy = np.zeros(2)
    dy[0] = mu*(1-yvec[1]**2)*yvec[0]-yvec[1]
    dy[1] = yvec[0]
    return dy

#initial t value
a = 0
#final t value
b = 20
#number of intervals
n = 500
#delta t
dt = (b-a)/n

#create a vector of t-values
t = np.arange(a,b+dt,dt)
#create space for the y-values
y = np.zeros((n+1,2))
#create a list of indices
i = np.arange(1,n+1,1)
y[0,0] = 1
y[0,1] = 1
for k in i:
    #compute the Euler approximation
    #use the right hand side function to get the slope of the tangent line
    dy = rhs(t[k-1],y[k-1,:])
    #get the next approximation
    y[k,:] = dy*dt+y[k-1,:]
#plot the approximations
plt.plot(t,y[:,0])
plt.plot(t,y[:,1])
#plot true solution
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.grid()
plt.legend(['x(t)','y(t)'])
plt.figure()
plt.plot(y[:,0],y[:,1])
head = 1
tail = 0
w = int(n/12)
dx = y[head,0]-y[tail,0]
dy = y[head,1]-y[tail,1]
plt.arrow(y[head,0],y[head,1],dx,dy,width=.01)
numarrows = int((n-head)/w)
for i in range(4):
    head = head + w
    tail = tail + w
    dx = y[head,0]-y[tail,0]
    dy = y[head,1]-y[tail,1]
    plt.arrow(y[head,0],y[head,1],dx,dy,width=.025)
plt.xlabel('x(t)')
plt.ylabel('y(t)')
plt.title('Phase Portrait: IC = (1,1)')
```

plt.grid()
plt.show()

参见练习 8。

### 5.2.2 插值——使用近似值

在上一节中，我们获得了范德波尔振荡器在特定 $t$ 值处的近似值。在我们的例子中，我们求解了 $0 \le t \le 20$，其中 $n = 500$。因此，对于从 0 开始、间隔为 0.04 单位的 $t$ 值，我们得到了 501 个 $y$ 的近似值。前十个近似点在下表中给出。

| t | 0.000 | 0.040 | 0.080 | 0.120 | 0.160 | 0.200 | 0.240 | 0.280 | 0.320 | 0.360 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | 1.000 | 1.040 | 1.078 | 1.115 | 1.150 | 1.182 | 1.212 | 1.240 | 1.266 | 1.289 |

一个随之而来的问题是：‘如果我们需要 $y(c)$，而 $c$ 不是我们已有近似值的 $t$ 值之一，该怎么办？’ 假设我们希望近似 $y(0.0732)$？找到这种近似值最常用的方法是使用*线性插值*。其思想是构造一个线性函数，连接围绕感兴趣 $t$ 值的已知近似点。然后使用该线性函数来找到所需的 $y$ 值。对于 $t = 0.0732$，周围的 $t$ 值将是 0.040 和 0.080。因此，对应的 $(t,y)$ 对是 $(0.040, 1.040)$ 和 $(0.080, 1.078)$。我们使用代数方法来找到包含这些点的直线方程。

$$m = \frac{y_2 - y_1}{t_2 - t_1}$$
$$m = \frac{1.078 - 1.040}{0.08 - 0.04}$$
$$m = 0.95$$

点斜式
$$y - y_1 = m(t - t_1)$$
$$y - 1.040 = 0.95(t - 0.04)$$
$$y = 0.95t + 1.002$$

现在，我们可以通过将 $t = 0.0732$ 代入刚刚找到的线性函数来近似 $y(0.0732)$。因此，

$$y(0.0732) \approx 0.95(0.0732) + 1.002 = 1.07154.$$

当我们需要在已计算值的范围内寻找近似值时，可以使用这种插值方法。以下代码提供了一个执行此插值的简单函数。

**代码：**

```python
import numpy as np

# x 是新的输入值，t 是 x 值的向量
# y 是 y 值的向量
def interp(x,t,y):
    n = len(t)
    startindex = 0
    # 找到新 x 值所在的索引区间
    while t[startindex]<x:
        startindex = startindex + 1
    startindex = startindex - 1
    endindex = startindex +1
    # 插值斜率
    m = (y[endindex]-y[startindex])/(t[endindex]-t[startindex])
    # 使用点斜式计算近似值
    y_of_x = m*(x-t[startindex])+y[startindex]
    return y_of_x

# 开始主程序
t = np.array([0.000, 0.040, 0.080, 0.120, 0.160,
              0.200, 0.240, 0.280, 0.320, 0.360])
y = np.array([1.000, 1.040, 1.078, 1.115, 1.150,
              1.182, 1.212, 1.240, 1.266, 1.289])

# 近似 y(0.0732)
x = 0.0732
yinterp = interp(x,t,y)
print('y({}) = {:.5f}'.format(x,yinterp))
```

**输出：**

y(0.0732) = 1.07154

Process finished with exit code 0

**参见练习 9。**

## 5.3 练习

1.  (a) 修改二分法函数，使其除了返回近似解外，还返回达到指定容差所需的迭代次数。
    (b) 在区间 $[-1, 4]$ 上绘制函数 $f(x) = x^3 - 100 \cos(x)$ 的图像。
    (c) 使用 0.0001 的容差找到该函数的根。

2.  (a) 更改二分法中的循环条件，使得当两次连续迭代值之差小于指定容差时停止迭代。
    (b) 找到与问题 1 中相同的根。比较每种停止准则所需的迭代次数。
    (c) 你认为哪种停止方法更好？

3.  某种细菌的种群数量遵循以下函数形式：

    $$P(t) = \begin{cases} e^t & \text{if } 0 \le t < 3 \\ \frac{at+3}{t+5} & \text{if } t \ge 3. \end{cases}$$

    使用二分法算法找到使函数连续的 $a$ 值。

4.  求 $f(x) = e^x \sin(x) - \frac{x^2}{2} + 5$ 在 $-1 \le x \le 3$ 时的最大值。

5.  我们在微积分第一学期学到的另一种求根方法是牛顿法。编写一个 Python 函数来实现牛顿法求根。然后，使用初始猜测值 $x_0 = 1$ 重复问题 1。比较两种方法的迭代次数。如果初始猜测值改为 $x_0 = -1$ 会发生什么？

6.  (a) 修改显式欧拉格式的代码，将其定义为一个函数。应该包含哪些参数？
    (b) 使用该函数求解微分方程

    $$\frac{dy}{dx} = x^2 - \sin(x).$$

    在区间 0 到 $2\pi$ 上使用步长 0.1，初始条件 $y(0) = 0$。绘制近似解的图像。

    (c) 我们可以解析求解上述方程，得到 $y = \frac{x^3}{3} + \cos(x) - 1$。将真实解与近似解绘制在同一张图上。

7.  编写一个 Python 程序，使用显式和隐式欧拉方法求解

    $$\frac{dy}{dt} = \cos(t) + e^{-t}y$$

    其中 $0 \le t \le 20$。设 $y(0) = 0$，在区间 0 到 $2\pi$ 上使用步长 0.05。将两种近似解绘制在同一坐标轴上。

8.  自然界中常见的一种关系是捕食者与其猎物之间的关系。在某些假设下，捕食者和猎物的种群数量可以用以下微分方程组建模：

    $$\frac{dX}{dt} = aX - bXY$$
    $$\frac{dY}{dt} = cY + dXY,$$

    其中 $X$ 代表猎物种群数量，$Y$ 代表捕食者种群数量，$a$ 和 $b$ 代表出生率和死亡率，$c$ 和 $d$ 是相互作用参数。

    使用欧拉方法在时间区间 $t = 0$ 到 $t = 365$（$t$ 以天为单位）上求解该微分方程组。通过试错法确定合适的 $n$ 值（从而确定 $\Delta t$）。使用以下数值：

    $$a = 0.04$$
    $$b = 0.0005$$
    $$c = -0.1$$
    $$d = 0.0005$$
    $$X(0) = 50$$
    $$Y(0) = 10.$$

    (a) 在同一张图上绘制整个时间段内捕食者和猎物的种群数量。种群数量是周期性的吗？使用 50,001 个点（$\Delta t = \frac{t_{final}-t_0}{50000}$）。为什么是或为什么不是这种情况？
    (b) 使用 $X$ 和 $Y$ 的近似值绘制相图。利用相图解释每个物种的种群循环。你不需要在相图中添加箭头。

9.  假设我们有第 5.2.2 节开头给出的十个近似点。设 $\mathbf{t}$ 是一个时间值向量，包含 0 到 0.36 之间的 76 个均匀分布的值，即

    $$\mathbf{t} = [0, .0048, .0096, \dots, 0.36].$$

    编写一个 Python 程序，找到与每个 $t$ 值相关的近似值，并将原始的十个点和新的 76 个点绘制在同一张图上。

# 6 统计学

我们现在将注意力转向分析大型数据集的项目。我们将考虑两种一般类型的项目：

- 使用数据推断关于更大群体（称为总体）结论的项目。
  - 这通常通过假设检验或置信区间来完成。
- 使用数据基于已知结果预测结果的项目。
  - 这通常通过某种类型的回归来完成。

我们将在本章后面研究这两种情况；但是，首先，我们必须讨论如何获取此类项目的数据。

## 6.1 文件处理

处理大量数据时，我们必须有检索、过滤和保存数据的方法。这通常通过数据文件来完成。因此，我们需要了解 Python 如何打开和关闭数据文件，以及如何从文件读取数据和向文件写入数据。最常见的数据文件类型之一是*逗号分隔值*文件。它使用 .csv 作为文件名的扩展名。文件的格式使得数据值由逗号分隔。文件的每一行对应一条数据记录，该记录包含与实验的一次实例或观察相关的所有值。例如，我们找到了提供巴西 122 个气象站每小时地表气候测量数据的数据。数据文件可以在这里找到：https://www.kaggle.com/PROPPG-PPG/hourly-weather-surface-brazil-southeast-region。文件名是 *brazilclimate.csv*。当我们找到感兴趣的数据文件时，首先尝试的事情之一可能是用 Microsoft Excel 打开它。Excel 可以打开 .csv 文件，但在这种情况下，文件太大，Excel 无法加载其包含的所有数据。这给了我们第一个理由使用像 Python 这样的工具来分析数据。然而，用 Excel 加载文件的一部分确实可以让我们看到文件中包含的数据类型。Excel 窗口的屏幕截图如下图 6.1 所示。检查电子表格可以发现关于数据的几件事：

- 有 31 列，表示每行有 31 个不同的测量值；
- 工作表包含列标题
  - 我们可以理解许多标题，但有些可能需要调查（回到数据源）；
- 数据类型多种多样，包括数字、日期和字符串；
- 显然，工作表中存在一些缺失或错误的数据
  - 有一些零似乎不正确，并且有许多单元格留空。

https://doi.org/10.1515/9783110776645-006

## 6.1 数据清洗

我们需要尽可能解决数据中的问题。有时，我们会丢弃记录，有时我们可以修正它们。这个“修复”数据问题的过程被称为*数据清洗*。例如，数据中有一个名为*prcp*的列。在电子表格中，该列的值似乎要么缺失，要么为零。是否总是如此？如果是，我们可以丢弃该列。那么，让我们调查一下*prcp*是否曾为非零值。为此，我们需要打开文件并逐个读取*prcp*的每个值，看看它是否曾为非零值。为简单起见，我们将文件存储在与Python程序相同的文件夹中。如果数据文件在不同的文件夹中，那么我们将需要使用文件路径来指示文件的位置。考虑以下代码。

**代码：**

```
1  climate_file = open('brazilclimate.csv', 'r')
2  count = len(climate_file.readlines())
3  print('Number of lines in the file is', count)
4  climate_file.close()
```

代码的第1行执行了一个open语句。该语句打开文件以进行处理。第二个参数中的'r'表示文件允许被读取，但不能被写入。文件可以为读取（r）、写入（w）、同时读写（rw）或追加（a）而打开。我们稍后将讨论写入文件。文件被分配了一个文件标识符（fid）*climate_file*。fid名称可以是任何有效的变量名。在第2行，*climate_file.readlines()*读取文件的每一行并将信息存储在计算机的内存中。*len*函数返回读取的行数。第3行然后打印出文件中包含多少行。最后，任何打开的文件都应在程序结束前关闭。因此，第4行关闭了文件。代码的输出如下。

输出：
Number of lines in the file is 9779169

Process finished with exit code 0

我们看到文件中有近1000万条数据记录。为了说明目的，创建了第二个文件`smallclimate.csv`，其中仅包含`brazilclimate.csv`的前3,000行。我们将使用这个较小的文件，因为它允许我们展示更有意义的输出。例如，如果我们决定显示所有`prcp`为非零的行，较大的文件可能包含数千条这样的记录。显示所有这些记录将没有帮助。要查看`prcp`是否包含任何非零值，我们需要查看每条记录以了解`prcp`的值是什么。这要求我们将每一行数据分解为其单独的字段（列）。我们不会同时读取所有行（`.readlines()`），而是逐行读取，找到`prcp`列，获取其值，并判断该值是否为非零。一种实现方法是使用以下代码。

```
Code:
1  climate_file = open('smallclimate.csv','r')
2  #we know the first line of this file contains headers of the columns
3  record = climate_file.readline()
4  #set up a counter to know what line we are on
5  count = 1
6  #set up a counter to count number of nonzero values for prcp
7  num_non0 = 0
8  #read lines until you reach a blank line, then assume you are done
9  while record != '':
10      record = climate_file.readline()
11      #split the record into its separate columns
12      record_vector = record.split(',')
13      #prcp is the 15th column.  in Python, that is index 14
14      #convert from a string to value
15      if record_vector[14] == '':
16          prcp = 0
17      else:
18          prcp = float(record_vector[14])
19          if prcp != 0.0:
20              num_non0 = num_non0 + 1
21              print('prcp = {:.4f} in record #{}.'.format(prcp,count))
22      count = count + 1
23  print('The number of nonzero values is {}.'.format(num_non0))
24  climate_file.close()
```

程序的输出如下。

**输出：**

```
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/basics4.py", line 18,
    in <module>
      if record_vector[14] == '':
IndexError: list index out of range
prcp = 0.6000 in record #1726.
prcp = 0.2000 in record #1860.
prcp = 0.2000 in record #1980.
.
.
.
prcp = 0.2000 in record #2980.

Process finished with exit code 1
```

这个小程序向我们展示了关于访问文件信息以及我们需要意识到的一个重要错误的很多内容。我们将逐步详细解释这个程序。

*第1行：* 打开数据文件以供读取。

*第3行：* 由于我们知道文件的第一行包含标题，我们读取它，以便我们的文件指针实际上指向第二行。没有必要在标题行中查找*prcp*值。注意该方法是`.readline()`，而不是`.readlines()`。文件中的这一行作为一个长字符串存储在变量*record*中。

*第5行：* 我们可能想知道当前正在访问文件的哪一行。因此，我们在程序中设置了一个名为*count*的计数器来跟踪文件中的位置。

*第7行：* 同样，我们想知道为*prcp*找到了多少个非零值。因此，一个计数器被初始化为0，并在我们找到非零值时进行更新。非零值的数量将存储在变量*num_non0*中。

*第9行：* 我们使用while循环来读取文件的每一行。假设是，如果一行是空的，那么我们一定是在文件的末尾，代码应该退出循环。我们使用`record != ''`来测试这个条件。然而，我们将看到这个假设是不正确的。

*第10行：* 这一行读取文件中的下一条记录（行）。该记录存储为一个长字符串，其中包含分隔数据字段的逗号。

*第12行：* 为了将第10行检索到的长字符串分割成单独的字段（或列），我们使用.split方法。命令record.split(',')在record字符串中搜索逗号。它使用逗号来分隔字符串中的单独字段，并创建一个向量，其中每个字段作为向量的一个元素。例如，文件中的行可能如下所示：

```
178,SÃO GONÇALO,237.00,-6.835777,-38.311583,A333,São Gonçalo, ...
```

一旦执行了split，record_vector将是：

```
['178', 'SÃO GONÇALO', '237.00', '-6.835777', '-38.311583', 'A333', 'São Gonçalo', ...]
```

注意record_vector的元素是字符串。

*第15-18行：* 这几行决定了prcp字段是否具有非零值。由于prcp字段在第15列，它将在record_vector的第14个索引中。因此，测试record_vector == ''是在检查值是否为空。如果是，那么我们可以假设该值为零。因此，我们将一个名为prcp的变量赋值为零。如果该字段不为空，那么我们进入if块的else部分。由于我们知道该字段不为空，我们需要确定该字段中的值。该字段的当前内容是字符串形式。因此，我们需要将字符串转换为浮点数。这是通过使用float函数应用于record_vector[14]并在第18行将结果值赋给prcp来完成的。此时，prcp保存了第15列的值。如果该列为空，则值为零。

*第19-21行：* 在第19行，我们测试prcp中的值是否为非零。如果是，我们增加非零条目的计数（第20行）并在屏幕上打印该数量（第21行）。由于降水量不能为负，可能值得稍微修改代码以查看prcp的值是负还是正。负值将表示数据中的错误。

*第22行：* 在while循环的底部，我们增加count以表示我们正在移动到文件的下一行。

*第23行：* 一旦while循环完成，代码将显示找到的非零条目的总数。

*第24行：* 数据文件被关闭，程序结束。

现在，从输出中，我们看到出了问题。有一条消息表明语句if record_vector[14] == '':存在问题。更准确地说，消息表明“下标超出范围”。这意味着该记录中没有15个条目，但循环条件在记录为空时终止循环。问题在于记录是在while循环开始时读取的。循环。因此，最后一条记录被读取，代码尝试在 while 语句检查记录是否为空之前处理该记录。我们需要将 `.readline` 命令移动到 while 循环的底部。然而，这会导致第一条记录出现问题。我们已经读取了标题行，尝试将标题 `prcp` 转换为数字时会出错。因此，我们需要在 while 循环开始之前读取第二条记录。然后，代码应该能完全运行。修改后的代码和输出如下所示。

代码：

```
1  climate_file = open('smallclimate.csv','r')
2  #we know the first line of this file contains headers of the columns
3  record = climate_file.readline()
4  #set up a counter to know what line we are on
5  count = 1
6  #set up a counter to count number of nonzero values
7  num_non0 = 0
8  # read the second line (which is the first line containing actual data)
9  record = climate_file.readline()
10 #read lines until you reach a blank line, then assume you are done
11 while record != "":
12     record = climate_file.readline() #move to bottom of the loop
13     #split the record into its separate columns
14     record_vector = record.split(',')
15     #prcp is the 15th column.  in Python, that is index 14
16     #convert from a string to value
17     if record_vector[14] == '':
18         prcp = 0
19     else:
20         prcp = float(record_vector[14])
21         if prcp != 0.0:
22             num_non0 = num_non0 + 1
23             print('prcp = :.4f in record #.'.format(prcp,count))
24     count = count + 1
25     record = climate_file.readline()
26 print('The number of nonzero values is .'.format(num_non0))
27 print('There were  records processed.'.format(count))
28 climate_file.close()
```

代码的更改以蓝色显示。

输出：

prcp = 0.6000 in record #1726.
prcp = 0.2000 in record #1860.
prcp = 0.2000 in record #1980.
.
.
.
prcp = 0.2000 in record #2980.
The number of nonzero values is 39.
There were 3000 records processed.

Process finished with exit code 0

我们现在可以看到代码运行没有错误。在 3,000 条记录中有 39 个非零值。如果 *prcp* 实际上是我们希望分析的量，我们可能希望编写一个新的数据文件，其中用零代替空白。我们稍后将处理这个问题。假设我们有一个项目，旨在根据一年中的时间和地点研究降水量和最高温度。那么，我们几乎不需要 *brazilclimate.csv* 文件中包含的数据。因此，我们将创建一个新的“干净”文件，其中只包含感兴趣的数据。

我们仍然希望将 prcp 列中的空白替换为零，此外，我们还想检查温度、日期和站点 ID 字段。当我们检查标题时，可以确定需要哪些列：

| 字段名称 | 列 |
|---|---|
| 站点 ID | 1 |
| 纬度 | 4 |
| 经度 | 5 |
| 年份 | 11 |
| 月份 | 12 |
| 日期 | 13 |
| 小时 | 14 |
| 降水量 | 15 |
| 最高温度 | 22 |

我们将像以前一样处理降水量中的空白。如果站点 ID 或温度为空白，那么我们就有其他问题。由于没有明确的方法来处理这种可能性，我们将丢弃任何有此类问题的记录。如果我们有站点 ID，我们可以修复纬度和经度空白（我们可以使用具有相同站点 ID 的另一条记录的纬度和经度值）。我们必须决定如果日期字段为空白该怎么办。目前，如果年份或月份为空白，我们将丢弃该记录。最后，我们将清理后的数据存储在名为 *tempstudy.csv* 的文件中。这次我们将处理较大的文件。因此，我们将从 *brazilclimate.csv* 读取数据，并将数据写入 *tempstudy.csv*。让我们确定一个计划，使用以下选项按所需方式处理文件。

- 如果站点 ID、最高温度、年份或月份为空白，则丢弃该记录。
- 如果纬度或经度为空白且站点 ID 为空白，则丢弃该记录。
- 如果纬度或经度为空白且站点 ID 不为空白，则查找正确的纬度和经度
    - 如果需要，我们将在编写逻辑之前测试是否有任何记录满足此条件。
- 如果降水量为空白，则使用零值。

处理文件的代码如下。

# 代码：

```
1  # open the climate file for reading
2  climate_file = open('brazilclimate.csv','r')
3  # open the new (output) file for writing. If the file does not exist,
4  # it is created.
5  temperature_file = open('tempstudy.csv','w')
6  # write the headers to the output file.  the \n is a next line indicator
7  headerline = 'ID,lat,long,year,month,day,hour,precip,temp\n'
8  temperature_file.write(headerline)
9  # we know the first line of the input file contains headers of the columns
10 record = climate_file.readline()
11 # set up a counter to know what line of the input file we are on
12 count = 1
13 # set up counters to count the number of records that are corrected and
14 # the number of records that are discarded
15 corrected_recs = 0
16 discarded_recs = 0
17 # get the first non-header line (this is the first line with actual data)
18 record = climate_file.readline()
19 # read lines until you reach a blank line, then assume you are done
20 while record != "":
21     # initialize a variable (discard flag) to indicate whether
22     # the record should be discarded
23     # 0 = keep the record (write to the new file),
24     # -1 = discard the record (do not write to the new file)
25     # discarded records are not deleted from original file
26     # initialize the flag to "keep"
27     discardflag = 0
28     # this just lets me know that the program is progressing through the file
29     # by printing to the screen every millionth record
30     if count%1000000 == 0:
31         print(count)
32     # split the input record into its separate columns
33     record_vector = record.split(',')
34     # check station ID, year, month, temperature for blanks the \ allows us to
35     # continue the code line to the next line for readability
36     if record_vector[0] == '' or record_vector[10] == '' \
37             or record_vector[11] == '' or record_vector[21] == '':
38         # if any of them is blank, set the discard flag and increment the
39         # the discarded records counter
40         discardflag = -1
41         discarded_recs = discarded_recs + 1
42     # see if there are any blank lat/long values that have a station id
43     if record_vector[3] == '' or record_vector[4]=='':
44         if record_vector[0] != '':
45             print('need to look up station id')
46         else:
47             # if the lat and long and id are all blank, discard the record
48             discardflag = -1
49     # now replace blank precip values with 0.  only need to do this in the new
50     # file
51     if record_vector[14] == '':
52         record_vector[14] = '0'
53         # increment corrected records counter
54         corrected_recs = corrected_recs + 1
55     # build and write the record to the output file
56     if discardflag == 0:
57         # temp_record holds the record to be written
58         # the + will just concatenate the strings.  the \ is a line
59         # continuation character
60         # we are building a string with all the desired
61         # fields separated by commas
62         temp_record = record_vector[0]+','+record_vector[3]+','\
63         +record_vector[4]+','+record_vector[10]+','+record_vector[11]+','\
64         +record_vector[12]+','+record_vector[13]+','+record_vector[14]+','\
65         +record_vector[21]+'\n'
66         # write to the output file
67         temperature_file.write(temp_record)
68     # read the next line of input
69     record = climate_file.readline()
70     count = count+1
71     # go back to the top of the loop
72 # the loop is complete
73 # close the files
74 climate_file.close()
75 temperature_file.close()
76 # print the counts
77 print('Number of discarded records:',discarded_recs)
78 print('Number of corrected records:',corrected_recs)
```

输出结果如下所示。

```
Output:
1000000
2000000
3000000
4000000
5000000
6000000
7000000
8000000
9000000
Number of discarded records: 26
Number of corrected records: 8371184

Process finished with exit code 0
```

代码中包含了大量注释，建议读者逐步调试代码，特别是其中的 `if` 结构，以了解代码如何处理文件中可能出现的问题。'need to look up station id' 这条信息从未显示，表明我们无需处理经纬度问题，因为数据中不存在此类问题。请注意，第 67 行将较短的记录写入了文件 *tempstudy.csv*。第 5 行打开文件时，如果文件不存在则会创建它。每次执行代码时，文件都会被重写。如果我们希望向现有文件追加内容，则需要在 `open` 语句中使用 `'a'` 选项以追加模式打开文件。*tempstudy.csv* 文件的前几行如下所示。

```
tempstudy.csv
ID,lat,long,year,month,day,hour,precip,temp
178,-6.835777,-38.311583,2007,11,6,0,0,29.7
178,-6.835777,-38.311583,2007,11,6,1,0,29.9
178,-6.835777,-38.311583,2007,11,6,2,0,29.0
178,-6.835777,-38.311583,2007,11,6,3,0,27.4
178,-6.835777,-38.311583,2007,11,6,4,0,26.3
.
.
.
```

现在我们已经得到了可用于分析的清洗后数据，接下来编写一个程序来计算每年每个月的平均降水量和平均气温。实现这一目标的方法有很多。我们的方法如下：

1.  读取 `tempstudy.csv` 文件的每一行。
2.  对于每条记录，确定其所属的月份、降水量和最高温度。
3.  将降水量累加到该月的当前降水量总和中。
4.  将最高温度累加到该月的温度总和中。
5.  递增一个计数器，以记录该月有多少条观测数据。
6.  当所有记录读取完毕后，将总和除以各月的观测数量。

程序代码如下。

Code:

```
1 import numpy as np
2 import matplotlib.pyplot as plt
3 np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
4 
5 # open the temp study file for reading
6 temperature_file = open('tempstudy.csv','r')
7 # we know the first line of this file contains headers of the columns
8 record = temperature_file.readline()
9 # set up a matrix to hold what we need
10 # we need a row for each month and columns for
11 # total precip, total temperature, and number of observations
12 tempsummary = np.zeros((12,3))
13 # read lines until you reach a blank line, then assume you are done
14 temprec = temperature_file.readline()
15 count = 0
16 while temprec != '':
17     if count%1000000 == 0:
18         print(count)
19     # split the record into fields
20     tempvec = temprec.split(',')
21     # get the month, precipitation, and temperature for this observation
22     mth = int(tempvec[4])
23     precip = float(tempvec[7])
24     temp = float(tempvec[8])
25     tempsummary[mth-1,0] = tempsummary[mth-1,0] + precip
26     tempsummary[mth-1,1] = tempsummary[mth-1,1] + temp
27     tempsummary[mth-1,2] = tempsummary[mth-1,2] + 1
28     temprec = temperature_file.readline()
29     count = count + 1
30 temperature_file.close()
31 tempsummary[:,0] = tempsummary[:,0]/tempsummary[:,2]
32 tempsummary[:,1] = tempsummary[:,1]/tempsummary[:,2]
33 print(tempsummary)
```

第 1–3 行是与之前类似的常规导入和格式化语句。第 6 行打开了我们用上一个程序创建的文件。这次文件是以读取模式打开的。与其他示例一样，我们读取了标题行，以便文件指针实际指向数据记录。为了计算平均值，我们需要对所有降水量和所有温度值求和，然后除以观测数量。我们将使用一个矩阵来存储必要的信息。第 12 行建立了该矩阵。由于我们需要计算每个月的平均值，因此矩阵将有 12 行。第 0 行对应一月，第 1 行对应二月，依此类推。我们将使用第 0<sup>th</sup> 列来累加降水量，第 1<sup>st</sup> 列来累加温度，第 2<sup>nd</sup> 列来记录观测数量。因此，该矩阵是 12 × 3 的，并初始化为全零。第 14 行读取了第一条实际数据记录。我们带着这条数据记录进入 `while` 循环。第 20 行将数据记录拆分为其组成字段（此时所有字段都是字符串）。第 22–24 行将记录中的月份、降水量和温度值转换为数字。要更新的矩阵行号比月份值小 1。第 25 行取第 0 列的当前值，并将新的降水量值加到其上。因此，它是在对所有降水量值求和。第 26 行对温度执行相同的操作。第 27 行对当月的记录（观测）数量求和。`while` 循环完成后，`tempsummary` 矩阵就拥有了计算平均值所需的所有组成部分。文件被关闭，因为我们不再需要它了。

为了计算平均值，我们可以建立另一个矩阵，或者重用我们已有的矩阵。`tempsummary` 矩阵的每一行当前包含以下信息：

| 第 0 列 | 第 1 列 | 第 2 列 |
| :--- | :--- | :--- |
| 该月所有降水量值的总和 | 该月所有温度值的总和 | 该月的观测总数 |

因此，我们需要将第 0 列和第 1 列除以第 2 列。这在第 31 和 32 行完成。在第 31 行，

```
tempsummary[:,0] = tempsummary[:,0]/tempsummary[:,2],
```

我们取第 0<sup>th</sup> 列 `[:, 0]`，并将这些条目除以第 2<sup>nd</sup> 列 `[:, 2]` 中的条目（逐元素除法）。然后，我们用该除法的结果替换当前的第 0<sup>th</sup> 列。因此，第 0<sup>th</sup> 列现在存储的是每个月的平均降水量。类似地，第 32 行用每个月的平均温度替换了第 1<sup>st</sup> 列。最后，显示了汇总矩阵。程序的输出如下。

Output:

```
0
1000000
2000000
3000000
4000000
5000000
6000000
7000000
8000000
9000000
[[     0.270    22.634 819888.000]
 [     0.171    23.114 749424.000]
 [     0.201    22.483 822384.000]
 [     0.110    21.651 797856.000]
 [     0.059    19.194 827304.000]
 [     0.050    18.303 811522.000]
 [     0.038    18.539 850433.000]
 [     0.030    19.508 860852.000]
 [     0.065    21.132 848951.000]
 [     0.129    22.176 795171.000]
 [     0.239    21.963 780197.000]
 [     0.277    22.995 815160.000]]

Process finished with exit code 0
```

从输出中，我们可以看到，例如，一月份的平均小时降水量为 0.27 毫米，五月份的平均最高温度为 19.194 摄氏度。我们可能希望将这些值绘制成图表。要绘制月降水量值图，我们可以添加以下代码行：

```
m = np.arange(1,13,1)
plt.plot(m,tempssummary[:,0])
plt.xlabel('month')
plt.ylabel('precip')
plt.grid()
plt.show()
```

图表如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_127_0.png)

我们可以对温度按月份进行类似的绘图。请注意，为了得到我们的图表，我们必须处理整个 *tempstudy.csv* 文件。这需要很长时间。我的 MacBook 处理该文件大约花了 28 秒。如果我们认为会经常使用关于降水量和温度的汇总信息，我们可以编写另一个文件来仅存储这少量信息。然后，访问该文件将节省大量时间。我们可以添加以下代码将汇总信息写入文件。

```
tempsum_file = open('tempsumm.csv','w')
for i in range(12):
    summrec = str(tempsummary[i,0])+','+str(tempsummary[i,1])+',\n              '+str(tempsummary[i,2])+'\n'
    tempsum_file.write(summrec)
tempsum_file.close()
```

现在，如果我们想生成图表，我们只需打开这个新文件来获取汇总信息。使用汇总文件，我们可以生成与之前相同的图表，但耗时约为 0.13 秒，而不是 28 秒。因此，如果我们知道会经常使用汇总数据，那么花时间生成新文件是值得的。生成图表的代码如下。

**Code:**

```
1  import numpy as np
2  import matplotlib.pyplot as plt
3  np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
4  tempsumm_file = open('tempsumm.csv','r')
5  # set up a matrix to hold what we need
6  # we need a row for each month and columns for
```

7  # 总降水量、总温度和观测次数
8  tempsummary = np.zeros((12,3))
9  # 读取每一行并填充矩阵
10 for i in range(12):
11     summrec = tempsumm_file.readline()
12     summvec = summrec.split(',')
13     for j in range(3):
14         tempsummary[i,j] = summvec[j]
15 m = np.arange(1,13,1) # 月份值列表
16 plt.plot(m,tempsummary[:,0])
17 plt.xlabel('月份')
18 plt.ylabel('降水量')
19 plt.grid()
20 plt.show()

请注意，在第14行，我们不需要将字符串转换为浮点值。这是因为`tempsummary`矩阵被初始化为一个numpy矩阵。这意味着矩阵的条目已被假定为数值型。因此，只要可能，从字符串到数值的转换是自动完成的。为了完整性，我们接下来展示另外两个图表。一个是按月份显示的温度图。另一个是降水量与温度的关系图。读者应尝试自己重现这些图表。

![](img/92e57e43727f6e464250ba24b0c885cd_128_0.png)

右侧的图表表明，较高的降水量值对应着较高的温度值。
还有许多其他方法可以帮助处理文件，Python也能处理更多类型的文件。还有一些可用的Python包，例如 *Pandas*，它们允许进行高效、复杂的数据管理。上一章只是触及了这个主题的皮毛。但是，它让读者了解了清理数据的必要性以及处理大型文件的必要性。虽然我们很少会处理包含数千万条记录的文件，但我们将经常处理包含大量数据的文件。我们应该能够熟练地处理它们。

**参见练习1–2。**

既然我们对如何获取、清理和处理数据有了一些概念，接下来我们将注意力转向用统计学描述数据。

## 6.2 描述性统计

在本节中，我们简要介绍描述数据时使用的一些基本术语和概念。整个课程都致力于这个主题，因此我们不打算提供详细的介绍，而是给出一个广泛的概述。觉得这个主题有趣的读者应该去学习统计学课程。我们在上一节计算平均月降水量和温度时已经做了一些这方面的工作。当我们使用这些计算值来描述数据时，我们就是在使用 *描述性统计*。当我们为整个总体计算一个数字时，这个数字被称为 *参数*。当我们为总体的一个子集（称为 *样本*）计算相同的数字时，这个数字被称为 *统计量*。例如，如果我们想找出某所大学学生的平均身高，可能可以测量每个学生并找出平均值。在这种情况下，我们找到了代表学生总体平均身高的参数。然而，如果我们随机抽取一部分学生，并找出样本中学生的平均身高，那么我们就找到了一个代表平均身高的统计量。此外，如果我们使用样本的值来推断总体的某些信息，那么我们就是在进行 *推断性统计*。我们通常会关注样本统计量和推断，因为如果你能够访问并测量整个总体，那么就不需要推断了。对于特定的测量（变量），我们经常想要测量的平均值。这是大多数人想到的平均值。如果变量是 $x$，那么对于总体，均值用 $\mu_x$ 表示。对于样本，均值用 $\bar{x}$ 表示。均值是观测值的总和除以观测值的数量。

$$\bar{x} = \frac{\text{值的总和}}{\text{值的数量}}.$$

我们还可以计算所谓的 *五数概括*。五数概括包含以下测量值。

- *中位数：* 中位数，通常用 $M$ 表示，是中间的观测值。如果数据观测值的数量是偶数，则是中间两个观测值的平均值。如果观测值按从小到大排序，$x_1, x_2, \dots, x_n$，那么

$$M = \begin{cases} x_{\frac{n+1}{2}} & n \text{ 是奇数} \\ \frac{x_{\frac{n}{2}} + x_{\frac{n}{2}+1}}{2} & n \text{ 是偶数} \end{cases}$$

- *最小值或 min*：这是观测值集合中的最小值。如果观测值已排序，$min = x_1$。
- *最大值或 max*：这是观测值集合中的最大值。如果观测值已排序，$max = x_n$。
- *第一四分位数*：这是小于或等于中位数的观测值的中位数。我们用 $Q_1$ 表示。它代表这样一个值：25%的观测值小于或等于 $Q_1$。
- *第三四分位数*：这是大于或等于中位数的观测值的中位数。我们用 $Q_3$ 表示。它代表这样一个值：75%的观测值小于或等于 $Q_3$。

均值和中位数是数据集中趋势的度量。数据的 *极差* 是最大值和最小值之差。同样，*四分位距* (IQR) 是 $Q_3$ 和 $Q_1$ 之差。极差和IQR是离散程度或分散程度的度量，表示观测值的变异程度。另一个非常常见的离散程度度量是 *标准差*，用 $\sigma$（总体）或 $s$（样本）表示。标准差的平方称为 *方差*。方差的公式根据我们拥有整个总体的数据还是样本的数据而略有不同。假设我们有 $n$ 个观测值。那么，

$$\sigma^2 = \frac{\sum_{i=1}^n (x_i - \mu)^2}{n} \text{ (总体)} \quad \text{和} \quad s^2 = \frac{\sum_{i=1}^n (x_i - \bar{x})^2}{n - 1} \text{ (样本)}.$$

从公式中我们可以看到，方差衡量的是观测值到均值的平均平方距离。因此，方差越大，数据越分散。

现在，让我们看看如何运用这些概念。回到我们的温度研究。我们的第一个目标是计算最高温度（X）的五数概括。为此，我们需要将数据加载到一个矩阵中，以便我们可以通过numpy命令访问数值。我们可以使用类似于上一节的代码，但这是一个很好的机会来展示numpy提供的众多方法之一，以使我们的代码更高效。numpy方法`.genfromtxt`提供了一种将数据从文本文件加载到numpy数组的方法。有几个参数允许我们选择要转换为首选值类型的数据。在当前情况下，我们想要第9个字段（列）或第8个索引中的温度值，并且我们知道文件的第一行包含标题。然后，要创建所需的numpy数组，我们使用以下代码。

```
Code:
1 import numpy as np
2 np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
3  tempvals = np.genfromtxt('tempstudy.csv',dtype=float,delimiter=',',\
4                      usecols=(8), skip_header=True)
5  print('tempvals中的值数量是{}。'.format(len(tempvals)))
```

**输出：**
tempvals中的值数量是9779142。

Process finished with exit code 0

这种导入数据的方法比加载和解析每条记录要快得多，但它确实需要更高水平的编码技巧。`.genfromtxt`命令接受多个参数（我们没有使用其他可选参数）。第一个参数始终是要使用的文件名。在我们的例子中，这是保存在tempstudy.csv中的温度数据。第二个参数表示数字字符串应转换为浮点数（dtype=float）。`delimiter=','`参数告诉Python解释器该文件是逗号分隔的。如果使用其他分隔符，则应指定它们。参数`usecols=(8)`表示我们希望加载位置8（第9列）的数据。我们可以通过在括号内输入逗号分隔的列表来指定多列。最后，由于我们知道第一行包含标题，我们可以指示方法跳过第一行，使用`skip_header=True`。包含print语句是为了进行检查，以便我们知道数据确实已导入到tempvals数组中。输出表明数组中有9,779,142个值，因此数据似乎已成功导入。作为进一步的检查，我们可能会打印出tempvals的前20个左右的元素，以确保它们与数据文件一致。

现在我们有了所需的数据，我们可以使用numpy方法来计算五数概括。添加以下代码来完成此操作。

```
Code:
6  M = np.median(tempvals)
7  Q1 = np.quantile(tempvals, .25)
8  Q3 = np.quantile(tempvals, .75)
9  min = np.min(tempvals)
10 max = np.max(tempvals)
11 R = max - min
12 IQR = Q3-Q1
13 print('最小值 = {:.2f}'.format(min))
14 print('Q1      = {:.2f}'.format(Q1))
15 print('中位数  = {:.2f}'.format(M))
16 print('Q3      = {:.2f}'.format(Q3))
17 print('最大值 = {:.2f}'.format(max))
```

## 6.3 概率

统计学的大部分威力在于能够根据样本统计量来估计总体参数。为了正确地做到这一点，必须为估计提供一个置信水平（或准确度），以便使用该估计的人能够了解使用它所承担的风险。这种准确度的度量通常基于所使用样本的可能性。这种可能性被称为*概率*。我们可以将一个事件的概率视为在所考虑的实验的重复试验中，该事件发生次数的长期比例。概率的研究既广泛又深入，本文无法详细涵盖该主题。如果学生对随机行为的研究或对数据的普遍分析感兴趣，我们鼓励他们选修概率与统计课程。就我们的目的而言，我们将以非常概括的方式介绍该主题，然后继续应用一些在科学中经常出现的概念。

如前所述，事件 $E$ 的概率，记为 $P(E)$，是 $E$ 发生的长期比例。在某些情况下，这种“长期”性质是假设性的。例如，体育赛事获胜者的概率是基于对两队之间重复比赛的想象。为了计算某些类型变量（连续变量）的概率，我们必须了解此类变量值的离散模式。根据这种模式，我们可以定义该变量的*分布*。有几种著名的、有名称的分布是常见的：正态分布、泊松分布、二项分布、卡方分布、学生t分布、F分布等。正态分布是迄今为止在分析数据时最常用（或假设）的分布。描述变量值（源自分布）可能性的曲线称为该变量的*概率密度函数*（pdf）。

设 $f(x)$ 为随机变量 $X$ 的概率密度函数。那么，$f(x)$ 具有以下性质：

(i) 对所有 $x$，$f(x) \geq 0$

(ii) $\int_{-\infty}^{\infty} f(x) \, dx = 1$

(iii) $P(a \leq X \leq b) = \int_{a}^{b} f(x) \, dx,$

其中 $P(E)$ 表示 $E$ 的概率。

假设 $X$ 代表一所大学学生的身高。如果我们假设 $X$ 服从正态分布，那么密度函数 $f(x)$ 的图形将类似于下图。

![](img/92e57e43727f6e464250ba24b0c885cd_135_0.png)

所有正态密度函数都是钟形曲线，其拐点距离变量的均值一个标准差。均值是对应于 $f(x)$ 峰值的 $x$ 值。

当我们抽取一个观测样本时，我们通常不知道总体的均值 $\mu$。因此，我们使用样本均值 $\bar{x}$ 作为估计值。现在，我们忽略了许多理论细节，但是，对于每个大小为 $n$ 的样本，我们可能会得到不同的样本均值 $\bar{x}$。例如，假设我们抽取十名学生的样本并测量他们的身高。进一步假设我们计算出样本均值为 69.2 英寸。现在，如果我们抽取第二个十名学生的样本并计算平均身高，样本均值（$\bar{x}$）很可能不是 69.2 英寸。因此，对于第一个样本，我们将计算 $\bar{x}_1$，对于第二个样本，我们将得到 $\bar{x}_2$，依此类推。因此，样本均值 $\bar{X}$ 本身就是一个变量。当我们学习统计学和概率时，我们了解到样本均值的均值是总体均值，样本均值的标准差是总体标准差除以样本大小的平方根，即，

$\mu_{\bar{X}} = \mu$

和

$$\sigma_{\bar{X}} = \frac{\sigma}{\sqrt{n}}$$

对于任何正态分布（或对于大样本量），由下式定义的变量 $Z$

$$Z = \frac{x - \mu}{\sigma}$$

服从均值为 0、标准差为 1 的正态分布。$Z$ 称为标准正态分布。

最后，如果样本量很大，那么无论总体如何分布，样本均值都近似服从正态分布。我们刚刚非常简要地提出了大量信息，但希望我们已经具备了进行一些统计分析所需的基本工具。从密度函数的性质 (iii) 中，我们看到概率是通过积分找到的。因此，在这一点上讨论数值积分似乎是合适的。

### 6.3.1 数值积分

考虑函数 $f(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}$。该函数在区间 $[-4, 4]$ 上的图形如下所示。

![](img/92e57e43727f6e464250ba24b0c885cd_136_0.png)

函数 $f(x)$ 是正态变量 $X$（在这种情况下，它实际上是前面描述的标准正态变量 $Z$）的概率密度曲线，其均值为零，标准差为 1。因此，要找到与 X 相关的概率，我们需要找到该曲线下的面积。例如，X 在 -2.3 和 1.2 之间的概率，记为 P(-2.3 ≤ X ≤ 1.2)，由下图所示的面积表示。

![](img/92e57e43727f6e464250ba24b0c885cd_137_0.png)

根据微积分，我们知道可以使用微积分基本定理来找到这个面积。因此，

$$P(-2.3 \leq X \leq 1.2) = \int_{-2.3}^{1.2} f(x) \, dx = F(-2.3) - F(1.2),$$

其中 F(x) 是 $f(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}$ 的一个原函数。问题在于 $f(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}$ 没有封闭形式的原函数。也就是说，没有一个函数 F 我们可以以简洁、整洁的形式写下来，使得 F'(x) = f(x)。因此，我们需要另一种方法来计算这个定积分。回顾 f(x) 在 [a, b] 上的定积分的正式定义，

$$\int_{a}^{b} f(x) \, dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i) \Delta x.$$

请记住，这使用 n 个矩形对区间 [a, b] 进行划分，矩形的高度由 f(x) 确定。然后，我们计算每个矩形的面积并将它们相加，以近似曲线下的面积。

角度并求和各个矩形的面积以近似积分。当矩形数量 $n$ 趋向无穷大时，即可得到积分的真实值。这些矩形面积的求和被称为*黎曼和*。下图展示了我们概率示例中 $n = 5$ 和 $n = 10$ 时的矩形划分。

![](img/92e57e43727f6e464250ba24b0c885cd_138_0.png)

完全为灰色或完全为蓝色的区域表示近似中的误差。随着矩形数量的增加，此误差会减小。此处显示的矩形使用每个子区间右端点的 y 值作为矩形的高度。因此，这些被称为右黎曼和。对于我们的示例，我们将区间 $[-2.3, 1.2]$ 划分为一组 $x$ 值。当 $n = 5$ 时，每个区间的宽度应为 $\frac{1.2 - (-2.3)}{5} = \frac{3.5}{5} = 0.7$。因此，定义划分的 $x$ 值为

$x_0 = -2.3, \quad x_1 = -1.6, \quad x_2 = -0.9, \quad x_3 = -0.2, \quad x_4 = 0.5, \quad x_5 = 1.2,$

对应的 $y$ 值（通过将 $x$ 值代入 $f(x)$ 求得）为

$y_0 = 0.028, \quad y_1 = 0.111, \quad y_2 = 0.266, \quad y_3 = 0.391, \quad y_4 = 0.352, \quad y_5 = 0.194.$

因此，每个矩形的面积由下式给出

(矩形的高度)(矩形的宽度) $= y_i \Delta x$

其中 $i = 1, 2, 3, 4, 5$。我们计算这些面积并求和得到

$0.028(0.7) + 0.111(0.7) + 0.266(0.7) + 0.391(0.7) + 0.352(0.7) + 0.194(0.7) \approx 0.9200.$

由于我们使用的是右黎曼和，计算面积时未使用 $y_0$。因为这是使用五个矩形得到的右黎曼和，我们将其记为 $R_5 = 0.9200$。使用 10、50 和 100 个矩形进行类似计算得到

$R_{10} = 0.90018, \quad R_{50} = 0.8799, \quad \text{and} \quad R_{100} = 0.8771.$

显然，我们希望使用 Python 来生成这些近似值。接下来的代码将完成此任务。

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
# define the function
def stdnorm(x):
    y = 1 / np.sqrt(2 * np.pi) * np.exp(-x ** 2 / 2)
    return y

# get the number of rectangles
n = int(input('Enter the number of rectangles: '))
# limits of integration
a = -2.3
b = 1.2

# determine Delta x
dx = (b-a)/n
# create the partition of x values
x = np.arange(a,b+dx,dx)

# get the y values (heights of the rectangles
y = stdnorm(x)

# Compute the areas of each rectangle
A = y[1:]*dx
# Sum the areas
R = np.sum(A)
print('Riemann Sum is:',R)
```

**输出：**
Enter the number of rectangles: 5
Riemann Sum is: 0.9200101122108251

面积在第 24 行计算。由于我们使用的是右和，第一个 y 值未被使用。因此，在将函数值乘以 $\Delta x = 0.7$ 时，我们通过 `y[1:]` 排除了它。面积的求和在第 26 行完成。使用这些和来近似积分时产生的问题是：“我们需要多少个矩形？”就我们的目的而言，我们将选择一个非常大的矩形数量，或者通过试错法来观察和何时不再发生显著变化。对于当前示例，我们需要数千个矩形才能达到计算概率时所需的精度。这并不太令人困扰，因为我们可以轻松地使用计算机来完成。然而，如果我们需要进行多次这样的积分，那么获得结果可能开始需要相当长的时间。幸运的是，还有其他数值积分技术，它们在划分点数较少时更为精确。

**参见练习 4。**

对我们数值积分的一种修改可以是改变每个子区间中使用的形状。因此，我们可能使用梯形而不是矩形，如图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_140_0.png)

对于一般梯形，面积由下式给出

$$A = \frac{1}{2}(b_1 + b_2)h,$$

其中 $b_1$ 和 $b_2$ 是底边（平行边的长度），$h$ 是高度。在我们的情况下，梯形有点侧放。因此，底边的长度是连续 $x$ 值处的函数值，每个梯形的高度是区间的宽度 $\Delta x$。所以梯形面积将是：

$$A_1 = \frac{1}{2}(y_0 + y_1)\Delta x$$
$$A_2 = \frac{1}{2}(y_1 + y_2)\Delta x$$
$$A_3 = \frac{1}{2}(y_2 + y_3)\Delta x$$
$$A_4 = \frac{1}{2}(y_3 + y_4)\Delta x$$
$$A_5 = \frac{1}{2}(y_4 + y_5)\Delta x.$$

由于 $\Delta x$ 和 $\frac{1}{2}$ 是所有项的公因子，我们可以将它们从求和中提取出来，得到近似的总面积（记为 $T_5$）为

$$T_5 = \frac{\Delta x}{2}(y_0 + 2y_1 + 2y_2 + 2y_3 + 2y_4 + y_5).$$

我们注意到括号内所有项的系数都是 2，除了第一项和最后一项。这意味着，当我们编写代码来执行此求和时，我们需要单独处理第一项和最后一项。有了这个例子，我们可以编写一个 Python 函数来计算积分的*梯形*近似值。代码如下。

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')

# use the trapezoidal rule to approximate the integral of f(x) from a to b
# we call the function traprule (trapezoidal rule)
def traprule(f,a,b,n):
    dx = (b-a)/n
    x = np.arange(a,b+dx,dx)
    y = f(x)
    # get the terms in the parentheses
    # multiply all but the first and last y-values by 2
    y[1:n] = 2*y[1:n]
    # now multiply all terms by (delta x)/2
    y = (dx/2)*y
    # sum the areas
    T = np.sum(y)
    # return the value (T is the approximation to the integral)
    return T
```

注意，在第 13 行，内部的 $y$ 值被替换为原始 $y$ 值的两倍，而第一个和最后一个 $y$ 值保持不变。这为每个 $y$ 值应用了正确的系数。然后，第 15 行将每个这些值乘以 $\frac{\Delta x}{2}$。最后，求和在第 17 行完成，存储在局部变量 T 中，并在第 19 行返回。现在，要使用 `traprule` 函数，我们只需用适当的参数调用它。对于我们的示例问题，我们将在之前的代码中添加以下内容。

```python
# integrate the standard normal density function from -2.3 to 1.2
# using 50 subintervals.
IntegralVal = traprule(stdnorm,-2.3,1.2,50)
print('The approximate value of the integral is',IntegralVal)
```

**输出：**
The approximate value of the integral is 0.87408445763325

标准正态密度是众所周知的。因此，我们知道这个函数的积分值，这样我们就可以将我们的结果与已知结果进行比较，以查看我们的方法表现如何。对于这个示例，积分值应约为 0.87420622。通过试错法确定矩形数量，我们可以证明大约需要 8,000 个子区间才能达到这种精度。如果我们尝试使用我们的右黎曼法则达到这种精度，我们将需要大约 54,000,050 个子区间。因此，梯形法则在计算积分所需的子区间数量（以及所需时间）方面似乎是一个巨大的改进。我们在微积分中看到的另一种数值积分版本是辛普森法则。辛普森法则使用三组连续点来拟合抛物线。然后，计算所有抛物线的积分并求和，以给出整体积分的近似值。图 6.3 显示了在 n = 6 时叠加在我们示例问题上的抛物线。

图中的蓝色区域代表积分区域中未被抛物线覆盖的部分。我们可以看到，抛物线提供的误差远小于黎曼和或梯形法则。辛普森法则的一般形式表述为：

$$\int_{a}^{b} f(x) \, dx \approx \frac{\Delta x}{3} (f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + 2f(x_4) + \cdots + 4f(x_{n-1}) + f(x_n)).$$

为了使用辛普森法则，我们必须有偶数个子区间，以便能够适当地拟合抛物线。如果我们将辛普森法则应用于前面的示例，我们只需要大约 80 个子区间就能达到前面所示的精度。因此，我们看到辛普森法则在性能上远优于其他方法。

**参见练习 5。**

Python 还有其他可用的积分方法，如果需要，我们可以使用它们。既然我们知道了如何进行数值积分，如果我们知道一个变量的概率密度函数，我们就可以使用我们的积分技术来计算概率。

## 6.4 总体均值的置信区间

如果我们使用样本均值来代表总体均值（这是一种常见做法），那么我们就是在从样本推断总体的均值。这一行为属于所谓的*推断统计学*的一部分。当我们进行此类推断时，我们希望包含一些关于估计准确性的指示。一种方法是构建所谓的*置信区间*。总体参数 δ 的 *P% 置信区间* 是一个区间 (a, b)，使得 δ 在 (a, b) 中的概率 p 大于或等于 P/100。例如，总体均值 μ 的 95% 置信区间是一个区间 (a, b)，使得 a ≤ μ ≤ b 的概率大于或等于 0.95。实际上，前面的陈述在细微之处是不准确的。正确的陈述是，该方法有 P% 的机会找到一个包含参数的区间。但是，其基本思想是我们有大约 P% 的把握认为该区间包含参数。

那么，假设我们抽取了 100 名学生的样本，发现这些学生的平均身高为 67.2 英寸。进一步假设我们不知道所有学生的平均身高（如果我们知道，就不需要近似了），并且我们以某种方式知道总体身高的标准差为 1.75。我们希望根据我们抽取的样本，构建一个关于该大学学生平均身高的 95% 置信区间。因此，我们需要数字 a 和 b，使得 P(a < μ < b) = 0.95。根据第 6.3 节给出的结果，我们知道 μ_x̄ = μ，并且

σ_x̄ = σ / √n = 1.75 / √100 = 0.175。

知道样本均值的标准差意味着密度的形状是已知的，但中心的位置是未知的，因为它会以总体均值为中心。下面是对应于总体平均身高不同值的 $\bar{x}$ 的密度曲线。与每条曲线相关的标准差是相同的。

我们转换为标准正态分布，将均值平移为 0。因此，令

$$Z = \frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}}.$$

那么，如果我们能找到数字 $c$ 和 $d$，使得 $P(c < Z < d) = 0.95$，我们就可以转换 $c$ 和 $d$ 来确定适用于原始变量 $X$（身高）的数字，即，

$$P(c < z < d) = P\left(c < \frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}} < d\right)$$
$$= P\left(c \frac{\sigma}{\sqrt{n}} < \bar{x} - \mu < d \frac{\sigma}{\sqrt{n}}\right)$$
$$= P\left(-\bar{x} + c \frac{\sigma}{\sqrt{n}} < -\mu < -\bar{x} + d \frac{\sigma}{\sqrt{n}}\right)$$
$$= P\left(\bar{x} - c \frac{\sigma}{\sqrt{n}} > \mu > \bar{x} - d \frac{\sigma}{\sqrt{n}}\right)$$
$$= P\left(\bar{x} - d \frac{\sigma}{\sqrt{n}} < \mu < \bar{x} - c \frac{\sigma}{\sqrt{n}}\right).$$

因此，$a = \bar{x} - d \frac{\sigma}{\sqrt{n}}$ 且 $b = \bar{x} - c \frac{\sigma}{\sqrt{n}}$。

由于我们知道 Z 的均值和标准差，我们可以使用所谓的*逆正态分布*来找到 c 和 d。对于 Z，密度曲线将如下所示。

因此，目标是找到 c 和 d，使得曲线在 c 和 d 之间的面积为 0.95，如下所示。

对于一个分布，其逆分布定义为

$$inverse(A) = a \quad \text{使得 } P(x \leq a) = A.$$

例如，*InvNormal*(0.8) = *a* 意味着 *P*(*x* ≤ *a*) = 0.8。因此，*d* = *InvNormal*(0.975) 且 *c* = *InvNormal*(0.025)。在我们的例子中，我们注意到，如果曲线在 *c* 和 *d* 之间的面积为 0.95，那么在期望区域之外有 1 – 0.95 = 0.05 的面积。我们将选择 *c* 和 *d*，使得 *c* 下方的面积等于 *d* 上方的面积。因此，分布的每个尾部有 $\frac{0.05}{2}$ = 0.025 的面积。最后，由于逆函数使用 *d* 下方的面积，我们将 *c* 下方的面积 0.025 和阴影区域面积 0.95 相加，得到 *d* 下方的总面积为 0.975。要使用 Python 生成这些数字，我们需要另一个包。我们从一个名为 *scipy* 的包中导入 *stats* 模块。代码如下。

```python
import scipy.stats as stats
c = stats.norm.ppf(q=0.025,loc=0,scale=1.0)
d = stats.norm.ppf(q=0.975,loc=0,scale=1.0)
print('c =',c)
print('d =',d)
```

**输出：**
c= -1.9599639845400545
d= 1.959963984540054

Process finished with exit code 0

第 1 行导入了新包 *scipy*。如果未安装此包，学生将需要以与其他包相同的方式安装它。如果使用 PyCharm 编辑器，我们可以从编辑器内部安装新包。在 Google 上搜索类似“在 PyCharm 中添加 scipy 包”的内容将提供所需信息。第 2 行使用 *norm.ppf* 命令找到所需的 *c* 值。这是与逆函数等效的点百分位函数。它给出的数据值将是第一个参数 0.025 指示的百分位值。*loc* 参数是均值，*scale* 参数是标准差。因为正态分布关于均值对称，所以 *c* 和 *d* 互为相反数。值 1.96 称为 *Z* 的临界值，通常记为 *z*₀.₀₂₅。现在，我们知道 *Z* 的区间是 (–1.96, 1.96)。*Z* 变量是我们的身高转换为标准正态分布后的变量。所以

$$a = \bar{x} - d \frac{\sigma}{\sqrt{n}}$$
$$= 67.2 - 1.96 \frac{1.75}{\sqrt{100}}$$
$$= 67.2 - 1.96(0.175)$$
$$= 66.857.$$

同样，

$b = \bar{x} - c \frac{\sigma}{\sqrt{n}}$
$= 67.2 + 1.96 \frac{1.75}{\sqrt{100}}$
$= 67.2 + 1.96(0.175)$
$= 67.543.$

因此，有 95% 的可能性总体的真实均值在区间 (66.857, 67.543) 内。这就是我们关于均值的 95% 置信区间。我们在 Python 中如下实现。

```python
import scipy.stats as stats
import numpy as np
c = stats.norm.ppf(q=0.025,loc=0,scale=1.0)
d = stats.norm.ppf(q=0.975,loc=0,scale=1.0)
print('c =',c)
print('d =',d)
xbar = 67.2
sig = 1.75
a = xbar - d*sig/np.sqrt(100)
b = xbar - c*sig/np.sqrt(100)
print('a =',a)
print('b =',b)
```

```
输出：
c = -1.9599639845400545
d = 1.959963984540054
a = 66.8570063027055
b = 67.5429936972945
```

通常，如果总体标准差已知，那么大小为 $n$ 的样本的样本均值的 $P$ % 置信区间由下式给出

$\left(\bar{x} - z_{\alpha} \frac{\sigma}{\sqrt{n}}, \bar{x} + z_{\alpha} \frac{\sigma}{\sqrt{n}}\right)$,

其中 $z_{\alpha}$ 是与 $P$ % 相关的 $Z$ 的临界值。

**参见练习 6。**

除了提供关于所使用估计值的某种确定性度量外，置信区间还可以回答关于均值本身的问题。例如，假设我们假设大学生的平均身高为 68 英寸。然后，我们抽取一个样本并获得如前所述的结果。该区间包含总体真实均值的可能性为 95%。因此，由于 68 不在 95% 置信区间内，因此 68 是总体均值的可能性极低。

在前面的讨论中，我们假设我们不知道总体均值，但我们知道总体标准差。在大多数情况下，这不太可能。更常见的情况是，总体的均值和标准差都未知。当这种情况发生时，我们必须修改寻找置信区间的方法。我们将使用样本的标准差作为总体标准差的估计值。然而，通过使用 σ 的这个估计值，我们不能再假设相关的抽样分布是正态的。相反，我们转向另一种称为 *student t* 分布的分布。因此，我们不是取正态分布的逆，而是取 student t 分布的逆。假设样本中 100 名学生的身高如下表所示。

| 65.654 | 67.263 | 67.186 | 64.808 | 66.137 | 67.487 | 67.214 | 72.155 | 69.201 | 68.274 |
| 67.610 | 70.088 | 66.167 | 68.535 | 66.216 | 67.382 | 66.867 | 68.633 | 65.349 | 69.423 |
| 67.729 | 67.250 | 65.304 | 68.566 | 62.739 | 65.567 | 69.029 | 67.769 | 62.608 | 64.695 |
| 66.873 | 64.753 | 70.209 | 65.162 | 66.258 | 69.359 | 69.038 | 68.135 | 66.837 | 67.007 |
| 69.321 | 67.853 | 69.662 | 65.779 | 65.295 | 66.136 | 69.085 | 69.504 | 67.754 | 65.131 |
| 66.470 | 67.661 | 68.761 | 65.610 | 67.970 | 69.646 | 69.795 | 64.861 | 66.320 | 67.531 |
| 65.426 | 66.926 | 70.485 | 67.880 | 66.498 | 68.265 | 65.429 | 68.368 | 66.464 | 67.190 |
| 70.934 | 68.399 | 68.986 | 68.162 | 65.521 | 66.383 | 66.250 | 63.739 | 67.099 | 63.716 |
| 66.573 | 62.929 | 67.399 | 66.959 | 66.416 | 68.436 | 71.919 | 66.320 | 67.314 | 66.979 |
| 67.733 | 66.684 | 67.074 | 67.174 | 68.305 | 65.056 | 67.582 | 67.737 | 64.178 | 70.572 |

我们可以使用以下代码计算此样本的均值和标准差。

```python
import numpy as np
import scipy.stats as stats

x = np.array([65.654, 67.263, 67.186, 64.808, 66.137, 67.487, 67.214,
  72.155, 69.201, 68.274, 67.610, 70.088, 66.167, 68.535, 66.216, 67.382,
  66.867, 68.633, 65.349, 69.423, 67.729, 67.250, 65.304, 68.566, 62.739,
  65.567, 69.029, 67.769, 62.608, 64.695, 66.873, 64.753, 70.209, 65.162,
  66.258, 69.359, 69.038, 68.135, 66.837, 67.007, 69.321, 67.853, 69.662,
  65.779, 65.295, 66.136, 69.085, 69.504, 67.754, 65.131, 66.470, 67.661,
  68.761, 65.610, 67.970, 69.646, 69.795, 64.861, 66.320, 67.531, 65.426,
  66.926, 70.485, 67.880, 66.498, 68.265, 65.429, 68.368, 66.464, 67.190,
  70.934, 68.399, 68.986, 68.162, 65.521, 66.383, 66.250, 63.739, 67.099,
  63.716, 66.573, 62.929, 67.399, 66.959, 66.416, 68.436, 71.919, 66.320,
```

从这里开始，我们按照$\sigma$已知时的步骤进行，但有以下不同：

-   用$s$替换$\sigma$；
-   使用$t$分布的$ppf$（百分点函数）而非$normal$分布的。

$t$分布依赖于样本中的观测数量$n$。$n - 1$的值称为$自由度$。我们需要确定$t$的密度函数及其反函数。本文将不讨论自由度，感兴趣的读者可以在许多优秀的统计学教材中找到相关讨论。现在，类似于之前的例子，我们寻找$c$和$d$使得$P(c < t < d)$，并得到：

$$a = \bar{x} - d \frac{s}{\sqrt{n}} \quad \text{and} \quad b = \bar{x} - c \frac{s}{\sqrt{n}}.$$

然后，我们可以通过添加以下代码来找到置信区间。

```python
c = stats.t.ppf(0.025,n-1)
d = stats.t.ppf(0.975,n-1)
print('c=',c)
print('d=',d)
a = xbar - d*s/np.sqrt(n)
b = xbar - c*s/np.sqrt(n)
print('a =',a)
print('b =',b)
```

输出：
```
c= -1.9842169515086832
d= 1.9842169515086827
a = 66.84962676081919
b = 67.59317323918081
```

因此，当总体标准差$\sigma$未知时，该样本的置信区间为 (66.850, 67.593)。注意，此时$c$的绝对值大于$\sigma$已知时的情况。这意味着置信区间可能更宽。这是合理的，因为我们现在正在估计另一个量，这使得我们对均值的估计把握降低。最后，我们应该提到，`scipy.stats`包有一个内置方法用于计算置信区间。对于前面的例子，以下代码将找到与之前相同的置信区间。

```python
import numpy as np
import scipy.stats as stats

x = np.array([65.654, 67.263, 67.186, 64.808, 66.137, 67.487, 67.214,
  72.155, 69.201, 68.274, 67.610, 70.088, 66.167, 68.535, 66.216, 67.382,
  66.867, 68.633, 65.349, 69.423, 67.729, 67.250, 65.304, 68.566, 62.739,
  65.567, 69.029, 67.769, 62.608, 64.695, 66.873, 64.753, 70.209, 65.162,
  66.258, 69.359, 69.038, 68.135, 66.837, 67.007, 69.321, 67.853, 69.662,
  65.779, 65.295, 66.136, 69.085, 69.504, 67.754, 65.131, 66.470, 67.661,
  68.761, 65.610, 67.970, 69.646, 69.795, 64.861, 66.320, 67.531, 65.426,
  66.926, 70.485, 67.880, 66.498, 68.265, 65.429, 68.368, 66.464, 67.190,
  70.934, 68.399, 68.986, 68.162, 65.521, 66.383, 66.250, 63.739, 67.099,
  63.716, 66.573, 62.929, 67.399, 66.959, 66.416, 68.436, 71.919, 66.320,
  67.314, 66.979, 67.733, 66.684, 67.074, 67.174, 68.305, 65.056, 67.582,
  67.737, 64.178, 70.572])

n = len(x)
xbar = np.mean(x)
s = np.std(x,ddof=1)
print('sample mean =',xbar)
print('sample standard deviation =',np.std(x,ddof=1))
print('standard dev of sample mean =',s/np.sqrt(n))
a,b = stats.t.interval(alpha=0.95, df=n-1, loc=xbar, scale=s/np.sqrt(n))
print('left end of interval =',a)
print('right end of interval =',b)
```

计算置信区间的命令显示在第22行。注意这里使用的是学生t分布（因为置信区间可以使用许多不同的分布构建）。`.interval`的参数如下：

-   *alpha*：置信水平，以小数表示；
-   *df*：自由度（样本量减一）；
-   *loc*：均值（或中心）；
-   *scale*：标准差。

参见练习7。

## 6.5 假设检验

与置信区间密切相关的是另一种称为*假设检验*的分析技术。假设检验用于确定是否有证据表明假设的参数是不正确的。例如，假设一所大学公布学生运动员的平均GPA（4.0制）为2.35。选取20名运动员的样本，并记录每位运动员的GPA。

样本运动员GPA

| 2.46 | 2.2  | 2.09 | 2.84 | 2.82 |
| 2.19 | 2.76 | 2.72 | 2.98 | 2.22 |
| 2.74 | 2.28 | 2.47 | 2.13 | 2.81 |
| 2.98 | 2.01 | 2.67 | 2.34 | 2.62 |

我们使用以下代码来计算样本的均值和标准差。

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')

x=np.array([2.46,2.2,2.09,2.84,2.82,2.19,2.76,2.72,2.98,2.22,
2.74,2.28,2.47,2.13,2.81,2.98,2.01,2.67,2.34,2.62])
xbar = np.mean(x)
s = np.std(x,ddof=1)
print('Sample mean of GPAs:       {:.3f}'.format(xbar))
print('Sample standard deviation: {:.3f}'.format(s))
```

输出：
```
Sample mean of GPAs: 2.516
Sample standard deviation: 0.314
```

记住，ddof=1表示我们计算的是样本的标准差，而不是总体的标准差（ddof=0）。现在，如果总体的均值实际上是2.35，那么大多数随机样本的均值应该相当接近2.35。当然，不同的样本会有不同的样本均值。我们样本的均值是2.516。与声称的总体均值2.35相比，这似乎相对较高。它是否高于预期？如果高于预期，这告诉我们什么？我们将通过概率来回答这些问题。令$X$代表GPA。我们需要计算一个样本均值达到2.516或更高的概率。也就是说，我们需要$P(\bar{X} \geq 2.516)$。我们称这个概率为$p$值。所以，

$$p = P(\bar{X} \geq 2.516).$$

如果$p$非常低，那么发生了以下两种情况之一：要么所选的样本实际上是一个不寻常的样本，要么假设总体均值$\mu$为2.35是不正确的。因此，如果$p$值很低，我们可能会选择再取一个样本，看看我们的结果是否可重复。然而，如果抽样技术是合适的，并且有理由拒绝再取一个样本（这通常是情况），那么我们会得出结论：证据表明假设的均值是不正确的。下一个问题是：“比较$p$值时，‘低’是多少？”答案取决于研究者，并且应该在计算概率之前确定。这个用于我们决策的阈值概率被指定为$\alpha$，称为*显著性水平*。让我们继续我们的例子。在上一节中，我们使用置信水平来衡量结果的可靠性。$\alpha$的值是1减去置信水平。因此，类似于95%的置信水平，我们的显著性水平将是0.05。假设$\mu = 2.35$被称为*原假设*，我们将其表示为

$$H_0 : \mu = 2.35.$$

通常，在检验均值时，原假设通常具有以下形式

$$H_0 : \mu = \mu_0.$$

在我们的例子中，$\mu_0 = 2.35$，所以原假设是$H_0 : \mu = 2.35$。给定原假设，我们可能会考虑三种可能性：

-   实际均值高于$\mu_0$；
-   实际均值低于$\mu_0$；
-   实际均值不同于$\mu_0$。

这些选项中的每一个都代表我们所谓的*备择假设*。我们例子中对应的符号是：

$$H_a : \mu > \mu_0$$
$$H_a : \mu < \mu_0$$
$$H_a : \mu \neq \mu_0.$$

理想情况下，备择假设应该在计算任何统计量之前确定，但通常样本统计量的值会决定备择假设。在我们的例子中，由于$\bar{x} = 2.516$大于$\mu_0$的值2.35，我们选择备择假设为$H_a : \mu > 2.35$。也就是说，我们正在检验学生运动员的平均GPA实际上高于报告值的假设。$\alpha$的常见选择是0.01、0.05和0.10，但也可以选择其他值。对于我们的例子，让我们选择$\alpha = 0.05$。因此，我们的假设检验可以表示为

$$H_0 : \mu = 2.35$$
$$H_a : \mu > 2.35$$
显著性水平：$\alpha = 0.05$。

现在，问题简化为寻找样本均值大于或等于我们样本观测均值的概率，也就是说，我们需要找到$P(\bar{X} \geq 2.516)$。为了计算这个概率，我们按照上一节的方法进行。如果样本量足够大（并且我们知道总体标准差），那么我们可以使用正态分布。如果样本量较小（比如小于30）或者总体标准差未知，那么我们使用$t$分布。在我们的例子中，样本量是20，且总体标准差（$\sigma$）未知，所以我们将使用$t$分布。迄今为止，最常见的情况是使用$t$分布，相应的假设检验称为$t$检验。由于我们只取了一个样本（而不是比较两个样本的结果），这称为*单样本t检验*。因此，我们想要找到$t$曲线下$\bar{x} = 2.516$右侧的面积。参见图6.4。

要找到这个面积，我们需要计算

$$\int_{2.516}^{\infty} f(x) \, dx,$$

其中$f(x)$是所示的密度函数。$f(x)$（$t$分布的密度函数）的公式非常复杂。幸运的是，Python可以使用称为*累积分布函数*（cdf）的东西为我们计算这个积分。随机变量$X$的累积分布函数是一个函数$F(x)$，使得

$$F(x) = P(X \leq x).$$

## 6.6 组间比较

上一节的假设检验使我们能够推断总体参数是否合理，但我们有时也可能面临比较不同总体中同一参数的情况。例如，如果我们想知道美国人的平均身高是否与欧洲人的平均身高相同，该怎么办？这就需要我们通过样本均值来比较这两个组。用于比较组间的技术，部分取决于涉及的组数。

### 6.6.1 两组均值的比较

与上一节类似，我们将使用 $t$ 分布，但在计算 $p$ 值或临界值之前，必须适当调整均值和标准差。假设我们希望比较两组的均值，以判断它们是否存在显著差异。那么，假设检验将构建如下：

$$H_0 : \mu_1 = \mu_2$$
$$H_a : \mu_1 \neq \mu_2,$$

其中 $\mu_1$ 代表与第一组相关的总体均值，$\mu_2$ 代表第二组的总体均值。与之前一样，如果研究问题的提法不同，我们的备择假设也可以是 $H_a : \mu_1 < \mu_2$ 或 $H_a : \mu_1 > \mu_2$。基本思路是从每组中抽取一个样本，计算样本均值（$\bar{x}_1$ 和 $\bar{x}_2$）和标准差（$s_1$ 和 $s_2$），然后使用 $t$ 检验来确定均值是否存在显著差异。虽然本文不涉及相关理论，但可以证明统计量

$$t = \frac{\bar{x}_1 - \bar{x}_2}{s_p \sqrt{1/n_1 + 1/n_2}}$$

服从自由度为 $n_1 + n_2 - 2$ 的 $t$ 分布，其中 $s_p = \sqrt{\frac{(n_1-1)s_1^2 + (n_2-1)s_2^2}{n_1+n_2-2}}$。量 $s_p$ 被称为*合并标准差*。然后，我们可以像上一节那样使用这个统计量。

让我们考虑一个例子。假设进行一项研究来评估一个新的饮食计划。选择了两个样本，每组十人。一组（我们称之为 A 组）照常饮食，而 B 组则遵循该饮食计划。十周后，记录每个人的体重变化（增减），结果如下。

体重变化（磅）

| A 组 | B 组 |
|---|---|
| 2.61 | 0.62 |
| -4.29 | -4.03 |
| -2.5 | -5.32 |
| 2.34 | -6.92 |
| -4.31 | -0.84 |
| -4.37 | -4.88 |
| 2.01 | -7.83 |
| 0.16 | -4.84 |
| 1.04 | 2.07 |
| 3.13 | -4.88 |

现在，我们像之前一样使用 t 分布。因为这是一个双尾检验，我们必须计算两个 p 值，并取其中的较小值。此外，我们要么将 p 值与 α/2 进行比较，要么将 p 值加倍后直接与 α 进行比较。大多数统计软件包采用后一种方法。因此，我们将把计算出的概率加倍。在我们的例子中，α 选择为 0.05。实现此操作的代码如下。

代码：

```python
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
import scipy.stats as stats

A = [2.61,-4.29,-2.5,2.34,-4.31,-4.37,2.01,0.16,1.04,3.13]
B = [0.62,-4.03,-5.32,-6.92,-0.84,-4.88,-7.83,-4.84,2.07,-4.88]
nA = len(A)
nB = len(B)
xbarA = np.mean(A)
sdA = np.std(A,ddof=1)
xbarB = np.mean(B)
sdB = np.std(B,ddof=1)
xdiff = xbarA - xbarB
pooledVar = ((nA-1)*sdA**2+(nB-1)*sdB**2)/(nA+nB-2)
sp = np.sqrt(pooledVar)
dofp = nA+nB-2
```

例如，如果 G(t) 是样本均值 GPA 的累积分布函数，那么 G(2.516) 等于样本均值 GPA 小于或等于 2.516 的概率，即

G(2.516) = P(X̄ ≤ 2.516)。

Python 可以通过在我们之前的代码中添加以下内容来为我们计算这个值。

```python
n = len(x)  #number of observations in the list
# get the cumulative distribution for xbar
cdf = stats.t.cdf(xbar,df=n-1,loc=2.35,scale=s/np.sqrt(n))
print('cdf(2.516) = {:.4f}'.format(cdf))
```

```
Sample mean of GPAs:        2.516
Sample standard deviation: 0.314
P(Xbar <= 2.516) = 0.9858

Process finished with exit code 0
```

P(X̄ ≤ 2.516) 的值在第 13 行计算。t 分布函数需要知道自由度，即样本量减一。自由度作为 stats.t.cdf 的第二个参数包含在内。然后，我们必须包含均值（loc）和标准差（scale），后者与之前一样，是样本标准差除以样本量的平方根。当然，我们还必须提供感兴趣的 $x$ 值。在本例中，我们感兴趣的值是 $\bar{x} = 2.516$。从输出中我们看到 $P(\bar{X} \leq 2.516) = 0.9858$。然而，我们想要的是 $P(\bar{X} \geq 2.516)$。由于总面积是 1，我们可以通过从 1 中减去累积分布函数值来获得所需的概率。因此，

$$P(\bar{X} \geq 2.516) = 1 - P(\bar{X} \leq 2.516)$$
$$= 1 - 0.9858$$
$$= 0.0142.$$

所以，这个检验的 $p$ 值是 0.0142。由于 $p$ 值小于阈值概率 $\alpha = 0.05$，我们声称有充分的证据拒绝 $\mu = 2.35$ 的原假设。因此，我们怀疑运动员的平均 GPA 可能高于报告值。如果 $p$ 值不小于 $\alpha$，那么我们就不能做出这样的断言。

我们也可以用稍微不同的方式进行假设检验。当 $\alpha = 0.05$ 时，我们可以找到一个样本均值，称之为 $c$，使得 $P(\bar{X} \geq c) = 0.05$。这类似于我们找到置信区间值的方式。因为这是一个“大于”检验，我们需要 $1 - 0.05 = 0.95$ 的逆函数来给出平均 GPA 的*临界值*。

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
x=np.array([2.46,2.2,2.09,2.84,2.82,2.19,2.76,2.72,2.98,2.22,
            2.74,2.28,2.47,2.13,2.81,2.98,2.01,2.67,2.34,2.62])
xbar = np.mean(x)
s = np.std(x,ddof=1)
print('Sample mean of GPAs:       {:.3f}'.format(xbar))
print('Sample standard deviation: {:.3f}'.format(s))
n = len(x)  #number of observations in the list
GPA_crit = stats.t.ppf(0.95,df=n-1,loc=2.35,scale=s/np.sqrt(n))
print('The critical value for GPA is {:.3f}.'.format(GPA_crit))
```

```
Sample mean of GPAs:       2.516
Sample standard deviation: 0.314
The critical value for GPA is 2.471.

Process finished with exit code 0
```

临界 GPA 被确定为 2.471。该数字右侧的面积等于 $\alpha$，如图所示。

图中的阴影区域称为*临界区域*。现在，我们样本的平均 GPA 是 2.516。由于 2.516 在 2.471 的右侧，它位于临界区域内。这意味着获得 2.516 或更高样本均值的概率必须小于 $\alpha$。因此，我们可以拒绝原假设。这给了我们假设检验的两个视角：

- 计算 $p$ 值并与 $\alpha$ 进行比较；
- 找到临界值并与样本统计量进行比较。

在我们的 GPA 例子中，我们进行了*单尾*检验，如临界区域所示。一般而言，如果备择假设是“大于”陈述，那么临界区域是位于分布上尾（右尾）的面积为 $\alpha$ 的区域。如果备择假设是“小于”陈述，那么临界区域是位于分布下尾（左尾）的面积为 $\alpha$ 的区域；如果备择假设是“不等于”陈述，那么临界区域被分成两个区域，每个尾部一个，面积各为 $\frac{\alpha}{2}$。相应的临界区域和决策规则如图 6.5 所示。

当使用双尾检验时，理论上考虑两个 $p$ 值，即

$P(\bar{X} \geq \text{观测到的样本均值})$

和

$P(\bar{X} \leq \text{观测到的样本均值})$。

$p$ 值是这两个概率中的较小值。然而，只需要计算其中一个概率，因为另一个将大于 0.5。如果观测到的样本均值大于 $\mu_0$，则计算大于概率。否则，计算小于概率。例如，在我们的 GPA 场景中，如果我们不是检验 $H_a > \mu_0$，而是决定检验平均 GPA 是否不等于报告值。那么，备择假设是 $H_a \neq \mu_0$，检验就变成了双尾检验。因此，既然已经计算出样本均值为 2.516，我们需要计算两个概率，

$P(\bar{X} \geq 2.516)$

和

$P(\bar{X} \leq 2.516)$。

我们已经在之前的工作中计算了第一个概率，即

$P(\bar{X} \geq 2.516) = 0.0142$。

与小于陈述相关的概率将是

$P(\bar{X} \leq 2.516) = 1 - 0.0142 = 0.9858$。

由于两个概率之和必须为 1，计算其中一个自动给出另一个。因此，这个检验的 $p$ 值与前一个检验相同，为 0.0142。然而，因为它是双尾检验，我们必须将其与 $\frac{\alpha}{2}$ 而不是 $\alpha$ 进行比较。因此，如果 $\alpha = 0.05$，我们将 $p$ 与 0.025 进行比较。因此，在这种情况下，我们再次表明应该拒绝原假设。

**参见练习 8。**

### 6.6.2 比较两组以上均值的方法

要比较两组以上的均值，我们可以在各组之间进行多次两两比较，但如果组数较多，这会变得非常繁琐。假设有三组需要比较，比如A、B和C，那么我们需要比较A与B、A与C以及B与C。这还不算太糟。然而，对于四组（A、B、C和D），两两比较的数量会增加到6次，而对于四组以上，比较次数会迅速增长。除了需要进行的两两检验数量外，随着重复进行两两检验，错误拒绝原假设的可能性也会增加。因此，我们需要一种更高效、更有效的方法来比较组均值。一种常用的技术称为*方差分析*。

方差分析（ANOVA）方法通常用于检验三组或更多组的均值是否相等。因此，对于三组，原假设为 $H_0 : \mu_1 = \mu_2 = \mu_3$。备择假设是至少有一个总体均值与其他不同。使用ANOVA时，备择假设总是双尾的。为了合理使用ANOVA，应满足以下条件：

- 有 $n$ 个独立样本（无配对数据）。
- 相关总体呈钟形分布。
- 相关总体具有相同的方差。

虽然这看起来要求很多，但ANOVA程序具有所谓的*稳健性*。这意味着，如果数据略微偏离上述要求，ANOVA的结果不会发生很大变化，仍然可靠。ANOVA程序实际上使用方差来检验各组的均值。由于假设每个总体内的方差相等，因此计算了两个方差的近似值。一个近似值涉及组间变异，另一个使用组内变异。这两个方差估计值的比率就是检验统计量。如果原假设成立，该比率应接近1。如果原假设不成立，该比率应显著大于1。

ANOVA的检验统计量称为*F统计量*。它计算为组间均方（MSB）与组内均方（MSW）的比率。组间均方衡量组均值围绕总均值的变异程度。组内均方衡量个体观测值围绕其各自组均值的变异程度。F统计量服从F分布，其自由度等于组数减1（分子）和观测总数减组数（分母）。

执行ANOVA检验的Python代码很简单。我们使用`scipy.stats`模块中的`f_oneway`函数。该函数将每组数据作为单独的参数，并返回F统计量和p值。

```python
import numpy as np
import scipy.stats as stats

# Example data for three groups
group1 = [23, 21, 19, 24, 22]
group2 = [28, 26, 25, 29, 27]
group3 = [31, 33, 30, 32, 34]

# Perform one-way ANOVA
f_stat, p_val = stats.f_oneway(group1, group2, group3)

print('F-statistic:', f_stat)
print('p-value:', p_val)
```

**输出：**
F-statistic: 30.285714285714285
p-value: 1.0000000000000002e-05

输出显示了一个非常小的p值，这表明有强有力的证据反对所有组均值相等的原假设。因此，我们会拒绝原假设，并得出结论：至少有一个组均值与其他不同。

如果ANOVA检验结果显著，我们可能希望进行事后检验，以确定哪些特定组之间存在差异。常见的事后检验包括Tukey的诚实显著差异（HSD）检验和Bonferroni校正。这些检验对多重比较进行调整，以控制族错误率。

**参见练习11。**

在每个组内。如果对共同总体方差的两个估计值差异显著，那么这种差异必然是由均值的不同引起的。让我们再仔细看看。假设学生有两种学习计划可供选择，以帮助他们准备标准化考试。六十名学生被分为三组：A、B和C。A组将自学，B组将使用学习计划1，C组将使用学习计划2。请注意，这些组是相互独立的，并且没有人同时属于多个组。记录每个个体的分数，并在下表中给出。

| A组 | B组 | C组 |
|---------|---------|----------|
| 1026.0  | 1170.0  | 1248.0   |
| 989.0   | 1158.0  | 1301.0   |
| 961.0   | 1280.0  | 1492.0   |
| 1413.0  | 1388.0  | 1447.0   |
| 715.0   | 1174.0  | 1094.0   |
| 1013.0  | 957.0   | 1263.0   |
| 1130.0  | 1079.0  | 1462.0   |
| 1153.0  | 1154.0  | 1144.0   |
| 1029.0  | 1406.0  | 1133.0   |
| 1123.0  | 1125.0  | 995.0    |
| 1102.0  | 1228.0  | 1255.0   |
| 996.0   | 1090.0  | 1259.0   |
| 1103.0  | 1078.0  | 1182.0   |
| 1252.0  | 1123.0  | 1355.0   |
| 1109.0  | 828.0   | 1469.0   |
| 1296.0  | 1212.0  | 1158.0   |
| 911.0   | 1297.0  | 1339.0   |
| 1077.0  | 1246.0  | 1435.0   |
| 1180.0  | 1129.0  | 1311.0   |
| 1111.0  | 1316.0  | 1021.0   |

我们的目标是确定不同的学习计划是否产生了显著不同的分数。因此，我们的原假设是：

$H_0 : \mu_A = \mu_B = \mu_C,$

备择假设为

$H_a : \text{至少有两个均值不同。}$

方差分析技术假设每个组来自一个均值为 $\mu$、方差为 $\sigma^2$ 的总体。观测值的变异性来自两个来源：

- 组内变异；
- 组间变异

我们使用这两个来源中的每一个来估计共同的方差 $\sigma^2$。首先，我们考虑组内方差。我们可以像本章前面那样计算每个组的样本方差 $s^2$。因此，我们可以得到 $s_A^2$、$s_B^2$ 和 $s_C^2$。我们计算这些方差的加权和，得到所谓的*误差平方和 (SSE)*。所以，

$$SSE = (n_A - 1)s_A^2 + (n_B - 1)s_B^2 + (n_C - 1)s_C^2,$$

其中 $n_A$、$n_B$ 和 $n_C$ 是各组中的观测数量。然后我们通过以下公式估计 $\sigma^2$：

$$\frac{SSE}{n - k},$$

其中 $n$ 是观测总数，$k$ 是组数。因此，对于我们的例子，我们将有 $\frac{SSE}{60-3}$。通常，刚刚找到的估计值称为*误差均方 (MSE)*。因此，

$$MSE = \frac{SSE}{n - k}.$$

现在我们考虑组间变异。组间变异由各组均值与总均值之差的平方的加权和决定。我们称之为*处理平方和 (SST)*：

$$SST = n_A(\bar{x}_A - \bar{x}) + n_B(\bar{x}_B - \bar{x}) + n_C(\bar{x}_C - \bar{x})$$

为了估计 $\sigma^2$，我们将 SST 除以组数减一。这称为*处理均方 (MST)*。

$$MST = \frac{SST}{k - 1}$$

因此，$MSE$ 和 $MST$ 都是 $\sigma^2$ 的估计值。所以，它们应该几乎相等。如果它们不相等，那么我们关于均值相等的假设可能不成立。让我们在 Python 中计算这些估计值。

```python
import numpy as np

# load the data from the file
studydata = np.genfromtxt('studydata.csv', delimiter=',', skip_header=1)

# determine the number of rows and columns in the data
# each column is a group
# this code assumes that there are the same number of observations in
# each group
m,n = np.shape(studydata)

# compute the sample variance s^2 for each group
vars = np.zeros(n)
for i in range(n):
    vars[i] = np.var(studydata[:, i], ddof=1)

# compute MSE
SSE = np.sum((m-1)*vars)
print('SSE: {:.4f}'.format(SSE))
MSE = SSE/(m*n-n)
print('MSE (within groups): {:.4f}'.format(MSE))

# compute MST
# get the means for each group
means = np.zeros(n)
for i in range(n):
    means[i] = np.mean(studydata[:, i])

#get the overall mean
xbar = np.mean(studydata)

# compute MST
SST = np.sum(m*(means - xbar)**2)
print('SST: {:.4f}'.format(SST))
MST = SST/(n-1)
print('MST (between groups): {:.4f}'.format(MST))
```

**输出：**
SSE: 1189207.3000
MSE (within groups): 20863.2860
SST: 337715.0333
MST (between groups): 168857.5167

Process finished with exit code 0

数据存储在文件 *studydata.csv* 中。与之前一样，数据从文件中读取并使用 .genfromtxt 加载到矩阵中。在此代码中，假设所有处理组包含相同数量的观测值。每个组可以有不同数量的观测值（如前所述），但代码需要修改以适应这种情况。第10行确定数据矩阵中的行数和列数。在这种情况下，行数是每个组中的观测数，列数是处理组数。因此，m 是每组的观测数，n 是组数。使用 numpy.var 计算每个组的样本方差，其中 ddof=1 表示样本而非总体。每个组方差存储在 vars 向量中。所有这些都在第13-15行完成。为了得到 SSE，我们将每个方差乘以该组观测数减一，然后求和。这在第18行完成。总自由度 (dof) 等于观测总数减去组数。因此，$MSE = \frac{SSE}{mn-n}$，这在第20行完成。此时，我们有了作为 $\sigma^2$ 第一个估计值的 MSE。然后我们转向计算处理均方 (MST)。这需要每组的均值和所有观测值的均值。组均值存储在名为 means 的向量中。组均值和总均值在第25-30行计算。处理平方和在第33行计算，MST 最终在第35行完成。穿插的有用打印语句向我们通报结果。

现在已知两个估计值 MSE 和 MST，我们可以比较它们。由于它们旨在估计相同的参数，如果它们不同，那么我们的一个假设可能不正确。如果方差确实相等，那么各组的均值必然不全相同。为了进行比较，我们计算一个新的统计量。F 统计量由下式给出

$$F = \frac{MST}{MSE}.$$

如果 F 很大，那么由组间差异引起的方差大于组内差异。这将表明均值的差异可能是估计值差异的原因。F 值由 F 分布控制。F 分布需要两个参数：与分子相关的自由度（组数减一）和与分母相关的自由度（观测总数 – 组数）。我们使用 .cdf 方法确定 F 小于计算值的概率。然后，我们从 1 中减去该值以获得检验的 p 值。Python 代码如下。

```python
# Compute the F statistic
F = MST/MSE
print('F statistic: {:.4f}'.format(F))

# compute the p-value
p = 1-stats.f.cdf(F,n-1,m*n-n)
print('p-value: {:.5f}'.format(p))
```

**输出：**
SSE: 1189207.3000
MSE (within groups): 20863.2860
SST: 337715.0333
MST (between groups): 168857.5167
F statistic: 8.0935
p-value: 0.00081

由于 p 值非常低，我们将表明有证据支持拒绝原假设，从而推断至少有两个组均值不相等。这一结果可能会促使人们在此时进行成对检验，以确定哪些组之间存在差异。也有检验可以确定方差是否相等。在此讨论中省略了许多理论和细节（例如包含第二层处理），但希望已经传达了检验的思想。

参见练习 11–12。

本章介绍的材料只是概率和统计众多用途的一个小例子。可以对几种情景和数量进行推断。虽然材料引人入胜，但我们的目标是让你了解可用的方法类型。希望读者认识到此类论证的力量，知道它们的存在，并在需要时寻求进一步的资源。

## 6.7 练习

1.  sci-kit 包（我们稍后将使用）包含几个示例数据集。数据给出了与肿瘤相关的几个变量的值。数据中的第二个属性代表肿瘤是恶性 (M) 还是良性 (B)。其他属性是肿瘤各方面的数值度量。使用 wdbc-ex.csv 中的数据编写一个新文件，完成以下操作：
    (a) 将第二个字段中的字符串（M 或 B）替换为零和一，使得 'M' 被替换为 1，'B' 被替换为 0。
    (b) 消除具有缺失数据的记录。
2.  修改温度摘要程序，以查找数据中包含的每年的每个月的平均温度和降水量。在单独的图中绘制温度和降水量的结果。
3.  在 wdbc.csv 中报告的数据中，第三列给出了每个肿瘤的半径值，第四列给出了肿瘤的纹理，第七列给出了每个肿瘤的平滑度。
    (a) 使用文件处理方法将必要的数据加载到适当大小的 numpy 矩阵中。

(b) 计算半径、纹理和平滑度的五数概括、均值和样本标准差。

(c) 为每个变量构建相对频率直方图，每种情况使用20个类别。

(d) 以整洁易读的形式打印结果。

4. (a) 修改第6.3.1节中的代码，使积分的黎曼近似包含在一个名为 `Rsum(fname, a, b, n)` 的函数中，该函数接受以下参数：
- `fname`—要积分的函数名称
- `a`—积分下限
- `b`—积分上限
- `n`—要使用的矩形（子区间）数量。

该函数应返回积分的右黎曼近似。

(b) 使用该函数近似计算

$$\int_{0}^{3} (e^x - x^2) \, dx$$

使用十个子区间。

(c) 使用1,000个子区间，然后使用2,000个子区间重复近似计算，并比较结果。

5. (a) 编写一个Python函数来计算辛普森法则对 $\int_{a}^{b} f(x) \, dx$ 的近似值。

(b) 使用微积分基本定理计算以下积分。这将是积分的真实值。保留至少六位小数。

$$\int_{1}^{4} \left( \sin x - \frac{2}{x} \right) \, dx.$$

(c) 使用Python，使用20个子区间的右黎曼和近似计算该积分。

(d) 使用Python，使用20个子区间的梯形法则近似计算该积分。

(e) 使用Python，使用20个子区间的辛普森法则近似计算该积分。

(f) 计算每个前述近似的误差绝对值（|近似值 – 真实值|）。对结果进行评论。

(g) 如果使用500个子区间，比较不同近似的误差。

6. 假设一所大学对所有学生进行相同的数学分班测试。随机抽取20名学生，样本均值为72。如果已知测试分数的标准差为7，求 $\mu$ 的90%置信区间。

7. 在 *wdbc.csv* 文件中，第三列包含每个肿瘤的半径。将半径加载到numpy数组中，并求肿瘤平均半径的90%置信区间。

8. 研究某种藻类，确定其在每天暴露于约八小时光照下以特定速率生长。在显微镜下观察时，发现规定区域内藻类细胞的平均数量为45.6。一名学生决定在每天提供16小时光照的条件下培养相同的藻类。样本中每次观察的藻类数量如下表所示。

| 62 | 59 | 51 | 58 |
| 67 | 47 | 56 | 67 |
| 45 | 74 | 66 | 59 |
| 59 | 66 | 58 | 55 |
| 54 | 58 | 58 | 64 |
| 53 | 69 | 68 | 68 |
| 60 | 50 | 56 | 50 |
| 53 | 68 | 75 | 50 |
| 47 | 62 | 64 | 68 |
| 46 | 58 | 46 | 39 |

进行单尾假设检验，$\alpha = 0.01$，以确定是否有证据表明更多的光照会增加藻类生长。

9. 文件 *courserounds.csv* 包含几位高尔夫球手在四个不同球场上的得分。一个高尔夫组织声称球场2比球场3更难。数据是否支持这一主张？使用数据和Python，在显著性水平 $\alpha = 0.05$ 下比较球场2的平均得分与球场3的平均得分。检验形式如下：

> $H_0 : \mu_{\text{球场 2}} = \mu_{\text{球场 3}}$
> $H_a : \mu_{\text{球场 2}} > \mu_{\text{球场 3}}$

10. 一百名志愿者参加了一项饮食研究。他们的体重（以磅为单位）在饮食开始前和十周后饮食期结束时分别被记录。数据在 *weightdata.csv* 中给出。进行适当的假设检验（$\alpha = 0.05$），以确定该饮食是否有效减轻了体重。

11. 假设一位投资者试图确定各种可用基金是否有不同的回报率。每只基金包含50只股票，每只股票的回报率各不相同。四只基金的数据在文件 *stockdata.csv* 中给出（这不是实际数据）。进行方差分析检验，以确定是否有证据拒绝所有基金具有相同回报率的假设。

12. (a) 修改文本中给出的代码，使方差分析方法成为一个函数，函数的参数是数据观测矩阵。重新做练习11以验证该函数是否正常工作。
(b) 我们如何修改代码以允许每组有不同数量的观测值？研究Python函数中 *args 的使用。

# 7 回归

在本书的这一部分，我们考虑将数学模型拟合到一组数据的想法。*数学模型* 只是一个方程或一组方程，它构成了特定现象的数学表示。我们从一个简单但极其有用的技术开始，称为 *线性回归*。

## 7.1 线性回归

我们将用一个例子来说明这个想法。假设我们希望研究美国15-17岁母亲的出生人数。进一步，我们推测此类出生人数与社区的贫困水平有关。一个简短的网络搜索找到了一个来源（Mind On Statistics, 第3版, Utts and Heckard），其中给出了下表中的数据，每一行代表50个州和哥伦比亚特区中的一个。数据存储在文件 *poverty.txt* 中。第一列是该州生活在贫困线以下的家庭百分比。第二列是每1,000名15-17岁女性的出生率。

| 地点 | 贫困百分比 | 15至17岁出生率 | 18至19岁出生率 | 暴力犯罪率 | 青少年出生率 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 阿拉巴马州 | 20.1 | 31.5 | 88.7 | 11.2 | 54.5 |
| 阿拉斯加州 | 7.1 | 18.9 | 73.7 | 9.1 | 39.5 |
| 亚利桑那州 | 16.1 | 35 | 102.5 | 10.4 | 61.2 |
| 阿肯色州 | 14.9 | 31.6 | 101.7 | 10.4 | 59.9 |
| . | . | . | . | . | . |
| . | . | . | . | . | . |
| . | . | . | . | . | . |
| 威斯康星州 | 8.5 | 15.9 | 57.1 | 4.3 | 32.3 |
| 怀俄明州 | 12.2 | 17.7 | 72.1 | 2.1 | 39.9 |

对于我们的初步研究，我们希望使用贫困百分比来预测15-17岁母亲的出生率。我们用 $X$ 表示贫困水平，用 $Y$ 表示出生率。在回归中，被预测的变量称为 *响应变量*，而用于预测的变量称为 *解释变量*。我们首先绘制数据中给出的所有点。我们只想绘制点，而不是用线连接它们。为此，我们构建一个列表来保存贫困百分比（$X$ 值），另一个列表来保存出生率（$Y$ 值）。我们可以输入每个列表的51个值，但是，如果我们使用的是大型数据集，这将是不可能的或非常不切实际的。这就是我们研究第6.1节文件操作的原因之一。因此，我们将直接从文件加载数据，并将其存储为便于我们在Python中使用的格式。执行此操作的代码如下。

https://doi.org/10.1515/9783110776645-007

代码：

```
import numpy
import matplotlib.pyplot as plt

#open the data file
pov_file = open('poverty.txt','r')
#see how many lines are in the file
count = len(pov_file.readlines())
pov_file.close()
#since the first line contains headers, there are one fewer
#lines of numeric data
count = count-1

#set up some storage space for the data
x = numpy.zeros((count,1))
y = numpy.zeros((count,1))
#now we will reopen the file and read it line by line
#the first line of this file is a header
pov_file = open('poverty.txt','r')
headers = pov_file.readline()
#I printed the headers just in case I wanted to reference them
print(headers)
#now read the rest of the file one line at a time
for i in range(count):
    #get the next line
    l = pov_file.readline()
    #split the line into separate fields
    fields = l.split()
    #the second field is the poverty percent. this is our x value
    x[i] = float(fields[1])
    #the third field holds the births that we want.  store them in y
    y[i] = float(fields[2])
#close the file
pov_file.close()
plt.plot(x,y,'.')
plt.xlabel('Poverty Percentage')
plt.ylabel('Births to 15 to 17 Year Old Mothers')
plt.grid()
plt.show()
```

代码注释详尽，鼓励学生通读代码，确保理解数据是如何加载和绘制的。数据点的图称为 *散点图*。我们示例的散点图如下所示。

从图中我们可以看到一个总体趋势，表明出生数量随着贫困百分比的增加而增加。同时，请注意这些点不一定落在一个函数上。如果我们有两个贫困百分比相同的位置，这两个位置的出生数量很可能不同。因此，这些点不满足函数的垂直线测试。然而，我们可能希望预测给定贫困百分比下的平均出生数量，而线性模型在这种情况下似乎是合适的，因为没有任何迹象表明这些点会随着贫困百分比的增加而形成一条“曲线”。我们很快会讨论模型的适用性，但现在，我们想尝试拟合一条通过数据点的“最佳”直线。那么，“最佳”是什么意思呢？有许多直线可能看起来能很好地“拟合”或代表数据。请参见下图。

我们需要精确定义“最佳直线”的含义。我们这样定义：假设代表数据的直线由以下公式给出

$$\hat{y} = mx + b.$$

我们将使用 $y$ 表示数据点的实际 $y$ 值，使用 $\hat{y}$ 表示由该直线给出的 $y$ 的预测值。因此，$\hat{y}$ 是与 $x$ 相关的 $y$ 的预测值。我们还将点表示为 $(x_i, y_i)$，即数据列表中的第一个点是 $(x_1, y_1)$，第二个点是 $(x_2, y_2)$，依此类推。因此，第 $n^{\text{th}}$ 个点的实际 $y$ 值是 $y_n$，相关的预测值是 $\hat{y}_n = mx_n + b$。实际值 $y$ 与预测值 $\hat{y}$ 之间的差值称为*残差*。因此，对于每个数据点 $(x_i, y_i)$，都有一个相关的残差 $r_i$，其中

$$r_i = y_i - \hat{y}_i.$$

下图展示了我们出生率数据中针对特定线性模型的几个残差。

我们可能会将最佳直线定义为使残差之和最小的直线。然而，这过于简单化了。考虑一个只有两个点的数据集。“最佳”直线显然是通过这两个点的直线（如图 7.1 左图所示）。在这种情况下，两个点的残差都为零，因此残差之和也为零。这听起来都很好。但是，假设这些点是 $(2, 5)$ 和 $(4, 10)$。考虑水平线 $y = 7.5$（如图 7.1 右图所示）。那么，$x = 2$ 的预测值是 $\hat{y} = 7.5$，$x = 4$ 的预测值是 $\hat{y} = 7.5$。因此，第一个点的残差是 $r_1 = 5 - 7.5 = -2.5$，第二个点的残差是 $r_2 = 10 - 7.5 = 2.5$。所以残差之和是 $-2.5 + 2.5 = 0$。

根据残差之和来衡量，两条直线同样“好”。我们知道通过这两个点的直线比水平线更好，因为它完美地预测了两个点。因此，我们必须完善我们对“好”或“最佳”拟合的想法。我们可以通过最小化残差绝对值之和来修正这个想法。因此，新的目标是最小化

$$F = \sum_{i=1}^{n} |r_i|.$$

这是一个好主意，但绝对值函数往往有拐角，这意味着在某些地方函数不可导。这使得最小化过程变得更加困难。因此，我们不使用残差的绝对值，而是将每个残差平方，使其为正并保持函数的可微性。最后，我们将*最佳拟合线*定义为使以下公式最小化的直线

$$F = \sum_{i=1}^{n} (r_i)^2$$

其中 $n$ 是数据点的数量。记住 $r_i = y_i - \hat{y}_i$，且 $\hat{y}_i = mx_i + b$。所以 $F$ 可以写成

$$F = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
$$= \sum_{i=1}^{n} (y_i - (mx_i + b))^2$$
$$= \sum_{i=1}^{n} (y_i - mx_i - b)^2.$$

在如上所示的 $F$ 中，所有的 $x_i$ 和 $y_i$ 都是已知的。它们由我们数据中的 $n$ 个点给出。因此，未知数是 $m$ 和 $b$，它们将定义我们正在寻找的回归直线。所以，$F$ 是 $m$ 和 $b$ 的函数，记为 $F(m, b)$。如果 $F$ 是 $x$ 的函数，我们会通过求导并解 $F' = 0$ 来最小化它（还记得你的第一门微积分课程吗？）。当 $F$ 是两个变量的函数时，我们采取非常相似的方法。我们需要求两个不同的导数，一个将 $m$ 视为变量，另一个将 $b$ 视为变量。我们称这些为*偏导数*。当我们把 $m$ 视为变量时，我们将 $b$ 视为常数。偏导数表示为 $\frac{\partial F}{\partial m}$。因此，$x_i$ 和 $y_i$ 只是数字，我们将 $b$ 视为常数，得到

$$\frac{\partial F}{\partial m} = \sum_{i=1}^{n} [2(y_i - mx_i - b)(-x_i)].$$

同样，将 $m$ 视为常数，我们得到

$$\frac{\partial F}{\partial b} = \sum_{i=1}^{n} [2(y_i - mx_i - b)(-1)].$$

就像在微积分第一学期一样，我们必须将导数设为零并解出由此产生的方程组。

$$\sum_{i=1}^{n} [2(y_i - mx_i - b)(-x_i)] = 0$$
$$\sum_{i=1}^{n} [2(y_i - mx_i - b)(-1)] = 0$$

展开求和使我们能够分离出包含 $m$ 和 $b$ 的项。

$$\sum_{i=1}^{n} [2(y_i - mx_i - b)(-x_i)] = \sum_{i=1}^{n} (-2x_iy_i) + \sum_{i=1}^{n} (2x_i^2m) + \sum_{i=1}^{n} (2x_ib)$$
$$= 2\sum_{i=1}^{n} -x_iy_i + 2m\sum_{i=1}^{n} x_i^2 + 2b\sum_{i=1}^{n} x_i$$

以及

$$\sum_{i=1}^{n} [2(y_i - mx_i - b)(-1)] = \sum_{i=1}^{n} (-2y_i) + \sum_{i=1}^{n} (2x_im) + \sum_{i=1}^{n} (2b)$$
$$= 2\sum_{i=1}^{n} -y_i + 2m\sum_{i=1}^{n} x_i + 2b\sum_{i=1}^{n} 1.$$

因此，待解的方程组变为

$$2\sum_{i=1}^{n} -x_iy_i + 2m\sum_{i=1}^{n} x_i^2 + 2b\sum_{i=1}^{n} x_i = 0$$
$$2 \sum_{i=1}^{n} -y_i + 2m \sum_{i=1}^{n} x_i + 2b \sum_{i=1}^{n} 1 = 0.$$

将所有项除以 2，并重新排列，使不包含 $m$ 或 $b$ 的项位于方程的右侧。然后，我们得到

$$m \sum_{i=1}^{n} x_i^2 + b \sum_{i=1}^{n} x_i = \sum_{i=1}^{n} x_i y_i$$
$$m \sum_{i=1}^{n} x_i + b \sum_{i=1}^{n} 1 = \sum_{i=1}^{n} y_i.$$

这是一个包含未知数 $m$ 和 $b$ 的线性方程组。用矩阵形式表示，该方程组为 $AX = B$，其中

$$A = \begin{bmatrix} \sum_{i=1}^{n} x_i^2 & \sum_{i=1}^{n} x_i \\ \sum_{i=1}^{n} x_i & \sum_{i=1}^{n} 1 \end{bmatrix}, \quad X = \begin{bmatrix} m \\ b \end{bmatrix}, \quad \text{and} \quad B = \begin{bmatrix} \sum_{i=1}^{n} x_i y_i \\ \sum_{i=1}^{n} y_i \end{bmatrix}.$$

我们现在可以使用 Python 来构建这些矩阵并求解方程组，就像我们在第 4.3 节中所做的那样。完整的代码如下。

```python
import numpy as np
import matplotlib.pyplot as plt

#open the data file
pov_file = open('poverty.txt','r')
#see how many lines are in the file
count = len(pov_file.readlines())
pov_file.close()
#since the first line contains headers, there is one less actual
#lines of data
count = count-1

#set up some storage space for the data
x = np.zeros((count,1))
y = np.zeros((count,1))
#now we will reopen the file and read it line by line
#the first line of this file is a header
pov_file = open('poverty.txt','r')
headers = pov_file.readline()
#i printed the headers just in case i wanted to reference them
print(headers)
#now read the rest of the file and store the x's and the y's
for i in range(count):
    #get the next line and store it in l
    l = pov_file.readline()
    #split the line into separate fields (assumes space delimited)
    fields = l.split()
    #the second field (which will have an index of 1) is the poverty percent.
    #this is our x value
    x[i] = float(fields[1])
    #the third field holds the births that we want.  store them in y
    y[i] = float(fields[2])
    #close the file
    pov_file.close()

    #our variables are m and b.  we need the matrix of coefficients
    A = np.zeros((2,2))
    #first row of coefficients
    A[0,0] = np.sum(x*x)
    A[0,1] = np.sum(x)
    #second row of coefficients
    A[1,0] = np.sum(x)
    #the sum of 1 is equal the number of terms in the sum
    A[1,1] = len(x)
    #now we need the right hand side
    B = np.zeros(2)
    B[0] = np.sum(x*y)
    B[1] = np.sum(y)
    print('A=',A)
    print('B=',B)
    #now solve the system X = [m b]
    X = np.linalg.solve(A,B)
    print('X=',X)
```

输出：
Location    PovPct  Brth15to17    Brth18to19    ViolCrime    TeenBrth

A= [[9690.44  669.  ]
 [ 669.     51.  ]]
B= [16163.14  1136.4 ]
X= [1.37334539 4.26729284]

Process finished with exit code 0

代码的前 34 行与之前相同，加载文件并填充 x 和 y 值的列表。构建 A 矩阵的代码从第 36 行开始。第 39 行计算 $\sum_{i=1}^{n} x_i^2$ 并将值放入矩阵 A 的第一行第一列。第 40 行对 x 值求和（$\sum_{i=1}^{n} x_i$）并将其赋值给 A 的第一行第二列。第 42 行将相同的和放入 A 的第二行第一列。根据代数知识，我们知道 $\sum_{i=1}^{n} 1 = n$。

因此，第二行第二列应填入的值是数据集中等于x数组长度的点的数量。这在第44行完成。构建B矩阵的代码从第46行开始，将$\sum_{i=1}^n x_i y_i$放入B的第一个元素，将$\sum_{i=1}^n y_i$放入B的第二个分量。最后，在第52行求解该系统，结果存储在X中。变量X包含两个值：第一个是$m = 1.37334539$，第二个是$b = 4.26729284$。这是一个重要的程序。它访问数据文件，执行算术运算以构建矩阵，并求解线性系统。想象一下手动完成所有这些操作。然后，想象数据发生变化，你必须重新做一遍。

让我们将散点图和回归线一起绘制出来，以确保一切正常工作。我们添加以下代码。

```
Code:
54  m = X[0]
55  b = X[1]
56  yhat = m*x+b
57  plt.plot(x,y,'.')
58  plt.plot(x,yhat)
59  plt.legend(['data','regression line'])
60  plt.show()
```

这将生成下面的图表。

![](img/92e57e43727f6e464250ba24b0c885cd_180_0.png)

我们的回归模型现在由$\hat{y} = 1.373x + 4.267$给出，我们可以用它来预测给定贫困百分比下的预期平均出生人数。例如，如果某个地区的贫困百分比为16.2%，那么我们预计

$\hat{y} = 1.373(16.2) + 4.267 = 26.5096$

该地区每1,000名15-17岁母亲的出生人数。

这似乎是一种构建线性模型的非常好的方法。然而，还有一些问题需要解决。虽然我们知道我们已经最小化了残差平方和来推导这条线，但我们不知道是否应该使用直线而不是其他函数形式。此外，如果我们希望使用多个解释变量来辅助预测，我们如何扩展该方法来实现这一点？

### 7.1.1 相关性

为了解决模型是否应该是线性的问题，我们使用一种称为*相关系数*的度量。在不进行推导的情况下，我们将依赖以下性质：

$\sum_{i=1}^{n} (y_i - \bar{y})^2 = \sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2 + \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$。

左边的和表示观测值相对于其均值的总变异性。这与我们在第6章讨论变异和标准差时使用的和相同。我们称之为*总平方和*，*SST*。右边的第一个和表示回归所解释的变异量。我们用*SSR*表示。右边的第二个和计算误差（或残差）的总变异，*SSE*。因此，我们有

$SST = SSR + SSE$。

所以，回归所解释的总变异比例由下式给出

$\frac{SSR}{SST} = \frac{\sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$。

我们用$R^2$表示这个比例，称为*决定系数*。如果$R^2$接近1，则直线拟合数据良好。如果接近0，则直线拟合不佳，可能需要探索其他模型。$R^2$的平方根称为*相关系数*，通常用$r$表示。$r$的符号与回归线斜率的符号相同。相关系数具有以下性质：

- $-1 \leq r \leq 1$。
- 如果$r = \pm 1$，则数据是完全线性的。也就是说，所有数据点都位于同一条线上。这在现实世界中几乎不可能发生，因此如果出现这种情况，应持怀疑态度。
- 如果$r$接近1或$-1$，则回归线对数据拟合良好。
- 如果$r$接近0，则数据显示没有线性关系。

要将其应用于我们的出生率问题，我们只需添加以下代码。

```
Code:
61  SSR = np.sum((yhat-ybar)*(yhat-ybar))
62  SST = np.sum((y-ybar)*(y-ybar))
63  print('SSR=',SSR)
64  print('SST=',SST)
65  R2 = SSR/SST
66  print('R squared=',R2)
67  print('r=',np.sqrt(R2))
```

```
Output:
SSR= 1725.2594895969914
SST= 3234.8941176470585
R squared= 0.5333279627871965
r= 0.7302930663693833

Process finished with exit code 0
```

由于回归线的斜率为正（$m \approx 1.373$），$r$为正。我们发现$r \approx 0.73$。这表明出生人数和贫困百分比之间确实存在线性关系。然而，这种关系并非压倒性地强。这个值是否“足够强”取决于问题的背景和数据点的数量。通常，随着$r$接近$\pm 1$，模型（预测）的准确性会提高。最后，$R^2 = 0.5333$告诉我们，数据中约53%的变异可由回归线解释。同样，我们忽略了许多理论。如果想了解更多关于线性回归的知识，可以参考大量概率和统计教科书，它们对该主题的讨论比这里呈现的要详细得多。

**参见练习1。**

### 7.1.2 多元线性回归

在我们的例子中，我们目前只有一个变量，即贫困百分比，用于预测出生率。假设我们还希望使用与该州相关的犯罪率来辅助预测出生率。那么，我们的模型将如下所示：

$\hat{y} = m_1x_1 + m_2x_2 + b,$

其中$x_1$是贫困百分比，$x_2$是犯罪率，$\hat{y}$是预测的出生率。当模型中包含多个自变量时，我们称该过程为*多元线性回归*。我们可以像之前那样继续，现在需要对$m_1$、$m_2$和$b$求偏导数。将每个偏导数设为零并求解所得的系统。这是一种可接受的方法。但是，如果我们想使用五个或十个预测变量呢？你可以看到这可能会变得多么繁琐。也许，在我们构建这些系统时，我们会看到一种模式出现，从而加快我们的工作。事实上，很可能是这样。但还有另一种方法，它通过使用回归过程的矩阵表示来实现相同的回归线。为了减少符号复杂性，让我们用$p$表示贫困率，用$c$表示犯罪率。那么，如果我们的数据是完全线性的，对于每个点，我们将有：

$y_i = m_1p_i + m_2c_i + b.$

为方便起见，我们将截距写在前面，得到

$y_i = b + m_1p_i + m_2c_i.$

现在，我们构建矩阵来存储$y$值和预测变量。因此，我们令

$$\mathbf{Y} = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix}, \quad \mathbf{A} = \begin{bmatrix} 1 & p_1 & c_1 \\ 1 & p_2 & c_2 \\ \vdots & \vdots & \vdots \\ 1 & p_n & c_n \end{bmatrix}, \quad \text{and} \quad \mathbf{S} = \begin{bmatrix} b \\ m_1 \\ m_2 \end{bmatrix}.$$

那么，对于完美数据，方程组可以表示为$\mathbf{AS} = \mathbf{Y}$。现在，如果$\mathbf{A}$是一个方阵，我们可以像之前求解系统那样求解它。然而，$\mathbf{A}$不是方阵，并且在实际数据中，对于相同的$(p, c)$对，我们可能有不同的$y$值。因此，求$\mathbf{A}$的逆矩阵可能不可行。为了解决这种“非方阵”问题，我们将方程两边乘以$\mathbf{A}$的转置，得到

$$\mathbf{A}^T\mathbf{AS} = \mathbf{A}^T\mathbf{Y}.$$

如果我们检查这个系统，我们会发现它生成了与通过求导数并将常数项移到一边（这对我来说似乎不可思议）所生成的方程相同的方程。但是，由于它是矩阵形式，我们可以像以前一样使用矩阵方法求解。因此，令$\mathbf{Q} = \mathbf{A}^T\mathbf{A}$。那么我们有

$$\mathbf{QS} = \mathbf{A}^T\mathbf{Y}.$$

最后，我们只需将两边乘以$\mathbf{Q}$的逆矩阵来求解回归模型中的系数，即，

## 7.1 多元线性回归

$$QS = A^TY$$
$$Q^{-1}QS = Q^{-1}A^TY$$
$$S = Q^{-1}A^TY.$$

我们将把这个思想应用到当前的模型中。我们希望使用贫困率和犯罪率作为自变量（解释变量），出生率作为因变量（响应变量）。因此，A 将包含一列全为1的数据，一列贫困率数据，以及一列犯罪率数据。一旦构建好 A，我们就可以让 Python 完成剩下的工作，如下所示。

```python
Code:
1 import numpy as np
2
3 #open the data file
4 pov_file = open('poverty.txt','r')
5 #see how many lines are in the file
6 count = len(pov_file.readlines())
7 pov_file.close()
8 #since the first line contains headers, there is one less actual
9 #lines of data
10 count = count-1
11
12 #set up some storage space for the data
13 A = np.ones((count,3))
14 y = np.zeros((count,1))
15 #now we will reopen the file and read it line by line
16 #the first line of this file is a header
17 pov_file = open('poverty.txt','r')
18 headers = pov_file.readline()
19 #i printed the headers just in case i wanted to reference them
20 print(headers)
21 #now read the rest of the file
22 for i in range(count):
23     #get the next line
24     l = pov_file.readline()
25     #split the line into separate fields
26     fields = l.split()
27     #the second field is the poverty percent
28     A[i,1] = float(fields[1])
29     #the fifth field is the crime rate
30     A[i,2] = float(fields[4])
31     #the third field holds the births that we want.  store them in y
32     y[i] = float(fields[2])
33 #close the file
34 pov_file.close()
35 #multiply both sides by A_transpose
36 A_trans = A.transpose()
37 Q = np.dot(A_trans,A)
38 #right hand side
39 RHS = np.dot(A_trans, y)
40
41 #now solve the system
42 X = np.linalg.solve(Q,RHS)
43 print('X=',X)
44 print('yhat = {:.4f} + {:.4f}(poverty) + {:.4f}(crime)'\n45       .format(X[0,0],X[1,0],X[2,0]))
46
47 ybar = np.average(y)
48
49 yhat = np.dot(A,X)
50
51 SSR = np.sum((yhat[:,0]-ybar)*(yhat[:,0]-ybar))
52 SST = np.sum((y-ybar)*(y-ybar))
53 print('SSR=',SSR)
54 print('SST=',SST)
55 R2 = SSR/SST
56 print('R squared=',R2)
57 print('r=',np.sqrt(R2))
```

注意，在第13行我们初始化了数据矩阵 A。它被建立为三列，并预加载了1而不是0。然后，我们可以保持第一列不变，并根据需要调整第二列和第三列。这些数据值在第28行和第30行被赋值。y 值与之前一样。为了完成回归，我们使用了方程 (7.1)。我们在第36行获取数据矩阵的转置，并在第37行将转置乘以数据矩阵得到 Q。我们还必须将方程的右侧乘以 A^T，这在第39行完成，创建了 RHS。然后，我们在第42行像往常一样求解。向量 X 包含模型的截距和系数。结果在输出中显示。

```
Output:
Location      PovPct  Brth15to17  Brth18to19  ViolCrime  TeenBrth

X= [[5.98220133]
 [1.03649967]
 [0.34420732]]
yhat = 5.9822 + 1.0365(poverty) + 0.3442(crime)

Process finished with exit code 0
```

我们可以用与前面示例类似的方式计算决定系数。我们添加以下代码。

```python
Code:
57  ybar = np.average(y)
58  yhat = np.dot(A,X)
59  SSR = np.sum((yhat[:,0]-ybar)*(yhat[:,0]-ybar))
60  SST = np.sum((y-ybar)*(y-ybar))
61  print('SSR =',SSR)
62  print('SST =',SST)
63  R2 = SSR/SST
64  print('R squared =',R2)
```

```
Output:
SSR = 2092.1951714030574
SST = 3234.8941176470585
R squared = 0.6467584703900114

Process finished with exit code 0
```

使用这种矩阵方法，我们可以通过向数据矩阵添加列来包含任意多的预测变量。无论变量数量多少，方法都保持不变。

使用像 Python 这样的语言的一个优点是，其他聪明的人也在使用这种语言。因此，库和包一直在被开发和提供。因此，有可用的包可以为我们计算回归线。这样的包有很多，但我选择演示在 *scikit* 中找到的第三方库。所以，如果你没有安装 scikit，你需要像我们之前安装其他包一样，将其添加到你的 Python 安装中。*scikit* 包包含 sklearn，其中包含了我们希望使用的回归方法。我们将使用这个包来执行我们之前完成的多元回归，使用贫困率和犯罪率作为自变量。此外，我们可以使用我们在第6.2节介绍的 genfromtxt 方法来加速将数据加载到矩阵的过程。构建回归的代码如下。

```python
Code:
1  import numpy as np
2  from sklearn.linear_model import LinearRegression
3  
4  # load the poverty percent into column 1 of A and the crime rate in column 2
5  # we do not need a column of ones because the method will do that for us
6  A = np.genfromtxt('poverty.txt',dtype=float,usecols=(1,4), skip_header=True)
7  # load the birth rates into Y
8  Y = np.genfromtxt('poverty.txt',dtype=float,usecols=(2), skip_header=True)
9  
10 # now the data matrix A and the actual y values Y are complete
11 # fit the regression line and store it.
12 # we are storing it in a variable named birthmodel of type LinearRegression
13 birthmodel = LinearRegression()
14 # find the parameters for the regression line
15 birthmodel.fit(A, Y)
16 # get the coefficient of determination (R-squared)
17 R2 = birthmodel.score(A, Y)
18 print('R squared =',R2)
19 # variables of type LinearRegression have components called
20 # coef_ and intercept_ that store the coefficients and intercept of
21 # the model.
22 coeff = birthmodel.coef_
23 intercept = birthmodel.intercept_
24 print('yhat = ({:.4f})poverty + ({:.4f})crime + {:.4f}'\n      .format(coeff[0],coeff[1],intercept))
```

如果检查这段代码，我们会发现只有11行是实际可执行的语句。其余的是注释。因此，我们用11条语句构建了一个完整的多元回归代码。希望我们开始看到编程语言的强大之处。让我们稍微看一下这段代码。

在第2行，我们使用了不同形式的 import 语句。scikit 包非常大，如果我们只需要其中一小部分，导入整个包将是低效的。因此，我们只从中获取我们需要的线性回归模块，称为 LinearRegression。第6行将贫困率和犯罪率加载到矩阵 A 中。我们可以看到使用了数据文件的第2列和第5列（索引1和4），并且跳过了标题行。由于 poverty.txt 是空格或制表符分隔的，我们不需要像在第6章中那样在 genfromtxt 中指定分隔符。在第8行，15-17岁青少年的出生率被加载到向量 Y 中。当我们自己编写回归方法时，我们必须在数据矩阵中包含一列全为1的数据。这里不需要这样做，因为 scikit 中的方法会在需要时为我们完成。第13行设置了一个变量来保存线性回归的结果。这里的变量类型是 LinearRegression。这就像说我们为一组项目预留了空间，这个包叫做 birthmodel。这个包有一个预构建的方法，可以完成我们在前面的回归示例中所做的所有相同工作。这个方法叫做 .fit，我们在第15行用 birthmodel.fit(A, Y) 构建了回归模型，指定了数据矩阵和与数据关联的实际 y 值。一旦执行了这一行，回归就完成了，但我们必须知道如何访问这些信息。这种访问是通过包中的其他项来实现的。要找到决定系数，我们使用 .score 项，如第17行所示。记住，我们的回归模型将如下所示

$\hat{y} = (c_1)poverty + (c_2)crime + b,$

其中 $c_1$ 和 $c_2$ 是变量的系数，$b$ 是模型的截距。要访问系数值，我们使用 `coef_` 方法。它将返回在执行 `.fit` 时计算出的系数向量。第22行将这个系数向量赋值给变量 `coeff`。类似地，截距 ($b$) 通过使用 `.intercept_` 方法找到，并在第23行赋值给变量 `intercept`。`coeff` 和 `intercept` 变量用于在第26行打印找到的回归模型。程序的输出如下。

**输出：**
R squared = 0.6467584703900118
yhat = (1.0365)poverty + (0.3442)crime + 5.9822

Process finished with exit code 0

我们可以看到，回归模型和 $R^2$ 值与我们之前发现的相同。如果我们想计算特定贫困率和犯罪率下的 $\hat{y}$，我们可以使用 `.predict` 方法。假设 $p = 15$ 且 $c = 10$。那么，我们可以用以下命令计算预测值：

```python
yhat = birthmodel.predict([[15,10]])
```

这等价于 $1.0365(15)+0.3442(10)+5.9822$。注意，该方法的参数是一个矩阵。这就是为什么有两对方括号。如果我们想要所有数据点的预测值，我们可以使用以下命令：

```python
yhat = birthmodel.predict(A)
```

当我们有多个解释变量时，我们不能再使用散点图来“可视化”数据，因为我们离开了二维空间（即，我们不仅仅有 $x$ 和 $y$）。因此，我们更多地依赖于像 $R^2$ 这样的度量来告诉我们线性模型是否合适。此外，一旦我们有了线性模型，系数的绝对值表示哪个变量对预测的影响更大。在我们的例子中，因为1.0365明显大于0.3442，我们可以说在预测出生率方面，贫困率比犯罪率起着更大的作用。

还有许多其他可用的方法，使人们能够研究残差和其他拟合度度量。使用像 *scikit* 这样的第三方包通常需要编写更少的代码。相反，精力集中在安装和实现包上，以及访问和使用产生的模型上。如果学生有动力进一步研究线性回归，将会发现丰富的可用理论和应用。

**参见练习2和3。**

## 7.2 逻辑回归

在进行线性回归时，我们有一个连续的因变量（目标变量），即该变量被允许在数据范围内取任何值。例如，在我们的出生率示例中，出生率可以是任何正百分比。我们不受整数百分比的限制，也没有其他约束。然而，在许多情况下，这种自由度并不存在。假设我们调查了50名运动员，获取他们的身高和所从事的运动。进一步，我们推测“高个子”运动员更可能打篮球。那么，我们的响应变量就是运动员是否打篮球的指示变量。因此，该变量只有两种选择：是（他们打篮球）或否（他们不打篮球）。我们查看数据，发现其中25人打篮球。调查结果如下表所示。

| 篮球运动员身高（英寸） | 非篮球运动员身高（英寸） |
|---|---|
| 78.29 | 74.22 |
| 82.28 | 71.2 |
| 81.36 | 73.85 |
| 80.27 | 74.2 |
| 76.48 | 74.35 |
| 78.33 | 68.99 |
| 82.05 | 69.45 |
| 80.71 | 70.77 |
| 76.02 | 76.87 |
| 79.44 | 73.29 |
| 70.87 | 70.61 |
| 75.32 | 75.85 |
| 79.46 | 73.8 |
| 74.52 | 71.01 |
| 77.8 | 72.65 |
| 74.9 | 76.8 |
| 78.97 | 74.39 |
| 81.12 | 67.63 |
| 83.04 | 70.95 |
| 78.59 | 69.17 |
| 75.73 | 69.94 |
| 77.59 | 71.79 |
| 75.69 | 72.04 |
| 78.72 | 70.69 |
| 76.32 | 68.4 |

我们可以用值1表示运动员打篮球，用值0表示运动员不打篮球。让我们用变量 y 表示运动状态。因此，我们看到0和1是 y 仅有的两个可能值。不存在 y = 0.5，或 y = 0.23，或任何其他值的情况。这意味着 y 不是连续的，而是*离散的*。当一个变量是离散的时，我们可以列出该变量的可能值，并且数值之间存在间隔。对于当前示例，我们可以使用身高作为第一个坐标，篮球状态 y 作为第二个坐标来绘制数据。我们得到以下散点图。

![](img/92e57e43727f6e464250ba24b0c885cd_190_0.png)

我们可以继续进行线性回归，以找到最佳拟合线，如下图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_190_1.png)

该回归线产生的决定系数为 $R^2 = 0.5604$。虽然这似乎是一个中等成功的回归，但很明显这些数据不是线性的。此外，由于目标值应为0或1，大多数值的预测都不会非常接近这两个值中的任何一个。回归也可能产生远高于1或低于0的预测值，这在理论上对于此场景是没有意义的。相反，我们可能寻求使用一个非线性模型，该模型能更好地尝试接近0或1。其中一种曲线是逻辑函数，

$$f(x) = \frac{e^{g(x)}}{1 + e^{g(x)}}$$

一个逻辑函数的例子叠加在之前的回归结果上，如下图所示。

![](img/92e57e43727f6e464250ba24b0c885cd_191_0.png)

人们可以很容易地看出，这样的曲线会“更接近”更多的数据点，从而减少残差平方和。如果我们把这条曲线解释为成为篮球运动员的概率，我们可以很容易地将所有预测编码为0或1。任务就变成了寻找“最佳”的逻辑函数来拟合数据。在这个大任务中，我们还必须找到一种方法将自变量（解释变量）纳入逻辑函数中。

虽然线性回归构建的模型旨在预测目标（响应）变量的值，但逻辑回归构建的模型是为了预测特定结果的概率（例如，$P(Y = 1)$）。然后，如果预测概率为0.5或更大，我们将预测结果分配为1。否则，我们将预测结果分配为0。通过预测概率而不是目标本身，我们消除了线性回归在此数据上可能存在的偏差。构建预测概率的模型比线性回归的情况要复杂得多。

虽然该过程的细节超出了本文的范围，但我们为那些希望（或需要）了解一些理论以理解全局的学生提供一些背景知识。使用我们的篮球示例，让身高用 $x$ 表示，篮球状态用 $y$ 表示。我们让1表示运动员是篮球运动员。然后，我们用 $p$ 表示成为篮球运动员的概率。因此，$P(y = 1) = p$。任何事件 $E$ 的优势比由下式给出

$$\text{Odds}(E) = \frac{\text{probability of } E}{1 - (\text{probability of } E)} = \frac{P(E)}{1 - P(E)}$$

所以，对于我们的例子，我们有

$$\text{Odds}(\text{playing basketball}) = \frac{P(y = 1)}{1 - P(y = 1)} = \frac{p}{1 - p}.$$

逻辑回归的过程试图找到一条曲线，该曲线能最好地拟合作为目标的优势比。然而，很明显，事件的优势比不是线性的。由于优势比公式涉及一个分数（包含 $p$），我们可以通过取优势比的自然对数来分解这个分数。可以证明，我们可以用线性方式对 $\ln(\text{odds of } E)$ 进行建模。在我们的例子中，我们可以找到系数，使得

$$\text{Predicted}(\ln(\text{Odds of } E)) = c_0 + c_1(\text{height}).$$

这可能看起来有点随意，但请考虑以下内容。假设我们完美地拟合了模型，使得

$$\ln(\text{Odds of } E) = c_0 + c_1(\text{height}).$$

那么，如果 $x = \text{height}$，我们有

$$\ln\left(\frac{p}{1 - p}\right) = c_0 + c_1x$$
$$e^{\ln\left(\frac{p}{1 - p}\right)} = e^{c_0 + c_1x}$$
$$\frac{p}{1 - p} = e^{c_0 + c_1x}$$
$$p = (1 - p)e^{c_0 + c_1x}$$
$$p = e^{c_0 + c_1x} - pe^{c_0 + c_1x}$$
$$p + pe^{c_0 + c_1x} = e^{c_0 + c_1x}$$
$$p(1 + e^{c_0 + c_1x}) = e^{c_0 + c_1x}$$
$$p = \frac{e^{c_0 + c_1x}}{1 + e^{c_0 + c_1x}}.$$

最后一个方程表明，如果优势比的对数是线性的，那么 $p$ 的模型就是一个逻辑函数（并且我们知道该逻辑函数的参数）。非常好！因此，我们寻求找到 $c_0$ 和 $c_1$ 的“最佳”值来定义 $p$ 的预测值，

$$\hat{p} = \frac{e^{c_0 + c_1x}}{1 + e^{c_0 + c_1x}}.$$

那么，我们能从这一点开始进行线性回归吗？我们可能会忍不住这样做，使用优势比的对数作为目标变量。问题在于我们需要每个观测值的优势比值。例如，我们的一个（身高，篮球状态）对是 (78.29, 1)。所以我们有一个身高78.29英寸且打篮球的运动员。由于我们知道他打篮球，我们可能会说他打篮球的概率是1。如果我们这样做，他打篮球的优势比将是 $\frac{1}{1-1} = \frac{1}{0} = \infty$。显然，这在尝试计算回归系数时会造成问题。因此，逻辑回归并不试图最小化残差平方和。相反，它试图最大化所有观测值都发生的概率。这种最大化要求我们构建所谓的联合概率函数。为此，你需要了解一些本文未涵盖的概率知识，但我们将构建一个名为*似然函数*的新函数，该函数以 $c_0$ 和 $c_1$ 为变量。似然函数还将包含数据中的所有观测值。然后，就像我们在线性回归中所做的那样，我们将对每个变量求导。最后，我们需要解出所得的方程组。这听起来很简单。然而，所得的方程组使得我们无法使用本文中讨论的方法。我们将不得不使用更复杂的求解技术。希望我们已经清楚地表明，逻辑回归是一个比线性回归复杂得多的过程。因此，我们绝对应该寻找一个包或库来完成这项工作。

sklearn 包（来自 scikit）包含执行逻辑回归的方法，类似于我们在上一节中使用的线性回归方法。接下来给出了为我们的篮球示例执行逻辑回归的代码。

```
Code:
1 import numpy as np
2 import matplotlib.pyplot as plt
3
4 #load the required tools for logistic regression
5 from sklearn.linear_model import LogisticRegression
6 from sklearn import metrics
7
8 #create space for the height values. This must be a matrix, even
9 #if there is only one variable.
10 x = np.zeros((50,1))
11 x[:,0] = np.array([78.29, 82.28, 81.36, 80.27, 76.48, 78.33, 82.05, 80.71,
12 76.02, 79.44, 70.87, 75.32, 79.46, 74.52, 77.80, 74.90, 78.97, 81.12,
13 83.04, 78.59, 75.73, 77.59, 75.69, 78.72, 76.32,74.22, 71.20, 73.85,
14 74.20, 74.35, 68.99, 69.45, 70.77, 76.87, 73.29, 70.61, 75.85, 73.80,
15 71.01, 72.65, 76.80, 74.39, 67.63, 70.95, 69.17, 69.94, 71.79, 72.04,
16 70.69, 68.40])
17
18 #create storage space for status values
19 #this initializes with 1's in all the values
```

### 7.2.1 数字识别模型

虽然前面的例子只涉及一个变量、两个类别（是篮球或不是）和50个观测值，但我们通常会在涉及多个变量和多个类别的更大数据集上使用逻辑回归。逻辑回归可以自然地（尽管过程繁琐）扩展到几乎任意数量的类别和变量。幸运的是，这种扩展的大部分复杂性都隐藏在所提供的逻辑回归方法中。为了展示逻辑回归的强大功能，我们考虑一个包含在sklearn包中的示例数据集。该数据集名为digits，包含大量数字0、1、2、3、4、5、6、7、8和9的图像。图像数据由一个8×8的矩阵表示，其中矩阵的每个元素代表图像该部分的强度（或深浅）。例如，下面给出了其中一个矩阵及其对应的图像。

![](img/92e57e43727f6e464250ba24b0c885cd_197_0.png)

蓝色的网格是人为添加的，以便于定位图像的特定区域。上面的矩阵D代表一个被标记为4的图像。注意，D(0, 0) = 0对应于图像左上角的黑色方块。同样，D(3, 2)对应于从上往下第4行、从左往右第3列的方块。其值为15，对应于图像中颜色浅得多的色调。矩阵的每个元素对应图像的一个网格方块。在Python中生成图像需要使用matplotlib包中的一个新方法。生成图像（不带网格线）的代码如下所示。

```python
import numpy as np
import matplotlib.pyplot as plt
#plot a sample image
D = np.matrix([
 [ 0.,  0.,  0.,  2., 13.,  0.,  0.,  0.],
 [ 0.,  0.,  0.,  8., 15.,  0.,  0.,  0.],
 [ 0.,  0.,  5., 16.,  5.,  2.,  0.,  0.],
 [ 0.,  0., 15., 12.,  1., 16.,  4.,  0.],
 [ 0.,  4., 16.,  2.,  9., 16.,  8.,  0.],
 [ 0.,  0., 10., 14., 16., 16.,  4.,  0.],
 [ 0.,  0.,  0.,  0., 13.,  8.,  0.,  0.],
 [ 0.,  0.,  0.,  0., 13.,  6.,  0.,  0.]])

plt.imshow(D,cmap = plt.cm.gray)
plt.show()
```

矩阵的值被加载到一个名为D的矩阵中。然后，我们使用.imshow方法来构建图像。有一个名为cmap的参数，用于指定在给图像着色时使用的颜色方案。有许多颜色映射可供选择，用户也可以自定义一个。其他几个颜色映射的例子是cmap = plt.cm.summer和cmap = plt.cm.Purples。matplotlib的文档提供了更多可用颜色映射的信息。

sklearn包提供了一个大型的图像数据库及其对应的数字标签。我们希望使用逻辑回归来构建一个模型，根据提供的图像预测其对应的数字。要加载图像数据，我们使用以下代码。

```python
from sklearn.datasets import load_digits

#get the data for all the images
digits = load_digits()

# Determine the size of the image data
print('Image Data Shape' , digits.data.shape)
# Make sure the targets are appropriate size
print('Label Data Shape', digits.target.shape)
```

```
Output:
Image Data Shape (1797, 64)
Label Data Shape (1797,)

Process finished with exit code 0
```

现在，这种数据加载方法仅适用于当前情境。正如我们所见，数据可能存在于多种位置和格式中。我们必须根据具体情况来处理数据的查找和处理。在本例中，数据通过sklearn包中的一个方法加载。我们通过第4行的`load_digits()`命令将数据赋值给一个名称（我们选择了digits）。这样我们就得到了一个名为digits的变量，它是一种新类型的变量（即`load_digits`返回的内容）。digits变量具有一些可用的方法，我们用它们来查找digits数据的形状以及与每条数据记录相关联的标签。从输出中我们可以看到，图像数据存储在一个1797行64列的矩阵中。因此，digits的每一行包含一个8×8矩阵的强度值。我们还看到共有1,797张图像被表示。在sklearn中，y值（响应值）被称为目标值。通过`.target.shape`方法，我们看到有1,797个对应的标签，告诉我们每张图像应该代表哪个数字。

在这种情况下，我们将矩阵中的64个位置中的每一个都视为一个变量（图像中的64个不同位置）。我们有十个类别，分别对应数字0到9，并且我们有1,797个观测值。我们希望执行逻辑回归，从这些数据中构建一个模型。对于大型数据集，通常的做法是将数据分成两组。我们使用一组数据实际进行回归分析。我们使用另一组数据作为新数据，以查看模型对未见过的数据的预测效果如何。用于执行回归的数据称为训练集，而用于测试模型准确性的数据称为测试集。我们可以自己进行这种划分，但sklearn已经提供了为我们执行此操作的例程。接下来给出了划分digits数据的代码。

```
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(digits.data,
    digits.target, test_size=0.25, random_state=1)
```

第一条命令从sklearn包中导入所需的方法。第二条命令将数据和目标值分成两组。解释性变量被加载到名为x_train和x_test的矩阵中，响应值（目标值）被加载到名为y_train和y_test的向量中。x表示自变量，y表示目标变量。请注意，我们并非必须使用这些名称。任何有效的变量名都是允许的，但通常，最佳实践要求变量名尽可能有意义。通过设置`test_size=0.25`，我们使用75%的数据来“训练”或拟合模型，剩余的25%将用于测试模型，以查看其性能如何。数据中的记录是随机选择进行划分的，`random_state`参数使我们能够在一定程度上控制选择过程。如果`random_state`被设置为一个整数，那么每次运行程序时，训练和测试数据的划分将是相同的，从而使结果可重现。不同的整数将选择不同的随机集合。如果未包含该参数，则每次运行程序时都会选择不同的随机数据集。一旦数据被划分完成，我们就应该能够在训练数据上运行逻辑回归。我们执行此操作的方式类似于我们处理篮球问题的方式。接下来给出了建议的代码。

```
Code:
1  from sklearn.model_selection import train_test_split
2  from sklearn.datasets import load_digits
3  from sklearn.linear_model import LogisticRegression
4  
5  #get the data for all the images
6  digits = load_digits()
7  
8  # Determine the size of the image data
9  print('Image Data Shape' , digits.data.shape)
10 # Make sure the targets are appropriate size
11 print('Label Data Shape', digits.target.shape)
12 
13 x_train, x_test, y_train, y_test = train_test_split(digits.data,
14                             digits.target, test_size=0.25, random_state=1)
15 
16 # all parameters not specified are set to their defaults
17 logisticRegr = LogisticRegression()
18 
19 #do the logistic regression
20 logisticRegr.fit(x_train, y_train)
21 # Use score method to get accuracy of model
22 score = logisticRegr.score(x_test, y_test)
23 print('Percent correct =', score)
```

第17、20和22行与我们在篮球示例中用于执行逻辑回归的方法相同，只是`.score`方法应用于测试数据，而不是用于构建回归模型的数据。该代码尝试在训练数据上拟合回归模型，并打印测试数据中被正确预测的百分比。然而，给出了以下输出。

```
Output:
Image Data Shape (1797, 64)
Label Data Shape (1797,)
/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/
site-packages/sklearn/linear_model/_logistic.py:938:
ConvergenceWarning: lbfgs failed to converge (status=1):
STOP: TOTAL NO. of ITERATIONS REACHED LIMIT.
Increase the number of iterations (max_iter) or scale the data as shown in: https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options: https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
n_iter_i = _check_optimize_result(
Percent correct = 0.9688888888888889

Process finished with exit code 0
```

最后一行表明进程以退出码0完成，并显示了0.968888的分数，表明构建了一个有效的回归模型。然而，我们收到了一条STOP消息。显然，这是我们应该重视的信息。阅读该消息，它说已达到最大迭代次数。此外，它说我们可以增加`max_iter`参数或缩放数据。我们将研究这两种选项。正如我们之前讨论的，优化逻辑回归的似然函数不能像我们之前在本书中那样通过求解线性系统来完成。相反，解是通过迭代过程获得的。该过程从一个初始猜测开始。然后，每次迭代都旨在改进之前的解（很像我们在文本前面介绍的二分法中看到的那样）。每次迭代后的解被称为迭代值。只要迭代值有显著改善，该过程就会继续。因此，在前面的情况下，迭代次数有限制，而该过程尚未达到它认为的最佳解。因此，我们需要研究如何更改此最大迭代次数。经过调查，我们发现`max_iter`参数是在逻辑回归初始化时（第17行）设定的。我们可以如下修改该初始化。

**Code:**
17 logisticRegr = LogisticRegression(max_iter=2800)

通过反复试验，我们可以找到允许过程在没有警告的情况下结束的迭代次数。

**Output:**
Image Data Shape (1797, 64)
Label Data Shape (1797,)
Percent correct = 0.9688888888888889

Process finished with exit code 0

从计算的角度来看，下一个问题是我们是否可以减少所需的迭代次数。更少的迭代意味着过程耗时更短。在不太了解求解器工作原理的情况下，我们查看之前给出的警告的另一部分。我们可以尝试缩放数据。数值数据的缩放很常见。如果数据集中的数字相差几个数量级，在尝试用这些数字进行计算时通常会导致数值问题。通常舍入和截断误差会成为问题，迭代求解器也可能遇到困难。缩放数据的方法有很多，但最简单和最常见的方法之一是简单地将所有值除以同一个数字。通常，我们找到数据中的最大绝对值，并将所有数字除以该最大值。然后，缩放后的值都在-1和1之间。如果所有值都是正数，那么缩放后的值都在0和1之间。我们可以在Python中进行这样的缩放，但sklearn已经提供了执行多种不同类型缩放的方法。因此，我们将尝试使用提供的默认缩放。再次，我们需要sklearn中另一个名为*preprocessing*的包。为了缩放当前示例的数据，我们如下修改之前的代码。

```
Code:
1  from sklearn.model_selection import train_test_split
2  from sklearn.datasets import load_digits
3  from sklearn.linear_model import LogisticRegression
4  from sklearn import preprocessing
5
6  #get the data for all the images
7  digits = load_digits()
8
9  #scales the data to help with numeric computation
10 data_scaled = preprocessing.scale(digits.data)
11
12 # Print to show there are 1797 images (8 by 8 images for a dimensionality of 64)
13 print('Image Data Shape' , digits.data.shape)
14 # Print to show there are 1797 labels (integers from 0-9)
15 print('Label Data Shape', digits.target.shape)
16
17 x_train, x_test, y_train, y_test = train_test_split(data_scaled, digits.target,
18                                                     test_size=0.25, random_state=0)
19
20 # all parameters not specified are set to their defaults
21 logisticRegr = LogisticRegression(max_iter=100)
22 #logisticRegr = LogisticRegression()
23
24 #do the logistic regression
25 logisticRegr.fit(x_train, y_train)
26 # Use score method to get accuracy of model
27 score = logisticRegr.score(x_test, y_test)
28 print('Percent correct =',score)
```

第4行导入了必要的方法。第10行使用`processing.scale`应用默认的缩放方法，并将缩放后的数据存储在`data_scaled`中。请注意，你需要对测试数据使用与训练数据相同的缩放方式。在本例中，我们在分割数据之前对整个数据集进行了缩放，因此我们知道应用了相同的缩放。第17行被修改为分割缩放后的数据，而不是原始数据。最后，我们再次通过试错法来观察缩放数据是否减少了拟合模型所需的迭代次数。确实，我们可以将`max_iter`从2,800减少到100。因此，缩放大大减少了求解模型所需的时间。输出如下。

**输出：**
图像数据形状 (1797, 64)
标签数据形状 (1797,)
正确率 = 0.9666666666666667

进程已结束，退出代码为 0

第27行计算的`score`值是通过计算测试集中所有观测值的预测值，并将预测值与已知的实际目标值进行比较而得出的。因此，该模型的预测正确率约为97%。这些图像的质量和清晰度各不相同。有些是“打印”的数字，有些是手写的。能达到97%的正确率似乎令人惊叹。

让我们像之前一样生成混淆矩阵。为此，我们需要包含以下几行代码。在代码的顶部，我们需要以下语句：

```
from sklearn import metrics
```

然后，在模型拟合之后，我们包含以下几行。

```
**代码：**
30  predictions = logisticRegr.predict(x_test)
31  print('Number of predictions =',len(predictions))
32  cm = metrics.confusion_matrix(y_test, predictions)
33  print(cm)
```

程序将给出以下混淆矩阵。

**输出：**
预测数量 = 450
[[37  0  0  0  0  0  0  0  0  0]
 [ 0 40  0  0  0  0  0  0  2  1]
 [ 0  0 43  1  0  0  0  0  0  0]
 [ 0  0  0 44  0  0  0  0  1  0]
 [ 0  0  0  0 37  0  0  1  0  0]
 [ 0  0  0  0  0 46  0  0  0  2]
 [ 0  1  0  0  0  0 51  0  0  0]
 [ 0  0  0  0  1  0  0 47  0  0]
 [ 0  3  1  0  0  0  0  0 44  0]
 [ 0  0  0  0  0  1  0  0  0  46]]

我们可以看到测试数据包含了450张图像。从混淆矩阵中，我们可以看到所有37个“0”都被正确预测了。在43个“1”中，除了3个之外，其余都被正确预测了。在这3个中，有两个被预测为“8”，一个被预测为“9”。我们可以使用该矩阵读取所有预测的类似结果。在450个预测中有15个错误。

参见练习4–5。

## 7.3 神经网络

我们要考虑的最后一个主题是一种非常强大的分类技术，称为*神经网络*。关于神经网络底层数学的详细文献实际上相当稀少。在 https://d2l.ai/chapter_preface/index.html 找到了一个很好的资源，但即使它也没有完全解释数学过程。可以肯定的是，神经网络的复杂性非常高，远远超出了我们这里的讨论范围。我们将把重点转向该过程及其在Python中实现的更广泛图景。虽然线性回归和逻辑回归有一组独立（输入）变量和一组因（目标）变量，但神经网络在输入和目标变量之间包含了中间变量。这些中间变量构成了所谓的网络*隐藏层*。当使用这样的隐藏层时，该方法就变成了*深度学习*方法。图7.3给出了一个小型神经网络的示意图。

每个圆圈代表网络的一个*节点*。第一列节点，记为$I_1$和$I_2$，构成了网络的输入层。中间列，$H_1$、$H_2$和$H_3$，构成一个*隐藏层*，最后一列，$O_1$和$O_2$，构成*输出层*。输出层对应于我们希望将与输入相关联的对象分配到的类别。在这个网络中，只有两个类别。理论上，任何层都可以有任意有限数量的节点，如果需要，我们也可以有多个隐藏层。网络中的箭头（边）表示每一层的每个节点都对下一层每个节点的值有贡献。此外，每个节点都有一个与之关联的权重，以表示该节点对相关节点的贡献量。例如，$w_{11}$是$I_1$对$H_1$贡献的权重（系数），$w_{12}$是$I_1$对$H_2$的贡献，而$w_{ij}$是在计算下一层节点$j$时分配给节点$i$的权重。最后，输入层之后的每一层都被分配一个偏置变量，该变量将以一种有助于网络后续决策过程的方式调整下一层的值。对于所讨论的网络，输入将按如下方式处理。我们让小写字母表示相关大写节点的特定值。因此，$i_1$是$I_1$的一个特定值，$h_2$是$H_2$的一个值，依此类推。我们还分配$b$作为隐藏层的偏置，$k$作为输出层的偏置。那么，

$$h_1 = w_{11}i_1 + w_{21}i_2 + b$$
$$h_2 = w_{12}i_1 + w_{22}i_2 + b$$
$$h_3 = w_{13}i_1 + w_{23}i_2 + b.$$

在使用$h_1$、$h_2$和$h_3$计算输出值之前，会应用一个*激活函数*。这类似于我们在逻辑回归中看到的，当时应用逻辑函数来获得最终输出。可以使用几种不同的激活函数，但大多数都试图将计算值映射到0和1之间的数字。通常使用一个以0为下界、1为上界的逻辑函数。该函数称为sigmoid函数，定义为

$$S(x) = \frac{1}{1 + e^{-x}}.$$

然后，一旦计算出隐藏值，就对每个值应用激活：

$$a_1 = S(h_1)$$
$$a_2 = S(h_2)$$
$$a_3 = S(h_3).$$

这些转换后的值然后用于计算下一层：

$$o_1 = q_{11}a_1 + q_{21}a_2 + q_{31}a_3 + k$$
$$o_2 = q_{12}a_1 + q_{22}a_2 + q_{32}a_3 + k.$$

最后，我们再次应用激活函数以获得最终输出，$r_1, r_2$。

$$r_1 = S(o_1)$$
$$r_2 = S(o_2).$$

$r_1$和$r_2$中较大的值决定了决策中选择哪个类别。刚才描述的过程称为*前向传播*。虽然通常将网络表示为图7.3所示，但这种描绘没有明确显示数据在网络中传播时的激活值。更明确的图示类似于这里给出的。

我们必须有数据来拟合网络（数据越多越好），每条数据记录将包括感兴趣方面的度量以及与该记录相关的类别或类别。例如，假设我们有包含狗和猫特征的数据。每条数据记录可能包括体重、身高、毛色、尾巴长度等度量。但是，每条记录还会包括该动物是属于狗类还是猫类。因此，如果$O_1$代表狗，$O_2$代表猫，那么对于一只狗，我们知道$r_1 = 1$且$r_2 = 0$。如果动物是猫，那么$r_1 = 0$且$r_2 = 1$。现在，网络计算出的$r_1$和$r_2$的值可能不会恰好是1或0。它们将是0和1之间的小数。因此，最终输出存在误差。为了将权重拟合到输入和内部节点，必须开发一个函数来指示每条数据记录的误差大小。我们将所有误差相加，得到误差函数的最终值。然后，我们尝试最小化误差函数。对于如此多的变量，这种最小化并非易事。即使在描绘的小型网络中，也有14个变量：

$w_{11}, w_{12}, w_{13}, w_{21}, w_{22}, w_{23}, b, q_{11}, q_{12}, q_{21}, q_{22}, q_{31}, q_{32}, k.$

这非常复杂，通常通过一种称为*最速下降*或*梯度下降*的方法来完成。此类方法超出了本文的范围，但其思想是这样的。为所有变量分配初始值（随机或通过有根据的估计）。然后，数据通过网络传播，并计算误差。使用所有节点的当前值，以寻求更低误差值的方式调整权重。应用新的权重，数据再次传播。重复该过程，直到误差函数不再变化或达到可接受的容差。最速下降算法将使用误差函数的导数来调整权重和偏置，这些导数可以通过反向遍历网络来找到，这个过程称为*反向传播*。

让我们考虑一个例子。一项小型研究是关于用于酿酒的不同葡萄品种，所有葡萄都生长在意大利的同一地区（参见 https://archive.ics.uci.edu/ml/datasets/wine）。研究人员检查了178个葡萄酒样本，并记录了几个属性的测量值。目标是根据属性值预测使用了三种品种中的哪一种。这些属性是：

- 1. 酒精
- 2. 苹果酸
- 3. 灰分
- 4. 灰分的碱度
- 5. 镁
- 6. 总酚
- 7. 类黄酮
- 8. 非类黄酮酚
- 9. 原花青素
- 10. 颜色强度
- 11. 色调
- 12. 稀释葡萄酒的OD280/OD315
- 13. 脯氨酸

文件*wine.csv*包含所有178个样本的数据。作为数据科学家，我们不必是葡萄酒专家才能构建一个有用的模型。我们需要知道有13个输入变量和3个类别。在数据文件中，品种类型作为每条记录的第一个字段给出，后面是13个属性的值。这里显示了一条示例行（记录）：

## 神经网络分类示例

2,11.84,2.89,2.23,18,112,1.72,1.32,.43,.95,2.65,.96,2.52,500

显然，逗号用于分隔属性的值。对于这个例子，我们知道这种葡萄酒是用2型栽培品种种植的。从神经网络的角度来看，我们需要一个具有13个节点的输入层和一个具有3个节点的输出层。关于隐藏层的数量以及每个隐藏层中节点数量的决定很难确定。但一旦我们有了Python代码，我们就可以尝试不同的组合，看看是否有显著的改进。对于我们的例子，我们将从一个包含5个节点的隐藏层开始。为了在Python中构建这个网络，我们首先导入所有相关的包。

```python
Code:
1  print('importing packages')
2  import numpy as np
3  from sklearn.model_selection import train_test_split
4  import matplotlib.pyplot as plt
5  from sklearn.preprocessing import StandardScaler
6  from sklearn import metrics
7  from sklearn.neural_network import MLPClassifier
8  print('packages imported')
```

这些包中的大多数在之前的文本中已经使用过。我们没有导入整个预处理模块，而是只导入了包含的标准缩放例程。特定于神经网络拟合的代码在第7行导入。此外，使用打印语句来告知我们程序在每一步正在做什么。这些打印充当一种状态更新，以便我们知道代码确实在按预期进行。一旦包被导入，数据文件就被读取并存储。

```python
Code:
9  print('reading data')
10  winedata = np.genfromtxt('wine.csv', delimiter=',')
11  m,n = winedata.shape
12  print('winedata dimensions:',m,n)
13  x = winedata[:,1:]
14  y = winedata[:,0]
```

数据由第10行读取。第11和12行确定保存数据的矩阵的大小，并在屏幕上显示此信息。第13列将第2-14列存储在名为x的矩阵中，而第14行将矩阵的第一列存储在名为y的变量中。x矩阵保存葡萄酒属性，y矩阵保存相关的类别。正如我们在逻辑回归中所做的那样，我们应该将数据分成训练集和测试集。对于如此小的数据集，我们必须决定分割是否仍然留下足够的数据来有效地构建模型，但分割通常是一个好的做法。

```python
Code:
15  x_train, x_test, y_train, y_test = \
16      train_test_split(x, y, test_size=0.25,random_state=0)
17
18  print('x_train.shape',x_train.shape)
19  print('y_train.shape',y_train.shape)
20  print('x_test.shape',x_test.shape)
21  print('y_test.shape',y_test.shape)
```

第15和16行完成了训练集和测试集的分割。训练集包含75%的数据，而测试集包含剩余的25%。打印语句用于显示每个集合中的记录数（行）和属性数（列）。这使得人们可以检查分割是否按预期实现。我们还应该缩放数据，以减少在将权重拟合到数据时数值误差的可能性和幅度。回想一下，我们在上一节的逻辑示例中应用了缩放。在那个例子中，我们在分割之前缩放了所有数据。这确保了所有数据都接收到相同的转换。由于我们的葡萄酒示例中的数据已经分割成训练集和测试集，我们必须以稍微不同的方式进行缩放。我们必须将相同的缩放应用于测试数据，就像应用于训练数据一样。为此，我们“拟合”一个缩放器到训练数据，然后将相同的缩放器应用于测试数据。

```python
Code:
22  scaler = StandardScaler()
23  # Fit only to the training data
24  scaler.fit(x_train)
25  # Now apply the transformations to the data:
26  x_train = scaler.transform(x_train)
27  x_test = scaler.transform(x_test)
```

StandardScaler模块在第5行导入。第22行设置了一个StandardScaler类型的变量。我们将变量称为scaler，但任何有效的变量名都是可以接受的。在第24行，一个缩放模型被拟合到训练数据。然后第26和27行将相同的转换应用于训练和测试数据。缩放完成后，我们准备将神经网络拟合到我们的数据。与逻辑回归一样，我们使用训练数据来拟合网络的参数。代码如下。

```python
print('fit to neural net')
winenetwork = MLPClassifier(hidden_layer_sizes=(10),max_iter=1000)
winenetwork.fit(x_train,y_train)
```

一个名为winenetwork的MLPClassifier类型的变量在第29行初始化。记录一下，MLP代表多层感知器。网络初始化为一个具有十个节点的隐藏层。此外，参数优化的最大迭代次数设置为1000（就像我们在逻辑回归中所做的那样）。网络实际上在第30行使用MLPClassifier类的.fit方法构建。当执行整个代码时，显示以下输出。

```
importing packages
packages imported
reading data
winedata dimensions: 178 14
x_train.shape (133, 13)
y_train.shape (133,)
x_test.shape (45, 13)
y_test.shape (45,)
fit to neural net

Process finished with exit code 0
```

从输出中，我们看到代码执行没有错误（退出代码为0）。我们还可以看到原始数据包含178条记录。分割后的数据似乎很合适，因为训练集有133条，测试集有45条记录。它们加起来是预期的178条。x矩阵有13列，对应于13个葡萄酒属性，y矩阵只有一列，对应于与葡萄酒相关的栽培品种类别。因此，事情似乎运行正常，但我们不知道网络对测试数据的预测效果如何。为了获取与一组输入值相关的预测，我们使用winenetwork变量的.predict方法。我们可以传递单个观测值或多个观测值的输入值。所有测试数据的预测在以下代码的第31行计算。

```python
predictions = winenetwork.predict(x_test)
proport_correct = winenetwork.score(x_test, y_test)
print('proportion of correct predictions',proport_correct)
# get the confusion matrix
35  cm = metrics.confusion_matrix(y_test, predictions)
36  print('Confusion Matrix:')
37  print(cm)
```

.score方法将输入的预测值与输入相关的实际类别进行比较。该方法返回正确预测的比例。对于我们的葡萄酒数据，分数在第32行计算并在第33行显示。我们应该注意，由于模型中的权重最初是通过随机过程选择的，当代码再次执行时，分数可能会改变（即使分割的随机状态是固定的）。我们可以通过在第29行初始化MLPClassifier时分配一个rand_state参数来固定权重的随机性。最后，混淆矩阵也在第35行打印。特定执行的输出如下。

**输出：**

```
importing packages
packages imported
reading data
winedata dimensions: 178 14
x_train.shape (133, 13)
y_train.shape (133,)
x_test.shape (45, 13)
y_test.shape (45,)
fit to neural net
proportion of correct predictions 0.9777777777777777
Confusion Matrix:
[[16  0  0]
 [ 1 20  0]
 [ 0  0  8]]

Process finished with exit code 0
```

和以前一样，混淆矩阵为我们提供了关于所做预测的更多细节。对于这个特定的情况，测试集中只有一个不正确的预测。一个被分类为类型1的观测值被预测为类型0。所有其他预测都是正确的。

sklearn包还包括计算给定网络特定度量的例程。其中一个例程提供了一个*分类报告*。考虑我们之前数字识别模型中的示例混淆矩阵。矩阵和相关的分类报告如下。

混淆矩阵：
[[37  0  0  0  0  0  0  0  0  0]
 [ 0 42  0  0  0  0  0  0  1  0]
 [ 0  0 44  0  0  0  0  0  0  0]
 [ 0  0  0 44  0  0  0  0  1  0]
 [ 0  0  0  0 37  0  0  1  0  0]
 [ 0  0  0  0  0 47  0  0  0  1]
 [ 0  1  0  0  0  0 51  0  0  0]
 [ 0  0  0  0  0  0  0 48  0  0]
 [ 0  1  0  1  0  0  0  0 46  0]
 [ 0  0  0  0  0  1  0  1  0 45]]

分类报告：
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        37
           1       0.95      0.98      0.97        43
           2       1.00      1.00      1.00        44
           3       0.98      0.98      0.98        45
           4       1.00      0.97      0.99        38
           5       0.98      0.98      0.98        48
           6       1.00      0.98      0.99        52
           7       0.96      1.00      0.98        48
           8       0.96      0.96      0.96        48
           9       0.98      0.96      0.97        47

    accuracy                           0.98       450
   macro avg       0.98      0.98      0.98       450
weighted avg       0.98      0.98      0.98       450

该分类器的类别在左侧给出：0,1,2,3,...,9。分类报告中报告的一些度量涉及*假阳性*和*假阴性*的概念。对于类别$j$，*真阳性*分类发生在属于类别$j$的对象被预测为类别$j$时。对于类别$j$，*假阳性*发生在属于非$j$类别的对象被分类为类别$j$时。分类器的*精确率*衡量正向预测的准确性：

$$\text{precision}(j) = \frac{\text{true positive predictions for } j}{\text{true positive predictions for } j + \text{false positive predictions for } j}$$

用混淆矩阵$CM$表示，

$$\text{precision}(j) = \frac{CM_{jj}}{\text{Sum of column } j}.$$

请注意，如果一个对象属于类别$j$但被识别为类别$i$（$i \neq j$），那么该对象不包含在精确率的计算中。这种分类被称为*假阴性*。同样，如果一个不属于类别$j$的对象被分配到非$j$的类别，则发生*真阴性*。

*召回率*衡量检测到的真阳性比例。在这种情况下，假阴性分类被纳入计算：

$$recall(j) = \frac{\text{true positives for } j}{\text{true positives for } j + \text{false negatives for } j} = \frac{CM_{jj}}{\text{Sum of row } j}.$$

$f1$度量是精确率和召回率的加权平均值。它是比较不同分类器模型时首选的度量：

$$f1 = \frac{2(\text{precision})(\text{recall})}{\text{recall} + \text{precision}}.$$

类别的*支持度*是该类别的实际出现次数。*准确率*是正确预测的比例：

$$accuracy = \frac{\text{sum of diagonal of CM}}{\text{sum of all elements in CM}}.$$

*宏平均*是度量的未加权平均值，而*加权平均*在计算度量的平均值时使用支持度作为权重。因此，加权平均由下式给出

$$weighted\ avg = \frac{\sum_{i \in class}(\text{support}_i)(\text{measure value}_i)}{\sum_{i \in class} \text{support}_i}.$$

我们可以编写Python函数来计算这些度量中的每一个，但sklearn提供了一种轻松生成所有这些度量的方法。该报告只需一行代码即可生成。

```
print(metrics.classification_report(y_test, predictions))
```

包含我们葡萄酒网络分类报告的程序单独执行产生以下输出。

输出：
importing packages
packages imported
reading data
winedata dimensions: 178 14
x_train.shape (133, 13)
y_train.shape (133,)
x_test.shape (45, 13)
y_test.shape (45,)
fit to neural net
proportion of correct predictions 0.9777777777777777
Confusion Matrix:
[[16  0  0]
 [ 0 20  1]
 [ 0  0  8]]

precision    recall  f1-score   support

        1.0       1.00      1.00      1.00        16
        2.0       1.00      0.95      0.98        21
        3.0       0.89      1.00      0.94         8

    accuracy                           0.98        45
   macro avg       0.96      0.98      0.97        45
weighted avg       0.98      0.98      0.98        45

Process finished with exit code 0

检查混淆矩阵显示$CM(1,2) = 1$。这反映了类别2的假阴性和类别3的假阳性。因此，类别3的精确率由$\frac{8}{0+1+8} \approx 0.89$给出，而类别2的召回率由$\frac{20}{0+20+1} \approx 0.95$给出。

**参见练习6。**

我们以关于混淆矩阵呈现的简要讨论结束本节。对于程序员来说，混淆矩阵输出的外观通常不是关注点。程序员知道矩阵代表什么以及如何解释矩阵的条目。然而，如果要在某种演示中包含此类信息，那么更清晰的显示可能更合适。有库例程可以创建基于颜色的混淆矩阵。其中一个例程是seaborn包中的.heatmap方法，但我们现在已经掌握了足够的Python知识来生成我们自己的有意义的、吸引人的混淆矩阵表示。为此，我们可以像处理上一节的数字数据一样处理混淆矩阵。然后，我们可以使用.imshow方法显示矩阵。唯一需要的代码是：

```
plt.imshow(cm, cmap ='Blues')
```

添加这一行并重新运行代码会产生以下混淆矩阵和相关图像。

![](img/92e57e43727f6e464250ba24b0c885cd_215_0.png)

**输出：**
混淆矩阵：
[[16  0  0]
 [ 1 20  0]
 [ 0  0  8]]

当然，可以选择任何可用的颜色映射。图像很好，但肯定还有改进的空间。首先要注意的是$CM(0,0)$和$CM(2,2)$分别是其各自行中唯一的非零条目，但相应的颜色阴影非常不同。更合适的做法是按行和（或列和）缩放条目，以便阴影更能代表网络预测中的准确性。此外，轴缩放没有意义。我们应仅包含类别标签。我们可以通过以下代码实现这两个目标。

```
Code:
39  rowsums = np.sum(cm,0)
40  scaledcm = cm/rowsums
41  plt.imshow(scaledcm, cmap ='Blues', alpha=0.75)
42  plt.xticks(np.arange(0,3,1),['1','2','3'])
43  plt.yticks(np.arange(0,3,1),['1','2','3'])
44  plt.show()
```

第39行计算cm中所有行的行和。如果我们将0替换为1，则计算列和而不是行和。第40行将cm中的所有条目除以相应的行和。第41行生成图像（alpha参数允许我们设置颜色的透明度）。最后，第42-43行定义轴刻度线位置和要使用的标签。执行时，将创建以下混淆矩阵和图像。

**输出：**
混淆矩阵：
[[16  0  0]
 [ 1 20  0]
 [ 0  0  8]]

![](img/92e57e43727f6e464250ba24b0c885cd_216_0.png)

最后，如果显示矩阵的实际条目会很有帮助。我们可以通过使用.text方法在matplotlib中在图上写文本。该方法需要文本显示的x和y坐标以及要显示的实际文本。由于我们希望显示cm的内容，我们将使用嵌套循环系统和一些试错来确定文本的位置。循环结构添加如下。

**代码：**

```
39  rowsums = np.sum(cm,0)
40  scaledcm = cm/rowsums
41  plt.imshow(scaledcm,cmap ='Blues',alpha=0.75)
42  plt.xticks(np.arange(0,3,1),['1','2','3'])
43  plt.yticks(np.arange(0,3,1),['1','2','3'])
44  for i in range(3):
45      for j in range(3):
46          plt.text(i-.1,j+.05,str(cm[i,j]))
47  plt.show()
```

最终结果在下图中说明。

## 7.4 练习

1.  使用青少年生育率示例中的数据，找出基于贫困率预测18-19岁女性（而非15-17岁）生育率的线性回归直线。
    (a) 创建一个散点图，以贫困率为解释变量，生育率为响应变量。
    (b) 在散点图上绘制回归直线。
    (c) 求出决定系数并解释其值。
2.  Efron等人（2004年，《统计年鉴》）收集了442名糖尿病患者的数据。数据包含在`diabetes.txt`文件中。数据的前四个字段是：年龄、性别（1 = 男性，2 = 女性）、体重指数（BMI）和血压（BP）。最右列是疾病进展的指标。
    (a) 使用此数据，以年龄、性别、BMI和BP作为解释变量，找出预测疾病进展的线性回归模型。
    (b) 求出决定系数和相关系数。
    (c) 根据R²和r的值，评论线性模型的强度。
    (d) 对于一位45岁、BMI为30、血压为112的女性，预测的疾病进展是多少？
3.  使用上一题的糖尿病数据。
    (a) 仅使用年龄、BMI和血压作为解释变量，分别为男性和女性找出回归模型。
    (b) 求出与男性和女性相关的R²值。评论结果。
4.  按以下方式修改数字识别示例中的逻辑回归：
    (a) 不使用图像矩阵中的所有64个条目，仅使用图像矩阵的奇数行。因此，解释变量总数将为32个，而不是64个。
    (b) 为修改后的数据构建逻辑回归模型，并将预测准确度与示例模型进行比较。
5.  使用练习2中的糖尿病数据，根据下表为疾病进展字段（Y）分配类别。

| 疾病进展 | 类别 |
|---|---|
| 0–50 | 0 |
| 50–100 | 1 |
| 100–150 | 2 |
| 150–200 | 3 |
| 200以上 | 4 |

    (a) 使用年龄、性别、BMI和BP作为解释变量，以上述描述的类别作为目标值，构建一个逻辑回归模型。使用整个数据集作为训练数据（和测试数据）。为避免警告信息，你可能需要增加回归变量中的`max_iter`参数。
    (b) 对于给定数据，类别预测的准确度如何？
    (c) 将逻辑回归的结果与之前的线性回归结果进行比较。
6.  回顾第7.2节中用于识别数字的逻辑回归模型。
    (a) 修改逻辑模型，创建一个具有两个隐藏层的神经网络模型。第一个隐藏层应有60个节点，第二个隐藏层应有30个节点。
    (b) 使用测试数据为生成的网络生成分类报告。
    (c) 比较逻辑模型和神经网络模型的结果。
    (d) 添加代码，为数字识别模型生成一个美观的混淆矩阵显示。你可以修改文本中开发的代码，或使用`seaborn`包中的`.heatmap`方法。
7.  Moody等人收集了关于心脏状况的数据。数据包含大量心电图观测值，包含在文件`mitbih_test.csv`和`mitbih_train.csv`中。（Moody GB, Mark RG）。MIT-BIH心律失常数据库的影响。IEEE Eng in Med and Biol 20(3):45–50 (May–June 2001)。 (PMID: 11446209)。数据已经（如文件名所示）被分为训练集和测试集。
    (a) 每个心电图包含187个振幅值。第188列是心电图的类别。使用训练集找出并绘制与每个类别相关的一个心电图。在图上包含图例。y值是心电图的振幅。你可以让x值为[0, 1, 2, . . . 186]。
    (b) 构建一个神经网络模型，以预测心电图所指示的心脏状况分类。
    (c) 为测试数据集生成预测。
    (d) 显示分类报告。
    (e) 显示一个美观的混淆矩阵。

# A Python代码

## A.1 第2章代码

```python
# 第2章：
# 2.1,算术

# 加法、减法、乘法、除法

3+5
3-5
3*5
5/3

# 幂运算
print(5**3)

# 打印
print('3+5 =',3+5)
print('The value of 2/3 to four decimal places is {:.4f}. '.format(2/3))
print('The radius is {}, and the area is {:.3f}.'.format(4.0, 3.14*4**2))
print('The radius is {:.2f}, and the area is {:.5f}.'.format(4.0, 3.14*4**2))
```

## A.2 第3章代码

```python
# 指数函数
# 导入包，math包
import math
print(math.e)

# 同一个指数值的两种表示
print(math.e**3)
print(math.exp(3))

# 也可以在numpy中完成
import numpy
print(numpy.exp(3))

# 三角函数
# 打印一个三角函数值表
import numpy
print("angle |{:>5} |{:>5} |{:>5} |{:>5} |{:>5} |".format(
    '0','\u03C0/6','\u03C0/4','\u03C0/3','\u03C0/2'))
print('----------------------------------------')
print("cos(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|".format(
    numpy.cos(0),numpy.cos(numpy.pi/6),numpy.cos(numpy.pi/4),
    numpy.cos(numpy.pi/3),numpy.cos(numpy.pi/2)))
print("sin(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|".format(
    numpy.sin(0),numpy.sin(numpy.pi/6),numpy.sin(numpy.pi/4),
    numpy.sin(numpy.pi/3),numpy.sin(numpy.pi/2)))
# ==========================================
```

```python
# 变量类型
r = 4
print(type(r))
q = 3
print(type(q))
a = r/q
print(a)
print(type(a))
```

```python
# 字符串
x = 'Will Miles'
print(x)

fname = 'Will'
lname = 'Miles'
name = fname+lname
print(name)

name = fname + ' ' + name
print(name)

fname = 'Will'
name = 4*fname
print(name)
```

```python
# 访问和切片字符串
coursename = 'Scientific Computing'
print(coursename[3])
print(coursename[0:10])
print(coursename[11:])
```

```python
# 在字符串中查找
coursename = 'Scientific Computing'
a = coursename.find('Comp')
print(a)
b = coursename.find('not')
print(b)
```

```python
# 使用大写以忽略大小写敏感性
coursename = 'Scientific Computing'
# 将字符串转换为大写
Ucourse = coursename.upper()
print(Ucourse, coursename)
# 搜索'comp'的大写形式
a = Ucourse.find('comp'.upper())
print(a)
# ============================================
```

```python
# 定义函数
def f(x):
    y = 3.0*x**2-2.0*x+1.0
    return y

y = f(3)
print('f(3)=',y)
# ============================================
```

```python
# 从键盘输入
import numpy as np
radius_str = input('Enter the radius: ')
# 将半径转换为浮点值
radius = float(radius_str)
# 计算面积，A = pi*r^2
area = np.pi*radius**2
print('The area of a circle with radius {:.3f} cm is {:.3f}\n square cm'.format(radius, area))
# ============================================
```

```python
# Python列表
x = [1,2,3,4]
print('x=',x)
y = [1,'a',3.14,'c','will']
print('y=',y)
# ============================================
```

```python
# 绘图
import matplotlib.pyplot as plt
x = [0,1,2,3,4,5]
y = [0,1,4,9,16,25]
plt.plot(x,y,'b*-',label='f(x)=x^2')
plt.xlabel('x-axis')
plt.ylabel('y-axis')
plt.title('Big Title')
plt.grid()
plt.show()
# --------------------------------------------------
```

```python
import matplotlib.pyplot as plt
x = [0,1,2,3,4,5]
y = [0,1,4,9,16,25]
z = [0,2,4,6,8,10]
plt.plot(x,y,'b*-',label='f(x)=x^2')
plt.xlabel('x-axis')
plt.ylabel('y-axis')
plt.title('Big Title')
plt.grid()
plt.plot(x,z,'b--',label="f'(x)=2x",c='0.45')
plt.legend()
plt.show()
# --------------------------------------------------
```

```python
import numpy as np
def f(x):
    y = x**2
    return y

x = np.arange(0,5.1,0.1)
print('x=',x)
y = f(x)
print('y=',y)
# --------------------------------------------------
```

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
def f(x):
```

## 214 — 一段 Python 代码

```python
# 向量化函数
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 使用 if 语句定义一个分段函数
# 在这个例子中，我们将函数命名为 pw
def pw(x):
    # 分段函数的逻辑
    if x <= 0:    # 条件是 x<=0
        y = x**2    # 条件为真
    else:       # 否则
        y = x + 1  # 条件为假
    return y

vpw = np.vectorize(pw)
a = -2
b = 2
n = 100
dx = (b - a) / n
x = np.arange(a, b + dx, dx)
y = vpw(x)
plt.plot(x, y)
plt.show()
# --------------------------------------------------

import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 使用 if 语句定义一个分段函数
# 在这个例子中，我们将函数命名为 pw
def pw(x):
    # 分段函数的逻辑
    if x <= 0:    # 条件是 x<=0
        y = x**2    # 条件为真
    else:       # 否则
        y = x + 1  # 条件为假
    return y

vpw = np.vectorize(pw)

# 为 -2<x<=0 设置列表
a = -2
b = 0
n = 50
dx = (b - a) / n
x = np.arange(a, b + dx, dx)
y = vpw(x)
plt.plot(x, y, 'b')

# 现在处理函数的第二部分
a = 0
b = 2
n = 50
dx = (b - a) / n
# 在这个列表中，我们想排除左端点 0
# 所以我们将使用一个略大于 0 的起始值
x = np.arange(a + dx, b + dx, dx)    # 注意，这包含了 2
y = vpw(x)
plt.plot(x, y, 'b')
plt.grid()
plt.show()
# --------------------------------------------------

import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 使用 if 语句定义一个分段函数
# 在这个例子中，我们将函数命名为 pw
def pw(x):
    # 分段函数的逻辑
    if x <= 0:    # 条件是 x<=0
        y = x**2    # 条件为真
    else:       # 否则
        y = x + 1  # 条件为假
    return y

vpw = np.vectorize(pw)

# 为 -2<x<=0 设置列表
a = -2
b = 0
n = 50
dx = (b - a) / n
x = np.arange(a, b + dx, dx)    # 最后一个元素可能略高于零
x[n] = b                    # 将最后一个元素赋值为零
y = vpw(x)
plt.plot(x, y, 'b')

# 现在处理函数的第二部分
a = 0
b = 2
n = 50
dx = (b - a) / n
# 在这个列表中，我们想排除左端点 0
# 所以我们将使用一个略大于 0 的起始值
x = np.arange(a + dx, b + dx, dx)    # 注意，这包含了 2
y = vpw(x)
plt.plot(x, y, 'b')
plt.grid()
# plt.plot(0, 0, 'b.', markersize=11)
# plt.plot(0, 1, 'b.', fillstyle='none', markersize=11)
plt.show()
# --------------------------------------------------
```

## A.3 第 4 章代码

```python
# 矩阵
import numpy as np

# 创建矩阵
A = np.array([[1, 2, 3, 4], [-2, 4, -3, 5], [-1, 3, -3, 4]])
print('A = ')
print(A)

# 访问第二行，第三列
a23 = A[1, 2]
print('第二行，第三列的值是 ', a23)

# 查找矩阵的大小
m, n = np.shape(A)
print('行 = {}。列 = {}'.format(m, n))

# 获取矩阵的第三行
Arow3 = A[2, :]
print('第三行是 ', Arow3)

# 获取矩阵的第二列
Acol2 = A[:, 1]
print('第二列是 ', Acol2)
# --------------------------------------------------
```

```python
import numpy as np

# 创建矩阵
A = np.array([[1, 2, 3, 4], [-2, 4, -3, 5], [-1, 3, -3, 4]])
print('A = ')
print(A)

# 证明矩阵是不可变的
B = A
# 修改 B
B[0, 0] = 2
# 证明 A 也被修改了。
print('A = ')
print(A)
# --------------------------------------------------
```

```python
import numpy as np

# 创建矩阵
A = np.array([[1, 2, 3, 4], [-2, 4, -3, 5], [-1, 3, -3, 4]])
print('原始 A = ')
print(A)

# 证明矩阵是不可变的
B = A.copy()
# 修改 B
B[0, 0] = 2
# 证明 A 也被修改了。
print('B 被修改后的 A =')
print(A)
print('修改后的 B =')
print(B)
# --------------------------------------------------
```

```python
# 矩阵算术
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 创建矩阵
A = np.array([[1, 2], [3, 4]])
B = np.array([[-1, 3], [2, -5]])
print('A =')
print(A)
print('B =')
print(B)

# 两个矩阵相加
print('A+B = ')
print(A + B)

# 从 A 中减去 B
print('A-B = ')
print(A - B)

# 逐元素乘法
print('A*B = ')
print(A * B)

# 逐元素除法
print('A/B = ')
print(A * B)

# 标量乘法
# 将 A 乘以 3
print('3A = ')
print(3 * A)
# --------------------------------------------------
```

```python
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 创建矩阵
A = np.array([[1, 2, 3], [-1, 2, -3]])
B = np.array([[1, 2], [0, 4], [-3, 2]])
print('A =')
print(A)
print('B =')
print(B)

# 标准矩阵乘法
C = np.dot(A, B)
print('AB =')
print(C)
# ==================================================
```

```python
# 单位矩阵
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 创建矩阵
A = np.array([[1, 2, 3], [-1, 2, -3]])
I3 = np.array([[1, 0, 0], [0, 1, 0], [0, 0, 1]])
I2 = np.array([[1, 0], [0, 1]])
print('A =')
print(A)
print('I3 =')
print(I3)
print('I2 =')
print(I2)

# 标准矩阵乘法
C = np.dot(A, I3)
print('(A)(I3) =')
print(C)
D = np.dot(I2, A)
print('(I2)(A) =')
print(D)
# print('(A)(I2) =')
# print(np.dot(A, I2))
# --------------------------------------------------
```

```python
import numpy as np

# 创建矩阵
A = np.array([[1, 2, 3], [-1, 2, -3], [0, 2, 5]])
print('A =')
print(A)

# 求 A 的逆矩阵
A_inv = np.linalg.inv(A)
print('A 的逆矩阵 =')
print(A_inv)

# 验证逆矩阵
print('AA_inv = ')
print(np.dot(A, A_inv))
print('A_invA = ')
print(np.dot(A_inv, A))
# --------------------------------------------------
```

```python
# 对矩阵中的数字进行四舍五入
# 验证逆矩阵
print('AA_inv = ')
AA_inv = np.dot(A, A_inv)
# 打印时将条目四舍五入到 3 位小数
print(AA_inv.round(3))
print('A_invA = ')
A_invA = np.dot(A_inv, A)
print(A_invA.round(3))
# ==================================================
```

```python
# 线性方程组
# 行变换
import numpy as np
# np.set_printoptions(precision=3, suppress=1, floatmode='fixed')

# 创建矩阵
A = np.array([[1, 1, 1, 6], [2, -3, 1, -1], [1, 2, -3, -4]])
print('A =')
print(A)

# 执行行变换以达到目标矩阵
# -2R1+R2-->R2
print('-2R1+R2-->R2')
A[1, :] = -2 * A[0, :] + A[1, :]
print('A =')
print(A)

# -R1+R3-->R3
print('-R1+R3-->R3')
A[2, :] = -1 * A[0, :] + A[2, :]
print('A =')
print(A)

print('(-1/5)R2-->R2')
A[1, :] = (-1 / 5.0) * A[1, :]
print('A =')
print(A)

print('-1R2+R1-->R1')
print('-1R2+R3-->R3')
A[0, :] = -1 * A[1, :] + A[0, :]
A[2, :] = -1 * A[1, :] + A[2, :]
print('A =')
print(A)

print('(-1/4)R3-->R3')
A[2, :] = (-1 / 4.0) * A[2, :]
print('A =')
print(A)

print('-1R3+R1-->R1')
A[0, :] = -1 * A[2, :] + A[0, :]
print('A =')
print(A)
# --------------------------------------------------
```

```python
# 使用逆矩阵求解方程组
import numpy as np

# 创建系数矩阵
A = np.array([[1, 1, 1], [2, -3, 1], [1, 2, -3]])

# 创建右侧列向量
B = np.array([[6], [-1], [-4]])
print('A =')
print(A)
print('B =')
print(B)

# 获取 A 的逆矩阵
```

## A.4 第5章代码

```python
# 二分法背景
import numpy as np

def f(x):
    y = x**4/10 -2*x**2 + -x-3*np.sin(x) + 5
    return(y)

a = 0
b = 2
print('f({:.4f}) = {:.4f}'.format(a,f(a)))
print('f({:.4f}) = {:.4f}'.format(b,f(b)))
x = (a+b)/2.0
print('f({:.4f}) = {:.4f}'.format(x,f(x)))
# --------------------------------------------------
```

```python
# 在二分法算法中使用while语句
import numpy as np

def f(x):
    y = x**4/10 -2*x**2 + -x-3*np.sin(x) + 5
    return(y)

tol = 0.0001
a = 0
b = 2
#我们将在while循环开始前进行第一次迭代，以便
#有一个值可以与容差进行比较
x = (a+b)/2
while np.abs(f(x))>tol:
    print('a={:.5f}  f(a)={:.5f},   b={:.5f}  f(b)={:.5f},   \n          x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
    #现在决定是用x替换a还是b
    if f(a)*f(x) < 0:
        #根在a和x之间，所以替换b
        b = x
    elif f(b)*f(x)<0:
        #根在b和x之间，所以替换a
        a = x
    else:
        #在这种情况下，f(x)必须为0，我们已经找到了根
        #所以我们将知道根的值是x，并且可以结束循环
        break
    #重新计算近似值
    x = (a+b)/2
print('final x =',x)
print('final f(x) =',f(x))
# ---------------------------------------------------------------

# 将二分法封装为函数
def bisect(f,a,b,tol):
    #我们将在while循环开始前进行第一次迭代，以便
    #有一个值可以与容差进行比较
    x = (a+b)/2
    while np.abs(f(x))>tol:
        print('a={:.5f}  f(a)={:.5f},   b={:.5f}  f(b)={:.5f},   \n              x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
        #现在决定是用x替换a还是b
        if f(a)*f(x) < 0:
            #根在a和x之间，所以替换b
            b = x
        elif f(b)*f(x)<0:
            #根在b和x之间，所以替换a
            a = x
        else:
            #在这种情况下，f(x)必须为0，我们已经找到了根
            #所以我们将知道根的值是x，并且可以结束循环
            break
        #重新计算近似值
        x = (a+b)/2
    return x
# --------------------------------------------------
```

```python
# 使用二分法函数
def shifted_exp(x):
    y = np.exp(x) - 3
    return y

tol = 0.0001
a = 1
b = 2
x = bisect(shifted_exp,a,b,tol)
print('final x =',x)
print('final f(x) =',shifted_exp(x))
# ==================================================
```

```python
# 使用for循环求和
import numpy as np
n = 5
t = np.arange(1,n+1,1)
print(t)
S = 0
for k in t:
    S = S+1.0/k
print('S =',S)
# --------------------------------------------------
```

```python
# 欧拉方法
import numpy as np
import matplotlib.pyplot as plt

#求解 dy/dt = (y-t)/2
#其中当 t=0 时，y=1

def rhs(t,y):
    m = (y-t)/2
    return m

#初始t值
a = 0
#最终t值
b = 5
#区间数量
n = 10
#时间步长
dt = (b-a)/n

#创建t值向量
t = np.arange(a,b+dt,dt)
#为y值创建存储空间
y = np.zeros(n+1)
#创建索引列表
i = np.arange(1,n+1,1)
#我们知道y的初始值为1
y[0] = 1
for k in i:
    #计算欧拉近似值
    #使用右侧函数获取切线的斜率
    m = rhs(t[k-1],y[k-1])
    #获取下一个近似值
    y[k] = m*dt+y[k-1]
#绘制解的图像
plt.plot(t,y)
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.ylabel('y')
plt.grid()
plt.show()
# --------------------------------------------------
```

```python
# 用于方程组的欧拉方法
import numpy as np
import matplotlib.pyplot as plt

def rhs(t,yvec):
    dy = np.zeros(2)
    dy[0] = yvec[1]**2-yvec[0]
    dy[1] = (yvec[1]-yvec[0])/2
    return dy

#初始t值
a = 0
#最终t值
b = 20
#区间数量
n = 500
#时间步长
dt = (b-a)/n

#创建t值向量
t = np.arange(a,b+dt,dt)
#为y值创建存储空间
y = np.zeros((n+1,2))
#创建索引列表
i = np.arange(1,n+1,1)
y[0,0] = 1.5
y[0,1] = 1
for k in i:
    #计算欧拉近似值
    #使用右侧函数获取切线的斜率
    dy = rhs(t[k-1],y[k-1,:])
    #获取下一个近似值
    y[k,:] = dy*dt+y[k-1,:]
#绘制近似解的图像
plt.plot(t,y[:,0])
plt.plot(t,y[:,1])
#绘制真实解的图像
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.grid()
plt.legend(['x(t)','y(t)'])
plt.show()
# --------------------------------------------------
```

```python
# 相图
plt.figure()
plt.plot(y[:,0],y[:,1])
head = 1
tail = 0
w = 55
dx = y[head,0]-y[tail,0]
dy = y[head,1]-y[tail,1]
plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
numarrows = int((n-head)/w)
for i in range(4):
    head = head + w
    tail = tail + w
    dx = y[head,0]-y[tail,0]
    dy = y[head,1]-y[tail,1]
    plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
plt.xlabel('x(t)')
plt.ylabel('y(t)')
plt.title('相图：初始条件 = (1.5,1)')
plt.grid()
plt.show()
# --------------------------------------------------
```

```python
# 用于二阶方程的欧拉方法
import numpy as np
import matplotlib.pyplot as plt

def rhs(t,yvec):
    mu = 1
    dy = np.zeros(2)
    dy[0] = mu*(1-yvec[1]**2)*yvec[0]-yvec[1]
    dy[1] = yvec[0]
    return dy

#初始t值
a = 0
#最终t值
b = 20
#区间数量
n = 500
#时间步长
dt = (b-a)/n

#创建t值向量
t = np.arange(a,b+dt,dt)
#为y值创建存储空间
y = np.zeros((n+1,2))
#创建索引列表
i = np.arange(1,n+1,1)
y[0,0] = 1
y[0,1] = 1
for k in i:
    #计算欧拉近似值
    #使用右侧函数获取切线的斜率
    dy = rhs(t[k-1],y[k-1,:])
    #获取下一个近似值
    y[k,:] = dy*dt+y[k-1,:]
#绘制近似解的图像
plt.plot(t,y[:,0])
plt.plot(t,y[:,1])
#绘制真实解的图像
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.grid()
plt.legend(['x(t)','y(t)'])
plt.figure()
plt.plot(y[:,0],y[:,1])
head = 1
tail = 0
w = int(n/12)
dx = y[head,0]-y[tail,0]
dy = y[head,1]-y[tail,1]
plt.arrow(y[head,0],y[head,1],dx,dy,width=.01)
numarrows = int((n-head)/w)
for i in range(4):
    head = head + w
    tail = tail + w
    dx = y[head,0]-y[tail,0]
    dy = y[head,1]-y[tail,1]
    plt.arrow(y[head,0],y[head,1],dx,dy,width=.025)
plt.xlabel('x(t)')
plt.ylabel('y(t)')
plt.title('相图：初始条件 = (1,1)')
plt.grid()
plt.show()
# ============================================
```

```python
# 插值
import numpy as np

# x 是新的输入值，t 是x值向量
# y 是y值向量
def interp(x,t,y):
    n = len(t)
    startindex = 0
    # 找到新x值所在的索引区间
    while t[startindex]<=x:
        startindex = startindex + 1
    startindex = startindex - 1
    endindex = startindex +1
    # 用于插值的斜率
    m = (y[endindex]-y[startindex])/(t[endindex]-t[startindex])
    # 使用点斜式计算近似值
    y_of_x = m*(x-t[startindex])+y[startindex]
    return y_of_x

t = np.array([0.000, 0.040, 0.080, 0.120, 0.160,
              0.200, 0.240, 0.280, 0.320, 0.360])
y = np.array([1.000, 1.040, 1.078, 1.115, 1.150,
              1.182, 1.212, 1.240, 1.266, 1.289])

#近似计算 y(0.0732)
x = 0.0732
yinterp = interp(x,t,y)
print('y({}) = {:.5f}'.format(x,yinterp))
```

## A.5 第6章代码

```python
# 文件处理
climate_file = open('brazilclimate.csv','r')
count = len(climate_file.readlines())
print('文件中的行数为',count)
climate_file.close()
# --------------------------------------------------

# 分割字符串和清理数据
```

## 230 — 一段Python代码

```python
climate_file = open('smallclimate.csv','r')
# 我们知道这个文件的第一行包含列标题
record = climate_file.readline()
# 设置一个计数器来记录当前行号
count = 1
# 设置一个计数器来统计非零值的数量
num_non0 = 0
# 读取第二行（这是包含实际数据的第一行）
record = climate_file.readline()
# 逐行读取，直到遇到空行，然后认为处理完毕
while record != "":
    record = climate_file.readline() # 移动到循环底部
    # 将记录按逗号分割成独立的列
    record_vector = record.split(',')
    # prcp是第15列。在Python中，索引为14
    # 从字符串转换为数值
    if record_vector[14] == '':
        prcp = 0
    else:
        prcp = float(record_vector[14])
        if prcp != 0.0:
            num_non0 = num_non0 + 1
            print('prcp = {:.4f} in record #{}.'.format(prcp,count))
    count = count + 1
    record = climate_file.readline()
print('The number of nonzero values is {}.'.format(num_non0))
print('There were {} records processed.'.format(count))
climate_file.close()
```

```python
# ---------------------------------------------------------
# 数据清洗
# 打开气候文件用于读取
climate_file = open('brazilclimate.csv','r')
# 打开新的（输出）文件用于写入。如果文件不存在，
# 则创建它。
temperature_file = open('tempstudy.csv','w')
# 将标题行写入输出文件。\n是换行符
headerline = 'ID,lat,long,year,month,day,hour,precip,temp\n'
temperature_file.write(headerline)
# 我们知道输入文件的第一行包含列标题
record = climate_file.readline()
# 设置一个计数器来记录当前处理到输入文件的哪一行
count = 1
# 设置计数器来统计被修正的记录数和
# 被丢弃的记录数
corrected_recs = 0
discarded_recs = 0
# 获取第一个非标题行（这是包含实际数据的第一行）
record = climate_file.readline()
# 逐行读取，直到遇到空行，然后认为处理完毕
while record != "":
    # 初始化一个变量（丢弃标志）来指示
    # 该记录是否应被丢弃
    # 0 = 保留记录（写入新文件），
    # -1 = 丢弃记录（不写入新文件）
    # 被丢弃的记录不会从原始文件中删除
    # 将标志初始化为“保留”
    discardflag = 0
    # 这只是让我知道程序正在处理文件
    # 通过每处理一百万条记录就打印一次到屏幕
    if count%1000000 == 0:
        print(count)
    # 将输入记录按逗号分割成独立的列
    record_vector = record.split(',')
    # 检查站点ID、年份、月份、温度是否有空值，\允许我们
    # 为了可读性将代码行延续到下一行
    if record_vector[0] == '' or record_vector[10] == '' \
            or record_vector[11] == '' or record_vector[21] == '':
        # 如果其中任何一个为空，则设置丢弃标志并递增
        # 被丢弃的记录计数器
        discardflag = -1
        discarded_recs = discarded_recs + 1
    # 查看是否有任何空的纬度/经度值但有站点ID
    if record_vector[3] == '' or record_vector[3]=='':
        if record_vector[0] != '':
            print('need to look up station id')
        else:
            # 如果纬度、经度和ID都为空，则丢弃该记录
            discardflag = -1
    # 现在将空的降水值替换为0。只需要在新文件中
    # 执行此操作
    if record_vector[14] == '':
        record_vector[14] = '0'
    # 递增已修正记录计数器
    corrected_recs = corrected_recs + 1
    # 构建记录并写入输出文件
    if discardflag == 0:
        # temp_record保存要写入的记录
        # +号只是连接字符串。\是行
        # 续行符
        # 我们正在构建一个包含所有所需字段的字符串，
        # 字段之间用逗号分隔
        temp_record = record_vector[0]+','+record_vector[3]+',' \
            +record_vector[4]+','+record_vector[10]+','+record_vector[11]+',' \
            +record_vector[12]+','+record_vector[13]+','+record_vector[14]+',' \
            +record_vector[21]+'\n'
        # 写入输出文件
        temperature_file.write(temp_record)
    # 读取输入的下一行
    record = climate_file.readline()
    count = count+1
# 返回循环顶部
# 循环完成
# 关闭文件
climate_file.close()
temperature_file.close()
# 打印计数
print('Number of discarded records:',discarded_recs)
print('Number of corrected records:',corrected_recs)
# --------------------------------------------------

# 计算类别的平均值
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')

# 打开温度研究文件用于读取
temperature_file = open('tempstudy.csv','r')
# 我们知道这个文件的第一行包含列标题
record = temperature_file.readline()
# 设置一个矩阵来保存我们需要的数据
# 我们需要每个月一行，列包括
# 总降水量、总温度和观测次数
tempsummary = np.zeros((12,3))
# 逐行读取，直到遇到空行，然后认为处理完毕
temprec = temperature_file.readline()
count = 0
while temprec != '':
    if count%1000000 == 0:
        print(count)
    # 将记录分割成字段
    tempvec = temprec.split(',')
    # 获取此观测的月份、降水量和温度
    mth = int(tempvec[4])
    precip = float(tempvec[7])
    temp = float(tempvec[8])
    tempsummary[mth-1,0] = tempsummary[mth-1,0] + precip
    tempsummary[mth-1,1] = tempsummary[mth-1,1] + temp
    tempsummary[mth-1,2] = tempsummary[mth-1,2] + 1
    temprec = temperature_file.readline()
    count = count + 1
temperature_file.close()
tempsummary[:,0] = tempsummary[:,0]/tempsummary[:,2]
tempsummary[:,1] = tempsummary[:,1]/tempsummary[:,2]
print(tempsummary)
# 绘制结果图
m = np.arange(1,13,1)
plt.plot(m,tempsummary[:,0])
plt.xlabel('month')
plt.ylabel('precip')
plt.grid()
plt.show()
# 将信息写入文件
tempsum_file = open('tempsumm.csv','w')
for i in range(12):
    summrec = str(tempsummary[i,0])+','+str(tempsummary[i,1])+',' \
              +str(tempsummary[i,2])+'\n'
    tempsum_file.write(summrec)
tempsum_file.close()
# --------------------------------------------------

# 使用汇总文件生成图表
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
tempsumm_file = open('tempsumm.csv','r')
# 设置一个矩阵来保存我们需要的数据
# 我们需要每个月一行，列包括
# 总降水量、总温度和观测次数
tempsummary = np.zeros((12,3))
# 读取每一行并填充矩阵
for i in range(12):
    summrec = tempsumm_file.readline()
    summvec = summrec.split(',')
    for j in range(3):
        tempsummary[i,j] = summvec[j]
m = np.arange(1,13,1) # 月份值列表
plt.plot(m,tempsummary[:,0])
plt.xlabel('month')
plt.ylabel('precip')
plt.grid()
plt.show()
# --------------------------------------------------

# 计算五数概括
# 使用genfromtxt读取文件
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
tempvals = np.genfromtxt('tempstudy.csv',dtype=float,delimiter=',', \
                        usecols=(8), skip_header=True)
print('The number of values in tempvals is {}.'.format(len(tempvals)))
M = np.median(tempvals)
Q1 = np.quantile(tempvals, .25)
Q3 = np.quantile(tempvals, .75)
min = np.min(tempvals)
max = np.max(tempvals)
R = max - min
IQR = Q3-Q1
print('Minimum = {:.2f}'.format(min))
print('Q1      = {:.2f}'.format(Q1))
print('Median  = {:.2f}'.format(M))
print('Q3      = {:.2f}'.format(Q3))
print('Maximum = {:.2f}'.format(max))
print('Range   = {:.2f}'.format(R))
print('IQR     = {:.2f}'.format(IQR))
# 计算均值和标准差
xbar = np.mean(tempvals)
print('Mean    = {:.2f}'.format(xbar))
sd = np.std(tempvals,ddof=1)
```

## 234 — 一段 Python 代码

```python
print('Std.Dev.= {:.2f}'.format(sd))
# 创建直方图
plt.hist(tempvals, density=1, edgecolor="black")
plt.xlabel('Temperature')
plt.ylabel('Relative Frequency')
plt.show()
```

```python
# ==============================================
```

```python
# 计算黎曼和
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
# 定义函数
def stdnorm(x):
    y = 1 / np.sqrt(2 * np.pi) * np.exp(-x ** 2 / 2)
    return y
```

```python
# 获取矩形的数量
n = int(input('Enter the number of rectangles: '))
# 积分上下限
a = -2.3
b = 1.2
```

```python
# 确定 Delta x
dx = (b-a)/n
# 创建 x 值的划分
x = np.arange(a, b+dx, dx)
```

```python
# 获取 y 值（矩形的高度）
y = stdnorm(x)
```

```python
# 计算每个矩形的面积
A = y[1:]*dx
# 求和面积
R = np.sum(A)
print('Riemann Sum is:', R)
# ------------------------------------------------
```

```python
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
```

```python
# 使用梯形法则近似计算 f(x) 从 a 到 b 的积分
# 我们将该函数称为 traprule（梯形法则）
def traprule(f, a, b, n):
    dx = (b-a)/n
    x = np.arange(a, b+dx, dx)
    y = f(x)
    # 获取括号内的项
    # 将除第一个和最后一个 y 值外的所有值乘以 2
    y[1:n] = 2*y[1:n]
    # 现在将所有项乘以 (delta x)/2
    y = (dx/2)*y
    # 求和面积
    T = np.sum(y)
    # 返回值（T 是积分的近似值）
    return T
```

```python
# 使用 50 个子区间，从 -2.3 到 1.2 积分标准正态密度函数。
IntegralVal = traprule(stdnorm, -2.3, 1.2, 50)
print('The approximate value of the integral is', IntegralVal)
```

```python
# ==============================================================================
```

```python
# 已知 sigma 的置信区间
import scipy.stats as stats
import numpy as np
c = stats.norm.ppf(q=0.025, loc=0, scale=1.0)
d = stats.norm.ppf(q=0.975, loc=0, scale=1.0)
print('c =', c)
print('d =', d)
xbar = 67.2
sig = 1.75
a = xbar - d*sig/np.sqrt(100)
b = xbar - c*sig/np.sqrt(100)
print('a =', a)
print('b =', b)
```

```python
# -----------------------------------------------------------------------------
```

```python
# 使用 t 分布的置信区间
import numpy as np
import scipy.stats as stats
```

## 236 — 一段 Python 代码

```python
x = np.array([65.654, 67.263, 67.186, 64.808, 66.137, 67.487, 67.214, 72.155,
69.201, 68.274, 67.610, 70.088, 66.167, 68.535, 66.216, 67.382, 66.867, 68.633,
65.349, 69.423, 67.729, 67.250, 65.304, 68.566, 62.739, 65.567, 69.029, 67.769,
62.608, 64.695, 66.873, 64.753, 70.209, 65.162, 66.258, 69.359, 69.038, 68.135,
66.837, 67.007, 69.321, 67.853, 69.662, 65.779, 65.295, 66.136, 69.085, 69.504,
67.754, 65.131, 66.470, 67.661, 68.761, 65.610, 67.970, 69.646, 69.795, 64.861,
66.320, 67.531, 65.426, 66.926, 70.485, 67.880, 66.498, 68.265, 65.429, 68.368,
66.464, 67.190, 70.934, 68.399, 68.986, 68.162, 65.521, 66.383, 66.250, 63.739,
67.099, 63.716, 66.573, 62.929, 67.399, 66.959, 66.416, 68.436, 71.919, 66.320,
67.314, 66.979, 67.733, 66.684, 67.074, 67.174, 68.305, 65.056, 67.582, 67.737,
64.178, 70.572])
n = len(x)
xbar = np.mean(x)
print('xbar =', xbar)
s = np.std(x, ddof=1)
print('s =', s)
c = stats.t.ppf(0.025, n-1)
d = stats.t.ppf(0.975, n-1)
print('c=', c)
print('d=', d)
a = xbar - d*s/np.sqrt(n)
b = xbar - c*s/np.sqrt(n)
print('a =', a)
print('b =', b)
# --------------------------------------------------

# 使用 Python 内置方法的置信区间
import numpy as np
import scipy.stats as stats

x = np.array([65.654, 67.263, 67.186, 64.808, 66.137, 67.487, 67.214, 72.155,
69.201, 68.274, 67.610, 70.088, 66.167, 68.535, 66.216, 67.382, 66.867, 68.633,
65.349, 69.423, 67.729, 67.250, 65.304, 68.566, 62.739, 65.567, 69.029, 67.769,
62.608, 64.695, 66.873, 64.753, 70.209, 65.162, 66.258, 69.359, 69.038, 68.135,
66.837, 67.007, 69.321, 67.853, 69.662, 65.779, 65.295, 66.136, 69.085, 69.504,
67.754, 65.131, 66.470, 67.661, 68.761, 65.610, 67.970, 69.646, 69.795, 64.861,
66.320, 67.531, 65.426, 66.926, 70.485, 67.880, 66.498, 68.265, 65.429, 68.368,
66.464, 67.190, 70.934, 68.399, 68.986, 68.162, 65.521, 66.383, 66.250, 63.739,
67.099, 63.716, 66.573, 62.929, 67.399, 66.959, 66.416, 68.436, 71.919, 66.320,
67.314, 66.979, 67.733, 66.684, 67.074, 67.174, 68.305, 65.056, 67.582, 67.737,
64.178, 70.572])
```

```python
n = len(x)
xbar = np.mean(x)
s = np.std(x, ddof=1)
print('sample mean =', xbar)
print('sample standard deviation =', np.std(x, ddof=1))
print('standard dev of sample mean =', s/np.sqrt(n))
a, b = stats.t.interval(alpha=0.95, df=n-1, loc=xbar, scale=s/np.sqrt(n))
print('left end of interval =', a)
print('right end of interval =', b)
# ============================================
```

```python
# 假设检验
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')

x=np.array([2.46, 2.2, 2.09, 2.84, 2.82, 2.19, 2.76, 2.72, 2.98, 2.22,
2.74, 2.28, 2.47, 2.13, 2.81, 2.98, 2.01, 2.67, 2.34, 2.62])
xbar = np.mean(x)
s = np.std(x, ddof=1)
print('Sample mean of GPAs:       {:.3f}'.format(xbar))
print('Sample standard deviation: {:.3f}'.format(s))
n = len(x)  # 列表中的观测数量
# 获取 xbar 的累积分布
cdf = stats.t.cdf(xbar, df=n-1, loc=2.35, scale=s/np.sqrt(n))
print('cdf(2.516) = {:.4f}'.format(cdf))
# --------------------------------------------------
```

```python
# 使用临界值的假设检验
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
x=np.array([2.46, 2.2, 2.09, 2.84, 2.82, 2.19, 2.76, 2.72, 2.98, 2.22,
2.74, 2.28, 2.47, 2.13, 2.81, 2.98, 2.01, 2.67, 2.34, 2.62])
xbar = np.mean(x)
s = np.std(x, ddof=1)
print('Sample mean of GPAs:       {:.3f}'.format(xbar))
print('Sample standard deviation: {:.3f}'.format(s))
n = len(x)  # 列表中的观测数量
GPA_crit = stats.t.ppf(0.95, df=n-1, loc=2.35, scale=s/np.sqrt(n))
print('The critical value for GPA is {:.3f}.'.format(GPA_crit))
```

## 238 — 一段 Python 代码

```python
# ============================================================

# 比较两个均值
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
import scipy.stats as stats

A = [2.61, -4.29, -2.5, 2.34, -4.31, -4.37, 2.01, 0.16, 1.04, 3.13]
B = [0.62, -4.03, -5.32, -6.92, -0.84, -4.88, -7.83, -4.84, 2.07, -4.88]
nA = len(A)
nB = len(B)
xbarA = np.mean(A)
sdA = np.std(A, ddof=1)
xbarB = np.mean(B)
sdB = np.std(B, ddof=1)
xdiff = xbarA - xbarB
pooledVar = ((nA-1)*sdA**2+(nB-1)*sdB**2)/(nA+nB-2)
sp = np.sqrt(pooledVar)
dofp = nA+nB-2
teststat = xdiff/(sp*np.sqrt(1/nA+1/nB))
print('test statistic:', teststat)
# mu_A < mu_B（A 组减重多于 B 组）
pvalL = stats.t.cdf(teststat, dofp)
# mu_A > mu_B（A 组减重少于 B 组）
pvalG = 1-stats.t.cdf(teststat, dofp)
pval = 2*np.min([pvalL, pvalG])
print('The p value is {:.3f}.'.format(pval))
# -----------------------------------------------------------

# 使用内置方法的假设检验
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
import scipy.stats as stats

A = [2.61, -4.29, -2.5, 2.34, -4.31, -4.37, 2.01, 0.16, 1.04, 3.13]
B = [0.62, -4.03, -5.32, -6.92, -0.84, -4.88, -7.83, -4.84, 2.07, -4.88]
print(stats.ttest_ind(a=A, b=B, equal_var=True))
# -----------------------------------------------------------

# 配对 t 检验
import numpy as np
np.set_printoptions(precision=3, suppress=1, floatmode='maxprec')
```

```python
import scipy.stats as stats

A = [152.61, 145.71, 147.5, 152.34, 145.69,
     145.63, 152.01, 150.16, 151.04, 153.13]
B = [149.62, 144.97, 143.68, 142.08, 148.16,
     144.12, 141.17, 144.16, 151.07, 144.12]
xbarA = np.mean(A)
print('Pre-diet sample mean: {:.4f}'.format(xbarA))
xbarB = np.mean(B)
print('Post-diet sample mean: {:.4f}'.format(xbarB))
t, p = stats.ttest_rel(a=A, b=B)
print('t-stat = {:.4f}, p-value = {:.4f}'.format(t, p))
print('')
print('Assuming Ha: mu1 != mu2')
print('p value = {:.4f}'.format(p))
print('')
diffofmeans = xbarA - xbarB
if diffofmeans>0:
    print('Assuming Ha: mu1 > mu2')
    print('p value = {:.4f}'.format(0.5*p))
else:
    print('Assuming Ha: mu1 < mu2')
    print('p value = {:.4f}'.format(0.5*p))
# ============================================================

# 比较两个以上的均值，单因素方差分析
import numpy as np

# 从文件加载数据
studydata = np.genfromtxt('studydata.csv', delimiter=',', skip_header=1)

# 确定数据中的行数和列数
# 每列是一个组
# 此代码假设每个组中的观测数量相同
m, n = np.shape(studydata)

# 计算每个组的样本方差 s^2
vars = np.zeros(n)
for i in range(n):
    vars[i] = np.var(studydata[:, i], ddof=1)
```

## A.6 第7章代码

```python
# 线性回归
import numpy as np
import matplotlib.pyplot as plt

# 打开数据文件
pov_file = open('poverty.txt','r')
# 查看文件中有多少行
count = len(pov_file.readlines())
pov_file.close()
# 由于第一行包含标题，实际数据行数少一行
count = count-1

# 为数据设置一些存储空间
x = np.zeros((count,1))
y = np.zeros((count,1))
# 现在我们将重新打开文件并逐行读取
# 此文件的第一行是标题
pov_file = open('poverty.txt','r')
headers = pov_file.readline()
# 我打印了标题，以防我想参考它们
print(headers)
# 现在读取文件的其余部分并存储x和y值
for i in range(count):
    # 获取下一行并存储在l中
    l = pov_file.readline()
    # 将行拆分为单独的字段（假设以空格分隔）
    fields = l.split()
    # 第二个字段（索引为1）是贫困百分比。
    # 这是我们的x值
    x[i] = float(fields[1])
    # 第三个字段包含我们想要的出生率。将它们存储在y中
    y[i] = float(fields[2])
# 关闭文件
pov_file.close()

# 我们的变量是m和b。我们需要系数矩阵
A = np.zeros((2,2))
# 系数矩阵的第一行
A[0,0] = np.sum(x*x)
A[0,1] = np.sum(x)
# 系数矩阵的第二行
A[1,0] = np.sum(x)
# 1的总和等于求和中的项数
A[1,1] = len(x)
# 现在我们需要右侧向量
B = np.zeros(2)
B[0] = np.sum(x*y)
B[1] = np.sum(y)
print('A=',A)
print('B=',B)
# 现在求解方程组 X = [m b]
X = np.linalg.solve(A,B)
print('X=',X)
# 绘制回归线
m = X[0]
b = X[1]
yhat = m*x+b
plt.plot(x,y,'.')
plt.plot(x,yhat)
plt.legend(['data','regression line'])
plt.show()
# 计算相关系数
SSR = np.sum((yhat-ybar)*(yhat-ybar))
SST = np.sum((y-ybar)*(y-ybar))
print('SSR=',SSR)
print('SST=',SST)
R2 = SSR/SST
print('R squared=',R2)
print('r=',np.sqrt(R2))
# --------------------------------------------------
```

```python
# 多元回归
import numpy as np

# 打开数据文件
pov_file = open('poverty.txt','r')
# 查看文件中有多少行
count = len(pov_file.readlines())
pov_file.close()
# 由于第一行包含标题，实际数据行数少一行
count = count-1

# 为数据设置一些存储空间
A = np.ones((count,3))
y = np.zeros((count,1))
# 现在我们将重新打开文件并逐行读取
# 此文件的第一行是标题
pov_file = open('poverty.txt','r')
headers = pov_file.readline()
# 我打印了标题，以防我想参考它们
print(headers)
# 现在读取文件的其余部分
for i in range(count):
    # 获取下一行
    l = pov_file.readline()
    # 将行拆分为单独的字段
    fields = l.split()
    # 第二个字段是贫困百分比
    A[i,1] = float(fields[1])
    # 第五个字段是犯罪率
    A[i,2] = float(fields[4])
    # 第三个字段包含我们想要的出生率。将它们存储在y中
    y[i] = float(fields[2])
# 关闭文件
pov_file.close()
# 两边同时乘以A的转置
A_trans = A.transpose()
C = np.dot(A_trans,A)
# 右侧向量
RHS = np.dot(A_trans, y)

# 现在求解方程组
X = np.linalg.solve(C,RHS)
print('X=',X)
print('yhat = {:.4f} + {:.4f}(poverty) + {:.4f}(crime)'.format(X[0,0],X[1,0],X[2,0]))

ybar = np.average(y)

yhat = np.dot(A,X)

SSR = np.sum((yhat[:,0]-ybar)*(yhat[:,0]-ybar))
SST = np.sum((y-ybar)*(y-ybar))
print('SSR=',SSR)
print('SST=',SST)
R2 = SSR/SST
print('R squared=',R2)
print('r=',np.sqrt(R2))
# 计算决定系数
ybar = np.average(y)
yhat = np.dot(A,X)
SSR = np.sum((yhat[:,0]-ybar)*(yhat[:,0]-ybar))
SST = np.sum((y-ybar)*(y-ybar))
print('SSR =',SSR)
print('SST =',SST)
R2 = SSR/SST
print('R squared =',R2)
# --------------------------------------------------
```

```python
# 使用内置方法的多元回归
import numpy as np
from sklearn.linear_model import LinearRegression

# 将贫困百分比加载到A的第1列，犯罪率加载到第2列
# 我们不需要一列1，因为该方法会为我们处理
A = np.genfromtxt('poverty.txt',dtype=float,usecols=(1,4), skip_header=True)
# 将出生率加载到Y中
Y = np.genfromtxt('poverty.txt',dtype=float,usecols=(2), skip_header=True)

# 现在数据矩阵A和实际y值Y已完整
# 拟合回归线并存储它。
# 我们将其存储在一个名为birthmodel的LinearRegression类型变量中
birthmodel = LinearRegression()
# 找到回归线的参数
birthmodel.fit(A, Y)
# 获取决定系数（R平方）
R2 = birthmodel.score(A, Y)
print('R squared =',R2)
# LinearRegression类型的变量有名为
# coef_ 和 intercept_ 的组件，用于存储模型的系数和截距。
coeff = birthmodel.coef_
intercept = birthmodel.intercept_
#coeff = np.append(coeff,reg.intercept_)
#print(coeff)
print('yhat = ({:.4f})poverty + ({:.4f})crime + {:.4f}'.format(coeff[0],coeff[1],intercept))
# ==================================================
```

```python
# 逻辑回归
import numpy as np
import matplotlib.pyplot as plt

# 加载逻辑回归所需的工具
from sklearn.linear_model import LogisticRegression
from sklearn import metrics

# 为身高值创建空间。这必须是一个矩阵，即使只有一个变量。
x = np.zeros((50,1))
x[:,0] = np.array([78.29, 82.28, 81.36, 80.27, 76.48, 78.33, 82.05, 80.71,
    76.02, 79.44, 70.87, 75.32, 79.46, 74.52,  77.80, 74.90, 78.97, 81.12,
    83.04, 78.59,  75.73, 77.59, 75.69,  78.72, 76.32,74.22, 71.20, 73.85,
    74.20, 74.35, 68.99, 69.45, 70.77, 76.87, 73.29, 70.61, 75.85, 73.80,
    71.01, 72.65, 76.80, 74.39,  67.63, 70.95,  69.17, 69.94, 71.79, 72.04,
    70.69, 68.40])

# 为状态值创建存储空间
# 这将所有值初始化为1
y = np.ones(50)
# 数据中的后25个值不是篮球运动员
# 因此状态值应替换为0
y[25:50] = np.zeros(25)

# 建立一个回归对象
BasketballRegr = LogisticRegression()

# 执行回归以拟合模型
BasketballRegr.fit(x, y)

# 找到正确分类的百分比
score = BasketballRegr.score(x, y)
print('Percentage of correct predictions:',score*100)

# 计算预测值
yhat = BasketballRegr.predict(x)

# 打印混淆矩阵
print('Confusion Matrix')
cm = metrics.confusion_matrix(y, yhat)
print(cm)
# 获取模型的参数
coeff = BasketballRegr.coef_
c_1 = coeff[0]
c_0 = BasketballRegr.intercept_
print('c_0 = ',c_0)
print('c_1 = ',c_1)
# ============================================
```

```python
# 使用imshow
import numpy as np
import matplotlib.pyplot as plt
# 绘制一个示例图像
D = np.matrix([[ 0., 0., 0., 2., 13., 0., 0., 0.],
 [ 0., 0., 0., 8., 15., 0., 0., 0.],
 [ 0., 0., 5., 16., 5., 2., 0., 0.],
 [ 0., 0., 15., 12., 1., 16., 4., 0.],
 [ 0., 4., 16., 2., 9., 16., 8., 0.],
 [ 0., 0., 10., 14., 16., 16., 4., 0.],
 [ 0., 0., 0., 0., 13., 8., 0., 0.],
 [ 0., 0., 0., 0., 13., 6., 0., 0.]])

plt.imshow(D,cmap = plt.cm.gray)
plt.show()
# --------------------------------------------------
```

```python
# 数字识别逻辑回归
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_digits
from sklearn.linear_model import LogisticRegression
from sklearn import preprocessing
from sklearn import metrics

# 获取所有图像的数据
digits = load_digits()

# 缩放数据以帮助数值计算
data_scaled = preprocessing.scale(digits.data)

# 打印以显示有1797张图像（8x8图像，维度为64）
print('Image Data Shape' , digits.data.shape)
# 打印以显示有1797个标签（0-9的整数）
print('Label Data Shape', digits.target.shape)

x_train, x_test, y_train, y_test = train_test_split(data_scaled,
                                                    digits.target, test_size=0.25, random_state=0)

# 所有未指定的参数都设置为默认值
logisticRegr = LogisticRegression(max_iter=100)
```

## 248 — 一段 Python 代码

```python
#logisticRegr = LogisticRegression()

#进行逻辑回归
logisticRegr.fit(x_train, y_train)
# 使用 score 方法获取模型准确率
score = logisticRegr.score(x_test, y_test)
print('Percent correct =',score)
predictions = logisticRegr.predict(x_test)
print('Number of predictions =',len(predictions))
cm = metrics.confusion_matrix(y_test, predictions)
print(cm)
# ============================================================
```

```python
# 神经网络
print('importing packages')
import numpy as np
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn import metrics
from sklearn.neural_network import MLPClassifier
print('packages imported')
print('reading data')
winedata = np.genfromtxt('wine.csv', delimiter=',')
m,n = winedata.shape
print('winedata dimensions:',m,n)
x = winedata[:,1:]
y = winedata[:,0]
x_train, x_test, y_train, y_test = \
    train_test_split(x, y, test_size=0.25,random_state=0)

print('x_train.shape',x_train.shape)
print('y_train.shape',y_train.shape)
print('x_test.shape',x_test.shape)
print('y_test.shape',y_test.shape)
# 缩放数据
scaler = StandardScaler()
# 仅对训练数据进行拟合
scaler.fit(x_train)
# 现在将变换应用于数据：
x_train = scaler.transform(x_train)
x_test = scaler.transform(x_test)
```

```python
# 拟合网络
print('fit to neural net')
winenetwork = MLPClassifier(hidden_layer_sizes=(10),max_iter=1000)
winenetwork.fit(x_train,y_train)
# 预测并评分
predictions = winenetwork.predict(x_test)
proport_correct = winenetwork.score(x_test, y_test)
print('proportion of correct predictions',proport_correct)
# 获取混淆矩阵
cm = metrics.confusion_matrix(y_test, predictions)
print('Confusion Matrix:')
print(cm)
# 分类报告
print(metrics.classification_report(y_test, predictions))
# 美化混淆矩阵
rowsums = np.sum(cm,0)
scaledcm = cm/rowsums
plt.imshow(scaledcm,cmap ='Blues',alpha=0.75)
plt.xticks(np.arange(0,3,1),['1','2','3'])
plt.yticks(np.arange(0,3,1),['1','2','3'])
for i in range(3):
    for j in range(3):
        plt.text(i-.1,j+.05,str(cm[i,j]))
plt.show()
```

# B 解答

## 第 2 章。Python 中的基本操作

1.

```python
# 1a
print('Answer to Chapter 2, Number 1a')
print((4.1**2-4**2)/0.1)

# 1b
print('Answer to Chapter 2, Number 1b')
print((3+2)**3*(5-1)**4)
```

### 输出

Answer to Chapter 2, Number 1a
8.099999999999987
Answer to Chapter 2, Number 1b
32000

2.

```python
# 2
print('Answer to Chapter 2, Number 2')
print('The radius is {:.2f} and the volume is {:.3f}.'.format(4.23, 4/3*3.14*4.23**3))
```

### 输出

Answer to Chapter 2, Number 2
The radius is 4.23 and the volume is 316.876.

## 第 3 章。函数

1.

```python
# 1.

#打印三角函数值表
import numpy
print("angle |{:>5} |{:>5} |{:>5} |{:>5} |{:>5} |{:>5}\n |{:>5} |{:>5} |{:>5} |".format(
    '0','π/6','π/4','π/3',
    'π/2','2π/3','3π/4','5π/6','π'))
print('------------------------------------------------------------')
print("cos(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.3f}|{:.3f}|\n{:.3f}|{:.3f}".format(numpy.cos(0),numpy.cos(numpy.pi/6),
    numpy.cos(numpy.pi/4),numpy.cos(numpy.pi/3),
    numpy.cos(numpy.pi/2),numpy.cos(2*numpy.pi/3),
    numpy.cos(3*numpy.pi/4),numpy.cos(5*numpy.pi/6),
    numpy.cos(numpy.pi)))
print("sin(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|{:.4f}|\n|{:.4f}|{:.4f}|{:.4f}".format(numpy.sin(0),
    numpy.sin(numpy.pi/6),numpy.sin(numpy.pi/4),
    numpy.sin(numpy.pi/3),numpy.sin(numpy.pi/2),
    numpy.sin(2*numpy.pi/3),numpy.sin(3*numpy.pi/4),
    numpy.sin(5*numpy.pi/6), numpy.sin(numpy.pi)))
print("tan(x)|{:.4f}|{:.4f}|{:.4f}|{:.4f}|undef |{:.3f}|\n|{:.3f}|{:.3f}|{:.3f}".format(numpy.tan(0),
    numpy.tan(numpy.pi/6),numpy.tan(numpy.pi/4),
    numpy.tan(numpy.pi/3),
    numpy.tan(2*numpy.pi/3),numpy.tan(3*numpy.pi/4),
    numpy.tan(5*numpy.pi/6), numpy.tan(numpy.pi)))
```

### 输出

```
angle |     0 |   π/6 |   π/4 |   π/3 |   π/2 |  2π/3 | 3π/4 | 5π/6 |     π |
-----------------------------------------------------------------------------------
cos(x)|1.0000|0.8660|0.7071|0.5000|0.0000|-0.500|-0.707|-0.866|-1.000|
sin(x)|0.0000|0.5000|0.7071|0.8660|1.0000|0.8660|0.7071|0.2468|0.0000|
tan(x)|0.0000|0.5774|1.0000|1.7321|undef |-1.732|-1.000|-0.577|-0.000|

Process finished with exit code 0
```

2.

```python
# 2.

import numpy
width = 2
length = numpy.sqrt(5)
area = width*length
print('The area of a box with width {:.2f} and length {:.2f}\n    is {:.2f}.'.format(width, length, area))
```

### 输出

The area of a box with width 2.00 and length 2.24 is 4.47.

Process finished with exit code 0

3.

```python
# 3.

firstname = 'Albert'
lastname = 'Einstein'
fullname = lastname+', '+firstname
print('firstname:',firstname)
print('lastname:',lastname)
print('fullname:',fullname)
```

### 输出

firstname: Albert
lastname: Einstein
fullname: Einstein, Albert

Process finished with exit code 0

4.

```python
# 4.

basetext = 'Force is equal to the product of mass and acceleration.'
m = basetext.find('mass')
print(m)
print(basetext[m:m+4])
n = basetext.find('product')
print(basetext[n:])
```

### 输出

33
mass
product of mass and acceleration.

Process finished with exit code 0

5.

```python
# 5. a-c

def height(t):
    y = -16*t**2+3*t +100
    return y

y2 = height(2)
print('The value of height at t=2 is {:.3f}.'.format(y2))
```

### 输出

The value of height at t=2 is 42.000.

Process finished with exit code 0

6.

```python
# 6.

def bmi(height,weight):
    # 身高单位为米，体重单位为公斤
    b = weight/height**2
    return b

h = 1.7
w = 68
b = bmi(h,w)
print('A person who is {:.1f} m tall and weighs {} kg has a bmi\nof {:.2f}.'.format(h,w,b))
```

### 输出

A person who is 1.7 m tall and weighs 68 kg has a bmi of 23.53.

Process finished with exit code 0

7.

```python
# 7.

def bmi(height,weight):
    # 身高单位为米，体重单位为公斤
    b = weight/height**2
    return b

h = input('Enter height in inches: ')
w = input('Enter weight in pounds: ')
#转换为数字
h = float(h)
w = float(w)
#转换身高和体重
h_m = h*.0254
w_p = w*.4536
b = bmi(h_m,w_p)
print('{} inches is {:.2f} meters'.format(h,h_m))
print('{} pounds is {:.2f} kg'.format(w,w_p))

print('A person who is {:.1f} m tall and weighs {} kg has a bmi\nof {:.2f}.'.format(h_m,w_p,b))
```

### 输出

Enter height in inches: 67
Enter weight in pounds: 150
67.0 inches is 1.70 meters
150.0 pounds is 68.04 kg
A person who is 1.7 m tall and weighs 68.04 kg has a bmi of 23.49.

Process finished with exit code 0

8.

```python
# 8.

import numpy
def area(r):
    a = numpy.pi*r**2
    return a

r = input('Enter the radius: ')
r = float(r)
a = area(r)
print('The area of the circle with radius {} is {:.4f}'.format(r,a))
```

### 输出

Enter the radius: 4
The area of the circle with radius 4.0 is 50.2655

Process finished with exit code 0

9.

```python
# 9.

import numpy as np
import matplotlib.pyplot as plt
x = np.arange(0,2*np.pi+.1,np.pi/4)
y = np.cos(x)
plt.plot(x,y,'go:')
plt.grid()
plt.xlabel('x')
plt.ylabel('cos(x)')
plt.show()
```

### 输出

![](img/92e57e43727f6e464250ba24b0c885cd_265_0.png)

10.

```python
# 10.

import numpy as np
import matplotlib.pyplot as plt
x = np.arange(0,2*np.pi+.1,np.pi/4)
y = np.cos(x)
y2 = np.sin(x)
plt.plot(x,y,'go:')
plt.plot(x,y2,'k')
plt.grid()
plt.xlabel('x')
plt.legend(['cos(x)','sin(x)'])
plt.show()
```

### 输出

![](img/92e57e43727f6e464250ba24b0c885cd_266_0.png)

11.

```python
# 11.

# a.
import numpy as np
import matplotlib.pyplot as plt

def f(x):
    y = -16*x**2+10*x+100
    return y

#使用二次公式求解 -16t^2+10t+100
t1 = (-10+np.sqrt(10**2-4*(-16)*100))/(2*(-16))
t2 = (-10-np.sqrt(10**2-4*(-16)*100))/(2*(-16))
print('t1 =',t1, 'f(t1) =',f(t1))
print('t2 =',t2,'f(t2) =',f(t2))

# b.

x = np.arange(0,t2+t2/50,t2/50)
y = f(x)
plt.plot(x,y)
plt.grid()
plt.xlabel('time')
plt.ylabel('height')
```

plt.show()

# 输出

t1 = -2.2069555463432966 f(t1) = 1.4210854715202004e-14
t2 = 2.8319555463432966 f(t2) = 1.4210854715202004e-14

进程已结束，退出码为 0

![](img/92e57e43727f6e464250ba24b0c885cd_267_0.png)

## 12.

```python
import numpy as np
import matplotlib.pyplot as plt
def P(t):
    if 0<=t<3:
        y = np.exp(t)
    elif t>=0:
        y = (52.5614*t+3)/(t+5)
    else:
        print('invalid t value')
    return y
vP = np.vectorize(P)

dx = .01
x = np.arange(0,3,dx)
y = vP(x)
```

```python
plt.plot(x,y)
x = np.arange(3,20+dx,dx)
y = vP(x)
plt.plot(x,y)
plt.show()
```

b. 它看起来确实是连续的。

b. 我们需要在 $t = 3$ 处的单侧导数相等。

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_268_0.png)

## 13.

```python
import numpy as np
import matplotlib.pyplot as plt

def f(x):
    if x<-1:
        y = x**2
    elif -1<=x<=1:
        y = x
    else:
        y = np.sin(x)
    return y
vf = np.vectorize(f)
```

```python
dx = .01
x1 = np.arange(-2,-1,dx)
y1 = vf(x1)
plt.plot(x1,y1)
plt.plot(-1,1,'b.',fillstyle='none',markersize=11)
x2 = np.arange(-1,1,dx)
y2 = vf(x2)
plt.plot(x2,y2)
plt.plot(-1,-1,'b.',markersize=11)
plt.plot(1,1+dx,'b.',markersize=11)
x3 = np.arange(1+dx,3+dx,dx)
y3 = vf(x3)
plt.plot(x3,y3)
plt.plot(1,np.sin(1),'b.',fillstyle='none',markersize=11)
plt.xlabel('x')
plt.ylabel('y')
plt.grid()
plt.show()
```

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_269_0.png)

## 第4章 矩阵、向量与线性方程组

## 1.

```python
import numpy as np

A = np.array([[1,-2,3],[2,1,4],[3,-1,-2]])
B = np.array([[0,4,2],[3,-1,-3]])
C = np.array([[-2,1],[0,-1],[1,3]])
D = np.array([[1,-3,0],[2,-2,2],[3,-1,1]])

print('A+=')
print(A+D)
print('')
print('D-A=')
print(D-A)
print('')
print('3B=')
print(3*B)
print('')
print('A+B=')
#print(A+B)
print('Matrices must be same dimension')
print('')
print('Element-wise multiplication')
print('A*D=')
print(A*D)
print('')
print('A*C=')
#print(A*C)
print('Matrices must be same dimension')
print('')
print('Element-wise division')
print('A/D=')
print(A/D)
print('')
print('A/B=')
#print(A/B)
print('Matrices must be same dimension')
print('')
print('Standard Matrix Multiplication')
```

```python
print('AD=')
print(np.dot(A,D))
print('We get a warning because one of the values of D is a zero')
print('')
print('AB=')
#print(np.dot(A,B))
print('Inner dimensions do not match')
print('')
print('BC=')
print(np.dot(B,C))
print('')
```

# 输出

```
A+D=
[[ 2 -5  3]
 [ 4 -1  6]
 [ 6 -2 -1]]
```

```
D-A=
[[ 0 -1 -3]
 [ 0 -3 -2]
 [ 0  0  3]]
```

```
3B=
[[ 0 12  6]
 [ 9 -3 -9]]
```

A+B=
Matrices must be same dimension

Element-wise multiplication

```
A*D=
[[ 1  6  0]
 [ 4 -2  8]
 [ 9  1 -2]]
```

A*C=
Matrices must be same dimension

Element-wise division

```
A/D=
[[ 1.          0.66666667          inf]]
[ 1.        -0.5        2.       ]
[ 1.         1.        -2.       ]]
```

A/B=
Matrices must be same dimension

Standard Matrix Multiplication
AD=
[[  6  -2  -1]
 [ 16 -12   6]
 [ -5  -5  -4]]
We get a warning because one of the values of D is a zero

AB=
Inner dimensions do not match

BC=
[[ 2  2]
 [-9 -5]]

```
/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/
booksolutions.py:280: RuntimeWarning: divide by zero encountered in
true_divide
    print(A/D)

进程已结束，退出码为 0
```

## 2.

将以下内容附加到第1题的代码中。

```python
np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
A_inv = np.linalg.inv(A)
print('A_inv =')
print(A_inv)
print(np.dot(A,A_inv))
```

附加的输出如下。

# 输出

```
A_inv =
[[-0.044  0.156  0.244]
 [-0.356  0.244 -0.044]
 [ 0.111  0.111 -0.111]]

[[ 1.000  0.000 -0.000]
 [-0.000  1.000  0.000]
 [ 0.000 -0.000  1.000]]
```

进程已结束，退出码为 0

262 — B 解答

## 3.

- a. 是
- b. 是
- c. 否
- d. 否
- e. 否
- f. 否

## 4.

$$2x - y = 5$$
$$3x + 2y = 4$$
$$2(2x - y = 5)$$
$$3x + 2y = 4$$
$$4x - 2y = 10$$
$$3x + 2y = 4$$

将两个方程相加得到

$$7x = 14 \Rightarrow x = 2.$$

然后回代

$$4(2) - 2y = 10 \Rightarrow -2y = 2 \Rightarrow y = -1.$$

## 5.

```python
import numpy as np
#设置矩阵
A = np.array([[1,-3,2,-1],[1,-4,5,2],[-1,3,-1,3],[3,2,-1,-1]])
B = np.array([6,13,-23,6])

#使用逆矩阵
A_inv = np.linalg.inv(A)
X = np.dot(A_inv,B)
print('x = {:.4f}, y = {:.4f}, z = {:.4f}, w = {:.4f}'.format(X[0],X[1],X[2],X[3]))
```

```python
# 使用solve方法
X = np.linalg.solve(A,B)
print('x = {:.4f}, y = {:.4f}, z = {:.4f}, w = {:.4f}'.format(X[0],X[1],X[2],X[3]))
```

# 输出

x = -14.7059, y = 31.4706, z = 42.6471, w = -29.8235
x = -14.7059, y = 31.4706, z = 42.6471, w = -29.8235

进程已结束，退出码为 0

## 6.

```python
import numpy as np
# 求解由 AX = B 构成的方程组
A = np.array([[1,-3,2],[2,-4,5],[-1,3,-2]])
B = np.array([6,13,-23])
# 使用solve方法
X = np.linalg.solve(A,B)
```

# 输出

```
Traceback (most recent call last):
  File "/Users/WillMiles/Desktop/_Courses/SciComp/SciCompBook/BookCode/booksolutions.py", line 343, in <module>
    X = np.linalg.solve(A,B)
  File "<__array_function__ internals>", line 5, in solve
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py", line 393, in solve
    r = gufunc(a, b, signature=signature, extobj=extobj)
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/site-packages/numpy/linalg/linalg.py",
    line 88, in _raise_linalgerror_singular
    raise LinAlgError("Singular matrix")
numpy.linalg.LinAlgError: Singular matrix
```

进程已结束，退出码为 1

在Python中求解时，返回了一条错误消息，表明该矩阵是奇异的。因此，该方程组要么有无穷多个解，要么无解。所以，需要对该方程组进行进一步分析。将第三个方程乘以 $-1$ 得到

$x - 3y - 2z = 23$。

因此，方程1和方程3的左边相同，但右边不同。所以，该方程组无解。

## 第5章 迭代

## 1.

```python
# a.
#     在代码中添加了变量 iterationcount
#     并在每次迭代时递增。然后它在
#     return语句中返回。
#     注意主程序中对bisect函数的新调用。
import numpy as np
import matplotlib.pyplot as plt

def bisect(f,a,b,tol):
    #我们将在while循环开始之前进行第一次迭代，以便
    #我们有一个值可以与容差进行比较
    x = (a+b)/2
    iterationcount = 0
    while np.abs(f(x))>tol:
        #print('a={:.5f}  f(a)={:.5f},   b={:.5f}  f(b)={:.5f}, \n        #  x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
        #现在决定是用x替换a还是b
        if f(a)*f(x) < 0:
            #根在a和x之间，所以替换b
            b = x
        elif f(b)*f(x)<0:
            #根在b和x之间，所以替换a
            a = x
        else:
            #在这种情况下，f(x)必须为0，我们已经找到了根
            #所以我们将知道根的值是x，我们可以结束循环
            break
        #重新计算近似值
        x = (a+b)/2
        iterationcount = iterationcount + 1
    return x,iterationcount
```

```python
# b.

def f(x):
    y = x**3-100*np.cos(x)
    return y
```

```python
# 开始主程序
x = np.linspace(-1,4,100)  # 也可以使用np.arange
y = f(x)
plt.plot(x,y)
plt.grid()
plt.show()
```

```python
# c.
x,itcount = bisect(f,-1,4,.001)
print('x = ',x)
print('Number of iterations needed:',itcount)
```

# 输出

x =  1.534637451171875
Number of iterations needed: 14

进程已结束，退出码为 0

![](img/92e57e43727f6e464250ba24b0c885cd_276_0.png)

## 2.

```python
# a.
#     在代码中添加了变量 iterationcount
#     并在每次迭代时递增。然后它在
#     return语句中返回。
#     注意主程序中对bisect函数的新调用。
import numpy as np
import matplotlib.pyplot as plt

def bisect(f,a,b,tol):
    #我们将在while循环开始之前进行第一次迭代，以便
    #我们有一个值可以与容差进行比较
    x = (a+b)/2
    iterationcount = 0
    # 一个变量，用于保存两次连续迭代之间差值的绝对值。
    # 我们人为地将其初始化为一个较大的值，以便在第一次
    # 迭代时进入循环
    diff = 1
    while diff > tol or iterationcount == 0:
        #print('a={:.5f}  f(a)={:.5f},   b={:.5f}  f(b)={:.5f}, \n        #  x={:.5f}  f(x)={:.5f}'.format(a,f(a),b,f(b),x,f(x)))
        #现在决定是用x替换a还是b
        if f(a)*f(x) < 0:
            #根在a和x之间，所以替换b
            b = x
        elif f(b)*f(x)<0:
            #根在b和x之间，所以替换a
            a = x
        else:
            #在这种情况下，f(x)必须为0，我们已经找到了根
            #所以我们将知道根的值是x，我们可以结束循环
            break
        # 保存前一次迭代值
        x_previous = x
        # 计算新的迭代值
        x = (a+b)/2
        # 找到它们之间的差值
```

## b.

```python
def f(x):
    y = x**3-100*np.cos(x)
    return y

x,itcount = bisect(f,-1,4,.001)
print('x = ',x)
print('Number of iterations needed:',itcount)
```

**输出**
Number of iterations needed: 12

Process finished with exit code 0

c. 比较连续的迭代值将获得更精确的结果。

3.
我们需要

$$e^t = \frac{at + 3}{t + 5},$$

当 $t = 3$ 时。因此，我们需要

$$e^3 = \frac{a3 + 3}{3 + 5}$$

$$e^3 - \frac{3a + 3}{8} = 0.$$

所以，我们需要求 $f(x) = e^3 - \frac{3x+3}{8}$ 的根。这是一个线性函数，我们可以手动求解。首先通过绘图找到根所在的合适区间。通过试错法发现根在 $x = 50$ 和 $x = 54$ 之间。现在，调用二分法函数计算得到 $a$ 值约为 $a \approx 52.561462$。

```python
# 3.

from bisectfun import *

def f(x):
    y = np.exp(3) - (3*x+3)/8
    return y

x = np.arange(50,60)
y = f(x)
plt.plot(x,y)
plt.grid()
plt.show()

x,itcount = bisect(f,50,54,.0001)
print('x = ',x)
print('Number of iterations needed:',itcount)

#check the answer
print('e^3 =',np.exp(3))
print('(3a+3)/(3+5) =',(x*3+3)/(8))
```

# 输出

x = 52.56146240234375
Number of iterations needed: 15
e^3 = 20.085536923187668
(3a+3)/(3+5) = 20.085548400878906

Process finished with exit code 0

4.
我们有 $f(x) = e^x \sin(x) - \frac{x^2}{2} + 5$。因此，$f'(x) = e^x \cos(x) + e^x \sin(x) - x$。所以，我们需要求解临界点 $f'(x) = 0$ 并测试端点。

```python
# 4.

from bisectfun import *

# original function
def f(x):
    y = np.exp(x) * np.sin(x) - x**2/2 + 5
    return y

# derivative
def df(x):
    y = np.exp(x)*(np.sin(x)+np.cos(x)) - x
    return y

# plotting f' just to make sure there is a zero
dx = 0.1
x = np.arange(-1,3+dx,dx)
y = df(x)
plt.plot(x,y)
plt.grid()
plt.show()

x,itcount = bisect(df,-1,3,.0001)
print('x = ',x)
print('Number of iterations needed:',itcount)

# check critical numbers and endpoints in the original function
x_compare = [-1,3,x]
y_compare = [f(-1),f(3),f(x)]

# determine which index holds the max value
max_i = np.argmax(y_compare)
print('Max of {:.4f} occurs at x={:.4f}.'.format(y_compare[max_i],x_compare[max_i]))
```

# 输出

x =  2.18121337890625
Number of iterations needed: 15
Max of 9.8787 occurs at x=2.1812.

Process finished with exit code 0

## 5.

牛顿法使用以下迭代函数：

$$x_{n+1} = \frac{-f(x_n)}{f'(x_n)} + x_n$$

```python
# 5.

import numpy as np
# Newton's method
# f is the original function
# df is the derivative of f
# x0 is the initial guess for the root
def newtonroot(f,df,x0,tol):
    itcount = 0
    while np.abs(f(x0)) > tol:
        x1 = -f(x0)/df(x0)+x0
        itcount = itcount + 1
        x0 = x1
    return x0,itcount

def f(x):
    y = x**3-100*np.cos(x)
    return y

def df(x):
    y = 3*x**2+100*np.sin(x)
    return y

x,n = newtonroot(f,df,1,.00001)
print('x = ',x)
print('Number of iterations needed:',n)
```

# 输出

```
x =  1.5346454577941748
Number of iterations needed: 3

Process finished with exit code 0
```

对于容差 tol = 0.001 和初始猜测值 x0 = 1，二分法和牛顿法都返回相同的结果 x = 1.5346。二分法需要 14 次迭代，而牛顿法只需要 3 次。

当初始猜测值为 $x_0 = -1$ 时，牛顿法会收敛到一个不在期望区间内的根。

## 6.
a.

```python
# Euler's method
import numpy as np
import matplotlib.pyplot as plt

# rhs is the right hand side function
# [a,b] is the interval of solution
# y0 is the initial value, y(a)
# dt is the step-size
def euler(rhs,a,b,y0,dt):
    #create a vector of t-values
    t = np.arange(a,b+dt,dt)
    n = len(t)
    #create space for the y-values
    y = np.zeros(n)
    #create a list of indices
    i = np.arange(1,n,1)
    #we know the inital value of y to be 1
    y[0] = y0
    for k in i:
        #compute the Euler approximation
        #use the right hand side function to get the slope of the
        #tangent line
        m = rhs(t[k-1],y[k-1])
        #get the next approximation
        y[k] = m*dt+y[k-1]
    return t,y

def rhs(t,y):
    m = t**2-np.sin(t)
    return m

def trusol(x):
    y = x**3/3 + np.cos(x) - 1
    return y

# Begin main program
t,y = euler(rhs,0,2*np.pi,0,.1)

#plot the solution
plt.plot(t,y,'b')
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.ylabel('y')
plt.grid()
plt.plot(t,trusol(t),'b--')
plt.legend(['Approximation','True Solution'])
plt.show()
```

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_283_0.png)

## 7.
回顾一般的隐式欧拉迭代

$$y_{n+1} = y'(t_{n+1}, y_{n+1})\Delta t + y_n.$$

因此，

$$y_{n+1} = (\cos(t_{n+1}) + e^{-t_{n+1}}y_{n+1})\Delta t + y_n$$
$$y_{n+1} - e^{-t_{n+1}}y_{n+1}\Delta t = \cos(t_{n+1})\Delta t + y_n$$
$$y_{n+1}(1 - e^{-t_{n+1}}\Delta t) = \cos(t_{n+1})\Delta t + y_n$$
$$y_{n+1} = \frac{\cos(t_{n+1})\Delta t + y_n}{1 - e^{-t_{n+1}}\Delta t}$$

然后，这里展示了一种实现方式：

```python
import numpy as np
import matplotlib.pyplot as plt

def rhs(t,y):
    r = np.cos(t)+ np.exp(-t)*y
    return r

a = 0
b = 2*np.pi
dt = 0.05
y0 = 0
t,y = euler(rhs,a,b,y0,dt)
plt.plot(t,y)

#implicit Euler
n = len(t)
y2 = np.zeros(n)
y2[0] = y0
for i in range(1,n,1):
    y2[i] = (np.cos(t[i])*dt+y2[i-1])/(1-np.exp(-t[i])*dt)
plt.plot(t,y2,'b--')
plt.legend(['Explicit Euler','Implicit Euler'])
plt.show()
```

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_284_0.png)

## 8.

```python
# Euler's method for systems
import numpy as np
import matplotlib.pyplot as plt

def rhs(t,yvec):
    a = 0.04
    b = 0.0005
    c = -0.1
    d = 0.0005
    dy = np.zeros(2)
    dy[0] = a*yvec[0]-b*yvec[0]*yvec[1]
    dy[1] = c*yvec[1]+d*yvec[0]*yvec[1]
    return dy

#initial t value
a = 0
#final t value
b = 365
#number of intervals
n = 50000
#delta t
dt = (b-a)/n
#create a vector of t-values
t = np.arange(a,b+dt/2,dt)

#create space for the y-values
y = np.zeros((n+1,2))
#create a list of indices
i = np.arange(1,n+1,1)
y[0,0] = 50
y[0,1] = 10
for k in i:
    #compute the Euler approximation
    #use the right hand side function to get the slope of the tangent line
    dy = rhs(t[k-1],y[k-1,:])
    #get the next approximation
    y[k,:] = dy*dt+y[k-1,:]
#plot the approximations
plt.plot(t,y[:,0])
plt.plot(t,y[:,1])

#plot true solution
plt.autoscale(enable=True, axis='x', tight=True)
plt.xlabel('t')
plt.grid()
plt.legend(['x(t)','y(t)'])
plt.show()
# --------------------------------------------------

# phase portrait
plt.figure()
plt.plot(y[:,0],y[:,1])
head = 1
tail = 0
w = 55
dx = y[head,0]-y[tail,0]
dy = y[head,1]-y[tail,1]
plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
numarrows = int((n-head)/w)
for i in range(4):
    head = head + w
    tail = tail + w
    dx = y[head,0]-y[tail,0]
    dy = y[head,1]-y[tail,1]
    plt.arrow(y[head,0],y[head,1],dx,dy,width=.004)
plt.xlabel('x(t)')
plt.ylabel('y(t)')
plt.title('Phase Portrait: IC = X(0) = 50, Y(0) = 10')
plt.grid()
plt.show()
```

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_286_0.png)

![](img/92e57e43727f6e464250ba24b0c885cd_286_1.png)

我们可以看到两个种群都是周期性的。相图显示，当捕食者种群数量较低时，猎物种群容易增长。当猎物种群数量超过 600 时，捕食者种群开始更快地增长，而猎物种群数量下降得更快，直到捕食者种群数量在 450 左右，此时捕食者数量快速下降，循环重复。

## 9.

```python
import numpy as np
import matplotlib.pyplot as plt

def interp(x,t,y):
    n = len(t)
    startindex = 0
    # find the indices between which the new x value lies
    if x > np.max(t):
        print('outside of interpolation range')
        return np.nan
    elif x<np.min(t):
        print('outside of interpolation range')
        return np.nan
    while t[startindex]<x:
        startindex = startindex + 1
    startindex = startindex - 1
    endindex = startindex +1
    # slope for interpolation
    m = (y[endindex]-y[startindex])/(t[endindex]-t[startindex])
    # compute approximation using point slope form
    y_of_x = m*(x-t[startindex])+y[startindex]
    return y_of_x

t = np.array([0.000, 0.040, 0.080, 0.120, 0.160,
              0.200, 0.240, 0.280, 0.320, 0.360])
y = np.array([1.000, 1.040, 1.078, 1.115, 1.150,
              1.182, 1.212, 1.240, 1.266, 1.289])

new_t = np.linspace(0,.36,76)
n = len(new_t)
new_y = np.zeros(n)
for i in range(n):
    new_y[i] = interp(new_t[i],t,y)
plt.plot(t,y,'b-',alpha=.5)
```

## 第六章 统计学

### 1.

a.

```python
# 文件处理
# 分割字符串与清理数据
tumor_file = open('wdbc-ex.csv', 'r')
coded_file = open('wdbc-coded.csv', 'w')
# 由于文件不大，我们可以将整个文件读入列表
print('正在将数据加载到列表中')
data = tumor_file.readlines()
tumor_file.close()
# 查看有多少条记录
n = len(data)
print(n, '条记录在列表中')
for i in range(n):
    # 检查第二个字段是'M'还是'B'
    record = data[i]
    rec_vec = record.split(',')
    # 获取记录中的字段数量以备后用
    m = len(rec_vec)
    testfield = rec_vec[1]
    if testfield == 'M':
        # 将值重新赋为1
        testfield = '1'
    elif testfield == 'B':
        # 将值重新赋为1
        testfield = '0'
    # 用相应的数字替换M或B
    rec_vec[1] = testfield
    # 构建要写入新文件的字符串
    s = ''
    for j in range(m):
        if j < m-1:
            s = s+rec_vec[j]+','
        else:
            s = s+rec_vec[j]
    coded_file.write(s)
coded_file.close()
```

如果文件很大，无法全部存储在矩阵中，那么我们就必须一次读取一行文件。代码的改动很小。

```python
# 文件处理
# 分割字符串与清理数据
tumor_file = open('wdbc-ex.csv','r')
coded_file = open('wdbc-coded.csv','w')
# 如果文件很大，我们必须逐行处理
record = tumor_file.readline()
while record != '':
    # 检查第二个字段是'M'还是'B'
    rec_vec = record.split(',')
    # 获取记录中的字段数量以备后用
    m = len(rec_vec)
    testfield = rec_vec[1]
    if testfield == 'M':
        # 将值重新赋为1
        testfield = '1'
    elif testfield == 'B':
        # 将值重新赋为1
        testfield = '0'
    # 用相应的数字替换M或B
    rec_vec[1] = testfield
    # 构建要写入新文件的字符串
    s = ''
    for j in range(m):
        if j < m-1:
            s = s+rec_vec[j]+','
        else:
            s = s+rec_vec[j]
    coded_file.write(s)
    # 获取下一条输入记录
    record = tumor_file.readline()
tumor_file.close()
coded_file.close()
```

b. 我们应该使用在(a)部分创建的文件，以免撤销已完成的编码。程序应删除15条记录。

```python
# 删除包含缺失数据的记录
tumor_file = open('wdbc-coded.csv','r')
coded_file = open('wdbc-coded2.csv','w')
print('正在将数据加载到列表中')
data = tumor_file.readlines()
tumor_file.close()
# 查看有多少条记录
n = len(data)
print(n, '条记录在列表中')
numdeleted = 0
for i in range(n):
    # 检查第二个字段是'M'还是'B'
    record = data[i]
    rec_vec = record.split(',')
    # 获取记录中的字段数量以备后用
    m = len(rec_vec)
    deleteflag = 0
    for j in range(m):
        if rec_vec[j]=='':
            deleteflag = -1
            numdeleted = numdeleted+1
    if deleteflag == 0:
        # 写入记录
        coded_file.write(record)
print(numdeleted, '条记录已删除')
coded_file.close()
```

# 输出

正在将数据加载到列表中
569 条记录在列表中
正在将数据加载到列表中
569 条记录在列表中
15 条记录已删除

进程已结束，退出码为 0

### 2.

这个问题有几个挑战，有许多可接受的方法。我们首先发现文件中的年份在2006年至2016年之间。这允许为汇总数字设置正确的存储结构。然后，必须创建一个公式来确定从数据文件读取的每条记录应修改存储矩阵的哪一行。

```python
# 计算类别的平均值
import numpy as np
import matplotlib.pyplot as plt
#np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
np.set_printoptions(suppress=1)

# 打开临时研究文件以供读取
temperature_file = open('tempstudy.csv','r')
# 我们知道这个文件的第一行包含列标题
record = temperature_file.readline()
# 设置一个矩阵来保存我们需要的数据
# 我们需要每个月一行，列包括：
# 总降水量、总温度和观测次数
# 文件包含2006年至2016年的数据。因此需要
# 每年12行，12*11 = 132
# 我将2006年存储在第0-11行，2007年存储在第12-23行，...
tempsummary = np.zeros((132,4))
# 读取行直到遇到空行，然后假定已完成
temprec = temperature_file.readline()
count = 0
while temprec != '':
    if count%1000000 == 0:
        print(count)
    # 将记录分割成字段
    tempvec = temprec.split(',')
    # 确定文件中包含哪些年份
    # 获取此次观测的年份、月份、降水量和温度
    year = int(tempvec[3])
    mth = int(tempvec[4])
    precip = float(tempvec[7])
    temp = float(tempvec[8])
    # 确定汇总矩阵的行
    # (year-2005)*12 + mth-1
    row = (year-2006)*12 + mth-1
    tempsummary[row,0] = year
    tempsummary[row,1] = tempsummary[row,1] + precip
    tempsummary[row,2] = tempsummary[row,2] + temp
    tempsummary[row,3] = tempsummary[row,3] + 1
    temprec = temperature_file.readline()
    count = count + 1
temperature_file.close()
tempsummary[:,1] = np.round(tempsummary[:,1]/tempsummary[:,3],3)
tempsummary[:,2] = np.round(tempsummary[:,2]/tempsummary[:,3],3)
print(tempsummary)
# 绘制结果图
m = np.linspace(1,132,132)
plt.plot(m,tempsummary[:,1])
plt.xlabel('月份，1=2006年1月')
plt.ylabel('降水量')
plt.grid()
plt.figure()
plt.plot(m,tempsummary[:,2])
plt.xlabel('月份，1=2006年1月')
plt.ylabel('温度')
plt.grid()
plt.show()
# 将信息写入文件
tempsum_file = open('tempsumm.csv','w')
for i in range(132):
    summrec = str(tempsummary[i,0])+','+str(tempsummary[i,1])+','+str(tempsummary[i,2])+','+str(tempsummary[i,3])+'\n'
    tempsum_file.write(summrec)
tempsum_file.close()
```

# 输出

![](img/92e57e43727f6e464250ba24b0c885cd_293_0.png)

### 3.

```python
import numpy as np
import matplotlib.pyplot as plt
#np.set_printoptions(precision=3,suppress=1,floatmode='fixed')
np.set_printoptions(suppress=1)

# 读取文件。我们有多种方法可以做到这一点
# 由于文件不大，这里使用genfromtxt
tumor_data = np.genfromtxt('wdbc.csv',delimiter=',')
m,n = np.shape(tumor_data)
print('数据矩阵为 {} x {}。'.format(m,n))
# 半径是索引2
# 纹理是索引3
# 平滑度是索引6
fivenumsummary = np.zeros((5,3))
datacols = [2,3,6]
# 3.b.
# 生成五数概括，每列是一个变量的概括。
for i in range(3):
    col = datacols[i]
    fivenumsummary[0,i] = np.min(tumor_data[:,col])
    fivenumsummary[1,i] = np.quantile(tumor_data[:,col],.25)
    fivenumsummary[2,i] = np.median(tumor_data[:,col])
    fivenumsummary[3,i] = np.quantile(tumor_data[:,col],.75)
    fivenumsummary[4,i] = np.max(tumor_data[:,col])
```

```python
# 3.c
plt.hist(tumor_data[:,2],density=1,bins=20,edgecolor = "black")
plt.xlabel('半径')
plt.ylabel('相对频率')
```

```python
plt.figure()
plt.hist(tumor_data[:,3],density=1,bins=20,edgecolor = "black")
plt.xlabel('纹理')
plt.ylabel('相对频率')
```

```python
plt.figure()
plt.hist(tumor_data[:,6],density=1,bins=20,edgecolor = "black")
plt.xlabel('平滑度')
plt.ylabel('相对频率')
plt.show()
```

```python
# 3.d.
# 直方图已在上方标注并显示
# 显示五数概括
variables = ['半径','纹理','平滑度']
for i in range(3):
    print('{}的五数概括'.format(variables[i]))
    print('最小值: {}'.format(fivenumsummary[0,i]))
    print('Q1      : {}'.format(fivenumsummary[1,i]))
    print('中位数  : {}'.format(fivenumsummary[2,i]))
    print('Q3      : {}'.format(fivenumsummary[3,i]))
    print('最大值: {}'.format(fivenumsummary[4,i]))
    print('')
```

# 输出

数据矩阵为 569 x 32。
半径的五数概括
最小值: 6.981
Q1      : 11.7
中位数  : 13.37
Q3      : 15.78
最大值: 28.11

纹理的五数概括

## 4. a.

```python
# 计算黎曼和
import numpy as np
import matplotlib.pyplot as plt
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')

def Rsum(fname,a,b,n):
    dx = (b-a)/n
    # 创建x值的划分
    x = np.arange(a,b+dx,dx)
    # 获取y值（矩形的高度）
    y = fname(x)
    # 计算每个矩形的面积
    A = y[1:]*dx
    # 求和面积
    R = np.sum(A)
    return R
```

## 4. b.

```python
def f(x):
    y = np.exp(x)-x**2
    return y

R = Rsum(f,0,3,10)
print('近似积分值 =',R)
```

## 4. c.

```python
R = Rsum(f,0,3,1000)
print('n=1000, 近似积分值 =',R)

R = Rsum(f,0,3,2000)
print('n=2000, 近似积分值 =',R)
```

### 输出

```
近似积分值 = 11.69629473536423
n=1000, 近似积分值 = 10.100675042722996
n=2000, 近似积分值 = 10.093103529418098
```

## 5. a.

```python
import numpy as np

def simprule(f,a,b,n):
    if n%2 != 0:
        print('n必须为偶数')
        return np.nan
    # 将系数应用于偶数索引
    dx = (b-a)/n
    x = np.arange(a,b+dx,dx)
    # 将和初始化为第一项
    S = f(a)
    for i in range(1,n,1):
        if i%2 == 1:
            # x_1, x_3, x_5 ...
            S = S + 4*f(x[i])
        elif i%2 == 0:
            # x_2, x_4, ....
            S = S + 2*f(x[i])
    # 最后一项
    S = S+f(b)
    S = (dx/3)*S
    return S
```

## 5. b.

```python
def f(x):
    y = np.sin(x) - 2/x
    return y

# F(x) = -cos(x) - 2*ln(x)
TrueValue = -np.cos(4) - 2*np.log(4) - (-np.cos(1)-2*np.log(1))
print('积分的真实值 =',TrueValue)
```

## 5. c.

```python
from rightsum import *

rightsum = Rsum(f,1,4,20)
print('右黎曼和 =:',rightsum)
```

## 5. d.

```python
from traprule import *

trapsum = traprule(f,1,4,20)
print('梯形和 =:',trapsum)
```

## 5. e.

```python
simpsum = simprule(f,1,4,20)
print('辛普森和 =:',simpsum)
```

## 5. f.

```python
print('绝对误差:')
print('右和:',np.abs(TrueValue-rightsum))
print('梯形和:',np.abs(TrueValue-trapsum))
print('辛普森和:',np.abs(TrueValue-simpsum))
```

# 我们看到辛普森法则远优于其他方法

## 5. g.

```python
print('对于500个子区间')
print('绝对误差:')
print('右和:',np.abs(TrueValue-Rsum(f,1,4,500)))
print('梯形和:',np.abs(TrueValue-traprule(f,1,4,500)))
print('辛普森和:',np.abs(TrueValue-simprule(f,1,4,500)))
```

### 输出

```
积分的真实值 = -1.5786427955080296
右黎曼和 =: -1.7909468156456947
梯形和 =: -1.6839829487430966
辛普森和 =: -1.578671394402969
绝对误差:
右和: 0.21230402013766514
梯形和: 0.10534015323506707
辛普森和: 2.8598894939557695e-05
对于500个子区间
绝对误差:
右和: 0.00030402725876355063
梯形和: 9.206818415874451e-06
辛普森和: 7.746070451730702e-11
```

## 6.

```python
# 已知sigma的置信区间
import scipy.stats as stats
import numpy as np
c = stats.norm.ppf(q=0.05,loc=0,scale=1.0)
d = stats.norm.ppf(q=0.95,loc=0,scale=1.0)
xbar = 72
sig = 7
n = 20
a = xbar - d*sig/np.sqrt(n)
b = xbar - c*sig/np.sqrt(n)
print('{}% 置信区间为 ({:.4f}, {:.4f})'.format(90,a,b))
```

### 输出

```
90% 置信区间为 (69.4254, 74.5746)
```

## 7.

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy.stats as stats
np.set_printoptions(suppress=1)

# 读取文件。我们有多种方法可以做到这一点
# 因为文件不大，这里使用genfromtxt
tumor_data = np.genfromtxt('wdbc.csv',delimiter=',')
m,n = np.shape(tumor_data)
print('数据矩阵为 {} x {}.'.format(m,n))
# 半径是索引2
xbar = np.mean(tumor_data[:,2])
print('xbar =',xbar)
sx = np.std(tumor_data[:,2],ddof=1)
print('sx =',sx)
a,b = stats.t.interval(alpha=0.90, df=n-1, loc=xbar, scale=sx/np.sqrt(m))
print('{}% 置信区间为 ({:.4f}, {:.4f})'.format(90,a,b))
```

### 输出

```
数据矩阵为 569 x 32.
xbar = 14.127291739894552
sx = 3.5240488262120775
90% 置信区间为 (13.8768, 14.3778)
```

## 8.

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy.stats as stats
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')

data = np.array([62,67,45,59,54,53,60,53,47,46,
                 59,47,74,66,58,69,50,68,62,58,
                 51,56,66,58,58,68,56,75,64,46,
                 58,67,59,55,64,68,50,50,68,39])
# 假设检验

xbar = np.mean(data)
s = np.std(data,ddof=1)
mu = 45.6
print('H0: mu = 45.6')
print('Ha: mu > 45.6')
print('假设的均值     : {:.3f}'.format(mu))
print('样本均值           : {:.3f}'.format(xbar))
print('样本标准差: {:.3f}'.format(s))
n = len(data)  #列表中的观测值数量
print('数据值的数量  : {}'.format(n))
# 获取xbar的累积分布函数
cdf = stats.t.cdf(xbar,df=n-1,loc=mu,scale=s/np.sqrt(n))
print('cdf({})          : {:.4f}'.format(xbar,cdf))
# 大于检验
alpha = 0.01
pval = 1-cdf
print('p值                 : {:.6f}'.format(pval))
if pval <= alpha:
    print('拒绝H0')
else:
    print('不拒绝H0')
# ---------------------------------------------------------
print('-----')
print('或者使用临界值方法')
# 使用临界值进行假设检验
print('样本均值           : {:.3f}'.format(xbar))
print('样本标准差: {:.3f}'.format(s))
crit = stats.t.ppf(1-alpha,df=n-1,loc=mu,scale=s/np.sqrt(n))
print('临界值    : {:.3f}.'.format(crit))
# 大于检验
if xbar >= crit:
    print('拒绝H0')
else:
    print('不拒绝H0')
```

### 输出

```
H0: mu = 45.6
Ha: mu > 45.6
假设的均值       : 45.600
样本均值             : 58.325
样本标准差: 8.544
数据值的数量   : 40
cdf(58.325)             : 1.0000
p值                    : 0.000000
拒绝H0
------
或者使用临界值方法
样本均值             : 58.325
样本标准差: 8.544
临界值      : 48.877.
拒绝H0
```

## 9.

```python
# 比较两个均值
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
import scipy.stats as stats

datafile = open('courserounds.csv','r')
# 获取标题行
record = datafile.readline()
record = datafile.readline()
course2 = np.zeros(1)
course3 = np.zeros(1)
count = 0
while record !='':
    rec_vec = record.split(',')
    if count == 0:
        course2[0] = int(rec_vec[1])
        course3[0] = int(rec_vec[2])
    else:
        if rec_vec[1] != '':
            course2 = np.append(course2,int(rec_vec[1]))
        if rec_vec[2] != '':
            course3 = np.append(course3, int(rec_vec[2]))
    record = datafile.readline()
    count = count+1
#print(course1)
#print(course2)
n2 = len(course2)
n3 = len(course3)
xbar2 = np.mean(course2)
sd2 = np.std(course2,ddof=1)
xbar3 = np.mean(course3)
sd3 = np.std(course3,ddof=1)
xdiff = xbar2 - xbar3
pooledVar = ((n2-1)*sd2**2+(n3-1)*sd3**2)/(n2+n3-2)
sp = np.sqrt(pooledVar)
dofp = n2+n3-2
teststat = xdiff/(sp*np.sqrt(1/n2+1/n3))
print('检验统计量:',teststat)
# mu_A < mu_B (A组减重多于B组)
print('Ha: mu2 < mu3')
pvalL = stats.t.cdf(teststat,dofp)
print('p值 =',pvalL)
print('')
# mu_A > mu_B (A组减重少于B组)
print('Ha: mu2 > mu3')
pvalG = 1-stats.t.cdf(teststat,dofp)
print('p值 =',pvalG)
print('')
print('Ha: mu2 != mu3')
pval = 2*np.min([pvalL,pvalG])
print('p值为 {:.3f}.'.format(pval))
print('')
print('或者，使用内置方法')
t,p=stats.ttest_ind(a=course2, b=course3, equal_var=True)
print('检验统计量:',t)
print('双尾p值:',p)
print('单尾p值:',p/2)

print('由于 p={:.4f} > .05，没有足够的证据拒绝H0.'.format(p/2))
```

## 输出

检验统计量：1.6094543626515967
备择假设：mu2 < mu3
p值 = 0.9454326485590657

备择假设：mu2 > mu3
p值 = 0.054567351440934275

备择假设：mu2 != mu3
p值为 0.109。

或者，使用内置方法
检验统计量：1.6094543626515967
双尾p值：0.10913470288186862
单尾p值：0.05456735144093431
由于 p=0.0546 > .05，没有足够证据拒绝原假设。

进程已结束，退出码为 0

## 10.

```python
# 配对t检验
import numpy as np
np.set_printoptions(precision=3,suppress=1,floatmode='maxprec')
import scipy.stats as stats

weightdata = np.genfromtxt('weightdata.csv',delimiter=',',skip_header=1)
A = weightdata[:,0]
B = weightdata[:,1]
xbarA = np.mean(A)
print('节食前样本均值: {:.4f}'.format(xbarA))
xbarB = np.mean(B)
print('节食后样本均值: {:.4f}'.format(xbarB))
t,p = stats.ttest_rel(a=A, b=B)
print('t统计量 = {:.4f}, p值 = {:.4f}'.format(t,p))
print('')
print('假设 Ha: mu1 != mu2')
print('p值 = {:.4f}'.format(p))
print('')
diffofmeans = xbarA - xbarB
if diffofmeans>0:
    print('假设 Ha: mu1 > mu2')
    print('p值 = {:.4f}'.format(0.5*p))
else:
    print('假设 Ha: mu1 < mu2')
    print('p值 = {:.4f}'.format(0.5*p))

print('合适的检验是 Ha: muA > muB。')
print('因此，p值为 {:.4f}。'.format(p/2))
print('由于 {:.4f} < .05，拒绝原假设。'.format(p/2))
print('节食似乎有效。')
```

## 输出

节食前样本均值：198.3800
节食后样本均值：195.9800
t统计量 = 2.8640，p值 = 0.0051

假设 Ha: mu1 != mu2
p值 = 0.0051

假设 Ha: mu1 > mu2
p值 = 0.0026
合适的检验是 Ha: muA > muB。
因此，p值为 0.0026。
由于 0.0026 < .05，拒绝原假设。
节食似乎有效。

进程已结束，退出码为 0

## 11.

```python
# 比较两个以上均值，单因素方差分析
import numpy as np
import scipy.stats as stats

# 从文件加载数据
stockdata = np.genfromtxt('stockdata.csv', delimiter=',',skip_header=1)

# 确定数据中的行数和列数
# 每列是一个组
# 此代码假设每个组中的观测数量相同
m,n = np.shape(stockdata)

# 计算每个组的样本方差 s^2
vars = np.zeros(n)
for i in range(n):
    vars[i] = np.var(stockdata[:, i], ddof=1)

# 计算MSE
SSE = np.sum((m-1)*vars)
print('SSE: {:.4f}'.format(SSE))
MSE = SSE/(m*n-n)
print('MSE（组内）: {:.4f}'.format(MSE))

# 计算MST
# 获取每个组的均值
means = np.zeros(n)
for i in range(n):
    means[i] = np.mean(stockdata[:, i])

# 获取总体均值
xbar = np.mean(stockdata)

# 计算MST
SST = np.sum(m*(means - xbar)**2)
print('SST: {:.4f}'.format(SST))
MST = SST/(n-1)
print('MST（组间）: {:.4f}'.format(MST))
# 计算F统计量
F = MST/MSE
print('F统计量: {:.4f}'.format(F))

# 计算p值
p = 1-stats.f.cdf(F,n-1,m*n-n)
print('p值: {:.5f}'.format(p))

print('如果 p < α，我们将拒绝所有基金\n      具有相同回报率的假设。')
```

## 输出

SSE: 1514.1254
MSE（组内）: 7.7251
SST: 71.8462
MST（组间）: 23.9487
F统计量: 3.1001
p值: 0.02787

如果 p < α，我们将拒绝所有基金具有相同回报率的假设。

进程已结束，退出码为 0

## 12.

### a.

```python
# 比较两个以上均值，单因素方差分析
import numpy as np
import scipy.stats as stats

def OneWayANOVA(data):
    # 确定数据中的行数和列数
    # 每列是一个组
    # 此代码假设每个组中的观测数量相同
    m, n = np.shape(data)
    # 计算每个组的样本方差 s^2
    vars = np.zeros(n)
    for i in range(n):
        vars[i] = np.var(data[:, i], ddof=1)

    # 计算MSE
    SSE = np.sum((m-1)*vars)
    print('SSE: {:.4f}'.format(SSE))
    MSE = SSE/(m*n-n)
    print('MSE（组内）: {:.4f}'.format(MSE))

    # 计算MST
    # 获取每个组的均值
    means = np.zeros(n)
    for i in range(n):
        means[i] = np.mean(stockdata[:, i])

    # 获取总体均值
    xbar = np.mean(data)

    # 计算MST
    SST = np.sum(m*(means - xbar)**2)
    print('SST: {:.4f}'.format(SST))
    MST = SST/(n-1)
    print('MST（组间）: {:.4f}'.format(MST))
    # 计算F统计量
    F = MST/MSE
    print('F统计量: {:.4f}'.format(F))

    # 计算p值
    p = 1-stats.f.cdf(F,n-1,m*n-n)
    print('p值: {:.5f}'.format(p))
    return F,p

# 从文件加载数据
stockdata = np.genfromtxt('stockdata.csv', delimiter=',',skip_header=1)

F,p = OneWayANOVA(stockdata)

print('如果 p < α，我们将拒绝所有基金\n      具有相同回报率的假设。')
```

## 输出

```
SSE: 1514.1254
MSE（组内）: 7.7251
SST: 71.8462
MST（组间）: 23.9487
F统计量: 3.1001
p值: 0.02787
```

如果 p < α，我们将拒绝所有基金具有相同回报率的假设。

进程已结束，退出码为 0

### b.

这是一个有挑战性的练习。使用 *args 允许向 Python 函数传递可变数量的参数。然后，我们必须遍历参数列表以确定已传递参数的数量和组成。以下是一个修改后的方差分析函数版本。

```python
# 比较两个以上均值，单因素方差分析
import numpy as np
import scipy.stats as stats

def OneWayANOVA(*data):
    # 确定数据中的行数和列数
    # 每列是一个组
    # 此代码假设每个组中的观测数量相同
    n = len(data)
    # 计算每个组的样本方差 s^2
    SSE = 0
    SST = 0
    # 获取总体均值
    sum=0
    obs = 0
    for d in data:
        sum = sum+np.sum(d)
        obs = obs+len(d)
    xbar = sum/obs
    for d in data:
        m = len(d)
        variance = np.var(d, ddof=1)
        mean = np.mean(d)
        # 计算MSE
        SSE = SSE + np.sum((m-1)*variance)
        # 计算MST
        SST = SST+np.sum(m*(mean - xbar)**2)

    print('SSE: {:.4f}'.format(SSE))
    MSE = SSE / (obs - n)
    print('MSE（组内）: {:.4f}'.format(MSE))
    print('SST: {:.4f}'.format(SST))
    MST = SST / (n - 1)
    print('MST（组间）: {:.4f}'.format(MST))
    # 计算F统计量
    F = MST/MSE
    print('F统计量: {:.4f}'.format(F))

    # 计算p值
    p = 1-stats.f.cdf(F,n-1,obs-n)
    print('p值: {:.5f}'.format(p))
    return F,p

# 从文件加载数据
stockdata = np.genfromtxt('stockdata.csv', delimiter=',',skip_header=1)
d1 = stockdata[:,0]
d2 = stockdata[:,1]
d3 = stockdata[:,2]
d4 = stockdata[:,3]
F,p = OneWayANOVA(d1,d2,d3,d4)

print('如果 p < α，我们将拒绝所有基金\n      具有相同回报率的假设。')
```

## 输出

SSE: 1514.1254
MSE（组内）: 7.7251
SST: 71.8462
MST（组间）: 23.9487
F统计量: 3.1001
p值: 0.02787

如果 p < α，我们将拒绝所有基金具有相同回报率的假设。
进程已结束，退出码为 0

## 第7章 回归

### 1.

```python
# 使用内置方法进行多元回归
import numpy as np
import matplotlib.pyplot as plt

# 将贫困百分比加载到A的第1列，犯罪率加载到第2列
# 我们不需要一列1，因为方法会为我们处理
x = np.genfromtxt('poverty.txt',dtype=float,usecols=(1), skip_header=True)
# 将出生率加载到Y
y = np.genfromtxt('poverty.txt',dtype=float,usecols=(3), skip_header=True)
# 线性回归

#我们的变量是m和b。我们需要系数矩阵
A = np.zeros((2,2))
#第一行系数
A[0,0] = np.sum(x*x)
A[0,1] = np.sum(x)
#第二行系数
A[1,0] = np.sum(x)
#1的和等于求和中的项数
A[1,1] = len(x)
#现在我们需要右侧
B = np.zeros(2)
B[0] = np.sum(x*y)
B[1] = np.sum(y)
#现在求解系统 X = [m b]
X = np.linalg.solve(A,B)
print('预测出生数 = {:.4f}(贫困) + {:.4f}'.format(X[0],X[1]))
#绘制回归线
m = X[0]
b = X[1]
yhat = m*x+b
plt.plot(x,y,'.')
plt.plot(x,yhat,'b')
plt.legend(['数据','回归线'])
plt.show()
# 计算相关性
ybar = np.mean(y)
SSR = np.sum((yhat-ybar)*(yhat-ybar))
SST = np.sum((y-ybar)*(y-ybar))
print('SSR =',SSR)
print('SST =',SST)
R2 = SSR/SST
print('R平方 = {:.4f}'.format(R2))
print('r = {:.4f}'.format(np.sqrt(R2)))
print('{:.4f}% 的变异可由回归解释。'.format(R2*100))
```

## 输出

预测出生数 = 2.8822(贫困) + 34.2124
SSR = 7598.568765118201

## 2. 多元回归

```python
# 使用内置方法进行多元回归
import numpy as np
from sklearn.linear_model import LinearRegression

# 将解释变量加载到A中
# 我们不需要一列全为1的列，因为该方法会为我们处理
A = np.genfromtxt('diabetes.txt',dtype=float,usecols=(0,1,2,3),
                  skip_header=True)
# 将疾病进展加载到Y中
Y = np.genfromtxt('diabetes.txt',dtype=float,usecols=(10),
                  skip_header=True)
# 现在数据矩阵A和实际y值Y已经完整
# 拟合回归线并存储它。
# 我们将其存储在一个名为diseasemodel的LinearRegression类型变量中
diseasemodel = LinearRegression()
# 寻找回归线的参数
diseasemodel.fit(A, Y)
# 获取决定系数（R平方）
R2 = diseasemodel.score(A, Y)
print('R squared =',R2)
print('r =',np.sqrt(R2))
# LinearRegression类型的变量有名为coef_和intercept_的组件，
# 它们存储模型的系数和截距。
coeff = diseasemodel.coef_
intercept = diseasemodel.intercept_
print('yhat = {:.4f}(x1) + {:.4f}(x2) + {:.4f}(x3) +\n{:.4f}(x4) + {:.4f}'.format(coeff[0],coeff[1],
                            coeff[2],coeff[3],intercept))
print('')
print('R^2和r表明存在中等程度的线性关系。')
print('将性别变量编码为1或2可能是低效的。')
print('')
print('对于女性（x2=2），x1=45，x3=30，x4=112')
X = np.array([[45,2,30,112]])
yhat = diseasemodel.predict(X)
print('疾病进展为：', np.round(yhat[0],3))
```

**输出：**

```
R squared = 0.4002610119699945
r = 0.6326618464630173
yhat = 0.1353(x1) + -10.1590(x2) + 8.4843(x3) +1.4345(x4) + -199.0694

R^2和r表明存在中等程度的线性关系。
将性别变量编码为1或2可能是低效的。

对于女性（x2=2），x1=45，x3=30，x4=112
疾病进展为： 201.899
```

## 3. 分性别回归

```python
import numpy as np
from sklearn.linear_model import LinearRegression

# 必须进行工作以分离男性和女性的数据。
# 有很多方法可以做到这一点
# 将所有数据（包括响应值）加载到A中
A = np.genfromtxt('diabetes.txt',dtype=float,usecols=(0,1,2,3,10),
                  skip_header=True)
# 现在将男性数据与女性数据分开
n = len(A)
combdata = np.zeros((n,3))
combdata[:,0] = A[:,0]
combdata[:,1:3] = A[:,2:4]
combresponse = A[:,4]
# 统计数据中有多少男性
nummen = 0
for i in range(n):
    if A[i,1]==1:
        nummen = nummen +1
numwomen = n - nummen
mdata = np.zeros((nummen,3))
mresponse = np.zeros(nummen)
wdata = np.zeros((numwomen,3))
wresponse = np.zeros(numwomen)
mindex = 0
windex = 0
for i in range(n):
    if A[i,1]==1:
        mdata[mindex,0] = A[i,0]
        mdata[mindex, 1] = A[i,2]
        mdata[mindex, 2] = A[i,3]
        mresponse[mindex] = A[i,4]
        mindex = mindex + 1
    else:
        wdata[windex, 0] = A[i,0]
        wdata[windex, 1] = A[i,2]
        wdata[windex, 2] = A[i,3]
        wresponse[windex] = A[i,4]
        windex = windex + 1
# 拟合回归线并存储它们。
menmodel = LinearRegression()
womenmodel = LinearRegression()
combmodel = LinearRegression()
# 寻找回归线的参数
menmodel.fit(mdata, mresponse)
womenmodel.fit(wdata, wresponse)
combmodel.fit(combdata,combresponse)
# 获取决定系数（R平方）
mR2 = menmodel.score(mdata,mresponse)
wR2 = womenmodel.score(wdata,wresponse)
cR2 = combmodel.score(combdata,combresponse)
print('R squared for men =',mR2)
print('R squared for women =',wR2)
print('R squared for combined =',cR2)
# LinearRegression类型的变量有名为coef_和intercept_的组件，
# 它们存储模型的系数和截距。
mcoeff = menmodel.coef_
mintercept = menmodel.intercept_
print('yhat_men = {:.4f}(age) + {:.4f}(bmi) + {:.4f}(bp) +\n{:.4f}'.format(mcoeff[0],mcoeff[1],
                mcoeff[2],mintercept))

wcoeff = womenmodel.coef_
wintercept = womenmodel.intercept_
print('yhat_women = {:.4f}(age) + {:.4f}(bmi) + {:.4f}(bp) +\n{:.4f}'.format(wcoeff[0],wcoeff[1],
                wcoeff[2],wintercept))
```

**输出：**

```
R squared for men = 0.32804892866272883
R squared for women = 0.5103735991833028
R squared for combined = 0.3962220650725521
yhat_men = -0.3225(age) + 7.6564(bmi) + 1.2778(bp) +-152.1153
yhat_women = 0.7354(age) + 9.6660(bmi) + 1.6896(bp) +-306.6624
```

我们可以看到，女性的相关性（模型拟合度）比男性强得多。

## 4. 数字识别逻辑回归

```python
# 数字识别逻辑回归
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_digits
from sklearn.linear_model import LogisticRegression
from sklearn import preprocessing
from sklearn import metrics

#获取所有图像的数据
alldigits = load_digits()
# 获取奇数行
# 我们可以用for循环来实现，但也可以像下面这样用列表切片
digits = alldigits.data[::2]
targets = alldigits.target[::2]
#缩放数据以帮助数值计算
data_scaled = preprocessing.scale(digits)

# 打印以显示有1797张图像（8x8图像，维度为64）
print('Image Data Shape' , digits.shape)
# 打印以显示有1797个标签（0-9的整数）
print('Label Data Shape', targets.shape)

x_train, x_test, y_train, y_test = train_test_split(data_scaled,
                                                    targets, test_size=0.25, random_state=0)

# 未指定的所有参数都设置为默认值
halfdigitLR = LogisticRegression(max_iter=100)

#进行逻辑回归
halfdigitLR.fit(x_train, y_train)
# 使用score方法获取模型的准确率
score = halfdigitLR.score(x_test, y_test)
print('Percent correct =',score)
predictions = halfdigitLR.predict(x_test)
print('Number of predictions =',len(predictions))
cm = metrics.confusion_matrix(y_test, predictions)
print(cm)
```

**输出：**

```
Image Data Shape (899, 64)
Label Data Shape (899,)
Percent correct = 0.96
Number of predictions = 225
[[19  0  0  0  0  0  0  0  0]
 [ 0 23  0  0  0  0  0  0  0]
 [ 0  0 20  0  0  0  0  1  0  0]
 [ 0  0  0 21  0  0  0  0  0  0]
 [ 0  0  0  0 22  0  0  0  1  0]
 [ 0  0  0  0  0 24  0  0  0  1]
 [ 0  0  0  0  0  0 22  0  0  0]
 [ 0  0  0  0  0  0  0 23  0  2]
 [ 0  3  0  0  1  0  0  0 18  0]
 [ 0  0  0  0  0  0  0  0  0 24]]
```

看起来，仅使用一半的图像数据，我们损失了大约一个百分点的准确率。

## 5. 糖尿病数据逻辑回归

```python
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn import metrics

# 从diabetes.txt加载数据
A = np.genfromtxt('diabetes.txt',dtype=float,usecols=(0,1,2,3),
                skip_header=True)
# 将疾病进展加载到Y中
Y = np.genfromtxt('diabetes.txt',dtype=float,usecols=(10),
                skip_header=True)
# 对Y值进行编码
n = len(Y)
for i in range(n):
    if Y[i] < 50:
        Y[i] = 0
    elif 50<=Y[i]<100:
        Y[i] = 1
    elif 100 <= Y[i] < 150:
        Y[i] = 2
    elif 150 <= Y[i] < 200:
        Y[i] = 3
    elif Y[i]>=200:
        Y[i] = 4

# 未指定的所有参数都设置为默认值
diabetesLR = LogisticRegression(max_iter=3000)

#进行逻辑回归
diabetesLR.fit(A,Y)
# 使用score方法获取模型的准确率
score = diabetesLR.score(A, Y)
print('Percent correct =',score)
predictions = diabetesLR.predict(A)
print('Number of predictions =',len(predictions))
cm = metrics.confusion_matrix(Y, predictions)
print(cm)
```

**输出：**

```
Percent correct = 0.4751131221719457
Number of predictions = 442
[[  0  17   0   0   3]
 [  0 101   4   3  19]
 [  0  47   6   2  36]
 [  0  33   3   4  37]
 [  0  23   3   2  99]]
```

对于这些数据，逻辑回归的表现不如线性回归。这可能是因为响应变量（疾病进展）是一个连续变量，因此很难将其划分为任意的范围。也许可以通过细化类别来改进逻辑模型。

## 6. 神经网络

```python
# 神经网络
print('importing packages')
import numpy as np
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn import metrics
from sklearn.neural_network import MLPClassifier
print('packages imported')
```

print('reading data')
digits = load_digits()
# 获取奇数行
# 我们可以用 for 循环实现，但也可以像下面这样用列表切片
images = digits.data
targets = digits.target
# 打印以显示有 1797 张图像（每张 8x8，维度为 64）
print('Image Data Shape', images.shape)
# 打印以显示有 1797 个标签（0-9 的整数）
print('Label Data Shape', targets.shape)
print('Splitting Data')
x_train, x_test, y_train, y_test = train_test_split(images,
                                                    targets, test_size=0.25, random_state=0)

# 缩放数据
print('Scaling Data')
scaler = StandardScaler()
# 仅对训练数据进行拟合
scaler.fit(x_train)
# 现在将变换应用于数据：
x_train = scaler.transform(x_train)
x_test = scaler.transform(x_test)
# 拟合网络
print('fit to neural net')
digitsnetwork = MLPClassifier(hidden_layer_sizes=(60,30),max_iter=1000)
digitsnetwork.fit(x_train,y_train)
# 预测和评分
predictions = digitsnetwork.predict(x_test)
proport_correct = digitsnetwork.score(x_test, y_test)
print('proportion of correct predictions',proport_correct)
# 获取混淆矩阵
cm = metrics.confusion_matrix(y_test, predictions)
print('Confusion Matrix:')
print(cm)
# 分类报告
print(metrics.classification_report(y_test, predictions))
# 美化混淆矩阵
rowsums = np.sum(cm,0)
scaledcm = cm/rowsums
plt.imshow(scaledcm,cmap='Blues',alpha=0.75)
plt.xticks(np.arange(0,10,1),['0','1','2','3','4','5','6','7','8','9'])
plt.yticks(np.arange(0,10,1),['0','1','2','3','4','5','6','7','8','9'])
for i in range(10):
    for j in range(10):
        plt.text(i-.1,j+.05,str(cm[i,j]))
plt.show()

# 输出

importing packages
packages imported
reading data
Image Data Shape (1797, 64)
Label Data Shape (1797,)
Splitting Data
Scaling Data
fit to neural net
proportion of correct predictions 0.9755555555555555
Confusion Matrix:
[[37  0  0  0  0  0  0  0  0  0]
 [ 0 42  0  0  0  0  0  0  1  0]
 [ 0  0 44  0  0  0  0  0  0  0]
 [ 0  0  1 43  0  0  0  0  1  0]
 [ 0  0  0  0 37  0  0  1  0  0]
 [ 0  0  0  0  0 45  0  0  1  2]
 [ 0  1  0  0  0  0 51  0  0  0]
 [ 0  0  0  0  0  0  0 48  0  0]
 [ 0  1  0  0  0  0  0  0 47  0]
 [ 0  0  0  0  0  1  0  1  0 45]]

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 1.00 | 1.00 | 1.00 | 37 |
| 1 | 0.95 | 0.98 | 0.97 | 43 |
| 2 | 0.98 | 1.00 | 0.99 | 44 |
| 3 | 1.00 | 0.96 | 0.98 | 45 |
| 4 | 1.00 | 0.97 | 0.99 | 38 |
| 5 | 0.98 | 0.94 | 0.96 | 48 |
| 6 | 1.00 | 0.98 | 0.99 | 52 |
| 7 | 0.96 | 1.00 | 0.98 | 48 |
| 8 | 0.94 | 0.98 | 0.96 | 48 |
| 9 | 0.96 | 0.96 | 0.96 | 47 |
| accuracy | | | 0.98 | 450 |
| macro avg | 0.98 | 0.98 | 0.98 | 450 |
| weighted avg | 0.98 | 0.98 | 0.98 | 450 |

Process finished with exit code 0

由于测试集和训练集的随机抽取，每次运行的结果会略有不同。在这个例子中，神经网络的表现略优于逻辑回归。

## 7.

```python
# 神经网络
print('importing packages')
import numpy as np
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn import metrics
from sklearn.neural_network import MLPClassifier
print('packages imported')
print('reading data')
A_train = np.genfromtxt('mitbih_train.csv',dtype=float,delimiter=',',
                       skip_header=False)
m,n = np.shape(A_train)
print('Training Set is {} by {}'.format(m,n))
A_test = np.genfromtxt('mitbih_test.csv',dtype=float,delimiter=',',
                       skip_header=False)
q,r = np.shape(A_test)
print('Testing Set is {} by {}'.format(q,r))
x_train = A_train[:,0:187]
y_train = A_train[:,187]
x_test = A_test[:,0:187]
y_test = A_test[:,187]

# 缩放数据
print('Scaling Data')
scaler = StandardScaler()
# 仅对训练数据进行拟合
scaler.fit(x_train)
# 现在将变换应用于数据：
x_train = scaler.transform(x_train)
x_test = scaler.transform(x_test)
# 拟合网络
print('fit to neural net')
ECGnetwork = MLPClassifier(hidden_layer_sizes=(75,50),max_iter=1000)
ECGnetwork.fit(x_train,y_train)
# 预测和评分
predictions = ECGnetwork.predict(x_test)
proport_correct = ECGnetwork.score(x_test, y_test)
print('proportion of correct predictions',proport_correct)
# 获取混淆矩阵
cm = metrics.confusion_matrix(y_test, predictions)
print('Confusion Matrix:')
print(cm)
# 分类报告
#print(metrics.classification_report(x_test, predictions))

# 美化混淆矩阵
rowsums = np.sum(cm,0)
scaledcm = cm/rowsums
plt.imshow(scaledcm,cmap='Blues',alpha=0.75)
k,q = np.shape(cm)
ticklist = ['0']
for i in range(k-1):
    ticklist.append(str(i+1))
plt.xticks(np.arange(0,k,1),ticklist)
plt.yticks(np.arange(0,k,1),ticklist)
for i in range(k):
    for j in range(k):
        plt.text(i-.1,j+.05,str(cm[i,j]))
plt.show()
```

```python
#绘制每种类型心电图的样本
imagecount = 0
reccount = 0
classnum = -1
t = np.linspace(0,186,187)
leglist = []
while imagecount < k:
    if y_train[reccount] != classnum:
        classnum = y_train[reccount]
        y = A_train[reccount,0:187]
        plt.plot(t,y)
        leglist.append('ECG Type: '+str(y_train[reccount]))
        imagecount = imagecount + 1
    reccount = reccount + 1
plt.grid()
plt.legend(leglist)
plt.show()
```

# 输出

importing packages
packages imported
reading data
Training Set is 87554 by 188
Testing Set is 21892 by 188
Scaling Data
fit to neural net
proportion of correct predictions 0.9767038187465741
Confusion Matrix:
[[17922  109   52   16   19]
 [  123  423    9    0    1]
 [   65    8 1351   18    6]
 [   21    0   18  123    0]
 [   31    5    7    2 1563]]

Process finished with exit code 0

由于网络收敛性的差异，每次运行的结果会略有不同。代码列表末尾生成了心电图的样本图像。

# 索引

- p值 141
- .copy 43
- .format 9
- 准确率 202
- 激活函数 194
- 加法 3
- 算法 1
- 备择假设 142
- 方差分析 152
- 增广矩阵 59
- 反向传播 196
- 回代 58
- 偏差 193
- 中心极限定理 125
- 分类报告 200
- 决定系数 170
- 列向量 49
- 注释 8
- 逐元素除法 47
- 逐元素乘法 47
- 连接 15
- 置信区间 132
- 混淆矩阵 183
- 相关系数 170
- 临界区域 145
- 临界值 144
- 累积分布函数 142
- 数据清洗 104
- 深度学习 193
- 自由度 138
- 描述性统计 118
- 微分方程 80
- 微分方程，阶数 80
- 微分方程，解 80
- 离散 179
- 除法 3
- 点积 49
- 解释变量 161
- f1 202
- 假阴性 202
- 假阳性 201
- 浮点变量 13
- for 循环 85
- 高斯消元法 59
- 梯度下降 196
- 硬拷贝 43
- 隐藏层 193
- 假设检验 140
- 单位矩阵 52
- 不可变 42
- 隐式微分方程求解器 89
- 隐式方法 89
- 推断 118
- 推断统计 132
- 初始条件 84
- 整数变量 13
- 四分位距 119
- 矩阵的逆 53
- 迭代 71, 76
- 线性方程 57
- 线性插值 99
- 线性系统 57
- 线性方程组 57
- 局部作用域 17
- 数学模型 161
- 矩阵加法 44
- 矩阵乘法 49
- 矩阵乘法，逐元素 46
- 矩阵减法 44
- 最大值 119
- 均值 118
- 误差均方 154
- 处理均方 154
- 中位数 118
- 最小值 119
- 模型 161
- MSE 154
- MST 154
- 多元回归 172
- 乘法 3
- 神经网络 193
- 节点 193
- 原假设 141
- numpy 列表 25
- 单尾检验 145
- 输出到屏幕 8
- 包 11
- 参数 118
- 偏导数 166
- 相图 94
- 合并标准差 147
- 幂 8
- 精确率 201
- 概率 123
- 概率密度函数 123
- 概率分布 123
- 程序 4
- 四分位数 119
- 极差 119
- 递归 84
- 相对直方图 122
- 残差 164
- 响应变量 161
- 黎曼和 127
- 右黎曼和 127
- 稳健 152
- 根 71
- 矩阵元素取整 55
- 行向量 49
- 样本分布 124
- 标量乘法 48, 49
- 散点图 162
- 脚本 4
- 显著性水平 141
- 辛普森法则 131
- 奇异矩阵 56
- 方阵 41
- SSE 154
- SST 154
- 稳定性 89
- 标准差 119
- 标准正态分布 125
- 统计量 118
- 最速下降法 196
- 字符串变量 14
- 学生 t 分布 137
- 减法 3
- 误差平方和 170
- 误差平方和 154
- 处理平方和 154
- 回归平方和 170
- 总平方和 170
- 支持度 202
- t 检验 142
- 测试集 188
- 训练集 188
- 梯形法则 130
- 真阳性 201
- 变量 13
- 方差 119
- while 循环 76
- 零点 71

## Python 命令索引

- .close 104
- .find 16
- .imshow 187
- .interval 140
- .predict 184
- .readline() 106
- .readlines 104
- .round 55
- .split 107
- .upper 16
- len 104
- numpy.abs 78
- numpy.array 42
- numpy.dot 50
- numpy.genfromtxt 119
- numpy.linalg.inv(A) 55
- numpy.max 121
- numpy.mean 121
- numpy.median 121
- numpy.min 121
- numpy.quantile 121
- numpy.set\_printoptions(precision 47
- numpy.std 121
- 冒号表示法 15
- def 17
- for 85
- open 104
- if 29
- import 11
- input 19
- random\_state 188
- type 14

https://doi.org/10.1515/9783110776645-011