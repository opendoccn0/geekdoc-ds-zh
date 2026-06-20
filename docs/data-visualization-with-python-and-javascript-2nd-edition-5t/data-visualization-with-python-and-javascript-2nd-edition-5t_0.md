
![](img/cover.png)

# 使用 Python 和 JavaScript 进行数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com/)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或`corporate@oreilly.com`。

*   组稿编辑：Michelle Smith
*   开发编辑：Shira Evans
*   生产编辑：Greg Hyman
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Kate Dullea
*   2016 年 7 月：第一版
*   2022 年 12 月：第二版

# 早期发布版本修订历史

*   2021-09-29：首次发布
*   2021-12-02：第二次发布
*   2022-01-26：第三次发布
*   2022-02-25：第四次发布
*   2022-03-25：第五次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098111878`](http://oreilly.com/catalog/errata.csp?isbn=9781098111878)。

O’Reilly 标志是 O’Reilly Media, Inc.的注册商标。*《使用 Python 和 JavaScript 进行数据可视化》*、封面图片及相关商业外观是 O’Reilly Media, Inc.的商标。

尽管出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-11180-9

# 第 1 章 Python 与 JavaScript 之间的语言学习桥梁

本书最具雄心的方面可能是它涉及两种编程语言。此外，它只要求你精通其中一种语言。这之所以可能，是因为 Python 和 JavaScript（JS）都是相当简单的语言，且有很多共同点。本章的目标是找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一种语言中获得的核心技能可以轻松应用于另一种语言。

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
*   JS 主要用于网络开发，直到最近还局限于浏览器环境，^(2) 而 Python 几乎无处不在。
*   JS 是网络浏览器中唯一的一等语言，Python 被排除在外。
*   Python 拥有全面的标准库，而 JS 只有一组有限的实用对象（例如`JSON`、`Math`）。
*   Python 拥有相当经典的面向对象类，而 JS 使用原型。
*   JS 缺乏重量级的通用数据处理库。^(3)

这里的差异强调了本书需要双语的原因。JavaScript 在网络数据可视化领域的垄断地位需要一个传统的数据处理栈来补充。而 Python 拥有最好的数据处理栈。

## 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与它们进行交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过浏览器中的控制台访问，该控制台通常内置于开发工具中。在本节中，我们将了解如何启动解释器会话并开始尝试你的代码。

#### Python

目前，最好的命令行 Python 解释器是[IPython](http://ipython.org/)，它有三种形式：基本的终端版本、增强的图形版本和基于浏览器的笔记本。自 4.0 版本以来，后两者已被分离到项目[Jupyter](https://jupyter.org/)中。Jupyter 笔记本是一个相当出色且相当新的创新，提供了一个基于浏览器的交互式计算环境。不同版本各有优缺点。命令行版本最适合快速解决棘手问题，但缺少一些花哨功能，特别是借助[*Matplotlib*](http://matplotlib.org/)及其相关库的嵌入式绘图功能。这使得它对于[*Pandas*数据处理](http://pandas.pydata.org/)和数据可视化工作来说并非最佳选择。另外两种版本都比基本解释器更适合多行编码（例如尝试函数），但我发现图形化的 Qt 控制台更直观，因为它有一个熟悉的命令行，而不是可执行单元格。^(4) Notebook 的巨大优势在于会话持久性和网络访问的可能性。^(5) 轻松共享包含嵌入式数据可视化的编程会话，使得笔记本成为极好的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都附带了 Jupyter 笔记本。

你可以在命令行启动一个`ipython`会话，如下所示：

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

然后在浏览器中打开指定的 URL（本例中为`http://localhost:8888`），开始阅读或编写 Python 笔记本。

### JavaScript

有很多方法可以在不启动服务器的情况下尝试 JavaScript 代码，尽管启动服务器也并不困难。因为 JavaScript 解释器内置于所有现代网络浏览器中，所以有许多网站允许你尝试 JavaScript 代码片段以及 HTML 和 CSS，并查看结果。[*Codepen*](https://codepen.io/accounts/signup/user/free)是一个不错的选择。这些网站非常适合共享代码和尝试代码片段，通常只需点击几下鼠标就可以添加*D3.js*等库。



如果你想尝试单行代码或检查实时代码的状态，基于浏览器的控制台是你的最佳选择。使用 Chrome 时，你可以通过组合键 `Ctrl-Shift-J` 访问控制台。除了尝试小型 JS 代码片段，控制台还允许你深入查看作用域内的任何对象，揭示其方法和属性。这是检查实时对象状态和搜索错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你喜爱的编辑环境的功能，例如代码检查、熟悉的键盘快捷键等（参见[待补充链接]）。在线编辑器往往比较基础，至少可以说是这样。如果你预计会进行长时间的 JavaScript 会话并想使用你喜爱的编辑器，最好的选择是运行本地服务器。

首先，创建一个项目目录——例如命名为 `sandpit`——并添加一个包含 JS 脚本的最小 HTML 文件：

```
sandpit
├── index.html
└── script.js
```

`index.html` 文件只需要几行代码，包含一个可选的 `div` 占位符，你可以在此基础上开始构建可视化或尝试一些 DOM 操作。

```html
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

然后，你可以在 `script.js` 文件中添加一些 JavaScript 代码：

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

然后在浏览器中打开 `http://localhost:8000`，按下 `Ctrl-Shift-J`（在 OS X 上为 `Cmd-Opt-J`）访问控制台，你应该会看到 图 1-1，显示脚本的日志输出（更多详情请参见[待补充链接]）。

![dvpj 0201](img/dvpj_0201.png)

###### 图 1-1\. 输出到 Chrome 控制台

既然我们已经确定了如何运行示例代码，让我们开始构建 Python 和 JavaScript 之间的桥梁。首先，我们将介绍语法上的基本差异。正如你将看到的，这些差异相当小，很容易掌握。

## 基础桥接工作

在本节中，我将对比两种语言编程的基本要素。

### 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有点自由散漫（人们通常默认使用像 React 这样的大型库所使用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）。我建议熟悉 PEP-8，但不要完全遵从它的指导。它在大多数事情上是正确的，但这里有一些个人选择的空间。这里有一个方便的在线检查器 [here](http://pep8online.com/)，它会发现任何违反 PEP-8 的行为。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 不那么严格，但两个空格是最常见的缩进方式。

JavaScript 最近新增的一项（Ecmascript 5）是 `'use strict'` 指令，它强制执行严格模式。这种模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈建议使用它。要使用它，只需将字符串放在函数或模块的顶部：

```javascript
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {});
```

### 驼峰命名法与下划线

JS 传统上使用驼峰命名法（例如 `processStudentData`）来命名变量，而 Python 根据 PEP-8，在其变量名中使用下划线（例如 `process_student_data`）（参见示例 1-3 和 1-4 的 B 部分）。按照惯例（在 Python 生态系统中，惯例比 JS 更重要），Python 使用大写的驼峰命名法来声明类（参见以下示例），常量使用大写，其他所有内容使用下划线：

```python
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

### 导入模块，包含脚本

在代码中使用其他库，无论是自己的还是第三方的，都是现代编程的基础，这使得直到最近 JavaScript 才有专门的方法来做到这一点这一点更加令人惊讶。^(6) Python 有一个简单的导入系统，总体上运行良好。

JavaScript 方面的好消息是，自 Ecmascript 6 以来，JavaScript 已经解决了这个问题，增加了用于封装模块的 `import` 和 `export` 语句。Ecmascript 6 很快将获得浏览器支持，但截至 2021 年底，为了跨浏览器支持，你需要一个转换器将其转换为 Ecmascript 5，例如 [Babel.js](https://babeljs.io/)。与此同时，尽管已经有很多尝试创建合理的客户端模块系统，但没有一个真正达到临界规模，而且都有点使用不便。目前，我建议使用成熟的 HTML `<script>` 标签来包含脚本。因此，要包含 D3 可视化库，你需要将此标签添加到你的主 HTML 文件中，通常是 `index.html`：

```html
<!DOCTYPE html>
<meta charset="utf-8">
...
  <script src="http://d3js.org/d3.v7.min.js"></script>
```

你可以在 HTML 文件中的任何位置包含脚本，但最佳实践是在 body（div 标签等）部分之后添加脚本。^(7) 注意 `<script>` 标签的顺序很重要。如果一个脚本依赖于某个模块（例如，它使用 D3 库），它的 `<script>` 标签必须放在该模块的标签之后。换句话说，大型库脚本，如 jQuery 和 D3，将首先被包含。

Python 自带“开箱即用”的功能，提供了一套全面的库，涵盖从扩展数据容器（`collections`）到处理 CSV 文件族（`csv`）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入它：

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

这会将模块中的所有变量导入到当前命名空间，这几乎总是一个坏主意。其中一个变量可能会掩盖现有的变量，而且这违背了 Python 的最佳实践，即“显式优于隐式”。这个规则的一个例外是，如果你正在交互式地使用 Python 解释器。在这种有限的情况下，导入库中的所有函数以减少按键次数可能是有意义的；例如，如果进行一些 Python 数学黑客工作，导入所有数学函数（`from math import *`）。

如果你导入一个非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包含：

*   包含导入模块的目录（当前目录）

*   `PYTHOPATH` 变量，包含一个目录列表

*   安装相关的默认路径，使用 `pip` 或 `easy_install` 安装的库通常会放在这里

大型库通常被打包，分成子模块。这些子模块通过点表示法访问：

```python
import matplotlib.pyplot as plt
```

包是通过 `__init__.py` 文件从文件系统构建的，通常是空的，如 示例 1-1 所示。init 文件的存在使得目录对 Python 的导入系统可见。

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

你可以从根目录（即示例 1-1 中的`mypackage`）使用点号表示法访问`sys.path`上的包。`import`的一个特殊情况是包内引用。示例 1-1 中的`test_excel.py`子模块可以绝对和相对地导入`mypackage`包中的子模块：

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

Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将使用点号表示法（例如，`foo.baa`）从导入模块的命名空间中访问它们。这种全局命名空间的模块化被公认为是一件非常好的事情，并且体现了 Python 的一个关键原则：显式语句优于隐式语句。在分析某人的 Python 代码时，你应该能够准确地看到一个类、函数或变量来自何处。同样重要的是，保留命名空间限制了变量冲突或被遮蔽的可能性——随着代码库变大，这是一个潜在的重大问题。

JavaScript 的主要批评之一（也是公正的批评）是它对命名空间约定的处理非常随意。最突出的例子是，在函数外部声明的变量或缺少`var`关键字^(8)的变量是全局的，而不是局限于声明它们的脚本。如果你能处理设置现代模块化 JavaScript 的开销，你就能获得类似 Python 的封装，其中导入和导出变量。虽然保持简单并使用 JavaScript 脚本时，有各种方法可以纠正这种情况，但我使用并推荐的方法是将每个脚本设为一个自调用函数。这使得通过`var`声明的所有变量都是脚本/函数的局部变量，防止它们污染全局命名空间。一个新的 JavaScript [`let`](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var)关键字是块作用域的，几乎总是比`var`更可取。你希望提供给其他脚本的任何对象、函数和变量都可以附加到全局命名空间中的一个对象上。

示例 1-2 演示了一个模块模式。样板头和尾（标记为![1](img/1.png)和![3](img/3.png)）有效地创建了一个封装的模块。这种模式远非模块化 JavaScript 的完美解决方案，但在我所知的范围内，它是 Ecmascript 6 和浏览器专用导入系统成为标准之前的最佳折衷方案。一个明显的缺点是模块是全局命名空间的一部分，这意味着与 Python 不同，不需要显式导入它。

#### 示例 1-2. JavaScript 的模块模式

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

Python 的输出再简单不过了，但版本 3 对`print`语句进行了更改，使其成为一个合适的函数：^(9)

```
#### In Python 2*
print 'Hello World!'

#### In Python 3+
print('Hello World!')
```

你可以通过从`__future__`模块导入来在 Python 2 中使用 Python 3 的 print 函数：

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

#### 示例 1-3. 使用 Python 进行简单数据处理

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

#### 示例 1-4. 使用 JavaScript 进行简单数据处理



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

请注意，整型变量 `id` 被强制转换为字符串，从而允许进行拼接。Python 不执行这种隐式强制转换，因此以这种方式尝试将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数之一来显式转换为字符串形式。

在 示例 1-3 的 A 部分中，输出字符串是使用 C 类型格式化构造的。字符串（`%s`）和整数（`%d`）占位符由一个最终的元组（`%(…)`）提供：

```
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，如下方代码块所示。它使用起来需要多花一点功夫，但这是值得的。日志记录使你能够灵活地将输出定向到文件和/或屏幕，调整日志级别以优先处理某些信息，以及完成许多其他有用的事情。详情请查看[此处](https://docs.python.org/3/howto/logging.html)。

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

你可以设置日志级别，以及输出到文件（而非默认的屏幕）。

### 显著空白与花括号

与 Python 最相关的语法特性是显著空白。像 C 和 JavaScript 这样的语言使用空白是为了可读性，并且可以轻松地压缩成一行，^(10) 而在 Python 中，前导空格用于表示代码块，移除它们会改变代码的含义。维护正确代码对齐所需的额外努力，通过提高可读性得到了充分的补偿——你阅读代码的时间远比编写代码的时间长，而 Python 易于阅读的特性可能是其库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP 8），我个人偏好使用所谓的 *软制表符*，即你的编辑器插入（和删除）多个空格而不是一个制表符。^(11)

在以下代码中，`return` 语句的缩进按惯例必须是四个空格：^(12)

```
def doubler(x):
    return x * 2
#### |<-this spacing is important
```

JavaScript 不关心语句和变量之间的空格数量，它使用花括号来界定代码块，此代码中的两个 doubler 函数是等效的：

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

养成使用文档字符串的习惯是一个很好的做法，尤其是在协作工作时。大多数优秀的 Python 编辑工具集都能理解它们，并且也被像 [*Sphinx*](http://sphinx-doc.org/) 这样的自动文档库所使用。字符串字面量文档字符串可以通过函数或类的 `doc` 属性访问。

### 声明变量，let, var

JavaScript 使用 `let` 或 `var` 来声明变量。一般来说，`let` 几乎总是正确的选择。

严格来说，JS 语句应该以分号结尾，而不是像 Python 那样使用换行符。你会看到省略分号的例子，现代浏览器通常会正确处理。只有少数边缘情况可能需要使用分号（例如，它可能会干扰移除空白的代码压缩器和压缩工具），但总的来说，我发现省略分号所带来的杂乱减少和可读性提高是值得的妥协。

#### 提示

JavaScript 有 *变量提升*，这意味着用 `var` 声明的变量会在任何其他代码之前被处理。这意味着在函数中的任何地方声明它们都等同于在顶部声明它们。这可能导致奇怪的错误和混淆。显式地将 `var` 放在顶部可以避免这个问题，但最好使用现代的 `let` 并进行有作用域的声明。

### 字符串和数字

学生数据中使用的 *name* 字符串（参见示例 1-3 和 1-4 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的父集），^(13) 而在 Python 3 中则被解释为 Unicode（默认为 UTF-8）。^(14)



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

Python 和 JavaScript 数字的优点在于它们易于使用，并且通常能按预期工作。如果你需要更高效的处理，Python 有 *NumPy* 库，它允许对数值类型进行细粒度控制（你将在第 4 章中了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目，你基本上只能使用 64 位浮点数。

### 布尔值

Python 与 JavaScript 和 C 类语言的不同之处在于使用命名的布尔运算符。除此之外，它们的工作方式基本符合预期。下表给出了比较：

| **Python** | `bool` | `True` | `False` | `not` | `and` | `or` |
| --- | --- | --- | --- | --- | --- | --- |
| **JavaScript** | `boolean` | `true` | `false` | `!` | `&&` | `||` |

Python 中大写的 `True` 和 `False` 对任何 JavaScript 开发者来说都是一个明显的陷阱，反之亦然，但任何不错的语法高亮工具都应该能捕捉到这一点，你的代码检查工具也应该如此。

Python 和 JavaScript 的 `and`/`or` 表达式并不总是返回布尔值 true 或 false，而是返回其中一个参数的结果，当然该结果可能是一个布尔值。表 1-1 展示了这是如何工作的，使用 Python 进行演示。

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

粗略地说，JavaScript 的 `对象` 可以像 Python 的 `字典` 一样使用，而 Python 的 `列表` 则像 JavaScript 的数组。Python 还有一个元组容器，其功能类似于不可变列表。以下是一些示例：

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

如示例 1-3 和 1-4 的 A 部分所示，虽然 Python 的 `dict` 键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符（即不包含空格和破折号等特殊字符）时省略引号。因此，在我们的 `studentData` 对象中，JS 会隐式地将属性 `'name'` 转换为字符串形式。

学生数据的声明看起来几乎相同，并且在实践中，使用方式也几乎相同。需要注意的关键区别是，虽然 JS `studentData` 中花括号括起来的容器看起来像 Python 的 `dict`，但它们实际上是 JS [对象](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)的简写声明，这是一种有些不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要数据容器，而在这里，JS 对象的功能与 Python 开发者所期望的非常相似。事实上，如以下代码所示，我们获得了点表示法和键字符串访问的双重优势，前者在适用时更受青睐（键包含空格或破折号时需要带引号的字符串）：

```
var foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5，与 Python 相同
```

值得注意的是，尽管 JavaScript 对象可以像 Python 字典一样使用，但它们远不止是容器（除了字符串和数字等原始类型，JavaScript 中几乎一切都是对象）。^(17) 但在你看到的大多数数据可视化示例中，它们的使用方式与 Python `dict` 非常相似。

表 1-2 转换了基本的列表操作。

表 1-2. 列表和数组

| JavaScript 数组 (`a`) | Python 列表 (`l`) |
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

JS 有一种定义函数的替代方式，称为 *函数表达式*，你可能会在示例中看到：

```
let processStudentData = function( ...){
```

现在有一种更简短的形式，正变得越来越流行：

```
let processStudentData = ( ...) => {
```

这些差异很微妙，目前无需担心。^(18)

函数参数是 Python 的处理比 JavaScript 复杂得多的一个领域。正如你在 `process_student_data`（示例 1-3 的 B 部分）中看到的，Python 允许为参数设置默认值。在 JavaScript 中，函数调用中未使用的所有参数都被声明为 *undefined*。

直到最近，为了给这些参数设置默认值，我们必须执行一个相当 hacky 的条件（三元）表达式。你可能会在旧的库或代码示例中看到这一点：

```
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    ...
```

对 JavaScript 开发者来说的好消息是，基于 Ecmascript 6 的最新 JavaScript 版本允许类似 Python 的[默认参数](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/default_parameters)：

```
function processStudentData(data, passThreshold=60,
  meritThreshold=75){
...
```

### 迭代：for 循环和函数式替代方案

示例 1-3 和 1-4 的 C 部分展示了我们的第一个主要分歧，展示了 JavaScript 的函数式能力。

Python 的 `for` 循环简单、直观，并且对任何迭代器（如数组和 `dict`）都有效。`dict` 的一个陷阱是标准迭代是按键进行的，而不是按项。例如：



```
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
#### outputs 'a' 'b'
```

要遍历键值对，可以使用`dict`的`items`方法，如下所示：

```
for x in foo.items():
    print(x)
#### outputs key-value tuples ('a', 3) ('b' 2)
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
#### outputs 1, 2, 3
```

JavaScript 的`for .. in`返回的是数组元素的索引，而不是元素本身。更糟糕的是，对于 Python 程序员来说，迭代顺序是不保证的，所以索引可能以非连续的顺序返回。

在 Python 和 JavaScript 的`for`循环之间切换几乎不是无缝的，需要你时刻保持警惕。好消息是，如今你几乎不需要使用 JavaScript 的`for`循环。事实上，我几乎从未发现有这个必要。这是因为 JavaScript 最近获得了一些非常强大的、一等公民的函数式能力，它们比 Python 具有更强的表达力，更少混淆，一旦你习惯了它们，很快就会变得不可或缺。^(19)

示例 1-4 中的 C 部分演示了`forEach()`，这是现代 JavaScript 数组可用的*函数式*方法之一。^(20) `forEach()`遍历数组的元素，依次将它们传递给在第一个参数中定义的匿名回调函数进行处理。这些函数式方法的真正表达力来自于链式调用（如`map`、`filter`等），但我们已经拥有了更清晰、更优雅的迭代方式，没有了旧式循环中笨拙的簿记工作。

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
// out: o.a = 3, o.b = 2, o.c = 4
```

虽然 JavaScript 数组有一组原生的函数式迭代器方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但`Object`——作为伪字典——却没有。好消息是`Object`类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用`entries`方法遍历键值对：

```
var obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`); 
}
// out: a: 3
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
    // execute if expression === value1
    break; // optional end expression
  case value2:
    //...
  default:
    // if other matches fail
```

### 文件输入与输出

基于浏览器的 JavaScript 没有真正的文件输入与输出（I/O）等价物，但 Python 的文件 I/O 非常简单：

```
#### READING A FILE
f = open("data.txt") # open file for reading

for line in f: # iterate over file lines
    print(line)

lines = f.readlines() # grab all lines in file into array
data = f.read() # read all of file as single string

#### WRITING TO A FILE
f = open("data.txt", 'w')
#### use 'w' to write, 'a' to append to file
f.write("this will be written as a line to the file")
f.close() # explicitly close the file
```

一个非常推荐的最佳实践是在打开文件时使用 Python 的`with`、`as`上下文管理器。这确保了在离开代码块时文件会自动关闭，本质上为`try`、`except`、`finally`块提供了语法糖。以下是使用`with`、`as`打开文件的方法：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 确实有一个大致类似的`fetch`方法，用于根据 URL 从网络获取资源。因此，要从网站服务器的*static/data*目录获取数据集，你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
  console.log(response.json())
})
Out:
[{name: 'Albert Einstein', category: 'Physics'...
```

[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)在 Mozilla 上有详尽的文档。

### 类与原型

可能是造成比其他任何主题更多困惑的原因，是 JavaScript 选择原型而非经典类作为其主要的面向对象编程（OOP）元素。我已经开始欣赏原型的概念，如果不是它的 JavaScript 实现的话，本可以更清晰。然而，一旦你掌握了基本原理，你可能会发现它实际上比经典的 OOP 范式更能代表我们作为程序员所做的大部分工作。

我记得，当我第一次开始涉足像 C++这样的更高级语言时，我迷上了 OOP 的承诺，特别是基于类的继承。多态性风靡一时，`Shape`类被子类化为矩形和椭圆，而这些又被子类化为更专业的正方形和圆形。

没过多久我就意识到，教科书中发现的清晰的类划分在实际编程中很少见，试图平衡通用和特定的 API 很快就会变得困难。在这个意义上，我发现组合和混入作为编程概念比试图扩展子类化更有用，并且经常通过使用函数式编程技术来避免所有这些，特别是在 JavaScript 中。尽管如此，类/原型的区别是两种语言之间一个明显的区别，你对其细微差别理解得越多，你的代码就写得越好。^(21)

Python 的类相当简单，和语言的大部分一样，易于使用。如今我倾向于将它们视为一种方便的方式来封装数据并提供便捷的 API，很少将子类化扩展到超过一代。这里有一个简单的例子：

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
print(groucho) # or groucho.print_details()
Out:
Citizen Groucho M. from Freedonia
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-1)

Python 类有许多双下划线的特殊方法，`__init__`是最常见的，在创建类实例时被调用。所有实例方法都有一个显式的第一个参数`self`（你可以将其命名为其他名称，但这是一个非常糟糕的主意），它引用实例本身。在这个例子中，我们用它来设置`name`和`country`属性。



![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-2)

你可以重写类的字符串方法，该方法在对实例调用`print`函数时使用。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-3)

创建一个新的`Citizen`实例，用姓名和国家进行初始化。

Python 遵循一种相当经典的类继承模式。它易于实现，这可能就是为什么 Python 程序员大量使用它的原因。让我们自定义`Citizen`类，创建一个（诺贝尔奖）`Winner`类，增加几个额外的属性：

```python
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

我们希望重用超类`Citizen`的`__init__`方法，将这个`Winner`实例作为`self`传入。`super`方法从其第一个参数开始，沿继承树向上一级，将第二个参数作为实例传递给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最佳文章是 Reginald Braithwaite 的[“OOP, JavaScript, and so-called Classes”](http://raganwald.com/2015/05/11/javascript-classes.html)。这段引文对类和原型之间区别的总结，是我见过的最精炼的：

> 原型与类之间的区别，类似于样板房与房屋蓝图之间的区别。

当你实例化一个 C++或 Python 类时，会遵循一个蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从零开始，构建一个漂亮、全新的类实例。

而使用 JavaScript 原型，你从一个带有房间（方法）的样板房（对象）开始。如果你想有一个新的客厅，你可以用颜色更好的东西替换旧的。如果你想有一个新的温室，那就建一个扩展部分。但你不是从蓝图开始从头构建，而是调整和扩展现有的对象。

在了解了这些必要的理论，并记住对象继承虽然有用但在数据可视化中并非无处不在之后，让我们来看一个简单的 JavaScript 原型对象，见示例 1-5。

##### 示例 1-5\. 一个简单的 JavaScript 对象

```javascript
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

这个函数本质上是一个初始化器，由`new`操作符调用。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-2)

`this`是对函数*调用上下文*的隐式引用。目前，它的行为符合预期，尽管它看起来有点像 Python 的`self`，但两者有很大不同，我们稍后会看到。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-3)

这里指定的方法将覆盖继承链上的任何原型方法，并被任何从`Citizen`派生的对象继承。

![4](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-4)

`new`用于创建一个新对象，将其原型设置为`Citizen`构造函数的原型，然后在新对象上调用`Citizen`构造函数。

JavaScript 最近获得了一些[语法糖](https://en.wikipedia.org/wiki/Syntactic_sugar)，允许声明类。这本质上是将基于对象的形式（见示例 1-5）包装成对来自`class`语言（如`Java`和`C#`）的程序员更熟悉的形式。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并未真正流行起来，在一定程度上被强调可重用组件的新框架（如 React、Vue、Svelte）所取代。以下是我们如何实现示例 1-5 中所示的*Citizen* `Object`：

```javascript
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

我包含了示例 1-5，它展示了 JavaScript 对象实例化中的`new`，因为你会经常遇到它的使用。但这种语法已经有点笨拙，当你尝试做继承时会变得更糟。Ecmascript 5 引入了`Object.create`方法，这是一种创建对象和实现继承的更好方式。我建议在你自己的代码中使用它，但`new`可能会在一些第三方库中出现。

让我们使用`Object.create`来创建一个`Citizen`及其继承者`Winner`。需要强调的是，JavaScript 有很多种方法可以做到这一点，但示例 1-6 展示了我找到的最简洁的方法，也是我个人的模式。

##### 示例 1-6\. 使用 Object.create 进行原型继承

```javascript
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

`Citizen`现在是一个对象，而不是构造函数。可以将其视为任何新建筑（如`Winner`）的基础房屋。

重申一下，原型继承在 JavaScript 数据可视化中并不常见，尤其是对于强调声明式和函数式模式的巨头 D3，它使用*原始的*、未封装的数据在网页上留下印记。

这个棘手的类/原型比较结束了关于基本语法差异的这一节。现在让我们看看在 Python 和 JS 的数据可视化工作中常见的一些模式。

## 实践中的差异

JS 和 Python 之间的语法差异很重要，但值得庆幸的是，它们的语法相似性更为突出。命令式编程的核心部分——循环、条件、数据声明和操作——大体相同。在数据处理和数据可视化这个专门领域尤其如此，因为这些语言的一等函数允许使用常见的惯用法。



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

JavaScript 的列表方法，如`forEach`以及函数式的`map`、`reduce`和`filter`，会将迭代的项目及其索引提供给回调函数：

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

Python 最有用的“内置电池”之一是`collections`模块。它提供了一些专门的容器数据类型来扩展 Python 的标准集合。它有一个`deque`，提供了一个类似列表的容器，支持在两端快速追加和弹出；一个`OrderedDict`，它记住条目添加的顺序；一个`defaultdict`，它提供了一个工厂函数来设置字典的默认值；以及一个用于计算可哈希对象的`Counter`容器等等。我发现自己经常使用后三个。这里有几个例子：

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

Underscore 可能是继无处不在的 jQuery 之后最受欢迎的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了一大堆函数式编程工具。使用 underscore 最简单的方法是使用内容分发网络（CDN）远程加载它（这些加载将被你的浏览器缓存，使常见库的使用非常高效），如下所示：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/
             underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 有大量有用的函数。例如，有一个`countBy`方法，其用途与刚才讨论的 Python 的`collections`计数器相同：

```javascript
var items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items) 
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO14-1)

现在你明白为什么这个库叫 underscore 了。

正如我们现在将看到的，现代 JavaScript 中包含原生函数方法（`map`、`reduce`、`filter`）和用于数组的`forEach`迭代器，使得 underscore 变得不那么不可或缺，但它仍然有一些很棒的工具来增强原生 JS。通过一点链式调用，你可以生成极其简洁但功能非常强大的代码。Underscore 是我进入 JavaScript 函数式编程的敲门砖，这些惯用法至今仍然令人着迷。在这里查看 underscore 的工具库[here](http://underscorejs.org/)。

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

我们的早晨时间数组的数组（[[44, 34, 56, 31], [33…]]）需要被*扁平化*成一个单一的数字数组。

### 函数式数组方法和列表推导式

自从 Ecmascript 5 为 JavaScript 数组添加了函数式方法以来，我发现自己使用 underscore 的次数大大减少了。我想从那以后我就没用过传统的`for`循环了，考虑到 JS `for`循环的丑陋，这是一件非常好的事情。



一旦你习惯了以函数式方式处理数组，就很难再考虑回到过去。结合 JavaScript 的匿名函数，它能实现非常流畅、富有表现力的编程。这也是方法链显得非常自然的一个领域。让我们看一个高度人为构造的例子：

```
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 }) 
  .map(function(o){ return o * o}) 
  .reduce(function(total, current){return total + next}); 

console.log('Sum of the odd squares is ' + sum);
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-1)

过滤列表以获取奇数（即，对模（`%`）2 运算返回`1`）。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-2)

`map`通过将函数应用于每个成员来生成一个新列表（即，`[1, 3, 5…]` → `[1, 9, 25…]`）。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-3)

`reduce`按顺序处理映射后的结果列表，提供当前（在此例中为求和后的）值（`total`）和项目值（`next`）。默认情况下，第一个参数（`total`）的初始值为 0。

Python 强大的列表推导式可以轻松模拟前面的例子：

```
nums = range(10) 

odd_squares = [x * x for x in nums if x%2] 
sum(odd_squares) 
Out:
165
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-1)

Python 有一个方便的内置`range`函数，它也可以接受起始值、结束值和步长（例如，`range(2, 8, 2)` → `[2, 4, 6]`）。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-2)

`if`条件测试`x`是否为奇数，任何通过此过滤器的数字都会被平方并插入列表。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-3)

Python 还有一个内置且常用的`sum`语句。

#### 提示

Python 的列表推导式可以使用递归控制结构，例如对迭代项应用第二个`for`/`if`表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用它。即使是简单的列表推导式也不够直观，尽管它吸引了我们所有人内心的极客黑客，但你冒着创建难以理解的代码的风险。

Python 的列表推导式非常适合基本的过滤和映射。它们确实缺乏 JavaScript 匿名函数的便利性（匿名函数是功能齐全的，有自己的作用域、控制块、异常处理等），但也存在反对使用匿名函数的论点。例如，它们不可重用，而且由于没有名称，使得跟踪异常和调试变得困难。参见[此处](http://bit.ly/1Yxkej3)了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，将用于设置 DOM 属性和属性的小型、一次性匿名函数替换为命名函数将过于繁琐，并且只会增加样板代码。

Python 确实有函数式 lambda 表达式，我们将在下一节中介绍，但为了在 Python 中进行完整的函数式处理（出于必要）和在 JavaScript 中进行最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方例子，命名函数是一种人为的安排——但请注意，它们增加了列表推导式的一目了然的可读性，随着你的函数变得越来越复杂，这一点变得更为重要。

```
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的安排也可以提高可读性并促进 DRY 代码：^(24)

```
var isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

### 使用 Python Lambda 的 Map、Reduce 和 Filter

尽管 Python 缺乏匿名函数，但它确实有 *lambda*，它们是接受参数的无名表达式。虽然缺乏 JavaScript 匿名函数的花哨功能，但它们是 Python 函数式编程库的强大补充，特别是当与它的函数式方法结合使用时。

### 注意

Python 的函数式内置函数（`map`、`reduce`、`filter` 方法和 lambda 表达式）有着坎坷的过去。Python 的创建者想将它们从语言中移除，这已不是什么秘密。反对的呼声导致它们被勉强保留下来。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。而且鉴于 JavaScript 强烈的函数式强调，它们是利用在该语言中获得的技能的好方法。

Python 的 lambda 接受多个参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数非常相似，只是精简到最基本的部分，并且具有隐式返回。以下示例展示了在函数式编程中使用的几个 lambda：

```
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq) 
Out:
165
```

![1](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO18-1)

这里，`reduce`方法向 lambda 提供了两个参数，lambda 使用它们返回冒号后的表达式。

### JavaScript 闭包和模块模式

JavaScript 中的一个关键概念是 *闭包*，它本质上是一个嵌套函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后*保持存活*。闭包允许多种非常有用的编程模式，并且是该语言的一个常见特性。

让我们看看可能是闭包最常见的用法，也是我们已经在模块模式（示例 1-2）中看到利用过的一种：暴露有限的 API，同时能够访问本质上是私有的成员变量。

闭包的一个简单例子是这个小计数器：

```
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

`add`函数可以访问本质上是私有的外部作用域变量`count`和`inc`。

![2](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-2)

这返回一个带有闭包变量`count`（0）和`inc`（2）的`add`函数。

![3](img/#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-3)

调用`inc2`会调用`add`，更新*闭合的*`count`变量。

我们可以扩展`Counter`以添加一个小的 API。这种技术是 JavaScript 模块和许多简单库的基础，特别是在使用基于脚本的 JavaScript 时^(25)。本质上，它有选择地暴露公共方法，同时隐藏私有方法和变量，这在编程界通常被视为良好的实践：

```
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

Python 也有闭包，但它们的使用远不如 JavaScript 的广泛，这或许是因为一些虽然可以克服但会导致代码略显笨拙的怪癖。为了演示，示例 1-7 尝试复制前面的 JavaScript 计数器。

#### 示例 1-7. Python 计数器闭包的首次尝试

```python
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

如果你用 `get_counter` 创建一个计数器（示例 1-7）并尝试运行它，你会得到一个 `UnboundLocalError`：

```python
cntr = get_counter(2)
cntr()
Out:
...
UnboundLocalError: local variable 'count' referenced before
assignment
```

有趣的是，尽管我们可以在 `add` 函数内读取 `count` 的值（注释掉 `count += inc` 这行试试），但尝试修改它会抛出错误。这是因为在 Python 中，尝试给某个变量赋值会假定它是局部作用域的。`add` 函数内没有名为 `count` 的局部变量，因此会抛出错误。

在 Python 3 中，我们可以通过使用 `nonlocal` 关键字来告诉 Python `count` 处于非局部作用域，从而绕过 示例 1-7 中的错误：

```python
...
def add():
    nonlocal count
    count += inc
...
```

如果你必须使用 Python 2+（请尝试升级），我们可以使用一个小字典技巧来允许修改闭包变量：

```python
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

这个*技巧*之所以有效，是因为我们不是给 `vars` 赋一个新值，而是修改一个现有的容器，即使它不在局部作用域内，这也是完全有效的。

如你所见，只要稍加努力，JavaScript 开发者就能将他们的闭包技能迁移到 Python。用例是相似的，但 Python 作为一种更丰富的语言，内置了许多有用的工具，对于相同的问题有更多的选择。闭包最常见的用途可能是在 Python 的装饰器中。

*装饰器*本质上是函数包装器，它们在不改变函数本身的情况下扩展函数的实用性。这是一个相对高级的概念，但你可以在 [The Code Ship 网站](http://thecodeship.com/patterns/guide-to-python-function-decorators/)上找到一个用户友好的介绍。

### That 就是 This

你会经常看到的一个 JavaScript 技巧是闭包和难以捉摸的 `this` 关键字的结果。如果你希望在子函数中引用外部作用域的 `this`，你必须使用一个代理，因为子函数的 `this` 会根据上下文绑定。惯例是使用 `that` 来指代 `this`。代码比解释更清晰：

```javascript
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

作为方便的参考指南，图 1-2 到 1-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

![dvpj 0202](img/dvpj_0202.png)

### 图 1-2. 一些基本语法

![dvpj 0203](img/dvpj_0203.png)

### 图 1-3. 布尔值

![dvpj 0204](img/dvpj_0204.png)

### 图 1-4. 循环和迭代

![dvpj 0205](img/dvpj_0205.png)

### 图 1-5. 条件语句

![dvpj 0206](img/dvpj_0206.png)

### 图 1-6. 容器

![dvpj 0207](img/dvpj_0207.png)

### 图 1-7. 类和原型

## 总结

我希望本章已经表明，JavaScript 和 Python 有很多共同的语法，并且其中一种语言的大多数常见惯用法和模式都可以在另一种语言中轻松表达。编程的核心部分——迭代、条件语句和基本数据操作——在这两种语言中都很简单，函数的转换也很直接。如果你能胜任其中一种语言的编程，那么入门另一种语言的门槛就很低。这就是这些简单脚本语言的巨大吸引力，它们有很多共同的渊源。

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

^(9) 这是一件好事，原因在 [PEP 3105](https://www.python.org/dev/peps/pep-3105/) 中有概述。

^(10) 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。

^(11) 软制表符与硬制表符的争论引发了争议，热度高而收效甚微。*PEP 8* 规定使用空格，这对我来说已经足够好了。

^(12) 可以是两个甚至三个空格，但这个数字在整个模块中必须保持一致。

^(13) JavaScript 使用 UTF-16 这个相当合理的假设一直是许多 bug 带来的痛苦的根源。请参阅[此处](https://mathiasbynens.be/notes/javascript-encoding)了解一个有趣的分析。

^(14) Python 3 中对 Unicode 字符串的更改是一个重大变化。考虑到 Unicode 编解码时常伴随的困惑，值得[阅读一些相关内容](https://docs.python.org/3/howto/unicode.html)。Python 2 使用的是字节字符串。



^(15) `parseInt` 的功能远不止四舍五入。例如，`parseInt("12.5px")` 会返回 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个可选的 `radix` 参数来指定转换的基数。具体细节请参阅[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)。

^(16) 由于 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（例如常用的 64 位）可能会导致整数不连续。更多信息请参阅[此处](http://www.2ality.com/2012/07/large-integers.html)。

^(17) 这使得遍历其属性比预期的要复杂一些。更多细节请参阅[此处](http://stackoverflow.com/questions/8312459/iterate-through-object-properties)。

^(18) 对于好奇的读者，[这里](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/)有一个很好的总结。

^(19) 这是 JavaScript 完胜 Python 的一个领域，也让我们许多人希望 Python 能有类似的功能。

^(20) 随 Ecmascript 5 添加，并在所有现代浏览器中可用。

^(21) 我曾向一位才华横溢的程序员朋友提到，我面临着向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这很有道理，许多 JS 开发者确实通过以一种*类*的方式使用原型来提高生产力，绕过边缘情况。

^(22) 这是使用 Ecmascript 5 的 `'use strict;'` 指令的另一个原因，它可以提醒注意此类错误。

^(23) 出于性能考虑，这是我个人的选择。

^(24) 不要重复自己（DRY）是一个可靠的编码规范。

^(25) 现代 JavaScript 拥有正规的模块，可以导入和导出封装的变量。使用这些模块会有一些开销，因为它们目前需要一个构建阶段来为浏览器做好准备。

# 第 2 章. 使用 Python 读写数据

任何数据可视化者的基本技能之一就是移动数据的能力。无论你的数据是在 SQL 数据库、逗号分隔值（CSV）文件中，还是在某种更晦涩的形式中，你都应该能够轻松地读取数据、转换它，并在需要时将其写入更方便的形式。Python 的一个巨大优势就是它使得以这种方式操作数据变得非常容易。本章的重点是让你快速掌握我们数据可视化工具链的这一基本方面。

本章既是教程也是参考，其中的部分内容将在后面的章节中被引用。如果你了解读写 Python 数据的基础知识，你可以选择性地阅读本章的某些部分作为复习。

## 轻松上手

我记得当我刚开始编程时（使用像 C 这样的低级语言），数据操作是多么笨拙。从文件读取和写入文件是样板代码、手工拼凑的变通方法等的恼人混合体。从数据库读取同样困难，至于序列化数据，那些记忆仍然令人痛苦。发现 Python 就像呼吸到新鲜空气。它不是速度怪兽，但打开文件几乎可以像它可能做到的那样简单：

```python
file = open('data.txt')
```

那时，Python 使得从文件读取和写入文件变得异常轻松，其强大的字符串处理使得解析这些文件中的数据也同样容易。它甚至有一个名为 `Pickle` 的惊人模块，可以序列化几乎任何 Python 对象。

在随后的几年里，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准）变得同样容易。还有一些优秀的库用于与 SQL 数据库交互，例如我强烈推荐的 `SQLAlchemy`。较新的 NoSQL 数据库也得到了很好的支持。MongoDB 是这些较新的基于文档的数据库中最流行的一种，而 Python 的 `pymongo` 库（本章稍后将演示）使得与之交互变得相对轻松。

## 传递数据

演示如何使用关键数据存储库的一个好方法是在它们之间传递一个单一的数据包，边传递边读写。这将让我们有机会看到数据可视化者使用的关键数据格式和数据库的实际运作。

我们将要传递的数据可能是网络可视化中最常用的，一个类似字典的对象列表（参见示例 2-1）。这个数据集以 [JSON](https://en.wikipedia.org/wiki/JSON) 形式传输到浏览器，正如我们将看到的，它很容易从 Python 字典转换而来。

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

我们将从示例 2-1 中显示的 Python 列表创建一个 CSV 文件开始，作为读取（打开）和写入系统文件的演示。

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

使用 Python 的 `with` 语句来保证在离开代码块或发生任何异常时关闭文件。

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

### CSV、TSV 与行列数据格式

逗号分隔值（CSV）或其制表符分隔的近亲（TSV）可能是最普遍的基于文件的数据格式。作为数据可视化者，这些通常是你将收到的、可以施展魔法的数据形式。能够读写 CSV 文件及其各种奇特的变体（例如使用管道符或分号分隔，或使用`*`代替标准双引号的文件）是一项基本技能；Python 的`csv`模块几乎能完成所有繁重的工作。让我们通过读写我们的`nobel_winners`数据来检验它的能力：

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

将我们的`nobel_winners`数据（参见示例 2-1）写入 CSV 文件是一件相当简单的事情。`csv`模块有一个专用的`DictWriter`类，可以将我们的字典转换为 CSV 行。我们需要做的唯一显式簿记工作是使用字典的键作为字段（即“category, name, nationality, sex”）向 CSV 文件写入标题行：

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

你需要明确告诉写入器使用哪些`fieldnames`（在本例中是`'category'`、`'name'`等键）。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-2)

我们将按字母顺序对 CSV 标题字段进行排序以提高可读性。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-3)

写入 CSV 文件的标题行（“category,name,…”）。

你可能读取 CSV 文件的频率会高于写入它们。^(1) 让我们读回刚刚写入的*nobel_winners.csv*文件。

如果你只想将`csv`用作一个卓越且高度可适应的文件行读取器，几行代码就能生成一个便捷的迭代器，它可以将 CSV 行作为字符串列表提供给你：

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

遍历`reader`对象，逐行读取文件内容。

请注意，数字是以字符串形式读取的。如果你想对它们进行数值操作，需要将任何数字列转换为相应的类型，在本例中是整数年份。

一种更方便地处理 CSV 数据的方法是将行转换为 Python 字典。这种*记录*形式也是我们用作转换目标的形式（一个`dict`的`list`）。`csv`模块有一个方便的`DictReader`正是为此目的而设计：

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

如输出所示，我们只需要将`dict`中的年份属性转换为整数，就能使`nobel_winners`符合本章的目标数据（示例 2-1），如下所示：

```
for w in nobel_winners:
    w['year'] = int(w['year'])
```

`csv`读取器不会从你的文件中推断数据类型，而是将所有内容解释为字符串。Pandas，Python 卓越的数据处理库，会尝试猜测数据列的正确类型，通常能成功。我们将在后面专门的 Pandas 章节中看到它的实际应用。

`csv`模块有一些有用的参数来帮助解析 CSV 家族的成员：

`dialect`

默认为`'excel'`；指定一组特定于方言的参数。`excel-tab`是有时使用的替代方案。

`delimiter`

文件通常是逗号分隔的，但它们也可以使用`|`、`:`或`' '`代替。

`quotechar`

默认使用双引号，但你偶尔会发现使用`|`或`` ` ``代替。

你可以在[在线 Python 文档](https://docs.python.org/3/library/csv.html#csv-fmt-params)中找到`csv`参数的完整集合。

现在我们已经成功使用`csv`模块写入和读取了目标数据，让我们将 CSV 派生的`nobel_winners`字典传递给`json`模块。

### JSON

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

对于字符串、整数和浮点数等数据原语，Python 字典可以很容易地使用`json`模块保存（或*转储*，用 JSON 术语来说）到 JSON 文件中。`dump`方法接受一个 Python 容器和一个文件指针，将前者保存到后者：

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

请注意，与我们的 CSV 文件转换不同，年份列的整数类型得以保留。

`json`模块有`loads`和`dumps`方法，它们是文件访问方法的对应物，用于将 JSON 字符串加载到 Python 容器中，以及将 Python 容器转储为 JSON 字符串。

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



当序列化字符串或数字等简单数据类型时，默认的`json`编码器和解码器就足够了。但对于日期等更专业的数据，你需要自行进行编码和解码。这并不像听起来那么难，并且很快就会成为常规操作。让我们首先看看如何将 Python 的[`datetime`s](https://docs.python.org/3/library/datetime.html#datetime-objects)编码为合理的 JSON 字符串。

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

测试对象是否为`datetime`类型，如果是，则返回任何日期或日期时间的`isoformat`格式（例如，*2021-11-16T16:41:14.650802*）。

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

`datetime.datetime`包中著名的`strptime`方法非常适合将已知格式的时间字符串转换为 Python `datetime`实例：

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

因此，要将已知格式的日期字段转换为`datetime`对象以用于字典列表`data`，你可以这样做：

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

### SQL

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

启动 SQLAlchemy 会话时，你需要做的第一件事是创建一个数据库引擎。此引擎将与相关数据库建立连接，并执行 SQLAlchemy 生成的通用 SQL 指令和返回的数据所需的任何转换。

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



SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用更新的声明式风格，除非有充分的理由需要采用更底层、更精细的控制。本质上，通过声明式映射，你从一个基类派生出你的 Python SQL 表类，SQLAlchemy 会内省它们的结构和关系。更多详情请参阅 [SQLAlchemy](http://bit.ly/1tu8qlU)。

## 定义数据库表

我们首先使用 `declarative_base` 创建一个 `Base` 类。这个基类将用于创建表类，SQLAlchemy 将根据这些表类创建数据库的表结构。你可以使用这些表类以相当 Pythonic 的方式与数据库交互：

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数 SQL 库要求你正式定义表结构。这与 MongoDB 等无模式的 NoSQL 变体形成对比。我们将在本章稍后介绍 Dataset 库，它支持无模式的 SQL。

使用这个 `Base`，我们定义我们的各种表——在我们的例子中，是一个单独的 `Winner` 表。示例 2-3 展示了如何派生 `Base` 并使用 SQLAlchemy 的数据类型来定义表结构。注意 `__tablename__` 成员，它将用于命名 SQL 表并作为检索它的关键字，以及可选的自定义 `__repr__` 方法，它将在打印表行时使用。

### 示例 2-3. 定义一个 SQL 数据库表

```python
from sqlalchemy import Column, Integer, String, Enum
#### ...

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

在 示例 2-3 中声明了我们的 `Base` 子类后，我们将其 `metadata` 的 `create_all` 方法与我们的数据库引擎一起提供，以创建我们的数据库。^(5) 因为我们在创建引擎时将 `echo` 参数设置为 `True`，我们可以在命令行中看到 SQLAlchemy 生成的 SQL 指令：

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

随着新的 `winners` 表被声明，我们可以开始向其中添加获奖者实例。

## 使用会话添加实例

现在我们已经创建了数据库，我们需要一个会话来进行交互：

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

#### 提示

尽可能少地使用提交，让 SQLAlchemy 在幕后施展其魔力。当你提交时，你的各种数据库操作应该由 SQLAlchemy 汇总并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你应该尽可能限制它，充分利用 SQLAlchemy 的记账能力。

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

现在我们已经将 `nobel_winners` 数据提交到数据库，让我们看看我们可以用它做什么，以及如何重新创建 示例 2-1 中的目标列表。

## 查询数据库

要访问数据，你使用 `session` 的 `query` 方法，其结果可以被过滤、分组和交集，允许完整的标准 SQL 数据检索范围。你可以在 [SQLAlchemy 文档](http://docs.sqlalchemy.org/en/rel_1_0/orm/query.html) 中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

首先，让我们计算获奖者表中的行数：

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

`filter_by` 使用关键字表达式；其 SQL 表达式对应物是 `filter`——例如，`filter(Winner.nationality == 'Swiss')`。

现在让我们获取所有非瑞士的物理学获奖者：

```python
result = session.query(Winner).filter(\
             Winner.category == 'Physics', \
             Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是根据 ID 号获取一行的方法：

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

要重建我们的目标列表需要一点努力，将会话查询返回的 `Winner` 对象转换为 Python `dict`。让我们编写一个小函数，从 SQLAlchemy 类创建一个 `dict`。我们将使用一点表内省来获取列标签（参见 示例 2-4）。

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

在本节中，我们处理的是一个单独的 winners 表，没有任何外键或与其他表的关系，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时，提供了与使用隐式连接进行基本查询相同级别的便利性，方法是向 `query` 方法提供多个表类，或显式使用查询的 `join` 方法。更多详情请查看 [SQLAlchemy 文档中的示例](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html#querying-with-joins)。

## 使用 Dataset 更轻松地处理 SQL

我最近发现自己经常使用的一个库是 [Dataset](https://dataset.readthedocs.org/en/latest/)，这是一个旨在使处理 SQL 数据库比现有的强大工具（如 SQLAlchemy）更简单、更 Python 化的模块。^(6) Dataset 试图提供与使用无模式 NoSQL 数据库（如 MongoDB）时相同的便利程度，它移除了许多传统库所要求的正式样板代码，例如模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并可以利用这个一流库的强大功能、健壮性和成熟度。让我们看看它如何处理读取和写入我们的目标数据集（来自示例 2-1）。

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

请注意，Dataset 的 `find` 方法返回的实例是 `OrderedDict`。这些有用的容器是 Python `dict` 类的扩展，其行为与字典完全一样，只是它们记住项目插入的顺序，这意味着你可以保证迭代结果、弹出最后插入的项目等等。这是一个非常方便的附加功能。

#### 提示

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

获奖者已被正确插入，并且他们的插入顺序由 `OrderedDict` 保留。

Dataset 非常适合基本的 SQL 工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你使用 `query` 方法深入到 SQLAlchemy 的核心 API。

现在我们已经介绍了使用 SQL 数据库的基础知识，让我们看看 Python 如何使处理最流行的 NoSQL 数据库同样轻松。

### MongoDB

像 MongoDB 这样的以文档为中心的数据存储为数据处理者提供了很多便利。与所有工具一样，NoSQL 数据库有好的和坏的用例。如果你的数据已经过精炼和处理，并且不预计需要基于优化表连接的 SQL 强大查询语言，那么 MongoDB 最初可能更容易使用。MongoDB 特别适合网络数据可视化，因为它使用二进制 JSON (BSON) 作为其数据格式。BSON 是 JSON 的扩展，可以处理二进制数据和 `datetime` 对象，并且与 JavaScript 配合得非常好。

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



### 与 Python 一起读写数据

```
from pymongo import MongoClient

client = MongoClient() 
db = client.nobel_prize 
coll = db.winners 
```

![1](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-1)

创建一个 `MongoClient`，使用默认的主机和端口。

![2](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-2)

创建或访问 `nobel_prize` 数据库。

![3](img/#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-3)

如果 `winners` 集合存在，则检索它；否则（如本例所示），创建它。

MongoDB 数据库默认运行在 `localhost` 端口 `27017` 上，但也可以位于网络上的任何位置。它们还接受可选的用户名和密码。示例 2-5 展示了如何创建一个简单的实用函数来访问我们的数据库，并设置了标准默认值。

#### 示例 2-5. 访问 MongoDB 数据库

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

#### 提示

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

作为最后的测试，让我们将我们新的 `winners` 集合转换回一个 Python 字典列表。我们将为此任务创建一个实用函数：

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

MongoDB 的无模式数据库非常适合在个人工作或小型团队中进行快速原型设计。特别是在大型代码库中，可能会出现一个节点，此时正式的模式成为有用的参考和健全性检查；当你选择数据模型时，文档形式易于适应是一个额外的好处。能够将 Python 字典作为查询传递给 PyMongo 以及访问客户端生成的 `ObjectId` 是另外一些便利。

我们现在已经将 示例 2-1 中的 `nobel_winners` 数据通过了所有必需的文件格式和数据库。在总结之前，让我们考虑处理日期和时间的特殊情况。

### 处理日期、时间和复杂数据

能够舒适地处理日期和时间是数据可视化工作的基础，但也可能相当棘手。有许多方法可以将日期或日期时间表示为字符串，每种方法都需要单独的编码或解码。因此，在你自己的工作中最好确定一种格式，并鼓励其他人也这样做。我建议使用 [国际标准化组织（ISO）8601 时间格式](http://bit.ly/1OcC731) 作为日期和时间的字符串表示，并使用 [协调世界时（UTC）形式](http://bit.ly/1rtmDOT)。^(9) 以下是 ISO 8601 日期和日期时间字符串的几个示例：

| 2021-09-23 | 一个日期（Python/C 格式代码 `'%Y-%m-%d'`） |

| 2021-09-23T16:32:35Z | 一个 UTC（时间后的 *Z*）日期和时间（`'T%H:%M:%S'`） |

| 2021-09-23T16:32+02:00 | 一个正两小时（+02:00）的 UTC 偏移量（例如，中欧时间） |

注意准备好处理不同时区的重要性。这些时区并不总是位于经度线上（参见 [维基百科的时区条目](https://en.wikipedia.org/wiki/Time_zone)），通常获得准确时间的最佳方式是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也很容易使用。作为 Web 数据可视化者，我们的主要关注点是创建一个字符串表示，该表示可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们以 Python `datetime` 的形式获取一个日期和时间，将其转换为字符串，然后看看该字符串如何被 JavaScript 使用。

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

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，因为 JavaScript 处理的是毫秒，而不是微秒。这在任何数据可视化工作中都不太可能成为问题，但记住这一点以防出现奇怪的时间错误是好的。

## 总结

本章旨在让你能够熟练使用 Python 在数据可视化者可能遇到的各种文件格式和数据库之间移动数据。有效且高效地使用数据库是一项需要时间学习的技能，但你现在应该已经能够处理绝大多数数据可视化用例的基本读写操作。

既然我们已经为数据可视化工具链提供了至关重要的润滑剂，让我们开始学习后续章节所需的基本 Web 开发技能。

^(1) 我建议使用 JSON 而不是 CSV 作为首选数据格式。

^(2) Python 模块`dateutil`有一个解析器，可以合理地解析大多数日期和时间，这可能是一个很好的基础。

^(3) 需要注意的是，为测试和生产使用不同的数据库配置可能不是一个好主意。

^(4) 关于*延迟初始化*的详细信息，请参阅[SQLAlchemy](http://docs.sqlalchemy.org/en/latest/core/engines.html)。

^(5) 这假设数据库尚不存在。如果存在，`Base`将用于创建新的插入和解释检索。

^(6) Dataset 的官方座右铭是“懒人的数据库”。它不是标准 Anaconda 包的一部分，因此你需要使用 pip 从命令行安装它：`$ pip install dataset`。

^(7) 有关如何使用事务来分组更新的更多详细信息，请参阅[此文档](https://dataset.readthedocs.org/en/latest/quickstart.html#using-transactions)。

^(8) MongoDB 的一个酷炫之处在于`ObjectId`是在客户端生成的，无需向数据库查询它们。

^(9) 要从 UTC 获取实际的本地时间，你可以存储时区偏移量，或者更好的是，从地理坐标推导出来；这是因为时区并不完全遵循经线。

^(10) 要安装，只需运行`pip install python-dateutil`。`dateutil`是 Python `datetime`的一个相当强大的扩展；请在[Read the Docs](https://dateutil.readthedocs.org/en/latest/)上查看它。

# 第 3 章 使用 Python 从网络获取数据

数据可视化者技能组合的一个基本部分是以尽可能干净的形式获取正确的数据集。有时你会得到一个干净、整洁的数据集进行分析，但更多时候，你的任务是查找数据和/或清理提供的数据。

而且如今，获取数据通常意味着从网络上获取。有多种方法可以实现这一点，Python 提供了一些优秀的库，使数据获取变得轻松。

从网络获取数据的主要方式有：

*   通过 HTTP 获取原始数据文件（例如 JSON 或 CSV 格式）

*   使用专用 API 获取数据

*   通过 HTTP 获取网页并在本地解析所需数据来抓取数据

本章将依次介绍这些方法，但首先让我们熟悉一下最好的 Python HTTP 库：`requests`。

## 使用 requests 库获取网络数据

正如我们在[待补充链接]中看到的，Web 浏览器用于构建网页的文件是通过超文本传输协议（HTTP）传输的，该协议最初由[Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee)开发。获取网络内容以解析数据涉及发出 HTTP 请求。

处理 HTTP 请求是任何通用语言的重要组成部分，但过去用 Python 获取网页是一件相当麻烦的事情。老牌的`urllib2`库并不友好，API 非常笨重。[`requests`](http://docs.python-requests.org/en/latest/)（由 Kennith Reitz 提供）改变了这一点，使 HTTP 变得相对轻松，并迅速成为首选的 Python HTTP 库。

`requests`不是 Python 标准库的一部分^(1)，但它是[Anaconda 包](http://docs.continuum.io/anaconda/pkg-docs)的一部分（参见[待补充链接]）。如果你不使用 Anaconda，以下`pip`命令应该可以完成任务：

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

这些属性大多数是不言自明的，它们共同提供了关于生成的 HTTP 响应的大量信息。通常你只会使用其中一小部分属性。首先，让我们检查响应的状态：

```
response.status_code
Out: 200
```

正如所有优秀的最小化 Web 开发者所知，200 是表示成功的[HTTP 状态码](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)。除了 200，最常见的代码是：

401（未授权）

尝试未经授权的访问

400（错误请求）

尝试错误地访问 Web 服务器

403（禁止）

类似于 401，但没有提供登录机会

404（未找到）

尝试访问不存在的网页

500（内部服务器错误）

通用的、涵盖所有情况的错误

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

既然我们知道返回的是文本，我们可以使用响应的 `text` 属性来查看内容：

```
response.text
Out: u'<!DOCTYPE html>\n<html lang="en"
dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
/>\n<title>Nobel Prize - Wikipedia, the free
encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在“抓取数据”中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

`requests` 可以是将网络数据获取到你的程序或 Python 会话中的便捷方式。例如，我们可以从庞大的[美国政府目录](https://data.gov)中抓取一个数据集，该目录通常提供多种文件格式（例如 JSON 或 CSV）的选择。随机选择一个，以下是来自 2006-2010 年关于食品负担能力研究的数据，采用 JSON 格式。请注意，我们检查了它是否已正确获取，状态码为 `200`：

```
response = requests.get(
"https://chhs.data.ca.gov/api/views/pbxw-hhq8/rows.json?\
accessType=DOWNLOAD")

response.status_code
Out: 200
```

### 警告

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

如果你需要的数据文件不在网上，很可能有一个应用程序编程接口（API）提供你需要的数据。使用它将涉及向相应的服务器发出请求，以固定格式或你可以在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些晦涩的格式。对于 JavaScript 数据可视化工具来说，JavaScript 对象表示法（JSON）显然是首选（参见[待添加链接]）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，存在于 Web 上的三种主要 API 类型之间在架构上曾有过一场小规模的战争：

[REST](https://en.wikipedia.org/wiki/Representational_state_transfer)

REpresentational State Transfer 的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如 */user/kyran*）的组合来访问、创建和修改数据。

[XML-RPC](https://en.wikipedia.org/wiki/XML-RPC)

一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。

[SOAP](https://en.wikipedia.org/wiki/SOAP)

Simple Object Access Protocol 的缩写，使用 XML 和 HTTP。

这场战斗似乎以 [RESTful API](http://en.wikipedia.org/wiki/Representational_state_transfer) 的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见[待添加链接]）之外，这里的标准化使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。

大多数对远程数据的访问和操作可以用 CRUD（创建、检索、更新、删除）这个首字母缩略词来概括，最初是为了描述关系数据库中实现的所有主要功能。HTTP 提供了 CRUD 的对应动词：POST、GET、PUT 和 DELETE，REST 抽象建立在对这些动词的使用之上，作用于[统一资源标识符（URI）](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)。

关于什么是和什么不是正确的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如 *[*http://example.com/api/items/2*](http://example.com/api/items/2)*）应包含执行 CRUD 操作所需的所有信息。特定操作（例如 GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它将有状态信息放在请求头的元数据中。可以将 URI 想象为数据的虚拟地址，而 CRUD 则是你可以在其上执行的所有操作。

作为热衷于获取一些有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是 GET，接下来的示例将重点介绍如何使用各种知名的 Web API 获取数据。希望会显现出一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束很好地规范了 RESTful API 的形式，但主题上仍然存在许多变体。

### 使用 requests 消费 RESTful Web API

`requests` 围绕主要的 HTTP 请求动词提供了相当多的功能。要获得良好的概述，请参阅 [requests 快速入门](http://docs.python-requests.org/en/latest/user/quickstart/)。为了获取数据，你几乎只会使用 GET 和 POST，其中 GET 是使用最广泛的动词。POST 允许你在请求中模拟 Web 表单，包括登录详情、字段值等。在那些你需要驱动 Web 表单（例如，包含大量选项选择器）的情况下，`requests` 使得使用 POST 进行自动化变得容易。GET 涵盖了几乎所有其他情况，包括无处不在的 [RESTful API](http://bit.ly/1a1kVX5)，它们提供了网络上越来越多的格式良好的数据。

### 世界银行的气候变化 API

世界银行提供来自全面气候模型的全球气候建模数据。这些规范数据集可以从一个免费提供的 RESTful API 中检索。让我们看看如何使用 Python 和 `requests` 使这个过程更用户友好，并检查请求是否格式良好。

API 的主要文档可以在这里找到 [here](https://datahelpdesk.worldbank.org/knowledgebase/articles/902061-climate-data-api)。我们感兴趣的是获取特定国家的数据，因此首先要注意的是，所有此类 API 调用都将具有此根 URL：

```
CLIMATE_API_URL =\ "http://climatedataapi.worldbank.org/climateweb/rest/v1/country/"
```

数据类型使用稍微令人困惑的代码提供。让我们使用 Python 字典来翻译它们，使其更用户友好：



```
TYPES = {'monthly':'mavg', 'yearly': 'annualavg',\
          'monthly_change': 'manom', 'yearly_change': 'annualanom'}
```

我们将对可用的变量执行相同的操作：

```
VARS = {'rainfall': 'pr', 'temp': 'tas'}
```

有效的起始年份数量有限，且以二十年为间隔。让我们将它们存储在一个列表中以便验证：

```
VALID_START_YEARS = [1920, 1940, 1960, 1980, 2020, 2040, 2060, 2080]
```

最后，我们将对有效的数据类型扩展名执行相同的操作，并为我们感兴趣的主要模型提供一些更友好的键名：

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

`get_climate_data` 首先要做的是检查变量是否有效。如果无效，则会引发一个 Python `Exception`：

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

再进行一次检查以确保此请求成功：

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

我们可以使用我们的 API 调用函数进行一些数据可视化草图。我们将使用 Matplotlib 的 [Pyplot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html) 模块来演示印度预测月度气温的差异，比较 1980-1999 年与 2020-2039 年。首先，我们将获取必要的数据并将其存储在几个变量中：

```
ind_1980 = get_climate_data(typ='monthly', start=1980,\
                                country="IND", model='UKMOCM')

ind_2020 = get_climate_data(typ='monthly', start=2020,\
                                country="IND", model='UKMOCM')
```

每个 `ind_*` 字典都包含一个 `monthVals` 数组，其中是月度数据。我们可以将其与一个包含 12 个（月份）的数值数组一起绘制，并比较这两条线，从而清晰地显示印度气温的估计上升：

```
import matplotlib.pyplot as plt

months = range(12) # x values to plot against

plt.figure(figsize=(8, 4))
plt.plot(months, ind_1980['monthVals'])
plt.plot(months, ind_2020['monthVals'], linestyle='--')
```

生成的图表可以在 图 3-1 中看到，其中虚线显示了 2020 年升高的气温。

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

在返回响应之前，请确保它具有 OK (200) HTTP 代码；否则，引发一个带有有用消息的异常。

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

REST countries 的完整数据集相当小，因此为了方便起见，我们将存储一份副本作为 JSON 文件。我们将在后面的章节中，在探索性和展示性数据可视化中使用它：

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

现在我们已经编写了几个自己的 API 消费者，让我们来看一些专用的库，它们将一些较大的 Web API 封装成易于使用的形式。

## 使用库访问 Web API

`requests` 能够与几乎所有 Web API 进行协商，通常像 “世界银行的气候变化 API” 中演示的小函数就是你所需要的。但是，随着 API 开始添加身份验证并且数据结构变得更加复杂，一个好的包装库可以省去很多麻烦并减少繁琐的簿记工作。在本节中，我将介绍一些更流行的[包装库](https://en.wikipedia.org/wiki/Wrapper_library)，让你了解工作流程和一些有用的起点。



### 使用 Google 电子表格

如今，拥有*云端*的实时数据集变得越来越普遍。例如，你可能需要可视化某个 Google 电子表格的某些方面，而该表格是一个团队的共享数据池。我倾向于将这些数据从 Google 生态系统中提取出来，放入 Pandas 中进行探索（参见第 6 章），但一个优秀的库可以让你*就地*访问和处理数据，根据需要处理网络流量。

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

### 注意

Google 的 API 假定你尝试访问的电子表格由你的 API 账户拥有或共享，而不是你的个人账户。用于共享电子表格的电子邮件地址可以在你的 [Google 开发者控制台](http://bit.ly/28SSIbd)以及使用 API 所需的 JSON 凭据密钥中找到。它应该类似于 `account-1@My Project…iam.gserviceaccount.com`。

安装了这些库后，你应该只需几行代码就能访问你的任何电子表格。我使用的是 Microbe-scope 电子表格，你可以在[这里](http://bit.ly/1UgxdpH)查看。示例 3-1 展示了如何加载该电子表格。

#### 示例 3-1. 打开一个 Google 电子表格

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

#### 提示

如果你在使用 `gspread` 访问 Google 电子表格时遇到 `BadStatusLine` 错误，可能是因为会话已过期。重新打开电子表格应该可以恢复正常。这个[未解决的 `gspread` 问题](http://bit.ly/291Vlch)提供了更多信息。

虽然你可以使用 `gspread` 的 API 直接绘图，例如使用 Matplotlib 这样的绘图库，但我更喜欢将整个工作表发送到 Pandas，这是 Python 强大的程序化电子表格工具。这可以通过 `gspread` 的 `get_all_records` 轻松实现，它返回一个字典项列表。这个列表可以直接用于初始化 Pandas 的 `DataFrame`（参见[待添加链接]）：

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

在第 6 章中，我们将看到如何交互式地探索 `DataFrame` 的数据。

### 使用 Tweepy 调用 Twitter API

社交媒体的兴起产生了大量数据，也引发了人们对可视化其中包含的社交网络、热门话题标签和媒体风暴的兴趣。Twitter 的广播网络可能是酷炫数据可视化最丰富的来源，其 API 提供了按用户、话题标签、日期等过滤的推文。^(4)

Python 的 Tweepy 是一个易于使用的 Twitter 库，提供了许多有用的功能，例如用于流式传输实时 Twitter 更新的 `StreamListener` 类。要开始使用它，你需要一个 Twitter 访问令牌，你可以按照 [Twitter 文档](https://dev.twitter.com/oauth/overview/application-owner-access-tokens)中的说明创建你的 Twitter 应用程序来获取。创建此应用程序后，你可以通过点击 [Twitter 应用页面](https://apps.twitter.com/)上的链接来获取应用的密钥和访问令牌。

Tweepy 通常需要此处显示的四个授权元素：

```
#### 用于访问 Twitter API 的用户凭据变量
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，访问推文就再简单不过了。这里我们使用令牌和密钥创建一个 OAuth `auth` 对象，并用它来启动一个 API 会话。然后我们可以从我们的主页时间线获取最新的推文：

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
         print("Unauthorized to access user %d's followers"\
               %(id))

    followers_tree['followers'].append(\
        {'id': id, 'follower_ids': follower_ids})
```



![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-1)

获取你的关注者 ID 列表（例如，`[1191701545, 1554134420, …]`）。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-2)

`follower_ids`的第一个参数可以是用户 ID 或屏幕名称。

请注意，如果你尝试为任何拥有超过一百个关注者的人构建网络，你很可能会遇到速率限制错误（参见[此处](https://stackoverflow.com/questions/61278571/understanding-twitter-api-rate-limits-using-sandbox-environment-and-searchtweets)了解解释）。为了克服这个问题，你需要实现一些基本的速率限制，将你的请求次数减少到每 15 分钟 180 次。或者，你可以向 Twitter 付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能揭示出围绕特定个人或主题的群体和子群体的有趣信息。在[Gabe Sawhney 的博客](http://gabesawhney.com/visualizing-twitter-clusters-with-gephi-update/)上有一个很好的 Twitter 分析示例。

Tweepy 最酷的功能之一是它的`StreamListener`类，它使得实时收集和处理过滤后的推文变得容易。Twitter 流的实时更新已被许多令人难忘的可视化所使用，例如[tweetping](http://tweetping.net/)。让我们设置一个小流来记录提及 Python、JavaScript 和 Dataviz 的推文。我们这里只是将结果打印到屏幕（在`on_data`中），但通常你会将它们缓存到文件或数据库中（或者使用 SQLite 两者都做）。

```python
import json

class MyStream(tweepy.Stream):
    """ Customized tweet stream """

    def on_data(self, tweet):
        """Do something with the tweet data..."""
        print(tweet)

    def on_error(self, status):
        return True # keep stream open

stream = MyStream(consumer_key, consumer_secret,\
                     access_token, access_token_secret)
#### Start the stream with track list of keywords
stream.filter(track=['python', 'javascript', 'dataviz'])
```

现在我们已经体验了在寻找有趣数据时可能遇到的 API 类型，让我们来看看主要技术，如果你像通常情况一样，没有人以整洁、用户友好的形式提供你想要的数据：使用 Python 进行数据抓取。

#### 抓取数据

抓取是从网络上获取那些并非设计为可被程序化消费的数据的主要隐喻。这是一个相当好的隐喻，因为抓取通常在于把握好移除太多和太少之间的平衡。创建从网页中尽可能干净地提取正确数据的程序是一项工艺技能，而且通常相当混乱。但回报是获得通常无法以任何其他方式获取的可可视化数据。以正确的方式处理，抓取甚至可以带来内在的满足感。

## 为什么我们需要抓取

在一个理想的虚拟世界中，在线数据将被组织在一个图书馆中，所有内容都通过一个复杂的杜威十进制系统为网页编目。对于热衷的数据猎手来说，不幸的是，网络是有机增长的，通常不受为新兴数据可视化者提供易于数据访问的考虑所约束。所以，实际上，网络就像一个巨大的数据堆，其中一些是干净且可用的（值得庆幸的是，这个比例正在增加），但大部分是格式不良且为人类消费而设计的。而人类能够解析那种混乱、格式不良的数据，而我们相对笨拙的计算机则难以处理。^(5)

抓取是关于设计选择模式，这些模式抓取我们想要的数据并留下其余部分。如果我们幸运的话，包含数据的网页会有有用的指针，比如命名的表、特定的标识符而不是通用的类等等。如果我们不走运，那么这些指针将会缺失，我们将不得不使用其他模式，或者在最坏的情况下，使用序数说明符，比如*主 div 中的第三个表*。这些显然相当脆弱，如果有人在第三个表上面添加一个表，它们就会失效。

在本节中，我们将处理一个小的抓取任务，获取一些诺贝尔奖获得者的数据。我们将使用 Python 的顶级`BeautifulSoup`进行这次轻量级的抓取尝试，将强大的`Scrapy`留到下一章。

### 注意

数据和图像在 Web 上并不意味着它们可以自由使用。对于我们的抓取示例，我们将使用维基百科，它允许在[知识共享许可](https://en.wikipedia.org/wiki/Creative_Commons_license)下完全重用。确保你抓取的任何内容都是可用的，如果不确定，请联系网站维护者，这是一个好主意。你可能至少需要引用原始作者。

### BeautifulSoup 和 lxml

Python 的关键轻量级抓取工具是*BeautifulSoup*和*lxml*。它们的主要选择语法不同，但令人困惑的是，每个都可以使用另一个的解析器。共识似乎是`lxml`的解析器要快得多，但`BeautifulSoup`的解析器在处理格式不良的 HTML 时可能更健壮。就个人而言，我发现`lxml`足够健壮，其基于[xpaths](https://en.wikipedia.org/wiki/XPath)的语法更强大，通常更直观。我认为对于来自 Web 开发、熟悉 CSS 和 jQuery 的人来说，基于 CSS 选择器的选择要自然得多。根据你的系统，`lxml`通常是`BeautifulSoup`的默认解析器。我们将在以下部分中使用它。

`BeautifulSoup`是 Anaconda 包的一部分（参见[待添加链接]），并且可以使用`pip`轻松安装：

```bash
$ pip install beautifulsoup4
$ pip install lxml
```

### 第一次抓取尝试

有了`requests`和`BeautifulSoup`，让我们给自己一个小任务，获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从[维基百科诺贝尔奖主页面](http://en.wikipedia.org/wiki/List_of_Nobel_laureates)开始。向下滚动显示一个按年份和类别列出所有获奖者的表格，这是我们最低数据需求的一个良好开端。

某种 HTML 浏览器对于网络抓取几乎是必须的，而我所知道的最好的浏览器是 Chrome 的 Web 开发者的 Elements 选项卡（参见[待添加链接]）。图 3-2 展示了查询网页结构所涉及的关键元素。我们需要知道如何选择感兴趣的数据，在本例中是维基百科表格，同时避免页面上的其他元素。制作良好的选择器模式是有效抓取的关键，使用元素检查器高亮 DOM 元素为我们提供了 CSS 模式，以及通过右键单击提供的 xpath。后者是 DOM 元素选择的一种特别强大的语法，也是我们工业级抓取解决方案*Scrapy*的基础。

![dvpj 0501](img/dvpj_0501.png)

#### 图 3-2。维基百科的诺贝尔奖主页面：A 和 B 显示了 wikitable 的 CSS 选择器。右键单击并选择 C（复制 XPath）给出了表格的 xpath（`//*[@id="mw-content-text"]/table[1]`）。D 显示了由 jQuery 生成的`thead`标签。

## 获取 Soup

在抓取感兴趣的网页之前，你需要做的第一件事是用`BeautifulSoup`解析它，将 HTML 转换为标签树层次结构或 soup：



```
from bs4 import BeautifulSoup
import requests

BASE_URL = 'http://en.wikipedia.org'
#### Wikipedia will reject our request unless we add
#### a 'User-Agent' attribute to our http header.
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_Nobel_soup():
    """ Return a parsed tag tree of our Nobel prize page """
    # Make a request to the Nobel page, setting valid headers
    response = requests.get(
        BASE_URL + '/wiki/List_of_Nobel_laureates',
        headers=HEADERS)
    # Return the content of the response parsed by BeautifulSoup
    return BeautifulSoup(response.content, "lxml") 
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-1)

第二个参数指定了我们要使用的解析器，即 `lxml` 的解析器。

有了我们的 soup 对象，让我们看看如何找到目标标签。

## 选择标签

`BeautifulSoup` 提供了几种从已解析的 soup 中选择标签的方法，这些方法之间存在微妙的差异，可能会让人困惑。在演示选择方法之前，让我们先获取诺贝尔奖页面的 soup：

```
soup = get_Nobel_soup()
```

我们的目标表格（参见图 3-2）有两个定义类：`wikitable` 和 `sortable`（页面上有一些不可排序的表格）。我们可以使用 `BeautifulSoup` 的 `find` 方法来查找具有这些类的第一个 `table` 标签。`find` 的第一个参数是标签名称，第二个参数是一个包含类、id 和其他标识符的字典：

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已经通过类成功找到了表格，但这种方法不是很健壮。让我们看看当我们改变 CSS 类的顺序时会发生什么：

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
#### 没有返回任何内容
```

所以 `find` 关心类的顺序，它使用类字符串来查找标签。如果类的顺序不同——这在 HTML 编辑过程中很可能发生，那么 `find` 就会失败。这种脆弱性使得 `BeautifulSoup` 选择器（如 `find` 和 `find_all`）难以推荐。在进行快速开发时，我发现 `lxml` 的 [CSS 选择器](http://lxml.de/cssselect.html)更容易且更直观。

使用 soup 的 `select` 方法（如果你在创建时指定了 `lxml` 解析器，该方法可用），你可以使用 CSS 类、id 等来指定 HTML 元素。这个 CSS 选择器会被转换成 `lxml` 内部使用的 xpath 语法。^(6)

要获取我们的 `wikitable`，我们只需在 soup 中选择一个 `table`，使用点表示法来指示其类：

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
]
```

请注意，`select` 返回一个结果数组，找到 soup 中所有匹配的标签。如果你只选择一个 HTML 元素，`lxml` 提供了便捷方法 `select_one`。让我们获取诺贝尔奖表格并查看它有哪些表头：

```
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics..</a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis..</a></th>,
 ...
]
```

作为 `select` 的简写，你可以直接在 soup 上调用标签；所以这两种方式是等价的：

```
table.select('th')
table('th')
```

使用 `lxml` 解析器时，`BeautifulSoup` 提供了多种不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、通过[正则表达式](https://en.wikipedia.org/wiki/Regular_expression)搜索、使用标签名称列表等等。更多详情请参阅这个[综合列表](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#kinds-of-filters)。

除了 `lxml` 的 `select` 和 `select_one`，还有 10 个 `BeautifulSoup` 便捷方法用于搜索已解析的树。这些本质上是 `find` 和 `find_all` 的变体，指定了它们搜索树的哪个部分。例如，`find_parent` 和 `find_parents` 不是向下查找后代，而是查找被搜索标签的父标签。所有 10 个方法都可在 `BeautifulSoup` [官方文档](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#find-parents-and-find-parent)中找到。

现在我们知道如何选择 Wikipedia 表格，并且掌握了 `lxml` 的选择方法，让我们看看如何构建一些选择模式来获取所需的数据。

### 构建选择模式

成功选择数据表格后，我们现在想要构建一些选择模式来抓取所需的数据。使用 HTML 资源管理器，你可以看到单个获奖者包含在 `<td>` 单元格中，其中有一个指向 Wikipedia 个人简介页面的 href `<a>` 链接（对于个人而言）。这是一个典型的目标行，包含我们可以用作目标来获取 `<td>` 单元格中数据的 CSS 类。

```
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

如果我们遍历这些数据单元格，跟踪它们的行（年份）和列（类别），那么我们应该能够创建一个包含我们指定的所有数据（除了国籍）的获奖者列表。

以下 `get_column_titles` 函数从表格中抓取诺贝尔奖类别列标题，忽略第一列“年份”。通常，Wikipedia 表格中的标题单元格包含一个网络链接的 `'a'` 标签；所有诺贝尔奖类别都符合这个模式，指向各自的 Wikipedia 页面。如果标题不可点击，我们存储其文本和一个空的 href：

```
def get_column_titles(table):
    """ Get the Nobel categories from the table header """
    cols = []
    for th in table.select_one('tr').select('th')[1:]: 
        link = th.select_one('a')
        # Store the category name and any Wikipedia link it has
        if link:
            cols.append({'name':link.text,\
                         'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-1)

我们遍历表头，忽略第一列“年份”（`[1:]`）。这选择了图 3-3 中显示的列标题。

让我们确保 `get_column_titles` 给出了我们想要的结果：

```
get_column_titles(table)
Out:
{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
```

![dvpj 0502

###### 图 3-3\. Wikipedia 的诺贝尔奖获奖者表格

```
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]: 
        year = int(row.select_one('td').text) # Gets 1st <td>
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

![1](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-1)

获取所有年份行，从第二行开始，对应于图 3-3 中的行。

![2](img/#ch03.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-2)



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

在 Python 中快速编写一个缓存器相当容易，但通常更简单的做法是找到别人编写的、并慷慨捐赠给开源社区的更好解决方案。`requests`有一个很好的插件叫做`requests-cache`，只需几行配置，它就能满足你所有的基本缓存需求。

首先，我们使用`pip`安装该插件：

```
$ pip install --upgrade requests-cache
```

`requests-cache`使用[猴子补丁](http://stackoverflow.com/questions/5626193/what-is-a-monkey-patch)在运行时动态替换`requests` API 的部分内容。这意味着它可以透明地工作。你只需安装它的缓存，然后像往常一样使用`requests`，所有缓存工作都会被自动处理。以下是使用`requests-cache`最简单的方式：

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

`requests-cache`将满足你的大部分缓存需求，并且使用起来非常简单。更多详情，请参阅[官方文档](https://requests-cache.readthedocs.org/en/latest/user_guide.html)，你还可以在那里找到一个关于请求节流的小例子，这在进行批量抓取时是一项有用的技术。

### 抓取获奖者的国籍

有了缓存机制，让我们尝试获取获奖者的国籍，使用前 50 位进行实验。一个小小的`get_winner_nationality()`函数将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用图 3-4 中所示的信息框来获取`Nationality`属性。

![dvpj 0503](img/dvp_0503.png)

#### 图 3-4. 抓取获奖者的国籍

### 注意

在抓取时，你是在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，维基百科上个人的信息框并不是一个可靠的来源，但点击几个随机链接确实会给人这种印象。根据数据集的大小，进行一些实验性的合理性检查是很好的。你可以手动完成，但正如本章开头所提到的，这无法扩展或提升你的技能。

示例 3-2 接受我们之前抓取的一个获奖者字典，并返回一个带有`Nationality`键的姓名标签字典（如果找到的话）。让我们在前 50 位获奖者上运行它，看看`Nationality`属性缺失的频率如何：

#### 示例 3-2. 从获奖者传记页面抓取其国家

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

示例 3-3 显示，在前 50 位获奖者中，有 14 位未能成功抓取到他们的国籍。对于国际法研究所来说，国籍归属可能确实无关紧要，但西奥多·罗斯福可以说是典型的美国人。点击几个名字就能看出问题所在（见图 3-5）。传记格式缺乏标准化意味着经常使用*Nationality*的同义词，例如玛丽·居里的*Citizenship*；有时则完全没有提及，如尼尔斯·芬森；而兰德尔·克雷默的信息框里除了照片什么都没有。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的结构化数据来源，这让我们又回到了起点。在下一章中，我们将看到使用 Scrapy 和不同起始页面的成功方法。

#### 示例 3-3. 测试抓取的国籍

```
wdata = []
#### 测试前 50 位获奖者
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

#### 图 3-5. 没有记录*国籍*的获奖者

尽管维基百科在生产环境中是一个相对自由的平台，其数据是为人类阅读而设计的，但你可以预期其严谨性不足。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。



尽管我们的第一次爬取练习为了介绍工具而略显刻意，但我希望它捕捉到了网络爬虫那种略显杂乱的精神。为了在我们的诺贝尔奖数据集中找到一个可靠的“国籍”字段而进行的最终失败的尝试，本可以通过一点网页浏览和手动 HTML 源码检索来避免。然而，如果数据集规模显著更大，失败率稍低一些，那么随着你对爬虫模块越来越熟悉，编程检测确实开始发挥作用。

这个小小的爬取测试旨在介绍`BeautifulSoup`，并表明收集我们设定的数据需要多一点思考，这在爬虫中很常见。在下一章中，我们将请出大杀器`Scrapy`，并利用本节所学，为我们诺贝尔奖可视化项目收集所需的数据。

## 总结

在本章中，我们看到了将数据从网络提取到 Python 容器、数据库或 Pandas 数据集中的最常见方式的示例。Python 的`requests`库是 HTTP 协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的 RESTful API，使用`requests`消费数据只需几行 Python 代码。对于更棘手的 API，例如那些可能具有复杂授权的 API，像`Tweepy`（用于 Twitter）这样的包装库可以省去很多麻烦。不错的包装库还可以跟踪访问速率，并在必要时限制你的请求。这是一个关键考虑因素，特别是在有可能将不友好的消费者列入黑名单的情况下。

我们还开始了对数据爬取的首次探索，这通常是在没有 API 且数据供人类消费时的必要后备方案。在下一章中，我们将使用 Python 的`Scrapy`——一个工业级的爬虫库——获取本书可视化所需的所有诺贝尔奖数据。

^(1) 这实际上是开发者的[刻意策略](http://docs.python-requests.org/en/latest/dev/philosophy/#standard-library)。

^(2) 仍然存在一些平台依赖性，可能会产生错误。如果你仍然遇到问题，这个[Stack Overflow 讨论串](http://stackoverflow.com/questions/29099404/ssl-insecureplatform-error-when-using-requests-package)是一个很好的起点。

^(3) OAuth1 访问最近已被弃用。

^(4) 免费 API 目前限制为每小时约[350 次请求](https://dev.twitter.com/rest/public/rate-limiting)。

^(5) 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知还没有现成的解决方案。

^(6) 任何使用过 JavaScript 的[jQuery](https://jquery.com/)库的人都应该熟悉这种 CSS 选择语法，它也与[D3](https://d3js.org/)使用的语法相似。

^(7) 爬取时，你使用的是别人的网络带宽，这最终会花费他们的钱。尽量限制你的请求次数只是基本的礼貌。

# 第 4 章 NumPy 简介

本章旨在向不熟悉的人介绍 Python 数值计算库（`NumPy`）。`NumPy`是`Pandas`的关键构建模块，`Pandas`是强大的数据分析库，我们将在接下来的章节中使用它来清理和探索我们最近爬取的诺贝尔奖数据集（参见[待添加链接]）。要充分利用`Pandas`，对`NumPy`的核心元素和原理有基本的理解很重要。因此，本章的重点是为接下来介绍`Pandas`打下基础。

`NumPy`是一个 Python 模块，允许访问非常快速的多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。^(1) Python 在处理大量数据时的原生性能相对较慢，但`NumPy`允许你一次性对大型数组执行并行操作，使其速度非常快。鉴于`NumPy`是大多数重量级 Python 数据处理库（包括`Pandas`）的主要构建模块，很难反驳其作为 Python 数据处理世界关键支柱的地位。

除了`Pandas`，`NumPy`庞大的生态系统还包括科学 Python（`SciPy`），它用硬核科学和工程模块补充了`NumPy`；`Scikit-learn`，它在分类和特征提取等领域添加了许多现代机器学习算法；以及许多其他使用`NumPy`多维数组作为主要数据对象的专业库。从这个意义上说，掌握基本的`NumPy`可以极大地扩展你在数据处理领域的 Python 能力。

理解`NumPy`的关键是其数组。如果你理解这些数组的工作原理以及如何操作它们，那么其他很多东西应该就能轻松掌握。^(2) 接下来的几节将涵盖基本的数组操作，并给出一些`NumPy`实际应用的例子，为在[待添加链接]中介绍`Panda`的数据集做铺垫。

## NumPy 数组

`NumPy`中的一切都围绕其同质的多维`ndarray`对象构建。对这些数组的操作使用非常快速的编译库执行，使`NumPy`能够大幅超越原生 Python。除了其他功能外，你可以对这些数组执行标准算术运算，就像处理 Python 的`int`或`float`一样。^(3) 在下面的代码中，整个数组与自身相加，就像两个整数相加一样简单快捷：

```python
import numpy as np 

a = np.array([1, 2, 3]) 
a + a
#### output array([2, 4, 6])
```

![1](img/#ch04.xhtml_co_introduction_to_numpy_CO1-1)

使用`NumPy`库的标准方式，远优于`"from numpy import *"`。^(4)

![2](img/#ch04.xhtml_co_introduction_to_numpy_CO1-2)

自动将 Python 数字列表转换为数组。

在底层，`NumPy`可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（2D 数组）。

`NumPy` `ndarray`的关键属性是其维度数（`ndim`）、形状（`shape`）和数值类型（`dtype`）。同一组数字数组可以就地重塑，这有时会涉及改变数组的维度数。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个`print_array_details`方法来输出关键的数组属性：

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

使用`reshape`方法，我们可以改变`a`的形状和维度数。让我们将`a`重塑为一个由两个四元素数组组成的二维数组：

```python
In [4]: a = a.reshape([2, 4])
In [5]: a
Out[5]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])

In [6]: print_array_details(a)
Dimensions: 2, shape: (2, 4), dtype: int64
```

一个八元素数组也可以重塑为三维数组：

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



数组的形状和数值类型可以在创建数组时指定，也可以在之后更改。更改数组数值类型最简单的方法是使用 `astype` 方法，它会创建一个调整大小后的副本，并应用新的类型。^(5)

```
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

![1](img/#ch04.xhtml_co_introduction_to_numpy_CO2-1)

数组会将嵌套的数字列表转换为合适形状的多维形式。

### 创建数组

除了使用数字列表创建数组外，NumPy 还提供了一些实用函数来创建具有特定形状的数组。`zeros` 和 `ones` 是最常用的函数，用于创建预填充的数组。这里有几个例子。请注意，这些方法的默认 `dtype` 是 64 位浮点数（`float64`）：

```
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

更快的 `empty` 方法只分配内存块而不进行填充，初始化工作留给你（请谨慎使用）：

```
empty_array = np.empty((2,3)) # 创建一个未初始化的数组

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 `random`，它与一些相关的函数一起位于 NumPy 的 `random` 模块中。这会创建一个指定形状的随机数组：

```
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541], 
       [ 0.10407003,  0.35752882,  0.62971186]])
```

![1](img/#ch04.xhtml_co_introduction_to_numpy_CO3-1)

一个 2×3 的随机数数组，范围在 0 `<=` x < 1 之间。

方便的 `linspace` 函数在指定区间内创建指定数量的均匀间隔样本。`arange` 类似，但使用步长参数。

```
np.linspace(2, 10, 5) # 在 2-10 范围内生成 5 个数字
Out: array([2., 4.,6., 8., 10.]) 

np.arange(2, 10, 2) # 从 2 到 10（不包括），步长为 2。
Out: array([2, 4, 6, 8])
```

请注意，与 `arange` 不同，`linspace` 包含上限值，并且数组的数据类型是默认的 `float64`。

### 数组索引和切片

一维数组的索引和切片方式与 Python 列表非常相似：

```
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # 输出: 3
a[3:5] # 输出: array([4, 5])
#### 将 0-4 范围内每隔一个元素设置为 0
a[:4:2] = 0 # 输出: array([0, 2, 0, 4, 5, 6])
a[::-1] # 输出: array([6, 5, 4, 0, 2, 0])，反转
```

多维数组的索引类似于 *一维* 形式。每个维度都有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。^(6) 图 4-1 展示了其工作原理。

![dvpj 0701](img/dvpj_0701.png)

###### 图 4-1\. NumPy 中的多维索引

请注意，如果选择元组中的对象数量少于维度数量，则假定剩余维度被完全选择（:）。省略号（...）也可以用作完全选择所有索引的简写，扩展为所需数量的 : 对象。我们将使用一个三维数组来演示：

```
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

```
a1 = a[1]
a1
Out:
array([[4, 5],
       [6, 7]])
```

测试等价性：

```
np.array_equal(a1, a[1,:])
Out: True

np.array_equal(a1, a[1,:,:])
Out: True
#### 取子数组的第一个元素
#### array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

### 一些基本操作

NumPy 数组真正酷的一点是，你可以像处理普通数值变量一样执行基本（以及不那么基本）的数学运算。图 4-2 展示了在二维数组上使用一些重载的算术运算符。简单的数学运算应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像操作单个数字一样轻松地操作数组是 NumPy 的一个巨大优势，也是其强大表达力的重要组成部分。

![dvpj 0702](img/dvpj_0702.png)

###### 图 4-2\. 对二维 NumPy 数组的一些基本数学运算

布尔运算符的工作方式与算术运算符类似。正如我们将在下一章看到的，这是创建 Pandas 中常用的布尔掩码的一种非常有用的方法。这里有一个小例子：

```
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
               , dtype=bool)
```

数组还有许多有用的方法，其中一部分在 示例 4-1 中进行了演示。你可以在 [NumPy 官方文档](http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.html) 中找到全面的介绍。

##### 示例 4-1\. 一些数组方法

```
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

![1](img/#ch04.xhtml_co_introduction_to_numpy_CO4-1)

沿第二轴的平均值。

![2](img/#ch04.xhtml_co_introduction_to_numpy_CO4-3)

[0, 1, 2, 3] 的标准差，…

还有大量的内置数组函数。示例 4-2 演示了其中一部分，你可以在 [NumPy 官方网站](http://docs.scipy.org/doc/numpy/reference/routines.math.html) 找到 NumPy 内置数学例程的完整列表。

##### 示例 4-2\. 一些 NumPy 数组数学函数

```
#### 三角函数
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # 弧度转角度
#### 输出: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
#### 输出: array([  1.22464680e-16,   1.00000000e+00, 
                7.07106781e-01,   5.00000000e-01])
#### 四舍五入
np.round(sin_a, 7) # 四舍五入到 7 位小数
#### 输出: array([ 0.,  1.,  0.7071068,  0.5 ])

#### 求和、乘积、差值
a = np.arange(8).reshape((2,4))
#### array([[0, 1, 2, 3],
#### [4, 5, 6, 7]])

np.cumsum(a, axis=1) # 沿第二轴的累积和
#### array([[ 0,  1,  3,  6],
#### [ 4,  9, 15, 22]])

np.cumsum(a) # 没有 axis 参数时，数组会被展平
#### array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

![1](img/#ch04.xhtml_co_introduction_to_numpy_CO5-1)

注意 sin(pi) 的浮点舍入误差。

### 创建数组函数

无论你使用的是 Pandas 还是众多 Python 数据处理库（如 Scipy、scikit-learn 或 PyTorch）中的一个，所使用的核心数据结构很可能都是 NumPy `array`。因此，能够编写小型的 `array` 处理函数是数据处理工具包和数据可视化工具链的一个极佳补充。通常，简短的网络搜索就能找到社区解决方案，但自己动手编写不仅能带来很大的满足感，也是学习的好方法。让我们看看如何利用 NumPy `array` 来计算[移动平均](https://en.wikipedia.org/wiki/Moving_average)。移动平均是基于最后 *n* 个值的移动窗口的一系列平均值，其中 *n* 是可变的，也称为*移动平均*或*滚动平均*。



### 计算移动平均值

示例 4-3 展示了在 NumPy 一维 `array` 上计算移动平均值所需的几行代码。^(7) 如你所见，代码简洁明了，但在这几行代码背后，却有不少门道。让我们来分解一下。

#### 示例 4-3. 使用 NumPy 计算移动平均值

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

从累积和 `array` 的第 *n* 个索引开始，我们对所有 *i* 减去第 *i*–*n* 个值，这意味着 *i* 现在包含了 *a* 中最后 *n* 个值的总和（包含 *i* 本身）。这里有一个窗口大小为三的例子：

```python
#### a = array([0, 1, 2, 3, 4 , 5])
#### csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
#### csum = array([0, 1, 3, 6, 9, 12])
```

将数组 `a` 与最终数组 `csum` 进行比较，索引 5 现在是窗口 [3, 4, 5] 的总和。

由于移动平均值仅对索引 (*n*–1) 及之后的值有意义，因此只需返回这些值，并除以窗口大小 *n* 即可得到平均值。

`moving_average` 函数需要一点时间来理解，但它很好地展示了使用 NumPy 数组和 `array` 切片所能达到的简洁性和表达力。你可以用纯 Python 轻松地编写这个函数，但那样可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

让函数发挥作用：

```python
a = np.arange(10)
moving_average(a, 4)
Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

## 总结

本章奠定了 NumPy 的基础，重点介绍了其构建块——NumPy 数组或 `ndarray`。熟练掌握 NumPy 是任何处理数据的 Python 开发者的核心技能。它支撑着 Python 大部分的核心数据处理栈，因此，仅凭这一点，你就应该熟练掌握其数组操作。

熟悉 NumPy 将使 Pandas 的工作变得更加轻松，并将丰富的 NumPy 科学计算、工程、机器学习和统计算法生态系统引入你的 Pandas 工作流。尽管 Pandas 将其 NumPy 数组隐藏在诸如 `DataFrame` 和 `Series` 这样的数据容器后面，这些容器经过调整以处理异构数据，但它们在大多数情况下表现得像 NumPy 数组，并且通常会在被要求时做正确的事情。知道 `ndarray` 是其核心，也有助于你为 Pandas 构建问题——最终，所请求的数据操作必须与 NumPy 良好配合。既然我们已经掌握了其构建块，让我们看看 Pandas 如何将同构的 NumPy 数组扩展到异构数据领域，而大部分数据可视化工作都在此进行。

^(1) Python 脚本化的易用性是以牺牲原始速度为代价的。通过封装快速、底层的库，像 NumPy 这样的项目旨在实现简单、无冗余的编程和惊人的性能。

^(2) NumPy 用于实现一些非常高级的数学运算，因此不要期望理解在网上看到的所有内容——只需理解其构建块即可。

^(3) 这假设数组满足形状和类型约束。

^(4) 使用 `*` 将所有模块变量导入你的命名空间几乎总是一个坏主意。

^(5) 一种更节省内存且性能更高的方法涉及操作数组的视图，但这确实需要一些额外的步骤。请参阅[这篇 Stack Overflow 文章](http://stackoverflow.com/questions/4389517/in-place-type-conversion-of-a-numpy-array)以获取一些示例以及对优缺点的讨论。

^(6) 有一个简写点表示法（例如 `[..1:3]`）可以选择所有索引。

^(7) NumPy 有一个 `convolve` 方法，这是计算简单移动平均值最简单的方法，但教学意义不大。此外，Pandas 也有许多专门用于此目的的方法。

# 第 5 章. 使用 Matplotlib 可视化数据

作为数据可视化者，掌握数据的最佳方法之一是使用各种图表和绘图进行交互式可视化，这些图表和绘图经过演变，用于总结和精炼数据集。传统上，这个探索阶段的成果会以静态图形呈现，但越来越多地被用来构建更具吸引力的交互式网页图表，例如你可能见过的酷炫 D3 可视化（我们将在[链接待定]中构建其中一个）。

Python 的 Matplotlib 及其扩展家族（例如专注于统计的 Seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 Notebook 版本）交互式使用，提供了一种非常强大且直观的方式来发现数据中的有趣细节。在本章中，我们将介绍 Matplotlib 及其优秀扩展之一 Seaborn。

## Pyplot 和面向对象的 Matplotlib

Matplotlib 可能会让人感到困惑，尤其是当你开始随意浏览网上的示例时。主要的复杂因素在于有两种主要的创建绘图方式，它们足够相似以至于容易混淆，但又足够不同以至于导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 `pyplot` 模块交互。第二种面向对象的方法使用更熟悉的图形和坐标轴类的概念来提供一种编程替代方案。我将在接下来的部分中阐明它们的区别，但作为一个粗略的经验法则，如果你正在交互式地处理单个绘图，`pyplot` 的全局状态是一个方便的捷径。对于所有其他情况，使用面向对象的方法显式声明你的图形和坐标轴是有意义的。

## 启动交互式会话

我们将使用 [Jupyter notebook](http://jupyter.org) 进行交互式可视化。使用以下命令启动会话：

```bash
$ jupyter notebook
```

然后你可以在 IPython 会话中使用 [Matplotlib 魔术命令](http://bit.ly/1UAH8on)之一来启用交互式 Matplotlib。单独使用 `%matplotlib` 将使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应适用于标准和 Qt 控制台 IPython：^(1)

```python
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，你可以使用 `inline` 指令。请注意，使用内联绘图时，你无法在创建后修改它们，这与独立的 Matplotlib 窗口不同：

```python
%matplotlib inline
```

无论你是交互式地使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### 注意

你会发现许多 Matplotlib 示例使用 `pylab`。Pylab 是一个便捷模块，它将 `matplotlib.pyplot`（用于绘图）和 NumPy 批量导入到单个命名空间中。Pylab 现在基本已被弃用，即使没有弃用，我仍然建议避免使用这个命名空间，并显式地合并导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 Pandas 不是强制性的，但 Matplotlib 被设计为与它们良好协作，能够处理 NumPy `array`，并因此也能处理 Pandas `Series`。

创建内联绘图的能力是享受与 Matplotlib 交互的关键，我们在 IPython 中通过以下“魔术”^(2) 指令实现这一点：

```python
In [0]: %matplotlib inline
```



你的 Matplotlib 图表现在将被整合到你的 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebook 中，图表会被嵌入到活动单元格内。

#### 修改图表

在内联模式下，当一个 IPython 单元格或（多行）输入运行后，绘图上下文会被刷新。这意味着你无法使用 `gcf`（获取当前图形）方法来修改前一个单元格或输入中的图表，而必须在一个新的输入/单元格中重复所有绘图命令，并包含任何添加或修改。

#### 使用 Pyplot 的全局状态进行交互式绘图

`pyplot` 模块提供了一个你可以交互式操作的全局状态。^(3) 这旨在用于交互式数据探索，在创建简单图表（通常包含单个图形）时效果最佳。`pyplot` 很方便，你将看到的许多示例都会使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后会看到）则更能发挥其优势。在演示全局绘图的使用之前，让我们借助 Panda 有用的 `period_range` 方法创建一些要显示的随机数据：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') 
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

创建一个包含 200 个日（`d`）元素的 Pandas `datetime` 索引，从当前时间（`datetime.now()`）开始。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

将 `datetime` 索引转换为 Python `datetimes`。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

创建三个 200 元素的随机数组，并沿 0 轴求和。

我们现在有了一个包含 200 个时间槽的 y 轴，以及三个用于互补 x 值的随机数组。这些作为单独的参数传递给 `(line)plot` 方法：

```
plt.plot(x, y)
```

这将生成如图 5-1 所示的、并非特别引人注目的图表。注意 Matplotlib 如何自然地处理多维 NumPy 线数组。

![dvpj 1001](img/dvpj_1001.png)

#### 图 5-1. 默认折线图

尽管普遍认为 Matplotlib 的默认设置并不理想，但其优势之一在于你可以进行大量的自定义。这就是为什么存在一个丰富的图表库生态系统，它们用更好的默认值、更具吸引力的配色方案等对 Matplotlib 进行了封装。让我们通过使用原生 Matplotlib 来定制我们的默认图表，看看其中一些自定义操作。

## 配置 Matplotlib

Matplotlib 提供了广泛的[配置](http://bit.ly/1ZWSMKA)，可以在 [`matplotlibrc` 文件](http://bit.ly/1UTaxJ1)中指定，也可以通过类似字典的 `rcParams` 变量动态指定。这里我们更改绘图线条的宽度和默认颜色：

```
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

你可以在[主站点](http://bit.ly/21r1YHF)找到一个示例 `matplotlibrc` 文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

## 设置图形大小

如果你的图表默认可读性差或宽高比不理想，你可能需要更改其大小。默认情况下，Matplotlib 使用英寸作为绘图大小单位。考虑到 Matplotlib 可以保存到的众多后端（通常基于矢量图形），这是合理的。这里我们使用 `pyplot` 将图形大小设置为八乘四英寸，使用 `rcParams` 和 `gcf`：

```
#### set figure size to 8 by 4 inches
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## 使用点，而非像素

Matplotlib 使用点（points）而非像素（pixels）来测量其图形的大小。这是印刷质量出版物公认的度量标准，而 Matplotlib 正是用来生成出版级图像的。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整此值。这个数字越高，图像质量越好。对于在 IPython 会话期间交互式显示的内联图形，其分辨率通常是用于生成图表的后端引擎（例如 Qt、WXAgg、tkinter）的产物。有关后端的解释，请参见[此处](https://matplotlib.org/stable/tutorials/introductory/usage.html#backend)。

## 标签和图例

图 5-1 除了其他内容外，还需要告诉我们这些线条的含义。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它也是高度可配置的。标记我们的三条线涉及一点间接性，因为 `plot` 方法只接受一个标签，并将其应用于生成的所有线条。有用的是，plot 命令会返回所有创建的 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

```
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

[`legend`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.legend.html) 方法可以设置标签、建议图例框的位置，并配置许多其他内容：

```
plt.legend(plots, ('foo', 'bar', 'baz'), 
           loc='best', 
           framealpha=0.5, 
           prop={'size':'small', 'family':'monospace'}) 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO2-1)

为我们的三个绘图设置标签。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO2-2)

使用 `best` 位置应能避免遮挡线条。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO2-3)

设置图例的透明度。

![4](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO2-4)

这里我们调整图例的字体属性。^(4)

## 标题和坐标轴标签

为你的坐标轴添加标题和标签非常简单：

```
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 `figtext` 方法添加一些文本：^(5)

```
plt.figtext(0.995, 0.01, 
            u'© Acme designs 2021',
            ha='right', va='bottom') 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

文本相对于图形大小的位置。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

水平（`ha`）和垂直（`va`）对齐方式。

完整代码见示例 5-1，生成的图表见图 5-2。

### 示例 5-1. 自定义折线图

```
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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO4-1)

这将为图形添加一个点状网格，标记坐标轴刻度。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

[`tight_layout` 方法](http://bit.ly/1Qc75KX)应能保证你所有的绘图元素都在图形框内。否则，你可能会发现刻度标签或图例被截断。

![dvpj 1002](img/dvpj_1002.png)

#### 图 5-2. 自定义折线图



我们在示例 5-1 中使用了`tight_layout`方法来防止图表元素被遮挡或截断。已知`tight_layout`在某些系统上（特别是 OS X）可能会引起问题。如果您遇到任何问题，这个[问题讨论帖](https://github.com/matplotlib/matplotlib/issues/1852)可能会有所帮助。目前，最好的建议是在当前图形上使用`set_tight_layout`方法：

```
plt.gcf().set_tight_layout(True)
```

## 保存你的图表

Matplotlib 的一个亮点在于保存图表，它提供了多种输出格式。^(6) 可用的格式取决于后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。

保存操作非常简单：

```
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用`format="svg"`来显式设置格式，但 Matplotlib 能识别*.svg*后缀。为避免标签被截断，请使用`tight_layout`方法。^(7)

## 图形与面向对象的 Matplotlib

如上所示，交互式地操作 Pyplot 的全局状态对于快速数据草图和单图工作来说效果很好。但是，如果你想对图表有更多控制，Matplotlib 的`figure`和`axes`面向对象编程方法才是正道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的 Matplotlib，我们处理的是一个`figure`，你可以将其视为一个绘图区域，其中嵌入了一个或多个坐标轴（或图表）。`figure`和`axes`都有可以独立指定的属性。从这个意义上说，前面讨论的交互式`pyplot`路径是在全局图形的单个坐标轴上绘图。

我们可以使用 Pyplot 的`figure`方法创建一个图形：

```
fig = plt.figure(
          figsize=(8, 4), # figure size in inches
          dpi=200, # dots per inch
          tight_layout=True, # fit axes, labels, etc. to canvas
          linewidth=1, edgecolor='r' # 1 pixel wide, red border
          )
```

如你所见，图形与全局`pyplot`模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即`fig.text()`与`plt.fig_text()`相对）。每个`figure`可以有多个坐标轴，每个坐标轴类似于单个全局绘图状态，但具有显著优势：一个图形上可以存在多个坐标轴，每个坐标轴都有独立的属性。

### 坐标轴与子图

`figure.add_axes`方法允许精确控制坐标轴在图形中的位置（例如，使你能够将一个较小的图表嵌入主图中）。图表元素的定位使用 0 → 1 的坐标系，其中 1 代表图形的宽度或高度。你可以使用一个四元素列表或元组来指定位置，设置左下角和右上角边界[bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]：

```
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

示例 5-2 展示了使用我们的随机测试数据，将较小的坐标轴插入较大坐标轴所需的代码。结果如图 5-3 所示。

#### 示例 5-2. 使用 figure.axes 插入图表

```
fig = plt.figure(figsize=(8,4))
#### --- Main Axes
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
#### --- Inserted Axes
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' for green
ax.set_xticks([]); 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

这选择了我们随机 NumPy y 数据的第一列。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

移除了我们嵌入图表的 x 刻度和标签。

![dvpj 1003](img/dvpj_1003.png)

#### 图 5-3. 使用 figure.add_axes 插入的图表

尽管`add_axes`为我们微调图表外观提供了很大空间，但大多数时候，Matplotlib 内置的网格布局系统让工作变得轻松得多。^(8) 最简单的选项是使用`figure.subplots`，它允许你指定等大小图表的行-列布局。如果你想要一个包含不同大小图表的网格，`gridspec`模块是你的首选。

不带参数调用`subplots`会返回一个带有单个坐标轴的图形。这在使用上最接近 Pyplot 状态机。示例 5-3 展示了与示例 5-1 中`pyplot`演示等效的图形和坐标轴，生成图 5-2 中的图表。注意`figure`和`axes`的“setter”方法的使用。

#### 示例 5-3. 使用单个图形和坐标轴绘图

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

调用`subplots`并指定行数（`nrows`）和列数（`ncols`）的参数（如示例 5-4 所示）允许多个图表放置在网格布局上（结果见图 5-4）。`subplots`调用返回图形和一个坐标轴数组，按行-列顺序排列。在示例中，我们指定了一列，因此`axes`是一个包含三个堆叠坐标轴的单个数组。我们利用 Python 便捷的`zip`方法生成三个包含线条数据的字典。[`zip`](https://docs.python.org/3.3/library/functions.html#zip)接受长度为*n*的列表或元组，并返回*n*个列表，通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在`for`循环中，我们使用`enumerate`提供一个索引`i`，我们用它按行选择一个坐标轴，并使用我们打包好的`labelled_data`来提供绘图属性。

注意`subplots`调用中指定的共享 x 轴和 y 轴。这使得三个图表的比较变得容易，特别是在现在已归一化的 y 轴上。为避免冗余的 x 标签，我们只在最后一行调用`set_xlabel`，使用 Python 便捷的负索引。

#### 示例 5-4. 使用子图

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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO6-1)

指定一个三行一列的子图网格。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO6-2)

我们希望共享 x 轴和 y 轴，自动调整范围以便于比较。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO6-3)

将 y 转换为行-列格式，并将线条数据、标签和线条颜色打包在一起。

![4](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

为共享的 x 轴中的最后一个添加标签。

现在我们已经介绍了 IPython 和 Matplotlib 交互的两种方式：使用全局状态（通过`plt`访问）和面向对象 API，接下来让我们看看一些用于探索数据集的常见图表类型。

![dvpj 1004](img/dvpj_1004.png)

#### 图 5-4. 三个子图

## 图表类型



除了刚刚演示的折线图，Matplotlib 还提供了多种图表类型。现在我将演示几种在探索性数据可视化中常用的图表。

## 条形图

朴素的条形图是许多可视化数据探索的常用工具。与大多数 Matplotlib 图表一样，它提供了大量的自定义选项。我们现在将介绍几个变体，让你了解其基本用法。

示例 5-5 中的代码生成了图 5-5 中的条形图。注意，你必须指定自己的条形和标签位置。这种灵活性深受 Matplotlib 核心用户的喜爱，而且很容易掌握。不过，这类事情有时会变得繁琐。在这里编写一些辅助方法是轻而易举的，而且有许多库对 Matplotlib 进行了封装，使其更加用户友好。正如我们将在第 6 章中看到的，Pandas 内置的基于 Matplotlib 的绘图方法使用起来要简单得多。

### 示例 5-5. 一个简单的条形图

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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO7-1)

这里我们创建了中间的条形位置，两个 `bar_width` 的距离。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO7-2)

这将刻度标签放置在条形的中间。

![dvpj 1005](img/dvpj_1005.png)

#### 图 5-5. 一个简单的条形图

多组条形图特别有用。在示例 5-6 中，我们添加了一些国家数据（一个虚构的 Barland），并使用 `subplots` 方法生成分组条形图（参见图 5-6）。我们再次手动指定条形位置，添加了两组条形——这次使用 `ax.bar`。注意，我们的坐标轴 x 限制会自动以 0.5 为增量进行合理调整：

```
ax.get_xlim()
#### Out: (-0.5, 3.5)
```

如果自动缩放无法达到预期效果，请使用相应的设置方法（本例中为 `set_xlim`）。

### 示例 5-6. 创建分组条形图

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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO8-1)

对于宽度为 `1` 的两组条形，这个条形宽度提供了 0.1 的条形间距。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib 支持标准 HTML 颜色，接受十六进制值或颜色名称。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

我们使用 `pad` 参数来指定图形周围的间距，作为字体大小的分数。

![4](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

这将以 200 点每英寸的高分辨率保存图形。

![dvpj 1006](img/dvpj_1006.png)

#### 图 5-6. 分组条形图

使用水平条形图通常很有用，特别是当条形很多和/或你使用刻度标签时，如果放在同一行，刻度标签可能会相互重叠。将图 5-6 旋转过来很容易，只需将 `bar` 方法替换为其水平对应方法 `barh`，并交换坐标轴标签和限制即可（参见图 5-7）。

### 示例 5-7. 将示例 5-6 转换为水平条形图

```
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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO9-1)

要创建水平条形图，我们使用 `barh` 代替 `bar`。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

水平图表需要交换水平轴和垂直轴。

![dvpj 1007](img/dvpj_1007.png)

#### 图 5-7. 将条形图旋转

在 Matplotlib 中实现堆叠条形图很容易。^(9) 示例 5-8 将图 5-6 转换为堆叠形式；图 5-8 展示了结果。诀窍是使用 `bar` 的 `bottom` 参数，将升起的条形底部设置为前一组的顶部。

### 示例 5-8. 将示例 5-6 转换为堆叠条形图

```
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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO10-1)

`foo_data` 和 `bar_data` 条形组共享相同的 x 位置。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO10-2)

`bar_data` 组的底部是 `foo_data` 的顶部，从而形成堆叠条形图。

![dvpj 1008](img/dvpj_1008.png)

#### 图 5-8. 堆叠条形图

## 散点图

另一种有用的图表是散点图，它接受二维点数组，并提供点大小、颜色等选项。

示例 5-9 展示了快速绘制散点图的代码，使用 Matplotlib 自动缩放 x 和 y 限制。我们通过添加正态分布的随机数（标准差为 10）创建了一条带噪声的线。图 5-9 展示了生成的图表。

### 示例 5-9. 一个简单的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient 
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) 

fig.suptitle('A Simple Scatterplot')
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO11-1)

`randn` 生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后加上一个依赖于 x 的值。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

大小相等的 x 和 y 数组提供了点的坐标。

![dvpj 1009](img/dvpj_1009.png)

#### 图 5-9. 一个简单的散点图



我们可以通过传递一个标记大小数组和颜色索引数组到当前默认的颜色映射表，来调整单个点的大小和颜色。需要注意的一点是，我们指定的是标记边界框的面积，而不是圆的直径，这可能会让人困惑。这意味着，如果我们想让圆的直径加倍，必须将大小增加四倍。^(10) 在示例 5-10 中，我们为简单的散点图添加了大小和颜色信息，生成了图 5-10。

##### 示例 5-10\. 调整点的大小和颜色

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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO12-1)

这会为默认的颜色映射表生成 100 个介于 0 和 1 之间的随机颜色值。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

我们使用幂运算符 `**` 对介于 2 和 10 之间的值（我们标记的宽度范围）进行平方。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

我们使用 `alpha` 参数使我们的标记半透明。

![dvpj 1010](img/dvpj_1010.png)

###### 图 5-10\. 调整点的大小和颜色

#### Matplotlib 颜色映射表

Matplotlib 提供了种类繁多的颜色映射表，选择合适的颜色映射表可以显著提升可视化质量。详情请参阅[颜色映射表文档](https://matplotlib.org/stable/tutorials/colors/colormaps.html)。

### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中即散点图的 x 和 y 坐标。这条线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 与 NumPy 交互的好方法。

在示例 5-11 中，NumPy 非常有用的 `polyfit` 函数被用来为 x 和 y 数组定义的点生成最佳拟合线的梯度和常数。然后，我们在与散点图相同的坐标轴上绘制这条线（参见图 5-11）。

##### 示例 5-11\. 带回归线的散点图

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

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO13-1)

我们使用 NumPy 的一维 `polyfit` 来获取穿过我们随机点的最佳拟合线的梯度（`m`）和常数（`c`）。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

使用梯度和常数在散点图的坐标轴上绘制一条线（`y` = `mx` + `c`）。

![dvpj 1011](img/dvpj_1011.png)

###### 图 5-11\. 带回归线的散点图

在进行线性回归时，绘制置信区间通常是个好主意。这可以让人了解基于点的数量和分布，线拟合的可靠程度。置信区间可以通过 Matplotlib 和 NumPy 实现，但有点麻烦。幸运的是，有一个基于 Matplotlib 构建的库，它提供了用于统计分析和数据可视化的额外专用函数，并且在许多人看来，其外观比 Matplotlib 的默认设置要好得多。这个库就是 Seaborn，我们现在就来快速了解一下。

#### Seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中^(11)，并且对我们数据可视化者来说同样重要的是，它们能与 Pandas 良好协作：

*   [*Bokeh*](http://bokeh.pydata.org/en/latest/) 是一个交互式可视化库，面向 Web，生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。这是一项伟大的成就，其设计理念与 D3 类似。^(12)

但对于那种需要感受数据并建议可视化的交互式、探索性数据可视化，我推荐 [Seaborn](http://stanford.edu/~mwaskom/software/seaborn/index.html)。Seaborn 通过一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、Pandas 以及 Scipy 和[Statsmodels](http://statsmodels.sourceforge.net/stable/)中的统计例程良好协作。

Seaborn 的优点之一是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 的丰富工具来调整图表。从这个意义上说，它不是 Matplotlib 及相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 Seaborn，只需扩展你的标准 Matplotlib 导入：

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了多种绘图样式，可以通过调用带有样式键的 `use` 方法来调用。让我们将当前样式设置为 Seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以[在这里](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)查看所有可用的样式及其视觉效果。

Seaborn 的许多函数设计为接受 Pandas 的 `DataFrame`，允许你指定，例如，描述二维散点的列值。让我们使用示例 5-9 中现有的 x 和 y 数组来创建一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些包含 x（`'dummy_x'`）和 y（`'dummy_y'`）值列的 `data`。示例 5-12 演示了 Seaborn 专用的线性回归图 `lmplot` 的使用，它生成了图 5-12 中的图表。请注意，对于某些 Seaborn 图，要调整图形大小，我们需要传递以英寸为单位的大小（高度）和宽高比（宽度/高度）。另请注意，Seaborn 共享 `pyplot` 的全局上下文。

##### 示例 5-12\. 使用 Seaborn 的线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

`x` 和 `y` 参数指定了 `DataFrame` 数据中定义绘图点坐标的列名。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

要设置图形大小，我们提供以英寸为单位的高度和宽高比。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

Seaborn 共享 `pyplot` 全局上下文，允许你像保存 Matplotlib 图表一样保存其图表。

![dvpj 1012](img/dvpj_1012.png)

###### 图 5-12\. 使用 Seaborn 的线性回归图

正如你对一个强调图表美观性的库所期望的那样，Seaborn 允许大量的视觉自定义。让我们对图 5-12 的外观做一些更改，并将置信区间调整为 68%的[标准误差](https://en.wikipedia.org/wiki/Standard_error)估计（结果参见图 5-13）：



```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

提供散点图组件的关键字参数，将点的颜色设置为石板灰。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

提供折线图组件的关键字参数，设置线宽和样式。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

使用 Matplotlib 标记代码 `D` 将绘图标记设置为菱形。

![4](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

我们将置信区间设置为 68%，即标准误差估计值。

![dvpj 1013](img/dvpj_1013.png)

###### 图 5-13\. 自定义 Seaborn 散点图

Seaborn 提供了许多有用的绘图，超越了 Matplotlib 的基本功能集。让我们看看其中一个最有趣的，使用 Seaborn 的 `FacetGrid` 来绘制多维数据的反射图。

## FacetGrids

通常被称为“网格”或“格子”绘图，能够在数据集的不同子集上绘制同一图表的多个实例，是获得数据鸟瞰图的好方法。大量信息可以在一个图表中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 普及的[小多图](https://en.wikipedia.org/wiki/Small_multiple)相关。

`FacetGrid` 要求数据以 Pandas `DataFrame` 的形式存在（参见[待添加链接]），并采用 ggplot 的创建者 Hadley Whickam 所称的“整洁”形式，这意味着 `DataFrame` 中的每一列应该是一个变量，每一行是一个观测值。

让我们使用 Seaborn 的测试数据集之一 Tips^(13) 来展示 `FacetGrid` 的实际应用。Tips 是一个小型数据集，显示了小费在不同维度（如星期几或顾客是否吸烟）上的分布。首先，我们使用 `load_dataset` 方法将 Tips 数据集加载到 Pandas `DataFrame` 中：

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

要创建一个 `FacetGrid`，我们指定 `tips` `DataFrame` 和一个感兴趣的列，例如顾客的吸烟状态。此列将用于创建我们的绘图组；在本例中，为 `'smoker=Yes'` 和 `'smoker=No'`。然后我们使用网格的 `map` 方法创建多个散点图，显示小费金额与总账单的关系。

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map` 接受一个绘图类（本例中为 `scatter`）和两个（`tips`）此散点图所需的维度。

这将生成如图 5-14 所示的两个散点图，每个吸烟状态一个，显示小费和总账单的相关性。

![dvpj 1014](img/dvpj_1014.png)

###### 图 5-14\. 使用散点图的 Seaborn FacetGrid

我们可以通过指定散点图中使用的标记来包含 `tips` 数据的另一个维度。让我们为女性设置红色菱形，为男性设置蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

为 `sex` 维度添加标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设置为红色和蓝色。

![dvpj 1015](img/dvpj_1015.png)

###### 图 5-15\. 使用菱形和方形标记按性别区分的散点图

我们可以使用行以及列来按维度创建数据子集。结合两者，借助 `regplot`^(14)，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

添加时间行以按午餐和晚餐区分小费。

图 5-16 显示了四个 `regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。图表标题显示了所使用的数据子集，每行具有相同的时间和吸烟状态。

![dvpj 1016](img/dvpj_1016.png)

###### 图 5-16\. 可视化五个维度

我们可以使用在示例 5-12 中看到的 `lmplot` 来实现相同的效果，它封装了 `FacetGrid` 和 `regplot` 的功能以方便使用。以下代码生成图 5-16。

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",\
markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

注意这里使用了 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `kws_hue` 字典。

`lmplot` 提供了一种生成 `FacetGrid` `regplot` 的便捷方式，但 `FacetGrid` 的 `map` 允许你使用 Seaborn 和 Matplotlib 图表的全部功能在维度子集上创建绘图。这是一种非常强大的技术，也是深入挖掘数据的好方法。

## Pairgrids

Pairgrids 是另一种相当酷的 Seaborn 绘图类型，提供了一种快速评估多维数据的方法。与 `FacetGrid` 不同，你不是将数据集分成子集，然后通过指定维度进行比较。使用 Pairgrids，数据集的维度在方形网格中进行成对比较。默认情况下，所有维度都会被比较，但你可以通过在声明 Pairgrid 时向 `vars` 参数提供列表来指定哪些维度被绘制。^(15)

让我们使用经典的 Iris 数据集来演示这种成对比较的实用性，该数据集显示了包含三种鸢尾花物种成员的集合的一些重要统计数据。首先，我们加载示例数据集：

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

为了捕捉花瓣和花萼维度按物种划分的关系，我们首先创建一个 `PairGrid` 对象，将其色调设置为 `species`，然后使用其映射方法在成对网格的对角线和非对角线上创建绘图，生成图 5-17 中的图表。

```
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

![1](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO20-1)



使用 Seaborn 的`set_theme`方法调整字体大小（参见[此处](https://seaborn.pydata.org/generated/seaborn.set_theme.html#seaborn.set_theme)查看所有可用调整项的完整列表）。

![2](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

设置标记和子条形图按物种着色。

![3](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

将物种维度的直方图放置在网格的对角线上。

![4](img/#ch05.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

使用标准散点图比较对角线上的维度。

如图 5-17 所示，仅需几行 Seaborn 代码，就能创建出信息丰富的图表集，展示不同鸢尾花指标之间的相关性。这种图表被称为[散点图矩阵](http://bit.ly/1XuexDu)，是发现多变量数据集中变量对之间线性相关性的绝佳方式。目前，网格中存在冗余：例如，`sepal_width-petal_length`和`petal_length-septal_width`的图表。`PairGrid`为你提供了利用主对角线上方或下方冗余图表来提供数据不同视角的机会。更多示例请查看[Seaborn 文档](http://stanford.io/1YydS2V)。^(16)

本节我介绍了一些 Seaborn 图表，在下一章探索诺贝尔奖数据集时，你还会看到更多。但 Seaborn 还有许多其他非常便捷且功能强大的绘图工具，主要具有统计性质。如需进一步研究，我建议从[Seaborn 主文档](http://stanford.io/28L8ezk)入手。那里有一些不错的示例、文档完善的 API 以及一些优秀的教程，可以补充你在本章学到的内容。

![dvpj 1017](img/dvpj_1017.png)

###### 图 5-17\. 鸢尾花度量的 Pairgrid 汇总

## 总结

本章介绍了 Python 的绘图利器 Matplotlib。这是一个庞大、成熟的库，拥有丰富的文档和活跃的社区。如果你有特定的定制需求，很可能已经存在相关的示例。我建议启动一个[Jupyter Notebook](http://jupyter.org)，用数据集动手实践一下。

我们看到了 Seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优的美学设计。它还允许访问 Matplotlib 的图形和坐标轴内部结构，以便在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 Pandas 来探索我们刚刚抓取和清洗的诺贝尔奖数据集。我们将使用本章演示的一些图表类型，并了解一些实用的新图表。

^(1) 如果启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 OS X 且`%matplotlib qt`不起作用，请尝试`%matplotlib osx`）。

^(2) IPython 拥有大量此类函数，为标准 Python 解释器提供了许多有用的额外功能。请在[IPython 网站](https://ipython.org/ipython-doc/dev/interactive/tutorial.html)上查看。

^(3) 这受到了[Matlab](http://uk.mathworks.com/products/matlab/)的启发。

^(4) 更多详情请参阅[文档](https://matplotlib.org/stable/api/font_manager_api.html)。

^(5) 详情请参阅[Matplotlib 网站](http://bit.ly/1YyaMMr)。

^(6) 除了提供多种格式外，它还理解[LaTex](https://www.latex-project.org/)数学模式，这意味着你可以在标题、图例等中使用数学符号。这是 Matplotlib 深受学术界喜爱的原因之一，因为它能够生成期刊质量的图像。

^(7) 更多详情请参阅[Matplotlib 网站](https://matplotlib.org/stable/tutorials/intermediate/tight_layout_guide.html)。

^(8) 便捷的`tight_layout`选项假定网格布局的子图。

^(9) 堆叠条形图是否是理解数据分组的特别好的方式，这一点值得商榷。请参阅[Solomon Messing 的博客](https://solomonmg.github.io/post/whento-use-stacked-barcharts/)，其中有一篇很好的讨论和一个“良好”使用的例子。

^(10) 设置标记大小（而非宽度或半径）实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。

^(11) 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们对于任何封装库来说都是一个容易实现的优化。

^(12) D3 和 Bokeh 都向经典可视化著作——Leland Wilkinson 的*《图形语法》*（Springer 出版社）致敬。

^(13) Seaborn 提供了一些便捷的数据集，你可以在[GitHub](https://github.com/mwaskom/seaborn-data)上找到。

^(14) `regplot`等同于示例 5-12 中使用的`lmplot`。后者为了方便，结合了`regplot`和`FacetGrid`。

^(15) 还有`x_vars`和`y_vars`参数，允许你指定非方形网格。

^(16) 对于好奇的读者，[bl.ocks.org 网站](https://bl.ocks.org/mbostock/3213173)上有一个构建散点图矩阵的 D3 示例。

# 第 6 章\. 使用 Pandas 探索数据

在上一章中，我们清洗了从维基百科抓取的诺贝尔奖数据集（[链接待定]）。现在是时候开始探索我们崭新的数据集了，寻找有趣的模式、可讲述的故事，以及其他可能构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以获得对建议可视化的整体概念。示例 6-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

##### 示例 6-1\. 我们清洗后的诺贝尔奖数据集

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

示例 6-1 中的数据暗示了许多我们可能想要研究的*故事*，其中包括：

*   获奖者中的性别差异

*   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）

*   个人获奖者的详细信息，例如他们获奖时的平均年龄或预期寿命

*   使用`born_in`和`country`字段，追踪从出生地到入籍国家的地理旅程

这些研究方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了玛丽·居里，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量（而非绝对数量）最多？”，以及“奖项的国家分布是否存在历史趋势，即从旧的（科学）世界（欧洲大国）向新的（美国和崛起的亚洲国家）的权力交接？”在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

## 开始探索

为了开始我们的探索，让我们从命令行启动一个 Jupyter notebook：



```
$ jupyter notebook
```

我们将使用*魔法* `matplotlib` 命令来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块集合：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在，我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形尺寸、字体和其他设置*之前*更改样式：

```
matplotlib.style.use('seaborn') 

plt.rcParams['figure.figsize'] = (8, 4) 
plt.rcParams['font.size'] = '12'
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO1-1)

我们将使用 seaborn 主题来绘制图表，可以说它比 Matplotlib 的默认主题更具吸引力。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO1-2)

将默认绘图尺寸设置为八英寸乘四英寸。

在[待补充链接]的末尾，我们将清理后的数据集保存为一个 `json` 文件。让我们将清理后的数据加载到 Pandas `DataFrame` 中，准备开始探索。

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

现在运行 `df.info()` 应该会显示两个日期时间列：

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) 是世界用来校准时钟和时间的主要时间标准。几乎总是希望遵循此标准进行工作。

`to_datetime` 通常无需额外参数即可工作，但值得检查转换后的列以确保无误。在我们的诺贝尔奖数据集中，一切检查无误。

## 使用 Pandas 绘图

Pandas 的 `Series` 和 `DataFrame` 都具有集成的绘图功能，它封装了最常见的 Matplotlib 图表，其中一些我们在上一章中已经探讨过。这使得在与 `DataFrame` 交互时，可以轻松获得快速的可视化反馈。如果你想可视化一些稍微复杂的内容，Pandas 容器可以与原生 Matplotlib 良好配合。你也可以使用标准的 Matplotlib 自定义设置来调整 Pandas 生成的图表。

让我们看一个 Pandas 集成绘图的示例，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配并不平等。让我们通过对 *gender* 类别使用条形图来快速感受这种差异。示例 6-2 生成了 图 6-1，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

##### 示例 6-2\. 使用 Pandas 的集成绘图查看性别差异

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dvpj 1101](img/dvpj_1101.png)

###### 图 6-1\. 按性别划分的奖项数量

在 示例 6-2 中，由性别组的 `size` 方法生成的 `Series` 具有自己的集成 `plot` 方法，该方法将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female     47
male      811
dtype: int64
```

除了默认的折线图外，Pandas 的 `plot` 方法还接受一个 `kind` 参数，用于选择其他可能的图表类型。其中更常用的有：

*   `bar` 或 `barh`（*h* 代表水平）用于条形图

*   `hist` 用于直方图

*   `box` 用于箱线图

*   `scatter` 用于散点图

你可以在[文档](http://pandas.pydata.org/pandas-docs/stable/visualization.html#other-plots)中找到 Pandas 集成图表的完整列表，以及一些以 `DataFrame` 和 `Series` 作为参数的 Pandas 绘图函数。

让我们扩展对性别差异的研究，并开始扩展我们的绘图知识。

## 性别差异

让我们按奖项类别分解 图 6-1 中显示的性别数字。Pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键访问。

```
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO3-1)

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

我们可以直接绘制这个多索引 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平条形图。此代码生成 图 6-2：

```
by_cat_gen.size().plot(kind='barh')
```

![dvpj 1102](img/dvpj_1102.png)

###### 图 6-2\. 绘制多键组

图 6-2 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进图表，使这些差异更清晰。

### 展开组

图 6-2 不是最容易阅读的图表，即使我们改进了条形的排序。方便的是，Pandas `Series` 有一个很酷的 `unstack` 方法，它接受多个索引——在这种情况下是性别和类别——并分别将它们用作列和索引，以创建一个新的 `DataFrame`。绘制这个 `DataFrame` 会得到一个更实用的图表，因为它按性别比较奖项获得情况。以下代码生成 图 6-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![dvpj 1103](img/dvpj_1103.png)

###### 图 6-3\. 展开后的组大小 Series

让我们通过按女性获奖者数量（从低到高）对条形组进行排序，并添加一个总获奖者条形组进行比较，来改进 图 6-3。示例 6-3 生成 图 6-4 中的图表。

##### 示例 6-3\. 对性别组进行排序和求和



```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1) 
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True) 
cat_gen_sz[['female', 'total', 'male']].plot(kind='barh')
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO4-1)

计算男性和女性的总数。`axis` 参数为 `0` 时表示按索引求和，为 `1` 时表示按列求和。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO4-2)

使用 `female` 字段对行进行排序，从低到高。

![dvpj 1104](img/dvpj_1104.png)

###### 图 6-4\. 按女性获奖者数量排序的条形图

忽略经济学——诺贝尔奖类别中一个近期且有争议的新增项，图 6-4 显示，男性和女性获奖者数量差异最大的是物理学，只有两位女性获奖者。让我们回顾一下她们是谁：

```
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]

Out:
                       name    country  year
269    Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie         Poland  1903
```

虽然大多数人都听说过玛丽·居里——她实际上是四位获得两次诺贝尔奖的杰出获奖者之一，但很少有人听说过玛丽亚·格佩特-梅耶。^(1) 鉴于鼓励女性投身科学的推动，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点关于玛丽亚·格佩特-梅耶的事迹。

## 历史趋势

看看近年来女性获奖比例是否有任何增长会很有趣。一种可视化方式是使用随时间变化的分组条形图。让我们快速绘制一个图，使用 `unstack`，如图 6-3 所示，但使用年份和性别列。

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 6-5 中生成的难以阅读的图表仅具有功能性。可以观察到女性获奖分布的趋势，但该图存在许多问题。让我们利用 Matplotlib 和 Pandas 卓越的灵活性来修复它们。

![dvpj 1105](img/dvpj_1105.png)

###### 图 6-5\. 按年份和性别划分的奖项

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为条形图的每个条形或条形组添加标签，这在我们百年奖项的情况下会造成标签混乱。我们需要的是能够根据需要稀疏化轴标签数量的能力。在 Matplotlib 中有多种方法可以做到这一点；我将演示我发现最可靠的一种。这是你会想要重用的那种东西，所以将其放入一个专用函数中是合理的。示例 6-4 展示了一个减少 x 轴刻度数量的函数。

##### 示例 6-4\. 减少 x 轴标签数量

```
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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO5-1)

获取 x 轴刻度的现有位置和标签，目前每个条形一个。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO5-3)

以 `tick_gap`（默认 `10`）的间隔设置新的刻度位置和标签。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO5-5)

旋转标签以提高可读性，默认为向上对角线方向。

除了需要减少刻度数量外，图 6-5 中的 x 轴范围不连续，缺少了二战期间的 1939–1945 年，当时没有颁发诺贝尔奖。我们希望看到这样的间隙，因此我们需要手动设置 x 轴范围，以包含从诺贝尔奖开始到当前的所有年份。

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

为了看到奖项分布中的任何间隙，我们所要做的就是用一个包含完整年份范围的索引来重新索引这个 `Series`：

```
new_index = pd.Index(np.arange(1901, 2015), name='year') 
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index) 
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO6-1)

这里我们创建了一个名为 `year` 的完整范围索引，覆盖了所有诺贝尔奖年份。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO6-2)

我们用新的连续索引替换了不连续的索引。

图 6-5 的另一个问题是条形数量过多。虽然我们确实得到了并排的男性和女性条形，但它看起来很乱，并且有混叠伪影。最好有专门的男性和女性图表，但堆叠起来以便于比较。我们可以使用在“坐标轴和子图”中看到的子图方法来实现这一点，使用 Pandas 数据，但使用我们的 Matplotlib 知识自定义绘图。示例 6-5 展示了如何做到这一点，生成图 6-6 中的图表。

##### 示例 6-5\. 按年份堆叠的性别奖项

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO7-1)

创建两个坐标轴，位于一个两（行）乘一（列）的网格上。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO7-2)

我们将共享 x 轴和 y 轴，这将使两个图表之间的比较变得合理。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO7-3)

我们为坐标轴的条形图（`bar`）方法提供连续的年份索引和未堆叠的性别列。

![dvpj 1106](img/dvpj_1106.png)

###### 图 6-6\. 按年份和性别划分的奖项，位于两个堆叠的坐标轴上

因此，我们对性别分布调查的结论是存在巨大差异，但如图 6-6 所示，近年来略有改善。此外，由于经济学是一个异常值，科学领域的差异最大。考虑到女性获奖者数量相当少，这里没有更多可看的了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现可用于可视化。

## 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这在 Pandas 中用一行代码就能轻松完成，这里为了便于阅读而拆分：

```
df.groupby('country').size().order(ascending=False)\
        .plot(kind='bar', figsize=(12,4))
```

这产生了图 6-7，显示美国获得了大部分奖项。



奖项的绝对数量必然会偏向人口众多的国家。让我们来看一个更公平的比较，即人均获奖情况。

![dvpj 1107](img/dvpj_1107.png)

###### 图 6-7\. 各国获奖绝对数量

## 人均获奖者

获奖者的绝对数量必然会偏向较大的国家，这就引出了一个问题：如果我们考虑人口规模，这些数字会如何变化？为了检验人均获奖情况，我们需要将绝对获奖数量除以人口规模。在“获取诺贝尔数据可视化的国家数据”中，我们从网上下载了一些国家数据并存储到 MongoDB 中。现在让我们检索它，并用它来生成一个相对于人口规模的奖项图表。

首先，让我们获取国家分组的大小，以国家名称作为索引标签：

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...
```

现在，让我们将国家数据加载到 `DataFrame` 中，并回顾一下它包含的数据：

```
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

我们的国家数据集已经以其 `name` 列作为索引。如果我们向其添加 `ngsz` 国家分组大小 `Series`（该 Series 也具有国家名称索引），两者将基于共享索引进行合并，从而为我们的国家数据添加一个新的 `nobel_wins` 列。然后，我们可以通过将其除以人口规模来创建 `nobel_wins_per_capita` 列：

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

现在我们只需要按新的 `nobel_wins_per_cap` 列对 `df_countries` `DataFrame` 进行排序，并绘制人均诺贝尔奖获奖情况，生成图 6-8。

```
df.countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

![dvpj 1108](img/dvpj_1108.png)

###### 图 6-8\. 各国人均获奖数量

这显示加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://en.wikipedia.org/wiki/Derek_Walcott)的故乡，其仅 17.5 万的人口使其拥有很高的人均诺贝尔奖数量。

让我们通过筛选获奖超过两次的国家来看看较大国家的情况：

```
df_countries[df_countries.nobel_wins > 2]\
        .sort_values(by='nobel_wins_per_capita', ascending=False)\
        .nobel_wins_per_capita.plot(kind='bar')
```

图 6-9 中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其体量。

![dvpj 1109](img/dvpj_1109.png)

###### 图 6-9\. 各国人均获奖数量，筛选出获奖三次或以上的国家

将国家奖项计数的衡量标准从绝对数量改为人均数量会产生很大差异。现在让我们稍微细化一下搜索，重点关注奖项类别，看看能否从中发现一些有趣的细节。

## 按类别划分的奖项

让我们深入研究一下绝对奖项数据，看看按类别的获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，展开结果 `Series`，然后绘制结果 `DataFrame` 的各列。首先，我们获取按国家分组的类别大小：

```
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

然后，我们使用 `nat_cat_sz` `DataFrame` 为六个诺贝尔奖类别生成子图：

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO8-1)

`iteritems` 以 (列标签, 列) 元组的形式返回 `DataFrame` 列的迭代器。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO8-2)

`order` 通过首先创建副本来对列的 `Series` 进行排序。它等同于 `sort(inplace=False)`。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO8-3)

`tight_layout` 应能防止子图之间的标签重叠。如果你在使用 `tight_layout` 时遇到任何问题，请参阅“标题和坐标轴标签”的结尾部分。

这将生成图 6-10 中的图表。

图 6-10 中有几个有趣的细节：美国在经济学奖上的压倒性主导地位，反映了二战后的经济共识；以及法国在文学奖上的领先地位。

![dvpj 1110](img/dvpj_1110.png)

###### 图 6-10\. 按国家和类别划分的奖项

## 奖项分布的历史趋势

既然我们知道了按国家划分的奖项汇总统计，那么奖项分布是否存在任何有趣的历史趋势？让我们用一些折线图来探索一下。

首先，让我们将默认字体大小增加到 20 点，以使图表标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新展开的 `DataFrame`。与之前一样，我们添加一个 `new_index` 以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的历史累计总和。我们可以进一步探索各个类别的趋势，但现在我们将查看所有类别的总和。Pandas 有一个方便的 `cumsum` 方法正是用于此目的。让我们提取美国列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成图 6-11 中的图表。

![dvpj 1111](img/dvpj_1111.png)

###### 图 6-11\. 美国获奖者的累计总和随时间变化

折线图中的空白处是字段为 `NaN` 的地方，即美国没有获奖的年份。`cumsum` 算法在此处返回 `NaN`。让我们用零填充这些空白以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成图 6-12 中更清晰的图表。

![dvpj 1112](img/dvpj_1112.png)

###### 图 6-12\. 美国获奖者的累计总和随时间变化

让我们将美国的获奖率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO9-1)

获取国家列名列表并移除 United States。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO9-2)



使用我们的非美国国家名称列表创建一个`'Not_US'`列，该列是`not_US`列表中所有国家奖项的总和。

此代码生成图 6-13 所示的图表。

![dvpj 1113](img/dvpj_1113.png)

###### 图 6-13\. 美国与世界其他地区的奖项收获

其中`'Not_US'`的收获显示出在奖项年份上的稳步增长，而美国则在第二次世界大战结束前后显示出快速增长。让我们进一步调查这一点，看看地区差异。我们将重点关注北美、欧洲和亚洲的两三个最大赢家：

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO10-1)

我们通过选择三大洲中最大的两三个赢家创建了我们的洲际国家列表。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO10-2)

为`regions`列表中的每个`dict`创建一个带有地区标签的新列，对其`countries`成员求和。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO10-3)

绘制所有新地区列的累积总和。

这给出了图 6-14 中的图表。亚洲的奖项收获率多年来略有增加，但值得注意的主要一点是北美在 1940 年代中期左右奖项的巨大增加，在 1980 年代中期左右在总奖项上超过了正在下降的欧洲。

![dvpj 1114](img/dvpj_1114.png)

###### 图 6-14\. 按地区划分的历史奖项趋势

让我们通过总结 16 个最大赢家（不包括异常的美国）的奖项率来提高之前国家图表的分辨率：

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO11-1)

将我们的国家组从最高到最低的获奖数量进行排序。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO11-2)

获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴以进行标准化比较。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO11-4)

从第二行（1）开始枚举排序后的索引，排除美国（0）。

![4](img/#ch06.xhtml_co_exploring_data_with_pandas_CO11-5)

选择`nat`国家名称列，并在网格坐标轴`ax`上绘制其奖项的累积总和。

这产生了图 6-15，显示了一些国家如日本、澳大利亚和以色列在历史上呈上升趋势，而其他国家则趋于平缓。

![dvpj 1115](img/dvpj_1115.png)

###### 图 6-15\. 美国之后 16 个最大国家赢家的奖项率

总结国家奖项率随时间变化的另一种好方法是使用热图，并将总数除以十年。Seaborn 库提供了一个很好的热图。让我们导入它并使用其`set`方法通过缩放来增加其标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分成块也称为[*分箱*](https://en.wikipedia.org/wiki/Data_binning)，因为它创建了数据的*箱*。Pandas 有一个方便的`cut`方法专门用于这项工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将`DataFrame`的`groupby`方法与`cut`的结果一起提供，它将按索引值的范围进行分组。以下代码产生图 6-16。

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO12-1)

获取我们从 1901 年开始的十年分箱范围（1901, 1911, 1921…）。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO12-2)

使用`bins`范围将我们的诺贝尔奖年份切割成十年，并将`precision`设置为`0`以给出整数年份。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO12-3)

在绘制热图之前，我们筛选出拥有超过两个诺贝尔奖的国家。

![4](img/#ch06.xhtml_co_exploring_data_with_pandas_CO12-4)

我们使用连续的*rocket_r*热图来突出差异。查看所有 Pandas 调色板[这里](https://seaborn.pydata.org/tutorial/color_palettes.html)。

图 6-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，在 1980 年代左右逐渐消失。

既然我们已经调查了诺贝尔奖国家，让我们把注意力转向个人获奖者。我们能利用手头的数据发现关于他们的任何有趣的事情吗？

![dvpj 1116](img/dvpj_1116.png)

###### 图 6-16\. 按十年划分的国家诺贝尔奖收获

## 获奖者的年龄和预期寿命

我们拥有所有获奖者的出生日期和其中 559 人的死亡日期。结合他们获奖的年份，我们拥有相当多的个人数据可供挖掘。让我们研究获奖者的年龄分布，并尝试了解获奖者的寿命。

### 获奖时的年龄

在[待添加链接]中，我们通过从获奖年份中减去获奖者的年龄，为我们的诺贝尔奖数据集添加了一个`'award_age'`列。一个快速简便的方法是使用 Pandas 的直方图来评估这种分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求年龄数据被分成 20 个箱。这产生了图 6-17，显示 60 岁出头是获奖的黄金时期，如果你在 100 岁之前还没有实现，那可能就不会发生了。注意 20 岁左右的异常值，这是最近授予的 17 岁和平奖获得者[马拉拉·优素福扎伊](https://en.wikipedia.org/wiki/Malala_Yousafzai)。

![dvpj 1117](img/dvpj_1117.png)

###### 图 6-17\. 获奖时的年龄分布

我们可以使用 Seaborn 的`displot`来更好地了解分布，在直方图上添加核密度估计（KDE）^(2)。以下单行代码产生图 6-18，显示我们的黄金时期在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dvpj 1118](img/dvpj_1118.png)

###### 图 6-18\. 获奖时的年龄分布，叠加了 KDE

[箱线图](https://en.wikipedia.org/wiki/Box_plot)是可视化连续数据的好方法，显示四分位数，第一个和第三个标记箱子的边缘，第二个四分位数（或中位数）标记箱子中的线。通常，如图 6-19 所示，水平端线（称为须端）表示数据的最大值和最小值。让我们使用 Seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```



这生成了图 6-19，该图显示按性别划分的分布相似，女性的平均年龄略低。需要注意的是，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![dvpj 1119](img/dvpj_1119.png)

###### 图 6-19\. 按性别划分的获奖者年龄

Seaborn 相当出色的`violinplot`将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成图 6-20。

```
sns.violinplot(data=df, x='gender', y='award_age')
```

![dvpj 1120](img/dvpj_1120.png)

###### 图 6-20\. 按性别划分的获奖年龄分布小提琴图

### 获奖者的预期寿命

现在，让我们通过从各自的出生日期中减去可用的死亡日期来研究诺贝尔奖获得者的寿命。我们将把这些数据存储在一个新的`'age_at_death'`列中：

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64`数据可以以合理的方式进行加减，生成一个 Pandas `timedelta`列。我们可以使用其`dt`方法获取以天为单位的间隔，然后除以 365 得到以浮点数表示的死亡年龄。

我们复制`'age_at_death'`列，^(3) 移除所有空的`NaN`行。然后可以使用它来制作图 6-21 中所示的直方图和 KDE。

```
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO14-1)

移除所有`NaN`以清理数据并减少绘图错误（例如，`distplot`在遇到`NaN`时会失败）。

![dvpj 1121](img/dvpj_1121.png)

###### 图 6-21\. 诺贝尔奖获得者的预期寿命

图 6-21 显示诺贝尔奖获得者是一群寿命非常长的人，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而他们在普通人群中的平均预期寿命远低于女性，这一点尤其令人印象深刻。这种长寿的一个促成因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到 50 多岁和 60 多岁才会获得荣誉，这排除了那些在有机会获得认可之前就去世的亚群体，从而推高了寿命数据。

图 6-21 显示了一些获奖者中的百岁老人。让我们找出他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

现在，让我们叠加几个 KDE 来显示男性和女性获奖者死亡率的差异：

```
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO15-1)

创建一个仅包含有效`'age_at_death'`字段的`DataFrame`。

这生成了图 6-22，该图在考虑到女性获奖者数量少且分布更平坦的情况下，显示男性和女性的平均值接近。女性诺贝尔奖获得者似乎比普通人群中的女性寿命相对更短。

![dvpj 1122](img/dvpj_1122.png)

###### 图 6-22\. 按性别划分的诺贝尔奖获得者预期寿命

小提琴图提供了另一个视角，如图 6-23 所示。

```
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![dvpj 1123](img/dvpj_1123.png)

###### 图 6-23\. 按性别划分的获奖者预期寿命

### 随时间推移的预期寿命增长

让我们进行一点历史人口统计分析，看看诺贝尔奖获得者的出生日期与他们的预期寿命之间是否存在相关性。我们将使用 Seaborn 的`lmplot`之一来提供散点图和带有置信区间的线性拟合（参见"Seaborn"）。

```
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO16-1)

创建一个临时`DataFrame`，移除所有没有`'age_at_death'`字段的行。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO16-2)

创建一个新的`DataFrame`，仅包含来自精炼后的`df_temp`的两个感兴趣的列。我们仅从`date_of_birth`中获取年份，使用其[`dt`访问器](http://pandas.pydata.org/pandas-docs/stable/basics.html#basics-dt-accessors)。

这生成了图 6-24，显示在奖项存续期间，预期寿命增加了大约十年。

![dvpj 1124](img/dvpj_1124.png)

###### 图 6-24\. 出生日期与死亡年龄的相关性

## 诺贝尔奖获得者的迁移

在[待补充链接]中清理我们的诺贝尔奖数据集时，我们发现了重复的条目，记录了获奖者的出生地和获奖时的国家。我们保留了这些数据，这给了我们 104 位获奖时所在国家与出生国不同的获奖者。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来显示所有`born_in`/`country`对。以下代码生成图 6-25 中的热力图：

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

![1](img/#ch06.xhtml_co_exploring_data_with_pandas_CO17-1)

选择所有具有`'born_in'`字段的行，并根据此字段和国家列进行分组。

![2](img/#ch06.xhtml_co_exploring_data_with_pandas_CO17-2)

我们重命名行索引和列名，使其更具描述性。

![3](img/#ch06.xhtml_co_exploring_data_with_pandas_CO17-3)

Seaborn 的`heatmap`试图为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin`和`vmax`）以查看所有单元格。

图 6-25 显示了一些有趣的模式，它们讲述了一个关于迫害和庇护的故事。首先，美国是迁移诺贝尔奖获得者的压倒性接收国，其次是英国。注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。检查这些群体中的个人表明，大多数人是由于二战前夕反犹太法西斯政权的兴起和对犹太少数群体日益加剧的迫害而流离失所的。

![dvpj 1125](img/dvpj_1125.png)

###### 图 6-25\. 诺贝尔奖获得者的迁移

举个例子，所有四位从德国迁移到英国的诺贝尔奖获得者都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：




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

恩斯特·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学领域最重要的发现之一，它调节着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，而伯纳德·卡茨揭示了神经元中突触连接的基本特性。

在获奖的移民中，有许多这样杰出的名字。一个有趣的发现是，部分获奖者曾是著名的[儿童运输行动](https://en.wikipedia.org/wiki/Kindertransport)的参与者。这是一项有组织的救援行动，发生在二战爆发前九个月，将来自德国、奥地利、捷克斯洛伐克和波兰的 1 万名犹太儿童运送到英国。这些孩子中，有四位后来获得了诺贝尔奖。

## 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和（获奖）年份等关键字段，寻找有趣的故事和趋势，以便我们能够进行讲述或通过可视化呈现。我们使用了大量的 Matplotlib（通过 Pandas）和 Seaborn 图表，从基础的条形图到更复杂的统计摘要图，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具，将使你能够快速把握数据集的特征，这是围绕数据构建可视化的前提。我们在数据中发现了足够多的故事，足以支撑一个网络可视化项目。在下一章中，我们将构思并设计这样一个诺贝尔奖得主可视化项目，精选本章中获得的精华。

^(1) 据我所知，无论是面对面询问还是在演讲听众中，没有人知道*另一位*女性诺贝尔物理学奖得主的名字。

^(2) 详情请参阅[维基百科](https://en.wikipedia.org/wiki/Kernel_density_estimation)。本质上，数据经过平滑处理，并推导出概率密度函数。

^(3) 在从日期推导年份时，我们忽略了闰年和其他微妙、复杂的因素。

## 关于作者

**凯兰·戴尔**是一名职业程序员、前研究科学家、业余黑客、独立研究者、偶尔的创业者、越野跑者和不断进步的爵士钢琴家。在担任研究科学家的 15 年左右时间里，他编写了大量代码，学习了许多库，并最终选定了一些喜爱的工具。如今，他发现 Python、JavaScript 和一点 C++ 足以解决大多数问题。他专注于快速原型开发和可行性研究，具有算法思维，但也乐于构建有趣的东西。

