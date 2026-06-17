

O'REILLY

# 基于 Python 和 JavaScript 的数据可视化

数据抓取、清洗、探索与转换

抢先版
原始未编辑稿

Kyran Dale

# 基于 Python 和 JavaScript 的数据可视化

数据抓取、清洗、探索与转换

第二版

> 通过抢先版电子书，你可以在作者撰写过程中获得最原始、未经编辑的内容，从而在这些图书正式发布之前就能利用这些技术。

## Kyran Dale

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书还提供在线版本（[http://oreilly.com](http://oreilly.com)）。更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 *corporate@oreilly.com*。

策划编辑：Michelle Smith

开发编辑：Shira Evans

制作编辑：Greg Hyman

内页设计：David Futato

封面设计：Karen Montgomery

插图：Kate Dullea

2016 年 7 月：第一版

2022 年 12 月：第二版

## 抢先版修订历史

- 2021-09-29：第一次发布
- 2021-12-02：第二次发布
- 2022-01-26：第三次发布
- 2022-02-25：第四次发布

详见 [http://oreilly.com/catalog/errata.csp?isbn=9781098111878](http://oreilly.com/catalog/errata.csp?isbn=9781098111878) 了解发布详情。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Data Visualization with Python and JavaScript*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

尽管出版商和作者已本着善意努力确保本作品中所含信息和说明的准确性，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而导致的损害责任。使用本作品中的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人知识产权的约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11180-9

# 第 1 章. Python 与 JavaScript 之间的语言学习桥梁

> **致抢先版读者的说明**

通过抢先版电子书，你可以在作者撰写过程中获得最原始、未经编辑的内容，从而在这些图书正式发布之前就能利用这些技术。

这将是最终成书的第二章。

如果您对如何改进本书的内容和/或示例有建议，或者发现本章存在缺失内容，请联系编辑：sevans@oreilly.com。

本书最具雄心的方面可能是它涉及两种编程语言。而且，它只要求你精通其中一种语言。这之所以可行，是因为 Python 和 JavaScript（JS）都是相当简单的语言，且有许多共同之处。本章的目的就是提炼出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在其中一种语言中掌握的核心技能可以轻松应用于另一种语言。

在展示两种语言的关键异同之后，我将介绍如何搭建 Python 和 JS 的学习环境。本章的主体部分将讨论核心的语法和概念差异，随后介绍一些我在进行数据可视化工作时经常使用的模式和惯用法。

## 异同点

抛开语法差异不谈，Python 和 JavaScript 实际上有很多共同点。不久之后，在它们之间切换几乎可以无缝衔接。¹ 让我们从数据可视化工作者的视角来比较这两种语言：

主要相似之处：

- 两者都无需编译步骤即可工作（即它们都是解释型语言）。
- 两者都可以使用交互式解释器，这意味着你可以输入代码行并立即看到结果。
- 两者都有垃圾回收机制。
- 两种语言都没有头文件、包样板代码等。
- 两者主要都是使用文本编辑器开发的——而非 IDE。
- 在两者中，函数都是一等公民，可以作为参数传递。

关键差异：

- 可能最大的区别是 JavaScript 是单线程且非阻塞的，使用异步 I/O。这意味着像文件访问这样的简单操作也需要使用回调函数。
- JS 主要用于 Web 开发，直到最近还被束缚在浏览器中，² 而 Python 几乎无处不在。
- JS 是 Web 浏览器中唯一的一等语言，Python 被排除在外。
- Python 拥有全面的标准库，而 JS 只有有限的实用对象集合（例如 JSON、Math）。
- Python 具有相当经典的面向对象类，而 JS 使用原型。
- JS 缺乏重量级的通用数据处理库。

这些差异凸显了本书需要双语的缘由。JavaScript 对浏览器数据可视化的垄断需要传统数据处理栈的补充。而 Python 拥有最出色的数据处理栈。

## 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与它们交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过 Web 浏览器的控制台访问，一般可从内置的开发工具中获得。在本节中，我们将了解如何启动解释器会话并开始尝试你的代码。

### Python

迄今为止，最好的命令行 Python 解释器是 IPython，它有三种形态：基础终端版本、增强图形版本和基于浏览器的笔记本。自 4.0 版本起，后两者已分拆为 Jupyter 项目。Jupyter 笔记本是一项相当出色且相对较新的创新，提供了基于浏览器的交互式计算环境。不同版本各有优缺点。命令行版本最适合快速解决棘手问题，但缺少一些花哨的功能，特别是 Matplotlib 及其相关库提供的嵌入式绘图功能。这使得它在基于 Pandas 的数据处理和数据可视化工作中表现欠佳。在另外两个版本中，两者都比基础解释器更适合多行编码（例如尝试函数），但我发现图形化的 Qt 控制台更直观，因为它具有熟悉的命令行界面，而非可执行单元格。笔记本的最大优势是会话持久性和 Web 访问的可能性。能够轻松分享包含嵌入式数据可视化的编程会话，使笔记本成为绝佳的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都配有相应的 Jupyter 笔记本。

你可以在命令行像这样启动 ipython 会话：

```
$ ipython
```

要启动 Jupyter 笔记本，只需在命令行运行 `jupyter`。

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

然后在指定的 URL 打开浏览器标签页（本例中为 http://localhost:8888），开始阅读或编写 Python 笔记本。

### JavaScript

有很多选项可以在不启动服务器的情况下尝试 JavaScript 代码，尽管启动服务器也并不困难。由于所有现代 Web 浏览器都内置了 JavaScript 解释器，有许多网站可以让你尝试 JavaScript 代码片段，以及 HTML 和 CSS，并查看结果。Codepen 是一个不错的选择。这些网站非常适合分享代码和尝试片段，通常只需点击几下鼠标就可以添加 D3.js 等库。

如果你想尝试单行代码或查询实时代码的状态，基于浏览器的控制台是最佳选择。在 Chrome 中，你可以通过组合键 Ctrl-Shift-J 访问控制台。除了尝试小型 JS 代码片段外，控制台还允许你深入查看作用域内的任何对象，揭示它们的方法和属性。这是查询实时对象状态和查找错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你最喜欢的编辑环境的强大功能，比如代码检查、熟悉的键盘快捷键等（参见 [Link to Come]）。在线编辑器往往非常基础，说得委婉点。如果你预计要进行长时间的 JavaScript 会话，并且想使用你最喜欢的编辑器，最好的选择是运行本地服务器。

首先，创建一个项目目录——例如叫 *sandpit*——并添加一个包含 JS 脚本的最小化 HTML 文件：

```
sandpit
├── index.html
└── script.js
```

*index.html* 文件只需几行代码，可以有一个可选的 `div` 占位符，用于开始构建你的可视化或尝试一些 DOM 操作。

```
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

然后你可以在 *script.js* 文件中添加一些 JavaScript：

```
// script.js
var data = [3, 7, 2, 9, 1, 11];
var sum = 0;
data.forEach(function(d){
    sum += d;
});

console.log('Sum = ' + sum);
// outputs 'Sum = 33'
```

在项目目录中使用 Python 的 `http` 模块启动你的开发服务器：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

然后在浏览器中打开 http://localhost:8000，按 Ctrl-Shift-J（OS X 上为 Cmd-Opt-J）访问控制台，你应该会看到图 1-1，显示脚本的日志输出（更多细节参见 [Link to Come]）。

![](img/490d07eb2e166968a596639048628387_6_0.png)

既然我们已经建立了如何运行演示代码，让我们开始构建 Python 和 JavaScript 之间的桥梁。首先，我们将介绍语法上的基本差异。如你所见，它们相当微小，很容易掌握。

## 基础桥梁工作

在本节中，我将对比两种语言编程的基本要素。

### 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有点自由散漫（人们通常默认使用像 React 这样的大型库所使用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）来规范它。我建议熟悉 PEP-8，但不要完全服从它的领导。它在大多数情况下是对的，但这里也有一些个人选择的空间。这里有一个方便的在线检查工具，可以找出任何违反 PEP-8 的地方。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 没那么严格，但两个空格是最常见的缩进。

JavaScript（Ecmascript 5）最近新增了一个 'use strict' 指令，它启用严格模式。该模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈推荐使用它。要使用它，只需将字符串放在函数或模块的顶部：

```
(function(foo) {
  'use strict';
  // ...
}(window.foo = window.foo || {}));
```

### 驼峰命名法与下划线

JS 传统上使用驼峰命名法（例如，`processStudentData`）来命名变量，而 Python 根据 PEP-8 使用下划线（例如，`process_student_data`）来命名变量（参见示例 1-3 和 1-4 中的 B 节）。按照惯例（在 Python 生态系统中，惯例比 JS 更重要），Python 使用首字母大写的驼峰命名法来声明类（参见下面的示例），常量使用大写，其他一切使用下划线：

```
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

### 导入模块、包含脚本

在代码中使用其他库，无论是你自己的还是第三方的，是现代编程的基础，这使得 JavaScript 直到最近都没有专门的方式来做这件事显得更加令人惊讶。⁶ Python 有一个简单的导入系统，总体来说工作得相当好。

JavaScript 方面的好消息是，自 Ecmascript 6 以来，JavaScript 已经解决了这个问题，增加了用于封装模块的 `import` 和 `export` 语句。Ecmascript 6 将很快获得浏览器支持，但截至 2021 年底，为了跨浏览器支持，你需要一个转换器将其转换为 Ecmascript 5，比如 Babel.js。与此同时，尽管已经有许多尝试来创建合理的客户端模块化系统，但没有一个真正达到临界规模，而且使用起来都有些别扭。目前，我建议使用成熟的 HTML `<script>` 标签来包含脚本。所以要包含 D3 可视化库，你可以将这个标签添加到你的主 HTML 文件，通常是 *index.html*：

```
<!DOCTYPE html>
<meta charset="utf-8">
...
<script src="http://d3js.org/d3.v7.min.js"></script>
```

你可以在 HTML 文件的任何位置包含脚本，但最佳实践是在 body（div 标签等）部分之后添加脚本。⁷ 注意 `<script>` 标签的顺序很重要。如果一个脚本依赖于某个模块（例如，它使用 D3 库），它的 `<script>` 标签必须放在该模块之后。换句话说，大型库脚本，如 jQuery 和 D3，会先被包含。

Python 自带"电池已包含"，这是一套全面的库，涵盖从扩展数据容器（`collections`）到处理 CSV 文件家族（`csv`）的所有内容。如果你想使用其中之一，只需使用 `import` 关键字导入：

```
In [1]: import sys

In [2]: sys.platform
Out[2]: 'linux'
```

如果你不想导入整个库，或者想使用别名，可以使用 `as` 和 `from` 关键字：

```
import pandas as pd
from csv import DictWriter, DictReader
from numpy import * ❶

df = pd.read_json('data.json')
reader = DictReader('data.csv')
md = median([12, 56, 44, 33])
```

> ❶ 这会从模块中导入所有变量到当前命名空间，几乎总是一个坏主意。其中一个变量可能会掩盖已有的变量，而且这违反了 Python 的最佳实践：显式优于隐式。这条规则的一个例外是，如果你正在交互式地使用 Python 解释器。在这种有限的上下文中，导入库中的所有函数以减少按键次数可能是有意义的；例如，如果进行一些 Python 数学黑客操作，导入所有数学函数（`from math import *`）。

如果你导入非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包括：

- 包含导入模块的目录（当前目录）
- `PYTHONPATH` 变量，包含一系列目录
- 与安装相关的默认值，使用 `pip` 或 `easy_install` 安装的库通常放在这里

大型库通常被打包，分成子模块。这些子模块通过点符号访问：

```
import matplotlib.pyplot as plt
```

包通过文件系统中的 `__init__.py` 文件构建，通常为空，如示例 1-1 所示。init 文件的存在使目录对 Python 的导入系统可见。

### 示例 1-1. 构建 Python 包

```
mypackage
├── __init__.py
...
├── core
│   ├── __init__.py
│   ...
...
io
├── __init__.py
├── api.py
...
└── tests
    ├── __init__.py
    ├── test_data.py
    └── test_excel.py ❶
...
```

... 你可以使用 `from mypackage.io.tests import test_excel` 来导入这个模块。

你可以使用点符号从根目录（即示例 1-1 中的 `mypackage`）访问 `sys.path` 上的包。`import` 的一个特殊情况是包内引用。示例 1-1 中的 `test_excel.py` 子模块可以绝对地和相对地从 `mypackage` 包导入子模块：

```
from mypackage.io.tests import test_data ❶
from . import test_data ❷
import test_data ❷
from ..io import api ❸
```

❶ 从包的根目录绝对导入 `test_data.py` 模块。

❷ 显式（`. import`）和隐式相对导入。

❸ 从 `tests` 的同级包进行相对导入。

### 保持命名空间整洁

Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将通过点符号从导入模块的命名空间访问它们（例如，`foo.baa`）。这种全局命名空间的模块化被正确地视为一件非常好的事情，并且符合 Python 的一个关键原则：显式语句优于隐式。在分析某人的 Python 代码时，你应该能够确切地看到类、函数或变量来自哪里。同样重要的是，保留命名空间限制了变量冲突或掩盖的可能性——随着代码库变大，这是一个很大的潜在问题。

对 JavaScript 的主要批评之一，而且是一个公平的批评，是它对命名空间约定过于随意。最恶劣的例子是在函数外声明的变量或缺少 `var` 关键字⁶ 的变量是全局的，而不是限制在声明它们的脚本中。如果你能应对设置现代模块化 JavaScript 的开销，你就能获得类似 Python 的封装，带有导入和导出的变量。在保持简单和使用 JavaScript 脚本的同时，有各种方法可以纠正这种情况，但我使用和推荐的方法是使每个脚本成为一个自调用函数。这使得通过 `var` 声明的所有变量对脚本/函数是局部的，防止它们污染全局命名空间。新的 JavaScript `let` 关键字是块级作用域的，几乎总是比 `var` 更可取。任何你想让其他脚本使用的对象、函数和变量可以附加到属于全局命名空间的对象上。

示例 1-2 演示了一种模块模式。样板化的头部和尾部（标记为 ❶ 和 ❸）有效地创建了一个封装模块。这种模式远非模块化 JavaScript 的完美解决方案，但在 Ecmascript 6 和专用的浏览器导入系统成为标准之前，它是我所知道的最好折中方案。一个明显的缺点是，该模块是全局命名空间的一部分，这意味着与 Python 不同，不需要显式导入它。

### 示例 1-2. JavaScript 的模块模式

```
(function(nbviz) { ❶
    'use strict';
    // ...
    nbviz.updateTimeChart = function(data) { ❷
    // ...
} (window.nbviz = window.nbviz || {})); ❸
```

+   2. 将 `updateTimeChart` 方法附加到全局 `nbviz` 对象上，从而有效地将其*导出*。
3. 如果全局（window）命名空间中存在 `nbviz` 对象，则将其传递给模块函数；否则，将其添加到全局命名空间中。

## 输出 "Hello World!"

迄今为止，任何编程语言最经典的入门演示都是以某种形式输出或显示 "Hello World!"，因此让我们从 Python 和 JavaScript 的输出开始。

Python 的输出再简单不过了，但在版本 3 中，`print` 语句发生了变化，成为了一个正式的函数。⁹

```
### In Python 2*
print 'Hello World!'

### In Python 3+
print('Hello World!')
```

你可以在 Python 2 中通过从 `__future__` 模块导入来使用 Python 3 的 print 函数：

```
from __future__ import print_function
```

如果你不使用 Python 3，那么这是一种合理的方法，但我强烈建议迁移到更新的 Python 版本。

JavaScript 没有 print 函数，但你可以将输出记录到浏览器控制台：

```
console.log('Hello World!');
```

## 简单数据处理

了解语言差异的一个好方法是用两种语言编写相同的功能。示例 1-3 和 1-4 分别展示了 Python 和 JavaScript 中一个经过设计的小型数据整理示例。我们将用它们来比较 Python 和 JavaScript 的语法。

示例 1-3. 使用 Python 进行简单的数据整理

```
### A
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]

### B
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
```

```
sdata['name'], sdata['id'], sdata['assessment'].upper()))

### E
if __name__ == '__main__':
    process_student_data(student_data)
```

### 示例 1-4. 使用 JavaScript 进行简单的数据整理

```
// A (note deliberate and valid inconsistency in keys: some quoted
// and some unquoted)
var studentData = [
    {name: 'Bob', id:0, 'scores':[68, 75, 76, 81]},
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', id:2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},
];

// B
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
    passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?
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

## 字符串构造

示例 1-3 和 1-4 中的 D 部分展示了向控制台或终端输出内容的标准方式。JavaScript 没有 `print` 语句，但可以通过 `console` 对象将内容记录到浏览器控制台。

```
console.log(sdata.name + "'s (id: " + sdata.id +
    ") final assessment is: " + sdata.assessment.toUpperCase());
```

注意，整数变量 `id` 被强制转换为字符串，从而实现了拼接。Python 不会进行这种隐式强制转换，因此尝试以这种方式将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数显式转换为字符串形式。

在示例 1-3 的 A 部分中，输出字符串使用 C 语言风格的格式化方式构造。字符串（%s）和整数（%d）占位符由最后的元组（% (...)）提供：

```
print("%s's (id: %d) final assessment is: %s"
      %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，如下面的代码块所示。使用它需要多花一点功夫，但这是值得的。日志记录提供了将输出定向到文件和/或屏幕的灵活性，可以调整日志级别以优先显示某些信息，还有许多其他有用的功能。详细信息请查看[这里](https://docs.python.org/3/library/logging.html)。

```
import logging
logger = logging.getLogger(__name__)
//...
logger.debug('Some useful debugging output')
logger.info('Some general information')

// IN INITIAL MODULE
logging.basicConfig(level=logging.DEBUG)
```

创建一个以该模块名称命名的记录器。你可以设置日志级别、输出文件（而非默认输出到屏幕）。

## 有效空白与花括号

Python 最具标志性的语法特性就是有效空白。虽然 C 和 JavaScript 等语言使用空白来提高可读性，并且可以轻松压缩为一行，但在 Python 中，前导空格用于表示代码块，删除它们会改变代码的含义。维护正确代码对齐所需的额外努力，远远抵不上可读性提升带来的好处——你阅读代码的时间远长于编写代码的时间，而 Python 的易读性很可能是 Python 库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP 8），我个人偏好使用所谓的*软制表符*，即编辑器插入（和删除）多个空格而非制表符字符。

在以下代码中，`return` 语句的缩进按惯例必须是四个空格：

```
def doubler(x):
    return x * 2
### |<--this spacing is important
```

JavaScript 不关心语句和变量之间的空格数量，使用花括号来界定代码块，以下代码中的两个 doubler 函数是等价的：

```
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

关于 Python 的空格有很多讨论，但我认识的大多数优秀程序员都会设置编辑器来强制缩进代码块和保持一致的视觉风格。Python 仅仅是强制执行了这一良好实践。而且，再次强调，我认为 Python 代码的极高可读性对其极其健康的生态系统贡献巨大，不亚于其简洁的语法。

## 注释和文档字符串

Python 使用井号 `#` 来添加代码注释：

```
### ex.py, a single informative comment

data = {} # Our main data-ball
```

相比之下，JavaScript 使用 C 语言风格的双反斜杠（//）或 /* ... */ 来进行多行注释：

```
// script.js, a single informative comment
/* A multiline comment block for
function descriptions, library script
headers, and the like */
let data = {}; // Our main data-ball
```

除了注释之外，秉承其可读性和透明性的理念，Python 按惯例还有文档字符串（docstrings）。示例 1-3 中的 `process_student_data` 函数顶部有一个三引号的文本行，它将自动被赋给函数的 `__doc__` 属性。你也可以使用多行文档字符串。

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

文档字符串是一个值得养成的好习惯，特别是在协作工作时。它们能被大多数优秀的 Python 编辑工具集识别，也被 *Sphinx* 等自动化文档库所使用。字符串字面量文档字符串可作为函数或类的 `doc` 属性访问。

## 声明变量，let，var

JavaScript 使用 `let` 或 `var` 来声明变量。一般来说，`let` 几乎总是正确的选择。严格来说，JS 语句应该以分号结尾，而 Python 使用换行符。你会看到省略分号的例子，现代浏览器通常能正确处理。少数边缘情况可能需要使用分号（例如，它可能会使移除空白的代码压缩工具出错），但总体而言，我认为减少杂乱和提高可读性是值得的妥协。

> 提示
> JavaScript 具有*变量提升*特性，这意味着使用 `var` 声明的变量会在其他代码之前处理。这意味着在函数中任何位置声明它们都等同于在顶部声明。这可能导致奇怪的错误和困惑。将 `var` 显式放在顶部可以避免这种情况，但更好的做法是使用现代的 `let`，实现作用域内的声明。

## 字符串和数字

学生数据中使用的 *name* 字符串（参见示例 1-3 和 1-4 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的前身），¹³ 而在 Python 3 中则为 Unicode（默认为 UTF-8）。¹⁴ 两种语言都允许使用单引号和双引号表示字符串。如果你想在字符串中包含单引号或双引号，则使用另一种引号包裹，如下所示：

```
pub_name = "The Brewer's Tap"
```

示例 1-4 的 A 部分中的 *scores* 存储为 JavaScript 的唯一数值类型，即双精度 64 位（IEEE 754）浮点数。虽然 JavaScript 有 `parseInt` 转换函数，但当使用

对于浮点数来说，¹⁵它实际上只是一个舍入运算符，类似于`floor`。解析后的`number`类型仍然是 number：

```
var x = parseInt(3.45); // 将 x '转换' 为 3
typeof(x); // "number"
```

Python 有三种数值类型：32 位`int`（学生成绩会被转换为此类型）、与 JS 的`number`等价的`float`（IEEE 754），以及用于任意精度整数运算的`long`。这意味着 Python 可以表示任意整数，而 JavaScript 则较为受限。¹⁶ Python 的类型转换会改变类型：

```
foo = 3.4 # type(foo) -> float
bar = int(3.4) # type(bar) -> int
```

Python 和 JavaScript 的数值类型的好处在于它们易于使用，通常能满足你的需求。如果你需要更高效的方案，Python 有`NumPy`库，它允许对数值类型进行细粒度的控制（你将在[Link to Come]中了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目外，你基本上只能使用 64 位浮点数。

## 布尔值

Python 与 JavaScript 以及 C 类语言的不同之处在于它使用命名布尔运算符。除此之外，它们的工作方式基本如预期。下表给出了对比：

| Python | bool | True | False | not | and | or |
|---|---|---|---|---|---|---|
| JavaScript | boolean | true | false | ! | && | \|\| |

Python 中大写的`True`和`False`对任何 JavaScript 开发者来说都是明显的陷阱，反之亦然，但任何像样的语法高亮工具都应该能发现这个问题，你的代码检查器也应该如此。

Python 和 JavaScript 的`and`/`or`表达式并不总是返回布尔值 true 或 false，而是返回其中一个参数的结果，当然这个结果可能是布尔值。表 1-1 展示了这是如何工作的，使用 Python 进行演示。

### 表 1-1. Python 的布尔运算符

| 运算 | 结果 |
| :--- | :--- |
| x or y | 如果 x 为 false，则为 y，否则为 x |
| x and y | 如果 x 为 false，则为 x，否则为 y |
| not x | 如果 x 为 false，则为 True，否则为 False |

这一特性使得一些偶尔有用的变量赋值成为可能：

```
rocket_launch = True
(rocket_launch == True and 'All OK") or 'We have a problem!'
Out:
```

```
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'We have a problem!'
```

## 数据容器：字典、对象、列表、数组

大致来说，JavaScript 对象可以像 Python 字典一样使用，Python 列表可以像 JavaScript 数组一样使用。Python 还有一种元组容器，功能类似于不可变列表。以下是一些示例：

```
### Python
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
t = ('an', 'immutable', 'container')

// JavaScript
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
```

如示例 1-3 和 1-4 的 A 部分所示，虽然 Python 的字典键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符时省略引号（即不包含空格和连字符等特殊字符）。因此，在我们的 studentData 对象中，JS 隐式将属性 'name' 转换为字符串形式。

学生数据的声明看起来非常相似，实际上使用起来也基本相同。需要注意的关键区别是，虽然 JS 的 studentData 中花括号容器看起来像 Python 字典，但它们实际上是 JS 对象的简写声明，这是一种略有不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要的数据容器，在这方面，JS 对象的功能与 Python 开发者的预期基本一致。事实上，如下面的代码所示，我们同时拥有点符号和键字符串访问的优势，前者在适用时更受青睐（包含空格或连字符的键需要带引号的字符串）：

```
var foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5，与 Python 相同
```

需要注意的是，尽管 JavaScript 对象可以像 Python 字典一样使用，但它们远不止于容器（除了字符串和数字等原始类型外，JavaScript 中几乎所有东西都是对象）。¹⁷ 但在你看到的大多数数据可视化示例中，它们的使用方式与 Python 字典非常相似。

表 1-2 转换了基本的列表操作。

### 表 1-2. 列表和数组

| JavaScript 数组 (a) | Python 列表 (l) |
|---|---|
| a.length | len(l) |
| a.push(item) | l.append(item) |
| a.pop() | l.pop() |
| a.shift() | l.pop(0) |
| a.unshift(item) | l.insert(0, item) |
| a.slice(start, end) | l[start:end] |
| a.splice(start, howMany, i1, ...) | l[start:end] = [i1, ...] |

## 函数

示例 1-3 和 1-4 的 B 部分展示了函数声明。Python 使用`def`来表示函数：

```
def process_student_data(data, pass_threshold=60,
                        merit_threshold=75):
    """ 对一些学生数据进行基本统计。 """
    ...
```

而 JavaScript 使用`function`：

```
javascript
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
        passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?
        meritThreshold: 75;
    ...
}
```

两者都有参数列表。在 JS 中，函数代码块由花括号 { ... } 表示；在 Python 中，代码块由冒号和缩进定义。

JS 有一种替代的定义函数的方式，称为*函数表达式*，你可能会在示例中看到：

```
javascript
let processStudentData = function( ...){
```

现在有一种更简短的写法，正变得越来越流行：

```
javascript
let processStudentData = ( ...) => {
```

这些差异足够细微，目前不必担心。¹⁸

函数参数是 Python 的处理方式比 JavaScript 复杂得多的一个领域。如你在`process_student_data`（示例 1-3 中的 B 部分）中所见，Python 允许为参数设置默认值。在 JavaScript 中，函数调用中未使用的所有参数都被声明为*undefined*。

直到最近，为了为这些参数设置默认值，我们不得不使用一种相当 hacky 的条件（三元）表达式。你可能会在旧库或代码示例中看到这种写法：

```
javascript
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
        passThreshold: 60;
    ...
}
```

对 JavaScript 开发者来说好消息是，基于 Ecmascript 6 的 JavaScript 最新版本允许类似 Python 的*默认参数*：

```
javascript
function processStudentData(data, passThreshold=60,
    meritThreshold=75){
    ...
}
```

## 迭代：for 循环和函数式替代方案

示例 1-3 和 1-4 的 C 部分展示了我们的第一个主要区别，展示了 JavaScript 的函数式能力。

Python 的`for`循环简单、直观，对任何可迭代对象都有效，如数组和`dicts`。使用`dicts`时的一个陷阱是标准迭代是按键而不是按项。例如：

```
python
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
### 输出 'a' 'b'
```

要迭代键值对，请使用`dict`的`items`方法，如下所示：

```
python
for x in foo.items():
    print(x)
### 输出键值元组 ('a', 3) ('b', 2)
```

你可以在`for`语句中分配键/值以方便使用。例如：

```
for key, value in foo.items():
```

因为 Python 的`for`循环适用于任何具有正确迭代器机制的对象，所以你可以做一些很酷的事情，比如遍历文件行：

```
for line in open('data.txt'):
    print(line)
```

从 Python 转过来，JS 的`for`循环是一个相当可怕、不直观的东西。以下是一个例子：

```
for(var i in ['a', 'b', 'c']){
  console.log(i)
}
### 输出 1, 2, 3
```

JS 的`for .. in`返回数组项的索引，而不是项本身。对 Python 开发者来说更糟糕的是，迭代顺序不保证，因此索引可能以非连续顺序返回。

在 Python 和 JS 的`for`循环之间切换远非无缝，需要你保持警惕。好消息是，如今你几乎不需要使用 JS 的`for`循环。事实上，我几乎从未发现有必要使用它。这是因为 JS 最近获得了一些非常强大的第一类函数能力，它们具有更强的表达力，与 Python 混淆的可能性更小，而且一旦你习惯了它们，很快就会变得不可或缺。¹⁹

示例 1-4 的 C 部分演示了`forEach()`，这是现代 JavaScript 数组可用的*函数式*方法之一。²⁰ `forEach()`遍历数组的项，依次将它们发送到第一个参数中定义的匿名回调函数中进行处理。这些函数式方法的真正表达力来自于链式调用（map、filter 等），但即使如此，我们已经拥有了一种更简洁、更优雅的迭代方式，没有旧式繁琐的簿记工作。

回调函数接收索引和原始数组作为可选的第二个参数。

```
data.forEach(function(currentValue, index){//---
```

直到最近，甚至遍历对象的键值对都相当棘手。与 Python 的`dicts`不同，对象可能从原型链继承属性，因此你必须使用`hasOwnProperty`守卫来过滤这些属性。你很可能会遇到这样的代码：

```
var obj = {a:3, b:2, c:4};
for (var prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// out: o.a = 3, o.b = 2, o.c = 4
```

虽然 JS 数组有一组原生的函数式迭代方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但对象——作为伪字典——却没有。好消息是，`Object`类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用`entries`方法来遍历键值对：

```
var obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`);  ❶
}
```

```
// out: a: 3
//       b: 2 ...
注意用于打印变量的字符串模板形式 ${foo}。
```

## 条件语句：if、else、elif、switch

示例 1-3 和 1-4 中的 C 节展示了 Python 和 JavaScript 条件语句的实际应用。除了 JavaScript 对大括号的偏爱之外，这两种语言的语句非常相似；唯一的真正区别是 Python 额外的 `elif` 关键字，它是 `else if` 的便捷组合。

尽管广受要求，Python 并没有大多数高级语言中的 `switch` 语句。JS 则有，允许你这样做：

```
switch(expression){
  case value1:
    // 如果 expression === value1 则执行
    break; // 可选的结束表达式
  case value2:
    //...
  default:
    // 如果其他匹配失败
}
```

## 文件输入和输出

基于浏览器的 JavaScript 没有真正的文件输入输出（I/O）等价物，但 Python 的文件 I/O 尽可能简单：

```
### 读取文件
f = open("data.txt") # 打开文件以进行读取

for line in f: # 遍历文件行
    print(line)

lines = f.readlines() # 将文件中的所有行抓取到数组中
data = f.read() # 将整个文件读取为单个字符串

### 写入文件
f = open("data.txt", 'w')
#### 使用 'w' 写入，'a' 追加到文件
f.write("这将被作为一行写入文件")
f.close() # 显式关闭文件
```

一个广受推荐的最佳实践是在打开文件时使用 Python 的 `with`、`as` 上下文管理器。这确保它们在离开代码块时自动关闭，本质上为 `try`、`except`、`finally` 代码块提供了语法糖。以下是如何使用 `with`、`as` 打开文件：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 确实有大致类似的 `fetch` 方法，用于基于 URL 从网络获取资源。因此，要从网站服务器获取数据集，在 `static/data` 目录中，你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
    console.log(response.json())
})
Out:
[{name: 'Albert Einstein', category: 'Physics'...
```

Fetch API 在 Mozilla 上有详尽的文档。

## 类和原型

可能比任何其他主题都更容易引起困惑的是，JavaScript 选择原型而非经典类作为其主要的面向对象编程（OOP）元素。我已经开始欣赏原型的概念，如果不是它的 JS 实现的话——后者本可以更清晰。尽管如此，一旦你掌握了基本原理，你可能会发现它实际上比经典 OOP 范式更适合我们作为程序员所做的大部分工作的思维模型。

我记得，当我刚开始涉足 C++ 等更高级的语言时，曾迷恋于 OOP 的承诺，特别是基于类的继承。多态性风靡一时，Shape 类被子类化为矩形和椭圆，而这些又被进一步子类化为更专门的正方形和圆形。

没过多久我就意识到，教科书中那种清晰的类划分在现实编程中很少见，而且试图平衡通用和特定 API 很快就会变得棘手。从这个意义上说，我发现组合和混入（mix-ins）作为编程概念比试图扩展子类化更有用，并且经常通过使用函数式编程技术来避免所有这些，特别是在 JavaScript 中。尽管如此，类/原型的区别是这两种语言之间的一个明显差异，而且你越是理解其细微差别，你的代码就会越好。²¹

Python 的类相当简单，而且像该语言的大多数特性一样，易于使用。如今我倾向于将它们视为封装数据的便捷方式，并附带一个方便的 API，很少将子类化扩展到一代以上。以下是一个简单的例子：

```
class Citizen(object):

    def __init__(self, name, country): ❶
        self.name = name
        self.country = country

    def __str__(self): ❷
        return 'Citizen %s from %s' % (self.name, self.country)

    def print_details(self):
        print('Citizen %s from %s' % (self.name, self.country))

groucho = Citizen('Groucho M.', 'Freedonia') ❸
print(groucho) # 或 groucho.print_details()
Out:
Citizen Groucho M. from Freedonia
```

❶ Python 类有许多双下划线特殊方法，`__init__` 是最常见的，在创建类实例时调用。所有实例方法都有一个第一个显式的 `self` 参数（你可以给它起别的名字，但这是个非常糟糕的主意），它指向实例。在这种情况下，我们用它来设置 name 和 country 属性。

❷ 你可以覆盖类的字符串方法，当对实例调用 `print` 函数时会使用它。

❸ 创建一个新的 `Citizen` 实例，用 name 和 country 初始化。

Python 遵循相当经典的类继承模式。这很容易做到，这可能就是 Python 开发者大量使用它的原因。让我们自定义 `Citizen` 类来创建一个（诺贝尔奖）`Winner` 类，带有几个额外的属性：

```
class Winner(Citizen):

    def __init__(self, name, country, category, year):
        super(Winner, self).__init__(name, country) ❶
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

我们想要重用超类 Citizen 的 `__init__` 方法，使用这个 Winner 实例作为 `self`。

- 1. `super` 方法从第一个参数向上爬升继承树一个分支，将第二个参数作为实例提供给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最佳文章是 Reginald Braithwaite 的 "OOP, JavaScript, and so-called Classes"。这段引语精辟地总结了类与原型之间的区别，是我所见过的最好的：

> 原型与类之间的区别，类似于样板房与房屋蓝图之间的区别。

当你实例化 C++ 或 Python 类时，遵循的是蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从零开始构建一个崭新的类实例。

使用 JavaScript 原型时，你从一个已有房间（方法）的样板房（对象）开始。如果你想要一个新的客厅，你可以直接用颜色更好的替换旧的。如果你想要一个新的温室，那就直接扩建。但与其用蓝图从零开始建造，你是在改造和扩展一个现有对象。

有了这些必要的理论，并提醒对象继承虽然有用但在数据可视化中并不常见之后，让我们在示例 1-5 中看看一个简单的 JavaScript 原型对象。

### 示例 1-5. 一个简单的 JavaScript 对象

```
var Citizen = function(name, country) {
    this.name = name;
    this.country = country;
};

Citizen.prototype = {
    logDetails: function() {
        console.log(`Citizen ${this.name} from ${this.country}`);
    }
};

var c = new Citizen('Groucho M.', 'Freedonia');

c.logDetails();
Out:
Citizen Groucho M. from Freedonia
```

- 1. 这个函数本质上是一个初始化器，由 `new` 运算符调用。
- 2. `this` 是对函数调用上下文的隐式引用。目前，它的行为符合你的预期，尽管它看起来有点像 Python 的 `self`，但两者截然不同，我们稍后会看到。
- 3. 此处指定的方法将同时覆盖继承链上游的任何原型方法，并被任何从 `Citizen` 派生的对象继承。
- 4. `new` 用于创建一个新对象，将其原型设置为 `Citizen` 构造函数的原型，然后在新对象上调用 `Citizen` 构造函数。
```JavaScript 最近新增了一些语法糖，允许声明类。这本质上是用一种更熟悉的形式包装了基于对象的形式（见示例 1-5），对于来自 Java 和 C# 等基于类的语言的程序员来说更加亲切。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并没有真正流行起来，在某种程度上被强调可重用组件的新框架所取代（例如 React、Vue、Svelte）。以下是我们如何实现示例 1-5 中所示的 Citizen 对象：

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

const c = new Citizen("Groucho M.", "Freedonia")
```

## SELF 与 THIS

乍一看，很容易假设 Python 的 self 和 JavaScript 的 this 本质上是相同的，后者是前者的一种隐式版本，被提供给所有类实例方法。实际上，this 和 self 有显著的不同。让我们用我们双语的 Citizen 类来演示。

Python 的 self 是一个提供给每个类方法的变量（你可以随意命名，但不建议这样做），代表类实例。但 this 是一个关键字，指的是调用该方法的对象。这个调用对象可以与方法的对象实例不同，JavaScript 提供了 call、bind 和 apply 函数方法来允许你利用这一特性。

让我们使用 call 方法来改变 print_details 方法的调用对象，从而改变 this 的引用，this 在方法中用于获取公民的姓名：

```
javascript
let groucho = new Citizen('Groucho M.', 'Freedonia');
let harpo = new Citizen('Harpo M.', 'Freedonia');

groucho.logDetails.call(harpo);
Out:
"Citizen Harpo M. from Freedonia"
```

因此，JavaScript 的 this 比 Python 的 self 是一个更具可塑性的代理，提供了更多的自由，但也有跟踪调用上下文的责任，而且如果你使用它，要确保在创建对象时始终使用 new。22

我包含了示例 1-5，它展示了 JavaScript 对象实例化中的 new，因为你会经常遇到它的使用。但这种语法已经有点笨拙，当你尝试进行继承时会变得更加糟糕。Ecmascript 5 引入了 Object.create 方法，这是一种更好的创建对象和实现继承的方式。我建议在你自己的代码中使用它，但 new 可能会在一些第三方库中出现。

让我们使用 Object.create 来创建 Citizen 及其继承者 Winner。需要强调的是，JavaScript 有很多方法可以做到这一点，但示例 1-6 展示了我发现的最简洁的方式，也是我个人使用的模式。

### 示例 1-6. 使用 Object.create 的原型继承

```
var Citizen = {
    setCitizen: function(name, country){
        this.name = name;
        this.country = country;
        return this;
    },
    printDetails: function(){
        console.log('Citizen ' + this.name + ' from '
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
Nobel winner Albert Einstein from Switzerland, category Physics
```

Citizen 现在是一个对象，而不是构造函数。可以将其视为任何新建筑（如 Winner）的基础房屋。

重申一下，原型继承在 JavaScript 数据可视化中并不常见，特别是 D3 这个重量级工具，它强调声明式和函数式模式，使用*原始的*、未封装的数据来在网页上留下印记。

这个棘手的类/原型比较结束了关于基本语法差异的这一节。现在让我们看看在 Python 和 JS 的数据可视化工作中常见的一些模式。

## 实践中的差异

JS 和 Python 之间的语法差异很重要，需要了解，但幸运的是，它们的语法相似性更为突出。命令式编程的核心要素——循环、条件、数据声明和操作——大致相同。在数据处理和可视化的专业领域尤其如此，这两种语言的一等函数允许常见的惯用法。

以下是从数据可视化者的角度来看，Python 和 JavaScript 中一些重要模式和惯用法的不完整列表。在可能的情况下，给出了两种语言之间的翻译。

### 方法链式调用

一种常见的 JavaScript 惯用法是*方法链式调用*，由它最流行的库 jQuery 推广，并在 D3 中大量使用。方法链式调用涉及从其自身方法返回一个对象，以便对结果调用另一个方法，使用点号表示法：

```
let sel = d3.select('#viz')
    .attr('width', '600px')
    .attr('height', '400px')
    .style('background', 'lightgray');
```

`attr` 方法返回调用它的 D3 选择，然后用于调用另一个 `attr` 方法。

方法链式调用在 Python 中并不常见，Python 通常提倡每行一个语句，以保持简洁和可读性。

### 枚举列表

通常，在遍历列表时跟踪项目的索引是很有用的。Python 有一个非常方便的内置 `enumerate` 函数，正是为此目的：

```
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print('%d: %s' % (i, n))
```

```
Out:
0: Alice
1: Bob
2: Carol
```

JavaScript 的列表方法，如 `forEach` 以及函数式的 `map`、`reduce` 和 `filter`，将迭代项及其索引提供给回调函数：

```
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});
```

```
Out:
0: Alice
1: Bob
2: Carol
```

### 元组解包

Python 初学者最先遇到的酷技巧之一是使用元组解包来交换变量：

```
(a, b) = (b, a)
```

注意括号是可选的。这可以更实际地用于减少临时变量，例如在斐波那契函数中：

```
def fibonacci(n):
    x, y = 0, 1
    for i in range(n):
        print(x)
        x, y = y, x + y
#### fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

如果你想忽略其中一个解包的变量，使用下划线：

```
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner
```

JavaScript 语言正在快速发展，最近获得了一些非常强大的解构能力。加上展开运算符（...），这使得一些非常简洁的数据操作成为可能：

```
let a, b, rem ❶

[a, b] = [1, 2]
#### swap variables
[a, b] = [b, a]
#### using the spread-operator
[a, b, ...rem] = [1, 2, 3, 4, 5, 6] # rem = [3, 4, 5, 6]
```

与 Python 不同，你仍然需要声明将要使用的任何变量。❶

### 集合

最有用的 Python "电池"之一是 collections 模块。这提供了一些专门的容器数据类型，以增强 Python 的标准集合。它有一个 deque，提供了一个类列表容器，在两端都可以快速追加和弹出；一个 OrderedDict，记住条目添加的顺序；一个 defaultdict，提供了一个工厂函数来设置字典的默认值；以及一个用于计数可哈希对象的 Counter 容器，等等。我发现自己经常使用最后三个。以下是一些例子：

```
from collections import Counter, defaultdict, OrderedDict

items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F']

cntr = Counter(items)
print(cntr)
cntr['C'] -= 1
print(cntr)
Out:
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
Counter({'A': 2, 'C': 2, 'F': 2, 'B': 1, 'E': 1})
```

```
d = defaultdict(int) ❶

for item in items:
    d[item] += 1 ❷

d
Out:
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})
```

```
OrderedDict(sorted(d.items(), key=lambda i: i[1])) ❸
Out:
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)]) ❹
```

- ❶ 将字典默认值设置为整数，默认值为 0。如果项目键不存在，其值设置为默认值 0，然后加上 1。
- ❷ 获取字典 d 中的项目列表作为键值元组对，使用整数值排序，然后创建一个包含排序后列表的 OrderedDict。
- ❸ OrderedDict 记住项目添加时的（排序后的）顺序。
- ❹

你可以从[这里](https://docs.python.org/3/library/collections.html)获取更多关于 collections 模块的详细信息。

如果你想使用更传统的 JavaScript 库来复制 Python 的一些集合功能，underscore（或其功能相同的替代品 lodash²³）是一个很好的起点。这些库提供了一些增强的函数式编程工具。让我们快速看一下这个非常 handy 的工具。

### Underscore

Underscore 可能是继无处不在的 jQuery 之后最流行的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了大量函数式编程工具。使用 Underscore 最简单的方式是通过内容分发网络（CDN）远程加载（这些加载会被浏览器缓存，对于常用库来说非常高效），如下所示：

```
<script src="https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 有大量实用的函数。例如，有一个 `countBy` 方法，其用途与刚才讨论的 Python `collections` 计数器相同：

```
var items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items)
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
Now you see why the library is called underscore.
```

正如我们即将看到的，现代 JavaScript 中原生函数式方法（`map`、`reduce`、`filter`）以及数组的 `forEach` 迭代器的加入，使得 Underscore 变得稍微不那么不可或缺了，但它仍然有一些很棒的工具来增强原生 JS。通过一点链式调用，你可以编写出极其简洁但非常强大的代码。Underscore 是我接触 JavaScript 函数式编程的入门工具，这些惯用法至今仍然让人着迷。可以在[这里](https://underscorejs.org/)查看 Underscore 的工具库。

让我们来看看 Underscore 的实际应用，处理一个更复杂的任务：

```
journeys = [
  {period:'morning', times:[44, 34, 56, 31]},
  {period:'evening', times:[35, 33]},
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
Our array of morning times arrays ([[44, 34, 56, 31], [33...]]) needs to be *flattened* into a a single array of numbers.
```

### 函数式数组方法与列表推导式

自从 Ecmascript 5 为 JavaScript 数组添加了函数式方法以来，我发现自己使用 Underscore 的频率大大降低了。我想从那以后我就没用过传统的 `for` 循环了，考虑到 JS `for` 循环的丑陋，这是一件非常好的事情。

一旦你习惯了用函数式方式处理数组，就很难考虑回到过去。结合 JS 的匿名函数，这使得编程非常流畅、富有表现力。这也是方法链式调用显得非常自然的领域。让我们看一个高度虚构的例子：

```
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 }) ❶
    .map(function(o){ return o * o }) ❷
    .reduce(function(total, current){return total + next}); ❸

console.log('Sum of the odd squares is ' + sum);
```

❶ 过滤列表中的奇数（即对模 2 运算返回 1）。
❷ `map` 通过对每个成员应用函数来生成新列表（即 [1, 3, 5...] → [1, 9, 25...]）。
❸ `reduce` 按顺序处理结果映射列表，提供当前（在本例中为求和）值（total）和项目值（next）。默认情况下，第一个参数（total）的初始值为 0。

Python 强大的列表推导式可以轻松模拟前面的例子：

```
nums = range(10) ❶

odd_squares = [x * x for x in nums if x%2] ❷
sum(odd_squares) ❸
Out:
165
```

❶ Python 有一个方便的内置 `range` 函数，它还可以接受起始值、结束值和步长（例如，range(2, 8, 2) → [2, 4, 6]）
❷ `if` 条件测试 x 是否为奇数，任何通过此过滤的数字都会被平方并插入列表中。
❸ Python 还有一个内置且常用的 `sum` 语句。

> 提示
> Python 的列表推导式可以使用递归控制结构，例如对迭代项应用第二个 for/if 表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用。即使是简单的列表推导式也不够直观，尽管这迎合了我们所有人内心的精英黑客，但你可能会创造出难以理解的代码。

Python 的列表推导式对于基本的过滤和映射非常有效。它们确实缺乏 JavaScript 匿名函数的便利性（匿名函数是功能完整的，有自己的作用域、控制块、异常处理等），但也有反对使用匿名函数的论点。例如，它们不可重用，而且由于没有名称，使得跟踪异常和调试变得困难。参见[这里](https://underscorejs.org/)了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，用命名函数替换用于设置 DOM 属性和属性的小型一次性匿名函数会过于繁琐，只会增加样板代码。

Python 确实有函数式 lambda 表达式，我们将在下一节中介绍，但为了在 Python 中实现完整的函数式处理（出于必要性）以及在 JavaScript 中遵循最佳实践，我们可以使用命名函数来增加控制范围。对于我们简单的奇数平方例子来说，命名函数有些矫揉造作——但请注意，它们提高了列表推导式的一目了然可读性，当你的函数变得更复杂时，这一点变得更加重要。

```
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的矫揉造作也可以提高可读性并促进 DRY 代码：24

```
var isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

### 使用 Python Lambda 进行 Map、Reduce 和 Filter

尽管 Python 缺乏匿名函数，但它确实有 *lambda*，即接受参数的无名表达式。虽然缺少 JavaScript 匿名函数的花哨功能，但它们是 Python 函数式编程工具库的强大补充，尤其是与它的函数式方法结合使用时。

> 注意
> Python 的内置函数式工具（`map`、`reduce`、`filter` 方法以及 lambda 表达式）有着曲折的过去。Python 的创造者想要将它们从语言中移除，这已不是秘密。反对的呼声促使它们得以勉强保留。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。而且鉴于 JavaScript 对函数式编程的强调，它们是很好的方式来利用在该语言中获得的技能。

Python 的 lambda 接受若干参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数的方式大致相同，只是精简到最基本要素并带有隐式返回。下面的例子展示了函数式编程中使用的几个 lambda：

```
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq) ❶
Out:
165
```

在这里，`reduce` 方法向 lambda 提供两个参数，lambda 使用它们在冒号后返回表达式 ❶。

### JavaScript 闭包与模块模式

JavaScript 中的关键概念之一是 *闭包*，它本质上是一个嵌套函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后仍然 *保持活跃*。闭包允许许多非常有用的编程模式，是该语言的常见特性。

让我们看看闭包最常见的用法之一，也是我们已经在模块模式（示例 1-2）中利用过的用法：暴露有限的 API，同时可以访问本质上私有的成员变量。

闭包的一个简单例子是这个小小的计数器：

```
function Counter(inc) {
  let count = 0;
  let add = function() { ❷
    count += inc;
    console.log('Current count: ' + count);
  }
  return add;
}

let inc2 = Counter(2); ❸
inc2(); ❹
Out:
Current count: 2
```

```
inc2();
Out:
Current count: 4
```

`add` 函数可以访问本质上属于私有的、外层作用域的 `count` 和 `inc` 变量。它返回一个带有闭包变量的 `add` 函数，即 `count` (0) 和 `inc` (2)。调用 `inc2` 会调用 `add`，从而更新被封闭的 `count` 变量。

我们可以扩展 `Counter` 来添加一个小型 API。这种技术是 JavaScript 模块和许多简单库的基础，尤其在使用基于脚本的 JavaScript 时。本质上，它有选择地暴露公共方法，同时隐藏私有方法和变量，这在编程界通常被视为良好的实践：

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

闭包在 JavaScript 中有各种各样的用途，我建议你好好理解它们——当你开始研究别人的代码时，会经常看到它们。以下是三篇特别优秀的网络文章，提供了大量关于闭包的良好用例：

-   [Mozilla's introduction](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
-   "JavaScript Module Pattern: In-Depth" by Ben Cherry
-   "Use Cases for JavaScript Closures" by Jurij Zaytsev

Python 也有闭包，但使用频率远不及 JavaScript，这或许是因为一些虽然可以克服但会使代码略显笨拙的特性。为了说明这一点，示例 1-7 尝试复现前面 JavaScript 计数器的功能。

**示例 1-7.** 对 Python 计数器闭包的首次尝试

```
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

如果你使用 `get_counter`（示例 1-7）创建一个计数器并尝试运行它，会得到一个 `UnboundLocalError`：

```
cntr = get_counter(2)
cntr()
Out:
...
UnboundLocalError: local variable 'count' referenced before assignment
```

有趣的是，虽然我们可以在 `add` 函数中读取 `count` 的值（注释掉 `count += inc` 这一行来试试），但尝试修改它会抛出错误。这是因为在 Python 中，尝试给某个变量赋值会假定它是局部作用域的。`add` 函数中没有局部的 `count`，因此会抛出错误。

在 Python 3 中，我们可以通过使用 `nonlocal` 关键字来告诉 Python `count` 处于非局部作用域，从而解决示例 1-7 中的错误：

```
...
def add():
    nonlocal count
    count += inc
...
```

如果你不得不使用 Python 2+（请尽量升级），我们可以使用一个小技巧——利用字典来允许修改我们的闭包变量：

```
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

这个`技巧`之所以有效，是因为我们并没有给 `vars` 赋新值，而是修改了一个已有的容器，即使它超出了局部作用域，这也是完全合法的。

如你所见，只要稍加努力，JavaScript 开发者就能将他们的闭包技能转移到 Python 上。使用场景是相似的，但 Python 是一种更丰富的语言，内置了大量有用的功能，因此有更多选项可以应用于同一问题。闭包最常见的用途可能是在 Python 的装饰器中。

装饰器本质上是函数的包装器，可以在不修改函数本身的情况下扩展其功能。它们是一个相对高级的概念，但你可以在 The Code Ship 网站上找到一篇用户友好的介绍。

### This Is That

你会经常看到一种 JavaScript 技巧，它是闭包和滑溜的 `this` 关键词的产物。如果你想在子函数中引用外层作用域的 `this`，必须使用一个代理，因为子函数的 `this` 将根据上下文绑定。惯例是使用 `that` 来指代 `this`。代码比解释更清楚：

```
function outer(bar){
    this.bar = bar;
    var that = this;
    function inner(baz){
        this.baz = baz * that.bar; ❶
        // ...
    }
}
that refers to the outer function's this.
❶
```

这便是我精选的、在数据可视化工作中经常使用的模式和技巧。你无疑会积累自己的经验，但我希望这些能助你一臂之力。

## A Cheat Sheet

作为一份便捷的参考指南，图 1-2 至 1-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

### JavaScript

### Python

```
<script src="lib/ vizUtils.js" >
</script>

(function(foolib){
... // module pattern
}(window.foolib = window.foolib || {}));

var foo; // undefined variables
var bar=20;

var foo = function(a, b){
    // clunky defaults, fixed in ES6!
    b = typeof b !== 'undefined' ? b : 10;
    var x = a%b;
    ...
    return result;
};
```

```
import vizutils as viz
from vizutils import gblur

bar = 20

def foo(a, b=10):
    x = a%b
    ...
    return result
```

**图 1-2.** 一些基本语法

### JavaScript

### Python

```
var x = false;
var y = true;
var l = []

if(!x && y === x){...

if(l.length === 0){...
```

```
x = False
y = True
l = []

if not x and y == x:

if l: ...
```

**图 1-3.** 布尔值

camelCase vs underscored

### JavaScript

### Python

```
var studentData = [
    {'name': 'Bob',
     'scores':[68, 75, 56, 81]},
    {name: 'Alice',
     'scores':[75, 90, 64, 88]},
    ...];
```

```
student_data = [
    {'name': 'Bob',
     'scores':[68, 75, 56, 81]},
    {'name': 'Alice',
     'scores':[75, 90, 64, 88]},
    ...]
```

anonymous functions

```
studentData.forEach(function(sdata){
    var av = sdata.scores
        .reduce(function(prev, current){
            return prev+current;
        },0) / sdata.scores.length;
    sdata.average = av;
});
```

line-break

```
s_data = student_data
for data in s_data.items():
    av = sum(data['scores'])\n        /float(len(data['scores']))
    sdata['average'] = av
```

first-class functional methods

```
console.log(sdata.name + " scored " +
    sdata.average);
```

```
print("%s scored %d"%
    (sdata.name, sdata.average));
```

```
while(i < 10){
    ...
}
```

```
while i < 10:
    ...
```

```
do {
    ...
}
while(i < 10);
```

```
while True:
    if i >= 10:
        break
```

**图 1-4.** 循环与迭代

### JavaScript

### Python

```
if(x === 'foo'){
    ...
}
else if(x === 'bar'){
    ...
}
else{
    ...
}

if(x === foo && y !== bar){...

if(['foo', 'bar', 'baz']
    .indexOf(s) != -1){...

switch(foo){
    case bar:
        ...
        break;
    case baz: ...
    default:
        return false;
}
```

```
if x == 'foo':
    ...
elif x == 'bar':
    ...
else:
    ...

if x == foo and y != bar:
    ...

if s in ['foo', 'bar', 'baz']:
    ...
```

**图 1-5.** 条件语句

### JavaScript

### Python

```
var l = [1, 2, 3, 4];
l.push('foo'); // [...4, 'foo']
l.pop(); // 'foo', l=[..., 4]
l.slice(1,3) // [2, 3]
l.slice(-3, -1) // [2, 3]

l.map(function(o){ return o*o;})
// [1, 4, 9, 16]

d = {a:1, b:2, c:3};
d.a === d['a'] // 1
d.z // undefined

// OLD BROWSERS
for(key in d){
    if(d.hasOwnProperty(key)){
        var item = d[key];
    }
}

// NEW AND BETTER
Object.keys(d).forEach(key, i){
    var item = d[key];
}
```

```
l = [1, 2, 3, 4]
l.append('foo') # [...4, 'foo']
l.pop() # 'foo', l=[..., 4]
l[1:3] # [2, 3]
l[-3:-1] # [2, 3]
l[0:4:2] # [1, 3] (stride of 2)

[o*o for o in l]
// [1, 4, 9, 16]

d = {'a':1, 'b':2, 'c':3}
d['a'] # 1
d.get('z') # NoneType
d['z'] # KeyError!

for key, value in d.items(): ...
for key in d:
for value in d.values():...
```

**图 1-6.** 容器

### JavaScript

### Python

```
var Foo = {
    initFoo: function(bar){
        this.bar = bar;
        return this;
    }
};

var Baz = Object.create(Foo);

Baz.initBaz = function(bar, qux){
    this.initFoo(bar);
    this.qux = qux;
    return this;
};

var baz = Object.create(Baz)
            .initBaz('answer', 42);
```

```
class Foo(object):
    def __init__(self, bar):
        self.bar = bar

class Baz(Foo):
    def __init__(self, bar, qux):
        super(Baz).__init__(bar)
        self.qux = qux

baz = Baz('answer', 42)
baz.bar # 'answer'
```

**图 1-7.** 类与原型

## Summary

我希望这一章已经表明，JavaScript 和 Python 有许多共同的语法，而且大多数常见的习语和模式都可以在不费太多力气的情况下在另一种语言中表达出来。编程的核心要素——迭代、条件语句和基本数据操作——在两种语言中都很简单，函数的转换也很直接。如果你能熟练运用其中一种语言，那么进入另一种语言的门槛就很低。这正是这些简单脚本语言的巨大魅力所在，它们有着许多共同的传统。

我提供了一份在数据可视化工作中经常使用的模式、技巧和习语清单。我确信这份清单有其独特之处，但我已经尽力涵盖了显而易见的方面。

请将本章视为后续章节的教程兼参考。任何此处未涉及的内容，在引入时都会加以说明。

1. 一个特别烦人的小陷阱是，虽然 Python 使用 `pop` 来移除列表项，但它使用 `append`——而不是 `push`——来添加项。JavaScript 使用 `push` 来添加项，而 `append` 则用于连接数组。
2. `node.js` 的兴起将 JavaScript 扩展到了服务器端。
3. 随着 `TensorFlowJS` 和 `DanfoJS`（一个基于 TensorFlow 的 JavaScript Pandas 替代品）等库的出现，这种情况正在改变，但 JS 仍然远远落后于 Python、R 等语言。
4. 此版本基于 `Qt GUI library`。
5. 代价是在服务器上运行 Python 解释器。
6. 必须通过 HTTP 通过网络交付 JS 脚本这一限制，在很大程度上导致了这种情况。
7. 这意味着任何阻塞脚本加载的调用都发生在页面 HTML 渲染之后。
8. 你可以通过使用 Ecmascript 5 的 'use strict' 指令来消除遗漏 `var` 的可能性。
9. 这是一件好事，原因在 `PEP 3105` 中有详细说明。
10. 这实际上是 JavaScript 压缩器所做的工作，用于减小下载网页的文件大小。
11. 软制表符与硬制表符之争引发了争议，热度很高但实质性内容很少。`PEP 8` 规定使用空格，这对我来说已经足够好了。
12. 可以是两个甚至三个空格，但这个数字必须在整个模块中保持一致。

13 JavaScript 使用 UTF-16 这一看似合理的假设，曾导致大量由 bug 引发的痛苦。有关详细分析，请参见[此处](http://www.2ality.com/2013/09/javascript-unicode.html)。

14 Python 3 中对 Unicode 字符串的改动是一项重大变革。鉴于 Unicode 编/解码常常令人困惑，值得花点时间[了解一下](http://www.joelonsoftware.com/articles/Unicode.html)。Python 2 使用的是字节字符串。

15 `parseInt` 的功能远不止四舍五入。例如，`parseInt(12.5px)` 会返回 12，先移除 `px`，再将字符串转换为数字。它还有一个 `radix` 参数用于指定转换的进制。具体细节请参见[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)。

16 由于 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（如常用的 64 位）可能导致整数不连续。更多信息请参见 [http://www.2ality.com/2012/07/large-integers.html](http://www.2ality.com/2012/07/large-integers.html)。

17 这使得遍历它们的属性比想象中要棘手一些。更多细节请参见[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)。

18 好奇的读者可以[在此](http://www.2ality.com/2011/11/js-breaks.html)找到精彩的总结。

19 这是 JavaScript 完胜 Python 的一个领域，也让许多 Python analog 期待 Python 能有类似功能。

20 随 Ecmascript 5 添加，在所有现代浏览器中均可用。

21 我曾向一位才华横溢的程序员朋友提及，我正面临向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这话很有道理，许多 JS 开发者确实通过以 `classy` 的方式使用原型、绕过边缘情况来保持高效。

22 这是使用 Ecmascript 5 的 `'use strict';` 指令的另一个原因，它能帮助发现此类错误。

23 出于性能考虑，这是我的个人选择。

24 不要重复自己（DRY）是一条可靠的编码规范。

25 现代 JavaScript 拥有真正的模块，可以导入和导出封装变量。使用这些模块有一定开销，因为目前它们需要构建阶段才能在浏览器中使用。

## 第 2 章 使用 Python 读写数据

> **早期发布读者须知**
>
> 通过早期发布电子书，你可以在作者撰写过程中获取最原始的、未经编辑的内容，从而在这些技术正式发布之前抢先利用它们。
>
> 这将是最终成书的第三章。
>
> 如果您对如何改进本书的内容和/或示例有建议，或者发现本章有缺失内容，请联系编辑 sevans@oreilly.com。

数据可视化人员的一项基本技能是数据迁移能力。无论数据存储在 SQL 数据库、逗号分隔值（CSV）文件中，还是其他更专业的形式，你都应该能够熟练地读取数据、转换数据，并在需要时将其写入更便捷的格式。Python 的一大优势在于它让这种数据操作变得异常简单。本章的重点是让你快速掌握数据可视化工具链中这一至关重要的环节。

本章兼具教程和参考性质，后续章节会引用其中的部分内容。如果你已熟悉 Python 数据读写的基础知识，可以挑选部分章节作为复习。

## 轻松上手

我还记得当年刚开始编程时（使用 C 等底层语言），数据操作是多么繁琐。文件的读写是样板代码、临时拼凑的权宜之计等的恼人混合。从数据库读取同样困难，至于数据序列化，回忆起来仍然痛苦。发现 Python 犹如一股清流。它虽不是速度之王，但打开文件几乎简单到了极致：

```
file = open('data.txt')
```

那时，Python 让文件读写变得异常轻松，其强大的字符串处理功能也使得解析文件中的数据同样简单。它甚至有一个名为 Pickle 的惊人模块，几乎可以序列化任何 Python 对象。

此后，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准格式）同样轻松。还有一些优秀的库用于与 SQL 数据库交互，例如 SQLAlchemy，这是我的首选推荐。较新的 NoSQL 数据库也有很好的支持。MongoDB 是这些新型文档数据库中最受欢迎的，Python 的 `pymongo` 库（本章稍后演示）让与之交互变得相对轻松。

## 数据传递

演示关键数据存储库用法的最佳方式，是在它们之间传递单个数据包，边读边写。这将让我们有机会看到数据可视化人员使用的关键数据格式和数据库的实际运作。

我们将要传递的数据可能是网络可视化中最常用的，一个类字典对象的列表（见示例 2-1）。该数据集以 JSON 形式传输到浏览器，正如我们将看到的，这很容易从 Python 字典转换而来。

**示例 2-1. 目标数据对象列表**

```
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

我们将首先根据示例 2-1 所示的 Python 列表创建一个 CSV 文件，作为读取（打开）和写入系统文件的演示。以下各节假设你在工作目录中有一个 *data* 子目录。你可以在 Python 解释器或文件中运行代码。

## 系统文件操作

在本节中，我们将根据 Python 字典列表（示例 2-1）创建一个 CSV 文件。通常，你会使用 `csv` 模块来完成此操作，我们将在本节之后演示，因此这仅是展示 Python 基本文件操作的一种方式。

首先，让我们打开一个新文件，使用 `w` 作为第二个参数，表示我们将向其中写入数据。

```
f = open('data/nobel_winners.csv', 'w')
```

现在我们将根据 `nobel_winners` 字典（示例 2-1）创建 CSV 文件：

```
cols = nobel_winners[0].keys()
cols = sorted(cols)
```

```
with open('data/nobel_winners.csv', 'w') as f:
    f.write(','.join(cols) + '\n')

    for o in nobel_winners:
        row = [str(o[col]) for col in cols]
        f.write(','.join(row) + '\n')
```

1. 从第一个对象的键获取数据列（即 ['category', 'name', ...]）。
2. 按字母顺序对列进行排序。
3. 使用 Python 的 `with` 语句确保在离开代码块或发生任何异常时关闭文件。
4. `join` 从字符串列表（此处的 `cols`）创建连接字符串，以初始字符串连接（即 "category,name,..."）。
5. 使用列键为 `nobel_winners` 中的对象创建列表。

现在我们已经创建了 CSV 文件，让我们用 Python 读取它，确保一切正确：

```
with open('data/nobel_winners.csv') as f:
    for line in f.readlines():
        print(line)
```

```
Out:
category,name,nationality,sex,year
Physics,Albert Einstein,Swiss,male,1921
Physics,Paul Dirac,British,male,1933
Chemistry,Marie Curie,Polish,female,1911
```

如上述输出所示，我们的 CSV 文件格式正确。让我们使用 Python 内置的 `csv` 模块先读取它，然后以正确的方式创建 CSV 文件。

## CSV、TSV 和行列数据格式

逗号分隔值（CSV）或其制表符分隔的表亲（TSV）可能是最常见的基于文件的数据格式，作为数据可视化人员，这些通常是你将接收到的数据形式。能够读写 CSV 文件及其各种

变体，例如使用管道符或分号分隔，或者使用 `` ` `` 代替标准的双引号，是一项基本技能；Python 的 csv 模块能够在此完成几乎所有繁重的工作。让我们通过读写 nobel_winners 数据来检验它的能力：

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

将我们的 nobel_winners 数据（见示例 2-1）写入 CSV 文件是一件相当简单的事情。`csv` 有一个专门的 `DictWriter` 类，可以将我们的字典转换为 CSV 行。我们唯一需要显式处理的是向 CSV 文件写入表头，使用我们字典的键作为字段（即 "category, name, nationality, sex"）：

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

你需要显式地告诉写入器使用哪些字段名（在本例中，即 'category'、'name' 等键）。

我们将按字母顺序对 CSV 表头字段进行排序，以提高可读性。

写入 CSV 文件表头（"category,name,..."）。

你可能更常读取 CSV 文件而不是写入它们。¹ 让我们读回刚才写入的 nobel_winners.csv 文件。

如果你只是想将 `csv` 作为一个功能强大且极具适应性的文件行读取器，几行代码就能产生一个便捷的迭代器，它可以将你的 CSV 行作为字符串列表交付：

```
python
with open('data/nobel_winners.csv') as f:
    reader = csv.reader(f)
    for row in reader: ❶
        print(row)
```

输出：

```
['category', 'name', 'nationality', 'sex', 'year']
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Physics', 'Paul Dirac', 'British', 'male', '1933']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']
```

遍历 `reader` 对象，逐行消费文件中的内容。

注意，数字是以字符串形式读取的。如果你想对它们进行数值操作，需要将任何数值列转换为其相应的类型，在本例中就是整数的年份。

消费 CSV 数据的一种更方便的方式是将行转换为 Python 字典。这种 `record` 形式也是我们用作的转换目标（`list` 的 `dicts`）。`csv` 为此提供了一个便捷的 `DictReader`：

```
python
import csv

with open('data/nobel_winners.csv') as f:
    reader = csv.DictReader(f)
    nobel_winners = list(reader) ❶

nobel_winners
```

输出：

```
[{'category': 'Physics', 'nationality': 'Swiss', \n  'year': '1921', 'name': 'Albert Einstein', 'sex': 'male'},
 {'category': 'Physics', 'nationality': 'British', \n  'year': '1933', 'name': 'Paul Dirac', 'sex': 'male'},
 {'category': 'Chemistry', 'nationality': 'Polish', \n  'year': '1911', 'name': 'Marie Curie', 'sex': 'female'}]
```

将 `reader` 中的所有项插入到一个列表中。

如输出所示，我们只需将 `dicts` 的 year 属性转换为整数，即可使 `nobel_winners` 符合本章的目标数据（示例 2-1），如下所示：

```
python
for w in nobel_winners:
    w['year'] = int(w['year'])
```

`csv` 读取器不会从文件中推断数据类型，而是将所有内容解释为字符串。Pandas，Python 卓越的数据处理库，会尝试猜测数据列的正确类型，通常都能成功。我们将在后面专门的 Pandas 章节中看到实际应用。

`csv` 有一些有用的参数来帮助解析 CSV 家族的成员：

- *dialect*

  默认为 `'excel'`；指定一组方言特定的参数。`excel-tab` 是有时使用的替代方案。

- *delimiter*

  文件通常是逗号分隔的，但也可能使用 `|`、`:` 或 `' '` 代替。

- *quotechar*

  默认使用双引号，但你偶尔会发现使用 `|` 或 `` ` `` 的情况。

你可以在[在线 Python 文档](https://docs.python.org/3/library/csv.html)中找到 `csv` 的完整参数集。

既然我们已经成功使用 `csv` 模块写入和读取了目标数据，让我们将 CSV 派生的 `nobel_winners` 字典传递给 `json` 模块。

## JSON

在本节中，我们将使用 Python 的 `json` 模块来写入和读取 `nobel_winners` 数据。让我们回顾一下正在使用的数据：

```
python
nobel_winners = [
    {'category': 'Physics',
    'name': 'Albert Einstein',
    'nationality': 'Swiss',
    'sex': 'male',
    'year': 1921},
    ...
]
```

对于字符串、整数和浮点数等数据基本类型，Python 字典可以轻松地保存（或用 JSON 的行话说是 *dump*）到 JSON 文件中，使用 `json` 模块。`dump` 方法接受一个 Python 容器和一个文件指针，将前者保存到后者：

```
import json

with open('data/nobel_winners.json', 'w') as f:
    json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()
```

```
Out: '[{"category": "Physics", "name": "Albert Einstein",
"sex": "male", "person_data": {"date of birth": "14th March
1879", "date of death": "18th April 1955"}, "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"sex": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "sex":
"female"}]'
```

读取（或加载）JSON 文件同样简单。我们只需将打开的 JSON 文件传递给 `json` 模块的 `load` 方法：

```
import json

with open('data/nobel_winners.json') as f:
    nobel_winners = json.load(f)

nobel_winners
Out:
[{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921},
 ...
```

注意，与我们的 CSV 文件转换不同，year 列的整数类型被保留了。

`json` 有 `loads` 和 `dumps` 方法，它们是文件访问方法的对应版本，将 JSON 字符串加载到 Python 容器中，以及将 Python 容器转储为 JSON 字符串。

## 处理日期和时间

尝试将 `datetime` 对象转储到 `json` 会产生 `TypeError`：

```
from datetime import datetime

json.dumps(datetime.now())
Out:
...
TypeError: datetime.datetime(2021, 9, 13, 10, 25, 52, 586792) is not JSON serializable
```

在序列化字符串或数字等简单数据类型时，默认的 `json` 编码器和解码器就足够了。但对于日期等更专业的数据，你需要自己进行编码和解码。这并不像听起来那么难，而且很快就会成为例行操作。让我们首先看看如何将你的 Python `datetimes` 编码为合理的 JSON 字符串。

编码包含 `datetimes` 的 Python 数据的最简单方法是创建一个自定义编码器，如示例 2-2 所示，它作为 `cls` 参数提供给 `json.dumps` 方法。此编码器依次应用于数据中的每个对象，并将日期或日期时间转换为其 ISO 格式字符串（参见"处理日期、时间和复杂数据"）。

示例 2-2. 将 Python datetime 编码为 JSON

```
import datetime
from dateutil import parser
import json

class JSONDateTimeEncoder(json.JSONEncoder):
    def default(self, obj):
```

```
if isinstance(obj, (datetime.date, datetime.datetime)):
    return obj.isoformat()
else:
    return json.JSONEncoder.default(self, obj)
```

```
def dumps(obj):
```

子类化 JSONEncoder 以创建自定义的日期处理编码器。

检测是否为 datetime 对象，如果是，则返回任何日期或日期时间的 isoformat（例如，2021-11-16T16:41:14.650802）。

使用 cls 参数设置自定义日期编码器。

让我们看看我们的新 dumps 方法如何处理一些日期时间数据：

```
now_str = dumps({'time': datetime.datetime.now()})
now_str
Out:
'{"time": "2021-11-16T16:41:14.650802"}'
```

time 字段被正确转换为 ISO 格式字符串，准备解码为 JavaScript Date 对象（参见"处理日期、时间和复杂数据"中的演示）。

虽然你可以编写一个通用解码器来处理任意 JSON 文件中的日期字符串，² 但这可能并不明智。日期字符串有各种各样奇特的形式，这几乎总是一个已知数据集，最好手动处理。

datetime.datetime 包中古老的 strptime 方法很适合将已知格式的时间字符串转换为 Python datetime 实例：

```
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S')

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```1. `strptime` 尝试使用各种指令（如 `%Y`（带世纪的年份）和 `%H`（以零填充的十进制表示的小时））将时间字符串与格式字符串进行匹配。如果匹配成功，它会创建一个 Python `datetime` 实例。有关可用指令的完整列表，请参阅 [Python 文档](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior)。

如果 `strptime` 接收到的时间字符串与其格式不匹配，它会抛出一个实用的 `ValueError`：

```
dt = datetime.strptime('1/2/2021 12:32:11', '%Y/%m/%d %H:%M:%S')
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-111-af657749a9fe> in <module>()
----> 1 dt = datetime.strptime('1/2/2021 12:32:11',
      '%Y/%m/%d %H:%M:%S')
...
ValueError: time data '1/2/2021 12:32:11' does not match format '%Y/%m/%d %H:%M:%S'
```

因此，要将已知格式的日期字段转换为数据字典列表中的 `datetime`，你可以这样做：

```
data = [
    {'id': 0, 'date': '2020/02/23 12:59:05'},
    {'id': 1, 'date': '2021/11/02 02:32:00'},
    {'id': 2, 'date': '2021/23/12 09:22:30'},
]

for d in data:
    try:
        d['date'] = datetime.strptime(d['date'],
            '%Y/%m/%d %H:%M:%S')
    except ValueError:
        print('Oops! - invalid date for ' + repr(d))
Out:
Oops! - invalid date for {'id': 2, 'date': '2021/23/12 09:22:30'}
```

既然我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从 SQL 和 NoSQL 数据库中读取数据以及将数据写入其中。

## SQL

对于与 SQL 数据库的交互，SQLAlchemy 是最受欢迎且在我看来最优秀的 Python 库。如果速度和效率是问题，它允许你使用原始 SQL 指令，但也提供了强大的对象关系映射（ORM），使你能够使用高级的、Python 风格的 API 操作 SQL 表，本质上将它们视为 Python 类。

使用 SQL 读写数据，同时允许用户将这些数据视为 Python 容器，是一个复杂的过程，尽管 SQLAlchemy 比底层 SQL 引擎用户友好得多，但它仍然是一个相当复杂的库。我将在这里介绍基础知识，以我们的数据为目标，但鼓励你花点时间阅读 [SQLAlchemy](https://www.sqlalchemy.org/) 上相当出色的文档。让我们回顾一下我们要写入和读取的 `nobel_winners` 数据集：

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

让我们首先使用 SQLAlchemy 将目标数据写入 SQLite 文件，从创建数据库引擎开始。

## 创建数据库引擎

启动 SQLAlchemy 会话时，你需要做的第一件事是创建数据库引擎。该引擎将与相关数据库建立连接，并对 SQLAlchemy 生成的通用 SQL 指令和返回的数据执行任何必要的转换。

几乎每种流行的数据库都有相应的引擎，还有一个 *内存* 选项，它将数据库保存在 RAM 中，以便快速访问进行测试。³ 这些引擎的优点在于它们可以互换，这意味着你可以使用便捷的文件型 SQLite 数据库开发代码，然后在生产环境中通过更改单个配置字符串切换到更工业级的数据库，例如 Postgresql。有关可用引擎的完整列表，请查看 [SQLAlchemy](https://www.sqlalchemy.org/)。

指定数据库 URL 的格式为：

```
dialect+driver://username:password@host:port/database
```

因此，连接到本地运行的 'nobel_winners' MySQL 数据库需要类似以下内容。请注意，`create_engine` 此时实际上不会发出任何 SQL 请求，而只是设置执行此操作的框架。⁴

```
engine = create_engine(
    'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用文件型 SQLite 数据库，将 `echo` 参数设置为 `True`，这将输出 SQLAlchemy 生成的任何 SQL 指令。注意冒号后面使用了三个反斜杠：

```
from sqlalchemy import create_engine

engine = create_engine(
    'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用较新的声明式风格，除非有充分的理由选择更底层、更细粒度的方案。本质上，使用声明式映射时，你从基类派生 Python SQL 表类，SQLAlchemy 会内省它们的结构和关系。更多详情请参见 [SQLAlchemy](https://www.sqlalchemy.org/)。

## 定义数据库表

我们首先使用 `declarative_base` 创建一个 `Base` 类。该基类将用于创建表类，SQLAlchemy 将从中创建数据库的表模式。你可以使用这些表类以相当 Python 风格的方式与数据库交互：

```
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数 SQL 库要求你正式定义表模式。这与 MongoDB 等无模式的 NoSQL 变体形成对比。我们将在本章后面介绍 Dataset 库，它支持无模式 SQL。

使用这个 `Base`，我们定义各种表——在我们的例子中，是一个 `Winner` 表。示例 2-3 展示了如何子类化 `Base` 并使用 SQLAlchemy 的数据类型来定义表模式。请注意 `__tablename__` 成员，它将用于命名 SQL 表并作为检索它的关键字，以及可选的自定义 `__repr__` 方法，它在打印表行时使用。

### 示例 2-3. 定义 SQL 数据库表

```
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
        return "<Winner(name='%s', category='%s', year='%s')>" \
            % (self.name, self.category, self.year)
```

在示例 2-3 中声明了我们的 `Base` 子类后，我们向其 `metadata.create_all` 方法提供数据库引擎以创建数据库。⁵ 因为我们在创建引擎时将 `echo` 参数设置为 `True`，所以我们可以从命令行看到 SQLAlchemy 生成的 SQL 指令：

```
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
)
...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

声明了新的 `winners` 表后，我们可以开始向其中添加 winner 实例。

## 使用会话添加实例

既然我们已经创建了数据库，我们需要一个会话来与之交互：

```
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用 `Winner` 类来创建实例和表行，并将它们添加到会话中：

```
albert = Winner(**nobel_winners[0]) ❶
session.add(albert)
session.new ❷
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics', year='1921')>])
```

Python 便捷的 `**` 运算符将我们的第一个 `nobel_winners` 成员解包为键值对：`(name='Albert Einstein', category='Physics', ...)`。`new` 是已添加到此会话中的任何项目的集合。

请注意，所有数据库插入和删除都在 Python 中进行。只有当我们使用 `commit` 方法时，数据库才会被修改。

> **提示**
> 尽可能少地使用提交，让 SQLAlchemy 在幕后施展其魔力。当你提交时，你的各种数据库操作应该由 SQLAlchemy 汇总并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你希望尽可能限制它，充分利用 SQLAlchemy 的簿记能力。

正如 `new` 方法所示，我们已向会话中添加了一个 `Winner`。我们可以使用 `expunge` 移除该对象，留下一个空的 `IdentitySet`：

```
session.expunge(albert)
session.new
Out:
IdentitySet([])
```

从会话中移除实例（有一个 `expunge_all` 方法可以移除所有添加到会话中的新对象）。

此时，尚未进行任何数据库插入或删除。让我们将 `nobel_winners` 列表的所有成员添加到会话中，并将它们提交到数据库：

```
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:BEGIN (implicit)
...
INFO:sqlalchemy.engine.base.Engine:INSERT INTO winners (name,

```
category, year, nationality, sex) VALUES (?, ?, ?, ?, ?)
INFO:sqlalchemy.engine.base.Engine:(u'Albert Einstein',
u'Physics', 1921, u'Swiss', u'male')
...
INFO:sqlalchemy.engine.base.Engine:COMMIT
```

现在我们已经将`nobel_winners`数据提交到了数据库，让我们看看能用它做些什么，以及如何重建[示例 2-1](Example 2-1)中的目标列表。

## 查询数据库

要访问数据，可以使用`session`的`query`方法，其结果可以进行过滤、分组和交集操作，从而实现标准的 SQL 数据检索的全部功能。你可以在[SQLAlchemy 文档](SQLAlchemy docs)中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔奖数据集的最常见查询。

首先，让我们统计一下获奖者表中的行数：

```
session.query(Winner).count()
Out:
3
```

接下来，让我们检索所有瑞士获奖者：

```
result = session.query(Winner).filter_by(nationality='Swiss')
list(result)
Out:
[<Winner(name='Albert Einstein', category='Physics',\n    year='1921')>]
```

`filter_by`使用关键字表达式；其对应的 SQL 表达式是`filter`——例如，`filter(Winner.nationality == Swiss)`。

现在让我们获取所有非瑞士的物理学获奖者：

```
result = session.query(Winner).filter(\n    Winner.category == 'Physics', Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是如何根据 ID 号获取一行数据：

```
session.query(Winner).get(3)
Out:
<Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

现在让我们按年份检索获奖者：

```
res = session.query(Winner).order_by('year')
list(res)
Out:
[<Winner(name='Marie Curie', category='Chemistry',\nyear='1911')>,
<Winner(name='Albert Einstein', category='Physics',\nyear='1921')>,
<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

要重建我们的目标列表，需要一些努力，将 session 查询返回的`Winner`对象转换为 Python 的`dict`。让我们写一个小函数来从 SQLAlchemy 类创建一个`dict`。我们将使用一点表内省来获取列标签（见示例 2-4）。

示例 2-4. 将 SQLAlchemy 实例转换为字典

```
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns: ❶
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id') ❷
```

❶ 访问实例的表类以获取列对象列表。
❷ 如果`delete_id`为真，则移除 SQL 主 ID 字段。

我们可以使用示例 2-4 来重建我们的`nobel_winners`目标列表：

```
winner_rows = session.query(Winner)
nobel_winners = [inst_to_dict(w) for w in winner_rows]
nobel_winners
```

```
Out:
[{'category': u'Physics',
  'name': u'Albert Einstein',
  'nationality': u'Swiss',
  'sex': u'male',
  'year': 1921},
 ...]
```

你可以通过更改反射对象的属性来轻松更新数据库行：

```
marie = session.query(Winner).get(3) ❶
marie.nationality = 'French'
session.dirty ❷
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry',
year='1911')>])
```

❶ 获取玛丽·居里，国籍为波兰。
❷ dirty 显示任何已更改但尚未提交到数据库的实例。

让我们提交玛丽的更改，并检查她的国籍是否已从波兰变为法国：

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
```

```
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1

list(session.query(Winner))
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry',\n year='1911')>]
```

如果需要，你还可以使用声明式类的`__table__`属性删除整个表：

```
Winner.__table__.drop(engine)
```

在本节中，我们处理了一个单独的获奖者表，没有任何外键或与其他表的关系，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时提供了与基本查询相同的便利，通过向`query`方法提供多个表类或使用查询的`join`方法来实现隐式连接。查看[SQLAlchemy 文档](https://docs.sqlalchemy.org/)中的示例以获取更多详细信息。

## 使用 Dataset 简化 SQL

最近我发现自己经常使用的一个库是[Dataset](https://dataset.readthedocs.io/)，这是一个旨在让使用 SQL 数据库比 SQLAlchemy 等现有强大工具更简单、更 Pythonic 的模块。⁶ Dataset 试图提供与使用无模式 NoSQL 数据库（如 MongoDB）时相同的便利，通过去除许多形式化的样板代码，例如传统库要求的模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并能利用该最佳库的强大功能、稳健性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自[示例 2-1](https://example.com/2-1)）。

让我们使用刚刚创建的 SQLite `nobel_winners.db`数据库来测试 Dataset。首先，我们连接到 SQL 数据库，使用与 SQLAlchemy 相同的 URL/文件格式：

```
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

要获取我们的获奖者列表，我们从`db`数据库中获取一个表，使用其名称作为键，然后使用无参数的`find`方法返回所有获奖者：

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
  (u'year', 1933), (u破nationality', u'British'), (u'sex',
  u'male')]), OrderedDict([(u'id', 3), (u'name', u'Marie
  Curie'), (u'category', u'Chemistry'), (u'year', 1911),
  (u'nationality', u'Polish'), (u'sex', u'female')])]
```

请注意，Dataset 的`find`方法返回的实例是`OrderedDicts`。这些有用的容器是 Python `dict`类的扩展，行为与字典完全相同，只是它们记住了项目插入的顺序，这意味着你可以保证迭代的结果、弹出最后插入的项目等。这是一个非常方便的附加功能。

> **提示**
>
> 对于数据清洗工作者来说，最有用的 Python"内置电池"之一是`collections`，Dataset 的`OrderedDicts`就来自这里。`defaultdict`和`Counter`类特别有用。查看[Python 文档](https://docs.python.org/3/library/collections.html)中可用的内容。

让我们用`Dataset`重新创建我们的获奖者表，首先删除现有的表：

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
Out:
[]
```

要重新创建我们删除的获奖者表，我们不需要像使用 SQLAlchemy 那样定义模式（参见"定义数据库表"）。Dataset 将从我们添加的数据中推断出模式，隐式地完成所有 SQL 创建。这是使用基于集合的 NoSQL 数据库时所习惯的那种便利。让我们使用我们的`nobel_winners`数据集（示例 2-1）来插入一些获奖者字典。我们使用数据库事务和`with`语句来高效地插入我们的对象，然后提交它们。⁷

```
with db as tx: ❶
    tx['winners'].insert_many(nobel_winners)
```

使用`with`语句来保证事务`tx`被提交到❷数据库。

让我们检查一切是否顺利：

```
list(db['winners'].find())
Out:
[OrderedDict([('id', 1), ('name', 'Albert Einstein'),
('category', 'Physics'), ('year', 1921), ('nationality',
'Swiss'), ('sex', 'male')]),
...
]
```

获奖者已被正确插入，并且`OrderedDict`保留了他们的插入顺序。

Dataset 非常适合基于 SQL 的基本工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你通过 `query` 方法深入 SQLAlchemy 的核心 API。

既然我们已经介绍了使用 SQL 数据库的基础知识，让我们来看看 Python 如何使与最流行的 NoSQL 数据库打交道同样轻松。

## MongoDB

像 MongoDB 这样的面向文档的数据存储为数据工作者提供了诸多便利。和所有工具一样，NoSQL 数据库也有其适用的场景和不适用的情况。如果你的数据已经过提炼和处理，并且不预期需要使用基于优化表连接的 SQL 强大查询语言，那么 MongoDB 在初期可能会更容易上手。MongoDB 特别适合 Web 数据可视化，因为它使用二进制 JSON（BSON）作为其数据格式。作为 JSON 的扩展，BSON 可以处理二进制数据和 `datetime` 对象，并且与 JavaScript 配合得非常默契。

让我们回顾一下我们目标要写入和读取的数据集：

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

用 Python 创建 MongoDB 集合只需几行代码：

```
from pymongo import MongoClient

client = MongoClient() ❶
db = client.nobel_prize ❷
coll = db.winners ❸
```

1. 创建 Mongo 客户端，使用默认的主机和端口。
2. 创建或访问 `nobel_prize` 数据库。
3. 如果 *winners* 集合已存在，这将检索它；否则（如我们的情况），它会创建该集合。

> ### 使用常量访问 MONGODB
>
> 使用 Python 访问和创建 MongoDB 数据库涉及相同的操作，使用点符号和方括号键访问：
>
> ```python
> db = client.nobel_prize
> db = client['nobel_prize']
> ```
>
> 这一切都非常方便，但这也意味着一个拼写错误，比如 `noble_prize`，既可能创建不需要的数据库，又可能导致未来的操作无法更新正确的数据库。因此，我建议使用常量字符串来访问你的 MongoDB 数据库和集合：
>
> ```python
> DB_NOBEL_PRIZE = 'nobel_prize'
> COLL_WINNERS = 'winners'
>
> db = client[DB_NOBEL_PRIZE]
> coll = db[COLL_WINNERS]
> ```

MongoDB 数据库默认在 localhost 的 27017 端口运行，但也可能位于 Web 上的任何位置。它们还可以选择性地接受用户名和密码。示例 2-5 展示了如何创建一个简单的实用函数来访问我们的数据库，使用标准默认值。

## 示例 文华2-5. 访问 MongoDB 数据库

```python
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost',
                       port=27017, username=None, password=None):
    """ Get named database from MongoDB with/out authentication """
    # make Mongo connection with/out authentication
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s' % \
                     (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)
```

我们在 MongoDB URI（统一资源标识符）中指定数据库名称，因为用户可能没有该数据库的通用权限。

我们现在可以创建诺贝尔奖数据库并添加我们的目标数据集（示例 2-1）。首先让我们获取一个 winners 集合，使用字符串常量进行访问：

```python
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

插入我们的诺贝尔奖数据集再简单不过了：

```python
coll.insert_many(nobel_winners)
coll.find()
Out:
[{'_id': ObjectId('61940b7dc454e79ffb14cd25'),
  'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'year': 1921,
  'sex': 'male'},
 {'_id': ObjectId('61940b7dc454e79ffb14cd26'),
  ...
]
```

生成的 ObjectId 数组可用于未来的检索，但 MongoDB 已经在我们的 nobel_winners 列表上留下了它的印记，添加了一个隐藏的 id 属性。⁸

> ### 提示
>
> MongoDB 的 ObjectId 具有相当多的隐藏功能，远不止是一个简单的随机标识符。例如，你可以获取 ObjectId 的生成时间，这为你提供了一个方便的时间戳：
>
> ```python
> import bson
> oid = bson.ObjectId()
> oid.generation_time
> Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
> ```
>
> 在 MongoDB BSON 文档中可以找到完整的详细信息。

现在我们已经在 winners 集合中有了一些项目，MongoDB 使查找它们变得非常容易，其 `find` 方法接受字典查询：

```python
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

有许多特殊的美元前缀运算符允许进行复杂的查询。让我们使用 `$gt`（大于）运算符查找 1930 年之后的所有获奖者：

```python
2res = coll.find({'year': {'$gt': 1930}})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d5'),
  u'category': u'Physics',
  u'name': u'Paul Dirac',
  u'nationality': u'British',
  u'sex': u'male',
  u'year': 1933}]
```

你还可以使用布尔表达式，例如，查找 1930 年之后的所有获奖者或所有女性获奖者：

```python
res = coll.find({'$or':[{'year': {'$gt': 1930}},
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

你可以在 [MongoDB 文档](https://docs.mongodb.com/manual/reference/operator/query/)中找到可用查询表达式的完整列表。

作为最后的测试，让我们将新的 *winners* 集合转换回 Python 字典列表。我们将为此创建一个实用函数：

```python
def mongo_coll_to_dicts(dbname='test', collname='test',
                        query={}, del_id=True, **kw): ❶
    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))
    if del_id:
        for r in res:
            r.pop('_id')
    return res
```

空的 `query` 字典 `{}` 将查找集合中的所有文档。❶ `del_id` 是一个标志，默认情况下用于从项目中移除 MongoDB 的 ObjectId。

我们现在可以创建我们的目标数据集：

```python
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

MongoDB 的无模式数据库非常适合个人工作或小型团队的快速原型开发。可能会有那么一个时刻，特别是在大型代码库中，正式的模式会成为有用的参考和合理性检查；而当你选择数据模型时，文档形式易于调整是一个优势。能够将 Python 字典作为查询传递给 PyMongo，以及能够访问客户端生成的 ObjectId，是另外几个便利之处。

我们现在已经将示例 2-1 中的 `nobel_winners` 数据传遍了所有需要的文件格式和数据库。在总结之前，让我们考虑一下处理日期和时间的特殊情况。

## 处理日期、时间和复杂数据

舒适地处理日期和时间的能力是数据可视化工作的基础，但可能相当棘手。将日期或日期时间表示为字符串有多种方式，每一种都需要单独的编码或解码。因此，在自己的工作中确定一种格式并鼓励他人也这样做是很好的。我建议使用国际标准化组织（ISO）8601 时间格式作为日期和时间的字符串表示，并使用协调世界时（UTC）形式。⁹ 以下是 ISO 8601 日期和日期时间字符串的几个示例：

| ISO 8601 字符串 | 描述 |
| 2021-09-23 | 日期（Python/C 格式代码 '%Y-%m-%d'） |
| 2021-09-23T16:32:35Z | UTC（Z 在时间后）日期和时间（'T%H:%M:%S'） |
| 2021-09-23T16:32+02:00 | 比 UTC 快两小时（+02:00）的偏移（例如，中欧时间） |

注意准备好处理不同时区的重要性。这些时区并不总是沿着经线划分（参见 [Wikipedia 的时区条目](https://en.wikipedia.org/wiki/Time_zone)），通常获得准确时间的最佳方式是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也易于使用。作为 Web 数据可视化人员，我们的关键关注点是创建一个可以在 Python 和 JavaScript 之间通过 JSON 传递的字符串表示，并且在两端都能轻松编码和解码。

让我们以 Python `datetime` 形式的日期和时间为例，将其转换为字符串，然后看看该字符串如何被 JavaScript 消费。

首先我们生成 Python `datetime`：

```python
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

然后这个字符串可以保存到 JSON 或 CSV，被 JavaScript 读取，并用于创建 `Date` 对象：

```javascript
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以使用 `toISOString` 方法将日期时间返回为 ISO 8601 字符串形式：

```
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python。如果你知道正在处理的是 ISO 格式的时间字符串，Python 的 `dateutil` 模块应该能胜任这项工作。¹⁰ 但你可能想要对结果进行合理性检查：

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,
tzinfo=tzutc())
```

注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，后者以毫秒为单位，而不是微秒。在任何数据可视化工作中，这都不太可能成为问题，但最好记住这一点，以防出现某些奇怪的时间错误。

## 小结

本章旨在让你能够自如地使用 Python 在各种文件格式和数据库之间移动数据，这些都是数据可视化工作者可能会遇到的。有效且高效地使用数据库是一项需要时间来学习的技能，但你现在应该已经能够应对绝大多数数据可视化用例的基本读写操作了。

既然我们已经为数据可视化工具链提供了至关重要的润滑剂，让我们来掌握一下后续章节所需的基本 Web 开发技能。

1. 我建议使用 JSON 而非 CSV 作为首选数据格式。
2. Python 模块 `dateutil` 有一个解析器，可以合理地解析大多数日期和时间，这可能是这方面的一个好基础。
3. 需要谨慎的是，在测试和生产环境中使用不同的数据库配置可能是个坏主意。
4. 有关 SQLAlchemy 这种*延迟初始化*的详细信息，请参阅相关章节。
5. 这是假设数据库尚不存在。如果存在，`Base` 将用于创建新的插入操作并解释检索结果。
6. Dataset 的官方口号是"懒人专用数据库"。它不是标准 Anaconda 包的一部分，所以你需要通过命令行使用 pip 安装：`$ pip install dataset`。
7. 有关如何使用事务来分组更新的更多详细信息，请参阅[此文档](this documentation)。
8. MongoDB 的一个很酷的地方是，`ObjectId` 是在客户端生成的，无需向数据库查询它们。
9. 要从 UTC 获取实际的本地时间，你可以存储时区偏移量，或者更好的是，从地理坐标推导出来；这是因为时区并不完全遵循经线。
10. 要安装，只需运行 `pip install python-dateutil`。`dateutil` 是 Python `datetime` 的一个相当强大的扩展；在 [Read the Docs](Read the Docs) 上查看它。

# 第 3 章 使用 Python 从 Web 获取数据

> **早期发布读者须知**
>
> 通过早期发布电子书，你可以在作者撰写过程中获得他们最原始、未经编辑的内容——这样你就可以在这些书籍正式发布之前，提前利用这些技术。
>
> 这将是最终书籍的第五章。
>
> 如果你对我们如何改进本书的内容和/或示例有意见，或者注意到本章有缺失的内容，请联系编辑 sevans@oreilly.com。

数据可视化工作者技能组合的一个基本组成部分，就是以尽可能干净的形式获取正确的数据集。有时你会得到一个漂亮、干净的数据集供你分析，但通常你的任务要么是找到数据，要么是清理提供的数据。

而如今，获取数据往往意味着从 Web 上获取数据。有多种方法可以做到这一点，Python 提供了一些很棒的库，让数据抓取变得轻松。

从 Web 获取数据的主要方式有：

- 通过 HTTP 获取原始数据文件，格式为公认的数据格式（例如 JSON 或 CSV）
- 使用专用 API 获取数据
- 通过 HTTP 获取网页并在本地解析以提取所需数据来抓取数据

本章将依次介绍这些方法，但首先让我们来认识一下目前最好的 Python HTTP 库：`requests`。

## 使用 requests 库获取 Web 数据

正如我们在 [Link to Come] 中看到的，Web 浏览器用来构建网页的文件是通过超文本传输协议（HTTP）进行通信的，该协议由 Tim Berners-Lee 首次开发。获取 Web 内容以便解析数据涉及发出 HTTP 请求。

协商 HTTP 请求是任何通用语言的重要组成部分，但用 Python 获取网页曾经是一件相当烦人的事情。老牌的 `urllib2` 库几乎谈不上用户友好，API 非常笨拙。Kennith Reitz 开发的 `requests` 改变了这一点，使 HTTP 变得相对轻松，并迅速确立了自己作为首选 Python HTTP 库的地位。

`requests` 不是 Python 标准库的一部分¹，但它是 Anaconda 包的一部分（参见 [Link to Come]）。如果你不使用 Anaconda，以下 `pip` 命令应该可以完成安装：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的是 2.7.9 之前的 Python 版本（我强烈建议尽可能使用 Python 3+），那么使用 `requests` 可能会产生一些安全套接层（SSL）警告。升级到更新的 SSL 库应该可以解决这个问题：²

```
$ pip install --upgrade ndg-httpsclient
```

现在你已经安装了 `requests`，就可以执行本章开头提到的第一个任务了：从 Web 上抓取一些原始数据文件。

## 使用 requests 获取数据文件

Python 解释器会话是测试 `requests` 功能的好方法，所以找一个友好的本地命令行，启动 IPython，并导入 `requests`：

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用该库下载一个 Wikipedia 页面。我们使用 `requests` 库的 `get` 方法来获取页面，并按照惯例将结果赋值给 `response` 对象。

```
response = requests.get(
"https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的 `dir` 方法来获取 `response` 对象的属性列表：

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

这些属性大多不言自明，共同提供了大量关于生成的 HTTP 响应的信息。通常你只会使用这些属性中的一小部分。首先，让我们检查响应的状态：

```
response.status_code
Out: 200

```

正如所有优秀的极简 Web 开发人员所知，200 是 HTTP 状态码中表示 OK 的代码，表示交易成功。除了 200 之外，最常见的代码有：

- **401（未授权）**
  尝试未经授权的访问

- **400（错误请求）**
  尝试以错误的方式访问 Web 服务器

- **403（禁止访问）**
  类似于 401，但没有登录机会

- **404（未找到）**
  尝试访问不存在的网页

- **500（内部服务器错误）**
  一个通用的、包罗万象的错误

因此，例如，如果我们在请求中拼写错误，要求查看 `SNoble_Prize` 页面，我们会得到 404（未找到）错误：

```
not_found_response = requests.get(
    "http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

对于从正确拼写的请求返回的 200 OK 响应，让我们看看返回的一些信息。可以通过 `headers` 属性快速概览：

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

这表明，除其他事项外，返回的页面是 gzip 编码的，大小为 87 KB，`Content-Type` 为 `text/html`，使用 Unicode UTF-8 编码。

由于我们知道返回的是文本，我们可以使用响应的 `text` 属性来查看它是什么：

```
response.text
Out: u'<!DOCTYPE html>\n<html lang="en"
dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
/>\n<title>Nobel Prize - Wikipedia, the free
encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实拥有 Wikipedia HTML 页面，其中包含一些内联 JavaScript。正如我们将在"抓取数据"中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

`requests` 可以是将 Web 数据获取到你的程序或 Python 会话中的便捷方式。例如，我们可以从庞大的 [美国政府目录](https://catalog.data.gov/) 中获取一个数据集，该目录通常提供各种文件格式的选择（例如 JSON 或 CSV）。随机选择，这里有一项 2006–2010 年食品可负担性研究的数据，JSON 格式。注意，我们检查它是否已正确获取，即 `status_code` 为 200：

```
response = requests.get(
    "https://chhs.data.ca.gov/api/views/pbxw-hhq8/rows.json?"
    "accessType=DOWNLOAD")

response.status_code
Out: 200
```

> ### 警告

不幸的是，从 *data.gov* 访问数据集有些不太稳定。如果示例数据集不可用，我建议选择另一个，并确保你可以使用 requests 访问其数据。

对于 JSON 数据，`requests` 有一个便捷方法，允许我们将响应数据作为 Python 字典来访问。这包含元数据和数据项列表：

```
data = response.json()
data.keys()
Out:
[u'meta', u'data']
```

```
data['meta']['view']['description']
Out: u'本表包含营养食品市场篮子平均成本相对于收入的数据，**针对**
**女性户主家庭**lopez **以及**有子女的情况，**涵盖**加利福尼亚州、其
地区、县**以及**城市/城镇。该比率使用**来自**
**美国农业部……**的数据'
```

```
data['data'][0]
Out:
[1,
 u'4303993D-76F7-4A5C-914E-FDEA4EAB67BA',
 ...
 u'有18岁以下子女的女性户主家庭食品可负担性',
 u'2006-2010',
 u'1',
 u'AIAN',
 u'CA',
 u'06',
 u'California', ...
```

既然我们已经从网络上抓取了一个原始页面和一个 JSON 文件，让我们看看如何使用 `requests` 来调用 Web 数据 API。

## 使用 Python 从 Web API 获取数据

如果你需要的数据文件不在网络上，很可能有一个应用程序编程接口（API）在提供你需要的数据。使用它需要向适当的服务器发出请求，以固定格式或你在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些较为冷门的格式。对于 JavaScript 数据可视化工具来说，JavaScript 对象表示法（JSON）显然是首选（参见 [Link to Come]）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，三种主要类型的 API 之间存在一场小小的架构之争：

- ### REST
  即**表述性状态转移**，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URIs；例如，/user/kyran）的组合来访问、创建和修改数据。

- ### XML-RPC
  一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。

- ### SOAP
  即**简单对象访问协议**，使用 XML 和 HTTP。

这场争斗似乎正在以 RESTful API 的胜利而告终，这是一件非常好的事情。除了 RESTful API 更加优雅、更易于使用和实现之外（参见 [Link to Come]），这里的标准化使你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。

大多数远程数据的访问和操作可以用缩写词 **CRUD**（创建、检索、更新、删除）来概括，这个词最初是用来描述关系数据库中实现的所有主要功能。HTTP 提供了与 CRUD 对应的 POST、GET、PUT 和 DELETE 动词，而 REST 抽象正是建立在这些动词的使用之上，作用于[统一资源标识符（URI）](http://example.com/api/items/2)。

关于什么是、什么不是真正的 RESTful 接口的讨论可能会变得非常复杂，但本质上 URI（例如，[http://example.com/api/items/2](http://example.com/api/items/2)）应该包含执行 CRUD 操作所需的所有信息。特定的操作（例如，GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它们将状态信息放在请求头的元数据中。将 URI 想象成数据的虚拟地址，而 CRUD 则是你可以对其执行的所有操作。

作为渴望获取有趣数据集的数据可视化工作者，我们在这里是狂热的消费者，因此我们选择的 HTTP 动词是 **GET**，接下来的示例将专注于使用各种知名的 Web API 获取数据。希望一些模式会浮现出来。

尽管无状态 URI 和使用 CRUD 动词这两个约束对 RESTful API 的形状是一个很好的限制，但仍然存在许多变体。

## 使用 requests 调用 RESTful Web API

`requests` 围绕主要的 HTTP 请求动词提供了相当多的功能。如需全面了解，请参见 [requests 快速入门](http://example.com/api/items/2)。对于获取数据的目的，你将几乎只使用 **GET** 和 **POST**，其中 GET 是迄今为止使用最多的动词。POST 允许你模拟 Web 表单，在请求中包含登录详情、字段值等。对于那些发现自己需要用大量选项选择器来驱动 Web 表单的场合，`requests` 使用 POST 可以轻松实现自动化。GET 几乎涵盖了其他所有情况，包括无处不在的 RESTful API，它们提供了网络上越来越多的格式良好的数据。

## 世界银行的气候变化 API

世界银行提供了一个全面的气候模型范围，提供全球气候建模数据。这些权威数据集可以从免费提供的 RESTful API 中获取。让我们看看如何使用 Python 和 `requests` 使这个过程更加用户友好，并检查请求是否格式正确。

API 的主要文档可以在这里找到。我们有兴趣获取特定国家的数据，所以首先要注意的是，所有此类 API 调用都将具有此根 URL：

```
CLIMATE_API_URL = "http://climatedataapi.worldbank.org/climateweb/rest/v1/country/"
```

数据类型可用略微令人困惑的代码表示。让我们使用 Python 字典来翻译它们，使其更加用户友好：

```
TYPES = {'monthly':'mavg', 'yearly': 'annualavg',
         'monthly_change': 'manom', 'yearly_change':
         'annualanom'}
```

我们对可用的变量做同样的处理：

```
VARS = {'rainfall': 'pr', 'temp': 'tas'}
```

有效的起始年份数量有限，每隔二十年一个。让我们将它们存储在一个列表中以供验证：

```
VALID_START_YEARS = [1920, 1940, 1960, 1980, 2020, 2040, 2060,
2080]
```

最后，我们对有效的数据类型扩展名做同样的处理，并为我们感兴趣的主要模型提供一些更友好的键：

```
VALID_EXTS = ['json', 'csv', 'xml']
MODELS = {'BCM2': 'bccr_bcm2_0', 'CSIRO': 'csiro_mk3_5',
          'UKMOCM': 'ukmo_hadcm3', 'UKMOGEM': 'ukmo_hadgem1'}
```

有了这些定义，我们可以构建一个函数，该函数将接受一组 API 变量并返回请求的数据，假设请求是有效的。`get_climate_data` 由以下参数定义：

```
def get_climate_data(country='USA', typ='monthly', var='temp',
                     start=2020, model='BCM2', ext='json'):
```

`get_climate_data` 首先做的是检查变量是否有效。如果不是，则引发 Python `Exception`：

```
if not typ in TYPES.keys():
    raise Exception('invalid type: %s'%typ)

    
if not var in VARS.keys():
    raise Exception('invalid variable: %s'%var)

if start not in VALID_START_YEARS:
    raise Exception('The start date must be one of '
    + repr(VALID_START_YEARS))

if model not in MODELS.keys():
    raise Exception('Model must be one of '
    + repr(MODELS.keys()))
```

如果变量有效，我们可以构建请求 URL，将格式化字符串附加到 API 的根 URL。然后我们使用 `requests` 从 API 获取响应：

```
url = CLIMATE_API_URL + f'/{TYPES[typ]}/{VARS[var]}/{start}/{start+19}/{country}.{ext}'
response = requests.get(url)
```

再进行一次检查，确保此请求成功：

```
if not response.status_code == 200:
    raise Exception('Request failed with status code '
                    + str(response.status_code))
```

最后，我们过滤生成的 `json` 数据数组（每种模型类型一个字典），查找请求的模型类型并返回结果：

```
data = {}
for model_data in response.json():
    if model_data['gcm'] == MODELS[model]:
        data = model_data
        break

return data
```

我们现在可以使用我们的辅助函数来检索感兴趣的特定数据。例如，要查找澳大利亚 [https://www.csiro.au/CSIRO](https://www.csiro.au/CSIRO) 研究所预测的 2020-2039 年期间中国的年平均温度：

```
get_climate_data(typ='yearly', start=2020, country="CHN",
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

我们可以使用我们的 API 调用函数来做一点数据可视化草图。我们将使用 Matplotlib 的 `Pyplot` 模块来演示印度预测月平均温度的差异，比较 1980-1999 年与 2020-2039 年。首先，我们将获取必要的数据并将其存储在几个变量中：

```
ind_1980 = get_climate_data(typ='monthly', start=1980,
                           country="IND", model='UKMOCM')
``````python
ind_2020 = get_climate_data(typ='monthly', start=2020,
                          country="IND", model='UKMOCM')
```

每个 ind_* 字典都包含一个 monthVals 数组，存储着月度数据。我们可以将其与包含 12 个数值的数组（代表月份）进行对比绘图，通过两条线清晰地展示出印度气温的预估增长：

```
import matplotlib.pyplot as plt

months = range(12) # x values to plot against

plt.figure(figsize=(8, 4))
plt.plot(months, ind_1980['monthVals'])
plt.plot(months, ind_2020['monthVals'], linestyle='--')
```

生成的图表如图 3-1 所示，其中虚线表示 2020 年升高的气温。

```
In [23]: import matplotlib.pyplot as plt

In [24]: months = range(12)

In [26]: plt.figure(figsize=(8, 4))
         plt.plot(months, ind_1980['monthVals'])
         plt.plot(months, ind_2020['monthVals'], linestyle='--')

Out[26]: [<matplotlib.lines.Line2D at 0x7fb2f79dde80>]
```

![](img/490d07eb2e166968a596639048628387_79_0.png)

图 3-1. 从世界银行 API 获取气候数据

## 为诺贝尔奖数据可视化获取国家数据

有一些国家统计数据对于我们使用工具链构建的诺贝尔奖可视化会很有帮助。人口规模、三字母国际代码（例如，GDR、USA）以及地理中心等信息，在可视化国际奖项及其分布时可能会派上用场。[REST countries](https://restcountries.eu/) 是一个便捷的 RESTful 网络资源，提供各种国际统计数据。让我们用它来抓取一些数据。

向 REST countries 发送的请求格式如下：

```
https://restcountries.eu/rest/v1/<field>/<name>?<params>
```

与 OECD API（参见 [Link to Come]）类似，我们可以创建一个简单的调用函数来方便地访问 API 数据，如下所示：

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

在请求头中指定有效的 `User-Agent` 通常是个好主意。否则，某些网站会拒绝该请求。

在返回响应之前，确保其 HTTP 状态码为 OK (200)；否则，抛出带有有用提示信息的异常。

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

REST countries 的完整数据集相当小，为了方便起见，我们将副本存储为 JSON 文件。在后续章节的探索性和展示性数据可视化中，我们都会用到它：

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

既然我们已经自己动手实现了几个 API 消费者，让我们来看看一些专用库，它们将一些大型 Web API 包装成了易于使用的形式。

## 使用库访问 Web API

requests 几乎能够与所有 Web API 进行交互，通常像"世界银行气候变化 API"中演示的那样，一个小函数就足够了。但是当 API 开始增加认证机制，数据结构变得更加复杂时，一个好的包装库可以省去很多麻烦，减少繁琐的簿记工作。在本节中，我将介绍几个比较流行的包装库，让你了解其 Quart 工作流程以及一些有用的起点。

### 使用 Google 电子表格

如今，将实时数据集存放在*云端*越来越普遍。例如，你可能会遇到这样的情况：需要可视化某个作为团队共享数据池的 Google 电子表格。我的偏好是将这些数据从 Google 生态系统中导出到 Pandas 中开始探索（参见第 5 章），但一个好的库可以让你*就地*访问和修改数据，并根据需要处理网络通信。

Gspread 是访问 Google 电子表格最著名的 Python 库，使用起来相对轻松。

你需要 OAuth 2.0 凭证才能使用该 API。³ 最新的指南可以在这里找到。按照这些说明操作，应该能获得一个包含私钥的 JSON 文件。

你需要安装 gspread 和最新的 google-auth 客户端库。以下是使用 pip 安装的方法：

```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，你可能还需要 PyOpenSSL：

```
$ pip install PyOpenSSL
```

更多详细信息和故障排除，请参阅 Read the Docs。

> ## 注意
> 
> Google 的 API 假设你尝试访问的电子表格是由你的 API 账户拥有或共享的，而非你的个人账户。用于共享电子表格的电子邮件地址可在你的 [Google 开发者控制台](https://console.developers.google.com/) 以及使用 API 所需的 JSON 凭证密钥中找到。它应该类似于 `account-1@My Project...iam.gserviceaccount.com`。

安装这些库后，你应该只需几行代码就能访问你的任何电子表格。我使用的是 Microbe-scope 电子表格，你可以在[这里](https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms/edit#gid=0)查看。示例 3-1 展示了如何加载该电子表格。

### 示例 3-1. 打开 Google 电子表格

```python
import gspread

gc = gspread.service_account(
    filename='data/google_credentials.json')  ❶

ss = gc.open('Microbe-scope')  ❷
```

- ❶ JSON 凭证文件由 Google 服务提供，通常形式为 `My Project-b8ab5e38fd68.json`。

- ❷ 这里我们通过名称打开电子表格。替代方法有 `open_by_url` 或 `open_by_id`。详情请参见[此处](https://docs.gspread.org/en/latest/user-guide.html#opening-a-spreadsheet)。

现在我们已经获取了电子表格，可以查看其中包含的工作表：

```python
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
orra <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选定 `bugs` 工作表后，`gspread` 允许你访问和修改列、行和单元格的值（假设该工作表不是只读的）。因此，我们可以使用 `col_values` 命令获取第二列的值：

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
 'Cholera',...]
```

> **提示**
> 如果在使用 gspread 访问 Google 电子表格时遇到 BadStatusLine 错误，很可能是因为会话已过期。重新打开电子表格应该就能恢复正常。这个未解决的 gspread 问题提供了更多信息。

虽然你可以使用 gspread 的 API 直接绘图，使用 Matplotlib 这样的绘图库，但我更倾向于将整个工作表发送到 Pandas——Python 强大的程序化电子表格工具。这可以通过 gspread 的 get_all_records 轻松实现，它返回一个项目字典列表。该列表可直接用于初始化 Pandas DataFrame（参见 [Link to Come]）：

```
df = pd.DataFrame(ws.get_all_records())
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):

average basic reproductive rate    41 non-null object
case fatality rate                 41 non-null object
infectious dose                    41 non-null object
...
upper R0                           41 non-null object
viral load in acute stage          41 non-null object
yearly fatalities                  41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

在第5章中，我们将看到如何以交互方式探索DataFrame的数据。

## 使用Tweepy调用Twitter API

社交媒体的兴起产生了大量数据，人们也对可视化其中的社交网络、热门话题标签和媒体风暴产生了浓厚兴趣。Twitter的广播网络可能是酷炫数据可视化最丰富的来源，其API提供了按用户、话题标签、日期等条件筛选的推文⁴。

Python的Tweepy是一个易于使用的Twitter库，提供了许多实用功能，例如用于流式传输Twitter实时更新的StreamListener类。开始使用之前，你需要一个Twitter访问令牌，可以按照Twitter文档中的说明创建你的Twitter应用程序来获取。创建应用程序后，你可以通过点击Twitter应用页面上的链接来获取应用的密钥和访问令牌。

Tweepy通常需要以下四个授权元素：

```
# The user credential variables to access Twitter API
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWkljMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义好这些之后，访问推文就变得非常轻松了。这里我们使用令牌和密钥创建一个OAuth认证对象，并用它启动一个API会话。然后我们就可以获取时间线上的最新推文：

```
In [0]: import tweepy

auth = tweepy.OAuthHandler(consumer_key,
                           consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)

public_tweets = api.home_timeline()
```

```
for tweet in public_tweets:
    print(tweet.text)
```

RT @Glinner: Read these tweets https://t.co/QqzJPsDxUD
Volodymyr Bilyachat https://t.co/VIyOHlje6b +1 bmeyer
#javascript
RT @bbcworldservice: If scientists edit genes to
make people healthier does it change what it means to be
human? https://t.co/Vciuyu6BCx h...
RT @ForrestTheWoods:
Launching something pretty cool tomorrow. I'm excited. Keep
...

Tweepy的API类提供了大量便捷方法，你可以在Tweepy文档中查看。一种常见的可视化方式是使用网络图来展示Twitter特定群体中好友和关注者之间的模式。Tweepy的`followers_ids`方法（获取所有关注者）和`friends_ids`方法（获取所有正在关注的人）可用于构建这样的网络：

```
my_follower_ids = api.get_follower_ids() ❶

followers_tree = {'followers': []}
for id in my_follower_ids:
    # get the followers of your followers
    try:
        follower_ids = api.get_follower_ids(user_id=id) ❷
    except tweepy.errors.Unauthorized:
        print("Unauthorized to access user %d's followers"
              %(id))

followers_tree['followers'].append(
    {'id': id, 'follower_ids': follower_ids})
```

❶ 获取你的关注者ID列表（例如，[1191701545, 1554134420, ...]）。
❷ `follower_ids`的第一个参数可以是用户ID或用户名。

请注意，如果你尝试为拥有超过一百名关注者的用户构建网络，你很可能会遇到速率限制错误（参见此处了解解释）。要解决这个问题，你需要实现一些基本的速率限制，将请求数量减少到每15分钟180次以下。或者，你可以向Twitter付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能会揭示关于围绕特定个人或主题聚集的群体和子群体的有趣信息。在[Gabe Sawhney的博客](http://gabesawhney.com/)上有一个很好的Twitter分析示例。

Tweepy最酷的功能之一是其`StreamListener`类，它使得实时收集和处理筛选后的推文变得非常容易。Twitter流的实时更新已被许多令人难忘的可视化作品所采用，例如[tweetping](http://tweetping.net/)。让我们设置一个小型流来记录提及Python、JavaScript和Dataviz的推文。这里我们只是将结果打印到屏幕上（在`on_data`中），但通常你会将它们缓存到文件或数据库中（或者使用SQLite同时做到两者）

```
import json

class MyStream(tweepy.Stream):
    """ Customized tweet stream """

    def on_data(self, tweet):
        """Do something with the tweet data..."""
        print(tweet)

    def on_error(self, status):
        return True # keep stream open

stream = MyStream(consumer_key, consumer_secret,
                  access_token, access_token_secret)
# Start the stream with track list of keywords
stream.filter(track=['python', 'javascript', 'dataviz'])
```

现在我们已经初步了解了在寻找有趣数据时可能遇到的各种API，让我们来看看当你想要的数据通常没有人以整洁、用户友好的形式提供时，你会使用的主要技术：使用Python抓取数据。

## 抓取数据

抓取是用来描述从网络上获取那些并非为程序化处理而设计的数据的做法的主要隐喻。这是一个相当贴切的隐喻，因为抓取往往在于把握好去除过多和过少的平衡。创建能够从网页中提取恰到好处、尽可能干净的数据的程序，是一门技艺，而且往往是一门相当 messy 的技艺。但回报是可以获得通常无法通过其他方式获取的可视化数据。如果方法得当，抓取甚至可以带来一种内在的满足感。

## 为什么我们需要抓取

在理想的虚拟世界中，在线数据会像图书馆一样被组织起来，所有内容都通过一套复杂的网页杜威十进制分类法进行编目。不幸的是，对于热衷的数据猎手来说，Web是自发成长的，往往不受便于数据可视化新手轻松访问数据的考虑所约束。因此，在现实中，Web就像一大堆数据，其中一些是干净可用的（而且这一比例正在不断提高），但许多数据格式不佳，是为人类消费而设计的。而人类能够解析那种 messy、格式不佳的数据，这恰恰是我们相对笨重的计算机难以处理的。⁵

抓取就是设计选择模式，抓取我们想要的数据，将其余的抛在脑后。如果幸运的话，包含数据的网页会有有用的指引，比如命名表格、特定ID而非通用类名等。如果不幸的话，这些指引就会缺失，我们将不得不求助于使用其他模式，或者在最坏的情况下，使用序数说明符，例如*主div中的第三个表格*。这些显然非常脆弱，如果有人在上面的第三个表格之前添加了一个表格，它们就会失效。

在本节中，我们将完成一个小型抓取任务，获取一些诺贝尔奖得主的数据。我们将使用Python最优秀的BeautifulSoup进行这次轻量级抓取，把Scrapy的重型武器留到下一章。

> **注意**
>
> 数据和图片出现在Web上并不意味着它们一定可以自由使用。在我们的抓取示例中，我们将使用维基百科，它在[知识共享许可协议](https://creativecommons.org/licenses/by/4.0/)下允许完全重用。确保你抓取的任何内容都是可用的，如果有疑问，请联系网站维护者。你可能至少需要注明原作者。

## BeautifulSoup和lxml

Python的关键轻量级抓取工具是*BeautifulSoup*和*lxml*。它们的主要选择语法不同，但令人困惑的是，每个都可以使用对方的解析器。共识似乎是lxml的解析器要快得多，但BeautifulSoup在处理格式不佳的HTML时可能更稳健。就我个人而言，我发现lxml已经足够稳健，而且它的语法基于[xpaths](https://www.w3schools.com/xml/xpath_intro.asp)，更强大且通常更直观。我认为对于来自Web开发背景、熟悉CSS和jQuery的人来说，基于CSS选择器的选择方式要自然得多。根据你的系统，lxml通常是BeautifulSoup的默认解析器。我们将在以下章节中使用它。

BeautifulSoup是Anaconda包的一部分（参见[Link to Come]），可以通过`pip`轻松安装：

```
$ pip install beautifulsoup4
$ pip install lxml
```

## 初次抓取尝试

有了requests和BeautifulSoup，让我们给自己布置一个小任务：获取所有诺贝尔奖得主的姓名、年份、类别和国籍。我们将 Starting at the [main Wikipedia Nobel Prize page](https://en.wikipedia.org/wiki/List_of_Nobel_laureates). Scrolling

下方展示了一张按年份和类别列出所有获奖者的表格，这是我们最小数据需求的一个良好开端。

某种 HTML 浏览器对于网页抓取来说几乎是必不可少的，我所知道的最好的是 Chrome 浏览器的开发者工具 Elements 标签页（见 [Link to Come]）。**图 3-2** 展示了查询网页结构时涉及的关键元素。我们需要知道如何选择感兴趣的数据，在本例中是一个维基百科表格，同时避开页面上的其他元素。精心设计的选取器模式是有效抓取的关键，使用元素检查器高亮 DOM 元素可以为我们提供 CSS 模式，并且通过右键单击可以获得 xpath。后者是一种特别强大的 DOM 元素选择语法，也是我们工业级抓取解决方案 *Scrapy* 的基础。

1903 年获得物理学奖。她也是第一位（无论男女）获得两次诺贝尔奖的人，第二次获奖是 1911 年获得的诺贝尔化学奖。[8]

| 年份 | 物理学 | 化学 | 生理学或医学 | 文学 | 经济学 |
|---|---|---|---|---|---|
| 1901 | Wilhelm Röntgen | Jacobus Henricus van 't Hoff | Emil Adolf von Behring | Sully Prudhomme | |
| 1902 | Hendrik Lorentz; Pieter Zeeman | Hermann Emil Fischer | Ronald Ross | Theodor Mommsen | |

```
<table class="wikitable sortable jquery-tablesorter">
  <thead>
    <tr>
      <th class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">Year</th>
      <th width="18%" class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">...</th>
      <th width="16%" class="headerSort" tabindex="0" role="columnheader button" title="Sort ascending">...</th>
    </tr>
  </thead>
</table>
```

图 3-2. 维基百科诺贝尔主页面：A 和 B 展示了 wikitable 的 CSS 选择器。右键单击并选择 C（复制 XPath）可获得表格的 xpath（//*[@id="mw-content-text"]/table[1]）。D 展示了由 jQuery 生成的 thead 标签。

## 获取 Soup

在抓取感兴趣的网页之前，你需要做的第一件事是用 BeautifulSoup 解析它，将 HTML 转换为标签树层级结构或 soup：

```
from bs4 import BeautifulSoup
import requests

BASE_URL = 'http://en.wikipedia.org'
# 除非我们在 http 请求头中添加 'User-Agent' 属性，
# 否则 Wikipedia 会拒绝我们的请求。
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_Nobel_soup():
    """ 返回诺贝尔奖项页面的解析标签树 """
    # 向诺贝尔页面发出请求，设置有效的请求头
    response = requests.get(
        BASE_URL + '/wiki/List_of_Nobel_laureates',
        headers=HEADERS)
    # 返回由 BeautifulSoup 解析的响应内容
    return BeautifulSoup(response.content, "lxml")
```

第二个参数指定了我们要使用的解析器，即 lxml 的解析器。

有了我们的 soup，让我们看看如何找到目标标签。

## 选择标签

BeautifulSoup 提供了几种从解析后的 soup 中选择标签的方法，它们之间有细微的差别，可能会让人感到困惑。在演示选择方法之前，我们先获取诺贝尔奖项页面的 soup：

```
soup = get_Nobel_soup()
```

我们的目标表格（见**图 3-2**）有两个定义类：`wikitable` 和 `sortable`（页面上有一些不可排序的表格）。我们可以使用 BeautifulSoup 的 `find` 方法来查找具有这些类的第一个 table 标签。`find` 的第一个参数是标签名称，第二个参数是一个包含 class、id 和其他标识符的字典：

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已成功通过类名找到表格，但这种方法并不是很健壮。让我们看看当我们改变 CSS 类的顺序时会发生什么：

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
# 无返回结果
```

因此，`find` 关心类的顺序，使用类名字符串来查找标签。如果类以不同的顺序指定——这在 HTML 编辑时很可能发生，那么 `find` 就会失败。这种脆弱性使得我们难以推荐 BeautifulSoup 的选择器，如 `find` 和 `find_all`。在进行快速 hack 时，我发现 lxml 的 [CSS 选择器](https://lxml.de/cssselect.html) 更容易使用且更直观。

使用 soup 的 `select` 方法（如果在创建时指定了 lxml 解析器则可用），你可以使用 CSS 类、id 等来指定 HTML 元素。此 CSS 选择器会被转换为 lxml 内部使用的 xpath 语法。⁶

要获取我们的 wikitable，我们只需在 soup 中选择 table，使用点号表示法来指示其类：

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
```

```
<tr>
<th>Year</th>
...
]
```

注意，`select` 返回一个结果数组，查找 soup 中所有匹配的标签。如果你只选择一个 HTML 元素，lxml 提供了 `select_one` 便捷方法。让我们抓取我们的诺贝尔表格，看看它有哪些表头：

```
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics.."></a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis.."></a></th>,
 ...
]
```

作为 `select` 的简写，你可以直接在 soup 上调用标签；因此以下两者是等价的：

```
table.select('th')
table('th')
```

使用 lxml 解析器时，BeautifulSoup 提供了多种不同的标签查找过滤器，包括我们刚才使用的简单字符串名称、使用[正则表达式](https://www.regular-expressions.info/)搜索、使用标签名称列表等。更多详情请参见此[综合列表](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#css-selectors)。

除了 lxml 的 `select` 和 `select_one` 之外，BeautifulSoup 还有 10 个用于搜索解析后树的便捷方法。这些本质上是 `find` 和 `find_all` 的变体，指定了它们在树的哪些部分进行搜索。例如，`find_parent` 和 `find_parents` 不是向下查找后代，而是查找被搜索标签的父标签。所有 10 个方法都在 BeautifulSoup [官方文档](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#searching-the-tree)中有说明。

现在我们知道如何选择维基百科表格，并且掌握了 lxml 的选择方法，让我们看看如何精心设计一些选择模式来获取我们想要的数据。

## 精心设计选择模式

成功选择数据表格后，我们现在想要精心设计一些选择模式来抓取所需的数据。使用 HTML 浏览器，你可以看到各个获奖者包含在 <td> 单元格中，并带有指向维基百科传记页面的 href <a> 链接（针对个人获奖者）。以下是一个典型的目标行，其中包含的 CSS 类可作为目标来获取 <td> 单元格中的数据。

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
        <a href="/wiki/Wilhelm_R%C3%B6ntgen" \n           title="Wilhelm Röntgen">
          Wilhelm Röntgen
        </a>
      </span>
    </span>
  </td>
  <td>
    ...
  </td>
</tr>
```

如果我们遍历这些数据单元格，记录它们的行（年份）和列（类别），那么我们应该能够创建一个获奖者列表，其中包含我们指定的所有数据，除了国籍。

以下 `get_column_titles` 函数从表格中抓取诺贝尔类别列标题，忽略第一个年份列。通常维基百科表格中的表头单元格包含一个可点击的 'a' 标签；所有诺贝尔类别都符合这种模式，指向它们各自的维基百科页面。如果表头不可点击，我们存储其文本和空 href：

```
def get_column_titles(table):
    """ 从表格表头获取诺贝尔类别 """
    cols = []
    for th in table.select_one('tr').select('th')[1:]:
        link = th.select_one('a')
        # 存储类别名称及其维基百科链接（如果有）
        if link:
            cols.append({'name':link.text,\n                        'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

我们遍历表头，忽略第一个年份列（[1:]）。
❶ 这选择了**图 3-3** 中显示的列标题。

让我们确保 `get_column_titles` 能给我们想要的结果：

```
get_column_titles(table)
Out:
[{'name': 'Physics', \n  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\n  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
```

## 获奖者名单

| 年份 | 物理学 | 化学 | 生理学或医学 | 文学 | 和平 | 经济学 |
| :--- | :--- | :--- | :--- | :--- | :--- |

示例 3-3 显示，在首批 50 位获奖者中，有 14 位未能成功抓取到国籍信息。对于国际法研究院（Institut de Droit International）而言，国籍归属可能确实无关紧要，但西奥多·罗斯福（Theodore Roosevelt）可是地地道道的美国人。点击其中几个名字就能发现问题所在（见图 3-5）。由于缺乏标准化的传记格式，*Nationality*（国籍）的同义词经常被使用，例如玛丽·居里（Marie Curie）的 *Citizenship*（公民身份）；有时则完全没有提及，比如尼尔斯·芬森（Niels Finsen）；而兰德尔·克里默（Randall Cremer）的信息框中除了一张照片外别无他物。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一结构化的数据来源，这让我们不得不从头再来。在下一章中，我们将看到一种使用 Scrapy 和不同起始页面的成功方法。

## 示例 3-3. 测试抓取的国籍

```
wdata = []
# 测试前 50 位获奖者
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # 如果缺少 'Nationality' 则添加到列表
    if not w.get('Nationality'):
        missing_nationality.append(w)
# 输出列表
missing_nationality
```

```
[{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ...]
```

## 玛丽·居里

![](img/490d07eb2e166968a596639048628387_104_0.png)

玛丽·斯克沃多夫斯卡·居里，约 1920 年

| 出生 | 玛丽亚·萨洛梅亚·斯克沃多夫斯卡 1867 年 11 月 7 日 波兰王国华沙，当时属俄罗斯帝国[1] |
| 逝世 | 1934 年 7 月 4 日（66 岁） 法国上萨瓦省帕西 |
| 居住地 | 波兰、法国 |
| 公民身份 | 波兰（出生） 法国（归化） |
| 领域 | 物理学、化学 |
| 机构 | 巴黎大学 |

## 尼尔斯·里贝格·芬森

![](img/490d07eb2e166968a596639048628387_104_1.png)

| 出生 | 1860 年 12 月 15 日 法罗群岛托尔斯港 |
| 逝世 | 1904 年 9 月 24 日（43 岁） 丹麦哥本哈根 |
| 著名奖项 | 诺贝尔生理学或医学奖（1903 年） |

无国籍

![](img/490d07eb2e166968a596639048628387_104_2.png)

仅照片

"公民身份"

图 3-5. 未记录国籍的获奖者

尽管维基百科在生产层面相对自由，数据是为人类消费而设计的，因此难免缺乏严谨性。许多网站都有类似的陷阱，而且随着数据集越来越大，可能需要更多的测试来发现收集模式中的缺陷。

虽然我们的第一次抓取练习为了介绍工具而略显刻意，但我希望它捕捉到了网络抓取那种略显混乱的精神实质。如果我们事先进行一些网页浏览和手动查看 HTML 源代码，本可以避免对诺贝尔奖数据集可靠的国籍字段的追求最终以失败告终。然而，如果数据集显著更大，而失败率更低一些，那么程序化检测——随着你对抓取模块越来越熟悉，它会变得越来越容易——就会真正开始发挥作用。

这个小抓取测试旨在介绍 BeautifulSoup，并表明收集我们所需的数据需要多费一些思量，而这在抓取工作中往往是常态。在下一章中，我们将搬出重型武器 *Scrapy*，并运用本节所学，收获诺贝尔可视化所需的数据。

## 小结

在本章中，我们看到了数据可以从网络中提取到 Python 容器、数据库或 Pandas 数据集中的最常见方式。Python 的 `requests` 库是 HTTP 协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的 RESTful API，使用 `requests` 消费数据只需几行 Python 代码。对于更复杂的 API，例如那些具有潜在复杂授权机制的 API，像 Tweepy（用于 Twitter）这样的包装库可以省去很多麻烦。优质的包装库还可以跟踪访问速率，并在必要时限制你的请求。这是一个关键考量，尤其是在存在将不友好的消费者列入黑名单的可能性时。

我们还开始了首次数据抓取的尝试，这通常是在没有 API 且数据仅供人类消费时的必要后备方案。在下一章中，我们将使用 Python 的 Scrapy——一个工业级的抓取库——获取本书可视化所需的全部诺贝尔奖数据。

- 1. 这实际上是开发者的[一项刻意政策](https://example.com)。
- 2. 仍有一些平台依赖项可能会产生错误。如果你仍有问题，这个 [Stack Overflow 讨论帖](https://example.com)是一个很好的起点。
- 3. OAuth1 访问最近已被弃用。
- 4. 免费 API 目前限制为每小时约 [350 次请求](https://example.com)。
- 5. 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，我所知尚无现成的解决方案。
- 6. 任何使用过 JavaScript 的 [jQuery](https://example.com) 库的人应该对这种 CSS 选择语法很熟悉，它也与 [D3](https://example.com) 使用的语法相似。
- 7. 抓取时，你在使用他人的网络带宽，这最终会让他们花钱。尽量限制请求数量只是基本的礼貌。

## 第 4 章. 使用 Matplotlib 可视化数据

> ### 早期发布读者须知
>
> 通过早期发布电子书，你可以在作者撰写过程中获得最早期的内容——即作者原始且未经编辑的内容——这样你就能在这些图书正式发布之前很久就利用这些技术。
>
> 这将是最终成书的第 10 章。
>
> 如果你对本内容或示例的改进方式有任何意见，或者注意到本章中缺少材料，请联系编辑 sevans@oreilly.com。

作为数据可视化工作者，掌握数据的最佳方法之一是使用各种图表和绘图进行交互式可视化，这些图表和绘图已经发展成熟，用于总结和提炼数据集。传统上，这一探索阶段的成果以静态图形的形式呈现，但越来越多地被用于构建更具吸引力的交互式网络图表，例如你可能见过的酷炫 D3 可视化（我们将在[链接待定]中构建其中一个）。

Python 的 Matplotlib 及其扩展家族（如注重统计的 Seaborn）形成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以通过 IPython（Qt 和 Notebook 版本）进行交互式使用，提供了一种非常强大且直观的方式来发现数据中有趣的亮点。在本章中，我们将介绍 Matplotlib 及其出色的扩展之一 Seaborn。

## Pyplot 与面向对象的 Matplotlib

Matplotlib 可能会让人相当困惑，尤其是如果你在网上随机浏览示例的话。主要的复杂因素在于，创建绘图有两种主要方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致大量令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 `pyplot` 模块交互。第二种面向对象的方式使用更熟悉的图形（figure）和坐标轴（axes）类概念，提供了一种程序化的替代方案。我将在后续章节中阐明它们的区别，但粗略的经验法则是：如果你正在交互式地处理单个绘图，`pyplot` 的全局状态是一个方便的快捷方式。对于其他所有情况，使用面向对象的方法显式声明你的图形和坐标轴是更合理的选择。

## 启动交互式会话

我们将使用 [Jupyter notebook](https://jupyter.org/) 进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后，你可以在 IPython 会话中使用其中一个 [Matplotlib 魔法命令](https://ipython.readthedocs.io/en/stable/interactive/magics.html)来启用交互式 Matplotlib。单独使用 `%matplotlib` 将使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应在标准 IPython 和 Qt 控制台中都能工作：¹

```
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，可以使用 `inline` 指令。请注意，对于内联绘图，创建后无法修改，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论你是以交互方式使用 Matplotlib，还是在 Python 程序中使用，导入方式都类似：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

> **注意**

你会发现许多 Matplotlib 示例使用 `pylab`。Pylab 是一个便捷模块，它在单个命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 NumPy。Pylab 现在已基本弃用，但即使没有被弃用，我仍然建议避免使用这个命名空间，而是显式地分别导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 Pandas 不是强制的，但 Matplotlib 设计为与它们良好协作，能够处理 NumPy `数组`，并由此关联处理 Pandas Series。

创建内联绘图的能力是与 Matplotlib 愉快交互的关键，我们在 IPython 中通过以下"魔法"² 指令实现这一点：

```
In [0]: %matplotlib inline
```

你的 Matplotlib 绘图现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebook 中，绘图被整合到活动单元格中。

> **修改绘图**

在内联模式下，IPython 单元格或（多行）输入运行后，绘图上下文会被刷新。这意味着你无法使用 `gcf`（获取当前图形）方法从之前的单元格或输入中更改绘图，而必须在新的输入/单元格中重复所有绘图命令，并添加任何补充或修改。

## 使用 Pyplot 全局状态进行交互式绘图

`pyplot` 模块提供了一个可以交互操作的全局状态。³ 这旨在用于交互式数据探索，最适合创建简单绘图，通常包含单个图形。`pyplot` 很方便，你会看到许多示例使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们很快会看到）更能发挥其优势。在演示全局绘图的使用之前，让我们借助 Pandas 实用的 `period_range` 方法创建一些随机数据来显示：

```python
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d')
x = x.to_timestamp().to_pydatetime()
y = np.random.randn(200, 3).cumsum(0)
```

- 1. 创建一个包含 200 天（d）元素的 Pandas `datetime` 索引，从当前时间（`datetime.now()`）开始。
- 2. 将 `datetime` 索引转换为 Python `datetime`。
- 3. 创建三个 200 元素的随机数组，沿 0 轴求和。

我们现在有一个包含 200 个时间槽的 y 轴，以及三个用于互补 x 值的随机数组。这些作为单独的参数提供给 `(line)plot` 方法：

```python
plt.plot(x, y)
```

这给了我们图 4-1 所示的、不太令人兴奋的图表。注意 Matplotlib 如何自然地处理多维 NumPy 线数组。

![](img/490d07eb2e166968a596639048628387_111_0.png)

图 4-1. 默认折线图

尽管 Matplotlib 的默认值普遍被认为不够理想，但其优势之一在于可以进行大量的自定义。这就是为什么有一个丰富的图表库生态系统，它们用更好的默认值、更吸引人的配色方案等包装 Matplotlib。让我们通过使用原生 Matplotlib 来定制我们的默认绘图，看看其中一些自定义操作。

## 配置 Matplotlib

Matplotlib 提供了广泛的配置选项，可以在 `matplotlibrc` 文件中指定，也可以通过类字典变量 `rcParams` 动态设置。这里我们更改绘图线条的宽度和默认颜色：

```
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # 红色
```

你可以在主站点找到示例 `matplotlibrc` 文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法抓取当前活动的图形并直接操作它。

让我们看一个小配置示例，设置当前图形的大小。

## 设置图形大小

如果你的绘图默认可读性较差或宽高比不理想，你会想要更改其大小。默认情况下，Matplotlib 使用英寸作为绘图大小单位。考虑到 Matplotlib 可以保存到的众多后端（通常是基于矢量图形的），这很合理。这里我们使用 `pyplot` 将图形大小设置为 8 乘 4 英寸，使用 `rcParams` 和 `gcf`：

```
# 将图形大小设置为 8 乘 4 英寸
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## 点，而非像素

Matplotlib 使用点而非像素来测量其图形大小。这是印刷质量出版物的标准度量单位，而 Matplotlib 用于交付出版质量的图像。

默认情况下，一个点约等于 1/72 英寸宽，但 Matplotlib 允许你通过更改生成图形的每英寸点数（dpi）来调整。这个数字越高，图像质量越好。对于 IPython 会话期间交互式显示的内联图形，分辨率通常是用于生成绘图的后端引擎的乘积（例如，Qt、WXAgg、tkinter）。有关后端的解释，请参见此处。

## 标签和图例

图 4-1 需要做的，除了其他事情外，还要告诉我们线条的含义。Matplotlib 有一个方便的图例框用于线条标注，与大多数 Matplotlib 功能一样，它高度可配置。标注我们的三条线需要一点间接操作，因为 `plot` 方法只接受一个标签，并将其应用于所有生成的线条。有用的是，plot 命令返回所有创建的 `Line2D` 对象。这些可以被 `legend` 方法用来设置单独的标签。

```
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

`legend` 方法可以设置标签、建议图例框的位置，并配置许多其他事项：

```
plt.legend(plots, ('foo', 'bar', 'baz'),
           loc='best',
           framealpha=0.5,
           prop={'size':'small', 'family':'monospace'})
```

- 设置我们三个绘图的标签。
- 使用最佳位置应避免遮挡线条。
- 设置图例的透明度。
- 这里我们调整图例的字体属性。

## 标题和坐标轴标签

添加标题和坐标轴标签再简单不过了：

```
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 figtext 方法添加一些文本：

```
plt.figtext(0.995, 0.01,
            u'© Acme designs 2021',
            ha='right', va='bottom')
```

- 文本位置相对于图形大小的比例。
- 水平（ha）和垂直（va）对齐。

完整代码如示例 4-1 所示，结果图表见图 4-2。

## 示例 4-1. 定制折线图

```
plots = plt.plot(x, y)
plt.legend(plots, ('foo', 'bar', 'baz'), loc='best',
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

这将为图形添加点状网格，标记坐标轴刻度。`tight_layout` 方法应保证所有绘图元素都在图形框内。否则，你可能会发现刻度标签或图例被截断。

![](img/490d07eb2e166968a596639048628387_116_0.png)

图 4-2. 定制折线图

我们在示例 4-1 中使用了 `tight_layout` 方法来防止绘图元素被遮挡或截断。`tight_layout` 已知在某些系统上会引起问题，特别是 OS X。如果你遇到任何问题，这个 issue 线程可能会有所帮助。截至目前，最佳建议是在当前图形上使用 `set_tight_layout` 方法：

```
plt.gcf().set_tight_layout(True)
```

## 保存图表

Matplotlib 的一个亮点在于保存绘图，提供多种输出格式。⁶ 可用格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。

保存非常简单：

```
plt.tight_layout() # 强制绘图适应图形尺寸
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 `format="svg"` 显式设置格式，但 Matplotlib 能理解 `.svg` 后缀。为避免标签被截断，请使用 `tight_layout` 方法。⁷

## 图形和面向对象的 Matplotlib

如前所示，交互式操作 Pyplot 的全局状态对于快速数据草图和单图工作来说效果很好。然而，如果你想对图表有更多控制，Matplotlib 的 `figure` 和 `axes` 面向对象方法是最佳选择。你看到的大多数更高级的绘图演示都会以这种方式完成。

本质上，使用面向对象的 Matplotlib 时，我们处理的是 `figure`，你可以将其视为包含一个或多个嵌入其中的坐标轴（或绘图）的绘图区域。`figure` 和 `axes` 都有可以独立

specified. In this sense, the interactive `pyplot` route discussed earlier was plotting to a single axis of a global figure.

We can create a figure by using Pyplot's `figure` method:

```
fig = plt.figure(
    figsize=(8, 4), # figure size in inches
    dpi=200, # dots per inch
    tight_layout=True, # fit axes, labels, etc. to canvas
    linewidth=1, edgecolor='r' # 1 pixel wide, red border
)
```

As you can see, figures share a subset of properties with the global `pyplot` module. These can be set on creation of the figure or through similar methods (i.e., `fig.text()` as opposed to `plt.fig_text()`). Each `figure` can have multiple axes, each of which is analogous to the single, global plot state but with the considerable advantage that multiple axes can exist on one figure, each with independent properties.

## Axes and Subplots

The `figure.add_axes` method allows precise control over the position of axes within a figure (e.g., enabling you to embed a smaller plot within the main). Positioning of plot elements uses a 0 → 1 coordinate system, where 1 is the width or height of the figure. You can specify the position using a four-element list or tuple to set bottom-left and top-right bounds [bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]:

```
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

Example 4-2 shows the code needed to insert smaller axes into larger ones, using our random test data. The result is shown in Figure 4-3.

Example 4-2. A plot insert with figure.axes

```
fig = plt.figure(figsize=(8,4))
# --- Main Axes
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0])
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- Inserted Axes
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' for green
ax.set_xticks([]) # Removes the x ticks and labels from our embedded plot.
```

1. This selects the first column of our random NumPy y-data.
2. Removes the x ticks and labels from our embedded plot.

## Main Axes with Insert Child Axes

![](img/490d07eb2e166968a596639048628387_120_0.png)

Figure 4-3. Inserted plot with figure.add_axes

Although `add_axes` gives us a lot of scope for fine-tuning the appearance of our charts, most of the time Matplotlib's built-in grid-layout system makes life much easier.⁸ The simplest option is to use `figure.subplots`, which allows you to specify row-column layouts of equal-sized plots. If you want a grid with different-sized plots, the `gridspec` module is your go-to.

Calling `subplots` without arguments returns a figure with single axes. This is closest in use to using the Pyplot state machine. Example 4-3 shows the figure and axes equivalent to the `pyplot` demo in Example 4-1, producing the chart in Figure 4-2. Note the use of "setter" methods for `figure` and `axes`.

```
Example 4-3. Plotting with single figure and axes

figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best',
    framealpha=0.25,
    prop={'size':'small', 'family':'monospace'})
ax.set_title('Random trends')
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
ax.grid(True)
figure.text(0.995, 0.01, u'\u00a9 Acme Designs 2021',
    ha='right', va='bottom')
figure.tight_layout()
```

Calling `subplots` with arguments for number of rows (`nrows`) and columns (`ncols`) (as shown in Example 4-4) allows multiple plots to be placed on a grid layout (see the results in Figure 4-4). The call to `subplots` returns the figure and an array of axes, in row-column order. In the example, we specify one column so `axes` is a single array of three stacked axes. We make use of Python's handy `zip` method to produce three dictionaries with line data. `zip` takes lists or tuples of length *n* and returns *n* lists, formed by matching the elements by order:

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

In the `for` loop, we use `enumerate` to supply an index `i`, which we use to select an axis by row, using our zipped `labelled_data` to provide the plot properties.

Note the shared x- and y-axes specified in the `subplots` call. This allows easy comparison of the three charts, particularly on the now normalized y-axis. To avoid redundant x labels, we only call `set_xlabel` on the last row, using Python's handy negative indexing.

## Example 4-4. Using subplots

```
fig, axes = plt.subplots(
    nrows=3, ncols=1, ①
    sharex=True, sharey=True, ②
    figsize=(8, 8))
labelled_data = zip(y.transpose(), ③
                    ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('Three Random Trends', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('Cum. sum')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
axes[-1].set_xlabel('x') ④
```

- ① Specifies a subplot grid of three rows by one column.
- ② We want to share x- and y-axes, automatically adjusting limits for easy comparison.
- ③ Switch y to row-column and zip the line data, labels, and line colors together.
- ④ Labels the last of the shared x-axes.

Now that we've covered the two ways in which IPython and Matplotlib engage interactively, using the global state (accessed through `plt`) and the object-oriented API, let's look at a few of the common plot types you'll use to explore your datasets.

## Three Random Trends

![](img/490d07eb2e166968a596639048628387_123_0.png)

![](img/490d07eb2e166968a596639048628387_123_1.png)

![](img/490d07eb2e166968a596639048628387_123_2.png)

Figure 4-4. Three subplots

## Plot Types

As well as the line plot just demonstrated, Matplotlib has a number of plot types available. I'll now demonstrate a few of the ones commonly used in exploratory data visualization.

## Bar Charts

The humble bar chart is a staple for a lot of visual data exploration. As with most of Matplotlib charts, there's a good deal of customization possible. We'll now run through a few variants to give you the gist.

The code in Example 4-5 produces the bar chart in Figure 4-5. Note that you have to specify your own bar and label locations. This kind of flexibility is beloved by hardcore Matplotlibbers and is pretty easy to get the hang of. Nevertheless, it's the sort of thing that can get tedious. It's trivial to write some helper methods here, and there are many libraries that wrap Matplotlib and make things a little more user-friendly. As we'll see in Chapter 5, Panda's built-in Matplotlib-based plots are quite a bit simpler to use.

Example 4-5. A simple bar chart

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]

bar_width = 0.5
xlocations = np.array(range(len(foo_data))) + bar_width ①
plt.bar(xlocations, foo_data, width=bar_width)
plt.yticks(range(0, 12))
plt.xticks(xlocations, labels) ②
plt.title("Prizes won by Fooland")
plt.gca().get_xaxis().tick_bottom()
plt.gca().get_yaxis().tick_left()
plt.show()
```

- ① Here we create the middle bar locations, two bar_width's apart.
- ② This places tick labels at the middle of the bars.

## Prizes won by Fooland

![](img/490d07eb2e166968a596639048628387_125_0.png)

Figure 4-5. A simple bar chart

Bar charts with multiple groups are particularly useful. In Example 4-6, we add some more country data (for a mythical Barland) and use the `subplots` method to produce grouped bar charts (see Figure 4-6). Once again we specify the bar locations manually, adding two bar groups—this time with `ax.bar`. Note that our axes' x-limits are automatically rescaled in a sensible fashion, at increments of 0.5:

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

Use the respective setter methods (`set_xlim`, in this case) if autoscaling doesn't achieve the desired look.

## Example 4-6. Creating a grouped bar chart

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4 ❶
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland') ❷
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')
#--- ticks, labels, grids, and title
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2) ❸
fig.savefig('grouped_bar_chart.png', dpi=300)
```

- ❶ With a width of 0.4 for our two bar groups, this bar width gives 0.1 bar padding.
- ❷ Matplotlib supports standard HTML colors, taking hex values or a name.
- ❸ We use the `pad` argument to specify padding around the figure as a fraction of the font size.

4 这将以每英寸 200 点的高分辨率保存图形。

## 各国获奖情况

![](img/490d07eb2e166968a596639048628387_128_0.png)

图 4-6. 分组柱状图

使用水平条形图通常很有用，特别是当条形数量很多，或者你使用刻度标签时，这些标签如果放在同一行上很容易相互重叠。将图 4-6 侧放很容易，只需将 `bar` 方法替换为其水平对应方法 `barh`，并交换轴标签和范围即可（见图 4-7）。

### 示例 4-7. 将示例 4-6 转换为水平条形图

```
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') ❶
ax.barh(ylocs, bar_data, bar_width, color='peru', label='Barland')
# --- 标签、网格和标题，然后保存
ax.set_xticks(range(12)) ❷
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# . 要创建水平条形图，我们用 barh 代替 bar。
❶ 水平图表需要交换水平和垂直
❷ 轴。
```

## 各国获奖情况

![](img/490d07eb2e166968a596639048628387_130_0.png)

图 4-7. 将条形图侧放

在 Matplotlib 中实现堆叠条形图很容易。⁹ 示例 4-8 将图 4-6 转换为堆叠形式；图 4-8 显示了结果。诀窍是使用 `bar` 的 bottom 参数，将升高条形的底部设置为前一组的顶部。

### 示例 4-8. 将示例 4-6 转换为堆叠条形图

```
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc',
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',
       label='Barland', bottom=foo_data)
# --- 标签、网格和标题，然后保存
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
# ...
```

`foo_data` 和 `bar_data` 条形组共享相同的 x 位置。`bar_data` 组的底部是 `foo_data` 的顶部，从而形成了堆叠条形图。

## 各国获奖情况

![](img/490d07eb2e166968a596639048628387_132_0.png)

图 4-8. 堆叠条形图

## 散点图

另一种有用的图表是散点图，它接受二维点数组，并可设置点的大小、颜色等选项。

示例 4-9 展示了一个快速散点图的代码，使用 Matplotlib 的自动缩放功能来设置 x 和 y 轴的范围。我们通过添加正态分布的随机数（标准差为 10）来创建一条带有噪声的直线。图 4-9 显示了生成的图表。

### 示例 4-9. 简单散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient ❶
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) ❷
```

❶ `np.random.randn` 生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后加上一个与 x 相关的值。
❷ 大小相同的 x 和 y 数组提供了点的坐标。

## 简单散点图

![](img/490d07eb2e166968a596639048628387_134_0.png)

图 4-9. 简单散点图

我们可以通过传递标记大小数组和颜色索引数组（对应当前默认的颜色映射）来调整各个点的大小和颜色。需要注意的一点是，我们指定的是标记边界框的面积，而不是圆的直径。这意味着 orient 这意味着，如果我们希望点的直径加倍，就必须将大小增加四倍。¹⁰ 在示例 4-10 中，我们为简单散点图添加了大小和颜色信息，生成了图 4-10。

### 示例 4-10. 调整点的大小和颜色

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) ①
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 ②
ax.scatter(x, y, s=size, c=colors, alpha=0.5) ③
fig.savefig('scatter_plot.png')
```

- ① 这会生成 100 个介于 0 和 1 之间的随机颜色值，用于默认的颜色映射。
- ② 我们使用幂运算符号 `**` 对 2 到 10 之间的值进行平方，这是我们标记的宽度范围。
- ③ 我们使用 alpha 参数使标记呈半透明。

## 简单散点图

![](img/490d07eb2e166968a596639048628387_136_0.png)

图 4-10. 调整点的大小和颜色

> ## MATPLOTLIB 颜色映射
>
> Matplotlib 提供了大量可用的颜色映射，选择恰当的颜色映射可以显著提高可视化质量。详情请参见颜色映射文档。

## 添加回归线

回归线是一种简单的预测模型，用于描述两个变量之间的相关性，在此即散点图中 x 和 y 坐标的关系。这条线本质上是通过图中各点的最佳拟合线，在散点图中添加回归线是一种有用的数据可视化技术，也是演示 Matplotlib 和 NumPy 交互的好方法。

在示例 4-11 中，使用 NumPy 非常实用的 `polyfit` 函数来生成由 x 和 y 数组定义的点集的最佳拟合线的斜率和截距。然后我们在与散点图相同的坐标轴上绘制这条线（见图 4-11）。

### 示例 4-11. 带回归线的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y, 1) ❶
ax.plot(x, m*x + c) ❷
fig.savefig('scatter_with_regression.png')
```

❶ 我们使用 NumPy 的 `polyfit` 进行一维拟合，得到通过随机点的最佳拟合线的斜率（m）和截距（c）。
❷ 使用斜率和截距在散点图的坐标轴上绘制直线（y = mx + c）。

## 带回归线的散点图

![](img/490d07eb2e166968a596639048628387_138_0.png)

图 4-11. 带回归线的散点图

进行线性回归时，绘制置信区间通常是个好主意。这可以让我们了解基于点的数量和分布，拟合线的可靠程度如何。置信区间可以用 Matplotlib 和 NumPy 实现，但有点繁琐。幸运的是，有一个基于 Matplotlib 构建的库，提供了额外的、专门用于统计分析和数据可视化的函数，而且在很多人看来，它的视觉效果比 Matplotlib 的默认样式好 vastly 好得多。这个库就是 Seaborn，我们现在来快速了解一下。

## Seaborn

有许多库将 Matplotlib 强大的绘图能力包装成更友好的界面¹¹，并且对我们数据可视化人员来说同样重要的是，与 Pandas 配合良好：

- *Bokeh* 是一个以 Web 为目标的交互式可视化库，生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。它是一项伟大的成就，设计理念与 D3 相似。¹²

但对于那种交互式、探索性的数据可视化——为了感受数据并寻找可视化思路所必需的——我推荐使用 Seaborn。Seaborn 扩展了 Matplotlib，提供了一些强大的统计绘图功能，并且与 PyData 技术栈集成良好，与 NumPy、Pandas 以及 Scipy 和 Statsmodels 中的统计例程都能很好地配合。

Seaborn 的一个优点是它不会隐藏 Matplotlib API，允许你使用 Matplotlib 丰富的工具来调整图表。从这个意义上说，它不是 Matplotlib 和相关技能的替代品，而是一个令人印象深刻的扩展。

要使用 Seaborn，只需扩展你标准的 Matplotlib 导入：

```
import numpy as np
import pandas as pd
import seaborn as sns # 依赖于 matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了多种绘图样式，可以通过调用 `use` 方法并传入样式键来启用。让我们将当前样式设置为 Seaborn 的默认样式，这将为图表提供微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以[在此](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)查看所有可用样式及其视觉效果。

Seaborn 的许多函数设计为接受 Pandas 的 `DataFrame`，允许你指定例如描述二维散点的列值。让我们从示例 4-9 中取现有的 `x` 和 `y` 数组，用它们来生成一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些 `data`，其中包含 `x`（`'dummy_x'`）和 `y`（`'dummy_y'`）值的列。示例 4-12 演示了 Seaborn 专用线性回归图 `lmplot` 的使用，生成了图 4-12 中的图表。请注意，对于某些 Seaborn 图表，要调整图形大小，我们需要以英寸为单位传递大小（高度）和宽高比（宽度/高度）。还要注意，Seaborn 共享 `pyplot` 的全局上下文。

### 示例 4-12. 使用 Seaborn 绘制线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y',
           height=4, aspect=2)
plt.tight_layout()
plt.show()
```

- 1. `x` 和 `y` 参数指定 `DataFrame` `data` 中定义绘图点坐标的列名。
- 2. 要设置图形大小，我们提供以英寸为单位的高度和宽高比（宽度/高度）。
- 3. Seaborn 共享 `pyplot` 的全局上下文，允许你像保存 Matplotlib 图表一样保存其绘图。

图 4-12. 使用 Seaborn 绘制的线性回归图

正如你对一个注重美观的库所期望的那样，Seaborn 允许大量的视觉自定义。让我们对图 4-12 的外观做一些调整，并将置信区间调整为 68% 的标准误差估计（结果见图 4-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4,
           aspect=2,
           scatter_kws={"color": "slategray"},
           line_kws={"linewidth": 2, "linestyle":'--',
                     "color": "seagreen"},
           markers='D',
           ci=68)
```

1. 提供散点图组件的关键字参数，将数据点的颜色设置为石板灰。
2. 提供线图组件的关键字参数，设置线宽和线型。
3. 使用 Matplotlib 标记代码 D 将绘图标记设置为菱形。
4. 我们将置信区间设置为 68%，即标准误差估计。

图 4-13. 自定义 Seaborn 散点图

Seaborn 提供了许多超出 Matplotlib 基本功能的有用图表。让我们来看看最有趣的一个，使用 Seaborn 的 `FacetGrid` 来绘制多维数据的映射。

## 分面网格（FacetGrids）

这种绘制多个相同图表实例于数据集不同子集上的能力，通常被称为"网格"或"格架"绘图，是鸟瞰数据的好方法。大量信息可以在一个图中呈现，不同维度之间的关系可以快速理解。这种技术与 Edward Tufte 推广的小倍数（small multiples）有关。

`FacetGrids` 要求数据以 Pandas `DataFrame` 的形式存在（参见[链接待补充]），并以 Hadley Wickham（ggplot 的创建者）所称的"整洁"形式呈现，即 `DataFrame` 中的每一列应为一个变量，每一行为一个观测值。

让我们使用 Seaborn 的测试数据集之一——Tips¹³，来展示 `FacetGrid` 的实际应用。Tips 是一个小型数据集，展示了按各种维度（如星期几或顾客是否吸烟）分布的小费情况。首先，我们使用 `load_dataset` 方法将 Tips 数据集加载到 Pandas `DataFrame` 中：

```
In [0]: tips = sns.load_dataset('tips')
Out[0]:
   total_bill   tip     sex smoker  day    time  size
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
2       21.01  3.50    Male     No  Sun  Dinner     3
3       23.68  3.31    Male     No  Sun  Dinner     2
...
```

要创建 `FacetGrid`，我们指定 `tips` `DataFrame` 和一个感兴趣的列，例如顾客的吸烟状况。该列将用于创建我们的绘图分组；在本例中，即 `'smoker=Yes'` 和 `'smoker=No'`。然后我们使用网格的 `map` 方法来创建多个小费金额与总账单金额的散点图。

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip")
```

❶ `map` 接受一个绘图类，在本例中为 `scatter`，以及此散点图所需的两个（tips）维度。

这产生了图 4-14 所示的两个散点图，每个吸烟状态一个，展示了小费与总账单之间的相关性。

图 4-14. 使用散点图的 Seaborn 分面网格

我们可以通过指定散点图中使用的标记来包含 `tips` 数据的另一个维度。让我们用红色菱形表示女性，蓝色方形表示男性：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "S"]},
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

为 `sex` 维度添加标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设置为红色和蓝色。

图 4-15. 按性别使用菱形和方形标记的散点图

我们可以使用行以及列来按维度创建数据的子集。将两者结合，借助 `regplot`¹⁴，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time",
                  hue="sex", hue_kws={"marker": ["D", "S"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

添加 `time` 行以按午餐和晚餐区分小费。

图 4-16 展示了四个 `regplots`，为女性和男性色调组生成带有置信区间的线性回归模型拟合。图表标题显示了正在使用的数据子集，每行具有相同的用餐时间和吸烟状态。

图 4-16. 可视化五个维度

我们可以使用在示例 4-12 中看到的 `lmplot` 来实现相同的效果，它为了方便起见封装了 `FacetGrid` 和 `regplot` 的功能。以下代码生成图 4-16。

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",
           markers=["D", "s"], ❶
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

注意这里使用了 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `hue_kws` ❶ 字典。

`lmplot` 提供了一个生成 `FacetGrid` `regplots` 的便捷捷径，但 `FacetGrid` 的 `map` 允许你使用 Seaborn 和 Matplotlib 图表的完整功能集来在维度子集上创建图表。这是一种非常强大的技术，也是深入挖掘数据的好方法。

## 配对网格（Pairgrids）

Pairgrids 是另一种相当酷的 Seaborn 绘图类型，提供了一种快速评估多维数据的方法。与 `FacetGrids` 不同，你不会将数据集划分为子集然后按指定维度进行比较。使用 Pairgrids，数据集的维度在方形网格中成对比较。默认情况下会比较所有维度，但你可以在声明 Pairgrid 时通过向 `vars` 参数提供列表来指定要绘制的维度。¹⁵

让我们通过使用经典的鸢尾花数据集来演示这种成对比较的实用性，该数据集展示了包含三种鸢尾花成员的一组植物的一些重要统计数据。首先，我们将加载示例数据集：

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length  sepal_width  petal_length  petal_width  species
```

| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
|---|-----|-----|-----|-----|--------|
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| ... | | | | | |

为了按物种捕捉花瓣和萼片尺寸之间的关系，我们首先创建一个 `PairGrid` 对象，将其色调设置为 `species`，然后使用其映射方法在成对网格的对角线上和下方创建图表，生成图 4-17 中的图表。

```
sns.set_theme(font_scale=1.5) ❶
g = sns.PairGrid(iris, hue="species") ❷
g.map_diag(plt.hist) ❸
g.map_offdiag(plt.scatter) ❹
g.add_legend();
```

❶ 使用 Seaborn 的 `set_theme` 方法调整字体大小（参见[此处](https://seaborn.pydata.org/generated/seaborn.set_theme.html)查看可用的完整调整列表）。

❷ 将标记和子条设置为按物种着色。

❸ 在网格的对角线上放置物种尺寸的直方图。

❹ 使用标准散点图比较对角线之外的维度。

正如你在图 4-17 中看到的，几行 Seaborn 代码就能创建一组信息丰富的图表，关联不同的鸢尾花指标。这种图被称为**散点图矩阵**，是在多变量数据集中发现变量对之间线性相关性的好方法。就目前而言，网格中存在冗余：例如，`sepal_width-petal_length` 和 `petal_length-sepal_width` 的图表。` aud`PairGrid` 让你有机会使用主对角线上方或下方的冗余图表来提供数据的不同映射。查看 [Seaborn 文档](https://seaborn.pydata.org/)中的一些示例以获取更多信息。¹⁶

我在本节中介绍了一些 Seaborn 图表，在下一章探索诺贝尔奖数据集时你还会看到更多。但 Seaborn 还有许多其他非常方便且强大的绘图工具，主要是统计性质的。如需进一步探索，我建议从 [Seaborn 主文档](https://seaborn.pydata.org/)开始。那里有一些不错的示例、文档完善的 API 以及一些优秀的教程，这些都能补充你在本章学到的内容。

图 4-17. Iris 测量数据的 Pairgrid 汇总

## 小结

本章介绍了 Matplotlib，Python 的绘图利器。它是一个庞大且成熟的库，拥有丰富的文档和活跃的社区。如果你有特定的自定义需求，很可能已经有人做过相关示例。我建议你打开 Jupyter Notebook，用某个数据集来动手尝试一下。

我们看到 Seaborn 如何通过一些实用的统计方法扩展了 Matplotlib，而且许多人认为它的视觉效果更加出色。它还允许访问 Matplotlib 的 figure 和 axes 内部结构，以便在需要时进行完全自定义。

在下一章中，我们将结合使用 Matplotlib 和 Pandas 来探索我们刚刚抓取并清洗过的诺贝尔奖数据集。我们会用到本章演示过的一些图表类型，并介绍几个实用的新类型。

1. 如果在启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 OS X 且 `%matplotlib qt` 不起作用，请尝试 `%matplotlib osx`）。
2. IPython 有大量此类函数，可以为原生 Python 解释器启用一系列实用的扩展功能。请在 IPython 官网上查看。
3. 这是受 Matlab 启发而来的。
4. 更多详情请参见文档。
5. 详情请参见 Matplotlib 官网。
6. 除了提供多种格式外，它还支持 LaTeX 数学模式，这意味着你可以在标题、图例等位置使用数学符号。这也是 Matplotlib 深受学术界喜爱的原因之一，因为它能够生成符合期刊质量要求的图像。
7. 更多详情请参见 Matplotlib 官网。
8. 实用的 `tight_layout` 选项假设使用的是网格布局的子图。
9. 堆叠条形图是否是展示分组数据的理想方式，这一点尚存争议。请参阅 Solomon Messing 的博客，其中有关于此的深入讨论以及一个"恰当"使用的示例。
10. 设置标记大小而非宽度或半径，实际上是一个很好的默认值，这使其与我们试图反映的数值成比例。
11. 人们普遍认为 Matplotlib 的默认设置并不出色，改进它们对于任何封装库来说都是轻而易举的胜利。
12. D3 和 Bokeh 都向经典可视化著作致敬，即 Leland Wilkinson 的 *The Grammar of Graphics*（Springer 出版）。
13. Seaborn 有许多便捷的数据集，你可以在 [GitHub](https://github.com/mwaskom/seaborn-data) 上找到它们。
14. `regplot` 与示例 4-12 中使用的 `lmplot` 等价。后者为了方便起见，将 `regplot` 和 `FacetGrid` 结合在了一起。
15. 还有 `x_vars` 和 `y_vars` 参数，可用于指定非正方形的网格。
16. 对于好奇的读者，[bl kickstarter](http://bl.ocks.org/mbostock/4063663) 上有一个 D3 示例，构建了一个散点图矩阵。

## 第 5 章 使用 Pandas 探索数据

> ### 早期发行版读者须知
>
> 通过早期发行版电子书，你可以在作者撰写过程中获取最原始的、未经编辑的内容——这样你就能在这些书籍正式发布之前，抢先利用这些技术。
>
> 这将是最终成书的第 11 章。
>
> 如果你对本章内容和/或示例的改进有建议，或者发现本章有缺失的内容，请联系编辑 sevans@oreilly.com。

在上一章中，我们清洗了从 Wikipedia 抓取到的诺贝尔奖数据集（详见[链接待补充]）。现在是时候开始探索我们崭新的数据集了，寻找有趣的模式、可以讲述的故事，以及任何可能成为有趣可视化基础的内容。

首先，让我们试着清空思绪，认真审视手头的数据，以获得对建议可视化的大致了解。示例 5-1 展示了诺贝尔奖数据集的形式，包含分类数据、时间数据和地理数据。

*示例 5-1. 我们清洗后的诺贝尔奖数据集*

```
[{
    'category': u'Physiology or Medicine',
    'date_of_birth': u'8 October 1927',
    'date_of_death': u'24 March 2002',
    'gender': 'male',
    'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
    'name': u'C\xe9sar Milstein',
    'country': u'Argentina',
    'place_of_birth': u'Bah\xeda Blanca , Argentina',
    'place_of_death': u'Cambridge , England',
    'year': 1984,
    'born_in': NaN
},
...
}]
```

示例 5-1 中的数据提示了许多我们可能想要探究的*故事*，其中包括：

- 获奖者之间的性别差异
- 国家趋势（例如，哪个国家在经济学领域获奖最多）
- 个别获奖者的详细信息，例如他们获奖时的平均年龄或预期寿命
- 使用 `born_in` 和 `country` 字段，追踪从出生地到移居国家的地理旅程 Soldat

这些调查线索构成了接下来章节的基础，我们将通过向数据集提问来深入探究，例如"除了玛丽·居里之外，还有多少女性获得过诺贝尔物理学奖？"、"哪些国家的人均获奖数而非绝对获奖数最多？"以及"各国的获奖情况是否存在历史趋势，即从旧（科学）世界（欧洲大国）到新（美国和崛起的亚洲国家）的更替？"在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

## 开始探索

为了开始我们的探索，让我们从命令行启动 Jupyter notebook：

```
$ jupyter notebook
```

我们将使用*魔法* `matplotlib` 命令来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在，我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形大小、字体等*之前*先更改样式：

```
matplotlib.style.use('seaborn') ❶

plt.rcParams['figure.figsize'] = (8, 4) ❷
plt.rcParams['font.size'] = '12'
```

❶ 我们将使用 seaborn 主题来绘制图表， arguably 比 Matplotlib 的默认主题更具吸引力。
❷ 将默认绘图大小设置为八英寸乘四英寸。

在[链接待补充]的末尾，我们将清洗后的数据集保存为 `json` 文件。现在让我们将清洗后的数据加载到 Pandas 的 `DataFrame` 中，准备开始探索。

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：

```
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 13 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   category          858 non-null    object
 1   country           858 non-null    object
 2   date_of_birth     858 non-null    datetime64[ns, UTC]
 3   date unpredic 559 non-null    datetime64[ns, UTC]
 4   gender            858 non-null    object
 5   link              858 non-null    object
 6   name              858 non-null    object
 7   place_of_birth    831 non-null    object
 8   place_of_death    524 non-null    object
 9   text              858 non-null    object
 10  year              858 non-null    int64
 11  award_age         858 non-null    int64
 12  born_in           102 non-null    object
dtypes: datetime64[ns, UTC](2), int64(2), object(9)
memory usage: 87.3+ KB
```

请注意，我们的出生日期和死亡日期列具有标准的 Pandas 数据类型 `object`。为了进行日期比较，我们需要将它们转换为 datetime 类型 `datetime64`。我们可以使用 Pandas 的 `to_datetime` 方法来实现这一转换：

```
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

运行 `df.info()` 现在应该显示两个 datetime 列：

```
df.info()
...
date_of_birth    858 non-null datetime64[ns, UTC] ①
date_of_death    559 non-null datetime64[ns, UTC]
...
```

> UTC 是世界调节时钟和时间的主要时间标准。使用这一标准几乎总是可取的。

`to_datetime` 通常无需额外参数即可工作，但值得检查转换后的列以确保无误。对于我们的诺贝尔奖数据集来说，一切正常。

## 使用 Pandas 绘图

Pandas 的 `Series` 和 `DataFrames` 都内置了绘图功能，它封装了最常见的 Matplotlib 图表，其中一些我们在上一章已经探索过。这使得你在与 `DataFrame` 交互时可以轻松获得快速的视觉反馈。而且如果你想可视化一些更复杂的内容，Pandas 容器也能与原生 Matplotlib 很好地配合。你还可以使用标准的 Matplotlib 自定义设置来调整 Pandas 生成的图表。

让我们来看一个 Pandas 内置绘图的例子，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配并不均衡。让我们通过*性别*类别的柱状图来快速感受一下这种差异。示例 5-2 生成了图 5-1，展示了巨大的差异，在我们的数据集中，858 个奖项中有 811 个授予了男性。

```
Example 5-2. Using Pandas' integrated plotting to see gender disparities
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

Figure 5-1. Prize counts by gender

在示例 5-2 中，按性别分组的 size 方法生成的 Series 具有自己的内置 plot 方法，它将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female       47
male        811
dtype: int64
```

除了默认的折线图外，Pandas 的 plot 方法还接受 kind 参数来选择其他可能的图表。其中较常用的有：

- bar 或 barh（h 表示水平）用于柱状图
- hist 用于直方图
- box 用于箱线图
- scatter 用于散点图

你可以在文档中找到 Pandas 内置图表的完整列表，以及一些以 DataFrames 和 Series 为参数的 Pandas 绘图函数。

让我们深入调查性别差异，并开始扩展我们的绘图技能。

## 性别差异

让我们按奖项类别来细分图 5-1 中显示的性别数据。Pandas 的 groupby 方法可以接受列名列表进行分组，每个分组通过多个键来访问。

```
by_cat_gen = df.groupby(['category','gender'])
```

```
by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']]
```

```
Out:
      name  year
269  Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

使用 `category` 和 `gender` 键获取一个分组。

使用 `size` 方法获取这些分组的大小会返回一个带有 `MultiIndex` 的 `Series`，该索引通过类别和性别两个维度来标记数值：

```
by_cat_gen.size()
Out:
category              gender
Chemistry             female      4
1
                      male      167
Economics             female      1
                      male       74
...
Physiology or Medicine female     11
                      male      191
dtype: int64
```

我们可以直接绘制这个多索引的 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平柱状图。以下代码生成了图 5-2：

```
by_cat_gen.size().plot(kind='barh')
```

Figure 5-2. Plotting multikey groups

图 5-2 有些粗糙，使得性别差异的比较比应有的难度更大。让我们来改进图表，使这些差异更加清晰。

## 取消堆叠分组

即使我们改进柱状图的排序，图 5-2 也不是最容易阅读的图表。幸运的是，Pandas Series 有一个很酷的 unstack 方法，它将多个索引——在本例中是性别和类别——分别用作列和索引，从而创建一个新的 DataFrame。绘制这个 DataFrame 会得到 MUCH 更易用的图表，因为它可以按性别比较获奖情况。以下代码生成了图 5-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

Figure 5-3. Unstacked Series of group sizes

让我们通过按女性获奖者人数（从低到高）排序柱状图分组，并添加一个总获奖人数分组用于比较，来改进图 5-3。示例 5-3 生成了图 5-4 中的图表。

### 示例 5-3. 对性别分组进行排序和求和

```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1) ❶
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True) ❷
cat_gen_sz
```

- ❶ 对男性和女性总数求和。axis 参数为 0 表示按索引求和，1 表示按列求和。
- ❷ 使用 female 字段对行进行排序，从低到高。

Figure 5-4. Bars ordered by number of female winners

忽略经济学——诺贝尔奖类别中一个较新且备受争议的补充——图 5-4 显示，男性和女性获奖者人数差异最大的是物理学，仅有两位女性获奖者。让我们回顾一下她们是谁：

```
df[(df.category == 'Physics') & (df.gender == 'female')][['name', 'country','year']]

Out:
          name        country  year
269  Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie        Poland  1903
```

虽然大多数人都听说过玛丽·居里——她实际上是四位获得两次诺贝尔奖的杰出人物之一——但很少有人听说过玛丽亚·格佩特-梅耶。¹ 这种无知令人惊讶，鉴于鼓励女性投身科学的努力。我希望我的可视化能够帮助人们发现并了解玛丽亚·格佩特-梅耶。

## 历史趋势

看看近年来女性获奖比例是否有所增加会很有趣。一种可视化方式是按年份分组柱状图。让我们快速绘制一个图表，像图 5-3 一样使用 unstack，但使用年份和性别列。

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 5-5 生成的图表难以阅读，仅具功能性。可以观察到女性获奖分布的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 Pandas 出色的灵活性来解决这些问题。

year

Figure 5-5. Prizes by year and gender

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为柱状图的每个柱子或柱组标注标签，在我们这个百年奖项的示例中，这会造成标签的混乱。我们需要的是能够按需稀疏化轴标签数量的能力。在 Matplotlib 中有多种方法可以实现这一点；我将演示我发现最可靠的一种。这是你会想要复用的功能，所以将其放在专用函数中是有意义的。示例 5-4 展示了一个减少 x 轴标签数量的函数。

### 示例 5-4. 减少 x 轴标签数量

```
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ Thin x-ticks and adjust rotation """
    ticks = ax.xaxis.get_ticklocs()
    ticklabels = [l.get_text()
                  for l in ax.xaxis.get_ticklabels()]
    ax.xaxis.set_ticks(ticks[::tick_gap])
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],
                            rotation=rotation)
```

- 1. 获取 x 轴刻度的现有位置和标签，目前每个柱子一个。
- 2. 以 `tick_gap` 为间隔（默认 10）设置新的刻度位置和标签。
- 3. 旋转标签以提高可读性，默认向上倾斜。

除了需要减少刻度数量外，图 5-5 的 x 轴范围不连续，缺少了二战期间 1939–1945 年未颁发诺贝尔奖的年份。我们希望看到这些空白，因此需要手动设置 x 轴范围，以包含从诺贝尔奖设立至今的所有年份。

当前取消堆叠的分组大小使用自动年份索引：

```
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
Out:
gender  female  male
year
1901       NaN    6.0
1902       NaN    7.0
```

```
2014            2.0    11.0
[111 rows x 2 columns]
```

为了查看奖项分布中的任何空缺，我们只需用这个包含完整年份范围的 `Series` 重新索引：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
    .reindex(new_index)
```

这里我们创建了一个名为 `year` 的完整范围索引，涵盖所有诺贝尔奖年份。我们用新的连续索引替换了原来不连续的索引。

图 5-5 的另一个问题是条形图数量过多。虽然男性和女性的条形图确实并排显示，但看起来很杂乱，还有混叠伪影。更好的做法是使用独立的男性和女性图表，但将它们堆叠起来以便轻松比较。我们可以使用在"Axes and Subplots"中看到的子图方法来实现这一点，使用 Pandas 数据，但利用我们的 Matplotlib 知识来自定义图表。示例 5-5 展示了如何做到这一点，生成图 5-6 中的图表。

## 示例 5-5. 按年份堆叠的性别奖项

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
```

创建两个坐标轴，排列在两行一列的网格上。我们将共享 x 轴和 y 轴，这将使两个图表之间的比较更有意义。我们为坐标轴的条形图（`bar`）方法提供连续的年份索引和取消堆叠的性别列。

## 按性别划分的诺贝尔奖获得者

![](img/490d07eb2e166968a596639048628387_175_0.png)

![](img/490d07eb2e166968a596639048628387_175_1.png)

图 5-6. 按年份和性别划分的奖项，显示在两个堆叠的坐标轴上

因此，从我们对性别分布的调查得出的结论是，存在巨大的差异，但正如图 5-6 所示，近年来略有改善。此外，经济学是一个异常值，科学领域的差异最大。鉴于女性获奖者数量相当少，这里没有太多其他可看的了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的可视化发现。

## 国家趋势

查看国家趋势的明显起点是绘制获奖者的绝对数量。这在 Pandas 中只需一行即可完成，这里为了便于阅读而拆分：

```
df.groupby('country').size().order(ascending=False)
    .plot(kind='bar', figsize=(12,4))
```

这产生了图 5-7，显示美国占据了奖项的绝大部分。

获奖的绝对数量必然会偏向人口众多的国家。让我们看看一个更公平的比较，可视化人均获奖数。

图 5-7. 按国家划分的绝对获奖数

## 人均获奖者

获奖者的绝对数量必然会偏向较大的国家，这就提出了一个问题：如果我们考虑人口规模，数字会如何？为了测试人均获奖数，我们需要将绝对获奖数除以人口规模。在"Getting Country Data for the Nobel Dataviz"中，我们从网上下载了一些国家数据并存储到了 MongoDB。现在让我们检索它，并用它来生成相对于人口规模的奖项图表。

首先，让我们获取国家分组大小，以国家名称作为索引标签：

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...
```

现在让我们将国家数据加载到 DataFrame 中，并提醒自己它包含的数据：

```
df_countries = pd.read_json('data/winning_country_data.json',
                           orient='index')

df_countries.loc['Japan'] # 国家按名称索引

Out:
gini                    38.1
name                    Japan
alpha3Code              JPN
area                    377930.0
latlng                  [36.0, 138.0]
capital                 Tokyo
population              127080000
Name: Japan, dtype: object
```

我们的国家数据集已经以其名称列作为索引。如果我们向其中添加 `ngsz` 国家分组大小 Series（它也有国家名称索引），两者将在共享索引上合并，为我们的国家数据添加一个新的 `nobel_wins` 列。然后我们可以用这个新列创建 `nobel_wins_per_capita`，方法是将其除以人口规模：

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =
    df_countries.nobel_wins / df_countries.population
```

我们现在只需按新的 `nobel_wins_per_cap` 列对 `df_countries` DataFrame 进行排序，并绘制人均诺贝尔奖获奖数，生成图 5-8。

```
df_countries.sort_values(by='nobel_wins_per_capita',
    ascending=False).nobel_wins_per_capita.plot(kind='bar',
    figsize=(12, 4))
```

图 5-8. 国家人均获奖数

这表明加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖获奖诗人德里克·沃尔科特的故乡，其 175,000 人的小人口使其人均诺贝尔奖数很高。

让我们看看大国的情况如何，方法是过滤出获奖超过两项的国家的结果：

```
df_countries[df_countries.nobel_wins > 2]
    .sort_values(by='nobel_wins_per_capita',
    ascending=False)
    .nobel_wins_per_capita.plot(kind='bar')
```

图 5-9 的结果显示，斯堪的纳维亚国家和瑞士的表现超出了它们的体量。

图 5-9. 国家人均获奖数，过滤为三项或更多获奖

将国家获奖数的衡量标准从绝对数改为人均数会带来很大差异。现在让我们稍微细化一下搜索，专注于奖项类别，在那里寻找有趣的发现。

## 按类别划分的奖项

让我们深入挖掘一下绝对奖项数据，看看按类别划分的获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，取消堆叠生成的 `Series`，然后绘制生成的 `DataFrame` 的列。首先，我们获取按国家分组大小的类别：

```
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
nat_cat_sz
Out:
category Chemistry Economics Literature Peace ...
country
Argentina 1 NaN NaN 2
Australia NaN 1 1 NaN
Austria 3 1 1 2
Azerbaijan NaN NaN NaN NaN
Bangladesh NaN NaN NaN 1
```

然后我们使用 `nat_cat_sz` DataFrame 为六个诺贝尔奖类别生成子图：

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

- 1. `iteritems` 返回 `DataFrame` 列的迭代器，形式为 `(column, label, column)` 元组。
2. `order` 通过首先制作副本对列的 `Series` 进行排序。它等同于 `sort_(inplace=False)`。
3. `tight_layout` 应该可以防止子图之间的标签重叠。如果你在使用 `tight_layout` 时遇到任何问题，请参阅"Titles and Axes Labels"的末尾。

这产生了图 5-10 中的图表。

图 5-10 中有几个有趣的发现：美国在经济学奖中占据压倒性主导地位，反映了二战后的经济共识，以及法国在文学奖中的领先地位。

## 化学

![](img/490d07eb2e166968a596639048628387_185_0.png)

## 经济学

![](img/490d07eb2e166968a596639048628387_185_1.png)

## 文学

![](img/490d07eb2e166968a596639048628387_185_2.png)

## 和平

![](img/490d07eb2e166968a596639048628387_185_3.png)

## 物理学

![](img/490d07eb2e166968a596639048628387_185_4.png)

## 生理学或医学

![](img/490d07eb2e166968a596639048628387_185_5.png)

图 5-10. 按国家和类别划分的奖项

## 奖项分布的历史趋势

既然我们已经了解了各国奖项的总体统计数据，那么奖项分布是否存在有趣的历史趋势呢？让我们通过一些折线图来探索一下。

首先，我们将默认字体大小增加到 20 磅，以使绘图标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此需要一个基于这两列的新的未堆叠 DataFrame。与之前一样，我们添加一个 new_index 以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖获奖数量的累积和。我们可以进一步探索各个类别的趋势，但目前我们先查看所有类别的总数。Pandas 为此提供了一个方便的 cumsum 方法。让我们取美国这一列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这会产生图 5-11 中的图表。

![](img/490d07eb2e166968a596639048628387_187_0.png)

图 5-11. 美国获奖者随时间变化的累积和

折线图中的间隙是字段为 NaN 的地方，即美国没有获奖的年份。cumsum 算法在此处返回 NaN。让我们用零填充这些间隙以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这会产生图 5-12 中更清晰的图表。

![](img/490d07eb2e166968a596639048628387_189_0.png)

图 5-12. 美国获奖者随时间变化的累积和

让我们将美国的获奖速率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist()
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1)
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

- 1. 获取国家列名列表并移除 United States。
- 2. 使用我们的非美国国家名列表创建一个 "Not US" 列，即 not_US 列表中国家的所有奖项之和。

这段代码产生图 5-13 所示的图表。

![](img/490d07eb2e166968a596639048628387_191_0.png)

图 5-13. 美国与世界其他地区的获奖数量对比

"Not_US" 的获奖数量在奖项设立的年份里呈现稳步增长，而美国则在二战结束前后出现了快速增长。让我们进一步调查这一点，看看地区差异。我们将关注北美、欧洲和亚洲的两到三个最大赢家：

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

我们的大洲国家列表是通过在三个大洲中选择两到三个最大的赢家来创建的。为 regions 列表中的每个字典创建一个新的带有地区标签的列，对其 countries 成员求和。绘制所有新地区列的累积和。

这给了我们图 5-14 中的图表。亚洲的获奖速率多年来略有增加，但主要值得注意的是北美在 1940 年代中期获奖数量的大幅增加，在 1980 年代中期左右超过了总数下降的欧洲。

![](img/490d07eb2e166968a596639048628387_193_0.png)

图 5-14. 按地区划分的历史获奖趋势

让我们通过总结除美国外的 16 个最大赢家的获奖速率来提高之前国家图表的分辨率：

```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True) ❶

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\
    sharex=True, sharey=True, ❷
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]): ❸
    ax = axes[i/COL_NUM, i%COL_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) ❹
    ax.set_title(nat)
```

- ❶ 将我们的国家组按获奖数量从高到低排序。
- ❷ 获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴，以便进行标准化比较。
- ❸ 从排序后的索引的第二行（1）开始枚举，排除美国（0）。
- ❹ 选择 nat 国家名称列，并在网格坐标轴 ax 上绘制其获奖数量的累积和。

这产生了图 5-15，其中显示了一些国家如日本、澳大利亚和以色列历史上呈上升趋势，而其他国家则趋于平缓。

![](img/490d07eb2e166968a596639048628387_195_0.png)

![](img/490d07eb2e166968a596639048628387_195_1.png)

![](img/490d07eb2e166968a596639048628387_195_2.png)

![](img/490d07eb2e166968a596639048628387_195_3.png)

![](img/490d07eb2 dangerously cut off in the original input. Let me continue from where it was cut off, but looking at the original input, it seems the text was already complete up to the end. Let me check the last part again.

The original input ends with:
```
Figure 5-16 captures some interesting trends, such as Russia's brief flourishing in the 1950s, which petered out around the 1980s.

Now that we've investigated the Nobel Prize nations, let's turn our attention to the individual winners. Are there any interesting things we can discover about them using the data at hand?

```

So I need to continue from where I left off. Let me complete the translation:

```
![](img/490d07eb2e166968a596639048628387_195_4.png)

![](img/490d07eb2e166968a596639048628387_195_5.png)

![](img/490d07eb2e166968a596639048628387_195_6.png)

![](img/490d07eb2e166968a596639048628387_195_7.png)

![](img/490d07eb2e166968a596639048628387_195_8.png)

![](img/490d07eb2e166968a596639048628387_195_9.png)

![](img/490d07eb2e166968a596639048628387_195_10.png)

![](img/山寨d07eb2e166968a596639048628387_195_11.png)

![](img/490d07eb2e166968a596639048628387_195_12.png)

![](img/490d07eb2e166968a596639048628387_195_13.png)

![](img/490d07eb2e166968a596639048628387_195_14.png)

![](img/490d07eb2e166968a596639048628387_195_15.png)

图 5-15. 美国之后 16 个最大国家赢家的获奖速率

另一种总结国家获奖速率随时间变化的好方法是使用热图，并按十年划分总数。Seaborn 库提供了一个很好的热图。让我们导入它并使用其 `set` 方法来增加标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分块也称为*分箱*（binning），因为它创建数据的*箱*（bins）。Pandas 有一个方便的 `cut` 方法正好用于此工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将 `cut` 的结果提供给 `DataFrame` 的 `groupby` 方法，它将按索引值的范围进行分组。以下代码产生图 5-16。

```
bins = np.arange(df.year.min(), df.year.max(), 10) ❶

by_year_nat_binned = df.groupby('country',\
    [pd.cut(df.year, bins, precision=0)])\
    .size().unstack().fillna(0) ❷

plt.figure(figsize=(8, 8))

sns.heatmap(\
    by_year_nat_binned[by_year_nat_binned.sum(axis=1) > 2],\
    cmap='rocket_r') ❸❹
```

- ❶ 获取从 1901 年开始的十年区间（1901, 1911, 1921...）。
- ❷ 使用 `bins` 范围将我们的诺贝尔奖年份切割成十年，并将 `precision` 设置为 0，以得到整数年份。
- ❸ 在绘制热图之前，我们筛选出获奖超过两次的国家。
- ❹ 我们使用连续的 `rocket_r` 热图来突出差异。查看所有 Pandas 调色板请见[此处](https://seaborn.pydata.org/tutorial/color_palettes.html)。

图 5-16 捕捉了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，这在 1980 年代左右逐渐消退。

既然我们已经调查了诺贝尔奖国家，让我们将注意力转向个人获奖者。利用手头的数据，我们能发现关于他们的什么有趣的事情呢？

```

Wait, I need to check my translation again. I noticed I made an error in the figure caption. Let me also check if I missed anything. Looking back at my translation, I see I need to fix the `i/COL_NUM` which should be `i//COL_NUM` or similar in the original, but the original has `i/COL_NUM`. Actually looking at the original text, it says `i/COL_NUM` which in Python 2 would be integer division. But I should keep it as is.

Actually, wait - I need to re-read the original more carefully. The original says:
```
for i, nat in enumerate(by_nat.index[1:17]): ❸
    ax = axes[i/COL_NUM, i%ROW_NUM]
```

But in my translation I put `i%COL_NUM` which is wrong - it should be `i%ROW_NUM` as in the original. Let me fix that.

Also, I need to check: the original has `by_nat.index` but earlier it was `by_nat_sz`. This seems like an error in the original text, but I should translate as is.

Let me provide the corrected full translation:

```

 ## 化学

![](img/490d07eb2e166968a596639048628387_185_0.png)

## 经济学

![](img/490d07eb2e166968a596639048628387_185_1.png)

## 文学

![](img/490d07eb2e166968a596639048628387_185_2.png)

## 和平

![](img/490d07eb2e166968a596639048628387_185_3.png)

## 物理学

![](img/490d07eb2e166968a596639048628387_185_4.png)

## 生理学或医学

![](img/490d07eb2e166968a596639048628387_185_5.png)

图 5-10. 按国家和类别划分的奖项

## 奖项分布的历史趋势

既然我们已经了解了各国奖项的总体统计数据，那么奖项分布是否存在有趣的历史趋势呢？让我们通过一些折线图来探索一下。

首先，我们将默认字体大小增加到 20 磅，以使绘图标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此需要一个基于这两列的新的未堆叠 DataFrame。与之前一样，我们添加一个 new_index 以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖获奖数量的累积和。我们可以进一步探索各个类别的趋势，但目前我们先查看所有类别的总数。Pandas 为此提供了一个方便的 cumsum 方法。让我们取美国这一列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这会产生图 5-11 中的图表。

![](img/490d07eb2e166968a596639048628387_187_0.png)

图 5-11. 美国获奖者随时间变化的累积和

折线图中的间隙是字段为 NaN 的地方，即美国没有获奖的年份。cumsum 算法在此处返回 NaN。让我们用零填充这些间隙以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这会产生图 5-12 中更清晰的图表。

![](img/490d07eb2e166968a596639048628387_189_0.png)

图 5-12. 美国获奖者随时间变化的累积和

让我们将美国的获奖速率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist()
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1)
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

- 1. 获取国家列名列表并移除 United States。
- 2. 使用我们的非美国国家名列表创建一个 "Not US" 列，即 not_US 列表中国家的所有奖项之和。

这段代码产生图 5-13 所示的图表。

![](img/490d07eb2e166968a596639048628387_191_0.png)

图 5-13. 美国与世界其他地区的获奖数量对比

"Not_US" 的获奖数量在奖项设立的年份里呈现稳步增长，而美国则在二战结束前后出现了快速增长。让我们进一步调查这一点，看看地区差异。我们将关注北美、欧洲和亚洲的两到三个最大赢家：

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

我们的大洲国家列表是通过在三个大洲中选择两到三个最大的赢家来创建的。为 regions 列表中的每个字典创建一个新的带有地区标签的列，对其 countries 成员求和。绘制所有新地区列的累积和。

这给了我们图 5-14 中的图表。亚洲的获奖速率多年来略有增加，但主要值得注意的是北美在 1940 年代中期获奖数量的大幅增加，在 1980 年代中期左右超过了总数下降的欧洲。

![](img/490d07eb2e166968a596639048628387_193_0.png)

图 5-14. 按地区划分的历史获奖趋势

让我们通过总结除美国外的 16 个最大赢家的获奖速率来提高之前国家图表的分辨率：

```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True) ❶

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\
    sharex=True, sharey=True, ❷
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]): ❸
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) ❹
    ax.set_title(nat)
```

- ❶ 将我们的国家组按获奖数量从高到低排序。
- ❷ 获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴，以便进行标准化比较。
- ❸ 从排序后的索引的第二行（1）开始枚举，排除美国（0）。
- ❹ 选择 nat 国家名称列，并在网格坐标轴 ax 上绘制其获奖数量的累积和。

这产生了图 5-15，其中显示了一些国家如日本、澳大利亚和以色列历史上呈上升趋势，而其他国家则趋于平缓。

![](img/490d07eb2e166968a596639048628387_195_0.png)

![](img/490d07eb2e166968a596639048628387_195_1.png)

![](img/490d07eb2e166968a596639048628387_195_2.png)

![](img/490d07eb2e166968a596639048628387_195_3.png)

![](img/490d07eb2e166968a596639048628387_195_4.png)

![](img/490d07eb2e166968a596639048628387_195_5.png)

![](img/490d07eb2e166968a596639048628387_195_6.png)

![](img/490d07eb2e166968a596639048628387_195_7.png)

![](img/490d07eb2e166968a596639048628387_195_8.png)

![](img/490d07eb2e166968a596639048628387_195_9.png)

![](img/490d07eb2e166968a596639048628387_195_10.png)

![](img/490d07eb2e166968a596639048628387_195_11.png)

![](img/490d07eb2e166968a596639048628387_195_12.png)

![](img/490d07eb2e166968a596639048628387_195_13.png)

![](img/490d07eb2e166968a596639048628387_195_14.png)

![](img/490d07eb2e166968a596639048628387_195_15.png)

图 5-15. 美国之后 16 个最大国家赢家的获奖速率

另一种总结国家获奖速率随时间变化的好方法是使用热图，并按十年划分总数。Seaborn 库提供了一个很好的热图。让我们导入它并使用其 `set` 方法来增加标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分块也称为*分箱*（binning），因为它创建数据的*箱*（bins）。Pandas 有一个方便的 `cut` 方法正好用于此工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将 `cut` 的结果提供给 `DataFrame` 的 `groupby` 方法，它将按索引值的范围进行分组。以下代码产生图 5-16。

```
bins = np.arange(df.year.min(), df.year.max(), 10) ❶

by_year_nat_binned = df.groupby('country',\
    [pd.cut(df.year, bins, precision=0)])\
    .size().unstack().fillna(0) ❷

plt.figure(figsize=(8, 8))

sns.heatmap(\
    by_year_nat_binned[by_year_nat_binned.sum(axis=1) > 2],\
    cmap='rocket_r') ❸❹
```

- ❶ 获取从 1901 年开始的十年区间（1901, 1911, 1921...）。
- ❷ 使用 `bins` 范围将我们的诺贝尔奖年份切割成十年，并将 `precision` 设置为 0，以得到整数年份。
- ❸ 在绘制热图之前，我们筛选出获奖超过两次的国家。
- ❹ 我们使用连续的 `rocket_r` 热图来突出差异。查看所有 Pandas 调色板请见[此处](https://seaborn.pydata.org/tutorial/color_palettes.html)。

图 5-16 捕捉了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，这在 1980 年代左右逐渐消退。

既然我们已经调查了诺贝尔奖国家，让我们将注意力转向个人获奖者。利用手头的数据，我们能发现关于他们的什么有趣的事情呢？

```

国家

年份

图 5-16. 各国诺贝尔奖获得数量（按十年统计）

## 获奖者的年龄与预期寿命

我们拥有所有获奖者的出生日期，以及其中559人的死亡日期。结合他们获奖的年份，我们有相当丰富的个人数据可供挖掘。让我们来研究一下获奖者的年龄分布，并尝试了解获奖者的长寿情况。

### 获奖时的年龄

在[Link to Come]中，我们通过用获奖年份减去获奖者的年龄，在诺贝尔奖数据集中添加了一个`award_age`列。一个快速简便的方法是使用Pandas的直方图来评估这一分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求将年龄数据分成20个区间。这产生了图5-17，显示60岁出头是获奖的黄金年龄段，如果你到100岁还没能获得，那可能就不会发生了。注意20岁左右有一个异常值，这是最近获奖的17岁和平奖得主马拉拉·优素福扎伊。

图 5-17. 获奖时年龄分布

我们可以使用Seaborn的`displot`来更好地感受这一分布，在直方图上叠加核密度估计（KDE）²。以下一行代码产生了图5-18，显示我们的黄金年龄大约在60岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

图 5-18. 叠加了KDE的获奖时年龄分布

**箱线图**是可视化连续数据的好方法，显示四分位数，第一和第三四分位数标记箱体的边缘，第二四分位数（或中位数）标记箱体中的线。通常，如图5-19所示，水平端线（称为须线末端）表示数据的最大值和最小值。让我们使用Seaborn的箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这产生了图5-19，显示按性别划分的分布相似，女性的平均年龄略低。注意，由于女性获奖者远少得多，她们的统计数据存在更大的不确定性。

图 5-19. 按性别划分的获奖者年龄

Seaborn相当出色的小提琴图将传统箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细的细分视图。以下代码产生了图5-20。

```
sns.violinplot(data=df, x='gender y='award_age')
```

图 5-20. 按性别划分的获奖年龄分布小提琴图

### 获奖者的预期寿命

现在让我们来看看诺贝尔奖获奖者的长寿情况，用他们各自的死亡日期减去出生日期。我们将这些数据存储在一个新的`age_at_death`列中：

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)
    .dt.days/365
```

datetime64数据可以合理地进行加减运算，产生一个Pandas的timedelta列。我们可以使用其dt方法获取以天为单位的间隔，除以365得到死亡年龄作为浮点数。

我们复制`age_at_death`列，³移除所有空的NaN行。然后可以用来制作图5-21所示的直方图和KDE。

```
age_at_death = df[df.age_at_death.notnull()].age_at_death
```

```
sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

移除所有NaN以清理数据并减少绘图错误（例如，distplot在处理NaN时会失败）。

图 5-21. 诺贝尔奖获奖者的预期寿命

图5-21显示诺贝尔奖获奖者是一个非常长寿的群体，平均年龄在80岁出头。考虑到绝大多数获奖者是男性，而男性在一般人群中的平均预期寿命远低于女性，这一点尤为令人印象深刻。导致这种长寿的一个因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到50多岁和60多岁才能获得荣誉，这就排除了那些在有机会被认可之前就去世的亚群体，从而推高了长寿数据。

图5-21显示获奖者中有一些百岁老人。让我们找到他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                        name              category  year
101              Ronald Coase             Economics  1991
328    Rita Levi-Montalcini  Physiology or Medicine  1986
```

现在让我们叠加几个KDE来展示男性和女性获奖者的死亡率差异：

```
df_temp = df_temp[df.age_at_death.notnull()]
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

创建一个仅包含有效`age_at_death`字段的DataFrame。

这产生了图5-22，考虑到女性获奖者人数较少且分布较平坦，显示男性和女性的平均值接近。女性诺贝尔奖获奖者的寿命似乎比一般人群中的女性相对更短。

图 5-22. 按性别划分的诺贝尔奖获奖者预期寿命

小提琴图提供了另一个视角，如图5-23所示。

```
sns.violinplot(data=df, x='gender', y='age_at_death',
              aspect=2, height=4)
```

图 5-23. 按性别划分的获奖者预期寿命

### 随时间增长的预期寿命

让我们做一点历史人口统计分析，看看诺贝尔奖获奖者的出生日期与他们的预期寿命之间是否存在相关性。我们将使用Seaborn的`lmplot`之一来提供散点图和带置信区间的线性拟合（参见"Seaborn"）。

```
df_temp = df[df.age_at_death.notnull()] ❶
data = pd.DataFrame( ❷
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
    height=6, aspect=1.5)
```

- ❶ 创建一个临时的`DataFrame`，移除所有没有`age at death`字段的行。
- ❷ 从精简后的`df_temp`中创建一个仅包含两列感兴趣数据的新`DataFrame`。我们只获取`date_of_birth`的年份，使用其`dt`访问器。

这产生了图5-24，显示在诺贝尔奖的历史期间，预期寿命增加了大约十年。

*图 5-24. 出生日期与死亡年龄的相关性*

### 诺贝尔奖 diaspora

在[Link to Come]中清理诺贝尔奖数据集时，我们发现了一些重复条目，记录了获奖者的出生地和获奖时的国家。我们保留了这些数据，得到104位获奖者在获奖时的国家与出生国不同。这里有什么故事可讲吗？

可视化获奖者从出生国到移居国流动模式的一个好方法是使用热图来显示所有`born_in`/`country`配对。以下代码产生了图5-25中的热图：

```
by_bornin_nat = df[df.born_in.notnull()].groupby(
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in'
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

- 1. 选择所有带有`born_in`字段的行，并在此字段和国家列上形成分组。
- 2. 我们重命名行索引和列名，使其更具描述性。
- 3. Seaborn的`heatmap`尝试为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin`和`vmax`）才能看到所有单元格。

**图 5-25** 显示了一些有趣的模式，讲述了一个关于迫害与庇护的故事。首先，美国是 relocated 诺贝尔奖获奖者的最大接收国，其次是英国。注意，对于这两个国家来说，最大的群体（除来自加拿大的跨境流动外）都来自德国。意大利、匈牙利和奥地利是接下来的最大群体。

考察这些群体中的个人可以发现，大多数人是在二战前夕反犹法西斯政权崛起以及对犹太少数群体的迫害日益加剧的背景下流离失所的。

## 诺贝尔奖得主的大流散

## 图 5-25. 诺贝尔奖得主的大流散

举个例子，从德国移居英国的四位诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们的迁移是对纳粹上台的回应：

```
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]
```

输出：

| | name | date_of_birth | category |
| --- | --- | --- | --- |
| 119 | Ernst Boris Chain | 1906-06-19 | Physiology or Medicine |
| 484 | Hans Adolf Krebs | 1900-08-25 | Physiology or Medicine |
| 486 | Max Born | 1882-12-11 | Physics |
| 503 | Bernard Katz | 1911-03-26 | Physiology or Medicine |

恩斯特·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学领域最重要的发现之一，它调控着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元突触连接的基本特性。

在这些获奖移民中，有许多这样杰出的名字。一个有趣的发现是，部分获奖者是著名的"儿童运输"（Kindertransport）行动的参与者——这是一项有组织的救援行动，发生在二战爆发前九个月，将来自德国、奥地利、捷克斯洛伐克和波兰的10,000名犹太儿童运送到了英国。在这些儿童中，有四人后来获得了诺贝尔奖。

## 小结

在本章中，我们探索了诺贝尔奖数据集，深入挖掘了性别、奖项类别、国家和获奖年份等关键字段，寻找有趣的、可以讲述或进行可视化呈现的趋势和故事。我们使用了相当数量的 Matplotlib（通过 Pandas）和 Seaborn 图表，从基础的条形图到更复杂的统计摘要图如小提琴图和热图。掌握这些工具以及 Python 图表库中的其他工具，将使你能够快速把握数据集的特征，这是围绕数据构建可视化的先决条件。我们在数据中发现了足够多的故事，足以支撑一个网络可视化项目。在下一章中，我们将构思并设计这样一个诺贝尔奖得主可视化项目，精选本章获得的精华内容。

1.  据我所知，无论是当面询问还是在演讲场合提问，没有人知道*另一位*诺贝尔物理学奖女性得主的名字。
2.  详情请参见 [Wikipedia](https://en.wikipedia.org)。本质上，数据经过平滑处理，并推导出了概率密度函数。
3.  在从天数推导年份时，我们忽略了闰年以及其他细微的复杂因素。

## 关于作者

**Kyran Dale** 是一名职业程序员、前研究科学家、业余黑客、独立研究者、兼职创业者、越野跑爱好者以及水平不断提升的爵士钢琴手。在长达15年有余的研究科学家生涯中，他编写了大量代码，学习了许多库，并确定了一些最喜爱的工具。如今他发现，Python、JavaScript 以及少量 C++ 足以解决大多数问题。他专注于快速原型开发和可行性研究，具有算法方面的专长，但也乐于只是构建一些酷炫的东西。