
![](img/cover.jpg)

![img](img/cover.jpg)

# Python 数据科学

精通数据分析、机器学习与人工智能的最快途径。面向初学者的分步指南（2021 版）

Ross Erickson

## 目录

引言 4

你为何想学习 Python？ 5

第 1 章 7

入门 7

第 2 章 19

数据类型与变量 19

小结 56

第 3 章 57

初识列表 57

`print(houses)` 58

第 4 章 83

深入操作列表 83

John 85

Kelvin 85

Michael 85

David 85

深入理解循环 85

第 5 章 131

结语 131

Python 常见问题 131

![Image](img/image1.jpeg)

## 引言

在编程这样一项艰巨的任务上取得成功，尤其是学习当今最受欢迎的编程语言之一，其背后的逻辑并非易事。当我决定需要学习一项技能，而编程对我来说是次优选择时，我犯了很多错误。每当有人告诉我他们学习的其他编程语言有更好之处时，我就从一个坑跳到另一个坑。我尝试多任务处理，试图在学习 Python 的同时编写其他编程语言，你可能会觉得我尝试这些是为了获得动力，但事实是，我那时一无所成。我从未沉下心来尝试理解编程的基础——也就是 Python。

看到自己浪费了那么多时间却一无所获，我深受触动，决定写下这本书，不仅是为了让你理解 Python，更是为了让你明白，学习 Python 唯一的困难在于你自己。如果你想有所成就，就必须全身心投入。本书是为任何想学习 Python 编程语言的人准备的入门课程，这意味着我们将要强调的步骤将是简单易行、切实可行的，只要你付出一点努力，这不仅将是最终学会 Python 编程语言的最佳途径，也将是通往更好职业道路的垫脚石。

## 你为何想学习 Python？

俗话说，不理解任务的需求，滥用就不可避免。因此，你必须理解自己投身其中的原因；否则，你可能会捕获最大的鱼却不知如何处理。最后，抛弃你所有的恐惧——对失败的恐惧、对理解不足的恐惧以及对未知的恐惧。

从我最喜欢的电影之一《三傻大闹宝莱坞》中，我对恐惧的概念有了理解。电影主角之一“拉朱·拉斯托吉”在一次工作面试中被问到为何他总是班级垫底，以及为何他认为自己配得上这份工作，尽管他成绩一直不佳，他的回答深深触动了我。

*他说：“恐惧就是答案，先生。我是家里的顶梁柱，全家人都指望我带他们摆脱贫困，这副重担由我一人承担。我曾试图自杀，摔断了两根骨头，才明白恐惧对我毫无益处，现在我明白了，我成了一个更好的人。”*

恐惧对你毫无益处，所以放下它，就像《星球大战》中的绝地大师所说，“原力与你同在”。最后，一步一步来。复杂中的复杂，只有在你不采取简单步骤时才会变得复杂。让我们开始吧，因为这将是你遇到的最简单、最有效的 Python 课程之一。

# 第 1 章 入门

在本章中，我们将直接进入正题，运行我们的第一个 Python 程序 `getting_started.py`。在继续之前，你需要做的第一件事是检查你计算机上的 Python 版本，如果不是最新版本，请尝试安装最新版本。你可以访问 [`www.python.org`](https://www.python.org/) 获取最新版本。接下来，你需要安装一个与 Python 程序配合使用的文本编辑器。你选择的文本编辑器，将决定代码编写的易理解性。

在进入编码过程之前，我们还需要理解一些基础知识，其中之一就是环境设置。我们已经提醒你，需要安装最新版本的 Python 才能开始编程，但对于那些从未在计算机上安装过 Python 的人，本节将涵盖各种系统的设置，以便我们能覆盖你使用的系统类型，而不是仅使用一种操作系统——这可能会导致许多冲突，并最终让你在开始时就感到沮丧。

## Windows 系统

Windows 操作系统不自带 Python，因此你需要自行安装它以及一个文本编辑器，我们选择的是 Sublime Text。

### 安装过程

让我们从初始安装开始，首先你需要访问 [`python.org/`](https://python.org/) 并找到下载部分，在那里你可以获取用于安装的 `.exe` 文件。下载完成后，运行安装程序，切记勾选 `Add Python to PATH` 选项，这样你就可以轻松正确地配置系统。与下面高亮显示的图示不同，如果你没有勾选将 Python 添加到 PATH 的框，你可能需要卸载并重新安装，以防止后续出现任何问题。

### 文本编辑器安装

正如我们之前所说，你需要一个文本编辑器，我们选择的是 Sublime Text。你需要做的就是访问 [`sublimetext.com/`](https://sublimetext.com/)，点击下载链接并下载 Windows 版本。下载后，你需要运行安装程序并接受所有默认设置。

![Image](img/image2.jpeg)

### 图 1. Windows 上的 Python 安装。

## Mac OS X 系统

对于大多数 Mac OS X 系统，你通常会发现 Python 已经安装，但根据你的电脑型号、年份以及购买时间，很可能版本已过时，你需要像在 Windows 上一样重新安装一个新版本。截至 2020 年 2 月 24 日，Python 的最新版本是 3.8.2，我们强烈建议你下载此版本。安装完成后，接下来要做的就是安装 Mac OS 版本的 Sublime Text，并确保配置正确，正如我们之前强调的那样。

### 安装文本编辑器

要安装的文本编辑器是 Sublime Text，你可以访问 [`sublimetext.com/`](https://sublimetext.com/) 获取该编辑器并下载安装程序。接下来，安装程序下载后，你需要将 Sublime Text 图标拖到你的 `Applications 文件夹`。

## Linux 系统



Linux 系统被许多人誉为编程之王，因此如果你拥有 Linux 系统，Python 应用程序通常已经预装其中。你只需进行一些简单的调整，即可立即开始编程。要检查 Linux 系统中`python`的版本，请在电脑上运行终端应用程序，然后输入`python3`。如果你拥有最新版本，那很好；如果不是，则需要安装新版本。

### 安装文本编辑器

在你的 Linux 电脑上，可以从 Ubuntu 软件中心安装 Sublime Text 编辑器。你可以通过菜单中的 Ubuntu 软件图标进行搜索和安装，然后在需要运行 Python 程序时启动它。

## 运行 Hello world 程序

正如我们之前强调的，本章的目标是直接进行 hello world 程序的安装，但我们不得不先介绍 Python 软件安装的复杂细节，因为这同样重要。没有它，我们在开始运行程序时可能会遇到挑战。

接下来，随着最新 Python 和 Sublime Text 软件的安装完成，你已经准备好在文本编辑器中运行 Python 程序——这正是我们将运行`getting_started`程序的地方。

### 运行`getting_started.py`程序

在开始之前，你需要创建一个名为`python_job`的文件夹，用于保存所有项目。

与使用空格和大写字母相比，我们更推荐使用下划线和小写字母，因为这是 Python 中普遍采用的命名习惯。

启动你的 Sublime Text 编辑器，将一个名为`getting_started.py`的空 Python 文件保存到我们之前创建的`python_job`文件夹中。`.py`扩展名之所以重要，是因为它向计算机表明我们正在运行 Python 程序。按照说明保存文件后，在文本编辑器中输入以下内容：

```
print('Getting started!')
```

一旦你的命令完美运行，你可以通过选择`tools`然后`build`来运行它。终端屏幕将显示在文本窗口底部，输出如下：

```
Getting Python Started! [Finished in 0.1s]
```

如果此输出未显示，则程序必定存在问题，你需要确保一切正常。你必须确保输入了引号，并且`print`不应大写。

## 故障排除

如果无法运行程序，你应该尝试以下一些补救措施，它们可以帮助解决问题并使程序完全运行：

*   如果程序出现重大错误，你会看到一个`traceback`显示，它试图帮助你检测问题。这个回溯信息能够帮助你准确定位问题所在。

*   有时，对初学者来说，编程就像踏入一个全新的未知世界。当你感到不知所措时，最好的办法是稍作休息再尝试，因为你可能没有注意到导致程序无法运行的细微错误。

*   如果一切看起来都很混乱，你尝试做的每件事似乎都失败了，那么下一步就是重新开始。这并不意味着你需要重新经历安装过程；我们只是建议你花时间从头开始仔细重写程序，因为我们还没有涉及到繁琐和技术性的部分。

*   如果你仍然不明白，可以让别人运行一下，并让他们按照这里强调的步骤操作。

*   如果一切都失败了，联系一个懂 Python 的人，从他们那里获取关于你哪里出错的线索。

如果你在某个地方卡住了，这并不是放弃的理由，因为你所知道的每个程序员都曾在某个时刻遇到过困难，但他们仍然坚持前进，以确保最终正确完成。因此，困难不是你失去最初尝试代码时积极动力的借口。一旦你完全掌握了`getting_started.py`代码，并且程序最终运行起来，事情就会变得有趣，而不再有之前的挫败感。

### 从终端运行 Python 程序

为了获得更多经验，有时你可能不想直接从文本编辑器编写和运行程序，而是从终端运行。一旦安装了 Python，并且知道如何访问程序文件所在的目录，就可以完成此操作。为此，你需要确保将`getting_started.py`文件保存在文档中标记为`python_work`的文件夹中。

#### 对于 Windows

对于 Windows，你只需打开一个新的终端窗口，输入运行`getting_started.py`的命令：

1.  `C:\>cd Documents\python_work`
2.  `C:\Documents\python_work>dir`
    ```
    getting_started.py
    ```
3.  `C:\Documents\python_work>python getting_started.py`
    ```
    Getting Python Started!
    ```

在点 1 处，命令旨在进入位于文档文件夹中的`python_work`文件夹。在点 2 处，即下一个操作步骤，是`dir`命令，它帮助我们确认`getting_started.py`在文件夹中。完成后，使用`python getting_started.py`命令运行文件。从编辑器运行可能看起来简单一些，但随着你深入学习，你可能希望直接从终端运行此程序。

#### 对于 Mac 和 Linux

对于 Mac 和 Linux，运行 Python 程序是相同的，因为`cd`命令用于在终端会话期间浏览文件系统时*更改目录*。另一个名为`ls`的命令用于显示或列出当前目录中存在的所有非隐藏文件。要开始，你只需打开一个新的终端窗口并输入此命令来运行`getting_started.py`：

1.  `~$ cd Documents/python_work/`
2.  `~/Documents/python_work$ ls`
    ```
    getting_started.py
    ```
3.  `~/Documents/python_work$ python getting_started.py`
    ```
    Getting Python Started!
    ```

在点 1 处，你使用`cd`命令进入文档文件夹中的`python_work`文件夹。接下来要做的是使用`ls`命令确保`getting_started`在点 2 处的文件夹中。最后一步是使用命令`python getting_started.py`运行文件，如我们在点 3 处所做的那样。这是一个简单的任务，因为你只需使用 Python 命令行自己运行程序。

现在，这并不像你预期的那么糟糕，对吧？我猜当你承担起学习编程的责任时，你觉得自己正前往 NASA，这会让你大脑爆炸。好了，就是这样，我们已经从获取正确的程序、安装它们，到运行你的第一个程序。

如果我没猜错，一旦你正确运行了这个程序，你将充满喜悦和快乐；如果第一次没有成功，那么你会继续尝试。在我们进入下一章之前，我必须说，你需要在这里保持一致性。无论你学到了什么，你都需要持续练习，使其成为你的一部分。下一章见，Python 程序员。

![Image](img/image3.jpeg)

# 第 2 章

## 数据类型与变量

在这里，我们将探讨在 Python 编程中可以使用的不同数据类型。你还将理解变量以及它们如何帮助你在 Python 程序中表示数据。

### 运行`getting_started.py`背后的原理




深入了解幕后，为了更好地理解 Python，我们希望了解在运行 `getting_started.py` 程序时发生了什么。你需要知道的是，即使像这样简单的程序，Python 程序也会在后台完成大量工作：

### `getting_started.py` `print('Getting Python started!')`

当这段代码被编写并运行时，你应该会得到以下输出：

### Getting Python Started!

当文件 `getting_started.py` 被运行时，其中以 `.py` 结尾的部分帮助我们理解这是一个 Python 程序文件。该文件通过你的文本编辑器，由 Python 解释器运行，程序的含义在此被解释和执行。让我们这样看：对于运行的 print 程序，一旦出现 print 后跟括号，解释器就会自动将括号内的所有内容打印到屏幕上。

解释器的另一个特点是能够识别代码程序以及要显示的项目和那些不属于程序的项目；然后，它们会以完全不同的颜色显示。现在让我们看看 Python 程序的变量。

### 简单变量

由于我们最初运行了程序 `getting_started.py`，让我们来看看变量。要理解这一点，我们只需在文件开头添加一行新代码，以便进行修改：

### `Getting_started.py` `message = "Getting Python started!"`

`print(message)`

一旦你正确运行这条消息，你会注意到会看到相同的输出：

### Getting Python started!

通过添加 `message` 变量，我们做了一些不同的事情，但最终我们得到了相同的结果。你需要理解的是，每个变量都直接关联一个值，这个值就是我们刚刚运行的程序中显示的值。

如果我们想扩展前面强调的内容，对于更复杂的程序，我们会得到类似这样的内容：

```
getting_started.py
message = "Getting Python started!"
print(message)

message = "Getting started with python for beginners!"
print(message)
```

当你最终运行程序 `getting_started.py` 时，与之前相比会多出一行输出：

### Getting python started!

Getting started with python for beginners

这些变量的值可以在任何时候更改，因为 Python 始终监控每个变量的当前值。

### 使用命名和变量

使用变量的同时也带来了许多规则和条例。如果你不遵守这些规则，在运行程序时会遇到许多问题和错误。因此，在使用变量时，以下是你需要遵循的一些规则：

变量名中唯一可以使用的字符是字母、下划线和数字。使用这些字符时，你可以以下划线或字母开头，但绝不能以数字开头。一个简单的例子是 `_hi` 或 `hi_1`，但你绝不能这样使用 `1_hi`。

使用变量时不允许的另一件事是空格。相反，如果你想分隔变量名，下划线是更好的选择。例如，`getting_started` 可以正常工作，不会有任何错误消息，但如果你使用空格而不是下划线来书写，就会出现错误消息。

避免使用函数名和 Python 关键字作为变量名。这些是 Python 为编程目的保留的单词，例如 `message` 这个词。以下是 Python 关键字和内置函数的列表，供编程出错时参考：

### Python 关键字

| Del | And | With |
| --- | --- | --- |
| Pass | Elif | Class |
| While | Global | Continue |
| Or | False | Finally |
| None | Assert | Is |
| Break | Yield | Return |
| Sync | For | Except |
| Lambda | In | Try |
| Raise | Not | True |
| Await | As | Else |
| Def | Form | Import |
| Nonlocal | | |

### Python 内置函数

| abs() | next() | int() |
| --- | --- | --- |
| delattr() | slice() | open() |
| hash() | ascii() | str() |
| memoryview() | divmod() | breakpoint() |
| set() | id() | object() |
| exec() | all() | sorted() |
| isinstance() | dict() | bin() |
| ord() | help() | enumerate() |
| sum() | min() | input() |
| bytearray() | setattr() | oct() |
| filter() | any() | staticmethod() |
| issubclass() | dir() | bool() |
| pow() | hex() | eval() |
| super() | bytes() | float() |
| iter() | print() | tuple() |
| callable() | format() | len() |
| property() | type() | chr() |
| frozenset() | list() | range() |
| vars() | classmethod() | getattr() |
| locals() | repr() | zip() |
| compile() | globals() | map() |
| reversed() | import() | complex() |
| hasattr() | max() | round() |

![Image](img/image4.jpeg)

变量名需要直观且简短。为了强调这一点，一个好的例子是 `getting_started`，它比 `g_s` 之类的好。你所要做的就是让它足够简单，以便 Python 能理解你的意思，但又不能太短以至于变成缩写。

在编写程序时，一定要仔细检查，因为一些常见的错误是人们混淆了小写字母 `l` 和数字 `1`，以及大写字母 `O` 有时被误认为是数字 `0`。这些错误涵盖了编程中遇到的许多问题。

这些规则可能看起来很难，但通过一些练习，你可以非常擅长创建变量名，尤其是当你的程序变得更有趣和复杂时。一旦你开始编写这些程序，你也会理解其他程序员的代码，这意味着快速进步。

请注意，作为初学者，最好的做法是在创建变量名时坚持使用小写字母。大写字母不会导致任何错误，但最好将它们保持为小写，因为它们有一些我们稍后会介绍的特殊含义。

### 使用变量时防止名称错误

编程的世界充满了错误和修正。对于那些擅长编程的人来说，当这些错误出现时，他们知道如何纠正它们，而无需从头开始。让我们介绍一个我们认为你在开始编程 Python 和使用名称变量时最可能犯的错误：

### `message = "Getting Started with Python for Beginners!"`

`print(mesage)`

如果你注意到，箭头指向的单词拼写错误，这将在运行时导致错误消息弹出。当此错误发生时，Python 解释器通过提供回溯信息帮助你查找问题所在。当我们谈论回溯时，我们指的是解释器认为问题开始的记录。看看我们在这里创建的问题，这是一个回溯示例，以及 Python 如何帮助你定位拼写错误的单词：

### Traceback (most recent call last):

1.  **File "getting_started.py, line 2, in `<module>`**
2.  **`print(mesage)`**
3.  **`NameError: name 'mesage' is not defined.`**

输出 A 提醒我们文件 `getting_started.py` 的第 2 行存在错误。Python 解释器现在继续显示行 B 以帮助我们找到错误，以及 C 中显示的错误类型。在这种情况下，发现了一个 `NameError`，并显示要打印的 `message` 变量未定义。你提供的这个变量名无法被 Python 识别。术语 `NameError` 简单地意味着我们在输入变量名时犯了拼写错误，或者我们甚至在使用它之前没有设置变量名。

在我们这里强调的例子中，我们在第二行遗漏了 `s` 这个字母，从而拼错了变量名 `message`。Python





解释器不会纠正拼写错误，但它会确保变量名的拼写正确。再举一个例子，如果你在代码的其他地方将单词 `message` 拼错了，让我们看看会发生什么：

### mesage = "Getting Started with Python for Beginners!"

`print(mesage)`

如果是这种情况，程序不会有任何问题，并且会成功运行。

### Getting Started with Python for Beginners!

编程语言的严格性并不涵盖拼写，如果你能在正确的地方拼错而没有任何区别，那么你就没有什么可担心的——不过，我仍然觉得你应该确保你的拼写始终正确。

#### 变量是标签

通常，变量被标记为可以存储值的盒子。这种印象在开始时可能有助于你理解 Python，但这不能被描述为描述这些变量在 Python 中如何表征的精确或最佳方式。思考变量的最佳和最合适的方式是将其视为可以分配给值的标签。这意味着变量是特定值的参考点。

这对你作为一个初学者来说不会构成太大的问题，但你可能现在就学习比以后学习更好，因为在某个时候，一些变量会以意想不到的方式表现，当你知道并理解变量的真实概念以及它们如何工作时，你将能够发现代码中的任何错误并几乎立即纠正它们。

请始终注意，为了更好地理解编程语言，你必须将它们融入你的编程实践中。

## 字符串

我们在 Python 上编写的大多数程序都会收集和解释某种数据，然后按照理解的方式使用它。我们将考虑的数据类型之一是字符串。字符串的概念和功能相当简单，但它们有无数的应用。在 Python 中，引号内的值被称为字符串，其中单引号或双引号都可以正常工作。以下是一个典型的例子：

### "This can be highlighted as a string"

'This also covers for the true meaning of strings'

引号使用的简单性允许在需要撇号的句子中使用：

### 'When I saw Sean, I said to him "the Python programming language is not as hard as we thought!"'

"The man 'Kingsley' is one of the best people to work with."

The only WWE move I love is the people's elbow"

让我们看看其他使用字符串的方法。

### 通过使用方法更改字符串中的大小写

为了更进一步，你可以用字符串完成的最简单的任务之一是更改字符串中单词的大小写。让我们看看下面的代码来确定发生了什么：

#### **label.py** `label = "jackie chan"` `print(label.title())`

此文件应保存为 `label.py`，然后运行它。输出将如下所示：

### Jackie Chan

此示例显示变量 `label` 是一个小写字符串 "jackie chan"。方法 `title()` 出现在 `print()` 调用中的变量之后。在 Python 中，*方法* 是可以对特定数据执行的操作。`label.title()` 中标签后的 (.) 告诉 Python 让 `title()` 方法对变量 `label` 执行操作。你可以注意到每个方法都有一个括号，因为方法需要额外的信息才能运行——括号是提供额外信息的地方。至于 `title()` 函数，不需要额外信息，这就是为什么括号是空的。

方法 `title()` 将每个单词更改为标题大小写（每个单词的首字母大写）。这很重要，因为它将名称突出显示为信息。如果不使用此方法，并且我们有一个单词被多次提及，而其中一个特定于其他信息，则会出现编程冲突。当使用 `title()` 方法将单词更改为标题大小写时，它表示一个名称，因为名称大多以标题大小写为特征。

还有其他方法用于突出显示大小写的使用，例如，可以将字符串更改为全大写或全小写。

让我们试试：`label = "jackie chan"` `print(label.upper())` `print(label.lower())`

程序运行后将显示以下内容：

### JACKIE CHAN

jackie chan

`lower()` 方法主要用于存储数据。大多数时候，用户的大小写可能不可信，因此你可能需要在保存之前将它们转换为小写。然后，当你需要显示信息时，你可以使用最适合每个字符串的大小写。

### 在字符串中使用变量

有些事情可能不同，在这种情况下，你可能想在字符串中使用一个变量。例如，你可能希望两个变量分别表示名字和姓氏，同时你仍然希望它们作为一个人的全名显示为一个整体：

#### **full_initials.py** `first_initial = "jackie"` `last_name = "chan"`

1.  `full_initials = f"{first_initial} {last_initial}"`

`print(full_initial)`

为了在字符串中使用变量值，字母 `f` 应该直接放在开头引号之前，正如我们在 A 点所说。在这里，你必须在字符串中使用的变量名周围使用花括号。当字符串显示时，Python 会将变量替换为其值。

这种字符串被称为 *f-string*。这里使用的 `f` 代表格式。这是因为 Python 通过将花括号中插入的变量名替换为其实际值来格式化字符串，结果输出为：

#### jackie chan

f-string 可以以多种方式使用，例如使用与变量关联的信息组成完整消息，正如我们接下来将要强调的：

#### first_initial = "jackie" last_name = "chan"

`full_initials = f"{first_initial} {last_initial}"`

A. `print(f"Hi, {full_initial.title()}!")`

在 A 点，完整首字母用于向用户打招呼的句子中，`title()` 方法将名称外观更改为标题大小写。结果是一个简单且组织良好的问候语：

#### Hi, Jackie Chan!

使用 f-string 的另一种方法是编写一条消息，然后将其分配给一个变量：

#### first_initial = "jackie" last_name = "chan"

`full_initials = f"{first_initial} {last_initial}"`

1.  `message = f'Hi, {full_initial.title()}!")`

1.  `print(message)`

此代码突出显示消息 Hi, Jackie Chan! 与之前类似，但通过将消息作为变量 A，最终的 `print()` 调用在 B 处变得更加简单。

你必须注意，f-string 是为 Python 3.6 及更高版本设计的，这就是为什么我们在开头强调采用最新版本的重要性，以防止在运行本书中的程序时出现任何冲突。

#### 使用换行符向字符串添加空白

当我们谈论编程时，术语空白指的是无法打印的字符，如制表符和空格。空白专门用于让读者理解程序，以便他们更容易阅读。

要向下一个文本添加制表符，你应该使用字符组合 `\t`，正如我们将在下面的 A 点所示。

#### **>>>print**("Program") `Program`

A. `>>>print("\tprogram")` `Program`

要向字符添加换行符，你可以使用 `\n`，正如我们将在下面突出显示的：

### `>>>print("Languages:\nProgram\D\nJavaScript")` 因此，这会带来：

Languages:

Program D

JavaScript

因此，这些制表符和换行符对于 Python 编程非常有用，因此当你开始生成许多新程序行时，你会知道它的重要性。

#### 消除空白错误





即使包含了额外的空格，你的程序也可能出现问题。作为程序员，有时可能很难区分‘program’和‘program ’，因为它们在肉眼看来是一样的。然而，程序本身并不这么认为，因为它会检测到额外的空格，并将其视为你发起的更改。

空格的概念很重要，我们将通过两个 Python 字符串来确定其差异。额外空格的存在会使简单的情况变得复杂，但值得高兴的是，Python 可以帮助你检测这些空格并将其从输入数据中移除。

Python 会检查两侧的空格，要确保你的程序右侧没有空格，请使用`rstrip()`方法。

```python
>>> best_friend = ' josh '
>>> best_friend
' josh '
>>> best_friend.rstrip()
'josh'
>>> best_friend
' josh '
```

在点 A 处的值，其字符串末尾有一个额外的空格。你会注意到终端值 B 末尾的空格。当你在点 C 处对变量`best_friend`使用`rstrip()`方法时，额外的空格被消除了。这只是一个临时修复，因为如果再次请求`best_friend`的值，你会注意到字符串看起来和你输入时一样，仍然带有额外的空格 D。

要使此更改成为永久性的，必须将去除空格后的值与变量名关联起来，例如：

```python
>>> best_friend = ' josh '
>>> best_friend = best_friend.rstrip()
>>> best_friend
'josh'
```

要完全消除字符串中的空格，必须先从字符串右侧移除空格，然后将新值与新变量关联，如点 A 所示。在编程中，更改变量的值是常见的做法，这就是变量值可以根据用户输入进行更新的方式。这也可以通过使用`lstrip()`方法从字符串左侧移除空格，或者使用`strip()`从两侧同时移除，让我们看看：

```python
>>> best_friend = ' josh '
>>> best_friend.rstrip()
' josh'
>>> best_friend.lstrip()
'josh '
>>> best_friend.strip()
'josh'
```

在上面突出显示的示例中，我们看到一个两侧都有空格的值 A。在点 B，我们移除了右侧的空格；在点 C，我们移除了左侧的空格。最后，在点 D，我们同时移除了两侧的空格。一旦你能够操作这些值，你就会擅长进行大多数此类修正，从而变得更加熟练。

更实际地说，剥离函数用于在将用户输入存储到所选程序之前清理输入。

#### 使用字符串防止语法错误

语法错误是程序员常见的错误。当 Python 无法将你程序中的某部分读取为有效的 Python 代码时，就会发生此错误。关于引号，以下是如何正确使用单引号和双引号，就像我们即将使用的示例程序一样。你可以在运行前将此程序保存为`syntax.py`：

```python
## syntax.py
message = "programming is one of the people's best."
print(message)
```

你会看到双引号内的撇号，这就是为什么 Python 解释器可以轻松读取它：

```
Programming is one of the people's best.
```

另一方面，使用单引号意味着 Python 无法轻松识别字符串的结尾：

```python
message = 'programming is one of the people's best.'
print(message)
```

这是你会看到的输出：

```
File "syntax.py", line 1
    message = 'programming is one of the people's best.'
                                       ^
SyntaxError: invalid syntax
```

你会注意到错误发生在点 A，即第二个单引号所在的位置。语法错误的原因是你的 Python 解释器认为 Python 代码的某部分无效。还有其他可能发生错误的地方，我们将在后续讨论。当你编写正确的 Python 代码时，你会注意到其他语法错误。你可能面临的一个问题是，有时很难找到并纠正它们，但通过一些练习，你可以完成任务。

### 常量

常量就像一个在整个程序使用过程中只有一个值的变量。Python 中没有内置的常量类型，但 Python 程序员使用大写字母来表示一个变量应被视为常量，这意味着它不应被更改。

```python
MAX_CONNECTIONS = 5000
```

在编码时将变量用作常量时，应始终尝试使用大写字母作为变量名。

### 数字

编程中经常使用的另一件事是数字。它用于表示视觉数据和存储 Web 应用程序（如游戏）中的信息。Python 以不同的方式看待数字，这完全取决于它们的使用方式。我们要看的第一件事是 Python 如何管理整数，因为这是最简单的起点。

#### 整数

你可以在 Python 中对整数进行除法（`/`）、减法（`-`）、加法（`+`）甚至乘法（`*`）。

```python
>>> 4 * 2
8
>>> 4 / 2
2.0
>>> 4 + 2
6
>>> 4 - 2
2
```

查看终端会话，Python 会得到相关运算的结果。对于指数，Python 使用两个乘法符号来表示指数：

```python
>>> 4 ** 2
16
>>> 4 ** 3
64
>>> 4 ** 4
256
```

查看数学计算的顺序，Python 遵循运算顺序，你可以使用括号来修改顺序，这意味着 Python 可以计算你的表达式：

```python
>>> 4 + 4*2
12
>>> (4 + 4) * 2
16
```

在这些示例中，空格对 Python 如何计算表达式没有影响。它只是在检查代码时识别优先级更高的运算。

#### 浮点数

术语“浮点数”主要用于描述小数，因为它们可以出现在数字的任何位置。作为程序员，你必须学会管理与浮点数相关的因素，以获得所需的结果。如果管理不当，你可能无法得到所需的结果。对于大多数情况，你可以使用小数，而无需过多考虑它们的行为，因为这是 Python 擅长读取的内容。

```python
>>> 0.5 + 0.5
1.0
>>> 0.6 + 0.6
1.2
>>> 2 * 0.5
1.0
>>> 3 * 0.5
1.5
```

有时你的答案中会出现一些任意的小数位数。

```python
>>> 1.5 + 1.6
3.100000000000000005
>>> 5 * 0.1
0.500000000000000005
```

这是 Python 语言的一个问题，因为它试图给出答案的表示，有时过于精确反而不好。为了让你继续前进，你可以忽略额外的小数，因为这是复杂编程方程的主题。简单来说，你先学习基础知识，然后进入专业阶段。

#### 浮点数和整数

当两个数字相除时，即使它们是整数并组合成整数，你也会得到一个浮点数。

让我们看看：

```python
>>> 8/4
2.0
```

如果你在任何运算中将整数与浮点数混合，结果仍然是浮点数。

```python
>>> 3 + 0.5
3.5
>>> 3.2 * 2
6.4
>>> 3.5 ** 2
12.25
```

一旦你使用了浮点数，Python 的结果就会是浮点数，即使最终结果是整数也是如此。

### 多重赋值

值的赋值可以覆盖多个变量，使用单行完成。这可以帮助你使程序更短且易于阅读。这可以用于一组数字，我们将从这里看一个例子。这就是我们如何将变量`a`、`b`、`c`初始化为 1：

```python
>>> a, b, c = 1, 1, 1
```





变量的名称或值需要用逗号分隔。这种方法也可以用于赋值，Python 会将每个值分别赋给对应位置的变量。只要值的数量与变量的数量相匹配，Python 就能正确地进行匹配。

### 数字下划线

在使用非常长的数字时，可以使用下划线对数字进行分组，这样可以使长数字更易于阅读。

### `>>> my_salary = 35_000_000`

当打印这个数字时，即使使用了下划线，也只会识别数字本身：

### `>>> print(my_salary) 35000000`

使用下划线是为了方便阅读，这就是为什么即使分组不均匀，Python 也会忽略它，并且在 Python 中仍然能正确输出。再次强调，我们需要让你明白，始终使用最新版本的 Python 是必要的，因为此功能在 Python 3.6 及以上版本中可用。

### 注释

在编程语言中，另一个有用的方面是注释的作用。到目前为止，我们已经介绍了 Python 代码的方方面面。我们还需要考虑的一点是，当你的程序变得更长、更复杂时，你需要注释来帮助你理清试图解决的问题。通过使用注释，你可以在代码中用英语写下你的代码，以便于理解。

`Simplicity.py`
```
## this is what I want.
print("I know this is it!")
```

第一行会被忽略，而第二行会被执行，结果如下：

### `I know this is it!`

你应该写哪些类型的注释？

使用注释的主要原因是为了简化你正在做的事情。你知道注释在哪里，也知道需要做什么才能让它工作，就像一盏指引你走向完美的明灯。这些代码的问题在于，当你离开一段时间后，其中一些东西可能不会像你写它们时那样清晰明了。

这些注释为程序增加了一定程度的简洁性，因为它们向你解释了你所涵盖的每一个细节，让你有机会在你开始编写程序时从你离开的地方继续。如果你知道你的程序不仅会被你自己检查，你需要写好清晰的注释，这将帮助下一个人理解程序的方向。

在决定是否写注释时，问问自己最好的方法是什么，这个方法就是你在程序中必须遵循的。随着我们的深入，我们将探讨注释的正确使用以及它们如何帮助你更好地编程。

### 保持简单

如果你问有经验的 Python 开发者，他们会建议你做的一件事就是保持简单。作为一个程序员，你可能会经历很多阶段，但仍然发现管理程序很困难。完美不是你现在应该考虑的事情，因为你现在应该全神贯注于理解步骤。

随着我们的深入，我们将进入更复杂的程序，正如我们所说，尽量避免使事情复杂化。代码中的简洁性将为你赢得应有的尊重，无论你展示给的程序员经验多么丰富。

## 总结

在本章中，我们涵盖了很多内容，从变量到语法错误。我们还涵盖了许多简单的因素，这些因素共同构成了 Python 的基础。你必须明白的一点是，这只是开始。你必须保持冷静，因为通过持续的练习，你最终会变得擅长。拥抱不必要的复杂性只会让你压力倍增，而不会带来任何好处。如果你学习了关于 Python 的一切，你会在每次练习和每一天中变得更好。我们将进入本书的第三章，这是你作为 Python 程序员学习曲线的另一个部分。你现在所拥抱的，将在明天为你带来益处。花时间去练习，因为其中蕴含着你进入 Python 程序下一阶段的进步，以及你成为该领域佼佼者的道路。

## 第三章 列表初探

本章将讨论列表以及与使用列表相关的元素。列表是 Python 程序的一部分，它允许你在特定位置存储信息，而你想用列表做什么取决于程序的复杂性和长度。使用列表意味着你正在使用 Python 中最常用的功能之一，通过它，你将能够整合许多重要的编程概念。

*首先，具体来说，什么是列表？*

列表是一组按特定顺序排列的项目。你的列表可以包含字母表中的字母、0-9 的数字，或者你办公室里人的名字。列表没有限制，这意味着你可以把任何你想放的东西放入列表中，而且重要的是，你输入到这个列表中的东西不需要以任何方式相互关联。由于你的列表包含不同的元素，最好将列表的名称命名为名称、数字和字母。

在 Python 编程中，方括号用于表示列表。列表中的每个元素都用逗号分隔。让我们看一个包含不同类型房屋的列表示例：

## `houses.py`
```
houses = ['bungalow', 'sky scrapper']
print(houses)
```

一旦你要求 Python 帮你打印一个列表，Python 就会这样做，但它也会在方括号中添加列表的表示：

## `['bungalow', 'sky scrapper']`

由于这不是你期望的确切输出，让我们看看如何获取我们放入程序中的列表中的每个单项。

## 获取列表中的每个元素

列表是一个有序集合，这意味着列表中的每个元素都可以通过告诉 Python 每个项目的位置来访问。要获取列表的每个元素，请编写列表名称，后跟项目索引，全部放在方括号中。让我们看看我们的列表，并取出房屋列表中的第一所房子：

## `houses = ['bungalow', 'sky scrapper']`
```
print(houses[0])
```

如果你注意到，这个语法在 A 点被突出显示。一旦我们请求列表中的单个项目，Python 就会给我们所请求元素的响应，不带方括号：

## `bungalow`

从这一点来看，我相信你会对结果感到满意，它格式正确，正是你所期望的。正如我们在第二章中强调的，你也可以对任何元素使用字符串方法。如果你希望平房元素格式正确，可以使用 `title()` 方法：

## `houses = ['bungalow', 'sky scrapper']`
```
print(houses[0].title())
```

这样做会得到与之前相同的结果，唯一的区别是 'bungalow' 会被大写。

## 索引位置信息——从 0 开始，而不是 1

与我们通常看待事物的方式相比，Python 将列表中的第一个位置视为位置 0，而不是像数学假设中的位置 1。这在许多其他编程语言中也是如此，这是因为在底层应用了列表过程。如果你得到的结果不是你期望的结果，请确定你的错误是否来自你的编号——将第一个位置视为 1 而不是 0。

从这一点你可以理解，列表中的下一个项目将是 2，依此类推。使用这种计数系统，你只需要获得相关项目的正确位置，一旦你做到了，确保你从中减去一个数字，以确保你走在正确的轨道上。




## `houses = ['bungalow', 'sky scrapper'] print(houses[0])`

`print(houses[1])`

通过这种方式，你可以从列表中获得你正在寻找的特定结果：

## 平房 摩天大楼

由此你了解到，Python 有一种特殊的排列方式来获取列表中的元素。这就是通过请求索引为 -1 的项，它会返回列表中的最后一项。

## `houses = ['bungalow', 'sky scrapper'] print (houses[-1])`

这段代码输出了我们之前标记为“摩天大楼”的值。这是一个有用的方法，因为有时你需要使用最后一项，而当这种情况发生时，你只需要做上面示例中突出显示的操作即可。如果你想要最后一项之前的那一项，那么 [-2] 索引就是最佳选择。

## 使用列表中的单个值

你可以像使用任何其他变量一样，从列表中提取并使用单个值。如果你要使用 f-strings 基于列表中的信息创建信息。让我们看看如何利用列表中的房屋来形成有意义的消息。

## `houses = ['bungalow', 'sky scrapper']`

1.  `f" My best house would be a {houses[0].title()}."`

`print(message)`

在 A 点，我们使用值 `houses[0]` 组成了一个句子，然后将其赋值给变量 `message`。输出是一个关于在房屋列表中会被喜爱的房屋类型的句子：

## 我最理想的房屋会是一座摩天大楼。

更改元素 – 添加或删除

大多数创建的列表都是自由且易于使用的，这意味着你可以创建一个列表，然后稍后删除或添加元素。例如，你可以创建一个程序，其目的是找到一种从名单上移除某些名字的方法。你可以拥有初始的名字集，然后将它们存储在一个列表中。随着进程的推进，你可以修改包含这些名字的列表，对其进行添加或删除。列表中的名字数量可以根据你的需要随时更改。

## 调整列表中的元素

就像我们访问列表中的元素一样，我们也可以修改列表中的元素。要正确修改一个元素，一旦你想更改它，你只需要添加你希望与该元素关联的新值即可。

例如，如果你有一个自然元素列表，第一个是钻石，而在某个时候，你想将钻石更改为其他东西，比如黄金，那么就需要进行修改。

我们如何修改列表并更改第一项？

## `Nature.py`      A. `nature = ['diamond', 'gold', 'silver', 'bronze'] print(nature)`

1.  `nature[0] = 'iron'` Print(nature)

在 A 点，列表的原始值被设置为以“diamond”作为第一个元素。在 B 点，初始值被更改为“iron”。与初始列表相比，值已更改，第一个元素被修改，而列表中其他方面的元素保持不变。让我们仔细看看新旧输出，看看有什么不同：

## `['diamond', 'gold', 'silver', 'bronze']`

`['diamond', 'gold', 'silver', 'bronze', 'iron']`

使用 `append()` 方法使得构建和编辑列表变得更加容易。列表可以从只有一个项目开始，随着时间的推移，当你想要添加新项目时，它会通过 `append()` 编程调用来更改。如果我们想使用空列表并向列表中添加新项目，如“diamond”、“gold”、“silver”、“bronze”、“iron”：

## `nature = []` `nature.append('diamond') nature.append('gold') nature.append('silver') nature.append('bronze') nature.append('iron') print(nature)`

最终，我们将得到与之前列表相同的结果：

## `['diamond', 'gold', 'silver', 'bronze', 'iron']`

这非常有趣，因为当你为自己和他人创建程序时，列表所需的所有数据集可能并不都可用，因此这是确保你的列表可以在需要添加新信息或数据时随时更新的最佳方式。

## 使用 insert 向列表添加元素

你可以通过使用 `insert()` 技术向你之前的元素列表中添加新元素。这可以通过指定新项目的索引以及新项目的值来完成。

## `nature = ['diamond', 'gold', 'silver', 'bronze']`

1.  `nature.insert(0, 'iron')`

`print(nature)`

在上面的示例中，在 A 点，我们添加了“iron”的代码，基本上是为了让它位于列表的开头。使用这个 `insert()` 方法使得指定的元素位于开头，这就是为什么我们将其初始化为第 0 项。此时，这就是这里发生的结果：

## `['iron', 'diamond', 'gold', 'silver', 'bronze']`

从列表中移除一些元素

到目前为止的大部分旅程中，我们一直在讨论添加元素，现在我们将讨论从列表中移除元素。添加元素的重要性与从项目列表中移除元素同样重要。我们将介绍从列表中移除元素的不同方法，这样我们不仅可以理解我们想做什么，还可以了解哪种方法适用于不同情况。

1.  `del` 语句方法

我们要讨论的第一种方法是 `del` 语句方法，这意味着要使用此方法，你必须知道要从列表中移除的元素的位置，正如我们在本章中所教授的那样。

你必须知道位置才能使用此方法。

## `nature = ['diamond', 'gold', 'silver', 'bronze'] print(nature)`

1.  `del nature[1]`

`print(nature)`

在 A 点，使用 `del` 方法从自然列表中移除了第二个项目，即“gold”：

## `['diamond', 'gold', 'silver', 'bronze']`

`['diamond', 'silver', 'bronze']`

你可以使用 `del` 语句方法从列表中移除任何元素，只要你知道位置。对于你知道并理解的每个位置，以及你需要在 `del` 前面输入的数字，你都能得到正确的结果。因此，`del` 语句方法在已知元素位置的情况下是有效的。

1.  `pop()` 方法

与第一种方法相比，这种方法有一个特点。大多数时候，即使你想从列表中移除项目，你之后仍然想使用该值。例如，如果你想获取你刚刚从列表中移除的某些名字的位置，以便你可以制作某种移除图标，那么 `pop()` 方法最适合你。它只是从列表中移除项目，但即使在移除后，你仍然可以访问该项目。让我们举一个例子，我们从自然列表中弹出一个自然元素。

1.  `['diamond', 'gold', 'silver', 'bronze']`

`print(nature)`

1.  `popped_nature = nature.pop()`

1.  `print(nature)`

1.  `print(popped_motorcycle)`

我们从 A 点开始定义和列出 nature，然后在 B 点，我们从列表中弹出一个特定的值，然后将列表存储在变量 `popped_nature` 中。完成此操作后，我们在 C 点打印以帮助我们查看该值是否已从列表中移除。在最后的 D 点，我们打印以证明我们仍然可以访问从列表中移除的值。由此我们会注意到，bronze 元素在列表末尾被弹出，然后被赋值给新变量 `popped_nature`：

## `['diamond', 'gold', 'silver', 'bronze']`

`['diamond', 'gold', 'silver']` Bronze



但利用这种方法的本质是什么呢？想象一下，如果自然元素列表是按顺序存储的，就像我们搜索时找到它们的顺序那样，既然如此，就可以使用`pop()`方法来打印一份关于我们最后挖掘出的元素的报告。

```python
nature = ['diamond', 'gold', 'silver', 'bronze']
last_element = nature.pop()

print(f"The last element to be dug up from the ground was {last_element.title()}.")
```

输出会是一个关于最后挖掘出的元素的简单句子：

```
The last element to be dug up from the ground was Bronze.
```

## 从列表的任意位置弹出元素

`pop()`方法不仅适用于最后一个位置，也适用于其他位置。你只需包含要从列表中移除的元素的索引，就可以完成操作。

```python
nature = ['diamond', 'gold', 'silver', 'bronze']

## A
second_element = nature.pop(1)

## B
print(f"The second element to be dug up from the ground was {second_element.title()}.")
```

我们首先在 A 点弹出列表中的第二个元素，然后在 B 点打印一条关于自然元素的消息，这给我们提供了一个简单有效的句子，描述了第二个从地下挖掘出的元素。让我们看看：

```
The second element to be dug up from the ground was Gold.
```

## 通过值移除元素

大多数时候，你不知道要从列表中移除的元素的位置，但如果你知道该元素的值，就可以使用`remove()`方法。

这非常有效，我们将在后续内容中更好地理解这一点。

```python
nature = ['diamond', 'gold', 'silver', 'bronze', 'iron']
print(nature)

## A
nature.remove('silver')

print(nature)
```

A 点的代码突出显示并让 Python 知道银的位置，然后将其从程序的自然元素列表中移除。

```
['diamond', 'gold', 'silver', 'bronze', 'iron']
['diamond', 'gold', 'bronze', 'iron']
```

你同样可以使用`remove()`方法，通过你想要从列表中移除的值来操作。让我们移除'bronze'，然后打印你移除这个元素的原因，主要是为了理解目的。让我们看看：

```python
## A
nature = ['diamond', 'gold', 'silver', 'bronze', 'iron']
print(nature)

## B
not_used_in_my_country = 'bronze'

## C
nature.remove(not_used_in_my_country)

print(nature)

## D
print(f"\nA {not_used_in_my_country.title()} bracelet is not allowed in my country.")
```

最初的赋值在 A 点是一个定义点，我们在 B 点将值'silver'赋给变量`not_used_in_my_country`。这个变量就像一个信号，告诉 Python 在 C 点从列表中移除该值。在 D 点，'silver'的值已从现有列表中移除，但仍然可以通过变量`not_used_in_my_country`访问，允许 print 命令打印一条语句，说明从自然列表中移除的原因。

```
['diamond', 'gold', 'silver', 'bronze', 'iron']
['diamond', 'gold', 'bronze', 'iron']

A Silver bracelet is not allowed in my country.
```

## 整理你的列表

编程时我们面临的主要问题之一就是组织。大多数时候，排列顺序并不理想，主要是因为我们无法一次性获取所有需要的数据。尽管在大多数编写的程序中无法避免这个问题，但你需要找到一种有条理的方式来组织这些信息。对于某些程序，程序数据的顺序是好的，而对于其他程序则不然，这意味着你可能需要整理列表。使用 Python，有多种方法可以整理你的列表，我们将在本节中讨论其中许多方法。

### 通过`sort()`方法进行永久更改

Python 中的`sort()`方法是一个简单的程序，可以帮助你整理列表。假设我们有一个包含许多水果的列表，需要按字母顺序排列水果的输入顺序，我们需要这样做：为简单起见，所有水果都将以小写形式突出显示。

```python
### fruits.py
fruits = ['apple', 'pineapple', 'orange', 'banana']

## A
fruits.sort()

print(fruits)
```

A 点显示的这个`sort()`方法会永久更改列表顺序。此时，水果将按字母顺序排列，此更改无法恢复到之前的顺序。让我们看看：

```
['apple', 'banana', 'orange', 'pineapple']
```

这个列表也可以通过向之前使用的`sort()`方法传递参数`reverse=True`来按相同顺序但反向排序。让我们扩展之前的例子，看看这是如何工作的：

```python
fruits = ['apple', 'pineapple', 'orange', 'banana']
fruits.sort(reverse=True)

print(fruits)
```

通过这种方法，我们可以注意到列表顺序的变化，同样，这是一个永久性的更改。

```
['orange', 'pineapple', 'banana', 'apple']
```

这是一个永久性的更改。

### 使用`sorted()`函数进行临时更改

即使你尝试以排序后的顺序呈现列表，但为了保持事物的初始顺序，你可以使用`sorted()`函数。此函数允许你以某种顺序显示列表，而不会影响列表的实际顺序。我们可以在水果列表中使用此函数：

```python
fruits = ['apple', 'pineapple', 'orange', 'banana']

## A
print('Here is the main list:')
print(fruits)

## B
print("\nHere is the new list:")
print(sorted(fruits))

## C
print("\nHere is the main list again:")
print(fruits)
```

第一组在 A 点按原始顺序打印，然后在 B 点按字母顺序排列。在新顺序显示在列表上之后，列表在 C 点仍然是原始顺序。

```
Here is the main list:
['apple', 'pineapple', 'orange', 'banana']

Here is the sorted list:
['apple', 'banana', 'orange', 'pineapple']

## D
Here is the main list again:
['apple', 'pineapple', 'orange', 'banana']
```

注意在 D 点，使用`sorted()`函数后，列表仍然是原始顺序。如果你想要一个反向顺序的列表，这个函数也可以接受`reverse=True`参数。

### 打印反向顺序的列表

要反转列表的初始顺序，你需要使用`reverse()`方法。如果之前的水果列表是按连续顺序存储的，根据个人偏好，我们可以轻松地将列表反转为反向连续顺序：

```python
fruits = ['apple', 'pineapple', 'orange', 'banana']
print(fruits)

fruits.reverse()
print(fruits)
```

如果你注意到，`reverse()`并不是按字母顺序反向排序，它只是反转列表顺序：

```
['apple', 'pineapple', 'orange', 'banana']
['banana', 'orange', 'pineapple', 'apple']
```

`reverse()`方法会永久更改列表顺序，但你可以通过第二次对初始列表应用`reverse()`来恢复到之前的顺序。

### 查找列表的长度

列表的长度可以简单地通过使用`len()`函数来找到。正如我们一直使用的，我们想进一步强调我们一直使用的`fruits.py`示例。

```python
>>> fruits = ['apple', 'pineapple', 'orange', 'banana']
>>> len(fruits)
4
```

就是这么简单。

### 索引错误和列表

索引错误是使用列表时最常遇到的错误之一，尤其是对于初学者。如果你有一个包含 4 个元素的列表，而你请求第五个元素：

```python
### fruits.py
fruits = ['apple', 'pineapple', 'orange', 'banana']

print(fruits[4])
```

从这个例子中，我们肯定会得到一个索引错误。



### 回溯（最近一次调用）：文件 "fruits.py"，第 2 行，在 <module> 中

`print(fruits[4])` 索引错误：列表索引超出范围

当你运行这个程序时，Python 会尝试查找索引为 3 的项，但当搜索结束而没有找到任何结果时，意味着 `fruits.py` 列表中没有第五个项目，于是你就会得到一个错误。出于某种原因，许多初学者仍然忘记 Python 中的第一个数字是 0，由于这个错误，数字 4 实际上指向的是第五个项目，而这个项目通常并不存在。

当你在 Python 中看到索引错误时，这意味着 Python 在你请求的索引处找不到任何项目。所以，如果你遇到索引错误，可以尝试将你正在搜索的索引数字调整一个。请记住，如果你想访问列表中的最后一个项目，你只需要使用索引 -1，无论列表如何变化，这总是有效的：

### fruits.py
```python
fruits = ['apple', 'pineapple', 'orange', 'banana']
print(fruits[-1])
```

Python 将返回列表中的最后一个项目，在这个例子中，我们谈论的是 'banana'

### 'banana'

这种编号方式唯一可能给你带来问题的情况是当你有一个空列表时。对于一个空列表，没有第一个数字，当然也没有最后一个数字，让我们来看一个例子：

```python
fruits = []
print(fruits[-1])
```

这个列表中没有任何项目，这意味着在搜索之后，Python 会返回一个索引错误给你。

让我们来看一下：

### 回溯（最近一次调用）：文件 "fruits.py"，第 3 行，在 <module> 中

```python
print(fruits[-1])
```

索引错误：列表索引超出范围

请始终注意，在索引错误的情况下，你可以采取一些措施。你可以做的第一件事是尝试打印列表的长度。当你这样做时，你会看到你之前未能从列表中识别出的东西。快速浏览一下主列表可以让你了解列表的实际样子，无论 Python 如何表示它。

### 本章结语

我们在本章中涵盖了很多内容，我首先想做的是祝贺你。你已经超越了 45% 想要开始编程但最终放弃的人。那么，我们到底学到了什么：

永久和临时地对列表进行排序、列表的长度以及在处理列表时避免语法错误。

在下一章中，我们将通过编码将列表中的每个项目连接起来，即使是使用最复杂的代码，来更多地使用列表。

# 第 4 章 深入使用列表

我们已经介绍了创建列表的基础知识，现在，我们将更深入地使用这些列表。在本章中，我们将更进一步，循环遍历列表的内容，无论列表的长度如何。循环的原因是它允许你对列表中突出显示的所有内容采取行动。这为任何长度的列表（包括包含许多项目的列表）带来了更高的效率。让我们直接开始吧，因为这对你来说看起来会很有趣。

## 遍历你的列表

大多数时候，你可能想要一遍又一遍地运行列表中的所有条目。你会运行不同的 Python 程序，这些程序需要你多次遍历列表。这会花费很多时间，特别是对于大型列表。此时你该怎么做？遍历所有内容是不合逻辑的，那么前进的道路是什么？此时，解决方案是循环。当你想要执行重复性操作（通常会很繁琐）时，循环是有用且必要的。

假设此时我们有一个朋友列表，我们希望将每个朋友的名字打印在列表上。这可以通过单独检索列表中的每个名字来完成，我可以告诉你这可能会非常繁琐。其中一个问题是事情的重复性，而且当列表长度改变时，我们必须更改代码。通过使用循环，所有这些问题都可以避免，因为你已经让 Python 来管理这种情况。长话短说，让我们来看一个循环的例子以及它是如何使用的。让我们考虑一下你朋友的名字列表：

## friends.py
```python
friends = ('John', 'Kelvin', 'Michael', 'David')
for friend in friends:
    print(friend)
```

首先，我们像之前章节中在 A 点教的那样定义列表。然后在 B 点，我们花时间定义一个 `for` 循环。它的作用是告诉 Python 我们想要从列表中提取一个特定的名字，并将其与变量 `friends` 关联。然后我们注意到 Python 会为每个名字重复 B 点和 C 点。我们可以说，对于朋友列表中的每个朋友，只需打印朋友的名字，一旦完成，我们就会得到一个简单的打印输出，列出列表中的每个名字。就像这样：

### JohnKelvinMichaelDavid

更深入地了解循环

循环非常重要，因为计算机使用它来执行本质上重复的任务。让我们这样看，就像我们在代码 `friends.py` 中使用的那样，循环的第一行被 Python 读取：

```python
for friend in friends:
```

此时，这一行给 Python 提供了从列表 `friends` 中获取第一个值并将其与变量 `friend` 关联的信息。第一个值是 'John'，然后下一行被 Python 读取如下：

```python
print(friend)
```

此时，Python 打印 `friend` 的当前值，即 'John'。由于这个列表包含更多值，Python 返回到循环的第一行：

```python
for friend in friends:
```

然后 Python 检索列表中的下一个名字，即 'Kelvin'，然后将该值链接到变量 `friend`。然后 Python 执行我们即将看到的这一行：

```python
print(friend)
```

`friend` 的当前值再次被打印，此时是 'Kelvin'。然后 Python 重复整个循环，直到我们到达循环中的最后一个值，即 'David'。由于列表中没有更多值，Python 将执行程序的下一行，如果 `for` 循环之后没有任何内容，程序就结束了。

你必须记住的一件事是，当使用循环时，这组步骤会为列表中的每个项目重复一次，所以无论列表中有多少个项目，Python 都会重复这个过程，如果你的列表中有 100 个项目，这个过程将一直重复，直到列表中的每个项目都完成。

确保在编写 `for` 循环时，你可以选择你想要的名称作为临时变量，该变量将与列表中的每个值相关联。你必须选择一个具有表现力的名称，并且代表列表中的单个项目。

让我们为一个手机列表、一个鞋子列表和一个手表列表开始一个 `for` 循环：

```python
for phone in phones:
for shoe in shoes:
for watch in watches:
```

这里的命名可以帮助你跟踪 `for` 循环中每个项目的操作。使用复数和单数名称可以帮助你理解代码的某一部分是否正在处理列表中的一个元素。

### 更多使用 `for` 循环

实际上，你可以对 `for` 循环中的项目做任何事情。看前面的例子，我们习惯于谈论朋友，我们将向每个朋友打印一条消息，告诉他们你有多想念他们：

## friends.py
```python
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
    print(f"{friend.title()}, I miss you guys!")
```



由此，我们只能看到这段代码的差异在于 A 点，即向你的每位朋友发送一条以他们名字开头的消息。循环第一次执行时，第一个朋友的初始值是‘John’，于是 Python 以‘John’这个名字开始第一条消息。在第二、第三和第四条消息中，你将分别使用 Kelvin、Michael 和 David 的名字，并向他们发送相同的消息：

### John，我想念你们！Kelvin，我想念你们！Michael，我想念你们！David，我想念你们！

对于这类程序，你可以编写任意多行代码。`for friend in friends`之后的每一行都被称为循环内部的行，并且旨在为每个朋友的名字执行一次。这意味着，只要列表中有足够多的名字，就可以完成相应的工作：

```python
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
    print(f"{friend.title()}, I miss you guys!")
    print(f"I cannot wait to see you, {friend.title()}.\n")
```

由于我们对每个`print()`调用都进行了缩进，因此每一行都会为列表中的每个朋友执行一次。第二个`print()`调用中的换行操作（`"\n"`）则在每次循环后输入一个空行。这导致生成了许多为朋友列表中每位朋友组织的消息：

John，我想念你们！

我等不及要见你了，John。

Kelvin，我想念你们！

我等不及要见你了，Kelvin。

Michael，我想念你们！

我等不及要见你了，Michael。

David，我想念你们！

我等不及要见你了，David。

此时，结果表明`for`循环会执行代码中的所有行。

### 在 for 循环之后执行操作

当你完成一个`for`循环的执行后，接下来会发生什么。你首先想到的可能是需要总结一段输出，或者切换到程序列表中剩余的任务。

`for`循环之后未缩进的其他代码行只会执行一次，不会重复。以朋友组为例，让我们写一条感谢信息，感谢他们所有的支持。为了在所有单独的消息打印完毕后显示这条信息，我们只需在`for`循环之后放置一条感谢信息，但这次不使用缩进。让我们看看这里讨论的内容，好吗：

```python
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
    print(f"{friend.title()}, I miss you guys!")
    print(f"thank you very much, {friend.title()}.\n")

print("thank you friends. I cannot wait to see you!")
```

John，我想念你们！

我等不及要见你了，John。

Kelvin，我想念你们！

我等不及要见你了，Kelvin。

Michael，我想念你们！

我等不及要见你了，Michael。

David，我想念你们！

我等不及要见你了，David。

谢谢你们，朋友们。我等不及要见你们了！

在处理数据时，使用`for`循环，你会注意到它是总结对整个数据集执行的操作的最佳方式之一。

### 处理和避免缩进错误

Python 使用缩进来确定一行或一组代码行与程序其余部分的关系。在一些示例中，向各个朋友打印单独消息的行是循环的一部分，正如我们所见，因为它们被缩进了。Python 的缩进使用使得代码简单易读易懂。它利用空白字符让你编写整洁、易于理解的代码，并具有清晰明了的结构。对于较长的 Python 程序，你会注意到某些级别的缩进代码块。这些级别有助于你整体组织程序，并帮助你获得对程序的控制感。

一旦你开始编写代码，使用正确的缩进类型，你需要小心，因为可能会出现一些缩进错误。有时人们会错误地缩进不需要缩进的行，有时则相反。在我们继续讲解缩进错误的过程中，你会注意到一些容易犯的错误以及如何避免它们。让我们继续，检查一些常见的缩进错误。

### 未缩进

始终确保在`for`语句的循环之后缩进该行。如果在任何时候你忘记了，Python 会提醒你。

让我们看一个简单的例子：

```python
## friends.py
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
print(friend)
```

在 A 点调用`print()`的代码块应该被缩进，但如果你仔细观察，它并没有缩进。当 Python 期望有一个缩进块但没有时，会有关于问题来源的信息。让我们看看：

```
File "friends.py" line 3
    Print(magician)
    ^
IndentationError: expected an indented block
```

### 未缩进额外的行

有时，你会有一个循环运行时没有任何错误，但仍然不会给你想要的结果。当你试图在一个循环中完成许多任务，而在某个点未能缩进某一行时，就会发生这种情况。

如果在某个点，你未能缩进循环中的第二行，该行告诉每位朋友我们等不及要见他们，会发生什么，让我们看看：

```python
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
    print(f"{friend.title()}, I miss you guys!")
print(f"I cannot wait to see you, {friend.title()}.\n")
```

在 A 点调用`print`应该被缩进，但由于`for`语句后的行已缩进，因此没有错误报告。由于这个原因，`print()`调用为列表中的每个朋友执行一次，因为它被缩进了。下一个`print()`没有缩进，因此这个任务在循环完成后执行一次。由于与朋友关联的最终值是‘David’，所以只有这位朋友收到“我等不及要见你”这条消息。

John，我想念你们！Kelvin，我想念你们！Michael，我想念你们！David，我想念你们！

我等不及要见你了，David。

这就是所谓的逻辑错误。这是因为我们有一个语法上有效的 Python 代码，但由于代码逻辑存在问题，没有得到正确的结果。让我们这样理解，这就像因为书写方式而以一种方式阅读某些内容，尽管它在编程语言中具有完全不同的含义。

一旦某个特定操作需要对列表中的多个项目重复，而它只重复一次，你就必须决定解决方案是缩进一行还是一组行。

### 不必要的缩进

如果你错误地缩进了一行不需要缩进的行，那么 Python 会给你一条消息，指出不必要的或意外的缩进。让我们看看这里讨论的内容。

```python
## getting started.py
message = "getting started with python!"
print(message)
```

在 A 点的`print()`调用不应该被缩进，因为它不是循环的一部分，这使得它成为一个值得 Python 报告的错误。让我们看看响应：

```
file "getting started.py", line 2
    print(message)
    ^
IndentationError: unexpected indent
```

通过确保只在需要时缩进，你可以避免这种情况。在我们讨论的程序中，你只需要缩进你希望为`for`循环中的每个项目重复的操作。



### 在 for 循环后不必要地缩进

如果你错误地将本应在循环结束后执行的代码进行了缩进，那么列表中的每个项目都会重复执行该代码。在某些情况下，这会促使 Python 检测到并报告为一个错误，而这种错误正是我们本章前面解释过的逻辑错误。让我们使用关于朋友列表的例子来说明，如果你想的话，也可以使用你自己的朋友列表，这完全取决于你，但如果你觉得使用完全相同的代码更自在，那也没问题。让我们看看当我们错误地缩进了感谢朋友并告诉他们我们有多想念他们的那行代码时会发生什么：

```python
friends.py
friends = ['John', 'Kelvin', 'Michael', 'David']
for friend in friends:
    print(f"{friend.title()}, I miss you guys!")
    print(f"I cannot wait to see you, {friend.title()}.\n")
    # A. print("Thank you friends. I cannot wait to see you!")
```

在 A 点，因为该行被缩进了，你会看到这条消息为列表中的每个朋友打印一次，正如我们接下来将看到的：

```
John, I miss you guys!
I cannot wait to see you, John.
Thank you friends. I cannot wait to see you!

Kelvin, I miss you guys!
I cannot wait to see you, Kelvin.
Thank you friends. I cannot wait to see you!

Michael, I miss you guys!
I cannot wait to see you, Michael.
Thank you friends. I cannot wait to see you!

David, I miss you guys!
I cannot wait to see you, David.
Thank you friends. I cannot wait to see you!
```

如你所见，你并没有得到一个最终的错误消息，而是得到了一个并非你所预期的报告，正如我们所知，这是一个*逻辑错误*。Python 并不知道你试图用代码完成什么，因此，它会运行语法有效的代码。结果，一个本应只执行一次的操作被重复执行了多次。

### 忘记使用冒号

冒号用于语句的末尾，告诉 Python 将下一行作为循环的开始：

```python
friends = ['John', 'Kelvin', 'Michael', 'David']
## A. for friend in friends
print(friend)
```

如果你犯了忘记使用冒号的错误，正如我们在 A 点所强调的，你会发现响应是一个语法错误，因为 Python 不完全理解你试图做什么。这看起来是一个容易纠正的错误，但大多数时候，我们的眼睛对这个错误视而不见，导致很难发现。你会惊讶于有时找到这个简单的错误需要花费多少小时。

### 创建数字列表

程序员想要存储一组数据有很多原因，以数据可视化为例，你肯定会使用不同的数字组合等等。

列表的使用是理想的，我们使用列表的原因，你可能有时想要跟踪不同的数据集，而使用 Python 数字列表是跟踪这些数字和数据的有效方式。

### 使用 range() 函数

Python 中的 `range()` 函数使得生成一些数字成为一项简单的任务。让我们在这里使用一个新的例子：

```python
number_series
for value in range(1, 6):
    print(value)
```

尽管代码看起来很简单，并且应该打印从 1 到 6 的数字，但数字 6 在这里被省略了：

```
1
2
3
4
5
```

在上面的例子中，`range()` 从 1 移动到 5，省略了数字 6。这是由于你在 Python 中会注意到的一些行为导致的。`range()` 函数使 Python 从你提供的第一个值开始计数，直到第二个值。必须在这个第二个值处停止意味着它不包含结束值。如果你想确保打印结束值，你需要这样做。

要打印从 1 到 6，你需要使用 `range(1, 7)`：

```python
for value in range(1, 7):
    print(value)
```

这改变了输出，因为现在我们会得到一个从 1 开始到 6 结束的结果，让我们看看；

在你使用 `range()` 时，如果得到的结果不是你想要的结果，请确保将你的代码结束值加 1。同样，你也可以只向 `range()` 传递一个参数，这意味着数字序列将从 0 开始。这意味着 `range(7)`。例如，`range(7)` 将返回从 0 到 6 的数字。

### 使用 range() 创建数字列表

如果你在某个时候想要创建一个数字列表，你可以使用 `list()` 函数将 `range()` 的结果直接转换为列表。每当你用 `list()` 包裹对 range 函数的调用时，输出肯定是一个数字列表。看下一个例子，与之前一样，我们打印了一系列数字。然后我们可以使用 `list()` 将数字转换为列表，这是一种更好的表示方式：

```python
numbers = list(range(1, 7))
print(numbers)
```

这正是我们想要的结果：

```
[1, 2, 3, 4, 5, 6]
```

`range()` 函数也可以用来告诉 Python 在范围内跳过数字。如果你向 `range()` 传递第二个参数，Python 会将该值用作生成数字的步长。让我们看看如何列出从 1 到 12 的一组奇数：

```python
odd_numbers.py
odd_numbers = list(range(1, 13, 2))
print(odd_numbers)
```

在上面的例子中，`range()` 函数从值 1 开始，然后每次加 1，直到超过结束值 13，结果如下：

```
[1, 3, 5, 7, 9, 11]
```

你同样可以使用 `range()` 函数创建几乎任何你想要的数字集合。例如，假设我们想要创建一个前十个平方数的列表。使用两个星号表示指数。这就是如何将前 10 个平方数放入列表的方法：

```python
exponent.py
## A. exponents = []
## B. for value in range(1, 11):
## C.     exponent = value ** 2
## D.     exponents.append(exponent)
## E. print(exponents)
```

我们做的是首先在 A 点创建一个名为 `exponents` 的空列表。在 B 点，我们决定告诉 Python 使用 `range()` 函数循环遍历从 1 开始到 10 结束的每个值。在循环内部，当前值被提升到二次方并赋值给变量 `exponent`（C 点）。在 D 点，每个新的 `exponent` 值都被追加到列表 `exponents` 中。最后，当循环完全完成后，列表 `exponents` 在 E 点被打印出来：

```
[1, 4, 9, 16, 25, 36, 49, 81, 100]
```

为了使代码编写更简洁，应该省略临时变量 `exponent`，然后直接将每个值追加到列表中：

```python
exponents = []
for value in range(1, 11):
    exponents.append(value ** 2)
print(exponents)
```

在 A 点编写的代码实际上与 `exponents.py` 中 C 点和 D 点的代码做同样的事情。循环中的每个值都被提升到二次方，然后在那一刻被追加到指数列表中。

当你想要创建更复杂的列表时，这两种方法中的任何一种都可以使用。在某些时候，使用复杂的变量使代码易于理解，而在其他时候则使其难以理解。你应该理解的主要事情是代码，并且编写的代码应该能够做你想要它做的事情。之后，你可以寻找更好的方法来使其工作。你需要做的就是修改和添加更好的方法来编写代码并使其正常运行。

### 使用数字列表进行简单统计

一些 Python 函数在你使用数字列表时会对你有所帮助。你可以轻松地找到列表的最大值、最小值以及总和。让我们看看我们在这里谈论的是什么：

```python
>>> digits = [1, 2, 3, 4, 5, 6, 7, 8]
>>> min(digits)
0
>>> max(digits)
8
>>> sum(digits)
36
```



你需要理解，我们这里使用的是一个简短的数字列表，以便于你理解。这个方法可以用于从一百万到你想要处理的任何范围的数字。

## 列表推导式

根据我们之前描述的方法，我们用了大约四行代码来获取指数列表。列表推导式可以让你用单行代码生成这种类型的列表。列表推导式将`for`循环和创建新元素合并为一行代码，然后自动附加每个新元素。

在代码的开头，列表推导式并不总是存在，但可以在之后引入。在某个时候，你必须理解它，因为你会在别人写的代码中看到它。

这是一个使用列表推导式构建与我们之前高亮显示的相同平方数列表的示例：

```python
## exponents.py
exponents = [value**2 for value in range(1, 11)]
print(exponents)
```

要使用这种语法，你必须从为列表指定一个描述性名称开始，例如我们使用的`exponents`。然后你需要打开方括号，并为要包含在新列表中的每个值定义表达式。这里的表达式是示例中的`value**2`，它将变量的值提升到二次幂。之后，你编写`for`循环来将要添加到表达式中的数字放进去，然后你必须关闭方括号。在示例中，`for`循环是`range(1, 11)`，它将值 1 到 10 输入到`value**2`中。你会注意到`for`语句末尾没有使用冒号。我们之前看到的结果与这里得到的结果相同：

```
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

这可能看起来很难，但你必须明白，无论难度如何，练习才能造就精通。编写列表推导式并不容易，但一旦你正确理解了它，你就会享受编写它的过程。当你需要将其扩展到大约 3 或 4 行代码来生成一个列表时，你会感受到重复的刺痛，这就是列表推导式如此出色的原因。

## 使用列表的一部分进行编码

在本书的第三章某个地方，我们讨论了如何访问列表中的一个元素，接下来，我们将学习如何处理列表中的每个元素。你可以用你想到的其他项目来完成事情。你同样可以处理一组项目，这在 Python 中被称为切片。让我们在继续学习时，进一步探讨如何使用切片。

### 切片列表

要制作切片，你需要指定要使用的第一个和最后一个元素的索引。谈到`range()`函数，在 Python 中，一个项目会在你指定的第二个索引之前停止。你将请求列表中前三个元素的输出，即索引 0 到 3，这将返回元素 0、1 和 2。

这是一个关于辩论队学生的示例：

```python
## debate.py
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print(team[0:4])
```

A 点的代码只是打印这个列表的切片，它包含了团队的前几名成员。输出的结构保持不变，因为它与列表中的结构相同，并且包含了列表中四名队友的名字：

```
['sam', 'paul', 'josh', 'peter']
```

你可以生成许多列表的子集。如果在任何时候你想选择列表中的第三、第四和第五个项目，切片可以从索引 2 开始，到索引 5 结束：

```python
## debate.py
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print(team[2:5])
```

此时，切片从'josh'开始，到'pete'结束：

```
['josh', 'peter', 'pete']
```

如果在某个时候，你忘记添加第一个索引，代码将从列表的开头开始：

```python
## debate.py
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print(team[:4])
```

一旦省略了起始索引，Python 会将其解释为从列表开头开始：

```
['sam', 'paul', 'josh', 'peter']
```

如果你需要一个到达列表末尾的切片，这种语法将起作用。如果需要从第二个到最后一个的所有项目，你可以从索引 1 开始并省略第一个索引：

```python
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print(team[1:])
```

此时，Python 返回从第二个到列表末尾的所有项目：

```
['paul', 'josh', 'peter', 'pete']
```

正如我们所看到的，这种语法允许你从列表中的任何点输出所有元素，直到列表的末尾，无论列表长度如何。请记住，负索引返回距离列表末尾一定距离的元素；此时，你可以从列表末尾输出任何切片。如果再次使用辩论队示例，你想从列表中切出大约 3 个更多成员，但精确地说是最后 3 个成员，那么你可以使用切片`team[-3:]`，这样做我们得到：

```python
## debate.py
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print(team[-3:])
```

这将打印最后 3 名成员的名字，然后继续处理辩论队成员列表，即使列表增加或减少。

### 循环切片

如果你想用元素的子集循环遍历列表，可以在`for`循环中使用切片。在下一个示例中，我们将循环遍历前三名辩论成员，然后打印他们的名字：

```python
team = ['sam', 'paul', 'josh', 'peter', 'pete']
print("Here are the best members of the debate team:")
for member in team[:3]:
    print(member.title())
```

在 A 点，Python 不是循环遍历整个辩论队，而是循环遍历前几个名字：

```
Sam
Paul
Josh
```

## 复制列表

当我们谈论复制列表时，我们想从我们已有的一个列表开始，并基于第一个列表创建一个新的列表。让我们看看复制列表是如何工作的，然后看看在什么情况下复制列表是合适的。

复制列表时，你可以通过省略第一个和第二个索引（`[:]`）来制作一个包含原始列表的切片。这样做，我们是在告诉 Python 创建一个从第一个项目开始到最后一个项目结束的切片，从而得到完整列表的副本。

假设我们使用一个我们最喜欢的零食列表，并想为我父亲喜欢的零食制作一个单独的列表。如果我爸爸喜欢我列表中的所有零食，我们可以通过复制我们的列表来为它们创建一个列表。

```python
## snacks.py
my_snacks = ['doughnut', 'sausage', 'pb&j', 'pie']
dad_snacks = my_snacks[:]
print("My favorite snacks are:")
print(my_snacks)
print("\nMy dad's favorite snacks are:")
print(dad_snacks)
```

在 A 点，我们创建了一个名为`my_snacks`的食物列表。在 B 点，我们创建了另一个名为`dad_snacks`的列表。之后，我们通过请求`my_snacks`的切片而不指定任何索引来制作`my_snacks`的副本，然后我们将副本存储在`dad_snacks`中。最后，打印每个列表，然后如果你注意到，它们包含相同的零食项目：

```
My favorite snacks are: ['doughnut', 'sausage', 'pb&j', 'pie']

My dad's favorite snacks are: ['doughnut', 'sausage', 'pb&j', 'pie']
```

所以，为了让你理解这是两个独立的列表，我们需要在每个列表中包含不同的零食项目，并强调每个列表如何跟踪每个人最喜欢的零食项目：

```python
my_snacks = ['doughnut', 'sausage', 'pb&j', 'pie']
dad_snacks = my_snacks[:]
my_snacks.append('buns')
dad_snacks.append('biscuits')
print("My favorite snacks are:")
print(my_snacks)
print("\nMy dad's favorite snacks are:")
print(dad_snacks)
```




在 A 点，我们将`my_snacks`中的原始项目复制到`dad_snacks`列表中。从这里开始，我们接下来要做的是在 B 点添加新的零食`buns`，并在 C 点添加`biscuits`。此时，我们打印出两个列表，看看得到的结果：

### 我最喜欢的零食是：

1.  `['doughnut', 'sausage', 'pb&j', 'pie', 'buns']`

我爸爸最喜欢的零食是：

1.  `['doughnut', 'sausage', 'pb&j', 'pie', 'biscuits']`

在 D 点，我们看到的输出与之前相同，但随后我们看到`buns`被添加到了最喜欢的零食列表中，而`biscuits`没有出现。在 E 点，我们可以看到项目列表与之前一样，但增加了`biscuits`。接下来，如果我们尝试在不使用切片的情况下复制一个列表，会发生以下情况：

### `my_snacks = ['doughnut', 'sausage', 'pb&j', 'pie']`

```python
## This doesn’t work:
friend_food = my_snacks
my_snacks.append('buns')
dad_snacks.append('biscuits')

print("My favorite snacks are:")
print(my_snacks)

print("\nMy dad’s favorite snacks are:")
print(dad_food)
```

在 A 点，我们没有存储`my_snacks`和`dad_snacks`的副本，而是将`dad_snacks`设置为等于`my_snacks`。这种语法告诉 Python 将新变量`dad_snacks`与`my_snacks`所关联的另一个列表关联起来，通过这样做，两个变量都指向完全相同的列表。因此，当完成后，当你向`my_snacks`添加`'buns'`时，它也会出现在`dad_snacks`中。同时，`'biscuits'`也会出现在两个列表中，即使我们似乎只将其添加到了一个列表`dad_snacks`中。这个输出表明两个列表是相同的，我们知道这不是我们想要的结果。

### 我最喜欢的零食是：`['doughnut', 'sausage', 'pb&j', 'pie', 'buns', 'biscuits']`

我爸爸最喜欢的零食是：`['doughnut', 'sausage', 'pb&j', 'pie', 'buns', 'biscuits']`

## 元组

列表的生命周期由存储项目和不时更改它们构成。拥有正确修改列表的知识也很重要，尤其是在处理网站上的用户列表时。另一方面，如果你的意图是创建一个项目不能更改的列表，元组可以帮助你实现这一点。Python 中不能更改的值被称为*不可变*，而不可变的列表被称为*元组*。

### 理解元组

元组和列表之间没有太大区别，除了使用圆括号而不是方括号。一旦定义了元组，你就可以通过使用每个元素的索引来访问各个元素，就像处理列表一样。

接下来，如果我们有一个正方形，它应该具有特定的尺寸，我们可以通过将尺寸大小插入元组来确保尺寸不会改变。让我们来完成它：

### `size.py`

```python
## A. dimension = (100, 100)
print(dimension[0])
print(dimension[1])
```

在 A 点，我们使用圆括号而不是通常的方括号将尺寸定义为元组。在 B 点，使用访问列表元素的语法，单独打印元组中的每个元素：

### 输出

```
100
100
```

如果我们尝试更改元组中尺寸的一个项目，会发生什么：

```python
dimensions = (100, 100)
## A. dimensions[0] = 200
```

我们在 A 点看到的代码试图更改初始尺寸的值，但此时 Python 会返回一个错误。这是因为你想更改或修改一个元组，而正如我们之前所说，这是无法做到的。相反，Python 告诉我们，我们不能为元组中的项目分配新值，正如我们所知：

### 追溯

```
Traceback (most recent call last):
  File "size.py", line 2, in <module>
    Dimension[0] = 200
TypeError: 'tuple' object does not support item assignment
```

这是有益的，因为当一行代码试图更改我们已知的正方形尺寸时，Python 会突然报错。

### 遍历元组值

你可以使用`for`循环遍历元组，就像我们处理列表一样：

```python
## A. dimension = (100, 100)
print("Original dimension:")
for dimension in dimensions:
    print(dimension)

## B. dimensions = (200, 200)
## C. print("
Modified dimensions:")
for dimension in dimensions:
    print(dimension)
```

A 点的行定义了初始元组，然后打印初始尺寸。在 B 点，我们将元组与变量`dimension`关联，然后在 C 点打印新的尺寸。Python 没有错误消息，因为这里的变量被标记为有效：

### 输出

```
Original dimensions: 100
100

Modified Dimensions: 200
200
```

与列表相比，元组是简单且不太复杂的数据结构。当你想要存储在整个程序中不应更改的值时，可以使用它。

## 代码风格

当你从编写小程序转向编写更长的程序时，应该考虑代码的风格。风格的本质在于你可以编写简单易读的代码。一旦你能编写简单易读的代码，你就能监控程序的进展，并且也能让其他试图阅读和理解你程序的人更清晰。

许多 Python 程序员已经就某种类型的风格达成一致，以确保不同程序员编写的许多代码基本上具有相同的结构。一旦你理解了 Python 以及编写干净 Python 代码的过程，只要遵循指南，任何其他程序员的 Python 代码结构对你来说都应该很容易理解。作为专业程序员，应该认真对待风格，因为它是一种应该适当遵守的行为准则。

### 风格指南

当你想转向 Python 时，他们会编写一个*Python 增强提案（PEP）*。最早的增强提案之一是`PEP8`，它告诉 Python 程序员如何设置代码风格。`PEP 8`篇幅很长，但其中大部分内容与我们目前涵盖的复杂编码结构有关。

本指南的编写基于这样一个事实：代码被阅读的次数远多于被编写的次数。这是真的，因为在完成代码后，编写过程就结束了，然后你开始一遍又一遍地阅读程序，在必要时进行调试。当你完成程序并与某人分享时，他们也会阅读你的程序，这也是阅读而不是编写。Python 程序员有一个共同点，那就是他们为代码添加的简洁性，遵循指南将使这成为可能。

以下是一些必须遵循的风格指南：

### 行长度

许多 Python 程序员建议，编写的每一行代码应少于 80 个字符。尽管在代码的每一行中可以容纳超过这个数量的字符，但建议的字符数是 80。许多专业级别的程序员使用`PEP8`推荐的标准长度。还建议将每个注释限制在每行约 72 个字符，因为用于为大型项目生成自动文档的工具以及其他与注释相关的因素。

`PEP 8`的行长度指南是动态的，其中一些设置为 99 个字符——这是首选限制。当今大多数编辑器允许你设置视觉提示，通常是屏幕上的垂直线，显示你设置的限制。

### 缩进

根据`PEP 8`规定，缩进的建议是四个空格。使用这四个空格有助于提高可读性，同时在换行时为多级缩进留出空间。




在处理文档时，人们通常使用制表符（Tab）而非四个空格进行缩进。对于普通文档这完全可行，但 Python 解释器认为混用 Tab 键和空格是不规范的。你可以通过设置将 Tab 自动转换为推荐数量的空格。了解这一点后，你就可以使用 Tab 键——前提是编辑器已配置为在按下 Tab 时插入指定数量的空格。

文件中混用 Tab 键和空格可能引发严重问题，且这类问题通常难以处理。如果程序中混用了 Tab 和空格，你的编辑器可以帮助你将 Tab 转换为特定数量的空格。

## 空行

为了在视觉上分组程序结构，建议使用空行。这些空行有助于文件组织，但并非绝对必要。

本书提供的示例能帮助你更好地理解这一点。例如，若有六行代码构成一个列表，随后四行代码使用该列表，则两部分之间需要空行分隔。但仅在两个部分之间添加过多空行并无必要。

空行不会影响代码功能，只影响代码的可读性。大多数 Python 解释器通过水平缩进解析代码含义，而忽略垂直间距。

### 其他样式指南

根据 PEP 8 规范还有其他样式指南，但这些内容涉及更复杂的程序，其中部分你目前可能难以理解。随着你对已学内容的掌握和编程能力的提升，将会接触到这些复杂的指南。

![Image](img/image5.jpeg)

# 第 5 章

## 总结

本章我们涵盖了 Python 的诸多内容，包括处理列表元素、使用 for 循环遍历列表、数值列表及相关操作示例，这些都有助于理解核心概念。我们还介绍了代码样式及必须掌握的样式技巧，以确保你的代码能被其他程序员轻松阅读。

## Python 常见问题

### 什么是“脚本语言”？

脚本语言在运行时被解释执行，而非编译成二进制可执行文件。

有人使用“脚本语言”一词特指其特别适合编写短小的“脚本”或临时微型程序来自动化任务。

Python 作为编码语言符合所有定义，同时也适用于编写简短的临时脚本。

### 像 Python 这样的脚本语言适合编写完整应用吗？

有些人可能对使用脚本/解释型语言构建完整系统存在偏见。这种偏见的理解完全取决于个人认知。

脚本语言通常比编译型语言稍慢，有时性能差异会成为巨大问题。但在大多数情况下这并非必要问题。

Python 完全适用于各类应用。你可以使用`Django`或其他软件平台创建云端应用。Python 在编写完整程序方面的资源和能力毫不逊色。此外，Python 可能比常用于大型复杂 Web 应用的`JavaScript`或`PHP`更胜一筹。

### 我应该学习 Python 吗？

这取决于你的优先目标。

如果你希望构建典型的 Web 应用，可能会学习`PHP`或`Ruby`（及`Rails`），同时掌握`JavaScript`、`HTML`和`CSS`。虽然 Python 也能胜任此类工作，但并不常见。`PHP`和`Ruby`能让你接触更多 Web 应用、框架和开发资源。

Python 是这类工作的出色语言，尤其适合需要特定编程技能执行任务的场景，例如自动化或计算工作。Python 是此类项目的绝佳选择。

如果你正在设计需要在专业领域处理数据的应用——例如数学、科学、金融、音乐或密码学领域。
