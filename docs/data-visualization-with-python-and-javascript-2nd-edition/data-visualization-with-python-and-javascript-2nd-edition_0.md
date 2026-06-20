
![](img/cover.png)

# 使用 Python 和 JavaScript 进行数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com/)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或`corporate@oreilly.com`。

*   组稿编辑：Michelle Smith
*   开发编辑：Shira Evans
*   生产编辑：Greg Hyman
*   内页设计师：David Futato
*   封面设计师：Karen Montgomery
*   插画师：Kate Dullea
*   2016 年 7 月：第一版
*   2022 年 12 月：第二版

# 早期发布版本修订历史

*   2021-09-29：首次发布
*   2021-12-02：第二次发布
*   2022-01-26：第三次发布
*   2022-02-25：第四次发布
*   2022-03-25：第五次发布
*   2022-05-06：第六次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098111878`](http://oreilly.com/catalog/errata.csp?isbn=9781098111878)。

O’Reilly 标志是 O’Reilly Media, Inc.的注册商标。*《使用 Python 和 JavaScript 进行数据可视化》*、封面图片及相关商业外观是 O’Reilly Media, Inc.的商标。

尽管出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-11180-9

# 第 1 章 Python 与 JavaScript 之间的语言学习桥梁

本书最具雄心的方面可能是它涉及两种编程语言。而且，它只要求你精通其中一种语言。这之所以可能，是因为 Python 和 JavaScript（JS）是相当简单的语言，且有很多共同点。本章旨在找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一种语言中获得的核心技能可以轻松应用于另一种语言。

在展示两种语言的关键相似点和不同点之后，我将展示如何为 Python 和 JS 设置学习环境。本章的大部分内容将处理核心语法和概念差异，然后介绍我在进行数据可视化工作时经常使用的一些模式和惯用法。

## 相似点与不同点

除了语法差异，Python 和 JavaScript 实际上有很多共同点。短暂适应后，切换使用它们几乎可以无缝衔接。^(1) 让我们从数据可视化从业者的角度来比较一下这两种语言：

主要相似点如下：

*   两者都不需要编译步骤即可工作（即它们是解释型语言）。
*   两者都可以与交互式解释器一起使用，这意味着你可以输入代码行并立即看到结果。
*   两者都有垃圾回收机制。
*   两种语言都没有头文件、包样板代码等。
*   两者主要使用文本编辑器开发——而非 IDE。
*   在两者中，函数都是一等公民，可以作为参数传递。

关键不同点如下：

*   可能最大的不同是 JavaScript 是[单线程且非阻塞的](http://bit.ly/1tADn8E)，使用异步 I/O。这意味着像文件访问这样简单的事情也需要使用回调函数。
*   JS 主要用于网络开发，直到最近还局限于浏览器环境，^(2) 而 Python 则几乎无处不在。
*   JS 是网络浏览器中唯一的一等语言，Python 则被排除在外。
*   Python 拥有全面的标准库，而 JS 只有一组有限的实用对象（例如`JSON`、`Math`）。
*   Python 拥有相当经典的面向对象类，而 JS 使用原型。
*   JS 缺乏重量级的通用数据处理库。^(3)

这里的差异强调了本书需要双语的原因。JavaScript 在浏览器数据可视化领域的垄断地位需要一个传统的数据处理技术栈来补充。而 Python 拥有最好的技术栈。

## 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与它们进行交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过浏览器控制台访问，该控制台通常内置于开发工具中。在本节中，我们将了解如何启动解释器会话并开始尝试你的代码。

#### Python

目前最好的命令行 Python 解释器是[IPython](http://ipython.org/)，它有三种形式：基本的终端版本、增强的图形版本和基于浏览器的笔记本。自 4.0 版本以来，后两者已独立为[Jupyter](https://jupyter.org/)项目。Jupyter 笔记本是一个相当出色且相当新的创新，提供了一个基于浏览器的交互式计算环境。不同版本各有优缺点。命令行版本最适合快速解决棘手问题，但缺少一些花哨功能，特别是借助[*Matplotlib*](http://matplotlib.org/)及其相关库的嵌入式绘图功能。这使得它对于基于[*Pandas*的数据处理](http://pandas.pydata.org/)和数据可视化工作来说并非最佳选择。另外两种版本都比基本解释器更适合多行编码（例如尝试函数），但我发现图形化的 Qt 控制台更直观，因为它具有熟悉的命令行而非可执行单元格。^(4) Notebook 的巨大优势在于会话持久性和网络访问的可能性。^(5) 轻松共享包含嵌入式数据可视化的编程会话，使得笔记本成为极佳的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都附带了 Jupyter 笔记本。

你可以像这样在命令行启动`ipython`会话：

```
$ ipython
```

要启动 Jupyter 笔记本，只需在命令行运行`jupyter`。

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

然后在浏览器中打开指定的 URL（本例中为 http://localhost:8888）的标签页，开始阅读或编写 Python 笔记本。

### JavaScript

有很多方法可以在不启动服务器的情况下尝试 JavaScript 代码，尽管启动服务器也并不困难。因为 JavaScript 解释器内置于所有现代网络浏览器中，所以有许多网站允许你尝试 JavaScript 代码片段以及 HTML 和 CSS，并查看结果。[*Codepen*](https://codepen.io/accounts/signup/user/free)是一个不错的选择。这些网站非常适合共享代码和尝试代码片段，通常只需点击几下鼠标就可以添加* D3.js*等库。




如果你想尝试单行代码或检查实时代码的状态，基于浏览器的控制台是你的最佳选择。使用 Chrome 时，你可以通过组合键 `Ctrl-Shift-J` 访问控制台。除了尝试小型 JS 代码片段，控制台还允许你深入查看作用域内的任何对象，揭示其方法和属性。这是检查实时对象状态和搜索错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你喜爱的编辑环境的功能，例如代码检查、熟悉的键盘快捷键等（参见[待补充链接]）。在线编辑器往往比较基础，至少可以说是这样。如果你预计会进行长时间的 JavaScript 会话，并想使用你喜爱的编辑器，最好的选择是运行本地服务器。

首先，创建一个项目目录——例如名为 *sandpit*——并添加一个包含 JS 脚本的最小 HTML 文件：

```
sandpit
├── index.html
└── script.js
```

*index.html* 文件只需要几行代码，包含一个可选的 `div` 占位符，你可以在此基础上开始构建可视化或尝试一些 DOM 操作。

```html
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

然后，你可以在 *script.js* 文件中添加一些 JavaScript 代码：

```javascript
// script.js
var data = [3, 7, 2, 9, 1, 11];
var sum = 0;
data.forEach(function(d){
    sum += d;
});

console.log('Sum = ' + sum);
// outputs 'Sum = 33'
```

在项目目录中使用 Python 的 `http` 模块启动开发服务器：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

然后在浏览器中打开 *[*http://localhost:8000*](http://localhost:8000)*，按下 `Ctrl-Shift-J`（在 OS X 上为 `Cmd-Opt-J`）访问控制台，你应该会看到 图 1-1，显示了脚本的日志输出（更多详情请参见[待补充链接]）。

![dvpj 0201](img/dvpj_0201.png)

###### 图 1-1\. 输出到 Chrome 控制台

既然我们已经了解了如何运行示例代码，让我们开始在 Python 和 JavaScript 之间搭建桥梁。首先，我们将介绍两者在语法上的基本差异。正如你将看到的，这些差异相当小，很容易掌握。

## 基础桥接工作

在本节中，我将对比这两种语言编程的基本要素。

### 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有点自由散漫（人们通常默认使用像 React 这样的大型库所使用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）。我建议熟悉 PEP-8，但不要完全受其约束。它在大多数事情上是正确的，但这里有一些个人选择的空间。这里有一个方便的在线检查器 [here](http://pep8online.com/)，它会发现任何违反 PEP-8 的行为。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 没那么严格，但两个空格是最常见的缩进方式。

JavaScript 最近新增的一项（Ecmascript 5）是 `'use strict'` 指令，它强制执行严格模式。这种模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈建议使用它。要使用它，只需将字符串放在函数或模块的顶部：

```javascript
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {});
```

### 驼峰命名法与下划线

JS 传统上使用驼峰命名法（例如 `processStudentData`）来命名变量，而 Python 根据 PEP-8，在其变量名中使用下划线（例如 `process_student_data`）（参见示例 1-3 和 1-4 的 B 部分）。按照惯例（在 Python 生态系统中，惯例比 JS 更重要），Python 使用大写的驼峰命名法来声明类（参见以下示例），常量使用大写字母，其他所有内容使用下划线：

```python
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

### 导入模块，包含脚本

在代码中使用其他库，无论是自己的还是第三方的，都是现代编程的基础，这使得直到最近 JavaScript 才有专门的方法来做到这一点这一点更加令人惊讶。^(6) Python 有一个简单的导入系统，总体上运行良好。

JavaScript 方面的好消息是，自 Ecmascript 6 以来，JavaScript 已经解决了这个问题，增加了用于封装模块的 `import` 和 `export` 语句。Ecmascript 6 很快将获得浏览器支持，但截至 2021 年底，为了跨浏览器支持，你需要一个转换器将其转换为 Ecmascript 5，例如 [Babel.js](https://babeljs.io/)。与此同时，尽管已经有许多尝试创建合理的客户端模块系统的尝试，但没有一个真正达到临界规模，而且都有点使用不便。目前，我建议使用成熟的 HTML `<script>` 标签来包含脚本。因此，要包含 D3 可视化库，你需要将此标签添加到你的主 HTML 文件中，通常是 *index.html*：

```html
<!DOCTYPE html>
<meta charset="utf-8">
...
  <script src="http://d3js.org/d3.v7.min.js"></script>
```

你可以在 HTML 文件中的任何位置包含脚本，但最佳实践是在 body（div 标签等）部分之后添加脚本。^(7) 请注意，`<script>` 标签的顺序很重要。如果一个脚本依赖于某个模块（例如，它使用 D3 库），那么它的 `<script>` 标签必须放在该模块的标签之后。换句话说，大型库脚本，如 jQuery 和 D3，将首先被包含。

Python 自带“电池”，提供了一套全面的库，涵盖从扩展数据容器（`collections`）到处理 CSV 文件族（`csv`）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入它：

```python
In [1]: import sys

In [2]: sys.platform
Out[2]: 'linux'
```

如果你不想导入整个库或想使用别名，你可以使用 `as` 和 `from` 关键字：

```python
import pandas as pd
from csv import DictWriter, DictReader
from numpy import * 

df = pd.read_json('data.json')
reader = DictReader('data.csv')
md = median([12, 56, 44, 33])
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO1-1)

这会将模块中的所有变量导入到当前命名空间，这几乎总是一个坏主意。其中一个变量可能会掩盖现有的变量，而且这违背了 Python 的最佳实践，即“显式优于隐式”。这条规则的一个例外是，如果你正在交互式地使用 Python 解释器。在这种有限的情况下，导入库中的所有函数以减少按键次数可能是有意义的；例如，如果进行一些 Python 数学黑客工作，导入所有数学函数（`from math import *`）。

如果你导入一个非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包含：

*   包含导入模块的目录（当前目录）

*   `PYTHOPATH` 变量，包含一个目录列表

*   依赖于安装的默认路径，使用 `pip` 或 `easy_install` 安装的库通常会放在这里

大型库通常被打包，分成子模块。这些子模块通过点表示法访问：

```python
import matplotlib.pyplot as plt
```

包是通过 *__init__.py* 文件从文件系统构建的，通常是空的，如 示例 1-1 所示。init 文件的存在使目录对 Python 的导入系统可见。

##### 示例 1-1\. 构建一个 Python 包




```
mypackage
├── __init__.py
...
├── core
│   └── __init__.py
│   ...
...
└── io
    ├── __init__.py
    └── api.py
    ...
    └── tests
        └── __init__.py
        └── test_data.py
        └── test_excel.py 
        ...
...
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO2-1)

你可以使用 `from mypackage.io.tests import test_excel` 来导入此模块。

你可以从根目录（即示例 1-1 中的`mypackage`）使用点表示法访问`sys.path`上的包。`import`的一个特殊情况是包内引用。示例 1-1 中的`test_excel.py`子模块可以绝对和相对地导入`mypackage`包中的子模块：

```
from mypackage.io.tests import test_data 
from . import test_data 
import test_data 
from ..io import api 
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-1)

从包的顶级目录绝对导入`test_data.py`模块。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-2)

显式（`. import`）和隐式相对导入。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-4)

从`tests`的兄弟包进行相对导入。

### 保持命名空间整洁

Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将使用点表示法（例如，`foo.baa`）从导入模块的命名空间访问它们。这种全局命名空间的模块化被公认为一件非常好的事情，并且体现了 Python 的一个关键原则：显式语句优于隐式语句的重要性。在分析某人的 Python 代码时，你应该能够准确地看到一个类、函数或变量来自哪里。同样重要的是，保留命名空间限制了变量冲突或被遮蔽的可能性——随着代码库变大，这是一个潜在的重大问题。

JavaScript 的主要批评之一，也是公正的批评，是它对命名空间约定的处理过于随意。最突出的例子是，在函数外部声明的变量或缺少`var`关键字^(8)的变量是全局的，而不是局限于声明它们的脚本。如果你能处理设置现代模块化 JavaScript 的开销，你就能获得类似 Python 的封装，包括导入和导出的变量。虽然保持简单并使用 JavaScript 脚本时，有各种方法可以纠正这种情况，但我使用并推荐的方法是将每个脚本设为一个自调用函数。这使得通过`var`声明的所有变量都是脚本/函数的局部变量，防止它们污染全局命名空间。新的 JavaScript [`let`](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var)关键字是块作用域的，几乎总是比`var`更可取。任何你希望其他脚本可用的对象、函数和变量都可以附加到全局命名空间中的一个对象上。

示例 1-2 演示了一个模块模式。样板头和尾（标记为![1](img/1.png)和![3](img/3.png)）有效地创建了一个封装的模块。这种模式远非模块化 JavaScript 的完美解决方案，但在我所知的范围内，它是 Ecmascript 6 和浏览器专用导入系统成为标准之前的最佳折衷方案。一个明显的缺点是模块是全局命名空间的一部分，这意味着与 Python 不同，不需要显式导入它。

##### 示例 1-2. JavaScript 的模块模式

```
(function(nbviz) { 
    'use strict';
    // ...
    nbviz.updateTimeChart = function(data) { 
    // ...
}(window.nbviz = window.nbviz || {})); 
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-1)

接收全局`nbviz`对象。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-2)

将`updateTimeChart`方法附加到全局`nbviz`对象，有效地*导出*它。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-3)

如果全局（window）命名空间中存在`nbviz`对象，则将其传递给模块函数；否则，将其添加到全局命名空间。

### 输出“Hello World!”

迄今为止，任何编程语言最受欢迎的初始演示都是让它以某种形式打印或输出“Hello World!”，所以让我们从 Python 和 JavaScript 的输出开始。

Python 的输出再简单不过了，但版本 3 对`print`语句进行了更改，使其成为一个正式的函数：^(9)

```
#### In Python 2*
print 'Hello World!'

#### In Python 3+
print('Hello World!')
```

你可以通过从`__future__`模块导入，在 Python 2 中使用 Python 3 的 print 函数：

```
from __future__ import print_function
```

如果你没有使用 Python 3，那么这是一个明智的方法，但我强烈建议升级到更新的 Python。

JavaScript 没有 print 函数，但你可以将输出记录到浏览器控制台：

```
console.log('Hello World!);
```

### 简单数据处理

了解语言差异的一个好方法是查看用两种语言编写的相同函数。示例 1-3 和 1-4 分别展示了 Python 和 JavaScript 中一个小型、人为设计的数据处理示例。我们将用它们来比较 Python 和 JS 的语法。

##### 示例 1-3. 使用 Python 进行简单数据处理

```
#### A
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1,  'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]

#### B
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ Perform some basic stats on some student data. """

    # C
    for sdata in data:
        av = sum(sdata['scores'])/float(len(sdata['scores']))
        sdata['average'] = av

        if av > merit_threshold:
            sdata['assessment'] = 'passed with merit'
        elif av > pass_threshold:
            sdata['assessment'] = 'passed'
        else:
            sdata['assessment'] = 'failed'
        # D
        print("%s's (id: %d) final assessment is: %s"%(
          sdata['name'], sdata['id'], sdata['assessment'].upper()))

#### E
if __name__ == '__main__':
    process_student_data(student_data)
```

##### 示例 1-4. 使用 JavaScript 进行简单数据处理



```
// A（注意键名中刻意且有效的不一致性：部分加引号，部分不加引号）
var studentData = [
    {name: 'Bob', id:0, 'scores':[68, 75, 76, 81]},
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', id:2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},
];

// B
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?\
    passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?\
    meritThreshold: 75;

    // C
    data.forEach(function(sdata){
        var av = sdata.scores.reduce(function(prev, current){
            return prev+current;
        },0) / sdata.scores.length;
        sdata.average = av;

        if(av > meritThreshold){
            sdata.assessment = 'passed with merit';
        }
        else if(av > passThreshold){
            sdata.assessment = 'passed';
        }
        else{
            sdata.assessment = 'failed';
        }
        // D
        console.log(sdata.name + "'s (id: " + sdata.id +
          ") final assessment is: " +
            sdata.assessment.toUpperCase());
    });

}

// E
processStudentData(studentData);
```

### 字符串构造

示例 1-3 和 1-4 中的 D 部分展示了向控制台或终端打印输出的标准方式。JavaScript 没有 `print` 语句，但会通过 `console` 对象将内容记录到浏览器的控制台。

```
console.log(sdata.name + "'s (id: " + sdata.id +
  ") final assessment is: " + sdata.assessment.toUpperCase());
```

请注意，整型变量 `id` 会被强制转换为字符串，从而允许进行拼接。Python 不执行这种隐式强制转换，因此以这种方式尝试将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数之一来显式转换为字符串形式。

在 示例 1-3 的 A 部分中，输出字符串是使用 C 类型格式化构建的。字符串（`%s`）和整数（`%d`）占位符由一个最终的元组（`%(…)`）提供：

```
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，如下方代码块所示。它使用起来需要多花一点功夫，但非常值得。日志记录使你能够灵活地将输出定向到文件和/或屏幕，调整日志级别以优先处理某些信息，以及完成许多其他有用的事情。详情请查看[此处](https://docs.python.org/3/howto/logging.html)。

```
import logging
logger = logging.getLogger(__name__) 
//...
logger.debug('Some useful debugging output')
logger.info('Some general information')

// IN INITIAL MODULE
logging.basicConfig(level=logging.DEBUG) 
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-1)

创建一个以本模块命名的日志记录器。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-2)

你可以设置日志级别，以及一个输出文件（而不是默认的屏幕输出）。

### 显著空白与花括号

与 Python 最相关的语法特性是显著空白。像 C 和 JavaScript 这样的语言使用空白是为了可读性，并且可以很容易地压缩成一行，^(10) 而在 Python 中，前导空格用于表示代码块，移除它们会改变代码的含义。维护正确代码对齐所需的额外努力，通过提高可读性得到了充分的补偿——你阅读代码的时间远比编写代码的时间长，而 Python 易于阅读的特性可能是其库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP 8），我个人偏好使用所谓的*软制表符*，即你的编辑器插入（和删除）多个空格而不是一个制表符。^(11)

在以下代码中，`return` 语句的缩进按惯例必须是四个空格：^(12)

```
def doubler(x):
    return x * 2
#### |<-this spacing is important
```

JavaScript 不关心语句和变量之间的空格数量，它使用花括号来界定代码块，以下代码中的两个 doubler 函数是等效的：

```
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

人们大谈 Python 的空白，但我认识的大多数优秀程序员都会设置他们的编辑器来强制执行缩进的代码块和一致的外观。Python 只是强制执行了这种良好的实践。而且，重申一下，我认为 Python 代码极高的可读性对其极其健康的生态系统的贡献，与其简单的语法同等重要。

### 注释和文档字符串

要向代码添加注释，Python 使用井号，*#*：

```
#### ex.py, a single informative comment

data = {} # Our main data-ball
```

相比之下，JavaScript 使用 C 语言的惯例，即双反斜杠（*//*）或 */* … */* 用于多行注释：

```
// script.js, a single informative comment
/* A multiline comment block for
function descriptions, library script
headers, and the like */
let data = {}; // Our main data-ball
```

除了注释之外，为了保持其可读性和透明性的哲学，Python 按惯例拥有文档字符串（docstrings）。示例 1-3 中的 `process_student_data` 函数顶部有一行三引号文本，它将自动分配给函数的 `__doc__` 属性。你也可以使用多行文档字符串。

```
def doubler(x):
    """This function returns double its input."""
    return 2 * x

def sanitize_string(s):
    """This function replaces any string spaces
    with '-' after stripping any whitespace
    """
    return s.strip().replace(' ', '-')
```

养成使用文档字符串的习惯非常好，尤其是在协作工作时。大多数优秀的 Python 编辑工具集都能理解它们，并且它们也被像 [*Sphinx*](http://sphinx-doc.org/) 这样的自动文档库所使用。字符串字面量文档字符串可以通过函数或类的 `doc` 属性访问。

### 声明变量，let，var

JavaScript 使用 `let` 或 `var` 来声明变量。一般来说，`let` 几乎总是正确的选择。

严格来说，JS 语句应该以分号结尾，而不是像 Python 那样使用换行符。你会看到省略分号的例子，现代浏览器通常会正确处理。很少有边缘情况可能需要使用分号（例如，它可能会干扰移除空白的代码压缩器和压缩工具），但总的来说，我发现去掉杂乱并提高可读性是值得的妥协，即使不使用分号进行编码。

###### 提示

JavaScript 有*变量提升*，这意味着使用 `var` 声明的变量会在任何其他代码之前被处理。这意味着在函数中的任何地方声明它们都等同于在顶部声明它们。这可能导致奇怪的错误和混淆。显式地将 `var` 放在顶部可以避免这种情况，但最好使用现代的 `let` 并进行有作用域的声明。

### 字符串和数字

学生数据中使用的 *name* 字符串（参见示例 1-3 和 1-4 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的父级），^(13) 而在 Python 3 中则被解释为 Unicode（默认为 UTF-8）。^(14)



两种语言都允许使用单引号和双引号来表示字符串。如果想在字符串中包含单引号或双引号，则需要用另一种引号将其括起来，如下所示：

```
pub_name = "The Brewer's Tap"
```

示例 1-4 A 部分中的 `scores` 以 JavaScript 的单一数值类型——双精度 64 位（IEEE 754）浮点数存储。尽管 JavaScript 有一个 `parseInt` 转换函数，但当用于浮点数时，^(15) 它实际上只是一个舍入运算符，类似于 `floor`。解析后的 `number` 类型仍然是 `number`：

```
var x = parseInt(3.45); // 将 x '转换'为 3
typeof(x); // "number"
```

Python 有三种数值类型：32 位 `int`（学生成绩被转换为此类型）、与 JS 的 `number` 等效的 `float`（IEEE 754），以及用于任意精度整数运算的 `long`。这意味着 Python 可以表示任何整数，而 JavaScript 则更受限制。^(16) Python 的类型转换会改变类型：

```
foo = 3.4 # type(foo) -> float
bar = int(3.4) # type(bar) -> int
```

Python 和 JavaScript 数字的优点在于它们易于使用，并且通常能按预期工作。如果你需要更高效的处理，Python 有 `NumPy` 库，它允许对数值类型进行精细控制（你将在第 5 章中了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目，你基本上只能使用 64 位浮点数。

### 布尔值

Python 与 JavaScript 和 C 类语言的不同之处在于使用命名的布尔运算符。除此之外，它们的工作方式基本符合预期。下表给出了比较：

| **Python** | `bool` | `True` | `False` | `not` | `and` | `or` |
| --- | --- | --- | --- | --- | --- | --- |
| **JavaScript** | `boolean` | `true` | `false` | `!` | `&&` | `||` |

Python 中大写的 `True` 和 `False` 对任何 JavaScript 开发者来说都是一个明显的陷阱，反之亦然，但任何不错的语法高亮工具和代码检查工具都应该能捕捉到这一点。

Python 和 JavaScript 的 `and`/`or` 表达式并不总是返回布尔值 true 或 false，而是返回其中一个参数的结果，该结果当然可能是布尔值。表 1-1 展示了这是如何工作的，使用 Python 进行演示。

表 1-1. Python 的布尔运算符

| 运算 | 结果 |
| --- | --- |
| `x or y` | 如果 `x` 为假，则为 `y`，否则为 `x` |
| `x and y` | 如果 `x` 为假，则为 `x`，否则为 `y` |
| `not x` | 如果 `x` 为假，则为 `True`，否则为 `False` |

这一特性允许进行一些偶尔有用的变量赋值：

```
rocket_launch = True
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'We have a problem!'
```

### 数据容器：字典、对象、列表、数组

粗略地说，JavaScript 的 `对象` 可以像 Python 的 `字典` 一样使用，而 Python 的 `列表` 则类似于 JavaScript 的数组。Python 还有一个元组容器，其功能类似于不可变列表。以下是一些示例：

```
#### Python
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
t = ('an', 'immutable', 'container')
```

```
// JavaScript
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
```

如示例 1-3 和 1-4 的 A 部分所示，虽然 Python 的 `字典` 键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符（即不包含空格和连字符等特殊字符）时省略引号。因此，在我们的 `studentData` 对象中，JS 会隐式地将属性 `'name'` 转换为字符串形式。

学生数据的声明看起来几乎相同，在实践中，使用方式也几乎相同。需要注意的关键区别是，虽然 JS `studentData` 中用花括号括起来的容器看起来像 Python 的 `字典`，但它们实际上是 JS [对象](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)的简写声明，这是一种略有不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要数据容器，而在这里，JS 对象的功能与 Python 开发者所期望的非常相似。事实上，正如下面的代码所示，我们获得了点表示法和键字符串访问的双重优势，前者在适用时更受青睐（键包含空格或连字符时需要带引号的字符串）：

```
var foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5，与 Python 相同
```

值得注意的是，尽管它们可以像 Python 字典一样使用，但 JavaScript 对象远不止是容器（除了字符串和数字等原始类型，JavaScript 中几乎一切都是对象）。^(17) 但在你看到的大多数数据可视化示例中，它们的使用方式与 Python `字典` 非常相似。

表 1-2 转换了基本的列表操作。

表 1-2. 列表和数组

| JavaScript 数组 (a) | Python 列表 (l) |
| --- | --- |
| `a.length` | `len(l)` |
| `a.push(item)` | `l.append(item)` |
| `a.pop()` | `l.pop()` |
| `a.shift()` | `l.pop(0)` |
| `a.unshift(item)` | `l.insert(0, item)` |
| `a.slice(start, end)` | `l[start:end]` |
| `a.splice(start, howMany, i1, …)` | `l[start:end] = [i1, …]` |

### 函数

示例 1-3 和 1-4 的 B 部分展示了一个函数声明。Python 使用 `def` 来表示函数：

```
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ 对一些学生数据执行一些基本统计。 """
    ...
```

而 JavaScript 使用 `function`：

```
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?
      meritThreshold: 75;
    ...
}
```

两者都有一个参数列表。在 JS 中，函数代码块由花括号 `{ … }` 指示；在 Python 中，代码块由冒号和缩进定义。

JS 有另一种定义函数的方式，称为*函数表达式*，你可能会在示例中看到：

```
let processStudentData = function( ...){
```

现在有一种更短的形式，正变得越来越流行：

```
let processStudentData = ( ...) => {
```

这些差异很微妙，目前无需担心。^(18)

函数参数是 Python 的处理比 JavaScript 更加复杂的领域。正如你在 `process_student_data`（示例 1-3 的 B 部分）中看到的，Python 允许为参数设置默认值。在 JavaScript 中，函数调用中未使用的所有参数都被声明为 *undefined*。

直到最近，为了给这些参数设置默认值，我们必须执行一个相当 hacky 的条件（三元）表达式。你可能会在旧的库或代码示例中看到这一点：

```
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    ...
```

对 JavaScript 开发者来说的好消息是，基于 Ecmascript 6 的最新版本 JavaScript 允许类似 Python 的[默认参数](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/default_parameters)：

```
function processStudentData(data, passThreshold=60,
  meritThreshold=75){
...
```

### 迭代：for 循环和函数式替代方案

示例 1-3 和 1-4 的 C 部分展示了我们的第一个主要分歧，展示了 JavaScript 的函数式能力。

Python 的 `for` 循环简单、直观，并且对任何迭代器（如数组和 `字典`）都有效。`字典` 的一个陷阱是标准迭代是按键进行的，而不是按项。例如：



```
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
#### 输出 'a' 'b'
```

要遍历键值对，可以使用`dict`的`items`方法，如下所示：

```
for x in foo.items():
    print(x)
#### 输出键值元组 ('a', 3) ('b', 2)
```

为了方便，你可以在`for`语句中直接赋值键和值。例如：

```
for key, value in foo.items():
```

因为 Python 的`for`循环适用于任何具有正确迭代器机制的对象，所以你可以做一些很酷的事情，比如遍历文件行：

```
for line in open('data.txt'):
    print(line)
```

对于 Python 程序员来说，JavaScript 的`for`循环是一个相当糟糕、不直观的东西。这里有一个例子：

```
for(var i in ['a', 'b', 'c']){
  console.log(i)
}
#### 输出 1, 2, 3
```

JavaScript 的`for .. in`返回的是数组元素的索引，而不是元素本身。更糟糕的是，对于 Python 程序员来说，迭代顺序是不保证的，所以索引可能以非连续的顺序返回。

在 Python 和 JavaScript 的`for`循环之间切换几乎不是无缝的，需要你时刻保持警惕。好消息是，如今你几乎不需要使用 JavaScript 的`for`循环。事实上，我几乎从未发现有这个必要。这是因为 JavaScript 最近获得了一些非常强大的、一等公民的函数式能力，它们比 Python 具有更强的表达力，更少混淆的范围，而且一旦你习惯了它们，很快就会变得不可或缺。^(19)

示例 1-4 中的 C 部分演示了`forEach()`，这是现代 JavaScript 数组可用的*函数式*方法之一。^(20) `forEach()`遍历数组的元素，依次将它们传递给第一个参数中定义的匿名回调函数进行处理。这些函数式方法的真正表达力来自于链式调用（如`map`、`filter`等），但我们已经拥有了更清晰、更优雅的迭代方式，没有了旧式循环中笨拙的簿记工作。

回调函数接收当前值和索引，原始数组作为可选的第二个参数。

```
data.forEach(function(currentValue, index){//---
```

直到最近，遍历对象的键值对仍然相当棘手。与 Python 的`dict`不同，对象可能从原型链继承属性，因此你需要使用`hasOwnProperty`守卫来过滤这些属性。你很可能会遇到这样的代码：

```
var obj = {a:3, b:2, c:4};
for (var prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// 输出: o.a = 3, o.b = 2, o.c = 4
```

虽然 JavaScript 数组有一组原生的函数式迭代器方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但`Object`——作为伪字典——却没有。好消息是`Object`类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用`entries`方法遍历键值对：

```
var obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`); 
}
// 输出: a: 3
        b: 2 ...
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO6-1)

注意用于打印变量的字符串模板形式`${foo}`。

### 条件语句：if, else, elif, switch

示例 1-3 和 1-4 中的 C 部分展示了 Python 和 JavaScript 的条件语句。除了 JavaScript 对花括号的偏爱外，这些语句非常相似；唯一的真正区别是 Python 额外的`elif`关键字，它是`else if`的便捷组合。

尽管被广泛要求，Python 并没有大多数高级语言中的`switch`语句。JavaScript 有，允许你这样做：

```
switch(expression){
  case value1:
    // 如果 expression === value1 则执行
    break; // 可选的结束表达式
  case value2:
    //...
  default:
    // 如果其他匹配失败
```

### 文件输入与输出

基于浏览器的 JavaScript 没有真正的文件输入与输出（I/O）等价物，但 Python 的文件 I/O 非常简单：

```
#### 读取文件
f = open("data.txt") # 打开文件用于读取

for line in f: # 遍历文件行
    print(line)

lines = f.readlines() # 将文件所有行读入数组
data = f.read() # 将整个文件读取为单个字符串

#### 写入文件
f = open("data.txt", 'w')
#### 使用 'w' 写入，'a' 追加到文件
f.write("这将作为一行写入文件")
f.close() # 显式关闭文件
```

一个非常推荐的最佳实践是在打开文件时使用 Python 的`with`、`as`上下文管理器。这确保了在离开代码块时文件会自动关闭，本质上为`try`、`except`、`finally`块提供了语法糖。以下是使用`with`、`as`打开文件的方法：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 有一个大致类似的`fetch`方法，用于根据 URL 从网络获取资源。因此，要从网站服务器的*static/data*目录获取数据集，你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
  console.log(response.json())
})
输出:
[{name: 'Albert Einstein', category: 'Physics'...
```

[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)在 Mozilla 上有详尽的文档。

### 类与原型

可能比其他任何主题都更令人困惑的是 JavaScript 选择原型而非经典类作为其主要面向对象编程（OOP）元素。我已经开始欣赏原型的概念，如果不是它的 JavaScript 实现的话，本可以更清晰。然而，一旦你掌握了基本原理，你可能会发现它实际上比经典的 OOP 范式更能代表我们作为程序员所做的大部分工作。

我记得，当我第一次开始涉足像 C++这样的更高级语言时，我迷上了 OOP 的承诺，特别是基于类的继承。多态性风靡一时，`Shape`类被子类化为矩形和椭圆，而这些又被子类化为更专业的正方形和圆形。

没过多久我就意识到，教科书中发现的清晰的类划分在实际编程中很少见，试图平衡通用和特定的 API 很快就会变得困难。在这个意义上，我发现组合和混入作为编程概念比尝试扩展子类化更有用，并且经常通过使用函数式编程技术来避免所有这些，特别是在 JavaScript 中。尽管如此，类/原型的区别是两种语言之间一个明显的区别，你对其细微差别理解得越多，你的代码就写得越好。^(21)

Python 的类相当简单，和大多数语言一样，易于使用。如今我倾向于将它们视为一种方便的方式来封装数据并提供便捷的 API，很少将子类化扩展到超过一代。这里有一个简单的例子：

```
class Citizen(object):

    def __init__(self, name, country): 
        self.name = name
        self.country = country

     def __str__(self): 
        return 'Citizen %s from %s'%(self.name, self.country)

     def print_details(self):
          print('Citizen %s from %s'%(self.name, self.country))

groucho = Citizen('Groucho M.', 'Freedonia') 
print(groucho) # 或 groucho.print_details()
输出:
Citizen Groucho M. from Freedonia
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-1)

Python 类有许多双下划线特殊方法，`__init__`是最常见的，在创建类实例时被调用。所有实例方法都有一个显式的第一个参数`self`（你可以将其命名为其他名称，但这是一个非常糟糕的主意），它引用实例本身。在这个例子中，我们用它来设置`name`和`country`属性。
```



![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-2)

你可以重写类的字符串方法，该方法在对实例调用 `print` 函数时使用。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-3)

创建一个新的 `Citizen` 实例，并用姓名和国家进行初始化。

Python 遵循相当经典的类继承模式。这很容易实现，这可能就是为什么 Python 开发者大量使用它的原因。让我们自定义 `Citizen` 类，创建一个（诺贝尔奖）`Winner` 类，并添加几个额外的属性：

```
class Winner(Citizen):

    def __init__(self, name, country, category, year):
        super(Winner, self).__init__(name, country) 
        self.category = category
        self.year = year

    def __str__(self):
        return 'Nobel winner %s from %s, category %s, year %s'\
        %(self.name, self.country, self.category,\
        str(self.year))

w = Winner('Albert E.', 'Switzerland', 'Physics', 1921)
w.print_details()
Out:
Nobel prize-winner Albert E. from Switzerland, category Physics,
year 1921
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO8-1)

我们希望重用超类 `Citizen` 的 `__init__` 方法，并将这个 `Winner` 实例作为 `self` 传入。`super` 方法从其第一个参数开始，沿着继承树向上一级，将第二个参数作为实例传递给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最佳文章是 Reginald Braithwaite 的 [“OOP, JavaScript, and so-called Classes”](http://raganwald.com/2015/05/11/javascript-classes.html)。这段引文对类和原型之间区别的总结，是我见过的最贴切的：

> 原型和类之间的区别，类似于样板房和房屋蓝图之间的区别。

当你实例化一个 C++ 或 Python 类时，会遵循一个蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从零开始，构建一个漂亮、全新的类实例。

而使用 JavaScript 原型时，你从一个带有房间（方法）的样板房（对象）开始。如果你想有一个新的客厅，你可以直接用颜色更好的东西替换旧的。如果你想有一个新的温室，那就直接加建一个。但你不是从蓝图开始从头建造，而是调整和扩展现有的对象。

在了解了这些必要的理论，并记住对象继承虽然有用但在数据可视化中并非无处不在之后，让我们来看一个简单的 JavaScript 原型对象，见 示例 1-5。

##### 示例 1-5\. 一个简单的 JavaScript 对象

```
var Citizen = function(name, country){ 
  this.name = name; 
  this.country = country;
};

Citizen.prototype = { 
  logDetails: function(){
    console.log(`Citizen ${this.name} from ${this.country}`);
  }
};

var c = new Citizen('Groucho M.', 'Freedonia'); 

c.logDetails();
Out:
Citizen Groucho M. from Freedonia

typeof(c) # object
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-1)

这个函数本质上是一个初始化器，由 `new` 操作符调用。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-2)

`this` 是对函数*调用上下文*的隐式引用。目前，它的行为符合预期，尽管它看起来有点像 Python 的 `self`，但两者有很大不同，我们稍后会看到。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-3)

这里指定的方法将覆盖继承链上的任何原型方法，并被从 `Citizen` 派生的任何对象继承。

![4](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-4)

`new` 用于创建一个新对象，将其原型设置为 `Citizen` 构造函数的原型，然后在新对象上调用 `Citizen` 构造函数。

JavaScript 最近引入了一些[语法糖](https://en.wikipedia.org/wiki/Syntactic_sugar)，允许声明类。这本质上是将基于对象的形式（见 示例 1-5）包装成对来自 `Java` 和 `C#` 等基于 `class` 语言的程序员来说更熟悉的形式。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并未真正流行起来，因为它们在一定程度上被强调可重用组件的新框架（例如 React、Vue、Svelte）所取代。以下是我们如何实现 示例 1-5 中所示的 *Citizen* `Object`：

```
class Citizen {
  constructor(name, country) {
    this.name = name
    this.country = country
  }

  logDetails() {
    console.log(`Citizen ${this.name} from ${this.country}`)
  }
}

const c = new Citizen('Groucho M.', 'Freedonia')
```

我包含了 示例 1-5，它展示了 JavaScript 对象实例化中的 `new`，因为你会经常遇到它的使用。但这种语法已经有点笨拙，当你尝试做继承时，情况会变得更糟。Ecmascript 5 引入了 `Object.create` 方法，这是一种创建对象和实现继承的更好方式。我建议在你自己的代码中使用它，但 `new` 可能仍会出现在一些第三方库中。

让我们使用 `Object.create` 来创建一个 `Citizen` 及其继承者 `Winner`。需要强调的是，JavaScript 有很多方法可以做到这一点，但 示例 1-6 展示了我所发现的最简洁的方法，也是我个人的模式。

##### 示例 1-6\. 使用 Object.create 进行原型继承

```
var Citizen = { 
    setCitizen: function(name, country){
        this.name = name;
        this.country = country;
        return this;
    },
    printDetails: function(){
        console.log('Citizen ' + this.name + ' from ',\
        + this.country);
    }
};

let Winner = Object.create(Citizen);

Winner.setWinner = function(name, country, category, year){
    this.setCitizen(name, country);
    this.category = category;
    this.year = year;
    return this;
};

Winner.logDetails = function(){
    console.log('Nobel winner ' + this.name + ' from ' +
    this.country + ', category ' + this.category + ', year ' +
    this.year);
};

let albert = Object.create(Winner)
    .setWinner('Albert Einstein', 'Switzerland', 'Physics', 1921);

albert.logDetails();
Out:
Nobel winner Albert Einstein from Switzerland, category
Physics, year 1921
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO10-1)

`Citizen` 现在是一个对象，而不是构造函数。可以将其视为任何新建筑（如 `Winner`）的基础房屋。

重申一下，原型继承在 JavaScript 数据可视化中并不常见，尤其是对于强调声明式和函数式模式的巨头 D3，它使用*原始的*、未封装的数据在网页上留下印记。

这个棘手的类/原型比较结束了本节关于基本语法差异的内容。现在让我们看看在 Python 和 JS 的数据可视化工作中常见的一些模式。

## 实践中的差异

JS 和 Python 之间的语法差异很重要，但值得庆幸的是，它们的语法相似性更为突出。命令式编程的核心内容——循环、条件、数据声明和操作——大体相同。在数据处理和数据可视化这个专门领域尤其如此，因为这些语言的一等函数允许使用常见的惯用法。



以下是从数据可视化视角出发，对 Python 和 JavaScript 中一些重要模式和惯用法的不完全列举。在可能的情况下，会给出两种语言之间的对应翻译。

### 方法链

JavaScript 中一个常见的惯用法是*方法链*，它因最流行的库 jQuery 而普及，并在 D3 中广泛使用。方法链涉及从对象自身的方法返回该对象，以便使用点号表示法在结果上调用另一个方法：

```javascript
let sel = d3.select('#viz')
    .attr('width', '600px') 
    .attr('height', '400px')
    .style('background', 'lightgray');
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-1)

`attr`方法返回调用它的 D3 选择集，然后用于调用另一个`attr`方法。

方法链在 Python 中并不常见，Python 通常提倡每行一条语句，以保持简洁性和可读性。

### 列举列表

在遍历列表的同时跟踪项目的索引通常很有用。Python 为此提供了非常方便的内置`enumerate`函数：

```python
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print('%d: %s'%(i, n))

Out:
0: Alice
1: Bob
2: Carol
```

JavaScript 的列表方法，如`forEach`以及函数式的`map`、`reduce`和`filter`，会将遍历的项目及其索引提供给回调函数：

```javascript
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});

Out:
0: Alice
1: Bob
2: Carol
```

### 元组解包

Python 初学者遇到的第一个很酷的技巧之一就是使用元组解包来交换变量：

```python
(a, b) = (b, a)
```

注意括号是可选的。这可以用于更实际的目的，例如减少临时变量，比如在斐波那契函数中：

```python
def fibonacci(n):
    x, y = 0, 1
    for i in range(n):
        print(x)
        x, y = y, x + y
#### fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

如果你想忽略解包后的某个变量，可以使用下划线：

```python
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner
```

JavaScript 语言正在快速发展，最近获得了一些非常强大的[解构赋值能力](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)。加上*展开运算符*（`...`），这使得一些非常简洁的数据操作成为可能：

```javascript
let a, b, rem 

[a, b] = [1, 2]
#### 交换变量
[a, b] = [b, a]
#### 使用展开运算符
[a, b, ...rem] = [1, 2, 3, 4, 5, 6,] # rem = [3, 4, 5, 6]
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO12-1)

与 Python 不同，你仍然需要声明要使用的任何变量。

### 集合

Python 最有用的“内置电池”之一是`collections`模块。它提供了一些专门的容器数据类型来扩展 Python 的标准集合。它有一个`deque`，提供了一个类似列表的容器，支持在两端快速追加和弹出；一个`OrderedDict`，它记住条目添加的顺序；一个`defaultdict`，它提供了一个工厂函数来设置字典的默认值；以及一个用于计数可哈希对象的`Counter`容器等等。我发现自己经常使用后三个。这里有几个例子：

```python
from collections import Counter, defaultdict, OrderedDict

items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F']

cntr = Counter(items)
print(cntr)
cntr['C'] -=1
print(cntr)
Out:
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
Counter({'A': 2, 'C': 2, 'F': 2, 'B': 1, 'E': 1})

d = defaultdict(int) 

for item in items:
    d[item] += 1 

d
Out:
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})

OrderedDict(sorted(d.items(), key=lambda i: i[1])) 
Out:
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)]) 
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-1)

将字典的默认值设置为整数，默认值为 0。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-2)

如果项目键不存在，其值将被设置为默认值 0，然后在此基础上加 1。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-3)

获取字典`d`中的项目列表作为键值元组对，使用整数值进行排序，然后使用排序后的列表创建一个`OrderedDict`。

![4](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-4)

`OrderedDict`记住项目添加时的（排序后）顺序。

你可以从[这里](https://docs.python.org/3/library/collections.html)获取关于`collections`模块的更多细节。

如果你想使用更传统的 JavaScript 库来复制 Python 的`collections`功能，underscore（或其功能上完全相同的替代品 lodash^(23））是一个不错的起点。这些库提供了一些增强的函数式编程工具。让我们快速看看这个非常方便的工具。

### Underscore

Underscore 可能是继无处不在的 jQuery 之后最受欢迎的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了一大堆函数式编程工具。使用 underscore 最简单的方法是使用内容分发网络（CDN）远程加载它（这些加载将被你的浏览器缓存，使得常用库的加载非常高效），如下所示：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/
             underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 有大量有用的函数。例如，有一个`countBy`方法，它的作用与刚才讨论的 Python 的`collections`计数器相同：

```javascript
var items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items) 
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO14-1)

现在你明白为什么这个库叫 underscore 了。

正如我们现在将看到的，现代 JavaScript 中包含原生函数方法（`map`、`reduce`、`filter`）和用于数组的`forEach`迭代器，使得 underscore 变得不那么不可或缺，但它仍然有一些很棒的工具来增强原生 JS。通过一点链式调用，你可以生成极其简洁但功能强大的代码。Underscore 是我进入 JavaScript 函数式编程的敲门砖，这些惯用法至今仍然令人着迷。在这里查看 underscore 的工具库[here](http://underscorejs.org/)。

让我们看看 underscore 的实际应用，处理一个更复杂的任务：

```javascript
journeys = [
  {period:'morning', times:[44, 34, 56, 31]},
  {period:'evening', times:[35, 33],},
  {period:'morning', times:[33, 29, 35, 41]},
  {period:'evening', times:[24, 45, 27]},
  {period:'morning', times:[18, 23, 28]}
];

var groups = _.groupBy(journeys, 'period');
var mTimes = _.pluck(groups['morning'], 'times');
mTimes = _.flatten(mTimes); 
var average = function(l){
  var sum = _.reduce(l, function(a,b){return a+b},0);
  return sum/l.length;
};
console.log('Average morning time is ' + average(mTimes));
Out:
Average morning time is 33.81818181818182
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO15-1)

我们的早晨时间数组（[[44, 34, 56, 31], [33…]]）需要被*扁平化*成一个单一的数字数组。

### 函数式数组方法和列表推导式

自从 Ecmascript 5 为 JavaScript 数组添加了函数式方法以来，我发现自己使用 underscore 的次数大大减少了。我想从那以后我就没用过传统的`for`循环了，考虑到 JS `for`循环的丑陋，这是一件非常好的事情。



一旦你习惯了函数式地处理数组，就很难再考虑回到过去。结合 JavaScript 的匿名函数，它能实现非常流畅、富有表现力的编程。这也是方法链显得非常自然的一个领域。让我们看一个高度人为构造的例子：

```javascript
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 }) 
  .map(function(o){ return o * o}) 
  .reduce(function(total, current){return total + next}); 

console.log('Sum of the odd squares is ' + sum);
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-1)

过滤列表以获取奇数（即，对模（`%`）2 运算返回 `1`）。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-2)

`map` 通过对每个成员应用一个函数来生成一个新列表（即，`[1, 3, 5…]` → `[1, 9, 25…]`）。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-3)

`reduce` 按顺序处理映射后的结果列表，提供当前（在此例中为求和）值（`total`）和项目值（`next`）。默认情况下，第一个参数（`total`）的初始值为 `0`。

Python 强大的列表推导式可以轻松模拟前面的例子：

```python
nums = range(10) 

odd_squares = [x * x for x in nums if x%2] 
sum(odd_squares) 
Out:
165
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-1)

Python 有一个方便的内置 `range` 函数，它也可以接受起始值、结束值和步长（例如，`range(2, 8, 2)` → `[2, 4, 6]`）。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-2)

`if` 条件测试 `x` 是否为奇数，任何通过此筛选的数字都会被平方并插入列表。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-3)

Python 还有一个内置且常用的 `sum` 语句。

###### 提示

Python 的列表推导式可以使用递归控制结构，例如对迭代项应用第二个 `for`/`if` 表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用它。即使是简单的列表推导式也不够直观，尽管它吸引了我们所有人内心的极客精神，但你冒着创建难以理解的代码的风险。

Python 的列表推导式非常适合基本的过滤和映射。它们确实缺少 JavaScript 匿名函数的便利性（匿名函数是功能齐全的，拥有自己的作用域、控制块、异常处理等），但也有反对使用匿名函数的论点。例如，它们不可重用，并且由于没有名称，使得跟踪异常和调试变得困难。参见[此处](http://bit.ly/1Yxkej3)了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，将用于设置 DOM 属性和属性的小型、一次性匿名函数替换为命名函数将过于繁琐，并且只会增加样板代码。

Python 确实有函数式 lambda 表达式，我们将在下一节中介绍，但为了在 Python 中进行完整的函数式处理（出于必要）和在 JavaScript 中进行最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方示例，命名函数是一种人为的安排——但请注意，它们增加了列表推导式的一目了然的可读性，随着你的函数变得越来越复杂，这一点变得重要得多。

```python
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的安排也可以提高可读性并促进 DRY 代码：^(24)

```javascript
var isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

### 使用 Python 的 Lambda 进行 Map、Reduce 和 Filter

尽管 Python 缺少匿名函数，但它确实有 *lambda*，它们是接受参数的无名表达式。虽然缺少 JavaScript 匿名函数的花哨功能，但它们是 Python 函数式编程库的强大补充，特别是当与其函数式方法结合使用时。

###### 注意

Python 的函数式内置函数（`map`、`reduce`、`filter` 方法和 lambda 表达式）有着坎坷的过去。Python 的创建者想要将它们从语言中移除，这已不是什么秘密。反对的呼声导致它们被勉强保留下来。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。鉴于 JavaScript 强烈的函数式强调，它们是利用在该语言中获得的技能的好方法。

Python 的 lambda 接受多个参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数非常相似，只是精简到最基本的部分，并且具有隐式返回。以下示例展示了在函数式编程中使用的几个 lambda：

```python
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq) 
Out:
165
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO18-1)

这里，`reduce` 方法向 lambda 提供了两个参数，lambda 使用它们返回冒号后的表达式。

### JavaScript 闭包和模块模式

JavaScript 中的一个关键概念是 *闭包*，它本质上是一个嵌套函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后*保持存活*。闭包允许许多非常有用的编程模式，并且是该语言的一个常见特性。

让我们看看可能是闭包最常见的用法，也是我们已经在模块模式（示例 1-2）中看到被利用的一种：暴露有限的 API，同时能够访问本质上是私有的成员变量。

闭包的一个简单例子是这个小计数器：

```javascript
function Counter(inc) {
  let count = 0;
  let add = function() { 
    count += inc;
    console.log('Current count: ' + count);
  }
  return add;
}

let inc2 = Counter(2); 
inc2(); 
Out:
Current count: 2
inc2();
Out:
Current count: 4
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-1)

`add` 函数可以访问本质上是私有的外部作用域变量 `count` 和 `inc`。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-2)

这返回了一个带有闭包变量 `count`（`0`）和 `inc`（`2`）的 `add` 函数。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-3)

调用 `inc2` 就是调用 `add`，更新了*闭合的* `count` 变量。

我们可以扩展 `Counter` 以添加一些 API。这种技术是 JavaScript 模块和许多简单库的基础，特别是在使用基于脚本的 JavaScript 时 ^(25)。本质上，它有选择地暴露公共方法，同时隐藏私有方法和变量，这在编程界通常被视为良好的实践：

```javascript
function Counter(inc) {
  let count = 0;
  let api = {};
  api.add = function() {
    count += inc;
    console.log('Current count: ' + count);
  }
  api.sub = function() {
    count -= inc;
    console.log('Current count: ' + count)
  }
  api.reset = function() {
    count = 0;
    console.log('Count reset to 0')
  }

  return api;
}

cntr = Counter(3);
cntr.add() // Current count: 3
cntr.add() // Current count: 6
cntr.sub() // Current count: 3
cntr.reset() // Count reset to 0
```



闭包在 JavaScript 中有各种各样的用途，我建议你深入理解它们——当你开始研究别人的代码时，会经常看到它们。以下是三篇特别好的网络文章，提供了许多关于闭包的优秀用例：

*   [Mozilla 的介绍](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

*   Ben Cherry 的[“JavaScript 模块模式：深入解析”](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html)

*   Juriy Zaytsev 的[“JavaScript 闭包的用例”](https://msdn.microsoft.com/en-us/magazine/ff696765.aspx)

Python 也有闭包，但它们的使用远不如 JavaScript 中的广泛，这或许是因为一些虽然可以克服但会导致代码略显笨拙的怪癖。为了演示，示例 1-7 尝试复制前面的 JavaScript 计数器。

##### 示例 1-7. Python 计数器闭包的首次尝试

```
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

如果你用 `get_counter` 创建一个计数器（示例 1-7）并尝试运行它，你会得到一个 `UnboundLocalError`：

```
cntr = get_counter(2)
cntr()
Out:
...
UnboundLocalError: local variable 'count' referenced before
assignment
```

有趣的是，尽管我们可以在 `add` 函数内读取 `count` 的值（注释掉 `count += inc` 这行试试），但尝试修改它会抛出错误。这是因为在 Python 中，尝试给某个变量赋值会假定它是局部作用域的。`add` 函数内没有名为 `count` 的局部变量，因此会抛出错误。

在 Python 3 中，我们可以通过使用 `nonlocal` 关键字来告诉 Python `count` 处于非局部作用域，从而绕过 示例 1-7 中的错误：

```
...
def add():
    nonlocal count
    count += inc
...
```

如果你必须使用 Python 2+（请尝试升级），我们可以使用一个小字典技巧来允许修改闭包变量：

```
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

这个*技巧*之所以有效，是因为我们不是给 `vars` 赋一个新值，而是修改一个现有的容器，即使它不在局部作用域内，这也是完全有效的。

如你所见，只要稍加努力，JavaScript 开发者就能将他们的闭包技能迁移到 Python。用例是相似的，但 Python 作为一种更丰富的语言，内置了许多有用的工具，对于同一问题有更多的选择。闭包最常见的用途可能是在 Python 的装饰器中。

*装饰器*本质上是函数包装器，它们在不改变函数本身的情况下扩展函数的实用性。这是一个相对高级的概念，但你可以在 [The Code Ship 网站](http://thecodeship.com/patterns/guide-to-python-function-decorators/)上找到一个用户友好的介绍。

### That 就是 This

你会经常看到的一个 JavaScript 技巧是闭包和难以捉摸的 `this` 关键字的结果。如果你希望在子函数中引用外部作用域的 `this`，你必须使用一个代理，因为子函数的 `this` 将根据上下文绑定。惯例是使用 `that` 来指代 `this`。代码比解释更清晰：

```
function outer(bar){
   this.bar = bar;
   var that = this;
   function inner(baz){
       this.baz = baz * that.bar; 
       // ...
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO20-1)

`that` 指的是外部函数的 `this`。

至此，我精选的这些在数据可视化工作中经常使用的模式和技巧就介绍完了。你无疑会形成自己的风格，但我希望这些能助你一臂之力。

## 速查表

作为便捷的参考指南，图 1-2 到 1-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

![dvpj 0202](img/dvpj_0202.png)

###### 图 1-2. 一些基本语法

![dvpj 0203](img/dvpj_0203.png)

###### 图 1-3. 布尔值

![dvpj 0204](img/dvpj_0204.png)

###### 图 1-4. 循环和迭代

![dvpj 0205](img/dvpj_0205.png)

###### 图 1-5. 条件语句

![dvpj 0206](img/dvpj_0206.png)

###### 图 1-6. 容器

![dvpj 0207](img/dvpj_0207.png)

###### 图 1-7. 类和原型

## 总结

我希望本章已经表明，JavaScript 和 Python 有很多共同的语法，并且其中一种语言的大多数常见惯用法和模式都可以在另一种语言中轻松表达。编程的核心部分——迭代、条件语句和基本数据操作——在这两种语言中都很简单，函数的转换也很直接。如果你能胜任其中一种语言的编程，那么入门另一种语言的门槛就很低。这就是这些简单脚本语言的巨大魅力，它们有着许多共同的渊源。

我提供了一份我在数据可视化工作中经常使用的模式、技巧和惯用法的清单。我确信这份清单有其独特性，但我已经尽力涵盖了明显的要点。

将此视为后续章节的部分教程和部分参考。此处未涵盖的内容将在引入时进行处理。

^(1) 一个特别烦人的小陷阱是，虽然 Python 使用 `pop` 来移除列表项，但它使用 `append`——而不是 `push`——来添加项。JavaScript 使用 `push` 来添加项，而 `append` 用于连接数组。

^(2) [node.js](https://nodejs.org/en/) 的兴起已将 JavaScript 扩展到了服务器端。

^(3) 随着 [TensorFlowJS](https://github.com/tensorflow/tfjs) 和 [DanfoJS](https://github.com/opensource9ja/danfojs)（一个基于 TensorFlow 的 JavaScript Pandas 类似物）等库的出现，这种情况正在改变，但 JS 仍然远远落后于 Python、R 等。

^(4) 此版本基于 [Qt GUI 库](http://www.qt.io)。

^(5) 代价是在服务器上运行一个 Python 解释器。

^(6) 必须通过 HTTP 在 Web 上交付 JS 脚本的限制是造成这种情况的主要原因。

^(7) 这意味着任何阻塞脚本加载的调用都发生在页面的 HTML 渲染之后。

^(8) 你可以通过使用 Ecmascript 5 的 `'use strict'` 指令来消除缺少 `var` 的可能性。

^(9) 这是件好事，原因在 [PEP 3105](https://www.python.org/dev/peps/pep-3105/) 中有概述。

^(10) 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。

^(11) 软制表符与硬制表符的争论引发了争议，热度很高但收效甚微。*PEP 8* 规定使用空格，这对我来说已经足够好了。

^(12) 可以是两个甚至三个空格，但这个数字在整个模块中必须保持一致。

^(13) JavaScript 使用 UTF-16 这个相当合理的假设一直是许多 bug 导致痛苦的根源。请参阅[此处](https://mathiasbynens.be/notes/javascript-encoding)了解一个有趣的分析。

^(14) Python 3 中对 Unicode 字符串的更改是一个重大变化。考虑到 Unicode 编解码时常伴随的困惑，值得[阅读一些相关内容](https://docs.python.org/3/howto/unicode.html)。Python 2 使用的是字节字符串。



^(15) `parseInt` 的功能远不止四舍五入。例如，`parseInt(12.5px)` 会返回 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个可选的 `radix` 参数来指定转换的基数。具体细节请参见[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)。

^(16) 由于 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（例如常用的 64 位）可能导致整数不连续。更多信息请参见 [`www.2ality.com/2012/07/large-integers.html`](http://www.2ality.com/2012/07/large-integers.html)。

^(17) 这使得遍历其属性比预期的要复杂一些。更多细节请参见[此处](http://stackoverflow.com/questions/8312459/iterate-through-object-properties)。

^(18) 对于好奇的读者，[这里](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/)有一个很好的总结。

^(19) 这是 JavaScript 完胜 Python 的一个领域，也让我们许多人希望 Python 能有类似的功能。

^(20) 随 Ecmascript 5 添加，并在所有现代浏览器中可用。

^(21) 我曾向一位才华横溢的程序员朋友提到，我面临着向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这很有道理，许多 JS 开发者确实通过以一种 `classy` 的方式使用原型来保持高效，绕过边缘情况。

^(22) 这是使用 Ecmascript 5 的 `'use strict;'` 指令的另一个原因，它能引起对这类错误的注意。

^(23) 出于性能考虑，这是我个人的选择。

^(24) 不要重复自己（DRY）是一条坚实的编码规范。

^(25) 现代 JavaScript 拥有正规的模块，可以导入和导出封装的变量。使用这些模块会有一些开销，因为它们目前需要一个构建阶段来为浏览器做好准备。

# 第 2 章. 使用 Python 读写数据

任何数据可视化者的基本技能之一就是移动数据的能力。无论你的数据是在 SQL 数据库、逗号分隔值（CSV）文件中，还是某种更晦涩的形式中，你都应该能够轻松地读取数据、转换它，并在需要时将其写入更方便的形式。Python 的一大优势就在于它使得以这种方式操作数据变得非常容易。本章的重点是让你快速掌握我们数据可视化工具链中的这个关键方面。

本章既是教程也是参考，其中的部分内容将在后续章节中被引用。如果你了解读写 Python 数据的基础知识，可以挑选本章的部分内容作为复习。

## 轻松上手

我记得当我刚开始编程时（使用像 C 这样的低级语言），数据操作是多么笨拙。从文件读取和写入文件是样板代码、手工拼凑的变通方法等的恼人混合体。从数据库读取同样困难，至于序列化数据，那些记忆仍然令人痛苦。发现 Python 就像呼吸到新鲜空气。它不是速度怪兽，但打开文件几乎可以像它可能做到的那样简单：

```python
file = open('data.txt')
```

那时，Python 使得从文件读取和写入文件变得异常轻松，其强大的字符串处理使得解析这些文件中的数据也同样容易。它甚至有一个名为 Pickle 的惊人模块，可以序列化几乎任何 Python 对象。

在随后的几年里，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准）变得同样轻松。还有一些优秀的库用于与 SQL 数据库交互，例如我强烈推荐的 SQLAlchemy。较新的 NoSQL 数据库也得到了很好的支持。MongoDB 是这些较新的基于文档的数据库中最流行的一个，而 Python 的 `pymongo` 库（本章稍后将演示）使得与之交互变得相对轻松。

## 传递数据

演示如何使用关键数据存储库的一个好方法是在它们之间传递一个单一的数据包，边传递边读写。这将让我们有机会看到数据可视化者使用的关键数据格式和数据库的实际运作。

我们将传递的数据可能是网络可视化中最常用的，一个类似字典的对象列表（参见示例 2-1）。这个数据集以 [JSON](https://en.wikipedia.org/wiki/JSON) 形式传输到浏览器，正如我们将看到的，它很容易从 Python 字典转换而来。

### 示例 2-1. 我们的目标数据对象列表

```python
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
 {'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'sex': 'male',
  'year': 1933},
 {'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'sex': 'female',
  'year': 1911}
]
```

我们将首先从示例 2-1 中显示的 Python 列表创建一个 CSV 文件，作为读取（打开）和写入系统文件的演示。

以下部分假设你在一个工作目录中，并且手边有一个 *data* 子目录。你可以从 Python 解释器或文件中运行代码。

## 处理系统文件

在本节中，我们将从一个 Python 字典列表（示例 2-1）创建一个 CSV 文件。通常，你会使用 `csv` 模块来完成此操作，我们将在本节之后进行演示，所以这只是一个演示基本 Python 文件操作的方法。

首先，让我们打开一个新文件，使用 `w` 作为第二个参数，表示我们将向其中写入数据。

```python
f = open('data/nobel_winners.csv', 'w')
```

现在，我们将从 `nobel_winners` 字典（示例 2-1）创建我们的 CSV 文件：

```python
cols = nobel_winners[0].keys() 
cols = sorted(cols) 

with open('data/nobel_winners.csv', 'w') as f: 
    f.write(','.join(cols) + '\n') 

    for o in nobel_winners:
        row = [str(o[col]) for col in cols] 
        f.write(','.join(row) + '\n')
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-1)

从第一个对象的键中获取数据列（即 `['category', 'name', ... ]`）。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-2)

按字母顺序对列进行排序。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-3)

使用 Python 的 `with` 语句来保证在离开代码块或发生任何异常时文件会被关闭。

![4](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-4)

`join` 从一个字符串列表（这里是 `cols`）创建一个连接字符串，由初始字符串（即 “category,name,..”）连接。

![5](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-5)

使用列键为 `nobel_winners` 中的对象创建一个列表。

现在我们已经创建了 CSV 文件，让我们使用 Python 来读取它并确保一切正确：



```
with open('data/nobel_winners.csv') as f:
    for line in f.readlines():
        print(line)

Out:
category,name,nationality,sex,year
Physics,Albert Einstein,Swiss,male,1921
Physics,Paul Dirac,British,male,1933
Chemistry,Marie Curie,Polish,female,1911
```

如上所示，我们的 CSV 文件格式良好。让我们使用 Python 内置的`csv`模块来读取它，然后以正确的方式创建一个 CSV 文件。

### CSV、TSV 和行列数据格式

逗号分隔值（CSV）或其制表符分隔的近亲（TSV）可能是最普遍的基于文件的数据格式。作为数据可视化工具，这些通常是你将收到的、可以施展魔法的形式。能够读写 CSV 文件及其各种奇特的变体，例如使用管道符或分号分隔，或使用`*`代替标准双引号的文件，是一项基本技能；Python 的`csv`模块能够完成几乎所有繁重的工作。让我们通过读写我们的`nobel_winners`数据来测试它的能力：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

将我们的`nobel_winners`数据（参见示例 2-1）写入 CSV 文件是一件相当简单的事情。`csv`有一个专用的`DictWriter`类，可以将我们的字典转换为 CSV 行。我们需要做的唯一明确的簿记工作是使用字典的键作为字段（即“category, name, nationality, sex”）向 CSV 文件写入标题：

```
import csv

with open('data/nobel_winners.csv', 'w') as f:
    fieldnames = nobel_winners[0].keys() 
    fieldnames = sorted(fieldnames) 
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader() 
    for w in nobel_winners:
        writer.writerow(w)
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-1)

你需要明确告诉写入器使用哪些`fieldnames`（在本例中，是`'category'`、`'name'`等键）。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-2)

为了可读性，我们将按字母顺序对 CSV 标题字段进行排序。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-3)

写入 CSV 文件标题（“category,name,…”）。

你可能读取 CSV 文件的频率会高于写入它们。^(1) 让我们读回刚刚写入的*nobel_winners.csv*文件。

如果你只想将`csv`用作一个卓越且高度可适应的文件行读取器，几行代码就能生成一个方便的迭代器，它可以将 CSV 行作为字符串列表传递：

```
with open('data/nobel_winners.csv') as f:
    reader = csv.reader(f)
    for row in reader: 
        print(row)

Out:
['category', 'name', 'nationality', 'sex', 'year']
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Physics', 'Paul Dirac', 'British', 'male', '1933']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO3-1)

遍历`reader`对象，消费文件中的行。

请注意，数字是以字符串形式读取的。如果你想对它们进行数值操作，你需要将任何数字列转换为相应的类型，在本例中是整数年份。

一种更方便的消费 CSV 数据的方法是将行转换为 Python 字典。这种*记录*形式也是我们用作转换目标的形式（一个`dict`的`list`）。`csv`有一个方便的`DictReader`正是为此目的：

```
import csv

with open('data/nobel_winners.csv') as f:
    reader = csv.DictReader(f)
    nobel_winners = list(reader) 

nobel_winners

Out:
[{'category': 'Physics', 'nationality': 'Swiss', \
 'year': '2021', 'name': 'Albert Einstein', 'sex': 'male'},
{'category': 'Physics', 'nationality': 'British', \
 'year': '1933', 'name': 'Paul Dirac', 'sex': 'male'},
{'category': 'Chemistry', 'nationality': 'Polish', \
 'year': '1911', 'name': 'Marie Curie', 'sex': 'female'}]
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO4-1)

将所有`reader`项插入一个列表。

如输出所示，我们只需要将`dict`的 year 属性转换为整数，以使`nobel_winners`符合本章的目标数据（示例 2-1），如下所示：

```
for w in nobel_winners:
    w['year'] = int(w['year'])
```

`csv`读取器不会从你的文件中推断数据类型，而是将所有内容解释为字符串。Pandas，Python 卓越的数据处理库，将尝试猜测数据列的正确类型，通常会成功。我们将在后面专门的 Pandas 章节中看到这一点。

`csv`有几个有用的参数来帮助解析 CSV 家族的成员：

`dialect`

默认为`'excel'`；指定一组特定于方言的参数。`excel-tab`是有时使用的替代方案。

`delimiter`

文件通常是逗号分隔的，但它们也可以使用`|`、`:`或`' '`代替。

`quotechar`

默认使用双引号，但你偶尔会发现使用`|`或`` ` ``代替。

你可以在[在线 Python 文档](https://docs.python.org/3/library/csv.html#csv-fmt-params)中找到`csv`的完整参数集。

现在我们已经成功使用`csv`模块写入和读取了目标数据，让我们将 CSV 派生的`nobel_winners` `dict`传递给`json`模块。

## JSON

在本节中，我们将使用 Python 的`json`模块来写入和读取我们的`nobel_winners`数据。让我们回顾一下我们正在使用的数据：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

对于字符串、整数和浮点数等数据原语，Python 字典可以轻松保存（或*转储*，用 JSON 术语）到 JSON 文件中，使用`json`模块。`dump`方法接受一个 Python 容器和一个文件指针，将前者保存到后者：

```
import json

with open('data/nobel_winners.json', 'w') as f:
     json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()

Out: '[{"category": "Physics", "name": "Albert Einstein",
"sex": "male", "person_data": {"date of birth": "14th March
1879", "date of death": "18th April 1955"}, "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"sex": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "sex":
"female"}]'
```

读取（或加载）JSON 文件同样简单。我们只需将打开的 JSON 文件传递给`json`模块的`load`方法：

```
import json

with open('data/nobel_winners.json') as f:
    nobel_winners = json.load(f)

nobel_winners
Out:
{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921}, 
...
```

[![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO5-1)

请注意，与我们的 CSV 文件转换不同，year 列的整数类型被保留了下来。

`json`有`loads`和`dumps`方法，它们是文件访问方法的对应物，将 JSON 字符串加载到 Python 容器中，并将 Python 容器转储为 JSON 字符串。

## 处理日期和时间

尝试将`datetime`对象转储到`json`会产生`TypeError`：

```
from datetime import datetime

json.dumps(datetime.now())
Out:
...
TypeError: datetime.datetime(2021, 9, 13, 10, 25, 52, 586792)
is not JSON serializable
```



当序列化字符串或数字等简单数据类型时，默认的`json`编码器和解码器就足够了。但对于日期等更专业的数据，你需要自己进行编码和解码。这并不像听起来那么难，而且很快就会成为常规操作。让我们首先看看如何将 Python 的[`datetime`s](https://docs.python.org/3/library/datetime.html#datetime-objects)编码为合理的 JSON 字符串。

编码包含`datetime`s 的 Python 数据最简单的方法是创建一个自定义编码器，如示例 2-2 所示，该编码器作为`cls`参数提供给`json.dumps`方法。此编码器会依次应用于数据中的每个对象，并将日期或日期时间转换为其 ISO 格式字符串（参见“处理日期、时间和复杂数据”）。

### 示例 2-2. 将 Python datetime 编码为 JSON

```python
import datetime
from dateutil import parser
import json

class JSONDateTimeEncoder(json.JSONEncoder): 
    def default(self, obj):
        if isinstance(obj, (datetime.date, datetime.datetime)): 
            return obj.isoformat()
        else:
            return json.JSONEncoder.default(self, obj)

def dumps(obj):
    return json.dumps(obj, cls=JSONDateTimeEncoder) 
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-1)

继承`JSONEncoder`以创建自定义的日期处理编码器。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-2)

测试对象是否为`datetime`类型，如果是，则返回任何日期或日期时间的`isoformat`（例如，*2021-11-16T16:41:14.650802*）。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-3)

使用`cls`参数设置自定义日期编码器。

让我们看看我们新的`dumps`方法如何处理一些`datetime`数据：

```python
now_str = dumps({'time': datetime.datetime.now()})
now_str
Out:
'{"time": "2021-11-16T16:41:14.650802"}'
```

`time`字段被正确转换为 ISO 格式字符串，可以解码为 JavaScript 的`Date`对象（参见“处理日期、时间和复杂数据”中的演示）。

虽然你可以编写一个通用的解码器来处理任意 JSON 文件中的日期字符串，^(2)但这可能并不可取。日期字符串的种类繁多且千奇百怪，这项工作最好由人工在几乎总是已知的数据集上完成。

`datetime.datetime`包中著名的`strptime`方法非常适合将已知格式的时间字符串转换为 Python 的`datetime`实例：

```python
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S') 

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO7-1)

`strptime`尝试使用各种指令（如`%Y`（带世纪的年份）和`%H`（零填充的小时数））将时间字符串与格式字符串匹配。如果成功，它会创建一个 Python `datetime`实例。有关可用指令的完整列表，请参阅[Python 文档](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior)。

如果`strptime`接收到的时间字符串与其格式不匹配，它会抛出一个方便的`ValueError`：

```python
dt = datetime.strptime('1/2/2021 12:32:11', '%Y/%m/%d %H:%M:%S')
-----------------------------------------------------------
ValueError                Traceback (most recent call last)
<ipython-input-111-af657749a9fe> in <module>()
----> 1 dt = datetime.strptime('1/2/2021 12:32:11',\
    '%Y/%m/%d %H:%M:%S')
...
ValueError: time data '1/2/2021 12:32:11' does not match
            format '%Y/%m/%d %H:%M:%S'
```

因此，要将已知格式的日期字段转换为`datetime`以用于字典列表`data`，你可以这样做：

```python
data = [
    {'id': 0, 'date': '2020/02/23 12:59:05'},
    {'id': 1, 'date': '2021/11/02 02:32:00'},
    {'id': 2, 'date': '2021/23/12 09:22:30'},
]

for d in data:
     try:
         d['date'] = datetime.strptime(d['date'],\
           '%Y/%m/%d %H:%M:%S')
     except ValueError:
         print('Oops! - invalid date for ' + repr(d))
Out:
Oops! - invalid date for {'id': 2, 'date': '2021/23/12 09:22:30'}
```

既然我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从 SQL 和 NoSQL 数据库读取数据以及将数据写入其中。

## SQL

对于与 SQL 数据库交互，SQLAlchemy 是最流行且在我看来是最好的 Python 库。如果速度和效率是问题，它允许你使用原始 SQL 指令，但也提供了一个强大的对象关系映射（ORM），允许你使用高级的、Pythonic 的 API 操作 SQL 表，本质上将它们视为 Python 类。

使用 SQL 读写数据同时允许用户将该数据视为 Python 容器是一个复杂的过程，尽管 SQLAlchemy 比底层 SQL 引擎用户友好得多，但它仍然是一个相当复杂的库。我将在这里介绍基础知识，以我们的数据为目标，但鼓励你花点时间阅读[SQLAlchemy](http://www.sqlalchemy.org/library.html#reference)上一些相当优秀的文档。让我们回顾一下我们打算写入和读取的`nobel_winners`数据集：

```python
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

让我们首先使用 SQLAlchemy 将我们的目标数据写入 SQLite 文件，从创建数据库引擎开始。

## 创建数据库引擎

开始 SQLAlchemy 会话时，你需要做的第一件事是创建一个数据库引擎。此引擎将与相关数据库建立连接，并执行 SQLAlchemy 生成的通用 SQL 指令和返回的数据所需的任何转换。

几乎每种流行的数据库都有相应的引擎，还有一个*内存*选项，它将数据库保存在 RAM 中，允许快速访问用于测试。^(3)这些引擎的伟大之处在于它们是可互换的，这意味着你可以使用方便的基于文件的 SQLite 数据库开发代码，然后在生产期间通过更改单个配置字符串切换到更工业化的数据库，如 Postgresql。有关可用引擎的完整列表，请查看[SQLAlchemy](https://docs.sqlalchemy.org/en/14/core/engines.html)。

指定数据库 URL 的格式是：

```
dialect+driver://username:password@host:port/database
```

因此，要连接到在本地主机上运行的`'nobel_winners'` MySQL 数据库，需要类似以下的内容。请注意，`create_engine`此时实际上并不执行任何 SQL 请求，而只是为此设置框架。^(4)

```python
engine = create_engine(\
           'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用基于文件的 SQLite 数据库，将`echo`参数设置为`True`，这将输出 SQLAlchemy 生成的任何 SQL 指令。注意冒号后使用了三个反斜杠：

```python
from sqlalchemy import create_engine

engine = create_engine(\
            'sqlite:///data/nobel_winners.db', echo=True)
```



SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用更新的声明式风格，除非有充分的理由需要采用更底层、更精细的方法。本质上，通过声明式映射，你从一个基类派生出你的 Python SQL 表类，然后 SQLAlchemy 会内省它们的结构和关系。更多详情请参阅 [SQLAlchemy](http://bit.ly/1tu8qlU)。

## 定义数据库表

我们首先使用 `declarative_base` 创建一个 `Base` 类。这个基类将用于创建表类，SQLAlchemy 将根据这些表类创建数据库的表结构。你可以使用这些表类以相当 Pythonic 的方式与数据库交互：

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数 SQL 库要求你正式定义表结构。这与 MongoDB 等无模式的 NoSQL 变体形成对比。我们将在本章后面看看 Dataset 库，它支持无模式的 SQL。

使用这个 `Base`，我们定义我们的各种表——在我们的例子中，是一个单独的 `Winner` 表。示例 2-3 展示了如何派生 `Base` 并使用 SQLAlchemy 的数据类型来定义表结构。注意 `__tablename__` 成员，它将用于命名 SQL 表并作为检索它的关键字，以及可选的自定义 `__repr__` 方法，它将在打印表行时使用。

### 示例 2-3. 定义一个 SQL 数据库表

```python
from sqlalchemy import Column, Integer, String, Enum
// ...

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True)
    category = Column(String)
    name = Column(String)
    nationality = Column(String)
    year = Column(Integer)
    sex = Column(Enum('male', 'female'))
    def __repr__(self):
        return "<Winner(name='%s', category='%s', year='%s')>"\
%(self.name, self.category, self.year)
```

在示例 2-3 中声明了我们的 `Base` 子类后，我们将其 `metadata` 的 `create_all` 方法与我们的数据库引擎一起提供，以创建我们的数据库。^(5) 因为我们在创建引擎时将 `echo` 参数设置为 `True`，所以我们可以在命令行中看到 SQLAlchemy 生成的 SQL 指令：

```python
Base.metadata.create_all(engine)

2021-11-16 17:58:34,700 INFO sqlalchemy.engine.Engine BEGIN (implicit)
...
CREATE TABLE winners (
	id INTEGER NOT NULL,
	category VARCHAR,
	name VARCHAR,
	nationality VARCHAR,
	year INTEGER,
	sex VARCHAR(6),
	PRIMARY KEY (id)
)...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

随着我们新的 `winners` 表被声明，我们可以开始向其中添加获奖者实例了。

## 使用会话添加实例

既然我们已经创建了数据库，我们需要一个会话来进行交互：

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用我们的 `Winner` 类来创建实例和表行，并将它们添加到会话中：

```python
albert = Winner(**nobel_winners[0]) 
session.add(albert)
session.new 
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics',
             year='1921')>])
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-1)

Python 方便的 `**` 运算符将我们的第一个 `nobel_winners` 成员解包为键值对：`(name='Albert Einstein', category='Physics'...)`。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-2)

`new` 是已添加到此会话中的任何项目的集合。

请注意，所有的数据库插入和删除都发生在 Python 中。只有当我们使用 `commit` 方法时，数据库才会被更改。

###### 提示

尽可能少地使用提交，让 SQLAlchemy 在幕后施展它的魔法。当你提交时，你的各种数据库操作应该由 SQLAlchemy 汇总并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你应该尽可能限制它，充分利用 SQLAlchemy 的簿记能力。

正如 `new` 方法所示，我们已经向会话添加了一个 `Winner`。我们可以使用 `expunge` 移除该对象，留下一个空的 `IdentitySet`：

```python
session.expunge(albert) 
session.new
Out:
IdentitySet([])
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO9-1)

从会话中移除该实例（有一个 `expunge_all` 方法可以移除所有添加到会话中的新对象）。

此时，尚未发生任何数据库插入或删除。让我们将 `nobel_winners` 列表的所有成员添加到会话中，并将它们提交到数据库：

```python
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:BEGIN (implicit)
...
INFO:sqlalchemy.engine.base.Engine:INSERT INTO winners (name,
category, year, nationality, sex) VALUES (?, ?, ?, ?, ?)
INFO:sqlalchemy.engine.base.Engine:(u'Albert Einstein',
u'Physics', 1921, u'Swiss', u'male')
...
INFO:sqlalchemy.engine.base.Engine:COMMIT
```

既然我们已经将 `nobel_winners` 数据提交到了数据库，让我们看看我们可以用它做什么，以及如何重新创建示例 2-1 中的目标列表。

## 查询数据库

要访问数据，你使用 `session` 的 `query` 方法，其结果可以被过滤、分组和交集，允许完整的标准 SQL 数据检索范围。你可以在 [SQLAlchemy 文档](http://docs.sqlalchemy.org/en/rel_1_0/orm/query.html)中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

让我们首先计算获奖者表中的行数：

```python
session.query(Winner).count()
Out:
3
```

接下来，让我们检索所有瑞士获奖者：

```python
result = session.query(Winner).filter_by(nationality='Swiss') 
list(result)
Out:
[<Winner(name='Albert Einstein', category='Physics',\
  year='1921')>]
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO10-1)

`filter_by` 使用关键字表达式；它的 SQL 表达式对应物是 `filter`——例如，`filter(Winner.nationality == 'Swiss')`。

现在让我们获取所有非瑞士的物理学获奖者：

```python
result = session.query(Winner).filter(\
             Winner.category == 'Physics', \
             Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是如何根据 ID 号获取一行：

```python
session.query(Winner).get(3)
Out:
<Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

现在让我们按年份排序检索获奖者：

```python
res = session.query(Winner).order_by('year')
list(res)
Out:
[<Winner(name='Marie Curie', category='Chemistry',\
year='1911')>,
 <Winner(name='Albert Einstein', category='Physics',\
year='1921')>,
 <Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

要重建我们的目标列表需要一点努力，将会话查询返回的 `Winner` 对象转换为 Python `dict`。让我们编写一个小函数，从 SQLAlchemy 类创建一个 `dict`。我们将使用一点表内省来获取列标签（参见示例 2-4）。

### 示例 2-4. 将 SQLAlchemy 实例转换为字典

```python
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns: 
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id') 
    return dat
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-1)

访问实例的表类以获取列对象列表。



![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-2)

如果 `delete_id` 为真，则移除 SQL 主键字段。

我们可以使用示例 2-4 来重构我们的 `nobel_winners` 目标列表：

```
winner_rows = session.query(Winner)
nobel_winners = [inst_to_dict(w) for w in winner_rows]
nobel_winners
Out:
[{'category': u'Physics',
  'name': u'Albert Einstein',
  'nationality': u'Swiss',
  'sex': u'male',
  'year': 1921},
  ...
]
```

你可以通过更改其映射对象的属性来轻松更新数据库行：

```
marie = session.query(Winner).get(3) 
marie.nationality = 'French'
session.dirty 
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry',
year='1911')>])
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-1)

获取玛丽·居里，国籍为波兰。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-2)

`dirty` 显示任何尚未提交到数据库的已更改实例。

让我们提交 `Marie` 的更改，并检查她的国籍是否已从波兰更改为法国：

```
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:UPDATE winners SET
nationality=? WHERE winners.id = ?
INFO:sqlalchemy.engine.base.Engine:('French', 3)
...

session.dirty
Out:
IdentitySet([])

session.query(Winner).get(3).nationality
Out:
'French'
```

除了更新数据库行，你还可以删除查询结果：

```
session.query(Winner).filter_by(name='Albert Einstein').delete()
Out:
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE
winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1

list(session.query(Winner))
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry',\
 year='1911')>]
```

如果需要，你也可以使用声明式类的 `__table__` 属性删除整个表：

```
Winner.__table__.drop(engine)
```

在本节中，我们处理了一个单一的 winners 表，没有任何外键或与其他表的关系，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时，提供了与使用隐式连接进行基本查询相同级别的便利性，通过向 `query` 方法提供多个表类或显式使用查询的 `join` 方法。更多详情请查看 [SQLAlchemy 文档中的示例](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html#querying-with-joins)。

## 使用 Dataset 更轻松地处理 SQL

我最近发现自己经常使用的一个库是 [Dataset](https://dataset.readthedocs.org/en/latest/)，这是一个旨在使处理 SQL 数据库比现有的强大工具（如 SQLAlchemy）更简单、更 Python 化的模块。^(6) Dataset 试图提供与处理无模式 NoSQL 数据库（如 MongoDB）时相同的便利程度，通过移除许多传统库所要求的正式样板代码，例如模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并可以利用这个一流库的强大功能、健壮性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自示例 2-1）。

让我们使用刚刚创建的 SQLite *nobel_winners.db* 数据库来测试 Dataset。首先，我们使用与 SQLAlchemy 相同的 URL/文件格式连接到我们的 SQL 数据库：

```
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

要获取我们的获奖者列表，我们从 `db` 数据库中获取一个表，使用其名称作为键，然后使用不带参数的 `find` 方法返回所有获奖者：

```
wtable = db['winners']
winners = wtable.find()
winners = list(winners)
winners
Out:
[OrderedDict([(u'id', 1), (u'name', u'Albert Einstein'),
 (u'category', u'Physics'), (u'year', 1921), (u'nationality',
 u'Swiss'), (u'sex', u'male')]), OrderedDict([(u'id', 2),
 (u'name', u'Paul Dirac'), (u'category', u'Physics'),
 (u'year', 1933), (u'nationality', u'British'), (u'sex',
 u'male')]), OrderedDict([(u'id', 3), (u'name', u'Marie
 Curie'), (u'category', u'Chemistry'), (u'year', 1911),
 (u'nationality', u'Polish'), (u'sex', u'female')])]
```

请注意，Dataset 的 `find` 方法返回的实例是 `OrderedDict`。这些有用的容器是 Python `dict` 类的扩展，行为与字典完全一样，只是它们记住项目插入的顺序，这意味着你可以保证迭代结果、弹出最后插入的项目等等。这是一个非常方便的附加功能。

###### 提示

对于数据处理者来说，最有用的 Python "内置电池" 之一是 `collections`，`Dataset` 的 `OrderedDict` 就来自这里。`defaultdict` 和 `Counter` 类特别有用。请查看 [Python 文档](https://docs.python.org/3/library/collections.html)中可用的内容。

让我们用 `Dataset` 重新创建我们的获奖者表，首先删除现有的表：

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
Out:
[]
```

要重新创建我们删除的获奖者表，我们不需要像 SQLAlchemy 那样定义模式（参见"定义数据库表"）。Dataset 将从我们添加的数据中推断出模式，隐式地完成所有 SQL 创建。这是在使用基于集合的 NoSQL 数据库时习惯的那种便利。让我们使用我们的 `nobel_winners` 数据集（示例 2-1）来插入一些获奖者字典。我们使用数据库事务和 `with` 语句来高效地插入我们的对象，然后提交它们。^(7)

```
with db as tx: 
     tx['winners'].insert_many(nobel_winners)
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO13-1)

使用 `with` 语句来保证事务 `tx` 被提交到数据库。

让我们检查一切是否顺利：

```
list(db['winners'].find())
Out:
[OrderedDict([(u'id', 1), (u'name', u'Albert Einstein'),
(u'category', u'Physics'), (u'year', 1921), (u'nationality',
u'Swiss'), (u'sex', u'male')]),
...
]
```

获奖者已被正确插入，并且它们的插入顺序由 `OrderedDict` 保留。

Dataset 非常适合基本的基于 SQL 的工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你使用 `query` 方法深入到 SQLAlchemy 的核心 API。

现在我们已经介绍了使用 SQL 数据库的基础知识，让我们看看 Python 如何使处理最流行的 NoSQL 数据库同样轻松。

## MongoDB

像 MongoDB 这样的以文档为中心的数据存储为数据处理者提供了很多便利。与所有工具一样，NoSQL 数据库有好的和坏的用例。如果你的数据已经经过精炼和处理，并且不预计需要基于优化表连接的强大 SQL 查询语言，那么 MongoDB 最初可能更容易使用。MongoDB 特别适合网络数据可视化，因为它使用二进制 JSON (BSON) 作为其数据格式。BSON 是 JSON 的扩展，可以处理二进制数据和 `datetime` 对象，并且与 JavaScript 配合得非常好。

让我们回顾一下我们打算写入和读取的目标数据集：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

用 Python 创建一个 MongoDB 集合只需要几行代码：



### 读取和写入数据

## 使用 Python

```
from pymongo import MongoClient

client = MongoClient() 
db = client.nobel_prize 
coll = db.winners 
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-1)

创建一个 MongoDB 客户端，使用默认的主机和端口。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-2)

创建或访问 `nobel_prize` 数据库。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-3)

如果 `winners` 集合存在，则检索它；否则（如本例所示），创建它。

MongoDB 数据库默认运行在 `localhost` 端口 `27017`，但也可以位于网络上的任何位置。它们还接受可选的用户名和密码。示例 2-5 展示了如何创建一个简单的实用函数来访问我们的数据库，并设置标准默认值。

### 示例 2-5. 访问 MongoDB 数据库

```
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost',\
                       port=27017, username=None, password=None):
    """ Get named database from MongoDB with/out authentication """
    # make Mongo connection with/out authentication
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s'%\ 
        (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)

    return conn[db_name]
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO15-1)

我们在 MongoDB URI（统一资源标识符）中指定数据库名称，因为用户可能没有该数据库的通用权限。

我们现在可以创建一个诺贝尔奖数据库并添加我们的目标数据集（示例 2-1）。让我们首先使用字符串常量获取一个 `winners` 集合：

```
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

插入我们的诺贝尔奖数据集非常简单：

```
coll.insert_many(nobel_winners)
coll.find()
Out:
{'_id': ObjectId('61940b7dc454e79ffb14cd25'),
  'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'year': 1921,
  'sex': 'male'},
 {'_id': ObjectId('61940b7dc454e79ffb14cd26'),
 ...
```

生成的 `ObjectId` 数组可用于未来的检索，但 MongoDB 已经在我们的 `nobel_winners` 列表上留下了它的印记，添加了一个隐藏的 `id` 属性。^([8)

###### 提示

MongoDB 的 `ObjectId` 具有很多隐藏功能，远不止是一个简单的随机标识符。例如，你可以获取 `ObjectId` 的生成时间，这为你提供了一个方便的时间戳：

```
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

完整详情请参阅 [MongoDB BSON 文档](https://www.mongodb.com/basics/bson)。

现在我们已经在 `winners` 集合中存储了一些项目，MongoDB 使得查找它们变得非常容易，其 `find` 方法接受一个字典查询：

```
res = coll.find({'category':'Chemistry'})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d6'),
  u'category': u'Chemistry',
  u'name': u'Marie Curie',
  u'nationality': u'Polish',
  u'sex': u'female',
  u'year': 1911}]
```

有许多特殊的美元符号前缀运算符，允许进行复杂的查询。让我们使用 `$gt`（大于）运算符查找 1930 年之后的所有获奖者：

```
res = coll.find({'year': {'$gt': 1930}})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d5'),
  u'category': u'Physics',
  u'name': u'Paul Dirac',
  u'nationality': u'British',
  u'sex': u'male',
  u'year': 1933}]
```

你也可以使用布尔表达式，例如，查找 1930 年之后的所有获奖者或所有女性获奖者：

```
res = coll.find({'$or':[{'year': {'$gt': 1930}},\
{'sex':'female'}]})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d5'),
  u'category': u'Physics',
  u'name': u'Paul Dirac',
  u'nationality': u'British',
  u'sex': u'male',
  u'year': 1933},
 {u'_id': ObjectId('55f8326f26a7112e547879d6'),
  u'category': u'Chemistry',
  u'name': u'Marie Curie',
  u'nationality': u'Polish',
  u'sex': u'female',
  u'year': 1911}]
```

你可以在 [MongoDB 文档](http://bit.ly/1Yxn5c1) 中找到可用查询表达式的完整列表。

作为最后的测试，让我们将新的 `winners` 集合转换回 Python 字典列表。我们将为此任务创建一个实用函数：

```
def mongo_coll_to_dicts(dbname='test', collname='test',\
                        query={}, del_id=True, **kw): 

    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))

    if del_id:
        for r in res:
            r.pop('_id')

    return res
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO16-1)

一个空的 `query dict {}` 将查找集合中的所有文档。`del_id` 是一个标志，默认情况下从项目中移除 MongoDB 的 `ObjectId`。

我们现在可以创建我们的目标数据集：

```
mongo_coll_to_dicts(DB_NOBEL_PRIZE, COLL_WINNERS)
Out:
[{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921},
  ...
]
```

MongoDB 的无模式数据库非常适合在个人工作或小型团队中进行快速原型设计。特别是在大型代码库中，可能会出现一个节点，此时正式的模式成为有用的参考和健全性检查；当你选择数据模型时，文档形式易于适应是一个额外的好处。能够将 Python 字典作为查询传递给 PyMongo 以及访问客户端生成的 `ObjectId` 是其他一些便利。

我们现在已经将 示例 2-1 中的 `nobel_winners` 数据通过了所有必需的文件格式和数据库。在总结之前，让我们考虑处理日期和时间的特殊情况。

### 处理日期、时间和复杂数据

能够舒适地处理日期和时间是数据可视化工作的基础，但也可能相当棘手。有许多方法可以将日期或日期时间表示为字符串，每种方法都需要单独的编码或解码。因此，在你自己的工作中最好确定一种格式，并鼓励其他人也这样做。我建议使用 [国际标准化组织（ISO）8601 时间格式](http://bit.ly/1OcC731) 作为日期和时间的字符串表示，并使用 [协调世界时（UTC）形式](http://bit.ly/1rtmDOT)。^(9) 以下是 ISO 8601 日期和日期时间字符串的几个示例：

| 2021-09-23 | 一个日期（Python/C 格式代码 `'%Y-%m-%d'`） |
| 2021-09-23T16:32:35Z | 一个 UTC（时间后的 *Z*）日期和时间（`'T%H:%M:%S'`） |
| 2021-09-23T16:32+02:00 | 一个正两小时（+02:00）的 UTC 偏移量（例如，中欧时间） |

注意准备好处理不同时区的重要性。这些时区并不总是在经度线上（参见 [维基百科的时区条目](https://en.wikipedia.org/wiki/Time_zone)），通常获得准确时间的最佳方法是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也很容易使用。作为 Web 数据可视化者，我们的主要关注点是创建一个字符串表示，该表示可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们以 Python `datetime` 的形式获取日期和时间，将其转换为字符串，然后看看该字符串如何被 JavaScript 消费。

首先我们生成我们的 Python `datetime`：

```
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```



这个字符串随后可以保存为 JSON 或 CSV 格式，由 JavaScript 读取，并用于创建`Date`对象：

```
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以使用`toISOString`方法将日期时间转换回 ISO 8601 字符串格式：

```
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python 中。

如果你知道处理的是 ISO 格式的时间字符串，Python 的`dateutil`模块应该能胜任。^(10) 但你可能还是想对结果进行合理性检查：

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,\
tzinfo=tzutc())
```

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，因为后者处理的是毫秒，而不是微秒。这在任何数据可视化工作中都不太可能成为问题，但记住这一点以防出现奇怪的时间错误是好的。

## 总结

本章旨在让你能够熟练使用 Python 在数据可视化者可能遇到的各种文件格式和数据库之间移动数据。有效且高效地使用数据库是一项需要时间学习的技能，但你现在应该对大多数数据可视化用例的基本读写操作感到得心应手。

既然我们已经为数据可视化工具链提供了至关重要的润滑剂，让我们开始学习后续章节所需的基本 Web 开发技能。

^(1) 我建议使用 JSON 而不是 CSV 作为首选数据格式。

^(2) Python 模块`dateutil`有一个解析器，可以合理地解析大多数日期和时间，这可能是一个很好的基础。

^(3) 需要注意的是，为测试和生产使用不同的数据库配置可能是个坏主意。

^(4) 关于*延迟初始化*的详细信息，请参阅[SQLAlchemy](http://docs.sqlalchemy.org/en/latest/core/engines.html)。

^(5) 这假设数据库尚不存在。如果存在，`Base`将用于创建新的插入和解释检索。

^(6) Dataset 的官方座右铭是“懒人的数据库”。它不是标准 Anaconda 包的一部分，因此你需要使用 pip 从命令行安装：`$ pip install dataset`。

^(7) 有关如何使用事务来分组更新的更多详细信息，请参阅[此文档](https://dataset.readthedocs.org/en/latest/quickstart.html#using-transactions)。

^(8) MongoDB 的一个酷炫之处在于`ObjectId`是在客户端生成的，无需向数据库查询它们。

^(9) 要从 UTC 获取实际的本地时间，你可以存储时区偏移量，或者更好的是，从地理坐标推导出来；这是因为时区并不完全遵循经线。

^(10) 要安装，只需运行`pip install python-dateutil`。`dateutil`是 Python `datetime`的一个非常强大的扩展；可以在[Read the Docs](https://dateutil.readthedocs.org/en/latest/)上查看。

# 第 3 章 使用 Python 从网络获取数据

数据可视化者技能组合的一个基本部分是以尽可能干净的形式获取正确的数据集。有时你会得到一个干净、整洁的数据集进行分析，但更多时候，你的任务是查找数据和/或清理提供的数据。

而且如今，获取数据通常涉及从网络获取。有多种方法可以实现这一点，Python 提供了一些优秀的库，使数据获取变得轻松。

从网络获取数据的主要方式有：

*   通过 HTTP 获取原始数据文件（例如 JSON 或 CSV 格式）

*   使用专用 API 获取数据

*   通过 HTTP 获取网页并在本地解析所需数据来抓取数据

本章将依次介绍这些方法，但首先让我们熟悉一下最好的 Python HTTP 库：`requests`。

## 使用 requests 库获取网络数据

正如我们在[待添加链接]中看到的，Web 浏览器用于构建网页的文件是通过超文本传输协议（HTTP）传输的，该协议最初由[Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee)开发。获取网络内容以解析数据涉及发出 HTTP 请求。

处理 HTTP 请求是任何通用语言的重要组成部分，但过去用 Python 获取网页是一件相当麻烦的事情。老牌的`urllib2`库并不友好，API 非常笨重。[`requests`](http://docs.python-requests.org/en/latest/)（由 Kennith Reitz 提供）改变了这一点，使 HTTP 变得相对轻松，并迅速成为首选的 Python HTTP 库。

`requests`不是 Python 标准库的一部分^(1)，但它是[Anaconda 包](http://docs.continuum.io/anaconda/pkg-docs)的一部分（参见[待添加链接]）。如果你不使用 Anaconda，以下`pip`命令应该可以完成任务：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的是 2.7.9 之前的 Python 版本（我强烈建议尽可能使用 Python 3+），那么使用`requests`可能会产生一些[安全套接字层（SSL）](https://en.wikipedia.org/wiki/SSL)警告。升级到较新的 SSL 库应该可以解决这个问题：^(2)

```
$ pip install --upgrade ndg-httpsclient
```

现在你已经安装了`requests`，就可以执行本章开头提到的第一个任务，从网络上获取一些原始数据文件了。

## 使用 requests 获取数据文件

Python 解释器会话是测试`requests`功能的好方法，所以找一个友好的本地命令行，启动 IPython，并导入`requests`：

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用该库下载一个维基百科页面。我们使用`requests`库的`get`方法获取页面，并按照惯例将结果赋值给一个`response`对象。

```
response = requests.get(\
"https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的[`dir`](https://docs.python.org/3/library/functions.html#dir)方法获取`response`对象的属性列表：

```
dir(response)
Out:
...
 'content',
 'cookies',
 'elapsed',
 'encoding',
 'headers',
 ...
 'iter_content',
 'iter_lines',
 'json',
 'links',
 ...
 'status_code',
 'text',
 'url']
```

这些属性大多不言自明，共同提供了关于生成的 HTTP 响应的大量信息。通常你只会使用其中一小部分属性。首先，让我们检查响应的状态：

```
response.status_code
Out: 200
```

正如所有优秀的极简 Web 开发者所知，200 是表示成功的[HTTP 状态码](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)。除了 200，最常见的状态码有：

401（未授权）

尝试未经授权的访问

400（错误请求）

尝试错误地访问 Web 服务器

403（禁止）

类似于 401，但没有登录机会

404（未找到）

尝试访问不存在的网页

500（内部服务器错误）

通用的、兜底的错误

所以，例如，如果我们在请求中拼写错误，要求查看`SNoble_Prize`页面，我们会得到一个 404（未找到）错误：



```
not_found_response = requests.get(\
"http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

在我们收到拼写正确的请求返回的 200 OK 响应后，让我们来看看返回的一些信息。通过 `headers` 属性可以快速概览：

```
response.headers
Out: {
  'Date': 'Sat, 23 Oct 2021 23:58:49 GMT',
  'Server': 'mw1435.eqiad.wmnet',
  'Content-Length': '87144', ...
  'Content-Encoding': 'gzip', ...
  'Last-Modified': 'Sat, 23 Oct 2021 17:14:09 GMT', ...
  'Date': 'Mon, 23 Nov 2015 21:33:52 GMT',
  'Content-Type': 'text/html; charset=UTF-8'...
  }
```

这显示了，除其他信息外，返回的页面是 gzip 编码的，大小为 87 KB，`Content-Type` 为 `text/html`，使用 Unicode UTF-8 编码。

既然我们知道返回的是文本，我们可以使用响应的 `text` 属性来查看具体内容：

```
response.text
Out: u'<!DOCTYPE html>\n<html lang="en"
dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
/>\n<title>Nobel Prize - Wikipedia, the free
encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在 “抓取数据” 中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

`requests` 可以是将网络数据获取到你的程序或 Python 会话中的便捷方式。例如，我们可以从庞大的 [美国政府目录](https://data.gov) 中抓取一个数据集，该目录通常提供多种文件格式（例如 JSON 或 CSV）的选择。随机选择一个，以下是来自 2006-2010 年关于食品负担能力研究的数据，采用 JSON 格式。请注意，我们检查了它是否被正确获取，状态码为 `200`：

```
response = requests.get(
"https://chhs.data.ca.gov/api/views/pbxw-hhq8/rows.json?\
accessType=DOWNLOAD")

response.status_code
Out: 200
```

###### 警告

不幸的是，访问 *data.gov* 上的数据集有点不可靠。如果示例数据集不可用，我建议选择另一个，并确保你可以使用 requests 访问其数据。

对于 JSON 数据，`requests` 提供了一个便捷方法，允许我们将响应数据作为 Python 字典访问。这包含元数据和数据项列表：

```
data = response.json()
data.keys()
Out:
[u'meta', u'data']

data['meta']['view']['description']
Out: u'This table contains data on the average cost of a
market basket of nutritious food items relative to income for
female-headed households with children, for California, its
regions, counties, and cities/towns.  The ratio uses data from
the U.S. Department of Agriculture...

data['data'][0]
Out:
[1,
 u'4303993D-76F7-4A5C-914E-FDEA4EAB67BA',
 ...
 u'Food affordability for female-headed household with
 children under 18 years',
 u'2006-2010',
 u'1',
 u'AIAN',
 u'CA',
 u'06',
 u'California', ...
```

现在我们已经从网上抓取了一个原始页面和一个 JSON 文件，让我们看看如何使用 `requests` 来消费网络数据 API。

## 使用 Python 消费来自 Web API 的数据

如果你需要的数据文件不在网上，很可能有一个应用程序编程接口（API）在提供你需要的数据。使用它将涉及向相应的服务器发出请求，以固定格式或你可以在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些晦涩的格式。对于 JavaScript 数据可视化工具来说，JavaScript 对象表示法（JSON）显然是首选（参见 [待添加链接]）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，存在于 Web 上的三种主要 API 类型之间在架构上曾有过一场小规模的战争：

[REST](https://en.wikipedia.org/wiki/Representational_state_transfer)

REpresentational State Transfer 的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如 */user/kyran*）的组合来访问、创建和修改数据。

[XML-RPC](https://en.wikipedia.org/wiki/XML-RPC)

一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。

[SOAP](https://en.wikipedia.org/wiki/SOAP)

Simple Object Access Protocol 的缩写，使用 XML 和 HTTP。

这场战斗似乎以 [RESTful API](http://en.wikipedia.org/wiki/Representational_state_transfer) 的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见 [待添加链接]）之外，这里的一些标准化使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。

大多数对远程数据的访问和操作可以用 CRUD（创建、检索、更新、删除）这个首字母缩写来概括，最初是为了描述关系数据库中实现的所有主要功能。HTTP 提供了 CRUD 的对应物：POST、GET、PUT 和 DELETE 动词，而 REST 抽象建立在对这些动词的使用之上，作用于 [统一资源标识符（URI）](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)。

关于什么是和什么不是正确的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如 *[*http://example.com/api/items/2*](http://example.com/api/items/2)*）应包含执行 CRUD 操作所需的所有信息。特定操作（例如 GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它们将有状态信息放在请求头的元数据中。可以将 URI 想象为数据的虚拟地址，而 CRUD 则是你可以在其上执行的所有操作。

作为热衷于获取一些有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是 GET，接下来的示例将重点介绍如何使用各种知名的 Web API 获取数据。希望会显现出一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束很好地规范了 RESTful API 的形式，但主题上仍然存在许多变体。

### 使用 requests 消费 RESTful Web API

`requests` 围绕主要的 HTTP 请求动词提供了相当多的功能。要获得良好的概述，请参阅 [requests 快速入门](http://docs.python-requests.org/en/latest/user/quickstart/)。为了获取数据，你几乎只会使用 GET 和 POST，其中 GET 是使用最广泛的动词。POST 允许你模拟 Web 表单，包括登录详情、字段值等。在那些你需要驱动一个带有许多选项选择器的 Web 表单的场合，`requests` 使得使用 POST 进行自动化变得容易。GET 涵盖了几乎所有其他内容，包括无处不在的 [RESTful API](http://bit.ly/1a1kVX5)，它们提供了网络上越来越多的格式良好的数据。

### 世界银行的气候变化 API

世界银行提供来自全面气候模型的全球气候建模数据。这些规范数据集可以从一个免费提供的 RESTful API 中检索。让我们看看如何使用 Python 和 `requests` 使这个过程更用户友好，并检查请求是否格式良好。

API 的主要文档可以在这里找到 [here](https://datahelpdesk.worldbank.org/knowledgebase/articles/902061-climate-data-api)。我们感兴趣的是获取特定国家的数据，因此首先要注意的是所有此类 API 调用都将具有此根 URL：

```
CLIMATE_API_URL =\ "http://climatedataapi.worldbank.org/climateweb/rest/v1/country/"
```

数据类型使用稍微令人困惑的代码提供。让我们使用 Python 字典来翻译它们，使其更用户友好：



```
TYPES = {'monthly':'mavg', 'yearly': 'annualavg',\
          'monthly_change': 'manom', 'yearly_change': 'annualanom'}
```

我们将对可用的变量做同样的处理：

```
VARS = {'rainfall': 'pr', 'temp': 'tas'}
```

有效的起始年份数量有限，间隔为二十年。我们将它们存储在一个列表中以便验证：

```
VALID_START_YEARS = [1920, 1940, 1960, 1980, 2020, 2040, 2060, 2080]
```

最后，我们对有效的数据类型扩展名做同样的处理，并为我们感兴趣的主要模型提供一些更友好的键名：

```
VALID_EXTS = ['json', 'csv', 'xml']
MODELS = {'BCM2': 'bccr_bcm2_0', 'CSIRO': 'csiro_mk3_5',\
           'UKMOCM': 'ukmo_hadcm3', 'UKMOGEM': 'ukmo_hadgem1'}
```

有了这些定义，我们就可以构建一个函数，该函数将接受一组 API 变量并返回请求的数据（假设请求有效）。`get_climate_data` 由以下参数定义：

```
def get_climate_data(country='USA', typ='monthly', var='temp',\
                        start=2020, model='BCM2', ext='json'):
```

`get_climate_data` 首先检查变量是否有效。如果无效，则会引发一个 Python `Exception`：

```
if not typ in TYPES.keys():
    raise Exception('invalid type: %s'%typ)

if not var in VARS.keys():
    raise Exception('invalid variable: %s'%var)

if start not in VALID_START_YEARS:
    raise Exception('The start date must be one of '\
    + repr(VALID_START_YEARS))

if model not in MODELS.keys():
    raise Exception('Model must be one of '\
    + repr(MODELS.keys()))
```

如果变量有效，我们就可以构建请求 URL，将一个格式化字符串附加到 API 的根 URL。然后我们使用 `requests` 从 API 获取响应：

```
url = CLIMATE_API_URL +\
    f'/{TYPES[typ]}/{VARS[var]}/{start}/{start+19}/{country}.{ext}'
response = requests.get(url)
```

再检查一次以确保此请求成功：

```
if not response.status_code == 200:
    raise Exception('Request failed with status code '\
    + str(response.status_code))
```

最后，我们过滤生成的 `json` 数据数组（每个模型类型对应一个字典），以获取请求的模型类型并返回结果：

```
data = {}
for model_data in response.json():
    if model_data['gcm'] == MODELS[model]:
        data = model_data
        break

return data
```

我们现在可以使用我们的辅助函数来检索感兴趣的具体数据。例如，要查找澳大利亚 `CSIRO` 研究所预测的中国在 2020-2039 年期间的年平均气温：

```
get_climate_data(typ='yearly', start=2020, country="CHN",\
                    model='CSIRO')
url: http://climatedataapi.worldbank.org/climateweb/rest/v1/
    country/annualavg/tas/2020/2039/CHN.json

Out:
{'scenario': 'a2',
 'gcm': 'csiro_mk3_5',
 'variable': 'tas',
 'fromYear': 2020,
 'toYear': 2039,
 'annualData': [8.869213305023123]}
```

我们可以使用我们的 API 调用函数进行一些数据可视化草图。我们将使用 Matplotlib 的 [Pyplot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html) 模块来演示印度预测的月度温度差异，比较 1980-1999 年与 2020-2039 年。首先，我们将获取必要的数据并将其存储在几个变量中：

```
ind_1980 = get_climate_data(typ='monthly', start=1980,\
                                country="IND", model='UKMOCM')

ind_2020 = get_climate_data(typ='monthly', start=2020,\
                                country="IND", model='UKMOCM')
```

每个 `ind_*` 字典都包含一个 `monthVals` 数组，其中是月度数据。我们可以将其与一个包含 12 个（月份）的数值数组一起绘制，并比较这两条线，清晰地显示出印度气温的估计上升：

```
import matplotlib.pyplot as plt

months = range(12) # x values to plot against

plt.figure(figsize=(8, 4))
plt.plot(months, ind_1980['monthVals'])
plt.plot(months, ind_2020['monthVals'], linestyle='--')
```

生成的图表可以在 图 3-1 中看到，其中虚线显示了 2020 年升高的温度。

![dvpj 0501b](img/dvpj_0501b.png)

###### 图 3-1\. 从世界银行 API 获取气候数据

### 获取诺贝尔数据可视化所需的国家数据

有一些国家统计数据对于我们将使用工具链构建的诺贝尔奖可视化非常有用。人口规模、三位字母的国际代码（例如，GDR、USA）和地理中心在可视化国际奖项及其分布时可能很有用。[REST countries](https://restcountries.eu/) 是一个方便的 RESTful 网络资源，提供各种国际统计数据。让我们用它来获取一些数据。

对 REST countries 的请求采用以下形式：

```
https://restcountries.eu/rest/v1/<field>/<name>?<params>
```

与 OECD API（参见[待添加链接]）一样，我们可以创建一个简单的调用函数，以便轻松访问 API 的数据，如下所示：

```
REST_EU_ROOT_URL = "http://restcountries.eu/rest/v1"

def REST_country_request(field='all', name=None, params=None):

    headers={'User-Agent': 'Mozilla/5.0'} 

    if not params:
        params = {}

    if field == 'all':
         response = requests.get(REST_EU_ROOT_URL + '/all')
         return response.json()

    url = '%s/%s/%s'%(REST_EU_ROOT_URL, field, name)
    print('Requesting URL: ' + url)
    response = requests.get(url, params=params, headers=headers)

    if not response.status_code == 200: 
        raise Exception('Request failed with status code ' \
        + str(response.status_code))

     return response.json() # JSON encoded data
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-1)

在请求头中指定有效的 `User-Agent` 通常是个好主意。否则，某些站点可能会拒绝该请求。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-2)

在返回响应之前，确保它具有 OK (200) HTTP 代码；否则，引发一个带有有用消息的异常。

有了 `REST_country_request` 函数，让我们获取所有使用美元作为货币的国家列表：

```
response = REST_country_request('currency', 'usd')
response
Out:
[{u'alpha2Code': u'AS',
  u'alpha3Code': u'ASM',
  u'altSpellings': [u'AS',
  ...
  u'capital': u'Pago Pago',
  u'currencies': [u'USD'],
  u'demonym': u'American Samoan',
  ...
  u'latlng': [12.15, -68.266667],
  u'name': u'Bonaire',
  ...
  u'name': u'British Indian Ocean Territory',
  ...
  u'name': u'United States Minor Outlying Islands',
  ...
```

REST countries 的完整数据集相当小，因此为了方便，我们将存储一份副本作为 JSON 文件。我们将在后面的章节中，在探索性和展示性数据可视化中使用它：

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

现在我们已经编写了几个自己的 API 消费者，让我们来看一些专门的库，它们将一些较大的 Web API 封装成易于使用的形式。

## 使用库访问 Web API

`requests` 能够与几乎所有 Web API 进行协商，通常像 “世界银行的气候变化 API” 中演示的小函数就是你所需要的。但是，随着 API 开始添加身份验证并且数据结构变得更加复杂，一个好的包装库可以省去很多麻烦并减少繁琐的簿记工作。在本节中，我将介绍一些更流行的[包装库](https://en.wikipedia.org/wiki/Wrapper_library)，让你了解工作流程和一些有用的起点。



### 使用 Google 电子表格

如今，拥有*云端*的实时数据集变得越来越普遍。例如，你可能需要可视化某个 Google 电子表格的某些方面，而该表格是一个团队的共享数据池。我倾向于将这些数据从 Google 生态系统中提取出来，放入 Pandas 中进行探索（参见第 8 章），但一个优秀的库可以让你*就地*访问和处理数据，根据需要处理网络流量。

[Gspread](https://github.com/burnash/gspread) 是访问 Google 电子表格最知名的 Python 库，使用起来相对轻松。

你需要 [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth) 凭据才能使用该 API。^(3) 最新的指南可以在[这里](http://bit.ly/292nobI)找到。按照这些说明操作，应该会提供一个包含你私钥的 JSON 文件。

你需要安装 `gspread` 和最新的 `google-auth` 客户端库。以下是使用 `pip` 安装的方法。

```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，你可能还需要 PyOpenSSL：

```
$ pip install PyOpenSSL
```

更多详情和故障排除，请参阅 [Read the Docs](http://bit.ly/28W0XqK)。

###### 注意

Google 的 API 假定你尝试访问的电子表格由你的 API 账户拥有或共享，而不是你的个人账户。用于共享电子表格的电子邮件地址可以在你的 [Google 开发者控制台](http://bit.ly/28SSIbd)以及使用 API 所需的 JSON 凭据密钥中找到。它应该类似于 `account-1@My Project…iam.gserviceaccount.com`。

安装了这些库后，你应该只需几行代码就能访问你的任何电子表格。我使用的是 Microbe-scope 电子表格，你可以在[这里](http://bit.ly/1UgxdpH)查看。示例 3-1 展示了如何加载该电子表格。

##### 示例 3-1. 打开一个 Google 电子表格

```
import gspread

gc = gspread.service_account(\
                   filename='data/google_credentials.json') 

ss = gc.open("Microbe-scope") 
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-1)

JSON 凭据文件是 Google 服务提供的文件，通常形式为 *My Project-b8ab5e38fd68.json*。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-2)

这里我们通过名称打开电子表格。其他方法有 `open_by_url` 或 `open_by_id`。详情请参阅[这里](http://gspread.readthedocs.org/en/latest/index.html#gspread.Client)。

现在我们已经获得了电子表格，我们可以查看它包含的工作表：

```
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选择了工作表 `bugs` 后，`gspread` 允许你访问和更改列、行和单元格的值（假设该表不是只读的）。因此，我们可以使用 `col_values` 命令获取第二列的值：

```
ws.col_values(1)
Out: [None,
 'grey = not plotted',
 'Anthrax (untreated)',
 'Bird Flu (H5N1)',
 'Bubonic Plague (untreated)',
 'C.Difficile',
 'Campylobacter',
 'Chicken Pox',
 'Cholera',...
```

###### 提示

如果你在使用 `gspread` 访问 Google 电子表格时遇到 `BadStatusLine` 错误，可能是因为会话已过期。重新打开电子表格应该可以恢复正常。这个[未解决的 `gspread` 问题](http://bit.ly/291Vlch)提供了更多信息。

虽然你可以直接使用 `gspread` 的 API 和 Matplotlib 等绘图库进行绘图，但我更喜欢将整个工作表发送到 Pandas，这是 Python 强大的程序化电子表格工具。这可以通过 `gspread` 的 `get_all_records` 轻松实现，它返回一个字典项列表。这个列表可以直接用于初始化 Pandas 的 `DataFrame`（参见 “DataFrame”）：

```
df = pd.DataFrame(ws.get_all_records())
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):
                                          41 non-null object
average basic reproductive rate           41 non-null object
case fatality rate                        41 non-null object
infectious dose                           41 non-null object
...
upper R0                                  41 non-null object
viral load in acute stage                 41 non-null object
yearly fatalities                         41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

在第 8 章中，我们将看到如何交互式地探索 `DataFrame` 的数据。

### 使用 Tweepy 调用 Twitter API

社交媒体的兴起产生了大量数据，也激发了人们对其包含的社交网络、热门标签和媒体风暴进行可视化的兴趣。Twitter 的广播网络可能是酷炫数据可视化最丰富的来源，其 API 提供了按用户、标签、日期等过滤的推文。^(4)

Python 的 Tweepy 是一个易于使用的 Twitter 库，提供了许多有用的功能，例如用于流式传输实时 Twitter 更新的 `StreamListener` 类。要开始使用它，你需要一个 Twitter 访问令牌，你可以按照 [Twitter 文档](https://dev.twitter.com/oauth/overview/application-owner-access-tokens)中的说明创建你的 Twitter 应用程序来获取。创建此应用程序后，你可以通过点击 [Twitter 应用页面](https://apps.twitter.com/)上的链接来获取应用的密钥和访问令牌。

Tweepy 通常需要此处显示的四个授权元素：

```
#### 用于访问 Twitter API 的用户凭据变量
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，访问推文简直再容易不过了。这里我们使用我们的令牌和密钥创建一个 OAuth `auth` 对象，并用它来启动一个 API 会话。然后我们可以从我们的主页时间线获取最新的推文：

```
In [0]: import tweepy

        auth = tweepy.OAuthHandler(consumer_key,\
                                   consumer_secret)
        auth.set_access_token(access_token, access_token_secret)

        api = tweepy.API(auth)

        public_tweets = api.home_timeline()
        for tweet in public_tweets:
            print(tweet.text)
```

```
RT @Glinner: Read these tweets https://t.co/QqzJPsDxUD
Volodymyr Bilyachat https://t.co/VIyOHlje6b +1 bmeyer
#javascript
RT @bbcworldservice: If scientists edit genes to
make people healthier does it change what it means to be
human? https://t.co/Vciuyu6BCx h…
RT @ForrestTheWoods:
Launching something pretty cool tomorrow. I'm excited. Keep
...
```

Tweepy 的 `API` 类提供了许多便捷方法，你可以在 [Tweepy 文档](http://docs.tweepy.org/en/v3.2.0/api.html#api-reference)中查看。一个常见的可视化是使用网络图来展示 Twitter 子群体中朋友和关注者的模式。Tweepy 的 `followers_ids`（获取所有关注者）和 `friends_ids`（获取所有被关注者）方法可用于构建这样的网络：



```
my_follower_ids = api.get_follower_ids() 

followers_tree = {'followers': []}
for id in my_follower_ids:
    # 获取你关注者的关注者
    try:
         follower_ids = api.get_follower_ids(user_id=id) 
    except tweepy.errors.Unauthorized:
         print("无权访问用户 %d 的关注者列表"\
               %(id))

    followers_tree['followers'].append(\
        {'id': id, 'follower_ids': follower_ids})
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-1)

获取你的关注者 ID 列表（例如，`[1191701545, 1554134420, …]`）。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-2)

`follower_ids`的第一个参数可以是用户 ID 或屏幕名称。

请注意，如果你尝试为任何拥有超过一百个关注者的人构建网络，很可能会遇到速率限制错误（参见[此处](https://stackoverflow.com/questions/61278571/understanding-twitter-api-rate-limits-using-sandbox-environment-and-searchtweets)了解解释）。为了克服这个问题，你需要实现一些基本的速率限制，将你的请求次数减少到每 15 分钟 180 次。或者，你可以向 Twitter 付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能会揭示围绕特定个人或主题聚集的群体和子群体的一些有趣信息。在[Gabe Sawhney 的博客](http://gabesawhney.com/visualizing-twitter-clusters-with-gephi-update/)上有一个很好的 Twitter 分析示例。

Tweepy 最酷的功能之一是它的`StreamListener`类，它使得实时收集和处理过滤后的推文变得容易。Twitter 流的实时更新已被许多令人难忘的可视化所使用，例如[tweetping](http://tweetping.net/)。让我们设置一个小流来记录提及 Python、JavaScript 和 Dataviz 的推文。我们这里只是将结果打印到屏幕（在`on_data`中），但通常你会将它们缓存到文件或数据库中（或者使用 SQLite 两者都做）。

```python
import json

class MyStream(tweepy.Stream):
    """ 自定义推文流 """

    def on_data(self, tweet):
        """对推文数据进行一些处理..."""
        print(tweet)

    def on_error(self, status):
        return True # 保持流打开

stream = MyStream(consumer_key, consumer_secret,\
                     access_token, access_token_secret)
#### 使用关键词跟踪列表启动流
stream.filter(track=['python', 'javascript', 'dataviz'])
```

既然我们已经体验了在寻找有趣数据时可能遇到的 API 类型，让我们来看看主要的技术，如果像通常情况一样，没有人以整洁、用户友好的形式提供你想要的数据：使用 Python 抓取数据。

#### 抓取数据

抓取是从网络上获取那些并非设计为可程序化消费的数据的主要隐喻。这是一个相当好的隐喻，因为抓取通常在于在移除过多和过少之间取得平衡。创建从网页中提取恰到好处的数据的程序，尽可能干净利落，这是一项工艺技能，而且通常相当混乱。但回报是获得通常无法以任何其他方式获取的可可视化数据。以正确的方式处理，抓取甚至可以带来内在的满足感。

## 为什么我们需要抓取

在一个理想的虚拟世界中，在线数据将被组织在图书馆中，所有内容都通过一个复杂的杜威十进制系统为网页编目。不幸的是，对于热衷于数据狩猎的人来说，网络是有机增长的，通常不受为新兴数据可视化者提供易于数据访问的考虑所约束。因此，实际上，网络就像一个巨大的数据堆，其中一些是干净可用的（值得庆幸的是，这个比例正在增加），但大部分是格式不良且为人类消费而设计的。而人类能够解析那种混乱、格式不良的数据，而我们相对笨拙的计算机则难以处理。^(5)

抓取是关于设计选择模式，以获取我们想要的数据并留下其余部分。如果我们幸运的话，包含数据的网页会有有用的指针，比如命名的表格、特定的标识符而不是通用的类等等。如果我们不走运，那么这些指针就会缺失，我们将不得不使用其他模式，或者在最坏的情况下，使用序数说明符，比如*主 div 中的第三个表格*。这些显然相当脆弱，如果有人在第三个表格上方添加一个表格，它们就会失效。

在本节中，我们将处理一个小的抓取任务，获取一些诺贝尔奖获得者的数据。我们将使用 Python 的顶级 BeautifulSoup 进行这次轻量级的抓取尝试，将 Scrapy 的强大功能留到下一章。

###### 注意

数据和图像在网上的事实并不意味着它们可以自由使用。对于我们的抓取示例，我们将使用维基百科，它允许在[知识共享许可协议](https://en.wikipedia.org/wiki/Creative_Commons_license)下完全重用。确保你抓取的任何内容都是可用的是个好主意，如果有疑问，请联系网站维护者。你可能至少需要引用原始作者。

### BeautifulSoup 和 lxml

Python 的关键轻量级抓取工具是`BeautifulSoup`和`lxml`。它们的主要选择语法不同，但令人困惑的是，每个都可以使用对方的解析器。共识似乎是 lxml 的解析器要快得多，但 BeautifulSoup 的解析器在处理格式不良的 HTML 时可能更健壮。就个人而言，我发现 lxml 足够健壮，其基于[xpaths](https://en.wikipedia.org/wiki/XPath)的语法更强大，通常更直观。我认为对于来自 Web 开发、熟悉 CSS 和 jQuery 的人来说，基于 CSS 选择器的选择要自然得多。根据你的系统，lxml 通常是 BeautifulSoup 的默认解析器。我们将在以下部分中使用它。

BeautifulSoup 是 Anaconda 包的一部分（参见[待添加链接]），并且可以使用`pip`轻松安装：

```bash
$ pip install beautifulsoup4
$ pip install lxml
```

### 第一次抓取尝试

有了 requests 和 BeautifulSoup，让我们给自己一个小任务，获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从[维基百科诺贝尔奖主页](http://en.wikipedia.org/wiki/List_of_Nobel_laureates)开始。向下滚动会显示一个按年份和类别列出所有获奖者的表格，这很好地满足了我们的最低数据要求。

某种 HTML 浏览器对于网页抓取几乎是必须的，而我所知道的最好的浏览器是 Chrome 的 Web 开发者 Elements 标签页（参见[待添加链接]）。图 3-2 展示了查询网页结构所涉及的关键元素。我们需要知道如何选择感兴趣的数据，在本例中是维基百科表格，同时避免页面上的其他元素。制作良好的选择器模式是有效抓取的关键，使用元素检查器高亮 DOM 元素可以为我们提供 CSS 模式，通过右键单击还可以提供 xpath。后者是 DOM 元素选择的一种特别强大的语法，也是我们工业级抓取解决方案`Scrapy`的基础。

![dvpj 0501](img/dvpj_0501.png)

###### 图 3-2。维基百科诺贝尔奖主页：A 和 B 显示了 wikitable 的 CSS 选择器。右键单击并选择 C（复制 XPath）给出了表格的 xpath（`//*[@id="mw-content-text"]/table[1]`）。D 显示了由 jQuery 生成的`thead`标签。

#### 获取 Soup

在抓取感兴趣的网页之前，你需要做的第一件事是用 BeautifulSoup 解析它，将 HTML 转换为标签树层次结构或 soup：



#### 选择标签

BeautifulSoup 提供了几种从已解析的 soup 中选择标签的方法，这些方法之间存在微妙的差异，有时可能会令人困惑。在演示选择方法之前，让我们先获取诺贝尔奖页面的 soup：

```python
soup = get_Nobel_soup()
```

我们的目标表格（参见图 3-2）有两个定义类：`wikitable` 和 `sortable`（页面上有一些不可排序的表格）。我们可以使用 BeautifulSoup 的 `find` 方法来查找具有这些类的第一个表格标签。`find` 的第一个参数是标签名称，第二个参数是一个包含 class、id 和其他标识符的字典：

```python
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已经通过类成功找到了表格，但这种方法并不十分健壮。让我们看看当我们改变 CSS 类的顺序时会发生什么：

```python
In[4]: soup.find('table', {'class':'sortable wikitable'})
#### 未返回任何结果
```

因此，`find` 关心类的顺序，它使用类字符串来查找标签。如果类的指定顺序不同——这在 HTML 编辑过程中很可能发生，那么 `find` 就会失败。这种脆弱性使得 BeautifulSoup 的选择器（如 `find` 和 `find_all`）难以推荐。在进行快速开发时，我发现 lxml 的 [CSS 选择器](http://lxml.de/cssselect.html)更容易且更直观。

使用 soup 的 `select` 方法（如果你在创建 soup 时指定了 lxml 解析器，此方法可用），你可以使用 CSS 类、id 等来指定 HTML 元素。这个 CSS 选择器会被转换成 lxml 内部使用的 xpath 语法。^(6)

要获取我们的 wikitable，我们只需在 soup 中选择一个表格，使用点表示法来指定其类：

```python
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
]
```

请注意，`select` 返回一个结果数组，找到 soup 中所有匹配的标签。如果你只选择一个 HTML 元素，lxml 提供了便捷的 `select_one` 方法。让我们获取诺贝尔奖表格并查看它有哪些表头：

```python
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics..</a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis..</a></th>,
 ...
]
```

作为 `select` 的简写，你可以直接在 soup 上调用标签；因此以下两种方式是等效的：

```python
table.select('th')
table('th')
```

使用 lxml 解析器时，BeautifulSoup 提供了多种不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、通过[正则表达式](https://en.wikipedia.org/wiki/Regular_expression)搜索、使用标签名称列表等等。更多详情请参阅这个[综合列表](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#kinds-of-filters)。

除了 lxml 的 `select` 和 `select_one`，BeautifulSoup 还提供了 10 个便捷方法来搜索已解析的树。这些本质上是 `find` 和 `find_all` 的变体，指定了它们搜索树的哪个部分。例如，`find_parent` 和 `find_parents` 不是向下查找后代，而是查找被搜索标签的父标签。所有 10 个方法都可在 BeautifulSoup [官方文档](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#find-parents-and-find-parent)中找到。

现在我们知道了如何选择 Wikipedia 表格，并且掌握了 lxml 的选择方法，让我们看看如何构建一些选择模式来获取我们想要的数据。

### 构建选择模式

成功选择数据表格后，我们现在希望构建一些选择模式来抓取所需的数据。使用 HTML 资源管理器，你可以看到单个获奖者包含在 `<td>` 单元格中，并带有一个指向 Wikipedia 个人简介页面的 href `<a>` 链接（对于个人而言）。这是一个典型的目标行，带有 CSS 类，我们可以将其作为目标来获取 `<td>` 单元格中的数据。

```html
 <tr>
  <td align="center">
   1901
  </td>
  <td>
   <span class="sortkey">
    Röntgen, Wilhelm
   </span>
   <span class="vcard">
    <span class="fn">
     <a href="/wiki/Wilhelm_R%C3%B6ntgen" \
        title="Wilhelm Röntgen">
      Wilhelm Röntgen
     </a>
    </span>
   </span>
  </td>
  <td>
  ...
</tr>
```

如果我们遍历这些数据单元格，跟踪它们的行（年份）和列（类别），那么我们应该能够创建一个包含我们指定的所有数据（国籍除外）的获奖者列表。

以下 `get_column_titles` 函数从表格中抓取诺贝尔奖类别列标题，忽略第一列“年份”。通常，Wikipedia 表格中的标题单元格包含一个带有网络链接的 `'a'` 标签；所有诺贝尔奖类别都符合这个模式，指向各自的 Wikipedia 页面。如果标题不可点击，我们存储其文本和一个空的 href：

```python
def get_column_titles(table):
    """ 从表格标题中获取诺贝尔奖类别 """
    cols = []
    for th in table.select_one('tr').select('th')[1:]: 
        link = th.select_one('a')
        # 存储类别名称及其任何 Wikipedia 链接
        if link:
            cols.append({'name':link.text,\
                         'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

我们遍历表格头部，忽略第一列“年份”（`[1:]`）。这选择了图 3-3 中显示的列标题。

让我们确保 `get_column_titles` 给出了我们想要的结果：

```python
get_column_titles(table)
Out:
{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
```

![dvpj 0502

###### 图 3-3\. Wikipedia 的诺贝尔奖获奖者表格

```python
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]: 
        year = int(row.select_one('td').text) # 获取第一个 <td>
        for i, td in enumerate(row.select('td')[1:]): 
            for winner in td.select('a'):
                href = winner.attrs['href']
                if not href.startswith('#endnote'):
                    winners.append({
                        'year':year,
                        'category':cols[i]['name'],
                        'name':winner.text,
                        'link':winner.attrs['href']
                    })
    return winners
```

获取所有年份行，从第二行开始，对应于图 3-3 中的行。



查找图 3-3 中所示的`<td>`数据单元格。

遍历年份行时，我们先获取第一列的年份，然后遍历剩余列，使用`enumerate`来跟踪索引，该索引将映射到奖项类别列名。我们知道所有获奖者姓名都包含在`<a>`标签中，但偶尔会有以`#endnote`开头的额外`<a>`标签，我们需要过滤掉这些。最后，我们将年份、类别、姓名和链接字典追加到数据数组中。请注意，获奖者选择器包含一个`attrs`字典，其中包含`<a>`标签的 href 等信息。

让我们确认`get_Nobel_winners`返回的是诺贝尔奖获奖者字典列表：

```
In [0]: get_Nobel_winners(table)
```

```
{'year': 1901,
  'category': 'Physics',
  'name': 'Wilhelm Röntgen',
  'link': '/wiki/Wilhelm_R%C3%B6ntgen'},
 {'year': 1901,
  'category': 'Chemistry',
  'name': "Jacobus Henricus van 't Hoff",
  'link': '/wiki/Jacobus_Henricus_van_%27t_Hoff'},
 {'year': 1901,
  'category': 'Physiologyor Medicine',
  'name': 'Emil Adolf von Behring',
  'link': '/wiki/Emil_Adolf_von_Behring'},
 {'year': 1901,
 ...
```

现在我们有了完整的诺贝尔奖获奖者列表及其维基百科页面链接，我们可以利用这些链接来抓取个人传记中的数据。这将涉及大量的请求，而且我们确实不想重复执行多次。明智且尊重的做法^([7)是缓存我们抓取的数据，这样我们就可以尝试各种抓取实验，而无需返回维基百科。

### 缓存网页

在 Python 中快速编写一个缓存器相当容易，但通常更简单的做法是找到其他人编写的、并慷慨捐赠给开源社区的更好解决方案。`requests`有一个很好的插件叫做`requests-cache`，只需几行配置，它就能满足你所有的基本缓存需求。

首先，我们使用`pip`安装该插件：

```
$ pip install --upgrade requests-cache
```

`requests-cache`使用[猴子补丁](http://stackoverflow.com/questions/5626193/what-is-a-monkey-patch)在运行时动态替换`requests` API 的部分内容。这意味着它可以透明地工作。你只需安装它的缓存，然后像往常一样使用`requests`，所有缓存工作都会自动处理。以下是使用`requests-cache`最简单的方法：

```
import requests
import requests_cache

requests_cache.install_cache()
#### 像往常一样使用 requests...
```

`install_cache`方法有许多有用的选项，包括允许你指定缓存`backend`（`sqlite`、`memory`、`mongdb`或`redis`）或设置缓存的过期时间（`expiry_after`，以秒为单位）。因此，以下代码创建了一个名为`nobel_pages`的缓存，使用`sqlite`后端，页面在两小时（7,200 秒）后过期。

```
requests_cache.install_cache('nobel_pages',\
                         backend='sqlite', expire_after=7200)
```

`requests-cache`将满足你的大部分缓存需求，并且使用起来再简单不过了。更多详情，请参阅[官方文档](https://requests-cache.readthedocs.org/en/latest/user_guide.html)，你还可以在那里找到一个关于请求节流的小例子，这在进行批量抓取时是一项有用的技术。

### 抓取获奖者的国籍

有了缓存机制，让我们尝试获取获奖者的国籍，使用前 50 名进行实验。一个小小的`get_winner_nationality()`函数将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用图 3-4 中所示的信息框来获取`Nationality`属性。

![dvpj 0503](img/dvp_0503.png)

###### 图 3-4. 抓取获奖者的国籍

###### 注意

在抓取时，你是在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，个人的维基百科信息框并不是一个可靠的来源，但点击几个随机链接确实会给人这种印象。根据数据集的大小，最好进行一些实验性的完整性检查。你可以手动完成，但正如本章开头所提到的，这无法扩展或提高你的技能。

示例 3-2 接受我们之前抓取的一个获奖者字典，并返回一个带有`Nationality`键（如果找到）的带名称标签的字典。让我们在前 50 名获奖者上运行它，看看`Nationality`属性缺失的频率如何：

##### 示例 3-2. 从获奖者传记页面抓取其国家

```
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_winner_nationality(w):
    """ 从获奖者的维基百科页面抓取传记数据 """
    response = requests.get('http://en.wikipedia.org' \
                                + w['link'], headers=HEADERS)
    content = response.content.decode('utf-8')
    soup = BeautifulSoup(content)
    person_data = {'name': w['name']}
    attr_rows = soup.select('table.infobox tr') 
    for tr in attr_rows:                        
        try:
            attribute = tr.select_one('th').text
            if attribute == 'Nationality':
                person_data[attribute] = tr.select_one('td').text
        except AttributeError:
            pass

    return person_data
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO7-1)

我们使用 CSS 选择器查找类为`infobox`的表格的所有`<tr>`行。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO7-2)

遍历这些行，寻找 Nationality 字段。

示例 3-3 显示，在前 50 名获奖者中，有 14 名未能成功抓取其国籍。对于国际法研究所来说，国籍归属可能确实无关紧要，但西奥多·罗斯福可以说是典型的美国人。点击几个名字就能看出问题所在（见图 3-5）。缺乏标准化的传记格式意味着经常使用*Nationality*的同义词，例如玛丽·居里的*Citizenship*；有时则完全没有提及，如尼尔斯·芬森；而兰德尔·克雷默的信息框里除了照片什么都没有。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的常规简要数据来源，这让我们又回到了起点。在下一章中，我们将看到使用 Scrapy 和不同起始页面的成功方法。

##### 示例 3-3. 测试抓取的国籍

```
wdata = []
#### 测试前 50 名获奖者
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # 如果缺少 'Nationality' 则添加到列表
    if not w.get('Nationality'):
        missing_nationality.append(w)
#### 输出列表
missing_nationality

{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ...
```

![dvpj 0504

###### 图 3-5. 没有记录*国籍*的获奖者

尽管维基百科在生产环境中相对自由开放，数据是为人类消费而设计的，但你可以预期其缺乏严谨性。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。



尽管我们的第一次爬取练习为了介绍工具而略显刻意，但我希望它捕捉到了网络爬取那种略显杂乱的精神。我们为诺贝尔数据集寻找可靠国籍字段的最终失败尝试，本可以通过一些网页浏览和手动 HTML 源码检索来避免。然而，如果数据集规模显著更大且失败率稍低，那么随着你熟悉爬取模块，编程式检测会变得越来越容易，真正开始发挥作用。

这个小型爬取测试旨在介绍`BeautifulSoup`，并表明收集我们设定的数据需要多一点思考，这在爬取中很常见。在下一章中，我们将请出大杀器`Scrapy`，并利用本节所学，为我们诺贝尔奖可视化项目收集所需数据。

## 总结

在本章中，我们看到了将数据从网络提取到 Python 容器、数据库或 Pandas 数据集中的最常见方式示例。Python 的`requests`库是 HTTP 协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的 RESTful API，使用`requests`消费数据只需几行 Python 代码。对于更棘手的 API，例如那些可能具有复杂授权的 API，像`Tweepy`（用于 Twitter）这样的包装库可以省去很多麻烦。不错的包装库还可以跟踪访问速率，并在必要时限制你的请求。这是一个关键考虑因素，特别是当有可能将不友好的消费者列入黑名单时。

我们还开始了数据爬取的首次尝试，这通常是在没有 API 且数据供人类消费时的必要后备方案。在下一章中，我们将使用 Python 的`Scrapy`——一个工业级的爬取库——获取本书可视化所需的所有诺贝尔奖数据。

^(1) 这实际上是开发者的[刻意策略](http://docs.python-requests.org/en/latest/dev/philosophy/#standard-library)。

^(2) 仍可能存在一些平台依赖性问题。如果你仍有问题，这个[Stack Overflow 讨论串](http://stackoverflow.com/questions/29099404/ssl-insecureplatform-error-when-using-requests-package)是一个很好的起点。

^(3) OAuth1 访问最近已被弃用。

^(4) 免费 API 目前限制为每小时约[350 次请求](https://dev.twitter.com/rest/public/rate-limiting)。

^(5) 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知还没有现成的解决方案。

^(6) 任何使用过 JavaScript 的[jQuery](https://jquery.com/)库的人都应该熟悉这种 CSS 选择语法，它也与[D3](https://d3js.org/)使用的语法相似。

^(7) 爬取时，你使用的是别人的网络带宽，这最终会花费他们的金钱。尽量限制你的请求次数只是基本的礼貌。

# 第 4 章 使用 Scrapy 进行重型爬取

随着你的爬取目标变得更加宏大，使用`BeautifulSoup`和`requests`进行黑客式解决方案可能会很快变得非常混乱。管理爬取数据，同时请求又引发更多请求，这会变得棘手，如果你的请求是同步发出的，事情会迅速开始变慢。许多你可能未曾预料到的问题开始显现。正是在这个时候，你希望转向一个强大、健壮的库来解决所有这些问题甚至更多。这就是`Scrapy`的用武之地。

如果说`BeautifulSoup`是一把用于快速粗略爬取的便捷小刀，那么`Scrapy`就是一个可以轻松进行大规模数据爬取的 Python 库。它具备你期望的所有功能，如内置缓存（带过期时间）、通过 Python 的`Twisted`网络框架实现的异步请求、`User-Agent`随机化等等。所有这些强大功能的代价是相当陡峭的学习曲线，本章旨在通过一个简单的例子来平滑它。我认为`Scrapy`是任何数据可视化工具包的强大补充，真正开启了网络数据收集的可能性，但如果你目前不需要重型爬取技能，可以假设我们已经收集了诺贝尔奖数据并继续前往[待添加链接]。否则，让我们系好安全带，看看真正的爬取引擎能做什么。

在“爬取数据”中，我们成功爬取了一个包含所有诺贝尔奖获得者姓名、年份和类别的数据集。我们对获奖者的链接传记页面进行了试探性爬取，这表明提取国籍国家将会很困难。在本章中，我们将对诺贝尔奖数据设定更高的目标，旨在爬取如示例 4-1 所示形式的对象。

##### 示例 4-1\. 我们的目标诺贝尔 JSON 对象

```
{
  "category": "Physiology or Medicine",
  "country": "Argentina",
  "date_of_birth': "8 October 1927",
  "date_of_death': "24 March 2002",
  "gender": "male",
  "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
  "name": "C\u00e9sar Milstein",
  "place_of_birth": "Bah\u00eda Blanca ,  Argentina",
  "place_of_death": "Cambridge , England",
  "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
  "year": 1984
}
```

除了这些数据，我们还将旨在爬取获奖者的照片（如适用）和一些简要的传记数据（参见图 4-1）。我们将使用照片和正文为我们的诺贝尔奖可视化增添一点特色。

![dvpj 0601](img/dvpj_0601.png)

###### 图 4-1\. 获奖者页面的爬取目标

## 设置 Scrapy

`Scrapy`应该是 Anaconda 包之一（参见[待添加链接]），所以你应该已经拥有它。如果情况并非如此，你可以使用以下`conda`命令行安装它：

```
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

如果你不使用 Anaconda，快速的`pip`安装就能完成任务：^(1)

```
$ pip install scrapy
```

安装`Scrapy`后，你应该可以访问`scrapy`命令。与绝大多数 Python 库不同，`Scrapy`设计为在爬取项目的上下文中从命令行驱动，该项目由配置文件、爬取蜘蛛、管道等定义。让我们使用`startproject`选项为我们的诺贝尔奖爬取生成一个新项目。这将生成一个项目文件夹，因此请确保从合适的工作目录运行它：

```
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

正如`startproject`的输出所示，你需要切换到*nobel_winners*目录以开始驱动`Scrapy`。

让我们看看项目的目录树：

```
nobel_winners
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       └── __init__.py
└── scrapy.cfg
```

如图所示，项目目录有一个同名的子目录和一个配置文件*scrapy.cfg*。*nobel_winners*子目录是一个 Python 模块（包含一个*__init__.py*文件），其中包含一些骨架文件和一个*spiders*目录，该目录将包含你的爬虫。



## 确定目标

在"抓取数据"一章中，我们尝试从诺贝尔奖得主的个人资料页面抓取其国籍信息，但发现许多情况下这些信息缺失或标注不一致（参见第 3 章）。与其间接获取国家数据，不如通过一点维基百科搜索找到解决方法。有一个[页面](http://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country)按国家列出了获奖者。获奖者以带标题的有序列表形式呈现（参见图 4-2），而非表格形式，这使得我们恢复基本的姓名、类别和年份数据变得稍显困难。此外，数据组织方式也不够理想（例如，国家标题和获奖者列表并未分成有用的独立区块）。正如我们将看到的，几个结构良好的 Scrapy 查询就能轻松获取我们需要的数据。

图 4-2 展示了我们第一个爬虫的起始页面及其将要定位的关键元素。一个国家名称标题列表（A）后面跟着一个有序列表（B），其中包含该国的诺贝尔奖得主。

为了抓取列表数据，我们需要启动 Chrome 浏览器的开发工具（参见[待添加链接]），并使用 Elements 标签页及其检查器（放大镜）来检查目标元素。图 4-3 展示了我们第一个爬虫的关键 HTML 目标：包含国家名称的标题（`h2`），其后是获奖者（`li`）的有序列表（`ol`）。

![dvpj 0602](img/dvpj_0602.png)

###### 图 4-2. 抓取维基百科按国籍分类的诺贝尔奖

![dvpj 0603](img/dvpj_0603.png)

###### 图 4-3. 查找维基列表的 HTML 目标

## 使用 Xpath 定位 HTML

Scrapy 使用[xpaths](https://en.wikipedia.org/wiki/XPath)来定义其 HTML 目标。Xpath 是一种用于描述 X(HT)ML 文档部分内容的语法，虽然它可能变得相当复杂，但基础知识是直接明了的，并且通常能解决手头的任务。

你可以通过使用 Chrome 的 Elements 标签页将鼠标悬停在源代码上，然后右键单击并选择 Copy Xpath 来获取 HTML 元素的 xpath。例如，对于我们诺贝尔奖维基列表中的国家名称（图 4-3 中的`h2`），选择阿根廷（第一个国家）的 xpath 会得到以下结果：

```
//*[@id="mw-content-text"]/div[1]/h3[1]
```

我们可以使用以下 xpath 规则来解码它：

`//E`

文档中任何位置的元素`<E>`（例如，`//img`获取页面上的所有图像）

`//E[@id="foo"]`

选择 id 为`foo`的元素`<E>`

`//*[@id="foo"]`

选择任何 id 为`foo`的元素

`//E/F[1]`

元素`<E>`的第一个子元素`<F>`

`//E/*[1]`

元素`<E>`的第一个子元素

遵循这些规则可以看出，我们的阿根廷标题`//*[@id="mw-content-text"]/div[1]/h3[1]`是 id 为`mw-content-text`的 DOM 元素的第一个`div`的第一个标题（`h2`）子元素。这等同于以下 HTML：

```
<div id="mw-content-text">
  <div>
    <h2>
        ...
    </h2>
  </div>
    ...
</div>
```

请注意，与 Python 不同，xpath 不使用从零开始的索引，而是将第一个成员视为*1*。

### 使用 Scrapy Shell 测试 Xpath

正确设置你的 xpath 定位对于良好的抓取至关重要，并且可能涉及一定程度的迭代。Scrapy 通过提供一个命令行 shell 使这个过程变得容易得多，该 shell 接受一个 URL 并创建一个响应上下文，你可以在其中尝试你的 xpath，如下所示：

```
$ scrapy shell
  https://en.wikipedia.org/wiki/
  List_of_Nobel_laureates_by_country

2021-12-09 14:31:06 [scrapy.utils.log] INFO: Scrapy 2.5.1 started
(bot: nobel_winners)
...

2021-12-09 14:31:07 [scrapy.core.engine] INFO: Spider opened
2021-12-09 14:31:07 [scrapy.core.engine] DEBUG: Crawled (200)
<GET https://en.wikip...List_of_Nobel_laureates_by_country>
(referer: None)
[s] Available Scrapy objects:

[s]   crawler  <scrapy.crawler.Crawler object at 0x3a8f510>
[s]   item {}
[s]   request    <GET https://...Nobel_laureates_by_country>
[s]   response   <200 https://...Nobel_laureates_by_country>
[s]   settings   <scrapy.settings.Settings object at 0x34a98d0>
[s]   spider     <DefaultSpider 'default' at 0x3f59190>

[s] Useful shortcuts:
[s]   shelp()   Shell help (print this help)
[s]   fetch(url[, redirect=True]) Fetch URL and update local objects
(by default, redirects are followed)
[s]   fetch(req)                  Fetch a scrapy.Request and update
[s]   view(response)    View response in a browser

In [1]:
```

现在我们有了一个基于 IPython 的 shell，具有代码补全和语法高亮功能，可以在其中尝试我们的 xpath 定位。让我们获取 wiki 页面上的所有`<h2>`标题：

```
In [1]: h3s = response.xpath('//h3')
```

生成的`h3s`是一个[SelectorList](http://doc.scrapy.org/en/latest/topics/selectors.html#scrapy.selector.SelectorList)，一个专门的 Python `list`对象。让我们看看我们有多少个标题：

```
In [2]: len(h3s)
Out[2]: 91
```

我们可以通过在 Scrapy shell 中获取第一个[Selector](http://doc.scrapy.org/en/latest/topics/selectors.html#topics-selectors-ref)对象，并在附加一个点后按 Tab 键来查询其方法和属性：

```
In [3] h3 = h3s[0]
In [4] h3.
attrib             get                re                 remove             ...
css                getall             re_first           remove_namespaces  ...
extract            namespaces         register_namespace response           ...
```

你经常会使用`extract`方法来获取 xpath 选择器的原始结果：

```
In [5]: h3.extract()
Out[6]:
u'<h3>
  <span class="mw-headline" id="Argentina">Argentina</span>
  <span class="mw-editsection">
  <span class="mw-editsection-bracket">
  ...
  </h3>'
```

这表明我们的国家标题从第一个`<h3>`开始，并包含一个 class 为`mw-headline`的`span`。我们可以使用`mw-headline`类的存在作为国家标题的过滤器，并将其内容作为国家标签。让我们尝试一个 xpath，使用选择器的`text`方法从`mw-headline` span 中提取文本。请注意，我们使用`<h3>`选择器的`xpath`方法，这使得 xpath 查询相对于该元素。

```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath(\
                         'span[@class="mw-headline"]/text()')\
.extract()
In [9]: country
Out[9]: ['Argentina']
```

`extract`方法返回一个可能匹配项的列表，在我们的例子中是单个`'Argentina'`字符串。通过遍历`h3s`列表，我们现在可以获取国家名称。

假设我们有一个国家的`<h3>`标题，我们现在需要获取其后的诺贝尔奖得主`<ol>`有序列表（图 4-2 B）。方便的是，xpath 的`following-sibling`选择器可以做到这一点。让我们获取阿根廷标题后的第一个有序列表：

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li>
<a href="/wiki/C%C3%A9sar_Milst'>]
```

查看`ol_arg`的截断数据表明我们已经选择了一个有序列表。请注意，即使只有一个`Selector`，`xpath`仍然返回一个`SelectorList`。为方便起见，你通常可以直接选择第一个成员：

```
In [11]: ol_arg = h2_arg.xpath('following-sibling::ol[1]')[0]
```

现在我们已经得到了有序列表，让我们获取其成员`<li>`元素的列表：

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

让我们使用`extract`检查其中一个列表元素。作为第一个测试，我们希望抓取获奖者的姓名并捕获列表元素的文本。

```
In [14]: li = lis_arg[0] # select the first list element
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
         title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
         Physiology or Medicine, 1984</li>'
```



提取列表元素会显示出一个标准模式：一个指向获奖者维基百科页面的超链接名称，后跟一个以逗号分隔的获奖类别和年份。获取获奖者姓名的一个可靠方法是直接选择列表元素的第一个 `<a>` 标签的文本：

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

例如，获取列表元素中的所有文本，同时剥离各种 HTML `<a>`、`<span>` 和其他标签，这通常很有用。`descendent-or-self` 为我们提供了一种便捷的方法来实现这一点，它会生成一个包含所有后代文本的列表：

```
In [18]: list_text = li.xpath('descendant-or-self::text()')\
.extract()
In [19]: list_text
Out[19]: ['César Milstein', '*, Physiology or Medicine, 1984']
```

我们可以通过将列表元素连接起来获取完整文本：

```
In [20]: ' '.join(list_text)
Out[20]: 'César Milstein *, Physiology or Medicine, 1984'
```

请注意，`list_text` 的第一个项目就是获奖者的姓名，这为我们提供了另一种访问方式，例如，当它缺少超链接时。

既然我们已经确定了用于抓取目标（诺贝尔奖获得者的姓名和链接文本）的 xpath，让我们将它们整合到我们的第一个 Scrapy 爬虫中。

### 使用相对 Xpath 进行选择

如上所示，Scrapy 的 `xpath` 选择返回选择器列表，这些选择器又拥有自己的 `xpath` 方法。使用 `xpath` 方法时，明确相对选择和绝对选择非常重要。让我们以诺贝尔奖页面的目录为例来阐明这种区别。

目录具有以下结构：

```
<div id='toc'... >
  ...
   <ul ... >
     <li ... >
       <a href='Argentina'> ... </a>
     </li>
     ...
   </ul>
  ...
</div>
```

我们可以使用对响应的标准 `xpath` 查询来选择诺贝尔奖维基页面的目录，并获取 id 为 `toc` 的 `div`。

```
In [21]: toc = response.xpath('//div[@id="toc"]')[0]
```

如果我们想获取所有国家的 `<li>` 列表标签，可以对选定的 `toc` div 使用相对 `xpath`。查看 图 4-3 中的 HTML 可以看到，国家的无序列表 `ul` 是目录顶级列表中第二个列表项的第一个列表成员。可以通过以下等效的 xpath 选择此列表，两者都相对选择当前 `toc` 选择的子元素：

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 79 # 目录中国家的数量
```

一个常见的错误是在当前选择上使用非相对的 `xpath` 选择器，这会从整个文档中进行选择，在这种情况下会获取所有无序（`<ul>`）的 `<li>` 标签：

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
OUt[26]: 251
```

在论坛上经常出现因混淆相对和非相对查询而导致的错误，因此最好非常清楚这种区别，并注意那些点号。

> **提示**
>
> 为你的目标元素获取正确的 xpath 表达式可能有点棘手，那些困难的边缘情况可能需要复杂的嵌套子句。使用一份编写良好的速查表在这里会很有帮助，幸运的是有很多很好的 xpath 速查表。一个非常好的选择可以在[这里](https://devhints.io/xpath)找到。

## 第一个 Scrapy 爬虫

掌握了一点 xpath 知识后，让我们来制作我们的第一个爬虫，旨在获取获奖者的国家和链接文本（图 4-2 A 和 B）。

Scrapy 将其爬虫称为 *spiders*（爬虫），每个爬虫都是一个 Python 模块，放置在项目的 *spiders* 目录中。我们将我们的第一个爬虫命名为 *nwinner_list_spider.py*：

```
.
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       |── __init__.py
│       └── nwinners_list_spider.py <---
└── scrapy.cfg
```

爬虫是 `scrapy.Spider` 类的子类，任何放置在 *spiders* 目录中的爬虫都会被 Scrapy 自动检测到，并可以通过名称被 `scrapy` 命令访问。

示例 4-2 中展示的基本 Scrapy 爬虫遵循了你将在大多数爬虫中使用的模式。首先，你创建一个 Scrapy `item` 的子类，为你的抓取数据定义字段（示例 4-2 中的 A 部分）。然后，通过继承 `scrapy.Spider` 创建一个命名的爬虫（示例 4-2 中的 B 部分）。你将在从命令行调用 `scrapy` 时使用爬虫的名称。每个爬虫都有一个 `parse` 方法，该方法处理对 `start_url` 类属性中包含的起始 URL 列表的 HTTP 请求。在我们的例子中，起始 URL 是按国家划分的诺贝尔奖得主的维基百科页面。

##### 示例 4-2. 第一个 Scrapy 爬虫

```
#### nwinners_list_spider.py

import scrapy
import re
#### A. 定义要抓取的数据
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

#### B 创建一个命名的爬虫
class NWinnerSpider(scrapy.Spider):
    """ 抓取诺贝尔奖得主的国家和链接文本。 """

    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C 一个处理 HTTP 响应的 parse 方法
    def parse(self, response):

         h3s = response.xpath('//h3') 

         for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract() 
            if country:
                winners = h2.xpath('following-sibling::ol[1]') 
                for w in winners.xpath('li'):
                    text = w.xpath('descendant-or-self::text()')\
                    .extract()
                    yield NWinnerItem(
                        country=country[0], name=text[0],
                        link_text = ' '.join(text)
                        )
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO1-1)

获取页面上所有的 `<h3>` 标题，其中大部分将是我们目标国家的标题。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO1-2)

在可能的情况下，获取 `<h3>` 元素的子元素 `<span>`（类为 `mw-headline`）的文本。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO1-3)

获取国家获奖者列表。

示例 4-2 中的 `parse` 方法接收来自对维基百科诺贝尔奖页面的 HTTP 请求的响应，并生成 Scrapy items，这些 items 随后被转换为 JSON 对象并追加到输出文件（一个 JSON 对象数组）中。

让我们运行我们的第一个爬虫，以确保我们正确地解析和抓取了诺贝尔奖数据。首先导航到抓取项目的 *nobel_winners* 根目录（包含 *scrapy.cfg* 文件）。让我们看看有哪些可用的抓取爬虫：

```
$ scrapy list
nwinners_list
```

正如预期的那样，我们在 *spiders* 目录中有一个 `nwinners_list` 爬虫。要开始抓取，我们使用 `crawl` 命令，并将输出定向到 *nwinners.json* 文件。默认情况下，我们会得到很多伴随爬取的 Python 日志信息：

```
$ scrapy crawl nwinners_list -o nobel_winners.json
2021- ... [scrapy] INFO: Scrapy started (bot: nobel_winners)
...
2021- ... [nwinners_list] INFO: Closing spider (finished)
2021- ... [nwinners_list] INFO: Dumping Scrapy stats:
        {'downloader/request_bytes': 1147,
         'downloader/request_count': 4,
         'downloader/request_method_count/GET': 4,
         'downloader/response_bytes': 66459,
         ...
         'item_scraped_count': 1169, 
2021- ...  [scrapy.core.engine] INFO: Spider closed (finished)
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO2-1)

我们从页面上抓取了 1,169 位诺贝尔奖得主。



scrapy `crawl` 命令的输出显示成功抓取了 1,169 个项目。让我们查看 JSON 输出文件，确保一切按计划进行：

```
$ head nobel_winners.json
{"country": "Argentina",
  "link_text": "C\u00e9sar Milstein , Physiology or Medicine,"\
  " 1984",
  "name": "C\u00e9sar Milstein"},
 {"country": "Argentina",
  "link_text": "Adolfo P\u00e9rez Esquivel , Peace, 1980",
  "name": "Adolfo P\u00e9rez Esquivel"},
  ...
```

如你所见，我们得到了一个 JSON 对象数组，其中四个关键字段都存在且正确。

既然我们已经有了一个能成功抓取页面上所有诺贝尔奖得主列表数据的爬虫，现在让我们开始优化它，以获取我们为诺贝尔奖可视化项目所瞄准的所有数据（参见[示例 4-1 和图 4-1）。

首先，让我们将计划抓取的所有数据作为字段添加到我们的 `scrapy.Item` 中：

```
...
class NWinnerItem(scrapy.Item):
    name = scrapy.Field()
    link = scrapy.Field()
    year = scrapy.Field()
    category = scrapy.Field()
    country = scrapy.Field()
    gender = scrapy.Field()
    born_in = scrapy.Field()
    date_of_birth = scrapy.Field()
    date_of_death = scrapy.Field()
    place_of_birth = scrapy.Field()
    place_of_death = scrapy.Field()
    text = scrapy.Field()
...
```

同时，简化代码并使用一个专用函数 `process_winner_li` 来处理获奖者的链接文本也是合理的。我们将向它传递一个链接选择器和国家名称，并返回一个包含抓取数据的字典：

```
...

def parse(self, response):

    h3s = response.xpath('//h3')

    for h3 in h3s:
        country = h3.xpath('span[@class="mw-headline"]/text()')\
        .extract()
        if country:
            winners = h3.xpath('following-sibling::ol[1]')
            for w in winners.xpath('li'):
                wdata = process_winner_li(w, country[0])
                ...
```

`process_winner_li` 方法如示例 4-3 所示。一个 `wdata` 字典被填充了从获奖者的 `li` 标签中提取的信息，使用了几个正则表达式来查找获奖年份和类别。

##### 示例 4-3. 处理获奖者的列表项

```
#### ...
import re
BASE_URL = 'http://en.wikipedia.org'
#### ...

def process_winner_li(w, country=None):
    """
    处理获奖者的 <li> 标签，根据情况添加出生国或国籍。
    """
    wdata = {}
    # 从 <a> 标签获取 href 链接地址
    wdata['link'] = BASE_URL + w.xpath('a/@href').extract()[0] 

    text = ' '.join(w.xpath('descendant-or-self::text()')\
         .extract())
    # 获取以逗号分隔的名称并去除尾部空格
    wdata['name'] = text.split(',')[0].strip()

    year = re.findall('\d{4}', text) 
    if year:
        wdata['year'] = int(year[0])
    else:
        wdata['year'] = 0
        print('Oops, no year in ', text)

    category = re.findall(
            'Physics|Chemistry|Physiology or Medicine|Literature|'\
            'Peace|Economics',
                text) 
    if category:
        wdata['category'] = category[0]
    else:
        wdata['category'] = ''
        print('Oops, no category in ', text)

    if country:
         if text.find('*') != -1: 
             wdata['country'] = ''
             wdata['born_in'] = country
         else:
             wdata['country'] = country
             wdata['born_in'] = ''

    # 存储链接文本字符串的副本，以备手动修正
    wdata['text'] = text
    return wdata
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO3-1)

要从列表项的 `<a>` 标签（`<li><a href="/wiki…">[获奖者姓名]</a>…`）中获取 `href` 属性，我们使用 xpath 属性引用符 `@`。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO3-2)

这里，我们使用 `re`（Python 的内置正则表达式库）来查找列表项文本中的四位数年份字符串。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO3-3)

再次使用正则表达式库来查找文本中的诺贝尔奖类别。

![4](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO3-4)

获奖者姓名后的星号用于表示该国家是获奖者获奖时的出生国——而非国籍（例如，澳大利亚列表中的 `"William Lawrence Bragg*, Physics, 1915"`）。

示例 4-3 返回了维基百科“诺贝尔奖按国家划分”主页上所有可用的获奖者数据——即姓名、年份、类别、国家（获奖时的出生国或国籍国）以及指向获奖者个人页面的链接。我们将需要使用这最后一条信息来获取那些传记页面，并利用它们来抓取我们剩余的目标数据（参见示例 4-1 和图 4-1）。

#### 抓取个人传记页面

维基百科“诺贝尔奖按国家划分”主页为我们提供了大量目标数据，但获奖者的出生日期、死亡日期（如适用）以及性别仍有待抓取。希望这些信息（无论是隐含的还是明确的）能在他们的传记页面上找到（针对非组织获奖者）。现在是启动 Chrome 的“元素”选项卡并查看这些页面的好时机，以规划如何提取所需数据。

我们在上一章（第 3 章）中看到，个人页面上可见的信息框并非可靠的信息来源，并且常常完全缺失。直到最近，^(3) 一个隐藏的 `persondata` 表格（参见图 4-4）可以相当可靠地获取诸如出生地、死亡日期之类的信息。不幸的是，这个便捷的资源已被弃用。^(4) 好消息是，这是改进传记信息分类努力的一部分，通过在 [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)（维基百科结构化数据的中央存储库）中为其提供专用空间来实现。

![dvpj 0604](img/dvpj_0604.png)

###### 图 4-4. 诺贝尔奖得主隐藏的 persondata 表格

使用 Chrome 的“元素”选项卡检查维基百科的传记页面，会显示一个指向相关 Wikidata 条目的链接（参见图 4-5），该链接将你带到 [*https://www.wikidata.org*](https://www.wikidata.org) 上保存的传记数据。通过跟踪此链接，我们可以抓取在那里找到的任何内容，我们希望这将是我们目标数据的大部分——重要日期和地点（参见示例 4-1）。

![dvpj 0605](img/dvpj_0605.png)

###### 图 4-5. 指向获奖者 Wikidata 的超链接

跟踪到 Wikidata 的链接会显示一个包含我们正在寻找的数据字段的页面，例如我们获奖者的出生日期。如图 4-6 所示，属性嵌套在计算机生成的 HTML 中，并带有相关代码，我们可以将其用作抓取标识符（例如，出生日期的代码是 `P569`）。

![dvpj 0606](img/dvpj_0606.png)

###### 图 4-6. Wikidata 上的传记属性

如图 4-7 所示，我们实际想要的数据（在这种情况下是一个日期字符串）包含在 HTML 的进一步嵌套分支中，位于其各自的属性标签内。通过选择 `div` 并右键单击，我们可以存储该元素的 xpath，并用它来告诉 Scrapy 如何获取其包含的数据。

![dvpj 0607](img/dvpj_0607.png)

###### 图 4-7. 获取 Wikidata 属性的 xpath

现在我们已经拥有了查找抓取目标所需的 xpath，让我们将所有内容整合起来，看看 Scrapy 如何链接请求，从而实现复杂的多页面抓取操作。



## 链接请求与数据生成

在本节中，我们将探讨如何链接 Scrapy 请求，以便在爬取数据的同时跟踪超链接。首先，让我们启用 Scrapy 的页面缓存功能。在测试 XPath 目标时，我们希望限制对维基百科的调用次数，并且存储已获取的页面也是一种良好的做法。与某些数据集不同，我们的诺贝尔奖得主信息每年仅更新一次。^(5)

### 页面缓存

正如您所料，Scrapy 拥有一个[复杂的缓存系统](http://bit.ly/1UAqGVp)，可让您对页面缓存进行精细控制（例如，允许您在数据库或文件系统存储后端之间进行选择，设置页面过期时间等）。它作为[中间件](http://bit.ly/261CIhH)在我们项目的 `settings.py` 模块中启用。虽然有多种选项可供选择，但对于我们的诺贝尔奖爬虫项目，只需将 `HTTPCACHE_ENABLED` 设置为 `True` 即可：

```python
#### -*- coding: utf-8 -*-

#### Scrapy settings for nobel_winners project
#
#### This file contains only the most important settings by
#### default. All the other settings are documented here:
#
#### http://doc.scrapy.org/en/latest/topics/settings.html
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

#### Crawl responsibly by identifying yourself
#### (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

您可以在 [Scrapy 的文档](http://bit.ly/1PypUlU)中查看 Scrapy 中间件的完整功能范围。

启用缓存后，让我们看看如何链接 Scrapy 请求。

### 生成请求

我们现有爬虫的 `parse` 方法会遍历诺贝尔奖得主，使用 `process_winner_li` 方法来爬取国家、姓名、年份、类别和传记超链接字段。现在，我们希望利用传记超链接生成一个 Scrapy 请求，该请求将获取传记页面并将其发送给一个自定义方法进行爬取。

Scrapy 实现了一种符合 Python 风格的链接请求模式，使用 Python 的 `yield` 语句创建一个生成器，^(6) 使 Scrapy 能够轻松处理我们发出的任何额外页面请求。示例 4-4 展示了该模式的实际应用。

#### 示例 4-4. 使用 Scrapy 生成请求

```python
class NWinnerSpider(scrapy.Spider):
    name = 'nwinners_full'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_laureates" \
        "_by_country"
    ]

    def parse(self, response):

        h3s = response.xpath('//h3')
        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]/text()')
                      .extract()
            if country:
                winners = h2.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = process_winner_li(w, country[0])
                    request = scrapy.Request( 
                        wdata['link'],
                        callback=self.parse_bio, 
                        dont_filter=True)
                    request.meta['item'] = NWinnerItem(**wdata) 
                    yield request 

    def parse_bio(self, response):
        item = response.meta['item'] 
        ...
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO4-1)

向获奖者的传记页面发出请求，使用从 `process_winner_li` 爬取的链接（`wdata['link']`）。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO4-2)

设置用于处理响应的回调函数。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO4-3)

创建一个 Scrapy `Item` 来保存我们的诺贝尔奖数据，并使用刚刚从 `process_winner_li` 爬取的数据对其进行初始化。此 `Item` 数据被附加到请求的元数据中，以便任何响应都能访问它。

![4](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO4-4)

通过生成请求，我们将 `parse` 方法变成了一个可消费请求的生成器。

![5](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO4-5)

此方法处理来自我们传记链接请求的回调。为了将爬取的数据添加到我们的 Scrapy `Item` 中，我们首先从 `response` 元数据中检索它。

我们在“爬取个人传记页面”中对维基百科页面的调查表明，我们需要从获奖者的传记页面中定位其 Wikidata 链接，并使用它来生成一个请求。然后，我们将从响应中爬取日期、地点和性别数据。

示例 4-5 展示了 `parse_bio` 和 `parse_wikidata`，这两个用于爬取获奖者传记数据的方法。`parse_bio` 使用爬取到的 Wikidata 链接来请求 Wikidata 页面，并像 `parse` 方法中那样生成 `request`。在请求链的末端，`parse_wikidata` 检索 item 并填充从 Wikidata 获取的所有可用字段，最终将 item 生成给 Scrapy。

#### 示例 4-5. 解析获奖者的传记数据

```python
#### ...

    def parse_bio(self, response):

        item = response.meta['item']
        href = response.xpath("//li[@id='t-wikibase']/a/@href") 
               .extract()
        if href:
            url = href[0] 
            wiki_code = url.split('/')[-1]
            request = scrapy.Request(href[0],\
                          callback=self.parse_wikidata,\ 
                          dont_filter=True)
            request.meta['item'] = item
            yield request

    def parse_wikidata(self, response):

        item = response.meta['item']
        property_codes = [ 
            {'name':'date_of_birth', 'code':'P569'},
            {'name':'date_of_death', 'code':'P570'},
            {'name':'place_of_birth', 'code':'P19', 'link':True},
            {'name':'place_of_death', 'code':'P20', 'link':True},
            {'name':'gender', 'code':'P21', 'link':True}
          ]

        for prop in property_codes:

            link_html = ''
            if prop.get('link'):
                link_html = '/a'
            # select the div with a property-code id
            code_block = response.xpath('//*[@id="%s"]'%(prop['code']))
            # continue if the code_block exists
            if code_block:
            # We can use the css selector, which has superior class
            # selection
                values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property\
            # (e.g. '10 August 1879')
                value = values[0]
                prop_sel = value.xpath('.%s/text()'%link_html)
                if prop_sel:
                    item[prop['name']] = prop_sel[0].extract()

        yield item 
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO5-1)

提取在图 4-5 中识别的 Wikidata 链接。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO5-2)

从 URL 中提取 `wiki_code`，例如 `http://wikidata.org/wiki/Q155525` → `Q155525`。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO5-3)

使用 Wikidata 链接生成一个请求，并将我们爬虫的 `parse_wikidata` 作为回调来处理响应。

![4](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO5-4)

这些是我们之前找到的属性代码（参见图 4-6），其名称对应于我们 Scrapy item `NWinnerItem` 中的字段。那些 `link` 属性为 `True` 的字段包含在 `<a>` 标签中。

![5](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO5-5)

最后，我们生成 item，此时它应该已经包含了从维基百科获取的所有目标数据。



在我们的请求链就绪后，让我们检查一下爬虫是否正在抓取所需的数据：

```
$ scrapy crawl nwinners_full
2021-... [scrapy] ... started (bot: nobel_winners)
...
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q155525>
  {'born_in': '',
   'category': u'Physiology or Medicine',
   'date_of_birth': u'8 October 1927',
   'date_of_death': u'24 March 2002',
   'gender': u'male',
   'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
   'name': u'C\xe9sar Milstein',
   'country': u'Argentina',
   'place_of_birth': u'Bah\xeda Blanca',
   'place_of_death': u'Cambridge',
   'text': u'C\xe9sar Milstein , Physiology or Medicine, 1984',
   'year': 1984}
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q193672>
 {'born_in': '',
  'category': u'Peace',
  'date_of_birth': u'1 November 1878',
  'date_of_death': u'5 May 1959',
  'gender': u'male',
  'link': u'http://en.wikipedia.org/wiki/Carlos_Saavedra_Lamas',
  ...
```

情况看起来不错。除了`born_in`字段（它依赖于维基百科诺贝尔奖得主主列表中某个名称是否带有星号）之外，我们正在获取所有目标数据。这个数据集现在已准备好在下一章中由 Pandas 进行清洗。

既然我们已经抓取了诺贝尔奖得主的基本传记数据，现在让我们去抓取剩余的目标：一些传记正文文本，以及这位伟大人物（如果可用）的照片。

#### Scrapy 管道

为了给我们的诺贝尔奖可视化增添一点个性，最好能有一些传记文本和获奖者的照片。维基百科的传记页面通常提供这些内容，所以让我们开始抓取它们。

到目前为止，我们抓取的数据都是文本字符串。为了抓取各种格式的图片，我们需要使用 Scrapy 的*管道*。[管道](http://doc.scrapy.org/en/latest/topics/item-pipeline.html)提供了一种对已抓取项目进行后处理的方式，你可以定义任意数量的管道。你可以编写自己的管道，也可以利用 Scrapy 已经提供的管道，比如我们将要使用的`ImagesPipeline`。

最简单的管道形式只需要定义一个`process_item`方法。该方法接收已抓取的项目和爬虫对象。让我们编写一个小管道，使用我们现有的`nwinners_full`爬虫来传递项目，并拒绝没有性别的诺贝尔奖得主（这样我们就可以省略颁发给组织而非个人的奖项）。首先，我们在项目的`pipelines.py`模块中添加一个`DropNonPersons`管道：

```
#### nobel_winners/nobel_winners/pipelines.py

#### Define your item pipelines here
#
#### Don't forget to add your pipeline to the ITEM_PIPELINES setting
#### See: http://doc.scrapy.org/en/latest/topics/item-pipeline.html

from scrapy.exceptions import DropItem

class DropNonPersons(object):
    """ Remove non-person winners """

    def process_item(self, item, spider):
        if not item['gender']:               
            raise DropItem("No gender for %s"%item['name'])
        return item 
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO6-1)

如果我们的抓取项目在 Wikidata 中未能找到性别属性，它很可能是一个组织，比如红十字会。我们的可视化专注于个人获奖者，因此这里我们使用`DropItem`将该项目从输出流中移除。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO6-2)

我们需要将项目返回给后续管道或由 Scrapy 保存。

如`pipelines.py`文件头所述，为了将此管道添加到我们项目的爬虫中，我们需要在`settings.py`模块中注册它，将其添加到一个管道字典中并设置为激活状态（`1`）：

```
#### nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons':300}
```

现在我们已经掌握了管道的基本工作流程，让我们为项目添加一个有用的管道。

### 使用管道抓取文本和图像

我们现在想要抓取获奖者的传记和照片（参见图 4-1），如果可用的话。我们可以使用与上一个爬虫相同的方法来抓取传记文本，但照片最好通过图像管道来处理。

我们可以轻松编写自己的管道来获取抓取的图像 URL，从维基百科请求它并保存到磁盘，但要正确地做到这一点需要一些技巧。例如，我们希望避免重新下载最近已下载或在此期间未更改的图像。能够灵活指定图像存储位置是一个有用的功能。最好还能选择将图像转换为通用格式（例如 JPG 或 PNG）或生成缩略图。幸运的是，Scrapy 提供了一个`ImagesPipeline`对象，具备所有这些功能甚至更多。这是其[媒体管道](http://doc.scrapy.org/en/latest/topics/media-pipeline.html)之一，还包括一个用于处理通用文件的`FilesPipeline`。

我们可以将图像和传记文本的抓取添加到现有的`nwinners_full`爬虫中，但这开始变得有点庞大，并且将这些特征数据与更正式的类别分开是有意义的。因此，我们将创建一个名为`nwinners_minibio`的新爬虫，它将重用上一个爬虫`parse`方法的部分内容，以便遍历诺贝尔奖得主。

像往常一样，创建 Scrapy 爬虫时，我们的首要任务是获取抓取目标的 xpath——在这种情况下，如果可用，就是获奖者传记文本的第一部分和他们的照片。为此，我们启动 Chrome Elements 并浏览传记页面的 HTML 源代码，寻找图 4-8 中所示的目标。

![dvpj 0608](img/dvpj_0608.png)

###### 图 4-8\. 我们传记抓取的目标元素：传记的第一部分（A），由一个停止点（B）标记，以及获奖者的照片（C）

```
<div id="mw-content-text">
  <div class="mw-parser-output">
    ...
    <table class="infobox biography vcard">...</table>
    /* target paragraphs: */
    <p>...</p>
    <p>...</p>
    <p>...</p>
    <div id="toc">...</div>
  ...
  </div>
</div>
```

使用 Chrome Elements 进行调查（参见???）显示，传记文本（图 4-8 A）包含在 class 为`mw-parser-output`的`div`的子段落中，该`div`是 id 为`mw-content-text`的`div`的子元素。这些段落夹在 class 为`infobox`的`table`和 id 为`toc`的目录`div`之间。我们可以使用 xpath 的`following-sibling`和`preceding-sibling`操作符来构建一个选择器，以捕获目标段落：

```
 ps = response.xpath(\
    '//*[@id="mw-content-text"]/div/table/following-sibling::p'\ 
    '[not(preceding-sibling::div[@id="toc"])]').extract() 
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO7-1)

所有在 id 为*`mw-content-text`*的 div 的子 div 中第一个表格之后的段落……

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO7-2)

排除（not）所有前面有 id 为`toc`的兄弟`div`的段落。

使用 scrapy shell 测试表明，它能一致地捕获诺贝尔奖得主的简短传记。

进一步探索获奖者页面显示，他们的照片（图 4-8 C）包含在 class 为`infobox`的表格中，并且是该表格中唯一的图像标签（`<img>`）：

```
<table class="infobox biography vcard">
  ...
        <img alt="Francis Crick crop.jpg" src="//upload..." />
  ...
</table>
```



XPath 表达式 `'//table[contains(@class,"infobox")]//img/@src` 将获取图片的源地址。

与我们的第一个爬虫一样，我们首先需要声明一个 Scrapy `Item` 来保存抓取的数据。我们将抓取获奖者的简介链接和姓名，这些可以作为图片和文本的标识符。我们还需要一个地方来存储 `image_urls`（虽然我们只抓取一张简介图片，但我会介绍多图片的用例）、生成的图片引用（文件路径）以及一个 `bio_image` 字段来存储我们感兴趣的特定图片：

```python
import scrapy
import re

BASE_URL = 'http://en.wikipedia.org'

class NWinnerItemBio(scrapy.Item):
    link = scrapy.Field()
    name = scrapy.Field()
    mini_bio = scrapy.Field()
    image_urls = scrapy.Field()
    bio_image = scrapy.Field()
    images = scrapy.Field()
...
```

现在我们重用对诺贝尔奖得主的抓取循环（详见 示例 4-4），这次生成一个对我们新的 `get_mini_bio` 方法的请求，该方法将抓取图片 URL 和简介文本：

```python
class NWinnerSpiderBio(scrapy.Spider):

    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_" \
        "laureates_by_country"
    ]

    def parse(self, response):

        filename = response.url.split('/')[-1]
        h3s = response.xpath('//h3')

        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract()
            if country:
                winners = h3.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = {}
                    wdata['link'] = BASE_URL + \
                    w.xpath('a/@href').extract()[0]
                    # 使用 get_mini_bio 方法处理获奖者的简介页面
                    request = scrapy.Request(wdata['link'],
                                  callback=self.get_mini_bio)
                    request.meta['item'] = NWinnerItemBio(**wdata)
                    yield request
```

我们的 `get_mini_bio` 方法会将所有可用的照片 URL 添加到 `image_urls` 列表中，并将简介中直到 `<p></p>` 停止点的所有段落添加到项目的 `mini_bio` 字段中：

```python
...
    def get_mini_bio(self, response):
        """ 获取获奖者的简介文本和照片 """

        BASE_URL_ESCAPED = 'http:\/\/en.wikipedia.org'
        item = response.meta['item']
        item['image_urls'] = []
        img_src = response.xpath(\
            '//table[contains(@class,"infobox")]//img/@src') 
        if img_src:
            item['image_urls'] = ['http:' +\
             img_src[0].extract()]

        ps = response.xpath(
            '//*[@id="mw-content-text"]/div/table/following-sibling::p[not(preceding-sibling::div[@id="toc"])]').extract() 
        # 将简介段落连接成一个 mini_bio 字符串
        mini_bio = ''
        for p in ps:
            mini_bio += p
        # 修正维基链接
        mini_bio = mini_bio.replace('href="/wiki', 'href="'
                       + BASE_URL + '/wiki"') 
        mini_bio = mini_bio.replace('href="#',\
         'href="' + item['link'] + '#"')
        item['mini_bio'] = mini_bio
        yield item
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO8-1)

定位 `infobox` 类表格中的第一张（也是唯一一张）图片，并获取其源（`src`）属性（例如，`<img src=`*`//upload.wikimedia.org/…/Max_Perutz.jpg`*`…`）。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO8-2)

以兄弟节点夹心的方式抓取我们的简介段落。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO8-3)

将维基百科的内部 href（例如，*/wiki/…*）替换为我们的可视化所需的完整地址。

定义好我们的简介抓取爬虫后，我们需要创建其配套的管道，该管道将把抓取到的图片 URL 转换为保存的图片。我们将使用 Scrapy 的 [图片管道](http://bit.ly/1sK2cys) 来完成这项工作。

示例 4-6 中展示的 `ImagesPipeline` 有两个主要方法：`get_media_requests`，用于生成图片 URL 的请求；以及 `item_completed`，在请求被消费后调用。

##### 示例 4-6\. 使用图片管道抓取图片

```python
import scrapy
from itemadapter import ItemAdapter
from scrapy.pipelines.images import ImagesPipeline
from scrapy.exceptions import DropItem

class NobelImagesPipeline(ImagesPipeline):

    def get_media_requests(self, item, info): 

        for image_url in item['image_urls']:
            yield scrapy.Request(image_url)

    def item_completed(self, results, item, info): 

        image_paths = [x['path'] for ok, x in results if ok] 

        if not image_paths:
            raise DropItem("Item contains no images")
        adapter = ItemAdapter(item) 
        adapter['bio_image'] = image_paths[0]

        return item
```

![1](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO9-1)

这会获取我们的 *nwinners_minibio* 爬虫抓取到的任何图片 URL，并为其内容生成一个 HTTP 请求。

![2](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO9-2)

在图片 URL 请求发出后，结果会传递给 `item_completed` 方法。

![3](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO9-3)

这个 Python 列表推导式会过滤结果元组列表（形式为 `[(True, Image), (False, Image) …]`），筛选出成功的那些，并将其相对于 `settings.py` 中 `IMAGES_STORE` 变量指定目录的文件路径存储起来。

![4](img/#ch04.xhtml_co_heavyweight_scraping_with_scrapy_CO9-4)

我们使用 Scrapy 的 [item adapter](https://doc.scrapy.org/en/latest/topics/items.html?highlight=adapter#supporting-all-item-types)，它为处理支持的 item 类型提供了一个通用接口。

现在我们已经定义了爬虫和管道，我们只需要将管道添加到我们的 `settings.py` 模块中，并将 `IMAGES_STORE` 变量设置为我们想要保存图片的目录：

```python
#### nobel_winners/nobel_winners/settings.py

...
ITEM_PIPELINES = {'nobel_winners.pipelines'\
                  '.NobelImagesPipeline':300}
IMAGES_STORE = 'images'
```

让我们从项目的 *nobel_winners* 根目录运行我们的新爬虫，并检查其输出：

```
$ scrapy crawl nwinners_minibio -o minibios.json
...
2021-12-13 17:18:05 [scrapy.core.scraper] DEBUG: Scraped from <200 https://en.wikipedia.org/wiki/C%C3%A9sar_Milstein>

{'bio_image': 'full/65ac9541c305ab4728ed889385d422a2321a117d.jpg',
 'image_urls': ['http://upload.wikimedia...
          150px-Milstein_lnp_restauraci%C3%B3n.jpg'],
 'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'mini_bio': '<p><b>César Milstein</b>, <a ...'
             'href="http://en.wikipedia.org/wiki/Order_of_the_...'
             'title="Order of the Companions of Honour">CH</a>'
             'href="http://en.wikipedia.org/wiki/Royal_Society'
             'Society">FRS</a><sup id="cite_ref-frs_2-1" class'...>
             'href="http://en.wikipedia.org/wiki/C%C3%A9sar_Mi'
             '(8 October 1927 – 24 March 2002) was an <a ...>'
             'href="http://en.wikipedia.org/wiki/Argentine" '

...
```

该爬虫正在正确地抓取简介，并使用其图片管道获取诺贝尔奖得主的照片。图片已存储在 `image_urls` 中并被成功处理，加载了存储在我们通过 `IMAGE_STORE` 指定的 *images* 目录中的 JPG 文件，其相对路径为（`full/a5f763b828006e704cb291411b8b643bfb1886c.jpg`）。文件名恰好是图片 URL 的 [SHA1 哈希值](https://en.wikipedia.org/wiki/Secure_Hash_Algorithm)，这使得图片管道可以检查现有图片，从而防止冗余请求。



快速浏览我们的图片目录，可以看到一系列维基百科诺贝尔奖得主图片，已准备好用于我们的网络可视化：

```
$ (nobel_winners) tree images
images
└── full
    ├── 0512ae11141584da1262661992a1b05dfb20dd52.jpg
    ├── 092a92689118c16b15b1613751af422439df2850.jpg
    ├── 0b6a8ca56e6ff115b7d30087df9c21da09684db1.jpg
    ├── 1197aa95299a1fec983b3dbdeaeb97a1f7e545c9.jpg
    ├── 1f6fb8e9e2241733da47328291b25bd1a78fa588.jpg
    ├── 272cf1b089c7a28ea0109ad8655bc3ef1c03fb52.jpg
    ├── 28dcc7978d9d5710f0c29d6dfcf09caa7e13a1d0.jpg
    ...
```

正如我们将在[待补充链接]中看到的，我们将把这些图片放置在我们网络应用的*静态*文件夹中，以便通过获奖者的`bio_image`字段进行访问。

手头有了图片和传记文本，我们已经成功抓取了本章开头为自己设定的所有目标（参见示例 4-1 和图 4-1）。现在，在借助 Pandas 清理这些不可避免的脏数据之前，让我们先做一个快速总结。

### 为多个爬虫指定管道

在`settings.py`中启用的管道会应用于我们 Scrapy 项目中的所有爬虫。通常，如果你有多个爬虫，你会希望能够按爬虫指定应用哪些管道。有[多种方法](http://bit.ly/28KVdWr)可以实现这一点，但我见过的最好方法是使用爬虫的`custom_settings`类属性来设置`ITEM_PIPELINES`字典，而不是在`settings.py`中设置。对于我们`nwinners_minibio`爬虫的情况，这意味着需要像这样调整`NWinnerSpiderBio`类：

```
class NWinnerSpiderBio(scrapy.Spider):
    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
      "http://en.wikipedia.org/wiki"\
      "List_of_Nobel_laureates_by_country"
    ]

    custom_settings = {
        'ITEM_PIPELINES':\
        {'nobel_winners.pipelines.NobelImagesPipeline':1}
    }

    # ...
```

现在，`NobelImagesPipeline`管道将仅在抓取诺贝尔奖得主传记时应用。

## 总结

在本章中，我们创建了两个 Scrapy 爬虫，它们成功抓取了诺贝尔奖得主的简单统计数据集以及一些传记文本（并在可用时获取了照片，为统计数据增添了一些色彩）。Scrapy 是一个强大的库，它能处理一个成熟爬虫所需的一切。虽然与使用 BeautifulSoup 进行一些黑客式编程相比，其工作流程需要更多的实现精力，但 Scrapy 功能强大得多，并且随着你抓取雄心的增加，它会大显身手。所有 Scrapy 爬虫都遵循此处演示的标准方法，在你编写了几个爬虫后，工作流程应该会变得常规化。

我希望本章传达了网络抓取那种相当“黑客式”的、迭代的本质，以及从网络上通常发现的、看似毫无希望的庞杂数据中产出相对干净数据时所能获得的那种静谧的满足感。事实是，现在以及可预见的未来，绝大多数有趣的数据（数据可视化艺术与科学的燃料）都以一种无法用于本书所关注的基于网络的可视化的形式被禁锢着。从这个意义上说，抓取是一种解放性的努力。

我们抓取的数据，其中大部分经过人工编辑，肯定会有一些错误——从格式错误的日期到分类异常再到缺失字段。使这些数据变得可呈现是接下来基于 Pandas 的章节的重点。但首先，我们需要对 Pandas 及其构建块 NumPy 进行一点介绍。

^(1) 有关平台特定的详细信息，请参阅 [Scrapy 安装文档](http://doc.scrapy.org/en/latest/intro/install.html)。

^(2) 有一些方便的在线工具用于测试正则表达式，其中一些是特定于编程语言的。[Pyregex](http://www.pyregex.com/) 是一个很好的 Python 工具，并附带了一个方便的备忘单。

^(3) 作者曾因这种删除而吃过苦头。

^(4) 有关维基百科争议管理的深入了解，请参见[此处](http://bit.ly/1Pynkws)。

^(5) 严格来说，维基百科社区会持续进行编辑，但基本细节在下一组奖项颁发之前应该是稳定的。

^(6) 有关 Python 生成器和 `yield` 用法的精彩概述，请参阅 [Jeff Knupp 的博客，“我所知道的关于 Python 的一切”](https://www.jeffknupp.com/blog/2013/04/07/improve-your-python-yield-and-generators-explained/)。

# 第 5 章 NumPy 简介

本章旨在向不熟悉的人介绍数值 Python 库（NumPy）。NumPy 是 Pandas 的关键构建块，Pandas 是一个强大的数据分析库，我们将在接下来的章节中使用它来清理和探索我们最近抓取的诺贝尔奖数据集（参见第 4 章）。要充分利用 Pandas，对 NumPy 的核心元素和原理有基本的理解很重要。因此，本章的重点是为即将到来的 Pandas 介绍奠定基础。

NumPy 是一个 Python 模块，允许访问非常快速的多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。^(1) Python 在处理大量数据时的原生性能相对较慢，但 NumPy 允许你一次性对大型数组执行并行操作，使其速度非常快。鉴于 NumPy 是大多数重量级 Python 数据处理库（包括 Pandas）的主要构建块，很难反驳其作为 Python 数据处理世界关键支柱的地位。

除了 PandPy，NumPy 巨大的生态系统还包括科学 Python（SciPy），它用硬核的科学和工程模块补充了 NumPy；Scikit-learn，它在分类和特征提取等领域添加了许多现代机器学习算法；以及许多其他使用 NumPy 多维数组作为其主要数据对象的专业库。从这个意义上说，掌握基本的 NumPy 可以极大地扩展你在数据处理领域的 Python 能力。

理解 NumPy 的关键在于其数组。如果你理解这些数组的工作原理以及如何操作它们，那么其他很多东西应该就能轻松掌握了。^(2) 接下来的几节将涵盖基本的数组操作，并提供一些 NumPy 实际应用的示例，为第 6 章介绍 Pandas 的数据集做好铺垫。

## NumPy 数组

NumPy 中的一切都围绕其同质的、多维的 `ndarray` 对象构建。对这些数组的操作使用非常快速的编译库执行，使 NumPy 能够大幅超越原生 Python。除了其他功能外，你可以对这些数组执行标准算术运算，就像处理 Python 的 `int` 或 `float` 一样。^(3) 在下面的代码中，整个数组与自身相加，就像两个整数相加一样简单快捷：

```
import numpy as np 

a = np.array([1, 2, 3]) 
a + a
### output array([2, 4, 6])
```

![1](img/#ch05.xhtml_co_introduction_to_numpy_CO1-1)

使用 NumPy 库的标准方式，远优于 `"from numpy import *"`。^(4)

![2](img/#ch05.xhtml_co_introduction_to_numpy_CO1-2)

自动将 Python 数字列表转换为数组。

在底层，NumPy 可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（二维数组）。



### NumPy `ndarray` 基础

NumPy `ndarray` 的关键属性是其维度数量（`ndim`）、形状（`shape`）和数值类型（`dtype`）。同一组数字数组可以就地重塑，这有时会改变数组的维度数量。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个 `print_array_details` 方法来输出关键的数组属性：

```python
def print_array_details(a):
    print('Dimensions: %d, shape: %s, dtype: %s'\
        %(a.ndim, a.shape, a.dtype))
```

首先，我们将创建一个一维数组。如打印的详细信息所示，默认情况下，它具有 64 位整数数值类型（`int64`）：

```python
In [1]: a = np.array([1, 2, 3, 4, 5, 6, 7, 8])

In [2]: a
Out[2]: array([1, 2, 3, 4, 5, 6, 7, 8])

In [3]: print_array_details(a)
Dimensions: 1, shape: (8,), dtype: int64
```

使用 `reshape` 方法，我们可以改变 `a` 的形状和维度数量。让我们将 `a` 重塑为一个由两个四元素数组组成的二维数组：

```python
In [4]: a = a.reshape([2, 4])
In [5]: a
Out[5]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])

In [6]: print_array_details(a)
Dimensions: 2, shape: (2, 4), dtype: int64
```

一个八元素数组也可以被重塑为三维数组：

```python
In [7]: a = a.reshape([2, 2, 2])

In [8]: a
Out[8]:
array([[[1, 2],
        [3, 4]],

       [[5, 6],
        [7, 8]]])

In [9]: print_array_details(a)
Dimensions: 3, shape: (2, 2, 2), dtype: int64
```

形状和数值类型可以在创建数组时指定，也可以在之后指定。更改数组数值类型的最简单方法是使用 `astype` 方法，用新类型创建一个调整大小的原始数组副本。^(5)

```python
In [0]: x = np.array([[1, 2, 3], [4, 5, 6]], np.int32) 
In [1]: x.shape
Out[1]: (2, 3)
In [2]: x.shape = (6,)
In [3]: x
Out[3]: array([1, 2, 3, 4, 5, 6], dtype=int32)
In [4]  x = x.astype('int64')
In [5]: x.dtype
Out[5]: dtype('int64')
```

![1](img/#ch05.xhtml_co_introduction_to_numpy_CO2-1)

数组会将嵌套的数字列表转换为适当形状的多维形式。

## 创建数组

除了用数字列表创建数组外，NumPy 还提供了一些实用函数来创建具有特定形状的数组。`zeros` 和 `ones` 是最常用的函数，用于创建预填充的数组。这里有几个例子。请注意，这些方法的默认 `dtype` 是 64 位浮点数（`float64`）：

```python
In [32]: a = np.zeros([2,3])
In [33]: a
Out[33]:
array([[ 0.,  0.,  0.],
       [ 0.,  0.,  0.]])

In [34]: a.dtype
Out[34]: dtype('float64')

In [35]: np.ones([2, 3])
Out[35]:
array([[ 1.,  1.,  1.],
       [ 1.,  1.,  1.]])
```

更快的 `empty` 方法只是获取一个内存块，没有填充开销，将初始化留给你（请谨慎使用）：

```python
empty_array = np.empty((2,3)) # create an uninitialized array

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 `random`，它与一些有用的兄弟函数一起位于 NumPy 的 `random` 模块中。这会创建一个具有特定形状的随机数组：

```python
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541], 
       [ 0.10407003,  0.35752882,  0.62971186]])
```

![1](img/#ch05.xhtml_co_introduction_to_numpy_CO3-1)

一个 2×3 的随机数数组，范围在 0 `<=` x < 1 之间。

方便的 `linspace` 在一个设定的区间内创建指定数量的均匀分布的样本。`arange` 类似，但使用步长参数。

```python
np.linspace(2, 10, 5) # 5 numbers in range 2-10
Out: array([2., 4.,6., 8., 10.]) 

np.arange(2, 10, 2) # from 2 to 10 (exlusive) with step-size 2.
Out: array([2, 4, 6, 8])
```

请注意，与 `arange` 不同，`linspace` 包含上限值，并且数组的数据类型是默认的 `float64`。

## 数组索引和切片

一维数组的索引和切片与 Python 列表非常相似：

```python
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # Out: 3
a[3:5] # Out: array([4, 5])
### every second item from 0-4 set to 0
a[:4:2] = 0 # Out: array([0, 2, 0, 4, 5, 6])
a[::-1] # Out: array([6, 5, 4, 0, 2, 0]), reversed
```

多维数组的索引类似于 *1-D* 形式。每个维度都有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。^(6) 图 5-1 展示了这是如何工作的。

![dvpj 0701](img/dvpj_0701.png)

###### 图 5-1\. 使用 NumPy 进行多维索引

请注意，如果选择元组中的对象数量少于维度数量，则假定剩余维度被完全选择（`:`）。省略号（`...`）也可以用作完全选择所有索引的简写，扩展为所需数量的 `:` 对象。我们将使用一个三维数组来演示：

```python
a = np.arange(8)
a.shape = (2, 2, 2)
a
Out:
array([[[0, 1],
        [2, 3]],

       [[4, 5],
        [6, 7]]])
```

NumPy 有一个方便的 `array_equal` 方法，它通过形状和元素来比较数组。我们可以用它来展示以下数组选择的等价性，取轴 0 的第二个子数组：

```python
a1 = a[1]
a1
Out:
array([[4, 5],
       [6, 7]])
```

测试等价性：

```python
np.array_equal(a1, a[1,:])
Out: True

np.array_equal(a1, a[1,:,:])
Out: True
### Taking the first element of the sub-arrays
### array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## 一些基本操作

NumPy 数组真正酷的事情之一是，你可以像处理普通数值变量一样执行基本（以及不那么基本）的数学运算。图 5-2 展示了在二维数组上使用一些重载的算术运算符。简单的数学运算应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像操作单个数字一样轻松地操作数组是 NumPy 的巨大优势，也是其表达能力的重要组成部分。

![dvpj 0702](img/dvpj_0702.png)

###### 图 5-2\. 对二维 NumPy 数组的一些基本数学运算

布尔运算符的工作方式与算术运算符类似。正如我们将在下一章中看到的，这是创建 Pandas 中常用的布尔掩码的一种非常有用的方式。这里有一个小例子：

```python
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
               , dtype=bool)
```

数组还有许多有用的方法，其中一部分在 示例 5-1 中进行了演示。你可以在 [NumPy 官方文档](http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.html) 中找到全面的介绍。

##### 示例 5-1\. 一些数组方法

```python
a = np.arange(8).reshape((2,4))
#### array([[0, 1, 2, 3],
#### [4, 5, 6, 7]])

a.min(axis=1)
#### array([0, 4])
a.sum(axis=0)
#### array([4, 6, 8, 10])
a.mean(axis=1) 
#### array([ 1.5, 5.5 ])
a.std(axis=1) 
#### array([ 1.11803399,  1.11803399])
```

![1](img/#ch05.xhtml_co_introduction_to_numpy_CO4-1)

沿第二轴的平均值。

![2](img/#ch05.xhtml_co_introduction_to_numpy_CO4-3)

[0, 1, 2, 3] 的标准差，…

还有大量的内置数组函数。示例 5-2 演示了其中的一部分，你可以在 [NumPy 官方网站](http://docs.scipy.org/doc/numpy/reference/routines.math.html) 找到 NumPy 内置数学例程的完整列表。

##### 示例 5-2\. 一些 NumPy 数组数学函数



#### 三角函数

```python
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # 弧度转角度
#### Out: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
#### Out: array([  1.22464680e-16,   1.00000000e+00, 
                7.07106781e-01,   5.00000000e-01])
#### 四舍五入
np.round(sin_a, 7) # 保留 7 位小数
#### Out: array([ 0.,  1.,  0.7071068,  0.5 ])

#### 求和、求积、求差
a = np.arange(8).reshape((2,4))
#### array([[0, 1, 2, 3],
#### [4, 5, 6, 7]])

np.cumsum(a, axis=1) # 沿第二轴计算累积和
#### array([[ 0,  1,  3,  6],
#### [ 4,  9, 15, 22]])

np.cumsum(a) # 不指定轴参数，数组会被展平
#### array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

![1](img/#ch05.xhtml_co_introduction_to_numpy_CO5-1)

注意 `sin(pi)` 的浮点数舍入误差。

#### 创建数组的函数

无论你使用的是 Pandas 还是众多 Python 数据处理库（如 Scipy、scikit-learn 或 PyTorch）中的任何一个，其核心数据结构很可能都是 NumPy 的 `array`。因此，能够编写小型的 `array` 处理函数，是数据处理工具箱和数据可视化工具链的一大补充。通常，一次简短的网络搜索就能找到社区解决方案，但自己动手编写不仅能带来巨大的满足感，也是学习的好方法。让我们看看如何利用 NumPy 的 `array` 来计算[移动平均](https://en.wikipedia.org/wiki/Moving_average)。移动平均是基于最后 *n* 个值的移动窗口计算的一系列平均值，其中 *n* 是可变的，也称为*移动平均数*或*滚动平均数*。

## 计算移动平均

示例 5-3 展示了在 NumPy 一维 `array` 上计算移动平均所需的几行代码。^(7) 如你所见，代码简洁明了，但在这短短几行中蕴含了不少逻辑。让我们来分解一下。

##### 示例 5-3. 使用 NumPy 计算移动平均

```python
def moving_average(a, n=3):
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

该函数接收一个 `array` *a* 和一个数字 *n*，*n* 指定了移动窗口的大小。

我们首先使用 NumPy 的内置方法计算数组的累积和。

```python
a = np.arange(6)
#### array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
Out: array([0, 1, 3, 6, 10, 15])
```

从累积和 `array` 的第 *n* 个索引开始，我们对所有 *i* 减去第 *i*–*n* 个值，这意味着 *i* 现在包含了 *a* 最后 *n* 个值的总和（包含第 *i* 个值）。这里有一个窗口大小为三的例子：

```python
#### a = array([0, 1, 2, 3, 4 , 5])
#### csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
#### csum = array([0, 1, 3, 6, 9, 12])
```

将数组 `a` 与最终数组 `csum` 进行比较，索引 5 现在是窗口 [3, 4, 5] 的总和。

由于移动平均仅对索引 (*n*–1) 及之后的值有意义，因此只需返回这些值，并除以窗口大小 *n* 即可得到平均值。

`moving_average` 函数需要一点时间来理解，但它很好地展示了 NumPy 数组和 `array` 切片所能实现的简洁性和表达力。你可以用纯 Python 轻松编写该函数，但代码可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

使用该函数：

```python
a = np.arange(10)
moving_average(a, 4)
Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

## 总结

本章奠定了 NumPy 的基础，重点介绍了其构建块——NumPy 数组或 `ndarray`。熟练掌握 NumPy 是任何处理数据的 Python 开发者的核心技能。它支撑着 Python 大部分核心数据处理栈，因此，仅凭这一点，你就应该熟练掌握其数组操作。

熟练掌握 NumPy 将使 Pandas 的使用变得更加轻松，并将丰富的 NumPy 科学计算、工程、机器学习和统计算法生态系统引入你的 Pandas 工作流。尽管 Pandas 将其 NumPy 数组隐藏在诸如 `DataFrame` 和 `Series` 等数据容器之后，这些容器经过调整以处理异构数据，但它们在大多数情况下表现得像 NumPy 数组，并且通常会在被要求时执行正确的操作。知道 `ndarray` 是其核心，也有助于你为 Pandas 构建问题——最终，所请求的数据操作必须与 NumPy 良好配合。既然我们已经掌握了其构建块，让我们看看 Pandas 如何将同构的 NumPy 数组扩展到异构数据领域，这也是大部分数据可视化工作发生的地方。

^(1) Python 脚本化的易用性是以牺牲原始速度为代价的。通过封装快速、底层的库，像 NumPy 这样的项目旨在实现简单、无冗余的编程和惊人的性能。

^(2) NumPy 用于实现一些非常高级的数学运算，因此不要期望理解在网上看到的所有内容——只需理解其构建块即可。

^(3) 这假设数组满足形状和类型约束。

^(4) 使用 `*` 将所有模块变量导入你的命名空间几乎总是一个坏主意。

^(5) 一种更节省内存且性能更高的方法涉及操作数组的视图，但这确实需要一些额外的步骤。请参阅[这篇 Stack Overflow 文章](http://stackoverflow.com/questions/4389517/in-place-type-conversion-of-a-numpy-array)以获取一些示例以及优缺点的讨论。

^(6) 有一个简写点表示法（例如 `[..1:3]`）可以选择所有索引。

^(7) NumPy 有一个 `convolve` 方法，这是计算简单移动平均最简单的方法，但教学意义不大。此外，Pandas 也有许多专门用于此目的的方法。

# 第 6 章. Pandas 简介

Pandas 是我们数据可视化工具链的关键组成部分，因为我们将使用它来清理和探索我们最近抓取的数据集（参见第 4 章）。上一章介绍了 NumPy，这是 Pandas 基础的 Python 数组处理库。在我们继续应用 Pandas 之前，本章将介绍其关键概念，并展示它如何与现有的数据文件和数据库表交互。你接下来的 Pandas 学习将在接下来的几章中通过实践进行。

## 为什么 Pandas 是为数据可视化量身定制的

拿任何数据可视化作品来看，无论是基于网络的还是印刷的，其中可视化的数据很可能曾经以行-列形式存储在 Excel 电子表格、CSV 文件或 HDF5 中。当然，有些可视化（如网络图）并不最适合行-列数据，但它们只是少数。Pandas 专为操作行-列数据表而设计，其核心数据类型 `DataFrame` 最好被理解为一个非常快速的、可编程的电子表格。

### 为什么开发 Pandas

Pandas 由 Wes Kinney 于 2008 年首次公开，旨在解决一个特定问题——即虽然 Python 在操作、处理和准备数据方面表现出色，但在数据分析和建模方面却很薄弱，当然与 R 等巨头相比更是如此。



Pandas 旨在处理类似行列表格中的异构数据，但它巧妙地利用了 Python NumPy 的部分速度优势——NumPy 最初是为数学家、物理学家、计算机图形学等领域使用的同质数值数组而设计的。结合功能强大的 IPython 解释器和 Matplotlib 绘图库（及其系列工具），Pandas 成为了一流的交互式数据分析工具。由于它是 NumPy 生态系统的一部分，其数据建模可以轻松地通过 SciPy、Statsmodel 和 Scikit-learn 等库进行扩展，这里仅列举几例。

### 异构数据与测量分类

我将在下一节介绍 Pandas 的核心概念，重点关注 `DataFrame` 以及如何通过常见的数据存储（如 CSV 文件和 SQL 数据库）将数据导入和导出。但首先，让我们稍作偏离，思考一下 Pandas 所设计的异构数据集究竟意味着什么，以及它们为何是数据可视化的主要支柱。

可视化结果（例如用于说明文章或现代网络仪表板的条形图或折线图）很可能呈现的是现实世界中的测量结果：商品价格随时间的变化、一年内的降雨量变化、按种族划分的投票意向等等。这些测量大致可分为两组：数值型和分类型。数值型可分为区间尺度和比率尺度，分类型则可分为名义尺度和序数尺度。这为数据可视化提供了四大类观测数据。

让我们以一组推文为例来阐明这些测量类别。每条推文都有各种数据字段：

```json
{
  "text": "#Python and #JavaScript sitting in a tree...", 
  "id": 2103303030333004303, 
  "favorited": true, 
  "filter_level":"medium", 
  "created_at": "Wed Mar 23 14:07:43 +0000 2015", 
  "retweet_count":23, 
  "coordinates":[-97.5, 45.3] 
  ...
}
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO1-1)

`text` 和 `id` 字段是唯一标识符。前者可能包含分类信息（例如，包含 #Python 标签的推文类别），后者可能用于创建类别（例如，转发此推文的所有用户集合），但它们本身并非可直接可视化的字段。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO1-3)

`favorited` 是布尔型分类信息，将推文分为两组。这属于*名义*类别，因为它可以被计数但无法排序。

![3](img/#ch06.xhtml_co_introduction_to_pandas_CO1-4)

`filter_level` 也是分类信息，但它是序数型的。过滤级别存在一个顺序：低→中→高。

![4](img/#ch06.xhtml_co_introduction_to_pandas_CO1-5)

`created_at` 字段是时间戳，属于区间尺度上的数值。我们可能希望按此尺度对推文进行排序（Pandas 会自动完成），然后可能将其归入更宽的区间，例如按天或按周。同样，Pandas 使这变得轻而易举。

![5](img/#ch06.xhtml_co_introduction_to_pandas_CO1-6)

`retweet_count` 同样是数值尺度，但它是比率尺度。比率尺度与区间尺度不同，它具有有意义的零概念——在此例中，表示没有转发。另一方面，我们的 `created_at` 时间戳可以有任意的基准（例如，Unix 时间或公元 0 年），这与温度尺度类似，0 摄氏度等于 173 开尔文。

![6](img/#ch06.xhtml_co_introduction_to_pandas_CO1-7)

`coordinates`（如果可用）包含经度和纬度两个数值尺度。虽然经度是任意地以格林威治子午线（大英帝国的历史产物）为基准，但纬度从赤道开始则并非任意，因为地球的极点使其具有明确性。然而，两者都是区间尺度，因为谈论度数的比率没有太大意义。

因此，我们这条不起眼的推文的字段子集包含了涵盖所有公认测量分类的异构信息。NumPy 数组通常用于同质的数值计算，而 Pandas 则旨在处理分类数据、时间序列以及反映现实世界数据异构性的项目。这使其非常适合数据可视化。

既然我们已经了解了 Pandas 设计处理的数据类型，接下来让我们看看它使用的数据结构。

### DataFrame

Pandas 会话的第一步通常是将一些数据加载到 `DataFrame` 中。我们将在后续章节介绍各种加载方式。现在，让我们从文件中读取我们的 *nobel_winners.json* JSON 数据。`read_json` 返回一个从指定 JSON 文件解析出的 `DataFrame`。按照惯例，`DataFrame` 变量以 `df` 开头：

```python
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

拿到 `DataFrame` 后，让我们检查其内容。快速查看 `DataFrame` 行列结构的方法是使用其 `head` 方法（默认）显示前五项。图 6-1 展示了 IPython（或 [Jupyter](http://jupyter.org/)）Notebook 的输出，并高亮了 `DataFrame` 的关键元素。

![dvpj 0801](img/dvpj_0801.png)

###### 图 6-1. Pandas DataFrame 的关键元素

## 索引

`DataFrame` 的列由 `columns` 属性索引，这是一个 Pandas `index` 实例。让我们选择图 6-1 中的列：

```python
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

最初，Pandas 行具有单一的数值索引（Pandas 可以在必要时处理多级索引），可以通过 `index` 属性访问。默认情况下，这是一个节省内存的 [RangeIndex](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.RangeIndex.html)：

```python
In [1]: df.index
Out[1]: RangeIndex(start=0, stop=1052, step=1)
```

除了整数，行索引还可以是字符串、`DatetimeIndex` 或用于时间序列数据的 `PeriodIndex` 等。通常，为了便于选择，`DataFrame` 的某一列会通过 `set_index` 方法设置为索引。在下面的代码中，我们首先使用 `set_index` 方法将诺贝尔奖 `DataFrame` 的索引设置为 name 列，然后使用 `loc` 方法通过索引标签（本例中为 `name`）选择一行：

```python
In [2] df = df.set_index('name') 
In [3] df.loc['Albert Einstein'] 
Out[3]:
                born_in category      country date_of_birth date_of_death  \
name
Albert Einstein          Physics  Switzerland    1879-03-14    1955-04-18
Albert Einstein          Physics      Germany    1879-03-14    1955-04-18
[...]

df = df.reset_index() 
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO2-1)

将索引设置为 name 列。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO2-2)

现在你可以通过 `name` 标签选择一行。

![3](img/#ch06.xhtml_co_introduction_to_pandas_CO2-3)

将索引恢复为原始的基于整数的状态。

## 行与列

`DataFrame` 的行和列存储为 [Pandas `Series`](http://bit.ly/1UT76Cl)，这是 NumPy 数组的异构对应物。它们本质上是带标签的一维数组，可以包含从整数、字符串、浮点数到 Python 对象和列表的任何数据类型。

有两种方法可以从 `DataFrame` 中选择一行。我们已经见过按标签选择的 `loc` 方法。还有一种 `iloc` 方法，它按位置选择。因此，要选择图 6-1 中的行，我们获取第二行：



```
In [4] df.iloc[2]
Out[4]:
name                                              Vladimir Prelog *
born_in                                      Bosnia and Herzegovina
category                                                  Chemistry
country
date_of_birth                                         July 23, 1906
...
year                                                           1975
Name: 2, dtype: object
```

你可以使用点符号^(1)或通过关键字字符串进行常规数组访问来获取`DataFrame`的某一列。这将返回一个 Pandas `Series`，其中包含所有列字段，并保留其`DataFrame`索引：

```
In [9] gender_col = df.gender # 或 df['gender']
In [10] type(gender_col)
Out[10] pandas.core.series.Series
In [11] gender_col.head() # 获取 Series 的前五项
Out[11]:
0    male #索引，对象
1    male
2    male
3    None
4    male
Name: gender, dtype: object
```

## 选择分组

我们可以通过多种方式选择`DataFrame`的分组（或行子集）。通常我们希望选择具有特定列值的所有行（例如，所有类别为 Physics 的行）。一种方法是使用`DataFrame`的`groupby`方法对一列（或列列表）进行分组，然后使用`get_group`方法选择所需的分组。让我们使用这两种方法来选择所有诺贝尔物理学奖获得者：

```
cat_groups = df.groupby('category')
cat_groups
#Out[-] <pandas.core.groupby.generic.DataFrameGroupBy object ...>

cat_groups.groups.keys()
#Out[-]: dict_keys(['', 'Chemistry', 'Economics', 'Literature',\
### 'Peace', 'Physics', 'Physiology or Medicine'])
 ...

In [14] phy_group = cat_groups.get_group('Physics')
In [15] phy_group.head()
Out[15]:
                 name born_in category  country    date_of_birth  \
13   François Englert          Physics  Belgium  6 November 1932
19         Niels Bohr          Physics  Denmark   7 October 1885
23  Ben Roy Mottelson          Physics  Denmark     July 9, 1926
24          Aage Bohr          Physics  Denmark     19 June 1922
47     Alfred Kastler          Physics   France       3 May 1902
...
```

另一种选择行子集的方法是使用布尔掩码创建一个新的`DataFrame`。你可以对`DataFrame`中的所有行应用布尔运算符，其方式与对 NumPy 数组的所有成员应用布尔运算符非常相似：

```
In [16] df.category == 'Physics'
Out[16]:
0     False
1     False
...
1047   True
...
```

然后可以将生成的布尔掩码应用于原始`DataFrame`，以选择其行的子集：

```
In [17]: df[df.category == 'Physics']
Out[17]:
                          name    born_in category    country  \
13            François Englert             Physics    Belgium
19                  Niels Bohr             Physics    Denmark
23           Ben Roy Mottelson             Physics    Denmark
24                   Aage Bohr             Physics    Denmark
...
1047          Brian P. Schmidt             Physics  Australia   ...
```

我们将在接下来的章节中介绍更多数据选择的示例。现在，让我们看看如何从现有数据创建`DataFrame`以及如何保存数据框操作的结果。

### 创建和保存 DataFrame

创建`DataFrame`最简单的方法是使用 Python 字典。这也是你不会经常使用的方法，因为你很可能会从文件或数据库中访问数据。尽管如此，它仍有其用例。

默认情况下，我们分别指定列，在以下示例中创建三行，包含 name 和 category 列。

```
df = pd.DataFrame({
     'name': ['Albert Einstein', 'Marie Curie',\
     'William Faulkner'],
     'category': ['Physics', 'Chemistry', 'Literature']
     })
```

我们可以使用`from_dict`方法，允许我们使用首选的基于记录的对象数组。`from_dict`有一个`orient`参数，允许我们指定类似记录的数据，但 Pandas 足够智能，可以推断出数据形式：

```
df = pd.DataFrame.from_dict([ 
     {'name': 'Albert Einstein', 'category':'Physics'},
     {'name': 'Marie Curie', 'category':'Chemistry'},
     {'name': 'William Faulkner', 'category':'Literature'}
    ])
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO3-1)

这里我们传入一个对象数组，每个对象对应`DataFrame`中的一行。

刚刚展示的方法产生相同的`DataFrame`：

```
df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
2  William Faulkner  Literature
```

如前所述，你可能不会直接从 Python 容器创建`DataFrame`。相反，你可能会使用 Pandas 的数据读取方法之一。

Pandas 拥有令人印象深刻的`read_[format]`/`to_[format]`方法数组，涵盖了大多数可想象的数据加载用例，从 CSV 到二进制 HDF5 再到 SQL 数据库。我们将介绍与数据可视化工作最相关的子集。完整列表请参见[Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.html)。

请注意，默认情况下，Pandas 会尝试合理地转换加载的数据。读取方法的`convert_axes`（尝试将轴转换为适当的`dtype`）、`dtype`（猜测数据类型）和`convert_dates`参数默认均为`True`。有关可用选项的示例，请参见[此处](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html#reading-json)，本例是关于将`JSON`文件读入`DataFrame`。

让我们先介绍基于文件的`DataFrame`，然后看看如何与（No）SQL 数据库交互。

## JSON

在 Pandas 中从首选的 JSON 格式加载数据非常简单：

```
df = pd.read_json('file.json')
```

JSON 文件可以有多种形式，由可选的`orient`参数指定，该参数是[`split`, `records`, `index`, `columns`, `values`]之一。记录数组，即我们的标准形式，将被检测到：

```
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

JSON 对象的默认形式是`columns`，格式如下：

```
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1","Physics","2":"Chemistry" ... }}
```

如前所述，对于基于 Web 的可视化工作，特别是 D3，基于记录的 JSON 是向浏览器传递行-列数据的最常见方式。

###### 注意

请注意，你需要有效的 JSON 文件才能与 Pandas 一起使用，因为`read_json`方法和 Python JSON 解析器通常相当严格，异常信息可能不如预期的那样详细。^(2) 一个常见的 JSON 错误是未能用双引号括起键，或者在需要双引号的地方使用了单引号。后者对于来自单引号和双引号字符串本质上可以互换的语言的人来说尤其常见，这也是为什么你不应该自己构建 JSON 文档的一个原因——始终使用官方或信誉良好的库。

有多种方法可以将`DataFrame`存储为 JSON，但与任何数据可视化工作配合最好的格式是记录数组。这是 D3 数据最常见的形式，也是我推荐从 Pandas 输出的格式。^(3)。将`DataFrame`作为记录写入 JSON 只需在`to_json`方法中指定`orient`字段即可。

```
df = pd.read_json('data.json')
### ... 执行数据清洗操作
json = df.to_json('data_cleaned.json', orient='records') 
Out:
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO4-1)

覆盖默认保存方式，将 JSON 存储为数据可视化友好的记录格式。



我们还有参数 `date_format`（`epoch` 时间戳、`iso` 表示 ISO8601 等）、`double_precision`，以及当对象无法使用 Pandas 的解析器转换为 JSON 时调用的 `default_handler`。更多详情请查阅 [Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.html#json)。

## CSV

正如 Pandas 的数据表格理念所体现的，其对 CSV 文件的处理足够精妙，几乎能应对所有可想象的数据。绝大多数常规 CSV 文件无需参数即可加载。

```
### data.csv:
### name,category
### "Albert Einstein",Physics
### "Marie Curie",Chemistry

df = pd.read_csv('data.csv')
df
Out:
              name   category
0  Albert Einstein    Physics
1      Marie Curie  Chemistry
```

但市面上存在大量非逗号分隔的 CSV 类型数据，或对包含空格或特殊字符的字符串使用特殊引号。此时，我们可以在读取请求中指定任何非标准元素。我们将使用 Python 便捷的 `StringIO` 模块来模拟从文件读取：^(4)

```
from io import StringIO

data = "  `Albert Einstein`| Physics \n`Marie Curie`|  Chemistry"

df = pd.read_csv(StringIO(data),
   sep='|', 
   names=['name', 'category'], 
   skipinitialspace=True, quotechar="`")

df
Out:
              name   category
0  Albert Einstein   Physics
1      Marie Curie  Chemistry
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO5-1)

字段以管道符分隔，而非默认的逗号分隔。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO5-2)

这里我们提供了缺失的列标题。

保存 CSV 文件时，我们拥有同样的灵活性，此处将编码设置为 Unicode utf-8。

```
df.to_csv('data.csv', encoding='utf-8')
```

有关 CSV 选项的完整说明，请参见[此处](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.html#csv-text-files)。

## Excel 文件

Pandas 使用 Python 的 `xlrd` 模块读取 Excel 2003 (*.xls*) 文件，使用 `openpyxl` 模块读取 Excel 2007+ (*.xlsx*) 文件。后者是一个可选依赖项，需要安装：

```
$ pip install openpyxl
```

Excel 文档包含多个命名工作表，每个工作表都可以传递给一个 `DataFrame`。将数据表读入 `DataFrame` 有两种方式。第一种是创建然后解析一个 `ExcelFile` 对象。

```
dfs = {}
xls = pd.ExcelFile('data/nobel_winners.xlsx') # 加载 Excel 文件
dfs['WSheet1'] = xls.parse('WinnersSheet1', na_values=['NA']) 
dfs['WSheet2'] = xls.parse('WSheet2',
    index_col=1, 
    na_values=['-'], 
    skiprows=3 
    )
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO6-1)

按名称获取工作表并保存到字典。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO6-2)

指定用作 `DataFrame` 行标签的列（按位置）。

![3](img/#ch06.xhtml_co_introduction_to_pandas_CO6-3)

要识别为 NaN 的额外字符串列表。

![4](img/#ch06.xhtml_co_introduction_to_pandas_CO6-4)

处理前要跳过的行数（例如，元数据）。

或者，你可以使用 `read_excel` 方法，这是一个加载多个电子表格的便捷方法。

```
dfs = pd.read_excel('data/nobel_winners.xlsx', ['WinnersSheet1','WinnersSheet2'],
                      index_col=None, na_values=['NA'])
```

让我们使用生成的 `DataFrame` 检查第二个 Excel 工作表的内容：

```
In: dfs['WinnersSheet2'].head()
Out:
     category             nationality  year                name     sex
0       Peace                American  1906  Theodore Roosevelt    male
1  Literature           South African  1991     Nadine Gordimer  female
2   Chemistry  Bosnia and Herzegovina  1975     Vladamir Prelog    male
```

不使用 `read_excel` 的唯一原因是，你需要为读取每个 Excel 工作表提供不同的参数。

你可以使用第二个参数 (`sheetname`) 按索引或名称指定工作表。`sheetname` 可以是单个名称字符串或索引（从 0 开始），或混合列表。默认情况下 `sheetname` 为 `0`，返回第一个工作表。示例 6-1 展示了一些变化。将 `sheetname` 设置为 `None` 会返回一个以工作表名称为键的 `DataFrame` 字典。

##### 示例 6-1\. 加载 Excel 工作表

```
### 返回第一个数据表
df = pd.read_excel('nobel_winners.xls')

### 返回指定名称的工作表
df = pd.read_excel('nobel_winners.xls', 'WSheet3')

### 第一个工作表和名为 'WSheet3' 的工作表
df = pd.read_excel('nobel_winners.xls', [0, 'WSheet3'])

### 所有工作表加载到一个以名称为键的字典中
dfs = pd.read_excel('nobel_winners.xls', sheetname=None)
```

`parse_cols` 参数允许你选择要解析的工作表列。将 `parse_cols` 设置为整数值会选择所有列直到该序数。将 `parse_cols` 设置为整数列表允许你选择特定列。

```
### 解析到第五列
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=4)

### 解析第二和第四列
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=[1, 3])
```

有关 `read_excel` 的更多信息，请参见[此处](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.html#reading-excel-files)。

你可以使用 `to_excel` 方法将 `DataFrame` 保存到 Excel 文件的工作表中，分别给出 Excel 文件名和工作表名称，本例中为 `'nobel_winners'` 和 `'WSheet1'`：

```
df.to_excel('nobel_winners.xlsx', sheet_name='WSheet1')
```

有各种类似于 `to_csv` 的选项，详见[此处](https://pandas.pydata.org/pandas-docs/dev/reference/api/pandas.DataFrame.to_excel.html)。由于 Pandas `Panel` 和 Excel 文件可以存储多个 `DataFrame`，因此有一个 `Panel` `to_excel` 方法可以将其所有 `DataFrame` 写入一个 Excel 文件。

如果你需要选择多个 `DataFrame` 写入共享的 Excel 文件，可以使用 `ExcelWriter` 对象。

```
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WSheet1')
    df2.to_excel(writer, sheet_name='WSheet2')
```

## SQL

如果可用（我强烈建议使用），Pandas 使用 Python 的 `SQLAlchemy` 模块进行数据库抽象；否则，会使用 Python 标准数据库库的 `sqlite` 作为后备。如果使用 `SQLAlchemy`，你还需要数据库的驱动程序库。

加载数据库表或 SQL 查询结果最简单的方法是使用 `read_sql` 方法。让我们使用我们首选的 sqlite 数据库，并将其获奖者表读入 `DataFrame`：

```
import sqlalchemy

engine = sqlalchemy.create_engine(
                'sqlite:///data/nobel_winners.db') 
df = pd.read_sql('winners', engine) 
df
Out:
     index                category    country date_of_birth
0     4                   Peace    Belgium    1829-07-26
...
                      name                          place_of_birth
0    Auguste Beernaert  Ostend ,  Netherlands  (now  Belgium )
...
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO7-1)

这里，我们使用一个现有的 Sqlite（基于文件的）数据库。SQLAlchemy 可以为所有常用数据库创建引擎，例如 `mysql://USER:PASSWORD@localhost/db`。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO7-2)

将 `'nobel_winners'` SQL 表的内容读入 `DataFrame`。

`read_sql` 是 `read_sql_table` 和 `read_sql_query` 方法的便捷包装器，会根据其第一个参数执行正确的操作。

将 `DataFrame` 写入 SQL 数据库非常简单。使用我们刚刚创建的引擎，我们可以将获奖者表的副本添加到我们的 Sqlite 数据库中：

```
### 将 DataFrame df 保存到 nobel_winners SQL 表
df.to_sql('winners_copy', engine, if_exists='replace')
```

如果遇到由于数据包大小限制导致的错误，`chunksize` 参数可以设置一次写入的行数。



### 每次写入 500 行
```python
df.to_sql('winners_copy', engine, chunksize=500)
```

Pandas 会采取明智的做法，尝试将你的数据映射到合适的 SQL 类型，并推断对象的数据类型。如果需要，可以在加载调用中覆盖默认类型：

```python
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String}) 
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO8-1)

覆盖 Pandas 的推断，将`year`指定为`String`列。

关于 Pandas 与 SQL 交互的更多细节，可以在[Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.html#sql-queries)中找到。

## MongoDB

对于数据可视化工作，像 MongoDB 这样的基于文档的 NoSQL 数据库的便利性有很多可取之处。就 MongoDB 而言，情况甚至更好，因为它使用 JSON 的二进制形式作为其数据存储——即 BSON，二进制 JSON 的缩写。由于 JSON 是我们选择的数据粘合剂，它将我们的网络数据可视化与其后端服务器连接起来，因此有充分的理由考虑将你的数据集存储在 MongoDB 中。它也能与 Pandas 很好地协作。

正如我们所看到的，Pandas 的`DataFrame`可以很好地与 JSON 格式相互转换，因此将 MongoDB 文档集合加载到 Pandas 的`DataFrame`中是一件相当容易的事情：

```python
import pandas as pd
from pymongo import MongoClient

client = MongoClient() 

db = client.nobel_prize 
cursor = db.winners.find() 
df = pd.DataFrame(list(cursor)) 
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO9-1)

创建一个 Mongo 客户端，使用默认的主机和端口。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO9-2)

获取`nobel_prize`数据库。

![3](img/#ch06.xhtml_co_introduction_to_pandas_CO9-3)

查找`winner`集合中的所有文档。

![4](img/#ch06.xhtml_co_introduction_to_pandas_CO9-4)

将游标中的所有文档加载到一个列表中，并用它来创建一个`DataFrame`。

将`DataFrame`的记录插入 MongoDB 数据库也同样容易。这里，我们使用在示例 2-5 中定义的`get_mongo_database`方法来获取我们的`nobel_prize`数据库，并将`DataFrame`保存到其`winners`集合中：

```python
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') 
db[collection].insert(records) 
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO10-1)

将`DataFrame`转换为`dict`，使用`records`参数将行转换为单独的对象。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO10-2)

对于 PyMongo 3 及更高版本，请使用更快的`insert_many`方法。

Pandas 没有像`to_csv`或`read_csv`那样方便的 MongoDB 方法，但编写几个实用函数来在 MongoDB 和 DataFrame 之间来回转换是相当容易的：

```python
def mongo_to_dataframe(db_name, collection, query={},\
                       host='localhost', port=27017,\
                       username=None, password=None,\
                        no_id=True):
    """ create a dataframe from mongodb collection """

    db = get_mongo_database(db_name, host, port, username,\
     password)
    cursor = db[collection].find(query)
    df =  pd.DataFrame(list(cursor))

    if no_id: 
        del df['_id']

    return df

def dataframe_to_mongo(df, db_name, collection,\
                       host='localhost', port=27017,\
                       username=None, password=None):
    """ save a dataframe to mongodb collection """
    db = get_mongo_database(db_name, host, port, username,\
     password)

    records = df.to_dict('records')
    db[collection].insert(records)
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO11-1)

Mongo 的`_id`字段将包含在`DataFrame`中。默认情况下，删除该列。

创建`DataFrame`的另一种方法是从`Series`集合构建它们。让我们看看这个，借此机会更详细地探讨`Series`。

### Series 转换为 DataFrames

Pandas `Series`的关键思想是索引。这些索引充当数据行中包含的异构数据的标签。当 Pandas 对多个数据对象进行操作时，这些索引用于对齐字段。

`Series`可以通过三种方式之一创建。第一种是从 Python 列表或 NumPy 数组创建：

```python
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # index, value
1    2
2    3
3    4
dtype: int64
```

请注意，我们的`Series`会自动创建整数索引。如果我们要向`DataFrame`（表）添加一行数据，我们希望通过传递整数或标签列表来指定列索引。

```python
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])
s
Out:
a    1
b    2
c    3
d    4
dtype: int64
```

请注意，索引数组的长度应与数据数组的长度匹配。

我们可以使用 Python `dict`同时指定数据和索引：

```python
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```

如果我们同时传递索引数组和`dict`，Pandas 会采取明智的做法，将索引与数据数组匹配。任何不匹配的索引将被设置为`NaN`（非数字），任何不匹配的数据将被丢弃。请注意，元素少于索引的一个后果是，该序列将被转换为`float64`类型。

```python
s = pd.Series({'a':1, 'b':2}, index=['a', 'b', 'c'])
Out:
a    1.0
b    2.0
c    NaN
dtype: float64

s = pd.Series({'a':1, 'b':2, 'c':3}, index=['a', 'b'])
Out:
a 1
b 2
dtype: int64
```

最后，我们可以将单个标量值作为数据传递给`Series`，前提是我们也指定了索引。然后，该标量值将应用于所有索引。

```python
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

`Series`类似于 NumPy 数组（`ndarray`），这意味着它们可以传递给大多数 NumPy 函数：

```python
s = pd.Series([1, 2, 3, 4], ['a', 'b', 'c', 'd'])
np.sqrt(s)
Out:
a    1.000000
b    1.414214
c    1.732051
d    2.000000
dtype: float64
```

切片操作的工作方式与 Python 列表或`ndarray`相同，但请注意索引标签会被保留：

```python
s[1:3]
Out:
b  2
c  3
dtype: int64
```

当然，与`ndarray`不同，多种数据类型可以被明智地处理：

```python
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0         3 # 1 + 2
1       5.1 # 2.1 + 3
2    foobar # strings correctly concatenated
dtype: object
```

当你与 NumPy 生态系统交互、操作来自`DataFrame`的数据，或在 Pandas 的 Matplotlib 包装器之外创建可视化时，创建和操作单个`Series`的能力尤为重要。

由于`Series`是`DataFrame`的构建块，使用 Pandas 的`concat`方法可以轻松地将它们连接在一起创建`DataFrame`：

```python
names = pd.Series(['Albert Einstein', 'Marie Curie'],\
 name='name') 
categories = pd.Series(['Physics', 'Chemistry'],\
 name='category')

df = pd.concat([names, categories], axis=1) 

df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
```

![1](img/#ch06.xhtml_co_introduction_to_pandas_CO12-1)

使用`name`参数创建我们的`DataFrame`列，以提供标题标签。

![2](img/#ch06.xhtml_co_introduction_to_pandas_CO12-2)

使用`axis`参数为`1`来连接两个`Series`，表示`Series`是列。

除了刚刚讨论的从文件和数据库创建`DataFrame`的多种方式之外，你现在应该对将数据导入和导出`DataFrame`有了坚实的基础。

## 总结



本章为接下来的两章基于 Pandas 的内容奠定了基础。我们讨论了 Pandas 的核心概念——`DataFrame`、`Index`和`Series`——并了解了为什么 Pandas 如此适合数据可视化工作者所处理的现实世界数据类型，它通过允许存储异构数据并添加强大的索引系统，扩展了 NumPy 的`ndarray`。

掌握了 Pandas 的核心数据结构后，接下来的几章将向你展示如何使用它们来清洗和处理诺贝尔奖获得者数据集，扩展你的 Pandas 工具包知识，并向你展示如何在数据可视化环境中应用它。

既然我们知道了如何将数据导入和导出`DataFrame`，现在是时候看看 Pandas 能用它做些什么了。我们将首先了解如何确保你的数据健康无虞，发现并修复诸如重复行、缺失字段和损坏数据等异常情况。

^(1) 仅当列名是不含空格的字符串时。

^(2) 如果遇到问题，你可以尝试使用数据的一个子集[在此处](http://jsonlint.com)进行验证以获得更好的反馈。

^(3) D3 还支持其他多种数据格式，例如层次化（树形）数据或节点与链接图格式。[这里](https://github.com/d3/d3-hierarchy#hierarchy)有一个用 JSON 指定的树形层次结构示例。

^(4) 如果你想体验 CSV 或 JSON 解析器，我推荐使用这种方法。它比管理本地文件方便得多。

# 第 7 章 使用 Matplotlib 可视化数据

作为数据可视化工作者，掌握数据的最佳方式之一是通过交互式可视化，使用各种已发展成熟、用于总结和精炼数据集的图表和绘图。传统上，这个探索阶段的成果会以静态图表呈现，但越来越多地，它们被用来构建更具吸引力的交互式网页图表，比如你可能见过的那些酷炫的 D3 可视化效果（我们将在[后续链接]中构建其中一个）。

Python 的 Matplotlib 及其扩展库（例如专注于统计的 Seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 Notebook 版本）交互式使用，提供了一种非常强大且直观的方式来发现数据中的有趣细节。在本章中，我们将介绍 Matplotlib 及其一个出色的扩展库 Seaborn。

## Pyplot 与面向对象的 Matplotlib

Matplotlib 有时可能会让人感到困惑，尤其是当你在网上随意浏览示例时。主要的复杂因素在于创建图表有两种主要方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的`pyplot`模块交互。第二种面向对象的方式则使用更熟悉的图形和坐标轴类的概念，提供了一种编程替代方案。我将在接下来的章节中阐明它们的区别，但作为一个粗略的经验法则，如果你正在交互式地处理单个图表，`pyplot`的全局状态是一个方便的捷径。对于所有其他情况，使用面向对象的方式显式声明你的图形和坐标轴是更合理的。

### 启动交互式会话

我们将使用[Jupyter notebook](http://jupyter.org)进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后，你可以在 IPython 会话中使用[Matplotlib 魔法命令](http://bit.ly/1UAH8on)之一来启用交互式 Matplotlib。单独使用`%matplotlib`将使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应适用于标准和 Qt 控制台 IPython：^(1)

```
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，可以使用`inline`指令。请注意，使用内联绘图时，创建后无法修改它们，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论你是交互式使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

###### 注意

你会发现许多 Matplotlib 示例使用`pylab`。Pylab 是一个便捷模块，它在一个命名空间中批量导入`matplotlib.pyplot`（用于绘图）和 NumPy。Pylab 现在基本已被弃用，但即使没有弃用，我仍然建议避免使用这个命名空间，而是显式地合并导入`pyplot`和`numpy`。

虽然 NumPy 和 Pandas 不是强制性的，但 Matplotlib 被设计为能与它们良好协作，处理 NumPy `array`，并因此也能处理 Pandas `Series`。

创建内联绘图的能力是享受与 Matplotlib 交互的关键，我们在 IPython 中通过以下“魔法”^(2)指令实现这一点：

```
In [0]: %matplotlib inline
```

你的 Matplotlib 绘图现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebook 中，绘图会被合并到活动单元格中。

### 修改绘图

在内联模式下，运行 IPython 单元格或（多行）输入后，绘图上下文会被刷新。这意味着你不能使用`gcf`（获取当前图形）方法从先前的单元格或输入中修改绘图，而必须在新的输入/单元格中重复所有绘图命令并进行任何添加或修改。

### 使用 Pyplot 全局状态进行交互式绘图

`pyplot`模块提供了一个你可以交互式操作的全局状态。^(3) 这旨在用于交互式数据探索，当你创建简单图表（通常包含单个图形）时效果最佳。`pyplot`很方便，你将看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后会看到）就显得尤为重要。在演示全局绘图的使用之前，让我们借助 Pandas 有用的`period_range`方法创建一些要显示的随机数据：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') 
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

创建一个包含 200 个日（`d`）元素的 Pandas `datetime`索引，从当前时间（`datetime.now()`）开始。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

将`datetime`索引转换为 Python `datetimes`。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

创建三个 200 元素的随机数组，沿 0 轴求和。

我们现在有一个包含 200 个时间槽的 y 轴，以及三个用于互补 x 值的随机数组。它们作为单独的参数传递给`(line)plot`方法：

```
plt.plot(x, y)
```

这给出了如图 7-1 所示的、并非特别鼓舞人心的图表。注意 Matplotlib 如何自然地处理多维 NumPy 线形数组。

![dvpj 1001](img/dvpj_1001.png)

###### 图 7-1. 默认线形图

尽管 Matplotlib 的默认设置普遍认为不够理想，但其优势之一在于你可以进行大量的自定义。这就是为什么存在一个丰富的图表库生态系统，它们用更好的默认设置、更具吸引力的配色方案等对 Matplotlib 进行了封装。让我们通过使用原生 Matplotlib 来定制我们的默认图表，看看其中一些自定义操作。

## 配置 Matplotlib



Matplotlib 提供了广泛的[配置](http://bit.ly/1ZWSMKA)选项，这些选项可以在 [`matplotlibrc` 文件](http://bit.ly/1UTaxJ1)中指定，也可以通过类似字典的 `rcParams` 变量动态设置。这里我们修改绘图线条的宽度和默认颜色：

```python
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

你可以在[官方网站](http://bit.ly/21r1YHF)找到一个 `matplotlibrc` 示例文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

## 设置图形大小

如果你的图表默认可读性不佳或宽高比不理想，你可能需要更改其大小。默认情况下，Matplotlib 使用英寸作为绘图尺寸单位。考虑到 Matplotlib 可以保存到多种后端（通常是基于矢量图形的），这是合理的。这里我们使用 `pyplot` 将图形大小设置为八乘四英寸，使用 `rcParams` 和 `gcf`：

```python
### set figure size to 8 by 4 inches
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## 使用点而非像素

Matplotlib 使用点（points）而非像素（pixels）来度量其图形的大小。这是印刷质量出版物公认的度量标准，而 Matplotlib 正是用来生成出版级图像的。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整此值。这个数字越高，图像质量越好。对于在 IPython 会话中交互式显示的内联图形，分辨率通常取决于用于生成绘图的后端引擎（例如 Qt、WXAgg、tkinter）。有关后端的解释，请参见[此处](https://matplotlib.org/stable/tutorials/introductory/usage.html#backend)。

## 标签和图例

图 7-1 除了其他内容外，还需要告诉我们这些线条的含义。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它具有高度可配置性。为我们的三条线添加标签涉及一点间接方法，因为 `plot` 方法只接受一个标签，并将其应用于生成的所有线条。有用的是，plot 命令返回所有创建的 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO2-1)

为我们的三个绘图设置标签。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO2-2)

使用 `best` 位置应能避免遮挡线条。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO2-3)

设置图例的透明度。

![4](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO2-4)

这里我们调整图例的字体属性。^(4)

## 标题和坐标轴标签

为你的坐标轴添加标题和标签非常简单：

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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

文本相对于图形大小的位置。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

水平（`ha`）和垂直（`va`）对齐方式。

完整代码见示例 7-1，生成的图表见图 7-2。

##### 示例 7-1\. 自定义折线图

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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO4-1)

这将为图形添加一个点状网格，标记坐标轴刻度。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

[`tight_layout` 方法](http://bit.ly/1Qc75KX)应能确保你所有的绘图元素都在图形框内。否则，你可能会发现刻度标签或图例被截断。

![dvpj 1002](img/dvpj_1002.png)

###### 图 7-2\. 自定义折线图

我们在示例 7-1 中使用了 `tight_layout` 方法，以防止绘图元素被遮挡或截断。已知 `tight_layout` 在某些系统上（特别是 OS X）会引起问题。如果你遇到任何问题，这个[问题讨论串](https://github.com/matplotlib/matplotlib/issues/1852)可能会有所帮助。目前，最好的建议是在当前图形上使用 `set_tight_layout` 方法：

```python
plt.gcf().set_tight_layout(True)
```

## 保存你的图表

Matplotlib 的一个亮点在于保存你的绘图，它提供了多种输出格式。^(6) 可用的格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。

保存非常简单：

```python
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 `format="svg"` 显式设置格式，但 Matplotlib 能识别 *.svg* 后缀。为避免标签被截断，请使用 `tight_layout` 方法。^(7)

## 图形与面向对象的 Matplotlib

如上所示，交互式地操作 Pyplot 的全局状态对于快速数据草图和单图工作非常有效。然而，如果你想对图表有更多控制，Matplotlib 的 `figure` 和 `axes` 面向对象编程（OOP）方法是可行之道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的 Matplotlib，我们处理的是一个 `figure`，你可以将其视为一个绘图区域，其中嵌入了一个或多个坐标轴（或绘图）。`figure` 和 `axes` 都有可以独立指定的属性。从这个意义上说，前面讨论的交互式 `pyplot` 路径是在全局图形的单个坐标轴上绘图。

我们可以使用 Pyplot 的 `figure` 方法创建一个图形：

```python
fig = plt.figure(
          figsize=(8, 4), # figure size in inches
          dpi=200, # dots per inch
          tight_layout=True, # fit axes, labels, etc. to canvas
          linewidth=1, edgecolor='r' # 1 pixel wide, red border
          )
```

如你所见，图形与全局 `pyplot` 模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即 `fig.text()` 与 `plt.fig_text()` 相对）。每个 `figure` 可以有多个坐标轴，每个坐标轴类似于单个全局绘图状态，但具有显著优势：一个图形上可以存在多个坐标轴，每个坐标轴都有独立的属性。

### 坐标轴与子图



`figure.add_axes` 方法允许精确控制坐标轴在图形中的位置（例如，使你能够将一个较小的绘图嵌入主图中）。绘图元素的定位使用 0 → 1 的坐标系，其中 1 代表图形的宽度或高度。你可以使用一个包含四个元素的列表或元组来指定位置，以设置左下角和右上角的边界 `[bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]`：

```
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

示例 7-2 展示了使用我们的随机测试数据，将较小的坐标轴插入较大坐标轴所需的代码。结果如图 7-3 所示。

##### 示例 7-2\. 使用 `figure.axes` 插入绘图

```
fig = plt.figure(figsize=(8,4))
#### --- 主坐标轴
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
#### --- 插入的坐标轴
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' 代表绿色
ax.set_xticks([]); 
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

这选择了我们随机 NumPy y 数据的第一列。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

移除了我们嵌入式绘图的 x 轴刻度和标签。

![dvpj 1003](img/dvpj_1003.png)

###### 图 7-3\. 使用 `figure.add_axes` 插入的绘图

尽管 `add_axes` 为我们微调图表外观提供了很大的空间，但大多数时候，Matplotlib 的内置网格布局系统让事情变得简单得多。^(8) 最简单的选项是使用 `figure.subplots`，它允许你指定等大小绘图的行-列布局。如果你想要一个包含不同大小绘图的网格，`gridspec` 模块是你的首选。

不带参数调用 `subplots` 会返回一个带有单个坐标轴的图形。这在用法上最接近使用 Pyplot 状态机。示例 7-3 展示了与示例 7-1 中 `pyplot` 演示等效的图形和坐标轴，生成了图 7-2 中的图表。注意对 `figure` 和 `axes` 使用的“setter”方法。

##### 示例 7-3\. 使用单个 `figure` 和 `axes` 绘图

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

调用 `subplots` 并传入行数 (`nrows`) 和列数 (`ncols`) 的参数（如示例 7-4 所示）允许多个绘图放置在网格布局上（结果见图 7-4）。`subplots` 的调用返回图形和一个按行-列顺序排列的坐标轴数组。在示例中，我们指定了一列，因此 `axes` 是一个包含三个堆叠坐标轴的单一数组。我们利用 Python 方便的 `zip` 方法生成三个包含线条数据的字典。[`zip`](https://docs.python.org/3.3/library/functions.html#zip) 接受长度为 *n* 的列表或元组，并返回 *n* 个列表，通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在 `for` 循环中，我们使用 `enumerate` 提供一个索引 `i`，我们用它按行选择一个坐标轴，并使用我们打包好的 `labelled_data` 来提供绘图属性。

注意在 `subplots` 调用中指定的共享 x 轴和 y 轴。这使得三个图表的比较变得容易，特别是在现在已归一化的 y 轴上。为了避免冗余的 x 标签，我们只在最后一行调用 `set_xlabel`，使用了 Python 方便的负索引。

##### 示例 7-4\. 使用 `subplots`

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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO6-1)

指定一个三行一列的子图网格。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO6-2)

我们希望共享 x 轴和 y 轴，自动调整限制以便于比较。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO6-3)

将 y 转换为行-列格式，并将线条数据、标签和线条颜色打包在一起。

![4](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

为共享的 x 轴中的最后一个添加标签。

既然我们已经介绍了 IPython 和 Matplotlib 交互的两种方式——使用全局状态（通过 `plt` 访问）和面向对象的 API，让我们来看一些你将用于探索数据集的常见图表类型。

![dvpj 1004](img/dvpj_1004.png)

###### 图 7-4\. 三个子图

## 图表类型

除了刚刚演示的折线图，Matplotlib 还提供了多种图表类型。我现在将演示一些在探索性数据可视化中常用的类型。

### 柱状图

简单的柱状图是许多可视化数据探索的支柱。与大多数 Matplotlib 图表一样，它有相当多的自定义选项。我们现在将介绍几个变体，让你了解其要点。

示例 7-5 中的代码生成了图 7-5 中的柱状图。注意你必须指定自己的柱子和标签位置。这种灵活性深受 Matplotlib 核心用户的喜爱，并且相当容易掌握。尽管如此，这可能会变得乏味。在这里编写一些辅助方法是微不足道的，并且有许多库封装了 Matplotlib，使事情变得更加用户友好。正如我们将在第 8 章中看到的，Pandas 内置的基于 Matplotlib 的绘图使用起来要简单得多。

##### 示例 7-5\. 一个简单的柱状图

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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO7-1)

这里我们创建了中间的柱子位置，相隔两个 `bar_width`。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO7-2)

这将刻度标签放置在柱子的中间。

![dvpj 1005](img/dvpj_1005.png)

###### 图 7-5\. 一个简单的柱状图

多组柱状图特别有用。在示例 7-6 中，我们添加了更多国家数据（一个虚构的 Barland），并使用 `subplots` 方法生成分组柱状图（见图 7-6）。我们再次手动指定柱子位置，添加了两组柱子——这次使用 `ax.bar`。注意我们的坐标轴 x 限制以 0.5 为增量自动重新缩放：

```
ax.get_xlim()
### Out: (-0.5, 3.5)
```

如果自动缩放没有达到预期效果，请使用相应的 setter 方法（在这种情况下是 `set_xlim`）。

##### 示例 7-6\. 创建分组柱状图



### 分组条形图

```python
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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO8-1)

对于宽度为`1`的两组条形图，此条形宽度提供了 0.1 的条形间距。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib 支持标准 HTML 颜色，可接受十六进制值或颜色名称。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

我们使用`pad`参数来指定图形周围的内边距，其值为字体大小的分数。

![4](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

这将以每英寸 200 点的高分辨率保存图形。

![dvpj 1006](img/dvpj_1006.png)

###### 图 7-6. 分组条形图

使用水平条形图通常很有用，特别是当条形数量很多和/或使用刻度标签时，这些标签如果放在同一行可能会相互重叠。将图 7-6 侧转非常简单，只需将`bar`方法替换为其水平对应方法`barh`，并交换坐标轴标签和限制即可（参见图 7-7）。

##### 示例 7-7. 将示例 7-6 转换为水平条形图

```python
#### ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') 
ax.barh(ylocs, bar_data, bar_width, color='peru', label='Barland')
#### --- labels, grids and title, then save
ax.set_xticks(range(12)) 
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
#### ...
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO9-1)

要创建水平条形图，我们使用`barh`代替`bar`。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

水平图表需要交换水平轴和垂直轴。

![dvpj 1007](img/dvpj_1007.png)

###### 图 7-7. 将条形图侧转

在 Matplotlib 中实现堆叠条形图很容易。^(9) 示例 7-8 将图 7-6 转换为堆叠形式；图 7-8 展示了结果。技巧是使用`bar`的`bottom`参数，将后续条形的底部设置为前一组条形的顶部。

##### 示例 7-8. 将示例 7-6 转换为堆叠条形图

```python
#### ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc', 
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',    
       label='Barland', bottom=foo_data)
#### --- labels, grids and title, then save
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
#### ...
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO10-1)

`foo_data`和`bar_data`条形组共享相同的 x 位置。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO10-2)

`bar_data`组的底部是`foo_data`的顶部，从而形成堆叠条形图。

![dvpj 1008](img/dvpj_1008.png)

###### 图 7-8. 堆叠条形图

### 散点图

另一种有用的图表是散点图，它接受二维点数组，并提供点大小、颜色等选项。

示例 7-9 展示了一个快速散点图的代码，使用 Matplotlib 自动缩放 x 和 y 轴限制。我们通过添加正态分布的随机数（标准差为 10）来创建一条带噪声的线。图 7-9 展示了生成的图表。

##### 示例 7-9. 一个简单的散点图

```python
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient 
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) 

fig.suptitle('A Simple Scatterplot')
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO11-1)

`randn`生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后加上一个依赖于 x 的值。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

大小相等的 x 和 y 数组提供了点的坐标。

![dvpj 1009](img/dvpj_1009.png)

###### 图 7-9. 一个简单的散点图

我们可以通过传递一个标记大小数组和颜色索引数组到当前默认的颜色映射表来调整单个点的大小和颜色。需要注意的一点（可能会引起混淆）是，我们指定的是标记边界框的面积，而不是圆的直径。这意味着如果我们想让点的直径加倍，必须将大小增加四倍。^(10) 在示例 7-10 中，我们为简单的散点图添加了大小和颜色信息，生成了图 7-10。

##### 示例 7-10. 调整点的大小和颜色

```python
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

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO12-1)

这为默认的颜色映射表生成了 100 个介于 0 和 1 之间的随机颜色值。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

我们使用幂运算符`**`对 2 到 10 之间的值（我们标记的宽度范围）进行平方。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

我们使用`alpha`参数使我们的标记半透明。

![dvpj 1010](img/dvpj_1010.png)

###### 图 7-10. 调整点的大小和颜色

### Matplotlib 颜色映射表

Matplotlib 提供了种类繁多的颜色映射表，选择合适的颜色映射表可以显著提高可视化质量。详情请参阅[颜色映射表文档](https://matplotlib.org/stable/tutorials/colors/colormaps.html)。

#### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中是我们散点图的 x 和 y 坐标。这条线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 与 NumPy 交互的好方法。

在示例 7-11 中，NumPy 非常有用的`polyfit`函数被用来为 x 和 y 数组定义的点生成最佳拟合线的梯度和常数。然后，我们在与散点图相同的坐标轴上绘制这条线（参见图 7-11）。

##### 示例 7-11. 带回归线的散点图

```python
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



![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO13-1)

我们使用 NumPy 的 `polyfit` 在一维中获取最佳拟合线的梯度（`m`）和常数（`c`）。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

使用梯度和常数在散点图的坐标轴上绘制一条线（`y` = `mx` + `c`）。

![dvpj 1011](img/dvpj_1011.png)

###### 图 7-11\. 带回归线的散点图

在进行线性回归时，绘制置信区间通常是一个好主意。这可以基于点的数量和分布，给出线拟合可靠性的概念。置信区间可以通过 Matplotlib 和 NumPy 实现，但有点麻烦。幸运的是，有一个基于 Matplotlib 构建的库，它拥有用于统计分析和数据可视化的额外专用函数，并且在许多人看来，它的外观比 Matplotlib 的默认设置要好得多。这个库就是 Seaborn，我们现在将快速了解一下。

## Seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中^(11)，并且对我们数据可视化者来说同样重要的是，它们能与 Pandas 良好协作：

*   [*Bokeh*](http://bokeh.pydata.org/en/latest/) 是一个以 Web 为导向的交互式可视化库，生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。这是一项伟大的成就，其设计哲学与 D3 类似。^(12)

但对于那种需要感受数据并建议可视化的交互式、探索性数据可视化，我推荐 [Seaborn](http://stanford.edu/~mwaskom/software/seaborn/index.html)。Seaborn 通过一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、Pandas 以及 Scipy 和 [Statsmodels](http://statsmodels.sourceforge.net/stable/) 中的统计例程良好协作。

Seaborn 的一个优点是它不隐藏 Matplotlib API，允许你使用 Matplotlib 的广泛工具来调整图表。从这个意义上说，它不是 Matplotlib 和相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 Seaborn，只需扩展你的标准 Matplotlib 导入：

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了许多绘图样式，可以通过调用带有样式键的 `use` 方法来调用。让我们将当前样式设置为 Seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以在这里查看所有可用的样式及其视觉效果[here](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)。

Seaborn 的许多函数设计为接受 Pandas `DataFrame`，允许你指定，例如，描述二维散点的列值。让我们使用来自示例 7-9 的现有 x 和 y 数组来创建一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些 `data`，其中包含 x（`'dummy_x'`）和 y（`'dummy_y'`）值的列。示例 7-12 演示了 Seaborn 专用线性回归图 `lmplot` 的使用，它生成了图 7-12 中的图表。请注意，对于某些 Seaborn 图，要调整图形大小，我们需要以英寸为单位传递高度和宽高比（宽度/高度）。另请注意，Seaborn 共享 `pyplot` 的全局上下文。

##### 示例 7-12\. 使用 Seaborn 的线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

`x` 和 `y` 参数指定了 `DataFrame` data 的列名，这些列名定义了绘图点的坐标。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

要设置图形大小，我们提供以英寸为单位的高度和宽高比（宽度/高度）。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

Seaborn 共享 `pyplot` 全局上下文，允许你像保存 Matplotlib 图一样保存它的图。

![dvpj 1012](img/dvpj_1012.png)

###### 图 7-12\. 使用 Seaborn 的线性回归图

正如你对一个强调美观图表的库所期望的那样，Seaborn 允许大量的视觉定制。让我们对图 7-12 的外观进行一些更改，并将置信区间调整为 68% 的[标准误差](https://en.wikipedia.org/wiki/Standard_error)估计（结果见图 7-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

提供散点图组件的关键字参数，将点的颜色设置为石板灰。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

提供线图组件的关键字参数，设置线宽和样式。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

使用 Matplotlib 标记代码 *D* 将绘图标记设置为菱形。

![4](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

我们将置信区间设置为 68%，即标准误差估计。

![dvpj 1013](img/dvpj_1013.png)

###### 图 7-13\. 自定义 Seaborn 散点图

Seaborn 提供了许多超越 Matplotlib 基本集的有用图表。让我们看看最有趣的图表之一，使用 Seaborn 的 `FacetGrid` 来绘制多维数据的反射。

### FacetGrids

通常被称为“格子”或“网格”绘图，在数据集的不同子集上绘制相同图表的多个实例的能力是鸟瞰数据的好方法。大量的信息可以在一个图中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 推广的[小多图](https://en.wikipedia.org/wiki/Small_multiple)有关。

`FacetGrid` 要求数据采用 Pandas `DataFrame` 的形式（参见“DataFrame”），并采用 ggplot 的创建者 Hadley Whickam 所称的“整洁”形式，这意味着 `DataFrame` 中的每一列应该是一个变量，每一行是一个观察值。

让我们使用 Seaborn 的测试数据集之一 Tips^(13)来展示 `FacetGrid` 的实际应用。Tips 是一个小型数据集，显示了按各种维度（如星期几或顾客是否吸烟）划分的小费分布。首先，让我们使用 `load_dataset` 方法将 Tips 数据集加载到 Pandas `DataFrame` 中：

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



要创建一个`FacetGrid`，我们需要指定`tips` `DataFrame`和一个感兴趣的列，例如顾客的吸烟状态。该列将用于创建我们的绘图分组；在本例中，即`'smoker=Yes'`和`'smoker=No'`。然后，我们使用网格的`map`方法来创建多个关于小费金额与总账单的散点图。

```python
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map`接受一个绘图类（本例中为`scatter`）和两个（`tips`）该散点图所需的维度。

这将生成如图 7-14 所示的两个散点图，每个吸烟状态一个，展示了小费与总账单的相关性。

![dvpj 1014](img/dvpj_1014.png)

###### 图 7-14. 使用散点图的 Seaborn FacetGrid

我们可以通过指定散点图中使用的标记来包含`tips`数据的另一个维度。让我们为女性使用红色菱形，为男性使用蓝色方形：

```python
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

为`sex`维度添加了标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设为红色和蓝色。

![dvpj 1015](img/dvpj_1015.png)

###### 图 7-15. 使用菱形和方形标记按性别区分的散点图

我们可以使用行和列来按维度创建数据子集。结合两者，并借助`regplot`，^(14)可以探索五个维度：

```python
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

添加了一个时间行，以按午餐和晚餐区分小费。

图 7-16 展示了四个`regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。绘图标题显示了所使用的数据子集，每行具有相同的时间和吸烟状态。

![dvpj 1016](img/dvpj_1016.png)

###### 图 7-16. 可视化五个维度

我们可以使用在示例 7-12 中看到的`lmplot`来实现相同的效果，它封装了`FacetGrid`和`regplot`的功能以方便使用。以下代码生成图 7-16。

```python
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",\
markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

注意这里使用了`markers`关键字，而不是我们在`FacetGrid`绘图中使用的`kws_hue`字典。

`lmplot`提供了一种生成`FacetGrid` `regplot`的便捷快捷方式，但`FacetGrid`的`map`允许你使用 Seaborn 和 Matplotlib 图表的全部功能在维度子集上创建绘图。这是一种非常强大的技术，也是深入挖掘数据的好方法。

### Pairgrids

Pairgrids 是另一种相当酷的 Seaborn 绘图类型，提供了一种快速评估多维数据的方法。与`FacetGrid`不同，你不是将数据集分成子集，然后通过指定维度进行比较。使用 Pairgrids 时，数据集的维度会在一个方形网格中进行两两比较。默认情况下，所有维度都会被比较，但你可以通过在声明 Pairgrid 时向`vars`参数提供一个列表来指定哪些维度需要绘图。^(15)

让我们通过使用经典的鸢尾花数据集来演示这种两两比较的实用性，该数据集展示了一组包含三种鸢尾花物种成员的一些关键统计数据。首先，我们加载示例数据集：

```python
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length sepal_width  petal_length  petal_width  species
0           5.1         3.5           1.4          0.2   setosa
1           4.9         3.0           1.4          0.2   setosa
2           4.7         3.2           1.3          0.2   setosa
...
```

为了按物种捕捉花瓣和花萼维度之间的关系，我们首先创建一个`PairGrid`对象，将其色调设置为`species`，然后使用其映射方法在两两网格的对角线和非对角线上创建绘图，生成图 7-17 中的图表。

```python
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

![1](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO20-1)

使用 Seaborn 的`set_theme`方法调整字体大小（请参阅[此处](https://seaborn.pydata.org/generated/seaborn.set_theme.html#seaborn.set_theme)查看完整的可用调整列表）。

![2](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

设置标记和子条按物种着色。

![3](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

在网格的对角线上放置物种维度的直方图。

![4](img/#ch07.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

使用标准散点图比较对角线上的维度。

如你在图 7-17 中所见，几行 Seaborn 代码就能创建出一组信息丰富的图表，关联不同的鸢尾花指标。这种绘图被称为[散点图矩阵](http://bit.ly/1XuexDu)，是在多变量数据集中发现变量对之间线性相关性的绝佳方式。目前，网格中存在冗余：例如，`sepal_width-petal_length`和`petal_length-septal_width`的绘图。`PairGrid`让你有机会利用主对角线上方或下方的冗余绘图来提供数据的不同视角。请查看[Seaborn 文档中的一些示例](http://stanford.io/1YydS2V)以获取更多信息。^(16)

我在本节中介绍了一些 Seaborn 绘图，在下一章探索我们的诺贝尔奖数据集时，你还会看到更多。但 Seaborn 还有许多其他非常方便且功能强大的绘图工具，主要是统计性质的。为了进一步研究，我建议从[Seaborn 主要文档](http://stanford.io/28L8ezk)开始。那里有一些很好的示例、文档完善的 API 和一些不错的教程，应该能补充你在本章学到的内容。

![dvpj 1017](img/dvpj_1017.png)

###### 图 7-17. 鸢尾花度量的 Pairgrid 总结

## 总结

本章介绍了 Matplotlib，Python 的绘图利器。它是一个庞大、成熟的库，拥有大量文档和活跃的社区。如果你有特定的定制需求，很可能在某处有相应的示例。我建议启动一个[Jupyter Notebook](http://jupyter.org)并用数据集进行尝试。

我们看到了 Seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优的美学效果。它还允许访问 Matplotlib 的图形和坐标轴内部结构，从而在需要时进行完全定制。



在下一章中，我们将结合使用 Matplotlib 和 Pandas 来探索我们刚刚抓取并清洗完毕的诺贝尔奖数据集。我们将运用本章演示的一些图表类型，并介绍几个实用的新图表。

^(1) 如果你在启动图形界面会话时遇到错误，请尝试更改后端设置（例如，如果使用 OS X 且 `%matplotlib qt` 不起作用，可以尝试 `%matplotlib osx`）。

^(2) IPython 拥有大量此类函数，为标准的 Python 解释器提供了许多有用的额外功能。请在 [IPython 网站](https://ipython.org/ipython-doc/dev/interactive/tutorial.html)上查看它们。

^(3) 这受到了 [Matlab](http://uk.mathworks.com/products/matlab/) 的启发。

^(4) 更多详情请参阅[文档](https://matplotlib.org/stable/api/font_manager_api.html)。

^(5) 详情请参阅 [Matplotlib 网站](http://bit.ly/1YyaMMr)。

^(6) 除了提供多种格式外，它还支持 [LaTex](https://www.latex-project.org/) 数学模式，这意味着你可以在标题、图例等地方使用数学符号。这是 Matplotlib 深受学术界喜爱的原因之一，因为它能够生成期刊质量的图像。

^(7) 更多详情请参阅 [Matplotlib 网站](https://matplotlib.org/stable/tutorials/intermediate/tight_layout_guide.html)。

^(8) 方便的 `tight_layout` 选项适用于网格布局的子图。

^(9) 堆叠条形图是否是理解数据分组的特别好的方式，这一点值得商榷。请参阅 [Solomon Messing 的博客](https://solomonmg.github.io/post/whento-use-stacked-barcharts/)，其中有一篇精彩的讨论和一个“良好”使用的示例。

^(10) 设置标记大小，而不是宽度或半径，实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。

^(11) 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们对于任何封装库来说都是一个容易实现的优化。

^(12) D3 和 Bokeh 都向经典的可视化著作致敬，即 Leland Wilkinson 的 *The Grammar of Graphics* (Springer)。

^(13) Seaborn 提供了许多方便的数据集，你可以在 [GitHub](https://github.com/mwaskom/seaborn-data) 上找到它们。

^(14) `regplot` 等同于 示例 7-12 中使用的 `lmplot`。后者为了方便，结合了 `regplot` 和 `FacetGrid`。

^(15) 还有 `x_vars` 和 `y_vars` 参数，使你能够指定非方形网格。

^(16) 对于好奇的读者，[bl.ocks.org 网站](https://bl.ocks.org/mbostock/3213173)上有一个构建散点图矩阵的 D3 示例。

# 第 8 章. 使用 Pandas 探索数据

在上一章中，我们清洗了在第 4 章中从维基百科抓取的诺贝尔奖数据集。现在是时候开始探索我们这个崭新的数据集了，寻找有趣的模式、可以讲述的故事，以及任何可能构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以获得对建议可视化的整体概念。示例 8-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

##### 示例 8-1. 我们清洗后的诺贝尔奖数据集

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

示例 8-1 中的数据暗示了许多我们可能想要调查的*故事*，其中包括：

*   获奖者中的性别差异

*   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）

*   关于个人获奖者的细节，例如他们获奖时的平均年龄或预期寿命

*   使用 `born_in` 和 `country` 字段，追踪从出生地到归化国的地理旅程

这些调查方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了玛丽·居里，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量最多，而不是绝对数量？”，以及“奖项的国家分布是否存在历史趋势，即从旧的（科学）世界（欧洲大国）向新的（美国和崛起的亚洲国家）的权力更迭？”在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

## 开始探索

为了开始我们的探索，让我们从命令行启动一个 Jupyter notebook：

```
$ jupyter notebook
```

我们将使用*魔法*命令 `matplotlib` 来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块集：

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

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO1-1)

我们将使用 seaborn 主题来绘制图表，可以说它比 Matplotlib 的默认主题更具吸引力。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO1-2)

将默认绘图大小设置为八英寸乘四英寸。

在[待补充链接]的末尾，我们将清洗后的数据集保存为 `json` 文件。让我们将清洗后的数据加载到 Pandas `DataFrame` 中，准备开始探索。

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：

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



运行 `df.info()` 现在应该会显示两个日期时间列：

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) 是全球校准时钟和时间的主要时间标准。几乎总是遵循这个标准来工作是可取的。

`to_datetime` 通常无需额外参数即可工作，但值得检查转换后的列以确保无误。在我们的诺贝尔奖数据集中，一切检查无误。

## 使用 Pandas 绘图

Pandas 的 `Series` 和 `DataFrame` 都集成了绘图功能，封装了最常见的 Matplotlib 图表，其中一些我们在上一章已经探讨过。这使得在与 `DataFrame` 交互时，可以轻松获得快速的可视化反馈。如果你想可视化更复杂的内容，Pandas 容器也能与原生 Matplotlib 良好配合。你还可以使用标准的 Matplotlib 自定义选项来调整 Pandas 生成的图表。

让我们看一个 Pandas 集成绘图的示例，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配并不平等。让我们通过对 *gender* 类别使用条形图来快速感受这种差异。示例 8-2 生成了 图 8-1，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

##### 示例 8-2\. 使用 Pandas 集成绘图查看性别差异

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dvpj 1101](img/dvpj_1101.png)

###### 图 8-1\. 按性别划分的奖项数量

在 示例 8-2 中，由性别分组的 `size` 方法产生的 `Series` 有自己的集成 `plot` 方法，它将原始数字转换为图表：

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

让我们按奖项类别分解 图 8-1 中显示的性别数字。Pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键访问。

```
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO3-1)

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

我们可以直接绘制这个多索引 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平条形图。此代码生成 图 8-2：

```
by_cat_gen.size().plot(kind='barh')
```

![dvpj 1102](img/dvpj_1102.png)

###### 图 8-2\. 绘制多键分组

图 8-2 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进图表，使这些差异更清晰。

### 展开分组

图 8-2 不是最容易阅读的图表，即使我们改进了条形的排序。方便的是，Pandas `Series` 有一个很酷的 `unstack` 方法，它接受多个索引——在这种情况下是性别和类别——并分别将它们用作列和索引，以创建一个新的 `DataFrame`。绘制这个 `DataFrame` 会得到一个更实用的图表，因为它按性别比较奖项获得情况。以下代码生成 图 8-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![dvpj 1103](img/dvpj_1103.png)

###### 图 8-3\. 展开后的分组大小 Series

让我们通过按女性获奖者数量（从低到高）对条形组进行排序，并添加一个总获奖者条形组进行比较，来改进 图 8-3。示例 8-3 生成了 图 8-4 中的图表。

##### 示例 8-3\. 对性别分组进行排序和求和

```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1) 
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True) 
cat_gen_sz[['female', 'total', 'male']].plot(kind='barh')
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO4-1)

对男性和女性总数求和。`axis` 参数为 `0` 表示按索引求和，为 `1` 表示按列求和。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO4-2)

使用 `female` 字段对行进行排序，从低到高。

![dvpj 1104](img/dvpj_1104.png)

###### 图 8-4\. 按女性获奖者数量排序的条形图

忽略经济学——诺贝尔奖类别中一个近期且有争议的新增项——图 8-4 显示，男性和女性获奖者数量差异最大的是物理学，只有两位女性获奖者。让我们提醒自己她们是谁：

```
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]

Out:
                       name    country  year
269    Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie         Poland  1903
```

虽然大多数人可能都听说过玛丽·居里——她实际上是四位获得两次诺贝尔奖的杰出获奖者之一——但很少有人听说过玛丽亚·格佩特-梅耶。^(1) 鉴于鼓励女性投身科学的推动，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点玛丽亚·格佩特-梅耶。

### 历史趋势

看看近年来女性奖项分配是否有任何增加会很有趣。一种可视化方式是按时间分组条形图。让我们快速绘制一个图表，使用 `unstack`，如 图 8-3 所示，但使用年份和性别列。

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 8-5 中生成的难以阅读的图表仅具有功能性。可以观察到女性奖项分配的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 Pandas 卓越的灵活性来修复它们。

![dvpj 1105](img/dvpj_1105.png)

###### 图 8-5\. 按年份和性别划分的奖项



我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为条形图的每个条形或条形组添加标签，这在我们处理百年奖项数据时会导致标签混乱。我们需要的是能够根据需要稀疏化轴标签数量的能力。在 Matplotlib 中有多种方法可以实现这一点；我将演示我所发现最可靠的方法。这类功能你很可能需要重复使用，因此将其封装在专用函数中是合理的。示例 8-4 展示了一个用于减少 x 轴刻度数量的函数。

##### 示例 8-4. 减少 x 轴标签数量

```python
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ 稀疏化 x 轴刻度并调整旋转角度 """
    ticks = ax.xaxis.get_ticklocs() 
    ticklabels = [l.get_text()\
                  for l in ax.xaxis.get_ticklabels()] 
    ax.xaxis.set_ticks(ticks[::tick_gap]) 
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],\ 
                            rotation=rotation) 
    ax.figure.show()
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO5-1)

获取 x 轴刻度的现有位置和标签，目前每个条形对应一个。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO5-3)

以`tick_gap`（默认`10`）为间隔设置新的刻度位置和标签。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO5-5)

旋转标签以提高可读性，默认为向上对角线方向。

除了需要减少刻度数量外，图 8-5 中的 x 轴范围是不连续的，缺少了二战期间的 1939-1945 年（期间未颁发诺贝尔奖）。我们希望看到这样的间隔，因此需要手动设置 x 轴范围，以包含从诺贝尔奖设立至今的所有年份。

当前未堆叠的分组大小使用了自动年份索引：

```python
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

为了查看奖项分布中的任何间隔，我们只需用包含完整年份范围的索引重新索引这个`Series`：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year') 
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index) 
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO6-1)

这里我们创建了一个名为`year`的完整范围索引，覆盖所有诺贝尔奖年份。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO6-2)

我们用新的连续索引替换了原来的不连续索引。

图 8-5 的另一个问题是条形数量过多。虽然我们确实将男性和女性的条形并排放置，但这看起来很杂乱，并且存在混叠伪影。更好的做法是分别绘制男性和女性的图表，但采用堆叠方式以便于比较。我们可以使用在“坐标轴与子图”中看到的子图方法来实现这一点，使用 Pandas 数据但利用我们的 Matplotlib 知识自定义绘图。示例 8-5 展示了如何操作，并生成了图 8-6 中的图表。

##### 示例 8-5. 按年份堆叠的性别奖项

```python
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

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO7-1)

创建两个坐标轴，位于一个两行一列的网格上。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO7-2)

我们将共享 x 轴和 y 轴，这将使两个图表之间的比较更有意义。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO7-3)

我们为坐标轴的条形图（`bar`）方法提供连续的年份索引和未堆叠的性别列。

![dvpj 1106](img/dvpj_1106.png)

###### 图 8-6. 按年份和性别划分的奖项，绘制在两个堆叠的坐标轴上

因此，我们对性别分布调查的结论是存在巨大差异，但如图 8-6 所示，近年来略有改善。此外，经济学是一个例外，科学领域的差异最大。考虑到女性获奖者数量相当少，这里没有更多可看的内容了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现值得可视化。

## 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这在 Pandas 中只需一行代码即可轻松完成，这里为了便于阅读而拆分：

```python
df.groupby('country').size().order(ascending=False)\
        .plot(kind='bar', figsize=(12,4))
```

这将生成图 8-7，显示美国占据了奖项的最大份额。

绝对数量的奖项必然有利于人口众多的国家。让我们看看更公平的比较，可视化人均奖项。

![dvpj 1107](img/dvpj_1107.png)

###### 图 8-7. 各国绝对获奖数量

### 人均获奖者

绝对数量的获奖者必然有利于较大的国家，这就引出了一个问题：如果我们考虑人口规模，数字会如何变化？为了检验人均获奖情况，我们需要将绝对奖项数量除以人口规模。在“获取诺贝尔数据可视化的国家数据”中，我们从网上下载了一些国家数据并存储到 MongoDB 中。现在让我们检索它，并用它来生成相对于人口规模的奖项图表。

首先，让我们获取国家分组大小，以国家名称作为索引标签：

```python
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...
```

现在让我们将国家数据加载到`DataFrame`中，并回顾一下它包含的数据：

```python
df_countries = pd.read_json('data/winning_country_data.json',\
                            orient='index')

df_countries.loc['Japan'] # 按名称索引的国家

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

我们的国家数据集已经以其`name`列作为索引。如果我们向其添加`ngsz`国家分组大小`Series`（该`Series`也具有国家名称索引），两者将基于共享索引进行组合，从而为我们的国家数据添加一个新的`nobel_wins`列。然后，我们可以通过将其除以人口规模来使用这个新列创建`nobel_wins_per_capita`：

```python
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

现在我们只需按新的`nobel_wins_per_cap`列对`df_countries` `DataFrame`进行排序，并绘制人均诺贝尔奖获奖情况，生成图 8-8。

```python
df.countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

![dvpj 1108](img/dvpj_1108.png)

###### 图 8-8. 人均国家奖项数量



这显示了加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://en.wikipedia.org/wiki/Derek_Walcott)的故乡，其 17.5 万的小人口使其拥有极高的人均诺贝尔奖获得率。

让我们通过筛选获奖超过两次的国家来看看大国的情况：

```python
df_countries[df_countries.nobel_wins > 2]\
        .sort_values(by='nobel_wins_per_capita', ascending=False)\
        .nobel_wins_per_capita.plot(kind='bar')
```

图 8-9 中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其体量。

![dvpj 1109](img/dvpj_1109.png)

###### 图 8-9\. 人均国家奖项数量，筛选条件为获奖三次或以上

将国家奖项数量的衡量标准从绝对数量改为人均数量会产生很大影响。现在让我们稍微细化搜索，聚焦于奖项类别，寻找其中有趣的发现。

### 按类别划分的奖项

让我们深入研究绝对奖项数据，按类别查看获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，将结果`Series`进行堆叠，然后绘制结果`DataFrame`的各列。首先，我们按国家分组大小获取类别：

```python
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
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

```python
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

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO8-1)

`iteritems`以（列标签，列）元组的形式返回`DataFrame`列的迭代器。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO8-2)

`order`首先通过制作副本来对列的`Series`进行排序。它等同于`sort(inplace=False)`。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO8-3)

`tight_layout`应能防止子图之间的标签重叠。如果你在使用`tight_layout`时遇到任何问题，请参阅“标题和坐标轴标签”的结尾部分。

这将生成图 8-10 中的图表。

图 8-10 中有几个有趣的发现：美国在经济学奖上的压倒性主导地位，反映了二战后的经济共识；以及法国在文学奖上的领先地位。

![dvpj 1110](img/dvpj_1110.png)

###### 图 8-10\. 按国家和类别划分的奖项

### 奖项分布的历史趋势

既然我们知道了按国家划分的奖项汇总统计，那么奖项分布是否存在任何有趣的历史趋势？让我们用一些折线图来探索一下。

首先，让我们将默认字体大小增加到 20 磅，以使图表标签更清晰易读：

```python
plt.rcParams['font.size'] = 20
```

我们将查看按年份和国家划分的奖项分布，因此需要一个基于这两列的新堆叠`DataFrame`。与之前一样，我们添加一个`new_index`以提供连续的年份：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的历史累计总和。我们可以进一步探索各个类别的趋势，但现在我们将查看所有类别的总和。Pandas 有一个方便的`cumsum`方法正是用于此目的。让我们选取美国列并绘制它：

```python
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成图 8-11 中的图表。

![dvpj 1111](img/dvpj_1111.png)

###### 图 8-11\. 美国获奖者的累计总和随时间变化

折线图中的空白处是字段为`NaN`的地方，即美国没有获奖的年份。`cumsum`算法在此处返回`NaN`。让我们用零填充这些空白以消除间隙：

```python
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成图 8-12 中显示的更清晰的图表。

![dvpj 1112](img/dvpj_1112.png)

###### 图 8-12\. 美国获奖者的累计总和随时间变化

让我们将美国的获奖率与世界其他地区进行比较：

```python
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO9-1)

获取国家列名列表并移除`United States`。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO9-2)

使用我们的非美国国家名称列表创建一个`'Not_US'`列，即`not_US`列表中所有国家奖项的总和。

此代码生成图 8-13 中显示的图表。

![dvpj 1113](img/dvpj_1113.png)

###### 图 8-13\. 美国与世界其他地区的奖项收获对比

`'Not_US'`的收获在奖项年份中显示出稳步增长，而美国则在二战结束前后显示出快速增长。让我们进一步调查，查看地区差异。我们将重点关注北美、欧洲和亚洲的两三个最大获奖者：

```python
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

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO10-1)

我们通过选择三个大洲中最大的两三个获奖者创建的洲际国家列表。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO10-2)

为`regions`列表中的每个`dict`创建一个带有地区标签的新列，对其`countries`成员求和。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO10-3)

绘制所有新地区列的累计总和。

这给出了图 8-14 中的图表。亚洲的奖项收获率多年来略有增加，但主要值得注意的是北美在 1940 年代中期左右奖项的巨大增长，并在 1980 年代中期左右在总奖项数上超过了衰落的欧洲。

![dvpj 1114](img/dvpj_1114.png)

###### 图 8-14\. 按地区划分的历史奖项趋势

让我们通过总结 16 个最大获奖者（不包括异常值美国）的获奖率来提高之前国家图表的分辨率：



```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True)  

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\ 
    sharex=True, sharey=True, 
    figsize=(12,12))

for i, nat in enumerate(by_nat_sz.index[1:17]): 
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) 
    ax.set_title(nat)
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO11-1)

将我们的国家分组按获奖总数从高到低排序。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO11-2)

获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴，以便进行归一化比较。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO11-4)

遍历从第二行（索引 1）开始的已排序索引，排除美国（索引 0）。

![4](img/#ch08.xhtml_co_exploring_data_with_pandas_CO11-5)

选择`nat`国家名称列，并在网格坐标轴`ax`上绘制其奖项的累积总和。

这将生成图 8-15，该图显示了一些国家（如日本、澳大利亚和以色列）在历史上呈上升趋势，而其他国家则趋于平稳。

![dvpj 1115](img/dvpj_1115.png)

###### 图 8-15\. 美国之后 16 个最大国家获奖者的获奖率

另一种总结国家获奖率随时间变化的好方法是使用热力图，并将总数按十年划分。Seaborn 库提供了一个很好的热力图。让我们导入它，并使用其`set`方法通过缩放来增加标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据划分为块也称为[*分箱*](https://en.wikipedia.org/wiki/Data_binning)，因为它创建了数据的*箱*。Pandas 有一个方便的`cut`方法专门用于这项工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将`DataFrame`的`groupby`方法与`cut`的结果一起使用，它将按索引值的范围进行分组。以下代码生成图 8-16。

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

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO12-1)

获取从 1901 年开始的十年分箱范围（1901, 1911, 1921…）。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO12-2)

使用`bins`范围，并将`precision`设置为`0`以得到整数年份，将我们的诺贝尔奖年份切割成十年区间。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO12-3)

在绘制热力图之前，我们筛选出拥有超过两个诺贝尔奖的国家。

![4](img/#ch08.xhtml_co_exploring_data_with_pandas_CO12-4)

我们使用连续的*rocket_r*热力图来突出差异。查看所有 Pandas 调色板[这里](https://seaborn.pydata.org/tutorial/color_palettes.html)。

图 8-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，这大约在 1980 年代逐渐消失。

既然我们已经调查了诺贝尔奖国家，现在让我们将注意力转向个人获奖者。利用手头的数据，我们能发现关于他们的任何有趣事情吗？

![dvpj 1116](img/dvpj_1116.png)

###### 图 8-16\. 各国诺贝尔奖获奖数按十年划分

## 获奖者的年龄和预期寿命

我们拥有所有获奖者的出生日期，以及其中 559 人的死亡日期。结合他们获奖的年份，我们拥有相当多的个人数据可供挖掘。让我们研究获奖者的年龄分布，并尝试了解获奖者的寿命情况。

### 获奖时的年龄

在[待添加链接]中，我们通过从获奖年份中减去获奖者的年龄，为诺贝尔奖数据集添加了一个`'award_age'`列。一个快速简便的方法是使用 Pandas 的直方图来评估这种分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求将年龄数据分成 20 个箱。这将生成图 8-17，显示 60 岁出头是获奖的黄金年龄，如果你在 100 岁之前还没有获奖，那可能就不会发生了。注意 20 岁左右的异常值，这是最近获得和平奖的 17 岁获奖者[马拉拉·优素福扎伊](https://en.wikipedia.org/wiki/Malala_Yousafzai)。

![dvpj 1117](img/dvpj_1117.png)

###### 图 8-17\. 获奖时的年龄分布

我们可以使用 Seaborn 的`displot`来更好地了解分布情况，在直方图上添加核密度估计（KDE）^(2)。以下单行代码生成图 8-18，显示我们的黄金年龄在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dvpj 1118](img/dvpj_1118.png)

###### 图 8-18\. 叠加了 KDE 的获奖时年龄分布

[箱线图](https://en.wikipedia.org/wiki/Box_plot)是可视化连续数据的好方法，显示四分位数，第一个和第三个四分位数标记箱子的边缘，第二个四分位数（或中位数）标记箱内的线。通常，如图 8-19 所示，水平端线（称为须端）表示数据的最大值和最小值。让我们使用 Seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这将生成图 8-19，显示按性别划分的分布相似，女性的平均年龄略低。注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![dvpj 1119](img/dvpj_1119.png)

###### 图 8-19\. 按性别划分的获奖者年龄

Seaborn 相当不错的 violinplot 将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成图 8-20。

```
sns.violinplot(data=df, x='gender', y='award_age')
```

![dvpj 1120](img/dvpj_1120.png)

###### 图 8-20\. 按性别划分的获奖年龄分布的小提琴图

### 获奖者的预期寿命

现在让我们看看诺贝尔奖获奖者的寿命，通过从各自的出生日期中减去可用的死亡日期。我们将这些数据存储在一个新的`'age_at_death'`列中：

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64`数据可以以合理的方式进行加减，生成一个 Pandas `timedelta`列。我们可以使用其`dt`方法获取以天为单位的间隔，将其除以 365 得到以浮点数表示的死亡年龄。

我们复制`'age_at_death'`列，^(3)移除所有空的`NaN`行。然后可以使用它来制作图 8-21 所示的直方图和 KDE。

```
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO14-1)

移除所有`NaN`以清理数据并减少绘图错误（例如，`distplot`在遇到`NaN`时会失败）。

![dvpj 1121](img/dvpj_1121.png)

###### 图 8-21\. 诺贝尔奖获奖者的预期寿命



图 8-21 显示诺贝尔奖得主是一个异常长寿的群体，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而男性在普通人群中的平均预期寿命远低于女性，这一点就更令人印象深刻了。造成这种长寿现象的一个因素是我们之前看到的选择偏差。诺贝尔奖得主通常要到 50 多岁或 60 多岁才会获得表彰，这排除了那些在获得认可之前就去世的亚群体，从而推高了长寿数据。

图 8-21 显示了一些获奖者中的百岁老人。让我们找出他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

现在，让我们叠加几个核密度估计图，以显示男性和女性获奖者死亡率的差异：

```
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO15-1)

创建一个仅包含有效 `'age_at_death'` 字段的 `DataFrame`。

这将生成图 8-22，考虑到女性获奖者数量较少且分布更平缓，该图显示男性和女性的平均寿命接近。女性诺贝尔奖得主似乎比普通人群中的女性寿命相对更短。

![dvpj 1122](img/dvpj_1122.png)

###### 图 8-22\. 按性别划分的诺贝尔奖得主预期寿命

小提琴图提供了另一个视角，如图 8-23 所示。

```
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![dvpj 1123](img/dvpj_1123.png)

###### 图 8-23\. 按性别划分的获奖者预期寿命

### 预期寿命随时间增长

让我们进行一点历史人口统计分析，看看诺贝尔奖得主的出生日期与其预期寿命之间是否存在相关性。我们将使用 Seaborn 的一个 `lmplot` 来提供散点图和带有置信区间的线性拟合（参见“Seaborn”）。

```
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO16-1)

创建一个临时 `DataFrame`，移除所有没有 `'age_at_death'` 字段的行。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO16-2)

创建一个新的 `DataFrame`，仅包含来自精炼后的 `df_temp` 的两个相关列。我们使用其 [`dt` 访问器](http://pandas.pydata.org/pandas-docs/stable/basics.html#basics-dt-accessors)仅从 `date_of_birth` 中提取年份。

这将生成图 8-24，显示在奖项存续期间，预期寿命增加了大约十年。

![dvpj 1124](img/dvpj_1124.png)

###### 图 8-24\. 出生日期与死亡年龄的相关性

## 诺贝尔奖得主的流散

在[待补充链接]中清理我们的诺贝尔奖数据集时，我们发现了重复条目，记录了获奖者出生地和获奖时的国家。我们保留了这些数据，这给了我们 104 位获奖时所在国家与出生国不同的获奖者。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来显示所有 `born_in`/`country` 对。以下代码生成了图 8-25 中的热力图：

```
by_bornin_nat = df[df.born_in.notnull()].groupby(\ 
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in' 
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",\ 
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

![1](img/#ch08.xhtml_co_exploring_data_with_pandas_CO17-1)

选择所有具有 `'born_in'` 字段的行，并根据此字段和国家列进行分组。

![2](img/#ch08.xhtml_co_exploring_data_with_pandas_CO17-2)

我们重命名行索引和列名，使其更具描述性。

![3](img/#ch08.xhtml_co_exploring_data_with_pandas_CO17-3)

Seaborn 的 `heatmap` 试图为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin` 和 `vmax`）才能看到所有单元格。

图 8-25 显示了一些有趣的模式，讲述了一个关于迫害和庇护的故事。首先，美国是诺贝尔奖得主迁移的主要目的地，其次是英国。请注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。审视这些群体中的个人，可以看出大多数人是由于二战前夕反犹法西斯政权的兴起和对犹太少数群体日益加剧的迫害而流离失所的。

![dvpj 1125](img/dvpj_1125.png)

###### 图 8-25\. 诺贝尔奖得主的流散

举个例子，所有四位从德国移居英国的诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：

```
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]

Out:
                    name date_of_birth                category
119  Ernst Boris Chain    1906-06-19  Physiology or Medicine
484   Hans Adolf Krebs    1900-08-25  Physiology or Medicine
486           Max Born    1882-12-11                 Physics
503       Bernard Katz    1911-03-26  Physiology or Medicine
```

恩斯特·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学中最重要的发现之一，它调节着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元中突触连接的基本特性。

在获奖移民中有许多这样杰出的名字。一个有趣的发现是，一些获奖者是著名的[儿童运输行动](https://en.wikipedia.org/wiki/Kindertransport)的参与者，这是一项有组织的救援行动，发生在二战爆发前九个月，将 10,000 名来自德国、奥地利、捷克斯洛伐克和波兰的犹太儿童运送到英国。这些儿童中，有四位后来获得了诺贝尔奖。

## 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和年份（获奖年份）等关键字段，寻找有趣的故事和趋势，以便我们能够讲述或通过可视化呈现。我们使用了大量的 Matplotlib（通过 Pandas）和 Seaborn 图表，从基本的条形图到更复杂的统计摘要，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具，将使您能够快速把握数据集的特征，这是围绕它们构建可视化的前提。我们在数据中发现了足够多的故事，足以支撑一个网络可视化。在下一章中，我们将想象并设计这样一个诺贝尔奖得主可视化，精选本章中获得的精华。



^(1) 据我所知，无论是在私下交谈还是在讲座听众中，我问过的人都不知道那位*另一位*获得诺贝尔物理学奖的女性的名字。

^(2) 详情请参阅[维基百科](https://en.wikipedia.org/wiki/Kernel_density_estimation)。本质上，数据经过平滑处理，并推导出一个概率密度函数。

^(3) 在从天数推导年数时，我们忽略了闰年以及其他微妙、复杂的因素。

# 关于作者

**凯兰·戴尔**是一名兼职程序员、前研究科学家、业余黑客、独立研究员、偶尔的创业者、越野跑者和不断进步的爵士钢琴家。在作为研究科学家的 15 年左右时间里，他编写了大量代码，学习了许多库，并最终选定了一些喜爱的工具。如今，他发现`Python`、`JavaScript`和一点`C++`足以解决大多数问题。他专注于快速原型设计和可行性研究，具有算法思维，但也乐于构建有趣的东西。
