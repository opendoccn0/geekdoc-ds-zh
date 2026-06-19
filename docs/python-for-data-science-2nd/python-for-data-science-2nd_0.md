
![](img/978-3-031-52473-8_CoverFigure.jpg)

A. Lakshmi Muddana
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

Sandhya Vinayakam
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

ISBN 978-3-031-52472-1
e-ISBN 978-3-031-52473-8
[`doi.org/10.1007/978-3-031-52473-8`](https://doi.org/10.1007/978-3-031-52473-8)

与 Ane Books Pvt. Ltd.联合出版

除本印刷版外，本作品在南亚（印度、巴基斯坦、斯里兰卡、孟加拉国、尼泊尔和不丹）和非洲（非洲次大陆所有国家）可通过 Ane Books 获得本地印刷版。

联合出版商版本的 ISBN：978-93-94883-30-7

© 编者（如适用）和作者，根据与 Springer Nature Switzerland AG 的独家许可协议，2024 年

本作品受版权保护。所有权利均由出版商独家和完全授权，无论涉及材料的全部还是部分，特别是重印、插图重用、朗诵、广播、在缩微胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过目前已知或未来开发的类似或不同方法进行传输的权利。

本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，对于本文所含材料或可能存在的任何错误或遗漏，均不提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印记由注册公司 Springer Nature Switzerland AG 出版

注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

*我们将本书献给我们的父母，感谢他们的启发和支持*

*Shantha Ratna Kumari 和 Venkateswarlu Mallika 以及 Vinayakam*

## 前言

Python 是一种通用编程语言，用于解决不同领域的各种问题。它广泛应用于人工智能、数据科学、Web 开发、物联网等领域。Python 使用类似英语的语法，易于阅读和编写代码。其庞大的库支持、提高的生产力、强大的社区基础、可移植性以及作为免费和开源软件的可用性，使其在所有类型的用户中非常受欢迎。

本书涵盖基础和高级概念。基础概念包括其独特功能、数据类型、运算符，以及使用选择和循环语句开发简单程序。由于函数是任何编程的核心，本书详细阐述了定义和调用函数、递归函数和 lambda 函数。Python 的内置数据结构在数据科学和模型构建中广受欢迎。字符串、列表、元组、集合和字典数据结构通过示例编程问题进行了详细讨论。

文件处理是处理大型数据时的重要任务。本书包含从标准文件格式（如 CSV、Excel 和 JSON 文件）进行数据访问和操作的内容。Python 广泛应用于数据分析和模型构建。通过示例和案例研究，说明了使用 Pandas 进行数据操作以及使用 Matplotlib 和 Seaborn 包进行数据可视化。正则表达式是自然语言处理中的一个重要概念，本书讨论了文本操作函数，并使用公共文本数据展示了一个案例研究。讨论了 SQLite3 库用于在数据库中创建和操作数据。

通过示例和案例研究，解释了构建机器学习和深度学习模型以及多任务处理概念的高级概念。机器学习章节讨论了监督学习和无监督学习的概念，以及使用 SciKit-Learn 包的模型评估算法。案例研究展示了使用内置和公共数据集的不同学习算法。深度学习是机器学习的一个子领域，模拟人脑。使用 Keras 深度学习库，详细讨论了用于结构化和非结构化数据的人工神经网络概念。使用 Keras 库展示了标准神经网络、卷积神经网络和循环神经网络的案例研究。

本书还包括一章关于 Python 中的多线程和多处理，以提高执行时间和有效利用系统资源。

每章都包含带有示例的插图、已解决的问题、用于知识测试的多项选择题以及用于练习的练习题。高级概念部分展示了案例研究。本书配有用于多项选择题和练习题的答案手册。本书的目标和范围是提供编码和数据分析所需的知识和技能。本书是使用 Python 包进行数据分析和模型构建的基础。读者需要基本的数学和逻辑思维能力，没有其他先决条件。

本书旨在作为工程、科学和商业本科及研究生课程中问题解决和数据科学课程的教材。

本书的主要特点包括：

*   基础和高级编程概念。

*   使用 Pandas 进行数据操作和分析、数据可视化，以及使用正则表达式操作文本。

*   文件处理以及数据库创建和操作概念。

*   机器学习和深度学习模型及多任务处理。

*   通过插图和示例解释的概念。

*   使用公共数据集深入理解高级主题概念的案例研究。

*   章节末尾的复习题和练习题。

A. Lakshmi Muddana
Sandhya Vinayakam
印度海得拉巴

## 致谢

我们感谢印度理工学院马德拉斯分校退休教授 N. Siva Prasad 博士，感谢他在启动本项目时的激励。我们衷心感谢他在完成本书过程中提供的持续指导和支持。我们向安得拉邦技能发展公司前主席 Ghanta Subba Rao 博士表示感谢，感谢他在本书结构和撰写过程中提出的建议和反馈。

我们衷心感谢我们机构的领导、家人、朋友和同事的直接和间接支持。

## 关于作者

### A. Lakshmi Muddana

在海得拉巴奥斯马尼亚大学获得计算机科学与工程博士学位。她目前是印度海得拉巴 GITAM 大学计算机科学与工程系的教授。她一直从事学术工作，教授本科生和研究生，并指导深度学习和安全领域的研究学者。

### Sandhya Vinayakam

在海得拉巴奥斯马尼亚大学获得计算机科学与工程博士学位。她目前在印度海得拉巴 GITAM 大学计算机科学与工程系工作。她一直从事学术工作，并在图像处理和深度学习领域进行研究。

© 作者 2024
A. L. Muddana, S. Vinayakam
Python for Data Science
[`doi.org/10.1007/978-3-031-52473-8_1`](https://doi.org/10.1007/978-3-031-52473-8_1)

# 1. Python 基础



A. Lakshmi Muddana^(1  ) 和 Sandhya Vinayakam^(1  )(1)印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系 A. Lakshmi Muddana（通讯作者）邮箱：kapoor@anebooks.comSandhya Vinayakam 邮箱：sunil@anebooks.com

## 1.1 简介

Python 是一种简单易学的高级编程语言，适合初次接触编程或具有其他编程语言经验的程序员。Python 由 Guido Van Rossum 创建，于 1991 年发布，是 ABC 编程语言的后继者。其简洁的语法使程序更具可读性，易于理解和调试代码。

Python 的流行归功于其强大的功能以及在数据科学和人工智能领域的广泛适用性。它提供了基本的内置数据结构，如列表、字典、集合、元组和字符串，用于优雅地组织和操作数据。与 C、C++ 和 Java 等其他编程语言不同，Python 不需要声明变量。它是一种动态类型语言，变量的数据类型可以在程序执行过程中动态改变。该语言拥有丰富的标准库函数和社区贡献的模块，用于应用程序开发。所有这些特性使得 Python 程序更短，并且非常适合快速应用开发。

Python 是一种解释型语言，不需要编译步骤。这使得测试、调试和原型设计过程更快。作为解释型语言，程序的运行速度比 C++ 和 Java 慢，但程序开发所需的时间更少。

Python 的模块和包鼓励模块化和代码重用。该语言广泛应用于数据科学、机器学习、Web 和 API 开发等领域。它可以连接到数据库系统，可以读写文件，也可以处理大数据。Python 可以在 Windows、Mac、Linux 和 Raspberry Pi 等不同的操作系统和平台上运行。Python 采用开源许可证，可以自由使用和分发。

Python 是一种多范式编程语言，支持结构化、面向对象和函数式编程。它使用基于空格的缩进来定义语句、循环、函数和类的作用域，这与使用花括号的 C++ 和 Java 等其他编程语言不同。

**Python 代码示例**

```
print("This is Python code")

x = 10

print("x is a variable with value ", x)
```

**输出**

```
This is Python code

x is a variable with value 10
```

### Python 中的注释

程序中的注释提高了代码的可读性。Python 支持以下注释格式：

1.  (i)

    **单行注释：** 注释以 `#` 开头，后跟文本。它可以指定在单独的行或代码行中。

    **示例**

    ```
    # This is a single-line comment

    print("This is Python code")      # code line comment

    # Following statement assign Value 10 to the variable X

    x = 10

    # print() function display the data

    print("x is a variable with value ", x)
    ```

2.  (ii)

    **多行注释：** 注释可以跨越多行。多行注释用三重单引号或三重双引号括起来。

    **使用三重双引号**

    **示例**

    ```
    """

    This is

    Multiline comment

    in Python

    """

    x = 10

    print(x)
    ```

    **输出**

    ```
    10
    ```

    **使用三重单引号**

    **示例**

    ```
    '''

    This is

    Multiline comment

    in Python

    '''

    x = 10

    print(x)
    ```

    **输出**

    ```
    10
    ```

## 1.2 变量

变量是内存位置的名称，可以存储一个值。该值可以是数字、文本或布尔类型。

**示例**

```
# variable x

x = 10
```

通过上述代码，值 10 被存储在名为 `x` 的变量中。

### 如何命名变量？

变量名是遵循以下规则的字符序列：

- 名称可以包含字母、数字和下划线（`_`）。
- 第一个字符不能是数字。
- 名称不能是 Python 关键字。
- 名称区分大小写（变量名 `Total` 与变量 `total` 不同）。
- 按照惯例，变量名全部小写，单词之间用下划线分隔。例如，`max_value`。

**Python 关键字**是保留字，用于特定目的，用户不能将其用于一般目的。下表显示了 Python 中使用的关键字（表 1.1）。

表 1.1

Python 关键字

| and | as | assert | async | await | break | class |
| --- | --- | --- | --- | --- | --- | --- |
| continue | def | del | else | elif | except | False |
| finally | for | from | global | if | import | in |
| is | lambda | None | nonlocal | not | or | pass |
| raise | return | True | try | while | with | yield |

**变量名区分大小写**。

**示例**

```
count=10      # count is variable with value 10

Count=20      # Count is variable with value 20

print(count,Count)
```

**输出**

![](img/547372_1_En_1_Figa_HTML.png)

一组程序代码的截图定义了区分大小写的变量名的输出。它打印输出并在全局帧中列出计数。

在上面的示例中，`count` 和 `Count` 是两个不同的变量，并如上图所示分别分配了内存。

## 1.3 数据类型

变量可以保存不同类型的数据。Python 支持以下**基本数据类型**（图 1.1）。

![](img/547372_1_En_1_Fig1_HTML.png)

一个树状图列出了基本数据类型。数据类型分为三类：数值型、布尔型和字符串型。数值数据类型又分为整数、浮点数和复数。

图 1.1

数据类型

1.  (i)

    数值数据类型可以保存表示为 `int` 的整数值，或表示为 `float` 的实数值，或表示为 `complex` 的复数值。

2.  (ii)

    布尔数据类型表示为 `bool`。

3.  (iii)

    文本数据类型表示为 `str`（字符串）。

### Python 特性 1：变量无需声明

与其他高级编程语言不同，Python 变量无需声明。变量的数据类型由其保存的值决定。可以使用 `type()` 函数确定变量的数据类型。

**示例**

```
x = 10.5      # Here x is a float variable as it is having decimal value

print(x)      # display x value

print(type(x))      # display data type of x
```

**输出**

```
10.5

<class 'float'>
```

### Python 特性 2

Python 是一种面向对象的语言。它将数据类型实现为类，如 `class int`、`class float`、`class bool` 等。

1.  (i)

    整数数据作为 `class int`

    **示例**

    ```
    i = 10       # i is a integer variable

    print(type(i))      # display data type of i
    ```

    **输出**

    ```
    <class 'int'>
    ```

2.  (ii)

    实数值作为 `class float`

    **示例**

    ```
    pi = 3.14       # pi is a float variable

    print(type(pi))      # display data type of pi
    ```

    **输出**

    ```
    <class 'float'>
    ```

3.  (iii)

    复数值作为 `class complex`。Python 使用 `j` 表示虚部。

    **示例**



# 1.4 运算符

运算符对操作数值执行操作。Python 支持以下类别的运算符（图 1.2）。

![运算符树状图](img/547372_1_En_1_Fig2_HTML.png)

树状图列出了运算符类型。算术、关系、逻辑、赋值、同一性、位运算和成员运算符及其各自的操作符号。

图 1.2

运算符

算术、关系、逻辑、赋值、同一性、位运算和成员运算符。

一些运算符需要两个操作数，称为**二元**运算符。

例如：`+`、`-`、`&&`、`<` 等。

而一些运算符只需要一个操作数，称为**一元**运算符。

例如：一元减号 `-`、`!` 等。

## 1.4.1 算术运算符

算术运算符用于执行算术运算，如加法、减法、乘法、除法、取模和幂运算。这些运算的符号是 `+`、`-`、`*`、`**`、`/`、`//`。

### (a) 加法运算符

**加法运算符 `+`** 可用于数值和字符串。

#### (i) 数值加法

**示例**

```python
x, y = 10, 20.6
print(x + y)
```

**输出**

```
30.6
```

#### (ii) 字符串连接

`+` 运算符用于字符串时，执行连接操作。该操作通过将第二个操作数附加到第一个操作数来返回一个新字符串。两个操作数的值都不会改变。

**示例**

```python
s1, s2 = "Hello", " good morning"
s3 = s1 + s2
print(s3)
```

**输出**

```
Hello good morning
```

### (b) 幂运算符

`**` 运算符执行**幂**运算。

**示例**

```python
a, b = 5, 3
print(a ** b)
```

**输出**

```
125
```

### (c) 除法运算符

Python 支持两种**除法运算符 `/`、`//`**，分别用于实数除法和整数除法。

**示例**

```python
x, y = 20, 3
print(x / y)       # / 用于实数除法
print(x // y)      # // 用于整数除法
```

**输出**

```
6.666666666666667
6
```

### (d) 取模运算符

`%` 运算符返回**除法后的余数**。

**示例**

```python
x, y = 20, 3
print(x % y)
```

**输出**

```
2
```

当 `%` 运算符的操作数为负数时，输出的符号与除数的符号相同，输出结果按如下方式确定：

`op1 % op2 = op1 - floor(op1 / op2) * op2`

**示例**

```
-10 % 3 = (-10) - ( floor(-3.33) * 3 )
         = -10 - (-4 * 3)
         = -10 + 12 = 2
```

**示例**

```
10 % -3 = (10) - ( floor(-3.33) * -3 )
         = 10 - (-4 * -3)
         = 10 - 12 = -2
```

## 1.4.2 关系运算符

关系运算符比较操作数的值。因此，这些运算符也称为比较运算符。符号是 `<`、`<=`、`>`、`>=`、`==`、`!=`。这些运算符构成条件表达式，运算结果是一个布尔值——**True** 或 **False**。

**示例**

```python
print('10 < 20 is ', 10 < 20)
print('-50 > 20 is ', -50 > 20)
print('10 <= 20 is ', 10 <= 20)
print('-50>= 20 is ', -50 >= 20)
print('20 == 20 is ', 20 == 20)
print('10 != 20 is ', 10 != 20)
```

**输出**

```
10 < 20 is True
-50 > 20 is False
10 <= 20 is True
-50>= 20 is False
20 == 20 is True
10 != 20 is True
```

## 1.4.3 逻辑运算符

逻辑运算符将条件表达式组合成复合条件。运算符是 `and`、`or`、`not`。根据以下真值表（表 1.2），运算结果为 `True` 或 `False`。

表 1.2

逻辑运算真值表

| 操作数 1 | 操作数 2 | 操作数 1 and 操作数 2 | 操作数 1 or 操作数 2 | Not 操作数 1 |
| :--- | :--- | :--- | :--- | :--- |
| True | True | True | True | False |
| True | False | False | True | False |
| False | True | False | True | True |
| False | False | False | False | True |

**示例**

```python
p = True
q = False
print('p and q is ', p and q)      # 逻辑与运算
print('p or q is ', p or q)        # 逻辑或运算
print('not p is ', not p)          # 逻辑非运算
```

**输出**

```
p and q is False
p or q is True
not p is False
```

![移位运算表](img/547372_1_En_1_Fig3_HTML.png)

一个表格列出了移位运算。它总结了当 X = 6（二进制）时，左移和右移 2 次的情况。

图 1.3

移位运算

## 1.4.4 位运算符

数字在计算机内存中表示为比特序列。位运算符对操作数的各个比特执行操作。

### (i) 移位运算符

这些运算符通过将操作数的各个比特向左或向右移动指定次数来执行操作。当比特向左移动时，最低有效位用零填充。类似地，当比特向右移动时，最高有效位用零填充。

对于每次左移操作，操作数的值会加倍，因为比特移动到了更高有效位的位置。类似地，对于每次右移操作，操作数的值会减半，因为比特移动到了更低有效位的位置（图 1.3）。

**示例**



print(" 将 10 左移一位：", 10 `<<` 1)

print(" 将 50 右移一位：", 50 `>>` 1)

**输出**

将 10 左移一位：20

将 50 右移一位：25

2.  (ii)

**按位逻辑运算符**的符号如下（表 1.3）

`&` 用于 **与** 运算

`|` 用于 **或** 运算

`^` 用于 **异或** 运算

`~` 用于 **非（取反）** 运算

表 1.3

按位运算的真值表

| 操作数 1 | 操作数 2 | 操作数 1 `&` | 操作数 1 `|` | 操作数 1 `^` |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

**示例**

```
x=2      # 2 在内部表示为 0010
y=4      # 4 表示为 0100
print('x & y : ',x & y)      # 按位与运算
print('x | y : ',x | y)      # 按位或运算
print('x ^ y : ',x ^ y)      # 按位异或
print('~x : ',~x)            # 按位取反
```

**输出**

```
x & y : 0
x | y : 6
x ^ y : 6
~x : -3
```

## 1.4.5 赋值运算符

这些运算符将右侧操作数的值赋给左侧操作数。左侧操作数应为变量，因为值需要存储在内存中。

1.  (i)

**简单赋值：**

`variable = expression`

首先，计算 *表达式*，然后将结果赋给 *变量*。

**示例**

```
radius = 5      # 将常量赋值给变量
area = 3.14 * radius * radius      # 将表达式的值赋值
print('面积：', area)
```

**输出**

```
面积：78.5
```

2.  (ii)

**复合赋值：** 赋值运算符 `=` 可以与二元算术和按位运算符结合使用。它执行两个操作——首先执行指定的运算，然后进行赋值。

例如，`x += 20` 是 `x = x + 20` 的简写形式。

这里，首先执行加法运算，然后将结果赋给变量 `x`。

**示例**

```
x = 10
x += 20      # 加法并赋值
print('加 20 后 x 的值：', x)
x //= 3      # 整数除法并赋值
print('整数除以 3 后 x 的值：', x)
x &= 2      # 按位与运算并赋值
print('与 2 进行按位与后 x 的值：', x)
x <<= 1      # 左移并赋值
print('左移一位后 x 的值：', x)
```

**输出**

```
加 20 后 x 的值：30
整数除以 3 后 x 的值：10
与 2 进行按位与后 x 的值：2
左移一位后 x 的值：4
```

## 1.4.6 同一性运算符

检查操作数是否为同一对象。

运算符为：**is, is not**。

`object1` **is** `object2`

`object1` **is not** `object2`

运算返回 `True` 或 `False`。

**示例**

```
print('10.5 的数据类型是浮点数：', type(10.5) is float)
x , pi = 10.5, 3.14
print('x 和 pi 是否是同一对象：', x is pi)
y = x
print('x 和 y 是否是同一对象：', x is y)
z = 10.5
print('x 和 z 是否是同一对象：', x is z)
print('x 和 z 是否不是同一对象：', x is not z)
```

**输出**

```
10.5 的数据类型是浮点数：True
x 和 pi 是否是同一对象：False
x 和 y 是否是同一对象：True
x 和 z 是否是同一对象：False
x 和 z 是否不是同一对象：True
```

## 1.4.7 成员运算符

**in, not in** 运算符称为成员运算符。它检查一个值是否存在于可迭代对象（如字符串、列表、元组、集合、字典）中。

`value` **in** `object_name`

`value` **not in** `object_name`

运算返回 `True` 或 `False`。

**示例**

```
line = 'Programming with Python'
print('"Python " 是否在', '"', line , '" 中：', 'Python' in line)
odd_num = [11, 21, 33, -9]
print('33 是否在 odd_num 中：', 33 in odd_num)
colors = {'Blue','White','Red','Yello','Pink'}
print('"White" 是否不在', colors, ' 中：', 'White' not in colors)
```

**输出**

```
"Python " 是否在 " Programming with Python " 中：True
33 是否在 odd_num 中：True
"White" 是否不在 {'Red', 'Yello', 'Pink', 'White', 'Blue'} 中：False
```

## 1.4.8 运算符优先级和结合性

表达式是常量、变量与运算符的组合。当表达式中存在多个运算符时，执行运算的顺序基于运算符的优先级和结合性。

优先级是运算符执行运算的优先顺序。当表达式中存在多个具有相同优先级的运算符时，运算按照结合性规则执行。以下是运算符的优先级，从高到低排列（表 1.4）。

表 1.4

运算符优先级和结合性

| 运算符 | 结合性 |
| --- | --- |
| `( )` | 从左到右 |
| `**` | 从右到左 |
| 一元 `+`、一元 `-`、`~` | 从右到左 |
| `*`、`/`、`//`、`%` | 从左到右 |
| `+`、`-` | 从左到右 |
| `<<`、`>>` | 从左到右 |
| `>`、`>=`、`<`、`<=` | 从左到右 |
| `==`、`!=` | 从左到右 |
| `is`、`is not` | 从左到右 |
| `in`、`not in` | 从左到右 |
| `&` | 从左到右 |
| `^` | 从左到右 |
| `|` | 从左到右 |
| `!` | 从右到左 |
| `&&` | 从左到右 |
| `||` | 从左到右 |
| `=`、`+=`、`-=`、`*=`、`/=`、`//=`、`%=`、`&=`、`^=`、`|=`、`<<=`、`>>=` | 从右到左 |
| 逗号 | 从左到右 |

## 1.5 类型转换

变量或表达式的值可以转换为另一种数据类型。类型转换改变的是值的数据类型，而不是变量的数据类型。

`data_type(expression)`

`data_type` 是 `expression` 的值要转换成的数据类型。

1.  (i)

**浮点数转整数**：小数部分会被截断。

**示例**

```
x=20.9
print('x 的数据类型：', type(x))      # 显示 x 的数据类型
print('转换后的值：', int(x))      # 将 x 的值转换为整数
# x 的数据类型保持不变
```




### 数据类型转换

### 示例：将浮点数转换为整数并赋值给整型变量

```python
x = 10.89

# 将 x 的值转换为整数并赋值给变量 y
y = int(x)

print('Data types of x & y : ', type(x), type(y))
print('Values of x and y : ', x, y)
```

**输出**

```
Data types of x & y : <class 'float'> <class 'int'>
Values of x and y : 10.89   10
```

### 示例：将整数转换为浮点数

将整数转换为浮点数时，小数部分补零。

```python
x = 10
y = float(x)      # 将整数值转换为浮点数

print('Data type of x & y : ', type(x), type(y))
print('Values of x and y : ', x, y)
```

**输出**

```
Data type of x & y : <class 'int'> <class 'float'>
Values of x and y : 10   10.0
```

### 示例：将浮点数转换为复数

浮点值成为实部，虚部为 0。

```python
x = 10.5
y = complex(x)   # 将浮点值转换为复数

print('Data type of x & y : ', type(x), type(y))
print('Values of x and y : ', x, y)
```

**输出**

```
Data type of x & y: <class 'float'> <class 'complex'>
Values of x and y: 10.5   (10.5+0j)
```

### 示例：将复数转换为浮点数或整数

将复数转换为浮点数或整数会生成错误，因为复数数据类型包含两个值，即实部和虚部。

```python
c = 10 - 5j
f = float(c)
```

**输出**

```
TypeError                           Traceback (most recent call last)
<ipython-input-15-260457d2093e> in <module>()
      1 c=10-5j
----> 2 f = float(c)

TypeError: can't convert complex to float
```

### 示例：将字符串转换为浮点数或整数

只包含数字的字符串是允许的。如果字符串包含数字以外的字符，则会生成错误。

```python
s = "123"       # 字符串只包含数字
i = int(s)

print(type(s), type(i))
print(s, i)
```

**输出**

```
<class 'str'> <class 'int'>
123 123
```

```python
s = "123a"      # 字符串包含非数字字符
i = int(s)

print(type(s), type(i))
print(s, i)
```

**输出**

```
ValueError                          Traceback (most recent call last)
<ipython-input-17-ac180ec5ce25> in <module>()
      1 s="123a"       # string contains non-digits
----> 2 i =int(s)
      3 print(type(s), type(i))
      4 print(s,i)

ValueError: invalid literal for int() with base 10: '123a'
```

### 示例：将数值转换为字符串

每个数字和小数点按相同顺序成为字符串的字符。

```python
a = 10.88
s = str(a)      # 数值转换为字符串

print('Data types of a & s : ', type(a), type(s))
print('Values of a & s : ', a, s)
```

**输出**

```
Data types of a & s: <class 'float'> <class 'str'>
Values of a & s: 10.88   10.88
```

### 示例：转换为布尔值

任何非零数值为`True`，零值为`False`。同样，任何非空字符串为`True`，空字符串为`False`。

```python
x, y, z = 20.78, "", 0j

print('Non-zero numeric value to boolean : ', bool(x))
print('Empty string to boolean : ', bool(y))
print('Zero complex value to boolean : ', bool(z))
```

**输出**

```
Non-zero numeric value to boolean : True
Empty string to boolean : False
Zero complex value to boolean : False
```

## 1.6 语句

Python 程序由对数据执行操作的语句组成，例如为变量赋值、根据条件做决定、重复语句等。换行符标记语句的结束。当语句跨越多行时，在每行后使用续行符`\`。

```python
# 语句续行
colors = {'Red', 'Green', \
          'Blue', 'Purple', \
          'Pink'}

print(colors)
```

**输出**

```
{'Red', 'Green', 'Pink', 'Blue', 'Purple'}
```

Python 支持以下语句：

*   赋值语句
*   输入语句
*   输出语句
*   条件语句
*   循环语句
*   控制语句

### 1.6.1 赋值语句

赋值语句用于将值赋给一个或多个变量。该值将存储在分配给变量的内存位置中。

`=` 是赋值运算符。

**语法**

```
variable_name = expression
```

首先，计算赋值运算符`( = )`右侧的`expression`，然后将结果赋给左侧的`variable_name`。

```python
pi = 3.14      # 将常量值 3.14 赋给变量 pi
radius = 5     # 将常量值 5 赋给变量 radius

# 将右侧表达式的值赋给变量 area
area = pi * radius * radius

print(area)
```

**输出**

```
78.5
```

#### (i) 多重赋值

Python 支持在单个语句中进行多重赋值。

```python
x, y, z = 10, 5.97, True

print(type(x), x)
print(type(y), y)
print(type(z), z)
```

**输出**

```
<class 'int'> 10
<class 'float'> 5.97
<class 'bool'> True
```

#### (ii) 同一值赋给多个变量

在单个语句中可以将相同的值赋给多个变量。

```python
sum = count = average = 0

# 所有三个变量都被赋予相同的值 0
print(sum, count, average)
```

**输出**

```
0   0   0
```

### 1.6.2 输入语句

输入语句用于在代码执行期间使用预定义的`input()`函数为变量赋值。

**语法**

```
variable_name = input("prompt")
```

`prompt`是语句执行时显示给用户的消息，并等待用户在提供的框中输入值。

**示例**

```python
num = input("Enter a value : ")

print('Data type & value of num : ', type(num), num)
```

**输出**

```
Enter a value : 10
Data type & value of num: <class 'str'> 10
```

从键盘输入的值被视为字符串。用户需要将值转换为所需的数据类型。

```python
num_str = input("Enter a value")
num_int = int(num_str)

print(type(num_str), type(num_int))
print(num_str, num_int)
```

**输出**

```
Enter a value123
<class 'str'> <class 'int'>
123   123
```

**赋值语句与`input()`函数的区别**

| **`input()`函数** | **赋值语句** |
| --- | --- |
| `input()`函数在每次执行时都会提示用户给出一个值。因此用户可以选择在每次执行时更改该值。 | 在每次执行赋值语句时，相同的值被赋给变量。 |




在单个 `input()` 函数中，可以使用 `split()` 函数来接受多个值。用于分割的定界符作为参数传递给 `split()`，并用引号括起来。默认的定界符是空格。

**示例**

```python
# 输入以空格分隔的多个值
num1, num2, num3 = input("Enter three values separated by space : ").split()
print(type(num1), num1)
print(type(num2), num2)
print(type(num3), num3)
```

**输出**

```
Enter values separated by space : 10 20 30
<class 'str'> 10
<class 'str'> 20
<class 'str'> 30
```

可以在 `split()` 函数中指定任意定界符。

**示例**

```python
num1, num2, num3 = input("Enter 3 values separated by comma : ").split(',')
print(type(num1), num1)
print(type(num2), num2)
print(type(num3), num3)
```

**输出**

```
Enter values separated by comma : 10,20,30
<class 'str'> 10
<class 'str'> 20
<class 'str'> 30
```

### 1.6.3 输出语句

输出语句使用 `print()` 函数在用户监视器/屏幕上显示值。

`print(*expressions, sep=None, end=None)`

| *expressions:* | 要在监视器上显示的表达式值。 |
| --- | --- |
| | 如果有多个表达式，用逗号分隔。 |
| | 每个表达式的值在显示前都会转换为字符串。 |
| *sep:* | 显示中多个值之间使用的分隔符。 |
| | 默认是空格。 |
| *end:* | 如何终止输出。默认是换行符 `\n`。 |

**示例**

```python
num = 5
# 显示字符串后跟变量的值
print("value of num = ", num)      # 显示多个值
```

**输出**

```
value of num = 5
```

1.  (i) 单个 `print()` 函数可以使用引号中的换行转义序列 `\n` 来显示多行内容。

    **示例**

    ```python
    num1, num2 = 50, 100
    print(" num1 = ", num1, "\n num2 = ", num2)
    ```

    **输出**

    ```
    num1 = 50
    num2 = 100
    ```

2.  (ii) 要在同行显示多个 `print()` 函数的输出，请将 `end` 参数值指定为空格。

    **示例**

    ```python
    # print() 函数中的 end 参数使光标保持在同一行
    print("Python ", end="")
    print("Programming")
    ```

    **输出**

    ```
    Python Programming
    ```

3.  (iii) 显示由指定 `sep` 参数值分隔的多个值。

    **示例**

    ```python
    # 显示由逗号分隔的多个值
    breadth, height = 5, 7
    area = 1/2 * breadth * height
    print(breadth, height, area, sep=',')
    ```

    **输出**

    ```
    5, 7, 17.5
    ```

### 1.6.4 条件语句

通常，程序的语句按顺序执行，称为顺序执行。但有时，程序需要根据条件跳过某些语句，这称为条件语句。

`if` 是 Python 的条件语句。

**语法**

`if` 语句的语法。`if` 块包含语句，后跟 `else` 语句。方括号中的部分是可选的。

*语句：* 一个或多个 Python 语句。

`if` 语句可以用于不同的格式。

1.  (i) 简单 `if` 语句：只有 `if 部分`，没有 `else 部分`。

    **示例**

    ```python
    x = int(input('Enter a number '))
    if x > 0:      # x > 0 是条件
        print(x, ' is positive')      # if 部分
    ```

    **输出**

    ```
    Enter a number 25
    25 is positive
    ```

2.  (ii) `if-else` 语句：同时存在 `if 部分` 和 `else 部分`。

    **示例**

    ```python
    a, b = input('Enter two values separated by space ').split()
    a, b = int(a), int(b)
    if a > b:
        print('Bigger value : ', a) # if 部分只有一条语句
    else:
        print('Bigger value : ', b) # else 部分只有一条语句
    ```

    **输出**

    ```
    Enter two values separated by space 20 56
    Bigger value: 56
    ```

    `if 部分` 和 `else 部分` 可以包含多条语句。

    **示例**

    ```python
    a, b = input('Enter two values separated by space').split()
    a, b = int(a), int(b)
    if a > b:      # if 部分有多条语句
        print('Bigger is : ', end="")
        print(a)
    else:      # else 部分只有一条语句
        print("Bigger is : ", b)
    ```

    **输出**

    ```
    Enter two values separated by space-16 54
    Bigger is: 54
    ```

3.  (iii) `嵌套 if`：一个 `if` 语句可以在其 `if 部分` 或 `else 部分` 内包含另一个 `if` 语句，称为 `嵌套 if`。

    **示例**

    ```python
    num = int(input("Enter a number "))
    if num > 0:
        print(num, " is positive")
    else:
        if num < 0:      # else 部分中的 if-else 语句
            print(num, " is negative")
        else:
            print("Number is zero")
    ```

    **输出**

    ```
    Enter a number -20
    -20 is negative
    ```

4.  (iv) `if-elif` 语句：`else` 和 `if` 可以合并为 `elif`。

    **示例**

    ```python
    num = int(input("Enter a number "))
    if num > 0:
        print(num, " is positive")
    elif num < 0:      # else 和 if 合并
        print(num, " is negative")
    else:
        print("Number is zero")
    ```

    **输出**

    ```
    Enter a number -20
    -20 is negative
    ```

5.  (v) 简写 `if-else`：当 `if 部分` 和 `else 部分` 只有一条语句时，`if` 和 `else` 可以写在一行。

    **示例**

    ```python
    a, b = input("Enter two values separated by space").split()
    a, b = int(a), int(b)
    big = a if a > b else b      # 单行 if-else
    print("Bigger is ", big)
    ```

    **输出**

    ```
    Enter two values separated by space-10 -35
    Bigger is -10
    ```

    **注意：** `if` 语句不能为空。

    ```python
    if a>b:
    ```

    **输出**

    ```
    File "<ipython-input-11-e9e6693e9174>", line 1
        if a>b:
           ^
    SyntaxError: unexpected EOF while parsing
    ```

    为避免错误，请使用 `pass` 语句。

    ```python
    if a>b:
        pass
    ```

    **示例**

    ```python
    a = int(input("Enter a value "))
    if a == 0:
        pass
    else:
        print(a, ' is non-zero')
    ```

    **输出**

    ```
    Enter a value 20
    20 is non-zero
    ```

### 1.6.5 循环语句

循环语句会重复执行一段代码块，直到满足指定条件或执行一定次数。Python 支持两种类型的循环语句。

1.  (i) `while` 循环，
2.  (ii) `for` 循环。

1.  (i) `while` 循环：只要*条件*为 `True`，循环中的代码块就会重复执行。一旦循环*条件*变为 `False`，控制权就会转移到循环之后的下一条语句。构成循环体的语句由缩进决定。

    **语法**

    `while` 循环的语法。从 1 到 n 的语句块构成循环体。

    **示例：** 显示 20 以内的奇数。

    ```python
    i=1
    while i<=20:      # 只要条件为真，循环就会执行
        print(i, end=' ')      # 此语句在循环内
        i += 2           # 此语句在循环内
    # 以下语句在循环外
    print("\nThis statement is outside the while loop")
    ```

    **输出**

    ```
    1 3 5 7 9 11 13 15 17 19
    This statement is outside the while loop
    ```



**注意：** 循环中的语句是根据缩进来确定的。

在上面的例子中，变量 `i` 被称为**循环控制变量**，它构成了循环的*条件*，即 `i` 的值决定了循环执行的次数。该变量必须在循环语句之前初始化，以避免产生错误。*条件*必须在循环体内更新，以避免无限循环。如果*条件*初始为假，则循环体将执行零次。

**示例**

```python
while j<=20 :       # loop is executed as long as condition is true
      print(j, end=' ')      # this statement is in the loop
      j += 2       # this statement is in the loop
# following statement is outside the loop
print("![$$\backslash $$](img/547372_1_En_1_Chapter_TeX_IEq51.png)nThis statement is outside the while loop")
```

**输出**

```
NameError       Traceback (most recent call last)
<ipython-input-8-d48965829e48> in <module>()
—-> 1 while j<=20 :
            # loop is executed as long as condition is true
      2 print(j, end=' ')       # this statement is in the loop
      3 j += 2       # this statement is in the loop
      4 print("![$$\backslash $$](img/547372_1_En_1_Chapter_TeX_IEq52.png)nThis statement is outside the while loop")
            # this is outside the loop
NameError: name 'j' is not defined
```

**控制语句**

`break` 和 `continue` 语句与*循环*语句结合使用。它们被称为控制语句，因为它们控制循环的执行。

`break` 语句用于退出当前循环语句。

`continue` 语句用于跳过循环的当前迭代，并继续下一次迭代。

与其他编程语言不同，Python 支持 **while-else** 语句。

![$$\boxed {\textbf{Syntax}}$$](img/547372_1_En_1_Chapter_TeX_IEq53.png)![](img/547372_1_En_1_Fige_HTML.png)

while-else 语句的语法。while 条件后跟包含一组语句的循环体。然后 else 语句紧随循环之后。

`while` 循环的 `else` 部分在循环正常终止时执行，即循环中未遇到 `break` 时。

**示例：** 检查给定的数字是否为质数。

```python
num = int(input("Enter number : "))
i= 2
while(i<=num//2):
   if num % i == 0:
      print(num, " is not prime")
      break
   i +=1
else:
   print(num, " is prime")
```

**输出**

```
Enter number : 23
23 is prime
```

**注意：** 与 `if` 语句类似，带有空语句块的 `while` 语句无论条件为真还是为假都会产生错误。

**示例**

```python
a , b = 10 , 5
while a>b:
```

**输出**

```
File "<ipython-input-15-00192042912f>", line 2
      while a>b :
      ![$$^\wedge $$](img/547372_1_En_1_Chapter_TeX_IEq54.png)
SyntaxError: unexpected EOF while parsing
```

上述错误可以通过在循环中使用 `pass` 语句来避免。

```python
a , b = 10 , 5
while a<b :
      Pass
```

**Range 函数**

Python 的 `range()` 函数根据指定的参数生成一个整数值序列。

![$$\boxed {\textbf{Syntax}}$$](img/547372_1_En_1_Chapter_TeX_IEq55.png)

```python
range(start, end, step)
```

序列从 `start` 值开始，以 `step` 值为增量，持续到 `end` 值（不包括 `end`）。

*   起始值是可选的。未指定时，默认值为 0。
*   步长值也是可选的。未指定时，默认值为 1。

`range()` 函数通常用于 `for` 循环。

#### 2. (ii)

### `for` 循环

`for` 循环遍历一个序列对象。迭代次数由序列对象中的项目数量决定。

![$$\boxed {\textbf{Syntax}}$$](img/547372_1_En_1_Chapter_TeX_IEq56.png)![](img/547372_1_En_1_Figf_HTML.png)

for 循环的语法。它遍历一个序列对象。迭代次数由序列对象中的项目数量决定。语句定义了循环体，后面跟着 else 语句。

`sequence_object` 可以是任何可迭代对象，如 `range()`、`list`、`tuple`、`dictionary`、`sets`、`strings`。在每次迭代中，`sequence_object` 的值按顺序分配给 `loop_control_variable`。

**示例 1：** 显示从 0 到 4 的数字。

```python
for i in range(5):      # default start value is 0 and step value is 1
   print(i, end=' ')
```

**输出**

```
0 1 2 3 4
```

**注意：** 未显示 5，因为结束值不包含在内。

**示例 2：** 显示 -5 和 4 之间的整数。

```python
for i in range(-5,5):       # default step value is 1
   print(i, end=' ')
```

**输出**

```
-5 -4 -3 -2 -1 0 1 2 3 4
```

**注意：** 未显示 5，因为结束值不包含在内。

**示例 3：** 显示列表的项目。

```python
for item in ['Red','Green','Blue','Black','White']:
   print(item, end=' ')
```

**输出**

```
Red Green Blue Black White
```

**注意：** Python 支持 `for-else` 语句。`else` 部分在循环正常退出时执行。

**示例**

```python
for i in range(-10, -20, -2):
      print(i, end=' ')
else:
      print("![$$\backslash $$](img/547372_1_En_1_Chapter_TeX_IEq60.png)nThis is else part of the for loop")
```

**输出**

```
-10 -12 -14 -16 -18
This is else part of the for loop
```

## 1.7 随机数

可以使用以下函数生成一个随机整数。

```python
randrange(start, end, step)
```

它根据指定的参数生成一个随机整数。要使用此函数，首先需要导入 `random` 模块。

```python
import random
```

**注意：** `start`、`end`、`step` 参数的含义与 `range()` 函数中的相同。

**示例 1：** 生成一个 0 到 4 之间的随机数。

```python
import random
# any one random number in the sequence 0,1,2,3,4
r1 = random.randrange(5)
print(r1)
```

**输出**

```
3
```

**示例 2：** 生成一个 5 到 19 之间、步长为 3 的随机数。

```python
# random number in the sequence 5,8,11,14,17
r3 = random.randrange(5,20,3)
print(r3)
```

**输出**

```
17
```

**示例 3：** 生成一个 -5 到 -14 之间、步长为 -3 的随机数。

```python
# random number in the sequence -5,-8,-11,-14
r3 = random.randrange(-5,-15,-3)
print(r3)
```

**输出**

```
-14
```

**练习**

1.  创建一个菜单，提供执行算术运算的选项。
2.  从用户处获取一个人的年龄，并显示该人是儿童（年龄 < 12）、青少年（年龄 < 18）、成人（年龄 < 50）还是老年人（年龄 >= 50）。
3.  给定一周中的某一天作为整数，显示该天的名称。假设星期日为 0。
4.  显示给定数字的各位数字之和。
5.  显示给定数字的最后一位和第一位数字。
6.  从用户处接收数字，直到输入 0 为止。求数字的总和。使用 `while` 循环。
7.  从用户处获取 N 名学生的成绩，并显示及格率。假设 50 分为及格分。
8.  给定以加仑为单位的水的体积，将其转换为升。
9.  给定时间和速度，求物体的加速度。
10.



# 2. 函数

A. Lakshmi Muddana 和 Sandhya Vinayakam
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系
A. Lakshmi Muddana（通讯作者） 邮箱：kapoor@anebooks.com
Sandhya Vinayakam 邮箱：sunil@anebooks.com

## 2.1 引言

当给定的问题规模较大或较为复杂时，通过将大问题分解为更小的子问题，可以更容易地找到解决方案。这种方法将为复杂问题带来简洁明了的解决方案。在编程语言中，子问题在 C 语言中实现为函数，在 C++/Java 中实现为方法，在 Pascal 中实现为过程，在 Fortran 中实现为子程序。类似地，Python 中的子问题通过函数来实现。

函数提供以下好处：

- **模块化**：将较大的程序划分为称为函数的更小单元。这种分解使得代码易于管理、调试，并提高了代码的可读性。
- **可重用性**：同一个函数可以使用不同的输入值多次调用。
- **减少代码重复。**
- **可共享性**：函数可以被共享并供他人使用。

例如：
给定 N 和 R，计算 N<sub>C<sub>R</sub></sub>的值。

该问题可以通过以下方式解决：
1. 编写一个函数来计算给定数字 N 的阶乘。
2. 使用这个阶乘函数，分别代入 N、R、N-R 的值计算 3 次，以得到 N<sub>C<sub>R</sub></sub>。

实现函数需要以下两个步骤：
1. 定义函数。
2. 调用/调用该函数。

### 函数定义

**语法**

一组语法代码。它包含函数体，其中包括`def`函数名、参数列表、冒号下的 n 条语句以及返回语句。

---

**复习题**

1.  以下代码的输出是什么？
    ```
    X = 20.56
    X = "Welcome Python"
    print(X)
    ```
    (a) 20.56
    (b) 报告错误
    (c) Welcome Python
    (d) 20.56 Welcome Python

2.  以下代码的输出是什么？
    ```
    pi = 3.14
    print(Pi)
    ```
    (a) `NameError: name "Pi" is not defined`
    (b) 3.14
    (c) Pi 是保留字
    (d) 需要导入 math 模块才能使用 pi

3.  以下代码的输出是什么？
    ```
    S = bool("Hello ")
    A = bool(0)
    print(S and A)
    ```
    (a) True
    (b) Hello
    (c) False
    (d) 报告错误

4.  以下代码的输出是什么？
    ```
    x = 50
    print(x << 2)
    ```
    (a) 12.5
    (b) 100
    (c) 200
    (d) 25

5.  以下代码的输出是什么？
    ```
    print(200 >> 3)
    ```
    (a) 100
    (b) 50
    (c) 400
    (d) 25

6.  以下代码的输出是什么？
    ```
    x = 10
    y = 15
    print(x & y)
    ```
    (a) True
    (b) 10
    (c) 5
    (d) 25

7.  以下代码的输出是什么？
    ```
    A, B = 30 , 12
    print(A//B)
    ```
    (a) 2.5
    (b) 2
    (c) 无效运算符
    (d) 2.0

8.  以下代码的输出是什么？
    ```
    X = -2.5
    print(bool(X))
    ```
    (a) True
    (b) False
    (c) -2.5
    (d) 报告错误

9.  以下代码的输出是什么？
    ```
    print(-10 % 3)
    ```
    (a) -1
    (b) 1
    (c) 2
    (d) -2

10. 以下代码的输出是什么？
    ```
    print( 10 % -3 )
    ```
    (a) -1
    (b) 1
    (c) 2
    (d) -2

11. 以下代码的输出是什么？
    ```
    product = 1
    for i in range(5):
          product *= i
    print(product)
    ```
    (a) 0
    (b) 120
    (c) 报告错误
    (d) 13

12. 单词 *Python* 显示了多少次？
    ```
    for i in range(5):
       for j in range(1,5):
          print("Python ", end=" ")
    ```
    (a) 5
    (b) 25
    (c) 10
    (d) 20

13. 循环重复了多少次？
    ```
    A = 10
    while A:
       print(A)
       A -= 2
    ```
    (a) 5
    (b) 6
    (c) 无限次
    (d) 10

14. 以下代码的输出是什么？
    ```
    S = 0
    while S :
       print("Hello")
    else:
       print("Bye")
    ```
    (a) Hello
    (b) Bye
    (c) 报告错误
    (d) 0

15. 以下代码的输出是什么？
    ```
    import random
    x = random.randrange(-5,1)
    print(x)
    ```
    (a) -2
    (b) 0
    (c) -5
    (d) 以上任意一个

16. ————在 Python 中指定一个代码块。
    (a) 括号
    (b) Begin-End
    (c) 缩进
    (d) 引号

17. 以下哪项是 Python 中无效的循环语句？
    (a) for
    (b) while
    (c) for-else
    (d) do while

18. 以下代码的输出是什么？
    ```
    a,b,c=5,True,0
    if a and b or c:
          print("Yes")
    else:
          print("No")
    ```
    (a) Yes
    (b) No
    (c) 报告错误
    (d) True

19. 以下代码的输出是什么？
    ```
    if -3:
          print("True")
    else:
          print("False")
    ```
    (a) True
    (b) No
    (c) 报告错误
    (d) False

20. 以下代码的输出是什么？
    ```
    c1 = 10+5j
    c2=5
    print(c1+c2)
    ```
    (a) 报告错误
    (b) 15+5j
    (c) 15j + 5
    (d) 10 +10j

© 作者 2024
A. L. Muddana, S. Vinayakam
*Python for Data Science*
[`doi.org/10.1007/978-3-031-52473-8_2`](https://doi.org/10.1007/978-3-031-52473-8_2)



`def` 是一个关键字。构成函数的语句被称为函数体。输入值通过可选的参数提供给函数。当指定多个参数时，它们用逗号分隔。这些参数也被称为形参。函数体中计算的值可以通过可选的 `return` 语句传递回调用者。执行 `return` 语句会终止函数执行，并将控制权交还给调用者。

## 2.1 函数调用/函数调用

调用函数会使用函数调用中传递的参数来执行函数体。这些参数也被称为实参或实际参数。

![语法](img/547372_1_En_2_Chapter_TeX_IEq8.png)

`function_name( arguments )`

**示例：** 使用 `input` 函数获取用户姓名并问候他。

**函数定义**

```python
def display(name):
   print("Hello ", end=" ")
   print(name)
```

**函数调用**

```python
S = input("What is your name: ") # 获取用户名
display(S)      # 函数调用
```

**输出**

```
What is your name: Arjun
Hello Arjun
```

函数体可以包含一个 `return` 语句。`return` 语句中指定的值会传递回调用点。

**示例：** 计算数字阶乘的函数。

```python
def factorial(num):   # num 是函数的参数
   product = 1
   for i in range(1,num+1):
      product *= i
   # 以下函数将 product 的值返回给调用者
   return product
```

**函数调用**

```python
print(factorial(5))
```

**输出**

```
120
```

**注意：** 函数调用等价于其返回的值。因此，函数调用被用在 `print()` 中以显示返回的值。在上面的例子中，`num` 是形参，5 是实参。

## 2.2 函数的属性

**属性 1：** 实参可以是常量、变量或表达式。

**示例**

```python
x = int(input("Enter a number : "))
print(factorial(x))   # 这里实参是一个变量
print(factorial(x + 3 ))   # 这里实参是一个表达式
```

**输出**

```
Enter a number: 3
6
720
```

函数的主要优势是**可重用性**，即一个函数可以使用不同的参数值被调用任意多次。

**示例：** 求 ![$$N_{C_R}$$](img/547372_1_En_2_Chapter_TeX_IEq9.png) 的值

```python
n = int(input("Enter the value of n : "))
r = int(input("Enter the value of r : "))
# 以下语句调用了函数 3 次
ncr = factorial(n) / (factorial(r) * factorial(n - r))
print("ncr = ", ncr)
```

**输出**

```
Enter the value of n : 5
Enter the value of r : 3
ncr = 10.0
```

在上面的例子中，函数 `factorial()` 被调用了三次。

**属性 2：** 一个函数可以有多个参数。返回值可以是常量、变量或表达式。

**示例：** 计算 ![$$N_{C_R}$$](img/547372_1_En_2_Chapter_TeX_IEq10.png) 的函数

```python
def ncr(n,r):    # 多个参数 n, r
   # 以下 return 语句指定了一个表达式
   return factorial(n) / (factorial(r) * factorial(n-r))
```

**函数调用**

```python
print(ncr(n,r))
```

**输出**

```
10.0
```

**属性 3：** 函数参数是可选的，`return` 语句也是可选的。

**示例**

```python
# 没有参数且没有返回值的函数
def circle(): # 没有形参
   radius = float( input("Enter radius : ") )
   area = 3.14 * radius * radius
   circum = 2 * 3.14 * radius
   print(area, circum )
```

**函数调用**

```python
circle()
```

**输出**

```
Enter radius : 7
153.86, 43.96
```

**属性 4：** 函数可以有多个 `return` 语句。

**示例**

```python
# 具有多个 return 语句的函数
def grade(marks):
   if marks>=90 :
      return "Grade A"
   elif marks >= 80 :
      return "Grade B"
   elif marks>=70 :
      return "Grade C"
   elif marks>= 60 :
      return "Grade D"
   else :
      return "Grade E"
```

**函数调用**

```python
print(grade(65))
print(grade(89))
print(grade(40))
```

**输出**

```
Grade D
Grade B
Grade E
```

**注意：** 函数执行在执行任何一个 `return` 语句后即终止。

**属性 5：** 一个函数可以返回多个值。这些值以元组的形式返回。

**示例：** 给定半径，显示圆的面积和周长。

```python
# 具有多个返回值的函数
def circle(radius):   # 一个形参
   area = 3.14 * radius * radius
   circum = 2 * 3.14 * radius
   return area, circum   # 2 个返回值
```

**函数调用**

```python
circle(7)
```

**输出**

```
(153.86, 43.96)
```

## 2.3 参数映射

将实参映射到形参有三种方式。

### (i) 位置参数

实参和形参通过它们的位置进行映射。

**示例：** 给定本金、期限和利率，计算单利。

```python
def simple_interest(P,T,R):
   SI = (P * T * R) /100
   return SI
```

**函数调用**

```python
simple_interest( 2000, 3, 25 )
```

**输出**

```
1500.0
```

在上面的函数调用中，实参 2000 对应 `P`，3 对应 `T`，25 对应 `R`。

### (ii) 关键字参数

通过在函数调用中指定形参名称来完成映射。因此，实参可以以任何顺序出现，不必遵循位置。参数名称被称为关键字，因此得名关键字参数。

**函数调用**

```python
# 使用参数名称分配实参值
print(simple_interest(T = 4, R = 25, P=2000) )
```

**输出**

```
2000.0
```

### (iii) 默认参数

可以在函数定义中为参数分配默认值，称为默认参数。这样的参数值不需要在函数调用中指定。如果未指定，则采用函数定义中给出的默认值。如果指定了实参，则采用指定的值，忽略默认值。

**示例：** 给定本金、期限和利率，计算单利。

```python
# T 的默认值为 1，R 的默认值为 10。
def simple_interest(P,T=1,R=10):
   SI = (P * T * R) /100
   return SI
```

**函数调用**

```python
print(simple_interest(2000)) # T 和 R 使用它们的默认值
print(simple_interest(2000,2)) # R 使用默认值 10
# 这里所有三个参数都使用指定的值
print(simple_interest(2000,2, 20))
```

**输出**

```
200.0
400.0
800.0
```

默认参数可以从最后一个开始向前指定。非默认参数不能放在默认参数之间。

**示例：** 给定本金、期限和利率，计算单利。

```python
# T 的默认值为 1，R 的默认值为 10。
def simple_interest(P=100,T,R=10):
   SI = (P * T * R) /100
   return SI
```

**错误**

```
File "<ipython-input-30-e0a1f38e1eb1<", line 2
   def simple_interest(P=100,T,R=10):
      ![$$^{\wedge }$$](img/547372_1_En_2_Chapter_TeX_IEq11.png)
SyntaxError: non-default argument followsdefault argument
```

## 2.4 参数传递机制

实参值以两种方式传递给形参：(i) 按值传递和 (ii) 按引用传递。

### (i) 按值传递

当参数按值传递时，实参的值被复制到形参变量中。因此，在函数体内对它们进行的更改不会反映回调用者。不可变对象（如字符串、元组）是按值传递的。

**示例：** 在函数中更新参数。

```python
def pass_value(x):
   x = "Hello " + x   # x 在这里被修改
```



print("Inside the function definition : ", x)

**函数调用**![](img/547372_1_En_2_Figb_HTML.png)

一组用于函数调用的程序代码。它包含一个变量 `s`，用于在函数调用前输入一个字符串。`s` 被传递给函数，在函数调用时传递下划线值。函数调用后打印 `s`。

**输出**

```
Enter string: Arjun

Inside the function definition: Hello Arjun

After function call: Arjun
```

2.  (ii)

    **按引用传递：** 当参数按引用传递时，形式参数和实际参数成为别名并指向同一内存位置。因此，在函数内部对形式参数所做的更改会反映回调用者。像列表、集合和字典这样的可变对象是按引用传递的。在后续章节讨论可变对象时将给出示例。

## 2.5 递归函数

N 的阶乘定义为

*   **方法 1：** 迭代法

    N! = N * (N-1) * (N-2) * ![$$\ldots $$](img/547372_1_En_2_Chapter_TeX_IEq12.png) * 1

*   **方法 2：** 递归法

    阶乘也可以定义为

    N! = N * (N-1)!

    这里阶乘是用它自身来定义的，称为***递归***定义。

1.  (i)

    以下是使用*迭代法*的 Python 函数。

    ```python
    def factorial(N):
       product = 1
       for i in range(1,N+1):
          product *= i
       return product
    ```

    上述函数使用循环来计算阶乘，称为迭代法。

2.  (ii)

    以下是使用*递归法*的 Python 函数。

    ```python
    def factorial(N):
       if N==0 :   # 终止条件
          return 1
       else:
          return N * factorial(N-1)      # 函数调用自身
    ```

    上述函数被称为递归函数，因为它调用了自身。

    在递归函数定义中，应该有一个条件来停止调用自身。这样的条件称为**终止条件**。如果递归函数不包含终止条件，函数将无限地调用自身，控制权将无法从函数中退出。

    **使用方法 2 的函数调用：**

    ```python
    X = int(input("Enter a positive integer : "))
    factorial(X)
    ```

    **输出**

    ```
    Enter a positive integer : 5
    120
    ```

![](img/547372_1_En_2_Figc_HTML.png)

输出页面的 4 个截图。每个截图都包含帧和对象。全局帧包含 `factorial N`，并使用循环来计算正整数的阶乘。对于整数 5，第一次、第二次和第三次返回后的返回值分别为 N = 2 时的 2，N = 3 时的 6，以及 N = 4 时的 24。

![](img/547372_1_En_2_Figd_HTML.png)

输出页面的 2 个截图。每个截图都包含帧和对象。全局帧包含 `factorial N`，并使用循环来计算正整数的阶乘。第四次返回后，返回值为 N = 5 时的 120，最终输出为，5 的阶乘 = 120。

**递归函数的优点：**

![$$\bullet $$](img/547372_1_En_2_Chapter_TeX_IEq13.png)

递归函数编写简单。

![$$\bullet $$](img/547372_1_En_2_Chapter_TeX_IEq14.png)

它需要的代码更少。

**递归函数的缺点：**

![$$\bullet $$](img/547372_1_En_2_Chapter_TeX_IEq15.png)

在递归调用期间，未完成的操作值必须存储，直到达到终止条件。它使用栈数据结构来存储/压入这些值。因此，栈需要额外的内存。

![$$\bullet $$](img/547372_1_En_2_Chapter_TeX_IEq16.png)

一旦达到终止条件，存储在栈上的值必须被检索/弹出以完成操作。在栈上存储和检索操作需要额外的时间。因此，与迭代函数相比，递归函数需要更多的执行时间。

## 2.6 Lambda 函数

Lambda 函数是微小的函数，其主体只能包含一个语句或表达式。该函数没有名称，因此也称为匿名函数。

**函数定义**

`variable` = **lambda** `formal_parameters: expression`

**lambda** 是一个关键字。

***表达式***可以包含 `formal_parameters`。`expression` 的值被赋给 `variable`。

**函数调用**

`variable(actual_parameters)`

**示例：** 给定半径，求圆的面积。

```python
# 以半径为参数的 Lambda 函数
circle_area = lambda radius : 3.14 * radius * radius
```

**函数调用**

```python
circle_area(7)   # 调用 lambda 函数
```

**输出**

```
153.86
```

Lambda 函数可以有零个或多个参数。

**示例：** 给定两个点，求欧几里得距离。

```python
# 具有多个参数的 Lambda 函数
dist = lambda x1, y1, x2, y2 : math.sqrt( (x2-x1)**2 + (y2-y1)**2)
```

**函数调用**

```python
dist(2,2,5,5)       # 调用 Lambda 函数
```

**输出**

```
4.242640687119285
```

**示例：** 求 10 的对数值。

```python
# 零个参数的 Lambda 函数
x = lambda : math.log(10)
```

**函数调用**

```python
x()   # 调用无参数的 lambda 函数
```

**输出**

```
2.302585092994046
```

**练习**

***编写程序，使用函数，完成以下任务***

1.  1.

    显示给定数字的乘法表。

2.  2.

    生成指定范围内的质数。

3.  3.

    显示给定数字之前的斐波那契数。

4.  4.

    求两个给定数字的最小公倍数。

5.  5.

    求给定两个数字的最大公约数。

6.  6.

    显示给定数字的反转。

7.  7.

    检查给定数字是否为完全数。

8.  8.

    求级数 1 / 1! + 2 / 2! + 3 / 3! + ![$$\ldots $$](img/547372_1_En_2_Chapter_TeX_IEq17.png) 的和。

***编写递归函数，完成以下任务***

1.  1.

    求前 N 个自然数的和。

2.  2.

    求数字各位数之和。

3.  3.

    显示两个指定数字之间的 3 的倍数。

4.  4.

    求两个给定数字的最大公约数。

5.  5.

    求第 n 个斐波那契数。

6.  6.

    检查给定数字是否为质数。

7.  7.

    给定十进制数，将其转换为二进制。

***编写 Lambda 函数，完成以下任务***

1.  1.

    求给定 x 值的 sigmoid 值。

2.  2.

    检查给定数字是否能被 7 和 5 整除。

3.  3.

    求给定直线的斜率。

4.  4.

    将温度从摄氏度转换为华氏度。

5.  5.

    求复利。

6.  6.

    求直角三角形的面积。

7.  7.

    求给定范围内数字的和。

***复习题***

1.  (1)

    以下代码的输出是什么？

    ```python
    def test_fun(a, b=5, c=10):
       return a+b+c

    print(test_fun(20, 1))
    ```

    1.  (a)

        35

    2.  (b)

        15

    3.  (c)

        31

    4.  (d)

        产生错误

2.  (2)

    以下代码的输出是什么？

    ```python
    def test_fun(x=4,y):
       print(x+y)

    test_fun(-3)
    ```

    1.  (a)

        1

    2.  (b)

        -1

    3.  (c)

        7

    4.  (d)

        产生错误

3.  (3)

    以下代码的输出是什么？

    ```python
    f = lambda a, b : a % b
    print(f(10, 3))
    ```

    1.  (a)

        1

    2.  (b)

        3

    3.  (c)

        3.33

    4.  (d)

        产生错误

4.  (4)

    以下代码的输出是什么？

    ```python
    def test_fun(radius):
       print(radius, end=' ')
       print(3.14*radius*radius, end=' ')

    print(test_fun(10))
    ```

    1.  (a)

        10 314.0

    2.  (b)

        10 314.0 None

    3.  (c)

        10 3.14

    4.  (d)

        产生错误

5.  (5)

    以下代码的输出是什么？

    ```python
    def rec_fun(n):
       if n<=5:
          return
       else :
          return n * (n-1)
    ```



# 3. 字符串

A. Lakshmi Muddana 和 Sandhya Vinayakam

印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

A. Lakshmi Muddana（通讯作者） 邮箱：kapoor@anebooks.com
Sandhya Vinayakam 邮箱：sunil@anebooks.com

字符是编写代码时使用的符号。由于计算机只能存储和处理二进制数据，这些字符会被转换成一种称为编码的二进制形式。二进制数据再次被转换回字符形式以呈现给用户，这个过程称为解码。ASCII 和 Unicode 是流行的编码方法。

字符串是用单引号或双引号括起来的字符序列。它是一种序列数据类型，可以通过其索引访问各个字符。Python 不支持字符数据类型。引号中的单个字符也被视为长度为一的字符串。`String` 对象是不可变的，即一旦创建，就不能修改。但是，它可以被赋值给另一个字符串变量。

字符串对象用于自然语言处理、搜索引擎、聊天机器人、信息检索系统等。

## 3.1 创建字符串对象

字符串对象是字符集中字符的序列。字符集包括字母、数字、运算符、分隔符、特殊字符等。

### (i) 创建空字符串对象

空字符串对象可以通过两种方式创建：

(a) 使用空引号（单引号或双引号）。

(b) 使用字符串类 `str`。

**示例**

```python
# 使用单引号创建空字符串
s1 = ' '
print("s1 的数据类型：", type(s1))
print("字符串 s1：", s1)

# 使用 str 类创建空字符串
s2 = str()
print("s2 的数据类型：", type(s2))
print("字符串 s2：", s2)
```

**输出**

一个输出页面的截图。它显示了 `s1` 和 `s2` 的数据类型为字符串类。类构造函数包括框架和对象。全局框架包括带有空字符串的 `s1` 和 `s2`。

### (ii) 创建非空字符串对象

非空字符串对象可以通过将字符序列用单引号或双引号括起来创建，然后可以将其赋值给一个变量。

**示例**

```python
# 用双引号括起来的字符串
s1 = "Hello World"

# 用单引号括起来的字符串
s2 = 'Hello World'

print("s1 的数据类型：", type(s1))
print("字符串是：", s1)
print("s2 的数据类型：", type(s2))
print("字符串是：", s2)
```

**输出**

一个输出页面的截图。它显示了 `s1` 和 `s2` 的数据类型及其对应的字符串 "Hello World"。类构造函数包括框架和对象。全局框架包括带有 "Hello World" 的 `s1` 和 `s2`。

### (iii) 创建多行字符串

如果字符串跨越多行，则需要用三引号（单引号或双引号）括起来。

**示例**

```python
# 多行字符串
s = '''Python 支持
用三引号括起来的
多行字符串
可以是单引号或双引号
'''
print(s)
```

**输出**

```
Python 支持
用三引号括起来的
多行字符串
可以是单引号或双引号
```

### 字符串中的转义序列

当字符串用单引号括起来时，如果字符串本身包含单引号作为其字符之一，则需要在其前面加上转义字符反斜杠 `\`。

如果字符串用单引号括起来，而字符串本身包含双引号，则不需要转义字符。

当字符串用双引号括起来时，同样的规则适用。

**示例**

```python
# 单引号字符串中的双引号文本
s = 'Python 是 "面向对象" 语言'
print(s)

# 双引号字符串中的单引号文本
s = "Python 是 '面向对象' 语言"
print(s)

# 相同类型的引号需要转义字符
s = "Python 是 \"面向对象\" 语言"
print(s)
```

**输出**

```
Python 是 "面向对象" 语言
Python 是 '面向对象' 语言
Python 是 "面向对象" 语言
```

字符串上的 `len()` 函数返回字符串中的字符数，包括空格。

**语法**

```
len(string_object)
```

**示例**

```python
### len() 函数
s1 = 'Hello How are you?'
print("s1 中的字符数：", len(s1))
```

**输出**

```
s1 中的字符数：18
```

## 3.2 访问字符串对象

字符串对象作为一种序列数据类型，其字符可以通过索引访问。索引也称为下标。

### (i) 索引

字符串的各个字符通过称为索引的索引访问。索引范围从零到（长度-1）。也可以使用负索引，它指的是从字符串末尾开始的字符。最后一个字符的索引是 `-1`，倒数第二个字符是 `-2`，依此类推。

**语法**

```
string_object[index]
```

字符串 "Hello Hai!" 的索引值如图 3.1 所示。

**示例**

```python
# 索引
s1 = 'Hello How are you?'

# 访问第一个字符
print("第一个字符是：", s1[0])

# 访问最后一个字符
print("最后一个字符是：", s1[-1])

# 访问倒数第三个字符
print("倒数第三个字符是：", s1[-3])
```

**输出**

```
第一个字符是：H
最后一个字符是：?
倒数第三个字符是：o
```



## 3.2 切片

一个表格有一列标题为“字符串”，包含字符 H、e、l、l、o、空字符串、H、a、i 和感叹号。其对应的正索引为 0 到 9，负索引为 -10 到 -1。

图 3.1

索引字符串

## (ii) 切片

可以通过指定起始索引、结束索引和步长值来提取字符串的子字符串。此操作称为切片。结束索引不包含在内，即结束索引处的字符不包含在子字符串中。

![语法](img/547372_1_En_3_Chapter_TeX_IEq8.png)

`string_object[start:stop:step]`

`stop` 的默认值是字符串的末尾。

`start` 的默认值是字符串的开头。

`step` 的默认值是 1。

### 示例

```python
# 切片
str1 = 'Hello How are you?'
print("前三个字符 : ", str1[:3])
print("后三个字符 : ", str1[-3:])
print("索引 2 到 7 的字符 : ", str1[2:8])
print("交替字符 : ", str1[::2])
print("反转字符串 : ", str1[::-1])
```

##### 输出

```
前三个字符 : Hel
后三个字符 : ou?
索引 2 到 7 的字符 : llo Ho
交替字符 : HloHwaeyu
反转字符串 : ?uoy era woH olleH
```

**注意 1：** 索引或切片不会修改原始字符串。

```python
print("字符串的字符: ", s1)
```

##### 输出

```
字符串的字符: Hello How are you?
```

**注意 2：** 指定超出范围的索引会产生错误。

```python
print(str1[20])
```

##### 输出

```
IndexError                Traceback (most recent call last)
<ipython-input-10-c9c04a693aa6> in <module>()
----> 1 print(str1[20])
IndexError: string index out of range
```

# 3.3 字符串操作

字符串对象是不可变的，即一旦创建，对象就不能被更改或修改。因此，不允许对字符串进行添加、删除和修改元素等操作。但是，可以删除整个字符串，这将在后续章节中讨论。

### 示例

```python
# 更改一个字符
s1 = 'Hello How are you?'
s1[3] = 'L'
```

##### 输出

```
TypeError                Traceback (most recent call last)
<ipython-input-19-b8ded2f6c70b> in <module>()
      1 S1 = 'Hello How are you?'
----> 2 S1[3] = 'L'
TypeError: 'str' object does not support item assignment.
```

## (i) 字符串连接

连接两个或多个字符串。可以通过多种方式完成。

### (a) 使用 + 运算符

通过连接字符串操作数返回一个新字符串。

### (b) 使用 `join(string_list)` 方法。

需要将字符串参数指定为列表。

通过连接 `string_list` 中的字符串返回一个新字符串。

### 示例

```python
# 字符串连接
s1 = 'Python'
s2 = ' Programming'
s3 = ' is fun'
print('使用 + 运算符连接 : ', s1 + s2 + s3)
# 使用 join() 方法连接
print('使用 join 方法连接 : ', ' '.join([s1, s2, s3]))
```

##### 输出

```
使用 + 运算符连接 : Python Programming is fun
使用 join 方法连接 : Python Programming is fun
```

## (ii) 重复运算符 *

连接同一字符串的多个副本。

`string_object * number_repetitions`

返回一个新的字符串对象。

### 示例

```python
str1 = 'Hello '
print(str1 * 3)
```

##### 输出

```
Hello Hello Hello
```

## (iii) 成员测试

`in` 运算符检查子字符串是否存在于给定字符串中。

`sub_string in string_object`

返回 `True` 或 `False`。

### 示例

```python
# 使用 in 运算符进行成员测试
s = 'Python programming is simple'
print('programming' in s)
```

##### 输出

```
True
```

# 3.4 字符串方法

Python 在字符串对象上提供了许多方法来执行不同的操作。常用的方法有

## (i) `string_object.lower()`

返回一个新字符串，其中所有字符都转换为小写。

## (ii) `string_object.upper()`

返回一个新字符串，其中所有字符都转换为大写。

## (iii) `string_object.capitalize()`

返回一个新字符串，其中只有第一个字符大写。

## (iv) `string_object.title()`

通过将每个单词的第一个字符大写返回一个新字符串。

## (v) `string_object.casefold()`

比较字符串时忽略大小写。

### 示例

```python
str1 = "programming with python"
print("将所有字符大写 : ", str1.upper())
print("仅将第一个字符大写 : ", str1.capitalize())
print("将每个单词的第一个字符大写 : ", str1.title())
```

##### 输出

```
将所有字符大写 : PROGRAMMING WITH PYTHON
仅将第一个字符大写 : Programming with python
将每个单词的第一个字符大写 : Programming With Python
```

## (vi) `string_object.isdigit()`

如果字符串仅包含数字则返回 `True`，否则返回 `False`。

## (vii) `string_object.isalpha()`

如果字符串仅包含字母则返回 `True`，否则返回 `False`。

## (viii) `string_object.isalnum()`

如果字符串包含字母或数字则返回 `True`，否则返回 `False`。

### 示例

```python
str1 = "123"
print('str1 是否仅包含数字 ?: ', str1.isdigit())
print('str1 的所有字符都是字母吗?: ', str1.isalpha())
str2 = "12A"
print('str2 的所有字符都是字母或数字吗?:', str2.isalnum())
```

##### 输出

```
str1 是否仅包含数字 ?: True
str1 的所有字符都是字母吗?: False
str2 的所有字符都是字母或数字吗?: True
```

## (ix) `string_object.split(delimiter)`

使用指定的 `delimiter` 将字符串分割成子字符串。

默认的 `delimiter` 是空格。

返回子字符串列表。

### 示例

```python
s1 = "programming is fun"
print("按空格分割的子字符串列表: ", s1.split())
s2 = "python: C++: Java"
print("按冒号分割的子字符串列表: ", s2.split(':'))
s3 = "ram@gmail.com"
print("按 @ 分割的子字符串列表: ", s3.split('@'))
```

##### 输出

```
按空格分割的子字符串列表: ['programming', 'is', 'fun']
按冒号分割的子字符串列表: ['python', ' C++', ' Java']
按 @ 分割的子字符串列表: ['ram', 'gmail.com']
```

## (x) `strip()` 方法

`strip()` 方法删除字符串中的前导和尾随空格。

`string_object.strip()`

### 示例

```python
# 删除前导和尾随空格
s1 = " Hello , How are you? "
print(s1.strip())
```

##### 输出

```
Hello, How are you?
```

## (xi) `string_object.replace(arg1, arg2)`

通过将 `string_object` 中的 `arg1` 替换为 `arg2` 返回一个新字符串。

但原始字符串不会改变，因为字符串对象是不可变的。

### 示例

```python
# 替换字符
s = "Good Morning"
print("将 o 替换为 # : ", s.replace('o', '#'))
print("替换为子字符串 : ", s.replace('Morning', 'Evening'))
print("替换后的字符串 : ", s)
```

##### 输出

```
将 o 替换为 # : G##d M#rning
替换为子字符串 : Good Evening
替换后的字符串 : Good Morning
```

## (xii) `string_object.startswith(prefix)`, `string_object.endswith(suffix)`

根据 `string_object` 是否以指定的 `prefix` 或 `suffix` 字符串开头或结尾返回布尔值。

### 示例

```python
s1 = 'Hi, I am Good'
print('字符串是否以 Hi 开头: ', s1.startswith('Hi'))
print('字符串是否以点结尾: ', s1.endswith('.'))
```

##### 输出

```
字符串是否以 Hi 开头: True
字符串是否以点结尾: False
```

## (xiii) `string_object.count(sub_string, start, end)`

返回 `sub_string` 在 `string_object` 中的出现频率。

搜索从起始索引开始，到结束索引-1 停止。

`start` 和 `end` 参数是可选的。`start` 的默认值是 0，`end` 的默认值是最后一个索引。

### 示例

```python
s = 'Hi, How are you? How do you do'
print('字符串中 "How" 的计数: ', s.count('How'))
print('第 10 个索引后 "How" 的计数: ', s.count('How', 10))
print('第 10 到 15 个索引之间 "How" 的计数:', s.count('How', 10, 15))
```

##### 输出



字符串中 "How" 的计数：2

第 10 个索引之后 "How" 的计数：1

第 10 到第 15 个索引之间 "How" 的计数：0

(xiv)

`string_object.find(sub_string)`

返回 `sub_string` 在 `string_object` 中出现的最低索引。如果未找到，则返回 -1。

**示例**

```python
s = 'Hi, How are you? How do you do'

print('First occurrence of "How" in the string: ', s.find('How'))

print('First occurrence of "how" in the string: ', s.find('how'))
```

**输出**

```
First occurrence of "How" in the string: 4

First occurrence of "how" in the string: -1
```

(xv)

`string_object.format(arg1, arg2, ..)`

`string_object` 包含文本以及指定为 `{   }` 的占位符。

`arg1, arg2`... 是其值将被插入占位符的参数。

返回格式化后的字符串对象。

参数到占位符的映射可以按如下方式完成：

(a)

**位置格式化**：参数和占位符按其位置进行映射。

(b)

**基于索引的格式化**：占位符包含参数的索引。参数的相应值被插入到占位符中。

(c)

**关键字格式化**：参数名称被称为关键字。这些关键字在占位符内指定，其中相应的值被替换。

**示例**

```python
name = input('Enter your name : ')

mail_id = input('Enter mail Id : ')

x = 'Dear { }, received your mail id { }'.format(name, mail_id)

print('Positional formatting :', x)

y = 'Dear {1},received your mail id {0}'.format(mail_id, name)

print('Index based formatting:', y)

z = 'Dear {nm},received your mail id {m}'.format(m=mail_id, nm=name)

print('Keyword formatting:', z)
```

**输出**

```
Enter your name: Arjun

Enter mail Id: arjun@gmail.com

Positional formatting : Dear Arjun, received your mail id arjun@gmail.com

Index based formatting: Dear Arjun, received your mail id arjun@gmail.com

Keyword formatting: Dear Arjun, received your mail id arjun@gmail.com
```

可以通过指定数据类型和精度来格式化数值。该值将四舍五入到指定的小数位数。

**示例**

```python
item = 'Apple'

price = 55.98

print('price of { } is {:.1f} '.format(item, price))
```

**输出**

```
price of Apple is 56.0
```

## 3.5 遍历字符串对象

由于字符串对象是序列数据类型，可以使用 `for` 循环遍历其元素。

**示例**

```python
# Iterating through string

s = 'Python programming is simple'

print('Accessing each character : ')

for i in s:

    print(i, end=' ')

print('![$$\backslash $$](img/547372_1_En_3_Chapter_TeX_IEq9.png)Accessing each word : ')

for i in s.split():

    print(' ', i)
```

**输出**

```
Accessing each character :

P y t h o n p r o g r a m m i n g i s s i m p l e

Accessing each word :

   Python

   programming

   is

   simple
```

## 3.6 类型转换

字符串对象可以转换为其他数据类型。

![$$\boxed {\textbf{Syntax}}$$](img/547372_1_En_3_Chapter_TeX_IEq10.png)

`new_data_type(String_object)`

(i)

字符串对象可以转换为列表、元组、集合对象。字符串的每个字符都被视为新对象中的一个元素。

**示例**

```python
s1 = "Python"

print("String to List: ", list(s1))

print("String to Tuple: ", tuple(s1))

print("String to set: ", set(s1))
```

**输出**

```
String to List: ['P', 'y', 't', 'h', 'o', 'n']

String to Tuple: ('P', 'y', 't', 'h', 'o', 'n')

String to set: {'P', 'o', 'y', 'n', 't', 'h'}
```

(ii)

字符串对象可以转换为布尔数据类型。任何非空字符串为 **True**，空字符串为 **False**。

**示例**

```python
# String to boolean

s1 = 'Python'

s2 = ''

print('Non-empty string to boolean : ', bool(s1))

print('Empty string to boolean : ', bool(s2))
```

**输出**

```
Non-empty string to boolean: True

Empty string to boolean: False
```

(iii)

字符串对象可以转换为 int、float 或 complex 数据类型，前提是字符串中的字符在相应数据类型中是允许的。

**示例**

```python
# string to numeric data types

s1 = "123"

i = int(s1)

print("Data type and value of i : ", type(i), i)

s2 = "3.14"

f = float(s2)

print("Data type and value of f : ", type(f), f)

s3 = "3-5j"

c = complex(s3)

print("Data type and value of c : ", type(c), c)
```

**输出**

```
Data type and value of i: <class 'int'> 123

Data type and value of f: <class 'float'> 3.14

Data type and value of  c: <class 'complex'> (3-5j)
```

**练习**

1.  编写一个函数来计算多行字符串中的单词数和行数。

2.  编写一个函数来计算字符串中的元音字母数量。

3.  编写一个函数来计算字符串中的冠词数量。

4.  编写一个函数来检查字符串是否是回文。

5.  编写一个函数，返回反转顺序的字符串。

6.  查找多行字符串中的 Gmail ID 数量。

7.  查找字符串中每个元音字母的频率。

8.  从用户处接受 N 个姓名，并显示首字母大写的姓名。

9.  编写一个函数，通过将数字替换为 # 字符来创建字符串。

10. 编写一个函数，返回字符串中的数字个数。

**复习题**

(1)

以下代码的输出是什么？

```python
print('Python is {1} object-oriented {0}'.format('language', 'an'))
```

(a)

Python is an object-oriented language

(b)

Python is object-oriented language

(c)

Python is language

(d)

产生错误

(2)

以下代码的输出是什么？

```python
print('Python is high-level {0} and object-oriented {0}'.format('language', 'an'))
```

(a)

Python is high-level and object-oriented language

(b)

Python is high-level and an object-oriented language

(c)

Python is high-level language and object-oriented language

(d)

产生错误

(3)

以下代码的输出是什么？

```python
print('{1} % {2} = {0}'.format(20%7, 20, 7))
```

(a)

20

(b)

7

(c)

20 % 7 = 6

(d)

产生错误

(4)

以下代码的输出是什么？

```python
'Language'.replace('g', 'G')
```

(a)

LanGuage

(b)

LanguaGe

(c)

lanGuaGe

(d)

LanGuaGe

(5)

以下代码的输出是什么？

```python
'Python is simple, Python is easy'.find('Python')
```

(a)

6

(b)

0

(c)

19

(d)

24

(6)

以下代码的输出是什么？

```python
print(len('Python is simple'))
```

(a)

3

(b)

14

(c)

16

(d)

17

(7)

从给定字符串中提取子字符串被称为

(a)

索引

(b)

切片

(c)

分割

(d)

格式化

(8)

以下哪个方法返回给定字符串的子字符串列表？

(a)

`split()`

(b)

`replace()`

(c)

`strip()`

(d)

`find()`

(9)

以下哪个是字符串连接运算符？

(a)

`**`

(b)

`*`

(c)

`+`

(d)

`/`

(10)

以下哪项是错误的？

(a)

字符串对象是可变的

(b)

可以使用 `str()` 创建空字符串

(c)

多行字符串使用三引号创建

(d)

反斜杠用作字符串的转义序列

© 作者 2024A. L. Muddana, S. VinayakamPython for Data Science[`doi.org/10.1007/978-3-031-52473-8_4`](https://doi.org/10.1007/978-3-031-52473-8_4)

# 4. 内置数据结构：列表

A. Lakshmi Muddana^(1  ) 和 Sandhya Vinayakam^(1  )(1)印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系 A. Lakshmi Muddana（通讯作者）邮箱：kapoor@anebooks.comSandhya Vinayakam 邮箱：sunil@anebooks.com



数据结构是存储在计算机内存中的有组织的数据集合，以及允许对这些数据执行的操作。这些操作通过提供对数据的快速访问来帮助编写高效的程序。Python 提供了内置数据结构以及创建用户自定义数据结构的构造。Python 提供 `class` 构造来定义用户自定义数据结构。

Python **内置数据结构**包括列表、元组、字典、集合和字符串。这些基本数据结构涵盖了数据操作中大多数现实世界的数据结构。

基本内置数据结构在以下方面有所不同：

1.  (i) 对象创建后是否可以更改，称为 `可变性`。
2.  (ii) 对象的元素是否可以根据其在对象中的位置进行访问，称为 `序列` 对象。

## 列表

列表是 Python 中的一种内置数据结构。列表对象是有序元素的集合。Python 提供了许多库函数和方法来操作列表对象。元素可以是相同或异构的数据类型。列表对象是**可变的**，*即*，元素可以被添加、删除或修改。它类似于 C++ 和 Java 等其他编程语言中的动态大小数组。列表对象在数据科学中被广泛使用。

列表元素包含在方括号 `[ ]` 中，并用逗号分隔。

### 示例

```python
# 用逗号分隔的整数列表
even_num= [2,4,8,10]
print(even_num)
```

##### 输出

```
[2, 4, 8, 10]
```

## 4.1 创建列表对象

1.  (i) **空列表**可以通过两种方式创建：
    1.  (a) 使用一对方括号，
    2.  (b) 使用 `list` 类的构造函数。

### 示例

```python
# 创建一个空列表
l1 = []            # 使用一对方括号
print("使用方括号创建空列表：", l1)

l2 = list()      # 使用 list 类的构造函数
print("使用构造函数创建空列表：", l2)
```

##### 输出

![](img/547372_1_En_4_Figa_HTML.png)

输出页面的截图。它展示了使用方括号和构造函数创建的空列表。它包括框架和对象。全局框架包含 `l1` 和 `l2`，对象下是空列表。

2.  (ii) **非空列表**对象：通过将元素包含在方括号中来创建非空列表对象。元素用逗号分隔。

    列表元素可以是任何数据类型，如整数、浮点数、布尔值、复数、字符串、列表、元组、字典、集合、*等等*，或者是不同数据类型的混合。

    **示例：** 复数列表

    ```python
    complex_list = [ 10+2j, -7j, 20-5j]
    print(complex_list)
    ```

    **输出**

    ```
    [(10+2j), (-0-7j), (20-5j)]
    ```

    **示例：** 字符串列表

    ```python
    strings_list = [ "Ram", "Laxman", "Bharat"]
    print(strings_list)
    ```

    **输出**

    ```
    ['Ram', 'Laxman', 'Bharat']
    ```

    列表元素**不必是相同的数据类型**。它可以是不同数据类型的组合。

    **示例**

    ```python
    # 具有不同数据类型的列表元素
    mixed_list = [ 10, True, 10+4j, "Arjun", 3.14]
    print(mixed_list)
    ```

    **输出**

    ```
    [10, True, (10+4j), 'Arjun', 3.14]
    ```

    内置库函数 `len()` 用于确定元素的数量或列表的长度。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq1.png)

    `len(list_object)`

    **示例**

    ```python
    # len() 函数
    print("字符串列表的长度：", len(strings_list))
    print("复数列表的长度：", len(complex_list))
    print("混合列表的长度：", len(mixed_list))
    ```

    **输出**

    ```
    字符串列表的长度：3
    复数列表的长度：3
    混合列表的长度：5
    ```

## 4.2 索引和切片

1.  (i) **索引：** 列表是一个序列对象，*即*，列表中的元素是有序的。因此，可以使用索引或下标来访问元素。索引范围从 0 到 (长度-1)。

    **示例**

    ```python
    odd_num =[1,3,5,7,9,11,13,15]
    print("列表元素是：", odd_num)
    ```

    **输出：** 列表元素是：`[1, 3, 5, 7, 9, 11, 13, 15]`

    ![](img/547372_1_En_4_Figb_HTML.png)

    输出页面的截图。它展示了列表元素 1, 3, 5, 7, 9, 11, 13 和 15。它包括框架和对象。全局框架包含奇数，对象下是索引 0 到 7 的上述元素。

    **示例**

    ```python
    # 访问列表的第一个元素
    print("列表的第一个元素：",odd_num[0])
    # 访问列表的第三个元素
    print("列表的第三个元素：",odd_num[2])
    ```

    **输出**

    ```
    列表的第一个元素：1
    列表的第三个元素：5
    ```

    列表元素也可以使用负索引从后往前访问。索引值 –1 指最后一个元素，–2 指倒数第二个元素，依此类推。

    **示例**

    ```python
    # 使用负索引访问元素
    print("列表的最后一个元素：", odd_num[-1])
    print("列表倒数第三个元素：", odd_num[-3])
    ```

    **输出**

    ```
    列表的最后一个元素：15
    列表倒数第三个元素：11
    ```

2.  (ii) **切片**是提取列表的子序列。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq2.png)

    `list_name[start:stop:step]`

    `start` 和 `step` 值是可选的。默认 `start` 值为 0，默认 `step` 值为 1。`stop` 索引不包含在内。

    **示例**

    ```python
    # 切片
    odd_num =[1,3,5,7,9,11,13,15]
    print("列表元素是：", odd_num)
    print("前五个元素：", odd_num[0:5])
    # 省略起始索引则假定索引为 0
    print("前五个元素：", odd_num[:5])
    # 省略结束索引则假定为列表末尾
    print("从第 5 个元素开始：", odd_num[5:])
    # 使用步长
    print("前五个元素中的交替元素：", odd_num[0:5:2])
    # 使用负索引
    print("最后五个元素：", odd_num[-5:])
    ```

    **输出**

    ```
    列表元素是：[1, 3, 5, 7, 9, 11, 13, 15]
    前五个元素：[1, 3, 5, 7, 9]
    前五个元素：[1, 3, 5, 7, 9]
    从第 5 个元素开始：[11, 13, 15]
    前五个元素中的交替元素：[1, 5, 9]
    最后五个元素：[7, 9, 11, 13, 15]
    ```

    **注意：** `stop` 索引不包含在内。

## 4.3 嵌套列表

列表的元素可以是另一个列表对象，称为嵌套列表。它也被称为列表的列表。

### 示例

```python
# 列表的列表 – 嵌套列表
nested_list = [ [1,2,3], "Arjun", [True, False]]
print(nested_list)
print("列表中的元素数量：", len(nested_list))
```

##### 输出

![](img/547372_1_En_4_Figc_HTML.png)

输出页面的截图。它展示了一个包含 3 个元素的列表：1, 2 和 3，Arjun，以及 True 和 False。它包括一个带有框架和对象的类构造函数。全局框架包含嵌套列表，索引 0 处是嵌套的 1, 2 和 3，索引 2 处是 Arjun，索引 3 处是嵌套的 True 和 False。

在上面的示例中，列表只有三个元素——第一个元素是整数列表，第二个是字符串，第三个元素是布尔值列表。

### 嵌套列表的索引和切片

嵌套列表对象的索引/切片需要两个下标——第一个下标用于外层列表，第二个下标用于内层列表。

**示例**

```python
### 嵌套列表的索引和切片
print("第三个元素是：", nested_list[2])
# 第一个元素的第三个成员
print("第一个元素的第三个成员是：", nested_list[0][2])
# 列表中除第一个以外的元素
print("除第一个以外的元素是：", nested_list[1:])
```

**输出**

```
第三个元素是：[True, False]
第一个元素的第三个成员是：3
除第一个以外的元素是：['Arjun', [True, False]]
```

## 4.4 列表对象的方法

列表对象是可变的，*即*，元素可以被插入、删除或修改。

1.  (i)



# 列表操作

### 插入

元素可以插入到列表的任何位置。此操作可以使用不同的方法完成。

### 1. (a)

**`append()`：** 将元素作为列表的最后一个元素插入。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq3.png)

`list_object.append(element)`

### 2. (b)

**`insert()`：** 在指定的索引位置插入一个元素。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq4.png)

`list_object.insert(index, element)`

**示例**

```python
# Appending element
colors = ["Red", "Green"]
print("List elements are : ", colors)

# append an element
colors.append("Blue")
print("List elements after appending : ", colors)

# Inserting as first element
colors.insert(0,"White")
print("List elements after inserting at the beginning, : ", colors)
```

**输出**

```
List elements are : ['Red', 'Green']
List elements after appending : ['Red', 'Green', 'Blue']
List elements after inserting at the beginning, : ['White', 'Red', 'Green', 'Blue']
```

**注意：** `append()` 和 `insert()` 方法只能向列表添加一个元素。

### 3. (c)

**`extend()`** 方法可以向列表追加一个或多个元素。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq5.png)

`list_object.extend(list_of_elements)`

**示例**

```python
# Extend the list with one or more elements
pandavas = [" Dharmaraj", "Bheem", "Arjun"]
print("Pandavas before extending : ", pandavas)
pandavas.extend(["Nakul", "Sahadev"])
print("Pandavas after extending : ", pandavas)
```

**输出**

![](img/547372_1_En_4_Figd_HTML.png)

一个输出页面的截图。它显示了扩展前的潘达瓦列表为 Dharmaraj、Bheem 和 Arjun，扩展后为 Dharmaraj、Bheem、Arjun、Nakul 和 Sahadev。框架和对象有一个全局框架，其中 Pandavas 在索引 0 到 4 处包含 Dharmaraj、Bheem、Arjun、Nakul 和 Sahadev。

**`append()` 和 `extend()` 的区别**

`append()` 方法只在列表末尾添加一个元素。当要追加的元素是一个列表对象时，它会作为一个单一元素添加到末尾。而 `extend()` 方法则将列表的元素逐个添加到末尾。

**示例**

```python
# Append takes the list as single element and add at the end
pandavas = [" Dharmaraj", "Bheem", "Arjun"]
print("Pandavas before appending : ", pandavas)
pandavas.append(["Nakul", "Sahadev"])
print("Pandavas after appending : ", pandavas)
```

**输出**

![](img/547372_1_En_4_Fige_HTML.png)

一个输出页面的截图，显示了追加前的潘达瓦列表为 Dharmaraj、Bheem 和 Arjun，追加后为 Dharmaraj、Bheem、Arjun，以及一个包含 Nakul 和 Sahadev 的列表。框架和对象有一个全局框架，其中 Pandavas 在索引 0 到 2 处包含 Dharmaraj、Bheem、Arjun，在索引 3 处包含列表 Nakul 和 Sahadev。

### 4. (d)

**列表连接：** 一个列表可以使用 `+` 运算符追加到另一个列表，这称为连接。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq6.png)

`list_object1 + list_object2`

返回一个新列表，其中 `list_object2` 的每个元素都追加到 `list_object1` 之后。

`list_object1` 和 `list_object2` 不会被修改。

**示例**

```python
# List concatenation
pandavas = [" Dharmaraj", "Bheem", "Arjun"]
l2 = ["Nakul", "Sahadev"]
print("Concatenation: " , pandavas + l2)
print("pandavas after concatenation: ", pandavas)
print("l2 after concatenation: ", l2)
```

**输出**

```
Concatenation: [' Dharmaraj', 'Bheem', 'Arjun', 'Nakul', 'Sahadev']
pandavas after concatenation: [' Dharmaraj', 'Bheem', 'Arjun']
l2 after concatenation: ['Nakul', 'Sahadev']
```

**注意：** 连接后两个列表都不会被修改。要更新列表，请使用赋值。**示例**

```python
# To update the list, reassign after concatenation
pandavas = pandavas + l2
print("After concatenation and reassignment : ", pandavas)
```

**输出**

```
After concatenation and reassignment : [' Dharmaraj', 'Bheem', 'Arjun', 'Nakul', 'Sahadev']
```

### 删除

列表对象的元素可以被删除。Python 提供了以下方法来删除列表对象的元素。

### 1. (a)

**`remove()`** 方法从列表中删除指定元素的第一次出现。它返回修改后的列表。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq7.png)

`list_object.remove(element)`

**示例**

```python
# Delete a specified element from the list
even_num= [2,4,6,8,4,10]
print("List before deletion :", even_num)
even_num.remove(4)
print("List after deletion :", even_num)
```

**输出**

```
List before deletion: [2, 4, 6, 8, 4, 10]
List after deletion: [2, 6, 8, 4, 10]
```

如果指定的元素不在列表中，则会生成错误。

**示例**

```python
# Error if specified element is not in the list
print("List elements are : ", even_num)
even_num.remove(20)
```

**输出**

```
List elements are : [2, 6, 8, 4, 10]
—————————————————————————
ValueError       Traceback (most recent call last)
< ipython-input-33-7f04c5e03f0d > in <module>()
      1 # Error if specified element is not in the list
      2 print("List elements are : ", even_num)
—-> 3 even_num.remove(20)
ValueError: list.remove(x): x not in list
```

### 2. (b)

**`pop()`** 方法删除指定索引处的元素。被删除的元素由该方法返回。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq8.png)

`list_object.pop(index)` `index` 是可选的。如果未指定，则删除最后一个元素。

**示例**

```python
even_num= [2,4,6,8,4,10]
print(' Deleted element : ', even_num.pop() )
print("List elements after popping last element : ", even_num)
even_num.pop(2)
print("List elements after popping element at index 2 : ", even_num)
```

**输出**

```
Deleted element: 10
List elements after popping last element : [2, 4, 6, 8, 4]
List elements after popping element at index 2 : [2, 4, 8, 4]
```

### 3. (c)

**`del`：** 删除指定索引处的元素。这与以索引为参数的 `pop()` 相同，但不返回被删除的元素。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq9.png)

`del list_object[index]`

**示例**

```python
even_num = [2,4,6,8,10,12]
print("List elements before deletion : ", even_num)
del even_num[3]
print("After deletion at 3rd index using del : ", even_num)
even_num.pop(3)
print("After deletion at 3rd index using pop : ", even_num)
```

**输出**

```
List elements before deletion : [2, 4, 6, 8, 10, 12]
After deletion at 3rd index using del : [2, 4, 6, 10, 12]
After deletion at 3rd index using pop : [2, 4, 6, 12]
```

`del` 也可以用来删除列表的子序列。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq10.png)

`del list_object[start:stop]`



*停止*索引不包含在内。

**示例**

```python
even_num = [2,4,6,8,10,12]

print("List elements before deletion : ", even_num)

del even_num[1:3]      # stop index not included

print("List elements after deletion : ", even_num)
```

**输出**![](img/547372_1_En_4_Figf_HTML.png)

一个输出页面的截图。它显示了删除前的元素列表为 2 4 6 8 10 12，删除后的列表为 1 8 10 12。它包含一个带有框架和对象的类构造函数。全局框架包含一个偶数列表，其元素 2 8 10 12 在对象下的索引 0 到 3。

4.  (d)

    **`clear()`** 方法移除列表的所有元素，但列表对象仍然存在。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq11.png)

    `list_object.clear()`

    **示例**

    ```python
    # Delete all elements in the list

    rating = [4,3,5,2,1,4,5,1,2,5]

    print("List elements are : ", rating)

    rating.clear()

    print("List after clear method :", rating)
    ```

    **输出**![](img/547372_1_En_4_Figg_HTML.png)

    一个输出页面的截图。它显示了元素列表为 4 3 5 2 1 4 5 1 2 5，以及 clear 方法后的列表为空列表。它包含一个带有框架和对象的类构造函数。全局框架包含 rating 及其对应的空列表。

3.  (iii)

    **修改列表对象：** 可以通过重新赋值来修改指定索引处元素的值。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq12.png)

    `list_object[index]=new_value`

    **示例**

    ```python
    even_num = [2,4,6,8,10,12]

    print("List elements before modifying : ", even_num)

    even_num[4] = 20

    print("List after modifying element at 4th index : ", even_num)
    ```

    **输出**

    List elements before modifying : [2, 4, 6, 8, 10, 12]

    List after modifying element at 4th index : [2, 4, 6, 8, 20, 12]

4.  (iv)

    **`count()`** 方法返回元素在列表中出现的次数。如果元素不在列表中，则返回零。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq13.png)

    `list_object.count(element)`

    **示例**

    ```python
    # Frequency of element in the list

    rating = [4,3,5,2,1,4,5,1,2,5]

    print("Frequency of 5 : ", rating.count(5))

    print("Frequency of 1 : ", rating.count(1))

    print("Frequency of 10 : ", rating.count(10))
    ```

    **输出**

    Frequency of 5 : 3

    Frequency of 1 : 2

    Frequency of 10 : 0

5.  (v)

    **`sort()`** 方法将列表元素按升序或降序排列。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq14.png)

    `list_object.sort(reverse)`

    `reverse` 参数的默认值为 **False**，按升序排列元素。当 `reverse` 设置为 **True** 时，元素将按降序排列。

    `list_object` 将按排序后的顺序被修改。

    **示例**

    ```python
    # Sorting list elements

    num = [10,-4,0,5,100,-39]

    print("List before sorting :", num)

    num.sort()

    print("List after sorting in ascending order: ", num)

    num.sort(reverse=True)

    print("List after sorting in descending order: ", num)
    ```

    **输出**

    List before sorting : [10, -4, 0, 5, 100, -39]

    List after sorting in ascending order: [-39, -4, 0, 5, 10, 100]

    List after sorting in descending order: [100, 10, 5, 0, -4, -39]

6.  (vi)

    **`reverse()`** 方法反转列表元素的顺序。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq15.png)

    `list_object.reverse()`

    `list_object` 将被修改为元素顺序反转。

    **示例**

    ```python
    # Reverse list elements

    num = [10,-4,0,5,100,-39]

    print("List elements are :", num)

    num.reverse()

    print("List elements after reverse() : ", num)
    ```

    **输出**

    List elements are : [10, -4, 0, 5, 100, -39]

    List elements after reverse() : [-39, 100, 5, 0, -4, 10]

7.  (vii)

    **`copy()`** 方法创建列表对象的副本，然后可以将其赋值给一个新的列表对象。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq16.png)

    `list_object.copy()`

    **示例**

    ```python
    # copy method

    num = [10,-4,0,5,100,-39]

    print("Elements of num : ", num)

    num_copy = num.copy()

    print("Elements of num_copy : ", num_copy)
    ```

    **输出**![](img/547372_1_En_4_Figh_HTML.png)

    一个输出页面的截图。它显示了 num 和 num copy 变量的元素列表为 10, -4, 0, 5, 100, -39。它包含一个带有框架和对象的类构造函数。全局框架包含 num 和 num copy，它们有上述元素在索引 0 到 5 的两个列表。

    `copy()` 操作是**浅拷贝**，*即*，如果原始列表被修改，副本不会受到影响，*反之亦然*。

    **示例**

    ```python
    # Shalow copy

    num = [10,-4,0,5,100,-39]

    num_copy = num.copy()

    num.append(25)

    num_copy.append(500)

    print("num list after appending 25 to num : ", num)

    print("num_copy after appending 500 to num_copy: ", num_copy)
    ```

    **输出**![](img/547372_1_En_4_Figi_HTML.png)

    一个输出页面的截图，显示了向 num 追加 25 后的 num 列表和向 num copy 追加 500 后的 num copy 列表。全局框架包含 num 和 num copy，它们对应的元素为 10, -4, 0, 5, 100, -39, 25 和 10, -4, 0, 5, 100, -39, 500。

## 4.5 列表对象上的函数

1.  (i)

    Python 为列表对象提供了以下汇总统计函数。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq17.png)

    `sum(list_object)`      返回列表元素的总和

    `max(list_object)`      返回列表中的最大元素

    `min(list_object)`      返回列表中的最小元素

    **示例**

    ```python
    l1 = [10,0,-5,37,-20]

    print("List elements : ", l1)

    print("Sum of list element : ", sum(l1))

    print("Maximum of list elements : ", max(l1))

    print("Minimum of list elements : ", min(l1))
    ```

    **输出**

    List elements : [10, 0, -5, 37, -20]

    Sum of list element : 22

    Maximum of list elements : 37

    Minimum of list elements : -20

2.  (ii)

    **枚举：** 枚举操作将可迭代对象的每个元素与一个整数值关联。整数的初始值可以作为参数指定。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq18.png)

    `enumerate(iterable_object, start=0)`

    `start:` 初始整数值。默认值为 0

    返回一个枚举对象，可用于 `for` 循环或转换为列表、元组、字典、集合。

    **示例：** 为星期几对象分配整数值。

    ```python
    week_days=['Monday','Tuesday','Wednesday','Thursday','Friday']

    enum_week_days = enumerate(week_days,1)

    print('Data type of enumerate object: ', type(enum_week_days))

    # following statement use enumerate object in for loop

    for ele in enum_week_days :

       print(ele, end=' ')
    ```

    **输出**

    Data type of enumerate object: <class 'enumerate'>

    (1, 'Monday') (2, 'Tuesday') (3, 'Wednesday') (4, 'Thursday') (5,'Friday')

    **示例：** 将枚举对象转换为列表

    ```python
    spring = ['March','April','May']

    spring_enum = enumerate(spring, start=3)

    # following statement converts enumerate object to list

    print( list(spring_enum))
    ```



##### 输出

```
[(3, 'March'), (4, 'April'), (5, 'May')]
```

#### 3. (iii)

**`zip()`** 函数将参数的对应值关联起来，创建一个单一的可迭代 `zip` 对象。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq19.png)

`zip(*iterable_objects*)`

*iterable_objects:* *iterable_objects* 的数量可以是两个或更多。

返回一个 `zip` 对象，其中每个元素是 *iterable_objects* 对应元素的元组。然后可以将其转换为列表、元组、集合、字典等。

**示例**

```python
performance = ['Outstanding','Good','Average', 'Poor']
grades = ['O','A','B','F']
perf_zip = zip(performance, grades)
print('Data type of perf_zip : ', type(perf_zip))
print(list(perf_zip))
```

**输出**

```
Data type of perf_zip : <class 'zip'>
[('Outstanding', 'O'), ('Good', 'A'), ('Average', 'B'), ('Poor', 'F')]
```

#### 4. (iv)

**`map()`** 对可迭代对象的每个元素应用指定的函数。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq20.png)

`map(*function, iterable_object*)`

返回一个可迭代的 `map` 对象。然后可以将其转换为列表。

**示例**

```python
lst = [ 2,4,6,8 ]
map_lst = map(lambda x : x**3, lst)
print('Original object : ', lst)
print('Mapped object : ', list(map_lst))
```

**输出**

```
Original object : [2, 4, 6, 8]
Mapped object : [8, 64, 216, 512]
```

## 5. (v)

**`reduce()`** 函数用于将可迭代对象的元素归约为单个值。首先，对前两个元素应用指定的函数，返回一个结果。然后，将该函数应用于上一步的结果和序列中的下一个元素。此过程重复进行，直到列表的最后一个元素。最后返回最终结果。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq21.png)

`reduce(*function, iterable_object*)`

**`reduce()`** 函数位于 Python 的 `functools` 模块中。使用该函数前必须导入此模块。

**示例：** 求列表对象元素的乘积。

```python
from functools import reduce
lst = [1,2,3,4,5]
red_lst = reduce(lambda x, y : x*y , lst)
print(red_lst)
```

**输出**

```
120
```

## 6. (vi)

**`any()` 与 `all()`**

**`any()`** 函数在列表对象中任何元素为 `True` 时返回 `True`。否则返回 `False`。

**`all()`** 函数在列表对象中每个元素都为 `True` 时返回 `True`。否则返回 `False`。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_4_Chapter_TeX_IEq22.png)

`any(*list_object*)`

`all(*list_object*)`

**注意：** 任何非零数值为 `True`，零为 `False`。非空对象为 `True`，空对象为 `False`。

**示例**

```python
lst1 = [ 3.14, "", 0]
# 如果列表元素中有一个为 True - 3.14 为 True
print(any(lst1))

lst2 = [3.14, 'Python', 0]
# 如果列表所有元素都为 True - 0 为 False
print(all(lst2))
```

**输出**

```
True
False
```

## 4.6 在 `for` 循环中使用列表对象

列表对象的每个元素都可以使用 `for` 循环按顺序访问。

**示例**

```python
l1 = [10,0,-5,37,-20]
# 使用 for 循环访问列表元素
print("List elements are :", end=' ')
for element in l1 :
   print(element, end=' ')
```

**输出**

```
List elements are : 10 0 -5 37 -20
```

## 4.7 列表推导式

列表推导式提供了一种简单、紧凑且快速的方法，使用现有的可迭代对象（如列表、字符串等）生成新的列表对象。它在方括号内使用 `for` 循环来生成元素。

**示例 1：**

```python
# 列表推导式：从 10 到 20 生成奇数
odds = [element for element in range(10, 20) if element%2==1]
print("Data type of odds: ", type(odds))
print("List elements are : ",odds)
```

**输出**

```
Data type of odds: <class 'list'>
List elements are: [11, 13, 15, 17, 19]
```

**示例 2：** 使用嵌套循环生成列表

```python
# 使用嵌套循环的列表推导式
l1 = [ i + j for i in range(1,5) for j in [10,20,30]]
print("List elements: ", l1)
```

**输出**

```
List elements: [11, 21, 31, 12, 22, 32, 13, 23, 33, 14, 24, 34]
```

**示例 3：** 生成嵌套列表

```python
# 使用列表推导式生成嵌套列表
nest_lst = [ [i for i in range(1,j+1)] for j in range(1,6) ]
print("Nested list using list comprehension: \n",nest_lst)
```

**输出**

```
Nested list using list comprehension:
   [[1], [1, 2], [1, 2, 3], [1, 2, 3, 4], [1, 2, 3, 4, 5]]
```

### 练习

1.  编写一个用户自定义函数，使用 `for` 循环显示列表元素的总和。
2.  使用列表推导式显示 1 到 10 的平方和立方。
3.  使用列表推导式显示给定列表中的奇数元素。
4.  编写一个函数检查数字是否为质数。使用质数函数和列表推导式创建一个 50 以内的质数列表。
5.  编写一个用户自定义函数，显示列表中复数的数量。
6.  给定一个布尔值列表，找出 `True` 和 `False` 值的数量。
7.  给定一个学生成绩列表，统计每个等级的学生人数。
8.  给定一个整数列表，移除负值。
9.  给定一个实数值列表，使用列表推导式将每个值四舍五入到一位小数。
10. 给定班级学生的分数，使用 `reduce()` 函数计算班级平均分。

### 复习题

1.  (1) 关于列表，以下哪项是不正确的？
    1.  (a) 可变
    2.  (b) 序列对象
    3.  (c) 元素值可以修改
    4.  (d) 元素不能通过索引访问

2.  (2) 以下哪个函数不用于向列表添加元素？
    1.  (a) `add()`
    2.  (b) `extend()`
    3.  (c) `append()`
    4.  (d) `insert()`

3.  (3) 以下代码的输出是什么？
    ```python
    data = [10,9,8,7,6,5]
    del data[:4]
    print(data)
    ```
    1.  (a) `[10,9,8,7,6,5]`
    2.  (b) `[10,9,8,7]`
    3.  (c) `[5]`
    4.  (d) `[6,5]`

4.  (4) 以下代码的输出是什么？
    ```python
    data =['Blue','Red','Green','Gray']
    print(max(data))
    ```
    1.  (a) `Blue`
    2.  (b) `Red`
    3.  (c) `Gray`
    4.  (d) 报告错误

5.  (5) 以下代码的输出是什么？
    ```python
    data =[1,3,[1,2],7]
    print(data[2])
    ```
    1.  (a) `3`
    2.  (b) `1,2`
    3.  (c) `[1,2]`
    4.  (d) `2`

6.  (6) 以下代码的输出是什么？
    ```python
    data =[1,3,7]
    x = [10,20]
    print( data+x )
    ```
    1.  (a) `[1, 3, 7, 10, 20]`
    2.  (b) `[1, 3, 7, [10, 20] ]`
    3.  (c) `[1, 3, 7]`
    4.  (d) `[10, 20]`

7.  (7) 提取以下列表最后一个元素的代码是
    ```python
    data =[1,3,[1,2],7]
    ```
    1.  (a) `data[-1]`
    2.  (b) `data[-0]`
    3.  (c) `data[0]`
    4.  (d) 以上都不是

8.  (8) 以下代码的输出是什么？
    ```python
    data = [1, 7, -5, 0, 25, 6]
    data.reverse()
    print(data)
    ```
    1.  (a) `[6, 25, 0, -5, 7, 1]`
    2.  (b) `[-5, 0, 1, 6,7, 25]`
    3.  (c) `[7, 1, 0, -5, 6, 25]`
    4.  (d) `[ 25, 7, 6, 1, 0, -5]`

9.  (9) 以下代码的输出是什么？
    ```python
    data = list(range(1,10,3))
    print(data[-2])
    ```
    1.  (a) `8`
    2.  (b) `9`
    3.  (c) `7`
    4.  (d) `4`

10. (10) 以下代码的输出是什么？
    ```python
    data=[3,2,5,6]
    ```



# 5. 内置数据结构：元组

A. Lakshmi Muddana 和 Sandhya Vinayakam
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系
A. Lakshmi Muddana（通讯作者） 邮箱：kapoor@anebooks.com
Sandhya Vinayakam 邮箱：sunil@anebooks.com

元组是 Python 的内置数据结构之一。元组对象是相同或异构数据类型元素的有序序列。由于元素是有序的，因此可以使用索引来访问元素，这与列表类似。但元组对象是不可变的，即一旦创建对象，就无法通过添加、删除或修改操作来更改它。

元组元素包含在一对圆括号中，并用逗号分隔。

## 比较元组和列表

| 元组 | 列表 |
| --- | --- |
| 元组是序列类型对象，即使用索引访问元素 | 列表也是序列类型对象，使用索引访问元素 |
| 元素可以是相同或异构的数据类型。元组通常包含异构数据类型的元素 | 元素可以是相同或异构的数据类型。列表通常包含同构数据类型的元素 |
| 元素包含在圆括号 ( ) 中 | 元素包含在方括号 [ ] 中 |
| 元组对象是不可变的，即一旦创建，对象就无法修改 | 列表对象是可变的，即可以添加、删除或修改元素 |
| 由于其静态特性，访问元素更快 | 访问元素相对较慢 |
| 元组的内置函数有限，因为无法进行插入、删除或修改 | 列表有许多内置函数来执行各种操作 |

## 5.1 创建元组对象

1.  (i) **空元组**可以通过两种方式创建：
    1.  (a) 使用空的圆括号。
    2.  (b) 通过创建元组类的对象。

**示例**

```python
# 使用圆括号创建空元组
t1 = ()
print("t1 的数据类型：", type(t1))
print("t1 的元素：", t1)

# 使用元组类构造函数创建空元组
t2 = tuple()
print("t2 的数据类型：", type(t2))
print("t2 的元素：", t2)
```

**输出**

![](img/547372_1_En_5_Figa_HTML.png)

输出页面的截图。它包括`t1`和`t2`的数据类型为`tuple`类，其对应元素为空元组，由一对圆括号表示。它展示了一个类构造函数，包含一个全局帧，其中`t1`和`t2`在对象下指向空元组。

1.  (ii) **创建非空元组对象**
    元组对象可以包含多个相同或不同数据类型的元素，这些元素包含在圆括号中并用逗号分隔。允许重复元素。

**示例**

```python
# 创建复数元组
tuple_complex = (1+2j, 3-8j, 2.5+6j)
print("元素是：", tuple_complex)
```

**输出**

![](img/547372_1_En_5_Figb_HTML.png)

输出页面的截图。它展示了元素：1 加 2j，3 减 8j，和 2.5 加 6j。它包括带有帧和对象的类构造函数。全局帧有一个`tuple_complex`，在对象下指向索引 0、1 和 2 处的 3 个复数实例。

元组元素可以是异构的数据类型。

**示例**

```python
# 创建异构数据类型的元组
tuple_mixed = (10, 3.14, True, 10-4j, "Arjun")
print("元组元素是：", tuple_mixed)
```

**输出**

![](img/547372_1_En_5_Figc_HTML.png)

输出页面的截图。它展示了元组元素：10，3.14，true，10 减 4j，和 Arjun。它包括带有帧和对象的类构造函数。全局帧有一个`tuple`，在对象下指向索引 0 到 4 处的上述元组元素。

在上面的示例中，元组对象包含常量、布尔值、复数和字符串。

1.  (a) 当一个变量被赋值为多个用逗号分隔的值时，该变量被视为元组。

**示例**

```python
t1 = 8.5, "A Grade"
print("数据类型：", type(t1))
print("元素是：", t1)
```

**输出**

![](img/547372_1_En_5_Figd_HTML.png)

输出页面的截图。它展示了`tuple`类数据类型，包含以下元素：8.5 和 A Grade。它包括带有帧和对象的类构造函数。全局帧有一个`T1`，在对象下的`tuple`中索引 0 和 1 处包含上述元素。

1.  (b) 当一个变量被赋值为一个后跟逗号的单个值时，它也被视为元组。

**示例**

```python
t = 20,
print("数据类型：", type(T2))
print("元素是：", T2)
```

**输出**

![](img/547372_1_En_5_Fige_HTML.png)

输出页面的截图。它展示了`tuple`类数据类型，包含以下元素：20 逗号。它包括带有帧和对象的类构造函数。全局帧有一个`T2`，在对象下索引 0 处包含元组元素 20。

**注意：元组对象是不可变的**：一旦创建对象，就无法通过添加、删除或修改元素来更改它。

**示例**

```python
tuple_mixed = (10, 3.14, True, 10-4j, "Arjun")
print("元素是：", tuple_mixed)
tuple_mixed[2] = 100
```

**输出**

```
元素是：(10, 3.14, True, (10-4j), 'Arjun')
—————————————————————————
TypeError       Traceback (most recent call last)
<ipython-input-1-679ecf3267ca> in <module>()
      1 tuple_mixed = (10, 3.14, True, 10-4j, "Arjun")
      2 print("Elements are : ", tuple_mixed)
—-> 3 tuple_mixed[2] = 100
TypeError: 'tuple' object does not support item assignment
```

## 5.2 索引和切片

元组是序列数据类型，即元素是有序的。因此，可以使用索引/下标访问元素。元组对象的索引和切片与列表对象类似。索引范围从 0 到长度减 1。

**示例**

```python
# 索引和切片
tuple_mixed = (10, 3.14, True, 10-4j, "Arjun")
print("元素是：", tuple_mixed)
print("第一个元素是：", tuple_mixed[0])
print("倒数第二个元素是：", tuple_mixed[-2])
print("最后三个元素是：", tuple_mixed[-3:])
print("第二个到第四个元素是：", tuple_mixed[1:4])
```

**输出**

```
元素是：(10, 3.14, True, (10-4j), 'Arjun')
第一个元素是：10
倒数第二个元素是：(10-4j)
最后三个元素是：(True, (10-4j), 'Arjun')
第二个到第四个元素是：(3.14, True, (10-4j))
```

## 5.3 嵌套元组

元组对象的元素可以是另一个元组对象，称为嵌套元组。嵌套元组对象的索引和切片需要两个索引，第一个索引用于外层元组对象，第二个索引用于内层元组对象。

**示例**

```python
# 嵌套元组
tuple_nested = (1, (8.5, "Grade A"), 2, (6, 4, "Grade B"))
print("元素是：", tuple_nested)

# 索引和切片
print("最后一个元素是：", tuple_nested[-1])
print("第二个元素的第一个值是：", tuple_nested[1][0])
```

**输出**

![](img/547372_1_En_5_Figf_HTML.png)

输出页面的截图。它包括元素：1，8.5 和 Grade A 作为一个元组，2，以及 6，4，和 Grade B 作为一个元组。最后一个元素 6，4，Grade B。第二个元素的第一个值 8.5。一个类构造函数包含帧和对象。全局帧有一个`tuple_nested`，包含上述元素。



## 5.4 元组上的操作

以下操作可应用于元组对象。

1.  (i)

    **连接：** 二元运算符 `+`，通过将右操作数元组的元素连接到左操作数元组的元素来创建一个新元组。两个操作数元组都不会被修改（元组是不可变的）。

**示例**

```python
t1 = (5,10,15,20,25)
t2 = (50,55)
t3 = t1+t2
print('Concatenation of tuples : ', t3)
```

**输出**

![](img/547372_1_En_5_Figg_HTML.png)

一个输出页面的截图。包含 `t1` 的元素 0 和 1，`t2` 的元素 0、1、0、1、0 和 1，以及 `t3` 的元素 0、1、0、1、0、1、0、1、0 和 1。它包含一个带有框架和对象的类构造函数。全局框架有 `t1`、`t2` 和 `t3`，以及上述元素。

1.  (ii)

    **乘法**：二元运算符 `*`，通过将操作数元组的元素重复指定次数来返回一个新元组。重复次数可以指定为 `*` 的左操作数或右操作数。

**示例**

```python
# Create tuples using repetitions
t1 = (0,1)
t2 = t1 * 3
t3 = 5 * t1
print("Elements of t1 ", t1)
print("Elements of t2 ", t2)
print("Elements of t3 ", t3)
```

**输出**

![](img/547372_1_En_5_Figh_HTML.png)

一个输出页面的截图。它展示了 `t1`、`t2` 和 `t3` 的元素。`t1` 包含 0 和 1，`t2` 包含 0、1、0、1、0 和 1，`t3` 包含 0、1、0、1、0、1、0、1、0 和 1。它包含一个带有框架和对象的类构造函数。全局框架有 `t1`、`t2` 和 `t3`，以及上述元素。

1.  (iii)

    **成员运算符**：`in` 运算符检查一个元素是否是元组的成员。它返回一个布尔值。

**示例**

```python
pandavas = ('Dharmaraj', 'Bheem', 'Arjun', 'Nakul', 'Sahadev')
print('Nakul' in pandavas)
print('Karna' in pandavas)
```

**输出**

```
True
False
```

## 5.5 元组上的函数

由于元组对象是不可变的，因此为常用操作提供了有限数量的库函数。

1.  (i)

    `len`(*tuple_object*)

    返回 *tuple_object* 中的元素数量。

2.  (ii)

    `sum`(*tuple_object*)

    返回 *tuple_object* 的元素之和。它要求元组元素为数值数据类型（`int`、`float`、`complex`）。

3.  (iii)

    `min`(*tuple_object*)

    返回 *tuple_object* 的最小元素。元组元素必须是整数、浮点数、字符串数据类型。

4.  (iv)

    `max`(*tuple_object*)

    返回 *tuple_object* 的最大元素。元组元素必须是整数、浮点数、字符串数据类型。

**示例**

```python
# Functions on Tuples
tuple_int = (10, 0,-5,29,56,-100)
tuple_num = (3.14, 0, 50, -10.5)
tuple_complex = ( 1+2j, 3-8j, 2.5+6j)
tuple_strings = ("Bheem", "Nakul", "Arjun")
print("Length of tuple_strings : ", len(tuple_strings))
print("Minimum element in tuple_int : ", min(tuple_int))
print("Maximum element in tuple_num : ", max(tuple_num))
print("Maximum element in tuple_strings:", max(tuple_strings))
print("Sum of tuple_num elements : ", sum(tuple_num))
print("Sum of tuple_complex elements :", sum(tuple_complex))
```

**输出**

```
Length of tuple_strings : 3
Minimum element in tuple_int : -100
Maximum element in tuple_num : 50
Maximum element in tuple_strings: Nakul
Sum of tuple_num elements : 42.64
Sum of tuple_complex elements : (6.5+0j)
```

1.  (v)

    **排序**：元组对象的元素可以按升序或降序排序。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq1.png)

`sorted`(*tuple_object, reverse*)

*reverse* 参数值可以是 `True` 或 `False`。默认值为 `False`。如果设置为 `True`，则元素按降序排序。

作为参数传递的 *tuple_object* 不会被修改。函数返回排序后的元组，然后可以将其赋值给另一个元组对象。

**示例**

```python
tuple_num = (3.14, 0, 50, -10.5)
print("Tuple elements : ", tuple_num)
print("Elements in sorted order : ", sorted(tuple_num))
print("Elements in descending sorted order : ",
      sorted(tuple_num, reverse=True))
# Original list does not change
print("Tuple elements after sorting : ", tuple_num)
```

**输出**

![](img/547372_1_En_5_Figi_HTML.png)

一个输出页面的截图。它包含元组元素 3.14、0、50 和负 10.5，以及排序后的顺序、降序排序后的顺序和排序后的顺序。它包含一个带有框架和对象的类构造函数。全局框架有一个元组数，其元组元素 3.14、0、50 和负 10.5 位于索引 0 到 3。

要使参数 *tuple_object* 按排序顺序排列，请在应用函数后将其赋值给同一个变量。

**示例**

```python
tuple_num = sorted(tuple_num)
print("Elements after sorting and reassigning : ", tuple_num)
```

**输出**

```
Elements after sorting and reassigning : [-10.5, 0, 3.14, 50]
```

**注意：** 比较操作不支持复数和布尔值。因此，包含复数或布尔值的元组对象无法排序。

1.  (vi)

    **反转元组元素的顺序：** 可以使用 `reversed()` 函数反转元素的顺序。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq2.png)

`reversed`(*tuple_object*)

返回一个反转对象，然后可以将其转换为元组。

*tuple_object* 不会被修改（*元组*是不可变的）。

**示例**

```python
# Reverse tuple elements
tuple_int = (10, 0,-5,29,56,-100)
print("Tuple elements : ", tuple_int)
tuple_reverse = reversed(tuple_int)
print("After reversed() function : ", tuple_reverse)
print("convert reversed object to tuple: ", tuple(tuple_reverse))
# original tuple does not change
print("Elements of original tuple -> tuple_int :", tuple_int)
```

**输出**

```
Tuple elements : (10, 0, -5, 29, 56, -100)
After reversed() function : <reversed object at 0x7f0373554690>
convert reversed object to tuple : (-100, 56, 29, -5, 0, 10)
Elements of original tuple -> tuple_int : (10, 0, -5, 29, 56, -100)
```

1.  (vii)

    `any()`

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq3.png)

    `any`(*tuple_object*)

如果其任何一个元素为真，则函数返回 true。否则返回 false。任何非空对象都为真。空对象（如空字符串、数值 0）为假。

**示例**

```python
t1 = (10, 0, False, "Hello")
t2 = (0, False, "")
print("Any one of the element of t1 is True : ", any(t1))
print("Any one of the element of t2 is True : ", any(t2))
```

**输出**

![](img/547372_1_En_5_Figj_HTML.png)

一个输出页面的截图。它指出如果 `t1` 的任何一个元素为真，则返回 true，对于 `t2` 则返回 false。它包含一个带有框架和对象的类构造函数。全局框架有 `t1` 和 `t2`，分别具有元组元素 10 0 false hello 和 0 false 双连字符。

1.  (viii)

    `all()`

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq4.png)

    `all`(*tuple_object*)

如果所有元组元素都为真，则返回 true。否则返回 false。

**示例**

```python
t1 = (10, 3-2j, True, "Hello")
t2 = (0, 3-2j, True, "Hello") # First element 0 is False
print("Whether all the elements of t1 are True : ", all(t1))
print("Whether all the elements of t2 are True : ", all(t2))
```

**输出**

```
Whether all the elements of t1 are True : True
Whether all the elements of t2 are True : False
```

## 5.6 元组对象上的方法

由于元组是不可变对象，因此适用的方法非常少。

1.  (i)

    `count()`

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq5.png)

    *tuple_object*.`count`(*element*)

    返回 *element* 在 *tuple_object* 中出现的次数。如果元素不在元组中，则返回零。

**示例**

```python
rating = (4,3,5,2,1,4,5,1,2,5)
```



print("5 分评级的频率 : ", rating.count(5))

print("1 分评级的频率 : ", rating.count(1))

print("0 分评级的频率 : ", rating.count(0))

**输出**

5 分评级的频率 : 3

1 分评级的频率 : 2

0 分评级的频率 : 0

1.  (ii)

    `index()`: 在元组对象的指定索引范围内，查找指定元素首次出现的索引。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq6.png)

          *tuple_object.*`index`(*element, start, end*)

*element*: 要搜索的元素

*start:* 开始搜索的索引。可选，默认值为 0。

*end:* 搜索结束的索引。*end* 值不包含在内。可选，默认值为元组的长度。如果指定了 *end*，则也必须指定 *start*。

返回元素首次出现的索引。如果未找到，则抛出错误。

**示例**

rating = (4,3,5,2,1,4,5,1,2,5)

print("5 首次出现的位置 : ", rating.index(5))

print("从索引 2 开始，4 首次出现的位置 : ", rating.index(4,2))

print("在索引 0 和 3 之间，2 首次出现的位置 : ", rating.index(2, 0,3))

**输出**

5 首次出现的位置 : 2

从索引 2 开始，4 首次出现的位置 : 5

—————————————————————————

ValueError       Traceback (most recent call last)

![$${<}$$](img/547372_1_En_5_Chapter_TeX_IEq7.png)ipython-input-17-92452159b955![$${>}$$](img/547372_1_En_5_Chapter_TeX_IEq8.png) in <module> ()

      2 print("5 首次出现的位置 : ", rating.index(5))

      3 print("从索引 2 开始，4 首次出现的位置 : ",
rating.index(4,2))

—-> 4 print("在索引 0 和 3 之间，2 首次出现的位置 : ", rating.index(2, 0,3))

ValueError: tuple.index(x): x not in tuple

## 5.7 类型转换

像列表、字符串这样的可迭代对象，可以使用 `tuple()` 函数转换为元组对象。

1.  (i)

    **列表转元组**：列表的每个元素按相同顺序成为元组的元素。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq9.png)

          `tuple`(*list_object*)

**示例**

```python
# 列表转元组
rating_list = [4,3,5,2,1,4,5,1,2,5]
rating_tuple = tuple(rating_list)
print("对象数据类型为 : ", type(rating_list),
type(rating_tuple))
print(rating_tuple)
```

**输出**

![](img/547372_1_En_5_Chapter_Figk_HTML.png)

输出页面的截图。它显示对象数据类型为列表和元组，以及一个包含框架和对象的类构造函数。全局框架中有一个评级列表和一个评级元组，包含相同的列表和元组元素：4 3 5 2 1 4 5 1 2 5。

1.  (ii)

    **元组转列表**：元组的每个元素按相同顺序成为列表的元素。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq10.png)

          `list`(*tuple_object*)

**示例**

```python
# 元组转列表
grades_tuple = (9.4, 6.7, 8, 5.6, 7.2)
grades_list = list(grades_tuple)
print("对象数据类型为 : ", type(grades_tuple),
type(grades_list))
print("grades_list 的元素 : ", grades_list)
```

**输出**

对象数据类型为 : <class 'tuple'> <class 'list'>

grades_list 的元素 : [9.4, 6.7, 8, 5.6, 7.2]

1.  (iii)

    **字符串转元组**：字符串的每个字符按相同顺序成为元组的元素。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq11.png)

          `tuple`(*string_object*)

**示例**

```python
# 字符串转元组
s1 = "Hello World"
t1 = tuple(s1)
print("对象数据类型为 : ", type(s1), type(t1))
print("元组的元素 : ", t1)
```

**输出**

![](img/547372_1_En_5_Chapter_Figl_HTML.png)

输出页面的截图。它显示对象数据类型为字符串和元组，元组的元素为 h e l l o 空格 w o r l d，以及一个包含框架和对象的类构造函数。全局框架中有一个 s1，其文本为 Hello World，以及一个 t1，指向对象中的元组元素 h e l l o 空格 w o r l d。

1.  (iv)

    **元组转字符串**：可以使用 `join()` 方法将元组的元素连接起来形成字符串。

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq12.png)

          `"".join`(*tuple_object*)

**示例**

```python
# 元组转字符串
t1 = ( 'P', 'y', 't', 'h', 'o', 'n')
t2= ( "Hello", "Arjun", "Awesome!")
s1 = "".join(t1) # 元组的元素无空格连接
s2= " ".join(t2) # 元组的元素用空格连接
print("元组 t1 转换为字符串 : ",s1)
print("元组 t2 转换为字符串 : ",s2)
```

**输出**

元组 t1 转换为字符串 : Python

元组 t2 转换为字符串 : Hello Arjun Awesome!

1.  (v)

    **元组转布尔值**

    ![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq13.png)

          `bool`(*tuple_object*)

    如果 *tuple_object* 非空，函数返回 *true*，否则返回 *false*。

**示例**

```python
# 元组转布尔值
t1 = ()
t2= (10,3.14,0)
# 空对象为 False
b1 = bool(t1)
print("b1 的值 : ",b1)
# 非空对象为 True
b2 = bool(t2)
print("b2 的值 : ",b2)
```

**输出**

![](img/547372_1_En_5_Chapter_Figm_HTML.png)

输出页面的截图。它包括 b1 的值为 false，b2 的值为 true，以及一个包含框架和对象的类构造函数。全局框架中有 t1、t2、b1 和 b2。t1 是一个空元组，t2 包含元组元素 10 3.14 0，b1 的值为 false，b2 的值为 true。

**注意**：元组对象也可以转换为其他对象，如集合，这将在后续章节中讨论。

## 5.8 迭代元组对象

元组对象的每个元素可以在 `for` 循环中使用 `in` 运算符访问。

**示例**

```python
# 使用 in 运算符
t1 = (10, 3-2j, True, "Hello")
for element in t1:
   print(type(element))
```

**输出**

<class 'int'>

<class 'complex'>

<class 'bool'>

<class 'str'>

## 5.9 解包

可以通过解包元组对象，将元组元素赋值给单个变量。这是通过将元组对象赋值给多个变量来完成的。赋值运算符左侧的变量数量应与元组中的元素数量相同。

**示例**

```python
# 解包元组元素
t1= (8.5, 'A')
cgp, grade = t1
print("CGP : ", cgp)
print("成绩 : ", grade)
```

**输出**

CGP : 8.5

成绩 : A

**示例**

```python
t1= (8.5, 'A', 'Arjun')
cgp, grade = t1
print("CGP : ", cgp)
print("成绩 : ", grade)
```

**输出**

ValueError       Traceback (most recent call last)

<ipython-input-3-01a4010845a9> in <module>()

      1 t1= (8.5, 'A', 'Arjun')

—-> 2 cgp, grade = t1

      3 print("CGP : ", cgp)

      4 print("成绩 : ", grade)

ValueError: too many values to unpack (expected 2)

**注意**：在上面的示例中，元组对象有三个元素，但解包时只提供了两个变量。

## 5.10 枚举

对元组对象的枚举操作与对列表对象的操作相同。它为元组的每个元素创建一个 (*element, index*) 对的元组。索引从 *start_index* 开始，每个后续元素递增。它返回一个枚举对象，然后可以使用类型转换将其转换为元组。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq14.png)

      `enumerate`(*tuple_object, start_index*)

*start_index* 是可选的，默认值为 0。

**示例**

```python
# 枚举
days=('Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday')
t = enumerate(days,2)
print("t 的数据类型 : ", type(t))
print("将枚举对象转换为元组后 : \n", tuple(t))
```

**输出**

t 的数据类型 : < class 'enumerate' >



将枚举转换为元组后：

`((2, 'Tuesday'), (3, 'Wednesday'), (4, 'Thursday'), (5, 'Friday'), (6, 'Saturday'))`

## 5.11 拉链操作

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_5_Chapter_TeX_IEq16.png)

`zip`(*元组对象 1, 元组对象 2*)

通过配对参数元组对象的对应元素来创建一个新元组。它返回一个拉链对象，该对象随后可以转换为元组。

**示例**

```python
# 拉链两个元组
cgp=(5,6,7,8,9)
grades=('D', 'C', 'B', 'A', 'O')
result= zip(cgp,grades)
print("结果的数据类型 : ", type(result))
print("将拉链对象转换为元组后 : ",tuple(result))
```

**输出**

![](img/547372_1_En_5_Fign_HTML.png)

一个输出页面的截图。它显示结果的数据类型为类 Zip，将拉链对象转换为元组后为包含 5 D, 6 C, 7 B, 8 A, 9 O 的元组。一个类构造函数有框架和对象。全局框架中 c g p 是元组 5 6 7 8 9，grades 是元组 D C B A O，results 是拉链实例。

**练习**

1.  通过从用户获取输入来创建一个元组对象。
2.  从用户处接受星期几的名称，并显示该天在一周中的数字。当输入无效的日期名称时退出。假设星期日为 0。
3.  给定两个元组对象，通过添加输入元组的对应值来创建一个新的元组对象。
4.  通过移除输入元组的重复元素来生成一个新元组。
5.  获取包含学生 CGP 的输入，以空格分隔。编写一个用户自定义函数来统计 CGP 超过 7 的学生人数。使用元组对象。
6.  获取包含学生成绩的输入，以空格分隔。显示每个等级的计数。
7.  获取 N 名学生的四门科目分数，并创建一个包含每个学生总分的元组。
8.  给定一个元组对象，检查它是否是嵌套元组。
9.  编写一个函数来检查输入元组的所有元素是否具有相同的数据类型。
10. 显示元组元素的数据类型。

**复习题**

1.  以下哪项不是元组？
    (a) `(3.14,)`
    (b) `(5, 3.14)`
    (c) `(10, [1,2])`
    (d) `3.14`
2.  以下代码的输出是什么？
    ```python
    t = (4,5,6,7,8)
    print(t[2:-1])
    ```
    (a) `(6, 7)`
    (b) `(4, 5)`
    (c) `(7, 8)`
    (d) 产生错误
3.  以下代码的输出是什么？
    ```python
    t = (3, 'Python', (1,2,4), True)
    print(len(t))
    ```
    (a) `7`
    (b) `4`
    (c) `5`
    (d) 产生错误
4.  以下代码的输出是什么？
    ```python
    t = (3, 'Python', (1,2,4), True)
    print(t[1][-1])
    ```
    (a) `True`
    (b) `n`
    (c) `(1,2,4)`
    (d) `4`
5.  以下代码的输出是什么？
    ```python
    print(list(tuple('Hello')))
    ```
    (a) `('H', 'e', 'l', 'l', 'o')`
    (b) `['H', 'e', 'l', 'l', 'o']`
    (c) `['Hello']`
    (d) `('Hello')`
6.  以下代码的输出是什么？
    ```python
    t = tuple('Welcome Python')
    print(t.count('o'))
    ```
    (a) `2`
    (b) `0`
    (c) `1`
    (d) 产生错误
7.  以下代码的输出是什么？
    ```python
    sorted(tuple('python'))
    ```
    (a) `['hnopty']`
    (b) `('h', 'n', 'o', 'p', 't', 'y')`
    (c) `['hnopty']`
    (d) `['h', 'n', 'o', 'p', 't', 'y']`
8.  以下代码的输出是什么？
    ```python
    a, b = (2, (5,10))
    print(b * a)
    ```
    (a) `(5, 10, 5, 10)`
    (b) `30`
    (c) `(5, 5, 10, 10)`
    (d) `(15,15)`
9.  以下代码的输出是什么？
    ```python
    t = (3, 'Python', (1,2,4), True)
    print(max(t))
    ```
    (a) `4`
    (b) `True`
    (c) `y`
    (d) 产生错误
10. 以下代码的输出是什么？
    ```python
    t = ( 10, –5, 3.14, True)
    print(sum(t))
    ```
    (a) `8.14`
    (b) `9.14`
    (c) `5`
    (d) 产生错误

© 作者 2024A. L. Muddana, S. VinayakamPython for Data Science[`doi.org/10.1007/978-3-031-52473-8_6`](https://doi.org/10.1007/978-3-031-52473-8_6)

# 6. 内置数据结构：集合

A. Lakshmi Muddana^(1  ) 和 Sandhya Vinayakam^(1  )(1)印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系 A. Lakshmi Muddana（通讯作者）邮箱：kapoor@anebooks.comSandhya Vinayakam 邮箱：sunil@anebooks.com

集合是 Python 的内置数据结构，类似于数学中的集合。集合是项目的集合，项目是无序的。项目也称为元素。集合中的元素是唯一的，这意味着集合没有重复元素。元素可以是不同的数据类型，但必须是不可变类型，如常量、字符串、元组等。集合对象通常用于从列表和元组中移除重复项。与列表、元组、字符串等类似，集合对象也可以用 `for` 循环迭代。与列表对象相比，集合对象中元素的成员测试优化得更好。

集合元素包含在花括号 `{ }` 中，并用逗号分隔。

## 6.1 创建集合对象

1.  **空集**使用 `set` 类的构造函数创建。

**示例**

```python
# 创建一个空集
s1 = set()
print("s1 的数据类型 : ", type(s1))
print("s1 的元素 : ",s1)
```

**输出**

![](img/547372_1_En_6_Figa_HTML.png)

一组程序代码的截图，打印了使用 set 类构造函数创建的空集的输出。它打印了 s 1 的数据类型和元素，并将全局框架映射到对象的空集。

与列表、元组等其他数据结构不同，空集不能使用空花括号 `{ }` 创建，因为相同的花括号也用于字典对象。

**示例**

```python
# 空 { } 创建一个空字典对象，而不是集合对象
s2 = {}
print("s2 的数据类型 : ", type(s2))
print("s2 的元素 : ",s2)
```

**输出**

```
s2 的数据类型 : <class 'dict'>
s2 的元素 : { }
```

2.  通过将元素包含在 `{ }` 中来创建一个**非空集**。如果指定了任何重复元素，它们会自动被移除。

**示例**

```python
s1 ={2,5,3,70,6,0,1,2,6,3}   # 10 个元素
print(type(s1))
# 重复项将被移除
print("集合中的元素数量 : ", len(s1))
print("集合元素是 : ",s1)   # 重复项已被移除
```

**输出**

![](img/547372_1__En_6_Figb_HTML.png)

一组程序代码的截图，通过将元素包含在数组中来打印非空集的输出。它打印了类 set，并将全局框架映射到对象的填充集。

## 6.2 集合的属性

1.  **无重复元素**：集合不包含重复元素。如果指定了，它们会自动被移除。在上面的例子中，元素 2、3、6 重复了两次，这些都被移除了。因此，元素数量是 7 而不是 10。

2.  **集合元素只能是不可变对象**，如常量、字符串、元组，但不能是可变对象，如列表、集合、字典。

**示例**

```python
# 集合元素不能是可变对象
s2 = {3.14, "Apple", True, ["A Grade", "B Grade"] }
print("集合的元素 : ", s2)
```



**输出**

```
TypeError       Traceback (most recent call last)

< ipython-input-3-58782a8688a9 > in < module >()

      1 # Sets can not have mutable elements like Lists, Dictionaries, Sets

—-> 2 s2 = {3.14, “Apple”, True, [“A Grade”, “B Grade”] }

      3 print(“Elements of set : ”, s2)

TypeError: unhashable type: ‘list’
```

在上面的例子中，由于其中一个元素是可变的列表对象，因此产生了错误。

1.  (iii)

    **集合元素是无序的**：集合元素之间没有顺序。因此，不能使用索引来访问元素。

2.  (iv)

    单个集合对象可以包含不同不可变对象的组合。

**示例**

```python
# set elements are of mixed data types

s1 = { 3.14, “Apple”, True, 10+5j, (“A Grade”, “B Grade”) }

print(“Elements of set : ”, s1)
```

**输出**

![](img/547372_1_En_6_Figc_HTML.png)

一个程序代码集的截图，打印了包含不同不可变对象组合的单个对象集的输出。它打印了集合的元素，并通过一个复杂实例映射了全局框架和元组。

在上面的例子中，

*   集合对象具有不同的数据类型，如常量、布尔值、字符串、元组和复数。

*   元素在赋值中指定的顺序与存储在对象中的顺序不同，因为集合元素是无序的。

## 6.3 成员测试

由于集合元素是无序的，因此不能使用索引来访问集合的元素。但可以使用 `in` 运算符来访问元素。

**示例**

```python
# round off the grades

grades = {7.5, 8.0, 6.4, 9.6, 5.3}

for element in grades:

   print(round(element,0), end=“ ” )
```

**输出**

```
5.0 6.0 8.0 8.0 10.0
```

`in` 运算符检查一个元素是否在集合中。如果元素在集合中，则返回 `True`，否则返回 `False`。

![$$\boxed {\textbf{Syntax}}$$](img/547372_1_En_6_Chapter_TeX_IEq1.png)

      *element* `in` *set_object*

**示例**

```python
# Membership testing results in True or False

colors = { “Red”, “Green”, “Blue”, “Yellow”}

x = “Green”

print(“Whether Black is member of the set : ”, “Black” in colors)

print(“Whether Green is member of the set : ”, x in colors)
```

**输出**

```
Whether Black is member of the set : False

Whether Green is member of the set : True
```

## 6.4 集合对象上的函数

Python 在集合对象上提供了许多预定义函数。以下是集合上的聚合函数。

![$$\begin{aligned} \begin{array}{lll} \text {(i)} &amp;{} \textbf{len}({ set\_object}) &amp;{} \text {returns number of elements in the set.}\\ \text {(ii)} &amp;{}\textbf{max}({ set\_object})&amp;{} \text {returns maximum elements in the set.}\\ \text {(iii)} &amp;{} \textbf{min}({ set\_object}) &amp;{} \text {returns minimum elements in the set.} \\ \text {(iv)} &amp;{}\textbf{sum}({ set\_object}) &amp;{} \text {returns sum of all the elements in the set.} \end{array} \end{aligned}$$](img/547372_1_En_6_Chapter_TeX_Equ1.png)

**示例**

```python
grades = {7.5, 8.0, 6.4, 9.6, 5.3, 7.5}

print(‘Data type of grades object : ’, type(grades))

print(“Set elements are : ”,grades)

print(‘Number of elements in the set : ’, len(grades))

print(‘Maximum element in the set : ’, max(grades))

print(‘Minimum element in the set : ’, min(grades))

print(‘Sum of set elements : ’, sum(grades))
```

**输出**

```
Data type of grades object : <class ‘set’>

Set elements are: {5.3, 6.4, 7.5, 8.0, 9.6}

Number of elements in the set : 5

Maximum element in the set : 9.6

Minimum element in the set : 5.3

Sum of set elements : 36.8
```

**注意：** `sum()` 函数只能应用于仅包含数字元素的集合。`min()`、`max()` 函数可以应用于仅包含数字元素的集合或仅包含字符串元素的集合。

## 6.5 集合对象上的方法

集合对象是可变的。可以添加新元素或删除现有元素，但不能修改元素的值。以下是向集合添加元素或从集合中删除元素的方法。

1.  (i)

    **添加**：向集合中添加元素。

1.  (a)

    `add()` 方法将指定的元素添加到集合对象中。

    `set_object.add(element)`

    要添加的 `element`。

    该方法返回修改后的 `set_object`。

    **示例**

    ```python
    # add an element

    odd_num = { 21,15,7, 19}

    print(“Set elements are : ”, odd_num)

    odd_num.add(11)

    odd_num.add(50)

    print(“Set elements after adding 11,50: ”, odd_num)
    ```

    **输出**

    ```
    Set elements are : {7, 15, 19, 21}

    Set elements after adding 11,50: {7, 11, 15, 19, 50, 21}
    ```

1.  (b)

    `update()` 方法向集合对象中添加多个元素。

    `set_object.update(object)`

    `object` 可以是列表、元组、集合、字典、字符串。

    返回更新后的 `set_object`。

    **示例**

    ```python
    # add multiple elements to the set

    odd_num = { 21,15}

    print(“Set elements are : ”, odd_num)

    odd_num.update({15,23})       # update using set object

    print(“Set elements after updating with set object : ”, odd_num)

    odd_num.update([27,29])       # update using list object

    print(“Set elements after updating with list object : ”, odd_num)
    ```

    **输出**

    ```
    Set elements are : {21, 15}

    Set elements after updating with set object : {23, 21, 15}

    Set elements after updating with list object : {15, 21, 23, 27, 29}
    ```

1.  (ii)

    **删除**：从集合中删除元素。

1.  (a)

    `remove()` 方法从集合中删除指定的元素。

    `set_object.remove(element)`

    返回修改后的 `set_object`。

    如果 `element` 在集合中不存在，则引发错误。

    **示例**

    ```python
    # remove method on sets

    odd_num = { 21,15,9,7,19}

    print(“Set elements are : ”,odd_num)

    odd_num.remove(21)

    print(“Set elements after removing 21 : ”, odd_num)

    odd_num.remove(50)      # error if element is not in the set
    ```

    **输出**

    ```
    Set elements are : {7, 9, 15, 19, 21}

    Set elements after removing 21 : {7, 9, 15, 19}
    ```

    ```
    ——————————————————————————

    KeyError       Traceback (most recent call last)

    <ipython-input-7-4b474c41d6f9> in <module>()

          4 Odd_num.remove(21)

          5 print(“Set elements after removing 21 : ”, Odd_num)

    —-> 6 Odd_num.remove(50)

          7

    KeyError: 50
    ```

1.  (b)

    `discard()` 方法与 `remove()` 方法类似，用于删除指定的元素。但区别在于，如果元素在集合中不存在，则不会产生错误。

    `set_object.discard(element)`

    返回修改后的 `set_object`。

    **示例**

    ```python
    # discard method on sets

    odd_num = { 21, 15, 9, 7, 19}

    print(“Set elements are : ”,odd_num)

    odd_num.discard(21)

    print(“Set elements after removing 21 : ”, odd_num)

    odd_num.discard(50)      # generates no error

    print(“Set elements after discard 50 : ”,odd_num)
    ```

    **输出**

    ```
    Set elements are : {7, 9, 15,19, 21}

    Set elements after removing 21 : {7, 9, 15, 19}

    Set elements after discard 50 : {7, 9, 15, 19}
    ```

1.  (c)

    `pop()` 方法从集合中删除一个任意元素。它返回被删除的元素，并且 `set_object` 也会被更新。如果集合为空，则引发错误。

    `set_object.pop()`

    **示例**

    ```python
    # pop method on sets

    odd_num = { 15, 21, 19}

    print(“Set elements are : ”,odd_num)

    print(“Deleted element is : ”, odd_num.pop())

    print(“Set elements after pop : ”, odd_num)

    print(“Deleted element is : ”, odd_num.pop())

    print(“Deleted element is : ”, odd_num.pop())

    print(“Set elements after pop : ”, odd_num)

    odd_num.pop()       # error if empty set
    ```

    **输出**

    ```
    Set elements are : {19, 21, 15}

    Deleted element is : 19

    Set elements after pop : {21, 15}

    Deleted element is : 21

    Deleted element is : 15

    Set elements after pop : set()
    ```

    ```
    ——————————————————————————

    KeyError       Traceback (most recent call last)

    <ipython-input-2-96b802048700> in <module>()

          7 print(“Deleted element is : ”, odd_num.pop())

          8 print(“Set elements after pop : ”, odd_num)

    —-> 9 odd_num.pop() # error if empty set

    KeyError: ‘pop from an empty set’
    ```

1.  (d)




### 删除集合中的多个元素

`set_object.difference_update(*elements_to_be_deleted*)`

返回修改后的 `set_object`。

如果元素在集合中不存在，则不会生成错误。

### 示例

```python
# Delete multiple values
Odd_num = {21,15,17, 13, 9, 7, 19}
print("Set elements are : ", Odd_num)
Odd_num.difference_update( {13, 21} )
print("Set elements after deleting 13 & 21 : ", Odd_num)
```

**输出**

```
Set elements are : {7, 9, 13, 15, 17, 19, 21}
Set elements after deleting 13 & 21 : {7, 9, 15, 17, 19}
```

### clear() 方法

`clear()` 方法删除集合的所有元素，但集合对象仍然存在。

`set_object.clear()`

### 示例

```python
# clear method on sets
odd_num = {21, 15, 17, 13, 9, 7, 19}
print("Set elements are : ",odd_num)
odd_num.clear()      # all elements are deleted
print("Set elements after clear operation : ", odd_num)
```

**输出**

```
Set elements are : {7, 9, 13, 15, 17, 19, 21}
Set elements after clear operation : set()
```

**注意**：无法更改特定元素的值，即元素的值不能被修改。

## 6.6 集合操作

集合操作（如并集、交集、差集等）可以使用预定义的方法或运算符应用于集合对象。这些操作类似于数学中的集合操作。

考虑以下用于集合操作的集合对象：

```python
left_op = {3, 5, 7, 9, 12, 15}
right_op= {21, 15, 12, 18}
```

### (i) 并集

**并集**操作返回一个包含两个操作数集合中所有元素的新集合对象。这可以使用 `union()` 方法或 `|`（管道符号）运算符来完成。操作后，操作数集合不会被修改。

**示例**

```python
# Set Union
print("Union operation using union() method : ", left_op.union(right_op))
print("Union operation using | operator : ", left_op |right_op)
print("Elements of left_op after the operation : ", left_op)
print("Elements of right_op after the operation : ", right_op)
```

**输出**

```
Union operation using union() method : {3, 5, 7, 9, 12, 15, 18, 21}
Union operation using | operator : {3, 5, 7, 9, 12, 15, 18, 21}
Elements of left_op after the operation : {3, 5, 7, 9, 12, 15}
Elements of right_op after the operation : {18, 12, 21, 15}
```

### (ii) 交集

**交集**操作返回一个包含两个操作数集合中共同元素的新集合对象。这可以使用 `intersection()` 方法或 `&` 运算符来完成。操作后，操作数集合不会被修改。

**示例**

```python
# Set intersection
print("Using intersection() method:",left_op.intersection(right_op))
print("Using & operator : ",left_op & right_op)
print("Elements of left_op after the operation: ", left_op)
print("Elements of right_op after the operation: ", right_op)
```

**输出**

```
Using intersection() method: {12, 15}
Using & operator : {12, 15}
Elements of left_op after the operation: {3, 5, 7, 9, 12, 15}
Elements of right_op after the operation: {18, 12, 21, 15}
```

### (iii) intersection_update()

`intersection_update()` 方法用两个操作数集合的共同元素更新左操作数集合。返回值为 `None`。

**示例**

```python
# Set intersection update
print("Intersection_update returns:",
      left_op.intersection_update(right_op))
# Left operand set gets modified
print("Elements of left_op :",left_op)
# Right operand set not modified
print("Elements of right_op :",right_op)
```

**输出**

```
Intersection_update returns: None
Elements of left_op : {12, 15}
Elements of right_op : {18, 12, 21, 15}
```

### (iv) 差集

**差集**操作返回一个包含在左操作数集合中但不在右操作数集合中的元素的新集合对象。两个操作数集合都不会被修改。

这可以使用 `difference()` 方法或 `-` 运算符来完成。

**示例**

```python
# Set difference
left_op = { 3, 5, 7, 9, 12, 15}
right_op = { 21, 15, 12, 18}
print("Using difference() method : ",
left_op.difference(right_op))
print("Using - operator :",left_op - right_op)
# operand sets are not modified
print("Elements of left_op : ", left_op)
print("Elements of right_op : ", right_op)
```

**输出**

```
Using difference() method : {9, 3, 5, 7}
Using - operator : {9, 3, 5, 7}
Elements of left_op : {3, 5, 7, 9, 12, 15}
Elements of right_op : {18, 12, 21, 15}
```

### (v) difference_update()

`difference_update()` 方法用在左操作数中但不在右操作数中的元素更新左操作数集合。返回值为 `None`。

**示例**

```python
# Set difference update
left_op = { 3, 5, 7, 9, 12, 15}
right_op = { 21, 15, 12, 18}
print("Using difference_update(): ",
left_op.difference_update(right_op))
# Left operand set modified
print("Elements of left_op : ", left_op)
# Right operand set not modified
print("Elements of right_op : ", right_op)
```

**输出**

```
Using difference_update(): None
Elements of left_op : {3, 5, 7, 9}
Elements of right_op : {18, 12, 21, 15}
```

### (vi) symmetric_difference()

`symmetric_difference()` 返回一个包含在左操作数集合或右操作数集合中但不同时在两者中的元素的新集合。两个操作数集合都不会被修改。

**示例**

```python
# Symmetric difference
left_op = { 1, 3, 5, 7, 9, 12, 15}
right_op = { 21, 15, 12, 18}
print("Symmetric Difference : ",
left_op.symmetric_difference(right_op))
# Left operand set not modified
print("Elements of left_op :",left_op)
# Right operand set not modified
print("Elements of right_op :", right_op)
```

**输出**

```
Symmetric Difference : {1, 3, 5, 7, 9, 18, 21}
Elements of left_op : {1, 3, 5, 7, 9, 12, 15}
Elements of right_op : {18, 12, 21, 15}
```

### (vii) symmetric_difference_update()

`symmetric_difference_update()` 用在左操作数集合或右操作数集合中但不同时在两者中的元素更新左操作数集合。返回值为 `None`。

**示例**

```python
# Symmetric difference update
left_op = { 1, 3, 5, 7, 9, 12, 15}
right_op = { 21, 15, 12, 18}
print('Return value : ',
left_op.symmetric_difference_update(right_op))
# Left operand set is modified
print("Elements of left_op :", left_op)
# Right operand set is not modified
print("Elements of right_op :", right_op)
```

**输出**

```
Return value : None
Elements of left_op : {1, 3, 5, 7, 9, 18, 21}
Elements of right_op : {18, 12, 21, 15}
```

在上面的示例中，共同元素 12 和 15 从左操作数中删除，但右操作数保持不变。

### (viii) copy()

`copy()` 方法创建集合对象的浅拷贝。原始对象和拷贝对象不受向任一对象添加或删除元素的影响。

**示例**

```python
colors = { "Red", "Green", "Blue", "Yellow"}
colors_new = colors.copy()      # make copy of colors
colors.add('Pink')
colors_new.remove('Green')
print('colors :',colors)
print('colors_new :',colors_new)
```

**输出**

```
colors : {'Pink', 'Yellow', 'Blue', 'Red', 'Green'}
colors_new : {'Red', 'Yellow', 'Blue'}
```

### (ix) 集合比较

关系运算符检查集合是否相同，或者一个集合是否是另一个集合的子集或超集。运算结果为 `True` 或 `False`。

`operand1 relational_operator operand2`

- `==`：两个操作数集合是否具有相同的元素。
- `!=`：两个操作数集合是否不具有相同的元素。
- `<`：`operand1` 是否是 `operand2` 的真子集。
- `<=`：`operand1` 是否是 `operand2` 的子集。
- `>`：`operand1` 是否是 `operand2` 的真超集。
- `>=`：`operand1` 是否是 `operand2` 的超集。

**示例**

```python
# Set comparisons using relational operators
colors = { "Red", "Green", "Blue", "Yellow"}
rgb = {"Blue", "Red", "Green"}
print("rgb is proper subset of colors: ", rgb<colors)
print("rgb is subset of colors: ", rgb<=colors)
print("colors is proper superset of rgb: ", colors>rgb)
print("colors is superset of rgb: ", colors>=rgb)
print("whether both the sets are same: ", rgb==colors)
print("whether both the sets are not same: ", rgb!=colors)
```




**输出**

`rgb` 是 `colors` 的真子集：True

`rgb` 是 `colors` 的子集：True

`colors` 是 `rgb` 的真超集：True

`colors` 是 `rgb` 的超集：True

两个集合是否相同：False

两个集合是否不相同：True

1.  (x)

    **子集与超集：** Python 提供了 `issubset()` 和 `issuperset()` 方法来检查一个集合是否是另一个集合的子集或超集。

(a) `set_object1.issubset(set_object2)`

如果 `set_object1` 的所有元素都存在于 `set_object2` 中，则返回 `True`，否则返回 `False`。

此操作与关系运算符 `<=` 相同。

(b) `set_object1.issuperset(set_object2)`

如果 `set_object2` 的所有元素都存在于 `set_object1` 中，则返回 `True`，否则返回 `False`。

此操作与关系运算符 `>=` 相同。

**示例**

```python
# Subset & superset
colors = { “Red”, “Green”, “Blue”, “Yellow”}
rgb = {“Blue”, “Red”, “Green”}
print(“Check for subset using <= operator : ”, rgb<=colors)
print(“Check for subset using issubset() method : ”,rgb.issubset(colors))
print(“Check for superset using >= operator: ”,colors.issuperset(rgb))
print(“Check for superset using issuperset() method: ”,colors>=rgb)
```

**输出**

```
Check for subset using <= operator : True
Check for subset using issubset() method : True
Check for superset using >= operator: True
Check for superset using issuperset() method: True
```

1.  (xi)

    `isdisjoint()` 方法检查两个集合是否没有共同元素。

**示例**

```python
op1={10,20,30}
op2={40,50,60}
op3={20,10,30}
print(“Are the sets op1 & op2 disjoint : ”, op1.isdisjoint(op2))
print(“Are the sets op1 & op3 disjoint : ”, op1.isdisjoint(op3))
```

**输出**

```
Are the sets op1 & op2 disjoint : True
Are the sets op1 & op3 disjoint : False
```

## 6.7 类型转换

像列表、元组、字典和字符串这样的可迭代对象可以转换为集合对象。结果集合中会移除重复的元素。

**示例**

```python
# Type conversions
lst = [2,5,3,70,6,0,1,2,6,3]
st1 = set(lst)
print(“List to Set : ”, st1)      # Duplicates are removed
str1 = “Hello World”
st2 = set(str1)
print(“String to Set : ”, st2)      # Duplicates are removed
tp = (8.5, 7.4, 4.3, 6.2, 4.3, 8.5)
st3 = set(tp)
print(“Tuple to Set : ”, st3)      # Duplicates are removed
grades = {‘O’: 90, ‘A’:80,‘B’:70}
print(“Dict Keys are formed into set : ”,set(grades))
print(“Dict values are formed into set”,set(grades.values()))
print(“Dict items are formed into set : ”,set(grades.items()))
```

**输出**

```
List to Set : {0, 1, 2, 3, 5, 70, 6}
String to Set : {‘l’, ‘W’, ‘r’, ‘ ’, ‘d’, ‘e’, ‘o’, ‘H’}
Tuple to Set : {8.5, 4.3, 6.2, 7.4}
Dict Keys are formed into set : {‘B’, ‘A’, ‘O’}
Dict values are formed into set {80, 90, 70}
Dict items are formed into set : {(‘B’, 70), (‘O’, 90), (‘A’, 80)}
```

## 6.8 集合推导式

类似于列表、元组和字典推导式，集合推导式也提供了一种创建集合对象的简洁方式。它在花括号 `{ }` 中使用 `for` 循环来生成集合的元素。

**示例**：创建一个包含 5 到 10 数字平方的集合。

```python
st = {i*i for i in range(5,11)}
print(“Set elements : ”, st)
```

**输出**

```
Set elements : {64, 36, 100, 81, 49, 25}
```

**示例**：创建一个包含列表元素平方根的集合，结果四舍五入到两位小数。

```python
import math
st = { round(math.sqrt(i),2) for i in [10, 20,30,40,50]}
print(“Set elements : ”, st)
```

**输出**

```
Set elements : {3.16, 4.47, 5.48, 6.32, 7.07}
```

**示例**：使用嵌套 for 循环生成集合对象。

```python
st ={ i+j for i in range(1,6) for j in [10,20,30,40,50] if (i+j) % 3 ==0 }
print(“Set elements : ”,st)
```

**输出**

```
Set elements : {33, 42, 12, 45, 15, 51, 21, 54, 24}
```

## 6.9 冻结集合

集合对象是可变的。但可以使用 `frozenset()` 函数将其变为不可变。

`frozenset(iterable_object)`

`iterable_object` 可以是集合、元组、字典、列表等。

返回一个用 `iterable_object` 的元素初始化的冻结集合对象。

如果未指定 `iterable_object`，则返回空的冻结集合。

1.  (i)

    创建一个冻结集合对象

**示例**

```python
# create frozen set from list, dictionary
lst = [1,3,5,7]
frozen_lst = frozenset(lst)
print(‘Frozen set from list : ’, type(frozen_lst), frozen_lst)
dct = {‘A’:‘Good’, ‘B’:‘Average’, ‘C’:‘Satisfactory’ }
frozen_dct = frozenset(dct)
print(‘Frozen set from dictionary : ’,type(frozen_dct), frozen_dct)
```

**输出**

![](img/547372_1_En_6_Figd_HTML.png)

一组程序代码的截图，打印了冻结集合对象的输出。它打印了从列表和字典创建的冻结集合，并将全局帧映射到列表、冻结集合实例和对象字典。

如上代码所示，当使用字典对象初始化冻结集合对象时，字典的键成为冻结集合的元素。

1.  (ii)

    冻结集合对象是**不可变的**。

**示例**

```python
# frozen set object is immutable
frozen_set.add(9)
```

**输出**

```
AttributeError       Traceback (most recent call last)
<ipython-input-7-5392b2f37111> in <module>()
      1 # frozen set object is immutable
—-> 2 frozen_set.add(9)
AttributeError: ‘frozenset’ object has no attribute ‘add’
```

当应用 add 操作时，上述代码会生成错误。

1.  (iii)

    冻结集合通常用作字典的键或普通集合对象的元素。

**示例**

```python
# frozen set elements are added to set object
lst = [1,3,5,7]
frozen_lst = frozenset(lst)
st = {10,20,30}   # set object
# adding elements of frozen set to mutable set object
st.update(frozen_lst)
print(‘Elements of st : ’, st)
```

**输出**

```
Elements of st : {1, 3, 20, 5, 7, 10, 30}
```

1.  (iv)

    冻结集合的**操作**：所有不修改操作数集合对象的普通集合对象操作也适用于冻结集合对象。并集、交集、差集、对称差集、复制、子集检查、超集检查和不相交检查都适用于冻结集合。但是，像 add、update、remove、pop、delete、difference_update、symmetric_difference_update、intersection_update 等集合更新操作不适用于冻结集合。

**练习**

1.  1.

    编写一个集合推导式，生成一个包含 100 到 200 之间 10 的倍数的集合。

2.  2.

    使用集合推导式生成一个小于 100 的质数集合。

3.  3.

    给定一个字符串，找出字符串中存在的元音字母。

4.  4.

    创建一个包含名称长度超过五个字符的冻结集合。从用户处接受名称。使用集合推导式。

5.  5.

    给定用户提供的颜色列表，编写一个函数，返回一个 RGB 颜色的冻结集合。

6.  6.

    给定一个包含学生姓名和学生所知编程语言的列表，创建一个知道 Java 编程语言的学生集合。

7.  7.

    从用户处获取两个字符串，并找出字符串中不同字符的数量。

8.  8.

    从给定的输入集合中生成一个实数值集合。使用列表推导式。

9.  9.

    找出集合中第二和第三高的元素。

10.  10.

    按升序显示集合元素。

**复习题**

考虑以下集合并回答下面的问题。

```python
s1 = { ‘Red’,‘Green’, ‘Blue’, ‘Black’}
s2 = { (‘White’,‘Black’) }
```

1.  (1)

    以下代码的输出是什么？

```python
print ( s1 | s2 )
```

1.  (a)

    {‘White’, ‘Black’, ‘Red’, ‘Blue’, ‘Green’}

2.  (b)

    {(‘White’, ‘Black’), ‘Red’, ‘Blue’, ‘Green’, ‘Black’}

3.  (c)

    [‘White’, ‘Black’ , ‘Red’, ‘Blue’, ‘Green’]

4.  (d)

    (‘White’, ‘Black’ , ‘Red’, ‘Blue’, ‘Green’)

1.  (2)

    以下代码的输出是什么？

```python
print(s1[:2])
```

1.  (a)

    Black

2.  (b)

    Green

3.  (c)

    Blue

4.  (d)

    生成错误

1.  (3)

    以下代码的输出是什么？

```python
print(s2-s1)
```

1.  (a)

    {‘Red’, ‘Green’, ‘Blue’}

2.  (b)

    { }

3.  (c)

    {(‘White’, ‘Black’)}

4.  (d)



# 7. 内置数据结构：字典

A. Lakshmi Muddana 和 Sandhya Vinayakam
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系
A. Lakshmi Muddana（通讯作者）邮箱：kapoor@anebooks.com
Sandhya Vinayakam 邮箱：sunil@anebooks.com

字典是 Python 的内置数据结构之一。字典是一种以键-值对形式存储的数据集合，包含在花括号中。键和值由冒号分隔，键-值对之间由逗号分隔。与其他每个元素都是单个值的内置数据结构不同，字典元素是一个键和值的配对。字典对象将一组唯一的键映射到一组值。因此，字典在其他编程语言中也被称为关联数组。最初，字典对象是无序集合，但从 Python 3.7 版本开始，它成为键-值项的有序集合，即对象会维护插入顺序。字典对象是可变的，且没有重复的键。

## 7.1 创建字典对象

1.  (i) **创建一个空字典对象：** 空对象可以通过两种方式创建：
    1.  (a) 使用一对花括号。
    2.  (b) 使用字典类的构造函数。

**示例**

```python
# 创建空字典
dct1 = { }
print("dct1 的数据类型：", type(dct1))
print("dct1 的元素：", dct1)

dct2 = dict()
print("dct2 的数据类型：", type(dct2))
print("dct2 的元素：", dct2)
```

**输出**

![](img/547372_1_En_7_Figa_HTML.png)

一张程序代码截图定义了创建空字典的输出。它打印了 `dct1` 和 `dct2` 的数据类型和元素。它将全局帧中的 `dct1` 和 `dct2` 映射到对象。

1.  (ii) **创建一个非空字典对象：** 键和值由冒号分隔。*键: 值*对由逗号分隔，并包含在花括号 `{ }` 中。

**示例**

```python
dct = {"Name": "Arjun", "Age": 25, "Gender":"Male"}
print("元素为：", dct )
```

**输出**

![](img/547372_1_En_7_Figb_HTML.png)

一张程序代码截图定义了创建非空字典对象的输出。它打印了元素，包括姓名、年龄和性别。它将全局帧中的 `dct` 映射到字典对象。

在上面的例子中，
*键*是 `Name`、`Age`、`Gender`。
*值*是 `Arjun`、`25`、`Male`。

对字典对象使用 `len()` 函数会返回元素的数量，即对象中的键:值对的数量。

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_7_Chapter_TeX_IEq1.png)

`len(dict_object)`

**示例**

```python
# len() : 键值对的数量
print("字典中的元素数量：", len(dct) )
```

**输出**

```
字典中的元素数量：3
```

## 7.2 字典对象的属性

1.  (i) 字典对象的**键**必须是**唯一的**。如果指定了重复的键，则只存在一个键，且最新的值会与该键关联。

**示例**

```python
dct = {"Name": "Arjun", "Age": 25, "Gender":"Male", 'Name' : 'Bheem'}
print(dct)
```

**输出**

```
{'Name': 'Bheem', 'Age': 25, 'Gender': 'Male'}
```

2.  (ii) 字典对象是**可变的**——可以从字典对象中添加或删除**键 : 值**对。示例见第 7.4 节。

3.  (iii) **键必须是不可变对象**，如常量、字符串、元组等，而值可以是可变或不可变对象。

```python
days = {("Saturday","Sunday"): "Weekend" , 90: "A Grade", "B Grade" : 7}
```

在上面的例子中，键是
`("Saturday","Sunday")` 是一个元组
`90` 是一个常量
`"B Grade"` 是一个字符串

## 7.3 访问元素

1.  (i) 字典对象中与键关联的值可以通过两种方式访问

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_7_Chapter_TeX_IEq2.png)

(a) `dict_object[key]`
(b) `dict_object.get(key)`

**示例**

```python
dct = {"Name": "Arjun", "Age": 25, "Gender":"Male"}
print("使用键作为索引：", dct['Age'] )
print("使用 get() 方法：", dct.get('Age'))
```

**输出**

```
使用键作为索引：25
使用 get() 方法：25
```

2.  (ii) 以下方法用于访问字典对象的元素：

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_7_Chapter_TeX_IEq3.png)

(a) `dict_object.keys()` 返回键
(b) `dict_object.values()` 返回值
(c) `dict_object.items()` 返回 *键 :* 值对。

**注意：** *键:*值对被称为字典对象的项。

**示例**

```python
dct = {"Family":"Pandavas", "Name":"Arjun", "Siblings" : 4}
print( "键：",dct.keys())
print( "值：", dct.values())
print( "键-值对：", dct.items())
```

**输出**

```
键：dict_keys(['Family', 'Name', 'Siblings'])
值：dict_values(['Pandavas', 'Arjun', 4])
键-值对：dict_items([('Family', 'Pandavas'),
('Name', 'Arjun'), ('Siblings', 4)])
```

## 7.4 字典对象的操作

字典对象是可变的，即可以添加、删除或修改元素。

1.  (i) 通过在 `[ ]` 中指定*键*并赋一个*值*来**添加**元素到字典。

**示例**

```python
# 添加一个元素
dct = {"Family":"Pandavas", "Name":"Arjun","Siblings" : 4 }
dct['Guru'] = "Dronacharya"
print("添加后：", dct)
```

**输出**

```
添加后：{'Family': 'Pandavas', 'Name': 'Arjun', 'Siblings': 4, 'Guru': 'Dronacharya'}
```

2.  (ii) 使用赋值**修改**给定键的值。

**示例**

```python
# 修改给定键的值
dct = {"Family":"Pandavas", "Name":"Arjun","Siblings" : 4 }
```



### 3. (iii) **删除**指定的键值对。这可以通过多种方式完成：

1.  (a)

    `del dict_object[key]`

    删除指定的键值对后返回 `dict_object`。

2.  (b)

    `dict_object.pop(key)`

    返回被删除的键值对对应的值，并且 `dict_object` 被修改。

3.  (c)

    `dict_object.popitem()`

    删除最后一个键值对，
    以元组形式返回被删除的键值对，并且 `dict_object` 被修改。

4.  (d)

    `dict_object.clear()`

    删除字典的所有条目，但对象本身仍然存在。
    返回空的 `dict_object`。

**示例**

```python
dct= {"Family":"Pandavas", "Name":"Arjun", "Skill": "Shooter", "Siblings" : 4}

# 使用 del 删除
del dct['Skill']
print("使用 del 删除后：", dct)

# 使用 pop() 删除
print('使用 pop 删除对应键的值：',dct.pop('Siblings'))
print("使用 pop 删除后：", dct)

# 使用 popitem() 删除最后一个元素
print('使用 popitem() 删除对应键的值：',dct.popitem())
print("使用 popitem 删除最后一个元素后：",dct)

# 删除所有元素
dct.clear()
print("执行 clear() 操作后：",dct)
```

**输出**

```
使用 del 删除后： {'Family': 'Pandavas', 'Name': 'Arjun', 'Siblings': 4}
使用 pop 删除对应键的值： 4
使用 pop 删除后： {'Family': 'Pandavas', 'Name': 'Arjun'}
使用 popitem() 删除对应键的值： ('Name', 'Arjun')
使用 popitem 删除最后一个元素后： {'Family': 'Pandavas'}
执行 clear() 操作后： { }
```

## 1. (iv)

`del dict_object`

从内存中删除整个对象，该对象将不再存在。

**示例**

```python
dct_new = {1:"One", 2:"Two", 3:"Three"}

# 移除对象
del dct_new
print("执行 del 后：",dct_new)
```

**输出**

```
NameError       Traceback (most recent call last)
<ipython-input-24-a2faf664f778> in <module>()
      2 # 移除对象
      3 del dct_new
----> 4 print("执行 del 操作后：",dct_new)

NameError: name 'dct_new' is not defined
```

### 2. (v)

**将字典对象复制到另一个字典对象**

`dict_object.copy()`

返回一个可以赋值给另一个对象的字典。此操作是浅拷贝，即对原始对象所做的更改不会反映在副本中，反之亦然。

**示例**

```python
# 复制操作
dct = {"Name":"Arjun", "Skill": "Shooter"}
dct_dup = dct.copy()

print("dct 的元素：", dct)
print("dct_dup 的元素：", dct_dup)

dct.popitem()
print("从 dct 删除最后一个元素后的 dct：", dct)
print("从 dct 删除元素后的 dct_dup：", dct_dup)

dct_dup.pop("Name")
print("从 dct_dup 删除 Name 后的 dct_dup：", dct_dup)
print("从 dct_dup 删除元素后的 dct：", dct)
```

**输出**

```
dct 的元素： {'Name': 'Arjun', 'Skill': 'Shooter'}
dct_dup 的元素： {'Name': 'Arjun', 'Skill': 'Shooter'}
从 dct 删除最后一个元素后的 dct： {'Name': 'Arjun'}
从 dct 删除元素后的 dct_dup： {'Name': 'Arjun', 'Skill': 'Shooter'}
从 dct_dup 删除 Name 后的 dct_dup： {'Skill': 'Shooter'}
从 dct_dup 删除元素后的 dct： {'Name': 'Arjun'}
```

### 3. (vi)

使用另一个字典对象的条目来**更新**字典对象。

`dict_object1.update(dict_object2)`

`dict_object2` 的条目被添加到 `dict_object1` 中。
`dict_object2` 不会改变，但 `dict_object1` 会被更新。

**示例**

```python
# 更新操作
capitals = {"USA":"Washington"}
asia = {"India": "Delhi"}

capitals.update(asia)
print("执行 update() 后的 capitals：", capitals)
print("执行 update() 后的 asia：", asia)
```

**输出**

```
执行 update() 后的 capitals： {'USA': 'Washington', 'India': 'Delhi'}
执行 update() 后的 asia： {'India': 'Delhi'}
```

### 4. (vii)

可以使用 `fromkeys()` 方法仅通过指定键来创建字典对象。

`dict.fromkeys(key_list, default_value)`

`key_list`：键的列表
`default_value`：为所有键分配相同的值。这是可选的。如果未指定，则为 `None`。
默认值可以在之后通过更新对象来更改。

返回一个字典，然后可以将其赋值给一个变量。

**示例**

```python
# 使用键创建字典
k = ["Name", "RNo", "Mail Id"]
dct = dict.fromkeys(k)

print("dct 的数据类型：", type(dct))
print("dct 的元素：", dct)
```

**输出**

一组程序代码的截图定义了通过指定键创建字典的输出。它打印数据类型和元素，并将全局帧 d c t 从帧映射到列表和对象字典。

**示例**

```python
marks = ["DBMS", "Python", "OS"]
dct = dict.fromkeys(marks, 40)

print("dct 的数据类型：", type(dct))
print("dct 的元素：", dct)
```

**输出**

一组程序代码的截图定义了通过指定默认键创建字典的输出。它打印数据类型和元素，并将全局帧 d c t 从帧映射到列表和对象字典。

在上面的示例中，40 被分配为所有键的默认值。

## 7.5 迭代字典对象

字典的每个条目都可以在 `for` 循环中使用 `in` 运算符访问。可以通过以下方式完成：

1.  (i)

    要仅访问字典对象的键，请在 `for` 循环中使用 `dict_object` 名称。

    **示例**

    ```python
    capitals = {"India": "Delhi", "USA":"Washington", "Japan":"Tokyo", "China":"Beijing"}

    # 仅访问字典的键
    for element in capitals:
       print(element, end = ' ')
    ```

    **输出**

    ```
    India USA Japan China
    ```

2.  (ii)

    要仅访问字典的值，请在循环中使用 `dict_object.values()`。

    **示例**

    ```python
    capitals = {"India": "Delhi", "USA":"Washington", "Japan":"Tokyo", "China":"Beijing"}

    # 仅访问字典的值
    for element in capitals.values():
       print(element, end= ' ')
    ```

    **输出**

    ```
    Delhi Washington Tokyo Beijing
    ```

3.  (iii)

    要访问字典的键值对，请在循环中使用 `dict_object.items()`。

    **示例**

    ```python
    capitals = {"India": "Delhi", "USA":"Washington", "Japan":"Tokyo", "China":"Beijing"}

    # 访问字典的键值对
    for element in capitals.items():
       print(element)
    ```

    **输出**

    ```
    ('India', 'Delhi')
    ('USA', 'Washington')
    ('Japan', 'Tokyo')
    ('China', 'Beijing')
    ```

## 7.6 字典推导式

推导式是通过将 `for` 循环包含在花括号中来创建字典对象的一种简洁方式。它可以包含条件来选择所需的元素。

**示例**

```python
odd_squares = {i: i**2 for i in range(5,10) if i%2==1}

print("数据类型：", type(odd_squares))
print("元素为：", odd_squares)
```

**输出**

```
数据类型： <class 'dict' >
元素为： {5: 25, 7: 49, 9: 81}
```

**示例：** 使用 zip 对象创建字典。

```python
country = ['India','USA','Japan']
capital = ['New Delhi','Washington','Tokyo']

con_cap = {element[0]: element[1] for element in zip(country,capital)}
print(type(con_cap ))
```



print(`con_cap`)

**输出**

```
<class 'dict'>

{'India': 'New Delhi', 'USA': 'Washington', 'Japan': 'Tokyo'}
```

## 7.7 类型转换

字典对象可以使用该类的构造函数转换为其他数据类型，如列表、元组、集合等。

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_7_Chapter_TeX_IEq7.png)

`data_type(dict_object)`

1.  (i)

    **字典转换为列表对象：** 当指定字典名称时，字典的键会形成一个列表。

    **示例**

    ```python
    # dictionary to list
    capitals = {"India": "Delhi", "USA":"Washington", "Japan":"Tokyo"}
    print("Data type of capitals : ", type(capitals))
    lst = list(capitals)
    print("Elements of list : ", lst)
    ```

    **输出**

    ```
    Data type of capitals : <class 'dict'>
    Elements of list : ['India', 'USA', 'Japan']
    ```

2.  (ii)

    **创建字典对象值的列表。**

    **示例**

    ```python
    # Form list of dictionary values
    lst = list(capitals.values())
    print("Data type of lst : ", type(lst))
    print("Elements of lst : ", lst)
    ```

    **输出**

    ```
    Data type of lst : <class 'list'>
    Elements of lst : ['Delhi', 'Washington', 'Tokyo']
    ```

3.  (iii)

    **创建字典对象键值对的列表。**

    **示例**

    ```python
    # Form list of key-values of dictionary
    lst = list(capitals.items())
    print("Data type of lst : ", type(lst))
    print("Elements of lst : ", lst)
    ```

    **输出**

    ```
    Data type of lst : <class 'list'>
    Elements of lst : [('India', 'Delhi'), ('USA', 'Washington'), ('Japan', 'Tokyo')]
    ```

4.  (iv)

    **将 `zip` 对象转换为字典。** `zip()` 函数映射两个对象的对应元素并返回一个迭代器。然后，该迭代器可以转换为字典、元组或列表。

    **示例**

    ```python
    cgp = [10,9,8]
    grades = ("O","A+","A")
    Performance = zip(cgp, grades)
    print("Data type of performance : ", type(Performance))
    # Converting zip object into dictionary
    performance = dict(performance)
    print("Data type of performance : ", type(performance))
    print("Elements of Performance : ", performance)
    ```

    **输出**

    ![](img/547372_1_En_7_Fige_HTML.png)

    一组程序代码的截图定义了将 `zip` 对象转换为字典的输出。它打印数据类型和元素，并将全局帧从帧映射到对象的列表、元组和字典。

5.  (v)

    **类似地，字典对象的键、值、项也可以转换为元组或集合。**

    **示例**

    ```python
    capitals = {"India": "Delhi", "USA":"Washington", "Japan":"Tokyo"}
    print("Data type of capitals : ", type(capitals))
    # Dictionary keys to tuple
    tpl = tuple(capitals)
    print("Elements of the tuple : ", tpl)
    # Dictionary items to set
    st = set(capitals.items())
    print("Elements of set st : ", st)
    ```

    **输出**

    ```
    Data type of capitals : <class 'dict'>
    Elements of the tuple : ('India', 'USA', 'Japan')
    Elements of set st : {('USA', 'Washington'), ('India', 'Delhi'), ('Japan', 'Tokyo')}
    ```

**练习**

1.  1.

    编写一个函数，显示字典对象中为字符串的键。

2.  2.

    编写一个函数，显示值为列表的字典项。

3.  3.

    创建一个包含学生五门科目分数的字典，然后添加一个包含总分的项。

4.  4.

    从用户处获取 N 个学生的姓名。创建一个字典，以姓名为键，以姓名中元音字母的数量为值。

5.  5.

    从用户处获取 N 个学生的姓名和 CGP，创建一个字典。编写一个函数，显示 CGP 超过 7 的学生姓名。

6.  6.

    从用户处获取 N 个学生的姓名。创建一个字典，以姓名为键，以姓名长度为值。编写一个函数，在删除姓名长度超过 5 个字符的项后返回字典。

7.  7.

    编写一个函数，删除值为字符串的字典项。

8.  8.

    创建一个包含五门课程及注册学生人数的字典。编写一个函数，在删除注册人数少于 20 人的课程后返回字典。

9.  9.

    从用户处接受 N 个学生的电话号码列表、名列表和姓列表。编写一个函数，返回一个包含电话号码和姓名的字典。姓名通过连接名和姓形成。

10.  10.

    编写一个函数，接受两个字典对象并返回一个包含两个字典所有项的新对象。如果键相同，则对应的值是两个输入字典值的元组。

## 7.8 复习题

1.  (1)

    以下代码的输出是什么？

    ```python
    months = {'Dec': 12, 'Jan':1,'Jun':6}
    print(months[0])
    ```

    1.  (a)

        Dec

    2.  (b)

        12

    3.  (c)

        Jan

    4.  (d)

        产生错误

2.  (2)

    以下代码的输出是什么？

    ```python
    months = {'Dec': 12, 'Jan':1,'Jun':6}
    print('Mar' in months)
    ```

    1.  (a)

        False

    2.  (b)

        0

    3.  (c)

        True

    4.  (d)

        产生错误

3.  (3)

    以下代码的输出是什么？

    ```python
    d1 = {'Name': 'Karna', 'Phone': 9999}
    d2 = d1.copy()
    d2['Mother'] = 'Kunthi'
    print(d1)
    ```

    1.  (a)

        `{'Name': 'Karna', 'Phone': 9999, 'Mother': 'Kunthi'}`

    2.  (b)

        `{'Name': 'Karna', 'Phone': 9999}`

    3.  (c)

        `{'Phone': 9999, 'Name': 'Karna', 'Mother': 'Kunthi'}`

    4.  (d)

        产生错误

4.  (4)

    以下代码的输出是什么？

    ```python
    months = {'Dec': 31, 'Jan':31,'Jun':30, 'Mar': 31}
    months.popitem()
    print(months)
    ```

    1.  (a)

        `{'Jan': 31, 'Jun': 30, 'Mar': 31}`

    2.  (b)

        `{'Dec': 31, 'Jan': 31, 'Jun': 30}`

    3.  (c)

        `{'Jan': 31, 'Jun': 30, 'Mar': 31}`

    4.  (d)

        `{'Dec': 31, 'Jan': 31, 'Mar': 31}`

5.  (5)

    以下代码中变量 `d` 的数据类型是什么？

    ```python
    d = {(ele, ele+1) for ele in [5,10,15]}
    ```

    1.  (a)

        元组

    2.  (b)

        字典

    3.  (c)

        列表

    4.  (d)

        集合

6.  (6)

    以下代码的输出是什么？

    ```python
    d = {'Country' : 'India', 'Capital': 'New Delhi', 'Currency':'Rs', 'Capital': 'Delhi'}
    print(d.get('Capital'))
    ```

    1.  (a)

        New Delhi

    2.  (b)

        Delhi

    3.  (c)

        2

    4.  (d)

        产生错误

7.  (7)

    以下代码的输出是什么？

    ```python
    prices = {'Banana': 50 , 'Apple': 70 , 'Orange': 65 }
    prices_new = {'Apple': 80, 'Grapes':90}
    prices.update(prices_new)
    print(prices)
    ```

    1.  (a)

        `{'Banana': 50, 'Apple': 70, 'Orange': 65 }`

    2.  (b)

        `{'Banana': 50, 'Apple': 70, 'Orange': 65, 'Grapes': 90}`

    3.  (c)

        `{'Apple': 80, 'Grapes':90}`

    4.  (d)

        `{'Banana': 50, 'Apple': 80, 'Orange': 65, 'Grapes': 90}`

8.  (8)

    以下代码的输出是什么？

    ```python
    d1 = { 'Banana': 50 , 'Apple': 70 , 'Orange': 65 }
    d2 = { 'Orange': 75, 'Grapes': 100 }
    print(d1 + d2)
    ```

    1.  (a)

        `{'Banana': 50, 'Apple': 70, 'Orange': 140 }`

    2.  (b)

        `{'Banana': 50, 'Apple': 70, 'Orange': 75, 'Grapes': 100 }`

    3.  (c)

        `{'Banana': 50, 'Apple': 70, 'Orange': 140, 'Grapes': 100 }`

    4.  (d)

        产生错误

9.  (9)

    以下代码的输出是什么？

    ```python
    fruits = { 'Banana': 50 , 'Apple': 70 , 'Orange': 65 }
    print(len(fruits))
    ```

    1.  (a)

        6

    2.  (b)

        3

    3.  (c)

        23

    4.  (d)

        产生错误

10.  (10)

    以下代码的输出是什么？

    ```python
    fruits = { 'Banana': 50 , 'Apple': 70 , 'Orange': 65 }
    print(set(fruits))
    ```

    1.  (a)

        `{'Banana', 'Apple', 'Orange'}`

    2.  (b)

        `{ 50, 70, 63 }`

    3.  (c)



# 8. 文件

A. Lakshmi Muddana 和 Sandhya Vinayakam

(1) 印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

A. Lakshmi Muddana（通讯作者）
邮箱：kapoor@anebooks.com

Sandhya Vinayakam
邮箱：sunil@anebooks.com

## 8.1 简介

标准输入输出函数从控制台接收用户数据，并将数据显示到控制台。这些值存储在程序的变量中，当程序终止时就会丢失。当需要从控制台获取的数据量很大，或者即使在程序终止后也需要保存数据时，就必须将其存储在像辅助存储器这样的永久性非易失性存储器中。数据以文件的形式存储在辅助存储设备上。文件是一个容器，用于在硬盘、CD、U 盘等辅助存储设备上存储相关信息。Python 支持从文件读取数据或向文件写入数据，这称为文件处理。Python 提供了许多库函数来执行不同的文件操作，如读取、写入、追加等。

Python 支持两种类型的文件。

1.  (i) 文本文件——它是一个行序列，其中每一行是一个字符序列。行由一个称为换行符（`\n`）的特殊字符分隔。

2.  (ii) 二进制文件——它是一个字节序列，只能由适当的应用程序或机器解释。

二进制文件的例子包括命令文件、可执行文件、压缩文件、音频文件、视频文件等。本章讨论文本文件的处理。

## 8.2 文件处理

文件处理需要以下步骤序列：

*   打开文件。
*   执行读取、写入等操作。
*   关闭文件。

### 8.2.1 打开文件

在对文件执行任何操作（如读取、写入等）之前，必须先打开文件。

`open()` 是 Python 的内置函数，用于打开文件。该函数返回一个文件对象，也称为文件句柄或文件描述符。对于所有后续的文件操作，都应使用此文件对象，而不是 `open()` 函数中提供的文件名。

**语法**

```python
open(file_path, mode)
```

`file_path` 参数指定辅助存储设备上文件的名称和位置。`file_path` 可以用两种方式指定。

1.  (i) 相对路径——从当前目录开始指定文件位置。

2.  (ii) 绝对路径——从根目录开始指定文件位置。

`mode` 参数指定文件是用于读取、写入，还是用于读写操作。`mode` 参数的不同值如下：

| r | 以读取模式打开文件 |
|---|---|
|   | 如果文件不存在，则生成错误 |
|   | 这是默认模式 |
| w | 以写入模式打开文件 |
|   | 如果文件存在，内容将被擦除，并从文件开头开始写入 |
|   | 如果文件不存在，则创建一个新文件并添加数据 |
| a | 以在现有文件末尾添加数据的模式打开文件 |
|   | 如果文件不存在，则创建一个新文件并添加数据 |
| x | 创建一个文件 |
|   | 如果文件已存在，则生成错误 |
| r+ | 以读写模式打开文件 |
|   | 文件指针位于文件开头 |
|   | 如果文件不存在，则生成错误 |
| w+ | 以读写模式打开文件 |
|   | 文件指针位于文件开头 |
|   | 如果文件不存在，则创建一个新文件 |
|   | 如果文件已存在，则文件内容将被擦除 |
| a+ | 以读写模式打开文件 |
|   | 文件指针位于文件末尾 |
|   | 如果文件不存在，则创建一个新文件 |
|   | 如果文件已存在，则文件将被追加新内容 |
| t | 将文件视为文本文件。这是默认文件类型 |
| b | 将文件视为二进制文件 |

**示例**

```python
fp = open('/content/sample_data/olympics.txt')
```

在上面的示例中，`fp` 是文件对象。由于未指定 `mode` 参数，因此假定使用默认值，即读取操作，并假定为文本文件格式。

### 8.2.2 关闭文件

一旦完成文件访问，就需要关闭文件。关闭操作会释放与文件关联的资源，例如释放文件占用的内存。

**语法**

```python
file_object.close()
```

**示例**

```python
fp.close()
```

文件关闭后，将不再允许进行读/写操作。要执行读/写操作，需要以适当的模式重新打开文件。

尽管 Python 提供了垃圾回收器来清理未使用的对象，但在完成文件操作后关闭文件是一个良好的实践。

打开的文件与一个文件指针相关联，读取或写入操作在该指针处进行，然后可以根据需要重新定位。

### 8.2.3 将数据写入文件

Python 提供以下函数将数据写入文件：

1.  (i) `write()`

    **语法**

    ```python
    file_object.write(string)
    ```

    `string` 值被写入 `file_object` 引用的文件。如果文件已存在，则文件将被截断，并写入新内容。如果文件不存在，则创建一个新文件。

    **示例 1：** 写入一个不存在的文件。

    ```python
    from os.path import exists

    print(" :", exists('sample.txt'))

    # 写入新文件
    fd = open('sample.txt', 'w')
    fd.write('Python is a high-level programming language\n')
    fd.write('Programming with python is fun\n')
    fd.write('Python is an interpreted language\n')
    fd.close()
    ```

    **输出**

    ```
    Does the file exists : False
    ```

    要显示文件的内容，请使用 `read()` 函数。关于 `read()` 函数的解释将在后续部分给出。

    **示例**

    ```python
    from os.path import exists

    print("Does the file exists :", exists('sample.txt'))

    # 读取文件内容
    fd = open('sample.txt', 'r')
    print('File contents : \n', fd.read())
    fd.close()
    ```

    **输出**

    ```
    Does the file exists : True
    ```



文件内容：

Python 是一种高级编程语言

使用 Python 编程很有趣

Python 是一种解释型语言

**示例 2：** 写入现有文件。

```python
from os.path import exists

print("文件是否存在：",exists('sample.txt'))

# 写入现有文件

fd= open('sample.txt','w')

fd.write('Python 是一种面向对象的语言![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq15.png)n')

fd.close()

# 以读模式打开文件

fd= open('sample.txt','r')

print('文件内容：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq16.png)n', fd.read())

fd.close()
```

**输出**

```
文件是否存在：True

文件内容：

Python 是一种面向对象的语言
```

**注意：** 新数据会覆盖现有文件内容。

#### 2. (ii)

### `writelines()`

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_8_Chapter_TeX_IEq17.png)

`file_object.writelines(string_list)`

它与 `write()` 函数类似，不同之处在于其参数是一个字符串列表。

**示例**

```python
from os.path import exists

print("文件是否存在：",exists('sample.txt'))

fd= open('sample.txt','w')

fd.writelines('Python 是一种高级编程
   语言![$$\backslash $$n','使用 Python 编程很有趣![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq19.png)n' ])

fd.close()

# 以读模式打开文件

fd= open('sample.txt','r')

print('文件内容：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq20.png)n', fd.read())

fd.close()
```

**输出**

```
文件是否存在：True

文件内容：

Python 是一种高级编程语言

使用 Python 编程很有趣
```

#### 3. (iii)

### 追加文件

这也是一种写操作。当文件以追加（`a`）模式打开时，文件指针位于文件末尾。所有后续的**写**操作，如 `write()`、`writelines()` 函数，如果文件存在，则在文件末尾添加数据。如果文件不存在，则创建一个新文件并将数据写入该文件。

**示例**

```python
from os.path import exists

print("文件是否存在：",exists('sample.txt'))

# 以读模式打开文件

fd= open('sample.txt','r')

print('现有文件内容：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq21.png)n', fd.read())

fd.close()

# 以追加模式打开文件

fd= open('sample.txt','a')

fd.write('追加了一行![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq22.png)n')

fd.writelines('追加了第二行![$$\backslash $$n','追加了第三行![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq24.png)n' ])

fd.close()

# 以读模式打开文件

fd= open('sample.txt','r')

print('追加后的文件内容：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq25.png)n', fd.read())

fd.close()
```

**输出**

```
文件是否存在：True

现有文件内容：

Python 是一种高级编程语言

使用 Python 编程很有趣

追加后的文件内容：

Python 是一种高级编程语言

使用 Python 编程很有趣

追加了一行

追加了第二行

追加了第三行
```

### 8.2.4 获取文件指针位置

每个打开的文件都关联一个指针，该指针指向文件中进行读取或写入的位置，称为文件指针。`tell()` 函数返回文件指针的位置。

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_8_Chapter_TeX_IEq26.png)

`file_object.tell()`

### 8.2.5 从文件读取数据

可以使用以下函数访问文件内容。这些函数返回从文件中读取的字节数。以下是用于从文件读取的函数：

1.  (i)

    `file_object.read()`

    从当前文件指针位置读取数据直到文件末尾。返回读取的字节数。

2.  (ii)

    `file_object.read(size)`

    从当前文件指针位置返回指定数量的字符。

3.  (iii)

    `file_object.readline()`

    从文件指针位置返回当前行。

**示例**

```python
fd = open('sample.txt','r')

print('当文件以读模式打开时，文件指针位于：',
   ',fd.tell())

print('从当前文件指针位置读取 5 个字符：',
   ',fd.read(5))

print('现在文件指针位于：',fd.tell())

print('从当前文件指针位置读取当前行的字符：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq27.png)n![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq28.png)n',fd.readline())

print('现在文件指针位于：',fd.tell())

print('从当前文件指针位置到文件末尾的数据：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq29.png)n![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq30.png)n',fd.read())

fd.close()
```

**输出**

```
当文件以读模式打开时，文件指针位于：0

从当前文件指针位置读取 5 个字符：Pytho

现在文件指针位于：5

从当前文件指针位置读取当前行的字符：[1pc]

n 是一种高级编程语言

现在文件指针位于：44

从当前文件指针位置到文件末尾的数据：

使用 Python 编程很有趣

追加了一行

追加了第二行

追加了第三行
```

### 8.2.6 更改文件指针位置

`seek()` 函数更改文件指针的位置。

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_8_Chapter_TeX_IEq31.png)

`file_object.seek(offset, whence)`

`offset` 表示从当前位置移动多少。

`whence` 是偏移量的参考点，具有以下值：

- 0 表示文件开头
- 1 表示当前文件指针位置
- 2 表示文件末尾
- 默认值为 0。

返回新的文件指针位置。

**注意：** 对于文本文件，`whence` 值不能为 1 或 2，除非 `offset` 为 0。

**示例**

```python
fd = open('sample.txt','r')

print('文件指针位于：', fd.tell())

fd.seek(5)      # 将文件指针更改为位置 5

print('从第 5 个字符到行末的数据：![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq32.png)n',fd.readline())

print('现在文件指针位于：', fd.tell())

fd.seek(0,2)      # 将文件指针更改为文件末尾

print('移动到文件末尾后，文件指针位于 ', fd.tell())

fd.close()
```

**输出**

```
文件指针位于：0

从第 5 个字符到行末的数据：

n 是一种高级编程语言

现在文件指针位于：44

移动到文件末尾后，文件指针位于 131
```

### 8.2.7 读写文件

可以使用 `r+`、`w+` 和 `a+` 模式对打开的文件执行读和写操作。



在`r+`和`w+`模式下，文件指针最初位于文件开头；而在`a+`模式下打开时，文件指针位于文件末尾。

`r+`模式在文件不存在时会生成错误，而`w+`和`a+`模式则会创建新文件。

**示例 1：** 使用`w+`执行读写操作

```python
fd = open('/content/sample_new.txt','w+')
print('File pointer is at ', fd.tell(), ' when opened with w+ ')
fd.write("No variable declarations in Python\nPython is a dynamically typed language\n")
print("After the write operation, the file pointer is at :",fd.tell())
fd.seek(0,0)      # position file pointer to beginning of file
print("First line of the file is : \n ",fd.readline())      # read first line
fd.close()
```

**输出**

```
File pointer is at 0 when opened with w+
After the write operation, the file pointer is at : 74
First line of the file is :
No variable declarations in Python
```

**示例 2：** 使用`r+`执行读写操作

```python
fd = open('/content/sample_new.txt','r+')
print('File pointer is at ', fd.tell(), ' when opened with r+ ')
print("File contents : \n",fd.read())
print('File pointer is at',fd.tell(), ' after read operation')
fd.write("New line\n")
print("File pointer after write : ",fd.tell())
fd.seek(0,0)      # position the file pointer to beginning of file
print("File contents : \n",fd.read())
fd.close()
```

**输出**

```
File pointer is at 0 when opened with r+
File contents :
No variable declarations in Python
Python is a dynamically typed language
File pointer is at 74 after read operation
File pointer after write : 83
File contents :
No variable declarations in Python
Python is a dynamically typed language
New line
```

**示例 3：** 使用`a+`执行读取和追加操作

```python
fd = open('/content/sample_new.txt','a+')
print('File pointer is at ', fd.tell(), ' when opened with a+ ')
print("read() function does not return any data when file pointer is at the end of file : \n",fd.read())
print('File pointer is at',fd.tell(), ' after read operation')
fd.write("One more line added\n")
print("File pointer after write : ",fd.tell())
fd.seek(0,0)      # position the file pointer to beginning of file
print("File contents : \n",fd.read())
fd.close()
```

**输出**

```
File pointer is at 83 when opened with a+
read() function does not return any data when file pointer is at the end of file :
File pointer is at 83 after read operation
File pointer after write : 103
File contents :
No variable declarations in Python
Python is a dynamically typed language
New line
One more line added
```

## 8.3 处理文件和目录

文件存储在硬盘等辅助存储设备上。为了管理大量文件，层次化组织是存储和处理文件的一种方法。文件被分组到目录中。目录也称为文件夹。每个目录包含文件和子目录。Python 提供了一个`os`模块来处理目录和文件。该模块提供了 Python 与操作系统之间的接口。

以下是用于处理文件和目录的`os`模块函数。

首先需要导入`os`模块才能使用这些函数

```python
import os
```

获取当前工作目录

```python
os.getcwd()
```

更改目录

```python
os.chdir('directory_path')
```

显示目录中的文件和子目录

```python
os.listdir('directory_path')
```

创建新目录

```python
os.mkdir('path')
```

检查作为参数指定的`path`是目录还是文件。返回`True`或`False`

```python
os.path.isdir('path')
os.path.isfile('path')
```

删除目录。目录必须为空才能删除。

```python
os.rmdir('path')
```

重命名文件

```python
os.rename('old_filename', 'new_file_name')
```

删除文件

```python
os.remove('path')
```

获取目录或文件的大小（以字节为单位）

```python
os.path.getsize('path')
```

获取文件的访问/修改时间

```python
os.path.getatime('file_path')
os.path.getmtime('file_path')
```

这些函数返回自 1970 年 1 月 1 日以来经过的秒数。要将该值转换为日期和时间格式，请使用`datetime`模块的`fromtimestamp()`函数。

**示例**

```python
import datetime
t = os.path.getatime('/content/sample_data/sample.txt')
dt = datetime.datetime.fromtimestamp(t)
print("Date time :",dt)
print("Date :",dt.date())
print("Time : ",dt.time())
print("Years:",dt.year," Months:",dt.month, " Days:",dt.day)
print("Hours:",dt.hour,"Minutes:",dt.minute, " Seconds:",dt.second)
```

**输出**

```
Date time : 2022-05-02 09:18:01.447931
Date : 2022-05-02
Time : 09:18:01.447931
Years: 2022 Months: 5 Days: 2
Hours: 9 Minutes: 18 Seconds: 1
```

## 8.4 案例研究：文件处理

考虑以下包含学生数据的文件。

*details.csv*：该文件包含学生详细信息，如学号、姓名和邮箱 ID。

*First_sem.csv*、*Second_sem.csv*、*Third_sem.csv*：每个文件包含学号和学生在相应学期获得的绩点。

执行以下文件操作和数据分析。

1.  (i)

    转到包含这些文件的目录。

    ```python
    import os
    os.chdir('/content/sample_data/Marks')
    print(os.getcwd())
    ```

    **输出**

    ```
    /content/sample_data/Marks
    ```

2.  (ii)

    列出当前文件夹中的文件。

    ```python
    os.listdir(os.getcwd())
    ```

    **输出**

    ```
    ['Third_sem.csv', 'First_sem.csv', 'details.csv', 'Second_sem.csv']
    ```

3.  (iii)

    显示四个文件中每个文件的列名和行数。

    ```python
    for f in os.listdir(os.getcwd()):
       fp = open(f,'r')
       cols = fp.readline()
       print('File Name : ',f)
       print(' Column Names : ', cols, end=' ')
       lines=fp.readlines()
       print(' Number of lines : ',len(lines))
       fp.close()
    ```

    **输出**

    ```
    File Name : Third_sem.csv
       Column Names : Rno,sem3_gp
          Number of lines : 33
    File Name : First_sem.csv
       Column Names : Rno,sem1_gp
          Number of lines : 33
    File Name : details.csv
       Column Names : Rno,Name,Mail_id
          Number of lines : 33 File Name : Second_sem.csv
       Column Names : Rno,sem2_gp
          Number of lines : 33
    ```

4.  (iv)

    创建一个新文件*perform.csv*，包含四个文件的列：rno、name、sem1_gp、sem2_gp、sem3_gp。

    ```python
    fp=open('/content/sample_data/perform.csv','w')
    fpd= open('/content/sample_data/Marks/details.csv','r')
    fp1= open('/content/sample_data/Marks/First_sem.csv','r')
    fp2= open('/content/sample_data/Marks/Second_sem.csv','r')
    ```



# 9. 使用 Pandas 进行数据操作

## 5. (v)

从 `perform.csv` 文件中，提取在三个学期中成绩点均超过 9 的学生。

```python
fp=open('/content/sample_data/perform.csv','r')
next(fp)
while True:
      line=fp.readline()
      if line=="":
         break
      (name,rno, gp1,gp2,gp3) = line.split(',')
      if float(gp1)>9 and float(gp2)>9 and float(gp3)>9 :
         print(name, gp1, gp2,gp3)
fp.close()
```

**输出**

```
Kaila Kavya 9.43 9.2 9.33
Chittimalla Aravind 9.14 9.11 9.6
```

## 6. (vi)

提取在任意一个学期中成绩点为 0 的学生。

```python
fp=open('/content/sample_data/perform.csv','r')
next(fp)
while True:
      line=fp.readline()
      if line=="":
         break
      (name,rno, gp1,gp2,gp3) = line.split(',')
      if float(gp1)==0 or float(gp2)==0 or float(gp3)==0 :
         print(name, gp1, gp2,gp3)
fp.close()
```

**输出**

```
Vadde Shirisha 8.35 8.14 0
Rishi Kanth Reddy 8.46 7.82 0
Nallama Veena Anusha 7 0 0
Rakesh Daddali 7.43 0 7.7
```

## 7. (vii)

计算所有三个学期的平均成绩点，并显示平均成绩点低于 5 的学生。

```python
with open('/content/sample_data/perform.csv','r') as fp:
   next(fp)
   while True:
         line=fp.readline()
         if line=="":
            break
         (name,rno, gp1,gp2,gp3) = line.split(',')
         avg = round((float(gp1)+float(gp2)+float(gp3))/3,2)
         if avg<5:
            print(name, avg)
```

**输出**

```
Nallama Veena Anusha 2.33
```

## 8. (viii)

找出每个学期的最高分学生，并将他们追加到 `perform.csv` 文件中。

```python
fp=open('/content/sample_data/perform.csv','r+')
fp.readline()
high1=high2=high3=0
while True:
      line=fp.readline()
      if line=="":
         break
      (name,rno, gp1,gp2,gp3) = line.split(',')
      #print(line)
      gp1 = float(gp1)
      gp2=float(gp2)
      gp3=float(gp3)
      if gp1>high1:
         high1=gp1
         name1= name
      if gp2>high2:
         high2=gp2
         name2=name
      if gp3>high3:
         high3=gp3
         name3=name
print('First sem highest : ',name1, high1)
line1= 'First sem highest : '+name1+' '+ str(high1)+'![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq55.png)n'
print('Second sem highest : ',name2, high2)
line2= 'Second sem highest : '+name2+' '+str(high2)+'![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq56.png)n'
print('Third sem highest : ',name3, high3)
line3= 'Third sem highest : '+name3+' '+ str(high3)+'![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq57.png)n'
print(fp.tell())
fp.writelines([line1, line2, line3])
fp.close()
```

**输出**

```
First sem highest : Vijay Paul Reddy Nakkala 9.68
Second sem highest : Kaila Kavya 9.2
Third sem highest : Chittimalla Aravind 9.6
1491
```

## 9. (ix)

显示 `perform.csv` 文件的最后三行，即最高分学生。

```python
fp = open('/content/sample_data/perform.csv','r')
# extract all the lines
lines=fp.readlines()
# take last three lines
last3_lines = lines[-3:]
# display last 3 lines
for i in range(3):
   print(last3_lines[i])
fp.close()
```

**输出**

```
First sem highest : Vijay Paul Reddy Nakkala 9.68
Second sem highest : Kaila Kavya 9.2
Third sem highest : Chittimalla Aravind 9.6
```

### 练习

1.  从控制台获取十个朋友的姓名、电话号码和邮箱 ID，并将它们存储在当前目录下名为 `friends.txt` 的文件中。
2.  向上述文件中添加 5 个更多朋友的数据。
3.  统计上述文件中的单词数量。
4.  创建一个名为 `primes.txt` 的文件，包含 100 以下的质数。
5.  计算 `primes.txt` 文件中数字的总和。
6.  将 5 到 10 的乘法表写入文件。
7.  统计文件中的元音字母数量。
8.  查找给定单词在文件中的出现频率。
9.  将水果名称及其对应价格写入文件。
10. 从文本文件中读取数字，并为每个数字的除数创建一个新文件，每个除数占一行。

### 复习题

1.  (1) 在现有文件中执行读写操作的访问模式是
    1.  (a) `r+`
    2.  (b) `r+` 和 `w+`
    3.  (c) `w+` 和 `a+`
    4.  (d) `r+` 和 `a+`

2.  (2) 将文件指针移动到文件开头的 `seek()` 函数是
    1.  (a) `seek(0)`
    2.  (b) `seek(0,2)`
    3.  (c) `seek(0,1)`
    4.  (d) 以上都不是

3.  (3) 以写模式打开文件时，文件指针位于 .....................
    1.  (a) 文件开头
    2.  (b) 文件末尾
    3.  (c) 当前位置
    4.  (d) 随机位置

4.  (4) 以下哪项是绝对文件路径？
    1.  (a) `c:![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq58.png)usr![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq59.png)sample.txt`
    2.  (b) `sample.txt`
    3.  (c) `data![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq60.png)sample.txt`
    4.  (d) `mydata![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq61.png)data![$$\backslash $$](img/547372_1_En_8_Chapter_TeX_IEq62.png)sample.txt`

5.  (5) 以下哪项在以追加模式打开文件时读取前五个字符？
    1.  (a) `read(5)`
    2.  (b) `seek(0) ; read(5)`
    3.  (c) `read(5); seek(0,0)`
    4.  (d) `read()`

6.  (6) 以下哪个函数将数据写入文件？
    1.  (a) `write()`
    2.  (b) `writeline()`
    3.  (c) `writelines()`
    4.  (d) 选项 a 和 c

7.  (7) 以下哪项是打开文件的无效模式？
    1.  (a) `w`
    2.  (b) `a+`
    3.  (c) `aw`
    4.  (d) `w+`

8.  (8) 以下哪项是二进制文件？
    1.  (a) `.exe`
    2.  (b) `.doc`
    3.  (c) `.pdf`
    4.  (d) `.txt`

9.  (9) 以下哪项不是从文件读取的正确 `open` 语句？
    1.  (a) `open('sample.txt','r')`
    2.  (b) `open('sample.txt','w+')`
    3.  (c) `open('sample.txt','w')`
    4.  (d) `open('sample.txt','a+')`

10. (10) 返回当前文件指针位置的函数。
    1.  (a) `seek()`
    2.  (b) `tell()`
    3.  (c) `read()`
    4.  (d) `write()`

© 作者 2024 A. L. Muddana, S. Vinayakam *Python for Data Science* [`doi.org/10.1007/978-3-031-52473-8_9`](https://doi.org/10.1007/978-3-031-52473-8_9)



A. Lakshmi Muddana^(1  ) 与 Sandhya Vinayakam^(1  )
(1) 印度甘地技术与管理学院（GITAM）计算机科学与工程系，海得拉巴
A. Lakshmi Muddana（通讯作者）
邮箱：kapoor@anebooks.com
Sandhya Vinayakam
邮箱：sunil@anebooks.com

## 9.1 引言

Pandas 是一个广泛用于数据操作和分析的 Python 包。它构建在 NumPy 模块之上。NumPy 用于更高效地处理多维数组。Pandas 是数据分析任务的便捷工具，例如数据清洗、处理缺失数据、数据规范化、数据可视化以及数据的加载和保存。Pandas 对象处理表格数据。列被称为具有名称的属性。行也有名称，称为行索引或行标签。Pandas 包提供了用于对表格数据进行基本和高级操作的库函数和方法。

Pandas 提供了两种强大的数据结构来创建和操作数据。

1.  (i) `Series` 是一个单列的数据对象。
2.  (ii) `Dataframe` 是一个包含一列或多列的二维数据对象。列可以是异构数据类型。

本章重点介绍数据框，因为它在数据科学中被广泛使用。

## 9.2 数据框

首先，在处理数据框对象之前需要导入该包。

```python
import pandas as pd
```

要了解 pandas 包的版本，请使用

```python
# Pandas version
pd.__version__
```

### 9.2.1 创建数据框

可以使用 Pandas 的 `DataFrame()` 函数创建数据框。

**语法**

`pandas.DataFrame(data, index, columns, dtype, copy)`

* `data`：指定为列表、字典、numpy 数组、series 对象、另一个数据框对象等。
* `index`：行标签列表。它是可选的。如果未指定，标签是从 0 到（行数-1）的整数。
* `columns`：列名列表。它是可选的。如果未指定，它们是从 0 到（列数-1）的整数。
* `dtype`：每列的数据类型列表。

1.  (i) 创建一个空数据框

**示例**

```python
import pandas as pd

df = pd.DataFrame()

print(type(df))

print(df)
```

**输出**

```
<class 'pandas.core.frame.DataFrame'>
Empty DataFrame
Columns: []
Index: []
```

1.  (ii) 从列表对象创建数据框。列表中的每个子列表将形成数据框的一行。

**示例**

```python
# Dataframe from a list with column names
students = [['Python',87],['Maths',75], ['English',91]]

df = pd.DataFrame(students, columns=['Subject','Marks'])

print(df)
```

**输出**

```
|    | Subject | Marks |
| --- | --- | --- |
| 0 | Python | 87 |
| 1 | Maths | 75 |
| 2 | English | 91 |
```

**注意：** 由于未指定行标签，默认标签为 0、1、2。

1.  (iii) 从字典创建数据框。

**示例**

```python
# Create dataframe from dictionary with row labels
students = { "Rno": [10,25,33,46], "Names": ["Ram", "Arjun", "Krishna","Laxman"]}

df = pd.DataFrame(students, index =['a','b','d','s'])

print("Dataframe is : \n")

print(df)

print('No. of rows : ', len(df))
```

**输出：**

```
Dataframe is:

|    | Rno | Names |
| --- | --- | --- |
| a | 10 | Ram |
| b | 25 | Arjun |
| d | 33 | Krishna |
| s | 46 | Laxman |
|    | No. of rows: | 4 |
```

在上面的示例中，`Rno`、`Names` 是列名。`a`、`b`、`d`、`s` 是行索引/行名/行标签。

**注意：** `len(data_frame)` 返回数据框中的行数。

### 9.2.2 数据框的属性

属性是对象的属性或特征。每个对象可能有多个属性。例如，一个表格对象具有高度、宽度、长度、颜色等属性。类似地，一个数据框对象具有以下属性。

**语法**

`data_frame.attribute_name`

1.  (i) `data_frame.shape` 返回 `data_frame` 的行数和列数。
2.  (ii) `data_frame.ndim` 返回数据框的维度数。
3.  (iii) `data_frame.size` 返回一个整数，表示数据框中的元素数量。
4.  (iv) `data_frame.columns` 返回 `data_frame` 的列名。
5.  (v) `data_frame.index` 以范围形式返回数据框的行标签。

**示例**

```python
print('Shape of the dataframe : ', df.shape)
print('Number of dimensions : ', df.ndim)
print('Size of the dataframe : ', df.size)
print('Column names : ', df.columns)
print('Row Labels : ', df.index)
```

**输出**

```
Shape of the dataframe : (4, 2)
Number of dimensions : 2
Size of the dataframe : 8
Column names : Index(['Rno', 'Names'], dtype='object')
Row Labels : Index(['a', 'b', 'd', 's'], dtype='object')
```

**注意：** 默认情况下，行标签范围从 0 到 4（停止索引 4 不包含在内），步长为 1。但在上面的示例中，行标签是 `['a', 'b', 'd', 's']`，这是在创建数据框时指定的。

1.  (vi) `data_frame.dtypes` 返回每列的数据类型。

**示例**

```python
print('Data types of the columns :\n', df.dtypes)
```

**输出**

```
Data types of the columns:
Rno          int64
Names     object
dtype:      object
```

1.  (vii) `data_frame.values` 以二维 numpy 数组形式返回数据框的值。

**示例**

```python
print('Dataframe values as Numpy array :\n',df.values)
```

**输出**

```
Dataframe values as Numpy array:
[[10 'Ram']
[25 'Arjun']
[33 'Krishna']
[46 'Laxman']]
```

### 9.2.3 添加列

以下是向现有数据框添加新列的方法。

1.  (i) 追加一列

**语法**

`data_frame['new_col'] = col_values`

**示例**

```python
# Add Quality column as last one
df["Quality"] = ["Governance", "Archery", "Flute","Trust"]

print('Dataframe after adding a column : \n',df)
```

**输出**

```
Dataframe after adding a column:

|    | Rno | Names | Quality |
| --- | --- | --- | --- |
| a | 10 | Ram | Governance |
| b | 25 | Arjun | Archery |
| d | 33 | Krishna | Flute |
| s | 46 | Laxman | Trust |
```

1.  (ii) 使用 `insert` 方法在指定位置添加新列

**语法**

`data_frame.insert( index, col_name, values )`

**示例**

```python
df.insert(2, "Cgp", [7.4,6.9,8.2,7.12])

print('Dataframe after inserting column :\n',df)
```

**输出**

```
Dataframe after inserting column:

|    | Rno | Names | Cgp | Quality |
| --- | --- | --- | --- | --- |
| a | 10 | Ram | 7.40 | Governance |
| b | 25 | Arjun | 6.90 | Archery |
| d | 33 | Krishna | 8.20 | Flute |
| s | 46 | Laxman | 7.12 | Trust |
```

**注意：** "Cgp" 列被插入到列索引 2 的位置。

### 9.2.4 访问数据

可以使用以下方法访问指定行和列的数据。

1.  (i) 访问特定列
    1.  (a) 访问单列的数据

`data_frame['column_name']`

以 series 对象形式返回整列。

**示例**

```python
# Access single column
print(df["Quality"])

print(type(df["Quality"]))
```

**输出**

```
a Governance
b Archery
d Flute
s Trust
```



名称：Quality，数据类型：对象 <class 'pandas.core.series.Series'>

### 1. (b)

要访问多列数据，请将列名指定为一个列表。

`data_frame[[ column_list]]`

返回一个包含特定列数据的 dataframe 对象。

**示例**

```python
# 访问多列数据
print(df[["Names","Quality"]])
```

**输出**

|    | Names   | Quality     |
|----|---------|-------------|
| a  | Ram     | Governance  |
| b  | Arjun   | Archery     |
| d  | Krishna | Flute       |
| s  | Laxman  | Trust       |

## 1. (ii)

将行索引重置为从 0 开始的默认值。

`data_frame.reset_index(inplace, drop)`

默认情况下，当前行索引会被添加为一个新列。为避免此情况，请将 `inplace` 和 `drop` 参数的值设置为 `True`。

**示例**

```python
df.reset_index(inplace=True, drop=True)
print(df)
```

**输出**

|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 0  | 10  | Ram     | 7.40 | Governance  |
| 1  | 25  | Arjun   | 6.90 | Archery     |
| 2  | 33  | Krishna | 8.20 | Flute       |
| 3  | 46  | Laxman  | 7.12 | Trust       |

## 1. (iii)

访问行

### 1. (a)

访问前 N 行

`data_frame.head( N )`

### 1. (b)

访问后 N 行

`data_frame.tail( N )`

**注意：** N 的默认值为 5

**示例**

```python
# 访问前 3 行
print('前 3 行 :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq10.png)n', df.head(3))

# 访问后 3 行
print('后 3 行 :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq11.png)n', df.tail(3))
```

**输出**

前 3 行：

|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 0  | 10  | Ram     | 7.4  | Governance  |
| 1  | 25  | Arjun   | 6.9  | Archery     |
| 2  | 33  | Krishna | 8.2  | Flute       |

后 3 行：

|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 1  | 25  | Arjun   | 6.90 | Archery     |
| 2  | 33  | Krishna | 8.20 | Flute       |
| 3  | 46  | Laxman  | 7.12 | Trust       |

## 1. (iv)

通过指定行索引范围访问行

`data_frame[start:stop]`

**示例**

```python
print('索引为 2 和 3 的行 :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq12.png)n', df[2:4])

# 访问索引 3 之前的所有行（不包括 3）
print('索引 3 之前的行 :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq13.png)n', df[:3])

# 从索引 2 开始的所有行
print('从索引 2 开始的行 :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq14.png)n', df[2:])
```

**输出**

| 索引为 2 和 3 的行： |
|--------------------------|
|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 2  | 33  | Krishna | 8.20 | Flute       |
| 3  | 46  | Laxman  | 7.12 | Trust       |

| 索引 3 之前的行： |
|--------------------|
|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 0  | 10  | Ram     | 7.4  | Governance  |
| 1  | 25  | Arjun   | 6.9  | Archery     |
| 2  | 33  | Krishna | 8.2  | Flute       |

| 从索引 2 开始的行： |
|---------------------------|
|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 2  | 33  | Krishna | 8.20 | Flute       |
| 3  | 46  | Laxman  | 7.12 | Trust       |

## 1. (v)

通过指定行索引列表访问行

`data_frame.iloc[ [indices_list] ]`

**示例**

```python
print('索引 2 的行后跟索引 1 的行:![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq15.png)n', df.iloc[[2, 1]])
```

**输出**

索引 2 的行后跟索引 1 的行：

|    | Rno | Names   | Cgp  | Quality     |
|----|-----|---------|------|-------------|
| 2  | 33  | Krishna | 8.2  | Flute       |
| 1  | 25  | Arjun   | 6.9  | Archery     |

## 1. (vi)

访问特定行和列的数据

`data_frame[col_names][row_start:row_stop]`

**示例**

```python
# 访问 Quality 列的前 3 行
print('Quality 和 Names 列的前 3 行: ![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq16.png)n', df[['Quality', 'Names']][:3])
```

**输出**

Quality 和 Names 列的前 3 行：

|    | Quality    | Names   |
|----|------------|---------|
| 0  | Governance | Ram     |
| 1  | Archery    | Arjun   |
| 2  | Flute      | Krishna |

## 1. (vii)

特定行和列的数据也可以使用以下 `loc()` 方法访问。

`data_frame.loc[ row_start:row_stop, [col_names] ]`

`row_stop` 是包含的。

**示例**

```python
df.loc[:3, ['Quality', 'Names']]
```

**输出**

|    | Quality    | Names   |
|----|------------|---------|
| 0  | Governance | Ram     |
| 1  | Archery    | Arjun   |
| 2  | Flute      | Krishna |
| 3  | Trust      | Laxman  |

### 9.2.5 添加行

可以使用以下方法添加一行或多行，或修改现有行。

#### 1. (i)

在 dataframe 对象末尾添加行

`data_frame.append(object, ignore_index)`

`object`：包含要追加的行的字典/Series/data_frame。

`ignore_index`：设置为 True 时忽略源对象索引。

追加行后返回一个 dataframe。

**示例**

```python
pandavas = pd.DataFrame({'Rno': [1, 2, 3],
   'Names': ['Dharma', 'Bheem', 'Arjun'], 'Cgp': [8.5, 8.2, 9.2]})

kouravas = pd.DataFrame({'Rno': [1, 2],
   'Names': ['Duryodhan', 'Dussasan'], 'Cgp': [6.8, 6.1]})

pandavas = pandavas.append({'Rno': 6,
   'Names': 'Karna', 'Cgp': 8.99}, ignore_index=True)

print('追加一行后的 Pandavas :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq17.png)n', pandavas)

pandavas = pandavas.append(kouravas, ignore_index=True)

print('与另一个 dataframe 追加后的 Pandavas :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq18.png)n', pandavas)
```

**输出**

追加一行后的 Pandavas：

|    | Rno | Names   | Cgp  |
|----|-----|---------|------|
| 0  | 1   | Dharma  | 8.50 |
| 1  | 2   | Bheem   | 8.20 |
| 2  | 3   | Arjun   | 9.20 |
| 3  | 6   | Karna   | 8.99 |

与另一个 dataframe 追加后的 Pandavas：

|    | Rno | Names    | Cgp  |
|----|-----|----------|------|
| 0  | 1   | Dharma   | 8.50 |
| 1  | 2   | Bheem    | 8.20 |
| 2  | 3   | Arjun    | 9.20 |
| 3  | 6   | Karna    | 8.99 |
| 4  | 1   | Duryodhan| 6.80 |
| 5  | 2   | Dussasan | 6.10 |

## 1. (ii)

`iloc()` 方法在行索引存在时替换指定索引处的行。如果行索引不存在，则生成错误。行索引必须是整数。

`data_frame.iloc[ row_index ] = values_list`

## 1. (iii)

`loc()` 方法替换指定索引处的行。与 `iloc()` 方法不同，如果行索引不存在，则不会生成错误。行标签可以是整数或非整数。

`data_frame.loc[ row_label ] = values_list`

**示例**

```python
# iloc 和 loc
pandavas = pd.DataFrame({'Rno': [1, 2, 3],
   'Names': ['Dharma', 'Bheem', 'Arjun'], 'Cgp': [8.5, 8.2, 9.2]})

pandavas.iloc[1] = [40, 'Nakul', 7.3]
print('iloc 后的 Pandavas :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq19.png)n', pandavas)

pandavas.loc[3] = [5, 'Sahadev', 7.4]
print('loc 后的 Pandavas :![$$\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq20.png)n', pandavas)
```

**输出**

iloc 后的 Pandavas：

|    | Rno | Names  | Cgp  |
|----|-----|--------|------|
| 0  | 1   | Dharma | 8.5  |
| 1  | 40  | Nakul  | 7.3  |
| 2  | 3   | Arjun  | 9.2  |

loc 后的 Pandavas：

|    | Rno | Names    | Cgp  |
|----|-----|----------|------|
| 0  | 1   | Dharma   | 8.5  |
| 1  | 40  | Nakul    | 7.3  |
| 2  | 3   | Arjun    | 9.2  |
| 3  | 5   | Sahadev  | 7.4  |

## 1. (iv)

连接 dataframes

两个或多个 dataframe 对象可以连接以生成一个新的 dataframe 对象。

`pandas.concat(dataframes_list, ignore_index, axis)`

`dataframes_list`：列表中 dataframe 对象的行被连接

`axis` - 0 执行垂直连接，1 执行水平连接

`ignore_index`：设置为 True 时忽略源 `dataframes` 索引

连接后返回一个新的 `dataframe`。

**示例**

```python
# 连接 dataframes
pandavas = pd.DataFrame({'Rno': [1, 2],
   'Names': ['Dharma', 'Bheem'], 'Quality': ['Honesty', 'Strength']})

kouravas = pd.DataFrame({'Rno': [1, 2],
   'Names': ['Duryodhan', 'Dussasan'],
   'Quality': ['Arrogance', 'Antagonist']})

print('垂直
```



### 9.2.6 删除列

可以使用以下方法删除数据框的一列或多列。

1.  (i)

    `pop()` 方法删除指定的列。

    `data_frame.pop('col_name')`

    `data_frame` 会被修改。

    返回被删除的列的值。

    **示例**

    ```python
    pandavas = pd.DataFrame({'Rno': [1,2],
       'Names':['Dharma','Bheem'], 'Quality':['Honesty','Strength']})
    print('pop() method returns deleted column values :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq23.png)n',
       pandavas.pop('Rno'))
    print('Pandavas after delete :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq24.png)n ',pandavas)
    ```

    **输出**

    ```
    pop() method returns deleted column values:
    0      1
    1      2
    Name: Rno, dtype: int64

    Pandavas after delete:
    |    | Names | Quality |
    | --- | --- | --- |
    | 0 | Dharma | Honesty |
    | 1 | Bheem | Strength |
    ```

2.  (ii)

    `drop()` 删除数据框的一列或多列或多行。

    `data_frame.drop(col_row_names, axis, inplace)`

    `col_row_names:` 要删除的列或行标签的列表。

    `axis` - 指定轴，1 表示列，0 表示行。

    `inplace` - 如果设置为 true，则在 `data_frame` 本身上执行操作。

    返回修改后的 `data_frame`。

    **示例：删除列**

    ```python
    pandavas = pd.DataFrame({'Rno': [1,2],
       'Names':['Dharma','Bheem'], 'Quality':['Honesty','Strength']})
    pandavas.drop( [ 'Quality' ] , axis=1, inplace=Ture)
    print('Pandavas after delete :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq25.png)n ',pandavas)
    ```

    **输出**

    ```
    Pandavas after delete:
    |    | Rno | Names |
    | --- | --- | --- |
    | 0 | 1 | Dharma |
    | 1 | 2 | Bheem |
    ```

    **示例：删除行**

    ```python
    pandavas=pd.DataFrame({'Rno':[1,2,3],
       'Names':['Dharma','Bheem','Arjun']})
    pandavas.drop([0,2], axis=0, inplace=True)
    print('Pandavas after deleting rows :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq26.png)n ',pandavas)
    ```

    **输出**

    ```
    Pandavas after deleting rows:
    |    | Rno | Names |
    | --- | --- | --- |
    | 0 | 2 | Bheem |
    ```

### 9.2.7 重命名列名和行标签

可以使用以下方法重命名列名或行标签。

`data_frame.rename( dict_obj, axis, inplace )`

`dict_obj` - 旧名称和新名称作为键值对的字典。

`axis` - 0 表示行，1 表示列。

`inplace` - 如果设置为 true，则在 `data_frame` 本身上执行操作。

**示例**

```python
pandavas = pd.DataFrame({'Rno': [1,2], 'Names':['Dharma','Bheem'],
   'Quality':['Honesty','Strength']})
print('Column names : ', pandavas.columns )
print('Row Labels: ', pandavas.index )
pandavas.rename( {'Rno': 'Position'}, axis=1, inplace=True)
pandavas.rename( {1: 'row2'}, axis=0,inplace=True)
print('After changing column and row label :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq27.png)n', pandavas)
```

**输出**

```
Column names : Index(['Rno', 'Names', 'Quality'], dtype='object')
Row Labels: RangeIndex(start=0, stop=2, step=1)

After changing column and row label:
|    | Position | Names | Quality |
| --- | --- | --- | --- |
| 0 | 1 | Dharma | Honesty |
| row2 | 2 | Bheem | Strength |
```

### 9.2.8 数据框上的方法

以下方法提供数据框对象的信息和摘要统计。

1.  (i)

    `data_frame.info()`

    显示有关数据框的信息，如行标签、列名及其数据类型、每列中非空值的数量、数据框使用的内存等。

    **示例**

    ```python
    pandavas=pd.DataFrame({'Names':['Dharma','Bheem','Arjun'],
       'Cgp':[8.5, 8.2, 9.2], 'Quality':['Honesty','Strength',
          'Wisdom']})
    print(pandavas.info())
    ```

    **输出**

    ```
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 3 entries, 0 to 2
    Data columns (total 3 columns):
    | # | Column | Non-Null | Count | Dtype |
    | --- | --- | --- | --- | --- |
    | 0 | Names | 3 | non-null | object |
    | 1 | Cgp | 3 | non-null | float64 |
    | 2 | Quality | 3 | non-null | object |
    dtypes: float64(1), object(2)
    memory usage: 200.0+ bytes
    None
    ```

2.  (ii)

    `describe()`

    显示有关数据框的统计信息，如数值列的均值、最小值、最大值、计数和四分位数值。

    `data_frame.describe(percentile = None, include = None, exclude = None)`

    `percentile:` 是否返回百分位数。

    `include:` 要包含在结果中的数据类型列表。默认为 None。如果为 None，则仅描述数值列。

    `exclude:` 要从结果中排除的数据类型列表。默认为 None。

    **示例**

    ```python
    print(pandavas.describe())
    ```

    **输出**

    ```
    |    | Cgp |
    | --- | --- |
    | count | 3.000000 |
    | mean | 8.633333 |
    | std | 0.513160 |
    | min | 8.200000 |
    | 25% | 8.350000 |
    | 50% | 8.500000 |
    | 75% | 8.850000 |
    | max | 9.200000 |
    ```

### 9.2.9 列上的函数

以下是数据框一列或多列上的聚合函数，如 `min`、`max`、`sum`、`mean`、标准差、方差等。

**示例**

```python
pandavas=pd.DataFrame({'Names':['Dharma','Bheem','Arjun'],
   'Cgp':[8.5,8.2, 9.2], 'Quality':['Honesty','Strength', 'Wisdom']})
print('Max values of Cgp & Quality :
      ![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq28.png)n',pandavas[['Cgp','Quality']].max())
print('Min values of Cgp & Quality :
      ![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq29.png)n',pandavas[['Cgp','Quality']].min())
print('Sum of Cgp : ',pandavas['Cgp'].sum())
print('Average of Cgp :
      ',round(pandavas['Cgp'].mean(),2))
print('Standard Deviation of Cgp : ',round(pandavas['Cgp'].std(),2))
print('Variance of Cgp : ',round(pandavas['Cgp'].var(),2))
```

**输出**

```
Max values of Cgp & Quality :
      Cgp       9.2
      Quality Wisdom
      dtype: object

Min values of Cgp & Quality :
      Cgp       8.2
      Quality Honesty
      dtype: object

Sum of Cgp : 25.9
Average of Cgp : 8.63
Standard Deviation of Cgp : 0.51
Variance of Cgp : 0.26
```

### 9.2.10 数据框上的运算符

**向量化** - 算术和关系运算符可以应用于数据框的整个列，称为向量化。

(a)

`data_frame[ col_x ]` **operator** `data_frame[ col_y]`

`operator:` 应用于操作数向量的对应值。

返回一个结果向量。

(b)

`data_frame[ col_x ]` **operator** `constant`

`constant` 应用于操作数向量 `col_x` 的每个值。

返回一个结果向量。

**示例：算术运算**

```python
marks= pd.DataFrame({ 'Maths':[87,65,92,56], 'Python':[76,83,69,88],
   'English':[88,90,79,77] })
marks['Maths'] = marks['Maths'] +3
marks['Total'] = marks['Maths'] + marks['Python'] + marks['English']
print('Result of Arithmetic operations :![$$\\backslash $$](img/547372_1_En_9_Chapter_TeX_IEq30.png)n', marks)
```

**输出**

```
Result of Arithmetic operations:
|    | Maths | Python | English | Total |
| --- | --- | --- | --- | --- |
| 0 | 90 | 76 | 88 | 254 |
| 1 | 68 | 83 | 90 | 241 |
| 2 | 95 | 69 | 79 | 243 |
| 3 | 59 | 88 | 77 | 224 |
```

**示例：关系运算**

```python
print(marks[marks['Python']>marks['Maths']])
```



##### 输出

|   | 数学 | Python | 英语 | 总分 |
|---|-------|--------|---------|-------|
| 1 | 68    | 83     | 90      | 241   |
| 3 | 59    | 88     | 77      | 224   |

## 9.3 数据框与文件

数据可以从文件加载到数据框中，反之亦然。支持的常见文件格式包括 CSV（逗号分隔值）、Excel 和 JSON。

### 9.3.1 将数据加载到数据框

将数据从文件加载到数据框的函数有：

1.  `pandas.read_csv('file_path', names, header=None, usecols, nrows, index_col, skiprows, dtypes)`

    | 参数 | 说明 |
    |------|------|
    | `file_path` | 文件路径 |
    | `names` | 新的列名 |
    | `header` | 指定哪一行作为列名。`None` 表示文件中没有列头。默认为 `header=0`。 |
    | `usecols` | 要加载到 `data_frame` 中的列列表 |
    | `nrows` | 从文件开头加载的行数 |
    | `index_col` | 用作 `data_frame` 行索引的文件列 |
    | `skiprows` | 从文件开头跳过的行数 |
    | `dtypes` | 更改列的数据类型。以字典形式指定 |

2.  `pandas.read_excel('file_path', sheet_name, names, header=None, usecols, nrows, index_col, skiprows, dtypes)`

    `sheet_name` 参数指定要使用的工作表列表，可以是索引或工作表名称。其他参数与 `read_csv()` 函数中的含义相同。

3.  `pandas.read_json('file_path')`

### 9.3.2 将数据框保存到文件

类似地，将数据框的数据保存到文件的函数有：

1.  `data_frame.to_csv('file_path', columns, header, index, index_label)`

    | 参数 | 说明 |
    |------|------|
    | `file_path` | 要保存 `data_frame` 的文件路径 |
    | `columns` | 要包含在文件中的列列表 |
    | `header` | `True` - 在输出中包含列名；`False` - 不包含列名，第一行数据被视为列头。 |
    | `index` | `True` / `False` – 是否在输出中跳过索引列 |
    | `index_label` | 行索引列的名称 |

2.  `data_frame.to_excel('file_path', sheet_name, header, columns, index, index_label)`

3.  `data_frame.to_json('file_path')`

**注意：** 从 CSV / Excel 文件读取时，会创建一个额外的 `Unnamed` 列。可以通过使用 `index_col=[0]` 参数将其作为索引列读取来避免此问题。

### 9.3.3 示例

**示例 1：**

```python
from operator import index
import pandas as pd
import numpy as np

data = pd.read_csv('/content/sample_data/Housing.csv', header=0,
   nrows=5, usecols=['Price', 'Area', 'BedRooms'],
   names=['Price', 'Area', 'BedRooms'], dtype={'Area': np.int32})

print('Dataframe created from CSV file :\n', data)
print('Data types of columns :\n', data.dtypes)

# dataframe into Excel file
data.to_excel('sample.xlsx', index_label='Row Label')

# read from Excel file
df_new = pd.read_excel('sample.xlsx', index_col=[0], header=0)
print('Dataframe created from Excel file :\n', df_new)
```

**输出：**

```
Dataframe created from CSV file :
    Price  Area  BedRooms
0  13300000  7420         4
1  12250000  8960         4
2  12250000  9960         3
3  12215000  7500         4
4  11410000  7420         4

Data types of columns:
Price     int64
Area      int32
BedRooms  int64
dtype: object

Dataframe created from Excel file:
   Row Label     Price  Area  BedRooms
0          0  13300000  7420         4
1          1  12250000  8960         4
2          2  12250000  9960         3
3          3  12215000  7500         4
4          4  11410000  7420         4
```

**示例 2：**

```python
pandavas = pd.DataFrame({'Names': ['Dharma', 'Bheem', 'Arjun'],
   'Quality': ['Honesty', 'Strength', 'Wisdom']})

pandavas.to_json('sample.json')       # dataframe into JSON file
df = pd.read_json('sample.json')      # read from JSON file
print('Dataframe created from JSON file : \n', df)
```

**输出：**

```
Dataframe created from JSON file :
    Names   Quality
0  Dharma   Honesty
1   Bheem  Strength
2   Arjun    Wisdom
```

## 9.4 用户自定义模块

Python 模块是一个包含相关函数定义和数据的 Python 脚本的文件。模块提供了代码的可重用性并划分了命名空间。Python 模块可以是以下类型：

1.  **内置模块**是预编码的模块，内置于 Python 安装包中。例如，`datetime`、`math`、`random` 等。

2.  **用户自定义模块**是由用户定义的模块。

### 9.4.1 创建用户自定义模块

使用任何文本编辑器在文件中编写函数定义和数据，并将文件保存为 `.py` 后缀。需要导入模块才能使用文件中定义的函数和数据。一旦模块被导入，它就成为一个变量名。因此，模块名不能是保留字。模块中定义的函数和数据成为模块的属性。

**示例：** `Mymodules` 目录中的 `areas.py` 文件

```python
pi = 3.14

def cir_area(radius):
      return pi * radius * radius

def tri_area(base, height):
      return 0.5 * base * height

def rect_area(breadth, length):
      return breadth * length
```

### 9.4.2 使用模块

一旦创建了模块，就可以通过将它们导入到脚本中来使用模块中定义的函数和变量。我们可以导入模块的特定或所有函数和数据。以下是导入模块的不同方式。

1.  **导入整个模块：** `import module_name`

    这不会导入单个函数。要使用函数，需要用模块名限定函数名。

    **示例：**

    ```python
    import math
    print(math.sqrt(5))
    ```

    **输出：** `2.236`

2.  **导入并重命名：** `import module_name as alias_name`

    **示例：**

    ```python
    import math as m
    print(m.sqrt(5))
    ```

    **输出：** `2.236`

3.  **导入特定函数：** `from module_name import fun_name1, fun_name2...`

    **示例：**

    ```python
    from math import sqrt, pow
    print(pow(3, 5))
    ```

    **输出：** `243.0`

4.  **导入模块所有函数：** `from module_name import *`

    **示例：**

    ```python
    from Mymodules.areas import *
    print(cir_area(5))
    print(tri_area(5, 6))
    ```

    **输出：**

    ```
    78.5
    15.0
    ```

### 9.4.3 列出模块中的函数和数据

首先导入模块，然后使用 `dir(module_name)`。

**示例：**

```python
dir(Mymodules.areas)
```

**输出：**

```
['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'cir_area', 'pi', 'rect_area', 'square_area', 'tri_area']
```

要查看模块的描述和函数详情，使用 `help('Mymodules.areas')`。

**输出：**

```
Help on module Mymodules.areas in Mymodules:

NAME
      Mymodules.areas

FUNCTIONS
      cir_area(radius)
      rect_area(breadth, length)
      square_area(side)
      tri_area(base, height)

DATA
      pi = 3.14

FILE
      C:\users\laksh\mymodules\areas.py
```

列出内置模块：`help('modules')`

### 9.4.4 模块搜索

Python 解释器按以下顺序搜索指定的模块：

*   程序执行的当前目录



如果在当前目录中未找到，则会在`PYTHONPATH`环境变量指定的目录列表中进行搜索。

如果在`PYTHONPATH`中未找到，则会在 Python 安装期间配置的目录列表中进行搜索。

### 1. (vi) 重新加载模块

如果模块已被导入，而该模块后来又进行了更新，要使用更新后的版本，请使用以下命令重新加载模块：

```python
import importlib
importlib.reload(module_name)
```

通过添加一个计算正方形面积的函数来更新`areas.py`文件。

```python
def square_area(side):
      return side*side
```

**示例**

```python
import importlib
importlib.reload(Mymodules.areas)
from Mymodules.areas import *
print(square_area(5))
print(pi)
```

**输出**

```
25
3.14
```

## 9.5 案例研究：数据操作与分析

`mobile`数据集包含不同公司手机的销售数据。数据包括手机的不同特征，如 RAM、内部存储、双卡支持以及手机的价格范围。目标是找出手机不同特征与其销售价格之间的关系。在这个案例研究中，我们将使用这个数据集，利用`pandas`库进行数据操作。

### 1. (i) 将数据集加载到数据框中。

```python
import pandas as pd
df = pd.read_csv('/content/sample_data/mobile_data.csv')
print('Dataset shape : ', df.shape)
print('No. of rows :',df.shape[0], ' \nNo. of columns :',df.shape[1])
print('Column Names:\n',df.columns)
```

**输出**

```
Dataset shape : (2000, 21)
No. of rows : 2000
No. of columns : 21
Column Names:
Index(['battery_power', 'blue', 'clock_speed', 'dual_sim', 'fc', 'four_g',
       'int_memory', 'm_dep', 'mobile_wt', 'n_cores', 'pc', 'px_height',
       'px_width', 'ram', 'sc_h', 'sc_w', 'talk_time', 'three_g',
       'touch_screen', 'wifi', 'price_range'],
      dtype='object')
```

### 1. (ii) 检查属性/列的数据类型。

```python
df.dtypes
```

**输出**

```
battery_power      int64
blue               int64
clock_speed      float64
dual_sim           int64
fc                 int64
four_g             int64
int_memory         int64
m_dep            float64
mobile_wt          int64
n_cores            int64
pc                 int64
px_height          int64
px_width           int64
ram                int64
sc_h               int64
sc_w               int64
talk_time          int64
three_g            int64
touch_screen       int64
wifi               int64
price_range        int64
dtype: object
```

尽管数据类型是整数和浮点数，但有些属性并非连续型。具有少量唯一值的属性可以被视为分类属性。

### 1. (iii) 让我们找出唯一值少于六个的属性。这些可以被视为分类属性。

```python
import numpy as np
cat_cols = []
print('Columns with less than six unique values:')
for col in df.columns:
   n = len(np.unique(df[col]))
   if n<=5:
      print(' ',col,n)
      cat_cols.append(col)
```

**输出**

```
Columns with less than six unique values:
   blue 2
   dual_sim 2
   four_g 2
   three_g 2
   touch_screen 2
   wifi 2
   price_range 4
```

### 1. (iv) 上述属性中，除了`price_range`外，其他都是二元属性。让我们只取这些二元属性。

```python
# Remove price_range from cat_cols
idx = cat_cols.index('price_range')
cat_cols.pop(idx)
print('Binary attributes:\n',cat_cols)
```

**输出**

```
Binary attributes:
   ['blue', 'dual_sim', 'four_g', 'three_g', 'touch_screen', 'wifi']
```

### 1. (v) 让我们检查这些二元属性的值。

```python
print('Binary attributes values:\n',df[cat_cols].head())
```

**输出**

```
Binary attributes values:
      blue  dual_sim  four_g  three_g  touch_screen  wifi
0     0         0       0        0             0     1
1     1         1       1        1             1     0
2     1         1       1        1             1     0
3     1         0       0        1             0     0
4     1         0       1        1             1     0
```

### 1. (vi) 它显示二元值是数字 0/1。让我们将这些二元数字值 0/1 转换为 No/Yes。

```python
for col in cat_cols:
   df[col] = df[col].map({0:'No', 1:'Yes'})
print('After conversion :\n',df[cat_cols].head())
```

**输出**

```
After conversion :
      blue dual_sim four_g three_g touch_screen  wifi
0      No       No     No      No           No   Yes
1     Yes      Yes    Yes     Yes          Yes    No
2     Yes      Yes    Yes     Yes          Yes    No
3     Yes       No     No     Yes           No    No
4     Yes       No    Yes     Yes          Yes    No
```

### 1. (vii) 转换后，二元属性的数据类型更改为`object`类型。

```python
print('Data types of binary attributes:\n',df[cat_cols].dtypes)
```

**输出**

```
Data types of binary attributes:
blue             object
dual_sim         object
four_g           object
three_g          object
touch_screen     object
wifi             object
dtype: object
```

### 1. (viii) 让我们统计每个二元属性中的唯一值。

```python
for col in cat_cols:
   print('Column Name :',col)
   print(df[col].value_counts())
```

**输出**

```
No     1010
Yes     990
Name: blue, dtype: int64
Yes    1019
No      981
Name: dual_sim, dtype: int64
Yes    1043
No      957
Name: four_g, dtype: int64
Yes    1523
No      477
Name: three_g, dtype: int64
Yes    1006
No      994
Name: touch_screen, dtype: int64
Yes    1014
No      986
Name: wifi, dtype: int64
```

**注意：** `value_counts()`函数返回一个 Series 对象，其数据类型为整数。

### 1. (ix) 让我们找出非二元属性的最小值和最大值，并创建一个包含这些值的新数据框。

```python
cols = df.columns
non_cat_cols= [col for col in cols if col not in cat_cols]
# Create a dataframe to contain min & max values
min_max_df = pd.DataFrame()
min_max_df['Min Value'] = df[non_cat_cols].apply(np.min)
min_max_df['Max Value'] = df[non_cat_cols].apply(np.max)
min_max_df.index=non_cat_cols
print(min_max_df)
```

**输出**

```
                Min Value  Max Value
battery_power       501.0     1998.0
clock_speed           0.5        3.0
fc                    0.0       19.0
int_memory            2.0       64.0
m_dep                 0.1        1.0
mobile_wt            80.0      200.0
n_cores               1.0        8.0
pc                    0.0       20.0
px_height             0.0     1960.0
px_width            500.0     1998.0
ram                 256.0     3998.0
sc_h                  5.0       19.0
sc_w                  0.0       18.0
talk_time             2.0       20.0
price_range           0.0        3.0
```

### 1. (x) `px_width`和`px_height`属性可以合并为一个单一属性，例如`resolution`。首先，让我们将这些属性的数据类型更改为字符串。进行此转换是为了使`resolution`列中的值采用标准格式。

```python
# change the datatypes to string
df['px_height']=df['px_height'].astype(str)
df['px_width']=df['px_width'].astype(str)
print('After changing the data types:\n',df[['px_height','px_width']].dtypes)
```

**输出**

```
After changing the data types:
   px_height    object
px_width     object
dtype: object
```

### 1. (xi) 创建一个名为`resolution`的新列，并删除`px_width`和`px_height`列。

```python
df['resolution']= df['px_width']+' x '+df['px_height']
# remove 'px_width','px_height' columns
df.drop(['px_width','px_height'], axis=1, inplace=True)
print('Display first five values of "resolution" column \n',df[['resolution']].head())
```

**输出**

```
Display first five values of "resolution" column
      resolution
0       756 x 20
1    1988 x 905
2   1716 x 1263
3   1786 x 1216
4   1212 x 1208
```

**练习**

1.  1.




## 数据处理与 SQLite3

### 数据处理任务

1.  从 CSV 文件读取数据到 dataframe 并执行以下操作
    1.  (a)
        创建一个仅包含浮点数列的 dataframe。
    2.  (b)
        计算每列的均值和标准差。

2.  创建一个包含 Name、Unit price 和 Quantity 列的水果 dataframe，数据从用户输入获取。执行以下操作
    1.  (a)
        通过将 Unit price 与 Quantity 相乘，添加`amount`列。
    2.  (b)
        将 dataframe 写入名为`Fruits`的 JSON 文件。

3.  从包含 10 名学生的 RNo、Name 以及 Python、Java 和 Maths 三门科目成绩的 Excel 文件中读取数据。执行以下操作
    1.  (a)
        添加`total`列，计算 Python、Java 和 Maths 的总分。
    2.  (b)
        创建一个 CSV 文件，仅包含总分超过 200 分的学生。

4.  创建一个包含用户输入的 name 和 mail Id 的 dataframe。创建两个文件
    1.  (a)
        `Gmails.csv` - 包含 Gmail ID 的行。
    2.  (b)
        `Others.csv` - 剩余的行。

5.  一个文件包含 10 名学生的 Python 和 Java 成绩。第二个文件包含相同学生的 Maths 和 English 成绩。执行以下操作
    1.  (a)
        创建一个包含所有四门科目成绩的 dataframe。
    2.  (b)
        添加`total`列，计算所有四门科目的总分。
    3.  (c)
        创建一个文件，其中总分高于平均分。

### 复习题

考虑以下名为`df`的数据框，用于问题 1 到 5。

|    | Product | Price |
| --- | --- | --- |
| 0 | Laptop | 1200 |
| 1 | Printer | 150 |
| 2 | Tablet | 300 |
| 3 | Desk | 450 |
| 4 | Chair | 200 |

1.  (1)
    `df.size`的输出是什么？
    1.  (a) 5
    2.  (b) 4
    3.  (c) 10
    4.  (d) 6

2.  (2)
    `len(df[df['Price']>400])`的输出是什么？
    1.  (a) 1
    2.  (b) 2
    3.  (c) 3
    4.  (d) 生成错误

3.  (3)
    `df['Product'].max()`的输出是什么？
    1.  (a) Tablet
    2.  (b) Desk
    3.  (c) Chair
    4.  (d) Printer

4.  (4)
    执行以下代码后的输出是什么？
    ```
    df.loc[2] = ['Desktop', 1300]
    print(df.shape)
    ```
    1.  (a) (5,2)
    2.  (b) (4,2)
    3.  (c) (6,2)
    4.  (d) (5,3)

5.  (5)
    `print(len(df.columns))`的输出是什么？
    1.  (a) 3
    2.  (b) 2
    3.  (c) 5
    4.  (d) 4

6.  (6)
    关于 dataframe，以下哪项描述不正确？
    1.  (a) Dataframe 可以只有一列。
    2.  (b) Dataframe 可以为空。
    3.  (c) Dataframe 的行有标签。
    4.  (d) Dataframe 的行标签只能是整数。

7.  (7)
    以下哪种方法用于删除 dataframe 的一列？
    1.  (a) `del()`
    2.  (b) `delete()`
    3.  (c) `pop()`
    4.  (d) `remove()`

8.  (8)
    显示表格前五行的方法是？
    1.  (a) `head()`
    2.  (b) `head(5)`
    3.  (c) `first(5)`
    4.  (d) a 和 b 都正确

9.  (9)
    将数据从 dataframe 写入 CSV 文件的方法是？
    1.  (a) `df.read_csv()`
    2.  (b) `pd.read_csv()`
    3.  (c) `df.to_csv()`
    4.  (d) `pd.to_csv()`

10. (10)
    以下哪项不是 dataframe 的属性？
    1.  (a) `Size`
    2.  (b) `len()`
    3.  (c) `ndim`
    4.  (d) `dtypes`

© 作者 2024 A. L. Muddana, S. Vinayakam Python for Data Science [`doi.org/10.1007/978-3-031-52473-8_10`](https://doi.org/10.1007/978-3-031-52473-8_10)

# 10. SQLite3

A. Lakshmi Muddana^(1  ) and Sandhya Vinayakam^(1  )
(1) Department of Computer Science and Engineering, Gandhi Institute of Technology and Management (GITAM), Hyderabad, India
A. Lakshmi Muddana (Corresponding author) Email: kapoor@anebooks.com
Sandhya Vinayakam Email: sunil@anebooks.com

为了管理大量数据，必须以有组织和结构化的方式存储数据，以便于访问和操作。数据库管理系统（DBMS）是一种用于存储、检索和操作数据库中数据的软件系统。不同类型的 DBMS 包括关系数据库、层次数据库、网络数据库等。关系数据库管理系统以表格形式组织数据。每个表由表示属性（属性）的列和表示属性值的行组成。流行的关系数据库系统包括 Oracle、MySQL、PostgreSQL、IBM DB2、SQLite 等。SQL 是一种结构化查询语言，用于存储、检索和操作存储在关系数据库中的数据。

SQLite3 是一种基于文件的关系数据库管理系统，数据存储在平面文件中。创建和使用数据库很简单。虽然它不是一个功能齐全的数据库，但它提供了大量标准 SQL 命令，非常适合初学者。Python 提供了一个`sqlite3`模块，用于实现基于 SQL 的数据库管理系统。

使用 SQLite 数据库需要以下步骤：

1.  (1)
    导入`sqlite3`模块。
    ```
    import sqlite3
    ```

2.  (2)
    通过使用`connect`方法打开数据库文件来建立与数据库的连接。
    ```
    connection_obj = sqlite3.connect('database_name')
    ```
    该方法接受数据库名称作为参数并返回连接对象。如果数据库名称不存在，则会创建一个新的数据库文件。

3.  (3)
    在`connection`对象上创建一个`cursor`对象。游标对象充当 SQLite 数据库和 SQL 查询之间的接口。
    ```
    cursor_object = connection_obj.cursor()
    ```

4.  (4)
    使用游标对象或连接对象上的`execute`方法执行 SQL 查询。
    ```
    cursor_object.execute(sql_query)
    connection_object.execute(sql_query)
    ```
    `sql_query`被指定为字符串。
    返回查询结果作为一组记录。
    可以使用以下 fetch 方法访问结果集：
    *   `fetchall()` — 返回结果集的所有剩余记录。
    *   `fetchone()` — 返回结果集的当前记录。
    *   `fetchmany(size)` — 返回结果集的下`size`条记录。

    **注意：** 当在`connection`对象上调用`execute`方法时，会创建一个中间`cursor`对象来执行查询。

## 10.1 SQL 命令

与 SQLite3 数据库交互的命令类似于标准 SQL 命令。这些命令可以分为

### 10.1.1 数据定义语言（DDL）

关系数据库由一组表组成。每个表由表示属性的列和包含属性值的记录/行定义。

DDL 命令包括创建新表、通过添加/删除列来更改现有表的结构、删除表、重命名表和重命名列名等。

1.  (i)
    **创建新表**
    ```
    CREATE TABLE table_name (col1 datatype, col2 datatype ...)
    ```
    | *col1, col2* ...: | 列的名称。 |
    | --- | --- |
    |  | 名称不区分大小写 |
    | *datatype*: | 列中值的数据类型。 |

    支持的数据类型是`integer`、`real`、`text`、`blob`、`NULL`。

    可选参数是
    *   `default:` 列的每行的默认值。
    *   `NOT NULL` 表示该列的值不能为 null。
    *   表的`PRIMARY KEY`。值应该是唯一的/不同的。

2.  (ii)
    **更改现有表的结构**
    1.  a.
        向表中添加新列
        ```
        ALTER TABLE table_name ADD COLUMN col_name datatype [ DEFAULT value PRIMARY KEY NOT NULL ]
        ```
    2.  b.
        删除列
        ```
        ALTER TABLE table_name DROP COLUMN col_name
        ```
    3.  c.
        重命名表
        ```
        ALTER TABLE table_name RENAME TO new_table_name
        ```
    4.  d.
        重命名列
        ```
        ALTER TABLE table_name RENAME COLUMN old_col_name TO new_col_name
        ```




## 10.1.2 数据操作语言（DML）

数据操作命令包括插入、删除或修改表中的记录/行。

### 1. 向表中插入行

1.  按照表中列的顺序插入单行

    ```sql
    INSERT INTO table_name VALUES (column_values)
    ```

2.  按照表中列的顺序插入多行。

    ```sql
    INSERT INTO table_name VALUES (column_values), (column_values), (column_values)...
    ```

3.  按照命令中指定的列列表顺序插入行。

    ```sql
    INSERT INTO tablel_name (col_list) VALUES (values_list)
    ```

### 2. 更新或修改表中的记录

1.  更新满足条件的单个列。

    ```sql
    UPDATE table_name SET col1= new_value WHERE condition
    ```

2.  更新满足条件的多个列。

    ```sql
    UPDATE table_name SET col1= new_value, col2= new_value ... WHERE condition
    ```

### 3. 删除表中的记录

1.  删除满足条件的一行或多行

    ```sql
    DELETE FROM table_name WHERE condition
    ```

2.  删除所有行

    ```sql
    DELETE FROM table_name
    ```

    所有行都被删除，但表结构仍然存在。

## 10.1.3 数据查询语言（DQL）

`select` 语句从一个或多个表中检索记录。

```sql
SELECT column_names FROM table_names WHERE condition
ORDER BY col_name ASC/DESC, col_name ASC/DESC...
GROUP BY col_names
```

| `column_names`: | 结果集中的列。 |
| :--- | :--- |
| `table_names`: | 用逗号分隔的表名。使用连接操作从多个表中提取记录。 |
| `condition`: | 选择满足条件的行 |

根据 `ORDER BY` 子句中指定的列，按升序（`ASC`）或降序（`DESC`）对结果集进行排序。

记录根据 `GROUP BY` 子句中指定列的每个不同值进行分组。聚合函数如 `min()`、`max()`、`avg()`、`sum()`、`count()` 等应用于每个分组，产生一个值。

## 10.1.4 示例

```python
con = sqlite3.connect('course.db')
cur = con.cursor()
```

1.  创建一个名为 `student` 的新表

    ```python
    cur.execute('CREATE TABLE student(Rno INTEGER NOT NULL, Name TEXT DEFAULT "XYZ")')
    cur.execute('CREATE TABLE marks(Rno INTEGER NOT NULL, Python INTEGER DEFAULT 0, Maths INTEGER DEFAULT 0)')
    ```

    **输出**

    ```
    sqlite3.Cursor object at 0x00000299AEADD140>
    ```

2.  可以使用以下命令获取数据库的表集

    ```python
    print(cursor.execute("select name from sqlite_master where type='table'").fetchall())
    ```

    **输出**

    ```
    [('student',), ('marks',)]
    ```

    表描述指定了列号、列名、数据类型、值是否可以为 `NULL`、默认值以及该列是否定义了主键。以下查询给出表描述：

    ```python
    cur.execute("pragma table_info(student)").fetchall()
    ```

    **输出**

    ```
    [(0, 'Rno', 'INTEGER', 1, None, 0), (1, 'Name', 'TEXT', 0, "'XYZ'", 0)]
    ```

3.  向表中插入行

    ```python
    # 插入单行
    cur.execute('INSERT INTO student VALUES(1, "Dharma")')
    # 插入多行
    cur.execute('INSERT INTO student VALUES(1, "Dharma"), (2, "Bheem")')
    # 插入单列值，另一列取默认值
    cur.execute('INSERT INTO student (Rno) VALUES(3),(4)')
    ```

4.  使用 `select` 查询从表中检索记录

    ```python
    result = cur.execute('SELECT * FROM student')
    print('第一条记录 : ', result.fetchone())
    print('接下来的两条记录 : ', result.fetchmany(2))
    print('剩余记录 ', result.fetchall())
    ```

    **输出**

    ```
    第一条记录 : (1, 'Dharma')
    接下来的两条记录 : [(1, 'Dharma'), (2, 'Bheem')]
    剩余记录 : [(3, 'XYZ'), (4, 'XYZ')]
    ```

5.  添加名为 `phone` 的新列

    ```python
    cur.execute("ALTER TABLE student ADD COLUMN phone INTEGER DEFAULT 1234")
    print('添加新列 phone 后的表描述：')
    print(cur.execute("pragma table_info(student)").fetchall())
    print('表中的记录：')
    print(cur.execute("select * from student").fetchall())
    ```

    **输出**

    ```
    添加新列 phone 后的表描述：
    [(0, 'Rno', 'INTEGER', 1, None, 0), (1, 'Name', 'TEXT', 0, "'XYZ'", 0), (2, 'phone', 'INTEGER', 0, '1234', 0)]
    表中的记录：
    (1, 'Dharma', 1234), (1, 'Dharma', 1234), (2, 'Bheem', 1234), (3, 'XYZ', 1234), (4, 'XYZ', 1234)]
    ```

6.  将列 `phone` 重命名为 `Mobile`

    ```python
    cur.execute('ALTER TABLE student RENAME COLUMN phone TO Mobile')
    print(cur.execute('PRAGMA table_info(student)').fetchall())
    ```

    **输出**

    ```
    (0, 'Rno', 'INTEGER', 1, None, 0), (1, 'Name', 'TEXT', 0, "'XYZ'", 0), (2, 'Mobile', 'INTEGER', 0, '1234', 0)]
    ```

7.  删除满足条件的记录

    ```python
    # 从表中删除行
    cur.execute('DELETE FROM student WHERE Name="Dharma"')
    print("删除 Dharma 后的记录：")
    print(cur.execute("select * from student").fetchall())
    ```

    **输出**

    ```
    删除 Dharma 后的记录：
    (2, 'Bheem', 1234), (3, 'XYZ', 1234), (4, 'XYZ', 1234)]
    ```

    **注意：** 如果未指定 `where` 子句，则所有记录都将被删除。

8.  更新 `Name` 列的值

    ```python
    nm1, nm2 = input('输入学号为 3 和 4 的姓名，用空格分隔').split()
    cur.execute('UPDATE student SET Name= ? WHERE Rno==?', (nm1, 3))
    cur.execute('UPDATE student SET Name= ? WHERE Rno==?', (nm2, 4))
    print('更新后的记录：\n', cur.execute('SELECT * FROM student').fetchall())
    ```

    **输出**

    ```
    输入学号为 3 和 4 的姓名，用空格分隔 Nakul Sahadev
    更新后的记录：
    [(2, 'Bheem', 1234), (3, 'Nakul', 1234), (4, 'Sahadev', 1234)]
    ```

9.  删除列

    ```python
    cur.execute('ALTER TABLE student DROP COLUMN mobile')
    print('删除 mobile 列后：\n', cur.execute('PRAGMA table_info(student)').fetchall())
    print('按 Name 排序记录：\n')
    cur.execute('SELECT * FROM student ORDER BY Name DESC').fetchall()
    ```

    **输出**

    ```
    删除 mobile 列后：
    [(0, 'Rno', 'INTEGER', 1, None, 0), (1, 'Name', 'TEXT', 0, "'XYZ'", 0)]
    按 Name 排序记录：
    (4, 'Sahadev'), (3, 'Nakul'), (2, 'Bheem')]
    ```

10. 将表名更改为 `students_info`

    ```python
    cur.execute('ALTER TABLE student RENAME TO students_info')
    print('数据库中的表列表：\n')
    cur.execute('SELECT name FROM sqlite_master').fetchall()
    ```

    **输出**

    ```
    数据库中的表列表：
    [('students_info',), ('marks',)]
    ```

11. 从数据库中删除表

    ```python
    cur.execute('DROP TABLE students_info')
    ```



## 10.2 案例研究：数据库创建与操作

考虑以下包含学生信息的文件。

*details.csv:* 该文件包含学生的详细信息，如学号、姓名和邮箱 ID。

sem1.csv、sem2.csv、sem3.csv：每个文件包含学号以及学生在相应学期获得的绩点。

创建一个包含多个表的数据库，每个文件对应一个表。应用以下`sqlite3`函数，例如通过连接现有表创建新表以及进行数据分析查询等。

### (i)
将每个文件的内容读入数据框。

```python
import pandas as pd

df_details = pd.read_csv('/content/sample_data/Marks/details.csv')
df_sem1 = pd.read_csv('/content/sample_data/Marks/sem1.csv')
df_sem2 = pd.read_csv('/content/sample_data/Marks/sem2.csv')
df_sem3 = pd.read_csv('/content/sample_data/Marks/sem3.csv')
```

### (ii)
打开数据库并创建游标以执行查询。

```python
import sqlite3

con = sqlite3.connect('performance.db')
cur = con.cursor()
```

如果名为`performance.db`的新数据库不存在，则会创建它。

### (iii)
显示数据库中的表。

```python
print(cur.execute("select name from sqlite_master where type='table'").fetchall())
```

**输出**
```
[ ]
```

由于是新创建的数据库，它不包含任何表。

### (iv)
从数据框创建表。

```python
df_details.to_sql('details', con, index=False)
df_sem1.to_sql('sem1', con, index=False)
df_sem2.to_sql('sem2', con, index=False)
df_sem3.to_sql('sem3', con, index=False)
```

### (v)
创建表后，显示数据库中的表。

```python
print(cur.execute("select name from sqlite_master where type='table'").fetchall())
```

**输出**
```
[('details',), ('sem1',), ('sem2',), ('sem3',)]
```

### (vi)
显示表描述。

```python
print('Description of the table- details:')
print(cur.execute("pragma table_info(details)").fetchall())
print('Description of the table- sem1:')
print(cur.execute("pragma table_info(sem1)").fetchall())
print('Description of the table- sem2:')
print(cur.execute("pragma table_info(sem2)").fetchall())
print('Description of the table- sem3:')
print(cur.execute("pragma table_info(sem3)").fetchall())
```

**输出**
```
Description of the table- details:
[(0,'Rno', 'INTEGER', 0, None,0),(1, 'Name', 'TEXT',0, None,0), (2, 'Mail_id', 'TEXT', 0, None, 0)]
Description of the table- sem1:
[(0, 'Rno', 'INTEGER', 0, None, 0), (1,'sem1_gp', 'REAL', 0, None, 0)]
Description of the table- sem2:
[(0,'Rno', 'INTEGER',0, None, 0), (1, 'sem2_gp', 'REAL',0, None, 0)]
Description of the table- sem3:
[(0,'Rno', 'INTEGER', 0, None, 0), (1, 'sem3_gp', 'REAL', 0, None, 0)]
```

### (vii)
通过`Rno`列连接四个表，创建一个名为`marks`的新表。

```python
cur.execute('CREATE TABLE marks AS select a.Rno,a.Name, b.Sem1_gp, c.Sem2_gp, d.Sem3_gp from details a INNER JOIN sem1 b on a.Rno=b.Rno INNER JOIN sem2 c on a.Rno=c.Rno INNER JOIN sem3 d on a.Rno=d.Rno')
```

**输出**
```
<sqlite3.Cursor at 0x7f55a6a59ce0>
```

### (viii)
创建`marks`表后，显示数据库中的表。

```python
print('Tables of the database')
print(cur.execute("select name from sqlite_master where type='table'").fetchall())
```

**输出**
```
Tables of the database
[('details',), ('sem1',), ('sem2',), ('sem3',), ('marks',)]
```

### (ix)
获取`marks`表的第一条记录。

```python
cur.execute('select * from marks').fetchone()
```

**输出**
```
(222010401002, 'Boyapalli Sreenath Reddy', 8.59, 8.66, 8.77)
```

### (x)
提取并显示每个学期的优等生。

```python
sem1_topper = cur.execute('select Name, max(Sem1_gp) from marks').fetchall()
print('Sem1 Topper : ',sem1_topper)

sem2_topper = cur.execute('select Name, max(Sem2_gp) from marks').fetchall()
print('Sem2 Topper : ',sem2_topper)

sem3_topper = cur.execute('select Name, max(Sem3_gp) from marks').fetchall()
print('Sem3 Topper : ',sem3_topper)
```

**输出**
```
Sem1 Topper : [('Vijay Paul Reddy Nakkala', 9.68)]
Sem2 Topper : [('Kaila Kavya', 9.2)]
Sem3 Topper : [('Chittimalla Aravind', 9.6)]
```

### (xi)
提取在所有三个学期中绩点均超过 9 分的学生。

```python
all_above9 = cur.execute('select Rno, Name, Sem1_gp, Sem2_gp, Sem3_gp from marks where (Sem1_gp>=9 and Sem2_gp>=9 and Sem3_gp>=9)').fetchall()
print('Students who scored more 9 grade point in all three semesters:')
for student in all_above9:
    print(' ',student)
```

**输出**
```
Students who scored more 9 grade point in all three semesters:
 (222010401004, 'Kaila Kavya', 9.43, 9.2, 9.33)
 (222010401031, 'Chittimalla Aravind', 9.14, 9.11, 9.6)
```

### (xii)
提取在任何学期中绩点为零的学生。

```python
gp_0 = cur.execute('select * from marks where (Sem1_gp=0 or Sem2_gp=0 or Sem3_gp=0 )').fetchall()
print('Students who scored 0 grade point in any of the 3 semesters:')
for student in gp_0:
    print(' ', student)
```

**输出**
```
Students who scored 0 grade point in any of the 3 semesters:
 (222010401030, 'Vadde Shirisha', 8.35, 8.14, 0.0)
 (222010401032, 'Rishi Kanth Reddy', 8.46, 7.82, 0.0)
 (222010401037, 'Nallama Veena Anusha', 7.0, 0.0, 0.0)
 (222010401047, 'Rakesh Daddali', 7.43, 0.0, 7.7)
```

### (xiii)
聚合函数

```python
cur.execute('CREATE TABLE performance(Rno INTEGER, Family TEXT, Marks INTEGER)')

# take data from file into dataframe
df1= pd.read_csv('/content/sample_data/performance.csv')

# records formed from dataframe
records = df1.itertuples(index=False, name=None)
result = list(records)

# insert many records
cur.executemany('insert into performance values(?,?,?)', result)

cur.execute('select * from performance').fetchall()

cur.execute('select round(avg(Marks),2) , sum(Marks), Family from performance group by Family').fetchall()
```

**输出**
```
[(5, 'pandavas', 85), (1, 'pandavas', 78), (3, 'pandavas', 91), (2, 'pandavas', 82), (4, 'pandavas', 79), (6, 'kouravas', 93), (8, 'kouravas', 67), (7, 'kouravas', 69)]
[(76.33, 229, 'kouravas'), (83.0, 415, 'pandavas')]
```

### (xiv)
从多个表中访问记录

```python
df1 = pd.read_csv('/content/sample_data/samp1.csv')
df1.to_sql('samp1', con, index=False)

df2= pd.read_csv('/content/sample_data/samp2.csv')
df2.to_sql('samp2', con, index=False)

print(cur.execute('select * from samp1').fetchall())
print(cur.execute('select * from samp2').fetchall())

# join on Rno and extract Name from samp1 & Marks from samp2
print(cur.execute('select samp1.Name, samp2.Marks from samp1 inner join samp2 on samp1.Rno=samp2.Rno').fetchall())
```

**输出**
```
[(1, 'Ram'), (2, 'Bheem'), (3, 'Shyam'), (4, 'Tom')]
[(3, 78), (2, 87), (1, 98), (4, 76)]
[('Ram', 98), ('Bheem', 87), ('Shyam', 78), ('Tom', 76)]
```

### (xv)
要获取自连接打开以来插入、删除或修改的行数，请使用以下方法：

```python
con.total_changes()
```

**输出：** 9

### (xvi)
事务应该被提交。否则，更改不会保存到数据库中，也不会对其他数据库连接可见。

```python
con.commit()
```

### (xvii)
完成数据库操作后，使用以下命令关闭连接：

```python
con.close()
```



# 11. 正则表达式

A. Lakshmi Muddana 和 Sandhya Vinayakam
印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系
A. Lakshmi Muddana（通讯作者） 邮箱：kapoor@anebooks.com
Sandhya Vinayakam 邮箱：sunil@anebooks.com

正则表达式是定义给定文本中搜索模式的字符序列。它们用于模式匹配、模式查找以及在给定文本中进行替换。正则表达式可能包含在定义模式时具有特殊含义的元字符和特殊序列。正则表达式通常用于自然语言处理任务，如数据验证、数据过滤和清理、网络爬虫等。

Python 提供了 `re` 模块来处理正则表达式。`re` 模块提供以下函数：

1.  `search()`
2.  `sub()`
3.  `subn()`
4.  `findall()`
5.  `split()`

首先，导入 `re` 模块以使用这些函数：

```python
import re
```

除了字符之外，正则表达式还可以包含元字符和特殊序列来定义模式。

## 11.1 元字符和特殊序列

1.  `.` 匹配除换行符（`\n`）之外的任何单个字符。
    例如，`.ock` 匹配 lock、mock、rock、sock...
2.  `*` 匹配其前面的字符出现零次或多次。
    例如，`a*z` 匹配 z、az、aaz、aaaz...
3.  `+` 匹配其前面的字符出现一次或多次。
    例如，`a+z` 匹配 az、aaz、aaaz...
4.  `?` 匹配其前面的字符出现零次或一次。
    例如，`a?z` 匹配 z、az
5.  `{n}` 将左侧字符重复 n 次。
    例如，`a{2}z` 匹配 aaz
6.  `{n1,n2}` 将左侧字符重复至少 n1 次，最多 n2 次。
    例如，`a{3,5}z` 匹配 aaaz、aaaaz、aaaaaz
7.  `[ ]` 匹配方括号中指定的任何字符。字符集可以指定为单个字符或范围。
    例如，`[crmpb]at` 匹配 cat、rat、mat、pat、bat
    `[b-h]at` 匹配从 b 到 h 的任何字符：bat、cat、dat、eat、fat、gat、hat
8.  `^` 可以在 `[ ]` 内使用，以匹配除指定字符之外的字符。
9.  `\d` 匹配任何单个十进制数字。它与 `[0-9]` 相同。

---

在成绩表中创建一个新列 `Average_gp`，包含三个学期平均绩点。

1.  (a)
    计算三个学期的平均绩点。
    ```python
    avg_gp = cur.execute('select Rno,
    round(( Sem1_gp+Sem2_gp + Sem3_gp)/3,2)
    from marks ').fetchall()
    ```

2.  (b)
    添加新列。
    ```python
    cur.execute('ALTER TABLE marks ADD COLUMN
    Average_gp REAL').fetchall()
    cur.execute("pragma table_info(marks)").fetchall()
    ```
    **输出**
    ```
    [(0, 'Rno', 'INT', 0, None, 0),
     (1, 'Name', 'TEXT', 0, None, 0),
     (2, 'sem1_gp', 'REAL', 0, None, 0),
     (3, 'sem2_gp', 'REAL', 0, None, 0),
     (4, 'sem3_gp', 'REAL', 0, None, 0),
     (5, 'Average_gp', 'REAL', 0, None, 0)]
    ```

3.  (c)
    用计算出的平均绩点更新该列。
    ```python
    for val in avg_gp:
        cur.execute('UPDATE marks SET Average_gp=? where Rno=?',[val[1],val[0] ] )
    ```

4.  (d)
    更新 `Average_gp` 列后显示前三条记录。
    ```python
    results = cur.execute('select * from marks').fetchmany(3)
    for record in results:
        print(record)
    ```
    **输出**
    ```
    (222010401002, 'Boyapalli Sreenath Reddy', 8.59, 8.66,
    8.77, 8.67)
    (222010401003, 'Adnan Yacoob Mohammed', 7.84, 7.93,
    7.98, 7.92)
    (222010401004, 'Kaila Kavya', 9.43, 9.2, 9.33, 9.32)
    ```

### 练习

1.  创建一个名为 `branch` 的数据库，包含以下表：
    *   `Student` 表，包含 `Rno`、`Name`、`e_mail`
    *   `Marks` 表，包含 `Rno`、`Python_marks`、`Maths_marks`（最高 100 分）

2.  执行以下操作：
    1.  从用户获取值，在 `Student` 表中插入 10 行。
    2.  从 `.CSV` 文件在 `Marks` 表中插入 10 行。
    3.  添加一个 `Total` 列，对 Python 和数学成绩求和。
    4.  显示总分超过 150 分（满分 200 分）的学生。
    5.  找出总分最高的学生，并显示其姓名和 `e_mail`。
    6.  为每门科目得分低于 50 分的学生添加 5 分的加分。

### 复习题

1.  (1) `sqlite3` 是一个 ................ 基础的数据库管理系统。
    *   (a) 文件
    *   (b) 对象
    *   (c) 关系对象
    *   (d) 层次结构

2.  (2) .................. 方法用于在 `sqlite3` 中创建数据库。
    *   (a) `Create()`
    *   (b) `Connect()`
    *   (c) `Open()`
    *   (d) `execute()`

3.  (3) 识别关于导入 `sqlite3` 模块的正确语句。
    *   (a) `import sqlite3`
    *   (b) `import Sqlite`
    *   (c) `import SQLite3`
    *   (d) `import SQLITE3`

4.  (4) .................. 对象充当 `sqlite3` 数据库和 SQL 查询之间的接口。
    *   (a) Execute
    *   (b) Cursor
    *   (c) Connect
    *   (d) Sqlite

5.  (5) `sqlite3` 的 ............... 方法用于访问 SQL 查询的结果。
    *   (a) `fetchall()`
    *   (b) `select()`
    *   (c) `fetch()`
    *   (d) `get()`

6.  (6) 从以下选项中找出一个 DDL 命令。
    *   (a) `INSERT`
    *   (b) `UPDATE`
    *   (c) `ALTER`
    *   (d) `SET`

7.  (7) 识别在 `sqlite3` 中连接数据库的正确语法。
    *   (a) `sqlite.connect()`
    *   (b) `sqlite.connect.'database'`
    *   (c) `sqlite3.connect('database')`
    *   (d) `sqlite('database')`

8.  (8) ..................... 命令用于更改现有表的结构。
    *   (a) `CREATE`
    *   (b) `DELETE`
    *   (c) `UPDATE`
    *   (d) `ALTER`

9.  (9) 要从数据库表中检索一条或多条记录，使用 .................... 语句。
    *   (a) `RETRIEVE`
    *   (b) `EXECUTE`
    *   (c) `SELECT`
    *   (d) `RUN`

10. (10) ........................... 语句用于根据条件更改列值。
    *   (a) `SELECT`
    *   (b) `UPDATE`
    *   (c) `ALTER`
    *   (d) `DROP`

© 作者 2024 A. L. Muddana, S. Vinayakam
Python for Data Science
https://doi.org/10.1007/978-3-031-52473-8_11



## 11.1 正则表达式元字符

10. `\D` 匹配任何非十进制数字的单个字符。它与 `[⁰-9]` 相同。

11. `\s` 匹配任何单个空白字符，如空格、制表符、回车符、换页符、换行符。

12. `\S` 匹配任何单个非空白字符。
    例如，`A\s\d` 匹配 A 后跟任何空白字符再跟一个数字。

13. `\w` 匹配任何单个字母数字字符，即字母、数字和下划线。
    例如，`A\w` 匹配 A 后跟任何字母、数字或下划线。

14. `\W` 匹配任何非字母数字字符。

15. `$` 检查字符串是否以美元符号前的模式结尾。

16. `^` 检查字符串是否以脱字符后的模式开头。

    **示例**
    ```python
    greet = "Python is a high level language"
    print(re.search('language$', greet))
    print(re.search('^Python', greet))
    ```
    **输出**
    ```
    <re.Match object; span=(23, 31), match='language'>
    <re.Match object; span=(0, 6), match='Python'>
    ```

17. `|` 该运算符匹配两个操作数中的任意一个。

    **示例**
    ```python
    fruits = "Banana Rs40, Apples $10, Oranges Rs55 Mango $11"
    print(re.findall("Rs\d+|\$\d+", fruits))
    ```
    **输出**
    ```
    ['Rs40', '$10', 'Rs55', '$11']
    ```

18. `()` 通过将每个模式括在 `( )` 中来对模式进行分组。

19. `\` 是一个转义字符。`\` 后面的字符没有特殊含义。

### 特殊序列

1. `\A` 如果序列位于字符串的开头，则返回匹配。

2. `\Z` 如果序列位于字符串的结尾，则返回匹配。

3. `\B` 如果序列位于单词的结尾，则返回匹配。

## 11.2 正则表达式函数

Python 的 `re` 模块提供了以下函数来处理正则表达式。

1. `split()` 函数在输入字符串中模式出现的位置分割字符串。

    **语法**
    ```
    re.split(pattern, input_string, max_split)
    ```

    | 参数 | 描述 |
    | :--- | :--- |
    | `pattern` | 定义分割分隔符的正则表达式。 |
    | `input_string` | 要分割的输入字符串。 |
    | `max_split` | 可能发生的最大分割次数。它是可选的，默认为所有可能的分割。 |

    返回子字符串列表。

    **示例**
    ```python
    # 按空格分割两次
    feature = "Python is a dynamically typed language"
    words = re.split(r'\s', feature, 2)
    print("Two splits by space :\n", words)

    # 按模式分割
    fruits = "Banana 40Rs.Apples 65Rs.Oranges 55"
    print("Split by a pattern : ", re.split("Rs.", fruits))
    ```
    **输出**
    ```
    Two splits by space :
      ['Python', 'is', 'a dynamically typed language']
    Split by a pattern : ['Banana 40', 'Apples 65', 'Oranges 55']
    ```

2. **模式替换：** 在输入字符串中搜索匹配的模式，并用新字符串替换。这可以通过以下两个函数完成：

    a. `sub()` 函数用新字符串替换匹配的模式。

        **语法**
        ```
        re.sub(pattern, new_substring, input_string)
        ```

        | 参数 | 描述 |
        | :--- | :--- |
        | `pattern` | 要匹配的正则表达式。 |
        | `input_string` | 要搜索的输入字符串。 |
        | `new_substring` | 用于替换匹配项的字符串。 |

        如果找到匹配项，它返回替换后的新字符串。否则返回原始输入字符串。

    b. `subn()` 函数与 `sub()` 相同，但它返回一个包含新字符串和替换次数的元组。

        **示例**
        ```python
        fruits = "Banana Rs.40 Apples Rs.65 Oranges Rs.55"
        fruits_new = re.sub('Rs.', '$', fruits)
        print("Result of sub() : ", fruits_new)
        print("Result of sub()– only first two matches :\n", re.sub('Rs.', '$', fruits, 2))
        print("Result of subn()– substitute digits :\n", re.subn(r'\d', '?', fruits))
        print("Result of subn()– substitute non-alphanumeric: \n", re.subn(r'\W', '?', fruits))
        print('Input string is unchanged :\n', fruits)
        ```
        **输出**
        ```
        Result of sub(): Banana $40 Apples $65 Oranges $55
        Result of sub()– only first two matches :
          Banana $40 Apples $65 Oranges Rs.55
        Result of subn()– substitute digits :
          ('Banana Rs.?? Apples Rs.?? Oranges Rs.??', 6)
        Result of subn()– substitute non-alphanumeric:
          ('Banana?Rs?40??Apples?Rs?65?Oranges?Rs?55', 9)
        Input string is unchanged :
          Banana Rs.40 Apples Rs.65 Oranges Rs.55
        ```

3. `search()` 函数在输入字符串中搜索模式。

    **语法**
    ```
    search(pattern, input_string)
    ```

    如果找到模式，它返回一个匹配对象，包含：
    - `span`：第一个匹配的索引范围。
    - `match`：第一个匹配的模式。



否则返回 `None`。

**示例**

```python
in_str = 'Banna Rs.40 Apples Rs.65 Oranges Rs.055 Total 160 '

print("'es' at end of the word: ", re.search(r'\w+es', in_str))

print("'Ba' at beginning of the string : ", re.search(r'^Ba', in_str))

res = re.search(r'(\d\d).+(\w{5}\s)', in_str)

print('Grouping patterns : ', res.groups())

print('Matched pattern :', res.group(0))

print('First group :', res.group(1), '\t Second Group :', res.group(2))
```

**输出**

```
'es' at end of the word:  <re.Match object; span=(16, 18), match='es'>
'Ba' at beginning of the string :  <re.Match object; span=(0, 2), match='Ba'>
Grouping patterns :  ('40', 'Total ')
Matched pattern : 40 Apples Rs.65 Oranges Rs.055 Total
First group : 40     Second Group : Total
```

**示例**

```python
features = "Is Python object oriented language? Does it require variable declarations?."

print("Match result : ", re.search(r'\s[a-zA-Z]+\?\s', features))

print("Word starting with lowercase vowel:", re.search(r'\s[aeiou][a-z]+', features))

print("'script' in the string : ", re.search("script", features))

res = re.search(r"^[A-Z].*\.$", features)

print("Does the string starts with uppercase and ends with dot : ", res != None)
```

**输出**

```
Match result :  <re.Match object; span=(25, 36), match=' language? '>
Word starting with small vowel: <re.Match object; span=(9, 16), match=' object'>
'script' in the string :  None
Does the string starts with uppercase and ends with dot :  True
```

4. (iv)

**`findall()`** 函数查找模式的所有出现。

**语法**

`findall(pattern, input_string)`

在 `input_string` 中查找所有 `pattern` 匹配项。如果找到模式，则返回模式所有出现的列表，否则返回 `None`。

**示例**

```python
in_str = 'Banna Rs.40 Apples Rs.65 Oranges Rs.055 Total 160 '

print(re.findall(r'\d+\s', in_str))

print(re.findall(r'Rs.\d?\s', in_str))

print(re.findall(r'Rs.\d*\s', in_str))

print(re.findall(r'Rs.\d+ | \d+', in_str))
```

**输出**

```
['40 ', '65 ', '055 ', '160']
[]
['Rs.40', 'Rs.65', 'Rs.055']
['Rs.40', 'Rs.65', 'Rs.055', '160']
```

**示例**

```python
result = "Arjun scored 90 marks in Python 85 marks in Maths"

print("Marks obtained:", re.findall(r'\d+ marks ', result))

print("Five letter words:", re.findall(r'\s[a-zA-Z]{5}\s', result))

print("2 to 6 letter Words starting with uppercase : ")

print(re.findall(r'\s[A-Z][a-z]{2,6}\s', result))
```

**输出**

```
Marks obtained: ['90 marks', '85 marks']
Five letter words : ['Arjun', 'marks', 'marks', 'Maths']
2 to 6 letter Words starting with uppercase :
['Arjun', 'Python', 'Maths']
```

## 11.3 案例研究：正则表达式

对一个包含奥运会信息的文本文件进行数据分析。

1. (i)

读取文件内容。

```python
fp = open('/content/sample_data/Olympics_new.txt', 'r')
text = fp.read()
```

2. (ii)

导入处理正则表达式的模块，并计算 `Olympic` 在文本中出现的次数。

```python
import re

olympic_count = re.findall(r'\s[oO]lympic[s]*\s', text)

print('No. of times Olympic or Olympics appeared : ', len(olympic_count))
```

**输出**

```
No. of times Olympic or Olympics appeared : 38
```

3. (iii)

将 'olympic' 或 'olympics' 替换为 'Olympic Games'。

**`subn()`** 函数返回一个元组，包含替换后的新文本和替换执行的次数。

```python
result = re.subn(r'\s[oO]lympic[s]*\s', 'Olympic Games', text)

print('Type of value returned : ', type(result))

print('No. of times substituted: ', result[1])
```

**输出**

```
Type of value returned :  <class 'tuple'>
No. of times substituted:  38
```

4. (iv)

查找至少三个字符且至少出现十次的单词数量。

```python
# 至少 3 个字符的单词
words = re.findall(r'\s[\w\d][\w\d][\w\d]+[\s.\n]', text)

print('No. of words with atleast 3 letters : ', len(words))

words_set = set(words)

print('No. of unique words with atleast 3 letters : ', len(words_set))
```




```python
print('words with more than 10 frequency :')

for word in words_set:
    freq = words.count(word)
    if freq > 10:
        print(' ', word, freq)
```

**输出**

```
No. of words with atleast 3 letters: 1019
No. of unique words with atleast 3 letters: 526
words with more than 10 frequency:
   The 21
   and 47
   Greek 11
   Games 15
   Olympic 21
   was 15
   the 124
   were 17
   that 13
   for 11
```

5.  (v)

    查找长度至少为两个字符的缩写词。

    ```python
    caps = re.findall(r'\b[A-Z][A-Z]+\b', text)
    print('Abbreviations: ', set(caps))
    ```

    **输出**

    ```
    Abbreviations: {' CE ', 'IOC', 'BCE'}
    ```

6.  (vi)

    统计段落数、句子数以及以感叹号结尾的句子数。

    ```python
    paras = re.findall(r'\w+\.\n', text)
    print('No. of paragraphs : ', len(paras))

    sentenses = re.findall(r'\w+\.', text)
    print('No. of sentenses : ', len(sentenses))

    exclam = re.findall(r'\w+!', text)
    print('No. of sentenses ending with ! mark : ', len(exclam))
    ```

    **输出**

    ```
    No. of paragraphs : 25
    No. of sentenses : 107
    No. of sentenses ending with ! mark : 1
    ```

7.  (vii)

    统计标点符号和冠词的数量。

    ```python
    punc = re.findall(r'[,.:;]', text)
    print('No. of punctuations : ', len(punc))

    articles = re.findall(r'\sa\s|\san\s|\sthe\s', text)
    print('No. of articles : ', len(articles))
    ```

    **输出**

    ```
    No. of punctuations : 268
    No. of articles : 255
    ```

8.  (viii)

    统计数值的数量并显示前五个。

    ```python
    numbers = re.findall(r'\s\d+\w+\s', text)
    print('No. of Numbers : ', len(numbers))
    print('First five numbers : ', numbers[:5])
    ```

    **输出**

    ```
    No. of Numbers : 34
    First five numbers : ['19th', '1970s', '1980s', '32', '1924']
    ```

9.  (ix)

    查找*投掷*类运动项目。

    ```python
    throws = re.findall(r'\w+\s[tT]hrow[s]*', text)
    print(throws)
    ```

    **输出**

    ```
    ['javelin throw', 'discus throw']
    ```

10.  (x)

    查找括号内文本的出现次数并显示前三个。

    ```python
    brackets = re.findall(r'\(([a-zA-Z0-9\s]+)\)', text)
    print('No. of times text enclosed in ( ) : ', len(brackets))
    print('First three: ', brackets[:3])
    ```

    **输出**

    ```
    No. of times text enclosed in ( ) : 13
    First three: ['(soccer)', '(210 yards)', '(from Greek pankration)']
    ```

**练习**

1.  1.

    从任意维基百科网页中选取一个段落。编写一个函数，返回：(a) 单词数，(b) 冠词（a, an, the）的数量。

2.  2.

    编写一个函数，将逗号、分号、句点和空格替换为冒号。

3.  3.

    编写一个函数，返回输入字符串中长度小于五个字符的单词组成的字符串。

4.  4.

    编写一个函数，返回输入字符串中两位数的列表。

5.  5.

    编写一个函数，查找输入字符串中以元音字母结尾的单词。

6.  6.

    编写一个函数，在输入字符串中将 1 替换为 True，将 0 替换为 False，并返回结果字符串。

7.  7.

    编写一个函数，返回输入字符串中特殊字符（$, %, ?, #, !）的数量。

8.  8.

    编写一个函数，在输入字符串中将每个单词的首字母大写，并返回结果字符串。

9.  9.

    从文件中读取文本。统计文本中数值的数量。

10.  10.

    从维基百科网页中获取文本，并统计唯一单词的数量。

**复习题**

1.  (1)

    以下代码的输出是什么？

    ```python
    in_str = 'Welcome to Python'
    print(re.subn('[aeiou]', '*', in_str))
    ```

    1.  (a)

        `('W*lc*m* t* Pyth*n', 5)`

    2.  (b)

        `'W*lc*m* t* Pyth*n'`

    3.  (c)

        `('W*lc*m* t* Pyth*n')`

    4.  (d)

        `5`

2.  (2)

    以下代码的输出是什么？

    ```python
    in_str = 'Is it ver 3.7?'
    print(re.sub(r'\W', '*', in_str))
    ```

    1.  (a)

        `('Is*it*ver*3*7*', 5)`

    2.  (b)

        `** ** *** *.*?`

    3.  (c)

        `Is*it*ver*3*7*`

    4.  (d)

        `('** ** *** *.*?', 9)`

3.  (3)

    以下代码的输出是什么？

    ```python
    in_str = 'Python is an interpreted language'
    print(re.split(r'\s', in_str, 2))
    ```

    1.  (a)

        `['Python', 'is', 'an', 'interpretted', 'language']`

    2.  (b)

        `['Python', 'is', 'an interpretted language']`

    3.  (c)

        `['Python', 'is an interpretted language']`

    4.  (d)

        产生错误

4.  (4)

    以下代码的输出是什么？

    ```python
    in_str = 'Python version 3.7'
    print(re.split('[0-5]', in_str))
    ```

    1.  (a)

        `['Python version', ' ']`

    2.  (b)

        `['Python version', '.']`

    3.  (c)

        `['Python version', '.', '']`

    4.  (d)

        `['Python version ', '.7']`

5.  (5)

    关于元字符，以下哪项是错误的？

    1.  (a)

        `"*"` 表示零次或多次出现

    2.  (b)

        `"?"` 表示零次或一次出现

    3.  (c)

        `"-"` 表示一次或多次出现

    4.  (d)

        `[   ]` 匹配给定范围内的任何字符

6.  (6)

    哪个符号用于匹配 `[   ]` 范围内指定字符以外的字符？




# 12. 数据可视化

A. Lakshmi Muddana 与 Sandhya Vinayakam

印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

A. Lakshmi Muddana（通讯作者）
邮箱：`kapoor@anebooks.com`

Sandhya Vinayakam
邮箱：`sunil@anebooks.com`

可视化以图表形式呈现数据，揭示了可能无法直接观察到的模式、趋势和相关性。数据可视化是数据分析中的重要步骤，它将复杂的数据关系可视化，有助于做出数据驱动的决策。

Python 提供了多种数据可视化包。常用的包包括：

- `matplotlib`
- `seaborn`
- `ggplot`
- `plotly`

`matplotlib` 和 `seaborn` 是广泛使用的可视化库，因为它们可以轻松快速地生成图表。

## 12.1 Matplotlib

`matplotlib` 是用于二维绘图和图表的可视化库。它由 John Hunter 于 2002 年引入。它提供了许多功能来生成精美的图表。`matplotlib` 的 `Pyplot` 模块为图表提供了接口。它提供了与 MATLAB 类似的底层库接口。它可以在 Python、IPython 和 Jupyter notebooks 中使用。

首先，使用以下命令安装该包：

```
pip install matplotlib
```

然后，在使用库函数之前导入该包。

```
import matplotlib.pyplot as plt
```

在上面的代码中，`plt` 是 `matplotlib.pyplot` 的快捷名称。

## 12.2 Seaborn

`seaborn` 是一个基于 `matplotlib` 开发的 Python 数据可视化库。它提供了高级接口来构建统计图表，并使用默认的 `matplotlib` 参数（如样式和调色板）使图表更具吸引力和信息量。它是一个面向数据集的库，与数据帧和 numPy 数组集成。

`matplotlib` 和 `seaborn` 都提供了许多用于基本图表的库函数，如散点图、折线图、条形图、箱线图等。选择哪种图表类型取决于数据类型、目标受众、上下文以及我们试图回答的问题。

首先，导入 `seaborn` 模块以开始使用其库函数：

```
import seaborn as sns
```

## 12.3 绘图通用函数

1.  图表**标题**

    `plt.title(label, loc='center', fontdict=None)`

    *label:* 实际的标题文本

    *loc:* 标签在图表中的对齐方式。值可以是 `center`（默认）、`left`、`right`。

    *fontdict:* 控制标签字体外观的字典，如颜色、大小、样式等。

2.  **x 轴**标签

    `plt.xlabel(label_text)`

3.  **y 轴**标签

    `plt.ylabel(label_text)`

4.  在图表中显示**网格线**

    `plt.grid()`

5.  显示图表

    `plt.show()`

6.  显示 x 轴和 y 轴的刻度位置和标签

    `plt.xticks(ticks=None, labels=None)`

    `plt.yticks(ticks=None, labels=None)`

    *ticks:* 刻度位置列表

    *labels:* 刻度位置处的标签列表

7.  设置 **x 轴**和 **y 轴**值的**范围**

    `plt.xlim(left_value, right_value)`

    `plt.ylim(bottom_value, top_value)`

8.  描述图表的元素。

    `plt.legend(loc=None)`

    *loc:* 图例放置的位置，如左上角、右上角、中心、左下角、右下角等。默认值为 `'best'`。

## 12.4 基本图表和绘图

以下是 `matplotlib` 和 `seaborn` 提供的常用基本图表和绘图。

1.  **散点图**展示了因变量和自变量之间的关系。它显示了两个变量之间的相关性，这种关系可能是正相关、负相关或完全不相关。它也有助于识别数据集中的异常值。在构建回归模型之前，使用此图来查看相关性。散点图为每个数据点显示一个点。

    1.  **使用 matplotlib 绘制散点图**

        `plt.scatter(x, y, size=None, color=None, marker=None, alpha=None)`

        | *x, y:* | x 轴和 y 轴的值数组 |
        | :--- | :--- |
        | | 两个数组的大小应相同 |
        | *color* 或 *c:* | 数据点的颜色。该参数可以指定为单个值（此时每个数据点采用相同颜色）或为每个数据点指定颜色的数组 |
        | | 颜色数组的大小应与 x 和 y 数组的大小相同 |
        | *marker:* | 指定每个数据点的形状 |
        | | 不同的标记有：点（默认）、圆圈（`o`）、星号（`*`）、加号（`+`）等 |
        | *size:* | 每个数据点的大小 |
        | | 参数值可以是单个值或大小数组 |
        | *alpha:* | 每个数据点的透明度 |
        | | 值范围从 0（透明）到 1（不透明）。 |

        **示例**

        ```python
        import pandas as pd

        # 将数据集加载到数据框 data 中
        data = pd.read_csv('/content/sample_data/Housing.csv')

        x = data['area']
        y = data['price']

        plt.scatter(x, y, c='green', marker='o', s=30)
        plt.title('Area vs Price of house', fontdict={'color': 'blue',
                   'size': 20, 'style': 'italic'})
        plt.xlabel('Area of the House')       # x 轴名称
        plt.ylabel('Price of the house')      # y 轴名称
        plt.show()        # 显示图表
        ```

        **输出**

        ![](img/547372_1_En_12_Figa_HTML.png)

        房屋价格与房屋面积的散点图。数据点在原点附近聚集，并随着房屋面积的增加而减少。

    2.  **使用 seaborn 绘制回归图**

        该图是散点图和拟合回归线的组合。



# 数据可视化图表绘制

### 1. 散点图与回归线

#### 1.1 使用 seaborn

`seaborn.regplot(x=None, y=None, data, scatter=True, fit_reg=True)`

| 参数 | 说明 |
| :--- | :--- |
| `data` | 数据框 |
| `x, y` | 数据框的列名 |
| `scatter` | 布尔值，指示是否绘制散点图。默认为 `True` |
| `fit_reg` | 布尔值，指示是否拟合回归线。默认为 `True` |

**示例**

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/Housing.csv')

sns.regplot(x='area', y='price', data=data)

plt.title('Area vs Price of house')

plt.show()
```

**输出**

![](img/547372_1_En_12_Figb_HTML.png)

房价与房屋面积的散点图。数据点簇靠近原点，并随着房屋面积的增加而减少。一条斜率为正的直线从 (2000, 0.3) 绘制到 (16000, 10)。数据点为近似值。

**注意：** 在上面的 seaborn 图中，即使没有指定 x 轴和 y 轴标签，它们也会被自动取为列名，即 `area` 和 `price`。

### 2. 折线图

折线图通过连接数据点来绘制线条。该图表示连续变量的值随时间变化的趋势、模式和波动。它有助于对给定数据之外的情况进行预测。

#### 2.1 使用 matplotlib

`plt.plot(x, y, color=None, linewidth=None, marker=None, linestyle=None, markersize=None, markerfacecolor=None, markeredgecolor=None)`

| 参数 | 说明 |
| :--- | :--- |
| `x, y` | x 轴和 y 轴的值数组 |
| `color` 或 `c` | 线条颜色 |
| `linestyle` 或 `ls` | 实线(`-`)、点线(`.`)、虚线(`--`)、点划线(`-.`) |
| `linewidth` 或 `lw` | 表示线条宽度的浮点值 |
| `marker` 或 `m` | 数据点标记，如圆圈(`o`)、叉号(`x`)、星号(`*`)、加号(`+`) |
| `markersize` 或 `ms` | 数据点的大小 |
| `markerfacecolor` | 标记的填充颜色 |
| `markeredgecolor` | 标记的边缘颜色 |

**示例**

```python
x = list(range(10))
y1 = [i * i for i in x]

plt.plot(x, y1, c='red', linewidth=5, linestyle='--', marker='*', markersize=20, markerfacecolor='green', markeredgecolor='orange')
plt.title('Squares of x')
plt.xlabel('X-axis')
plt.ylabel('Squares')
plt.grid()  # 显示 x, y 值的网格线
plt.show()
```

**输出**

![](img/547372_1_En_12_Figc_HTML.png)

平方值与 x 轴的散点-折线图。它绘制了一条从 (0, 0) 到 (4, 19)，并结束于 (9, 80) 的凹向上递增曲线。数据点以星号形式绘制在线上，位置分别为 (0, 0), (1, 1), (2, 5), (3, 10), (4, 19), (5, 25), (6, 35), (7, 50) 和 (8, 65)。数据点为近似值。

**可以在同一图表中显示多个折线图**

**示例**

```python
x = list(range(10))
y1 = [i * i for i in x]
y2 = [i**3 for i in x]

# 平方值的折线图
plt.plot(x, y1, label='Square', ls='dashed', marker='x')
# 立方值的第二条折线图
plt.plot(x, y2, label='Cube', marker='o')

plt.title('Multiple line graphs: X vs Square and Cube values')
plt.legend()  # 每条折线图的图例标签
plt.show()
```

**输出**

![](img/547372_1_En_12_Figd_HTML.png)

标题为“X 与平方和立方值”的多线图。它绘制了两条递增趋势。对于立方值，凹向上递增曲线从 (0, 0) 绘制到 (9, 700)；对于平方值，绘制的曲线从 (0, 0) 到 (9, 50) 呈轻微对角线递增。数值为估算值。

#### 2.2 使用 seaborn

`seaborn.lineplot(x, y, data)`

| 参数 | 说明 |
| :--- | :--- |
| `data` | 数据框 |
| `x, y` | 数据框的列名 |

**示例**

```python
import pandas as pd

x = list(range(10))
y1 = [i * i for i in x]
y2 = [i**3 for i in x]

df = pd.DataFrame({'X': x, 'Y1': y1, 'Y2': y2})

# 绘制折线图
sns.lineplot(x='X', y='Y1', data=df, linestyle='--', markersize=2, marker='*')
sns.lineplot(x='X', y='Y2', data=df, linewidth=5, marker='+')

plt.legend(['Squares', 'Cubes'])
plt.ylabel('Squares & Cubes of X')
plt.show()
```

**输出**

![](img/547372_1_En_12_Fige_HTML.png)

X 的平方和立方值与 x 的多线图。它绘制了两条递增曲线。对于立方值，凹向上递增曲线从 (0, 0) 绘制到 (9, 700)；对于平方值，带有数据点的绘制曲线从 (0, 0) 到 (9, 100) 呈轻微对角线递增。数值为估算值。

### 3. 直方图

直方图显示连续变量的值是如何分布的。数据被划分为连续的离散区间。每个区间称为一个 bin。bin 由一个条形表示，图表由一系列条形组成。每个区间内的值的数量决定了条形的高度。条形的宽度可以作为函数的参数指定。

#### 3.1 使用 matplotlib

`plt.hist(x, bins=None, edgecolor=None, orientation=None)`

| 参数 | 说明 |
| :--- | :--- |
| `x` | 连续变量的值数组 |
| `bins` | 在 `x.min()` 到 `x.max()` 范围内的 bin 数量 |
| `orientation` | 条形是垂直（默认）还是水平方向 |
| `edgecolor` | bin 边缘的颜色 |

**示例**

```python
import pandas as pd

titanic = pd.read_csv('/content/sample_data/Titanic_train.csv')
age = titanic['Age'].fillna(titanic['Age'].mean())

# 指定 bin 边缘
bin_edges = [0, 10, 20, 30, 40, 50, 60, 70, 80]

plt.hist(age, bins=bin_edges, color='orange', edgecolor='black', width=10)
plt.title('Distribution of passengers Age')
plt.xlabel('Passengers Age')
plt.ylabel('Count of values in each bin')
plt.xticks(bin_edges)  # X 轴值
plt.show()
```

**输出**

![](img/547372_1_En_12_Figf_HTML.png)

标题为“乘客年龄分布”的直方图，显示了每个 bin 中的值数量与乘客年龄的关系。它绘制了先增加后减少的条形。最高的条形在 (20, 400)，最低的在 (80, 0)。数据为近似值。

**注意：** 在上面的示例中，变量 `bin_edges` 表示区间范围，即第一个 bin 是 [0, 10)，其中 10 不包含在内，[10, 20)，[20, 30)，依此类推。但在最后一个 bin [70, 80] 中，最后一个值 80 也包含在内。

#### 3.2 使用 seaborn

`sns.histplot(x, bins, fill, binwidth, kde, alpha)`

以下是最常用的参数：

| 参数 | 说明 |
| :--- | :--- |
| `x` | 数值列表 |
| `bins` | 指定 bin 数量的整数，或指定 bin 边缘的值向量 |
| `fill` | 是否填充直方图的 bin |
| `binwidth` | bin 的宽度（整数） |
| `kde` | 设置为 `true` 时，以曲线形式显示分布 |
| `alpha` | 条形的透明度。值范围从 0 到 1。 |

**示例**

```python
import pandas as pd

titanic = pd.read_csv('/content/sample_data/Titanic.csv')
age = titanic['Age'].fillna(titanic['Age'].mean())

bin_edges = [0, 10, 20, 30, 40, 50, 60, 70, 80]

sns.histplot(x=age, bins=bin_edges, fill=True, color='orange', binwidth=8, kde=True, alpha=0.7)
plt.show()
```

**输出**

![](img/547372_1_En_12_Figg_HTML.png)

计数与年龄的直方图。最高的条形在 (30, 350)，最低的在 (80, 0)。条形上方绘制了一条类似尖峰的线。数据为近似值。

### 4. 饼图

饼图是一个圆形图表，表示给定整体中不同组成部分的比例。饼图的每个部分或切片称为一个楔形。每个楔形表示部分与整体的关系。每个组成部分的值以百分比指定，所有部分的总和为 100%。当数据中组件较少时，饼图是首选。它广泛用于商业应用中，以显示数据中每个项目的贡献。

#### 4.1 使用 matplotlib

`plt.pie(x, colors=None, explode=None, labels=None, autopct=None, shadow=False)`

| 参数 | 说明 |
| :--- | :--- |
| `x` | 值数组 |
| `colors` | 每个楔形的颜色列表 |
| `explode` | 表示楔形距离中心距离的值列表 |
| `labels` | 每个楔形的标签数组 |



| `autopct:` | 指示扇区比例的标签，以百分比形式显示 |

| `shadow:` | 布尔值，指示是否为饼图添加阴影 |

### 示例

```python
results = [10, 15, 18, 8, 5]

grades = ['O','A','B','C','F']

expl = [0, 0, 0, 0, 0.2]

cols = ['green','yellow', 'purple', 'orange', 'red' ]

plt.figure(figsize=(5,5))

plt.pie(results, autopct='%1.1f%%', explode=expl,
   colors=cols, shadow=True, labels=grades)

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figh_HTML.png)

一个饼图以百分比形式绘制以下数据：A 26.8%，B 32.1%，C 14.3%，F 8.9%，O 17.9%。

1.  (b)

    **Seaborn** 没有内置的饼图库函数。请使用 matplotlib 的 `pie()` 函数，并利用 seaborn 的调色板为扇区着色。

### 示例

```python
results = [10, 15, 18, 8, 5]

grades = ['O','A','B','C','F']

# To highlight the weg

expl = [0, 0, 0, 0, 0.2]

cols= sns.color_palette('bright')

plt.pie(results, autopct='%1.1f%%', explode=expl,
   colors=cols, labels=grades)

plt.title('Distribution of grades among 60 students
   of a class')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figi_HTML.png)

一个饼图以百分比形式绘制以下数据：A 26.8%，B 32.1%，C 14.3%，F 8.9%，O 17.9%。

1.  (v)

    **条形图** 表示分类变量与相应数值之间的关系。一个轴代表类别，另一个轴代表数值。每个类别由一个矩形条表示。条形的高度与相应的数值成比例。相同的图表也可用于比较同一类别中的两个或多个值。当数据包含较少类别时，此图表是首选且有效的。条形可以垂直或水平排列。

1.  (a)

    **使用 matplotlib**

`plt.bar(x, height, width, align, color, edgecolor, linewidth)`

`x:` x 轴的值或类别列表

`height:` 条形的高度，表示 y 轴的值

`width:` 条形的宽度

`align:` 条形相对于 x 坐标的对齐方式。默认为居中。

`color:` 条形面的颜色

`edgecolor:` 条形边缘的颜色

### 示例

```python
maths = [10, 15, 18, 8, 5]

grades = ['O','A','B','C','F']

plt.bar(x=grades, height=maths, linewidth=5,
   edgecolor='red')

plt.xlabel('Grades')

plt.ylabel('No. of students in each grade')

plt.title('Students Grades in Maths')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figj_HTML.png)

一个条形图，标题为“学生数学成绩”，展示了各年级学生人数与年级的关系，数据如下：O 级 10.0，A 级 15.0，B 级 17.5，C 级 7.5，F 级 5.0。数据为估算值。

**同一图表中的多个条形图。**

### 示例

```python
idx1 = list(range(len(grades)))

idx2 = [i+0.2 for i in idx1]

python = [15, 13, 19, 10,3]

maths = [10, 15, 18, 8, 5]

grades = ['O','A','B','C','F']

plt.bar(grades, maths, width=0.2, label='Maths')

plt.bar(idx2, python, width=0.2, label='Python')

plt.title('Students Grades in Maths & Python')

plt.xlabel('Grades')

plt.ylabel('Number of students in each grade')

plt.legend()

plt.xticks(grades)

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figk_HTML.png)

一个分组条形图，标题为“学生数学和 Python 成绩”，展示了各年级学生人数。B 级在两门科目中都是最高的。Python 在 B 级为 18.0，数学在 B 级为 17.5。数据为近似值。

1.  (b)

    **使用 seaborn**

`sns.barplot(x, y, data, palette)`

`x, y:` 沿 x 轴和 y 轴的值

`data:` 数据框

`palette:` 颜色变化

### 示例

```python
maths = [10, 15, 18, 8, 5]

grades = ['O','A','B','C','F']

g = sns.barplot(x = grades, y=maths, palette='pastel')

g.set_title('Students Grades in Maths')

g.set_ylabel('No. of Students')

g.set_xlabel('Grades')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figl_HTML.png)

一个条形图，标题为“学生数学成绩”，展示了各年级学生人数与年级的关系，数据如下：O 级 10.0，A 级 15.0，B 级 17.5，C 级 7.5，F 级 5.0。数据为估算值。

1.  (vi)

    **箱线图** 用于可视化基于五数概括（即最小值、第一四分位数、中位数、第三四分位数和最大值）的数据分布。它也称为须线图。它是一个矩形图，线条从底部延伸到顶部。图中的箱体从第一四分位数（Q1）延伸到第三四分位数（Q3），并有一条线表示第二四分位数（Q2）或中位数。它还显示异常值。

`plt.boxplot(data, notch=None, vert=None, patch_artist=None)`

`data:` 值列表。

`vert:` 是否垂直显示图表。

`notch:` 是否需要清晰指示中位数。

`patch_artist:` 是否填充四分位数区域。

### 示例

```python
import pandas as pd

titanic = pd.read_csv('/content/sample_data/Titanic_train.csv')

# Drop rows with null values

titanic = titanic.dropna()

plt.boxplot(titanic['Age'],vert=True, notch=True,
   patch_artist=True)

plt.xlabel('Age')

plt.ylabel('Frequency distribution of Age')

plt.title('Summary statistics of Age')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figm_HTML.png)

一个箱线图，标题为“年龄的频率分布”，展示了年龄与频率分布的关系。它绘制了一个箱体。最小值为 0，下四分位数为 25，中位数为 35，上四分位数为 45，最大值为 80。

**使用 seaborn**

`sns.boxplot(x, y, data)`

`data:` 数据框

`x:` 数据框中位于 x 轴的列

`y:` 数据框中位于 y 轴的列

### 示例

```python
import pandas as pd

titanic = pd.read_csv('/content/sample_data/Titanic.csv')

# Drop rows with null values

titanic = titanic.dropna()

sns.set(style='whitegrid')

g=sns.boxplot(x = 'Sex', y = 'Age', data=titanic)

g.set_title('Distribution of Age across Male and Female')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Fign_HTML.png)

一个箱线图，标题为“男性和女性的年龄分布”，展示了年龄与性别的关系。女性的最大年龄为 78，高于男性。数据为近似值。

1.  (vii)

    **seaborn 的热力图**

热力图是矩阵中值的二维图形表示。值根据其大小使用不同深浅的颜色表示。较深的色调表示较高的数据值。

`seaborn.heatmap(data, annot, fmt, cmap, cbar)`

| `data:` | 二维数据数组 |

| `annot:` | 布尔值。设置为 True 时，数据值会写入热力图的单元格中。默认值为 False |

| `fmt:` | 用于指定小数位数的字符串格式 |

| `cmap:` | 将数据值映射到颜色空间 |

| `cbar:` | 布尔值，指示是否在图中绘制颜色条。默认值为 True。 |

### 示例

```python
import pandas as pd

df = pd.read_csv('/content/sample_data/Housing.csv')

df_new = df[['area','price','stories']]

# correlation among the attributes

cr = df_new.corr()

sns.heatmap(data= cr, annot=True, fmt='0.3f', cmap='Blues')

plt.show()
```

##### 输出

![](img/547372_1_En_12_Figo_HTML.png)

一个 3x3 的混淆矩阵，比较了面积、价格和故事数量。颜色渐变的刻度范围从 0.2 到 1.0。对角线矩阵被深色阴影覆盖，显示为 1.000。其他元素被浅色阴影覆盖。

1.  (viii)

    **Facetgrid**

Facetgrid 将多个轴映射到网格单元中，以显示变量的分布以及多个变量之间的关系。它以数据框作为输入，并将分类列作为行和列参数传递给函数。数据根据分类值被分割成子集。网格中的每个图表都是数据子集的可视化。

`seaborn.facetgrid(data, row, col, hue)`

`data:` 数据框



*行，列：* 定义基于分类值的数据框子集。

*色调：* 不同类别用不同颜色绘制。

**示例**

```python
import pandas as pd

df = pd.read_csv('/content/sample_data/Titanic.csv')

gr = sns.FacetGrid(df, row='Pclass', col='Sex', hue='Sex')
gr.map(plt.hist, 'Age', bins=20)
```

**输出**

![](img/547372_1_En_12_Figp_HTML.png)

六个直方图比较了基于性别的年龄分布。每个图分别追踪了 P 等级为 1、2 和 3 的男性和女性年龄。在 P 等级 3 中，男性和女性的追踪值都高于其他等级。

## 12.5 子图

可以在一个画布上绘制多个图形，创建一个图形网格。每个图形称为一个子图。

`figure_object, axis_objects = plt.subplots(nrows, ncols, sharex, sharey)`

| *nrows, ncols:* | 表示网格中行数和列数的整数。默认值为 1 |
| :--- | :--- |
| *sharex, sharey:* | 控制子图之间 x 轴或 y 轴的共享方式 |
| | `True` 或 `'all'`：所有子图共享 x 轴/y 轴 |
| | `False`：每个子图的 x 轴/y 轴独立 |
| | `'row'`：沿子图行共享 x 轴/y 轴 |
| | `'col'`：沿子图列共享 x 轴/y 轴。 |

返回包含`figure_object`和`axis_objects`数组的元组。

我们可以使用以下方法设置每个子图的属性，如标题、xlabel、ylabel：

`set_title()`, `set_xlabel()`, `set_ylabel()`

使用以下方法为整个图形设置标题：

`figure_object.suptitle(text)`

图形中未使用的网格单元可以使用以下方法使其为空：

`axis_object.axis('off')`

**示例**

```python
results = [10, 15, 18, 8, 5]
grades = ['O','A','B','C','F']

fig, ax = plt.subplots(2,2, figsize=(8,8))
fig.suptitle("Demo of subplots")

# 绘制条形图
ax[0,0].bar(grades,results)
ax[0,0].set_title("this is bar chart")
ax[0,0].set_xlabel('Grades')
ax[0,0].set_ylabel('No. of Students')

x = list(range(10))
y1 = [ i *i for i in x]

# 绘制折线图
ax[1,1].plot(x, y1, color='red', lw = 2.0, ls = 'solid', marker = 'o',
   markersize = 10)
ax[1,1].set_title("X vs square of X")
ax[1,1].set_xlabel('X values')
ax[1,1].set_ylabel('Square of X')

# 隐藏索引为 0,1 的子图
ax[0,1].axis('off')

plt.show()
```

**输出**

![](img/547372_1_En_12_Figq_HTML.png)

三个图形。A. 一个条形图，比较学生数量与成绩，B 等级的值最高。B. 一个空图形。C. 一个折线图，显示 X 的平方与 X 值的关系，绘制了一条指数增长的线，线上有数据点。

## 12.6 案例研究：数据可视化

对包含 21 个属性和 2000 个实例的移动数据集执行数据可视化。属性包括连续和分类数据类型。使用**Matplotlib**和**Seaborn**模块的库函数来绘制图形。

1.  (i)

    将数据集加载到数据框中。

```python
import pandas as pd

df = pd.read_csv('/content/sample_data/mobile_data.csv')
print('Dataset shape : ',df.shape)
print('Columns : ',df.columns)
```

**输出**

```
Dataset shape : (2000, 21)
Columns : Index(['battery_power', 'blue', 'clock_speed', 'dual_sim', 'fc', 'four_g',
       'int_memory', 'm_dep', 'mobile_wt', 'n_cores', 'pc', 'px_height',
       'px_width', 'ram', 'sc_h', 'sc_w', 'talk_time', 'three_g',
       'touch_screen', 'wifi', 'price_range'],
      dtype='object')
```

1.  (ii)

    导入可视化库——*matplotlib*和*seaborn*。

```python
import matplotlib.pyplot as plt
import seaborn as sb
```

1.  (iii)

    使用*matplotlib.pyplot*的*scatter*图可视化*pixel_width*和*pixel_height*之间的相关性。

```python
plt.scatter(x=df['px_width'], y=df['px_height'])
plt.xlabel('Pixel Width')
plt.ylabel('Pixel Height')
plt.title('Pixel Width Vs Pixel Height')
plt.show()
```

**输出**

![](img/547372_1_En_12_Figr_HTML.png)

像素高度与像素宽度的散点图。它绘制了一个增长趋势，斜率下方有一簇数据点。

该图显示了`px_width`和`px_height`之间的正相关关系。

1.  (iv)

    使用*seaborn*的*countplot()*函数统计*n_cores*属性每个值的记录数。

```python
sb.countplot(df['n_cores'])
plt.title('Count of records for each value of n_cores')
plt.show()
```

**输出**

![](img/547372_1_En_12_Figs_HTML.png)

一个条形图，显示计数与核心数的关系，标题为“每个核心值的记录数”。最高的条形在(4, 250)，最低的在(6, 210)。数据为近似值。

1.  (v)

    让我们在*dual_sim*和*touch_screen*的不同值上绘制*battery_power*的直方图网格。

```python
fg = sb.FacetGrid(df, row='dual_sim', col='touch_screen' )
fg.map(sb.histplot, 'battery_power')
plt.show()
```

**输出**

![](img/547372_1_En_12_Figt_HTML.png)

四个直方图，显示计数与电池电量的关系。A. 双卡=0，触摸屏=0。B. 双卡=0，触摸屏=1。C. 双卡=1，触摸屏=0。D. 双卡=1，触摸屏=1。图 D 的条形比其他图高。

1.  (vi)

    让我们使用数据框的*corr()*函数检查*price_range*、*battery_power*、*n_cores*、*ram*属性之间的相关性。然后使用*seaborn*的*heatmap()*函数可视化相关性。

```python
cols= ['battery_power','n_cores','ram', 'price_range' ]
cm = df[cols].corr()
print(cm)
sb.heatmap(cm)
plt.show()
```

**输出**

|   | battery_power | n_cores | ram | price_range |
| :--- | :--- | :--- | :--- | :--- |
| battery_power | 1.000000 | ![$$-0.029727$$](img/547372_1_En_12_Chapter_TeX_IEq5.png) | ![$$-0.000653$$](img/547372_1_En_12_Chapter_TeX_IEq6.png) | 0.200723 |
| n_cores | ![$$-0.029727$$](img/547372_1_En_12_Chapter_TeX_IEq7.png) | 1.000000 | 0.004868 | 0.004399 |
| ram | ![$$-0.000653$$](img/547372_1_En_12_Chapter_TeX_IEq8.png) | 0.004868 | 1.000000 | 0.917046 |
| price_range | 0.200723 | 0.004399 | 0.917046 | 1.000000 |

![](img/547372_1_En_12_Figu_HTML.png)

一个 4x4 的混淆矩阵比较了电池电量、核心数、RAM 和价格范围。颜色渐变刻度从 0.0 到 1.0。对角线矩阵为浅色阴影。其他元素为深色渐变阴影。

可视化显示了*ram*和*price_range*之间的高度正相关。

1.  (vii)

    使用*matplotlib*的*饼图*可视化*n_cores*每个值的实例比例。

```python
cores= df['n_cores'].value_counts()
lab = cores.index
plt.pie(cores.values, autopct='%1.1f%%',labels=lab)
plt.title('Number of Cores')
plt.show()
```

**输出**

![](img/547372_1_En_12_Figv_HTML.png)

一个饼图以百分比形式绘制核心数量。7, 13.0%。4, 13.7%。6, 11.5%。1, 12.1%。5, 12.3%。3, 12.3%。2, 12.3%。8, 12.8%。

1.  (viii)

    使用*seaborn*的*boxplot()*绘制*four_g*和*price_range*属性的数据分布摘要。

```python
sb.boxplot(x= 'four_g', y='price_range', data=df)
plt.show()
```

**输出**

![](img/547372_1_En_12_Figw_HTML.png)

一个箱线图，显示价格范围与四 G 的关系。它绘制了两个条形。条形 1 的最高值为 3.0，高于另一个。数据为近似值。

**练习**

1.  1.

    取一个公共数据集，识别因变量和自变量，并通过适当的参数绘制一个有吸引力的散点图。

2.  2.

    获取前五个国家的 COVID-19 总确诊病例和死亡病例数据。绘制饼图（一个用于确诊病例，一个用于死亡病例），并突出显示病例最多的国家。给出适当的标题和楔形中的百分比。

3.  3.

    取一个同时包含分类和连续变量的公共数据集。绘制一个 facetgrid 图。

4.  4.



# 13. Python 用于机器学习

A. Lakshmi Muddana 和 Sandhya Vinayakam

印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

A. Lakshmi Muddana（通讯作者）
邮箱：kapoor@anebooks.com

Sandhya Vinayakam
邮箱：sunil@anebooks.com

## 引言

机器学习是人工智能的一个子领域，能够为现实世界的问题提供智能解决方案。它是一种数据驱动的技术，使计算机能够通过少量编程从数据中学习。通过在数据上训练的过程，发现隐藏的模式并提取有用信息，从而构建一个数学模型。然后，该模型可用于对新数据进行预测。

机器学习解决方案被用于各个领域以解决复杂问题。常见的应用包括自动驾驶汽车、智能家居解决方案、精准农业、个性化治疗、机器翻译、语音识别、产品推荐、邮件过滤等。

机器学习方法大致可分为：

- **监督学习**使用包含示例输入和期望输出的标记数据。学习过程构建一个模型，以找到输入与输出之间的关系。

- **无监督学习**在没有任何监督的情况下学习。它使用仅包含输入而没有输出变量的未标记数据。它用于发现数据中的结构、模式和分组。

- **半监督学习**是监督学习和无监督学习方法的结合。现实世界中的大部分数据是未标记的。标记数据成本高昂，因为它需要人类专业知识且耗时。半监督学习通过使用部分标记的数据来解决监督学习的挑战。最初，模型在可用的标记数据上进行训练，然后迭代地将其应用于未标记数据。

- **强化学习**是一种基于反馈的学习系统。学习代理与动态环境交互，通过试错来采取行动并学习。代理因正确的行动而获得奖励，因错误的行动而受到惩罚。代理努力最大化奖励以完成任务。常见的应用包括自动驾驶汽车、聊天机器人、游戏、机器人技术等。

机器学习过程涉及以下关键步骤：

1.  数据加载。
2.  数据预处理和准备。
3.  训练模型。
4.  衡量模型性能。如果性能低于预期水平，则使用不同的超参数值重复训练。
5.  对新数据进行预测。

`sklearn` 是一个用于机器学习的开源 Python 库。它为监督和无监督算法、集成方法、预处理、交叉验证、超参数调优等提供了多个库函数。它还包含内置数据集，帮助初学者理解学习算法并构建基本模型。`sklearn` 的重点在于模型构建，而非数据加载、数据操作和数据可视化。对于这些任务，有更合适的工具可用，如 `pandas`、`numpy` 和 `matplotlib`。`sklearn` 与 `numpy` 数组（用于向量化）、`pandas`（用于数据操作）和 `matplotlib`（用于可视化）集成良好。

## 13.1 数据加载

(i) 加载内置数据集：`sklearn` 包提供了一些干净的数据集用于构建模型。

- `load_bostan`：包含波士顿房屋的不同特征和价格信息。用于回归问题。
- `load_breast_cancer`：二元分类数据集，用于预测肿瘤是良性还是恶性。
- `load_wine`：多类分类数据集，用于根据葡萄酒的不同参数对葡萄酒进行分类。
- `load_iris`：多变量花卉数据集，用于多类分类。
- `load_diabetes`：包含糖尿病患者信息，用于预测患者的疾病进展。用于回归任务。
- `load_digits`：多类分类图像数据集，用于对手写数字进行分类。

这些数据集在 `sklearn.datasets` 模块中可用。

**示例：**

加载数据集

```python
dataset = load_boston()
```

---

取一个公共数据集，并使用子图在同一画布上绘制箱线图、折线图、饼图和条形图。为每个图表提供适当的标题和标签。

5.  取前十大国家的 COVID-19 确诊和死亡病例数据。在同一图表中绘制确诊和死亡病例的条形图。使用适当的参数使图表更具吸引力。

### 复习题

1.  在给定的图中，`legend` 的默认位置是？
    (a) 左上角
    (b) 右上角
    (c) 中心
    (d) 最佳位置

2.  使用 matplotlib 生成散点图的内置函数是
    (a) `regplot()`
    (b) `reg()`
    (c) `scatter()`
    (d) `scatterplot()`

3.  `hist()` 函数的 ———– 参数表示给定数据 x 的条形数量。
    (a) `bins()`
    (b) `x.min()`
    (c) `x.max()`
    (d) `bars()`

4.  箱线图中的中间水平线代表 —————。
    (a) 第一四分位数
    (b) 第二四分位数（中位数）
    (c) 第三四分位数
    (d) 平均值

5.  `heatmap()` 的 ————— 属性表示要写入每个单元格的数据值。
    (a) `cmap`
    (b) `annot`
    (c) `cbar`
    (d) `fmt`

6.  以下哪种图表表示因变量和自变量之间的关系？
    (a) 条形图
    (b) 散点图
    (c) 折线图
    (d) 多线图

7.  饼图中的 `is explode` 参数是什么意思？
    (a) 不同组成部分的比例
    (b) 扇形的颜色
    (c) 扇形距离中心的距离
    (d) 扇形的大小

8.  以下哪种图表用于可视化数据随时间的变化？
    (a) 折线图
    (b) 饼图
    (c) 直方图
    (d) 箱线图

9.  关于 Seaborn 内置函数，以下哪项是错误的？
    (a) Seaborn 有内置的 `pie chart()`
    (b) Seaborn 有 `lineplot()`
    (c) Seaborn 是建立在 Matplotlib 之上的
    (d) Seaborn 有 `histplot()`

10. seaborn 中的 `histplot()` 内置函数有一个参数 `kde`，它接受 —————– 值以将分布显示为曲线。
    (a) 整数
    (b) 浮点数
    (c) 布尔值
    (d) 字符串

© 作者 2024 A. L. Muddana, S. Vinayakam Python 用于数据科学 [`doi.org/10.1007/978-3-031-52473-8_13`](https://doi.org/10.1007/978-3-031-52473-8_13)



返回一个包含以下对象的字典：

`data`—特征矩阵，以 NumPy 数组形式呈现。

`target`—目标变量，以 NumPy 数组形式呈现。

`feature_names`—特征列的名称。

`target_names`—目标标签。

`DESCR`—数据集的简要描述。

**示例**

```python
from sklearn.datasets import load_wine

data = load_wine()

print('Objects of data : ', data.keys())

x = data.data

print('Feature data : first row ![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq11.png)n', x[:1])

print('Feature names:![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq12.png)n',data.feature_names)

y = data.target

print('First four target values :![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq13.png)n', y[:4])

print('Target Names: ', data.target_names)

#print('Dataset description', data.DESCR)
```

**输出**

```
Objects of data: dict_keys(['data', 'target', 'frame',
   'target_names', 'DESCR', 'feature_names'])

Feature data : first row
   [[1.423e+01 1.710e+00 2.430e+00 1.560e+01 1.270e+02
      2.800e+00 3.060e+00 2.800e-01 2.290e+00 5.640e+00
      1.040e+00 3.920e+00 1.065e+03]]

Feature names :
   ['alcohol', 'malic_acid', 'ash', 'alcalinity_of_ash', 'magnesium',
      'total_phenols', 'flavanoids', 'nonflavanoid_phenols',
      'proanthocyanins', 'color_intensity', 'hue',
      'od280/od315_of_diluted_wines', 'proline']

First four target values:
   [0 0 0 0]

Target Names: ['class_0' 'class_1' 'class_2']
```

## 13.2 数据准备与预处理

现实世界的数据来自多种来源。它通常包含噪声、缺失值和异常值。此外，数据可能不是机器学习算法可以直接使用的格式。因此，在将数据输入学习算法之前，必须进行处理，这称为预处理。数据预处理包括以下过程：

1.  a.

    通过识别和处理缺失值、删除重复值和极端值来进行数据清洗。

2.  b.

    对数据进行归一化，将数值转换到相似的尺度。

3.  c.

    将数据转换为适合学习算法的格式。

预处理是机器学习中的关键步骤，因为干净且格式化的数据可以提高模型性能，从而获得更准确的数据解释和预测。

### 13.2.1 数据清洗

数据清洗步骤包括识别和处理缺失值、删除重复值和异常值。

1.  A.

    **识别缺失值**

    缺失值通过 NaN、Null?或单元格为空来标识。大多数学习算法（如 SVM 和 LDA）如果数据集包含缺失值会产生错误。而像 KNN、决策树这样的算法即使在某些值缺失的情况下也可以应用。考虑以下包含缺失值的.csv 文件。

    ![](img/547372_1_En_13_Figa_HTML.png)

    一个表格有四列，标题分别为 R number、Name、Marks 和 Pass，对应的数据有六行。第 3 行第 3 列有一个问号，第 5 行和第 6 行第 4 列有 N A 值。

    Pandas 将缺失值（也称为空值）表示为`NaN`。当数据加载到数据框中时，它可以自动检测空白、NA，并将其替换为`NaN`。

    **示例**

    ```python
    import pandas as pd

    df = pd.read_csv("/content/sample_data/Marks sample.csv")

    print(df)
    ```

    **输出**

    ![](img/547372_1_En_13_Figb_HTML.png)

    一个表格有四列，标题分别为 R number、Name、Marks 和 Pass，对应的数据有六行。高亮显示的 N A N 代表未检测到的值。第 4 行第 2 列、第 5 行第 3 列以及第 1 行和第 4 行第 4 列有 N A N 值。

    但像`na`、`?`、`n/a`、`n.a`这样的特殊符号无法自动检测。在将文件加载到数据框时，可以将这些值放入一个列表，并传递给`read_csv()`函数的`na_values`参数。这些值会被 pandas 替换为`NaN`。

    **示例**

    ```python
    data_frame = pd.read_csv("/content/sample_data/Marks
       sample.csv", na_values = ['?','na'])

    print(df)
    ```

    **输出**

    ![](img/547372_1_En_13_Figc_HTML.png)

    一个表格有四列，标题分别为 R number、Name、Marks 和 Pass，对应的数据有六行。第 2 行第 3 列和第 5 行第 4 列有高亮显示的 N a N 值。

    现在`?`、`na`也被替换为`NaN`。

    Pandas 提供以下函数来识别缺失值：

    1.  (i)

        `data_frame.isnull()`

        返回一个布尔值数据框，`NaN`值对应`True`，否则为`False`。

    2.  (ii)

        `data_frame.notnull()`

        返回一个布尔值数据框，非`NaN`值对应`True`，否则为`False`。

    3.  (iii)

        `data_frame.info()`

        返回关于数据框的信息，包括每列的非空值数量。

2.  B.

    **处理缺失值**

    缺失值可以按如下方式处理：

    - 忽略缺失值：但有些算法无法处理包含缺失值的数据。

    - 删除包含缺失值的行/列。

    - 用一些有意义的数据填充缺失值。

    缺失的程度影响所使用的策略。

    1.  (i)

        **删除缺失观测值**

        删除数据框中包含缺失值的行或列。当一行或一列中有许多值缺失时，此策略是合适的。但不建议这样做，因为它会减少数据集大小，并可能导致丢失重要信息。

        Pandas 提供`dropna()`库函数来删除包含缺失值的行/列。

        **语法**

        `data_frame.dropna(axis, how, thresh, inplace)`

        | *axis:* | 0 表示行，1 表示列。 |
        | *how:* | 字符串，具有以下值 |
        | | `any` - 如果一个或多个值缺失，则删除行/列。 |
        | | `all` - 当所有值都缺失时删除行/列。 |
        | *thresh:* | 指定删除行/列所需的空值比例的阈值。 |
        | *inplace:* | 更改反映在同一数据框中。 |

    2.  (ii)

        **插补或填充缺失值**

        根据数据集中的可用数据计算缺失值。可以通过以下方式推断合理的值：

        - 用该领域中有意义的常量值替换缺失值。

        - 用任何其他随机选择的记录中的值替换。



## 13.2.2 数据转换

数据应转换为适合学习算法的形式。以下是数据转换技术：

### (i) 降维

**降维**是一种预处理步骤，用于减少特征矩阵的维度。它将数据表示压缩到更小的体积，同时仍保持相似的分析质量。

Sklearn 提供了 PCA 算法来执行降维。

```python
from sklearn.decomposition import PCA
```

**语法**

```python
PCA(n_components)
```

`n_components`：要保留的主成分数量。

### (ii) 特征缩放

**特征缩放：** 现实世界的数据集包含不同范围和单位的特征值。因此，特征矩阵必须进行缩放，以将特征值调整到相似的范围。

Sklearn 提供了以下用于特征缩放的库函数。

- `MinMaxScaler`：通过缩放到指定范围来转换每个特征。
- `StandardScaler`：通过将均值调整为零、方差调整为 1 来转换每个特征。

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler
```

**语法**

```python
MinMaxScaler(feature_range, copy)
```

| 参数 | 描述 |
| :--- | :--- |
| `feature_range` | 指定最小值和最大值的元组。默认为 `(0,1)`。 |
| `copy` | 布尔值，如果为 `False`，则避免创建副本并进行原地缩放。 |

**语法**

```python
StandardScaler(with_mean, with_std)
```

| 参数 | 描述 |
| :--- | :--- |
| `with_mean` | 布尔值，如果为 `True`，则在缩放前对数据进行中心化。 |
| `with_std` | 布尔值，如果为 `True`，则将数据缩放至单位方差。 |
| `copy` | 布尔值，如果为 `False`，则避免创建副本并进行原地缩放。 |

### (iii) 编码分类数据

**编码分类数据：** 机器学习算法要求数值型数据。分类特征在训练模型前必须转换为数值。

转换分类变量的常用技术包括：

- 在 pandas 数据帧上使用 `map()` 函数。

**语法**

```python
data_frame[col] = data_frame[col].map(dict_value_mapping)
```

**示例**

```python
df['sex'] = df['sex'].map({'male': 1, 'female': 2})
```

- `LabelEncoder`：使用 0 到 `n_classes-1` 之间的数值编码目标标签。它应用于目标变量，而非特征。

```python
from sklearn.preprocessing import LabelEncoder
```

**语法**

```python
LabelEncoder()
```

- `get_dummies()` 将分类变量转换为虚拟变量或指示变量。为每个分类值创建一个新列。新列的名称是原列名加上分类值。

**语法**

```python
pandas.get_dummies(data, prefix, prefix_sep, columns, sparse, dtype)
```

| 参数 | 描述 |
| :--- | :--- |
| `data` | 要转换的数据。 |
| `prefix` | 字符串，附加到列名前。默认为 `None`。 |
| `prefix_sep` | 字符串，前缀与列名之间的分隔符。默认为下划线。 |
| `columns` | 要转换的数据帧列。 |
| `sparse` | 布尔值，如果为 `True`，则虚拟编码列由 `SparseArray` 支持，否则由 `Numpy Array` 支持。 |
| `dtype` | 新列的数据类型。只允许单一数据类型。默认为 `numpy.uint8`。 |

返回一个虚拟编码后的数据帧。



*独热编码*——将分类变量转换为二进制向量。它为分类变量的每个唯一值创建一个新列。如果该值存在则为 1，否则为 0。如果唯一值很多，编码将导致数据集具有大量列，从而形成高维数据集。

```python
from sklearn.preprocessing import OneHotEncoding
```

**语法**

`OneHotEncoding`(`n_values`, `dtype`, `sparse`, `categorical_features`)

| *n_values:* | 每个特征的值数量。 |
| :--- | :--- |
| | `auto` - 值范围由数据决定。 |
| | `int` - 所有特征的最大值。 |
| | `array` - 每个特征的最大值。 |
| *dtype:* | 输出的期望数据类型。默认为 `numpy.float`。 |
| *sparse:* | 布尔值，如果设置为 `True` 则返回稀疏矩阵 |
| | 否则，返回 `numpy` 数组 |
| *categorical_features:* | 哪些特征被视为分类特征？ |
| | `all` (默认) - 所有特征都被视为分类特征。 |
| | 分类特征索引的数组。 |
| | `mask` - 包含布尔值的 `n_features` 数组。 |

**示例：** 在数据框上应用编码方法。

**创建数据框**

```python
import pandas as pd

data={'Rno':[1,2,3,4,5],
   'Gender':['Male','Female','Female','Male','Female'],
   'Grade':['A','B','A','C','A']}

df = pd.DataFrame(data)
print(df)
```

**输出**

| | Rno | Gender | Grade |
| :--- | :--- | :--- | :--- |
| 0 | 1 | Male | A |
| 1 | 2 | Female | B |
| 2 | 3 | Female | A |
| 3 | 4 | Male | C |
| 4 | 5 | Female | A |

**在 'Grade' 列上应用标签编码器。**

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()
df['Grade'] = le.fit_transform(df['Grade'])
print(df)
```

**输出**

| | Rno | Gender | Grade |
| :--- | :--- | :--- | :--- |
| 0 | 1 | Male | 0 |
| 1 | 2 | Female | 1 |
| 2 | 3 | Female | 0 |
| 3 | 4 | Male | 2 |
| 4 | 5 | Female | 0 |

**在分类列上应用 `get_dummies()` 方法。**

```python
df_dum = pd.get_dummies(df,
      columns=['Gender','Grade'])
print(df_dum)
```

**输出**

| | Rno | Gender_Female | Gender_Male | Grade_A | Grade_B | Grade_C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 2 | 1 | 0 | 0 | 1 | 0 |
| 2 | 3 | 1 | 0 | 1 | 0 | 0 |
| 3 | 4 | 0 | 1 | 0 | 0 | 1 |
| 4 | 5 | 1 | 0 | 1 | 0 | 0 |

**在分类列上应用独热编码器。**

```python
import numpy as np
from sklearn.preprocessing import OneHotEncoder

cols= ['Gender','Grade']
names = np.append(df['Gender'].unique(),
   df['Grade'].unique())
ohe = OneHotEncoder(sparse=False)
ohe_df=pd.DataFrame(ohe.fit_transform(df[cols]),
   dtype=int, columns=vals )
new_df = df.join(ohe_df)
new_df.drop(cols, axis=1, inplace=True)
print(new_df)
```

**输出**

| | Rno | Male | Female | A | B | C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 2 | 1 | 0 | 0 | 1 | 0 |
| 2 | 3 | 1 | 0 | 1 | 0 | 0 |
| 3 | 4 | 0 | 1 | 0 | 0 | 1 |
| 4 | 5 | 1 | 0 | 1 | 0 | 0 |

### 13.2.3 数据集划分

在训练模型之前，数据集被划分为训练集和测试集。训练数据集用于训练模型，测试数据集用于评估模型的性能。典型的划分比例是 70:30 和 80:20。这是一个可以调整的超参数。

Sklearn 提供了以下用于数据集划分的库函数。

```python
from sklearn.model_selection import train_test_split
```

**语法**

`train_test_split`(`x`, `y`, `test_size`, `random_state`)

| *x, y:* | 特征矩阵和目标向量。 |
| :--- | :--- |
| *test_size:* | 测试集大小的比例。 |
| *random_state:* | 整数，随机生成器的种子值，以确保划分在多次运行中保持一致。 |

该函数返回四个子集：

`x` 的训练子集和测试子集。

`y` 的训练子集和测试子集。

## 13.3 案例研究：泰坦尼克号数据集的预处理

泰坦尼克号数据集包含有关乘坐 RMS 泰坦尼克号的乘客的信息，该船在与冰山相撞后沉没，导致许多人死亡。该数据集最适合用于演示许多预处理方法。

**加载数据集**

```python
import pandas as pd

titanic = pd.read_csv('/content/sample_data/titanic.csv')
print('Shape of Dataset :',titanic.shape)
print('Columns :\n',titanic.columns)
```

**输出**

Shape of Dataset : (1310, 14)
Columns: Index(['pclass', 'survived', 'name', 'sex', 'age', 'sibsp',
   'parch', 'ticket','fare', 'cabin', 'embarked', 'boat', 'body',
   'home.dest'],dtype='object')

**识别和处理缺失值**

(i) 识别缺失值

```python
print('Null values :\n',titanic.isnull().sum())
```

**输出**

Null values:
pclass         1
survived       1
name           1
sex            1
age          264
sibsp          1
parch          1
ticket         1
fare           2
cabin       1015
embarked       3
boat         824
body        1189
home.dest    565
dtype: int64

(ii) 查找所有值都为空的行。

```python
print('Indices of rows with all null values:',
   titanic[titanic.isnull().all(axis=1)].index)
```

**输出**

Indices of rows with all null values: Int64Index([1309],
   dtype='int64')

**注意：** 第 1309 行所有值都为空。

(iii) 删除所有值都为空的行。

```python
titanic.dropna(axis=0, how='all', inplace=True)
print('Shape after deleting row with all null values: ',titanic.shape)
```

**输出**

Shape after deleting row with all null values: (1309, 14)

(iv) 由于有些列有很多空值，删除那些空值超过 30%的列。

```python
# 删除非空值少于 70%的列
titanic.dropna(axis=1,thresh = int(len(titanic)*0.7),
         inplace=True)
print('Dataset shape : ', titanic.shape)
print('Columns :\n',titanic.columns)
```

**输出**

Dataset shape : (1309, 10)
Columns:
   Index(['pclass', 'survived', 'name', 'sex', 'age', 'sibsp',
      'parch', 'ticket','fare', 'embarked'], dtype='object')

列 `boat`、`body`、`home.dest`、`cabin` 被删除，因为它们有超过 30%的空值。现在让我们显示所有列的空值。

```python
print('Null values after deleting some rows and columns :\n',
         titanic.isnull().sum())
```

**输出**

Null values after deleting some rows and columns:
pclass      0
survived    0
name        0
sex         0
age       263
sibsp       0
parch       0
ticket      0
fare        1
embarked    2
dtype: int64

(v) *填充空值*

年龄和票价列是连续数据类型。让我们用相应列的平均值填充空值。

```python
titanic['age'].fillna(value=titanic['age'].mean(), inplace=True)
titanic['fare'].fillna(value=titanic['fare'].mean(), inplace=True)
print('Null values:\n',titanic.isnull().sum() )
```

**输出**

Null values:
pclass      0
survived    0
name        0
sex         0
age         0
sibsp       0
parch       0
ticket      0
fare        0
embarked    2
dtype: int64




| age | 0 |

| sibsp | 0 |

| parch | 0 |

| ticket | 0 |

| fare | 0 |

| embarked | 2 |

dtype: int64

`Embarked` 列是分类数据类型。让我们看看它的分类值。

```python
print('Unique values of embarked_column:',
      titanic['embarked'].unique())
```

**输出**

```
Unique values of embarked_column : ['S' 'C' nan 'Q']
```

让我们用其最频繁的值（众数）来填充空值。

```python
titanic['embarked'].fillna(value=titanic['embarked'].mode().iloc[0], inplace=True)
print('Total Null values in the dataset:\n',
      titanic.isnull().sum().sum())
```

**输出**

```
Total Null values in the dataset: 0
```

**数据转换：** 编码分类特征

让我们首先找出最多有 5 个唯一值的分类列。

```python
cat_cols = []
for col in titanic.columns:
    num_vals = len(titanic[col].unique())
    if num_vals <= 5:
        cat_cols.append(col)
print('Categorical columns :', cat_cols)
```

**输出**

```
Categorical columns : ['pclass', 'survived', 'sex', 'embarked']
```

让我们找出每个分类列的唯一值。

```python
print('sex column values :', titanic['sex'].unique())
print('embarked column values :', titanic['embarked'].unique())
```

**输出**

```
sex column values : ['female' 'male']
embarked column values : ['S' 'C' 'Q']
```

这是一个字符串类型的名义特征。应用 pandas 的 `get_dummies` 方法进行数据转换。

```python
sex_embarked__dum = pd.get_dummies(titanic[['sex','embarked']])
print('Dummy columns:\n', sex_embarked__dum.head())
```

**输出**

```
Dummy columns:
|    | sex_female | sex_male | embarked_C | embarked_Q | embarked_S |
|----|------------|----------|------------|------------|------------|
| 0  | 1          | 0        | 0          | 0          | 1          |
| 1  | 0          | 1        | 0          | 0          | 1          |
| 2  | 1          | 0        | 0          | 0          | 1          |
| 3  | 0          | 1        | 0          | 0          | 1          |
| 4  | 1          | 0        | 0          | 0          | 1          |
```

现在为 `sex` 和 `embarked` 创建了哑变量列，让我们将这些哑变量列添加到泰坦尼克号数据框中，并删除 `sex` 和 `embarked` 列。

```python
titanic = pd.concat([titanic, sex_embarked__dum], axis=1)
titanic = titanic.drop(['embarked','sex'], axis=1)
print('Columns :\n', titanic.columns)
```

**输出**

```
Columns :
Index(['pclass', 'survived', 'name', 'age', 'sibsp', 'parch', 'ticket',
       'fare', 'sex_female', 'sex_male', 'embarked_C', 'embarked_Q',
       'embarked_S'], dtype='object')
```

让我们处理另外两个分类列 `pclass` 和 `survived`，并应用 `OneHotEncoder`。

```python
print(titanic['survived'].unique())
print(titanic['pclass'].unique())
```

**输出**

```
[1. 0.]
[1. 2. 3.]
```

```python
from sklearn.preprocessing import OneHotEncoder
cat_cols = ['pclass','survived']
ohe = OneHotEncoder(sparse=False)
oh_cols = ohe.fit_transform(titanic[cat_cols])
print(oh_cols)
```

**输出**

```
array([[1., 0., 0., 0., 1.],
       [1., 0., 0., 0., 1.],
       [1., 0., 0., 1., 0.],
       ...,
       [0., 0., 1., 1., 0.],
       [0., 0., 1., 1., 0.],
       [0., 0., 1., 1., 0.]])
```

## 13.4 监督学习

### 13.4.1 回归

回归是一种机器学习技术，用于寻找因变量与一个或多个自变量之间的关系。因变量被称为目标，是连续数据类型。它通常用 `y` 表示。自变量被称为特征。特征值表示为一个矩阵，称为特征矩阵。它通常用 `X` 表示。

回归被用作预测模型，根据特征矩阵预测目标变量的值。它解释了目标与特征之间的相关性。

典型的回归应用包括预测房价、股票价值、电子商务中的客户趋势、预测产品销售额等。

回归模型是 `X` 和 `y` 之间的函数。

$$y = f ( X )$$

$$y = w_0 + w_1 x_1 + w_2 x_2 + \cdots +w_N x_N$$

其中 $x_1, x_2,\ldots ,x_N$ 是 *N* 个特征或自变量。$w_1, w_2\ldots ,$ 和 $w_N$ 是拟合回归函数时特征的系数或权重。$w_0$ 是截距项。

构建回归模型涉及以下步骤：

1.  (i) 在训练数据集上训练模型。此步骤确定回归函数的系数。
2.  (ii) 使用测试数据集评估模型性能。

#### 13.4.1.1 模型评估指标

以下评估指标通常用于线性回归。

-   $R²$—相关系数的平方。它是因变量（`y`）的方差中可以被自变量（`X`）解释的比例。该值介于 0 和 1 之间。
    -   0 表示 `y` 不能被 `X` 解释。
    -   1 表示 `y` 可以被 `X` 完美解释。
    -   较高的值表示模型拟合得更好。

-   *MSE（均方误差）*—它是误差平方的平均值。误差是 `y` 的实际值与预测值之间的差值。它衡量预测值与目标变量真实值之间的距离。该值越低，拟合越好。零值表示完美拟合。
    -   此指标的挑战是：(i) 由于误差被平方，此值可能非常大。(ii) 高误差值会被进一步放大。(iii) 该值与数据不在同一尺度上。(iv) 它对异常值敏感。(v) 很难根据此值解释模型是否表现良好。

-   *MSLE（均方对数误差）*是均方误差的一种变体。它是对数变换后的预测值与对数变换后的真实值之间的均方误差。在应用对数之前，它将实际值和预测值加 1，以避免对零值取对数。如果预测值或真实值为负数，则不能使用此指标。

-   *MAE（平均绝对误差）*—`y` 的实际值与预测值之间绝对差值的平均值。该值越接近 0，模型越好。零值表示完美拟合。

`sklearn` 提供了 `LinearRegression()` 库函数来构建回归模型。此函数在 `linear_model` 模块中可用。

```python
from sklearn.linear_model import LinearRegression
```

**语法**

```
LinearRegression(fit_intercept, normalize, copy_X, n_jobs, positive)
```

常用参数如下：

| *fit_intercept:* | 布尔值，是否计算函数的截距值。如果设置为 `False`，则计算中不使用截距。默认为 `True`。 |
| :--- | :--- |
| *normalize:* | 布尔值，如果为 `true`，则在训练前通过减去均值并除以 L2 范数来对特征矩阵 `X` 进行归一化。当 `fit_intercept` 设置为 `false` 时，此参数被忽略。 |




| `copy_X:` | 布尔值，若为真，则复制 X；否则，覆盖 X。 |
| --- | --- |
|   | 默认值为真。 |
| `n_jobs:` | 整数，计算中使用的作业数。 |
| `positive:` | 布尔值，当设置为真时，强制系数为正。默认值为假。 |

### 13.4.1.2 案例研究

基于住房数据集的回归模型，用于根据房屋特征预测其价格。

加载数据集

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/kc_house_data.csv')

print('Dataset Shape : ', data.shape)
print('Columns : \n', data.columns)
```

**输出**

```
Dataset Shape : (21613, 21)
Columns : Index(['id', 'date', 'price', 'bedrooms', 'bathrooms',
   'sqft_living', 'sqft_lot', 'floors', 'waterfront', 'view',
   'condition', 'grade', 'sqft_above', 'sqft_basement',
   'yr_built', 'yr_renovated', 'zipcode', 'lat', 'long',
   'sqft_living15', 'sqft_lot15'], dtype='object')
```

数据预处理

(i) 由于`id`特征无关紧要，使用`drop()`函数将其移除。

```python
data.drop('id', axis=1, inplace=True)
print('Number of Columns after removing id column:\n', len(data.columns))
```

**输出**

```
Number of Columns after removing id column: 20
```

(ii) 使用`info()`方法识别数据框中的空值。

```python
data.info()
```

**输出**

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 21613 entries, 0 to 21612
Data columns (total 20 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   date              21613 non-null  object 
 1   price             21613 non-null  float64
 2   bedrooms          21613 non-null  int64  
 3   bathrooms         21613 non-null  float64
 4   sqft_living       21613 non-null  int64  
 5   sqft_lot          21613 non-null  int64  
 6   floors            21613 non-null  float64
 7   waterfront        21613 non-null  int64  
 8   view              21613 non-null  int64  
 9   condition         21613 non-null  int64  
 10  grade             21613 non-null  int64  
 11  sqft_above        21611 non-null  float64
 12  sqft_basement     21613 non-null  int64  
 13  yr_built          21613 non-null  int64  
 14  yr_renovated      21613 non-null  int64  
 15  zipcode           21613 non-null  int64  
 16  lat               21613 non-null  float64
 17  long              21613 non-null  float64
 18  sqft_living15     21613 non-null  int64  
 19  sqft_lot15        21613 non-null  int64  
dtypes: float64(6), int64(13), object(1)
memory usage: 3.3+ MB
```

(iii) `sqft_above`特征中有两个空值。使用`dropna()`函数删除包含空值的行。

```python
data.dropna(axis=0, inplace=True)
print('Dataset dimensions after dropping null values: ', data.shape)
```

**输出**

```
Dataset dimensions after dropping null values: (21611, 20)
```

(iv) 数据可视化：使用`matplotlib.pyplot`的`scatter()`函数绘制`sqft_living`和`price`之间的散点图。

```python
import matplotlib.pyplot as plt

plt.xlabel('Squarefoot Living')
plt.ylabel('Price of the House')
plt.title('Sqft_living vs Price')
plt.scatter(data['sqft_living'], data['price'])
plt.show()
```

**输出**

![一张散点图比较了房屋价格与居住面积。它绘制了呈增长趋势的数据，房屋最高价格 8000000 出现在 12000 平方英尺居住面积处。数据为近似值。](img/547372_1_En_13_Figd_HTML.png)

(v) 让我们移除异常值。

```python
# get the indices of the outliers
idx = data[data['sqft_living'] > 10000].index
print('Indices of outliers : ', idx)
data = data.drop(idx)
print('Dataset dimensions after removing outliers: ', data.shape)
```

**输出**

```
Indices of outliers : Int64Index([3914, 7252, 12777], dtype='int64')
Dataset dimensions after removing outliers: (21608, 20)
```

(vi) 移除异常值后可视化数据。

![一张散点图比较了房屋价格与居住面积。它绘制了呈增长趋势的数据，房屋最高价格 7000000 出现在 10000 平方英尺居住面积处。数据为近似值。](img/547372_1_En_13_Fige_HTML.png)

(vii) 通过确定相关矩阵并选择相关性大于 0.4 的特征来找出贡献特征。同时，从特征集中移除`price`，因为它是目标变量。

```python
temp = data.corr()['price']
features = temp[temp > 0.4].index
features = features.drop('price')
print(features)
```

**输出**

```
Index(['bathrooms', 'sqft_living', 'grade', 'sqft_above', 'sqft_living15'], dtype='object')
```

(viii) 准备特征矩阵`x`和目标向量`y`。

```python
x = data[features]
y = data['price']
```

(ix) 查找特征值的范围。

```python
print('Min and Max values of features:\n')
for feat in features:
    print(feat, ': ', min(x[feat]), ' ', max(x[feat]))
```

**输出**

```
Min and Max values of features:
bathrooms :  0.0   7.75
sqft_living :  290   9890
grade :  1   13
sqft_above :  290.0   8860.0
sqft_living15 :  399   6210
```

(x) 由于特征范围不同，对数据进行归一化。

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
x_scaled = scaler.fit_transform(x)
# now x_scaled is a numpy array
print('After Normalization :\n', x_scaled[:4])
```

**输出**

```
After Normalization :
[[0.12903226  0.09270833  0.5         0.10385064  0.16193426]
 [0.29032258  0.2375      0.5         0.21936989  0.22216486]
 [0.12903226  0.05        0.4         0.16666667  0.05600933]
 [0.38709677  0.17395833  0.5         0.08868145  0.16537601]]
```

将数据集拆分为训练集和测试集。

```python
from sklearn.model_selection import train_test_split

x_train, x_test, y_train, y_test = train_test_split(x_scaled, y,
                                                    test_size=0.3, random_state=40)
print('Dimensions of Train and Test sets : ', x_train.shape,
      x_test.shape, y_train.shape, y_test.shape)
```

**输出**

```
Dimensions of Train and Test sets : (15125, 5) (6483, 5) (15125,) (6483,)
```

构建回归模型

```python
from sklearn.linear_model import LinearRegression

lr = LinearRegression()
lr.fit(x_train, y_train)
y_preds = lr.predict(x_test)
```

评估模型

```python
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error, mean_squared_log_error

print('R2 : ', r2_score(y_test, y_preds))
print('MAE : ', mean_absolute_error(y_test, y_preds))
print('MSE : ', mean_squared_error(y_test, y_preds))
```

**输出**

```
R2: 0.547363994385045
MAE: 163352.7986832477
MSE: 68809985836.71199
```

未应用`mean_squared_log_error`，因为预测值为负数，如下所示。

```python
print(y_preds[y_preds < 0])
```

**输出**

```
[-113573.68269179  -81638.31689536   -248.67633989
 -179101.70244725  -36561.40819972   -6628.10284697
  -6703.89769234 -215772.83445319  -11539.90843627
  -14269.87426284 -116717.06425597  -97674.12542794]
```

显示模型参数：截距和特征系数。

```python
print('Intercept : ', lr.intercept_)
print('Coefficients : ', lr.coef_)
```

**输出**

```
Intercept: -488880.066750332
Coefficients: [-238201.92580502  2114513.48240623
```



### 13.4.2 分类

分类是一种监督学习技术，它将数据点归入不同的类别或分类中。数据集包含特征和目标变量。目标变量属于分类数据类型。分类模型确定将数据点分隔到不同类别的决策边界。然后，该模型用于预测给定新数据点的类别标签。

以下是分类的用例：

- 将电子邮件分类为垃圾邮件和非垃圾邮件。
- 将新闻文章归类为教育、政治、商业、体育等类别。
- 将图像分类为不同类别的对象。
- 情感分类，其中评论被分为正面、负面和中性。
- 语音识别等。

根据类别数量，分类任务被归类为

1.  (i) *二元分类*将数据点分为两类。
2.  (ii) *多类分类：*类别数量超过两个。
3.  (iii) *多标签分类：*一个给定的数据点可以被分配到多个类别。

#### 13.4.2.1 评估指标

分类模型常用的性能指标有

- *准确率分数：*这显示了正确预测数占总预测数的比例。
- *混淆矩阵/误差矩阵：*一个 N x N 的二维矩阵，其中 N 是类别数量。它表示分类模型的性能，比较实际标签和预测标签。列代表实际标签，行代表预测标签。对角线值代表正确分类的数据点数量，其他值是误分类。
- *分类报告：*使用真正例（TP）、真负例（TN）、假正例（FP）和假负例（FN）的数量来衡量预测模型的质量。

分类报告基于 TP、TN、FP 和 FN 值，显示每个类别的精确率、召回率和 F1 分数。

| *精确率：* | 真正例与预测的总正例之比。 |
| *召回率：* | 真正例与总正样本数之比。 |
| *F1 分数：* | 精确率和召回率被组合成一个单一指标，即它们的调和平均值。提高精确率值会导致召回率值降低。F1 分数的高值表示精确率和召回率的值相似。 |

这些性能指标在`sklearn`的`metrics`模块中可用。

```python
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
```

#### 13.4.2.2 分类算法

广泛使用的分类算法有

1.  1. *逻辑回归*是一种基本的分类方法，类似于线性回归，但应用于分类任务。它使用 logit 函数输出一个二元值。当特征和目标之间的关系不太复杂时，它工作良好。

    ```python
    from sklearn.linear_model import LogisticRegression
    ```

    **语法**

    ```python
    LogisticRegression(solver, fit_intercept, C, tol, penalty, multi_class, max_iter, random_state)
    ```

    | *solver：* | 字符串，用于优化代价函数的算法。不同的求解器有`liblinear`、`lbfgs`、`newton_cg`、`sag`和`saga`。`liblinear`——对小型数据集快速。使用一对多方法解决多类问题。`lbfgs`——用于多类问题并处理 L2 惩罚。对大型数据集不快。`newton_cg`——对大型数据集较慢，因为它计算二阶导数。它是小型数据集的好选择。它也处理 L1 惩罚。`sag` - 适用于大型数据集。`saga` - `sag`的扩展，允许 L1 正则化。它比`sag`工作更快，适用于大型数据集。 |
    | *fit_intercept：* | 布尔值，指示是否在决策函数中添加常数。 |
    | *C：* | 浮点数，它是正则化强度的倒数。默认值为 1.0。值越小，正则化越强。常用值为[0.001, 0.01, 0.1, 1, 10, 100, 1000]。 |
    | *tol：* | 浮点数，表示停止标准的容差。 |
    | *penalty：* | 字符串，指定正则化的类型。值为`l1`、`l2`（默认）、`elasticnet`和`None`。 |
    | *multi_class：* | 字符串，用于处理多类。值为`ovr`、`multinomial`、`auto`。 |
    | *max_iter：* | 整数，求解器在模型拟合期间使用的最大迭代次数。 |
    | *random_state：* | 整数，它是用于在数据洗牌时使用的伪随机数生成器的种子。 |

2.  2. *决策树*是一种树结构，其中内部节点代表特征，边代表决策规则，叶节点代表结果或标签。树结构在训练过程中构建。为了预测新数据点的类别，从根节点解析树，直到给出类别标签的叶节点。决策树可用于分类和回归问题，但更倾向于用于分类。它可以接受数值和分类数据类型的特征。

    该模型易于理解和解释。它需要最少的数据清理，无需缩放数据。但模型训练耗时，且更高深度的树会使问题更复杂，可能导致过拟合。

    ```python
    from sklearn.tree import DecisionTreeClassifier
    ```

    **语法**

    ```python
    DecisionTreeClassifier(criterion, max_depth, splitter, min_samples_split, min_samples_leaf, max_features, max_leaf_nodes, random_state)
    ```

    常用参数有

    | *criterion：* | 衡量节点分裂的质量。值为`gini`、`entropy`和`log_loss`。默认为`gini`。 |
    | *max_depth：* | 整数，树的最大深度。 |
    | *splitter：* | 字符串，用于在每个节点分裂。值为`best`、`random`。 |
    | *min_samples_split：* | 整数，指示每次分裂所需的最小样本数。默认为 2。 |
    | *min_samples_leaf：* | 整数，每个叶节点所需的最小样本数。默认为 1。 |
    | *max_features：* | 浮点数，考虑用于最佳分裂的特征数量。值为`int`、`auto`、`sqrt`和`log2`。默认为`None`。 |
    | *max_leaf_nodes：* | 树将以最佳优先方式增长到最大叶节点数。 |

    `random_state`参数与`LogisticRegression()`函数中的含义相同。



### K-近邻算法 (KNN)

*K-近邻算法 (KNN)* 是一种基于距离的算法，它根据新数据点的 K 个最近邻的多数类别对其进行分类。它使用欧几里得距离来确定邻居。这是一种基于实例的学习算法，不需要训练阶段。它可用于回归和分类问题。

该算法简单，易于理解和实现。由于使用了欧几里得距离，因此需要数据缩放。随着数据集的增长，算法速度会变慢，不适合高维数据集。此外，由于需要使用整个数据集进行预测，因此需要大量内存。

```python
from sklearn.neighbors import KNeighborsClassifier
```

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_13_Chapter_TeX_IEq86.png)

`KneighborsClassifier`(*n_neighbors, algorithm, metric, p, n*)

常用参数如下：

| *n_neighbors* | 整数，KNN 中的 k 值，即邻居的数量。 |
| --- | --- |
| | 默认值为 5。 |
| *algorithm* | 用于计算最近邻的算法。可选值为 ball_tree、 |
| | kd_tree、brute 和 auto。'auto'将根据传递给 |
| | fit 方法的数据自动选择最合适的算法。 |
| *metric* | 用于计算数据点之间距离的度量。 |
| | 可选值为 cosine、Euclidean、Manhattan 等。 |
| | 默认值为'minkowski'。 |
| *p* | 用于 Minkowski 度量的整数值。默认值为 2， |
| | 即欧几里得距离。 |
| *n* | 用于在多处理器上并行化处理的整数。 |

### 支持向量机 (SVM)

*支持向量机 (SVM)：* 一种流行的机器学习算法，可用于分类和回归，但主要用于分类任务。该模型在 n 维空间中确定一个超平面，用于分隔不同的类别。最接近超平面的数据点称为支持向量。该算法旨在最大化超平面与支持向量之间的间隔，从而清晰地对数据点进行分类。

SVM 使用核技巧对非线性可分的数据点进行分类。核函数通过将低维输入空间转换为高维空间，将非线性问题转化为线性问题。常用的核函数有*线性核、多项式核、径向基函数核*。

```python
from sklearn.svm import SVC
```

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_13_Chapter_TeX_IEq87.png)

`SVC`(*C, kernel, degree, gamma, tolerance, verbose,max_iter*)

| *C:* | 浮点数，正则化强度的倒数。较小的值指定更强的正则化。默认值为 1.0。 |
| --- | --- |
| *kernel:* | 字符串，可选值为 linear、poly、rbf、sigmoid。默认值为 rbf。 |
| *degree:* | 整数，多项式核函数的度数。其他核函数会忽略此参数。默认值为 3。 |
| *gamma:* | rbf、poly 和 sigmoid 核的核系数。可选值为 scale、auto 或浮点数。默认值为 scale。 |
| *tolerance:* | 浮点数，停止求解器迭代的阈值。默认值为 1e-3。 |
| *verbose:* | 布尔值，启用训练期间的输出。 |
| *max_iter:* | 整数，求解器迭代次数的限制。默认值为![$$-1$$](img/547372_1_En_13_Chapter_TeX_IEq88.png)，表示无限制。 |

### 朴素贝叶斯

*朴素贝叶斯* 是一种基于贝叶斯定理的概率分类器。一种简单有效的算法，可快速构建模型。它可用于连续和离散数据。特别适用于大型数据集，如文本数据。朴素贝叶斯基于所有特征相互独立且对结果贡献相等的假设。但现实世界中的特征是相互依赖的，这一假设阻碍了模型性能。

```python
from sklearn.naive_bayes import GaussianNB
```

#### 13.4.2.3 案例研究

在玻璃数据集上应用不同的分类算法，该数据集基于氧化物含量定义了六个类别。

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq89.png)

**加载数据集**

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/glass.csv')

print('Shape of Dataset: ',data.shape)

print('Columns : ![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq90.png)n', data.columns)
```

**输出**

```
Shape of Dataset: (214, 10)

Columns :

   Index(['RI', 'Na', 'Mg', 'Al', 'Si', 'K', 'Ca', 'Ba', 'Fe', 'Type'],

            dtype='object')
```

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq91.png)

**数据预处理**

(i)

检查空值

```python
print('Total number of null values : ',

      data.isnull().sum().sum())
```

**输出**

```
Total number of null values : 0
```

(ii)

将数据集划分为特征矩阵和目标向量

```python
x = data.drop('Type',axis=1)

y = data['Type']

print(x.shape, y.shape)
```

**输出**

```
(214, 9) (214,)
```

(iii)

显示特征矩阵的前五行以检查值的范围。

```python
from tabulate import tabulate

print(tabulate(x.head(), headers = 'keys', tablefmt = 'psql') )
```

**输出**

```
|    |   RI |   Na |   Mg |   Al |   Si |    K |   Ca |   Ba |   Fe |
|----|------|------|------|------|------|------|------|------|------|
|  0 | 1.52101 | 13.64 | 4.49 | 1.1 | 71.78 | 0.06 | 8.75 | 0 | 0 |
|  1 | 1.51761 | 13.89 | 3.6 | 1.36 | 72.73 | 0.48 | 7.83 | 0 | 0 |
|  2 | 1.51618 | 13.53 | 3.55 | 1.54 | 72.99 | 0.39 | 7.78 | 0 | 0 |
|  3 | 1.51766 | 13.21 | 3.69 | 1.29 | 72.61 | 0.57 | 8.22 | 0 | 0 |
|  4 | 1.51742 | 13.27 | 3.62 | 1.24 | 73.08 | 0.55 | 8.07 | 0 | 0 |
```

(iv)

*归一化：* 由于特征矩阵的值处于不同范围，因此需要进行归一化。

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()

x_scaled = scaler.fit_transform(x)
```

(v)

*划分数据集* 为训练集和测试集。

```python
from sklearn.model_selection import train_test_split

xtrain, xtest, ytrain, ytest = train_test_split(x_scaled, y,

         test_size=0.2, random_state=40)

print(xtrain.shape, xtest.shape, ytrain.shape, ytest.shape)
```

**输出**

```
(171, 9) (43, 9) (171,) (43,)
```

使用不同的分类算法构建模型。

1.  **构建逻辑回归模型** 并使用混淆矩阵评估其性能。

    ```python
    from sklearn.linear_model import LogisticRegression

    from sklearn.metrics import confusion_matrix

    lr = LogisticRegression(random_state=2, solver='saga')

    lr.fit(xtrain, ytrain)

    lr_ypred = lr.predict(xtest)

    print('Counts of each lebel in ytest: ![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq92.png)n',ytest.value_counts())

    print('![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq93.png)n Confusion Matrix :![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq94.png)n',

             confusion_matrix(ytest,lr_ypred))
    ```

    **输出**

    ```
    Counts of each lebel in ytest:

    2      17

    1      13

    7       4

    3       4

    5       3

    6       2

    Name: Type, dtype: int64

    Confusion Matrix:

       [[10  3  0  0  0  0]

         [10  7  0  0  0  0]

         [ 2  2  0  0  0  0]

         [ 0  3  0  0  0  0]

         [ 0  2  0  0  0  0]

         [ 0  1  0  0  0  3]]
    ```

    在 13 个标签为 1 的样本中，只有 10 个被正确预测，其余被预测为类别 2。

    在 17 个类别 2 的样本中，7 个被正确预测，其余 10 个被预测为类别 1。

    类别 3、5、6 的数据点均未被正确预测。

    在类别 7 的 4 个数据点中，只有 3 个被正确预测，另一个被预测为类别 2。

2.  **K-近邻模型：** 针对不同 K 值的 KNN 模型及其准确率如下表所示。

    ```python
    from sklearn.neighbors import KneighborsClassifier

    from sklearn.metrics import accuracy_score

    acc=[]

    for n in range(3,10,2):

          knn = KNeighborsClassifier(n_neighbors=n)
    ```



### 13.5 模型选择

*模型参数*是在模型训练过程中从数据中学习到的权重。这些参数将特征变量映射到目标变量。在训练过程开始之前，参数会被初始化为 0 或一些随机值。随着训练的进行，这些值会通过梯度下降、Adam、RMSProp 等优化算法进行更新。训练过程结束时，更新后的参数值构成了模型。这些值被用于进行预测。

模型参数的例子包括线性回归函数的系数、分类中构成超平面的值、聚类中的聚类中心等。

*超参数*是用于控制训练过程的值。这些值在训练开始前设定。它们独立于模型，并且在训练过程中不会改变。超参数值的选择会影响由训练过程确定的模型参数。选择最佳值对于构建良好的模型非常重要。

超参数的例子包括正则化参数、模型训练中的优化算法、学习率、核函数等。

### 13.5.1 超参数调优

选择最佳超参数值的过程称为超参数调优。超参数调优可以通过两种方式进行：

1.  *手动调优：* 将超参数值设置为一些推荐值，然后通过试错法在一系列值中搜索。这个过程繁琐且耗时。当超参数很多时，这种方法不切实际。要获取模型使用的默认值。

    ```
    model_name.get_params()
    ```

2.  *自动调优：* 它使用算法来搜索最优值。Sklearn 提供了以下算法用于自动调优。

    1.  **网格搜索：** 为超参数创建一个离散值的网格。模型在每个可能的值组合上进行训练和评估。模型表现最佳的值就是最佳超参数值。这种方法是对超参数空间的穷举采样。由于模型在所有可能的值组合上进行训练，它需要更多的计算能力并且耗时。

        这种方法的局限性是：(i) 搜索仅限于超参数网格中指定的值。但是，其他超参数组合可能会进一步提高性能。(ii) 执行穷举搜索非常耗时。

        ```
        from sklearn.model_selection import GridSearchCV
        ```

        ```
        GridSearchCV(estimator, param_grid, scoring, cv, n_jobs, refit, return_train_score, verbose)
        ```

        | *estimator:* | 确定超参数的估计器对象。 |
        | --- | --- |
        | *param_grid:* | 超参数名称及其值的字典。 |
        | *scoring:* | 模型评估中使用的评估指标。 |
        | *cv:* | 交叉验证中使用的折数。默认为 5。 |
        | *n_jobs:* | 创建用于执行任务的进程数。默认为 None。 |
        | *refit:* | 布尔值，是否在整个数据集上使用最佳超参数值重新拟合估计器。 |
        | *return_train_score:* | 返回不同超参数设置的训练分数。这有助于确定过拟合或欠拟合。 |
        | *verbose:* | 在训练过程中提供详细输出。 |

        要获取最佳超参数值和相应的准确率，请在网格搜索对象上应用 fit 方法，并按如下方式从结果中访问这些值。

        ```
        results = gs.fit(x_train, y_train)
        results.best_params_
        results.best_score_
        ```

    2.  **随机搜索**从网格空间中随机抽取组合来训练和评估模型。这个过程会重复指定的迭代次数。也可以为每个超参数指定统计分布，从中随机采样值。



由于这不是穷举搜索，因此无法保证获得最佳结果，但在实践中非常有效。与网格搜索相比，计算时间显著减少。当超参数数量较多时，这种方法是合适的。

```python
from sklearn.model_selection import RandomizedSearchCV
```

**语法**

`RandomizedSearchCV(estimator, n_iter, param_grid, scoring, cv, refit, return_train_score, verbose)`

`n_iter`：整数，采样的参数设置数量。默认为 10。

其他参数如`estimator`、`param_grid`、`scoring`、`cv`、`refit`、`return_train_score`和`verbose`与`GridSearch()`函数中的相同。

### 13.5.2 案例研究

在**皮马印第安人糖尿病**数据集上应用超参数调优技术。该数据集包含患者的诊断测量值以及患者是否患有糖尿病的结果。在调优后，使用最佳超参数值构建预测模型。

- 加载数据集

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/pima_indian_diabetis.csv')

print('Dataset shape :', data.shape)
print('Columns :\n', data.columns)
```

**输出**

```
Dataset shape : (768, 9)
Columns: Index(['Pregnancies', 'Glucose', 'BloodPressure',
   'SkinThickness', 'Insulin', 'BMI', 'DiabetesPedigreeFunction',
   'Age', 'Outcome'], dtype='object')
```

- 识别数据集中空值的总数

```python
print('Total number of null values: ', data.isnull().sum().sum())
```

**输出**

```
Total number of null values: 0
```

- 准备特征矩阵和目标向量。

```python
x = data.drop('Outcome', axis=1)
y = data['Outcome']

print('Shape of x :', x.shape, ' Shape of y :', y.shape)
```

**输出**

```
Shape of x : (768, 8)
Shape of y : (768,)
```

- 统计每个标签的观测数量

```python
import numpy as np

print('Count of Labels :\n', y.value_counts())
```

**输出**

```
Count of Labels :
0      500
1      268
Name: Outcome, dtype: int64
```

- 归一化特征矩阵

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
x_scaled = scaler.fit_transform(x)
```

- 将数据集划分为训练集和测试集

```python
from sklearn.model_selection import train_test_split

xtrain, xtest, ytrain, ytest = train_test_split(x_scaled, y, test_size=0.2, random_state=1)
print(xtrain.shape, xtest.shape, ytrain.shape, ytest.shape)
```

**输出**

```
(614, 8) (154, 8) (614,) (154,)
```

超参数调优

(i) 支持向量机的网格搜索

```python
hyper_param_grid = {'kernel': ['rbf', 'linear', 'poly'], 'degree': [3, 4, 5], 'C': [0.1, 1, 10, 100], 'gamma': [0.1, 0.01, 0.001]}

from sklearn.svm import SVC

%%time
from sklearn.model_selection import GridSearchCV

grid = GridSearchCV(estimator=SVC(), param_grid=hyper_param_grid, verbose=1)
print("Grid Search : \n")
grid.fit(xtrain, ytrain)
print('Best hyperparameter values:\n', grid.best_params_)
print('Best Score : ', grid.best_score_ * 100)
```

**输出**

```
Grid Search :
Fitting 5 folds for each of 108 candidates, totaling 540 fits
Best hyperparameter values:
      {'C': 10, 'degree': 3, 'gamma': 0.1, 'kernel': 'rbf'}
Best Score : 77.52499000399841
CPU times: user 6.09 s, sys: 6.3 ms, total: 6.1 s
Wall time: 6.1 s
```

(ii) 随机网格搜索

```python
%%time
from sklearn.model_selection import RandomizedSearchCV

grid = RandomizedSearchCV(estimator=SVC(), param_distributions=hyper_param_grid, n_iter=5, verbose=1)
print("Randomized Search : \n")
grid.fit(xtrain, ytrain)
print('Best Hyperparameter values:\n', grid.best_params_)
print('Best Score : ', grid.best_score_ * 100)
```

**输出**

```
Randomized Search :
Fitting 5 folds for each of 5 candidates, totaling 25 fits
Best Hyperparameter values:
   {'kernel': 'poly', 'gamma': 0.1, 'degree': 3, 'C': 100}
Best Score : 77.35972277755565
CPU times: user 363 ms, sys: 1.98 ms, total: 365 ms
Wall time: 366 ms
```

随机网格搜索仅使用 5 种超参数设置（而网格搜索使用了 108 种），就达到了与网格搜索几乎相同的分数。

## 13.6 集成方法

集成是将多个模型的预测结果结合起来的过程。每个模型被称为基础模型，它是一个弱学习器。这些弱学习器被组合起来形成一个更强的学习器。这种技术有助于提高模型性能，并克服偏差和方差问题。集成可用于回归和分类任务。

### 13.6.1 基本集成技术

1.  (i) *最大投票法：* 对于给定的数据点，每个模型的预测被视为一票。最终预测是获得多数票的类别。这适用于分类任务。

    **示例：** 取一个数据点 P

    模型-1 预测为 A 类

    模型-2 预测为 B 类

    模型-3 预测为 A 类

    数据点 P 的最终预测是 A 类。

2.  (ii) *平均法：* 对于给定的数据点 P，最终预测是所有模型预测的平均值。

    `Final_prediction = (model1_prediction + model2_prediction + ... + modelN_prediction) / N`

3.  (iii) *加权平均法：* 每个模型的预测被赋予一个权重。预测能力更强的模型被赋予更高的权重。所有模型的权重之和为 1。最终预测是所有模型的加权平均值。

    `Final_prediction = (prediction_1 * w1 + prediction_2 * w2 + ... + prediction_N * wN) / N`

    平均法和加权平均法用于回归任务。

### 13.6.2 高级集成技术

除了基本方法外，还有高级集成方法。广泛使用的高级集成方法包括 Bagging、Boosting 和 Stacking。

1.  1. *Bagging：* 使用有放回的自助采样法对训练数据进行子集采样。然后，使用相同的基础模型独立且并行地训练每个子集，形成弱学习器。这些弱学习器的预测结果随后被结合起来形成最终预测。对于回归任务，取所有单个模型的平均值作为最终预测；对于分类任务，则采用多数投票法。

    当弱学习器表现出高方差和低偏差时，可以使用 Bagging 方法。决策树通常被用作基础模型算法。随着子样本数量的增加，Bagging 过程需要更多时间。



# 集成学习算法

## 随机森林

*随机森林*是一种使用决策树作为基础模型的袋装法。通过对实例和特征进行采样形成子样本，然后对每个子样本应用决策树算法。各个决策树的预测结果被组合起来形成最终预测。随机森林可用于分类和回归任务。

## 提升

提升的目标是将弱学习器转化为强学习器。通过纠正前一个模型的错误，并在下一个模型中赋予更高权重，从而开发出一系列模型。第一个模型对所有数据点赋予相同的权重。在后续模型中，错误分类的数据点被赋予更高的权重，而正确分类的数据点的权重则被降低。对权重进行归一化，并重复这些步骤，直到达到所需的精度。每个后续模型都受到前一个模型性能的影响。当弱学习器表现出低方差和高偏差时，使用提升方法。它旨在降低偏差。常用的提升算法包括*Adaboost、Gradient Boost、XGBoost*等。

## 堆叠

在给定的训练数据集上训练一组模型。这些模型的预测结果形成一个新的训练数据集。另一个模型在这个新的训练数据集上进行训练，并在测试数据上评估这个新模型。Scikit-learn 提供了以下用于集成算法的库函数。

### 1. BaggingClassifier

```python
from sklearn.ensemble import BaggingClassifier
```

`BaggingClassifier`(`base_estimator`, `n_estimators`, `max_samples`, `max_features`, `random_state`)

| 参数 | 描述 |
| :--- | :--- |
| `base_estimator` | 用于在数据子集上拟合的基础模型。默认是决策树。 |
| `n_estimators` | 基础估计器的数量。 |
| `max_samples` | 从数据集中抽取的样本数量。 |
| `max_features` | 每个样本子集中包含的特征数量。 |
| `random_state` | 随机分割的方法。当此值对于模型相同时，随机选择也相同。 |

### 2. RandomForestClassifier

```python
from sklearn.ensemble import RandomForestClassifier
```

`RandomForestClassifier`(`n_estimators`, `criterion`, `max_features`, `max_depth`, `min_samples_split`, `min_samples_leaf`, `max_leaf_nodes`, `random_state`)

| 参数 | 描述 |
| :--- | :--- |
| `n_estimators` | 随机森林中决策树的数量。 |
| `criterion` | 用于分割树节点的函数。 |
| `max_features` | 每个决策树中允许用于分割的最大特征数。 |
| `max_depth` | 每个决策树的最大深度。 |
| `min_samples_split` | 尝试分割前叶节点中所需的最小样本数。 |
| `min_samples_leaf` | 叶节点中所需的最小样本数。 |
| `max_leaf_nodes` | 每个决策树的最大叶节点数。 |
| `random_state` | 指定随机分割方法。当此值对于不同模型相同时，随机选择也相同。 |

### 3. AdaBoostClassifier

```python
from sklearn.ensemble import AdaBoostClassifier
```

`AdaBoostClassifier`(`base_estimator`, `n_estimators`, `learning_rate`, `max_depth`, `random_state`)

| 参数 | 描述 |
| :--- | :--- |
| `base_estimator` | 基础估计器的类型。 |
| `n_estimators` | 基础估计器的数量。默认是 10。 |
| `learning_rate` | 控制基础估计器在最终组合中的贡献。 |
| `max_depth` | 每个估计器的最大深度。 |
| `random_state` | 表示随机分割的整数。 |

### 4. GradientBoostingClassifier

```python
from sklearn.ensemble import GradientBoostingClassifier
```

`GradientBoostingClassifier`(`min_samples_split`, `min_samples_leaf`, `min_weight_fraction_leaf`, `max_depth`, `max_leaf_nodes`, `max_features`)

| 参数 | 描述 |
| :--- | :--- |
| `min_samples_split` | 分割节点所需的最小样本数。 |
| `min_samples_leaf` | 叶节点中所需的最小样本数。 |
| `min_weight_fraction_leaf` | 与上述相同，但指定为总样本数的分数。 |
| `max_depth` | 树的最大深度。 |
| `max_leaf_nodes` | 树中的最大叶节点数。 |
| `max_features` | 用于最佳分割的特征数。 |

### 5. XGBClassifier

```python
import xgboost as xgb
```

`xgb.XGBClassifier`(`n_estimators`, `eta`, `gamma`, `min_child_weight`, `max_depth`, `max_features`)

| 参数 | 描述 |
| :--- | :--- |
| `n_estimators` | 提升策略的数量。默认 100。 |
| `eta` | 与`learning_rate`相同。 |
| `gamma` | 进行分割所需的最小损失减少。值为 deviance 和 exponential（用于 2 类）。默认损失为 log_loss。 |
| `min_child_weight` | 子节点中所需的最小样本权重和。 |
| `max_depth` | 树的最大深度。 |
| `max_features` | auto, sqrt, log2。默认 None。 |

### 6. StackingClassifier

```python
from sklearn.ensemble import StackingClassifier
```

`StackingClassifier`(`estimators`, `final_estimator`)

| 参数 | 描述 |
| :--- | :--- |
| `estimators` | 基础估计器列表。 |
| `final_estimator` | 组合基础估计器的分类器。默认是逻辑回归。 |

## 案例研究

在*Pima Indian Diabetes*数据集上应用不同的集成算法，该数据集包含描述患者医疗指标的特征，目标表示患者是否患有糖尿病。

### 加载数据集

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/pima_indian_diabetis.csv')
print('Shape of Dataset: ', data.shape)
print('Columns : \n', data.columns)
```

**输出**

```
Shape of Dataset: (768, 9)
Columns :
   Index(['Pregnancies', 'Glucose', 'BloodPressure', 'SkinThickness',
         'Insulin', 'BMI', 'DiabetesPedigreeFunction', 'Age',
         'Outcome'], dtype='object')
```

### 识别空值

```python
print('Total number of null values : ', data.isnull().sum().sum())
```

**输出**

```
Total number of null values : 0
```

### 准备特征矩阵和目标向量

```python
x = data.drop('Outcome', axis=1)
y = data['Outcome']
print('Dimensions of Feature matrix and Target Vector: ', x.shape, y.shape)
```

**输出**

```
Dimensions of Feature matrix and Target Vector: (768, 8) (768,)
```

### 归一化特征矩阵

检查特征的值范围。




print('特征值范围 :![$$\backslash $$](img/547372_1_En_13_Chapter_TeX_IEq126.png)n')

for col in x.columns:
   print(col,' : ', min(x[col]),' to ', max(x[col]))

**输出**

特征值范围 :

Pregnancies: 0 to 17

Glucose: 0 to 199

BloodPressure: 0 to 122

SkinThickness: 0 to 99

Insulin: 0 to 846

BMI: 0.0 to 67.1

DiabetesPedigreeFunction: 0.078 to 2.42

Age: 21 to 81

由于特征值范围不同，让我们对特征矩阵进行归一化。

`sklearn.preprocessing` import `MinMaxScaler`

`scaler = MinMaxScaler()`

`x_scaled = scaler.fit_transform(x)`

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq127.png)

使用缩放后的特征矩阵创建训练集和测试集

`from sklearn.model_selection import train_test_split`

`xtrain, xtest, ytrain, ytest = train_test_split(x_scaled, y, test_size=0.2, random_state=40)`

`print('训练集和测试集的维度: ',xtrain.shape, xtest.shape, ytrain.shape, ytest.shape)`

**输出**

训练集和测试集的维度: (614, 8) (154, 8) (614,) (154,)

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq128.png)

应用不同的集成方法

1. 使用支持向量机作为基估计器的 Bagging 集成方法。

`from sklearn.ensemble import BaggingClassifier`

`from sklearn.svm import SVC`

`bc_svm=BaggingClassifier(base_estimator=SVC(), n_estimators=50)`

`bc_svm.fit(xtrain, ytrain)`

`print('使用 Bagging 分类器的准确率得分: ', bc_svm.score(xtest, ytest)*100)`

**输出**

使用 Bagging 分类器的准确率得分: 75.32467532467533

2. 随机森林

`from sklearn.ensemble import RandomForestClassifier`

`from sklearn.model_selection import KFold, cross_val_score`

`rf = RandomForestClassifier(n_estimators= 30, max_features=5)`

`rf.fit(xtrain,ytrain)`

`print('使用随机森林的准确率得分: ', rf.score(xtest, ytest)*100)`

**输出**

使用随机森林的准确率得分: 76.62337662337663

3. Adaboost 算法

`from sklearn.ensemble import AdaBoostClassifier`

`ada_boost = AdaBoostClassifier(n_estimators=30)`

`ada_boost.fit(xtrain,ytrain)`

`print('使用 AdaBoost 的准确率得分: ', ada_boost.score(xtest, ytest)*100)`

**输出**

使用 AdaBoost 的准确率得分: 72.07792207792207

4. 梯度提升算法

`from sklearn.ensemble import GradientBoostingClassifier`

`gbc = GradientBoostingClassifier(n_estimators=30)`

`gbc.fit(xtrain,ytrain)`

`print('使用梯度提升的准确率得分: ', gbc.score(xtest, ytest)*100)`

**输出**

使用梯度提升的准确率得分: 75.32467532467533

5. XGBoost 算法

`import xgboost as xgb`

`model = xgb.XGBClassifier(n_estimators=30)`

`model.fit(xtrain,ytrain)`

`print('使用 XGBoost 的准确率得分: ', model.score(xtest, ytest)*100)`

**输出**

使用 XGBoost 的准确率得分: 78.57142857142857

6. 使用支持向量机、决策树和 K 近邻分类器的*Stacking 方法*。

`from sklearn.ensemble import StackingClassifier`

`from sklearn.svm import SVC`

`from sklearn.tree import DecisionTreeClassifier`

`from sklearn.neighbors import KneighborsClassifier`

`from sklearn.linear_model import LogisticRegression`

`lr = LogisticRegression()`

`svm = SVC()`

`dt = DecisionTreeClassifier()`

`knn = KNeighborsClassifier()`

`sc = StackingClassifier(estimators=[('svm', svm), ('Dec Tree',dt), ('knn',knn)], final_estimator=lr )`

`sc.fit(xtrain,ytrain)`

`print('Stacking 分类器的准确率得分: ', sc.score(xtest, ytest)*100)`

**输出**

Stacking 分类器的准确率得分: 75.9740259740259

## 13.7 无监督学习

无监督学习是一种从无标签数据中学习的机器学习方法。数据集包含特征值，但没有目标变量。它主要用于揭示数据中存在的隐藏模式和分组。通常作为理解数据和数据关系的预处理步骤。无监督学习任务包括聚类、关联和降维。

无监督学习的流行应用包括产品推荐、检测社交媒体群组、数据探索和欺诈检测。

### 13.7.1 无监督学习技术

1. **降维**

数据集的每个特征称为一个维度。当数据集具有许多特征时，它被认为是高维数据集。在高维数据集上构建预测模型面临着称为维度灾难的挑战。这些挑战包括：

(i) 在高维数据集上构建的模型变得更加复杂，并且可能过拟合。这样的模型泛化能力差，导致在新数据上的预测不准确。

(ii) 由于数据具有许多值，模型构建需要更多的计算时间和存储空间。

降维是一种减少数据集中特征数量的技术。这可以通过以下方式实现：

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq129.png)

*特征选择：* 选择保留哪些特征以及丢弃哪些特征。这可以通过两种方法完成。

(i) *包装法* 使用不同的输入特征子集拟合和评估模型，并选择具有最佳模型性能的子集。

(ii) *过滤法* 查找特征与目标变量之间的相关性。选择更具预测性的特征。

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq130.png)

*特征提取：* 将高维空间中的数据降低到低维空间。通过捕获数据中的基本信息，从现有特征中获得新特征。流行的算法包括主成分分析（PCA）、线性判别分析（LDA）和奇异值分解（SVD）。

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq131.png)

*自编码器* 是一种深度神经网络，它执行复杂的非线性函数来降低维度。而 PCA 执行线性变换。

降维有以下好处：

(i) 更少的计算时间和存储空间。

(ii) 当维度降低到 2 或 3 时，可以使用图形可视化数据集。

(iii) 移除冗余特征。

Sklearn 提供`PCA()`库函数来执行降维。

**PCA** 对数据执行线性变换，以创建捕获数据中最大方差的新特征。这些新特征称为主成分。

`from sklearn.decompose import PCA`

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_13_Chapter_TeX_IEq132.png)

`PCA(n_components)`

| *n_components:* | 要保留的主成分数量，或表示要保留的数据方差的浮点值。如果未设置该参数，则保留所有成分。 |

2. **聚类**

聚类是一种无监督的机器学习技术，用于根据数据中存在的属性值对数据点进行分组。这些组称为聚类。聚类揭示了数据中存在的关联。它有助于探索和理解数据，这对其他机器学习任务很有用。

聚类类似于分类任务，但聚类是一种不需要标签的无监督方法。聚类广泛应用于社交网络分析、新闻文章分组、客户细分识别以及用于个性化治疗的患者分组。

聚类可以大致分为软聚类和硬聚类。在硬聚类中，每个数据点只属于一个聚类。而在软聚类中，一个数据点可能以一定的概率属于多个聚类。

### 13.7.2 聚类方法

主要的聚类方法类型包括划分聚类、基于密度的聚类、基于分布模型的聚类、层次聚类和模糊聚类。





# 聚类算法概述

### 1. 基于密度的聚类
通过识别高浓度区域对数据点进行分组。阈值决定了点必须多近才能被视为簇成员。此方法不需要用户指定簇的数量。簇可以是任意形状，并且能忽略异常值。这种方法不适用于高维空间。属于此类的算法包括`DBSCAN`、`OPTICS`。

### 2. 基于分布的聚类
根据数据点属于某个簇的概率将其分配到该簇。概率基于点到簇中心的距离。当您知道数据的分布时，这种方法是合适的，例如高斯混合模型。

### 3. 基于质心/划分的聚类
此算法将数据点划分为不重叠的簇。数据点被分配到与其质心的平方距离最小的簇。距离度量包括欧几里得距离、曼哈顿距离和闵可夫斯基距离。这是一种简单且广泛使用的聚类方法，但仅适用于球形簇。例如`K-means`、`K-medoids`和`meanshift`算法。

### 4. 基于层次的聚类
通过分组相似的数据点形成簇的层次结构。树可以使用自顶向下或自底向上的方法构建。

***凝聚聚类***是一种自底向上的方法。最初，每个数据点被视为一个簇。然后合并相似的簇以形成下一级簇。此过程持续进行，直到所有数据点合并或形成所需数量的簇。

***分裂聚类***是一种自顶向下的方法。最初，整个数据集被视为一个簇。它递归地执行分裂，直到形成仅包含单个数据点的簇或达到所需数量的簇。

这种方法对于大型数据集计算成本高，并且对噪声和异常值敏感。层次聚类通常用于层次数据，如公司数据库，以及社交网络分析以识别群体。

`sklearn`提供了一系列使用不同方法的聚类算法。这些算法在`sklearn`的`cluster`模块中可用。

### 5. K-means
`K-means`是一种广泛使用的基于质心的硬聚类方法。

```python
from sklearn.cluster import KMeans
```

**语法：**
`Kmeans(n_clusters, init, random_state, max_iter)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `n_clusters` | `integer` | 要形成的簇的数量。默认为 8。 |
| `init` | `string` | 选择初始质心的方法。不同值为`k-means++`、`random`。默认为`k-means++`。 |
| `random_state` | `integer` | 用于在多次运行中重现确切簇的随机种子。默认为`None`。 |
| `max_iter` | `integer` | 算法单次运行的最大迭代次数。默认为 300。 |

`inertia`指标衡量聚类模型的性能。它是点到其各自质心的平方距离之和。

### 6. MiniBatchKMeans
`MiniBatchKMeans`是`K-means`的一种变体，其中簇质心基于样本的小批量进行更新。而`K-means`则在整个数据集上工作。这对于大型数据集更快，并且对噪声具有鲁棒性。

```python
from sklearn.cluster import MiniBatchKmeans
```

**语法：**
`MiniBatchKMeans(n_clusters, init, max_iter, batch_size, random_state)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `batch_size` | `integer` | 小批量中的数据点数量。默认为 1024。 |

其他参数与`K-means`相同，但`max_iter`的默认值为 100。

### 7. DBSCAN
`DBSCAN`是一种基于密度的算法，其中具有许多近邻的数据点被分组在一起。该算法不需要将簇的数量指定为参数。它可以将异常值识别为噪声，并且擅长形成任意形状和大小的簇。但它无法检测密度变化的簇。对于高维数据集，找到距离阈值是一项具有挑战性的任务。

```python
from sklearn.cluster import DBSCAN
```

**语法：**
`DBSCAN(eps, min_samples, metric)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `eps` | `float` | 数据点彼此多近才被视为簇的一部分。默认值为 0.5。 |
| `min_samples` | `integer` | 构建簇的最小数据点数（阈值）。默认为 5。 |
| `metric` | `string` | 使用的距离度量。默认为欧几里得距离。 |

### 8. OPTICS
`OPTICS`是`DBSCAN`的改进版本，当数据点在簇之间存在密度下降时效果良好。

```python
from sklearn.cluster import OPTICS
```

**语法：**
`OPTICS(eps, min_samples, metric)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `eps` | `float` | 数据点彼此多近才被视为簇的一部分。默认值为`None`。 |
| `min_samples` | `integer` | 构建簇的最小数据点数（阈值）。默认为 5。 |
| `metric` | `string` | 使用的距离度量。默认为闵可夫斯基距离。 |

### 9. Affinity Propagation
`Affinity Propagation`通过相互传递消息对数据点进行分组，直到形成簇代表。这些代表被称为范例。该算法不需要预先指定簇的数量。

```python
from sklearn.cluster import AffinityPropagation
```

**语法：**
`AffinityPropagation(damping, preference, max_iter)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `damping` | `float` | 当前值相对于传入值的保持程度。值在 0.5 到 1.0 之间。默认为 0.5。 |
| `preference` | `float` | 控制使用的范例数量。默认为`None`。 |
| `max_iter` | `integer` | 最大迭代次数。默认为 200。 |

### 10. Agglomerative Clustering
`Agglomerative clustering`是一种层次聚类方法，其中数据点被合并成簇，直到形成所需数量的簇。

```python
from sklearn.cluster import AgglomerativeClustering
```

**语法：**
`AgglomerativeClustering(n_clusters, affinity, compute_full_tree, linkage, distance_threshold)`

| 参数 | 类型 | 描述 |
| :--- | :--- | :--- |
| `n_clusters` | `int` | 要形成的簇的数量。默认为 2。 |
| `affinity` | `string` | 用于计算连接的度量。默认为欧几里得距离。 |
| `compute_full_tree` | `Boolean or auto` | 在`n_clusters`处停止树的构建。 |
| `linkage` | - | 确定簇对之间距离的连接标准。默认为`ward`。`ward`最小化被合并簇的方差。`average`是被合并簇中每个观测值的平均距离。`complete`或`maximum`是被合并簇中所有观测值的最大距离。`single`是被合并簇中所有观测值的最小距离。 |
| `distance_threshold` | `float` | 如果连接距离大于此值，簇将不会被合并。默认为`None`。 |




**BIRCH**——该算法适用于内存和 CPU 周期有限的大型数据集。它将大型数据集的摘要生成为称为聚类特征条目（CF）的较小区域，这些区域尽可能保留了原始信息。然后，这些条目被用于聚类，而不是原始的大型数据集。

```python
from sklearn.cluster import Birch
```

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_13_Chapter_TeX_IEq139.png)

`Birch(n_clusters, threshold, branching_factor)`

| *n_clusters:* | 最终聚类步骤后要形成的聚类数量。当设置为 None 时，不执行最终聚类，而是返回中间聚类。默认值为 3。 |
| --- | --- |
| *threshold:* | CF 树叶节点中子聚类的最大数据点数。 |
| *branching_factor:* | *整数*，每个节点中 CF 子聚类的最大数量。默认值为 50。 |

### 8. 高斯混合模型

现实世界的数据通常用高斯分布来建模。因此，一个数据集可以被建模为多个高斯分布的混合。该模型通过估计每个聚类的高斯参数来构建。参数估计完成后，计算每个数据点属于某个聚类的概率。

```python
from sklearn.mixture import GaussianMixture
```

![$$\boxed {{{\textbf {语法}}}}$$](img/547372_1_En_13_Chapter_TeX_IEq140.png)

`GaussianMixture(n_components, n_init, random_state)`

| *n_components:* | *整数*，聚类数量。 |
| --- | --- |
| *n_init:* | *整数*，算法初始化的次数，以降低形成不良聚类的可能性。 |
| *random_state:* | *整数*，用于在多次运行中重现完全相同聚类的随机种子。默认值为 None。 |

### 13.7.3 案例研究

在包含 30 个有用特征的乳腺癌数据集上，先进行降维，然后应用不同的聚类算法。

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq141.png)

**数据加载**

```python
import pandas as pd

data = pd.read_csv('/content/sample_data/Breast_cancer.csv')

print(data.shape)
print(data.columns)
```

**输出**

```
(569, 33)
Index(['id', 'diagnosis', 'radius_mean', 'texture_mean',
   'perimeter_mean', 'area_mean', 'smoothness_mean',
   'compactness_mean', 'concavity_mean',
   'concave points_mean', 'symmetry_mean',
   'fractal_dimension_mean', 'radius_se', 'texture_se',
   'perimeter_se', 'area_se', 'smoothness_se',
   'compactness_se', 'concavity_se', 'concave points_se',
   'symmetry_se', 'fractal_dimension_se', 'radius_worst',
   'texture_worst', 'perimeter_worst', 'area_worst',
   'smoothness_worst', 'compactness_worst', 'concavity_worst',
   'concave points_worst', 'symmetry_worst',
   'fractal_dimension_worst', 'Unnamed: 32'],
  dtype='object')
```

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq142.png)

**数据预处理**

(i) 删除无用的列，如 `id`、`Unnamed: 32`，以及目标列 `diagnosis`，因为我们使用的是无监督学习。这将得到一个包含 30 列的数据集。

```python
x = data.drop(['id','Unnamed: 32', 'diagnosis'], axis=1)
print(x.shape)
```

**输出**

```
(569, 30)
```

(ii) 检查空值

```python
print('Null values: \n',x.isnull().sum().sum())
```

**输出**

```
Null values: 0
```

(iii) 检查前五列的值范围

```python
for col in x.columns[:5]:
   print(col, min(x[col]), max(x[col]))
```

**输出**

```
radius_mean 6.981 28.11
texture_mean 9.71 39.28
perimeter_mean 43.79 188.5
area_mean 143.5 2501.0
smoothness_mean 0.05263 0.1634
```

由于各列的值范围差异很大，需要对数据集进行归一化。

(iv) 数据归一化

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
x_scaled= scaler.fit_transform(x)
print('Normalized data : \n',x_scaled[:1])
```

**输出**

```
Normalized data :
   [[0.52103744 0.0226581 0.54598853 0.36373277 0.59375282
     0.7920373 0.70313964 0.73111332 0.68636364 0.60551811
     0.35614702 0.12046941 0.3690336 0.27381126 0.15929565
     0.35139844 0.13568182 0.30062512 0.31164518 0.18304244
     0.62077552 0.14152452 0.66831017 0.45069799 0.60113584
     0.61929156 0.56861022 0.91202749 0.59846245 0.41886396]]
```

(v) 降维：使用 PCA 将维度减少到保留 90%的方差。

```python
from sklearn.decomposition import PCA

pca_var = PCA(0.9)
x_decomposed = pca_var.fit_transform(x_scaled)
n_comp =pca_var.n_components_
print('No. of principal components : ',n_comp)
print('Variance retained by the Principal Components : \n',
      pca_var.explained_variance_ratio_)
```

**输出**

```
No. of principal components : 6
Variance retained by the Principal Components :
   [0.53097689 0.1728349 0.07114442 0.06411259 0.04086072
     0.03071494]
```

为了可视化，将维度减少到两个主成分。

```python
from sklearn.decomposition import PCA

pca = PCA(n_components=2)
x_decomposed = pca.fit_transform(x_scaled)
print('Variance retained by the principal components:',
   pca.explained_variance_ratio_)

# create a dataframe with the principal components
x_new = pd.DataFrame(x_decomposed, columns=
   ['pc1', 'pc2'])
print(x_new.head())
```

**输出**

```
Variance retained by the principal components :
   [0.53097689 0.1728349 ]
```

| | pc1 | pc2 |
| --- | --- | --- |
| 0 | 1.387021 | 0.426895 |
| 1 | 0.462308 | −0.556947 |
| 2 | 0.954621 | −0.109701 |
| 3 | 1.000816 | 1.525089 |
| 4 | 0.626828 | −0.302471 |

这两个主成分保留了约 70%的方差。

(vi) *可视化*降维后的数据。

```python
import matplotlib.pyplot as plt

plt.tick_params(labelbottom=False, bottom=False)
plt.tick_params(labelleft=False, left=False)
plt.scatter(x_new['pc1'], x_new['pc2'])
plt.title('Dataset with first two principal components')
plt.show()
```

**输出**

![](img/547372_1_En_13_Figg_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了使用前两个主成分的数据集，数据呈现递增趋势。

![$$\bullet $$](img/547372_1_En_13_Chapter_TeX_IEq146.png)

**聚类算法：** 在降维后的数据上应用不同的聚类算法。

(i) *K-means 聚类*

首先，我们使用肘部法则确定最优的聚类数 k。

```python
from sklearn.cluster import KMeans

sum_sq=[]
for i in range(2,9):
   km= KMeans(n_clusters=i, init='k-means++',
         random_state=40)
   km.fit(x_new)
   sum_sq.append(km.inertia_)

plt.plot(range(2,9), sum_sq)
plt.title('No. of clusters vs Inertia ')
plt.show()
```

**输出**

![](img/547372_1_En_13_Figh_HTML.png)

一个折线图，绘制了聚类数量与惯性值的关系。它呈现一个先下降后趋于平缓的趋势，起点约为(2, 110)，终点约为(8, 30)。数据为近似值。

如上图所示，惯性值在六个聚类时显著下降。现在，我们使用六个聚类执行 K-means 聚类。

```python
# apply k-means clustering for 6 clusters
km = KMeans(n_clusters=6,
   init='k-means++',random_state=40)
clusters = km.fit_predict(x_decomposed)
cluster_labels = np.unique(clusters)
print('Cluster Labels : ',cluster_labels)
```

**输出**

```
Cluster Labels : [0 1 2 3 4 5]
```

可视化聚类结果

```python
import numpy as np

markers=['*','+','>','o','v','^']
print('No. of clusters',len(cluster_labels))
plt.title('KMeans Clustering')
plt.tick_params(labelbottom=False, bottom=False)
```



plt.tick_params(labelleft=False, left=False)

for i in cluster_labels:

   idx = np.where(clusters==i)

   plt.scatter(x_decomposed[idx,0], x_decomposed[idx,1],

      marker=markers[i] )

**输出**

聚类数量 6![](img/547372_1_En_13_Figi_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了 K 均值聚类中六个数据点簇的递增趋势。

(ii)

*DBSCAN 算法：* 可以使用 DBSCAN 来识别异常值。

from sklearn.cluster import DBSCAN

model=DBSCAN(min_samples=15)

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels : ’,cluster_labels)

**输出**

聚类标签 : [-1 0]

聚类数量: 2![](img/547372_1_En_13_Figj_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了 D B S C A N 聚类中数据点簇的递增趋势。

(iii)

高斯混合模型

from sklearn.mixture import GaussianMixture

model = GaussianMixture(n_components=4, n_init=10, random_state=40)

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels : ’,cluster_labels)

**输出**

聚类标签 : [0 1 2 3]![](img/547372_1_En_13_Figk_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了高斯混合模型聚类中四个不同数据点簇的递增趋势。

(iv)

Optics

from sklearn.cluster import OPTICS

model=OPTICS(min_samples=15)

clusters = model.fit_predict(x_decomposed)

cluster_labels= np.unique(clusters)

print(’Cluster Labels: ’,cluster_labels)

**输出**

聚类标签: [-1 0 1 2]![](img/547372_1_En_13_Figl_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了 OPTICS 聚类中数据点簇的递增趋势。

(v)

BIRCH

from sklearn.cluster import Birch

model = Birch(n_clusters=4, threshold = 0.03)

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels: ’,cluster_labels)

**输出**

聚类标签: [0 1 2 3]![](img/547372_1_En_13_Figm_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了 Birch 聚类中三种不同类型的数据点簇的递增趋势。

(vi)

均值漂移

from sklearn.cluster import MeanShift

model =MeanShift()

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels: ’, cluster_labels)

**输出**

聚类标签: [0 1]![](img/547372_1_En_13_Fign_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了均值漂移聚类中数据点簇的递增趋势。

(vii)

凝聚聚类

from sklearn.cluster import AgglomerativeClustering

model = AgglomerativeClustering(n_clusters=4)

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels: ’,cluster_labels)

**输出**

聚类标签: [0 1 2 3]![](img/547372_1_En_13_Figo_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了凝聚聚类中三种不同类型的数据点簇的递增趋势。

(viii)

亲和力聚类

from sklearn.cluster import AffinityPropagation

model = AffinityPropagation(damping=0.7)

clusters = model.fit_predict(x_decomposed)

cluster_labels = np.unique(clusters)

print(’Cluster Labels: ’,cluster_labels)

**输出**

聚类标签: [ 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19

      20 21 22 23 24]![](img/547372_1_En_13_Figp_HTML.png)

一个 y 轴对 x 轴的散点图。它绘制了亲和力聚类中不同类型的数据点簇的递增趋势。

© 作者 2024A. L. Muddana, S. VinayakamPython for Data Science[`doi.org/10.1007/978-3-031-52473-8_14`](https://doi.org/10.1007/978-3-031-52473-8_14)

# 14. Python 用于深度学习

A. Lakshmi Muddana^(1  ) 和 Sandhya Vinayakam^(1  )(1)印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系 A. Lakshmi Muddana（通讯作者）邮箱：kapoor@anebooks.comSandhya Vinayakam 邮箱：sunil@anebooks.com

## 14.1 引言

深度学习是机器学习的一个子集，用于开发智能应用。它使用模拟人脑的神经网络。人工神经网络由层组成。每一层包含若干节点。节点将上一层的输出作为输入，并应用非线性函数来产生输出。神经网络广泛用于构建分类模型。

深度学习技术与传统机器学习方法在以下方面有所不同：

1.  (i)

    深度学习网络具有模仿人脑的复杂多层结构。神经网络可以捕捉数据中的非线性相关性，以解决复杂问题。

2.  (ii)

    神经网络需要包含数百万数据点的大型数据集。因此，它需要更多的计算能力和训练时间，但能产生更准确的结果。

3.  (iii)

    神经网络通过自学习执行自动特征提取。

4.  (iv)

    深度学习模型可以分析结构化和非结构化数据，如图像、视频和文本，而机器学习技术则不易做到。

深度学习技术用于构建智能应用。常见的用例包括

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq1.png)

自动驾驶汽车。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq2.png)

个性化医疗保健应用，如个性化治疗、基于从连接设备收集的实时数据预测即将到来的健康风险、药物发现、预测性分析以识别临床试验参与者等。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq3.png)

精准农业，包括土壤和湿度监测、作物病害检测和作物产量估算。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq4.png)

识别电子商务中的销售趋势和模式、产品推荐和客户流失。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq5.png)

用于客户支持的虚拟助手和聊天机器人，增强安全性以防止非法交易，并在银行和金融领域检测洗钱。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq6.png)

新闻聚合和假新闻检测。

以下是用于构建深度学习模型的广泛使用的开源框架。

**TensorFlow** 是由 Google 开发的端到端开源深度学习框架。它使用 Python 作为前端，并使用优化的 C![$$++$$](img/547372_1_En_14_Chapter_TeX_IEq7.png)来高效运行。所有计算都涉及使用张量，这是一种多维数组。它可在 Windows、Linux、macOS 以及包括 Android 和 iOS 在内的移动计算平台上使用。

**Keras** 是一个流行的 Python 深度学习库，由 Francois Chollet 开发。一个简单易用的高级库，运行在 TensorFlow 之上。它支持轻松快速的实验和部署。Keras 在处理小型数据集时效果最佳。它支持多种后端。TensorFlow 和 Theano 是常用的后端支持，用于处理底层计算。



用户需要具备 Python 知识才能使用 Keras 和 TensorFlow。其他深度学习框架包括 Pytorch、Caffe、Theano、Deeplearning4j 等。

## 14.2 数据加载

数据加载是模型构建过程的第一步。数据可以是数值、图像或文本形式。它需要被转换为适合深度学习模型的形式。例如，图像和文本数据在训练模型前必须转换为数值形式。

### 14.2.1 内置数据集

许多机器学习和深度学习框架提供内置数据集用于实验。Keras 有一些内置数据集，这些数据集经过清理和向量化，可用于构建简单的深度学习模型。

- `MNIST`是一个手写数字图像数据集，包含`28 x 28`像素的 70000 个样本图像，用于图像分类任务。
- `CIFAR10`是一个包含 10 种不同物体的彩色图像数据集。每张图像为`32 x 32`像素，每个类别有 6000 张图像。
- `CIFAR100`数据集包含 100 个类别的`32 x 32`不同彩色图像，每个类别有 600 张图像。
- `IMDB`是一个电影评论数据集，包含 50000 条评论，用于二元文本分类。
- `FashionMNIST`是一个包含 70000 个样本的`28 x 28`像素 Zalando 商品图像数据集，共有十个类别。
- `Boston`房价回归数据集，包含波士顿市周边房屋的 13 个属性。
- `Reuters`是一个分类数据集，包含 11228 篇关于 46 个主题的新闻稿。

**示例：** 加载`mnist`数据集

```python
from keras.datasets import mnist

(x_train, y_train), (x_test, y_test ) = mnist.load_data()
```

该函数返回两个元组——一个用于训练数据，另一个用于测试数据。

### 14.2.2 加载 csv 数据集

逗号分隔值（csv）数据集可以加载到数据框中，然后拆分为特征矩阵`x`和目标向量`y`。这个`x`、`y`随后可以传递给模型进行训练。

**示例**

```python
import pandas as pd

data = pd.read_csv('/content/sample/pima_indian_diabetis.csv')

x = data.drop('Outcome', axis=1)

y = data['Outcome']
```

## 14.3 图像数据加载与准备

Keras 提供以下用于图像数据的函数。

1.  (i) 将图像加载到 PIL 对象

    ```python
    from tensorflow.keras.preprocessing.image import load_img
    ```

    **语法**

    `load_img(path, color_mode, target_size, interpolation)`

    | *path:* | 图像文件的路径。 |
    | --- | --- |
    | *color_mode:* | 期望的图像格式。值为"grayscale"、"rgb"、"rgba"。默认："rgb"。 |
    | *target_size:* | (img_height, img_width)的元组。默认为 None，即原始大小。 |
    | *interpolation:* | 当目标大小与加载的图像大小不同时使用的方法。支持的方法有"nearest"、"bilinear"和"bicubic"。 |

    该函数返回 PIL 对象。

2.  (ii) 将 PIL 图像转换为 NumPy 数组

    ```python
    from tensorflow.keras.preprocessing.image import image_to_array
    ```

    **语法**

    `img_to_array(img, data_format, dtype)`

    | *img:* | 输入的 PIL 图像实例。 |
    | --- | --- |
    | *data_format:* | 图像数据格式，为`channels_first`或`channels_last`。默认为`channels_last`。 |
    | *dtype:* | 要使用的数据类型。默认为`float32`。 |

    该函数返回 3D NumPy 数组。

3.  (iii) 将 NumPy 数组转换为图像

    ```python
    from tensorflow.keras.preprocessing.image import array_to_img
    ```

    **语法**

    `array_to_img(x, scale, data_format, dtype)`

    | *x:* | 可以转换为 numpy 数组的任何形式的输入数据。 |
    | --- | --- |
    | *scale:* | 是否重新缩放图像，使最小值和最大值分别为 0 和 255。默认为 True。 |
    | *data_format, dtype* | 参数与`img_to_array()`函数中的相同。 |

4.  (iv) 从本地目录加载图像数据

    要从目录加载图像数据集，请按照以下目录结构存储图像文件：

    - 为训练集、测试集和验证集创建文件夹。
    - 在每个文件夹下，为每个类别创建子目录。
    - 在每个类别文件夹下，存储相应的图像文件。

    支持的图像格式有`jpeg`、`png`、`bmp`、`gif`。Keras 提供以下函数：

    1.  (a) `image_dataset_from_directory()`是 Keras 的一个预处理函数，用于从目录结构加载图像数据集。

        ```python
        from keras.preprocessing import image_dataset_from_directory
        ```

        **语法**

        `image_dataset_from_directory(directory, labels, label_mode, class_names, color_mode, batch_size, image_size, shuffle, seed, validation_split)`

        | *directory:* | 图像所在的目录。 |
        | --- | --- |
        | *labels:* | 指定类别标签。值为`inferred` - 标签从目录结构推断。`None` - 不生成标签。整数标签的`元组或列表`。 |
        | *label_mode:* | `int` - 标签编码为整数。`categorical` - 标签编码为分类形式。`binary` - 标签编码为 0 或 1。`None` - 无标签。 |
        | *class_names:* | 类别名称列表。必须与子目录名称匹配。当标签被推断时有效。 |
        | *color_mode:* | 图像可以转换为灰度或 rgb。 |
        | *batch_size:* | 用于渐进加载的批次中的图像数量。默认为 32。 |
        | *image_size:* | 从目录加载后调整图像大小。默认为(256, 256)。 |
        | *shuffle:* | 布尔值。True-打乱数据。False-按字母顺序排序数据。 |
        | *seed:* | 用于打乱和转换的随机种子值。 |
        | *validation_split:* | 用于验证的数据比例。 |

        返回一个图像数据集，该数据集从目录结构中生成图像批次及其标签。

    2.  (b) `ImageDataGenerator`：图像数据生成器函数是一种简单的方法，可以渐进地加载图像数据及其标签。除了加载图像批次外，还可以对原始图像应用转换，以生成具有相同类别的新图像。这不仅增加了数据集的大小，还引入了数据集的变化，从而使模型泛化得更好。缩放、平移、旋转、亮度变化等转换可以在训练过程中动态进行。

        ```python
        from keras.preprocessing import ImageDataGenerator
        ```



# ImageDataGenerator

`ImageDataGenerator`(`rotation_range`, `height_shift_range`, `width_shift_range`, `horizontal_flip`, `vertcal_flip`, `brightness_range`, `zom_range`)

| 参数 | 描述 |
| :--- | :--- |
| `rotation_range` | 随机旋转图像。值在 0 到 360 度之间。如果像素移出图像，可以通过指定`fill_mode`来填充。默认是`nearest`，即用最近的像素值填充空白区域。 |
| `height_shift_range` |  |
| `width_shift_range` |  |
| `int or float` | 有时对象可能不在图像中心。这需要水平或垂直移动像素。整数值指定常量。浮点值表示移动的百分比。 |
|  |  |
| `horizontal_flip` |  |
| `vertcal_flip` | 翻转图像。仅与对称对象相关。 |
| `brightness_range` | 两个值的列表，在给定范围内改变图像亮度。值<1 使图像变暗，值>1 使图像变亮。 |
| `zoom_range` | 放大或缩小图像。两个值的列表作为范围的下限和上限，或浮点值，等效于[1-zoom_range, 1+zoom_range]。 |

`ImageDataGenerator`类的使用方法如下：

- 创建`ImageDataGenerator`类的实例

```
img_gen = ImageDataGenerator(parameters)
```

如果使用相同的缩放参数，同一个图像数据生成器对象可以用于从不同的数据目录加载数据。

- 要从目录开始读取，创建一个迭代器以使用`flow_from_directory()`逐步加载图像。

```
flow_from_directory(directory, target_size, color_mode, class_mode, batch_size, shuffle)
```

| 参数 | 描述 |
| :--- | :--- |
| `directory` | 包含要加载图像的目录。 |
| `target_size` | 将图像加载到特定大小。默认 256 x 256。 |
| `color_mode` | 'rgb'用于彩色图像。 |
| `class_mode` | 分类任务的类型。`binary`用于二分类。`categorical`用于多分类。 |
| `batch_size` | 每批提取的图像数量。 |
| `shuffle` | 打乱提取图像的顺序。 |

- 在模型拟合和评估中使用迭代器。

1.  (a) 现在，可以使用`fit_generator()`训练模型

```
model.fit_generator(train_iterator, steps_per_epoch, Validation_data, Validation_steps, epochs, verbose)
```

| 参数 | 描述 |
| :--- | :--- |
| `train_iterator` | 用于训练。 |
| `steps_per_epoch` | 每个 epoch 的训练数据批次数。 |
| `validation_data` | 验证迭代器。 |
| `validation_steps` | 验证数据一个 epoch 中的批次数。 |
| `epochs` | 训练模型的 epoch 数。 |
| `verbose` | 详细模式。0-静默，1-进度条，2-每个 epoch 一行。 |

2.  (b)

```
model.evaluate_generator(test_iterator, steps)
```

| 参数 | 描述 |
| :--- | :--- |
| `test_iterator` | 用于模型评估。 |
| `steps` | 评估时要处理的图像批次数。 |

3.  (c)

```
model.predict_generator(predict_iterator, steps)
```

| 参数 | 描述 |
| :--- | :--- |
| `predict_iterator` | 用于预测。 |
| `steps` | 预测时要处理的图像批次数。 |

## 14.4 文本数据加载与准备

原始文本数据不能直接输入模型进行处理。在训练模型之前，需要将其清理并转换为数字向量。

文本数据需要以下预处理步骤：

- **分词：** 使用`Tokenizer`对象将文本语料库拆分为标记，并将其编码为整数，然后使用`fit_texts()`进行拟合。

- **序列化：** 在拟合后，使用`texts_to_sequences()`方法将每个文档表示为数字序列。

- **填充：** 神经网络要求输入大小相同。但文本语料库的文档可能大小不一。使用`pad_sequences()`方法进行填充，使序列大小相同。

Keras 提供以下库用于文本预处理：

1.  (i) **从本地目录加载文本数据：** 文本文件存储在一个目录中，子目录包含每个类的文件。仅支持`.txt`文件。

```python
from keras.utils import text_dataset_from_directory
```

```
text_dataset_from_directory(main_directory, labels, label_mode)
```

| 参数 | 描述 |
| :--- | :--- |
| `main_directory` | 文本文件所在的目录。 |
| `labels` | 如果值为`inferred`，目录应包含每个类的子目录。 |
| `label_mode` | 描述标签编码的字符串。 |

该函数**返回**数据集对象。如果`label_mode`为 None，它返回形状为(batch_size)的字符串张量，包含内容。否则，它生成一个元组(texts, labels)。

2.  (ii) **将文本转换为标记列表**

`text_to_word_sequence()`函数执行以下操作：

1.  (a) 移除标点符号。
2.  (b) 根据拆分标准将文本拆分为标记。
3.  (c) 如果`lower`设置为 True，则将标记转换为小写。

```python
from keras.preprocessing.text import text_to_word_sequence
```

```
text_to_word_sequence(text, filters, lower, split)
```

| 参数 | 描述 |
| :--- | :--- |
| `text` | 输入文本语料库。 |
| `filters` | 标点符号的字符列表或序列。默认是`base_filter()`。它包括基本标点、制表符和换行符。!"#$%&()*+,-./:;<=>?@[]^_{\|}~ \t\n。 |
| `lower` | 布尔值，是否将文本转换为小写。默认为 True。 |
| `split` | 将文本拆分为标记的标准。默认为空格。该函数**返回**标记列表。 |

**示例**

```python
from keras.preprocessing.text import text_to_word_sequence

text = 'Deep Learning(ML): for developing smart applications?'
tokens = text_to_word_sequence(text)
print(tokens)
```

**输出**

```
['deep', 'learning', 'ml', 'for', 'developing', 'smart', 'applications']
```

3.  (iii) **将标记编码为整数/索引**




#### 语法

`one_hot`(*text, n, hash_function, filter, lower, split*)

| *text:* | 输入文本语料库。 |
| --- | --- |
| *n:* | 定义用于编码词元的哈希空间。 |
| *hash_function:* | 默认为 *hash*。可以指定任何哈希函数，例如 md5。 |

`filter`、`lower`、`split` 参数的含义与 `text_to_word_sequence()` 函数中的相同。

除了 `text_to_word_sequence()` 函数提供的操作外，此函数还根据 `n` 参数将词元映射到词索引。较小的哈希空间可能会产生更多冲突。

### 示例

```python
from keras.preprocessing.text import text_to_word_sequence, one_hot

text = 'Deep Learning(ML): for developing smart applications?'
tokens = text_to_word_sequence(text)
n = len(tokens)
one_hot = one_hot(text, round(n*1.25))
print(one_hot)
```

##### 输出

```
[2, 6, 1, 6, 7, 7, 3]
```

### 4. (iv) Tokenizer 类

`Tokenizer` 类将文本语料库中的每个文档转换为整数向量。首先，构建 tokenizer 对象，然后在文本语料库上拟合它，之后该对象可被其他文档重复使用。当有多个文档且数据集很大时，此方法很有用。

```python
from Keras.preprocessing.text import tokenizer
```

#### 语法

`tokenizer`(*nb_words, filters, lower, split*)

| *nb_words:* | 考虑数据集中的前 *nb_words* 个词。每个词元被分配一个索引。排名第 i 的词，获得索引 i。 |
| --- | --- |
| *filter, lower, split* | 参数的含义与 `text_to_word_sequence()` 函数中的相同。 |

以下是可应用于 tokenizer 对象的 tokenizer 类的方法：

#### 1. (a) `fit_on_texts(texts)`

它创建输入文本的词汇表。在应用其他方法之前必须调用此方法。它返回一个对象，可以使用以下属性获取更多信息。

| (i) | `word_counts` | 词及其在输入 *texts* 中出现次数的字典。 |
| --- | --- | --- |
| (ii) | `word_docs` | 包含该词元的文档数量。 |
| (iii) | `word_index` | 词汇表中每个词元的唯一索引。这些索引有助于训练。 |
| (iv) | `document_count` | 输入 *texts* 中的文档数量。 |

### 示例

```python
from keras.preprocessing.text import Tokenizer

text_corp = ['Python for AI-', 'AI mimicks human brain.']

# tokenizer 对象
tokenizer = Tokenizer()

# 在 tokenizer 上调用 fit 方法
tokenizer.fit_on_texts(text_corp)

# 属性
print('No. of documents :', tokenizer.document_count)
print('Word indices :\n', tokenizer.word_index)
print('Frequency of Words :\n', tokenizer.word_counts)
print('No. of documents that contain the word :\n', tokenizer.word_docs)
```

##### 输出

```
No. of documents : 2
Word indices :
{'ai': 1, 'python': 2, 'for': 3, 'mimicks': 4, 'human': 5, 'brain': 6}
Frequency of Words :
OrderedDict([('python', 1), ('for', 1), ('ai', 2), ('mimicks', 1), ('human', 1), ('brain', 1)])
No. of documents that contain the word :
defaultdict(<class 'int'>, {'for': 1, 'python': 1, 'ai': 2, 'mimicks': 1, 'brain': 1, 'human': 1})
```

#### 2. (b) `texts_to_sequences(texts)`

将文本语料库的词元转换为整数序列。返回序列列表，每个文档一个序列。

### 示例

```python
from keras.preprocessing.text import Tokenizer

text_corp = ['Python for AI ', 'AI mimicks human brain.']
tokenizer = Tokenizer()
tokenizer.fit_on_texts(text_corp)
seq = tokenizer.texts_to_sequences(text_corp)
print('Integer sequence for tokens: ', seq)
```

##### 输出

```
Integer sequence for tokens: [[2, 3, 1], [1, 4, 5, 6]]
```

#### 3. (c) `texts_to_matrix(texts, mode)`

将 *texts* 转换为 NumPy 矩阵。返回 NumPy 数组。

| *texts:* | 要向量化的输入文本语料库。 |
| --- | --- |
| *mode:* | *binary* - 每个词元在文档中是否存在 |
|  | *count* - 词元在文档中出现的次数。 |
|  | *tfidf*— TFIDF 分数，表示词在文档中的相关性。 |
|  | *freq*— 每个词元占文档中总词元数的比例。 |

### 示例

```python
from keras.preprocessing.text import Tokenizer

text_corp = ['Python for AI ', 'AI mimicks human brain.AI?']
tokenizer = Tokenizer()
tokenizer.fit_on_texts(text_corp)
print('Token indices : ', tokenizer.word_index)
print('Token presence in documents:\n', tokenizer.texts_to_matrix(text_corp, mode='binary'))
print('Token count of each word in documents:\n', tokenizer.texts_to_matrix(text_corp, mode='count'))
print('TFIDF value of each word in documents:\n', tokenizer.texts_to_matrix(text_corp, mode='tfidf'))
print('Ratio :\n', tokenizer.texts_to_matrix(text_corp, mode='freq'))
```

##### 输出

```
Token indices : {'ai': 1, 'python': 2, 'for': 3, 'mimicks': 4, 'human': 5, 'brain': 6}
Token presence in documents:
   [[0. 1. 1. 1. 0. 0. 0.]
    [0. 1. 0. 0. 1. 1. 1.]]
Token count of each word in documents:
   [[0. 1. 1. 1. 0. 0. 0.]
    [0. 2. 0. 0. 1. 1. 1.]]
TFIDF value of each word in documents:
   [[0.         0.51082562 0.69314718 0.69314718 0.         0.         0.        ]
    [0.         0.86490296 0.         0.         0.69314718 0.69314718 0.69314718]]
Ratio :
   [[0.         0.33333333 0.33333333 0.33333333 0.         0.         0.        ]
    [0.         0.4        0.         0.         0.2        0.2        0.2       ]]
```

#### 4. (d) `sequences_to_matrix(sequences, mode)`

将序列转换为 NumPy 数组。返回 numpy 数组。

| *sequences:* | 要向量化的序列列表。 |
| --- | --- |
| *mode:* | 与 `texts_to_matrix()` 方法中的相同。 |

### 示例

```python
from keras.preprocessing.text import Tokenizer

text_corp = ['Python for AI ', 'AI mimicks human brain. AI?']
tokenizer = Tokenizer()
tokenizer.fit_on_texts(text_corp)
seq = tokenizer.texts_to_sequences(text_corp)
print('Tokens into integer sequences :', seq)
print('Sequences into Numpy Matrix:\n', tokenizer.sequences_to_matrix(seq, mode='binary'))
```

##### 输出

```
Tokens into integer sequences : [[2, 3, 1], [1, 4, 5, 6, 1]]
Sequences into Numpy Matrix:
   [[0. 1. 1. 1. 0. 0. 0.]
    [0. 1. 0. 0. 1. 1. 1.]]
```

#### 5. (e) `texts_to_sequences_generator(texts)`




`texts_to_sequences()` 方法的生成器版本。

## 5. (v)

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq56.png)

`pad_sequences`(*sequences, maxlen, padding, truncate, value*)

较长的序列会被截断，较短的序列会用指定的值进行填充。这使得模型输入具有相同的大小。

| *sequences :* | 需要填充的序列列表。 |
| *maxlen:* | 填充或截断后每个序列的长度。 |
| *padding :* | pre 或 post。在序列之前或之后填充较短的序列。 |
| *truncate :* | pre 或 post——在序列开头或末尾移除较大的序列。 |
| *value:* | 用于填充的值。默认为零。 |

## 14.5 模型构建

神经网络由输入层、隐藏层和输出层组成。每一层由称为神经元的多个计算单元构成。深度学习模型是一种经过训练以从数据中学习特征的神经网络。它执行分类、降维、数据生成等学习任务。这些模型可用于监督学习和无监督学习。

Keras 支持两种类型的模型——*顺序*模型和*函数式*模型。

### 1. (a)

*顺序模型*是层的线性堆叠，其中每一层有一个输入张量和一个输出张量。数据从一层流向另一层，直到到达最终层。它是一个简单易用的模型，大多数神经网络使用顺序模型。

要创建顺序模型

```python
from keras.models import Sequential
model = Sequential()
```

使用 `add()` 方法向模型添加层。

模型的第一层应指定 `input_dim` 或 `input_shape` 参数。这两个参数除了表示方式不同外，其余相同。

`input_dim` 是一个整数，表示输入特征的数量。

`input_shape` 是一个元组，表示特征的数量。

**示例**

`input_dim =10` 等同于 `input_shape=(10, )`

### 2. (b)

*函数式模型*比顺序模型更灵活、更强大。它创建了一个更复杂的模型，允许多个输入和输出。这用于创建层图、共享层等。在此模型中，首先定义层，然后创建模型、编译、拟合和评估。

```python
from keras.models import Model
model = Model(*inputs, outputs*)
```

### 14.5.1 激活函数

每个神经元计算输入值与权重和偏置的点积。然后对点积应用非线性激活函数，该函数成为神经元的输出。流行的激活函数有 *relu、leakyrelu、tanh、sigmoid、softmax*。

### 14.5.2 神经网络层

Keras 提供以下类型的层，用于不同的任务。

#### 1. (i)

**全连接层或密集层：** 该层的每个神经元接收来自前一层所有神经元的输入。每个神经元的输出是所有输入值与权重和偏置的点积应用激活函数的结果。随着层数的增加，这在计算上是昂贵的。

```python
from keras.layers import Dense
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq57.png)

`Dense`(*units, activation*)

重要参数是

| *units:* | 神经元数量。它表示该层的输出数量。 |
| *activation* | 函数。 |

#### 2. (ii)

**卷积层**用于检测图像中的特征。它使用滤波器执行卷积操作。该层总结了图像中特征的存在。靠近输入层的层学习低级特征，靠近输出层的层学习更抽象的特征，如形状和对象。它输出特征图。此层用于图像处理。

不同的卷积层有用于时间数据的 `Conv1D`，用于二维数据的 `Conv2D`。

```python
from keras.layers import Conv2D
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq58.png)

`Conv2D`(*filters , kernel_size , strides, padding , activation*)

重要参数包括

| *filters:* | 卷积中的滤波器数量。 |
|   | 它表示输出维度。 |
| *kernel_size:* | 卷积窗口的维度。 |
| *strides:* | 在图像上移动的量。 |
| *padding:* | 在输入图像上添加零层。 |
|   | 策略有： |
|   | *valid* - 无填充。 |
|   | *same* - 输出应与输入具有相同的长度。 |
| *activation* | 函数 |

**Conv2Dtranspose** 是卷积操作的转置。`Conv2D` 对输入图像应用卷积操作以检测图像中的特征。`Conv2DTranspose` 应用反卷积操作来创建图像的特征。它通常用于自编码器的解码器部分以重建原始图像。

```python
from keras.layers import Conv2DTranspose
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq59.png)

`Conv2DTranspose`(*filters , kernel_size , strides, padding*)

参数与 `Conv2D()` 中的相同。

**UpSampling2D** 是使用最近邻或双线性上采样对图像进行放大。它用于生成模型。

```python
from keras.layers import UpSampling2D
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq60.png)

`UpSampling2D`(*size, data_format, interpolation*)

| *size:* | 行和列的上采样因子 |
| *data_format:* | 字符串，表示 *channels_last* 或 channels_first |
| *interpolation* | 方法，如 *nearest、area、bilinear、bicubic、Gaussian*。 |

#### 3. (iii)

**池化层**通过总结特征图区域中存在的特征来减少卷积层产生的特征图的维度。实际上，它用单个输出替换输入中的每个块。总结可以是最大值或平均值的形式。进一步的操作应用于这些总结后的特征。它通过减少特征图的维度来减少需要学习的参数数量。池化层添加在卷积层之后。

不同的池化层有用于一维和二维数据的 `MaxPooling1D`、`MaxPooling2D`、`AveragePooling1D`、`AveragePooling2D`。

```python
from keras.layers import MaxPooling2D
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq61.png)

`MaxPooling2D`(*pool_size, strides, padding*)

`pool_size:` 池化窗口大小。

`strides, padding` 与 `Conv2D` 中的相同。

#### 4. (iv)

**循环层：** 输入包括输入数据和该层先前计算的输出。不同的循环层有 `SimpleRNN`、`LSTM`、`GRU`。这些层用于自然语言处理和时间序列数据分析。

```python
from keras.layers import SimpleRNN
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq62.png)

`SimpleRNN`(*units,activation, use_bias, kernel_initializer,*
*recurent_initializer, bias_initializer*)

| *units:* | 输出空间的维度。 |
| *activation* | 函数。默认为 tanh。 |
| *use_bias:* | 是否使用偏置向量。 |
| *kernel_initializer:* | 核矩阵的初始化器。 |
| *recurent_initializer:* | 循环核权重矩阵的初始化器。 |
| *bias_initializer:* | 偏置向量的初始化器。 |

`LSTM`、`GRU` 网络解决了 `SimpleRNN` 面临的梯度消失问题。

```python
from keras.layers import LSTM, GRU
```



![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq63.png)

`LSTM(units, activation, use_bias, kernel_initializer, recurent_initializer, bias_initializer, recurrent_activation)`

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq64.png)

`GRU(units, activation, use_bias, kernel_initializer, recurent_initializer, bias_initializer, recurrent_activation)`

`recurent_activation`：在循环步骤中使用的激活函数。

所有其他参数与 `SimpleRNN()` 中的相同。

5.  (v)

**展平层**将多维输入张量转换为一维张量。当从卷积层过渡到全连接层时使用它。

```python
from keras.layers import Flatten
Flatten()
```

6.  (vi)

**Dropout 层：** 在训练过程中，该层的一部分神经元会被随机失活。这是一种正则化技术，用于防止模型过拟合，尤其适用于小型数据集。它用于隐藏层之间。

```python
from keras.layers import Dropout
```

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq65.png)

`Dropout(rate)`

`rate`—要丢弃的输入单元的比例。该值介于 0 和 1 之间。

**向神经网络添加层**

使用 `add()` 方法向模型添加层。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq66.png)

`model.add(layer)`

### 14.5.3 模型上的方法

Keras 在模型上提供以下方法，以获取模型信息。

| 方法 | 描述 |
| :--- | :--- |
| `model.layers()` | 返回模型的层列表。 |
| `model.summary()` | 返回关于层和参数的信息。 |
| `model.get_weights()` | 以 NumPy 数组形式返回所有权重张量的列表。 |
| `model.get_config()` | 以字典对象形式返回模型配置。 |
| `model.outputs()` | 返回所有输出张量的列表。 |
| `model.inputs()` | 返回模型的输入张量列表。 |
| `model.to_json()` | 将模型表示为 JSON 字符串。 |

### 14.5.4 模型编译

定义模型架构后，在训练之前必须编译模型。此函数通过指定优化器、损失函数、评估指标等来配置学习过程。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq67.png)

`model.compile(loss, metrics, optimizer)`

| 参数 | 描述 |
| :--- | :--- |
| `loss` | 计算学习过程中误差的函数。<br> 对于回归：`mean_squared_error`、`mean_absolute_error`、`mean_squared_logarithmic_error`。<br> 对于分类：二元分类使用 `binary_crossentropy`，多类分类使用 `categorical_crossentropy`。 |
| `metrics` | 用于评估模型性能。不同的指标有 `accuracy`、`binary_accuracy`、`categorical_accuracy`。 |
| `optimizer` | 调整模型权重以优化损失函数。不同的优化器有 `adam`、`rmsprop`、`sgd`、`adagrad` 等。 |

### 14.5.5 模型训练

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq68.png)

`model.fit(xtrain, ytrain, epochs, batch_size, validation_data, validation_split, callbacks, verbose)`

| 参数 | 描述 |
| :--- | :--- |
| `xtrain, ytrain` | 用作训练数据的 NumPy 数组。 |
| `epochs` | 算法遍历整个数据集的次数。 |
| `batch_size` | 一个批次中的训练样本数量。 |
| `validation_data` | 每个 epoch 后用于评估模型损失的数据。 |
| `validation_split` | 用于验证的数据比例。 |
| `callbacks` | 在训练期间执行的特殊函数。它有助于可视化训练进度-检查点、调试代码、生成日志等。 |
| `verbose` | 训练过程中神经网络的输出。0-静默，1-进度条，2-每个 epoch 一行。 |

### 14.5.6 模型评估

模型在未见过的数据上进行评估，以测试模型的泛化能力。它估计模型的总体准确性。Keras 提供 `evaluate()` 方法。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq69.png)

`model.evaluate(xtest, ytest, batch_size, steps, verbose)`

| 参数 | 描述 |
| :--- | :--- |
| `xtest, ytest` | 用于评估模型的未见过数据。 |
| `steps` | 完成评估前的步数。其他参数与 `fit()` 方法中的相同。 |

### 14.5.7 模型预测

一旦模型构建完成，就可以用于对给定输入进行预测。输入向量作为参数传递给返回预测结果的函数。

![$$\boxed {\textbf{语法}}$$](img/547372_1_En_14_Chapter_TeX_IEq70.png)

`model.predict(xtest, batch_size, steps, callbacks, verbose)`

| 参数 | 描述 |
| :--- | :--- |
| `xtest` | 用于预测的样本。其他参数与 `fit()` 方法中的相同。 |

## 14.6 自编码器

自编码器是一种用于无监督学习的神经网络。它将输入数据进行非线性变换，转换为低维表示。它由三部分组成——编码器、编码数据和解码器。编码器将输入数据压缩为编码表示，解码器解压缩编码数据以重构原始输入。编码数据是输入数据的压缩表示。它通常用于降维。自编码器的应用包括：

- 降维，
- 图像去噪，
- 图像生成，
- 图像相似性，
- 异常检测，
- 缺失值填充等。

## 14.7 案例研究

### 14.7.1 波士顿房价数据集上的回归模型

这是 Keras 中的一个内置数据集，包含波士顿市周边房屋的 13 个属性。构建一个回归模型，根据特征值预测房屋价格。

- 加载内置数据集。

```python
from keras.datasets import boston_housing
(xtrain, ytrain), (xtest, ytest) = boston_housing.load_data()
print(xtrain.shape, xtest.shape, ytrain.shape, ytest.shape)
```

**输出**

```
Downloading data from https://storage.googleapis.com/tensorflow/tf-keras-datasets/boston_housing.npz
57026/57026 [==============================] - 0s 0us/step
(404, 13) (102, 13) (404,) (102,)
```

- 数据探索。

(i) 查找特征数量并显示样本目标值。

```python
print('Number of features : ', num_features)
print('Sample Target values: ', ytrain[:4])
```

**输出**

```
Number of features: 13
Sample Target values: [15.2 42.3 50. 21.1]
```

(ii) 显示样本训练和测试数据。

```python
print('Train data:\n', xtrain[0])
print('Test data:\n', xtest[0])
```

**输出**

```
Train data:
   [   1.23247   0.   8.14    0.    0.538   6.142   91.7   3.9769
```



### 14.7.1 用于回归的深度神经网络

测试数据：

```
[   18.0846   0.    18.1    0.    0.679    6.434   100.   1.8347
            24.    666.    20.2   27.25    29.05   ]
```

(iii)

特征缩放使用 `StandardScaler` 完成，因为特征的取值范围各不相同。

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
scaler.fit(xtrain)
xtrain_scaled = scaler.transform(xtrain)
xtest_scaled = scaler.transform(xtest)
print('xtrain scaled:\n',xtrain_scaled[0],'\n xtest scaled:\n',
   xtest_scaled[0])
```

**输出**

```
xtrain scaled:
   [-0.27224633 -0.48361547 -0.43576161 -0.25683275
      -0.1652266 -0.1764426 0.81306188 0.1166983
      -0.62624905 -0.59517003 1.14850044
      0.448077130.8252202]
xtest scaled:
   [ 1.55369355 -0.48361547 1.0283258 -0.25683275
      1.03838067 0.23545815 1.11048828 -0.93976936
      1.67588577 1.5652875 0.78447637 -3.48459553
      2.25092074]
```

**注意：** 由于内置数据集已经过清洗和向量化，因此不需要太多预处理。

*   定义模型架构

定义一个由多个密集层堆叠而成的序列模型。输入层包含输入维度以及其他参数。输出层只有一个密集单元，没有激活函数，因为该模型用于回归任务。该架构包含四个隐藏层。

```python
num_features = len( xtrain[1] )
from keras.models import Sequential
from keras.layers import Dense

reg_model = Sequential()
reg_model.add(Dense(100, input_dim= num_features,
   activation='relu'))
reg_model.add(Dense(80, activation='relu'))
reg_model.add(Dense(50, activation='relu'))
reg_model.add(Dense(20, activation='relu'))
reg_model.add(Dense(10, activation='relu'))
reg_model.add(Dense(1))
print('Model summary:\n')
reg_model.summary()
```

**输出**

```
Model summary:
Model: "sequential"
| Layer (type) | Output shape | Param # |
| dense (Dense) | (None, 100) | 1400 |
| dense_1 (Dense) | (None, 80) | 8080 |
| dense_2 (Dense) | (None, 50) | 4050 |
| dense_3 (Dense) | (None, 20) | 1020 |
| dense_4 (Dense) | (None, 10) | 210 |
| dense_5 (Dense) | (None, 1) | 11 |
Total params: 14,771
Trainable params: 14,771
Non-trainable params: 0
```

*   编译并拟合模型。

通过指定以下参数来编译模型：

`adam` 优化器，

`mse` 作为损失函数和评估指标

损失函数用于优化模型，评估指标用于评估模型性能。其他损失函数包括 `MeanAbsoluteError`、`MeanSquaredLogarithmicError`。通常，回归任务使用相同的函数作为损失和评估指标。模型训练 50 个周期。

```python
reg_model.compile(loss= "mse" , optimizer="adam",
         metrics=["mean_squared_error"])
reg_hist = reg_model.fit(xtrain_scaled, ytrain,
         epochs=50,batch_size = 64, validation_data=
         (xtest_scaled, ytest),shuffle=True, verbose=0)
```

*   使用折线图可视化训练集和测试集上的模型性能。

```python
import matplotlib.pyplot as plt
plt.plot(range(50),reg_hist.history['loss'],
         label='Train', marker='*')
plt.plot(range(50),reg_hist.history['val_loss'], label='Test')
plt.title('Regression Model Performance on Train and Test sets')
plt.xlabel('Epochs')
plt.ylabel('Loss')
plt.legend()
plt.show()
```

**输出**

![一张损失与周期关系的折线图。标题为“训练集和测试集上的回归模型性能”。图中绘制了测试集和训练集的两条凹形下降趋势线。两条曲线重叠，并在 0 到 5 个周期之间从 580 急剧下降到 10，之后保持稳定。数值为估计值。](img/547372_1_En_14_Figa_HTML.png)

### 14.7.2 用于乳腺癌分类的深度神经网络

乳腺癌数据集包含 30 个实值特征，用于描述乳腺肿块的特征，以及一个指示恶性或良性的诊断结果。以下代码构建了一个标准的深度神经网络，用于对肿瘤是恶性还是良性进行分类。

*   加载数据集

```python
import pandas as pd
data = pd.read_csv('/content/sample_data/Breast_cancer.csv')
print('Shape: ',data.shape)
print('Columns:\n', data.columns)
```

**输出**

```
Shape: (569, 33)
Columns:
   Index(['id', 'diagnosis', 'radius_mean', 'texture_mean',
      'perimeter_mean','area_mean', 'smoothness_mean',
      'compactness_mean', 'concavity_mean',
      'concave points_mean', 'symmetry_mean',
      'fractal_dimension_mean','radius_se','texture_se',
      'perimeter_se', 'area_se','smoothness_se', 'compactness_se',
      'concavity_se','concave points_se', 'symmetry_se',
      'fractal_dimension_se', 'radius_worst', 'texture_worst',
      'perimeter_worst', 'area_worst', 'smoothness_worst',
      'compactness_worst', 'concavity_worst',
      'concave points_worst', 'symmetry_worst',
      'fractal_dimension_worst', 'Unnamed: 32'], dtype='object')
```

*   移除无关属性-*id, Unnamed: 32*

```python
data.drop(['id','Unnamed: 32'], axis=1, inplace=True)
print(data.columns)
```

**输出**

```
Index(['diagnosis', 'radius_mean', 'texture_mean',
      'perimeter_mean',
   'area_mean', 'smoothness_mean', 'compactness_mean'
      'concavity_mean',
   'concave points_mean', 'symmetry_mean',
      'fractal_dimension_mean',
   'radius_se', 'texture_se', 'perimeter_se', 'area_se',
   'smoothness_se','compactness_se', 'concavity_se', 'concave
   points_se', 'symmetry_se','fractal_dimension_se',
      'radius_worst', 'texture_worst','perimeter_worst',
      'area_worst', 'smoothness_worst',
   'compactness_worst', 'concavity_worst',
      'concave points_worst',
   'symmetry_worst', 'fractal_dimension_worst'],dtype='object')
```

*   创建特征矩阵 `x` 和目标向量 `y`。

```python
x = data.drop('diagnosis', axis=1)
y = data['diagnosis']
print('First row of feature matrix :\n',x[:1] )
```

**输出**

```
First row of feature matrix :
   radius_mean texture_mean perimeter_mean area_mean
      smoothness_mean
   0   17.99   10.38    122.8    1001.0    0.1184
   compactness_mean concavity_mean concave points_mean
      symmetry_mean
   0    0.2776    0.3001    0.1471   0.2419
   fractal_dimension_mean ... radius_worst texture_worst
      perimeter_worst
   0    0.07871    ...    25.38    17.33    184.6
   area_worst smoothness_worst compactness_worst
      concavity_worst
   0    2019.0    0.1622    0.6656    0.7119
   concave points_worst symmetry_worst
      fractal_dimension_worst
   0    0.2654    0.4601    0.1189
```



![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq99.png)

由于特征值范围各不相同，让我们对特征矩阵进行归一化处理。

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()

x_scaled = scaler.fit_transform(x)
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq100.png)

显示样本目标值。

```python
print('Sample target values :![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq101.png)n',y[:5])
```

**输出**

```
Sample target values:

0   M

1   M

2   M

3   M

4   M

Name: diagnosis, dtype: object
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq102.png)

由于目标标签是字符串，使用 `LabelEncoder` 将其转换为数值。

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()

y = le.fit_transform(y)

print('Target values after transformation : ', y[:5])
```

**输出**

```
Target values after transformation: [1 1 1 1 1]
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq103.png)

创建训练集和测试集以供模型使用。

```python
from sklearn.model_selection import train_test_split

xtrain, xtest, ytrain, ytest = train_test_split(x_scaled,
         y, test_size=0.2, random_state=40)

print(xtrain.shape, xtest.shape, ytrain.shape, ytest.shape)
```

**输出**

```
(455, 30) (114, 30) (455,) (114,)
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq104.png)

定义包含全连接层的神经网络架构。

```python
from keras.models import Sequential

from keras.layers import Dense, Dropout

model = Sequential()

model.add(Dense(100, input_dim=xtrain.shape[1],
         activation= 'relu'))

model.add(Dense(80, activation= 'relu'))

model.add(Dropout(0.25))

model.add(Dense(50, activation= 'relu'))

model.add(Dense(30, activation= 'relu'))

model.add(Dropout(0.25))

model.add(Dense(10, activation= 'relu'))

model.add(Dense(1, activation= 'sigmoid'))
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq105.png)

编译并训练模型。

```python
model.compile(optimizer='adam', loss='binary_crossentropy',
         metrics=['accuracy'])

hist = model.fit(xtrain,ytrain, epochs=10, batch_size=64,
         verbose=2 , shuffle=True )
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq106.png)

绘制训练准确率曲线。

```python
import matplotlib.pyplot as plt

plt.plot(range(10), hist.history['accuracy'], marker='*')

plt.title('Train Accuracy ')

plt.xlabel('Epochs')

plt.ylabel(' Accuracy')

plt.show()
```

**输出**    ![](img/547372_1_En_14_Figb_HTML.png)

一张准确率与轮次关系的折线图，标题为“训练准确率”。一条线从 (0, 0.70) 开始，以斜率上升至 (1, 0.90)，进一步上升至峰值 (8, 0.95)，然后结束。数据为近似值。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq107.png)

在测试集上评估模型。

```python
test_eval = model.evaluate(xtest, ytest, verbose=0)

print('Loss on test data :',round(test_eval[0],4),
   '![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq108.png)n Accuracy on test data: ', round(test_eval[1]*100,2))
```

**输出**

```
Loss on test data : 0.1426

Accuracy on test data: 95.61
```

### 14.7.3 图像分类模型

使用包含瑜伽体式的图像数据集构建了一个分类模型，该数据集包含流行的五种体式：女神式、平板式、下犬式、树式和战士式。以下代码构建了一个预测模型。

```python
#To deal with corrupted images, use the following code
   # before model fit
from PIL import ImageFile
ImageFile.LOAD_TRUNCATED_IMAGES = True
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq109.png)

从包含图像的目录结构中加载数据集。

```python
from keras.preprocessing.image import ImageDataGenerator

data_gen = ImageDataGenerator()

train_data = data_gen.flow_from_directory
   (directory= '/content/Yoga_DATASET/TRAIN' ,
   target_size=(180,180),class_mode='categorical',
   batch_size=32, shuffle=True)

test_data = data_gen.flow_from_directory
   (directory= '/content/Yoga_DATASET/TEST' ,
   target_size=(180,180), class_mode='categorical',
   batch_size=32, shuffle=True)
```

**输出**

```
Found 1081 images belonging to 5 classes.

Found 470 images belonging to 5 classes.
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq110.png)

数据探索与预处理

(i)

检查图像尺寸和类别标签。

```python
print('Image shape: ',train_data.image_shape)

print('Class Indices: ',train_data.class_indices)
```

**输出**

```
Image shape: (180, 180, 3)

Class Indices: {'downdog': 0, 'goddess': 1, 'plank': 2, 'tree':
         3, 'warrior2': 4}
```

(ii)

显示一张样本图像。

```python
import matplotlib.pyplot as plt

print('File Names : ',train_data.filenames[:2])

print('Display Image')

plt.imshow(plt.imread(train_data.filepaths[10]))

plt.show()
```

**输出**

```
File Names : ['downdog/00000128.jpg',
            'downdog/00000129.jpg']

Display Image    ![](img/547372_1_En_14_Figc_HTML.png)
```

一张模拟图包含一张女性做瑜伽体式的照片，她弯腰形成一个倒 V 形。一只狗在她左边附近躺着。Y 轴从 0 到 800，增量为 200，X 轴从 0 到 1200，增量为 200。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq111.png)

*图像分类的模型构建*

定义一个卷积神经网络，包含两个由卷积层、池化层和 Dropout 层组成的模块，后接全连接层。

```python
from keras.models import Sequential

from keras.layers import Conv2D, MaxPooling2D, Flatten,
         Dense, Dropout

model= Sequential()

model.add(Conv2D(32,5, activation ='relu', input_shape=(180,180,3)))

model.add(Conv2D(32,5, activation ='relu'))

model.add(MaxPooling2D(pool_size=(2,2)))

model.add(Dropout(0.2))

model.add(Conv2D(64,3, activation ='relu'))

model.add(Conv2D(64,3, activation ='relu'))

model.add(MaxPooling2D(pool_size=(2,2)))

model.add(Dropout(0.2))

model.add(Flatten())

model.add(Dense(256,activation ='relu'))

model.add(Dense(128,activation ='relu'))

model.add(Dense(64,activation ='relu'))

model.add(Dense(5,activation ='softmax'))

model.summary()
```

**输出**

```
Model: "sequential_11"

| Layer (type) | Output shape | Param # |
| conv2d_44 (Conv2D) | (None, 176, 176, 32) | 2432 |
| conv2d_45 (Conv2D) | (None, 172, 172, 32) | 25632 |
| max_pooling2d_22 |    |    |
|    (MaxPooling2D) | (None, 86, 86, 32) | 0 |
| dropout_29 (Dropout) | (None, 86, 86, 32) | 0 |
| conv2d_46 (Conv2D) | (None, 84, 84, 64) | 18496 |
| conv2d_47 (Conv2D) | (None, 82, 82, 64) | 36928 |
| max_pooling2d_23 |    |    |
|    (MaxPooling2D) | (None, 41, 41, 64) | 0 |
| dropout_30 (Dropout) | (None, 41, 41, 64) | 0 |
| flatten_11 (Flatten) | (None, 107584) | 0 |
| dense_37 (Dense) | (None, 256) | 27541760 |
| dense_38 (Dense) | (None, 128) | 32896 |
| dense_39 (Dense) | (None, 64) | 8256 |
| dense_40 (Dense) | (None, 5) | 325 |

Total params: 27,666,725 Trainable params: 27,666,725 Non-trainable params: 0
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq112.png)

*编译并拟合模型*

使用 *rmsprop* 作为优化器，*accuracy* 作为性能指标。损失函数是 *categorical_crossentropy*，因为这是一个多分类任务。`fit()` 函数在 20 个轮次中，为训练集和验证集分别返回准确率和损失值。

```python
model.compile(optimizer='rmsprop', loss='categorical_
         crossentropy', metrics=['accuracy'])

hist = model.fit(train_data,
         validation_data=test_data,epochs=20, verbose=0)
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq113.png)

*可视化模型性能*

使用折线图可视化训练数据和验证数据的准确率。



plt.plot(range(10), hist.history['accuracy'],
         label='准确率', marker='*')
plt.plot(range(10), hist.history['val_accuracy'],
         label='验证准确率')
plt.title('训练与验证准确率对比')
plt.xlabel('轮次')
plt.ylabel('准确率')
plt.legend()
plt.show()

**输出**    ![](img/547372_1_En_14_Figd_HTML.png)

一张准确率随轮次变化的折线图。标题为“训练与验证准确率对比”。图中绘制了准确率和验证准确率两条上升趋势线。准确率曲线从 (0, 0.21) 上升至 (7, 0.95)。验证准确率从 (0, 0.25) 上升至 (7, 0.5)。数值为估算值。

### 14.7.4 文本数据分类

Quora 是一个人们可以提问并相互学习的平台。问题是一段包含一行或多行的文本。任务是将问题分类为是否真诚。

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq114.png)

*加载训练数据集*

数据集包含问题 ID、问题文本和目标标签。

```python
import pandas as pd

raw_train_data = pd.read_csv('/content/drive/MyDrive/Python Book/Chap 13
      ML & DL packages/Datasets/Text datasets/lstm_data/
      Quora_train.csv', encoding='latin-1')
print('Train data shape :',raw_train_data.shape)
print('Train data columns :',raw_train_data.columns)
print('Sample Train data :![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq115.png)n',raw_train_data
      [['question_text', 'target']].head())
```

**输出**

```
Train data shape : (1306122, 3)
Train data columns : Index(['qid', 'question_text', 'target'], dtype='object')
Sample Train data :
question_text target
| 0 | How did Quebec nationalists see their province | 0 |
| 1 | Do you have an adopted dog, how would you enco | 0 |
| 2 | Why does velocity affect time? Does velocity a | 0 |
| 3 | How did Otto von Guericke used the Magdeburg h | 0 |
| 4 | Can I convert montra helicon D to a mountain b | 0 |
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq116.png)

*加载测试数据集*

数据集包含问题 ID 和问题文本。

```python
raw_test_data = pd.read_csv('/content/Text
   datasets/lstm_data/Quora_test.csv', encoding='latin-1')
print('Test data shape :',raw_test_data.shape)
print('Test data columns : ',raw_test_data.columns)
print('Sample Test data :![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq117.png)n', raw_test_data.head())
```

**输出**

```
Test data shape : (375806, 2)
Test data columns : Index(['qid', 'question_text'], dtype='object')
Sample Test data :
|   | qid | question_text |
| 0 | 0000163e3ea7c7a74cd7 | Why do so many women become |
|   |   | so rude and arroga... |
| 1 | 00002bd4fb5d505b9161 | When should I apply for RV |
|   |   | college of engineer... |
| 2 | 00007756b4a147d2b0b3 | What is it really like to be |
|   |   | a nurse practitio... |
| 3 | 000086e4b7e1c7146103 | Who are entrepreneurs? |
| 4 | 0000c4c3fbe8785a3090 | Is education really making |
|   |   | good people nowadays? |
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq118.png)

统计每个标签的数量

```python
import numpy as np
num_labels = np.unique(raw_train_data['target'],
   return_counts=True)
print('Target Labels and their counts : ',num_labels)
```

```
Target Labels and their counts: (array([0, 1]),
   array([1225312, 80810]))
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq119.png)

使用 `tokenizer()` 函数将文本转换为数字，并在文本语料库上进行拟合。

```python
# tokenization
max_words=10000
from keras.preprocessing.text import Tokenizer
tokens = Tokenizer(num_words = max_words)
tokens.fit_on_texts(raw_train_data.question_text)
print('No. of documents : ',tokens.document_count)
print('No. of word Indices : ',len(tokens.word_index))
```

**输出**

```
No. of documents: 1306122
No. of word Indices: 222186
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq120.png)

显示示例词元及其词索引

```python
print('First review : ',raw_train_data.question_text[0])
print('Word index of Quebec, province : ',tokens.word_index
      ['quebec'], tokens.word_index['province'])
```

**输出**

```
First review: How did Quebec nationalists see their province
         as a nation in the 1960s?
Word index of Quebec, province: 6683 6107
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq121.png)

在训练数据上应用 `fit_on_texts()` 方法后，将文本转换为序列。

```python
xtrain = tokens.texts_to_sequences(raw_train_data.
         question_text)
print('After converting text to sequence vector : ![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq122.png)n',xtrain[0],
         '![$$\backslash $$](img/547372_1_En_14_Chapter_TeX_IEq123.png)n',xtrain[1])
```

**输出**

```
After converting text to sequence vector:
   [9, 48, 6683, 7219, 158, 55, 6107, 36, 4, 1206, 6, 1, 8333]
   [11, 14, 24, 29, 3864, 498, 9, 35, 14, 3672, 37, 5, 3089, 10, 44, 1846]
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq124.png)

由于序列向量长度不一，使用填充技术将其转换为固定长度。

```python
max_len = 150
from tensorflow.keras.preprocessing.sequence import
         pad_sequences
xtrain_pad = pad_sequences(xtrain, maxlen = max_len)
print('Length of sequence vector before padding: ',
         len(xtrain[0]))
print('Length of sequence vector after padding: ',
         len(xtrain_pad[0]))
```

**输出**

```
Length of sequence vector before padding: 13
Length of sequence vector after padding: 150
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq125.png)

对测试数据执行序列化和填充

```python
xtest = tokens.texts_to_sequences(raw_test_data.question_text)
xtest_pad = pad_sequences(xtest, maxlen = max_len)
print('Length of sequence vector before padding : ',len(xtest[0]))
print('Length of sequence vector after padding :
         ',len(xtest_pad[0]))
```

**输出**

```
Length of sequence vector before padding: 21
Length of sequence vector after padding: 150
```

```python
print('Shapes of train & test data : ',xtrain_pad.shape,
   xtest_pad.shape)
```

**输出**

```
Shapes of train & test data: (1306122, 150) (375806, 150)
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq126.png)

创建目标标签列表

```python
labels = list(raw_train_data.target.unique())
print('Target labels : ',labels)
```

**输出**

```
Target labels: [0, 1]
```

![$$\bullet $$](img/547372_1_En_14_Chapter_TeX_IEq127.png)

模型构建

1.  1.

    *LSTM 模型*

    创建一个包含嵌入层、LSTM 层和全连接层的序列模型。第一层是嵌入层，它将每个词元表示为一个向量。

    ```python
    from keras.models import Sequential
    from keras.layers import Embedding, LSTM, Dense
    embedding_size=100
    model = Sequential()
    model.add(Embedding(input_dim = max_words,
       input_length= max_len, output_dim =embedding_size ))
    model.add(LSTM(10, return_sequences=False))
    model.add(Dense(1, activation='sigmoid'))
    model.summary()
    ```

    **输出**

    ```
    Model: "sequential"
    | Layer (type) | Output shape | Param # |
    | embedding (Embedding) | (None, 150, 100) | 1000000 |
    | lstm (LSTM) | (None, 10) | 4440 |
    | dense (Dense) | (None, 1) | 11 |
    Total params: 1,004,451
    Trainable params: 1,004,451
    Non-trainable params: 0
    ```

    ```python
    print('Labels : ',raw_train_data.target.unique())
    ```

    **输出**

    ```
    Labels : [0 1]
    ```

    这是一个二分类任务。在 `compile()` 函数中使用 `binary_crossentropy` 作为损失函数，`accuracy` 作为评估指标。然后训练模型 3 个轮次。

    ```python
    ytrain = raw_train_data['target']
    model.compile(optimizer='adam', loss='binary_
             crossentropy', metrics=['accuracy'])
    ```



# 15. Python 多任务处理

A. Lakshmi Muddana 和 Sandhya Vinayakam

印度海得拉巴甘地技术与管理学院（GITAM）计算机科学与工程系

A. Lakshmi Muddana（通讯作者）
邮箱：`kapoor@anebooks.com`

Sandhya Vinayakam
邮箱：`sunil@anebooks.com`

## 15.1 简介

进程是正在执行的程序实例。在多任务系统中，多个进程同时执行。每个进程可能处于以下任何状态：

*   **就绪：** 刚创建，准备执行。
*   **运行：** 当前正由处理器执行。
*   **等待/阻塞：** 等待分配资源或等待输入/输出。
*   **挂起：** 由于资源不足，进程被移至辅助存储器。
*   **暂停** 因为其他进程被调度执行。
*   **终止：** 进程执行完毕。

操作系统必须了解系统中所有进程的状态，以便有效利用系统资源。每个进程的信息保存在一个称为 `PCB`（进程控制块）的数据结构中。`PCB` 包含进程 ID、进程状态、程序计数器、主存分配以及分配给该进程的其他资源（如输入/输出设备、磁盘等）。在多任务系统中，多个任务或进程同时执行。处理器必须在进程/线程之间切换，以有效利用系统资源。

这是通过将进程的当前状态保存在 `PCB` 中来实现的，以便进程稍后可以恢复执行。多任务可以通过并发和并行来实现。

1.  **并发：** 多个任务可以在重叠的时间段内启动、执行和完成。对于单核 CPU，系统通过在任务之间执行上下文切换来推进。处理器在任何时间点只执行一个任务，但看起来像是多个任务在执行。
2.  **并行：** 多个任务实际上同时运行。这样做需要 CPU 中的多个核心或多个 CPU。在并行处理中，至少有两个任务同时执行。

并发和并行机制能有效利用系统资源并加速执行。多个任务可以通过以下方式执行：

*   **既非并发也非并行：** 任何时间只有一个任务在执行。一个任务在下一个任务启动前完全执行完毕。这意味着任务的执行是严格顺序的。
*   **并发但非并行：** 多个任务在进行中，但在任何时刻只有一个任务由处理器执行。处理器在任务之间切换以完成执行。
*   **并行但非并发：** 一个任务被分解为子任务，由多个 CPU 核心同时运行。
*   **并发且并行：** 多个任务在 CPU 的多个核心或多个 CPU 上同时执行。每个任务也可以分解为子任务，这些子任务也并行执行。

Python 提供了使用以下方式实现并发和并行的构造：

1.  多线程。
2.  多进程。

## 15.2 多线程

一个进程可以被分割成称为线程的子任务。线程是可以独立执行的指令序列。一个进程可以包含多个可以被激活并并行执行的线程。线程可以根据需求被抢占和中断。

---

### 模型训练与预测

```python
hist = model.fit(xtrain_pad, ytrain, epochs=3,
                 validation_split=0.25)
```

### 模型预测

```python
pred = model.predict(xtest_pad)
pred_test_y = (pred > 0.35).astype(int)
submited = pd.read_csv('/content/sample_data/sample_submission.csv')
submited['predicted'] = pd.DataFrame(pred_test_y)
submited.head()
```

**输出**

```
11744/11744 [==============================] - 42s 4ms/step
```

|    | qid                  | 真实值 | 预测值 |
|----|----------------------|------------|-----------|
| 0  | 0000163e3ea7c7a74cd7 | 0          | 1         |
| 1  | 00002bd4fb5d505b9161 | 0          | 0         |
| 2  | 00007756b4a147d2b0b3 | 0          | 0         |
| 3  | 000086e4b7e1c7146103 | 0          | 0         |
| 4  | 0000c4c3fbe8785a3090 | 0          | 0         |

### GRU 模型

构建一个包含 `Embedding` 层、具有 10 个单元的 `GRU` 层和一个 `Dense` 层的序列模型。然后编译模型并训练 3 个周期。

```python
from keras.models import Sequential
from keras.layers import Embedding, GRU, Dense

embedding_size = 32
model = Sequential()
model.add(Embedding(input_dim=max_words,
                    input_length=max_len, output_dim=embedding_size))
model.add(GRU(10))
model.add(Dense(1, activation='sigmoid'))
model.compile(optimizer='adam', loss='binary_crossentropy',
              metrics=['accuracy'])

hist_gru = model.fit(xtrain_pad, ytrain, epochs=3,
                     validation_split=0.25)
```

### 简单 RNN 模型

```python
from keras.models import Sequential
from keras.layers import Embedding, SimpleRNN, Dense

embedding_size = 100
model = Sequential()
model.add(Embedding(input_dim=max_words,
                    input_length=max_len, output_dim=embedding_size))
model.add(SimpleRNN(10))
model.add(Dense(1, activation='sigmoid'))
model.compile(optimizer='adam', loss='binary_crossentropy',
              metrics=['accuracy'])

hist_rnn = model.fit(xtrain_pad, ytrain, epochs=3,
                     validation_split=0.25)
```

### 性能比较

使用三个模型进行性能比较。

```python
performance = pd.DataFrame()
performance['Train_accuracy'] = [hist.history['accuracy'][-1],
                                 hist_gru.history['accuracy'][-1],
                                 hist_rnn.history['accuracy'][-1]]
performance['Validation_accuracy'] = [hist.history['val_accuracy'][-1],
                                      hist_gru.history['val_accuracy'][-1],
                                      hist_rnn.history['val_accuracy'][-1]]
performance.index = ['LSTM', 'GRU', 'RNN']
print(performance)
```

**输出**

|      | 训练准确率 | 验证准确率 |
|------|----------------|---------------------|
| LSTM | 0.9602         | 0.9556              |
| GRU  | 0.9591         | 0.9553              |
| RNN  | 0.9540         | 0.9504              |

© 作者 2024
A. L. Muddana, S. Vinayakam
*Python 数据科学*
[`doi.org/10.1007/978-3-031-52473-8_15`](https://doi.org/10.1007/978-3-031-52473-8_15)



在单核 CPU 系统中，多线程是通过调度 CPU 到不同线程来执行实现的。处理器执行`thread1`的几行代码，然后切换到`thread2`执行几行，接着再切换到另一个线程，如此往复。这个过程持续进行，直到进程的所有线程都完成。只有一个 CPU 通过在线程之间切换，在多个线程之间来回执行，这被称为上下文切换。在上下文切换期间，线程的状态在切换到另一个线程之前会被保存，以便稍后可以从同一点恢复执行。线程之间的切换速度非常快，以至于用户感觉 CPU 似乎同时执行所有线程，这被称为虚拟并行。Python 使用多线程来实现并发。

多线程使得一个进程的多个子任务能够同时执行。每个进程都有一个全局状态，该状态在其线程之间共享。这使得线程之间的通信变得简单高效。除了全局状态，每个线程还有自己的局部状态。

如果进程是 I/O 密集型的，并且花费大量时间等待输入/输出，那么多线程是一个完美的选择。例如，从文件访问数据、从互联网下载、休眠等都是 I/O 密集型任务。尽管一个进程中可以同时运行多个线程，但处理器在任何时间点只执行一个线程的代码。

### 线程的优势

- 使用多线程可以高效利用资源，因为线程共享资源和内存。
- 适用于创建响应迅速的应用程序。

### 缺点

- 管理多个线程存在开销，并且难以跟踪它们。
- 它增加了程序的复杂性，并使调试变得有些困难。

Python 提供了两个用于多线程的模块：`thread`和`threading`。

`thread`模块已被弃用。

`threading`是线程的高级实现。

### 创建线程的步骤

- 导入`threading`模块。
- 通过传递以下参数创建一个`threading`对象。
  - `target:` 构成线程的函数。
  - `args:` 目标函数的参数。
- 使用线程对象上的`start()`函数激活线程。
- 使用线程对象上的`join()`方法暂停主线程执行，直到线程完成执行。

### 线程对象上的方法

- `start():` 启动线程活动。它应该只被调用一次。如果多次调用，会返回错误。
- `run():` 表示线程的活动。
- `join():` 阻塞其他代码的执行，直到线程终止。

### 线程对象上的函数

- `activeCount():` 活动线程对象的数量。
- `currentThread():` 返回当前线程对象。
- `isDaemon():` 如果线程是守护线程，则返回 True。
- `isAlive():` 如果线程是活动的，则返回 True。

每个 Python 程序都是一个进程，它有一个称为`main`的线程。其他线程可以通过创建`threading`类的对象来生成。

### 示例：在一个简单函数上创建线程并激活它。

```python
import threading
import os

def fun1():
   print('\n We are in fun1')
   print('Process Id : ',os.getpid())
   print('Thread name : ',threading.current_thread().name)
   print('Thread Id : ',threading.get_ident())
   print('End of fun1')

if __name__=='__main__':
   print('We are in main function ')
   print('Thread name : ',threading.current_thread().name)
   print('Process Id of main : ',os.getpid())
   print('Thread Id : ',threading.get_ident())
   t1=threading.Thread(target=fun1)
   t1.start()
   t1.join()
   print('End of main')
```

**输出**

```
We are in main function
Thread name : MainThread
Process Id of main : 212
Thread Id : 140529785120640
We are in fun1
Process Id : 212
Thread name : Thread-11
Thread Id : 140529410037504
End of fun1
End of main
```

线程可以加速程序的执行，特别是当进程是 I/O 密集型任务时，比如访问文件数据。

### 示例：存在两个文件，分别包含学号、数学成绩和学号、Python 成绩。定义两个函数，从每个文件中读取成绩并找出最高分。这是一个 I/O 密集型任务，因为我们正在访问文件。

```python
import time

def read_file1(file_name):
   fd = open(file_name,'r')
   next(fd)
   high=0
   while True:
      line= fd.readline()
      if line=="":
         break
      r,m = line.split()
      m = int(m)
      if m>high:
         high=m
   print('Highest in Maths : ',high)
   fd.close()
   time.sleep(0.1)

def read_file2(file_name):
   fd = open(file_name,'r')
   next(fd)
   high=0
   #print(type(high))
   while True:
      line= fd.readline()
      if line=="":
         break
      r,m = line.split()
      m = int(m)
      if m>high:
         high=m
   print('Highest in Python : ',high)
   fd.close()
   time.sleep(0.1)
```

现在创建主函数，调用上述函数并测量执行过程所需的时间。

```python
if __name__ =="__main__":
   start=time.time()
   read_file1('/content/sample_data/maths.txt')
   read_file2('/content/sample_data/python.txt')
   end=time.time()
   print('Time Taken for execution : ',end-start)
```

**输出**

```
Highest in Maths : 92
Highest in Python : 91
Time Taken for execution : 0.2044222354888916
```

现在使用多线程执行相同的程序。创建两个线程，每个函数一个，并测量所需时间。

```python
import threading

if __name__ =="__main__":
   start=time.time()
      t1=threading.Thread(target=read_file1,args=
         ('/content/sample_data/maths.txt',))
      t2=threading.Thread(target=read_file2,args=
         ('/content/sample_data/python.txt',))
   t1.start()
   t2.start()
   t1.join()
   t2.join()
   end=time.time()
   print('Time Taken for execution : ',end-start)
```

**输出**

```
Highest in Maths : 92
Highest in Python : 91
Time Taken for execution : 0.10691332817077637
```

**注意：** 使用多线程（两个线程）执行进程的时间几乎是不使用多线程所用时间的一半。

进程的线程共享主线程的数据。当多个线程同时访问共享数据时，不同线程的操作可能会交错，结果可能不符合预期。*临界区*是访问或修改共享数据的进程代码片段。临界区中的操作必须作为原子操作执行。否则，操作的结果可能不正确。

多线程应用程序可能面临以下问题：

1. (i)



*竞态条件*发生在两个或多个进程同时访问或修改临界区中的数据时。

2.  (ii)

    *死锁*发生在不同的线程或进程试图获取资源时。每个线程都持有一个资源，并等待另一个线程/进程持有的资源。由于它在等待另一个进程持有的资源，因此没有人有机会获得资源。

### 15.2.1 线程同步

`threading` 模块提供了一个 `Lock` 对象用于线程同步，以处理竞态条件、死锁和其他基于多线程的问题。想要访问共享数据的线程必须在访问资源之前获取锁，并在对共享数据的操作完成后释放锁。当资源的状态被锁定时，其他进程无法访问该资源，必须等待锁被释放。

`Lock` 需要从 `threading` 类中导入。

```python
from threading import Lock
```

**示例：** `x` 是一个全局列表对象，进程的线程可以访问它。创建了两个线程。第一个线程以 10 为步长追加从 0 到 50 的值，第二个线程以 10 为步长追加从 500 到 550 的值。这两个线程的执行可能会交错，线程可能以任何顺序追加值。

```python
import threading
import time

x=[]

def fun1():
   global x
   for i in range(0,50,10):
      print('fun1 is updating ', end=' ')
      x.append(i)
      print(x)
      time.sleep(0.01)

def fun2():
   global x
   for i in range(500,550,10):
      print('fun2 is updating ', end=' ')
      x.append(i)
      print(x)
      time.sleep(0.01)

if __name__ =="__main__":
      t1 = threading.Thread(target=fun1)
      t2 = threading.Thread(target=fun2)
      t1.start()
      t2.start()
      t1.join()
      t2.join()
      print('Final list : ',x)
```

**输出**

```
fun1 is updating   [0]
fun2 is updating   [0, 500]
fun1 is updating   [0, 500, 10]
fun2 is updating   [0, 500, 10, 510]
fun1 is updating   [0, 500, 10, 510, 20]
fun2 is updating   [0, 500, 10, 510, 20, 520]
fun1 is updating   [0, 500, 10, 510, 20, 520, 30]
fun2 is updating   [0, 500, 10, 510, 20, 520, 30, 530]
fun1 is updating   [0, 500, 10, 510, 20, 520, 30, 530, 40]
fun2 is updating   [0, 500, 10, 510, 20, 520, 30, 530, 40, 540]
Final list :    [0, 500, 10, 510, 20, 520, 30, 530, 40, 540]
```

如果线程在访问共享对象 `x` 时使用了 `Lock`，另一个线程会等待直到锁被释放。

这确保了列表对象中的值按顺序排列，如下所示。

**示例**

```python
import threading
import time

x=[]
lock = threading.Lock()

def fun1():
   global x
   lock.acquire()
   for i in range(0,50,10):
      print('fun1 is updating ', end=' ')
      x.append(i)
      print(x)
      time.sleep(0.01)
   lock.release()

def fun2():
   global x
   lock.acquire()
   for i in range(500,550,10):
      print('fun2 is updating ', end=' ')
      x.append(i)
      print(x)
      time.sleep(0.01)
   lock.release()

if __name__ =="__main__":
      t1 = threading.Thread(target=fun1)
      t2 = threading.Thread(target=fun2)
      t1.start()
      t2.start()
      t1.join()
      t2.join()
      print('Final list : ',x)
```

**输出**

```
fun1 is updating   [0]
fun1 is updating   [0, 10]
fun1 is updating   [0, 10, 20]
fun1 is updating   [0, 10, 20, 30]
fun1 is updating   [0, 10, 20, 30, 40]
fun2 is updating   [0, 10, 20, 30, 40, 500]
fun2 is updating   [0, 10, 20, 30, 40, 500, 510]
fun2 is updating   [0, 10, 20, 30, 40, 500, 510, 520]
fun2 is updating   [0, 10, 20, 30, 40, 500, 510, 520, 530]
fun2 is updating   [0, 10, 20, 30, 40, 500, 510, 520, 530, 540]
Final list :    [0, 10, 20, 30, 40, 500, 510, 520, 530, 540]
```

## 15.3 多进程

具有多核 CPU 的计算机系统正变得越来越普遍。因此，编写并行代码可以提高系统的性能。Python 提供了一个 `multi-processing` 模块来编写并行代码。多个不相关的进程可以通过 CPU 的不同核心或不同的 CPU 同时运行。操作系统单独调度每个进程，以便程序获得更大的系统资源份额。由于这些进程是独立的，它们不共享资源。每个进程都有自己的 Python 解释器实例、处理器、内存和其他资源来完成任务。不同的进程不能共享相同的全局变量，但如果需要，每个进程都会创建全局变量的副本。如果任务是 CPU 密集型的，并且机器具有多核或多处理器，那么多进程是最佳选择。多进程更高效，因为进程是并发运行的。Python 使用 `multi-processing` 模块实现并行性。

**多线程与多进程**

- 在多线程中，属于单个进程的多个线程可以同时运行。相比之下，多进程在不同的 CPU 核心或多个 CPU 上同时运行多个进程。
- 多线程用于实现并发。而多进程用于实现并行。
- 在多进程中，每个进程都获得一个新的 Python 解释器实例，因此有不同的 GIL（全局解释器锁）。相比之下，GIL 在任何时刻只能执行一个线程。因此，多线程可能不会有太大的性能提升。

Python 提供了一个 `multi-processing` 模块，包含用于实现多进程、进程间通信和数据共享的库。`multi-processing` 模块有一个 `Process` 类，用于创建新的进程对象。创建进程的步骤如下：

- 通过传递以下参数创建 `Process` 对象：
    - `target`—进程要执行的函数。
    - `args`—函数的参数。
- 使用进程对象上的 `start()` 方法启动进程。
- 使用进程对象上的 `join()` 方法等待进程完成。

**示例：** 一个程序包含计算三角形面积和圆形面积的函数。让我们用单进程和多进程执行它，看看执行时间的减少。

```python
def triangle(b,h):
   print('Triangle Process Id : ', os.getpid(), end=' ')
   print(' Area : ',0.5*b*h)
   time.sleep(0.1)

def circle(r):
   time.sleep(0.1)
   print('Circle Process Id : ', os.getpid(), end=' ')
   print(' Area : ',3.14*r*r)
```

1.  a.

    **使用单进程执行程序**

    ```python
    import time
    import os

    if __name__ == '__main__':
       print('Main Process Id : ', os.getpid())
       start= time.time()
       triangle(5,6)
       circle(5)
       end = time.time()
       print('Time taken with single process : ', end-start)
    ```

    **输出**

    ```
    Main Process Id : 473
    Triangle Process Id : 473 Area : 15.0
    Circle Process Id : 473 Area : 78.5
    Time taken with single process : 0.20311737060546875
    ```

2.  b.

    **使用两个进程执行程序**

    ```python
    import multiprocessing
    import time
    import os

    if __name__ == '__main__':
       print('Main Process Id : ', os.getpid())
       p1 = multiprocessing.Process(target=triangle, args=(5,6))
       p2 = multiprocessing.Process(target=circle, args=(5,))
       start= time.time()
       p1.start()
       p2.start()
       p1.join()
       p2.join()
       end = time.time()
       print('Time taken with two processes : ', end-start)
    ```

    **输出**



主进程 ID：473

三角形进程 ID：2665 面积：15.0

圆形进程 ID：2666 面积：78.5

使用两个进程所用时间：0.16042232513427734

执行时间显著减少。由于创建进程耗时很短，因此时间减少并非一半。

### 15.3.1 进程间通信

进程是独立的单元，每个进程拥有自己的系统资源，多个进程并行执行。但进程之间仍然可以相互通信。在 Python 中，进程间通信通过 `multi-processing` 模块的以下类实现：

- `Queue`
- `Pipe`
- `Manager`
- 共享内存

1.  (i)

    **Queue 类**

    `Queue` 是一种在多个进程间共享数据的高级机制。每个进程都可以将数据放入队列，也可以从队列中访问数据。该队列设计用于支持多个生产者（将数据放入队列）和多个消费者（从队列中取出数据）。它是一种双向数据流方法。这类似于 `queue` 模块中的 `Queue` 类，后者是一种先进先出（FIFO）数据结构。不同的进程可以使用 `get()` 和 `put()` 方法来添加或消费队列中的数据。此数据结构包含锁机制以避免竞态条件，用户无需担心同步问题。

    **示例：** 一个包含两个生产者和一个消费者进程的程序。这些进程使用队列对象进行通信。

    ```python
    from multiprocessing import Process, Queue
    import time

    def producer1(lst,q):
       for ele in lst:
          area=0.5*ele[0]*ele[1]
          print('put by Producer1 ', area)
          q.put(('Producer1 ',area))
          time.sleep(0.01)

    def producer2(lst,q):
       for ele in lst:
          area= ele[0]*ele[1]
          print('Put by Producer2 ', area)
          q.put(('Producer2 ',area))
          time.sleep(0.01)

    def consumer(q):
       time.sleep(0.2)
       while not q.empty():
          print('Consumed ',q.get())
          time.sleep(0.01)

    if __name__ == "__main__":
       lst=[(2,3),(5,6),(7,8)]
       q=Queue()
       p1 = Process(target=producer1, args=(lst,q))
       p2 = Process(target=producer2, args=(lst,q))
       p3 = Process(target=consumer, args=(q,))
       p1.start()
       p2.start()
       p3.start()
       p1.join()
       p2.join()
       p3.join()
    ```

    **输出**

    ```
    put by Producer1 3.0
    Put by Producer2 6
    put by Producer1 15.0
    Put by Producer2 30
    put by Producer1 28.0
    Put by Producer2 56
    Consumed ('Producer1 ', 3.0)
    Consumed ('Producer2 ', 6)
    Consumed ('Producer1 ', 15.0)
    Consumed ('Producer2 ', 30)
    Consumed ('Producer1 ', 28.0)
    Consumed ('Producer2 ', 56)
    ```

2.  (ii)

    **Pipe 类**

    `Pipe` 是两个进程之间的连接。它是一种低级机制，通常一个进程将数据发送到管道，另一个进程从管道中消费数据。创建管道会生成两个连接对象，代表两个端点。`send()` 和 `recv()` 方法用于从管道发送和接收数据。`Pipe` 是一种更简单、更高效的机制，可以在两个进程之间更快地共享数据。

    **示例：** 一个生产者和一个消费者使用 `Pipe` 对象进行通信。

    ```python
    from multiprocessing import Process, Pipe
    import time

    def producer(lst,end):
       for ele in lst:
          area=round(3.14*ele*ele,2)
          print('Sending ', area)
          end.send(area)
          time.sleep(0.01)

    def consumer(lst,end):
       while True:
          data = end.recv()
          if data==0:
             break
          print('Received ',data)
          time.sleep(0.1)

    if __name__ == "__main__":
       lst=[6,8,10,0]
       end1, end2 =Pipe()
       p1 = Process(target=producer, args=(lst,end1))
       p2 = Process(target=consumer, args=(lst,end2))
       p1.start()
       p2.start()
       p1.join()
       p2.join()
    ```

    **输出**

    ```
    Sending 113.04
    Received 113.04
    Sending 200.96
    Sending 314.0
    Sending 0.0
    Received 200.96
    Received 314.0
    ```

3.  (iii)

    **Manager 类**

    当程序启动时，服务器进程也随之启动。通过向服务器进程发送请求来创建一个新进程。服务器进程控制共享数据，并允许其他进程对其进行操作。`multi-processing` 模块的 `Manager` 类控制服务器进程。管理器对象创建共享数据，并在进程操作时更新它。共享数据可以包含字典、列表、`Array`、`Value`、`Queue` 等对象。

    **示例：** 三个进程使用 `Manager` 对象进行通信。

    ```python
    from multiprocessing import Process, Manager
    import time

    def add_process(pandavas, names):
       for name in names:
          print('Adding ', name)
          pandavas.append(name)

    def del_process(pandavas):
       time.sleep(0.2)
       print('deleting last element ', pandavas.pop())

    def display_process(pandavas):
       time.sleep(0.3)
       print('Displaying shared memory data :')
       for element in pandavas:
          print(element)

    if __name__ == '__main__':
       manager = Manager()
       pandavas = manager.list(['Duryodhan', 'Bheem'])
       names=['Arjun', 'Nakul', 'Sahadev']
       p1 = Process(target= add_process, args=(pandavas,names))
       p2 = Process(target=del_process, args=(pandavas,))
       p3 = Process(target=display_process, args=(pandavas,))
       p1.start()
       p2.start()
       p3.start()
       p1.join()
       p2.join()
       p3.join()
    ```

    **输出**

    ```
    Adding Arjun
    Adding Nakul
    Adding Sahadev
    deleting last element Sahadev
    Displaying shared memory data :
    Duryodhan
    Bheem
    Arjun
    Nakul
    ```

4.  (iv)

    **Array 和 Value 对象**

    `Ctypes` 是在多处理环境中进程间共享数据的一种机制。`multi-processing` 模块提供了 `Array` 和 `Value` 类，它们属于 ctypes，用于在进程间共享数组和值。

    **示例**

    ```python
    from multiprocessing import Process, Array, Value

    def power_2(a,v):
       for i in range(len(a)):
          a[i] = 2 ** i

    def sum_arr(a,v):
       v.value = sum(a)/len(a)

    if __name__ == '__main__':
       val = Value('d',0.0)
       arr = Array('i', range(5))
       p1 = Process(target= power_2, args=(arr,val))
       p2 = Process(target= sum_arr, args=(arr,val))
       p1.start()
       p2.start()
       p1.join()
       p2.join()
       print('Array elements : ',arr[:])
       print('Average of array elements : ',val.value)
    ```

    **输出**

    ```
    Array elements : [1, 2, 4, 8, 16]
    Average of array elements : 6.2
    ```

### 15.3.2 进程池

如果创建和销毁大量进程，使用 `Process` 类创建新进程会增加计算成本。相反，我们可以借助进程/线程池来创建并保持进程以备使用。

进程池是一个通用工作进程的集合，这些进程已准备好运行任务。这是一种比按需创建线程/进程更高效的方式，尤其是在需要大量进程/线程时。池中未使用的进程可以处于等待状态，而不消耗计算资源。



# Python 3.2 并发编程模块

Python 3.2 引入了 `concurrent.futures` 模块，该模块提供了创建线程池和进程池的构造。它是对 `threading` 和 `multiprocessing` 模块的抽象层。它使用 `ThreadPoolExecutor` 和 `ProcessPoolExecutor` 来管理进程池和线程池。

### 进程池的生命周期

1.  创建 `ProcessPoolExecutor` 对象。

    ```python
    pool = ProcessPoolExecutor(max_workers)
    ```

    `max_workers` 是池中最大进程数，默认值为 CPU 核心总数。

2.  使用 `map()` 或 `submit()` 提交任务。

    **`map()`**

    对可迭代对象中的每个元素应用函数。每个循环迭代使用一个进程。返回一个可用于访问结果的可迭代对象。

    **`submit()`**

    每个进程提交一个任务。返回一个 `future` 对象。在 `future` 对象上使用 `result()` 来访问结果。

3.  使用 `wait()` 或 `as_completed()` 等待结果。

4.  使用 `shutdown()` 方法关闭进程池。

### 示例

以下示例创建了一个包含 10 个进程的池，用于查找 2 到 20 之间的质数。

```python
from concurrent.futures import ProcessPoolExecutor
import time

def is_prime(n):
   for i in range(2, n):
      if n % i == 0:
         return n, 'Not prime'
   else:
      return n, 'Prime'

if __name__ == '__main__':
   start = time.time()
   pool = ProcessPoolExecutor(max_workers=10)
   result = pool.map(is_prime, range(2, 20))
   end = time.time()
   print('Time taken using process pool : ', end - start)
   for r in result:
      if r[1] == 'Prime':
         print(r, end=' ')
   pool.shutdown()
```

**输出**

```
Time taken using process pool : 0.08892011642456055
(2, 'Prime') (3, 'Prime') (5, 'Prime') (7, 'Prime') (11, 'Prime')
(13, 'Prime') (17, 'Prime') (19, 'Prime')
```

### 练习

1.  给定一个十进制数列表，编写函数查找其二进制、八进制等价形式。将数字、对应的二进制和八进制等价形式写入文件。使用多线程、多进程，并测量时间。
2.  编写一个程序，使用进程池查找集合中元素的除数。
3.  编写一个程序，使用多进程查找文件中单词的数量和英语文章。
4.  编写一个生产者函数生成 1 到 200 之间的完美数，以及一个消费者函数来显示它们。使用管道进行进程间通信。
5.  取一个全局列表对象。编写两个线程，一个用于插入 0 到 25 之间的奇数，另一个用于插入偶数。使用线程同步。

### 复习题

1.  (1) Python 中支持多线程的模块是？
    1.  (a) Multi-threading
    2.  (b) Threading
    3.  (c) Thread
    4.  (d) Threads
2.  (2) 以下哪个方法强制一个线程等待直到另一个线程完成？
    1.  (a) `start()`
    2.  (b) `pause()`
    3.  (c) `join()`
    4.  (d) `close()`
3.  (3) 以下哪个方法用于使用管道进行进程间通信？
    1.  (a) `insert()`
    2.  (b) `send()`
    3.  (c) `append()`
    4.  (d) `put()`
4.  (4) 以下哪个方法用于使用队列进行进程间通信？
    1.  (a) `insert()`
    2.  (b) `send()`
    3.  (c) `append()`
    4.  (d) `put()`
5.  (5) 以下哪个对象用于线程同步？
    1.  (a) Sync
    2.  (b) Lock
    3.  (c) Hold
    4.  (d) Pause
6.  (6) .................... 用于在单个处理器中执行多个活动。
    1.  (a) Multi-processing
    2.  (b) Multi-threading
    3.  (c) Both multi-processing and multi-threading
    4.  (d) None of the above
7.  (7) 用于将线程暂停一段时间的方法是。
    1.  (a) `sleep()`
    2.  (b) `pause()`
    3.  (c) `time()`
    4.  (d) `thread_sleep()`
8.  (8) Python 的 Threading 模块提供函数来实现并行性。
    True/False
9.  (9) 以下哪个方法不是 `Thread` 对象支持的方法？
    1.  (a) `start()`
    2.  (b) `run()`
    3.  (c) `join()`
    4.  (d) `getpid()`
10. (10) 进程池中的每个进程都被分配系统资源。
    True/False



# 索引

## A
- 向数据框添加列：175–176
- 向表格添加列：203, 206
- 向字典添加元素：141
- 向列表添加元素：75–77
- 向集合添加元素：120
- 向数据框添加行：179, 181
- 向表格添加行：204, 206

## 算法
- 聚类：313–319
- 决策树：258, 283, 288, 296, 298, 303
- 降维：263, 303, 304, 309, 312, 335, 342
- K-均值：306, 313
- KNN：283, 287, 303
- 线性回归：273–275, 279, 290
- 逻辑回归：282, 286
- 朴素贝叶斯：285, 290
- SVM：258, 284, 289, 294

## All 方法
- 列表：87
- 元组：104–105

## Any 方法
- 列表：87
- 元组：103

## 追加
- 向字典添加元素：141
- 向列表添加元素：75
- 文件：157–158
- 向数据框添加行：179

## C
- 类：`bool`、`complex`、`float`、`int` (5)、`string`、用户定义 (6)
- Clear 方法：字典 (141)、列表 (80)、集合 (123)
- 关闭：连接 (210)、文件 (155)
- 注释：2–3
- 比较：运算符 (11)、集合 (127–129)
- 推导式：字典 (146)、列表 (88)、集合 (130)
- 连接：数据框 (181)、列表 (77)、字符串 (59)、元组 (98–99)
- Copy 方法：字典 (143)、列表 (83)、集合 (127)
- Count 方法：列表 (81)、字符串 (63)、元组 (105)
- 创建：空数据框 (172)、空字典 (137)、空列表 (70)、空集合 (115–116)、空字符串 (53)、空元组 (94)、表格 (202, 206)

## D
- 数据：清洗 (258)、加载 (268, 285)、加载图像 (323–325)、加载文本 (328–329)、归一化 (286)、标准化 (311)、文本 (328)、转换 (263, 271)
- 数据集：内置 (256, 322)、划分 (267)
- 数据类型：4
- 删除：数据框中的列 (182–183)、表格中的列 (203, 208)、字典中的元素 (141–142)、列表中的元素 (78–81)、集合中的元素 (121–123)、文件 (163)、表格中的行 (204)、表格 (203, 208)
- 差集：集合 (125)、对称差集 (126)、对称差集更新 (126)

## E
- Else：elif (27)、for-else (32)、while-else (30)
- 枚举：列表 (84–85)、元组 (111)
- 评估指标：分类 (281)、回归 (274)

## F
- Find 方法：正则表达式 (222)、字符串 (63)
- 冻结集合：131–132
- 函数：调用 (40–41)、定义 (40)、lambda (48–49)、递归 (46–48)

## H
- Head：177
- 超参数：290, 291

## I
- 不可变：字典键 (139)、集合元素 (117)、字符串 (53)、元组 (97)
- 索引：列表 (72–73)、字符串 (57)、元组 (97)
- Index 方法：数据框 (173)、元组 (105–106)
- 插入：向数据框插入列 (175)、列表 (75)、向表格插入记录 (204)
- 交集：124
- 迭代：字典 (145)、列表 (88)、字符串 (64)、元组 (109)

## K
- 键：139–140
- 关键字：格式化 (64)、参数 (43–45)

## L
- 学习：监督学习 (255, 273, 280)、无监督学习 (255, 303–305, 342)
- 图例：234, 240
- 长度：数据框 (173)、字典 (139)、列表 (70–71)、集合 (119)、字符串 (56)、元组 (100)
- 循环：for (31)、for-else (32)、while (28)、while-else (30)

## M
- Map 函数：86
- Max 函数：数据框列 (185)、列表 (84)、集合 (119–120)、元组 (100)
- 成员关系：运算符 (16)、集合 (118–119)、字符串 (60)、元组 (100)
- Min 函数：数据框列 (185)、列表 (84)、集合 (119–120)、元组 (100)
- 缺失值：填充 (261–262)、识别 (258, 268)、移除 (260)
- 模型：编译 (340)、评估 (341)、评估指标 (274, 281)、预测 (341)、选择 (290)
- 多行：注释 (2)、字符串 (55)
- 乘法：字符串 (60)、元组 (99)
- 可变对象：字典 (139)、列表 (69)、集合 (120)

## N
- 嵌套：if (26)、列表 (73–74)、元组 (98)

## O
- 打开：数据库 (201)、文件 (154–155)
- 运算：算术 (8, 10)、赋值 (14–15, 21)、结合性 (16)、二元 (8)、位运算 (12–14)、复合赋值 (15)、同一性 (15–16)、整数除法 (10)、逻辑 (11–12)、成员关系 (16)、优先级 (16)、实数除法 (10)、关系 (11)、移位 (12)、一元 (8)

## P
- 参数：默认 (44–45)、超参数 (291, 294)、关键字 (44)、映射 (43)、按引用传递 (45)、按值传递 (45)、位置 (43)
- Pass：27, 30
- Pop 方法：数据框 (182)、字典 (141)、列表 (79)、集合 (122)
- 位置：格式化 (63)、参数 (43)
- 进程：创建 (369)、Id (363)、多进程 (369)、进程池 (375)

## R
- 随机：32
- 范围：31
- 读取：CSV、Excel、JSON 文件 (187)、文件 (158–159)
- 归约：86–87
- 重命名：表格列 (203, 207)、数据框列 (183)、行标签 (183)
- 替换：字符串 (62)
- 反转：列表元素 (82)、元组元素 (102)

## S
- Seaborn：229–231, 233, 237, 239, 243, 248, 249, 252, 254
- 搜索：网格搜索 (291, 294–295)、模块搜索 (192)、随机搜索 (292)、字符串 (221)
- Seek：159–160
- 切片：列表 (73)、字符串 (57–58)、元组 (97)
- 排序：列表 (82)、元组 (101)
- 分割：数据集 (267)、字符串 (61, 219)
- 替换：220, 221
- Sum 函数：数据框列 (185)、列表 (84)、集合 (119–120)、元组 (100)

## T
- Tail：178
- 文本：分类 (354)、数据 (6, 322)、数据加载 (328–329)
- 类型转换：基本类型 (17–20)、字典 (147–148)、列表 (106–107)、集合 (129)、字符串 (65–66)、元组 (106–109)

## U
- 并集：124
- 解包：110
- 更新：字典 (143–145)、列表 (77)、表格记录 (204, 207)、数据框行 (180–181)、集合 (125–126)

## V
- 向量化：186

## W
- 写入：CSV、Excel、JSON 文件 (187–190)、文件 (155–158)

## Z
- Zip 方法：字典 (148)、列表 (85)、元组 (111)
