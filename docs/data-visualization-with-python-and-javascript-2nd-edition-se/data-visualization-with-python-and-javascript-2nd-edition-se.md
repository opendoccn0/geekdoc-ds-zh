

# 使用 Python 和 JavaScript 进行数据可视化

抓取、清洗、探索和转换你的数据

抢先版
原始未编辑

第 2 版

Kyran Dale

# 使用 Python 和 JavaScript 进行数据可视化

抓取、清洗、探索和转换你的数据

第二版

通过抢先版电子书，你可以在书籍最早阶段——作者撰写时的原始未编辑内容——就获取这些技术，远早于这些书目的正式发布。

Kyran Dale

# 使用 Python 和 JavaScript 进行数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数书目还提供在线版本（http://oreilly.com）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 corporate@oreilly.com。

策划编辑：Michelle Smith

开发编辑：Shira Evans

制作编辑：Greg Hyman

内页设计：David Futato

封面设计：Karen Montgomery

插图：Kate Dullea

2016 年 7 月：第一版

2022 年 12 月：第二版

# 抢先版修订历史

- 2021-09-29：第一次发布
- 2021-12-02：第二次发布
- 2022-01-26：第三次发布
- 2022-02-25：第四次发布
- 2022-03-25：第五次发布
- 2022-05-06：第六次发布
- 2022-07-07：第七次发布

详见 http://oreilly.com/catalog/errata.csp?isbn=9781098111878 了解发布详情。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Data Visualization with Python and JavaScript*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

尽管出版商和作者已尽最大努力确保本作品中的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害责任。使用本作品中的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人知识产权的约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11180-9

## 第 1 章. Python 与 JavaScript 之间的语言学习桥梁

> **抢先版读者须知**
>
> 通过抢先版电子书，你可以在书籍最早阶段——作者撰写时的原始未编辑内容——就获取这些技术，远早于这些书目的正式发布。
>
> 这将是最终成书的第二章。
>
> 如果您对如何改进本书的内容和/或示例有意见，或者注意到本章缺少内容，请联系编辑：sevans@oreilly.com IH。

本书最雄心勃勃的方面可能是它涉及两种编程语言。而且，它只要求你精通其中一种语言。这之所以可行之所以可行，是因为 Python 和 JavaScript（JS）都是相当简单的语言，且有很多共同点。本章的目的就是找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一门语言中习得的核心技能可以轻松应用于另一门语言。

在展示两种语言Syntax differences aside, Python and JavaScript actually have a lot in common. After a short while, switching between them can be almost seamless.¹ Let's compare the two from data visualizer's perspective:

These are the chief similarities:

- They both work without needing a compilation step (i.e., they are interpreted).
- You can use both with an interactive interpreter, which means you can type in lines of code and see the results right away.
- Both have garbage collection.
- Neither language has header files, package boilerplate, and so on.
- Both are primarily developed with a text editor—not an IDE.
- In both, functions are first-class citizens, which can be passed as arguments.

These are the key differences:

- Possibly the biggest difference is that JavaScript is single-threaded and non-blocking, using asynchronous I/O. This means that simple things like file access involve the use of a callback function.
- JS is used essentially in web development and until relatively recently was browser-bound,² but Python is used almost everywhere.
- JS is the only first-class language in web browsers, Python being excluded.
- Python has a comprehensive standard library, whereas JS has a limited set of utility objects (e.g., JSON, Math).
- Python has fairly classical object-oriented classes, whereas JS uses prototypes.
- JS lacks heavyweight general-purpose data-processing libs.³

The differences here emphasize the need for this book to be bi-lingual. JavaScript's monopoly of browser dataviz needs the complement of a conventional data-processing stack. And Python has the best there is.

### Interacting with the Code

One of the great advantages of Python and JavaScript is that because they are interpreted on the fly, you can interact with them. Python's interpreter can be run from the command line, whereas JavaScript's is generally accessed from the web browser through a console, usually available from the built-in development tools. In this section, we'll see how to fire up a session with the interpreter and start trying out your code.

### Python

By far, the best command-line Python interpreter is IPython, which comes in three shades: the basic terminal version, an enhanced graphical version, and a browser-based notebook. Since version 4.0 the latter two have been spun out into project Jupyter. The Jupyter notebook is a rather brilliant and fairly recent innovation, providing a browser-based interactive computational environment. There are pros and cons to the different versions. The command line is fastest to scratch a problematic itch but lacks some bells and whistles, particularly embedded plotting courtesy of Matplotlib and friends. The makes it suboptimal for Pandas-based data-processing and data visualization work. Of the other two, both are better for multiline coding (e.g., trying out functions) than the basic interpreter, but I find the graphical Qt console more intuitive, having a familiar command line rather than executable cells.⁴ The great boon of the Notebook is session persistence and the possibility of web access.⁵ The ease with which one can share programming sessions, complete with embedded data visualizations, makes the notebook a fantastic teaching tool as well as a great way to recover programming context. That's why the Python chapters of this book have accompanying Jupyter notebooks.

You can start an ipython session at the command-line like this:

```
$ ipython
```

To start a Jupyter notebook just run `jupyter` at the command-line.

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

Then open a browser tab at the URL specified (http://localhost:8888 in the case) and start reading or writing Python notebooks.

### JavaScript

There are lots of options for trying out JavaScript code without starting a server, though the latter isn't that difficult. Because the JavaScript interpreter comes embedded in all modern web browsers, there are a number of sites that let you try out bits of JavaScript along with HTML and CSS and see the results. Codepen is a good option. These sites are

I need to continue from where I left off. Let me complete the translation:

great for sharing code and trying out snippets, and usually allow you to add libraries such as D3.js with a few mouse-clicks.


I need to continue from where I left off. Let me complete the translation:


 # 使用 Python 和 JavaScript 进行数据可视化

抓取、清洗、探索和转换你的数据

抢先版
原始未编辑

第 2 版

Kyran Dale

# 使用 Python 和 JavaScript 进行数据可视化

抓取、清洗、探索和转换你的数据

第二版

通过抢先版电子书，你可以在书籍最早阶段——作者撰写时的原始未编辑内容——就获取这些技术，远早于这些书目的正式发布。

Kyran Dale

# 使用 Python 和 JavaScript 进行数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数书目还提供在线版本（http://oreilly.com）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 corporate@oreilly.com。

策划编辑：Michelle Smith

开发编辑：Shira Evans

制作编辑：Greg Hyman

内页设计：David Futato

封面设计：Karen Montgomery

插图：Kate Dullea

2016 年 7 月：第一版

2022 年 12 月：第二版

# 抢先版修订历史

- 2021-09-29：第一次发布
- 2021-12-"02：第二次发布
- 2022-01-26：第三次发布
- 2022-02-25：第四次发布
- 2022-03-25：第五次发布
- 2022-05-06：第六次发布
- 2022-07-07：第七次发布

详见 http://oreilly.com/catalog/errata.csp?isbn=9781098111878 了解发布详情。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Data Visualization with Python and JavaScript*、封面图片以及相关商业外观均为 O'Reilly Media, Inc. 的商标。

尽管出版商和作者已尽最大努力确保本作品中的信息和说明准确无误，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本作品而造成的损害责任。使用本作品中的信息和说明的风险由您自行承担。如果本作品包含或描述的任何代码示例或其他技术受开源许可证或他人知识产权的约束，您有责任确保您的使用符合此类许可证和/或权利。

978-1-098-11180-9

## 第 1 章. Python 与 JavaScript 之间的语言学习桥梁

> **抢先版读者须知**
>
> 通过抢先版电子书，你可以在书籍最早阶段——作者撰写时的原始未编辑内容——就获取这些技术，远早于这些书目的正式发布。
>
> 这将是最终成书的第二章。
>
> 如果您对如何改进本书的内容和/或示例有意见，或者注意到本章缺少内容，请联系编辑：sevans@oreilly.com。

本书最雄心勃勃的方面可能是它涉及两种编程语言。而且，它只要求你精通其中一种语言。这之所以可行，是因为 Python 和 JavaScript（JS）都是相当简单的语言，且有很多共同点。本章的目的就是找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一门语言中习得的核心技能可以轻松应用于另一门语言。

在展示两种语言的关键异同之后，我将介绍如何为 Python 和 JS 搭建学习环境。本章的主体部分将讨论核心的语法和概念差异，随后介绍一些我在进行数据可视化工作时经常使用的模式和惯用法。

## 异同点

抛开语法差异不谈，Python 和 JavaScript 实际上有很多共同之处。过不了多久，在两者之间切换几乎可以无缝衔接。¹ 让我们从数据可视化工作者的视角来比较一下这两种语言：

主要相似之处：

- 两者都无需编译步骤即可运行（即它们都是解释型语言）。
- 两者都可以使用交互式解释器，这意味着你可以逐行输入代码并立即看到结果。
- 两者都有垃圾回收机制。
- 两种语言都没有头文件、包样板代码等。
- 两者主要都是使用文本编辑器开发的——而非 IDE。
- 在两种语言中，函数都是一等公民，可以作为参数传递。

主要区别：

- 最大的区别可能是 JavaScript 是单线程且非阻塞的，使用异步 I/O。这意味着像文件访问这样的简单操作也需要使用回调函数。
- JS 主要用于 Web 开发，而且直到最近都局限于浏览器，² 而 Python 几乎无处不在。
- JS 是浏览器中唯一的一等语言，Python 被排除在外。
- Python 拥有全面的标准库，而 JS 的实用对象有限（例如 JSON、Math）。
- Python 具有相当经典的面向对象类，而 JS 使用原型。
- JS 缺乏重量级的通用数据处理库。³

这些差异凸显了本书需要双语的必然性。JavaScript 对浏览器数据可视化的垄断需要传统数据处理栈的补充。而 Python 拥有最好的数据处理栈。

## 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与之交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过 Web 浏览器的控制台访问，该控制台通常可从内置的开发工具中找到。在本节中，我们将了解如何启动解释器会话并开始尝试你的代码。

### Python

迄今为止，最好的命令行 Python 解释器是 IPython，它有三个版本：基本终端版本、增强图形版本和基于浏览器的笔记本。自 4.0 版本起，后两者已分拆为 Jupyter 项目。Jupyter 笔记本是一项相当出色且相对较新的创新，提供了基于浏览器的交互式计算环境。不同版本各有利弊。命令行最适合快速解决棘手问题，但缺少一些花哨的功能，特别是 Matplotlib 及其相关库提供的嵌入式绘图功能。这使得它在基于 Pandas 的数据处理和数据可视化工作中并非最优选择。在另外两个版本中，两者都比基本解释器更适合多行编码（例如，尝试函数），但我发现图形 Qt 控制台更直观，因为它具有熟悉的命令行，而非可执行单元格。⁴ 笔记本的巨大优势在于会话持久化和 Web 访问的可能性。⁵ 人们可以轻松分享包含嵌入式数据可视化的编程会话，这使得笔记本成为绝佳的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都配有相应的 Jupyter 笔记本。

你可以像这样在命令行启动 ipython 会话：

```
$ ipython
```

要启动 Jupyter 笔记本，只需在命令行运行 `jupyter` 即可。

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

然后在指定的 URL（本例中为 http://localhost:8888）打开浏览器标签页，开始阅读或编写 Python 笔记本。

### JavaScript

有很多选项可以在不启动服务器的情况下尝试 JavaScript 代码，尽管启动服务器也并不困难。由于 JavaScript 解释器内置于所有现代 Web 浏览器中，有许多网站可以让你尝试 JavaScript 代码片段，同时搭配 HTML 和 CSS 并查看结果。Codepen 是一个不错的选择。这些网站非常适合分享代码和尝试代码片段，通常只需点击几下鼠标即可添加 D3.js 等库。

如果你想尝试单行代码或查询实时代码的状态，基于浏览器的控制台是最佳选择。在 Chrome 中，你可以使用 Ctrl-Shift-J 组合键访问控制台。除了尝试小型 JS 代码片段外，控制台还允许你深入查看作用域内的任何对象，揭示它们的方法和属性。这是查询实时对象状态和查找错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你最喜欢的编辑环境的功能，比如代码检查、熟悉的键盘快捷键等（参见 [Link to Come]）。在线编辑器往往非常基础，说得客气点。如果你预计要进行长时间的 JavaScript 会话，并且想使用你喜欢的编辑器，最好的选择是运行本地服务器。

首先，创建一个项目目录——例如名为 *sandpit*——并添加一个包含 JS 脚本的最小化 HTML 文件：

```

sandpit
├── index.html
└── script.js
```

*index.html* 文件只需几行，可以有一个可选的 `div` 占位符，用于开始构建你的可视化或尝试一些 DOM 操作。

```
html
<!-- index.html -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

然后你可以在 *script.js* 文件中添加一些 JavaScript：

```
javascript
// script.js
var data = [3, 7, 2, 9, 1, 11];
var sum = 0;
data.forEach(function(d){
    sum += d;
});

console.log('Sum = ' + sum);
// outputs 'Sum = 33'
```

使用 Python 的 `http` 模块在项目目录中启动你的开发服务器：

```
bash
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

然后在浏览器中打开 *http://localhost:8000*，按 Ctrl-Shift-J（OS X 上为 Cmd-Opt-J）访问控制台，你应该会看到图 1-1，显示脚本的日志输出（有关更多细节，参见 [Link to Come]）。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_6_0.png)

*图 1-1. 输出到 Chrome 控制台*

现在我们已经确定了如何运行演示代码，让我们开始构建 Python 和 JavaScript 之间的桥梁。首先，我们将介绍语法上的基本差异。如你所见，它们相当微小，很容易掌握。

## 基础桥梁工作

在本节中，我将对比两种语言编程的基本要素。

## 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有些自由发挥（人们通常默认使用像 React 这样的大型库所使用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）来规范它。我建议熟悉 PEP-8，但不要完全服从它的领导。它在大多数情况下是正确的，但这里也有一些个人选择的空间。这里有一个方便的在线检查器 [here](https://www.python.org/dev/peps/pep-0008/)，可以检测任何违反 PEP-8 的情况。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 不太严格，但两个空格是最常见的缩进。

JavaScript（Ecmascript 5）最近新增了一个 `'use strict'` 指令，它启用严格模式。该模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈推荐使用它。要使用它，只需将该字符串放在函数或模块的顶部：

```
javascript
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {}));
```

## 驼峰命名法与下划线

JS 通常使用驼峰命名法（例如，`processStudentData`）来命名变量，而 Python 根据 PEP-8 使用下划线（例如，`process_student_data`）来命名变量（参见示例 1-3 和 鸢尾花 1-4 中的 B 节）。按照惯例（惯例在 Python 生态系统中比 JS 更重要），Python 使用首字母大写的驼峰命名法来声明类（参见下面的示例），常量使用大写，其他一切使用下划线：

```
python
FOO_CONST = 10
class FooBar(object): # ...
def masked_aliased_import():
    baz_bar = 'some string'
```

## 导入模块、包含脚本

在代码中使用其他库，无论是你自己的还是第三方的，是现代编程的基础，这使得 JavaScript 直到最近都没有专门的方式来做这件事显得更加令人惊讶。⁶ Python 有一个简单的导入系统，总体来说工作得相当好。

JavaScript 方面的好消息是，自 Ecmascript 6 以来，JavaScript 已经解决了这个问题，增加了用于封装模块的 `import` 和 `export` 语句。Ecmascript 6 即将获得浏览器支持 universally 支持，但截至 2021 年底，为了跨浏览器支持，你需要一个转换器将其转换为 Ecmascript 5，例如 [Babel.js](https://babeljs.io/)。与此同时，尽管已经有很多尝试来创建合理的客户端模块化系统，但没有一个真正达到临界质量，而且使用起来都有些笨拙。目前，我建议使用成熟的 HTML `<script>` 标签来包含脚本。所以要包含 D3 可视化库，你可以在你的主 HTML 文件（通常是 *index.html*）中添加这个标签：

```
html
<!DOCTYPE html>
<meta charset="utf-8">
```

```
html
<script src="http://d3js.org/d3.v7.min.js"></script>
```

你可以在 HTML 文件中的任何位置包含脚本，但最佳实践是在 body（div 标签等）部分之后添加脚本。⁷ 注意 `<script>` 标签的顺序很重要。如果一个脚本依赖于某个模块（例如，它使用 D3 库），它的 `<script>` 标签必须放在该模块之后。换句话说，大型库脚本，如 jQuery 和 D3，会先被包含。

Python 自带"电池已包含"，这是一套全面的库，涵盖了从扩展数据容器（`collections`）到处理 CSV 文件家族（`csv`）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入：

```
python
In [1]: import sys

In [2]: sys.platform
Out[2]: 'linux'
```

如果你不想导入整个库，或者想使用别名，可以使用 `as` 和 `from` 关键字：

```
python
import pandas as pd
from csv import DictWriter, DictReader
from numpy import *

df = pd.read_json('data.json')
reader = DictReader('data.csv')
md = median([12, 56, 44, 33])
```

这会将模块中的所有变量导入当前命名空间，这几乎总是一个坏主意。其中一个变量可能会掩盖已有的变量，而且这违反了 Python 的最佳实践：显式优于隐式。这条规则的一个例外是如果你在交互式地使用 Python 解释器。在这种有限的上下文中，从库中导入所有函数以减少按键次数可能是有意义的；例如，如果进行一些 Python 数学黑客操作，导入所有数学函数（`from math import *`）。

如果你导入一个非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包括：

- Abel 包含导入模块的目录（当前目录）
- `PYTHONPATH` 变量，包含目录列表
- 安装相关的默认值，使用 `pip` 或 `easy_install` 安装的库通常放在这里

大型库通常被打包，分成子模块。这些子模块通过点符号访问：

```
python
import matplotlib.pyplot as plt
```

包是通过文件系统中的 `__init__.py` 文件构建的，通常为空，如示例 1-1 所示。init 文件的存在使目录对 Python 的导入系统可见。

### 示例 1-1. 构建 Python 包

```

mypackage
├── __init__.py
...
├── core
│   └── __init__.py
│   ...
...
```

```
io
├── __init__.py
├── api.py
│ ...
└── tests
    ├── __init__.py
    ├── test_data.py
    └── test_excel.py ①
    ...
```

... 你可以使用 `from mypackage.io.tests import test_excel` 来导入这个模块。

你可以使用点符号从根目录（即示例 1-1 中的 `mypackage`）访问 `sys.path` 上的包。`import` 的一个特殊情况是包内引用。示例 1-1 中的 *test_excel.py* 子模块可以从 `mypackage` 包中绝对或相对地导入子模块：

```
from mypackage.io.tests import test_data ①
from . import test_data ②
import test_data ②
from ..io import api ③
```

- 从包的根目录绝对导入 *test_data.py* 模块。
- 显式（`. import`）和隐式相对导入。
- 从 *tests* 的同级包进行相对导入。

## 保持命名空间整洁

Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将通过点符号从导入模块的命名空间访问它们（例如，`foo.baa`）。这种全局命名空间的模块化被正确地视为一件非常好的事情，并且符合 Python 的一个关键原则：显式语句优于隐式。在分析某人的 Python 代码时，你应该能够确切地看到类、函数或变量来自哪里。同样重要的是，保留命名空间限制了变量冲突或掩盖的可能性——随着代码库变大，这是一个很大的潜在问题。

对 JavaScript 的主要批评之一，而且是一个公平的批评，是它在命名空间约定上随意而为。最突出的例子是在函数外部声明的变量或缺少 `var` 关键字⁸ 的变量是全局的，而不是限制在声明它们的脚本中。如果你能处理设置现代模块化 JavaScript 的开销，你可以获得类似 Python 的封装，具有导入和导出的变量。在保持简单和使用 JavaScript 脚本的同时，有各种方法可以纠正这种情况，但我使用和推荐的方法是使每个脚本成为一个自调用函数。这使得通过 `var` 声明的所有变量对脚本/函数是局部的，防止它们污染全局命名空间。新的 JavaScript `let` 关键字是块级作用域的，几乎总是比 `var` 更可取。任何你想让其他脚本使用的对象、函数和变量可以附加到属于全局命名空间的对象上。

示例 1-2 演示了一种模块模式。样板化的头部和尾部（标记为 ① 和 ③）有效地创建了一个封装模块。这种模式远非模块化 JavaScript 的完美解决方案，但在 Ecmascript 6 和专用的浏览器导入系统成为标准之前，这是我知道的最佳折衷方案。一个明显的缺点是模块是全局命名空间的一部分，这意味着与 Python 不同，不需要显式导入它。

*示例 1-2. JavaScript 的模块模式*

```
(function(nbviz) { ①
    'use strict';
    // ...
    nbviz.updateTimeChart = function(data) { ②
        // ...
    }(window.nbviz = window.nbviz || {})); ③
```

① 接收全局 `nbviz` 对象。

- 将 `updateTimeChart` 方法附加到全局 `nbviz` 对象上，从而有效地*导出*它。
- 如果全局（window）命名空间中存在 `nbviz` 对象，则将其传递给模块函数；否则，将其添加到全局命名空间中。

## 输出 "Hello World!"

迄今为止，任何编程语言最经典的入门演示都是以某种形式输出或显示 "Hello World!"，因此让我们从 Python 和 JavaScript 的输出开始。

Python 的输出再简单不过了，但在版本 3 中，`print` 语句发生了变化，成为了一个正式的函数：⁹

```
python
### 在 Python 2 中
print 'Hello World!'

### 在 Python 3+ 中
print('Hello World!')
```

你可以在 Python 2 中通过从 `__future__` 模块导入来使用 Python 3 的 print 函数：

```
python
from __future__ import print_function
```

如果你不使用 Python 3，那么这是一种合理的做法，但我强烈建议迁移到更新的 Python 版本。

JavaScript 没有 print 函数，但你可以将输出记录到浏览器控制台：

```
javascript
console.log('Hello World!');
```

## 简单数据处理

了解两种语言差异的一个好方法是用它们编写相同的功能。**示例 1-3** 和 **1-4** 分别展示了用 Python 和 JavaScript 编写的一个小型、刻意设计的数据处理示例。我们将用它们来比较 Python 和 JavaScript 的语法。

> *示例 1-3. 使用 Python 进行简单的数据处理*

```
python
# A
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1,  'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]

# B
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ 对一些学生数据进行基本的统计分析。 """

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
sdata['name'], sdata['id'], sdata['assessment'].upper())
```

```
# E
if __name__ == '__main__':
    process_student_data(student_data)
```

### 示例 1-4. 使用 JavaScript 进行简单的数据处理

```
// A（注意键的故意且有效的不一致性：有些带引号，
// 有些不带引号）
var studentData = [
    {name: 'Bob', id:0, 'scores':[68, 75, 76, 81]},
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', id:2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},
];
```

```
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
```

```
// E
processStudentData(studentData);
```

## 字符串构造

**示例 1-3** 和 **1-4** 中的 D 部分展示了向控制台或终端输出内容的标准方式。JavaScript 没有 print 语句，但可以通过 console 对象将内容记录到浏览器控制台。

```
console.log(sdata.name + "'s (id: " + sdata.id +
    ") final assessment is: " + sdata.assessment.toUpperCase());
```

注意，整数变量 id 被强制转换为字符串，从而允许拼接。Python 不会执行这种隐式强制转换，因此尝试以这种方式将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数显式转换为字符串形式。

在 **示例 1-3** 的 A 部分中，输出字符串使用 C 语言风格的格式化方式构造。字符串（%s）和整数（%d）占位符由最后的元组提供（% (…)）：

```
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，如下面的代码块所示。使用它需要多花一点功夫，但这是值得的。日志记录提供了灵活性，可以将输出定向到文件和/或屏幕，调整日志级别以优先显示某些信息，以及许多其他有用的功能。详细信息请查看[这里](https://docs.python.org/3/library/logging.html)。

```
import logging
logger = logging.getLogger(__name__)  # 1
//...
logger.debug('Some useful debugging output')
logger.info('Some general information')

// IN INITIAL MODULE
logging.basicConfig(level=logging.DEBUG)  # 2
```

创建一个以当前模块名称命名的日志记录器。
你可以设置日志级别、输出文件（而非默认输出到屏幕）。

### 有意义的空白符与花括号

Python 最具代表性的语法特性就是有意义的空白符。虽然 C 和 JavaScript 等语言使用空白符来提高可读性，并且可以轻松压缩成一行，¹⁰ 但在 Python 中，前导空格用于表示代码块，删除它们会改变代码的含义。维护正确代码对齐所需的额外努力，远远抵不上可读性的提升——你阅读代码的时间远长于编写代码的时间，而 Python 的易读性可能是 Python 库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP 8），我个人偏好使用所谓的*软制表符*，即编辑器插入（和删除）多个空格而非制表符字符。¹¹

在以下代码中，`return` 语句的缩进按惯例必须是四个空格：¹²

```
def doubler(x):
    return x * 2
#  |<--这个间距很重要
```

JavaScript 不关心语句和变量之间的空格数量，使用花括号来界定代码块，以下代码中的两个 doubler 函数是等价的：

```
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

关于 Python 的空白符有很多讨论，但我认识的大多数优秀程序员都会设置编辑器来强制缩进代码块和保持一致的外观风格。Python 只是强制执行了这一良好实践。而且，重申一遍，我相信 Python 代码的极高可读性对其极其健康的生态系统贡献巨大，正如其简洁的语法一样。

### 注释和文档字符串

要在代码中添加注释，Python 使用井号 `#`：

```
# ex.py, 一条信息性注释

data = {} # 我们的主数据球
```

相比之下，JavaScript 使用 C 语言风格的双斜杠（//）或 /* ... */ 进行多行注释：

```
// script.js, 一条信息性注释
/* 用于函数描述、库脚本
   标题等的多行注释块 */
let data = {}; // 我们的主数据球
```

除了注释之外，秉承其可读性和透明性的理念，Python 按惯例还有文档字符串（docstrings）。**示例 1-3** 中的 `process_student_data` 函数顶部有一条三引号文本行，它将自动被赋给函数的 `__doc__` 属性。你也可以使用多行文档字符串。

```
def doubler(x):
    """此函数返回其输入的两倍。"""
    return 2 * x

def sanitize_string(s):
    """此函数在去除任何空白字符后，
    将字符串中的空格替换为'-'
    """
    return s.strip().replace(' ', '-')
```

文档字符串是一个很好的习惯，特别是在协作工作时。大多数优秀的 Python 编辑工具集都能识别它们，而且它们也被 *Sphinx* 等自动化文档库所使用。字符串字面量文档字符串可作为函数或类的 `doc` 属性访问。

### 声明变量，let，var

JavaScript 使用 `let` 或 `var` 来声明变量。一般来说，`let` 几乎总是正确的选择。严格来说，JS 语句应该以分号结尾，而 Python 则以换行符结尾。你会看到省略分号的例子，现代浏览器通常能正确处理。有少数边缘情况可能需要使用分号（例如，它可能会使去除空白字符的代码压缩工具出错），但总的来说，我认为减少混乱和提高可读性是不使用分号的值得权衡的折中方案。

> **提示**
>
> JavaScript 具有*变量提升*特性，这意味着使用 `var` 声明的变量会在任何其他代码之前处理。这意味着在函数中任何位置声明它们都等同于在顶部声明。这可能导致奇怪的错误和困惑。将 `var` 显式放在顶部可以避免这种情况，但更好的做法是使用现代的 `let`，实现作用域内的声明。

### 字符串和数字

学生数据中使用的 *name* 字符串（参见**示例 1-3** 和 **1-4** 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的前身），[13] 而在 Python 3 中则为 Unicode（默认 UTF-8）。[14]

两种语言都允许使用单引号和双引号表示字符串。如果你想在字符串中包含单引号或双引号，则使用另一种引号包裹，如下所示：

```
pub_name = "The Brewer's Tap"
```

**示例 1-4** 的 A 部分中的 `scores` 以 JavaScript 唯一的数值类型存储，即双精度 64 位（IEEE 754）浮点数。虽然 JavaScript 有 `parseInt` 转换函数，但使用时

### 布尔值

Python 与 JavaScript 及 C 类语言在使用命名布尔运算符方面有所不同。除此之外，它们的工作方式基本符合预期。下表给出了比较：

| Python | bool | True | False | not | and | or |
|--------|------|------|-------|-----|-----|-----|
| JavaScript | boolean | true | false | ! | && | \| |

Python 中大写的 `True` 和 `False` 对任何 JavaScript 开发者来说都是一个明显的陷阱，反之亦然，但任何不错的语法高亮工具以及你的代码检查工具都应该能捕捉到这一点。

Python 和 JavaScript 的 `and`/`or` 表达式并非总是返回布尔值 true 或 false，而是返回其中一个参数的结果，该结果当然可能是布尔值。[表 1-1](#) 使用 Python 演示了其工作原理。

#### 表 1-1. Python 的布尔运算符

| 运算 | 结果 |
|-----------|--------|
| x or y | 如果 x 为假，则为 y，否则为 x |
| x and y | 如果 x 为假，则为 x，否则为 y |
| not x | 如果 x 为假，则为 True，否则为 False |

这一特性允许进行一些偶尔有用的变量赋值：

```python
rocket_launch = True
(rocket_launch == True and 'All OK') or 'Bowling Green problem!'
```

```
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
```

```
'We have a problem!'
```

### 数据容器：字典、对象、列表、数组

粗略地说，JavaScript 的 `对象` 可以像 Python 的 `字典` 一样使用，而 Python 的 `列表` 则类似于 JavaScript 的数组。Python 还有一个元组容器，其功能类似于不可变列表。以下是一些示例：

```python
### Python
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
t = ('an', 'immutable', 'container')
```

```javascript
// JavaScript
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
```

如示例 1-3 和 1-4 的 A 部分所示，虽然 Python 的 `字典` 键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符（即不包含空格和连字符等特殊字符）时省略引号。因此，在我们的 `studentData` 对象中，JS 会隐式地将属性 `'name'` 转换为字符串形式。

学生数据的声明看起来几乎相同，在实践中，使用方式也几乎相同。需要注意的关键区别是，虽然 JS `studentData` 中用花括号括起来的容器看起来像 Python 的 `字典`，但它们实际上是 JS **对象** 的简写声明，这是一种略有不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要数据容器，而在这里，JS 对象的功能与 Python 开发者所期望的非常相似。事实上，如以下代码所示，我们获得了点表示法和键字符串访问的双重优势，在适用的情况下优先使用前者（键包含空格或连字符时需要带引号的字符串）：

```javascript
var foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5, 与 Python 相同
```

值得注意的是，尽管 JavaScript 对象可以像 Python 字典一样使用，但它们远不止是容器（除了字符串和数字等原始类型，JavaScript 中几乎一切都是对象）。[17] 但在你看到的大多数数据可视化示例中，它们的使用方式与 Python `字典` 非常相似。

[表 1-2](#) 转换了基本的列表操作。

#### 表 1-2. 列表和数组

| JavaScript 数组 (a) | Python 列表 (l) |
| --- | --- |
| a.length | len(l) |
| a.push(item) | l.append(item) |
| a.pop() | l.pop() |
| a.shift() | l.pop(0) |
| a.unshift(item) | l.insert(0, item) |
| a.slice(start, end) | l[start:end] |
| a.splice(start, howMany, i1, …) | l[start:end] = [i1, …] |

### 函数

示例 1-3 和 1-4 的 B 部分展示了一个函数声明。Python 使用 `def` 来表示函数：

```python
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ Perform some basic stats on some student data. """
    ...
```

而 JavaScript 使用 `function`：

```javascript
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?
      meritThreshold: 75;
    ...
}
```

两者都有一系列参数。在 JS 中，函数代码块由花括号 { ... } 表示；在 Python 中，代码块由冒号和缩进定义。

JS 有一种定义函数的替代方式，称为 *函数表达式*，你可能会在示例中看到：

```javascript
let processStudentData = function( ...){
```

现在有一种更简短的形式，正变得越来越流行：

```javascript
let processStudentData = ( ...) => {
```

这些差异很微妙，目前无需担心。¹⁸

函数参数是 Python 的处理比 JavaScript 复杂得多的一个领域。正如你在 `process_student_data`（示例 1-3 的 B 部分）中看到的，Python 允许为参数设置默认值。在 JavaScript 中，函数调用中未使用的所有参数都被声明为 *undefined*。

直到最近，为了给这些参数设置默认值，我们不得不执行一种相当 hacky 的条件（三元）表达式。你可能会在旧的库或代码示例中看到这种写法：

```javascript
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    ...
```

对 JavaScript 开发者来说的好消息是，基于 Ecmascript 6 的最新 JavaScript 版本允许类似 Python 的 **默认参数**：

```javascript
function processStudentData(data, passThreshold=60,
    meritThreshold=75){
...
```

### 迭代：for 循环和函数式替代方案

示例 1-3 和 1-4 的 C 部分展示了我们的第一个重大分歧，展示了 JavaScript 的函数式能力。

Python 的 `for` 循环简单、直观，并且对任何迭代器（如数组和 `字典`）都有效。`字典` 的一个陷阱是标准迭代是按键进行的，而不是按项。例如：

```python
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
# 输出 'a' 'b'
```

要迭代键值对，请使用 `字典` 的 `items` 方法，如下所示：

```python
for x in foo.items():
    print(x)
# 输出键值元组 ('a', 3) ('b', 2)
```

为了方便，你可以在 `for` 语句中直接赋值键/值。例如：

```python
for key, value in foo.items():
```

因为 Python 的 `for` 循环适用于任何具有正确迭代器机制的对象，所以你可以做一些很酷的事情，比如遍历文件行：

```python
for line in open('data.txt'):
    print(line)
```

从 Python 转过来，JS 的 for 循环是一个相当糟糕、不直观的东西。这里有一个例子：

```javascript
for(var i in ['a', 'b', 'c']){
  console.log(i)
}
// 输出 0, 1, 2
```

JS 的 `for .. in` 返回数组项的索引，而不是项本身。更糟糕的是，对于 Python 开发者来说，迭代顺序是不保证的，因此索引可能以非连续的顺序返回。

在 Python 和 JS 的 `for` 循环之间切换几乎谈不上无缝，要求你时刻保持警惕。好消息是，如今你几乎不需要使用 JS 的 `for` 循环。事实上，我几乎从未发现有此必要。这是因为 JS 最近获得了一些非常强大的、一等公民的函数式能力，它们比 Python 具有更强的表达力，且更不易混淆，一旦你习惯了它们，很快就会变得不可或缺。¹⁹

示例 1-4 的 C 部分演示了 `forEach()`，这是现代 JavaScript 数组可用的 *函数式* 方法之一。²⁰ `forEach()` 遍历数组的项，将它们依次传递给在第一个参数中定义的匿名回调函数进行处理。这些函数式方法的真正表达力来自于将它们链接起来（map、filter 等），但我们已经获得了更清晰、更优雅的迭代方式，没有了旧式笨拙的簿记工作。

回调函数接收当前值和索引，原始数组作为可选的第二个参数。

```javascript
data.forEach(function(currentValue, index){//---
```

直到最近，即使遍历对象的键值对也相当棘手。与 Python 的 `字典` 不同，对象可能从原型链继承属性，因此你必须使用 `hasOwnProperty` 守卫来过滤这些属性。你很可能会遇到这样的代码：

```javascript
var obj = {a:3, b:2, c:4};
for (var prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// 输出: o.a = 3, o.b = 2, o.c = 4
```

虽然 JS 数组有一组原生的函数式迭代器方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但 `对象`——在其作为伪字典的角色中——却没有。好消息是，`Object` 类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用 `entries` 方法遍历键值对：

```javascript
var obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(obj)) {
  console.log(`${key}: ${value}`); ➊
}
```

```
// out: a: 3
    b: 2 ...
```

注意用于打印变量的字符串模板形式 `${foo}`。

### 条件语句：if、else、elif、switch

示例 1-3 和 1-4 中的 C 节展示了 Python 和 JavaScript 条件语句的实际应用。除了 JavaScript 对大括号的偏爱之外，这两种语言的语句非常相似；唯一的真正区别是 Python 额外的 `elif` 关键字，它是 `else if` 的便捷合写形式。

尽管多次被请求，Python 并没有像大多数高级语言那样的 `switch` 语句。而 JS 有，允许你这样做：

```
switch(expression){
  case value1:
    // 如果 expression === value1 则执行
    break; // 可选的结束表达式
  case value2:
    //...
  default:
    // 如果其他匹配都失败
}
```

### 文件输入和输出

基于浏览器的 JavaScript 没有真正的文件输入和输出（I/O）等价物，但 Python 的文件 I/O 简单至极：

```
# 读取文件
f = open("data.txt") # 打开文件以进行读取

for line in f: # 遍历文件行
    print(line)

lines = f.readlines() # 将文件中所有行抓取到数组中
data = f.read() # 将整个文件读取为单个字符串

# 写入文件
f = open("data.txt", 'w')
# 使用 'w' 写入，'a' 追加到文件
f.write("这将被作为一行写入文件")
f.close() # 显式关闭文件
```

一个备受推荐的最佳实践是在打开文件时使用 Python 的 `with` 作为上下文管理器。这确保在离开代码块时自动关闭文件，本质上为 `try`、`except`、`finally` 块提供了语法糖。以下是如何使用 `with` 打开文件：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 确实有大致类似的 `fetch` 方法，用于基于 URL 从网络获取资源。因此，要从网站服务器获取数据集，在 *static/data* 目录中你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
    console.log(response.json())
  })
Out:
[{name: 'Albert Einstein', category: 'Physics'...
```

[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) 在 Mozilla 上有详尽的文档。

### 类和原型

可能比任何其他主题都更容易引起困惑的是，JavaScript 选择原型而非经典类作为其主要的面向对象编程（OOP）元素。我已经开始欣赏原型的概念，如果不是它的 JS 实现的话——本可以更清晰。尽管如此，一旦你掌握了基本原理，你可能会发现它实际上比经典 OOP 范式更适合我们作为程序员所做的许多工作。

我记得，当我刚开始涉足 C++ 等更高级的语言时，曾迷恋 OOP 的承诺，特别是基于类的继承。多态性风靡一时，Shape 类被派生为矩形和椭圆，这些又进一步派生为更专门的正方形和圆形。

没过多久我就意识到，教科书中清晰的类划分在现实编程中很少见，而且试图平衡通用和特定 API 很快就会变得棘手。从这个意义上说，我发现组合和混入作为编程概念比试图扩展子类化更有用，并且经常通过使用函数式编程技术来避免所有这些，特别是在 JavaScript 中。尽管如此，类/原型的区别是两种语言之间明显的差异，你越是理解其细微差别，你的代码就会越好。²¹

Python 的类相当简单，而且与大多数语言特性一样，易于使用。如今我倾向于将它们视为封装数据的便捷方式，配以方便的 API，并且很少将子类化扩展到一代以上。以下是一个简单的例子：

```
python
class Citizen(object):

    def __init__(self, name, country): ①
        self.name = name
        self.country = country

    def __str__(self): ②
        return 'Citizen %s from %s'%(self.name, self.country)

    def print_details(self):
        print('Citizen %s from %s'%(self.name, self.country))


groucho = Citizen('Groucho M.', 'Freedonia') ③
print(groucho) # 或 groucho.print_details()
Out:
Citizen Groucho M. from Freedonia
```

- ① Python 类有许多双下划线特殊方法，`__init__` 是最常见的，在类实例创建时被调用。所有实例方法都有一个第一个显式的 `self` 参数（你可以命名为其他名称，但这是非常糟糕的想法），它引用实例本身。在这个例子中，我们用它来设置 name 和 country 属性。

- ② 你可以覆盖类的字符串方法，当对实例调用 `print` 函数时会使用它。

- ③ 创建一个新的 `Citizen` 实例，用 name 和 country 初始化。

Python 遵循相当经典的类继承模式。这很容易做到，这可能就是 Python 开发者大量使用它的原因。让我们定制 `Citizen` 类来创建一个（诺贝尔奖）`Winner` 类，添加几个额外的属性：

```
python
class Winner(Citizen):

    def __init__(self, name, country, category, year):
        super(Winner, self).__init__(name, country) ①
        self.category = category
```

```
python
self.year = year

def __str__(self):
    return 'Nobel winner %s from %s, category %s, year %s'\n    %(self.name, self.country, self.category,\n    str(self.year))

w = Winner('Albert E.', 'Switzerland', 'Physics', 1921)
w.print_details()
Out:
Nobel prize-winner Albert E. from Switzerland, category Physics,
year 1921
```

我们想要重用超类 `Citizen` 的 `__init__` 方法，使用这个 `Winner` 实例作为 `self`。

- `super` 方法从第一个参数沿继承树向上爬升一个分支，将第二个参数作为实例提供给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最佳文章是 Reginald Braithwaite 的 "OOP, JavaScript, and so-called Classes"。这句话很好地总结了类和原型之间的区别，是我所见过的最好的概括：

> 原型和类之间的区别类似于样板房和房屋蓝图之间的区别。

当你实例化 C++ 或 Python 类时，遵循的是蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从零开始构建一个崭新的、原始的类实例。

使用 JavaScript 原型时，你从一个有房间（方法）的样板房（对象）开始。如果你想要一个新的客厅，你可以直接用更好的颜色替换旧的。如果你想要一个新的温室，那就做个扩建。但与其用蓝图从零开始建造，你是在改编和扩展一个现有对象。

有了这些必要的理论，并提醒对象继承虽然有用但在数据可视化中并不常见，让我们看看示例 1-5 中的一个简单 JavaScript 原型对象。

#### *示例 1-5. 一个简单的 JavaScript 对象*

```
javascript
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
```

- 这个函数本质上是一个初始化器，由 `new` 运算符调用。

- `this` 是对函数*调用上下文*的隐式引用。目前，它的行为符合你的预期，尽管它看起来有点像 Python 的 `self`，但两者截然不同，正如我们将要看到的。

- 此处指定的方法将同时覆盖继承链上游的任何原型方法，并被从 `Citizen` 派生的任何对象继承。

- `new` 用于创建一个新对象，将其原型设置为 `Citizen` 构造函数的原型，然后在新对象上调用 `Citizen` 构造函数。

JavaScript 最近引入了一些[语法糖](https://en.wikipedia.org/wiki/Syntactic_sugar)，允许声明类。这本质上是用一种更熟悉的形式包装了基于对象的写法（参见[示例 1-5](https://example.com)），对于来自`Java`和`C#`等基于`class`的语言的程序员来说更加亲切。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并没有真正流行起来，在某种程度上被强调可重用组件的新框架所取代（例如 React、Vue、Svelte）。以下是我们如何实现[示例 1-5](https://example.com)中所示的*Citizen* `Object`：

```
javascript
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

### SELF 与 THIS

乍一看，很容易假设 Python 的`self`和 JavaScript 的`this`本质上是相同的，后者是前者的一种隐式版本，被提供给所有类实例方法。实际上，`this`和`self`有显著的不同。让我们用我们双语的`Citizen`类来演示。

Python 的`self`是一个提供给每个类方法的变量（你可以随意命名，但不建议这样做），代表类实例。但`this`是一个关键字，指的是调用该方法的对象。这个调用对象可能与方法的实例对象不同，JavaScript 提供了`call`、`bind`和`apply`函数方法来允许你利用这一特性。

让我们使用`call`方法来改变`print_details`方法的调用对象，从而改变该方法中用于获取公民姓名的`this`引用：

```
javascript
let groucho = new Citizen('Groucho M.', 'Freedonia');
let harpo = new Citizen('Harpo M.', 'Freedonia');

groucho.logDetails.call(harpo);
Out:
"Citizen Harpo M. from Freedonia"
```

因此，JavaScript 的`this`比 Python 的`self`是一个更具可塑性的代理，提供了更多的自由，但也带来了跟踪调用上下文的责任，如果你使用它，还要确保在创建对象时始终使用`new`。[^22]

我包含了[示例 1-5](https://example.com)，展示了 JavaScript 对象实例化中的`new`，因为你会经常遇到它的使用。但这种语法已经有点笨拙，当你尝试进行继承时会变得更加糟糕。Ecmascript 5 引入了`Object.create`方法，这是一种更好的创建对象和实现继承的方式。我建议在你自己的代码中使用它，但`new`可能会在一些第三方库中出现。

让我们使用`Object.create`来创建一个`Citizen`及其`Winner`继承者。需要强调的是，JavaScript 有很多方法可以实现这一点，但[示例 1-6](https://example.com)展示了我发现的最简洁的方式，也是我个人使用的模式。

*示例 1-6. 使用 Object.create 的原型继承*

```
javascript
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
```

Out:
Nobel winner Albert Einstein from Switzerland, category Physics, year 1921

Citizen 现在是一个对象而不是构造函数。可以将其视为任何新建筑（如 Winner）的基础房屋。

重申一下，原型继承在 JavaScript 数据可视化中并不常见，特别是像 D3 这样的重量级工具，它强调声明式和函数式模式，使用*原始*的未封装数据在网页上留下印记。

这个棘手的类/原型比较结束了关于基本语法差异的部分。现在让我们看看在 Python 和 JS 的数据可视化工作中常见的一些模式。

### 实践中的差异

JS 和 Python 之间的语法差异很重要，值得庆幸的是，它们的语法相似性超过了这些差异。命令式编程的核心内容——循环、条件、数据声明和操作——大致相同。在数据处理和可视化这个专门领域中更是如此，这两种语言的一等函数允许常见的惯用法。

以下是从数据可视化从业者的角度来看，在 Python 和 JavaScript 中常见的一些重要模式和惯用法的不完整列表。在可能的情况下，给出了两种语言之间的转换。

#### 方法链

一种常见的 JavaScript 惯用法是*方法链*，由其最流行的库 jQuery 推广，并在 D3 中大量使用。方法链涉及从其自身方法返回一个对象，以便对结果调用另一个方法，使用点符号：

```
let sel = d3.select('#viz')
    .attr('width', '600px')
    .attr('height', '400px')
    .style('background', 'lightgray');
```

`attr`方法返回调用它的 D3 选择，然后用于调用另一个`attr`方法。

方法链在 Python 中并不常见，Python 通常提倡每行一个语句，以保持简洁和可读性。

#### 枚举列表

通常，在遍历列表时跟踪项目的索引是很有用的。Python 为此提供了非常方便的内置`enumerate`函数：

```
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print('%d: %s'%(i, n))

Out:
0: Alice
1: Bob
2: Carol
```

JavaScript 的列表方法，如`forEach`以及函数式的`map`、`reduce`和`filter`，将迭代项及其索引提供给回调函数：

```
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});

Out:
0: Alice
1: Bob
2: Carol
```

#### 元组解包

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
# fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

如果你想忽略其中一个解包的变量，使用下划线：

```
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner
```

JavaScript 语言正在快速发展，最近获得了一些非常强大的[解构能力](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)。加上*展开运算符*（`...`），这使得一些非常简洁的数据操作成为可能：

```
javascript
let a, b, rem

[a, b] = [1, 2]
# swap variables
[a, b] = [b, a]
# using the spread-operator
[a, b, ...rem] = [1, 2, 3, 4, 5, 6,] # rem = [3, 4, 5, 6]
```

与 Python 不同，你仍然需要声明将要使用的任何变量。

### 集合

Python 最有用的"电池"之一是`collections`模块。这提供了一些专门的容器数据类型来增强 Python 的标准集合。它有`deque`，提供了一个类列表容器，可以在两端快速追加和弹出；`OrderedDict`，记住条目添加的顺序；`defaultdict`，提供了一个工厂函数来设置字典的默认值；以及用于计数可哈希对象的`Counter`容器，等等。我发现自己经常使用最后三个。以下是一些例子：

```
python
from collections import Counter, defaultdict, OrderedDict

items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F']

cntr = Counter(items)
print(cntr)
cntr['C'] -=1
print(cntr)
Out:
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
Counter({'A': 2, 'C': 2, 'F': 2, 'B': 1, 'E': 1})
```

```
python
d = defaultdict(int)

for item in items:
    d[item] += 1

d
Out:
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})
```

```
python
OrderedDict(sorted(d.items(), key=lambda i: i[1]))
Out:
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)])
```

1. 将字典默认值设置为整数，默认值为 0。
2. 如果项目键不存在，其值设置为默认值 0，然后加 1。
3. 获取字典`d`中的项目列表作为键值元组对，使用整数值排序，然后创建一个包含排序后列表的`OrderedDict`。
4. `OrderedDict`记住项目添加到其中的（排序后的）顺序。

你可以从[这里](https://docs.python.org/3/library/collections.html)获取有关`collections`模块的更多详细信息。

如果你想使用更传统的 JavaScript 库来复制 Python 的`collections`的一些功能，underscore（或其功能相同的替代品 lodash[^23]）是一个很好的起点。这些库提供了一些增强的函数式编程工具。让我们快速了解一下这个非常实用的工具。

### Underscore

Underscore 可能是继无处不在的 jQuery 之后最受欢迎的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了一系列函数式编程工具。使用 Underscore 最简单的方法是通过内容分发网络（CDN）远程加载它（这些加载会被浏览器缓存，使得常用库的加载非常高效），如下所示：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/
            underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 拥有大量有用的函数。例如，有一个 `countBy` 方法，其用途与我们刚才讨论的 Python `collections` 计数器相同：

```javascript
var items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items)
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

现在你明白为什么这个库叫 Underscore 了。

正如我们将要看到的，现代 JavaScript 中引入了原生的函数式方法（`map`、`reduce`、`filter`）和用于数组的 `forEach` 迭代器，这使得 Underscore 稍微不那么不可或缺了，但它仍然有一些很棒的工具来增强原生 JavaScript。通过一点链式调用，你可以生成极其简洁但功能强大的代码。Underscore 是我进入 JavaScript 函数式编程的敲门砖，其中的惯用法至今仍然令人着迷。你可以在这里查看 Underscore 的工具库[清单](https://underscorejs.org/)。

让我们看看 Underscore 在实际中的应用，处理一个更复杂的任务：

```javascript
journeys = [
  {period:'morning', times:[44, 34, 56, 31]},
  {period:'evening', times:[35, 33,]},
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

我们的早晨时间数组的数组（[[44, 34, 56, 31], [33...]]）需要被*扁平化*成一个单一的数字数组。

### 函数式数组方法与列表推导式

自从 Ecmascript 5 为 JavaScript 数组添加了函数式方法后，我发现自己使用 Underscore 的次数大大减少了。我想从那以后我就没用过传统的 `for` 循环了，考虑到 JavaScript `for` 循环的丑陋，这是一件非常好的事情。

一旦你习惯了函数式地处理数组，就很难考虑回到过去。结合 JavaScript 的匿名函数，它使得编程非常流畅且富有表现力。这也是一个方法链显得非常自然的领域。让我们看一个高度人为的例子：

```javascript
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 })
  .map(function(o){ return o * o})
  .reduce(function(total, current){return total + current});

console.log('Sum of the odd squares is ' + sum);
```

过滤列表以获取奇数（即，对模（%）2 操作返回 1）。
map 通过对每个成员应用一个函数来生成一个新列表（即，[1, 3, 5...] → [1, 9, 25...]）。
reduce 按顺序处理生成的映射列表，提供当前（在这种情况下是求和后的）值（total）和项目值（current）。默认情况下，第一个参数（total）的初始值为 0。

Python 强大的列表推导式可以轻松地模拟前面的例子：

```python
nums = range(10)

odd_squares = [x * x for x in nums if x%2]
sum(odd_squares)
Out:
165
```

Python 有一个方便的内置 range 函数，它也可以接受起始值、结束值和步长（例如，range(2, 8, 2) → [2, 4, 6]）。
if 条件测试 x 是否为奇数，任何通过此过滤器的数字都会被平方并插入列表中。
Python 还有一个内置且常用的 sum 语句。

> **提示**

Python 的列表推导式可以使用递归控制结构，例如对迭代的项目应用第二个 for/if 表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用它。即使是简单的列表推导式也不够直观，尽管它吸引了我们所有人内心深处的“精英黑客”，但你冒着创建难以理解的代码的风险。

Python 的列表推导式非常适合基本的过滤和映射。它们确实缺乏 JavaScript 匿名函数的便利性（匿名函数是功能齐全的，有自己的作用域、控制块、异常处理等），但也有反对使用匿名函数的论点。例如，它们不可重用，而且由于没有名称，使得跟踪异常和调试变得困难。请参阅此处了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，将用于设置 DOM 属性和属性的小型、一次性匿名函数替换为命名函数将过于繁琐，并且只会增加样板代码。

Python 确实有函数式 lambda 表达式，我们将在下一节中讨论，但为了在 Python 中进行完整的函数式处理（出于必要）和在 JavaScript 中进行最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方例子，命名函数是一种人为的安排——但请注意，它们增加了列表推导式的一眼可读性，随着函数变得越来越复杂，这一点变得越来越重要。

```python
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的人为安排也可以提高可读性并促进 DRY 代码：²⁴

```javascript
var isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

### 使用 Python Lambda 的 Map、Reduce 和 Filter

尽管 Python 缺乏匿名函数，但它确实有 *lambda*，它们是接受参数的无名表达式。虽然缺乏 JavaScript 匿名函数的所有花哨功能，但它们是 Python 函数式编程库的强大补充，特别是当与它的函数式方法结合使用时。

> **注意**
>
> Python 的函数式内置函数（`map`、`reduce`、`filter` 方法和 lambda 表达式）有着坎坷的过去。Python 的创建者想要将它们从语言中移除，这已不是什么秘密。反对的呼声导致它们被勉强保留下来。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。考虑到 JavaScript 强烈的函数式强调，它们是利用在该语言中获得的技能的好方法。

Python 的 lambda 接受多个参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数非常相似，只是精简到最基本的要素，并且具有隐式返回。以下示例展示了在函数式编程中使用的几个 lambda：

```python
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq)  # ①
Out:
165
```

这里，`reduce` 方法向 lambda 提供了两个参数，lambda 使用它们返回冒号后的表达式。①

### JavaScript 闭包与模块模式

JavaScript 中的一个关键概念是*闭包*，它本质上是一个嵌套函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后*保持存活*。闭包允许多种非常有用的编程模式，并且是该语言的一个常见特性。

让我们看看可能是闭包最常见的用法，也是我们已经在模块模式（示例 1-2）中看到过的用法：暴露有限的 API，同时能够访问本质上是私有的成员变量。

闭包的一个简单例子是这个小计数器：

```javascript
function Counter(inc) {
  let count = 0;
  let add = function() {  // ①
    count += inc;
    console.log('Current count: ' + count);
  }
  return add;
}

let inc2 = Counter(2);  // ②
inc2();  // ③
Out:
Current count: 2
```

### 这就是那个

你经常会看到的一个 JavaScript 技巧，是闭包和难以捉摸的 `this` 关键字共同作用的结果。如果你希望在子函数中引用外层作用域的 `this`，就必须使用一个代理，因为子函数的 `this` 会根据上下文进行绑定。惯例是使用 `that` 来指代 `this`。代码比解释更清晰：

```javascript
function outer(bar){
    this.bar = bar;
    var that = this;
    function inner(baz){
        this.baz = baz * that.bar; ①
        // ...
```

`that` 指的是外层函数的 `this`。

至此，我精选的这些在数据可视化工作中经常使用的模式和技巧就介绍完了。你无疑会形成自己的技巧库，但我希望这些能助你一臂之力。

### 速查表

作为一份便捷的参考指南，图 1-2 到 1-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

```javascript
<script src="lib/ vizUtils.js" >
</script>

(function(foolib){
... // 模块模式
}(window.foolib = window.foolib || {}));

 var foo; // 未定义的变量
var bar=20;

var foo = function(a, b){
  // 笨拙的默认值，在 ES6 中已修复！
  b = typeof b !== 'undefined' ? b : 10;
  var x = a%b;
...
  return result;
};
```

```python
import vizutils as viz
from vizutils import gblur

bar = 20

def foo(a, b=10):
    x = a%b
    ...
    return result
```

*重要的空白符！*

*图 1-2. 一些基本语法*

```javascript
var x = false;
var y = true;
var l = []

if(!x && y === x){...

if(l.length === 0){...
```

```python
x = False
y = True
l = []

if not x and y == x:

if l: ...
```

*图 1-3. 布尔值*

### JavaScript

### Python

驼峰命名法 vs 下划线命名法

```javascript
var studentData = [
    {'name': 'Bob',
     'scores':[68, 75, 56, 81]},
    {name: 'Alice',
     'scores':[75, 90, 64, 88]},
...];
```

```python
student_data = [
    {'name': 'Bob',
     'scores':[68, 75, 56, 81]},
    {'name': 'Alice',
     'scores':[75, 90, 64, 88]},
...]
```

匿名函数

```javascript
studentData.forEach(function(sdata){
    var av = sdata.scores
        .reduce(function(prev, current){
            return prev+current;
        },0) / sdata.scores.length;
    sdata.average = av;
```

```python
s_data = student_data
for data in s_data.items():
    av = sum(data['scores'])\n        /float(len(data['scores']))
    sdata['average'] = av
```

换行

一等函数方法

```javascript
console.log(sdata.name + " scored " +
  sdata.average);
```

```python
print("%s scored %d"%
  (sdata.name, sdata.average));
```

```javascript
while(i < 10){
...
}
```

```python
while i < 10:
    ...
```

```javascript
do {
...
}
while(i < 10);
```

```python
while True:
    if i >= 10:
        break
```

图 1-4. 循环与迭代

### JavaScript

### Python

```javascript
if(x === 'foo'){
  ...}
else if(x === 'bar'){
  ...}
else{
  ...}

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

```python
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

图 1-5. 条件语句

### JavaScript

### Python

```javascript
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

// 旧浏览器
for(key in d){
  if(d.hasOwnProperty(key){
    var item = d[key];

// 新的且更好的方式
Object.keys(d).forEach(key, i){
  var item = d[key];
```

```python
l = [1, 2, 3, 4]
l.append('foo') # [...4, 'foo']
l.pop() # 'foo', l=[..., 4]
l[1:3] # [2, 3]
l[-3:-1] # [2, 3]
l[0:4:2] # [1, 3] (步长为 2)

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

图 1-6. 容器

### JavaScript

### Python

```javascript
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

```python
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

*图 1-7. 类与原型*

## 总结

我希望本章已经表明，JavaScript 和 Python 有很多共同的语法，并且其中一种语言的大多数常见惯用法和模式都可以在另一种语言中轻松表达。编程的核心——迭代、条件语句和基本数据操作——在这两种语言中都很简单，函数的转换也很直接。如果你能胜任其中一种语言的编程，那么入门另一种语言的门槛就很低。这就是这些简单脚本语言的巨大魅力，它们有着许多共同的渊源。

我提供了一份我在数据可视化工作中经常使用的模式、技巧和惯用法列表。我确信这份列表有其独特性，但我已尽力涵盖那些显而易见的要点。

将此视为后续章节的部分教程和部分参考。此处未涵盖的内容将在引入时进行讨论。

1.  一个特别烦人的小陷阱是，虽然 Python 使用 `pop` 来移除列表项，但它使用 `append`——而不是 `push`——来添加项。JavaScript 使用 `push` 来添加项，而 `append` 用于连接数组。
2.  [node.js](https://nodejs.org/) 的兴起已将 JavaScript 扩展到了服务器端。
3.  随着 [TensorFlowJS](https://js.tensorflow.org/) 和 [DanfoJS](https://danfo.jsdata.org/)（一个基于 TensorFlow 的 JavaScript Pandas 类库）等库的出现，这种情况正在改变，但 JS 仍然远远落后于 Python、R 等语言。
4.  此版本基于 [Qt](https://www.qt.io/) GUI 库。
5.  代价是在服务器上运行一个 Python 解释器。
6.  必须通过 HTTP 在 Web 上交付 JS 脚本的限制是造成这种情况的主要原因。
7.  这意味着任何阻塞脚本加载的调用都发生在页面的 HTML 渲染之后。
8.  你可以通过使用 Ecmascript 5 的 `'use strict'` 指令来消除遗漏 `var` 的可能性。
9.  这是一件好事，原因在 [PEP 3105](https://peps.python.org/pep-3105/) 中有概述。
10. 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。
11. 软制表符与硬制表符的争论引发了争议，争论激烈但收效甚微。*PEP 8* 规定使用空格，这对我来说已经足够好了。
12. 可以是两个甚至三个空格，但这个数字在整个模块中必须保持一致。

13 JavaScript 使用 UTF-16 这一看似合理的假设，曾导致大量由 bug 引发的痛苦。有关有趣的分析，请参见[此处](#)。

14 Python 3 中对 Unicode 字符串的改动是一项重大变革。鉴于 Unicode 编解码常常令人困惑，值得花点时间阅读[相关介绍](#)。Python 2 使用的是字节字符串。

15 `parseInt` 的功能远不止四舍五入。例如，`parseInt(12.5px)` 会返回 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个 `radix` 参数，用于指定转换的进制基数。具体细节请参见[此处](#)。

16 由于 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（如常用的 64 位整数）可能导致整数不连续。更多信息请参见 [http://www.2ality.com/2012/07/large-integers.html](http://www.2ality.com/2012/07/large-integers.html)。

17 这使得遍历它们的属性比想象中要棘手一些。更多细节请参见[此处](#)。

18 好奇的读者可以在[此处](#)找到精彩的总结。

19 这是 JavaScript 完胜 Python 的一个领域，也让我们许多人希望在 Python 中也能拥有类似的功能。

20 随 Ecmascript 5 添加，适用于所有现代浏览器。

21 我曾向一位才华横溢的程序员朋友提及，我正面临向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这话很有道理，许多 JS 开发者确实通过*类式*的方式使用原型来提高生产力，同时绕过各种边缘情况。

22 这也是使用 Ecmascript 5 的 `'use strict;'` 指令的另一个原因，它能帮助发现此类错误。

23 出于性能考虑，这是我的个人选择。

24 不要重复自己（DRY）是一条可靠的编码准则。

25 现代 JavaScript 拥有真正的模块，可以导入和导出封装后的变量。使用这些模块会有一定开销，因为它们目前需要构建阶段才能在浏览器中使用。

## 第 2 章 使用 Python 读写数据

> **早期发行版读者须知**
>
> 通过早期发行版电子书，你可以在作者撰写过程中获得最原始的、未经编辑的内容——这样你就能在这些图书正式发布之前，提前掌握相关技术。
>
> 这将是最终成书的第三章。
>
> 如果你对本书内容和/或示例的改进有建议，或者发现本章存在缺失内容，请联系编辑 sevans@oreilly.com。

数据可视化人员的一项基本技能是能够灵活地处理数据。无论你的数据存储在 SQL 数据库、逗号分隔值（CSV）文件中，还是其他更特殊的形式中，你都应该能够熟练地读取数据、转换数据，并在需要时将其写入更便捷的格式。Python 的一大优势在于，它让这种数据操作变得异常简单。本章的重点是帮助你掌握数据可视化工具链中这一至关重要的环节。

本章兼具教程和参考的性质，后续章节会引用其中的部分内容。如果你已经熟悉 Python 数据读写的基础知识，可以挑选部分章节作为复习。

### 轻松上手

我还记得当初刚开始编程时（使用 C 等低级语言），数据操作是多么繁琐。文件的读写是样板代码、临时拼凑的解决方案等的恼人组合。从数据库读取数据同样困难，至于数据序列化，回忆起来仍然令人痛苦。发现 Python 就像呼吸到了新鲜空气。它虽然不是速度之王，但打开文件几乎简单到了极致：

```
file = open('data.txt')
```

那时，Python 让文件读写变得异常轻松，其强大的字符串处理功能也让解析文件中的数据同样简单。它甚至还有一个名为 Pickle 的惊人模块，几乎可以序列化任何 Python 对象。

此后多年，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准格式）同样轻松。还有一些与 SQL 数据库交互的优秀库，例如我强烈推荐的首选工具 SQLAlchemy。较新的 NoSQL 数据库也有很好的支持。Mongo 脚本语言以及 Python 的 pymongo 库（本章后面会演示）让与之交互变得相对轻松。

### 数据传递

演示关键数据存储库用法的最佳方式，是在它们之间传递单个数据包，边走边读写。这将让我们有机会看到数据可视化人员使用的关键数据格式和数据库的实际应用。

我们要传递的数据可能是网络可视化中最常用的形式：一个类字典对象的列表（见示例 2-1）。这个数据集以 JSON 形式传输到浏览器，正如我们将看到的，它可以轻松地从 Python 字典转换而来。

*示例 2-1. 目标数据对象列表*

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

我们将首先根据示例 2-1 所示的 Python 列表创建一个 CSV 文件，作为读取（打开）和写入系统文件的演示。

以下各节假设你在工作目录中有一个 data 子目录。你可以从 Python 解释器或文件中运行代码。

### 处理系统文件

在本节中，我们将根据 Python 字典列表（示例 2-1）创建一个 CSV 文件。通常，你会使用 csv 模块来完成这项工作，我们将在本节之后演示，因此这里只是展示 Python 文件操作的基础。

首先，让我们打开一个新文件，使用 w 作为第二个参数，表示我们将向其中写入数据。

```
f = open('data/nobel_winners.csv', 'w')
```

现在，我们将根据 nobel_winners 字典（示例 2-1）创建 CSV 文件：

```
cols = nobel_winners[0].keys() ①
cols = sorted(cols) ②
```

```
with open('data/nobel_winners.csv', 'w') as f:
    f.write(','.join(cols) + '\n')

for o in nobel_winners:
    row = [str(o[col]) for col in cols]
    f.write(','.join(row) + '\n')
```

- 1. 从第一个对象的键中获取数据列（即 `['category', 'name', ...]`）。
- 2. 按字母顺序对列进行排序。
- 3. 使用 Python 的 `with` 语句，确保在离开代码块或发生任何异常时关闭文件。
- 4. `join` 从字符串列表（此处为 `cols`）创建连接后的字符串，以初始字符串连接（即 "category,name,..."）。
- 5. 使用列键创建 `nobel_winners` 中对象的列表。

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
Physics,uche Dirac,British,male,1933
Chemistry,Marie Curie,Polish,female,1911
```

如前面的输出所示，我们的 CSV 文件格式正确。让我们使用 Python 内置的 `csv` 模块先读取它，然后以正确的方式创建 CSV 文件。

### CSV、TSV 及行列数据格式

逗号分隔值（CSV）或其制表符分隔的表亲（TSV）可能是最常见的基于文件的数据格式，作为数据可视化人员，这些通常是你将接收到的、用来施展魔法的形式。能够读写 CSV 文件及其各种古怪的

处理后的文本如下：

处理CSV文件是数据处理中的基础技能，Python的`csv`模块能够完成大部分繁重的工作。让我们通过读写`nobel_winners`数据来实践一下：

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

将我们的`nobel_winners`数据（参见示例2-1）写入CSV文件相当简单。`csv`模块有一个专用的`DictWriter`类，可以将我们的字典转换为CSV行。我们需要做的唯一显式簿记工作是使用字典的键作为字段（即“category, name, nationality, sex”）向CSV文件写入标题行：

```python
import csv

with open('data/nobel_winners.csv', 'w') as f:
    fieldnames = nobel_winners[0].keys()  # 1
    fieldnames = sorted(fieldnames)  # 2
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()  # 3
    for w in nobel_winners:
        writer.writerow(w)
```

1.  你需要明确告诉写入器使用哪些`fieldnames`（在本例中是`'category'`、`'name'`等键）。
2.  我们将按字母顺序排序CSV标题字段，以提高可读性。
3.  写入CSV文件的标题行（'category,name,...'）。

你读取CSV文件的频率可能比写入更高。让我们读回刚刚写入的*nobel_winners.csv*文件。

如果你只想将`csv`模块用作一个更优且适应性极强的文件行读取器，几行代码就能生成一个方便的迭代器，它能将CSV行作为字符串列表传递：

```python
with open('data/nobel_winners.csv') as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

输出：

```
['category', 'name', 'nationality', 'sex', 'year']
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Physics', 'Paul Dirac', 'British', 'male', '1933']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']
```

遍历`reader`对象，逐行读取文件内容。

请注意，数字是以字符串形式读取的。如果你想对它们进行数值操作，需要将任何数字列转换为相应的类型，在本例中是整数年份。

一种更方便的消费CSV数据的方式是将行转换为Python字典。这种*记录*形式也是我们用作转换目标的形式（一个`dict`的`list`）。`csv`模块有一个方便的`DictReader`正是为此目的而设计：

```python
import csv

with open('data/nobel_winners.csv') as f:
    reader = csv.DictReader(f)
    nobel_winners = list(reader)
```

```python
nobel_winners
```

输出：

```
[{'category': 'Physics', 'nationality': 'Swiss',
  'year': '1921', 'name': 'Albert Einstein', 'sex': 'male'},
 {'category': 'Physics', 'nationality': 'British',
  'year': '1933', 'name': 'Paul Dirac', 'sex': 'male'},
 {'category': 'Chemistry', 'nationality': 'Polish',
  'year': '1911', 'name': 'Marie Curie', 'sex': 'female'}]
```

将所有`reader`项插入一个列表。

如输出所示，我们只需要将`dict`的`year`属性转换为整数，就能使`nobel_winners`符合本章的目标数据（示例2-1），如下所示：

```python
for w in nobel_winners:
    w['year'] = int(w['year'])
```

`csv`读取器不会从文件中推断数据类型，而是将所有内容解释为字符串。Pandas，Python卓越的数据处理库，会尝试猜测数据列的正确类型，通常很成功。我们将在后面专门的Pandas章节中看到它的实际应用。

`csv`模块有一些有用的参数来帮助解析CSV家族的成员：

#### `dialect`

- 默认为`'excel'`；指定一组特定于方言的参数。
- `excel-tab`是有时使用的替代方案。

#### `delimiter`

- 文件通常是逗号分隔的，但它们也可以使用`|`、`:`或`'  '`代替。

#### `quotechar`

- 默认使用双引号，但你偶尔会发现使用`|`或`` ` ``代替。

你可以在[在线Python文档](https://docs.python.org/3/library/csv.html)中找到`csv`参数的完整列表。

现在我们已经成功使用`csv`模块写入和读取了目标数据，让我们将CSV派生的`nobel_winners`字典传递给`json`模块。

### JSON

在本节中，我们将使用Python的`json`模块来写入和读取我们的`nobel_winners`数据。让我们回顾一下我们正在使用的数据：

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

对于字符串、整数和浮点数等数据原语，Python字典可以很容易地保存（或*转储*，用JSON术语）到JSON文件中，使用`json`模块。`dump`方法接受一个Python容器和一个文件指针，将前者保存到后者：

```python
import json

with open('data/nobel_winners.json', 'w') as f:
    json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()
```

输出：

```
'[{"category": "Physics", "name": "Albert Einstein",
"sex": "male", "person_data": {"date of birth": "14th March
1879", "date of death": "18th April 1955"}, "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"sex": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "sex":
"female"}]'
```

读取（或加载）JSON文件同样简单。我们只需将打开的JSON文件传递给`json`模块的`load`方法：

```python
import json

with open('data/nobel_winners.json') as f:
    nobel_winners = json.load(f)

nobel_winners
```

输出：

```
[{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921},
...
```

请注意，与我们的CSV文件转换不同，年份列的整数类型被保留了。

`json`模块有`loads`和`dumps`方法，它们是文件访问方法的对应物，用于将JSON字符串加载到Python容器中，以及将Python容器转储为JSON字符串。

#### 处理日期和时间

尝试将`datetime`对象转储到`json`会产生`TypeError`：

```python
from datetime import datetime

json.dumps(datetime.now())
```

输出：

```
...
TypeError: datetime.datetime(2021, 9, 13, 10, 25, 52, 586792)
is not JSON serializable
```

在序列化字符串或数字等简单数据类型时，默认的`json`编码器和解码器是没问题的。但对于日期等更专业的数据，你需要自己进行编码和解码。这并不像听起来那么难，并且很快就会成为常规操作。让我们首先看看如何将Python的`datetimes`编码为合理的JSON字符串。

编码包含`datetimes`的Python数据的最简单方法是创建一个自定义编码器，如示例2-2所示，该编码器作为`cls`参数提供给`json.dumps`方法。此编码器依次应用于数据中的每个对象，并将日期或日期时间转换为其ISO格式字符串（参见“处理日期、时间和复杂数据”）。

*示例2-2. 将Python datetime编码为JSON*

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

1.  子类化JSONEncoder以创建自定义的日期处理编码器。
2.  测试是否为datetime对象，如果是，则返回任何日期或日期时间的isoformat（例如，2021-11-16T16:41:14.650802）。
3.  使用cls参数设置自定义日期编码器。

让我们看看我们新的dumps方法如何处理一些datetime数据：

```python
now_str = dumps({'time': datetime.datetime.now()})
now_str
```

输出：

```
'{"time": "2021-11-16T16:41:14.650802"}'
```

time字段被正确转换为ISO格式字符串，可以解码为JavaScript Date对象（参见“处理日期、时间和复杂数据”中的演示）。

虽然你可以编写一个通用的解码器来处理任意JSON文件中的日期字符串，但这可能并不明智。日期字符串的种类如此繁多且奇特，这项工作最好在已知数据集上手动完成。

古老的strptime方法，是datetime.datetime包的一部分，非常适合将已知格式的时间字符串转换为Python datetime实例：

```python
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S')

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```

### SQL

要与SQL数据库交互，SQLAlchemy是最流行且在我看来是最好的Python库。如果速度和效率是关键问题，它允许你使用原始SQL指令，同时也提供了一个强大的对象关系映射（ORM），让你可以使用高级、Python风格的API来操作SQL表，本质上将它们视为Python类。

使用SQL读写数据，同时允许用户将数据视为Python容器，这是一个复杂的过程。尽管SQLAlchemy比底层SQL引擎用户友好得多，但它仍然是一个相当复杂的库。我将在这里介绍基础知识，以我们的数据为目标，但鼓励你花点时间阅读[SQLAlchemy](https://www.sqlalchemy.org/)上一些相当优秀的文档。让我们回顾一下我们打算写入和读取的`nobel_winners`数据集：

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

让我们首先使用SQLAlchemy将目标数据写入SQLite文件，从创建数据库引擎开始。

#### 创建数据库引擎

启动SQLAlchemy会话时，你需要做的第一件事是创建一个数据库引擎。这个引擎将与相关数据库建立连接，并执行SQLAlchemy生成的通用SQL指令和返回数据所需的任何转换。

几乎每种流行的数据库都有对应的引擎，还有一个*内存*选项，它将数据库保存在RAM中，允许快速访问用于测试。³ 这些引擎的伟大之处在于它们是可互换的，这意味着你可以使用方便的基于文件的SQLite数据库进行开发，然后在生产环境中通过更改单个配置字符串切换到更工业化的数据库，如Postgresql。查看[SQLAlchemy](https://www.sqlalchemy.org/)获取可用引擎的完整列表。

指定数据库URL的格式是：

```
dialect+driver://username:password@host:port/database
```

因此，要连接到在本地主机上运行的`'nobel_winners'` MySQL数据库，需要类似以下的代码。请注意，`create_engine`此时实际上并不执行任何SQL请求，而只是为此设置框架。⁴

```python
engine = create_engine(
    'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用基于文件的SQLite数据库，将`echo`参数设置为`True`，这将输出SQLAlchemy生成的任何SQL指令。注意冒号后使用了三个反斜杠：

```python
from sqlalchemy import create_engine

engine = create_engine(
    'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy提供了多种与数据库交互的方式，但我建议使用更新的声明式风格，除非有充分的理由选择更底层和更细粒度的方式。本质上，使用声明式映射，你从一个基类派生你的Python SQL表类，SQLAlchemy会内省它们的结构和关系。更多详情请参阅[SQLAlchemy](https://www.sqlalchemy.org/)。

#### 定义数据库表

我们首先使用`declarative_base`创建一个`Base`类。这个基类将用于创建表类，SQLAlchemy将从这些表类创建数据库的表模式。你可以使用这些表类以相当Python化的方式与数据库交互：

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数SQL库要求你正式定义表模式。这与MongoDB等无模式的NoSQL变体形成对比。我们将在本章后面介绍Dataset库，它支持无模式SQL。

使用这个`Base`，我们定义各种表——在我们的例子中，是一个单独的`Winner`表。示例2-3展示了如何派生`Base`并使用SQLAlchemy的数据类型来定义表模式。注意`__tablename__`成员，它将用于命名SQL表并作为检索它的关键字，以及可选的自定义`__repr__`方法，它将在打印表行时使用。

##### 示例2-3. 定义SQL数据库表

```python
from sqlalchemy import Column, Integer, String, Enum
# ...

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
            %(self.name, self.category, self.year)
```

在示例2-3中声明了我们的Base子类后，我们将其`metadata`的`create_all`方法提供给我们的数据库引擎以创建数据库。⁵ 因为我们在创建引擎时将`echo`参数设置为`True`，我们可以从命令行看到SQLAlchemy生成的SQL指令：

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
) ...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

有了我们新的`winners`表，我们可以开始向其中添加获奖者实例。

#### 使用会话添加实例

现在我们已经创建了数据库，我们需要一个会话来交互：

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用我们的`Winner`类来创建实例和表行，并将它们添加到会话中：

```python
albert = Winner(**nobel_winners[0])  # 1
session.add(albert)
session.new  # 2
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics', year='1921')>])
```

1. Python方便的`**`运算符将我们的第一个`nobel_winners`成员解包为键值对：(`name='Albert Einstein'`, `category='Physics'`)。
2. `new`是已添加到此会话的所有项目的集合。

请注意，所有数据库插入和删除都在Python中进行。只有当我们使用`commit`方法时，数据库才会被更改。

> **提示**
>
> 尽可能少地使用提交，让SQLAlchemy在幕后施展其魔力。当你提交时，你的各种数据库操作应该由SQLAlchemy总结并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你应该尽可能限制它，充分利用SQLAlchemy的记账能力。

如`new`方法所示，我们已将一个`Winner`添加到会话中。我们可以使用`expunge`移除该对象，留下一个空的`IdentitySet`：

```python
session.expunge(albert)
session.new

Out:

IdentitySet([])
```

1. 从会话中移除实例（有一个`expunge_all`方法可以移除所有添加到会话的新对象）。

此时，尚未发生任何数据库插入或删除。让我们将`nobel_winners`列表的所有成员添加到会话中并提交到数据库：

```python
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()

Out:

INFO:sqlalchemy.engine.base.Engine:BEGIN (implicit)
...
INFO:sqlalchemy.engine.base.Engine:INSERT INTO winners (name,
```

`strptime`尝试使用各种指令（如`%Y`（带世纪的年份）和`%H`（零填充的小时））将时间字符串与格式字符串匹配。如果成功，它会创建一个Python `datetime`实例。有关可用指令的完整列表，请参阅[Python文档](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)。

如果`strptime`接收到的时间字符串与其格式不匹配，它会抛出一个方便的`ValueError`：

```python
dt = datetime.strptime('1/2/2021 12:32:11', '%Y/%m/%d %H:%M:%S')

ValueError                 Traceback (most recent call last)
<ipython-input-111-af657749a9fe> in <module>()
----> 1 dt = datetime.strptime('1/2/2021 12:32:11',
      '%Y/%m/%d %H:%M:%S')
...
ValueError: time data '1/2/2021 12:32:11' does not match
             format '%Y/%m/%d %H:%M:%S'
```

因此，要将已知格式的日期字段转换为字典数据列表中的`datetime`，你可以这样做：

```python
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

现在我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从SQL和NoSQL数据库读取数据以及将数据写入其中。

### 查询数据库

要访问数据，你需要使用 `session` 的 `query` 方法，其结果可以进行过滤、分组和交集操作，从而实现*标准 SQL 数据检索的全部功能*。你可以在 SQLAlchemy 文档中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

首先，让我们统计获奖者表中的行数：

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
[<Winner(name='Albert Einstein', category='Physics', year='1921')>]
```

`filter_by` 使用关键字表达式；其 SQL 表达式对应物是 `filter`——例如，`filter(Winner.nationality == Swiss)`。

现在，让我们获取所有非瑞士籍的物理学获奖者：

```
result = session.query(Winner).filter(
    Winner.category == 'Physics',
    Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是根据 ID 号获取一行的方法：

```
session.query(Winner).get(3)
Out:
<Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

现在，让我们按年份排序检索获奖者：

```
res = session.query(Winner).order_by('year')
list(res)
Out:
[<Winner(name='Marie Curie', category='Chemistry', year='1911')>,
 <Winner(name='Albert Einstein', category='Physics', year='1921')>,
 <Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

要重建目标列表，需要稍作努力，将我们 session 查询返回的 Winner 对象转换为 Python 字典。让我们编写一个小函数，从 SQLAlchemy 类创建一个字典。我们将使用一点表自省来获取列标签（参见示例 2-4）。

#### 示例 2-4. 将 SQLAlchemy 实例转换为字典

```
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns:
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id')
```

访问实例的表类以获取列对象列表。
如果 delete_id 为 true，则移除 SQL 主 ID 字段。

我们可以使用示例 2-4 来重建我们的 nobel_winners 目标列表：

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
IdentitySet([<Winner(name='Marie Curie', category='Chemistry', year='1911')>])
```

获取玛丽·居里，国籍为波兰。
dirty 显示任何尚未提交到数据库的已更改实例。

让我们提交玛丽的更改，并检查她的国籍是否已从波兰更改为法国：

```
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:UPDATE winners SET nationality=? WHERE winners.id = ?
INFO:sqlalchemy.engine.base.Engine:('French', 3)
...

session.dirty
Out:
IdentitySet([])

session.query(Winner).get(3).nationality
Out:
'French'
```

除了更新数据库行，你还可以删除查询的结果：

```
session.query(Winner).filter_by(name='Albert Einstein').delete()
Out:
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1
```

```
list(session.query(Winner))
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry', year='1911')>]
```

如果需要，你也可以使用声明式类的 `__table__` 属性删除整个表：

```
Winner.__table__.drop(engine)
```

在本节中，我们处理的是单个 winners 表，没有任何外键或与其他表的关系，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时，提供了与使用隐式连接进行基本查询相同级别的便利性，方法是向 `query` 方法提供多个表类或显式使用查询的 `join` 方法。更多详情请查看 SQLAlchemy 文档中的示例。

### 使用 Dataset 更轻松地处理 SQL

我最近发现自己经常使用的一个库是 Dataset，这是一个旨在使处理 SQL 数据库比现有的强大工具（如 SQLAlchemy）更简单、更 Pythonic 的模块。⁶ Dataset 试图提供与使用无模式 NoSQL 数据库（如 MongoDB）时相同的便利程度，通过移除许多传统库所要求的正式样板，例如模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并可以利用这个一流库的强大功能、健壮性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自示例 2-1）。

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

> **提示**

对于数据处理者来说，最有用的 Python "内置电池"之一是 `collections`，Dataset 的 `OrderedDict` 就来自这里。`defaultdict` 和 `Counter` 类特别有用。查看 [Python 文档](https://docs.python.org/3/library/collections.html) 了解可用内容。

让我们使用 `Dataset` 重新创建我们的获奖者表，首先删除现有的表：

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
Out:
[]
```

要重新创建我们删除的获奖者表，我们不需要像 SQLAlchemy 那样定义模式（参见“定义数据库表”）。Dataset 将从我们添加的数据中推断出模式，隐式完成所有 SQL 创建。这是在使用基于集合的 NoSQL 数据库时习惯的那种便利。让我们使用我们的 `nobel_winners` 数据集（示例 2-1）来插入一些获奖者字典。我们使用数据库事务和 `with` 语句来高效地插入我们的对象，然后提交它们。⁷

```
with db as tx:
    tx['winners'].insert_many(nobel_winners)
```

- 使用 `with` 语句来保证事务 `tx` 被提交到数据库。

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

Dataset 非常适合基本的基于 SQL 的工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你通过 `query` 方法深入到 SQLAlchemy 的核心 API。

既然我们已经介绍了使用 SQL 数据库的基础知识，现在让我们看看 Python 如何让使用最流行的 NoSQL 数据库变得同样轻松。

### MongoDB

像 MongoDB 这样的以文档为中心的数据存储为数据处理者提供了极大的便利。与所有工具一样，NoSQL 数据库也有其适用和不适用的场景。如果你的数据已经过精炼和处理，并且不预计需要基于优化表连接的 SQL 强大查询语言，那么 MongoDB 最初可能会证明更容易使用。MongoDB 特别适合网络数据可视化，因为它使用二进制 JSON (BSON) 作为其数据格式。作为 JSON 的扩展，BSON 可以处理二进制数据和 `datetime` 对象，并且与 JavaScript 配合得非常好。

让我们回顾一下我们打算写入和读取的目标数据集：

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

用 Python 创建一个 MongoDB 集合只需要几行代码：

```python
from pymongo import MongoClient

client = MongoClient()  # 1
db = client.nobel_prize  # 2
coll = db.winners  # 3
```

1. 创建一个 Mongo 客户端，使用默认的主机和端口。
2. 创建或访问 `nobel_prize` 数据库。
3. 如果 *winners* 集合存在，这将检索它；否则（如我们的案例），它将创建它。

#### 使用常量访问 MongoDB

使用 Python 访问和创建 MongoDB 数据库涉及相同的操作，使用点表示法和方括号键访问：

```python
db = client.nobel_prize
db = client['nobel_prize']
```

这一切都非常方便，但这意味着一个拼写错误，例如 `noble_prize`，可能会创建一个不需要的数据库，并导致未来的操作无法更新正确的数据库。因此，我建议使用常量字符串来访问你的 MongoDB 数据库和集合：

```python
DB_NOBEL_PRIZE = 'nobel_prize'
COLL_WINNERS = 'winners'

db = client[DB_NOBEL_PRIZE]
coll = db[COLL_WINNERS]
```

MongoDB 数据库默认在本地主机端口 27017 上运行，但也可能位于网络上的任何位置。它们还接受可选的用户名和密码。**示例 2-5** 展示了如何创建一个简单的实用函数来访问我们的数据库，并带有标准默认值。

##### *示例 2-5. 访问 MongoDB 数据库*

```python
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost', 
                       port=27017, username=None, password=None):
    """ Get named database from MongoDB with/out authentication """
    # make Mongo connection with/out authentication
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s'% \
            (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)
```

我们在 MongoDB URI（统一资源标识符）中指定数据库名称，因为用户可能没有该数据库的通用权限。

我们现在可以创建一个诺贝尔奖数据库并添加我们的目标数据集（示例 2-1）。让我们首先使用字符串常量访问来获取一个 winners 集合：

```python
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

插入我们的诺贝尔奖数据集就变得非常简单：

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
```

生成的 ObjectId 数组可用于未来的检索，但 MongoDB 已经在我们的 nobel_winners 列表上留下了它的印记，添加了一个隐藏的 id 属性。⁸

#### 提示

MongoDB 的 ObjectId 具有相当多的隐藏功能，远不止是一个简单的随机标识符。例如，你可以获取 ObjectId 的生成时间，这为你提供了一个方便的时间戳：

```python
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

在 [MongoDB BSON 文档](https://docs.mongodb.com/manual/reference/bson-types/) 中查找完整详情。

既然我们已经在 winners 集合中有一些项目，MongoDB 使得查找它们变得非常容易，其 find 方法接受一个字典查询：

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

有许多特殊的美元符号前缀运算符，允许进行复杂的查询。让我们使用 $gt（大于）运算符查找 1930 年之后的所有获奖者：

```python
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

你可以在 [MongoDB 文档](https://docs.mongodb.com/) 中找到可用查询表达式的完整列表。

作为最后的测试，让我们将我们新的 *winners* 集合转回一个 Python 字典列表。我们将为此任务创建一个实用函数：

```python
def mongo_coll_to_dicts(dbname='test', collname='test',
                        query={}, del_id=True, **kw):

    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))

    if del_id:
        for r in res:
            r.pop('_id')

    return res
```

一个空的 `query` 字典 `{}` 将查找集合中的所有文档。

`del_id` 是一个标志，默认情况下从项目中移除 MongoDB 的 `ObjectId`。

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

MongoDB 的无模式数据库非常适合在个人工作或小团队中进行快速原型设计。特别是在大型代码库中，可能会出现一个点，此时正式的模式成为有用的参考和健全性检查；当你选择数据模型时，文档形式易于适应是一个额外的好处。能够将 Python 字典作为查询传递给 PyMongo 以及访问客户端生成的 `ObjectId` 是另外一些便利。

我们现在已将 **示例 2-1** 中的 `nobel_winners` 数据通过了所有必需的文件格式和数据库。在总结之前，让我们考虑处理日期和时间的特殊情况。

### 处理日期、时间和复杂数据

能够舒适地处理日期和时间是数据可视化工作的基础，但也可能相当棘手。有许多方法可以将日期或日期时间表示为字符串，每种方法都需要单独的编码或解码。因此，在你自己的工作中最好确定一种格式，并鼓励其他人也这样做。我建议使用 **国际标准化组织 (ISO) 8601 时间格式** 作为日期和时间的字符串表示，并使用 **协调世界时 (UTC)** 形式。[9] 这里有几个 ISO 8601 日期和日期时间字符串的示例：

| 格式 | 说明 |
| :--- | :--- |
| 2021-09-23 | 一个日期（Python/C 格式代码 `'%Y-%m-%d'`） |
| 2021-09-23T16:32:35Z | 一个 UTC（时间后的 *Z*）日期和时间（`'%H:%M:%S'`） |
| 2021-09-23T16:32+02:00 | 一个正两小时（+02:00）的 UTC 偏移量（例如，中欧时间） |

注意准备好处理不同时区的重要性。这些时区并不总是在经线上（参见 [维基百科的时区条目](https://en.wikipedia.org/wiki/Time_zone)），通常获得准确时间的最佳方法是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也很容易使用。作为网络数据可视化者，我们主要关注的是创建一个字符串表示，该表示可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们取一个 Python `datetime` 形式的日期和时间，将其转换为字符串，然后看看该字符串如何被 JavaScript 使用。

首先我们生成我们的 Python `datetime`：

```python
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

然后可以将此字符串保存到 JSON 或 CSV，由 JavaScript 读取，并用于创建一个 `Date` 对象：

```javascript
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以通过 `toISOString` 方法将日期时间转换回 ISO 8601 字符串形式：

```
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python 中。

如果你知道处理的是 ISO 格式的时间字符串，Python 的 `dateutil` 模块应该能胜任。^[ 脚注 10 ] 但你可能还是想对结果进行合理性检查：

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000, tzinfo=tzutc())
```

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，因为后者处理的是毫秒，而不是微秒。这在任何数据可视化工作中都不太可能成为问题，但最好记住这一点，以防出现一些奇怪的时间错误。

## 总结

本章旨在让你能够熟练使用 Python 在数据可视化者可能遇到的各种文件格式和数据库之间移动数据。有效且高效地使用数据库是一项需要时间学习的技能，但现在你应该对大多数数据可视化用例的基本读写操作感到得心应手了。

既然我们已经为数据可视化工具链提供了至关重要的润滑剂，让我们来掌握后续章节所需的基本 Web 开发技能。

- 1. 我建议使用 JSON 而不是 CSV 作为首选数据格式。
- 2. Python 模块 `dateutil` 有一个解析器，可以合理地解析大多数日期和时间，这可能是一个很好的基础。
- 3. 需要注意的是，为测试和生产使用不同的数据库配置可能是个坏主意。
- 4. 关于此 *延迟初始化* 的详细信息，请参阅 [SQLAlchemy](https://www.sqlalchemy.org/)。
- 5. 这假设数据库尚不存在。如果存在，`Base...

## 第 3 章 使用 Python 从网络获取数据

> **致早期读者的说明**

通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第五章。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的内容，请通过 sevans@oreilly.com 联系编辑。

数据可视化者技能组合的一个基本部分是获取尽可能干净的正确数据集。有时你会得到一个干净、整洁的数据集进行分析，但通常你会被要求查找数据和/或清理提供的数据。

而且如今，获取数据通常涉及从网络获取。有多种方法可以做到这一点，Python 提供了一些很棒的库，使数据获取变得容易。

从网络获取数据的主要方式有：

- 通过 HTTP 获取原始数据文件，格式为公认的数据格式（例如 JSON 或 CSV）
- 使用专用 API 获取数据
- 通过 HTTP 获取网页并在本地解析所需数据来抓取数据

本章将依次处理这些方法，但首先让我们熟悉一下最好的 Python HTTP 库：`requests`。

### 使用 requests 库获取网络数据

正如我们在 [待添加链接] 中看到的，Web 浏览器用于构建网页的文件是通过超文本传输协议（HTTP）传输的，该协议最初由 [Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee) 开发。获取网络内容以解析数据涉及发出 HTTP 请求。

处理 HTTP 请求是任何通用语言的重要组成部分，但过去用 Python 获取网页是一件相当麻烦的事情。老牌的 `urllib2` 库并不友好，API 非常笨重。Kennith Reitz 的 `requests` 改变了这一点，使 HTTP 变得相对轻松，并迅速成为首选的 Python HTTP 库。

`requests` 不是 Python 标准库¹ 的一部分，但它是 [Anaconda 包](https://www.anaconda.com/) 的一部分（参见 [待添加链接]）。如果你不使用 Anaconda，以下 `pip` 命令应该可以完成任务：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的是 2.7.9 之前的 Python 版本（我强烈建议尽可能使用 Python 3+），那么使用 `requests` 可能会产生一些 [安全套接层 (SSL)](https://en.wikipedia.org/wiki/Transport_Layer_Security) 警告。升级到较新的 SSL 库应该可以解决这个问题：²

```
$ pip install --upgrade ndg-httpsclient
```

现在你已经安装了 `requests`，就可以执行本章开头提到的第一个任务，从网络上获取一些原始数据文件了。

### 使用 requests 获取数据文件

Python 解释器会话是测试 `requests` 功能的好方法，所以找一个友好的本地命令行，启动 IPython，并导入 `requests`：

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用该库下载一个维基百科页面。我们使用 `requests` 库的 `get` 方法获取页面，并按照惯例将结果赋值给一个 `response` 对象。

```
response = requests.get("https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的 `dir` 方法获取 `response` 对象的属性列表：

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

这些属性大多不言自明，共同提供了有关生成的 HTTP 响应的大量信息。通常你会使用其中一小部分属性。首先，让我们检查响应的状态：

```
response.status_code
Out: 200
```

正如所有优秀的 Web 开发者所知，200 是 [HTTP 状态码](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 中的 OK，表示事务成功。除了 200，最常见的代码是：

- **401 (Unauthorized)**
  - 尝试未经授权的访问
- **400 (Bad Request)**
  - 尝试错误地访问 Web 服务器
- **403 (Forbidden)**
  - 类似于 401，但没有提供登录机会
- **404 (Not Found)**
  - 尝试访问不存在的网页
- **500 (Internal Server Error)**
  - 通用的、涵盖所有情况的错误

因此，例如，如果我们在请求中拼写错误，要求查看 `SNoble_Prize` 页面，我们会得到 404 (Not Found) 错误：

```
not_found_response = requests.get("http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

对于拼写正确的请求返回的 200 OK 响应，让我们查看一些返回的信息。使用 `headers` 属性可以快速概览：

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

既然我们知道返回的是文本，我们可以使用响应的 `text` 属性查看内容：

```
response.text
Out: u'<!DOCTYPE html>\n<html lang="en"
dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
/>\n<title>Nobel Prize - Wikipedia, the free
encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在 ["抓取数据"](#) 中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

`requests` 可以是将网络数据获取到你的程序或 Python 会话中的便捷方式。例如，我们可以从庞大的 [美国政府目录](#) 中抓取一个数据集，该目录通常提供多种文件格式（例如 JSON 或 CSV）的选择。随机选择一个，这是来自 2006-2010 年关于食品负担能力研究的数据，采用 JSON 格式。请注意，我们检查了它是否已正确获取，`status_code` 为 `200`：

### 使用 Python 消费 Web API 数据

如果你需要的数据文件不在网上，很可能有一个应用程序编程接口（API）在提供你所需的数据。使用它将涉及向相应的服务器发出请求，以固定格式或你在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些罕见的格式。对于 JavaScript 数据可视化工具而言，JavaScript 对象表示法（JSON）显然是首选（参见[待补充链接]）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，存在于 Web 上的三种主要 API 类型之间在架构上曾有过一场小小的战争：

- *REST*：REpresentational State Transfer（表述性状态转移）的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如 */user/kyran*）的组合来访问、创建和修改数据。
- *XML-RPC*：一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。
- *SOAP*：Simple Object Access Protocol（简单对象访问协议）的缩写，使用 XML 和 HTTP。

这场战斗似乎正以 **RESTful API** 的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见[待补充链接]）之外，这里的一些标准化使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。

大多数对远程数据的访问和操作可以用首字母缩略词 CRUD（创建、检索、更新、删除）来概括，该词最初用于描述关系数据库中实现的所有主要功能。HTTP 提供了与 CRUD 对应的 POST、GET、PUT 和 DELETE 动词，而 REST 抽象则建立在对这些动词的使用之上，作用于[统一资源标识符（URI）](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)。

关于什么是和什么不是正确的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如 *http://example.com/api/items/2*）应包含执行 CRUD 操作所需的所有信息。特定操作（例如 GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它们将有状态信息放在请求头的元数据中。可以将 URI 想象为数据的虚拟地址，而 CRUD 则是你能对它执行的所有操作。

作为热衷于获取一些有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是 GET，接下来的示例将重点介绍如何使用各种知名的 Web API 获取数据。希望会显现出一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束对 RESTful API 的形式是一个很好的限制，但主题上仍然存在许多变体。

#### 使用 requests 消费 RESTful Web API

`requests` 基于主要的 HTTP 请求动词提供了相当多的功能。要获得很好的概述，请参阅 [requests 快速入门](https://requests.readthedocs.io/en/latest/user/quickstart/)。为了获取数据，你几乎只会使用 GET 和 POST，其中 GET 是使用最广泛的动词。POST 允许你在请求中模拟 Web 表单，包括登录详情、字段值等。在那些你需要驱动一个带有许多选项选择器的 Web 表单的场合，`requests` 使得使用 POST 进行自动化变得容易。GET 涵盖了几乎所有其他内容，包括无处不在的 [RESTful API](https://en.wikipedia.org/wiki/Representational_state_transfer)，它们提供了 Web 上越来越多的格式良好的数据。

### 世界银行的气候变化 API

世界银行提供来自全面气候模型的全球气候建模数据。这些规范数据集可以从一个免费提供的 RESTful API 中检索。让我们看看如何使用 Python 和 `requests` 使这个过程更用户友好，并检查格式良好的请求。

API 的主要文档可以在这里找到 [here](http://data.worldbank.org/developers/climate-data-api)。我们感兴趣的是获取特定国家的数据，因此首先要注意的是所有此类 API 调用都将具有此根 URL：

```python
CLIMATE_API_URL = "http://climatedataapi.worldbank.org/climateweb/rest/v1/country/"
```

数据类型使用稍微令人困惑的代码提供。让我们使用 Python 字典来翻译它们，使其更用户友好：

```python
TYPES = {'monthly':'mavg', 'yearly': 'annualavg',
         'monthly_change': 'manom', 'yearly_change': 'annualanom'}
```

我们将对可用的变量做同样的事情：

```python
VARS = {'rainfall': 'pr', 'temp': 'tas'}
```

有效的起始年份数量有限，间隔为二十年。让我们将它们存储在一个列表中以进行验证：

```python
VALID_START_YEARS = [1920, 1940, 1960, 1980, 2020, 2040, 2060, 2080]
```

最后，我们将对有效的数据类型扩展做同样的事情，并为我们感兴趣的主要模型提供一些更友好的键：

```python
VALID_EXTS = ['json', 'csv', 'xml']
MODELS = {'BCM2': 'bccr_bcm2_0', 'CSIRO': 'csiro_mk3_5',
          'UKMOCM': 'ukmo_hadcm3', 'UKMOGEM': 'ukmo_hadgem1'}
```

有了这些定义，我们可以构建一个函数，该函数将接受一组 API 变量并返回请求的数据，假设请求是有效的。`get_climate_data` 由以下参数定义：

```python
def get_climate_data(country='USA', typ='monthly', var='temp',
                     start=2020, model='BCM2', ext='json'):
```

`get_climate_data` 首先检查变量是否有效。如果无效，则引发 Python `Exception`：

```python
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

如果变量有效，我们可以构建请求 URL，将格式化的字符串附加到 API 的根 URL。然后我们使用 `requests` 从 API 获取响应：

```python
url = CLIMATE_API_URL + \
f'/{TYPES[typ]}/{VARS[var]}/{start}/{start+19}/{country}.{ext}'
response = requests.get(url)
```

再检查一次以确保此请求成功：

```python
if not response.status_code == 200:
    raise Exception('Request failed with status code '
    + str(response.status_code))
```

最后，我们过滤结果 `json` 数据数组（每个模型类型一个字典）以获取请求的模型类型并返回结果：

```python
data = {}
for model_data in response.json():
    if model_data['gcm'] == MODELS[model]:
        data = model_data
        break

return data
```

我们现在可以使用我们的辅助函数来检索感兴趣的具体数据。例如，要查找澳大利亚 *https://www.csiro.au/* CSIRO 研究所预测的中国 2020-2039 年期间的年平均气温：

```python
get_climate_data(typ='yearly', start=2020, country="CHN",
                 model='CSIRO')
```

```
url: http://climatedataapi.worldbank.org/climateweb/rest/v1/
    country/annualavg/tas/2020/2039/CHN.json
```

```
Out:
{'scenario': 'a2',
 'gcm': 'csiro_mk3_5',
 'variable': 'tas',
 'fromYear': 2020,
 'toYear': 2039,
 'annualData': [8.869213305023123]}
```

我们可以使用我们的 API 调用函数进行一些数据可视化草图。我们将使用 Matplotlib 的 Pyplot 模块来演示印度预测的月平均气温在 1980-1999 年与 2020-2039 年之间的差异。首先，我们将获取必要的数据并将其存储在几个变量中：

```python
ind_1980 = get_climate_data(typ='monthly', start=1980,
                            country="IND", model='UKMOCM')
```

### 获取诺贝尔数据可视化所需的国家数据

在使用我们的工具链构建诺贝尔奖可视化项目时，一些国家统计数据会非常有用。人口规模、三字母国际代码（例如 GDR、USA）以及地理中心位置，在可视化国际奖项及其分布时都可能派上用场。REST countries 是一个便捷的 RESTful 网络资源，提供各种国际统计数据。让我们用它来获取一些数据。

对 REST countries 的请求采用以下形式：

```
https://restcountries.eu/rest/v1/<field>/<name>?<params>
```

与 OECD API（参见[待添加链接]）一样，我们可以编写一个简单的调用函数，以便轻松访问 API 数据，如下所示：

```python
REST_EU_ROOT_URL = "http://restcountries.eu/rest/v1"

def REST_country_request(field='all', name=None, params=None):

    headers={'User-Agent': 'Mozilla/5.0'} ①

    if not params:
        params = {}

    if field == 'all':
        response = requests.get(REST_EU_ROOT_URL + '/all')
        return response.json()

    url = '%s/%s/%s'%(REST_EU_ROOT_URL, field, name)
    print('Requesting URL: ' + url)
    response = requests.get(url, params=params, headers=headers)

    if not response.status_code == 200: ②
        raise Exception('Request failed with status code ' \
        + str(response.status_code))

    return response.json()  # JSON encoded data
```

在请求头中指定有效的 User-Agent 通常是个好主意。否则，某些网站可能会拒绝请求。

在返回响应之前，确保其 HTTP 状态码为 OK (200)；否则，抛出一个带有有用信息的异常。

有了 `REST_country_request` 函数，让我们获取所有使用美元作为货币的国家列表：

```python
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

REST countries 的完整数据集相当小，因此为了方便，我们将副本存储为 JSON 文件。我们将在后续章节中，在探索性和展示性数据可视化中使用它：

```python
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

现在我们已经编写了几个自己的 API 消费者，让我们来看看一些专门的库，它们将一些较大的网络 API 封装成易于使用的形式。

### 使用库访问网络 API

`requests` 能够与几乎所有网络 API 进行交互，通常像["世界银行的气候变化 API"](.)中演示的那样一个小函数就足够了。但是，随着 API 开始添加身份验证并且数据结构变得更加复杂，一个好的包装库可以省去很多麻烦，并减少繁琐的簿记工作。在本节中，我将介绍几个更流行的[包装库](.)，让你了解工作流程和一些有用的起点。

#### 使用 Google 电子表格

如今，拥有*在云端*的实时数据集变得越来越普遍。因此，例如，你可能会发现自己需要可视化一个 Google 电子表格的各个方面，该表格是一个小组的共享数据池。我倾向于将这些数据从 Google-plex 中取出并放入 Pandas 中开始探索（参见[第 9 章](.)），但一个好的库可以让你*就地*访问和调整数据，根据需要处理网络流量。

[Gspread](.) 是访问 Google 电子表格最知名的 Python 库，使这项工作变得相对轻松。

你需要 [OAuth 2.0](.) 凭据才能使用该 API。³ 最新的指南可以在这里找到[此处](.)。按照这些说明操作，应该会提供一个包含你私钥的 JSON 文件。

你需要安装 `gspread` 和最新的 `google-auth` 客户端库。以下是使用 `pip` 安装的方法。

```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，你可能还需要 PyOpenSSL：

```
$ pip install PyOpenSSL
```

更多详细信息和故障排除，请参阅 [Read the Docs](.)。

> **注意**

Google 的 API 假定你尝试访问的电子表格由你的 API 账户拥有或共享，而不是你的个人账户。用于共享电子表格的电子邮件地址可在你的 [Google 开发者控制台](https://console.developers.google.com/)以及使用 API 所需的 JSON 凭据密钥中找到。它应该类似于 `account-1@My Project…iam.gserviceaccount.com`。

安装了这些库后，你应该只需几行代码就能访问你的任何电子表格。我正在使用 Microbe-scope 电子表格，你可以在这里查看[此处](https://docs.google.com/spreadsheets/d/1eR8C1PemzOkyw5vZd2d6e7f8g9h0i1j2k3l4m5n6o7p8q9r0s1t2u3v4w5x6y7z8)。示例 3-1 展示了如何加载电子表格。

##### 示例 3-1. 打开 Google 电子表格

```python
import gspread

gc = gspread.service_account(
                    filename='data/google_credentials.json')  # ①

ss = gc.open('Microbe-scope')  # ②
```

1.  JSON 凭据文件是 Google 服务提供的文件，通常形式为 *My Project-b8ab5e38fd68.json*。
2.  这里我们通过名称打开电子表格。其他选项是 `open_by_url` 或 `open_by_id`。详情请参阅[此处](https://gspread.readthedocs.io/en/latest/api.html#gspread.models.Spreadsheet)。

现在我们已经拿到了电子表格，我们可以看到它包含的工作表：

```python
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选择了工作表 `bugs` 后，`gspread` 允许你访问和更改列、行和单元格的值（假设工作表不是只读的）。因此，我们可以使用 `col_values` 命令获取第二列的值：

```python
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

> **提示**

如果你在使用 `gspread` 访问 Google 电子表格时遇到 `BadStatusLine` 错误，可能是因为会话已过期。重新打开电子表格应该可以恢复正常。这个[出色的 gspread 问题](https://github.com/burnash/gspread/issues/205)提供了更多信息。

虽然你可以使用 `gspread` 的 API 直接绘图，使用像 Matplotlib 这样的绘图库，但我更喜欢将整个工作表发送到 Pandas，这是 Python 强大的程序化电子表格工具。这可以通过 `gspread` 的 `get_all_records` 轻松实现，它返回一个字典项列表。这个列表可以直接用于初始化 Pandas `DataFrame`（参见 ["DataFrame"](#))：

```python
df = pd.DataFrame(ws.get_all_records())
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):
                                              41 non-null object
average basic reproductive rate               41 non-null object
case fatality rate                            41 non-null object
infectious dose                               41 non-null object
...
upper R0                                      41 non-null object
viral load in acute stage                     41 non-null object
yearly fatalities                             41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

在[第9章](#)中，我们将看到如何交互式地探索`DataFrame`的数据。

#### 使用Tweepy调用Twitter API

社交媒体的兴起产生了大量数据，并激发了人们对其所包含的社交网络、热门标签和媒体风暴进行可视化的兴趣。Twitter的广播网络可能是酷炫数据可视化最丰富的来源，其API提供了按用户、标签、日期等过滤的推文^4。

Python的Tweepy是一个易于使用的Twitter库，提供了许多有用的功能，例如用于流式传输实时Twitter更新的`StreamListener`类。要开始使用它，你需要一个Twitter访问令牌，你可以按照[Twitter文档](#)中的说明创建你的Twitter应用程序来获取。创建此应用程序后，你可以通过点击[Twitter应用页面](#)上的链接来获取应用的密钥和访问令牌。

Tweepy通常需要此处显示的四个授权元素：

```python
# The user credential variables to access Twitter API
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，访问推文就再简单不过了。这里我们使用令牌和密钥创建一个OAuth `auth`对象，并用它来启动一个API会话。然后我们可以从我们的时间线获取最新的推文：

```python
In [0]: import tweepy

        auth = tweepy.OAuthHandler(consumer_key,
                                    consumer_secret)
        auth.set_access_token(access_token, access_token_secret)

        api = tweepy.API(auth)

        public_tweets = api.home_timeline()
```

```python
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

Tweepy的API类提供了许多便捷方法，你可以在[Tweepy文档](https://docs.tweepy.org/)中查看。一个常见的可视化是使用网络图来展示Twitter子群体中朋友和关注者的模式。Tweepy方法`followers_ids`（获取所有关注者）和`friends_ids`（获取所有被关注者）可用于构建这样的网络：

```python
my_follower_ids = api.get_follower_ids() ①

followers_tree = {'followers': []}
for id in my_follower_ids:
    # get the followers of your followers
    try:
        follower_ids = api.get_follower_ids(user_id=id) ②
    except tweepy.errors.Unauthorized:
        print("Unauthorized to access user %d's followers"
              %(id))

    followers_tree['followers'].append(
        {'id': id, 'follower_ids': follower_ids})
```

① 获取你的关注者ID列表（例如，`[1191701545, 1554134420, …]`）。
② `follower_ids`的第一个参数可以是用户ID或屏幕名称。

请注意，如果你尝试为任何拥有超过一百个关注者的人构建网络，你可能会遇到速率限制错误（解释请参见[此处](https://developer.twitter.com/en/docs/twitter-api/v1/rate-limits)）。为了克服这个问题，你需要实现一些基本的速率限制，将你的请求次数减少到每15分钟180次。或者，你可以向Twitter付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能揭示出围绕特定个人或主题聚集的群体和子群体的一些有趣信息。在[Gabe Sawhney的博客](https://example.com)上有一个很好的Twitter分析示例。

Tweepy最酷的功能之一是它的`StreamListener`类，它使得收集和处理过滤后的实时推文变得容易。许多令人难忘的可视化都使用了Twitter流的实时更新，例如[tweetping](https://example.com)。让我们设置一个小的流来记录提及Python、JavaScript和Dataviz的推文。这里我们只是将结果打印到屏幕（在`on_data`中），但通常你会将它们缓存到文件或数据库中（或者使用SQLite两者都做）

```python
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

既然我们已经体验了在寻找有趣数据时可能遇到的API类型，让我们来看看主要的技术，如果你像通常情况一样，没有人以整洁、用户友好的形式提供你想要的数据：用Python抓取数据。

### 抓取数据

抓取是从网络上获取那些并非设计为可程序化消费的数据的主要隐喻。这是一个相当好的隐喻，因为抓取通常在于把握好移除太多和太少之间的平衡。创建从网页中提取恰到好处的数据、尽可能干净的程序是一项工艺技能，而且通常相当混乱。但回报是获得通常无法以任何其他方式获取的可可视化数据。以正确的方式进行，抓取甚至可以带来内在的满足感。

#### 为什么我们需要抓取

在一个理想的虚拟世界中，在线数据将被组织在图书馆中，所有内容都通过一个复杂的杜威十进制系统为网页编目。不幸的是，对于热衷的数据猎人来说，网络是有机增长的，通常不受为新兴数据可视化者提供易于数据访问的考虑所约束。因此，实际上，网络就像一个巨大的数据堆，其中一些是干净且可用的（谢天谢地，这个比例正在增加），但大部分是格式不良且为人类消费而设计的。而人类能够解析那种混乱、格式不良的数据，而我们相对笨拙的计算机则难以处理。⁵

抓取是关于设计选择模式，以获取我们想要的数据并留下其余部分。如果我们幸运的话，包含数据的网页会有有用的指针，比如命名的表格、特定的标识符而不是通用的类等等。如果我们不走运，那么这些指针就会缺失，我们将不得不使用其他模式，或者在最坏的情况下，使用序数说明符，如*主div中的第三个表格*。这些显然相当脆弱，如果有人在第三个表格上方添加一个表格，它们就会失效。

在本节中，我们将处理一个小的抓取任务，获取一些诺贝尔奖获得者的数据。我们将使用Python的顶级BeautifulSoup进行这次轻量级的抓取尝试，将Scrapy这个重型武器留到下一章。

> **注意**
>
> 数据和图像在网上的事实并不意味着它们一定可以免费使用。对于我们的抓取示例，我们将使用维基百科，它允许在[知识共享许可](https://creativecommons.org/licenses/)下完全重用。确保你抓取的任何内容都是可用的是个好主意，如果有疑问，请联系网站维护者。你可能至少需要引用原始作者。

#### BeautifulSoup和lxml

Python的关键轻量级抓取工具是*BeautifulSoup*和*lxml*。它们的主要选择语法不同，但令人困惑的是，每个都可以使用对方的解析器。共识似乎是lxml的解析器要快得多，但BeautifulSoup的解析器在处理格式不良的HTML时可能更健壮。就个人而言，我发现lxml足够健壮，其基于[xpaths](https://www.w3.org/TR/xpath/)的语法更强大，通常更直观。我认为对于来自Web开发、熟悉CSS和jQuery的人来说，基于CSS选择器的选择要自然得多。根据你的系统，lxml通常是BeautifulSoup的默认解析器。我们将在以下部分中使用它。

BeautifulSoup是Anaconda包的一部分（参见[待添加链接]），并且很容易用`pip`安装：

```
$ pip install beautifulsoup4
$ pip install lxml
```

#### 第一次抓取尝试

有了requests和BeautifulSoup，让我们给自己一个小任务，获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从[维基百科诺贝尔奖主页](https://en.wikipedia.org/wiki/Nobel_Prize)开始。滚动

下表按年份和类别列出了所有获奖者，这是我们最低数据要求的一个良好起点。

某种HTML浏览器对于网络爬虫来说几乎是必需品，而我所知最好的工具是Chrome开发者工具中的Elements标签页（参见[待补充链接]）。图3-2展示了查询网页结构时涉及的关键元素。我们需要知道如何选择感兴趣的数据——本例中是维基百科表格——同时避免页面上的其他元素。编写良好的选择器模式是有效爬取的关键，使用元素检查器高亮DOM元素既能提供CSS模式，通过右键点击还能获取xpath。后者是一种特别强大的DOM元素选择语法，也是我们工业级爬取解决方案*Scrapy*的基础。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_91_0.png)

*图3-2. 维基百科诺贝尔奖主页：A和B显示了wikitable的CSS选择器。右键点击并选择C（Copy XPath）可获取表格的xpath（//*[@id="mw-content-text"]/table[1]）。D显示了由jQuery生成的thead标签。*

### 获取Soup

在爬取目标网页之前，首先需要用BeautifulSoup解析它，将HTML转换为标签树层次结构或soup：

```
from bs4 import BeautifulSoup
import requests

BASE_URL = 'http://en.wikipedia.org'
# Wikipedia will reject our request unless we add
# a 'User-Agent' attribute to our http header.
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

第二个参数指定了我们要使用的解析器，即lxml的解析器。

有了我们的soup，让我们看看如何找到目标标签。

### 选择标签

BeautifulSoup提供了几种从解析后的soup中选择标签的方法，这些方法之间存在微妙差异，可能会令人困惑。在演示选择方法之前，让我们先获取诺贝尔奖页面的soup：

```
soup = get_Nobel_soup()
```

我们的目标表格（见图3-2）有两个定义类：`wikitable`和`sortable`（页面上有一些不可排序的表格）。我们可以使用BeautifulSoup的`find`方法来查找具有这些类的第一个table标签。`find`的第一个参数是标签名称，第二个参数是包含class、id和其他标识符的字典：

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已经通过类成功找到了表格，但这种方法不是很健壮。让我们看看当我们改变CSS类的顺序时会发生什么：

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
# nothing returned
```

所以`find`关心类的顺序，它使用类字符串来查找标签。如果类的指定顺序不同——这在HTML编辑过程中很可能发生——那么`find`就会失败。这种脆弱性使得BeautifulSoup选择器（如`find`和`find_all`）难以推荐。在进行快速开发时，我发现lxml的[CSS选择器](https://en.wikipedia.org/wiki/Cascading_Style_Sheets)更简单直观。

使用soup的`select`方法（如果在创建soup时指定了lxml解析器，该方法可用），你可以使用CSS类、id等指定HTML元素。这个CSS选择器会被转换为lxml内部使用的xpath语法。⁶

要获取我们的wikitable，我们只需在soup中选择一个table，使用点表示法来指定其类：

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
<tr>
<th>Year</th>
...
]
```

注意`select`返回一个结果数组，找到soup中所有匹配的标签。如果你只选择一个HTML元素，lxml提供了便捷方法`select_one`。让我们获取诺贝尔表格并查看它有哪些表头：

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

作为`select`的简写，你可以直接在soup上调用标签；所以这两种方式是等效的：

```
table.select('th')
table('th')
```

使用lxml解析器，BeautifulSoup提供了多种不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、按[正则表达式](...)搜索、使用标签名称列表等。更多详情请参阅这个[综合列表](...)。

除了lxml的`select`和`select_one`，BeautifulSoup还有10个便捷方法用于搜索解析树。这些本质上是`find`和`find_all`的变体，指定了它们搜索树的哪个部分。例如，`find_parent`和`find_parents`不是向下查找后代，而是查找被搜索标签的父标签。所有10个方法都可在BeautifulSoup[官方文档](...)中找到。

现在我们知道了如何选择维基百科表格，并掌握了lxml的选择方法，让我们看看如何编写一些选择模式来获取所需数据。

#### 编写选择模式

成功选择数据表格后，我们现在想编写一些选择模式来爬取所需数据。使用HTML浏览器，你可以看到单个获奖者包含在`<td>`单元格中，其中有一个指向维基百科个人简介页面的href `<a>`链接（对于个人而言）。这是一个典型的目标行，包含我们可以用作目标来获取`<td>`单元格中数据的CSS类。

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
        <a href="/wiki/Wilhelm_R%C3%B6ntgen" \n          title="Wilhelm Röntgen">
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

以下`get_column_titles`函数从表格中爬取诺贝尔类别列标题，忽略第一列Year。通常维基百科表格中的标题单元格包含一个网络链接的`'a'`标签；所有诺贝尔类别都符合这个模式，指向各自的维基百科页面。如果标题不可点击，我们存储其文本和空href：

```
def get_column_titles(table):
    """ Get the Nobel categories from the table header """
    cols = []
    for th in table.select_one('tr').select('th')[1:]:
        link = th.select_one('a')
        # Store the category name and any Wikipedia link it has
        if link:
            cols.append({'name':link.text,\n                        'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

我们遍历表头，忽略第一列Year（`[1:]`）。

这选择了图3-3中显示的列标题。

让我们确保`get_column_titles`给出了我们想要的结果：

```
get_column_titles(table)
Out:
[{'name': 'Physics', \n  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
  {'name': 'Chemistry',\n  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
```

| 年份 | 物理学 | 化学 | 生理学或医学 | 文学 | 和平 | 经济学 |
|------|---------|-----------|------------------------|------------|-------|-----------|
| 1901 | 威廉·伦琴 | 雅各布斯·亨里克斯·范托夫 | 埃米尔·阿道夫·冯·贝林 | 苏利·普吕多姆 | 亨利·杜南；弗雷德里克·帕西 | — |
| 1902 | 亨德里克·洛伦兹；彼得·塞曼 | 赫尔曼·埃米尔·费歇尔 | 罗纳德·罗斯 | 特奥多尔·蒙森 | 埃利·杜科蒙；夏尔·阿尔贝·戈巴特 | — |
| 1903 | 亨利·贝克勒尔；皮埃尔·居里；玛丽·居里 | 斯万特·阿伦尼乌斯 | 尼尔斯·吕贝里·芬森 | 比昂斯滕·比昂松 | 兰德尔·克雷默 | — |
| 1904 | 瑞利勋爵 | 威廉·拉姆齐 | 伊万·巴甫洛夫 | 弗雷德里克·米斯特拉尔；何塞·埃切加赖 | 国际法学会 | — |
| 1905 | 菲利普·莱纳德 | 阿道夫·冯·拜尔 | 罗伯特·科赫 | 亨利克·显克维奇 | 贝尔塔·冯·苏特纳 | — |
| 1906 | J. J. 汤姆孙 | 亨利·莫瓦桑 | 卡米洛·高尔基；圣地亚哥·拉蒙·卡哈尔 | 乔祖埃·卡尔杜齐 | 西奥多·罗斯福 | — |
| 1907 | 阿尔伯特·亚伯拉罕·迈克耳孙 | 爱德华·布赫纳 | 夏尔·路易·阿方斯·拉韦朗 | 鲁德亚德·吉卜林 | 埃内斯托·特奥多罗·莫内塔；路易·勒诺 | — |

### 图 3-3. 维基百科诺贝尔奖得主表格

```python
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]:  # 1
        year = int(row.select_one('td').text)  # Gets 1st <td>
        for i, td in enumerate(row.select('td')[1:]):  # 2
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

获取所有年份行，从第二行开始，对应图 3-3 中的行。

查找图 3-3 中所示的 `<td>` 数据单元格。

遍历年份行时，我们获取第一个年份列，然后遍历其余列，使用 `enumerate` 来跟踪索引，该索引将映射到类别列名。我们知道所有获奖者姓名都包含在 `<a>` 标签中，但偶尔会有以 `#endnote` 开头的额外 `<a>` 标签，我们对此进行过滤。最后，我们将一个包含年份、类别、姓名和链接的字典追加到数据数组中。请注意，获奖者选择器有一个 `attrs` 字典，其中包含 `<a>` 标签的 href 等信息。

让我们确认 `get_Nobel_winners` 返回一个诺贝尔奖得主字典列表：

```python
In [0]: get_Nobel_winners(table)
```

```python
[{'year': 1901,
  'category': 'Physics',
  'name': 'Wilhelm Röntgen',
  'link': '/wiki/Wilhelm_R%C3%B6ntgen'},
 {'year': 1901,
  'category': 'Chemistry',
  'name': "Jacobus Henricus van 't Hoff",
  'link': '/wiki/Jacobus_Henricus_van_%27t_Hoff'},
 {'year': 1901,
  'category': 'Physiology or Medicine',
  'name': 'Emil Adolf von Behring',
  'link': '/wiki/Emil_Adolf_von_Behring'},
 {'year': 1901,
  ...
]
```

现在我们有了完整的诺贝尔奖得主列表及其维基百科页面的链接，我们可以使用这些链接从个人传记中抓取数据。这将涉及大量的请求，而且我们并不真的想多次执行此操作。明智且尊重⁷的做法是缓存我们抓取的数据，这样我们就可以尝试各种抓取实验，而无需返回维基百科。

### 缓存网页

在 Python 中快速编写一个缓存器很容易，但通常更容易找到别人编写的、并慷慨捐赠给开源社区的更好解决方案。`requests` 有一个很好的插件叫做 `requests-cache`，只需几行配置，它就能满足你所有的基本缓存需求。

首先我们使用 `pip` 安装插件：

```bash
$ pip install --upgrade requests-cache
```

`requests-cache` 使用 [猴子补丁](https://en.wikipedia.org/wiki/Monkey_patch) 在运行时动态替换 `requests` API 的部分。这意味着它可以透明地工作。你只需安装它的缓存，然后像往常一样使用 `requests`，所有缓存工作都会被处理。以下是使用 `requests-cache` 的最简单方法：

```python
import requests
import requests_cache
requests_cache.install_cache()
# use requests as usual...
```

`install_cache` 方法有许多有用的选项，包括允许你指定缓存 `backend`（`sqlite`、`memory`、`mongodb` 或 `redis`）或设置缓存的过期时间（`expiry_after`，以秒为单位）。因此，以下代码创建了一个名为 `nobel_pages` 的缓存，使用 `sqlite` 后端，页面在两小时（7,200 秒）后过期。

```python
requests_cache.install_cache('nobel_pages',
                             backend='sqlite', expire_after=7200)
```

`requests-cache` 将满足你的大部分缓存需求，并且使用起来再简单不过了。更多详情，请参阅[官方文档](https://requests-cache.readthedocs.io)，你还可以在那里找到一个关于请求节流的小例子，这在进行批量抓取时是一项有用的技术。

### 抓取获奖者的国籍

有了缓存，让我们尝试获取获奖者的国籍，使用前 50 位进行实验。一个小的 `get_winner_nationality()` 函数将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用 [图 3-4](...) 中所示的信息框来获取 `国籍` 属性。

威廉·康拉德·伦琴（/ˈrɛntɡən, -dʒən, ˈrʌnt-/;[1] 德语：[ˈvɪlhɛlm ˈʁœntɡən]；1845年3月27日 – 1923年2月10日）是一位德国物理学家，他在1895年11月8日产生并检测到了被称为X射线或伦琴射线的波长范围内的电磁辐射，这一成就使他在1901年获得了首届诺贝尔物理学奖。[2] 为纪念他的成就，国际纯粹与应用化学联合会（IUPAC）于2004年以他的名字命名了第111号元素——錀（roentgenium），这是一种具有多种不稳定同位素的放射性元素。

### 目录

- 1 传记
  - 1.1 职业生涯
  - 1.2 个人生活
- 2 荣誉与奖项
- 3 遗产
- 4 另见
- 5 参考文献
- 6 外部链接

### 传记

1865年，他试图进入乌得勒支大学，但没有正式学生所需的必要凭证。听说他可以进入苏黎世联邦理工学院（今天称为苏黎世联邦理工学院）后，他通过了

![](img/14fb36e8b05dc3de26ba3a137ab24b30_101_0.png)

| | |
|---|---|
| 出生 | 威廉·康拉德·伦琴 |
| | 1845年3月27日 |
| | 德国莱茵省伦内普 |
| 逝世 | 1923年2月10日（享年77岁） |
| | 德国慕尼黑 |
| 国籍 | 德国 |
| 领域 | 物理学 |

### 图 3-4. 抓取获奖者的国籍

> **注意**

在抓取时，你正在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，个人的维基百科信息框并不是一个可靠的来源，但点击几个随机链接确实会给人这种印象。根据数据集的大小，最好进行一些实验性的完整性检查。你可以手动完成，但正如本章开头所提到的，这无法扩展或提高你的技能。

[示例 3-2](#) 接受我们之前抓取的一个获奖者字典，并返回一个带有 `国籍` 键（如果找到）的带名称标签的字典。让我们在前 50 位获奖者上运行它，看看 `国籍` 属性缺失的频率：

### 示例 3-2. 从获奖者传记页面抓取其国家

```python
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_winner_nationality(w):
    """ scrape biographic data from the winner's wikipedia page """
    response = requests.get('http://en.wikipedia.org'
                            + w['link'], headers=HEADERS)
    content = response.content.decode('utf-8')
    soup = BeautifulSoup(content)
    person_data = {'name': w['name']}
    attr_rows = soup.select('table.infobox tr')  # ①
    for tr in attr_rows:  # ②
        try:
            attribute = tr.select_one('th').text
            if attribute == 'Nationality':
                person_data[attribute] = tr.select_one('td').text
        except AttributeError:
            pass
```

- 1. 我们使用 CSS 选择器查找类为 `infobox` 的表格的所有 `<tr>` 行。
- 2. 遍历各行，寻找国籍字段。

示例 3-3 显示，在前 50 位获奖者中，有 14 位未能成功抓取其国籍。对于国际法研究所，国籍归属可能确实无关紧要，但西奥多·罗斯福可以说是典型的美国人。点击几个名字就能看出问题所在（见图 3-5）。缺乏标准化的传记格式意味着经常使用 *国籍* 的同义词，如玛丽·居里的 *公民身份*；有时没有提及，如尼尔斯·芬森；而兰德尔·克雷默的信息框里只有一张照片。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的常规简要数据来源，这让我们回到了起点。在下一章中，我们将看到使用 Scrapy 和不同起始页面的成功方法。

### 示例 3-3. 测试抓取的国籍

```python
wdata = []
# test first 50 winners
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # if missing 'Nationality' add to list
    if not w.get('Nationality'):
        missing_nationality.append(w)
# output list
missing_nationality

[{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ...
]
```

### 玛丽·居里

![](img/14fb36e8b05dc3de26ba3a137ab24b30_104_0.png)

玛丽·斯克沃多夫斯卡·居里，约1920年

**出生** 玛丽亚·萨洛梅亚·斯克沃多夫斯卡，1867年11月7日，波兰王国华沙，当时属俄罗斯帝国[1]

**逝世** 1934年7月4日（享年66岁），法国上萨瓦省帕西

**居住地** 波兰、法国

**国籍** 波兰（出生）、法国（婚姻）

**领域** 物理学、化学

**机构** 巴黎大学

### 尼尔斯·吕贝里·芬森

![](img/14fb36e8b05dc3de26ba3a137ab24b30_104_1.png)

**出生** 1860年12月15日，法罗群岛托尔斯港

**逝世** 1904年9月24日（享年43岁），丹麦哥本哈根

**著名奖项** 诺贝尔生理学或医学奖（1903年）

无国籍

![](img/14fb36e8b05dc3de26ba3a137ab24b30_104_2.png)

仅照片

### 图3-5. 无记录国籍的获奖者

尽管维基百科在制作上是一个相对自由的平台，其数据是为人类消费而设计的，但你可以预料到其严谨性的缺失。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。

虽然我们的第一个爬虫练习有点人为设计，目的是为了介绍工具，但我希望它捕捉到了网络爬虫那种略显混乱的精神。我们为诺贝尔奖数据集寻找可靠国籍字段的最终失败尝试，本可以通过一点网页浏览和手动HTML源码搜索来避免。然而，如果数据集显著更大而失败率稍小，那么随着你熟悉爬虫模块，编程检测变得越来越容易，它才真正开始发挥作用。

这个小爬虫测试旨在介绍BeautifulSoup，并表明收集我们设定的数据需要多一点思考，这在爬虫中很常见。在下一章中，我们将请出大杀器*Scrapy*，并利用我们在本节学到的知识，为我们的诺贝尔奖可视化收集所需数据。

## 总结

在本章中，我们看到了将数据从网络提取到Python容器、数据库或Pandas数据集中的最常见方式的示例。Python的`requests`库是HTTP协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的RESTful API，使用`requests`消费数据只需几行Python代码。对于更棘手的API，例如那些可能具有复杂授权的API，像Tweepy（用于Twitter）这样的包装库可以省去很多麻烦。不错的包装库还可以跟踪访问速率，并在必要时限制你的请求。这是一个关键考虑因素，特别是在有可能将不友好的消费者列入黑名单的情况下。

我们还开始了数据爬虫的首次尝试，这通常是在没有API且数据是为人类消费时必要的后备方案。在下一章中，我们将使用Python的Scrapy——一个工业级的爬虫库——来获取本书可视化所需的所有诺贝尔奖数据。

1. 这实际上是开发者的[刻意策略](deliberate policy)。
2. 存在一些平台依赖性，可能仍会产生错误。如果你仍有问题，这个[Stack Overflow帖子](Stack Overflow thread)是一个很好的起点。
3. OAuth1访问最近已被弃用。
4. 免费API目前限制为每小时约[350次请求](350 requests per hour)。
5. 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知没有现成的解决方案。
6. 任何使用过JavaScript的[jQuery](jQuery)库的人都应该熟悉这种CSS选择语法，它也与[D3](D3)使用的语法相似。
7. 爬虫时，你使用的是别人的网络带宽，这最终会花费他们的金钱。尽量限制你的请求次数只是基本的礼貌。

## 第4章. 使用Scrapy进行重量级爬虫

### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早形式——作者写作时的原始未编辑内容——中获取书籍，因此你可以在这些标题正式发布之前很久就利用这些技术。

这将是最终书籍的第六章。

如果你对我们如何改进本书内容和/或示例有意见，或者你注意到本章中有缺失材料，请联系编辑sevans@oreilly.com。

随着你的爬虫目标变得更加雄心勃勃，使用BeautifulSoup和requests进行黑客式解决方案可能会变得非常混乱。管理随着请求产生更多请求而爬取的数据变得棘手，如果你的请求是同步进行的，事情会迅速开始变慢。一大堆你可能没有预料到的问题开始显现。正是在这个时候，你想要转向一个强大、健壮的库来解决所有这些问题以及更多。这就是Scrapy的用武之地。

BeautifulSoup是一个非常方便的小瑞士军刀，用于快速而粗糙的爬虫，而Scrapy是一个Python库，可以轻松地进行大规模数据爬取。它拥有你期望的所有功能，如内置缓存（带过期时间）、通过Python的Twisted Web框架进行异步请求、User-Agent随机化等等。所有这些强大功能的代价是相当陡峭的学习曲线，本章旨在通过一个简单的例子来平滑它。我认为Scrapy是任何数据可视化工具包的强大补充，真正开启了网络数据收集的可能性，但如果你现在不需要重量级爬虫技能，可以假设我们已经收集了诺贝尔奖数据并继续[待添加链接]。否则，让我们系好安全带，看看真正的爬虫引擎能做什么。

在“爬取数据”中，我们成功爬取了一个包含所有诺贝尔奖获奖者姓名、年份和类别的数据集。我们对获奖者的链接传记页面进行了试探性爬取，这表明提取国籍国家将很困难。在本章中，我们将提高诺贝尔奖数据的标准，旨在爬取如示例4-1所示的对象。

### 示例4-1. 我们的目标诺贝尔JSON对象

```
{
  "category": "Physiology or Medicine",
  "country": "Argentina",
  "date_of_birth": "8 October 1927",
  "date_of_death": "24 March 2002",
  "gender": "male",
  "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
  "name": "C\u00e9sar Milstein",
  "place_of_birth": "Bah\u00eda Blanca , Argentina",
  "place_of_death": "Cambridge , England",
  "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
  "year": 1984
}
```

除了这些数据，我们还将旨在爬取获奖者的照片（如适用）和一些简短的传记数据（见图4-1）。我们将使用照片和正文为我们的诺贝尔奖可视化增添一点特色。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_109_0.png)

### 弗朗西斯·克里克

来自维基百科，自由的百科全书

弗朗西斯·哈里·康普顿·克里克，OM，FRS（1916年6月8日 – 2004年7月28日）是一位英国分子生物学家、生物物理学家和神经科学家，最著名的是在1953年与詹姆斯·沃森共同发现了DNA分子的结构。与沃森和莫里斯·威尔金斯一起，他共同获得了1962年诺贝尔生理学或医学奖，“以表彰他们发现核酸的分子结构及其对活体物质中信息传递的意义”。[2][3]

克里克是一位重要的理论分子生物学家，在揭示遗传密码的研究中发挥了关键作用。他因使用“中心法则”一词来总结细胞中遗传信息流本质上是单向的，从DNA到RNA再到蛋白质的观点而广为人知。[3]

在他职业生涯的剩余时间里，他担任加州拉霍亚索尔克生物研究所的J.W. Kieckhefer杰出研究教授。他后来的研究集中在理论神经生物学和推进人类意识的科学研究上。他一直担任此职直到去世；“他在临终前还在编辑手稿，是一位至死不渝的科学家”，克里斯托夫·科赫如是说。[4]

![](img/14fb36e8b05dc3de26ba3a137ab24b30_109_1.png)

### 弗朗西斯·克里克

弗朗西斯·克里克

| 出生 | 弗朗西斯·哈里·康普顿·克里克 |
| --- | --- |
| | 1916年6月8日 |
| | 英国英格兰北安普敦郡韦斯顿·法韦尔 |
| 逝世 | 2004年7月28日（享年88岁） |
| | 美国加利福尼亚州圣地亚哥 |
| 居住地 | 英国、美国 |
| 国籍 | 英国 |
| 领域 | 物理学 |

### 目录 [隐藏]

1. 早年生活与教育

照片

传记

图4-1. 获奖者页面的爬取目标

### 设置 Scrapy

Scrapy 应该是 Anaconda 的一个包（参见[待添加链接]），所以你应该已经安装了它。如果没有，你可以使用以下 `conda` 命令行进行安装：

```
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

如果你不使用 Anaconda，快速的 `pip` 安装就能完成任务：¹

```
$ pip install scrapy
```

安装 Scrapy 后，你应该可以使用 `scrapy` 命令。与绝大多数 Python 库不同，Scrapy 被设计为在抓取项目的上下文中通过命令行驱动，项目由配置文件、抓取蜘蛛、管道等定义。让我们使用 `startproject` 选项为我们的诺贝尔奖抓取生成一个新项目。这将生成一个项目文件夹，所以请确保你从合适的工作目录运行它：

```
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

正如 `startproject` 的输出所示，你需要切换到 *nobel_winners* 目录以开始使用 Scrapy。

让我们看看项目的目录树：

```
nobel_winners
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   ├── spiders
│   │   └── __init__.py
└── scrapy.cfg
```

如图所示，项目目录有一个同名的子目录和一个配置文件 *scrapy.cfg*。*nobel_winners* 子目录是一个 Python 模块（包含一个 *__init__.py* 文件），其中包含一些骨架文件和一个 *spiders* 目录，该目录将包含你的抓取器。

### 确定目标

在“抓取数据”部分，我们尝试从诺贝尔奖得主的个人资料页面抓取他们的国籍，但发现许多情况下数据缺失或标签不一致（参见第 3 章）。与其间接获取国家数据，稍微搜索一下维基百科就能找到方法。有一个页面按国家列出了获奖者。获奖者以带标题的有序列表（见图 4-2）呈现，而不是表格形式，这使得恢复我们基本的姓名、类别和年份数据稍微困难一些。此外，数据组织也不理想（例如，国家标题和获奖者列表没有分成有用的独立块）。正如我们将看到的，一些结构良好的 Scrapy 查询将轻松获取我们需要的数据。

图 4-2 显示了我们第一个蜘蛛的起始页面及其将要定位的关键元素。一个国家名称标题列表（A）后面跟着他们的诺贝尔奖获得公民的有序列表（B）。

为了抓取列表数据，我们需要启动 Chrome 浏览器的开发工具（参见[待添加链接]），并使用 Elements 选项卡及其检查器（放大镜）检查目标元素。图 4-3 显示了我们第一个蜘蛛的关键 HTML 目标：包含国家名称的标题（`h2`），后面跟着获奖者（`li`）的有序列表（`ol`）。

#### 阿根廷

- 1. 塞萨尔·米尔斯坦，生理学或医学，1984
- 2. 阿道弗·佩雷斯·埃斯基韦尔，和平，1980
- 3. 路易斯·费德里科·莱洛伊尔，化学，1970
- 4. 贝尔纳多·奥赛，生理学或医学，1947
- 5. 卡洛斯·萨维德拉·拉马斯，和平，1936

#### 澳大利亚

- 1. 布莱恩·P·施密特，生于美国，物理学，2011
- 2. 伊丽莎白·H·布莱克本*，生理学或医学，2009
- 3. 巴里·马歇尔，生理学或医学，2005

*图 4-2. 抓取维基百科按国籍分类的诺贝尔奖*

### # 阿根廷 [编辑]

- 1. 塞萨尔·米尔斯坦，生理学或医学，1984
- 2. 阿道弗·佩雷斯·埃斯基韦尔，和平，1980
- 3. 路易斯·费德里科·莱洛伊尔，化学，1970
- 4. 贝尔纳多·奥赛，生理学或医学，1947
- 5. 卡洛斯·萨维德拉·拉马斯，和平，1936

```html
<h2>
  <span class="mw-headline" id="Argentina">Argentina</span>
  <span class="mw-editsection">...</span>
</h2>
<ol>
  <li>
    <a href="/wiki/%C3%89sar_Milstein" title="César Milstein">César Milstein</a>
    ", Physiology or Medicine, 1984"
  </li>
  <li>...</li>
  <li>...</li>
  <li>...</li>
  <li>...</li>
</ol>
<h2>...</h2>
```

*图 4-3. 查找维基列表的 HTML 目标*

### 使用 Xpath 定位 HTML

Scrapy 使用 xpaths 来定义其 HTML 目标。Xpath 是一种用于描述 X(HT)ML 文档部分的语法，虽然它可能变得相当复杂，但基础知识是直接的，并且通常能解决手头的任务。

你可以通过使用 Chrome 的 Elements 选项卡将鼠标悬停在源代码上，然后右键单击并选择 Copy Xpath 来获取 HTML 元素的 xpath。例如，在我们的诺贝尔奖维基列表的国家名称（图 4-3 中的 h2）的情况下，选择阿根廷（第一个国家）的 xpath 会得到以下结果：

```
//*[@id="mw-content-text"]/div[1]/h3[1]
```

我们可以使用以下 xpath 规则来解码它：

- `//E` - 文档中任何位置的元素 `<E>`（例如，`//img` 获取页面上的所有图像）
- `//E[@id="foo"]` - 选择 id 为 `foo` 的元素 `<E>`
- `//*[@id="foo"]` - 选择任何 id 为 `foo` 的元素
- `//E/F[1]` - 元素 `<E>` 的第一个子元素 `<F>`
- `//E/*[1]` - 元素 `<E>` 的第一个子元素

遵循这些规则表明，我们的阿根廷标题 `//*[@id="mw-content-text"]/div[1]/h3[1]` 是 id 为 `mw-content-text` 的 DOM 元素的第一个 `div` 的第一个标题（h2）子元素。这等同于以下 HTML：

```html
<div id="mw-content-text">
  <div>
    <h2>
      ...
    </h2>
  </div>
  ...
</div>
```

请注意，与 Python 不同，xpaths 不使用从零开始的索引，而是将第一个成员设为 *1*。

### 使用 Scrapy Shell 测试 Xpath

正确设置你的 xpath 定位对于良好的抓取至关重要，并且可能涉及一定程度的迭代。Scrapy 通过提供一个命令行 shell 使这个过程变得容易得多，该 shell 接受一个 URL 并创建一个响应上下文，你可以在其中尝试你的 xpaths，如下所示：

```
$ scrapy shell https://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country
```

```
2021-12-09 14:31:06 [scrapy.utils.log] INFO: Scrapy 2.5.1 started (bot: nobel_winners)
...
```

```
2021-12-09 14:31:07 [scrapy.core.engine] INFO: Spider opened
2021-12-09 14:31:07 [scrapy.core.engine] DEBUG: Crawled (200) <GET https://en.wikip...List_of_Nobel_laureates_by_country> (referer: None)
[s] Available Scrapy objects:

[s]   crawler  <scrapy.crawler.Crawler object at 0x3a8f510>
[s]   item {}
[s]   request   <GET https://...Nobel_laureates_by_country>
[s]   response   <200 https://...Nobel_laureates_by_country>
[s]   settings   <scrapy.settings.Settings object at 0x34a98d0>
[s]   spider     <DefaultSpider 'default' at 0x3f59190>

[s] Useful shortcuts:
[s]   shelp()   Shell help (print this help)
[s]   fetch(url[, redirect=True]) Fetch URL and update local objects (by default, redirects are followed)
[s]   fetch(req)                Fetch a scrapy.Request and update
[s]   view(response)   View response in a browser

In [1]:
```

现在我们有了一个基于 IPython 的 shell，具有代码补全和语法高亮功能，可以尝试我们的 xpath 定位。让我们获取维基页面上的所有 `<h2>` 标题：

```
In [1]: h3s = response.xpath('//h3')
```

生成的 `h3s` 是一个 **SelectorList**，一个专门的 Python `list` 对象。让我们看看我们有多少个标题：

```
In [2]: len(h3s)
Out[2]: 91
```

我们可以通过在 Scrapy shell 中附加一个点后按 Tab 键来获取第一个 **Selector** 对象并查询其方法和属性：

```
In [3] h3 = h3s[0]
In [4] h3.
attrib              get                 re                  remove
...
css                 getall              re_first
remove_namespaces   ...
extract             namespaces          register_namespace response
...
```

你经常会使用 `extract` 方法来获取 xpath 选择器的原始结果：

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

这表明我们的国家标题从第一个 `<h3>` 开始，并包含一个类为 `mw-headline` 的 `span`。我们可以使用 `mw-headline` 类的存在作为国家标题的过滤器，并将其内容作为国家标签。让我们尝试一个 xpath，使用选择器的 `text` 方法从 `mw-headline` span 中提取文本。请注意，我们使用 `<h3>` 选择器的 `xpath` 方法，这使得 xpath 查询相对于该元素。

```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath('span[@class="mw-headline"]/text()').extract()
In [9]: country
Out[9]: ['Argentina']
```

`extract` 方法返回一个可能匹配的列表，在我们的例子中是单个 `'Argentina'` 字符串。通过遍历 `h3`s 列表，我们现在可以获取国家名称。

假设我们有一个国家的 `<h3>` 标题，我们现在需要获取其后的诺贝尔奖获得者的 `<ol>` 有序列表（图 4-2 B）。方便的是，xpath `following-sibling` 选择器可以做到这一点。让我们获取阿根廷标题后的第一个有序列表：

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li><a href="/wiki/C%C3%A9sar_Milst'>]
```

查看 `ol_arg` 的截断数据表明我们选择了一个有序列表。请注意，即使只有一个 `Selector`，`xpath` 仍然返回一个 `SelectorList`。为方便起见，通常我们直接选择第一个成员：

```
In [11]: ol_arg = h2_arg.xpath('following-sibling::ol[1]')[0]
```

现在我们已经得到了有序列表，接下来获取其成员 `<li>` 元素的列表：

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

让我们使用 `extract` 来检查其中一个列表元素。作为初步测试，我们希望抓取获奖者的姓名并捕获列表元素的文本。

```
In [14]: li = lis_arg[0] # 选择第一个列表元素
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
         title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
         Physiology or Medicine, 1984</li>'
```

提取列表元素显示了一个标准模式：一个指向获奖者维基百科页面的超链接姓名，后跟逗号分隔的获奖类别和年份。获取获奖者姓名的一种可靠方法是直接选择列表元素的第一个 `<a>` 标签的文本：

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

获取例如列表元素中的所有文本，剥离各种 HTML `<a>`、`<span>` 和其他标签通常很有用。`descendant-or-self` 为我们提供了一种便捷的方法，生成后代文本的列表：

```
In [18]: list_text = li.xpath('descendant-or-self::text()').extract()
In [19]: list_text
Out[19]: ['César Milstein', '*, Physiology or Medicine, 1984']
```

我们可以通过连接列表元素来获取完整文本：

```
In [20]: ' '.join(list_text)
Out[20]: 'César Milstein *, Physiology or Medicine, 1984'
```

请注意，list_text 的第一项是获奖者的姓名，这为我们提供了另一种访问方式，例如，如果它缺少超链接。

现在我们已经确定了抓取目标（诺贝尔奖获得者的姓名和链接文本）的 xpath，让我们将它们整合到我们的第一个 Scrapy 爬虫中。

### 使用相对 Xpath 进行选择

如上所示，Scrapy xpath 选择返回选择器列表，这些选择器又有自己的 xpath 方法。使用 xpath 方法时，明确相对选择和绝对选择非常重要。让我们以诺贝尔页面的目录为例来明确区分。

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

我们可以使用对响应的标准 `xpath` 查询来选择诺贝尔维基页面的目录，并获取 id 为 `toc` 的 `div`。

```
In [21]: toc = response.xpath('//div[@id="toc"]')[0]
```

如果我们想获取所有国家的 `<li>` 列表标签，可以对选定的 `toc` div 使用相对 `xpath`。查看图 4-3 中的 html，可以看到国家的无序列表 `ul` 是目录顶级列表中第二个列表项的第一个列表成员。可以通过以下等效的 xpath 选择此列表，两者都相对选择当前 `toc` 选择的子项：

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 79 # 目录中的国家数量
```

一个常见的错误是在当前选择上使用非相对 `xpath` 选择器，这会从整个文档中选择，在这种情况下会获取所有无序 (`<ul>`) `<li>` 标签：

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
Out[26]: 251
```

混淆相对和非相对查询导致的错误在论坛中经常出现，因此最好非常清楚这种区别并注意那些点。

#### 提示

为你的目标元素获取正确的 xpath 表达式可能有点棘手，那些困难的边缘情况可能需要复杂的嵌套子句。使用一个编写良好的备忘单在这里会很有帮助，幸运的是有很多好的 xpath 备忘单。这里有一个非常好的选择。

### 第一个 Scrapy 爬虫

掌握了一点 xpath 知识后，让我们制作我们的第一个爬虫，旨在获取获奖者的国家和链接文本（图 4-2 A 和 B）。

Scrapy 将其爬虫称为 *spiders*，每个爬虫都是一个 Python 模块，放置在项目的 *spiders* 目录中。我们将我们的第一个爬虫命名为 *nwinner_list_spider.py*：

```
.
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       ├── __init__.py
│       └── nwinners_list_spider.py <---
└── scrapy.cfg
```

爬虫是 `scrapy.Spider` 类的子类，任何放置在 *spiders* 目录中的爬虫都会被 Scrapy 自动检测到，并可以通过名称被 `scrapy` 命令访问。

示例 4-2 中显示的基本 Scrapy 爬虫遵循了你将在大多数爬虫中使用的模式。首先，你创建一个 Scrapy `Item` 的子类，为你的抓取数据创建字段（示例 4-2 中的 A 部分）。然后，通过子类化 `scrapy.Spider` 创建一个命名的爬虫（示例 4-2 中的 B 部分）。你将在从命令行调用 `scrapy` 时使用爬虫的名称。每个爬虫都有一个 `parse` 方法，该方法处理对 `start_url` 类属性中包含的起始 URL 列表的 HTTP 请求。在我们的例子中，起始 URL 是按国家划分的诺贝尔奖得主的维基百科页面。

#### 示例 4-2. 第一个 Scrapy 爬虫

```
# nwinners_list_spider.py

import scrapy
import re

# A. 定义要抓取的数据
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

# B 创建一个命名的爬虫
class NWinnerSpider(scrapy.Spider):
    """ 抓取诺贝尔奖得主的国家和链接文本。 """
    
    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C 一个处理 HTTP 响应的解析方法
    def parse(self, response):
        
        h3s = response.xpath('//h3') ①
        
        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'
            'text()').extract() ②
            if country:
                winners = h2.xpath('following-sibling::ol[1]') ③
                for w in winners.xpath('li'):
                    text = w.xpath('descendant-or-self::text()')
                    .extract()
                    yield NWinnerItem(
                        country=country[0], name=text[0],
                        link_text = ' '.join(text)
```

- ① 获取页面上所有的 `<h3>` 标题，其中大部分将是我们目标国家的标题。
- ② 在可能的情况下，获取 `<h3>` 元素的子元素 `<span>`（类为 `mw-headline`）的文本。
- ③ 获取国家获奖者的列表。

示例 4-2 中的 `parse` 方法接收来自对维基百科诺贝尔奖页面的 HTTP 请求的响应，并生成 Scrapy 项目，这些项目随后被转换为 JSON 对象并附加到输出文件（一个 JSON 对象数组）中。

让我们运行我们的第一个爬虫，以确保我们正确地解析/抓取了诺贝尔数据。首先导航到抓取项目的 *nobel_winners* 根目录（包含 *scrapy.cfg* 文件）。让我们看看有哪些可用的抓取爬虫：

```
$ scrapy list
nwinners_list
```

正如预期的那样，我们有一个 `nwinners_list` 爬虫位于 *spiders* 目录中。要开始抓取，我们使用 `crawl` 命令并将输出定向到 *nwinners.json* 文件。默认情况下，我们会得到很多伴随爬取的 Python 日志信息：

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
         'item_scraped_count': 1169, ①
2021- ...  [scrapy.core.engine] INFO: Spider closed (finished)
```

我们从页面上抓取了 1,169 位诺贝尔奖得主。①

scrapy `crawl` 的输出显示成功抓取了 1,169 个项目。让我们查看我们的 JSON 输出文件，确保一切按计划进行：

```
$ head nobel_winners.json
[{"country": "Argentina",
  "link_text": "C\u00e9sar Milstein , Physiology or Medicine,"\  
  " 1984",
  "name": "C\u00e9sar Milstein"},
  {"country": "Argentina",
  "link_text": "Adolfo P\u00e9rez Esquivel , Peace, 1980",
  "name": "Adolfo P\u00e9rez Esquivel"},
  ...
```

如你所见，我们有一个包含四个关键字段的JSON对象数组，这些字段都已正确呈现。

既然我们已经有一个能成功抓取页面上所有诺贝尔奖得主列表数据的爬虫，现在让我们开始优化它，以获取我们为诺贝尔奖可视化所瞄准的所有数据（参见示例4-1和图4-1）。

首先，让我们将计划抓取的所有数据作为字段添加到我们的`scrapy.Item`中：

```python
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
```

同时，简化代码并使用一个专用函数`process_winner_li`来处理获奖者的链接文本也是明智的。我们将向它传递一个链接选择器和国家名称，并返回一个包含抓取数据的字典：

```python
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

### 拥抱正则表达式

> 有些人，当遇到问题时，会想：“我知道了，我用正则表达式。”现在他们有两个问题了。
> ——杰米·扎温斯基

前面的引语是一个古老而经典的段子，但它确实总结了许多人对[正则表达式（regexes）](https://en.wikipedia.org/wiki/Regular_expression)的感受。正则表达式使用一系列字符来定义用于字符串匹配的搜索表达式。Python和JavaScript都内置了对它们的处理。

在Python中，`re`模块提供了许多正则表达式方法。一个常见的任务可能是查找文档中的所有电子邮件地址，通过*foo@bar.com*的形式识别电子邮件字符串。让我们创建一个正则表达式来查找它们，并分解这个过程：²

```python
In [12]: txt = 'Feel free to contact me at '\
' pyjdataviz@kyrandale.com with any feedback.'

In [13]: re.findall(r'[\w\.-]+@[\w\.-]+', txt)
Out[13]: ['pyjdataviz@kyrandale.com']
```

`findall`方法接受一个正则表达式字符串（前面带有*r*）作为第一个参数，要搜索的文本作为第二个参数。电子邮件搜索模式使用以下规则：

| 模式 | 描述 |
|---------|-------------|
| \w | 匹配包含数字、大小写字母的字母数字字符串（正则表达式简写为[0-9a-zA-Z_]） |
| \ | 转义特殊字符 |
| \. | 匹配一个点 |
| - | 匹配一个连字符 |
| + | 匹配方括号内的字符串一次或多次 |

综合起来，这些规则匹配任何由@连接的两个字符串，且包含字母数字字符、点或连字符。这显然是一个相当宽泛的模式（例如，.@. 会匹配），你可能想要细化它。例如，如果你只搜索Gmail地址，可以使用`r'[\w\.-]@gmail.com`。

尽管正则表达式的语法起初可能具有挑战性，但事实是，网络抓取通常涉及匹配混乱且定义不明确的数据的模式，而正则表达式几乎是为许多出现的任务量身定制的。你或许可以绕过它们，但稍微拥抱一下它们会让你的生活轻松很多，好消息是，一点点就能走很远。参见示例4-3中的一些例子。

`process_winner_li`方法如示例4-3所示。一个`wdata`字典被填充了从获奖者的`li`标签中提取的信息，使用了几个正则表达式来查找获奖年份和类别。

#### 示例4-3. 处理获奖者列表项

```python
# ...
import re
BASE_URL = 'http://en.wikipedia.org'
# ...

def process_winner_li(w, country=None):
    """
    Process a winner's <li> tag, adding country of birth or
    nationality, as applicable.
    """
    wdata = {}
    # get the href link-address from the <a> tag
    wdata['link'] = BASE_URL + w.xpath('a/@href').extract()[0] ①
    
    text = ' '.join(w.xpath('descendant-or-self::text()')\
        .extract())
    # get comma-delimited name and strip trailing whitespace
    wdata['name'] = text.split(',')[0].strip()
    
    year = re.findall('\d{4}', text) ②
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

    # store a copy of the link's text-string for any manual
    # corrections
    wdata['text'] = text
```

1. 要从列表项的`<a>`标签（`<li><a href=/wiki…>[获奖者姓名]</a>…`）中获取`href`属性，我们使用xpath属性引用符`@`。
2. 这里，我们使用`re`，Python的内置正则表达式库，来查找列表项文本中的四位数年份字符串。
3. 再次使用正则表达式库在文本中查找诺贝尔奖类别。
4. 获奖者姓名后的星号用于表示该国家是获奖者出生时的国家——而非获奖时的国籍（例如，在澳大利亚的列表中为`"WILLIAM LAWRENCE BRAGG*, Physics, 1915"`）。

**示例4-3**返回了维基百科诺贝尔奖按国家主页上所有可用的获奖者数据——即姓名、年份、类别、国家（出生国或获奖时的国籍国）以及指向个人获奖者页面的链接。我们将需要使用最后这个信息来获取那些传记页面，并利用它们来抓取我们剩余的目标数据（参见[示例4-1](#)和[图4-1](#)）。

### 抓取个人传记页面

维基百科诺贝尔奖按国家主页为我们提供了大量目标数据，但获奖者的出生日期、死亡日期（如适用）以及性别仍有待抓取。希望这些信息（无论是隐含的还是明确的）能在他们的传记页面上找到（对于非组织获奖者）。现在是启动Chrome的元素选项卡并查看这些页面的好时机，以确定我们将如何提取所需数据。

我们在上一章（[第3章](#)）中看到，个人页面上的可见信息框并不是可靠的信息来源，并且经常完全缺失。直到最近，³ 一个隐藏的`persondata`表（参见[图4-4](#)）可以相当可靠地访问诸如出生地、死亡日期之类的信息。不幸的是，这个方便的资源已被弃用。⁴ 好消息是，这是改进传记信息分类的一部分，通过在[Wikidata](#)中为其提供一个专用空间来实现，Wikidata是维基百科结构化数据的中央存储库。

```html
<table id="persondata" class="persondata noprint" style="border:1px solid #a...">
<tr>
<th colspan="2"><a href="/wiki/Wikipedia:Persondata" title="Wikipedia:Persondata">...</a></th>
</tr>
<tr>
<td class="persondata-label" style="color:#aaa;">Name</td>
<td>Röntgen, Wilhelm</td>
</tr>
<tr>
<td class="persondata-label" style="color:#aaa;">Alternative names</td>
<td>Conrad</td>
</tr>
</table>
```

*图4-4. 诺贝尔奖得主的隐藏persondata表*

使用Chrome的元素选项卡检查维基百科的传记页面，会显示一个指向相关Wikidata条目的链接（参见图4-5），该链接将你带到*https://www.wikidata.org*上保存的传记数据。通过跟踪这个链接，我们可以抓取在那里找到的任何内容，我们希望这将是我们目标数据的大部分——重要的日期和地点（参见示例4-1）。

点击链接进入维基数据页面，会显示包含我们所需数据的字段，例如获奖者的出生日期。如图4-6所示，这些属性嵌套在计算机生成的HTML代码中，附带的相关代码可用作抓取标识符（例如出生日期的代码为P569）。

如图4-7所示，我们实际需要的数据（此处为日期字符串）包含在HTML更深层的嵌套分支中，位于其对应的属性标签内。通过选择`div`元素并右键点击，我们可以存储该元素的xpath路径，并用它来指导Scrapy如何获取其中包含的数据。

既然我们已经获得了定位抓取目标所需的xpath路径，现在让我们将所有内容整合起来，看看Scrapy如何通过链式请求实现复杂的多页面抓取操作。

### 链式请求与数据生成

本节我们将了解如何链接Scrapy请求，以便在抓取过程中跟踪超链接并持续获取数据。首先启用Scrapy的页面缓存功能。在测试xpath目标时，我们需要限制对维基百科的调用次数，同时缓存已获取的页面也是良好的实践。与某些数据集不同，诺贝尔奖获得者名单每年仅更新一次。⁵

#### 页面缓存

正如您所料，Scrapy拥有一个[复杂的缓存系统](https://doc.scrapy.org/en/latest/topics/downloader-middleware.html#httpcache-middleware-settings)，可对页面缓存进行精细控制（例如允许选择数据库或文件系统存储后端、设置页面过期时间等）。该系统作为[中间件](https://doc.scrapy.org/en/latest/topics/downloader-middleware.html)在项目的`settings.py`模块中启用。虽然有多种配置选项，但对于诺贝尔奖数据抓取任务，只需将`HTTPCACHE_ENABLED`设置为`True`即可：

```python
# -*- coding: utf-8 -*-

# Scrapy settings for nobel_winners project
#
# This file contains only the most important settings by
# default. All the other settings are documented here:
#
#     http://doc.scrapy.org/en/latest/topics/settings.html
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

# Crawl responsibly by identifying yourself
# (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

完整Scrapy中间件选项请参阅[Scrapy官方文档](https://doc.scrapy.org/en/latest/topics/downloader-middleware.html)。

启用缓存功能后，让我们看看如何链接Scrapy请求。

#### 生成请求

现有爬虫的`parse`方法遍历诺贝尔奖获得者列表，使用`process_winner_li`方法抓取国家、姓名、年份、类别和传记超链接字段。现在我们希望利用传记超链接生成Scrapy请求，以获取传记页面并将其发送至自定义方法进行抓取。

Scrapy采用Python风格的链式请求模式，通过Python的`yield`语句创建生成器，使Scrapy能轻松处理我们发起的额外页面请求。示例4-4展示了该模式的实际应用。

##### 示例4-4. 使用Scrapy生成请求

```python
class NWinnerSpider(scrapy.Spider):
    name = 'nwinners_full'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_laureates"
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
```

1.  使用从`process_winner_li`抓取的链接（`wdata['link']`）发起对获奖者传记页面的请求。
2.  设置回调函数来处理响应。
3.  创建Scrapy `Item`对象来存储诺贝尔奖数据，并用刚从`process_winner_li`抓取的数据初始化。该`Item`数据附加到请求的元数据中，以便任何响应都能访问它。
4.  通过生成请求，我们将`parse`方法转变为可消费请求的生成器。
5.  此方法处理传记链接请求的回调。为了将抓取的数据添加到Scrapy `Item`中，我们首先从`response`元数据中检索它。

我们在"抓取个人传记页面"中对维基百科页面的研究表明，需要从获奖者传记页面定位其维基数据链接，并用它生成请求。然后我们将从响应中抓取日期、地点和性别数据。

示例4-5展示了用于抓取获奖者传记数据的两个方法：`parse_bio`和`parse_wikidata`。`parse_bio`使用抓取的维基数据链接请求维基数据页面，就像在`parse`方法中那样生成`request`。在请求链的末端，`parse_wikidata`检索项目并填充从维基数据获取的所有可用字段，最终将项目生成给Scrapy。

##### 示例4-5. 解析获奖者传记数据

```python
# ...

def parse_bio(self, response):

    item = response.meta['item']
    href = response.xpath("//li[@id='t-wikibase']/a/@href")
        .extract()
    if href:
        url = href[0]
        wiki_code = url.split('/')[-1]
        request = scrapy.Request(href[0],
                        callback=self.parse_wikidata,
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
        code_block = response.xpath('//*[@id="%s"]' % (prop['code']))
        # continue if the code_block exists
        if code_block:
            # We can use the css selector, which has superior class
            # selection
            values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property
            # (e.g. '10 August 1879')
            value = values[0]
            prop_sel = value.xpath('.%s/text()'%link_html)
            if prop_sel:
                item[prop['name']] = prop_sel[0].extract()
```

1.  提取图4-5中识别的维基数据链接。
2.  从URL中提取维基代码，例如 http://wikidata.org/wiki/O155525 → Q155525。
3.  使用维基数据链接生成请求，将爬虫的`parse_wikidata`作为回调函数来处理响应。
4.  这些是我们之前找到的属性代码（见图4-6），名称对应Scrapy项目`NWinnerItem`中的字段。`link`属性为True的项目包含在`<a>`标签中。
5.  最后我们生成项目，此时应已包含从维基百科获取的所有目标数据。

请求链建立后，让我们检查爬虫是否抓取了所需数据：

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
```

情况看起来不错。除了`born_in`字段（该字段依赖于维基百科诺贝尔奖得主主列表中带有星号的姓名），我们正在获取所有目标数据。这个数据集现在已准备好在接下来的章节中由Pandas进行清洗。

既然我们已经抓取了诺贝尔奖得主的基本传记数据，现在让我们去抓取剩余的目标：一些传记正文文本，以及这位伟大男性或女性的照片（如果有的话）。

### Scrapy管道

为了给我们的诺贝尔奖可视化增添一点个性，最好能有一些传记文本和获奖者的照片。维基百科的传记页面通常提供这些东西，所以让我们去抓取它们。

到目前为止，我们抓取的数据都是文本字符串。为了抓取各种格式的图片，我们需要使用Scrapy *管道*。**管道**提供了一种对我们已抓取项目进行后处理的方式，你可以定义任意数量的管道。你可以编写自己的管道，也可以利用Scrapy已经提供的管道，比如我们将要使用的`ImagesPipeline`。

最简单的形式下，管道只需定义一个`process_item`方法。该方法接收抓取的项目和爬虫对象。让我们编写一个小管道，使用我们现有的`nwinners_full`爬虫来传递项目，以拒绝没有性别的诺贝尔奖得主（这样我们就可以省略授予组织而非个人的奖项）。首先，我们在项目的pipelines.py模块中添加一个DropNonPersons管道：

```python
# nobel_winners/nobel_winners/pipelines.py

# Define your item pipelines here
#
# Don't forget to add your pipeline to the ITEM_PIPELINES setting
# See: http://doc.scrapy.org/en/latest/topics/item-pipeline.html

from scrapy.exceptions import DropItem


class DropNonPersons(object):
    """ Remove non-person winners """

    def process_item(self, item, spider):
        if not item['gender']:
            raise DropItem("No gender for %s"%item['name'])
        return item
```

如果我们抓取的项目在Wikidata中未能找到性别属性，它很可能是一个组织，比如红十字会。我们的可视化专注于个人获奖者，因此这里我们使用DropItem从输出流中移除该项目。

我们需要将项目返回给后续管道或由Scrapy保存。

如pipelines.py文件头所述，为了将此管道添加到我们项目的爬虫中，我们需要在settings.py模块中注册它，将其添加到管道字典并设置为激活状态（1）：

```python
# nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons':300}
```

现在我们已经掌握了管道的基本工作流程，让我们为项目添加一个有用的管道。

### 使用管道抓取文本和图像

我们现在想要抓取获奖者的传记和照片（见图4-1），如果有的话。我们可以使用与上一个爬虫相同的方法抓取传记文本，但照片最好通过图像管道来处理。

我们可以轻松编写自己的管道来获取抓取的图像URL，从维基百科请求它并保存到磁盘，但要正确完成需要一些技巧。例如，我们希望避免重新下载最近已下载或期间未更改的图像。能够灵活指定图像存储位置是一个有用的功能。最好还能选择将图像转换为通用格式（例如JPG或PNG）或生成缩略图。幸运的是，Scrapy提供了一个`ImagesPipeline`对象，具备所有这些功能甚至更多。这是其媒体管道之一，还包括一个用于处理通用文件的`FilesPipeline`。

我们可以将图像和传记文本抓取添加到现有的`nwinners_full`爬虫中，但这开始变得有点庞大，并且将这些特征数据与更正式的类别分开是有意义的。因此，我们将创建一个名为`nwinners_minibio`的新爬虫，它将重用上一个爬虫`parse`方法的部分内容，以便遍历诺贝尔奖得主。

通常，创建Scrapy爬虫时，我们的首要任务是获取抓取目标的xpath——在这种情况下，如果有的话，就是获奖者传记文本的第一部分和他们的照片。为此，我们启动Chrome Elements并浏览传记页面的HTML源代码，寻找图4-8所示的目标。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_142_0.png)

图4-8。我们传记抓取的目标元素：传记的第一部分（A），由一个停止点（B）标记，以及获奖者的照片（C）

```html
<div id="mw-content-text">
  <div class="mw-parser-output">
    ...
    <table class="infobox biography vcard">...</table>
    ...
    <p>...</p>
    <p>...</p>
    <p>...</p>
    <div id="toc">...</div>
    ...
  </div>
</div>
```

使用Chrome Elements调查发现，传记文本（图4-8 A）包含在class为`mw-parser-output`的`div`的子段落中，该`div`是id为`mw-content-text`的`div`的子元素。这些段落夹在class为`infobox`的`table`和id为`toc`的目录`div`之间。我们可以使用xpath的`following-sibling`和`preceding-sibling`操作符来构建一个选择器，以捕获目标段落：

```python
ps = response.xpath(
  '//*[@id="mw-content-text"]/div/table/following-sibling::p'
  '[not(preceding-sibling::div[@id="toc"])]').extract()
```

所有在id为`mw-content-text`的div的子div中第一个表格之后的段落...排除（not）所有具有id为`toc`的前置兄弟`div`的段落。

使用scrapy shell测试表明，它能一致地捕获诺贝尔奖得主的简短传记。

进一步探索获奖者页面显示，他们的照片（图4-8 C）包含在class为`infobox`的表格中，并且是该表格中唯一的图像标签（`<img>`）：

```html
<table class="infobox biography vcard">
  ...
    <img alt="Francis Crick crop.jpg" src="//upload..." />
  ...
</table>
```

xpath `//table[contains(@class,"infobox")]//img/@src` 将获取图像的源地址。

与我们的第一个爬虫一样，我们首先需要声明一个Scrapy `Item`来保存我们抓取的数据。我们将抓取获奖者的传记链接和姓名，我们可以用它们作为图像和文本的标识符。我们还需要一个地方来存储我们的`image-urls`（尽管我们只抓取一张传记图像，我将涵盖多图像用例）、生成的图像引用（文件路径）以及一个`bio_image`字段来存储我们感兴趣的特定图像：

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
```

现在我们重用对诺贝尔奖得主的抓取循环（详见**示例4-4**），这次产生一个对我们新的`get_mini_bio`方法的请求，该方法将抓取图像URL和传记文本：

```python
class NWinnerSpiderBio(scrapy.Spider):

    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_"
        "laureates_by_country"
    ]

    def parse(self, response):
```

### 为多个爬虫指定管道

在 `settings.py` 中启用的管道会应用于我们 Scrapy 项目中的所有爬虫。通常，如果你有多个爬虫，你希望能够按爬虫指定应用哪些管道。有多种方法可以实现这一点，但我见过的最佳实践是使用爬虫的 `custom_settings` 类属性来设置 `ITEM_PIPELINES` 字典，而不是在 `settings.py` 中设置。以我们的 `nwinners_minibio` 爬虫为例，这意味着需要像这样调整 `NWinnerSpiderBio` 类：

```python
class NWinnerSpiderBio(scrapy.Spider):
    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
      "http://en.wikipedia.org/wiki"
      "List_of_Nobel_laureates_by_country"
    ]

    custom_settings = {
        'ITEM_PIPELINES':
        {'nobel_winners.pipelines.NobelImagesPipeline':1}
    }

    # ...
```

现在，`NobelImagesPipeline` 管道将仅在抓取诺贝尔奖得主传记时应用。

## 总结

在本章中，我们创建了两个 Scrapy 爬虫，它们成功抓取了诺贝尔奖得主的简单统计数据集以及一些传记文本（并在可用时获取了照片，为统计数据增添了一些色彩）。Scrapy 是一个强大的库，它能处理全功能爬虫所需的一切。虽然与使用 BeautifulSoup 进行一些 hack 相比，其工作流程需要更多的实现工作，但 Scrapy 的功能要强大得多，并且随着你爬虫目标的增加，它会真正发挥其价值。

我们的 `get_mini_bio` 方法会将任何可用的照片 URL 添加到 `image_urls` 列表中，并将传记的所有段落（直到 `<p> </p>` 停止点）添加到项目的 `mini_bio` 字段中：

```python
def get_mini_bio(self, response):
    """ Get the winner's bio-text and photo """

    BASE_URL_ESCAPED = 'http:\/\/en.wikipedia.org'
    item = response.meta['item']
    item['image_urls'] = []
    img_src = response.xpath(
    '//table xpath')

    ps = response.xpath(
        '//*[@id="mw-content-text"]/div/table/following-'
        'sibling::p[not(preceding-sibling::div[@id="toc"])]').extract()

    # Concatenate the biography paragraphs for a mini_bio
    # string
    mini_bio = ''
    for p in ps:
        mini_bio += p
        # correct for wiki-links
        mini_bio = mini_bio.replace('href="/wiki', 'href="'
                + BASE_URL + '/wiki"')
        mini_bio = mini_bio.replace('href="#',
            'href="' + item['link'] + '#"')
        item['mini_bio'] = mini_bio
        yield item
```

1.  定位 `infobox` 类表格中的第一张（也是唯一一张）图片，并获取其源（`src`）属性（例如，`<img src=//upload.wikimedia.org/…/Max.Perutz.jpg…>`）。
2.  在兄弟元素夹层中抓取我们的迷你传记段落。
3.  将维基百科的内部 href（例如，`/wiki/…`）替换为我们的可视化所需的完整地址。

定义好我们的传记抓取爬虫后，我们需要创建其配套的管道，该管道将把抓取到的图片 URL 转换为保存的图片。我们将使用 Scrapy 的图片管道来完成这项工作。

示例 4-6 中展示的 `ImagesPipeline` 有两个主要方法：`get_media_requests`，它为图片 URL 生成请求；以及 `item_completed`，在请求被消费后调用。

#### 示例 4-6. 使用图片管道抓取图片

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
```

1.  这会获取我们的 *nwinners_minibio* 爬虫抓取到的任何图片 URL，并为其内容生成一个 HTTP 请求。
2.  在图片 URL 请求发出后，结果会传递给 `item_completed` 方法。
3.  这个 Python 列表推导式会过滤结果元组列表（形式为 `[(True, Image), (False, Image) …]`），筛选出成功的那些，并将其相对于 `settings.py` 中 `IMAGES_STORE` 变量指定目录的文件路径存储起来。
4.  我们使用 Scrapy 的 item adapter，它为处理支持的 item 类型提供了一个通用接口。

现在我们已经定义了爬虫和管道，只需将管道添加到我们的 `settings.py` 模块，并将 `IMAGES_STORE` 变量设置为我们想要保存图片的目录：

```python
# nobel_winners/nobel_winners/settings.py

...
ITEM_PIPELINES = {'nobel_winners.pipelines'
    '.NobelImagesPipeline':300}
IMAGES_STORE = 'images'
```

让我们从项目的 *nobel_winners* 根目录运行我们的新爬虫，并检查其输出：

```
$ scrapy crawl nwinners_minibio -o minibios.json
...
2021-12-13 17:18:05 [scrapy.core.scraper] DEBUG: Scraped from
<200 https://en.wikipedia.org/wiki/C%C3%A9sar_Milstein>

{'bio_image':
'full/65ac9541c305ab4728ed889385d422a2321a117d.jpg',
 'image_urls': ['http://upload.wikimedia...
        150px-Milstein_lnp_restauraci%C3%B3n.jpg'],
 'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'mini_bio': '<p><b>César Milstein</b>, <a ...'

'href="http://en.wikipedia.org/wiki/Order_of_the_...'
        'title="Order of the Companions of Honour">CH</a>'
'href="http://en.wikipedia.org/wiki/Royal_Society'
'Society">FRS</a><sup id="cite_ref-frs_2-1"
class'...>
'href="http://en.wikipedia.org/wiki/C%C3%A9sar_Mi'
'(8 October 1927 – 24 March 2002) was an <a ...>'
'href="http://en.wikipedia.org/wiki/Argentine" '
...
```

爬虫正在正确地抓取迷你传记，并使用其图片管道获取诺贝尔奖得主的照片。图片已存储在 `image_urls` 中并被成功处理，加载了存储在我们通过 `IMAGE_STORE` 指定的 *images* 目录中的 JPG 文件，其相对路径为（`full/a5f763b828006e704cb291411b8b643bfb1886c.jpg`）。文件名恰好是图片 URL 的 SHA1 哈希值，这使得图片管道可以检查现有图片，从而防止冗余请求。

快速列出我们的 images 目录，可以看到一系列不错的维基百科诺贝尔奖得主图片，准备好在我们的 Mapped 网页可视化中使用：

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

正如我们将在[待补充链接]中看到的，我们将把这些图片放入我们 Web 应用的 *static* 文件夹中，准备好通过获奖者的 `bio_image` 字段进行访问。

手头有了图片和传记文本，我们已经成功抓取了本章开头为自己设定的所有目标（参见示例 4-1 和图 4-1）。现在，在借助 Pandas 清理这些不可避免的脏数据之前，让我们先做一个快速总结。

```python
filename = response.url.split('/')[-1]
h3s = response.xpath('//h3')

for h3 in h3s:
    country = h3.xpath('span[@class="mw-headline"]'
    'text()').extract()
    if country:
        winners = h3.xpath('following-sibling::ol[1]')
        for w in winners.xpath('li'):
            wdata = {}
            wdata['link'] = BASE_URL + \
            w.xpath('a/@href').extract()[0]
            # Process the winner's bio page with
            # the get_mini_bio method
            request = scrapy.Request(wdata['link'],
                        callback=self.get_mini_bio)
            request.meta['item'] =
            NWinnerItemBio(**wdata)
            yield request
```

所有 Scrapy 爬虫都遵循此处演示的标准流程，在你编写几个爬虫后，这个工作流程应该会变得常规化。

我希望本章已经传达了网络爬虫那种相当 hacky（巧妙但非正统）的、迭代的本质，以及从网络上常见的、看似毫无希望的数据堆中提取出相对干净数据时所能获得的那种静谧的满足感。事实是，现在以及可预见的未来，绝大多数有趣的数据（数据可视化艺术与科学的燃料）都以一种无法用于本书所关注的基于 Web 的可视化的形式被禁锢着。从这个意义上说，爬虫是一种解放性的努力。

我们爬取的数据，其中大部分经过人工编辑，肯定会有一些错误——从格式错误的日期到分类异常再到缺失字段。让这些数据变得可用是接下来基于 Pandas 的章节的重点。但首先，我们需要对 Pandas 及其构建块 NumPy 进行一点介绍。

- 1. 有关平台特定的详细信息，请参阅 [Scrapy 安装文档](https://docs.scrapy.org/en/latest/intro/install.html)。
- 2. 有一些方便的在线工具可用于测试正则表达式，其中一些是特定于编程语言的。[Pyregex](http://www.pyregex.com/) 是一个很好的 Python 工具，并附带了一个方便的备忘单。
- 3. 作者曾因这个移除而吃过苦头。
- 4. 有关维基百科争议管理的见解，请参阅[此处](https://en.wikipedia.org/wiki/Wikipedia:Dispute_resolution)。
- 5. 严格来说，维基百科社区一直在进行编辑，但基本细节在下一组奖项公布之前应该是稳定的。
- 6. 有关 Python 生成器和 `yield` 用法的精彩概述，请参阅 [Jeff Knupp 的博客](https://jeffknupp.com/)，“[我所知道的关于 Python 的一切](https://jeffknupp.com/blog/2013/04/07/improve-your-python yield-part-1/)”。

## 第 5 章 NumPy 简介

> **致早期发布读者的说明**
>
> 通过早期发布电子书，您可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此您可以在这些书籍正式发布之前很久就利用这些技术。
>
> 这将是最终书籍的第七章。
>
> 如果您对我们如何改进本书的内容和/或示例有意见，或者您在本章中注意到缺失的材料，请通过 sevans@oreilly.com 联系编辑。

本章旨在向不熟悉的人介绍数值 Python 库（NumPy）。NumPy 是 Pandas 的关键构建块，Pandas 是一个强大的数据分析库，我们将在接下来的章节中使用它来清理和探索我们最近爬取的诺贝尔奖数据集（参见第 4 章）。要充分利用 Pandas，对 NumPy 的核心元素和原理有基本的理解很重要。因此，本章的重点是为接下来的 Pandas 介绍奠定基础。

NumPy 是一个 Python 模块，允许访问非常快速的多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。¹ Python 在处理大量数据时的原生性能相对较慢，但 NumPy 允许你一次性对大型数组执行并行操作，使其速度非常快。鉴于 NumPy 是大多数重量级 Python 数据处理库（包括 Pandas）的主要构建块，很难反驳其作为 Python 数据处理世界关键支柱的地位。

除了 Pandas，NumPy 巨大的生态系统还包括科学 Python（SciPy），它用硬核的科学和工程模块补充了 NumPy；Scikit-learn，它在分类和特征提取等领域添加了许多现代机器学习算法；以及许多其他使用 NumPy 多维数组作为其主要数据对象的专业库。从这个意义上说，掌握基本的 NumPy 可以极大地扩展你在数据处理领域的 Python 能力。

理解 NumPy 的关键在于其数组。如果你理解这些数组的工作原理以及如何操作它们，那么其他很多东西应该就能轻松跟上。² 接下来的几节将涵盖基本的数组操作以及一些 NumPy 实际应用的例子，为第 6 章介绍 Pandas 数据集做铺垫。

### NumPy 数组

NumPy 中的一切都围绕其同质的、多维的 `ndarray` 对象构建。对这些数组的操作使用非常快速的编译库执行，使 NumPy 能够大幅超越原生 Python。除了其他功能外，你可以对这些数组执行标准算术运算，就像处理 Python 的 `int` 或 `float` 一样。³ 在下面的代码中，整个数组可以像添加两个整数一样轻松快速地与自身相加：

```python
import numpy as np  # ①

a = np.array([1, 2, 3])  # ②
a + a
# output array([2, 4, 6])
```

- ① 使用 NumPy 库的标准方式，远优于 `"from numpy import *"`。⁴ 自动将 Python 数字列表转换为数组。
- ②

在幕后，NumPy 可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（二维数组）。

NumPy `ndarray` 的关键属性是其维度数（`ndim`）、形状（`shape`）和数值类型（`dtype`）。同一组数字数组可以就地重塑，这有时会涉及改变数组的维度数。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个 `print_array_details` 方法来输出关键的数组属性：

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

使用 `reshape` 方法，我们可以改变 `a` 的形状和维度数。让我们将 `a` 重塑为一个由两个四元素数组组成的二维数组：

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

形状和数值类型可以在创建数组时指定，也可以在之后指定。更改数组数值类型的最简单方法是使用 astype 方法创建一个具有新类型的调整大小的副本。⁵

```python
In [0]: x = np.array([[1, 2, 3], [4, 5, 6]], np.int32)
In [1]: x.shape
Out[1]: (2, 3)
In [2]: x.shape = (6,)
In [3]: x
Out[3]: array([1, 2, 3, 4, 5, 6], dtype=int32)
In [4]: x = x.astype('int64')
In [5]: x.dtype
Out[5]: dtype('int64')
```

数组会将嵌套的数字列表转换为适当形状的多维形式。

### 创建数组

除了使用数字列表创建数组外，NumPy 还提供了一些实用函数来创建具有特定形状的数组。zeros 和 ones 是最常用的函数，用于创建预填充的数组。这里有几个例子。请注意，这些方法的默认 dtype 是 64 位浮点数（float64）：

```python
In [32]: a = np.zeros([2,3])
In [33]: a
Out[33]:
array([[ 0.,   0.,   0.],
       [ 0.,   0.,   0.]])

In [34]: a.dtype
Out[34]: dtype('float64')

In [35]: np.ones([2, 3])
Out[35]:
array([[ 1.,   1.,   1.],
       [ 1.,   1.,   1.]])
```

更快的 empty 方法只获取一个内存块，没有填充开销，将初始化留给你（请谨慎使用）：

```python
empty_array = np.empty((2,3)) # create an uninitialized array

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 random，它与一些有用的兄弟函数一起位于 NumPy 的 random 模块中。这会创建一个具有指定形状的随机数组：

```python
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,   0.94934859,   0.98379541],
       [ 0.10407003,   0.35752882,   0.62971186]])
```

一个 2×3 的随机数数组，范围在 0 <= x < 1 之间。

方便的 linspace 在指定区间内创建指定数量的均匀间隔的样本。arange 类似，但使用步长参数。

```python
np.linspace(2, 10, 5) # 5 numbers in range 2-10
Out: array([2., 4., 6., 8., 10.])

np.arange(2, 10, 2) # from 2 to 10 (exclusive) with step-size 2.
Out: array([2, 4, 6, 8])
```

请注意，与`arange`不同，`linspace`包含上限值，并且数组的数据类型默认为`float64`。

## 数组索引与切片

一维数组的索引和切片方式与Python列表非常相似：

```python
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # Out: 3
a[3:5] # Out: array([4, 5])
# 将0到4之间每隔一个的元素设为0
a[:4:2] = 0 # Out: array([0, 2, 0, 4, 5, 6])
a[::-1] # Out: array([6, 5, 4, 0, 2, 0]), 反转
```

多维数组的索引方式与*一维*形式类似。每个维度都有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。⁶ 图5-1展示了其工作原理。

```python
import numpy as np

a = np.arange(16, dtype='int32')
a = a.reshape([2, 2, 4])
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_157_0.png)

请注意，如果选择元组中的对象数量少于维度数，则假定剩余维度被完全选中（:）。省略号（...）也可以用作完全选择所有索引的简写，会扩展为所需数量的:对象。我们将使用一个三维数组来演示：

```python
a = np.arange(8)
a.shape = (2, 2, 2)
a
```

```
Out:
array([[[0, 1],
        [2, 3]],

       [[4, 5],
        [6, 7]]])
```

NumPy有一个方便的`array_equal`方法，它通过形状和元素来比较数组。我们可以用它来展示以下数组选择的等价性，取轴0的第二个子数组：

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
# 取子数组的第一个元素
# array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## 一些基本操作

NumPy数组真正酷的一点是，你可以像处理普通数值变量一样，执行基本（以及不那么基本）的数学运算。图5-2展示了在二维数组上使用一些重载的算术运算符。简单的数学运算会应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像处理单个数字一样轻松地操作数组，是NumPy的一大优势，也是其强大表达力的重要组成部分。

```python
a = np.array([1, 2, 3, 4, 5, 6])
a = a.reshape([2, 3])
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_159_0.png)

布尔运算符的工作方式与算术运算符类似。正如我们将在下一章看到的，这是创建Pandas中常用的布尔掩码的一种非常有用的方法。这里有一个小例子：

```python
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
           , dtype=bool)
```

数组还有许多有用的方法，其中一部分在示例5-1中进行了演示。你可以在NumPy官方文档中找到全面的介绍。

### 示例5-1. 一些数组方法

```python
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])

a.min(axis=1)
# array([0, 4])
a.sum(axis=0)
# array([4, 6, 8, 10])
a.mean(axis=1)  # ①
# array([ 1.5, 5.5 ])
a.std(axis=1)   # ②
# array([1.11803399, 1.11803399])  # 沿第二轴的平均值
# [0, 1, 2, 3]的标准差，...
```

还有大量的内置数组函数。示例5-2演示了其中一部分，你可以在NumPy官方网站上找到NumPy内置数学例程的完整列表。

### 示例5-2. 一些NumPy数组数学函数

```python
# 三角函数
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # 弧度转角度
# Out: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
# Out: array([  1.22464680e-16,   1.00000000e+00,
#              7.07106781e-01,   5.00000000e-01])

# 四舍五入
np.round(sin_a, 7) # 四舍五入到7位小数
# Out: array([ 0.,  1.,  0.7071068,  0.5 ])

# 求和、求积、求差
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])

np.cumsum(a, axis=1) # 沿第二轴的累积和
# array([[ 0,   1,   3,   6],
#        [ 4,   9,  15,  22]])

np.cumsum(a) # 不指定轴参数，数组会被展平
# array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

> 注意sin(pi)的浮点舍入误差。

## 创建数组函数

无论你使用的是Pandas还是众多Python数据处理库之一，如Scipy、scikit-learn或PyTorch，所使用的核心数据结构很可能都是NumPy的`array`。因此，能够编写小型的`array`处理函数，是数据处理工具包和数据可视化工具链的一大补充。通常，简短的网络搜索就能找到社区解决方案，但自己动手编写不仅能带来很大的满足感，也是学习的好方法。让我们看看如何利用NumPy的`array`来计算移动平均。移动平均是基于最后*n*个值的移动窗口计算的一系列平均值，其中*n*是可变的，也称为*移动平均*或*滚动平均*。

## 计算移动平均

示例5-3展示了在NumPy一维数组上计算移动平均所需的几行代码。如你所见，它简洁明了，但那几行代码中包含了不少内容。让我们分解一下。

### 示例5-3. 使用NumPy计算移动平均

```python
def moving_average(a, n=3):
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

该函数接收一个数组*a*和一个数字*n*，用于指定移动窗口的大小。

我们首先使用NumPy的内置方法计算数组的累积和。

```python
a = np.arange(6)
# array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
Out: array([0, 1, 3, 6, 10, 15])
```

从累积和数组的第*n*个索引开始，我们对所有*i*减去第*i*−*n*个值，这意味着*i*现在包含了*a*最后*n*个值的和（包含*i*本身）。这里有一个窗口大小为三的例子：

```python
# a = array([0, 1, 2, 3, 4, 5])
# csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
# csum = array([0, 1, 3, 6, 9, 12])
```

将数组a与最终数组csum进行比较，索引5现在是窗口[3, 4, 5]的和。

因为移动平均只对索引（*n*−1）及之后的值有意义，所以只需返回这些值，除以窗口大小*n*即可得到平均值。

`moving_average`函数需要一点时间来理解，但它是NumPy数组和`array`切片所能实现的简洁性和表达力的一个好例子。你可以用纯Python轻松编写这个函数，但它可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

使用该函数：

```python
a = np.arange(10)
moving_average(a, 4)
Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

## 总结

本章奠定了NumPy的基础，重点介绍了其构建块——NumPy数组或`ndarray`。熟练掌握NumPy是任何处理数据的Python开发者的核心技能。它支撑着Python大部分核心数据处理栈，因此仅凭这一点，你就应该熟练掌握其数组操作。

熟悉NumPy将使Pandas的工作变得更加轻松，并将丰富的NumPy科学、工程、机器学习和统计算法生态系统引入你的Pandas工作流。尽管Pandas将其NumPy数组隐藏在诸如`DataFrame`和`Series`等数据容器之后，这些容器经过调整以处理异构数据，但它们在大多数情况下表现得像NumPy数组，并且通常会在被要求时做正确的事情。知道`ndarray`是其核心，也有助于你为Pandas构建问题——最终请求的数据操作必须与NumPy良好配合。既然我们已经掌握了其构建块，让我们看看Pandas如何将同构的NumPy数组扩展到异构数据领域，这也是大部分数据可视化工作发生的地方。

> Python脚本化的易用性是以牺牲原始速度为代价的。通过封装快速的底层库，像NumPy这样的项目旨在实现简单、无冗余的编程和惊人的性能。性能。

- 2 NumPy 用于实现一些非常高级的数学运算，因此不要期望能理解在网上看到的所有内容——只需理解其基本构建块即可。
- 3 这假设数组满足形状和类型约束。
- 4 使用 * 将所有模块变量导入你的命名空间几乎总是一个坏主意。
- 5 一种更节省内存且性能更高的方法涉及操作数组的视图，但这确实需要一些额外的步骤。请参阅这篇 Stack Overflow 文章，了解一些示例以及对优缺点的讨论。
- 6 有一种简写的点表示法（例如，[..1:3]）可以选择所有索引。
- 7 NumPy 有一个 convolve 方法，这是计算简单移动平均值最简单的方法，但指导性较差。此外，Pandas 为此提供了许多专门的方法。

## 第 6 章 Pandas 简介

> **致早期发布读者的说明**
>
> 通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。
>
> 这将是最终书籍的第八章。
>
> 如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 sevans@oreilly.com。

Pandas 是我们数据可视化工具链中的关键元素，因为我们将使用它来清理和探索我们最近抓取的数据集（参见第 4 章）。上一章介绍了 NumPy，这是 Pandas 基础的 Python 数组处理库。在我们继续应用 Pandas 之前，本章将介绍其关键概念，并展示它如何与现有数据文件和数据库表交互。你接下来的 Pandas 学习将在接下来的几章中通过实践进行。

### 为什么 Pandas 是为数据可视化量身定制的

拿任何数据可视化来说，无论是基于网络的还是印刷的，其中可视化的数据很可能曾经以行-列形式存储在像 Excel 这样的电子表格、CSV 文件或 HDF5 中。当然，有些可视化，比如网络图，行-列数据并不是最佳形式，但它们只占少数。Pandas 专为操作行-列数据表而设计，其核心数据类型 `DataFrame` 最好被理解为一个非常快速的、可编程的电子表格。

### 为什么开发 Pandas

Pandas 由 Wes Kinney 于 2008 年首次公开，旨在解决一个特定问题——即虽然 Python 在操作数据、处理数据和准备数据方面非常出色，但在数据分析和建模方面却很薄弱，当然与 R 这样的巨头相比。

Pandas 旨在处理像行-列电子表格中那样的异构数据，但它巧妙地利用了 Python NumPy 的一些速度，NumPy 最初是为数学家、物理学家、计算机图形学等使用的同质数值数组而设计的。结合功能强大的 IPython 解释器和 Matplotlib 绘图库（及其家族），Pandas 代表了一流的交互式数据分析工具。由于它是 NumPy 生态系统的一部分，其数据建模可以轻松地通过 SciPy、Statsmodel 和 Scikit-learn 等库进行增强，仅举几例。

### 异构数据和测量分类

我将在下一节介绍 Pandas 的核心概念，重点关注 `DataFrame` 以及如何通过常见的数据存储（CSV 文件和 SQL 数据库）将数据导入和导出。但首先，让我们稍微偏离一下，思考一下我们真正指的是什么，即 Pandas 旨在处理的异构数据集，这些数据集是数据可视化人员的主要工作对象。

很可能，一个可视化，比如用于说明文章或现代网络仪表板的条形图或折线图，呈现的是现实世界测量的结果，例如商品价格随时间的变化、一年内降雨量的变化、按种族群体划分的投票意向等等。这些测量可以大致分为两组：数值型和分类型。数值型可以分为区间尺度和比率尺度，分类型又可以分为名义测量和顺序测量。这为数据可视化人员提供了四种广泛的观察类别。

让我们以一组推文为例来阐述这些测量类别。每条推文都有各种数据字段：

```json
{
    "text": "#Python and #JavaScript sitting in a tree...",
    "id": 2103303030333004303,
    "favorited": true,
    "filter_level": "medium",
    "created_at": "Wed Mar 23 14:07:43 +0000 2015",
    "retweet_count": 23,
    "coordinates": [-97.5, 45.3]
    ...
}
```

- 1. `text` 和 `id` 字段是唯一标识符。前者可能包含分类信息（例如，包含 #Python 标签的推文类别），后者可能用于创建类别（例如，转发此推文的所有用户集合），但它们本身并不是可直接可视化的字段。
- 2. `favorited` 是布尔值，属于分类信息，将推文分为两组。这算作一个*名义*类别，因为它可以被计数但不能排序。
- 3. `filter_level` 也是分类信息，但它是顺序的。过滤级别有一个顺序：低→中→高。
- 4. `created_at` 字段是一个时间戳，是区间尺度上的数值。我们可能希望按此尺度对推文进行排序，Pandas 会自动完成此操作，然后可能将其分组到更宽的区间中，比如按天或按周。同样，Pandas 使这变得轻而易举。
- 5. `retweet_count` 同样是数值尺度，但它是比率尺度。比率尺度与区间尺度不同，它有一个有意义的零概念——在这种情况下，表示没有转发。另一方面，我们的 `created_at` 时间戳可以有一个任意的基准（例如，unix 时间或公历公元 0 年），这与温度尺度非常相似，0 摄氏度等于 173 开尔文。
- 6. `coordinates`（如果可用）有两个数值尺度，分别表示经度和纬度。虽然经度是从格林威治子午线任意选取的（这是大英帝国的历史遗留物），但纬度从赤道开始则不是任意的，因为地球的极点消除了歧义。然而，两者都是区间尺度，因为谈论度数的比率没有太大意义。

因此，我们这条不起眼的推文字段的一小部分就包含了涵盖所有公认测量分类的异构信息。NumPy 数组通常用于同质的数值计算，而 Pandas 则旨在处理分类数据、时间序列以及反映现实世界数据异构性的项目。这使其非常适合数据可视化。

既然我们知道了 Pandas 旨在处理的数据类型，让我们看看它使用的数据结构。

## DataFrame

Pandas 会话的第一步通常是将一些数据加载到 `DataFrame` 中。我们将在后面的章节中介绍各种实现方式。现在，让我们从文件中读取我们的 *nobel_winners.json* JSON 数据。`read_json` 返回一个 `DataFrame`，它从指定的 JSON 文件解析而来。按照惯例，`DataFrame` 变量以 `df` 开头：

```python
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

有了我们的 `DataFrame`，让我们检查其内容。获取 `DataFrame` 行-列结构的一种快速方法是使用其 `head` 方法显示（默认情况下）前五项。图 6-1 显示了来自 IPython（或 Jupyter）Notebook 的输出，其中 `DataFrame` 的关键元素被突出显示。

```
In [4]: df.head()
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_168_0.png)

### 索引

DataFrame 的列由一个 columns 属性索引，这是一个 Pandas 索引实例。让我们选择图 6-1 中的列：

```
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

最初，Pandas 行有一个单一的数值索引（如果需要，Pandas 可以处理多个索引），可以通过 index 属性访问。默认情况下，这是一个节省内存的 RangeIndex：

## 行与列

`DataFrame`的行与列以**Pandas `Series`**形式存储，这是NumPy数组的异构对应物。它们本质上是带标签的一维数组，可包含从整数、字符串、浮点数到Python对象和列表的任何数据类型。

从`DataFrame`中选取行有两种方式。我们已见过按标签选取的`loc`方法，还有按位置选取的`iloc`方法。因此要选取图6-1中的行，我们获取第二行：

```
In [4] df.iloc[2]
Out[4]:
name                                            Vladimir Prelog
*
born_in                                          Bosnia and
Herzegovina
category
Chemistry
country
date_of_birth                                   July 23,
1906
...
year
1975
Name: 2, dtype: object
```

你可以使用点符号¹或通过关键字字符串进行常规数组访问来获取`DataFrame`的列。这将返回一个Pandas `Series`，其中包含所有列字段并保留其`DataFrame`索引：

```
In [9] gender_col = df.gender # 或 df['gender']
In [10] type(gender_col)
Out[10] pandas.core.series.Series
In [11] gender_col.head() # 获取Series的前五项
Out[11]:
0     male #索引，对象
1     male
2     male
3     None
4     male
Name: gender, dtype: object
```

## 选择分组

```
cat_groups = df.groupby('category')
cat_groups
#Out[-] <pandas.core.groupby.generic.DataFrameGroupBy object ...>

cat_groups.groups.keys()
#Out[-]: dict_keys(['', 'Chemistry', 'Economics', 'Literature',\n#                    'Peace', 'Physics', 'Physiology or Medicine'])
```

```
In [14] phy_group = cat_groups.get_group('Physics')
In [15] phy_group.head()
Out[15]:
                     name born_in category  country    date_of_birth
\ 
13   François Englert           Physics  Belgium  6 November 1932
19        Niels Bohr           Physics  Denmark  7 October 1885
23   Ben Roy Mottelson           Physics  Denmark    July 9, 1926
24        Aage Bohr           Physics  Denmark    19 June 1922
47     Alfred Kastler           Physics   France     3 May 1902
 ...
```

选择行子集的另一种方法是使用布尔掩码创建新的`DataFrame`。你可以对`DataFrame`中的所有行应用布尔运算符，其方式与对NumPy数组的所有成员应用布尔运算符非常相似：

```
In [16] df.category == 'Physics'
Out[16]:
0     False
1     False
    ...
1047   True
    ...
```

然后可以将生成的布尔掩码应用于原始`DataFrame`以选择其行的子集：

```
In [17]: df[df.category == 'Physics']
Out[17]:
                     name    born_in category   country  \n13   François Englert              Physics  Belgium
19        Niels Bohr              Physics  Denmark
23   Ben Roy Mottelson              Physics  Denmark
```

| 24 | Aage Bohr | Physics | Denmark |
| ... |  |  |  |
| 1047 | Brian P. Schmidt | Physics | Australia |
| ... |  |  |  |

我们将在接下来的章节中介绍更多数据选择的示例。现在，让我们看看如何从现有数据创建`DataFrame`以及如何保存数据框操作的结果。

## 创建和保存DataFrame

创建`DataFrame`最简单的方法是使用Python字典。这也是你不会经常使用的方法，因为你很可能会从文件或数据库中访问数据。尽管如此，它仍有其用例。

默认情况下，我们单独指定列，在以下示例中创建三行，包含name和category列。

```
df = pd.DataFrame({
    'name': ['Albert Einstein', 'Marie Curie',\n'William Faulkner'],
    'category': ['Physics', 'Chemistry', 'Literature']
})
```

我们可以使用`from_dict`方法来使用我们偏好的基于记录的对象数组。`from_dict`有一个`orient`参数，允许我们指定类似记录的数据，但Pandas足够智能，可以推断出数据形式：

```
df = pd.DataFrame.from_dict([
    {'name': 'Albert Einstein', 'category':'Physics'},
    {'name': 'Marie Curie', 'category':'Chemistry'},
    {'name': 'William Faulkner', 'category':'Literature'}
])
```

这里我们传入一个对象数组，每个对象对应`DataFrame`中的一行。

刚才展示的方法产生相同的`DataFrame`：

```
df.head()
Out:
           name    category
0  Albert Einstein    Physics
1    Marie Curie   Chemistry
2  William Faulkner  Literature
```

如前所述，你可能不会直接从Python容器创建DataFrame。相反，你可能会使用Pandas的数据读取方法之一。

Pandas拥有令人印象深刻的read_[format]/to_[format]方法数组，涵盖了大多数可想象的数据加载用例，从CSV到二进制HDF5再到SQL数据库。我们将介绍与数据可视化工作最相关的子集。完整列表请参阅Pandas文档。

请注意，默认情况下Pandas会尝试合理地转换加载的数据。read方法的convert_axes（尝试将轴转换为适当的dtypes）、dtype（猜测数据类型）和convert_dates参数默认均为True。在此处查看可用选项的示例，本例是将JSON文件读取到DataFrame中。

让我们先介绍基于文件的DataFrame，然后看看如何与（No）SQL数据库交互。

### JSON

在Pandas中从我们偏好的JSON格式加载数据非常简单：

```
df = pd.read_json('file.json')
```

JSON文件可以有多种形式，由可选的orient参数指定，其值为[split, records, index, columns, values]之一。记录数组（我们的标准形式）将被自动检测：

```
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

JSON对象的默认形式是`columns`，格式如下：

```
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1","Physics","2":"Chemistry" ... }}
```

如前所述，对于基于Web的可视化工作，特别是D3，基于记录的JSON是向浏览器传递行列数据的最常见方式。

> **注意**
>
> 请注意，你需要有效的JSON文件才能与Pandas配合使用，因为`read_json`方法和Python JSON解析器通常相当严格，异常信息可能不如预期详细。² 常见的JSON错误包括未将键用双引号括起来，或在需要双引号的地方使用了单引号。后者对于来自单引号和双引号字符串本质上可互换的语言的人来说尤其常见，这也是为什么你永远不应该自己构建JSON文档——始终使用官方或信誉良好的库。

有多种方法可以将`DataFrame`存储为JSON，但与任何数据可视化工作配合最好的格式是记录数组。这是D3数据最常见的形式，也是我推荐从Pandas输出的格式。³ 将`DataFrame`作为记录写入JSON只需在`to_json`方法中指定`orient`字段即可。

```
python
df = pd.read_json('data.json')
# ... 执行数据清洗操作
json = df.to_json('data_cleaned.json', orient='records')
Out:
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

覆盖默认保存方式，将JSON存储为数据可视化友好的记录格式。①

我们还有`date_format`（*epoch*时间戳、*iso*表示ISO8601等）、`double_precision`和`default_handler`等参数可供调用

如果对象无法使用 Pandas 的解析器转换为 JSON。请查阅 [Pandas 文档](https://pandas.pydata.org/docs/) 了解更多详情。

### CSV

正如 Pandas 的数据表理念所体现的，其对 CSV 文件的处理非常成熟，足以应对几乎所有可想象的数据。常规的 CSV 文件（占绝大多数）无需参数即可加载。

-   1. 字段以管道符分隔，而非默认的逗号分隔。此处我们提供了缺失的列标题。

保存 CSV 文件时，我们同样拥有灵活的控制权，此处将编码设置为 Unicode utf-8。

```
df.to_csv('data.csv', encoding='utf-8')
```

关于 CSV 选项的完整说明，请参见[此处](here)。

### Excel 文件

Pandas 使用 Python 的 xlrd 模块读取 Excel 2003 (.xls) 文件，使用 openpyxl 模块读取 Excel 2007+ (.xlsx) 文件。后者是一个可选依赖项，需要安装：

```
$ pip install openpyxl
```

Excel 文档包含多个命名工作表，每个工作表都可以传递给一个 `DataFrame`。将数据表读入 `DataFrame` 有两种方式。第一种是创建并解析一个 `ExcelFile` 对象。

```
dfs = {}
xls = pd.ExcelFile('data/nobel_winners.xlsx') # 加载 Excel 文件
dfs['WSheet1'] = xls.parse('WinnersSheet1', na_values=['NA'])
dfs['WSheet2'] = xls.parse('WinnersSheet2',
    index_col=1,
    na_values=['-'],
    skiprows=3
)
```

-   1. 按名称获取工作表并保存到字典。
-   2. 指定用作 `DataFrame` 行标签的列（按位置）。
-   3. 识别为 NaN 的额外字符串列表。
-   4. 处理前要跳过的行数（例如，元数据）。

或者，你可以使用 `read_excel` 方法，这是一个加载多个工作表的便捷方法。

```
dfs = pd.read_excel('data/nobel_winners.xlsx',
['WinnersSheet1','WinnersSheet2'],
index_col=None, na_values=['NA'])
```

让我们使用生成的 `DataFrame` 检查第二个 Excel 工作表的内容：

```
In: dfs['WinnersSheet2'].head()
Out:
     category        nationality  year              name
sex
0       Peace           American  1906  Theodore Roosevelt
male
1  Literature        South African  1991    Nadine Gordimer
female
2   Chemistry  Bosnia and Herzegovina  1975    Vladamir Prelog
male
```

不使用 `read_excel` 的唯一原因是，你需要为读取每个 Excel 工作表指定不同的参数。

你可以使用第二个参数 (`sheetname`) 按索引或名称指定工作表。`sheetname` 可以是单个名称字符串或索引（从 0 开始），也可以是一个混合列表。默认情况下 `sheetname` 为 0，返回第一个工作表。**示例 6-1** 展示了一些变化。将 `sheetname` 设置为 `None` 会返回一个以工作表名称为键的 `DataFrame` 字典。

*示例 6-1. 加载 Excel 工作表*

该顺序。将 `parse_cols` 设置为整数列表允许你选择特定的列。

```
# 解析到第五列
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=4)

# 解析第二和第四列
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=[1, 3])
```

关于 `read_excel` 的更多信息，请参见[此处](here)。

你可以使用 `to_excel` 方法将 `DataFrame` 保存到 Excel 文件的工作表中，分别指定 Excel 文件名和工作表名称，本例中为 `'nobel_winners'` 和 `'WSheet1'`：

```
df.to_excel('nobel_winners.xlsx', sheet_name='WSheet1')
```

有各种类似于 `to_csv` 的选项，详见[此处](here)。因为 Pandas `Panel` 和 Excel 文件可以存储多个 `DataFrame`，所以有一个 `Panel` `to_excel` 方法可以将其所有 `DataFrame` 写入一个 Excel 文件。

如果你需要选择多个 `DataFrame` 写入一个共享的 Excel 文件，可以使用 `ExcelWriter` 对象。

```
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WSheet1')
    df2.to_excel(writer, sheet_name='WSheet2')
```

### SQL

如果可用（我强烈建议使用），Pandas 会使用 Python 的 `SQLAlchemy` 模块进行数据库抽象；否则，会使用 Python 标准数据库库的 `sqlite` 作为后备。如果使用 `SQLAlchemy`，你还需要数据库的驱动程序库。

加载数据库表或 SQL 查询结果最简单的方法是使用 `read_sql` 方法。让我们使用我们偏好的 sqlite 数据库，并将其获奖者表读入 `DataFrame`：

```
python
 import sqlalchemy

 engine = sqlalchemy.create_engine(
     'sqlite:///data/nobel_winners.db')
 df = pd.read_sql('winners', engine)
 df
 Out:
     index              category  country date_of_birth
 0     4                 Peace  Belgium    1829-07-26
 ...
                        name
 place_of_birth
 0    Auguste Beernaert  Ostend ,  Netherlands  (now  Belgium )
 ...
```

这里，我们使用了一个现有的 Sqlite（基于文件的）数据库。SQLAlchemy 可以为所有常用数据库创建引擎，例如 *mysql://USER:PASSWORD@localhost/db*。

将 `'nobel_winners'` SQL 表的内容读入 `DataFrame`。

`read_sql` 是 `read_sql_table` 和 `read_sql_query` 方法的便捷包装器，它会根据第一个参数执行正确的操作。

将 `DataFrame` 写入 SQL 数据库非常简单。使用我们刚刚创建的引擎，我们可以将获奖者表的一个副本添加到我们的 Sqlite 数据库中：

```
python
 # 将 DataFrame df 保存到 nobel_winners SQL 表
 df.to_sql('winners_copy', engine, if_exists='replace')
```

如果遇到由于数据包大小限制导致的错误，`chunksize` 参数可以设置每次写入的行数。

```
python
 # 每次写入 500 行
 df.to_sql('winners_copy', engine, chunksize=500)
```

Pandas 会做明智的事情，尝试将你的数据映射到合适的 SQL 类型，并推断对象的数据类型。如果需要，可以在加载调用中覆盖默认类型：

```
poetic code block
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String})
```

覆盖 Pandas 的推断，将 year 指定为 String 列。

关于 Pandas-SQL 交互的更多细节，可以在 [Pandas 文档](link) 中找到。

### MongoDB

对于数据可视化工作，像 MongoDB 这样的基于文档的 NoSQL 数据库的便利性有很多可取之处。就 MongoDB 而言，情况甚至更好，因为它使用 JSON 的二进制形式作为其数据存储——即 BSON，二进制 JSON 的缩写。既然 JSON 是我们首选的数据粘合剂，因为它将我们的网络数据可视化与其后端服务器连接起来，那么有充分的理由考虑将你的数据集存储在 Mongo 中。它与 Pandas 也能很好地协作。

正如我们所看到的，Pandas DataFrame 可以很好地与 JSON 格式相互转换，因此将 Mongo 文档集合放入 Pandas DataFrame 是一件相当容易的事情：

```
python code block
import pandas as pd
from pymongo import MongoClient

client = MongoClient()

db = client.nobel_prize
cursor = db.winners.find()
df = pd.DataFrame(list(cursor))
```

-   1. 创建一个 Mongo 客户端，使用默认的主机和端口。
-   2. 获取 nobel_prize 数据库。
-   3. 查找 winners 集合中的所有文档。
-   4. 将游标中的所有文档加载到列表中，并用于创建 DataFrame。

将 DataFrame 的记录插入 MongoDB 数据库也同样简单。这里，我们使用在示例 2-5 中定义的 get_mongo_database 方法来获取我们的 nobel_prize 数据库，并将 DataFrame Candle 保存到其 winners 集合中：

```
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') ①
db[collection].insert(records) ②
```

-   ① 将 DataFrame 转换为字典，使用 records 参数将行转换为单个对象。
-   ② 对于 PyMongo 版本 3 及更高版本，请使用更快的 insert_many 方法。

Pandas 没有与 *to_csv* 或 *read_csv* 相当的 MongoDB 便捷方法，但编写几个实用函数在 MongoDB 和 DataFrame 之间来回转换是很容易的：

```
def mongo_to_dataframe(db_name, collection, query={}, \
                       host='localhost', port=27017, \
                       username=None, password=None, \
                       no_id=True):
    """ 从 mongodb 集合创建一个 dataframe """

    db = get_mongo_database(db_name, host, port, username, \
      password)
    cursor = db[collection].find(query)
    df =  pd.DataFrame(list(cursor))

    if no_id: ①
        del df['_id']

    return df
```

```
def dataframe_to_mongo(df, db_name, collection, \
                       host='localhost', port=27017, \
                       username=None, password=None):
    """ 将 dataframe 保存到 mongodb 集合 """
    db = get_mongo_database(db_name, host, port, username, \
      password)

    records = df.to_dict('records')
    db[collection].insert(records)
```

-   ① Mongo 的 _id 字段将包含在 DataFrame 中。默认情况下，删除该列。

另一种创建 `DataFrame` 的方法是从一系列 `Series` 构建。让我们来看看这个方法，同时借此机会更详细地探索 `Series`。

## 将 Series 转换为 DataFrames

Pandas `Series` 的关键概念是索引。这些索引充当数据行中异构数据的标签。当 Pandas 对多个数据对象进行操作时，这些索引用于对齐字段。

`Series` 可以通过三种方式之一创建。第一种是从 Python 列表或 NumPy 数组创建：

```
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # 索引，值
1    2
2    3
3    4
dtype: int64
```

请注意，我们的 `Series` 会自动创建整数索引。如果我们要向 `DataFrame`（表）添加一行数据，我们希望通过传递整数列表或标签列表来指定列索引。

```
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

我们可以使用 Python `dict` 同时指定数据和索引：

```
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```

如果我们同时传递一个索引数组和 `dict`，Pandas 会做出明智的处理，将索引与数据数组匹配。任何不匹配的索引将被设置为 `NaN`（非数字），任何不匹配的数据将被丢弃。请注意，当元素少于索引时的一个后果是，该 Series 会被转换为 `float64` 类型。

```
s = pd.Series({'a':1, 'b':2}, index=['a', 'b', 'c'])
Out:
a    1.0
b    2.0
c    NaN
dtype: float64
```

```
s = pd.Series({'a':1, 'b':2, 'c':3}, index=['a', 'b'])
Out:
a 1
b 2
dtype: int64
```

最后，我们可以将单个标量值作为数据传递给 `Series`，前提是我们也指定了索引。然后，该标量值将应用于所有索引。

```
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

`Series` 类似于 NumPy 数组（`ndarray`），这意味着它们可以传递给大多数 NumPy 函数：

```
s = pd.Series([1, 2, 3, 4], ['a', 'b', 'c', 'd'])
np.sqrt(s)
Out:
a     1.000000
b     1.414214
c     1.732051
d     2.000000
dtype: float64
```

切片操作的工作方式与 Python 列表或 `ndarray` 相同，但请注意索引标签会被保留：

```
s[1:3]
Out:
b  2
c  3
dtype: int64
```

当然，与 `ndarray` 不同，多种数据类型可以被合理地处理：

```
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0         3 # 1 + 2
1       5.1 # 2.1 + 3
2    foobar # 字符串正确连接
dtype: object
```

当你与 NumPy 生态系统交互、操作来自 `DataFrame` 的数据，或在 Pandas 的 Matplotlib 封装器之外创建可视化时，创建和操作单个 `Series` 的能力尤为重要。

由于 `Series` 是 `DataFrame` 的构建块，使用 Pandas 的 `concat` 方法可以轻松地将它们连接起来创建 `DataFrame`：

```
names = pd.Series(['Albert Einstein', 'Marie Curie'], name='name')
categories = pd.Series(['Physics', 'Chemistry'], name='category')

df = pd.concat([names, categories], axis=1)

df.head()
Out:
```

| | name | category |
| --- | --- | --- |
| 0 | Albert Einstein | Physics |
| 1 | Marie Curie | Chemistry |

1. 使用 `name` 参数创建我们的 `DataFrame` 列，以提供标题标签。
2. 使用 `axis` 参数为 1 来连接两个 `Series`，表示这些 `Series` 是列。

除了刚刚讨论的从文件和数据库创建 `DataFrame` 的多种方式之外，你现在应该已经对如何将数据导入和导出 `DataFrame` 有了扎实的基础。

## 总结

本章为接下来的两章基于 Pandas 的内容奠定了基础。我们讨论了 Pandas 的核心概念——`DataFrame`、`Index` 和 `Series`——并看到了为什么 Pandas 如此适合数据可视化者处理的现实世界数据类型，它通过允许存储异构数据并添加强大的索引系统，扩展了 NumPy 的 `ndarray`。

掌握了 Pandas 的核心数据结构后，接下来的几章将向你展示如何使用它们来清理和处理你的诺贝尔奖获得者数据集，扩展你的 Pandas 工具包知识，并向你展示如何在数据可视化环境中应用它。

既然我们知道了如何将数据导入和导出 `DataFrame`，现在是时候看看 Pandas 能用它做什么了。我们将首先了解如何确保你的数据是健康的，发现并修复诸如重复行、缺失字段和损坏数据等异常情况。

1. 仅当列名是不含空格的字符串时。
2. 如果你遇到问题，可以尝试使用数据的一个子集[此处](#)以获得更好的反馈。
3. D3 接受多种其他数据格式，例如分层（树类型）数据或节点和链接图格式。[这里](#)是一个用 JSON 指定的树层次结构示例。

如果你想体验 CSV 或 JSON 解析器，我推荐使用这种方法。它比管理本地文件方便得多。

## 第 7 章 使用 Pandas 清理数据

> **致早期发布读者的说明**
>
> 通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。
>
> 这将是最终书籍的第九章。
>
> 如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的材料，请联系编辑 sevans@oreilly.com。

前两章介绍了 Pandas 和它所扩展的 NumPy（Python 数值计算库）。掌握了基本的 Pandas 知识后，我们准备开始工具链的清理阶段，旨在发现和消除我们抓取的数据集中的脏数据（参见[第 4 章](#)）。本章还将扩展你的 Pandas 知识，在实际工作环境中介绍新方法。

在[第 6 章](#)中，我们介绍了 Pandas 的核心组件：`DataFrame`，一个能够处理现实世界中多种不同数据类型的程序化电子表格，以及它的构建块 `Series`，NumPy 同构 `ndarray` 的异构扩展。我们还介绍了如何从不同的数据存储（包括 JSON、CSV 文件、MongoDB 和 SQL 数据库）读取和写入数据。现在我们将开始展示 Pandas 如何用于清理脏数据。我将使用我们脏的诺贝尔奖数据集为例，介绍数据清理的关键要素。

我会慢慢来，在实际工作环境中介绍关键的 Pandas 概念。让我们首先确立为什么清理数据是数据可视化者工作中如此重要的一部分。

### 关于脏数据的坦诚

我认为可以公平地说，大多数进入数据可视化领域的人都低估了——通常是以相当大的倍数——他们将要花费在试图让数据变得可呈现上的时间。事实是，获得干净的、可以愉快地转化为酷炫可视化的数据集很可能要占用你一半以上的时间。野外的数据很少是纯净的，常常带有错误手动数据输入的粘性爪印，由于疏忽或解析错误和/或混合的日期时间格式而缺失整个字段。

对于本书，并为了提出一个真正有挑战性的问题，我们的诺贝尔奖数据集是从维基百科抓取的，这是一个手动编辑的网站，指南相当非正式。从这个意义上说，数据必然是脏的——即使环境宽容得多，人类也会犯错。但即使是来自官方 API 的数据——例如大型社交媒体网站——也常常是有缺陷的，存在缺失或不完整的字段、数据模式无数次更改留下的疤痕、故意错误输入等等。

因此，清理数据是数据可视化者工作的基本部分，它占用了你本想做所有酷炫事情的时间——这是一个极好的遗憾，让你真正擅长于此，并将那些苦差事的时间解放出来用于更有意义的追求。而擅长清理数据的很大一部分是选择正确的工具集，这就是 Pandas 的用武之地。它是处理甚至相当大数据集的好方法，¹ 熟练掌握它可以为你节省大量时间。这就是本章的切入点。

回顾一下，使用 Python 的 Scrapy 库（参见[第 4 章](#)）从维基百科抓取诺贝尔数据，产生了一系列如下形式的 JSON 对象：

### 检查数据

Pandas `DataFrame` 提供了多种方法和属性，可以快速概览其中包含的数据。最通用的是 `info`，它能清晰地总结各列的数据条目数量：

```python
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 1052 entries, 0 to 1051
Data columns (total 12 columns):
 #   Column            Non-Null Count  Dtype 
---   ------            --------------   ----- 
 0   born_in           1052 non-null   object
 1   category          1052 non-null   object
 2   date_of_birth     1044 non-null   object
 3   date_of_death     1044 non-null   object
 4   gender            1040 non-null   object # missing fields
 5   link              1052 non-null   object
 6   name              1052 non-null   object
 7   country           1052 non-null   object
 8   place_of_birth    1044 non-null   object
 9   place_of_death    1044 non-null   object
 10  text              1052 non-null   object
 11  year              1052 non-null   int64 
dtypes: int64(1), object(11)
memory usage: 106.8 KB
```

你可以看到某些字段存在缺失条目。例如，尽管我们的 `DataFrame` 有 1,052 行，但性别属性只有 1,040 个。还要注意便捷的 `memory_usage`——Pandas `DataFrame` 存储在内存中，因此随着数据集规模增大，这个数字能很好地指示我们距离机器特定内存限制还有多远。

`DataFrame` 的 `describe` 方法提供了相关列的便捷统计摘要。

```python
df.describe()
```

```
Out:
          year
count  1052.000000
mean   1968.729087
std      33.155829
min    1809.000000
25%    1947.000000
50%    1975.000000
75%    1996.000000
max    2014.000000
```

如你所见，默认情况下只描述数值列。我们已经能看出数据中存在一个错误：最小年份是 1809 年，而首届诺贝尔奖于 1901 年颁发，这显然不可能。

`describe` 接受一个 `include` 参数，允许我们指定要评估的列数据类型（`dtypes`）。除了年份，我们诺贝尔奖数据集中的列都是对象类型，这是 Pandas 默认的通用 `dtype`，能够表示任何数字、字符串、日期时间等。**示例 7-1** 展示了如何获取它们的统计信息。

#### 示例 7-1. 描述 DataFrame

```python
In [140]: df.describe(include=['object'])
Out[140]:
```

| | born_in | category | date_of_birth | date_of_death | gender |
|---|---|---|---|---|---|
| count | 1052 | 1052 | 1044 | 1044 | 1040 |
| unique | 40 | 7 | 853 | 563 | 2 |
| top | | Physio.. | 9 May 1947 | | male |
| freq | 910 | 250 | 4 | 362 | 983 |

| | link | name |
|---|---|---|
| count | 1052 | 1052 |
| unique | 893 | 998 |
| top | http://eg/wiki/... | Daniel Kahneman |
| freq | 4 | 2 |

| | country | place_of_birth | place_of_death |
|---|---|---|---|
| count | 1052 | 1044 | 1044 |
| unique | 59 | 735 | 410 |
| top | United States | | |
| freq | 350 | 29 | 409 |

... `include` 参数是一个列 `dtype` 的列表（或单个项目），用于指定要汇总的列。

从示例 7-1 的输出中可以获取大量有用信息，例如有 59 个不同的国籍，其中美国以 350 人成为最大群体。

一个有趣的细节是，在 1,044 个记录的出生日期中，只有 853 个是唯一的，这可能意味着多种情况。可能某些吉日有多位获奖者出生，或者，从数据清洗的角度看，更可能是存在重复的获奖者，或者某些日期有误或只记录了年份。重复获奖者的假设通过观察得到证实：在 1,052 个姓名计数中，只有 998 个是唯一的。虽然确实有少数多次获奖者，但不足以解释 54 个重复项。

`DataFrame` 的 `head` 和 `tail` 方法提供了另一种快速了解数据的简便方式。默认情况下，它们显示前五行或后五行，但我们可以通过传递一个整数作为第一个参数来设置行数。示例 7-2 展示了在我们的诺贝尔 `DataFrame` 上使用 `head` 的结果。

#### 示例 7-2. 采样 DataFrame 的前五行

```python
df.head()
```

```
Out:
```

| | born_in | category | date_of_birth |
|---|---|---|---|
| 0 | | Physiology or Medicine | 8 October 1.. |
| 1 | Bosnia and Herzegovina | Literature | 9 October 1.. |
| 2 | Bosnia and Herzegovina | Chemistry | July 23, 1.. |
| 3 | | Peace | .. |
| 4 | | Peace | 26 July 1.. |

| | date_of_death | gender | link |
|---|---|---|---|
| 0 | 24 March 2002 | male | http://en.wikipedia.org/wiki/C%C3%A.. |
| 1 | 13 March 1975 | male | http://en.wikipedia.org/wi.. |
| 2 | 1998-01-07 | male | http://en.wikipedia.org/wiki/Vl.. |
| 3 | NaN | **None** | http://en.wikipedia.org/wiki/Institu.. |
| 4 | 6 October 1912 | male | http://en.wikipedia.org/wiki/Auguste.. |

| | name | country |
|---|---|---|
| 0 | César Milstein | Argentina |
| 1 | Ivo Andric * | |
| 2 | Vladimir Prelog * | |
| 3 | Institut de Droit International | Belgium |
| 4 | These rows have an entry for the born_in field and an asterisk by their name. | |

示例 7-2 中的前五位获奖者展示了一些有用的信息。首先，我们看到第 1 行和第 2 行的姓名标有星号，并且在 `born_in` 字段中有条目 ①。其次，注意第 2 行的 `date_of_death` 时间格式与其他行不同，并且 `date_of_birth` 字段中同时存在月-日和日-月的时间格式 ②。这种不一致性是人工编辑数据的常见问题，尤其是日期和时间。我们稍后将看到如何用 Pandas 修复它。

示例 7-1 显示 `born_in` 字段的对象计数为 1,052，表明没有空字段，但 `head` 显示只有第 1 行和第 2 行有内容。这表明缺失字段是空字符串或空格，这两者在 Pandas 中都被计为数据。让我们将它们更改为不计入统计的 `NaN`，这样数字会更有意义。但首先，我们需要一点 Pandas 数据选择的基础知识。

### 索引与 Pandas 数据选择

在开始清理数据之前，让我们以诺贝尔奖数据集为例，快速回顾一下基本的 Pandas 数据选择。

Pandas 按行和列进行索引。通常列索引由数据文件、SQL 表等指定，但如上一章所示，我们可以在创建 `DataFrame` 时通过 `names` 参数传递列名列表来设置或覆盖这些索引。列索引可作为 `DataFrame` 属性访问：

```python
# 我们诺贝尔数据集的列
df.columns
```

```
Out: Index([u'born_in', u'category', u'date_of_birth',
...
         u'place_of_death', u'text', u'year'], dtype='object')
```

默认情况下，Pandas 为行指定一个从零开始的整数索引，但我们可以通过在创建 `DataFrame` 时在 `index` 参数中传递一个列表，或者之后直接设置 `index` 属性来覆盖此设置。更常见的是，我们希望使用 `DataFrame` 的一个或多个列作为索引。我们可以使用 `set_index` 方法来实现这一点。如果你想返回到默认索引，可以使用 `reset_index` 方法，如 **示例 7-3** 所示。

#### 示例 7-3. 设置 DataFrame 的索引

```python
# 将 name 字段设置为索引
df = df.set_index('name')
df.head(2)
Out:
                      born_in              category
name
César Milstein                         Physiology or Medicine
Ivo Andric *   Bosnia and Herzegovina            Literature
...
```

```python
df.reset_index(inplace=True)
```

```python
df.head(2)
Out:
              name              born_in              category
0   César Milstein                         Physiology or Medicine
1   ...
```

1.  将数据框的索引设置为其 name 列。将结果赋回给 `df`。现在行按名称索引。
2.  将索引重置为整数。注意这次我们是原地修改。索引现在按整数位置排列。

> **注意**

有两种方法可以更改 Pandas `DataFrame` 或 `Series`：原地修改数据或分配一个副本。不能保证原地操作更快，而且方法链要求操作返回一个更改后的对象。通常，我使用 `df = df.foo(...)` 形式，但大多数修改方法都有一个 `inplace` 参数 `df.foo(..., inplace=True)`。

既然我们理解了行-列索引系统，让我们开始选择 `DataFrame` 的切片。

我们可以通过点表示法（名称中没有空格或特殊字符）或方括号表示法来选择 `DataFrame` 的一列。让我们看看那个 `born_in` 列：

```python
bi_col = df.born_in # 或 bi_col = df['born_in']
bi_col
Out:
0
1      Bosnia and Herzegovina
2      Bosnia and Herzegovina
3
...
1051
Name: born_in, Length: 1052, dtype: object

type(bi_col)
Out: pandas.core.series.Series
```

请注意，列选择返回一个 Pandas `Series`，并保留了 `DataFrame` 的索引。

`DataFrame` 和 `Series` 共享用于访问行/成员的相同方法。`iloc` 按整数位置选择，`loc` 按标签选择，`ix` 按标签选择，并带有位置整数回退。使用 `ix` 时有一个陷阱，如果我们使用替代整数索引。在这种情况下，仅支持基于标签的访问，需要显式使用 `iloc` 来指定位置。

```python
# 访问第一行
df.iloc[0] # 或 df.ix[0]
Out:
name                        César Milstein
born_in
category            Physiology or Medicine
...

# 将索引设置为 'name' 并按名称标签访问
df.set_index('name', inplace=True)
df.loc['Albert Einstein'] # 或 df.ix['Albert Einstein']
Out:
                  born_in category date_of_birth date_of_death...
Albert Einstein       Physics 1879-03-14   1955-04-18...
...
```

### 选择多行

标准的 Python 数组切片可以与 `DataFrame` 一起使用来选择多行：

```python
# 选择前 10 行
df[0:10]
Out:
                  born_in              category  date_of_b..
0                              Physiology or Medicine  8 October ..
1  Bosnia and Herzegovina              Literature  9 October ..
...
9                                          Peace       1910-0..
# 选择最后四行
df[-4:]
Out:
      born_in              category    date_of_birth date_.
1048                              Peace  November 1, 1878   May..
1049         Physiology or Medicine        1887-04-10     19..
1050                        Chemistry        1906-9-6       1..
1051                            Peace  November 26, 1931    ..
```

基于条件表达式（例如，列 `value` 的值是否大于 `x`）选择多行的标准方法是创建一个布尔掩码并在选择器中使用它。让我们找出 2000 年之后的所有诺贝尔奖获得者。首先，我们通过对每一行执行布尔表达式来创建一个掩码：

```python
mask = df.year > 2000
mask
Out:
0      False
1      False
...
13      True
...
1047    True
1048   False
...
Name: year, Length: 1052, dtype: bool
```

对于所有年份字段大于 2000 的行，结果为 True。

生成的布尔掩码共享我们 DataFrame 的索引，可用于选择所有为 True 的行：

```python
mask = df.year > 2000
winners_since_2000 = df[mask]
winners_since_2000.count()
Out:
...
year              202 # 2000 年以来的获奖者数量
dtype: int64
```

```python
winners_since_2000.head()
Out:
```

| 索引 | 文本 | 年份 |
|-------|------|------|
| 13 | François Englert, Physics, 2013 | 2013 |
| 32 | Christopher A. Pissarides, Economics, 2010 | 2010 |
| 66 | Kofi Annan, Peace, 2001 | 2001 |
| 87 | Riccardo Giacconi *, Physics, 2002 | 2002 |
| 88 | Mario Capecchi *, Physiology or Medicine, 2007 | 2007 |

这将返回一个仅包含布尔掩码数组为 True 的行的 DataFrame。

布尔掩码是一种非常强大的技术，能够选择你需要的任何数据子集。我建议设定几个目标来练习构建正确的布尔表达式。通常，我们省略中间掩码的创建：

```python
winners_since_2000 = df[df.year > 2000]
```

既然我们可以通过切片或使用布尔掩码来选择单行和多行，在接下来的几节中，我们将看到如何更改我们的 DataFrame，并在过程中清除脏数据。

### 清理数据

既然我们知道如何访问数据，让我们看看如何改进它，从我们在示例 7-2 中看到的看似空的 `born_in` 字段开始。如果我们查看 `born_in` 列的计数，它没有显示任何缺失的行，如果有任何字段缺失或为 `NaN`（非数字），它就会显示：

```python
In [0]: df.born_in.describe()
Out[0]:
count    1052
unique     40
top
freq      910
Name: born_in, dtype: object
```

#### 查找混合类型

请注意，Pandas 使用 `dtype` 对象存储所有类似字符串的数据。粗略检查表明该列是空字符串和国家名称字符串的混合。我们可以通过使用 `apply` 方法将 Python `type` 函数映射到所有成员，然后按类型对生成的列成员列表进行集合操作，来快速检查所有列成员是否为 Unicode：

```python
In [1]: set(df.born_in.apply(type))
Out[1]: {unicode}
```

这表明 `born_in` 列的所有成员都是 `unicode` 类型。现在让我们将任何空字符串替换为空字段。

#### 替换字符串

我们希望将这些空字符串替换为 NaN，以防止它们被计数。Pandas 的 `replace` 方法专为此目的而设计，可以应用于整个 `DataFrame` 或单个 `Series`：

```python
import numpy as np

bi_col.replace('', np.nan, inplace=True)
bi_col
Out:
0                          NaN
1     Bosnia and Herzegovina
2     Bosnia and Herzegovina
3                          NaN
...

bi_col.count()
Out: 142
```

我们空的 '' 字符串已被替换为 NumPy 的 `NaN`。与空字符串不同，`NaN` 字段不被计入。

在将空字符串替换为 `NaN` 后，我们得到 `born_in` 字段的真实计数为 142。

让我们将 `DataFrame` 中的所有空字符串替换为不计入的 `NaN`：

```python
df.replace('', np.nan, inplace=True)
```

Pandas 允许在列中对字符串（和其他对象）进行复杂的替换（例如，允许你构建 [正则表达式](https://www.oreilly.com/library/view/python-cookbook/9780596526774/ch01s19.html)，这些表达式应用于整个 `Series`，通常是 `DataFrame` 列）。让我们看一个小例子，使用我们诺贝尔奖 `DataFrame` 中带星号标记的名称。

[示例 7-2](ch07.html#handling_errors) 显示我们的一些诺贝尔奖获得者名称标有星号，表示这些获奖者是按出生国记录的，而不是获奖时的国家：

```python
df.head()
Out:
```

| | 姓名 | 国家 | \ |
|---|-------------------------------|-----------|
| 0 | César Milstein | Argentina |
| 1 | Ivo Andric * | |
| 2 | Vladimir Prelog * | |
| 3 | Institut de Droit International | Belgium |
| 4 | Auguste Beernaert | Belgium |

让我们来完成清理这些名称的任务，即移除星号并去除任何剩余的空白字符。

Pandas `Series` 有一个便捷的 `str` 成员，它提供了许多有用的字符串方法来处理数组。让我们用它来检查有多少个带星号的名称：

```python
df[df.name.str.contains('\*')]['name']

Out:
1                Ivo Andric *
2            Vladimir Prelog *
...
1041     John Warcup Cornforth *
1046      Elizabeth H. Blackburn *
Name: name, Length: 142, dtype: object
```

① 我们在 `name` 列上使用了 `str` 的 `contains` 方法。注意，我们必须转义星号（`'\*'`），因为这是一个正则表达式字符串。然后，将布尔掩码应用于我们的诺贝尔奖 `DataFrame`，并列出结果名称。

② 在我们的1,052行数据中，有142行的名称包含 `*`。

为了清理名称，让我们用空字符串替换星号，并去除结果名称中的任何空白字符：

```python
df.name = df.name.str.replace('*', '')
# 去除名称中的空白字符
df.name = df.name.str.strip()
```

① 移除名称字段中的所有星号，并将结果返回到 `DataFrame`。

快速检查显示，名称现在已清理干净：

```python
df[df.name.str.contains('\*')]

Explanation:
Empty DataFrame
```

Pandas `Series` 拥有数量惊人的字符串处理函数，使你能够搜索和调整字符串列。你可以在 [API 文档](https://) 中找到这些函数的完整列表。

### 移除行

回顾一下，那142位 `born_in` 字段有值的获奖者是重复的，他们在维基百科上既有出生国条目，也有获奖时国籍条目。虽然前者可以构成一个有趣可视化的基础，⁴ 但为了我们的可视化，我们希望每位获奖者只被代表一次，因此需要从我们的 `DataFrame` 中移除这些行。

我们希望创建一个新的 `DataFrame`，仅包含那些 `born_in` 字段为 `NaN` 的行。你可能天真地认为，将 `born_in` 字段与 `NaN` 进行比较的条件表达式会起作用，但比较总是返回 `False`：

```python
np.nan == np.nan
Out: False
```

因此，Pandas 提供了专用的 `isnull` 方法来检查缺失（空）字段：

```python
df = df[df.born_in.isnull()]  ①
df.count()
Out:
born_in              0 # 所有条目现在都为空
category           910
...
dtype: int64
```

① `isnull` 生成一个布尔掩码，对于所有 `born_in` 字段为空的行，其值为 `True`。

`born_in` 列不再有用，所以让我们移除它：⁶

```python
df = df.drop('born_in', axis=1)  ①
```

① `drop` 的第一个参数接受单个标签或索引（或其列表），以及一个 `axis` 参数来指示是行索引（`0`，默认值）还是列索引（`1`）。

### 查找重复项

现在，快速的互联网搜索显示，截至2014年，共有889人和组织获得了诺贝尔奖。在剩余的910行数据中，我们仍然有一些重复项或异常情况需要处理。

Pandas 有一个便捷的 `duplicated` 方法用于查找匹配的行。它按列名或列名列表进行匹配。让我们获取所有按名称重复的列表：

```python
dupes_by_name = df[df.duplicated('name')]
dupes_by_name.count()
Out:
...
year                    46
dtype: int64
```

`duplicated` 返回一个布尔数组，对于任何具有相同 `name` 字段的行，其首次出现的位置标记为 `True`。

现在，有少数人多次获得诺贝尔奖，但并非46次，这意味着有40多位获奖者是重复的。鉴于我们抓取的维基百科页面是按国家列出获奖者，最可能的情况是获奖者被多个国家“认领”。

让我们看看一些在诺贝尔奖 `DataFrame` 中按名称查找重复项的方法。其中一些方法效率不高，但这是演示几个 Pandas 函数的好方法。

默认情况下，`duplicated` 标记首次出现之后的所有重复项，但它有一个 `keep='last'` 选项来优先标记最后一次出现。通过使用布尔 *或*（`|`）组合这两个条件，我们可以获得完整的重复项列表。

```python
all_dupes = df[df.duplicated('name') |
       df.duplicated('name', keep='last')]
all_dupes.count()
```

Out:
...
year                92
dtype: int64
```

我们也可以通过测试 DataFrame 的行是否在重复名称列表中来获取所有重复项。Pandas 有一个便捷的 `isin` 方法可以做到这一点。

```python
all_dupes = df[df.name.isin(dupes_by_name.name)]
all_dupes.count()
Out:
...
year                92
dtype: int64
```

`dupes_by_name.name` 是一个包含所有重复名称的列 Series。

我们还可以使用 Pandas 强大的 `groupby` 方法来查找所有重复项，该方法按列或列列表对 DataFrame 的行进行分组。它返回一个键值对列表，其中列值作为键，行列表作为值：

```python
for name, rows in df.groupby('name'):
    print('name: %s, number of rows: %d'%(name, len(rows)))

name: A. Michael Spence, number of rows: 1
name: Aage Bohr, number of rows: 1
name: Aaron Ciechanover, number of rows: 1
...
```

`groupby` 返回一个（组名，组）元组的迭代器。

为了获取所有重复行，我们只需要检查键返回的行列表的长度。任何大于1的长度都意味着名称重复。这里我们使用 Pandas 的 `concat` 方法，它接受一个行列表的列表，并创建一个包含所有重复行的 DataFrame。使用 Python 列表构造函数来过滤出具有多行的组：

```python
pd.concat([g for _,g in df.groupby('name')
           if len(g) > 1])['name']
```

Out:
121       Aaron Klug
131       Aaron Klug
615    Albert Einstein
844    Albert Einstein
...
489    Yoichiro Nambu
773    Yoichiro Nambu
Name: name, Length: 92, dtype: object
```

通过过滤名称行组，创建一个包含多行（即重复名称）的 Python 列表。

> 达到同一目标的不同路径

对于像 Pandas 这样的大型库，通常有多种方法可以实现相同的功能。对于像我们诺贝尔奖获奖者这样的小型数据集，任何一种方法都可以，但对于大型数据集，可能会有显著的性能影响。仅仅因为 Pandas 会执行你的要求，并不意味着它一定是高效的。在幕后进行大量复杂的数据操作时，最好保持灵活并警惕低效的方法。

### 数据排序

现在我们有了 `all_dupes` DataFrame，其中包含所有按名称重复的行，让我们用它来演示 Pandas 的排序方法。

Pandas 为 DataFrame 和 Series 类提供了复杂的排序方法，能够按多个列名进行排序。

```python
df2 = pd.DataFrame(
    {'name':['zak', 'alice', 'bob', 'mike', 'bob', 'bob'],
     'score':[4, 3, 5, 2, 3, 7]})
df2.sort_values(['name', 'score'],
        ascending=[1,0])
```

Out:
    name  score
1  alice      3
5    bob      7
2    bob       5
4    bob       3
3    mike      2
0    zak       4
```

① 首先按名称排序 DataFrame，然后在这些子组内按分数排序。较旧的 Pandas 版本使用 `sort`，现已弃用。
② 按字母升序排序名称；按分数从高到低排序。

让我们按名称对 `all_dupes` DataFrame 进行排序，然后查看名称、国家和年份列：

```python
In [306]: all_dupes.sort_values('name')
    [['name', 'country', 'year']]
Out[306]:
```

| | name | country | year |
| --- | --- | --- | --- |
| 121 | Aaron Klug | South Africa | 1982 |
| 131 | Aaron Klug | United Kingdom | 1982 |
| 615 | Albert Einstein | Switzerland | 1921 |
| 844 | Albert Einstein | Germany | 1921 |
| ... | ... | ... | ... |
| 910 | Marie Curie | France | 1903 |
| 919 | Marie Curie | France | 1911 |
| 706 | Marie Skłodowska-Curie | Poland | 1903 |
| 709 | Marie Skłodowska-Curie | Poland | 1911 |
| ... | ... | ... | ... |
| 650 | Ragnar Granit | Sweden | 1967 |
| 960 | Ragnar Granit | Finland | 1809 |
| ... | ... | ... | ... |
| 396 | Sidney Altman | United States | 1990 |
| 995 | Sidney Altman | Canada | 1989 |
| ... | ... | ... | ... |
| [92 rows x 3 columns] | | | |

此输出显示，正如预期的那样，一些获奖者因同一年份但不同国家而被重复记录。它还揭示了一些其他异常情况。尽管玛丽·居里确实两次获得诺贝尔奖，但这里她同时以法国和波兰国籍被列出。⁷ 这里最公平的做法是在波兰和法国之间分配荣誉，同时确定使用单一的复合姓氏。我们还发现了异常年份1809年。

### 移除重复项

让我们着手移除刚刚识别出的重复项，并开始编写一个小型的清洗函数。

### 视图与副本

在使用 Pandas 时，明确你是在修改 `DataFrame`、`Series` 等的视图还是副本非常重要。以下似乎是修改某行（玛丽·居里）`country` 字段的自然方式，但可能会产生令人困惑的警告：

```python
df['country'][709] = 'France'

-c:1: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame

See the caveats in the documentation:
    http://pandas.pydata.org/pandas-docs/stable/...
```

将第 709 行（玛丽·居里）的国家从波兰改为法国。

当你发现它按预期工作时，这会更加令人困惑：

```python
df['country'][709]

Out: 'France'
```

事实证明，Pandas 开发者不鼓励这种*链式*操作，因为它很容易无意中修改数据类型的副本，而不是原始（视图）。

这些警告是为了鼓励最佳实践，即使用 `ix`（或更具体的 `loc` 和 `iloc`）方法：

```python
df.ix[709, 'country'] = 'France'
```

> **提示**

如果你知道数据集是稳定的，并且不打算再次运行任何清洗脚本，那么通过数字索引修改行是可以的。但是，如果像我们抓取的诺贝尔奖数据的情况一样，你可能想在更新的数据集上运行相同的清洗脚本，那么使用稳定的标识符（即，通过姓名玛丽·居里和年份 1911 来抓取行，而不是索引 919）要好得多。

修改特定行的国家的一种更稳健的方法是使用稳定的列值来选择行，而不是其索引。因此，要将玛丽·居里 1911 年的奖项国家更改为法国，我们可以使用带有 `loc` 方法的布尔掩码来选择一行，然后将其国家列设置为法国。请注意，我们需要指定 Unicode 以包含波兰语字母 ł。

```python
df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') & (df.year == 1911), 'country'] = 'France'
```

除了修改玛丽·居里的国家，我们还想根据列值从 `DataFrame` 中移除或删除一些行。我们可以通过两种方式做到这一点：首先使用 `DataFrame` 的 `drop` 方法，该方法接受一个索引标签列表；或者创建一个新的 `DataFrame`，使用布尔掩码过滤我们想要删除的行。如果我们使用 `drop`，可以使用 `inplace` 参数来修改现有的 `DataFrame`。

在以下代码中，我们通过创建一个包含我们想要的单行的 `DataFrame`（记住，索引标签会被保留）并将该索引传递给 `drop` 方法来删除重复的西德尼·奥尔特曼行，同时就地修改 `DataFrame`：

```python
df.drop(df[(df.name == 'Sidney Altman') & (df.year == 1990)].index,
        inplace=True)
```

另一种移除该行的方法是使用相同的布尔掩码加上逻辑非（`~`）来创建一个新的 `DataFrame`，其中包含除我们选择的行之外的所有行：

```python
df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
```

让我们将此更改和所有当前修改添加到一个 `clean_data` 方法中：

```python
def clean_data(df):
    df = df.replace('', np.nan)
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') & (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
    return df
```

我们现在混合了有效的重复项（那些少数多次获得诺贝尔奖的获奖者）和具有双重国籍的获奖者。出于我们可视化的目的，我们希望每个奖项只计算一次，因此必须丢弃一半的双重国籍奖项。最简单的方法是使用 `duplicated` 方法，但由于我们是按国家字母顺序收集获奖者，这将有利于那些首字母在字母表中靠前的国籍。在没有大量研究和辩论的情况下，最公平的方法似乎是随机选择一个并丢弃它。有多种方法可以做到这一点，但最简单的是在使用 `drop_duplicates`（一个 Pandas 方法，用于删除在第一次出现之后的所有重复行，或者在将 `take_last` 参数设置为 `True` 时删除在最后一次出现之前的所有行）之前随机化行的顺序。

NumPy 的 `random` 模块中有许多非常有用的方法，其中 `permutation` 非常适合随机化行索引。此方法接受一个值数组（或 Pandas 索引）并对其进行洗牌。然后我们可以使用 `DataFrame` 的 `reindex` 方法来应用洗牌结果。请注意，我们删除了那些共享姓名和年份的行，这将保留那些奖项年份不同的合法双重获奖者。

```python
df = df.reindex(np.random.permutation(df.index))  # 1
df = df.drop_duplicates(['name', 'year'])  # 2
df = df.sort_index()  # 3
```

```python
df.count()
Out:
...
year              865
dtype: int64
```

1.  创建 `df` 索引的洗牌版本，并用它重新索引 `df`。
2.  删除所有共享姓名和年份的重复项。
3.  将索引恢复为按整数位置排序。

如果我们的数据整理成功，我们应该只剩下有效的重复项，即那些备受推崇的双重奖项获奖者。让我们列出剩余的重复项进行检查：

```python
In : df[df.duplicated('name') |
           df.duplicated('name', keep='last')]
       .sort_values(by='name')
       [['name', 'country', 'year', 'category']]
Out:
```

| | name | country | year | category |
|---|----------------------|---------------|------|----------|
| 548 | Frederick Sanger | United Kingdom | 1958 | Chemistry |
| 580 | Frederick Sanger | United Kingdom | 1980 | Chemistry |
| 292 | John Bardeen | United States | 1956 | Physics |
| 326 | John Bardeen | United States | 1972 | Physics |
| 285 | Linus C. Pauling | United States | 1954 | Chemistry |
| 309 | Linus C. Pauling | United States | 1962 | Peace |
| 706 | Marie Skłodowska-Curie | Poland | 1903 | Physics |
| 709 | Marie Skłodowska-Curie | France | 1911 | Chemistry |

我们将第一个和最后一个的重复项合并以获取全部。如果使用旧版本的 Pandas，你可能需要使用参数 `take_last=True`。

快速的网络检查显示，我们拥有正确的四位双重奖项获奖者。

假设我们已经捕获了不需要的重复项，让我们继续处理数据的其他“脏”方面。

### 处理缺失字段

让我们通过计算 `DataFrame` 来看看在*空*字段方面的情况：

```python
df.count()
Out:
category           864 # missing field
date_of_birth      857
date_of_death      566
gender             858 # seven missing genders
link               865
name               865
country            865
place_of_birth     831
place_of_death     524
text               865
year               865
dtype: int64
```

我们似乎缺少一个 `category` 字段，这表明存在数据录入错误。如果你记得，在抓取诺贝尔奖数据时，我们根据一个有效列表检查了类别（参见示例 4-3）。其中一个似乎未能通过此检查。让我们通过抓取类别字段为空的行并显示其姓名和文本列来找出是哪一个：

```python
df[df.category.isnull()][['name', 'text']]
Out:
              name                          text
922  Alexis Carrel  Alexis Carrel , Medicine, 1912
```

我们为获奖者保存了原始链接文本，如你所见，Alexis Carrel 被列为获得诺贝尔奖 `Medicine`，而它应该是 `Physiology or Medicine`。让我们现在更正它：

```python
df.ix[df.name == 'Alexis Carrel', 'category'] = 'Physiology or Medicine'
```

我们还缺少七位获奖者的 `gender`。让我们列出他们：

```python
df[df.gender.isnull()]['name']
Out:
3                          Institut de Droit International
156                              Friends Service Council
574                                   Amnesty International
```

### 处理时间和日期

目前，`date_of_birth`和`date_of_death`字段由字符串表示。正如我们所见，维基百科非正式的编辑指南导致了多种不同的时间格式。我们原始的`DataFrame`在前10条记录中就展示了令人印象深刻的格式多样性：

```python
df[['name', 'date_of_birth']]
Out[14]:
```

| | name | date_of_birth |
|---|------|---------------|
| 0 | César Milstein | 8 October 1927 |
| 2 | Vladimir Prelog | July 23, 1906 |
| 9 | Georges Pire | 1910-02-10 |

为了比较日期字段（例如，用*获奖年份*减去*出生日期*来计算获奖者的年龄），我们需要将它们转换为允许此类操作的格式。毫不奇怪，Pandas 擅长解析混乱的日期和时间，默认将其转换为 NumPy 的 `datetime64` 对象，该对象拥有大量有用的方法和运算符。

要将时间列转换为 `datetime64`，我们使用 Pandas 的 `to_datetime` 方法：

```python
pd.to_datetime(df.date_of_birth, errors='raise')
Out:
0     1927-10-08
4     1829-07-26
    ...
1050  1906-09-06
1051  1931-11-26
Name: date_of_birth, Length: 858, dtype: datetime64[ns]
```

`errors`的默认值是`ignore`，但我们希望标记错误。

默认情况下，`to_datetime`会忽略错误，但在这里我们想知道 Pandas 是否无法解析某个`date_of_birth`，以便我们有机会手动修复它。值得庆幸的是，转换过程没有出错。

对`date_of_death`字段运行`to_datetime`会引发一个`ValueError`，而且这个错误信息没什么帮助，没有指明是哪个条目触发了它。

```python
In [143]: pd.to_datetime(df.date_of_death, errors='raise')
----------------------------------------------------------------
ValueError                    Traceback (most recent call last)
...
    301     if arg is None:
ValueError: month must be in 1..12
```

一种简单的方法来查找错误日期是遍历我们的数据行，并捕获和显示任何错误。Pandas 有一个方便的`iterrows`方法，它提供了一个行迭代器。结合 Python 的`try-except`块，这可以成功找到我们有问题的日期字段。

```python
for i, row in df.iterrows():
    try:
        pd.to_datetime(row.date_of_death, errors='raise')
    except:
        print('%s(%s, %d)' % (row.date_of_death.ljust(30),
                               row['name'], i))
```

对单行运行`to_datetime`并捕获任何错误。我们将死亡日期在宽度为30的文本列中左对齐。Pandas 行有一个遮蔽的 Name 属性，所以我们使用字符串键访问`[name]`。

这列出了有问题的行：

```
1968-23-07                     (Henry Hallett Dale, 150)
May 30, 2011 (aged 89)         (Rosalyn Yalow, 349)
living                         (David Trimble, 581)
Diederik Korteweg              (Johannes Diderik van der Waals, 746)
living                         (Shirin Ebadi, 809)
living                         (Rigoberta Menchú, 833)
1 February 1976, age 74        (Werner Karl Heisenberg, 858)
```

这很好地展示了协作编辑中可能出现的数据错误类型。

尽管最后一种方法有效，但每当你发现自己在遍历 Pandas `DataFrame`的行时，你应该停下来思考一下，尝试找到一种更好的方法，一种利用多行数组处理的方法，这是 Pandas 效率的一个基本方面。

一种更好的查找错误日期的方法利用了 Pandas 的`to_datetime`方法有一个`coerce`参数这一事实，如果设置为`True`，它会将任何日期异常转换为`NaT`（非时间），这是`NaN`的时间等价物。然后，我们可以基于`NaT`日期行从结果`DataFrame`创建一个布尔掩码，生成图7-1。

```python
with_death_dates = df[df.date_of_death.notnull()]  # 1
bad_dates = pd.isnull(pd.to_datetime(
            with_death_dates.date_of_death, errors='coerce'))  # 2
with_death_dates[bad_dates][['category', 'date_of_death',
'name']]
```

1.  获取所有日期字段非空的行。
2.  通过将失败的转换强制为`NaT`后检查空值（`NaT`），为`with_death_dates`中的所有错误日期创建一个布尔掩码。对于较旧的 Pandas 版本，你可能需要使用`coerce=True`。

| | category | date_of_death | name |
|---|------------|-------------|---------------------------|
| 150 | Physiology or Medicine | 1968-23-07 | Henry Hallett Dale |
| 349 | Physiology or Medicine | May 30, 2011 (aged 89) | Rosalyn Yalow |
| 581 | Peace | living | David Trimble |
| 746 | Physics | Diederik Korteweg | Johannes Diderik van der Waals |
| 809 | Peace | living | Shirin Ebadi |
| 833 | Peace | living | Rigoberta Menchú |
| 858 | Physics | 1 February 1976, age 74 | Werner Karl Heisenberg |

*图7-1. 无法解析的日期字段*

根据你想要的严格程度，这些可以手动更正或强制转换为 NumPy 的`NaN`等价时间`NaT`。我们有超过500个有效的死亡日期，这足以进行一些有趣的时间统计，所以我们将再次运行`to_datetime`并将错误强制为 null：

```python
df.date_of_death = pd.to_datetime(df.date_of_death,
    errors='coerce')
```

现在我们的时间字段已经是可用格式了，让我们添加一个字段来表示获奖者获得诺贝尔奖时的年龄。为了获取新日期的年份值，我们需要告诉 Pandas 它正在处理一个日期列，使用`DatetimeIndex`方法。

```python
df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth).year
```

将列转换为`DatetimeIndex`，一个`datetime64`数据的`ndarray`，并使用`year`属性。

让我们使用新的`award_age`字段来看看诺贝尔奖最年轻的获得者：

```python
# 对于较旧的 Pandas 使用 +sort+
df.sort_values('award_age').iloc[:10]
    [['name', 'award_age', 'category', 'year']]
```

Out:

| | name | award_age | category | year |
|---|------|-----------|----------|------|
| 725 | Malala Yousafzai | 17 | Peace | 2014 |
| 525 | William Lawrence Bragg | 25 | Physics | 1915 |
| 626 | Georges J. F. Köhler | 30 | Physiology or Medicine | 1976 |
| 247 | Carl Anderson | 31 | Physics | 1936 |
| 858 | Werner Karl Heisenberg | 31 | Physics | 1932 |
| 294 | Tsung-Dao Lee | 31 | Physics | 1957 |
| 146 | Paul Dirac | 31 | Physics | 1933 |
| 226 | Tawakkul Karman | 32 | Peace | 2011 |
| 986 | Frederick G. Banting | 32 | Physiology or Medicine | 1923 |
| 877 | Rudolf Mössbauer | 32 | Physics | 1961 |

关于为女性教育而进行的行动主义，我推荐阅读更多关于马拉拉鼓舞人心的故事。

现在我们的日期字段已经是可操作的形式了，让我们看看完整的`clean_data`函数，它总结了本章的清理工作。

### 完整的 clean_data 函数

对于像抓取的维基百科数据集这样手动编辑的数据，你不太可能在第一次就捕获所有错误。因此，预计在数据探索阶段会发现一些错误。尽管如此，我们的诺贝尔奖数据集看起来非常好用。我们将其标记为清理完成，本章任务到此结束。示例 7-4 展示了我们为实现这一清理工作所采取的步骤。

#### 示例 7-4. 完整的诺贝尔奖数据集清理函数

```python
def clean_data(df):
    df = df.replace('', np.nan)
    df_born_in = df[df.born_in.notnull()]
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') &
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
    df = df.reindex(np.random.permutation(df.index))
    df = df.drop_duplicates(['name', 'year'])
    df = df.sort_index()
    df.ix[df.name == 'Alexis Carrel', 'category'] = \
        'Physiology or Medicine'
    df.ix[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # remove institutional prizes
    df.ix[df.name == 'Hiroshi Amano', 'date_of_birth'] = \
        '11 September 1960'
    df.date_of_birth = pd.to_datetime(df.date_of_birth)
    df.date_of_death = pd.to_datetime(df.date_of_death,
        errors='coerce')
    df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth) \
        .year
```

1.  创建一个包含 `born_in` 字段行的 `DataFrame`。
2.  在随机化行顺序后，从 `DataFrame` 中移除重复项。
3.  将日期列转换为实用的 `datetime64` 数据类型。

### 保存清理后的数据集

现在，让我们使用上一章编写的实用方法（参见“MongoDB”）将清理函数的结果保存到我们的 Mongo 数据库中。

```python
df_clean, df_born_in = clean_data()

dataframe_to_mongo(df_clean, 'nobel_prize', 'winners')
dataframe_to_mongo(df_born_in, 'nobel_prize', 'winners_born_in')
```

将清理后的 `DataFrame` 保存到 `nobel_prize` 数据库，集合名称为 `winners_cleaned`。

我们还将 `df_clean` `DataFrame` 的一个副本保存到本地 *data* 目录中的 SQLite `nobel_prize` 数据库。我们将用它来演示 Flask-Restless SQL Web API（参见[待添加链接]）。三行 Python 代码和数据框的 `to_sql` 方法就能简洁地完成这项工作（更多详情请参见“SQL”）：

```python
import sqlalchemy

engine = sqlalchemy.create_engine(
    'sqlite:///data/nobel_prize.db')
df_clean.to_sql('winners', engine)
```

### 合并 DataFrame

此时，我们还可以创建一个合并数据库，包含我们清理后的 `winners` 数据以及我们在“使用管道抓取文本和图像”中抓取的图像和传记数据集。这将提供一个很好的机会来演示 Pandas 合并 `DataFrame` 的能力。以下代码展示了如何合并 `df_clean` 和传记数据集：

```python
# Read the Scrapy bio-data into a DataFrame
df_winners_bios = pd.read_json(
    open('data/scrapy_nwinners_minibio.json'))

df_winners_all = pd.merge(df_clean, df_winners_bios,
    how='outer', on='link')
```

Pandas 的 `merge` 接受两个 `DataFrame` 并基于共享的列名（本例中为 `link`）进行合并。`how` 参数指定如何确定哪些键应包含在结果表中，其工作方式与 SQL 连接相同。在本例中，`outer` 指定 `FULL_OUTER_JOIN`。

合并两个 `DataFrame` 会导致合并数据集中出现冗余，行数超过了 858 个获奖者行：

```python
df_winners_all.count()
Out:
award_age         1023
category          1023
...
bio_image          978
mini_bio          1086
```

我们可以通过使用 `drop_duplicates` 轻松移除这些冗余，该方法会在移除任何没有 `name` 字段的行后，删除任何共享 `link` 和 `year` 字段的行：

```python
df_winners_all = df_winners_all[~df_winners_all.name.isnull()] \
    .drop_duplicates(subset=['link', 'year'])
```

快速计数显示，我们现在拥有正确数量的获奖者，其中 770 人有图像，除一人外所有人都有 `mini_bio`：

```python
df_winners_all.count()
award_age         858
category          858
...
bio_image         770
mini_bio          857
dtype: int64
```

在我们清理数据集的同时，让我们看看哪位获奖者缺少 `mini_bio` 字段：

```python
df_winners_all[df_winners_all.mini_bio.isnull()]
Out:
...
                                              link      name  \
229  http://en.wikipedia.org/wiki/L%C3%AA_%C3...  Lê Đức Thọ
...
```

结果发现是越南和平奖获得者黎德寿的维基百科链接创建中存在一个 Unicode 错误。这可以手动修正。

最后，只需将我们的合并数据集保存到 MongoDB：

```python
dataframe_to_mongo(df_winners_all, 'nobel_prize', 'winners_all')
```

有了我们清理好的数据，

## 总结

在本章中，你学习了如何清理一个相当混乱的数据集，生成的数据将更易于探索和一般性处理。在此过程中，我们介绍了许多新的 Pandas 方法和技术，以扩展上一章对 Pandas 基础的介绍。

在下一章中，我们将使用新生成的数据集，开始了解诺贝尔奖获得者、他们的国家、性别、年龄，以及我们能找到的任何有趣的相关性（或缺乏相关性）。

1.  *大*是一个非常相对的术语，但 Pandas 几乎可以处理任何适合你计算机 RAM 内存的数据，而 `DataFrame` 就存储在其中。
2.  Pandas 使用 `MultiIndex` 对象支持多重索引。这提供了一种非常强大的方式来细化高维数据。详情请查看 [Pandas 文档](link)。
3.  默认情况下，Pandas 使用 NumPy 的 `NaN`（非数字）浮点数来表示缺失值。
4.  一个有趣的可视化可能是绘制诺贝尔奖获得者从其祖国迁移的图表。
5.  参见 IEEE 754 和 [http://en.wikipedia.org/wiki/NaN](http://en.wikipedia.org/wiki/NaN)。
6.  正如你将在下一章看到的，`born_in` 字段包含了一些关于诺贝尔奖获得者流动的有趣信息。我们将为此目的保留一份副本。
7.  虽然法国是居里的第二故乡，但她保留了波兰国籍，并将她发现的第一个放射性同位素以她的祖国命名为 *钋*。
8.  一些用户将此类警告视为唠叨的偏执。参见 [Stack Overflow](link) 上的讨论。
9.  可以使用 `pd.options.mode.chained_assignment = None  # default=warn` 关闭它们。
10. 根据数据集的不同，清理阶段不太可能捕获所有违规者。

## 第 8 章. 使用 Matplotlib 可视化数据

> **致早期发布读者的说明**
>
> 通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。
>
> 这将是最终书籍的第 10 章。
>
> 如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 sevans@oreilly.com。

作为数据可视化者，掌握数据的最佳方法之一是使用交互式可视化，利用各种图表和绘图来总结和提炼数据集。传统上，这个探索阶段的成果会以静态图表呈现，但越来越多地被用来构建更具吸引力的交互式网页图表，例如你可能见过的酷炫 D3 可视化（我们将在[待添加链接]中构建其中一个）。

Python 的 Matplotlib 及其扩展家族（例如专注于统计的 Seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 Notebook 版本）交互式使用，提供了一种非常强大且直观的方式来发现数据中的有趣点。在本章中，我们将介绍 Matplotlib 及其优秀的扩展之一 Seaborn。

### Pyplot 与面向对象的 Matplotlib

Matplotlib 可能会让人感到相当困惑，尤其是当你开始在网上随意浏览示例时。主要的复杂因素在于，创建图表有两种主要方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 `pyplot` 模块交互。第二种面向对象的方法则使用更熟悉的图形和坐标轴类的概念，提供了一种编程替代方案。我将在接下来的部分中阐明它们的区别，但作为一个粗略的经验法则，如果你正在交互式地处理单个图表，`pyplot` 的全局状态是一个方便的快捷方式。对于所有其他场合，使用面向对象的方法显式地声明你的图形和坐标轴是合理的。

### 启动交互式会话

我们将使用 [Jupyter notebook](https://jupyter.org/) 进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后，你可以在 IPython 会话中使用 [Matplotlib 魔术命令](https://ipython.readthedocs.io/en/stable/interactive/magics.html) 之一来启用交互式 Matplotlib。单独使用 `%matplotlib` 将使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应适用于标准和基于 Qt 的 IPython：

```
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，可以使用 `inline` 指令。请注意，使用内联绘图时，创建后无法修改它们，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论你是交互式地使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

#### 注意

你会发现许多 Matplotlib 示例使用 `pylab`。Pylab 是一个便捷模块，它在单个命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 NumPy。Pylab 现在基本上已经弃用了，但即使没有弃用，我仍然建议避免使用这个命名空间，并显式地合并导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 Pandas 不是强制性的，但 Matplotlib 的设计旨在与它们良好协作，能够处理 NumPy `数组`，并由此关联处理 Pandas `Series`。

创建内联图形的能力是享受与 Matplotlib 交互的关键，我们在 IPython 中通过以下“魔术”命令实现这一点：

```
In [0]: %matplotlib inline
```

你的 Matplotlib 图表现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebooks 中，图表被合并到活动单元格中。

#### 修改图表

在内联模式下，运行 IPython 单元格或（多行）输入后，绘图上下文会被刷新。这意味着你不能使用 `gcf`（获取当前图形）方法从先前的单元格或输入中更改图表，而必须在新的输入/单元格中重复所有绘图命令并进行任何添加或修改。

### 使用 Pyplot 全局状态进行交互式绘图

`pyplot` 模块提供了一个你可以交互式操作的全局状态。这旨在用于交互式数据探索，在创建简单图表（通常包含单个图形）时效果最佳。`pyplot` 很方便，你看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后会看到）就显得尤为重要。在演示全局绘图的使用之前，让我们借助 Pandas 有用的 `period_range` 方法创建一些要显示的随机数据：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') ①
x = x.to_timestamp().to_pydatetime() ②
y = np.random.randn(200, 3).cumsum(0) ③
```

1.  创建一个包含 200 个日（`d`）元素的 Pandas `datetime` 索引，从当前时间（`datetime.now()`）开始。
2.  将 `datetime` 索引转换为 Python `datetime` 对象。
3.  创建三个 200 元素的随机数组，沿 0 轴累加求和。

我们现在有一个包含 200 个时间槽的 y 轴，以及三个用于互补 x 值的随机数组。这些作为单独的参数传递给（`线`）`plot` 方法：

```
plt.plot(x, y)
```

这给出了图 8-1 所示的并不特别鼓舞人心的图表。注意 Matplotlib 如何自然地处理多维 NumPy 线数组。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_226_0.png)

*图 8-1. 默认线图*

尽管 Matplotlib 的默认设置普遍认为不够理想，但其优势之一在于你可以进行大量的自定义。这就是为什么存在一个丰富的图表库生态系统，它们用更好的默认设置、更具吸引力的配色方案等来包装 Matplotlib。让我们通过使用原生 Matplotlib 来定制我们的默认图表，看看其中一些自定义操作。

### 配置 Matplotlib

Matplotlib 提供了广泛的[配置](https://matplotlib.org/stable/tutorials/introductory/customizing.html)，可以在 [matplotlibrc 文件](https://matplotlib.org/stable/users/explain/customizing.html#the-matplotlibrc-file) 中指定，也可以通过类似字典的 `rcParams` 变量动态指定。这里我们更改绘图线的宽度和默认颜色：

```
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # 红色
```

你可以在[主站点](https://matplotlib.org/stable/users/explain/customizing.html#the-matplotlibrc-file)找到一个示例 `matplotlibrc` 文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

#### 设置图形大小

如果你的图表默认可读性差或宽高比不理想，你可能需要更改其大小。默认情况下，Matplotlib 使用英寸作为绘图大小单位。考虑到 Matplotlib 可以保存到的众多后端（通常是基于矢量图形的），这是合理的。这里我们使用 `pyplot` 将图形大小设置为八乘四英寸，使用 `rcParams` 和 `gcf`：

```
# 将图形大小设置为 8 x 4 英寸
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

#### 点，而非像素

Matplotlib 使用点（points），而非像素（pixels）来测量其图形的大小。这是印刷质量出版物公认的度量标准，而 Matplotlib 用于提供出版物质量的图像。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整这一点。这个数字越高，图像质量越好。对于在 IPython 会话期间交互式显示的内联图形，分辨率通常是用于生成绘图的后端引擎（例如 Qt、WXAgg、tkinter）的产物。有关后端的解释，请参见此处。

#### 标签和图例

图 8-1 需要（除其他外）告诉我们这些线代表什么。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它是高度可配置的。标记我们的三条线涉及一点间接性，因为 plot 方法只接受一个标签，它会应用于生成的所有线条。有用的是，plot 命令返回所有创建的 Line2D 对象。这些可以被 legend 方法用来设置单独的标签。

```
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

legend 方法可以设置标签、建议图例框的位置，并配置许多其他内容：

```
plt.legend(plots, ('foo', 'bar', 'baz'),
           loc='best',
           framealpha=0.5,
           prop={'size':'small', 'family':'monospace'})
```

-   设置我们三个绘图的标签。
-   使用最佳位置应避免遮挡线条。
-   设置图例的透明度。
-   这里我们调整图例的字体属性。

#### 标题和坐标轴标签

为你的坐标轴添加标题和标签非常简单：

```
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 `figtext` 方法添加一些文本：

```
plt.figtext(0.995, 0.01,
            u'© Acme designs 2021',
            ha='right', va='bottom')
```

-   文本相对于图形大小的位置。
-   水平（`ha`）和垂直（`va`）对齐方式。

完整的代码如示例 8-1 所示，生成的图表如图 8-2 所示。

##### 示例 8-1. 自定义线图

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

-   这将为图形添加虚线网格，标记坐标轴刻度。
-   `tight_layout` 方法应确保你所有的绘图元素都在图形框内。否则，你可能会发现刻度-

### 随机趋势

![](img/14fb36e8b05dc3de26ba3a137ab24b30_231_0.png)

*图 8-2. 自定义折线图*

我们在[示例 8-1](link)中使用了`tight_layout Welch`方法，以防止绘图元素被遮挡或截断。已知`tight_layout`在某些系统上会引起问题，特别是OS X。如果您遇到任何问题，这个[问题讨论帖](link)可能会有所帮助。目前，最好的建议是在当前图形上使用`set_tight_layout`方法：

```python
plt.gcf().set_tight_layout(True)
```

### 保存图表

Matplotlib的一个亮点在于保存图表，它提供了多种输出格式。⁶ 可用的格式取决于可用的后端，但通常支持PNG、PDF、PS、EPS和SVG。

保存操作非常简单：

```python
plt.tight_layout()  # 将绘图强制调整到图形尺寸
plt.savefig('mpl_3lines_custom.svg')
```

您可以使用`format="svg"`显式设置格式，但Matplotlib能识别.svg后缀。为避免标签被截断，请使用`tight_layout`方法。⁷

### 图形与面向对象的Matplotlib

如上所示，交互式操作Pyplot的全局状态对于快速数据草图和单图工作非常有效。但是，如果您想对图表有更多控制，Matplotlib的`figure`和`axes`面向对象编程方法是正确的选择。您看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的Matplotlib，我们处理的是一个`figure`，您可以将其视为一个绘图区域，其中嵌入了一个或多个坐标轴（或绘图）。`figure`和`axes`都有可以独立指定的属性。从这个意义上说，前面讨论的交互式`pyplot`路径是在全局图形的单个坐标轴上进行绘图。

我们可以使用Pyplot的`figure`方法创建一个图形：

```python
fig = plt.figure(
        figsize=(8, 4), # 图形尺寸，单位为英寸
        dpi=200, # 每英寸点数
        tight_layout=True, # 使坐标轴、标签等适应画布
        linewidth=1, edgecolor='r' # 1像素宽，红色边框
        )
```

如您所见，图形与全局`pyplot`模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即`fig.text()`与`plt.fig_text()`相对）。每个`figure`可以有多个坐标轴，每个坐标轴类似于单个全局绘图状态，但具有显著优势：一个图形上可以存在多个坐标轴，每个坐标轴都有独立的属性。

### 坐标轴与子图

`figure.add_axes`方法允许精确控制坐标轴在图形中的位置（例如，使您能够将较小的绘图嵌入主图中）。绘图元素的定位使用0 → 1坐标系，其中1代表图形的宽度或高度。您可以使用四元素列表或元组来指定位置，设置左下角和右上角边界[bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]：

```python
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

**示例 8-2**展示了使用我们的随机测试数据，将较小的坐标轴插入较大坐标轴所需的代码。结果如**图 8-3**所示。

*示例 8-2. 使用figure.axes插入绘图*

```python
fig = plt.figure(figsize=(8,4))
# --- 主坐标轴
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('带有插入子坐标轴的主坐标轴')
ax.plot(x, y[:,0])
ax.set_xlabel('日期')
ax.set_ylabel('累计和')
# --- 插入的坐标轴
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' 代表绿色
ax.set_xticks([])
```

1.  这里选择我们随机NumPy y数据的第一列。
2.  移除嵌入绘图的x刻度和标签。

# 带有插入子坐标轴的主坐标轴

![](img/14fb36e8b05dc3de26ba3a137ab24b30_235_0.png)

*图 8-3. 使用figure.add_axes插入的绘图*

尽管`add_axes`为我们提供了很大的空间来微调图表的外观，但大多数时候，Matplotlib内置的网格布局系统让事情变得简单得多。⁸ 最简单的选项是使用`figure.subplots`，它允许您指定等大小绘图的行-列布局。如果您想要一个包含不同大小绘图的网格，`gridspec`模块是您的首选。

不带参数调用`subplots`会返回一个带有单个坐标轴的图形。这在使用上最接近Pyplot状态机。示例8-3展示了与示例8-1中`pyplot`演示等效的图形和坐标轴，生成了图8-2中的图表。注意对`figure`和`axes`使用了“setter”方法。

*示例 8-3. 使用单个图形和坐标轴绘图*

```python
figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best',
          framealpha=0.25,
          prop={'size':'small', 'family':'monospace'})
ax.set_title('随机趋势')
ax.set_xlabel('日期')
ax.set_ylabel('累计和')
ax.grid(True)
figure.text(0.995, 0.01, u'\u00a9 Acme Designs 2021',
            ha='right', va='bottom')
figure.tight_layout()
```

调用`subplots`并指定行数（`nrows`）和列数（`ncols`）的参数（如示例8-4所示），允许多个绘图放置在网格布局上（结果见图8-4）。调用`subplots`返回图形和一个坐标轴数组，按行-列顺序排列。在示例中，我们指定了一列，因此`axes`是一个包含三个堆叠坐标轴的单维数组。我们利用Python便捷的`zip`方法生成三个包含线条数据的字典。`zip`接受长度为*n*的列表或元组，并返回*n*个列表，通过按顺序匹配元素形成：

```python
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在`for`循环中，我们使用`enumerate`提供一个索引`i`，我们用它按行选择一个坐标轴，并使用我们打包好的`labelled_data`来提供绘图属性。

注意`subplots`调用中指定的共享x轴和y轴。这使得三个图表的比较变得容易，特别是在现在已归一化的y轴上。为避免冗余的x标签，我们只在最后一行调用`set_xlabel`，使用Python便捷的负索引。

*示例 8-4. 使用子图*

```python
fig, axes = plt.subplots(
                    nrows=3, ncols=1, ①
                    sharex=True, sharey=True, ②
                    figsize=(8, 8))
labelled_data = zip(y.transpose(), ③
                    ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('三个随机趋势', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('累计和')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
```

1.  指定一个三行一列的子图网格。
2.  我们希望共享x轴和y轴，自动调整限制以便于比较。
3.  将y转置为行-列形式，并将线条数据、标签和线条颜色打包在一起。
4.  为共享的x轴中的最后一个添加标签。

现在我们已经介绍了IPython和Matplotlib交互式工作的两种方式：使用全局状态（通过`plt`访问）和面向对象API，让我们来看一些您将用于探索数据集的常见图表类型。

# 三个随机趋势

![](img/14fb36e8b05dc3de26ba3a137ab24b30_238_0.png)

*图 8-4. 三个子图*

### 图表类型

除了刚才演示的折线图，Matplotlib还有许多其他图表类型可用。我现在将演示一些在探索性数据可视化中常用的类型。

### 柱状图

简单的柱状图是许多可视化数据探索的主力。与大多数Matplotlib图表一样，它有相当多的自定义选项。我们现在将介绍几个变体，让您了解其要点。

示例8-5中的代码生成了图8-5中的柱状图。注意您必须指定自己的柱子和标签位置。这种灵活性深受Matplotlib核心用户喜爱，并且相当容易掌握。尽管如此，这可能会变得繁琐。在这里编写一些辅助方法是微不足道的，而且有许多库封装了Matplotlib，使事情变得更用户友好一些。正如我们将在第9章看到的，Pandas内置的基于Matplotlib的绘图使用起来要简单得多。

*示例 8-5. 一个简单的柱状图*

```python
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data =    [3, 6, 10, 4]

bar_width = 0.5
xlocations = np.array(range(len(foo_data))) + bar_width
plt.bar(xlocations, foo_data, width=bar_width)
plt.yticks(range(0, 12))
plt.xticks(xlocations, labels)
plt.title("Prizes won by Fooland")
plt.gca().get_xaxis().tick_bottom()
plt.gca().get_yaxis().tick_left()
```

① 这里我们创建柱子的中心位置，间隔为两个bar_width。
② 这将刻度标签放置在柱子的中心。

### Fooland 获得的奖项

![](img/14fb36e8b05dc3de26ba3a137ab24b30_240_0.png)

### 图 8-5. 一个简单的条形图

多组条形图尤其有用。在示例 8-6 中，我们添加了更多国家数据（一个虚构的 Barland），并使用 `subplots` 方法生成分组条形图（见图 8-6）。我们再次手动指定条形位置，添加了两组条形——这次使用 `ax.bar`。请注意，我们坐标轴的 x 轴范围会自动以 0.5 为增量进行合理调整：

```python
ax.get_xlim()
# Out: (-0.5, 3.5)
```

如果自动缩放无法达到预期效果，请使用相应的设置方法（本例中为 `set_xlim`）。

### 示例 8-6. 创建分组条形图

```python
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4  # ①
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland')  # ②
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')
#--- ticks, labels, grids, and title
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2)  # ③
```

1.  对于宽度为 1 的两组条形，此条形宽度提供了 0.1 的条形间距。
2.  Matplotlib 支持标准 HTML 颜色，接受十六进制值或颜色名称。
3.  我们使用 `pad` 参数指定图形周围的边距，其值为字体大小的分数。

这将以每英寸 200 点的高分辨率保存图形。

### 各国奖项

![](img/14fb36e8b05dc3de26ba3a137ab24b30_243_0.png)

### 图 8-6. 分组条形图

使用水平条形图通常很有用，特别是当条形数量很多和/或你使用刻度标签时，这些标签如果放在同一行可能会相互重叠。将图 8-6 旋转过来很容易，只需将 `bar` 方法替换为其水平对应方法 `barh`，并交换坐标轴标签和范围即可（见图 8-7）。

### 示例 8-7. 将示例 8-6 转换为水平条形图

```python
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label=' Fooland')
ax.barh(ylocs, bar_data, bar_width, color='perpu', label='Barland')
# --- labels, grids and title, then save
ax.set_xticks(range(12))
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# ...
```

1.  要创建水平条形图，我们使用 `barh` 代替 `bar`。
2.  水平图表需要交换水平轴和垂直轴。

### 各国奖项

![](img/14fb36e8b05dc3de26ba3a137ab24b30_245_0.png)

图例：Fooland（浅橙色），Barland（深橙色）

X 轴：奖项数量（0 到 11）

Y 轴类别：和平、文学、化学、物理

### 图 8-7. 将条形图旋转为水平方向

在 Matplotlib 中实现堆叠条形图很容易。⁹ 示例 8-8 将图 8-6 转换为堆叠形式；图 8-8 展示了结果。技巧是使用 `bar` 的 `bottom` 参数，将升起的条形底部设置为前一组的顶部。

### 示例 8-8. 将示例 8-6 转换为堆叠条形图

```python
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc',
      label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',
      label='Barland', bottom=foo_data)
# --- labels, grids and title, then save
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
```

1.  foo_data 和 bar_data 条形组共享相同的 x 位置。
2.  bar_data 组的底部是 foo_data 的顶部，从而形成堆叠条形图。

### 各国奖项

![](img/14fb36e8b05dc3de26ba3a137ab24b30_247_0.png)

### 图 8-8. 堆叠条形图

### 一个简单的散点图

![](img/14fb36e8b05dc3de26ba3a137ab24b30_249_0.png)

### 图 8-9. 一个简单的散点图

我们可以通过传递一个标记大小数组和颜色索引到当前默认的颜色映射表来调整单个点的大小和颜色。需要注意的一点，可能会令人困惑的是，我们指定的是标记边界框的面积，而不是圆的直径。这意味着如果我们想让点的直径加倍，我们必须将大小增加四倍。¹⁰ 在示例 8-10 中，我们为简单的散点图添加了大小和颜色信息，生成了图 8-10。

### 示例 8-10. 调整点的大小和颜色

```python
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) ①
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 ②
ax.scatter(x, y, s=size, c=colors, alpha=0.5) ③
fig...
```

1.  这会产生 100 个介于 0 和 1 之间的随机颜色值，用于默认的颜色映射表。
2.  我们使用幂运算符 ** 对 2 到 10 之间的值（我们标记的宽度范围）进行平方。
3.  我们使用 alpha 参数使标记半透明。

### 一个简单的散点图

![](img/14fb36e8b05dc3de26ba3a137ab24b30_251_0.png)

### 图 8-10. 调整点的大小和颜色

> **MATPLOTLIB 颜色映射表**

Matplotlib 有大量可用的颜色映射表，选择合适的映射表可以显著提高可视化质量。详情请参阅[颜色映射表文档](...)。

### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中是散点图的 x 和 y 坐标。这条线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 和 NumPy 交互的好方法。

在示例 8-11 中，NumPy 非常有用的 `polyfit` 函数用于生成由 x 和 y 数组定义的点的最佳拟合线的梯度和常数。然后我们在与散点图相同的坐标轴上绘制这条线（见图 8-11）。

### 示例 8-11. 带回归线的散点图

```python
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y ,1)  # ①
ax.plot(x, m*x + c)  # ②
```

1.  我们使用 NumPy 的一维 `polyfit` 来获取穿过我们随机点的最佳拟合线的梯度 (m) 和常数 (c)。
2.  使用梯度和常数在散点图的坐标轴上绘制一条线 (y = mx + c)。

### 带回归线的散点图

![](img/14fb36e8b05dc3de26ba3a137ab24b30_253_0.png)

图 8-11. 带回归线的散点图

进行线性回归时，绘制置信区间通常是个好主意。这可以让人了解线条拟合的可靠性，这基于点的数量和分布。置信区间可以通过 Matplotlib 和 NumPy 实现，但有点麻烦。幸运的是，有一个基于 Matplotlib 构建的库，它具有用于统计分析和数据可视化的额外专用功能，并且在许多人看来，其外观比 Matplotlib 的默认设置要好得多。这个库就是 Seaborn，我们现在将快速了解一下。

### Seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中¹¹，并且对我们数据可视化者同样重要的是，它们能与 Pandas 良好协作：

- *Bokeh* 是一个以 Web 为导向的交互式可视化库，生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。这是一项伟大的成就，其设计哲学与 D3 类似。¹²

但对于那种需要感受数据并建议可视化的交互式、探索性数据可视化，我推荐 **Seaborn**。Seaborn 用一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、Pandas 以及 Scipy 和 **Statsmodels** 中的统计例程良好协作。

Seaborn 的一个优点是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 广泛的工具来调整图表。从这个意义上说，它不是 Matplotlib 和相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 Seaborn，只需扩展你的标准 Matplotlib 导入即可：

```python
import numpy as np
import pandas as pd
```

import seaborn as sns # 依赖于 matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt

Matplotlib 提供了多种绘图风格，可以通过调用 `use` 方法并传入样式键来调用。让我们将当前样式设置为 Seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以[在此处](#)查看所有可用的样式及其视觉效果。

Seaborn 的许多函数都设计为接受 Pandas 的 `DataFrame`，允许你指定，例如，描述二维散点的列值。让我们使用 [示例 8-9](#) 中现有的 x 和 y 数组来创建一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些包含 x (`'dummy_x'`) 和 y (`'dummy_y'`) 列的 `data`。[示例 8-12](#) 演示了如何使用 Seaborn 专用的线性回归绘图函数 `lmplot`，它生成了 [图 8-12](#) 中的图表。请注意，对于某些 Seaborn 绘图，要调整图形大小，我们需要以英寸为单位传递高度和宽高比（宽度/高度）。另请注意，Seaborn 共享 `pyplot` 的全局上下文。

### 示例 8-12. 使用 Seaborn 绘制线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y',
           height=4, aspect=2)
plt.tight_layout()
```

1.  `x` 和 `y` 参数指定了 `DataFrame` 数据中定义绘图点坐标的列名。
2.  要设置图形大小，我们提供以英寸为单位的高度和宽高比（宽度/高度）。
3.  Seaborn 共享 `pyplot` 的全局上下文，允许你像保存 Matplotlib 图表一样保存其图表。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_256_0.png)

### 图 8-12. 使用 Seaborn 绘制线性回归图

正如你对一个强调图表美观性的库所期望的那样，Seaborn 允许大量的视觉自定义。让我们对图 8-12 的外观进行一些更改，并将置信区间调整为 68% 的标准误差估计（结果见图 8-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"},
           line_kws={"linewidth": 2, "linestyle":'--',
                     "color": "seagreen"},
           markers='D',
           ci=68)
```

1.  提供散点图组件的关键字参数，将点的颜色设置为石板灰。
2.  提供折线图组件的关键字参数，设置线宽和样式。
3.  使用 Matplotlib 标记代码 *D* 将绘图标记设置为菱形。
4.  我们将置信区间设置为 68%，即标准误差估计。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_258_0.png)

*图 8-13. 自定义 Seaborn 散点图*

Seaborn 提供了许多超越 Matplotlib 基本功能的有用绘图。让我们看看其中一个最有趣的，使用 Seaborn 的 `FacetGrid` 来绘制多维数据的反射。

### FacetGrids

通常被称为“网格”或“格子”绘图，在数据集的不同子集上绘制同一绘图的多个实例的能力是获得数据鸟瞰图的好方法。大量信息可以在一个绘图中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 普及的[小多图](https://en.wikipedia.org/wiki/Small_multiple)有关。

`FacetGrid` 要求数据采用 Pandas `DataFrame` 的形式（参见 ["DataFrame"](#)），并采用 ggplot 的创建者 Hadley Wickham 所称的“整洁”形式，这意味着 `DataFrame` 中的每一列应该是一个变量，每一行是一个观测值。

让我们使用 Seaborn 的测试数据集之一 Tips [13] 来展示 `FacetGrid` 的实际应用。Tips 是一个小型数据集，显示了小费在不同维度（如星期几或顾客是否吸烟）上的分布。首先，让我们使用 `load_dataset` 方法将 Tips 数据集加载到 Pandas `DataFrame` 中：

```
In [0]: tips = sns.load_dataset('tips')
Out[0]:
      total_bill   tip     sex smoker   day     time  size
0           16.99  1.01  Female     No   Sun   Dinner     2
1           10.34  1.66    Male     No   Sun   Dinner     3
2           21.01  3.50    Male     No   Sun   Dinner     3
3           23.68  3.31    Male     No   Sun   Dinner     2
    ...
```

要创建一个 `FacetGrid`，我们指定 `tips` `DataFrame` 和一个感兴趣的列，例如顾客的吸烟状态。此列将用于创建我们的绘图组；在这种情况下，是 `'smoker=Yes'` 和 `'smoker=No'`。然后我们使用网格的 map 方法创建多个小费金额与总账单的散点图。

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip")
```

map 接受一个绘图类，在本例中是 scatter，以及此散点图所需的两个（小费）维度。

这将生成图 8-14 中显示的两个散点图，每个吸烟状态一个，显示小费和总账单之间的相关性。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_261_0.png)

### 图 8-14. 使用散点图的 Seaborn FacetGrid

我们可以通过指定散点图中使用的标记来包含 `tips` 数据的另一个维度。让我们为女性设置红色菱形，为男性设置蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

为 `sex` 维度添加标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设置为红色和蓝色。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_263_0.png)

### 图 8-15. 使用菱形和方形标记按性别绘制的散点图

我们可以使用行和列来按维度创建数据子集。结合两者，借助 `regplot`，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time",
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

添加一个时间行，按午餐和晚餐区分小费。

**图 8-16** 显示了四个 `regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。绘图标题显示了所使用的数据子集，每一行具有相同的时间和吸烟状态。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_265_0.png)

### 图 8-16. 可视化五个维度

我们可以使用在示例 8-12 中看到的 `lmplot` 来实现相同的效果，它封装了 `FacetGrid` 和 `regplot` 的功能以方便使用。以下代码生成图 8-16。

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",
            markers=["D", "s"],
            col="smoker", row="time", data=tips, palette=pal,
            height=4, aspect=1
            );
```

请注意使用 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `kws` 字典。

`lmplot` 提供了一种生成 `FacetGrid` `regplot` 的便捷方式，但 `FacetGrid` 的 `map` 允许你使用 Seaborn 和 Matplotlib 图表的全部功能在维度子集上创建绘图。这是一种非常强大的技术，也是深入研究数据的好方法。

### Pairgrids

Pairgrids 是另一种相当酷的 Seaborn 绘图类型，提供了一种快速评估多维数据的方法。与 `FacetGrid` 不同，你不会将数据集分成子集，然后通过指定维度进行比较。使用 Pairgrids，数据集的维度在方形网格中进行两两比较。默认情况下，所有维度都会进行比较，但你可以通过在声明 Pairgrid 时向 `vars` 参数提供列表来指定哪些维度被绘制。¹⁵

让我们使用经典的 Iris 数据集来演示这种两两比较的实用性，该数据集显示了包含三种鸢尾花物种成员的集合的一些重要统计数据。首先，我们加载示例数据集：

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
    sepal_length  sepal_width  petal_length  petal_width  species
```

## 总结

本章介绍了 Matplotlib，这是 Python 的绘图利器。它是一个庞大且成熟的库，拥有丰富的文档和活跃的社区。如果你有特定的定制需求，很可能已经有人提供了示例。我建议你启动一个 [Jupyter Notebook](https://jupyter.org/)，并用数据集进行实践。

我们看到了 Seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优的美学设计。它还允许访问 Matplotlib 的图形和坐标轴内部结构，以便在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 Pandas 来探索我们刚刚抓取和清洗的诺贝尔奖数据集。我们将使用本章演示的一些图表类型，并了解一些新的实用图表。

1.  如果启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 OS X 且 `%matplotlib qt` 不起作用，请尝试 `%matplotlib osx`）。
2.  IPython 拥有大量此类函数，为标准 Python 解释器提供了许多有用的额外功能。请在 [IPython 网站](https://ipython.org/) 上查看它们。
3.  这受到了 [Matlab](https://www.mathworks.com/products/matlab.html) 的启发。
4.  更多详情请参阅[文档](https://matplotlib.org/stable/contents.html)。
5.  详情请参阅 [Matplotlib 网站](https://matplotlib.org/)。
6.  除了提供多种格式外，它还理解 [LaTeX](https://www.latex-project.org/) 数学模式，这意味着你可以在标题、图例等中使用数学符号。这是 Matplotlib 受到学术界青睐的原因之一，因为它能够生成期刊质量的图像。
7.  更多详情请访问 [Matplotlib 网站](https://matplotlib.org/)。
8.  方便的 `tight_layout` 选项假定网格布局的子图。
9.  堆叠条形图是否是理解数据分组的好方法值得商榷。请参阅 [Solomon Messing 的博客](https://solomonmessing.wordpress.com/)，其中有关于“良好”用法的精彩讨论和一个示例。
10. 设置标记大小，而不是宽度或半径，实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。
11. 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们是任何封装库都能轻松实现的优化。
12. D3 和 Bokeh 都向经典可视化著作致敬，即 Leland Wilkinson 的 *The Grammar of Graphics* (Springer)。
13. Seaborn 有许多方便的数据集，你可以在 [GitHub](https://github.com/mwaskom/seaborn-data) 上找到它们。
14. `regplot` 等同于 [示例 8-12](https://example.com) 中使用的 `lmplot`。后者为了方便结合了 `regplot` 和 `FacetGrid`。
15. 还有 `x_vars` 和 `y_vars` 参数，允许你指定非方形网格。
16. 对于好奇的人，[bl.ocks.org 网站](https://bl.ocks.org) 上有一个构建散点图矩阵的 D3 示例。

## 第 9 章. 使用 Pandas 探索数据

> **致早期发布读者的说明**
>
> 通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此你可以在这些书籍正式发布之前很久就利用这些技术。
>
> 这将是最终书籍的第 11 章。
>
> 如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 sevans@oreilly.com。

在上一章中，我们清洗了第 4 章从维基百科抓取的诺贝尔奖数据集。现在是时候开始探索我们崭新的数据集，寻找有趣的模式、可以讲述的故事，以及其他可能构成有趣可视化基础的内容了。

首先，让我们试着清空思绪，仔细审视手头的数据，以获得对建议可视化的整体概念。示例 9-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

### 示例 9-1. 我们清洗后的诺贝尔奖数据集

```python
[{
 'category': u'Physiology or Medicine',
 'date_of_birth': u'8 October 1927',
 'date_of_death': u'24 March 2002',
 'gender': 'male',
 'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'name': u'César Milstein',
 'country': u'Argentina',
 'place_of_birth': u'Bahía Blanca , Argentina',
 'place_of_death': u'Cambridge , England',
 'year': 1984,
 'born_in': NaN
},
...
}]
```

示例 9-1 中的数据暗示了许多我们可能想要研究的*故事*，其中包括：

-   获奖者中的性别差异
-   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）
-   关于个别获奖者的细节，例如他们获奖时的平均年龄或预期寿命
-   使用 `born_in` 和 `country` 字段，从出生地到归化国的地理旅程

这些研究方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了玛丽·居里，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量最多，而不是绝对数量？”，以及“奖项的国家分布是否存在历史趋势，即从旧的（科学）世界（欧洲大国）到新的（美国和崛起的亚洲国家）的守卫更替？”在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

### 开始探索

为了开始我们的探索，让我们从命令行启动一个 Jupyter notebook：

```bash
$ jupyter notebook
```

我们将使用*魔法* `matplotlib` 命令来启用内联绘图：

```python
%matplotlib inline
```

然后导入标准的数据探索模块集：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形大小、字体等*之前*更改样式：

```python
matplotlib.style.use('seaborn')  # 1

plt.rcParams['figure.figsize'] = (8, 4)  # 2
plt.rcParams['font.size'] = '12'
```

1.  我们将使用 seaborn 主题来设置图表样式，可以说比 Matplotlib 的默认样式更具吸引力。
2.  将默认绘图大小设置为八英寸乘四英寸。

在第 7 章末尾，我们将清洗后的数据集保存为 `json` 文件。让我们将清洗后的数据加载到 Pandas `DataFrame` 中，准备开始探索。

```python
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：

```python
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
 3   date_of_death     559 non-null    datetime64[ns, UTC]
```

### 使用 Pandas 进行绘图

Pandas 的 `Series` 和 `DataFrame` 都内置了绘图功能，它封装了最常见的 Matplotlib 图表，我们在上一章已经探索过其中一些。这使得你在与 `DataFrame` 交互时，可以轻松获得快速的可视化反馈。如果你想可视化一些更复杂的内容，Pandas 容器也能与原生的 Matplotlib 配合得很好。你还可以使用标准的 Matplotlib 自定义方法来调整 Pandas 生成的图表。

让我们来看一个 Pandas 内置绘图的示例，从一个关于诺贝尔奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配并不平等。让我们通过对 *gender* 类别使用柱状图来快速感受这种差异。**示例 9-2** 生成了 **图 9-1**，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

#### 示例 9-2. 使用 Pandas 的内置绘图查看性别差异

```python
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_277_0.png)

#### 图 9-1. 按性别划分的奖项数量

在示例 9-2 中，由性别分组的 `size` 方法生成的 `Series` 有自己的内置 `plot` 方法，它将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female    47
male     811
dtype: int64
```

除了默认的折线图，Pandas 的 `plot` 方法还接受一个 `kind` 参数，用于选择其他可能的图表类型。其中更常用的有：

- `bar` 或 `barh`（*h* 代表水平）用于柱状图
- `hist` 用于直方图
- `box` 用于箱线图
- `scatter` 用于散点图

你可以在[文档](https://pandas.pydata.org/docs/)中找到 Pandas 内置图表的完整列表，以及一些以 `DataFrame` 和 `Series` 作为参数的 Pandas 绘图函数。

让我们扩展对性别差异的研究，并开始扩展我们的绘图知识。

### 性别差异

让我们按奖项类别分解图 9-1 中显示的性别数字。Pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键来访问。

```python
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']]
```

Out:

| | name | year |
|---|------|------|
| 269 | Maria Goeppert-Mayer | 1963 |
| 612 | Marie Skłodowska-Curie | 1903 |

使用 `category` 和 `gender` 键获取一个组。

使用 `size` 方法获取这些组的大小，返回一个带有 `MultiIndex` 的 `Series`，该索引按类别和性别标记值：

```python
by_cat_gen.size()
```

Out:

| category | gender | |
|----------|--------|---|
| Chemistry | female | 4 |
| | male | 167 |
| Economics | female | 1 |
| | male | 74 |
| ... | | |
| Physiology or Medicine | female | 11 |
| | male | 191 |
| dtype: int64 | | |

我们可以直接绘制这个多索引的 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平柱状图。此代码生成图 9-2：

```python
by_cat_gen.size().plot(kind='barh')
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_280_0.png)

#### 图 9-2. 绘制多键分组

[图 9-2](#) 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进我们的图表，使这些差异更清晰。

### 展开分组

[图 9-2](#) 不是最容易阅读的图表，即使我们改进了柱子的排序。方便的是，Pandas `Series` 有一个很酷的 `unstack` 方法，它接受多个索引——在这种情况下是性别和类别——并分别将它们用作列和索引，以创建一个新的 `DataFrame`。绘制这个 `DataFrame` 会得到一个更实用的图表，因为它按性别比较了获奖情况。以下代码生成 [图 9-3](#)：

```python
by_cat_gen.size().unstack().plot(kind='barh')
```

![](img/14fb36e8b05dc3de26ba3a137ab24b30_282_0.png)

category

gender

female

male

Physiology or Medicine

Physics

Peace

Literature

Economics

Chemistry

#### 图 9-3. 展开后的分组大小 Series

让我们通过按女性获奖者数量（从低到高）对柱组进行排序，并添加一个总获奖者柱组进行比较，来改进图 9-3。示例 9-3 生成了图 9-4 中的图表。

#### 示例 9-3. 对性别分组进行排序和求和

```python
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1)  
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True)
```

1. 对男性和女性总数求和。axis 参数为 '0' 表示按索引求和，为 1 表示按列求和。
2. 使用 female 字段对行进行排序，从低到高。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_284_0.png)

#### 图 9-4. 按女性获奖者数量排序的柱状图

忽略经济学——诺贝尔奖类别中一个近期且有争议的新增项——[图 9-4](#) 显示，男性和女性获奖者数量差异最大的是物理学，只有两位女性获奖者。让我们提醒自己她们是谁：

```python
df[(df.category == 'Physics') & (df.gender == 'female')][['name', 'country','year']]
```

Out:

| | name | country | year |
|---|----------------------|---------------|------|
| 269 | Maria Goeppert-Mayer | United States | 1963 |
| 612 | Marie Skłodowska-Curie | Poland | 1903 |

虽然大多数人都听说过玛丽·居里，她实际上是四位获得两次诺贝尔奖的杰出获奖者之一，但很少有人听说过玛丽亚·格佩特-梅耶。[^1] 考虑到鼓励女性进入科学领域的努力，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点玛丽亚·格佩特-梅耶。

### 历史趋势

看看近年来女性获奖比例是否有任何增加会很有趣。一种可视化方法是按时间分组的柱状图。让我们快速绘制一个图表，使用 `unstack`，就像 [图 9-3](#) 中那样，但使用年份和性别列。

```python
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

[图 9-5](#) 生成的难以阅读的图表仅具有功能性。可以观察到女性奖项分配的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 Pandas 卓越的灵活性来修复它们。

![](img/14fb36e8b05dc3de26ba3a137ab24b30_286_0.png)

#### 图 9-5. 按年份和性别划分的奖项

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为柱状图的每个柱子或柱组添加标签，在我们百年奖项的情况下，这会造成标签混乱。我们需要的是能够根据需要减少轴标签数量的能力。在 Matplotlib 中有多种方法可以做到这一点；我将演示我发现最可靠的一种。这是你会想要重用的那种东西，所以把它放在一个专用函数中是有意义的。示例 9-4 展示了一个减少 x 轴刻度数量的函数。

#### 示例 9-4. 减少 x 轴标签数量

```python
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ 稀疏化 x 轴刻度并调整旋转角度 """
    ticks = ax.xaxis.get_ticklocs()
    ticklabels = [l.get_text() for l in ax.xaxis.get_ticklabels()]
    ax.xaxis.set_ticks(ticks[::tick_gap])
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap], rotation=rotation)
```

1. 获取现有的 x 轴刻度位置和标签，目前每个柱子一个。
2. 以 `tick_gap`（默认 10）的间隔设置新的刻度位置和标签。
3. 旋转标签以提高可读性，默认为向上对角线。

除了需要减少刻度数量外，图 9-5 中的 x 轴还有一个不连续的范围，缺少了二战期间的 1939–1945 年，当时没有颁发诺贝尔奖。我们希望看到这样的空白，所以

当前展开的分组大小使用自动年份索引：

```
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
Out:
gender  female  male
year
1901     NaN    6.0
1902     NaN    7.0
```

### 按性别划分的诺贝尔奖得主

为了观察奖项分布是否存在任何差距，我们只需用一个包含完整年份范围的索引来重新索引这个`Series`：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index)
```

这里我们创建了一个名为`year`的完整范围索引，涵盖了所有诺贝尔奖年份。

我们用新的连续索引替换了原来的不连续索引。

**图9-5**的另一个问题是条形图数量过多。虽然我们确实将男性和女性的条形图并排显示了，但看起来很杂乱，并且有混叠伪影。最好为男性和女性分别绘制独立的图表，但采用堆叠方式以便于轻松比较。我们可以使用在**“坐标轴与子图”**中看到的子图方法来实现这一点，使用Pandas数据，但用我们的Matplotlib知识来定制绘图。**示例9-5**展示了如何操作，并生成了**图9-6**中的图表。

#### 示例9-5. 按年份堆叠的性别奖项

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
```

1.  在一个两行一列的网格上创建两个坐标轴。
2.  我们将共享x轴和y轴，这将使两个图表之间的比较更有意义。
3.  我们为坐标轴的条形图（`bar`）方法提供了连续的年份索引和未堆叠的性别列。

*图9-6. 按年份和性别划分的奖项，显示在两个堆叠的坐标轴上*

因此，我们对性别分布调查得出的结论是存在巨大差异，但如图9-6所示，近年来略有改善。此外，由于经济学是一个特例，科学领域的差异最大。考虑到女性获奖者数量相当少，这里没有更多可看的内容了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现值得可视化。

### 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这很容易用一行Pandas代码完成，这里为了便于阅读而拆分：

```python
df.groupby('country').size().order(ascending=False)\
        .plot(kind='bar', figsize=(12,4))
```

这产生了图9-7，显示美国占据了奖项的最大份额。

奖项的绝对数量必然会偏向人口众多的国家。让我们看看一个更公平的比较，可视化人均奖项。

*图9-7. 按国家划分的绝对获奖数量*

### 人均获奖者

获奖者的绝对数量必然会偏向较大的国家，这就引出了一个问题：如果我们考虑人口规模，数字会如何变化？为了检验人均获奖情况，我们需要将绝对获奖数量除以人口规模。在[“获取诺贝尔数据可视化的国家数据”](#)中，我们从网上下载了一些国家数据并将其存储到MongoDB中。现在让我们检索它，并用它来生成相对于人口规模的奖项图表。

首先，让我们获取国家分组的大小，以国家名称作为索引标签：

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
gini                          38.1
name                        Japan
alpha3Code                    JPN
area                      377930.0
latlng              [36.0, 138.0]
capital                     Tokyo
population              127080000
Name: Japan, dtype: object
```

我们的国家数据集已经以其`name`列作为索引。如果我们向其添加`ngsz`国家分组大小`Series`（该`Series`也具有国家名称索引），两者将基于共享索引进行组合，从而为我们的国家数据添加一个新的`nobel_wins`列。然后，我们可以通过将其除以人口规模来使用这个新列创建`nobel_wins_per_capita`：

```python
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

我们现在只需要按新的`nobel_wins_per_capita`列对`df_countries` `DataFrame`进行排序，并绘制人均诺贝尔奖获奖情况，从而生成图9-8。

```python
df_countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_wins_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

*图9-8. 人均国家奖项数量*

这显示加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://en.wikipedia.org/wiki/Derek_Walcott)的故乡，其17.5万的小人口使其拥有很高的人均诺贝尔奖数量。

让我们通过筛选获奖超过两次的国家来看看较大国家的情况：

```python
df_countries[df_countries.nobel_wins > 2]\
         .sort_values(by='nobel_wins_per_capita',
ascending=False)\
         .nobel_wins_per_capita.plot(kind='bar')
```

[图9-9](#figure-9-9)中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其体量。

*图9-9. 人均国家奖项数量，筛选出获奖三次或以上的国家*

将国家奖项计数的衡量标准从绝对数量改为人均数量会产生很大差异。现在让我们稍微细化一下搜索，重点关注奖项类别，寻找其中有趣的发现。

### 按类别划分的奖项

让我们深入研究一下绝对奖项数据，看看按类别的获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，将结果`Series`进行堆叠，然后绘制结果`DataFrame`的列。首先，我们获取带有国家分组大小的类别：

```python
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
nat_cat_sz
Out:
category    Chemistry  Economics  Literature  Peace  \...
country
Argentina           1        NaN         NaN      2
Australia         NaN          1           1    NaN
Austria             3          1           1      2
Azerbaijan        NaN        NaN         NaN    NaN
Bangladesh        NaN        NaN         NaN      1
```

然后我们使用`nat_cat_sz` `DataFrame`为六个诺贝尔奖类别生成子图：

```python
COL_NUM = 2
ROW_NUM = 3

fig, axes = plt.subplots(ROW_NUM, COL_NUM, figsize=(12,12))

for i, (label, col) in enumerate(nat_cat_sz.iteritems()):  # 1
    ax = axes[int(i/COL_NUM), i%COL_NUM]
    col = col.order(ascending=False)[:10]  # 2
    col.plot(kind='barh', ax=ax)
    ax.set_title(label)

plt.tight_layout()  # 3
```

1.  `iteritems`返回一个迭代器，用于`DataFrame`的列，形式为（列标签，列）元组。
2.  `order`通过首先创建副本来对列的`Series`进行排序。它等同于`sort(inplace=False)`。
3.  `tight_layout`应能防止子图之间的标签重叠。如果在使用`tight_layout`时遇到任何问题，请参阅“标题与坐标轴标签”的结尾部分。

这产生了[图9-10](#)中的图表。

[图9-10](#)中几个有趣的发现是美国在经济学奖项上的压倒性主导地位，反映了二战后的经济共识，以及法国在文学奖项上的领先地位。

### 化学

### 经济学

### 文学

### 和平

### 物理学

### 生理学或医学

*图 9-10. 按国家和类别划分的奖项*

### 奖项分布的历史趋势

既然我们已经了解了各国的奖项总体统计数据，那么奖项分布是否存在一些有趣的历史趋势呢？让我们通过一些折线图来探索一下。

首先，让我们将默认字体大小增加到 20 点，以使图表标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新未堆叠 `DataFrame`。与之前一样，我们添加一个 `new_index` 以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的历史累计总和。我们可以进一步探索各个类别的趋势，但现在我们先看看所有类别的总和。Pandas 有一个方便的 `cumsum` 方法正是用于此目的。让我们选取美国列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成 **图 9-11** 中的图表。

**图 9-11. 美国获奖者随时间变化的累计总和**

折线图中的空白处是字段为 `NaN` 的地方，即美国没有获奖的年份。`cumsum` 算法在此处返回 `NaN`。让我们用零填充这些空白以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成图 9-12 中所示的更清晰的图表。

**图 9-12. 美国获奖者随时间变化的累计总和**

让我们将美国的获奖率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist()  # 1
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1)  # 2
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

1. 获取国家列名列表并移除美国。
2. 使用我们的非美国国家名称列表创建一个 `Not_US` 列，即 `not_US` 列表中所有国家的奖项总和。

此代码生成图 9-13 中所示的图表。

| country | United States | Not US |
| :--- | :--- | :--- |
| 1900 | | |
| 1920 | | |
| 1940 | | |
| 1960 | | |
| 1980 | | |
| 2000 | | |
| year | 0 | 100 | 200 | 300 | 400 | 500 |

**图 9-13. 美国与世界其他地区的奖项对比**

“Not_US”的奖项在奖项年份中显示出稳步增长，而美国则在二战结束前后显示出快速增长。让我们进一步调查，看看地区差异。我们将重点关注北美、欧洲和亚洲的两三个最大赢家：

```
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

regions = [ ①
    {'label':'N. America',
      'countries':['United States', 'Canada']},
    {'label':'Europe',
      'countries':['United Kingdom', 'Germany', 'France']},
    {'label':'Asia',
      'countries':['Japan', 'Russia', 'India']}
]

for region in regions: ②
    by_year_nat_sz[region['label']] =\
        by_year_nat_sz[region['countries']].sum(axis=1)

by_year_nat_sz[[r['label'] for r in regions]].cumsum()\
  .plot() ③
```

1. 我们通过选择三个大洲中最大的两三个赢家创建的洲际国家列表。
2. 为 `regions` 列表中的每个 `dict` 创建一个带有地区标签的新列，对其 `countries` 成员求和。
3. 绘制所有新地区列的累计总和。

这给我们带来了图 9-14 中的图表。亚洲的获奖率多年来略有增加，但值得注意的主要一点是北美在 1940 年代中期左右奖项大幅增加，并在 1980 年代中期左右在总奖项上超过了衰落的欧洲。

| country | N. America | Europe | Asia |
| :--- | :--- | :--- | :--- |
| year | | | |

**图 9-14. 按地区划分的历史奖项趋势**

让我们通过总结 16 个最大赢家（不包括异常值美国）的获奖率来提高之前国家图表的分辨率：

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

1. 将我们的国家组从最高到最低获奖数排序。
2. 获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴以进行标准化比较。
3. 从第二行 (1) 开始枚举排序后的索引，排除美国 (0)。
4. 选择 `nat` 国家名称列，并在网格坐标轴 `ax` 上绘制其奖项的累计总和。

这将生成图 9-15，显示了一些国家（如日本、澳大利亚和以色列）在历史上呈上升趋势，而其他国家则趋于平缓。

**图 9-15. 美国之后 16 个最大国家赢家的获奖率**

总结国家获奖率随时间变化的另一种好方法是使用热力图，并将总数除以十年。Seaborn 库提供了一个很好的热力图。让我们导入它并使用其 `set` 方法通过缩放来增加其标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分成块也称为 *分箱*，因为它创建了数据的 *箱*。Pandas 有一个方便的 `cut` 方法正是用于这项工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将 `DataFrame` 的 `groupby` 方法与 `cut` 的结果一起使用，它将按索引值的范围进行分组。以下代码生成图 9-16。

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

1. 获取我们从 1901 年开始的十年分箱范围（1901, 1911, 1921...）。
2. 使用 `bins` 范围和 `precision` 设置为 0（以给出整数年份）将我们的诺贝尔奖年份切割成十年。
3. 在绘制热力图之前，我们筛选出拥有超过两个诺贝尔奖的国家。
4. 我们使用连续的 *rocket_r* 热力图来突出差异。查看所有 Pandas 调色板 [此处](https://pandas.pydata.org)。

图 9-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，这在 1980 年代左右逐渐消失。

既然我们已经调查了诺贝尔奖国家，让我们把注意力转向个人获奖者。利用手头的数据，我们能发现关于他们的任何有趣之处吗？

*图 9-16. 各国按十年划分的诺贝尔奖*

### 获奖者的年龄和预期寿命

我们拥有所有获奖者的出生日期，以及其中 559 人的死亡日期。结合他们获奖的年份，我们拥有相当多的个人数据可供挖掘。让我们研究获奖者的年龄分布，并尝试了解获奖者的寿命。

#### 获奖时的年龄

在 [第 7 章](#) 中，我们通过从获奖年份中减去获奖者的年龄，为我们的诺贝尔奖数据集添加了一个 `'award_age'` 列。一个快速简便的方法是使用 Pandas 的直方图来评估此分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求将年龄数据分成 20 个箱。这将生成 [图 9-17](#)，显示 60 岁出头是获奖的黄金时期，如果你在 100 岁之前还没有获奖，那可能就不会发生了。注意 20 岁左右的异常值，这是最近获得和平奖的 17 岁获奖者 [马拉拉·优素福扎伊](#)。

### 图 9-17. 获奖时的年龄分布

我们可以使用 Seaborn 的 `displot` 来更好地了解分布情况，在直方图上添加核密度估计（KDE）。以下单行代码生成了图 9-18，显示我们的最佳年龄点在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

### 图 9-18. 叠加了 KDE 的获奖年龄分布

**箱线图**是可视化连续数据的好方法，它显示了四分位数，第一和第三四分位数标记了箱体的边缘，第二四分位数（或中位数）标记了箱体中的线。通常，如**图 9-19** 所示，水平端线（称为须线端点）表示数据的最大值和最小值。让我们使用 Seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这生成了**图 9-19**，显示按性别划分的分布相似，女性的平均年龄略低。请注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

### 图 9-19. 按性别划分的获奖者年龄

Seaborn 的小提琴图（violinplot）将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成了图 9-20。

```
sns.violinplot(data=df, x='gender', y='award_age')
```

*图 9-20. 按性别划分的获奖年龄分布小提琴图*

### 获奖者的预期寿命

现在让我们看看诺贝尔奖获得者的寿命，通过从他们各自的出生日期中减去可用的死亡日期。我们将这些数据存储在一个新的 `'age_at_death'` 列中：

```python
df['age_at_death'] = (df.date_of_death - df.date_of_birth)
    .dt.days/365
```

- `datetime64` 数据可以以合理的方式进行加减，生成一个 Pandas `timedelta` 列。我们可以使用其 `dt` 方法获取以天为单位的间隔，然后除以 365 得到以浮点数表示的死亡年龄。

我们复制 `'age_at_death'` 列，移除所有空的 NaN 行。然后可以用它来制作**图 9-21** 所示的直方图和 KDE。

```python
age_at_death = df[df.age_at_death.notnull()].age_at_death

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

- 移除所有 NaN 以清理数据并减少绘图错误（例如，`distplot` 在遇到 NaN 时会失败）。

### 图 9-21. 诺贝尔奖获得者的预期寿命

图 9-21 显示诺贝尔奖获得者是一群寿命非常长的人，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而他们在普通人群中的平均预期寿命远低于女性，这一点就更加令人印象深刻。造成这种长寿的一个因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到 50 多岁和 60 多岁才会获得表彰，这排除了那些在有机会获得认可之前就去世的亚群体，从而推高了寿命数据。

图 9-21 显示了一些获奖者中的百岁老人。让我们找出他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                        name              category  year
101              Ronald Coase             Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine  1986
```

现在让我们叠加几个 KDE 来显示男性和女性获奖者死亡率的差异：

```
df_temp = df_temp[df.age_at_death.notnull()]
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

创建一个仅包含有效 'age_at_death' 字段的 DataFrame。

这生成了图 9-22，在考虑到女性获奖者数量少且分布更平缓的情况下，显示男性和女性的平均值接近。女性诺贝尔奖获得者似乎比普通人群中的女性寿命相对更短。

### 图 9-22. 按性别划分的诺贝尔奖获得者预期寿命

小提琴图提供了另一个视角，如图 9-23 所示。

```
sns.violinplot(data=df, x='gender', y='age_at_death',
               aspect=2, height=4)
```

*图 9-23. 按性别划分的获奖者预期寿命*

### 预期寿命随时间增长

让我们进行一点历史人口统计分析，看看诺贝尔奖获得者的出生日期与他们的预期寿命之间是否存在相关性。我们将使用 Seaborn 的 `lmplot` 之一来提供散点图和带有置信区间的线性拟合（参见“Seaborn”）。

```python
df_temp = df[df.age_at_death.notnull()]
data = pd.DataFrame(
    {'age_at_death':df_temp.age_at_death,
     'date_of_birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date_of_birth', y='age_at_death',
  height=6, aspect=1.5)
```

1.  创建一个临时 `DataFrame`，移除所有没有 `'age_at_death'` 字段的行。
2.  创建一个新的 `DataFrame`，仅包含来自精炼后的 `df_temp` 的两个相关列。我们只从 `date_of_birth` 中抓取年份，使用其 `dt` 访问器。

这生成了图 9-24，显示在奖项存续期间，预期寿命增加了大约十年。

死亡年龄

出生日期

*图 9-24. 出生日期与死亡年龄的相关性*

### 诺贝尔奖获得者的迁移

在[第 7 章](#)清理我们的诺贝尔奖数据集时，我们发现了记录获奖者出生地和获奖时所在国家的重复条目。我们保留了这些条目，这给了我们 104 位获奖时所在国家与出生国不同的获奖者。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来显示所有 `born_in`/`country` 对。以下代码生成了[图 9-25](#) 中的热力图：

```python
by_bornin_nat = df[df.born_in.notnull()].groupby(
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in'
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

1.  选择所有具有 `'born_in'` 字段的行，并按此字段和国家列进行分组。
2.  我们重命名行索引和列名，使其更具描述性。
3.  Seaborn 的 `heatmap` 试图为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin` 和 `vmax`）才能看到所有单元格。

[图 9-25](#) 显示了一些有趣的模式，讲述了一个关于迫害和庇护的故事。首先，美国是迁移诺贝尔奖获得者的主要接收国，其次是英国。请注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。

检查这些群体中的个人表明，大多数人是由于二战前夕反犹法西斯政权的兴起和对犹太少数群体日益加剧的迫害而流离失所的。

### 诺贝尔奖获得者的迁移

### 图 9-25. 诺贝尔奖获得者的迁移

举个例子，所有四位从德国迁移到英国的诺贝尔奖获得者都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：

```
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]
```

Out:

| | name | date_of_birth | category |
| --- | --- | --- | --- |
| 119 | Ernst Boris Chain | 1906-06-19 | Physiology or Medicine |
| 484 | Hans Adolf Krebs | 1900-08-25 | Physiology or Medicine |
| 486 | Max Born | 1882-12-11 | Physics |
| 503 | Bernard Katz | 1911-03-26 | Physiology or Medicine |

恩斯特·鲍里斯·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学中最重要的发现之一，它调节着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元中突触连接的基本特性。

在获奖的移民中有许多这样杰出的名字。一个有趣的发现是，一些获奖者是著名的“儿童运输”（Kindertransport）行动的一部分，这是一项有组织的救援行动，发生在二战爆发前九个月，将 10,000 名来自德国、奥地利、捷克斯洛伐克和波兰的犹太儿童运送到英国。这些儿童中有四位后来获得了诺贝尔奖。

## 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和年份（获奖年份）等关键字段，寻找有趣的故事和趋势，以便我们能够讲述或通过可视化呈现。我们使用了大量的 Matplotlib（通过 Pandas）和 Seaborn 图表，从基本的条形图到更复杂的统计摘要，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具将使我们能够让你快速掌握数据集的特性，这是围绕它们构建可视化的前提。我们在数据中发现了足够多的故事线索，足以支撑一个网络可视化项目。在下一章中，我们将构思并设计这样一个诺贝尔奖得主可视化项目，精选本章中获得的精华。

1.  据我所知，无论是私下询问还是在演讲听众中，没有人知道那位*另一位*女性诺贝尔物理学奖得主的名字。
2.  详情请参阅[维基百科](https://en.wikipedia.org)。本质上，数据经过平滑处理，并推导出概率密度函数。
3.  在从天数推导年份时，我们忽略了闰年以及其他微妙、复杂的因素。

## 关于作者

**凯兰·戴尔**是一名职业程序员、前研究科学家、业余黑客、独立研究员、偶尔的创业者、越野跑者和不断进步的爵士钢琴家。在担任研究科学家的15年左右时间里，他编写了大量代码，学习了许多库，并最终选定了一些喜爱的工具。如今，他发现Python、JavaScript和一点C++足以解决大多数问题。他专注于快速原型开发和可行性研究，具有算法思维，但也乐于构建有趣的东西。