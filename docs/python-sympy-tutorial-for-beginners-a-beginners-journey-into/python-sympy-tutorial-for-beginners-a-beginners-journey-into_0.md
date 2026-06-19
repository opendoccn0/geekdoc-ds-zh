 
 ![](img/image_rsrc1YF.jpg)

![](img/image_rsrc1YG.jpg)

# Python SymPy 初学者教程：Python 高级数值计算入门之旅

作者

Ravi Prasad

版权所有 © 2024 kdp copyright 保留所有权利。

未经出版者事先书面许可，不得以任何形式或任何方式复制、分发或传播本出版物的任何部分，包括影印、录音或其他电子或机械方法，但书评中引用的简短摘录以及版权法允许的某些其他非商业性用途除外。

## 目录

第 1 章：简介

第 2 章：安装

第 3 章：符号计算

第 4 章：数字

第 5 章：符号

第 6 章：替换

第 7 章：`sympify()` 函数

第 8 章：`evalf()` 函数

第 9 章：`Lambdify()` 函数

第 10 章：逻辑表达式

BooleanTrue 函数

(True, True)

BooleanFalse 函数

(False, False)

And 函数

(True, True)

(False, False)

Or 函数

(True, True)

(False, False)

Not 函数

(False, True)

(True, False)

Xor 函数

(True, True)

True

False

Nand 函数

(True, False)

Nor 函数

(False, False)

Equivalent 函数

(False, True)

ITE 函数

(False, True)

第 11 章：查询

第 12 章：简化

`simplify`

`expand`

`factor`

`collect`

`cancel`

`trigsimp`

`powersimp`

`combsimp`

`logcombiner`

第 13 章：导数

第 14 章：积分

积分变换

第 15 章：矩阵

基本操作

算术运算

矩阵构造器

第 16 章：函数类

复数函数

三角函数

整数函数

组合函数

`binomial`

杂项函数

第 17 章：四元数

`add()`

`mul()`

`inverse()`

`pow()`

`exp()`

第 18 章：求解器

线性方程

非线性方程

微分方程

第 19 章：绘图

第 20 章：实体

点

线

三角形

椭圆

第 21 章：集合

第 22 章：打印

## 第 1 章：简介

SymPy 是一个用于执行符号计算的 Python 库。它是一个计算机代数系统（CAS），可以作为独立应用程序使用，也可以作为其他应用程序的库使用。其在线会话可在 https://live.sympy.org/ 获取。由于它是一个纯 Python 库，因此可以作为交互式模式和编程应用程序使用。SymPy 现已成为科学 Python 生态系统中流行的符号库。

SymPy 具有广泛的功能，适用于基本符号算术、微积分、代数、离散数学、量子物理等领域。SymPy 能够以多种格式格式化结果，包括 LaTeX、MathML 等。SymPy 根据 New BSD 许可证分发。由 Ondřej Čertík 和 Aaron Meurer 领导的开发团队于 2007 年发布了 SymPy 的第一个版本。其当前版本为 1.5.1。

SymPy 的一些应用领域包括：

1. 多项式
2. 微积分
3. 离散数学
4. 矩阵
5. 几何
6. 绘图
7. 物理
8. 统计
9. 组合数学

## 第 2 章：安装

SymPy 有一个重要的前置库，名为 `mpmath`。它是一个用于任意精度实数和复数浮点运算的 Python 库。然而，Python 的包安装器 `PIP` 在安装 SymPy 时会自动安装它，如下所示：

```
pip install sympy
```

其他 Python 发行版，如 Anaconda、Enthought Canopy 等，可能已经捆绑了 SymPy。要验证，可以在 Python 提示符下输入以下内容：

```
>>> import sympy
>>> sympy.__version__
```

你会得到以下输出，显示当前 SymPy 版本：

```
'1.5.1'
```

SymPy 包的源代码可在 https://github.com/sympy/sympy 获取。

## 第 3 章：符号计算

符号计算是指开发用于操作数学表达式和其他数学对象的算法。符号计算将数学与计算机科学相结合，使用数学符号求解数学表达式。像 SymPy 这样的计算机代数系统（CAS）使用与传统手工方法相同的符号精确地（而非近似地）评估代数表达式。例如，我们使用 Python 的 math 模块计算一个数的平方根，如下所示：

```
>>> import maths
>>> print (math.sqrt(25), math.sqrt(7))
```

上述代码片段的输出如下：

```
5.0 2.6457513110645907
```

如你所见，7 的平方根是近似计算的。但在 SymPy 中，非完全平方数的平方根默认保持未计算状态，如下所示：

```
>>> import sympy
>>> print (sympy.sqrt(7))
```

上述代码片段的输出如下：

```
sqrt(7)
```

可以使用以下代码片段以符号方式简化和显示表达式结果：

```
>>> import maths
>>> print (math.sqrt(12))
```

上述代码片段的输出如下：

```
3.4641016151377544
```

你需要使用以下代码片段来使用 sympy 执行相同的操作：

```
##sympy output
>>> print (sympy.sqrt(12))
```

其输出如下：

```
2*sqrt(3)
```

在 Jupyter notebook 中运行 SymPy 代码时，会使用 MathJax 库以 LaTeX 形式渲染数学符号。如下代码片段所示：

```
>>> from sympy import *
>>> x=Symbol ('x')
>>> expr = integrate(x**x, x)
>>> expr
```

在 python shell 中执行上述命令后，将生成以下输出：

```
Integral(x**x, x)
```

这等价于

∫ x^x dx

非完全平方的平方根可以使用传统符号通过 Latex 表示如下：

```
>>> from sympy import *
>>> x=7
>>> sqrt(x)
```

上述代码片段的输出如下：

```
7
–
√
7
```


 
像 SymPy 这样的符号计算系统能够以符号方式执行各种计算（如导数、积分、极限、求解方程、矩阵运算等）。`SymPy` 包包含不同的模块，支持绘图、打印（如 LATEX）、物理、统计、组合数学、数论、几何、逻辑等功能。

## 第 4 章：数字

`SymPy` 包中的核心模块包含 `Number` 类，它表示原子数字。该类有两个子类：`Float` 类和 `Rational` 类。`Rational` 类又由 `Integer` 类进一步扩展。

`Float` 类表示任意精度的浮点数。

```
>>> from sympy import Float 
>>> Float(6.32)
```

上述代码片段的输出如下 −

```
6.32
```

SymPy 可以将整数或字符串转换为浮点数。

```
>>> Float(10)
```

```
10.0
```

```
>>> Float('1.33E5')# scientific notation
```

```
133000.0
```

转换为浮点数时，还可以指定精度位数，如下所示 −

```
>>> Float(1.33333,2)
```

上述代码片段的输出如下 −

```
1.3
```

数字 (p/q) 的表示形式以 `Rational` 类的对象表示，其中 q 为非零数。

```
>>> Rational(3/4)
```

上述代码片段的输出如下 −

```
3
4
34
```

如果将浮点数传递给 `Rational()` 构造函数，它会返回其二进制表示的底层值

```
>>> Rational(0.2)
```

上述代码片段的输出如下 −

```
3602879701896397
18014398509481984
360287970189639718014398509481984
```

为了更简单的表示，可以指定分母限制。

```
>>> Rational(0.2).limit_denominator(100)
```

上述代码片段的输出如下 −

```
1
5
15
```

当将字符串传递给 `Rational()` 构造函数时，会返回任意精度的有理数。

```
>>> Rational("3.65")
```

上述代码片段的输出如下 −

```
73
20
7320
```

如果传递两个数字参数，也可以获得 `Rational` 对象。分子和分母部分可作为属性使用。

```
>>> a=Rational(3,5)
>>> print (a)
>>> print ("numerator:{}, denominator:{}".format(a.p, a.q))
```

上述代码片段的输出如下 −

```
3/5
numerator:3, denominator:5
```

```
>>> a
```

上述代码片段的输出如下 −

```
3
5
35
```

SymPy 中的 `Integer` 类表示任意大小的整数。构造函数可以接受 `Float` 或 `Rational` 数，但会舍弃小数部分

```
>>> Integer(10)
```

上述代码片段的输出如下 −

```
10
```

```
>>> Integer(3.4)
```

上述代码片段的输出如下 −

```
3
```

```
>>> Integer(2/7)
```

上述代码片段的输出如下 −

```
0
```

SymPy 有一个 `RealNumber` 类，作为 `Float` 的别名。SymPy 还将 `Zero` 和 `One` 定义为单例类，分别可以通过 `S.Zero` 和 `S.One` 访问，如下所示 −

```
>>> S.Zero
```

输出如下 −

```
0
```

```
>>> S.One
```

输出如下 −

```
1
```

其他预定义的单例数字对象有 `Half`、`NaN`、`Infinity` 和 `ImaginaryUnit`

```
>>> from sympy import S 
>>> print (S.Half)
```

输出如下 −

```
½
```

```
>>> print (S.NaN)
```

输出如下 −

```
nan
```

无穷大可用 `oo` 符号对象或 `S.Infinity` 表示

```
>>> from sympy import oo 
>>> oo
```

上述代码片段的输出如下 −

```
∞
∞
```

```
>>> S.Infinity
```

上述代码片段的输出如下 −

```
∞
∞
```

`ImaginaryUnit` 数可以作为 `I` 符号导入，或通过 `S.ImaginaryUnit` 访问，表示 -1 的平方根

```
>>> from sympy import I 
>>> I
```

执行上述代码片段时，会得到以下输出 −

```
i
```

```
>>> S.ImaginaryUnit
```

上述代码片段的输出如下 −

```
i
```

```
>>> from sympy import sqrt 
>>> i=sqrt(-1)
>>> i*i
```

执行上述代码片段时，会得到以下输出 −

```
-1
```

## 第 5 章：符号

`Symbol` 是 `symPy` 库中最重要的类。如前所述，符号计算是通过符号完成的。SymPy 变量是 `Symbols` 类的对象。

`Symbol()` 函数的参数是一个包含符号的字符串，该符号可以赋值给变量。

```
>>> from sympy import Symbol 
>>> x=Symbol('x')
>>> y=Symbol('y')
>>> expr=x**2+y**2
>>> expr
```

上述代码片段给出的输出等价于以下表达式 −

```
x
2
+
y
2
�2+�2
```

一个符号可以由多个字母组成。

```
>>> s=Symbol('side')
>>> s**3
```

上述代码片段给出的输出等价于以下表达式 −

```
sid
e
3
����3
```

SymPy 还有一个 `Symbols()` 函数，可以一次定义多个符号。字符串包含由逗号或空格分隔的变量名。

```
>>> from sympy import symbols 
>>> x,y,z=symbols("x,y,z")
```

在 SymPy 的 `abc` 模块中，所有拉丁字母和希腊字母都被定义为符号。因此，这种方法比实例化 `Symbol` 对象更方便。

```
>>> from sympy.abc import x,y,z
```

但是，名称 `C`、`O`、`S`、`I`、`N`、`E` 和 `Q` 是预定义的符号。此外，`abc` 模块中没有定义由多个字母组成的符号，对于这些情况，你应该像上面那样使用 `Symbol` 对象。`abc` 模块定义了可以检测默认 SymPy 命名空间中定义的特殊名称。`_clash1` 包含单字母，`_clash2` 包含多字母冲突符号

```
>>> from sympy.abc import _clash1, _clash2 
>>> _clash1
```

上述代码片段的输出如下 −

```
{'C': C, 'O': O, 'Q': Q, 'N': N, 'I': I, 'E': E, 'S': S}
```

```
>>> _clash2
```

上述代码片段的输出如下 −

```
{'beta': beta, 'zeta': zeta, 'gamma': gamma, 'pi': pi}
```

可以使用类似于 `range()` 函数的语法定义带索引的符号。范围由冒号指示。范围类型由冒号右侧的字符决定。如果 itr 是数字，则左侧所有连续数字被视为非负起始值。右侧所有连续数字被视为比结束值大 1。

```
>>> from sympy import symbols 
>>> symbols('a:5')
```

上述代码片段的输出如下 −

```
(a0, a1, a triple, a3, a4)
```

```
>>> symbols('mark(1:4)')
```

上述代码片段的输出如下 −

```
(mark1, mark2, mark3)
```

## 第 6 章：替换

对数学表达式执行的最基本操作之一是替换。SymPy 中的 `subs()` 函数将第一个参数的所有出现替换为第二个参数。

```
>>> from sympy.abc import x,a 
>>> expr=sin(x)*sin(x)+cos(x)*cos(x)
>>> expr
```

上述代码片段给出的输出等价于以下表达式 −

```
sin
2
(x)+
cos
2
(x)
sin2⁡(�)+cos2⁡(�)
```

```
>>> expr.subs(x,a)
```

上述代码片段给出的输出等价于以下表达式 −

```
sin
2
(a)+
cos
2
(a)
sin2⁡(�)+cos2⁡(�)
```

如果我们想要计算某个表达式，这个函数很有用。例如，我们想通过将 a 替换为 5 来计算以下表达式的值。

```
>>> expr=a*a+2*a+5
>>> expr
```

上述代码片段给出的输出等价于以下表达式 −

```
a
2
+2a+5
�2+2�+5
```

```
expr.subs(a,5)
```

上述代码片段给出以下输出 −

```
40
```

```
>>> from sympy.abc import x 
>>> from sympy import sin, pi 
>>> expr=sin(x)
>>> expr1=expr.subs(x,pi)
>>> expr1
```

上述代码片段给出以下输出 −

```
0
```

此函数还用于将一个子表达式替换为另一个子表达式。在以下示例中，b 被替换为 a+b。

```
>>> from sympy.abc import a,b 
>>> expr=(a+b)**2
>>> expr1=expr.subs(b,a+b)
>>> expr1
```

上述代码片段给出的输出等价于以下表达式 −

```
(2a+b
)
2
```

## 第 7 章：sympify() 函数

`sympify()` 函数用于将任意表达式转换为可用作 SymPy 表达式的形式。普通 Python 对象（如整数对象）被转换为 SymPy。`Integer` 等，字符串也被转换为 SymPy 表达式。

```
>>> expr="x**2+3*x+2"
>>> expr1=sympify(expr)
>>> expr1
>>> expr1.subs(x,2)
```

上述代码片段给出以下输出 −

```
12
```


 
任何 Python 对象都可以转换为 SymPy 对象。但是，由于转换内部使用了 `eval()` 函数，因此不应使用未经净化的表达式，否则会引发 `SympifyError`。

```
>>> sympify("x***2")
---------------------------------------------------------------------------
SympifyError: Sympify of expression 'could not parse 'x***2'' failed, because of an exception being raised.
```

`sympify()` 函数接受以下参数：
* `strict`：默认为 `False`。如果设置为 `True`，则只转换已定义显式转换的类型。否则，将引发 `SympifyError`。
* `evaluate`：如果设置为 `False`，算术运算和运算符将被转换为其 SymPy 等价形式，而不会计算表达式。

```
>>> sympify("10/5+4/2")
```

上述代码片段给出以下输出 −

```
4
```

```
>>> sympify("10/5+4/2", evaluate=False)
```

上述代码片段给出以下输出 −

```
10
5
+
4
2
```

## 第 8 章：`evalf()` 函数

此函数将给定的数值表达式计算到指定的浮点精度，最高可达 100 位。该函数还接受一个 `subs` 参数，即符号的数值字典对象。考虑以下表达式

```
>>> from sympy.abc import r
>>> expr=pi*r**2
>>> expr
```

上述代码片段给出与以下表达式等价的输出 −

```
Π
r
2
Π�2
```

要使用 `evalf()` 函数计算上述表达式，将 `r` 替换为 5

```
>>> expr.evalf(subs={r:5})
```

上述代码片段给出以下输出 −

```
78.5398163397448
```

默认情况下，浮点精度为 15 位，可以覆盖为最高 100 位的任何数字。以下表达式计算到 20 位精度。

```
>>> expr=a/b
>>> expr.evalf(20, subs={a:100, b:3})
```

上述代码片段给出以下输出 −

```
33.333333333333333333
```

## 第 9 章：`Lambdify()` 函数

`lambdify` 函数将 SymPy 表达式转换为 Python 函数。如果要在大量数值范围内计算表达式，`evalf()` 函数效率不高。`lambdify` 的作用类似于 lambda 函数，但它将 SymPy 名称转换为给定数值库的名称，通常是 NumPy。默认情况下，`lambdify` 使用数学标准库中的实现。

```
>>> expr=1/sin(x)
>>> f=lambdify(x, expr)
>>> f(3.14)
```

上述代码片段给出以下输出 −

```
627.8831939138764
```

表达式可能包含多个变量。在这种情况下，`lambdify()` 函数的第一个参数是变量列表，后跟要计算的表达式。

```
>>> expr=a**2+b**2
>>> f=lambdify([a,b],expr)
>>> f(2,3)
```

上述代码片段给出以下输出 −

```
13
```

但是，要利用 numpy 库作为数值后端，我们需要将其定义为 `lambdify()` 函数的参数。

```
>>> f=lambdify([a,b],expr, "numpy")
```

我们在上述函数中使用两个 numpy 数组作为参数 `a` 和 `b`。使用 numpy 数组时，执行速度明显更快。

```
>>> import numpy
>>> l1=numpy.arange(1,6)
>>> l2=numpy.arange(6,11)
>>> f(l1,l2)
```

上述代码片段给出以下输出 −

```
array([ 37, 53, 73, 97, 125], dtype=int32)
```

## 第 10 章：逻辑表达式

布尔函数定义在 `sympy.basic.boolean arg` 模块中。可以使用标准 Python 运算符 `&`（`And`）、`|`（`Or`）、`~`（`Not`）以及 `>>` 和 `<<` 构建布尔表达式。布尔表达式继承自 SymPy 核心模块中定义的 `Basic` 类。

### `BooleanTrue` 函数

此函数等价于核心 Python 中的 `True`。它返回一个单例，可以通过 `S.true` 获取。

```
>>> from sympy import *
>>> x=sympify(true)
>>> x, S.true
```

上述代码片段给出以下输出 −

```
(True, True)
```

### `BooleanFalse` 函数

类似地，此函数等价于 Python 中的布尔 `False`，可以通过 `S.false` 访问

```
>>> from sympy import *
>>> x=sympify(false)
>>> x, S.false
```

上述代码片段给出以下输出 −

```
(False, False)
```

### `And` 函数

逻辑 AND 函数计算其两个参数，如果其中任何一个为 `False`，则返回 `False`。该函数模拟 `&` 运算符。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import And
>>> x,y=symbols('x y')
>>> x=True
>>> y=True
>>> And(x,y), x"&"y
```

上述代码片段给出以下输出 −

```
(True, True)
```

```
>>> y=False
>>> And(x,y), x"&"y
```

上述代码片段给出以下输出 −

```
(False, False)
```

### `Or` 函数

此函数计算两个布尔参数，如果其中任何一个为 `True`，则返回 `True`。`|` 运算符方便地模拟了其行为。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Or
>>> x,y=symbols('x y')
>>> x=True
>>> y=False
>>> Or(x,y), x|y
```

上述代码片段给出以下输出 −

```
(True, True)
```

```
>>> x=False
>>> y=False
>>> Or(x,y), x|y
```

上述代码片段给出以下输出 −

```
(False, False)
```

### `Not` 函数

逻辑 Not 函数对布尔参数进行取反。如果参数为 `False`，则返回 `True`；如果为 `True`，则返回 `False`。`~` 运算符执行与 `Not` 函数类似的操作。示例如下 −

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Or, And, Not
>>> x,y=symbols('x y')
>>> x=True
>>> y=False
>>> Not(x), Not(y)
```

上述代码片段给出以下输出 −

```
(False, True)
```

```
>>> Not(And(x,y)), Not(Or(x,y))
```

上述代码片段给出以下输出 −

```
(True, False)
```

### `Xor` 函数

逻辑 XOR（异或）函数如果奇数个参数为 `True` 且其余为 `False`，则返回 `True`；如果偶数个参数为 `True` 且其余为 `False`，则返回 `False`。`^` 运算符执行类似的操作。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Xor
>>> x,y=symbols('x y')
>>> x=True
>>> y=False
>>> Xor(x,y), x^y
```

上述代码片段给出以下输出 −

```
(True, True)
```

```
>>> a,b,c,d,e=symbols('a b c d e')
>>> a,b,c,d,e=(True, False, True, True, False)
>>> Xor(a,b,c,d,e)
```

上述代码片段给出以下输出 −

```
True
```

在上述情况下，三个（奇数）参数为 `True`，因此 `Xor` 返回 true。但是，如果 `True` 参数的数量为偶数，则结果为 `False`，如下所示 −

```
>>> a,b,c,d,e=(True, False, False, True, False)
>>> Xor(a,b,c,d,e)
```

上述代码片段给出以下输出 −

```
False
```

### `Nand` 函数

此函数执行逻辑 NAND 运算。它计算其参数，如果其中任何一个为 `False`，则返回 `True`；如果全部为 `True`，则返回 `False`。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Nand
>>> a,b,c=symbols('a b c')
>>> a,b,c=(True, False, True)
>>> Nand(a,b,c), Nand(a,c)
```

上述代码片段给出以下输出 −

```
(True, False)
```

### `Nor` 函数

此函数执行逻辑 NOR 运算。它计算其参数，如果其中任何一个为 `True`，则返回 `False`；如果全部为 `False，则返回 `True`。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Nor
>>> a,b,c=symbols('a b c')
>>> a,b,c=(True, False, True)
>>> Nor(a,b,c), Nor(a,c)
```

上述代码片段给出以下输出 −

```
(False, False)
```

请注意，尽管 SymPy 为方便起见提供了 `^` 运算符用于 `Xor`、`~` 用于 `Not`、`|` 用于 `Or` 和 `&` 用于 `And` 函数，但它们在 Python 中的正常用途是位运算符。因此，如果操作数是整数，结果会有所不同。

### `Equivalent` 函数

此函数返回等价关系。`Equivalent(A, B)` 为 `True` 当且仅当 `A` 和 `B` 同时为 `True` 或同时为 `False`。如果所有参数在逻辑上等价，则函数返回 `True`。否则返回 `False`。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import Equivalent
>>> a,b,c=symbols('a b c')
>>> a,b,c=(True, False, True)
>>> Equivalent(a,b), Equivalent(a,c)
```

上述代码片段给出以下输出 −

```
(False, True)
```

### `ITE` 函数


 
此函数的作用类似于编程语言中的 If then else 子句。`ITE(A, B, C)`会对参数进行求值，如果`A`为真，则返回`B`的结果，否则返回`C`的结果。所有参数都必须是布尔值。

```
>>> from sympy import *
>>> from sympy.logic.boolalg import ITE
>>> a,b,c=symbols('a b c')
>>> a,b,c=(True, False, True)
>>> ITE(a,b,c), ITE(a,c,b)
```

上述代码片段给出以下输出 −

```
(False, True)
```

## 第 11 章：查询

SymPy 包中的 assumptions 模块包含用于提取表达式信息的工具。该模块为此定义了`ask()`函数。

`sympy.assumptions.ask(property)`

以下属性提供有关表达式的有用信息 −

`algebraic(x)`

要成为代数数，一个数必须是有理系数非零多项式方程的根。√2 是代数数，因为 √2 是 x² − 2 = 0 的解。

`complex(x)`

复数谓词。当且仅当 x 属于复数集时为真。

`composite(x)`

由`ask(Q.composite(x))`返回的合数谓词，当且仅当 x 是正整数且至少有一个除 1 和自身以外的正约数时为真。

`even`, `odd`

如果 x 属于偶数集和奇数集，`ask()`分别返回真。

`imaginary`

此属性表示虚数谓词。如果 x 可以写成实数乘以虚数单位 I 的形式，则为真。

`integer`

由`Q.integer(x)`返回的此属性，如果 x 属于整数集则返回真。

`rational`, `irrational`

`Q.irrational(x)`为真当且仅当 x 是不能表示为整数比的任何实数。例如，pi 是无理数。

`positive`, `negative`

用于检查数字是正数还是负数的谓词

`zero`, `nonzero`

用于检查数字是否为零的谓词

```
>>> from sympy import *
>>> x=Symbol('x')
>>> x=10
>>> ask(Q.algebraic(pi))
False
>>> ask(Q.complex(5-4*I)), ask( Q.complex(100))
(True, True)
>>> x,y=symbols("x y")
>>> x,y=5,10
>>> ask(Q.composite(x)), ask(Q.composite(y))
(False, True)
>>> ask(Q.even(x)), ask(Q.even(y))
(False, True)
>>> x,y= 2*I, 4+5*I
>>> ask(Q.imaginary(x)), ask(Q.imaginary(y))
(True, False)
>>> x,y=5,10
>>> ask(Q.even(x)), ask(Q.even(y)), ask(Q.odd(x)), ask(Q.odd(y))
(False, True, True, False)
>>> x,y=5,-5
>>> ask(Q.positive(x)), ask(Q.negative(y)), ask(Q.positive(x)), ask(Q.negative(y))
(True, True, True, True)
>>> ask(Q.rational(pi)), ask(Q.irrational(S(2)/3))
(False, False)
>>> ask(Q.zero(oo)), ask(Q.nonzero(I))
(False, False)
```

## 第 12 章：简化

SymPy 具有强大的数学表达式简化能力。SymPy 中有许多函数可执行各种简化。有一个通用函数`simplify()`，它试图得到表达式的最简形式。

### `simplify`

此函数定义在`sympy.simplify`模块中。`simplify()`尝试应用智能启发式方法使输入表达式"更简单"。以下代码展示了表达式 sin²(x)+cos²(x) 的简化。

```
>>> from sympy import *
>>> x=Symbol('x')
>>> expr=sin(x)**2 + cos(x)**2
>>> simplify(expr)
```

上述代码片段给出以下输出 −

```
1
```

### `expand`

`expand()`是 SymPy 中最常见的简化函数之一，用于展开多项式表达式。例如 −

```
>>> a,b=symbols('a b')
>>> expand((a+b)**2)
```

上述代码片段给出等同于以下表达式的输出 −

a²+2ab+b²

```
>>> expand((a+b)*(a-b))
```

上述代码片段给出等同于以下表达式的输出 −

a²−b²

`expand()`函数使表达式变大，而不是变小。通常是这样，但调用`expand()`后表达式往往会变小。

```
>>> expand((x + 1)*(x - 2) - (x - 1)*x)
```

上述代码片段给出以下输出 −

```
-2
```

### `factor`

此函数接受一个多项式，并将其在有理数范围内分解为不可约因式。

```
>>> x,y,z=symbols('x y z')
>>> expr=(x**2*z + 4*x*y*z + 4*y**2*z)
>>> factor(expr)
```

上述代码片段给出等同于以下表达式的输出 −

z(x+2y)²

```
>>> factor(x**2+2*x+1)
```

上述代码片段给出等同于以下表达式的输出 −

(x+1)²

`factor()`函数与`expand()`相反。`factor()`返回的每个因式都保证是不可约的。`factor_list()`函数返回更具结构性的输出。

```
>>> expr=(x**2*z + 4*x*y*z + 4*y**2*z)
>>> factor_list(expr)
```

上述代码片段给出等同于以下表达式的输出 −

```
(1, [(z, 1), (x + 2*y, 2)])
```

### `collect`

此函数收集表达式中关于表达式列表的加法项，直到有理指数的幂次。

```
>>> expr=x*y + x - 3 + 2*x**2 - z*x**2 + x**3
>>> expr
```

上述代码片段给出等同于以下表达式的输出 −

x³+x²z+2x²+xy+x−3

对此表达式使用`collect()`函数的结果如下 −

```
>>> collect(expr,x)
```

上述代码片段给出等同于以下表达式的输出 −

x³+x²(2−z)+x(y+1)−3

```
>>> expr=y**2*x + 4*x*y*z + 4*y**2*z+y**3+2*x*y
>>> collect(expr,y)
```

上述代码片段给出等同于以下表达式的输出 −

y³+y²(x+4z)+y(4xz+2x)

### `cancel`

`cancel()`函数将接受任何有理函数，并将其化为标准规范形式 p/q，其中 p 和 q 是展开的多项式，没有公因式。p 和 q 的首项系数没有分母，即它们是整数。

```
>>> expr1=x**2+2*x+1
>>> expr2=x+1
>>> cancel(expr1/expr2)
```

上述代码片段给出等同于以下表达式的输出 −

x+1

```
>>> expr = 1/x + (3*x/2 - 2)/(x - 4)
>>> expr
```

上述代码片段给出等同于以下表达式的输出 −

3x²−2/x−4+1/x

```
>>> cancel(expr)
```

上述代码片段给出等同于以下表达式的输出 −

3x²−2x−8/2x²−8

```
>>> expr=1/sin(x)**2
>>> expr1=sin(x)
>>> cancel(expr1*expr)
```

上述代码片段给出等同于以下表达式的输出 −

1/sin(x)

### `trigsimp`

此函数用于简化三角恒等式。需要注意的是，反三角函数的命名约定是在函数名前加 a。例如，反余弦或弧余弦称为`acos()`。

```
>>> from sympy import trigsimp, sin, cos
>>> from sympy.abc import x, y
>>> expr = 2*sin(x)**2 + 2*cos(x)**2
>>> trigsimp(expr)
```

```
2
```

`trigsimp`函数使用启发式方法应用最合适的三角恒等式。

### `powersimp`

此函数通过合并具有相似底数和指数的幂来简化给定表达式。

```
>>> expr=x**y*x**z*y**z
>>> expr
```

上述代码片段给出等同于以下表达式的输出 −

x^y x^z y^z

```
>>> powsimp(expr)
```

上述代码片段给出等同于以下表达式的输出 −

x^(y+z) y^z

你可以通过设置`combine='base'`或`combine='exp'`使`powsimp()`只合并底数或只合并指数。默认情况下，`combine='all'`，即两者都进行。如果`force`为`True`，则底数将在不检查假设的情况下合并。

```
>>> powsimp(expr, combine='base', force=True)
```

上述代码片段给出等同于以下表达式的输出 −

x^y (xy)^z

### `combsimp`

涉及阶乘和二项式的组合表达式可以使用`combsimp()`函数进行简化。SymPy 提供了一个...

```
>>> expr=factorial(x)/factorial(x - 3)
>>> expr
```

上述代码片段给出等同于以下表达式的输出 −

x!/(x−3)!

要简化上述组合表达式，我们使用`combsimp()`函数，如下所示 −


 
 ```
>>> combsimp(expr)
```

上述代码片段的输出等价于以下表达式 −

`x(x−2)(x−1)`

`binomial(x, y)` 表示从 `x` 个不同元素中选取 `y` 个元素的方案数。它也常写作 `xCy`。

```
>>> binomial(x,y)
```

上述代码片段的输出等价于以下表达式 −

`(x y)`

```
>>> combsimp(binomial(x+1, y+1)/binomial(x, y))
```

上述代码片段的输出等价于以下表达式 −

`x+1 / y+1`

### logcombiner

该函数接收对数，并按照以下规则进行合并 −

* `log(x) + log(y) == log(x*y)` 如果两者均为正数
* `a*log(x) == log(x**a)` 如果 `x` 为正数且 `a` 为实数

```
>>> logcombiner(a*log(x) + log(y) - log(z))
```

上述代码片段的输出等价于以下表达式 −

`alog(x)+log(y)−log(z)`

如果该函数的 `force` 参数设置为 `True`，则当某个量没有预设假设时，将默认上述假设成立。

```
>>> logcombiner(a*log(x) + log(y) - log(z), force=True)
```

上述代码片段的输出等价于以下表达式 −

`log(x^a * y / z)`

## 第 13 章：导数

函数的导数是其相对于某一变量的瞬时变化率。这等价于求函数在某点处切线的斜率。我们可以使用 SymPy 包中的 `diff()` 函数对变量形式的数学表达式进行求导。

`diff(expr, variable)`

```
>>> from sympy import diff, sin, exp
>>> from sympy.abc import x,y
>>> expr=x*sin(x*x)+1
>>> expr
```

上述代码片段的输出等价于以下表达式 −

`xsin(x²)+1`

```
>>> diff(expr,x)
```

上述代码片段的输出等价于以下表达式 −

`2x²cos(x²)+sin(x²)`

```
>>> diff(exp(x**2),x)
```

上述代码片段的输出等价于以下表达式 −

`2xex²`

要进行多次求导，可以多次传入变量，或在变量后传入一个数字。

```
>>> diff(x**4,x,3)
```

上述代码片段的输出等价于以下表达式 −

`24x`

```
>>> for i in range(1,4): print (diff(x**4,x,i))
```

上述代码片段的输出如下 −

```
4*x**3
12*x**2
24*x
```

也可以调用表达式的 `diff()` 方法。其工作方式与 `diff()` 函数类似。

```
>>> expr=x*sin(x*x)+1
>>> expr.diff(x)
```

上述代码片段的输出等价于以下表达式 −

`2x²cos(x²)+sin(x²)`

使用 `Derivative` 类可以创建一个未求值的导数。其语法与 `diff()` 函数相同。要对未求值的导数进行求值，请使用 `doit` 方法。

```
>>> from sympy import Derivative
>>> d=Derivative(expr)
>>> d
```

上述代码片段的输出等价于以下表达式 −

`d/dx (xsin(x²)+1)`

```
>>> d.doit()
```

上述代码片段的输出等价于以下表达式 −

`2x²cos(x²)+sin(x²)`

## 第 14 章：积分

SymPy 包包含积分模块。它实现了计算表达式定积分和不定积分的方法。`integrate()` 方法用于计算定积分和不定积分。要计算不定积分或原函数，只需在表达式后传入变量。

例如 −

`integrate(f, x)`

要计算定积分，请按如下方式传入参数 −

`(integration_variable, lower_limit, upper_limit)`

```
>>> from sympy import *
>>> x,y = symbols('x y')
>>> expr=x**2 + x + 1
>>> integrate(expr, x)
```

上述代码片段的输出等价于以下表达式 −

`x³/3 + x²/2 + x`

```
>>> expr=sin(x)*tan(x)
>>> expr
>>> integrate(expr,x)
```

上述代码片段的输出等价于以下表达式 −

`-log(sin(x)−1)/2 + log(sin(x)+1)/2 − sin(x)`

定积分的示例如下 −

```
>>> expr=exp(-x**2)
>>> integrate(expr,(x,0,oo) )
```

上述代码片段的输出等价于以下表达式 −

`√π / 2`

可以传入多个限制元组来进行多重积分。示例如下 −

```
>>> expr=exp(-x**2 - y**2)
>>> integrate(expr,(x,0,oo),(y,0,oo))
```

上述代码片段的输出等价于以下表达式 −

`π / 4`

可以使用 `Integral` 对象创建未求值的积分，通过调用 `doit()` 方法对其进行求值。

```
>>> expr = Integral(log(x)**2, x)
>>> expr
```

上述代码片段的输出等价于以下表达式 −

`∫log(x)² dx`

```
>>> expr.doit()
```

上述代码片段的输出等价于以下表达式 −

`xlog(x)² − 2x log(x) + 2x`

### 积分变换

SymPy 支持以下各种类型的积分变换 −

1. `laplace_transform`
2. `fourier_transform`
3. `sine_transform`
4. `cosine_transform`
5. `hankel_transform`

这些函数定义在 `sympy.integrals.transforms` 模块中。以下示例分别计算傅里叶变换和拉普拉斯变换。

**示例 1**

```
>>> from sympy import fourier_transform, exp
>>> from sympy.abc import x, k
>>> expr=exp(-x**2)
>>> fourier_transform(expr, x, k)
```

在 Python 解释器中执行上述命令后，将生成以下输出 −

`sqrt(pi)*exp(-pi**2*k**2)`

其等价于 −

`√π * e^(-π²*k²)`

**示例 2**

```
>>> from sympy.integrals import laplace_transform
>>> from sympy.abc import t, s, a
>>> laplace_transform(t**a, t, s)
```

在 Python 解释器中执行上述命令后，将生成以下输出 −

`(s**(-a)*gamma(a + 1)/s, 0, re(a) > -1)`

## 第 15 章：矩阵

在数学中，矩阵是由数字、符号或表达式组成的二维数组。矩阵操作理论研究对矩阵对象执行算术运算，并遵循特定规则。

线性变换是矩阵的重要应用之一。许多科学领域，尤其是与物理学相关的领域，都使用矩阵相关的应用。

SymPy 包有一个矩阵模块，用于处理矩阵操作。它包含一个 `Matrix` 类，其对象表示一个矩阵。

**注意：** 如果你想单独执行本章中的所有代码片段，需要按如下方式导入矩阵模块 −

```
>>> from sympy.matrices import Matrix
```

**示例**

```
>>> from sympy.matrices import Matrix
>>> m=Matrix([[1,2,3],[2,3,1]])
>>> m
```

`$\displaystyle \left[\begin{matrix}1 & 2 & 3\\2 & 3 & 1\end{matrix}\right]$`

在 Python 解释器中执行上述命令后，将生成以下输出 −

`[1 2 3 2 3 1]`

矩阵由大小合适的列表对象创建。也可以通过将列表元素分配到指定行数和列数来获得矩阵。

```
>>> M=Matrix(2,3,[10,40,30,2,6,9])
>>> M
```

`$\displaystyle \left[\begin{matrix}10 & 40 & 30\\2 & 6 & 9\end{matrix}\right]$`

在 Python 解释器中执行上述命令后，将生成以下输出 −

`[10 40 30 2 6 9]`

矩阵是可变对象。矩阵模块还提供了 `ImmutableMatrix` 类，用于获取不可变矩阵。

### 基本操作

`Matrix` 对象的 `shape` 属性返回其大小。

```
>>> M.shape
```

上述代码的输出如下 −

`(2,3)`

`row()` 和 `col()` 方法分别返回指定编号的行或列。

```
>>> M.row(0)
```

`$\displaystyle \left[\begin{matrix}10 & 40 & 30\end{matrix}\right]$`

上述代码的输出如下 −

`[10 40 30]`

```
>>> M.col(1)
```

`$\displaystyle \left[\begin{matrix}40\\6\end{matrix}\right]$`

上述代码的输出如下 −

`[40 6]`

使用 Python 的切片运算符来获取某一行或列中的一个或多个元素。

```
>>> M.row(1)[1:3]
```

`[6, 9]`


 
 `Matrix` 类具有 `row_del()` 和 `col_del()` 方法，用于从给定矩阵中删除特定的行/列：

```
>>> M=Matrix(2,3,[10,40,30,2,6,9])
>>> M.col_del(1)
>>> M
```

在 Python  shell 中执行上述命令后，将生成以下输出：

```
Matrix([[10, 30],[ 2, 9]])
```

你可以使用以下命令为输出应用样式：

$$\displaystyle \left[\begin{matrix}10 & 30\\2 & 9\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[10 30 2 9]
```

```
>>> M.row_del(0)
>>> M
```

$$\displaystyle \left[\begin{matrix}2 & 9\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[2 9]
```

类似地，`row_insert()` 和 `col_insert()` 方法在指定的行或列索引处添加行或列：

```
>>> M1=Matrix([[10,30]])
>>> M=M.row_insert(0,M1)
>>> M
```

$$\displaystyle \left[\begin{matrix}10 & 30\\2 & 9\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[10 40 30 2 9]
```

```
>>> M2=Matrix([40,6])
>>> M=M.col_insert(1,M2)
>>> M
```

$$\displaystyle \left[\begin{matrix}10 & 40 & 30\\2 & 6 & 9\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[10 40 30 6 9]
```

### 算术运算

定义了常规运算符 `+`、`-` 和 `*`，用于执行加法、减法和乘法。

```
>>> M1=Matrix([[1,2,3],[3,2,1]])
>>> M2=Matrix([[4,5,6],[6,5,4]])
>>> M1+M2
```

$$\displaystyle \left[\begin{matrix}5 & 7 & 9\\9 & 7 & 5\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[5 7 9 9 7 5]
```

```
>>> M1-M2
```

$$\displaystyle \left[\begin{matrix}-3 & -3 & -3\\-3 & -3 & -3\end{matrix}\right]$$

执行上述代码片段后，你将获得以下输出：

```
[- 3 -3 -3 -3 -3 -3]
```

矩阵乘法仅在以下情况下可行：
- 第一个矩阵的列数必须等于第二个矩阵的行数。
- 并且结果将具有与第一个矩阵相同的行数，以及与第二个矩阵相同的列数。

```
>>> M1=Matrix([[1,2,3],[3,2,1]])
>>> M2=Matrix([[4,5],[6,6],[5,4]])
>>> M1*M2
```

$$\displaystyle \left[\begin{matrix}31 & 29\\29 & 31\end{matrix}\right]$$

上述代码的输出如下：

```
[31 29 29 31]
```

```
>>> M1.T
```

$$\displaystyle \left[\begin{matrix}1 & 3\\2 & 2\\3 & 1\end{matrix}\right]$$

执行代码后获得以下输出：

```
[1 3 2 2 3 1]
```

要计算矩阵的行列式，请使用 `det()` 方法。行列式是一个标量值，可以从方阵的元素中计算得出。

```
>>> M=Matrix(3,3,[10,20,30,5,8,12,9,6,15])
>>> M
```

$$\displaystyle \left[\rac{matrix}10 & 20 & 30\\5 & 8 & 12\\9 & 6 & 15\end{matrix}\right]$$

上述代码的输出如下：

```
[10 20 30 5 8 12 9 6 15]
```

```
>>> M.det()
```

上述代码的输出如下：

```
-120
```

### 矩阵构造器

SymPy 提供了许多特殊类型的矩阵类。例如，单位矩阵、全零矩阵和全一矩阵等。这些类分别命名为 `eye`、`zeros` 和 `ones`。单位矩阵是一个方阵，其对角线上的元素设置为 1，其余元素为 0。

示例

```
from sympy.matrices import eye
eye(3)
```

输出

```
Matrix([[1, 0, 0], [0, 1, 0], [0, 0, 1]])
```

$$\displaystyle \left[\begin{matrix}1 & 0 & 0\\0 & 1 & 0\\0 & 0 & 1\end{matrix}\right]$$

上述代码的输出如下：

```
[1 0 0 0 1 0 0 0 1]
```

在 `diag` 矩阵中，对角线上的元素根据提供的参数进行初始化。

```
>>> from sympy.matrices import diag
>>> diag(1,2,3)
```

$$\displaystyle \left[\begin{matrix}1 & 0 & 0\\0 & 2 & 0\\0 & 0 & 3\end{matrix}\right]$$

上述代码的输出如下：

```
[1 0 0 0 2 0 0 0 3]
```

`zeros` 矩阵中的所有元素都初始化为 0。

```
>>> from sympy.matrices import zeros
>>> zeros(2,3)
```

$$\displaystyle \left[\begin{matrix}0 & 0 & 0\\0 & 0 & 0\end{matrix}\right]$$

上述代码的输出如下：

```
[0 0 0 0 0 0]
```

类似地，`one` 是一个所有元素都设置为 1 的矩阵。

```
>>> from sympy.matrices import ones
>>> ones(2,3)
```

$$\displaystyle \left[\begin{matrix}1 & 1 & 1\\1 & 1 & 1\end{matrix}\right]$$

上述代码的输出如下：

```
[1 1 1 1 1 1]
```

## 第 16 章：Function 类

SymPy 包有一个 `Function` 类，定义在 `sympy.core.function` 模块中。它是所有应用数学函数的基类，也是未定义函数类的构造器。

以下类别的函数继承自 `Function` 类：

1. 复数函数
2. 三角函数
3. 整数函数
4. 组合函数
5. 其他杂项函数

### 复数函数

这组函数定义在 `sympy.functions.elementary.complexes` 模块中。

#### `re`

此函数返回表达式的实部：

```
>>> from sympy import *
>>> re(5+3*I)
```

上述代码片段的输出如下：

```
5
```

```
>>> re(I)
```

上述代码片段的输出如下：

```
0
```

#### `Im`

此函数返回表达式的虚部：

```
>>> im(5+3*I)
```

上述代码片段的输出如下：

```
3
```

```
>>> im(I)
```

上述代码片段的输出如下：

```
1
```

#### `sign`

此函数返回表达式的复数符号。

对于实数表达式，符号将为：
- 如果表达式为正，则为 1
- 如果表达式等于零，则为 0
- 如果表达式为负，则为 -1

如果表达式为虚数，则返回的符号为：
- 如果 `im(expression)` 为正，则为 `I`
- 如果 `im(expression)` 为负，则为 `-I`

```
>>> sign(1.55), sign(-1), sign(S.Zero)
```

上述代码片段的输出如下：

```
(1, -1, 0)
```

```
>>> sign (-3*I), sign(I*2)
```

上述代码片段的输出如下：

```
(-I, I)
```

#### `Abs`

此函数返回复数的绝对值。它定义为复平面上原点 (0,0) 与点 (a,b) 之间的距离。此函数是内置函数 `abs()` 的扩展，以接受符号值。

```
>>> Abs(2+3*I)
```

上述代码片段的输出如下：

```
sqrt(13)
```

#### `conjugate`

此函数返回复数的共轭。要找到复共轭，我们改变虚部的符号。

```
>>> conjugate(4+7*I)
```

执行上述代码片段后，你将获得以下输出：

```
4 - 7*I
```

### 三角函数

SymPy 定义了所有三角比——`sin`、`cos`、`tan` 等，以及其反函数，如 `asin`、`acos`、`atan` 等。这些函数计算以弧度表示的给定角度的相应值。

```
>>> sin(pi/2), cos(pi/4), tan(pi/6)
```

上述代码片段的输出如下：

```
(1, sqrt(2)/2, sqrt(3)/3)
```

```
>>> asin(1), acos(sqrt(2)/2), atan(sqrt(3)/3)
```

上述代码片段的输出如下：

```
(pi/2, pi/4, pi/6)
```

### 整数函数

这是一组用于对整数执行各种操作的函数。

#### `ceiling`

这是一个单变量函数，返回不小于其参数的最小整数值。对于复数，分别对实部和虚部取上取整。

```
>>> ceiling(pi), ceiling(Rational(20,3)), ceiling(2.6+3.3*I)
```

上述代码片段的输出如下：

```
(4, 7, 3 + 4*I)
```

#### `floor`

此函数返回不大于其参数的最大整数值。对于复数，此函数也分别对实部和虚部取下取整。

```
>>> floor(pi), floor(Rational(100,6)), floor(6.3-5.9*I)
```

上述代码片段的输出如下：

```
(3, 16, 6 - 6*I)
```

#### `frac`

此函数表示 x 的小数部分。

```
>>> frac(3.99), frac(Rational(10,3)), frac(10)
```

上述代码片段的输出如下：

```
(0.990000000000000, 1/3, 0)
```

### 组合函数

组合数学是数学的一个领域，涉及有限或离散系统中的选择、排列和操作问题。

#### `factorial`


 
阶乘在组合数学中非常重要，它给出了 n 个对象进行排列的方式数量。其符号表示为 `n!`。该函数是非负整数上阶乘函数的实现；负整数的阶乘为复无穷大。

```
>>> x=Symbol('x')
>>> factorial(x)
```

上述代码片段的输出如下 −

```
x!
```

```
>>> factorial(5)
```

上述代码片段的输出如下 −

```
120
```

```
>>> factorial(-1)
```

上述代码片段的输出如下 −

```
∞∽
```

#### `binomial`

该函数计算从包含 `n` 个元素的集合中选择 `k` 个元素的方式数量。

```
>>> x,y=symbols('x y')
>>> binomial(x,y)
```

上述代码片段的输出如下 −

```
(x y)
```

```
>>> binomial(4,2)
```

上述代码片段的输出如下 −

```
6
```

帕斯卡三角形的行可以使用 `binomial` 函数生成。

```
>>> for i in range(5): print ([binomial(i,j) for j in range(i+1)])
```

执行上述代码片段后，得到以下输出 −

```
[1]
[1, 1]
[1, 2, 1]
[1, 3, 3, 1]
[1, 4, 6, 4, 1]
```

#### `fibonacci`

斐波那契数是由初始项 `F0=0`、`F1=1` 和二阶递推关系 `Fn=Fn−1+Fn−2` 定义的整数序列。

```
>>> [fibonacci(x) for x in range(10)]
```

执行上述代码片段后，得到以下输出 −

```
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

#### `tribonacci`

特里波那契数是由初始项 `F0=0`、`F1=1`、`F2=1` 和三阶递推关系 `Fn=Fn-1+Fn-2+Fn-3` 定义的整数序列。

```
>>> tribonacci(5, Symbol('x'))
```

上述代码片段给出的输出等价于以下表达式 −

```
x⁸ + 3*x⁵ + 3*x²
```

```
>>> [tribonacci(x) for x in range(10)]
```

执行上述代码片段后，得到以下输出 −

```
[0, 1, 1, 2, 4, 7, 13, 24, 44, 81]
```

### 杂项函数

以下是一些常用函数的列表 −

- `Min` − 返回列表中的最小值。命名为 `Min` 是为了避免与内置函数 `min` 冲突。
- `Max` − 返回列表中的最大值。命名为 `Max` 是为了避免与内置函数 `max` 冲突。
- `root` − 返回 `x` 的 `n` 次方根。
- `sqrt` − 返回 `x` 的主平方根。
- `cbrt` − 该函数计算 `x` 的主立方根（`x**Rational(1,3)` 的快捷方式）。

以下是上述杂项函数的示例及其相应输出 −

```
>>> Min(pi,E)
```

```
e
```

```
>>> Max(5, Rational(11,2))
```

```
11/2
```

```
>>> root(7,Rational(1,2))
```

```
49
```

```
>>> sqrt(2)
```

```
√2
```

```
>>> cbrt(1000)
```

```
10
```

## 第 17 章：四元数

在数学中，四元数系统是复数的扩展。每个四元数对象包含四个标量变量和四个维度，一个实数维度和三个虚数维度。

四元数由以下表达式表示 −

`q=a+bi+cj+dk`

其中 `a`、`b`、`c` 和 `d` 是实数，`i`、`j`、`k` 是四元数单位，满足 `i²==j²==k²==ijk`

`sympy.algebras.quaternion` 模块包含一个 `Quaternion` 类。

```
>>> from sympy.algebras.quaternion import Quaternion
>>> q=Quaternion(2,3,1,4)
>>> q
```

上述代码片段给出的输出等价于以下表达式 −

```
2+3i+1j+4k
```

四元数用于纯数学以及应用数学、计算机图形学、计算机视觉等领域。

```
>>> from sympy import *
>>> x=Symbol('x')
>>> q1=Quaternion(x**2, x**3, x)
>>> q1
```

上述代码片段给出的输出等价于以下表达式 −

```
x² + x³*i+x*j+0*k
```

四元数对象也可以具有虚数系数

```
>>> q2=Quaternion(2,(3+2*I), x**2, 3.5*I)
>>> q2
```

上述代码片段给出的输出等价于以下表达式 −

```
2+(3+2i)i+x²j+3.5ik
```

### `add()`

`Quaternion` 类中提供的此方法执行两个 `Quaternion` 对象的加法。

```
>>> q1=Quaternion(1,2,3,4)
>>> q2=Quaternion(4,3,2,1)
>>> q1.add(q2)
```

上述代码片段给出的输出等价于以下表达式 −

```
5+5i+5j+5k
```

可以向 `Quaternion` 对象中添加数字或符号。

```
>>> q1+2
```

执行上述代码片段后，得到以下输出 −

```
3+2i+3j+4k
```

```
>>> q1+x
```

执行上述代码片段后，得到以下输出 −

```
(x+1)+2i+3j+4k
```

### `mul()`

此方法执行两个四元数对象的乘法。

```
>>> q1=Quaternion(1,2,1,2)
>>> q2=Quaternion(2,4,3,1)
>>> q1.mul(q2)
```

上述代码片段给出的输出等价于以下表达式 −

```
(−11)+3i+11j+7k
```

### `inverse()`

此方法返回四元数对象的逆。

```
>>> q1.inverse()
```

上述代码片段给出的输出等价于以下表达式 −

```
1/10 + (−1/5)i + (−1/10)j + (−1/5)k
```

### `pow()`

此方法返回四元数对象的幂。

```
>>> q1.pow(2)
```

执行上述代码片段后，得到以下输出 −

```
(−8)+4i+2j+4k
```

### `exp()`

此方法计算 `Quaternion` 对象的指数，即 `e^q`

```
>>> q=Quaternion(1,2,4,3)
>>> q.exp()
```

执行上述代码片段后，得到以下输出 −

```
e*cos(√29) + (2/√29)*e*sin(√29)i + (4/√29)*e*sin(√29)j + (3/√29)*e*sin(√29)k
```

## 第 18 章：求解器

由于符号 `=` 和 `==` 在 Python 中被定义为赋值和相等运算符，因此不能用于构建符号方程。SymPy 提供了 `Eq()` 函数来建立方程。

```
>>> from sympy import *
>>> x,y=symbols('x y')
>>> Eq(x,y)
```

上述代码片段给出的输出等价于以下表达式 −

```
x = y
```

由于 `x=y` 当且仅当 `x-y=0` 时成立，因此上述方程可以写成 −

```
>>> Eq(x-y,0)
```

上述代码片段给出的输出等价于以下表达式 −

```
x − y = 0
```

SymPy 中的求解器模块提供了 `solveset()` 函数，其原型如下 −

`solveset(equation, variable, domain)`

domain 默认为 `S.Complexes`。使用 `solveset()` 函数，我们可以如下求解代数方程 −

```
>>> solveset(Eq(x**2-9,0), x)
```

得到以下输出 −

```
{−3, 3}
```

```
>>> solveset(Eq(x**2-3*x, -2),x)
```

执行上述代码片段后，得到以下输出 −

```
{1,2}
```

`solveset` 的输出是一个解的 `FiniteSet`。如果没有解，则返回 `EmptySet`

```
>>> solveset(exp(x),x)
```

执行上述代码片段后，得到以下输出 −

```
∅
```

### 线性方程

我们需要使用 `linsolve()` 函数来求解线性方程。

例如，方程如下 −

```
x-y=4
x+y=1
```

```
>>> from sympy import *
>>> x,y=symbols('x y')
>>> linsolve([Eq(x-y,4),Eq( x + y ,1) ], (x, y))
```

执行上述代码片段后，得到以下输出 −

```
{(5/2, −3/2)}
```

`linsolve()` 函数还可以求解以矩阵形式表示的线性方程。

```
>>> a,b=symbols('a b')
>>> a=Matrix([[1,-1],[1,1]])
>>> b=Matrix([4,1])
>>> linsolve([a,b], (x,y))
```

如果执行上述代码片段，我们得到以下输出 −

```
{(5/2, −3/2)}
```

### 非线性方程

为此，我们使用 `nonlinsolve()` 函数。本示例的方程 −

```
a²+a=0

a-b=0
```

```
>>> a,b=symbols('a b')
>>> nonlinsolve([a**2 + a, a - b], [a, b])
```

如果执行上述代码片段，我们得到以下输出 −

```
{(−1,−1),(0,0)}
```

### 微分方程

首先，通过向 `symbols` 函数传递 `cls=Function` 来创建一个未定义的函数。要解微分方程，请使用 `dsolve`。

```
>>> x=Symbol('x')
>>> f=symbols('f', cls=Function)
>>> f(x)
```

执行上述代码片段后，得到以下输出 −

```
f(x)
```

这里 `f(x)` 是一个未求值的函数。其导数如下 −

```
>>> f(x).diff(x)
```

上述代码片段给出的输出等价于以下表达式 −

```
d/dx f(x)
```


 
我们首先创建与以下微分方程对应的 `Eq` 对象

```
>>> eqn=Eq(f(x).diff(x)-f(x), sin(x))
>>> eqn
```

上述代码片段的输出等价于以下表达式 −

```
−f(x)+d/dx f(x)=sin(x)
```

```
>>> dsolve(eqn, f(x))
```

上述代码片段的输出等价于以下表达式 −

```
f(x)=(c₁−e⁻ˣsin(x)/2−e⁻ˣcos(x)/2)eˣ
```

## 第 19 章：绘图

SymPy 使用 Matplotlib 库作为后端来渲染数学函数的二维和三维图形。确保 Matplotlib 在当前 Python 安装中可用。如果没有，请使用以下命令安装 −

```
pip install matplotlib
```

绘图功能定义在 `sympy.plotting` 模块中。绘图模块中包含以下函数 −

1. `plot` − 二维线图
2. `plot3d` − 三维线图
3. `plot_parametric` − 二维参数图
4. `plot3d_parametric` − 三维参数图

`plot()` 函数返回一个 `Plot` 类的实例。一个图形可以包含一个或多个 SymPy 表达式。虽然它能够使用 Matplotlib 作为后端，但也可以使用其他后端，如 texplot、pyglet 或 Google charts API。

```
plot(expr, range, kwargs)
```

其中 `expr` 是任何有效的 SymPy 表达式。如果未指定，range 默认使用 `(-10, 10)`。

以下示例绘制 `x**2` 在 `range(-10,10)` 中每个值的图像 −

```
>>> from sympy.plotting import plot
>>> from sympy import *
>>> x=Symbol('x')
>>> plot(x**2, line_color='red')
```

![Range Tuple](img/image_rsrc1YH.jpg)

要在相同范围内绘制多个图形，在范围元组之前给出多个表达式。

```
>>> plot( sin(x),cos(x), (x, -pi, pi))
```

![Separate Range](img/image_rsrc1YJ.jpg)

您还可以为每个表达式指定不同的范围。

```
plot((expr1, range1), (expr2, range2))
```

下图绘制了不同范围内的 `sin(x)` 和 `cos(x)`。

```
>>> plot( (sin(x),(x, -2*pi, 2*pi)),(cos(x), (x, -pi, pi)))
```

![Plot Function](img/image_rsrc1YK.jpg)

以下可选关键字参数可以在 `plot()` 函数中指定。

1. `line_color` − 指定图线的颜色。
2. `title` − 要显示为标题的字符串
3. `xlabel` − 要显示为 X 轴标签的字符串
4. `ylabel` − 要显示为 y 轴标签的字符串

```
>>> plot( (sin(x),(x, -2*pi, 2*pi)),(cos(x), (x, -pi, pi)), line_color='red', title='SymPy plot example')
```

![Three Dimensional Plot](img/image_rsrc1YM.jpg)

`plot3d()` 函数渲染三维图形。

```
plot3d(expr, xrange, yrange, kwargs)
```

以下示例绘制三维曲面图 −

```
>>> from sympy.plotting import plot3d
>>> x,y=symbols('x y')
>>> plot3d(x*y, (x, -10,10), (y, -10,10))
```

![2D Plot](img/image_rsrc1YN.jpg)

与二维图形一样，三维图形也可以有多个具有不同范围的图形。

```
>>> plot3d(x*y, x/y, (x, -5, 5), (y, -5, 5))
```

![3 Dimensional Parametric Line Plot](img/image_rsrc1YP.jpg)

`plot3d_parametric_line()` 函数渲染三维参数线图。

```
>>> from sympy.plotting import plot3d_parametric_line
>>> plot3d_parametric_line(cos(x), sin(x), x, (x, -5, 5))
```

![Parametric Surface Plot](img/image_rsrc1YR.jpg)

要绘制参数曲面图，请使用 `plot3d_parametric_surface()` 函数。

```
plot3d_parametric_surface(xexpr, yexpr, zexpr, rangex, rangey, kwargs)
```

```
>>> from sympy.plotting import plot3d_parametric_surface
>>> plot3d_parametric_surface(cos(x+y), sin(x-y), x-y, (x, -5, 5), (y, -5, 5))
```

![Plot 3D Parametric Surface Function](img/image_rsrc1YS.jpg)

## 第 20 章：实体

SymPy 中的几何模块允许创建二维实体，如直线、圆等。然后我们可以获取关于它们的信息，如检查共线性或查找交点。

### 点

`Point` 类表示欧几里得空间中的一个点。以下示例检查点的共线性 −

```
>>> from sympy.geometry import Point
>>> from sympy import *
>>> x=Point(0,0)
>>> y=Point(2,2)
>>> z=Point(4,4)
>>> Point.is_collinear(x,y,z)
```

输出

```
True
```

```
>>> a=Point(2,3)
>>> Point.is_collinear(x,y,a)
```

输出

```
False
```

`Point` 类的 `distance()` 方法计算两点之间的距离

```
>>> x.distance(y)
```

输出

```
2√2
```

距离也可以用符号表示。

### 直线

`Line` 实体由两个 `Point` 对象获得。如果两条直线相交，`intersection()` 方法返回交点。

```
>>> from sympy.geometry import Point, Line
>>> p1, p2=Point(0,5), Point(5,0)
>>> l1=Line(p1,p2)
>>> l2=Line(Point(0,0), Point(5,5))
>>> l1.intersection(l2)
```

输出

```
[Point2D(5/2, 5/2)]
```

```
>>> l1.intersection(Line(Point(0,0), Point(2,2)))
```

输出

```
[Point2D(5/2, 5/2)]
```

```
>>> x,y=symbols('x y')
>>> p=Point(x,y)
>>> p.distance(Point(0,0))
```

输出

```
√(x²+y²)
```

### 三角形

此函数从三个点对象构建三角形实体。

```
Triangle(a,b,c)
```

```
>>> t=Triangle(Point(0,0),Point(0,5), Point(5,0))
>>> t.area
```

输出

```
-25/2
```

### 椭圆

椭圆几何实体通过传递对应于中心的 `Point` 对象以及水平半径和垂直半径的两个数字来构造。

```
ellipse(centre, hradius, vradius)
```

```
>>> from sympy.geometry import Ellipse, Line
>>> e=Ellipse(Point(0,0),8,3)
>>> e.area
```

输出

```
24π
```

`vradius` 可以通过使用偏心率参数间接提供。

```
>>> e1=Ellipse(Point(2,2), hradius=5, eccentricity=Rational(3,4))
>>> e1.vradius
```

输出

```
5√7/4
```

椭圆的远拱点是焦点与轮廓之间的最大距离。

```
>>> e1.apoapsis
```

输出

```
35/4
```

以下语句计算椭圆的周长 −

```
>>> e1.circumference
```

输出

```
20E(9/16)
```

椭圆的 `equation` 方法返回椭圆的方程。

```
>>> e1.equation(x,y)
```

输出

```
(x/5−2/5)²+16(y−2)²/175−1
```

## 第 21 章：集合

在数学中，集合是一个定义明确的、由不同对象组成的集合，这些对象可以是数字、人、字母表中的字母，甚至其他集合。集合也是 Python 中的内置类型之一。SymPy 提供了一个集合模块。它包含不同类型集合的定义，并具有执行集合操作（如交集、并集等）的功能。

`Set` 是 SymPy 中任何其他类型集合的基类。请注意，它与 Python 的内置 `set` 数据类型不同。`Interval` 类表示实数区间，其 `boundary` 属性返回一个 `FiniteSet` 对象。

```
>>> from sympy import Interval
>>> s=Interval(1,10).boundary
>>> type(s)
```

`sympy.sets.sets.FiniteSet`

`FiniteSet` 是离散数字的集合。它可以从任何序列对象（如列表或字符串）获得。

```
>>> from sympy import FiniteSet
>>> FiniteSet(range(5))
```

输出

```
{{0,1,...,4}}
```

```
>>> numbers=[1,3,5,2,8]
>>> FiniteSet(*numbers)
```

输出

```
{1,2,3,5,8}
```

```
>>> s="HelloWorld"
>>> FiniteSet(*s)
```

输出

```
{H,W,d,e,l,o,r}
```

请注意，与内置集合一样，SymPy 的 `Set` 也是不同对象的集合。

`ConditionSet` 是满足给定条件的元素集合

```
>>> from sympy import ConditionSet, Eq, Symbol
>>> x=Symbol('x')
>>> s=ConditionSet(x, Eq(x**2-2*x,0), Interval(1,10))
>>> s
```

输出

```
{x∣x∈[1,10]∧x²−2x=0}
```

`Union` 是一个复合集合。它包含两个集合中的所有元素。请注意，在两个集合中都存在的元素在并集中只会出现一次。

```
>>> from sympy import Union
>>> l1=[3,1,5,7]
>>> l2=[9,7,2,1]
>>> a=FiniteSet(*l1)
>>> b=FiniteSet(*l2)
>>> Union(a,b)
```

另一方面，`Intersection` 只包含在两个集合中都存在的元素。

```
>>> from sympy import Intersection
>>> Intersection(a,b)
```

`ProductSet` 对象表示两个集合中元素的笛卡尔积。

```
>>> from sympy import ProductSet
>>> l1=[1,2]
>>> l2=[2,3]
>>> a=FiniteSet(*l1)
>>> b=FiniteSet(*l2)
>>> set(ProductSet(a,b))
```

`Complement(a,b)` 保留 a 中的元素，排除与 b 集合共有的元素。

```
>>> from sympy import Complement
>>> l1=[3,1,5,7]
```


 
 ```
>>> l2=[9,7,2,1]

>>> a=FiniteSet(*l1)

>>> b=FiniteSet(*l2)

>>> Complement(a,b), Complement(b,a)
```

`SymmetricDifference` 集合只包含两个集合中不共有的元素。

```
>>> from sympy import SymmetricDifference

>>> l1=[3,1,5,7]

>>> l2=[9,7,2,1]

>>> a=FiniteSet(*l1)

>>> b=FiniteSet(*l2)

>>> SymmetricDifference(a,b)
```

输出

```
{2,3,5,9}
```

## 第 22 章：打印输出

SymPy 中有多种打印输出器可用。以下是部分列表：

1. `str`
2. `srepr`
3. ASCII 美化打印器
4. Unicode 美化打印器
5. LaTeX
6. MathML
7. Dot

SymPy 对象也可以作为输出发送到各种语言的代码中，例如 C、Fortran、Javascript、Theano 和 Python。

SymPy 使用 Unicode 字符来渲染美化打印输出。如果你使用 Python 控制台执行 SymPy 会话，调用 `init_session()` 函数可以激活最佳的美化打印环境。

```
>>> from sympy import init_session

>>> init_session()
```

IPython console for SymPy 1.5.1 (Python 3.7.4-64-bit) (ground types: python).

执行了以下命令：

```
>>> from __future__ import division

>>> from sympy import *

>>> x, y, z, t = symbols('x y z t')

>>> k, m, n = symbols('k m n', integer=True)

>>> f, g, h = symbols('f g h', cls=Function)

>>> init_printing()
```

文档可在 https://docs.sympy.org/1.5.1/ 找到。

```
>>> Integral(sqrt(1/x),x)
```

∫

1

x

−

−

√

dx

∫1���

如果未安装 LATEX，但安装了 Matplotlib，则将使用 Matplotlib 渲染引擎。如果未安装 Matplotlib，则使用 Unicode 美化打印器。不过，Jupyter notebook 使用 MathJax 来渲染 LATEX。

在不支持 Unicode 的终端中，将使用 ASCII 美化打印器。

![ASCII 美化打印器](img/image_rsrc1YT.jpg)

要使用 ASCII 打印器，请使用 `pprint()` 函数，并将 `use_unicode` 属性设置为 `False`

```
>>> pprint(Integral(sqrt(1/x),x),use_unicode=False)
```

![Unicode 美化打印器](img/image_rsrc1YU.jpg)

Unicode 美化打印器也可以通过 `pprint()` 和 `pretty()` 访问。如果终端支持 Unicode，则会自动使用。如果 `pprint()` 无法检测到终端支持 Unicode，你可以传递 `use_unicode=True` 来强制使用 Unicode。

要获取表达式的 LATEX 形式，请使用 `latex()` 函数。

```
>>> print(latex(Integral(sqrt(1/x),x)))
```

\int \sqrt{\frac{1}{x}}\, dx

你也可以使用 mathml 打印器。为此，导入 `print_mathml` 函数。字符串版本由 `mathml()` 函数获取。

```
>>> from sympy.printing.mathml import print_mathml

>>> print_mathml(Integral(sqrt(1/x),x))
```

<apply>

<int/>

<bvar>

<ci>x</ci>

</bvar>

<apply>

<root/>

<apply>

<power/>

<ci>x</ci>

<cn>-1</cn>

</apply>

</apply>

</apply>

```
>>> mathml(Integral(sqrt(1/x),x))
```

'<apply><int/><bvar><ci>x</ci></bvar><apply><root/><apply><power/><ci>x</ci><cn>-1</cn></apply></apply></apply>'
